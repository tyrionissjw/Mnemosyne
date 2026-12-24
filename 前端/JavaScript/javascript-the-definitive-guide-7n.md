---
title: "JavaScript: The Definitive Guide, 7th Edition（JavaScript 权威指南 第7版）"
source: "d5f89483a5fb5040.txt"
author: "David Flanagan"
tags:
  - 前端/JavaScript
  - JavaScript/语言核心
  - JavaScript/浏览器
  - JavaScript/Node
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 690
status: 已完成
rating: 核心必复习
source_chars: 1655388
coverage: "第 1-17 章（语料 1-29229 行）；索引部分未展开"
---

# JavaScript: The Definitive Guide, 7th Edition

> [!abstract] 全书主线
> 这是一本**按「语言核心 → 宿主环境」两层展开**的 JavaScript 百科全书：
> 1. **第一部分 语言核心（第 1-14 章）**：词法结构 → 类型/值/变量 → 表达式与运算符 → 语句 → 对象 → 数组 → 函数 → 类 → 模块 → 标准库 → 迭代器与生成器 → 异步 → 元编程。
> 2. **第二部分 宿主环境（第 15-17 章）**：**DOM**、**事件**、Canvas、Web Components（浏览器）→ Node（**模块**、Buffer、Stream、HTTP、子进程、worker_threads）→ 工具链（ESLint / Prettier / Jest / npm / bundler / Babel / JSX / Flow）。
>
> 三条贯穿全书的暗线，复习时按这三条线串：
> - **原型链**：`Object.prototype` → 构造函数 `prototype` → `class` 语法糖 → `Reflect`/`Proxy`（第 6、9、14 章）。
> - **值的可变形**：原始类型不可变 + 对象引用可变（3.8），决定了 `==`/`===`、参数传递、深浅拷贝的一切行为。
> - **异步演化**：callback（13.1）→ **Promise**（13.2）→ **async/await**（13.3）→ for/await 异步迭代（13.4）。
>
> 本书第 7 版对应 **ES2020**：重点新增 `BigInt`、`??`、`?.`、可选链、`String.matchAll()`、`globalThis`、`Promise.allSettled()`、`for/await`。

> [!tip] 版本与勘误
> - 第 7 版：**2020-05-13 First Release**，ISBN `978-1-491-95202-3`，作者 David Flanagan，O'Reilly。
> - 前代版本：1998-06（3rd）/ 2001-11（4th）/ 2006-08（5th）/ 2011-05（6th）/ 2020-05（7th）。
> - 第 7 版**删掉了印刷版参考手册部分**，官方建议查 MDN（core/client-side）与 Node.js 官方文档（server-side）。
> - 示例代码：`https://oreil.ly/javascript_defgd7`。
> - 排版约定：*斜体* = 强调/首次出现的术语/URL/文件名；`等宽` = 代码、CSS/HTML 清单；**等宽粗体** = 要照着敲的命令。

---

## 目录概览

| 章 | 标题 | 起始页 | 核心考点一句话 |
|---|---|---|---|
| — | Preface | xiii | 目标读者：有编程经验想学 JS 的人 + 想真正精通的 JS 程序员 |
| 1 | Introduction to JavaScript | 1 | JS 是什么、能干什么；字符频率直方图实战例 |
| 2 | Lexical Structure | 15 | 大小写敏感、分号可选（ASI 陷阱）、Unicode 转义、标识符 |
| 3 | Types, Values, and Variables | 23 | 类型体系、`BigInt`、模板字符串、`Symbol`、类型转换、`let/const/var` |
| 4 | Expressions and Operators | 61 | 运算符优先级、`+` 的重载、`==` vs `===`、`??`、`?.`、求值顺序 |
| 5 | Statements | 97 | 条件、循环、`for/of`、`switch`、标签语句、`try/finally`、声明提升 |
| 6 | Objects | 129 | 属性查询/设置/删除/枚举、`Object.assign()`、对象字面量扩展语法 |
| 7 | Arrays | 155 | 稀疏数组、length、数组方法全景表、类数组对象、字符串当数组 |
| 8 | Functions | 181 | **闭包**、参数与实参、箭头函数、`call/apply/bind`、高阶函数 |
| 9 | Classes | 221 | **原型**、构造函数、`class`、`extends`、`super`、静态成员 |
| 10 | Modules | 249 | 闭包模块 → Node `require` → ES6 `import/export` |
| 11 | The JavaScript Standard Library | 267 | Set/Map、TypedArray、**正则表达式**、Date、Error、JSON、Intl、Console、URL、定时器 |
| 12 | Iterators and Generators | 327 | 迭代器协议、可迭代对象、**生成器**、`yield*`、`return()/throw()` |
| 13 | Asynchronous JavaScript | 341 | callback → **Promise** → **async/await** → 异步迭代 |
| 14 | Metaprogramming | 379 | 属性特性、可扩展性、`prototype`、**Symbol**/well-known symbols、模板标签、Reflect、Proxy |
| 15 | JavaScript in Web Browsers | 409 | **DOM**、**事件**、CSS、几何与滚动、Web Components、SVG、Canvas、Audio、Location/History、网络、存储、Worker |
| 16 | Server-Side JavaScript with Node | 577 | Node 基础、异步默认、Buffer、EventEmitter、Stream、process、fs、http、子进程、worker_threads |
| 17 | JavaScript Tools and Extensions | 635 | ESLint、Prettier、Jest、npm、bundling、Babel、JSX、Flow |
| — | Index | 667 | — |

> [!info] 页码口径说明（避免混淆）
> - **上表的"起始页"取自原书目录，即原书印刷页码**（如第 15 章 = 印刷第 409 页）。
> - **正文中每个标题括号里的页码取自语料的 `<<<PAGE n>>>` 分页标记**（PDF 页码），**它与印刷页码相差固定 18 页**（`PDF 页 = 印刷页 + 18`，例如第 15 章：印刷 409 ⇒ 语料 `<<<PAGE 427>>>`）。
> - **正文标题用语料页码，是为了让你能在源语料文件里直接跳到该节**；查纸质书时请减去 18。

> [!note] 复习策略建议
> - **第 1-5 章是"语法肌肉记忆"**：要求能闭眼写出 `??` 与 `||` 的区别、`===` 转换表、ASI 三大陷阱、运算符优先级表。
> - **第 6-9 章是"对象模型"**：**原型**链 + **闭包** 是 JS 面试与排错的地基，必须能画原型链图。
> - **第 12-14 章是"现代 JS 分水岭"**：**迭代器**/**生成器**/**Promise**/Proxy 决定你能不能读懂现代框架源码。
> - **第 15-16 章是"环境 API"**：按场景查，重点记 **事件** 传播三阶段、`fetch`、Storage、Stream 四种类型。

---

## 第一部分 JavaScript 语言核心

> [!abstract] 第一部分主线（第 1-14 章）
> **自底向上**：词法（2）→ 类型与值（3）→ 表达式（4）→ 语句（5）→ 对象（6）→ 数组（7）→ 函数（8）→ 类（9）→ 模块（10）→ 标准库（11）→ 迭代器/生成器（12）→ 异步（13）→ 元编程（14）。
> 第 1 章是**快速预览**（用例子把后面 13 章的梗概先过一遍），可以跳过，但 **Example 1-1 值得看**——它是全书最小但最完整的一个真实程序。

---

### 第 1 章 Introduction to JavaScript（p1）

> [!tip] 本章定位
> 本章是**导览章**：不教你写代码，而是告诉你 JavaScript 是什么、从哪来、能干什么，然后用 1.3 的一串小例子 + 1.4 的一个完整 Node 程序把全书内容"剧透"一遍。
> 已有 JS 实战经验的可以直接跳过；**但 1.4 的 `charfreq.js` 建议读**——它把 `class`、`Map`、`for/of`、`for await`、`async`、`Promise.then()` 全串起来了。

#### 1.0 JavaScript: Names, Versions, and Modes（p2）

| 议题 | 要点 |
|---|---|
| 名字由来 | JavaScript 由 **Netscape** 在 Web 早期创造；"JavaScript" 是 **Sun Microsystems（现 Oracle）授权的商标**，用来描述 Netscape（现 Mozilla）的语言实现 |
| 为什么叫 ECMAScript | Netscape 把语言提交给 **ECMA**（欧洲计算机制造商协会）标准化，因商标问题，标准版只能叫 **"ECMAScript"**。本书用 **ECMAScript / ES** 指**语言标准及其版本**，用 **JavaScript** 指语言本身 |
| 兼容基线 | 整个 2010 年代所有浏览器都支持 **ES5**，本书**以 ES5 为兼容基线**，不再讨论更早版本 |
| **ES6（2015）的分水岭意义** | 加入 `class` 和 `module` 语法，把 JS 从"脚本语言"变成"适合大规模软件工程的严肃通用语言" |
| 版本命名 | ES6 之后改为**按年发布**：ES2016、ES2017、ES2018、ES2019、**ES2020**（本书对应版本） |
| **严格模式（strict mode）** | 早期（pre-ES5）版本有缺陷，但**为向后兼容不能移除旧特性**。ES5 起可**主动 opt-in** 严格模式修正这些错误；机制是 `"use strict"` 指令（见 §5.6.3） |
| **隐式严格模式** | ES6 起，**使用新特性会隐式启用严格模式**：用 `class` 关键字或创建 ES6 **模块** → 其内部代码**自动严格**，旧的缺陷特性在这些上下文中**不可用** |
| 核心语言 vs 宿主环境 | 核心 JS 只定义**操作数字、文本、数组、Set、Map 的最小 API**，**不含任何输入/输出功能**；I/O、网络、存储、图形由**宿主环境（host environment）**负责 |

> [!note] 两种宿主环境（本书结构由此而来）
> | 宿主 | 起始时间 | 能力边界 |
> |---|---|---|
> | **Web 浏览器** | 最初的宿主，至今仍是**最常见**的执行环境 | 从鼠标键盘取输入、发 HTTP 请求；用 HTML/CSS 输出 |
> | **Node** | 自 **2010** 年起 | 可访问**整个操作系统**：读写文件、收发网络数据、收发 HTTP 请求。常用于**实现 Web 服务器**，也常替代 shell 脚本写小工具 |
>
> 对应章节：**第 11 章**标准库、**第 15 章**浏览器、**第 16 章** Node。

> [!warning] 易错点：别混淆 "JavaScript" 与 "ECMAScript"
> **JavaScript = 语言**；**ECMAScript = 标准文档**。说"ES2020 新特性"指的是**标准版本**，说"这段 JavaScript 代码"指的是语言本身。日常口头都叫 JavaScript。

#### 1.1 Exploring JavaScript（p3）

**两种试验环境**：

| 方式 | 操作 | 说明 |
|---|---|---|
| 浏览器 Console | 打开开发者工具（**F12** / **Ctrl-Shift-I** / **Command-Option-I**）→ 选 **Console** 标签 | 输入即看结果；开发者工具常以面板形式出现在浏览器窗口**底部或右侧**，通常可**拆成独立窗口**（图 1-1） |
| Node REPL | 从 `https://nodejs.org` 下载安装 Node → 终端输入 `node` | 交互式会话；书中使用 **Node.js v12.13.0** |

**Node REPL 元命令**（书里实测输出）：

```text
$ node
Welcome to Node.js v12.13.0.
Type ".help" for more information.
> .help
.break    Sometimes you get stuck, this gets you out
.clear    Alias for .break
.editor   Enter editor mode
.exit     Exit the repl
.help     Print this help message
.load     Load JS from a file into the REPL session
.save     Save all evaluated commands in this REPL session to a file
Press ^C to abort current expression, ^D to exit the repl
> let x = 2, y = 3;
undefined
> x + y
5
> (x === 2) && (y === 3)
true
> (x > 3) || (y < 3)
false
```

> [!info] 建议复习原书图表：第 4 页 - 图 1-1
> Firefox 开发者工具中的 JavaScript 控制台。核心结论：**学习任何语言都必须"边读边改边跑"**，浏览器 Console 与 Node REPL 是最低成本的试验场。

#### 1.2 Hello World（p5）

**三种运行姿势**：

1. **交互式**：Console / REPL 逐行（适合几行代码）。
2. **文件 + Node**：代码存为 `hello.js`（JS 传统扩展名 `.js`），执行 `node snippet.js`。
   - ⚠️ **非交互式运行时 Node 不会自动打印每条代码的值**，必须自己调 `console.log()` 输出。
3. **文件 + 浏览器**：写 `hello.html` 内容为 `<script src="hello.js"></script>`，用 `file://` URL 打开（如 `file:///Users/username/javascript/hello.html`），开开发者工具看 console。

```javascript
console.log("Hello World!");
```

```html
<script src="hello.js"></script>
```

```bash
$ node hello.js
# => Hello World!
```

#### 1.3 A Tour of JavaScript（p5）

> [!note] 本书注释约定（贯穿全书，必记）
> | 注释形式 | 含义 |
> |---|---|
> | `// => 值` | **该行代码求值的结果**（作者还写了工具自动校验这些断言，以减少书中错误） |
> | `// a == 42` | 前面代码跑完后**变量 `a` 的值为 42** |
> | `// !` | **前一行的代码会抛异常**（感叹号后通常说明是什么异常） |
> | `/* ... */` 中的 `//` 说明 | 普通英文注释 |

##### 1.3.1 变量与类型速览（p5-6）

```javascript
// Anything following double slashes is an English-language comment.
// A variable is a symbolic name for a value.
// Variables are declared with the let keyword:
let x;                     // Declare a variable named x.
// Values can be assigned to variables with an = sign
x = 0;                     // Now the variable x has the value 0
x                          // => 0: A variable evaluates to its value.
// JavaScript supports several types of values
x = 1;                     // Numbers.
x = 0.01;                  // Numbers can be integers or reals.
x = "hello world";         // Strings of text in quotation marks.
x = 'JavaScript';          // Single quote marks also delimit strings.
x = true;                  // A Boolean value.
x = false;                 // The other Boolean value.
x = null;                  // Null is a special value that means "no value."
x = undefined;             // Undefined is another special value like null.
```

> [!warning] 易错点：`null` 与 `undefined` 是**两个不同的特殊值**
> 二者都表示"没有值"，但 **`null` 表示"故意给的空值"，`undefined` 表示"还没赋值"**。它们是各自类型的唯一成员（详见 §3.5）。

##### 1.3.2 对象与数组速览（p6-7）

```javascript
// JavaScript's most important datatype is the object.
// An object is a collection of name/value pairs, or a string to value map.
let book = {               // Objects are enclosed in curly braces.
    topic: "JavaScript",   // The property "topic" has value "JavaScript."
    edition: 7             // The property "edition" has value 7
};                         // The curly brace marks the end of the object.
// Access the properties of an object with . or []:
book.topic                 // => "JavaScript"
book["edition"]            // => 7: another way to access property values.
book.author = "Flanagan";  // Create new properties by assignment.
book.contents = {};        // {} is an empty object with no properties.
// Conditionally access properties with ?. (ES2020):
book.contents?.ch01?.sect1 // => undefined: book.contents has no ch01 property.
// JavaScript also supports arrays (numerically indexed lists) of values:
let primes = [2, 3, 5, 7]; // An array of 4 values, delimited with [ and ].
primes[0]                  // => 2: the first element (index 0) of the array.
primes.length              // => 4: how many elements in the array.
primes[primes.length-1]    // => 7: the last element of the array.
primes[4] = 9;             // Add a new element by assignment.
primes[4] = 11;            // Or alter an existing element by assignment.
let empty = [];            // [] is an empty array with no elements.
empty.length               // => 0
// Arrays and objects can hold other arrays and objects:
let points = [             // An array with 2 elements.
    {x: 0, y: 0},          // Each element is an object.
    {x: 1, y: 1}
];
let data = {                 // An object with 2 properties
    trial1: [[1,2], [3,4]],  // The value of each property is an array.
    trial2: [[2,3], [4,5]]   // The elements of the arrays are arrays.
};
```

> [!note] 核心考点
> - 对象 = **字符串 → 值的映射**（name/value pairs，`{}` 包围）；数组 = **数字索引的有序列表**（`[]` 包围）。
> - 属性访问两种方式：`.` 和 `[]`。用 `[]` 时键是**表达式**（可用变量、含特殊字符的键）。
> - **赋值即创建**：`book.author = "Flanagan"` 在 `author` 不存在时**直接新建该属性**。
> - `?.`（**可选链，ES2020**）：`book.contents?.ch01?.sect1` 在任一环为 `null`/`undefined` 时**短路返回 `undefined`**，不抛错。

##### 1.3.3 表达式与运算符速览（p7-8）

```javascript
// Operators act on values (the operands) to produce a new value.
// Arithmetic operators are some of the simplest:
3 + 2                      // => 5: addition
3 - 2                      // => 1: subtraction
3 * 2                      // => 6: multiplication
3 / 2                      // => 1.5: division
points[1].x - points[0].x  // => 1: more complicated operands also work
"3" + "2"                  // => "32": + adds numbers, concatenates strings
// JavaScript defines some shorthand arithmetic operators
let count = 0;             // Define a variable
count++;                   // Increment the variable
count--;                   // Decrement the variable
count += 2;                // Add 2: same as count = count + 2;
count *= 3;                // Multiply by 3: same as count = count * 3;
count                      // => 6: variable names are expressions, too.
// Equality and relational operators test whether two values are equal,
// unequal, less than, greater than, and so on. They evaluate to true or false.
let x = 2, y = 3;          // These = signs are assignment, not equality tests
x === y                    // => false: equality
x !== y                    // => true: inequality
x < y                      // => true: less-than
x <= y                     // => true: less-than or equal
x > y                      // => false: greater-than
x >= y                     // => false: greater-than or equal
"two" === "three"          // => false: the two strings are different
"two" > "three"            // => true: "tw" is alphabetically greater than "th"
false === (x > y)          // => true: false is equal to false
// Logical operators combine or invert boolean values
(x === 2) && (y === 3)     // => true: both comparisons are true. && is AND
(x > 3) || (y < 3)         // => false: neither comparison is true. || is OR
!(x === y)                 // => true: ! inverts a boolean value
```

> [!warning] 易错点：`+` 是重载运算符
> `"3" + "2"` → `"32"`（**字符串拼接**），而 `3 + 2` → `5`。**只要有一个操作数是字符串，`+` 就走拼接**。这是 JS 最常见的坑之一（详见 §4.8.1）。
> 另外注意：上例中 `count` 依次 `0 → 1 → 0 → 2 → 6`（`++` 后 `--` 抵消，再 `+=2`、`*=3`）。

##### 1.3.4 语句与函数速览（p8-10）

```javascript
// Functions are parameterized blocks of JavaScript code that we can invoke.
function plus1(x) {        // Define a function named "plus1" with parameter "x"
    return x + 1;          // Return a value one larger than the value passed in
}                          // Functions are enclosed in curly braces
plus1(y)                   // => 4: y is 3, so this invocation returns 3+1
let square = function(x) { // Functions are values and can be assigned to vars
    return x * x;          // Compute the function's value
};                         // Semicolon marks the end of the assignment.
square(plus1(y))           // => 16: invoke two functions in one expression
```

**箭头函数（ES6）**：用 `=>` 分隔参数列表与函数体，最常用于**把匿名函数传给另一个函数**。

```javascript
const plus1 = x => x + 1;   // The input x maps to the output x + 1
const square = x => x * x;  // The input x maps to the output x * x
plus1(y)                    // => 4: function invocation is the same
square(plus1(y))            // => 16
```

**方法（method）与 `this`**：

```javascript
// When functions are assigned to the properties of an object, we call
// them "methods."  All JavaScript objects (including arrays) have methods:
let a = [];                // Create an empty array
a.push(1,2,3);             // The push() method adds elements to an array
a.reverse();               // Another method: reverse the order of elements
// We can define our own methods, too. The "this" keyword refers to the object
// on which the method is defined: in this case, the points array from earlier.
points.dist = function() { // Define a method to compute distance between points
    let p1 = this[0];      // First element of array we're invoked on
    let p2 = this[1];      // Second element of the "this" object
    let a = p2.x-p1.x;     // Difference in x coordinates
    let b = p2.y-p1.y;     // Difference in y coordinates
    return Math.sqrt(a*a + // The Pythagorean theorem
                     b*b); // Math.sqrt() computes the square root
};
points.dist()              // => Math.sqrt(2): distance between our 2 points
```

**控制结构**：

```javascript
// JavaScript statements include conditionals and loops using the syntax
// of C, C++, Java, and other languages.
function abs(x) {          // A function to compute the absolute value.
    if (x >= 0) {          // The if statement...
        return x;          // executes this code if the comparison is true.
    }                      // This is the end of the if clause.
    else {                 // The optional else clause executes its code if
        return -x;         // the comparison is false.
    }                      // Curly braces optional when 1 statement per clause.
}                          // Note return statements nested inside if/else.
abs(-10) === abs(10)       // => true
function sum(array) {      // Compute the sum of the elements of an array
    let sum = 0;           // Start with an initial sum of 0.
    for(let x of array) {  // Loop over array, assigning each element to x.
        sum += x;          // Add the element value to the sum.
    }                      // This is the end of the loop.
    return sum;            // Return the sum.
}
sum(primes)                // => 28: sum of the first 5 primes 2+3+5+7+11
function factorial(n) {    // A function to compute factorials
    let product = 1;       // Start with a product of 1
    while(n > 1) {         // Repeat statements in {} while expr in () is true
        product *= n;      // Shortcut for product = product * n;
        n--;               // Shortcut for n = n - 1
    }                      // End of loop
    return product;        // Return the product
}
factorial(4)               // => 24: 1*4*3*2
function factorial2(n) {   // Another version using a different loop
    let i, product = 1;    // Start with 1
    for(i=2; i <= n; i++)  // Automatically increment i from 2 up to n
        product *= i;      // Do this each time. {} not needed for 1-line loops
    return product;        // Return the factorial
}
factorial2(5)              // => 120: 1*2*3*4*5
```

> [!note] 表达式 vs 语句（§5 的核心区分）
> **表达式（expression）= 短语**：**计算出一个值**，但**不改变程序状态**。
> **语句（statement）= 完整句子**：**没有值**，但**会改变状态**。
> 用 `.`/`[]` 取属性或数组元素 —— 是表达式；变量声明、赋值、`if`/`while` —— 是语句。

##### 1.3.5 类的速览（p10）

```javascript
class Point {              // By convention, class names are capitalized.
    constructor(x, y) {    // Constructor function to initialize new instances.
        this.x = x;        // This keyword is the new object being initialized.
        this.y = y;        // Store function arguments as object properties.
    }                      // No return is necessary in constructor functions.
    distance() {           // Method to compute distance from origin to point.
        return Math.sqrt(  // Return the square root of x² + y².
            this.x * this.x +  // this refers to the Point object on which
            this.y * this.y    // the distance method is invoked.
        );
    }
}
// Use the Point() constructor function with "new" to create Point objects
let p = new Point(1, 1);   // The geometric point (1,1).
// Now use a method of the Point object p
p.distance()               // => Math.SQRT2
```

> [!warning] 易错点：JS 的 OOP ≠ 经典 OOP
> JavaScript 支持面向对象风格，但**与"经典"面向对象语言（Java/C++）显著不同**——它是**基于**原型**的继承**（原型来自 Self 语言，一等函数来自 Scheme）。第 9 章详述。
> 另注：**构造函数里不需要 `return`**（`new` 会自动返回新对象）。

##### 1.3.6 后续章节预告（p10-11）

| 章 | 一句话预告 |
|---|---|
| 10 Modules | 一个文件/脚本如何使用**其他文件里定义的函数和类** |
| 11 Standard Library | 所有 JS 程序可用的内置函数与类：**Map / Set**、**正则表达式**、**序列化** JS 数据结构等 |
| 12 Iterators and Generators | `for/of` 如何工作；**如何让自己的类可被 `for/of` 迭代**；生成器函数与 `yield` |
| 13 Asynchronous JavaScript | callback 与事件、**基于 **Promise** 的 API**、`async` / `await`。**核心语言本身不是异步的，但浏览器和 Node 中的异步 API 是默认形态** |
| 14 Metaprogramming | 面向"**写库给别人用**"的程序员的高级特性 |
| 15 Web Browsers | **全书最长的一章**：浏览器如何执行 JS + 最重要的浏览器 API |
| 16 Node | Node 宿主环境：**基本编程模型 + 最重要的数据结构与 API** |
| 17 Tools and Extensions | ESLint / Prettier / Jest / npm / 打包 / Babel / JSX / Flow |

#### 1.4 Example: Character Frequency Histograms（p11）

> [!tip] 复习建议
> 这是全书第一个**完整真实程序**：从 stdin 读文本 → 统计字符频率 → 打印 ASCII 直方图。**用到了 `class extends`、`Map`、`for/of`、`for await`、`async`、模板字符串、`Promise.then()`**——看不懂没关系，学完第 3-13 章再回头看，会发现全部能读懂。**建议把它当成本章的唯一自测题。**

**运行方式与真实输出**（分析自身源码）：

```bash
$ node charfreq.js < charfreq.js
T: ########### 11.22%
E: ########## 10.15%
R: ####### 6.68%
S: ###### 6.44%
A: ###### 6.16%
N: ###### 5.81%
O: ##### 5.45%
I: ##### 4.54%
H: #### 4.07%
C: ### 3.36%
L: ### 3.20%
U: ### 3.08%
/: ### 2.88%
```

**Example 1-1. Computing character frequency histograms with JavaScript**：

```javascript
/**
 * This Node program reads text from standard input, computes the frequency
 * of each letter in that text, and displays a histogram of the most
 * frequently used characters. It requires Node 12 or higher to run.
 *
 * In a Unix-type environment you can invoke the program like this:
 *    node charfreq.js < corpus.txt
 */
// This class extends Map so that the get() method returns the specified
// value instead of null when the key is not in the map
class DefaultMap extends Map {
    constructor(defaultValue) {
        super();                          // Invoke superclass constructor
        this.defaultValue = defaultValue; // Remember the default value
    }
    get(key) {
        if (this.has(key)) {              // If the key is already in the map
            return super.get(key);        // return its value from superclass.
        }
        else {
            return this.defaultValue;     // Otherwise return the default value
        }
    }
}
// This class computes and displays letter frequency histograms
class Histogram {
    constructor() {
        this.letterCounts = new DefaultMap(0);  // Map from letters to counts
        this.totalLetters = 0;                  // How many letters in all
    }
    // This function updates the histogram with the letters of text.
    add(text) {
        // Remove whitespace from the text, and convert to upper case
        text = text.replace(/\s/g, "").toUpperCase();
        // Now loop through the characters of the text
        for(let character of text) {
            let count = this.letterCounts.get(character); // Get old count
            this.letterCounts.set(character, count+1);    // Increment it
            this.totalLetters++;
        }
    }
    // Convert the histogram to a string that displays an ASCII graphic
    toString() {
        // Convert the Map to an array of [key,value] arrays
        let entries = [...this.letterCounts];
        // Sort the array by count, then alphabetically
        entries.sort((a,b) => {              // A function to define sort order.
            if (a[1] === b[1]) {             // If the counts are the same
                return a[0] < b[0] ? -1 : 1; // sort alphabetically.
            } else {                         // If the counts differ
                return b[1] - a[1];          // sort by largest count.
            }
        });
        // Convert the counts to percentages
        for(let entry of entries) {
            entry[1] = entry[1] / this.totalLetters*100;
        }
        // Drop any entries less than 1%
        entries = entries.filter(entry => entry[1] >= 1);
        // Now convert each entry to a line of text
        let lines = entries.map(
            ([l,n]) => `${l}: ${"#".repeat(Math.round(n))} ${n.toFixed(2)}%`
        );
        // And return the concatenated lines, separated by newline characters.
        return lines.join("\n");
    }
}
// This async (Promise-returning) function creates a Histogram object,
// asynchronously reads chunks of text from standard input, and adds those chunks to
// the histogram. When it reaches the end of the stream, it returns this histogram
async function histogramFromStdin() {
    process.stdin.setEncoding("utf-8"); // Read Unicode strings, not bytes
    let histogram = new Histogram();
    for await (let chunk of process.stdin) {
        histogram.add(chunk);
    }
    return histogram;
}
// This one final line of code is the main body of the program.
// It makes a Histogram object from standard input, then prints the histogram.
histogramFromStdin().then(histogram => { console.log(histogram.toString()); });
```

**代码要点拆解**：

| 行/结构 | 技术点 | 对应章节 |
|---|---|---|
| `class DefaultMap extends Map` | **继承内置类**；`get()` 覆写，key 不存在时返回 `this.defaultValue`（而非 `undefined`） | 第 9 章 |
| `super()` / `super.get(key)` | 子类构造函数**必须先调 `super()`**；`super.get()` 调父类方法 | 9.5 |
| `text.replace(/\s/g, "")` | **正则表达式** 全局删空白 | 11.3 |
| `for(let character of text)` | 字符串是**可迭代的**，`for/of` 逐字符 | 5.4.4 / 12 |
| `[...this.letterCounts]` | **展开运算符**把 Map 变成 `[key,value]` 数组 | 4.13.4 / 7.8 |
| `entries.sort((a,b) => ...)` | 排序：**计数相同按字母序，不同按计数降序** | 7.8 |
| `` `${l}: ${"#".repeat(n)} ${n.toFixed(2)}%` `` | **模板字符串** + `String.repeat()` + `Number.toFixed(2)` | 3.3 |
| `async function` + `for await` | **异步迭代**逐块读 stdin | 13.3 / 13.4 |
| `.then(histogram => console.log(...))` | `async` 函数返回 **Promise** | 13.2 |

> [!note] 核心考点
> - **要求 Node 12 或更高**（`for await` 需要）。
> - `process.stdin.setEncoding("utf-8")` —— 读**Unicode 字符串而不是字节**（否则拿到 Buffer）。
> - `DefaultMap` 的价值：**消除"key 不存在"的特判**，让 `add()` 可以直接 `count+1`。这是**用继承改造标准库**的典型手法。

#### 1.5 Summary（p14）

> [!note] 作者的阅读建议（原文要点）
> - 本书**自底向上**：注释、标识符、变量、类型 → 表达式、语句、对象、函数 → 类与模块。
> - 作者对书名里的 "definitive" 是认真的：**细节密度可能一开始让人不适**，但**真正精通 JavaScript 必须理解细节**。
> - **不必第一遍就逐字啃**：卡住就跳到下一节，等有了整体认识再回来攻克细节。

---

### 第 2 章 Lexical Structure（p15）

> [!abstract] 本章主线
> 词法结构 = **一门语言最低层的语法**：变量名长什么样、注释用什么分隔、语句之间怎么分隔。
> 六个主题：① 大小写敏感/空格/换行 ② 注释 ③ 字面量 ④ 标识符与保留字 ⑤ **Unicode** ⑥ **可选分号（ASI，最大的坑）**。

#### 2.1 The Text of a JavaScript Program（p15）

| 规则 | 说明 |
|---|---|
| **大小写敏感** | 关键字、变量、函数名及其他标识符**必须始终保持一致的大小写**。`while` 不能写成 `While` / `WHILE`；`online`、`Online`、`OnLine`、`ONLINE` 是 **4 个不同的变量名** |
| **忽略 token 之间的空格** | 大部分情况下也**忽略换行**（例外见 §2.6 的 ASI）→ 可以自由格式化与缩进 |
| 空白字符 | 除普通空格（`\u0020`）外，JS 还把**制表符、各种 ASCII 控制字符、各种 Unicode 空格字符**识别为空白 |
| 行终止符 | **换行（LF）、回车（CR）、回车+换行（CRLF）序列** |

> [!warning] 易错点
> "忽略换行"**不是绝对的**——§2.6 的自动分号插入（ASI）正是靠换行来推断语句结束，所以**换行位置会改变语义**。

#### 2.2 Comments（p16）

| 风格 | 语法 | 限制 |
|---|---|---|
| 单行 | `//` 到行尾 | — |
| 多行 | `/* ... */` | **可跨行，但不可嵌套** |

```javascript
// This is a single-line comment.
/* This is also a comment */  // and here is another comment.
/*
 * This is a multi-line comment. The extra * characters at the start of
 * each line are not a required part of the syntax; they just look cool!
 */
```

#### 2.3 Literals（p16）

**字面量（literal）** = 直接出现在程序里的数据值：

```javascript
12               // The number twelve
1.2              // The number one point two
"hello world"    // A string of text
'Hi'             // Another string
true             // A Boolean value
false            // The other Boolean value
null             // Absence of an object
```

> [!info] 交叉引用
> 数字与字符串字面量的完整细节见**第 3 章**（§3.2 数字、§3.3 文本）。

#### 2.4 Identifiers and Reserved Words（p16）

**标识符命名规则**：

| 位置 | 允许字符 |
|---|---|
| **首字符** | 字母、`_`（下划线）、`$`（美元符号） |
| **后续字符** | 字母、数字、`_`、`$` |

> [!note] 为什么数字不能做首字符
> 为了让 JavaScript **能轻易区分标识符与数字**（词法分析层面）。

```javascript
i
my_variable_name
v13
_dummy
$str
```

标识符的用途：命名**常量、变量、属性、函数、类**，以及**给某些循环提供标签**（label）。

##### 2.4.1 Reserved Words（p17）

**保留字（reserved words）分三类**（这是本书的重要澄清）：

| 类别 | 说明 | 例子 |
|---|---|---|
| **真·保留关键字** | **绝不能**用作常量/变量/函数/类名；**但都可以用作对象内属性名** | `if`、`while`、`for` |
| **上下文相关** | 只在**有限上下文**中使用、无语法歧义，**作为标识符完全合法** | `from`、`of`、`get`、`set` |
| **为兼容而"半保留"** | 为了向后兼容**不能完全保留**，何时能用作标识符有**复杂规则** | `let`（用 `var` 在 class 外声明时可作变量名；**在 class 内或用 `const` 声明时不行**） |

> [!tip] 作者给出的最简策略
> **避开下面所有这些词作标识符**，唯一例外：`from`、`set`、`target` —— 这三个**可以安全使用**，且**已在常见使用中**。

**完整保留字表（原文照录）**：

```text
as      const      export     get         null     target   void
async   continue   extends    if          of       this     while
await   debugger   false      import      return   throw    with
break   default    finally    in          set      true     yield
case    delete     for        instanceof  static   try
catch   do         from       let         super    typeof
class   else       function   new         switch   var
```

**为未来版本保留/受限的词**（当前语言未使用，但未来可能用）：

```text
enum  implements  interface  package  private  protected  public
```

> [!warning] 易错点：`arguments` 与 `eval`
> 由于历史原因，`arguments` 和 `eval` 在**某些情况下不允许作为标识符**，**最好完全避免使用**。

#### 2.5 Unicode（p17）

| 要点 | 说明 |
|---|---|
| 程序用 **Unicode 字符集**编写 | 字符串与注释中**可以使用任意 Unicode 字符** |
| 标识符 | 为了可移植性与易编辑，**惯例上只用 ASCII 字母和数字**；但语言本身**允许 Unicode 字母、数字和表意文字（但不允许 emoji）** |
| 实际效果 | 可以用数学符号和非英语单词做常量/变量名 |

```javascript
const π = 3.14;
const sí = true;
```

##### 2.5.1 Unicode Escape Sequences（p18）

**动机**：部分硬件/软件无法正确显示/输入/处理完整 Unicode 字符集 → JS 定义**只含 ASCII 的转义序列**。

| 形式 | 语法 | 位数 |
|---|---|---|
| 四位数形式 | `\u` + **恰好 4 个十六进制数字**（A-F 大小写均可） | 16 bit |
| 花括号形式（**ES6 新增**） | `\u{` + **1 到 6 个十六进制数字** + `}` | 支持超过 16 bit 的码点（如 **emoji**） |

```javascript
let café = 1; // Define a variable using a Unicode character
caf\u00e9     // => 1; access the variable using an escape sequence
caf\u{E9}     // => 1; another form of the same escape sequence
```

```javascript
console.log("\u{1F600}");  // Prints a smiley face emoji
```

**可出现的位置**：**字符串字面量、正则表达式字面量、标识符**（**但不能出现在语言关键字中**）。

> [!warning] 易错点：注释里的 Unicode 转义**不生效**
> Unicode 转义**可以出现在注释里**，但因为注释会被忽略，在该上下文中它们**只是被当作 ASCII 字符，不会被解释为 Unicode**。

##### 2.5.2 Unicode Normalization（p18）

**问题**：Unicode 允许**同一字符有多种编码方式**。例如 "é" 可以是：

| 编码 | 说明 |
|---|---|
| `\u00E9` | **单个** Unicode 字符 |
| `e` + `\u0301` | ASCII 的 "e" + **尖音符组合标记（combining mark）** |

```javascript
const café = 1;  // This constant is named "caf\u{e9}"
const café = 2;  // This constant is different: "cafe\u{301}"
café  // => 1: this constant has one value
café  // => 2: this indistinguishable constant has a different value
```

> [!warning] 严重易错点（反直觉）
> 两种编码在编辑器里**看起来完全一样**，但**二进制编码不同 → JavaScript 认为它们是不同的标识符** → 导致**极其混乱的程序**。
> **JavaScript 假定它解释的源码已经被规范化过，自己不做任何规范化。**
> **对策**：如果你打算在 JS 程序里用非 ASCII 字符，**必须确保编辑器或其他工具对你的源码做了 Unicode 规范化**。

#### 2.6 Optional Semicolons（p19）

> [!abstract] 本节是第 2 章最重要的考点
> JavaScript 用 `;` 分隔语句；**通常可以省略**（两个语句写在不同行时），也能省略程序末尾或 `}` 前的分号。
> 本书代码风格：**显式写分号**。另一种风格是**尽量省略**，只在必需处写。**无论选哪种，都必须理解以下细节。**

**基本规则**：

| 情况 | 能否省分号 |
|---|---|
| 两语句分行书写 | **通常可以省** |
| 两语句写在同一行（`a = 3; b = 4;`） | **第一个分号必需** |
| 程序末尾 / 下一个 token 是 `}` | **可以省** |

```javascript
a = 3;
b = 4;
```

```javascript
a = 3; b = 4;   // 这里的第一个分号不能省
```

**ASI（自动分号插入）的形式化规则**（含三个例外）：

> **JavaScript 并不把每个换行都当分号**：只有当**不加隐式分号就无法解析代码时**，才把换行当分号。
> 更正式地说：**如果下一个非空格字符无法被解释为当前语句的延续，JS 就把换行当分号。**

```javascript
let a
a
=
3
console.log(a)
```

JS 解释为：

```javascript
let a; a = 3; console.log(a);
```

**推导过程**（原文解释）：
- 第一个换行被当分号，因为**不加分号无法解析 `let a a`**。
- 第二个 `a` 本可以单独成语句 `a;`，但 JS **不把第二个换行当分号**，因为**它可以继续解析成更长的语句 `a = 3;`**。

> [!warning] 陷阱 1：行首是 `(`
> ```javascript
> let y = x + f
> (a+b).toString()
> ```
> **看起来是两条语句**，但第二行的括号可被解释为**对第一行的 `f` 的函数调用**，JS 实际解释为：
> ```javascript
> let y = x + f(a+b).toString();
> ```
> 这**大概率不是作者本意**。要当两条语句，**必须显式写分号**。

> [!warning] 陷阱 2（通用规则）：行首字符
> **一般而言，如果一条语句以 `(`, `[`, `/`, `+`, `-` 开头，就有可能被解释为前一条语句的延续。**
> - 以 `/`、`+`、`-` 开头的语句**实践中很少见**；
> - 以 `(` 和 `[` 开头的语句**相当常见**（至少在某些 JS 编程风格中）。
>
> **防御性写法**：在这类语句**行首放一个分号**，这样即使前一条语句被修改、原本的分号被删掉，它也能继续正确工作：
> ```javascript
> let x = 0                         // Semicolon omitted here
> ;[x,x+1,x+2].forEach(console.log) // Defensive ; keeps this statement separate
> ```

**三个例外（必须背下来）**：

| # | 例外 | 规则 | 后果 |
|---|---|---|---|
| **1** | `return`、`throw`、`yield`、`break`、`continue` | 这些语句**常单独出现，但有时后跟标识符或表达式**。如果**换行出现在这些词之后（在任何其他 token 之前）**，JS **永远把该换行解释为分号** | `return` / `true;` 被当成 `return; true;` |
| **2** | `++` 和 `--` | 既可作前缀也可作后缀。**若要作后缀操作符，必须与所作用的表达式写在同一行** | — |
| **3** | 箭头函数 | **`=>` 箭头本身必须与参数列表在同一行** | — |

```javascript
return
true;
// JavaScript assumes you meant:  return; true;
// However, you probably meant:   return true;
```

> [!warning] 最致命的坑
> **绝不能在 `return`、`break`、`continue` 与后面的表达式之间插入换行**。如果插了，代码会以**不明显的方式失败，且极难调试**。

#### 2.7 Summary（p21）

- 本章讲的是**最低层的写法规则**；下一章上升一层，介绍**原始类型与值**（数字、字符串等）——它们是 JS 程序的**基本计算单元**。

---

### 第 3 章 Types, Values, and Variables（p23）

> [!abstract] 本章主线
> **类型** = 一门语言能表示和操作的值的种类；**变量** = 值的具名引用。
> 章节地图：`3.1` 概览与定义 → `3.2` 数字 → `3.3` 文本 → `3.4` 布尔 → `3.5` `null`/`undefined` → `3.6` `Symbol` → `3.7` 全局对象 → `3.8` **不可变原始值 vs 可变对象引用** → `3.9` **类型转换** → `3.10` 变量声明与赋值 → `3.11` 小结。

#### 3.1 Overview and Definitions（p23）

**JS 类型的两大分类**：

| 类别 | 成员 | 是否可变 | 章节 |
|---|---|---|---|
| **原始类型（primitive types）** | number、string、boolean、**symbol**、**null**、**undefined** | **不可变** | 3.2 / 3.3 / 3.4 / 3.6 / 3.5 |
| **对象类型（object types）** | 除上述之外的一切**都是对象** | **可变** | 第 6 章 |

> [!note] 关键定义（原文照录）
> - **对象（object）** = **属性（property）的集合**，每个属性有**一个名字和一个值**（值可以是原始值，也可以是另一个对象）。
> - **普通 JS 对象** = **无序的具名值集合**。
> - **数组（array）** = 一种**特殊对象**，表示**有序的编号值集合**；有**专用语法**和**区别于普通对象的特殊行为**（第 7 章）。

**其余内置对象类型一览**（全部在第 11 章）：

| 类型 | 用途 |
|---|---|
| `Set` | **值的集合** |
| `Map` | **键到值的映射** |
| 各种"**typed array**"类型 | 便于对**字节数组和其他二进制数据**进行操作 |
| `RegExp` | **文本模式**，支持复杂的匹配/搜索/替换（**正则表达式**） |
| `Date` | **日期与时间**，支持基本日期运算 |
| `Error` 及其子类型 | 执行 JS 代码时可能出现的错误 |

> [!warning] 易错点：`null` / `undefined` 的地位
> 二者是**原始值**，但**不是数字、字符串或布尔值**；**每个通常被视为其自身特殊类型的唯一成员**。
> 另外：**`null` 和 `undefined` 是唯二不能调用方法的值**——数字、字符串、布尔、symbol **表现得好像有方法**（其实只有对象才有方法）。

**函数与类不是"语法"，而是"值"**：

| 要点 | 说明 |
|---|---|
| 与静态语言的差异 | 在 JS 中，**函数和类不只是语言语法的一部分，它们本身就是可被程序操作的值** |
| 它们的本质 | **一种特殊的对象**（非原始值即对象） |
| 章节 | 第 8 章（函数）、第 9 章（类） |

**垃圾回收（Garbage Collection）**：

- JS 解释器执行**自动垃圾回收**做内存管理 → 程序员**一般无需关心对象的销毁或释放**。
- **判定标准**：当一个值**不再可达**（程序**没有任何方式再引用它**）时，解释器知道它永不再被使用，**自动回收其占用的内存**。
- ⚠️ 程序员有时**需要注意**：**确保值不会无意中保持可达**（从而不可回收）**超过必要的时间**——即**内存泄漏**问题。

**面向对象风格**：

```javascript
a.sort();       // The object-oriented version of sort(a).
```

> [!note] 核心考点
> JS 是**面向对象风格**的：**不是**定义全局函数去操作各类型的值，而是**类型自己定义方法**来操作值。
> 例：排序数组 `a` 不是 `sort(a)`，而是**调用 `a` 的 `sort()` 方法**。

**可变性（mutability）**：

| 类别 | 成员 | 说明 |
|---|---|---|
| **可变（mutable）** | 对象、数组 | 程序**可以改变对象属性值和数组元素的值** |
| **不可变（immutable）** | number、boolean、symbol、`null`、`undefined` | **"改变一个数字的值"这种说法本身就没意义** |
| **不可变（反直觉）** | **string** | 字符串**可以看成字符数组**，你可能以为它可变；**但 JS 中字符串不可变**——可以访问任意索引的文本，但**JS 没有提供任何方式修改已有字符串的文本** |

详见 §3.8。

**自由类型转换**：

- JS **大方地（liberally）** 把值从一种类型转成另一种：期待字符串却给了数字 → **自动转成字符串**；期待布尔却给了非布尔 → **相应转换**。规则见 §3.9。
- 这种自由转换**影响相等性的定义**：`==` **会执行类型转换**（§3.9.1）。
- ⚠️ **实践中 `==` 已被弃用（deprecated），推荐严格相等 `===`，它不做类型转换**。（详见 §4.9.1）

**常量与变量**：

| 声明方式 | 适用 |
|---|---|
| `const` | **常量** |
| `let` | **变量**（现代写法） |
| `var` | **旧式 JS 代码** |

> [!note] 核心考点
> **JavaScript 的常量和变量是无类型（untyped）的**：**声明时不指定将来会赋什么类型的值**。声明与赋值见 §3.10。

#### 3.2 Numbers（p25）

**Number 类型的本质**：

| 属性 | 值 |
|---|---|
| 格式 | **IEEE 754 标准定义的 64 位浮点格式**¹ |
| 可表示最大值 | $\pm 1.7976931348623157 \times 10^{308}$ |
| 可表示最小值 | $\pm 5 \times 10^{-324}$ |
| **可精确表示的整数范围** | $-9{,}007{,}199{,}254{,}740{,}992\ (-2^{53})$ 到 $9{,}007{,}199{,}254{,}740{,}992\ (2^{53})$，**含端点** |

> [!note] 脚注 1（原文）
> 这是 **Java、C++ 和大多数现代编程语言中 `double` 类型的格式**。

> [!warning] 易错点：整数精度与 32 位运算的混合
> - 使用**超过 $2^{53}$ 的整数**时，**尾数可能丢精度**。
> - **某些运算是用 32 位整数执行的**（如**数组索引**和第 4 章的**位运算符**）。
> - 若需**精确表示更大的整数** → 见 §3.2.5（`BigInt`）。

**numeric literal（数字字面量）** = **直接出现在 JS 程序中的数字**。注意：**任何数字字面量前都可以加负号 `-` 使其为负**。

##### 3.2.1 Integer Literals（p26）

| 进制 | 前缀 | 例子 |
|---|---|---|
| 十进制（base-10） | 无（数字序列） | `0`、`3`、`10000000` |
| 十六进制（base-16） | `0x` / `0X` | `0xff` → 255（`15*16 + 15`）；`0xBADCAFE` → 195939070 |
| 二进制（base-2，**ES6+**） | `0b` / `0B` | `0b10101` → 21（`1*16 + 0*8 + 1*4 + 0*2 + 1*1`） |
| 八进制（base-8，**ES6+**） | `0o` / `0O` | `0o377` → 255（`3*64 + 7*8 + 7*1`） |

> [!note] 十六进制数字
> 十六进制数字 = `0`-`9` 或 `a`/`A` 到 `f`/`F`（表示 **10 到 15**）。

##### 3.2.2 Floating-Point Literals（p26）

**语法（书给的最简洁形式）**：

```text
[digits][.digits][(E|e)[(+|-)]digits]
```

| 要素 | 说明 |
|---|---|
| 小数点形式 | 整数部分 + 小数点 + 小数部分 |
| **指数记数法** | 实数 + `e`（或 `E`）+ **可选正负号** + 整数指数 = **该实数乘以 10 的指数次幂** |

```javascript
3.14
2345.6789
.333333333333333333
6.02e23        // 6.02 × 10²³
1.4738223E-32  // 1.4738223 × 10⁻³²
```

**数字分隔符（Separators in Numeric Literals）**：

```javascript
let billion = 1_000_000_000;   // Underscore as a thousands separator.
let bytes = 0x89_AB_CD_EF;     // As a bytes separator.
let bits = 0b0001_1101_0111;   // As a nibble separator.
let fraction = 0.123_456_789;  // Works in the fractional part, too.
```

> [!warning] 版本状态标注（原文如实说明，重要）
> **截至本书写作时（2020 年初），数字字面量中的下划线尚未被正式标准化为 JavaScript 的一部分**。但它**处于标准化流程的后期阶段**，并且**已被所有主流浏览器和 Node 实现**。

##### 3.2.3 Arithmetic in JavaScript（p27）

**算术运算符**：`+` 加、`-` 减、`*` 乘、`/` 除、`%` **取模（除后的余数）**；**ES2016 新增 `**` 求幂**。完整细节见第 4 章。

**`Math` 对象常用函数与常量**（原样保留）：

```javascript
Math.pow(2,53)           // => 9007199254740992: 2 to the power 53
Math.round(.6)           // => 1.0: round to the nearest integer
Math.ceil(.6)            // => 1.0: round up to an integer
Math.floor(.6)           // => 0.0: round down to an integer
Math.abs(-5)             // => 5: absolute value
Math.max(x,y,z)          // Return the largest argument
Math.min(x,y,z)          // Return the smallest argument
Math.random()            // Pseudo-random number x where 0 <= x < 1.0
Math.PI                  // π: circumference of a circle / diameter
Math.E                   // e: The base of the natural logarithm
Math.sqrt(3)             // => 3**0.5: the square root of 3
Math.pow(3, 1/3)         // => 3**(1/3): the cube root of 3
Math.sin(0)              // Trigonometry: also Math.cos, Math.atan, etc.
Math.log(10)             // Natural logarithm of 10
Math.log(100)/Math.LN10  // Base 10 logarithm of 100
Math.log(512)/Math.LN2   // Base 2 logarithm of 512
Math.exp(3)              // Math.E cubed
```

**ES6 新增的 `Math` 函数**：

```javascript
Math.cbrt(27)    // => 3: cube root
Math.hypot(3, 4) // => 5: square root of sum of squares of all arguments
Math.log10(100)  // => 2: Base-10 logarithm
Math.log2(1024)  // => 10: Base-2 logarithm
Math.log1p(x)    // Natural log of (1+x); accurate for very small x
Math.expm1(x)    // Math.exp(x)-1; the inverse of Math.log1p()
Math.sign(x)     // -1, 0, or 1 for arguments <, ==, or > 0
Math.imul(2,3)   // => 6: optimized multiplication of 32-bit integers
Math.clz32(0xf)  // => 28: number of leading zero bits in a 32-bit integer
Math.trunc(3.9)  // => 3: convert to an integer by truncating fractional part
Math.fround(x)   // Round to nearest 32-bit float number
Math.sinh(x)     // Hyperbolic sine. Also Math.cosh(), Math.tanh()
Math.asinh(x)    // Hyperbolic arcsine. Also Math.acosh(), Math.atanh()
```

**溢出 / 下溢 / 除零 —— JS 不报错**：

| 情形 | 结果 |
|---|---|
| **溢出（overflow）**：结果大于最大可表示数 | `Infinity` |
| **负溢出**：负值的绝对值大于最大可表示负数的绝对值 | `-Infinity` |
| **无穷的运算** | 加减乘除任何值 → 仍是无穷（**符号可能反转**） |
| **下溢（underflow）**：结果比最小可表示数更接近 0 | 返回 **`0`** |
| **负数下溢** | 返回特殊值 **"负零"（negative zero）**——**几乎与常规零无法区分**，JS 程序员**极少需要检测它** |
| **除零** | **不是错误**，返回 `Infinity` 或 `-Infinity` |
| ⚠️ **唯一例外：零除以零** | 没有良定义的值 → **`NaN`** |

**`NaN` 的产生场景**：`0/0`、无穷除以无穷、**对负数开平方**、**用无法转成数字的非数字操作数做算术运算**。

```javascript
Infinity                    // A positive number too big to represent
Number.POSITIVE_INFINITY    // Same value
1/0                         // => Infinity
Number.MAX_VALUE * 2        // => Infinity; overflow
-Infinity                   // A negative number too big to represent
Number.NEGATIVE_INFINITY    // The same value
-1/0                        // => -Infinity
-Number.MAX_VALUE * 2       // => -Infinity
NaN                         // The not-a-number value
Number.NaN                  // The same value, written another way
0/0                         // => NaN
Infinity/Infinity           // => NaN
Number.MIN_VALUE/2          // => 0: underflow
-Number.MIN_VALUE/2         // => -0: negative zero
-1/Infinity                 // -> -0: also negative 0
-0
// The following Number properties are defined in ES6
Number.parseInt()       // Same as the global parseInt() function
Number.parseFloat()     // Same as the global parseFloat() function
Number.isNaN(x)         // Is x the NaN value?
Number.isFinite(x)      // Is x a number and finite?
Number.isInteger(x)     // Is x an integer?
Number.isSafeInteger(x) // Is x an integer -(2**53) < x < 2**53?
Number.MIN_SAFE_INTEGER // => -(2**53 - 1)
Number.MAX_SAFE_INTEGER // => 2**53 - 1
Number.EPSILON          // => 2**-52: smallest difference between numbers
```

> [!warning] 必背易错点：`NaN` 不等于任何值，**包括它自己**
> **不能写 `x === NaN` 来判断 `x` 是否为 `NaN`**（永远是 `false`）。必须写 **`x != x`** 或 **`Number.isNaN(x)`**。
> 这两个表达式**当且仅当** `x` 的值为全局常量 `NaN` 时为 `true`。

> [!note] `isNaN` / `isFinite` 的全局版 vs `Number` 版（易混，必背）
> | 函数 | 语义 |
> |---|---|
> | 全局 `isNaN()` | 参数是 `NaN`，**或**是**无法转成数字的非数字值** → `true`（**会做类型转换**） |
> | `Number.isNaN(x)` | **仅当** `x` 就是 `NaN` 值 → `true`（**不做转换**） |
> | 全局 `isFinite()` | 参数是，**或可转换成**，有限数字 → `true`（**会做类型转换**） |
> | `Number.isFinite(x)` | `x` 是数字**且不是** `NaN`、`Infinity`、`-Infinity` → `true`（**不做转换**） |

> [!warning] 易错点：负零（negative zero）
> 负零**与正零相等**，**即使用严格相等 `===` 判断也是 `true`** → 二者**几乎无法区分**，**唯一例外是作除数时**：
> ```javascript
> let zero = 0;         // Regular zero
> let negz = -0;        // Negative zero
> zero === negz         // => true: zero and negative zero are equal
> 1/zero === 1/negz     // => false: Infinity and -Infinity are not equal
> ```
> **检测负零的唯一方法**：看 `1/x` 是 `Infinity` 还是 `-Infinity`（即 `Object.is(x, -0)`）。

> [!warning] 原文笔误标注
> 书中注释 `Number.isSafeInteger(x) // Is x an integer -(2**53) < x < 2**53?` **与紧随其后的 `Number.MIN_SAFE_INTEGER // => -(2**53 - 1)` 不一致**。
> 按规范，**安全整数区间是 $-(2^{53}-1) \le x \le 2^{53}-1$**（即 `MIN_SAFE_INTEGER = -(2**53 - 1)`、`MAX_SAFE_INTEGER = 2**53 - 1`）。**以后面两条常量为准**，该行注释是作者的笔误。

##### 3.2.4 Binary Floating-Point and Rounding Errors（p28）

> [!note] 核心事实（原文给出精确数字）
> 实数是无限多的，但 **JavaScript 浮点格式能精确表示的只有有限个 —— 确切地说是 `18,437,736,874,454,810,627` 个**。
> 因此当你处理实数时，**这个数的表示往往只是真实值的近似**。

**为什么"简单的小数"表示不了**：

| 能精确表示 | 不能精确表示 |
|---|---|
| 二进制分数：`1/2`、`1/8`、`1/1024` | **十进制分数：`1/10`、`1/100` ……**（尤其做金融计算时最常用的那些） |

```javascript
let x = .3 - .2;    // thirty cents minus 20 cents
let y = .2 - .1;    // twenty cents minus 10 cents
x === y             // => false: the two values are not the same!
x === .1            // => false: .3-.2 is not equal to .1
y === .1            // => true: .2-.1 is equal to .1
```

> [!warning] 易错点 + 认知纠正
> - **这不是 JavaScript 的专属问题**：**任何使用二进制浮点数的编程语言**都受影响。
> - `x` 和 `y` **彼此非常接近，也非常接近正确值**，计算结果**对几乎所有用途都足够**；**问题只在尝试比较相等性时才会暴露**。
> - **对策**：如果浮点近似对你的程序有问题，考虑**使用缩放整数（scaled integers）**。例如：**用整数"分"而不是小数"元"来处理金额**。

##### 3.2.5 Arbitrary Precision Integers with BigInt（p29）

> [!tip] `BigInt` 是 ES2020 的新数值类型，本书写作时的实现状态（2020 年初）
> | 平台 | 状态 |
> |---|---|
> | **Chrome** | 已实现 |
> | **Firefox** | 已实现 |
> | **Edge** | 已实现 |
> | **Node** | 已实现 |
> | **Safari** | **实现中（in progress）** |

**设计动机**：`BigInt` 主要是为了**表示 64 位整数**——这对**与许多其他编程语言和 API 兼容**是必需的。但 `BigInt` 值**可以有数千甚至数百万位**（如果你需要处理那么大的数）。

> [!warning] 安全警告（原文明确）
> **`BigInt` 的实现不适合用于密码学（cryptography）**，因为它们**不试图防御时序攻击（timing attacks）**。

**字面量与转换**：

```javascript
1234n                // A not-so-big BigInt literal
0b111111n            // A binary BigInt
0o7777n              // An octal BigInt
0x8000000000000000n  // => 2n**63n: A 64-bit integer
```

| 规则 | 说明 |
|---|---|
| 写法 | **数字串 + 小写字母 `n`** |
| 默认进制 | base 10；可用 `0b`、`0o`、`0x` 前缀表示二/八/十六进制 |
| 转换函数 | `BigInt()` 可把**常规数字或字符串**转成 BigInt |

```javascript
BigInt(Number.MAX_SAFE_INTEGER)     // => 9007199254740991n
let string = "1" + "0".repeat(100); // 1 followed by 100 zeros.
BigInt(string)                      // => 10n**100n: one googol
```

**BigInt 算术**：与常规数字一样，**唯一区别是除法会丢弃余数并向零取整（round down toward zero）**。

```javascript
1000n + 2000n  // => 3000n
3000n - 2000n  // => 1000n
2000n * 3000n  // => 6000000n
3000n / 997n   // => 3n: the quotient is 3
3000n % 997n   // => 9n: and the remainder is 9
(2n ** 131071n) - 1n  // A Mersenne prime with 39457 decimal digits
```

> [!warning] 必背易错点：**BigInt 与 number 不能混用算术运算符**
> 标准 `+`、`-`、`*`、`/`、`%`、`**` 都能用于 BigInt，但**不允许把 BigInt 操作数与常规 number 操作数混合**。
> **为什么**（原文的推理，值得理解）：
> - 如果一种数值类型比另一种"更通用"，就能定义混合运算返回更通用的类型。
> - 但**两者互不包含**：BigInt 能表示极大的值 → **比常规数字更通用**；但 BigInt **只能表示整数** → **常规 number 更通用**。
> - **没有办法解决这个问题**，所以 JavaScript **干脆不允许混合操作数**。

> [!note] 对比：比较运算符**可以**混用
> ```javascript
> 1 < 2n     // => true
> 2 > 1n     // => true
> 0 == 0n    // => true
> 0 === 0n   // => false: the === checks for type equality as well
> ```
> 另：**位运算符**（§4.8.3）**一般可以**用于 BigInt 操作数；但 **`Math` 对象的所有函数都不接受 BigInt 操作数**。

##### 3.2.6 Dates and Times（p30）

```javascript
let timestamp = Date.now();  // The current time as a timestamp (a number).
let now = new Date();        // The current time as a Date object.
let ms = now.getTime();      // Convert to a millisecond timestamp.
let iso = now.toISOString(); // Convert to a string in standard format.
```

| 要点 | 说明 |
|---|---|
| `Date` 是**对象**，但也有**数字表示** | **时间戳（timestamp）** = **自 1970 年 1 月 1 日起经过的毫秒数** |
| 详述 | §11.4 |
| 再次出现 | §3.9.3（**对象到原始值的类型转换**——`Date` 是特例） |

#### 3.3 Text（p32）

> [!note] 字符串的精确定义（原文照录，必背）
> **字符串 = 不可变的、有序的 16 位值序列**，每个值通常表示一个 Unicode 字符。
> - **字符串的长度 = 它包含的 16 位值的个数**。
> - **零基索引**：第一个 16 位值在位置 0，第二个在位置 1……
> - **空串 = 长度为 0 的字符串**。
> - **JavaScript 没有表示"单个字符"的特殊类型** —— 要表示单个 16 位值，**就用长度为 1 的字符串**。

**Characters, Codepoints, and JavaScript Strings**（UTF-16 与代理对）：

| 概念 | 说明 |
|---|---|
| 编码 | JS 使用 Unicode 字符集的 **UTF-16 编码**；JS 字符串是**无符号 16 位值序列** |
| 常用字符 | 来自**基本多文种平面（BMP）**的字符，码点**能装进 16 位** → **用字符串的一个元素表示** |
| 码点超 16 位的字符 | 按 UTF-16 规则编码为**两个 16 位值的序列**，称为**代理对（surrogate pair）** |
| 后果 | **长度为 2 的 JS 字符串可能只表示一个 Unicode 字符** |

```javascript
let euro = "€";
let love = "❤";
euro.length   // => 1: this character has one 16-bit element
love.length   // => 2: UTF-16 encoding of ❤ is "\ud83d\udc99"
```

> [!warning] 重要易错点（原文强调）
> **大多数 JS 字符串操作方法操作的是 16 位值，而不是字符**：
> - **不特殊处理代理对**；
> - **不对字符串做规范化**；
> - **甚至不保证字符串是合法的 UTF-16**。
>
> **唯一的例外（ES6）**：**字符串是可迭代的**，用 **`for/of` 循环或 `...` 展开运算符**时，迭代的是**真实字符**，而不是 16 位值。

##### 3.3.1 String Literals（p33）

| 定界符 | 说明 |
|---|---|
| `'...'` | 单引号 |
| `"..."` | 双引号 |
| `` `...` `` | **反引号（ES6）**，支持**表达式插值**，见 §3.3.4 |

```javascript
""  // The empty string: it has zero characters
'testing'
"3.14"
'name="myform"'
"Wouldn't you prefer O'Reilly's book?"
"τ is the ratio of a circle's circumference to its radius"
`"She said 'hi'", he said.`
```

**多行字符串的三种写法**：

| 写法 | 版本 | 换行是否进入字符串 |
|---|---|---|
| `'two\nlines'`（用 `\n`） | 全部 | **是**（显式转义） |
| **行末加反斜杠 `\`** | **ES5 起** | **否**——**反斜杠和其后的行终止符都不属于字符串字面量** |
| **反引号模板字符串** | **ES6** | **是**——**行终止符是字符串字面量的一部分** |

```javascript
// A string representing 2 lines written on one line:
'two\nlines'
// A one-line string written on 3 lines:
"one\
 long\
 line"
// A two-line string written on two lines:
`the newline character at the end of this line
is included literally in this string`
```

> [!warning] 历史限制 + 引号混用陷阱
> - **最初版本的 JavaScript 要求字符串字面量必须写在一行**，所以常见老代码用 `+` 拼接多个单行字符串。
> - **用单引号定界时必须小心英文缩写和所有格**（如 `can't`、`O'Reilly's`）——**撇号就是单引号字符**，必须用 `\` **转义**。

```html
<button onclick="alert('Thank you')">Click Me</button>
```

> [!tip] 客户端 JS 的引号惯例
> JS 代码里可能含 HTML 字符串，HTML 代码里可能含 JS 字符串，**两者都用单引号或双引号定界**。
> **对策：JS 用一种引号风格，HTML 用另一种。**（上例：JS 用单引号 `'Thank you'`，HTML 属性用双引号。）

##### 3.3.2 Escape Sequences in String Literals（p34）

**Table 3-1. JavaScript escape sequences**（原表完整照录）：

| Sequence | Character represented |
|---|---|
| `\0` | The NUL character (`\u0000`) |
| `\b` | Backspace (`\u0008`) |
| `\t` | Horizontal tab (`\u0009`) |
| `\n` | Newline (`\u000A`) |
| `\v` | Vertical tab (`\u000B`) |
| `\f` | Form feed (`\u000C`) |
| `\r` | Carriage return (`\u000D`) |
| `\"` | Double quote (`\u0022`) |
| `\'` | Apostrophe or single quote (`\u0027`) |
| `\\` | Backslash (`\u005C`) |
| `\xnn` | The Unicode character specified by the **two** hexadecimal digits `nn` |
| `\unnnn` | The Unicode character specified by the **four** hexadecimal digits `nnnn` |
| `\u{n}` | The Unicode character specified by the codepoint `n`, where `n` is **one to six** hexadecimal digits between `0` and `10FFFF` (**ES6**) |

```javascript
'You\'re right, it can\'t be a quote'
```

```javascript
\xA9   // 版权符号（Unicode 编码 A9）
\u03c0 // π
\u{1f600} // “grinning face” emoji
```

> [!warning] 未定义转义的处理
> 如果 `\` 后的字符**不在 Table 3-1 中**，**反斜杠被直接忽略**（未来的语言版本当然可能定义新的转义序列）。例如 **`\#` 等同于 `#`**。

> [!warning] 原文不一致标注
> §3.3.2 正文说 `\u` 转义"**四个十六进制数字**，或**花括号中 1 到 5 位数字**"；而 Table 3-1 写的是**"one to six hexadecimal digits between 0 and 10FFFF"**。
> 两处**不一致**。`10FFFF` 需要 **6 位**十六进制数字，因此**以 Table 3-1 为准**（且与 §2.5.1 的"1 到 6 位"一致），§3.3.2 正文的"one to five"应属笔误。

##### 3.3.3 Working with Strings（p35）

**拼接与比较**：

```javascript
let msg = "Hello, " + "world";   // Produces the string "Hello, world"
let greeting = "Welcome to my blog," + " " + name;
```

| 操作 | 规则 |
|---|---|
| `+` | **数字相加，字符串拼接（把第二个追加到第一个）** |
| `===` / `!==` | **当且仅当由完全相同的 16 位值序列组成时相等** |
| `<`、`<=`、`>`、`>=` | **简单地比较 16 位值**（更强的**区域感知**比较与排序见 §11.7.3） |

**字符串 API 全景**（原样保留）：

```javascript
let s = "Hello, world"; // Start with some text.
// Obtaining portions of a string
s.substring(1,4)        // => "ell": the 2nd, 3rd, and 4th characters.
s.slice(1,4)            // => "ell": same thing
s.slice(-3)             // => "rld": last 3 characters
s.split(", ")           // => ["Hello", "world"]: split at delimiter string
```

```javascript
// Searching a string
s.indexOf("l")          // => 2: position of first letter l
s.indexOf("l", 3)       // => 3: position of first "l" at or after 3
s.indexOf("zz")         // => -1: s does not include the substring "zz"
s.lastIndexOf("l")      // => 10: position of last letter l
// Boolean searching functions in ES6 and later
s.startsWith("Hell")    // => true: the string starts with these
s.endsWith("!")         // => false: s does not end with that
s.includes("or")        // => true: s includes substring "or"
// Creating modified versions of a string
s.replace("llo", "ya")  // => "Heya, world"
s.toLowerCase()         // => "hello, world"
s.toUpperCase()         // => "HELLO, WORLD"
s.normalize()           // Unicode NFC normalization: ES6
s.normalize("NFD")      // NFD normalization. Also "NFKC", "NFKD"
// Inspecting individual (16-bit) characters of a string
s.charAt(0)             // => "H": the first character
s.charAt(s.length-1)    // => "d": the last character
s.charCodeAt(0)         // => 72: 16-bit number at the specified position
s.codePointAt(0)        // => 72: ES6, works for codepoints > 16 bits
// String padding functions in ES2017
"x".padStart(3)         // => "  x": add spaces on the left to a length of 3
"x".padEnd(3)           // => "x  ": add spaces on the right to a length of 3
"x".padStart(3, "*")    // => "**x": add stars on the left to a length of 3
"x".padEnd(3, "-")      // => "x--": add dashes on the right to a length of 3
// Space trimming functions. trim() is ES5; others ES2019
" test ".trim()         // => "test": remove spaces at start and end
" test ".trimStart()    // => "test ": remove spaces on left. Also trimLeft
" test ".trimEnd()      // => " test": remove spaces on right. Also trimRight
// Miscellaneous string methods
s.concat("!")           // => "Hello, world!": just use + operator instead
"<>".repeat(5)          // => "<><><><><>": concatenate n copies. ES6
```

**方法按版本与功能归类（便于记忆）**：

| 类别 | 方法 | 版本 |
|---|---|---|
| 取子串 | `substring()`、`slice()`（`slice` 支持**负索引**）、`split()` | — |
| 搜索（返回位置） | `indexOf()`（可带起始位置）、`lastIndexOf()`；**找不到返回 `-1`** | — |
| 布尔搜索 | `startsWith()`、`endsWith()`、`includes()` | **ES6** |
| 生成新串 | `replace()`、`toLowerCase()`、`toUpperCase()`、`normalize()`（`NFC`/`NFD`/`NFKC`/`NFKD`） | `normalize` = **ES6** |
| 单字符检查 | `charAt()`、`charCodeAt()`（16 位）、`codePointAt()`（**>16 位，ES6**） | — |
| 填充 | `padStart()`、`padEnd()`（可指定填充字符） | **ES2017** |
| 去空白 | `trim()`（**ES5**）、`trimStart()`/`trimLeft()`、`trimEnd()`/`trimRight()`（**ES2019**） | — |
| 其他 | `concat()`（作者建议**直接用 `+`**）、`repeat(n)`（**ES6**） | — |

> [!warning] 易错点：字符串不可变
> **`replace()`、`toUpperCase()` 这类方法返回新字符串，并不修改调用它们的字符串。**

**字符串当只读数组用**：

```javascript
let s = "hello, world";
s[0]                  // => "h"
s[s.length-1]         // => "d"
```

可以用**方括号**代替 `charAt()` 访问单个字符（16 位值）。

##### 3.3.4 Template Literals（p37）

```javascript
let s = `hello world`;
```

**求值规则**：反引号字符串的最终值 = **求值所有内嵌表达式 → 把表达式的值转成字符串 → 与反引号内的字面字符组合**。

```javascript
let name = "Bill";
let greeting = `Hello ${ name }.`;  // greeting == "Hello Bill."
```

| 要点 | 说明 |
|---|---|
| `${` 与匹配的 `}` 之间 | **被解释为 JavaScript 表达式** |
| 花括号之外 | 普通字符串字面量文本 |
| 表达式数量 | **任意多个** |
| 转义字符 | 可用**普通字符串的所有转义字符** |
| 跨行 | **可跨任意多行，无需特殊转义** |

```javascript
let errorMessage = `\
\u2718 Test failure at ${filename}:${linenumber}:
${exception.message}
Stack trace:
${exception.stack}
`;
```

> [!note] 首行反斜杠的作用
> 第一行的 **`\` 转义了开头的换行**，使得结果字符串**以 Unicode ✘ 字符（`\u2718`）开头，而不是换行**。

**带标签的模板字面量（Tagged template literals）**：

- 如果**函数名（或"标签"）紧挨着出现在开头的反引号之前**，则**模板字面量中的文本和各表达式的值会被传给该函数**；该"带标签模板字面量"的**值就是函数的返回值**。
- **用途示例**：在把值替换进文本**之前**对其做 **HTML 或 SQL 转义**。

```javascript
`\n`.length            // => 1: the string has a single newline character
String.raw`\n`.length  // => 2: a backslash character and the letter n
```

| 要点 | 说明 |
|---|---|
| **ES6 内置的唯一标签函数** | `String.raw()` —— **返回反引号内的文本，不处理任何反斜杠转义** |
| **调用语法特殊** | 虽然标签部分是函数，但**不使用括号**；**在此特例中，反引号字符取代了左右括号** |
| 自定义标签函数的威力 | **不必返回字符串**；可以像构造函数一样使用，**相当于为语言定义新的字面量语法**。示例见 §14.5 |

##### 3.3.5 Pattern Matching（p37）

> [!note] RegExp 的地位
> **正则（**正则表达式** / RegExp）不是 JavaScript 的基本数据类型之一**，但它**像数字和字符串一样拥有字面量语法**，所以有时看起来像是基本类型。
> 正则字面量的语法复杂、API 也不简单 → **详述在 §11.3**，本节只是简要概览（因为正则强大且常用于文本处理）。

```javascript
/^HTML/;             // Match the letters H T M L at the start of a string
/[1-9][0-9]*/;       // Match a nonzero digit, followed by any # of digits
/\bjavascript\b/i;   // Match "javascript" as a word, case-insensitive
```

| 语法要素 | 说明 |
|---|---|
| `/.../` | **一对斜杠之间的文本**构成正则表达式字面量 |
| 第二个斜杠后的字母 | **一个或多个标志（flag）**，用于**修改模式的含义**（如 `i` = 忽略大小写，`g` = 全局） |

```javascript
let text = "testing: 1, 2, 3";   // Sample text
let pattern = /\d+/g;            // Matches all instances of one or more digits
pattern.test(text)               // => true: a match exists
text.search(pattern)             // => 9: position of first match
text.match(pattern)              // => ["1", "2", "3"]: array of all matches
text.replace(pattern, "#")       // => "testing: #, #, #"
text.split(/\D+/)                // => ["","1","2","3"]: split on nondigits
```

| 方法 | 宿主 | 返回 |
|---|---|---|
| `RegExp.test(str)` | RegExp | **布尔**：是否存在匹配 |
| `String.search(re)` | String | **位置**：第一个匹配的下标 |
| `String.match(re)` | String | **数组**：所有匹配（带 `g` 时） |
| `String.replace(re, s)` | String | 替换后的新串 |
| `String.split(re)` | String | 按正则切分的数组 |

#### 3.4 Boolean Values（p38）

- 只有两个值：**保留字 `true` 和 `false`**。
- 布尔值通常是**比较运算的结果**（如 `a === 4`），也常用于**控制结构**（`if/else`）。

```javascript
if (a === 4) {
    b = b + 1;
} else {
    a = a + 1;
}
```

**Falsy 值（转换为 false 的 7 个值，必背）**：

```javascript
undefined
null
0
-0
NaN
""  // the empty string
```

| 类别 | 成员 |
|---|---|
| **falsy** | `false` + 上述 6 个值 |
| **truthy** | **所有其他值**，**包括所有对象（和数组）** |

> [!note] 核心规则
> **任何时候 JavaScript 期待一个布尔值，falsy 值表现得就像 `false`，truthy 值表现得就像 `true`。**

**两种判空写法对比**：

```javascript
if (o !== null) ...   // 严格：仅当 o 不是 null 时执行
if (o) ...            // 宽松：仅当 o 不是 false 或任何 falsy 值（如 null 或 undefined）时执行
```

> [!warning] 易错点：用哪个取决于你对 `o` 的预期
> **如果需要区分 `null` 与 `0` 和 `""`，就必须用显式比较**（前者）。后者会把 `0` 和 `""` 也一并排除。

**布尔 API 极简**：只有一个 `toString()` 方法（转成 `"true"` / `"false"`），**没有其他有用的方法**。但**有三个重要的布尔运算符**（详见 §4.10）：

| 运算符 | 语义 |
|---|---|
| `&&` | **Boolean AND**：**当且仅当两个操作数都 truthy** 时求值为 truthy，否则 falsy |
| `\|\|` | **Boolean OR**：**只要有一个（或两个）操作数 truthy** 就为 truthy；**两个都 falsy** 才为 falsy |
| `!`（一元） | **Boolean NOT**：操作数为 falsy 时为 `true`，为 truthy 时为 `false` |

```javascript
if ((x === 0 && y === 0) || !(z === 0)) {
    // x and y are both zero or z is non-zero
}
```

#### 3.5 null and undefined（p40）

| 对比项 | `null` | `undefined` |
|---|---|---|
| 性质 | **语言关键字** | **预定义的全局常量**（不是关键字，但实践中这个区别不重要） |
| `typeof` 结果 | **`"object"`**（暗示 null 可看作表示"没有对象"的特殊对象值） | **`"undefined"`**（该值是特殊类型的唯一成员） |
| 语义 | 通常用来表示**值的缺失** | 表示**更深一层的缺失（a deeper kind of absence）** |
| 实践定位 | 通常被视为**其自身类型的唯一成员**，可用来表示**数字、字符串以及对象**的"无值" | 见下 |

**`undefined` 出现的 4 种场景**：

1. **未初始化的变量**的值；
2. 查询**不存在的对象属性或数组元素**时得到的值；
3. **没有显式返回值的函数**的返回值；
4. **没有传入实参的函数形参**的值。

| 其他语言的对应物 | `NULL`、`nil`、`None` |
|---|---|

**共同点与差异**：

| 性质 | 说明 |
|---|---|
| 都表示"值缺失"，**常可互换** | `==` 认为二者**相等**；**用 `===` 区分它们** |
| 都是 **falsy** | **需要布尔值时表现得就像 `false`** |
| **都没有任何属性或方法** | 用 `.` 或 `[]` 访问它们的属性或方法会**抛 `TypeError`** |

> [!note] 作者的哲学（原文观点，值得记住）
> - **`undefined` 代表"系统级、意外的、类错误的"值缺失**；
> - **`null` 代表"程序级、正常的、预期的"值缺失**。
> - 作者本人：**尽量避免使用二者**；但**必须赋值/传参/返回其中之一时，通常用 `null`**。
> - **另一些程序员则力求完全不用 `null`，凡能用的地方都用 `undefined` 代替。**

#### 3.6 Symbols（p41）

> [!abstract] Symbol 的定位
> **ES6 引入 Symbol 的目的是作为"非字符串的属性名"（non-string property names）**。
> 背景：JS 的基本 `Object` 类型是**无序的属性集合**，每个属性有名字和值；**属性名通常是字符串（在 ES6 之前只能（exclusively）是字符串）**，ES6 起 **Symbol 也可以充当属性名**。

```javascript
let strname = "string name";      // A string to use as a property name
let symname = Symbol("propname"); // A Symbol to use as a property name
typeof strname                    // => "string": strname is a string
typeof symname                    // => "symbol": symname is a symbol
let o = {};                       // Create a new object
o[strname] = 1;                   // Define a property with a string name
o[symname] = 2;                   // Define a property with a Symbol name
o[strname]                        // => 1: access the string-named property
o[symname]                        // => 2: access the symbol-named property
```

| 要点 | 说明 |
|---|---|
| **无字面量语法** | 获得 Symbol 值的唯一方式是**调用 `Symbol()` 函数** |
| **永不重复** | **即使用相同参数调用，`Symbol()` 也绝不会返回相同的值** |
| 由此带来的安全性 | 可以**安全地用作属性名**添加新属性，**不必担心覆盖同名已有属性**；**不共享 symbol 时，可以确信其他模块不会意外覆盖你的属性** |
| **实践定位** | **语言扩展机制（language extension mechanism）** |

> [!note] 为什么需要 Symbol（经典案例，必背）
> ES6 引入 `for/of` 循环（§5.4.4）和**可迭代对象**（第 12 章）时，需要定义一个**标准方法名**让类可以实现它从而使自己可迭代。
> **但标准化任何特定的字符串名字都会破坏已有代码**，所以**改用符号名**。
> → **`Symbol.iterator`** 是一个 Symbol 值，可用作方法名使对象可迭代（第 12 章）。

**`Symbol()` 与 `Symbol.for()` 对比（核心考点）**：

| 函数 | 行为 | 用途 |
|---|---|---|
| `Symbol([desc])` | **永不返回相同的值**（即使描述字符串相同） | **私有**：保证属性永不与其他代码的冲突 |
| `Symbol.for(str)` | **与字符串关联的全局注册表**；**同一字符串总是返回同一个 Symbol** | **共享**：定义希望其他代码也能参与的扩展（如 `Symbol.iterator`） |
| `Symbol.keyFor(sym)` | 返回传给 `Symbol.for()` 的字符串 | 反查 |

```javascript
let s = Symbol("sym_x");
s.toString()             // => "Symbol(sym_x)"
```

```javascript
let s = Symbol.for("shared");
let t = Symbol.for("shared");
s === t          // => true
s.toString()     // => "Symbol(shared)"
Symbol.keyFor(t) // => "shared"
```

> [!note] 细节
> - `Symbol()` 接受**可选字符串参数**，该字符串会出现在 **`toString()` 的输出中**；但**两次用相同字符串调用会产生两个完全不同的 Symbol 值**。
> - **`toString()` 是 Symbol 实例唯一有意思的方法**。

#### 3.7 The Global Object（p42）

**全局对象** = 一个**普通 JS 对象**，其**属性是可供 JS 程序使用的全局定义标识符**。
**创建时机**：JS 解释器启动时，**或** Web 浏览器加载新页面时 —— 创建新的全局对象并赋予初始属性集，定义：

| 类别 | 例子 |
|---|---|
| **全局常量** | `undefined`、`Infinity`、`NaN` |
| **全局函数** | `isNaN()`、`parseInt()`（§3.9.2）、`eval()`（§4.12） |
| **构造函数** | `Date()`、`RegExp()`、`String()`、`Object()`、`Array()`（§3.9.2） |
| **全局对象** | `Math`、`JSON`（§6.8） |

> [!warning] 易错点
> 全局对象的初始属性**不是保留字**，但**应当当作保留字来对待**。

**不同环境里怎么引用全局对象**：

| 环境 | 引用方式 |
|---|---|
| **Node** | 全局对象有一个名为 **`global`** 的属性，其值就是全局对象本身 → **Node 程序中总能用 `global` 引用** |
| **Web 浏览器** | **`Window` 对象**充当全局对象；它有**自引用属性 `window`**。Window 除核心全局属性外，还定义了**大量浏览器/客户端 JS 特有的全局量** |
| **Web Worker 线程**（§15.13） | 有**不同于**其关联 Window 的全局对象；worker 中的代码可用 **`self`** 引用 |
| **ES2020 统一方案** | **`globalThis`** —— **在任何上下文中引用全局对象的标准方式**；截至 2020 年初，**已被所有现代浏览器和 Node 实现** |

#### 3.8 Immutable Primitive Values and Mutable Object References（p43）

> [!abstract] 本节是全书的基石之一
> **原始值（primitive）与对象（object）有根本区别**，理解它才能理解 `===`、参数传递、深浅拷贝。

| 对比维度 | **原始值**（`undefined`、`null`、boolean、number、string） | **对象**（含数组和函数） |
|---|---|---|
| **可变性** | **不可变（immutable）**：**没有办法改变（"突变"）一个原始值** | **可变（mutable）**：值可以改变 |
| **比较方式** | **按值比较（by value）**：**只有值相同才相同** | **按引用比较（by reference）**：**当且仅当引用同一个底层对象时才相同** |
| 别名 | — | 有时被称为**引用类型（reference types）**，以区别于原始类型 |

```javascript
let s = "hello";   // Start with some lowercase text
s.toUpperCase();   // Returns "HELLO", but doesn't alter s
s                  // => "hello": the original string has not changed
```

> [!note] 字符串不可变的含义（原文精确表述）
> 两个不同的字符串值，JS **当且仅当**它们**长度相同**且**每个索引上的字符都相同**时才认为相等。
> **所有看起来返回"修改后字符串"的字符串方法，实际上都是在返回一个新的字符串值。**

```javascript
let o = { x: 1 };  // Start with an object
o.x = 2;           // Mutate it by changing the value of a property
o.y = 3;           // Mutate it again by adding a new property
let a = [1,2,3];   // Arrays are also mutable
a[0] = 0;          // Change the value of an array element
a[3] = 4;          // Add a new array element
```

```javascript
let o = {x: 1}, p = {x: 1};  // Two objects with the same properties
o === p                      // => false: distinct objects are never equal
let a = [], b = [];          // Two distinct, empty arrays
a === b                      // => false: distinct arrays are never equal
```

```javascript
let a = [];   // The variable a refers to an empty array.
let b = a;    // Now b refers to the same array.
b[0] = 1;     // Mutate the array referred to by variable b.
a[0]          // => 1: the change is also visible through variable a.
a === b       // => true: a and b refer to the same object, so they are equal.
```

> [!warning] 必背易错点：赋值只复制引用
> **把对象（或数组）赋给变量，只是赋了引用 —— 不会创建对象的新副本。**
> 若要**创建新副本**，必须**显式复制对象的属性或数组的元素**：

```javascript
let a = ["a","b","c"];              // An array we want to copy
let b = [];                         // A distinct array we'll copy into
for(let i = 0; i < a.length; i++) { // For each index of a[]
    b[i] = a[i];                    // Copy an element of a into b
}
let c = Array.from(b);              // In ES6, copy arrays with Array.from()
```

**比较两个不同对象/数组，必须比较其属性或元素**：

```javascript
function equalArrays(a, b) {
    if (a === b) return true;                // Identical arrays are equal
    if (a.length !== b.length) return false; // Different-size arrays not equal
    for(let i = 0; i < a.length; i++) {      // Loop through all elements
        if (a[i] !== b[i]) return false;     // If any differ, arrays not equal
    }
    return true;                             // Otherwise they are equal
}
```

#### 3.9 Type Conversions（p45）

> [!note] 自由转换的基本事实
> JS 对它要求的值的类型**非常灵活**：
> - 期待**布尔** → 可以给它**任何类型**的值，JS 按需转换（truthy → `true`，falsy → `false`）。
> - 期待**字符串** → **转换成字符串**。
> - 期待**数字** → **尝试转换成数字**（**无法有意义转换时转成 `NaN`**）。

```javascript
10 + " objects"     // => "10 objects":  Number 10 converts to a string
"7" * "4"           // => 28: both strings convert to numbers
let n = 1 - "x";    // n == NaN; string "x" can't convert to a number
n + " objects"      // => "NaN objects": NaN converts to string "NaN"
```

**Table 3-2. JavaScript type conversions**（完整重建）：

| Value | to String | to Number | to Boolean |
|---|---|---|---|
| `undefined` | `"undefined"` | `NaN` | `false` |
| `null` | `"null"` | `0` | `false` |
| `true` | `"true"` | `1` | （无需转换） |
| `false` | `"false"` | `0` | （无需转换） |
| `""`（empty string） | （无需转换） | `0` | `false` |
| `"1.2"`（nonempty, numeric） | （无需转换） | `1.2` | `true` |
| `"one"`（nonempty, non-numeric） | （无需转换） | `NaN` | `true` |
| `0` | `"0"` | （无需转换） | `false` |
| `-0` | `"0"` | （无需转换） | `false` |
| `1`（finite, non-zero） | `"1"` | （无需转换） | `true` |
| `Infinity` | `"Infinity"` | （无需转换） | `true` |
| `-Infinity` | `"-Infinity"` | （无需转换） | `true` |
| `NaN` | `"NaN"` | （无需转换） | `false` |
| `{}`（any object） | see §3.9.3 | see §3.9.3 | `true` |
| `[]`（empty array） | `""` | `0` | `true` |
| `[9]`（one numeric element） | `"9"` | `9` | `true` |
| `['a']`（any other array） | use `join()` method | `NaN` | `true` |
| `function(){}`（any function） | see §3.9.3 | `NaN` | `true` |

> [!info] 建议复习原书图表：第 45-46 页 - 表 3-2
> **Bold 条目**标出的是**可能让你感到意外的转换**；**空单元格**表示**无需转换、也不执行转换**。
> 核心结论：记住**`[] → 0 → ""`** 与 **`[9] → 9`** 这两条"数组转数字"的反直觉行为（原因见 §3.9.3 末尾）。

**原始值 → 原始值转换的要点**：

| 目标类型 | 规则 |
|---|---|
| → Boolean | 已在 §3.4 讨论 |
| → String | **对所有原始值都有良好定义** |
| → Number | **稍复杂**：**能解析为数字的字符串**转成对应数字；**允许前导和尾随空格**，但**任何不属于数字字面量的前导/尾随非空格字符**都会导致转换结果为 `NaN`。可能令人意外的：**`true` → `1`；`false` 和空字符串 → `0`** |

> [!info] 交叉引用
> **对象到原始值的转换更复杂，是 §3.9.3 的主题。**

##### 3.9.1 Conversions and Equality（p46）

**两个相等运算符**：

| 运算符 | 行为 | 建议 |
|---|---|---|
| **`===`（严格相等）** | **操作数类型不同就认为不相等** | **编码时几乎总是应该用它** |
| **`==`（宽松相等）** | 因为 JS 类型转换如此灵活，定义了**灵活的相等性** | 见 §4.9.1 了解它到底做了哪些转换 |

```javascript
null == undefined // => true: These two values are treated as equal.
"0" == 0          // => true: String converts to a number before comparing.
0 == false        // => true: Boolean converts to number before comparing.
"0" == false      // => true: Both operands convert to 0 before comparing!
```

> [!warning] 极高价值易错点（原文的核心澄清）
> **一个值可以转换成另一个值，并不意味着这两个值相等。**
> - `undefined` 用在期待布尔值的地方 → **会转换成 `false`**。
> - **但这并不意味着 `undefined == false`。**
> - **原因**：JS 的运算符和语句**期待各种类型的值并对这些类型执行转换**；**`if` 语句把 `undefined` 转换成 `false`，但 `==` 运算符从不尝试把操作数转换成布尔值。**

##### 3.9.2 Explicit Conversions（p46）

**最简单的方式**：用 `Boolean()`、`Number()`、`String()` 函数：

```javascript
Number("3")    // => 3
String(false)  // => "false":  Or use false.toString()
Boolean([])    // => true
```

| 要点 | 说明 |
|---|---|
| `toString()` | **除 `null` 和 `undefined` 之外的任何值都有 `toString()` 方法**，其结果通常与 `String()` 函数返回的结果相同 |
| ⚠️ 别用 `new` 调用 | `Boolean()`、`Number()`、`String()` **也可以用 `new` 当构造函数调用**，会得到行为像原始值的**"包装对象"**（wrapper object）。**包装对象是 JS 最早期的历史遗留物，真的没有任何理由去使用它们** |

**隐式转换惯用法（idioms）**：

```javascript
x + ""   // => String(x)
+x       // => Number(x)
x-0      // => Number(x)
!!x      // => Boolean(x): Note double !
```

| 惯用法 | 原理 |
|---|---|
| `x + ""` | **`+` 有一个操作数是字符串时，把另一个转成字符串** |
| `+x` | **一元 `+` 把操作数转成数字** |
| `x-0` | 减法要求数字 |
| `!!x` | **一元 `!` 把操作数转成布尔并取反**；**双 `!` 即取回原布尔值** |

**数字格式化（number → string）**：

```javascript
let n = 17;
let binary = "0b" + n.toString(2);  // binary == "0b10001"
let octal = "0o" + n.toString(8);   // octal == "0o21"
let hex = "0x" + n.toString(16);    // hex == "0x11"
```

| 方法 | 说明 |
|---|---|
| `Number.toString([radix])` | 可选参数指定**进制（radix / base）**；**不指定则 base 10**；**合法范围 2 到 36** |

```javascript
let n = 123456.789;
n.toFixed(0)         // => "123457"
n.toFixed(2)         // => "123456.79"
n.toFixed(5)         // => "123456.78900"
n.toExponential(1)   // => "1.2e+5"
n.toExponential(3)   // => "1.235e+5"
n.toPrecision(4)     // => "1.235e+5"
n.toPrecision(7)     // => "123456.8"
n.toPrecision(10)    // => "123456.7890"
```

| 方法 | 语义 | 指数记数法 |
|---|---|---|
| `toFixed(n)` | 转成**小数点后指定位数**的字符串 | **从不使用**指数记数法 |
| `toExponential(n)` | 用指数记数法，**小数点前 1 位，小数点后 n 位**（意味着**有效数字位数比你指定的值多 1**） | 使用 |
| `toPrecision(n)` | 转成**指定有效数字位数**的字符串；**当有效数字位数不足以显示整个整数部分时使用指数记数法** | 视情况 |

> [!note] 三者共同点
> **都会在必要时对末尾数字四舍五入，或用零填充**。
> 更通用的**国际化**数字格式化见 **`Intl.NumberFormat`**（§11.7.1）。

**字符串解析（string → number）**：

| 函数 | 严格度 | 说明 |
|---|---|---|
| `Number(str)` | **严格** | 尝试把字符串解析为**整数或浮点字面量**；**只适用于 base-10 整数**，**不允许尾部有不属于字面量的字符** |
| `parseInt()` / `parseFloat()` | **宽松**（**全局函数，不是任何类的方法**） | 见下 |

**`parseInt()` / `parseFloat()` 共同规则**：

1. `parseInt()` **只解析整数**；`parseFloat()` **整数和浮点数都解析**。
2. 字符串以 **`"0x"` 或 `"0X"`** 开头时，`parseInt()` 将其**解释为十六进制数**。
3. 两者都**跳过前导空白**，**尽可能多地解析数字字符**，**忽略其后的一切**。
4. **如果第一个非空格字符不是有效数字字面量的一部分，返回 `NaN`**。

```javascript
parseInt("3 blind mice")     // => 3
parseFloat(" 3.14 meters")   // => 3.14
parseInt("-12.34")           // => -12
parseInt("0xFF")             // => 255
parseInt("0xff")             // => 255
parseInt("-0XFF")            // => -255
parseFloat(".1")             // => 0.1
parseInt("0.1")              // => 0
parseInt(".1")               // => NaN: integers can't start with "."
parseFloat("$72.47")         // => NaN: numbers can't start with "$"
```

**`parseInt()` 的第二个参数（进制）**：**合法值 2 到 36**。

```javascript
parseInt("11", 2)     // => 3: (1*2 + 1)
parseInt("ff", 16)    // => 255: (15*16 + 15)
parseInt("zz", 36)    // => 1295: (35*36 + 35)
parseInt("077", 8)    // => 63: (7*8 + 7)
parseInt("077", 10)   // => 77: (7*10 + 7)
```

> [!warning] 易错点：`parseInt(".1")` 是 `NaN`，但 `parseFloat(".1")` 是 `0.1`
> **整数不能以 `.` 开头**，所以 `parseInt(".1")` → `NaN`；而 `parseFloat` 可以 → `0.1`。
> 另：`parseInt("0.1")` → `0`（**解析到 `.` 就停了**）。

##### 3.9.3 Object to Primitive Conversions（p49）

> [!tip] 阅读建议（原文）
> 本节覆盖 JS 把**对象转换为原始值**的复杂规则，**篇幅长且晦涩**；**如果是第一次读本章，可以放心跳到 §3.10**。

**复杂性的根源**：**某些类型的对象有不止一种原始表示**。例如 **`Date` 对象既可以表示为字符串，也可以表示为数字时间戳**。

**三大基础算法（必背）**：

| 算法 | 语义 | 谁用它 |
|---|---|---|
| **prefer-string** | 返回一个原始值，**优先字符串值**（如果转字符串可行） | — |
| **prefer-number** | 返回一个原始值，**优先数字**（如果可行） | — |
| **no-preference** | **不表达任何偏好**，**由类自己定义转换**。内置类型中**除 `Date` 外全部实现为 prefer-number**；**`Date` 类把它实现为 prefer-string** | — |

**Object-to-boolean（最简单）**：

> [!note] **对象到布尔的转换是平凡的：所有对象都转换成 `true`。**
> 该转换**不需要使用上述对象到原始值的算法**；且**字面上适用于所有对象**，**包括空数组，甚至包括包装对象 `new Boolean(false)`**。

**Object-to-string**：

1. 先 **用 prefer-string 算法**把对象转成**原始值**；
2. 再**按 Table 3-2 的规则**把得到的原始值转成字符串（如必要）。

**触发场景**：把对象传给**期待字符串参数的内置函数**、把 `String()` 当转换函数调用、**在模板字面量中插值对象**（§3.3.4）。

**Object-to-number**：

1. 先 **用 prefer-number 算法**转成原始值；
2. 再**按 Table 3-2** 转成数字（如必要）。

**触发场景**：期待数字参数的内置函数/方法，以及**大多数**期待数字操作数的运算符（例外见下）。

**Special case operator conversions（特例运算符，必背）**：

| 运算符 | 转换算法 | 后续步骤 |
|---|---|---|
| **`+`** | **no-preference** | 得到两个原始值后检查类型：**若其中一个是字符串** → 把另一个转成字符串并**拼接**；**否则** → 把两个都转成数字并**相加** |
| **`==` / `!=`** | 一个操作数是对象、另一个是原始值时，用 **no-preference** | 然后比较两个原始值 |
| **`<`、`<=`、`>`、`>=`** | **prefer-number** | ⚠️ **与对象到数字转换不同：prefer-number 返回的原始值不会再被转换成数字** |

> [!warning] 为什么 `Date` 能用 `<` / `>` 比较（原文的精彩论证）
> - **`Date` 的数字表示**可以用 `<` 和 `>` **有意义地比较**，但**字符串表示不行**。
> - 对 `Date` 对象，**no-preference 算法会转成字符串**。
> - 但 JS 对这些关系运算符**使用 prefer-number 算法** —— 正因为如此，**我们才可以用它们比较两个 `Date` 对象的先后顺序**。

**`toString()` 与 `valueOf()` 两个转换方法**：

| 方法 | 职责 | 默认实现 |
|---|---|---|
| **`toString()`** | 返回对象的**字符串表示** | 默认返回值**不太有意思**（不过在 §14.4.3 会很有用）：`({x: 1, y: 2}).toString()` → `"[object Object]"` |
| **`valueOf()`** | 职责**定义得不太明确**：**把对象转换成代表该对象的原始值**（如果存在这样的原始值） | **对象大多是复合值，多数对象无法真正用单个原始值表示** → **默认 `valueOf()` 直接返回对象自身**，而不是返回一个原始值 |

```javascript
[1,2,3].toString()                  // => "1,2,3"
(function(x) { f(x); }).toString()  // => "function(x) { f(x); }"
/\d+/g.toString()                   // => "/\\d+/g"
let d = new Date(2020,0,1);
d.toString()  // => "Wed Jan 01 2020 00:00:00 GMT-0800 (Pacific Standard Time)"
```

| 类 | `toString()` 做了什么 |
|---|---|
| `Array` | 把**每个元素转成字符串**并用**逗号**连接 |
| `Function` | 把用户定义的函数转成 **JavaScript 源代码字符串** |
| `Date` | 返回**人类可读（且可被 JS 解析）**的日期时间字符串 |
| `RegExp` | 转成**看起来像 RegExp 字面量**的字符串 |

| 类 | `valueOf()` 做了什么 |
|---|---|
| **包装类** `String`、`Number`、`Boolean` | **直接返回被包装的原始值** |
| `Array`、`Function`、`RegExp` | **只继承默认方法** → 调用 `valueOf()` **返回对象自身** |
| `Date` | 返回**内部表示：自 1970 年 1 月 1 日起的毫秒数** |

```javascript
let d = new Date(2010, 0, 1);   // January 1, 2010, (Pacific time)
d.valueOf()                     // => 1262332800000
```

**三大算法的实现（近似描述，完整细节在 §14.4.7）**：

| 算法 | 步骤 |
|---|---|
| **prefer-string** | ① 先试 **`toString()`**：**若该方法存在且返回原始值**，JS 就**用那个原始值**（**即使它不是字符串！**）；② 若 `toString()` **不存在或返回对象**，再试 **`valueOf()`**：存在且返回原始值就用它；③ 否则**转换失败，抛 `TypeError`** |
| **prefer-number** | 与 prefer-string 相同，**只是先试 `valueOf()`，再试 `toString()`** |
| **no-preference** | **取决于对象的类**：**若是 `Date` → 用 prefer-string**；**其他任何对象 → 用 prefer-number** |

> [!note] 适用性与扩展
> 上述规则**对所有内置 JS 类型成立**，也是**你自己定义的任何类的默认规则**。§14.4.7 讲解如何**为自己定义的类定义自己的对象到原始值转换算法**。

> [!warning] 核心推导：为什么 `[]` 转成数字是 `0`
> ```javascript
> Number([])    // => 0: this is unexpected!
> Number([99])  // => 99: really?
> ```
> **推导链（务必能自己推一遍）**：
> 1. 对象到数字的转换：**先用 prefer-number 转成原始值**，再把该原始值转成数字。
> 2. **prefer-number 先试 `valueOf()`，再退回 `toString()`**。
> 3. 但 **Array 类继承的是默认 `valueOf()`，它不返回原始值**。
> 4. 所以转换数组为数字时，**最终调用了数组的 `toString()`**：
>    - **空数组 → 空字符串 → 数字 `0`**；
>    - **单元素数组 → 与该元素相同的字符串** → 若元素是数字，则**数字 → 字符串 → 再回到数字**。

#### 3.10 Variable Declaration and Assignment（p53）

**术语**：

| 术语 | 含义 |
|---|---|
| **变量（variable）** | 把名字绑定到值；**"变量"意味着可以赋新值**——程序运行期间该名字关联的值**可以变化** |
| **常量（constant）** | **永久地**把一个值赋给一个名字 |
| **声明（declare）** | 在 JS 程序中使用变量或常量**之前必须先声明它** |

| 版本 | 声明方式 |
|---|---|
| **ES6 及以后** | `let`（变量）、`const`（常量） |
| **ES6 之前** | 只能用 `var` 声明变量，**无法声明常量**（`var` 更"古怪"（idiosyncratic），本节后面讲） |

##### 3.10.1 Declarations with let and const（p53）

```javascript
let i;
let sum;
let i, sum;                      // 单条 let 语句声明多个变量
let message = "hello";
let i = 0, j = 0, k = 0;
let x = 2, y = x*x;              // Initializers can use previously declared variables
```

| 要点 | 说明 |
|---|---|
| **初值** | **好的编程实践**：声明时**尽可能赋初值** |
| **不给初值** | 变量**被声明了**，但**在代码给它赋值之前，其值是 `undefined`** |
| **`const`** | 用法与 `let` **完全一样**，**除了必须在声明时初始化** |

```javascript
const H0 = 74;         // Hubble constant (km/s/Mpc)
const C = 299792.458;  // Speed of light in a vacuum (km/s)
const AU = 1.496E8;    // Astronomical Unit: distance to the sun (km)
```

> [!warning] 常量不可改
> **常量的值不能改变，任何尝试改变它的行为都会抛 `TypeError`。**
> **常见（但非 universal）惯例**：**常量名全大写**（如 `H0`、`HTTP_NOT_FOUND`），以便与变量区分。

**When to Use const —— 两种流派（原书方框内容）**：

| 流派 | 做法 |
|---|---|
| **流派 A（作者偏好）** | **只对"根本不会变"的值用 `const`**：物理常数、程序版本号、用于识别文件类型的字节序列等 |
| **流派 B** | 承认**程序里许多所谓的变量其实根本不会变** → **一律用 `const` 声明**，**如果发现确实需要变化，再改成 `let`**。这样**可以通过排除对变量的意外修改来避免 bug** |

> [!note] 两种流派的区别（原文精辟总结）
> **一种做法是：只对"必须不变"的值用 `const`；另一种做法是：对"碰巧不变"的任何值都用 `const`。作者在自己的代码中偏好前者。**

**循环中的 `let` / `const`**：

```javascript
for(let i = 0, len = data.length; i < len; i++) console.log(data[i]);
for(let datum of data) console.log(datum);
for(let property in object) console.log(property);
```

> [!warning] 反直觉但合法
> **`for/in` 和 `for/of` 循环的循环"变量"也可以用 `const` 声明**，**只要循环体不对它重新赋值**。此时 `const` 声明只是说**该值在一次循环迭代期间是常量**：
> ```javascript
> for(const datum of data) console.log(datum);
> for(const property in object) console.log(property);
> ```

**Variable and constant scope（作用域）**：

| 概念 | 规则 |
|---|---|
| **作用域定义** | 变量的作用域 = **程序源码中它被定义的区域** |
| **`let` / `const` 的作用域** | **块级作用域（block scoped）** —— **只在 `let`/`const` 语句所在的代码块内定义** |
| **哪些算"块"** | **JS 的类和函数定义**是块；**`if/else` 语句体、`while` 循环、`for` 循环等**也是块。**粗略地说：如果变量声明在一对花括号内，那对花括号就界定了它被定义的区域** |
| ⚠️ **例外** | **当然，在 `let`/`const` 声明语句执行之前的代码行引用该变量/常量是不合法的**（TDZ 的本质） |
| ⚠️ **循环变量** | 作为 `for`、`for/in`、`for/of` 一部分声明的变量/常量，**其作用域是循环体** —— **尽管它们字面上出现在花括号之外** |

**全局作用域**：

| 环境 | 全局变量的作用域 |
|---|---|
| **Node** 和**客户端 JS 模块**（第 10 章） | **定义它的那个文件** |
| **传统客户端 JS** | **定义它的那个 HTML 文档** —— 即：**如果一个 `<script>` 声明了全局变量/常量，那么该文档中所有 `<script>` 元素里它都被定义了**（至少在所有 `let`/`const` 语句执行之后运行的脚本中都定义了） |

**Repeated declarations（重复声明）**：

```javascript
const x = 1;        // Declare x as a global constant
if (x === 1) {
    let x = 2;      // Inside a block x can refer to a different value
    console.log(x); // Prints 2
}
console.log(x);     // Prints 1: we're back in the global scope now
let x = 3;          // ERROR! Syntax error trying to re-declare x
```

| 情形 | 结果 |
|---|---|
| **同一作用域**内用 `let`/`const` **重复声明同名** | **语法错误（SyntaxError）** |
| **嵌套作用域**内声明同名新变量 | **合法**（**但最好避免这种做法**） |

**Declarations and types（无类型声明）**：

```javascript
let i = 10;
i = "ten";
```

> [!note] 核心考点
> 习惯了 **C 或 Java 等静态类型语言**的人可能以为**变量声明的主要目的是指定可以赋给变量的值的类型**。
> 但**JavaScript 的变量声明没有关联的类型**² —— **一个 JS 变量可以持有任何类型的值**（上例完全合法，**但通常是糟糕的编程风格**）。
>
> **脚注 2**：有 **TypeScript 和 Flow（§17.8）** 之类的 JS 扩展，允许在变量声明中用 `let x: number = 0;` 这样的语法指定类型。

##### 3.10.2 Variable Declarations with var（p55）

> [!note] 历史定位
> **ES6 之前的 JS 版本中，声明变量的唯一方式就是 `var`，且无法声明常量。`var` 的语法与 `let` 一样**：

```javascript
var x;
var data = [], count = data.length;
for(var i = 0; i < count; i++) console.log(data[i]);
```

**`var` 与 `let` 的四大区别（必背）**：

| # | 区别 | 详情 |
|---|---|---|
| **1** | **没有块级作用域** | `var` 声明的变量**作用域是包含它的函数体**，**无论在函数内嵌套多深** |
| **2** | **全局 `var` 成为全局对象的属性** | **在函数体外用 `var` 声明全局变量**，但**与 `let` 声明的全局量有重要区别**：**`var` 声明的全局量被实现为全局对象（§3.7）的属性**。全局对象可用 **`globalThis`** 引用，所以**在函数外写 `var x = 2;` 就像写了 `globalThis.x = 2;`**。<br>⚠️ **但这个类比并不完美**：**用全局 `var` 声明创建的属性不能用 `delete` 运算符删除**（§4.13.4）。<br>✅ **用 `let` 和 `const` 声明的全局变量和常量不是全局对象的属性** |
| **3** | **可以重复声明同名变量** | 由于 `var` 是**函数作用域**而非块作用域，**这种重复声明实际上很常见**：`i` 常被用作整数变量，尤其作 `for` 循环的索引变量。**在一个有多个 `for` 循环的函数里，每个循环都以 `for(var i = 0; ...` 开头是很典型的** —— 因为 `var` 不把这些变量限定在循环体内，**每个循环都在（无害地）重新声明并重新初始化同一个变量** |
| **4** | **变量提升（hoisting）** | 见下 |

**Hoisting（提升，最反直觉的特性）**：

> [!note] 定义
> 用 `var` 声明变量时，**声明被提升（"hoisted"）到包含它的函数的顶部**。
> **变量的初始化（initialization）留在你写的地方**，但**变量的定义（definition）移到了函数顶部**。

| 后果 | 说明 |
|---|---|
| **可以在包含函数的任何地方无错误地使用 `var` 变量** | 如果初始化代码还没运行，**变量的值可能是 `undefined`**，但**在初始化前使用该变量不会报错** |
| **这是 bug 的来源** | **也是 `let` 纠正的重要缺陷之一**：**如果用 `let` 声明变量却在 `let` 语句运行前尝试使用它，你会得到一个真正的错误，而不只是看到一个 `undefined` 值** |

**Using Undeclared Variables（未声明变量 —— 严格模式的最佳论据）**：

| 模式 | 行为 |
|---|---|
| **严格模式**（§5.6.3） | 尝试使用未声明的变量 → **运行时得到 reference error** |
| **非严格模式** | **给一个未用 `let`/`const`/`var` 声明过的名字赋值** → **创建一个新的全局变量**。**无论你的代码在函数/块中嵌套多深，它都会是全局的** —— **这几乎肯定不是你想要的，容易出 bug** |

> [!warning] 这是使用严格模式的最佳理由之一（原文原话）
> 偶然创建的全局变量**类似于用 `var` 声明的全局变量**：**它们定义全局对象的属性**。
> **但与正规 `var` 声明定义的属性不同，这些属性可以用 `delete` 运算符删除**（§4.13.4）。

##### 3.10.3 Destructuring Assignment（p57）

> [!abstract] 解构赋值
> **ES6 实现的一种复合声明与赋值语法**。等号**右边**是**数组或对象**（"结构化"的值），**左边**用**模仿数组和对象字面量语法**的形式指定**一个或多个变量名**。
> 发生时，**从右边的值中"解构"（提取）出一个或多个值，存入左边命名的变量中**。

| 使用场景 | 说明 |
|---|---|
| **最常见** | 作为 `const`、`let` 或 `var` 声明语句的一部分**初始化变量** |
| 也可以 | 在**普通赋值表达式**中使用（对**已声明**的变量） |
| 还可以 | **定义函数参数**（§8.3.5） |

```javascript
let [x,y] = [1,2];  // Same as let x=1, y=2
[x,y] = [x+1,y+1];  // Same as x = x + 1, y = y + 1
[x,y] = [y,x];      // Swap the value of the two variables
[x,y]               // => [3,2]: the incremented and swapped values
```

> [!note] 典型用途：配合返回数组的函数
> ```javascript
> // Convert [x,y] coordinates to [r,theta] polar coordinates
> function toPolar(x, y) {
>     return [Math.sqrt(x*x+y*y), Math.atan2(y,x)];
> }
> // Convert polar to Cartesian coordinates
> function toCartesian(r, theta) {
>     return [r*Math.cos(theta), r*Math.sin(theta)];
> }
> ```
> ```javascript
> let [r,theta] = toPolar(1.0, 1.0);  // r == Math.sqrt(2); theta == Math.PI/4
> let [x,y] = toCartesian(r,theta);   // [x, y] == [1.0, 1,0]
> ```
> 注：第二行注释 `[1.0, 1,0]` 应为 `[1.0, 1.0]`，**属原文排印笔误**。

**循环中的解构**：

```javascript
let o = { x: 1, y: 2 }; // The object we'll loop over
for(const [name, value] of Object.entries(o)) {
    console.log(name, value); // Prints "x 1" and "y 2"
}
```

**数组解构的 5 条规则**：

| # | 规则 | 例子 |
|---|---|---|
| 1 | **左右数量不必匹配**：**左边多余的变量设为 `undefined`**；**右边多余的值被忽略** | `let [x,y] = [1];` → `x == 1; y == undefined`；`[x,y] = [1,2,3];` → `x == 1; y == 2` |
| 2 | **可用额外逗号跳过某些值** | `[,x,,y] = [1,2,3,4];` → `x == 2; y == 4` |
| 3 | **收集剩余值**：在左边**最后一个变量名前加三个点 `...`** | `let [x, ...y] = [1,2,3,4];` → `y == [2,3,4]` |
| 4 | **支持嵌套数组**，左边要写成嵌套数组字面量 | `let [a, [b, c]] = [1, [2,2.5], 3];` → `a == 1; b == 2; c == 2.5` |
| 5 | ⚠️ **右侧其实不必是数组！** | 见下 |

> [!note] 强大特性：数组解构不要求真的是数组
> **右侧可以是任何可迭代对象（iterable object，第 12 章）**；**任何能用在 `for/of` 循环中（§5.4.4）的对象都可以被解构**：
> ```javascript
> let [first, ...rest] = "Hello"; // first == "H"; rest == ["e","l","l","o"]
> ```
> 三个点这样用会在 §8.3.2 再次出现（收集所有剩余函数实参）。

**对象解构**：

```javascript
let transparent = {r: 0.0, g: 0.0, b: 0.0, a: 1.0}; // A RGBA color
let {r, g, b} = transparent;  // r == 0.0; g == 0.0; b == 0.0
```

```javascript
// Same as const sin=Math.sin, cos=Math.cos, tan=Math.tan
const {sin, cos, tan} = Math;
```

| 要点 | 说明 |
|---|---|
| 左侧形式 | **花括号内、逗号分隔的变量名列表**（看起来像对象字面量） |
| **未命名的属性被忽略** | 上例 `Math` 有很多未被解构的属性，**只是被忽略** |
| **左边含不存在的属性名** | 该变量**被赋值为 `undefined`** |
| **变量名不必与属性名相同** | 每个标识符可以是**冒号分隔的标识符对**：**第一个是要取值的属性名，第二个是要赋给的变量名** |

```javascript
// Same as const cosine = Math.cos, tangent = Math.tan;
const { cos: cosine, tan: tangent } = Math;
```

> [!warning] 记忆要点 + 作者建议
> **属性名总是在冒号的左边** —— 无论是在**对象字面量**中，还是在**对象解构赋值的左边**。
> 作者认为：**当变量名与属性名不同时，对象解构语法变得过于复杂、不好用**，他**倾向于避免这种简写**。

**嵌套解构（合法但复杂）**：

```javascript
let points = [{x: 1, y: 2}, {x: 3, y: 4}];     // An array of two point objects
let [{x: x1, y: y1}, {x: x2, y: y2}] = points; // destructured into 4 variables.
(x1 === 1 && y1 === 2 && x2 === 3 && y2 === 4) // => true
```

```javascript
let points = { p1: [1,2], p2: [3,4] };         // An object with 2 array props
let { p1: [x1, y1], p2: [x2, y2] } = points;   // destructured into 4 vars
(x1 === 1 && y1 === 2 && x2 === 3 && y2 === 4) // => true
```

> [!tip] 作者建议
> 像这样复杂的解构语法**难写也难读**，**你可能还不如直接用传统代码显式写出赋值**，比如 `let x1 = points.p1[0];`。

**Understanding Complex Destructuring（理解复杂解构的诀窍）**：

> [!note] 一条有用的规律
> 想想**普通的（单值）赋值**：赋值完成后，你可以**把左边的变量名拿到代码里当表达式用**，它会求值为你赋给它的值。
> **解构赋值也一样**：解构赋值的**左边看起来像一个数组字面量或对象字面量**（§6.2.1 和 §6.10）；**赋值完成后，左边实际上可以作为合法的数组字面量或对象字面量在代码的其他地方工作**。
> **检验方法：把左边翻到另一个赋值表达式的右边试试看**：
> ```javascript
> // Start with a data structure and a complex destructuring
> let points = [{x: 1, y: 2}, {x: 3, y: 4}];
> let [{x: x1, y: y1}, {x: x2, y: y2}] = points;
> // Check your destructuring syntax by flipping the assignment around
> let points2 = [{x: x1, y: y1}, {x: x2, y: y2}]; // points2 == points
> ```

#### 3.11 Summary（p60）

> [!question] 第 3 章关键要点（原文五条）
> 1. 如何**书写和操作数字与文本字符串**。
> 2. 如何使用 JS 的**其他原始类型**：**booleans、Symbols、`null`、`undefined`**。
> 3. **不可变原始类型与可变引用类型的区别**。
> 4. JS 如何**隐式地**把值从一种类型转换成另一种，以及你如何在程序中**显式**转换。
> 5. 如何**声明和初始化常量与变量**（**包括用解构赋值**），以及所声明变量/常量的**词法作用域**。

---

### 第 4 章 Expressions and Operators（p61）

> [!abstract] 本章主线
> **表达式（expression）** = 一段**可以被求值以产生一个值**的 JavaScript 短语。
> - **最简单**：**字面量常量**、**变量名**。
> - **复杂表达式由更简单的表达式构建**：数组访问表达式 = 「求值为数组的表达式」+ `[` + 「求值为整数的表达式」+ `]`；函数调用表达式 = 「求值为函数对象的表达式」+ 零个或多个实参表达式。
> - **最常见的构建手段是运算符（operator）**：运算符**以某种方式组合其操作数的值**（通常是两个）**并求值为一个新值**（本书有时简说成运算符"返回"一个值）。
>
> 本章文档化 **JS 的全部运算符**，同时也解释**不使用运算符的表达式**（如数组索引、函数调用）。有 C 风格语法语言基础的人会发现大部分语法已经熟悉。

#### 4.1 Primary Expressions（p62）

**Primary expressions（初级表达式）** = **最简单的、独立存在、不包含任何更简单表达式的表达式**。三类：

| 类型 | 例子 |
|---|---|
| **常量或字面量值** | `1.23`（数字字面量）、`"hello"`（字符串字面量）、`/pattern/`（正则字面量） |
| **某些语言关键字** | `true`、`false`、`null`、`this` |
| **变量引用** | `i`、`sum`、`undefined` |

**关键字类初级表达式**：

```javascript
true       // Evalutes to the boolean true value
false      // Evaluates to the boolean false value
null       // Evaluates to the null value
this       // Evaluates to the "current" object
```

> [!note] `this` 的特殊性
> **与其他关键字不同，`this` 不是常量 —— 它在程序的不同位置求值为不同的值。**
> `this` 用于面向对象编程：**在方法体内，`this` 求值为调用该方法的那个对象**。详见 §4.5、第 8 章（尤其 §8.2.2）、第 9 章。

**变量引用类**：

```javascript
i             // Evaluates to the value of the variable i.
sum           // Evaluates to the value of the variable sum.
undefined     // The value of the "undefined" property of the global object
```

> [!warning] 易错点
> **当任何标识符单独出现在程序中时，JS 假定它是变量、常量或全局对象的属性并查找其值。**
> **如果不存在该名字的变量，求值这个不存在的变量会抛 `ReferenceError`。**

#### 4.2 Object and Array Initializers（p62）

| 要点 | 说明 |
|---|---|
| 本质 | **值是一个新创建的对象或数组的表达式**，有时被称为**对象字面量（object literal）和数组字面量** |
| ⚠️ **不是初级表达式** | 与真正的字面量不同，**它们包含若干指定属性和元素值的子表达式** |

**数组初始化器**：

```javascript
[]         // An empty array: no expressions inside brackets means no elements
[1+2,3+4]  // A 2-element array.  First element is 3, second is 7
```

| 规则 | 说明 |
|---|---|
| 语法 | **方括号内、逗号分隔的表达式列表** |
| 嵌套 | 元素表达式本身可以是数组初始化器 → **可创建嵌套数组**：`let matrix = [[1,2,3], [4,5,6], [7,8,9]];` |
| ⚠️ **求值时机** | **元素表达式在每次求值数组初始化器时都会被求值** —— 这意味着**数组初始化器表达式的值每次求值可能不同** |
| **稀疏** | **只需在逗号之间省略值**即可包含 `undefined` 元素：`let sparseArray = [1,,,,5];`（**5 个元素，其中 3 个 `undefined`**） |
| **尾随逗号** | **允许在最后一个表达式后加一个尾随逗号，不会创建 `undefined` 元素**。但**任何对最后一个表达式之后索引的数组访问表达式必然求值为 `undefined`** |

**对象初始化器**：

```javascript
let p = { x: 2.3, y: -1.2 };  // An object with 2 properties
let q = {};                   // An empty object with no properties
q.x = 2.3; q.y = -1.2;        // Now q has the same properties as p
```

| 规则 | 说明 |
|---|---|
| 语法差异 | **方括号换成花括号**，**每个子表达式前面加上属性名和冒号** |
| ES6 增强 | **对象字面量在 ES6 有更丰富的语法**（详见 §6.10） |
| 嵌套 | 允许 |

```javascript
let rectangle = {
    upperLeft: { x: 2, y: 2 },
    lowerRight: { x: 4, y: 5 }
};
```

#### 4.3 Function Definition Expressions（p63）

**函数定义表达式**定义一个 JS 函数，**该表达式的值就是新定义的那个函数**。**某种意义上，函数定义表达式就是"函数字面量"**，正如对象初始化器是"对象字面量"。

```javascript
// This function returns the square of the value passed to it.
let square = function(x) { return x * x; };
```

| 结构 | 说明 |
|---|---|
| 典型形式 | 关键字 `function` + **括号内逗号分隔的零个或多个标识符（参数名）** + **花括号内的 JS 代码块（函数体）** |
| 可选 | **也可以为函数包含名字**；函数也可以用**函数语句（function statement）**而非函数表达式定义 |
| ES6 | 函数表达式可以用**紧凑的新"箭头函数"语法** |
| 完整细节 | 第 8 章 |

#### 4.4 Property Access Expressions（p64）

**两种属性访问语法**：

```javascript
expression . identifier
expression [ expression ]
```

```javascript
let o = {x: 1, y: {z: 3}}; // An example object
let a = [o, 4, [5, 6]];    // An example array that contains the object
o.x                        // => 1: property x of expression o
o.y.z                      // => 3: property z of expression o.y
o["x"]                     // => 1: property x of object o
a[1]                       // => 4: element at index 1 of expression a
a[2]["1"]                  // => 6: element at index 1 of expression a[2]
a[0].x                     // => 1: property x of expression a[0]
```

**求值规则**：

1. **`.` 或 `[` 之前的表达式先被求值**。
2. **如果该值是 `null` 或 `undefined`，表达式抛 `TypeError`** —— 因为**这是唯二不能有属性的 JS 值**。
3. **点号 + 标识符**：查找该标识符命名的属性的值，成为整个表达式的值。
4. **方括号 + 另一个表达式**：**该第二个表达式被求值并转换成字符串**；整个表达式的值就是**以该字符串命名的属性的值**。
5. **无论哪种，如果命名的属性不存在，属性访问表达式的值就是 `undefined`。**

**何时必须用方括号**：

| 情形 | 说明 |
|---|---|
| 属性名**不是合法标识符**（含空格或标点） | 必须用 `[]` |
| 属性名是**数字**（对数组而言） | 必须用 `[]` |
| **属性名不是静态的，而是计算结果** | 必须用 `[]`（§6.3.1 有例子） |

> [!note] `.identifier` 更简单的前提
> **只能在你想要访问的属性名是合法标识符、且你在写程序时就知道该名字的情况下使用。**

##### 4.4.1 Conditional Property Access（p65）

**ES2020 新增两种属性访问表达式**：

```javascript
expression ?. identifier
expression ?.[ expression ]
```

> [!note] 动机
> **`null` 和 `undefined` 是唯二没有属性的值**。用 `.` 或 `[]` 的常规属性访问中，**如果左边的表达式求值为 `null` 或 `undefined`，会得到 `TypeError`**。
> **可以用 `?.` 和 `?.[]` 语法来防御这类错误。**

| 表达式 | 行为 |
|---|---|
| `a?.b` | **若 `a` 是 `null` 或 `undefined`** → **求值为 `undefined`，根本不尝试访问属性 `b`**；**若 `a` 是其他值** → 求值为 `a.b` 的求值结果（若 `a` 没有名为 `b` 的属性，值又是 `undefined`） |
| 别名 | 有时被称为 **"可选链（optional chaining）"** |

```javascript
let a = { b: null };
a.b?.c.d   // => undefined
```

> [!warning] 必背易错点：短路（short-circuiting）是可选链的核心
> - `a` 是对象 → `a.b` 是合法的属性访问；但 **`a.b` 的值是 `null`，所以 `a.b.c` 会抛 `TypeError`**。
> - 用 `?.` 代替 `.` 就避免了 TypeError，**`a.b?.c` 求值为 `undefined`**。
> - 这意味着 **`(a.b?.c).d` 会抛 `TypeError`**（试图访问 `undefined` 的属性）；
> - **但 —— 这是"可选链"非常重要的一点 —— `a.b?.c.d`（不带括号）直接求值为 `undefined`，不抛错。**
>
> **原因**：**用 `?.` 的属性访问是"短路的"**：**如果 `?.` 左边的子表达式求值为 `null` 或 `undefined`，那么整个表达式立即求值为 `undefined`，不再做任何进一步的属性访问尝试。**

```javascript
let a = { b: {} };
a.b?.c?.d  // => undefined
```

> [!note] 推论
> 当然，**如果 `a.b` 是对象，而该对象没有名为 `c` 的属性，那么 `a.b?.c.d` 还是会抛 `TypeError`** → 这时需要**再使用一个条件属性访问**（如上例的 `a.b?.c?.d`）。

**`?.[]` 的短路与副作用**：

```javascript
let a;          // Oops, we forgot to initialize this variable!
let index = 0;
try {
    a[index++]; // Throws TypeError
} catch(e) {
    index       // => 1: increment occurs before TypeError is thrown
}
a?.[index++]    // => undefined: because a is undefined
index           // => 1: not incremented because ?.[] short-circuits
a[index++]      // !TypeError: can't index undefined.
```

> [!warning] 副作用陷阱
> 在表达式 `a?.[b][c]` 中，**若 `a` 的值是 `null` 或 `undefined`，整个表达式立即求值为 `undefined`，子表达式 `b` 和 `c` 根本不会被求值**。
> **如果 `b` 或 `c` 有副作用，当 `a` 未定义时该副作用不会发生**（上例中 `index++` 被跳过）。

> [!info] 版本状态（原文如实说明）
> **`?.` 和 `?.[]` 的条件属性访问是 JavaScript 最新的特性之一。截至 2020 年初，该新语法在大多数主流浏览器的当前版本或 beta 版本中受支持。**

#### 4.5 Invocation Expressions（p66）

**调用表达式** = JS **调用（执行）函数或方法**的语法：

```javascript
f(0)            // f is the function expression; 0 is the argument expression.
Math.max(x,y,z) // Math.max is the function; x, y, and z are the arguments.
a.sort()        // a.sort is the function; there are no arguments.
```

**求值步骤**：

1. **先求值函数表达式**；
2. **再求值各实参表达式**，产生实参值列表；
3. **如果函数表达式的值不是函数** → **抛 `TypeError`**；
4. **实参值按顺序赋给函数定义时指定的形参名**；
5. **执行函数体**；
6. **若函数用 `return` 返回值** → **该值成为调用表达式的值**；**否则调用表达式的值是 `undefined`**。

（实参表达式数量与形参数量不匹配时的行为见第 8 章。）

**方法调用与 `this`**：

> [!note] 核心规则
> 每个调用表达式都**包含一对括号和左括号前的一个表达式**。**如果该表达式是属性访问表达式，则该调用被称为方法调用（method invocation）**。
> **在方法调用中，作为属性访问主体的那个对象或数组，在函数体执行期间成为 `this` 关键字的值。**
> 这使得**面向对象编程范式**成为可能：函数（这样用时称为"方法"）**操作它们所属的那个对象**。详见第 9 章。

##### 4.5.1 Conditional Invocation（p67）

**ES2020**：可以用 **`?.()`** 代替 `()` 调用函数。

| 场景 | 行为 |
|---|---|
| 常规调用 | **如果左括号左边的表达式是 `null`、`undefined` 或任何非函数** → **抛 `TypeError`** |
| **`?.()`** | **如果 `?.` 左边的表达式求值为 `null` 或 `undefined`** → **整个调用表达式求值为 `undefined`，不抛异常** |

```javascript
function square(x, log) { // The second argument is an optional function
    if (log) {            // If the optional function is passed
        log(x);           // Invoke it
    }
    return x * x;         // Return the square of the argument
}
```

```javascript
function square(x, log) { // The second argument is an optional function
    log?.(x);             // Call the function if there is one
    return x * x;         // Return the square of the argument
}
```

> [!warning] 重要限制
> **`?.()` 只检查左边是否为 `null` 或 `undefined`，它并不验证该值真的是一个函数。**
> 所以上例的 `square()` **如果你传两个数字给它，仍然会抛异常**。

**`?.()` 的短路**：

```javascript
let f = null, x = 0;
try {
    f(x++); // Throws TypeError because f is null
} catch(e) {
    x       // => 1: x gets incremented before the exception is thrown
}
```

```javascript
f?.(x++)    // => undefined: f is null, but no exception thrown
x           // => 1: increment is skipped because of short-circuiting
```

**三种写法的区别（必背）**：

```javascript
o.m()     // Regular property access, regular invocation
o?.m()    // Conditional property access, regular invocation
o.m?.()   // Regular property access, conditional invocation
```

| 表达式 | 要求 |
|---|---|
| `o.m()` | **`o` 必须是对象**，有属性 `m`，且**`m` 的值必须是函数** |
| `o?.m()` | **若 `o` 是 `null`/`undefined`** → 求值为 `undefined`；**若 `o` 是其他任何值**，则**它必须有属性 `m` 且 `m` 的值是函数** |
| `o.m?.()` | **`o` 不能是 `null`/`undefined`**；**如果它没有属性 `m`，或该属性的值是 `null`** → 整个表达式求值为 `undefined` |

> [!info] 版本状态（原文如实说明）
> **截至 2020 年最初几个月，该新语法在大多数主流浏览器的当前版本或 beta 版本中受支持。**

#### 4.6 Object Creation Expressions（p68）

**对象创建表达式**创建一个新对象并**调用一个函数（称为构造函数）来初始化该对象的属性**。与调用表达式类似，**只是前面加了 `new` 关键字**：

```javascript
new Object()
new Point(2,3)
```

| 要点 | 说明 |
|---|---|
| 省略括号 | **如果没有实参传给构造函数，可以省略那对空括号**：`new Object`、`new Date` |
| 表达式的值 | **新创建的那个对象** |
| 构造函数详述 | 第 9 章 |

#### 4.7 Operator Overview（p68）

**Table 4-1. JavaScript operators**（按**优先级从高到低**排列）：

| Operator | Operation | A | N | Types |
|---|---|---|---|---|
| `++` | Pre- or post-increment | R | 1 | lval→num |
| `--` | Pre- or post-decrement | R | 1 | lval→num |
| `-` | Negate number | R | 1 | num→num |
| `+` | Convert to number | R | 1 | any→num |
| `~` | Invert bits | R | 1 | int→int |
| `!` | Invert boolean value | R | 1 | bool→bool |
| `delete` | Remove a property | R | 1 | lval→bool |
| `typeof` | Determine type of operand | R | 1 | any→str |
| `void` | Return undefined value | R | 1 | any→undef |
| `**` | Exponentiate | R | 2 | num,num→num |
| `*`, `/`, `%` | Multiply, divide, remainder | L | 2 | num,num→num |
| `+`, `-` | Add, subtract | L | 2 | num,num→num |
| `+` | Concatenate strings | L | 2 | str,str→str |
| `<<` | Shift left | L | 2 | int,int→int |
| `>>` | Shift right with sign extension | L | 2 | int,int→int |
| `>>>` | Shift right with zero extension | L | 2 | int,int→int |
| `<`, `<=`, `>`, `>=` | Compare in numeric order | L | 2 | num,num→bool |
| `<`, `<=`, `>`, `>=` | Compare in alphabetical order | L | 2 | str,str→bool |
| `instanceof` | Test object class | L | 2 | obj,func→bool |
| `in` | Test whether property exists | L | 2 | any,obj→bool |
| `==` | Test for non-strict equality | L | 2 | any,any→bool |
| `!=` | Test for non-strict inequality | L | 2 | any,any→bool |
| `===` | Test for strict equality | L | 2 | any,any→bool |
| `!==` | Test for strict inequality | L | 2 | any,any→bool |
| `&` | Compute bitwise AND | L | 2 | int,int→int |
| `^` | Compute bitwise XOR | L | 2 | int,int→int |
| `\|` | Compute bitwise OR | L | 2 | int,int→int |
| `&&` | Compute logical AND | L | 2 | any,any→any |
| `\|\|` | Compute logical OR | L | 2 | any,any→any |
| `??` | Choose 1st defined operand | L | 2 | any,any→any |
| `?:` | Choose 2nd or 3rd operand | R | 3 | bool,any,any→any |
| `=` | Assign to a variable or property | R | 2 | lval,any→any |
| `**=`, `*=`, `/=`, `%=`, `+=`, `-=`, `&=`, `^=`, `\|=`, `<<=`, `>>=`, `>>>=` | Operate and assign | R | 2 | lval,any→any |
| `,` | Discard 1st operand, return 2nd | L | 2 | any,any→any |

> [!info] 建议复习原书图表：第 68-69 页 - 表 4-1
> 核心结论：**表 4-1 按运算符优先级组织 —— 列在前的优先级高于列在后的**；**被水平线分隔的运算符属于不同优先级层次**。
> 三列含义：**A = 结合性（L 左到右 / R 右到左）**，**N = 操作数个数**，**Types = 期望的操作数类型（箭头前）与结果类型（箭头后）**。
>
> ⚠️ **语料说明**：纯文本抽取丢失了表 4-1 中的**水平分隔线**，故上表**只保证原文顺序**（顺序即优先级从高到低），**不重画分隔线以免伪造**。

> [!note] 关键字运算符
> **大多数运算符用标点字符表示（如 `+` 和 `=`），但有些用关键字表示（如 `delete` 和 `instanceof`）。**
> **关键字运算符就是常规的运算符**，与用标点表示的那些一样，**只是语法没那么简洁**。

##### 4.7.1 Number of Operands（p70）

| 元数（arity） | 说明 | 例子 |
|---|---|---|
| **二元（binary）** | 大多数 JS 运算符；**把两个表达式组合成一个更复杂的表达式**，期望两个操作数 | `*` |
| **一元（unary）** | **把单个表达式转换成单个更复杂的表达式** | `-x` 中的 `-`（取负） |
| **三元（ternary）** | **JS 只支持一个** —— **条件运算符 `?:`**，把三个表达式组合成一个 | `?:` |

##### 4.7.2 Operand and Result Type（p70）

| 要点 | 说明 |
|---|---|
| 类型要求 | **有些运算符可用于任何类型的值**，但**大多数期望特定类型的操作数**，且**大多数返回（求值为）特定类型的值**。表 4-1 的 Types 列指定了操作数类型（箭头前）和结果类型（箭头后） |
| **自动转换** | **JS 运算符通常按需转换操作数的类型**（§3.9）。`*` 期望数字操作数，但 **`"3" * "5"` 是合法的**，因为 JS 能把操作数转成数字；**该表达式的值是数字 15，当然不是字符串 "15"** |
| **布尔上下文** | 记住**每个 JS 值非 truthy 即 falsy**，所以**期望布尔操作数的运算符可以用任何类型的操作数** |
| **行为依赖类型** | **有些运算符的行为随操作数类型而变**：最显著的 **`+` 对数字相加、对字符串拼接**；**`<` 等比较运算符按操作数类型做数值序或字母序比较** |
| **`lval`** | 赋值运算符和另外几个运算符期望 **`lval`** 类型的操作数。**lvalue 是一个历史术语，意思是"可以合法出现在赋值表达式左侧的表达式"**。**在 JS 中，变量、对象的属性、数组的元素是 lvalues** |

##### 4.7.3 Operator Side Effects（p71）

| 有副作用的 | 说明 |
|---|---|
| **赋值运算符** | 最明显的例子：**给变量或属性赋值，会改变使用该变量或属性的任何表达式的值** |
| **`++` 和 `--`** | 类似，因为**它们执行隐式赋值** |
| **`delete`** | **删除属性类似于（但并不等同于）给该属性赋 `undefined`** |
| **函数调用 / 对象创建表达式** | **如果函数体或构造函数体中使用的任何运算符有副作用，则它们也有副作用** |

> [!note] 反面：无副作用
> **求值像 `2 * 3` 这样的简单表达式永远不会影响程序状态，程序将来执行的任何计算都不会受该求值影响。**
> **除上述之外，没有其他 JS 运算符有副作用。**

##### 4.7.4 Operator Precedence（p71）

```javascript
w = x + y*z;
```

- **`*` 的优先级高于 `+`** → **先做乘法再做加法**；
- **`=` 优先级最低** → **赋值在右边所有运算完成后才执行**。

```javascript
w = (x + y)*z;
```

**用括号可以覆盖运算符优先级**。

> [!warning] 重要例外：属性访问和调用表达式
> **属性访问和调用表达式的优先级高于表 4-1 中列出的任何运算符。**
> ```javascript
> // my is an object with a property named functions whose value is an
> // array of functions. We invoke function number x, passing it argument
> // y, and then we ask for the type of the value returned.
> typeof my.functions[x](y)
> ```
> **虽然 `typeof` 是优先级最高的运算符之一，但 `typeof` 运算是作用在属性访问、数组索引和函数调用的结果上的 —— 这三者的优先级都高于运算符。**

> [!tip] 实用建议（原文）
> **实践中，只要你对运算符的优先级有一丝不确定，最简单的做法就是用括号把求值顺序显式化。**
> **真正需要记住的规则是这几条：乘法和除法在加法和减法之前执行；赋值优先级非常低，几乎总是最后执行。**

> [!warning] 新运算符的优先级未定义（ES2020 的坑）
> **往 JS 里加新运算符时，它们并不总能自然融入这个优先级体系**：
> 1. **`??` 运算符（§4.13.2）**在表中显示为**比 `||` 和 `&&` 优先级低**，但**事实上它相对于这两个运算符的优先级是未定义的** —— **ES2020 要求你在把 `??` 与 `||` 或 `&&` 混用时显式使用括号**。
> 2. **新的 `**` 求幂运算符**相对于**一元取负运算符**的优先级**也没有良好定义** —— **把取负与求幂结合时必须用括号**。

##### 4.7.5 Operator Associativity（p72）

**结合性（associativity）** = **指定相同优先级的操作按什么顺序执行**。表 4-1 的 A 列：**L = 左到右，R = 右到左**。

```javascript
w = x - y - z;      // 左结合
w = ((x - y) - z);  // 等价形式
```

```javascript
y = a ** b ** c;
x = ~-y;
w = x = y = z;
q = a?b:c?d:e?f:g;
```

等价于：

```javascript
y = (a ** (b ** c));
x = ~(-y);
w = (x = (y = z));
q = a?b:(c?d:(e?f:g));
```

> [!note] 右结合的四种运算符
> **求幂（`**`）、一元运算符、赋值运算符、三元条件运算符**具有**右到左**结合性。

##### 4.7.6 Order of Evaluation（p72）

> [!note] 核心区分（易混淆）
> **运算符优先级和结合性指定的是"运算执行"的顺序，但不指定"子表达式被求值"的顺序。**
> **JavaScript 总是严格按从左到右的顺序求值表达式。**

```javascript
w = x + y * z
```

**求值顺序**：**先求值子表达式 `w`，然后是 `x`、`y`、`z`**；然后 **把 `y` 和 `z` 的值相乘，加到 `x` 的值上，再赋给表达式 `w` 指定的变量或属性**。

> [!warning] 加括号能改变什么、不能改变什么
> **加括号可以改变乘法、加法和赋值的相对顺序，但不能改变从左到右的求值顺序。**
> **求值顺序只在被求值的某个表达式具有影响另一个表达式值的副作用时才有区别** —— 如果表达式 `x` 递增了一个被表达式 `z` 使用的变量，那么 **`x` 在 `z` 之前被求值**这个事实就很重要。

#### 4.8 Arithmetic Expressions（p73）

> [!note] BigInt 适用性
> **这些算术运算符中的大多数（除特别说明外）可以用于 `BigInt`（§3.2.5）操作数或常规数字，只要你不混用这两种类型。**

**五个基本运算符**（`**`、`*`、`/`、`%`、`-`）的行为：**求值操作数 → 必要时把值转成数字 → 计算幂、积、商、余数或差**。

| 规则 | 说明 |
|---|---|
| 无法转数字的非数字操作数 | **转换成 `NaN`** |
| 任一操作数是（或转成）`NaN` | **运算结果（几乎总是）`NaN`** |

**`**`（求幂，ES2016）**：

| 要点 | 说明 |
|---|---|
| 优先级 | **高于 `*`、`/`、`%`**（后者又高于 `+`、`-`） |
| 结合性 | **与其他运算符不同，`**` 是右到左工作的** → **`2**2**3` 等同于 `2**8`，而不是 `4**3`** |
| ⚠️ **`-3**2` 的歧义** | 取决于一元负号与求幂的相对优先级，该表达式可能表示 **`(-3)**2`** 或 **`-(3**2)`**。**不同语言处理方式不同**；**JavaScript 不偏袒任何一方，而是直接把省略括号的情况定为语法错误**，**强制你写出无歧义的表达式** |
| 版本 | **`**` 是 JS 最新的算术运算符，随 ES2016 加入** |
| 等价物 | **`Math.pow()` 从 JS 最早版本起就可用，它执行与 `**` 完全相同的运算** |

**`/`（除法）**：

- **如果你习惯了区分整数和浮点数的语言，你可能期望整数除整数得到整数结果**。
- ⚠️ **但在 JavaScript 中，所有数字都是浮点数，所以所有除法运算的结果都是浮点数**：**`5/2` 求值为 `2.5`，不是 `2`**。
- **除以零得到正无穷或负无穷**；**`0/0` 求值为 `NaN`** —— **这两种情况都不报错**。

**`%`（取模）**：

| 要点 | 说明 |
|---|---|
| 语义 | 计算**第一个操作数对第二个操作数取模**，即**第一个操作数被第二个操作数整除后的余数** |
| **符号** | **结果的符号与第一个操作数的符号相同** → **`5 % 2` 求值为 `1`，`-5 % 2` 求值为 `-1`** |
| 浮点 | **虽然取模运算符通常用于整数操作数，它也适用于浮点值**：**`6.5 % 2.1` 求值为 `0.2`** |

##### 4.8.1 The + Operator（p74）

```javascript
1 + 2                        // => 3
"hello" + " " + "there"      // => "hello there"
"1" + "2"                    // => "12"
```

> [!note] 转换规则的核心（必背）
> **`+` 的转换规则优先字符串拼接**：**如果任一操作数是字符串，或者是一个会转成字符串的对象，另一个操作数就被转成字符串并执行拼接**。
> **只有在两个操作数都不是"类字符串"时，才执行加法。**

**`+` 的技术行为（三步）**：

1. **如果任一操作数值是对象**，用 §3.9.3 描述的**对象到原始值算法**转换它。
   - **`Date` 对象通过其 `toString()` 方法转换**；
   - **所有其他对象通过 `valueOf()` 转换，前提是该方法返回原始值**；
   - **但大多数对象没有有用的 `valueOf()` 方法，所以它们也通过 `toString()` 转换**。
2. **对象到原始值转换之后，如果任一操作数是字符串**，另一个被转成字符串并**执行拼接**。
3. **否则，两个操作数都被转成数字（或 `NaN`）并执行加法**。

```javascript
1 + 2         // => 3: addition
"1" + "2"     // => "12": concatenation
"1" + 2       // => "12": concatenation after number-to-string
1 + {}        // => "1[object Object]": concatenation after object-to-string
true + true   // => 2: addition after boolean-to-number
2 + null      // => 2: addition after null converts to 0
2 + undefined // => NaN: addition after undefined converts to NaN
```

> [!warning] 易错点：`+` 不满足结合律（当字符串与数字混用时）
> ```javascript
> 1 + 2 + " blind mice"    // => "3 blind mice"
> 1 + (2 + " blind mice")  // => "12 blind mice"
> ```
> **结果可能取决于运算执行的顺序**：
> - 第一行**没有括号，`+` 是左结合的** → **两个数字先相加，其和再与字符串拼接**。
> - 第二行**括号改变了运算顺序**：**数字 2 先与字符串拼接产生新字符串**，**然后数字 1 与新字符串拼接产生最终结果**。

##### 4.8.2 Unary Arithmetic Operators（p75）

| 要点 | 说明 |
|---|---|
| 共同点 | **一元运算符修改单个操作数的值以产生新值**；**在 JS 中一元运算符都有高优先级，且都是右结合的** |
| 类型转换 | **`+`、`-`、`++`、`--` 都会在必要时把其单个操作数转换成数字** |
| 注意 | **标点 `+` 和 `-` 既用作一元运算符也用作二元运算符** |

| 运算符 | 说明 |
|---|---|
| **一元加 `+`** | **把操作数转换成数字（或 `NaN`）并返回该转换后的值**。**操作数已经是数字时什么都不做**。<br>⚠️ **不能用于 `BigInt` 值**，因为它们无法转换成常规数字 |
| **一元减 `-`** | **必要时把操作数转成数字，然后改变结果的符号** |
| **递增 `++`** | **把单个操作数加 1**。**操作数必须是 lvalue**（变量、数组元素或对象属性）。**把操作数转成数字、加 1、再把递增后的值赋回该变量/元素/属性** |
| **递减 `--`** | **期望 lvalue 操作数**。**把操作数的值转成数字、减 1、再把递减后的值赋回该操作数** |

**前置 vs 后置（必背）**：

| 形式 | 返回值 |
|---|---|
| **前置递增（pre-increment）** `++i` | **递增操作数，并求值为该操作数递增后的值** |
| **后置递增（post-increment）** `i++` | **递增操作数，但求值为该操作数未递增前的值** |
| **前置递减** `--i` | **递减并返回递减后的值** |
| **后置递减** `i--` | **递减操作数，但返回未递减前的值** |

```javascript
let i = 1, j = ++i;    // i and j are both 2
let n = 1, m = n++;    // n is 2, m is 1
```

> [!warning] 易错点：`x++` 不总是等同于 `x = x + 1`
> **`++` 运算符从不执行字符串拼接：它总是把操作数转成数字再递增。**
> **如果 `x` 是字符串 `"1"`，`++x` 是数字 `2`，但 `x+1` 是字符串 `"11"`。**

> [!warning] ASI 陷阱（呼应 §2.6 的例外 2）
> **由于 JS 的自动分号插入，你不能在后置递增运算符与它前面的操作数之间插入换行。**
> **如果你插了，JS 会把该操作数当作自成一个完整语句，并在它之前插入分号。**
> （后置 `--` 同理：**用在操作数之后时，操作数与运算符之间不允许有换行**。）

> [!note] 常见用途
> `++` 的前置和后置形式**最常用于递增控制 `for` 循环的计数器**（§5.4.3）。

##### 4.8.3 Bitwise Operators（p77）

> [!tip] 阅读建议（原文）
> 这些运算符**在 JS 编程中不常用**；**如果你不熟悉整数的二进制表示，包括负整数的二进制补码表示，你大概可以跳过本节**。
> 之所以把它们归类为算术运算符，**是因为它们操作数值操作数并返回数值**。

**总体规则**：

| 规则 | 说明 |
|---|---|
| 操作数 | **期望整数操作数，且表现得好像那些值被表示为 32 位整数而不是 64 位浮点值** |
| 转换 | **必要时把操作数转成数字，然后通过丢弃任何小数部分和第 32 位之外的任何位，把数值强制为 32 位整数** |
| 位移量 | **移位运算符要求右侧操作数在 0 到 31 之间**。把该操作数转成**无符号 32 位整数**后，**丢弃第 5 位之外的任何位**，得到合适范围的数 |
| ⚠️ 意外 | **`NaN`、`Infinity` 和 `-Infinity` 用作这些位运算运算符的操作数时都转换成 `0`** |
| BigInt | **除 `>>>` 之外的所有位运算运算符都可以用于常规数字操作数或 `BigInt` 操作数** |

| 运算符 | 语义 | 例子 |
|---|---|---|
| **按位与 `&`** | 对整数实参的**每一位执行布尔 AND**。**只有在两个操作数中对应位都为 1 时，结果的该位才被置位** | `0x1234 & 0x00FF` → `0x0034` |
| **按位或 `\|`** | 每一位执行布尔 OR。**两个操作数中任一个（或两个）对应位为 1，结果的该位就置位** | `0x1234 \| 0x00FF` → `0x12FF` |
| **按位异或 `^`** | 每一位执行布尔**异或**：**两个操作数中恰好一个为 true**。**只有两个操作数中对应位恰有一个为 1 时，结果的该位才置位** | `0xFF00 ^ 0xF0F0` → `0x0FF0` |
| **按位非 `~`** | **一元**，出现在单个整数操作数之前，**反转操作数中的所有位**。**由于 JS 中有符号整数的表示方式，对值应用 `~` 等价于改变其符号并减 1** | `~0x0F` → `0xFFFFFFF0`，即 **−16** |
| **左移 `<<`** | 把第一个操作数的所有位**向左移动**第二个操作数指定的位数（**0 到 31 之间的整数**）。**新的第一位用 0，第 32 位的值丢失**。**左移 1 位等价于乘以 2，左移 2 位等价于乘以 4**，依此类推 | **`7 << 2` → 28** |
| **带符号右移 `>>`** | 向右移动指定位数。**移出右边的位丢失**。**左边填充的位取决于原操作数的符号位，以保持结果的符号**：**第一个操作数为正 → 高位补 0；为负 → 高位补 1**。**正值右移 1 位等价于除以 2（丢弃余数），右移 2 位等价于整除 4**，依此类推 | **`7 >> 1` → 3**；**注意 `-7 >> 1` → `-4`** |
| **零填充右移 `>>>`** | 与 `>>` 一样，**只是左边移入的位总是 0，无论第一个操作数的符号是什么**。**当你想把有符号 32 位值当作无符号整数处理时很有用** | **`-1 >> 4` → `-1`**，但 **`-1 >>> 4` → `0x0FFFFFFF`** |

> [!warning] `>>>` 是唯一不能用于 BigInt 的位运算符
> **原因**：**`BigInt` 不像 32 位整数那样通过设置高位来表示负数**，而**`>>>` 这个运算符只对那种特定的二进制补码表示才有意义**。

#### 4.9 Relational Expressions（p78）

> [!note] 共同特征
> 这些运算符**测试两个值之间的关系**（如"相等"、"小于"、"是……的属性"）**并根据该关系是否存在返回 `true` 或 `false`**。
> **关系表达式总是求值为布尔值**，该值**常用于控制 `if`、`while` 和 `for` 语句的执行流程**（第 5 章）。
> 后续小节记录：**相等与不等运算符**、**比较运算符**，以及 JS 另外两个关系运算符 **`in` 和 `instanceof`**。

##### 4.9.1 Equality and Inequality Operators（p79）

| 运算符 | 名称 | 语义 |
|---|---|---|
| `===` | **严格相等运算符**（有时称**恒等运算符**） | 用**严格的同一性定义**检查两个操作数是否"identical" |
| `==` | **相等运算符** | 用**更宽松的、允许类型转换**的同一性定义检查两个操作数是否"equal" |
| `!==` | 严格不等 | **`===` 的精确反面**：两值严格相等时返回 `false`，否则 `true` |
| `!=` | 不等 | **`==` 的精确反面**：两值按 `==` 相等时返回 `false`，否则 `true` |

**三个 `=` 的读法（原文建议）**：

| 运算符 | 建议读作 |
|---|---|
| `=` | **"gets"（得到）** 或 **"is assigned"（被赋值为）** |
| `==` | **"is equal to"（等于）** |
| `===` | **"is strictly equal to"（严格等于）** |

> [!warning] 强烈建议（原文原话）
> **`==` 运算符是 JavaScript 的遗留特性，被广泛认为是 bug 的来源。**
> **你几乎总是应该用 `===` 代替 `==`，用 `!==` 代替 `!=`。**

**背景回顾**：**JS 对象按引用比较，不按值**（§3.8）。**一个对象等于它自己，但不等于任何其他对象**。**如果两个不同的对象有相同数量、相同名字和相同值的属性，它们仍然不相等**。**同样，两个元素相同且顺序相同的数组也互不相等。**

**严格相等 `===` 的规则（不做任何类型转换）**：

| # | 规则 |
|---|---|
| 1 | **如果两个值类型不同，它们不相等** |
| 2 | **如果两个值都是 `null` 或都是 `undefined`，它们相等** |
| 3 | **如果两个值都是布尔值 `true` 或都是布尔值 `false`，它们相等** |
| 4 | **如果其中一个（或两个）值是 `NaN`，它们不相等**（**这令人惊讶，但 `NaN` 值永远不等于任何其他值，包括它自己！** 要检查值 `x` 是否为 `NaN`，用 **`x !== x`** 或全局 **`isNaN()`** 函数） |
| 5 | **如果两个值都是数字且值相同，它们相等**。**如果一个值是 `0` 而另一个是 `-0`，它们也相等** |
| 6 | **如果两个值都是字符串，且在相同位置包含完全相同的 16 位值**（见 §3.3 的侧栏），它们相等。**长度或内容不同则不相等**。**两个字符串可能有相同的含义和相同的视觉外观，但仍用不同的 16 位值序列编码 —— JS 不执行 Unicode 规范化，这样的一对字符串不被 `===` 或 `==` 认为相等** |
| 7 | **如果两个值引用同一个对象、数组或函数，它们相等**。**如果它们引用不同的对象，即使两个对象有完全相同的属性，它们也不相等** |

**宽松相等 `==` 的规则**：

| # | 规则 |
|---|---|
| 1 | **如果两个值类型相同**，按上述**严格相等**测试它们。**严格相等则相等；不严格相等则不相等** |
| 2 | **如果两个值类型不同**，`==` 仍可能认为它们相等，使用以下规则和类型转换： |
| 2a | — **如果一个值是 `null`，另一个是 `undefined`，它们相等** |
| 2b | — **如果一个值是数字，另一个是字符串，把字符串转成数字，用转换后的值再比较一次** |
| 2c | — **如果任一值是 `true`，把它转成 `1` 再比较一次；如果任一值是 `false`，把它转成 `0` 再比较一次** |
| 2d | — **如果一个值是对象，另一个是数字或字符串，用 §3.9.3 描述的算法把对象转成原始值，再比较一次**。**对象通过其 `toString()` 方法或 `valueOf()` 方法转换为原始值**。**核心 JS 的内置类先尝试 `valueOf()` 转换再尝试 `toString()` 转换，`Date` 类除外 —— 它执行 `toString()` 转换** |
| 2e | — **任何其他值组合都不相等** |

```javascript
"1" == true  // => true
```

> [!note] 上例的推导（原文逐步解释）
> 这个表达式求值为 `true`，表明这两个看起来截然不同的值实际上是相等的：
> 1. **布尔值 `true` 先被转换成数字 `1`**，再比较一次；
> 2. **接着字符串 `"1"` 被转换成数字 `1`**；
> 3. **两个值现在相同，比较返回 `true`**。

##### 4.9.2 Comparison Operators（p81）

| 运算符 | 语义 |
|---|---|
| `<` | 第一个操作数**小于**第二个 → `true`，否则 `false` |
| `>` | 第一个操作数**大于**第二个 → `true`，否则 `false` |
| `<=` | 第一个操作数**小于或等于**第二个 → `true`，否则 `false` |
| `>=` | 第一个操作数**大于或等于**第二个 → `true`，否则 `false` |

**操作数与转换规则**：

| # | 规则 |
|---|---|
| 0 | **这些比较运算符的操作数可以是任何类型**。**但比较只能对数字和字符串执行**，所以**不是数字或字符串的操作数会被转换** |
| 1 | **如果任一操作数求值为对象**，该对象**按 §3.9.3 末尾所述转换成原始值**；**如果其 `valueOf()` 方法返回原始值，就用那个值**；**否则使用其 `toString()` 方法的返回值** |
| 2 | **任何必要的对象到原始值转换之后，如果两个操作数都是字符串**，则**按字母序比较两个字符串** —— 其中"字母序"由**组成字符串的 16 位 Unicode 值的数值序**定义 |
| 3 | **对象到原始值转换之后，如果至少一个操作数不是字符串**，则**两个操作数都被转换成数字并按数值比较**。**`0` 和 `-0` 被认为相等**。**`Infinity` 大于除它自身之外的任何数字，`-Infinity` 小于除它自身之外的任何数字**。**如果任一操作数是（或转换成）`NaN`，则比较运算符总是返回 `false`**。⚠️ **虽然算术运算符不允许 `BigInt` 值与常规数字混用，但比较运算符允许数字与 `BigInt` 之间的比较** |

> [!warning] 易错点：字符串比较的"字母序"是 Unicode 码位序
> **记住 JS 字符串是 16 位整数值的序列，字符串比较只是对两个字符串中的值做数值比较。**
> **Unicode 定义的数值编码顺序可能不匹配任何特定语言或地区使用的传统排序（collation）顺序。**
> **特别注意：字符串比较是大小写敏感的，且所有大写 ASCII 字母都"小于"所有小写 ASCII 字母。**
> 这条规则**如果你没预期到，会导致令人困惑的结果**：**按 `<` 运算符，字符串 `"Zoo"` 排在字符串 `"aardvark"` 之前。**

> [!tip] 更健壮的字符串比较方案（原文给出三条）
> 1. **`String.localeCompare()` 方法** —— **还考虑了特定地区（locale-specific）的字母序定义**；
> 2. **大小写不敏感比较** —— 用 **`String.toLowerCase()`** 或 **`String.toUpperCase()`** 把字符串统一成全小写或全大写；
> 3. （区域感知排序另见 §11.7.3）

> [!note] `+` 与比较运算符的"偏好"相反（核心对比，必背）
> **`+` 偏爱字符串**：**只要任一操作数是字符串就执行拼接**。
> **比较运算符偏爱数字**：**只有当两个操作数都是字符串时才执行字符串比较**。
> ```javascript
> 1 + 2        // => 3: addition.
> "1" + "2"    // => "12": concatenation.
> "1" + 2      // => "12": 2 is converted to "2".
> 11 < 3       // => false: numeric comparison.
> "11" < "3"   // => true: string comparison.
> "11" < 3     // => false: numeric comparison, "11" converted to 11.
> "one" < 3    // => false: numeric comparison, "one" converted to NaN.
> ```

> [!warning] 易错点：`<=` / `>=` 不依赖相等运算符
> **`<=`（小于等于）和 `>=`（大于等于）运算符并不依赖相等或严格相等运算符来判断两个值是否"相等"**。
> 相反：**"小于等于"运算符被简单定义为"不大于"**，**"大于等于"运算符被定义为"不小于"**。
> **唯一的例外是**：**当任一操作数是（或转换成）`NaN` 时，四个比较运算符全都返回 `false`**。

##### 4.9.3 The in Operator（p83）

| 操作数 | 要求 |
|---|---|
| **左侧** | **字符串、symbol，或可以转换成字符串的值** |
| **右侧** | **对象** |
| **结果** | **如果左侧的值是右侧对象的属性名，求值为 `true`** |

```javascript
let point = {x: 1, y: 1};  // Define an object
"x" in point               // => true: object has property named "x"
"z" in point               // => false: object has no "z" property.
"toString" in point        // => true: object inherits toString method
let data = [7,8,9];        // An array with elements (indices) 0, 1, and 2
"0" in data                // => true: array has an element "0"
1 in data                  // => true: numbers are converted to strings
3 in data                  // => false: no element 3
```

> [!warning] 易错点：继承的属性也算
> `"toString" in point` 为 `true` —— 因为**对象继承了 `toString` 方法**。`in` 检查的是**原型链上的属性**，不只是自有属性。

##### 4.9.4 The instanceof Operator（p83）

| 操作数 | 要求 |
|---|---|
| **左侧** | **一个对象** |
| **右侧** | **标识一类对象的东西**；由于 **JS 中对象的类由初始化它们的构造函数定义**（第 9 章），**`instanceof` 的右操作数应当是一个函数** |
| **结果** | **左侧对象是右侧类的实例** → `true`，否则 `false` |

```javascript
let d = new Date();  // Create a new object with the Date() constructor
d instanceof Date    // => true: d was created with Date()
d instanceof Object  // => true: all objects are instances of Object
d instanceof Number  // => false: d is not a Number object
let a = [1, 2, 3];   // Create an array with array literal syntax
a instanceof Array   // => true: a is an array
a instanceof Object  // => true: all arrays are objects
a instanceof RegExp  // => false: arrays are not regular expressions
```

| 规则 | 说明 |
|---|---|
| **所有对象都是 `Object` 的实例** | — |
| **考虑"超类"** | `instanceof` 在判断一个对象是否是某个类的实例时，**会考虑"superclasses"（父类）** |
| **左操作数不是对象** | **`instanceof` 返回 `false`** |
| **右操作数不是对象的类** | **抛 `TypeError`** |

> [!note] 底层机制（必背，连接 **原型**）
> 要理解 `instanceof` 的工作原理，**必须理解"**原型**链（prototype chain）"** —— **这是 JavaScript 的继承机制**，在 §6.3.2 描述。
> **求值表达式 `o instanceof f` 的过程**：
> 1. JavaScript **求值 `f.prototype`**；
> 2. 然后**在 `o` 的原型链中寻找那个值**；
> 3. **如果找到了** → **`o` 是 `f`（或 `f` 的子类）的实例** → 返回 `true`；
> 4. **如果 `f.prototype` 不是 `o` 原型链中的值之一** → **`o` 不是 `f` 的实例** → 返回 `false`。

#### 4.10 Logical Expressions（p84）

**逻辑运算符 `&&`、`||`、`!`** 执行布尔代数，**常与关系运算符配合使用，把两个关系表达式组合成一个更复杂的表达式**。
（理解它们需要复习 §3.4 引入的 **truthy / falsy** 概念。）

##### 4.10.1 Logical AND (&&)（p84）

> [!note] `&&` 可以在**三个层次**上理解（本书的经典讲法）

| 层次 | 理解 |
|---|---|
| **层次 1（最简单）** | 用于**布尔操作数**时，`&&` 对两个值执行**布尔 AND**：**当且仅当第一个和第二个操作数都为 `true` 时返回 `true`**；其中一个或两个为 `false` 则返回 `false` |
| **层次 2** | 作为 **truthy/falsy 值的布尔 AND 运算符**：**两个操作数都 truthy 则返回 truthy 值**；**否则（其中一个或两个 falsy）返回 falsy 值** |
| **层次 3（最终）** | 见下 —— **返回值到底是什么** |

**层次 1 的用法**：

```javascript
x === 0 && y === 0   // true if, and only if, x and y are both 0
```

> [!note] 为什么可以不加括号
> **关系表达式总是求值为 `true` 或 `false`，所以这样用时 `&&` 运算符本身返回 `true` 或 `false`。**
> **关系运算符的优先级高于 `&&`（和 `\|\|`）**，所以这样的表达式可以安全地不加括号书写。

**层次 2**：**`&&` 不要求其操作数是布尔值**。记住**所有 JS 值非 truthy 即 falsy**（falsy 值是 `false`、`null`、`undefined`、`0`、`-0`、`NaN` 和 `""`；**所有其他值，包括所有对象，都是 truthy**）。
**因为任何期待布尔值的表达式或语句都能用 truthy/falsy 值工作，所以 `&&` 并不总是返回 `true` 或 `false` 并不会造成实际问题。**

**层次 3（核心：返回值 + 短路）**：

| 步骤 | 行为 |
|---|---|
| 1 | **先求值第一个操作数（左边的表达式）** |
| 2 | **如果左边的值是 falsy**，**整个表达式的值必然也是 falsy** → **`&&` 直接返回左边的值，甚至根本不求值右边的表达式** |
| 3 | **如果左边的值是 truthy**，**整个表达式的值取决于右边的值**：右边 truthy → 整体 truthy；右边 falsy → 整体 falsy。**所以左边 truthy 时，`&&` 求值并返回右边的值** |

```javascript
let o = {x: 1};
let p = null;
o && o.x     // => 1: o is truthy, so return value of o.x
p && p.x     // => null: p is falsy, so return it and don't evaluate p.x
```

> [!warning] 必背：`&&` 可能不求值右操作数（短路）
> 上例中 `p` 被设为 `null`，**表达式 `p.x` 如果被求值会导致 `TypeError`**。但代码**以惯用法使用 `&&`，使 `p.x` 只在 `p` 为 truthy（不是 `null` 或 `undefined`）时才被求值**。
>
> **`&&` 的这种 behavior 有时被称为短路（short circuiting）**，你可能看到故意利用它来条件执行代码：
> ```javascript
> if (a === b) stop();   // Invoke stop() only if a === b
> (a === b) && stop();   // This does the same thing
> ```
> ⚠️ **一般而言，在 `&&` 右侧写带副作用的表达式（赋值、递增、递减或函数调用）时必须小心 —— 这些副作用是否发生取决于左侧的值。**

##### 4.10.2 Logical OR (||)（p85）

| 层次 | 行为 |
|---|---|
| 布尔层次 | **如果一个或两个操作数 truthy，返回 truthy 值；如果两个都 falsy，返回 falsy 值** |
| 短路层次 | **先求值第一个操作数（左边）**。**如果第一个操作数的值 truthy，它短路并返回那个 truthy 值，根本不求值右边的表达式**；**如果第一个操作数的值 falsy，则 `\|\|` 求值第二个操作数并返回那个表达式的值** |

```javascript
// If maxWidth is truthy, use that. Otherwise, look for a value in
// the preferences object. If that is not truthy, use a hardcoded constant.
let max = maxWidth || preferences.maxWidth || 500;
```

> [!warning] 惯用法的缺陷
> **注意：如果 `0` 是 `maxWidth` 的合法值，那么这段代码就不能正确工作，因为 `0` 是 falsy 值。**
> **替代方案见 `??` 运算符（§4.13.2）。**

**ES6 之前的参数默认值惯用法**：

```javascript
// Copy the properties of o to p, and return p
function copy(o, p) {
    p = p || {};  // If no object passed for p, use a newly created object.
    // function body goes here
}
```

> [!note] ES6 之后不再需要这个技巧
> **默认值可以直接写在函数定义本身中**：`function copy(o, p={}) { ... }`。

##### 4.10.3 Logical NOT (!)（p86）

| 要点 | 说明 |
|---|---|
| 形式 | **一元运算符**，放在单个操作数之前 |
| 目的 | **反转其操作数的布尔值**。`x` truthy → `!x` 为 `false`；`x` falsy → `!x` 为 `true` |
| ⚠️ **与 `&&`/`\|\|` 的关键区别** | **`!` 运算符在反转之前会把操作数转换成布尔值**（用第 3 章描述的规则） |
| 推论 | **`!` 总是返回 `true` 或 `false`**；**可以用 `!!x` 把任何值 `x` 转换成其等价的布尔值**（§3.9.2） |
| 优先级 | **作为一元运算符，`!` 有高优先级，结合紧密**。要反转 `p && q` 这类表达式的值，**必须用括号：`!(p && q)`** |

**德摩根定律（DeMorgan's Laws）**：

```javascript
// DeMorgan's Laws
!(p && q) === (!p || !q)  // => true: for all values of p and q
!(p || q) === (!p && !q)  // => true: for all values of p and q
```

#### 4.11 Assignment Expressions（p86）

```javascript
i = 0;     // Set the variable i to 0.
o.x = 1;   // Set the property x of object o to 1.
```

| 要点 | 说明 |
|---|---|
| **左操作数** | 必须是 **lvalue**：**变量、对象属性（或数组元素）** |
| **右操作数** | **任意类型的任意值** |
| **表达式的值** | **右操作数的值** |
| **副作用** | **`=` 把右边的值赋给左边的变量或属性**，使得**将来对该变量或属性的引用求值为该值** |

```javascript
(a = b) === 0
```

> [!warning] 易错点
> 如果你在更大的表达式中使用赋值表达式的值，**务必清楚 `=` 与 `===` 的区别！**
> **`=` 优先级非常低**，**当赋值的值要在更大的表达式中使用时，通常必须加括号**。

```javascript
i = j = k = 0;       // Initialize 3 variables to 0
```

> [!note] 右结合性
> **赋值运算符具有右到左结合性**，这意味着**当一个表达式中出现多个赋值运算符时，它们从右向左求值** → 可以**把单个值赋给多个变量**。

##### 4.11.1 Assignment with Operation（p87）

```javascript
total += salesTax;      // 等价于
total = total + salesTax;
```

| 要点 | 说明 |
|---|---|
| **`+=` 的双态** | **对数字操作数执行加法并赋值；对字符串操作数执行拼接并赋值** |
| 其他 | `-=`、`*=`、`&=` 等。**表 4-2 列出了全部** |

**Table 4-2. Assignment operators**（完整照录）：

| Operator | Example | Equivalent |
|---|---|---|
| `+=` | `a += b` | `a = a + b` |
| `-=` | `a -= b` | `a = a - b` |
| `*=` | `a *= b` | `a = a * b` |
| `/=` | `a /= b` | `a = a / b` |
| `%=` | `a %= b` | `a = a % b` |
| `**=` | `a **= b` | `a = a ** b` |
| `<<=` | `a <<= b` | `a = a << b` |
| `>>=` | `a >>= b` | `a = a >> b` |
| `>>>=` | `a >>>= b` | `a = a >>> b` |
| `&=` | `a &= b` | `a = a & b` |
| `\|=` | `a \|= b` | `a = a \| b` |
| `^=` | `a ^= b` | `a = a ^ b` |

> [!warning] 关键区别：求值次数
> **大多数情况下 `a op= b` 等价于 `a = a op b`，但：**
> - 在**第一行（`a op= b`）中，表达式 `a` 只被求值一次**；
> - 在**第二行（`a = a op b`）中，`a` 被求值两次**。
>
> **两种情况只有在 `a` 包含副作用（如函数调用或递增运算符）时才会不同**：
> ```javascript
> data[i++] *= 2;
> data[i++] = data[i++] * 2;
> ```
> **这两条赋值语句并不相同**（后者 `i++` 执行两次）。

#### 4.12 Evaluation Expressions（p88）

```javascript
eval("3+2")    // => 5
```

> [!warning] 强烈警告（原文原话）
> **动态求值源代码字符串是一个强大的语言特性，但实践中几乎从不必要。**
> **如果你发现自己在使用 `eval()`，你应该仔细想想是否真的需要用它。**
> - **特别是：`eval()` 可能是一个安全漏洞，你绝不应该把任何源自用户输入的字符串传给 `eval()`。**
> - **对于像 JavaScript 这样复杂的语言，没有任何办法对用户输入的字符串做净化（sanitize）使其可以安全地用于 `eval()`。**
> - **由于这些安全问题，一些 Web 服务器使用 HTTP 的 `"Content-Security-Policy"` 头来为整个网站禁用 `eval()`。**

**Is eval() a Function or an Operator?（为什么把它放在"表达式"这章）**：

| 要点 | 说明 |
|---|---|
| 定位 | **`eval()` 是一个函数，但被包含在这一章（表达式）里，因为它真的本该是一个运算符** |
| 历史 | **最早的语言版本定义了一个 `eval()` 函数，此后语言设计者和解释器实现者一直在对它施加限制，使它越来越像运算符** |
| **优化问题** | **现代 JS 解释器会做大量代码分析和优化**。**一般而言，如果一个函数调用了 `eval()`，解释器就无法优化那个函数** |
| **根本问题** | **把 `eval()` 定义为函数的问题在于它可以被赋予别的名字**：`let f = eval; let g = f;`。**如果允许这样，解释器就无法确定哪些函数调用了 `eval()`，因此无法激进地优化** |
| 结论 | **如果 `eval()` 是一个运算符（和一个保留字），这个问题本可以避免** |

##### 4.12.1 eval()（p89）

| 情形 | 行为 |
|---|---|
| **传入非字符串的任何值** | **直接返回该值** |
| **传入字符串** | **尝试把该字符串当作 JavaScript 代码解析**，**失败则抛 `SyntaxError`** |
| **解析成功** | **求值该代码，并返回字符串中最后一个表达式或语句的值**；**如果最后一个表达式或语句没有值，返回 `undefined`** |
| **被求值的字符串抛异常** | **该异常从 `eval()` 调用处传播出来** |

> [!note] `eval()` 的关键特性：使用调用者的变量环境
> **它查找变量的值、定义新变量和函数的方式，与局部代码一样**：
> - 函数定义了局部变量 `x` 后调用 `eval("x")` → **得到局部变量的值**；
> - 调用 `eval("x=1")` → **改变局部变量的值**；
> - 调用 `eval("var y = 3;")` → **声明一个新的局部变量 `y`**；
> - ⚠️ **但如果被求值的字符串使用 `let` 或 `const`，所声明的变量或常量将是该求值的局部，不会在调用环境中定义**；
> - 函数也可以用 `eval("function f() { return x+1; }")` 声明局部函数；
> - **从顶层代码调用 `eval()`** → **它作用于全局变量和全局函数**。

> [!warning] 字符串必须自身语法成立
> **传给 `eval()` 的代码字符串必须在语法上自成一体：你不能用它把代码片段"粘贴"进一个函数。**
> **写 `eval("return;")` 是没有意义的** —— 因为 **`return` 只在函数内合法**，而**被求值的字符串使用与调用函数相同的变量环境这一事实，并不使它成为该函数的一部分**。
> **如果你的字符串作为独立脚本讲得通（即使是很短的如 `x=0`），传给 `eval()` 就是合法的；否则 `eval()` 会抛 `SyntaxError`。**

##### 4.12.2 Global eval()（p90）

> [!note] 优化的变通办法
> **`eval()` 能改变局部变量的能力对 JS 优化器来说非常棘手**。作为变通，**解释器干脆对任何调用 `eval()` 的函数做更少的优化**。
> **但如果一个脚本给 `eval()` 定义了别名，然后用别的名字调用那个函数，解释器该怎么办？**
> **JS 规范声明：当 `eval()` 以 "eval" 以外的任何名字被调用时，它应当把该字符串当作顶层全局代码来求值。**

| 概念 | 定义 |
|---|---|
| **直接 eval（direct eval）** | **用精确的、未限定的名字 "eval" 的表达式调用 `eval()` 函数**（"eval" 开始让人觉得像一个保留字）。**直接调用 `eval()` 使用调用上下文的变量环境** |
| **间接 eval（indirect eval）** | **任何其他调用** —— **使用全局对象作为其变量环境，不能读、写或定义局部变量或函数** |
| **二者共同限制** | **直接和间接调用都只能用 `var` 定义新变量**。**在被求值的字符串中使用 `let` 和 `const` 创建的变量和常量是该求值的局部，不改变调用环境或全局环境** |

```javascript
const geval = eval;               // Using another name does a global eval
let x = "global", y = "global";   // Two global variables
function f() {                    // This function does a local eval
    let x = "local";              // Define a local variable
    eval("x += 'changed';");      // Direct eval sets local variable
    return x;                     // Return changed local variable
}
function g() {                    // This function does a global eval
    let y = "local";              // A local variable
    geval("y += 'changed';");     // Indirect eval sets global variable
    return y;                     // Return unchanged local variable
}
console.log(f(), x); // Local variable changed: prints "localchanged global":
console.log(g(), y); // Global variable changed: prints "local globalchanged":
```

> [!note] 全局 eval 的价值（原文评价）
> **能够做全局 eval 不只是对优化器需求的迁就；它实际上是一个极其有用的特性 —— 让你能够把代码字符串当作独立的顶层脚本来执行。**
> **真正需要求值代码字符串的情况很罕见；但如果你确实需要，你更可能想要全局 eval 而不是局部 eval。**

##### 4.12.3 Strict eval()（p91）

| 限制 | 说明 |
|---|---|
| **私有变量环境** | **当 `eval()` 从严格模式代码中被调用，或被求值的代码字符串本身以 `"use strict"` 指令开头时** → **`eval()` 用一个私有变量环境做局部 eval** |
| **后果** | **在严格模式下，被求值的代码可以查询和设置局部变量，但不能在局部作用域中定义新的变量或函数** |
| **`eval` 成为保留字** | **严格模式通过有效地把 "eval" 变成保留字，使 `eval()` 更像运算符**：**不允许用新值覆盖 `eval()` 函数**；**不允许用 "eval" 这个名字声明变量、函数、函数参数或 catch 块参数** |

#### 4.13 Miscellaneous Operators（p91）

##### 4.13.1 The Conditional Operator (?:)（p91）

> [!note] 唯一的三元运算符，有时就直接被称为"三元运算符"。有时写作 `?:`，**尽管它在代码中并不完全长那样**。

| 位置 | 内容 |
|---|---|
| 第一个操作数 | 在 `?` **之前** |
| 第二个操作数 | 在 `?` 和 `:` **之间** |
| 第三个操作数 | 在 `:` **之后** |

```javascript
x > 0 ? x : -x     // The absolute value of x
```

**求值规则**：

1. **操作数可以是任何类型**；
2. **第一个操作数被求值并被解释为布尔值**；
3. **如果第一个操作数的值 truthy** → **求值第二个操作数并返回其值**；
4. **否则（第一个操作数 falsy）** → **求值第三个操作数并返回其值**；
5. ⚠️ **第二个和第三个操作数中只有一个会被求值，绝不会两个都求值**。

```javascript
greeting = "hello " + (username ? username : "there");
```

```javascript
greeting = "hello ";
if (username) {
    greeting += username;
} else {
    greeting += "there";
}
```

> [!note] 典型用途
> **检查一个变量是否已定义（且具有有意义的 truthy 值），是则用它，否则提供默认值。**

##### 4.13.2 First-Defined (??)（p92）

| 要点 | 说明 |
|---|---|
| 语义 | **`??` 求值为其第一个"已定义的"操作数**：**如果左操作数既不是 `null` 也不是 `undefined`，就返回那个值；否则返回右操作数的值** |
| 短路 | **像 `&&` 和 `\|\|` 一样，`??` 是短路的**：**只有当第一个操作数求值为 `null` 或 `undefined` 时，它才求值第二个操作数** |
| 等价形式 | **如果表达式 `a` 没有副作用，则 `a ?? b` 等价于 `(a !== null && a !== undefined) ? a : b`** |

**为什么需要 `??`（对比 `||`）**：

```javascript
// If maxWidth is truthy, use that. Otherwise, look for a value in
// the preferences object. If that is not truthy, use a hardcoded constant.
let max = maxWidth || preferences.maxWidth || 500;
```

> [!warning] 惯用 `||` 的缺陷（原文点明）
> **`\|\|` 这个惯用法的问题在于：`0`、空字符串和 `false` 都是 falsy 值，但在某些情况下它们可能是完全有效的值。**
> 上例中：**如果 `maxWidth` 是零，该值会被忽略**。
> **但如果我们把 `\|\|` 换成 `??`**，就得到一个**零是有效值**的表达式：
> ```javascript
> // If maxWidth is defined, use that. Otherwise, look for a value in
> // the preferences object. If that is not defined, use a hardcoded constant.
> let max = maxWidth ?? preferences.maxWidth ?? 500;
> ```

```javascript
let options = { timeout: 0, title: "", verbose: false, n: null };
options.timeout ?? 1000     // => 0: as defined in the object
options.title ?? "Untitled" // => "": as defined in the object
options.verbose ?? true     // => false: as defined in the object
options.quiet ?? false      // => false: property is not defined
options.n ?? 10             // => 10: property is null
```

> [!note] 核心区分（必背）
> **如果第一个操作数是 falsy 但"已定义"，`??` 就返回它**。**只有当第一个操作数是 "nullish"（即 `null` 或 `undefined`）时，该运算符才求值并返回第二个操作数。**
> 注意：**这里的 `timeout`、`title`、`verbose` 三个表达式如果改用 `\|\|`，值会不同**。

> [!warning] 优先级未定义 —— 必须加括号（ES2020 硬性要求）
> **`??` 运算符与 `&&` 和 `\|\|` 类似，但相对于它们既没有更高也没有更低的优先级。**
> **如果你在表达式中把它与这两个运算符中的任一个一起使用，必须使用显式括号来指定你想先执行哪个运算：**
> ```javascript
> (a ?? b) || c   // ?? first, then ||
> a ?? (b || c)   // || first, then ??
> a ?? b || c     // SyntaxError: parentheses are required
> ```

> [!note] 术语说明 + 版本状态
> - **`??` 由 ES2020 定义**；**截至 2020 年初，所有主流浏览器的当前版本或 beta 版本都新近支持它**。
> - **该运算符的正式名称是 "nullish coalescing"（空值合并）运算符，但作者避免使用这个术语，因为该运算符只是选择其操作数之一，并没有以任何方式"合并（coalesce）"它们。**

##### 4.13.3 The typeof Operator（p93）

**`typeof` 是一元运算符**，放在其单个操作数之前，**操作数可以是任何类型**。**它的值是一个指定操作数类型的字符串**。

**Table 4-3. Values returned by the typeof operator**（完整照录）：

| x | typeof x |
|---|---|
| `undefined` | `"undefined"` |
| `null` | `"object"` |
| `true` or `false` | `"boolean"` |
| any number or `NaN` | `"number"` |
| any BigInt | `"bigint"` |
| any string | `"string"` |
| any symbol | `"symbol"` |
| any function | `"function"` |
| any nonfunction object | `"object"` |

```javascript
// If the value is a string, wrap it in quotes, otherwise, convert
(typeof value === "string") ? "'" + value + "'" : value.toString()
```

> [!warning] 两个必背陷阱
> 1. **`typeof` 对 `null` 返回 `"object"`** —— **如果你想把 `null` 与对象区分开，必须显式测试这个特殊值**。
> 2. **虽然 JS 函数是一种对象，但 `typeof` 认为函数足够不同，给了它自己的返回值 `"function"`**。

> [!note] `typeof` 的能力边界
> **因为 `typeof` 对除函数之外的所有对象和数组值都求值为 `"object"`，它只在"把对象与其他原始类型区分开"时有用。**
> **要区分一个对象的类与另一个对象的类，必须使用其他技术**：
> - **`instanceof` 运算符**（§4.9.4）
> - **`class` attribute**（§14.4.3）
> - **`constructor` 属性**（§9.2.2 和 §14.3）

##### 4.13.4 The delete Operator（p94）

**`delete` 是一元运算符，试图删除作为其操作数指定的对象属性或数组元素。**
**像赋值、递增、递减运算符一样，`delete` 通常是为了其"删除属性"的副作用而使用，而不是为了它返回的值。**

```javascript
let o = { x: 1, y: 2}; // Start with an object
delete o.x;            // Delete one of its properties
"x" in o               // => false: the property does not exist anymore
let a = [1,2,3];       // Start with an array
delete a[2];           // Delete the last element of the array
2 in a                 // => false: array element 2 doesn't exist anymore
a.length               // => 3: note that array length doesn't change, though
```

> [!warning] 易错点：删除 ≠ 设为 undefined
> **被删除的属性或数组元素并不只是被设为 `undefined` 值。**
> - **当属性被删除时，该属性就不再存在**。**试图读取一个不存在的属性返回 `undefined`，但你可以用 `in` 运算符测试属性的实际存在性**（§4.9.3）。
> - **删除数组元素会在数组中留下一个"洞（hole）"，并且不改变数组的长度**。**结果数组是稀疏的（sparse，§7.3）**。

**`delete` 的规则**：

| 情形 | 行为 |
|---|---|
| **操作数不是 lvalue** | **不采取任何动作并返回 `true`** |
| **成功删除指定的 lvalue** | **返回 `true`** |
| **不可删除的属性** | **并非所有属性都能被删除：不可配置属性（non-configurable properties，§14.1）对删除免疫** |
| **严格模式：操作数是非限定标识符**（变量、函数、函数参数） | **抛 `SyntaxError`** —— **它只在操作数是属性访问表达式（§4.4）时才工作** |
| **严格模式：删除任何不可配置属性** | **抛 `TypeError`** |
| **非严格模式的上述两种情况** | **不发生异常，`delete` 只是返回 `false` 表示操作数无法被删除** |

```javascript
let o = {x: 1, y: 2};
delete o.x;   // Delete one of the object properties; returns true.
typeof o.x;   // Property does not exist; returns "undefined".
delete o.x;   // Delete a nonexistent property; returns true.
delete 1;     // This makes no sense, but it just returns true.
// Can't delete a variable; returns false, or SyntaxError in strict mode.
delete o;
// Undeletable property: returns false, or TypeError in strict mode.
delete Object.prototype;
```

> [!info] 交叉引用
> 我们会在 §6.4 再次见到 `delete` 运算符。

##### 4.13.5 The await Operator（p95）

> [!note] 简要说明（详见第 13 章）
> - **`await` 在 ES2017 引入**，目的是**让 JavaScript 中的异步编程更自然**。
> - **`await` 期望一个 **Promise** 对象**（代表一个异步计算）**作为其唯一操作数**，**它使你的程序表现得像是在等待异步计算完成**（**但这样做并不会真正阻塞，也不会阻止其他异步操作同时进行**）。
> - **`await` 运算符的值就是该 Promise 对象的兑现值（fulfillment value）**。
> - ⚠️ **重要的是：`await` 只在用 `async` 关键字声明为异步的函数内才合法。**

##### 4.13.6 The void Operator（p95）

| 要点 | 说明 |
|---|---|
| 形式 | **一元运算符**，出现在单个操作数之前，**操作数可以是任何类型** |
| 行为 | **求值其操作数，然后丢弃该值并返回 `undefined`** |
| 使用前提 | **由于操作数的值被丢弃，只有操作数有副作用时使用 `void` 才有意义** |
| 罕见程度 | **`void` 运算符非常晦涩，很难想出一个实际使用的例子** |

```javascript
let counter = 0;
const increment = () => void counter++;
increment()   // => undefined
counter       // => 1
```

> [!note] 唯一说得通的用例（原文）
> **你想定义一个什么都不返回的函数，同时又使用箭头函数的简写语法（§8.1.3）—— 其中函数体是单个被求值并返回的表达式。**
> **如果你求值该表达式只是为了其副作用、不想返回它的值，最简单的做法是在函数体外加花括号**；**但作为替代，你也可以用 `void` 运算符**。

##### 4.13.7 The comma Operator (,)（p95）

| 要点 | 说明 |
|---|---|
| 形式 | **二元运算符**，操作数可以是任何类型 |
| 行为 | **求值左操作数，求值右操作数，然后返回右操作数的值** |

```javascript
i=0, j=1, k=2;   // 求值为 2
```

```javascript
i = 0; j = 1; k = 2;   // 基本等价于上者
```

> [!warning] 使用前提
> **左边的表达式总是被求值，但其值被丢弃** —— 这意味着**只有当左边的表达式有副作用时使用逗号运算符才有意义**。

```javascript
// The first comma below is part of the syntax of the let statement
// The second comma is the comma operator: it lets us squeeze 2
// expressions (i++ and j--) into a statement (the for loop) that expects 1.
for(let i=0,j=10; i < j; i++,j--) {
    console.log(i+j);
}
```

> [!note] 唯一常见用途
> **逗号运算符唯一常被使用的场景是带有多个循环变量的 `for` 循环（§5.4.3）。**

#### 4.14 Summary（p96）

> [!question] 第 4 章关键要点（原文七条）
> 1. **表达式是 JavaScript 程序的短语（phrases）**。
> 2. **任何表达式都可以被求值为一个 JavaScript 值**。
> 3. **表达式除了产生值之外，也可以有副作用**（如变量赋值）。
> 4. **简单表达式**（如字面量、变量引用、属性访问）**可以与运算符组合产生更大的表达式**。
> 5. **JS 为算术、比较、布尔逻辑、赋值和位操作定义了运算符**，另外还有**一些杂项运算符，包括三元条件运算符**。
> 6. **JavaScript 的 `+` 运算符既用于数字相加，也用于字符串拼接**。
> 7. **逻辑运算符 `&&` 和 `\|\|` 有特殊的"短路"行为，有时只求值其中一个实参**。**常见的 JS 惯用法要求你理解这些运算符的特殊行为。**

---

### 第 5 章 Statements（p97）

> [!abstract] 本章主线：表达式 = 短语，语句 = 句子/命令
> - **正如英语句子用句号终止和分隔，JavaScript 语句用分号终止**（§2.6）。
> - **表达式被求值以产生一个值，语句被执行以使某件事发生。**
>
> **"使某件事发生"的两种方式**：
> 1. **求值一个有副作用的表达式** —— 有副作用的表达式（如赋值和函数调用）**可以独立成语句**，这样使用时称为**表达式语句（expression statements）**。类似的还有**声明新变量和定义新函数的声明语句**。
> 2. **改变默认的执行顺序** —— 默认 JS 解释器**按书写顺序一条接一条地执行语句**；JS 有若干语句/控制结构来做这件事：
>
> | 类别 | 作用 | 成员 |
> |---|---|---|
> | **Conditionals（条件语句）** | 使解释器**根据一个表达式的值执行或跳过**其他语句 | `if`、`switch` |
> | **Loops（循环语句）** | **重复执行**其他语句 | `while`、`for` |
> | **Jumps（跳转语句）** | 使解释器**跳到程序的另一部分** | `break`、`return`、`throw` |
>
> **表 5-1（章末）总结了语法。一个 JS 程序不过是一串用分号分隔的语句。**

#### 5.1 Expression Statements（p98）

**最简单的语句 = 有副作用的表达式**。主要类别：

| 类别 | 例子 |
|---|---|
| **赋值语句** | `greeting = "Hello " + name;`；`i *= 3;` |
| **递增/递减** | `counter++;` —— 与赋值语句相关，**有改变变量值的副作用，就像执行了一次赋值** |
| **`delete`** | `delete o.x;` —— **删除对象属性的重要副作用** → **几乎总是作为语句使用，而不是作为更大表达式的一部分** |
| **函数调用** | `console.log(debugMessage);`；`displaySpinner();` |

```javascript
greeting = "Hello " + name;
i *= 3;
counter++;
delete o.x;
console.log(debugMessage);
displaySpinner(); // A hypothetical function to display a spinner in a web app.
```

> [!warning] 什么时候不该单独调用一个函数
> **这些函数调用是表达式，但它们有副作用（影响宿主环境或程序状态），所以在这里被用作语句。**
> **如果一个函数没有任何副作用，调用它就没有意义**，除非它是更大表达式或赋值语句的一部分。
> ```javascript
> Math.cos(x);        // 计算余弦然后丢弃结果 —— 没有意义
> cx = Math.cos(x);   // 计算值并赋给变量以备将来使用 —— 有意义
> ```

> [!note] 注意
> 上述例子的**每一行代码都以分号终止**。

#### 5.2 Compound and Empty Statements（p99）

**复合语句（statement block）**：

```javascript
{
    x = Math.PI;
    cx = Math.cos(x);
    console.log("cos(π) = " + cx);
}
```

| 要点 | 说明 |
|---|---|
| 类比 | **正如逗号运算符（§4.13.7）把多个表达式组合成单个表达式，语句块把多个语句组合成单个复合语句** |
| 语法 | **花括号内的一系列语句** |
| 用法 | **这些行作为单个语句起作用，可以用在 JS 期望单个语句的任何地方** |
| ⚠️ **不以分号结尾** | **块内的原始语句以分号结尾，但块本身不以分号结尾** |
| 缩进 | **块内的行相对于包围它们的花括号缩进** —— **这是可选的，但使代码更易读易懂** |

**子语句与块的作用**：

> [!note] 形式化语法通常只允许单个子语句
> **正如表达式常包含子表达式，许多 JS 语句包含子语句**。**形式上，JS 语法通常只允许单个子语句**。
> 例如 **`while` 循环语法包含一个作为循环体的单个语句**。**使用语句块，你可以在这个单个被允许的子语句中放置任意数量的语句。**

**空语句（empty statement）**：

```javascript
;
```

| 要点 | 说明 |
|---|---|
| 作用 | **复合语句允许你在 JS 语法期望单个语句的地方使用多个语句；空语句正好相反：它允许你在期望一个语句的地方不包含任何语句** |
| 行为 | **JS 解释器执行空语句时不采取任何动作** |
| 用途 | **偶尔在你想要创建一个空体的循环时有用** |

```javascript
// Initialize an array a
for(let i = 0; i < a.length; a[i++] = 0) ;
```

> [!note] 上例的解释
> 在这个循环中，**所有工作都由表达式 `a[i++] = 0` 完成，不需要循环体**。**但 JS 语法要求一个语句作为循环体，所以使用一个空语句 —— 就是一个裸分号。**

> [!warning] 极其常见的 bug 来源
> **在 `for` 循环、`while` 循环或 `if` 语句的右括号之后意外多写一个分号，会造成难以察觉的恼人 bug：**
> ```javascript
> if ((a === 0) || (b === 0));  // Oops! This line does nothing...
>     o = null;                 // and this line is always executed.
> ```
> **当你有意使用空语句时，最好用注释把代码说清楚，表明你是故意这么做的**：
> ```javascript
> for(let i = 0; i < a.length; a[i++] = 0) /* empty */ ;
> ```

#### 5.3 Conditionals（p100）

**条件语句根据指定表达式的值执行或跳过其他语句**。它们是代码的**决策点（decision points）**，有时也被称为**"分支（branches）"**。

> [!tip] 心智模型
> 如果把 JS 解释器想象成**沿着一条路径穿过你的代码**，那么**条件语句就是代码分岔成两条或多条路径、解释器必须选择走哪条路的地方**。

##### 5.3.1 if（p100）

**形式一**：

```javascript
if (expression)
    statement
```

| 步骤 | 说明 |
|---|---|
| 1 | **求值 `expression`** |
| 2 | **如果结果值 truthy** → **执行 `statement`** |
| 3 | **如果 `expression` falsy** → **不执行 `statement`** |

```javascript
if (username == null)       // If username is null or undefined,
    username = "John Doe";  // define it
```

```javascript
// If username is null, undefined, false, 0, "", or NaN, give it a new value
if (!username) username = "John Doe";
```

> [!warning] 语法要点
> **表达式周围的圆括号是 `if` 语句语法的必需部分。**
> **JS 语法要求在 `if` 关键字和带括号的表达式之后只能有单个语句**，**但你可以用语句块把多个语句组合成一个**：

```javascript
if (!address) {
    address = "";
    message = "Please specify a mailing address.";
}
```

**形式二（带 `else`）**：

```javascript
if (expression)
    statement1
else
    statement2
```

```javascript
if (n === 1)
    console.log("You have 1 new message.");
else
    console.log(`You have ${n} new messages.`);
```

**悬空 else（dangling else）问题**：

```javascript
i = j = 1;
k = 2;
if (i === j)
    if (j === k)
        console.log("i equals k");
else
    console.log("i doesn't equal j");    // WRONG!!
```

> [!warning] 必背易错点：else 归属规则
> **这个例子中，内层 `if` 语句构成了外层 `if` 语句语法所允许的单个语句。**
> **不幸的是，除了缩进给出的提示外，并不清楚 `else` 属于哪个 `if`**。**而这个例子中缩进是错的** —— **JS 解释器实际把上面的例子解释为**：
> ```javascript
> if (i === j) {
>     if (j === k)
>         console.log("i equals k");
>     else
>         console.log("i doesn't equal j");    // OOPS!
> }
> ```
> **JavaScript（和大多数编程语言一样）的规则是：默认情况下，`else` 子句属于最近的那个 `if` 语句。**

```javascript
if (i === j) {
    if (j === k) {
        console.log("i equals k");
    }
} else {  // What a difference the location of a curly brace makes!
    console.log("i doesn't equal j");
}
```

> [!tip] 作者的建议
> **许多程序员养成了把 `if` 和 `else` 语句体（以及其他复合语句，如 `while` 循环）用花括号括起来的习惯，即使语句体只由单个语句组成。**
> **始终这么做可以防止上面那类问题，作者建议你采纳这种做法。**
> ⚠️ **但作者也坦白：在这本印刷书中，为了让示例代码保持纵向紧凑，他并不总是遵循自己的这个建议。**

##### 5.3.2 else if（p102）

> [!note] 重要澄清
> **`else if` 并不是真正的 JavaScript 语句**，而**只是一个常用的编程惯用法** —— **它是重复使用 `if/else` 语句产生的结果**。

```javascript
if (n === 1) {
    // Execute code block #1
} else if (n === 2) {
    // Execute code block #2
} else if (n === 3) {
    // Execute code block #3
} else {
    // If all else fails, execute block #4
}
```

**这段代码没什么特别的** —— **它就是一系列 `if` 语句，其中每个后续的 `if` 都是前一个语句的 `else` 子句的一部分**。

```javascript
if (n === 1) {
    // Execute code block #1
}
else {
    if (n === 2) {
        // Execute code block #2
    }
    else {
        if (n === 3) {
            // Execute code block #3
        }
        else {
            // If all else fails, execute block #4
        }
    }
}
```

> [!note] 为什么用 `else if`
> **使用 `else if` 惯用法比写出其语法等价的完全嵌套形式更可取、更易读。**

##### 5.3.3 switch（p103）

> [!note] 为什么需要 switch
> `if` 语句造成程序执行流的分支，可以用 `else if` 惯用法做多路分支。**但当所有分支都依赖同一个表达式的值时，这不是最好的解决方案** —— **在多个 `if` 语句中反复求值那个表达式是浪费的**。**`switch` 语句正好处理这种情况。**

```javascript
switch(expression) {
    statements
}
```

**执行机制**：

| 步骤 | 说明 |
|---|---|
| 1 | **`switch` 执行时，先计算 `expression` 的值** |
| 2 | **寻找一个 `case` 标签，其表达式求值为相同的值**（**同一性由 `===` 运算符判定**） |
| 3 | **找到** → **从该 `case` 标签处的语句开始执行代码块** |
| 4 | **没找到匹配的 case** → **寻找标有 `default:` 的语句** |
| 5 | **没有 `default:` 标签** → **`switch` 语句完全跳过该代码块** |

```javascript
switch(n) {
case 1:                        // Start here if n === 1
    // Execute code block #1.
    break;                     // Stop here
case 2:                        // Start here if n === 2
    // Execute code block #2.
    break;                     // Stop here
case 3:                        // Start here if n === 3
    // Execute code block #3.
    break;                     // Stop here
default:                       // If all else fails...
    // Execute code block #4.
    break;                     // Stop here
}
```

> [!warning] 必背：`case` 只指定起点，不指定终点
> **`switch` 语句中的 `case` 子句只指定所需代码的起始点，不指定任何结束点。**
> **在没有 `break` 语句的情况下，`switch` 语句从匹配其表达式值的 `case` 标签处开始执行代码块，并继续执行语句直到到达块的末尾。**
> - **极少数情况下，编写这种从一个 case 标签"贯穿（fall through）"到下一个的代码是有用的**；
> - **但 99% 的情况下，你应该小心地用 `break` 语句结束每一个 case。**
> - **（但在函数内部使用 `switch` 时，你可以用 `return` 语句代替 `break` 语句。二者都能终止 `switch` 语句并防止执行贯穿到下一个 case。）**

```javascript
function convert(x) {
    switch(typeof x) {
    case "number":            // Convert the number to a hexadecimal integer
        return x.toString(16);
    case "string":            // Return the string enclosed in quotes
        return '"' + x + '"';
    default:                  // Convert any other type in the usual way
        return String(x);
    }
}
```

> [!note] case 表达式的灵活性 + 脚注 1（重要）
> - 上面两个例子中，`case` 关键字后面跟的分别是**数字字面量和字符串字面量**，这是实践中 `switch` 最常用的方式。
> - **但注意：ECMAScript 标准允许每个 `case` 后面跟任意表达式。**
> - **脚注 1（原文）**：**case 表达式在运行时求值这一事实，使 JavaScript 的 `switch` 语句与 C、C++ 和 Java 的 `switch` 语句大不相同（且效率更低）**。在那些语言中，**case 表达式必须是同类型的编译时常量，`switch` 语句常常能编译成非常高效的跳转表（jump tables）**。

**匹配规则与注意事项**：

| 要点 | 说明 |
|---|---|
| **匹配算法** | **`switch` 语句先求值 `switch` 关键字后的表达式，然后按出现顺序求值各个 case 表达式，直到找到一个匹配的值** |
| **用 `===` 而非 `==`** | **匹配的 case 是用 `===` 恒等运算符确定的，不是 `==` 相等运算符，所以表达式必须无任何类型转换地匹配** |
| ⚠️ **副作用** | **因为并非每次执行 `switch` 语句时都会求值所有 case 表达式，你应该避免使用包含函数调用或赋值等副作用的 case 表达式**。**最安全的做法就是简单地把 case 表达式限制为常量表达式** |
| **`default:` 的位置** | 示例中 `default:` 出现在 switch 体的末尾（**这是一个合乎逻辑且常见的位置**），**但它实际上可以出现在语句体内的任何地方** |

#### 5.4 Loops（p105）

> [!abstract] 五种循环
> **JavaScript 有五种循环语句：`while`、`do/while`、`for`、`for/of`（及其 `for/await` 变体）和 `for/in`。**
> 循环的一个常见用途是**遍历数组元素** —— §7.6 详细讨论这类循环，并涵盖 **Array 类定义的专用循环方法**。

##### 5.4.1 while（p105）

```javascript
while (expression)
    statement
```

| 步骤 | 说明 |
|---|---|
| 1 | **解释器首先求值 `expression`** |
| 2 | **如果表达式的值 falsy** → **跳过作为循环体的语句，转到程序中的下一条语句** |
| 3 | **如果表达式 truthy** → **执行该语句并重复**，**跳回循环顶部再次求值 `expression`** |

```javascript
let count = 0;
while(count < 10) {
    console.log(count);
    count++;
}
```

> [!note] 关键点（原文强调）
> - **你可以用 `while(true)` 语法创建无限循环。**
> - **通常你不希望 JS 一遍又一遍地执行完全相同的操作。在几乎每个循环中，一个或多个变量会随着每次迭代而变化。**由于变量变化，**执行 `statement` 所执行的动作每次可能不同**。
> - **而且，如果这些变化的变量参与 `expression`，表达式的值每次可能不同 —— 这很重要；否则一个一开始就 truthy 的表达式永远不会改变，循环永远不会结束！**
> - **循环计数器变量名常用 `i`、`j`、`k`**，**但如果使用更具描述性的名字能让代码更易理解，就应该用那样的名字**。

##### 5.4.2 do/while（p106）

```javascript
do
    statement
while (expression);
```

| 对比项 | `while` | `do/while` |
|---|---|---|
| **测试位置** | **循环顶部** | **循环底部** |
| **后果** | — | **循环体总是至少执行一次** |
| 使用频率 | 常用 | **比 `while` 少见** —— **实践中，"确定你想让循环至少执行一次"这种情况相当少见** |

```javascript
function printArray(a) {
    let len = a.length, i = 0;
    if (len === 0) {
        console.log("Empty Array");
    } else {
        do {
            console.log(a[i]);
        } while(++i < len);
    }
}
```

> [!note] 语法差异（两条）
> 1. **`do` 循环既需要 `do` 关键字**（标记循环开始）**也需要 `while` 关键字**（标记结束并引入循环条件）。
> 2. **`do` 循环必须总是以分号终止**。**而 `while` 循环如果循环体用花括号括起来，就不需要分号。**

##### 5.4.3 for（p106）

```javascript
for(initialize ; test ; increment)
    statement
```

> [!note] 设计动机
> **`for` 语句简化了遵循一种常见模式的循环**。**大多数循环都有某种计数器变量**：**该变量在循环开始前被初始化，在每次迭代前被测试，最后在循环体末尾（就在该变量被再次测试之前）被递增或更新**。
> **在这种循环中，初始化、测试、更新是对循环变量的三个关键操作。`for` 语句把这三个操作各自编码为一个表达式，并使它们成为循环语法的显式部分。**
> **把它们都放在循环的第一行，使 `for` 循环在做什么一目了然，并能防止诸如忘记初始化或递增循环变量之类的错误。**

**等价的 while 形式**：

```javascript
initialize;
while(test) {
    statement
    increment;
}
```

> [!warning] 脚注 2 预告
> **等我们在 §5.5.3 考虑 `continue` 语句时，会看到这个 while 循环并不是 `for` 循环的完全等价物。**

| 表达式 | 说明 |
|---|---|
| **`initialize`** | **在循环开始之前求值一次**。**要有用，该表达式必须有副作用（通常是赋值）**。**JS 也允许 `initialize` 是变量声明语句，这样你可以在声明循环计数器的同时初始化它** |
| **`test`** | **在每次迭代之前求值，控制循环体是否执行**。**如果 `test` 求值为 truthy 值，则执行作为循环体的语句** |
| **`increment`** | **最后求值**。**同样，它必须是带副作用的表达式才有用**。**通常它是赋值表达式，或者使用 `++` 或 `--` 运算符** |

```javascript
for(let count = 0; count < 10; count++) {
    console.log(count);
}
```

**多变量 + 逗号运算符**：

```javascript
let i, j, sum = 0;
for(i = 0, j = 10 ; i < 10 ; i++, j--) {
    sum += i * j;
}
```

> [!note] 这是逗号运算符在 JS 中唯一常被使用的地方（呼应 §4.13.7）。

**循环变量不必是数字 —— 遍历链表**：

```javascript
function tail(o) {                          // Return the tail of linked list o
    for(; o.next; o = o.next) /* empty */ ; // Traverse while o.next is truthy
    return o;
}
```

> [!warning] 省略规则
> **注意这段代码没有 initialize 表达式。三个表达式中的任何一个都可以从 `for` 循环中省略，但那两个分号是必需的。**
> **如果省略 test 表达式，循环将永远重复** —— **`for(;;)` 是另一种写无限循环的方式，就像 `while(true)`。**

##### 5.4.4 for/of（p108）

> [!note] 重要区分
> **ES6 定义了新的循环语句 `for/of`。这种新循环使用 `for` 关键字，但与普通 `for` 循环是完全不同的一类循环**（**也完全不同于我们将在 §5.4.5 描述的较老的 `for/in` 循环**）。

**适用对象**：**`for/of` 循环与可迭代对象（iterable objects）一起工作**。
**一个对象"可迭代"到底是什么意思将在第 12 章解释**；**但对本章而言，知道数组、字符串、Set 和 Map 是可迭代的就够了** —— **它们表示一个可以用 `for/of` 循环遍历或迭代的元素序列或集合**。

```javascript
let data = [1, 2, 3, 4, 5, 6, 7, 8, 9], sum = 0;
for(let element of data) {
    sum += element;
}
sum       // => 45
```

**语法结构**：

| 部分 | 说明 |
|---|---|
| 括号内容 | **一个变量声明**（或者，**对于已声明的变量，就只是变量名**）+ **`of` 关键字** + **一个求值为可迭代对象的表达式** |
| 循环体 | 跟在括号之后，**通常在花括号内** |
| 迭代行为 | **循环体对 `data` 数组的每个元素运行一次**。**每次执行循环体之前，数组的下一个元素被赋给 `element` 变量**。**数组元素按从头到尾的顺序迭代** |

> [!warning] 易错点：数组迭代是"活的"（live）
> **数组是"活"地迭代的 —— 迭代期间所做的修改可能影响迭代的结果。**
> **如果我们在循环体内加上 `data.push(sum);` 这一行，就会创建一个无限循环，因为迭代永远无法到达数组的最后一个元素。**

**`for/of` 与对象**：

```javascript
let o = { x: 1, y: 2, z: 3 };
for(let element of o) { // Throws TypeError because o is not iterable
    console.log(element);
}
```

> [!warning] 普通对象默认不可迭代
> **对象（默认）不是可迭代的**。**对普通对象使用 `for/of` 会在运行时抛 `TypeError`。**

**三种遍历对象的 `for/of` 方案**：

```javascript
let o = { x: 1, y: 2, z: 3 };
let keys = "";
for(let k of Object.keys(o)) {
    keys += k;
}
keys  // => "xyz"
```

```javascript
let sum = 0;
for(let v of Object.values(o)) {
    sum += v;
}
sum // => 6
```

```javascript
let pairs = "";
for(let [k, v] of Object.entries(o)) {
    pairs += k + v;
}
pairs  // => "x1y2z3"
```

| 方案 | API | 得到什么 |
|---|---|---|
| 只要键 | **`Object.keys(o)`** → 数组 | 属性名数组 |
| 只要值 | **`Object.values(o)`** → 数组 | 属性值数组 |
| 键值都要 | **`Object.entries(o)`** + **解构赋值** | `[k, v]` 对 |

> [!note] 与数组迭代的关键差异
> - **`Object.keys()` 返回一个对象的属性名数组，而数组可以用 `for/of` 迭代**，所以这能工作。
> - ⚠️ **注意：这种对对象键的迭代不像上面的数组例子那样是"活的" —— 在循环体中对对象 `o` 所做的改变不会影响迭代。**

> [!note] `Object.entries()` 的结构
> **`Object.entries()` 返回一个数组的数组，其中每个内层数组表示对象的一个属性的键/值对**。上例用**解构赋值**把这些内层数组拆包成两个独立的变量。

**`for/of` 与字符串**：

```javascript
let frequency = {};
for(let letter of "mississippi") {
    if (frequency[letter]) {
        frequency[letter]++;
    } else {
        frequency[letter] = 1;
    }
}
frequency   // => {m: 1, i: 4, s: 4, p: 2}
```

> [!warning] 必背易错点：字符串按 **Unicode 码点**迭代，不是按 UTF-16 字符
> 原文例子：字符串 `"I ❤ 😊"` 的 `.length` 是 **5**（因为**两个 emoji 字符各自需要两个 UTF-16 字符来表示**）。
> **但如果你用 `for/of` 迭代那个字符串，循环体会运行三次**，分别对应三个码点 `"I"`、`"❤"` 和 `"😊"`。
> （呼应 §3.3：大多数字符串方法操作 16 位值，`for/of` 是例外。）

**`for/of` 与 Set 和 Map**：

| 类型 | 迭代内容 |
|---|---|
| **Set** | **循环体对集合的每个元素运行一次** |
| **Map** ⚠️ | **Map 对象的迭代器既不迭代 Map 的键，也不迭代 Map 的值，而是键/值对**。**每次迭代，迭代器返回一个数组，其第一个元素是键，第二个元素是对应的值** |

```javascript
let text = "Na na na na na na na na Batman!";
let wordSet = new Set(text.split(" "));
let unique = [];
for(let word of wordSet) {
    unique.push(word);
}
unique // => ["Na", "na", "Batman!"]
```

```javascript
let m = new Map([[1, "one"]]);
for(let [key, value] of m) {
    key    // => 1
    value  // => "one"
}
```

**异步迭代 with for/await**：

> [!note] ES2018 引入
> **ES2018 引入了一种新的迭代器，称为异步迭代器（asynchronous iterator）**，以及 **`for/of` 循环的一个变体，称为 `for/await` 循环**，它与异步迭代器一起工作。
> **你需要阅读第 12 章和第 13 章才能理解 `for/await` 循环**，但它在代码里长这样：

```javascript
// Read chunks from an asynchronously iterable stream and print them out
async function printStream(stream) {
    for await (let chunk of stream) {
        console.log(chunk);
    }
}
```

##### 5.4.5 for/in（p111）

> [!note] 与 `for/of` 的对比
> **`for/in` 循环看起来很像 `for/of` 循环，只是把 `of` 关键字换成了 `in`。**
> **`for/of` 要求 `of` 后面是可迭代对象；`for/in` 对 `in` 后面的任何对象都能工作。**
> **`for/of` 是 ES6 新增的，而 `for/in` 从 JavaScript 一开始就有了**（这就是为什么它的语法听起来更自然）。

```javascript
for (variable in object)
    statement
```

| 部分 | 说明 |
|---|---|
| `variable` | **通常命名一个变量**，但**也可以是变量声明，或任何适合作为赋值表达式左侧的东西** |
| `object` | **一个求值为对象的表达式** |
| `statement` | 作为循环体的语句或语句块 |

```javascript
for(let p in o) {      // Assign property names of o to variable p
    console.log(o[p]); // Print the value of each property
}
```

**执行步骤**：

1. **JS 解释器首先求值 object 表达式**；
2. **如果它求值为 `null` 或 `undefined`，解释器跳过循环，转到下一条语句**；
3. **解释器对对象的每个可枚举属性执行一次循环体**；**每次迭代之前，解释器求值 variable 表达式并把该属性的名字（一个字符串值）赋给它**。

**variable 可以是任意表达式**：

```javascript
let o = { x: 1, y: 2, z: 3 };
let a = [], i = 0;
for(a[i++] in o) /* empty */;
```

> [!warning] 这个例子说明
> **`for/in` 循环中的 variable 可以是任意表达式，只要它求值为适合放在赋值左侧的东西。**
> **这个表达式每次循环都会被求值，这意味着它每次可能求值出不同的东西**（上例把对象属性名复制到数组中）。

**数组与 `for/in`**：

```javascript
for(let i in a) console.log(i);   // 枚举数组索引 0, 1, 2
```

> [!warning] 作者自曝的常见 bug
> **JS 数组只是一种特殊的对象，数组索引是可以用 `for/in` 循环枚举的对象属性。**
> **作者发现自己的代码里一个常见的 bug 来源就是本想用 `for/of` 却误用了 `for/in`。**
> **处理数组时，你几乎总是想用 `for/of` 而不是 `for/in`。**

**`for/in` 不枚举什么（必背）**：

| 不枚举 | 说明 |
|---|---|
| **Symbol 作为名字的属性** | 完全不枚举 |
| **不可枚举（non-enumerable）的字符串属性** | **只循环可枚举属性**（§14.1） |

**具体后果**：

- **核心 JavaScript 定义的各种内置方法都不是可枚举的**。**所有对象都有 `toString()` 方法，但 `for/in` 循环不会枚举这个 `toString` 属性**。
- **除内置方法外，内置对象的许多其他属性也是不可枚举的**。
- ✅ **你的代码定义的所有属性和方法默认都是可枚举的**（可以用 §14.1 的技术把它们设为不可枚举）。

> [!warning] 继承的可枚举属性也会被枚举（这是 `for/in` 的最大陷阱）
> **可枚举的继承属性（§6.3.2）也会被 `for/in` 循环枚举。**
> **这意味着：如果你使用 `for/in` 循环，同时又使用了定义"被所有对象继承的属性"的代码，那么你的循环可能不会按你预期的方式工作。**
> **由于这个原因，许多程序员更喜欢用 `for/of` 配合 `Object.keys()`，而不是用 `for/in` 循环。**

**修改的影响**：

| 情形 | 结果 |
|---|---|
| **循环体删除了一个尚未被枚举的属性** | **该属性不会被枚举** |
| **循环体在对象上定义了新属性** | **那些属性可能被枚举，也可能不被枚举** |
| 枚举顺序的细节 | 见 §6.6.1 |

#### 5.5 Jumps（p112）

**跳转语句**使 JS 解释器**跳转到源代码中的新位置**。

| 语句 | 作用 |
|---|---|
| **`break`** | 使解释器**跳到循环或其他语句的末尾** |
| **`continue`** | 使解释器**跳过循环体的剩余部分，跳回循环顶部开始新的迭代** |
| **`return`** | 使解释器**从函数调用跳回调用它的代码**，并**为这次调用提供值** |
| **`throw`** ⚠️ | **原文此处表述**："The throw statement is a kind of interim return from a generator function." —— 结合上下文，这句**讲 `yield` 更贴切**（见 §5.5.5）。**这里疑为原文的排版/表述问题，按下一句理解：`throw` 抛出（raise/throw）异常，设计用于与 `try/catch/finally` 语句配合** |
| **`throw`（正式）** | **抛出一个异常**；**这是一种复杂的跳转语句：当异常被抛出时，解释器跳到最近的包围异常处理块，该处理块可能在同一个函数中，也可能在调用栈上层的调用函数中** |

> [!note] 标签（label）
> **JavaScript 允许语句被命名（labeled）**，**`break` 和 `continue` 可以标识目标循环或其他语句的标签**。

##### 5.5.1 Labeled Statements（p113）

```javascript
identifier: statement
```

| 要点 | 说明 |
|---|---|
| 作用 | **通过给语句加标签，你给它一个名字，可以在程序的其他地方引用它** |
| 可以给任何语句加标签 | **但只有给有语句体的语句（如循环和条件语句）加标签才有用** |
| 用途 | **给循环一个名字后，就可以在循环体内使用 `break` 和 `continue` 语句来退出循环，或直接跳到循环顶部开始下一次迭代** |
| ⚠️ 唯一使用者 | **`break` 和 `continue` 是唯一使用语句标签的 JS 语句** |

```javascript
mainloop: while(token !== null) {
    // Code omitted...
    continue mainloop;  // Jump to the next iteration of the named loop
    // More code omitted...
}
```

**标签的命名空间规则**：

| 规则 | 说明 |
|---|---|
| 标识符要求 | **任何合法的、非保留字的 JS 标识符** |
| 命名空间独立 | **标签的命名空间不同于变量和函数的命名空间** → **可以用同一个标识符既作语句标签又作变量或函数名** |
| 作用域 | **语句标签只在它所应用的语句内（当然也包括其子语句）定义** |
| 嵌套限制 | **一个语句不能与包含它的语句有相同的标签**；**但只要两个语句互不包含，它们可以有相同的标签** |
| 多重标签 | **带标签的语句自身也可以被加标签** → **实际上，任何语句都可以有多个标签** |

##### 5.5.2 break（p114）

**单独使用**：

```javascript
break;
```

- **使最内层的包围循环或 `switch` 语句立即退出**。
- **因为它导致循环或 switch 退出，这种形式的 `break` 只有出现在这些语句之一内部才合法**。

```javascript
for(let i = 0; i < a.length; i++) {
    if (a[i] === target) break;
}
```

> [!tip] 使用场景（原文）
> **在循环中，`break` 通常用于在"无论出于何种原因都不再需要完成循环"时提前退出。**
> **当循环有复杂的终止条件时，用 `break` 语句实现其中一些条件，往往比试图把全部条件都表达在单个循环表达式中更容易。**

**带标签使用**：

```javascript
break labelname;
```

| 要点 | 说明 |
|---|---|
| 行为 | **跳到具有指定标签的包围语句的末尾，或终止该语句** |
| 合法性 | **如果没有带指定标签的包围语句，使用这种形式的 `break` 是语法错误** |
| ⚠️ 强大之处 | **带这种形式的 `break`，被命名的语句不必是循环或 switch：`break` 可以"跳出"任何包围语句** |
| 极端用法 | **这个语句甚至可以是一个用花括号分组的语句块，而分组的唯一目的就是用标签给这个块命名** |

> [!warning] ASI 陷阱（呼应 §2.6 的例外 1）
> **`break` 关键字和 `labelname` 之间不允许换行。**
> **这是 JS 自动插入省略分号的结果：如果你在 `break` 关键字和后面的标签之间放了行终止符，JS 会假定你想用简单的、无标签形式的语句，并把行终止符当作分号。**

```javascript
let matrix = getData();  // Get a 2D array of numbers from somewhere
// Now sum all the numbers in the matrix.
let sum = 0, success = false;
// Start with a labeled statement that we can break out of if errors occur
computeSum: if (matrix) {
    for(let x = 0; x < matrix.length; x++) {
        let row = matrix[x];
        if (!row) break computeSum;
        for(let y = 0; y < row.length; y++) {
            let cell = row[y];
            if (isNaN(cell)) break computeSum;
            sum += cell;
        }
    }
    success = true;
}
// The break statements jump here. If we arrive here with success == false
// then there was something wrong with the matrix we were given.
// Otherwise, sum contains the sum of all cells of the matrix.
```

> [!warning] 边界限制
> **注意：带标签或不带标签的 `break` 语句都不能跨越函数边界转移控制。**
> **例如，你不能给函数定义语句加标签，然后在函数内部使用那个标签。**

##### 5.5.3 continue（p115）

| 要点 | 说明 |
|---|---|
| 与 `break` 的区别 | **`continue` 不是退出循环，而是在下一次迭代处重新开始循环** |
| 两种形式 | `continue;` 和 `continue labelname;` |
| ⚠️ 合法性 | **`continue` 语句（带标签和无标签两种形式）只能在循环体内使用**。**在任何其他地方使用它都会导致语法错误** |
| 执行效果 | **当 `continue` 语句被执行时，包围循环的当前迭代被终止，下一次迭代开始** |

**不同循环中的具体含义（必背）**：

| 循环类型 | `continue` 的行为 |
|---|---|
| **`while`** | **循环开头的指定表达式被再次测试**，**如果为 true，循环体从顶部开始执行** |
| **`do/while`** | **执行跳到循环底部**，在那里**再次测试循环条件**，然后**从顶部重新开始循环** |
| **`for`** | **increment 表达式被求值**，然后**再次测试 test 表达式**以决定是否应该再做一次迭代 |
| **`for/of` 或 `for/in`** | **循环从下一个被迭代的值或下一个属性名开始，赋给指定的变量** |

> [!warning] 核心考点：为什么 `while` 无法完美模拟 `for`
> **注意 `continue` 语句在 `while` 和 `for` 循环中的行为差异：`while` 循环直接回到它的条件，而 `for` 循环先求值它的 increment 表达式，再回到条件。**
> **前面我们把 `for` 循环的行为按"等价的" `while` 循环来考虑过。但由于 `continue` 语句在这两种循环中的行为不同，实际上不可能仅用 `while` 循环完美地模拟 `for` 循环。**

```javascript
for(let i = 0; i < data.length; i++) {
    if (!data[i]) continue;  // Can't proceed with undefined data
    total += data[i];
}
```

> [!note] 带标签形式
> **与 `break` 语句一样，`continue` 语句在嵌套循环中也可用其带标签形式，当要重启的循环不是最近的包围循环时使用。**
> **同样，与 `break` 语句一样，`continue` 语句与其 `labelname` 之间不允许换行。**

##### 5.5.4 return（p116）

```javascript
return expression;
```

| 要点 | 说明 |
|---|---|
| 前提回顾 | **函数调用是表达式，而所有表达式都有值**。**函数内的 `return` 语句指定对该函数的调用的值** |
| 位置限制 | **`return` 语句只能出现在函数体内**。**出现在其他任何地方都是语法错误** |
| 执行效果 | **`return` 语句执行时，包含它的函数把 `expression` 的值返回给它的调用者** |

```javascript
function square(x) { return x*x; } // A function that has a return statement
square(2)                          // => 4
```

| 情形 | 结果 |
|---|---|
| **没有 `return` 语句** | **函数调用只是依次执行函数体中的每条语句，直到到达函数末尾，然后返回调用者**。**此时调用表达式求值为 `undefined`** |
| **`return` 不是最后一条语句** | **`return` 语句常常作为函数中最后一条语句出现，但它不必是最后一条**。**当 `return` 语句被执行时，函数就返回调用者，即使函数体中还有其他语句剩余** |
| **`return` 不带表达式** | **使函数返回 `undefined` 给调用者** |

```javascript
function displayObject(o) {
    // Return immediately if the argument is null or undefined.
    if (!o) return;
    // Rest of function goes here...
}
```

> [!warning] ASI 陷阱（呼应 §2.6 的例外 1）
> **由于 JavaScript 的自动分号插入（§2.6），你不能在 `return` 关键字和它后面的表达式之间包含换行。**

##### 5.5.5 yield（p117）

> [!note] 与 `return` 的关系
> **`yield` 语句很像 `return` 语句，但只在 ES6 的生成器函数（generator functions，§12.3）中使用**，用来**产生被生成的值序列中的下一个值，而不真正返回**。

```javascript
// A generator function that yields a range of integers
function* range(from, to) {
    for(let i = from; i <= to; i++) {
        yield i;
    }
}
```

> [!info] 交叉引用 + 技术细节
> **为了理解 `yield`，你必须理解**迭代器**和**生成器**，它们到第 12 章才会讲到**。**这里包含 `yield` 是为了完整性。**
> ⚠️ **（不过从技术上讲，如 §12.4.2 所解释的，`yield` 是一个运算符（operator）而不是语句。）**

##### 5.5.6 throw（p117）

**术语**：

| 术语 | 含义 |
|---|---|
| **异常（exception）** | **一种信号，表明发生了某种异常状况或错误** |
| **抛出（throw）异常** | **发出这种错误或异常状况的信号** |
| **捕获（catch）异常** | **处理它 —— 采取一切必要或适当的措施从异常中恢复** |

| 抛出时机 | 说明 |
|---|---|
| **运行时错误发生时** | JS 自动抛出 |
| **程序显式使用 `throw` 语句时** | 手动抛出 |
| 捕获方式 | **`try/catch/finally` 语句**（下一节） |

```javascript
throw expression;
```

| 要点 | 说明 |
|---|---|
| `expression` 的类型 | **可以求值为任何类型的值** —— 可以抛**一个表示错误码的数字**，或**一个包含人类可读错误消息的字符串** |
| **`Error` 类及其子类** | **JS 解释器自身抛出错误时使用它们，你也可以使用它们** |
| **`Error` 对象的属性** | **`name`** 属性指定**错误类型**；**`message`** 属性**保存传给构造函数的字符串** |

```javascript
function factorial(x) {
    // If the input argument is invalid, throw an exception!
    if (x < 0) throw new Error("x must not be negative");
    // Otherwise, compute a value and return normally
    let f;
    for(f = 1; x > 1; f *= x, x--) /* empty */ ;
    return f;
}
factorial(4)   // => 24
```

**异常传播机制**：

1. **当异常被抛出时，JS 解释器立即停止正常的程序执行并跳到最近的异常处理器**。
2. **异常处理器用 `try/catch/finally` 语句的 `catch` 子句编写**（下一节）。
3. **如果抛出异常的代码块没有关联的 `catch` 子句，解释器检查下一个更高层的包围代码块，看它是否有关联的异常处理器**。如此继续直到找到处理器。
4. **如果异常在一个不包含 `try/catch/finally` 语句来处理它的函数中被抛出，该异常向上传播到调用该函数的代码**。
5. **通过这种方式，异常通过 JavaScript 方法的词法结构向上传播，并沿调用栈向上**。
6. **如果始终找不到异常处理器，该异常被当作错误报告给用户。**

##### 5.5.7 try/catch/finally（p118）

| 子句 | 作用 |
|---|---|
| **`try`** | **简单地定义其异常要被处理的代码块** |
| **`catch`** | **跟随在 try 块之后**，**是当 try 块内任何地方发生异常时被调用的语句块** |
| **`finally`** | **跟随在 catch 子句之后**，**包含保证会被执行的清理代码，无论 try 块中发生什么** |

> [!warning] 语法硬性要求
> - **`catch` 和 `finally` 块都是可选的**，**但 `try` 块必须至少伴随这两个块之一**。
> - **`try`、`catch` 和 `finally` 块都以花括号开始和结束**。**这些花括号是语法的必需部分，即使子句只包含单个语句也不能省略。**

```javascript
try {
    // Normally, this code runs from the top of the block to the bottom
    // without problems. But it can sometimes throw an exception,
    // either directly, with a throw statement, or indirectly, by calling
    // a method that throws an exception.
}
catch(e) {
    // The statements in this block are executed if, and only if, the try
    // block throws an exception. These statements can use the local variable
    // e to refer to the Error object or other value that was thrown.
    // This block may handle the exception somehow, may ignore the
    // exception by doing nothing, or may rethrow the exception with throw.
}
finally {
    // This block contains statements that are always executed, regardless of
    // what happens in the try block. They are executed whether the try
    // block terminates:
    //   1) normally, after reaching the bottom of the block
    //   2) because of a break, continue, or return statement
    //   3) with an exception that is handled by a catch clause above
    //   4) with an uncaught exception that is still propagating
}
```

> [!note] `catch` 的标识符
> **`catch` 关键字后面通常跟一个带括号的标识符**。**这个标识符就像一个函数参数**。**当异常被捕获时，与该异常关联的值（例如一个 Error 对象）被赋给这个参数**。
> **与 catch 子句关联的标识符具有块级作用域 —— 它只在 catch 块内定义。**

```javascript
try {
    // Ask the user to enter a number
    let n = Number(prompt("Please enter a positive integer", ""));
    // Compute the factorial of the number, assuming the input is valid
    let f = factorial(n);
    // Display the result
    alert(n + "! = " + f);
}
catch(ex) {     // If the user's input was not valid, we end up here
    alert(ex);  // Tell the user what the error is
}
```

**`finally` 的行为（详细规则，必背）**：

| 情形 | 执行顺序 |
|---|---|
| **正常情况** | **解释器到达 try 块末尾，然后进入 finally 块执行任何必要的清理** |
| **因 `return`、`continue` 或 `break` 语句离开 try 块** | **finally 块在解释器跳转到其新目的地之前执行** |
| **try 块中发生异常且有关联的 catch 块处理它** | **解释器先执行 catch 块，然后执行 finally 块** |
| **没有本地 catch 块处理该异常** | **解释器先执行 finally 块，然后跳到最近的包含 catch 子句** |

> [!warning] `finally` 中的跳转会覆盖挂起的跳转（反直觉）
> **如果 finally 块本身用 `return`、`continue`、`break` 或 `throw` 语句造成跳转，或通过调用一个抛异常的方法造成跳转，解释器会放弃任何挂起的跳转并执行新的跳转。**
> - **如果 finally 子句抛出异常，该异常会取代任何正在被抛出的异常**；
> - **如果 finally 子句发出 `return` 语句，该方法正常返回，即使已经抛出了异常且尚未被处理。**

**`try` + `finally`（无 `catch`）的经典用途**：

```javascript
// Simulate for(initialize ; test ;increment ) body;
initialize ;
while( test ) {
    try { body ; }
    finally { increment ; }
}
```

> [!note] 原文的完整推理（值得理解）
> **回想一下，我们无法完全用 `while` 循环模拟 `for` 循环，因为 `continue` 语句在这两种循环中的行为不同。**
> **如果我们加上 `try/finally` 语句，就能写出一个像 `for` 循环一样工作、且能正确处理 `continue` 语句的 `while` 循环。**
> ⚠️ **但注意：包含 `break` 语句的循环体在 while 循环中的行为与在 for 循环中略有不同（退出前会多一次 increment），所以即使有了 finally 子句，仍然不可能完全用 `while` 模拟 `for` 循环。**

**Bare Catch Clauses（ES2019）**：

```javascript
// Like JSON.parse(), but return undefined instead of throwing an error
function parseJSON(s) {
    try {
        return JSON.parse(s);
    } catch {
        // Something went wrong but we don't care what it was
        return undefined;
    }
}
```

> [!note] ES2019 新语法
> **偶尔你会发现自己使用 catch 子句仅仅是为了检测并阻止异常传播，尽管你并不关心异常的类型或值。**
> **在 ES2019 及以后，这种情况下你可以省略括号和标识符，裸用 `catch` 关键字。**

#### 5.6 Miscellaneous Statements（p121）

本节描述剩下三条 JS 语句：**`with`、`debugger` 和 `"use strict"`**。

##### 5.6.1 with（p121）

```javascript
with (object)
    statement
```

**作用**：**`with` 语句运行一段代码，就好像指定对象的属性是那段代码作用域内的变量**。**该语句创建一个临时作用域，以 object 的属性作为变量，然后在该作用域内执行 statement。**

> [!warning] 已弃用（原文强烈警告）
> **`with` 语句在严格模式中被禁止（§5.6.3），在非严格模式中也应被视为已弃用：尽可能避免使用它。**
> **使用 `with` 的 JS 代码难以优化，而且很可能比不用 `with` 写出的等价代码运行得慢得多。**

**常见用途与替代方案**：

```javascript
document.forms[0].address.value   // 客户端 JS 中访问 HTML 表单元素
```

```javascript
with(document.forms[0]) {
    // Access form elements directly here. For example:
    name.value = "";
    address.value = "";
    email.value = "";
}
```

```javascript
let f = document.forms[0];
f.name.value = "";
f.address.value = "";
f.email.value = "";
```

> [!note] 作者点评
> 用 `with` 可以减少打字量（**不再需要给每个表单属性名加 `document.forms[0]` 前缀**），但**当然，避开 `with` 语句同样简单**（上面第三段代码）。

> [!warning] 声明的细节
> **注意：如果你在 `with` 语句体内用 `const`、`let` 或 `var` 声明变量或常量，它会创建一个普通变量，而不会在指定对象内定义新属性。**

##### 5.6.2 debugger（p122）

| 要点 | 说明 |
|---|---|
| 默认行为 | **`debugger` 语句通常什么都不做** |
| 有条件行为 | **但如果有调试器程序可用且正在运行，则实现可以（但不是必须）执行某种调试动作** |
| 实际效果 | **实践中，这个语句就像一个断点（breakpoint）：JS 代码的执行停止，你可以用调试器打印变量的值、检查调用栈等** |

```javascript
function f(o) {
  if (o === undefined) debugger;  // Temporary line for debugging purposes
  ...                             // The rest of the function goes here.
}
```

> [!warning] 前提
> **注意，仅仅有调试器可用是不够的：`debugger` 语句不会为你启动调试器。**
> **但如果你在使用 Web 浏览器并且开发者工具控制台是打开的，这个语句就会造成一个断点。**

##### 5.6.3 "use strict"（p122）

> [!note] 它是指令（directive），不是语句
> **`"use strict"` 是 ES5 引入的一条指令（directive）。指令不是语句（但足够接近，所以 `"use strict"` 在这里文档化）。**
> **它与常规语句有两个重要区别**：
> 1. **它不包含任何语言关键字：该指令只是一个由特殊字符串字面量（单引号或双引号）组成的表达式语句**。
> 2. **它只能出现在脚本的开头，或函数体的开头，且在任何真正的语句出现之前**。

**哪些代码是严格代码（strict code）**：

| 情形 | 是否严格 |
|---|---|
| **脚本的顶层（非函数）代码**，且该脚本有 `"use strict"` 指令 | ✅ 严格 |
| **函数体**，如果**它定义在严格代码内**，或**它有 `"use strict"` 指令** | ✅ 严格 |
| **传给 `eval()` 的代码**，如果 **`eval()` 是从严格代码调用的**，或**该代码字符串包含 `"use strict"` 指令** | ✅ 严格 |
| ⭐ **类体（class body，第 9 章）内的任何代码**，或 **ES6 模块（§10.3）内的任何代码** | ✅ **自动严格** |

> [!tip] 重要推论
> **这意味着：如果你所有的 JavaScript 代码都写成模块，那么它们都自动是严格的，你将永远不需要使用显式的 `"use strict"` 指令。**

**严格模式是什么**：**严格模式是语言的一个受限子集，它修复了重要的语言缺陷，并提供更强的错误检查和更高的安全性**。**因为严格模式不是默认模式，仍然使用该语言有缺陷的遗留特性的旧 JS 代码将继续正确运行。**

**严格模式与非严格模式的差异（原文完整列表，前三条特别重要）**：

| # | 差异 | 非严格模式的行为 |
|---|---|---|
| **1** ⭐ | **`with` 语句在严格模式中不允许** | — |
| **2** ⭐ | **严格模式下所有变量都必须声明**：如果你给一个**不是已声明变量、函数、函数参数、catch 子句参数或全局对象属性的标识符赋值**，会抛 **`ReferenceError`** | **隐式声明一个全局变量**（给全局对象添加新属性） |
| **3** ⭐ | **严格模式下，作为函数（而非方法）调用的函数，其 `this` 值为 `undefined`**；**并且用 `call()` 或 `apply()`（§8.7.4）调用时，`this` 值就是传给 `call()`/`apply()` 的第一个实参的确切值** | **作为函数调用的函数总是被传入全局对象作为其 `this` 值**；**`null` 和 `undefined` 会被替换成全局对象，非对象值会被转换成对象** |
| 4 | **给不可写属性赋值、在不可扩展对象上创建新属性 → 抛 `TypeError`** | **这些尝试静默失败** |
| 5 | **传给 `eval()` 的代码不能在调用者的作用域中声明变量或定义函数** —— **变量和函数定义存活在为 `eval()` 创建的新作用域中，`eval()` 返回时该作用域被丢弃** | 可以 |
| 6 | **`Arguments` 对象（§8.3.3）持有传给函数的值的静态副本** | **Arguments 对象有"神奇的"行为：数组元素和命名函数参数都引用同一个值** |
| 7 | **`delete` 运算符后跟非限定标识符（变量、函数、函数参数）→ 抛 `SyntaxError`** | **这样的 delete 表达式什么都不做，求值为 `false`** |
| 8 | **试图删除不可配置属性 → 抛 `TypeError`** | **尝试失败，delete 表达式求值为 `false`** |
| 9 | **对象字面量用同一个名字定义两个或更多属性 → 语法错误** | **不发生错误** |
| 10 | **函数声明有两个或更多同名参数 → 语法错误** | **不发生错误** |
| 11 | **八进制整数字面量（以 0 开头且后面不是 x）不允许** | **某些实现允许八进制字面量** |
| 12 | **标识符 `eval` 和 `arguments` 被当作关键字对待，不允许改变它们的值** —— **不能给它们赋值、不能声明为变量、不能用作函数名、不能用作函数参数名、不能用作 catch 块的标识符** | — |
| 13 | **检查调用栈的能力受限**：**`arguments.caller` 和 `arguments.callee` 在严格模式函数中都抛 `TypeError`**；**严格模式函数还有 `caller` 和 `arguments` 属性，读取时抛 `TypeError`** | **（某些实现在非严格函数上定义这些非标准属性）** |

#### 5.7 Declarations（p124）

> [!note] 术语澄清
> **关键字 `const`、`let`、`var`、`function`、`class`、`import` 和 `export` 严格来说不是语句，但它们看起来很像语句，本书非正式地把它们称为语句**，所以值得在本章提一下。
> **这些关键字更准确地被描述为声明（declarations）而不是语句。**
> **本章开头说语句"使某件事发生"；而声明的作用是定义新的值并给它们名字，以便我们能引用那些值。**
> **它们本身不会使太多事情发生，但通过为值提供名字，它们在一种重要意义上定义了程序中其他语句的含义。**
>
> **心智模型**：**程序运行时，被求值的是程序的表达式，被执行的是程序的语句。程序中的声明并不以同样的方式"运行"：相反，它们定义程序自身的结构。**
> **粗略地讲，你可以把声明看作程序中"在代码开始运行之前被处理"的部分。**

| 关键字 | 用途 |
|---|---|
| `const`、`let`、`var` | 定义常量和变量 |
| `function`、`class` | 定义函数和类 |
| `import`、`export` | 在**模块**之间导入和导出值 |

##### 5.7.1 const, let, and var（p125）

```javascript
const TAU = 2*Math.PI;
let radius = 3;
var circumference = TAU * radius;
```

| 要点 | 说明 |
|---|---|
| 详述 | §3.10 |
| ES6+ | **`const` 声明常量，`let` 声明变量** |
| ES6 之前 | **`var` 是声明变量的唯一方式，且无法声明常量** |
| ⚠️ `var` 的问题 | **用 `var` 声明的变量作用域是包含它的函数，而不是包含它的块**。**这可能是 bug 的来源** |
| 作者立场 | **在现代 JavaScript 中，真的没有任何理由用 `var` 而不是 `let`** |

##### 5.7.2 function（p125）

```javascript
function area(radius) {
    return Math.PI * radius * radius;
}
```

| 要点 | 说明 |
|---|---|
| 详述 | 第 8 章（另见 §4.3，其中 `function` 被用作**函数表达式**的一部分而非函数声明） |
| 作用 | **函数声明创建一个函数对象并把它赋给指定的名字**（本例是 `area`）。**在程序的其他地方，我们可以通过这个名字引用该函数 —— 并运行其中的代码** |
| ⭐ **提升（hoisting）** | **任何 JS 代码块中的函数声明都在该代码运行之前被处理，且函数名在整个块内都绑定到函数对象**。**我们说函数声明被"提升"了**，**因为这就好像它们都被移到了它们所定义的作用域的顶部** |
| **提升的后果** | **调用函数的代码可以存在于程序中声明该函数的代码之前** |
| 变体 | **生成器声明（§12.3）用 `function` 关键字但后面跟一个星号 `*`**；**异步函数（§13.3）也用 `function` 关键字声明，但前面加 `async` 关键字** |

##### 5.7.3 class（p125）

```javascript
class Circle {
    constructor(radius) { this.r = radius; }
    area() { return Math.PI * this.r * this.r; }
    circumference() { return 2 * Math.PI * this.r; }
}
```

| 要点 | 说明 |
|---|---|
| 版本 | **ES6 及以后** |
| 作用 | **class 声明创建一个新类，并给它一个我们可以用来引用它的名字**。详见第 9 章 |
| ⚠️ **不提升** | **与函数不同，class 声明不会被提升 —— 你不能在出现在声明之前的代码中使用以这种方式声明的类** |

##### 5.7.4 import and export（p126）

> [!note] 模块的定义（本章给出的简明版）
> **`import` 和 `export` 声明配合使用，使一个 JS 代码模块中定义的值在另一个模块中可用。**
> **一个模块就是一个拥有自己的全局命名空间的 JS 代码文件，完全独立于所有其他模块。**
> **一个模块中定义的值（如函数或类）要在另一个模块中使用，唯一的途径是：定义模块用 `export` 导出它，使用模块用 `import` 导入它。**
> 模块是第 10 章的主题，`import` 和 `export` 在 §10.3 详细讲解。

```javascript
import Circle from './geometry/circle.js';
import { PI, TAU } from './geometry/constants.js';
import { magnitude as hypotenuse } from './vectors/utils.js';
```

| 声明 | 作用 |
|---|---|
| **`import`** | **从另一个 JS 代码文件导入一个或多个值，并在当前模块内给它们名字**。**有几种不同形式** |
| **`export`** | **声明当前模块中定义的一个或多个值被导出，因而可供其他模块导入**。**`export` 指令的变体比 `import` 指令更多** |

```javascript
// geometry/constants.js
const PI = Math.PI;
const TAU = 2 * PI;
export { PI, TAU };
```

```javascript
export const TAU = 2 * Math.PI;
export function magnitude(x,y) { return Math.sqrt(x*x + y*y); }
export default class Circle { /* class definition omitted here */ }
```

> [!note] 两种用法
> - **`export` 关键字有时用作其他声明的修饰符**，产生一种**复合声明**：**在定义常量、变量、函数或类的同时导出它**。
> - **当一个模块只导出单个值时，通常用特殊形式 `export default`**。

#### 5.8 Summary of JavaScript Statements（p127）

**Table 5-1. JavaScript statement syntax**（完整照录）：

| Statement | Purpose |
|---|---|
| `break` | Exit from the innermost loop or switch or from named enclosing statement |
| `case` | Label a statement within a switch |
| `class` | Declare a class |
| `const` | Declare and initialize one or more constants |
| `continue` | Begin next iteration of the innermost loop or the named loop |
| `debugger` | Debugger breakpoint |
| `default` | Label the default statement within a switch |
| `do/while` | An alternative to the while loop |
| `export` | Declare values that can be imported into other modules |
| `for` | An easy-to-use loop |
| `for/await` | Asynchronously iterate the values of an async iterator |
| `for/in` | Enumerate the property names of an object |
| `for/of` | Enumerate the values of an iterable object such as an array |
| `function` | Declare a function |
| `if/else` | Execute one statement or another depending on a condition |
| `import` | Declare names for values defined in other modules |
| `label` | Give statement a name for use with break and continue |
| `let` | Declare and initialize one or more block-scoped variables (new syntax) |
| `return` | Return a value from a function |
| `switch` | Multiway branch to case or default: labels |
| `throw` | Throw an exception |
| `try/catch/finally` | Handle exceptions and code cleanup |
| `"use strict"` | Apply strict mode restrictions to script or function |
| `var` | Declare and initialize one or more variables (old syntax) |
| `while` | A basic loop construct |
| `with` | Extend the scope chain (deprecated and forbidden in strict mode) |
| `yield` | Provide a value to be iterated; only used in generator functions |

---

### 第 6 章 Objects（p129）

> [!abstract] 本章主线
> **对象是 JavaScript 最基本的数据类型**。本章结构：
> ① 对象的形式化概览（6.1）→ ② 创建对象（6.2）→ ③ **查询、设置、删除、测试、枚举属性**（6.3-6.6）→ ④ 扩展、序列化、定义重要方法（6.7-6.9）→ ⑤ **ES6 及更新版本的新对象字面量语法**（6.10，长节）。

#### 6.1 Introduction to Objects（p129）

> [!note] 对象的精确定义
> **对象是一个复合值（composite value）：它聚合多个值（原始值或其他对象），并允许你按名字存储和检索那些值。**
> **对象是一个无序的属性集合，每个属性有一个名字和一个值。**

**"字符串到值的映射"的多种叫法**：**hash、hashtable、dictionary、associative array**。

> [!warning] 但对象不只是简单的字符串到值的映射
> **除了维护自己的一组属性外，一个 JS 对象还继承另一个对象（称为它的"**原型**（prototype）"）的属性。**
> **对象的方法通常是继承来的属性，这种"原型式继承（prototypal inheritance）"是 JavaScript 的一个关键特性。**

| 特性 | 说明 |
|---|---|
| **动态性** | **JS 对象是动态的 —— 属性通常可以被添加和删除** |
| **模拟静态对象** | **但它们可以被用来模拟静态类型语言的静态对象和 "structs"** |
| **表示字符串集合** | **也可以（通过忽略字符串到值映射中的"值"部分）用来表示字符串的集合** |
| **范围** | **JS 中任何不是字符串、数字、Symbol、或 `true`/`false`/`null`/`undefined` 的值都是对象**。**而且，尽管字符串、数字和布尔值不是对象，它们可以表现得像不可变对象** |
| **引用语义（§3.8 回顾）** | **对象是可变的，按引用而非按值操作**。如果变量 `x` 引用一个对象，执行 `let y = x;` 后，**变量 `y` 持有对同一个对象的引用，而不是该对象的副本**。**通过变量 `y` 对该对象所做的任何修改，通过变量 `x` 也同样可见** |

**属性（property）的细节**：

| 方面 | 说明 |
|---|---|
| **名字** | **可以是任何字符串，包括空字符串**（**或任何 Symbol**，见 §6.10.3） |
| **唯一性** | **任何对象都不能有两个同名的属性** |
| **值** | **可以是任何 JavaScript 值**，**也可以是一个 getter 或 setter 函数（或两者都有）**（见 §6.10.6） |

> [!note] 自有属性（own property）
> **有时需要区分"直接在对象上定义的属性"和"从原型对象继承的属性"**。**JavaScript 用术语"自有属性（own property）"来指代非继承的属性。**

**三个属性特性（property attributes）**：

| 特性 | 作用 |
|---|---|
| **`writable`（可写）** | **指定属性的值是否可以被设置** |
| **`enumerable`（可枚举）** | **指定属性名是否会被 `for/in` 循环返回** |
| **`configurable`（可配置）** | **指定属性是否可以被删除，以及其特性是否可以被改变** |

> [!note] 默认值
> - **许多 JS 内置对象的属性是只读的、不可枚举的或不可配置的**。
> - **但默认情况下，你创建的对象的所有属性都是可写的、可枚举的和可配置的。**
> - **§14.1 讲解如何为你的对象指定非默认的属性特性值。**

#### 6.2 Creating Objects（p130）

**三种创建方式**：**对象字面量**、**`new` 关键字**、**`Object.create()` 函数**。

##### 6.2.1 Object Literals（p131）

> [!note] 最简单形式
> **对象字面量是花括号内、逗号分隔的、冒号分隔的 `name:value` 对的列表。**

| 要素 | 说明 |
|---|---|
| **属性名** | **一个 JS 标识符或一个字符串字面量（允许空字符串）** |
| **属性值** | **任何 JS 表达式**；**该表达式的值（可以是原始值或对象值）成为属性的值** |

```javascript
let empty = {};                          // An object with no properties
let point = { x: 0, y: 0 };              // Two numeric properties
let p2 = { x: point.x, y: point.y+1 };   // More complex values
let book = {
    "main title": "JavaScript",          // These property names include spaces,
    "sub-title": "The Definitive Guide", // and hyphens, so use string literals.
    for: "all audiences",                // for is reserved, but no quotes.
    author: {                            // The value of this property is
        firstname: "David",              // itself an object.
        surname: "Flanagan"
    }
};
```

| 要点 | 说明 |
|---|---|
| **尾随逗号** | **对象字面量中最后一个属性后的尾随逗号是合法的**；**一些编程风格鼓励使用这些尾随逗号**，这样**你以后在对象字面量末尾添加新属性时，就不太可能造成语法错误** |
| ⭐ **每次求值创建新对象** | **对象字面量是一个表达式，每次被求值时都会创建并初始化一个新的、不同的对象**。**每个属性的值在字面量每次被求值时都会被求值** —— **这意味着：如果单个对象字面量出现在循环体内或反复调用的函数中，它可以创建许多新对象，且这些对象的属性值可能彼此不同** |
| 保留字作属性名 | 上例中 `for: "all audiences"` —— **`for` 是保留字，但不需要引号**（呼应 §2.4.1：保留字可以作对象内属性名） |
| 新语法 | **这里展示的对象字面量使用的是从 JS 最早版本起就合法的简单语法。语言的近期版本引入了许多新的对象字面量特性，见 §6.10** |

##### 6.2.2 Creating Objects with new（p131）

> [!note] 机制
> **`new` 运算符创建并初始化一个新对象**。**`new` 关键字后面必须跟一个函数调用**。**以这种方式使用的函数称为构造函数（constructor），用于初始化新创建的对象。**

```javascript
let o = new Object();  // Create an empty object: same as {}.
let a = new Array();   // Create an empty array: same as [].
let d = new Date();    // Create a Date object representing the current time
let r = new Map();     // Create a Map object for key/value mapping
```

> [!info] 交叉引用
> **除了这些内置构造函数，定义自己的构造函数来初始化新创建的对象也很常见** —— 见第 9 章。

##### 6.2.3 Prototypes（p132）

> [!abstract] 原型的基本概念（核心，必背）
> **几乎每个 JS 对象都有第二个与之关联的 JS 对象**。**这第二个对象被称为**原型**（prototype），第一个对象从原型继承属性。**

**不同创建方式的原型**：

| 创建方式 | 原型 |
|---|---|
| **对象字面量**创建的**所有**对象 | **同一个原型对象，可以在 JS 代码中用 `Object.prototype` 引用它** |
| **`new` + 构造函数调用**创建的对象 | **用该构造函数的 `prototype` 属性的值作为它们的原型** |

→ **`new Object()` 创建的对象继承自 `Object.prototype`，就像 `{}` 创建的对象一样**；
→ **`new Array()` 创建的对象用 `Array.prototype` 作为原型**；
→ **`new Date()` 创建的对象用 `Date.prototype` 作为原型**。

> [!warning] 初学者的经典困惑（原文明确点出）
> **这在初学 JavaScript 时可能令人困惑。请记住：几乎所有对象都有一个原型，但只有相对较少的对象有 `prototype` 属性。**
> **正是这些带有 `prototype` 属性的对象，定义了所有其他对象的原型。**

> [!info] 建议复习原书图表：第 132 页 - 原型链示意（文字描述）
> 核心结论：**`Object.prototype` 是少数没有原型的对象之一 —— 它不继承任何属性**；其他原型对象都是确实有原型的普通对象。**大多数内置构造函数（以及大多数用户定义的构造函数）都有一个继承自 `Object.prototype` 的 prototype**。
> 例：**`Date.prototype` 从 `Object.prototype` 继承属性，所以 `new Date()` 创建的 Date 对象同时从 `Date.prototype` 和 `Object.prototype` 继承属性**。**这个相互链接的原型对象序列被称为原型链（prototype chain）。**

| 主题 | 章节 |
|---|---|
| **属性继承如何工作** | §6.3.2 |
| **原型与构造函数之间的联系**（如何用构造函数 + 设置其 `prototype` 属性来定义新的对象"类"） | 第 9 章 |
| **如何查询（甚至改变）一个对象的原型** | §14.3 |

##### 6.2.4 Object.create()（p132）

**`Object.create()` 创建一个新对象，用其第一个实参作为该对象的原型**：

```javascript
let o1 = Object.create({x: 1, y: 2});     // o1 inherits properties x and y.
o1.x + o1.y                               // => 3
```

| 用法 | 说明 |
|---|---|
| **传 `null`** | **创建一个没有原型的新对象** —— ⚠️ **但这样新创建的对象不会继承任何东西，连 `toString()` 这样的基本方法都没有**（**这意味着它也不能和 `+` 运算符一起工作**） |
| **传 `Object.prototype`** | **创建一个普通的空对象**（**就像 `{}` 或 `new Object()` 返回的对象**） |
| **第二个可选实参** | **描述新对象的属性** —— **这是一个高级特性，见 §14.1** |

```javascript
let o2 = Object.create(null);             // o2 inherits no props or methods.
let o3 = Object.create(Object.prototype); // o3 is like {} or new Object().
```

> [!tip] 经典用途：防御意外的（但非恶意的）修改
> **`Object.create()` 的一个用途是：当你想防止一个你无法控制的库函数对你的对象做非预期的（但非恶意的）修改时。**
> **你可以不直接把对象传给该函数，而是传一个继承自它的对象。**
> **如果该函数读取那个对象的属性，它会看到继承来的值；如果它设置属性，那些写入不会影响原始对象。**
> ```javascript
> let o = { x: "don't change this value" };
> library.function(Object.create(o));  // Guard against accidental modifications
> ```
> **要理解为什么这样可行，你需要知道 JS 中属性是如何被查询和设置的 —— 这正是下一节的主题。**

#### 6.3 Querying and Setting Properties（p133）

**查询**：用 §4.4 描述的点号（`.`）或方括号（`[]`）运算符。

```javascript
let author = book.author;       // Get the "author" property of the book.
let name = author.surname;      // Get the "surname" property of the author.
let title = book["main title"]; // Get the "main title" property of the book.
```

| 语法 | 要求 |
|---|---|
| **点号** | **右边必须是一个命名该属性的简单标识符** |
| **方括号** | **括号内的值必须是一个求值为字符串的表达式，该字符串包含所需的属性名** |

**设置/创建**：**用与查询相同的点号或方括号，但把它们放在赋值表达式的左侧**：

```javascript
book.edition = 7;                   // Create an "edition" property of book.
book["main title"] = "ECMAScript";  // Change the "main title" property.
```

> [!note] 更精确的表述
> 前面说"方括号内的表达式必须求值为字符串" —— **更精确的说法是：该表达式必须求值为一个字符串、或可以转换成字符串的值、或一个 Symbol（§6.10.3）**。
> **例如在第 7 章会看到，在方括号内使用数字是很常见的。**

##### 6.3.1 Objects As Associative Arrays（p134）

```javascript
object.property
object["property"]
```

> [!note] 两种语法的类比
> - **第一种（点号 + 标识符）** 像 **C 或 Java 中访问 struct 或对象的静态字段**的语法。
> - **第二种（方括号 + 字符串）** 看起来像数组访问，但**是索引为字符串而非数字的数组**。**这种数组被称为关联数组（associative array，或 hash、map、dictionary）**。
> - ⭐ **JavaScript 对象就是关联数组**，本节解释为什么这很重要。

**为什么需要方括号语法（核心论证）**：

| 语言 | 限制 |
|---|---|
| **C、C++、Java 等强类型语言** | **一个对象只能有固定数量的属性，且这些属性的名字必须事先定义** |
| **JavaScript（松散类型）** | **这条规则不适用：一个程序可以在任何对象中创建任意数量的属性** |

> [!warning] 关键区别：标识符 vs 字符串
> - **当你用 `.` 运算符访问对象的属性时，属性的名字被表达为一个标识符**。**标识符必须被逐字打进你的 JS 程序中；它们不是一种数据类型，所以不能被程序操作。**
> - **而当你用 `[]` 数组记法访问对象的属性时，属性的名字被表达为一个字符串**。**字符串是 JS 的数据类型，所以它们可以在程序运行时被操作和创建。**

```javascript
let addr = "";
for(let i = 0; i < 4; i++) {
    addr += customer[`address${i}`] + "\n";
}
```

| 要点 | 说明 |
|---|---|
| 上例效果 | **读取并拼接 `customer` 对象的 `address0`、`address1`、`address2`、`address3` 属性** |
| 注意 | **这段代码可以用点号记法重写，但有些情况下只有数组记法才行** |

**必须用 `[]` 的经典场景 —— 运行时才知道的属性名**：

```javascript
function addstock(portfolio, stockname, shares) {
    portfolio[stockname] = shares;
}
```

> [!note] 论证（portfolio 例子）
> 假设程序用对象 `portfolio` 保存用户的股票投资信息：**每种股票一个属性，属性名是股票名，属性值是该股票的股数**（例如用户持有 50 股 IBM → `portfolio.ibm` 的值为 50）。
> **由于用户在运行时输入股票名，你无法提前知道属性名。**
> **既然写程序时无法知道属性名，就没有办法用 `.` 运算符访问 `portfolio` 对象的属性。**
> **但你可以用 `[]` 运算符，因为它用一个字符串值（动态的、运行时可变的）而不是标识符（静态的、必须硬编码在程序中的）来命名属性。**

**`for/in` + 关联数组的威力**：

```javascript
function computeValue(portfolio) {
    let total = 0.0;
    for(let stock in portfolio) {       // For each stock in the portfolio:
        let shares = portfolio[stock];  // get the number of shares
        let price = getQuote(stock);    // look up share price
        total += shares * price;        // add stock value to total value
    }
    return total;                       // Return total value.
}
```

> [!note] 重要提醒（原文）
> **JS 对象常被这样用作关联数组，理解其工作方式很重要。**
> **但在 ES6 及以后，§11.1.2 描述的 `Map` 类往往比使用普通对象是更好的选择。**

##### 6.3.2 Inheritance（p135）

> [!note] 基本事实
> **JS 对象有一组"自有属性"，它们还从它们的原型对象继承一组属性。**
> 本节的例子用 `Object.create()` 创建带指定原型的对象。**但在第 9 章会看到：每当你用 `new` 创建一个类的实例时，你都在创建一个从原型对象继承属性的对象。**

**属性查询（原型链查找）过程**：

1. 假设你查询对象 `o` 的属性 `x`；
2. **如果 `o` 没有该名字的自有属性，就查询 `o` 的原型对象的属性 `x`**；
3. **如果原型对象也没有该名字的自有属性，但它自己有原型，就在原型的原型上执行查询**；
4. **如此继续，直到找到属性 `x`，或直到搜索到一个原型为 `null` 的对象**。

```javascript
let o = {};               // o inherits object methods from Object.prototype
o.x = 1;                  // and it now has an own property x.
let p = Object.create(o); // p inherits properties from o and Object.prototype
p.y = 2;                  // and has an own property y.
let q = Object.create(p); // q inherits properties from p, o, and...
q.z = 3;                  // ...Object.prototype and has an own property z.
let f = q.toString();     // toString is inherited from Object.prototype
q.x + q.y                 // => 3; x and y are inherited from o and p
```

> [!note] 脚注 1（原文）
> **记住：几乎所有对象都有一个原型，但大多数对象没有一个名为 `prototype` 的属性。即使你不能直接访问原型对象，JavaScript 的继承也能工作。但如果你想学习如何做到（访问原型），见 §14.3。**

**属性赋值（关键：不修改原型链）**：

| 情形 | 结果 |
|---|---|
| **`o` 已经有一个名为 `x` 的自有（非继承）属性** | **赋值只是改变这个已有属性的值** |
| **否则** | **赋值在对象 `o` 上创建一个名为 `x` 的新属性**。**如果 `o` 之前继承了属性 `x`，那个被继承的属性现在被新创建的同名自有属性隐藏（hidden）了** |

```javascript
let unitcircle = { r: 1 };         // An object to inherit from
let c = Object.create(unitcircle); // c inherits the property r
c.x = 1; c.y = 1;                  // c defines two properties of its own
c.r = 2;                           // c overrides its inherited property
unitcircle.r                       // => 1: the prototype is not affected
```

> [!note] 核心原则（必背）
> **属性赋值检查原型链只是为了确定该赋值是否被允许。**
> **例如，如果 `o` 继承了一个名为 `x` 的只读属性，那么该赋值不被允许**（何时可以设置属性的细节见 §6.3.3）。
> **但如果赋值被允许，它总是在原始对象中创建或设置属性，从不修改原型链中的对象。**
> ⭐ **查询属性时发生继承而设置属性时不发生继承，这是 JavaScript 的一个关键特性，因为它允许我们有选择地覆盖继承来的属性。**

> [!warning] 唯一例外：继承来的 setter
> **"属性赋值要么失败、要么在原始对象中创建或设置属性"这条规则有一个例外。**
> **如果 `o` 继承了属性 `x`，且该属性是带有 setter 方法的访问器属性（accessor property，§6.10.6），那么调用的是那个 setter 方法，而不是在 `o` 中创建新属性 `x`。**
> ⚠️ **但注意：setter 方法是在对象 `o` 上被调用的，而不是在定义该属性的原型对象上** —— **所以如果 setter 方法定义了任何属性，它会定义在 `o` 上，并且同样不会修改原型链。**

##### 6.3.3 Property Access Errors（p137）

| 情形 | 结果 |
|---|---|
| **查询一个不存在的属性** | **不是错误**。**如果属性 `x` 既不是 `o` 的自有属性也不是继承属性，属性访问表达式 `o.x` 求值为 `undefined`** |
| ⚠️ **查询一个不存在的对象的属性** | **是错误**。**`null` 和 `undefined` 值没有属性，查询这些值的属性是错误** |

```javascript
book.subtitle    // => undefined: property doesn't exist
let len = book.subtitle.length; // !TypeError: undefined doesn't have length
```

> [!warning] 防御 TypeError 的三种写法（递进）
> **属性访问表达式在 `.` 的左侧是 `null` 或 `undefined` 时会失败。所以写 `book.author.surname` 这样的表达式时，如果你不确定 `book` 和 `book.author` 是否真的已定义，就应该小心。**
>
> 1. **冗长而显式的写法**：
> ```javascript
> // A verbose and explicit technique
> let surname = undefined;
> if (book) {
>     if (book.author) {
>         surname = book.author.surname;
>     }
> }
> ```
> 2. **简洁而惯用的替代（利用 `&&` 短路，§4.10.1）**：
> ```javascript
> // A concise and idiomatic alternative to get surname or null or undefined
> surname = book && book.author && book.author.surname;
> ```
> 3. **ES2020 的可选链（§4.4.1）**：
> ```javascript
> let surname = book?.author?.surname;
> ```

**设置属性失败的情形**：

| 情形 | 说明 |
|---|---|
| **在 `null` 或 `undefined` 上设置属性** | **也导致 `TypeError`** |
| **在其他值上设置属性** | **也不总是成功**：**有些属性是只读的，不能被设置；有些对象不允许添加新属性** |
| **严格模式（§5.6.3）** | **任何设置属性的尝试失败时都抛出 `TypeError`** |
| **非严格模式** | **这些失败通常是静默的** |

**属性赋值失败的三种情形（原文列举）**：

| # | 情形 |
|---|---|
| 1 | **`o` 有一个只读的自有属性 `p`** —— **不可能设置只读属性** |
| 2 | **`o` 有一个只读的继承属性 `p`** —— **不可能用同名的自有属性隐藏一个继承来的只读属性** |
| 3 | **`o` 没有自有属性 `p`；`o` 也没有继承带 setter 方法的属性 `p`；且 `o` 的 extensible 特性（§14.2）为 `false`** —— **由于 `p` 在 `o` 中尚不存在，且没有 setter 方法可调用，那么 `p` 必须被添加到 `o` 上；但如果 `o` 不可扩展，就不能在它上面定义新属性** |

#### 6.4 Deleting Properties（p138）

> [!note] 关键澄清
> **`delete` 运算符（§4.13.4）从一个对象中移除属性。它的单个操作数应该是一个属性访问表达式。**
> ⚠️ **令人惊讶的是，`delete` 操作的不是属性的值，而是属性本身。**

```javascript
delete book.author;          // The book object now has no author property.
delete book["main title"];   // Now it doesn't have "main title", either.
```

> [!warning] 只删除自有属性
> **`delete` 运算符只删除自有属性，不删除继承的属性。**

> [!note] 如何删除继承的属性
> **要删除一个继承的属性，你必须从定义它的那个原型对象中删除它。**
> ⚠️ **这样做会影响从该原型继承的每一个对象。**

**`delete` 表达式的返回值**：

```javascript
let o = {x: 1};    // o has own property x and inherits property toString
delete o.x         // => true: deletes property x
delete o.x         // => true: does nothing (x doesn't exist) but true anyway
delete o.toString  // => true: does nothing (toString isn't an own property)
delete 1           // => true: nonsense, but true anyway
```

> [!note] 返回 `true` 的三种情形
> **`delete` 表达式在以下情况求值为 `true`**：① **删除成功**；② **删除没有任何效果**（如删除一个不存在的属性）；③ **`delete` 与一个不是属性访问表达式的表达式一起（无意义地）使用时**。

**不可配置属性**：

| 要点 | 说明 |
|---|---|
| **哪些属性不可删除** | **`delete` 不会移除 `configurable` 特性为 `false` 的属性**。**内置对象的某些属性是不可配置的**，**由变量声明和函数声明创建的全局对象的属性也是不可配置的** |
| **严格模式** | **试图删除不可配置属性会导致 `TypeError`** |
| **非严格模式** | **`delete` 在这种情况下只求值为 `false`** |

```javascript
// In strict mode, all these deletions throw TypeError instead of returning false
delete Object.prototype // => false: property is non-configurable
var x = 1;              // Declare a global variable
delete globalThis.x     // => false: can't delete this property
```

```javascript
function f() {}         // Declare a global function
delete globalThis.f     // => false: can't delete this property either
```

**非严格模式下删除全局对象属性的简写**：

```javascript
globalThis.x = 1;       // Create a configurable global property (no let or var)
delete x                // => true: this property can be deleted
```

> [!warning] 严格模式下不行
> **但在严格模式中，如果 `delete` 的操作数是像 `x` 这样的非限定标识符，它会抛 `SyntaxError`，你必须显式写出属性访问：**
> ```javascript
> delete x;               // SyntaxError in strict mode
> delete globalThis.x;    // This works
> ```

#### 6.5 Testing Properties（p139）

**四种方式**：**`in` 运算符**、**`hasOwnProperty()`**、**`propertyIsEnumerable()`** 方法，或**简单地查询该属性**。
（示例用字符串作属性名，**但它们对 Symbol 同样有效**（§6.10.3）。）

| 方式 | 检查范围 |
|---|---|
| **`in`** | **自有属性 或 继承属性**，有则 `true` |
| **`hasOwnProperty()`** | **只检查自有属性**，对继承属性返回 `false` |
| **`propertyIsEnumerable()`** | **是 `hasOwnProperty()` 的细化**：**只有当被命名属性是自有属性且其 `enumerable` 特性为 `true` 时才返回 `true`** |
| **查询 + `!== undefined`** | 见下 |

```javascript
let o = { x: 1 };
"x" in o         // => true: o has an own property "x"
"y" in o         // => false: o doesn't have a property "y"
"toString" in o  // => true: o inherits a toString property
```

```javascript
let o = { x: 1 };
o.hasOwnProperty("x")        // => true: o has an own property x
o.hasOwnProperty("y")        // => false: o doesn't have a property y
o.hasOwnProperty("toString") // => false: toString is an inherited property
```

```javascript
let o = { x: 1 };
o.propertyIsEnumerable("x")  // => true: o has an own enumerable property x
o.propertyIsEnumerable("toString")  // => false: not an own property
Object.prototype.propertyIsEnumerable("toString") // => false: not enumerable
```

> [!note] 可枚举性
> **某些内置属性是不可枚举的。普通 JS 代码创建的属性都是可枚举的，除非你用 §14.1 展示的某种技术把它们设为不可枚举。**

```javascript
let o = { x: 1 };
o.x !== undefined        // => true: o has a property x
o.y !== undefined        // => false: o doesn't have a property y
o.toString !== undefined // => true: o inherits a toString property
```

> [!warning] `in` 能做而简单查询做不到的事（必背）
> **`in` 能区分"不存在的属性"和"存在但被设为 `undefined` 的属性"，而简单的属性访问技术做不到。**
> ```javascript
> let o = { x: undefined };  // Property is explicitly set to undefined
> o.x !== undefined          // => false: property exists but is undefined
> o.y !== undefined          // => false: property doesn't even exist
> "x" in o                   // => true: the property exists
> "y" in o                   // => false: the property doesn't exist
> delete o.x;                // Delete the property x
> "x" in o                   // => false: it doesn't exist anymore
> ```

#### 6.6 Enumerating Properties（p140）

**`for/in`**（§5.4.5）：**对指定对象的每个可枚举属性（自有或继承）运行一次循环体，把属性名赋给循环变量**。**对象继承来的内置方法不可枚举，但你的代码添加到对象的属性默认是可枚举的**。

```javascript
let o = {x: 1, y: 2, z: 3};          // Three enumerable own properties
o.propertyIsEnumerable("toString")   // => false: not enumerable
for(let p in o) {                    // Loop through the properties
    console.log(p);                  // Prints x, y, and z, but not toString
}
```

**两种防御性过滤**：

```javascript
for(let p in o) {
    if (!o.hasOwnProperty(p)) continue;       // Skip inherited properties
}
for(let p in o) {
    if (typeof o[p] === "function") continue; // Skip all methods
}
```

**替代方案：先拿属性名数组，再用 `for/of`**（四个函数）：

| 函数 | 返回内容 |
|---|---|
| **`Object.keys()`** | **可枚举自有属性的名字数组**。**不包括**不可枚举属性、继承属性、**名字是 Symbol 的属性**（§6.10.3） |
| **`Object.getOwnPropertyNames()`** | 与 `Object.keys()` 类似，**但也返回不可枚举自有属性的名字**，**只要它们的名字是字符串** |
| **`Object.getOwnPropertySymbols()`** | **名字是 Symbol 的自有属性**，**无论它们是否可枚举** |
| **`Reflect.ownKeys()`** | **所有自有属性名**，**可枚举的和不可枚举的**、**字符串和 Symbol 都包括**（§14.6） |

##### 6.6.1 Property Enumeration Order（p141）

> [!note] ES6 正式定义
> **ES6 正式定义了对象的自有属性被枚举的顺序。**
> **`Object.keys()`、`Object.getOwnPropertyNames()`、`Object.getOwnPropertySymbols()`、`Reflect.ownKeys()`，以及 `JSON.stringify()` 等相关方法都按以下顺序列出属性**（并各自附加关于是否列出不可枚举属性、是否列出字符串/Symbol 名的约束）：

| 顺序 | 类别 | 排序规则 |
|---|---|---|
| **1** | **名字是非负整数的字符串属性** | **按数值从小到大**列出。**这条规则意味着数组和类数组对象的属性会按顺序枚举** |
| **2** | **所有剩余的字符串名属性**（**包括看起来像负数或浮点数的属性**） | **按它们被添加到对象的顺序**列出。**对于在对象字面量中定义的属性，这个顺序就是它们在字面量中出现的顺序** |
| **3** | **名字是 Symbol 对象的属性** | **按它们被添加到对象的顺序**列出 |

> [!note] `for/in` 的顺序
> **`for/in` 循环的枚举顺序不像这些枚举函数那样被严格规定**，但**实现通常按刚才描述的顺序枚举自有属性，然后沿原型链向上，对每个原型对象按同样的顺序枚举属性**。
> ⚠️ **但注意：如果一个同名的属性已经被枚举过，或者甚至一个同名的不可枚举属性已经被考虑过，那么该属性就不会被枚举。**

#### 6.7 Extending Objects（p142）

**手动复制属性的朴素做法**：

```javascript
let target = {x: 1}, source = {y: 2, z: 3};
for(let key of Object.keys(source)) {
    target[key] = source[key];
}
target  // => {x: 1, y: 2, z: 3}
```

> [!note] 历史
> **因为这是一个常见操作，各种 JS 框架都定义了工具函数来做这件事，通常命名为 `extend()`。**
> **最后，在 ES6 中，这个能力以 `Object.assign()` 的形式进入了核心 JS 语言。**

**`Object.assign()`**：

| 要点 | 说明 |
|---|---|
| 参数 | **期望两个或更多对象作为实参** |
| 返回值 | **修改并返回第一个实参（目标对象）**，**但不改变第二个及任何后续实参（源对象）** |
| 复制内容 | **对每个源对象，把该对象的可枚举自有属性（包括名字是 Symbol 的）复制到目标对象中** |
| **覆盖顺序** | **按实参列表顺序处理源对象** → **第一个源对象中的属性覆盖目标对象中的同名属性**；**第二个源对象（如果有）中的属性覆盖第一个源对象中的同名属性** |
| get/set | **`Object.assign()` 用普通的属性 get 和 set 操作复制属性** → **如果源对象有 getter 方法，或目标对象有 setter 方法，它们在复制期间会被调用，但它们本身不会被复制** |

**默认值的正确做法（经典陷阱）**：

```javascript
Object.assign(o, defaults);  // overwrites everything in o with defaults
```

> [!warning] 上面这种朴素用法不会得到你想要的结果 —— **它会用 defaults 覆盖 o 中的一切**。
> **正确做法：创建一个新对象，把默认值复制进去，再用 `o` 中的属性覆盖那些默认值：**
> ```javascript
> o = Object.assign({}, defaults, o);
> ```
> **在 §6.10.4 会看到，你也可以用 `...` 展开运算符表达这个"复制并覆盖"操作**：
> ```javascript
> o = {...defaults, ...o};
> ```

**自定义 merge（只补缺失的属性）**：

```javascript
// Like Object.assign() but doesn't override existing properties
// (and also doesn't handle Symbol properties)
function merge(target, ...sources) {
    for(let source of sources) {
        for(let key of Object.keys(source)) {
            if (!(key in target)) { // This is different than Object.assign()
                target[key] = source[key];
            }
        }
    }
    return target;
}
Object.assign({x: 1}, {x: 2, y: 2}, {y: 3, z: 4})  // => {x: 2, y: 3, z: 4}
merge({x: 1}, {x: 2, y: 2}, {y: 3, z: 4})          // => {x: 1, y: 2, z: 4}
```

> [!tip] 可扩展的工具族
> **写其他类似的属性操作工具函数也很直接**：
> - **`restrict()`** —— **如果对象的属性没有出现在另一个模板对象中，就删除它们**；
> - **`subtract()`** —— **从另一个对象中移除一个对象的所有属性**。

#### 6.8 Serializing Objects（p143）

> [!note] 定义
> **对象序列化（object serialization）是把一个对象的状态转换成一个字符串、以后可以从中恢复的过程。**
> **`JSON.stringify()` 和 `JSON.parse()` 序列化和恢复 JS 对象。这两个函数使用 JSON 数据交换格式。**
> **JSON 代表 "JavaScript Object Notation"，其语法与 JS 对象和数组字面量的语法非常相似。**

```javascript
let o = {x: 1, y: {z: [false, null, ""]}}; // Define a test object
let s = JSON.stringify(o);   // s == '{"x":1,"y":{"z":[false,null,""]}}'
let p = JSON.parse(s);       // p == {x: 1, y: {z: [false, null, ""]}}
```

**JSON 的能力边界（必背）**：

| 类别 | 值 |
|---|---|
| ✅ **支持**（可序列化和恢复） | **对象、数组、字符串、有限数字、`true`、`false`、`null`** |
| ⚠️ **被序列化成 `null`** | **`NaN`、`Infinity`、`-Infinity`** |
| ⚠️ **序列化成 ISO 格式的日期字符串**（见 `Date.toJSON()`），**但 `JSON.parse()` 会把它们保留为字符串形式，不会恢复成原始 Date 对象** | **`Date` 对象** |
| ❌ **不能序列化或恢复** | **`Function`、`RegExp`、`Error` 对象和 `undefined` 值** |

| 其他要点 | 说明 |
|---|---|
| **只序列化可枚举自有属性** | **`JSON.stringify()` 只序列化对象的可枚举自有属性** |
| **无法序列化的属性值** | **该属性会被简单地从 stringify 的输出中省略** |
| **可选的第二个实参** | **`JSON.stringify()` 和 `JSON.parse()` 都接受可选的第二个实参**，可用于**通过指定要序列化的属性列表**来定制序列化和/或恢复过程，或**在序列化过程中转换某些值** |
| 完整文档 | §11.6 |

#### 6.9 Object Methods（p145）

> [!note] 背景
> **如前所述，所有 JS 对象（除了显式创建为无原型的那些）都从 `Object.prototype` 继承属性。**
> **这些被继承的属性主要是方法，因为它们普遍可用，所以对 JS 程序员特别重要。**
> 我们已见过 **`hasOwnProperty()`** 和 **`propertyIsEnumerable()`** 方法；也见过定义在 `Object` 构造函数上的不少**静态函数**（如 `Object.create()` 和 `Object.keys()`）。
> **本节解释少数定义在 `Object.prototype` 上的通用对象方法，但它们旨在被其他更专门的实现所取代。**
> （下面展示在单个对象上定义这些方法的例子；**第 9 章会讲如何为一整类对象更通用地定义这些方法**。）

##### 6.9.1 The toString() Method（p145）

| 要点 | 说明 |
|---|---|
| 签名 | **不接受参数**；**返回一个以某种方式表示调用它的对象的值的字符串** |
| 调用时机 | **每当 JS 需要把对象转换成字符串时就调用该对象的这个方法** —— 例如**用 `+` 运算符把字符串与对象拼接时**，或**把对象传给一个期待字符串的方法时** |
| 默认实现 | **默认的 `toString()` 方法信息量不大**（**不过它对确定一个对象的类很有用，见 §14.4.3**） |

```javascript
let s = { x: 1, y: 1 }.toString();  // s == "[object Object]"
```

| 类 | `toString()` 的效果 |
|---|---|
| `Array` | **得到数组元素的列表，每个元素本身被转换成字符串** |
| `Function` | **得到该函数的源代码** |

```javascript
let point = {
    x: 1,
    y: 2,
    toString: function() { return `(${this.x}, ${this.y})`; }
};
String(point)    // => "(1, 2)": toString() is used for string conversions
```

##### 6.9.2 The toLocaleString() Method（p146）

| 要点 | 说明 |
|---|---|
| 目的 | **返回对象的一个本地化（localized）字符串表示** |
| **默认实现** | **`Object` 定义的默认 `toLocaleString()` 方法本身不做任何本地化 —— 它只是调用 `toString()` 并返回那个值** |
| `Date` 和 `Number` 类 | **定义了定制版本的 `toLocaleString()`，尝试按本地惯例格式化数字、日期和时间** |
| `Array` 类 | **定义的 `toLocaleString()` 方法工作方式与 `toString()` 相同，只是它通过调用元素的 `toLocaleString()` 方法（而非 `toString()` 方法）来格式化数组元素** |

```javascript
let point = {
    x: 1000,
    y: 2000,
    toString: function() { return `(${this.x}, ${this.y})`; },
    toLocaleString: function() {
        return `(${this.x.toLocaleString()}, ${this.y.toLocaleString()})`;
    }
};
point.toString()        // => "(1000, 2000)"
point.toLocaleString()  // => "(1,000, 2,000)": note thousands separators
```

> [!info] 交叉引用
> **§11.7 文档的国际化类在实现 `toLocaleString()` 方法时可能很有用。**

##### 6.9.3 The valueOf() Method（p146）

| 要点 | 说明 |
|---|---|
| 与 `toString()` 的关系 | **`valueOf()` 方法与 `toString()` 方法很像，但它在 JS 需要把对象转换成字符串以外的某种原始类型（通常是数字）时被调用** |
| 调用时机 | **如果对象被用在需要原始值的上下文中，JS 会自动调用这个方法** |
| 默认实现 | **默认的 `valueOf()` 方法没什么意思**，**但一些内置类定义了自己的 `valueOf()` 方法** |
| `Date` 类 | **定义 `valueOf()` 把日期转换成数字** —— **这使得 Date 对象可以用 `<` 和 `>` 按时间先后比较** |

```javascript
let point = {
    x: 3,
    y: 4,
    valueOf: function() { return Math.hypot(this.x, this.y); }
};
Number(point)  // => 5: valueOf() is used for conversions to numbers
point > 4      // => true
point > 5      // => false
point < 6      // => true
```

##### 6.9.4 The toJSON() Method（p147）

> [!warning] 重要澄清
> **`Object.prototype` 实际上并没有定义 `toJSON()` 方法** —— **但 `JSON.stringify()` 方法（§6.8）会在任何被要求序列化的对象上寻找 `toJSON()` 方法。**
> **如果这个对象上存在该方法，就调用它，并序列化它的返回值，而不是原始对象。**

| 类 | 做法 |
|---|---|
| **`Date` 类（§11.4）** | **定义了一个 `toJSON()` 方法，返回该日期的一个可序列化的字符串表示** |

```javascript
let point = {
    x: 1,
    y: 2,
    toString: function() { return `(${this.x}, ${this.y})`; },
    toJSON: function() { return this.toString(); }
};
JSON.stringify([point])   // => '["(1, 2)"]'
```

#### 6.10 Extended Object Literal Syntax（p147）

##### 6.10.1 Shorthand Properties（p147）

```javascript
let x = 1, y = 2;
let o = {
    x: x,
    y: y
};
```

```javascript
let x = 1, y = 2;
let o = { x, y };
o.x + o.y  // => 3
```

> [!note] **ES6 及以后**，**你可以去掉冒号和标识符的一份副本**，得到简单得多的代码。

##### 6.10.2 Computed Property Names（p148）

**问题**：有时你需要创建一个带有特定属性的对象，**但该属性的名字不是你可以在源代码里逐字打出的编译时常量** —— **属性名存储在一个变量中，或者是你调用的某个函数的返回值**。

```javascript
const PROPERTY_NAME = "p1";
function computePropertyName() { return "p" + 2; }
let o = {};
o[PROPERTY_NAME] = 1;
o[computePropertyName()] = 2;
```

**ES6 的计算属性（computed properties）**：

```javascript
const PROPERTY_NAME = "p1";
function computePropertyName() { return "p" + 2; }
let p = {
    [PROPERTY_NAME]: 1,
    [computePropertyName()]: 2
};
p.p1 + p.p2 // => 3
```

> [!note] 机制
> **用这个新语法，方括号界定的是一个任意的 JavaScript 表达式。**
> **该表达式被求值，得到的值（必要时转换成字符串）被用作属性名。**

> [!tip] 典型用途
> **当你有一个 JS 代码库，它期望接收带有特定属性集的对象，而这些属性的名字在该库中被定义为常量时，你可能想用计算属性。**
> **你可以硬编码属性名，但那样的话：① 任何地方打错属性名都有出 bug 的风险；② 如果库的新版本改变了所需的属性名，会有版本不匹配的风险。**
> **改用"计算属性语法 + 库定义的属性名常量"，能让你的代码更健壮。**

##### 6.10.3 Symbols as Property Names（p149）

```javascript
const extension = Symbol("my extension symbol");
let o = {
    [extension]: { /* extension data stored in this object */ }
};
o[extension].x = 0; // This won't conflict with other properties of o
```

> [!note] 复述 §3.6 的要点（本书在此重申）
> - **Symbol 是不透明的值。你除了把它们用作属性名之外，不能对它们做任何事。**
> - **但每个 Symbol 都不同于任何其他 Symbol**，**这意味着 Symbol 很适合用来创建唯一的属性名**。
> - **通过调用 `Symbol()` 工厂函数创建一个新的 Symbol**。（**Symbol 是原始值，不是对象，所以 `Symbol()` 不是你用 `new` 调用的构造函数。**）
> - **`Symbol()` 返回的值不等于任何其他 Symbol 或其他值。**
> - **你可以给 `Symbol()` 传一个字符串，当你的 Symbol 被转换成字符串时使用它。但这只是一个调试辅助：用相同字符串参数创建的两个 Symbol 仍然是不同的。**

> [!warning] Symbol 的目的不是安全（必背）
> **Symbol 的目的不是安全性，而是为 JavaScript 对象定义一个安全的扩展机制。**
> **如果你从你无法控制的第三方代码那里得到一个对象，需要给它添加一些你自己的属性，但想确信你的属性不会与该对象上可能已经存在的任何属性冲突，你就可以安全地用 Symbol 作属性名。**
> **这样做的话，你也可以确信第三方代码不会意外地改动你那些符号命名的属性。**
> ⚠️ **（当然，那段第三方代码可以用 `Object.getOwnPropertySymbols()` 发现你在用的 Symbol，然后改动或删除你的属性。这就是为什么 Symbol 不是一种安全机制。）**

##### 6.10.4 Spread Operator（p148）

**ES2018 及以后**，可以在对象字面量内用"展开运算符" `...` 把已有对象的属性复制到一个新对象中：

```javascript
let position = { x: 0, y: 0 };
let dimensions = { width: 100, height: 75 };
let rect = { ...position, ...dimensions };
rect.x + rect.y + rect.width + rect.height // => 175
```

> [!note] 术语澄清（原文重要提示）
> **注意：这个 `...` 语法常被称为展开运算符，但它在任何意义上都不是一个真正的 JavaScript 运算符。**
> **相反，它是一种只在对象字面量内可用的特殊语法。**
> **（三个点在其他 JS 上下文中有其他用途，但对象字面量是唯一让这三个点产生"把一个对象插值进另一个对象"这种效果的上下文。）**

**同名属性的覆盖规则**：

```javascript
let o = { x: 1 };
let p = { x: 0, ...o };
p.x   // => 1: the value from object o overrides the initial value
let q = { ...o, x: 2 };
q.x   // => 2: the value 2 overrides the previous value from o.
```

> [!warning] 两个限制
> 1. **展开运算符只展开对象的自有属性，不展开任何继承来的属性**：
> ```javascript
> let o = Object.create({x: 1}); // o inherits the property x
> let p = { ...o };
> p.x                            // => undefined
> ```
> 2. ⚠️ **性能**：**虽然展开运算符在你的代码里只是三个小点，它对 JS 解释器却可能代表相当大的工作量**。**如果一个对象有 n 个属性，把那些属性展开进另一个对象的过程很可能是一个 O(n) 操作**。**这意味着：如果你发现自己在循环或递归函数中用 `...` 作为一种把数据累积进一个大对象的方式，你可能在写一个低效的 O(n²) 算法，它随着 n 变大而无法很好地扩展。**

##### 6.10.5 Shorthand Methods（p149）

```javascript
let square = {
    area: function() { return this.side * this.side; },
    side: 10
};
square.area() // => 100
```

```javascript
let square = {
    area() { return this.side * this.side; },
    side: 10
};
square.area() // => 100
```

> [!note] 两种形式等价
> **两种代码形式是等价的：都给对象字面量添加一个名为 `area` 的属性，并把该属性的值设置为指定的函数。**
> **简写语法让 `area()` 是一个方法（而不是像 `side` 那样的数据属性）这一点更加清晰。**

**简写方法名可用的形式**：

```javascript
const METHOD_NAME = "m";
const symbol = Symbol();
let weirdMethods = {
    "method With Spaces"(x) { return x + 1; },
    [METHOD_NAME](x) { return x + 2; },
    [symbol](x) { return x + 3; }
};
weirdMethods["method With Spaces"](1)  // => 2
weirdMethods[METHOD_NAME](1)           // => 3
weirdMethods[symbol](1)                // => 4
```

> [!note] 用 Symbol 作方法名并不奇怪
> **为了让一个对象可迭代（以便能用于 `for/of` 循环），你必须定义一个符号名为 `Symbol.iterator` 的方法** —— **第 12 章就有这样的例子。**

##### 6.10.6 Property Getters and Setters（p150）

> [!abstract] 数据属性 vs 访问器属性
> **到目前为止本章讨论的所有对象属性都是数据属性（data properties），有名字和普通值。**
> **JavaScript 还支持访问器属性（accessor properties）**，**它们没有单一的值，而是有一个或两个访问器方法：一个 getter 和/或一个 setter。**

| 时机 | 行为 |
|---|---|
| **查询访问器属性的值** | **JS 调用 getter 方法（不传参数）**。**该方法的返回值成为属性访问表达式的值** |
| **设置访问器属性的值** | **JS 调用 setter 方法，传入赋值右侧的值**。**该方法负责"设置"属性值（在某种意义上）**。**setter 方法的返回值被忽略** |

| 组合 | 属性类型 |
|---|---|
| **同时有 getter 和 setter** | **读/写属性** |
| **只有 getter** | **只读属性** |
| **只有 setter** | **只写属性**（**这是数据属性不可能做到的事情**），**试图读取它总是求值为 `undefined`** |

```javascript
let o = {
    // An ordinary data property
    dataProp: value,
    // An accessor property defined as a pair of functions.
    get accessorProp() { return this.dataProp; },
    set accessorProp(value) { this.dataProp = value; }
};
```

> [!note] 语法要点
> - **访问器属性被定义为一个或两个方法，其名字与属性名相同。**
> - **它们看起来像用 ES6 简写定义的普通方法，只是 getter 和 setter 定义前面加了 `get` 或 `set`**。
> - **（在 ES6 中，定义 getter 和 setter 时也可以使用计算属性名：只需把 `get` 或 `set` 后面的属性名替换为方括号中的表达式。）**
> - ⚠️ **与我们在本节看到的其他 ES6 扩展不同，getter 和 setter 是在 ES5 引入的。**

```javascript
let p = {
    // x and y are regular read-write data properties.
    x: 1.0,
    y: 1.0,
    // r is a read-write accessor property with getter and setter.
    // Don't forget to put a comma after accessor methods.
    get r() { return Math.hypot(this.x, this.y); },
    set r(newvalue) {
        let oldvalue = Math.hypot(this.x, this.y);
        let ratio = newvalue/oldvalue;
        this.x *= ratio;
        this.y *= ratio;
    },
    // theta is a read-only accessor property with getter only.
    get theta() { return Math.atan2(this.y, this.x); }
};
p.r     // => Math.SQRT2
p.theta // => Math.PI / 4
```

> [!note] `this` 的含义
> **注意上例的 getter 和 setter 中对关键字 `this` 的使用。**
> **JavaScript 把这些函数作为它们所定义的对象的方法来调用**，**这意味着在函数体内，`this` 指向那个 point 对象 `p`**。**所以 `r` 属性的 getter 方法可以把 x 和 y 属性引用为 `this.x` 和 `this.y`**。（方法和 `this` 关键字详见 §8.2.2。）

**访问器属性也会被继承**：

```javascript
let q = Object.create(p); // A new object that inherits getters and setters
q.x = 3; q.y = 4;         // Create q's own data properties
q.r                       // => 5: the inherited accessor properties work
q.theta                   // => Math.atan2(4, 3)
```

**两个进阶用途**：

```javascript
// This object generates strictly increasing serial numbers
const serialnum = {
    // This data property holds the next serial number.
    // The _ in the property name hints that it is for internal use only.
    _n: 0,
    // Return the current value and increment it
    get next() { return this._n++; },
    // Set a new value of n, but only if it is larger than current
    set next(n) {
        if (n > this._n) this._n = n;
        else throw new Error("serial number can only be set to a larger value");
    }
};
serialnum.next = 10;    // Set the starting serial number
serialnum.next          // => 10
serialnum.next          // => 11: different value each time we get next
```

```javascript
// This object has accessor properties that return random numbers.
// The expression "random.octet", for example, yields a random number
// between 0 and 255 each time it is evaluated.
const random = {
    get octet() { return Math.floor(Math.random()*256); },
    get uint16() { return Math.floor(Math.random()*65536); },
    get int16() { return Math.floor(Math.random()*65536)-32768; }
};
```

> [!note] 使用访问器属性的理由（原文归纳）
> 1. **用访问器属性定义一个 API，为同一份数据提供两种表示**（上例：笛卡尔坐标 ↔ 极坐标）；
> 2. **对属性写入做健全性检查（sanity checking）**（serialnum 例子）；
> 3. **每次读取属性时返回不同的值**（random 例子）。

#### 6.11 Summary（p153）

> [!question] 第 6 章关键要点（原文五条）
> 1. **基本对象术语**，**包括 `enumerable` 和 `own property` 等术语的含义**。
> 2. **对象字面量语法**，**包括 ES6 及以后的许多新特性**。
> 3. **如何读取、写入、删除、枚举对象的属性，以及检查属性是否存在**。
> 4. **JavaScript 中基于**原型**的继承如何工作，以及如何用 `Object.create()` 创建一个继承自另一个对象的对象**。
> 5. **如何用 `Object.assign()` 把一个对象的属性复制到另一个对象**。
>
> **所有不是原始值的 JavaScript 值都是对象。这包括数组和函数，它们是接下来两章的主题。**

---

### 第 7 章 Arrays（p155）

> [!abstract] 数组的本质特征（本章开篇的定义，必背）
> **数组是一个有序的值的集合。每个值称为一个元素（element），每个元素在数组中有一个数字位置，称为它的索引（index）。**

| 特性 | 说明 |
|---|---|
| **无类型（untyped）** | **数组元素可以是任何类型，同一个数组的不同元素可以是不同的类型**。**数组元素甚至可以是对象或其他数组**，这让你能创建复杂的数据结构（对象数组、数组的数组） |
| **零基 + 32 位索引** | **第一个元素的索引是 0**；**最高可能的索引是 `4294967294`（$2^{32}-2$）** → **最大数组大小为 `4,294,967,295` 个元素** |
| **动态** | **数组按需增长或收缩**；**创建数组时无需声明固定大小，大小改变时也无需重新分配** |
| **稀疏（sparse）** | **JS 数组可以是稀疏的：元素不必有连续的索引，可以有空隙** |
| **`length` 属性** | **每个 JS 数组都有一个 `length` 属性**。**对非稀疏数组，该属性指定数组中元素的个数**；**对稀疏数组，`length` 大于任何元素的最高索引** |
| **本质是特殊的对象** | **JS 数组是 JS 对象的一种专门形式，数组索引实际上不过是碰巧是整数的属性名**。⚠️ **实现通常会对数组做优化，使得访问数字索引的数组元素通常比访问普通对象属性明显快得多** |
| **继承** | **数组从 `Array.prototype` 继承属性，后者定义了丰富的数组操作方法**（§7.8）。**这些方法大多是通用的（generic）**，**意味着它们不仅对真正的数组正确工作，对任何"类数组对象"也正确工作**（§7.9） |
| **字符串像数组** | **JS 字符串的行为像字符数组**（§7.10） |

> [!info] 交叉引用
> **ES6 引入了一组新的数组类，统称为"typed arrays（定型数组）"**。**与常规 JS 数组不同，定型数组有固定的长度和固定的数值元素类型**。**它们提供高性能和二进制数据的字节级访问**，见 §11.2。

#### 7.1 Creating Arrays（p156）

**四种（五小类）创建方式**：**数组字面量**、**可迭代对象上的 `...` 展开运算符**、**`Array()` 构造函数**、**`Array.of()` 和 `Array.from()` 工厂方法**。

##### 7.1.1 Array Literals（p156）

```javascript
let empty = [];                 // An array with no elements
let primes = [2, 3, 5, 7, 11];  // An array with 5 numeric elements
let misc = [ 1.1, true, "a", ]; // 3 elements of various types + trailing comma
```

| 要点 | 说明 |
|---|---|
| **值不必是常量** | **可以是任意表达式**：`let table = [base, base+1, base+2, base+3];` |
| **可嵌套** | **数组字面量可以包含对象字面量或其他数组字面量**：`let b = [[1, {x: 1, y: 2}], [2, {x: 3, y: 4}]];` |
| **稀疏** | **如果数组字面量包含连续的多个逗号，中间没有值，该数组就是稀疏的**（§7.3）。**被省略值的数组元素并不存在，但如果你查询它们，看起来是 `undefined`** |

```javascript
let count = [1,,3]; // Elements at indexes 0 and 2. No element at index 1
let undefs = [,,];  // An array with no elements but a length of 2
```

> [!warning] 尾随逗号
> **数组字面量语法允许一个可选的尾随逗号，所以 `[,,]` 的长度是 2，不是 3。**

##### 7.1.2 The Spread Operator（p157）

```javascript
let a = [1, 2, 3];
let b = [0, ...a, 4];  // b == [0, 1, 2, 3, 4]
```

> [!note] 机制 + 术语澄清
> **三个点把数组 `a` "展开"，使它的元素成为正在被创建的数组字面量内的元素**。**就好像 `...a` 被替换成了数组 `a` 的元素，作为包围它的数组字面量的一部分被逐字列出。**
> ⚠️ **（注意，虽然我们称这三个点为展开运算符，但这不是一个真正的运算符，因为它只能用在数组字面量中，以及（本书后面会看到的）函数调用中。）**

**三个用途**：

```javascript
let original = [1,2,3];
let copy = [...original];
copy[0] = 0;  // Modifying the copy does not change the original
original[0]   // => 1
```

```javascript
let digits = [..."0123456789ABCDEF"];
digits // => ["0","1","2","3","4","5","6","7","8","9","A","B","C","D","E","F"]
```

```javascript
let letters = [..."hello world"];
[...new Set(letters)]  // => ["h","e","l","o"," ","w","r","d"]
```

| 用途 | 说明 |
|---|---|
| **创建（浅）副本** | 修改副本不改变原数组 |
| **字符串 → 单字符数组** | **字符串是可迭代的** |
| **数组去重** | **Set 对象（§11.1.1）是可迭代的** → **把数组转成 Set，再用展开运算符立刻把 Set 转回数组** |

> [!note] 展开运算符可用于任何可迭代对象
> **（可迭代对象就是 `for/of` 循环所迭代的东西；我们首次见到它们是在 §5.4.4，第 12 章会讲更多。）**

##### 7.1.3 The Array() Constructor（p157）

| 调用方式 | 结果 |
|---|---|
| **无实参** | `let a = new Array();` —— **创建一个没有元素的空数组，等价于数组字面量 `[]`** |
| **单个数字实参（指定长度）** | `let a = new Array(10);` —— **创建一个具有指定长度的数组**。**当你提前知道需要多少元素时，可用这种形式预分配数组**。<br>⚠️ **注意：数组中没有存储任何值，连数组索引属性 "0"、"1" 等都根本没有为该数组定义** |
| **显式指定两个或更多数组元素，或单个非数字元素** | `let a = new Array(5, 4, 3, 2, 1, "testing, testing");` —— **构造函数实参成为新数组的元素** |

> [!tip] 作者建议
> **使用数组字面量几乎总是比这样用 `Array()` 构造函数更简单。**

##### 7.1.4 Array.of()（p158）

> [!note] 解决什么问题
> **`Array()` 构造函数用一个数字实参调用时，把该实参当作数组长度；但用多于一个数字实参调用时，把那些实参当作要创建的数组的元素。**
> ⚠️ **这意味着 `Array()` 构造函数不能被用来创建只有一个数字元素的数组。**
> **ES6 的 `Array.of()` 函数解决了这个问题：它是一个工厂方法，用它的实参值（无论有多少个）作为数组元素，创建并返回一个新数组。**

```javascript
Array.of()        // => []; returns empty array with no arguments
Array.of(10)      // => [10]; can create arrays with a single numeric argument
Array.of(1,2,3)   // => [1, 2, 3]
```

##### 7.1.5 Array.from()（p158）

> [!note] ES6 引入的另一个数组工厂方法。**它期望一个可迭代或类数组对象作为第一个实参，并返回一个包含该对象元素的新数组。**

```javascript
let copy = Array.from(original);
```

| 要点 | 说明 |
|---|---|
| 与展开运算符的关系 | **用可迭代实参时，`Array.from(iterable)` 的工作方式与展开运算符 `[...iterable]` 相同** |
| **复制数组** | **也是制作数组副本的简单方式** |
| ⭐ **类数组 → 真数组** | **`Array.from()` 之所以重要，是因为它定义了一种把类数组对象变成真数组副本的方式**。**类数组对象是具有数字 `length` 属性、且值存储在名字碰巧是整数的属性中的非数组对象**。**在客户端 JS 中，一些 Web 浏览器方法的返回值是类数组的，先把它们转换成真数组会更容易处理** |
| **可选第二个实参** | **如果传一个函数作为第二个实参，那么在构建新数组时，来自源对象的每个元素都会被传给你指定的函数，函数的返回值会被存进数组而不是原始值**。<br>**（这很像本章后面会介绍的 `map()` 方法，但在构建数组的同时执行映射，比先构建数组再把它映射成另一个新数组更高效。）** |

```javascript
let truearray = Array.from(arraylike);
```

#### 7.2 Reading and Writing Array Elements（p159）

```javascript
let a = ["world"];     // Start with a one-element array
let value = a[0];      // Read element 0
a[1] = 3.14;           // Write element 1
let i = 2;
a[i] = 3;              // Write element 2
a[i + 1] = "hello";    // Write element 3
a[a[i]] = a[0];        // Read elements 0 and 2, write element 3
```

> [!note] 数组的特殊之处
> **当你使用小于 $2^{32}-1$ 的非负整数作为属性名时，数组会自动为你维护 `length` 属性的值。**
> 上例：我们创建了只有一个元素的数组 `a`，然后在索引 1、2、3 处赋值，**数组的 `length` 属性随着我们的操作而变化** → `a.length // => 4`

**索引即属性名（核心机制）**：

> [!note] 记住数组是一种专门的对象
> **用于访问数组元素的方括号，其工作方式与用于访问对象属性的方括号完全一样。**
> **JavaScript 把你指定的数字数组索引转换成字符串 —— 索引 1 变成字符串 `"1"` —— 然后用那个字符串作为属性名。**
> **把索引从数字转换成字符串并没有什么特别之处：对普通对象你也可以这么做：**
> ```javascript
> let o = {};    // Create a plain object
> o[1] = "one";  // Index it with an integer
> o["1"]         // => "one"; numeric and string property names are the same
> ```

> [!warning] 索引 vs 属性名（清晰区分很重要）
> **清楚地分辨"数组索引"和"对象属性名"是有帮助的：**
> - **所有索引都是属性名**，**但只有介于 0 和 $2^{32}-2$ 之间的整数属性名才是索引**。
> - **所有数组都是对象，你可以在它们上面创建任何名字的属性**。
> - **但如果你使用的是作为数组索引的属性，数组就有"按需更新其 `length` 属性"的特殊行为。**

```javascript
a[-1.23] = true;  // This creates a property named "-1.23"
a["1000"] = 0;    // This the 1001st element of the array
a[1.000] = 1;     // Array index 1. Same as a[1] = 1;
```

| 索引形式 | 结果 |
|---|---|
| **负数或不是整数的数字** | **数字被转换成字符串，该字符串被用作属性名**。**由于该名字不是非负整数，它被当作普通的对象属性，而不是数组索引** |
| **碰巧是非负整数的字符串** | **表现为数组索引，而不是对象属性** |
| **与某个整数相同的浮点数** | **同样表现为数组索引** |

> [!warning] 没有"越界"错误
> **数组索引只是一种特殊类型的对象属性名，这意味着 JavaScript 数组没有"越界（out of bounds）"错误的概念。**
> **当你试图查询任何对象的不存在的属性时，你不会得到错误，只会得到 `undefined`。这对数组和对对象一样成立：**
> ```javascript
> let a = [true, false]; // This array has elements at indexes 0 and 1
> a[2]                   // => undefined; no element at this index.
> a[-1]                  // => undefined; no property with this name.
> ```

#### 7.3 Sparse Arrays（p160）

> [!note] 定义
> **稀疏数组是元素索引不从 0 开始连续的数组**。**通常，`length` 属性指定数组中元素的个数**。**如果数组是稀疏的，`length` 属性的值大于元素的个数。**
> **稀疏数组可以用 `Array()` 构造函数创建，也可以简单地通过给一个大于当前数组长度的索引赋值来创建。**

```javascript
let a = new Array(5); // No elements, but a.length is 5.
a = [];               // Create an array with no elements and length = 0.
a[1000] = 0;          // Assignment adds one element but sets length to 1001.
```

| 要点 | 说明 |
|---|---|
| 另一种造成稀疏的方式 | **后面会看到，也可以用 `delete` 运算符使数组变稀疏** |
| ⚠️ **性能** | **足够稀疏的数组通常以比稠密数组更慢、更省内存的方式实现**，**在这样的数组中查找元素所花的时间大约与查找普通对象属性的时间相当** |
| **字面量省略值** | **当你在数组字面量中省略一个值时（用重复逗号，如 `[1,,3]`），结果数组是稀疏的，被省略的元素根本不存在** |

```javascript
let a1 = [,];           // This array has no elements and length 1
let a2 = [undefined];   // This array has one undefined element
0 in a1                 // => false: a1 has no element with index 0
0 in a2                 // => true: a2 has the undefined value at index 0
```

> [!warning] 关键区分：`[,]` vs `[undefined]`（必背）
> **`[,]` 得到的数组没有元素、长度为 1；`[undefined]` 得到的数组有一个 `undefined` 元素。**
> **`0 in a1` 为 `false`（索引 0 处没有元素），`0 in a2` 为 `true`（索引 0 处的值是 `undefined`）。**

> [!note] 实践态度（原文）
> **理解稀疏数组是理解 JS 数组真正本质的重要部分。**
> **但实践中，你将使用的大多数 JS 数组都不是稀疏的。而且，如果你确实必须处理一个稀疏数组，你的代码大概会像对待一个带 `undefined` 元素的非稀疏数组那样对待它。**

#### 7.4 Array Length（p161）

> [!note] 正是 `length` 属性使数组不同于普通 JS 对象
> **对于稠密数组（非稀疏），`length` 属性指定数组中元素的个数。它的值比数组中的最高索引大 1：**
> ```javascript
> [].length             // => 0: the array has no elements
> ["a","b","c"].length  // => 3: highest index is 2, length is 3
> ```

> [!note] 稀疏数组时的不变量（invariant）
> **当数组稀疏时，`length` 属性大于元素的个数，我们只能说：`length` 保证大于数组中每个元素的索引。**
> **换句话说，一个数组（无论稀疏与否）永远不会有索引大于或等于其 `length` 的元素。**

**为了维护这个不变量，数组有两个特殊行为**：

| # | 行为 |
|---|---|
| **1** | **如果你给一个索引 `i` 大于或等于数组当前 `length` 的数组元素赋值，`length` 属性的值被设为 `i+1`** |
| **2** | **如果你把 `length` 属性设置为一个小于其当前值的非负整数 `n`，那么任何索引大于或等于 `n` 的数组元素都会从数组中被删除** |

```javascript
a = [1,2,3,4,5];     // Start with a 5-element array.
a.length = 3;        // a is now [1,2,3].
a.length = 0;        // Delete all elements.  a is [].
a.length = 5;        // Length is 5, but no elements, like new Array(5)
```

> [!warning] 设为更大的值
> **你也可以把数组的 `length` 属性设置为大于其当前值的值。**
> **这样做并不会真的向数组添加任何新元素；它只是在数组末尾创建一个稀疏区域。**

#### 7.5 Adding and Deleting Array Elements（p161）

**添加元素的三种方式**：

```javascript
let a = [];      // Start with an empty array.
a[0] = "zero";   // And add elements to it.
a[1] = "one";
```

```javascript
let a = [];           // Start with an empty array
a.push("zero");       // Add a value at the end.  a = ["zero"]
a.push("one", "two"); // Add two more values.  a = ["zero", "one", "two"]
```

| 方法 | 行为 |
|---|---|
| **`push()`** | **在数组末尾添加一个或多个值**。**推入一个值到数组 `a` 等同于把该值赋给 `a[a.length]`** |
| **`unshift()`**（§7.8） | **在数组开头插入一个值，把已有的数组元素移到更高的索引** |
| **`pop()`** | **与 `push()` 相反：移除数组的最后一个元素并返回它，把数组长度减 1** |
| **`shift()`** | **移除并返回数组的第一个元素，把长度减 1，并把所有元素下移一个索引** |
| **`splice()`**（§7.8） | **插入、删除或替换数组元素的通用方法**。**它会改变 `length` 属性，并按需把数组元素移向更高或更低的索引** |

**删除元素**：

```javascript
let a = [1,2,3];
delete a[2];   // a now has no element at index 2
2 in a         // => false: no array index 2 is defined
a.length       // => 3: delete does not affect array length
```

> [!warning] `delete` 的后果（微妙差异）
> **删除一个数组元素类似于（但与"给该元素赋 `undefined`"有微妙差别）。**
> **注意：对数组元素使用 `delete` 不改变 `length` 属性，也不会把更高索引的元素下移来填补被删除属性留下的空隙。**
> **如果你从数组中删除一个元素，该数组就变成稀疏的。**

> [!note] 另两种删除方式
> 1. **如上所见，也可以通过把 `length` 属性设置为新的期望长度来从数组末尾移除元素**。
> 2. **`splice()`** 是通用方法。

#### 7.6 Iterating Arrays（p162）

**四种方式**：

**① `for/of`（ES6 起，最简单）**：

```javascript
let letters = [..."Hello world"];  // An array of letters
let string = "";
for(let letter of letters) {
    string += letter;
}
string  // => "Hello world"; we reassembled the original text
```

> [!note] 内置数组迭代器
> **`for/of` 循环使用的内置数组迭代器以升序返回数组的元素。**
> ⚠️ **它对稀疏数组没有特殊行为，只是对任何不存在的数组元素返回 `undefined`。**

**需要索引时 —— 用 `entries()` + 解构**：

```javascript
let everyother = "";
for(let [index, letter] of letters.entries()) {
    if (index % 2 === 0) everyother += letter;  // letters at even indexes
}
everyother  // => "Hlowrd"
```

**② `forEach()`（函数式方法）**：

```javascript
let uppercase = "";
letters.forEach(letter => {  // Note arrow function syntax here
    uppercase += letter.toUpperCase();
});
uppercase  // => "HELLO WORLD"
```

| 要点 | 说明 |
|---|---|
| 本质 | **这不是一种新形式的 `for` 循环，而是一个数组方法，提供一种函数式的数组迭代方式**。**你给数组的 `forEach()` 方法传一个函数，`forEach()` 对你的函数在数组的每个元素上调用一次** |
| 顺序 | **`forEach()` 按顺序迭代数组** |
| 第二个实参 | **它实际上会把数组索引作为第二个实参传给你的函数，这偶尔有用** |
| ⭐ **与 `for/of` 的关键差异** | **与 `for/of` 循环不同，`forEach()` 感知稀疏数组，不会为不存在的元素调用你的函数** |

**③ 老式 `for` 循环（§5.4.3）**：

```javascript
let vowels = "";
for(let i = 0; i < letters.length; i++) { // For each index in the array
    let letter = letters[i];              // Get the element at that index
    if (/[aeiou]/.test(letter)) {         // Use a regular expression test
        vowels += letter;                 // If it is a vowel, remember it
    }
}
vowels  // => "eoo"
```

```javascript
// Save the array length into a local variable
for(let i = 0, len = letters.length; i < len; i++) {
    // loop body remains the same
}
// Iterate backwards from the end of the array to the start
for(let i = letters.length-1; i >= 0; i--) {
    // loop body remains the same
}
```

> [!note] 性能惯用法（作者态度保留）
> **在嵌套循环中，或其他性能关键的上下文中，你有时会看到这种基本的数组迭代循环被写成"数组长度只查找一次，而不是每次迭代都查找"。**
> **下面两种 `for` 循环形式都是惯用的，尽管不特别常见**；⚠️ **而且有了现代 JS 解释器，它们是否有任何性能影响完全不清楚。**

> [!warning] 稀疏/含 `undefined` 数组的处理
> **这些例子假设数组是稠密的、且所有元素都包含有效数据。**
> **如果不是这样，你应该在使用数组元素之前先测试它们。如果你想跳过 `undefined` 和不存在的元素，可以这样写：**
> ```javascript
> for(let i = 0; i < a.length; i++) {
>     if (a[i] === undefined) continue; // Skip undefined + nonexistent elements
>     // loop body here
> }
> ```

#### 7.7 Multidimensional Arrays（p164）

> [!note] 不支持真正的多维数组
> **JavaScript 不支持真正的多维数组，但你可以用数组的数组来近似它们。**
> **要访问数组之数组中的值，只需把 `[]` 运算符用两次**。**例如，假设变量 `matrix` 是数字数组的数组，`matrix[x]` 中的每个元素都是一个数字数组，要访问这个数组中的某个特定数字，你会写 `matrix[x][y]`。**

```javascript
// Create a multidimensional array
let table = new Array(10);               // 10 rows of the table
for(let i = 0; i < table.length; i++) {
    table[i] = new Array(10);            // Each row has 10 columns
}
// Initialize the array
for(let row = 0; row < table.length; row++) {
    for(let col = 0; col < table[row].length; col++) {
        table[row][col] = row*col;
    }
}
// Use the multidimensional array to compute 5*7
table[5][7]  // => 35
```

#### 7.8 Array Methods（p165）

> [!abstract] 本章的核心：Array 类定义的方法才是最强大的
> **前面几节关注的是处理数组的基本 JS 语法。一般而言，真正强大的是 Array 类定义的方法。**
>
> ⚠️ **阅读这些方法时，请记住：有些方法修改调用它们的数组，有些则让数组保持不变。**
> **不少方法返回一个数组：有时这是一个新数组，原数组不变；有时一个方法会就地修改数组，并返回对修改后的数组的引用。**

**四大方法组**：

| 组别 | 用途 |
|---|---|
| **Iterator methods（迭代器方法）** | **遍历数组元素，通常在你指定的每个元素上调用一个函数** |
| **Stack and queue methods（栈和队列方法）** | **在数组的开头和结尾添加和移除数组元素** |
| **Subarray methods（子数组方法）** | **提取、删除、插入、填充和复制较大数组的连续区域** |
| **Searching and sorting methods（搜索和排序方法）** | **在数组中定位元素，以及对数组元素排序** |

（后面还会覆盖 **Array 类的静态方法**，以及**少数用于拼接数组和把数组转换成字符串的杂项方法**。）

##### 7.8.1 Array Iterator Methods（p165）

**方法组的通用约定（先读这段，能省很多事）**：

| # | 约定 |
|---|---|
| 1 | **所有这些方法都接受一个函数作为它们的第一个实参，并对数组的每个元素（或某些元素）调用该函数一次** |
| 2 | **如果数组是稀疏的，你传的函数不会被对不存在的元素调用** |
| 3 | **大多数情况下，你提供的函数被调用时带三个实参：数组元素的值、数组元素的索引、数组本身**。**通常你只需要第一个实参值，可以忽略第二和第三个** |
| 4 | **后面各小节描述的大多数迭代器方法都接受一个可选的第二个实参**。**如果指定了，你传的函数就会像该第二个实参的方法一样被调用** —— **也就是说，你传的第二个实参成为你作为第一个实参传的函数内部 `this` 关键字的值** |
| 5 | **你传的函数的返回值通常很重要，但不同的方法以不同的方式处理返回值** |
| 6 | ⭐ **这里描述的方法没有一个会修改调用它们的数组**（**当然，你传的函数可以修改数组**） |
| 7 | **每个函数都以一个函数作为第一个实参被调用，而把那个函数内联定义为方法调用表达式的一部分（而不是使用在别处定义的已有函数）是非常常见的**。**箭头函数语法（§8.1.3）与这些方法配合得特别好** |

**`forEach()`**：

```javascript
let data = [1,2,3,4,5], sum = 0;
// Compute the sum of the elements of the array
data.forEach(value => { sum += value; });          // sum == 15
// Now increment each array element
data.forEach(function(v, i, a) { a[i] = v + 1; }); // data == [2,3,4,5,6]
```

| 要点 | 说明 |
|---|---|
| 实参 | **`forEach()` 用三个实参调用你的函数：数组元素的值、数组元素的索引、数组本身**。**如果你只关心元素的值，可以写一个只有一个参数的函数 —— 额外的实参会被忽略** |
| ⚠️ **无法提前终止** | **`forEach()` 没有提供在所有元素都被传给函数之前终止迭代的方式。也就是说，没有与常规 `for` 循环可用的 `break` 语句等价的东西** |

**`map()`**：

```javascript
let a = [1, 2, 3];
a.map(x => x*x)   // => [1, 4, 9]: the function takes input x and returns x*x
```

| 要点 | 说明 |
|---|---|
| 行为 | **`map()` 方法把调用它的数组的每个元素传给你指定的函数，并返回一个包含你的函数返回值的数组** |
| 与 `forEach()` 的差异 | **你传给 `map()` 的函数被调用的方式与传给 `forEach()` 的函数相同；但对 `map()` 方法，你传的函数应该返回一个值** |
| ⭐ 返回值 | **`map()` 返回一个新数组：它不修改调用它的数组** |
| ⚠️ 稀疏 | **如果那个数组是稀疏的，你的函数不会被对缺失的元素调用，但返回的数组会像原数组一样是稀疏的：它会有相同的长度和相同的缺失元素** |

**`filter()`**：

```javascript
let a = [5, 4, 3, 2, 1];
a.filter(x => x < 3)         // => [2, 1]; values less than 3
a.filter((x,i) => i%2 === 0) // => [5, 3, 1]; every other value
```

| 要点 | 说明 |
|---|---|
| 行为 | **`filter()` 方法返回一个数组，其中包含调用它的数组的元素的子集** |
| predicate | **你传给它的函数应该是一个谓词（predicate）：一个返回 `true` 或 `false` 的函数**。**该谓词的调用方式与 `forEach()` 和 `map()` 相同**。**如果返回值是 `true`（或能转换成 `true` 的值），那么传给谓词的元素就是该子集的成员，并被添加到将成为返回值的数组中** |
| ⭐ **稀疏处理** | **`filter()` 会跳过稀疏数组中的缺失元素，且其返回值总是稠密的** |

```javascript
let dense = sparse.filter(() => true);                     // 填补稀疏数组的空隙
a = a.filter(x => x !== undefined && x !== null);          // 填补空隙并移除 undefined 和 null 元素
```

**`find()` 和 `findIndex()`**：

```javascript
let a = [1,2,3,4,5];
a.findIndex(x => x === 3)  // => 2; the value 3 appears at index 2
a.findIndex(x => x < 0)    // => -1; no negative numbers in the array
a.find(x => x % 5 === 0)   // => 5: this is a multiple of 5
a.find(x => x % 7 === 0)   // => undefined: no multiples of 7 in the array
```

| 要点 | 说明 |
|---|---|
| 与 `filter()` 的相同点 | **它们都遍历数组，寻找你的谓词函数返回 truthy 值的元素** |
| ⭐ **与 `filter()` 的不同点** | **这两个方法在谓词第一次找到元素时就停止迭代** |
| 返回值 | **`find()` 返回匹配的元素；`findIndex()` 返回匹配元素的索引** |
| 找不到时 | **`find()` 返回 `undefined`；`findIndex()` 返回 `-1`** |

**`every()` 和 `some()`**：

```javascript
let a = [1,2,3,4,5];
a.every(x => x < 10)      // => true: all values are < 10.
a.every(x => x % 2 === 0) // => false: not all values are even.
```

| 方法 | 语义 | 类比 |
|---|---|---|
| **`every()`** | **当且仅当你的谓词函数对数组中的所有元素都返回 `true` 时才返回 `true`** | **数学上的"全称量词" $\forall$（for all）** |
| **`some()`** | **只要数组中存在至少一个元素使谓词返回 `true`，就返回 `true`；当且仅当谓词对数组的所有元素都返回 `false` 时才返回 `false`** | **数学上的"存在量词" $\exists$（there exists）** |

```javascript
let a = [1,2,3,4,5];
a.some(x => x%2===0)  // => true; a has some even numbers.
```

```javascript
a.some(isNaN)         // => false; a has no non-numbers.
```

> [!warning] 短路 + 数学约定（两个易错点）
> 1. **`every()` 和 `some()` 一旦知道该返回什么值就停止迭代数组元素**。**`some()` 在你的谓词第一次返回 `true` 时就返回 `true`，只有当你的谓词总是返回 `false` 时才遍历整个数组**。**`every()` 正好相反：它在谓词第一次返回 `false` 时就返回 `false`，只有当谓词总是返回 `true` 时才遍历所有元素**。
> 2. ⭐ **按数学约定，对空数组调用时：`every()` 返回 `true`，`some()` 返回 `false`。**

**`reduce()` 和 `reduceRight()`**：

```javascript
let a = [1,2,3,4,5];
a.reduce((x,y) => x+y, 0)          // => 15; the sum of the values
a.reduce((x,y) => x*y, 1)          // => 120; the product of the values
a.reduce((x,y) => (x > y) ? x : y) // => 5; the largest of the values
```

> [!note] 术语
> **`reduce()` 和 `reduceRight()` 方法用你指定的函数组合数组的元素，产生单个值**。**这在函数式编程中是一个常见操作，也叫 "inject" 和 "fold"。**

| 实参 | 说明 |
|---|---|
| **第一个实参** | **执行归约操作的函数**。**这个归约函数的任务是以某种方式把两个值组合或归约成单个值，并返回那个归约后的值**（上例分别是相加、相乘、取较大者） |
| **第二个（可选）实参** | **传给该函数的初始值** |

**归约函数的参数位置（与 `forEach()`/`map()` 不同，必背）**：

| 位置 | 含义 |
|---|---|
| **第 1 个实参** | **到目前为止的归约累积结果**。**第一次调用该函数时，这个第一个实参就是你作为 `reduce()` 第二个实参传的初始值**；**后续调用时，它是该函数上一次调用返回的值** |
| 第 2 个实参 | 熟悉的**值** |
| 第 3 个实参 | 熟悉的**索引** |
| 第 4 个实参 | 熟悉的**数组本身** |

**上例的实际推导**：归约函数**第一次以实参 0 和 1 被调用** → 相加返回 1 → **再用 1 和 2 调用**返回 3 → 然后 `3+3=6` → `6+4=10` → 最后 `10+5=15`。**这个最终值 15 成为 `reduce()` 的返回值。**

> [!warning] 省略初始值的情况
> **如果像上例第三次调用 `reduce()` 那样只传一个实参（不指定初始值），它会用数组的第一个元素作为初始值。**
> **这意味着归约函数的第一次调用将以数组的第一和第二个元素作为其第一和第二个实参。**（在求和与求积的例子中，我们可以省略初始值实参。）
>
> | 情形 | 行为 |
> |---|---|
> | **在空数组上调用 `reduce()` 且不传初始值实参** | **导致 `TypeError`** |
> | **只有一个值**（单元素数组 + 无初始值，或空数组 + 有初始值） | **直接返回那个值，根本不调用归约函数** |

```javascript
// Compute 2^(3^4).  Exponentiation has right-to-left precedence
let a = [2, 3, 4];
a.reduceRight((acc,val) => Math.pow(val,acc)) // => 2.4178516392292583e+24
```

> [!note] `reduceRight()` 与 `bind()`
> - **`reduceRight()` 的工作方式与 `reduce()` 完全一样，只是它从最高索引到最低（从右到左）处理数组**，而不是从最低到最高。**当归约操作具有右结合性时你可能想这么做。**
> - ⚠️ **`reduce()` 和 `reduceRight()` 都不接受"指定归约函数在哪个 `this` 值上被调用"的可选实参 —— 那个位置被可选的初始值实参占据了。如果需要让归约函数作为某个特定对象的方法被调用，见 `Function.bind()` 方法（§8.7.5）。**

> [!tip] 作者的务实建议
> **展示的例子为了简单起见都是数字，但 `reduce()` 和 `reduceRight()` 并不只用于数学计算。任何能把两个值（比如两个对象）组合成同类型的一个值的函数都可以用作归约函数。**
> **但另一方面，用数组归约表达的算法可能很快变得复杂难懂，你可能会发现：用常规循环结构处理数组，代码更易读、易写、易推理。**

##### 7.8.2 Flattening arrays with flat() and flatMap()（p169）

**ES2019** 引入。

```javascript
[1, [2, 3]].flat()    // => [1, 2, 3]
[1, [2, [3]]].flat()  // => [1, 2, [3]]
```

| 要点 | 说明 |
|---|---|
| 行为 | **`flat()` 方法创建并返回一个新数组**，**其中包含与调用它的数组相同的元素，只是任何本身是数组的元素被"展平"进返回的数组** |
| **默认深度** | **不带实参调用时，`flat()` 展平一层嵌套**。**原数组中本身是数组的元素被展平，但那些数组中的数组元素不会被展平** |
| **指定深度** | **如果想展平更多层，给 `flat()` 传一个数字** |

```javascript
let a = [1, [2, [3, [4]]]];
a.flat(1)   // => [1, 2, [3, [4]]]
a.flat(2)   // => [1, 2, 3, [4]]
a.flat(3)   // => [1, 2, 3, 4]
a.flat(4)   // => [1, 2, 3, 4]
```

**`flatMap()`**：

```javascript
let phrases = ["hello world", "the definitive guide"];
let words = phrases.flatMap(phrase => phrase.split(" "));
words // => ["hello", "world", "the", "definitive", "guide"];
```

| 要点 | 说明 |
|---|---|
| 关系 | **`flatMap()` 的工作方式与 `map()` 方法完全一样，只是返回的数组会自动展平，就像传给了 `flat()` 一样**。**即：调用 `a.flatMap(f)` 等同于（但比）`a.map(f).flat()`（更高效）** |
| 心智模型 | **可以把 `flatMap()` 看作 `map()` 的推广，它允许输入数组的每个元素映射到输出数组的任意数量的元素** |
| ⭐ 特殊能力 | **`flatMap()` 允许你把输入元素映射到一个空数组，这在输出数组中展平成"什么都没有"** |

```javascript
// Map non-negative numbers to their square roots
[-2, -1, 1, 2].flatMap(x => x < 0 ? [] : Math.sqrt(x)) // => [1, 2**0.5]
```

##### 7.8.3 Adding arrays with concat()（p170）

```javascript
let a = [1,2,3];
a.concat(4, 5)          // => [1,2,3,4,5]
a.concat([4,5],[6,7])   // => [1,2,3,4,5,6,7]; arrays are flattened
a.concat(4, [5,[6,7]])  // => [1,2,3,4,5,[6,7]]; but not nested arrays
a                       // => [1,2,3]; the original array is unmodified
```

| 要点 | 说明 |
|---|---|
| 行为 | **`concat()` 创建并返回一个新数组**，包含**调用 `concat()` 的原数组的元素，后跟 `concat()` 的每个实参** |
| **数组实参** | **如果这些实参中有任何一个是数组，那么被拼接的是该数组的元素，而不是数组本身** |
| ⚠️ **不递归** | **`concat()` 不会递归地展平数组的数组** |
| **不修改原数组** | — |

> [!warning] 性能
> **注意 `concat()` 会制作调用它的数组的一个新副本。在很多情况下这是正确的做法，但它是一个昂贵的操作。**
> **如果你发现自己在写 `a = a.concat(x)` 这样的代码，那么你应该考虑用 `push()` 或 `splice()` 就地修改你的数组，而不是创建一个新数组。**

##### 7.8.4 Stacks and Queues with push(), pop(), shift(), and unshift()（p170）

```javascript
let stack = [];       // stack == []
stack.push(1,2);      // stack == [1,2];
stack.pop();          // stack == [1]; returns 2
stack.push(3);        // stack == [1,3]
stack.pop();          // stack == [1]; returns 3
stack.push([4,5]);    // stack == [1,[4,5]]
stack.pop()           // stack == [1]; returns [4,5]
stack.pop();          // stack == []; returns 1
```

| 方法 | 行为 |
|---|---|
| **`push()`** | **在数组末尾追加一个或多个新元素，并返回数组的新长度**。⚠️ **与 `concat()` 不同，`push()` 不会展平数组实参**。**两个方法都就地修改数组** |
| **`pop()`** | **做相反的事：删除数组的最后一个元素，递减数组长度，并返回它移除的值** |
| **`unshift()`** | **在数组开头添加一个或多个元素，把已有的数组元素移到更高的索引以腾出空间，并返回数组的新长度** |
| **`shift()`** | **移除并返回数组的第一个元素，把所有后续元素下移一位以占据数组开头新空出的位置** |

> [!note] 栈与队列
> - **`push()` 和 `pop()` 的组合让你可以用 JS 数组实现一个先进后出（first-in, last-out）的栈。**
> - **你当然可以用 `unshift()` 和 `shift()` 实现栈，但那比用 `push()` 和 `pop()` 效率低，因为每次在数组开头添加或移除元素时都需要把数组元素上移或下移。**
> - **不过，你可以用 `push()` 在数组末尾添加元素、`shift()` 从数组开头移除元素，来实现一个队列数据结构：**

```javascript
let q = [];            // q == []
q.push(1,2);           // q == [1,2]
q.shift();             // q == [2]; returns 1
q.push(3)              // q == [2, 3]
q.shift()              // q == [3]; returns 2
q.shift()              // q == []; returns 3
```

**展平地 push**：

```javascript
a.push(...values);
```

> [!note] **`push()` 方法不会展平你传给它的数组，但如果你想把一个数组的所有元素推入另一个数组，可以用展开运算符（§8.3.4）显式地展平它。**

> [!warning] `unshift()` 的一个反直觉特性
> **给 `unshift()` 传多个实参时，它们是被一次性插入的，这意味着它们在数组中的最终顺序与你一个一个插入时的顺序不同：**
> ```javascript
> let a = [];            // a == []
> a.unshift(1)           // a == [1]
> a.unshift(2)           // a == [2, 1]
> a = [];                // a == []
> a.unshift(1,2)         // a == [1, 2]
> ```

##### 7.8.5 Subarrays with slice(), splice(), fill(), and copyWithin()（p172）

**`slice()`**：

```javascript
let a = [1,2,3,4,5];
a.slice(0,3);    // Returns [1,2,3]
a.slice(3);      // Returns [4,5]
a.slice(1,-1);   // Returns [2,3,4]
a.slice(-3,-2);  // Returns [3]
```

| 要点 | 说明 |
|---|---|
| 实参 | **两个实参指定要返回的切片的开始和结束** |
| **范围** | **返回的数组包含第一个实参指定的元素，以及其后一直到（但不包括）第二个实参指定的元素的所有元素** |
| **只传一个实参** | **返回的数组包含从起始位置到数组末尾的所有元素** |
| **负数** | **如果任一实参为负，它指定相对于数组长度的数组元素**。**例如 `-1` 指定数组中的最后一个元素，`-2` 指定它前面那个** |
| ⭐ **不修改** | **`slice()` 不修改调用它的数组** |

**`splice()`**：

```javascript
let a = [1,2,3,4,5,6,7,8];
a.splice(4)    // => [5,6,7,8]; a is now [1,2,3,4]
a.splice(1,2)  // => [2,3]; a is now [1,4]
a.splice(1,1)  // => [4]; a is now [1]
```

| 要点 | 说明 |
|---|---|
| 定位 | **通用方法，用于从数组中插入或移除元素**。⚠️ **与 `slice()` 和 `concat()` 不同，`splice()` 修改调用它的数组**。**注意 `splice()` 和 `slice()` 名字非常相似，但执行的是截然不同的操作** |
| **第一个实参** | **指定插入和/或删除要从哪个数组位置开始** |
| ⭐ **第二个实参** | **指定应该从数组中删除（spliced out）的元素个数**。⚠️ **（注意这是这两个方法的又一个区别：`slice()` 的第二个实参是结束位置；`splice()` 的第二个实参是长度。）** **如果省略第二个实参，从起始元素到数组末尾的所有数组元素都被移除** |
| **返回值** | **`splice()` 返回一个由被删除元素组成的数组，如果没有元素被删除则返回空数组** |
| 元素重排 | **位于插入或删除点之后的数组元素，其索引会按需增减，以保持与数组其余部分的连续性** |

```javascript
let a = [1,2,3,4,5];
a.splice(2,0,"a","b")  // => []; a is now [1,2,"a","b",3,4,5]
a.splice(2,2,[1,2],3)  // => ["a","b"]; a is now [1,2,[1,2],3,3,4,5]
```

> [!warning] 与 `concat()` 的差异
> **注意：与 `concat()` 不同，`splice()` 插入的是数组本身，而不是那些数组的元素。**

**`fill()`**：

```javascript
let a = new Array(5);   // Start with no elements and length 5
a.fill(0)               // => [0,0,0,0,0]; fill the array with zeros
a.fill(9, 1)            // => [0,9,9,9,9]; fill with 9 starting at index 1
a.fill(8, 2, -1)        // => [0,9,8,8,9]; fill with 8 at indexes 2, 3
```

| 实参 | 说明 |
|---|---|
| **第 1 个** | **要设置数组元素为的值** |
| **第 2 个（可选）** | **起始索引**。**省略则从索引 0 开始填充** |
| **第 3 个（可选）** | **结束索引** —— **数组元素一直到（但不包括）这个索引会被填充**。**省略则从起始索引填充到末尾** |
| 负数 | **可以通过传负数来指定相对于数组末尾的索引，就像 `slice()` 那样** |

> [!note] **`fill()` 会修改调用它的数组，并返回修改后的数组。**

**`copyWithin()`**：

```javascript
let a = [1,2,3,4,5];
a.copyWithin(1)       // => [1,1,2,3,4]: copy array elements up one
a.copyWithin(2, 3, 5) // => [1,1,3,4,4]: copy last 2 elements to index 2
a.copyWithin(0, -2)   // => [4,4,3,4,4]: negative offsets work, too
```

| 实参 | 说明 |
|---|---|
| **第 1 个** | **目标索引 —— 第一个元素将被复制到这里** |
| **第 2 个** | **要被复制的第一个元素的索引**。**省略则用 0** |
| **第 3 个** | **要被复制的元素切片的结束位置**。**省略则用数组长度** |
| 范围 | **从起始索引一直到（但不包括）结束索引的元素会被复制** |
| 负数 | 同 `slice()` |

> [!note] 设计目的
> **`copyWithin()` 旨在成为一个高性能方法，对定型数组（typed arrays，§11.2）特别有用。它模仿了 C 标准库的 `memmove()` 函数。**
> ⚠️ **注意：即使源区域和目标区域有重叠，复制也会正确工作。**
> **`copyWithin()` 就地修改数组并返回修改后的数组，但不会改变数组的长度。**

##### 7.8.6 Array Searching and Sorting Methods（p174）

**`indexOf()` 和 `lastIndexOf()`**：

```javascript
let a = [0,1,2,1,0];
a.indexOf(1)       // => 1: a[1] is 1
a.lastIndexOf(1)   // => 3: a[3] is 1
a.indexOf(3)       // => -1: no element has value 3
```

| 要点 | 说明 |
|---|---|
| 语义 | **在数组中搜索具有指定值的元素，并返回找到的第一个此类元素的索引，或者 `-1`（如果没找到）** |
| 方向 | **`indexOf()` 从头到尾搜索；`lastIndexOf()` 从尾到头搜索** |
| ⭐ **比较方式** | **用与 `===` 运算符等价的方式把它们的实参与数组元素比较**。**如果你的数组包含的是对象而不是原始值，这些方法检查的是两个引用是否都指向完全相同的对象**。**如果你真的想查看对象的内容，试着用 `find()` 方法和你自己的自定义谓词函数** |
| **可选的第二个实参** | **指定从哪个数组索引开始搜索**。**省略时 `indexOf()` 从头开始、`lastIndexOf()` 从末尾开始**。**第二个实参允许负值，并被当作相对于数组末尾的偏移量，就像 `slice()` 方法那样：例如 `-1` 指定数组的最后一个元素** |

```javascript
// Find all occurrences of a value x in an array a and return an array
// of matching indexes
function findall(a, x) {
    let results = [],            // The array of indexes we'll return
        len = a.length,          // The length of the array to be searched
        pos = 0;                 // The position to search from
    while(pos < len) {           // While more elements to search...
        pos = a.indexOf(x, pos); // Search
        if (pos === -1) break;   // If nothing found, we're done.
        results.push(pos);       // Otherwise, store index in array
        pos = pos + 1;           // And start next search at next element
    }
    return results;              // Return array of indexes
}
```

> [!warning] 字符串版本的差异
> **注意：字符串也有 `indexOf()` 和 `lastIndexOf()` 方法，工作方式和这些数组方法一样，只是第二个实参为负时被当作 0。**

**`includes()`（ES2016）**：

```javascript
let a = [1,true,3,NaN];
a.includes(true)            // => true
a.includes(2)               // => false
a.includes(NaN)             // => true
a.indexOf(NaN)              // => -1; indexOf can't find NaN
```

| 要点 | 说明 |
|---|---|
| 语义 | **接受单个实参，如果数组包含那个值就返回 `true`，否则返回 `false`。它不告诉你值的索引，只告诉你它是否存在** |
| 定位 | **`includes()` 方法实际上就是数组的集合成员测试** |
| ⚠️ 性能提醒 | **但注意：数组不是集合的高效表示，如果你处理的不只是少数几个元素，应该用一个真正的 `Set` 对象（§11.1.1）** |
| ⭐ **与 `indexOf()` 的关键差异** | **`indexOf()` 用与 `===` 运算符相同的算法测试相等性，而那个相等算法认为 `NaN` 值不同于所有其他值（包括它自己）**。**`includes()` 用的是一个略有不同的相等性版本，它认为 `NaN` 等于它自己**。**这意味着 `indexOf()` 检测不到数组中的 `NaN` 值，但 `includes()` 能** |

**`sort()`**：

```javascript
let a = ["banana", "cherry", "apple"];
a.sort(); // a == ["apple", "banana", "cherry"]
```

| 要点 | 说明 |
|---|---|
| 行为 | **`sort()` 就地（in place）对数组元素排序，并返回排序后的数组** |
| **不带实参** | **按字母序排序数组元素（必要时临时把它们转换成字符串以执行比较）** |
| **`undefined` 元素** | **被排到数组的末尾** |
| **自定义排序** | **要把数组排成字母序以外的某种顺序，必须给 `sort()` 传一个比较函数作为实参** |

**比较函数的返回值约定（必背）**：

| 情形 | 返回值 |
|---|---|
| **第一个实参应出现在第二个之前** | **小于零的数** |
| **第一个实参应出现在第二个之后** | **大于零的数** |
| **两个值等价（即顺序无关紧要）** | **`0`** |

```javascript
let a = [33, 4, 1111, 222];
a.sort();               // a == [1111, 222, 33, 4]; alphabetical order
a.sort(function(a,b) {  // Pass a comparator function
    return a-b;         // Returns < 0, 0, or > 0, depending on order
});                     // a == [4, 33, 222, 1111]; numerical order
a.sort((a,b) => b-a);   // a == [1111, 222, 33, 4]; reverse numerical order
```

```javascript
let a = ["ant", "Bug", "cat", "Dog"];
a.sort();    // a == ["Bug","Dog","ant","cat"]; case-sensitive sort
a.sort(function(s,t) {
    let a = s.toLowerCase();
    let b = t.toLowerCase();
    if (a < b) return -1;
    if (a > b) return 1;
    return 0;
});   // a == ["ant","Bug","cat","Dog"]; case-insensitive sort
```

**`reverse()`**：

```javascript
let a = [1,2,3];
a.reverse();   // a == [3,2,1]
```

> [!note] **`reverse()` 方法颠倒数组元素的顺序并返回颠倒后的数组。它就地完成这件事 —— 换句话说，它不创建一个元素重排后的新数组，而是在已存在的数组中重新排列它们。**

##### 7.8.7 Array to String Conversions（p176）

> [!tip] 用途与正确工具
> **Array 类定义了三个可以把数组转换成字符串的方法**，**这通常是你创建日志和错误消息时可能做的事**。
> **（如果你想以文本形式保存数组的内容以备后用，应该用 `JSON.stringify()`（§6.8）序列化数组，而不是用这里描述的方法。）**

**`join()`**：

```javascript
let a = [1, 2, 3];
a.join()               // => "1,2,3"
a.join(" ")            // => "1 2 3"
a.join("")             // => "123"
let b = new Array(10); // An array of length 10 with no elements
b.join("-")            // => "---------": a string of 9 hyphens
```

| 要点 | 说明 |
|---|---|
| 行为 | **`join()` 方法把数组的所有元素转换成字符串并拼接它们，返回结果字符串** |
| **可选分隔符** | **可以指定一个可选的字符串来分隔结果字符串中的元素**。**不指定则用逗号** |
| 逆运算 | **`join()` 方法是 `String.split()` 方法的逆运算 —— 后者通过把字符串拆成片段来创建数组** |

**`toString()`**：

```javascript
[1,2,3].toString()          // => "1,2,3"
["a", "b", "c"].toString()  // => "a,b,c"
[1, [2,"c"]].toString()     // => "1,2,c"
```

> [!note] **数组像所有 JS 对象一样有 `toString()` 方法。对数组来说，这个方法的工作方式与不带实参的 `join()` 方法完全一样。**
> ⚠️ **注意：输出不包含方括号或任何其他围绕数组值的分隔符。**

**`toLocaleString()`**：**`toString()` 的本地化版本**。**它通过调用每个元素的 `toLocaleString()` 方法把每个数组元素转换成字符串，然后用一个特定于地区（且由实现定义）的分隔符字符串拼接结果字符串。**

##### 7.8.8 Static Array Functions（p177）

| 函数 | 说明 |
|---|---|
| **`Array.of()`** | 工厂方法，见 §7.1.4 |
| **`Array.from()`** | 工厂方法，见 §7.1.5 |
| **`Array.isArray()`** | **用于确定一个未知的值是否是数组** |

```javascript
Array.isArray([])     // => true
Array.isArray({})     // => false
```

#### 7.9 Array-Like Objects（p177）

> [!note] 数组区别于普通对象的四个特性（回顾）
> 1. **`length` 属性随着新元素被添加到列表中而自动更新**。
> 2. **把 `length` 设为更小的值会截断数组**。
> 3. **数组从 `Array.prototype` 继承有用的方法**。
> 4. **`Array.isArray()` 对数组返回 `true`**。

> [!warning] 关键洞察（原文）
> **这些是使 JS 数组区别于普通对象的特性，但它们并不是定义一个数组的本质特征。**
> **把任何具有数字 `length` 属性和对应的非负整数属性的对象当作一种数组，往往是完全合理的。**

| 要点 | 说明 |
|---|---|
| 出现场景 | **这些"类数组"对象在实践中确实偶尔出现**。**虽然你不能在它们上直接调用数组方法，也不能期待 `length` 属性有特殊行为，你仍然可以用与真数组相同的代码遍历它们** |
| 算法适用性 | **事实证明，许多数组算法对类数组对象和对真数组一样有效。如果你的算法把数组当作只读，或者至少不改变数组长度，这一点尤其成立** |
| **客户端 JS** | **许多处理 HTML 文档的方法（例如 `document.querySelectorAll()`）返回类数组对象** |

```javascript
let a = {};  // Start with a regular empty object
// Add properties to make it "array-like"
let i = 0;
while(i < 10) {
    a[i] = i * i;
    i++;
}
a.length = i;
// Now iterate through it as if it were a real array
let total = 0;
for(let j = 0; j < a.length; j++) {
    total += a[j];
}
```

**`isArrayLike()` 测试函数**：

```javascript
// Determine if o is an array-like object.
// Strings and functions have numeric length properties, but are
// excluded by the typeof test. In client-side JavaScript, DOM text
// nodes have a numeric length property, and may need to be excluded
// with an additional o.nodeType !== 3 test.
function isArrayLike(o) {
    if (o &&                            // o is not null, undefined, etc.
        typeof o === "object" &&        // o is an object
        Number.isFinite(o.length) &&    // o.length is a finite number
        o.length >= 0 &&                // o.length is non-negative
        Number.isInteger(o.length) &&   // o.length is an integer
        o.length < 4294967295) {        // o.length < 2^32 - 1
        return true;                    // Then o is array-like.
    } else {
        return false;                   // Otherwise it is not.
    }
}
```

> [!note] 关于字符串
> **我们会在后面的小节看到字符串的行为像数组。尽管如此，像这样的类数组对象测试通常对字符串返回 `false` —— 它们通常最好被当作字符串处理，而不是当作数组。**

**在类数组对象上调用数组方法**：

```javascript
let a = {"0": "a", "1": "b", "2": "c", length: 3}; // An array-like object
Array.prototype.join.call(a, "+")                  // => "a+b+c"
Array.prototype.map.call(a, x => x.toUpperCase())  // => ["A","B","C"]
Array.prototype.slice.call(a, 0)   // => ["a","b","c"]: true array copy
Array.from(a)                      // => ["a","b","c"]: easier array copy
```

> [!note] 为什么需要 `call()`
> **大多数 JS 数组方法被有意定义为通用的（generic），以便它们在应用于类数组对象时和应用于真数组时一样正确工作。**
> **但由于类数组对象不从 `Array.prototype` 继承，你不能在它们上直接调用数组方法。不过你可以用 `Function.call` 方法间接地调用它们（详见 §8.7.4）。**
>
> **`Array.prototype.slice.call(a, 0)` 是一个惯用技巧，用于把类数组对象的元素复制进一个真数组对象 —— 这个技巧存在于大量遗留代码中，但现在用 `Array.from()` 要容易得多。**

#### 7.10 Strings as Arrays（p179）

```javascript
let s = "test";
s.charAt(0)    // => "t"
s[1]           // => "e"
```

| 要点 | 说明 |
|---|---|
| 本质 | **JS 字符串的行为像 UTF-16 Unicode 字符的只读数组**。**除了用 `charAt()` 方法访问单个字符，你也可以用方括号** |
| `typeof` | **`typeof` 运算符当然仍对字符串返回 `"string"`，而 `Array.isArray()` 方法传入字符串时返回 `false`** |
| **主要好处** | **可索引字符串的主要好处仅仅是：我们可以把对 `charAt()` 的调用替换成方括号，后者更简洁、更易读，而且可能更高效** |
| **额外好处** | **字符串行为像数组这一事实也意味着我们可以把通用数组方法应用到它们上** |

```javascript
Array.prototype.join.call("JavaScript", " ")  // => "J a v a S c r i p t"
```

> [!warning] 只读
> **记住字符串是不可变的值，所以当它们被当作数组对待时，它们是只读数组。**
> **像 `push()`、`sort()`、`reverse()` 和 `splice()` 这样就地修改数组的数组方法，对字符串不起作用。**
> **但试图用数组方法修改字符串不会导致错误：它只是静默地失败。**

#### 7.11 Summary（p180）

> [!question] 第 7 章关键要点（原文四条）
> 1. **数组字面量写作方括号内逗号分隔的值列表。**
> 2. **单个数组元素通过在方括号内指定所需的数组索引来访问。**
> 3. **ES6 引入的 `for/of` 循环和 `...` 展开运算符是遍历数组的特别有用的方式。**
> 4. **Array 类定义了丰富的操作数组的方法，你应该确保自己熟悉 Array API。**

---

### 第 8 章 Functions（p181）

> [!abstract] 本章概览（开篇定义，必背）
> **函数是一段定义一次、但可以执行（调用）任意次数的 JS 代码。**
> **JS 函数是参数化的：函数定义可以包含一个标识符列表，称为参数（parameters），它们充当函数体的局部变量。函数调用为函数的参数提供值，称为实参（arguments）。**
> **函数通常用其实参值计算一个返回值，该返回值成为函数调用表达式的值。**
> ⭐ **除了实参之外，每次调用还有另一个值 —— 调用上下文（invocation context） —— 那就是 `this` 关键字的值。**

| 概念 | 定义 |
|---|---|
| **方法（method）** | **如果一个函数被赋给一个对象的属性，它就被称为该对象的方法**。**当函数通过一个对象被调用时，那个对象就是该函数的调用上下文（即 `this` 值）** |
| **构造函数（constructor）** | **被设计用来初始化新创建的对象的函数**。**构造函数在 §6.2 描述过，第 9 章会再次讲到** |
| **函数是对象** | **在 JS 中，函数是对象，可以被程序操作。例如，JS 可以把函数赋给变量、把它们传给其他函数。由于函数是对象，你可以在它们上设置属性，甚至调用它们的方法** |
| ⭐ **闭包** | **JS 函数定义可以嵌套在其他函数内，并且它们可以访问定义它们的地方处于作用域内的任何变量。这意味着 JS 函数是闭包（closures），这使能了重要而强大的编程技术** |

#### 8.1 Defining Functions（p182）

**三种定义方式**：**`function` 关键字**（可用作**声明**或**表达式**）、**ES6 的箭头函数（arrow functions）**、以及 **`Function()` 构造函数**（§8.7.7）。

> [!info] 其他相关语法（已在前章讲过）
> - **对象字面量和类定义中的方法简写语法**：§6.10.5（等价于用函数定义表达式，再用基本的 `name:value` 对象字面量语法把它赋给对象属性）。
> - **对象字面量中的 `get` 和 `set` 关键字**（特殊的属性 getter 和 setter 方法）：§6.10.6。
> - **特殊函数种类**：**`function*` 定义生成器函数（**生成器**，第 12 章）**；**`async function` 定义异步函数（第 13 章）**。
> - ⚠️ **涉及函数参数的一些函数定义语法细节推迟到 §8.3。**

##### 8.1.1 Function Declarations（p182）

**组成三要素**：

| # | 成分 |
|---|---|
| 1 | **一个命名函数的标识符**。**名字是函数声明的必需部分：它被用作一个变量的名字，而新定义的函数对象被赋给该变量** |
| 2 | **一对圆括号，内含零个或多个标识符的逗号分隔列表**。**这些标识符是函数的参数名，它们在函数体内表现得就像局部变量** |
| 3 | **一对花括号，内含零条或多条 JS 语句**。**这些语句是函数体：每当函数被调用时它们被执行** |

```javascript
// Print the name and value of each property of o.  Return undefined.
function printprops(o) {
    for(let p in o) {
        console.log(`${p}: ${o[p]}\n`);
    }
}
// Compute the distance between Cartesian points (x1,y1) and (x2,y2).
function distance(x1, y1, x2, y2) {
    let dx = x2 - x1;
    let dy = y2 - y1;
    return Math.sqrt(dx*dx + dy*dy);
}
// A recursive function (one that calls itself) that computes factorials
// Recall that x! is the product of x and all positive integers less than it.
function factorial(x) {
    if (x <= 1) return 1;
    return x * factorial(x-1);
}
```

> [!note] 提升（hoisting）—— 重要
> **关于函数声明要理解的重要一点是：函数的名字成为一个变量，其值就是函数本身。**
> **函数声明语句被"提升"到包围它的脚本、函数或块的顶部**，**这样以这种方式定义的函数可以从出现在定义之前的代码中被调用**。
> **换句话说：一个 JS 代码块中声明的所有函数将在整个块内被定义，且它们会在 JS 解释器开始执行该块中的任何代码之前被定义。**

**返回值规则**：

| 情形 | 返回值 |
|---|---|
| **`distance()` / `factorial()` 这类为计算值而设计的函数** | **用 `return` 把值返回给调用者**。**`return` 语句使函数停止执行，并把其表达式的值（如果有的话）返回给调用者**。**如果 `return` 语句没有关联的表达式，函数的返回值是 `undefined`** |
| **`printprops()` 这类不需要返回值的函数** | **不包含 `return` 语句**。**调用它的值总是 `undefined`**。**如果一个函数不包含 `return` 语句，它只是执行函数体中的每条语句直到到达末尾，然后把 `undefined` 值返回给调用者** |

> [!warning] 位置限制的演变（ES6 前后）
> **在 ES6 之前，函数声明只允许出现在 JS 文件的顶层或另一个函数内**。**虽然一些实现放宽了这条规则，但在循环体、条件语句体或其他块内定义函数在技术上是不合法的。**
> **但在 ES6 的严格模式中，函数声明允许出现在块内。** ⚠️ **不过，在块内定义的函数只存在于该块内，在块外不可见。**

##### 8.1.2 Function Expressions（p184）

```javascript
// This function expression defines a function that squares its argument.
// Note that we assign it to a variable
const square = function(x) { return x*x; };
// Function expressions can include names, which is useful for recursion.
const f = function fact(x) { if (x <= 1) return 1; else return x*fact(x-1); };
// Function expressions can also be used as arguments to other functions:
[3,2,1].sort(function(a,b) { return a-b; });
// Function expressions are sometimes defined and immediately invoked:
let tensquared = (function(x) {return x*x;}(10));
```

| 对比项 | 函数声明 | 函数表达式 |
|---|---|---|
| **出现位置** | 独立语句 | **出现在更大的表达式或语句的上下文中** |
| **名字** | **必需** | **可选**（**前面展示的大多数函数表达式都省略了它**） |
| **是否声明变量** | ✅ **函数声明实际上声明了一个变量并把函数对象赋给它** | ❌ **函数表达式不声明变量** —— **如果你需要多次引用它，你得自己把新定义的函数对象赋给一个常量或变量** |
| **提升** | ✅ **函数对象在包含它们的代码开始运行之前被创建，定义被提升，所以你可以从出现在定义语句之上的代码调用这些函数** | ❌ **以表达式定义的函数在定义它们的表达式真正被求值之前并不存在**。**而且，要调用一个函数你必须能引用它，而你不能引用一个以表达式定义的函数直到它被赋给一个变量 —— 所以以表达式定义的函数不能在被定义之前被调用** |

> [!tip] 最佳实践（原文）
> **对函数表达式使用 `const` 是一个好习惯，这样你就不会因为赋新值而意外覆盖你的函数。**

> [!note] 什么时候给函数表达式加名字
> **对于像 factorial 这样需要引用自身的函数，名字是允许的。**
> **如果一个函数表达式包含名字，该函数的局部函数作用域将包含那个名字到函数对象的绑定**。**实际上，函数名成为函数内的一个局部变量。**
> **大多数以表达式定义的函数不需要名字**，**这使得它们的定义更紧凑（尽管远不如箭头函数紧凑）。**

##### 8.1.3 Arrow Functions（p185）

```javascript
const sum = (x, y) => { return x + y; };
const sum = (x, y) => x + y;
const polynomial = x => x*x + 2*x + 3;
const constantFunc = () => 42;
```

| 简写规则 | 说明 |
|---|---|
| **一般形式** | **圆括号内逗号分隔的参数列表 + `=>` 箭头 + 花括号内的函数体**。**不使用 `function` 关键字**；**由于箭头函数是表达式而不是语句，也不需要函数名** |
| **单 return 语句** | **可以省略 `return` 关键字、随之的分号、以及花括号，把函数体写成要返回的那个表达式** |
| **恰好一个参数** | **可以省略参数列表周围的圆括号** |
| ⚠️ **零个参数** | **必须写一对空圆括号** |
| ⚠️ **换行限制** | **写箭头函数时，绝不能在函数参数和 `=>` 箭头之间放新行**。**否则你可能得到像 `const polynomial = x` 这样的一行，它本身就是一个语法上合法的赋值语句**（呼应 §2.6 的例外 3） |

**返回对象字面量时的括号（必背陷阱）**：

```javascript
const f = x => { return { value: x }; };  // Good: f() returns an object
const g = x => ({ value: x });            // Good: g() returns an object
const h = x => { value: x };              // Bad: h() returns nothing
const i = x => { v: x, w: x };            // Bad: Syntax Error
```

> [!warning] 解析歧义（原文解释）
> - **第三行的函数 `h()` 真正是有歧义的：你打算作为对象字面量的代码可以被解析为一个带标签的语句，于是创建了一个返回 `undefined` 的函数。**
> - **而第四行中，更复杂的对象字面量不是一个合法的语句，这个非法的代码导致了语法错误。**

**典型用途**：

```javascript
// Make a copy of an array with null elements removed.
let filtered = [1,null,2,3].filter(x => x !== null); // filtered == [1,2,3]
// Square some numbers:
let squares = [1,2,3,4].map(x => x*x);               // squares == [1,4,9,16]
```

> [!warning] 箭头函数的两个关键差异（必背）
> 1. ⭐ **`this` 的继承**：**箭头函数从定义它们的环境中继承 `this` 关键字的值，而不是像以其他方式定义的函数那样定义自己的调用上下文**。**这是箭头函数一个重要且非常有用的特性，本章后面会再讲到。**
> 2. **没有 `prototype` 属性**：**箭头函数与其他函数的另一点不同是它们没有 `prototype` 属性，这意味着它们不能被用作新类的构造函数（§9.2）。**

##### 8.1.4 Nested Functions（p186）

```javascript
function hypotenuse(a, b) {
    function square(x) { return x*x; }
    return Math.sqrt(square(a) + square(b));
}
```

> [!note] 变量作用域规则（**闭包**的基础）
> **嵌套函数有趣的地方在于它们的变量作用域规则：它们可以访问嵌套它们的那个（或那些）函数的参数和变量。**
> **例如在上面这段代码中，内部函数 `square()` 可以读写由外部函数 `hypotenuse()` 定义的参数 `a` 和 `b`。**
> **嵌套函数的这些作用域规则非常重要，我们会在 §8.6 再讨论它们。**

#### 8.2 Invoking Functions（p186）

> [!note] 前提
> **构成函数体的 JS 代码在函数被定义时不执行，而是在函数被调用时执行。**

**JS 函数有五种调用方式**：

| # | 方式 |
|---|---|
| 1 | **作为函数（as functions）** |
| 2 | **作为方法（as methods）** |
| 3 | **作为构造函数（as constructors）** |
| 4 | **通过它们的 `call()` 和 `apply()` 方法间接调用** |
| 5 | **隐式地，通过看起来不像普通函数调用的 JS 语言特性** |

##### 8.2.1 Function Invocation（p187）

```javascript
printprops({x: 1});
let total = distance(0,0,2,1) + distance(2,1,3,5);
let probability = factorial(5)/factorial(13);
```

| 要点 | 说明 |
|---|---|
| **调用表达式**（§4.5） | **由一个求值为函数对象的函数表达式 + 左圆括号 + 零个或多个实参表达式的逗号分隔列表 + 右圆括号组成** |
| **方法调用表达式的判定** | **如果函数表达式是一个属性访问表达式 —— 如果函数是对象的属性或数组的元素 —— 那么它就是一个方法调用表达式**（下一小节讲） |
| **实参求值** | **在一次调用中，每个实参表达式（括号之间的那些）被求值，结果值成为函数的实参**。**这些值被赋给函数定义中命名的参数**。**在函数体内，对参数的引用求值为对应的实参值** |
| **返回值** | **对常规函数调用，函数的返回值成为调用表达式的值**。**如果函数因为解释器到达末尾而返回，返回值是 `undefined`**。**如果函数因为解释器执行 `return` 语句而返回，那么返回值就是 `return` 后面的表达式的值，或者（如果 `return` 语句没有值）是 `undefined`** |

**Conditional Invocation（ES2020）**：

```javascript
f?.(x)   // 等价于（假设无副作用）：(f !== null && f !== undefined) ? f(x) : undefined
```

> [!info] **在 ES2020 中，你可以在函数表达式之后、左括号之前插入 `?.`，以便只在该函数不是 `null` 或 `undefined` 时才调用它。**完整细节见 §4.5.1。

**`this` 值（调用上下文）**：

| 模式 | `this` 值 |
|---|---|
| **非严格模式的函数调用** | **全局对象** |
| **严格模式的函数调用** | **`undefined`** |
| **箭头函数** | **总是继承它们被定义处生效的那个 `this` 值** |

```javascript
// Define and invoke a function to determine if we're in strict mode.
const strict = (function() { return !this; }());
```

> [!note] 一个巧妙用法
> **为"作为函数（而不是作为方法）被调用"而编写的函数通常根本不使用 `this` 关键字。** **但这个关键字可以被用来判断严格模式是否生效**（上例）。

**递归函数与调用栈**：

> [!note] 执行上下文栈（心智模型）
> **当函数 A 调用函数 B，然后函数 B 调用函数 C 时，JS 解释器需要跟踪全部三个函数的执行上下文。**
> **当函数 C 完成时，解释器需要知道在哪里恢复执行函数 B；当函数 B 完成时，它需要知道在哪里恢复执行函数 A。**
> **你可以把这些执行上下文想象成一个栈**。**当一个函数调用另一个函数时，一个新的执行上下文被压入栈**。**当那个函数返回时，它的执行上下文对象被弹出栈。**
> **如果一个函数递归调用自己 100 次，栈上就会被压入 100 个对象，然后再把这 100 个对象弹出。**

> [!warning] 内存约束
> **编写递归函数时，重要的是要考虑内存约束。这个调用栈占用内存。**
> **在现代硬件上，编写递归调用自己数百次的函数通常是没问题的。**
> **但如果一个函数调用自己一万次，它很可能会失败，报出类似 "Maximum call-stack size exceeded" 的错误。**
> （**某些算法，如涉及树形数据结构的那些，用递归函数实现起来特别优雅。**）

##### 8.2.2 Method Invocation（p188）

```javascript
o.m = f;        // 定义对象 o 的方法 m
o.m();          // 调用它
o.m(x, y);      // 如果 m() 期望两个实参
```

> [!note] 判定
> **上例是一个调用表达式：它包含一个函数表达式 `o.m` 和两个实参表达式 `x` 和 `y`。**
> **这个函数表达式本身是一个属性访问表达式，这意味着该函数被作为方法调用，而不是作为常规函数调用。**

| 对比 | 方法调用 vs 函数调用 |
|---|---|
| 实参和返回值处理 | **完全如常规函数调用所描述的那样** |
| ⭐ **唯一重要区别** | **调用上下文**。**属性访问表达式由两部分组成：一个对象（本例中是 `o`）和一个属性名（`m`）**。**在这样的方法调用表达式中，对象 `o` 成为调用上下文，函数体可以用关键字 `this` 来引用那个对象** |

```javascript
let calculator = { // An object literal
    operand1: 1,
    operand2: 1,
    add() {        // We're using method shorthand syntax for this function
        // Note the use of the this keyword to refer to the containing object.
        this.result = this.operand1 + this.operand2;
    }
};
calculator.add();  // A method invocation to compute 1+1.
calculator.result  // => 2
```

> [!note] 方括号也会导致方法调用
> **大多数方法调用使用点号记法进行属性访问，但使用方括号的属性访问表达式也会导致方法调用。以下两者都是方法调用：**
> ```javascript
> o["m"](x,y);   // Another way to write o.m(x,y).
> a[0](z)        // Also a method invocation (assuming a[0] is a function).
> ```
> **方法调用也可以涉及更复杂的属性访问表达式：**
> ```javascript
> customer.surname.toUpperCase(); // Invoke method on customer.surname
> f().m();                        // Invoke method m() on return value of f()
> ```

> [!note] OOP 的意义（原文论证）
> **方法和 `this` 关键字是面向对象编程范式的核心。**
> **任何被用作方法的函数实际上都被传入了一个隐式的实参 —— 调用它的那个对象**。**通常，一个方法对那个对象执行某种操作，而方法调用语法是表达"一个函数正在操作一个对象"这一事实的优雅方式。**
> ```javascript
> rect.setSize(width, height);      // 方法调用语法
> setRectSize(rect, width, height); // 等价的普通函数调用
> ```
> **这两行调用的（假想的）函数可能对（假想的）对象 `rect` 执行完全相同的操作，但第一行的方法调用语法更清楚地表明了"对象 `rect` 才是该操作的主要焦点"这个想法。**

**Method Chaining（方法链）**：

```javascript
// Run three asynchronous operations in sequence, handling errors.
doStepOne().then(doStepTwo).then(doStepThree).catch(handleErrors);
```

```javascript
new Square().x(100).y(100).size(50).outline("red").fill("blue").draw();
```

> [!tip] 如何启用方法链
> **当方法返回对象时，你可以把一个方法调用的返回值用作后续调用的一部分。这产生了作为单个表达式的一系列（或"链"）方法调用。**
> **当你编写一个本身没有返回值的方法时，考虑让该方法返回 `this`。如果你在整个 API 中一致地这样做，你就会启用一种被称为方法链（method chaining）的编程风格** —— **在其中一个对象可以被命名一次，然后可以在它上面调用多个方法**。
>
> **脚注 1**：**这个术语由 Martin Fowler 创造。见 `http://martinfowler.com/dslCatalog/methodChaining.html`。**

> [!warning] `this` 的关键规则（必背）
> 1. **`this` 是一个关键字，不是变量或属性名。JS 语法不允许你给 `this` 赋值。**
> 2. **`this` 关键字不像变量那样有作用域，而且除了箭头函数之外，嵌套函数不继承包含它的函数的 `this` 值**。

```javascript
let o = {                 // An object o.
    m: function() {       // Method m of the object.
        let self = this;  // Save the "this" value in a variable.
        this === o        // => true: "this" is the object o.
        f();              // Now call the helper function f().
        function f() {    // A nested function f
            this === o    // => false: "this" is global or undefined
            self === o    // => true: self is the outer "this" value.
        }
    }
};
o.m();                    // Invoke the method m on the object o.
```

> [!warning] 严重的语言缺陷（原文明确承认）
> **在嵌套函数 `f()` 内部，`this` 关键字不等于对象 `o`。**
> **这被广泛认为是 JavaScript 语言的一个缺陷（flaw），意识到它很重要。**
>
> **三种变通方案（必背）**：
> 1. **`self` 变量**：上面的代码展示了一种常见变通 —— **在方法 `m` 内，我们把 `this` 值赋给变量 `self`，在嵌套函数 `f` 内我们可以用 `self` 而不是 `this` 来引用包含它的对象**。
> 2. **箭头函数（ES6+）**：
> ```javascript
> const f = () => {
>     this === o  // true, since arrow functions inherit this
> };
> ```
> ⚠️ **注意：以表达式（而不是语句）定义的函数不会被提升，所以为了让这段代码工作，需要把 `f` 的函数定义在方法 `m` 内移到它被调用之前的位置。**
> 3. **`bind()`**：
> ```javascript
> const f = (function() {
>     this === o  // true, since we bound this function to the outer this
> }).bind(this);
> ```
> （**`bind()` 详见 §8.7.5。**）

##### 8.2.3 Constructor Invocation（p191）

> [!note] 判定
> **如果一个函数或方法调用前面有 `new` 关键字，那么它就是构造函数调用。**
> **（构造函数调用在 §4.6 和 §6.2.2 介绍过，构造函数在第 9 章会更详细地讲。）**
> **构造函数调用在实参、调用上下文和返回值的处理上不同于常规函数和方法调用。**

```javascript
o = new Object();
o = new Object;   // 两行等价
```

| 要点 | 说明 |
|---|---|
| **实参** | **如果构造函数调用在圆括号中包含实参列表，那些实参表达式被求值并以与函数和方法调用相同的方式传给函数**。**可以省略一对空圆括号（不常见但合法）** |
| ⭐ **新对象与 原型** | **构造函数调用创建一个新的空对象，该对象继承自构造函数的 `prototype` 属性所指定的对象** |
| ⭐ **调用上下文** | **构造函数函数旨在初始化对象，而这个新创建的对象被用作调用上下文**，**所以构造函数可以用 `this` 关键字引用它**。<br>⚠️ **注意：即使构造函数调用看起来像方法调用，这个新对象也被用作调用上下文。也就是说，在表达式 `new o.m()` 中，`o` 不被用作调用上下文** |
| **返回值** | **构造函数通常不使用 `return` 关键字**。**它们通常初始化新对象，然后在到达函数体末尾时隐式返回**。**这种情况下，新对象是构造函数调用表达式的值**。<br>⚠️ **但如果构造函数显式地用 `return` 语句返回一个对象，那么那个对象成为调用表达式的值**。**如果构造函数用不带值的 `return`，或者返回一个原始值，那个返回值被忽略，新对象被用作调用的值** |

##### 8.2.4 Indirect Invocation（p192）

> [!note] 前提
> **JS 函数是对象，像所有 JS 对象一样，它们有方法。**
> **其中两个方法 `call()` 和 `apply()` 间接地调用函数。**
> **这两个方法都允许你显式地指定这次调用的 `this` 值** —— **这意味着你可以把任何函数作为任何对象的方法来调用，即使它实际上并不是那个对象的方法。**
> **这两个方法也允许你为这次调用指定实参**。**`call()` 方法用它自己的实参列表作为函数的实参；`apply()` 方法期望一个值的数组作为实参。**
> （**`call()` 和 `apply()` 方法在 §8.7.4 详细描述。**）

##### 8.2.5 Implicit Function Invocation（p192）

> [!warning] 作者的提醒
> **有各种 JS 语言特性看起来不像函数调用，但会导致函数被调用。**
> **在编写可能被隐式调用的函数时要格外小心** —— **因为这些函数中的 bug、副作用和性能问题比常规函数中的更难诊断和修复，原因很简单：从简单地检查你的代码可能看不出它们何时被调用。**

| 特性 | 触发的函数 |
|---|---|
| **对象定义了 getter 或 setter** | **查询或设置其属性的值可能调用那些方法**（§6.10.6） |
| **对象用在字符串上下文中**（如与字符串拼接） | **调用它的 `toString()` 方法**；**用在数字上下文中时调用它的 `valueOf()` 方法**（§3.9.3） |
| **遍历可迭代对象的元素** | **会发生若干方法调用**（第 12 章解释迭代器在函数调用层面如何工作，并演示如何编写这些方法以定义你自己的可迭代类型） |
| **带标签的模板字面量** | **就是伪装的函数调用**（§14.5 演示如何编写能与模板字面量字符串配合使用的函数） |
| **Proxy 对象**（§14.7） | **它们的行为完全由函数控制**。**对这类对象做的几乎任何操作都会导致一个函数被调用** |

#### 8.3 Function Arguments and Parameters（p193）

> [!note] 三个"不做"（必背）
> 1. **JS 函数定义不指定函数参数的预期类型**；
> 2. **函数调用不对你传的实参值做任何类型检查**；
> 3. **事实上，JS 函数调用甚至不检查被传实参的个数。**

（后面的小节描述：当函数被调用时实参少于声明的参数、或多于声明的参数会发生什么；以及如何显式测试函数实参的类型。）

##### 8.3.1 Optional Parameters and Defaults（p193）

```javascript
// Append the names of the enumerable properties of object o to the
// array a, and return a.  If a is omitted, create and return a new array.
function getPropertyNames(o, a) {
    if (a === undefined) a = [];  // If undefined, use a new array
    for(let property in o) a.push(property);
    return a;
}
// getPropertyNames() can be invoked with one or two arguments:
let o = {x: 1}, p = {y: 2, z: 3};  // Two objects for testing
let a = getPropertyNames(o); // a == ["x"]; get o's properties in a new array
getPropertyNames(p, a);      // a == ["x","y","z"]; add p's properties to it
```

| 要点 | 说明 |
|---|---|
| **缺省行为** | **当函数被调用时实参少于声明的参数，多出来的参数被设为它们的默认值，通常是 `undefined`** |
| **`\|\|` 惯用法** | **可以用 `a = a \|\| [];` 代替第一行的 `if` 语句**（§4.10.2：`\|\|` 在第一个实参 truthy 时返回它，否则返回第二个实参） |
| ⚠️ `\|\|` 的副作用 | **如果传了任何对象作为第二个实参，函数就用那个对象；但如果第二个实参被省略（或传了 `null` 或其他 falsy 值），就用一个新建的空数组** |

> [!warning] 设计约定
> **当你设计带可选实参的函数时，应该确保把可选的那些放在实参列表的末尾，这样它们才能被省略。**
> **调用你的函数的程序员不能省略第一个实参而传第二个：他们必须显式地把 `undefined` 作为第一个实参传进去。**

**ES6 的参数默认值（推荐写法）**：

```javascript
// Append the names of the enumerable properties of object o to the
// array a, and return a.  If a is omitted, create and return a new array.
function getPropertyNames(o, a = []) {
    for(let property in o) a.push(property);
    return a;
}
```

> [!note] 求值时机（重要）
> **参数默认表达式在你的函数被调用时求值，而不是在它被定义时求值** —— **所以每次用一个实参调用这个 `getPropertyNames()` 函数时，都会创建一个新的空数组并传入。**
>
> **脚注 2**：**如果你熟悉 Python，注意这与 Python 不同 —— 在 Python 中每次调用共享同一个默认值。**

```javascript
// This function returns an object representing a rectangle's dimensions.
// If only width is supplied, make it twice as high as it is wide.
const rectangle = (width, height=width*2) => ({width, height});
rectangle(1)  // => { width: 1, height: 2 }
```

> [!note] 灵活性
> **如果参数默认值是常量（或像 `[]` 和 `{}` 这样的字面量表达式），推理函数大概是最容易的。但这不是必需的：你可以用变量或函数调用来计算参数的默认值。**
> **一个有趣的情形是：对于有多个参数的函数，你可以用前一个参数的值来定义后面参数的默认值**（上例）。
> **这段代码也演示了参数默认值对箭头函数有效。方法简写函数和所有其他形式的函数定义同样如此。**

##### 8.3.2 Rest Parameters and Variable-Length Argument Lists（p194）

```javascript
function max(first=-Infinity, ...rest) {
    let maxValue = first; // Start by assuming the first arg is biggest
    // Then loop through the rest of the arguments, looking for bigger
    for(let n of rest) {
        if (n > maxValue) {
            maxValue = n;
        }
    }
    // Return the biggest
    return maxValue;
}
max(1, 10, 100, 2, 3, 1000, 4, 5, 6)  // => 1000
```

| 要点 | 说明 |
|---|---|
| 定位 | **参数默认值让我们能编写"调用时实参少于参数"的函数；剩余参数（rest parameters）让我们能编写相反情况的函数 —— "调用时实参可以任意多于参数"** |
| **语法** | **剩余参数前面有三个句点**；**它必须是函数声明中的最后一个参数** |
| **机制** | **当你调用一个带剩余参数的函数时，你传的实参先被赋给非剩余参数，然后任何剩余的实参（即实参的"rest"）被存储在一个数组中，该数组成为剩余参数的值** |
| ⭐ **恒为数组** | **这一点很重要：在函数体内，剩余参数的值永远是一个数组。这个数组可能是空的，但剩余参数永远不会是 `undefined`**。**（由此推论：为剩余参数定义参数默认值从来都没有用 —— 而且不合法。）** |
| **术语** | **可以接受任意数量实参的函数（如上例）被称为 variadic functions、variable arity functions 或 vararg functions。本书用最口语化的术语 varargs（可追溯到 C 语言的早期）** |

> [!warning] 别混淆两种 `...`
> **不要把函数定义中定义剩余参数的 `...` 与 §8.3.4 描述的、可用于函数调用的 `...` 展开运算符混淆。**

##### 8.3.3 The Arguments Object（p195）

```javascript
function max(x) {
    let maxValue = -Infinity;
    // Loop through the arguments, looking for, and remembering, the biggest.
    for(let i = 0; i < arguments.length; i++) {
        if (arguments[i] > maxValue) maxValue = arguments[i];
    }
    // Return the biggest
    return maxValue;
}
max(1, 10, 100, 2, 3, 1000, 4, 5, 6)  // => 1000
```

| 要点 | 说明 |
|---|---|
| 历史 | **剩余参数是在 ES6 引入 JS 的。在那之前，varargs 函数是用 Arguments 对象编写的** |
| 机制 | **在任何函数体内，标识符 `arguments` 引用该次调用的 Arguments 对象**。**Arguments 对象是一个类数组对象（§7.9），允许按数字而不是按名字检索传给函数的实参值** |

> [!warning] 应当避免（原文强烈建议）
> **Arguments 对象可追溯到 JS 最早的日子，并带有一些奇怪的历史包袱，使它低效且难以优化，尤其是在严格模式之外。**
> **你可能仍会遇到使用 Arguments 对象的代码，但你应该避免在你写的任何新代码中使用它。**
> **重构旧代码时，如果你遇到一个使用 `arguments` 的函数，你通常可以用一个 `...args` 剩余参数来替换它。**
> ⚠️ **Arguments 对象不幸的遗留问题之一是：在严格模式中，`arguments` 被当作保留字对待，你不能用那个名字声明函数参数或局部变量。**

##### 8.3.4 The Spread Operator for Function Calls（p196）

```javascript
let numbers = [5, 2, 10, -1, 9, 100, 1];
Math.min(...numbers)  // => -1
```

| 要点 | 说明 |
|---|---|
| 作用 | **展开运算符 `...` 用于在期望单个值的上下文中"解包"或"展开"数组（或任何其他可迭代对象，如字符串）的元素** |
| 用法 | **我们在 §7.1.2 见过展开运算符用于数组字面量。这个运算符可以以同样的方式用在函数调用中** |
| ⚠️ 术语 | **注意 `...` 不是一个真正意义上的运算符（不能被求值以产生一个值）。相反，它是一种特殊的 JS 语法，可用于数组字面量和函数调用** |
| ⭐ **方向相反** | **当我们在函数定义（而不是函数调用）中使用同样的 `...` 语法时，它的效果与展开运算符相反。正如 §8.3.2 所见，在函数定义中使用 `...` 把多个函数实参收集进一个数组** |

##### 8.3.5 Destructuring Function Arguments into Parameters（p215）

函数调用的"实参 → 形参"绑定本质上就是一次变量赋值，所以 §3.10.3 的**解构赋值**语法可以直接用在参数列表上。

| 形态 | 写法 | 语义 |
|---|---|---|
| 数组解构 | `function vectorAdd([x1,y1], [x2,y2])` | 每对 `[]` 期待一个数组实参，调用时 unpack 成具名形参 |
| 对象解构 | `function vectorMultiply({x, y}, scalar)` | 期待对象实参，按属性名 unpack |
| 重命名解构 | `{x: x1, y: y1}` | **属性名在冒号左侧，形参名在右侧** |
| 解构 + 默认值 | `{x, y, z=0}` | 缺失属性走默认值 |
| 嵌套解构 | `{x, y, radius, color: [r, g, b]}` | 可任意深度嵌套 |

```javascript
function vectorAdd(v1, v2) {              // 不解构版本
    return [v1[0] + v2[0], v1[1] + v2[1]];
}
vectorAdd([1,2], [3,4])  // => [4,6]

function vectorAdd([x1,y1], [x2,y2]) {    // Unpack 2 arguments into 4 parameters
    return [x1 + x2, y1 + y2];
}
vectorAdd([1,2], [3,4])  // => [4,6]

// Multiply the vector {x,y} by a scalar value
function vectorMultiply({x, y}, scalar) {
    return { x: x*scalar, y: y*scalar };
}
vectorMultiply({x: 1, y: 2}, 2)  // => {x: 2, y: 4}

function vectorAdd(
    {x: x1, y: y1}, // Unpack 1st object into x1 and y1 params
    {x: x2, y: y2}  // Unpack 2nd object into x2 and y2 params
)
{
    return { x: x1 + x2, y: y1 + y2 };
}
vectorAdd({x: 1, y: 2}, {x: 3, y: 4})  // => {x: 4, y: 6}

// Multiply the vector {x,y} or {x,y,z} by a scalar value
function vectorMultiply({x, y, z=0}, scalar) {
    return { x: x*scalar, y: y*scalar, z: z*scalar };
}
vectorMultiply({x: 1, y: 2}, 2)  // => {x: 2, y: 4, z: 0}
```

> [!tip] 用对象解构模拟"具名实参"
> JS 不像 Python 支持 `f(name=value)` 调用，但可以用**解构单个对象参数**近似实现。参数多、默认值多、顺序难记时尤其有用：
> ```javascript
> function arraycopy({from, to=from, n=from.length, fromIndex=0, toIndex=0}) {
>     let valuesToCopy = from.slice(fromIndex, fromIndex + n);
>     to.splice(toIndex, 0, ...valuesToCopy);
>     return to;
> }
> let a = [1,2,3,4,5], b = [9,8,7,6,5];
> arraycopy({from: a, n: 3, to: b, toIndex: 4}) // => [9,8,7,6,1,2,3,5]
> ```
> 注意 `to=from`、`n=from.length` —— **默认值表达式可以引用前面已解构出来的形参**。

> [!warning] 两种 rest 参数不是一回事
> ```javascript
> function f([x, y, ...coords], ...rest) {
>     return [x+y, ...rest, ...coords];  // Note: spread operator here
> }
> f([1, 2, 3, 4], 5, 6)   // => [3, 5, 6, 3, 4]
> ```
> `[x, y, ...coords]` 里的 `...coords` 是**解构数组时的剩余元素**；`...rest` 才是**函数的真正 rest 参数**（收集第 1 个之后的全部实参）。
> ES2018 起对象解构也支持 rest：`function vectorMultiply({x, y, z=0, ...props}, scalar)`，配合对象展开 `{...props}` 可"透传其余属性"：
> `vectorMultiply({x: 1, y: 2, w: -1}, 2) // => {x: 2, y: 4, z: 0, w: -1}`

> [!note] 可读性红线
> Flanagan 原话：**解构再复杂一点，代码就从"更简单"变成"更难读"**。此时不如老实写 `obj.prop` 和 `arr[i]`。示例 `function drawCircle({x, y, radius, color: [r, g, b]}) {}` 已接近上限。

##### 8.3.6 Argument Types（p217）

- JS **形参无声明类型，也不做类型检查**。
- 靠两件事自证：① 形参起描述性名字；② 注释写清契约（或 §17.8 的 TypeScript 这类语言扩展）。
- 由于 §3.9 的宽松类型转换：期望 string 的形参拿到非字符串时**不会报错**（所有原始类型可转字符串，所有对象有 `toString()`）。
- 但像 `arraycopy()` 这种期待数组的，**传错类型会崩**。公开 API 建议主动校验。

```javascript
// Return the sum of the elements an iterable object a.
// The elements of a must all be numbers.
function sum(a) {
    let total = 0;
    for(let element of a) { // Throws TypeError if a is not iterable
        if (typeof element !== "number") {
            throw new TypeError("sum(): elements must be numbers");
        }
        total += element;
    }
    return total;
}
sum([1,2,3])    // => 6
sum(1, 2, 3);   // !TypeError: 1 is not iterable
sum([1,2,"3"]); // !TypeError: element 2 is not a number
```

> [!tip] 快速失败原则
> **让函数在拿到坏参数时立刻、可预测地失败**，好过执行到一半才抛出一个含义不清的错误。

#### 8.4 Functions as Values（p218）

> [!abstract] 核心定位
> 函数在 JS 里**既是语法也是值**——可以被赋给变量、存进对象属性/数组元素、作为实参传递。这是 **闭包**、高阶函数、回调、**模块** 等一切高级用法的地基。

```javascript
function square(x) { return x*x; }
let s = square;  // Now s refers to the same function that square does
square(4)        // => 16
s(4)             // => 16

let o = {square: function(x) { return x*x; }}; // An object literal
let y = o.square(16);                          // y == 256

let a = [x => x*x, 20]; // An array literal
a[0](a[1])              // => 400
```

**函数名无关紧要**：它只是持有函数对象的那个变量的名字。赋给对象属性时叫"方法"；放进数组元素时可以完全匿名。

> [!note] `Array.sort(compareFn)` 是"函数作值"最典型的收益
> 排序顺序有无穷多种（数值/字母/日期/升/降…），`sort()` 不内置任何一种，而是**收一个函数**来定义"任意两个值谁在前"。这使得 `sort()` 完全通用（详见 §7.8.6）。

**Example 8-1. Using functions as data**

```javascript
// We define some simple functions here
function add(x,y) { return x + y; }
function subtract(x,y) { return x - y; }
function multiply(x,y) { return x * y; }
function divide(x,y) { return x / y; }

// Here's a function that takes one of the preceding functions
// as an argument and invokes it on two operands
function operate(operator, operand1, operand2) {
    return operator(operand1, operand2);
}
// We could invoke this function like this to compute the value (2+3) + (4*5):
let i = operate(add, operate(add, 2, 3), operate(multiply, 4, 5));

// For the sake of the example, we implement the simple functions again,
// this time within an object literal;
const operators = {
    add:      (x,y) => x+y,
    subtract: (x,y) => x-y,
    multiply: (x,y) => x*y,
    divide:   (x,y) => x/y,
    pow:      Math.pow  // This works for predefined functions too
};
// This function takes the name of an operator, looks up that operator
// in the object, and then invokes it on the supplied operands. Note
// the syntax used to invoke the operator function.
function operate2(operation, operand1, operand2) {
    if (typeof operators[operation] === "function") {
        return operators[operation](operand1, operand2);
    }
    else throw "unknown operator";
}
operate2("add", "hello", operate2("add", " ", "world")) // => "hello world"
operate2("pow", 10, 2)  // => 100
```

> [!tip] 函数表（dispatch table）替代 switch
> `operators` 这种"字符串 → 函数"的映射对象，是把 `if/else`、`switch` 换成查表的通用手法；`pow: Math.pow` 说明**内置函数同样可以作为值传递**。

##### 8.4.1 Defining Your Own Function Properties（p220）

函数**不是原始值，是特殊对象**，因此可以挂属性。用途：需要**跨调用持久保存的"静态"变量**时，挂在函数自身属性上比污染全局变量更好。

```javascript
// Initialize the counter property of the function object.
// Function declarations are hoisted so we really can
// do this assignment before the function declaration.
uniqueInteger.counter = 0;
// This function returns a different integer each time it is called.
// It uses a property of itself to remember the next value to be returned.
function uniqueInteger() {
    return uniqueInteger.counter++;  // Return and increment counter property
}
uniqueInteger()  // => 0
uniqueInteger()  // => 1

// Compute factorials and cache results as properties of the function itself.
function factorial(n) {
    if (Number.isInteger(n) && n > 0) {           // Positive integers only
        if (!(n in factorial)) {                  // If no cached result
            factorial[n] = n * factorial(n-1);    // Compute and cache it
        }
        return factorial[n];                      // Return the cached result
    } else {
        return NaN;                               // If input was bad
    }
}
factorial[1] = 1;  // Initialize the cache to hold this base case.
factorial(6)  // => 720
factorial[5]  // => 120; the call above caches this value
```

> [!warning] 函数属性 ≠ 私有状态
> 属性挂在函数对象上是**公开的**，外部代码可以 `uniqueInteger.counter = -1` 破坏契约。要真正私有，必须用 §8.6 的 **闭包**。

#### 8.5 Functions as Namespaces（p221）

函数内声明的变量对外不可见 ⇒ 可以**单纯为了当临时命名空间**而定义并立即调用函数，避免污染全局。

```javascript
function chunkNamespace() {
    // Chunk of code goes here
    // Any variables defined in the chunk are local to this function
    // instead of cluttering up the global namespace.
}
chunkNamespace();  // But don't forget to invoke the function!
```

只留下一个全局名仍嫌多 ⇒ **IIFE（immediately invoked function expression）**：

```javascript
(function() {  // chunkNamespace() function rewritten as an unnamed expression.
    // Chunk of code goes here
}());          // End the function literal and invoke it now.
```

> [!warning] IIFE 的前导括号是必需的
> 没有 `function` 前的 `(`，解释器会把 `function` 关键字解析成**函数声明语句**；加上括号才被正确识别为**函数定义表达式**。前导括号同时也提示读者："这是定义完立刻调用的"。
> （现代写法也可用 `(() => {...})()`、块级作用域 + `let/const`，或直接上 **模块** —— §10。）

> [!note] 通往闭包
> 当命名空间函数里定义了若干函数、并把它们作为**返回值**传出去时，就产生了 **闭包** —— 下一节的主题。

#### 8.6 **闭包** Closures（p222）

> [!abstract] 定义与本质
> JS 使用**词法作用域（lexical scoping）**：函数执行时用的是**它被定义时**生效的作用域，而不是被调用时的。
> 为实现这点，函数对象的内部状态必须包含：① 函数代码；② **对其定义所在作用域的引用**。
> "函数对象 + 解析变量所用的作用域（一组变量绑定）"这个组合，就是**闭包**。
> **技术上所有 JS 函数都是闭包**；只有当函数在**不同于定义处的作用域**被调用时（最典型：嵌套函数被外层函数返回），闭包才变得有意思。

```javascript
let scope = "global scope";          // A global variable
function checkscope() {
    let scope = "local scope";       // A local variable
    function f() { return scope; }   // Return the value in scope here
    return f();
}
checkscope()                         // => "local scope"
```

把一对括号从 `return f();` 挪到外面：

```javascript
let scope = "global scope";          // A global variable
function checkscope() {
    let scope = "local scope";       // A local variable
    function f() { return scope; }   // Return the value in scope here
    return f;
}
let s = checkscope()();              // => "local scope"，不是 "global scope"
```

> [!note] 闭包的力量一句话
> **闭包捕获的是外层函数的局部变量（和形参）绑定。** `f` 定义时 `scope` 绑定为 `"local scope"`，这个绑定在 `f` 执行时仍然有效——无论 `f` 从哪里被调用。

##### 8.6.1 用闭包实现私有状态（p223）

把 §8.4.1 的 `uniqueInteger()` 改写成 IIFE + 闭包，计数器就变成真正私有的：

```javascript
let uniqueInteger = (function() {  // Define and invoke
    let counter = 0;               // Private state of function below
    return function() { return counter++; };
}());
uniqueInteger()  // => 0
uniqueInteger()  // => 1
```

> [!tip] 读这段代码的正确姿势
> 第一眼的 `let uniqueInteger = (function(){...}())` 常被误读成"把函数赋给变量"。实际上**先定义并立即调用**（看首行的开括号），赋给变量的是**外层函数的返回值**——而返回值又是另一个（嵌套的）函数。外层函数返回后，`counter` 只有内层函数能访问。

**多个闭包共享同一私有变量：**

```javascript
function counter() {
    let n = 0;
    return {
        count: function() { return n++; },
        reset: function() { n = 0; }
    };
}
let c = counter(), d = counter();   // Create two counters
c.count()                           // => 0
d.count()                           // => 0: they count independently
c.reset();                          // reset() and count() methods share state
c.count()                           // => 0: because we reset c
d.count()                           // => 1: d was not reset
```

> [!abstract] 两条必须分清的事实
> 1. 同一外层作用域里的**多个闭包共享**同一个私有变量（`count` 与 `reset` 共享 `n`）。
> 2. **每调用一次外层函数，就创建一个新作用域 + 一个新的私有变量**。`counter()` 调两次 ⇒ 两个互不相干的计数器。

**闭包 + 属性存取器（getter/setter）：**

```javascript
function counter(n) {  // Function argument n is the private variable
    return {
        // Property getter method returns and increments private counter var.
        get count() { return n++; },
        // Property setter doesn't allow the value of n to decrease
        set count(m) {
            if (m > n) n = m;
            else throw Error("count can only be set to a larger value");
        }
    };
}
let c = counter(1000);
c.count            // => 1000
c.count            // => 1001
c.count = 2000;
c.count            // => 2000
c.count = 2000;    // !Error: count can only be set to a larger value
```

> [!tip] 形参本身就是私有变量
> 这一版 `counter(n)` **没有声明局部变量**，直接拿形参 `n` 当共享私有状态——顺带让调用方能指定初始值。比 §6.10.6 用普通对象属性存状态更"私有"。

**Example 8-2. Private property accessor methods using closures**

```javascript
// This function adds property accessor methods for a property with
// the specified name to the object o. The methods are named get<name>
// and set<name>. If a predicate function is supplied, the setter
// method uses it to test its argument for validity before storing it.
// If the predicate returns false, the setter method throws an exception.
//
// The unusual thing about this function is that the property value
// that is manipulated by the getter and setter methods is not stored in
// the object o. Instead, the value is stored only in a local variable
// in this function. The getter and setter methods are also defined
// locally to this function and therefore have access to this local variable.
// This means that the value is private to the two accessor methods, and it
// cannot be set or modified except through the setter method.
function addPrivateProperty(o, name, predicate) {
    let value;  // This is the property value
    // The getter method simply returns the value.
    o[`get${name}`] = function() { return value; };
    // The setter method stores the value or throws an exception if
    // the predicate rejects the value.
    o[`set${name}`] = function(v) {
        if (predicate && !predicate(v)) {
            throw new TypeError(`set${name}: invalid value ${v}`);
        } else {
            value = v;
        }
    };
}
// The following code demonstrates the addPrivateProperty() method.
let o = {};  // Here is an empty object
// Add property accessor methods getName and setName()
// Ensure that only string values are allowed
addPrivateProperty(o, "Name", x => typeof x === "string");
o.setName("Frank");       // Set the property value
o.getName()               // => "Frank"
o.setName(0);             // !TypeError: try to set a value of the wrong type
```

> [!info] 建议复习原书图表：第 226-227 页 - `constfuncs()` 闭包共享 `i` 的示意
> 10 个闭包在同一个作用域里创建 ⇒ 它们**共享同一个 `i`**，函数返回时 `i === 10`，于是 `funcs[5]()` 返回 `10` 而非 `5`。

##### 8.6.2 闭包的经典陷阱（p226）

```javascript
// This function returns a function that always returns v
function constfunc(v) { return () => v; }
// Create an array of constant functions:
let funcs = [];
for(var i = 0; i < 10; i++) funcs[i] = constfunc(i);
// The function at array element 5 returns the value 5.
funcs[5]()    // => 5
```

正确。但**把循环挪进定义闭包的函数内部**这个常见"优化"会出错：

```javascript
// Return an array of functions that return the values 0-9
function constfuncs() {
    let funcs = [];
    for(var i = 0; i < 10; i++) {
        funcs[i] = () => i;
    }
    return funcs;
}
let funcs = constfuncs();
funcs[5]()    // => 10; Why doesn't this return 5?
```

> [!warning] 闭包捕获的作用域是"活的"
> 嵌套函数**不会**对作用域做私有拷贝，也**不会**对变量绑定做静态快照。10 个闭包共享同一个 `i`，`constfuncs()` 返回时 `i === 10`，于是全都返回 10。
> 根因：`var` 声明的变量**在整个函数范围内有效**，而不是更窄地局限在循环体。
> **ES6 解法：把 `var` 换成 `let` 或 `const`。** 块级作用域使**每一轮迭代都有独立作用域和独立的 `i` 绑定**，问题自动消失。
> 这是 ES5 及之前最常见的一类 bug。

> [!warning] `this` 不是变量，是关键字
> 闭包里用 `this` 时：箭头函数**继承**包含它的函数的 `this`；`function` 关键字定义的函数**不继承**。
> 需要外层 `this` 的闭包，三种写法：① 用箭头函数；② 返回前 `bind()`；③ `const self = this;`（ES5 时代的老办法）。

#### 8.7 Function Properties, Methods, and Constructor（p227）

`typeof f === "function"`，但函数**本质是对象** ⇒ 有属性和方法，还有 `Function()` 构造器。

| 成员 | 位置 | 要点 |
|---|---|---|
| `length` | §8.7.1 | 只读，**arity**（形参个数）；**rest 参数不计入** |
| `name` | §8.7.2 | 只读；定义时的名字，或匿名函数表达式首次赋给的变量/属性名；主要用于调试与错误信息 |
| `prototype` | §8.7.3 | **除箭头函数外**所有函数都有；指向原型对象；每个函数的原型对象都不同 |
| `call()` / `apply()` | §8.7.4 | 间接调用，指定 `this` |
| `bind()` | §8.7.5 | 绑定 `this` + 偏应用 |
| `toString()` | §8.7.6 | 规范要求返回符合函数声明语法的字符串；多数实现返回完整源码；内置函数含 `[native code]` |
| `Function()` | §8.7.7 | `new Function("x","y","return x*y;")` |

> [!note] `prototype` 属性只有函数对象有
> 呼应 §6.2.3：**几乎所有对象都有原型，但只有少数对象有 `prototype` 属性**——准确地说是**函数对象**才有。用同一构造函数创建的对象都继承同一个原型对象，**因此是同一个 **类** 的成员**（§9.2 展开）。

##### 8.7.4 The call() and apply() Methods（p228）

`call()` / `apply()` 让你**把函数当作别的对象的方法来间接调用**（§8.2.4）。第一个实参即调用上下文，成为函数体内 `this` 的值。

```javascript
f.call(o);
f.apply(o);
// 等价于（假设 o 本来没有 m 属性）：
o.m = f;     // Make f a temporary method of o.
o.m();       // Invoke it, passing no arguments.
delete o.m;  // Remove the temporary method.
```

| 方法 | 后续参数形式 | 示例 |
|---|---|---|
| `call()` | 逐个列出 | `f.call(o, 1, 2);` |
| `apply()` | **数组** | `f.apply(o, [1,2]);` |

```javascript
let biggest = Math.max.apply(Math, arrayOfNumbers);   // ES5 取数组最大值
// ES6 起直接：Math.max(...arrayOfNumbers)
```

**`trace()` —— 方法版 `timed()`（用 `apply` 同时透传参数与 `this`）：**

```javascript
// Replace the method named m of the object o with a version that logs
// messages before and after invoking the original method.
function trace(o, m) {
    let original = o[m];         // Remember original method in the closure.
    o[m] = function(...args) {   // Now define the new method.
        console.log(new Date(), "Entering:", m);      // Log message.
        let result = original.apply(this, args);      // Invoke original.
        console.log(new Date(), "Exiting:", m);       // Log message.
        return result;                                // Return result.
    };
}
```

> [!warning] 箭头函数无法被 `call/apply` 改 `this`
> 箭头函数的 `this` 由定义处继承而来，**不可覆盖**——`call()`/`apply()` 的第一个实参对箭头函数**被忽略**。
> 但**传给被调函数的实参不会被忽略**（这点箭头函数一视同仁）。

##### 8.7.5 The bind() Method（p229）

- 在 `f` 上调 `bind(o)` 返回**新函数**；调用新函数 ⇒ 以 `o` 为 `this` 调用 `f`；调用时传的实参照常传给 `f`。

```javascript
function f(y) { return this.x + y; } // This function needs to be bound
let o = { x: 1 };                    // An object we'll bind to
let g = f.bind(o);                   // Calling g(x) invokes f() on o
g(2)                                 // => 3
let p = { x: 10, g };                // Invoke g() as a method of this object
p.g(2)                               // => 3: g is still bound to o, not p.
```

- 箭头函数的 `this` 无法被 `bind()` 覆盖；但实践中 `bind()` 最常见的用途恰恰是**让非箭头函数表现得像箭头函数**，所以这个限制不构成问题。

> [!tip] bind 的第二重身份：偏应用（partial application / currying）
> 第一个实参之后的参数会**连同 `this` 一起被绑定**（左侧绑定）。**这个特性对箭头函数也有效。**
> ```javascript
> let sum = (x,y) => x + y;      // Return the sum of 2 args
> let succ = sum.bind(null, 1);  // Bind the first argument to 1
> succ(2)  // => 3: x is bound to 1, and we pass 2 for the y argument
> function f(y,z) { return this.x + y + z; }
> let g = f.bind({x: 1}, 2);     // Bind this and y
> g(3)     // => 6: this.x is bound to 1, y is bound to 2 and z is 3
> ```
> `bind()` 返回函数的 `name` 属性 = 原函数 `name` 前面加 **`"bound "`** 前缀。

##### 8.7.6 The toString() Method（p230）

规范要求返回**符合函数声明语句语法**的字符串；实践中多数实现返回**完整源码**；内置函数通常返回含 `[native code]` 的字符串。

##### 8.7.7 The Function() Constructor（p230）

```javascript
const f = new Function("x", "y", "return x*y;");
// 大体等价于
const f = function(x, y) { return x*y; };
```

- 参数全是字符串：**最后一个是函数体**（可含任意语句，分号分隔），**其余都是形参名**；无形参时只传一个（函数体）字符串。
- 与函数字面量一样，**创建匿名函数**（构造函数没有提供名字的入口）。

> [!warning] Function() 构造器的三个坑
> 1. 允许**运行时动态创建并编译**函数（这也是 `eval()` 类风险来源）。
> 2. **每次调用都会重新解析函数体并创建新函数对象**——放在循环或高频函数里会很低效；而循环内的嵌套函数/函数表达式不会每次重编译。
> 3. **不使用词法作用域**：它创建的函数总是被当作**顶层函数**编译。
>    ```javascript
>    let scope = "global";
>    function constructFunction() {
>        let scope = "local";
>        return new Function("return scope");  // Doesn't capture local scope!
>    }
>    // This line returns "global" because the function returned by the
>    // Function() constructor does not use the local scope.
>    constructFunction()()  // => "global"
>    ```
> 定位：**全局作用域版的 `eval()`**（另见 §4.12.2），在自己的私有作用域里定义新变量和函数。基本用不上。

#### 8.8 Functional Programming（p231）

> [!note] 章定位
> JS 不是 Lisp/Haskell 那样的函数式语言，但**能把函数当对象操作** ⇒ 可以用函数式技法。`map()` / `reduce()` 尤其契合。
> Flanagan 明确说：本节是**开阔思路的探索**，不是推荐风格。

##### 8.8.1 Processing Arrays with Functions（p231）

同一份统计（均值 + 标准差）的两种写法对比：

```javascript
// 非函数式
let data = [1,1,3,5,5];  // This is our array of numbers
// The mean is the sum of the elements divided by the number of elements
let total = 0;
for(let i = 0; i < data.length; i++) total += data[i];
let mean = total/data.length;  // mean == 3; The mean of our data is 3
// To compute the standard deviation, we first sum the squares of
// the deviation of each element from the mean.
total = 0;
for(let i = 0; i < data.length; i++) {
    let deviation = data[i] - mean;
    total += deviation * deviation;
}
let stddev = Math.sqrt(total/(data.length-1));  // stddev == 2

// 函数式（数组方法版）
const sum = (x,y) => x+y;
const square = x => x*x;
let data = [1,1,3,5,5];
let mean = data.reduce(sum)/data.length;  // mean == 3
let deviations = data.map(x => x-mean);
let stddev = Math.sqrt(deviations.map(square).reduce(sum)/(data.length-1));
// stddev  // => 2
```

再把方法"提升"成自由函数：

```javascript
const map = function(a, ...args) { return a.map(...args); };
const reduce = function(a, ...args) { return a.reduce(...args); };

const sum = (x,y) => x+y;
const square = x => x*x;
let data = [1,1,3,5,5];
let mean = reduce(data, sum)/data.length;
let deviations = map(data, x => x-mean);
let stddev = Math.sqrt(reduce(map(deviations, square), sum)/(data.length-1));
// stddev  // => 2
```

> [!tip] `[1,1,3,5,5]` 上的结论：`mean === 3`、`stddev === 2`（样本标准差，除以 `n-1`）。

##### 8.8.2 Higher-Order Functions（p233）

**高阶函数**：以一个或多个函数为实参，**返回一个新函数**的函数。

```javascript
// This higher-order function returns a new function that passes its
// arguments to f and returns the logical negation of f's return value;
function not(f) {
    return function(...args) {             // Return a new function
        let result = f.apply(this, args);  // that calls f
        return !result;                    // and negates its result.
    };
}
const even = x => x % 2 === 0; // A function to determine if a number is even
const odd = not(even);         // A new function that does the opposite
[1,1,3,5,5].every(odd)         // => true: every element of the array is odd

// Return a function that expects an array argument and applies f to
// each element, returning the array of return values.
// Contrast this with the map() function from earlier.
function mapper(f) {
    return a => map(a, f);
}
const increment = x => x+1;
const incrementAll = mapper(increment);
incrementAll([1,2,3])  // => [2,3,4]

// Return a new function that computes f(g(...)).
// The returned function h passes all of its arguments to g, then passes
// the return value of g to f, then returns the return value of f.
// Both f and g are invoked with the same this value as h was invoked with.
function compose(f, g) {
    return function(...args) {
        // We use call for f because we're passing a single value and
        // apply for g because we're passing an array of values.
        return f.call(this, g.apply(this, args));
    };
}
const sum = (x,y) => x+y;
const square = x => x*x;
compose(square, sum)(2,3)  // => 25; the square of the sum
```

> [!note] `map(a, f)` vs `mapper(f)`
> `map` 是**(数组, 函数) → 结果数组**；`mapper` 是**函数 → (数组 → 结果数组)**。`mapper` 做的是"先固定函数，稍后再喂数组"，这是典型的柯里化/偏应用思维。
> `compose` 里 `f.call(this, g.apply(this, args))`：`call` 因为只传一个值，`apply` 因为传的是数组——两个 `this` 都透传，保证 `f`、`g`、`h` 的调用上下文一致。

##### 8.8.3 Partial Application of Functions（p234）

| 函数 | 绑定方向 | 实参拼装 |
|---|---|---|
| `f.bind(ctx, ...)` | **左侧** | `[...outerArgs, ...innerArgs]` |
| `partialLeft(f, ...outerArgs)` | 左侧 | `[...outerArgs, ...innerArgs]` |
| `partialRight(f, ...outerArgs)` | 右侧 | `[...innerArgs, ...outerArgs]` |
| `partial(f, ...outerArgs)` | **模板式**（`undefined` 占位） | 用 innerArgs 依次填空位，再把剩余的追加到末尾 |

```javascript
// The arguments to this function are passed on the left
function partialLeft(f, ...outerArgs) {
    return function(...innerArgs) { // Return this function
        let args = [...outerArgs, ...innerArgs]; // Build the argument list
        return f.apply(this, args);              // Then invoke f with it
    };
}
// The arguments to this function are passed on the right
function partialRight(f, ...outerArgs) {
    return function(...innerArgs) {  // Return this function
        let args = [...innerArgs, ...outerArgs]; // Build the argument list
        return f.apply(this, args);              // Then invoke f with it
    };
}
// The arguments to this function serve as a template. Undefined values
// in the argument list are filled in with values from the inner set.
function partial(f, ...outerArgs) {
    return function(...innerArgs) {
        let args = [...outerArgs]; // local copy of outer args template
        let innerIndex=0;          // which inner arg is next
        // Loop through the args, filling in undefined values from inner args
        for(let i = 0; i < args.length; i++) {
            if (args[i] === undefined) args[i] = innerArgs[innerIndex++];
        }
        // Now append any remaining inner arguments
        args.push(...innerArgs.slice(innerIndex));
        return f.apply(this, args);
    };
}
// Here is a function with three arguments
const f = function(x,y,z) { return x * (y - z); };
// Notice how these three partial applications differ
partialLeft(f, 2)(3,4)         // => -2: Bind first argument: 2 * (3 - 4)
partialRight(f, 2)(3,4)        // =>  6: Bind last argument: 3 * (4 - 2)
partial(f, undefined, 2)(3,4)  // => -6: Bind middle argument: 3 * (2 - 4)
```

组合起来用：

```javascript
const increment = partialLeft(sum, 1);
const cuberoot = partialRight(Math.pow, 1/3);
cuberoot(increment(26))  // => 3

const not = partialLeft(compose, x => !x);
const even = x => x % 2 === 0;
const odd = not(even);
const isNumber = not(isNaN);
odd(3) && isNumber(2)  // => true

// sum() and square() functions are defined above. Here are some more:
const product = (x,y) => x*y;
const neg = partial(product, -1);
const sqrt = partial(Math.pow, undefined, .5);
const reciprocal = partial(Math.pow, undefined, neg(1));
// Now compute the mean and standard deviation.
let data = [1,1,3,5,5];   // Our data
let mean = product(reduce(data, sum), reciprocal(data.length));
let stddev = sqrt(product(reduce(map(data,
                                     compose(square,
                                             partial(sum, neg(mean)))),
                                 sum),
                          reciprocal(sum(data.length,neg(1)))));
[mean, stddev]  // => [3, 2]
```

> [!question] 值得思考：这种"极端函数式"值得学吗？
> Flanagan 的原话：这段代码**全是函数调用，没有一个运算符**，括号多到"开始像 Lisp 了"。**他并不主张在 JS 里这么写**，但这是理解函数能力边界的好练习。

##### 8.8.4 Memoization（p235）

§8.4.1 的 `factorial()` 缓存属于**记忆化（memoization）**。通用的高阶版本：

```javascript
// Return a memoized version of f.
// It only works if arguments to f all have distinct string representations.
function memoize(f) {
    const cache = new Map();  // Value cache stored in the closure.
    return function(...args) {
        // Create a string version of the arguments to use as a cache key.
        let key = args.length + args.join("+");
        if (cache.has(key)) {
            return cache.get(key);
        } else {
            let result = f.apply(this, args);
            cache.set(key, result);
            return result;
        }
    };
}
```

```javascript
// Return the Greatest Common Divisor of two integers using the Euclidian
// algorithm: http://en.wikipedia.org/wiki/Euclidean_algorithm
function gcd(a,b) {  // Type checking for a and b has been omitted
    if (a < b) {           // Ensure that a >= b when we start
        [a, b] = [b, a];   // Destructuring assignment to swap variables
    }
    while(b !== 0) {       // This is Euclid's algorithm for GCD
        [a, b] = [b, a%b];
    }
    return a;
}
const gcdmemo = memoize(gcd);
gcdmemo(85, 187)  // => 17
// Note that when we write a recursive function that we will be memoizing,
// we typically want to recurse to the memoized version, not the original.
const factorial = memoize(function(n) {
    return (n <= 1) ? 1 : n * factorial(n-1);
});
factorial(5)      // => 120: also caches values for 4, 3, 2 and 1.
```

> [!warning] memoize 的两个前提
> 1. **缓存键用 `args.length + args.join("+")`** 这种字符串化方案，只在"各实参都有**互不相同的字符串表示**"时才正确（否则会串键）。
> 2. **递归函数要递归到被记忆化的那个版本**（代码里的 `factorial` 引用的是 `memoize` 返回的函数），否则中间结果不会进缓存。
> 3. `cache` 存在闭包里 ⇒ 每个 `memoize(f)` 调用都有独立缓存，且外部改不到。

#### 8.9 Summary（p237）

> [!abstract] 第 8 章要点清单
> - 函数可用 `function` 关键字定义，也可用 ES6 `=>` 箭头语法。
> - 函数可以被调用；可以当方法用，也可以当构造器用。
> - ES6 允许：为可选形参定义默认值、用 rest 参数把多个实参收集成数组、把对象/数组实参**解构**成形参。
> - 可用 `...` 展开运算符把数组或其他可迭代对象的元素作为实参传入。
> - **定义在外层函数内并被其返回的函数，保留对其词法作用域的访问**，因而能读写外层函数内定义的变量 —— 这就是 **闭包**，值得吃透。
> - 函数是可被程序操纵的对象，这使函数式编程风格成为可能。

### 第 9 章 Classes（p239）

> [!tip] 本章定位
> 第 6 章把每个对象看成**一组独特的属性**；而常常需要定义**共享某些属性的一类对象**：实例各自持有状态属性，行为（方法）则由类定义、被所有实例共享。
> 关键是：**JS 的类用的是基于原型的继承** —— 两个对象从同一个 **原型** 继承属性（通常是函数值属性/方法），就说它们是同一个类的实例。
> 必读前置：§6.2.3、§6.3.2（原型与继承）、§4.6 / §6.2.2 / §8.2.3（构造器）。
>
> [!warning] 别把 JS 类当成 Java/C++ 的类
> 语法上有相似之处，也能模拟很多"经典类"特性，但**JS 的类 + 原型继承机制与 Java 的类 + 类继承机制本质不同**。先接受这一点再往下读。
> 学习路线：本章**先讲旧式写法**（更能看清底层发生了什么），再切到 ES6 `class` 语法。

#### 9.1 Classes and Prototypes（p239）

**类 = 从同一个原型对象继承属性的一组对象**，所以**原型对象就是类的核心特征**。

用 `Object.create()` + 工厂函数就能定义类。**Example 9-1. A simple JavaScript class：**

```javascript
// This is a factory function that returns a new range object.
function range(from, to) {
    // Use Object.create() to create an object that inherits from the
    // prototype object defined below.  The prototype object is stored as
    // a property of this function, and defines the shared methods (behavior)
    // for all range objects.
    let r = Object.create(range.methods);
    // Store the start and end points (state) of this new range object.
    // These are noninherited properties that are unique to this object.
    r.from = from;
    r.to = to;
    // Finally return the new object
    return r;
}
// This prototype object defines methods inherited by all range objects.
range.methods = {
    // Return true if x is in the range, false otherwise
    // This method works for textual and Date ranges as well as numeric.
    includes(x) { return this.from <= x && x <= this.to; },
    // A generator function that makes instances of the class iterable.
    // Note that it only works for numeric ranges.
    *[Symbol.iterator]() {
        for(let x = Math.ceil(this.from); x <= this.to; x++) yield x;
    },
    // Return a string representation of the range
    toString() { return "(" + this.from + "..." + this.to + ")" + ")".slice(0,-1); }
};
// Here are example uses of a range object.
let r = range(1,3);      // Create a range object
r.includes(2)            // => true: 2 is in the range
r.toString()             // => "(1...3)"
[...r]                   // => [1, 2, 3]; convert to an array via iterator
```

> [!note] 语料校正
> 原书 `toString()` 一行语料显示为 `toString() { return "(" + this.from + "..." + this.to + ")" + ")"; }`，多出一个拼接项，输出会变成 `"(1...3))"`。按原书正文给出的结果 `r.toString() // => "(1...3)"`，正确写法应为：
> `toString() { return "(" + this.from + "..." + this.to + ")"; }`

> [!abstract] Example 9-1 的五个要点
> 1. `range()` 是**工厂函数**（不是构造器：自己创建对象并 `return`）。
> 2. 原型对象挂在 `range.methods` 上——**纯粹图方便，没有任何特殊/惯用含义**。
> 3. `from`、`to` 是**非继承的、每个实例独有的状态属性**，在工厂函数里初始化。
> 4. `range.methods` 用的是 **ES6 方法简写语法**（§6.10.5），所以看不到 `function` 关键字。
> 5. `*[Symbol.iterator]()` 是**计算属性名**（§6.10.2）+ **`*` 标记的 **生成器** 函数**，让 Range 实例可以被 `for/of` 和 `...` 消费（详见第 12 章）。
>
> 共享方法里一律用 `this` 引用"通过其被调用的那个对象"来访问 `from`/`to` —— **这是任何类的方法的根本特征**。

#### 9.2 Classes and Constructors（p242）

Example 9-1 不是惯用写法，因为**没有构造器**。构造器是专为初始化新对象设计的函数，用 `new` 调用（§8.2.3）：

- `new` **自动创建**新对象 ⇒ 构造器只需初始化状态（**不创建、不返回**对象）。
- **关键特性：构造器的 `prototype` 属性被用作新对象的原型。**
- 由此澄清 §6.2.3 的伏笔：**是函数对象才有 `prototype` 属性** ⇒ 用同一构造器创建的对象都继承同一对象 ⇒ **同属一个 类**。

**Example 9-2. A Range class using a constructor**

```javascript
// This is a constructor function that initializes new Range objects.
// Note that it does not create or return the object. It just initializes this.
function Range(from, to) {
    // Store the start and end points (state) of this new range object.
    // These are noninherited properties that are unique to this object.
    this.from = from;
    this.to = to;
}
// All Range objects inherit from this object.
// Note that the property name must be "prototype" for this to work.
Range.prototype = {
    // Return true if x is in the range, false otherwise
    // This method works for textual and Date ranges as well as numeric.
    includes: function(x) { return this.from <= x && x <= this.to; },
    // A generator function that makes instances of the class iterable.
    // Note that it only works for numeric ranges.
    [Symbol.iterator]: function*() {
        for(let x = Math.ceil(this.from); x <= this.to; x++) yield x;
    },
    // Return a string representation of the range
    toString: function() { return "(" + this.from + "..." + this.to + ")"; }
};
// Here are example uses of this new Range class
let r = new Range(1,3);   // Create a Range object; note the use of new
r.includes(2)             // => true: 2 is in the range
r.toString()              // => "(1...3)"
[...r]                    // => [1, 2, 3]; convert to an array via iterator
```

> [!note] 为什么还要学旧写法
> 即使 `class` 已被广泛支持，**存量老代码大量使用这种写法**；而且搞懂它，你才明白用 `class` 关键字时"引擎盖下"发生了什么。
> 关键差异：属性名**必须**叫 `prototype`（工厂写法里叫 `methods` 只是自选）；生成器写作 `[Symbol.iterator]: function*() {}`（对象字面量里不能用 `*` 前缀简写）。

> [!abstract] Example 9-1（工厂） vs Example 9-2（构造器）逐项对比
>
> | 维度 | 9-1 工厂函数 `range()` | 9-2 构造器 `Range()` |
> |---|---|---|
> | 命名 | 小写开头（普通函数约定） | **大写开头**（构造器约定：构造器在某种意义上定义了类，类名首字母大写） |
> | 调用方式 | 普通函数调用（§8.2.1），**不用 `new`** | **构造器调用（§8.2.3），必须用 `new`** |
> | 创建对象 | 自己 `Object.create(range.methods)` 并 `return` | **不创建也不返回**；`new` 在构造器被调用前就自动建好对象，构造器内通过 `this` 访问 |
> | 原型存放位置 | `range.methods`（描述性好但**任意**） | `Range.prototype`（**强制**，构造器调用自动用它作新对象的原型） |
> | 方法定义 | ES6 简写 `includes(x) {}` / `*[Symbol.iterator]() {}` | 显式 `includes: function(x){}` / `[Symbol.iterator]: function*(){}` |
> | 方法实现 | 完全相同 | 完全相同 |
>
> [!note] 为什么要有"首字母大写"这条约定
> 构造器调用与普通函数调用**差异极大**（是否自动建对象、`this` 指向、返回值），构造器按普通函数调用通常不能正常工作。大写命名能提醒程序员"这里要加 `new`"。

##### new.target：在函数体内判断"是不是被当构造器调用"

- `new.target` **有定义** ⇒ 函数是以 `new` 关键字作为构造器被调用的。
- `new.target` 为 `undefined` ⇒ 是被当普通函数调用的。
- §9.5 讲子类时会看到：`new.target` **不一定**指向它所在的那个构造器，也可能指向某个子类的构造器函数。

```javascript
function C() {
    if (!new.target) return new C();
    // initialization code goes here
}
```

> [!warning] 这个技巧只对"老式"构造器有效
> **用 `class` 关键字创建的类，其构造器不允许不以 `new` 调用**（直接抛错）。上面的 `if (!new.target) return new C();` 兼容写法只适用于函数式构造器。
> `Error()`、`TypeError()` 等内置错误构造器就是"带不带 `new` 都行"的典型。

> [!warning] 构造器和方法都**不能**用箭头函数定义
> 回顾 §8.1.3：① 箭头函数**没有 `prototype` 属性**，不能当构造器；② 箭头函数的 `this` 从定义处继承，**不按"通过哪个对象被调用"来设定**——而方法的根本特征正是用 `this` 指代被调用的实例。
> 好消息：**ES6 `class` 语法不允许用箭头函数定义方法**，用 `class` 时不会误踩。

##### 9.2.1 Constructors, Class Identity, and instanceof（p244）

> [!abstract] 原型才是类的身份，构造器不是
> 原型对象对**类的身份**是根本性的：**两个对象同属一个类 ⟺ 它们从同一个原型对象继承。**
> 构造器只是**初始化新对象状态**，并不根本：两个构造器的 `prototype` 属性**可以指向同一个原型对象**，那么它们创建的实例就同属一个类。
> 但构造器是**类的公开门面**：类名通常取自构造器名，且 `instanceof` 的右操作数就是构造器。

```javascript
r instanceof Range   // => true: r inherits from Range.prototype
```

- 语义（回顾 §4.9.4）：`o instanceof C` 求值规则是 **`o` 是否继承自 `C.prototype`**；**继承可以是间接的**（`o` 继承的对象再继承……最终到 `C.prototype`，仍为 `true`）。
- **技术上 `instanceof` 并不检查 `r` 是否真由 `Range` 构造器初始化过**。

```javascript
function Strange() {}
Strange.prototype = Range.prototype;
new Strange() instanceof Range   // => true
```

> [!warning] `instanceof` 的"假阳性"
> 上例中 `new Strange()` 会被 `instanceof Range` 判为 `true`，但它**并不能当 Range 用**（`from`/`to` 没被初始化）。
> 想直接测原型链而不用构造器当中介，用 **`isPrototypeOf()`**：
> ```javascript
> range.methods.isPrototypeOf(r);  // range.methods is the prototype object.
> ```
> 这正是 Example 9-1 那种**没有构造器的类**该用的检测方式。

##### 9.2.2 The constructor Property（p246）

Example 9-2 用一个新的对象字面量**整体覆盖**了 `Range.prototype`。其实不必新建对象——

- 任何**普通 JS 函数**（排除箭头函数、**生成器** 函数、async 函数）都能当构造器，构造器调用需要 `prototype` 属性 ⇒ **每个普通函数都自动带有 `prototype` 属性**。
- 该属性的值是一个对象，里面有**唯一一个、不可枚举的 `constructor` 属性**，其值就是函数对象本身。

```javascript
let F = function() {}; // This is a function object.
let p = F.prototype;   // This is the prototype object associated with F.
let c = p.constructor; // This is the function associated with the prototype.
c === F                // => true: F.prototype.constructor === F for any F

let o = new F();      // Create an object o of class F
o.constructor === F   // => true: the constructor property specifies the class
```

> [!info] 建议复习原书图表：第 246 页 - 图 9-1「A constructor function, its prototype, and instances」
> 四者关系：构造器函数 →（`.prototype`）→ 原型对象 →（`.constructor` 反向引用）→ 构造器函数；实例 →（内部原型指针）→ 原型对象。
> 因为构造器是类的公开身份，`constructor` 属性就**给出了对象所属的类**。

> [!warning] 整体覆盖 prototype 会丢掉 constructor
> Example 9-2 的 `Range.prototype = {...}` 覆盖掉了预定义原型对象，**新对象没有 `constructor` 属性** ⇒ `Range` 实例拿不到 `constructor`。
> 两种补救：① 在新原型对象里显式写回；② **别整体覆盖**，改成逐个往预定义原型对象上加方法。
> ```javascript
> Range.prototype = {
>     constructor: Range,  // Explicitly set the constructor back-reference
>     /* method definitions go here */
> };
>
> // Extend the predefined Range.prototype object so we don't overwrite
> // the automatically created Range.prototype.constructor property.
> Range.prototype.includes = function(x) {
>     return this.from <= x && x <= this.to;
> };
> Range.prototype.toString = function() {
>     return "(" + this.from + "..." + this.to + ")";
> };
> ```
> 注（原书脚注 1）：**ES5 `Function.bind()` 返回的函数没有自己的 `prototype` 属性**；但被当构造器调用时，会使用其底层函数的 prototype。

#### 9.3 Classes with the class Keyword（p247）

类从 JS 第一版就存在，ES6 才终于有了专属语法。**Example 9-3. The Range class rewritten using class：**

```javascript
class Range {
    constructor(from, to) {
        // Store the start and end points (state) of this new range object.
        // These are noninherited properties that are unique to this object.
        this.from = from;
        this.to = to;
    }
    // Return true if x is in the range, false otherwise
    // This method works for textual and Date ranges as well as numeric.
    includes(x) { return this.from <= x && x <= this.to; }
    // A generator function that makes instances of the class iterable.
    // Note that it only works for numeric ranges.
    *[Symbol.iterator]() {
        for(let x = Math.ceil(this.from); x <= this.to; x++) yield x;
    }
    // Return string representation of the range
    toString() { return `(${this.from}...${this.to})`; }
}
// Here are example uses of this new Range class
let r = new Range(1,3);   // Create a Range object
r.includes(2)             // => true: 2 is in the range
r.toString()              // => "(1...3)"
[...r]                    // => [1, 2, 3]; convert to an array via iterator
```

> [!abstract] 最重要的一句话
> **Example 9-2 与 9-3 定义的类工作方式完全相同。** `class` 关键字**没有改变 JS 基于原型的类的根本性质**；用 `class` 写出的 `Range` **仍然是一个构造器函数**。新语法干净方便，但最佳理解是：它是 Example 9-2 那套更根本机制的**语法糖（syntactic sugar）**。

**class 语法要点：**

| 要点 | 说明 |
|---|---|
| 声明形式 | `class` 关键字 + 类名 + 花括号类体 |
| 方法定义 | 用**对象字面量方法简写**（同 Example 9-1），**省略 `function` 关键字** |
| 分隔符 | **方法之间不用逗号**（与对象字面量的关键区别之一） |
| 类体 ≠ 对象字面量 | 类体**不支持** `名/值对` 形式的属性定义 |
| `constructor` | 用该关键字定义构造器函数；但**定义出来的函数并不叫 "constructor"**。`class` 声明语句定义新变量 `Range`，把这个特殊构造器函数赋给它 |
| 可省略 | 不需要初始化时可**省略 `constructor`**，会隐式创建一个空构造器 |

**`extends` 创建子类：**

```javascript
// A Span is like a Range, but instead of initializing it with
// a start and an end, we initialize it with a start and a length
class Span extends Range {
    constructor(start, length) {
        if (length >= 0) {
            super(start, start + length);
        } else {
            super(start + length, start);
        }
    }
}
```
（`extends` 与 `super` 详见 §9.5。）

**class 也有表达式形式：**

```javascript
let Square = class { constructor(x) { this.area = x * x; } };
new Square(3).area  // => 9
```

- 与函数定义表达式一样，类定义表达式**可带一个可选类名**；若提供，该名字**只在类体内部可见**。
- 类定义表达式用得少，典型场景是**写一个接收类、返回子类的函数**。

> [!warning] 两条从 class 语法看不出来、但必须知道的事
> 1. **类体内所有代码隐式处于严格模式**（§5.6.3），即使没写 `"use strict"`。后果：类体内不能用八进制整数字面量、不能用 `with`；忘声明变量更容易直接报语法错误。
> 2. **class 声明不会"提升"（hoisted）**。函数声明（§8.1.1）表现得好像被移到所在文件/函数顶部，可以先调用后定义；**class 声明没有这个行为 —— 声明之前不能实例化该类。**

##### 9.3.1 Static Methods（p249）

在类体里给方法声明加 `static` 前缀即可。**静态方法被定义为构造器函数的属性，而不是原型对象的属性。**

```javascript
static parse(s) {
    let matches = s.match(/^\((\d+)\.\.\.(\d+)\)$/);
    if (!matches) {
        throw new TypeError(`Cannot parse Range from "${s}".`)
    }
    return new Range(parseInt(matches[1]), parseInt(matches[2]));
}
// The method defined by this code is Range.parse(), not Range.prototype.parse(),
// and you must invoke it through the constructor, not through an instance:
let r = Range.parse('(1...10)'); // Returns a new Range object
r.parse('(1...10)');             // TypeError: r.parse is not a function
```

> [!note] 术语与用法
> 静态方法有时被称为 **class methods**（类方法），以便与在实例上调用的**实例方法**对照。
> 因为静态方法是在**构造器**上调用、而非某个具体实例，**在静态方法里用 `this` 几乎从不合理**。

##### 9.3.2 Getters, Setters, and other Method Forms（p250）

- 类体里可以像对象字面量一样定义 getter / setter（§6.10.6），**唯一区别：getter/setter 后面不加逗号**。
- **对象字面量允许的所有简写方法定义语法，类体里都允许**：生成器方法（`*` 前缀）、计算名方法（`[expr]()`）。
- Example 9-3 里的 `*[Symbol.iterator]() {...}` 就是**计算名的生成器方法**，它使 Range 类可迭代。

##### 9.3.3 Public, Private, and Static Fields（p250）

> [!note] ES6 的限制
> ES6 只允许定义**方法**（含 getter/setter/生成器）和**静态方法**，**没有定义字段（field，即"属性"的 OO 同义词）的语法**。
> - 实例字段 ⇒ 只能在构造器函数或某个方法里定义。
> - 静态字段 ⇒ 只能在**类体之外、类定义之后**定义。

**尚未标准化（截至 2020 年初）但已在推进的扩展语法**：Chrome 已支持，Firefox 部分支持（仅 public 实例字段）。React + Babel 用户已广泛使用 public 实例字段语法。

```javascript
// 旧写法：字段在构造器里初始化
class Buffer {
    constructor() {
        this.size = 0;
        this.capacity = 4096;
        this.buffer = new Uint8Array(this.capacity);
    }
}
// 新字段语法：初始化代码移到类体里
class Buffer {
    size = 0;
    capacity = 4096;
    buffer = new Uint8Array(this.capacity);
}
```

> [!tip] 新字段语法的细节
> - 那段初始化代码**仍然作为构造器的一部分运行**（没定义构造器时，就在隐式创建的构造器里初始化）。
> - 赋值**左侧**的 `this.` 前缀没了，但**右侧引用这些字段时仍必须写 `this.`**。
> - 可以只写字段名 + 分号来**声明而不初始化** ⇒ 初值为 `undefined`；但**更好的风格是给所有类字段显式写出初值**。
> - 视觉效果上的意义：有了 `=` 和 `;` 而不是 `:` 和 `,`，**类体明显不再是对象字面量**了。

**私有实例字段 `#name`：**

```javascript
class Buffer {
    #size = 0;
    get size() { return this.#size; }
}
```

- 字段名以 `#` 开头（`#` 通常不是合法标识符字符）⇒ 该字段**只能在类体内使用（带 `#` 前缀）**，类体外的代码**不可见、不可访问，因而不可变**。
- 用 `getter` 提供只读访问是典型组合。
- **私有字段必须先用这套字段语法声明，才能使用**；不能直接在构造器里 `this.#size = 0;` 而不在类体里"声明"。

**静态字段（`static` + 字段名）：**

```javascript
static integerRangePattern = /^\((\d+)\.\.\.(\d+)\)$/;
static parse(s) {
    let matches = s.match(Range.integerRangePattern);
    if (!matches) {
        throw new TypeError(`Cannot parse Range from "${s}".`)
    }
    return new Range(parseInt(matches[1]), matches[2]);
}
```

> [!note] 静态字段创建在**构造器函数**上，而不是实例上。想只在类内可访问，就改成私有静态字段，例如 `#pattern`。

##### 9.3.4 Example: A Complex Number Class（p252）

**Example 9-4. Complex.js: a complex number class**

```javascript
/**
 * Instances of this Complex class represent complex numbers.
 * Recall that a complex number is the sum of a real number and an
 * imaginary number and that the imaginary number i is the square root of -1.
 */
class Complex {
    // Once class field declarations are standardized, we could declare
    // private fields to hold the real and imaginary parts of a complex number
    // here, with code like this:
    //
    // #r = 0;
    // #i = 0;
    // This constructor function defines the instance fields r and i on every
    // instance it creates. These fields hold the real and imaginary parts of
    // the complex number: they are the state of the object.
    constructor(real, imaginary) {
        this.r = real;       // This field holds the real part of the number.
        this.i = imaginary;  // This field holds the imaginary part.
    }
    // Here are two instance methods for addition and multiplication
    // of complex numbers. If c and d are instances of this class, we
    // might write c.plus(d) or d.times(c)
    plus(that) {
        return new Complex(this.r + that.r, this.i + that.i);
    }
    times(that) {
        return new Complex(this.r * that.r - this.i * that.i,
                           this.r * that.i + this.i * that.r);
    }
    // And here are static variants of the complex arithmetic methods.
    // We could write Complex.sum(c,d) and Complex.product(c,d)
    static sum(c, d) { return c.plus(d); }
    static product(c, d) { return c.times(d); }
    // These are some instance methods that are defined as getters
    // so they're used like fields. The real and imaginary getters would
    // be useful if we were using private fields this.#r and this.#i
    get real() { return this.r; }
    get imaginary() { return this.i; }
    get magnitude() { return Math.hypot(this.r, this.i); }
    // Classes should almost always have a toString() method
    toString() { return `{${this.r},${this.i}}`; }
    // It is often useful to define a method for testing whether
    // two instances of your class represent the same value
    equals(that) {
        return that instanceof Complex &&
            this.r === that.r &&
            this.i === that.i;
    }
    // Once static fields are supported inside class bodies, we could
    // define a useful Complex.ZERO constant like this:
    // static ZERO = new Complex(0,0);
}
// Here are some class fields that hold useful predefined complex numbers.
Complex.ZERO = new Complex(0,0);
Complex.ONE = new Complex(1,0);
Complex.I = new Complex(0,1);
```

```javascript
let c = new Complex(2, 3);     // Create a new object with the constructor
let d = new Complex(c.i, c.r); // Use instance fields of c
c.plus(d).toString()           // => "{5,5}"; use instance methods
c.magnitude                    // => Math.hypot(2,3); use a getter function
Complex.product(c, d)          // => new Complex(0, 13); a static method
Complex.ZERO.toString()        // => "{0,0}"; a static property
```

> [!note] 复数乘法公式（供复习）
> $(a+bi)(c+di) = (ac - bd) + (ad + bc)i$ —— 对应 `times()` 里的两行。
> 模长 `magnitude = Math.hypot(r, i)`，即 $\sqrt{r^2 + i^2}$。

#### 9.4 Adding Methods to Existing Classes（p254）

> [!abstract] 原型继承是**动态**的
> 对象从其原型继承属性，**即使原型的属性在对象创建之后才改变**也能继承到 ⇒ **只要给原型对象加新方法，就能扩充 JS 类**。

```javascript
// Return a complex number that is the complex conjugate of this one.
Complex.prototype.conj = function() { return new Complex(this.r, -this.i); };
```

内置类的原型对象同样是开放的 —— 可以给 number、string、array、function 等加方法（polyfill 的原理）：

```javascript
// If the new String method startsWith() is not already defined...
if (!String.prototype.startsWith) {
    // ...then define it like this using the older indexOf() method.
    String.prototype.startsWith = function(s) {
        return this.indexOf(s) === 0;
    };
}
// Invoke the function f this many times, passing the iteration number
// For example, to print "hello" 3 times:
//     let n = 3;
//     n.times(i => { console.log(`hello ${i}`); });
Number.prototype.times = function(f, context) {
    let n = this.valueOf();
    for(let i = 0; i < n; i++) f.call(context, i);
};
```

> [!warning] 别给内置类型（尤其 Object.prototype）加方法
> 给内置类型原型加方法**普遍被认为是坏主意**：将来新版本 JS 定义了同名方法，就会造成混淆与兼容问题。
> 加到 `Object.prototype` 更是**永远不该做** —— 那样所有对象都能看到，而且**这些属性对 `for/in` 循环可见**（除非用 `Object.defineProperty()` [§14.1] 把它设成不可枚举）。

#### 9.5 Subclasses（p255）

> [!tip] 本节路线
> ① 先讲**前 ES6 的老式子类写法**；② 再用 `class` + `extends` + `super`；③ 然后是"**避免用子类、改用对象组合**"；④ 最后是一个**Set 类层次结构**的完整示例，演示如何用**抽象类**把接口与实现分离。

**术语**：`B` extends/subclass `A` ⇒ `A` 是**超类（superclass）**，`B` 是**子类（subclass）**。B 的实例继承 A 的方法；B 可定义自己的方法，其中一些可能**覆盖（override）**A 的同名方法。B 的覆盖方法常常需要**调用 A 的被覆盖方法**；同理，子类构造器 `B()` 通常必须调用超类构造器 `A()` 以保证实例被完整初始化。

##### 9.5.1 Subclasses and Prototypes（p255）

需求：定义 `Span` 作为 Example 9-2 `Range` 的子类 —— 用法同 Range，但用**起点 + 跨度（span）**而非起点 + 终点来初始化。`Span` 实例**也是 `Range` 超类的实例**：它从 `Span.prototype` 继承定制的 `toString()`，同时必须从 `Range.prototype` 继承 `includes()` 等方法。

**Example 9-5. Span.js: a simple subclass of Range**

```javascript
// This is the constructor function for our subclass
function Span(start, span) {
    if (span >= 0) {
        this.from = start;
        this.to = start + span;
    } else {
        this.to = start;
        this.from = start + span;
    }
}
// Ensure that the Span prototype inherits from the Range prototype
Span.prototype = Object.create(Range.prototype);
// We don't want to inherit Range.prototype.constructor, so we
// define our own constructor property.
Span.prototype.constructor = Span;
// By defining its own toString() method, Span overrides the
// toString() method that it would otherwise inherit from Range.
Span.prototype.toString = function() {
    return `(${this.from}... +${this.to - this.from})`;
};
```

> [!abstract] 子类机制的全部秘密就在这一行
> ```javascript
> Span.prototype = Object.create(Range.prototype);
> ```
> 用 `Span()` 构造器创建的对象继承自 `Span.prototype`；而我们把这个对象做成**继承自 `Range.prototype`** ⇒ Span 对象**同时继承 `Span.prototype` 和 `Range.prototype`**。
> Flanagan 原话：**如果这一行你能看懂，你就明白 JS 里子类是怎么工作的了。**

> [!warning] 老式子类化的致命短板
> 上例中 `Span()` 构造器**重复设置**了 `from`/`to`（没调用 `Range()` 构造器），`Span.prototype.toString` 也**完全重写**而没调用 Range 的版本。
> 之所以能这么干，是因为**我们事先知道超类的实现细节**——这只是特例。
> 健壮的子类化机制必须允许**调用超类的方法和构造器**，而 **ES6 之前 JS 没有简单办法做到**。
> ⇒ 这就是 ES6 引入 **`super`** 关键字（配合 class 语法）要解决的问题（下一段）。

##### 9.5.2 Subclasses with extends and super（p257）

ES6 起，给类声明加一个 `extends` 子句即可建子类，**内置类也可以被继承**：

```javascript
// A trivial Array subclass that adds getters for the first and last elements.
class EZArray extends Array {
    get first() { return this[0]; }
    get last() { return this[this.length-1]; }
}
let a = new EZArray();
a instanceof EZArray  // => true: a is subclass instance
a instanceof Array    // => true: a is also a superclass instance.
a.push(1,2,3,4);      // a.length == 4; we can use inherited methods
a.pop()               // => 4: another inherited method
a.first               // => 1: first getter defined by subclass
a.last                // => 3: last getter defined by subclass
a[1]                  // => 2: regular array access syntax still works.
Array.isArray(a)      // => true: subclass instance really is an array
EZArray.isArray(a)    // => true: subclass inherits static methods, too!
```

> [!abstract] 两条原型链都要继承（这是 ES6 extends 的新能力）
> ```javascript
> // EZArray inherits instance methods because EZArray.prototype
> // inherits from Array.prototype
> Array.prototype.isPrototypeOf(EZArray.prototype) // => true
> // And EZArray inherits static methods and properties because
> // EZArray inherits from Array. This is a special feature of the
> // extends keyword and is not possible before ES6.
> Array.isPrototypeOf(EZArray) // => true
> ```
> ① **实例方法**：子类.prototype 继承自超类.prototype（老式写法也能做到）。
> ② **静态方法/属性**：`EZArray` 这个**函数本身**继承自 `Array` —— **这是 `extends` 关键字独有的特性，ES6 之前无法做到**。

**Example 9-6. TypedMap.js: a subclass of Map that checks key and value types**

```javascript
class TypedMap extends Map {
    constructor(keyType, valueType, entries) {
        // If entries are specified, check their types
        if (entries) {
            for(let [k, v] of entries) {
                if (typeof k !== keyType || typeof v !== valueType) {
                    throw new TypeError(`Wrong type for entry [${k}, ${v}]`);
                }
            }
        }
        // Initialize the superclass with the (type-checked) initial entries
        super(entries);
        // And then initialize this subclass by storing the types
        this.keyType = keyType;
        this.valueType = valueType;
    }
    // Now redefine the set() method to add type checking for any
    // new entries added to the map.
    set(key, value) {
        // Throw an error if the key or value are of the wrong type
        if (this.keyType && typeof key !== this.keyType) {
            throw new TypeError(`${key} is not of type ${this.keyType}`);
        }
        if (this.valueType && typeof value !== this.valueType) {
            throw new TypeError(`${value} is not of type ${this.valueType}`);
        }
        // If the types are correct, we invoke the superclass's version of
        // the set() method, to actually add the entry to the map. And we
        // return whatever the superclass method returns.
        return super.set(key, value);
    }
}
```

**设计说明：**

- 前两个参数是期望的 key/value 类型，应是 `typeof` 会返回的字符串，如 `"number"`、`"boolean"`。
- 第三个可选参数：`[key, value]` 数组组成的数组（或任意可迭代对象），指定初始条目。
- 顺序：① 先校验初始条目类型 ⇒ ② `super(entries)` 调用超类构造器（`Map()` 构造器正好接受一个 `[key,value]` 可迭代对象）⇒ ③ 再初始化子类自己的 `this.keyType` / `this.valueType`（供 `set()` 复用）。

> [!warning] 在构造器里使用 `super()` 的四条硬规则
> 1. 用 `extends` 定义的类，其构造器**必须**用 `super()` 调用超类构造器。
> 2. 子类**没定义构造器**时，会自动生成一个：它把接收到的所有值原样传给 `super()`。
> 3. **在调用 `super()` 之前，不能使用 `this` 关键字** —— 这条规则强制"超类先于子类完成初始化"。
> 4. `new.target`：普通函数（不带 `new` 调用）里为 `undefined`；构造器函数里是**被实际调用的构造器**。**子类构造器用 `super()` 调超类构造器时，超类构造器看到的 `new.target` 是子类构造器。** 设计良好的超类不该知道自己是否被继承，但用 `new.target.name` 打日志很有用。

> [!note] `super` 在方法里的语义与自由度
> 在方法上下文中，`super` **很像 `this`**：指向当前对象，但允许访问**超类中被覆盖的方法**。
> 与构造器不同：**覆盖方法并不被要求调用超类方法**；如果调，可以在覆盖方法的**开头、中间或结尾**任意位置调。

> [!tip] TypedMap 是私有字段的理想用例
> 现在写法下，用户可以改 `keyType`/`valueType` 来绕开类型检查。等私有字段（§9.3.3）普及后，应改成 `#keyType` / `#valueType`。

##### 9.5.3 Delegation Instead of Inheritance（p259）

> [!abstract] 面向对象格言：**favor composition over inheritance（优先使用组合而非继承）**
> `extends` 让建子类变容易，**但不意味着你应该建很多子类**。
> 想要复用另一个类的行为时，替代方案是：**让你的类创建一个那个类的实例，并在需要时委托（delegate）给它** —— 即**包装（wrapping）/ 组合（composition）**。
> 原书引用文献：Design Patterns（GoF, Addison-Wesley）、Effective Java（Joshua Bloch, Addison-Wesley）。

**思路演示（Histogram）**：想要一个"像 Set 但记录每个值被加入次数"的 `Histogram`。API 像 Set ⇒ 可能想继承 Set 加个 `count()`。但一想 `count()` 的实现，就发现它其实**更像 Map**（需要维护 值 → 次数 的映射）⇒ 改为**对外提供 Set 式 API，内部委托给一个 Map**。

**Example 9-7. Histogram.js: a Set-like class implemented with delegation**

```javascript
/**
 * A Set-like class that keeps track of how many times a value has
 * been added. Call add() and remove() like you would for a Set, and
 * call count() to find out how many times a given value has been added.
 * The default iterator yields the values that have been added at least
 * once. Use entries() if you want to iterate [value, count] pairs.
 */
class Histogram {
    // To initialize, we just create a Map object to delegate to
    constructor() { this.map = new Map(); }
    // For any given key, the count is the value in the Map, or zero
    // if the key does not appear in the Map.
    count(key) { return this.map.get(key) || 0; }
    // The Set-like method has() returns true if the count is non-zero
    has(key) { return this.count(key) > 0; }
    // The size of the histogram is just the number of entries in the Map.
    get size() { return this.map.size; }
    // To add a key, just increment its count in the Map.
    add(key) { this.map.set(key, this.count(key) + 1); }
    // Deleting a key is a little trickier because we have to delete
    // the key from the Map if the count goes back down to zero.
    delete(key) {
        let count = this.count(key);
        if (count === 1) {
            this.map.delete(key);
        } else if (count > 1) {
            this.map.set(key, count - 1);
        }
    }
    // Iterating a Histogram just returns the keys stored in it
    [Symbol.iterator]() { return this.map.keys(); }
    // These other iterator methods just delegate to the Map object
    keys() { return this.map.keys(); }
    values() { return this.map.values(); }
    entries() { return this.map.entries(); }
}
```

> [!note] 组合的代价与收益
> `Histogram()` 构造器只做一件事：创建一个 Map；绝大多数方法都是**一行委托**，实现非常简单。
> 代价：**Histogram 对象既不是 Set 的实例，也不是 Map 的实例**。
> 收益：它实现了常用的 Set 方法集；在 JS 这种**无类型语言**里，这往往就够了 —— **正式的继承关系有时很好，但常常是可选的**。

##### 9.5.4 Class Hierarchies and Abstract Classes（p261）

> [!tip] 何时才该用多层继承
> 用 JS 类来**封装数据、模块化代码**通常是好技术，`class` 会经常用；但你可能发现自己**更偏好组合，很少需要 `extends`**（除非所用库/框架强制要求继承其基类）。
> **确实适合多层子类的场景**：本节末尾的"集合类层次结构"完整示例。
> 注意：Example 9-8 的集合类与内置 `Set` **相似但不完全兼容**。

**抽象类（abstract class）**：不包含完整实现的类，用作一组相关子类的**公共超类**。抽象超类定义**部分实现**（所有子类继承共享），子类只需实现超类**声明但未实现的抽象方法**。

> [!warning] JS 没有"抽象方法/抽象类"的正式定义
> Flanagan 明确说明：**JS 没有任何正式的抽象方法或抽象类定义**，他只是用这个名字指代"未实现的方法"和"未完整实现的类"。惯例做法是让这些方法 `throw new Error("Abstract method")`。

**Example 9-8. Sets.js: a hierarchy of abstract and concrete set classes**

```javascript
/**
 * The AbstractSet class defines a single abstract method, has().
 */
class AbstractSet {
    // Throw an error here so that subclasses are forced
    // to define their own working version of this method.
    has(x) { throw new Error("Abstract method"); }
}
/**
 * NotSet is a concrete subclass of AbstractSet.
 * The members of this set are all values that are not members of some
 * other set. Because it is defined in terms of another set it is not
 * writable, and because it has infinite members, it is not enumerable.
 * All we can do with it is test for membership and convert it to a
 * string using mathematical notation.
 */
class NotSet extends AbstractSet {
    constructor(set) {
        super();
        this.set = set;
    }
    // Our implementation of the abstract method we inherited
    has(x) { return !this.set.has(x); }
    // And we also override this Object method
    toString() { return `{ x| x ∉ ${this.set.toString()} }`; }
}
/**
 * Range set is a concrete subclass of AbstractSet. Its members are
 * all values that are between the from and to bounds, inclusive.
 * Since its members can be floating point numbers, it is not
 * enumerable and does not have a meaningful size.
 */
class RangeSet extends AbstractSet {
    constructor(from, to) {
        super();
        this.from = from;
        this.to = to;
    }
    has(x) { return x >= this.from && x <= this.to; }
    toString() { return `{ x| ${this.from} ≤ x ≤ ${this.to} }`; }
}
/*
 * AbstractEnumerableSet is an abstract subclass of AbstractSet.  It defines
 * an abstract getter that returns the size of the set and also defines an
 * abstract iterator. And it then implements concrete isEmpty(), toString(),
 * and equals() methods on top of those. Subclasses that implement the
 * iterator, the size getter, and the has() method get these concrete
 * methods for free.
 */
class AbstractEnumerableSet extends AbstractSet {
    get size() { throw new Error("Abstract method"); }
    [Symbol.iterator]() { throw new Error("Abstract method"); }
    isEmpty() { return this.size === 0; }
    toString() { return `{${Array.from(this).join(", ")}}`; }
    equals(set) {
        // If the other set is not also Enumerable, it isn't equal to this one
        if (!(set instanceof AbstractEnumerableSet)) return false;
        // If they don't have the same size, they're not equal
        if (this.size !== set.size) return false;
        // Loop through the elements of this set
        for(let element of this) {
            // If an element isn't in the other set, they aren't equal
            if (!set.has(element)) return false;
        }
        // The elements matched, so the sets are equal
        return true;
    }
}
/*
 * SingletonSet is a concrete subclass of AbstractEnumerableSet.
 * A singleton set is a read-only set with a single member.
 */
class SingletonSet extends AbstractEnumerableSet {
    constructor(member) {
        super();
        this.member = member;
    }
    // We implement these three methods, and inherit isEmpty, equals()
    // and toString() implementations based on these methods.
    has(x) { return x === this.member; }
    get size() { return 1; }
    *[Symbol.iterator]() { yield this.member; }
}
/*
 * AbstractWritableSet is an abstract subclass of AbstractEnumerableSet.
 * It defines the abstract methods insert() and remove() that insert and
 * remove individual elements from the set, and then implements concrete
 * add(), subtract(), and intersect() methods on top of those. Note that
 * our API diverges here from the standard JavaScript Set class.
 */
class AbstractWritableSet extends  AbstractEnumerableSet {
    insert(x) { throw new Error("Abstract method"); }
    remove(x) { throw new Error("Abstract method"); }
    add(set) {
        for(let element of set) {
            this.insert(element);
        }
    }
    subtract(set) {
        for(let element of set) {
            this.remove(element);
        }
    }
    intersect(set) {
        for(let element of this) {
            if (!set.has(element)) {
                this.remove(element);
            }
        }
    }
}
```

> [!abstract] 这个层次结构的"接口/实现分离"套路
> | 类 | 性质 | 声明抽象 | 得到的具体方法 |
> |---|---|---|---|
> | `AbstractSet` | 抽象 | `has()` | — |
> | `NotSet` / `RangeSet` | 具体（直接子类） | — | 自己实现 `has()`、`toString()` |
> | `AbstractEnumerableSet` | 抽象 | `get size()`、`[Symbol.iterator]()` | `isEmpty()`、`toString()`、`equals()` |
> | `SingletonSet` | 具体 | — | 实现 3 个方法 ⇒ **免费获得** `isEmpty`/`equals`/`toString` |
> | `AbstractWritableSet` | 抽象 | `insert()`、`remove()` | `add()`、`subtract()`、`intersect()` |
> | `BitSet` | 具体 | — | 全部可用 |
>
> **注意 API 与标准 `Set` 分道扬镳**：这里是 `add(set)` / `subtract(set)` / `intersect(set)`，语义与内置 `Set.add(x)` 不同。

**BitSet —— 位运算实现的定长高效集合：**

```javascript
/**
 * A BitSet is a concrete subclass of AbstractWritableSet with a
 * very efficient fixed-size set implementation for sets whose
 * elements are non-negative integers less than some maximum size.
 */
class BitSet extends AbstractWritableSet {
    constructor(max) {
        super();
        this.max = max;  // The maximum integer we can store.
        this.n = 0;      // How many integers are in the set
        this.numBytes = Math.floor(max / 8) + 1;   // How many bytes we need
        this.data = new Uint8Array(this.numBytes); // The bytes
    }
    // Internal method to check if a value is a legal member of this set
    _valid(x) { return Number.isInteger(x) && x >= 0 && x <= this.max; }
    // Tests whether the specified bit of the specified byte of our
    // data array is set or not. Returns true or false.
    _has(byte, bit) { return (this.data[byte] & BitSet.bits[bit]) !== 0; }
    // Is the value x in this BitSet?
    has(x) {
        if (this._valid(x)) {
            let byte = Math.floor(x / 8);
            let bit = x % 8;
            return this._has(byte, bit);
        } else {
            return false;
        }
    }
    // Insert the value x into the BitSet
    insert(x) {
        if (this._valid(x)) {               // If the value is valid
            let byte = Math.floor(x / 8);   // convert to byte and bit
            let bit = x % 8;
            if (!this._has(byte, bit)) {    // If that bit is not set yet
                this.data[byte] |= BitSet.bits[bit]; // then set it
                this.n++;                            // and increment set size
            }
        } else {
            throw new TypeError("Invalid set element: " + x );
        }
    }
    remove(x) {
        if (this._valid(x)) {              // If the value is valid
            let byte = Math.floor(x / 8);  // compute the byte and bit
            let bit = x % 8;
            if (this._has(byte, bit)) {    // If that bit is already set
                this.data[byte] &= BitSet.masks[bit];  // then unset it
                this.n--;                              // and decrement size
            }
        } else {
            throw new TypeError("Invalid set element: " + x );
        }
    }
    // A getter to return the size of the set
    get size() { return this.n; }
    // Iterate the set by just checking each bit in turn.
    // (We could be a lot more clever and optimize this substantially)
    *[Symbol.iterator]() {
        for(let i = 0; i <= this.max; i++) {
            if (this.has(i)) {
                yield i;
            }
        }
    }
}
// Some pre-computed values used by the has(), insert() and remove() methods
BitSet.bits = new Uint8Array([1, 2, 4, 8, 16, 32, 64, 128]);
BitSet.masks = new Uint8Array([~1, ~2, ~4, ~8, ~16, ~32, ~64, ~128]);
```

> [!note] 位运算要点（回顾 §4.8.3）
> - 定位：`byte = Math.floor(x/8)`，`bit = x % 8`。
> - 测位：`data[byte] & BITS[bit] !== 0`
> - 置位：`data[byte] |= BITS[bit]`
> - 清位：`data[byte] &= MASKS[bit]`（`MASKS[bit] = ~BITS[bit]`）
> - `BITS` / `MASKS` 用的是 `Uint8Array` ⇒ `~1` 等会被自动截断到 1 字节（255…）。
> - `insert`/`remove` **先测再改**，保证 `this.n`（集合大小）准确；非法值抛 `TypeError`。

#### 9.6 Summary（p266）

> [!abstract] 第 9 章五条要点
> 1. **同属一个类的对象从同一个原型对象继承属性。原型对象是 JS 类的关键特征**，仅用 `Object.create()` 就能定义类。
> 2. ES6 之前，类通常先定义**构造器函数**来定义。用 `function` 关键字创建的函数**有 `prototype` 属性**，其值被用作以 `new` 调用该函数创建的**所有对象的原型**。初始化这个原型对象即可定义类的共享方法。
>    **原型对象是类的关键特征，构造器函数是类的公开身份。**
> 3. ES6 引入 `class` 关键字让定义类更容易，但**底层仍是构造器 + 原型这套机制**。
> 4. 子类用 `extends` 关键字在类声明里定义。
> 5. 子类可用 `super` 关键字调用**超类构造器**或**被覆盖的超类方法**。

### 第 10 章 **模块** Modules（p267）

> [!abstract] 模块化的目标
> 让大型程序能够由**来自不同作者、不同来源**的模块组装而成，并且**即使存在各模块作者未曾预料到的代码，也能正确运行**。
> 实践上，模块化主要是两件事：① **封装/隐藏私有实现细节**；② **保持全局命名空间整洁**，使模块不会意外修改其他模块定义的变量、函数和 **类**。

> [!note] 历史脉络（重要考点）
> - 直到不久前，JS **没有内建模块支持**；大代码库的程序员只能尽力用**类、对象、闭包** 提供的弱模块化。
> - **基于闭包的模块化 + 代码打包工具** ⇒ 产生了围绕 **`require()`** 函数的实用模块化形式，**被 Node 采用**。
> - **`require()` 模块是 Node 编程环境的基石，但从未被采纳为 JS 语言的正式组成部分。**
> - ES6 改用 **`import` / `export` 关键字**定义模块。虽然 `import`/`export` 进入语言已多年，**浏览器和 Node 相对近期才实现**；而且**实践上 JS 模块化仍然依赖代码打包工具**。

**本章覆盖三块：**① 用类/对象/闭包自制模块；② 用 `require()` 的 Node 模块；③ 用 `export`、`import`、`import()` 的 ES6 模块。

#### 10.1 Modules with Classes, Objects, and Closures（p268）

> [!tip] 类本身就是模块
> 类的一个重要特征：**类充当其方法的模块**。回想 Example 9-8：多个类都定义了 `has()` 方法，但 `SingletonSet` 的 `has()` 绝不会覆盖 `BitSet` 的 `has()`。
> 原因：**每个类的方法都被定义为各自独立原型对象的属性** ⇒ 类之所以模块化，是因为**对象是模块化的**：在对象里定义属性很像声明变量，但**给对象加属性既不影响程序的全局命名空间，也不影响其他对象的属性**。
> 典型例证：`Math` 对象 —— JS 定义了大量数学函数和常量，但没有全部定义为全局，而是**归类到单个全局 `Math` 对象的属性上**。
> 同理 Example 9-8 也可以只暴露**一个全局 `Sets` 对象**，用户通过 `Sets.Singleton`、`Sets.Bit` 引用各个类。

> [!warning] 类/对象式模块化的不足：无法隐藏
> 它**没有提供任何把内部实现细节隐藏在模块内的手段**。Example 9-8 作为模块时，我们希望：① 各种**抽象类只在模块内可见**，只暴露具体子类；② `BitSet` 的 `_valid()`、`_has()` 是**内部工具**，不该暴露给用户；③ `BitSet.bits`、`BitSet.masks` 是实现细节，最好藏起来。

**用 IIFE + **闭包** 实现真正的私有（§8.6）：**

```javascript
const BitSet = (function() { // Set BitSet to the return value of this function
    // Private implementation details here
    function isValid(set, n) { ... }
    function has(set, byte, bit) { ... }
    const BITS = new Uint8Array([1, 2, 4, 8, 16, 32, 64, 128]);
    const MASKS = new Uint8Array([~1, ~2, ~4, ~8, ~16, ~32, ~64, ~128]);
    // The public API of the module is just the BitSet class, which we define
    // and return here. The class can use the private functions and constants
    // defined above, but they will be hidden from users of the class
    return class BitSet extends AbstractWritableSet {
        // ... implementation omitted ...
    };
}());
```

**多导出项的模块（统计模块）：**

```javascript
// This is how we could define a stats module
const stats = (function() {
    // Utility functions private to the module
    const sum = (x, y) => x + y;
    const square = x => x * x;
    // A public function that will be exported
    function mean(data) {
        return data.reduce(sum)/data.length;
    }
    // A public function that we will export
    function stddev(data) {
        let m = mean(data);
        return Math.sqrt(
            data.map(x => x - m).map(square).reduce(sum)/(data.length-1)
        );
    }
    // We export the public function as properties of an object
    return { mean, stddev };
}());
// And here is how we might use the module
stats.mean([1, 3, 5, 7, 9])   // => 5
stats.stddev([1, 3, 5, 7, 9]) // => Math.sqrt(10)
```

> [!note] 关键对照：`[1,3,5,7,9]` 上 `mean === 5`、`stddev === Math.sqrt(10)`（样本标准差，除以 `n-1`）。（与第 8 章 §8.8.1 的 `[1,1,3,5,5]` → `[3, 2]` 互为练习。）

##### 10.1.1 Automating Closure-Based Modularity（p269）

把一个 JS 文件转换成这种模块，是个**相当机械的过程**：在文件头尾各插入一些文本即可。唯一需要的是**某种约定**，让文件能标明哪些值要导出、哪些不导出。

设想一个工具：取一组文件 ⇒ 把每个文件的内容**包进一个 IIFE** ⇒ 记录每个函数的返回值 ⇒ **全部拼接成一个大文件**。

拼接结果大致长这样：

```javascript
const modules = {};
function require(moduleName) { return modules[moduleName]; }
modules["sets.js"] = (function() {
    const exports = {};
    // The contents of the sets.js file go here:
    exports.BitSet = class BitSet { ... };
    return exports;
}());
modules["stats.js"] = (function() {
    const exports = {};
    // The contents of stats.js file go here:
    const sum = (x, y) => x + y;
    const square = x => x * x;
    exports.mean = function(data) { ... };
    exports.stddev = function(data) { ... };
    return exports;
}());
```

于是使用侧的代码就是：

```javascript
// Get references to the modules (or the module content) that we need
const stats = require("stats.js");
const BitSet = require("sets.js").BitSet;
// Now write code using those modules
let s = new BitSet(100);
s.insert(10);
s.insert(20);
s.insert(30);
let average = stats.mean([...s]); // average is 20
```

> [!note] 这段代码的分量
> 它是 **webpack / Parcel 这类代码打包工具工作原理的粗略素描**，同时也是 **`require()` 函数（Node 所用）的简单入门**。
> 语料说明：原书此处 `const square = x = > x * x;` 中的 `= >` 是排版产生的空格错位，正确应为 `=>`；上面代码已按正确形式给出。

#### 10.2 Modules in Node（p271）

> [!abstract] Node 模块制的三个前提
> - Node 编程中，**按自然需要把程序拆成任意多个文件**是常态；这些文件都在**快速的文件系统**上。
> - 与浏览器不同（浏览器要经**相对缓慢的网络**读取 JS 文件），**没有把 Node 程序打包成单个文件的需要和好处**。
> - **每个文件都是一个带私有命名空间的独立模块**：未导出的常量/变量/函数/类都**只属于该文件**；一个模块导出的值**只有在另一个模块显式 import 后才可见**。
>
> 导入用 **`require()`**；导出靠**给 `exports` 对象设属性**，或**整体替换 `module.exports`**。

##### 10.2.1 Node Exports（p271）

Node 定义了一个**始终存在的全局 `exports` 对象**。导出多个值 ⇒ 直接挂属性：

```javascript
const sum = (x, y) => x + y;
const square = x => x * x;
exports.mean = data => data.reduce(sum)/data.length;
exports.stddev = function(d) {
    let m = exports.mean(d);
    return Math.sqrt(d.map(x => x - m).map(square).reduce(sum)/(d.length-1));
};
```

只导出单个函数或类 ⇒ **赋给 `module.exports`**：

```javascript
module.exports = class BitSet extends AbstractWritableSet {
    // implementation omitted
};
```

> [!note] `exports` 与 `module.exports` 的关系
> **`module.exports` 的默认值就是 `exports` 所指向的那个对象**（二者初始时是同一个对象）。
> 所以上例 stats 模块里写 `module.exports.mean = ...` 与 `exports.mean = ...` 等价。

**另一种常见写法：末尾一次性导出一个对象**

```javascript
// Define all the functions, public and private
const sum = (x, y) => x + y;
const square = x => x * x;
const mean = data => data.reduce(sum)/data.length;
const stddev = d => {
    let m = mean(d);
    return Math.sqrt(d.map(x => x - m).map(square).reduce(sum)/(d.length-1));
};
// Now export only the public ones
module.exports = { mean, stddev };
```

> [!warning] 三者的本质区别
> | 写法 | 机制 | 适用 |
> |---|---|---|
> | `exports.foo = ...` | 给**默认导出对象**加属性 | 导出多项 |
> | `module.exports = { ... }` | **替换**导出对象 | 导出多项，且集中在一处 |
> | `module.exports = X` | 把导出值整体换成 `X` | 只导出**单个**函数/类 |
> 注意：一旦给 `module.exports` 重新赋值，`exports` 仍指向**旧对象**，往 `exports` 上挂属性将**不再生效**。

##### 10.2.2 Node Imports（p272）

`require()` 的参数是**模块名**，返回值是**该模块导出的值**（通常是函数、类或对象）。

| 模块来源 | 写法 | 示例 |
|---|---|---|
| **Node 内置模块** 或 **包管理器安装的第三方模块** | **不带 `/` 的非限定名** | `require("fs")`、`require("http")`、`require("express")` |
| **自己的代码** | **相对当前模块文件的路径**，通常以 `./` 或 `../` 开头 | `require('./stats.js')`、`require('./utils/bitset.js')` |

```javascript
// These modules are built in to Node
const fs = require("fs");           // The built-in filesystem module
const http = require("http");       // The built-in HTTP module
// The Express HTTP server framework is a third-party module.
// It is not part of Node but has been installed locally
const express = require("express");

const stats = require('./stats.js');
const BitSet = require('./utils/bitset.js');
```

> [!tip] 导入多导出模块：整体 vs 解构
> ```javascript
> // Import the entire stats object, with all of its functions
> const stats = require('./stats.js');
> // We've got more functions than we need, but they're neatly
> // organized into a convenient "stats" namespace.
> let average = stats.mean(data);
> // Alternatively, we can use idiomatic destructuring assignment to import
> // exactly the functions we want directly into the local namespace:
> const { stddev } = require('./stats.js');
> // This is nice and succinct, though we lose a bit of context
> // without the 'stats' prefix as a namspace for the stddev() function.
> let sd = stddev(data);
> ```
> 整体导入：**多了用不上的函数，但有 `stats` 命名空间做上下文**；解构导入：**简洁，但失去了前缀上下文**。
> 注：绝对路径（以 `/` 开头）也合法；`.js` 后缀可以省略（Node 仍能找到），但**常见做法是显式写上**。

##### 10.2.3 Node-Style Modules on the Web（p273）

带 `exports` 对象 + `require()` 的模块**是 Node 内建的**；但**只要愿意用 webpack 之类的打包工具处理代码**，这种风格也可以用于跑在浏览器里的代码。不久前这非常常见，现在仍能看到大量 Web 代码这么做。

> [!note] 现状
> 既然 JS 已有自己的标准模块语法，**使用打包工具的开发者更倾向于改用官方的 `import` / `export` 语句**。

#### 10.3 Modules in ES6（p273）

ES6 加入 `import` / `export` 关键字，**终于把真正的模块化作为核心语言特性**。概念上与 Node 模块化相同：**每个文件是自己的模块**，未显式导出的都是私有的；导出的值只在显式 import 的模块里可用。

**差异在两处**：① 导入/导出的**语法**；② **浏览器中模块的加载方式**。

> [!warning] ES6 模块 vs 普通脚本：除了模块化还有这些差别
> - **模块化本身**：普通脚本里顶层的变量/函数/类声明都进入**所有脚本共享的单一全局上下文**；模块里每个文件有**自己的私有上下文**。
> - **自动严格模式**（与 ES6 class 定义内部一样，见 §5.6.3）⇒ **从此不必再写 `"use strict"`**；且**不能用 `with` 语句、不能用 `arguments` 对象、不能用未声明的变量**。
> - **比严格模式还严一点**：严格模式下"作为函数调用的函数"里 `this` 是 `undefined`；而**模块中，顶层代码的 `this` 也是 `undefined`**。（对比：浏览器和 Node 的脚本把 `this` 设为全局对象。）

> [!info] ES6 模块在 Web 与 Node 的落地状况（2020 年初）
> - Web：靠 webpack 等打包工具已用了多年；**写作本书时，除 IE 外的所有浏览器终于原生支持 ES6 模块**。原生使用时通过 **`<script type="module">`** 标签加入 HTML 页面。
> - Node：**开创了 JS 模块化，却尴尬地要同时支持两套并不完全兼容的模块系统**。**Node 13 支持 ES6 模块**，但目前绝大多数 Node 程序仍用 Node 模块。

##### 10.3.1 ES6 Exports（p274）

**方式一：在声明前加 `export`**

```javascript
export const PI = Math.PI;
export function degreesToRadians(d) { return d * PI / 180; }
export class Circle {
    constructor(r) { this.r = r; }
    area() { return PI * this.r * this.r; }
}
```

**方式二：末尾一条 `export` 语句集中声明**

```javascript
export { Circle, degreesToRadians, PI };
```

> [!warning] 花括号不是对象字面量！
> `export { Circle, degreesToRadians, PI };` 看起来像 `export` 后跟对象字面量（简写形式），但**这里的花括号并不定义对象字面量** —— 该语法只要求花括号内是**逗号分隔的标识符列表**。

**方式三：`export default`（只有一个导出值时）**

```javascript
export default class BitSet {
    // implementation omitted
}
```

> [!note] `export` vs `export default` 的关键区别
> | | `export` | `export default` |
> |---|---|---|
> | 导出目标 | **只能是有名字的声明** | **任意表达式**，包括匿名函数表达式、匿名类表达式 |
> | 花括号含义 | 标识符列表（**不是**对象字面量） | 若出现花括号，**就真的是对象字面量** |
> | 命名方 | 名字在**导出模块**里就定好了 | 名字由**导入模块**提供 |
> | 数量 | 可多个 | **最多一个** |
>
> 因为默认导出**导入时稍省事**，只导出一个值时用 `export default` 更友好。
> 一个模块**同时有**若干普通导出和一个默认导出是合法的（但不常见）。

> [!warning] `export` 只能出现在顶层
> 不能从类、函数、循环或条件语句内部导出值。
> 这是 ES6 模块系统的重要特性，它使**静态分析**成为可能：**模块的导出在每次运行中都相同，导出的符号能在模块真正运行前就确定下来。**

##### 10.3.2 ES6 Imports（p275）

**导入默认导出：**

```javascript
import BitSet from './bitset.js';
```

- 结构：`import` + 标识符 + `from` + 字符串字面量（模块名）。
- 被导入的默认值成为**当前模块中该标识符的值**。
- **该标识符是常量**，如同用 `const` 声明的一样。

> [!note] import 的位置与提升
> 与 `export` 一样，**import 只能出现在模块的顶层**，不允许出现在类、函数、循环或条件中。
> 按近乎 universal 的约定，**import 放在模块开头**；但**这并非必需** —— 与函数声明一样，**import 会被"提升"到顶部**，所有导入的值在模块任何代码运行前就可用。

**模块说明符（module specifier）规则：**

- 必须是**常量字符串字面量**（单引号或双引号）。**不能用变量或其他表达式**，也**不能用反引号模板字面量**（因为模板字面量可插值，值不总是常量）。
- 浏览器中：被解释为**相对于导入方模块位置的 URL**。（Node 或打包工具中：相对于当前模块的文件名，实践中差别不大。）
- 必须是：**以 `/` 开头的绝对路径**、**以 `./` 或 `../` 开头的相对路径**，或**带协议和主机名的完整 URL**。
- **不允许 `"util.js"` 这种非限定（bare）说明符** —— 歧义：不知是指同目录下的模块还是某特殊位置的系统模块。
  （打包工具如 webpack **不遵守**这条限制，可配置成在你指定的库目录里查找 bare 模块。未来语言版本可能允许，但目前不行。想导入同目录模块就写 `"./util.js"`。）

**导入多个具名导出：**

```javascript
import { mean, stddev } from "./stats.js";
```

- 非默认导出**在导出模块里有名字**，导入时用那些名字引用。
- 可导入**任意子集**，只要在花括号里列出名字。
- 花括号让它看起来像解构赋值 —— **解构赋值确实是理解这种导入的好类比**。
- 花括号内的标识符**都被提升到导入模块顶部，行为如同常量**。

**通配符导入：**

```javascript
import * as stats from "./stats.js";
```

- 创建一个对象并赋给常量 `stats`；被导入模块的**每个非默认导出**成为该对象的属性（用它们在导出模块里的名字作属性名）。
- 这些属性**实际上是常量：不能被覆盖或删除**。使用方式：`stats.mean()`、`stats.stddev()`。

**同时导入默认导出和具名导出：**

```javascript
import Histogram, { mean, stddev } from "./histogram-stats.js";
```

**导入"无导出"模块（只为执行副作用）：**

```javascript
import "./analytics.js";
```

- 这类模块**在第一次被导入时运行**（后续导入什么也不做）。
- 用途：模块自己运行代码（如注册各类**事件**处理器、在适当时机把遥测数据发回服务器），**自包含、无需导出任何东西**，但仍需被 import 才会真正运行。
- 该语法**也可用于有导出的模块** —— 若你的程序不需要它的导出值，只想要它的默认行为。

##### 10.3.3 Imports and Exports with Renaming（p277）

两种需要重命名的情形：① 两个模块用**同名**导出了不同的值，你想都导入；② 想导入的值的**名字在当前模块已被占用**。

```javascript
import { render as renderImage } from "./imageutils.js";
import { render as renderUI } from "./ui.js";
```

> [!note] 两种"改名"别混淆
> - **默认导出没有名字**，导入方**总是自己起名** ⇒ 默认导出**不需要专门的重命名语法**。
> - 但导入端重命名语法顺带提供了另一种写法，用于同时导入默认导出与具名导出：
>   ```javascript
>   import { default as Histogram, mean, stddev } from "./histogram-stats.js";
>   ```
>   这里 `default` 关键字充当**占位符**，表示为该模块的默认导出指定一个名字。

**导出时重命名**（只在花括号形式的 export 中可行）：

```javascript
export {
    layout as calculateLayout,
    render as renderLayout
};
```

> [!warning] `export ... as ...` 里 `as` 前只能是单个标识符，不能是表达式
> ```javascript
> export { Math.sin as sin, Math.cos as cos }; // SyntaxError
> ```
> 再次提醒：花括号**看起来像对象字面量，但不是**，所以不能写成员表达式。

##### 10.3.4 Re-Exports（p278）

场景：`mean()` 定义在 `./stats/mean.js`、`stddev()` 定义在 `./stats/stddev.js`（让用户只导入真正需要的函数），但仍想提供一个方便的 `./stats.js` 让用户一行导入两者。

**朴素写法（先 import 再 export）：**

```javascript
import { mean } from "./stats/mean.js";
import { stddev } from "./stats/stddev.js";
export { mean, stddev };
```

> [!note] 语料校正
> 原书此处写作 `export { mean, stdev };`，漏了 `stddev` 的最后一个 `d`，与上一条 import 不一致 —— 应为 `export { mean, stddev };`（上表已按正确形式给出）。

**专用 re-export 语法（`export ... from ...`）：**

```javascript
export { mean } from "./stats/mean.js";
export { stddev } from "./stats/stddev.js";
```

> [!tip] re-export 的四个变体
> ```javascript
> // ① 具名再导出（名字 mean/stddev 在本模块代码中并未真正被使用）
> export { mean } from "./stats/mean.js";
>
> // ② 通配符：把另一个模块的**所有具名导出**全部再导出
> export * from "./stats/mean.js";
> export * from "./stats/stddev.js";
>
> // ③ 再导出 + 重命名（顺便起个别名）
> export { mean, mean as average } from "./stats/mean.js";
> export { stddev } from "./stats/stddev.js";
>
> // ④ 源模块用的是 export default（无名），再导出时必须给它一个名字
> export { default as mean } from "./stats/mean.js";
> export { default as stddev } from "./stats/stddev.js";
>
> // ⑤ 把别的模块的具名导出，作为**本模块的默认导出**
> // Import the mean() function from ./stats.js and make it the
> // default export of this module
> export { mean as default } from "./stats.js"
>
> // ⑥ 把别的模块的默认导出，作为本模块的默认导出
> // The average.js module simply re-exports the stats/mean.js default export
> export { default } from "./stats/mean.js"
> ```
> ⑥ 的用途存疑（用户直接导入源模块即可）。

##### 10.3.5 JavaScript Modules on the Web（p280）

> [!tip] 阅读建议
> 如果还不熟悉 Web 开发，**读完第 15 章再回看本节及下节会更容易理解**。

- 2020 年初，**生产环境用 ES6 模块的代码通常仍用 webpack 之类工具打包**。这样做有权衡，但总体而言**打包往往带来更好的性能**。未来网络提速 + 浏览器厂商持续优化 ES6 模块实现，情况可能改变。
- 但**开发时打包已不再是必需** —— 所有现代浏览器都原生支持 JS 模块。

**`<script type="module">` 是必需的标记**：由于模块必须**以不同于遗留非模块代码的方式执行**，光改 JS 不够，**HTML 也要改** —— 想在浏览器里原生使用 `import` 指令，必须用 `<script type="module">` 告诉浏览器"这是模块"。

> [!abstract] 静态导入 + 递归加载
> ES6 模块的一个优点：**每个模块的 import 集合是静态的**。给定一个起始模块，浏览器可以 ① 加载它导入的所有模块 ⇒ ② 再加载那一批模块各自导入的模块 ⇒ …… 直到整个程序加载完毕。
> 被 import 的模块**不需要也不该放在 `<script>` 标签里**：它们按需作为**普通 JS 文件**加载，并以**严格模式**当作常规 ES6 模块执行。
> ```html
> <script type="module">import "./main.js";</script>
> ```
> 内联 `<script type="module">` 里的代码本身也是 ES6 模块，**可以使用 `export` 语句** —— 但**毫无意义**：HTML `<script>` 标签语法**没提供为内联模块命名的方式**，所以别的模块无法 import 它。

**执行时机：**

| 情形 | 行为 |
|---|---|
| 默认（`type="module"`） | 与带 **`defer`** 属性的脚本一样：HTML 解析器一遇到 `<script>` 标签就开始**加载**（对模块而言可能是递归加载多个文件），但**等 HTML 解析完成后才开始执行**；HTML 解析完成后，脚本（无论是否模块化）**按在文档中的出现顺序执行** |
| 加 `async` 属性 | 与常规脚本的 `async` 一样：**代码一加载完就立即执行**，即使 HTML 解析未完成，即使这会改变脚本间的相对顺序 |

**`<script nomodule>` —— 优雅降级的关键机制：**

- 支持 `<script type="module">` 的浏览器**必须也支持** `<script nomodule>`；模块感知的浏览器会**忽略**带 `nomodule` 的脚本、不执行它。
- 不支持模块的浏览器**不认识 `nomodule` 属性**，于是忽略该属性并**执行**脚本。

> [!tip] 由此得到的兼容策略
> 支持 ES6 模块的浏览器**同时也支持其他现代 JS 特性**（class、箭头函数、`for/of`）。所以：**用现代 JS 写的 `<script type="module">` 代码，只会被能支持它的浏览器加载**；
> 再用 **Babel + webpack 把代码转成非模块化的 ES5**，通过 **`<script nomodule>`** 加载 —— 作为 **IE11**（2020 年时实际上唯一不支持 ES6 的浏览器）的兜底。

**跨域加载差异（重要）：**

- 普通 `<script>`：可以从**互联网上任意服务器**加载 JS —— 广告、分析、追踪这套基础设施正依赖于此。
- `<script type="module">`：**收紧了这一点** —— 模块**只能**从与所在 HTML 文档**同源**的地址加载，**或者**有**正确的 CORS 头**安全允许跨域加载。
- 副作用（坑）：**用 `file:` URL 在开发模式下测试 ES6 模块会很困难** ⇒ 使用 ES6 模块时，**很可能需要搭一个静态 Web 服务器来测试**。

> [!note] `.mjs` 扩展名
> 一些程序员喜欢用 `.mjs` 区分模块化 JS 文件与传统 `.js` 非模块化文件。
> - **对浏览器和 `<script>` 标签而言，扩展名其实无关紧要**（但 **MIME 类型相关**，若用 `.mjs` 可能需配置 Web 服务器以与 `.js` 相同的 MIME 类型提供）。
> - **Node 对 ES6 的支持确实用扩展名作为线索**，来区分每个文件用哪套模块系统 ⇒ 若想让 ES6 模块能被 Node 使用，**采用 `.mjs` 命名约定会很有帮助**。

##### 10.3.6 Dynamic Imports with import()（p282）

> [!abstract] 静态导入的保证 vs Web 环境的不适配
> ES6 的 `import`/`export` 指令**完全是静态的** ⇒ JS 解释器和各类工具可以在**不执行任何模块代码**的前提下，仅靠**文本分析**就确定模块间关系；并**保证**你导入的值在**你模块中任何代码开始运行之前**就已就绪。
> 但在 Web 上：代码要**经网络传输**（而非从文件系统读取），且常在**CPU 相对较慢的移动设备**上执行 —— 这不是"**必须整个程序加载完才能运行任何部分**"的静态导入所适合的环境。

**常见策略**：初始只加载**渲染首屏所需**的代码；等用户有初步内容可交互后，**再开始加载**剩余通常庞大得多的代码。（浏览器早就可以用 **DOM** API 注入新的 `<script>` 标签来动态加载，Web 应用这么干很多年了。）

**ES2020 引入 `import()`**（2020 年初，所有支持 ES6 模块的浏览器都支持动态 import）：

- 传入模块说明符，返回一个 **Promise** 对象，代表"加载并运行指定模块"这个异步过程。
- 动态导入完成后，Promise 被 **fulfilled**，产出**一个与 `import * as` 静态导入形式相同的对象**。

```javascript
// 静态
import * as stats from "./stats.js";
// 动态
import("./stats.js").then(stats => {
    let average = stats.mean(data);
})
// 或在 async 函数里用 await 简化（需先读第 13 章）
async analyzeData(data) {
    let stats = await import("./stats.js");
    return {
        average: stats.mean(data),
        stddev: stats.stddev(data)
    };
}
```

> [!warning] `import()` 看着像函数调用，其实不是
> **`import()` 是一个运算符，括号是该运算符语法的必需部分。** 原因：它需要能把模块说明符**解析为相对于当前运行模块的 URL**，这需要一点"实现魔法"，而放在一个 JS 函数里是不合法的。
> 实际中这个区分很少有影响，但你写 `console.log(import);` 或 `let require = import;` 时就会察觉到。
>
> 另外：**`import()` 的实参不限于常量字符串字面量** —— **任何求值为合法形式字符串的表达式都行**（这是与静态 import 的关键差别）。

> [!tip] 动态 import 不只给浏览器用
> 打包工具（如 webpack）也能很好利用它：最直接用法是告诉打包器主入口，让它找出所有静态 import 并合成一个大文件；而**策略性地使用动态 `import()`，可以把那个单体 bundle 拆成一组可按需加载的小 bundle**。

##### 10.3.7 import.meta.url（p283）

ES6 模块系统最后一个特性：**在 ES6 模块内部**（**不在**普通 `<script>` 里，也**不在**用 `require()` 加载的 Node 模块里），特殊语法 **`import.meta`** 指向一个包含**当前执行模块元数据**的对象。

- **`import.meta.url`** 是该对象最重要的属性：**模块被加载自哪个 URL**（在 Node 中会是 `file://` URL）。
- **主要用途**：引用与模块**同目录（或相对该模块）**存放的图片、数据文件或其他资源。`URL()` 构造函数可以很方便地**把相对 URL 解析到绝对 URL 上**。

```javascript
function localStringsURL(locale) {
    return new URL(`l10n/${locale}.json`, import.meta.url);
}
```

> [!tip] 典型用例
> 模块里有需要**本地化（localization）**的字符串，语言文件放在与模块同目录的 `l10n/` 下 ⇒ 用 `new URL(\`l10n/${locale}.json\`, import.meta.url)` 构造出资源 URL。

#### 10.4 Summary（p284）

> [!abstract] 模块化的目标与三套体系
> 目标：让程序员**隐藏实现细节**，从而**来自不同来源的代码块可以组装成大型程序，而不必担心某块覆盖另一块的函数或变量**。
> JS 先后出现三套模块系统：
> 1. **早期**：模块化只能靠**巧妙使用 IIFE** 实现。
> 2. **Node**：在 JS 语言之上自建模块系统。用 **`require()`** 导入；通过**给 `exports` 对象设属性**或**设置 `module.exports` 属性**来定义导出。
> 3. **ES6**：JS 终于有了自己的模块系统 —— **`import` / `export` 关键字**；**ES2020 又加入 `import()` 支持动态导入**。

### 第 11 章 The JavaScript Standard Library（p285）

> [!tip] 章定位
> 有些数据类型（number/string —— 第 3 章；object —— 第 6 章；array —— 第 7 章）**基础到可以视为语言本身的一部分**。本章覆盖的是**其他重要但不那么基础的 API**，它们可被视为定义了 JS 的"**标准库**"：**内建于 JS、在浏览器和 Node 中对所有 JS 程序都可用**。
> **本章各节互相独立，可按任意顺序阅读。**

> [!note] 语料/来源声明（原书脚注 1）
> **并非这里记录的一切都由 JS 语言规范定义**：有些类和函数**最初在浏览器里实现，之后被 Node 采纳**，因而成为**事实上的 JS 标准库成员**。

**本章覆盖：**

| 主题 | 一句话 |
|---|---|
| `Set` 与 `Map` | 表示值的集合，以及从一组值到另一组值的映射 |
| **TypedArrays** + 相关类 | 类数组的二进制数据数组；以及从非数组二进制数据中抽取值的类 |
| **正则表达式** 与 `RegExp` | 定义文本模式，用于文本处理（**含正则语法详解**） |
| `Date` | 表示与操作日期和时间 |
| `Error` 及子类 | 程序出错时被抛出的对象 |
| `JSON` 对象 | 序列化/反序列化由对象、数组、字符串、数字、布尔组成的数据结构 |
| `Intl` 对象及其定义的类 | 本地化（localize）程序 |
| `Console` 对象 | 输出字符串，特别便于调试与记录程序行为 |
| `URL` 类 + 全局编解码函数 | 解析与操作 URL；以及 URL 及其组件的编码/解码 |
| `setTimeout()` 及相关函数 | 指定在经过一段时间后执行的代码 |

> [!note] 篇幅提示
> **类型化数组**和**正则表达式**两节相当长，因为需要大量背景知识才能有效使用；其他多数小节很短，只是介绍新 API + 示例。

#### 11.1 Sets and Maps（p286）

> [!note] 为什么需要真正的 Set/Map
> `Object` 是个多面手：能把字符串（属性名）映射到任意值；若映射到的值固定为 `true`，对象就"实际上成了字符串集合"。JS 编程中确实常用对象当 map/set，但有两大问题：
> ① **键只能是字符串**；② 对象**通常会继承 `"toString"` 这类属性名**，它们一般不该算作 map/set 的一部分。
> ⇒ ES6 引入真正的 `Set` 和 `Map` 类。

##### 11.1.1 The Set Class（p286）

集合是值的汇集，**与数组不同**：**无序、无索引、不允许重复**（只能问"是不是成员"，不能问"出现几次"）。

```javascript
let s = new Set();       // A new, empty set
let t = new Set([1, s]); // A new set with two members
let t = new Set(s);                  // A new set that copies the elements of s.
let unique = new Set("Mississippi"); // 4 elements: "M", "i", "s", and "p"
unique.size        // => 4
```

> [!note] `Set()` 构造器的实参不一定是数组
> **任何可迭代对象（包括其他 Set 对象）都可以**。`new Set("Mississippi")` ⇒ 4 个元素：`"M"`、`"i"`、`"s"`、`"p"`。

```javascript
let s = new Set();  // Start empty
s.size              // => 0
s.add(1);           // Add a number
s.size              // => 1; now the set has one member
s.add(1);           // Add the same number again
s.size              // => 1; the size does not change
s.add(true);        // Add another value; note that it is fine to mix types
s.size              // => 2
s.add([1,2,3]);     // Add an array value
s.size              // => 3; the array was added, not its elements
s.delete(1)         // => true: successfully deleted element 1
s.size              // => 2: the size is back down to 2
s.delete("test")    // => false: "test" was not a member, deletion failed
s.delete(true)      // => true: delete succeeded
s.delete([1,2,3])   // => false: the array in the set is different
s.size              // => 1: there is still that one array in the set
s.clear();          // Remove everything from the set
s.size              // => 0
```

> [!abstract] Set 的三个必须记住的点
> 1. **`add()` 只接受单个实参**；传数组是**把数组本身**加进集合，而不是加入它的各个元素。`add()` **总是返回它所调用的集合** ⇒ 可链式：`s.add('a').add('b').add('c');`
> 2. **`delete()` 一次也只删一个元素**，但**返回布尔值**：值确实是成员则删除并返回 `true`，否则什么都不做并返回 `false`。
> 3. **成员判定基于严格相等检查（如同 `===`）**。所以集合可以同时含数字 `1` 和字符串 `"1"`；**对象/数组/函数也按 `===`（即按引用/身份）比较** ⇒ 上面 `s.delete([1,2,3])` 失败，因为传进去的是**另一个**数组，必须传**同一个数组的引用**才行。

> [!info] 给 Python 程序员的对照（原书侧栏）
> **这是 JS 与 Python 集合的重大差异**：Python 的 set 按**相等性（equality）**比较成员，代价是**只允许不可变成员**（如 tuple），**不允许把 list、dict 加入集合**。JS 的 Set 按**身份（identity）**比较，什么都能放。

**成员检测 `has()` —— 实践中 Set 最重要的操作：**

```javascript
let oneDigitPrimes = new Set([2,3,5,7]);
oneDigitPrimes.has(2)    // => true: 2 is a one-digit prime number
oneDigitPrimes.has(3)    // => true: so is 3
oneDigitPrimes.has(4)    // => false: 4 is not a prime
oneDigitPrimes.has("5")  // => false: "5" is not even a number
```

> [!tip] Set 的核心优势：成员检测被专门优化
> **无论集合有多少成员，`has()` 都非常快**。数组的 `includes()` 也做成员检测，但**耗时与数组大小成正比** —— **用数组当集合会比用真正的 Set 慢得多**。

**Set 是可迭代的：**

```javascript
let sum = 0;
for(let p of oneDigitPrimes) { // Loop through the one-digit primes
    sum += p;                  // and add them up
}
sum                            // => 17: 2 + 3 + 5 + 7

[...oneDigitPrimes]         // => [2,3,5,7]: the set converted to an Array
Math.max(...oneDigitPrimes) // => 7: set elements passed as function arguments
```

> [!warning] "Set 是无序集合"——对 JS 的 Set 并不完全准确
> JS 的 Set 是**无索引的**（不能像数组那样取第 1 个或第 3 个元素），但它**始终记住元素的插入顺序，并且迭代时总是用这个顺序**：最先插入的最先被迭代（前提没被删除），最近插入的最后被迭代。
> （原书脚注 2：这个**可预测的迭代顺序**也是 Python 程序员可能感到意外的一点。）

**`forEach()`：**

```javascript
let product = 1;
oneDigitPrimes.forEach(n => { product *= n; });
product     // => 210: 2 * 3 * 5 * 7
```

> [!note] Set 版 forEach 的参数差异
> 数组的 `forEach` 把**索引**作为第二个实参传给回调；**Set 没有索引**，所以 Set 版的 `forEach` **把元素值同时作为第一个和第二个实参**传入。

##### 11.1.2 The Map Class（p289）

`Map` 表示一组**键（keys）**，每个键关联（"映射到"）另一个值。**某种意义上 map 像数组，但用任意值当"索引"，而不是一组连续整数。** 与数组一样，map 也很快：**无论 map 多大，按键查值都很快**（虽然不如数组索引那么快）。

```javascript
let m = new Map();  // Create a new, empty map
let n = new Map([   // A new map initialized with string keys mapped to numbers
    ["one", 1],
    ["two", 2]
]);
let copy = new Map(n); // A new map with the same keys and values as map n
let o = { x: 1, y: 2}; // An object with two properties
let p = new Map(Object.entries(o)); // Same as new map([["x", 1], ["y", 2]])
```

> [!note] `Map()` 构造器的可选实参
> 应是一个**产出两元素 `[key, value]` 数组的可迭代对象**。实践中通常写成"数组的数组"；也可以用来**拷贝其他 map**，或**从已有对象拷贝属性名与值**（配 `Object.entries()`）。

```javascript
let m = new Map();   // Start with an empty map
m.size               // => 0: empty maps have no keys
m.set("one", 1);     // Map the key "one" to the value 1
m.set("two", 2);     // And the key "two" to the value 2.
m.size               // => 2: the map now has two keys
m.get("two")         // => 2: return the value associated with key "two"
m.get("three")       // => undefined: this key is not in the set
m.set("one", true);  // Change the value associated with an existing key
m.size               // => 2: the size doesn't change
m.has("one")         // => true: the map has a key "one"
m.has(true)          // => false: the map does not have a key true
m.delete("one")      // => true: the key existed and deletion succeeded
m.size               // => 1
m.delete("three")    // => false: failed to delete a nonexistent key
m.clear();           // Remove all keys and values from the map
```

> [!warning] Map 是"键的集合"，不是"键值对的集合"
> **用已存在的键调用 `set()`，是改变该键关联的值，而不是新增一个键值对**（所以上例 `size` 不变）。
> 其余方法语义与 Set 同族：`has()` 查键、`delete()` 删键（及其值）、`clear()` 清空、`size` 查键数量。

```javascript
let m = new Map().set("one", 1).set("two", 2).set("three", 3);
m.size        // => 3
m.get("two")  // => 2
```

> [!abstract] 键的比较：按身份（identity），不按相等（equality）
> **任何 JS 值都能作为 Map 的键或值**，包括 `null`、`undefined`、`NaN`，以及对象、数组等引用类型。
> 但**用对象或数组作键时，它被认为与所有其他对象/数组都不同**，即使属性或元素完全相同：
> ```javascript
> let m = new Map();   // Start with an empty map.
> m.set({}, 1);        // Map one empty object to the number 1.
> m.set({}, 2);        // Map a different empty object to the number 2.
> m.size               // => 2: there are two keys in this map
> m.get({})            // => undefined: but this empty object is not a key
> m.set(m, undefined); // Map the map itself to the value undefined.
> m.has(m)             // => true: m is a key in itself
> m.get(m)             // => undefined: same value we'd get if m wasn't a key
> ```
> **`m.get(m)` 返回 `undefined` 与"m 不是键"时一样** ⇒ 想区分"键存在但值为 undefined"与"键不存在"，**必须用 `has()`**。

**Map 的迭代：**

```javascript
let m = new Map([["x", 1], ["y", 2]]);
[...m]    // => [["x", 1], ["y", 2]]
for(let [key, value] of m) {
    // On the first iteration, key will be "x" and value will be 1
    // On the second iteration, key will be "y" and value will be 2
}
[...m.keys()]     // => ["x", "y"]: just the keys
[...m.values()]   // => [1, 2]: just the values
[...m.entries()]  // => [["x", 1], ["y", 2]]: same as [...m]
```

- 每个迭代值都是**两元素数组 `[key, value]`**；用 `...` 展开得到的正是传给 `Map()` 构造器的那种"数组的数组"。
- `for/of` 遍历 map 时，**惯用解构赋值**把 key、value 分到两个变量。
- **与 Set 一样，Map 按插入顺序迭代**：最先迭代的是**最久未新增**的那对，最后是**最近新增**的那对。
- `keys()` / `values()` 返回按插入顺序迭代键/值的可迭代对象；**`entries()` 与直接迭代 map 完全一样**。

> [!warning] Map 的 `forEach` 参数顺序是 **(value, key)**，不是 (key, value)
> ```javascript
> m.forEach((value, key) => {  // note value, key NOT key, value
>     // On the first invocation, value will be 1 and key will be "x"
>     // On the second invocation, value will be 2 and key will be "y"
> });
> ```
> 与 `for/of` 迭代（key 在前）**相反**，容易记错。
> 原书解释：**把 map 想成"广义数组"——整数索引被任意键值取代**。数组的 `forEach` 先传元素、后传索引 ⇒ 类比之下，map 的 `forEach` **先传值、后传键**。

##### 11.1.3 WeakMap and WeakSet（p291）

> [!abstract] 为什么需要"弱"引用
> **垃圾回收（garbage collection）**：JS 解释器回收那些**不再"可达"、程序无法再使用**的对象所占内存的过程。
> 普通 Map 对键持有**"强"引用**：即使其他所有引用都消失，**通过 map 它们仍然可达** ⇒ 无法被回收。
> **`WeakMap` 对键持有"弱"引用**：**不通过 WeakMap 变得可达**，它们在 map 中的存在**不会阻止其内存被回收**。

**`WeakMap` 与 `Map` 的差异（`WeakMap()` 构造器与 `Map()` 一样）：**

| 差异 | 说明 |
|---|---|
| 键的类型 | **`WeakMap` 的键必须是对象或数组**；原始值不受垃圾回收支配，不能作键 |
| 方法集 | **只实现 `get()`、`set()`、`has()`、`delete()`** |
| 不可迭代 | **没有 `keys()`、`values()`、`forEach()`** —— **如果 WeakMap 可迭代，它的键就会变得可达，也就不"弱"了** |
| 无 `size` | **不实现 `size` 属性**，因为随着对象被回收，**WeakMap 的大小随时可能变化** |

> [!tip] WeakMap 的预期用途：**给对象关联值而不造成内存泄漏**
> 典型场景：写一个**接受对象实参**、需要对该对象做**耗时计算**的函数，为效率想缓存计算结果。
> 用 `Map` 做缓存 ⇒ **会阻止那些对象被回收**；改用 `WeakMap` 就避免了这个问题。
> （也常可用**私有 **Symbol** 属性**把计算结果**直接缓存在对象上**达到类似效果 —— 见 §6.10.3。）

**`WeakSet`** —— 不阻止其中对象被回收的对象集合。与 `Set` 的差异同 WeakMap/Map 那套：

- **不允许原始值作为成员**；
- **只实现 `add()`、`has()`、`delete()`，不可迭代**；
- **没有 `size` 属性**。

> [!note] WeakSet 用得不多
> 用途与 WeakMap 类似。例：想给对象**打标记（"brand"）**表示它具有某种特殊属性或类型 ⇒ 把它加进 WeakSet；之后在别处检测该属性/类型时，就测其是否属于该 WeakSet。
> 用普通 Set 做这件事会**阻止所有被标记对象被回收**，用 WeakSet 则无此顾虑。

#### 11.2 Typed Arrays and Binary Data（p293）

> [!tip] 来源背景（原书脚注 3）
> 类型化数组**最初是在浏览器支持 WebGL 图形时引入客户端 JS 的**；**ES6 的新意在于把它们提升为核心语言特性**。

普通 JS 数组：元素可以是任意类型，可动态增长/收缩；实现有大量优化，典型用法很快 —— 但仍与 C、Java 这类**底层语言的数组类型**差别很大。**ES6 引入的类型化数组（typed arrays）更接近那些语言的底层数组**。

> [!abstract] 类型化数组的三个关键差异
> 1. **元素全是数字**。但与普通 JS 数字不同，你可以**指定存储数字的类型**（有符号/无符号整数、IEEE-754 浮点）**和大小**（8 位到 64 位）。
> 2. **创建时必须指定长度，且该长度永不改变。**
> 3. **数组创建时元素总是被初始化为 0。**
>
> 另外：**类型化数组技术上不是数组**（`Array.isArray()` 对它们返回 `false`），但它们**实现了 §7.8 描述的所有数组方法**，外加一些自己的方法。

##### 11.2.1 Typed Array Types（p293）

**JS 并没有定义一个 `TypedArray` 类**，而是有 **11 种**类型化数组，各有不同的元素类型与构造器：

| 构造器 | 数值类型 |
|---|---|
| `Int8Array()` | signed bytes |
| `Uint8Array()` | unsigned bytes |
| `Uint8ClampedArray()` | unsigned bytes without rollover |
| `Int16Array()` | signed 16-bit short integers |
| `Uint16Array()` | unsigned 16-bit short integers |
| `Int32Array()` | signed 32-bit integers |
| `Uint32Array()` | unsigned 32-bit integers |
| `BigInt64Array()` | signed 64-bit BigInt values (ES2020) |
| `BigUint64Array()` | unsigned 64-bit BigInt values (ES2020) |
| `Float32Array()` | 32-bit floating-point value |
| `Float64Array()` | 64-bit floating-point value: a regular JavaScript number |

- **`Int` 开头**：有符号整数，1/2/4 字节（8/16/32 位）；**`Uint` 开头**：同样长度的无符号整数。
- **`BigInt`/`BigUint`**：64 位整数，在 JS 中表示为 **BigInt** 值（§3.2.5）。
- **`Float` 开头**：浮点数。`Float64Array` 的元素类型**与普通 JS 数字相同**；`Float32Array` **精度更低、范围更小，但只占一半内存**（C/Java 里的 `float`）。
- **每个类型化数组构造器都有 `BYTES_PER_ELEMENT` 属性**，值为 **1、2、4 或 8**（取决于类型）。

> [!warning] `Uint8Array` vs `Uint8ClampedArray`
> 二者都能表示 0–255 的无符号字节。
> - `Uint8Array`：存入 **>255 或 <0** 的值会**"回绕"（wrap around）**得到别的值 —— **这正是内存底层的真实行为，所以非常快**。
> - `Uint8ClampedArray`：多做一次类型检查，**大于 255 就钳到 255、小于 0 就钳到 0，不回绕**。
>   （**这个钳制行为是 HTML `<canvas>` 元素操作像素颜色的底层 API 所要求的。**）

##### 11.2.2 Creating Typed Arrays（p294）

**方式一：构造器 + 一个数字（元素个数）**

```javascript
let bytes = new Uint8Array(1024);    // 1024 bytes
let matrix = new Float64Array(9);    // A 3x3 matrix
let point = new Int16Array(3);       // A point in 3D space
let rgba = new Uint8ClampedArray(4); // A 4-byte RGBA pixel value
let sudoku = new Int8Array(81);      // A 9x9 sudoku board
```

这样创建时，**元素保证被初始化为 `0`、`0n` 或 `0.0`**。

**方式二：静态工厂方法 `from()` / `of()`（与 `Array.from()` / `Array.of()` 用法一致）**

```javascript
let white = Uint8ClampedArray.of(255, 255, 255, 0);  // RGBA opaque white
let ints = Uint32Array.from(white);  // The same 4 numbers, but as ints
```

- `from()` 的第一个实参同样是**类数组或可迭代对象**，但**该对象的元素必须也是数字**。（字符串可迭代，但传给类型化数组的 `from()` 毫无意义。）
- **只用一个实参调用 `from()` 时，可以省略 `.from`，直接把可迭代/类数组对象传给构造器函数 —— 行为完全一样。**
- 构造器和 `from()` **都可以拷贝已有的类型化数组，同时可能改变类型**。

> [!warning] 截断是无声的
> 用已有数组/可迭代/类数组对象创建类型化数组时，**值可能被截断以适配类型约束，且没有任何警告或错误**：
> ```javascript
> // Floats truncated to ints, longer ints truncated to 8 bits
> Uint8Array.of(1.23, 2.99, 45000) // => new Uint8Array([1, 2, 200])
> ```

**方式三：基于 `ArrayBuffer`**

> [!note] `ArrayBuffer` 是什么
> **`ArrayBuffer` 是对一块内存的不透明引用**。用构造器创建，传入想分配的**字节数**：
> ```javascript
> let buffer = new ArrayBuffer(1024*1024);
> buffer.byteLength   // => 1024*1024; one megabyte of memory
> ```
> **`ArrayBuffer` 类本身不允许读写任何一个已分配的字节**，但可以创建**使用该 buffer 内存的类型化数组**来读写。

构造器签名：`new TypedArray(buffer, byteOffset?, length?)`

- 第一个实参 `ArrayBuffer`；第二个是**buffer 内的字节偏移**；第三个是**数组长度（以元素计，不是字节）**。
- 后两个都可选：**都省略** ⇒ 用满整个 buffer；**只省略 length** ⇒ 用从起始位置到 buffer 末尾的全部可用内存。
- **内存对齐**：**数组必须内存对齐** ⇒ 若指定 byteOffset，**该值应是类型大小的倍数**（`Int32Array` 要求 4 的倍数，`Float64Array` 要求 8 的倍数）。

```javascript
let asbytes = new Uint8Array(buffer);          // Viewed as bytes
let asints = new Int32Array(buffer);           // Viewed as 32-bit signed ints
let lastK = new Uint8Array(buffer, 1023*1024); // Last kilobyte as bytes
let ints2 = new Int32Array(buffer, 1024, 256); // 2nd kilobyte as 256 integers
```

> [!abstract] 视图（view）概念
> 这四个类型化数组是对同一个 `ArrayBuffer` 所代表内存的**四种不同视图**。
> **所有类型化数组底层都有一个 `ArrayBuffer**，即使你没有显式指定 —— 不传 buffer 调用构造器时，**会自动创建合适大小的 buffer**。类型化数组的 **`buffer` 属性**指向其底层 `ArrayBuffer`。
> **直接使用 `ArrayBuffer` 对象的理由**：有时你希望**对单个 buffer 建立多个类型化数组视图**。

##### 11.2.3 Using Typed Arrays（p296）

创建后可用**常规方括号语法**读写元素：

```javascript
// Return the largest prime smaller than n, using the sieve of Eratosthenes
function sieve(n) {
    let a = new Uint8Array(n+1);         // a[x] will be 1 if x is composite
    let max = Math.floor(Math.sqrt(n));  // Don't do factors higher than this
    let p = 2;                           // 2 is the first prime
    while(p <= max) {                    // For primes less than max
        for(let i = 2*p; i <= n; i += p) // Mark multiples of p as composite
            a[i] = 1;
        while(a[++p]) /* empty */;       // The next unmarked index is prime
    }
    while(a[n]) n--;                     // Loop backward to find the last prime
    return n;                            // And return it
}
```

> [!note] 实测收益（原书数据）
> 这段代码求"小于 n 的最大素数"，**与普通 JS 数组版本代码完全一样**，但改用 `Uint8Array()` 后：**运行快 4 倍多，内存少 8 倍**（作者实测）。

类型化数组**不是真正的数组**，但**重新实现了大部分数组方法**，用法几乎与普通数组一致：

```javascript
let ints = new Int16Array(10);       // 10 short integers
ints.fill(3).map(x=>x*x).join("")    // => "9999999999"
```

> [!warning] 三类数组方法在类型化数组上的可用性
> | 类别 | 方法 | 是否实现 |
> |---|---|---|
> | **会改变长度** | `push()`、`pop()`、`unshift()`、`shift()`、`splice()` | **未实现**（长度固定） |
> | **只改内容不改长度** | `sort()`、`reverse()`、`fill()` | **已实现** |
> | **返回新数组** | `map()`、`slice()` | **已实现，且返回与被调用者同类型的类型化数组** |
>
> 另外：**`length` 属性是只读的**。

##### 11.2.4 Typed Array Methods and Properties（p296）

**`set()` —— 一次写入多个元素（把常规数组或类型化数组的元素拷进类型化数组）：**

```javascript
let bytes = new Uint8Array(1024);        // A 1K buffer
let pattern = new Uint8Array([0,1,2,3]); // An array of 4 bytes
bytes.set(pattern);      // Copy them to the start of another byte array
bytes.set(pattern, 4);   // Copy them again at a different offset
bytes.set([0,1,2,3], 8); // Or just copy values direct from a regular array
bytes.slice(0, 12)       // => new Uint8Array([0,1,2,3,0,1,2,3,0,1,2,3])
```

- 第一个实参是数组或类型化数组；第二个可选实参是**元素偏移**（默认 0）。
- **在两个类型化数组之间拷贝时，操作极快。**

**`subarray()` vs `slice()` —— 关键区别：**

```javascript
let ints = new Int16Array([0,1,2,3,4,5,6,7,8,9]);       // 10 short integers
let last3 = ints.subarray(ints.length-3, ints.length);  // Last 3 of them
last3[0]       // => 7: this is the same as ints[7]
```

| | `slice()` | `subarray()` |
|---|---|---|
| 返回 | 一个**新的、独立的**类型化数组 | 一个**新的视图** |
| 内存 | **复制**元素，与原数组**不共享** | **不复制任何内存**，只是同一批底层值的新视图 |

```javascript
ints[9] = -1;  // Change a value in the original array and...
last3[2]       // => -1: it also changes in the subarray
```

**三个与底层 buffer 相关的属性：**

```javascript
last3.buffer                 // The ArrayBuffer object for a typed array
last3.buffer === ints.buffer // => true: both are views of the same buffer
last3.byteOffset             // => 14: this view starts at byte 14 of the buffer
last3.byteLength             // => 6: this view is 6 bytes (3 16-bit ints) long
last3.buffer.byteLength      // => 20: but the underlying buffer has 20 bytes
```

- **`buffer`**：数组的 `ArrayBuffer`；**`byteOffset`**：数组数据在底层 buffer 中的起始位置；**`byteLength`**：数组数据的**字节**长度。
- **恒定不变式**：`a.length * a.BYTES_PER_ELEMENT === a.byteLength // => true`

> [!warning] ArrayBuffer 不能用数字索引访问字节
> `ArrayBuffer` 只是**不透明的字节块**；你可以用类型化数组访问那些字节，但 **ArrayBuffer 本身不是类型化数组**。
> 小心：**你确实可以像对任何 JS 对象那样对 ArrayBuffer 用数字索引** —— 那**不会**让你访问 buffer 里的字节，只会造成令人困惑的 bug：
> ```javascript
> let bytes = new Uint8Array(8);
> bytes[0] = 1;           // Set the first byte to 1
> bytes.buffer[0]         // => undefined: buffer doesn't have index 0
> bytes.buffer[1] = 255;  // Try incorrectly to set a byte in the buffer
> bytes.buffer[1]         // => 255: this just sets a regular JS property
> bytes[1]                // => 0: the line above did not set the byte
> ```
> 即：`bytes.buffer[1] = 255` 只是在 ArrayBuffer 对象上**设置了一个普通 JS 属性**，与它的字节毫无关系。

> [!note] 两种构造路径
> ① 先用 `ArrayBuffer()` 构造器创建 buffer，再创建使用该 buffer 的类型化数组；
> ② **先创建一个初始类型化数组，再用该数组的 buffer 创建其他视图**：
> ```javascript
> let bytes = new Uint8Array(1024);            // 1024 bytes
> ```

```javascript
let ints = new Uint32Array(bytes.buffer);    // or 256 integers
let floats = new Float64Array(bytes.buffer); // or 128 doubles
```

##### 11.2.5 DataView and Endianness（p298）

类型化数组让你以 **8/16/32/64 位**为块来观察同一串字节 —— 这就暴露出**字节序（endianness）**问题：即**字节排列成更长"字"时的顺序**。

- **为效率，类型化数组使用底层硬件的原生字节序。**
- **小端（little-endian）**：数字字节在 ArrayBuffer 中按**最低有效 → 最高有效**排列。
- **大端（big-endian）**：按**最高有效 → 最低有效**排列。

```javascript
// If the integer 0x00000001 is arranged in memory as 01 00 00 00, then
// we're on a little-endian platform. On a big-endian platform, we'd get
// bytes 00 00 00 01 instead.
let littleEndian = new Int8Array(new Int32Array([1]).buffer)[0] === 1;
```

> [!warning] 处理外部数据时不要假设字节序
> 今天**最常见的 CPU 架构是小端**；但**许多网络协议和一些二进制文件格式要求大端字节序**。用类型化数组处理**来自网络或文件**的数据时，**不能假定平台字节序与数据的字节顺序一致**。
> 通用规则：处理外部数据时，**可以用 `Int8Array` / `Uint8Array` 把数据看成单字节序列**，但**不应使用其他多字节字长的类型化数组**。 → 改用 **`DataView`**。

```javascript
// Assume we have a typed array of bytes of binary data to process. First,
// we create a DataView object so we can flexibly read and write
// values from those bytes
let view = new DataView(bytes.buffer,
                        bytes.byteOffset,
                        bytes.byteLength);
let int = view.getInt32(0);     // Read big-endian signed int from byte 0
int = view.getInt32(4, false);  // Next int is also big-endian
int = view.getUint32(8, true);  // Next int is little-endian and unsigned
view.setUint32(8, int, false);  // Write it back in big-endian format
```

> [!abstract] DataView API 规则
> **`DataView` 为 10 种类型化数组类（不含 `Uint8ClampedArray`）各定义了 10 个 get 方法**：`getInt16()`、`getUint32()`、`getBigInt64()`、`getFloat64()` 等。
> - **get 方法**：第一个实参 = **值在 ArrayBuffer 中的字节偏移**；**除 `getInt8()` / `getUint8()` 外**，都接受**可选的布尔第二实参** —— **省略或 `false` ⇒ 大端；`true` ⇒ 小端**。
> - **set 方法（10 个对应方法）**：第一个实参 = 偏移；第二个实参 = **要写入的值**；**除 `setInt8()` / `setUint8()` 外**，都接受**可选的布尔第三实参** —— **省略或 `false` ⇒ 大端（最高有效字节在前）；`true` ⇒ 小端（最低有效字节在前）**。

> [!note] 能力边界
> 类型化数组 + `DataView` 给了你处理二进制数据的全部工具 ⇒ 可以写出**解压 ZIP 文件、从 JPEG 文件中提取元数据**这类 JS 程序。

#### 11.3 Pattern Matching with **正则表达式** Regular Expressions（p299）

> [!tip] 节内结构
> 正则表达式是**描述文本模式的对象**。JS 用 **`RegExp` 类**表示正则；**`String` 和 `RegExp` 都定义了使用正则的方法**，可在文本上执行强大的**模式匹配**与**搜索替换**。
> 但要有效使用 RegExp API，**还必须学会用正则文法（regular expression grammar）描述文本模式** —— 它本质上是一门**自成体系的迷你编程语言**。
> 好消息：JS 正则文法**与许多其他语言所用的文法非常相似**；而且投入学习 JS 正则的努力**在其他编程语境中同样有用**。
> 下面**先讲文法**，再讲如何配合 `String` 和 `RegExp` 类的方法使用。

##### 11.3.1 Defining Regular Expressions（p299）

**字面量语法**：正则字面量是**一对斜杠 `/` 之间的字符**（类比字符串字面量是引号之间的字符）。

```javascript
let pattern = /s$/;              // 匹配任何以字母 "s" 结尾的字符串
let pattern = new RegExp("s$");  // 等价的构造器写法
```

- 模式由一系列字符组成。**大多数字符（含所有字母数字字符）只是按字面匹配自身** ⇒ `/java/` 匹配任何含子串 `"java"` 的字符串。
- 另一些字符**不按字面匹配，而有特殊含义** ⇒ `/s$/` 里 `s` 按字面匹配自身，`$` 是**匹配字符串结尾**的特殊元字符。

**标志（flags）**：在字面量**第二个斜杠之后**指定，或作为 `RegExp()` 构造器的**第二个字符串实参**。

```javascript
let pattern = /s$/i;   // i 标志 ⇒ 大小写不敏感，匹配以 "s" 或 "S" 结尾
```

###### 字面字符（Literal characters）

所有字母和数字字符按字面匹配自身。JS 正则还支持若干**以反斜杠 `\` 开头的转义序列**来表示某些非字母字符。

> [!info] 建议复习原书图表：第 300-301 页 - 表 11-1「Regular-expression literal characters」
> 要点：正则里 `\n` 匹配字符串中的**字面换行符**；`\u{n}` 语法**只在带 `u` 标志的正则里受支持**。

| 字符 | 匹配 |
|---|---|
| 字母数字字符 | 它自身 |
| `\0` | NUL 字符（`\u0000`） |
| `\t` | 制表符（`\u0009`） |
| `\n` | 换行（`\u000A`） |
| `\v` | 垂直制表符（`\u000B`） |
| `\f` | 换页（`\u000C`） |
| `\r` | 回车（`\u000D`） |
| `\xnn` | 由十六进制数 `nn` 指定的 Latin 字符；如 `\x0A` 等同 `\n` |
| `\uxxxx` | 由十六进制数 `xxxx` 指定的 Unicode 字符；如 `\u0009` 等同 `\t` |
| `\u{n}` | 由码点 `n` 指定的 Unicode 字符，`n` 为 **1 到 6 个十六进制数字，介于 0 与 10FFFF**。注意：**此语法只在使用 `u` 标志的正则中受支持** |
| `\cX` | 控制字符 `^X`；如 `\cJ` 等价于换行符 `\n` |

**在正则中有特殊含义的标点字符：**

```
^ $ . * + ? = ! : | \ / ( ) [ ] { }
```

> [!warning] 转义规则
> - 其中一些字符**只在正则的特定上下文中**有特殊含义，在其他上下文按字面处理。
> - **通行的安全规则**：想在正则里**按字面包含上述任何标点字符，必须在前面加 `\`**。
> - 其他标点（如引号、`@`）**没有特殊含义，按字面匹配自身**。
> - **记不清哪些标点需要转义时，在任何标点前加反斜杠都是安全的。**
> - 反过来：**许多字母和数字在前面加反斜杠后具有特殊含义** ⇒ **想按字面匹配的字母或数字不要加反斜杠转义**。
> - 想按字面包含**反斜杠**，当然要用反斜杠转义它 ⇒ 匹配含反斜杠的字符串：`/\\/`。
> - **用 `RegExp()` 构造器时，正则里的所有反斜杠都要加倍**（因为字符串也用反斜杠作转义字符）。

###### 字符类（Character classes）

把单个字面字符放进**方括号**组合成字符类：**匹配其中所含的任意一个字符**。

```javascript
/[abc]/    // 匹配 a、b 或 c 中的任意一个
/[^abc]/   // 取反字符类：匹配除 a、b、c 之外的任意一个字符
/[a-z]/    // 连字符表示范围：任意小写拉丁字母
/[a-zA-Z0-9]/
```

> [!tip] 两个小细节
> - 取反字符类由**左括号内的第一个字符为脱字符 `^`** 来指定。
> - 想在字符类里包含**真正的连字符**，就**把它放在右括号前的最后一个位置**。

> [!info] 建议复习原书图表：第 302 页 - 表 11-2「Regular expression character classes」
> 常用类的简写转义；注意**其中若干字符类转义只匹配 ASCII 字符，并未扩展到 Unicode**（可显式自定义 Unicode 字符类，如 `/[\u0400-\u04FF]/` 匹配任意一个西里尔字符）。

| 字符 | 匹配 |
|---|---|
| `[...]` | 方括号内的任意一个字符 |
| `[^...]` | **不在**方括号内的任意一个字符 |
| `.` | **除换行符或其他 Unicode 行终止符之外**的任意字符。**若 RegExp 使用 `s` 标志，则句点匹配包括行终止符在内的任意字符** |
| `\w` | 任意 ASCII 单词字符，等价于 `[a-zA-Z0-9_]` |
| `\W` | 任意非 ASCII 单词字符，等价于 `[^a-zA-Z0-9_]` |
| `\s` | 任意 Unicode 空白字符 |
| `\S` | 任意非 Unicode 空白的字符 |
| `\d` | 任意 ASCII 数字，等价于 `[0-9]` |
| `\D` | 任意非 ASCII 数字的字符，等价于 `[^0-9]` |
| `[\b]` | **字面退格符（特例）** |

> [!note] 特殊字符类转义可在方括号内使用
> `\s` 匹配任意空白、`\d` 匹配任意数字 ⇒ `/[\s\d]/` 匹配任意一个空白字符或数字。
> **唯一特例**：`\b` 在正则里有特殊含义（单词边界）；**用在字符类内时表示退格字符** ⇒ 要在正则里表示字面退格符，用单元素字符类 `/[\b]/`。

###### Unicode 字符类（ES2018）

带 **`u` 标志**时支持 `\p{...}` 及其取反 `\P{...}`。（2020 年初：**Node、Chrome、Edge、Safari 已实现，Firefox 未实现**。）这些字符类**基于 Unicode 标准定义的属性**，其代表的字符集**可能随 Unicode 演进而变化**。

| 需求 | 写法 |
|---|---|
| 匹配**任意书写系统**中的一个十进制数字 | `/\p{Decimal_Number}/u` |
| 匹配任意语言中**非**十进制数字的字符 | `/\p{Decimal_Number}` 改成大写 `P`：`\P{Decimal_Number}` |
| 匹配**任意类数字**字符（含分数、罗马数字） | `\p{Number}` |
| 国际化的 `\w` 近似 | `/[\p{Alphabetic}\p{Decimal_Number}\p{Mark}]/u`（要更完整还需加 `Connector_Punctuation` 和 `Join_Control`） |
| 匹配特定字母表/文字系统的字符 | `/\p{Script=Greek}/u`、`/\p{Script=Cyrillic}/u` |

> [!note] `"Decimal_Number"` 和 `"Number"` **不是 JS 或正则文法专有的**，它们是 **Unicode 标准定义的字符类别名**。

###### 重复（Repetition）

已学语法只能描述**两位数** `/\d\d/`、**四位数** `/\d\d\d\d/`；要描述"任意位数"或"三个字母后跟一个可选数字"就需要**重复语法**。**指定重复的语法字符总是跟在它所修饰的模式之后。**

> [!info] 建议复习原书图表：第 303 页 - 表 11-3「Regular expression repetition characters」

| 字符 | 含义 |
|---|---|
| `{n,m}` | 前一项**至少 n 次、至多 m 次** |
| `{n,}` | 前一项 **n 次或更多** |
| `{n}` | 前一项**恰好 n 次** |
| `?` | 前一项**零次或一次**（即可选），等价 `{0,1}` |
| `+` | 前一项**一次或多次**，等价 `{1,}` |
| `*` | 前一项**零次或多次**，等价 `{0,}` |

```javascript
let r = /\d{2,4}/; // Match between two and four digits
r = /\w{3}\d?/;    // Match exactly three word characters and an optional digit
r = /\s+java\s+/;  // Match "java" with one or more spaces before and after
r = /[^(]*/;       // Match zero or more characters that are not open parens
```

> [!warning] 两个陷阱
> 1. **重复修饰符只作用于紧邻其前的单个字符或字符类**。要对更复杂的表达式重复，必须**用括号定义组**。
> 2. **`*` 和 `?` 允许匹配"零个"** ⇒ 它们**可以什么都不匹配**。例如 `/a*/` **确实能匹配字符串 `"bbbb"`**，因为该串含**零个**字母 a！

###### 非贪婪重复（Non-greedy repetition）

表 11-3 的重复字符**默认尽可能多地匹配**（同时仍允许正则后续部分匹配）—— 这叫**贪婪（greedy）**。

在重复字符后**跟一个问号**即为非贪婪：`??`、`+?`、`*?`，甚至 `{1,5}?`。

```javascript
/a+/   // 对 "aaa" 匹配全部三个字母
/a+?/  // 对 "aaa" 只匹配第一个字母 a
```

> [!warning] 非贪婪不一定给出你期望的结果
> `/a+b/` 对 `"aaab"` 匹配整个字符串。改成非贪婪 `/a+?b/`（"b 前面尽可能少的 a"），对 `"aaab"` **你以为会只匹配一个 a 加 b，实际上仍然匹配整个字符串**。
> **原因：正则匹配的做法是"在字符串中寻找第一个可能产生匹配的位置"。** 既然**从字符串第一个字符起就有可能匹配**，那么**从后续字符开始的更短匹配根本不会被考虑**。

###### 选择、分组与引用（Alternation, grouping, and references）

- **`|`** 分隔可选分支：`/ab|cd|ef/` 匹配 `"ab"` 或 `"cd"` 或 `"ef"`；`/\d{3}|[a-z]{4}/` 匹配三个数字**或**四个小写字母。
- **分支从左到右依次尝试，找到匹配就停**：**左分支匹配了，右分支就被忽略，即使右分支本可产生"更好"的匹配** ⇒ `/a|ab/` 对 `"ab"` **只匹配第一个字母**。

**括号的两个用途：**

1. **把若干项组合成单个子表达式**，使其可被 `|`、`*`、`+`、`?` 等当作一个单元处理。
   - `/java(script)?/` 匹配 `"java"` 后跟可选的 `"script"`；
   - `/(ab|cd)+|ef/` 匹配 `"ef"`，或 `"ab"`/`"cd"` 的一次或多次重复。
2. **在完整模式中定义子模式**，以便**事后提取**目标字符串中与某个括号子模式匹配的那部分。
   - 例：找"一个或多个小写字母后跟一个或多个数字"，用 `/[a-z]+\d+/`；若只关心末尾数字，写成 `/[a-z]+(\d+)/`，就能把数字提取出来。

**反向引用（backreference）**：`\` 后跟数字，引用**同一正则中先前出现的子表达式**。`\1` 引用第一个子表达式，`\3` 引用第三个。**因为子表达式可嵌套，计数的是左括号的位置**：

```javascript
/([Jj]ava([Ss]cript)?)\sis\s(fun\w*)/
//                  嵌套的 ([Ss]cript) 被引用为 \2
```

> [!abstract] 反向引用引用的是"文本"，不是"模式"
> 对先前子表达式的引用**不是引用该子表达式的模式，而是引用与该模式实际匹配的文本** ⇒ 可用来**强制字符串中不同部分含有完全相同的字符**。

```javascript
/['"][^'"]*['"]/     // 匹配单/双引号内零个或多个字符，但不要求首尾引号配对
/(['"])[^'"]*\1/     // 用反向引用要求首尾引号配对
```

> [!warning] 字符类里不能用反向引用
> **在字符类中使用引用是不合法的** ⇒ 不能写 `/(['"])[^\1]*\1/`。

**只分组、不编号：`(?: ... )`**

```javascript
/([Jj]ava(?:[Ss]cript)?)\sis\s(fun\w*)/
// (?:[Ss]cript) 仅为分组（好让 ? 作用于整组），不产生引用
// 所以此正则中 \2 指的是 (fun\w*) 匹配的文本
```

> [!info] 建议复习原书图表：第 305-306 页 - 表 11-4「Regular expression alternation, grouping, and reference characters」

| 字符 | 含义 |
|---|---|
| `\|` | **选择**：匹配左边或右边的子表达式 |
| `(...)` | **分组**：把各项组合成可被 `*`、`+`、`?`、`\|` 等使用的单一单元；**并记住该组匹配的字符，供后续引用** |
| `(?:...)` | **仅分组**：组合成单一单元，但**不记住**该组匹配的字符 |
| `\n` | 匹配**第 n 个组首次匹配时匹配到的相同字符**。组是（可能嵌套的）括号内的子表达式；**组号通过从左到右数左括号来分配**；**用 `(?:` 形成的组不编号** |

###### 命名捕获组（Named Capture Groups，ES2018）

用 **`(?<...>`** 代替 `(`，把名字放在尖括号之间：

```javascript
/(?<city>\w+) (?<state>[A-Z]{2}) (?<zipcode>\d{5})(?<zip9>-\d{4})?/
```

- 好处：① 可按**名字**而非编号引用匹配文本；② **读代码的人更容易理解该部分正则的用途**。
- 2020 年初：**Node、Chrome、Edge、Safari 已实现，Firefox 尚未实现**。
- **命名反向引用**：`\k<name>`
  ```javascript
  /(?<quote>['"])[^'"]*\k<quote>/
  ```
  `\k<quote>` 是对捕获左引号的那个命名组的**命名反向引用**。

###### 指定匹配位置（Specifying match position）

多数正则元素**匹配字符串中的一个字符**（如 `\s` 匹配一个空白字符）；另一些元素**匹配字符之间的位置**，而非实际字符 —— 这类元素有时被称为**锚（anchor）**，因为它们把模式锚定到搜索串中的特定位置。

> [!info] 建议复习原书图表：第 307-308 页 - 表 11-5「Regular expression anchor characters」

| 字符 | 含义 |
|---|---|
| `^` | 匹配**字符串开头**；使用 `m` 标志时匹配**行首** |
| `$` | 匹配**字符串结尾**；使用 `m` 标志时匹配**行尾** |
| `\b` | 匹配**单词边界**：`\w` 与 `\W` 之间的位置，或 `\w` 字符与字符串开头/结尾之间的位置。（注意：`[\b]` 匹配退格符） |
| `\B` | 匹配**不是**单词边界的位置 |
| `(?=p)` | **正向先行断言**：要求后续字符匹配模式 `p`，但**不把这些字符包含在匹配结果中** |
| `(?!p)` | **负向先行断言**：要求后续字符**不**匹配模式 `p` |

```javascript
/^JavaScript$/          // 匹配单独成行的 "JavaScript"
/\bJava\b/              // 匹配作为独立单词的 "Java"（不是 "JavaScript" 里的前缀）
/\B[Ss]cript/           // 匹配 "JavaScript" 和 "postscript"，但不匹配 "script" 或 "Scripting"
/[Jj]ava([Ss]cript)?(?=\:)/   // 后面必须有冒号
/Java(?!Script)([A-Z]\w*)/    // "Java" 后不能紧跟 "Script"
```

> [!tip] 为什么 `\bJava\b` 比 `\sJava\s` 好
> `/\sJava\s/` 要求单词两侧都有空格，有**两个问题**：① **不匹配出现在字符串开头或结尾的 "Java"**；② 即使匹配了，**返回的匹配串带着前导和尾随空格**，不是想要的结果。
> ⇒ 用 `\s` 匹配实际空格字符，不如用 `\b` **锚定到单词边界**。

###### 后行断言（Lookbehind Assertions，ES2018）

与先行断言类似，但**指向当前匹配位置之前的文本**。2020 年初：**Node、Chrome、Edge 已实现，Firefox 和 Safari 未实现**。

- **正向后行断言**：`(?<=...)`；**负向后行断言**：`(?<!...)`

```javascript
/(?<= [A-Z]{2} )\d{5}/                          // 只匹配紧跟在两个大写字母州缩写之后的 5 位邮编
/(?<![\p{Currency_Symbol}\d.])\d+(\.\d+)?/u     // 匹配前面没有 Unicode 货币符号的一串数字
```

###### 标志（Flags）

JS 定义 **6 个标志**，各由单个字母表示；可**任意组合、任意顺序**（如 `uig`、`gui` 等）。

| 标志 | 含义 |
|---|---|
| `g` | **global**：打算用它找出字符串中**所有**匹配，而不只是第一个。**不改变模式匹配的方式，但会显著改变 `String.match()` 和 `RegExp.exec()` 的行为** |
| `i` | 匹配**大小写不敏感** |
| `m` | **multiline** 模式：`^` 和 `$` **既匹配整个字符串的开头/结尾，也匹配字符串中各行的开头/结尾** |
| `s` | 与 `m` 一样对含换行的文本有用。**通常 `.` 匹配除行终止符外的任意字符；使用 `s` 标志后 `.` 匹配包括行终止符在内的任意字符**。**ES2018 加入**；2020 年初 Node/Chrome/Edge/Safari 支持，Firefox 不支持 |
| `u` | **Unicode**：让正则匹配**完整的 Unicode 码点**，而不是匹配 16 位值。**ES6 引入**。 |
| `y` | **sticky**：应从**字符串开头**或**上一次匹配之后的第一个字符**处开始匹配。用于"找单个匹配"的正则时，**效果相当于给它加上 `^` 锚定到字符串开头**；用于**反复查找全部匹配**时，会让 `String.match()` 和 `RegExp.exec()` 强制**每次后续匹配都锚定在上一次结束的位置** |

> [!warning] 强烈建议养成默认加 `u` 标志的习惯
> **除非有理由不加，否则应对所有正则使用 `u` 标志。** 不加的话，你的正则**无法很好处理含 emoji 以及其他需要超过 16 位表示的字符（包括许多中文字符）的文本**。
> 具体差别：**没有 `u` 标志时，`.` 匹配任意 1 个 UTF-16 16 位值；有 `u` 标志时，`.` 匹配一个 Unicode 码点，包括那些超过 16 位的。**
> 另外，设置 `u` 标志还**启用 `\u{...}` 转义序列**，以及 **`\p{...}` Unicode 字符类记法**。

##### 11.3.2 String Methods for Pattern Matching（p310）

> [!tip] 切换到 API
> 前面一直在讲**定义正则所用的文法**；从这里开始讲**如何在 JS 代码里真正使用正则**。
> 本节先讲**使用正则做模式匹配与搜索替换的字符串方法**；后续小节继续讨论 `RegExp` 对象及其方法和属性。

**`String` 支持四个使用正则的方法。**

##### search()

最简单的一个：接受正则实参，返回**第一个匹配子串起始处的字符位置**，**没有匹配则返回 `−1`**。

```javascript
"JavaScript".search(/script/ui)  // => 4
"Python".search(/script/ui)      // => -1
```

> [!warning] `search()` 的两个特性
> 1. **若实参不是正则，会先传给 `RegExp` 构造器转换成正则。**
> 2. **`search()` 不支持全局搜索 —— 它会忽略正则实参的 `g` 标志。**

##### replace()

`replace()` 执行**搜索并替换**。第一个实参是正则，第二个实参是**替换字符串**。

- 正则**带 `g` 标志** ⇒ 替换**所有**匹配；**否则只替换找到的第一个**匹配。
- **若第一个实参是字符串而非正则**，则**按该字符串字面搜索**（**不像 `search()` 那样**转成正则）。

```javascript
// No matter how it is capitalized, replace it with the correct capitalization
text.replace(/javascript/gi, "JavaScript");
```

> [!abstract] `$n` 在替换字符串中的魔法
> 括号子表达式**从左到右编号**，且正则**记住每个子表达式匹配的文本**。**若替换字符串中出现 `$` 后跟数字，`replace()` 会用该编号子表达式匹配的文本替换这两个字符。**
> ```javascript
> // A quote is a quotation mark, followed by any number of
> // nonquotation mark characters (which we capture), followed
> // by another quotation mark.
> let quote = /"([^"]*)"/g;
> // Replace the straight quotation marks with guillemets
> // leaving the quoted text (stored in $1) unchanged.
> 'He said "stop"'.replace(quote, '«$1»')  // => 'He said «stop»'
> ```
> **命名捕获组**则按名字引用：
> ```javascript
> let quote = /"(?<quotedText>[^"]*)"/g;
> 'He said "stop"'.replace(quote, '«$<quotedText>»')  // => 'He said «stop»'
> ```

**第二个实参也可以是函数**（用来计算替换值）。替换函数的实参序列：

1. **整个匹配的文本**；
2. 若正则有捕获组，**各捕获组捕获到的子串**（依次）；
3. **匹配在字符串中的位置**；
4. **调用 `replace()` 的那个完整字符串**；
5. 最后，若正则含**命名捕获组**，则还有一个对象 —— **属性名对应组名，值对应匹配文本**。

```javascript
let s = "15 times 15 is 225";
s.replace(/\d+/gu, n => parseInt(n).toString(16))  // => "f times f is e1"
```

##### match()

`match()` 是 String 正则方法中**最通用**的一个。只接受一个正则实参（或把实参传给 `RegExp()` 构造器转换），**返回一个包含匹配结果的数组，没找到匹配则返回 `null`**。

**带 `g` 标志** ⇒ 返回**字符串中出现的所有匹配**组成的数组：

```javascript
"7 plus 8 equals 15".match(/\d+/g)  // => ["7", "8", "15"]
```

**不带 `g` 标志** ⇒ 不做全局搜索，**只找第一个匹配**，但仍返回数组，**元素含义完全不同**：

- **`a[0]`** = 完整匹配的字符串；
- **其余元素** = 与各个括号捕获组匹配的子串。
- 与 `replace()` 对照：**`a[1]` 就是 `$1`，`a[2]` 就是 `$2`，依此类推。**

```javascript
// A very simple URL parsing RegExp
let url = /(\w+):\/\/([\w.]+)\/(\S*)/;
let text = "Visit my blog at http://www.example.com/~david";
let match = text.match(url);
let fullurl, protocol, host, path;
if (match !== null) {
    fullurl = match[0];   // fullurl == "http://www.example.com/~david"
    protocol = match[1];  // protocol == "http"
    host = match[2];      // host == "www.example.com"
    path = match[3];      // path == "~david"
}
```

> [!note] 语料/来源提示（原书脚注 5）
> **用正则解析 URL 不是好主意** —— 更健壮的 URL 解析器见 **§11.9**。

**非全局情形下，返回的数组还带有一些对象属性：**

| 属性 | 含义 |
|---|---|
| `input` | 调用 `match()` 的那个字符串 |
| `index` | 匹配在该字符串中**开始的位置** |
| `groups` | 若正则含**命名捕获组**，则为对象：属性名对应组名、值对应匹配文本 |

```javascript
let url = /(?<protocol>\w+):\/\/(?<host>[\w.]+)\/(?<path>\S*)/;
let text = "Visit my blog at http://www.example.com/~david";
let match = text.match(url);
match[0]               // => "http://www.example.com/~david"
match.input            // => text
match.index            // => 17
match.groups.protocol  // => "http"
match.groups.host      // => "www.example.com"
match.groups.path      // => "~david"
```

**`y` 标志带来的差异：**

- **同时设 `g` 和 `y`** ⇒ 仍返回匹配字符串数组（同只有 `g`）；但**第一个匹配必须从字符串开头开始**，且**每个后续匹配必须紧接在上一个匹配之后的字符处开始**。
- **只设 `y`（无 `g`）** ⇒ 尝试找**单个匹配**，**默认被约束在字符串开头**。可通过设置 RegExp 对象的 **`lastIndex`** 属性来改变起始位置。**若找到匹配，`lastIndex` 会自动更新为匹配后第一个字符的位置** ⇒ 再调一次 `match()` 就会找下一个匹配。

```javascript
let vowel = /[aeiou]/y;  // Sticky vowel match
"test".match(vowel)      // => null: "test" does not begin with a vowel
vowel.lastIndex = 1;     // Specify a different match position
"test".match(vowel)[0]   // => "e": we found a vowel at position 1
vowel.lastIndex          // => 2: lastIndex was automatically updated
"test".match(vowel)      // => null: no vowel at position 2
vowel.lastIndex          // => 0: lastIndex gets reset after failed match
```

> [!tip] 等价关系
> **把一个非全局正则传给字符串的 `match()` 方法，等同于把该字符串传给该正则的 `exec()` 方法** —— **返回的数组及其属性在两种情况下都相同**。

##### matchAll()（ES2020）

- **期望一个带 `g` 标志的 RegExp**。
- **不返回匹配子串数组**，而是返回一个**迭代器**，产出**与 `match()` 用于非全局 RegExp 时返回的那种"匹配对象"**。
- ⇒ **`matchAll()` 是遍历字符串中所有匹配最简单、最通用的方式。**

```javascript
// One or more Unicode alphabetic characters between word boundaries
const words = /\b\p{Alphabetic}+\b/gu; // \p is not supported in Firefox yet
const text = "This is a naïve test of the matchAll() method.";
for(let word of text.matchAll(words)) {
    console.log(`Found '${word[0]}' at index ${word.index}.`);
}
```

> [!tip] matchAll 不会踩 lastIndex 的坑
> 你可以设置 RegExp 对象的 `lastIndex` 来告诉 `matchAll()` 从哪个下标开始匹配；但**与其他模式匹配方法不同，`matchAll()` 从不修改它所调用的 RegExp 的 `lastIndex`** —— 这**大大降低了写出 bug 的可能性**。

##### split()

`split()` 用实参作为**分隔符**，把调用它的字符串拆成子串数组。可接受字符串实参：

```javascript
"123,456,789".split(",")           // => ["123", "456", "789"]
```

也可接受正则 ⇒ 可以指定**更通用的分隔符**（如两侧带任意空白的逗号）：

```javascript
"1, 2, 3,\n4, 5".split(/\s*,\s*/)  // => ["1", "2", "3", "4", "5"]
```

> [!note] 令人意外的行为
> **如果用 RegExp 分隔符，且该正则包含捕获组，那么与捕获组匹配的文本也会被包含在返回的数组中：**
> ```javascript
> const htmlTag = /<([^>]+)>/;  // < followed by one or more non->, followed by >
> "Testing<br/>1,2,3".split(htmlTag)  // => ["Testing", "br/", "1,2,3"]
> ```

##### 11.3.3 The RegExp Class（p314）

**`RegExp()` 构造器**接受**一个或两个字符串实参**，创建新的 RegExp 对象。

- 第一个实参 = **正则主体**（即正则字面量中出现在斜杠之间的文本）。
- **字符串字面量和正则都用 `\` 作转义字符** ⇒ **把正则作为字符串字面量传给 `RegExp()` 时，必须把每个 `\` 替换成 `\\`。**
- 第二个实参**可选**，表示标志，应为 `g`、`i`、`m`、`s`、`u`、`y` 的任意组合。

```javascript
// Find all five-digit numbers in a string. Note the double \\ in this case.
let zipcode = new RegExp("\\d{5}", "g");
```

> [!tip] 何时必须用 `RegExp()` 构造器
> **当正则需要动态创建、因而无法用正则字面量语法表示时。** 典型例子：**搜索用户输入的字符串 —— 该正则必须在运行时用 `RegExp()` 创建。**
> 另外，**第一个实参也可以传一个 RegExp 对象**（而不是字符串）⇒ **可以拷贝一个正则并改变它的标志**：
> ```javascript
> let exactMatch = /JavaScript/;
> let caseInsensitive = new RegExp(exactMatch, "i");
> ```

**RegExp 实例属性：**

| 属性 | 说明 |
|---|---|
| `source` | **只读**。正则的**源文本**：正则字面量中出现在斜杠之间的字符 |
| `flags` | **只读**。表示 RegExp 各标志的字母组成的字符串 |
| `global` | **只读**布尔。设置了 `g` 标志为 `true` |
| `ignoreCase` | **只读**布尔。设置了 `i` 标志为 `true` |
| `multiline` | **只读**布尔。设置了 `m` 标志为 `true` |
| `dotAll` | **只读**布尔。设置了 `s` 标志为 `true` |
| `unicode` | **只读**布尔。设置了 `u` 标志为 `true` |
| `sticky` | **只读**布尔。设置了 `y` 标志为 `true` |
| `lastIndex` | **可读写整数**。对带 **`g` 或 `y`** 标志的模式，指定**下一次搜索从哪个字符位置开始**。被 `exec()` 和 `test()` 使用 |

###### test()

最简单的用法：接受单个字符串实参，**匹配则返回 `true`，否则返回 `false`**。

> [!note] 实现关系
> `test()` 的实现就是**调用（复杂得多的）`exec()`**，**`exec()` 返回非 null 就返回 `true`**。

###### exec()

**`exec()` 是使用正则最通用、最强大的方式。** 接受单个字符串实参，在其中查找匹配：

- **没找到** ⇒ 返回 **`null`**。
- **找到** ⇒ 返回一个数组，**与 `match()` 在非全局搜索时返回的数组一样**：
  - 元素 0 = 与整个正则匹配的字符串；
  - 后续元素 = 各捕获组匹配的子串；
  - 命名属性：**`index`**（匹配发生的字符位置）、**`input`**（被搜索的字符串）、**`groups`**（若已定义，指向保存各命名捕获组匹配子串的对象）。

> [!abstract] `exec()` 与 `match()` 的关键差别
> **与 `String.match()` 不同，`exec()` 无论正则是否带全局 `g` 标志，都返回同一种数组。**
> `match()` 传全局正则时返回"匹配数组"；而 **`exec()` 总是返回单个匹配，并提供该匹配的完整信息**。
> 当在带 **`g`** 或 **`y`** 标志的正则上调用 `exec()` 时，它**查询 RegExp 对象的 `lastIndex` 属性来决定从哪里开始查找**（**若设了 `y`，还会把匹配约束在必须从该位置开始**）。
> - 新建的 RegExp 对象 `lastIndex` 为 0 ⇒ 从字符串开头开始搜索。
> - **每次 `exec()` 成功找到匹配，就把 `lastIndex` 更新为匹配文本之后第一个字符的下标。**
> - **`exec()` 找不到匹配时，把 `lastIndex` 重置为 0。**
> ⇒ 这个特殊行为使你可以**反复调用 `exec()` 来遍历字符串中的所有匹配**。（不过 ES2020 起 `String.matchAll()` 是更简单的做法。）

```javascript
let pattern = /Java/g;
let text = "JavaScript > Java";
let match;
while((match = pattern.exec(text)) !== null) {
    console.log(`Matched ${match[0]} at ${match.index}`);
    console.log(`Next search begins at ${pattern.lastIndex}`);
}
// 该循环会运行两次
```

###### The lastIndex Property and RegExp Reuse（p317）

> [!warning] JS 正则 API 的"最别扭之处"
> **`lastIndex` 属性配合 `g` / `y` 标志的使用，是这套 API 里特别 awkward 的一部分。** 用这些标志时，调用 `match()`、`exec()`、`test()` 要格外小心 —— **这些方法的行为依赖于 `lastIndex`，而 `lastIndex` 的值又取决于你此前对该 RegExp 对象做过什么** ⇒ **极易写出有 bug 的代码**。

**坑一：在循环条件里用正则字面量 ⇒ 可能无限循环**

```javascript
let match, positions = [];
while((match = /<p>/g.exec(html)) !== null) { // POSSIBLE INFINITE LOOP
    positions.push(match.index);
}
```

> **原因**：**循环的每一轮都在创建一个新的 RegExp 对象，其 `lastIndex` 为 0** ⇒ `exec()` 总是从字符串开头开始 ⇒ 只要有匹配就会反复匹配。
> **解法**：**把 RegExp 定义一次、存进变量**，让每轮迭代用的是同一个 RegExp 对象。

**坑二：反过来，复用 RegExp 对象有时也是错的**

```javascript
let dictionary = [ "apple", "book", "coffee" ];
let doubleLetterWords = [];
let doubleLetter = /(\w)\1/g;
for(let word of dictionary) {
    if (doubleLetter.test(word)) {
        doubleLetterWords.push(word);
    }
}
doubleLetterWords  // => ["apple", "coffee"]: "book" is missing!
```

> **原因**：设了 `g` 标志 ⇒ **成功匹配后 `lastIndex` 被改变**，而 `test()`（基于 `exec()`）**从 `lastIndex` 指定的位置开始搜索**。匹配完 "apple" 里的 "pp" 后 `lastIndex` 是 3 ⇒ 搜索 "book" 时从第 3 位开始，**看不到它里面的 "oo"**。
> **三种修法**：① 去掉 `g` 标志（本例中本不必要）；② 把正则字面量**移进循环体**，每轮重新创建；③ 每次调用 `test()` 前**显式把 `lastIndex` 重置为 0**。

> [!tip] 教训与建议
> **`lastIndex` 让 RegExp API 容易出错。使用 `g` 或 `y` 标志并配合循环时要格外小心。**
> **在 ES2020 及以后，用 `String.matchAll()` 代替 `exec()` 来绕开这个问题** —— **`matchAll()` 不会修改 `lastIndex`。**

#### 11.4 Dates and Times（p318）

`Date` 类是 JS 处理日期和时间的 API。

```javascript
let now = new Date();     // The current time（无实参 ⇒ 当前日期时间）
let epoch = new Date(0);  // Midnight, January 1st, 1970, GMT（一个数字实参 ⇒ 自 1970 纪元起的毫秒数）
let century = new Date(2100,         // Year 2100
                       0,            // January
                       1,            // 1st
                       2, 3, 4, 5);  // 02:03:04.005, local time
```

> [!warning] Date API 的一个怪癖
> **一年中第一个月的编号是 `0`，但一个月中第一天的编号是 `1`。**
> 若**省略时间字段**，`Date()` 构造器把它们**全部默认为 0**（即时间设为午夜）。
> 传多个数字时，构造器按**本地计算机所设的时区**解释。

**指定 UTC：** 用静态方法 **`Date.UTC()`** —— 接受与 `Date()` 构造器相同的实参，**按 UTC 解释**，返回**毫秒时间戳**，可再传给 `Date()` 构造器：

```javascript
// Midnight in England, January 1, 2100
let century = new Date(Date.UTC(2100, 0, 1));
```

> [!tip] 打印与显示
> **打印一个日期（如 `console.log(century)`）默认按本地时区显示。** 想以 UTC 显示，**必须显式用 `toUTCString()` 或 `toISOString()` 转成字符串**。

**传字符串**：构造器会尝试把该字符串**解析为日期和时间规范**，能解析 `toString()`、`toUTCString()`、`toISOString()` 所产生的格式：

```javascript
let century = new Date("2100-01-01T00:00:00Z");  // An ISO format date
```

**get/set 方法**：每个字段都有**本地时间版**和 **UTC 版**两 form。

```javascript
let d = new Date();                  // Start with the current date
d.setFullYear(d.getFullYear() + 1);  // Increment the year
```

- 把方法名里的 **`FullYear`** 换成 **`Month`、`Date`、`Hours`、`Minutes`、`Seconds`、`Milliseconds`** 即可读写其他字段。
- 有些 set 方法**可一次设置多个字段**：`setFullYear()` / `setUTCFullYear()` 还可选设置**月和日**；`setHours()` / `setUTCHours()` 可额外指定**分、秒、毫秒**。

> [!warning] `getDate()` vs `getDay()` —— 极易混淆
> - 查询**月内第几天**：**`getDate()` / `getUTCDate()`**
> - 听上去更自然但其实是**星期几**：**`getDay()` / `getUTCDay()`**，返回**0（周日）到 6（周六）**
> - **星期几是只读的** ⇒ **没有对应的 `setDay()` 方法**。

##### 11.4.1 Timestamps（p320）

JS 内部把日期表示为**整数**：自（或早于）**1970 年 1 月 1 日 UTC 午夜**起的**毫秒数**。支持**最大 8,640,000,000,000,000** 的整数 ⇒ **JS 在超过 27 万年内都不会用完毫秒数**。

```javascript
d.setTime(d.getTime() + 30000);   // 给 Date 加 30 秒
```

- 这些毫秒值有时被称为**时间戳（timestamps）**，直接操作它们有时比操作 Date 对象更方便。
- 静态方法 **`Date.now()`** 返回**当前时间的时间戳**，常用于**测量代码运行耗时**：

```javascript
let startTime = Date.now();
reticulateSplines(); // Do some time-consuming operation
let endTime = Date.now();
console.log(`Spline reticulation took ${endTime - startTime}ms.`);
```

**高分辨率时间戳：**

| 函数 | 返回 | 性质 |
|---|---|---|
| `Date.now()` | 毫秒时间戳 | **绝对时间戳** |
| `performance.now()` | 毫秒时间戳，但**返回值不是整数**，含**毫秒的小数部分** | **不是绝对时间戳** —— 只表示**自网页加载或 Node 进程启动以来经过的时间** |

> [!note] `performance` 对象的来源
> **`performance` 对象是更大的 Performance API 的一部分**，该 API **不由 ECMAScript 标准定义，但被浏览器和 Node 实现**。在 Node 中使用必须先导入：
> ```javascript
> const { performance } = require("perf_hooks");
> ```
> **允许 Web 上的高精度计时可能让无良网站对访客做指纹识别**，所以浏览器（尤其 Firefox）**默认会降低 `performance.now()` 的精度**。作为 Web 开发者，可通过某种方式重新启用高精度计时（如在 Firefox 中把 `privacy.reduceTimerPrecision` 设为 `false`）。

##### 11.4.2 Date Arithmetic（p321）

- Date 对象可以用标准比较运算符 **`<`、`<=`、`>`、`>=`** 比较。
- **两个 Date 相减**可得它们之间的**毫秒数**（**能这样是因为 `Date` 类定义了返回时间戳的 `valueOf()` 方法**）。
- 加减**秒/分/小时** ⇒ 最简单是直接改时间戳（如前例加 30 秒）。
- 加减**天/月/年** ⇒ 上面那招变笨拙，**对月和年完全无效**（因为天数不固定）⇒ 改用 **`setDate()`、`setMonth()`、`setYear()`**。

```javascript
let d = new Date();
d.setMonth(d.getMonth() + 3, d.getDate() + 14);   // 加 3 个月零 2 周
```

> [!tip] 日期设置方法能正确处理溢出
> 加 3 个月可能得到大于 11（11 代表十二月）的值 ⇒ **`setMonth()` 会按需递增年份**。同样，**把月内日设为大于该月天数的值时，月份会相应递增**。

##### 11.4.3 Formatting and Parsing Date Strings（p321）

```javascript
let d = new Date(2020, 0, 1, 17, 10, 30); // 5:10:30pm on New Year's Day 2020
d.toString()  // => "Wed Jan 01 2020 17:10:30 GMT-0800 (Pacific Standard Time)"
d.toUTCString()         // => "Thu, 02 Jan 2020 01:10:30 GMT"
d.toLocaleDateString()  // => "1/1/2020": 'en-US' locale
d.toLocaleTimeString()  // => "5:10:30 PM": 'en-US' locale
d.toISOString()         // => "2020-01-02T01:10:30.000Z"
```

| 方法 | 时区 | 本地化 | 内容 |
|---|---|---|---|
| `toString()` | 本地 | **否** | 日期 + 时间 |
| `toUTCString()` | UTC | **否** | 日期 + 时间 |
| `toISOString()` | **UTC（以末尾 `Z` 表示）** | 否 | **ISO-8601** 标准格式 `年-月-日 时:分:秒.毫秒`，**日期与时间之间用字母 `T` 分隔** |
| `toLocaleString()` | 本地 | **是** | 日期 + 时间 |
| `toDateString()` | 本地 | **否** | **仅日期** |
| `toLocaleDateString()` | 本地 | **是** | **仅日期** |
| `toTimeString()` | 本地 | **否** | **仅时间** |
| `toLocaleTimeString()` | 本地 | **是** | **仅时间** |

> [!note] 都不理想
> **这些方法在"格式化日期时间以展示给最终用户"时都不理想** —— 更通用、支持本地化的日期时间格式化技术见 **§11.7.2**。

**反向：** 静态方法 **`Date.parse()`** 接受字符串，尝试解析为日期时间，**返回表示该日期的时间戳**。`Date.parse()` 能解析 **`Date()` 构造器能解析的同类字符串**，并**保证能解析 `toISOString()`、`toUTCString()` 和 `toString()` 的输出**。

#### 11.5 Error Classes（p322）

> [!note] 抛出什么都可以，但惯例是 Error
> JS 的 `throw` 和 `catch` **可以抛出和捕获任何 JS 值，包括原始值**；**没有必须用某种异常类型的规定**。但 JS 确实定义了 `Error` 类，**用 `throw` 报错时传统上使用 `Error` 或其子类的实例**。
> **用 Error 对象的一个好理由**：**创建 Error 时它会捕获 JS 栈的状态**；**若异常未被捕获，栈跟踪会随错误信息一起显示**，有助于调试。
> 注意：**栈跟踪显示的是 Error 对象被创建的位置，而不是 `throw` 语句抛出它的位置**。所以**总是紧挨着 throw 创建对象（`throw new Error()`）就不会造成困惑**。

**Error 对象的基础成员：**

- **`message`**：你传给 `Error()` 构造器的值（必要时转成字符串）。
- **`name`**：用 `Error()` 创建的对象，其 `name` **总是 `"Error"`**。
- **`toString()`**：返回 **`name` + 冒号 + 空格 + `message`**。
- **`stack`**（**非 ECMAScript 标准**，但 **Node 和所有现代浏览器都定义**）：多行字符串，包含**创建该 Error 对象那一刻的 JS 调用栈栈跟踪**。捕获到意外错误时**把它记进日志很有用**。

**ECMAScript 定义的 Error 子类：**

`EvalError`、`RangeError`、`ReferenceError`、`SyntaxError`、`TypeError`、`URIError`

- 觉得合适时可以在自己的代码里使用这些错误类。
- 与基类 `Error` 一样，每个子类的构造器**接受单个 message 实参**。
- 每个子类的实例，其 **`name` 属性的值与构造器名相同**。

> [!tip] 自定义 Error 子类：不受 name/message 限制
> 完全可以自定义最能封装自己程序错误条件的 Error 子类；**不限于 `name` 和 `message` 属性** —— 可以**定义新属性提供更多错误细节**。
> 例：写解析器 ⇒ 定义带 `line`、`column` 属性的 `ParseError`；处理 HTTP 请求 ⇒ 定义带 `status` 属性（如 404、500）的 `HTTPError`。

```javascript
class HTTPError extends Error {
    constructor(status, statusText, url) {
        super(`${status} ${statusText}: ${url}`);
        this.status = status;
        this.statusText = statusText;
        this.url = url;
    }
    get name() { return "HTTPError"; }
}
let error = new HTTPError(404, "Not Found", "http://example.com/");
error.status        // => 404
error.message       // => "404 Not Found: http://example.com/"
error.name          // => "HTTPError"
```

> [!note] 关键技巧
> 用 **`get name() { return "HTTPError"; }`** 覆盖 `name`（因为基类的 `name` 固定为 `"Error"`），同时**在构造器里调 `super(...)` 设置 `message`**，并**自定义属性保存结构化细节**。

#### 11.6 JSON Serialization and Parsing（p323）

> [!abstract] 序列化是什么
> 程序要**保存数据**或**经网络连接把数据传给另一个程序**时，必须把**内存中的数据结构**转换成**可保存或传输的字节/字符串流**，之后再**解析以恢复原来的内存数据结构**。这个转换过程称为**序列化（serialization）**，也叫 **marshaling**、甚至 **pickling**。

**JSON**（JavaScript Object Notation）是最简单的序列化方式：格式**使用 JS 对象和数组字面量语法**，把由对象和数组构成的数据结构转换成字符串。

- **支持**：原始数字、字符串，值 `true`、`false`、`null`，以及由这些原始值构建的数组和对象。
- **不支持**：`Map`、`Set`、`RegExp`、`Date`、类型化数组等其他 JS 类型。
- 尽管如此，它已被证明**极为通用**，**连非 JS 程序也常用**。

```javascript
let o = {s: "", n: 0, a: [true, false, null]};
let s = JSON.stringify(o);  // s == '{"s":"","n":0,"a":[true,false,null]}'
let copy = JSON.parse(s);   // copy == {s: "", n: 0, a: [true, false, null]}
```

> [!tip] 一个实用（但低效）的副作用：深拷贝
> 只要不涉及"保存到文件"或"经网络发送"那一步，这对函数可以当作**创建对象深拷贝的一种稍显低效的方式**：
> ```javascript
> // Make a deep copy of any serializable object or array
> function deepcopy(o) {
>     return JSON.parse(JSON.stringify(o));
> }
> ```
> 前提：对象/数组（可任意深度嵌套）**不含不可序列化的值**（如 RegExp 对象或类型化数组）。

> [!warning] JSON 是 JavaScript 的子集 —— 但绝不要用 `eval()` 解析
> 数据序列化成 JSON 后，**结果就是一段合法的 JS 源代码**，它是一个"求值为原数据结构副本"的表达式。**在 JSON 字符串前加上 `var data =` 再传给 `eval()`，就能把副本赋给变量 `data`。**
> **但你绝不该这么做 —— 这是一个巨大的安全漏洞**：攻击者若能向 JSON 文件注入任意 JS 代码，就能让你的程序执行他们的代码。
> **用 `JSON.parse()` 解码 JSON 数据既更快也更安全。**

> [!note] JSON 作为人类可读的配置文件格式时的严格之处
> **JSON 格式是 JS 的一个非常严格的子集**：**不允许注释**；**属性名必须用双引号括起来**，即使 JS 本身并不要求。

**`JSON.stringify()` 的第三个实参（格式化）：**

通常只给这两个函数传一个实参；**两者都接受可选的第二个实参用于扩展 JSON 格式**（下节）；**`JSON.stringify()` 还接受可选的第三个实参**：

- 想要**人类可读**的 JSON 字符串（例如用作配置文件）⇒ **第二个实参传 `null`，第三个实参传一个数字或字符串**。
- 第三个实参告诉 `JSON.stringify()` **在多行缩进输出**：
  - **数字** ⇒ 每个缩进级别用**这么多空格**；
  - **空白字符串**（如 `'\t'`）⇒ 每个级别用**该字符串**缩进。

```javascript
let o = {s: "test", n: 0};
JSON.stringify(o, null, 2)  // => '{\n  "s": "test",\n  "n": 0\n}'
```

> [!tip] 不影响可逆性
> **`JSON.parse()` 会忽略空白** ⇒ 给 `JSON.stringify()` 传第三个实参**不会影响把字符串还原成数据结构的能力**。

##### 11.6.1 JSON Customizations（p325）

**`toJSON()` 机制**：若 `JSON.stringify()` 要序列化的值**不被 JSON 格式原生支持**，它会**检查该值是否有 `toJSON()` 方法**；若有，**调用该方法，并把返回值（而非原值）序列化**。

- **`Date` 对象实现了 `toJSON()`**，返回与 `toISOString()` 相同的字符串 ⇒ **序列化含 Date 的对象时，日期会自动转成字符串**。
- 但**解析该字符串时，重建的数据结构与原始的不完全一样** —— **原来是 Date 的地方变成了字符串**。

**`JSON.parse()` 的 "reviver" 函数（第二个实参）：**

- 若指定，**该 reviver 函数会对从输入字符串解析出的每个原始值调用一次**（**不对其所包含的对象或数组调用**）。
- **两个实参**：① 属性名（对象属性名，或**转成字符串的数组下标**）；② 该对象属性或数组元素的**原始值**。
- **该函数作为包含该原始值的对象/数组的方法来调用** ⇒ **可用 `this` 引用那个包含它的对象**。
- **返回值成为该命名属性的新值**：
  - **返回第二个实参** ⇒ 属性保持不变；
  - **返回 `undefined`** ⇒ 该命名属性在 `JSON.parse()` 返回给用户之前**被删除**。

```javascript
let data = JSON.parse(text, function(key, value) {
    // Remove any values whose property name begins with an underscore
    if (key[0] === "_") return undefined;
    // If the value is a string in ISO 8601 date format convert it to a Date.
    if (typeof value === "string" &&
        /^\d\d\d\d-\d\d-\d\dT\d\d:\d\d:\d\d.\d\d\dZ$/.test(value)) {
        return new Date(value);
    }
    // Otherwise, return the value unchanged
    return value;
});
```

**`JSON.stringify()` 的第二个实参（数组或函数）：**

| 形式 | 行为 |
|---|---|
| **字符串数组**（或数字 —— 会被转成字符串） | 用作**要输出的对象属性名（或数组元素）清单**。**名字不在数组中的任何属性都会被省略**；且**返回的字符串中属性顺序与它们在数组中的出现顺序一致**（**写测试时非常有用**） |
| **函数（replacer）** | 相当于 reviver 的**逆操作**。**对每个待序列化的值调用**：第一个实参 = 属性名/数组下标，第二个实参 = 值本身；**作为包含该值的对象/数组的方法调用**。**返回值取代原值被序列化**；**若返回 `undefined` 或什么都不返回，该值（及其数组元素/对象属性）会被从序列化中省略** |

```javascript
// Specify what fields to serialize, and what order to serialize them in
let text = JSON.stringify(address, ["city","state","country"]);
// Specify a replacer function that omits RegExp-value properties
let json = JSON.stringify(o, (k, v) => v instanceof RegExp ? undefined : v);
```

> [!warning] 自定义格式的代价
> 上面两个 `JSON.stringify()` 调用对第二个实参的用法是"良性的"：**产出的序列化输出无需特殊 reviver 就能反序列化**。
> 但**一般而言**，如果你为某个类型定义了 `toJSON()` 方法，或**使用 replacer 把不可序列化的值实际替换成可序列化的值**，那么**通常需要配合自定义 reviver 才能还原原数据结构**。
> 这么做时你要明白：**你是在定义一种自定义数据格式，并因此牺牲了可移植性，以及与庞大的 JSON 兼容工具/语言生态的兼容性。**

#### 11.7 The Internationalization API（p327）

JS 国际化 API 由三个类组成：**`Intl.NumberFormat`**、**`Intl.DateTimeFormat`**、**`Intl.Collator`** —— 分别用于**按本地习惯格式化数字（含货币金额和百分比）、日期和时间**，以及**按本地习惯比较字符串**。

> [!note] 标准化状态与可用性
> 这些类**不是 ECMAScript 标准的一部分**，而是作为 **ECMA402 标准**的一部分定义，**被浏览器良好支持**。
> **`Intl` API 在 Node 中也受支持**，但写作本书时，**预编译的 Node 二进制文件并未随附使其支持"美国英语以外"locale 所需的本地化数据** ⇒ **在 Node 中使用这些类，可能需要下载单独的数据包或使用自定义构建的 Node**。
> 另外：**国际化最重要的部分之一是显示已翻译成用户语言的文本**，实现方式很多，但**都不在本书描述的 Intl API 范围内**。

##### 11.7.1 Formatting Numbers（p327）

> [!abstract] 为什么需要专门的格式化
> 世界各地对数字格式的期待不同：**小数点可能是句点或逗号**；**千位分隔符可能是逗号或句点**，且**并非所有地方都每三位一隔**；**有些货币分为百分之一，有些分为千分之一，有些没有细分**；最后，**所谓的"阿拉伯数字" 0–9 虽在许多语言中使用，但并非普遍** —— 一些国家的用户期望看到**用自己文字的数字书写**的数字。

**`Intl.NumberFormat` 构造器的两个实参：**

1. **locale**：省略或 `undefined` ⇒ 使用**系统 locale**（假定即用户的首选 locale）；字符串 ⇒ 指定期望 locale，如 `"en-US"`、`"fr"`、`"zh-Hans-CN"`（中国、简体汉字书写系统）；**也可以是 locale 字符串数组** ⇒ `Intl.NumberFormat` 会**选择其中受支持最好的、最具体的那个**。
2. **options 对象**（可选），可含以下属性：

| 属性 | 说明 |
|---|---|
| `style` | 所需数字格式种类。默认 `"decimal"`；`"percent"` 格式化为百分比；`"currency"` 格式化为金额 |
| `currency` | **`style` 为 `"currency"` 时必需** —— 三个字母的 **ISO 货币代码**（如 `"USD"`、`"GBP"`） |
| `currencyDisplay` | `style` 为 `"currency"` 时指定货币如何显示。默认 `"symbol"`（用货币符号）；`"code"`（用三字母 ISO 代码）；`"name"`（完整拼出货币名称） |
| `useGrouping` | 设为 `false` 则**不要千位分隔符**（或其本地等价物） |
| `minimumIntegerDigits` | 显示整数部分所用的**最小位数**，不足则**左侧补零**。默认 1，可取到 21 |
| `minimumFractionDigits` / `maximumFractionDigits` | 控制**小数部分**格式：不足最小位数**右侧补零**；超过最大位数则**四舍五入**。**合法值 0–20**。默认最小 0、最大 3，**但格式化金额时小数长度随指定货币而变** |
| `minimumSignificantDigits` / `maximumSignificantDigits` | 控制格式化所用的**有效数字位数**（适合格式化科学数据）。**若指定，会覆盖上面那组整数/小数位数属性。合法值 1–21** |

```javascript
let euros = Intl.NumberFormat("es", {style: "currency", currency: "EUR"});
euros.format(10)    // => "10,00 €": ten euros, Spanish formatting
let pounds = Intl.NumberFormat("en", {style: "currency", currency: "GBP"});
pounds.format(1000) // => "£1,000.00": One thousand pounds, English formatting
```

> [!tip] `format()` 已自动绑定 —— 可当独立函数用
> `Intl.NumberFormat`（以及其他 Intl 类）的一个有用特性：**其 `format()` 方法已绑定到所属的 NumberFormat 对象** ⇒ 不必先定义引用格式化对象的变量再调方法，**可以直接把 `format()` 赋给变量，当独立函数使用**：
> ```javascript
> let data = [0.05, .75, 1];
> let formatData = Intl.NumberFormat(undefined, {
>     style: "percent",
>     minimumFractionDigits: 1,
>     maximumFractionDigits: 1
> }).format;
> data.map(formatData)   // => ["5.0%", "75.0%", "100.0%"]: in en-US locale
> ```

**用自己的文字写数字：**

```javascript
let arabic = Intl.NumberFormat("ar", {useGrouping: false}).format;
arabic(1234567890)   // => Arabic-script digits（阿拉伯-印度数字写法）
```

> [!note] 语料说明
> 原书该行输出在纯文本抽取中出现字符缺失与疑似排版错位（语料形如 `// => ""٠٩٨٧٦٥٤٣٢١`，多出一个引号且数字顺序异常）。**结论可靠**：阿拉伯语 locale 下会使用**阿拉伯-印度数字**，而非 ASCII 的 0–9。上例以结论表述，未臆造具体字符串。

**覆盖默认数字书写系统**：在 locale 后加 **`-u-nu-`**，后跟**书写系统的缩写名**。

```javascript
let hindi = Intl.NumberFormat("hi-IN-u-nu-deva").format;
hindi(1234567890)    // => "१,२३,४५,६७,८९०"
```

> [!note] `-u-` 的含义
> **locale 中的 `-u-` 表示后面是 Unicode 扩展**；**`nu` 是编号系统（numbering system）的扩展名**；**`deva` 是 Devanagari（天城文）的缩写**。
> 上例效果：**印度式分组 + 天城文数字**。Intl API 标准**还为南亚和东南亚的印度语系语言定义了若干其他编号系统的名称**。
> 有些语言（如印地语）**虽有自己的数字字符，但默认使用 ASCII 的 0–9** ⇒ 需要这样显式覆盖。

##### 11.7.2 Formatting Dates and Times（p330）

**`Intl.DateTimeFormat` 与 `Intl.NumberFormat` 非常相似**：构造器接受**同样的两个实参**（locale 或 locale 数组 + 格式化 options 对象）；用法是**调用实例的 `format()` 方法把 Date 对象转成字符串**。

> [!tip] 为什么需要它（相对 §11.4 的 `toLocaleDateString()` 等）
> `Date` 类的 `toLocaleDateString()` / `toLocaleTimeString()` 能产出符合用户 locale 的输出，但**你无法控制显示日期时间的哪些字段**。想**省略年份但加上星期几**？想让**月份用数字还是拼出名字**？
> **`Intl.DateTimeFormat` 通过 options 对象的属性提供细粒度控制。** 但注意：**它并不总能精确显示你要求的内容** —— 若你指定格式化小时和秒却省略分钟，**你会发现格式化器仍会显示分钟**。
> **设计意图**：用 options 对象说明**你想向用户呈现哪些日期时间字段、以及希望它们如何格式化**（按名字还是按数字），然后**格式化器会寻找一个与你要求最接近的、符合该 locale 的格式**。

**可用 options（只为希望出现在输出中的字段指定属性）：**

| 属性 | 取值与含义 |
|---|---|
| `year` | `"numeric"` 完整四位数年份；`"2-digit"` 两位缩写 |
| `month` | `"numeric"`（如 "1"）；`"2-digit"`（如 "01"）；`"long"`（完整名如 "January"）；`"short"`（缩写如 "Jan"）；`"narrow"`（高度缩写如 "J"，**不保证唯一**） |
| `day` | `"numeric"`（一或两位数）；`"2-digit"`（两位数） |
| `weekday` | `"long"`（"Monday"）；`"short"`（"Mon"）；`"narrow"`（"M"，**不保证唯一**） |
| `era` | 是否带纪元（如 CE/BCE）。格式化**很久以前的日期**或使用**日本历**时有用。合法值 `"long"`、`"short"`、`"narrow"` |
| `hour`、`minute`、`second` | `"numeric"`（一或两位）；`"2-digit"`（强制左侧补 0） |
| `timeZone` | 期望的时区。**省略则用本地时区**。实现**总是识别 "UTC"**，**也可识别 IANA 时区名**（如 `"America/Los_Angeles"`） |
| `timeZoneName` | 时区如何显示。`"long"` 完整拼出；`"short"` 缩写或数字形式 |
| `hour12` | 布尔，是否用 12 小时制。**默认值取决于 locale**，可用此属性覆盖 |
| `hourCycle` | 指定午夜写作 0 点、12 点还是 24 点。默认取决于 locale。**注意 `hour12` 优先于此属性**。取值：`"h11"`（午夜为 0，午夜前一小时是 11pm）、`"h12"`（午夜为 12）、`"h23"`（午夜为 0，午夜前一小时是 23）、`"h24"`（午夜为 24） |

```javascript
let d = new Date("2020-01-02T13:14:15Z");  // January 2nd, 2020, 13:14:15 UTC
// With no options, we get a basic numeric date format
Intl.DateTimeFormat("en-US").format(d) // => "1/2/2020"
Intl.DateTimeFormat("fr-FR").format(d) // => "02/01/2020"
// Spelled out weekday and month
let opts = { weekday: "long", month: "long", year: "numeric", day: "numeric" };
Intl.DateTimeFormat("en-US", opts).format(d) // => "Thursday, January 2, 2020"
Intl.DateTimeFormat("es-ES", opts).format(d) // => "jueves, 2 de enero de 2020"
// The time in New York, for a French-speaking Canadian
opts = { hour: "numeric", minute: "2-digit", timeZone: "America/New_York" };
Intl.DateTimeFormat("fr-CA", opts).format(d) // => "8 h 14"
```

**使用其他历法**：在 locale 后加 **`-u-ca-`**，后跟历法名。可用历法名包括：`buddhist`、`chinese`、`coptic`、`ethiopic`、`gregory`、`hebrew`、`indian`、`islamic`、`iso8601`、`japanese`、`persian`。

```javascript
let opts = { year: "numeric", era: "short" };
Intl.DateTimeFormat("en", opts).format(d)                // => "2020 AD"
Intl.DateTimeFormat("en-u-ca-iso8601", opts).format(d)   // => "2020 AD"
Intl.DateTimeFormat("en-u-ca-hebrew", opts).format(d)    // => "5780 AM"
Intl.DateTimeFormat("en-u-ca-buddhist", opts).format(d)  // => "2563 BE"
Intl.DateTimeFormat("en-u-ca-islamic", opts).format(d)   // => "1441 AH"
Intl.DateTimeFormat("en-u-ca-persian", opts).format(d)   // => "1398 AP"
Intl.DateTimeFormat("en-u-ca-indian", opts).format(d)    // => "1941 Saka"
Intl.DateTimeFormat("en-u-ca-chinese", opts).format(d)   // => "36 78"
Intl.DateTimeFormat("en-u-ca-japanese", opts).format(d)  // => "2 Reiwa"
```

> [!note] 默认历法
> `Intl.DateTimeFormat` **可以用非默认的、基于基督纪元的儒略历来显示日期**。虽然**某些 locale 默认可能使用非基督历法**，但**你总是可以通过 `-u-ca-` 显式指定要用的历法**。

##### 11.7.3 Comparing Strings（p333）

> [!abstract] 字符串排序（更一般地，"排序顺序 / collation order"）比英语使用者通常意识到的更难
> 英语用的字母表相对较小、没有带重音的字母，而且**得益于一种其数值完美匹配标准字符串排序顺序的字符编码（ASCII，后被纳入 Unicode）**。
> 其他语言就没这么简单：**西班牙语把 ñ 视为一个独立的字母，排在 n 之后、o 之前**；**立陶宛语把 Y 排在 J 之前**；**威尔士语把 CH、DD 这类二合字母视为单一字母，CH 排在 C 之后，DD 排在 D 之后**。
> ⇒ **想以用户觉得自然的顺序展示字符串，仅仅对字符串数组调用 `sort()` 是不够的。**

**解法**：创建 **`Intl.Collator`** 对象，把它的 **`compare()`** 方法传给 `sort()`，即可**按本地习惯排序字符串**。`Intl.Collator` 对象还可配置成**大小写不敏感比较**，甚至**只考虑基础字母、忽略重音和其他变音符号**的比较。

构造器同样接受两个实参（locale / locale 数组 + options 对象）：

| 属性 | 说明 |
|---|---|
| `usage` | 指定 collator 的用途。默认 **`"sort"`**，也可指定 **`"search"`**。设计意图：**排序时通常希望 collator 尽可能区分更多字符串，以产生可靠的顺序**；而**比较两个字符串时，某些 locale 可能希望更宽松的比较**（例如忽略重音） |
| `sensitivity` | 比较时是否**区分大小写和重音**。**`"base"`** 忽略大小写与重音，**只考虑每个字符的基础字母**（但注意：**某些语言把某些带重音字符视为不同的基础字母**）；**`"accent"`** 考虑重音、忽略大小写；**`"case"`** 考虑大小写、忽略重音；**`"variant"`** 严格比较，**同时考虑大小写和重音**。**默认：`usage` 为 `"sort"` 时是 `"variant"`；`usage` 为 `"search"` 时默认值取决于 locale** |
| `ignorePunctuation` | 设为 `true` 则**比较时忽略空格和标点** ⇒ 例如 `"any one"` 与 `"anyone"` 会被视为相等 |
| `numeric` | 设为 `true` ⇒ 若比较的字符串**是整数或包含整数**，则按**数值顺序**而非字母顺序排序 ⇒ `"Version 9"` 排在 `"Version 10"` 之前 |
| `caseFirst` | 指定**哪种大小写排在前**。`"upper"` ⇒ "A" 在 "a" 前；`"lower"` ⇒ "a" 在 "A" 前。**两种情况下，同一字母的大小写变体在排序中彼此相邻** —— 这与 **Unicode 字典序（即 `Array.sort()` 的默认行为）不同**，后者**所有 ASCII 大写字母都排在所有 ASCII 小写字母之前**。**默认值取决于 locale**；实现**也可能忽略此属性、不允许覆盖大小写排序顺序** |

```javascript
// A basic comparator for sorting in the user's locale.
// Never sort human-readable strings without passing something like this:
const collator = new Intl.Collator().compare;
["a", "z", "A", "Z"].sort(collator)      // => ["a", "A", "z", "Z"]
// Filenames often include numbers, so we should sort those specially
const filenameOrder = new Intl.Collator(undefined, { numeric: true }).compare;
["page10", "page9"].sort(filenameOrder)  // => ["page9", "page10"]
// Find all strings that loosely match a target string
const fuzzyMatcher = new Intl.Collator(undefined, {
    sensitivity: "base",
    ignorePunctuation: true
}).compare;
let strings = ["food", "fool", "Føø Bar"];
strings.findIndex(s => fuzzyMatcher(s, "foobar") === 0)  // => 2
```

> [!tip] 两个工程要点
> 1. **`compare()` 的返回值语义**：**小于 0** ⇒ 第一个字符串在前；**大于 0** ⇒ 第一个字符串在后；**等于 0** ⇒ 就该 collator 而言两串相等。
> 2. **可直接传给 `sort()`**：这个"接受两个字符串、返回小于/等于/大于零的数"的签名**正是 `Array.sort()` 可选实参所期望的**；而且 **`Intl.Collator` 自动把 `compare()` 绑定到它的实例**，所以**不必写包装函数**，可直接传 `collator.compare`。
> 3. **不要对人类可读的字符串裸调 `sort()`** —— 应传类似上面的 comparator。

**某些 locale 有不止一种可能的排序顺序**：德国的**电话簿**用比字典**更偏语音**的排序；西班牙在 **1994 年之前把 "ch" 和 "ll" 当作独立字母**，因此该国现在有**现代排序**和**传统排序**两种；中国的排序顺序可基于**字符编码**、**每个字的部首和笔画**，或**汉字的拼音罗马化**。

> [!note] 这些排序变体**不能**通过 `Intl.Collator` 的 options 实参选择，但可以**在 locale 字符串后加 `-u-co-` 再加上变体名**来选择：
> ```javascript
> // "de-DE-u-co-phonebk" ⇒ 德国电话簿排序
> // "zh-TW-u-co-pinyin"  ⇒ 台湾拼音排序
> // Before 1994, CH and LL were treated as separate letters in Spain
> const modernSpanish = Intl.Collator("es-ES").compare;
> const traditionalSpanish = Intl.Collator("es-ES-u-co-trad").compare;
> let palabras = ["luz", "llama", "como", "chico"];
> palabras.sort(modernSpanish)      // => ["chico", "como", "llama", "luz"]
> palabras.sort(traditionalSpanish) // => ["como", "chico", "luz", "llama"]
> ```

#### 11.8 The Console API（p335）

- **`console.log()`** 在浏览器中把字符串打印到开发者工具面板的 "Console" 标签页（调试时极有帮助）；**在 Node 中它是通用输出函数**，把实参打印到进程的 **stdout 流**（通常作为程序输出出现在终端窗口）。
- Console API **不是任何 ECMAScript 标准的一部分**，但**被浏览器和 Node 支持**，并已在 https://console.spec.whatwg.org 正式成文并标准化。

| 函数 | 行为 |
|---|---|
| `console.log()` | 最知名。把实参转成字符串输出到控制台，**实参之间加空格**，输出完所有实参后**换行** |
| `console.debug()` / `info()` / `warn()` / `error()` | 与 `log()` 几乎相同。**在 Node 中 `console.error()` 把输出发往 stderr 而非 stdout**，其他几个是 `console.log()` 的别名。**在浏览器中**，各函数产生的消息**可能带有表示级别/严重程度的图标前缀**，且开发者控制台**可能允许按级别过滤消息** |
| `console.assert()` | **第一个实参为真值（断言通过）则什么都不做**；若为 `false` 或其他假值，则**其余实参像传给 `console.error()` 那样打印，并带 "Assertion failed" 前缀**。**注意：与典型的 `assert()` 不同，`console.assert()` 在断言失败时不会抛异常** |
| `console.clear()` | 在可能时清空控制台。**浏览器可用**；**Node 在输出到终端时可用** —— 若 Node 输出被重定向到文件或管道，调用此函数**无任何效果** |
| `console.table()` | **一项强大但鲜为人知的特性**，用于产生**表格输出**，**在需要输出数据摘要的 Node 程序中特别有用**。它**尝试以表格形式显示实参**（做不到就退回 `console.log()` 格式）。**最佳场景**：实参是**相对较短的对象数组，且所有对象具有相同（相对较小）的属性集** ⇒ **每个对象一行、每个属性一列**。**可选的第二个实参**可传**属性名数组**指定所需列集。**传对象（而非对象数组）** ⇒ 输出**两列**：属性名 / 属性值；**若那些属性值本身也是对象，则它们的属性名会成为表格的列** |
| `console.trace()` | 像 `console.log()` 那样记录实参，**并在输出后附加栈跟踪**。**在 Node 中输出走 stderr 而非 stdout** |
| `console.count()` | 接受字符串实参，**记录该字符串，后跟"用该字符串调用它的次数"**。调试**事件**处理器时有用（追踪被触发了多少次） |
| `console.countReset()` | 接受字符串实参，**重置该字符串的计数器** |
| `console.group()` | 像传给 `console.log()` 那样打印实参，然后**设置控制台内部状态**，使**后续所有控制台消息（直到下一次 `console.groupEnd()` 调用）相对于刚打印的消息缩进** ⇒ 用缩进把相关消息**视觉分组**。**浏览器中通常允许折叠/展开整组**。`console.group()` 的实参通常用来**给组起一个说明性名字** |
| `console.groupCollapsed()` | 同 `console.group()`，**但在浏览器中该组默认"折叠"，其中消息隐藏，除非用户点击展开**。**在 Node 中此函数是 `console.group()` 的同义词** |
| `console.groupEnd()` | **不接受实参**。**自身不产生输出**，但**结束最近一次 `console.group()` / `console.groupCollapsed()` 造成的缩进与分组** |
| `console.time()` | 接受单个字符串实参，**记下用该字符串调用它的时刻**，**不产生输出** |
| `console.timeLog()` | 第一个实参是字符串。**若该字符串此前传给过 `console.time()`**，则**打印该字符串 + 自那次 `console.time()` 调用以来经过的时间**。**额外的实参像传给 `console.log()` 那样打印** |
| `console.timeEnd()` | 接受单个字符串实参。**若该实参此前传给过 `console.time()`**，则**打印该实参 + 经过的时间**。**调用 `console.timeEnd()` 之后，在未再次调用 `console.time()` 前调用 `console.timeLog()` 就不再合法** |

##### 11.8.1 Formatted Output with Console（p337）

像 `console.log()` 那样打印实参的 console 函数有一个**鲜为人知的特性**：**若第一个实参是包含 `%s`、`%i`、`%d`、`%f`、`%o`、`%O` 或 `%c` 的字符串，则该第一个实参被当作格式字符串**，**后续实参的值会被替换进字符串中那些两字符 `%` 序列的位置**。

| 序列 | 含义 |
|---|---|
| `%s` | 实参被**转成字符串** |
| `%i` 和 `%d` | 实参被**转成数字，然后截断为整数** |
| `%f` | 实参被**转成数字**（显示为浮点） |
| `%o` 和 `%O` | 实参被**当作对象处理，显示属性名和值**。（**在浏览器中该显示通常是可交互的，用户可展开/折叠属性以探索嵌套数据结构**。）两者都显示对象细节；**大写变体使用一种由实现决定、被认为对软件开发者最有用的输出格式** |
| `%c` | **在浏览器中**，实参被解释为**一串 CSS 样式**，用于**为随后的文本设置样式**（直到下一个 `%c` 序列或字符串结束）。**在 Node 中，`%c` 序列及其对应实参被直接忽略** |

> [!note] 其实不必常用格式字符串
> **通常并不需要用格式字符串**：**直接传一个或多个值（包括对象）给函数、让实现以有用的方式显示它们**，通常就很容易得到合适的输出。
> 例如：**把一个 Error 对象传给 `console.log()`，它会自动连同栈跟踪一起打印。**
> （原书脚注 6：C 程序员会从 `printf()` 认出其中许多字符序列。）

#### 11.9 URL APIs（p338）

由于 JS 在浏览器和 Web 服务器中使用得如此普遍，**JS 代码经常需要操作 URL**。**`URL` 类**负责**解析 URL**，也允许**修改已有 URL**（如添加查询参数、改变路径），并且**正确处理 URL 各组件的转义与反转义这一复杂话题**。

> [!note] 标准化状态
> **`URL` 类不是任何 ECMAScript 标准的一部分**，但**在 Node 和除 IE 之外的所有互联网浏览器中可用**，并在 https://url.spec.whatwg.org 标准化。

**创建**：用 **`URL()`** 构造器 —— 传**绝对 URL 字符串**；或**第一个实参传相对 URL、第二个实参传它所相对的绝对 URL**。

```javascript
let url = new URL("https://example.com:8000/path/name?q=term#fragment");
url.href        // => "https://example.com:8000/path/name?q=term#fragment"
url.origin      // => "https://example.com:8000"
url.protocol    // => "https:"
```

```javascript
url.host        // => "example.com:8000"
url.hostname    // => "example.com"
url.port        // => "8000"
url.pathname    // => "/path/name"
url.search      // => "?q=term"
url.hash        // => "#fragment"
```

**用户名/密码组件**（不常用，但 URL 类也能解析）：

```javascript
let url = new URL("ftp://admin:1337!@ftp.example.com/");
url.href       // => "ftp://admin:1337!@ftp.example.com/"
url.origin     // => "ftp://ftp.example.com"
url.username   // => "admin"
url.password   // => "1337!"
```

> [!note] 读写性
> **`origin` 是只读属性** —— 它就是 URL 协议与 host（含端口，若指定）的简单组合。
> **上面示例中演示的其他属性都是可读写的**：可以设置其中任何一个来设置 URL 的对应部分。

```javascript
let url = new URL("https://example.com");  // Start with our server
url.pathname = "api/search";               // Add a path to an API endpoint
url.search = "q=test";                     // Add a query parameter
url.toString()  // => "https://example.com/api/search?q=test"
```

> [!tip] URL 类的重要能力：自动加标点、自动转义
> ```javascript
> let url = new URL("https://example.com");
> url.pathname = "path with spaces";
> url.search = "q=foo#bar";
> url.pathname  // => "/path%20with%20spaces"
> url.search    // => "?q=foo%23bar"
> url.href      // => "https://example.com/path%20with%20spaces?q=foo%23bar"
> ```
> 注意 `pathname` 自动补了前导 `/`，空格被转义成 `%20`，`search` 自动补了 `?` 且其中的 `#` 被转义成 `%23`。

> [!abstract] `href` 是特殊属性
> - **读 `href`** 等价于**调用 `toString()`**：它把 URL 的所有部分**重新组装成 URL 的规范字符串形式**。
> - **设置 `href` 为新字符串** ⇒ **在新的字符串上重新运行 URL 解析器**，就像你又调用了一次 `URL()` 构造器。

##### `searchParams` 与 `URLSearchParams`

`search` 属性指的是 URL 的**整个查询部分**：从问号开始，到 URL 末尾或第一个 `#` 字符为止的字符。有时把它当单个 URL 属性处理就够了。

但**HTTP 请求常常用 `application/x-www-form-urlencoded` 格式把多个表单字段或多个 API 参数的值编码进 URL 的查询部分**：该格式下，查询部分是一个问号后跟**一个或多个 名/值 对**，**各对之间用 `&` 分隔**。**同一个名字可以出现多次**，从而得到一个**具有多个值的具名查询参数**。

| 属性 | 性质 | 用途 |
|---|---|---|
| `search` | **可读写字符串** | 获取/设置**整个查询部分** |
| `searchParams` | **只读引用**，指向一个 **`URLSearchParams`** 对象 | 提供获取、设置、添加、删除和**排序**查询参数的 API |

```javascript
let url = new URL("https://example.com/search");
url.search                            // => "": no query yet
url.searchParams.append("q", "term"); // Add a search parameter
url.search                            // => "?q=term"
url.searchParams.set("q", "x");       // Change the value of this parameter
url.search                            // => "?q=x"
url.searchParams.get("q")             // => "x": query the parameter value
url.searchParams.has("q")             // => true: there is a q parameter
url.searchParams.has("p")             // => false: there is no p parameter
url.searchParams.append("opts", "1"); // Add another search parameter
url.search                            // => "?q=x&opts=1"
url.searchParams.append("opts", "&"); // Add another value for same name
url.search                            // => "?q=x&opts=1&opts=%26": note escape
url.searchParams.get("opts")          // => "1": the first value
url.searchParams.getAll("opts")       // => ["1", "&"]: all values
url.searchParams.sort();              // Put params in alphabetical order
url.search                            // => "?opts=1&opts=%26&q=x"
url.searchParams.set("opts", "y");    // Change the opts param
url.search                            // => "?opts=y&q=x"
// searchParams is iterable
[...url.searchParams]                 // => [["opts", "y"], ["q", "x"]]
url.searchParams.delete("opts");      // Delete the opts param
url.search                            // => "?q=x"
url.href                              // => "https://example.com/search?q=x"
```

> [!note] 三个易错点
> 1. **`get()` 只返回第一个值**；**`getAll()` 返回该名字的全部值组成的数组**。
> 2. **`set()` 会把该名字的多个值合并/替换为单个值**（上例 `set("opts","y")` 后只剩 `opts=y`）。
> 3. **`searchParams` 可迭代**，每个迭代值是 `[name, value]` 两元素数组。

**反向用法**：想把 URL 参数编码成查询字符串 ⇒ **创建 `URLSearchParams` 对象 → append 参数 → 转成字符串 → 赋给 URL 的 `search` 属性**：

```javascript
let url = new URL("http://example.com");
let params = new URLSearchParams();
params.append("q", "term");
params.append("opts", "exact");
params.toString()               // => "q=term&opts=exact"
url.search = params;
url.href                        // => "http://example.com/?q=term&opts=exact"
```

##### 11.9.1 Legacy URL Functions（p340）

在前面描述的 URL API 定义之前，核心 JS 语言曾多次尝试支持 URL 的转义与反转义。

> [!warning] `escape()` / `unescape()` —— 已废弃，不要用
> 第一次尝试是全局定义的 **`escape()` 和 `unescape()`**，现已**废弃但仍被广泛实现**。**不应使用它们。**

废弃后，ECMAScript 引入了两对替代的全局函数：

| 函数对 | 行为 | 局限 |
|---|---|---|
| **`encodeURI()` / `decodeURI()`** | 接受字符串，返回新字符串，其中**非 ASCII 字符 + 某些 ASCII 字符（如空格）被转义**；`decodeURI()` 逆转该过程。**转义方法**：先把需转义字符转成 **UTF-8 编码**，再**把该编码的每个字节替换为 `%xx` 转义序列**（`xx` 为两位十六进制数字） | 因为**面向编码整个 URL**，它**不转义 `/`、`?`、`#` 这类 URL 分隔符** ⇒ **当这些字符出现在 URL 的各个组件内部时，`encodeURI()` 无法正确工作** |
| **`encodeURIComponent()` / `decodeURIComponent()`** | 与上一对一样，但**面向转义 URI 的单个组件**，所以**也转义 `/`、`?`、`#` 这些用于分隔组件的字符**。**这是遗留 URL 函数中最有用的一对** | 但要注意：① **它会在路径名中转义你大概并不想转义的 `/` 字符**；② **它把查询参数中的空格转成 `%20**，而**在 URL 的那一部分，空格本应用 `+` 转义** |

> [!abstract] 所有遗留函数的根本问题
> **它们试图把单一的编码方案套用到 URL 的所有部分，而事实是 URL 的不同部分使用不同的编码。**
> ⇒ **如果你想要一个格式正确、编码正确的 URL，解决方案很简单：所有 URL 操作都使用 `URL` 类。**

#### 11.10 Timers（p341）

从 JS 最早的日子起，浏览器就定义了两个函数 —— **`setTimeout()`** 和 **`setInterval()`** —— 允许程序**请求浏览器在经过指定时间后调用某函数**，或**以指定间隔重复调用某函数**。

> [!note] 标准化状态
> 这些函数**从未被标准化为核心语言的一部分**，但它们**在所有浏览器和 Node 中都可用**，是**事实上的 JS 标准库成员**。

```javascript
setTimeout(() => { console.log("Ready..."); }, 1000);
setTimeout(() => { console.log("set..."); }, 2000);
setTimeout(() => { console.log("go!"); }, 3000);
```

- **`setTimeout()` 的第一个实参是函数，第二个实参是数字**（多少毫秒后调用该函数）。经过指定时间后（**系统繁忙时可能再久一点**），**该函数被调用，不传任何实参**。

> [!warning] `setTimeout()` 不会"等待"
> **`setTimeout()` 不会等时间流逝完才返回。** 上例三行代码**几乎瞬间全部执行完**，然后**直到 1000 毫秒流逝后才发生任何事情**。

> [!note] 省略第二个实参 ⇒ 默认 0
> **但这并不意味着你指定的函数被立即调用** —— 该函数被登记为"**尽快（as soon as possible）**"调用。**如果浏览器正忙于处理用户输入或其他**事件**，可能要 10 毫秒甚至更久才会被调用。**

- **`setTimeout()` 登记的函数只被调用一次**。该函数**自身**可以再调 `setTimeout()` 安排未来另一次调用；但若想**重复调用某函数**，通常**用 `setInterval()` 更简单** —— 它接受与 `setTimeout()` 相同的两个实参，但**每经过指定的毫秒数（近似）就重复调用该函数**。

**取消：**

- 两个函数**都返回一个值**。把它存进变量，之后可把它传给 **`clearTimeout()`** 或 **`clearInterval()`** 来取消执行。
- **返回值在浏览器中通常是数字，在 Node 中是对象。实际类型无关紧要 —— 你应把它当作不透明值对待。** 唯一能做的事就是把它传给 `clearTimeout()`（**取消尚未被调用的 `setTimeout()` 登记的函数**）或用来**停止 `setInterval()` 登记函数的重复执行**。

```javascript
// Once a second: clear the console and print the current time
let clock = setInterval(() => {
    console.clear();
    console.log(new Date().toLocaleTimeString());
}, 1000);
// After 10 seconds: stop the repeating code above.
setTimeout(() => { clearInterval(clock); }, 10000);
```

> [!tip] 预告
> 第 13 章讲异步编程时会再次见到 `setTimeout()` 和 `setInterval()`。

#### 11.11 Summary（p343）

> [!abstract] 为什么标准库重要
> **学习一门编程语言不只是掌握语法。学习标准库同样重要**，这样你才熟悉这门语言**随附的所有工具**。
> 本章记录的 JS 标准库包括：
> - **重要的数据结构**，如 `Set`、`Map` 和类型化数组；
> - **`Date` 与 `URL` 类**，用于处理日期和 URL；
> - **JS 的正则文法及其 `RegExp` 类**，用于文本模式匹配；
> - **JS 的国际化库**，用于格式化日期、时间和数字，以及排序字符串；
> - **`JSON` 对象**，用于序列化和反序列化简单数据结构；以及 **`console` 对象**，用于记录消息。

### 第 12 章 **迭代器** and **生成器** Iterators and Generators（p345）

> [!abstract] 可迭代对象与其关联的迭代器是 ES6 的特性
> **数组（含 TypedArrays）是可迭代的，字符串、`Set` 和 `Map` 对象也是。**
> 这意味着这些数据结构的内容可以被**迭代（循环遍历）** —— 用 **`for/of`** 循环（见 §5.4.4）：
> ```javascript
> let sum = 0;
> for(let i of [1,2,3]) { // Loop once for each of these values
>     sum += i;
> }
> sum   // => 6
> ```
> 迭代器也可以配合 **`...` 运算符**使用，把可迭代对象**展开**进数组初始化式或函数调用（见 §7.1.2）：
> ```javascript
> let chars = [..."abcd"]; // chars == ["a", "b", "c", "d"]
> let data = [1, 2, 3, 4, 5];
> Math.max(...data)        // => 5
> ```
> 迭代器还可以配合**解构赋值**使用：
> ```javascript
> let purpleHaze = Uint8Array.of(255, 0, 255, 128);
> let [r, g, b, a] = purpleHaze; // a == 128
> ```
> 迭代 `Map` 对象时，**返回的值是 `[key, value]` 对**，与 `for/of` 循环中的解构赋值配合得很好：
> ```javascript
> let m = new Map([["one", 1], ["two", 2]]);
> for(let [k,v] of m) console.log(k, v); // Logs 'one 1' and 'two 2'
> ```
> 只想迭代键或值（而非键值对）时用 `keys()` 和 `values()`：
> ```javascript
> [...m]            // => [["one", 1], ["two", 2]]: default iteration
> [...m.entries()]  // => [["one", 1], ["two", 2]]: entries() method is the same
> [...m.keys()]     // => ["one", "two"]: keys() method iterates just map keys
> [...m.values()]   // => [1, 2]: values() method iterates just map values
> ```
> 最后，**许多常与 Array 对象一起使用的内置函数和构造器，在 ES6 及以后实际上被写成接受任意迭代器**。`Set()` 构造器就是这样一个 API：
> ```javascript
> // Strings are iterable, so the two sets are the same:
> new Set("abc") // => new Set(["a", "b", "c"])
> ```

> [!tip] 本章路线
> 本章解释**迭代器如何工作**，并演示**如何创建你自己的可迭代数据结构**。讲完基础迭代器后，覆盖**生成器（generators）** —— ES6 的一个强大新特性，**主要用作创建迭代器的一种特别容易的方式**。

#### 12.1 How Iterators Work（p346）

`for/of` 循环和展开运算符与可迭代对象配合得天衣无缝，但值得理解**底层到底发生了什么**。要理解 JS 中的迭代，需要理解**三个不同的类型**：

| 类型 | 是什么 | 判据 |
|---|---|---|
| **可迭代对象（iterable object）** | 像 `Array`、`Set`、`Map` 这样**可以被迭代**的类型 | **任何带有特殊迭代器方法的对象**，该方法返回一个迭代器对象 |
| **迭代器对象（iterator object）** | **执行迭代**的那个对象 | **任何带有 `next()` 方法的对象**，该方法返回一个迭代结果对象 |
| **迭代结果对象（iteration result object）** | 保存**迭代每一步的结果** | **带有 `value` 和 `done` 属性的对象** |

**迭代流程**：① 调用可迭代对象的迭代器方法**得到迭代器对象**；② **反复调用其 `next()` 方法**，直到返回值的 `done` 属性为 `true`。

> [!warning] 棘手之处：迭代器方法没有常规名字
> **可迭代对象的迭代器方法不用传统名字，而是用 Symbol `Symbol.iterator` 作为它的名字。**
> 所以，对可迭代对象 `iterable` 的一个简单 `for/of` 循环，也可以"硬写"成这样：
> ```javascript
> let iterable = [99];
> let iterator = iterable[Symbol.iterator]();
> for(let result = iterator.next(); !result.done; result = iterator.next()) {
>     console.log(result.value)  // result.value == 99
> }
> ```

> [!tip] 内置可迭代类型的迭代器本身也是可迭代的
> 即：**它有一个名为 `Symbol.iterator` 的方法，该方法只是返回它自身。** 这在你想**遍历一个"部分使用过的"迭代器**时偶尔很有用：
> ```javascript
> let list = [1,2,3,4,5];
> let iter = list[Symbol.iterator]();
> let head = iter.next().value;  // head == 1
> let tail = [...iter];          // tail == [2,3,4,5]
> ```

#### 12.2 Implementing Iterable Objects（p347）

可迭代对象在 ES6 中如此有用，以至于**每当你的数据类型表示某种可被迭代的东西时，都应考虑让它可迭代**。第 9 章 Example 9-2 和 9-3 的 `Range` 类就是可迭代的 —— 它们**用生成器函数**使自己可迭代。本章后面会讲生成器，**但先把 Range 类再实现一次，不依赖生成器**。

> [!abstract] 让一个类可迭代的三条要求
> 1. 必须实现一个**名字为 Symbol `Symbol.iterator` 的方法**；
> 2. 该方法**必须返回一个带有 `next()` 方法的迭代器对象**；
> 3. `next()` 方法**必须返回一个带有 `value` 属性和/或布尔 `done` 属性的迭代结果对象**。

**Example 12-1. An iterable numeric Range class**

```javascript
/*
 * A Range object represents a range of numbers {x: from <= x <= to}
 * Range defines a has() method for testing whether a given number is a member
 * of the range. Range is iterable and iterates all integers within the range.
 */
class Range {
    constructor (from, to) {
        this.from = from;
        this.to = to;
    }
    // Make a Range act like a Set of numbers
    has(x) { return typeof x === "number" && this.from <= x && x <= this.to; }
    // Return string representation of the range using set notation
    toString() { return `{ x | ${this.from} ≤ x ≤ ${this.to} }`; }
    // Make a Range iterable by returning an iterator object.
    // Note that the name of this method is a special symbol, not a string.
    [Symbol.iterator]() {
        // Each iterator instance must iterate the range independently of
        // others. So we need a state variable to track our location in the
        // iteration. We start at the first integer >= from.
        let next = Math.ceil(this.from);  // This is the next value we return
        let last = this.to;               // We won't return anything > this
        return {                          // This is the iterator object
            // This next() method is what makes this an iterator object.
            // It must return an iterator result object.
            next() {
                return (next <= last)   // If we haven't returned last value yet
                    ? { value: next++ } // return next value and increment it
                    : { done: true };   // otherwise indicate that we're done.
            },
            // As a convenience, we make the iterator itself iterable.
            [Symbol.iterator]() { return this; }
        };
    }
}
for(let x of new Range(1,10)) console.log(x); // Logs numbers 1 to 10
[...new Range(-2,2)]                          // => [-2, -1, 0, 1, 2]
```

> [!note] 关键设计点
> **每个迭代器实例必须独立于其他实例地迭代该 range** ⇒ 需要一个**状态变量**跟踪迭代位置。这里用闭包变量 `next`（下一个要返回的值）和 `last`（不会返回大于它的值）。

**定义返回可迭代值的函数也很有用** —— 下面是数组 `map()` / `filter()` 的"基于可迭代"的替代品：

```javascript
// Return an iterable object that iterates the result of applying f()
// to each value from the source iterable
function map(iterable, f) {
    let iterator = iterable[Symbol.iterator]();
    return {     // This object is both iterator and iterable
        [Symbol.iterator]() { return this; },
        next() {
            let v = iterator.next();
            if (v.done) {
                return v;
            } else {
                return { value: f(v.value) };
            }
        }
    };
}
// Map a range of integers to their squares and convert to an array
[...map(new Range(1,4), x => x*x)]  // => [1, 4, 9, 16]

// Return an iterable object that filters the specified iterable,
// iterating only those elements for which the predicate returns true
function filter(iterable, predicate) {
    let iterator = iterable[Symbol.iterator]();
    return { // This object is both iterator and iterable
        [Symbol.iterator]() { return this; },
        next() {
            for(;;) {
                let v = iterator.next();
                if (v.done || predicate(v.value)) {
                    return v;
                }
            }
        }
    };
}
// Filter a range so we're left with only even numbers
[...filter(new Range(1,10), x => x % 2 === 0)]  // => [2,4,6,8,10]
```

> [!abstract] 可迭代对象与迭代器的关键特性：**惰性（lazy）**
> **当需要计算才能得出下一个值时，该计算可以被推迟到真正需要该值时。**
> 例：有一个非常长的文本串，想把它切分成以空格分隔的单词。可以简单地用字符串的 `split()` 方法，但那样**必须先处理完整个字符串，才能用到第一个词**，而且**要为返回的数组及其中的所有字符串分配大量内存**。
> 下面是一个**惰性迭代字符串中单词**、不把它们同时全部保存在内存里的函数（**在 ES2020 中，用 §11.3.2 描述的、返回迭代器的 `matchAll()` 方法来实现会容易得多**）：

```javascript
function words(s) {
    var r = /\s+|$/g;                     // Match one or more spaces or end
    r.lastIndex = s.match(/[^ ]/).index;  // Start matching at first nonspace
    return {                              // Return an iterable iterator object
        [Symbol.iterator]() {             // This makes us iterable
            return this;
        },
        next() {                          // This makes us an iterator
            let start = r.lastIndex;      // Resume where the last match ended
            if (start < s.length) {       // If we're not done
                let match = r.exec(s);    // Match the next word boundary
                if (match) {              // If we found one, return the word
                    return { value: s.substring(start, match.index) };
                }
            }
            return { done: true };        // Otherwise, say that we're done
        }
    };
}
[...words(" abc def  ghi! ")] // => ["abc", "def", "ghi!"]
```

##### 12.2.1 "Closing" an Iterator: The Return Method（p349）

**动机**：设想一个（服务端）`words()` 迭代器的变体 —— 它接受的不是源字符串，而是**文件名**，打开文件、读取其中的行、迭代这些行里的单词。多数操作系统中，**打开文件读取的程序必须记得读完后关闭文件**，所以这个假想的迭代器要**确保在 `next()` 返回文件中最后一个单词之后关闭文件**。

> [!warning] 迭代器并不总是跑到最后
> - **`for/of` 循环可能被 `break`、`return` 或异常终止**；
> - **迭代器用于解构赋值时，`next()` 只被调用到"为每个指定变量取到值"所需的次数** —— 迭代器**可能还有很多可以返回的值，但它们永远不会被请求**。

**解法：`return()` 方法。** 如果**迭代在 `next()` 返回一个 `done` 为 `true` 的迭代结果之前就停止了**（最常见原因是**你通过 `break` 语句提前离开了 `for/of` 循环**），那么**解释器会检查该迭代器对象是否有 `return()` 方法**。若存在，**解释器会以无实参的方式调用它**，给迭代器一个机会去**关闭文件、释放内存、以及做其他自我清理**。

> [!note] `return()` 的契约
> **`return()` 方法必须返回一个迭代器结果对象。** 该对象的**属性会被忽略**，但**返回非对象值是错误的**。

> [!tip] 为什么需要生成器
> `for/of` 循环和展开运算符是 JS 中非常好用的特性，创建 API 时应尽可能使用它们。但**要同时处理可迭代对象、它的迭代器对象、以及迭代器的结果对象，这个过程有点复杂**。
> **幸运的是，生成器可以极大地简化自定义迭代器的创建** —— 本章余下部分将展示这一点。

#### 12.3 **生成器** Generators（p350）

**生成器（generator）** 是用 ES6 强大新语法定义的一种迭代器；**当要迭代的值不是某个数据结构的元素，而是一次计算的结果时，它特别有用**。

**创建生成器**：必须先定义**生成器函数**。生成器函数在语法上像常规 JS 函数，但用关键字 **`function*`** 而非 `function` 定义。（**技术上这不是新关键字，只是在 `function` 关键字之后、函数名之前加了一个 `*`。**）

- **调用生成器函数时，它并不真的执行函数体，而是返回一个生成器对象。**
- **该生成器对象是一个迭代器。** 调用它的 `next()` 方法会使生成器函数的函数体**从头（或从它当前所在位置）开始运行，直到遇到一条 `yield` 语句**。
- **`yield` 是 ES6 新增的，有点像 `return` 语句。yield 语句的值成为迭代器上 `next()` 调用的返回值。**

```javascript
// A generator function that yields the set of one digit (base-10) primes.
function* oneDigitPrimes() { // Invoking this function does not run the code
    yield 2;                 // but just returns a generator object. Calling
    yield 3;                 // the next() method of that generator runs
    yield 5;                 // the code until a yield statement provides
    yield 7;                 // the return value for the next() method.
}
// When we invoke the generator function, we get a generator
let primes = oneDigitPrimes();
// A generator is an iterator object that iterates the yielded values
primes.next().value          // => 2
primes.next().value          // => 3
primes.next().value          // => 5
primes.next().value          // => 7
primes.next().done           // => true
// Generators have a Symbol.iterator method to make them iterable
primes[Symbol.iterator]()    // => primes
// We can use generators like other iterable types
[...oneDigitPrimes()]        // => [2,3,5,7]
let sum = 0;
for(let prime of oneDigitPrimes()) sum += prime;
sum                          // => 17
```

**三种定义形式：**

| 场景 | 写法 |
|---|---|
| 语句形式 | `function* oneDigitPrimes() { ... }` |
| 表达式形式 | `const seq = function*(from,to) { for(let i = from; i <= to; i++) yield i; };`<br>`[...seq(3,5)] // => [3, 4, 5]` |
| 类 / 对象字面量中的简写方法 | **完全省略 `function` 关键字**，在**方法名前（本该写 `function` 关键字的位置）放一个星号** |

```javascript
let o = {
    x: 1, y: 2, z: 3,
    // A generator that yields each of the keys of this object
    *g() {
        for(let key of Object.keys(this)) {
            yield key;
        }
    }
};
[...o.g()] // => ["x", "y", "z", "g"]
```

> [!warning] **不能用箭头函数语法写生成器函数。**

**生成器让定义可迭代类变得特别容易** —— 可以把 Example 12-1 的 `[Symbol.iterator]()` 方法替换成短得多的 `*` 生成器函数：

```javascript
*[Symbol.iterator]() {
    for(let x = Math.ceil(this.from); x <= this.to; x++) yield x;
}
```
（在上下文中见第 9 章 Example 9-3。）

##### 12.3.1 Generator Examples（p352）

生成器真正有意思的地方在于**它们产出的值是通过某种计算生成的**。

```javascript
function* fibonacciSequence() {
    let x = 0, y = 1;
    for(;;) {
        yield y;
        [x, y] = [y, x+y];  // Note: destructuring assignment
    }
}
```

> [!warning] 无限生成器 + `...` = 崩溃
> `fibonacciSequence()` **有一个无限循环，会永远产出值而不返回**。**如果把它和 `...` 展开运算符一起使用，它会一直循环，直到内存耗尽、程序崩溃。**
> 但**小心一点，是可以在 `for/of` 循环里使用它的**：
> ```javascript
> // Return the nth Fibonacci number
> function fibonacci(n) {
>     for(let f of fibonacciSequence()) {
>         if (n-- <= 0) return f;
>     }
> }
> fibonacci(20)   // => 10946
> ```

**`take()` —— 让无限生成器变得好用：**

```javascript
// Yield the first n elements of the specified iterable object
function* take(n, iterable) {
    let it = iterable[Symbol.iterator](); // Get iterator for iterable object
    while(n-- > 0) {           // Loop n times:
        let next = it.next();  // Get the next item from the iterator.
        if (next.done) return; // If there are no more values, return early
        else yield next.value; // otherwise, yield the value
    }
}
// An array of the first 5 Fibonacci numbers
[...take(5, fibonacciSequence())]  // => [1, 1, 2, 3, 5]
```

**`zip()` —— 交错多个可迭代对象的元素：**

```javascript
// Given an array of iterables, yield their elements in interleaved order.
function* zip(...iterables) {
    // Get an iterator for each iterable
    let iterators = iterables.map(i => i[Symbol.iterator]());
    let index = 0;
    while(iterators.length > 0) {       // While there are still some iterators
        if (index >= iterators.length) {    // If we reached the last iterator
            index = 0;                      // go back to the first one.
        }
        let item = iterators[index].next(); // Get next item from next iterator.
        if (item.done) {                    // If that iterator is done
            iterators.splice(index, 1);     // then remove it from the array.
        }
        else {                              // Otherwise,
            yield item.value;               // yield the iterated value
            index++;                        // and move on to the next iterator.
        }
    }
}
// Interleave three iterable objects
[...zip(oneDigitPrimes(),"ab",[0])]     // => [2,"a",0,3,"b",5,7]
```

##### 12.3.2 yield* and Recursive Generators（p353）

除了上例的 `zip()`（**交错**），有一个类似的生成器函数会很有用：**顺序地产出多个可迭代对象的元素**（而非交错）。可以这样写：

```javascript
function* sequence(...iterables) {
```

```javascript
function* sequence(...iterables) {
    for(let iterable of iterables) {
        for(let item of iterable) {
            yield item;
        }
    }
}
[...sequence("abc",oneDigitPrimes())]  // => ["a","b","c",2,3,5,7]
```

**`yield*`** —— "产出某个其他可迭代对象的元素"在生成器函数中太常见了，ES6 为它提供了专门语法：**`yield*` 与 `yield` 类似，但它不是产出单个值，而是迭代一个可迭代对象并产出其中的每个值。**

```javascript
function* sequence(...iterables) {
    for(let iterable of iterables) {
        yield* iterable;
    }
}
[...sequence("abc",oneDigitPrimes())]  // => ["a","b","c",2,3,5,7]
```

> [!warning] `yield` 不能跨过普通函数边界
> 数组的 `forEach()` 常是遍历数组元素的优雅方式，所以你可能想把 `sequence()` 写成：
> ```javascript
> function* sequence(...iterables) {
>     iterables.forEach(iterable => yield* iterable );  // Error
> }
> ```
> **这行不通。** **`yield` 和 `yield*` 只能在生成器函数内部使用**，而上面代码中嵌套的箭头函数是**普通函数，不是 `function*` 生成器函数**，所以不允许 `yield`。

> [!tip] `yield*` 的威力：递归生成器
> **`yield*` 可用于任何种类的可迭代对象，包括用生成器实现的可迭代对象** ⇒ 这**允许我们定义递归生成器**，例如用它来实现**对递归定义的树结构的简单非递归迭代**。

#### 12.4 Advanced Generator Features（p354）

生成器函数最常见的用途是创建迭代器，但**生成器的根本特性是：它允许我们暂停一次计算、产出中间结果、之后再恢复该计算**。这意味着生成器具有**超出迭代器之外的特性**。

##### 12.4.1 The Return Value of a Generator Function（p354）

至今所见的生成器函数都没有 `return` 语句，或即使有也只是用于**提前返回**而非返回值。但**像任何函数一样，生成器函数可以返回一个值**。

回顾迭代的工作方式：**`next()` 的返回值是一个带有 `value` 属性和/或 `done` 属性的对象**。

- **典型迭代器/生成器**：**若 `value` 有定义，则 `done` 为 `undefined` 或 `false`；若 `done` 为 `true`，则 `value` 为 `undefined`。**
- **但生成器返回值时**：**最后一次调用 `next()` 返回的对象 `value` 和 `done` 都有定义** —— **`value` 保存生成器函数的返回值，`done` 为 `true`，表示没有更多值可迭代。**

```javascript
function *oneAndDone() {
    yield 1;
    return "done";
}
// The return value does not appear in normal iteration.
[...oneAndDone()]   // => [1]
// But it is available if you explicitly call next()
let generator = oneAndDone();
generator.next()           // => { value: 1, done: false}
generator.next()           // => { value: "done", done: true }
// If the generator is already done, the return value is not returned again
generator.next()           // => { value: undefined, done: true }
```

> [!note] 这个最终值的可见性
> **`for/of` 循环和展开运算符会忽略这个最终值**，但**手动用显式 `next()` 调用迭代的代码可以拿到它**。

##### 12.4.2 The Value of a yield Expression（p355）

前面的讨论把 `yield` 当作"接受一个值、自身没有值"的**语句**。但事实上，**`yield` 是一个表达式，它可以有自己的值**。

**机制（双向传值）：**

1. 调用生成器的 `next()` ⇒ 生成器函数运行到**一条 `yield` 表达式**为止。
2. **`yield` 关键字后的表达式被求值，该值成为这次 `next()` 调用的返回值。**
3. 此时**生成器函数在"求值 yield 表达式"的正中间停止执行**。
4. **下一次调用生成器的 `next()` 时，传给 `next()` 的实参成为那个被暂停的 `yield` 表达式的值。**

> [!abstract] 双向流
> **生成器用 `yield` 向调用者返回值；调用者用 `next()` 向生成器传入值。生成器和调用者是两个独立的执行流，来回传递值（和控制权）。**

```javascript
function* smallNumbers() {
    console.log("next() invoked the first time; argument discarded");
    let y1 = yield 1;    // y1 == "b"
    console.log("next() invoked a second time with argument", y1);
    let y2 = yield 2;    // y2 == "c"
    console.log("next() invoked a third time with argument", y2);
    let y3 = yield 3;    // y3 == "d"
    console.log("next() invoked a fourth time with argument", y3);
    return 4;
}
let g = smallNumbers();
console.log("generator created; no code runs yet");
let n1 = g.next("a");   // n1.value == 1
console.log("generator yielded", n1.value);
let n2 = g.next("b");   // n2.value == 2
console.log("generator yielded", n2.value);
let n3 = g.next("c");   // n3.value == 3
console.log("generator yielded", n3.value);
let n4 = g.next("d");   // n4 == { value: 4, done: true }
console.log("generator returned", n4.value);
```

**输出：**

```
generator created; no code runs yet
next() invoked the first time; argument discarded
generator yielded 1
next() invoked a second time with argument b
generator yielded 2
next() invoked a third time with argument c
generator yielded 3
next() invoked a fourth time with argument d
generator returned 4
```

> [!warning] 注意这里的不对称性
> **第一次调用 `next()` 是"启动"生成器，但传给那次调用的值对生成器是不可访问的**（上例的 `"a"` 被丢弃）。

##### 12.4.3 The return() and throw() Methods of a Generator（p356）

除了用 `next()` 向生成器提供输入，还可以**通过调用生成器的 `return()` 和 `throw()` 方法来改变生成器内部的控制流**。顾名思义：**在生成器上调用这些方法，会使它返回一个值或抛出一个异常，就像生成器中的下一条语句是 `return` 或 `throw` 一样。**

**`return()` 与清理：** 回顾本章前面：**若迭代器定义了 `return()` 方法且迭代提前停止，解释器会自动调用 `return()`，给迭代器一个关闭文件、做其他清理的机会。**

> [!note] 生成器如何做清理
> **对生成器，你不能定义自定义的 `return()` 方法来处理清理**，但**可以把生成器代码组织成使用 `try/finally` 语句**，从而**确保必要的清理在生成器返回时（在 `finally` 块中）完成**。
> **通过强制生成器返回，生成器内建的 `return()` 方法确保在"生成器将不再被使用"时运行清理代码。**

**`throw()` —— 向生成器发送信号：**

- 正如生成器的 `next()` 允许我们**把任意值传入一个运行中的生成器**，**`throw()` 方法给了我们把任意信号（以异常的形式）送进生成器的方式**。
- **调用 `throw()` 总会在生成器内部导致一个异常。**
- 但**若生成器函数写了适当的异常处理代码，该异常不必是致命的，而可以成为改变生成器行为的一种手段**。
- 例：设想一个产出"不断递增的整数序列"的计数器生成器 —— **可以把它写成：用 `throw()` 发送的异常会把计数器重置为零。**

**`yield*` 的转发：**

> [!tip] 方法调用会穿透 `yield*`
> **当生成器用 `yield*` 产出来自某个其他可迭代对象的值时，调用该生成器的 `next()` 会导致对该可迭代对象调用 `next()`。`return()` 和 `throw()` 方法同理。**
> 若生成器对某个定义了这些方法的可迭代对象使用了 `yield*`，那么**在该生成器上调用 `return()` 或 `throw()` 会导致该迭代器的 `return()` 或 `throw()` 方法被依次调用**。
>
> 三种方法的地位：
> - **所有迭代器都必须有 `next()` 方法。**
> - **需要在不完整迭代后做清理的迭代器应定义 `return()` 方法。**
> - **任何迭代器都可以定义 `throw()` 方法**，不过 Flanagan 说**他不知道有什么实际理由要这么做**。

##### 12.4.4 A Final Note About Generators（p357）

> [!warning] 别滥用生成器做异步
> 生成器是一种非常强大的**通用控制结构**：它让我们**能用 `yield` 暂停一次计算，并在之后任意时刻用任意输入值重新启动它**。
> - 可以用生成器**在单线程 JS 代码里创建一种协作式线程系统**；
> - 也可以**用生成器来掩盖程序中的异步部分**，使代码**看起来是顺序、同步的**，即使其中某些函数调用实际上是异步的、依赖于来自网络的事件。
>
> **但试图用生成器做这些事，会导致代码难懂、难解释到了令人费解的程度。** 确实有人这么做过，**唯一真正实用的用例是管理异步代码**。
> **而现在 JS 已经有了 `async` 和 `await` 关键字（见第 13 章）正是为此目的** ⇒ **再也没有理由这样滥用生成器了。**

#### 12.5 Summary（p357）

> [!abstract] 第 12 章要点清单
> - **`for/of` 循环和 `...` 展开运算符作用于可迭代对象。**
> - **一个对象若有名为 `[Symbol.iterator]` 的符号方法，且该方法返回一个迭代器对象，则它是可迭代的。**
> - **迭代器对象有一个 `next()` 方法，该方法返回一个迭代结果对象。**
> - **迭代结果对象有一个 `value` 属性，保存下一个被迭代的值（如果有的话）。若迭代已完成，则结果对象必须有一个设为 `true` 的 `done` 属性。**
> - 可以通过**定义一个 `[Symbol.iterator]()` 方法**（它返回一个带有 `next()` 方法的对象，而 `next()` 返回迭代结果对象）来**实现你自己的可迭代对象**；也可以**实现接受迭代器实参并返回迭代器值的函数**。
> - **生成器函数**（用 `function*` 而非 `function` 定义的函数）**是定义迭代器的另一种方式**。
> - **调用生成器函数时，函数体不会立刻运行**；**返回值是一个可迭代的迭代器对象**。**每次调用该迭代器的 `next()` 方法，生成器函数的另一段代码就会运行。**
> - **生成器函数可以用 `yield` 运算符指定迭代器返回的值。每次调用 `next()` 会使生成器函数运行到下一个 `yield` 表达式**；**该 yield 表达式的值成为迭代器返回的值**。**当不再有 yield 表达式时，生成器函数返回，迭代完成。**

### 第 13 章 Asynchronous JavaScript（p359）

> [!abstract] 为什么需要异步
> 有些程序（科学模拟、机器学习模型）是**计算密集型（compute-bound）**的：**不停地运行、不暂停，直到算出结果**。
> 但**现实世界中的大多数程序都显著是异步的** —— 它们**常常不得不停止计算，等待数据到达或某个事件发生**。
> - **浏览器中的 JS 程序通常是事件驱动的**：**等用户点击或轻触后才真正做事**。
> - **基于 JS 的服务器通常等客户端请求经网络到达后才做事。**

**本章记录的三个重要语言特性：**

| 特性 | 引入版本 | 作用 |
|---|---|---|
| **Promise** | **ES6** | **表示异步操作"尚不可用的结果"的对象** |
| **`async` 与 `await`** | **ES2017** | 新语法，**让你把基于 Promise 的代码组织得好像是同步的**，从而简化异步编程 |
| **异步迭代器 + `for/await` 循环** | **ES2018** | **让你用看起来同步的简单循环来处理异步事件流** |

> [!note] 一个讽刺之处与本章的绕道
> **尽管 JS 提供了这些处理异步代码的强大特性，核心语言自身却没有任何异步特性。**
> ⇒ 为了演示 Promise、async、await 和 `for/await`，**我们先要绕道进入客户端和服务端 JS，解释浏览器和 Node 的一些异步特性**（客户端与服务端 JS 详见第 15、16 章）。

#### 13.1 Asynchronous Programming with Callbacks（p360）

**最根本的层面上，JS 中的异步编程是用回调（callbacks）完成的。**

> [!abstract] 回调是什么
> **回调是你编写后传给某个其他函数的一个函数。那个其他函数在某种条件满足或某个（异步）事件发生时，调用（"回叫"）你的函数。**
> 该调用**通知你那个条件或事件**；**有时调用还会包含提供额外细节的函数实参**。

##### 13.1.1 Timers（p360）

最简单的异步：**想在经过一定时间后运行一些代码**（见 §11.10）。

```javascript
setTimeout(checkForUpdates, 60000);
```

- 第一个实参是函数，第二个是**以毫秒计的时间间隔** ⇒ 上面代码会在 `setTimeout()` 调用后 **60,000 毫秒（1 分钟）**调用假想的 `checkForUpdates()`。
- **`checkForUpdates()` 是你的程序可能定义的回调函数；`setTimeout()` 是你调用来登记回调、并指定它在什么异步条件下被调用的那个函数。**

> [!note] `setTimeout()` 只调一次，`setInterval()` 反复调
> **`setTimeout()` 调用指定回调函数一次，不传实参，然后就把它忘了。** 若你写的函数是"真的检查更新"，大概希望它**反复运行** ⇒ 用 **`setInterval()`**：
> ```javascript
> // Call checkForUpdates in one minute and then again every minute after that
> let updateIntervalId = setInterval(checkForUpdates, 60000);
> // setInterval() returns a value that we can use to stop the repeated
> // invocations by calling clearInterval(). (Similarly, setTimeout()
> // returns a value that you can pass to clearTimeout())
> function stopCheckingForUpdates() {
>     clearInterval(updateIntervalId);
> }
> ```

##### 13.1.2 **事件** Events（p361）

**客户端 JS 程序几乎普遍是事件驱动的**：它们**不是运行某种预定的计算，而是通常等用户做了什么，然后响应用户的动作**。浏览器会在用户**按键、移动鼠标、点击鼠标按钮或触摸触摸屏设备**时**生成一个事件**。

事件驱动的 JS 程序**为指定上下文中的指定事件类型登记回调函数**，**浏览器在指定事件发生时调用这些函数**。这些回调函数被称为**事件处理器（event handlers）**或**事件监听器（event listeners）**，用 **`addEventListener()`** 登记：

```javascript
// Ask the web browser to return an object representing the HTML
// <button> element that matches this CSS selector
let okay = document.querySelector('#confirmUpdateDialog button.okay');
// Now register a callback function to be invoked when the user
// clicks on that button.
okay.addEventListener('click', applyUpdate);
```

> [!note] 逐步拆解
> - `document.querySelector()` 返回一个**代表网页中某个指定元素的对象**。
> - 在该元素上调用 `addEventListener()` 来登记我们的回调。
> - **第一个实参是一个字符串，指定我们感兴趣的事件种类**（本例是鼠标点击或触摸屏轻触）。
> - 若用户点击或轻触该特定元素，**浏览器就会调用我们的 `applyUpdate()` 回调函数，并传入一个对象**，其中包含关于该事件的细节（如**时间**和**鼠标指针坐标**）。

##### 13.1.3 Network Events（p361）

JS 编程中另一个常见的异步来源是**网络请求**。浏览器中运行的 JS 可以这样从 Web 服务器取数据：

```javascript
function getCurrentVersionNumber(versionCallback) { // Note callback argument
    // Make a scripted HTTP request to a backend version API
    let request = new XMLHttpRequest();
    request.open("GET", "http://www.example.com/api/version");
    request.send();
    // Register a callback that will be invoked when the response arrives
    request.onload = function() {
        if (request.status === 200) {
            // If HTTP status is good, get version number and call callback.
            let currentVersion = parseFloat(request.responseText);
            versionCallback(null, currentVersion);
        } else {
            // Otherwise report an error to the callback
            versionCallback(response.statusText, null);
        }
    };
    // Register another callback that will be invoked for network errors
    request.onerror = request.ontimeout = function(e) {
        versionCallback(e.type, null);
    };
}
```

> [!note] 关于 `XMLHttpRequest`（原书脚注 1）
> **`XMLHttpRequest` 类与 XML 并没有特别的关联。在现代客户端 JS 中，它已在很大程度上被 `fetch()` API 取代**（见 **§15.11.1**）。**这里展示的示例是本书中最后一个基于 XMLHttpRequest 的例子。**

> [!tip] 两种登记事件监听器的方式
> 上例**没有**像前一个例子那样调用 `addEventListener()`。**对大多数 Web API（含这个），事件处理器既可以通过在生成事件的对象上调用 `addEventListener()`、并传入感兴趣的事件名与回调函数来定义；通常也可以直接把它赋给该对象的一个属性，从而登记单个事件监听器。** 本例就是后者：把函数赋给 **`onload`、`onerror`、`ontimeout`** 属性。
> - **按约定，这类事件监听器属性的名字总是以 `on` 开头。**
> - **`addEventListener()` 是更灵活的技术，因为它允许多个事件处理器。**
> - 但在**你确信没有其他代码需要为同一对象和同一事件类型登记监听器**的情况下，**直接设置相应属性为你的回调会更简单。**

> [!warning] 异步函数无法同步返回值 ⇒ 回调的双实参约定
> `getCurrentVersionNumber()` **发起了异步请求，因此无法同步返回调用者感兴趣的值（当前版本号）**。
> ⇒ **调用者传入一个回调函数，该函数在结果就绪或发生错误时被调用。** 本例中**调用者提供的回调函数期待两个实参**：
> - **`XMLHttpRequest` 正常工作** ⇒ **`null` 作第一个实参，版本号作第二个实参**；
> - **发生错误** ⇒ **错误细节作第一个实参，`null` 作第二个实参**。
> （即 Node 风格的 "error-first callback"。）

##### 13.1.4 Callbacks and Events in Node（p363）

**Node.js 服务端 JS 环境是深度异步的，并定义了许多使用回调和事件的 API。**

```javascript
const fs = require("fs"); // The "fs" module has filesystem-related APIs
let options = {           // An object to hold options for our program
    // default options would go here
};
// Read a configuration file, then call the callback function
fs.readFile("config.json", "utf-8", (err, text) => {
    if (err) {
        // If there was an error, display a warning, but continue
        console.warn("Could not read config file:", err);
    } else {
        // Otherwise, parse the file contents and assign to the options object
        Object.assign(options, JSON.parse(text));
    }
    // In either case, we can now start running the program
    startProgram(options);
});
```

> [!note] `fs.readFile()` 的回调约定
> **读取文件内容的默认 API 是异步的，并在文件内容读完后调用回调函数。** **`fs.readFile()` 把两参数回调作为它的最后一个实参**：
> - **读取成功** ⇒ **文件内容作为回调的第二个实参**传入；
> - **出错** ⇒ **错误作为回调的第一个实参**传入。
> 本例中回调写成**箭头函数**，这是对这类简单操作而言**简洁而自然的语法**。

**Node 基于事件的 API：**

```javascript
const https = require("https");
// Read the text content of the URL and asynchronously pass it to the callback.
function getText(url, callback) {
    // Start an HTTP GET request for the URL
    request = https.get(url);
    // Register a function to handle the "response" event.
    request.on("response", response => {
        // The response event means that response headers have been received
        let httpStatus = response.statusCode;
        // The body of the HTTP response has not been received yet.
        // So we register more event handlers to to be called when it arrives.
        response.setEncoding("utf-8");  // We're expecting Unicode text
        let body = "";                  // which we will accumulate here.
        // This event handler is called when a chunk of the body is ready
        response.on("data", chunk => { body += chunk; });
        // This event handler is called when the response is complete
        response.on("end", () => {
            if (httpStatus === 200) {   // If the HTTP response was good
                callback(null, body);   // Pass response body to the callback
            } else {                    // Otherwise pass an error
                callback(httpStatus, null);
            }
        });
    });
    // We also register an event handler for lower-level network errors
    request.on("error", (err) => {
        callback(err, null);
    });
}
```

> [!note] Node 与浏览器的事件登记差异
> **Node 用 `on()` 方法登记事件监听器，而不是 `addEventListener()`。**
> 上例有**两层异步代码**，都用事件监听器处理：`request.on("response", ...)` → 内部再 `response.on("data"/"end", ...)`。

#### 13.2 **Promise** Promises（p364）

> [!abstract] Promise 是什么
> **Promise 是一个表示异步计算结果的对象。该结果可能就绪也可能尚未就绪，而 Promise API 故意对此含糊：没有任何办法同步地取得一个 Promise 的值；你只能要求 Promise 在值就绪时调用一个回调函数。**
> 若你要定义像上一节 `getText()` 那样的异步 API 但想让它基于 Promise ⇒ **省掉回调实参，改为返回一个 Promise 对象**。调用者可以在该 Promise 对象上**登记一个或多个回调**，**它们会在异步计算完成时被调用。**

> [!tip] Promise 的两个实际好处
> 1. **解决"回调地狱"**：回调式异步编程的一个真实问题是，**常常最终变成"回调里套回调里再套回调"，代码缩进之深让阅读变得困难**。Promise 允许把这种嵌套回调**重新表达为更线性的 Promise 链**，更易读、更易推理。
> 2. **解决错误传播**：**若异步函数（或被异步调用的回调）抛出一个异常，没有任何办法让该异常传播回异步操作的发起者** —— **这是异步编程的一个基本事实：它破坏了异常处理。** 替代方案是**用回调实参和返回值一丝不苟地追踪和传播错误**，但这既乏味又难做对。**Promise 通过标准化一种处理错误的方式、并提供让错误沿着 promise 链正确传播的途径来帮上忙。**

> [!warning] Promise 只代表**单次**异步计算
> **Promise 表示单次异步计算的未来结果，不能用来表示重复的异步计算。**
> - 本章后面会写一个**基于 Promise 的 `setTimeout()` 替代品**；但**不能用 Promise 取代 `setInterval()`**，因为后者**反复调用回调函数**，而这不是 Promise 被设计来做的事。
> - 同理：**可以用 Promise 代替 `XMLHttpRequest` 对象的 "load" 事件处理器**（该回调只会被调用一次）；但**通常不会用 Promise 代替 HTML 按钮对象的 "click" 事件处理器**，因为我们通常希望允许用户多次点击按钮。

> [!note] 学习建议（原书侧栏）
> **Promise 初看简单，最基本的用例也确实直截了当。但超出最简单的用例后，它们会变得出人意料地令人困惑。**
> **Promise 是异步编程的强大惯用法，但你需要深入理解它们，才能正确而自信地使用它们。值得花时间培养这种深入理解 —— 我敦促你仔细研读这一长章。**

**后续小节覆盖：** ① Promise 术语与基本用法；② Promise 如何链式调用；③ 如何创建你自己的基于 Promise 的 API。

##### 13.2.1 Using Promises（p365）

随着 Promise 进入核心 JS 语言，**浏览器已开始实现基于 Promise 的 API**。设想上一节 `getText()` 的一个变体 **`getJSON()`**：它**把 HTTP 响应体解析为 JSON**，并且**返回一个 Promise 而不是接受回调实参**。

```javascript
getJSON(url).then(jsonData => {
    // This is a callback function that will be asynchronously
    // invoked with the parsed JSON value when it becomes available.
});
```

- **`getJSON()` 启动对指定 URL 的异步 HTTP 请求，然后在该请求进行中（pending）返回一个 Promise 对象。**
- **Promise 对象定义了 `then()` 实例方法。** 我们**不把回调直接传给 `getJSON()`，而是传给 `then()`**。
- 当 HTTP 响应到达，**响应体被解析为 JSON，解析出的值被传给我们传给 `then()` 的那个函数**。

> [!abstract] `then()` 与 `addEventListener()` 的异同
> **可以把 `then()` 方法看作一种回调登记方法，就像客户端 JS 中用于登记事件处理器的 `addEventListener()`。**
> - **相同**：**若你对一个 Promise 对象多次调用 `then()`，你指定的每个函数都会在承诺的计算完成时被调用。**
> - **不同**：**与许多事件监听器不同，一个 Promise 代表单次计算，每个用 `then()` 登记的函数只会被调用一次。**
> - **另外值得注意**：**你传给 `then()` 的函数是异步被调用的，即使在你调用 `then()` 时那个异步计算已经完成。**

> [!tip] 两个惯用法
> 1. **在简单的语法层面上，`then()` 方法是 Promise 的标志性特征**；惯用写法是**把 `.then()` 直接附加在返回 Promise 的那个函数调用上**，**省掉"先把 Promise 对象赋给变量"这个中间步骤**。
> 2. **惯用动词命名**：**返回 Promise 的函数和使用 Promise 结果的函数都用动词命名**，这些惯用法会产生**特别易读的代码**：
>    ```javascript
>    // Suppose you have a function like this to display a user profile
>    function displayUserProfile(profile) { /* implementation omitted */ }
>    // Here's how you might use that function with a Promise.
>    // Notice how this line of code reads almost like an English sentence:
>    getJSON("/api/user/profile").then(displayUserProfile);
>    ```

###### Handling errors with Promises（p366）

异步操作（尤其涉及网络的）**通常可能以多种方式失败，健壮的代码必须写好处理那些不可避免会发生的错误**。

**方式一：给 `then()` 传第二个函数**

```javascript
getJSON("/api/user/profile").then(displayUserProfile, handleProfileError);
```

> [!abstract] Promise 版的"return 与 throw"
> | | 同步计算 | 基于 Promise 的异步计算 |
> |---|---|---|
> | **正常完成** | 把结果**返回给调用者** | 把结果**传给 `then()` 的第一个实参** |
> | **出错** | **抛出异常**，沿调用栈向上传播，直到有 `catch` 子句处理它 | **把异常**（通常是某种 Error 对象，虽然不强制）**传给 `then()` 的第二个实参** |
>
> **为什么不能抛回？** Promise 表示的是**在 Promise 对象被创建之后才发生的**异步计算的结果。**由于计算是在 Promise 对象返回给我们之后才执行的，所以该计算无法用传统方式返回值或抛出我们能捕获的异常。** 异步计算运行时，**它的调用者已经不在栈上了**，因此出错时**根本不可能把异常抛回给调用者**。
>
> 上例中：**`getJSON()` 正常运行** ⇒ 把结果传给 `displayUserProfile()`；**出错**（用户未登录、服务器宕机、用户断网、请求超时等）⇒ 把 Error 对象传给 `handleProfileError()`。

**方式二（更惯用）：`.catch()`**

> [!warning] 为什么两函数版不够好
> 实践中**很少见到给 `then()` 传两个函数**。有一种更好、更惯用的错误处理方式。先考虑：**若 `getJSON()` 正常完成，但 `displayUserProfile()` 中发生错误会怎样？** 该回调函数**是在 `getJSON()` 返回后被异步调用的，所以它也是异步的**，**无法有意义地抛出异常**（因为调用栈上没有代码来处理它）。

```javascript
getJSON("/api/user/profile").then(displayUserProfile).catch(handleProfileError);
```

> [!tip] `.catch()` 的语义
> 这样写：**`getJSON()` 的正常结果仍传给 `displayUserProfile()`**，但 **`getJSON()` 中或 `displayUserProfile()` 中的任何错误（包括 `displayUserProfile()` 抛出的任何异常）都会被传给 `handleProfileError()`**。
> **`catch()` 方法只是"以 `null` 作第一个实参、以指定的错误处理器函数作第二个实参来调用 `then()`"的简写。**
> （下一节讲 Promise 链时会进一步讨论 `catch()` 和这个错误处理惯用法。）

###### Promise Terminology（p368）

> [!abstract] 四个术语（务必记牢）
> 日常谈"人的承诺"时说承诺被"**遵守（kept）**"或"**违背（broken）**"。讨论 JS Promise 时，等价术语是 **fulfilled（已完成）** 和 **rejected（已拒绝）**。
> 设想你已调用某 Promise 的 `then()` 并传了两个回调函数：
>
> | 术语 | 含义 |
> |---|---|
> | **fulfilled（已完成）** | **当第一个回调被调用时**（且此时），称该 promise 已 fulfilled |
> | **rejected（已拒绝）** | **当第二个回调被调用时**（且此时），称该 Promise 已 rejected |
> | **pending（待定）** | Promise **既非 fulfilled 也非 rejected** |
> | **settled（已落定）** | Promise **已被 fulfilled 或 rejected** |
>
> **注意：一个 Promise 永远不可能既是 fulfilled 又是 rejected。一旦一个 Promise 落定（settles），它就永远不会从 fulfilled 变成 rejected，反之亦然。**

> [!abstract] Promise 不只是"登记回调的抽象方式"
> 回想本节开头对 Promise 的定义：**"Promise 是一个表示异步操作结果的对象"**。重要的是记住：**Promise 代表的正是那段异步代码的结果**。
> - **异步代码正常运行**（Promise fulfilled）⇒ 该结果**本质上就是那段代码的返回值**。
> - **异步代码未正常完成**（Promise rejected）⇒ 该结果**就是一个 Error 对象或某个其他值**，即**如果那段代码不是异步的话它本会抛出的东西**。
>
> **任何已落定的 Promise 都有一个与之关联的值，且该值不会再改变**：
> - **fulfilled** ⇒ 该值是一个返回值，被传给任何作为 `then()` 第一个实参登记的回调函数；
> - **rejected** ⇒ 该值是某种错误，被传给任何用 `catch()` 或作为 `then()` 第二个实参登记的回调函数。

> [!question] 为什么还要引入 "resolved"？
> 之所以要对 Promise 术语精确，是因为 **Promise 还可以是 resolved（已解析）状态**。**很容易把这个 resolved 状态与 fulfilled 状态或 settled 状态混淆，但它并不精确等同于其中任何一个。**
> **理解 resolved 状态是深入理解 Promise 的关键之一** —— 讲完 Promise 链之后会回到这个话题（§13.2.3）。

##### 13.2.2 Chaining Promises（p368）

**Promise 最重要的好处之一：它提供了一种自然的方式，把一串异步操作表达为一条线性的 `then()` 方法调用链，而不必把每个操作嵌套在上一个操作的回调里。**

```javascript
fetch(documentURL)                      // Make an HTTP request
    .then(response => response.json())  // Ask for the JSON body of the response
    .then(document => {                 // When we get the parsed JSON
        return render(document);        // display the document to the user
    })
    .then(rendered => {                 // When we get the rendered document
        cacheInDatabase(rendered);      // cache it in the local database.
    })
    .catch(error => handle(error));     // Handle any errors that occur
```

**改用 Promise 版的 Fetch API（§15.11.1）重写 HTTP 请求：**

> [!note] `XMLHttpRequest` 那个名字奇怪的对象**有一个古老而笨拙的 API，已在很大程度上被较新的、基于 Promise 的 Fetch API 取代**。最简单的形式下，这个新 HTTP API 就是函数 **`fetch()`** —— 传一个 URL，返回一个 Promise。**当 HTTP 响应开始到达、HTTP 状态和头部可用时，该 promise 被 fulfilled。**

```javascript
fetch("/api/user/profile").then(response => {
    // When the promise resolves, we have status and headers
    if (response.ok &&
        response.headers.get("Content-Type") === "application/json") {
        // What can we do here? We don't actually have the response body yet.
    }
});
```

- `fetch()` 返回的 Promise 被 fulfilled 时，**把一个 `Response` 对象传给你传给 `then()` 的函数**。
- 该 response 对象让你访问**请求状态和头部**，还定义了 **`text()` 和 `json()`** 等方法，分别以**文本形式**和 **JSON 解析形式**让你访问响应体。
- **但即使初始 Promise 已 fulfilled，响应体可能尚未到达** ⇒ 这些 `text()` / `json()` 方法**本身也返回 Promise**。

**幼稚的写法（嵌套 —— 违背 Promise 的本意）：**

```javascript
fetch("/api/user/profile").then(response => {
    response.json().then(profile => {  // Ask for the JSON-parsed body
        // When the body of the response arrives, it will be automatically
        // parsed as JSON and passed to this function.
        displayUserProfile(profile);
    });
});
```

**惯用写法（顺序链）：**

```javascript
fetch("/api/user/profile")
    .then(response => {
        return response.json();
    })
    .then(profile => {
        displayUserProfile(profile);
    });
```

> [!abstract] 关键理解：`then()` 每次都返回**新的** Promise
> 只看方法调用而不看实参：`fetch().then().then()` —— 在单个表达式里调用多个方法，我们称之为**方法链（method chain）**。
> 我们知道 `fetch()` 返回一个 Promise 对象，链中第一个 `.then()` 是在那个返回的 Promise 对象上调用方法。**但链中还有第二个 `.then()`，这意味着第一次调用 `then()` 本身必须返回一个 Promise。**
>
> 有些 API 设计为"单一对象 + 每个方法返回该对象本身"来方便链式调用 —— **Promise 不是这么工作的。**
> **当我们写一条 `.then()` 调用链时，我们并不是在单个 Promise 对象上登记多个回调；相反，每次调用 `then()` 方法都返回一个新的 Promise 对象，而那个新 Promise 对象要等到传给 `then()` 的函数完成之后才会被 fulfilled。**

**逐步推演（`fetch(theURL).then(callback1).then(callback2);`）：**

1. 第一行：`fetch()` 以 URL 被调用。**发起对该 URL 的 HTTP GET 请求，并返回一个 Promise**。称该 HTTP 请求为"**task 1**"，该 Promise 为"**promise 1**"。
2. 第二行：调用 promise 1 的 `then()`，传入**我们希望在 promise 1 fulfilled 时被调用的 `callback1`**。`then()` **把我们的回调存到某处，然后返回一个新的 Promise**（称"**promise 2**"）。"**task 2**"在 `callback1` 被调用时开始。
3. 第三行：调用 promise 2 的 `then()`，传入 `callback2`。**该 `then()` 记住回调并返回又一个 Promise**。"**task 3**"在 `callback2` 被调用时开始（称"promise 3"，但不需要名字，因为我们根本不用它）。
4. **前三步都在该表达式首次执行时同步发生。** 之后是**异步暂停** —— 第 1 步发起的 HTTP 请求被发到互联网上。
5. 最终 HTTP 响应开始到达。`fetch()` 调用的异步部分**把 HTTP 状态和头部包装进一个 Response 对象**，**以该 Response 对象为值 fulfill promise 1**。
6. promise 1 被 fulfilled ⇒ **其值（Response 对象）被传给 `callback1()`，task 2 开始**。该任务的职责：以 Response 对象为输入，**获取 JSON 对象形式的响应体**。
7. 假设 task 2 正常完成、能把 HTTP 响应体解析成 JSON 对象 ⇒ **该 JSON 对象被用来 fulfill promise 2**。
8. 满足 promise 2 的值被传给 `callback2()`，成为 task 3 的输入。第三个任务以某种未指定的方式把数据显示给用户。**task 3 完成时（假设正常完成），promise 3 被 fulfilled。但因为我们从未对 promise 3 做任何事，该 Promise 落定时什么也不会发生，异步计算链到此结束。**

##### 13.2.3 Resolving Promises（p371）

讲解 URL 抓取的 Promise 链时我们谈到了 promise 1、2、3，**但实际上还涉及第四个 Promise 对象** —— 这就引出了"Promise 被 **resolved** 是什么意思"这个重要讨论。

```javascript
function c1(response) {               // callback 1
    let p4 = response.json();
    return p4;                        // returns promise 4
}
function c2(profile) {                // callback 2
    displayUserProfile(profile);
}
let p1 = fetch("/api/user/profile");  // promise 1, task 1
let p2 = p1.then(c1);                 // promise 2, task 2
let p3 = p2.then(c2);                 // promise 3, task 3
```

> [!question] 表面上的矛盾
> 要使 Promise 链有用，**task 2 的输出必须成为 task 3 的输入**。本例中 task 3 的输入是**被抓取 URL 的、解析为 JSON 对象的响应体**。
> **但回调 `c1` 的返回值并不是一个 JSON 对象，而是针对该 JSON 对象的 Promise p4。**
> 这看似矛盾，其实不然：**p1 被 fulfilled 时 c1 被调用，task 2 开始；p2 被 fulfilled 时 c2 被调用，task 3 开始。但"task 2 在 c1 被调用时开始"，并不意味着"task 2 必须在 c1 返回时结束"。** Promise 终究是关于管理异步任务的，**如果 task 2 是异步的（本例中它确实是），那么到回调返回时该任务尚未完成。**

> [!abstract] resolved vs fulfilled —— 掌握 Promise 的最后一块拼图
> 当你把一个回调 `c` 传给 `then()` 方法时，**`then()` 返回一个 Promise `p`，并安排在稍后的某个时刻异步调用 `c`**。回调执行某种计算**并返回一个值 `v`**。**当回调返回时，`p` 以该值 `v` 被 resolved。**
>
> | 情况 | 结果 |
> |---|---|
> | **`v` 不是 Promise** | **`p` 立即以该值被 fulfilled** ⇒ `v` 成为 `p` 的值，`p` fulfilled，结束 |
> | **`v` 本身是 Promise** | **`p` 被 resolved，但尚未 fulfilled** —— **在此阶段，`p` 在 Promise `v` 落定之前无法落定**。若 `v` 被 fulfilled，`p` 就以相同的值被 fulfilled；若 `v` 被 rejected，`p` 就因相同的原因被 rejected |
>
> **这就是 Promise 的 "resolved" 状态的含义：该 Promise 已经与另一个 Promise 关联起来，或者说"锁定（locked onto）"了另一个 Promise。我们还不知道 `p` 究竟会被 fulfilled 还是 rejected，但我们的回调 `c` 对此已经不再有任何控制权。`p` 之所以是"resolved"，意思是它的命运现在完全取决于 Promise `v` 会发生什么。**

**回到 URL 抓取示例**：`c1` 返回 p4 ⇒ **p2 被 resolved。但"被 resolved"与"被 fulfilled"不是一回事**，所以 **task 3 还没开始**。当 HTTP 响应体完整可用时，`.json()` 方法解析它、**用解析出的值 fulfill p4**；**p4 被 fulfilled 时，p2 也自动被 fulfilled，且是同一个解析后的 JSON 值**；此时该 JSON 对象被传给 `c2`，task 3 开始。

> [!info] 建议复习原书图表：第 372 页 - 图 13-1「Fetching a URL with Promises」
> 用可视化形式呈现上述过程（p1/p2/p3 + p4 的 resolved/fulfilled 关系）。Flanagan 提醒：**这可能是 JS 中最难理解的部分之一，本节可能需要多读几遍。**

##### 13.2.4 More on Promises and Errors（p372）

> [!warning] 异步编程中，细致的错误处理真的非常重要
> **同步代码**：若你漏掉错误处理代码，**至少会得到一个异常和栈跟踪**，可用来弄清哪里出了问题。
> **异步代码**：**未处理的异常常常不会被报告，错误可能静默发生**，使调试困难得多。
> **好消息：`.catch()` 方法让处理 Promise 错误变得容易。**

###### The catch and finally methods

- **`.catch()` 只是"以 `null` 作第一个实参、错误处理回调作第二个实参来调用 `.then()`"的简写。** 给定任意 Promise `p` 和回调 `c`，下面两行等价：
  ```javascript
  p.then(null, c);
  p.catch(c);
  ```
- **`.catch()` 简写更受偏好**：① 更简单；② **名字与 `try/catch` 异常处理语句中的 catch 子句相匹配**。
- **比喻**：同步代码出问题时，我们说异常**沿调用栈"冒泡上浮"（bubbling up the call stack）**直到找到 catch 块；**异步 Promise 链的类比是：错误**沿链"**向下滴流（trickling down the chain）**"直到找到一次 `.catch()` 调用。**

**`.finally()`（ES2018）：**

| 特性 | 说明 |
|---|---|
| 目的 | 类似 `try/catch/finally` 语句中的 `finally` 子句 |
| 调用时机 | **当你所调用的 Promise 落定时**，传给 `.finally()` 的回调就会被调用 |
| 是否区分结果 | **Promise 被 fulfill 或 被 reject 时都会调用**；**不传任何实参**，所以**你无法得知它是 fulfilled 还是 rejected** |
| 典型用途 | **在两种情况下都需要运行的清理代码**（如关闭打开的文件或网络连接）—— **`.finally()` 回调是做这件事的理想方式** |
| 返回值 | **与 `.then()` 和 `.catch()` 一样，`.finally()` 返回一个新的 Promise 对象**。**`.finally()` 回调的返回值通常被忽略**，**`.finally()` 返回的 Promise 通常会以与"调用 `.finally()` 的那个 Promise"相同的值来 resolve 或 reject** |
| 异常 | **若 `.finally()` 回调抛出异常，则 `.finally()` 返回的 Promise 会以该值被 reject** |

**带错误处理的 URL 抓取代码（更现实的版本）：**

```javascript
fetch("/api/user/profile")    // Start the HTTP request
    .then(response => {       // Call this when status and headers are ready
        if (!response.ok) {   // If we got a 404 Not Found or similar error
            return null;      // Maybe user is logged out; return null profile
        }
        // Now check the headers to ensure that the server sent us JSON.
        // If not, our server is broken, and this is a serious error!
        let type = response.headers.get("content-type");
        if (type !== "application/json") {
            throw new TypeError(`Expected JSON, got ${type}`);
        }
        // If we get here, then we got a 2xx status and a JSON content-type
        // so we can confidently return a Promise for the response
        // body as a JSON object.
        return response.json();
    })
    .then(profile => {        // Called with the parsed response body or null
        if (profile) {
            displayUserProfile(profile);
        }
        else { // If we got a 404 error above and returned null we end up here
            displayLoggedOutProfilePage();
        }
    })
    .catch(e => {
        if (e instanceof NetworkError) {
            // fetch() can fail this way if the internet connection is down
            displayErrorMessage("Check your internet connection.");
        }
        else if (e instanceof TypeError) {
            // This happens if we throw TypeError above
            displayErrorMessage("Something is wrong with our server!");
        }
        else {
            // This must be some kind of unanticipated error
            console.error(e);
        }
    });
```

> [!abstract] 三种失败路径的推演（p1/p2/p3 + c1/c2/c3）
> **① `fetch()` 请求本身失败**（网络断开等）⇒ **p1 以 `NetworkError` 对象被 rejected**。因为我们**没有**给那个 `.then()` 传第二个错误处理回调 ⇒ **p2 也以同一个 NetworkError 被 rejected**（*若传了错误处理器，该处理器会被调用；若它正常返回，p2 会以该处理器的返回值被 resolved 和/或 fulfilled*）。没有处理器 ⇒ p2 被 rejected ⇒ **p3 因同样的原因被 rejected** ⇒ **c3 错误处理器被调用**，其中针对 NetworkError 的代码运行。
>
> **② HTTP 请求返回 404 Not Found 或其他 HTTP 错误** —— **这些是合法的 HTTP 响应，所以 `fetch()` 不把它们当错误**。`fetch()` **把 404 Not Found 封装进一个 Response 对象并 fulfill p1**，导致 c1 被调用。c1 检查 **`Response` 对象的 `ok` 属性**，检测到没收到正常 HTTP 响应，**直接返回 `null` 来处理这种情况**。因为该返回值**不是 Promise** ⇒ **p2 立即被 fulfilled**，c2 以该值被调用；**c2 显式检查并处理假值**，向用户显示不同结果。
> ⇒ 这是一个**把异常情况当作非错误来处理、且实际上没有使用错误处理器**的例子。
>
> **③ 更严重的错误：c1 收到正常 HTTP 状态码，但 `Content-Type` 头部设置不当。** 我们的代码期待 JSON 格式的响应，若服务器发来的是 HTML、XML 或纯文本就有麻烦了。c1 检查 Content-Type；**若头部不对，就当作不可恢复的问题并抛出一个 `TypeError`**。
> **当传给 `.then()`（或 `.catch()`）的回调抛出一个值时，作为该 `.then()` 调用返回值的那个 Promise 就以该抛出值被 rejected** ⇒ 本例中 c1 抛出 TypeError 导致 **p2 以该 TypeError 对象被 rejected**；由于没给 p2 指定错误处理器，**p3 也被 rejected**，**c2 不会被调用**，**TypeError 被传给 c3**，c3 里有显式检查并处理这类错误的代码。

> [!tip] 两个要点
> 1. **用常规同步 `throw` 语句抛出的错误对象，最终被 Promise 链中一次 `.catch()` 方法调用异步地处理了** —— 这清楚说明了**为什么这个简写方法优于给 `.then()` 传第二个实参**，也说明了**为什么用一次 `.catch()` 调用来结束 Promise 链是如此惯用**。
> 2. **虽然惯用做法是"每条 Promise 链都以 `.catch()` 结束"以清理（或至少记录）链中发生的任何错误，但在 Promise 链的其它位置使用 `.catch()` 也是完全有效的。** 若链中某个阶段可能失败、且**该错误是某种可恢复错误、不应阻止链的其余部分运行**，就可以在链中插入一次 `.catch()`：
>    ```javascript
>    startAsyncOperation()
>        .then(doStageTwo)
>        .catch(recoverFromStageTwoError)
>        .then(doStageThree)
>        .then(doStageFour)
>        .catch(logStageThreeAndFourErrors);
>    ```

> [!abstract] `.catch()` 的三个语义要点
> 1. **传给 `.catch()` 的回调只在其前一阶段的回调抛出错误时才被调用。若回调正常返回，`.catch()` 回调会被跳过，前一回调的返回值成为下一个 `.then()` 回调的输入。**
> 2. **`.catch()` 回调不只是用来报告错误，而是用来处理错误并从中恢复。一旦错误被传给某个 `.catch()` 回调，它就停止沿 Promise 链向下传播。**
> 3. **`.catch()` 回调可以抛出一个新错误；但如果它正常返回，那个返回值就被用来 resolve 和/或 fulfill 关联的 Promise，错误停止传播。**
>
> 具体化：**若 `startAsyncOperation()` 或 `doStageTwo()` 抛出错误**，则 `recoverFromStageTwoError()` 被调用。**若它正常返回**，其返回值被传给 `doStageThree()`，异步操作继续正常进行。**若它无法恢复**，它**自己抛出一个错误（或重新抛出传给它的那个错误）** ⇒ **`doStageThree()` 和 `doStageFour()` 都不会被调用**，而 `recoverFromStageTwoError()` 抛出的错误会被传给 `logStageThreeAndFourErrors()`。

> [!tip] 用 `.catch()` 做重试
> 在复杂网络环境中，错误可能或多或少随机发生，**用简单地重试异步请求来处理这些错误是合适的**。
> ```javascript
> // 原本
> queryDatabase()
>     .then(displayTable)
>     .catch(displayDatabaseError);
> // 若瞬时网络负载问题导致约 1% 失败，加一行重试
> queryDatabase()
>     .catch(e => wait(500).then(queryDatabase))  // On failure, wait and retry
>     .then(displayTable)
>     .catch(displayDatabaseError);
> ```
> **若假想的失败是真正随机的，加上这一行代码应能把错误率从 1% 降到 0.01%。**

###### Returning from a Promise Callback（p377）

回到 URL 抓取示例，考虑传给第一个 `.then()` 调用的 **c1 回调**。注意 **c1 有三种终止方式**：

| c1 的终止方式 | 对 p2 的影响 |
|---|---|
| **正常返回 `.json()` 调用返回的 Promise** | **p2 被 resolved**，但**该 Promise 究竟被 fulfilled 还是 rejected 取决于新返回的那个 Promise 会怎样** |
| **正常返回值 `null`** | **p2 立即被 fulfilled** |
| **以抛出错误终止** | **p2 被 rejected** |

> [!note] 这三种就是 Promise 的三种可能结果，而 c1 中的代码演示了回调如何导致每一种结果。
> **在 Promise 链中，链中某一阶段返回（或抛出）的值成为下一阶段的输入，所以做对这一点至关重要。**

> [!warning] 最常见的 Promise bug：忘了从回调返回值（箭头函数简写加剧了它）
> 看这行前面见过的代码：
> ```javascript
> .catch(e => wait(500).then(queryDatabase))
> ```
> 回顾第 8 章：**箭头函数允许很多简写**。① 因为**只有一个实参**（错误值），可以**省略括号**；② 因为**函数体是单个表达式**，可以**省略函数体外的花括号**，**表达式的值成为函数的返回值**。
> **由于这些简写，上面的代码是正确的。** 但看这个看似无害的改动：
> ```javascript
> .catch(e => { wait(500).then(queryDatabase) })
> ```
> **加上花括号后，就不再有自动返回了。** 该函数**现在返回 `undefined` 而不是返回一个 Promise** ⇒ **这条 Promise 链的下一阶段会以 `undefined` 作为输入被调用**，而不是以重试查询的结果作为输入。**这是个微妙的错误，可能不容易调试。**

##### 13.2.5 Promises in Parallel（p378）

前面大量讨论了**顺序**执行异步步骤的 Promise 链。但**有时我们想并行执行若干异步操作** ⇒ **`Promise.all()`**。

- **`Promise.all()` 接受一个 Promise 对象数组作为输入，返回一个 Promise。**
- **若任一输入 Promise 被 rejected，返回的 Promise 就被 rejected。**
- **否则，它以"各输入 Promise 的 fulfillment 值组成的数组"被 fulfilled。**

```javascript
// We start with an array of URLs
const urls = [ /* zero or more URLs here */ ];
// And convert it to an array of Promise objects
promises = urls.map(url => fetch(url).then(r => r.text()));
// Now get a Promise to run all those Promises in parallel
Promise.all(promises)
    .then(bodies => { /* do something with the array of strings */ })
    .catch(e => console.error(e));
```

> [!note] `Promise.all()` 比上述描述稍灵活
> **输入数组可以同时包含 Promise 对象和非 Promise 值。若某个元素不是 Promise，它就被当作"一个已 fulfilled 的 Promise 的值"，并被原样不变地复制进输出数组。**

| API | 引入 | 行为 |
|---|---|---|
| **`Promise.all()`** | ES6 | **任一输入被 rejected 时，返回的 Promise 就立即被 rejected**（**可能发生在其他输入 Promise 仍 pending 时**） |
| **`Promise.allSettled()`** | **ES2020** | **从不 reject 返回的 Promise**，且**直到所有输入 Promise 都已落定才 fulfill 它**。结果 resolve 成一个**对象数组**，每个输入 Promise 对应一个对象，含 **`status`**（`"fulfilled"` 或 `"rejected"`）；**fulfilled 时另有 `value`**；**rejected 时另有 `reason`** |
| **`Promise.race()`** | ES6 | 想同时运行多个 Promise 但**只关心最先 fulfill 的那个的值**时用。**返回的 Promise 在输入数组中第一个 Promise 被 fulfilled 或 rejected 时被 fulfilled 或 rejected。**（**若输入数组中有非 Promise 值，则简单地返回其中第一个**） |

```javascript
Promise.allSettled([Promise.resolve(1), Promise.reject(2), 3]).then(results => {
    results[0]  // => { status: "fulfilled", value: 1 }
    results[1]  // => { status: "rejected", reason: 2 }
    results[2]  // => { status: "fulfilled", value: 3 }
});
```

##### 13.2.6 Making Promises（p379）

返回 Promise 的函数确实很有用；本节展示**如何创建你自己的基于 Promise 的 API**，特别是实现 **`getJSON()`** 和 **`wait()`**。

###### Promises based on other Promises

**如果你已有一个返回 Promise 的函数作为起点，写一个返回 Promise 的函数很容易** —— 给定一个 Promise，**你总能通过调用 `.then()` 来创建（并返回）一个新的**。

```javascript
function getJSON(url) {
    return fetch(url).then(response => response.json());
}
function getHighScore() {
    return getJSON("/api/user/profile").then(profile => profile.highScore);
}
```

> [!note] `getJSON()` 为何如此简单
> 因为 **`fetch()` API 的 `Response` 对象有一个预定义的 `json()` 方法**。`json()` 返回一个 Promise，**我们把它从回调里返回**（回调是单表达式体的箭头函数，所以 return 是隐式的）⇒ **`getJSON()` 返回的 Promise 会 resolve 到 `response.json()` 返回的那个 Promise**；**当那个 Promise fulfill 时，`getJSON()` 返回的 Promise 也 fulfill 到同一个值。**
> 注意：**这个 `getJSON()` 实现没有错误处理** —— 它没有检查 `response.ok` 和 Content-Type 头部，而是**直接让 `json()` 方法在响应体无法解析为 JSON 时，用它返回的 Promise reject 一个 `SyntaxError`**。

###### Promises based on synchronous values

有时你需要实现一个已有的基于 Promise 的 API、从函数返回一个 Promise，**即使要执行的计算实际上并不需要任何异步操作** ⇒ 静态方法 **`Promise.resolve()`** 和 **`Promise.reject()`**。

| 方法 | 行为 |
|---|---|
| **`Promise.resolve(v)`** | 接受单个值实参，**返回一个将立即（但异步地）被 fulfilled 为该值的 Promise** |
| **`Promise.reject(v)`** | 接受单个实参，**返回一个将以该值为 reason 被 rejected 的 Promise** |

> [!warning] "立即"的含义（澄清）
> **这两个静态方法返回的 Promise 在它们被返回时并不是已经 fulfilled 或 rejected 的，而是在当前这段同步代码运行结束之后立即 fulfill 或 reject。** 通常这发生在几毫秒之内，**除非有许多待处理的异步任务在等着运行**。

> [!note] 为什么方法叫 resolve 而不叫 fulfill？
> 回顾 §13.2.3：**一个 resolved 的 Promise 与一个 fulfilled 的 Promise 不是一回事。**
> **当我们调用 `Promise.resolve()` 时，通常是传入 fulfillment 值，来创建一个很快会 fulfill 到该值的 Promise 对象。但这个方法并不叫 `Promise.fulfill()`。**
> **若你把一个 Promise `p1` 传给 `Promise.resolve()`，它会返回一个新的 Promise `p2`，`p2` 立即被 resolved，但要等到 `p1` 被 fulfilled 或 rejected 之后，`p2` 才会被 fulfilled 或 rejected。**

> [!tip] 三种用途
> 1. **写一个"值同步计算、用 `Promise.resolve()` 异步返回"的基于 Promise 的函数** —— 可能但不常见。
> 2. **在异步函数中处理同步的特殊情况（很常见）**：特别是**若在异步操作开始前就检测到错误条件（如实参值不对），可以用 `Promise.reject()` 返回的 Promise 来报告该错误**。
>    （你也可以在那种情况下**同步抛出错误**，但**这被认为是糟糕的形式**，因为那样**你的函数的调用者就既需要写同步的 catch 子句、又需要使用异步的 `.catch()` 方法来处理错误**。）
> 3. **`Promise.resolve()` 有时可用来创建 Promise 链中的初始 Promise。**

###### Promises from scratch

`getJSON()` 和 `getHighScore()` 都是**先调用一个已有函数获得初始 Promise，再通过调用该初始 Promise 的 `.then()` 方法来创建并返回新 Promise**。但**当你无法用另一个返回 Promise 的函数作为起点时**，该怎么办？

⇒ **用 `Promise()` 构造器创建一个你完全掌控的新 Promise 对象。** 工作方式：

1. **调用 `Promise()` 构造器，传入一个函数作为它唯一的实参。**
2. 你传入的这个函数**应写成期待两个参数，按约定应命名为 `resolve` 和 `reject`。**
3. **构造器同步地调用你的函数**，为 `resolve` 和 `reject` 参数传入函数实参。
4. **调用完你的函数后，`Promise()` 构造器返回新创建的 Promise。**
5. **那个返回的 Promise 处于你传给构造器的那个函数的控制之下。** 该函数**应执行某个异步操作**，然后**调用 `resolve` 函数来 resolve 或 fulfill 返回的 Promise**，或**调用 `reject` 函数来 reject 返回的 Promise**。

**你的函数不必是异步的：它可以同步调用 `resolve` 或 `reject`，但如果你这样做，Promise 仍然会被异步地 resolved、fulfilled 或 rejected。**

> [!note] 光读"传给构造器的函数、又接收两个函数"很难理解 —— 看例子
> 下面是本章前面多个示例中用过的、基于 Promise 的 **`wait()`** 函数：
> ```javascript
> function wait(duration) {
>     // Create and return a new Promise
>     return new Promise((resolve, reject) => { // These control the Promise
>         // If the argument is invalid, reject the Promise
>         if (duration < 0) {
>             reject(new Error("Time travel not yet implemented"));
>         }
>         // Otherwise, wait asynchronously and then resolve the Promise.
>         // setTimeout will invoke resolve() with no arguments, which means
>         // that the Promise will fulfill with the undefined value.
>         setTimeout(resolve, duration);
>     });
> }
> ```

> [!warning] 注意这对函数的命名：`resolve()` / `reject()`，不是 `fulfill()` / `reject()`
> **如果你把一个 Promise 传给 `resolve()`，返回的 Promise 会 resolve 到那个新 Promise。但通常你传的是非 Promise 值，那就会以该值 fulfill 返回的 Promise。**

**Example 13-1. An asynchronous getJSON() function（在 Node 中实现，Node 没有内置 `fetch()` API）**

> [!tip] 这个例子的价值
> 本章开头讨论的是**异步回调与事件**。这个例子**同时使用了回调和事件处理器**，因此很好地演示了**我们如何能在其他风格的异步编程之上实现基于 Promise 的 API**。

```javascript
const http = require("http");
function getJSON(url) {
    // Create and return a new Promise
    return new Promise((resolve, reject) => {
        // Start an HTTP GET request for the specified URL
        request = http.get(url, response => { // called when response starts
            // Reject the Promise if the HTTP status is wrong
            if (response.statusCode !== 200) {
                reject(new Error(`HTTP status ${response.statusCode}`));
                response.resume();  // so we don't leak memory
            }
            // And reject if the response headers are wrong
            else if (response.headers["content-type"] !== "application/json") {
                reject(new Error("Invalid content-type"));
                response.resume();  // don't leak memory
            }
            else {
                // Otherwise, register events to read the body of the response
                let body = "";
                response.setEncoding("utf-8");
                response.on("data", chunk => { body += chunk; });
                response.on("end", () => {
                    // When the response body is complete, try to parse it
                    try {
                        let parsed = JSON.parse(body);
                        // If it parsed successfully, fulfill the Promise
                        resolve(parsed);
                    } catch(e) {
                        // If parsing failed, reject the Promise
                        reject(e);
                    }
                });
            }
        });
        // We also reject the Promise if the request fails before we
        // even get a response (such as when the network is down)
        request.on("error", error => {
            reject(error);
        });
    });
}
```

> [!note] 一个易漏的细节
> 分支里 `reject(...)` 之后紧跟 **`response.resume();`** —— 注释写的是 `// so we don't leak memory`：即使要丢弃响应，也必须让流继续流动，否则会泄漏内存。

##### 13.2.7 Promises in Sequence（p383）

- **`Promise.all()`** 让**并行**运行任意数量的 Promise 变得容易；
- **Promise 链**让表达**固定数量**的 Promise 序列变得容易；
- 但**顺序运行任意数量的 Promise 更棘手**。

**场景**：有一个 URL 数组要抓取，但为避免网络过载，**想一次抓一个**。数组长度任意、内容未知 ⇒ **无法预先写出一条 Promise 链**，需要**动态构建**：

```javascript
function fetchSequentially(urls) {
    // We'll store the URL bodies here as we fetch them
    const bodies = [];
    // Here's a Promise-returning function that fetches one body
    function fetchOne(url) {
        return fetch(url)
            .then(response => response.text())
            .then(body => {
                // We save the body to the array, and we're purposely
                // omitting a return value here (returning undefined)
                bodies.push(body);
            });
    }
    // Start with a Promise that will fulfill right away (with value undefined)
    let p = Promise.resolve(undefined);
    // Now loop through the desired URLs, building a Promise chain
    // of arbitrary length, fetching one URL at each stage of the chain
    for(url of urls) {
        p = p.then(() => fetchOne(url));
    }
    // When the last Promise in that chain is fulfilled, then the
    // bodies array is ready. So let's return a Promise for that
    // bodies array. Note that we don't include any error handlers:
    // we want to allow errors to propagate to the caller.
    return p.then(() => bodies);
}
fetchSequentially(urls)
    .then(bodies => { /* do something with the array of strings */ })
    .catch(e => console.error(e));
```

> [!abstract] 多米诺骨牌比喻
> `fetchSequentially()` **先创建一个在它返回后立即 fulfill 的 Promise**，然后**从那个初始 Promise 出发构建一条长的、线性的 Promise 链**，并**返回链中的最后一个 Promise**。
> **这就像摆好一排多米诺骨牌，然后推倒第一张。**

**另一种（可能更优雅）的做法：让每个 Promise 的回调创建并返回下一个 Promise**

⇒ **不是创建并链接一堆 Promise，而是创建 resolve 到其他 Promise 的 Promise**。**不是创建多米诺骨牌式的 Promise 链，而是创建一层套一层的 Promise 序列，像一套俄罗斯套娃（matryoshka dolls）。** 用这种做法，代码可以**返回第一个（最外层）的 Promise**，知道它最终会 fulfill（或 reject！）到序列中最后一个（最内层）Promise 所达到的同一个值。

```javascript
// This function takes an array of input values and a "promiseMaker" function.
// For any input value x in the array, promiseMaker(x) should return a Promise
// that will fulfill to an output value. This function returns a Promise
// that fulfills to an array of the computed output values.
//
// Rather than creating the Promises all at once and letting them run in
// parallel, however, promiseSequence() only runs one Promise at a time
// and does not call promiseMaker() for a value until the previous Promise
// has fulfilled.
function promiseSequence(inputs, promiseMaker) {
    // Make a private copy of the array that we can modify
    inputs = [...inputs];
    // Here's the function that we'll use as a Promise callback
    // This is the pseudorecursive magic that makes this all work.
    function handleNextInput(outputs) {
        if (inputs.length === 0) {
            // If there are no more inputs left, then return the array
            // of outputs, finally fulfilling this Promise and all the
            // previous resolved-but-not-fulfilled Promises.
            return outputs;
        } else {
            // If there are still input values to process, then we'll
            // return a Promise object, resolving the current Promise
            // with the future value from a new Promise.
            let nextInput = inputs.shift(); // Get the next input value,
            return promiseMaker(nextInput)  // compute the next output value,
                // Then create a new outputs array with the new output value
                .then(output => outputs.concat(output))
                // Then "recurse", passing the new, longer, outputs array
                .then(handleNextInput);
        }
    }
    // Start with a Promise that fulfills to an empty array and use
    // the function above as its callback.
    return Promise.resolve([]).then(handleNextInput);
}
// Given a URL, return a Promise that fulfills to the URL body text
function fetchBody(url) { return fetch(url).then(r => r.text()); }
// Use it to sequentially fetch a bunch of URL bodies
promiseSequence(urls, fetchBody)
    .then(bodies => { /* do something with the array of strings */ })
    .catch(console.error);
```

> [!question] 为什么这不是"真正的递归"？
> `promiseSequence()` 是**故意写成通用的**，不特定于 URL 抓取。**特别注意：它内部的嵌套函数看起来在递归调用自己，但因为那次"递归"调用是通过 `then()` 方法进行的，所以实际上并没有发生任何传统的递归。**
> Flanagan 把它放在 Promise 讨论的末尾，**因为它很复杂** —— 如果你仔细读了这一章，希望能理解它的工作原理。

#### 13.3 **async/await** async and await（p385）

**ES2017 引入两个新关键字 —— `async` 和 `await` —— 它们代表了异步 JS 编程的一次范式转变（paradigm shift）。**

> [!abstract] 核心价值
> 这两个新关键字**极大地简化了 Promise 的使用**，让我们能**编写基于 Promise 的异步代码，而它看起来就像"一边等待网络响应或其他异步事件一边阻塞"的同步代码**。
> **虽然理解 Promise 如何工作仍然重要，但当你在 async 和 await 中使用它们时，它们的大部分复杂性（有时甚至是它们的存在本身！）都消失了。**
>
> **为什么 Promise 要那样设计**：异步代码**无法像常规同步代码那样返回值或抛出异常**。
> - **一个 fulfilled Promise 的值，就像一个同步函数的返回值**；
> - **一个 rejected Promise 的值，就像一个同步函数抛出的值** —— 这后一个相似性由 `.catch()` 方法的命名显式地体现出来。
>
> **`async` 和 `await` 把高效的、基于 Promise 的代码包装起来、把 Promise 隐藏掉**，让你的异步代码**像低效的、阻塞的同步代码一样易读、易推理**。

##### 13.3.1 await Expressions（p386）

> [!abstract] `await` 的语义
> **`await` 关键字接受一个 Promise，并把它变回一个返回值或一个抛出的异常。**
> 给定一个 Promise 对象 `p`，**表达式 `await p` 会等到 `p` 落定**：
> - **若 `p` fulfill** ⇒ **`await p` 的值就是 `p` 的 fulfillment 值**；
> - **若 `p` 被 reject** ⇒ **`await p` 表达式抛出 `p` 的 rejection 值**。
>
> 我们通常**不把它用在"持有 Promise 的变量"上**，而是**用在返回 Promise 的函数调用之前**：
> ```javascript
> let response = await fetch("/api/user/profile");
> let profile = await response.json();
> ```

> [!warning] 必须立刻理解的要点：`await` 不会阻塞
> **`await` 关键字不会导致你的程序阻塞、在指定 Promise 落定前字面上什么都不做。代码仍然是异步的，`await` 只是掩盖了这个事实。**
> ⇒ **任何使用 `await` 的代码本身都是异步的。**

##### 13.3.2 async Functions（p386）

因为任何使用 `await` 的代码都是异步的 ⇒ **有一条关键规则：你只能在用 `async` 关键字声明的函数内部使用 `await` 关键字。**

```javascript
async function getHighScore() {
    let response = await fetch("/api/user/profile");
    let profile = await response.json();
    return profile.highScore;
}
```

> [!abstract] 声明一个函数为 `async` 的含义
> **声明函数为 `async` 意味着该函数的返回值将是一个 Promise —— 即使函数体中不出现任何与 Promise 相关的代码。**
> - **若 async 函数看似正常返回** ⇒ **作为该函数真正返回值的那个 Promise 对象会 resolve 到那个表面上的返回值**；
> - **若 async 函数看似抛出一个异常** ⇒ **它返回的那个 Promise 对象会以该异常被 rejected。**

- `getHighScore()` 被声明为 `async`，所以它返回一个 Promise ⇒ **因为返回 Promise，我们可以对它使用 `await`**：
  ```javascript
  displayHighScore(await getHighScore());
  ```
  **但记住：那行代码只有在另一个 async 函数内部才能工作！**
- **可以在 async 函数内任意深度地嵌套 `await` 表达式。**
- **但若你处在顶层、或在某个因故不是 async 的函数内部**，就**不能用 `await`**，必须**以常规方式处理返回的 Promise**：
  ```javascript
  getHighScore().then(displayHighScore).catch(console.error);
  ```

> [!note] 顶层 await（原书脚注 2）
> **通常可以在浏览器的开发者控制台里在顶层使用 `await`。另外有一个待定的提案，允许在未来版本的 JS 中使用顶层 `await`。**

> [!tip] `async` 可用于任何种类的函数
> **它与 `function` 关键字配合（作为语句或表达式都可以）；它可用于箭头函数；也可用于类和对象字面量中的方法简写形式。**（各种写函数的方式详见第 8 章。）

##### 13.3.3 Awaiting Multiple Promises（p387）

假设用 `async` 写了 `getJSON()`：

```javascript
async function getJSON(url) {
    let response = await fetch(url);
    let body = await response.json();
    return body;
}
```

现在想用这个函数抓取两个 JSON 值：

```javascript
let value1 = await getJSON(url1);
let value2 = await getJSON(url2);
```

> [!warning] 这段代码不必要地串行化了
> **问题：对第二个 URL 的抓取要等到第一次抓取完成后才会开始。**
> **如果第二个 URL 并不依赖从第一个 URL 得到的值，那么我们大概应该尝试同时抓取这两个值。**
> 这是 **async 函数"基于 Promise 的本质"显现出来的地方** —— **为了 await 一组并发执行的 async 函数，我们使用 `Promise.all()`，就像直接使用 Promise 时那样：**
> ```javascript
> let [value1, value2] = await Promise.all([getJSON(url1), getJSON(url2)]);
> ```

##### 13.3.4 Implementation Details（p387）

为了理解 async 函数如何工作，思考一下"引擎盖下发生了什么"会有帮助。

**`async function f(x) { /* body */ }` 可以想成是"一个返回 Promise 的函数，包裹着你原函数的函数体"：**

```javascript
function f(x) {
    return new Promise(function(resolve, reject) {
        try {
            resolve((function(x) { /* body */ })(x));
        }
        catch(e) {
            reject(e);
        }
    });
}
```

> [!note] `await` 的心智模型
> **用像上面这样的语法转换来表达 `await` 关键字更难。但可以把 `await` 关键字看成是一个"把函数体切分成若干独立的同步块"的标记。**
> **一个 ES2017 解释器可以把函数体切分成一系列独立的子函数，每个子函数被传给"位于它之前的那个 await 标记的 Promise"的 `then()` 方法。**

#### 13.4 Asynchronous Iteration（p388）

> [!abstract] 为什么需要异步迭代
> 本章开头讨论了**基于回调和事件的异步**。引入 Promise 时我们指出：**它们适用于"一次性的（single-shot）"异步计算，但不适用于重复异步事件的来源**，例如 **`setInterval()`**、浏览器中的 **"click" 事件**、或 Node 流上的 **"data" 事件**。
> **因为单个 Promise 不适用于异步事件序列，我们也不能用常规 async 函数和 `await` 语句来处理这些事。**
>
> **ES2018 提供了解决方案：异步迭代器（asynchronous iterators）** —— **类似于第 12 章描述的迭代器，但它们是基于 Promise 的，并打算配合一种新形式的 `for/of` 循环使用：`for/await`。**

##### 13.4.1 The for/await Loop（p388）

**Node 12 让它的可读流（readable streams）变成异步可迭代的** ⇒ 可以用 `for/await` 循环从流中读取连续的数据块：

```javascript
const fs = require("fs");
async function parseFile(filename) {
    let stream = fs.createReadStream(filename, { encoding: "utf-8"});
    for await (let chunk of stream) {
        parseChunk(chunk); // Assume parseChunk() is defined elsewhere
    }
}
```

> [!note] `for/await` 的机制（粗略说）
> **与常规 `await` 表达式一样，`for/await` 循环是基于 Promise 的。粗略地说：异步迭代器产出一个 Promise，`for/await` 循环等待该 Promise fulfill，把 fulfillment 值赋给循环变量，然后运行循环体。然后从头再来 —— 从迭代器取得另一个 Promise，并等待那个新 Promise fulfill。**

**在 Promise 数组上用 `for/await`：**

```javascript
const urls = [url1, url2, url3];
const promises = urls.map(url => fetch(url));
// 常规 for/of + await
for(const promise of promises) {
    response = await promise;
    handle(response);
}
// for/await —— 更紧凑，两者做的完全一样
for await (const response of promises) {
    handle(response);
}
```

- 上面场景：**想在第一个 fetch 的结果一可用时就拿到它，而不想等所有 URL 都抓完**。（当然，第一次 fetch 也可能比其他任何一次都慢，所以**这不一定比用 `Promise.all()` 更快**。）
- 数组是可迭代的 ⇒ 可以用常规 `for/of` 循环遍历那个 Promise 数组；**但因为该迭代器返回的是 Promise，我们也可以用新的 `for/await`，代码稍微简单一点** —— **`for/await` 只是把 `await` 调用内建进循环里，让代码更紧凑，但两个例子做的事完全一样。**

> [!warning] 同样要求 async 上下文
> **重要的是：这两个例子只有在它们位于声明为 `async` 的函数内部时才能工作 —— `for/await` 循环在这一点上与常规 `await` 表达式没有区别。**
> 另外要认识到：**上面例子用的是常规迭代器。用完全异步的迭代器时，事情才更有意思。**

##### 13.4.2 Asynchronous Iterators（p389）

**回顾第 12 章的术语**：可迭代对象 = 可用于 `for/of` 循环的对象，**定义了名为 `Symbol.iterator` 的符号方法，该方法返回一个迭代器对象**；迭代器对象有 **`next()`** 方法，可反复调用来取得可迭代对象的值；`next()` 返回**迭代结果对象**，该对象**有 `value` 属性和/或 `done` 属性**。

**异步迭代器与普通迭代器非常相似，但有两个重要差别：**

| | 普通迭代器 | 异步迭代器 |
|---|---|---|
| **符号方法名** | `Symbol.iterator` | **`Symbol.asyncIterator`** |
| **`next()` 的返回** | **直接返回一个迭代结果对象** | **返回一个 resolve 到迭代结果对象的 Promise** |

> [!note] `for/await` 的方法查找顺序
> **`for/await` 与普通可迭代对象兼容，但它更偏好异步可迭代对象** —— **它会先尝试 `Symbol.asyncIterator` 方法，再尝试 `Symbol.iterator` 方法。**

> [!abstract] 一个微妙但重要的差别（原书侧栏）
> 上一节我们在**常规的、同步可迭代的 Promise 数组**上使用 `for/await` 时，处理的是**同步的迭代结果对象** —— 其中 **`value` 属性是一个 Promise 对象，但 `done` 属性是同步的**。
> **真正的异步迭代器返回的是"针对迭代结果对象的 Promise"，`value` 和 `done` 两个属性都是异步的。**
> **差别很微妙：有了异步迭代器，"迭代何时结束"这个决定可以异步地做出。**

##### 13.4.3 Asynchronous Generators（p390）

正如第 12 章所见，**实现迭代器最容易的方式常常是使用生成器**。异步迭代器同理 —— **可以用声明为 `async` 的生成器函数来实现**。

- **async 生成器兼具 async 函数和生成器的特性**：**可以像在常规 async 函数中那样使用 `await`**，也**可以像在常规生成器中那样使用 `yield`**。
- **但你 yield 的值会被自动包装进 Promise。**
- **连语法也是组合**：`async function` 与 `function *` 组合成 **`async function *`**。

```javascript
// A Promise-based wrapper around setTimeout() that we can use await with.
// Returns a Promise that fulfills in the specified number of milliseconds
function elapsedTime(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
// An async generator function that increments a counter and yields it
// a specified (or infinite) number of times at a specified interval.
async function* clock(interval, max=Infinity) {
    for(let count = 1; count <= max; count++) { // regular for loop
        await elapsedTime(interval);            // wait for time to pass
        yield count;                            // yield the counter
    }
}
// A test function that uses the async generator with for/await
async function test() {                       // Async so we can use for/await
    for await (let tick of clock(300, 100)) { // Loop 100 times every 300ms
        console.log(tick);
    }
}
```

> [!tip] 意义
> 这个例子展示了**如何用 async 生成器和 `for/await` 循环，以循环语法（而不是 `setInterval()` 回调函数）来按固定间隔重复运行代码**。

##### 13.4.4 Implementing Asynchronous Iterators（p391）

**除了用 async 生成器，也可以直接实现异步迭代器**：定义一个带有 **`Symbol.asyncIterator()`** 方法的对象，该方法返回一个带有 **`next()`** 方法的对象，而 `next()` **返回一个 resolve 到迭代结果对象的 Promise**。

下面把上例的 `clock()` 重新实现成**不是生成器**，而是**只返回一个异步可迭代对象**。注意：**这里 `next()` 方法并没有显式返回一个 Promise —— 我们只是把 `next()` 声明为 `async`：**

```javascript
function clock(interval, max=Infinity) {
    // A Promise-ified version of setTimeout that we can use await with.
    // Note that this takes an absolute time instead of an interval.
    function until(time) {
        return new Promise(resolve => setTimeout(resolve, time - Date.now()));
    }
    // Return an asynchronously iterable object
    return {
        startTime: Date.now(),  // Remember when we started
        count: 1,               // Remember which iteration we're on
        async next() {          // The next() method makes this an iterator
            if (this.count > max) {     // Are we done?
                return { done: true };  // Iteration result indicating done
            }
            // Figure out when the next iteration should begin,
            let targetTime = this.startTime + this.count * interval;
            // wait until that time,
            await until(targetTime);
            // and return the count value in an iteration result object.
            return { value: this.count++ };
        },
        // This method means that this iterator object is also an iterable.
        [Symbol.asyncIterator]() { return this; }
    };
}
```

> [!abstract] 这个迭代器版本修复了生成器版本的一个缺陷
> **注意新代码里我们瞄准的是"每次迭代应该开始的绝对时间"**，并用它减去当前时间，**从而算出传给 `setTimeout()` 的间隔**。
> - **若用 `for/await` 循环配合 `clock()`，这个版本会让循环迭代更精确地在指定间隔上运行，因为它把"实际运行循环体所需的时间"也计算在内了。**
> - **但这个修复不只关乎计时精度。** **`for/await` 循环总是会等上一次迭代返回的 Promise 被 fulfilled 后才开始下一次迭代；但如果你在没有 `for/await` 循环的情况下使用异步迭代器，没有什么能阻止你随时调用 `next()` 方法。**
>   **用生成器版本的 `clock()`，如果你连续三次调用 `next()` 方法，你会得到三个几乎在同一时刻 fulfill 的 Promise —— 这大概不是你想要的。而这里实现的迭代器版本没有这个问题。**

> [!question] 真正的难点：基于事件处理器实现异步迭代器
> **异步迭代器的好处是它们让我们能表示异步事件或数据的流。** 上面 `clock()` 之所以容易写，是因为**异步的来源是我们自己发起的 `setTimeout()` 调用**。
> **但当我们试图配合其他异步来源（比如事件处理器的触发）时，实现异步迭代器就 substantially 更难了** —— 我们**通常只有一个响应事件的事件处理器函数**，但**每次调用迭代器的 `next()` 方法都必须返回一个独立的 Promise 对象**，而且**在第一个 Promise resolve 之前可能发生多次 `next()` 调用**。
> ⇒ **这意味着任何异步迭代器方法都必须能够维护一个内部的 Promise 队列，并随着异步事件的发生按顺序 resolve 它们。**
> **如果我们把这个 Promise 排队行为封装进一个 `AsyncQueue` 类，那么基于 `AsyncQueue` 编写异步迭代器就会容易得多。**

**`AsyncQueue` 类（完整实现）：**

- 有 **`enqueue()`** 和 **`dequeue()`** 方法，正如你对队列类的预期。
- 但 **`dequeue()` 返回一个 Promise 而不是实际的值** —— 这意味着**在 `enqueue()` 从未被调用之前调用 `dequeue()` 也是可以的**。
- **`AsyncQueue` 类也是一个异步迭代器**，意在配合 **`for/await`** 循环使用：**每次有新值被异步入队，循环体就运行一次**。
- **`AsyncQueue` 有一个 `close()` 方法**：一旦调用，就不能再入队更多值。**当一个已关闭的队列变空时，`for/await` 循环将停止循环。**

> [!note] 实现特点
> **`AsyncQueue` 的实现没有使用 `async` 或 `await`，而是直接使用 Promise。代码有些复杂，你可以用它来检验自己对这一长章内容的理解。**
> 即使不完全理解 `AsyncQueue` 的实现，也一定要看看它后面那个更短的示例 —— **它在 `AsyncQueue` 之上实现了一个简单但非常有意思的异步迭代器**。
> （原书脚注 3：这种异步迭代方法学自 Dr. Axel Rauschmayer 的博客 https://2ality.com。）

```javascript
/**
 * An asynchronously iterable queue class. Add values with enqueue()
 * and remove them with dequeue(). dequeue() returns a Promise, which
 * means that values can be dequeued before they are enqueued. The
 * class implements [Symbol.asyncIterator] and next() so that it can
 * be used with the for/await loop (which will not terminate until
 * the close() method is called.)
 */
class AsyncQueue {
    constructor() {
        // Values that have been queued but not dequeued yet are stored here
        this.values = [];
        // When Promises are dequeued before their corresponding values are
        // queued, the resolve methods for those Promises are stored here.
        this.resolvers = [];
        // Once closed, no more values can be enqueued, and no more unfulfilled
        // Promises returned.
        this.closed = false;
    }
    enqueue(value) {
        if (this.closed) {
            throw new Error("AsyncQueue closed");
        }
        if (this.resolvers.length > 0) {
            // If this value has already been promised, resolve that Promise
            const resolve = this.resolvers.shift();
            resolve(value);
        }
        else {
            // Otherwise, queue it up
            this.values.push(value);
        }
    }
    dequeue() {
        if (this.values.length > 0) {
            // If there is a queued value, return a resolved Promise for it
            const value = this.values.shift();
            return Promise.resolve(value);
        }
        else if (this.closed) {
            // If no queued values and we're closed, return a resolved
            // Promise for the "end-of-stream" marker
            return Promise.resolve(AsyncQueue.EOS);
        }
        else {
            // Otherwise, return an unresolved Promise,
            // queuing the resolver function for later use
            return new Promise((resolve) => { this.resolvers.push(resolve); });
        }
    }
    close() {
        // Once the queue is closed, no more values will be enqueued.
        // So resolve any pending Promises with the end-of-stream marker
        while(this.resolvers.length > 0) {
            this.resolvers.shift()(AsyncQueue.EOS);
        }
        this.closed = true;
    }
    // Define the method that makes this class asynchronously iterable
    [Symbol.asyncIterator]() { return this; }
    // Define the method that makes this an asynchronous iterator. The
    // dequeue() Promise resolves to a value or the EOS sentinel if we're
    // closed. Here, we need to return a Promise that resolves to an
    // iterator result object.
    next() {
        return this.dequeue().then(value => (value === AsyncQueue.EOS)
                                   ? { value: undefined, done: true }
                                   : { value: value, done: false });
    }
}
// A sentinel value returned by dequeue() to mark "end of stream" when closed
AsyncQueue.EOS = Symbol("end-of-stream");
```

**在 `AsyncQueue` 之上构建事件流（把浏览器事件变成可用 `for/await` 处理的流）：**

```javascript
// Push events of the specified type on the specified document element
// onto an AsyncQueue object, and return the queue for use as an event stream
function eventStream(elt, type) {
    const q = new AsyncQueue();                  // Create a queue
    elt.addEventListener(type, e=>q.enqueue(e)); // Enqueue events
    return q;
}
async function handleKeys() {
    // Get a stream of keypress events and loop once for each one
    for await (const event of eventStream(document, "keypress")) {
        console.log(event.key);
    }
}
```

> [!abstract] 这一模式的价值
> **因为 `AsyncQueue` 类定义了异步迭代的基础，我们可以通过"异步地把值入队"来创建自己的、更有趣的异步迭代器。**
> 上面几行就把 **事件** 处理器转换成了**可以用 `for/await` 循环消费的事件流** —— 这正是"用 Promise 队列弥合'单事件处理器'与'多次 next() 调用'之间鸿沟"的落地。

#### 13.5 Summary（p395）

> [!abstract] 第 13 章要点清单
> - **现实世界中的大多数 JS 编程都是异步的。**
> - **传统上，异步是用事件和回调函数处理的。但这会变得复杂** —— 因为① 你**最终可能得到嵌套在其他回调里的多层回调**；② **很难做健壮的错误处理**。
> - **Promise 提供了一种构造回调函数的新方式。如果使用得当（不幸的是，Promise 很容易被用错），它们能把本会嵌套的异步代码转换成线性的 `then()` 调用链**，其中计算的一个异步步骤紧跟着另一个。**而且 Promise 让你能把错误处理代码集中到 `then()` 调用链末尾的一次 `catch()` 调用中。**
> - **`async` 和 `await` 关键字让我们能编写"底层基于 Promise、但看起来像同步代码"的异步代码。** 这使代码更易理解、更易推理。**若一个函数被声明为 `async`，它会隐式返回一个 Promise。在一个 async 函数内部，你可以 `await` 一个 Promise（或一个返回 Promise 的函数），就好像该 Promise 的值是同步计算出来的一样。**
> - **异步可迭代的对象可以与 `for/await` 循环配合使用。** 你可以通过**实现 `[Symbol.asyncIterator]()` 方法**，或**调用 `async function *` 生成器函数**来创建异步可迭代对象。**异步迭代器为 Node 中流上的 "data" 事件提供了一种替代方案，也可以用来表示客户端 JS 中的用户输入事件流。**

### 第 14 章 Metaprogramming（p397）

> [!tip] 章定位
> 本章覆盖若干**高级 JS 特性**，它们**在日常编程中不常用**，但**对编写可复用库的程序员可能有价值**，也**会让任何想摆弄"JS 对象行为细节"的人感兴趣**。
> **这里描述的许多特性可以宽泛地称为"元编程（metaprogramming）"：如果常规编程是写代码来操作数据，那么元编程就是写代码来操作其他代码。**
> **在 JS 这样的动态语言中，编程与元编程之间的界线是模糊的** —— **甚至"用 `for/in` 循环遍历对象属性"这种简单能力，在习惯了更静态语言的程序员看来也可能算是"元"的。**

**本章覆盖的元编程主题：**

| 节 | 主题 |
|---|---|
| §14.1 | 控制对象属性的**可枚举性、可删除性、可配置性** |
| §14.2 | 控制对象的**可扩展性**，创建 "sealed" 和 "frozen" 对象 |
| §14.3 | **查询和设置对象的原型** |
| §14.4 | 用**知名 Symbol** 微调你的类型的行为 |
| §14.5 | 用**模板标签函数**创建 DSL（领域特定语言） |
| §14.6 | 用 **reflect 方法**探查对象 |
| §14.7 | 用 **Proxy** 控制对象行为 |

#### 14.1 Property Attributes（p398）

JS 对象的属性有名字和值，但**每个属性还关联着三个属性特性（attributes）**，它们规定该属性如何表现、你能对它做什么：

| 特性 | 含义 |
|---|---|
| **`writable`** | 属性的**值是否可以改变** |
| **`enumerable`** | 该属性**是否被 `for/in` 循环和 `Object.keys()` 方法枚举** |
| **`configurable`** | 该属性**是否可以被删除**，以及**该属性的特性是否可以被改变** |

> [!note] 默认值的对比
> **在对象字面量中定义的、或通过普通赋值给对象定义的属性，是 writable、enumerable 和 configurable 的。但 JS 标准库定义的许多属性不是。**

**这个 API 对库作者特别重要，因为：**
- 它让他们**能给原型对象添加方法，并让它们不可枚举，就像内置方法一样**；
- 它让他们**能"锁死"自己的对象，定义不能被改变或删除的属性**。

> [!abstract] 四个特性的模型
> 回顾 §6.10.6：**"数据属性（data properties）"有一个值，而"访问器属性（accessor properties）"则有 getter 和/或 setter 方法。**
> 就本节而言，**我们把访问器属性的 getter 和 setter 方法视为属性特性**；顺着这个逻辑，**我们甚至说数据属性的 value 也是一个特性**。
> ⇒ **可以说一个属性有一个名字和四个特性：**
> - **数据属性**：`value`、`writable`、`enumerable`、`configurable`
> - **访问器属性**：`get`、`set`、`enumerable`、`configurable` —— **没有 `value` 特性，也没有 `writable` 特性；它们的可写性由"有没有 setter"决定**

**属性描述符（property descriptor）**：查询和设置属性特性的 JS 方法用一个称为**属性描述符**的对象来表示那四个特性的集合。

- 描述符对象的属性名与它所描述的属性的特性同名。
- **数据属性的描述符**：`value`、`writable`、`enumerable`、`configurable`
- **访问器属性的描述符**：用 `get` 和 `set` 取代 `value` 和 `writable`
- **`writable`、`enumerable`、`configurable` 是布尔值；`get` 和 `set` 是函数值**

**查询：`Object.getOwnPropertyDescriptor()`**

```javascript
// Returns {value: 1, writable:true, enumerable:true, configurable:true}
Object.getOwnPropertyDescriptor({x: 1}, "x");
// Here is an object with a read-only accessor property
const random = {
    get octet() { return Math.floor(Math.random()*256); },
};
// Returns { get: /*func*/, set:undefined, enumerable:true, configurable:true}
Object.getOwnPropertyDescriptor(random, "octet");
// Returns undefined for inherited properties and properties that don't exist.
Object.getOwnPropertyDescriptor({}, "x")        // => undefined; no such prop
Object.getOwnPropertyDescriptor({}, "toString") // => undefined; inherited
```

> [!warning] 只对自有属性有效
> **顾名思义，`Object.getOwnPropertyDescriptor()` 只对自有属性（own properties）有效。** **要查询继承属性的特性，必须显式遍历原型链**（见 §14.3 的 `Object.getPrototypeOf()`；另见 §14.6 中类似的 `Reflect.getOwnPropertyDescriptor()`）。

**设置：`Object.defineProperty(obj, name, descriptor)`**

```javascript
let o = {};  // Start with no properties at all
// Add a non-enumerable data property x with value 1.
Object.defineProperty(o, "x", {
    value: 1,
    writable: true,
    enumerable: false,
    configurable: true
});
// Check that the property is there but is non-enumerable
o.x            // => 1
Object.keys(o) // => []
// Now modify the property x so that it is read-only
Object.defineProperty(o, "x", { writable: false });
// Try to change the value of the property
o.x = 2;      // Fails silently or throws TypeError in strict mode
o.x           // => 1
// The property is still configurable, so we can change its value like this:
Object.defineProperty(o, "x", { value: 2 });
o.x           // => 2
// Now change x from a data property to an accessor property
Object.defineProperty(o, "x", { get: function() { return 0; } });
o.x           // => 0
```

> [!abstract] 描述符可以只写部分特性 —— 但语义不同
> **传给 `Object.defineProperty()` 的属性描述符不必包含全部四个特性：**
> - **若你在创建新属性** ⇒ **被省略的特性取 `false` 或 `undefined`**；
> - **若你在修改已有属性** ⇒ **你省略的那些特性就保持原样不变。**
>
> **注意：此方法改变一个已有的自有属性或创建一个新的自有属性，但它不会改变一个继承来的属性。**（另见 §14.6 中非常相似的 `Reflect.defineProperty()`。）

**批量：`Object.defineProperties(obj, nameToDescriptorMap)`**

```javascript
let p = Object.defineProperties({}, {
    x: { value: 1, writable: true, enumerable: true, configurable: true },
    y: { value: 1, writable: true, enumerable: true, configurable: true },
    r: {
        get() { return Math.sqrt(this.x*this.x + this.y*this.y); },
        enumerable: true,
        configurable: true
    }
});
p.r  // => Math.SQRT2
```

> [!tip] 两个有用的事实
> 1. **`Object.defineProperties()`（以及 `Object.defineProperty()`）返回被修改的那个对象** —— 所以可以链式/嵌套使用。
> 2. **`Object.create()`（§6.2 引入）的第一个实参是新对象的原型对象；它还接受可选的第二个实参，与 `Object.defineProperties()` 的第二个实参相同** ⇒ **传一组属性描述符，它们会被用来给新创建的对象添加属性。**
>    ```javascript
>    // Create a sealed object with a frozen prototype and a non-enumerable property
>    let o = Object.seal(Object.create(Object.freeze({x: 1}),
>                                      {y: {value: 2, writable: true}}));
>    ```

> [!warning] 违反规则会抛 `TypeError`（完整规则清单）
> `Object.defineProperty()` / `Object.defineProperties()` **在尝试创建或修改属性不被允许时抛出 `TypeError`**。除了"给不可扩展（§14.2）对象添加新属性"外，其他原因都与特性本身有关。**规则并不完全直白**（例如：**若一个属性是 configurable 的，即使它 nonwritable，也可以改它的值**；**即使一个属性是 nonconfigurable 的，也可以把它从 writable 改成 nonwritable**）。完整规则：
>
> 1. **若一个对象不可扩展** ⇒ **可以编辑它已有的自有属性，但不能给它添加新属性。**
> 2. **若一个属性不是 configurable** ⇒ **不能改变它的 `configurable` 或 `enumerable` 特性。**
> 3. **若一个访问器属性不是 configurable** ⇒ **不能改变它的 getter 或 setter 方法，也不能把它改成数据属性。**
> 4. **若一个数据属性不是 configurable** ⇒ **不能把它改成访问器属性。**
> 5. **若一个数据属性不是 configurable** ⇒ **不能把它的 `writable` 从 `false` 改成 `true`，但可以从 `true` 改成 `false`。**
> 6. **若一个数据属性既不是 configurable 也不是 writable** ⇒ **不能改变它的值。但可以改变一个"configurable 但 nonwritable"的属性的值**（因为那等价于：先把它改成 writable，改值，再改回 nonwritable）。

**Example 14-1. Copying properties and their attributes from one object to another**

> [!note] 为什么需要它
> §6.7 描述的 **`Object.assign()`** 把一个或多个源对象的属性值复制进目标对象。**但它只复制可枚举属性，且只复制属性值，不复制属性特性。** 这通常正是我们想要的，**但这也意味着：若某个源对象有一个访问器属性，被复制到目标对象的是"getter 函数返回的值"，而不是 getter 函数本身。**

```javascript
/*
 * Define a new Object.assignDescriptors() function that works like
 * Object.assign() except that it copies property descriptors from
 * source objects into the target object instead of just copying
 * property values. This function copies all own properties, both
 * enumerable and non-enumerable. And because it copies descriptors,
 * it copies getter functions from source objects and overwrites setter
 * functions in the target object rather than invoking those getters and
 * setters.
 *
 * Object.assignDescriptors() propagates any TypeErrors thrown by
 * Object.defineProperty(). This can occur if the target object is sealed
 * or frozen or if any of the source properties try to change an existing
 * non-configurable property on the target object.
 *
 * Note that the assignDescriptors property is added to Object with
 * Object.defineProperty() so that the new function can be created as
 * a non-enumerable property like Object.assign().
 */
Object.defineProperty(Object, "assignDescriptors", {
    // Match the attributes of Object.assign()
    writable: true,
    enumerable: false,
    configurable: true,
    // The function that is the value of the assignDescriptors property.
    value: function(target, ...sources) {
        for(let source of sources) {
            for(let name of Object.getOwnPropertyNames(source)) {
                let desc = Object.getOwnPropertyDescriptor(source, name);
                Object.defineProperty(target, name, desc);
            }
            for(let symbol of Object.getOwnPropertySymbols(source)) {
                let desc = Object.getOwnPropertyDescriptor(source, symbol);
                Object.defineProperty(target, symbol, desc);
            }
        }
        return target;
    }
});
let o = {c: 1, get count() {return this.c++;}}; // Define object with getter
let p = Object.assign({}, o);                   // Copy the property values
let q = Object.assignDescriptors({}, o);        // Copy the property descriptors
p.count   // => 1: This is now just a data property so
p.count   // => 1: ...the counter does not increment.
q.count   // => 2: Incremented once when we copied it the first time,
q.count   // => 3: ...but we copied the getter method so it increments.
```

> [!tip] 三个实现细节
> 1. **复制全部自有属性（可枚举和不可枚举都要）** ⇒ 用 **`Object.getOwnPropertyNames()`** 拿字符串键，用 **`Object.getOwnPropertySymbols()`** 拿 Symbol 键。
> 2. **新函数本身用 `Object.defineProperty()` 挂到 `Object` 上** ⇒ 目的：让它成为**像 `Object.assign()` 那样的不可枚举属性**。
> 3. 语义差异的核心：**`assign` 调用 getter 拿到值再复制；`assignDescriptors` 复制 getter 函数本身** ⇒ 上例中 `p.count` 不再自增，而 `q.count` 会自增。

#### 14.2 Object Extensibility（p402）

对象的 **extensible（可扩展）特性**规定**能否给该对象添加新属性**。**普通 JS 对象默认是可扩展的**，但可以用本节的函数改变这一点。

| 函数 | 作用 |
|---|---|
| **`Object.isExtensible(o)`** | 判断对象是否可扩展 |
| **`Object.preventExtensions(o)`** | 使对象变为不可扩展 |
| **`Object.seal(o)`** | 同 `preventExtensions()`，**并且**使该对象的**所有自有属性变为 nonconfigurable** |
| **`Object.isSealed(o)`** | 判断对象是否被 sealed |
| **`Object.freeze(o)`** | 更进一步：使对象**不可扩展** + 属性 **nonconfigurable** + **所有自有数据属性变为只读** |
| **`Object.isFrozen(o)`** | 判断对象是否被 frozen |

> [!warning] `preventExtensions()` 的三条注意
> 1. 一旦把对象变为不可扩展，**任何添加新属性的尝试在严格模式下抛 `TypeError`，在非严格模式下静默失败且无错误**；此外，**试图改变一个不可扩展对象的原型（§14.3）总是会抛 `TypeError`。**
> 2. **一旦把对象变为不可扩展，没有任何办法再让它变回可扩展。**
> 3. **`Object.preventExtensions()` 只影响该对象本身的可扩展性** —— **若给一个不可扩展对象的原型添加了新属性，那个不可扩展对象会继承这些新属性。**

> [!note] `seal` 与 `freeze` 的差别
> - **`Object.seal()`**：**不能添加新属性，已有属性不能被删除或配置**；**但已有的、writable 的属性仍然可以被设置**。**没有办法 unseal 一个 sealed 对象。**
> - **`Object.freeze()`**：锁定得更紧 —— **除上述外，还使该对象所有自有数据属性变为只读。**（**若该对象有带 setter 方法的访问器属性，这些不受影响，仍可通过给属性赋值来调用它们。**）

> [!warning] 只影响被传入的那个对象
> **`Object.seal()` 和 `Object.freeze()` 只影响传给它们的那个对象：它们对该对象的原型没有任何影响。** **若你想彻底锁死一个对象，可能还需要密封或冻结原型链上的对象。**
> 另外：**`Object.preventExtensions()`、`Object.seal()` 和 `Object.freeze()` 都返回它们所接收的那个对象** ⇒ 可用于嵌套函数调用（见上例）。
>
> **实践提示**：若你在写一个**把对象传给用户所写回调函数**的 JS 库，**可以对那些对象用 `Object.freeze()` 来防止用户代码修改它们**。这**容易且方便，但有取舍** —— **例如冻结对象会干扰常见的 JS 测试策略**。

（另见 §14.6 中类似的 `Reflect.isExtensible()` 和 `Reflect.preventExtensions()`。）

#### 14.3 The prototype Attribute（p403）

对象的 **prototype 特性**指定**它从哪个对象继承属性**（回顾 §6.2.3 和 §6.3.2）。这个特性如此重要，以至于我们通常**只说"o 的原型"，而不是"o 的原型特性"**。

> [!warning] 别混淆 `prototype` 的两种含义
> **记住：当 `prototype` 以代码字体出现时，它指的是一个普通的对象属性，而不是原型特性。** 第 9 章解释过：**构造器函数的 `prototype` 属性，指定了用该构造器创建的那些对象的原型特性。**

**原型特性在对象创建时被设定：**

| 创建方式 | 原型 |
|---|---|
| 对象字面量 | **`Object.prototype`** |
| `new` | **其构造器函数的 `prototype` 属性的值** |
| `Object.create()` | **该函数的第一个实参**（可以是 `null`） |

**查询：`Object.getPrototypeOf()`**

```javascript
Object.getPrototypeOf({})      // => Object.prototype
Object.getPrototypeOf([])      // => Array.prototype
Object.getPrototypeOf(()=>{})  // => Function.prototype
```

**判断原型链关系：`isPrototypeOf()`**

```javascript
let p = {x: 1};                   // Define a prototype object.
let o = Object.create(p);         // Create an object with that prototype.
p.isPrototypeOf(o)                // => true: o inherits from p
Object.prototype.isPrototypeOf(p) // => true: p inherits from Object.prototype
Object.prototype.isPrototypeOf(o) // => true: o does too
```

> [!note] **`isPrototypeOf()` 执行的功能类似于 `instanceof` 运算符**（见 §4.9.4）。

**修改：`Object.setPrototypeOf()`**

```javascript
let o = {x: 1};
let p = {y: 2};
Object.setPrototypeOf(o, p); // Set the prototype of o to p
o.y      // => 2: o now inherits the property y
let a = [1, 2, 3];
Object.setPrototypeOf(a, p); // Set the prototype of array a to p
a.join   // => undefined: a no longer has a join() method
```

> [!warning] 通常永远不需要用 `Object.setPrototypeOf()` —— 性能杀手
> **JS 实现可能会基于"对象的原型是固定不变的"这一假设做出激进的优化。这意味着：如果你曾经调用过 `Object.setPrototypeOf()`，那么任何使用了那些被改动过的对象的代码，都可能比正常情况下运行得慢得多。**

**`__proto__`（已废弃但被标准化）：**

- 一些**早期的浏览器 JS 实现**通过 **`__proto__`** 属性（首尾各两个下划线）暴露对象的原型特性。**这早已被废弃**，但**网上已有足够多的代码依赖 `__proto__`**，以至于 **ECMAScript 标准强制要求所有在浏览器中运行的 JS 实现都提供它**。（**Node 也支持它**，尽管标准并不要求 Node 这样做。）
- **在现代 JS 中，`__proto__` 是可读且可写的**，你可以（**尽管不应该**）用它作为 `Object.getPrototypeOf()` 和 `Object.setPrototypeOf()` 的替代。

> [!tip] `__proto__` 的一个有意思的用法：在对象字面量中定义原型
> ```javascript
> let p = {z: 3};
> let o = {
>     x: 1,
>     y: 2,
>     __proto__: p
> };
> o.z  // => 3: o inherits from p
> ```

（另见 §14.6 中类似的 `Reflect.getPrototypeOf()` 和 `Reflect.setPrototypeOf()`。）

#### 14.4 Well-Known Symbols（p405）

**`Symbol` 类型在 ES6 中被加入 JS，这样做的主要原因之一就是为了能安全地给语言添加扩展，而不破坏已在网上部署的代码的兼容性。** 第 12 章见过一个例子：**可以通过实现一个"名字"是 Symbol `Symbol.iterator` 的方法，让一个类变得可迭代。**

> [!abstract] 什么是"知名 Symbol（well-known Symbols）"
> `Symbol.iterator` 是"知名 Symbol"最著名的例子。**这些是一组 Symbol 值，作为 `Symbol()` 工厂函数的属性存储，用来允许 JS 代码控制对象和类的某些底层行为。**

##### 14.4.1 Symbol.iterator and Symbol.asyncIterator（p405）

`Symbol.iterator` 和 `Symbol.asyncIterator` 这两个 Symbol **允许对象或类使自己变得可迭代或异步可迭代**。它们**分别在第 12 章和 §13.4.2 中有详细讲解**，这里**仅为完整性而再次提及**。

##### 14.4.2 Symbol.hasInstance（p406）

> [!note] 回顾 §4.9.4
> 我们说过：**`instanceof` 的右侧必须是构造器函数**，**表达式 `o instanceof f` 是通过"在 `o` 的原型链中查找值 `f.prototype`"来求值的**。
> **这仍然成立，但在 ES6 及以后，`Symbol.hasInstance` 提供了另一种途径。**

**新规则：**
- **若 `instanceof` 的右侧是任何带有 `[Symbol.hasInstance]` 方法的对象**，那么**该方法以左侧的值为实参被调用**，且**该方法的返回值（转换为布尔值）成为 `instanceof` 运算符的值**。
- **当然，若右侧的值没有 `[Symbol.hasInstance]` 方法但是一个函数**，那么 `instanceof` 运算符就**按它通常的方式运作**。

```javascript
// Define an object as a "type" we can use with instanceof
let uint8 = {
    [Symbol.hasInstance](x) {
        return Number.isInteger(x) && x >= 0 && x <= 255;
    }
};
128 instanceof uint8     // => true
256 instanceof uint8     // => false: too big
Math.PI instanceof uint8 // => false: not an integer
```

> [!warning] 作者的评价
> **`Symbol.hasInstance` 意味着我们可以用 `instanceof` 运算符配合适当定义的"伪类型（pseudotype）"对象来做通用类型检查。**
> 但 Flanagan 提醒：**这个例子很巧妙但令人困惑，因为它在通常期待类的地方使用了一个非类对象。写一个 `isUint8()` 函数同样容易，而且对你的代码的读者来说更清晰。**

##### 14.4.3 Symbol.toStringTag（p406）

调用一个基本 JS 对象的 `toString()` 方法，得到字符串 `"[object Object]"`：

```javascript
{}.toString()  // => "[object Object]"
```

**但把同一个 `Object.prototype.toString()` 函数作为内置类型实例的方法来调用，会得到一些有意思的结果：**

```javascript
Object.prototype.toString.call([])     // => "[object Array]"
Object.prototype.toString.call(/./)    // => "[object RegExp]"
Object.prototype.toString.call(()=>{}) // => "[object Function]"
Object.prototype.toString.call("")     // => "[object String]"
Object.prototype.toString.call(0)      // => "[object Number]"
Object.prototype.toString.call(false)  // => "[object Boolean]"
```

> [!tip] `classof()` —— 比 `typeof` 更有用
> **可以用这个 `Object.prototype.toString().call()` 技术配合任何 JS 值，来获取一个对象的"类特性（class attribute）"，其中包含用其他方式得不到的类型信息。**
> 下面这个 `classof()` 函数**可以说比 `typeof` 运算符更有用** —— **`typeof` 不区分对象的类型**：
> ```javascript
> function classof(o) {
>     return Object.prototype.toString.call(o).slice(8,-1);
> }
> classof(null)       // => "Null"
> classof(undefined)  // => "Undefined"
> classof(1)          // => "Number"
> classof(10n**100n)  // => "BigInt"
> classof("")         // => "String"
> classof(false)      // => "Boolean"
> classof(Symbol())   // => "Symbol"
> classof({})         // => "Object"
> classof([])         // => "Array"
> classof(/./)        // => "RegExp"
> classof(()=>{})     // => "Function"
> classof(new Map())  // => "Map"
> classof(new Set())  // => "Set"
> classof(new Date()) // => "Date"
> ```
> （`slice(8,-1)` 剥掉 `"[object "` 前缀和 `"]"` 后缀。）

> [!note] ES6 带来的改变
> **在 ES6 之前，`Object.prototype.toString()` 方法的这种特殊行为只适用于内置类型的实例**；**若你对一个自己定义的类的实例调用这个 `classof()` 函数，它只会返回 `"Object"`。**
> **但在 ES6 中，`Object.prototype.toString()` 会在它的实参上查找一个名为 `Symbol.toStringTag` 的符号属性，若该属性存在，它就在输出中使用该属性的值。**
> ```javascript
> class Range {
>     get [Symbol.toStringTag]() { return "Range"; }
>     // the rest of this class is omitted here
> }
> let r = new Range(1, 10);
> Object.prototype.toString.call(r)   // => "[object Range]"
> classof(r)                          // => "Range"
> ```

##### 14.4.4 Symbol.species（p407）

> [!note] 背景
> **在 ES6 之前，JS 没有提供任何真正的方式来创建像 `Array` 这样的内置类的健壮子类。但在 ES6 中，你可以简单地用 `class` 和 `extends` 关键字扩展任何内置类。** §9.5.2 用下面这个 `Array` 的简单子类做了演示：
> ```javascript
> // A trivial Array subclass that adds getters for the first and last elements.
> class EZArray extends Array {
>     get first() { return this[0]; }
>     get last() { return this[this.length-1]; }
> }
> let e = new EZArray(1,2,3);
> let f = e.map(x => x * x);
> e.last  // => 3: the last element of EZArray e
> f.last  // => 9: f is also an EZArray with a last property
> ```

**问题**：`Array` 定义了 **`concat()`、`filter()`、`map()`、`slice()`、`splice()`** 这五个**返回数组**的方法。**当我们创建像 `EZArray` 这样继承这些方法的数组子类时，被继承的方法应该返回 `Array` 的实例还是 `EZArray` 的实例？** 两种选择都有好的理由，**但 ES6 规范说（默认情况下）这五个返回数组的方法将返回子类的实例。**

> [!abstract] 机制三步
> 1. **在 ES6 及以后，`Array()` 构造器有一个名为 `Symbol.species` 的符号属性。**
>    （**注意：这个 Symbol 被用作构造器函数的一个属性的名字。而这里描述的其他大多数知名 Symbol 是被用作原型对象的方法的名字。**）
> 2. **当我们用 `extends` 创建子类时，生成的子类构造器会从超类构造器继承属性。**（**这是"正常那种继承"之外的额外一种** —— 正常继承指子类的实例继承超类的方法。）⇒ **这意味着 `Array` 的每个子类的构造器也都继承了一个名为 `Symbol.species` 的属性。**（**或者子类可以自己定义一个同名属性**，如果它想的话。）
> 3. **`map()` 和 `slice()` 这类创建并返回新数组的方法，在 ES6 及以后被稍微调整过：它们不再只是创建一个常规 `Array`，而是（效果上）调用 `new this.constructor[Symbol.species]()` 来创建新数组。**

> [!question] 关键细节：为什么默认是"子类自己"？
> 假设 `Array[Symbol.species]` 只是一个普通的数据属性，定义成：
> ```javascript
> Array[Symbol.species] = Array;
> ```
> 那么**子类构造器就会把 `Array()` 构造器继承为它们的 "species"**，**对数组子类调用 `map()` 就会返回超类的实例而不是子类的实例**。
> **但 ES6 的实际行为并非如此。原因是：`Array[Symbol.species]` 是一个只读的访问器属性，其 getter 函数只是返回 `this`。子类构造器继承了这个 getter 函数** ⇒ **默认情况下，每个子类构造器都是它自己的 "species"。**

**如何覆盖默认行为：** 想让 `EZArray` 的返回数组的方法返回常规 `Array` 对象 ⇒ 只需把 `EZArray[Symbol.species]` 设为 `Array`。**但由于继承来的属性是一个只读访问器，不能只用赋值运算符设置** ⇒ 可用 `defineProperty()`：

```javascript
EZArray[Symbol.species] = Array; // Attempt to set a read-only property fails
// Instead we can use defineProperty():
Object.defineProperty(EZArray, Symbol.species, {value: Array});
```

> [!tip] 最简单的选项：在创建子类时就显式定义自己的 `Symbol.species` getter
> ```javascript
> class EZArray extends Array {
>     static get [Symbol.species]() { return Array; }
>     get first() { return this[0]; }
>     get last() { return this[this.length-1]; }
> }
> let e = new EZArray(1,2,3);
> let f = e.map(x => x - 1);
> e.last  // => 3
> f.last  // => undefined: f is a regular array with no last getter
> ```

> [!note] `Symbol.species` 的其他用武之地
> 创建有用的 `Array` 子类是引入 `Symbol.species` 的主要用例，但**它不是这个知名 Symbol 唯一被使用的地方**：
> - **定型数组（Typed Array）类以与 `Array` 类相同的方式使用这个 Symbol。**
> - **`ArrayBuffer` 的 `slice()` 方法会查看 `this.constructor` 的 `Symbol.species` 属性**，而不是单纯地创建一个新的 `ArrayBuffer`。
> - **`Promise` 的 `then()` 等返回新 `Promise` 对象的方法，也通过这个 species 协议创建对象。**
> - **如果你自己在子类化 `Map`（举例）并定义返回新 `Map` 对象的方法，你可能也想自己使用 `Symbol.species`**，以便你子类的子类也能受益。

##### 14.4.5 Symbol.isConcatSpreadable（p409）

`Array` 的 `concat()` 方法**是上一节描述的使用 `Symbol.species` 来决定返回数组用哪个构造器的方法之一。但 `concat()` 还额外使用 `Symbol.isConcatSpreadable`。**

> [!note] 回顾 §7.8.3
> **`concat()` 对 `this` 值和数组参数的处理，与对非数组参数的处理不同：**
> - **非数组参数：直接追加到新数组上。**
> - **`this` 数组和任何数组参数：被"展平 / spread"**，即**拼接的是数组的元素，而不是数组参数本身。**

**演化：**
- **ES6 之前：`concat()` 只用 `Array.isArray()` 来判断一个值是否应被当作数组。**
- **ES6 及以后：算法略有改变 —— 如果传给 `concat()` 的参数（或 `this` 值）是一个对象，且拥有一个符号名 `Symbol.isConcatSpreadable` 的属性，那么就用该属性的布尔值来决定是否"展开"该参数。如果该属性不存在，则像旧版本语言一样使用 `Array.isArray()`。**

> [!abstract] 两种使用场景
> 1. **你创建了一个类数组（array-like，见 §7.9）对象，并希望它在被传给 `concat()` 时表现得像真正的数组** ⇒ 直接给对象加上这个符号属性：
> ```javascript
> let arraylike = {
>     length: 1,
>     0: 1,
>     [Symbol.isConcatSpreadable]: true
> };
> [].concat(arraylike)  // => [1]: (would be **1** if not spread)
> ```
> 2. **数组子类默认是可展开的**，所以如果你定义的数组子类**不想**在配合 `concat()` 使用时表现得像数组 ⇒ 可以给子类加一个 getter：
> ```javascript
> class NonSpreadableArray extends Array {
>     get [Symbol.isConcatSpreadable]() { return false; }
> }
> let a = new NonSpreadableArray(1,2,3);
> [].concat(a).length // => 1; (would be 3 elements long if a was spread)
> ```

> [!warning] 原书脚注（p410）：V8 引擎的一个 bug 意味着上面这段代码在 Node 13 中不能正确工作
> 语料原文：`1 A bug in the V8 JavaScript engine means that this code does not work correctly in Node 13.`
> 复习时留意：**这是引擎实现层面的历史 bug，不是规范行为**；现代 V8 / Node 已修复。

##### 14.4.6 Pattern-Matching Symbols（p410）

> [!note] 出发点
> **§11.3.2 记录了使用 `RegExp` 参数执行模式匹配操作的 String 方法。在 ES6 及以后，这些方法被泛化为：既可以用 `RegExp` 对象，也可以用任何通过符号名属性定义模式匹配行为的对象。**
> **对于字符串方法 `match()`、`matchAll()`、`search()`、`replace()`、`split()` 中的每一个，都有一个对应的知名 Symbol：`Symbol.match`、`Symbol.search` 等等。**

**为什么需要它：** **`RegExp` 是一种通用且非常强大的描述文本模式的方式，但它可能很复杂，并且不太适合"模糊匹配"。有了泛化后的字符串方法，你可以用知名 Symbol 方法提供自定义匹配，从而定义你自己的模式类。**
例如：
- **用 `Intl.Collator`（§11.7.3）做字符串比较，从而在匹配时忽略重音。**
- **基于 Soundex 算法定义模式类，按单词大致的发音去匹配。**
- **按给定的 Levenshtein 距离做宽松匹配。**

> [!abstract] 调用重定向规则
> 一般来说，当你在某个模式对象上调用这五个 String 方法之一时：
> ```javascript
> string.method(pattern, arg)
> ```
> 该调用会**转变为对你的模式对象上一个符号名方法的调用**：
> ```javascript
> pattern[symbol](string, arg)
> ```
> 即：**`String.prototype.match` → `pattern[Symbol.match]`；`search` → `Symbol.search`；`replace` → `Symbol.replace`；`split` → `Symbol.split`；`matchAll` → `Symbol.matchAll`。**

**示例：`Glob` 模式类（文件系统风格的 `*` 与 `?` 通配符，这种风格可追溯到 Unix 早期，这类模式常被称为 glob）**

```javascript
class Glob {
    constructor(glob) {
        this.glob = glob;
        // We implement glob matching using RegExp internally.
        // ? matches any one character except /, and * matches zero or more
        // of those characters. We use capturing groups around each.
        let regexpText = glob.replace("?", "([^/])").replace("*", "([^/]*)");
        // We use the u flag to get Unicode-aware matching.
        // Globs are intended to match entire strings, so we use the ^ and $
        // anchors and do not implement search() or matchAll() since they
        // are not useful with patterns like this.
        this.regexp = new RegExp(`^${regexpText}$`, "u");
    }
    toString() { return this.glob; }
    [Symbol.search](s) { return s.search(this.regexp); }
    [Symbol.match](s)  { return s.match(this.regexp); }
    [Symbol.replace](s, replacement) {
        return s.replace(this.regexp, replacement);
    }
}
let pattern = new Glob("docs/*.txt");
"docs/js.txt".search(pattern)   // => 0: matches at character 0
"docs/js.htm".search(pattern)   // => -1: does not match
let match = "docs/js.txt".match(pattern);
match[0]     // => "docs/js.txt"
match[1]     // => "js"
match.index  // => 0
"docs/js.txt".replace(pattern, "web/$1.htm")  // => "web/js.htm"
```

> [!tip] 设计要点
> - **内部仍然借力 `RegExp`**：`?` → `([^/])`，`*` → `([^/]*)`，**每个通配符都加了捕获组**，于是 `match[1]` 能拿到 `js`。
> - **用 `u` 标志**获得 Unicode 感知匹配。
> - **Glob 意图匹配"整个字符串"**，所以用 `^` 和 `$` 锚定；**因此没有实现 `search()`（书中注释说未实现，但示例中确实给出了 `[Symbol.search]`）或 `matchAll()`，因为它们对这类模式没什么用。**
> - ⚠️ **原书注释与代码存在轻微不一致**：注释写"do not implement search() or matchAll()"，但类里确实定义了 `[Symbol.search]` 且示例用它返回了 `0` / `-1`。**此处如实标注，复习时以代码与示例输出为准。**

> [!info] 建议复习原书图表：第 411 页 - `Glob` 类示例
> 核心结论：**只要给自定义对象挂上 `[Symbol.match]` / `[Symbol.search]` / `[Symbol.replace]` / `[Symbol.split]` / `[Symbol.matchAll]`，它就能直接被 `String` 的五大模式匹配方法消费**，从而把"模式"从 `RegExp` 泛化成任意 DSL。

##### 14.4.7 Symbol.toPrimitive（p412）

> [!note] 回顾 §3.9.3：JS 有三种略有不同的"对象 → 原始值"转换算法
> 粗略地说：
> - **期望/偏好字符串值的转换**：先调用对象的 `toString()`，若 `toString()` 未定义或未返回原始值，则回退到 `valueOf()`。
> - **期望/偏好数字值的转换**：先尝试 `valueOf()`，若未定义或未返回原始值，则回退到 `toString()`。
> - **无偏好的情况**：**让类自己决定如何转换。`Date` 对象先用 `toString()` 转换，其他所有类型先尝试 `valueOf()`。**

**ES6 的 `Symbol.toPrimitive` 允许你覆盖这个默认的对象到原始值的行为，并让你完全掌控自己类的实例如何被转换为原始值。**

> [!abstract] 做法与参数协议
> **定义一个以该符号名为名的方法。该方法必须返回一个以某种方式表示该对象的原始值。你定义的方法会被用一个字符串参数调用，该参数告诉你 JS 正在对你的对象做什么类型的转换：**
>
> | 参数值 | 含义 | 触发场景举例 |
> |---|---|---|
> | `"string"` | JS 在**期望或偏好（但不强制）字符串**的上下文中做转换 | **把对象插值进模板字面量** |
> | `"number"` | JS 在**期望或偏好（但不强制）数字值**的上下文中做转换 | **把对象用于 `<` 或 `>` 运算符，或 `-`、`*` 等算术运算符** |
> | `"default"` | JS 在**数字或字符串值都可以**的上下文中转换对象 | **`+`、`==`、`!=` 运算符** |
>
> **许多类可以忽略这个参数，在全部情况下都返回同一个原始值。**
> **但如果你希望你的类的实例可以用 `<` 和 `>` 比较和排序，那就是定义一个 `[Symbol.toPrimitive]` 方法的好理由。**

##### 14.4.8 Symbol.unscopables（p412）

> [!note] 出身：为已废弃的 `with` 语句的兼容性问题打的补丁
> **`with` 语句接受一个对象，并执行其语句体，就好像它处于一个把该对象的属性当作变量的作用域中。当新的方法被添加到 `Array` 类时，这造成了兼容性问题，并破坏了一些既有代码。`Symbol.unscopables` 就是它的产物。**

**ES6 及以后，`with` 语句被略微修改：当与对象 `o` 一起使用时，`with` 语句会计算 `Object.keys(o[Symbol.unscopables]||{})`，并在创建用于执行其语句体的模拟作用域时忽略名字出现在这个结果数组中的属性。**

**ES6 用它来给 `Array.prototype` 添加新方法，同时不破坏 web 上既有的代码。** ⇒ 这意味着你**可以通过求值下面这行代码，拿到"最新的 Array 方法"列表**：

```javascript
let newArrayMethods = Object.keys(Array.prototype[Symbol.unscopables]);
```

> [!warning] 实用提示
> `with` 已废弃且在严格模式下禁用，**`Symbol.unscopables` 在真实代码中几乎用不到**；记住它只需记住一句话：**"它列出了那些被 `with` 作用域屏蔽掉的 `Array.prototype` 新方法名"**。

#### 14.5 Template Tags（p413）

> [!note] 起点（§3.3.4）
> **反引号中的字符串被称为"模板字面量"（template literal）。当一个值为函数的表达式后面跟着一个模板字面量时，它变成一个函数调用，我们称之为"带标签的模板字面量"（tagged template literal）。**
> **为带标签的模板字面量定义新的标签函数可以被认为是元编程**，因为**带标签的模板常被用来定义 DSL（领域特定语言），而定义一个新的标签函数就像给 JavaScript 添加新语法一样。**

**生态实例：**
- **GraphQL 查询语言用 `gql\`\`` 标签函数**让查询可以嵌入 JavaScript 代码。
- **Emotion 库用 `css\`\`` 标签函数**让 CSS 样式可以嵌入 JavaScript。

> [!abstract] 标签函数的调用协议
> **标签函数本身没有任何特殊之处：它们就是普通的 JavaScript 函数，定义它们不需要特殊语法。当一个函数表达式后面跟着一个模板字面量时，该函数被调用。第一个参数是一个字符串数组，其后跟着零个或多个额外参数，这些额外参数可以是任意类型的值。**
>
> **参数个数取决于插入模板字面量的值的个数：**
>
> | 模板字面量中的插值个数 n | 实参总数 | 第一个实参 | 其余实参 |
> |---|---|---|---|
> | 0（常量字符串） | **1** | 长度为 1 的字符串数组 | 无 |
> | 1 | **2** | 长度为 2 的字符串数组（左文本、右文本，任一可为空串） | 1 个插值 |
> | 2 | **3** | 长度为 3 的字符串数组（值 1 左边、两值之间、值 2 右边，都可为空） | 2 个插值 |
> | n（一般情况） | **n+1** | **长度为 n+1 的字符串数组** | **n 个插值，按其在模板字面量中出现的顺序** |

> [!tip] 一个易被忽略的关键点
> **模板字面量的值永远是字符串。但带标签的模板字面量的值是标签函数返回的任何值。** 它**可以**是字符串；**但当标签函数被用来实现 DSL 时，返回值通常是一个非字符串的数据结构 —— 即该字符串的某种"已解析"表示。**

##### 14.5.1 `html\`\`` —— 返回字符串的标签函数（p414）

**用途：当你想安全地把值插值进一段 HTML 字符串时很有用。该标签在每个值被用于构建最终字符串之前，对它执行 HTML 转义。**

```javascript
function html(strings, ...values) {
    // Convert each value to a string and escape special HTML characters
    let escaped = values.map(v => String(v)
                                  .replace("&", "&amp;")
                                  .replace("<", "&lt;")
                                  .replace(">", "&gt;")
                                  .replace('"', "&quot;")
                                  .replace("'", "&#39;"));
    // Return the concatenated strings and escaped values
    let result = strings[0];
    for(let i = 0; i < escaped.length; i++) {
        result += escaped[i] + strings[i+1];
    }
    return result;
}
let operator = "<";
html`<b>x ${operator} y</b>`             // => "<b>x &lt; y</b>"
let kind = "game", name = "D&D";
html`<div class="${kind}">${name}</div>` // =>'<div class="game">D&amp;D</div>'
```

> [!warning] 原书代码的真实行为（复习易错点）
> 上例中的 `.replace()` **只替换第一个匹配项**（用的是字符串而非正则 + `g` 标志）。**原书注释与输出把它们当作"全部替换"来展示**（如 `"D&D"` → `"D&amp;D"` 恰好只有一个 `&`，所以示例自洽；但 `"a<b<c"` 只会转义第一个 `<`）。
> **如实标注：这是示例代码的简化，不是 `String.prototype.replace` 的语义错误。生产环境应使用 `replace(/&/g, ...)` 或现成的转义库。**

##### 14.5.2 `glob\`\`` —— 返回"已解析表示"的标签函数（p414）

**回想 §14.4.6 中定义的 `Glob` 模式类。由于 `Glob()` 构造器接受单个字符串参数，我们可以定义一个标签函数来创建新的 `Glob` 对象：**

```javascript
function glob(strings, ...values) {
    // Assemble the strings and values into a single string
    let s = strings[0];
    for(let i = 0; i < values.length; i++) {
        s += values[i] + strings[i+1];
    }
    // Return a parsed representation of that string
    return new Glob(s);
}
let root = "/tmp";
let filePattern = glob`${root}/*.html`;  // A RegExp alternative
"/tmp/test.html".match(filePattern)[1]   // => "test"
```

> [!tip] 这一例子的价值
> **标签函数的返回值不是字符串，而是一个 `Glob` 对象（即"已解析的表示"）**，随后被当作 RegExp 替代品直接喂给 `String.prototype.match`。**这就是"给 JS 增加新字面量语法"的具体形态。**

##### 14.5.3 `String.raw\`\`` 与 `strings.raw`（p415）

> [!note] 回顾 §3.3.4
> **`String.raw\`\`` 标签函数返回一个字符串的"原始"形式，不解释任何反斜杠转义序列。**

**它的实现依赖标签函数调用的一个尚未讨论的特性：当标签函数被调用时，我们已看到它的第一个参数是一个字符串数组。但这个数组还有一个名为 `raw` 的属性，其值是另一个字符串数组，元素个数相同。**

> [!abstract] 两个数组的差异
> | 数组 | 内容 |
> |---|---|
> | **实参数组 `strings`（已 cooked）** | **其中的字符串的转义序列已被按通常方式解释** |
> | **`strings.raw`（原始）** | **其中的字符串的转义序列未被解释** |
>
> **这个晦涩的特性在你想要定义一个语法中使用反斜杠的 DSL 时很重要。**

**例子：** 如果我们想让 `glob\`\`` 标签函数支持对 **Windows 风格路径（用反斜杠而不是正斜杠）**做模式匹配，并且**不希望标签的使用者必须把每个反斜杠都写两遍** ⇒ 可以**重写该函数，用 `strings.raw[]` 代替 `strings[]`**。
**当然代价是：我们就不能再在自己的 glob 字面量里使用像 `\u` 这样的转义了。**

> [!info] 建议复习原书图表：第 415 页 - `String.raw` 与 `strings.raw`
> 核心结论：**标签函数第一参数同时携带"已解释"和"原始"两份字符串数组**，这让 DSL 可以自由选择是否把反斜杠当转义字符。

#### 14.6 The Reflect API（p415）

> [!abstract] 定位
> **`Reflect` 对象不是一个类；像 `Math` 对象一样，它的属性只是定义了一组相关的函数。这些在 ES6 中添加的函数，定义了一组用于"反观（reflecting upon）"对象及其属性的 API。**
> **这里几乎没有什么新功能：`Reflect` 对象定义了一组方便的函数，全部集中在单一命名空间中，它们模仿核心语言语法的行为，并复制了各种既有 `Object` 函数的功能。**

> [!tip] 为什么还要它？
> 1. **虽然 Reflect 函数不提供任何新特性，但它们把这些特性集中到了一个方便的 API 中。**
> 2. **更重要的是：`Reflect` 函数集合与我们在 §14.7 将学到的 `Proxy` 处理器方法集合一一对应。**

> [!note] Reflect API 函数全表
> | 函数 | 行为 |
> |---|---|
> | **`Reflect.apply(f, o, args)`** | **把函数 `f` 作为 `o` 的方法来调用**（**若 `o` 为 `null` 则作为无 `this` 值的函数来调用**），并把 `args` 数组中的值作为参数传入。**等价于 `f.apply(o, args)`。** |
> | **`Reflect.construct(c, args, newTarget)`** | **像使用了 `new` 关键字一样调用构造器 `c`**，并把数组 `args` 的元素作为参数传入。**若指定了可选的 `newTarget` 参数，它被用作构造器调用内部的 `new.target` 的值；若未指定，`new.target` 的值就是 `c`。** |
> | **`Reflect.defineProperty(o, name, descriptor)`** | **在对象 `o` 上定义属性**，用 `name`（字符串或 Symbol）作为属性名；`descriptor` 对象应定义 `value`（或 getter 和/或 setter）以及属性特性。**与 `Object.defineProperty()` 非常相似，但成功返回 `true`、失败返回 `false`**（**`Object.defineProperty()` 成功时返回 `o`、失败时抛 `TypeError`**）。 |
> | **`Reflect.deleteProperty(o, name)`** | **从对象 `o` 上删除指定字符串或符号名的属性**，**成功（或该属性本不存在）返回 `true`，无法删除返回 `false`**。**类似于写 `delete o[name]`。** |
> | **`Reflect.get(o, name, receiver)`** | **返回 `o` 上指定名（字符串或 Symbol）的属性的值。若该属性是带有 getter 的访问器，且指定了可选的 `receiver` 参数，则 getter 函数被作为 `receiver` 的方法调用，而不是作为 `o` 的方法。类似于求值 `o[name]`。** |
> | **`Reflect.getOwnPropertyDescriptor(o, name)`** | **返回一个描述 `o` 上名为 `name` 的属性的属性描述符对象，若该属性不存在则返回 `undefined`。与 `Object.getOwnPropertyDescriptor()` 几乎完全相同，只是 Reflect 版本要求第一个参数必须是对象，否则抛 `TypeError`。** |
> | **`Reflect.getPrototypeOf(o)`** | **返回对象 `o` 的原型，若对象没有原型则返回 `null`。若 `o` 是原始值而非对象则抛 `TypeError`。** 与 `Object.getPrototypeOf()` 几乎相同，**区别是后者只对 `null` 和 `undefined` 实参抛 `TypeError`，而其他原始值会被强制转换为其包装对象。** |
> | **`Reflect.has(o, name)`** | **若对象 `o` 拥有指定名（字符串或 Symbol）的属性则返回 `true`。类似于求值 `name in o`。** |
> | **`Reflect.isExtensible(o)`** | **若对象 `o` 是可扩展的（§14.2）返回 `true`，否则返回 `false`。若 `o` 不是对象则抛 `TypeError`。** **`Object.isExtensible()` 类似，但对非对象实参只是返回 `false`。** |
> | **`Reflect.ownKeys(o)`** | **返回对象 `o` 的属性名数组，若 `o` 不是对象则抛 `TypeError`。返回数组中的名字将是字符串和/或 Symbol。** **类似于调用 `Object.getOwnPropertyNames()` 和 `Object.getOwnPropertySymbols()` 并把结果合并。** |
> | **`Reflect.preventExtensions(o)`** | **把对象 `o` 的 extensible 特性（§14.2）设为 `false`，并返回 `true` 表示成功。若 `o` 不是对象则抛 `TypeError`。** **`Object.preventExtensions()` 效果相同，但返回 `o` 而不是 `true`，且对非对象实参不抛 `TypeError`。** |
> | **`Reflect.set(o, name, value, receiver)`** | **把对象 `o` 上指定名的属性设为指定值。成功返回 `true`，失败返回 `false`（**当属性是只读时可能发生**）。若 `o` 不是对象则抛 `TypeError`。** **若指定属性是带有 setter 的访问器属性，且传入了可选的 `receiver` 参数，则 setter 会作为 `receiver` 的方法被调用，而不是作为 `o` 的方法。通常等同于求值 `o[name] = value`。** |
> | **`Reflect.setPrototypeOf(o, p)`** | **把对象 `o` 的原型设为 `p`，成功返回 `true`，失败返回 `false`（**若 `o` 不可扩展，或该操作会造成循环原型链，就可能失败**）。若 `o` 不是对象，或 `p` 既不是对象也不是 `null`，则抛 `TypeError`。** **`Object.setPrototypeOf()` 类似，但成功时返回 `o`、失败时抛 `TypeError`。** |

> [!warning] 性能红线
> **记住：调用这两个 `setPrototypeOf` 中的任何一个，都有可能因为破坏 JavaScript 解释器的优化而让你的代码变慢。**

> [!info] 建议复习原书图表：第 415-417 页 - Reflect API 函数清单
> 核心结论：**14 个 `Reflect.*` 函数 = 14 个 Proxy 处理器方法，签名完全一致**；记住"**Reflect 版返回布尔 / 抛 TypeError，Object 版返回对象 / 静默失败**"这条对照规律即可覆盖大半差异。

#### 14.7 Proxy Objects（p417）

> [!abstract] 定位
> **`Proxy` 类（ES6 及以后可用）是 JavaScript 最强大的元编程特性。它让我们能够编写改变 JavaScript 对象基本行为的代码。**
> **§14.6 描述的 Reflect API 是一组让我们直接访问 JavaScript 对象上一组基本操作的函数。而 `Proxy` 类所做的是：给我们一种方式自己实现那些基本操作，并创建出行为方式对普通对象来说不可能的对象。**

> [!note] 创建与双对象模型
> ```javascript
> let proxy = new Proxy(target, handlers);
> ```
> **当我们创建一个 Proxy 对象时，我们指定另外两个对象：目标对象（target）和处理器对象（handlers）。**
> **生成的 Proxy 对象自身没有任何状态或行为。每当你对它执行一个操作（读属性、写属性、定义新属性、查找原型、把它当函数调用），它都会把这些操作分派给 handlers 对象或 target 对象。**

**分派规则（核心心智模型）：**

> [!abstract] 处理器方法 vs 目标对象
> **Proxy 对象支持的操作与 Reflect API 定义的操作相同。** 假设 `p` 是一个 Proxy 对象，你写 `delete p.x`：
> 1. **`Reflect.deleteProperty()` 函数与 `delete` 运算符行为相同。**
> 2. **当你用 `delete` 运算符删除 Proxy 对象的属性时，它会在 handlers 对象上寻找 `deleteProperty()` 方法。**
> 3. **如果该方法存在，就调用它；如果不存在，Proxy 对象就在 target 对象上执行该属性删除。**
>
> **Proxy 对所有基本操作都是这样工作的：如果 handlers 对象上存在相应的方法，就调用该方法来执行操作（**方法名和签名与 §14.6 中介绍的 Reflect 函数相同**）；如果 handlers 对象上不存在该方法，Proxy 就在 target 对象上执行该基本操作。**
> ⇒ **这意味着一个 Proxy 可以从 target 对象获得行为，也可以从 handlers 对象获得行为。**

##### 14.7.1 透明包装器与可撤销代理（p418）

**如果 handlers 对象是空的，那么这个代理本质上就是 target 对象的一个透明包装器：**

```javascript
let t = { x: 1, y: 2 };
let p = new Proxy(t, {});
p.x          // => 1
delete p.y   // => true: delete property y of the proxy
t.y          // => undefined: this deletes it in the target, too
p.z = 3;     // Defining a new property on the proxy
t.z          // => 3: defines the property on the target
```

> [!warning] 单独用透明包装器没有意义
> **这种透明包装器代理本质上等同于底层的 target 对象，这意味着真的没有理由用它来代替被包装的对象。**
> **但是，当被创建为"可撤销代理（revocable proxy）"时，透明包装器就有用了。**

**不用 `Proxy()` 构造器，你可以用 `Proxy.revocable()` 工厂函数。该函数返回一个包含 Proxy 对象和一个 `revoke()` 函数的对象。一旦你调用了 `revoke()` 函数，该代理立刻停止工作：**

```javascript
function accessTheDatabase() { /* implementation omitted */ return 42; }
let {proxy, revoke} = Proxy.revocable(accessTheDatabase, {});
proxy()   // => 42: The proxy gives access to the underlying target function
revoke(); // But that access can be turned off whenever we want
proxy();  // !TypeError: we can no longer call this function
```

> [!tip] 两个附加结论
> 1. **上面这段代码除了演示可撤销代理，还演示了：代理可以配合目标函数工作，也可以配合目标对象工作。**
> 2. **主要要点是：可撤销代理是某种代码隔离的构建块**，例如**你在处理不受信任的第三方库时可以用它。如果你必须把一个函数传给你无法控制的库，你可以改为传一个可撤销代理，然后在用完该库后撤销代理。这可以防止该库保留对你的函数的引用并在意外的时刻调用它。**
>    **这种防御式编程在 JavaScript 程序中并不典型，但 `Proxy` 类至少让它成为可能。**

##### 14.7.2 用 handlers 实现自定义行为（p419）

> [!note] **如果给 `Proxy()` 构造器传一个非空的 handlers 对象，那我们就不再是在定义一个透明包装器对象，而是在为我们的代理实现自定义行为。有了恰当的一组处理器，底层的 target 对象本质上变得无关紧要。**

**示例：看起来拥有无限多个只读属性的对象，其中每个属性的值都等于该属性的名字：**

```javascript
// We use a Proxy to create an object that appears to have every
// possible property, with the value of each property equal to its name
let identity = new Proxy({}, {
    // Every property has its own name as its value
    get(o, name, target) { return name; },
    // Every property name is defined
    has(o, name) { return true; },
    // There are too many properties to enumerate, so we just throw
    ownKeys(o) { throw new RangeError("Infinite number of properties"); },
    // All properties exist and are not writable, configurable or enumerable.
    getOwnPropertyDescriptor(o, name) {
        return {
            value: name,
            enumerable: false,
            writable: false,
            configurable: false
        };
    },
    // All properties are read-only so they can't be set
    set(o, name, value, target) { return false; },
    // All properties are non-configurable, so they can't be deleted
    deleteProperty(o, name) { return false; },
    // All properties exist and are non-configurable so we can't define more
    defineProperty(o, name, desc) { return false; },
    // In effect, this means that the object is not extensible
    isExtensible(o) { return false; },
    // All properties are already defined on this object, so it couldn't
    // inherit anything even if it did have a prototype object.
    getPrototypeOf(o) { return null; },
    // The object is not extensible, so we can't change the prototype
    setPrototypeOf(o, proto) { return false; },
});
identity.x                // => "x"
identity.toString         // => "toString"
identity[0]               // => "0"
identity.x = 1;           // Setting properties has no effect
identity.x                // => "x"
delete identity.x         // => false: can't delete properties either
identity.x                // => "x"
Object.keys(identity);    // !RangeError: can't list all the keys
for(let p of identity) ;  // !RangeError
```

> [!abstract] 这个例子用到的 10 个处理器
> | 处理器 | 作用 |
> |---|---|
> | `get(o, name, target)` | **每个属性的值就是它自己的名字** |
> | `has(o, name)` | **每个属性名都是"已定义"的** |
> | `ownKeys(o)` | **属性太多无法枚举 ⇒ 直接抛 `RangeError`** |
> | `getOwnPropertyDescriptor(o, name)` | **所有属性都存在，且不可写、不可配置、不可枚举** |
> | `set(o, name, value, target)` | **所有属性只读 ⇒ 返回 `false`** |
> | `deleteProperty(o, name)` | **所有属性不可配置 ⇒ 返回 `false`** |
> | `defineProperty(o, name, desc)` | **所有属性已存在且不可配置 ⇒ 返回 `false`** |
> | `isExtensible(o)` | **返回 `false` ⇒ 效果上该对象不可扩展** |
> | `getPrototypeOf(o)` | **返回 `null` ⇒ 所有属性都已在该对象上定义，即使有原型也继承不到任何东西** |
> | `setPrototypeOf(o, proto)` | **返回 `false` ⇒ 对象不可扩展，不能改原型** |

> [!warning] `ownKeys` 抛错会波及哪些操作
> **`Object.keys(identity)` 与 `for(let p of identity)` 都会抛 `RangeError`**，因为**枚举必然要走 `ownKeys`**。

##### 14.7.3 目标 + 处理器协同：只读包装器（p420）

> [!note] **Proxy 对象的行为可以既源自 target 对象、也源自 handlers 对象，我们到目前为止看到的例子只用了其中一个。但通常更有用的是定义同时使用这两个对象的代理。**

```javascript
function readOnlyProxy(o) {
    function readonly() { throw new TypeError("Readonly"); }
    return new Proxy(o, {
        set: readonly,
        defineProperty: readonly,
        deleteProperty: readonly,
        setPrototypeOf: readonly,
    });
}
let o = { x: 1, y: 2 };    // Normal writable object
let p = readOnlyProxy(o);  // Readonly version of it
p.x                        // => 1: reading properties works
p.x = 2;                   // !TypeError: can't change properties
delete p.y;                // !TypeError: can't delete properties
p.z = 3;                   // !TypeError: can't add properties
p.__proto__ = {};          // !TypeError: can't change the prototype
```

> [!tip] 典型用途
> **当代码试图从对象读取值时，这些读取被正常转发给 target 对象。但如果有任何代码试图修改该对象或其属性，处理器对象的方法就抛出一个 `TypeError`。**
> **像这样的代理对编写测试可能很有帮助：假设你写了一个接受对象参数的函数，并想确保你的函数不会尝试修改输入参数 ⇒ 如果你的测试传入一个只读包装器对象，那么任何写入都会抛异常从而导致测试失败。**

##### 14.7.4 拦截 + 委托：日志代理（p420）

> [!abstract] 另一种技巧
> **编写代理时的另一种技巧是：定义拦截对象操作的处理器方法，但仍然把这些操作委托给 target 对象。**
> **Reflect API（§14.6）的函数与处理器方法的签名完全相同**，所以它们让这种委托变得容易。

```javascript
/*
 * Return a Proxy object that wraps o, delegating all operations to
 * that object after logging each operation. objname is a string that
 * will appear in the log messages to identify the object. If o has own
 * properties whose values are objects or functions, then if you query
 * the value of those properties, you'll get a loggingProxy back, so that
 * logging behavior of this proxy is "contagious".
 */
function loggingProxy(o, objname) {
    // Define handlers for our logging Proxy object.
    // Each handler logs a message and then delegates to the target object.
    const handlers = {
        // This handler is a special case because for own properties
        // whose value is an object or function, it returns a proxy rather
        // than returning the value itself.
        get(target, property, receiver) {
            // Log the get operation
            console.log(`Handler get(${objname},${property.toString()})`);
            // Use the Reflect API to get the property value
            let value = Reflect.get(target, property, receiver);
            // If the property is an own property of the target and
            // the value is an object or function then return a Proxy for it.
            if (Reflect.ownKeys(target).includes(property) &&
                (typeof value === "object" || typeof value === "function")) {
                return loggingProxy(value, `${objname}.${property.toString()}`);
            }
            // Otherwise return the value unmodified.
            return value;
        },
        // There is nothing special about the following three methods:
        // they log the operation and delegate to the target object.
        // They are a special case simply so we can avoid logging the
        // receiver object which can cause infinite recursion.
        set(target, prop, value, receiver) {
            console.log(`Handler set(${objname},${prop.toString()},${value})`);
            return Reflect.set(target, prop, value, receiver);
        },
        apply(target, receiver, args) {
            console.log(`Handler ${objname}(${args})`);
            return Reflect.apply(target, receiver, args);
        },
        construct(target, args, receiver) {
            console.log(`Handler ${objname}(${args})`);
            return Reflect.construct(target, args, receiver);
        }
    };
    // We can automatically generate the rest of the handlers.
    // Metaprogramming FTW!
    Reflect.ownKeys(Reflect).forEach(handlerName => {
        if (!(handlerName in handlers)) {
            handlers[handlerName] = function(target, ...args) {
                // Log the operation
                console.log(`Handler ${handlerName}(${objname},${args})`);
                // Delegate the operation
                return Reflect[handlerName](target, ...args);
            };
        }
    });
    // Return a proxy for the object using these logging handlers
    return new Proxy(o, handlers);
}
```

> [!tip] 三个设计亮点
> 1. **"传染式"日志**：**`get` 处理器对"自有属性且值为对象或函数"的情况，返回一个新的 `loggingProxy` 而不是值本身**，于是日志行为会沿着属性链传播。
> 2. **`set` / `apply` / `construct` 被手工写出**，**唯一目的是避免把 receiver 对象写进日志（那会造成无限递归）**。
> 3. **其余处理器用元编程自动生成**：`Reflect.ownKeys(Reflect).forEach(...)` 遍历 Reflect 的所有函数名，凡是还没定义的就统一生成"先打日志、再 `Reflect[handlerName]` 委托"的版本。**注释里那句 `// Metaprogramming FTW!` 正是这一节的题眼。**

**用日志代理窥探数组迭代（原书 p422-423 的三个实验）**

```javascript
// Define an array of data and an object with a function property
let data = [10,20];
let methods = { square: x => x*x };
// Create logging proxies for the array and the object
let proxyData = loggingProxy(data, "data");
let proxyMethods = loggingProxy(methods, "methods");
// Suppose we want to understand how the Array.map() method works
data.map(methods.square)        // => [100, 400]
// First, let's try it with a logging Proxy array
proxyData.map(methods.square)   // => [100, 400]
// It produces this output:
// Handler get(data,map)
// Handler get(data,length)
// Handler get(data,constructor)
// Handler has(data,0)
// Handler get(data,0)
// Handler has(data,1)
// Handler get(data,1)
// Now lets try with a proxy methods object
data.map(proxyMethods.square)   // => [100, 400]
// Log output:
// Handler get(methods,square)
// Handler methods.square(10,0,10,20)
// Handler methods.square(20,1,10,20)
```

```javascript
// Finally, let's use a logging proxy to learn about the iteration protocol
for(let x of proxyData) console.log("Datum", x);
// Log output:
// Handler get(data,Symbol(Symbol.iterator))
// Handler get(data,length)
// Handler get(data,0)
// Datum 10
// Handler get(data,length)
// Handler get(data,1)
// Datum 20
// Handler get(data,length)
```

> [!abstract] 三段日志得出的结论
> 1. **从第一段日志我们得知：`Array.map()` 方法会在真正读取元素值（触发 `get()` 处理器）之前，显式检查每个数组元素是否存在（触发 `has()` 处理器）**。⇒ **这大概是为了区分"不存在的数组元素"和"存在但值为 `undefined` 的元素"。**
> 2. **第二段日志提醒我们：传给 `Array.map()` 的函数是用三个参数调用的** —— **元素的值、元素的索引、以及数组本身**。（**我们的日志输出里有个问题：`Array.toString()` 方法的输出不包含方括号，所以如果参数列表写成 `(10,0,[10,20])` 会更清楚。**）
> 3. **第三段日志告诉我们：`for/of` 循环是通过查找一个符号名为 `[Symbol.iterator]` 的方法来工作的。它还证明了 `Array` 类对这个迭代器方法的实现会在每次迭代时仔细检查数组长度，并不假设数组长度在迭代过程中保持不变。**

> [!info] 建议复习原书图表：第 422-423 页 - loggingProxy 三段日志输出
> 核心结论：**`map()` 先 `has` 后 `get`；回调收到 `(value, index, array)` 三参；`for/of` 走 `Symbol.iterator` 且每轮都重读 `length`。**

##### 14.7.5 Proxy Invariants（p423）

> [!question] 起点：不一致的状态
> **前面定义的 `readOnlyProxy()` 函数创建的 Proxy 对象实际上是"被冻结"的：任何试图修改属性值、属性特性，或添加/删除属性的尝试都会抛异常。但只要 target 对象没有被冻结，我们就会发现：如果用 `Reflect.isExtensible()` 和 `Reflect.getOwnPropertyDescriptor()` 查询该代理，它会告诉我们"应该能设置、添加和删除属性"。**
> ⇒ **所以 `readOnlyProxy()` 创建的对象处于一种不一致的状态。我们可以通过添加 `isExtensible()` 和 `getOwnPropertyDescriptor()` 处理器来修正，也可以忍受这种轻微的不一致。**

> [!warning] 但 Proxy 类不允许"严重的"不一致
> **Proxy 处理器 API 允许我们定义带有重大不一致的对象，但在这种情况下，`Proxy` 类本身会阻止我们创建"以糟糕方式不一致"的 Proxy 对象。**
> **在本节开头，我们把代理描述为自身没有行为的对象，因为它们只是把所有操作转发给 handlers 对象和 target 对象。但这并不完全正确：在转发一个操作之后，`Proxy` 类会对结果执行一些健全性检查，以确保重要的 JavaScript 不变量（invariants）没有被违反。如果检测到违反，代理会抛出一个 `TypeError`，而不是让操作继续。**

**三个具体的不变量示例：**

```javascript
// 例 1：不可扩展目标的 isExtensible() 不得返回 true
let target = Object.preventExtensions({});
let proxy = new Proxy(target, { isExtensible() { return true; }});
Reflect.isExtensible(proxy);  // !TypeError: invariant violation
```

```javascript
// 例 2：目标有不可写、不可配置属性时，get() 不得返回别的值
let target = Object.freeze({x: 1});
let proxy = new Proxy(target, { get() { return 99; }});
proxy.x;         // !TypeError: value returned by get() doesn't match target
```

> [!note] 例 3（原书同段描述）
> **与此相关地：对于不可扩展目标的代理对象，其 `getPrototypeOf()` 处理器不得返回除 target 的真实原型对象以外的任何东西。**

> [!abstract] 规律
> **Proxy 还强制了许多额外的不变量，几乎所有这些不变量都与"不可扩展的 target 对象"和"target 对象上的不可配置属性"有关。**
> ⇒ 一句话记忆：**target 越是"锁死"（不可扩展 / 属性不可配置不可写），处理器就越不能"说谎"。**

#### 14.8 Summary（p424）

> [!abstract] 本章要点（原书四条，逐条对应）
> 1. **JavaScript 对象有一个 extensible 特性，对象属性有 writable、enumerable、configurable 特性，以及一个 value 和一个 getter 和/或 setter 特性。你可以用这些特性以各种方式"锁死"你的对象，包括创建"密封的（sealed）"和"冻结的（frozen）"对象。**
> 2. **JavaScript 定义的函数允许你遍历一个对象的原型链，甚至改变一个对象的原型（尽管这样做会让你的代码变慢）。**
> 3. **`Symbol` 对象的属性是"知名 Symbol"（well-known Symbols）值，你可以把它们用作你定义的对象和类的属性名或方法名。这样做让你能够控制你的对象如何与 JavaScript 语言特性以及核心库交互。** 例如：**知名 Symbol 让你的类可迭代，并控制当实例被传给 `Object.prototype.toString()` 时显示的字符串。在 ES6 之前，这种定制只有实现内置的原生类才能享有。**
> 4. **带标签的模板字面量是一种函数调用语法，定义一个新的标签函数有点像给语言添加新的字面量语法。定义一个解析其模板字符串参数的标签函数，可以让你把 DSL 嵌入 JavaScript 代码中。标签函数还提供了对字符串字面量的"原始、未转义"形式的访问，其中反斜杠没有特殊含义。**
> 5. **`Proxy` 类及相关的 `Reflect` API 允许对 JavaScript 对象的基本行为进行底层控制。Proxy 对象可被用作可选的可撤销包装器以改善代码封装，也可用于实现非标准的对象行为（比如早期 web 浏览器定义的一些特殊 API）。**

> [!tip] 第 14 章三条隐藏主线
> 1. **属性 → 对象 → 原型 → Symbol 方法 → Proxy**：控制粒度**从单个属性一路上升到对象的基本操作**。
> 2. **`Reflect` 与 `Proxy` 处理器一一对应**：**先记住 Reflect 的 14 个函数，就等于同时记住了 Proxy 的 14 个拦截点。**
> 3. **"可扩展 / 可配置 / 可写"三个布尔特性是这一切的约束源头**：`Object.freeze` / `seal` / `preventExtensions` 的语义，以及 Proxy 的 invariants，全部由它们派生。

---

## 第二部分 客户端 JavaScript（浏览器）

> [!abstract] 第二部分主线（第 15 章）
> **只有一章，但是全书最长的一章（印刷 409-576 页）**。主线是：**脚本如何进入 HTML（15.1）→ 事件如何驱动程序（15.2）→ 如何操作文档（15.3）与样式（15.4）→ 元素几何与滚动（15.5）→ 可复用 UI 组件（15.6）→ 图形（15.7/15.8）→ 音频（15.9）→ 导航与历史（15.10）→ 网络（15.11）→ 存储（15.12）→ 并发 Worker（15.13）。**
> 原书明说：**本章无法覆盖全部 web API，目标是"把最重要的 API 讲到你能立刻上手的深度"，剩下的（§15.15 汇总）按需自学。**

> [!tip] 第 7 版的重要取舍（原书 Preface / 第 15 章开头）
> **前几版试图全面覆盖浏览器定义的所有 JavaScript API，结果十年前这本书就已经太长。web API 的数量和复杂度还在增长，作者认为再试图在一本书里覆盖全部已无意义。**
> 第 7 版的目标是：**"确定性地覆盖 JavaScript 语言本身，并对如何把这门语言用于 Node 和 web 浏览器做深入介绍。"**

> [!note] 为什么文档查 MDN 而不是书（原书脚注 1，p428）
> **Node 有单一实现和单一权威文档来源。web API 则相反：由各大浏览器厂商协商定义，其权威文档是写给实现该 API 的 C++ 程序员的规范，而不是写给使用它的 JavaScript 程序员的。幸好 Mozilla 的 "MDN web docs" 项目是可靠而全面的 web API 文档来源。**

### 第 15 章 JavaScript in Web Browsers（p427）

> [!note] 术语："客户端 JavaScript"
> **"客户端 JavaScript" 只是"为在 web 浏览器中运行而编写的 JavaScript"的同义词**，它与运行在 web 服务器上的"服务器端"代码相对。
> **这两个"端"指的是分隔 web 服务器与 web 浏览器的网络连接的两端**，而 web 软件开发通常需要在两"端"都写代码。**客户端和服务器端也常被称为"前端（frontend）"和"后端（backend）"。**

> [!abstract] 本章地图（原书列出的能力清单）
> 本章从 web 平台的编程模型开始，解释**脚本如何嵌入 HTML 页面（§15.1）**以及 **JavaScript 代码如何被事件异步触发（§15.2）**。随后的小节记录让你的 web 应用能够：
> | 能力 | 小节 |
> |---|---|
> | **控制文档内容** | **§15.3** |
> | **控制文档样式** | **§15.4** |
> | **确定文档元素在屏幕上的位置** | **§15.5** |
> | **创建可复用的用户界面组件** | **§15.6** |
> | **绘制图形** | **§15.7 与 §15.8** |
> | **播放和生成声音** | **§15.9** |
> | **管理浏览器导航与历史** | **§15.10** |
> | **通过网络交换数据** | **§15.11** |
> | **在用户计算机上存储数据** | **§15.12** |
> | **用线程执行并发计算** | **§15.13** |

> [!warning] Legacy APIs —— 原书明确宣布"不再讲、你也不必学"（p428-429）
> JavaScript 发布后的 25 年里，浏览器厂商不断添加特性和 API，**很多现在已经过时**：
> 1. **从未被标准化、和/或从未被其他浏览器厂商实现的专有 API。**（**微软的 IE 定义了大量这类 API。有些（如 `innerHTML` 属性）被证明有用并最终标准化；另一些（如 `attachEvent()` 方法）已过时多年。**）
> 2. **低效的 API**（如 **`document.write()` 方法**），**其性能影响严重到使用它们已不再被认为可接受。**
> 3. **早已被新 API 取代的过时 API。** 例如 **`document.bgColor`** —— 它当初被定义来让 JS 设置文档背景色，**随着 CSS 的出现，它变成了一个没有实际用途的古怪特例。**
> 4. **设计糟糕、已被更好的 API 取代的 API。** 早期标准委员会以"语言无关"的方式定义了核心 DOM API，好让同一个 API 既能用于 Java 程序处理 XML 文档，也能用于 JavaScript 程序处理 HTML 文档。**结果是一个并不适合 JavaScript 语言的 API，且带有 web 程序员并不关心的特性。浏览器花了数十年才从这些早期设计错误中恢复过来**，但今天的 web 浏览器支持的是大幅改进的 DOM。
>
> **浏览器厂商为了向后兼容，可能还需要在可预见的未来继续支持这些遗留 API，但这本书不再有必要记录它们，你也没有必要学习它们。web 平台已经成熟和稳定；如果你是一位记得本书第 4 或第 5 版的老练 web 开发者，那么你需要遗忘的过时知识，可能与你需要学的新知识一样多。**

#### 15.1 Web Programming Basics（p429）

**本节解释：web 的 JavaScript 程序是如何构成的、它们如何被加载到浏览器中、它们如何获得输入、如何产生输出，以及它们如何通过响应事件而异步运行。**

##### 15.1.1 JavaScript in HTML `<script>` Tags（p429）

> [!abstract] 第一原则
> **web 浏览器显示 HTML 文档。如果你想让 web 浏览器执行 JavaScript 代码，你必须从 HTML 文档中包含（或引用）该代码 —— 这正是 HTML `<script>` 标签的作用。**

**JavaScript 代码可以直接内联出现在 HTML 文件中 `<script>` 与 `</script>` 标签之间。下面是一个完整例子：一个包含 script 标签的 HTML 文件，其中的 JS 代码动态更新文档的一个元素，使它表现得像一个数字时钟。**

```html
<!DOCTYPE html>                 <!-- This is an HTML5 file -->
<html>                          <!-- The root element -->
<head>                          <!-- Title, scripts & styles can go here -->
<title>Digital Clock</title>
<style>                         /* A CSS stylesheet for the clock */
#clock {                        /* Styles apply to element with id="clock" */
  font: bold 24px sans-serif;   /* Use a big bold font */
  background: #ddf;             /* on a light bluish-gray background. */
  padding: 15px;                /* Surround it with some space */
  border: solid black 2px;      /* and a solid black border */
  border-radius: 10px;          /* with rounded corners. */
}
</style>
</head>
<body>                    <!-- The body holds the content of the document. -->
<h1>Digital Clock</h1>    <!-- Display a title. -->
<span id="clock"></span>  <!-- We will insert the time into this element. -->
<script>
// Define a function to display the current time
function displayTime() {
    let clock = document.querySelector("#clock"); // Get element with id="clock"
    let now = new Date();                         // Get current time
    clock.textContent = now.toLocaleTimeString(); // Display time in the clock
}
displayTime()                    // Display the time right away
setInterval(displayTime, 1000);  // And then update it every second.
</script>
</body>
</html>
```

> [!tip] 用 `src` 属性外链（更常见）
> ```html
> <script src="scripts/digital_clock.js"></script>
> ```
> - **`src` 的值是一个 URL**（绝对 URL，或相对于正在显示的 HTML 文件 URL 的相对 URL）。
> - **一个 JavaScript 文件包含纯 JavaScript，没有 `<script>` 标签或任何其他 HTML。按约定，JavaScript 代码文件的名字以 `.js` 结尾。**
> - **一个带 `src` 属性的 `<script>` 标签，其行为完全等同于指定 JavaScript 文件的内容直接出现在 `<script>` 与 `</script>` 标签之间。**
> - ⚠️ **即使指定了 `src` 属性，在 HTML 文档中闭合标签 `</script>` 仍然是必需的：HTML 不支持 `<script/>` 标签。**

> [!abstract] 使用 `src` 属性的四个好处
> 1. **简化 HTML 文件** —— 可以把大块 JS 代码从 HTML 中移除，**即有助于把内容与行为分离**。
> 2. **多个 web 页面共享同一份 JS 代码时，只需维护单一副本**，而不必在代码改变时编辑每个 HTML 文件。
> 3. **如果一个 JS 文件被多个页面共享，它只需要被第一个使用它的页面下载一次** —— 后续页面可以从浏览器缓存中取用。
> 4. **因为 `src` 属性可以取任意 URL，来自某个 web 服务器的 JS 程序或网页可以使用其他 web 服务器导出的代码。互联网广告很大程度依赖这一点。**

**Modules（模块）**

> [!note] 与 §10.3 的衔接
> **§10.3 记录了 JavaScript 模块及其 import / export 指令。如果你用模块编写了程序（且没有用打包工具把所有模块合并成单个非模块化 JS 文件），那么你必须用一个带 `type="module"` 属性的 `<script>` 标签来加载程序的顶层模块。**
> **这样做了之后：你指定的模块会被加载，它 import 的所有模块都会被加载，并且（递归地）它们 import 的所有模块也都会被加载。完整细节见 §10.3.5。**

**Specifying script type（指定脚本类型）**

> [!warning] 历史包袱
> **在 web 早期，人们曾以为浏览器有朝一日可能实现 JavaScript 之外的语言，于是程序员给 `<script>` 标签加上 `language="javascript"` 和 `type="application/javascript"` 之类的属性。这完全没必要。**
> **JavaScript 是 web 的默认（也是唯一）语言。`language` 属性已废弃**，而在 `<script>` 标签上使用 `type` 属性只有两个理由：
> 1. **指明该脚本是一个模块。**
> 2. **把数据嵌入网页而不显示它（见 §15.3.4）。**

**When scripts run: async and deferred（脚本何时运行）**

> [!question] 为什么默认会阻塞？
> **JavaScript 刚被加入 web 浏览器时，并没有用于遍历和操作"已渲染文档"的结构与内容的 API。JavaScript 代码能影响文档内容的唯一方式，是在文档加载过程中即时生成内容** —— **它通过使用 `document.write()` 方法把 HTML 文本注入到脚本所在位置的文档中来实现。**
> **现在已不再认为使用 `document.write()` 是好的风格，但"它是可能的"这一事实意味着：当 HTML 解析器遇到一个 `<script>` 元素时，它默认必须运行该脚本，以确定它不会输出任何 HTML，然后才能恢复解析和渲染文档。这会极大地拖慢网页的解析和渲染。**

> [!abstract] `defer` 与 `async`（布尔属性，有即为真，无值；且**只有在与 `src` 属性一起使用时才有意义**）
> ```html
> <script defer src="deferred.js"></script>
> <script async src="async.js"></script>
> ```
> **两者都是告诉浏览器：所链接的脚本不使用 `document.write()` 生成 HTML 输出**，因此**浏览器可以在下载脚本的同时继续解析和渲染文档。**
>
> | 属性 | 执行时机 | 顺序保证 | 能否用 `document.write()` |
> |---|---|---|---|
> | **`defer`** | **让浏览器把脚本的执行推迟到文档完全加载并解析完毕、可以被操作之后** | ✅ **延迟脚本按其在文档中出现的顺序运行** | ❌ |
> | **`async`** | **让浏览器尽快运行该脚本，但在脚本下载期间不阻塞文档解析** | ❌ **异步脚本"加载完就跑"，可能乱序执行** | ❌ |
> | **两者同时存在** | —— | **以 `async` 属性为准（async 优先）** | ❌ |
> | **不带两者（默认）** | **同步/阻塞：解析器停下来等待下载与执行** | ✅ 按文档顺序 | ✅（但已不推荐） |
>
> **补充：`type="module"` 的脚本默认在文档加载完成后执行，就像它们有 `defer` 属性一样。你可以用 `async` 属性覆盖这个默认行为，那会让代码在该模块及其所有依赖加载完毕后立即执行。**

> [!tip] 最简单的替代方案
> **一个替代 `async` 和 `defer` 属性的简单办法 —— 尤其是对直接内嵌在 HTML 中的代码 —— 就是干脆把你的脚本放在 HTML 文件的末尾。** 这样脚本运行时可以确信**它之前的文档内容已经被解析并可以被操作了**。

**Loading scripts on demand（按需加载脚本）**

> [!note] 两条路径
> 1. **如果你用模块开发代码，可以用 `import()` 按需加载模块**（见 §10.3.6）。
> 2. **如果你不用模块，可以在想要加载脚本时，简单地往文档中添加一个 `<script>` 标签：**
> ```javascript
> // Asynchronously load and execute a script from a specified URL
> // Returns a Promise that resolves when the script has loaded.
> function importScript(url) {
>     return new Promise((resolve, reject) => {
>         let s = document.createElement("script"); // Create a <script> element
>         s.onload = () => { resolve(); };          // Resolve promise when loaded
>         s.onerror = (e) => { reject(e); };        // Reject on failure
>         s.src = url;                              // Set the script URL
>         document.head.append(s);                  // Add <script> to document
>     });
> }
> ```
> **这个 `importScript()` 函数用 DOM API（§15.3）创建一个新的 `<script>` 标签并添加到文档的 `<head>`；并用事件处理器（§15.2）判断脚本是加载成功还是失败。** ⇒ **它把"回调式"的 `<script>` 加载包装成了一个 **Promise**。**

##### 15.1.2 The Document Object Model（p433）

> [!abstract] 核心对象：**Document**
> **客户端 JavaScript 编程中最重要的对象之一是 Document 对象 —— 它表示显示在浏览器窗口或标签页中的 HTML 文档。用于操作 HTML 文档的 API 被称为文档对象模型（Document Object Model），简称 DOM，§15.3 会详细讲它。但 DOM 对客户端 JS 编程如此核心，值得在这里先介绍。**

**HTML 文档包含彼此嵌套的 HTML 元素，形成一棵树。示例文档：**

```html
<html>
  <head>
    <title>Sample Document</title>
  </head>
  <body>
    <h1>An HTML Document</h1>
    <p>This is a <i>simple</i> document.
  </body>
</html>
```

**结构说明：顶层 `<html>` 标签包含 `<head>` 和 `<body>`；`<head>` 包含 `<title>`；`<body>` 包含 `<h1>` 和 `<p>`；`<title>` 和 `<h1>` 包含文本串；`<p>` 包含两个文本串，中间夹着一个 `<i>` 标签。**

> [!note] DOM 如何镜像这棵树
> - **对文档中的每个 HTML 标签，都有一个对应的 JavaScript `Element` 对象；对文档中的每一段文本，都有一个对应的 `Text` 对象。**
> - **`Element` 和 `Text` 类，以及 `Document` 类本身，都是更一般的 `Node` 类的子类**；**`Node` 对象被组织成树结构，JavaScript 可以用 DOM API 查询和遍历它。**
>
> **树的术语（借自家谱）：**
> | 术语 | 含义 |
> |---|---|
> | **parent（父）** | 某个节点正上方的那个节点 |
> | **children（子）** | 某个节点正下方一层的那些节点 |
> | **siblings（兄弟）** | 同层且同父的节点 |
> | **descendants（后代）** | 某个节点下方任意层数的所有节点 |
> | **ancestors（祖先）** | 某个节点的父、祖父以及其上的所有节点 |

> [!tip] DOM 的输出模型
> **DOM API 包含创建新的 `Element` 和 `Text` 节点、把它们作为其他 `Element` 对象的子节点插入文档的方法，也包含在文档内移动元素和完全删除元素的方法。**
> **服务器端应用程序可能通过用 `console.log()` 写字符串来产生纯文本输出；而客户端 JavaScript 应用程序通过用 DOM API 构建或操作文档树，来产生带格式的 HTML 输出。**

> [!abstract] 标签类型 → JS 类 → 属性
> - **每一种 HTML 标签类型都有一个对应的 JavaScript 类，文档中该标签的每一次出现都由该类的一个实例表示。** 例如：**`<body>` 标签由 `HTMLBodyElement` 的实例表示，`<table>` 标签由 `HTMLTableElement` 的实例表示。**
> - **JavaScript 元素对象拥有的属性对应于标签的 HTML 属性。** 例如：**表示 `<img>` 标签的 `HTMLImageElement` 实例有一个 `src` 属性，对应于该标签的 `src` 属性。`src` 属性的初始值就是 HTML 标签中出现的属性值；用 JavaScript 设置这个属性会改变 HTML 属性的值（并导致浏览器加载并显示一张新图片）。**
> - **大多数 JS 元素类只是镜像一个 HTML 标签的属性，但有些定义了额外的方法。** 例如：**`HTMLAudioElement` 和 `HTMLVideoElement` 类定义了 `play()` 和 `pause()` 这样的方法来控制音视频文件的播放。**

> [!info] 建议复习原书图表：第 434 页 - 图 15-1（HTML 文档的树形表示）
> 核心结论：**DOM = `Document`/`Element`/`Text` 三类节点构成的 `Node` 树**，与 HTML 标签嵌套结构一一对应；`Node` 是它们共同的父类。

##### 15.1.3 The Global Object in Web Browsers（p434）

> [!abstract] 三条要点
> 1. **每个浏览器窗口或标签页有一个全局对象（§3.7）。在该窗口中运行的所有 JavaScript 代码（除运行在 worker 线程中的代码外，见 §15.13）共享这个单一的全局对象。** **无论文档中有多少脚本或模块，这一点都成立：一个文档的所有脚本和模块共享单一的全局对象；如果一个脚本在该对象上定义了一个属性，该属性对所有其他脚本也可见。**
> 2. **全局对象是 JavaScript 标准库被定义的地方 —— `parseInt()` 函数、`Math` 对象、`Set` 类等等。在 web 浏览器中，全局对象还包含各种 web API 的主要入口点。** 例如：**`document` 属性表示当前显示的文档，`fetch()` 方法发起 HTTP 网络请求，`Audio()` 构造器允许 JS 程序播放声音。**
> 3. **在 web 浏览器中，全局对象身兼两职：除了定义内置类型和函数，它还表示当前的 web 浏览器窗口**，并定义了诸如 **`history`（§15.10.2，表示窗口的浏览历史）** 和 **`innerWidth`（保存窗口的像素宽度）** 这样的属性。

> [!tip] `window` 自引用
> **这个全局对象有一个名为 `window` 的属性，其值就是全局对象本身。** ⇒ **你可以在客户端代码中直接写 `window` 来引用全局对象。**
> **在使用与窗口相关的特性时，加上 `window.` 前缀通常是个好主意**：例如 **`window.innerWidth` 就比 `innerWidth` 更清晰**。

##### 15.1.4 Scripts Share a Namespace（p435）

> [!abstract] 模块 vs 非模块：两套完全不同的命名空间规则
> | | 顶层声明的作用域 | 是否进入全局对象 |
> |---|---|---|
> | **模块（module）** | **作用域限于模块自身；除非显式 export，否则对模块私有**，其他模块可选择性 import。（**注意：模块的这一性质也被代码打包工具所遵守。**） | 否 |
> | **非模块脚本** | **作用域限于所在的文档（document scope），被文档中所有脚本共享** | 见下 |
>
> **非模块脚本的具体行为：如果脚本中的顶层代码定义了一个常量、变量、函数或类，该声明将对同一文档中的所有其他脚本可见。** 举例：**如果一个脚本定义了函数 `f()`，另一个脚本定义了类 `c`，那么第三个脚本可以调用该函数并实例化该类，而无需采取任何导入动作。** ⇒ **如果你不用模块，文档中彼此独立的脚本共享单一命名空间，表现得就像它们都是一个更大的脚本的一部分。** **这对小程序很方便，但对大程序而言，避免命名冲突的需要会变成问题，尤其是当某些脚本是第三方库时。**

> [!warning] 历史怪癖：`var`/`function` vs `const`/`let`/`class`
> **顶层 `var` 和 `function` 声明会在共享的全局对象上创建属性。** ⇒ **如果一个脚本定义了顶层函数 `f()`，同一文档中的另一个脚本可以把该函数当作 `f()` 调用，也可以当作 `window.f()` 调用。**
> **另一方面，ES6 的声明 `const`、`let` 和 `class`，在顶层使用时不会在全局对象上创建属性。但它们仍然被定义在共享的命名空间中：** 如果一个脚本定义了类 `C`，**其他脚本可以用 `new C()` 创建该类的实例，但不能用 `new window.C()`。**
>
> **一句话总结：在模块中，顶层声明作用域限于模块并可被显式导出；在非模块脚本中，顶层声明作用域限于所在文档，并被文档中所有脚本共享。较老的 `var` 和 `function` 声明通过全局对象的属性被共享；较新的 `const`、`let` 和 `class` 声明同样被共享且具有同样的文档作用域，但它们不作为任何 JavaScript 代码可访问的对象的属性而存在。**

##### 15.1.5 Execution of JavaScript Programs（p435）

> [!note] "程序"没有正式定义
> **客户端 JavaScript 中没有"程序"的正式定义，但我们可以说：一个 JavaScript 程序由一个文档中的、或被该文档引用的所有 JavaScript 代码组成。这些彼此分离的代码片段共享单一的全局 `Window` 对象，这使它们能够访问表示 HTML 文档的同一个底层 `Document` 对象。非模块的脚本还额外共享一个顶层命名空间。**
> **如果一个网页包含一个嵌入式框架（`<iframe>` 元素），被嵌入文档中的 JS 代码拥有与嵌入文档中的代码不同的全局对象和 Document 对象，可以被视为一个独立的 JavaScript 程序。** 但**要记住：关于"JavaScript 程序的边界是什么"并没有正式定义。如果容器文档和被包含文档都从同一服务器加载，一个文档中的代码可以与另一个文档中的代码交互**，你**可以把它们当作一个程序的两个相互作用的部分**。**§15.13.6 解释了一个 JS 程序如何与运行在 `<iframe>` 中的 JS 代码收发消息。**

> [!abstract] 两阶段执行模型
> **你可以把 JavaScript 程序的执行看作发生在两个阶段。**
>
> **阶段 1（加载 / 同步脚本执行阶段）**
> - **文档内容被加载，来自 `<script>` 元素（内联脚本与外部脚本）的代码被运行。**
> - **脚本一般按其在文档中出现的顺序运行**，尽管这个默认顺序可以被我们描述过的 `async` 和 `defer` 属性改变。
> - **任何单个脚本内的 JS 代码是自顶向下运行的**，当然还要受 JS 的条件、循环和其他控制语句影响。
> - **有些脚本在这个阶段其实什么也不做，只是定义函数和类供阶段 2 使用；另一些脚本可能在阶段 1 做了大量工作，然后在阶段 2 什么也不做。** 举例：**一个位于文档最末尾的脚本，找出文档中所有的 `<h1>` 和 `<h2>` 标签，并通过生成和插入一个目录来修改文档 —— 这可以完全在阶段 1 完成（§15.3.6 有一个例子正好做这件事）。**
>
> **阶段 2（异步、事件驱动阶段）**
> - **一旦文档加载完毕且所有脚本都已运行，JS 执行就进入第二阶段。这个阶段是异步且事件驱动的。**
> - **如果一个脚本要参与第二阶段，那么它在第一阶段必须做的一件事就是：注册至少一个事件处理器或其他回调函数，它们将被异步调用。**
> - **在这个事件驱动的第二阶段，web 浏览器响应异步发生的事件来调用事件处理函数和其他回调。事件处理器最常被调用来响应用户输入（鼠标点击、击键等），但也可能由网络活动、文档和资源加载、经过的时间，或 JavaScript 代码中的错误触发。** 事件与事件处理器在 §15.2 详细描述。
>
> **两个最早的事件：** **`"DOMContentLoaded"`** 在 **HTML 文档已被完全加载和解析**时触发；**`"load"`** 在 **文档的所有外部资源（如图片）也都完全加载完毕**时触发。
> **JS 程序常把这两个事件之一当作触发器或起跑信号。常见的写法是：脚本只定义函数，除了注册一个将在事件驱动阶段开始时由 `"load"` 事件触发的事件处理器函数外，不采取其他动作；正是这个 `"load"` 事件处理器随后去操作文档、做程序该做的事。**
> ⚠️ **注意：在 JS 编程中，一个事件处理器函数（如这里描述的 `"load"` 处理器）再注册其他事件处理器，是很常见的。**
>
> **时长对比：加载阶段相对很短（理想情况不到一秒）。一旦文档加载完毕，事件驱动阶段会持续到该文档被 web 浏览器显示为止。因为这个阶段是异步且事件驱动的，可能会有长时间没有任何 JS 被执行的不活动期，其间穿插着由用户或网络事件触发的活动爆发。**

**Client-side JavaScript threading model（客户端 JS 线程模型）**

> [!abstract] 单线程是刻意的选择
> **JavaScript 是一门单线程语言，而单线程执行使编程简单得多：你可以放心地写代码，确信两个事件处理器永远不会同时运行。你可以在知道没有其他线程试图同时修改文档内容的前提下操作它，而且你在写 JS 代码时永远不必担心锁、死锁或竞态条件。**
>
> **代价：单线程执行意味着 web 浏览器在脚本和事件处理器执行期间停止响应用户输入。这给 JS 程序员加了一份责任：脚本和事件处理器绝不能运行太久。** 具体来说：
> - **如果一个脚本执行计算密集型任务，它会给文档加载引入延迟**，**用户在脚本完成之前看不到文档内容。**
> - **如果一个事件处理器执行计算密集型任务，浏览器可能变得无响应**，**可能导致用户以为它崩溃了。**
>
> **解法：web 平台定义了一种受控的并发形式，称为 "web worker"。** **一个 web worker 是一个后台线程，用于执行计算密集型任务而不冻结用户界面。**
> - **运行在 web worker 线程中的代码不能访问文档内容，不与主线程或其他 worker 共享任何状态，只能通过异步消息事件与主线程和其他 worker 通信。**
> ⇒ **因此这种并发对主线程来说是不可察觉的，web worker 不改变 JS 程序基本的单线程执行模型。完整细节见 §15.13。**

**Client-side JavaScript timeline（客户端 JS 时间线，8 步）**

> [!abstract] 两个阶段的进一步细分（原书 p438-439）
> 1. **web 浏览器创建一个 `Document` 对象并开始解析网页，在解析 HTML 元素及其文本内容时，把 `Element` 对象和 `Text` 节点添加到文档中。此时 `document.readyState` 属性的值为 `"loading"`。**
> 2. **当 HTML 解析器遇到一个没有 `async`、`defer`、`type="module"` 属性的 `<script>` 标签时，它把该 script 标签加入文档，然后执行该脚本。脚本同步执行，HTML 解析器在脚本下载（如有必要）和运行期间暂停。这样的脚本可以用 `document.write()` 把文本插入输入流，当解析器恢复时该文本会成为文档的一部分。这样的脚本通常只是定义函数和注册事件处理器备用，但它可以遍历和操作"当时存在"的文档树。** ⇒ **没有 async 或 defer 属性的非模块脚本，可以看到它自己的 `<script>` 标签以及位于它之前的文档内容。**
> 3. **当解析器遇到设置了 `async` 属性的 `<script>` 元素时，它开始下载脚本文本（如果脚本是模块，还会递归下载该脚本的所有依赖），并继续解析文档。脚本会在下载完成后尽快执行，但解析器不会停下来等它下载。异步脚本不得使用 `document.write()`。它们可以看到自己的 `<script>` 标签和之前的所有文档内容，可能能也可能不能访问额外的文档内容。**
> 4. **当文档被完全解析时，`document.readyState` 属性变为 `"interactive"`。**
> 5. **任何设置了 `defer` 属性的脚本（以及任何没有 `async` 属性的模块脚本）按其在文档中出现的顺序执行。异步脚本也可能在这个时刻执行。延迟脚本可以访问完整的文档，并且它们不得使用 `document.write()`。**
> 6. **浏览器在 `Document` 对象上触发 `"DOMContentLoaded"` 事件。这标志着从同步脚本执行阶段到程序执行的异步、事件驱动阶段的过渡。** ⚠️ **但请注意：此时可能仍有尚未执行的 async 脚本。**
> 7. **此时文档已完全解析，但浏览器可能仍在等待额外内容（如图片）加载。当所有这些内容加载完毕、且所有 async 脚本都已加载并执行时，`document.readyState` 属性变为 `"complete"`，web 浏览器在 `Window` 对象上触发 `"load"` 事件。**
> 8. **从此刻起，事件处理器被异步调用，以响应用户输入事件、网络事件、定时器到期等等。**

> [!info] 建议复习原书图表：第 438-439 页 - 客户端 JS 时间线 8 步
> 核心结论：**`readyState` 三态 `loading → interactive → complete`**；**`DOMContentLoaded` 在 `Document` 上、`load` 在 `Window` 上**；**`defer` 脚本在第 5 步按序执行，此时 DOM 已完整。**

##### 15.1.6 Program Input and Output（p439）

> [!abstract] 可用的输入（5 类）
> | 输入 | 获取方式 |
> |---|---|
> | **文档自身的内容** | **用 DOM API 访问（§15.3）** |
> | **用户输入（以事件的形式）** | 例如**在 HTML `<button>` 元素上的鼠标点击（或触摸屏点按）**，**或输入到 HTML `<textarea>` 元素中的文本**。§15.2 演示 JS 程序如何响应这类用户事件 |
> | **正在显示的文档的 URL** | **`document.URL`**。**把这个字符串传给 `URL()` 构造器（§11.9），你就能轻松访问 URL 的 path、query 和 fragment 部分** |
> | **HTTP "Cookie" 请求头的内容** | **`document.cookie`**。**Cookie 通常被服务器端代码用于维持用户会话，但客户端代码也可以在必要时读（和写）它们。详见 §15.12.2** |
> | **浏览器 / OS / 硬件能力信息** | **全局 `navigator` 属性**：**`navigator.userAgent`（标识浏览器的字符串）、`navigator.language`（用户的首选语言）、`navigator.hardwareConcurrency`（返回 web 浏览器可用的逻辑 CPU 数量）**。**类似地，全局 `screen` 属性通过 `screen.width` 和 `screen.height` 提供用户显示尺寸的访问。** ⇒ **在某种意义上，`navigator` 和 `screen` 对象之于 web 浏览器，就像环境变量之于 Node 程序** |

> [!abstract] 输出方式
> - **主要方式：用 DOM API（§15.3）操作 HTML 文档，或使用更高层的框架（如 React 或 Angular）来操作文档。**
> - **也可以用 `console.log()` 及相关方法（§11.8）产生输出。但这种输出只在 web 开发者控制台中可见，所以对调试有用，但不适合作为用户可见的输出。**

##### 15.1.7 Program Errors（p440）

> [!note] 浏览器里的 JS 程序不会"崩溃"
> **与直接运行在 OS 之上的应用程序（如 Node 应用）不同，web 浏览器中的 JS 程序不会真正"崩溃"。如果你的 JS 程序运行时发生异常，且你没有 `catch` 语句来处理它，那么会在开发者控制台中显示一条错误消息，但任何已注册的事件处理器会继续运行并响应事件。**

> [!abstract] 两个"最后防线"钩子
> **1. `window.onerror`（未捕获异常的兜底处理器）**
> - **把一个错误处理函数赋给 `Window` 对象的 `onerror` 属性。**
> - **当一个未捕获的异常一路传播到调用栈顶端、一条错误消息即将显示在开发者控制台时，`window.onerror` 函数会被用三个字符串参数调用：**
>   1. **描述错误的消息；**
>   2. **包含导致错误的 JavaScript 代码 URL 的字符串；**
>   3. **错误发生的文档内的行号。**
> - ⚠️ **如果 `onerror` 处理器返回 `true`，它是在告诉浏览器：该处理器已经处理了这个错误，不需要进一步动作 —— 换句话说，浏览器不应再显示它自己的错误消息。**
>
> **2. `window.onunhandledrejection` / `"unhandledrejection"` 事件（未处理的 Promise 拒绝）**
> - **当一个 Promise 被拒绝、且没有 `.catch()` 函数来处理它时，这种情况很像未处理的异常：一个未预料到的错误或程序中的逻辑错误。**
> - **你可以通过定义 `window.onunhandledrejection` 函数，或用 `window.addEventListener()` 为 `"unhandledrejection"` 事件注册处理器来检测它。**
> - **传给该处理器的事件对象有一个 `promise` 属性（其值是被拒绝的 Promise 对象）和一个 `reason` 属性（其值就是本会被传给 `.catch()` 函数的东西）。**
> - **与前面描述的错误处理器一样，如果你在该未处理拒绝事件对象上调用 `preventDefault()`，它就会被视为已处理，不会在开发者控制台中引发错误消息。**

> [!tip] 真实用途
> **定义 `onerror` 或 `onunhandledrejection` 处理器并不常常是必需的，但如果你想把客户端错误上报给服务器（例如用 `fetch()` 函数发起一个 HTTP POST 请求），它作为遥测（telemetry）机制会相当有用**，这样你就能获得发生在用户浏览器中的意外错误的信息。

##### 15.1.8 The Web Security Model（p441）

> [!abstract] 两个相互竞争的目标
> **网页能在你的个人设备上执行任意 JavaScript 代码，这有明确的安全含义，浏览器厂商一直在努力平衡两个相互竞争的目标：**
> 1. **定义强大的客户端 API 以支持有用的 web 应用；**
> 2. **防止恶意代码读取或篡改你的数据、危害你的隐私、诈骗你，或浪费你的时间。**
>
> **下面的小节快速概述你作为一名 JavaScript 程序员应当意识到的安全限制与问题。**

**What JavaScript can't do（JavaScript 不能做什么）**

> [!note] 第一道防线：干脆不提供某些能力
> **web 浏览器抵御恶意代码的第一道防线是：它们干脆不支持某些能力。**
> - **客户端 JavaScript 不提供任何在客户端计算机上写入或删除任意文件、或列出任意目录的方法。** ⇒ **这意味着 JS 程序不能删除数据或植入病毒。**
> - **同样地，客户端 JavaScript 没有通用的网络能力。** **客户端 JS 程序可以发起 HTTP 请求（§15.11.1）；另一个被称为 WebSockets（§15.11.3）的标准定义了一个类 socket 的 API 用于与专用服务器通信。但这两个 API 都不允许对更广泛网络的无中介访问。** ⇒ **通用的互联网客户端和服务器不能用客户端 JavaScript 编写。**

**The same-origin policy（同源策略）**

> [!abstract] 定义与判定
> - **同源策略是对"web 内容中 JavaScript 代码可以与什么交互"的一项广泛的安全限制。它通常在网页包含 `<iframe>` 元素时发挥作用：此时同源策略管辖一个框架中的 JS 代码与其他框架内容的交互。**
> - **具体来说：一个脚本只能读取那些与包含该脚本的文档同源的窗口和文档的属性。**
> - **一个文档的"源（origin）"被定义为该文档加载来源 URL 的协议（protocol）、主机（host）和端口（port）。**
>   - **从不同 web 服务器加载的文档有不同的源。**
>   - **通过同一主机的不同端口加载的文档有不同的源。**

> [!warning] 三条容易记错的判定细则 + 一个开发期陷阱
> - **用 `http:` 协议加载的文档，与用 `https:` 协议加载的文档有不同的源，即使它们来自同一个 web 服务器。**
> - **浏览器通常把每一个 `file:` URL 当作一个独立的源** ⇒ **如果你的程序要显示来自同一服务器的多个文档，你可能无法用 `file:` URL 在本地测试它，而必须在开发期间运行一个静态 web 服务器。**
> - ⚠️ **关键认知：脚本自身的源与同源策略无关 —— 重要的是"嵌入该脚本的文档"的源。**
>   举例：**假设一个由主机 A 托管的脚本（通过 `<script>` 元素的 `src` 属性）被包含在由主机 B 提供的一个网页中。该脚本的源就是主机 B，且该脚本对包含它的文档的内容拥有完全访问权限。如果该文档包含一个 `<iframe>`，其中是来自主机 B 的第二个文档，那么该脚本对这第二个文档的内容也拥有完全访问权限。但如果顶层文档包含另一个 `<iframe>`，显示来自主机 C（甚至来自主机 A）的文档，那么同源策略就会生效，阻止该脚本访问这个嵌套文档。**

> [!abstract] 同源策略也适用于脚本化的 HTTP 请求（§15.11.1）
> **JS 代码可以向"包含它的文档所来自的"那台 web 服务器发起任意 HTTP 请求，但不允许脚本与其他 web 服务器通信（除非那些 web 服务器通过 CORS 选择加入，我们下面会讲）。**

> [!tip] 放宽同源策略的两种技术
> **1. `document.domain`（针对多子域名的大型网站）**
> **同源策略给使用多个子域名的大型网站带来了问题**：例如**源为 `orders.example.com` 的脚本可能需要读取 `example.com` 上文档的属性**。为支持这类多域网站，**脚本可以通过把 `document.domain` 设为一个域名后缀来改变自己的源** ⇒ **一个源为 `https://orders.example.com` 的脚本可以通过把 `document.domain` 设为 `"example.com"` 而把源改成 `https://example.com`。**
> ⚠️ **但该脚本不能把 `document.domain` 设为 `"orders.example"`、`"ample.com"` 或 `"com"`。**
>
> **2. CORS（Cross-Origin Resource Sharing，跨源资源共享）**
> **它让服务器自己决定愿意为哪些源提供服务。CORS 用一个新的 `Origin:` 请求头和一个新的 `Access-Control-Allow-Origin` 响应头扩展了 HTTP。**
> **它允许服务器用一个头来显式列出可以请求某个文件的源，或者用通配符允许任何站点请求该文件。浏览器遵守这些 CORS 头，除非这些头存在，否则不会放宽同源限制。**

**Cross-site scripting（跨站脚本，XSS）**

> [!warning] 定义
> **跨站脚本（XSS）是一类安全问题的统称：攻击者把 HTML 标签或脚本注入到目标网站中。客户端 JavaScript 程序员必须意识到并防御跨站脚本。**
> **如果一个网页动态生成文档内容，并且该内容基于用户提交的数据，而没有先通过"去除其中嵌入的任何 HTML 标签"来对该数据进行"消毒（sanitizing）"，那么这个网页就容易受到跨站脚本攻击。**

**一个极简的漏洞示例：**

```javascript
<script>
let name = new URL(document.URL).searchParams.get("name");
document.querySelector('h1').innerHTML = "Hello " + name;
</script>
```

**这个两行脚本从文档 URL 的 "name" 查询参数中提取输入，然后用 DOM API 把一个 HTML 字符串注入到文档中的第一个 `<h1>` 标签。这个页面预期用这样的 URL 调用：`http://www.example.com/greet.html?name=David` ⇒ 显示文本 "Hello David."**

**但考虑用下面这个查询参数调用时会发生什么：**

```
name=%3Cimg%20src=%22x.png%22%20onload=%22alert(%27hacked%27)%22/%3E
```

**当 URL 转义的参数被解码后，这个 URL 会导致下面的 HTML 被注入文档：**

```html
Hello <img src="x.png" onload="alert('hacked')"/>
```

**图片加载后，`onload` 属性中的那串 JavaScript 就会被执行。全局 `alert()` 函数显示一个模态对话框。单个对话框相对无害，但它证明了：在这个站点上任意代码执行是可能的，因为它显示了未经消毒的 HTML。**

> [!question] 为什么叫"跨站"？
> **跨站脚本攻击之所以得名，是因为涉及不止一个站点。站点 B 包含一个特制的链接（如前面例子中的那个）指向站点 A。如果站点 B 能说服用户点击该链接，他们会被带到站点 A，但那个站点此时会运行来自站点 B 的代码。**
> **那段代码可能破坏页面外观或使其发生故障。更危险的是，恶意代码可以读取站点 A 存储的 cookie（可能是账号或其他个人身份信息）并把该数据发回站点 B。注入的代码甚至可以跟踪用户的击键并把该数据发回站点 B。**

> [!abstract] 两种防御手段
> **1. 消毒（通用做法）：在使用任何不受信任的数据创建动态文档内容之前，先去掉其中的 HTML 标签。** 修复前面的 `greet.html`：把不受信任输入串中的特殊 HTML 字符替换为等价的 HTML 实体：
> ```javascript
> name = name
>     .replace(/&/g, "&amp;")
>     .replace(/</g, "&lt;")
>     .replace(/>/g, "&gt;")
>     .replace(/"/g, "&quot;")
>     .replace(/'/g, "&#x27;")
>     .replace(/\//g, "&#x2F;")
> ```
> （**注意这里用了带 `g` 标志的正则 —— 与 §14.5.1 的 `html\`\`` 示例不同，这才是正确的"全部替换"写法。另外还多转义了 `/`。**）
>
> **2. 结构性隔离：把你的 web 应用设计成"不受信任的内容总是显示在设置了 `sandbox` 属性的 `<iframe>` 中"，以禁用脚本和其他能力。**

> [!note] 原书态度
> **XSS 是一种根植于 web 架构深处的恶性漏洞。值得深入理解它，但进一步的讨论超出了本书范围。有许多在线资源可帮助你防御跨站脚本。**

#### 15.2 **事件** Events（p444）

> [!abstract] 模型
> **客户端 JavaScript 程序使用异步的、事件驱动的编程模型。在这种编程风格下，每当文档、浏览器，或与之关联的某个元素或对象发生了有趣的事情，web 浏览器就生成一个事件。**
> 例如：**web 浏览器在文档加载完成时、用户把鼠标移到超链接上时、或用户敲击键盘上的某个键时，都会生成事件。**
> **如果一个 JavaScript 应用关心某种特定类型的事件，它可以注册一个或多个函数，在该类型的事件发生时被调用。**
> ⚠️ **注意这并非 web 编程独有：所有带图形用户界面的应用都是这样设计的 —— 它们闲坐着等待被交互（即等待事件发生），然后作出响应。**

> [!question] 为什么浏览器的事件模型比 Node 的复杂得多？
> **在客户端 JavaScript 中，事件可以发生在 HTML 文档内的任何元素上**，**这一事实使得 web 浏览器的事件模型明显比 Node 的事件模型复杂得多。**

> [!abstract] 六个必须掌握的定义
> | 术语 | 定义 |
> |---|---|
> | **event type（事件类型）** | **一个字符串，指明发生了什么种类的事件。** 例：**`"mousemove"` = 用户移动了鼠标；`"keydown"` = 用户按下了键盘上的一个键；`"load"` = 一个文档（或某个其他资源）已从网络加载完毕。** **因为事件的类型只是一个字符串，它有时被称为事件名（event name）**，我们也用这个名字来标识我们在谈哪种事件 |
> | **event target（事件目标）** | **事件发生在其上的、或与该事件相关联的那个对象。** **当我们谈论一个事件时，必须同时指定类型与目标**：例如 **Window 上的 load 事件**，或 **`<button>` Element 上的 click 事件**。 **Window、Document 和 Element 对象是客户端 JS 应用中最常见的事件目标**，但有些事件在其他种类的对象上触发 —— 例如 **Worker 对象（一种线程，见 §15.13）是当 worker 线程向主线程发消息时发生的 `"message"` 事件的目标** |
> | **event handler / event listener（事件处理器 / 事件监听器）** | **处理或响应事件的函数。应用向 web 浏览器注册它们的事件处理器函数，指定事件类型和事件目标。当指定类型的事件在指定目标上发生时，浏览器调用该处理器函数。当某个对象的事件处理器被调用时，我们说浏览器已经"fired（触发）"、"triggered（引发）"或"dispatched（派发）"了该事件。** **注册事件处理器有多种方式，注册与调用的细节在 §15.2.2 和 §15.2.3 中解释** |
> | **event object（事件对象）** | **与某个特定事件相关联、包含该事件细节的对象。事件对象作为参数传给事件处理器函数。所有事件对象都有一个 `type` 属性指定事件类型，一个 `target` 属性指定事件目标。每种事件类型为其关联的事件对象定义一组属性**：例如**鼠标事件对象包含鼠标指针的坐标，键盘事件对象包含被按下的键以及当时按住的修饰键的细节。许多事件类型只定义了少数标准属性（如 `type` 和 `target`），并不携带多少其他有用信息** ⇒ **对这些事件来说，重要的只是"事件发生了"，而不是事件的细节** |
> | **event propagation（事件传播）** | **浏览器决定在哪些对象上触发事件处理器的过程。对于特定于单一对象的事件（如 Window 对象上的 `"load"` 事件、Worker 对象上的 `"message"` 事件），不需要传播。但当某些种类的事件发生在 HTML 文档内的元素上时，它们会沿文档树向上传播或"冒泡（bubble）"。** 例：**用户把鼠标移到超链接上时，`mousemove` 事件先在定义该链接的 `<a>` 元素上触发，然后在包含它的元素上触发 —— 可能是一个 `<p>`、一个 `<section>`，以及 Document 对象本身。** **有时在 Document 或其他容器元素上注册单个事件处理器，比在你感兴趣的每个单独元素上注册处理器更方便。事件处理器可以阻止一个事件的传播，使它不再继续冒泡、不再在包含它的元素上触发处理器 —— 处理器通过调用事件对象的一个方法来做到这一点。在另一种被称为事件捕获（event capturing）的传播形式中，专门注册在容器元素上的处理器有机会在事件被投递到真正的目标之前拦截（或"捕获"）它们。事件冒泡与捕获在 §15.2.4 详细讨论** |
> | **default action（默认动作）** | **有些事件有与之关联的默认动作。** 例：**当一个 click 事件发生在超链接上时，默认动作是浏览器跟随该链接并加载新页面。事件处理器可以通过调用事件对象的一个方法来阻止这个默认动作。这有时被称为"取消（canceling）"该事件，§15.2.5 讨论** |

> [!note] 原书脚注 2（p445）：handler 与 listener 的区别
> **一些来源（包括 HTML 规范）根据注册方式的不同，对 handler 和 listener 做了技术性的区分。在本书中，我们把这两个术语当作同义词。**

##### 15.2.1 Event Categories（p447）

> [!note] 覆盖范围声明
> **客户端 JavaScript 支持如此多的事件类型，本章无法全部覆盖。但把事件归入一些大的类别是有用的，可以说明所支持事件的范围和多样性。**

> [!abstract] 五大事件类别
> | 类别 | 说明 | 典型事件类型 |
> |---|---|---|
> | **Device-dependent input events（设备相关输入事件）** | **直接与特定输入设备（如鼠标或键盘）绑定** | **`"mousedown"`、`"mousemove"`、`"mouseup"`、`"touchstart"`、`"touchmove"`、`"touchend"`、`"keydown"`、`"keyup"`** |
> | **Device-independent input events（设备无关输入事件）** | **不直接与特定输入设备绑定** | **`"click"`**（**表示一个链接或按钮（或其他文档元素）被激活 —— 通常通过鼠标点击，但也可以通过键盘，或在触屏设备上通过点按**）；**`"input"`**（**是 `"keydown"` 的设备无关替代品，支持键盘输入以及剪切粘贴、用于表意文字的输入法等替代方式**）；**`"pointerdown"`、`"pointermove"`、`"pointerup"`**（**是鼠标和触摸事件的设备无关替代品，对鼠标型指针、触摸屏、以及笔/触控笔输入都有效**） |
> | **User interface events（用户界面事件）** | **更高层的事件，通常发生在为 web 应用定义用户界面的 HTML 表单元素上** | **`"focus"`**（**文本输入字段获得键盘焦点**）、**`"change"`**（**用户改变了表单元素显示的值**）、**`"submit"`**（**用户点击了表单中的提交按钮**） |
> | **State-change events（状态变化事件）** | **不由用户活动直接触发，而由网络或浏览器活动触发，指示某种生命周期或状态相关的变化** | **`"load"` 与 `"DOMContentLoaded"`**（**在文档加载结束时分别在 Window 和 Document 对象上触发，可能是这类事件中最常用的**）；**浏览器在网络连接变化时会在 Window 对象上触发 `"online"` 和 `"offline"` 事件**；**浏览器的历史管理机制（§15.10.4）响应浏览器的"后退"按钮触发 `"popstate"` 事件** |
> | **API-specific events（API 特定事件）** | **HTML 及相关规范定义的若干 web API 自带事件类型** | **HTML `<video>` 和 `<audio>` 元素定义了一长串关联事件类型，如 `"waiting"`、`"playing"`、`"seeking"`、`"volumechange"` 等**，可用于定制媒体播放。**一般而言：异步的、且在 JavaScript 加入 Promise 之前开发的 web 平台 API 都是基于事件的，并定义了 API 特定的事件** —— 例：**IndexedDB API（§15.12.3）在数据库请求成功或失败时触发 `"success"` 和 `"error"` 事件**；**尽管用于发起 HTTP 请求的新 `fetch()` API（§15.11.1）是基于 Promise 的，但它所取代的 XMLHttpRequest API 定义了若干 API 特定的事件类型** |

##### 15.2.2 Registering Event Handlers（p448）

> [!abstract] 两种基本方式
> 1. **（源自 web 早期）在作为事件目标的对象或文档元素上设置一个属性。**
> 2. **（更新、更通用）把处理器传给该对象或元素的 `addEventListener()` 方法。**

**Setting event handler properties（设置事件处理器属性）**

> [!note] 命名约定
> **最简单的注册事件处理器的方式，是把事件目标的一个属性设为所需的事件处理器函数。按约定，事件处理器属性的名字由单词 "on" 后跟事件名组成**：**`onclick`、`onchange`、`onload`、`onmouseover` 等等。**
> ⚠️ **注意：这些属性名是大小写敏感的，并且全部小写**，**即使事件类型（如 `"mousedown"`）由多个单词组成。**

```javascript
// Set the onload property of the Window object to a function.
// The function is the event handler: it is invoked when the document loads.
window.onload = function() {
    // Look up a <form> element
    let form = document.querySelector("form#shipping");
    // Register an event handler function on the form that will be invoked
    // before the form is submitted. Assume isFormValid() is defined elsewhere.
    form.onsubmit = function(event) { // When the user submits the form
        if (!isFormValid(this)) {     // check whether form inputs are valid
            event.preventDefault();   // and if not, prevent form submission.
        }
    };
};
```

> [!warning] 事件处理器属性的缺点
> **它们是围绕"事件目标对每种类型的事件最多只有一个处理器"这一假设设计的。** ⇒ **通常更好的做法是用 `addEventListener()` 注册事件处理器，因为那种技术不会覆盖任何先前注册的处理器。**

**Setting event handler attributes（设置事件处理器 HTML 属性）**

> [!warning] 现代开发中不受待见，但你仍会在既有代码里见到
> **文档元素的事件处理器属性也可以直接在 HTML 文件中定义为对应 HTML 标签上的属性。**（**本该用 JavaScript 注册在 Window 元素上的处理器，可以在 HTML 中用 `<body>` 标签上的属性定义。**）**这种技术在现代 web 开发中一般不受赞同，但它是可行的，本书在此记录它，因为你可能仍会在既有代码中看到它。**
>
> **规则：把事件处理器定义为 HTML 属性时，属性值应当是一串 JavaScript 代码。该代码应当是事件处理器函数的函数体，而不是一个完整的函数声明 —— 即：你的 HTML 事件处理器代码不该被花括号包围，也不该以 `function` 关键字开头。**
> ```html
> <button onclick="console.log('Thank you');">Please Click</button>
> ```
> **如果一个 HTML 事件处理器属性包含多条 JavaScript 语句，你必须记住用分号分隔这些语句，或把属性值跨多行断开。**

> [!question] 浏览器把它变成了什么？（这是本节最有价值的一段）
> 当你把一串 JavaScript 代码指定为 HTML 事件处理器属性的值时，**浏览器会把你的字符串转换成一个大致像下面这样的函数**：
> ```javascript
> function(event) {
>     with(document) {
>         with(this.form || {}) {
>             with(this) {
>                 /* your code here */
>             }
>         }
>     }
> }
> ```
> - **`event` 参数意味着你的处理器代码可以把当前事件对象称为 `event`。**
> - **那些 `with` 语句意味着：你处理器中的代码可以直接引用目标对象、所在的 `<form>`（如果有）、以及所在的 Document 对象的属性，就好像它们是在作用域中的变量一样。**
> - ⚠️ **`with` 语句在严格模式（§5.6.3）下是禁止的，但 HTML 属性中的 JavaScript 代码从不处于严格模式。以这种方式定义的事件处理器，在一个"意外变量被定义"的环境中执行。这可能成为混乱 bug 的来源，也是避免在 HTML 中编写事件处理器的一个好理由。**

**`addEventListener()`**

> [!abstract] 签名与要点
> **任何可以成为事件目标的对象 —— 这包括 Window 和 Document 对象以及所有文档 Element —— 都定义了一个名为 `addEventListener()` 的方法，你可以用它为该目标注册事件处理器。**
> **`addEventListener()` 接受三个参数：**
> 1. **要为其注册处理器的事件类型。该事件类型（或名字）是一个字符串，且不包含设置事件处理器属性时所用的 "on" 前缀。**
> 2. **当指定类型的事件发生时应被调用的函数。**
> 3. **可选的第三个参数（下面解释）。**

```html
<button id="mybutton">Click me</button>
<script>
let b = document.querySelector("#mybutton");
b.onclick = function() { console.log("Thanks for clicking me!"); };
b.addEventListener("click", () => { console.log("Thanks again!"); });
</script>
```

> [!tip] 四条行为细则
> 1. **用 `"click"` 作为第一个参数调用 `addEventListener()` 不会影响 `onclick` 属性的值。** ⇒ 上面这段代码中，**一次按钮点击会向开发者控制台记录两条消息**。而且**如果我们先调用 `addEventListener()` 再设置 `onclick`，我们仍然会记录两条消息，只是顺序相反。**
> 2. ★ **更重要的是：你可以多次调用 `addEventListener()`，在同一个对象上为同一事件类型注册多个处理器函数。当事件在该对象上发生时，为该类型事件注册的所有处理器按其注册顺序被调用。**
> 3. **在同一个对象上用相同参数多次调用 `addEventListener()` 没有效果 —— 该处理器函数仍然只被注册一次，且重复调用不改变处理器被调用的顺序。**
> 4. **`addEventListener()` 与 `removeEventListener()` 配对使用**：后者**期望相同的两个参数（外加可选的第三个），但从对象上移除而不是添加事件处理器函数。**

> [!tip] `removeEventListener()` 的典型场景：临时注册
> **临时注册一个事件处理器、随后很快移除它，常常很有用。** 例如：**当你收到一个 `"mousedown"` 事件时，你可能为 `"mousemove"` 和 `"mouseup"` 事件注册临时的事件处理器，以便你能看到用户是否拖动了鼠标。然后在 `"mouseup"` 事件到达时注销这些处理器。**
> ```javascript
> document.removeEventListener("mousemove", handleMouseMove);
> document.removeEventListener("mouseup", handleMouseUp);
> ```

> [!abstract] 第三个参数：布尔值或选项对象
> **形式 A —— 布尔值：`true` ⇒ 你的处理器函数被注册为"捕获型（capturing）"事件处理器，在事件派发的不同阶段被调用**（§15.2.4）。
> ⚠️ **如果你注册监听器时传了第三个参数 `true`，那么你在想移除该处理器时，也必须给 `removeEventListener()` 传 `true` 作为第三个参数。**
>
> **形式 B —— 选项对象（推荐）：**
> ```javascript
> document.addEventListener("click", handleClick, {
>     capture: true,
>     once: true,
>     passive: true
> });
> ```
>
> | 选项 | 含义 |
> |---|---|
> | **`capture`** | **为 `true` ⇒ 处理器被注册为捕获型处理器；为 `false` 或被省略 ⇒ 非捕获型** |
> | **`once`** | **为 `true` ⇒ 该事件监听器在被触发一次后自动移除；为 `false` 或被省略 ⇒ 处理器永不被自动移除** |
> | **`passive`** | **为 `true` ⇒ 表明该事件处理器永不会调用 `preventDefault()` 来取消默认动作（§15.2.5）** |

> [!warning] `passive` 为什么重要（移动端性能考点）
> **这对移动设备上的触摸事件尤其重要 —— 如果 `"touchmove"` 事件的处理器会阻止浏览器的默认滚动动作，那么浏览器就无法实现平滑滚动。这个 `passive` 属性提供了一种注册这类"可能具有破坏性"的事件处理器的方式，同时让 web 浏览器知道：它可以在事件处理器运行的同时安全地开始其默认行为（如滚动）。**
> **平滑滚动对良好用户体验如此重要，以至于 Firefox 和 Chrome 默认把 `"touchmove"` 和 `"mousewheel"` 事件设为 passive。** ⇒ **所以如果你真的想为这些事件之一注册一个会调用 `preventDefault()` 的处理器，你应当显式把 `passive` 设为 `false`。**

> [!note] `removeEventListener()` 的选项对象
> **你也可以给 `removeEventListener()` 传一个选项对象，但只有 `capture` 属性是相关的。移除监听器时无需指定 `once` 或 `passive`，这些属性会被忽略。**

##### 15.2.3 Event Handler Invocation（p451）

**一旦你注册了事件处理器，当指定类型的事件在指定对象上发生时，web 浏览器会自动调用它。本节详细描述事件处理器的调用：解释事件处理器的参数、调用上下文（`this` 值）、以及事件处理器返回值的含义。**

**Event handler argument（事件处理器的参数）**

> [!abstract] 事件处理器被用一个 `Event` 对象作为其唯一参数调用。`Event` 对象的属性提供事件的细节：
> | 属性 | 含义 |
> |---|---|
> | **`type`** | **发生的事件的类型** |
> | **`target`** | **事件发生在其上的对象** |
> | **`currentTarget`** | **对于会传播的事件，该属性是"当前这个事件处理器被注册在其上的"那个对象** |
> | **`timeStamp`** | **一个（以毫秒为单位的）时间戳，表示事件何时发生，但不表示绝对时间。你可以通过用第二个事件的时间戳减去第一个事件的时间戳，来确定两个事件之间经过的时间** |
> | **`isTrusted`** | **如果事件是由 web 浏览器自己派发的，该属性为 `true`；如果事件是由 JavaScript 代码派发的，则为 `false`** |
>
> **特定种类的事件还有额外的属性。** 例如：**鼠标和指针事件有 `clientX` 和 `clientY` 属性，指明事件发生的窗口坐标。**

**Event handler context（事件处理器的上下文 / `this`）**

> [!abstract] 规则
> **当你通过设置一个属性来注册事件处理器时，看起来就像你在目标对象上定义了一个新方法：`target.onclick = function() { /* handler code */ };`
> **因此毫不奇怪：事件处理器被作为"它们被定义在的那个对象"的方法调用。也就是说，在事件处理器体内，`this` 关键字指向事件处理器被注册在其上的那个对象。**
> ★ **即使是用 `addEventListener()` 注册的处理器，也是以 target 作为其 `this` 值被调用的。**
> ⚠️ **但这对定义为箭头函数的处理器无效：箭头函数的 `this` 值始终与定义它所在的作用域的 `this` 相同。**

> [!warning] 经典陷阱（与 §8.6 **闭包** 中 "this 不是变量" 呼应）
> **想拿"注册处理器的那个元素" ⇒ 用普通函数（`function(){}`）+ `this`；想拿"定义处的外层 this" ⇒ 用箭头函数，但此时处理器内 `this` 不再指向 target。**

**Handler return value（处理器的返回值）**

> [!warning] 现代约定 vs 历史写法
> **在现代 JavaScript 中，事件处理器不应返回任何东西。你可能在较老的代码中看到返回值的事件处理器，其返回值通常是给浏览器的一个信号，表示它不应执行与该事件关联的默认动作。** 例：**如果表单中提交按钮的 `onclick` 处理器返回 `false`，那么 web 浏览器将不会提交该表单**（**通常是因为事件处理器判定用户的输入未通过客户端验证**）。
> ★ **阻止浏览器执行默认动作的标准且推荐的做法是：在 `Event` 对象上调用 `preventDefault()` 方法（§15.2.5）。**

**Invocation order（调用顺序）**

> [!note] **一个事件目标可能为某一特定类型的事件注册了多个事件处理器。当该类型的事件发生时，浏览器按处理器的注册顺序调用所有处理器。**
> **有趣的是：即使你把用 `addEventListener()` 注册的处理器与注册在对象属性（如 `onclick`）上的处理器混在一起，这一点同样成立。**

##### 15.2.4 Event Propagation（p453）

> [!abstract] 两种目标，两种情形
> - **当事件的目标是 Window 对象或某个其他独立对象时，浏览器的响应只是在那一个对象上调用相应的处理器。**
> - **但当事件目标是 Document 或文档 Element 时，情况更复杂。**

> [!abstract] 三阶段传播模型（本节核心考点）
> **1. 捕获阶段（capturing phase，第一 phases）**
> - **发生在目标处理器被调用之前。**
> - **如果 `addEventListener()` 的第三个参数是 `true` 或 `{capture:true}`，那么该事件处理器就被注册为捕获型事件处理器，在此第一传播阶段被调用。**
> - **捕获阶段就像冒泡阶段的逆序：`Window` 对象的捕获处理器先被调用，然后是 `Document` 对象的，然后是 body 对象的，如此沿 DOM 树向下，直到事件目标的父元素的捕获处理器被调用。**
> - ⚠️ **注册在事件目标自身上的捕获型事件处理器不会被调用。**
> - **用途：捕获阶段提供了一个在事件被投递到目标之前"偷看"事件的机会。捕获型事件处理器可用于调试，也可与下一节描述的"事件取消"技术配合使用，以过滤事件，使目标事件处理器永远不被真正调用。捕获的一个常见用途是处理鼠标拖动 —— 此时鼠标移动事件需要由被拖动的对象处理，而不是由被拖过的那些文档元素处理。**
>
> **2. 目标阶段（第二 phase）**
> - **调用目标对象自身的事件处理器。**
>
> **3. 冒泡阶段（bubbling phase，第三 phase）**
> - **在目标元素上注册的事件处理器被调用后，大多数事件会沿 DOM 树向上"冒泡"：目标父元素的事件处理器被调用，然后是目标祖父元素上注册的处理器，如此一直向上到 `Document` 对象，然后越过它到 `Window` 对象。**
> - **价值：事件冒泡提供了一种"在大量单独文档元素上注册处理器"的替代方案 —— 你可以在一个共同的祖先元素上注册单个处理器，在那里处理事件。** 例：**你可以在 `<form>` 元素上注册一个 `"change"` 处理器，而不是为表单中的每个元素注册一个 `"change"` 处理器。**（**这就是"事件委托"的基础。**）

> [!warning] 冒泡的例外（必背）
> **发生在文档元素上的大多数事件都会冒泡。值得注意的例外是 `"focus"`、`"blur"` 和 `"scroll"` 事件。**
> **文档元素上的 `"load"` 事件会冒泡，但它在 `Document` 对象处停止冒泡，不会继续传播到 `Window` 对象。**（**`Window` 对象的 `"load"` 事件处理器只在整个文档加载完毕时触发。**）

> [!info] 建议复习原书图表：第 453-454 页 - 事件传播三阶段
> 核心结论：**捕获（Window→Document→…→target 的父）→ 目标 → 冒泡（target→…→Document→Window）**；**目标自身上的捕获型处理器不触发**。

##### 15.2.5 Event Cancellation（p454）

> [!abstract] 默认动作与两类"取消"
> **即使你的代码不做任何事，浏览器也会响应许多用户事件**：**用户在超链接上点击鼠标 ⇒ 浏览器跟随该链接**；**HTML 文本输入元素拥有键盘焦点且用户键入一个键 ⇒ 浏览器会录入用户的输入**；**用户在触屏设备上滑动手指 ⇒ 浏览器滚动**。
> **如果你为这类事件注册了事件处理器，你可以通过调用事件对象的 `preventDefault()` 方法阻止浏览器执行其默认动作。**（**除非你用 `passive` 选项注册了该处理器，那会使 `preventDefault()` 失效。**）

> [!abstract] 三种取消手段对比
> | 方法 | 作用 | 生效范围 |
> |---|---|
> | **`event.preventDefault()`** | **取消与该事件关联的默认动作** | 仅默认动作 |
> | **`event.stopPropagation()`** | **取消事件的传播。如果同一对象上还定义了其他处理器，其余那些处理器仍会被调用；但在 `stopPropagation()` 被调用之后，任何其他对象上的事件处理器都不会被调用** | **在捕获阶段、事件目标自身、以及冒泡阶段都有效** |
> | **`event.stopImmediatePropagation()`** | **作用类似 `stopPropagation()`，但它还阻止注册在同一对象上的任何后续事件处理器被调用** | 同对象 + 其他对象 |

##### 15.2.6 Dispatching Custom Events（p454）

> [!note] 动机（一个真实的解耦场景）
> **客户端 JavaScript 的事件 API 是一个相当强大的 API，你可以用它来定义和派发你自己的事件。**
> 举例：**假设你的程序需要周期性地执行一个长时间计算或发起一个网络请求，并且在该操作进行期间，其他操作无法进行。你想通过显示"spinners（转圈动画）"让用户知道应用在忙。但正忙着那个模块不应该需要知道 spinner 应该显示在哪里。** ⇒ **相反，那个模块可以只派发一个事件宣告它忙，然后在不再忙时派发另一个事件。然后 UI 模块可以为这些事件注册事件处理器，并采取任何合适的 UI 动作来通知用户。**

> [!abstract] 规则
> 1. **如果一个 JavaScript 对象有 `addEventListener()` 方法，那么它就是一个"事件目标"，这意味着它也有一个 `dispatchEvent()` 方法。**
> 2. **你可以用 `CustomEvent()` 构造器创建你自己的事件对象，并把它传给 `dispatchEvent()`。**
> 3. **`CustomEvent()` 的第一个参数是一个指定事件类型的字符串；第二个参数是一个指定事件对象属性的对象。**
> 4. **把这个对象的 `detail` 属性设为一个字符串、对象或其他值，用以表示你的事件的内容。**
> 5. **如果你打算在文档元素上派发事件，并希望它沿文档树向上冒泡 ⇒ 在第二个参数里加 `bubbles:true`。**

```javascript
// Dispatch a custom event so the UI knows we are busy
document.dispatchEvent(new CustomEvent("busy", { detail: true }));
// Perform a network operation
fetch(url)
  .then(handleNetworkResponse)
  .catch(handleNetworkError)
  .finally(() => {
      // After the network request has succeeded or failed, dispatch
      // another event to let the UI know that we are no longer busy.
      document.dispatchEvent(new CustomEvent("busy", { detail: false }));
  });
// Elsewhere, in your program you can register a handler for "busy" events
// and use it to show or hide the spinner to let the user know.
document.addEventListener("busy", (e) => {
    if (e.detail) {
        showSpinner();
    } else {
        hideSpinner();
    }
});
```

> [!tip] 这个例子同时演示了三条主线
> **Promise 链（`.then/.catch/.finally`）** + **事件 解耦（自定义 `"busy"` 事件）** + **`fetch()`（§15.11.1）**。**注意：`.finally()` 无论成功失败都会派发"不忙"事件 —— 这正是 `finally` 的设计意图。**

#### 15.3 Scripting Documents（p455）

> [!abstract] 本章的核心
> **客户端 JavaScript 的存在意义，就是把静态 HTML 文档变成交互式 web 应用。所以"编写文档脚本（scripting the content of web pages）"真的是 JavaScript 的中心目的。**
> **每个 `Window` 对象都有一个 `document` 属性，指向一个 `Document` 对象。该 `Document` 对象表示窗口的内容，它是本节的主题。但 `Document` 对象并不是孤立存在的 —— 它是 DOM 中用于表示和操作文档内容的中心对象。**

**DOM 在 §15.1.2 中被引入。本节详细解释该 API，覆盖：**
1. **如何从文档中查询或选择单独的元素。**
2. **如何遍历文档，以及如何找到任何文档元素的祖先、兄弟和后代。**
3. **如何查询和设置文档元素的属性。**
4. **如何查询、设置和修改文档的内容。**
5. **如何通过创建、插入和删除节点来修改文档的结构。**

##### 15.3.1 Selecting Document Elements（p456）

> [!note] 出发点
> **全局 `document` 属性指向 `Document` 对象，而 `Document` 对象有 `head` 和 `body` 属性，分别指向 `<head>` 和 `<body>` 标签的 `Element` 对象。但要操作文档中嵌得更深的元素，程序必须以某种方式获取或选择那些引用这些文档元素的 `Element` 对象。**

**Selecting elements with CSS selectors（用 CSS 选择器选择元素）**

> [!abstract] 核心方法
> **CSS 样式表有一种非常强大的语法（称为选择器），用于描述文档中的元素或元素集合。DOM 方法 `querySelector()` 和 `querySelectorAll()` 让我们能够找到文档中与指定 CSS 选择器匹配的元素。**

**CSS 选择器速查（原书四类）**

```javascript
div                     // Any <div> element
#nav                    // The element with id="nav"
.warning                // Any element with "warning" in its class attribute
```

> [!note] **`#` 字符用于基于 `id` 属性匹配，`.` 字符用于基于 `class` 属性匹配。**

**基于更一般的属性值选择（注意：这些例子把标签名选择器（或 `*` 标签名通配符）与属性选择器组合在一起）：**

```javascript
p[lang="fr"]            // A paragraph written in French: <p lang="fr">
*[name="x"]             // Any element with a name="x" attribute
```

**更复杂的组合：**

```javascript
span.fatal.error        // Any <span> with "fatal" and "error" in its class
span[lang="fr"].warning // Any <span> in French with class "warning"
```

**选择器还能指定文档结构：**

| 选择器 | 含义 |
|---|---|
| `#log span` | **任何作为 `id="log"` 元素后代的 `<span>`** |
| `#log>span` | **任何作为 `id="log"` 元素子元素的 `<span>`** |
| `body>h1:first-child` | **`<body>` 的第一个 `<h1>` 子元素** |
| `img + p.caption` | **紧跟在一个 `<img>` 之后的、class 为 "caption" 的 `<p>`** |
| `h2 ~ p` | **任何跟在一个 `<h2>` 之后且是其兄弟的 `<p>`** |

**如果两个选择器用逗号分隔，意味着我们选择的是匹配其中任意一个选择器的元素：**

```javascript
button, input[type="button"] // All <button> and <input type="button"> elements
```

> [!abstract] `querySelector()` / `querySelectorAll()`
> ```javascript
> // Find the document element for the HTML tag with attribute id="spinner"
> let spinner = document.querySelector("#spinner");
> // Find all Element objects for <h1>, <h2>, and <h3> tags
> let titles = document.querySelectorAll("h1, h2, h3");
> ```
> - **`querySelector()` 接受一个 CSS 选择器字符串作为参数，返回它在文档中找到的第一个匹配元素，若没有匹配则返回 `null`。**
> - **`querySelectorAll()` 类似，但它返回文档中所有匹配的元素，而不只是第一个。**
> - ⚠️ **`querySelectorAll()` 的返回值不是 `Element` 对象数组，而是一个类数组对象，称为 `NodeList`。`NodeList` 对象有 `length` 属性，可以像数组一样被索引**，所以**你可以用传统 `for` 循环遍历它们**；**`NodeList` 也是可迭代的，所以你也可以把它们用于 `for/of` 循环**；**如果你想把 `NodeList` 转换成真正的数组，只需把它传给 `Array.from()`。**
> - **如果文档中没有任何元素匹配指定选择器，`querySelectorAll()` 返回的 `NodeList` 的 `length` 属性为 0。**
> - ★ **`querySelector()` 和 `querySelectorAll()` 既由 `Element` 类实现，也由 `Document` 类实现。当在元素上调用时，这些方法只返回该元素的后代元素。**

> [!warning] 两个"选不中"的边界情况
> 1. **CSS 定义了 `::first-line` 和 `::first-letter` 伪元素。在 CSS 中，它们匹配的是文本节点的一部分，而不是真正的元素。它们与 `querySelectorAll()` 或 `querySelector()` 一起使用时不会匹配。**
> 2. **许多浏览器会拒绝对 `:link` 和 `:visited` 伪类返回匹配，因为这可能暴露用户的浏览历史信息。**

> [!abstract] `closest()` —— 向上找（`querySelector()` 的"反向"）
> **另一个基于 CSS 的元素选择方法是 `closest()`。该方法由 `Element` 类定义，只接受一个选择器作为参数。如果该选择器匹配调用它的元素，它就返回该元素；否则，它返回该选择器匹配的最近的祖先元素，若都不匹配则返回 `null`。**
> **在某种意义上，`closest()` 是 `querySelector()` 的反面：`closest()` 从一个元素开始，在树中向上寻找匹配；而 `querySelector()` 从一个元素开始，在树中向下寻找匹配。**
>
> **典型场景：当你在文档树的高层注册了事件处理器时，`closest()` 很有用。** 例：**如果你在处理 `"click"` 事件，你可能想知道它是不是对超链接的点击。事件对象会告诉你 target 是什么，但那个 target 可能是链接内部的文本，而不是超链接的 `<a>` 标签本身。你的事件处理器可以这样寻找最近的包含它的超链接：**
> ```javascript
> // Find the closest enclosing <a> tag that has an href attribute.
> let hyperlink = event.target.closest("a[href]");
> ```
> ```javascript
> // Return true if the element e is inside of an HTML list element
> function insideList(e) {
>     return e.closest("ul,ol,dl") !== null;
> }
> ```

> [!abstract] `matches()` —— 只测自身
> **相关方法 `matches()` 不返回祖先或后代：它只是测试一个元素是否被某个 CSS 选择器匹配，若是返回 `true`，否则返回 `false`。**
> ```javascript
> // Return true if e is an HTML heading element
> function isHeading(e) {
>     return e.matches("h1,h2,h3,h4,h5,h6");
> }
> ```

**Other element selection methods（其他元素选择方法）**

> [!warning] 老一代方法：或多或少于今已过时，但仍会见到（尤其 `getElementById()`）
> ```javascript
> // Look up an element by id. The argument is just the id, without
> // the CSS selector prefix #. Similar to document.querySelector("#sect1")
> let sect1 = document.getElementById("sect1");
> // Look up all elements (such as form checkboxes) that have a name="color"
> // attribute. Similar to document.querySelectorAll('*[name="color"]');
> let colors = document.getElementsByName("color");
> // Look up all <h1> elements in the document.
> // Similar to document.querySelectorAll("h1")
> let headings = document.getElementsByTagName("h1");
> // getElementsByTagName() is also defined on elements.
> // Get all <h2> elements within the sect1 element.
> let subheads = sect1.getElementsByTagName("h2");
> // Look up all elements that have class "tooltip."
> // Similar to document.querySelectorAll(".tooltip")
> let tooltips = document.getElementsByClassName("tooltip");
> // Look up all descendants of sect1 that have class "sidebar"
> // Similar to sect1.querySelectorAll(".sidebar")
> let sidebars = sect1.getElementsByClassName("sidebar");
> ```
> ★ **与 `querySelectorAll()` 一样，这段代码中的方法返回一个 `NodeList`（`getElementById()` 除外，它返回单个 `Element` 对象）。但与 `querySelectorAll()` 不同的是，这些较老的选择方法返回的 `NodeList` 是"活的（live）"** —— **意味着如果文档内容或结构发生变化，列表的 length 和内容都可能改变。**

**Preselected elements（预选元素）**

> [!note] 历史遗留的快捷属性
> **由于历史原因，`Document` 类定义了访问某些种类节点的快捷属性。** 例：**`images`、`forms` 和 `links` 属性提供了对文档中的 `<img>`、`<form>` 和 `<a>` 元素（**但只有带 `href` 属性的 `<a>` 标签**）的便捷访问。**
> **这些属性指向 `HTMLCollection` 对象，它们很像 `NodeList` 对象，但额外可以通过元素 ID 或 name 来索引。** 例：**用 `document.forms` 属性，你可以这样访问 `<form id="address">` 标签：**
> ```javascript
> document.forms.address;
> ```
> ⚠️ **一个更过时的元素选择 API 是 `document.all` 属性，它像是文档中所有元素的一个 `HTMLCollection`。`document.all` 已废弃，你不应该再使用它。**

##### 15.3.2 Document Structure and Traversal（p459）

> [!note] 两种视角
> **一旦你从 `Document` 中选中了一个 `Element`，你有时需要找到结构上相关的部分（父、兄弟、子）。当我们主要对文档的元素感兴趣、而不是元素内的文本（以及它们之间的空白，那也是文本）时，有一个遍历 API 让我们可以把文档当作一棵 `Element` 对象的树，忽略同样属于文档的 `Text` 节点。**

> [!abstract] "只看 Element" 的遍历属性（不涉及任何方法，只是 `Element` 对象上的一组属性）
> | 属性 | 含义 |
> |---|---|
> | **`parentNode`** | **引用该元素的父，将是另一个 `Element` 或一个 `Document` 对象** |
> | **`children`** | **一个 `NodeList`，包含该元素的 `Element` 子元素，但排除像 `Text` 节点（和 `Comment` 节点）这样的非 Element 子节点** |
> | **`childElementCount`** | **`Element` 子元素的个数。返回与 `children.length` 相同的值** |
> | **`firstElementChild`, `lastElementChild`** | **引用一个 `Element` 的第一个和最后一个 `Element` 子元素。若该 `Element` 没有 `Element` 子元素则为 `null`** |
> | **`nextElementSibling`, `previousElementSibling`** | **引用紧邻一个 `Element` 之前或之后的兄弟 `Element`，若没有这样的兄弟则为 `null`** |

```javascript
document.children[0].children[1]
document.firstElementChild.firstElementChild.nextElementSibling
// (In a standard HTML document, both of those expressions refer to the <body> tag of
// the document.)
```

**两个深度优先遍历函数（演示上述属性的两种用法）：**

```javascript
// Recursively traverse the Document or Element e, invoking the function
// f on e and on each of its descendants
function traverse(e, f) {
    f(e);                             // Invoke f() on e
    for(let child of e.children) {    // Iterate over the children
        traverse(child, f);           // And recurse on each one
    }
}
function traverse2(e, f) {
    f(e);                             // Invoke f() on e
    let child = e.firstElementChild;  // Iterate the children linked-list style
    while(child !== null) {
        traverse2(child, f);          // And recurse
        child = child.nextElementSibling;
    }
}
```

**Documents as trees of nodes（把文档当作节点树）**

> [!note] **如果你想遍历一个文档或其中某部分，并且不想忽略 `Text` 节点，你可以用定义在所有 `Node` 对象上的另一组属性。这将让你看到 `Element`、`Text` 节点，甚至 `Comment` 节点（它们表示文档中的 HTML 注释）。**

> [!abstract] 所有 `Node` 对象定义的属性
> | 属性 | 含义 |
> |---|---|
> | **`parentNode`** | **本节点的父节点；对像 `Document` 对象那样没有父节点的节点为 `null`** |
> | **`childNodes`** | **一个只读的 `NodeList`，包含该节点的所有子节点（不只是 Element 子节点）** |
> | **`firstChild`, `lastChild`** | **一个节点的第一个和最后一个子节点，若该节点没有子节点则为 `null`** |
> | **`nextSibling`, `previousSibling`** | **一个节点的下一个和上一个兄弟节点。这些属性把节点连接成一个双向链表** |
> | **`nodeType`** | **一个数字，指明这是什么种类的节点。`Document` 节点为 9；`Element` 节点为 1；`Text` 节点为 3；`Comment` 节点为 8** |
> | **`nodeValue`** | **`Text` 或 `Comment` 节点的文本内容** |
> | **`nodeName`** | **`Element` 的 HTML 标签名，转换为大写** |

```javascript
document.childNodes[0].childNodes[1]
document.firstChild.firstChild.nextSibling
```

> [!question] 为什么这个 API 很脆弱？
> 假设文档是：`<html><head><title>Test</title></head><body>Hello World!</body></html>` ⇒ **第一个子节点的第二个子节点是 `<body>` 元素，它的 `nodeType` 为 1、`nodeName` 为 `"BODY"`。**
> ⚠️ **但注意：这个 API 对文档文本的变体极其敏感。如果在 `<html>` 和 `<head>` 标签之间插入一个换行符来修改文档，表示那个换行符的 `Text` 节点就会成为"第一个子节点的第一个子节点"，于是第二个子节点就变成了 `<head>` 元素而不是 `<body>` 元素。**
> ⇒ **复习结论：能用 `children` / `firstElementChild` 就用 Element-only 版本，别碰 `childNodes`。**

```javascript
// Return the plain-text content of element e, recursing into child elements.
// This method works like the textContent property
function textContent(e) {
    let s = "";                        // Accumulate the text here
    for(let child = e.firstChild; child !== null; child = child.nextSibling) {
        let type = child.nodeType;
        if (type === 3) {              // If it is a Text node
            s += child.nodeValue;      // add the text content to our string.
        } else if (type === 1) {       // And if it is an Element node
            s += textContent(child);   // then recurse.
        }
    }
    return s;
}
// This function is a demonstration only—in practice, you would simply write
// e.textContent to obtain the textual content of the element e.
```

##### 15.3.3 Attributes（p462）

> [!note] 通用方法 vs 属性式访问
> **HTML 元素由一个标签名和一组称为属性（attributes）的名/值对组成。** 例：**定义超链接的 `<a>` 元素用其 `href` 属性的值作为链接的目的地。**
> **`Element` 类定义了通用的 `getAttribute()`、`setAttribute()`、`hasAttribute()` 和 `removeAttribute()` 方法，用于查询、设置、测试和移除元素的属性。**
> ★ **但是：HTML 元素的属性值（对于标准 HTML 元素的所有标准属性）也可以作为表示这些元素的 `HTMLElement` 对象的属性来使用，而且通常把它们当作 JavaScript 属性来操作，比调用 `getAttribute()` 及相关方法要容易得多。**

**HTML attributes as element properties（HTML 属性作为元素属性）**

> [!abstract] 映射规则（三条 + 两个例外）
> 1. **表示 HTML 文档元素的 `Element` 对象通常定义了镜像这些元素 HTML 属性的读/写属性。`Element` 为通用 HTML 属性（如 `id`、`title`、`lang`、`dir`）以及事件处理器属性（如 `onclick`）定义属性。特定于元素的子类型定义那些元素特有的属性。**
> ```javascript
> let image = document.querySelector("#main_image");
> let url = image.src;       // The src attribute is the URL of the image
> image.id === "main_image"  // => true; we looked up the image by id
> ```
> ```javascript
> let f = document.querySelector("form");      // First <form> in the document
> f.action = "https://www.example.com/submit"; // Set the URL to submit it to.
> f.method = "POST";                           // Set the HTTP request type.
> ```
> 2. ★ **有些元素的某些 HTML 属性名映射到不同名字的属性。** 例：**`<input>` 的 HTML `value` 属性由 JavaScript 的 `defaultValue` 属性镜像。`<input>` 元素的 JavaScript `value` 属性包含用户的当前输入，但对 `value` 属性的改变不影响 `defaultValue` 属性，也不影响 `value` 属性（attribute）。**
> 3. **HTML 属性不区分大小写，但 JavaScript 属性名区分大小写。要把属性名转换为 JavaScript 属性名，把它写成小写。但如果该属性超过一个单词，则把第一个单词之后的每个单词的首字母大写** —— 例：**`defaultChecked` 和 `tabIndex`。**
>    ⚠️ **例外：像 `onclick` 这样的事件处理器属性全部小写。**
> 4. ★ **有些 HTML 属性名在 JavaScript 中是保留字。对这些属性，一般规则是给属性名加上 "html" 前缀。** 例：**HTML 的 `for` 属性（`<label>` 元素的）变成 JavaScript 的 `htmlFor` 属性。**
>    ⚠️ **`class` 在 JavaScript 中是保留字，而非常重要的 HTML `class` 属性是这个规则的一个例外：它在 JavaScript 代码中变成 `className`。**
> 5. **表示 HTML 属性的属性通常具有字符串值。但当属性是布尔值或数字值时（例如 `<input>` 元素的 `defaultChecked` 和 `maxLength` 属性），这些属性是布尔值或数字而不是字符串。事件处理器属性的值则总是函数（或 `null`）。**
>
> ⚠️ **注意：这个基于属性的"获取和设置属性值"的 API 没有定义任何从元素上移除属性的方式。特别是：`delete` 运算符不能用于此目的。如果你需要删除一个属性，使用 `removeAttribute()` 方法。**

**The class attribute（class 属性）**

> [!question] 为什么需要 `classList`？
> **HTML 元素的 `class` 属性特别重要。它的值是一个用空格分隔的、应用于该元素并影响其 CSS 样式的 CSS 类列表。** **因为 `class` 在 JavaScript 中是保留字，该属性的值通过 `Element` 对象上的 `className` 属性可用。`className` 属性可以把 class 属性的值作为字符串来设置和返回。**
> **但 class 属性命名得很糟糕：它的值是一个 CSS 类的列表，而不是单个类，而在客户端 JS 编程中，常见的需求是从这个列表中添加和移除单个类名，而不是把列表当作单个字符串来操作。**

> [!abstract] `classList`
> **为此，`Element` 对象定义了一个 `classList` 属性，让你把 class 属性当作一个列表。`classList` 属性的值是一个可迭代的类数组对象。虽然该属性的名字叫 classList，它的行为更像一个"类的集合（set）"，并定义了 `add()`、`remove()`、`contains()` 和 `toggle()` 方法。**
> ```javascript
> // When we want to let the user know that we are busy, we display
> // a spinner. To do this we have to remove the "hidden" class and add the
> // "animated" class (assuming the stylesheets are configured correctly).
> let spinner = document.querySelector("#spinner");
> spinner.classList.remove("hidden");
> spinner.classList.add("animated");
> ```

**Dataset attributes（dataset 属性）**

> [!abstract] `data-*` → `dataset`
> **有时给 HTML 元素附加额外信息很有用，典型情况是 JS 代码将要选择那些元素并以某种方式操作它们。在 HTML 中，任何名字小写且以 `data-` 前缀开头的属性都被认为是有效的，你可以把它们用于任何目的。**
> **这些 "dataset 属性"不会影响它们所在元素的呈现，并且它们定义了一种标准的方式来附加额外数据而不损害文档有效性。**
> **在 DOM 中，`Element` 对象有一个 `dataset` 属性，指向一个对象，该对象的属性对应于去掉前缀后的 `data-` 属性。** ⇒ **`dataset.x` 保存 `data-x` 属性的值。连字符属性映射为 camelCase 属性名：属性 `data-section-number` 变成属性 `dataset.sectionNumber`。**
> ```html
> <h2 id="title" data-section-number="16.1">Attributes</h2>
> ```
> ```javascript
> let number = document.querySelector("#title").dataset.sectionNumber;
> ```

##### 15.3.4 Element Content（p463）

> [!question] "元素的内容"到底是什么？（回到图 15-1 的 `<p>`）
> 有两种回答方式：
> - **内容是 HTML 字符串 `"This is a <i>simple</i> document"`。**
> - **内容是纯文本字符串 `"This is a simple document"`。**
>
> **两种回答都是有效的，且各自都有用。下面的小节解释如何处理元素内容的 HTML 表示和纯文本表示。**

**Element content as HTML（元素内容作为 HTML）**

> [!abstract] `innerHTML` / `outerHTML` / `insertAdjacentHTML()`
> - **读取一个 `Element` 的 `innerHTML` 属性，会以标记字符串的形式返回该元素的内容。在元素上设置该属性会调用 web 浏览器的解析器，并用新字符串的解析结果替换该元素当前的内容。** 可在开发者控制台里试：`document.body.innerHTML = "<h1>Oops</h1>";` ⇒ **整个网页消失，被替换为单个标题 "Oops"**。
> - **web 浏览器非常擅长解析 HTML，设置 `innerHTML` 通常相当高效。** ⚠️ **但注意：用 `+=` 运算符向 `innerHTML` 属性追加文本并不高效，因为它既需要一个"把元素内容序列化为字符串"的步骤，又需要一个"把新字符串解析回元素内容"的步骤。**
> - **`Element` 的 `outerHTML` 属性与 `innerHTML` 类似，只是它的值包含元素自身。** **查询 `outerHTML` 时，值包含该元素的开标签和闭标签；在元素上设置 `outerHTML` 时，新内容会替换该元素自身。**
> - **相关方法 `insertAdjacentHTML()` 允许你把一个任意 HTML 标记字符串插入到指定元素的"相邻"位置。标记作为第二个参数传入，而"相邻"的确切含义取决于第一个参数的值。第一个参数应为 `"beforebegin"`、`"afterbegin"`、`"beforeend"` 或 `"afterend"` 之一。**

> [!warning] ★ 原书最醒目的安全警告（p465，原文为独立警示框）
> **当使用这些 HTML API 时，非常重要的一点是：永远不要把用户输入插入文档。如果你这样做，你就允许恶意用户把他们自己的脚本注入你的应用。详见 "Cross-site scripting"（第 425 页）。**
> ⇒ **这与 §15.1.8 的 XSS 一节直接呼应：`innerHTML` 是 XSS 的头号入口。**

> [!info] 建议复习原书图表：第 465 页 - 图 15-2（`insertAdjacentHTML()` 的插入点）
> 核心结论：**四个位置：`beforebegin`（元素之前）、`afterbegin`（元素内、首子之前）、`beforeend`（元素内、末子之后）、`afterend`（元素之后）。**

**Element content as plain text（元素内容作为纯文本）**

> [!abstract] `textContent`（标准做法）与 `innerText`（弃用）
> ```javascript
> let para = document.querySelector("p"); // First <p> in the document
> let text = para.textContent;            // Get the text of the paragraph
> para.textContent = "Hello World!";      // Alter the text of the paragraph
> ```
> - **有时你想把元素的内容作为纯文本来查询，或把纯文本插入文档（而不必转义 HTML 标记中使用的尖括号和 `&`）。标准做法是用 `textContent` 属性。**
> - **`textContent` 属性由 `Node` 类定义，所以它对 `Text` 节点和 `Element` 节点都有效。对 `Element` 节点，它查找并返回该元素所有后代中的所有文本。**
> - ⚠️ **`Element` 类定义了一个与 `textContent` 类似的 `innerText` 属性。`innerText` 有一些不寻常且复杂的行为，比如试图保留表格格式。但它既没有被良好规范，浏览器间的实现也不兼容，因此不应再使用。**

**Text in `<script>` Elements（`<script>` 元素中的文本 —— 嵌入数据的技巧）**

> [!tip] 用 `<script>` 当"数据容器"
> **内联 `<script>` 元素（即那些没有 `src` 属性的）有一个 `text` 属性，你可以用它取回它们的文本。`<script>` 元素的内容从不被浏览器显示，且 HTML 解析器会忽略 script 内的尖括号和 `&`。这使 `<script>` 元素成为为你的应用嵌入任意文本数据的理想位置。**
> **做法：把该元素的 `type` 属性设为某个能清楚表明"这段 script 不是可执行 JavaScript 代码"的值（如 `"text/x-custom-data"`）。如果你这样做，JavaScript 解释器会忽略该 script，但该元素仍存在于文档树中，其 `text` 属性会把数据返回给你。**
> ⇒ **这就是 §15.1.1 中"在 `<script>` 标签上使用 `type` 属性的两个理由"之一。**

##### 15.3.5 Creating, Inserting, and Deleting Nodes（p466）

> [!abstract] 两套 API
> **我们已经看到如何用 HTML 字符串和纯文本字符串来查询和改动文档内容，也看到了可以遍历 `Document` 以检视构成它的各个 `Element` 和 `Text` 节点。也可以在单个节点的层面上改动文档：`Document` 类定义了创建 `Element` 对象的方法，`Element` 和 `Text` 对象拥有在树中插入、删除和替换节点的方法。**

**创建与追加：**

```javascript
let paragraph = document.createElement("p"); // Create an empty <p> element
let emphasis = document.createElement("em"); // Create an empty <em> element
emphasis.append("World");                    // Add text to the <em> element
paragraph.append("Hello ", emphasis, "!");   // Add text and <em> to <p>
paragraph.prepend("¡");                      // Add more text at start of <p>
paragraph.innerHTML                          // => "¡Hello <em>World</em>!"
```

> [!note] 参数规则
> **`append()` 和 `prepend()` 接受任意数量的参数，参数可以是 `Node` 对象或字符串。字符串参数会自动被转换为 `Text` 节点。**（**你也可以用 `document.createTextNode()` 显式创建 `Text` 节点，但几乎没有什么理由这么做。**）
> **`append()` 把这些参数加到元素的子节点列表末尾；`prepend()` 加到列表开头。**

**插到中间：`before()` / `after()`**

```javascript
// Find the heading element with class="greetings"
let greetings = document.querySelector("h2.greetings");
// Now insert the new paragraph and a horizontal rule after that heading
greetings.after(paragraph, document.createElement("hr"));
```

> [!note] **与 `append()` 和 `prepend()` 一样，`after()` 和 `before()` 接受任意数量的字符串和元素参数，并在把字符串转换为 `Text` 节点后把它们全部插入文档。**
> **`append()` 和 `prepend()` 只定义在 `Element` 对象上，但 `after()` 和 `before()` 对 `Element` 和 `Text` 节点都有效：你可以用它们相对一个 `Text` 节点插入内容。**

> [!warning] ★ 一个元素只能存在于文档中的一个位置
> **注意：元素只能被插入到文档中的一个位置。如果一个元素已经在文档中，而你把它插入到别处，它会被移动到新位置，而不是被复制：**
> ```javascript
> // We inserted the paragraph after this element, but now we
> // move it so it appears before the element instead
> greetings.before(paragraph);
> ```
> **如果你确实想复制一个元素，用 `cloneNode()` 方法，传 `true` 以复制它的全部内容：**
> ```javascript
> // Make a copy of the paragraph and insert it after the greetings element
> greetings.after(paragraph.cloneNode(true));
> ```

**删除与替换：**

```javascript
// Remove the greetings element from the document and replace it with
// the paragraph element (moving the paragraph from its current location
// if it is already inserted into the document).
greetings.replaceWith(paragraph);
// And now remove the paragraph.
paragraph.remove();
```

> [!abstract] 方法小结
> | 方法 | 作用 | 参数 |
> |---|---|---|
> | **`document.createElement(tag)`** | 创建新的空元素 | 标签名 |
> | **`append(...nodes)`** | 加到子节点列表末尾 | 任意个 Node / string |
> | **`prepend(...nodes)`** | 加到子节点列表开头 | 任意个 Node / string |
> | **`before(...nodes)`** | 插到本节点之前（兄弟位） | 任意个 Node / string |
> | **`after(...nodes)`** | 插到本节点之后（兄弟位） | 任意个 Node / string |
> | **`replaceWith(...nodes)`** | 用参数替换本节点 | 任意个 Node / string |
> | **`remove()`** | 从文档中删除本节点 | 无 |
> | **`cloneNode(true)`** | 复制节点（含全部内容） | 布尔 |
>
> ⚠️ **DOM API 还定义了老一代的插入和删除内容的方法：`appendChild()`、`insertBefore()`、`replaceChild()` 和 `removeChild()`。它们比这里展示的方法更难用，永远不该被需要。**

##### 15.3.6 Example: Generating a Table of Contents（p468）

> [!note] Example 15-1 的定位
> **展示了如何为一个文档动态创建目录（TOC）。它演示了前面各节描述的许多文档脚本技术。例子有充分注释，你应该能毫无困难地跟上代码。**
> **运行时机：该脚本在 `DOMContentLoaded` 事件触发时运行，并自动为文档生成目录。**
> **设计约束：它不定义任何全局符号，因此不应与其他脚本冲突。**

> [!abstract] 算法要点（从注释中提取）
> 1. **运行时首先寻找 `id` 为 `"TOC"` 的文档元素。如果没有这样的元素，就在文档开头创建一个。**
> 2. **接着，该函数找出所有 `<h2>` 到 `<h6>` 标签，把它们当作小节标题，并在 TOC 元素内创建一个目录。**
> 3. **该函数给每个小节标题加上小节编号，并把标题包在命名锚点（named anchor）里，以便 TOC 能链接到它们。生成的锚点名字以 "TOC" 开头，所以你应在自己的 HTML 中避免这个前缀。**
> 4. **CSS 类名约定：所有条目都有 class `"TOCEntry"`；条目还有一个对应于小节标题层级的 class —— `<h1>` 标签生成 class 为 `"TOCLevel1"` 的条目，`<h2>` 标签生成 `"TOCLevel2"`，依此类推；插入标题中的小节编号有 class `"TOCSectNum"`。**

**配套样式表（原书给出）：**

```css
#TOC { border: solid black 1px; margin: 10px; padding: 10px; }
.TOCEntry { margin: 5px 0px; }
.TOCEntry a { text-decoration: none; }
.TOCLevel1 { font-size: 16pt; font-weight: bold; }
.TOCLevel2 { font-size: 14pt; margin-left: .25in; }
.TOCLevel3 { font-size: 12pt; margin-left: .5in; }
.TOCSectNum:after { content: ": "; }
/* To hide the section numbers, use this: */
.TOCSectNum { display: none }
```

**代码（前半段）：**

```javascript
document.addEventListener("DOMContentLoaded", () => {
    // Find the TOC container element.
    // If there isn't one, create one at the start of the document.
    let toc = document.querySelector("#TOC");
    if (!toc) {
        toc = document.createElement("div");
        toc.id = "TOC";
        document.body.prepend(toc);
    }
    // Find all section heading elements. We're assuming here that the
    // document title uses <h1> and that sections within the document are
    // marked with <h2> through <h6>.
    let headings = document.querySelectorAll("h2,h3,h4,h5,h6");
    // Initialize an array that keeps track of section numbers.
    let sectionNumbers = [0,0,0,0,0];
    // Now loop through the section header elements we found.
    for(let heading of headings) {
        // Skip the heading if it is inside the TOC container.
        if (heading.parentNode === toc) {
            continue;
        }
        // Figure out what level heading it is.
        // Subtract 1 because <h2> is a level-1 heading.
        let level = parseInt(heading.tagName.charAt(1)) - 1;
        // Increment the section number for this heading level
        // and reset all lower heading level numbers to zero.
        sectionNumbers[level-1]++;
        for(let i = level; i < sectionNumbers.length; i++) {
            sectionNumbers[i] = 0;
        }
        // Now combine section numbers for all heading levels
        // to produce a section number like 2.3.1.
        let sectionNumber = sectionNumbers.slice(0, level).join(".");
        // Add the section number to the section header title.
        // We place the number in a <span> to make it styleable.
        let span = document.createElement("span");
        span.className = "TOCSectNum";
        span.textContent = sectionNumber;
        heading.prepend(span);
        // Wrap the heading in a named anchor so we can link to it.
        let anchor = document.createElement("a");
        let fragmentName = `TOC${sectionNumber}`;
        anchor.name = fragmentName;
```

        heading.before(anchor);    // Insert anchor before heading
        anchor.append(heading);    // and move heading inside anchor
        // Now create a link to this section.
        let link = document.createElement("a");
        link.href = `#${fragmentName}`;     // Link destination
        // Copy the heading text into the link. This is a safe use of
        // innerHTML because we are not inserting any untrusted strings.
        link.innerHTML = heading.innerHTML;
        // Place the link in a div that is styleable based on the level.
        let entry = document.createElement("div");
        entry.classList.add("TOCEntry", `TOCLevel${level}`);
        entry.append(link);
        // And add the div to the TOC container.
        toc.append(entry);
    }
});
```

> [!tip] 这段代码里值得记住的 6 个技巧
> 1. **`document.addEventListener("DOMContentLoaded", ...)`** —— 阶段 1→2 的过渡点（§15.1.5）上执行，**此时 DOM 已完整**。
> 2. **"`anchor.append(heading)`" 会把 heading 从原位置移动进 anchor**（§15.3.5 的"元素只能在一处"规则），**从而实现"用锚点包裹标题"**。
> 3. **`link.innerHTML = heading.innerHTML` 被原书明确标注为安全用法**，理由是"我们没有插入任何不受信任的字符串" ⇒ **与 §15.3.4 的 XSS 警告形成对照：危险与否取决于数据来源，而不是 API 本身。**
> 4. **`entry.classList.add("TOCEntry", \`TOCLevel${level}\`)`** —— **`classList.add()` 一次接受多个类名**。
> 5. **`if (heading.parentNode === toc) continue;`** —— **防止把自己生成的标题再算进去（幂等保护）。**
> 6. **`let level = parseInt(heading.tagName.charAt(1)) - 1;`** —— **`tagName` 返回大写标签名（见 §15.3.2 的 `nodeName`），`charAt(1)` 取数字位**。

> [!info] 建议复习原书图表：第 468-471 页 - Example 15-1（用 DOM API 生成目录）
> 核心结论：**这一个例子把 §15.3.1-§15.3.5 的全部技术串了起来**：`querySelector(All)`、`createElement`、`prepend/append/before/after`、`classList`、`innerHTML`、`textContent`。

#### 15.4 Scripting CSS（p470）

> [!abstract] 定位
> **我们已经看到 JavaScript 可以控制 HTML 文档的逻辑结构和内容。它也可以通过编写 CSS 脚本来控制那些文档的视觉外观和布局。下面的小节解释 JavaScript 代码可以用来操作 CSS 的几种不同技术。**
> ⚠️ **这是一本关于 JavaScript 的书，不是关于 CSS 的书，本节假定你已经具备如何用 CSS 为 HTML 内容设置样式的实用知识。**

> [!note] 常被用 JS 来脚本化的 CSS 样式（原书列举）
> - **把 `display` 样式设为 `"none"` 会隐藏一个元素。之后你可以通过把 `display` 设为某个其他值来显示该元素。**
> - **你可以通过把 `position` 样式设为 `"absolute"`、`"relative"` 或 `"fixed"`，然后把 `top` 和 `left` 样式设为所需坐标，来动态定位元素。** ⇒ **这在用 JavaScript 显示模态对话框和 tooltip 这类动态内容时很重要。**
> - **你可以用 `transform` 样式平移、缩放和旋转元素。**
> - **你可以用 `transition` 样式为其他 CSS 样式的改变制作动画。这些动画由 web 浏览器自动处理，不需要 JavaScript，但你可以用 JavaScript 来启动这些动画。**

##### 15.4.1 CSS Classes（p471）

> [!abstract] 最简单的方式
> **用 JavaScript 影响文档内容样式的最简单方式，是在 HTML 标签的 class 属性上添加和移除 CSS 类名。用 `Element` 对象的 `classList` 属性很容易做到这一点**（见 §15.3.3 "The class attribute"）。

```css
.hidden {
  display:none;
}
```

```javascript
// Assume that this "tooltip" element has class="hidden" in the HTML file.
// We can make it visible like this:
document.querySelector("#tooltip").classList.remove("hidden");
// And we can hide it again like this:
document.querySelector("#tooltip").classList.add("hidden");
```

##### 15.4.2 Inline Styles（p471）

> [!question] 为什么需要内联样式？
> **接着前面的 tooltip 例子：假设文档结构中只有一个 tooltip 元素，我们想在显示它之前动态定位它。一般来说，我们不可能为 tooltip 的每个可能位置创建一个不同的样式表类，所以 `classList` 属性在定位这件事上帮不了我们。**
> ⇒ **这种情况下，我们需要脚本化 tooltip 元素的 `style` 属性，设置特定于那一个元素的内联样式。**

> [!abstract] `style` 属性不是字符串
> **DOM 在所有 `Element` 对象上定义了一个对应于 `style` 属性的 `style` 属性。但与大多数此类属性不同，`style` 属性不是一个字符串，而是一个 `CSSStyleDeclaration` 对象：即以文本形式出现在 `style` 属性中的那些 CSS 样式的"已解析"表示。**

```javascript
function displayAt(tooltip, x, y) {
    tooltip.style.display = "block";
    tooltip.style.position = "absolute";
    tooltip.style.left = `${x}px`;
    tooltip.style.top = `${y}px`;
}
```

> [!warning] 命名约定（CSS 属性 → JavaScript 属性）
> **许多 CSS 样式属性（如 `font-size`）的名字中含有连字符。在 JavaScript 中，连字符被解释为减号，不允许出现在属性名或其他标识符中。因此，`CSSStyleDeclaration` 对象的属性名与真实 CSS 属性名略有不同。**
> **如果一个 CSS 属性名含有一个或多个连字符，`CSSStyleDeclaration` 的属性名由"去掉连字符、并把紧跟每个连字符的那个字母大写"构成。** 例：**CSS 属性 `border-left-width` 通过 JavaScript 的 `borderLeftWidth` 属性访问；CSS 的 `font-family` 属性在 JavaScript 中写作 `fontFamily`。**

> [!warning] 三条值规则（高频易错）
> 1. **在操作 `CSSStyleDeclaration` 对象的样式属性时，记住所有值都必须被指定为字符串。** 在样式表或 style 属性中你可以写 `display: block; font-family: sans-serif; background-color: #ffffff;`，**但要用 JavaScript 对元素 `e` 完成同样的事，你必须给所有值加引号：**
> ```javascript
> e.style.display = "block";
> e.style.fontFamily = "sans-serif";
> e.style.backgroundColor = "#ffffff";
> ```
> **注意分号在字符串外面 —— 这些只是普通的 JavaScript 分号；你在 CSS 样式表中使用的分号并不作为你用 JavaScript 设置的字符串值的一部分。**
> 2. ★ **记住许多 CSS 属性需要单位，如表示像素的 "px" 或表示磅的 "pt"。因此下面这样设置 `marginLeft` 是不正确的：**
> ```javascript
> e.style.marginLeft = 300;    // Incorrect: this is a number, not a string
> e.style.marginLeft = "300";  // Incorrect: the units are missing
> ```
> **在 JavaScript 中设置样式属性时需要单位，就像在样式表中设置样式属性时需要单位一样。正确写法：**
> ```javascript
> e.style.marginLeft = "300px";
> ```
> **如果你想把一个 CSS 属性设为一个计算出来的值，务必在计算末尾追加单位：**
> ```javascript
> e.style.left = `${x0 + left_border + left_padding}px`;
> ```
> 3. **回想一下：有些 CSS 属性（如 `margin`）是其他属性（如 `margin-top`、`margin-right`、`margin-bottom`、`margin-left`）的快捷方式。`CSSStyleDeclaration` 对象也有对应于这些快捷属性的属性。** 例：**`e.style.margin = \`${top}px ${right}px ${bottom}px ${left}px\`;`**

> [!tip] 整体读写内联样式
> **有时你可能发现把元素的内联样式作为单个字符串值来设置或查询比作为 `CSSStyleDeclaration` 对象更容易。为此，你可以用 `Element` 的 `getAttribute()` 和 `setAttribute()` 方法，或用 `CSSStyleDeclaration` 对象的 `cssText` 属性：**
> ```javascript
> // Copy the inline styles of element e to element f:
> f.setAttribute("style", e.getAttribute("style"));
> // Or do it like this:
> f.style.cssText = e.style.cssText;
> ```

> [!warning] 查询 `style` 的三个陷阱
> **查询一个元素的 `style` 属性时，记住：**
> 1. **它只表示该元素的内联样式**，**而大多数元素的大多数样式是在样式表中指定的，而不是内联的。**
> 2. **查询 `style` 属性时得到的值会使用"HTML 属性上实际使用的"单位和快捷属性格式**，**你的代码可能不得不做一些复杂的解析来解释它们。**
> 3. ⇒ **一般而言，如果你想查询一个元素的样式，你大概想要的是"计算样式（computed style）"，下一小节讨论它。**

##### 15.4.3 Computed Styles（p473）

> [!abstract] 定义
> **一个元素的计算样式（computed style）是浏览器从"该元素的内联样式 + 所有样式表中所有适用的样式规则"推导（或计算）出来的一组属性值：它就是实际用于显示该元素的那组属性。**
> - **与内联样式一样，计算样式也用 `CSSStyleDeclaration` 对象表示。**
> - ★ **但与内联样式不同，计算样式是只读的。你不能设置这些样式**，**但该元素的计算 `CSSStyleDeclaration` 对象让你能够确定浏览器在渲染该元素时实际使用了哪些样式属性值。**

```javascript
let title = document.querySelector("#section1title");
let styles = window.getComputedStyle(title);
let beforeStyles = window.getComputedStyle(title, "::before");
```

> [!note] `getComputedStyle()`
> **用 `Window` 对象的 `getComputedStyle()` 方法获取一个元素的计算样式。该方法的第一个参数是想要其计算样式的元素。可选的第二个参数用于指定一个 CSS 伪元素，如 `"::before"` 或 `"::after"`。**
> **返回值是一个 `CSSStyleDeclaration` 对象，表示所有应用于指定元素（或伪元素）的样式。**

> [!abstract] 计算样式 vs 内联样式：四个重要区别
> | # | 区别 |
> |---|---|
> | 1 | **计算样式属性是只读的。** |
> | 2 | **计算样式属性是绝对的：像百分比和磅这样的相对单位被转换为绝对值。任何指定尺寸的属性（如边距尺寸或字体尺寸）都会有一个以像素度量的值。这个值会是带 "px" 后缀的字符串**，所以**你仍然需要解析它，但你不必担心解析或转换其他单位。值为颜色的属性会以 `rgb()` 或 `rgba()` 格式返回。** |
> | 3 | ★ **快捷属性不被计算 —— 只有它们所基于的基础属性被计算。不要查询 `margin` 属性，而要用 `marginLeft`、`marginTop` 等。类似地，不要查询 `border` 甚至 `borderWidth`，而要用 `borderLeftWidth`、`borderTopWidth` 等。** |
> | 4 | **计算样式的 `cssText` 属性是 undefined。** |

> [!warning] 计算样式的两个"查不到你想要的"例子
> **`getComputedStyle()` 返回的 `CSSStyleDeclaration` 对象通常比从该元素的内联 `style` 属性得到的那个包含更多信息。但计算样式可能很棘手，查询它们并不总是提供你期望的信息。**
> 1. **考虑 `font-family` 属性：它接受一个逗号分隔的、为跨平台可移植性而列的期望字体族列表。当你查询计算样式的 `fontFamily` 属性时，你只是得到"适用于该元素的最具体的 font-family 样式"的值。这可能返回一个像 `"arial,helvetica,sans-serif"` 这样的值，它并不告诉你实际使用的是哪种字体。**
> 2. **类似地，如果一个元素不是绝对定位的，试图通过其计算样式的 `top` 和 `left` 属性查询它的位置和尺寸，常常返回值 `auto`。这是一个完全合法的 CSS 值，但大概不是你要找的东西。**
>
> ⚠️ **尽管 CSS 可以用来精确指定文档元素的位置和尺寸，但查询元素的计算样式并不是确定元素尺寸和位置的首选方式。见 §15.5.2 有一个更简单、可移植的替代方案。**

##### 15.4.4 Scripting Stylesheets（p474）

> [!abstract] 样式表本身也是 DOM 节点
> **除了脚本化 class 属性和内联样式，JavaScript 还可以操作样式表自身。样式表通过 `<style>` 标签或 `<link rel="stylesheet">` 标签与 HTML 文档关联。这两者都是常规 HTML 标签**，**所以你可以给它们都加上 `id` 属性，然后用 `document.querySelector()` 查找它们。**

**技巧 1：用 `disabled` 开关整张样式表（浅色 / 深色主题切换）**

```javascript
// This function switches between the "light" and "dark" themes
function toggleTheme() {
    let lightTheme = document.querySelector("#light-theme");
    let darkTheme = document.querySelector("#dark-theme");
    if (darkTheme.disabled) {          // Currently light, switch to dark
        lightTheme.disabled = true;
        darkTheme.disabled = false;
    } else {                           // Currently dark, switch to light
        lightTheme.disabled = false;
        darkTheme.disabled = true;
    }
}
```

**技巧 2：插入新的 `<link rel="stylesheet">`（切换主题文件）**

```javascript
function setTheme(name) {
    // Create a new <link rel="stylesheet"> element to load the named stylesheet
    let link = document.createElement("link");
    link.id = "theme";
    link.rel = "stylesheet";
    link.href = `themes/${name}.css`;
    // Look for an existing link with id "theme"
    let currentTheme = document.querySelector("#theme");
    if (currentTheme) {
        // If there is an existing theme, replace it with the new one.
        currentTheme.replaceWith(link);
    } else {
        // Otherwise, just insert the link to the theme stylesheet.
        document.head.append(link);
    }
}
```

**技巧 3：直接插入含 `<style>` 的 HTML 字符串（原书称之为 "a fun trick"）**

```javascript
document.head.insertAdjacentHTML(
    "beforeend",
    "<style>body{transform:rotate(180deg)}</style>"
);
```

> [!note] 原书明确略过的一块
> **浏览器定义了一个 API，允许 JavaScript 深入样式表内部，以查询、修改、插入和删除该样式表中的样式规则。这个 API 过于专门化，本书不记录它。你可以在 MDN 上搜索 "CSSStyleSheet" 和 "CSS Object Model" 来了解它。**

##### 15.4.5 CSS Animations and Events（p476）

```css
.transparent { opacity: 0; }
.fadeable { transition: opacity .5s ease-in }
```

> [!abstract] 淡出 / 淡入的完整机制
> - **如果你把第一个样式应用到一个元素，它会完全透明因而不可见。**
> - **但如果你应用第二个样式，它告诉浏览器：当该元素的 opacity 改变时，该改变应在 0.5 秒的周期内被动画化；`"ease-in"` 指定该 opacity 变化动画应当开始得慢、然后加速。**
> - **假设你的 HTML 文档含有一个带 "fadeable" class 的元素：** `<div id="subscribe" class="fadeable notification">...</div>`
> - **在 JavaScript 中你可以添加 "transparent" class：**
> ```javascript
> document.querySelector("#subscribe").classList.add("transparent");
> ```
> **这个元素被配置为对 opacity 变化做动画。添加 "transparent" class 改变了 opacity 并触发一次动画：浏览器把该元素"淡出"，使它在半秒的周期内变成完全透明。**
> - **反过来也成立：如果你移除一个 "fadeable" 元素的 "transparent" class，那也是一次 opacity 变化，该元素会淡回来并再次可见。**
> - ★ **JavaScript 不必做任何工作来让这些动画发生：它们是纯粹的 CSS 效果。但 JavaScript 可以被用来触发它们。**

> [!abstract] CSS Transition 的三个事件（用 JS 监控进度）
> **JavaScript 也可以用来监控一个 CSS transition 的进度，因为 web 浏览器会在 transition 的开始和结束时触发事件。**
>
> | 事件 | 触发时机 |
> |---|---|
> | **`"transitionrun"`** | **transition 首次被触发时派发。这可能发生在任何视觉变化开始之前 —— 当指定了 `transition-delay` 样式时** |
> | **`"transitionstart"`** | **一旦视觉变化开始，派发此事件** |
> | **`"transitionend"`** | **动画完成时派发** |
>
> **所有这些事件的目标当然是被动画化的元素。传给这些事件处理器的事件对象是一个 `TransitionEvent` 对象。它有一个 `propertyName` 属性（指定正在被动画化的 CSS 属性）和一个 `elapsedTime` 属性（对于 `"transitionend"` 事件，指定自 `"transitionstart"` 事件以来经过了多少秒）。**

> [!abstract] CSS Animations 的三个事件
> **除了 transitions，CSS 还支持一种更复杂的动画形式，简称 "CSS Animations"。它们使用诸如 `animation-name` 和 `animation-duration` 这样的 CSS 属性，以及一个特殊的 `@keyframes` 规则来定义动画细节。CSS 动画如何工作的细节超出本书范围，但同样地：如果你在一个 CSS 类上定义了全部动画属性，那么你就可以通过把该类添加到要被动画化的元素上，用 JavaScript 触发该动画。**
> **而且像 CSS transitions 一样，CSS animations 也会触发你的 JS 代码可以监听的事件：**
>
> | 事件 | 触发时机 |
> |---|---|
> | **`"animationstart"`** | **动画开始时派发** |
> | **`"animationend"`** | **动画完成时派发** |
> | **`"animationiteration"`** | **如果动画重复多次，则在每次重复之后派发（最后一次除外）** |
>
> **事件目标是被动画化的元素，传给处理器函数的事件对象是一个 `AnimationEvent` 对象。这些事件包括一个 `animationName` 属性（指定定义该动画的 `animation-name` 属性）和一个 `elapsedTime` 属性（指定自动画开始以来经过了多少秒）。**

#### 15.5 Document Geometry and Scrolling（p476）

> [!abstract] 两种模型的切换
> **到目前为止，本章把文档看作元素和文本节点的抽象树。但当浏览器在一个窗口中渲染文档时，它创建了文档的一个可视化表示，其中每个元素都有一个位置和一个尺寸。**
> **web 应用常常可以把文档当作元素树，而不必考虑这些元素如何在屏幕上渲染。但有时有必要确定一个元素的精确几何。例如：如果你想用 CSS 把一个元素（如 tooltip）动态定位在某个普通的、由浏览器定位的元素旁边，你就需要能够确定那个元素的位置。**
> **下面的小节解释如何在文档的抽象树模型和文档在浏览器窗口中布局的几何坐标视图之间来回切换。**

##### 15.5.1 Document Coordinates and Viewport Coordinates（p476）

> [!abstract] 两套坐标系
> **一个文档元素的位置以 CSS 像素度量，x 坐标向右递增，y 坐标向下递增。但有两个不同的点可以作为坐标系原点：一个元素的 x 和 y 坐标可以相对于文档的左上角，也可以相对于显示该文档的视口（viewport）的左上角。**
> - **在顶层窗口和标签页中，"视口"是浏览器中实际显示文档内容的那部分：它不包括菜单、工具栏和标签页等浏览器"外壳（chrome）"。**
> - **对于显示在 `<iframe>` 标签中的文档，是 DOM 中的 iframe 元素定义了嵌套文档的视口。**
> - ⚠️ **无论哪种情况，当我们谈论一个元素的位置时，我们必须说清我们是在使用文档坐标还是视口坐标。（注意：视口坐标有时被称为"窗口坐标"。）**

**转换规则：加减滚动偏移量**
- **如果文档小于视口，或者它没有被滚动，文档的左上角就在视口的左上角，文档坐标系与视口坐标系相同。**
- **但一般而言，要在两个坐标系之间转换，我们必须加上或减去滚动偏移。** 例：**如果一个元素在文档坐标中的 y 坐标为 200 像素，而用户向下滚动了 75 像素，那么该元素在视口坐标中的 y 坐标就是 125 像素。反之，如果用户在水平方向把视口滚动了 200 像素后，一个元素在视口坐标中的 x 坐标为 400，那么该元素在文档坐标中的 x 坐标就是 600。**

> [!question] ★ 为什么"文档坐标"在 web 上其实不成立？
> **如果我们用"印刷纸质文档"的心智模型，合乎逻辑的假设是：文档中每个元素都必须在文档坐标中有一个唯一位置，无论用户滚动了多少。那是纸质文档一个吸引人的性质，对简单的 web 文档也成立，但一般而言，文档坐标在 web 上其实行不通。**
> **问题在于：CSS 的 `overflow` 属性允许文档内的元素包含比它能显示的更多的内容。元素可以拥有自己的滚动条，并充当其所含内容的视口。web 允许"滚动文档中的滚动元素"这一事实，意味着根本不可能用一个单一的 (x,y) 点来描述一个元素在文档中的位置。**
> ⇒ **因为文档坐标其实行不通，客户端 JavaScript 倾向于使用视口坐标。例如：下面描述的 `getBoundingClientRect()` 和 `elementFromPoint()` 方法使用视口坐标，鼠标和指针事件对象的 `clientX` 和 `clientY` 属性也使用这个坐标系。**

> [!tip] `position` 与坐标系的对应关系
> - **`position:fixed` ⇒ `top` 和 `left` 被解释为视口坐标。**
> - **`position:relative` ⇒ 元素相对于"如果它没有设置 position 属性时本该在的位置"定位。**
> - **`position:absolute` ⇒ `top` 和 `left` 相对于文档，或相对于最近的"已定位的"包含元素。** ⇒ **例如：一个绝对定位的元素位于一个相对定位的元素内部时，它相对于该容器元素定位，而不是相对于整个文档。**
> - ★ **实用技巧：有时创建一个 `top` 和 `left` 均设为 0 的相对定位容器（于是该容器正常布局），以便为它所包含的绝对定位元素建立一个新的坐标系原点，是非常有用的。我们可以把这个新坐标系称为"容器坐标"，以区别于文档坐标和视口坐标。**

**CSS Pixels（CSS 像素）**

> [!note] 软件像素与硬件像素解耦
> **如果你（像我一样）年纪大到还记得分辨率为 1024×768 的显示器和 320×480 的触屏手机，你可能仍然认为"像素"指的是硬件中的一个"图像元素"。今天的 4K 显示器和 "retina" 显示屏分辨率如此之高，以至于软件像素已经与硬件像素解耦。一个 CSS 像素 —— 因而一个客户端 JavaScript 像素 —— 实际上可能由多个设备像素组成。**
> - **`Window` 对象的 `devicePixelRatio` 属性指定每个软件像素使用多少个设备像素。** 例：**"dpr" 为 2 意味着每个软件像素实际上是一个 2×2 的硬件像素网格。**
> - **`devicePixelRatio` 的值取决于你的硬件的物理分辨率、操作系统中的设置、以及浏览器中的缩放级别。**
> - ⚠️ **`devicePixelRatio` 不必是整数。** 例：**如果你使用的 CSS 字体大小为 "12px" 而设备像素比为 2.5，那么实际的字体大小（以设备像素计）是 30。**
> - **因为我们在 CSS 中使用的像素值不再直接对应于屏幕上的单个像素，像素坐标不再需要是整数。如果 `devicePixelRatio` 是 3，那么坐标 3.33 完全说得通；而如果该比值实际上是 2，那么坐标 3.33 会被向上取整到 3.5。**

##### 15.5.2 Querying the Geometry of an Element（p479）

> [!abstract] `getBoundingClientRect()`
> **你可以通过调用元素的 `getBoundingClientRect()` 方法来确定它的尺寸（包括 CSS 边框和内边距，但不包括外边距）和位置（以视口坐标表示）。**
> - **它不接受参数，返回一个带有 `left`、`right`、`top`、`bottom`、`width` 和 `height` 属性的对象。**
> - **`left` 和 `top` 属性给出元素左上角的 x 和 y 坐标，`right` 和 `bottom` 属性给出右下角的坐标。这些值之间的差就是 `width` 和 `height` 属性。**

> [!warning] 块级元素 vs 行内元素
> - **块级元素，如图像、段落和 `<div>` 元素，在被浏览器布局时总是矩形的。**
> - **但行内元素，如 `<span>`、`<code>` 和 `<b>` 元素，可能跨多行，因而可能由多个矩形组成。** 例：**想象 `<em>` 和 `</em>` 标签之间的一些文本恰好被显示为跨两行。它的矩形由第一行的末尾和第二行的开头组成。** **如果你对这个元素调用 `getBoundingClientRect()`，其包围矩形会包括两行的整个宽度。**
> - ⇒ **如果你想查询行内元素的各个单独矩形，调用 `getClientRects()` 方法，获得一个只读的类数组对象，其元素是与 `getBoundingClientRect()` 返回的类似的矩形对象。**

##### 15.5.3 Determining the Element at a Point（p480）

> [!abstract] `Document.elementFromPoint()`（反向查询）
> **`getBoundingClientRect()` 让我们确定一个元素在视口中的当前位置。有时我们想走相反的方向：确定视口中给定位置上是什么元素。你可以用 `Document` 对象的 `elementFromPoint()` 方法来确定这一点。**
> - **用某个点的 x 和 y 坐标调用该方法（使用视口坐标，而不是文档坐标：鼠标事件的 `clientX` 和 `clientY` 坐标就可以用），`elementFromPoint()` 返回位于指定位置的 `Element` 对象。**
> - **用于选择元素的命中检测算法没有被精确规范，但该方法的意图是：返回该位置上最内层（嵌套最深）和最上层（CSS `z-index` 属性最高）的元素。**

##### 15.5.4 Scrolling（p480）

> [!abstract] `scrollTo()` / `scrollBy()` / `scrollIntoView()`
> **1. `Window` 对象的 `scrollTo()` 方法接受一个点的 x 和 y 坐标（以文档坐标表示），并把这些设为滚动条偏移量。也就是说，它滚动窗口，使指定点位于视口的左上角。**
> - **如果你指定的点太靠近文档底部或太靠近右边缘，浏览器会把它尽可能移动到接近左上角的位置，但无法完全到达。**
> - **下面这段代码滚动浏览器，使文档最底部的"一页"可见：**
> ```javascript
> // Get the heights of the document and viewport.
> let documentHeight = document.documentElement.offsetHeight;
> let viewportHeight = window.innerHeight;
> // And scroll so the last "page" shows in the viewport
> window.scrollTo(0, documentHeight - viewportHeight);
> ```
>
> **2. `Window` 的 `scrollBy()` 方法类似于 `scrollTo()`，但它的参数是相对的，会被加到当前滚动位置上：**
> ```javascript
> // Scroll 50 pixels down every 500 ms. Note there is no way to turn this off!
> setInterval(() => { scrollBy(0,50)}, 500);
> ```
>
> **3. 平滑滚动：传单个对象参数而不是两个数字：**
> ```javascript
> window.scrollTo({
>   left: 0,
>   top: documentHeight - viewportHeight,
>   behavior: "smooth"
> });
> ```
>
> **4. `scrollIntoView()`：通常我们不是想滚动到文档中的某个数字位置，而只是想滚动到让文档中某个元素可见。你可以在想要的 HTML 元素上调用 `scrollIntoView()` 方法来做到这一点。该方法确保调用它的元素在视口中可见。**
> - **默认情况下，它试图把该元素的顶边放在视口顶部或顶部附近。如果传 `false` 作为唯一参数，它试图把该元素的底边放在视口底部。浏览器还会在需要时水平滚动视口以使该元素可见。**
> - **你也可以给 `scrollIntoView()` 传一个对象，设置 `behavior:"smooth"` 属性实现平滑滚动。你可以设置 `block` 属性指定元素应在垂直方向被放在哪里，设置 `inline` 属性指定需要水平滚动时它在水平方向应如何放置。这两个属性的合法值都是 `start`、`end`、`nearest` 和 `center`。**

##### 15.5.5 Viewport Size, Content Size, and Scroll Position（p481）

**浏览器窗口级：**
- **视口尺寸由 `window.innerWidth` 和 `window.innerHeight` 属性给出。**（**为移动设备优化的网页常在其 `<head>` 中使用 `<meta name="viewport">` 标签来为页面设置期望的视口宽度。**）
- **文档的总尺寸与 `<html>` 元素（`document.documentElement`）的尺寸相同。你可以对 `document.documentElement` 调用 `getBoundingClientRect()` 来获得文档的宽度和高度，或者用 `document.documentElement` 的 `offsetWidth` 和 `offsetHeight` 属性。**
- **文档在其视口内的滚动偏移可由 `window.scrollX` 和 `window.scrollY` 获得。它们是只读属性，所以你不能设置它们来滚动文档：请改用 `window.scrollTo()`。**

**元素级（每个 `Element` 对象定义三组属性）：**

```javascript
offsetWidth     clientWidth      scrollWidth
offsetHeight    clientHeight     scrollHeight
offsetLeft      clientLeft       scrollLeft
offsetTop       clientTop        scrollTop
offsetParent
```

> [!abstract] 三组属性对照表
> | 组 | 含义 | 是否只读 |
> |---|---|---|
> | **`offsetWidth` / `offsetHeight`** | **返回元素在屏幕上的尺寸（CSS 像素）。返回的尺寸包括元素的边框和内边距，但不包括外边距** | 只读 |
> | **`offsetLeft` / `offsetTop`** | **返回元素的 x 和 y 坐标。对许多元素，这些值是文档坐标；但对"已定位元素"的后代以及某些其他元素（如表格单元格），这些属性返回相对于某个祖先元素而非文档本身的坐标** | 只读 |
> | **`offsetParent`** | **指明上述属性是相对于哪个元素的** | 只读 |
> | **`clientWidth` / `clientHeight`** | **与 `offsetWidth` / `offsetHeight` 类似，只是它们不包括边框尺寸 —— 只包括内容区及其内边距** | 只读 |
> | **`clientLeft` / `clientTop`** | **不太有用：它们返回元素内边距外侧与边框外侧之间的水平和垂直距离。通常这些值就是左边框和上边框的宽度** | 只读 |
> | **`scrollWidth` / `scrollHeight`** | **返回元素内容区的尺寸 + 其内边距 + 任何溢出内容。当内容没有溢出、正好放得下时，这些属性与 `clientWidth` 和 `clientHeight` 相同；但当存在溢出时，它们包含溢出内容，返回比 `clientWidth` 和 `clientHeight` 更大的值** | 只读 |
> | **`scrollLeft` / `scrollTop`** | **给出元素内容在该元素视口内的滚动偏移** | ★ **可写！你可以设置它们来滚动元素内的内容** |

> [!note] 两个补充
> 1. **对所有这里描述的其他属性而言它们都是只读的，但 `scrollLeft` 和 `scrollTop` 是可写属性。**（**在大多数浏览器中，`Element` 对象也像 `Window` 对象一样有 `scrollTo()` 和 `scrollBy()` 方法，但它们尚未被普遍支持。**）
> 2. **对 `<i>`、`<code>` 和 `<span>` 这样的行内元素，`client*` 属性全部返回 0。**

#### 15.6 Web Components（p482）

> [!abstract] 动机
> **HTML 是一种用于文档标记的语言，并为此定义了丰富的标签集。在过去三十年里，它已经成为一种被用来描述 web 应用用户界面的语言，但像 `<input>` 和 `<button>` 这样的基础 HTML 标签对现代 UI 设计来说是不够的。web 开发者能够让它工作，但只能通过使用 CSS 和 JavaScript 来增强基础 HTML 标签的外观和行为。**
> **考虑一个典型的用户界面组件，比如图 15-3 所示的搜索框（search box）。**
> **HTML `<input>` 元素可以用来接受用户的单行输入，但它没有任何方式来显示图标，比如左边的放大镜和右边的取消 X。为了在 web 上实现一个像这样的现代 UI 元素，我们至少需要使用四个 HTML 元素**：**一个 `<input>` 元素用于接受和显示用户输入，两个 `<img>` 元素（或者在本例中，两个显示 Unicode 字形的 `<span>` 元素），以及一个容器 `<div>` 元素来容纳那三个子元素。**
> **此外，我们必须用 CSS 隐藏 `<input>` 元素的默认边框并为容器定义边框。而且我们需要用 JavaScript 让所有 HTML 元素协同工作 —— 例如，当用户点击 X 图标时，我们需要一个事件处理器来清空 `<input>` 元素中的输入。**
> **每次你想在 web 应用中显示一个搜索框都要做这么多工作，是很费劲的；而今天大多数 web 应用并不是用"裸" HTML 编写的。相反，许多 web 开发者使用像 React 和 Angular 这样支持创建可复用 UI 组件（如这里所示的搜索框）的框架。**
> ★ **Web components 是这些框架的一个浏览器原生替代方案**，**它基于三项相对较新的 web 标准补充，这些补充允许 JavaScript 用"作为自包含、可复用 UI 组件工作的新标签"来扩展 HTML。**
> **下面的小节解释如何在你自己的网页中使用其他开发者定义的 web components，然后解释 web components 所基于的三项技术，最后在一个实现图 15-3 中搜索框元素的例子里把三者串起来。**

> [!info] 建议复习原书图表：第 482 页 - 图 15-3（一个搜索框 UI 组件）
> 核心结论：**一个"现代搜索框"在裸 HTML 下至少需要 4 个元素 + CSS + JS**，这正是 Web Components 要解决的问题。

##### 15.6.1 Using Web Components（p482）

> [!abstract] 使用步骤与约束
> 1. **Web components 是用 JavaScript 定义的，所以要在你的 HTML 文件中使用一个 web component，你需要包含定义该组件的 JavaScript 文件。**
>    **因为 web components 是一项相对较新的技术，它们常被编写为 JavaScript 模块**，所以你可能这样在你的 HTML 中包含一个：
> ```html
> <script type="module" src="components/search-box.js">
> ```
> 2. ★ **Web components 定义它们自己的 HTML 标签名，有一个重要限制：那些标签名必须包含一个连字符。**（**这意味着 HTML 的未来版本可以引入不带连字符的新标签，并且这些标签不会与任何人的 web component 冲突。**）
> 3. **要使用一个 web component，只需在你的 HTML 文件中使用它的标签：**
> ```html
> <search-box placeholder="Search..."></search-box>
> ```
> 4. **Web components 可以像常规 HTML 标签一样拥有属性；你所用组件的文档应当告诉你支持哪些属性。**
> 5. ⚠️ **Web components 不能用自闭合标签定义。例如你不能写 `<search-box/>`。你的 HTML 文件必须同时包含开标签和闭标签。**
> 6. **与常规 HTML 元素一样，有些 web components 被编写成期望有子元素，另一些则被编写成不期望（并且不会显示）子元素。有些 web components 被编写成可以有选择地接受带有特殊标记的子元素，这些子元素会出现在命名的"插槽（slots）"中。**

**图 15-3 中、并在 Example 15-3 中实现的 `<search-box>` 组件为它显示的两个图标使用了 "slots"。如果你想用一个带不同图标的 `<search-box>`，你可以用这样的 HTML：**

```html
<search-box>
  <img src="images/search-icon.png" slot="left"/>
  <img src="images/cancel-icon.png" slot="right"/>
</search-box>
```

> [!note] `slot` 属性与"升级（upgrade）"机制
> - **`slot` 属性是对 HTML 的一个扩展，用于指定哪些子元素应该去哪里。插槽名 —— 本例中是 "left" 和 "right" —— 由 web component 定义。如果你使用的组件支持插槽，这一点应当包含在它的文档中。**
> - ★ **我之前提到 web components 常被实现为 JavaScript 模块，并可以用 `<script type="module">` 标签加载到 HTML 文件中。你可能记得本章开头说过：模块是在文档内容被解析之后加载的，就像它们有一个 defer 标签一样。所以这意味着 web 浏览器通常会在运行"告诉它 `<search-box>` 是什么"的代码之前，就解析和渲染像 `<search-box>` 这样的标签。在使用 web components 时，这是正常的。**
>   **web 浏览器中的 HTML 解析器很灵活，并且对它们不理解的输入非常宽容。当它们在组件被定义之前遇到一个 web component 标签时，它们会往 DOM 树中添加一个通用的 `HTMLElement`，即使它们不知道该拿它怎么办。之后，当该自定义元素被定义时，这个通用元素会被"升级（upgraded）"，从而看起来和行为都符合预期。**

> [!tip] 避免"未定义时闪烁/错位"的 CSS 技巧
> **如果一个 web component 有子元素，那么在组件被定义之前，那些子元素可能会被显示得很不正确。你可以用这个 CSS 让 web components 在被定义之前保持隐藏：**
> ```css
> /*
>  * Make the <search-box> component invisible before it is defined.
>  * And try to duplicate its eventual layout and size so that nearby
>  * content does not move when it becomes defined.
>  */
> search-box:not(:defined) {
>     opacity:0;
>     display: inline-block;
>     width: 300px;
>     height: 50px;
> }
> ```
> ⇒ **`:not(:defined)` 伪类是 Web Components 的关键 CSS 钩子。**

> [!warning] 从 JS 中查询 web component 的时机
> **像常规 HTML 元素一样，web components 也可以在 JavaScript 中使用。如果你在网页中包含了一个 `<search-box>` 标签，那么你可以用 `querySelector()` 和适当的 CSS 选择器获得对它的引用，就像对任何其他 HTML 标签一样。**
> ⚠️ **一般而言，只有在定义了该组件的模块运行之后这样做才有意义，所以要小心不要在太早的时候查询 web components。**
> **Web component 的实现通常（但这不是硬性要求）为它们支持的每个 HTML 属性定义一个 JavaScript 属性。而且，像 HTML 元素一样，它们也可能定义有用的方法。同样地，你所用 web component 的文档应当指明哪些属性和方法对你的 JavaScript 代码可用。**

**DocumentFragment Nodes（插入 §15.6.2 之前的必要铺垫）**

> [!abstract] 为什么需要 `DocumentFragment`
> **在我们讲 web component API 之前，需要简短地回到 DOM API 来解释什么是 `DocumentFragment`。**
> **DOM API 把文档组织成一棵 `Node` 对象树，其中一个 Node 可以是 `Document`、`Element`、`Text` 节点，甚至 `Comment`。但这些节点类型都不允许你表示"由一组兄弟节点组成、但没有它们的父节点"的文档片段。这就是 `DocumentFragment` 的用武之地：它是另一种 Node 类型，当你想把一组兄弟节点作为一个单元来操作时，它充当一个临时的父节点。**
>
> - **你可以用 `document.createDocumentFragment()` 创建一个 `DocumentFragment` 节点。**
> - **一旦你有了一个 `DocumentFragment`，你就可以像使用 `Element` 一样使用它，并向它 `append()` 内容。**
> - ⚠️ **`DocumentFragment` 与 `Element` 的不同在于它没有父节点。但更重要的是：当你把一个 `DocumentFragment` 节点插入文档时，被插入的不是 `DocumentFragment` 本身，而是它的所有子节点。**

##### 15.6.2 HTML Templates（p485）

> [!abstract] `<template>` 的定位
> **HTML `<template>` 标签与 web components 只有松散的关系，但它确实为一个"在网页中频繁出现"的组件提供了一个有用的优化。**
> - **`<template>` 标签及其子元素从不被 web 浏览器渲染，只在使用了 JavaScript 的网页上有用。**
> - **这个标签背后的想法是：当一个网页包含同一基本 HTML 结构的多次重复时（例如表格中的行，或一个 web component 的内部实现），我们就可以用 `<template>` 把那个元素结构定义一次，然后用 JavaScript 按需要把该结构复制任意多次。**

> [!abstract] JS 侧 API
> **在 JavaScript 中，一个 `<template>` 标签由一个 `HTMLTemplateElement` 对象表示。该对象定义了一个单独的 `content` 属性，其值是该 `<template>` 的所有子节点构成的一个 `DocumentFragment`。**
> **你可以克隆这个 `DocumentFragment`，然后按需要把克隆的副本插入你的文档。该 fragment 本身不会被插入，但它的子节点会被插入。**

```javascript
let tableBody = document.querySelector("tbody");
let template = document.querySelector("#row");
let clone = template.content.cloneNode(true);  // deep clone
// ...Use the DOM to insert content into the <td> elements of the clone...
// Now add the cloned and initialized row into the table
tableBody.append(clone);
```

> [!tip] 模板不必真的出现在 HTML 文档里
> **模板元素不一定要字面地出现在一个 HTML 文档中才有用。你可以在你的 JavaScript 代码中创建一个模板，用 `innerHTML` 创建它的子元素，然后按需制作任意多个克隆，而不必承担 `innerHTML` 的解析开销。**
> ★ **这正是 HTML 模板在 web components 中的典型用法，Example 15-3 演示了这个技术。**

##### 15.6.3 Custom Elements（p486）

> [!abstract] 定义
> **支撑 web components 的第二项浏览器特性是"自定义元素（custom elements）"：把一个 JavaScript 类与一个 HTML 标签名关联起来的能力，使得文档中任何这样的标签都被自动变成 DOM 树中该类的实例。**
> - **`customElements.define()` 方法以一个 web component 标签名作为第一个参数（记住该标签名必须包含一个连字符），以一个 `HTMLElement` 的子类作为第二个参数。**
> - **文档中任何具有该标签名的既有元素都会被"升级"为该类的新建实例。而且如果浏览器在将来解析任何 HTML，它会为它遇到的每个这样的标签自动创建一个该类的实例。**
> - ⚠️ **传给 `customElements.define()` 的类应当扩展 `HTMLElement`，而不是像 `HTMLButtonElement` 这样更具体的类型。**（**原书脚注 4：自定义元素规范允许子类化 `<button>` 和其他特定元素类，但 Safari 不支持，且要使用一个扩展了 `HTMLElement` 之外任何东西的自定义元素，需要不同的语法。**）
> - ⚠️ **回想第 9 章：当一个 JavaScript 类扩展另一个类时，构造函数必须在使用 `this` 关键字之前调用 `super()`，所以如果自定义元素类有一个构造函数，它应当在做任何其他事之前先调用 `super()`（不传参数）。**

> [!abstract] 三个生命周期方法
> | 方法 | 调用时机 |
> |---|---|
> | **`connectedCallback()`** | **当自定义元素的一个实例被插入文档时被调用；许多元素用这个方法执行初始化** |
> | **`disconnectedCallback()`** | **当（且如果）该元素从文档中被移除时被调用，不过这个方法较少被使用** |
> | **`attributeChangedCallback(name, oldValue, newValue)`** | **如果自定义元素类定义了一个 `static observedAttributes` 属性，其值为一个属性名数组，且这些被命名的属性中有任何一个在该自定义元素的实例上被设置（或改变），浏览器就会调用此方法，传入属性名、其旧值和其新值。这个回调可以采取任何必要的步骤来基于其属性值更新该组件** |
>
> **另外：自定义元素类还可以定义任何它想要的其他属性和方法。通常，它们会定义 getter 和 setter 方法，使元素的属性可以作为 JavaScript 属性来使用。**

**Example 15-2：`<inline-circle>` 自定义元素**

> [!note] 需求
> **作为一个自定义元素的例子，假设我们希望能够在普通文本的段落中显示圆圈。我们希望能够写这样的 HTML，以渲染出如图 15-4 所示的数学应用题：**

```html
<p>
  The document has one marble: <inline-circle></inline-circle>.
  The HTML parser instantiates two more marbles:
  <inline-circle diameter="1.2em" color="blue"></inline-circle>
  <inline-circle diameter=".6em" color="gold"></inline-circle>.
  How many marbles does the document contain now?
</p>
```

```javascript
customElements.define("inline-circle", class InlineCircle extends HTMLElement {
    // The browser calls this method when an <inline-circle> element
    // is inserted into the document. There is also a disconnectedCallback()
    // that we don't need in this example.
    connectedCallback() {
        // Set the styles needed to create circles
        this.style.display = "inline-block";
        this.style.borderRadius = "50%";
        this.style.border = "solid black 1px";
        this.style.transform = "translateY(10%)";
        // If there is not already a size defined, set a default size
        // that is based on the current font size.
        if (!this.style.width) {
            this.style.width = "0.8em";
            this.style.height = "0.8em";
        }
    }
    // The static observedAttributes property specifies which attributes
    // we want to be notified about changes to. (We use a getter here since
    // we can only use "static" with methods.)
    static get observedAttributes() { return ["diameter", "color"]; }
    // This callback is invoked when one of the attributes listed above
    // changes, either when the custom element is first parsed, or later.
    attributeChangedCallback(name, oldValue, newValue) {
        switch(name) {
        case "diameter":
            // If the diameter attribute changes, update the size styles
            this.style.width = newValue;
            this.style.height = newValue;
            break;
        case "color":
            // If the color attribute changes, update the color styles
            this.style.backgroundColor = newValue;
            break;
        }
    }
    // Define JavaScript properties that correspond to the element's
    // attributes. These getters and setters just get and set the underlying
    // attributes. If a JavaScript property is set, that sets the attribute
    // which triggers a call to attributeChangedCallback() which updates
    // the element styles.
    get diameter() { return this.getAttribute("diameter"); }
    set diameter(diameter) { this.setAttribute("diameter", diameter); }
    get color() { return this.getAttribute("color"); }
    set color(color) { this.setAttribute("color", color); }
});
```

> [!tip] 这段代码里的三个值得记住的点
> 1. **`static get observedAttributes()`** —— 原书注释解释得很清楚：**"我们在这里用 getter，因为我们只能对方法使用 `static` 关键字"**。（**注：现代 JS 已支持 `static` 字段，原书按 ES2020 的写作习惯用了 getter。**）
> 2. **`attributeChangedCallback` 的 switch 分支直接改 inline style** —— 这正是 §15.4.2 的 `CSSStyleDeclaration` 用法（`borderRadius`、`backgroundColor` 的 camelCase 映射）。
> 3. **属性 ⇄ JS 属性的双向桥接**：**setter 调 `setAttribute()` → 触发 `attributeChangedCallback()` → 更新样式**。⇒ **这是自定义元素的标准套路。**

> [!info] 建议复习原书图表：第 487 页 - 图 15-4（行内圆形自定义元素）
> 核心结论：**自定义元素 = `customElements.define(标签名含连字符, extends HTMLElement 的类)`**；**升级机制让"先解析后定义"也能工作。**

##### 15.6.4 Shadow DOM（p488）

> [!question] 为什么 Example 15-2 还不够？
> **Example 15-2 中演示的自定义元素封装得不好。当你设置它的 `diameter` 或 `color` 属性时，它通过改动自己的 `style` 属性来响应**，**而这不是我们在一个真正的 HTML 元素上所期待的行为。**
> ★ **要把一个自定义元素变成真正的 web component，它应当使用被称为 shadow DOM 的强大封装机制。**

> [!abstract] 影子根与影子宿主
> **Shadow DOM 允许把一个"影子根（shadow root）"附加到一个自定义元素（也可以附加到 `<div>`、`<span>`、`<body>`、`<article>`、`<main>`、`<nav>`、`<header>`、`<footer>`、`<section>`、`<p>`、`<blockquote>`、`<aside>`、或 `<h1>` 到 `<h6>` 元素）上，该元素被称为"影子宿主（shadow host）"。**
> **影子宿主元素，像所有 HTML 元素一样，已经是一棵由后代元素和文本节点组成的普通 DOM 树的根。而一个影子根是另一棵更私密的后代元素树的根，它从影子宿主上"萌发"出来，可以被认为是一个独立的迷你文档。**
> ★ **"shadow DOM" 中的 "shadow" 指的是：从影子根派生出来的那些元素"躲在阴影里" —— 它们不是普通 DOM 树的一部分，不出现在其宿主元素的 `children` 数组中，也不会被 `querySelector()` 这样的普通 DOM 遍历方法访问到。**
> **作为对照，影子宿主的普通、常规 DOM 子元素有时被称为 "light DOM（轻型 DOM）"。**

> [!question] 影子 DOM 的目的是什么？（`<audio>` / `<video>` 是最好的例子）
> **想一想 HTML 的 `<audio>` 和 `<video>` 元素：它们显示了一个不平凡的用户界面用于控制媒体播放，但播放和暂停按钮以及其他 UI 元素并不是 DOM 树的一部分，不能被 JavaScript 操作。**
> **鉴于 web 浏览器是为显示 HTML 而设计的，浏览器厂商想用 HTML 来显示这些内部 UI 是很自然的。事实上，大多数浏览器长期以来一直在做类似的事情，而 shadow DOM 使它成为 web 平台的一个标准部分。**

**Shadow DOM encapsulation（影子 DOM 的封装）**

> [!abstract] 三种非常重要的封装
> 1. **对常规 DOM 方法隐藏：** **正像已经提到的，影子 DOM 中的元素对像 `querySelectorAll()` 这样的常规 DOM 方法是隐藏的。当一个影子根被创建并附加到它的影子宿主上时，它可以被创建为 "open" 或 "closed" 模式。一个 closed 的影子根被完全密封、不可访问。但更常见的是，影子根被创建为 "open" 模式，这意味着影子宿主有一个 `shadowRoot` 属性，JavaScript 可以用它来获得对影子根元素的访问（如果它有某种理由要这么做）。**
> 2. ★ **样式隔离（也许是最重要的特性）：** **在影子根之下定义的样式对那棵树是私有的，永远不会影响外部的 light DOM 元素。**（**一个影子根可以为它的宿主元素定义默认样式，但这些会被 light DOM 样式覆盖。**）**类似地，应用于影子宿主元素的 light DOM 样式对影子根的后代没有影响。影子 DOM 中的元素会从 light DOM 继承字体大小和背景色之类的东西，且影子 DOM 中的样式可以选择使用在 light DOM 中定义的 CSS 变量。但在大多数情况下，light DOM 的样式和影子 DOM 的样式是完全独立的：一个 web component 的作者和一个 web component 的使用者不必担心他们的样式表之间的冲突或碰撞。能够以这种方式给 CSS "限定作用域（scope）"，也许是影子 DOM 最重要的特性。**
> 3. **事件的部分隔离：** **有些事件（如 "load"）发生在影子 DOM 内部时被限制在影子 DOM 内。其他事件，包括 focus、mouse 和 keyboard 事件，会向上冒泡并冒泡出去。当一个源自影子 DOM 的事件跨越边界并开始在 light DOM 中传播时，它的 `target` 属性被改为影子宿主元素，所以它看起来就像是直接在该元素上发生的。**

**Shadow DOM slots and light DOM children（插槽与 light DOM 子元素）**

> [!abstract] 两棵树如何共存并显示？
> **一个作为影子宿主的 HTML 元素有两棵后代树：一棵是 `children[]` 数组 —— 宿主元素的常规 light DOM 后代；另一棵是影子根及其所有后代。你可能想知道两棵不同的内容树如何能在同一个宿主元素内显示。它是这样工作的：**
> 1. **影子根的后代总是显示在影子宿主内部。**
> 2. **如果那些后代中包含一个 `<slot>` 元素，那么宿主元素的常规 light DOM 子元素会被显示，就好像它们是那个 `<slot>` 的子元素一样，替换掉该插槽中的任何影子 DOM 内容。如果影子 DOM 不包含 `<slot>`，那么宿主的任何 light DOM 内容都不会被显示。如果影子 DOM 有一个 `<slot>`，但影子宿主没有 light DOM 子元素，那么该插槽的影子 DOM 内容会作为默认值被显示。**
> 3. ★ **当 light DOM 内容被显示在一个影子 DOM 插槽中时，我们说那些元素被"分发（distributed）"了，但重要的是要理解：这些元素实际上并没有成为影子 DOM 的一部分。它们仍然可以用 `querySelector()` 查询，并且它们仍然作为宿主元素的子元素或后代出现在 light DOM 中。**
> 4. **如果影子 DOM 定义了多于一个 `<slot>`，并用 `name` 属性给这些插槽命名，那么影子宿主的子元素可以通过指定一个 `slot="slotname"` 属性来表明它们希望出现在哪个插槽中。** ⇒ **我们在 §15.6.1 中演示如何定制 `<search-box>` 组件显示的图标时，已经见过这种用法的一个例子。**

**Shadow DOM API**

> [!abstract] 少得惊人的 API
> **尽管影子 DOM 功能强大，它并没有多少 JavaScript API。要把一个 light DOM 元素变成影子宿主，只需调用它的 `attachShadow()` 方法，传 `{mode:"open"}` 作为唯一参数。该方法返回一个影子根对象，并把该对象设为宿主的 `shadowRoot` 属性的值。**
> **影子根对象是一个 `DocumentFragment`，你可以用 DOM 方法向它添加内容，或者直接把它的 `innerHTML` 属性设为一个 HTML 字符串。**
> **如果你的 web component 需要知道影子 DOM `<slot>` 中的 light DOM 内容何时发生了变化，它可以直接在 `<slot>` 元素上为 `"slotchanged"` 事件注册一个监听器。**

##### 15.6.5 Example: a `<search-box>` Web Component（p491）

> [!note] 定位与免责声明
> **图 15-3 展示了一个 `<search-box>` web component。Example 15-3 演示了定义 web components 的三项支撑技术：它把 `<search-box>` 组件实现为一个自定义元素，为效率使用 `<template>` 标签，为封装使用影子根。**
> ⚠️ **这个例子展示如何直接使用底层 web component API。在实践中，今天开发的许多 web components 是用更高层的库（如 "lit-element"）创建的。使用库的理由之一是：创建可复用、可定制的组件实际上很难做好，有很多细节要弄对。Example 15-3 演示了 web components 并做了一些基本的键盘焦点处理，但除此之外忽略了可访问性，也没有尝试使用适当的 ARIA 属性来让该组件配合屏幕阅读器和其他辅助技术工作。**

> [!abstract] 组件契约（从文档注释中提取）
> | 项目 | 说明 |
> |---|---|
> | **结构** | **显示一个 `<input>` 文本输入字段加两个图标或 emoji。默认在文本字段左边显示一个放大镜 emoji（表示搜索）、右边显示一个 X emoji（表示取消）。它隐藏输入字段的边框，并在自身周围显示一个边框，创造出两个 emoji 在输入字段内部的观感。类似地，当内部输入字段获得焦点时，焦点环显示在 `<search-box>` 周围** |
> | **图标定制** | **可以通过包含带有 `slot="left"` 和 `slot="right"` 属性的 `<span>` 或 `<img>` 子元素来覆盖默认图标** |
> | **支持的属性** | **常规 HTML `disabled` 和 `hidden` 属性，以及 `size` 和 `placeholder` 属性（对该元素的含义与对 `<input>` 元素相同）** |
> | **`"search"` 事件** | **当用户点击左侧 emoji（放大镜）时触发，`detail` 属性被设为当前输入字符串。当内部文本字段生成一个 `"change"` 事件时（文本已改变且用户键入 Return 或 Tab）也会派发 `"search"` 事件** |
> | **`"clear"` 事件** | **当用户点击右侧 emoji（X）时触发。如果没有处理器在该事件上调用 `preventDefault()`，那么该元素会在事件派发完成后清空用户的输入** |
> | **事件冒泡** | **来自内部 `<input>` 元素的 input 事件会向上冒泡，并以 `<search-box>` 元素作为其 `target` 字段出现** |
> | ⚠️ **没有 `onsearch` / `onclear` 属性** | **"search" 和 "clear" 事件的处理器只能用 `addEventListener()` 注册** |

```javascript
class SearchBox extends HTMLElement {
    constructor() {
        super(); // Invoke the superclass constructor; must be first.
        // Create a shadow DOM tree and attach it to this element, setting
        // the value of this.shadowRoot.
        this.attachShadow({mode: "open"});
        // Clone the template that defines the descendants and stylesheet for
        // this custom component, and append that content to the shadow root.
        this.shadowRoot.append(SearchBox.template.content.cloneNode(true));
        // Get references to the important elements in the shadow DOM
        this.input = this.shadowRoot.querySelector("#input");
        let leftSlot = this.shadowRoot.querySelector('slot[name="left"]');
        let rightSlot = this.shadowRoot.querySelector('slot[name="right"]');
        // When the internal input field gets or loses focus, set or remove
        // the "focused" attribute which will cause our internal stylesheet
        // to display or hide a fake focus ring on the entire component. Note
        // that the "blur" and "focus" events bubble and appear to originate
        // from the <search-box>.
        this.input.onfocus = () => { this.setAttribute("focused", ""); };
        this.input.onblur = () => { this.removeAttribute("focused");};
        // If the user clicks on the magnifying glass, trigger a "search"
        // event.  Also trigger it if the input field fires a "change"
        // event. (The "change" event does not bubble out of the Shadow DOM.)
        leftSlot.onclick = this.input.onchange = (event) => {
            event.stopPropagation();    // Prevent click events from bubbling
            if (this.disabled) return;  // Do nothing when disabled
            this.dispatchEvent(new CustomEvent("search", {
                detail: this.input.value
            }));
        };
        // If the user clicks on the X, trigger a "clear" event.
        // If preventDefault() is not called on the event, clear the input.
        rightSlot.onclick = (event) => {
            event.stopPropagation();    // Don't let the click bubble up
            if (this.disabled) return;  // Don't do anything if disabled
            let e = new CustomEvent("clear", { cancelable: true });
            this.dispatchEvent(e);
            if (!e.defaultPrevented) {  // If the event was not "cancelled"
                this.input.value = "";  // then clear the input field
            }
        };
    }
    // When some of our attributes are set or changed, we need to set the
    // corresponding value on the internal <input> element. This life cycle
    // method, together with the static observedAttributes property below,
    // takes care of that.
    attributeChangedCallback(name, oldValue, newValue) {
        if (name === "disabled") {
            this.input.disabled = newValue !== null;
        } else if (name === "placeholder") {
            this.input.placeholder = newValue;
        } else if (name === "size") {
            this.input.size = newValue;
        } else if (name === "value") {
            this.input.value = newValue;
        }
    }
    // Finally, we define property getters and setters for properties that
    // correspond to the HTML attributes we support. The getters simply return
    // the value (or the presence) of the attribute. And the setters just set
    // the value (or the presence) of the attribute. When a setter method
    // changes an attribute, the browser will automatically invoke the
    // attributeChangedCallback above.
    get placeholder() { return this.getAttribute("placeholder"); }
    get size() { return this.getAttribute("size"); }
    get value() { return this.getAttribute("value"); }
    get disabled() { return this.hasAttribute("disabled"); }
    get hidden() { return this.hasAttribute("hidden"); }
    set placeholder(value) { this.setAttribute("placeholder", value); }
    set size(value) { this.setAttribute("size", value); }
    set value(text) { this.setAttribute("value", text); }
    set disabled(value) {
        if (value) this.setAttribute("disabled", "");
        else this.removeAttribute("disabled");
    }
    set hidden(value) {
        if (value) this.setAttribute("hidden", "");
        else this.removeAttribute("hidden");
    }
}
// This static field is required for the attributeChangedCallback method.
// Only attributes named in this array will trigger calls to that method.
SearchBox.observedAttributes = ["disabled", "placeholder", "size", "value"];
```

**模板 + 影子 DOM 样式（`:host` 选择器是重点）：**

```javascript
// Create a <template> element to hold the stylesheet and the tree of
// elements that we'll use for each instance of the SearchBox element.
SearchBox.template = document.createElement("template");
// We initialize the template by parsing this string of HTML. Note, however,
// that when we instantiate a SearchBox, we are able to just clone the nodes
// in the template and do have to parse the HTML again.
SearchBox.template.innerHTML = `
<style>
/*
 * The :host selector refers to the <search-box> element in the light
 * DOM. These styles are defaults and can be overridden by the user of the
 * <search-box> with styles in the light DOM.
 */
:host {
  display: inline-block;   /* The default is inline display */
  border: solid black 1px; /* A rounded border around the <input> and <slots> */
  border-radius: 5px;
  padding: 4px 6px;        /* And some space inside the border */
}
:host([hidden]) {          /* Note the parentheses: when host has hidden... */
  display:none;            /* ...attribute set don't display it */
}
:host([disabled]) {        /* When host has the disabled attribute... */
  opacity: 0.5;            /* ...gray it out */
}
:host([focused]) {         /* When host has the focused attribute... */
  box-shadow: 0 0 2px 2px #6AE;  /* display this fake focus ring. */
}
/* The rest of the stylesheet only applies to elements in the Shadow DOM. */
input {
  border-width: 0;         /* Hide the border of the internal input field. */
  outline: none;           /* Hide the focus ring, too. */
  font: inherit;           /* <input> elements don't inherit font by default */
  background: inherit;     /* Same for background color. */
}
slot {
  cursor: default;         /* An arrow pointer cursor over the buttons */
  user-select: none;       /* Don't let the user select the emoji text */
}
</style>
<div>
  <slot name="left">\u{1f50d}</slot>  <!-- U+1F50D is a magnifying glass -->
  <input type="text" id="input" />    <!-- The actual input element -->
  <slot name="right">\u{2573}</slot>  <!-- U+2573 is an X -->
</div>
`;
// Finally, we call customElement.define() to register the SearchBox element
// as the implementation of the <search-box> tag. Custom elements are required
// to have a tag name that contains a hyphen.
customElements.define("search-box", SearchBox);
```

> [!abstract] Example 15-3 的 8 个关键设计点
> 1. **`super()` 必须是构造函数第一条语句**（第 9 章 [[类]] 的规则）。
> 2. **`this.attachShadow({mode:"open"})` 在构造函数中完成**，并自动设置 `this.shadowRoot`。
> 3. **`SearchBox.template.content.cloneNode(true)`** —— **模板只被解析一次，之后每次实例化只克隆节点**，这就是 §15.6.2 说的"效率优化"。
> 4. **`:host` 选择器**指向 light DOM 中的 `<search-box>` 元素；**`:host([hidden])`、`:host([disabled])`、`:host([focused])`** 用属性选择器在宿主上做状态样式。原书特别提示"注意括号"。
> 5. **焦点环的"伪造"**：**内部 `<input>` 的 `outline:none` 隐藏真实焦点环**，改由宿主上的 `:host([focused])` 画 `box-shadow`。**`"blur"` 和 `"focus"` 事件会冒泡并看起来源自 `<search-box>`。**
> 6. **`event.stopPropagation()`** 既用于**防止 click 冒泡出组件**，也是 **`"change"` 事件不会冒泡出影子 DOM** 的应对。
> 7. **`new CustomEvent("clear", { cancelable: true })` + `e.defaultPrevented`** —— **这是"可取消的自定义事件"的标准写法**：**如果没人 `preventDefault()`，就清空输入。**
> 8. **`SearchBox.observedAttributes = [...]`** —— **只有列在这个数组里的属性才会触发 `attributeChangedCallback`。**

> [!info] 建议复习原书图表：第 491-495 页 - Example 15-3（`<search-box>` web component）
> 核心结论：**三项技术在此合流：`<template>`（只需解析一次的 DOM 结构）+ custom element（`customElements.define`）+ shadow DOM（`attachShadow` + `:host` + `<slot>`）。**

#### 15.7 SVG: Scalable Vector Graphics（p495）

> [!abstract] 定义
> **SVG（可缩放矢量图形）是一种图像格式。其名称中的"矢量（vector）"表明它与栅格（raster）图像格式（如 GIF、JPEG 和 PNG，它们指定一个像素值矩阵）有根本区别。相反，一个 SVG "图像"是对"绘制所需图形的必要步骤"的精确的、与分辨率无关的（因而"可缩放"）描述。**
> **SVG 图像由使用 XML 标记语言的文本文件描述，该语言与 HTML 非常相似。**

> [!abstract] 在浏览器中使用 SVG 的三种方式
> 1. **你可以像使用 `.png` 或 `.jpeg` 图像一样，用常规 HTML `<img>` 标签使用 `.svg` 图像文件。**
> 2. ★ **因为基于 XML 的 SVG 格式与 HTML 如此相似，你实际上可以把 SVG 标签直接嵌入你的 HTML 文档。如果你这样做，浏览器的 HTML 解析器允许你省略 XML 命名空间，并把 SVG 标签当作 HTML 标签来对待。**
> 3. **你可以用 DOM API 动态创建 SVG 元素，按需生成图像。**
>
> **下面的小节演示 SVG 的第二和第三种用法。**
> ⚠️ **但注意：SVG 有一个庞大且中等复杂的语法。除了简单的形状绘制原语，它还包括对任意曲线、文本和动画的支持。SVG 图形甚至可以包含 JavaScript 脚本和 CSS 样式表来添加行为和呈现信息。对 SVG 的完整描述远远超出本书范围。本节的目标只是向你展示如何在你的 HTML 文档中使用 SVG 并用 JavaScript 脚本化它。**

##### 15.7.1 SVG in HTML（p495）

> [!note] **SVG 图像当然可以用 HTML `<img>` 标签显示。但你也可以把 SVG 直接嵌入 HTML。而且如果你这样做，你甚至可以用 CSS 样式表来指定字体、颜色和线宽之类的东西。**

**下面是一个用 SVG 显示一个模拟时钟表盘的 HTML 文件：**

```html
<html>
<head>
<title>Analog Clock</title>
<style>
/* These CSS styles all apply to the SVG elements defined below */
#clock {                             /* Styles for everything in the clock:*/
   stroke: black;                    /* black lines */
   stroke-linecap: round;            /* with rounded ends */
   fill: #ffe;                       /* on an off-white background */
}
#clock .face { stroke-width: 3; }    /* Clock face outline */
#clock .ticks { stroke-width: 2; }   /* Lines that mark each hour */
#clock .hands { stroke-width: 3; }   /* How to draw the clock hands */
#clock .numbers {                    /* How to draw the numbers */
    font-family: sans-serif; font-size: 10; font-weight: bold;
    text-anchor: middle; stroke: none; fill: black;
}
</style>
</head>
<body>
  <svg id="clock" viewBox="0 0 100 100" width="250" height="250">
    <!-- The width and height attributes are the screen size of the graphic -->
    <!-- The viewBox attribute gives the internal coordinate system -->
    <circle class="face" cx="50" cy="50" r="45"/>  <!-- the clock face -->
    <g class="ticks">   <!-- tick marks for each of the 12 hours -->
      <line x1='50' y1='5.000' x2='50.00' y2='10.00'/>
      <line x1='72.50' y1='11.03' x2='70.00' y2='15.36'/>
      <line x1='88.97' y1='27.50' x2='84.64' y2='30.00'/>
      <line x1='95.00' y1='50.00' x2='90.00' y2='50.00'/>
      <line x1='88.97' y1='72.50' x2='84.64' y2='70.00'/>
      <line x1='72.50' y1='88.97' x2='70.00' y2='84.64'/>
      <line x1='50.00' y1='95.00' x2='50.00' y2='90.00'/>
      <line x1='27.50' y1='88.97' x2='30.00' y2='84.64'/>
      <line x1='11.03' y1='72.50' x2='15.36' y2='70.00'/>
      <line x1='5.000' y1='50.00' x2='10.00' y2='50.00'/>
      <line x1='11.03' y1='27.50' x2='15.36' y2='30.00'/>
      <line x1='27.50' y1='11.03' x2='30.00' y2='15.36'/>
    </g>
    <g class="numbers"> <!-- Number the cardinal directions-->
      <text x="50" y="18">12</text><text x="85" y="53">3</text>
      <text x="50" y="88">6</text><text x="15" y="53">9</text>
    </g>
    <g class="hands">   <!-- Draw hands pointing straight up. -->
      <line class="hourhand" x1="50" y1="50" x2="50" y2="25"/>
      <line class="minutehand" x1="50" y1="50" x2="50" y2="20"/>
    </g>
  </svg>
  <script src="clock.js"></script>
</body>
</html>
```

> [!abstract] 这个例子暴露的 SVG 核心概念
> | 概念 | 说明 |
> |---|---|
> | **`width` / `height`** | **图形的屏幕尺寸** |
> | **`viewBox`** | **给出内部坐标系**（本例是 `0 0 100 100`，而屏幕尺寸是 250×250 ⇒ **内部坐标被放大 2.5 倍**，这就是 SVG "可缩放" 的具体体现） |
> | **`<circle cx cy r>`** | **表盘**（本例 `cx=50 cy=50 r=45`） |
> | **`<g>`** | **分组元素；配合 `class` 让 CSS 一次作用于一组**（`.face` / `.ticks` / `.hands` / `.numbers`） |
> | **`<line x1 y1 x2 y2>`** | **12 个刻度 + 时针/分针** |
> | **`<text x y>`** | **12 / 3 / 6 / 9 四个数字** |
> | **`stroke` / `stroke-width` / `stroke-linecap` / `fill`** | **SVG 用 CSS 属性控制描边与填充**（**注意它们就是普通 CSS 属性，所以能被 CSS 样式表命中**） |
> | **`text-anchor: middle`** | **文本居中对齐** |

> [!info] 建议复习原书图表：第 496 页 - 模拟时钟 SVG 示例
> 核心结论：**SVG 可以直接内嵌在 HTML 里、可以被 CSS 选择器命中、可以用 DOM API 操作** —— 这三点是"用 JS 脚本化 SVG"的地基。

> [!warning] SVG 与 CSS 的三处"不像 CSS"的地方（原书 p497 明确提示）
> 1. **你会注意到 `<svg>` 标签的后代不是普通的 HTML 标签。`<circle>`、`<line>` 和 `<text>` 标签的用途很明显，但要学习更多你需要查阅 SVG 参考。还有许多其他 SVG 标签。**
> 2. **你也可能注意到这个样式表很奇怪。像 `fill`、`stroke-width` 和 `text-anchor` 这样的样式并不是普通的 CSS 样式属性。** ⇒ **在这种情况下，CSS 本质上是被用来设置出现在文档中的 SVG 标签的属性。**
> 3. **还要注意：CSS 的 `font` 简写属性对 SVG 标签不起作用，你必须把 `font-family`、`font-size` 和 `font-weight` 作为单独的样式属性显式设置。**

##### 15.7.2 Scripting SVG（p497）

> [!abstract] 为什么要把 SVG 直接嵌入 HTML（而不是只用静态 `<img>` 标签）？
> **一个理由是：如果你这样做，你就可以用 DOM API 来操作 SVG 图像。**
> - **假设你用 SVG 在你的 web 应用中显示图标。你可以把 SVG 嵌入一个 `<template>` 标签（§15.6.2）中，然后在每次需要往 UI 里插入一份该图标的副本时克隆该模板的内容。**
> - **而如果你想让图标响应用户活动 —— 例如当用户把指针悬停在它上面时改变颜色 —— 你常常可以用 CSS 实现。**
> - **直接嵌入 HTML 的 SVG 图形也可以被动态操作。**

**上一节的时钟表盘示例显示的是一个静态时钟，时针和分针都笔直朝上，显示中午或午夜的时间。但你可能注意到该 HTML 文件包含一个 `<script>` 标签。该脚本周期性地运行一个函数，检查时间，并通过把时针和分针旋转适当的度数来变换它们，从而使该时钟真正显示当前时间，如图 15-5 所示。**

```javascript
(function updateClock() { // Update the SVG clock graphic to show current time
    let now = new Date();                       // Current time
    let sec = now.getSeconds();                 // Seconds
    let min = now.getMinutes() + sec/60;        // Fractional minutes
    let hour = (now.getHours() % 12) + min/60;  // Fractional hours
    let minangle = min * 6;                     // 6 degrees per minute
    let hourangle = hour * 30;                  // 30 degrees per hour
    // Get SVG elements for the hands of the clock
    let minhand = document.querySelector("#clock .minutehand");
    let hourhand = document.querySelector("#clock .hourhand");
    // Set an SVG attribute on them to move them around the clock face
    minhand.setAttribute("transform", `rotate(${minangle},50,50)`);
    hourhand.setAttribute("transform", `rotate(${hourangle},50,50)`);
    // Run this function again in 10 seconds
    setTimeout(updateClock, 10000);
}()); // Note immediate invocation of the function here.
```

> [!tip] 这段代码的两个复习点
> 1. **`rotate(角度, cx, cy)`** —— **SVG 的 `transform` 属性支持"绕指定中心旋转"**，这里的 `(50,50)` 是表盘中心（与 `viewBox="0 0 100 100"` 一致）。
> 2. **`(function updateClock() {...}())`** —— **具名函数表达式 + 立即调用（IIFE）**，这是 §8.5 "Functions as Namespaces" 的实战用法：**函数名 `updateClock` 在自身作用域内可见，可用于 `setTimeout` 递归调用，同时不污染全局。**

> [!info] 建议复习原书图表：第 497 页 - 图 15-5（脚本化的 SVG 模拟时钟）
> 核心结论：**内嵌 SVG = 可被 `querySelector` 选中、可被 `setAttribute` 修改的 DOM 节点**，这就是"SVG 可被脚本化"的全部秘密。

##### 15.7.3 Creating SVG Images with JavaScript（p498）

> [!abstract] 从零构建 SVG
> **除了简单地脚本化嵌入在你 HTML 文档中的 SVG 图像，你也可以从零构建 SVG 图像** —— **例如，这对于创建动态加载数据的可视化很有用。Example 15-4 演示了如何用 JavaScript 创建 SVG 饼图**，如图 15-6 所示。

> [!warning] ★ 命名空间陷阱
> **尽管 SVG 标签可以被包含在 HTML 文档中，但它们在技术上是 XML 标签，而不是 HTML 标签。如果你想用 JavaScript DOM API 创建 SVG 元素，你不能使用 §15.3.5 中介绍的普通 `createElement()` 函数。相反，你必须使用 `createElementNS()`，它把一个 XML 命名空间字符串作为其第一个参数。**
> **对于 SVG，那个命名空间就是字面字符串 `"http://www.w3.org/2000/svg"`。**

> [!note] `<path>` 与 `d` 属性（本例最晦涩的部分）
> **用于显示每个扇区的元素是 `<path>`。这个 SVG 元素描述由直线和曲线组成的任意形状。形状描述由 `<path>` 元素的 `d` 属性指定。该属性的值使用一种由字母代码和数字组成的紧凑语法，用以指定坐标、角度和其他值。**
> - **字母 `M` 表示 "move to（移到）"，后跟 x 和 y 坐标。**
> - **字母 `L` 表示 "line to（画线到）"，从当前点画一条线到其后的坐标。**
> - **本例还使用字母 `A` 来画一段弧（arc）。该字母后跟描述该弧的七个数字**（**你可以上网查这个语法**）。

**Example 15-4：用 JavaScript 和 SVG 画饼图**

```javascript
/**
 * Create an <svg> element and draw a pie chart into it.
 *
 * This function expects an object argument with the following properties:
 *
 *   width, height: the size of the SVG graphic, in pixels
 *   cx, cy, r: the center and radius of the pie
 *   lx, ly: the upper-left corner of the chart legend
 *   data: an object whose property names are data labels and whose
 *         property values are the values associated with each label
 *
 * The function returns an <svg> element. The caller must insert it into
 * the document in order to make it visible.
 */
function pieChart(options) {
    let {width, height, cx, cy, r, lx, ly, data} = options;
    // This is the XML namespace for svg elements
    let svg = "http://www.w3.org/2000/svg";
    // Create the <svg> element, and specify pixel size and user coordinates
    let chart = document.createElementNS(svg, "svg");
    chart.setAttribute("width", width);
    chart.setAttribute("height", height);
    chart.setAttribute("viewBox", `0 0 ${width} ${height}`);
    // Define the text styles we'll use for the chart. If we leave these
    // values unset here, they can be set with CSS instead.
    chart.setAttribute("font-family", "sans-serif");
    chart.setAttribute("font-size", "18");
    // Get labels and values as arrays and add up the values so we know how
    // big the pie is.
    let labels = Object.keys(data);
    let values = Object.values(data);
    let total = values.reduce((x,y) => x+y);
    // Figure out the angles for all the slices. Slice i starts at angles[i]
    // and ends at angles[i+1]. The angles are measured in radians.
    let angles = [0];
    values.forEach((x, i) => angles.push(angles[i] + x/total * 2 * Math.PI));
    // Now loop through the slices of the pie
    values.forEach((value, i) => {
        // Compute the two points where our slice intersects the circle
        // These formulas are chosen so that an angle of 0 is at 12 o'clock
        // and positive angles increase clockwise.
        let x1 = cx + r * Math.sin(angles[i]);
        let y1 = cy - r * Math.cos(angles[i]);
        let x2 = cx + r * Math.sin(angles[i+1]);
        let y2 = cy - r * Math.cos(angles[i+1]);
        // This is a flag for angles larger than a half circle
        // It is required by the SVG arc drawing component
        let big = (angles[i+1] - angles[i] > Math.PI) ? 1 : 0;
        // This string describes how to draw a slice of the pie chart:
        let path = `M${cx},${cy}` +     // Move to circle center.
            `L${x1},${y1}` +            // Draw line to (x1,y1).
            `A${r},${r} 0 ${big} 1` +   // Draw an arc of radius r...
            `${x2},${y2}` +             // ...ending at to (x2,y2).
            "Z";                        // Close path back to (cx,cy).
        // Compute the CSS color for this slice. This formula works for only
        // about 15 colors. So don't include more than 15 slices in a chart.
        let color = `hsl(${(i*40)%360},${90-3*i}%,${50+2*i}%)`;
        // We describe a slice with a <path> element. Note createElementNS().
        let slice = document.createElementNS(svg, "path");
        // Now set attributes on the <path> element
        slice.setAttribute("d", path);           // Set the path for this slice
        slice.setAttribute("fill", color);       // Set slice color
        slice.setAttribute("stroke", "black");   // Outline slice in black
        slice.setAttribute("stroke-width", "1"); // 1 CSS pixel thick
        chart.append(slice);                     // Add slice to chart
        // Now draw a little matching square for the key
        let icon = document.createElementNS(svg, "rect");
        icon.setAttribute("x", lx);              // Position the square
        icon.setAttribute("y", ly + 30*i);
        icon.setAttribute("width", 20);          // Size the square
        icon.setAttribute("height", 20);
        icon.setAttribute("fill", color);        // Same fill color as slice
        icon.setAttribute("stroke", "black");    // Same outline, too.
        icon.setAttribute("stroke-width", "1");
        chart.append(icon);                      // Add to the chart
        // And add a label to the right of the rectangle
        let label = document.createElementNS(svg, "text");
        label.setAttribute("x", lx + 30);        // Position the text
        label.setAttribute("y", ly + 30*i + 16);
        label.append(`${labels[i]} ${value}`);   // Add text to label
        chart.append(label);                     // Add label to the chart
    });
    return chart;
}
```

**调用方式（图 15-6 就是这么生成的）：**

```javascript
document.querySelector("#chart").append(pieChart({
    width: 640, height:400,    // Total size of the chart
    cx: 200, cy: 200, r: 180,  // Center and radius of the pie
    lx: 400, ly: 10,           // Position of the legend
    data: {                    // The data to chart
        "JavaScript": 71.5,
        "Java": 45.4,
        "Bash/Shell": 40.4,
        "Python": 37.9,
        "C#": 35.3,
        "PHP": 31.4,
        "C++": 24.6,
        "C": 22.1,
        "TypeScript": 18.3,
        "Ruby": 10.3,
        "Swift": 8.3,
        "Objective-C": 7.3,
        "Go": 7.2,
    }
}));
```

> [!tip] 三个值得记住的细节
> 1. **角度公式 `x = cx + r*sin(θ)`、`y = cy - r*cos(θ)`** —— **原书注释明确说明：这些公式被选择成"角度 0 在 12 点方向，且正角度顺时针增加"**（**因为 SVG 的 y 轴向下**）。
> 2. **`big` 标志**：**`angles[i+1] - angles[i] > Math.PI ? 1 : 0`** —— **SVG 弧形命令要求的 large-arc-flag**。
> 3. ⚠️ **原书自曝限制**：**颜色公式 `hsl(${(i*40)%360},${90-3*i}%,${50+2*i}%)` "只对大约 15 种颜色有效。所以不要在一张图里放超过 15 个扇区。"**

> [!info] 建议复习原书图表：第 499 页 - 图 15-6（用 JavaScript 构建的 SVG 饼图；数据来自 Stack Overflow 2018 开发者调查"最受欢迎技术"）
> 核心结论：**用 JS 生成 SVG 的三步：`createElementNS(svg, tag)` → `setAttribute()` → `append()`**；最难的只是 `<path>` 的 `d` 语法（`M/L/A/Z`）。

#### 15.8 Graphics in a `<canvas>`（p502）

> [!abstract] Canvas vs SVG：两种等价但风格迥异的画法
> **`<canvas>` 元素自身没有任何外观，但它在文档内创建一个绘图表面，并向客户端 JavaScript 暴露一个强大的绘图 API。**
> ★ **`<canvas>` API 与 SVG 的主要区别是：用 canvas 你通过调用方法（methods）来创建图形；用 SVG 你通过构建一棵 XML 元素树来创建图形。这两种方法能力相当：任一种都可以用另一种来模拟。但表面上它们相当不同，且各有优劣。**
> - **例如：一个 SVG 图形可以通过从其描述中移除元素来轻松编辑。而要在 `<canvas>` 中从同一图形里移除一个元素，往往必须擦除该图形并从头重绘。**
> - **由于 Canvas 绘图 API 是基于 JavaScript 的、且相对紧凑（不像 SVG 语法），本书对它的记录更为详细。**

> [!note] 3D：WebGL（原书明确略过）
> **你也可以用字符串 `"webgl"` 调用 `getContext()`，以获得一个允许你使用 WebGL API 绘制 3D 图形的上下文对象。WebGL 是一个庞大、复杂、底层的 API，允许 JavaScript 程序员访问 GPU、编写自定义着色器，并执行其他非常强大的图形操作。**
> ⚠️ **但本书不记录 WebGL：web 开发者更可能使用构建在 WebGL 之上的工具库，而不是直接使用 WebGL API。**

> [!abstract] 上下文对象
> **大部分 Canvas 绘图 API 不是定义在 `<canvas>` 元素自身上，而是定义在一个用 canvas 的 `getContext()` 方法获得的"绘图上下文"对象上。用参数 `"2d"` 调用 `getContext()`，以获得一个 `CanvasRenderingContext2D` 对象，你可以用它把二维图形画进 canvas。**

```html
<p>This is a red square: <canvas id="square" width=10 height=10></canvas>.
<p>This is a blue circle: <canvas id="circle" width=10 height=10></canvas>.
<script>
let canvas = document.querySelector("#square");  // Get first canvas element
let context = canvas.getContext("2d");           // Get 2D drawing context
context.fillStyle = "#f00";                      // Set fill color to red
context.fillRect(0,0,10,10);                     // Fill a square
canvas = document.querySelector("#circle");      // Second canvas element
context = canvas.getContext("2d");               // Get its context
context.beginPath();                             // Begin a new "path"
context.arc(5, 5, 5, 0, 2*Math.PI, true);        // Add a circle to the path
context.fillStyle = "#00f";                      // Set blue fill color
context.fill();                                  // Fill the path
</script>
```

> [!note] Canvas 也有"路径（path）"概念
> **我们已经看到 SVG 把复杂形状描述为可以被描边或填充的、由直线和曲线组成的"路径"。Canvas API 也使用路径的概念。**
> ★ **但 Canvas 不是把路径描述为一串字母和数字，而是由一系列方法调用来定义路径**（**如上面代码中的 `beginPath()` 和 `arc()` 调用**）。**一旦路径被定义，其他方法（如 `fill()`）就作用于该路径。上下文对象的各种属性（如 `fillStyle`）指定这些操作如何执行。**
>
> ⚠️ **后面大部分示例代码操作一个变量 `c`。该变量保存 canvas 的 `CanvasRenderingContext2D` 对象，但初始化该变量的代码有时未给出。要让这些例子跑起来，你需要添加 HTML 标记来定义一个带适当 `width` 和 `height` 属性的 canvas，然后添加这样的代码来初始化变量 `c`：**
> ```javascript
> let canvas = document.querySelector("#my_canvas_id");
> let c = canvas.getContext('2d');
> ```

##### 15.8.1 Paths and Polygons（p503）

> [!abstract] 路径 / 子路径的方法
> **要在 canvas 上画线并填充由这些线围成的区域，你首先从定义一条路径开始。一条路径是一个或多个子路径的序列。一个子路径是由线段（或我们后面会看到的曲线段）连接的两个或更多点的序列。**
> - **`beginPath()`：开始一条新路径。**
> - **`moveTo()`：开始一条新子路径。**
> - **`lineTo()`：一旦你用 `moveTo()` 建立了子路径的起点，你就可以调用 `lineTo()` 把该点用一条直线连到一个新点。**

```javascript
c.beginPath();        // Start a new path
c.moveTo(100, 100);   // Begin a subpath at (100,100)
c.lineTo(200, 200);   // Add a line from (100,100) to (200,200)
c.lineTo(100, 200);   // Add a line from (200,200) to (100,200)
// This code simply defines a path; it does not draw anything on the canvas.
c.fill();             // Fill a triangular area
c.stroke();           // Stroke two sides of the triangle
```

> [!warning] ★ 关于 `stroke()` / `fill()` 的两个必须记住的行为
> **1. 开放子路径的填充规则：** **注意图 15-7 中定义的子路径是"开放的（open）"。它只由两条线段组成，终点没有连回起点。这意味着它不围成一个区域。`fill()` 方法对开放子路径的填充方式是：表现得好像有一条直线把该子路径的最后一个点连回第一个点。这就是为什么这段代码填充了一个三角形，但只描边了三角形的两条边。**
> ⇒ **如果你想描边刚才那个三角形的全部三条边，你要调用 `closePath()` 方法把子路径的终点连回起点。**（**你也可以调用 `lineTo(100,100)`，但那样你得到的是三条共享起点和终点、但并未真正闭合的线段。当用较宽的线绘制时，用 `closePath()` 的视觉效果更好。**）
>
> **2. 两者都不改变当前路径：** **`stroke()` 和 `fill()` 都不会改变当前路径：你可以调用 `fill()`，然后调用 `stroke()` 时路径仍然在那里。但当你用完一条路径、想开始另一条时，你必须记得调用 `beginPath()`。如果你不这样做，你会最终把新子路径添加到既有路径上，并且可能最终把那些旧子路径一遍又一遍地重画。**
> **另：`stroke()` 和 `fill()` 都作用于当前路径中的所有子路径。** 例：**如果再添加一个 `moveTo(300,100); lineTo(300,200);` 子路径，那么调用 `stroke()` 会画出"三角形的两条相连边"和"一条不相连的垂直线"。**

**Example 15-5：正多边形（演示 `moveTo()` / `lineTo()` / `closePath()` / `fill()` / `stroke()`）**

```javascript
// Define a regular polygon with n sides, centered at (x,y) with radius r.
// The vertices are equally spaced along the circumference of a circle.
// Put the first vertex straight up or at the specified angle.
// Rotate clockwise, unless the last argument is true.
function polygon(c, n, x, y, r, angle=0, counterclockwise=false) {
    c.moveTo(x + r*Math.sin(angle),  // Begin a new subpath at the first vertex
             y - r*Math.cos(angle)); // Use trigonometry to compute position
    let delta = 2*Math.PI/n;         // Angular distance between vertices
    for(let i = 1; i < n; i++) {     // For each of the remaining vertices
        angle += counterclockwise?-delta:delta; // Adjust angle
        c.lineTo(x + r*Math.sin(angle),         // Add line to next vertex
                 y - r*Math.cos(angle));
    }
    c.closePath();                   // Connect last vertex back to the first
}
// Assume there is just one canvas, and get its context object to draw with.
let c = document.querySelector("canvas").getContext("2d");
// Start a new path and add polygon subpaths
c.beginPath();
polygon(c, 3, 50, 70, 50);                   // Triangle
polygon(c, 4, 150, 60, 50, Math.PI/4);       // Square
polygon(c, 5, 255, 55, 50);                  // Pentagon
polygon(c, 6, 365, 53, 50, Math.PI/6);       // Hexagon
polygon(c, 4, 365, 53, 20, Math.PI/4, true); // Small square inside the hexagon
// Set some properties that control how the graphics will look
c.fillStyle = "#ccc";    // Light gray interiors
c.strokeStyle = "#008";  // outlined with dark blue lines
c.lineWidth = 5;         // five pixels wide.
// Now draw all the polygons (each in its own subpath) with these calls
c.fill();                // Fill the shapes
c.stroke();              // And stroke their outlines
```

> [!question] ★ nonzero winding rule（非零环绕规则）—— 图 15-8 的关键
> **注意这个例子画了一个六边形，里面有一个正方形。正方形和六边形是各自独立的子路径，但它们重叠。当这种情况发生时（或者当单个子路径自交时），canvas 需要能够确定哪些区域在路径内部、哪些在外部。**
> **canvas 使用一个被称为"非零环绕规则（nonzero winding rule）"的测试来实现这一点。**
> **在本例中，正方形的内部没有被填充，因为正方形和六边形是以相反方向绘制的：六边形的顶点是用绕圆顺时针移动的线段连接的，而正方形的顶点是逆时针连接的。如果正方形也是顺时针绘制的，那么对 `fill()` 的调用也会填充正方形的内部。**

> [!info] 建议复习原书图表：第 504 页 - 图 15-7；第 505 页 - 图 15-8（正多边形）
> 核心结论：**`fill()` 对开放子路径"假装闭合"；`closePath()` 才真正闭合；重叠子路径的填充与否由 nonzero winding rule 依据绘制方向决定。**

##### 15.8.2 Canvas Dimensions and Coordinates（p506）

> [!abstract] 坐标系
> **`<canvas>` 元素的 `width` 和 `height` 属性，以及 `Canvas` 对象对应的 `width` 和 `height` 属性，指定 canvas 的尺寸。默认的 canvas 坐标系把原点 (0,0) 放在 canvas 的左上角。x 坐标向右递增，y 坐标向下递增。canvas 上的点可以用浮点值指定。**

> [!warning] ★ 改动尺寸 = 完全重置
> **canvas 的尺寸不能在不完全重置 canvas 的情况下被改变。设置 `Canvas` 的 `width` 或 `height` 属性（即使是把它们设为当前值）会清空 canvas、擦除当前路径，并把所有图形属性（包括当前变换和裁剪区域）重置为它们的初始状态。**

> [!abstract] 高清屏（Retina）上的正确做法
> - **`width` 和 `height` 属性指定 canvas 可以绘制进去的实际像素数。每个像素分配 4 字节内存，所以如果 `width` 和 `height` 都设为 100，canvas 会分配 40,000 字节来表示 10,000 个像素。**
> - **`width` 和 `height` 属性也指定 canvas 在屏幕上显示的默认尺寸（以 CSS 像素计）。**
> - **如果 `window.devicePixelRatio` 是 2，那么 100×100 CSS 像素实际上就是 40,000 个硬件像素。当 canvas 的内容被绘制到屏幕上时，内存里的 10,000 个像素将需要被放大以覆盖屏幕上的 40,000 个物理像素**，**这意味着你的图形不会像它们本可以做到的那样清晰。**
>
> ★ **为获得最佳图像质量，你不应该用 `width` 和 `height` 属性来设置 canvas 的屏幕尺寸。相反：**
> 1. **用 CSS 的 `width` 和 `height` 样式属性设置 canvas 期望的屏幕尺寸（CSS 像素）。**
> 2. **然后在你开始用 JavaScript 绘制之前，把 canvas 对象的 `width` 和 `height` 属性设为"CSS 像素数 × `window.devicePixelRatio`"。**
> **继续前面的例子，这个技术会让 canvas 以 100×100 CSS 像素显示，但为 200×200 像素分配内存。**
> ⚠️ **即使用了这个技术，用户仍可以放大 canvas，并且如果他们这样做可能会看到模糊或像素化的图形。这与 SVG 图形形成对照 —— 无论屏幕尺寸或缩放级别如何，SVG 图形都保持清晰。**

##### 15.8.3 Graphics Attributes（p507）

> [!abstract] ★ 图形状态与绘图命令分离
> **Example 15-5 在 canvas 的上下文对象上设置了 `fillStyle`、`strokeStyle` 和 `lineWidth` 属性。这些属性是图形属性，指定 `fill()` 和 `stroke()` 使用的颜色，以及 `stroke()` 绘制的线条的宽度。**
> **注意：这些参数不是传给 `fill()` 和 `stroke()` 方法的，而是 canvas 的一般图形状态（graphics state）的一部分。**
> ⇒ **如果你定义了一个绘制形状的方法且你自己没有设置这些属性，那么你的方法的调用者可以通过在调用你的方法之前设置 `strokeStyle` 和 `fillStyle` 属性来定义该形状的颜色。**
> ★ **这种"图形状态与绘图命令的分离"是 Canvas API 的根本，它类似于通过把 CSS 样式表应用于 HTML 文档而实现的"呈现与内容分离"。**

**Line styles（线型）**

| 属性 / 方法 | 说明 |
|---|---|
| **`lineWidth`** | **指定 `stroke()` 绘制的线有多宽（以 CSS 像素计）。默认值为 1。** ⚠️ **重要的是要理解：线宽由"调用 `stroke()` 时"的 `lineWidth` 属性决定，而不是由"调用 `lineTo()` 和其他路径构建方法时"的 `lineWidth` 决定。要完全理解 `lineWidth`，重要的是把路径想象成无限细的一维线。`stroke()` 方法绘制的线和曲线以路径为中心，两侧各有一半 `lineWidth`。** |
| **`lineCap`** | **当绘制宽度超过约两个像素的线时，`lineCap` 和 `lineJoin` 属性会对路径端点和两条路径段相交顶点的视觉外观产生显著影响。默认值：`lineCap` 为 `"butt"`** |
| **`lineJoin`** | **默认值 `"miter"`** |
| **`miterLimit`** | ⚠️ **注意：如果两条线以一个非常窄的角度相交，那么产生的斜接（miter）可能变得相当长且在视觉上分散注意力。如果某个顶点处的斜接会长于"线宽的一半 × `miterLimit` 属性"，那么该顶点将被用斜切（beveled）连接而不是斜接连接来绘制。默认值为 10。** |
| **`setLineDash([...])` / `getLineDash()`** | **与其他线型属性不同，虚线模式（dash pattern）是用方法而不是属性来设置和查询的。它是一组数字，指定"画多少像素、然后省略多少像素"。** |
| **`lineDashOffset`** | **指定绘制应从虚线模式的什么位置开始。默认为 0。** |

```javascript
c.setLineDash([18, 3, 3, 3]); // 18px dash, 3px space, 3px dot, 3px space
// Paths stroked with the dash pattern shown here begin with an 18-pixel dash,
// but if lineDashOffset is set to 21, then that same path would begin
// with a dot followed by a space and a dash.
```

> [!tip] 只想要"路径外侧"或"路径内侧"的描边？
> - **如果你在描边一条闭合路径，且只想让线出现在路径外侧 ⇒ 先描边，然后用不透明颜色填充，以隐藏出现在路径内侧的那部分描边。**
> - **如果你只想让线出现在闭合路径内侧 ⇒ 先调用 `save()` 和 `clip()` 方法，然后调用 `stroke()` 和 `restore()`。**（`save()`、`restore()` 和 `clip()` 方法在后面描述。）

> [!info] 建议复习原书图表：第 508 页 - 图 15-9（`lineCap` 与 `lineJoin` 属性）
> 核心结论：**`lineCap` 控制端点（默认 butt），`lineJoin` 控制拐角（默认 miter），`miterLimit` 默认 10 用于抑制过长的尖角。**

**Colors, patterns, and gradients（颜色、图案与渐变）**

> [!abstract] `fillStyle` / `strokeStyle` 的三种取值
> **这两个属性指定路径如何被填充和描边。"style" 这个词常常意味着颜色，但这些属性也可以被用来指定一个颜色渐变或一个用于填充和描边的图像。**（**注意：画一条线基本上等同于填充线两侧的窄区域，填充和描边本质上是同一种操作。**）
>
> **1. 纯色 / 半透明色：** **如果你要用纯色（或半透明色）填充或描边，只需把这些属性设为一个合法的 CSS 颜色字符串。不需要别的。**
>
> **2. 渐变：把 `fillStyle`（或 `strokeStyle`）设为一个由上下文的 `createLinearGradient()` 或 `createRadialGradient()` 方法返回的 `CanvasGradient` 对象。**
> - **`createLinearGradient()` 的参数是定义一条线的两个点的坐标**（**该线不需要是水平或垂直的**），**颜色沿这条线变化。**
> - **`createRadialGradient()` 的参数指定两个圆的中心和半径。**（**它们不必同心，但第一个圆通常完全位于第二个圆内部。**）**较小圆内部或较大圆外部的区域会被用纯色填充；两者之间的区域会用颜色渐变填充。**
> - **创建完定义"canvas 中哪些区域将被填充"的 `CanvasGradient` 对象后，你必须通过调用该 `CanvasGradient` 的 `addColorStop()` 方法来定义渐变颜色。第一个参数是 0.0 到 1.0 之间的数字，第二个参数是 CSS 颜色规范。**
> - **你必须至少调用这个方法两次来定义一个简单颜色渐变，但也可以调用更多次。`0.0` 处的颜色出现在渐变起点，`1.0` 处的颜色出现在渐变终点。如果你指定了额外的颜色，它们会出现在渐变中指定的分数位置。在你指定的点之间，颜色会被平滑插值。**
>
> ```javascript
> // A linear gradient, diagonally across the canvas (assuming no transforms)
> let bgfade = c.createLinearGradient(0,0,canvas.width,canvas.height);
> bgfade.addColorStop(0.0, "#88f");  // Start with light blue in upper left
> bgfade.addColorStop(1.0, "#fff");  // Fade to white in lower right
> // A gradient between two concentric circles. Transparent in the middle
> // fading to translucent gray and then back to transparent.
> let donut = c.createRadialGradient(300,300,100, 300,300,300);
> donut.addColorStop(0.0, "transparent");           // Transparent
> donut.addColorStop(0.7, "rgba(100,100,100,.9)");  // Translucent gray
> donut.addColorStop(1.0, "rgba(0,0,0,0)");         // Transparent again
> ```
> ⚠️ **关于渐变的一个重要认识：它们不是位置无关的。当你创建一个渐变时，你为渐变指定了边界。如果你随后试图填充那些边界之外的区域，你会得到在渐变某一端定义的纯色。**
>
> **3. 图像（图案）：把 `fillStyle` 或 `strokeStyle` 设为一个由上下文对象的 `createPattern()` 方法返回的 `CanvasPattern`。**
> - **该方法的第一个参数应该是一个 `<img>` 或 `<canvas>` 元素，包含你想用来填充或描边的图像。**（**注意：源图像或 canvas 不需要被插入文档就能以这种方式使用。**）
> - **第二个参数是字符串 `"repeat"`、`"repeat-x"`、`"repeat-y"` 或 `"no-repeat"`，指定背景图像是否重复（以及在哪个维度上重复）。**

**Text styles（文本样式）**

| 属性 | 说明 |
|---|---|
| **`font`** | **指定文本绘制方法 `fillText()` 和 `strokeText()` 使用的字体。其值应当是一个与 CSS `font` 属性语法相同的字符串。** |
| **`textAlign`** | **指定文本相对于传给 `fillText()` 或 `strokeText()` 的 X 坐标应如何水平对齐。合法值为 `"start"`、`"left"`、`"center"`、`"right"`、`"end"`。默认是 `"start"`，对从左到右的文本而言，其含义与 `"left"` 相同。** |
| **`textBaseline`** | **指定文本相对于 y 坐标应如何垂直对齐。默认值是 `"alphabetic"`，适用于拉丁文及类似文字。`"ideographic"` 值用于中文和日文等文字。`"hanging"` 值用于天城文及类似文字（用于印度许多语言）。`"top"`、`"middle"` 和 `"bottom"` 基线是纯粹的几何基线，基于字体的 "em square"。** |

**Shadows（阴影）**

> [!abstract] 四个属性控制投影
> **上下文对象的四个属性控制投影的绘制。如果你适当设置这些属性，你绘制的任何线、区域、文本或图像都会被赋予一个阴影，使它看起来像是浮在 canvas 表面之上。**
>
> | 属性 | 说明 |
> |---|---|
> | **`shadowColor`** | **指定阴影的颜色。默认是完全透明的黑色，且除非你把这个属性设为一个半透明或不透明的颜色，阴影永远不会出现。这个属性只能被设为颜色字符串：图案和渐变不允许用于阴影。使用半透明的阴影颜色会产生最真实的阴影效果，因为它允许背景透出来。** |
> | **`shadowOffsetX` / `shadowOffsetY`** | **指定阴影的 X 和 Y 偏移。两个属性的默认值都是 0，这会把阴影直接放在你的绘制物之下，在那里它是不可见的。如果你把两个属性都设为正值，阴影会出现在你绘制物的下方和右侧，就好像在左上方有一个光源，从计算机屏幕外照到 canvas 上。更大的偏移产生更大的阴影，并使绘制的物体看起来"更高"地浮在 canvas 上方。** ⚠️ **这些值不受坐标变换（§15.8.5）影响：即使形状被旋转和缩放，阴影方向和"高度"保持一致。** |
> | **`shadowBlur`** | **指定阴影边缘有多模糊。默认值 0 产生清晰、不模糊的阴影。更大的值产生更多模糊，直到一个由实现定义的上限。** |

**Translucency and compositing（半透明与合成）**

> [!abstract] `globalAlpha` 与 `globalCompositeOperation`
> - **如果你想用半透明颜色描边或填充一条路径，你可以用支持 alpha 透明度的 CSS 颜色语法（如 `"rgba(…)"`）来设置 `strokeStyle` 或 `fillStyle`。"RGBA" 中的 "a" 代表 "alpha"，是一个 0（完全透明）到 1（完全不透明）之间的值。**
> - **但 Canvas API 提供了另一种处理半透明颜色的方式。如果你不想为每个颜色显式指定一个 alpha 通道，或者你想给不透明的图像或图案添加半透明性，你可以设置 `globalAlpha` 属性。你绘制的每个像素的 alpha 值都会乘以 `globalAlpha`。**
>   - **默认值是 1，即不添加任何透明。**
>   - **如果你把它设为 0，你绘制的一切都将完全透明，canvas 中不会出现任何东西。**
>   - **但如果你把这个属性设为 0.5，那么本来不透明的像素将变成 50% 不透明，本来 50% 不透明的像素将变成 25% 不透明。**
> - **当你描线、填充区域、绘制文本或复制图像时，你通常期望新像素被绘制在 canvas 中已有像素的上面。如果你绘制的是不透明像素，它们只是替换已经在那里的像素。如果你用半透明像素绘制，新的（"源"）像素会与旧的（"目标"）像素结合，使旧像素根据新像素的透明程度透出来。**
> - ★ **把新的（可能半透明的）源像素与既有的（可能半透明的）目标像素结合起来的过程被称为合成（compositing）**，**前面描述的合成过程就是 Canvas API 结合像素的默认方式。但你可以设置 `globalCompositeOperation` 属性来指定其他结合像素的方式。默认值是 `"source-over"`，意味着源像素……**

**……被绘制在目标像素"之上"，并且如果源是半透明的，就与它们结合。但如果你把 `globalCompositeOperation` 设为 `"destination-over"`，那么 canvas 会像"新源像素被绘制在既有目标像素之下"那样结合像素。如果目标是半透明或透明的，源像素颜色的部分或全部在结果颜色中可见。**
**另一个例子：合成模式 `"source-atop"` 把源像素与目标像素的透明度结合，使得在 canvas 中已经完全透明的部分上不会绘制任何东西。**
**`globalCompositeOperation` 有许多合法值，但大多数只有专门用途，本书不覆盖。**

**Saving and restoring graphics state（保存与恢复图形状态）**

> [!question] 能不能通过多次 `getContext()` 得到多个"画笔"？
> **由于 Canvas API 把图形属性定义在上下文对象上，你可能会被诱惑去多次调用 `getContext()` 以获得多个上下文对象。如果你能这样做，你就可以在每个上下文上定义不同的属性：每个上下文就会像一支不同的画笔，用不同的颜色作画、或画出不同宽度的线。**
> ⚠️ **不幸的是，你不能以这种方式使用 canvas。每个 `<canvas>` 元素只有一个上下文对象，且每次对 `getContext()` 的调用都返回同一个 `CanvasRenderingContext2D` 对象。**

> [!abstract] `save()` / `restore()`
> **尽管 Canvas API 一次只允许你定义一组图形属性，但它确实允许你保存当前图形状态，以便你可以改变它、然后稍后轻松恢复它。**
> - **`save()` 方法把当前图形状态压入一个已保存状态的栈。**
> - **`restore()` 方法弹出该栈并恢复最近保存的状态。**
> - **本节描述的所有属性都是被保存状态的一部分，当前变换和裁剪区域也是（两者都在后面解释）。**
> - ⚠️ **重要：当前已定义的路径和当前点不是图形状态的一部分，不能被保存和恢复。**
>
> ```javascript
> c.save();                      // Save current coordinate system
> c.setTransform(1,0,0,1,0,0);   // Revert to the default coordinate system
> // Perform operations using default CSS pixel coordinates
> c.restore();                   // Restore the saved coordinate system
> ```

##### 15.8.4 Canvas Drawing Operations（p512）

**Rectangles（矩形）**

> [!abstract] 四个矩形方法
> **`CanvasRenderingContext2D` 定义了四个绘制矩形的方法。这四个矩形方法都期望两个参数指定矩形的一个角，其后是矩形的宽度和高度。通常你指定左上角，然后传一个正的宽度和正的高度，但你也可以指定其他角并传负的尺寸。**
>
> | 方法 | 作用 |
> |---|---|
> | **`fillRect()`** | **用当前 `fillStyle` 填充指定矩形** |
> | **`strokeRect()`** | **用当前 `strokeStyle` 和其他线属性描出指定矩形的轮廓** |
> | **`clearRect()`** | **类似 `fillRect()`，但它忽略当前填充样式，用透明黑色像素（所有空白 canvas 的默认颜色）填充该矩形** |
> | **`rect()`** | ★ **最后一个名为 `rect()` 的矩形方法确实会影响当前路径：它把指定矩形作为它自己的一条子路径添加到路径中。像其他路径定义方法一样，它自己不填充也不描边任何东西。** |
>
> ⚠️ **关于前三个方法的重要一点：它们不影响当前路径或该路径内的当前点。**

**Curves（曲线）**

> [!abstract] 五种加曲线的方法
> **一条路径是子路径的序列，而一条子路径是 connected points 的序列。在 §15.8.1 中我们定义的路径里，那些点是用直线段连接的，但情况并不总是如此。`CanvasRenderingContext2D` 对象定义了许多"向子路径添加一个新点、并用一条曲线把当前点连到那个新点"的方法：**
>
> | 方法 | 说明 |
> |---|---|
> | **`arc()`** | **向路径添加一个圆，或圆的一部分（一段弧）。要绘制的弧用六个参数指定：圆心的 x 和 y 坐标、圆的半径、弧的起始角和终止角、以及这两个角之间弧的方向（顺时针或逆时针）。** ★ **如果路径中存在当前点，那么该方法先用一条直线把当前点连到弧的起点（绘制楔形或饼图切片时这很有用），然后用圆的一部分把弧的起点连到弧的终点，把弧的终点留作新的当前点。如果调用该方法时没有当前点，那么它只把那段圆弧添加到路径。** |
> | **`ellipse()`** | **与 `arc()` 很相似，只是它向路径添加一个椭圆或椭圆的一部分。它不是一个半径，而是两个：x 轴半径和 y 轴半径。另外，因为椭圆不是径向对称的，该方法还接受另一个参数，指定该椭圆绕其中心顺时针旋转的弧度数。** |
> | **`arcTo()`** | **像 `arc()` 方法那样画一条直线和一段圆弧，但它用不同的参数指定要绘制的弧。`arcTo()` 的参数指定点 P1 和 P2 以及一个半径。被添加到路径的弧具有指定的半径。它开始于与"（假想的）从当前点到 P1 的线"的切点，结束于与"（假想的）P1 和 P2 之间的线"的切点。** ★ **这种看起来不寻常的指定弧的方式，实际上对于绘制带圆角的形状非常有用。如果你指定半径为 0，该方法只是从当前点画一条直线到 P1。但若半径非零，它从当前点沿 P1 的方向画一条直线，然后把那条线在一个圆上绕过去，直到它朝着 P2 的方向。** |
> | **`bezierCurveTo()`** | **向子路径添加一个新点 P，并用一条三次贝塞尔曲线把当前点连到它。曲线的形状由两个"控制点" C1 和 C2 指定。在曲线的起点（在当前点处），曲线朝着 C1 的方向前进。在曲线的终点（在点 P 处），曲线从 C2 的方向抵达。在这些点之间，曲线的方向平滑变化。点 P 成为该子路径的新当前点。** |
> | **`quadraticCurveTo()`** | **与 `bezierCurveTo()` 类似，但它使用二次贝塞尔曲线而不是三次贝塞尔曲线，且只有一个控制点。** |

**Example 15-6：向路径添加曲线（生成图 15-10）**

> [!note] 原书提示：**这段代码里演示的方法是 Canvas API 中最复杂的一些；查阅在线参考以获得这些方法及其参数的完整细节。**

```javascript
// A utility function to convert angles from degrees to radians
function rads(x) { return Math.PI*x/180; }
// Get the context object of the document's canvas element
let c = document.querySelector("canvas").getContext("2d");
// Define some graphics attributes and draw the curves
c.fillStyle = "#aaa";     // Gray fills
c.lineWidth = 2;          // 2-pixel black (by default) lines
// Draw a circle.
// There is no current point, so draw just the circle with no straight
// line from the current point to the start of the circle.
c.beginPath();
c.arc(75,100,50,          // Center at (75,100), radius 50
      0,rads(360),false); // Go clockwise from 0 to 360 degrees
c.fill();                 // Fill the circle
c.stroke();               // Stroke its outline.
// Now draw an ellipse in the same way
c.beginPath();            // Start new path not connected to the circle
c.ellipse(200, 100, 50, 35, rads(15),  // Center, radii, and rotation
          0, rads(360), false);        // Start angle, end angle, direction
// Draw a wedge. Angles are measured clockwise from the positive x axis.
// Note that arc() adds a line from the current point to the arc start.
c.moveTo(325, 100);       // Start at the center of the circle.
c.arc(325, 100, 50,       // Circle center and radius
      rads(-60), rads(0), // Start at angle -60 and go to angle 0
      true);              // counterclockwise
c.closePath();            // Add radius back to the center of the circle
// Similar wedge, offset a bit, and in the opposite direction
c.moveTo(340, 92);
c.arc(340, 92, 42, rads(-60), rads(0), false);
c.closePath();
// Use arcTo() for rounded corners. Here we draw a square with
// upper left corner at (400,50) and corners of varying radii.
c.moveTo(450, 50);           // Begin in the middle of the top edge.
c.arcTo(500,50,500,150,30);  // Add part of top edge and upper right corner.
c.arcTo(500,150,400,150,20); // Add right edge and lower right corner.
c.arcTo(400,150,400,50,10);  // Add bottom edge and lower left corner.
c.arcTo(400,50,500,50,0);    // Add left edge and upper left corner.
c.closePath();               // Close path to add the rest of the top edge.
// Quadratic Bezier curve: one control point
c.moveTo(525, 125);                      // Begin here
c.quadraticCurveTo(550, 75, 625, 125);   // Draw a curve to (625, 125)
c.fillRect(550-3, 75-3, 6, 6);           // Mark the control point (550,75)
// Cubic Bezier curve
c.moveTo(625, 100);                      // Start at (625, 100)
c.bezierCurveTo(645,70,705,130,725,100); // Curve to (725, 100)
c.fillRect(645-3, 70-3, 6, 6);           // Mark control points
c.fillRect(705-3, 130-3, 6, 6);
// Finally, fill the curves and stroke their outlines.
c.fill();
c.stroke();
```

> [!info] 建议复习原书图表：第 514 页 - 图 15-10（canvas 中的曲线路径）
> 核心结论：**圆 / 椭圆 / 楔形 / 圆角矩形 / 二次贝塞尔 / 三次贝塞尔，全部由 `arc`、`ellipse`、`arcTo`、`quadraticCurveTo`、`bezierCurveTo` 五个方法覆盖。**

**Text（文本）**

> [!abstract] 绘制与测量
> - **要在 canvas 中绘制文本，你通常使用 `fillText()` 方法，它用 `fillStyle` 属性指定的颜色（或渐变或图案）绘制文本。**
> - **为了在大字号下获得特殊效果，你可以用 `strokeText()` 绘制单个字体字形的轮廓。**
> - **两个方法都把要绘制的文本作为第一个参数，并把文本的 x 和 y 坐标作为第二和第三个参数。两个方法都不影响当前路径或当前点。**
> - **`fillText()` 和 `strokeText()` 接受一个可选的第四个参数。如果给出，该参数指定要显示的文本的最大宽度。如果使用 `font` 属性绘制时文本会比指定值更宽，canvas 会通过缩放它、或使用更窄或更小的字体来使它适合。**
> - **如果你需要在绘制之前自己测量文本，把它传给 `measureText()` 方法。该方法返回一个 `TextMetrics` 对象，指定用当前字体绘制时该文本的度量。**
>   ⚠️ **在撰写本文时，`TextMetrics` 对象中包含的唯一"度量"是 width。**
>   ```javascript
>   let width = c.measureText(text).width;
>   ```
>   **例如，如果你想在 canvas 中居中一串文本，这就很有用。**

**Images（图像）**

> [!abstract] `drawImage()` 的三种调用形式
> **除了矢量图形（路径、线条等），Canvas API 也支持位图图像。`drawImage()` 方法把源图像（或源图像内某个矩形）的像素复制到 canvas 上，必要时缩放和旋转图像的像素。**
> **`drawImage()` 可以用三个、五个或九个参数调用。在所有情况下，第一个参数是要从中复制像素的源图像。这个图像参数常常是一个 `<img>` 元素，但它也可以是另一个 `<canvas>` 元素，甚至是一个 `<video>` 元素（将从中复制单帧）。**
> ⚠️ **如果你指定一个仍在加载其数据的 `<img>` 或 `<video>` 元素，`drawImage()` 调用将什么也不做。**
>
> | 参数个数 | 语义 |
> |---|---|
> | **3** | **第二和第三个参数指定图像左上角要被绘制到的 x 和 y 坐标。整个源图像被复制到 canvas。x 和 y 坐标在当前坐标系中解释，并且根据当前生效的 canvas 变换，图像会被缩放和旋转。** |
> | **5** | **在前面描述的 x 和 y 参数之外增加 width 和 height 参数。这四个参数定义 canvas 内的一个目标矩形。源图像的左上角在 (x,y)，右下角在 (x+width, y+height)。同样复制整个源图像。用这个版本的方法，源图像会被缩放以适应目标矩形。** |
> | **9** | **同时指定一个源矩形和一个目标矩形，只复制源矩形内的像素。第二到第五个参数指定源矩形，以 CSS 像素度量。** ⚠️ **如果源图像是另一个 canvas，源矩形使用那个 canvas 的默认坐标系，并忽略任何已指定的变换。第六到第九个参数指定图像被绘制进去的目标矩形，处于 canvas 的当前坐标系中，而不是默认坐标系中。** |

> [!tip] 从 canvas 导出静态快照：`toDataURL()`
> **除了把图像绘制进 canvas，我们也可以用 `toDataURL()` 方法把 canvas 的内容提取为一个图像。**
> ⚠️ **与这里描述的所有其他方法不同，`toDataURL()` 是 `Canvas` 元素自身的方法，而不是上下文对象的方法。**
> **你通常不带参数调用 `toDataURL()`，它会把 canvas 的内容作为一个 PNG 图像返回，用一个 `data:` URL 编码为字符串。返回的 URL 适合与 `<img>` 元素一起使用**，你可以这样制作一个 canvas 的静态快照：
> ```javascript
> let img = document.createElement("img");  // Create an <img> element
> img.src = canvas.toDataURL();             // Set its src attribute
> document.body.appendChild(img);           // Append it to the document
> ```

##### 15.8.5 Coordinate System Transforms（p517）

> [!abstract] 默认坐标系 vs 当前变换矩阵
> **正如我们注意到的，canvas 的默认坐标系把原点放在左上角，x 坐标向右递增，y 坐标向下递增。在这个默认系统中，一个点的坐标直接映射到一个 CSS 像素（后者又直接映射到一个或多个设备像素）。**
> **某些 canvas 操作和属性（如提取原始像素值和设置阴影偏移）总是使用这个默认坐标系。**
> ★ **但除了默认坐标系之外，每个 canvas 都有一个"当前变换矩阵"作为其图形状态的一部分。这个矩阵定义 canvas 的当前坐标系。在大多数 canvas 操作中，当你指定一个点的坐标时，它被当作当前坐标系中的一个点，而不是默认坐标系中的点。当前变换矩阵被用来把你指定的坐标转换为默认坐标系中的等价坐标。**

> [!abstract] 四个基本变换方法
> - **`setTransform()` 方法允许你直接设置一个 canvas 的变换矩阵，但坐标系变换通常更容易被指定为一系列平移、旋转和缩放操作。**
> - **`translate()` 方法简单地把坐标系原点向左、右、上、下移动。**
> - **`rotate()` 方法把坐标轴按指定角度顺时针旋转。**（**Canvas API 总是以弧度指定角度。要把度转换为弧度，除以 180 再乘以 `Math.PI`。**）
> - **`scale()` 方法沿 x 轴或 y 轴拉伸或收缩距离。**
>
> ⚠️ **给 `scale()` 方法传一个负的缩放因子会跨原点翻转那个轴，就像它被镜子反射一样。这正是图 15-11 左下方所做的：先用 `translate()` 把原点移到 canvas 的左下角，然后用 `scale()` 把 y 轴翻转过来，使 y 坐标随着我们往页面上方走而递增。**
> **像这样翻转的坐标系在代数课上是熟悉的，可能对在图表上绘制数据点很有用。但注意，它会使文本难以阅读！**

> [!info] 建议复习原书图表：第 518 页 - 图 15-11（坐标系变换）
> 核心结论：**同一组坐标轴画了七遍，唯一变化的是当前变换**；**变换同时影响文本和线条**。

**Understanding transformations mathematically（从数学上理解变换）**

> [!abstract] 三个基本变换的方程
> **`c.translate(dx,dy)`：**
> ```
> x' = x + dx;  // An X coordinate of 0 in the new system is dx in the old
> y' = y + dy;
> ```
> **`c.scale(sx,sy)`：**
> ```
> x' = sx * x;
> y' = sy * y;
> ```
> **`c.rotate(a)`（三角方程）：**
> ```
> x' = x * cos(a) - y * sin(a);
> y' = y * cos(a) + x * sin(a);
> ```

> [!warning] ★ 顺序很重要（一个具体的对照）
> **注意变换的顺序是有影响的。假设我们从一个 canvas 的默认坐标系开始，先平移它，然后缩放它。为了把当前坐标系中的点 (x,y) 映射回默认坐标系中的点 (x'',y'')，我们必须先应用缩放方程把该点映射到"已平移但未缩放"坐标系中的一个中间点 (x',y')，然后用平移方程把这个中间点映射到 (x'',y'')。结果是：**
> ```
> x'' = sx*x + dx;
> y'' = sy*y + dy;
> ```
> **另一方面，如果我们先调用 `scale()` 再调用 `translate()`，得到的方程会不同：**
> ```
> x'' = sx*(x + dx);
> y'' = sy*(y + dy);
> ```
> ⇒ **代数地思考变换序列时要记住的关键点是：你必须从最后一个（最近的）变换往回推到第一个。但几何地思考被变换的坐标轴时，你从第一个变换向前推进到最后一个。**

> [!abstract] 仿射变换（affine transforms）与 `transform()`
> **canvas 支持的变换被称为仿射变换。仿射变换可以改变点之间的距离和线之间的角度，但平行线在经过仿射变换后始终保持平行 —— 例如，不可能用仿射变换来指定鱼眼镜头畸变。**
> **一个任意的仿射变换可以由下面这些方程中的六个参数 a 到 f 描述：**
> ```
> x' = ax + cy + e
> y' = bx + dy + f
> ```
> **你可以通过把这六个参数传给 `transform()` 方法，把一个任意变换应用到当前坐标系。图 15-11 展示了两种你可以用 `transform()` 方法实现的变换 —— 剪切（shears）和绕指定点旋转：**
> ```javascript
> // Shear transform:
> //   x' = x + kx*y;
> //   y' = ky*x + y;
> function shear(c, kx, ky) { c.transform(1, ky, kx, 1, 0, 0); }
> // Rotate theta radians counterclockwise around the point (x,y)
> // This can also be accomplished with a translate, rotate, translate sequence
> function rotateAbout(c, theta, x, y) {
>     let ct = Math.cos(theta);
>     let st = Math.sin(theta);
>     c.transform(ct, -st, st, ct, -x*ct-y*st+x, x*st-y*ct+y);
> }
> ```
> ⚠️ **`setTransform()` 接受与 `transform()` 相同的参数，但它不是变换当前坐标系，而是忽略当前系统、变换默认坐标系，并把结果作为新的当前坐标系。**

**Example 15-7：用变换画 Koch 雪花分形（图 15-12）**

> [!note] 原书评价：**产生这些图形的代码很优雅，但它对递归坐标系变换的使用使它有些难以理解。即使你没有跟上所有细微之处，注意代码只包含一次对 `lineTo()` 方法的调用。图 15-12 中的每一条线段都是这样画的：`c.lineTo(len, 0);`。变量 `len` 的值在程序执行期间不改变，所以每条线段的位置、方向和长度都由平移、旋转和缩放操作决定。**

```javascript
let deg = Math.PI/180;  // For converting degrees to radians
// Draw a level-n Koch snowflake fractal on the canvas context c,
// with lower-left corner at (x,y) and side length len.
function snowflake(c, n, x, y, len) {
    c.save();           // Save current transformation
    c.translate(x,y);   // Translate origin to starting point
    c.moveTo(0,0);      // Begin a new subpath at the new origin
    leg(n);             // Draw the first leg of the snowflake
    c.rotate(-120*deg); // Now rotate 120 degrees counterclockwise
    leg(n);             // Draw the second leg
    c.rotate(-120*deg); // Rotate again
    leg(n);             // Draw the final leg
    c.closePath();      // Close the subpath
    c.restore();        // And restore original transformation
    // Draw a single leg of a level-n Koch snowflake.
    // This function leaves the current point at the end of the leg it has
    // drawn and translates the coordinate system so the current point is (0,0).
    // This means you can easily call rotate() after drawing a leg.
    function leg(n) {
        c.save();               // Save the current transformation
        if (n === 0) {          // Nonrecursive case:
            c.lineTo(len, 0);   //   Just draw a horizontal line
        }                       //                                       _  _
        else {                  // Recursive case: draw 4 sub-legs like:  \/
            c.scale(1/3,1/3);   // Sub-legs are 1/3 the size of this leg
            leg(n-1);           // Recurse for the first sub-leg
            c.rotate(60*deg);   // Turn 60 degrees clockwise
            leg(n-1);           // Second sub-leg
            c.rotate(-120*deg); // Rotate 120 degrees back
            leg(n-1);           // Third sub-leg
            c.rotate(60*deg);   // Rotate back to our original heading
            leg(n-1);           // Final sub-leg
        }
        c.restore();            // Restore the transformation
        c.translate(len, 0);    // But translate to make end of leg (0,0)
    }
}
let c = document.querySelector("canvas").getContext("2d");
snowflake(c, 0, 25, 125, 125);  // A level-0 snowflake is a triangle
snowflake(c, 1, 175, 125, 125); // A level-1 snowflake is a 6-sided star
snowflake(c, 2, 325, 125, 125); // etc.
snowflake(c, 3, 475, 125, 125);
snowflake(c, 4, 625, 125, 125); // A level-4 snowflake looks like a snowflake!
c.stroke();                     // Stroke this very complicated path
```

> [!tip] 这段代码为什么是"变换的威力"的最佳演示
> 1. **整个程序只有一次 `lineTo(len, 0)`** —— 所有线段的位置/方向/长度全靠 `translate` + `rotate` + `scale`。
> 2. **`c.save()` / `c.restore()` 成对出现在 `leg()` 内部**，保证 **递归返回后变换被还原**，然后再 `c.translate(len, 0)` 把"腿的末端"变成新原点。
> 3. **`rotate()` 顺时针为正 ⇒ `-120*deg` 是逆时针 120°**（**因为 y 轴向下**）。

> [!info] 建议复习原书图表：第 521 页 - 图 15-12（Koch 雪花，0-4 级递归）
> 核心结论：**level 0 = 三角形；level 1 = 六角星；level 4 = 雪花。** 递归 + 变换 = 分形。

##### 15.8.6 Clipping（p522）

> [!abstract] `clip()`
> **在定义一条路径之后，你通常调用 `stroke()` 或 `fill()`（或两者）。你也可以调用 `clip()` 方法来定义一个裁剪区域。一旦一个裁剪区域被定义，就不会有任何东西被绘制在它之外。**
> **图 15-13 展示了使用裁剪区域产生的一幅复杂图形。图形中间那条竖直条纹和底部的文本是在没有裁剪区域的情况下被描边的，然后在定义了三角形裁剪区域之后被填充。**

```javascript
// Define some drawing attributes
c.font = "bold 60pt sans-serif";    // Big font
c.lineWidth = 2;                    // Narrow lines
c.strokeStyle = "#000";             // Black lines
// Outline a rectangle and some text
c.strokeRect(175, 25, 50, 325);     // A vertical stripe down the middle
c.strokeText("<canvas>", 15, 330);  // Note strokeText() instead of fillText()
// Define a complex path with an interior that is outside.
polygon(c,3,200,225,200);           // Large triangle
polygon(c,3,200,225,100,0,true);    // Smaller reverse triangle inside
// Make that path the clipping region.
c.clip();
// Stroke the path with a 5 pixel line, entirely inside the clipping region.
c.lineWidth = 10;       // Half of this 10 pixel line will be clipped away
c.stroke();
// Fill the parts of the rectangle and text that are inside the clipping region
c.fillStyle = "#aaa";             // Light gray
c.fillRect(175, 25, 50, 325);     // Fill the vertical stripe
c.fillStyle = "#888";             // Darker gray
c.fillText("<canvas>", 15, 330);  // Fill the text
```

> [!warning] ★ `clip()` 只能缩小、不能放大裁剪区域
> **重要的是要注意：当你调用 `clip()` 时，当前路径本身会被裁剪到当前裁剪区域，然后那个被裁剪过的路径成为新的裁剪区域。这意味着 `clip()` 方法可以缩小裁剪区域，但永远不能放大它。**
> **没有方法可以重置裁剪区域**，**所以在调用 `clip()` 之前，你通常应该先调用 `save()`，以便稍后可以 `restore()` 那个未裁剪的区域。**
>
> **另：上面例子用 "大三角形 + 反向小三角形" 制造了一个"内部是外部"的复杂路径** —— 这正是 §15.8.1 nonzero winding rule 的直接应用（**"Smaller reverse triangle inside"**）。

> [!info] 建议复习原书图表：第 522 页 - 图 15-13（未裁剪的描边与已裁剪的填充）
> 核心结论：**先 `strokeRect`/`strokeText` 画完整轮廓，再 `clip()`，最后 `fillRect`/`fillText` 只填裁剪区内的部分 —— 这就是"空心字/局部填充"效果的标准做法。**

##### 15.8.7 Pixel Manipulation（p523）

> [!abstract] 三个方法
> - **`getImageData()` 方法返回一个 `ImageData` 对象，表示来自你的 canvas 一个矩形区域的原始像素（以 R、G、B 和 A 分量表示）。**
> - **你可以用 `createImageData()` 创建空的 `ImageData` 对象。**
> - **`ImageData` 对象中的像素是可写的，所以你可以任意设置它们，然后用 `putImageData()` 把那些像素复制回 canvas。**

> [!warning] 四条底层语义（与图形状态无关）
> 1. **这些像素操作方法提供了对 canvas 的非常底层的访问。**
> 2. **你传给 `getImageData()` 的矩形处于默认坐标系中：它的尺寸以 CSS 像素度量，且不受当前变换影响。**
> 3. **当你调用 `putImageData()` 时，你指定的位置也以默认坐标系度量。**
> 4. ⚠️ **此外，`putImageData()` 忽略所有图形属性。它不执行任何合成，不把像素乘以 `globalAlpha`，也不绘制阴影。**

**Example 15-8：用 `ImageData` 做运动模糊**

```javascript
// Smear the pixels of the rectangle to the right, producing a
// sort of motion blur as if objects are moving from right to left.
// n must be 2 or larger. Larger values produce bigger smears.
// The rectangle is specified in the default coordinate system.
function smear(c, n, x, y, w, h) {
    // Get the ImageData object that represents the rectangle of pixels to smear
    let pixels = c.getImageData(x, y, w, h);
    // This smear is done in-place and requires only the source ImageData.
    // Some image processing algorithms require an additional ImageData to
    // store transformed pixel values. If we needed an output buffer, we could
    // create a new ImageData with the same dimensions like this:
    //   let output_pixels = c.createImageData(pixels);
    // Get the dimensions of the grid of pixels in the ImageData object
    let width = pixels.width, height = pixels.height;
    // This is the byte array that holds the raw pixel data, left-to-right and
    // top-to-bottom. Each pixel occupies 4 consecutive bytes in R,G,B,A order.
    let data = pixels.data;
    // Each pixel after the first in each row is smeared by replacing it with
    // 1/nth of its own value plus m/nths of the previous pixel's value
    let m = n-1;
    for(let row = 0; row < height; row++) {  // For each row
        let i = row*width*4 + 4;  // The offset of the second pixel of the row
        for(let col = 1; col < width; col++, i += 4) { // For each column
            data[i] =   (data[i] + data[i-4]*m)/n;     // Red pixel component
            data[i+1] = (data[i+1] + data[i-3]*m)/n;   // Green
            data[i+2] = (data[i+2] + data[i-2]*m)/n;   // Blue
            data[i+3] = (data[i+3] + data[i-1]*m)/n;   // Alpha component
        }
    }
    // Now copy the smeared image data back to the same position on the canvas
    c.putImageData(pixels, x, y);
}
```

> [!tip] 这段代码的关键认知
> **`ImageData.data` 是一个扁平的字节数组，每像素占 4 个连续字节（R,G,B,A），按从左到右、从上到下排列** ⇒ 索引步进是 `+4`，"前一个像素"是 `-4`。**这是所有 canvas 图像处理的基础数据结构。**

> [!info] 建议复习原书图表：第 524 页 - 图 15-14（用图像处理创建的运动模糊效果）
> 核心结论：**`getImageData` → 原地改写 `data` → `putImageData`**，这就是 canvas 做滤镜/图像处理的通用三步。

#### 15.9 Audio APIs（p525）

> [!note] 原书明确略过的部分
> **HTML 的 `<audio>` 和 `<video>` 标签让你轻松地在网页中包含声音和视频。它们是带有重要 API 和不平凡用户界面的复杂元素。你可以用 `play()` 和 `pause()` 方法控制媒体播放。你可以设置 `volume` 和 `playbackRate` 属性来控制音频音量和播放速度。你还可以通过设置 `currentTime` 属性跳到媒体中的某个特定时间。**
> **但我们不在这里进一步详细覆盖 `<audio>` 和 `<video>` 标签。下面的小节演示两种为你的网页添加脚本化音效的方式。**

##### 15.9.1 The Audio() Constructor（p525）

> [!abstract] 不必在 HTML 里放 `<audio>` 标签
> **你不必为了在网页中包含音效而在 HTML 文档中包含一个 `<audio>` 标签。你可以用普通的 DOM `document.createElement()` 方法动态创建 `<audio>` 元素，或者作为快捷方式，你可以直接使用 `Audio()` 构造器。**
> **你不必把创建的元素添加到你的文档中就能播放它。你可以直接调用它的 `play()` 方法：**

```javascript
// Load the sound effect in advance so it is ready for use
let soundeffect = new Audio("soundeffect.mp3");
// Play the sound effect whenever the user clicks the mouse button
document.addEventListener("click", () => {
    soundeffect.cloneNode().play(); // Load and play the sound
});
```

> [!tip] 为什么用 `cloneNode()`？
> **注意这里 `cloneNode()` 的用法。如果用户快速点击鼠标，我们希望能够同时播放多个重叠的音效副本。要做到这一点，我们需要多个 Audio 元素。**
> **因为这些 Audio 元素没有被添加到文档中，它们会在播放完毕后被垃圾回收。**

##### 15.9.2 The WebAudio API（p526）

> [!abstract] 心智模型：老式电子合成器 + 接线
> **除了用 Audio 元素回放录制好的声音，web 浏览器还允许用 WebAudio API 生成和回放合成的声音。**
> **使用 WebAudio API 就像用接线（patch cords）把一台老式电子合成器接起来。使用 WebAudio，你创建一组 `AudioNode` 对象（它们表示波形的源、变换或目的地），然后把这些节点连接成一个网络以产生声音。**
> ⚠️ **这个 API 并不特别复杂，但完整的解释需要理解电子音乐和信号处理的概念，那些超出了本书范围。**

```javascript
// Begin by creating an audioContext object. Safari still requires
// us to use webkitAudioContext instead of AudioContext.
let audioContext = new (this.AudioContext||this.webkitAudioContext)();
// Define the base sound as a combination of three pure sine waves
let notes = [ 293.7, 370.0, 440.0 ]; // D major chord: D, F# and A
// Create oscillator nodes for each of the notes we want to play
let oscillators = notes.map(note => {
    let o = audioContext.createOscillator();
    o.frequency.value = note;
    return o;
});
// Shape the sound by controlling its volume over time.
// Starting at time 0 quickly ramp up to full volume.
// Then starting at time 0.1 slowly ramp down to 0.
let volumeControl = audioContext.createGain();
volumeControl.gain.setTargetAtTime(1, 0.0, 0.02);
volumeControl.gain.setTargetAtTime(0, 0.1, 0.2);
// We're going to send the sound to the default destination:
// the user's speakers
let speakers = audioContext.destination;
// Connect each of the source notes to the volume control
oscillators.forEach(o => o.connect(volumeControl));
// And connect the output of the volume control to the speakers.
volumeControl.connect(speakers);
```

> [!abstract] WebAudio 的四步流程（从上面代码提炼）
> 1. **创建 `AudioContext`（Safari 需要 `webkitAudioContext` 回退）。**
> 2. **用 `createOscillator()` 创建振荡器节点作为声源，设置 `frequency.value`。**（**本例 D 大调和弦 D、F#、A = 293.7 / 370.0 / 440.0 Hz**）
> 3. **用 `createGain()` 创建音量控制节点，用 `gain.setTargetAtTime(值, 起始时间, 时间常数)` 塑造音量包络**（**0 秒快速升到满音量 → 0.1 秒开始缓慢降到 0**）。
> 4. **连接：`oscillator.connect(volumeControl)` → `volumeControl.connect(audioContext.destination)`。**

**最后一步 —— 启动与停止：**

```javascript
// Now start playing the sounds and let them run for 1.25 seconds.
let startTime = audioContext.currentTime;
let stopTime = startTime + 1.25;
oscillators.forEach(o => {
    o.start(startTime);
    o.stop(stopTime);
});
// If we want to create a sequence of sounds we can use event handlers
oscillators[0].addEventListener("ended", () => {
    // This event handler is invoked when the note stops playing
});
```

> [!tip] WebAudio 的时间模型
> **`audioContext.currentTime` 是"现在"；`o.start(t)` / `o.stop(t)` 接受绝对时间** ⇒ **用 `currentTime + 秒数` 来排程**。**`"ended"` 事件可用于串联声音序列。**

#### 15.10 Location, Navigation, and History（p527）

> [!abstract] `Location` 对象
> **`Window` 和 `Document` 对象的 `location` 属性都指向 `Location` 对象，它表示显示在窗口中的文档的当前 URL，并且也提供了一个用于把新文档加载到窗口中的 API。**
> **`Location` 对象非常像一个 `URL` 对象（§11.9），你可以用 `protocol`、`hostname`、`port` 和 `path` 这样的属性来访问当前文档 URL 的各个部分。`href` 属性以字符串形式返回整个 URL，`toString()` 方法也一样。**

> [!abstract] `hash` 与 `search`
> | 属性 | 含义 |
> |---|---|
> | **`hash`** | **返回 URL 的"片段标识符"部分（如果有）：一个井号（#）后跟一个元素 ID** |
> | **`search`** | **返回 URL 中以问号开头的那部分：通常是某种查询字符串。一般而言，URL 的这一部分被用来给 URL 参数化，并提供了一种在其中嵌入实参的方式。虽然这些实参通常是给运行在服务器上的脚本用的，但没有理由它们不能被用在启用了 JavaScript 的页面中** |

> [!warning] ★ `Location` 没有 `searchParams` —— 用 `URL` 转换
> **`URL` 对象有一个 `searchParams` 属性，它是 `search` 属性的已解析表示。`Location` 对象没有 `searchParams` 属性，但如果你想解析 `window.location.search`，你可以简单地从 `Location` 对象创建一个 `URL` 对象，然后使用该 URL 的 `searchParams`：**
> ```javascript
> let url = new URL(window.location);
> let query = url.searchParams.get("q");
> let numResults = parseInt(url.searchParams.get("n") || "10");
> ```
> **另外：除了你可以称为 `window.location` 或 `document.location` 的 `Location` 对象，以及我们前面用过的 `URL()` 构造器，浏览器还定义了一个 `document.URL` 属性。令人惊讶的是，这个属性的值不是一个 URL 对象，而只是一个字符串。该字符串保存当前文档的 URL。**

##### 15.10.1 Loading New Documents（p528）

> [!abstract] 五种导航方式
> **1. 直接给 `location` 赋字符串：**
> ```javascript
> window.location = "http://www.oreilly.com"; // Go buy some books!
> ```
> **你也可以给 `location` 赋相对 URL。它们相对于当前 URL 解析：**
> ```javascript
> document.location = "page2.html";           // Load the next page
> ```
> **2. 裸片段标识符是一种特殊的相对 URL，它不会导致浏览器加载新文档，而只是滚动，使 id 或 name 匹配该片段的文档元素在浏览器窗口顶部可见。作为一个特例，片段标识符 `#top` 让浏览器跳到文档开头（假定没有元素有 `id="top"` 属性）：**
> ```javascript
> location = "#top";                          // Jump to the top of the document
> ```
> **3. `Location` 对象的各个单独属性都是可写的，设置它们会改变 location URL 并且也会导致浏览器加载一个新文档（或者在 `hash` 属性的情况下，在当前文档内导航）：**
> ```javascript
> document.location.path = "pages/3.html"; // Load a new page
> document.location.hash = "TOC";          // Scroll to the table of contents
> location.search = "?page=" + (page+1);   // Reload with new query string
> ```
> **4. `assign()`：把新字符串传给 `Location` 对象的 `assign()` 方法也可以加载新页面。但这与把该字符串赋给 `location` 属性是一样的，所以它并不特别有意思。**
> **5. ★ `replace()` —— 更有用的那个：当你把一个字符串传给 `replace()` 时，它被解释为一个 URL 并导致浏览器加载一个新页面，就像 `assign()` 那样。区别是：`replace()` 在浏览器的历史中替换掉当前文档。**
> - **如果文档 A 中的一个脚本设置 `location` 属性或调用 `assign()` 来加载文档 B，然后用户点击"后退"按钮，浏览器会回到文档 A。**
> - **如果你改用 `replace()`，那么文档 A 会从浏览器的历史中被抹掉，而当用户点击"后退"按钮时，浏览器会返回到在文档 A 之前显示的那个文档。**
> ⇒ **当一个脚本无条件地加载一个新文档时，`replace()` 是比 `assign()` 更好的选择。否则，"后退"按钮会把浏览器带回到原始文档，而同一个脚本又会再次加载那个新文档。**
> ```javascript
> // If the browser does not support the JavaScript APIs we need,
> // redirect to a static page that does not use JavaScript.
> if (!isBrowserSupported()) location.replace("staticpage.html");
> ```
> **注意传给 `replace()` 的 URL 是相对 URL。相对 URL 相对于它们出现在其中的那个页面来解释，就像它们被用在超链接中时那样。**
> **6. 除了 `assign()` 和 `replace()` 方法，`Location` 对象还定义了 `reload()`，它只是让浏览器重新加载文档。**

##### 15.10.2 Browsing History（p529）

> [!abstract] `History` 对象
> **`Window` 对象的 `history` 属性指向该窗口的 `History` 对象。`History` 对象把一个窗口的浏览历史建模为一个由文档和文档状态组成的列表。`History` 对象的 `length` 属性指定浏览历史列表中的元素个数**，**但出于安全原因，脚本不允许访问被存储的 URL。**（**如果它们能，任何脚本都可以窥探你的浏览历史。**）

> [!abstract] 三个导航方法
> | 方法 | 行为 |
> |---|---|
> | **`back()`** | **像浏览器的"后退"按钮那样：让浏览器在其浏览历史中向后退一步** |
> | **`forward()`** | **像浏览器的"前进"按钮那样：向前一步** |
> | **`go(n)`** | **接受一个整数参数，可以在历史列表中向前（正参数）或向后（负参数）跳过任意数量的页面** |
>
> ```javascript
> history.go(-2);   // Go back 2, like clicking the Back button twice
> history.go(0);    // Another way to reload the current page
> ```
> ⚠️ **如果一个窗口包含子窗口（如 `<iframe>` 元素），子窗口的浏览历史会按时间顺序与主窗口的历史交织在一起。这意味着（例如）在主窗口上调用 `history.back()` 可能导致某个子窗口导航回到一个先前显示过的文档，而让主窗口保持在当前状态。**

> [!question] 为什么 SPA 必须自己做历史管理？
> **这里描述的 `History` 对象可以追溯到 web 的早期，那时文档是被动的，所有计算都在服务器上执行。今天，web 应用常常动态生成或加载内容，并在不真正加载新文档的情况下显示新的应用状态。**
> **像这样的应用，如果希望用户能够使用"后退"和"前进"按钮（或等价的手势）以一种直观的方式从一个应用状态导航到另一个，就必须执行它们自己的历史管理。有两种方法可以做到这一点，在下面两节中描述。**

##### 15.10.3 History Management with `hashchange` Events（p530）

> [!abstract] 用 `location.hash` + `"hashchange"` 的三个关键事实
> 1. **`location.hash` 属性设置 URL 的片段标识符，传统上被用于指定要滚动到的文档小节的 ID。但 `location.hash` 不必是一个元素 ID：你可以把它设为任何字符串。只要碰巧没有元素以那个字符串作为 ID，当你这样设置 hash 属性时浏览器就不会滚动。**
> 2. ★ **设置 `location.hash` 属性会更新显示在地址栏中的 URL，而且非常重要的是，会向浏览器的历史中添加一个条目。**
> 3. **每当文档的片段标识符改变时，浏览器会在 `Window` 对象上触发一个 `"hashchange"` 事件。**
>    - **如果你显式设置 `location.hash`，一个 `"hashchange"` 事件被触发。**
>    - **而且，正如我们提到的，对 `Location` 对象的这个改变会在浏览器的浏览历史中创建一个新条目。所以如果用户现在点击"后退"按钮，浏览器会返回到你设置 `location.hash` 之前的那个 URL。但这意味着片段标识符又变了，所以在这种情况下另一个 `"hashchange"` 事件被触发。**
>    ⇒ **这意味着：只要你能为你的应用的每个可能状态创建一个唯一的片段标识符，那么当用户在他们的浏览历史中前后移动时，`"hashchange"` 事件就会通知你。**

> [!abstract] 实施步骤
> 1. **你需要能够把"渲染你的应用的一'页'"所必需的状态信息编码进一个相对较短的、适合用作片段标识符的文本字符串。**
> 2. **你需要写一个函数把页面状态转换为字符串，以及另一个函数解析该字符串并重建它所表示的页面状态。**
> 3. **一旦你写好了那些函数，剩下的就简单了：定义一个 `window.onhashchange` 函数（或用 `addEventListener()` 注册一个 `"hashchange"` 监听器），它读取 `location.hash`，把该字符串转换为你的应用状态的一种表示，然后采取任何必要的动作来显示那个新应用状态。**
> 4. ★ **当用户以一种会让应用进入新状态的方式与你的应用交互时（例如通过点击一个链接），不要直接渲染新状态。相反，把期望的新状态编码为一个字符串，并把 `location.hash` 设为那个字符串。这将触发一个 `"hashchange"` 事件，而你对那个事件的处理器将显示新状态。**
>    **使用这种迂回的技术，可以确保新状态被插入到浏览历史中，从而使"后退"和"前进"按钮继续工作。**

##### 15.10.4 History Management with `pushState()`（p531）

> [!abstract] 更健壮的方案
> **第二种管理历史的技术稍微复杂一些，但比 `"hashchange"` 事件少一些 hack 的味道。这种更健壮的历史管理技术基于 `history.pushState()` 方法和 `"popstate"` 事件。**
> - **当一个 web 应用进入一个新状态时，它调用 `history.pushState()` 把一个表示该状态的对象添加到浏览器的历史中。**
> - **如果用户接着点击"后退"按钮，浏览器会用一个"那份已保存状态对象的副本"触发一个 `"popstate"` 事件，而该应用用那个对象来重建它先前的状态。**
> - **除了已保存的状态对象，应用还可以为每个状态保存一个 URL** —— **如果你希望用户能够为应用的内部状态加书签并分享链接，这很重要。**

> [!abstract] `pushState()` 的三个参数
> | 参数 | 含义 |
> |---|---|
> | **1. state 对象** | **一个包含"恢复文档当前状态所必需的全部状态信息"的对象。该对象使用 HTML 的结构化克隆算法保存，它比 `JSON.stringify()` 更通用，并且除了定型数组和 ArrayBuffer 之外，还能支持 `Map`、`Set` 和 `Date` 对象** |
> | **2. title 字符串** | **本意是该状态的标题字符串，但大多数浏览器不支持它，你应该只传一个空字符串** |
> | **3. 可选的 URL** | **该 URL 会立即显示在地址栏中，并且当用户通过"后退"和"前进"按钮返回到该状态时也会显示。相对 URL 相对于文档的当前 location 解析。把 URL 与每个状态关联，允许用户为你的应用的内部状态加书签** |
>
> ⚠️ **但记住：如果用户保存了一个书签、然后一天之后访问它，你不会得到关于那次访问的 `"popstate"` 事件：你将不得不通过解析 URL 来恢复你的应用状态。**

**The Structured Clone Algorithm（结构化克隆算法）**

> [!abstract] 为什么它比 JSON 强
> **`history.pushState()` 方法不使用 `JSON.stringify()`（§11.6）来序列化状态数据。相反，它（以及我们后面会学到的其他浏览器 API）使用了一种更健壮的序列化技术，称为结构化克隆算法，由 HTML 标准定义。**
>
> | 能力 | 结构化克隆 | JSON.stringify |
> |---|---|---|
> | **`Map`、`Set`、`Date`、`RegExp`、定型数组** | ✅ 支持 | ❌ |
> | **含循环引用的数据结构** | ✅ 支持 | ❌ |
> | **函数或类** | ❌ **不能序列化** | ❌ |
> | **克隆对象时的原型对象、getter 和 setter、不可枚举属性** | ❌ **不复制** | ❌ |
> | **宿主环境定义的类型（如 document Element 对象）** | ❌ **不能复制** | ❌ |
>
> ⚠️ **这意味着你传给 `history.pushState()` 的状态对象不必局限于 `JSON.stringify()` 支持的对象、数组和原始值。但注意：如果你传一个你自己定义的类的实例，那个实例会被序列化为一个普通的 JavaScript 对象，并且会丢失它的原型。**
>
> **除了 `pushState()` 方法，`History` 对象还定义了 `replaceState()`，它接受相同的参数，但替换当前的历史状态，而不是向浏览历史添加一个新状态。** ⇒ **当一个使用 `pushState()` 的应用首次被加载时，调用 `replaceState()` 来为应用的这个初始状态定义一个状态对象，通常是个好主意。**
> **当用户使用"后退"或"前进"按钮导航到已保存的历史状态时，浏览器会在 `Window` 对象上触发一个 `"popstate"` 事件。与该事件关联的事件对象有一个名为 `state` 的属性，它包含你传给 `pushState()` 的状态对象的一个副本（另一次结构化克隆）。**

**Example 15-9：猜数字游戏（图 15-15），用 `pushState()` 保存历史**

```html
<html><head><title>I'm thinking of a number...</title>
<style>
body { height: 250px; display: flex; flex-direction: column;
       align-items: center; justify-content: space-evenly; }
#heading { font: bold 36px sans-serif; margin: 0; }
#container { border: solid black 1px; height: 1em; width: 80%; }
#range { background-color: green; margin-left: 0%; height: 1em; width: 100%; }
#input { display: block; font-size: 24px; width: 60%; padding: 5px; }
#playagain { font-size: 24px; padding: 10px; border-radius: 5px; }
</style>
</head>
<body>
<h1 id="heading">I'm thinking of a number...</h1>
<!-- A visual representation of the numbers that have not been ruled out -->
<div id="container"><div id="range"></div></div>
<!-- Where the user enters their guess -->
<input id="input" type="text">
<!-- A button that reloads with no search string. Hidden until game ends. -->
<button id="playagain" hidden onclick="location.search='';">Play Again</button>
<script>
/**
 * An instance of this GameState class represents the internal state of
 * our number guessing game. The class defines static factory methods for
 * initializing the game state from different sources, a method for
 * updating the state based on a new guess, and a method for modifying the
 * document based on the current state.
 */
class GameState {
    // This is a factory function to create a new game
    static newGame() {
        let s = new GameState();
        s.secret = s.randomInt(0, 100);  // An integer: 0 < n < 100
        s.low = 0;                       // Guesses must be greater than this
        s.high = 100;                    // Guesses must be less than this
        s.numGuesses = 0;                // How many guesses have been made
        s.guess = null;                  // What the last guess was
        return s;
    }
    // When we save the state of the game with history.pushState(), it is just
    // a plain JavaScript object that gets saved, not an instance of GameState.
    // So this factory function re-creates a GameState object based on the
    // plain object that we get from a popstate event.
    static fromStateObject(stateObject) {
        let s = new GameState();
        for(let key of Object.keys(stateObject)) {
            s[key] = stateObject[key];
        }
        return s;
    }
    // In order to enable bookmarking, we need to be able to encode the
    // state of any game as a URL. This is easy to do with URLSearchParams.
    toURL() {
        let url = new URL(window.location);
        url.searchParams.set("l", this.low);
        url.searchParams.set("h", this.high);
        url.searchParams.set("n", this.numGuesses);
        url.searchParams.set("g", this.guess);
        // Note that we can't encode the secret number in the url or it
        // will give away the secret. If the user bookmarks the page with
        // these parameters and then returns to it, we will simply pick a
        // new random number between low and high.
        return url.href;
    }
    // This is a factory function that creates a new GameState object and
    // initializes it from the specified URL. If the URL does not contain the
    // expected parameters or if they are malformed it just returns null.
    static fromURL(url) {
        let s = new GameState();
        let params = new URL(url).searchParams;
        s.low = parseInt(params.get("l"));
        s.high = parseInt(params.get("h"));
        s.numGuesses = parseInt(params.get("n"));
        s.guess = parseInt(params.get("g"));
        // If the URL is missing any of the parameters we need or if
        // they did not parse as integers, then return null;
        if (isNaN(s.low) || isNaN(s.high) ||
            isNaN(s.numGuesses) || isNaN(s.guess)) {
            return null;
        }
        // Pick a new secret number in the right range each time we
        // restore a game from a URL.
        s.secret = s.randomInt(s.low, s.high);
        return s;
    }
    // Return an integer n, min < n < max
    randomInt(min, max) {
        return min + Math.ceil(Math.random() * (max - min - 1));
    }
    // Modify the document to display the current state of the game.
    render() {
        let heading = document.querySelector("#heading"); // The <h1> at the top
        let range = document.querySelector("#range");     // Display guess range
        let input = document.querySelector("#input");     // Guess input field
        let playagain = document.querySelector("#playagain");
        // Update the document heading and title
        heading.textContent = document.title =
            `I'm thinking of a number between ${this.low} and ${this.high}.`;
        // Update the visual range of numbers
        range.style.marginLeft = `${this.low}%`;
        range.style.width = `${(this.high-this.low)}%`;
        // Make sure the input field is empty and focused.
        input.value = "";
        input.focus();
        // Display feedback based on the user's last guess. The input
        // placeholder will show because we made the input field empty.
        if (this.guess === null) {
            input.placeholder = "Type your guess and hit Enter";
        } else if (this.guess < this.secret) {
            input.placeholder = `${this.guess} is too low. Guess again`;
        } else if (this.guess > this.secret) {
            input.placeholder = `${this.guess} is too high. Guess again`;
        } else {
            input.placeholder = document.title = `${this.guess} is correct!`;
            heading.textContent = `You win in ${this.numGuesses} guesses!`;
            playagain.hidden = false;
        }
    }
    // Update the state of the game based on what the user guessed.
    // Returns true if the state was updated, and false otherwise.
    updateForGuess(guess) {
        // If it is a number and is in the right range
        if ((guess > this.low) && (guess < this.high)) {
            // Update state object based on this guess
            if (guess < this.secret) this.low = guess;
            else if (guess > this.secret) this.high = guess;
            this.guess = guess;
            this.numGuesses++;
            return true;
        }
        else { // An invalid guess: notify user but don't update state
            alert(`Please enter a number greater than ${
                   this.low} and less than ${this.high}`);
            return false;
        }
    }
}
// With the GameState class defined, making the game work is just a matter
// of initializing, updating, saving and rendering the state object at
// the appropriate times.
// When we are first loaded, we try get the state of the game from the URL
// and if that fails we instead begin a new game. So if the user bookmarks a
// game that game can be restored from the URL. But if we load a page with
// no query parameters we'll just get a new game.
let gamestate = GameState.fromURL(window.location) || GameState.newGame();
// Save this initial state of the game into the browser history, but use
// replaceState instead of pushState() for this initial page
history.replaceState(gamestate, "", gamestate.toURL());
// Display this initial state
gamestate.render();
// When the user guesses, update the state of the game based on their guess
// then save the new state to browser history and render the new state
document.querySelector("#input").onchange = (event) => {
    if (gamestate.updateForGuess(parseInt(event.target.value))) {
        history.pushState(gamestate, "", gamestate.toURL());
    }
    gamestate.render();
};
// If the user goes back or forward in history, we'll get a popstate event
// on the window object with a copy of the state object we saved with
// pushState. When that happens, render the new state.
window.onpopstate = (event) => {
    gamestate = GameState.fromStateObject(event.state); // Restore the state
    gamestate.render();                                 // and display it
};
</script>
</body></html>
```

> [!abstract] Example 15-9 的 6 个设计要点
> 1. **`GameState.fromURL(window.location) || GameState.newGame()`** —— **优先从 URL 恢复（支持书签），否则新开一局。**
> 2. ★ **`history.replaceState(...)` 用于初始状态，之后每次猜测用 `history.pushState(...)`** —— 这是标准套路。
> 3. **秘密数字 `secret` 不能写进 URL**（会泄露）⇒ **从 URL 恢复时重新随机一个处于 `[low, high]` 之间的数。**
> 4. **`static fromStateObject(stateObject)`** —— **因为 `pushState` 保存的是普通对象（结构化克隆丢失原型），`popstate` 拿回来的不是 `GameState` 实例**，所以需要一个工厂函数把普通对象的键拷回新实例。⇒ **这是 §15.10.4 "结构化克隆不复制原型"规则的直接后果。**
> 5. **渲染与状态分离**：**`updateForGuess()` 只改状态；`render()` 只改文档。**
> 6. **`playagain` 按钮用 `onclick="location.search='';"`** —— 通过清空查询串来重开一局（会重新加载页面）。

> [!info] 建议复习原书图表：第 532 页 - 图 15-15（猜数字游戏）
> 核心结论：**`pushState` + `popstate` + URL 编码状态 = SPA 可后退、可加书签的历史管理方案**。

#### 15.11 Networking（p536）

> [!note] **每当你加载一个网页时，浏览器都会发出网络请求 —— 使用 HTTP 和 HTTPS 协议 —— 请求一个 HTML 文件以及该文件所依赖的图片、字体、脚本和样式表。但除了能够响应用户动作发出网络请求，web 浏览器也暴露了用于网络操作的 JavaScript API。**

> [!abstract] 三个网络 API
> | API | 说明 |
> |---|---|
> | **`fetch()`** | **定义了一个基于 [[Promise]] 的 API，用于发出 HTTP 和 HTTPS 请求。`fetch()` API 让基本的 GET 请求变得简单，但它有一套全面的特性集，也支持几乎任何可能的 HTTP 用例** |
> | **Server-Sent Events（SSE）** | **一个方便的、基于事件的接口，对应 HTTP "长轮询（long polling）"技术：web 服务器保持网络连接打开，以便它可以在任何时候向客户端发送数据** |
> | **WebSockets** | **一个不是 HTTP、但被设计为能与 HTTP 互操作的网络协议。它定义了一个异步的消息传递 API，客户端和服务器可以以一种类似于 TCP 网络套接字的方式互相收发消息** |

##### 15.11.1 `fetch()`（p536）

> [!abstract] 三步走
> **对于基本的 HTTP 请求，使用 `fetch()` 是一个三步过程：**
> 1. **调用 `fetch()`，传入你想要获取其内容的 URL。**
> 2. **获取第 1 步在 HTTP 响应开始到达时异步返回的 response 对象，并调用该 response 对象的一个方法来请求响应体（body）。**
> 3. **获取第 2 步异步返回的 body 对象，并按你想要的方式处理它。**
>
> **`fetch()` API 完全基于 Promise，这里有两个异步步骤，所以在使用 `fetch()` 时你通常预期有两个 `then()` 调用或两个 `await` 表达式。**（**如果你忘了那些是什么，在继续本节之前你可能想重读第 13 章。**）

```javascript
fetch("/api/users/current")            // Make an HTTP (or HTTPS) GET request
    .then(response => response.json()) // Parse its body as a JSON object
    .then(currentUser => {             // Then process that parsed object
        displayUserInfo(currentUser);
    });
```

```javascript
async function isServiceReady() {
    let response = await fetch("/api/service/status");
    let body = await response.text();
    return body === "ready";
}
```

> [!tip] 原书断言
> **如果你理解了这两个代码示例，那么你就知道了使用 `fetch()` API 所需的 80%。**

**Goodbye XMLHttpRequest**

> [!warning] 明确弃用
> **`fetch()` API 取代了巴洛克式、且名字具有误导性的 XMLHttpRequest API（它与 XML 毫无关系）。你可能仍会在既有代码中看到 XHR（它常被这样缩写），但今天没有理由在新代码中使用它，本章也不记录它。**
> **不过本书中有一个 XMLHttpRequest 的例子，如果你想看一个老式 JavaScript 网络编程的例子，可以参考 §13.1.3。**

**HTTP status codes, response headers, and network errors（状态码、响应头与网络错误）**

```javascript
fetch("/api/users/current")   // Make an HTTP (or HTTPS) GET request.
    .then(response => {       // When we get a response, first check it
        if (response.ok &&    // for a success code and the expected type.
            response.headers.get("Content-Type") === "application/json") {
            return response.json(); // Return a Promise for the body.
        } else {
            throw new Error(        // Or throw an error.
                `Unexpected response status ${response.status} or content type`
            );
        }
    })
    .then(currentUser => {    // When the response.json() Promise resolves
        displayUserInfo(currentUser); // do something with the parsed body.
    })
    .catch(error => {         // Or if anything went wrong, just log the error.
        // If the user's browser is offline, fetch() itself will reject.
        // If the server returns a bad response then we throw an error above.
        console.log("Error while fetching current user:", error);
    });
```

> [!abstract] `Response` 对象要点
> | 属性 | 含义 |
> |---|---|
> | **`status`** | **HTTP 状态码，如成功请求为 200、"Not Found" 响应为 404** |
> | **`statusText`** | **伴随数字状态码的标准英文文本** |
> | **`ok`** | ★ **方便地：如果 `status` 是 200 或 200 到 299 之间的任何代码，则为 `true`；任何其他代码为 `false`** |
> | **`headers`** | **一个 `Headers` 对象。用其 `has()` 方法测试某个头是否存在，或用其 `get()` 方法获取某个头的值。HTTP 头名不区分大小写，所以你可以给这些函数传小写或混合大小写的头名。`Headers` 对象也是可迭代的** |
>
> ```javascript
> fetch(url).then(response => {
>     for(let [name,value] of response.headers) {
>         console.log(`${name}: ${value}`);
>     }
> });
> ```

> [!warning] ★ `fetch()` 何时 resolve、何时 reject（高频考点）
> - **`fetch()` 在服务器的响应开始到达时、即 HTTP 状态和响应头可用时 resolve 它的 Promise，但通常在完整响应体到达之前。即使响应体还不可用，你也可以在 fetch 过程的第二步中检查这些头。**
> - **如果一个 web 服务器响应了你的 `fetch()` 请求，那么返回的 Promise 将用一个 `Response` 对象被兑现（fulfilled），即使服务器的响应是一个 404 Not Found 错误或 500 Internal Server Error。**
> - **`fetch()` 只有在它根本无法联系到 web 服务器时才 reject 它返回的 Promise。** **这可能发生在用户的计算机离线、服务器无响应、或 URL 指定了一个不存在的主机名时。**
> - ⇒ **因为任何网络请求上都可能发生这些事情，所以任何时候你发起 `fetch()` 调用，包含一个 `.catch()` 子句总是一个好主意。**

**Setting request parameters（设置请求参数）**

```javascript
async function search(term) {
    let url = new URL("/api/search");
    url.searchParams.set("q", term);
    let response = await fetch(url);
    if (!response.ok) throw new Error(response.statusText);
    let resultsArray = await response.json();
    return resultsArray;
}
```

> [!note] **有时你想在发出请求时随 URL 一起传递额外参数。这可以通过在 URL 末尾的 `?` 之后添加名/值对来完成。`URL` 和 `URLSearchParams` 类（§11.9 中讲过）让以这种形式构造 URL 变得容易，而 `fetch()` 函数接受 `URL` 对象作为其第一个参数。**

**Setting request headers（设置请求头）**

```javascript
let authHeaders = new Headers();
// Don't use Basic auth unless it is over an HTTPS connection.
authHeaders.set("Authorization",
                `Basic ${btoa(`${username}:${password}`)}`);
fetch("/api/users/", { headers: authHeaders })
    .then(response => response.json())             // Error handling omitted...
    .then(usersList => displayAllUsers(usersList));
```

> [!abstract] 两参数版 `fetch()` 与 `Request()` 构造器
> **有时你需要在你的 `fetch()` 请求中设置头。例如，如果你在发出需要凭据的 web API 请求，那么你可能需要包含一个含有那些凭据的 `Authorization` 头。为此，你可以使用两个参数的 `fetch()` 版本。和之前一样，第一个参数是一个指定要获取的 URL 的字符串或 `URL` 对象。第二个参数是一个可以提供额外选项（包括请求头）的对象。**
> **在 `fetch()` 的第二个参数中还可以指定许多其他选项，我们后面会再见到它。**
> **一个"传两个参数给 `fetch()`"的替代方案是：把同样的两个参数传给 `Request()` 构造器，然后把得到的 `Request` 对象传给 `fetch()`：**
> ```javascript
> let request = new Request(url, { headers });
> fetch(request).then(response => ...);
> ```

**Parsing response bodies（解析响应体）**

> [!note] **在我们演示的三步 `fetch()` 过程中，第二步以调用 `Response` 对象的 `json()` 或 `text()` 方法并返回那些方法返回的 Promise 对象结束。然后，第三步在该 Promise 用"解析为 JSON 对象、或只是解析为文本字符串的响应体"兑现时开始。**
> **这两个大概是最常见的场景，但它们不是获取 web 服务器响应体的唯一方式。除了 `json()` 和 `text()`，`Response` 对象还有这些方法：**
> - **`arrayBuffer()`** ——

- **`arrayBuffer()`** —— **该方法返回一个兑现为 `ArrayBuffer` 的 Promise。当响应包含二进制数据时这很有用。你可以用该 `ArrayBuffer` 创建一个定型数组（§11.2）或一个 `DataView` 对象（§11.2.5），从中读取二进制数据。**
- **`blob()`** —— **该方法返回一个兑现为 `Blob` 对象的 Promise。Blob 在本书中没有详细覆盖，但这个名字代表 "Binary Large Object（二进制大对象）"，当你预期有大量的二进制数据时它们很有用。如果你把响应体作为 `Blob` 请求，浏览器实现可能会把响应数据流式写入一个临时文件，然后返回一个表示该临时文件的 `Blob` 对象。因此，`Blob` 对象不像 `ArrayBuffer` 那样允许对响应体进行随机访问。** **一旦你有了一个 `Blob`，你可以用 `URL.createObjectURL()` 创建一个指向它的 URL，或者用基于事件的 `FileReader` API 异步地把该 Blob 的内容作为字符串或 `ArrayBuffer` 获取。**（**在撰写本文时，一些浏览器还定义了基于 Promise 的 `text()` 和 `arrayBuffer()` 方法，提供了获取 Blob 内容的更直接的途径。**）
- **`formData()`** —— **该方法返回一个兑现为 `FormData` 对象的 Promise。如果你预期 `Response` 的响应体是以 "multipart/form-data" 格式编码的，你应该使用这个方法。这种格式在发给服务器的 POST 请求中很常见，但在服务器响应中不常见，所以这个方法不常被使用。**

**Streaming response bodies（流式读取响应体）**

> [!abstract] 为什么要流式？
> **除了那五个异步地把某种形式的"完整响应体"返回给你的响应方法之外，还有一个流式读取响应体的选项** —— **如果随着响应体的块（chunks）通过网络到达时，你有什么处理可以对它们做，这很有用。但如果你想要显示一个进度条，让用户能看到下载的进度，流式读取响应体也很有用。**

> [!abstract] `ReadableStream` 与 `getReader()`
> - **一个 `Response` 对象的 `body` 属性是一个 `ReadableStream` 对象。**
> - **如果你已经调用过一个读取、解析并返回响应体的方法（如 `text()` 或 `json()`），那么 `bodyUsed` 将为 `true`，表示响应体流已经被读过了。**
> - **如果 `bodyUsed` 是 `false`，那么这个流还没有被读过。在这种情况下，你可以在 `response.body` 上调用 `getReader()` 获得一个流读取器对象，然后用该读取器对象的 `read()` 方法异步地从流中读取文本的块。**
> - **`read()` 方法返回一个兑现为带有 `done` 和 `value` 属性的对象的 Promise。`done` 在整个响应体已被读取、或流已被关闭时为 `true`。而 `value` 要么是下一个块（作为一个 `Uint8Array`），要么在没有更多块时为 `undefined`。**
> ⚠️ **这个流式 API 如果你使用 async 和 await 就相对简单，但如果你试图用裸 Promise 使用它就出人意料地复杂。**

```javascript
fetch('big.json')
    .then(response => streamBody(response, updateProgress))
    .then(bodyText => JSON.parse(bodyText))
    .then(handleBigJSONObject);
```

**Example 15-10：流式读取 `fetch()` 请求的响应体**

```javascript
/**
 * An asynchronous function for streaming the body of a Response object
 * obtained from a fetch() request. Pass the Response object as the first
 * argument followed by two optional callbacks.
 *
 * If you specify a function as the second argument, that reportProgress
 * callback will be called once for each chunk that is received. The first
 * argument passed is the total number of bytes received so far. The second
 * argument is a number between 0 and 1 specifying how complete the download
 * is. If the Response object has no "Content-Length" header, however, then
 * this second argument will always be NaN.
 *
 * If you want to process the data in chunks as they arrive, specify a
 * function as the third argument. The chunks will be passed, as Uint8Array
 * objects, to this processChunk callback.
 *
 * streamBody() returns a Promise that resolves to a string. If a processChunk
 * callback was supplied then this string is the concatenation of the values
 * returned by that callback. Otherwise the string is the concatenation of
 * the chunk values converted to UTF-8 strings.
 */
async function streamBody(response, reportProgress, processChunk) {
    // How many bytes are we expecting, or NaN if no header
    let expectedBytes = parseInt(response.headers.get("Content-Length"));
    let bytesRead = 0;                       // How many bytes received so far
    let reader = response.body.getReader();  // Read bytes with this function
    let decoder = new TextDecoder("utf-8");  // For converting bytes to text
    let body = "";                           // Text read so far
    while(true) {                                 // Loop until we exit below
        let {done, value} = await reader.read();  // Read a chunk
        if (value) {                              // If we got a byte array:
            if (processChunk) {                   // Process the bytes if
                let processed = processChunk(value);  // a callback was passed.
                if (processed) {
                    body += processed;
                }
            } else {                              // Otherwise, convert bytes
                body += decoder.decode(value, {stream: true}); // to text.
            }
            if (reportProgress) {                 // If a progress callback was
                bytesRead += value.length;        // passed, then call it
                reportProgress(bytesRead, bytesRead / expectedBytes);
            }
        }
        if (done) {                               // If this is the last chunk,
            break;                                // exit the loop
        }
    }
    return body;   // Return the body text we accumulated
}
```

> [!note] 原书的前瞻提示
> **这个流式 API 在撰写本文时是新的，预计会演进。特别是：有计划让 `ReadableStream` 对象成为异步可迭代的，以便它们可以与 `for/await` 循环（§13.4.1）一起使用。**
> ⇒ **这与第 13 章的 [[异步迭代]] 主线直接衔接。**

**Specifying the request method and request body（指定请求方法与请求体）**

```javascript
fetch(url, { method: "POST" }).then(r => r.json()).then(handleResponse);
```

> [!abstract] 规则
> - **在到目前为止展示的每个 `fetch()` 例子中，我们发出的是一个 HTTP（或 HTTPS）GET 请求。如果你想使用一个不同的请求方法（如 POST、PUT 或 DELETE），只需使用两参数的 `fetch()` 版本，传一个带有 `method` 参数的 Options 对象。**
> - **POST 和 PUT 请求通常有一个包含要发送给服务器的数据的请求体。只要 `method` 属性没有被设为 `"GET"` 或 `"HEAD"`（它们不支持请求体），你就可以通过设置 Options 对象的 `body` 属性来指定请求体：**
> ```javascript
> fetch(url, {
>     method: "POST",
>     body: "hello world"
> })
> ```
> - **当你指定一个请求体时，浏览器会自动给请求添加一个适当的 "Content-Length" 头。当请求体是一个字符串时（如上例），浏览器把 "Content-Type" 头默认为 `"text/plain;charset=UTF-8"`。如果你指定了一个更具体类型的字符串请求体，如 `"text/html"` 或 `"application/json"`，你可能需要覆盖这个默认值：**
> ```javascript
> fetch(url, {
>     method: "POST",
>     headers: new Headers({"Content-Type": "application/json"}),
>     body: JSON.stringify(requestBody)
> })
> ```
> - **`fetch()` options 对象的 `body` 属性不必是字符串。如果你在一个定型数组、一个 `DataView` 对象或一个 `ArrayBuffer` 中有二进制数据，你可以把 `body` 属性设为那个值，并指定一个适当的 "Content-Type" 头。如果你以 `Blob` 形式有二进制数据，你可以简单地把 `body` 设为该 Blob。Blob 有一个指定其内容类型的 `type` 属性，且该属性的值被用作 "Content-Type" 头的默认值。**

> [!abstract] POST 传名/值参数的两种方式（而不是编码进 URL 查询部分）
> | 方式 | 请求体格式 | Content-Type |
> |---|---|---|
> | **`URLSearchParams`（§11.9）** | **把该对象作为 `body` 属性的值 ⇒ body 被设为一个"看起来像 URL 查询部分"的字符串** | **`application/x-www-form-urlencoded;charset=UTF-8`** |
> | **`FormData`** | **body 使用更冗长的 multipart 编码** | **`multipart/form-data; boundary=…`（带一个与 body 匹配的唯一 boundary 字符串）** |
>
> ★ **当你想上传的值很长，或者是可能各自有自己 "Content-Type" 的 `File` 或 `Blob` 对象时，使用 `FormData` 对象特别有用。**
> **`FormData` 对象可以通过把一个 `<form>` 元素传给 `FormData()` 构造器来创建并用值初始化。但你也可以不带参数调用 `FormData()` 构造器，并用 `set()` 和 `append()` 方法初始化它所表示的名/值对，来创建 "multipart/form-data" 请求体。**

**File upload with `fetch()`（用 `fetch()` 上传文件）**

> [!note] **把文件从用户的计算机上传到 web 服务器是一项常见任务，可以用一个 `FormData` 对象作为请求体来完成。**
> **获得一个 `File` 对象的常见方式是在你的网页上显示一个 `<input type="file">` 元素，并在该元素上监听 `"change"` 事件。当一个 `"change"` 事件发生时，该 input 元素的 `files` 数组应当至少包含一个 `File` 对象。`File` 对象也可以通过 HTML 拖放 API 获得**（**该 API 本书不覆盖，但你可以从传给 `"drop"` 事件监听器的事件对象的 `dataTransfer.files` 数组获取文件**）。
> ★ **还要记住：`File` 对象是 `Blob` 的一种，有时上传 `Blob` 也很有用。**

```javascript
// The canvas.toBlob() function is callback-based.
// This is a Promise-based wrapper for it.
async function getCanvasBlob(canvas) {
    return new Promise((resolve, reject) => {
        canvas.toBlob(resolve);
    });
}
// Here is how we upload a PNG file from a canvas
async function uploadCanvasImage(canvas) {
    let pngblob = await getCanvasBlob(canvas);
    let formdata = new FormData();
    formdata.set("canvasimage", pngblob);
    let response = await fetch("/upload", { method: "POST", body: formdata });
    let body = await response.json();
}
```

> [!tip] 这是"回调 → Promise"包装的标准范式
> **`canvas.toBlob(resolve)` 是回调式 API；用 `new Promise((resolve, reject) => { ... })` 包一层就变成 `await` 可用** ⇒ **与 §13.2 "Making Promises" 的做法完全一致。**

**Cross-origin requests（跨源请求）**

> [!abstract] CORS 与 `fetch()`
> - **最常见的情况是：web 应用用 `fetch()` 从它们自己的 web 服务器请求数据。像这样的请求被称为同源请求（same-origin requests），因为传给 `fetch()` 的 URL 与包含"正在发出该请求的脚本"的文档具有相同的源（协议 + 主机名 + 端口）。**
> - **出于安全原因，web 浏览器一般不允许跨源网络请求（尽管对图像和脚本有例外）。**
> - **但跨源资源共享（CORS，见 §15.1.8）使安全的跨源请求成为可能。当 `fetch()` 被用于一个跨源 URL 时，浏览器会给请求添加一个 "Origin" 头（并且不允许通过 `headers` 属性覆盖它），以通知 web 服务器该请求来自一个具有不同源的文档。**
> - **如果服务器用一个适当的 "Access-Control-Allow-Origin" 头响应请求，那么请求就继续进行。否则，如果服务器没有显式允许该请求，那么 `fetch()` 返回的 Promise 被 reject。**

**Aborting a request（中止请求）**

> [!abstract] `AbortController` / `AbortSignal`
> **有时你可能想要中止一个你已经发出的 `fetch()` 请求，也许是因为用户点击了一个取消按钮，或者请求耗时太久。fetch API 允许使用 `AbortController` 和 `AbortSignal` 类中止请求。**（**这些类定义了一个通用的中止机制，也适合被其他 API 使用。**）
>
> **步骤：**
> 1. **如果你想有中止 `fetch()` 请求的选项，那么在开始请求之前创建一个 `AbortController` 对象。**
> 2. **该控制器对象的 `signal` 属性是一个 `AbortSignal` 对象。把这个 signal 对象作为你传给 `fetch()` 的 options 对象的 `signal` 属性的值。**
> 3. **做完这些之后，你可以调用该控制器对象的 `abort()` 方法来中止请求，这将导致与该 fetch 请求相关的任何 Promise 对象以一个异常被 reject。**

```javascript
// This function is like fetch(), but it adds support for a timeout
// property in the options object and aborts the fetch if it is not complete
// within the number of milliseconds specified by that property.
function fetchWithTimeout(url, options={}) {
    if (options.timeout) {  // If the timeout property exists and is nonzero
        let controller = new AbortController();  // Create a controller
        options.signal = controller.signal;      // Set the signal property
        // Start a timer that will send the abort signal after the specified
        // number of milliseconds have passed. Note that we never cancel
        // this timer. Calling abort() after the fetch is complete has
        // no effect.
        setTimeout(() => { controller.abort(); }, options.timeout);
    }
    // Now just perform a normal fetch
    return fetch(url, options);
}
```

**Miscellaneous request options（其他请求选项）**

> [!abstract] `cache` 的五个合法值
> **用这个属性覆盖浏览器的默认缓存行为。HTTP 缓存是一个超出本书范围的复杂话题，但如果你知道它如何工作的一些内容，你可以使用 `cache` 的以下合法值：**
>
> | 值 | 行为 |
> |---|---|
> | **`"default"`** | **默认缓存行为。缓存中的新鲜响应直接从缓存提供，陈旧（stale）响应在提供之前被重新验证（revalidated）** |
> | **`"no-store"`** | **让浏览器忽略它的缓存。发出请求时不检查缓存是否有匹配，响应到达时也不更新缓存** |
> | **`"reload"`** | **告诉浏览器总是发出一个正常的网络请求，忽略缓存。但当响应到达时，它被存入缓存** |
> | **`"no-cache"`** | ★ **这个（名字有误导性的）值告诉浏览器不从缓存提供新鲜值。新鲜或陈旧的缓存值在返回之前都被重新验证** |
> | **`"force-cache"`** | **告诉浏览器即使响应是陈旧的也从缓存提供** |
>
> **`redirect` 的三个合法值：**
>
> | 值 | 行为 |
> |---|---|
> | **`"follow"`** | **默认值，让浏览器自动跟随重定向。如果你使用这个默认值，你用 `fetch()` 得到的 `Response` 对象永远不应有 300 到 399 范围内的状态** |
> | **`"error"`** | **让 `fetch()` 在服务器返回重定向响应时 reject 它返回的 Promise** |
> | **`"manual"`** | **意味着你想手动处理重定向响应，`fetch()` 返回的 Promise 可能兑现为一个状态在 300 到 399 范围内的 `Response` 对象。在这种情况下，你将不得不使用该 `Response` 的 "Location" 头来手动跟随重定向** |
>
> **`referrer`：**
> **你可以把这个属性设为一个包含相对 URL 的字符串，以指定 HTTP "Referer" 头的值**（**该头在历史上被错拼为三个 R 而不是四个**）。**如果你把这个属性设为空字符串，那么 "Referer" 头将从请求中被省略。**

##### 15.11.2 Server-Sent Events（p547）

> [!abstract] 问题与思路
> **构建 web 所依赖的 HTTP 协议的一个基本特性是：客户端发起请求，服务器响应那些请求。但一些 web 应用发现，让它们的服务器在事件发生时给它们发送通知是有用的。**
> **这对 HTTP 来说并不自然，但被设计出来的技术是：客户端向服务器发出一个请求，然后客户端和服务器都不关闭连接。当服务器有什么要告诉客户端时，它把数据写入该连接但保持它打开。**
> **效果就像是：客户端发出一个网络请求，而服务器以一种缓慢且突发的方式响应，在活动爆发之间有显著的停顿。像这样的网络连接通常不会永远保持打开，但如果客户端检测到连接已关闭，它可以简单地再发一个请求来重新打开连接。**

> [!note] **这种让服务器向客户端发送消息的技术出人意料地有效**（**尽管它在服务器端可能代价高昂，因为服务器必须维护到其所有客户端的活跃连接**）。**因为它是一个有用的编程模式，客户端 JavaScript 用 `EventSource` API 支持它。**

```javascript
let ticker = new EventSource("stockprices.php");
ticker.addEventListener("bid", (event) => {
    displayNewBid(event.data);
}
```

> [!abstract] `EventSource` 要点
> - **要创建这种到 web 服务器的长生命周期请求连接，只需把一个 URL 传给 `EventSource()` 构造器。当服务器把（格式正确的）数据写入该连接时，`EventSource` 对象把那些数据翻译成你可以监听的事件。**
> - **与一个 message 事件关联的事件对象有一个 `data` 属性，保存服务器作为该事件的有效载荷发送的任何字符串。该事件对象也像所有事件对象一样有一个 `type` 属性，指定事件的名字。**
> - ⚠️ **服务器决定所生成事件的类型。如果服务器在它写入的数据中省略了事件名，那么事件类型默认为 `"message"`。**
> - **`Server-Sent Event` 协议是简单的：客户端发起一个到服务器的连接（当它创建 `EventSource` 对象时），服务器保持这个连接打开。当一个事件发生时，服务器把文本行写入该连接。**
>
> **一个在线路上传输的事件（如果省略注释）可能看起来像这样：**
> ```
> event: bid  // sets the type of the event object
> data: GOOG  // sets the data property
> data: 999   // appends a newline and more data
>             // a blank line marks the end of the event
> ```
> **该协议还有一些额外的细节，允许事件被赋予 ID，并允许重新连接的客户端告诉服务器它收到的最后一个事件的 ID 是什么，以便服务器可以重发它错过的任何事件。但这些细节在客户端是不可见的，本书不讨论。**

**Example 15-11：用 `EventSource` 写一个简单的聊天客户端**

```html
<html>
<head><title>SSE Chat</title></head>
<body>
<!-- The chat UI is just a single text input field -->
<!-- New chat messages will be inserted before this input field -->
<input id="input" style="width:100%; padding:10px; border:solid black 2px"/>
<script>
// Take care of some UI details
let nick = prompt("Enter your nickname");     // Get user's nickname
let input = document.getElementById("input"); // Find the input field
input.focus();                                // Set keyboard focus
// Register for notification of new messages using EventSource
let chat = new EventSource("/chat");
chat.addEventListener("chat", event => {  // When a chat message arrives
    let div = document.createElement("div");  // Create a <div>
    div.append(event.data);                   // Add text from the message
    input.before(div);                        // And add div before input
    input.scrollIntoView();                   // Ensure input elt is visible
});
// Post the user's messages to the server using fetch
input.addEventListener("change", ()=>{  // When the user strikes return
    fetch("/chat", {                    // Start an HTTP request to this url.
        method: "POST",                 // Make it a POST request with body
        body: nick + ": " + input.value // set to the user's nick and input.
    })
    .catch(e => console.error);         // Ignore response, but log any errors.
    input.value = "";                   // Clear the input
});
</script>
</body>
</html>
```

**Example 15-12：SSE 聊天服务器（Node）**

```javascript
// This is server-side JavaScript, intended to be run with NodeJS.
// It implements a very simple, completely anonymous chat room.
// POST new messages to /chat, or GET a text/event-stream of messages
// from the same URL. Making a GET request to / returns a simple HTML file
// that contains the client-side chat UI.
const http = require("http");
const fs = require("fs");
const url = require("url");
// The HTML file for the chat client. Used below.
const clientHTML = fs.readFileSync("chatClient.html");
// An array of ServerResponse objects that we're going to send events to
let clients = [];
// Create a new server, and listen on port 8080.
// Connect to http://localhost:8080/ to use it.
let server = new http.Server();
server.listen(8080);
// When the server gets a new request, run this function
server.on("request", (request, response) => {
    // Parse the requested URL
    let pathname = url.parse(request.url).pathname;
    // If the request was for "/", send the client-side chat UI.
    if (pathname === "/") {  // A request for the chat UI
        response.writeHead(200, {"Content-Type": "text/html"}).end(clientHTML);
    }
    // Otherwise send a 404 error for any path other than "/chat" or for
    // any method other than "GET" and "POST"
    else if (pathname !== "/chat" ||
             (request.method !== "GET" && request.method !== "POST")) {
        response.writeHead(404).end();
    }
    // If the /chat request was a GET, then a client is connecting.
    else if (request.method === "GET") {
        acceptNewClient(request, response);
    }
    // Otherwise the /chat request is a POST of a new message
    else {
        broadcastNewMessage(request, response);
    }
});
// This handles GET requests for the /chat endpoint which are generated when
// the client creates a new EventSource object (or when the EventSource
// reconnects automatically).
function acceptNewClient(request, response) {
    // Remember the response object so we can send future messages to it
    clients.push(response);
    // If the client closes the connection, remove the corresponding
    // response object from the array of active clients
    request.connection.on("end", () => {
        clients.splice(clients.indexOf(response), 1);
        response.end();
    });
    // Set headers and send an initial chat event to just this one client
    response.writeHead(200, {
        "Content-Type": "text/event-stream",
        "Connection": "keep-alive",
        "Cache-Control": "no-cache"
    });
    response.write("event: chat\ndata: Connected\n\n");
    // Note that we intentionally do not call response.end() here.
    // Keeping the connection open is what makes Server-Sent Events work.
}
// This function is called in response to POST requests to the /chat endpoint
// which clients send when users type a new message.
async function broadcastNewMessage(request, response) {
    // First, read the body of the request to get the user's message
    request.setEncoding("utf8");
    let body = "";
    for await (let chunk of request) {
        body += chunk;
    }
    // Once we've read the body send an empty response and close the connection
    response.writeHead(200).end();
    // Format the message in text/event-stream format, prefixing each
    // line with "data: "
    let message = "data: " + body.replace("\n", "\ndata: ");
    // Give the message data a prefix that defines it as a "chat" event
    // and give it a double newline suffix that marks the end of the event.
    let event = `event: chat\n${message}\n\n`;
    // Now send this event to all listening clients
    clients.forEach(client => client.write(event));
}
```

> [!abstract] Example 15-12 的三个关键点
> 1. **三分支路由：`GET "/"` → 发 HTML；`GET "/chat"` → `acceptNewClient()`；`POST "/chat"` → `broadcastNewMessage()`；其他 → 404。**
> 2. ★ **SSE 的本质就在注释里：`// Note that we intentionally do not call response.end() here. / Keeping the connection open is what makes Server-Sent Events work.`**
> 3. **`for await (let chunk of request)`** —— **Node 的请求对象是异步可迭代的**，这直接复用了第 13 章 §13.4 的 [[异步迭代]]。
> 4. **SSE 报文格式：`event: <类型>\n` + `data: <内容>\n`（多行 data 每行前缀）+ 结尾空行 `\n\n`。**

##### 15.11.3 WebSockets（p551）

> [!abstract] 定位与对比 SSE
> **WebSocket API 是一个对一个复杂而强大的网络协议的简单接口。WebSocket 允许浏览器中的 JavaScript 代码轻松地与服务器交换文本和二进制消息。**
> **与 Server-Sent Events 一样，客户端必须建立连接；但一旦连接建立，服务器就可以异步地向客户端发送消息。与 SSE 不同的是：二进制消息被支持，且消息可以双向发送，而不只是从服务器到客户端。**

> [!abstract] 协议与 URL
> - **支撑 WebSocket 的网络协议是 HTTP 的一种扩展。尽管 WebSocket API 让人想起底层网络套接字，连接端点不是由 IP 地址和端口标识的。相反，当你想用 WebSocket 协议连接到一个服务时，你用一个 URL 指定该服务，就像你对一个 web 服务所做的那样。**
> - ★ **但 WebSocket URL 以 `wss://` 开头，而不是 `https://`。**（**浏览器通常限制 WebSocket 只能在通过安全的 `https://` 连接加载的页面中工作。**）
> - **要建立 WebSocket 连接，浏览器首先建立一个 HTTP 连接并向服务器发送一个 `Upgrade: websocket` 头，请求把连接从 HTTP 协议切换到 WebSocket 协议。**
> ⚠️ **这意味着：要在你的客户端 JavaScript 中使用 WebSocket，你需要与一个也说 WebSocket 协议的 web 服务器打交道，并且你需要有用该协议收发数据的服务器端代码。如果你的服务器不是那样设置的，考虑改用 Server-Sent Events（§15.11.2）。**

```javascript
let socket = new WebSocket("wss://example.com/stockticker");
```

> [!abstract] `readyState` 的四个值
> | 常量 | 含义 |
> |---|---|
> | **`WebSocket.CONNECTING`** | **这个 WebSocket 正在连接** |
> | **`WebSocket.OPEN`** | **这个 WebSocket 已连接并可以通信** |
> | **`WebSocket.CLOSING`** | **这个 WebSocket 连接正在被关闭** |
> | **`WebSocket.CLOSED`** | **这个 WebSocket 已被关闭；不可能进一步通信。当初始连接尝试失败时，也可能出现这个状态** |
>
> ⚠️ **当你创建一个 WebSocket 时，连接过程自动开始。但一个新创建的 WebSocket 在它首次被返回时并没有连接上。**
>
> | 事件 | 时机 / 注册方式 |
> |---|---|
> | **`"open"`** | **当 WebSocket 从 CONNECTING 转换到 OPEN 状态时触发；可以通过设置 WebSocket 的 `onopen` 属性、或在该对象上调用 `addEventListener()` 来监听** |
> | **`"error"`** | **如果 WebSocket 连接发生协议或其他错误，WebSocket 对象触发一个 "error" 事件；可设置 `onerror` 或用 `addEventListener()`** |
> | **`"close"`** | **当你用完一个 WebSocket 时，可以调用其 `close()` 方法关闭连接。当 WebSocket 变为 CLOSED 状态时，它触发一个 "close" 事件；可设置 `onclose` 监听** |

**Sending messages（发送消息）**

> [!abstract] `send()` 与 `bufferedAmount`
> **要把消息发送到 WebSocket 连接另一端的服务器，只需调用 WebSocket 对象的 `send()` 方法。`send()` 接受单个消息实参，它可以是一个字符串、`Blob`、`ArrayBuffer`、定型数组或 `DataView` 对象。**
> ⚠️ **`send()` 方法把指定消息缓冲起来待传输，并在消息真正被发送之前返回。WebSocket 对象的 `bufferedAmount` 属性指定已被缓冲但尚未发送的字节数。**（**令人惊讶的是：当这个值到达 0 时，WebSocket 并不触发任何事件。**）

**Receiving messages（接收消息）**

> [!abstract] `MessageEvent`
> **要通过 WebSocket 从服务器接收消息，为 `"message"` 事件注册一个事件处理器 —— 通过设置 WebSocket 对象的 `onmessage` 属性，或调用 `addEventListener()`。**
> - **与 "message" 事件关联的对象是一个 `MessageEvent` 实例，带有一个包含服务器消息的 `data` 属性。**
> - **如果服务器发送的是 UTF-8 编码的文本，那么 `event.data` 将是包含该文本的字符串。**
> - **如果服务器发送的消息由二进制数据而不是文本组成，那么 `data` 属性（默认）将是表示该数据的一个 `Blob` 对象。**
> - **如果你更愿意以 `ArrayBuffer` 而不是 `Blob` 的形式接收二进制消息，把 WebSocket 对象的 `binaryType` 属性设为字符串 `"arraybuffer"`。**

> [!warning] WebSocket 不走结构化克隆
> **有许多 Web API 使用 `MessageEvent` 对象来交换消息。这些 API 中有一些使用结构化克隆算法（见 §15.10.4）以允许复杂的数据结构作为消息有效载荷。**
> ★ **WebSocket 不是那些 API 之一：通过 WebSocket 交换的消息要么是单个 Unicode 字符串，要么是单个字节串（表示为一个 `Blob` 或一个 `ArrayBuffer`）。**

**Protocol negotiation（协议协商）**

> [!note] **WebSocket 协议支持文本和二进制消息的交换，但对那些消息的结构或含义只字未提。使用 WebSocket 的应用必须在这个简单的消息交换机制之上构建它们自己的通信协议。**
> **`wss://` URL 的使用对此有帮助：每个 URL 通常会有它自己的关于消息应如何交换的规则。**

> [!abstract] 应用级协议协商（protocol negotiation）
> **协议往往会演进。如果一个假想的股票报价协议被更新了，你可以定义一个新 URL 并连接到更新后的服务，如 `wss://example.com/stockticker/v2`。但基于 URL 的版本控制并不总是足够。**
> **对于随时间演进的复杂协议，你可能最终会有"支持多个协议版本的"已部署服务器，和"支持一组不同协议版本的"已部署客户端。**
> **预见到这种情况，WebSocket 协议和 API 包含一个应用级协议协商特性：当你调用 `WebSocket()` 构造器时，`wss://` URL 是第一个参数，但你也可以传一个字符串数组作为第二个参数。如果你这样做，你就是在指定一个"你知道如何处理的"应用协议列表，并要求服务器挑一个。**
> - **在连接过程中，服务器将选择其中一个协议（或者如果它不支持客户端的任何选项，就以错误失败）。**
> - **一旦连接建立，WebSocket 对象的 `protocol` 属性指定服务器选择了哪个协议版本。**
>
> ⇒ **`new WebSocket(url, ["v1", "v2"])` → 连上后读 `socket.protocol`。**

#### 15.12 Storage（p554）

> [!abstract] 定位
> **Web 应用可以使用浏览器 API 在用户的计算机上本地存储数据。这种客户端存储的作用是给 web 浏览器一个"记忆"。**
> **Web 应用可以存储用户偏好，甚至可以存储它们的完整状态，以便它们能在你上次访问结束时离开的地方精确地恢复。**
> - **客户端存储按源（origin）隔离**，**所以来自一个站点的页面不能读取由另一个站点的页面存储的数据。但来自同一站点的两个页面可以共享存储，并把它用作一种通信机制。**（**例如：在一个页面的表单中输入的数据，可以被显示在另一个页面的表格中。**）
> - **Web 应用可以选择它们存储的数据的生命周期：数据可以被临时存储，只在窗口关闭或浏览器退出之前保留；也可以被保存在用户的计算机上并永久存储，以便数月或数年后仍可用。**

> [!abstract] 三种客户端存储
> | 形式 | 说明 |
> |---|---|
> | **Web Storage** | **由 `localStorage` 和 `sessionStorage` 对象组成**，**它们本质上是把字符串键映射到字符串值的持久化对象**。★ **Web Storage 非常容易使用，适合存储大量（但不是海量）数据** |
> | **Cookies** | **一种为服务器端脚本使用而设计的老客户端存储机制。一个笨拙的 JavaScript API 让 cookie 在客户端可被脚本化，但它们很难用，只适合存储少量文本数据。而且，任何以 cookie 存储的数据总是随每个 HTTP 请求被传送到服务器，即使该数据只对客户端有意义** |
> | **IndexedDB** | **一个支持索引的对象数据库的异步 API** |

> [!warning] ★ Storage, Security, and Privacy（原书独立警示，p554）
> **Web 浏览器常常提供为你记住 web 密码的功能，并把它们以加密形式安全地存储在设备上。但本章描述的客户端数据存储形式都不涉及加密：你应该假设你的 web 应用保存的任何东西都以未加密的形式存在于用户的设备上。**
> **因此，被存储的数据对共享该设备访问权限的好奇用户、以及存在于该设备上的恶意软件（如间谍软件）都是可访问的。**
> ⇒ **出于这个原因，任何形式的客户端存储都不应该被用于密码、金融账号或其他类似的敏感信息。**

##### 15.12.1 localStorage and sessionStorage（p555）

> [!abstract] `Storage` 对象与普通 JS 对象的两点不同
> **`Window` 对象的 `localStorage` 和 `sessionStorage` 属性指向 `Storage` 对象。一个 `Storage` 对象的行为很像常规的 JavaScript 对象，除了：**
> 1. **`Storage` 对象的属性值必须是字符串。**
> 2. ★ **`Storage` 对象中存储的属性是持久的。如果你设置了 `localStorage` 对象的一个属性，然后用户重新加载页面，你保存在那个属性中的值对你的程序仍然可用。**

```javascript
let name = localStorage.username;         // Query a stored value.
if (!name) {
    name = prompt("What is your name?");  // Ask the user a question.
    localStorage.username = name;         // Store the user's response.
}
```

> [!note] 增删查
> - **你可以用 `delete` 运算符从 `localStorage` 和 `sessionStorage` 中移除属性，也可以用 `for/in` 循环或 `Object.keys()` 枚举 `Storage` 对象的属性。**
> - **如果你想移除一个 storage 对象的所有属性，调用 `clear()` 方法：`localStorage.clear();`**
> - **`Storage` 对象也定义了 `getItem()`、`setItem()` 和 `deleteItem()` 方法**，**如果你想的话可以用它们代替直接的属性访问和 `delete` 运算符。**
> - ⚠️ **记住：`Storage` 对象的属性只能存储字符串。如果你想存储和检索其他种类的数据，你必须自己编码和解码它。**

```javascript
// If you store a number, it is automatically converted to a string.
// Don't forget to parse it when retrieving it from storage.
localStorage.x = 10;
let x = parseInt(localStorage.x);
// Convert a Date to a string when setting, and parse it when getting
localStorage.lastRead = (new Date()).toUTCString();
let lastRead = new Date(Date.parse(localStorage.lastRead));
// JSON makes a convenient encoding for any primitive or data structure
localStorage.data = JSON.stringify(data);  // Encode and store
let data = JSON.parse(localStorage.data);  // Retrieve and decode.
```

**Storage lifetime and scope（生命周期与作用域）**

> [!abstract] `localStorage` vs `sessionStorage`
> | | **localStorage** | **sessionStorage** |
> |---|---|---|
> | **生命周期** | ★ **永久：它不会到期，并一直存储在用户的设备上，直到某个 web 应用删除它，或用户（通过某个浏览器特定的 UI）要求浏览器删除它** | ★ **与"存储它的脚本所运行在的"那个顶层窗口或浏览器标签页具有相同的生命周期。当窗口或标签页被永久关闭时，通过 sessionStorage 存储的任何数据都被删除** |
> | **作用域（origin）** | **限定于文档源（protocol + hostname + port）** | **同样限定于文档源** |
> | **作用域（窗口）** | **同源的所有文档共享同一份 localStorage 数据（无论实际访问 localStorage 的那些脚本的源是什么）。它们可以读取彼此的数据，也可以覆盖彼此的数据。但不同源的文档永远不能读取或覆盖彼此的数据（即使它们都在运行来自同一第三方服务器的脚本）** | ★ **还按窗口（per-window）限定：如果用户有两个浏览器标签页显示来自同一源的文档，那两个标签页有各自独立的 sessionStorage 数据 —— 在一个标签页中运行的脚本不能读取或覆盖另一个标签页中脚本写入的数据，即使两个标签页正在访问完全相同的页面并运行完全相同的脚本** |
> | **实现差异** | ⚠️ **localStorage 也按浏览器实现限定：如果你用 Firefox 访问一个站点，然后（例如）用 Chrome 再次访问，第一次访问期间存储的任何数据在第二次访问期间将不可访问** | ⚠️ **注意：现代浏览器有能力重新打开最近关闭的标签页并恢复上一次浏览会话，所以这些标签页及其关联 sessionStorage 的生命周期可能比看起来更长** |

**Storage events（storage 事件）**

> [!abstract] 跨窗口广播
> **每当 `localStorage` 中存储的数据发生变化时，浏览器会在"该数据对其可见的"任何其他 `Window` 对象上触发一个 `"storage"` 事件**（**但不在做出该改变的那个窗口上**）。
> **如果一个浏览器打开了两个标签页，指向同源的页面，而其中一个页面在 `localStorage` 中存储了一个值，另一个标签页将收到一个 `"storage"` 事件。**
> **注册 `"storage"` 事件的处理器：设置 `window.onstorage`，或用事件类型 `"storage"` 调用 `window.addEventListener()`。**

> [!abstract] `"storage"` 事件对象的属性
> | 属性 | 含义 |
> |---|---|
> | **`key`** | **被设置或被移除的条目的名字或键。如果 `clear()` 方法被调用，该属性将为 `null`** |
> | **`newValue`** | **保存该条目的新值（如果有）。如果 `removeItem()` 被调用，该属性将不存在** |
> | **`oldValue`** | **保存一个已改变的、或被删除的既有条目的旧值。如果添加的是一个新属性（没有旧值），那么该属性将不存在于事件对象中** |
> | **`storageArea`** | **发生改变的那个 `Storage` 对象。这通常是 `localStorage` 对象** |
> | **`url`** | **做出这个存储改变的脚本所在文档的 URL（作为字符串）** |

> [!tip] 两个真实用途
> 1. **`localStorage` 与 `"storage"` 事件可以充当一种广播机制，浏览器通过它向"当前正在访问同一网站的"所有窗口发送消息。** 例：**如果用户请求一个网站停止播放动画，该站点可以把该偏好存储在 `localStorage` 中，以便在未来的访问中遵守它。而通过存储该偏好，它生成了一个事件，使显示同一站点的其他窗口也能遵守该请求。**
> 2. **想象一个基于 web 的图像编辑应用，允许用户在单独的窗口中显示工具面板。当用户选择一个工具时，该应用用 `localStorage` 保存当前状态，并生成一个通知给其他窗口：一个新工具已被选中。**

##### 15.12.2 Cookies（p557）

> [!note] **cookie 是由 web 浏览器存储的、与某个特定网页或网站关联的一小段命名数据。Cookie 是为服务器端编程设计的，在最低层，它们被实现为 HTTP 协议的一个扩展。Cookie 数据在 web 浏览器和 web 服务器之间自动传输，所以服务器端脚本可以读写存储在客户端的 cookie 值。本节演示客户端脚本如何用 `Document` 对象的 `cookie` 属性来操作 cookie。**

**Why "Cookie"？（为什么叫 cookie）**

> [!note] **"cookie" 这个名字没有太多含义，但它的使用并非没有先例。在计算机历史的编年史中，术语 "cookie" 或 "magic cookie" 一直被用来指一小块数据，特别是一块特权或秘密的数据，类似于密码，用于证明身份或允许访问。在 JavaScript 中，cookie 被用来保存状态，并可以为 web 浏览器建立一种身份。**
> ⚠️ **但 JavaScript 中的 cookie 不使用任何种类的加密，并且在任何意义上都不安全**（**尽管通过 `https:` 连接传输它们有帮助**）。

> [!warning] API 又老又晦涩
> **操作 cookie 的 API 是一个古老而晦涩的 API。不涉及任何方法：cookie 是通过用特殊格式化的字符串读写 `Document` 对象的 `cookie` 属性来查询、设置和删除的。**
> **每个 cookie 的生命周期和作用域可以用 cookie 属性单独指定。这些属性也是通过在同一个 `cookie` 属性上设置的特殊格式化字符串来指定的。**

**Reading cookies（读取 cookie）**

> [!abstract] 规则
> - **当你读取 `document.cookie` 属性时，它返回一个字符串，包含适用于当前文档的所有 cookie。**
> - **该字符串是一个由分号加空格（`"; "`）彼此分隔的名/值对列表。**
> - **cookie 值就是值本身，不包括任何可能与该 cookie 关联的属性。** ⇒ **为了使用 `document.cookie` 属性，你通常必须调用 `split()` 方法把它拆成单独的名/值对。**
> - **一旦你从 `cookie` 属性中提取出一个 cookie 的值，你必须根据该 cookie 的创建者所使用的任何格式或编码来解释那个值。例如，你可能把该 cookie 值传给 `decodeURIComponent()`，然后传给 `JSON.parse()`。**

```javascript
// Return the document's cookies as a Map object.
// Assume that cookie values are encoded with encodeURIComponent().
function getCookies() {
    let cookies = new Map();    // The object we will return
    let all = document.cookie;  // Get all cookies in one big string
    let list = all.split("; "); // Split into individual name/value pairs
    for(let cookie of list) {   // For each cookie in that list
        if (!cookie.includes("=")) continue; // Skip if there is no = sign
        let p = cookie.indexOf("=");         // Find the first = sign
        let name = cookie.substring(0, p);   // Get cookie name
        let value = cookie.substring(p+1);   // Get cookie value
        value = decodeURIComponent(value);   // Decode the value
        cookies.set(name, value);            // Remember cookie name and value
    }
    return cookies;
}
```

**Cookie attributes: lifetime and scope（cookie 属性：生命周期与作用域）**

> [!abstract] 五个属性
> | 属性 | 说明 |
> |---|---|
> | **`max-age`** | ★ **cookie 默认是临时的：它们存储的值在 web 浏览器会话期间持续，但当用户退出浏览器时丢失。如果你希望一个 cookie 存活超过单个浏览会话，你必须通过指定 `max-age` 属性来告诉浏览器你希望它保留该 cookie 多久（以秒为单位）。如果你指定了一个生命周期，浏览器将把 cookie 存储在一个文件中，并且只在它们到期时删除** |
> | **`path`** | **cookie 的可见性像 localStorage 和 sessionStorage 那样按文档源限定，但也按文档路径限定。这个作用域可通过 `path` 和 `domain` 属性配置。** ⇒ **默认情况下，一个 cookie 与创建它的那个网页、以及同一目录或该目录的任何子目录中的任何其他网页相关联并对它们可访问** |
> | **`domain`** | **默认 cookie 按文档源限定作用域。但大型网站可能希望 cookie 跨子域共享** ⇒ **这就是 `domain` 属性的用武之地** |
> | **`secure`** | ★ **最后一个 cookie 属性是一个名为 `secure` 的布尔属性，指定 cookie 值如何通过网络传输。默认情况下，cookie 是不安全的，这意味着它们通过普通的、不安全的 HTTP 连接传输。但如果一个 cookie 被标记为 secure，它只在浏览器和服务器通过 HTTPS 或其他安全协议连接时被传输** |

> [!abstract] `path` 的例子（默认行为 vs 显式设置）
> - **默认：** **如果网页 `example.com/catalog/index.html` 创建了一个 cookie，那么该 cookie 对 `example.com/catalog/order.html` 和 `example.com/catalog/widgets/index.html` 也可见，但对 `example.com/about.html` 不可见。**
> - **显式 `path`：** **如果你想在整个网站中使用 cookie 值，无论哪个页面创建了该 cookie ⇒ 指定一个 path。然后，来自同一 web 服务器、其 URL 以你指定的路径前缀开头的任何网页都可以共享该 cookie。**
>   - **如果由 `example.com/catalog/widgets/index.html` 设置的一个 cookie 把它的 path 设为 `"/catalog"`，那么该 cookie 对 `example.com/catalog/order.html` 也可见。**
>   - **或者，如果 path 被设为 `"/"`，该 cookie 对 `example.com` 域中的任何页面都可见，给该 cookie 一个像 localStorage 那样的作用域。**

> [!abstract] `domain` 的例子
> **`order.example.com` 上的服务器可能需要读取由 `catalog.example.com` 设置的 cookie 值 ⇒ 这就是 `domain` 属性的用武之地。**
> **如果一个由 `catalog.example.com` 上页面创建的 cookie 把它的 `path` 属性设为 `"/"`、并把它的 `domain` 属性设为 `".example.com"`，那么该 cookie 对 `catalog.example.com`、`orders.example.com` 以及 `example.com` 域中任何其他服务器上的所有网页都可用。**
> ⚠️ **注意：你不能把一个 cookie 的 domain 设为除"你的服务器的某个父域"之外的域。**

**Cookie Limitations（限制）**

> [!warning] 原书给出的具体数字（务必记住量级）
> **cookie 是为服务器端脚本存储少量数据而设计的，并且每当一个相关的 URL 被请求时，该数据都被传送到服务器。**
> **定义 cookie 的标准鼓励浏览器制造商允许无限数量、大小不受限制的 cookie，但并不要求浏览器保留超过：**
> - **总共 300 个 cookie**
> - **每个 web 服务器 20 个 cookie**
> - **每个 cookie 4 KB 数据（**名字和值都计入这 4 KB 限制**）**
>
> **在实践中，浏览器允许的总数远多于 300 个，但 4 KB 的大小限制可能仍被某些浏览器强制执行。**

**Storing cookies（存储 cookie）**

> [!abstract] 规则
> ```javascript
> document.cookie = `version=${encodeURIComponent(document.lastModified)}`;
> ```
> - **要把一个临时 cookie 值与当前文档关联，只需把 `cookie` 属性设为 `name=value` 字符串。下次你读取 `cookie` 属性时，你存储的名/值对被包含在文档的 cookie 列表中。**
> - ⚠️ **cookie 值不能包含分号、逗号或空白。出于这个原因，你可能想用核心 JavaScript 全局函数 `encodeURIComponent()` 在把值存入 cookie 之前对它编码。如果你这样做，你在读取该 cookie 值时就必须使用对应的 `decodeURIComponent()` 函数。**
> - **一个用简单名/值对写入的 cookie 持续当前 web 浏览会话，但当用户退出浏览器时丢失。要创建一个能跨浏览器会话存活的 cookie，用 `max-age` 属性指定它的生命周期（以秒为单位）：把 `cookie` 属性设为 `name=value; max-age=seconds` 形式的字符串。**

```javascript
// Store the name/value pair as a cookie, encoding the value with
// encodeURIComponent() in order to escape semicolons, commas, and spaces.
// If daysToLive is a number, set the max-age attribute so that the cookie
// expires after the specified number of days. Pass 0 to delete a cookie.
function setCookie(name, value, daysToLive=null) {
    let cookie = `${name}=${encodeURIComponent(value)}`;
    if (daysToLive !== null) {
        cookie += `; max-age=${daysToLive*60*60*24}`;
    }
    document.cookie = cookie;
}
```

> [!abstract] 修改与删除
> - **设置 `path` 和 `domain` 属性：把 `;path=value` 或 `;domain=value` 形式的字符串追加到你设在 `document.cookie` 属性上的字符串后面。要设置 `secure` 属性，只需追加 `;secure`。**
> - **要改变一个 cookie 的值：用相同的 name、path 和 domain 连同新值再次设置它的值。你可以在改变它的值时通过指定一个新的 `max-age` 属性来改变它的生命周期。**
> - ★ **要删除一个 cookie：用相同的 name、path 和 domain 再次设置它，指定一个任意（或空）的值，以及一个为 0 的 `max-age` 属性。**

##### 15.12.3 IndexedDB（p561）

> [!abstract] 定位与对比
> **Web 应用架构传统上的特色是：客户端有 HTML、CSS 和 JavaScript，服务器端有一个数据库。因此你可能会感到惊讶：web 平台包含一个简单的对象数据库，带有用于在用户计算机上持久存储 JavaScript 对象并按需检索它们的 JavaScript API。**
> - **IndexedDB 是一个对象数据库，不是关系数据库，它比支持 SQL 查询的数据库简单得多。**
> - ★ **但它比 localStorage 提供的键/值存储更强大、更高效、更健壮。**
> - **像 localStorage 一样，IndexedDB 数据库被限定于包含它的文档的源：同源的两个 web 页面可以访问彼此的数据，但来自不同源的 web 页面不能。**

> [!abstract] 数据模型
> - **每个源可以有任意数量的 IndexedDB 数据库。每一个都有一个在该源内必须唯一的名字。**
> - **在 IndexedDB API 中，一个数据库就是一组命名的对象仓库（object stores）。顾名思义，一个对象仓库存储对象。**
> - ★ **对象使用结构化克隆算法被序列化进对象仓库（见 §15.10.4），这意味着你存储的对象可以拥有值为 `Map`、`Set` 或定型数组的属性。**
> - **每个对象必须有一个键，通过它可以在仓库中被排序和检索。键必须是唯一的（同一仓库中的两个对象不能有相同的键），并且它们必须有一个自然的排序以便可以被排序。**
>   - **JavaScript 字符串、数字和 `Date` 对象是合法的键。**
>   - **IndexedDB 数据库可以为你插入数据库的每个对象自动生成一个唯一键。**
>   - **但通常，你插入对象仓库的那些对象已经有一个适合用作键的属性。在这种情况下，你在创建对象仓库时为那个属性指定一个 "key path（键路径）"。** ⇒ **概念上，key path 是一个告诉数据库如何从对象中提取出对象键的值。**
> - ★ **除了按键值检索对象，你可能还想基于对象中其他属性的值来搜索。为了能做到这一点，你可以在对象仓库上定义任意数量的索引（indexes）。**（**能够给对象仓库加索引，解释了 "IndexedDB" 这个名字。**）**每个索引为被存储的对象定义一个辅助键（secondary key）。这些索引一般不是唯一的，多个对象可能匹配单个键值。**

> [!abstract] 事务
> **IndexedDB 提供原子性保证：对数据库的查询和更新被分组在一个事务中，使它们要么全部成功、要么全部失败，永远不会让数据库处于一种未定义的、部分更新的状态。IndexedDB 中的事务比许多数据库 API 中的更简单。**
> ★ **这个异步 API 的一个便利特性是它简化了事务管理：IndexedDB API 强制你创建一个事务对象，以便获得你可以在其上执行查询和更新的对象仓库。在一个同步 API 中，你会期望通过调用一个 `commit()` 方法来显式地标记事务的结束。但用 IndexedDB，当所有 `onsuccess` 事件处理器都已运行、且没有更多引用该事务的待处理异步请求时，事务被自动提交（如果你没有显式中止它们）。**

> [!abstract] 概念上的四步 + 异步现实
> **概念上，IndexedDB API 相当简单。要查询或更新一个数据库：**
> 1. **首先打开你想要的数据库（按名字指定）。**
> 2. **接着，你创建一个事务对象，并用该对象在数据库中按名字查找想要的对象仓库。**
> 3. **最后，你通过调用对象仓库的 `get()` 方法查找一个对象，或通过调用 `put()`（或 `add()`，如果你想避免覆盖既有对象）存储一个新对象。**
> 4. **如果你想查找一个键范围内的对象 ⇒ 创建一个指定范围上界和下界的 `IDBRange` 对象，并把它传给对象仓库的 `getAll()` 或 `openCursor()` 方法。**
>    **如果你想用辅助键做查询 ⇒ 查找该对象仓库的命名索引，然后调用该索引对象的 `get()`、`getAll()` 或 `openCursor()` 方法，传单个键或一个 `IDBRange` 对象。**
>
> ⚠️ **但 IndexedDB API 的这种概念上的简单性被一个事实复杂化了：该 API 是异步的（以便 web 应用可以在不阻塞浏览器主 UI 线程的情况下使用它）。**
> ★ **IndexedDB 是在 Promise 被广泛支持之前定义的，所以该 API 是基于事件而不是基于 Promise 的，这意味着它不能与 async 和 await 一起工作。**
>
> - **创建事务、查找对象仓库和索引是同步操作。**
> - **但打开一个数据库、更新一个对象仓库、以及查询一个仓库或索引都是异步操作。**
> - **这些异步方法都立即返回一个 request 对象。当请求成功或失败时，浏览器在该 request 对象上触发一个 success 或 error 事件，你可以用 `onsuccess` 和 `onerror` 属性定义处理器。**
> - **在一个 `onsuccess` 处理器内部，操作的结果可作为该 request 对象的 `result` 属性使用。**
> - **另一个有用的事件是在一个事务成功完成时在事务对象上派发的 `"complete"` 事件。**
> - ★ **还有一个重要的事件：当你第一次打开一个数据库，或当你增加一个既有数据库的版本号时，IndexedDB 在由 `indexedDB.open()` 调用返回的 request 对象上触发一个 `"upgradeneeded"` 事件。**
>   **`"upgradeneeded"` 事件处理器的工作是为新数据库（或既有数据库的新版本）定义或更新模式（schema）。对 IndexedDB 数据库而言，这意味着创建对象仓库并在那些对象仓库上定义索引。** ⇒ **事实上，IndexedDB API 唯一允许你创建对象仓库或索引的时机，就是在响应一个 `"upgradeneeded"` 事件时。**

**Example 15-13：美国邮政编码 IndexedDB 数据库**

```javascript
// This utility function asynchronously obtains the database object (creating
// and initializing the DB if necessary) and passes it to the callback.
function withDB(callback) {
    let request = indexedDB.open("zipcodes", 1); // Request v1 of the database
    request.onerror = console.error;   // Log any errors
    request.onsuccess = () => {   // Or call this when done
        let db = request.result;  // The result of the request is the database
        callback(db);             // Invoke the callback with the database
    };
    // If version 1 of the database does not yet exist, then this event
    // handler will be triggered. This is used to create and initialize
    // object stores and indexes when the DB is first created or to modify
    // them when we switch from one version of the DB schema to another.
    request.onupgradeneeded = () => { initdb(request.result, callback); };
}
// withDB() calls this function if the database has not been initialized yet.
// We set up the database and populate it with data, then pass the database to
// the callback function.
//
// Our zip code database includes one object store that holds objects like this:
//
//   {
//     zipcode: "02134",
//     city: "Allston",
//     state: "MA",
//   }
//
// We use the "zipcode" property as the database key and create an index for
// the city name.
function initdb(db, callback) {
    // Create the object store, specifying a name for the store and
    // an options object that includes the "key path" specifying the
    // property name of the key field for this store.
    let store = db.createObjectStore("zipcodes", // store name
                                     { keyPath: "zipcode" });
    // Now index the object store by city name as well as by zip code.
    // With this method the key path string is passed directly as a
    // required argument rather than as part of an options object.
    store.createIndex("cities", "city");
    // Now get the data we are going to initialize the database with.
    // The zipcodes.json data file was generated from CC-licensed data from
    // www.geonames.org: https://download.geonames.org/export/zip/US.zip
    fetch("zipcodes.json")                  // Make an HTTP GET request
        .then(response => response.json())  // Parse the body as JSON
        .then(zipcodes => {                 // Get 40K zip code records
            // In order to insert zip code data into the database we need a
            // transaction object. To create our transaction object, we need
            // to specify which object stores we'll be using (we only have
            // one) and we need to tell it that we'll be doing writes to the
            // database, not just reads:
            let transaction = db.transaction(["zipcodes"], "readwrite");
            transaction.onerror = console.error;
            // Get our object store from the transaction
            let store = transaction.objectStore("zipcodes");
            // The best part about the IndexedDB API is that object stores
            // are *really* simple. Here's how we add (or update) our records:
            for(let record of zipcodes) { store.put(record); }
            // When the transaction completes successfully, the database
            // is initialized and ready for use, so we can call the
            // callback function that was originally passed to withDB()
            transaction.oncomplete = () => { callback(db); };
        });
}
// Given a zip code, use the IndexedDB API to asynchronously look up the city
// with that zip code, and pass it to the specified callback, or pass null if
// no city is found.
function lookupCity(zip, callback) {
    withDB(db => {
        // Create a read-only transaction object for this query. The
        // argument is an array of object stores we will need to use.
        let transaction = db.transaction(["zipcodes"]);
        // Get the object store from the transaction
        let zipcodes = transaction.objectStore("zipcodes");
        // Now request the object that matches the specified zipcode key.
        // The lines above were synchronous, but this one is async.
        let request = zipcodes.get(zip);
        request.onerror = console.error;  // Log errors
        request.onsuccess = () => {       // Or call this function on success
            let record = request.result;  // This is the query result
            if (record) { // If we found a match, pass it to the callback
                callback(`${record.city}, ${record.state}`);
            } else {     // Otherwise, tell the callback that we failed
                callback(null);
            }
        };
    });
}
// Given the name of a city, use the IndexedDB API to asynchronously
// look up all zip code records for all cities (in any state) that have
// that (case-sensitive) name.
function lookupZipcodes(city, callback) {
    withDB(db => {
        // As above, we create a transaction and get the object store
        let transaction = db.transaction(["zipcodes"]);
        let store = transaction.objectStore("zipcodes");
        // This time we also get the city index of the object store
        let index = store.index("cities");
        // Ask for all matching records in the index with the specified
        // city name, and when we get them we pass them to the callback.
        // If we expected more results, we might use openCursor() instead.
        let request = index.getAll(city);
        request.onerror = console.error;
        request.onsuccess = () => { callback(request.result); };
    });
}
```

> [!abstract] Example 15-13 的 API 骨架
> | 步骤 | 代码 |
> |---|---|
> | **打开数据库（可指定版本）** | **`indexedDB.open("zipcodes", 1)`** |
> | **首次创建 / 版本升级** | **`request.onupgradeneeded` → `db.createObjectStore(name, {keyPath})` + `store.createIndex(indexName, keyPath)`** |
> | **拿到数据库** | **`request.onsuccess` → `request.result`** |
> | **创建事务** | **`db.transaction(["zipcodes"], "readwrite")`（写）／`db.transaction(["zipcodes"])`（只读）** |
> | **拿到对象仓库** | **`transaction.objectStore("zipcodes")`** |
> | **写** | **`store.put(record)`** |
> | **按主键读** | **`store.get(key)`** |
> | **按索引读全部** | **`store.index("cities").getAll(city)`** |
> | **事务完成** | **`transaction.oncomplete`** |

#### 15.13 Worker Threads and Messaging（p566）

> [!abstract] 为什么需要 Worker
> **JavaScript 的一个基本特性是它是单线程的：浏览器永远不会同时运行两个事件处理器，也永远不会在一个事件处理器正在运行时触发一个定时器，例如。**
> **对应用状态或文档的并发更新根本不可能，客户端程序员不需要考虑、甚至不需要理解并发编程。**
> ★ **一个推论是：客户端 JavaScript 函数绝不能运行太久；否则它们会占用事件循环，web 浏览器将变得对用户输入无响应。这就是 `fetch()` 是一个异步函数的原因。**

> [!abstract] `Worker` 如何"小心地放宽"单线程要求
> **Web 浏览器用 `Worker` 类非常小心地放宽了单线程要求：这个类的实例表示"与主线程和事件循环并发运行的"线程。**
> - **Worker 生活在一个自包含的执行环境中，拥有一个完全独立的全局对象，并且不能访问 `Window` 或 `Document` 对象。**
> - **Worker 只能通过异步消息传递与主线程通信。**
> ⇒ **这意味着对 DOM 的并发修改仍然不可能，但也意味着你可以编写不会拖住事件循环、不会挂起浏览器的长时间运行的函数。**

> [!note] 开销权衡（原书的具体建议）
> **创建一个新的 worker 不像打开一个新的浏览器窗口那样是重量级操作，但 worker 也不是轻量级的"纤程（fibers）"，创建新的 worker 来执行琐碎的操作是没有意义的。**
> **复杂的 web 应用可能会发现创建几十个 worker 是有用的，但一个拥有成百上千个 worker 的应用不太可能实用。**

> [!abstract] 两个使用场景
> 1. **当你的应用需要执行计算密集型任务时，worker 很有用 —— 例如图像处理。** **使用 worker 把这类任务移出主线程，使浏览器不会变得无响应。而且 worker 还提供了把工作分配给多个线程的可能性。**
> 2. ★ **但当你必须执行频繁的、中等强度的计算时，worker 也有用。** 例：**假设你正在实现一个简单的浏览器内代码编辑器，并想包含语法高亮。为了把高亮做对，你需要在每次击键时解析代码。但如果你在主线程上做这件事，解析代码很可能会阻止那些响应用户击键的事件处理器及时运行，用户的输入体验会很迟钝。**

> [!abstract] Worker API 的两个部分
> **与任何线程 API 一样，Worker API 有两部分：**
> 1. **`Worker` 对象** —— **这是一个 worker 从外部看起来的样子，对创建它的那个线程而言。**
> 2. **`WorkerGlobalScope`** —— **这是一个新 worker 的全局对象，它是一个 worker 线程从内部看起来的样子，对它自己而言。**
>
> **下面的小节覆盖 `Worker` 和 `WorkerGlobalScope`，也解释允许 worker 与主线程以及彼此通信的消息传递 API。同样的通信 API 也用于在文档与文档内嵌的 `<iframe>` 元素之间交换消息，这也将在下面的小节中一并覆盖。**

##### 15.13.1 Worker Objects（p549）

> [!abstract] 创建与通信的最小闭环
> | 操作 | 代码 |
> |---|---|
> | **创建** | **`let dataCruncher = new Worker("utils/cruncher.js");`** |
> | **发送** | **`dataCruncher.postMessage("/api/data/to/crunch");`** |
> | **接收** | **`dataCruncher.onmessage = function(e) { let stats = e.data; console.log(\`Average: ${stats.mean}\`); }`** |
> | **终止** | **`dataCruncher.terminate();`** |

> [!warning] URL 解析规则（两条，都很关键）
> 1. **传相对 URL 时，它相对于「包含调用 `Worker()` 构造器的那段脚本的文档 URL」解析。**
> 2. **传绝对 URL 时，它必须与包含该文档的来源同源（same protocol、host、port）。**

> [!note] 消息传递的细节
> - **传给 `postMessage()` 的值用结构化克隆算法（structured clone algorithm，见 p513）复制，副本通过 message 事件投递给 worker。**
> - **不只是字符串：对象、数组、typed array、`Map`、`Set` 等都可以传。**
> - **`Worker` 对象也是事件目标，定义标准的 `addEventListener()` / `removeEventListener()`，可替代 `onmessage`。**
> - ★ **除 `postMessage()` 之外，`Worker` 对象只有另一个方法：`terminate()`，它强制一个 worker 线程停止运行。**

##### 15.13.2 The Global Object in Workers（p549）

> [!abstract] `WorkerGlobalScope` 的定位
> **传给 `Worker()` 构造器的那份代码在一个全新的、纯净的 JavaScript 执行环境中执行，与创建它的脚本隔离。这个新执行环境的全局对象是 `WorkerGlobalScope` 对象。**
> ⇒ **`WorkerGlobalScope` 比核心 JavaScript 全局对象"多一点"，但比完整的客户端 `Window` 对象"少一点"。**

> [!tip] 通信方向是"镜像"的
> **`WorkerGlobalScope` 有 `postMessage()` 方法和 `onmessage` 事件处理器属性，与 `Worker` 对象的那些一样，但方向相反：**
> - **在 worker 内部调用 `postMessage()` → 在 worker 外部产生 message 事件；**
> - **从外部发来的消息 → 变成事件投递给内部的 `onmessage` 处理器。**
>
> ★ **因为 `WorkerGlobalScope` 是 worker 的全局对象，`postMessage()` 和 `onmessage` 在 worker 代码里看起来就像一个全局函数和一个全局变量。**

> [!note] `name` 与 `close()`
> - **如果给 `Worker()` 构造器传第二个参数（对象），且该对象有 `name` 属性，则该值会成为 worker 全局对象中 `name` 属性的值。** worker 可以把这个名字包含在 `console.warn()` / `console.error()` 打印的消息里，便于区分多个 worker。
> - **`close()` 函数允许 worker 终止自己，效果类似 `Worker` 对象的 `terminate()` 方法。**

> [!abstract] `WorkerGlobalScope` 拥有的客户端 `Window` 属性（原书逐条列举）
> | 属性／方法 | 说明 |
> |---|---|
> | **`self`** | **指向全局对象自身。`WorkerGlobalScope` 不是 `Window` 对象，不定义 `window` 属性。** |
> | **定时器** | **`setTimeout()`、`clearTimeout()`、`setInterval()`、`clearInterval()`** |
> | **`location`** | **描述传给 `Worker()` 构造器的 URL 的 `Location` 对象，属性 `href`/`protocol`/`host`/`hostname`/`port`/`pathname`/`search`/`hash` —— ★ 在 worker 中这些属性是只读的** |
> | **`navigator`** | **属性为 `appName`、`appVersion`、`platform`、`userAgent`、`onLine`** |
> | **事件目标方法** | **`addEventListener()`、`removeEventListener()`** |
> | **核心全局对象属性** | **如 `JSON` 对象、`isNaN()` 函数、`Date()` 构造器** |

> [!tip] 还有这些重要客户端 API
> **`WorkerGlobalScope` 还包括重要的客户端 JavaScript API：`Console` 对象、`fetch()` 函数、`IndexedDB` API。**
> ★ **它还包括 `Worker()` 构造器 —— 这意味着 worker 线程可以创建自己的 worker（嵌套 worker）。**

##### 15.13.3 Importing Code into a Worker（p551）

> [!abstract] 为什么 worker 有自己独特的引入方式
> **worker 是在 JavaScript 拥有模块系统之前被定义的，所以 worker 有一套独特的包含额外代码的系统：`WorkerGlobalScope` 把 `importScripts()` 定义为所有 worker 都能访问的全局函数。**

```javascript
// Before we start working, load the classes and utilities we'll need
importScripts("utils/Histogram.js", "utils/BitSet.js");
```

> [!note] `importScripts()` 的 5 条语义
> 1. **接受一个或多个 URL 参数，每个都应指向一个 JavaScript 代码文件。**
> 2. **相对 URL 相对于「传给 `Worker()` 构造器的那个 URL」解析（★ 不是相对于包含文档）。**
> 3. **同步地、按指定顺序一个接一个加载并执行这些文件。**
> 4. ★ **如果加载某个脚本导致网络错误，或执行抛出任何错误，那么后续脚本都不会被加载或执行。**
> 5. **用 `importScripts()` 加载的脚本自己也可以调用 `importScripts()` 加载它依赖的文件；但 `importScripts()` 不会追踪已加载过哪些脚本，也不防依赖环。**

> [!tip] 同步反而成了优势
> **`importScripts()` 是同步函数：直到所有脚本加载并执行完才返回。加载完即可直接使用，不需要回调、事件处理器、`then()` 或 `await`。**
> ★ **一旦你内化了客户端 JavaScript 的异步本质，回到这种简单的同步编程会感觉很奇怪。但这就是线程的美妙之处：你可以在 worker 里使用阻塞式函数调用，而不会阻塞主线程的事件循环，也不会阻塞其他 worker 中并发执行的计算。**

> [!abstract] Modules in Workers（worker 中的模块）
> | 要点 | 说明 |
> |---|---|
> | **启用方式** | **给 `Worker()` 构造器传第二个参数，该对象必须有值为字符串 `"module"` 的 `type` 属性** |
> | **类比** | **给 `Worker()` 传 `type:"module"` 很像在 HTML `<script>` 标签上用 `type="module"`：代码被当作模块解释，允许 `import` 声明** |
> | **差异** | ★ **当 worker 加载模块而非传统脚本时，`WorkerGlobalScope` 不定义 `importScripts()` 函数** |
> | **兼容性** | **截至 2020 年初，只有 Chrome 支持 worker 中的真模块与 `import` 声明** |

##### 15.13.4 Worker Execution Model（p552）

> [!abstract] 两阶段执行
> **worker 线程把它的代码（以及所有导入的脚本或模块）从上到下同步执行一遍，然后进入异步阶段，在该阶段响应事件和定时器。**

> [!note] 退出条件（容易考）
> - **如果 worker 注册了 `"message"` 事件处理器，那么只要还有 message 事件可能到达，它就永远不会退出。**
> - **如果 worker 不监听消息，它会一直运行到没有更多待处理任务（如 `fetch()` 的 promise 和定时器）并且所有任务相关的回调都被调用完。**
> - **一旦所有已注册的回调都被调用过，worker 就没有办法开始新任务了，于是线程可以安全退出 —— 它会自动退出。**
> - **worker 也可以显式调用全局 `close()` 函数自行关闭。**
>
> > [!warning] 原书的重要提醒
> > **注意：`Worker` 对象上没有任何属性或方法能指明一个 worker 线程是否仍在运行，所以 worker 不应该在与其父线程某种协调之外自行关闭。**

> [!abstract] Errors in Workers：三级传播链
> **如果 worker 中发生异常且没有任何 catch 子句捕获它，那么会在 worker 的全局对象上触发 `"error"` 事件。**
> 1. **如果该事件被处理且处理器调用了事件对象的 `preventDefault()`，错误传播到此结束；**
> 2. **否则 `"error"` 事件在 `Worker` 对象上被触发；如果在这里调用 `preventDefault()`，传播结束；**
> 3. **否则错误信息被打印到开发者控制台，并调用 `Window` 对象的 `onerror` 处理器（§15.1.7）。**

```javascript
// Handle uncaught worker errors with a handler inside the worker.
self.onerror = function(e) {
    console.log(`Error in worker at ${e.filename}:${e.lineno}: ${e.message}`);
    e.preventDefault();
};
// Or, handle uncaught worker errors with a handler outside the worker.
worker.onerror = function(e) {
    console.log(`Error in worker at ${e.filename}:${e.lineno}: ${e.message}`);
    e.preventDefault();
};
```

> [!tip] 未处理的 Promise 拒绝
> **和 window 一样，worker 也可以注册一个处理器，当 Promise 被拒绝且没有 `.catch()` 处理时被调用。**
> **在 worker 内部，你可以定义 `self.onunhandledrejection` 函数，或用 `addEventListener()` 注册 `"unhandledrejection"` 事件的全局处理器。传给该处理器的事件对象有：**
> - **`promise` 属性 —— 被拒绝的那个 `Promise` 对象；**
> - **`reason` 属性 —— 本该传给 `.catch()` 函数的值。**

##### 15.13.5 `postMessage()`, MessagePorts, and MessageChannels（p553）

> [!abstract] 底层机制
> **`Worker` 对象的 `postMessage()` 方法，以及 worker 内部定义的全局 `postMessage()` 函数，两者都是通过调用一对随 worker 自动创建的 `MessagePort` 对象的 `postMessage()` 方法来工作的。**
> ★ **客户端 JavaScript 不能直接访问这些自动创建的 `MessagePort` 对象，但可以用 `MessageChannel()` 构造器创建新的、互相连接的一对端口。**

```javascript
let channel = new MessageChannel;                // Create a new channel.
let myPort = channel.port1;                      // It has two ports
let yourPort = channel.port2;                    // connected to each other.
myPort.postMessage("Can you hear me?");          // A message posted to one will
yourPort.onmessage = (e) => console.log(e.data); // be received on the other.
```

> [!note] `MessageChannel` / `MessagePort` 定义
> - **`MessageChannel` 是有 `port1` 和 `port2` 属性的对象，这两个属性指向一对互相连接的 `MessagePort` 对象。**
> - **`MessagePort` 是有 `postMessage()` 方法和 `onmessage` 事件处理器属性的对象。在一对已连接端口的其中一个上调用 `postMessage()`，会在这对端口的另一个上触发 `"message"` 事件。**
> - **可以设置 `onmessage` 属性，或用 `addEventListener()` 注册 `"message"` 监听器来接收。**

> [!warning] 易错点：必须用 `start()`
> **发往端口的消息会被排队，直到 `onmessage` 属性被定义，或直到在该端口上调用 `start()` 方法。这防止通道一端发出的消息被另一端错过。**
> ★ **如果你对 `MessagePort` 使用 `addEventListener()`，别忘了同时调用 `start()`，否则你可能永远看不到消息被投递。**

> [!abstract] 第二参数：transfer（转移而非复制）
> **到目前为止我们看到的所有 `postMessage()` 调用都只带一个消息参数。但该方法还接受可选的第二个参数：一个「要被转移到通道另一端而不是复制一份过去」的条目数组。**
> | 要点 | 说明 |
> |---|---|
> | **可转移的值** | **`MessagePort` 和 `ArrayBuffer`。（某些浏览器还实现了其他可转移类型，如 `ImageBitmap` 和 `OffscreenCanvas`，但并非普遍支持，本书不覆盖。）** |
> | **`MessagePort` 的规则** | ★ **如果第一个参数里包含 `MessagePort`（嵌套在消息对象任何位置），那这个 `MessagePort` 也必须出现在第二个参数里。这样做了之后，该端口在另一端可用，而在你这一端立即失效。** |
> | **`ArrayBuffer` 的规则** | **如果第一个参数包含 `ArrayBuffer` 或任何持有 `ArrayBuffer` 的值（如 typed array），该 buffer 可以作为第二个参数的数组元素出现；★ 出现了就无复制转移，不出现就复制。** |
> | **动机** | **对承载图像数据的大型 `ArrayBuffer` 而言，这是重要的性能提升。转移后 `ArrayBuffer` 在原线程中变得不可用，从而不存在并发访问其内容的可能。** |

```javascript
let worker = new Worker("worker.js");
let urgentChannel = new MessageChannel();
let urgentPort = urgentChannel.port1;
worker.postMessage({ command: "setUrgentPort", value: urgentChannel.port2 },
                   [ urgentChannel.port2 ]);
// Now we can receive urgent messages from the worker like this
urgentPort.addEventListener("message", handleUrgentMessage);
urgentPort.start();  // Start receiving messages
// And send urgent messages like this
urgentPort.postMessage("test");
```

> [!tip] 双通道设计意图
> **上面这段演示的是"一个普通数据交换通道 + 一个高优先级消息通道"的设计。**
> ★ **另外，`MessageChannel` 也很有用：如果你创建了两个 worker，想让它们直接互相通信，而不必让主线程上的代码在它们之间中转消息。**

##### 15.13.6 Cross-Origin Messaging with `postMessage()`（p554）

> [!abstract] 场景：窗口而不是 worker
> **客户端 JavaScript 中 `postMessage()` 还有另一个用例。它涉及窗口（window）而非 worker，但两种情况有足够的相似性，所以在这里一并描述 `Window` 对象的 `postMessage()` 方法。**

> [!note] 同源与跨源的背景
> - **当文档包含 `<iframe>` 元素时，该元素充当一个内嵌但独立的窗口。代表该 `<iframe>` 的 `Element` 对象有 `contentWindow` 属性，它是内嵌文档的 `Window` 对象。**
> - **对内嵌 iframe 中运行的脚本，`window.parent` 指向包含它的 `Window` 对象。**
> - **当两个窗口显示同源文档时，每个窗口中的脚本都能访问另一个窗口的内容；但当文档来源不同时，浏览器的同源策略阻止一个窗口中的 JavaScript 访问另一个窗口的内容。**

> [!abstract] 两类 `postMessage()` 的对比（★ 高频考点）
> | | **Worker** | **Window** |
> |---|---|---|
> | **第 1 参数** | 任意消息，结构化克隆复制 | 同左 |
> | **第 2 参数** | 要转移（而非复制）的对象数组 | ★ **必需的字符串：目标 origin（protocol + hostname + 可选 port）** |
> | **第 3 参数** | —— | **可选：要转移的对象数组** |
> | **不匹配时** | —— | ★ **传 `"https://good.example.com"` 但实际是 `"https://malware.example.com"` 时，消息不会被投递** |
> | **通配** | —— | **传 `"*"` 表示愿意发给任意来源** |

> [!tip] 接收端的额外信息
> **在窗口或 `<iframe>` 中运行的代码，可以通过定义该窗口的 `onmessage` 属性，或调用 `addEventListener()` 监听 `"message"` 事件来接收消息。和 worker 一样，事件对象的 `data` 属性是被发送的消息。**
> ★ **但投递给窗口的 `"message"` 事件还额外定义了两个属性：**
> - **`source` —— 发送事件的 `Window` 对象，可以用 `event.source.postMessage()` 回信；**
> - **`origin` —— 来源窗口中内容的来源（origin）。★ 这不是消息发送者可以伪造的东西，收到 `"message"` 事件时你通常应当验证它来自你期望的 origin。**

#### 15.14 Example: The Mandelbrot Set（p555）

> [!abstract] 本章"压轴示例"的定位
> **这一章关于客户端 JavaScript 的部分以一个长示例收尾，它演示如何用 worker 与消息传递把计算密集型任务并行化。**
> **但它被写成一个引人入胜的真实 web 应用，同时还演示了本章的许多其他 API，包括：历史管理；`ImageData` 类与 `<canvas>` 的配合使用；键盘、指针和 resize 事件的使用。**
> ★ **它还演示了重要的核心 JavaScript 特性，包括 [[生成器]] 和 [[Promise]] 的高级用法。**

> [!abstract] Mandelbrot 集的定义与计算量（原书给出的具体数字）
> **Mandelbrot 集定义为复平面上这样一些点的集合：把它们经过反复的复数乘法与加法运算后，产生的值的模（magnitude）保持有界。**
> | 数字 | 含义 |
> |---|---|
> | **500×500 图像 = 250,000 个像素** | **必须逐个计算每个像素是否属于该集合** |
> | **每个像素最多重复 1,000 次以上** | **为验证与每个像素关联的值是否保持有界，复数乘法过程可能要重复 1,000 次或更多** |
> | **迭代次数的效果** | **迭代越多 → 集合边界越清晰；迭代越少 → 边界越模糊** |
> | **最多 2.5 亿步复数运算** | **生成一幅高质量 Mandelbrot 图像所需 —— 这就是用 worker 的价值所在** |

> [!info] 建议复习原书图表：第 556 页 - 图 15-16
> **图 15-16 展示了 Mandelbrot 集的一部分。核心结论：集合的轮廓异常复杂，"哪些点属于集合"必须逐像素暴力计算，天然适合切成 tile 交给多个 worker 并行处理。**

> [!abstract] Example 15-14 的两个关键设计（原书逐条点明）
> 1. ★ **worker 创建一个 `ImageData` 对象来表示它正在计算其 Mandelbrot 集归属的矩形像素网格。但它并不在 `ImageData` 里存真正的像素值，而是用一个自定义 typed array 把每个像素当作一个 32 位整数，把每个像素所需的迭代次数存进这个数组。**
>    - **如果对每个像素计算出的复数模大于 4，那么从数学上保证它此后会无界增长，我们称它"逃逸（escaped）"。**
>    - **所以 worker 为每个像素返回的值是"逃逸前的迭代次数"。**
>    - **我们告诉 worker 每个值最多尝试多少次迭代；达到这个最大次数的像素被认为在集合内。**
> 2. ★ **worker 把与 `ImageData` 关联的 `ArrayBuffer` 转移（transfer）回主线程，这样与之关联的内存不需要被复制。**

##### Example 15-14：worker 端代码（p557）

```javascript
// This is a simple worker that receives a message from its parent thread,
// performs the computation described by that message and then posts the
// result of that computation back to the parent thread.
onmessage = function(message) {
    // First, we unpack the message we received:
    //  - tile is an object with width and height properties. It specifies the
    //    size of the rectangle of pixels for which we will be computing
    //    Mandelbrot set membership.
    //  - (x0, y0) is the point in the complex plane that corresponds to the
    //    upper-left pixel in the tile.
    //  - perPixel is the pixel size in both the real and imaginary dimensions.
    //  - maxIterations specifies the maximum number of iterations we will
    //    perform before deciding that a pixel is in the set.
    const {tile, x0, y0, perPixel, maxIterations} = message.data;
    const {width, height} = tile;
    // Next, we create an ImageData object to represent the rectangular array
    // of pixels, get its internal ArrayBuffer, and create a typed array view
    // of that buffer so we can treat each pixel as a single integer instead of
    // four individual bytes. We'll store the number of iterations for each
    // pixel in this iterations array. (The iterations will be transformed into
    // actual pixel colors in the parent thread.)
    const imageData = new ImageData(width, height);
    const iterations = new Uint32Array(imageData.data.buffer);
    // Now we begin the computation. There are three nested for loops here.
    // The outer two loop over the rows and columns of pixels, and the inner
    // loop iterates each pixel to see if it "escapes" or not. The various
    // loop variables are the following:
    // - row and column are integers representing the pixel coordinate.
    // - x and y represent the complex point for each pixel: x + yi.
    // - index is the index in the iterations array for the current pixel.
    // - n tracks the number of iterations for each pixel.
    // - max and min track the largest and smallest number of iterations
    //   we've seen so far for any pixel in the rectangle.
    let index = 0, max = 0, min=maxIterations;
    for(let row = 0, y = y0; row < height; row++, y += perPixel) {
        for(let column = 0, x = x0; column < width; column++, x += perPixel) {
            // For each pixel we start with the complex number c = x+yi.
            // Then we repeatedly compute the complex number z(n+1) based on
            // this recursive formula:
            //    z(0) = c
            //    z(n+1) = z(n)^2 + c
            // If |z(n)| (the magnitude of z(n)) is > 2, then the
            // pixel is not part of the set and we stop after n iterations.
            let n;             // The number of iterations so far
            let r = x, i = y;  // Start with z(0) set to c
            for(n = 0; n < maxIterations; n++) {
                let rr = r*r, ii = i*i; // Square the two parts of z(n).
                if (rr + ii > 4) {      // If |z(n)|^2 is > 4 then
                    break;              // we've escaped and can stop iterating.
                }
                i = 2*r*i + y;          // Compute imaginary part of z(n+1).
                r = rr - ii + x;        // And the real part of z(n+1).
            }
            iterations[index++] = n;    // Remember # iterations for each pixel.
            if (n > max) max = n;       // Track the maximum number we've seen.
            if (n < min) min = n;       // And the minimum as well.
        }
    }
    // When the computation is complete, send the results back to the parent
    // thread. The imageData object will be copied, but the giant ArrayBuffer
    // it contains will be transferred for a nice performance boost.
    postMessage({tile, imageData, min, max}, [imageData.data.buffer]);
};
```

> [!note] 核心公式与循环变量速查
> $$z_0 = c,\qquad z_{n+1} = z_n^2 + c$$
> **令 `r`、`i` 分别为 $z_n$ 的实部与虚部，则：**
> - **实部：`r' = r*r - i*i + x`**
> - **虚部：`i' = 2*r*i + y`**
> - **逃逸判据：`rr + ii > 4`（即 $|z_n|^2 > 4$）**
>
> | 变量 | 含义 |
> |---|---|
> | **`index`** | 当前像素在 `iterations` 数组中的下标 |
> | **`n`** | 当前像素的迭代次数 |
> | **`max` / `min`** | **本矩形区域内见到的最大／最小迭代次数** |

> [!warning] 易错点：模的判据写成了平方
> **注释里说"如果 $|z_n| > 2$ 就停止"，代码里写的是 `if (rr + ii > 4)`。这不是笔误 —— 判断的是模的平方 $>4$，等价于模 $>2$，这样省掉一次 `Math.sqrt()`。**

##### Example 15-15：`Tile` —— 用生成器切分画布（p558）

> [!abstract] `Tile` 的作用
> **`Tile` 类表示画布或图像的一个子矩形。我们用 `Tile` 把画布划分成可以被各个 `Worker` 独立处理的区域。**

```javascript
/*
 * This class represents a subrectangle of a canvas or image. We use Tiles to
 * divide a canvas into regions that can be processed independently by Workers.
 */
class Tile {
    constructor(x, y, width, height) {
        this.x = x;                     // The properties of a Tile object
        this.y = y;                     // represent the position and size
        this.width = width;             // of the tile within a larger
        this.height = height;           // rectangle.
    }
    // This static method is a generator that divides a rectangle of the
    // specified width and height into the specified number of rows and
    // columns and yields numRows*numCols Tile objects to cover the rectangle.
    static *tiles(width, height, numRows, numCols) {
        let columnWidth = Math.ceil(width / numCols);
        let rowHeight = Math.ceil(height / numRows);
        for(let row = 0; row < numRows; row++) {
            let tileHeight = (row < numRows-1)
                ? rowHeight                          // height of most rows
                : height - rowHeight * (numRows-1);  // height of last row
            for(let col = 0; col < numCols; col++) {
                let tileWidth = (col < numCols-1)
                    ? columnWidth                    // width of most columns
                    : width - columnWidth * (numCols-1); // and last column
                yield new Tile(col * columnWidth, row * rowHeight,
                               tileWidth, tileHeight);
            }
        }
    }
}
```

> [!tip] 生成器写法复盘：`static *tiles(...)`
> - **`static *tiles()` 是静态 [[生成器]] 方法，用 `[...Tile.tiles(w, h, ROWS, COLS)]` 展开即可得到全部 tile。**
> - ★ **最后一行／最后一列的尺寸用"总数减去前面各行／列"来算（`height - rowHeight*(numRows-1)`），避免 `Math.ceil()` 带来的取整误差导致覆盖不全或溢出。**

##### Example 15-15：`WorkerPool` —— 把 worker 池封装成 Promise（p558）

> [!abstract] 契约（原书注释原文要点）
> **worker 代码必须：对收到的每条消息做出响应，执行某种计算，然后回发一条带计算结果的消息。**
> | 方法 | 行为 |
> |---|---|
> | **`new WorkerPool(numWorkers, workerSource)`** | **创建指定数量的 worker，为每个挂上 `onmessage` / `onerror`，放进 `idleWorkers` 数组** |
> | **`addWork(work)`** | ★ **返回 `Promise`：有空闲 worker 就立即 `postMessage`，否则入队 `workQueue` 等有 worker 空闲时再发** |
> | **Promise 兑现** | **resolve 为 worker 回发的消息；若 worker 抛出未处理错误则 reject** |

```javascript
class WorkerPool {
    constructor(numWorkers, workerSource) {
        this.idleWorkers = [];       // Workers that are not currently working
        this.workQueue = [];         // Work not currently being processed
        this.workerMap = new Map();  // Map workers to resolve and reject funcs
        // Create the specified number of workers, add message and error
        // handlers and save them in the idleWorkers array.
        for(let i = 0; i < numWorkers; i++) {
            let worker = new Worker(workerSource);
            worker.onmessage = message => {
                this._workerDone(worker, null, message.data);
            };
            worker.onerror = error => {
                this._workerDone(worker, error, null);
            };
            this.idleWorkers[i] = worker;
        }
    }
    // This internal method is called when a worker finishes working, either
    // by sending a message or by throwing an error.
    _workerDone(worker, error, response) {
        // Look up the resolve() and reject() functions for this worker
        // and then remove the worker's entry from the map.
        let [resolver, rejector] = this.workerMap.get(worker);
        this.workerMap.delete(worker);
        // If there is no queued work, put this worker back in
        // the list of idle workers. Otherwise, take work from the queue
        // and send it to this worker.
        if (this.workQueue.length === 0) {
            this.idleWorkers.push(worker);
        } else {
            let [work, resolver, rejector] = this.workQueue.shift();
            this.workerMap.set(worker, [resolver, rejector]);
            worker.postMessage(work);
        }
        // Finally, resolve or reject the promise associated with the worker.
        error === null ? resolver(response) : rejector(error);
    }
    // This method adds work to the worker pool and returns a Promise that
    // will resolve with a worker's response when the work is done. The work
    // is a value to be passed to a worker with postMessage(). If there is an
    // idle worker, the work message will be sent immediately. Otherwise it
    // will be queued until a worker is available.
    addWork(work) {
        return new Promise((resolve, reject) => {
            if (this.idleWorkers.length > 0) {
                let worker = this.idleWorkers.pop();
                this.workerMap.set(worker, [resolve, reject]);
                worker.postMessage(work);
            } else {
                this.workQueue.push([work, resolve, reject]);
            }
        });
    }
}
```

> [!note] 三个数据结构的分工
> | 字段 | 作用 |
> |---|---|
> | **`idleWorkers`** | **栈：有活时 `pop()`，做完时 `push()` 回去** |
> | **`workQueue`** | **队列：存 `[work, resolve, reject]` 三元组，空闲时 `shift()`** |
> | **`workerMap`** | **`Map`：worker → `[resolve, reject]`，这是"回调地狱转 [[Promise]]"的关键桥梁** |

> [!warning] 变量遮蔽（shadowing）细节
> **`_workerDone()` 内部在 `else` 分支里又声明了一次 `let [work, resolver, rejector]`，与函数顶部解构出的 `resolver`/`rejector` 同名但属于内层块级作用域。**
> ★ **语义上仍然正确：顶部解出的那一对用于"当前刚完成的这份工作"，内层解出的那一对用于"马上要派发的下一份工作"。阅读时容易混淆，值得留意。**

##### Example 15-15：`PageState` —— 可序列化进 URL 的状态（p560）

> [!abstract] 状态包含什么、不包含什么
> | 属性 | 含义 |
> |---|---|
> | **`cx` / `cy`** | **复平面中作为图像中心的那个点** |
> | **`perPixel`** | **图像每个像素对应的复数实部／虚部变化量** |
> | **`maxIterations`** | **计算集合的"努力程度"。数值越大计算越多，图像越清晰** |
>
> ★ **注意：画布尺寸不是状态的一部分。给定 `cx`、`cy` 和 `perPixel`，我们只是渲染"当前画布尺寸下能装下的那部分 Mandelbrot 集"。**
> ★ **这类对象被用于 `history.pushState()`，也用于从被收藏或分享的 URL 中读出期望状态。**

```javascript
class PageState {
    // This factory method returns an initial state to display the entire set.
    static initialState() {
        let s = new PageState();
        s.cx = -0.5;
        s.cy = 0;
        s.perPixel = 3/window.innerHeight;
        s.maxIterations = 500;
        return s;
    }
    // This factory method obtains state from a URL, or returns null if
    // a valid state could not be read from the URL.
    static fromURL(url) {
        let s = new PageState();
        let u = new URL(url); // Initialize state from the url's search params.
        s.cx = parseFloat(u.searchParams.get("cx"));
        s.cy = parseFloat(u.searchParams.get("cy"));
        s.perPixel = parseFloat(u.searchParams.get("pp"));
        s.maxIterations = parseInt(u.searchParams.get("it"));
        // If we got valid values, return the PageState object, otherwise null.
        return (isNaN(s.cx) || isNaN(s.cy) || isNaN(s.perPixel)
                || isNaN(s.maxIterations))
            ? null
            : s;
    }
    // This instance method encodes the current state into the search
    // parameters of the browser's current location.
    toURL() {
        let u = new URL(window.location);
        u.searchParams.set("cx", this.cx);
        u.searchParams.set("cy", this.cy);
        u.searchParams.set("pp", this.perPixel);
        u.searchParams.set("it", this.maxIterations);
        return u.href;
    }
}
```

> [!tip] URL 参数缩写对照
> **`cx` → `cx`，`cy` → `cy`，`perPixel` → `pp`，`maxIterations` → `it`。**
> ★ **反序列化用 `parseFloat` / `parseInt` + `isNaN` 四项校验，任何一项非法就返回 `null`，从而回退到 `initialState()`。**
> ⇒ **初值：`cx = -0.5`、`cy = 0`、`perPixel = 3/window.innerHeight`、`maxIterations = 500`。**

##### Example 15-15：`MandelbrotCanvas` —— 主类（p561）

> [!abstract] 并行度常量
> ```javascript
> // These constants control the parallelism of the Mandelbrot set computation.
> // You may need to adjust them to get optimum performance on your computer.
> const ROWS = 3, COLS = 4, NUMWORKERS = navigator.hardwareConcurrency || 2;
> ```
> ★ **`navigator.hardwareConcurrency || 2` 是"按 CPU 核心数开 worker"的惯用写法。**

**① 构造器：装配 + 事件注册 + 从 URL 恢复状态**

```javascript
// This is the main class of our Mandelbrot set program. Simply invoke the
// constructor function with the <canvas> element to render into. The program
// assumes that this <canvas> element is styled so that it is always as big
// as the browser window.
class MandelbrotCanvas {
    constructor(canvas) {
        // Store the canvas, get its context object, and initialize a WorkerPool
        this.canvas = canvas;
        this.context = canvas.getContext("2d");
        this.workerPool = new WorkerPool(NUMWORKERS, "mandelbrotWorker.js");
        // Define some properties that we'll use later
        this.tiles = null;          // Subregions of the canvas
        this.pendingRender = null;  // We're not currently rendering
        this.wantsRerender = false; // No render is currently requested
        this.resizeTimer = null;    // Prevents us from resizing too frequently
        this.colorTable = null;     // For converting raw data to pixel values.

        // Set up our event handlers
        this.canvas.addEventListener("pointerdown", e => this.handlePointer(e));
        window.addEventListener("keydown", e => this.handleKey(e));
        window.addEventListener("resize", e => this.handleResize(e));
        window.addEventListener("popstate", e => this.setState(e.state, false));
        // Initialize our state from the URL or start with the initial state.
        this.state =
            PageState.fromURL(window.location) || PageState.initialState();
        // Save this state with the history mechanism.
        history.replaceState(this.state, "", this.state.toURL());
        // Set the canvas size and get an array of tiles that cover it.
        this.setSize();
        // And render the Mandelbrot set into the canvas.
        this.render();
    }
```

> [!note] 构造器里的 4 个事件 + 状态恢复顺序
> | 事件 | 处理器 | 作用 |
> |---|---|---|
> | **`canvas` 上的 `"pointerdown"`** | **`handlePointer`** | **缩放／平移手势的起点** |
> | **`window` 上的 `"keydown"`** | **`handleKey`** | **Esc / `+` / `-` / `o` / 方向键** |
> | **`window` 上的 `"resize"`** | **`handleResize`** | **防抖 200ms 后改尺寸重渲染** |
> | ★ **`window` 上的 `"popstate"`** | **`this.setState(e.state, false)`** | **第二参数 `false` = 不再次入栈，避免前进／后退时历史被污染** |
>
> **状态恢复：`PageState.fromURL(window.location) || PageState.initialState()`，随后 `history.replaceState(...)` 把状态写进历史（用 `replaceState` 而非 `pushState`，不产生多余历史条目）。**

**② `setSize()`：画布尺寸与 tile 划分**

```javascript
    // Set the canvas size and initialize an array of Tile objects. This
    // method is called from the constructor and also by the handleResize()
    // method when the browser window is resized.
    setSize() {
        this.width = this.canvas.width = window.innerWidth;
        this.height = this.canvas.height = window.innerHeight;
        this.tiles = [...Tile.tiles(this.width, this.height, ROWS, COLS)];
    }
```

**③ `setState()`：改状态 → 重渲染 → 存历史（三合一）**

> [!abstract] 三种调用形态
> | 形态 | 行为 |
> |---|---|
> | **`setState(fn)`** | **第一个参数是函数 → 以 state 对象为参数调用它，由它直接改 state** |
> | **`setState(obj)`** | **第一个参数是对象 → 把它的属性拷进 state 对象** |
> | ★ **`setState(x, false)`** | **第二参数为 `false` 时不保存新状态（响应 `popstate` 事件时就这样调）** |

```javascript
    setState(f, save=true) {
        // If the argument is a function, call it to update the state.
        // Otherwise, copy its properties into the current state.
        if (typeof f === "function") {
            f(this.state);
        } else {
            for(let property in f) {
                this.state[property] = f[property];
            }
        }
        // In either case, start rendering the new state ASAP.
        this.render();
        // Normally we save the new state. Except when we're called with
        // a second argument of false which we do when we get a popstate event.
        if (save) {
            history.pushState(this.state, "", this.state.toURL());
        }
    }
```

**④ `render()`：把 tile 派给 worker 池，`Promise.all` 汇总后上色（核心）**

```javascript
    // This method asynchronously draws the portion of the Mandelbrot set
    // specified by the PageState object into the canvas. It is called by
    // the constructor, by setState() when the state changes, and by the
    // resize event handler when the size of the canvas changes.
    render() {
        // Sometimes the user may use the keyboard or mouse to request renders
        // more quickly than we can perform them. We don't want to submit all
        // the renders to the worker pool. Instead if we're rendering, we'll
        // just make a note that a new render is needed, and when the current
        // render completes, we'll render the current state, possibly skipping
        // multiple intermediate states.
        if (this.pendingRender) {        // If we're already rendering,
            this.wantsRerender = true;   // make a note to rerender later
            return;                      // and don't do anything more now.
        }
        // Get our state variables and compute the complex number for the
        // upper left corner of the canvas.
        let {cx, cy, perPixel, maxIterations} = this.state;
        let x0 = cx - perPixel * this.width/2;
        let y0 = cy - perPixel * this.height/2;
        // For each of our ROWS*COLS tiles, call addWork() with a message
        // for the code in mandelbrotWorker.js. Collect the resulting Promise
        // objects into an array.
        let promises = this.tiles.map(tile => this.workerPool.addWork({
            tile: tile,
            x0: x0 + tile.x * perPixel,
            y0: y0 + tile.y * perPixel,
            perPixel: perPixel,
            maxIterations: maxIterations
        }));
        // Use Promise.all() to get an array of responses from the array of
        // promises. Each response is the computation for one of our tiles.
        // Recall from mandelbrotWorker.js that each response includes the
        // Tile object, an ImageData object that includes iteration counts
        // instead of pixel values, and the minimum and maximum iterations
        // for that tile.
        this.pendingRender = Promise.all(promises).then(responses => {
            // First, find the overall max and min iterations over all tiles.
            // We need these numbers so we can assign colors to the pixels.
            let min = maxIterations, max = 0;
            for(let r of responses) {
                if (r.min < min) min = r.min;
                if (r.max > max) max = r.max;
            }
            // Now we need a way to convert the raw iteration counts from the
            // workers into pixel colors that will be displayed in the canvas.
            // We know that all the pixels have between min and max iterations
            // so we precompute the colors for each iteration count and store
            // them in the colorTable array.
            // If we haven't allocated a color table yet, or if it is no longer
            // the right size, then allocate a new one.
            if (!this.colorTable || this.colorTable.length !== maxIterations+1){
                this.colorTable = new Uint32Array(maxIterations+1);
            }
            // Given the max and the min, compute appropriate values in the
            // color table. Pixels in the set will be colored fully opaque
            // black. Pixels outside the set will be translucent black with higher
            // iteration counts resulting in higher opacity. Pixels with
            // minimum iteration counts will be transparent and the white
            // background will show through, resulting in a grayscale image.
            if (min === max) {                // If all the pixels are the same,
                if (min === maxIterations) {  // Then make them all black
                    this.colorTable[min] = 0xFF000000;
                } else {                      // Or all transparent.
                    this.colorTable[min] = 0;
                }
            } else {
                // In the normal case where min and max are different, use a
                // logarithic scale to assign each possible iteration count an
                // opacity between 0 and 255, and then use the shift left
                // operator to turn that into a pixel value.
                let maxlog = Math.log(1+max-min);
                for(let i = min; i <= max; i++) {
                    this.colorTable[i] =
                        (Math.ceil(Math.log(1+i-min)/maxlog * 255) << 24);
                }
            }
            // Now translate the iteration numbers in each response's
            // ImageData to colors from the colorTable.
            for(let r of responses) {
                let iterations = new Uint32Array(r.imageData.data.buffer);
                for(let i = 0; i < iterations.length; i++) {
                    iterations[i] = this.colorTable[iterations[i]];
                }
            }
            // Finally, render all the imageData objects into their
            // corresponding tiles of the canvas using putImageData().
            // (First, though, remove any CSS transforms on the canvas that may
            // have been set by the pointerdown event handler.)
            this.canvas.style.transform = "";
            for(let r of responses) {
                this.context.putImageData(r.imageData, r.tile.x, r.tile.y);
            }
        })
        .catch((reason) => {
            // If anything went wrong in any of our Promises, we'll log
            // an error here. This shouldn't happen, but this will help with
            // debugging if it does.
            console.error("Promise rejected in render():", reason);
        })
        .finally(() => {
            // When we are done rendering, clear the pendingRender flags
            this.pendingRender = null;
            // And if render requests came in while we were busy, rerender now.
            if (this.wantsRerender) {
                this.wantsRerender = false;
                this.render();
            }
        });
     }
```

> [!abstract] `render()` 的 6 个关键步骤
> | # | 步骤 | 关键代码 |
> |---|---|---|
> | **1** | **合并过快的渲染请求** | **`if (this.pendingRender) { this.wantsRerender = true; return; }`** |
> | **2** | **算左上角复坐标** | **`x0 = cx - perPixel*width/2`；`y0 = cy - perPixel*height/2`** |
> | **3** | **每个 tile 一份工作** | **`this.tiles.map(tile => this.workerPool.addWork({tile, x0: x0+tile.x*perPixel, y0: y0+tile.y*perPixel, perPixel, maxIterations}))`** |
> | **4** | **汇总 + 求全局 min/max** | **`Promise.all(promises).then(responses => {...})`** |
> | **5** | **建 colorTable 并把迭代数换成颜色** | **`colorTable[i] = (Math.ceil(Math.log(1+i-min)/maxlog*255) << 24)`** |
> | **6** | **清 transform 并 `putImageData`** | **`this.context.putImageData(r.imageData, r.tile.x, r.tile.y)`** |

> [!tip] 配色逻辑（三分支，务必记住）
> - **集合内的像素 → 完全不透明黑：`0xFF000000`（最高 8 位是 alpha）**
> - **集合外的像素 → 半透明黑：迭代次数越高越不透明**
> - **迭代次数最低的像素 → 全透明，白色背景透出 ⇒ 整体呈灰度图**
> - ★ **`min === max` 时特判：若等于 `maxIterations` 则全黑，否则全透明**
> - ★ **正常情况用对数刻度映射到 0–255 的 alpha，再用 `<< 24` 移位成像素值**

> [!note] 原书笔误（照录并标注）
> **注释里写的是 "logarithic scale"，应为 "logarithmic"。此为原书拼写笔误，不影响代码。**

**⑤ `handleResize()`：200ms 防抖**

```javascript
    // If the user resizes the window, this function will be called repeatedly.
    // Resizing a canvas and rerendering the Mandlebrot set is an expensive
    // operation that we can't do multiple times a second, so we use a timer
    // to defer handling the resize until 200ms have elapsed since the last
    // resize event was received.
    handleResize(event) {
        // If we were already deferring a resize, clear it.
        if (this.resizeTimer) clearTimeout(this.resizeTimer);
        // And defer this resize instead.
        this.resizeTimer = setTimeout(() => {
            this.resizeTimer = null;  // Note that resize has been handled
            this.setSize();           // Resize canvas and tiles
            this.render();            // Rerender at the new size
        }, 200);
    }
```

**⑥ `handleKey()`：键盘即状态机**

> [!abstract] 按键映射表（★ 复习时对照）
> | 键 | 效果 | 代码要点 |
> |---|---|---|
> | **`Escape`** | **回到初始状态** | **`this.setState(PageState.initialState())`** |
> | **`+`** | **增加迭代次数** | **`s.maxIterations = Math.round(s.maxIterations*1.5)`** |
> | **`-`** | **减少迭代次数** | **`Math.round(s.maxIterations/1.5)`，且 `if (s.maxIterations < 1) s.maxIterations = 1;`** |
> | **`o`** | **缩小（zoom out）** | **`s.perPixel *= 2`** |
> | **`ArrowUp` / `ArrowDown`** | **上／下滚动** | **`s.cy -= / += this.height/10 * s.perPixel`** |
> | **`ArrowLeft` / `ArrowRight`** | **左／右滚动** | **`s.cx -= / += this.width/10 * s.perPixel`** |

```javascript
    handleKey(event) {
        switch(event.key) {
        case "Escape":     // Type Escape to go back to the initial state
            this.setState(PageState.initialState());
            break;
        case "+":          // Type + to increase the number of iterations
            this.setState(s => {
                s.maxIterations = Math.round(s.maxIterations*1.5);
            });
            break;
        case "-":          // Type - to decrease the number of iterations
            this.setState(s => {
                s.maxIterations = Math.round(s.maxIterations/1.5);
                if (s.maxIterations < 1) s.maxIterations = 1;
            });
            break;
        case "o":          // Type o to zoom out
            this.setState(s => s.perPixel *= 2);
            break;
        case "ArrowUp":    // Up arrow to scroll up
            this.setState(s => s.cy -= this.height/10 * s.perPixel);
            break;
        case "ArrowDown":  // Down arrow to scroll down
            this.setState(s => s.cy += this.height/10 * s.perPixel);
            break;
        case "ArrowLeft":  // Left arrow to scroll left
            this.setState(s => s.cx -= this.width/10 * s.perPixel);
            break;
        case "ArrowRight": // Right arrow to scroll right
            this.setState(s => s.cx += this.width/10 * s.perPixel);
            break;
        }
    }
```

**⑦ `handlePointer()`：一个 `pointerdown` 同时判别"点击缩放"与"拖拽平移"**

```javascript
    // This method is called when we get a pointerdown event on the canvas.
    // The pointerdown event might be the start of a zoom gesture (a click or
    // tap) or a pan gesture (a drag). This handler registers handlers for
    // the pointermove and pointerup events in order to respond to the rest
    // of the gesture. (These two extra handlers are removed when the gesture
    // ends with a pointerup.)
    handlePointer(event) {
        // The pixel coordinates and time of the initial pointer down.
        // Because the canvas is as big as the window, these event coordinates
        // are also canvas coordinates.
        const x0 = event.clientX, y0 = event.clientY, t0 = Date.now();
        // This is the handler for move events.
        const pointerMoveHandler = event => {
            // How much have we moved, and how much time has passed?
            let dx=event.clientX-x0, dy=event.clientY-y0, dt=Date.now()-t0;
            // If the pointer has moved enough or enough time has passed that
            // this is not a regular click, then use CSS to pan the display.
            // (We will rerender it for real when we get the pointerup event.)
            if (dx > 10 || dy > 10 || dt > 500) {
                this.canvas.style.transform = `translate(${dx}px, ${dy}px)`;
            }
        };
        // This is the handler for pointerup events
        const pointerUpHandler = event => {
            // When the pointer goes up, the gesture is over, so remove
            // the move and up handlers until the next gesture.
            this.canvas.removeEventListener("pointermove", pointerMoveHandler);
            this.canvas.removeEventListener("pointerup", pointerUpHandler);
            // How much did the pointer move, and how much time passed?
            const dx = event.clientX-x0, dy=event.clientY-y0, dt=Date.now()-t0;
            // Unpack the state object into individual constants.
            const {cx, cy, perPixel} = this.state;
            // If the pointer moved far enough or if enough time passed, then
            // this was a pan gesture, and we need to change state to change
            // the center point. Otherwise, the user clicked or tapped on a
            // point and we need to center and zoom in on that point.
            if (dx > 10 || dy > 10 || dt > 500) {
                // The user panned the image by (dx, dy) pixels.
                // Convert those values to offsets in the complex plane.
                this.setState({cx: cx - dx*perPixel, cy: cy - dy*perPixel});
            } else {
                // The user clicked. Compute how many pixels the center moves.
                let cdx = x0 - this.width/2;
                let cdy = y0 - this.height/2;
                // Use CSS to quickly and temporarily zoom in
                this.canvas.style.transform =
                    `translate(${-cdx*2}px, ${-cdy*2}px) scale(2)`;
                // Set the complex coordinates of the new center point and
                // zoom in by a factor of 2.
                this.setState(s => {
                    s.cx += cdx * s.perPixel;
                    s.cy += cdy * s.perPixel;
                    s.perPixel /= 2;
                });
            }
        };
        // When the user begins a gesture we register handlers for the
        // pointermove and pointerup events that follow.
        this.canvas.addEventListener("pointermove", pointerMoveHandler);
        this.canvas.addEventListener("pointerup", pointerUpHandler);
    }
}
```

> [!abstract] 手势判定的两个阈值 + 两条分支
> **阈值：`dx > 10 || dy > 10 || dt > 500`（位移超过 10px 或持续超过 500ms）。**
> | 分支 | 判定 | 处理 |
> |---|---|---|
> | **平移（pan）** | **超过阈值** | **先用 CSS `translate(dx, dy)` 即时跟手；`pointerup` 时 `setState({cx: cx - dx*perPixel, cy: cy - dy*perPixel})`** |
> | **点击缩放（zoom）** | **未超阈值** | **`cdx = x0 - width/2`、`cdy = y0 - height/2`；先 CSS `translate(-cdx*2, -cdy*2) scale(2)` 做即时反馈，再 `s.cx += cdx*s.perPixel; s.cy += cdy*s.perPixel; s.perPixel /= 2`** |

> [!tip] "先 CSS、后真实渲染"的两级反馈
> **手势进行中用 CSS `transform` 给出零延迟的视觉反馈；真正的结果要等 worker 算完 `render()` 才画。**
> ★ 因此 **`render()` 里第一步就是 `this.canvas.style.transform = ""`**，把这些临时 transform 清掉。

**⑧ 启动代码（自举，HTML 只需一个 `<script>`）**

```javascript
// Finally, here's how we set up the canvas. Note that this JavaScript file
// is self-sufficient. The HTML file only needs to include this one <script>.
let canvas = document.createElement("canvas"); // Create a canvas element
document.body.append(canvas);                  // Insert it into the body
document.body.style = "margin:0";              // No margin for the <body>
canvas.style.width = "100%";                   // Make canvas as wide as body
canvas.style.height = "100%";                  // and as high as the body.
new MandelbrotCanvas(canvas);                  // And start rendering into it!
```

> [!abstract] 本例综合了哪些知识点（复习自查）
> - **[[生成器]]：`static *tiles()`；[[Promise]]：`WorkerPool.addWork()` + `Promise.all` + `finally` 中的 rerender 合并**
> - **[[模块]]／worker：`Worker` + `importScripts`（本例用传统 worker，故 worker 里用 `onmessage =` 全局赋值）**
> - **`postMessage` 的 transfer 第二参数：`[imageData.data.buffer]`**
> - **`ImageData` + `Uint32Array` 视图 + `putImageData()`**
> - **`history.pushState()` / `replaceState()` / `popstate` 的完整历史管理闭环**
> - **键盘、指针（pointer）与 resize 事件 + `setTimeout` 防抖**

#### 15.15 Summary and Suggestions for Further Reading（p568）

> [!abstract] 本章覆盖的 12 项 fundamentals（原书清单）
> | # | 内容 |
> |---|---|
> | 1 | **脚本与 JavaScript [[模块]] 如何被包含进网页，以及它们如何、何时被执行** |
> | 2 | **客户端 JavaScript 的异步、事件驱动编程模型** |
> | 3 | ★ **[[DOM]]：允许 JavaScript 检查并修改它所嵌入的文档的 HTML 内容 —— 这套 DOM API 是所有客户端 JavaScript 编程的核心** |
> | 4 | **JavaScript 如何操纵应用到文档内容的 CSS 样式** |
> | 5 | **JavaScript 如何获得文档元素在浏览器窗口内、以及文档自身的坐标** |
> | 6 | **如何用 Custom Elements 与 Shadow DOM API，结合 JavaScript、HTML、CSS 创建可复用的 UI「Web Components」** |
> | 7 | **如何用 SVG 和 HTML `<canvas>` 元素显示并动态生成图形** |
> | 8 | **如何给网页添加脚本化的音效（录制的与合成的）** |
> | 9 | **JavaScript 如何让浏览器加载新页面、在浏览历史中前进后退，甚至往浏览历史里添加新条目** |
> | 10 | **JavaScript 程序如何用 HTTP 与 WebSocket 协议与 web 服务器交换数据** |
> | 11 | **JavaScript 程序如何在用户浏览器中存储数据** |
> | 12 | **JavaScript 程序如何用 worker 线程达成一种安全的并发形式** |

> [!warning] 原书的诚实声明
> **这是本书最长的一章，但它远不可能覆盖 web 浏览器可用的全部 API。web 平台庞大且在不断演进，本章的目标是介绍最重要的核心 API。**
> ★ **但如果你不知道某个 API 存在，你就不可能去学它 —— 所以接下来的小节用一份"未来值得研究的 web 平台特性"清单来结束本章。**

##### 15.15.1 HTML and CSS（p569）

> [!tip] 先补 HTML/CSS 再追新 API
> **web 建立在三项关键技术之上：HTML、CSS 和 JavaScript。除非你也发展 HTML 与 CSS 的专业能力，否则 JavaScript 的知识只能带你走这么远。**
> - **知道如何用 JavaScript 操纵 HTML 元素和 CSS 样式很重要，但如果你还知道该用哪些 HTML 元素、哪些 CSS 样式，这份知识的价值会大得多。**
> - **建议投入时间掌握工具箱里的其他工具，例如：HTML 表单与 input 元素的复杂行为；CSS 的 flexbox 与 grid 布局模式（极其强大）。**
> - ★ **两个特别值得关注的主题：可访问性 accessibility（含 ARIA 属性）与国际化 internationalization（含从右到左书写方向的支持）。**

##### 15.15.2 Performance（p569）

> [!abstract] Performance API 入口（原书列举）
> | API | 说明 |
> |---|---|
> | **`window.performance`** | **该 API 的主要入口点** |
> | **`performance.now()`** | **高分辨率时间源** |
> | **`performance.mark()` / `performance.measure()`** | **标记代码中的关键点并测量它们之间的耗时** |
> | **`performance.getEntries()`** | **取得调用上述方法创建的 `PerformanceEntry` 对象** |
> | ★ **浏览器自动创建的 `PerformanceEntry`** | **浏览器每次加载新页面或通过网络抓取文件时都会加入自己的 `PerformanceEntry`，其中包含应用网络性能的细粒度时序细节** |
> | **`PerformanceObserver`** | **允许你指定一个函数，在新的 `PerformanceEntry` 对象被创建时被调用** |

> [!note] 前提：**"很难优化你无法测量的东西"**（It is hard to optimize things that you can't measure）。

##### 15.15.3 Security（p569）

> [!abstract] 除 XSS 之外还应掌握的
> - **本章介绍了如何防御跨站脚本（XSS）漏洞的一般思路，但没有深入细节。web 安全是重要话题，值得花时间学习。**
> - ★ **`Content-Security-Policy` HTTP 头 —— 理解 CSP 如何让你要求浏览器限制它授予 JavaScript 代码的能力。**
> - ★ **理解 CORS（跨源资源共享）。**

##### 15.15.4 WebAssembly（p570）

> [!abstract] 要点
> - **WebAssembly（"wasm"）是一种底层虚拟机字节码格式，被设计成能与 web 浏览器中的 JavaScript 解释器良好集成。**
> - **有编译器可以把 C、C++、Rust 程序编译成 WebAssembly 字节码，让这些程序在浏览器里以接近原生的速度运行，且不破坏浏览器沙箱或安全模型。**
> - **WebAssembly 可以导出能被 JavaScript 程序调用的函数。**
> - ★ **典型用例：编译标准 C 语言 zlib 压缩库，让 JavaScript 代码获得高速压缩／解压算法。**
> - **详见 https://webassembly.org**

##### 15.15.5 More Document and Window Features（p570）

> [!abstract] 本章未覆盖的 Window / Document 特性（逐条）
> | 特性 | 说明 |
> |---|---|
> | **`alert()` / `confirm()` / `prompt()`** | **显示简单模态对话框。★ 这些方法会阻塞主线程；`confirm()` 同步返回布尔值，`prompt()` 同步返回用户输入的字符串。不适合生产环境，但适合简单项目与原型。** |
> | **`navigator` / `screen`** | **本章开头顺带提过，它们引用的 `Navigator` 与 `Screen` 对象还有本章未描述、但可能有用的特性** |
> | **`requestFullscreen()` / `document.exitFullscreen()`** | **任意 `Element` 都可请求全屏显示（如 `<video>`、`<canvas>`）；`Document` 的该方法返回正常显示模式** |
> | ★ **`requestAnimationFrame()`** | **接受一个函数，在浏览器准备渲染下一帧时执行它。★ 做视觉改动（尤其是重复的或动画的）时把代码包进 `requestAnimationFrame()`，有助于确保改动被平滑且经浏览器优化地渲染** |
> | **`getSelection()`** | **取得用户选中的文本：`getSelection().toString()`** |
> | **`navigator.clipboard`** | **某些浏览器上提供一个异步 API，用于读写系统剪贴板内容，从而支持与浏览器外应用的复制粘贴交互** |
> | **`contenteditable="true"`** | **鲜为人知：带该属性的 HTML 元素允许其内容被编辑；`document.execCommand()` 为可编辑内容启用富文本编辑特性** |
> | **`MutationObserver`** | **监视文档中被指定元素上或之下的改动。用构造器传入回调函数，再调 `observe()` 指定要监视元素的哪些部分** |
> | ★ **`IntersectionObserver`** | **判定哪些文档元素在屏幕上、哪些接近屏幕。★ 对"随用户滚动按需动态加载内容"的应用尤其有用** |

##### 15.15.6 Events（p571）

> [!abstract] 本章未详述但可能有用的事件
> | 事件／API | 说明 |
> |---|---|
> | **`"online"` / `"offline"`** | **浏览器获得或失去互联网连接时在 `Window` 对象上触发** |
> | **`"visibilitychange"`** | **文档变为可见或不可见（通常是用户切换了标签页）时在 `Document` 上触发；可用 `document.visibilityState` 检查当前是 `"visible"` 还是 `"hidden"`** |
> | **拖放 API** | **涉及 `"dragstart"`、`"dragover"`、`"dragend"`、`"drop"` 等事件。★ 正确使用很棘手，但若想让用户把文件从桌面拖进你的 web 应用，这是必须知道的 API** |
> | **Pointer Lock API** | **隐藏鼠标指针，并把原始鼠标事件作为相对移动量（`movementX` / `movementY`）而非屏幕绝对位置提供。对游戏很有用：在目标元素上调 `requestPointerLock()`** |
> | **Gamepad API** | **`navigator.getGamepads()` 取得已连接的 `Gamepad` 对象；在 `Window` 上监听 `"gamepadconnected"` 事件获知新控制器插入** |

> [!note] 原书笔误（照录并标注）
> **原文写的是 `"visiblitychange"` 与 `navigator.getGame\npads()`（换行断词），正确拼写应为 `"visibilitychange"` 与 `navigator.getGamepads()`。此为原书排版／拼写笔误。**

##### 15.15.7 Progressive Web Apps and Service Workers（p572）

> [!warning] 前提：这些现代 API 通常**只在安全的 HTTPS 连接上工作**
> **值得注意：像这类强大的现代 API 通常被设计成只在安全的 HTTPS 连接上工作。仍在使用 `http://` URL 的网站将无法利用它们。**

> [!abstract] PWA 相关 API
> | 技术 | 说明 |
> |---|---|
> | ★ **`ServiceWorker`** | **一种 worker 线程，能够拦截、检查并响应它所"服务"的 web 应用发出的网络请求。注册后，worker 代码会在浏览器本地存储中持久存在，用户再次访问该网站时被重新激活。★ 可以缓存网络响应（含 JavaScript 代码文件），这意味着使用 service worker 的 web 应用实际上可以把自己"安装"到用户电脑上，实现快速启动与离线使用。资源：https://serviceworke.rs** |
> | **`Cache` API** | **为 service worker 设计（worker 外的普通 JavaScript 代码也可用）。配合 `fetch()` API 定义的 `Request` 与 `Response` 对象，实现 `Request`/`Response` 对的缓存。可缓存脚本与其他资源，并帮助实现离线使用（对移动设备尤为重要）** |
> | **Web Manifest** | **描述 web 应用的 JSON 文件：名称、URL、各种尺寸的图标链接。若你的 web 应用使用 service worker 并通过 `<link rel="manifest">` 引用 `.webmanifest` 文件，浏览器（尤其是移动设备上的）可能会提供把图标加到桌面／主屏的选项** |
> | **Notifications API** | **用移动与桌面设备的原生 OS 通知系统显示通知（可含图片与文本），用户点击通知时你的代码会收到事件。★ 复杂点在于你必须先请求用户许可** |
> | **Push API** | **拥有 service worker（且获得用户许可）的 web 应用可订阅来自服务器的通知，并在应用本身未运行时显示这些通知。让 web 应用在移动端更接近原生应用** |

##### 15.15.8 Mobile Device APIs（p573）

> [!abstract] 移动端 API（★ 原书提醒：其中若干只在 Android 上可用，iOS 不行）
> | API | 说明 |
> |---|---|
> | **Geolocation API** | **（需用户许可）确定用户物理位置。桌面与移动设备（含 iOS）支持良好：`navigator.geolocation.getCurrentPosition()` 请求当前位置；`navigator.geolocation.watchPosition()` 注册位置变化回调** |
> | **`navigator.vibrate()`** | **让移动设备（不含 iOS）振动。通常只在用户手势的响应中被允许，可用于静默反馈"手势已被识别"** |
> | **ScreenOrientation API** | **查询移动设备屏幕当前方向，并可锁定为横屏或竖屏** |
> | **`"devicemotion"` / `"deviceorientation"`** | **在 window 上报告加速度计与磁力计数据，可判断设备如何加速、用户如何在空间中持握它。（★ 这两个事件在 iOS 上可用）** |
> | **Sensor API** | **除 Android 上的 Chrome 外尚未被广泛支持；提供对完整移动设备传感器的访问：加速度计、陀螺仪、磁力计、环境光传感器。可判断用户朝向或检测用户摇动手机** |

##### 15.15.9 Binary APIs（p574）

> [!abstract] 二进制数据链路
> - **Typed array、`ArrayBuffer` 和 `DataView` 类（均在 §11.2 覆盖）使 JavaScript 能处理二进制数据。**
> - **`fetch()` API 让 JavaScript 程序能通过网络加载二进制数据。**
> - ★ **另一个来源是用户本地文件系统的文件。出于安全原因，JavaScript 不能随意读本地文件；但如果用户选择文件上传（`<input type="file">` 表单元素）或用拖放把文件放进你的 web 应用，JavaScript 就能以 `File` 对象访问该文件。**
> - **`File` 是 `Blob` 的子类，是一块数据的不透明表示。可以用 `FileReader` 类异步地把文件内容作为 `ArrayBuffer` 或字符串取出。**
> - ★ **在某些浏览器里可以跳过 `FileReader`，改用 `Blob` 类定义的基于 Promise 的 `text()` 与 `arrayBuffer()` 方法，或用 `stream()` 方法流式访问文件内容。**
> - **`TextEncoder` 与 `TextDecoder` 类帮助在字节与文本之间编解码（尤其是流式二进制数据）。**

##### 15.15.10 Media APIs（p574）

> [!abstract] 媒体采集与传输
> | API | 说明 |
> |---|---|
> | **`navigator.mediaDevices.getUserMedia()`** | **请求访问用户麦克风和／或摄像头的权限，成功得到 `MediaStream` 对象** |
> | **`<video>` 显示** | **把流的 `srcObject` 属性设为该 stream 即可在 `<video>` 标签中显示** |
> | **`drawImage()` 抓帧** | **把视频的静止帧捕获到一个离屏 `<canvas>`，得到一张分辨率较低的照片** |
> | **`MediaRecorder`** | **`getUserMedia()` 返回的音视频流可以被录制并编码为 `Blob`** |
> | **WebRTC** | **更复杂的 API，支持 `MediaStream` 在网络上的收发，例如实现点对点视频会议** |

##### 15.15.11 Cryptography and Related APIs（p574）

> [!abstract] 密码学与凭据／支付
> | API | 说明 |
> |---|---|
> | **`crypto.getRandomValues()`** | **`Window` 对象的 `crypto` 属性暴露该方法，提供密码学安全的伪随机数** |
> | ★ **`crypto.subtle`** | **提供加密、解密、密钥生成、数字签名等方法。★ 这个名字本身就是对所有使用者的警告：正确使用密码学算法很困难，除非你真的知道自己在做什么，否则不要用这些方法。而且这些方法只对运行在通过安全 HTTPS 连接加载的文档中的 JavaScript 代码可用。** |
> | **Credential Management API / Web Authentication API** | **允许 JavaScript 生成、存储、检索公钥（及其他类型）凭据，实现无密码的账号创建与登录。JS 侧主要是 `navigator.credentials.create()` 与 `navigator.credentials.get()`，但服务器端需要大量基础设施配合。尚未被普遍支持，但有可能彻底改变我们登录网站的方式** |
> | **Payment Request API** | **为 web 增加浏览器层面的信用卡支付支持，用户可把支付信息安全地存在浏览器里，不必每次购买都输入卡号。应用创建 `PaymentRequest` 对象并调用其 `show()` 方法向用户展示请求** |

## 第三部分 服务器端 JavaScript with Node

> [!abstract] 第三部分主线（第 16 章，印刷 577-618 页）
> **Node 是"带有到底层操作系统绑定的 JavaScript"**，因此可以用来读写文件、执行子进程、通过网络通信。主线是：**编程模型与并发（16.1/16.2）→ 流与 Buffer（16.3/16.4）→ 文件（16.5）→ 进程（16.6）→ 网络（16.7/16.8）→ 线程（16.11）。**

> [!tip] Node 的三种定位（原书列举）
> 1. **shell 脚本的现代替代品 —— 不必忍受 bash 和其他 Unix shell 那晦涩的语法；**
> 2. **运行"受信任程序"的通用编程语言 —— 不受 web 浏览器施加于不受信任代码的那些安全约束；**
> 3. **编写高效、高并发 web 服务器的流行环境。**

### 第 16 章 Server-Side JavaScript with Node（p577）

> [!abstract] Node 的定义性特征
> ★ **Node 的定义性特征是：由"默认异步的 API"所支撑的单线程、基于事件的并发（single-threaded event-based concurrency）。**
>
> > [!warning] 原书的心理预期提示
> > **如果你用其他语言编过程但没有写过太多 JavaScript，或者你是一个习惯了为 web 浏览器写代码的客户端 JavaScript 程序员，那么使用 Node 会需要一点适应过程 —— 就像任何新的编程语言或环境一样。**

> [!abstract] 本章结构（原书自述）
> **本章开头解释 Node 编程模型，重点是并发、Node 处理流式数据的 API，以及 Node 用于二进制数据的 `Buffer` 类型。**
> **这些初始小节之后是若干小节，重点介绍并演示一些最重要的 Node API，包括用于文件、网络、进程和线程的那些。**
> ★ **一章不足以记录 Node 的全部 API，但作者希望本章能解释足够多的基础，让你用 Node 变得高效，并有信心掌握任何你需要的新 API。**

> [!info] 安装 Node（原书"Installing Node"小节）
> | 平台 | 方式 |
> |---|---|
> | **Windows / macOS** | **访问 https://nodejs.org 下载安装** |
> | **Linux** | **可用常规包管理器安装，或到 https://nodejs.org/en/download 直接下载二进制** |
> | **容器化** | **官方 Node Docker 镜像：https://hub.docker.com** |
>
> - **Node 是开源软件。**
> - ★ **除了 Node 可执行文件，一次 Node 安装还包括 npm —— 一个包管理器，让你轻松访问庞大的 JavaScript 工具与库生态。**
> - ★ **本章的示例只使用 Node 内置的包，不需要 npm 或任何外部库。**
> - **官方文档：https://nodejs.org/api 与 https://nodejs.org/docs/guides（作者评价：组织良好、写得很好）。**

#### 16.1 Node Programming Basics（p578）

> [!abstract] 本节目标
> **快速了解 Node 程序是如何构成的，以及它们如何与操作系统交互。**

##### 16.1.1 Console Output（p578）

> [!tip] 对浏览器程序员的"小意外"
> ★ **在 Node 里，`console.log()` 不只是用于调试，它是 Node 向用户显示消息的最简单方式，更一般地说，是把输出送到 stdout 流的方式。**

```javascript
console.log("Hello World!");
```

> [!note] `console.error()` vs `console.log()`
> | 对比项 | 浏览器 | Node |
> |---|---|---|
> | **视觉区分** | **`console.log()` / `.warn()` / `.error()` 通常在开发者控制台的输出旁显示小图标以表明日志种类** | ★ **Node 不这样做** |
> | **流的区分** | —— | ★ **`console.error()` 写到 stderr 流，因此与 `console.log()` 的输出区分开** |
> | **实用价值** | —— | ★ **如果用 Node 写的程序被设计成把 stdout 重定向到文件或管道，你可以用 `console.error()` 把文本显示到用户能看到的控制台，即使 `console.log()` 打印的文本被隐藏了** |

> [!note] 原书补充
> **有更底层的方式写 stdout，但没有比直接调用 `console.log()` 更花哨或更正式的方式。**

##### 16.1.2 Command-Line Arguments and Environment Variables（p579）

> [!abstract] `process.argv` 与 `process.env`
> **Node 遵循 Unix 约定。Node 程序从字符串数组 `process.argv` 读取命令行参数，也可以从 `process.env` 对象读取环境变量。**

```javascript
console.log(process.argv);
```

```
$ node --trace-uncaught argv.js --arg1 --arg2 filename
[
  '/usr/local/bin/node',
  '/private/tmp/argv.js',
  '--arg1',
  '--arg2',
  'filename'
]
```

> [!note] `process.argv` 的两条要点（★ 高频考点）
> 1. ★ **`process.argv` 的第一和第二个元素永远是完全限定的文件系统路径：Node 可执行文件的路径、以及正在被执行的 JavaScript 文件的路径 —— 即使你输入时并没有那样写。**
> 2. ★ **那些打算给 Node 可执行文件自己解释的命令行参数会被 Node 可执行文件消耗掉，不出现在 `process.argv` 里。（示例中的 `--trace-uncaught` 其实没做什么有用的事，它只是用来演示它不会出现在输出里。）出现在 JavaScript 文件名之后的任何参数（如 `--arg1` 和 `filename`）都会出现在 `process.argv` 中。**

> [!abstract] `process.env`
> **Node 通过 `process.env` 对象提供 Unix 风格的环境变量：该对象的属性名是环境变量名，属性值（始终是字符串）是那些变量的值。**

```
$ node -p -e 'process.env'
{
  SHELL: '/bin/bash',
  USER: 'david',
  PATH: '/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin',
  PWD: '/tmp',
  LANG: 'en_US.UTF-8',
  HOME: '/Users/david',
}
```

> [!tip] `-p` / `-e` 的等价写法
> **可以用 `node -h` 或 `node --help` 查明 `-p` 和 `-e` 命令行参数的作用。作为提示，注意上面那行可以改写成 `node --eval 'process.env' --print`。**
> ⇒ **即 `-e` = `--eval`，`-p` = `--print`。**

##### 16.1.3 Program Life Cycle（p580）

> [!abstract] 生命周期
> **`node` 命令期待一个命令行参数，指定要运行的 JavaScript 代码文件。这个初始文件通常会导入其他 JavaScript 代码模块，也可能定义自己的类和函数。但根本上，Node 是从上到下执行指定文件中的 JavaScript 代码。**

> [!note] 何时退出
> - **有些 Node 程序在执行完文件最后一行代码时就退出。**
> - ★ **但通常，一个 Node 程序会在初始文件执行完之后继续运行很久。Node 程序往往是异步的、基于回调和事件处理器的。**
> - ★ **Node 程序直到「运行完初始文件」且「所有回调都被调用过、没有更多待处理事件」时才退出。一个监听 incoming 网络连接的基于 Node 的服务器程序理论上会永远运行，因为它总在等待更多事件。**

> [!abstract] 三种"终止／异常"路径
> | 情形 | 处理 |
> |---|---|
> | **主动退出** | **程序可以调用 `process.exit()` 强制自己退出** |
> | **用户中断** | **用户通常可以在运行程序的终端窗口里按 Ctrl-C 终止 Node 程序。★ 程序可以通过 `process.on("SIGINT", ()=>{})` 注册信号处理器来忽略 Ctrl-C。** |
> | **未捕获异常** | **如果代码抛出异常且没有 catch 子句捕获它，程序会打印栈追踪并退出。★ 由于 Node 的异步本质，回调或事件处理器中发生的异常必须在本地处理，否则就完全没被处理 —— 这意味着处理程序中异步部分发生的异常是个难题。** |

```javascript
process.setUncaughtExceptionCaptureCallback(e => {
    console.error("Uncaught exception:", e);
});
```

> [!abstract] 未处理的 Promise 拒绝
> **如果程序创建的 Promise 被拒绝且没有 `.catch()` 调用来处理它，会出现类似情形。**
> ★ **从 Node 13 起，这不是导致程序退出的致命错误，但它确实会向控制台打印一条冗长的错误消息。在 Node 未来的某个版本中，未处理的 Promise 拒绝预计会变成致命错误。**
> **如果你不希望未处理的拒绝打印错误消息或终止你的程序，注册一个全局处理器函数：**

```javascript
process.on("unhandledRejection", (reason, promise) => {
    // reason is whatever value would have been passed to a .catch() function
    // promise is the Promise object that rejected
});
```

##### 16.1.4 Node Modules（p581）

> [!tip] 交叉引用
> **第 10 章记录了 JavaScript 模块系统，同时覆盖 Node 模块与 ES6 模块。因为 Node 创建于 JavaScript 拥有模块系统之前，Node 不得不自己造一个。**

> [!abstract] Node 模块系统（CommonJS）
> | 角色 | 代码 |
> |---|---|
> | **导入** | **`require()` 函数** |
> | **导出** | **`exports` 对象或 `module.exports` 属性** |
>
> ★ **这些是 Node 编程模型的基础部分，详见 §10.2。**

> [!abstract] Node 13 的双模块系统（★ 高频考点）
> **Node 13 增加了对标准 ES6 模块的支持，同时也支持基于 require 的模块（Node 称之为 "CommonJS modules"）。两套模块系统并不完全兼容，所以这有点棘手。**
> ★ **Node 需要在加载模块之前就知道：该模块将使用 `require()` 和 `module.exports`，还是将使用 `import` 和 `export`。**
> | 加载为 | Node 会做什么 |
> |---|---|
> | **CommonJS 模块** | **自动定义 `require()` 函数以及标识符 `exports` 和 `module`；★ 不启用 `import` 和 `export` 关键字** |
> | **ES6 模块** | **必须启用 `import` 和 `export` 声明；★ 不得定义 `require`、`module`、`exports` 这些额外标识符** |

> [!abstract] 告诉 Node 模块类型的两种方式
> | 方式 | 规则 |
> |---|---|
> | **① 文件扩展名** | **`.mjs` → Node 总是当作 ES6 模块加载，期待 `import`/`export`，且不提供 `require()` 函数；`.cjs` → Node 总是当作 CommonJS 模块，提供 `require()`，且如果你用 `import` 或 `export` 声明就抛 `SyntaxError`** |
> | **② `package.json` 的 `type` 属性** | **对没有显式 `.mjs`/`.cjs` 扩展名的文件，Node 在该文件所在目录以及各级父目录中查找 `package.json`，找到最近的那个后检查顶层 `type` 属性：`"module"` → ES6 模块；`"commonjs"` → CommonJS 模块** |

> [!warning] 三条易错点
> 1. ★ **你并不需要有 `package.json` 文件才能运行 Node 程序：当找不到该文件（或者找到了但没有 `type` 属性）时，Node 默认使用 CommonJS 模块。**
> 2. **只有当你想在 Node 里用 ES6 模块、又不想用 `.mjs` 扩展名时，`package.json` 这个技巧才成为必需。**
> 3. ★ **因为有海量现存 Node 代码是用 CommonJS 格式写的，Node 允许 ES6 模块用 `import` 关键字加载 CommonJS 模块。但反过来不成立：CommonJS 模块不能用 `require()` 加载 ES6 模块。**

##### 16.1.5 The Node Package Manager（p582）

> [!abstract] npm 的作用
> **安装 Node 时通常也会得到一个名为 `npm` 的程序，即 Node Package Manager，它帮你下载和管理程序所依赖的库。**
> ★ **npm 在项目的根目录中一个名为 `package.json` 的文件里记录这些依赖（以及关于你程序的其他信息）。这个由 npm 创建的 `package.json` 文件正是你要添加 `"type":"module"` 以在项目中使用 ES6 模块的地方。**

> [!note] 原书的范围声明
> **本章不详细覆盖 npm（但见 §17.4 有稍深一点的介绍）。之所以在这里提它，是因为除非你写的程序不使用任何外部库，否则你几乎肯定会用到 npm 或类似工具。**

> [!abstract] 典型流程（以 Express 为例，原书逐步演示）
> | 步骤 | 命令 | 结果 |
> |---|---|---|
> | **1** | **`npm init`** | **npm 询问项目名、版本号等，然后基于你的回答创建一个初始 `package.json` 文件** |
> | **2** | **`npm install express`** | **npm 下载 Express 库及其所有依赖，并把所有包安装到本地 `node_modules/` 目录** |
> | **3** | **`npm install`（他人复用）** | ★ **因为依赖被记录在 `package.json` 里，你可以把代码和 `package.json` 给别人，他们只需输入 `npm install` 即可自动下载并安装程序运行所需的所有库** |

```
$ npm install express
npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN my-server@1.0.0 No description
npm WARN my-server@1.0.0 No repository field.
+ express@4.17.1
added 50 packages from 37 contributors and audited 126 packages in 3.058s
found 0 vulnerabilities
```

> [!tip] `package-lock.json`
> **npm 会创建一个 lockfile（`package-lock.json`），并提示你应当把这个文件提交（commit）进版本控制。**

#### 16.2 Node Is Asynchronous by Default（p583）

> [!abstract] 为什么"默认异步"
> - **JavaScript 是一门通用编程语言，所以完全可能写出做大型矩阵乘法或复杂统计分析这样 CPU 密集的程序。**
> - ★ **但 Node 是为「像网络服务器那样 I/O 密集」的程序而设计和优化的。特别是，Node 被设计成能让人轻松实现高并发服务器，同时处理许多请求。**

> [!warning] Node 为什么不用线程（原书的三点理由）
> 1. ★ **多线程编程 notoriously hard to do correctly，而且难以调试。**
> 2. ★ **线程是相对重量级的抽象：如果你想写一个能处理数百个并发请求的服务器，用数百个线程可能需要令人望而却步的内存量。**
> 3. ⇒ **所以 Node 采用了 web 所用的单线程 JavaScript 编程模型，而这被证明是一个巨大的简化，它让创建网络服务器成为一种常规技能而非玄学。**

> [!info] True Parallelism with Node（原书插述）
> **Node 程序可以运行多个操作系统进程，并且 Node 10 及以后支持 `Worker` 对象（§16.11），那是一种从 web 浏览器借来的线程。**
> - **如果你使用多个进程，或创建一个或多个 `Worker` 线程，并在拥有多于一个 CPU 的系统上运行程序，那么你的程序就不再是单线程的，而是真正并行地执行多条代码流。**
> - ★ **这些技术对 CPU 密集操作很有价值，但对于像服务器这样 I/O 密集的程序并不常用。**
> - ★ **值得注意：Node 的进程与 Worker 避免了典型的多线程编程复杂性，因为进程间与 Worker 间通信是通过消息传递进行的，它们不能轻易地共享内存。**

> [!abstract] Node 如何在保持单线程模型的同时获得高并发
> ★ **Node 通过让它的 API 默认异步且非阻塞来达成高并发，同时维持单线程编程模型。**
> **Node 非常认真地、甚至到了可能让你吃惊的极端程度地贯彻它的非阻塞路线：你可能预期读写网络的函数是异步的，但 Node 走得更远 —— 它为从本地文件系统读写文件也定义了非阻塞的异步函数。**
> ★ **这在你细想时是合理的：Node API 是在硬盘还是旋转式磁盘的时代设计的。**

> [!note] 进一步：连"发起网络连接"、"查询文件修改时间"都是非阻塞的
> **即使在硬盘还是旋转式磁盘的时代 —— 在一次文件操作开始之前，真的会有几毫秒的阻塞式"寻道时间"等着盘片转过来。而在现代数据中心里，"本地"文件系统实际上可能在网络的另一端，网络延迟叠加在磁盘延迟之上。**
> ★ **但即使异步读文件对你来说已经很正常，Node 仍然更进一步：发起网络连接、查看文件修改时间这类函数的默认版本也是非阻塞的。**

##### Error-First Callbacks（p584）

> [!abstract] 为什么回调是"错误优先"
> - **Node API 中有些函数是同步但非阻塞的：它们一路运行到完成并直接返回，从不需要阻塞。但大多数有意思的函数会执行某种输入输出，而它们是异步函数，以便避免哪怕最微小的一点阻塞。**
> - ★ **Node 创建于 JavaScript 拥有 `Promise` 类之前，所以异步 Node API 是基于回调的。（如果你还没读过或已经忘了第 13 章，现在是个跳回去的好时机。）**
> - **一般地，你传给一个异步 Node 函数的最后一个参数是回调。**

> [!warning] error-first 回调的契约（★ 必背）
> | 位置 | 内容 |
> |---|---|
> | **第 1 个参数** | **在没有错误发生时通常为 `null`；如果是 `Error` 对象、甚至是整数错误码或字符串错误消息，那就说明出错了** |
> | **第 2 个参数** | **你调用的原始异步函数所产生的数据或响应；出错时它很可能是 `null`** |
>
> ★ **把错误参数放在第一位的原因是为了让你不可能省略它 —— 你应当总是检查这个参数是否为非空值。**

```javascript
const fs = require("fs");  // Require the filesystem module
// Read a config file, parse its contents as JSON, and pass the
// resulting value to the callback. If anything goes wrong,
// print an error message to stderr and invoke the callback with null
function readConfigFile(path, callback) {
    fs.readFile(path, "utf8", (err, text) => {
        if (err) {    // Something went wrong reading the file
            console.error(err);
            callback(null);
            return;
        }
        let data = null;
        try {
            data = JSON.parse(text);
        } catch(e) {  // Something went wrong parsing the file contents
            console.error(e);
        }
        callback(data);
    });
}
```

> [!abstract] `util.promisify()`：回调 → [[Promise]]
> **Node 早于标准化的 promise，但因为它对自己的 error-first 回调相当一致，所以用 `util.promisify()` 包装器很容易创建其基于回调的 API 的 Promise 版本。**

```javascript
const util = require("util");
const fs = require("fs");  // Require the filesystem module
const pfs = {              // Promise-based variants of some fs functions
    readFile: util.promisify(fs.readFile)
};
function readConfigFile(path) {
    return pfs.readFile(path, "utf-8").then(text => {
        return JSON.parse(text);
    });
}
```

> [!abstract] 再进一步：[[async/await]]
> ```javascript
> async function readConfigFile(path) {
>     let text = await pfs.readFile(path, "utf-8");
>     return JSON.parse(text);
> }
> ```
>
> ★ **`util.promisify()` 包装器能为许多 Node 函数生成 Promise 版本。在 Node 10 及以后，`fs.promises` 对象上有许多预定义的、用于文件系统的基于 Promise 的函数 —— 也就是说上面的 `pfs.readFile()` 可以直接换成 `fs.promises.readFile()`。**

##### Synchronous Variants（p585）

> [!note] Node 的"程序员便利"让步
> **我们说过 Node 的编程模型是默认异步的。但为了方便程序员，Node 确实为它的许多函数定义了阻塞的、同步的变体，尤其是在文件系统模块里。**
> ★ **这些函数的名字通常都以明显的 `Sync` 结尾。**

```javascript
const fs = require("fs");
function readConfigFileSync(path) {
    let text = fs.readFileSync(path, "utf-8");
    return JSON.parse(text);
}
```

> [!tip] 什么时候用 `Sync` 版本是合理的
> **当服务器刚启动、正在读取配置文件时，它还没有在处理网络请求，实际上的并发很少或没有。**
> ⇒ **所以在这种情况下真的没有必要避免阻塞，我们可以安全地使用像 `fs.readFileSync()` 这样的阻塞函数。可以去掉 `async` 和 `await`，写出纯同步版本：它不再调用回调或返回 Promise，而是直接返回解析后的 JSON 值或抛出异常。**

> [!abstract] 事件驱动的异步（第三种形态）
> **除了 error-first 的双参数回调，Node 还有一批 API 使用基于事件的异步，通常用于处理流式数据。稍后会更详细地覆盖 Node 事件。**

##### Event-Based Concurrency（p586）

> [!abstract] 事件循环的工作机制（★ 核心模型，务必能复述）
> **Node 内置的那些非阻塞函数是使用"操作系统版本的回调和事件处理器"来工作的。当你调用其中一个函数时，Node 采取行动让操作启动，然后向操作系统注册某种事件处理器，以便在操作完成时得到通知。你传给 Node 函数的回调被内部存储起来，这样当操作系统把相应的事件发给 Node 时，Node 就能调用你的回调。**
>
> | 步骤 | 说明 |
> |---|---|
> | **1** | **Node 程序启动时运行你让它运行的代码；这段代码大概至少会调用一个非阻塞函数，导致一个回调或事件处理器被注册到操作系统** |
> | **2** | ★ **（如果没有，那你写的是一个同步 Node 程序，Node 到达结尾时直接退出。）** |
> | **3** | **当 Node 到达程序末尾时，它阻塞等待事件发生，届时操作系统让它再次开始运行** |
> | **4** | **Node 把 OS 事件映射到你注册的 JavaScript 回调并调用它** |
> | **5** | **你的回调可能调用更多非阻塞 Node 函数，导致更多 OS 事件处理器被注册** |
> | **6** | **回调运行完后 Node 再次"睡去"，循环重复** |

> [!tip] 为什么这对服务器是高效且有效的
> **对于把大部分时间花在等待输入输出上的 web 服务器和其他 I/O 密集应用，这种基于事件的并发风格既高效又有效。**
> ★ **只要使用非阻塞 API，并且存在某种从网络 socket 到 JavaScript 函数的内部映射（以便这些 socket 上有活动时调用相应函数），一个 web 服务器就能并发处理来自 50 个不同客户端的请求，而不需要 50 个不同的线程。**

#### 16.3 Buffers（p586）

> [!abstract] `Buffer` 是什么
> - **在 Node 中你可能频繁使用的数据类型之一（尤其是从文件或网络读取数据时）是 `Buffer` 类。**
> - **`Buffer` 很像字符串，只是它是字节序列而不是字符序列。**
> - ★ **Node 创建于核心 JavaScript 支持 typed array 之前（见 §11.2），当时没有 `Uint8Array` 来表示无符号字节数组，于是 Node 定义了 `Buffer` 类来填补这个需求。现在 `Uint8Array` 已成为 JavaScript 语言的一部分，★ Node 的 `Buffer` 类是 `Uint8Array` 的子类。**

> [!note] `Buffer` 区别于 `Uint8Array` 的地方
> ★ **它被设计成能与 JavaScript 字符串互操作：buffer 中的字节可以从字符串初始化，也可以转换成字符串。**
> - **字符编码把某个字符集中的每个字符映射到一个整数。给定一段文本字符串和一个字符编码，我们就能把字符串中的字符编码成字节序列；反过来，给定一个（正确编码的）字节序列和一个字符编码，我们能把这些字节解码成字符序列。**
> - ★ **Node 的 `Buffer` 类有执行编码和解码的方法，你可以通过"这些方法期待一个指定所用编码的 encoding 参数"来认出它们。**

> [!abstract] Node 支持的编码（原书逐条）
> | 编码名 | 说明 |
> |---|---|
> | **`"utf8"`** | ★ **未指定编码时的默认值，也是你最可能使用的 Unicode 编码** |
> | **`"utf16le"`** | **两字节 Unicode 字符，小端序。码位高于 `\uffff` 的被编码为一对两字节序列。编码 `"ucs2"` 是它的别名** |
> | **`"latin1"`** | **每字符一字节的 ISO-8859-1 编码，字符集适合许多西欧语言。★ 因为字节与 latin-1 字符之间是一对一映射，这个编码也被称为 `"binary"`** |
> | **`"ascii"`** | **7 位、仅英语的 ASCII 编码，是 `"utf8"` 编码的严格子集** |
> | **`"hex"`** | **把每个字节转换成一对 ASCII 十六进制数字** |
> | **`"base64"`** | **把每三个字节的序列转换成四个 ASCII 字符** |

```javascript
let b = Buffer.from([0x41, 0x42, 0x43]);          // <Buffer 41 42 43>
b.toString()                                      // => "ABC"; default "utf8"
b.toString("hex")                                 // => "414243"
let computer = Buffer.from("IBM3111", "ascii");   // Convert string to Buffer
for(let i = 0; i < computer.length; i++) {        // Use Buffer as byte array
    computer[i]--;                                // Buffers are mutable
}
computer.toString("ascii")                        // => "HAL2000"
computer.subarray(0,3).map(x=>x+1).toString()     // => "IBM"
// Create new "empty" buffers with Buffer.alloc()
let zeros = Buffer.alloc(1024);                   // 1024 zeros
let ones = Buffer.alloc(128, 1);                  // 128 ones
let dead = Buffer.alloc(1024, "DEADBEEF", "hex"); // Repeating pattern of bytes
// Buffers have methods for reading and writing multi-byte values
// from and to a buffer at any specified offset.
dead.readUInt32BE(0)       // => 0xDEADBEEF
dead.readUInt32BE(1)       // => 0xADBEEFDE
dead.readBigUInt64BE(6)    // => 0xBEEFDEADBEEFDEADn
dead.readUInt32LE(1020)    // => 0xEFBEADDE
```

> [!tip] 何时其实不必直接碰 `Buffer`
> **如果你写的 Node 程序真的要操作二进制数据，你会发现自己在大量使用 `Buffer` 类。**
> ★ **但另一方面，如果你只是在处理从文件或网络读出／写入的文本，你可能只会把 `Buffer` 当作数据的一种中间表示。许多 Node API 既能接受字符串也能接受 `Buffer` 对象作为输入或输出。通常，如果你传字符串、或期望返回字符串，你需要指定想用的文本编码名称；如果你这样做了，那么你可能根本不需要使用 `Buffer` 对象。**

#### 16.4 Events and EventEmitter（p588）

> [!abstract] 什么时候用事件而不是回调
> **如前所述，Node 的所有 API 默认都是异步的。对其中许多而言，这种异步采取"操作完成时被调用的双参数 error-first 回调"的形式。但一些更复杂的 API 是事件驱动的。**
> ★ **通常在以下情况如此：API 是围绕一个对象而不是一个函数设计的；或回调函数需要被调用多次；或可能需要多种类型的回调函数。**

> [!note] 例子：`net.Server`
> **一个 `net.Server` 类型的对象是用来接受客户端 incoming 连接的服务器 socket。它在开始监听连接时发出 `"listening"` 事件，每次客户端连接时发出 `"connection"` 事件，被关闭且不再监听时发出 `"close"` 事件。**

```javascript
const EventEmitter = require("events"); // Module name does not match class name
const net = require("net");
let server = new net.Server();          // create a Server object
server instanceof EventEmitter          // => true: Servers are EventEmitters
```

> [!warning] 模块名与类名不一致
> **`require("events")` 的模块名是复数 `events`，而导出的类名是单数 `EventEmitter`。原书在代码注释里特地点明了这一点。**

> [!abstract] 注册／移除监听器
> | 方法 | 作用 |
> |---|---|
> | **`on(eventType, handler)`** | **注册事件处理器；事件类型由名字标识** |
> | **`addListener()`** | **`on()` 的更显式别名** |
> | **`off()` / `removeListener()`** | **移除之前注册的事件监听器** |
> | ★ **`once()`** | **注册一个"首次触发后自动移除"的监听器** |

```javascript
const net = require("net");
let server = new net.Server();          // create a Server object
server.on("connection", socket => {     // Listen for "connection" events
    // Server "connection" events are passed a socket object
    // for the client that just connected. Here we send some data
    // to the client and disconnect.
    socket.end("Hello World", "utf8");
});
```

> [!warning] 三个关键语义（★ 高频考点）
> 1. **调用顺序：** **当某类型事件发生时，Node 调用当前在该 EventEmitter 上为该类型注册的所有处理器函数，顺序是从最先注册到最后注册。**
> 2. ★ **没有并行：** **如果有多个处理器函数，它们在单线程上被依次调用 —— 记住 Node 里没有并行。**
> 3. ★ **事件处理器是同步调用的，不是异步的：** **`emit()` 并不把处理器排队到稍后调用；它一个接一个调用所有已注册的处理器，直到最后一个处理器返回才返回。**
>
> ⇒ **这意味着：当某个内置 Node API 发出事件时，那个 API 基本上是阻塞在你的事件处理器上的。如果你写的事件处理器调用了像 `fs.readFileSync()` 这样的阻塞函数，在你的同步文件读取完成之前不会有进一步的事件处理发生。**
> ⇒ **如果你的程序（如网络服务器）需要保持响应，那么保持事件处理器函数非阻塞且快速就很重要。如果需要在事件发生时做大量计算，通常最好用处理器把该计算异步调度出去（用 `setTimeout()`，见 §11.10）。★ Node 还定义了 `setImmediate()`，它把函数调度为"在所有待处理回调和事件都被处理完之后立即"调用。**

> [!abstract] 自定义事件 API：`emit()`
> **`EventEmitter` 类还定义了 `emit()` 方法，它使已注册的事件处理器函数被调用。这在定义自己的基于事件的 API 时很有用，但在你只是用现成 API 编程时不常用。**
> | 要点 | 说明 |
> |---|---|
> | **第 1 参数** | **必须是事件类型的名字** |
> | **其余参数** | **成为注册的事件处理器函数的参数** |
> | **`this`** | ★ **处理器函数被调用时 `this` 被设为该 EventEmitter 对象本身，这通常很方便。（但记住箭头函数总是使用其定义所在上下文的 `this`，不能被以其他 `this` 值调用。尽管如此，箭头函数常常仍是写事件处理器最方便的方式。）** |
> | **返回值** | **事件处理器函数返回的任何值都被忽略** |
> | ★ **异常** | **如果某个事件处理器函数抛出异常，它会从 `emit()` 调用处向外传播，并阻止在该抛异常的处理器之后注册的任何处理器函数被执行** |

> [!warning] `"error"` 事件的特殊待遇（★ 必背）
> - **回想 Node 基于回调的 API 使用 error-first 回调，且总是检查第一个回调参数看是否出错很重要。对于基于事件的 API，等价物是 `"error"` 事件。**
> - **由于基于事件的 API 常用于网络和其他形式的流式 I/O，它们容易受到不可预测的异步错误的影响，大多数 EventEmitter 都定义了一个在出错时发出的 `"error"` 事件。**
> - ★ **每当你使用基于事件的 API，都应养成注册 `"error"` 事件处理器的习惯。**
> - ★ **`"error"` 事件在 `EventEmitter` 类中得到特殊对待：如果调用 `emit()` 发出 `"error"` 事件，而该事件类型没有注册任何处理器，那么会抛出异常。由于这是异步发生的，你无法在 catch 块中处理该异常，所以这类错误通常会导致程序退出。**

#### 16.5 Streams（p590）

> [!abstract] 为什么需要流：非流式复制文件的两个短板
> ```javascript
> const fs = require("fs");
> // An asynchronous but nonstreaming (and therefore inefficient) function.
> function copyFile(sourceFilename, destinationFilename, callback) {
>     fs.readFile(sourceFilename, (err, buffer) => {
>         if (err) {
>             callback(err);
>         } else {
>             fs.writeFile(destinationFilename, buffer, callback);
>         }
>     });
> }
> ```
> | 短板 | 说明 |
> |---|---|
> | **① 内存** | ★ **它必须分配足够内存一次性把整个文件内容保存在内存里。对某些用例没问题，但如果要复制的文件非常大，或者你的程序高度并发、同时可能有许多个文件在被复制，就会开始出问题。** |
> | **② 时延** | ★ **它在读完旧文件之前不能开始写新文件。** |
>
> > [!note] 原书脚注 1（p590）
> > **Node 定义了一个 `fs.copyFile()` 函数，实践中你会真的用它。**

> [!abstract] 流式算法的核心思想
> **数据"流"进你的程序、被处理、然后流出你的程序。思想是：算法以小块（chunk）处理数据，完整数据集从不同时全部驻留在内存里。**
> ★ **当流式方案可行时，它们更节省内存，也可能更快。**
> ★ **Node 的网络 API 是基于流的，Node 的文件系统模块也定义了读写文件的流式 API，所以在你写的许多 Node 程序里都可能用到流式 API。**

> [!abstract] Node 的四种基本流类型（★ 必背）
> | 类型 | 说明 | 例子 |
> |---|---|---|
> | **Readable** | **数据源。** | **`fs.createReadStream()` 返回的流，可从中读取指定文件的内容；`process.stdin` 是另一个 Readable 流，从标准输入返回数据** |
> | **Writable** | **数据的汇（sink）或目的地。** | **`fs.createWriteStream()` 的返回值：允许分块写入数据，并把全部数据输出到指定文件** |
> | **Duplex** | **把 Readable 流和 Writable 流合并进一个对象。** | ★ **`net.connect()` 及其他 Node 网络 API 返回的 `Socket` 对象。写入 socket → 数据通过网络发往对端计算机；从 socket 读 → 拿到对端写入的数据** |
> | **Transform** | **也可读可写，但与 Duplex 有一个重要区别：★ 写入 Transform 流的数据变成可从同一流读出的（通常以某种转换后的形式）** | **`zlib.createGzip()` 返回一个用 gzip 算法压缩写入数据的 Transform 流；`crypto.createCipheriv()` 返回加密／解密写入数据的 Transform 流** |

> [!note] 缓冲与编码
> - **默认情况下，流读写的是 buffer。**
> - ★ **如果你调用一个 Readable 流的 `setEncoding()` 方法，它会返回解码后的字符串而不是 `Buffer` 对象。**
> - **如果你把字符串写入一个 Writable 流，它会用该 buffer 的默认编码或你指定的编码自动编码。**
> - **Node 的流 API 还支持"对象模式（object mode）"，此时流读写比 buffer 和字符串更复杂的对象。★ Node 的核心 API 都不使用这种对象模式，但你可能在其他库中遇到它。**

> [!abstract] 为什么流 API 复杂（原书的自白）
> - **每个流都有两端：输入与输出，或源头与目的地。基于流的 API 棘手之处在于：流的两端几乎总是以不同的速度流动。**
> - **流实现几乎总包含一个内部 buffer 来保存"已写入但尚未被读取"的数据。缓冲有助于确保请求时有数据可读、写入时有空间存放。★ 但这两件事都无法被保证 —— 基于流的编程的本质就是：读者有时不得不等数据被写入（因为流缓冲为空），写者有时不得不等数据被读出（因为流缓冲已满）。**
> - ★ **在基于线程的并发环境中，流 API 通常有阻塞调用；而在基于事件的并发模型下，阻塞调用没有意义，所以 Node 的流 API 是事件和回调驱动的。与其他 Node API 不同，本章后面描述的方法★没有 "Sync" 版本。**
> - ★ **对 Readable 流，有两套完全不同的 API 可用（它们是多年演进的产物）。尽管复杂，Node 的流 API 值得掌握，因为它们能在你的程序中实现高吞吐 I/O。**

##### 16.5.1 Pipes（p592）

> [!abstract] 最简单的管道
> **有时你需要从一个流读数据，转手就把同样的数据写到另一个流。例如你在写一个服务静态文件目录的简单 HTTP 服务器：需要从文件输入流读数据并写到网络 socket。**
> ★ **与其自己写代码处理读写，你可以简单地把两个 socket 连接成一条"管道（pipe）"，让 Node 替你处理复杂性。只需把 Writable 流传给 Readable 流的 `pipe()` 方法：**

```javascript
const fs = require("fs");
function pipeFileToSocket(filename, socket) {
    fs.createReadStream(filename).pipe(socket);
}
```

```javascript
function pipe(readable, writable, callback) {
    // First, set up error handling
    function handleError(err) {
        readable.close();
        writable.close();
        callback(err);
    }
    // Next define the pipe and handle the normal termination case
    readable
        .on("error", handleError)
        .pipe(writable)
        .on("error", handleError)
        .on("finish", callback);
}
```

> [!tip] 多级管道：用 Transform 做压缩
> **Transform 流与管道配合起来特别有用，可以创建涉及两个以上流的流水线。下面是一个压缩文件的函数：**

```javascript
const fs = require("fs");
const zlib = require("zlib");
function gzip(filename, callback) {
    // Create the streams
    let source = fs.createReadStream(filename);
    let destination = fs.createWriteStream(filename + ".gz");
    let gzipper = zlib.createGzip();
    // Set up the pipeline
    source
        .on("error", callback)   // call callback on read error
        .pipe(gzipper)
        .pipe(destination)
        .on("error", callback)   // call callback on write error
        .on("finish", callback); // call callback when writing is complete
}
```

> [!abstract] 自定义 Transform 流：`GrepStream`（p594）
> **用 `pipe()` 把数据从 Readable 流拷到 Writable 流很容易，但实践中你常常需要在数据"流经"程序时对它做某种处理。一种做法是实现你自己的 Transform 流来做这个处理，这样就不必手动读写流。**
> **下面这个函数的工作方式类似 Unix 的 `grep` 工具：从输入流读取文本行，但只写出匹配指定 [[正则表达式]] 的那些行。**

```javascript
const stream = require("stream");
class GrepStream extends stream.Transform {
    constructor(pattern) {
        super({decodeStrings: false});// Don't convert strings back to buffers
        this.pattern = pattern;       // The regular expression we want to match
        this.incompleteLine = "";     // Any remnant of the last chunk of data
    }
    // This method is invoked when there is a string ready to be
    // transformed. It should pass transformed data to the specified
    // callback function. We expect string input so this stream should
    // only be connected to readable streams that have had
    // setEncoding() called on them.
    _transform(chunk, encoding, callback) {
        if (typeof chunk !== "string") {
            callback(new Error("Expected a string but got a buffer"));
            return;
        }
        // Add the chunk to any previously incomplete line and break
        // everything into lines
        let lines = (this.incompleteLine + chunk).split("\n");
        // The last element of the array is the new incomplete line
        this.incompleteLine = lines.pop();
        // Find all matching lines
        let output = lines                     // Start with all complete lines,
            .filter(l => this.pattern.test(l)) // filter them for matches,
            .join("\n");                       // and join them back up.
        // If anything matched, add a final newline
        if (output) {
            output += "\n";
        }
        // Always call the callback even if there is no output
        callback(null, output);
    }
    // This is called right before the stream is closed.
    // It is our chance to write out any last data.
    _flush(callback) {
        // If we still have an incomplete line, and it matches
        // pass it to the callback
        if (this.pattern.test(this.incompleteLine)) {
            callback(null, this.incompleteLine + "\n");
        }
    }
}
// Now we can write a program like 'grep' with this class.
let pattern = new RegExp(process.argv[2]); // Get a RegExp from command line.
process.stdin                              // Start with standard input,
    .setEncoding("utf8")                   // read it as Unicode strings,
    .pipe(new GrepStream(pattern))         // pipe it to our GrepStream,
    .pipe(process.stdout)                  // and pipe that to standard out.
    .on("error", () => process.exit());    // Exit gracefully if stdout closes.
```

> [!note] `GrepStream` 的三个要点
> | 要点 | 说明 |
> |---|---|
> | **`super({decodeStrings: false})`** | ★ **不要把字符串转回 buffer —— 本流期待字符串输入，因此只能连接到调用过 `setEncoding()` 的可读流** |
> | **`incompleteLine`** | ★ **块（chunk）几乎不可能正好在换行处结束，所以每个块末尾大概率有一段不完整的行；用 `this.incompleteLine` 跨块拼接** |
> | **`_flush()`** | **流即将关闭前被调用，是写出最后一段数据的机会** |

##### 16.5.2 Asynchronous Iteration（p595）

> [!abstract] Node 12+ 的更好选择
> ★ **在 Node 12 及以后，Readable 流是异步迭代器，这意味着在一个 async 函数中你可以用 `for/await` 循环从流里读取字符串或 `Buffer` 块，代码结构看起来和同步代码一样。（更多关于异步迭代器和 `for/await` 循环见 §13.4。）**
> **使用异步迭代器几乎和使用 `pipe()` 方法一样容易，而且当你需要以某种方式处理读到的每个块时，它可能更容易。**

```javascript
// Read lines of text from the source stream, and write any lines
// that match the specified pattern to the destination stream.
async function grep(source, destination, pattern, encoding="utf8") {
    // Set up the source stream for reading strings, not Buffers
    source.setEncoding(encoding);
    // Set an error handler on the destination stream in case standard
    // output closes unexpectedly (when piping output to `head`, e.g.)
    destination.on("error", err => process.exit());
    // The chunks we read are unlikely to end with a newline, so each will
    // probably have a partial line at the end. Track that here
    let incompleteLine = "";
    // Use a for/await loop to asynchronously read chunks from the input stream
    for await (let chunk of source) {
        // Split the end of the last chunk plus this one into lines
        let lines = (incompleteLine + chunk).split("\n");
        // The last line is incomplete
        incompleteLine = lines.pop();
        // Now loop through the lines and write any matches to the destination
        for(let line of lines) {
            if (pattern.test(line)) {
                destination.write(line + "\n", encoding);
            }
        }
    }
    // Finally, check for a match on any trailing text.
    if (pattern.test(incompleteLine)) {
        destination.write(incompleteLine + "\n", encoding);
    }
}
let pattern = new RegExp(process.argv[2]);   // Get a RegExp from command line.
grep(process.stdin, process.stdout, pattern) // Call the async grep() function.
    .catch(err => {                          // Handle asynchronous exceptions.
        console.error(err);
        process.exit();
    });
```

> [!tip] 与 `GrepStream` 版本的对比
> | | **Transform 流版（16.5.1）** | **异步迭代版（16.5.2）** |
> |---|---|---|
> | **核心** | **`class GrepStream extends stream.Transform`，实现 `_transform` + `_flush`** | **`async function grep()` + `for await (let chunk of source)`** |
> | **跨块残行** | **实例字段 `this.incompleteLine`** | **局部变量 `incompleteLine`** |
> | **收尾** | **`_flush()` 回调里写出最后一行** | **循环结束后 `if (pattern.test(incompleteLine))` 补写** |
> | **依赖** | **`process.stdin.setEncoding("utf8").pipe(new GrepStream(pattern)).pipe(process.stdout)`** | **`grep(process.stdin, process.stdout, pattern).catch(...)`** |

##### 16.5.3 Writing to Streams and Handling Backpressure（p596）

> [!abstract] `write()` 的三个参数
> | 位置 | 内容 |
> |---|---|
> | **第 1 参数** | **buffer 或字符串。★ 传 buffer 则其字节被直接写出；传字符串则会先被编码成字节 buffer 再写出。（对象流期待其他种类的对象，但超出本章范围。）** |
> | **第 2 参数（可选）** | **编码名** |
> | **第 3 参数（可选）** | **回调函数，在数据真正被写出、不再位于 Writable 流内部缓冲中时被调用。（出错时也可能被调用，但不保证。★ 应在 Writable 流上注册 `"error"` 事件处理器来检测错误。）** |
>
> **Writable 流有一个默认编码，用于你给 `write()` 只传一个字符串时。默认编码通常是 `"utf8"`，但你可以在 Writable 流上调用 `setDefaultEncoding()` 显式设置。**

> [!warning] `write()` 的返回值 = 背压信号（★ 核心考点）
> - **当你对流调用 `write()` 时，它总会接受并缓冲你传的数据块。**
> - ★ **如果内部缓冲尚未满，它返回 `true`；如果缓冲现在已满或过满，它返回 `false`。**
> - **这个返回值是建议性的，你可以忽略它 —— 如果你一直调用 `write()`，Writable 流会按需扩大其内部缓冲。★ 但记住：一开始使用流 API 的理由就是避免"同时在内存里保存大量数据"的代价。**
> - ★ **`write()` 返回 `false` 是一种背压（backpressure）：流在告诉你，你写数据的速度快过它能处理的速度。**
> - ★ **对这种背压的正确响应是：停止调用 `write()`，直到该流发出 `"drain"` 事件，表示缓冲里又有空间了。**

```javascript
function write(stream, chunk, callback) {
    // Write the specified chunk to the specified stream
    let hasMoreRoom = stream.write(chunk);
    // Check the return value of the write() method:
    if (hasMoreRoom) {                  // If it returned true, then
        setImmediate(callback);         // invoke callback asynchronously.
    } else {                            // If it returned false, then
        stream.once("drain", callback); // invoke callback on drain event.
    }
}
```

> [!tip] 为什么 `pipe()` 如此吸引人
> **有时可以连续多次调用 `write()`、有时又必须在两次写入之间等待一个事件，这让算法写起来很别扭。★ 这是使用 `pipe()` 方法如此吸引人的原因之一：用 `pipe()` 时 Node 会自动替你处理背压。**

> [!abstract] Promise 版 `write()` + `copy()`（正确处理的范例）
> ```javascript
> // This function writes the specified chunk to the specified stream and
> // returns a Promise that will be fulfilled when it is OK to write again.
> // Because it returns a Promise, it can be used with await.
> function write(stream, chunk) {
>     // Write the specified chunk to the specified stream
>     let hasMoreRoom = stream.write(chunk);
>     if (hasMoreRoom) {                     // If buffer is not full, return
>         return Promise.resolve(null);      // an already resolved Promise object
>     } else {
>         return new Promise(resolve => {    // Otherwise, return a Promise that
>             stream.once("drain", resolve); // resolves on the drain event.
>         });
>     }
> }
> // Copy data from the source stream to the destination stream
> // respecting backpressure from the destination stream.
> // This is much like calling source.pipe(destination).
> async function copy(source, destination) {
>     // Set an error handler on the destination stream in case standard
>     // output closes unexpectedly (when piping output to `head`, e.g.)
>     destination.on("error", err => process.exit());
>     // Use a for/await loop to asynchronously read chunks from the input stream
>     for await (let chunk of source) {
>         // Write the chunk and wait until there is more room in the buffer.
>         await write(destination, chunk);
>     }
> }
> // Copy standard input to standard output
> copy(process.stdin, process.stdout);
> ```

> [!warning] 不处理背压的安全后果（原书的郑重警告）
> ★ **未能响应背压会导致你的程序使用超出应有的内存 —— 当 Writable 流的内部缓冲溢出并越变越大时。**
> ★ **如果你在写网络服务器，这可能成为一个可被远程利用的安全问题：假设你写了一个通过网络投递文件的 HTTP 服务器，但你既没用 `pipe()`，也没花时间处理 `write()` 方法的背压。攻击者可以写一个 HTTP 客户端，发起对大文件（如图片）的请求，但从不真正读取请求体。由于客户端不通过网络读取数据，而服务器又不响应背压，服务器上的缓冲就会溢出。只要攻击者发起足够多的并发连接，这就可能演变成拖慢甚至搞垮服务器的拒绝服务攻击。**
>
> > [!note] 顺带一提
> > **前面那个 `async grep()` 函数就没有处理背压；上面这个 `async copy()` 函数示范了如何正确处理。**

##### 16.5.4 Reading Streams with Events（p598）

> [!warning] 两套事件 API，不能混用
> ★ **Node 的可读流有两种模式，每种都有自己的读取 API。如果你在程序中不能用管道或异步迭代，你就需要在这两套基于事件的 API 中挑一套。重要的是：只用其中一套，不要把两套 API 混着用。**

> [!abstract] Flowing mode（流动模式，p598）
> | 要点 | 说明 |
> |---|---|
> | **机制** | **当可读数据到达时，它立即以 `"data"` 事件的形式被发出。读取只需注册 `"data"` 事件处理器，流会在块（buffer 或字符串）可用时立刻推送给你** |
> | **无需 `read()`** | ★ **在流动模式下不需要调用 `read()` 方法：你只需要处理 `"data"` 事件** |
> | **如何进入** | ★ **新建的流并不处于流动模式。注册一个 `"data"` 事件处理器会把流切换到流动模式。方便的是，这意味着在你注册第一个 `"data"` 事件处理器之前，流不会发出 `"data"` 事件。** |
> | **背压** | ★ **如果 `write()` 返回 `false` 表示写缓冲已满，你可以在 Readable 流上调用 `pause()` 暂时停止 data 事件；然后当从 Writable 流收到 `"drain"` 事件时，调用 `resume()` 让 `"data"` 事件重新流动** |
> | **结束／错误** | **流到达末尾时发出 `"end"` 事件（表示再也不会有 `"data"` 事件）；出错时发出 `"error"` 事件** |

```javascript
const fs = require("fs");
// A streaming file copy function, using "flowing mode".
// Copies the contents of the named source file to the named destination file.
// On success, invokes the callback with a null argument. On error,
// invokes the callback with an Error object.
function copyFile(sourceFilename, destinationFilename, callback) {
    let input = fs.createReadStream(sourceFilename);
    let output = fs.createWriteStream(destinationFilename);
    input.on("data", (chunk) => {          // When we get new data,
        let hasRoom = output.write(chunk); // write it to the output stream.
        if (!hasRoom) {                    // If the output stream is full
            input.pause();                 // then pause the input stream.
        }
    });
    input.on("end", () => {                // When we reach the end of input,
        output.end();                      // tell the output stream to end.
    });
    input.on("error", err => {             // If we get an error on the input,
        callback(err);                     // call the callback with the error
        process.exit();                    // and quit.
    });
    output.on("drain", () => {             // When the output is no longer full,
        input.resume();                    // resume data events on the input
    });
    output.on("error", err => {            // If we get an error on the output,
        callback(err);                     // call the callback with the error
        process.exit();                    // and quit.
    });
    output.on("finish", () => {            // When output is fully written
        callback(null);                    // call the callback with no error.
    });
}
// Here's a simple command-line utility to copy files
let from = process.argv[2], to = process.argv[3];
console.log(`Copying file ${from} to ${to}...`);
copyFile(from, to, err => {
    if (err) {
        console.error(err);
    } else {
        console.log("done.");
    }
});
```

> [!tip] 6 个事件协同（背压闭环）
> **`input.on("data")` → `output.write()` → 返回 `false` 则 `input.pause()` → `output.on("drain")` → `input.resume()`；另有 `input.on("end")` → `output.end()`；`output.on("finish")` → `callback(null)`；两侧 `"error"` 都回调并退出。**
> ★ **原书承认：用一次 `pipe()` 调用来实现会更容易，这里只是作为"多个事件处理器如何协同数据流"的有用示范。**

> [!abstract] Paused mode（暂停模式，p600）
> | 要点 | 说明 |
> |---|---|
> | **默认模式** | ★ **这是流启动时所处的模式。如果你从不注册 `"data"` 事件处理器、也从不调用 `pipe()` 方法，那么 Readable 流就保持暂停模式** |
> | **拉取式** | **流不会以 `"data"` 事件的形式把数据推给你；你显式调用其 `read()` 方法把数据拉出来** |
> | **`read()`** | ★ **这不是阻塞调用；如果流上没有可读数据，它返回 `null`** |
> | **`"readable"` 事件** | **暂停模式下的 Readable 流在有数据可读时发出 `"readable"` 事件。你的代码应调用 `read()` 读取** |
> | ★ **必须循环读到 `null`** | **你必须循环反复调用 `read()` 直到它返回 `null`。★ 必须像这样把流的缓冲完全抽干，才能在未来触发新的 `"readable"` 事件。如果你在仍有可读数据时停止调用 `read()`，你将不会再得到另一个 `"readable"` 事件，你的程序很可能会挂起。** |
> | **`"end"` / `"error"`** | **和流动模式一样发出** |
> | **何时不合适** | ★ **如果你在写一个从 Readable 流读数据并写到 Writable 流的程序，暂停模式可能不是好选择 —— 为了正确处理背压，你只想在"输入流可读"且"输出流没有积压"时才读，而这在暂停模式下意味着读写直到 `read()` 返回 `null` 或 `write()` 返回 `false`，然后在 `readable` 或 `drain` 事件上重新开始读写。这不优雅，此时流动模式（或管道）通常更容易。** |

```javascript
const fs = require("fs");
const crypto = require("crypto");
// Compute a sha256 hash of the contents of the named file and pass the
// hash (as a string) to the specified error-first callback function.
function sha256(filename, callback) {
    let input = fs.createReadStream(filename); // The data stream.
    let hasher = crypto.createHash("sha256");  // For computing the hash.
    input.on("readable", () => {         // When there is data ready to read
        let chunk;
        while(chunk = input.read()) {    // Read a chunk, and if non-null,
            hasher.update(chunk);        // pass it to the hasher,
        }                                // and keep looping until not readable
    });
    input.on("end", () => {              // At the end of the stream,
        let hash = hasher.digest("hex"); // compute the hash,
        callback(null, hash);            // and pass it to the callback.
    });
    input.on("error", callback);         // On error, call callback
}
// Here's a simple command-line utility to compute the hash of a file
sha256(process.argv[2], (err, hash) => { // Pass filename from command line.
    if (err) {                           // If we get an error
        console.error(err.toString());   // print it as an error.
    } else {                             // Otherwise,
        console.log(hash);               // print the hash string.
    }
});
```

> [!note] 原书提示
> **在 Node 12 及以后，用 `for/await` 循环来写这个函数会更简单。**

#### 16.6 Process, CPU, and Operating System Details（p601）

> [!abstract] `process` 对象的属性与函数（原书逐条，★ 无需 `require()`）
> ```javascript
> process.argv            // An array of command-line arguments.
> process.arch            // The CPU architecture: "x64", for example.
> process.cwd()           // Returns the current working directory.
> process.chdir()         // Sets the current working directory.
> process.cpuUsage()      // Reports CPU usage.
> process.env             // An object of environment variables.
> process.execPath        // The absolute filesystem path to the node executable.
> process.exit()          // Terminates the program.
> process.exitCode        // An integer code to be reported when the program exits.
> process.getuid()        // Return the Unix user id of the current user.
> process.hrtime.bigint() // Return a "high-resolution" nanosecond timestamp.
> process.kill()          // Send a signal to another process.
> process.memoryUsage()   // Return an object with memory usage details.
> process.nextTick()      // Like setImmediate(), invoke a function soon.
> process.pid             // The process id of the current process.
> process.ppid            // The parent process id.
> process.platform        // The OS: "linux", "darwin", or "win32", for example.
> process.resourceUsage() // Return an object with resource usage details.
> process.setuid()        // Sets the current user, by id or name.
> process.title           // The process name that appears in `ps` listings.
> process.umask()         // Set or return the default permissions for new files.
> process.uptime()        // Return Node's uptime in seconds.
> process.version         // Node's version string.
> process.versions        // Version strings for the libraries Node depends on.
> ```

> [!abstract] `os` 模块（★ 与 `process` 不同，需要显式 `require()`）
> ```javascript
> const os = require("os");
> os.arch()              // Returns CPU architecture. "x64" or "arm", for example.
> os.constants           // Useful constants such as os.constants.signals.SIGINT.
> os.cpus()              // Data about system CPU cores, including usage times.
> os.endianness()        // The CPU's native endianness "BE" or "LE".
> os.EOL                 // The OS native line terminator: "\n" or "\r\n".
> os.freemem()           // Returns the amount of free RAM in bytes.
> os.getPriority()       // Returns the OS scheduling priority of a process.
> os.homedir()           // Returns the current user's home directory.
> os.hostname()          // Returns the hostname of the computer.
> os.loadavg()           // Returns the 1, 5, and 15-minute load averages.
> os.networkInterfaces() // Returns details about available network. connections.
> os.platform()          // Returns OS: "linux", "darwin", or "win32", for example.
> os.release()           // Returns the version number of the OS.
> os.setPriority()       // Attempts to set the scheduling priority for a process.
> os.tmpdir()            // Returns the default temporary directory.
> os.totalmem()          // Returns the total amount of RAM in bytes.
> os.type()              // Returns OS: "Linux", "Darwin", or "Windows_NT", e.g.
> os.uptime()            // Returns the system uptime in seconds.
> os.userInfo()          // Returns uid, username, home, and shell of current user.
> ```
>
> > [!note] 原书的定位说明
> > **全局 `Process` 对象有许多有用的属性和函数，通常与当前运行的 Node 进程的状态有关。完整细节请查 Node 文档，但上面这些是你应当知道的。**
> > **`"os"` 模块（与 `process` 不同，需要用 `require()` 显式加载）提供对 Node 所在计算机和操作系统的类似的底层细节的访问。你可能永远不需要用到其中任何一项功能，但值得知道 Node 让它们可用。**

#### 16.7 Working with Files（p603）

> [!abstract] `fs` 模块的定位与"变体命名学"（★ 高频考点）
> - **Node 的 `"fs"` 模块是用于处理文件和目录的全面 API，由 `"path"` 模块补充，后者定义了处理文件和目录名的实用函数。**
> - **`"fs"` 模块包含少量用于轻松读、写、复制文件的高层函数。但模块中大多数函数是对 Unix 系统调用（及其 Windows 等价物）的底层 JavaScript 绑定。**
> - ★ **如果你以前用过底层文件系统调用（用 C 或其他语言），Node API 对你来说会很熟悉；如果没有，你可能会觉得 `"fs"` API 的部分内容简洁得有些反直觉。例如：删除文件的函数叫 `unlink()`。**

> [!abstract] `"fs"` 模块的三/四种变体命名规则
> | 前缀／后缀 | 含义 | 例子 |
> |---|---|---|
> | **基础名** | **非阻塞、基于回调、异步** | **`fs.readFile()`** |
> | **`...Sync`** | ★ **同步阻塞变体** | **`fs.readFileSync()`** |
> | **`fs.promises.*`** | ★ **Node 10 及以后的基于 Promise 的异步变体** | **`fs.promises.readFile()`** |
> | **`f` 前缀** | ★ **第一个参数改为整数"文件描述符（file descriptor）"而不是路径** | **`fs.truncate()`（按路径）vs `fs.ftruncate()`（按 fd）** |
> | **`l` 前缀** | ★ **不跟随符号链接，而是直接作用于符号链接本身** | **`fs.lstat()` 等** |
>
> - **大多数 `"fs"` 函数的第一个参数是字符串，指定要操作的文件的路径（文件名加可选的目录名）。**
> - **`FileHandle` 类是基于 Promise 的 API 中"文件描述符"的等价物：`fs.promises.open()` 返回的 Promise 兑现为一个 `FileHandle` 对象。**

##### 16.7.1 Paths, File Descriptors, and FileHandles（p603）

> [!abstract] 处理路径的三个陷阱（原书列举）
> 1. **不同操作系统用不同字符分隔目录名；**
> 2. **拼接路径时很容易不小心把分隔符写成双份；**
> 3. **`../` 父目录路径片段需要特殊处理。**

```javascript
// Some important paths
process.cwd()      // Absolute path of the current working directory.
__filename         // Absolute path of the file that holds the current code.
__dirname          // Absolute path of the directory that holds __filename.
os.homedir()       // The user's home directory.
const path = require("path");
path.sep                         // Either "/" or "\" depending on your OS
// The path module has simple parsing functions
let p = "src/pkg/test.js";       // An example path
path.basename(p)                 // => "test.js"
path.extname(p)                  // => ".js"
path.dirname(p)                  // => "src/pkg"
path.basename(path.dirname(p))   // => "pkg"
path.dirname(path.dirname(p))    // => "src"
// normalize() cleans up paths:
path.normalize("a/b/c/../d/")    // => "a/b/d/": handles ../ segments
path.normalize("a/./b")          // => "a/b": strips "./" segments
path.normalize("//a//b//")       // => "/a/b/": removes duplicate /
// join() combines path segments, adding separators, then normalizes
path.join("src", "pkg", "t.js")  // => "src/pkg/t.js"
// resolve() takes one or more path segments and returns an absolute
// path. It starts with the last argument and works backward, stopping
// when it has built an absolute path or resolving against process.cwd().
path.resolve()                   // => process.cwd()
path.resolve("t.js")             // => path.join(process.cwd(), "t.js")
path.resolve("/tmp", "t.js")     // => "/tmp/t.js"
path.resolve("/a", "/b", "t.js") // => "/b/t.js"
```

> [!warning] 三条易错点
> 1. ★ **`path.normalize()` 只是一个字符串操作函数，无法访问真实的文件系统。`fs.realpath()` / `fs.realpathSync()` 才执行"感知文件系统"的规范化：它们解析符号链接，并相对于当前工作目录解释相对路径名。**
> 2. ★ **上面示例假定代码运行在基于 Unix 的操作系统上、`path.sep` 是 `"/"`。如果你想即使在 Windows 上也用 Unix 风格路径，就用 `path.posix` 而不是 `path`；反过来想在 Unix 上用 Windows 路径，用 `path.win32`。`path.posix` 与 `path.win32` 定义了与 `path` 本身相同的属性和函数。**
> 3. ★ **`path.resolve("/a", "/b", "t.js")` 得到 `"/b/t.js"` —— 因为 `resolve()` 从最后一个参数往前倒着处理，一旦构造出绝对路径就停止。**

> [!abstract] 文件描述符（File Descriptor）
> - **`"fs"` 模块中有些函数期待文件描述符而不是文件名。文件描述符是用作"打开的"文件的 OS 级引用的整数。**
> - **你可以调用 `fs.open()`（或 `fs.openSync()`）为给定名字取得一个描述符。**
> - ★ **进程同时只能打开有限数量的文件，所以用完后调用 `fs.close()` 关闭文件描述符很重要。**
> - **如果你想使用最低层的 `fs.read()` 和 `fs.write()` 函数（它们允许你在文件内跳来跳去、在不同时间读写文件的不同部分），就需要打开文件。**
> - ★ **`"fs"` 模块中还有其他使用文件描述符的函数，但它们都有基于名字的版本；只有当你本来就要打开文件来读或写时，用基于描述符的函数才真正说得通。**

> [!tip] `FileHandle`（Promise API 的等价物）
> **在 `fs.promises` 定义的基于 Promise 的 API 中，`fs.open()` 的等价物是 `fs.promises.open()`，它返回一个兑现为 `FileHandle` 对象的 Promise。这个 `FileHandle` 对象起的正是文件描述符的作用。**
> ★ **同样地，除非你需要使用 `FileHandle` 最低层的 `read()` 和 `write()` 方法，否则真没有理由创建一个。而如果你确实创建了 `FileHandle`，记得用完调用它的 `close()` 方法。**

##### 16.7.2 Reading Files（p605）

> [!abstract] 三种读法
> | 方式 | 适用 | 代码 |
> |---|---|---|
> | **① 一次性全读** | **文件很小，或内存占用与性能不是最高优先级** | **`fs.readFileSync()` / `fs.readFile()` / `fs.promises.readFile()`** |
> | **② 流式读** | ★ **能顺序处理文件内容，且不需要整个文件内容同时在内存里** | **`fs.createReadStream(filename, encoding).pipe(process.stdout)`** |
> | **③ 底层读** | ★ **需要精确控制"从文件读哪些字节、什么时候读"** | **`fs.open()` → `fs.read()` / `fs.readSync()` / `fs.promises.read()`** |

```javascript
const fs = require("fs");
let buffer = fs.readFileSync("test.data");      // Synchronous, returns buffer
let text = fs.readFileSync("data.csv", "utf8"); // Synchronous, returns string
// Read the bytes of the file asynchronously
fs.readFile("test.data", (err, buffer) => {
    if (err) {
        // Handle the error here
    } else {
        // The bytes of the file are in buffer
    }
});
// Promise-based asynchronous read
fs.promises
    .readFile("data.csv", "utf8")
    .then(processFileText)
    .catch(handleReadError);
// Or use the Promise API with await inside an async function
async function processText(filename, encoding="utf8") {
    let text = await fs.promises.readFile(filename, encoding);
    // ... process the text here...
}
```

> [!note] 默认返回 buffer；指定 encoding 则返回解码后的字符串。

```javascript
function printFile(filename, encoding="utf8") {
    fs.createReadStream(filename, encoding).pipe(process.stdout);
}
```

```javascript
const fs = require("fs");
// Reading a specific portion of a data file
fs.open("data", (err, fd) => {
    if (err) {
        // Report error somehow
        return;
    }
    try {
        // Read bytes 20 through 420 into a newly allocated buffer.
        fs.read(fd, Buffer.alloc(400), 0, 400, 20, (err, n, b) => {
            // err is the error, if any.
            // n is the number of bytes actually read
            // b is the buffer that they bytes were read into.
        });
    }
    finally {          // Use a finally clause so we always
        fs.close(fd);  // close the open file descriptor
    }
});
```

> [!note] 原书笔误（照录并标注）
> **注释写的是 "the buffer that they bytes were read into"，应为 "the bytes"。此为原书笔误。**

> [!abstract] 低层读：同步 API 更好写（读多个块的场景）
> **如果你需要从文件读取多于一个数据块，基于回调的 `read()` API 用起来很别扭。如果你能用同步 API（或用 `await` 配合基于 Promise 的 API），从文件读多个块就变容易了：**

```javascript
const fs = require("fs");
function readData(filename) {
    let fd = fs.openSync(filename);
    try {
        // Read the file header
        let header = Buffer.alloc(12); // A 12 byte buffer
        fs.readSync(fd, header, 0, 12, 0);
        // Verify the file's magic number
        let magic = header.readInt32LE(0);
        if (magic !== 0xDADAFEED) {
            throw new Error("File is of wrong type");
        }
        // Now get the offset and length of the data from the header
        let offset = header.readInt32LE(4);
        let length = header.readInt32LE(8);
        // And read those bytes from the file
        let data = Buffer.alloc(length);
        fs.readSync(fd, data, 0, length, offset);
        return data;
    } finally {
        // Always close the file, even if an exception is thrown above
        fs.closeSync(fd);
    }
}
```

> [!tip] 该示例的两个值得学的写法
> 1. **用 `try/finally` 保证文件描述符／文件一定被关闭（即使上面抛了异常）。**
> 2. **`Buffer.readInt32LE(offset)` 按小端读 32 位整数，用于解析二进制文件头（魔数 `0xDADAFEED`、offset、length）。**

##### 16.7.3 Writing Files（p607）

> [!abstract] 一个重要前提
> ★ **在 Node 里创建新文件的方式就是：往一个尚不存在的文件名写数据。**

> [!abstract] 三种写文件方式
> | 方式 | 适用 | 代码 |
> |---|---|---|
> | **① 一次性写** | **文件的全部内容都在一个字符串或 buffer 里** | **`fs.writeFile()` / `fs.writeFileSync()` / `fs.promises.writeFile()`** |
> | **② 流式写** | ★ **要写的数据不都在一个块里，或不同时都在内存里**（前提是你打算从头到尾写、不在文件里跳来跳去） | **`fs.createWriteStream()` + `write()` + `end()`** |
> | **③ 底层写** | ★ **想分多块写，且想控制每块写入文件内的确切位置** | **`fs.open()` / `fs.openSync()` / `fs.promises.open()` 拿到 fd，再用 `fs.write()` / `fs.writeSync()`** |

```javascript
const fs = require("fs");
let output = fs.createWriteStream("numbers.txt");
for(let i = 0; i < 100; i++) {
    output.write(`${i}\n`);
}
output.end();
```

> [!note] 三点细节
> - **待写数据是字符串且想用 `"utf8"` 以外的编码时，把编码作为可选的第三个参数传入。**
> - **相关的 `fs.appendFile()` / `fs.appendFileSync()` / `fs.promises.appendFile()` 类似，但当指定文件已存在时，它们把数据追加到末尾而不是覆盖已有内容。**
> - **底层写函数对字符串和 buffer 有不同形式：★ 字符串版接受（文件描述符、字符串、写入位置，编码为可选第四个参数）；buffer 版接受（文件描述符、buffer、offset、length 指定 buffer 内的一块数据，以及写入这些字节的文件位置）。★ 如果你有一个 `Buffer` 对象数组要写，可以用一次 `fs.writev()` / `fs.writevSync()` 完成。**

> [!abstract] File Mode Strings（打开模式串，★ 必背）
> | 标志 | 含义 |
> |---|---|
> | **`"w"`** | **打开文件用于写入** |
> | **`"w+"`** | **打开用于写入和读取** |
> | **`"wx"`** | ★ **打开用于创建新文件；如果指定文件已存在则失败** |
> | **`"wx+"`** | **打开用于创建，同时允许读取；如果指定文件已存在则失败** |
> | **`"a"`** | **打开文件用于追加；已有内容不会被覆盖** |
> | **`"a+"`** | **打开用于追加，但同时也允许读取** |

> [!warning] 三条易错点
> 1. ★ **如果你不给 `fs.open()` / `fs.openSync()` 传这些标志串之一，它们使用默认的 `"r"` 标志，使文件描述符只读。**
> 2. ★ **把这些标志传给其他写文件方法也很有用 —— 但注意选项名的单复数：`writeFileSync` 用 `{ flag: "a" }`，`createWriteStream` 用 `{ flags: "wx" }`。原书在代码注释里特地点明了这一点。**
> 3. ★ **`fs.truncate()` / `truncateSync()` / `fs.promises.truncate()` 接受路径为第一参数、长度为第二参数，把文件改成指定长度；省略长度则用 0，文件变空。★ 尽管名字叫 truncate，它们也可用于"扩展"文件：如果指定的长度长于当前文件大小，文件会用零字节扩展到新大小。如果你已经打开了想修改的文件，可以用 `ftruncate()` / `ftruncateSync()` 配合文件描述符或 `FileHandle`。**

```javascript
// Write to a file in one call, but append to anything that is already there.
// This works like fs.appendFileSync()
fs.writeFileSync("messages.log", "hello", { flag: "a" });
// Open a write stream, but throw an error if the file already exists.
// We don't want to accidentally overwrite something!
// Note that the option above is "flag" and is "flags" here
fs.createWriteStream("messages.log", { flags: "wx" });
```

> [!warning] "已写入"≠"已落盘"（原书的郑重提醒）
> ★ **这里描述的各种写文件函数在数据被"写入"时返回／调用回调／兑现 Promise —— 这里的"写入"是指 Node 已经把它交给了操作系统。但这并不一定意味着数据真的已经被写到持久化存储上了：至少你的一部分数据可能仍缓冲在操作系统或设备驱动程序的某处，等待被写入磁盘。**
> ⇒ **如果你调用 `fs.writeSync()` 同步地把一些数据写到文件，并且函数返回后立刻停电，你仍然可能丢失数据。**
> ⇒ ★ **如果你想强制把数据刷到磁盘、以确定它已被安全保存，使用 `fs.fsync()` 或 `fs.fsyncSync()`。这些函数只对文件描述符起作用：没有基于路径的版本。**

##### 16.7.4 File Operations（p609）

> [!note] 承上
> **前面讨论 Node 流类时包含了两个 `copyFile()` 函数的例子。它们不是你实际会用的实用工具，因为 `"fs"` 模块定义了自己的 `fs.copyFile()` 方法（当然还有 `fs.copyFileSync()` 和 `fs.promises.copyFile()`）。**

> [!abstract] 复制：`fs.copyFile()` 系列
> **这些函数以"原始文件名"和"副本文件名"作为前两个参数，可以是字符串、`URL` 或 `Buffer` 对象。可选的第三个参数是一个整数，其各个比特位指定控制复制操作细节的标志。对于基于回调的 `fs.copyFile()`，最后一个参数是回调函数：复制完成时无参数调用，失败时带 error 参数调用。**

```javascript
// Basic synchronous file copy.
fs.copyFileSync("ch15.txt", "ch15.bak");
// The COPYFILE_EXCL argument copies only if the new file does not already
// exist. It prevents copies from overwriting existing files.
fs.copyFile("ch15.txt", "ch16.txt", fs.constants.COPYFILE_EXCL, err => {
    // This callback will be called when done. On error, err will be non-null.
});
// This code demonstrates the Promise-based version of the copyFile function.
// Two flags are combined with the bitwise OR opeartor |. The flags mean that
// existing files won't be overwritten, and that if the filesystem supports
// it, the copy will be a copy-on-write clone of the original file, meaning
// that no additional storage space will be required until either the original
// or the copy is modified.
fs.promises.copyFile("Important data",
                     `Important data ${new Date().toISOString()}"
                     fs.constants.COPYFILE_EXCL | fs.constants.COPYFILE_FICLONE)
    .then(() => {
        console.log("Backup complete");
    });
    .catch(err => {
        console.error("Backup failed", err);
    });
```

> [!note] 原书笔误（照录并标注，共 3 处）
> 1. **注释中 "bitwise OR opeartor |" 应为 "operator"。**
> 2. ★ **模板字符串 `` `Important data ${new Date().toISOString()}" `` 以反引号开始却以双引号结束，引号不匹配。**
> 3. ★ **`.then(...)` 之后多了一个分号，紧接着才是 `.catch(...)` —— 这会使链式调用断开（`.catch` 会变成对 `undefined` 取属性）。按原书代码照录，实际使用时应删掉该分号。**

> [!abstract] 其余文件操作
> | 函数 | 作用 | 备注 |
> |---|---|---|
> | **`fs.rename()`** | **移动和／或重命名文件；用当前路径和期望的新路径调用它** | ★ **没有 flags 参数；基于回调的版本以回调作为第三个参数。★ 注意：没有防止重命名覆盖已有文件的标志；还要记住文件只能在同一个文件系统内被重命名。** |
> | **`fs.link()` / `fs.symlink()`** | **签名与 `fs.rename()` 相同，行为类似 `fs.copyFile()`，但分别创建硬链接和符号链接，而不是创建副本** | —— |
> | ★ **`fs.unlink()`** | **Node 删除文件的函数** | ★ **这个不直观的命名继承自 Unix —— 在那里删除文件基本上等同于"创建指向它的硬链接"的逆操作。以字符串、buffer 或 URL 路径调用，基于回调的版本再传一个回调。** |

```javascript
fs.renameSync("ch15.bak", "backups/ch15.bak");
fs.unlinkSync("backups/ch15.bak");
```

##### 16.7.5 File Metadata（p610）

> [!abstract] `fs.stat()` 系列
> **`fs.stat()` / `fs.statSync()` / `fs.promises.stat()` 让你获得指定文件或目录的元数据。**

```javascript
const fs = require("fs");
let stats = fs.statSync("book/ch15.md");
stats.isFile()         // => true: this is an ordinary file
stats.isDirectory()    // => false: it is not a directory
stats.size             // file size in bytes
stats.atime            // access time: Date when it was last read
stats.mtime            // modification time: Date when it was last written
stats.uid              // the user id of the file's owner
stats.gid              // the group id of the file's owner
stats.mode.toString(8) // the file's permissions, as an octal string
```

> [!note] **返回的 `Stats` 对象还包含其他更冷僻的属性和方法，上面这段代码演示的是你最可能用到的那些。**

> [!abstract] 三种 stat 变体 + 三种改元数据的方式
> | 读取 | 说明 |
> |---|---|
> | **`fs.stat()`** | **常规** |
> | ★ **`fs.lstat()`** | **与 `fs.stat()` 一样，只是如果指定文件是符号链接，Node 返回该链接本身的元数据，而不是跟随链接** |
> | **`fs.fstat()`** | ★ **如果你已经打开文件得到文件描述符或 `FileHandle` 对象，用它取得已打开文件的元数据，而不必再次指定文件名** |
>
> | 修改 | 说明 |
> |---|---|
> | **`fs.chmod()` / `fs.lchmod()` / `fs.fchmod()`** | **设置文件或目录的 "mode"（权限）。★ mode 值是整数，其中每个比特位都有特定含义，用八进制记法思考最容易。例如要让文件对其所有者只读、对其他所有人不可访问，用 `0o400`** |
> | **`fs.chown()` / `fs.lchown()` / `fs.fchown()`** | **设置文件或目录的所有者和组（以 ID 计）。（★ 这些之所以重要，是因为它们与 `fs.chmod()` 设置的权限相互作用。）** |
> | **`fs.utimes()` / `fs.futimes()`** | **设置文件或目录的访问时间和修改时间** |

```javascript
fs.chmodSync("ch15.md", 0o400);  // Don't delete it accidentally!
```

##### 16.7.6 Working with Directories（p611）

> [!abstract] 创建与删除目录
> | 函数 | 说明 |
> |---|---|
> | **`fs.mkdir()` / `mkdirSync()` / `fs.promises.mkdir()`** | **第一参数是要创建目录的路径。可选第二参数可以是指定 mode（权限位）的整数，★ 也可以是一个带可选 `mode` 和 `recursive` 属性的对象。★ 如果 `recursive` 为 `true`，该函数会创建路径中任何尚不存在的目录。** |
> | **`fs.mkdtemp()`** | ★ **接受你提供的路径前缀，在其后附加一些随机字符（这对安全性很重要），创建该名字的目录，并把目录路径返回（或传给回调）** |
> | **`fs.rmdir()`** | **删除目录。★ 注意：目录必须为空才能被删除。** |

```javascript
// Ensure that dist/ and dist/lib/ both exist.
fs.mkdirSync("dist/lib", { recursive: true });
```

```javascript
// Create a random temporary directory and get its path, then
// delete it when we are done
let tempDirPath;
try {
    tempDirPath = fs.mkdtempSync(path.join(os.tmpdir(), "d"));
    // Do something with the directory here
} finally {
    // Delete the temporary directory when we're done with it
    fs.rmdirSync(tempDirPath);
}
```

> [!abstract] 列出目录内容的两种 API
> | API | 说明 |
> |---|---|
> | **① `fs.readdir()` 系列** | **一次性读整个目录，给你一个字符串数组或一个 `Dirent` 对象数组（后者指明每一项的 name 与类型：文件还是目录）。★ 返回的文件名只是文件的本地名，不是完整路径。** |
> | **② `fs.opendir()` 系列（流式）** | ★ **如果你预期要列出可能有成千上万条目的目录，可能更偏好这种流式方式。这些函数返回一个代表指定目录的 `Dir` 对象。可以用 `Dir` 对象的 `read()` 或 `readSync()` 一次读一个 `Dirent`。★ 给 `read()` 传回调函数则它会调用回调；省略回调参数则它返回一个 Promise。当没有更多目录条目时，你会得到 `null` 而不是 `Dirent` 对象。** |

```javascript
let tempFiles = fs.readdirSync("/tmp");  // returns an array of strings
// Use the Promise-based API to get a Dirent array, and then
// print the paths of subdirectories
fs.promises.readdir("/tmp", {withFileTypes: true})
    .then(entries => {
        entries.filter(entry => entry.isDirectory())
            .map(entry => entry.name)
            .forEach(name => console.log(path.join("/tmp/", name)));
    })
    .catch(console.error);
```

```javascript
const fs = require("fs");
const path = require("path");
async function listDirectory(dirpath) {
    let dir = await fs.promises.opendir(dirpath);
    for await (let entry of dir) {
        let name = entry.name;
        if (entry.isDirectory()) {
            name += "/";  // Add a trailing slash to subdirectories
        }
        let stats = await fs.promises.stat(path.join(dirpath, name));
        let size = stats.size;
        console.log(String(size).padStart(10), name);
    }
}
```

> [!tip] `Dir` 对象最简单的用法
> ★ **把 `Dir` 对象当作异步迭代器，用 `for/await` 循环使用（上面第二个示例）。**

#### 16.8 HTTP Clients and Servers（p613）

> [!abstract] 定位
> **Node 的 `"http"`、`"https"` 和 `"http2"` 模块是功能完整但相对底层的 HTTP 协议实现。它们定义了用于实现 HTTP 客户端和服务器的全面 API。**
> ★ **因为这些 API 相对底层，本章没有篇幅覆盖所有特性。但下面的例子演示了如何编写基本的客户端和服务器。**

> [!abstract] 最简单的 GET
> **发起一个基本 HTTP GET 请求最简单的方式是用 `http.get()` 或 `https.get()`。**
> | 参数 | 说明 |
> |---|---|
> | **第 1 参数** | **要抓取的 URL。★ 如果是 `http://` URL 必须用 `"http"` 模块；如果是 `https://` URL 必须用 `"https"` 模块。** |
> | **第 2 参数** | **回调，在服务器的响应开始到达时以一个 `IncomingMessage` 对象被调用** |
>
> ★ **当回调被调用时，HTTP 状态和头部已经可用，但响应体可能还没准备好。`IncomingMessage` 对象是一个 Readable 流，你可以用本章前面演示的技术从它读取响应体。**

> [!note] 交叉引用
> **§13.2.6 末尾的 `getJSON()` 函数把 `http.get()` 用作 `Promise()` 构造器的演示的一部分。现在你已经了解了 Node 流和更广义的 Node 编程模型，值得回头再看一眼那个例子，看看 `http.get()` 是怎么用的。**

> [!abstract] `http.get()` vs `http.request()`
> ★ **`http.get()` 和 `https.get()` 是更通用的 `http.request()` 和 `https.request()` 函数的略微简化版。**
> **下面这个 `postJSON()` 函数演示如何用 `https.request()` 发起一个带 JSON 请求体的 HTTPS POST 请求。和第 13 章的 `getJSON()` 函数一样，它期待一个 JSON 响应，并返回一个兑现为该响应解析后版本的 Promise：**

```javascript
const https = require("https");
/*
 * Convert the body object to a JSON string then HTTPS POST it to the
 * specified API endpoint on the specified host. When the response arrives,
 * parse the response body as JSON and resolve the returned Promise with
 * that parsed value.
 */
function postJSON(host, endpoint, body, port, username, password) {
    // Return a Promise object immediately, then call resolve or reject
    // when the HTTPS request succeeds or fails.
    return new Promise((resolve, reject) => {
        // Convert the body object to a string
        let bodyText = JSON.stringify(body);
        // Configure the HTTPS request
        let requestOptions = {
            method: "POST",       // Or "GET", "PUT", "DELETE", etc.
            host: host,           // The host to connect to
            path: endpoint,       // The URL path
            headers: {            // HTTP headers for the request
                "Content-Type": "application/json",
                "Content-Length": Buffer.byteLength(bodyText)
            }
        };
        if (port) {                      // If a port is specified,
            requestOptions.port = port;  // use it for the request.
        }
        // If credentials are specified, add an Authorization header.
        if (username && password) {
            requestOptions.auth = `${username}:${password}`;
        }
        // Now create the request based on the configuration object
        let request = https.request(requestOptions);
        // Write the body of the POST request and end the request.
        request.write(bodyText);
        request.end();
        // Fail on request errors (such as no network connection)
        request.on("error", e => reject(e));
        // Handle the response when it starts to arrive.
        request.on("response", response => {
            if (response.statusCode !== 200) {
                reject(new Error(`HTTP status ${response.statusCode}`));
                // We don't care about the response body in this case, but
                // we don't want it to stick around in a buffer somewhere, so
                // we put the stream into flowing mode without registering
                // a "data" handler so that the body is discarded.
                response.resume();
                return;
            }
            // We want text, not bytes. We're assuming the text will be
            // JSON-formatted but aren't bothering to check the
            // Content-Type header.
            response.setEncoding("utf8");
            // Node doesn't have a streaming JSON parser, so we read the
            // entire response body into a string.
            let body = "";
            response.on("data", chunk => { body += chunk; });
            // And now handle the response when it is complete.
            response.on("end", () => {          // When the response is done,
                try {                           // try to parse it as JSON
                    resolve(JSON.parse(body));  // and resolve the result.
                } catch(e) {                    // Or, if anything goes wrong,
                    reject(e);                  // reject with the error
                }
            });
        });
    });
}
```

> [!note] `postJSON()` 的三个值得注意的细节
> 1. **`"Content-Length": Buffer.byteLength(bodyText)` —— 用字节长度而不是字符串长度（多字节字符下二者不同）。**
> 2. ★ **状态码非 200 时：`reject(...)` 之后调用 `response.resume()` —— 让流进入流动模式但不注册 `"data"` 处理器，使响应体被丢弃，避免它滞留在某个缓冲里。**
> 3. ★ **Node 没有流式 JSON 解析器，所以把整个响应体读进一个字符串再 `JSON.parse()`。**

> [!abstract] 写服务器的基本三步
> 1. **创建一个新的 `Server` 对象；**
> 2. **调用它的 `listen()` 方法开始在指定端口监听请求；**
> 3. ★ **注册 `"request"` 事件的处理器，用该处理器读取客户端的请求（尤其是 `request.url` 属性），并写出你的响应。**

```javascript
// This is a simple static HTTP server that serves files from a specified
// directory. It also implements a special /test/mirror endpoint that
// echoes the incoming request, which can be useful when debugging clients.
const http = require("http");   // Use "https" if you have a certificate
const url = require("url");     // For parsing URLs
const path = require("path");   // For manipulating filesystem paths
const fs = require("fs");       // For reading files
// Serve files from the specified root directory via an HTTP server that
// listens on the specified port.
function serve(rootDirectory, port) {
    let server = new http.Server();  // Create a new HTTP server
    server.listen(port);             // Listen on the specified port
    console.log("Listening on port", port);
    // When requests come in, handle them with this function
    server.on("request", (request, response) => {
        // Get the path portion of the request URL, ignoring
        // any query parameters that are appended to it.
        let endpoint = url.parse(request.url).pathname;
        // If the request was for "/test/mirror", send back the request
        // verbatim. Useful when you need to see the request headers and body.
        if (endpoint === "/test/mirror") {
            // Set response header
            response.setHeader("Content-Type", "text/plain; charset=UTF-8");
            // Specify response status code
            response.writeHead(200);  // 200 OK
            // Begin the response body with the request
            response.write(`${request.method} ${request.url} HTTP/${
                               request.httpVersion
                           }\r\n`);
            // Output the request headers
            let headers = request.rawHeaders;
            for(let i = 0; i < headers.length; i += 2) {
                response.write(`${headers[i]}: ${headers[i+1]}\r\n`);
            }
            // End headers with an extra blank line
            response.write("\r\n");
            // Now we need to copy any request body to the response body
            // Since they are both streams, we can use a pipe
            request.pipe(response);
        }
        // Otherwise, serve a file from the local directory.
        else {
            // Map the endpoint to a file in the local filesystem
            let filename = endpoint.substring(1); // strip leading /
            // Don't allow "../" in the path because it would be a security
            // hole to serve anything outside the root directory.
            filename = filename.replace(/\.\.\//g, "");
            // Now convert from relative to absolute filename
            filename = path.resolve(rootDirectory, filename);
            // Now guess the type file's content type based on extension
            let type;
            switch(path.extname(filename))  {
            case ".html":
            case ".htm": type = "text/html"; break;
            case ".js":  type = "text/javascript"; break;
            case ".css": type = "text/css"; break;
            case ".png": type = "image/png"; break;
            case ".txt": type = "text/plain"; break;
            default:     type = "application/octet-stream"; break;
            }
            let stream = fs.createReadStream(filename);
            stream.once("readable", () => {
                // If the stream becomes readable, then set the
                // Content-Type header and a 200 OK status. Then pipe the
                // file reader stream to the response. The pipe will
                // automatically call response.end() when the stream ends.
                response.setHeader("Content-Type", type);
                response.writeHead(200);
                stream.pipe(response);
            });
            stream.on("error", (err) => {
                // Instead, if we get an error trying to open the stream
                // then the file probably does not exist or is not readable.
                // Send a 404 Not Found plain-text response with the
                // error message.
                response.setHeader("Content-Type", "text/plain; charset=UTF-8");
                response.writeHead(404);
                response.end(err.message);
            });
        }
    });
}
// When we're invoked from the command line, call the serve() function
serve(process.argv[2] || "/tmp", parseInt(process.argv[3]) || 8000);
```

> [!abstract] 静态文件服务器的要点清单
> | 要点 | 代码／说明 |
> |---|---|
> | **路径净化（安全）** | ★ **`filename.replace(/\.\.\//g, "")` —— 不允许 `../` 出现在路径里，因为提供根目录之外的任何东西都是一个安全漏洞** |
> | **路径解析** | **`url.parse(request.url).pathname` 取路径部分（忽略查询参数）；`path.resolve(rootDirectory, filename)` 转成绝对路径** |
> | **MIME 猜测** | **`switch(path.extname(filename))`，default 为 `"application/octet-stream"`** |
> | **镜像调试端点** | **`/test/mirror`：写 `method url HTTP/version`，然后遍历 `request.rawHeaders`（步长 2），再 `request.pipe(response)`** |
> | **成功／失败** | ★ **`stream.once("readable")` → 设头 + 200 + `stream.pipe(response)`（pipe 会自动调用 `response.end()`）；`stream.on("error")` → 404 + `response.end(err.message)`** |

> [!warning] 生产环境提醒（原书）
> ★ **Node 的内置模块就是你编写简单 HTTP 和 HTTPS 服务器所需的全部。但要注意：生产服务器通常并不直接构建在这些模块之上。相反，大多数非平凡的服务器是用外部库实现的 —— 例如 Express 框架 —— 它们提供"中间件"和其他后端 web 开发者已经习以为常的更高层实用设施。**

#### 16.9 Non-HTTP Network Servers and Clients（p617）

> [!abstract] 前提与定位
> **Web 服务器和客户端已经变得如此普遍，以至于人们很容易忘记：编写不使用 HTTP 的客户端和服务器也是可能的。尽管 Node 有"写 web 服务器的好环境"的名声，Node 也完全支持编写其他类型的网络服务器和客户端。**
> ★ **如果你对流的使用感到自如，那么网络编程就相对简单 —— 因为网络 socket 就是一种 Duplex 流。**

> [!abstract] `"net"` 模块的两条路径
> | 角色 | 步骤 |
> |---|---|
> | **服务器** | **① 调用 `net.createServer()`；② 调用返回对象的 `listen()` 方法告诉服务器监听哪个端口；③ ★ 当有客户端在该端口连接时，`Server` 对象会生成 `"connection"` 事件，传给监听器的值是一个 `Socket` 对象；④ `Socket` 是 Duplex 流，可用它读写数据；⑤ 调用 `end()` 断开连接。** |
> | **客户端** | ★ **更简单：把端口号和主机名传给 `net.createConnection()`，创建一个 socket 与该主机上运行并监听该端口的服务器通信，然后用该 socket 读写数据。** |

```javascript
// A TCP server that delivers interactive knock-knock jokes on port 6789.
// (Why is six afraid of seven? Because seven ate nine!)
const net = require("net");
const readline = require("readline");
// Create a Server object and start listening for connections
let server = net.createServer();
server.listen(6789, () => console.log("Delivering laughs on port 6789"));
// When a client connects, tell them a knock-knock joke.
server.on("connection", socket => {
    tellJoke(socket)
        .then(() => socket.end())  // When the joke is done, close the socket.
        .catch((err) => {
            console.error(err);    // Log any errors that occur,
            socket.end();          // but still close the socket!
        });
});
// These are all the jokes we know.
const jokes = {
    "Boo": "Don't cry...it's only a joke!",
    "Lettuce": "Let us in! It's freezing out here!",
    "A little old lady": "Wow, I didn't know you could yodel!"
};
// Interactively perform a knock-knock joke over this socket, without blocking.
async function tellJoke(socket) {
    // Pick one of the jokes at random
    let randomElement = a => a[Math.floor(Math.random() * a.length)];
    let who = randomElement(Object.keys(jokes));
    let punchline = jokes[who];
    // Use the readline module to read the user's input one line at a time.
    let lineReader = readline.createInterface({
        input: socket,
        output: socket,
        prompt: ">> "
    });
    // A utility function to output a line of text to the client
    // and then (by default) display a prompt.
    function output(text, prompt=true) {
        socket.write(`${text}\r\n`);
        if (prompt) lineReader.prompt();
    }
    // Knock-knock jokes have a call-and-response structure.
    // We expect different input from the user at different stages and
    // take different action when we get that input at different stages.
    let stage = 0;
    // Start the knock-knock joke off in the traditional way.
    output("Knock knock!");
    // Now read lines asynchronously from the client until the joke is done.
    for await (let inputLine of lineReader) {
        if (stage === 0) {
            if (inputLine.toLowerCase() === "who's there?") {
                // If the user gives the right response at stage 0
                // then tell the first part of the joke and go to stage 1.
                output(who);
                stage = 1;
            } else  {
                // Otherwise teach the user how to do knock-knock jokes.
                output('Please type "Who\'s there?".');
            }
        } else if (stage === 1) {
            if (inputLine.toLowerCase() === `${who.toLowerCase()} who?`) {
                // If the user's response is correct at stage 1, then
                // deliver the punchline and return since the joke is done.
                output(`${punchline}`, false);
                return;
            } else {
                // Make the user play along.
                output(`Please type "${who} who?".`);
            }
        }
    }
}
```

> [!tip] 测试这类服务器不需要自定义客户端
> **像这样的简单文本服务器通常不需要自定义客户端。如果你的系统上装了 `nc`（"netcat"）工具，你可以这样与这个服务器通信：**
> ```
> $ nc localhost 6789
> Knock knock!
> >> Who's there?
> A little old lady
> >> A little old lady who?
> Wow, I didn't know you could yodel!
> ```

> [!abstract] Node 客户端：两条 pipe 搞定
> ```javascript
> // Connect to the joke port (6789) on the server named on the command line
> let socket = require("net").createConnection(6789, process.argv[2]);
> socket.pipe(process.stdout);              // Pipe data from the socket to stdout
> process.stdin.pipe(socket);               // Pipe data from stdin to the socket
> socket.on("close", () => process.exit()); // Quit when the socket closes.
> ```
> ★ **双向管道：`socket → stdout`（看服务器说了什么）+ `stdin → socket`（把你输入的内容发给服务器）。**

> [!info] 本章未覆盖的其他网络特性（原书列举）
> | 模块／特性 | 说明 |
> |---|---|
> | **Unix domain socket** | **Node 的 `"net"` 模块除了支持基于 TCP 的服务器，还支持通过"Unix domain socket"进行进程间通信 —— 它们由文件系统路径而非端口号标识。本章不覆盖，Node 文档有细节。** |
> | **`"dgram"` 模块** | **用于基于 UDP 的客户端和服务器** |
> | **`"tls"` 模块** | ★ **`"tls"` 之于 `"net"`，就像 `"https"` 之于 `"http"`。`tls.Server` 与 `tls.TLSSocket` 类允许创建使用 SSL 加密连接的 TCP 服务器（如 knock-knock 笑话服务器），就像 HTTPS 服务器那样。** |

#### 16.10 Working with Child Processes（p620）

> [!abstract] 定位
> **除了编写高并发服务器，Node 也很适合编写"执行其他程序"的脚本。在 Node 中，`"child_process"` 模块定义了若干用于把其他程序作为子进程运行的函数。本节演示其中一些函数，从最简单的开始，逐步到更复杂的。**

##### 16.10.1 `execSync()` and `execFileSync()`（p620）

> [!abstract] `execSync()` 的行为
> **运行另一个程序最容易的方式是 `child_process.execSync()`。**
> | 要点 | 说明 |
> |---|---|
> | **第 1 参数** | **要运行的命令** |
> | **过程** | **创建一个子进程，在该进程中运行一个 shell，并用该 shell 执行你传的命令；★ 然后阻塞直到该命令（和 shell）退出** |
> | **失败** | ★ **如果命令以错误退出，`execSync()` 抛异常** |
> | **成功返回** | **该命令写到其 stdout 流的任何输出。★ 默认返回值是 buffer，但你可以在可选的第二参数中指定一个编码以得到字符串** |
> | **stderr** | **如果命令写了任何输出到 stderr，那些输出只是被透传给父进程的 stderr 流** |

```javascript
const child_process = require("child_process");
let listing = child_process.execSync("ls -l web/*.html", {encoding: "utf8"});
```

> [!warning] shell 的便利与危险（★ 双刃剑）
> - **`execSync()` 会调用一个完整的 Unix shell，这意味着你传给它的字符串可以包含多个用分号分隔的命令，还可以利用 shell 特性，如文件名通配符、管道和输出重定向。**
> - ★ **这同样意味着：你必须小心，绝不要把"任何一部分来自用户输入或类似不可信来源"的命令传给 `execSync()`。shell 命令复杂的语法很容易被利用，从而让攻击者运行任意代码。**

> [!abstract] `execFileSync()`：不需要 shell 特性时的更好选择
> **如果你不需要 shell 的特性，可以用 `child_process.execFileSync()` 避免启动 shell 的开销。这个函数直接执行程序，不调用 shell。**
> ★ **但因为没有 shell 参与，它不能解析命令行，你必须把可执行文件作为第一个参数、把命令行参数数组作为第二个参数传入。**

```javascript
let listing = child_process.execFileSync("ls", ["-l", "web/"],
                                         {encoding: "utf8"});
```

> [!abstract] Child Process Options（子进程选项，p621）
> | 选项 | 说明 |
> |---|---|
> | **`cwd`** | **指定子进程的工作目录。省略则子进程继承 `process.cwd()` 的值** |
> | **`env`** | **指定子进程可访问的环境变量。默认子进程只是继承 `process.env`，但你可以指定一个不同的对象** |
> | **`input`** | ★ **指定一个字符串或 buffer 的输入数据，用作子进程的标准输入。★ 该选项只对那些不返回 `ChildProcess` 对象的同步函数可用** |
> | **`maxBuffer`** | ★ **指定 exec 函数将收集的最大输出字节数。（★ 不适用于 `spawn()` 和 `fork()`，它们使用流。）如果子进程产生的输出超过这个数，它会被杀掉并以错误退出** |
> | **`shell`** | **指定 shell 可执行文件的路径或 `true`。对于通常执行 shell 命令的子进程函数，该选项让你指定用哪个 shell；★ 对于通常不使用 shell 的函数，该选项让你指定应该使用 shell（设为 `true`）或确切指定用哪个 shell** |
> | **`timeout`** | **指定子进程被允许运行的最大毫秒数。超时未退出则被杀掉并以错误退出。（★ 适用于 exec 函数，但不适用于 `spawn()` 或 `fork()`。）** |
> | **`uid`** | ★ **指定程序运行所用的用户 ID（数字）。如果父进程运行在特权账户下，可以用这个选项以降低的权限运行子进程** |
>
> > [!note] **注意：并非所有选项对所有子进程函数都可用。**

##### 16.10.2 `exec()` and `execFile()`（p622）

> [!abstract] 为什么要异步版本
> **`execSync()` 和 `execFileSync()` 正如其名字所示是同步的：它们阻塞，直到子进程退出才返回。使用这些函数很像在终端窗口里敲 Unix 命令：让你一个接一个地运行命令序列。**
> ★ **但如果你写的程序需要完成若干任务，而这些任务彼此之间没有任何依赖，那么你可能想把它们并行化、同时运行多条命令。可以用异步函数 `child_process.exec()` 和 `child_process.execFile()` 做到。**

> [!abstract] 与同步版的差异
> | 对比项 | 同步版 | 异步版 |
> |---|---|---|
> | **返回** | **命令输出** | ★ **立即返回一个代表正在运行的子进程的 `ChildProcess` 对象** |
> | **回调** | **无** | ★ **以 error-first 回调作为最后一个参数** |
> | **回调参数** | —— | ★ **实际是三个参数：① 错误（正常终止时为 `null`）；② 收集到的、发往子进程标准输出流的输出；③ 发往子进程标准错误流的任何输出** |
> | **其他能力** | —— | **返回的 `ChildProcess` 对象让你可以终止子进程、向它写数据（它随后可以从自己的标准输入读到）** |

> [!tip] promisify 后并行执行多条 shell 命令
> ```javascript
> const child_process = require("child_process");
> const util = require("util");
> const execP = util.promisify(child_process.exec);
> function parallelExec(commands) {
>     // Use the array of commands to create an array of Promises
>     let promises = commands.map(command => execP(command, {encoding: "utf8"}));
>     // Return a Promise that will fulfill to an array of the fulfillment
>     // values of each of the individual promises. (Instead of returning objects
>     // with stdout and stderr properties we just return the stdout value.)
>     return Promise.all(promises)
>         .then(outputs => outputs.map(out => out.stdout));
> }
> module.exports = parallelExec;
> ```
> ★ **promisify 后的 `exec()`：子进程无错退出时，Promise 兑现为一个有 `stdout` 和 `stderr` 属性的对象。**

##### 16.10.3 `spawn()`（p623）

> [!abstract] 为什么需要 `spawn()`
> ★ **到目前为止描述的各种 exec 函数 —— 无论同步还是异步 —— 都是为"运行得很快且不产生大量输出"的子进程设计的。★ 即使异步的 `exec()` 和 `execFile()` 也是非流式的：它们只在进程退出之后，一次性批量返回进程输出。**
> ★ **`child_process.spawn()` 让你在子进程仍在运行时就能流式访问其输出。它还允许你向子进程写数据（子进程会把这些数据视为其标准输入上的输入）—— 这意味着可以动态地与子进程交互，根据它产生的输出向它发送输入。**

> [!note] `spawn()` 的三条规则
> 1. ★ **`spawn()` 默认不使用 shell，所以你必须像 `execFile()` 那样调用它：传入要运行的可执行文件，以及一个独立的命令行参数数组。**
> 2. **`spawn()` 像 `execFile()` 一样返回一个 `ChildProcess` 对象，★ 但它不接受回调参数。**
> 3. ★ **不使用回调，而是监听 `ChildProcess` 对象及其流上的事件。**

> [!abstract] `ChildProcess` 的流：名字是"反转"的（★ 必背）
> | 属性 | 在子进程中 | 在父进程的 `ChildProcess` 对象上 |
> |---|---|---|
> | **`stdout`** | **Writable 输出流** | ★ **Readable 输入流** |
> | **`stderr`** | **Writable 输出流** | ★ **Readable 输入流** |
> | **`stdin`** | **Readable 输入流** | ★ **Writable 输出流（你写进这个流的任何东西，都会变成子进程标准输入上可用的数据）** |
>
> **此外：`ChildProcess` 是事件发射器，可以监听 `"exit"` 事件获知子进程何时退出；它定义 `pid` 属性指定子进程的进程 id；定义 `kill()` 方法用于终止子进程。**

##### 16.10.4 `fork()`（p624）

> [!abstract] 定位
> ★ **`child_process.fork()` 是一个专门的函数，用于在子 Node 进程中运行一个 JavaScript 代码模块。`fork()` 期待与 `spawn()` 相同的参数，但第一个参数应指定一个 JavaScript 代码文件的路径，而不是可执行二进制文件。**

> [!abstract] 两种通信通道
> | 通道 | 说明 |
> |---|---|
> | **① 标准输入输出** | **用 `fork()` 创建的子进程可以通过其标准输入和标准输出流与父进程通信（如上一节对 `spawn()` 所述）** |
> | ★ **② 更简单的消息通道** | **调用 `fork()` 后：父进程用返回的 `ChildProcess` 对象的 `send()` 方法发送一个对象的副本给子进程，并监听 `ChildProcess` 上的 `"message"` 事件接收消息；★ 子进程中运行的代码用 `process.send()` 给父进程发消息，并监听 `process` 上的 `"message"` 事件接收消息** |

```javascript
// 父进程
const child_process = require("child_process");
// Start a new node process running the code in child.js in our directory
let child = child_process.fork(`${__dirname}/child.js`);
// Send a message to the child
child.send({x: 4, y: 3});
// Print the child's response when it arrives.
child.on("message", message => {
    console.log(message.hypotenuse); // This should print "5"
    // Since we only send one message we only expect one response.
    // After we receive it we call disconnect() to terminate the connection
    // between parent and child. This allows both processes to exit cleanly.
    child.disconnect();
});
```

```javascript
// 子进程（child.js）
// Wait for messages from our parent process
process.on("message", message => {
    // When we receive one, do a calculation and send the result
    // back to the parent.
    process.send({hypotenuse: Math.hypot(message.x, message.y)});
});
```

> [!warning] 开销权衡
> ★ **启动子进程是一项昂贵的操作，子进程必须做数量级更多的计算，用这种方式使用 `fork()` 和进程间通信才说得通。**
> **如果你写的程序需要对 incoming 事件非常敏感，同时又要执行耗时的计算，那么可以考虑用一个独立的子进程来执行那些计算，使它们不阻塞事件循环、不降低父进程的响应性。（★ 不过在这种场景下，线程 —— 见 §16.11 —— 可能是比子进程更好的选择。）**

> [!abstract] `send()` 的序列化与特例
> - ★ **传给 `send()` 的第一个参数会用 `JSON.stringify()` 序列化、在子进程中用 `JSON.parse()` 反序列化，所以你只应包含 JSON 格式支持的值。**
> - ★ **但 `send()` 有一个特殊的第二参数，允许你把（来自 `"net"` 模块的）`Socket` 和 `Server` 对象转移给子进程。**
>
> **用法设想：网络服务器往往是 IO 密集而非计算密集的，但如果你写的服务器需要的计算量超过单个 CPU 能处理的，且运行在多 CPU 机器上，你可以用 `fork()` 创建多个子进程处理请求：在父进程中监听 `Server` 对象上的 `"connection"` 事件，拿到该事件的 `Socket` 对象，然后用特殊的第二参数把它 `send()` 给某个子进程处理。**
>
> > [!warning] 原书的劝退
> > ★ **注意：这是一个针对不常见场景的不大可能的解决方案。与其写一个 fork 子进程的服务器，更简单的做法可能是：让你的服务器保持单线程，并在生产环境中部署多个实例来分担负载。**

#### 16.11 Worker Threads（p625）

> [!abstract] 与浏览器 Web Workers 的关系
> **正如本章开头所解释的，Node 的并发模型是单线程且基于事件的。但在第 10 版及以后，Node 确实允许真正的多线程编程，其 API 与 web 浏览器定义的 Web Workers API（§15.13）非常相似。**
> ★ **多线程编程有"困难"的名声，这几乎完全是因为需要仔细同步各线程对共享内存的访问。但 JavaScript 线程（在 Node 和浏览器中都是）默认不共享内存，所以使用线程的危险和困难并不适用于 JavaScript 中的这些 "workers"。**
> ⇒ **JavaScript 的 worker 线程不使用共享内存，而是通过消息传递通信。**

> [!abstract] 消息传递双向流程
> | 方向 | 方式 |
> |---|---|
> | **主线程 → worker** | **调用代表该线程的 `Worker` 对象的 `postMessage()` 方法** |
> | **worker → 主线程** | **worker 用自己的 `postMessage()` 版本发消息，父线程用自己的 `"message"` 事件处理器接收** |
> | **主线程 → worker（接收）** | **worker 线程通过监听 `"message"` 事件接收来自其父线程的消息** |

> [!abstract] 使用 worker 线程的三个理由（★ 原书逐条）
> | # | 理由 |
> |---|---|
> | **①** | ★ **如果你的应用真的需要做超过一个 CPU 核心能处理的计算，线程让你把工作分布到多个核心上（如今多核已很常见）。如果你在 Node 里做科学计算、机器学习或图形处理，你可能想用线程来简单地"给问题投入更多算力"。** |
> | **②** | ★ **即使你的应用没有用满一个 CPU 的能力，你可能仍然想用线程来维持主线程的响应性。** 例：**假设一个服务器每秒只收到 1 个请求，但处理每个请求需要约半秒的（阻塞式、CPU 密集）计算。平均而言它有 50% 的时间空闲。但当两个请求在几毫秒内相继到达时，服务器甚至无法开始响应第二个请求，直到第一个响应的计算完成。相反，如果服务器用 worker 线程执行计算，它就能立即开始对两个请求的响应，给客户端更好的体验。★ 假设服务器有多于一个 CPU 核心，它还能并行计算两个响应体；但即使只有一个核心，使用 worker 仍然能提高响应性。** |
> | **③** | ★ **一般而言，worker 让我们能把阻塞的同步操作变成非阻塞的异步操作。如果你写的程序依赖于不可避免是同步的遗留代码，你也许可以用 worker 在需要调用那段遗留代码时避免阻塞。** |

> [!warning] 何时不该用 worker
> ★ **Worker 线程远不像子进程那样重量级，但它们也不轻量。除非你有重要的工作给它做，否则创建一个 worker 通常没有意义。**
> ★ **一般而言，如果你的程序不是 CPU 密集的、也没有响应性问题，那么你大概不需要 worker 线程。**

##### 16.11.1 Creating Workers and Passing Messages（p626）

> [!abstract] 模块与标识符
> **定义 worker 的 Node 模块名为 `"worker_threads"`。本节用标识符 `threads` 来指代它：**
> ```javascript
> const threads = require("worker_threads");
> ```

```javascript
const threads = require("worker_threads");
// The worker_threads module exports the boolean isMainThread property.
// This property is true when Node is running the main thread and it is
// false when Node is running a worker. We can use this fact to implement
// the main and worker threads in the same file.
if (threads.isMainThread) {
    // If we're running in the main thread, then all we do is export
    // a function. Instead of performing a computationally intensive
    // task on the main thread, this function passes the task to a worker
    // and returns a Promise that will resolve when the worker is done.
    module.exports = function reticulateSplines(splines) {
        return new Promise((resolve,reject) => {
            // Create a worker that loads and runs this same file of code.
            // Note the use of the special __filename variable.
            let reticulator = new threads.Worker(__filename);
            // Pass a copy of the splines array to the worker
            reticulator.postMessage(splines);
            // And then resolve or reject the Promise when we get
            // a message or error from the worker.
            reticulator.on("message", resolve);
            reticulator.on("error", reject);
        });
    };
} else {
    // If we get here, it means we're in the worker, so we register a
    // handler to get messages from the main thread. This worker is designed
    // to only receive a single message, so we register the event handler
    // with once() instead of on(). This allows the worker to exit naturally
    // when its work is complete.
    threads.parentPort.once("message", splines => {
        // When we get the splines from the parent thread, loop
        // through them and reticulate all of them.
        for(let spline of splines) {
            // For the sake of example, assume that spline objects usually
            // have a reticulate() method that does a lot of computation.
            spline.reticulate ? spline.reticulate() : spline.reticulated = true;
        }
        // When all the splines have (finally!) been reticulated
        // pass a copy back to the main thread.
        threads.parentPort.postMessage(splines);
    });
}
```

> [!tip] "同一文件跑两种线程"的技巧（原书脚注 2）
> ★ **`worker_threads` 模块导出布尔属性 `isMainThread`：Node 运行主线程时它为 `true`，运行 worker 时它为 `false`。利用这一点可以把主线程代码和 worker 线程代码放在同一个文件里。**
> **原书作者的话：把 worker 代码定义在单独的文件里通常更干净、更简单。但"让两个线程运行同一文件的不同部分"这个技巧，在我第一次为 Unix `fork()` 系统调用遇到它时让我大开眼界。我认为仅仅因为它奇异的优雅，就值得演示这个技术。**
>
> ★ **配套细节：worker 只用 `once()` 而非 `on()` 注册消息处理器，这样它在工作完成后可以自然退出。**

> [!abstract] `Worker()` 构造器的参数
> | 位置 | 说明 |
> |---|---|
> | **第 1 参数** | **要在该线程中运行的 JavaScript 代码文件的路径。★ 上例用了预定义的 `__filename` 标识符创建一个加载并运行与主线程的同一个文件的 worker。一般而言你会传一个文件路径。★ 注意：如果指定相对路径，它相对于 `process.cwd()`，而不是相对于当前正在运行的模块。想要相对于当前模块的路径，用类似 `path.resolve(__dirname, 'workers/reticulator.js')` 的写法。** |
> | **第 2 参数（可选对象）** | **为 worker 提供可选配置，后面会覆盖其中若干项** |
> | ★ **`{eval: true}`** | **如果传这个作为第二参数，那么 `Worker()` 的第一个参数被解释为"要求值的 JavaScript 代码字符串"，而不是文件名** |

```javascript
new threads.Worker(`
    const threads = require("worker_threads");
    threads.parentPort.postMessage(threads.isMainThread);
`, {eval: true}).on("message", console.log);  // This will print "false"
```

> [!abstract] 结构化克隆（★ 与 JSON 的区别）
> ★ **Node 对传给 `postMessage()` 的对象做一份副本，而不是与 worker 线程直接共享它。这防止了 worker 线程与主线程共享内存。**
> - **你可能预期这份复制是用 `JSON.stringify()` 和 `JSON.parse()`（§11.6）完成的。★ 但事实上，Node 从 web 浏览器借用了一种更健壮的技术，称为结构化克隆算法（structured clone algorithm）。**
> - ★ **结构化克隆算法能序列化大多数 JavaScript 类型，包括 `Map`、`Set`、`Date`、`RegExp` 对象和 typed array，★ 但通常不能复制由 Node 宿主环境定义的类型，如 socket 和 stream。**
> - ★ **注意 `Buffer` 对象是部分支持的：如果你把一个 `Buffer` 传给 `postMessage()`，它被接收为 `Uint8Array`，可以用 `Buffer.from()` 转回 `Buffer`。**
> - **详见 "The Structured Clone Algorithm"（第 513 页）。**

##### 16.11.2 The Worker Execution Environment（p628）

> [!abstract] worker 与主线程的差异清单（★ 高频考点）
> | 项 | 说明 |
> |---|---|
> | **`threads.isMainThread`** | **主线程中为 `true`；任何 worker 线程中始终为 `false`** |
> | **`threads.parentPort`** | ★ **worker 中可用 `threads.parentPort.postMessage()` 给父线程发消息、`threads.parentPort.on` 注册处理器；★ 主线程中 `threads.parentPort` 始终为 `null`** |
> | **`threads.workerData`** | ★ **worker 中被设为 `Worker()` 构造器第二参数 `workerData` 属性的一份副本；主线程中该属性始终为 `null`。★ 可以用它给 worker 传一条"一启动就可用"的初始消息，使 worker 不必等 `"message"` 事件就能开始干活** |
> | **`process.env`** | ★ **默认 worker 线程中的 `process.env` 是父线程中的一份副本。父线程可以通过设置 `Worker()` 第二参数的 `env` 属性指定一套自定义环境变量。★ 一个特殊（且潜在危险的）情况：父线程可以把 `env` 设为 `threads.SHARE_ENV`，这将使两个线程共享同一套环境变量，于是一个线程中的改动在另一个线程中可见** |
> | **`process.stdin`** | ★ **默认 worker 中的 `process.stdin` 从没有任何可读数据。可以在第二参数传 `stdin: true` 改变这一默认；这样 `Worker` 对象的 `stdin` 属性是一个 Writable 流，父线程写进 `worker.stdin` 的任何数据都变成 worker 中 `process.stdin` 上可读的数据** |
> | **`process.stdout` / `process.stderr`** | ★ **默认 worker 中的这两个流只是被管道输送到父线程中相应的流。这意味着 `console.log()` 和 `console.error()` 在 worker 线程中的输出方式与主线程中完全一样。★ 可以传 `stdout:true` 或 `stderr:true` 覆盖这一默认；这样 worker 写到那些流的任何输出都变成父线程在 `worker.stdout` / `worker.stderr` 上可读的数据** |
> | **`process.exit()`** | ★ **如果 worker 线程调用 `process.exit()`，只有该线程退出，而不是整个进程** |
> | **共享状态** | ★ **worker 线程不允许改变它所属进程的共享状态。像 `process.chdir()` 和 `process.setuid()` 这类函数在 worker 中调用会抛异常** |
> | **信号** | ★ **操作系统信号（如 SIGINT 和 SIGTERM）只投递给主线程；它们不能在 worker 线程中被接收或处理** |

> [!warning] 流方向的"反转"（原书特地点明）
> ★ **这里有一个可能令人困惑的流方向反转，我们在本章前面讲子进程时已经见过同样的事：worker 线程的输出流是父线程的输入流，而 worker 的输入流是父线程的输出流。**

##### 16.11.3 Communication Channels and MessagePorts（p630）

> [!abstract] 默认通道与自定义通道
> - **当一个新的 worker 线程被创建时，会随之创建一个通信通道，允许消息在 worker 与父线程之间来回传递。**
> - **worker 线程用 `threads.parentPort` 收发，父线程用 `Worker` 对象收发。**
> - ★ **worker 线程 API 还允许用 web 浏览器定义、在 §15.13.5 覆盖过的 `MessageChannel` API 创建自定义通信通道。**

> [!tip] 两个动机
> 1. **假设一个 worker 需要处理主线程中两个不同模块发来的两种不同消息。这两个模块可以共用默认通道、都用 `worker.postMessage()` 发消息，★ 但如果每个模块都有自己私有的通道来给 worker 发消息，会更干净。**
> 2. **主线程创建了两个独立的 worker 时，自定义通信通道可以让这两个 worker 直接互相通信，而不必把所有消息都经由父线程转发。**

```javascript
const threads = require("worker_threads");
let channel = new threads.MessageChannel();
channel.port2.on("message", console.log);  // Log any messages we receive
channel.port1.postMessage("hello");        // Will cause "hello" to be printed
```

> [!note] 三条要点
> - **`MessageChannel` 对象有 `port1` 和 `port2` 两个属性，指向一对 `MessagePort` 对象。在其中一个端口上调用 `postMessage()`，会在另一个端口上生成一个带该 Message 对象结构化克隆的 `"message"` 事件。**
> - ★ **你也可以对任一端口调用 `close()` 断开两端口之间的连接，并表示不会再交换更多消息。当在任一端口上调用 `close()` 时，一个 `"close"` 事件会被投递给两个端口。**
> - ★ **注意上面这个例子创建了一对 `MessagePort` 并在主线程内部用它们传输消息。要把自定义通信通道用于 worker，我们必须把两个端口之一从"创建它的线程"转移到"将使用它的线程"（见下一节）。**

##### 16.11.4 Transferring MessagePorts and Typed Arrays（p631）

> [!abstract] `transferList`：转移而非复制
> ★ **`postMessage()` 函数使用结构化克隆算法，正如我们已指出的，它不能复制像 socket 和 stream 这样的对象。它能处理 `MessagePort` 对象，但只能作为一种特殊情况、用一种特殊技术。**
> ★ **`postMessage()` 方法（`Worker` 对象的、`threads.parentPort` 的、或任何 `MessagePort` 对象的）接受一个可选的第二参数。这个参数（称为 `transferList`）是一个"要在线程之间被转移而不是被复制"的对象数组。**

```javascript
// Create a custom communication channel
const threads = require("worker_threads");
let channel = new threads.MessageChannel();
// Use the worker's default channel to transfer one end of the new
// channel to the worker. Assume that when the worker receives this
// message it immediately begins to listen for messages on the new channel.
worker.postMessage({ command: "changeChannel", data: channel.port1 },
                   [ channel.port1 ]);
// Now send a message to the worker using our end of the custom channel
channel.port2.postMessage("Can you hear me now?");
// And listen for responses from the worker as well
channel.port2.on("message", handleMessagesFromWorker);
```

> [!warning] 三条规则（★ 必背）
> 1. ★ **`MessagePort` 对象不能被结构化克隆算法复制，但可以被转移。如果 `postMessage()` 的第一个参数里包含一个或多个 `MessagePort`（任意深度嵌套在 Message 对象内），那么那些 `MessagePort` 对象也必须作为数组成员出现在第二个参数中。这样做告诉 Node 它不需要复制该 `MessagePort`，而可以直接把现有对象交给另一个线程。**
> 2. ★ **关于在线程之间转移值，要理解的关键是：一旦一个值被转移，它就不能再在调用 `postMessage()` 的那个线程中被使用。**
> 3. ★ **没有异常会被抛出 —— 如果你试图使用一个已被转移的 `MessagePort` 或 typed array，当你与它们交互时，这些对象只是不再做任何事。**

> [!abstract] 转移 typed array（大数组的性能关键）
> **如果你用一个 typed array 作为消息调用 `postMessage()`（或消息中任意深度嵌套了一个或多个 typed array），那个 typed array 只会被结构化克隆算法复制。但 typed array 可能很大 —— 例如你用 worker 线程对数百万像素做图像处理。**
> ⇒ ★ **为了效率，`postMessage()` 也给了我们在线程之间转移 typed array 而非复制它们的选项。**
> ★ **这样做之所以安全：当一个 typed array 被转移到另一个线程时，它在转移它的那个线程中变得不可用。在图像处理场景中，主线程可以把图像的像素转移给 worker 线程，worker 线程完成后再把处理过的像素转移回主线程。内存不需要被复制，且永远不会同时被两个线程访问。**

```javascript
let pixels = new Uint32Array(1024*1024);  // 4 megabytes of memory
// Assume we read some data into this typed array, and then transfer the
// pixels to a worker without copying. Note that we don't put the array
// itself in the transfer list, but the array's Buffer object instead.
worker.postMessage(pixels, [ pixels.buffer ]);
```

> [!warning] 注意：放进 transferList 的是 `pixels.buffer`（底层 `ArrayBuffer`），而不是数组本身。

> [!note] 原书笔误（照录并标注）
> **本节开头写的是 "it cannot copy objects like SSockets and Streams"，多了一个 S，应为 "Sockets"。此为原书笔误。**

##### 16.11.5 Sharing Typed Arrays Between Threads（p632）

> [!abstract] 做法
> ★ **除了在线程之间转移 typed array，实际上还可以在线程之间共享一个 typed array：创建一个所需大小的 `SharedArrayBuffer`，然后用该 buffer 创建 typed array。★ 当一个由 `SharedArrayBuffer` 支撑的 typed array 通过 `postMessage()` 传递时，底层内存将在线程之间被共享。★ 这种情况下你不应该把那个共享 buffer 放进 `postMessage()` 的第二个参数。**

> [!warning] 原书的强烈劝阻
> ★ **然而你真的不应该这样做，因为 JavaScript 从来就不是为线程安全而设计的，而多线程编程很难做对。（这也是为什么 `SharedArrayBuffer` 没有在 §11.2 中覆盖：它是一个小众特性，很难用对。）**
> ★ **即使简单的 `++` 运算符也不是线程安全的，因为它需要读取一个值、递增它、再写回去。如果两个线程同时递增一个值，它往往只会递增一次，下面的代码将演示这一点：**

```javascript
const threads = require("worker_threads");
if (threads.isMainThread) {
    // In the main thread, we create a shared typed array with
    // one element. Both threads will be able to read and write
    // sharedArray[0] at the same time.
    let sharedBuffer = new SharedArrayBuffer(4);
    let sharedArray = new Int32Array(sharedBuffer);
    // Now create a worker thread, passing the shared array to it with
    // as its initial workerData value so we don't have to bother with
    // sending and receiving a message
    let worker = new threads.Worker(__filename, { workerData: sharedArray });
    // Wait for the worker to start running and then increment the
    // shared integer 10 million times.
    worker.on("online", () => {
        for(let i = 0; i < 10_000_000; i++) sharedArray[0]++;
        // Once we're done with our increments, we start listening for
        // message events so we know when the worker is done.
        worker.on("message", () => {
            // Although the shared integer has been incremented
            // 20 million times, its value will generally be much less.
            // On my computer the final value is typically under 12 million.
            console.log(sharedArray[0]);
        });
    });
} else {
    // In the worker thread, we get the shared array from workerData
    // and then increment it 10 million times.
    let sharedArray = threads.workerData;
    for(let i = 0; i < 10_000_000; i++) sharedArray[0]++;
    // When we're done incrementing, let the main thread know
    threads.parentPort.postMessage("done");
}
```

> [!note] 实测数字（原书给出）
> ★ **虽然这个共享整数被递增了 2000 万次，它的值通常会小得多。在作者的机器上，最终值通常低于 1200 万。**

> [!tip] 什么时候用 `SharedArrayBuffer` 才算合理
> ★ **两个线程操作共享内存中完全分离的区域时，使用 `SharedArrayBuffer` 可能是合理的。你可以创建两个作为共享 buffer 中互不重叠区域的视图的 typed array，然后让两个线程分别使用那两个独立的 typed array。**
> - **并行归并排序可以这样实现：一个线程排序数组的下半部分，另一个线程排序上半部分。**
> - **某些图像处理算法也适合这种方法：多个线程处理图像中不相交的区域。**

> [!abstract] `Atomics`：向线程安全迈出一步
> ★ **如果你真的必须允许多个线程访问共享数组的同一区域，你可以用 `Atomics` 对象定义的函数向线程安全迈出一步。`Atomics` 是在 `SharedArrayBuffer` 被加入 JavaScript 时一同加入的，用于定义对共享数组元素的原子操作。**
> - **例如 `Atomics.add()` 读取共享数组的指定元素、给它加上一个指定值、并把和写回数组。★ 它以原子方式完成，仿佛是一个单一操作，并确保在操作进行期间没有其他线程能读或写该值。**
> - **`Atomics.add()` 让我们可以重写刚才那段并行递增代码，并得到 2000 万次递增的正确结果：**

```javascript
const threads = require("worker_threads");
if (threads.isMainThread) {
    let sharedBuffer = new SharedArrayBuffer(4);
    let sharedArray = new Int32Array(sharedBuffer);
    let worker = new threads.Worker(__filename, { workerData: sharedArray });
    worker.on("online", () => {
        for(let i = 0; i < 10_000_000; i++) {
            Atomics.add(sharedArray, 0, 1);  // Threadsafe atomic increment
        }
        worker.on("message", (message) => {
            // When both threads are done, use a threadsafe function
            // to read the shared array and confirm that it has the
            // expected value of 20,000,000.
            console.log(Atomics.load(sharedArray, 0));
        });
    });
} else {
    let sharedArray = threads.workerData;
    for(let i = 0; i < 10_000_000; i++) {
        Atomics.add(sharedArray, 0, 1);      // Threadsafe atomic increment
    }
    threads.parentPort.postMessage("done");
}
```

> [!warning] 代价与局限（原书的结论）
> 1. ★ **这个新版本的代码正确打印出 20,000,000。但它比它替换掉的那个不正确版本慢大约 9 倍。★ 只在一个线程里做全部 2000 万次递增，会简单得多也快得多。**
> 2. ★ **还要注意：原子操作也许能为"每个数组元素的值完全独立于其他所有值"的图像处理算法确保线程安全。但在大多数真实程序中，多个数组元素往往是相互关联的，需要某种更高层的线程同步。**
> 3. **底层的 `Atomics.wait()` 和 `Atomics.notify()` 函数可以帮忙，但对它们用法的讨论超出了本书的范围。**

#### 16.12 Summary（p634）

> [!abstract] 本章的定位（原书结语）
> **尽管 JavaScript 是为在 web 浏览器中运行而创建的，Node 已经把 JavaScript 变成了一门通用编程语言。它在实现 web 服务器方面特别流行，但它与操作系统的深度绑定意味着它也是 shell 脚本的一个良好替代品。**

> [!abstract] 这长长一章覆盖的最重要主题（原书清单）
> | # | 主题 |
> |---|---|
> | 1 | **Node 默认异步的 API，以及它单线程的、基于回调和事件的并发风格** |
> | 2 | **Node 的基本数据类型、buffer 和流** |
> | 3 | **Node 用于文件系统的 `"fs"` 与 `"path"` 模块** |
> | 4 | **Node 用于编写 HTTP 客户端和服务器的 `"http"` 与 `"https"` 模块** |
> | 5 | **Node 用于编写非 HTTP 客户端和服务器的 `"net"` 模块** |
> | 6 | **Node 用于创建子进程并与之通信的 `"child_process"` 模块** |
> | 7 | ★ **Node 用于真正的多线程编程的 `"worker_threads"` 模块 —— 使用消息传递而非共享内存** |

## 第四部分 JavaScript 工具与扩展

> [!abstract] 第四部分主线（第 17 章，印刷 635-668 页）
> **工具链：ESLint（查错与风格，17.1）→ Prettier（格式化，17.2）→ Jest（单元测试，17.3）→ npm（包管理，17.4）→ 打包器 webpack/Rollup/Parcel（17.5）→ Babel（转译，17.6）。**
> **语言扩展：JSX（17.7）→ Flow / TypeScript（17.8）。**

### 第 17 章 JavaScript Tools and Extensions（p635）

> [!abstract] 本章定位："毕业礼物"
> **恭喜读到本书的最后一章。如果你读了前面的全部内容，你现在已经对 JavaScript 语言有了详细的理解，并知道如何在 Node 和 web 浏览器中使用它。**
> ★ **本章是一种"毕业礼物"：它介绍许多 JavaScript 程序员觉得有用的少量重要编程工具，还描述了两个被广泛使用的核心 JavaScript 语言扩展。**
> ★ **无论你是否选择在自己的项目中使用这些工具和扩展，你几乎肯定会在其他项目中看到它们被使用，所以至少知道它们是什么很重要。**

> [!abstract] 本章覆盖的工具与语言扩展（原书清单）
> | 类别 | 工具／扩展 | 用途 |
> |---|---|---|
> | **工具** | **ESLint** | **查找代码中的潜在 bug 与风格问题** |
> | **工具** | **Prettier** | **以标准化方式格式化 JavaScript 代码** |
> | **工具** | **Jest** | **编写 JavaScript 单元测试的一体化解决方案** |
> | **工具** | **npm** | **管理和安装程序所依赖的软件库** |
> | **工具** | **webpack / Rollup / Parcel** | **代码打包：把你的 JavaScript 模块转换成在 web 上使用的单个 bundle** |
> | **工具** | **Babel** | **把使用了全新语言特性（或语言扩展）的 JavaScript 代码翻译成能在当前 web 浏览器中运行的 JavaScript 代码** |
> | **扩展** | **JSX** | **（React 框架使用）允许你用看起来像 HTML 标记的 JavaScript 表达式来描述用户界面** |
> | **扩展** | **Flow（或类似的 TypeScript）** | **允许你给 JavaScript 代码加类型注解并检查代码的类型安全** |

> [!note] 原书的范围声明
> ★ **本章并不以任何全面的方式记录这些工具和扩展。目标只是以足够的深度解释它们，让你能理解它们为什么有用、什么时候可能想用它们。**
> **本章覆盖的一切在 JavaScript 编程世界都被广泛使用；如果你确实决定采用某个工具或扩展，你会在网上找到大量文档和教程。**

#### 17.1 Linting with ESLint（p636）

> [!abstract] 术语三连
> | 术语 | 含义 |
> |---|---|
> | **lint** | ★ **在编程中，术语 lint 指这样一类代码：虽然技术上正确，但难看、或可能是 bug、或在某方面不是最优** |
> | **linter** | **检测代码中 lint 的工具** |
> | **linting** | **在代码上运行 linter（然后修掉 lint，使 linter 不再抱怨）的过程** |

> [!abstract] 示例代码与 ESLint 输出（原书实例，逐行照录）
> ```javascript
> var x = 'unused';
> export function factorial(x) {
>     if (x == 1) {
>       return 1;
>     } else {
>         return x * factorial(x-1)
>     }
> }
> ```
>
> ```
> $ eslint code/ch17/linty.js
> code/ch17/linty.js
>   1:1   error    Unexpected var, use let or const instead      no-var
>   1:5   error    'x' is assigned a value but never used        no-unused-vars
>   1:9   warning  Strings must use doublequote                  quotes
>   4:11  error    Expected '===' and instead saw '=='           eqeqeq
>   5:1   error    Expected indentation of 8 spaces but found 6  indent
>   7:28  error    Missing semicolon                             semi
> ✖ 6 problems (5 errors, 1 warning)
>   3 errors and 1 warning potentially fixable with the `--fix` option.
> ```

> [!abstract] 6 条规则的归类
> | 规则名 | 级别 | 说明 |
> |---|---|---|
> | **`no-var`** | error | **不该用 `var`，用 `let` 或 `const`** |
> | **`no-unused-vars`** | error | **变量被赋值但从未使用** |
> | **`quotes`** | warning | **字符串必须用双引号** |
> | **`eqeqeq`** | error | **应该用 `===` 而不是 `==`** |
> | **`indent`** | error | **缩进应为 8 个空格，实际为 6** |
> | **`semi`** | error | **缺少分号** |

> [!tip] 原书对"吹毛求疵"的平衡看法
> **linter 有时可能显得吹毛求疵。我们用双引号还是单引号真的要紧吗？**
> ★ **但另一方面：把缩进弄对对可读性很重要；用 `===` 和 `let` 而不是 `==` 和 `var` 能保护你免受微妙 bug 的伤害；而未使用的变量是你代码中的死重量 —— 没有理由留着它们。**

> [!note] 可配置性
> **ESLint 定义了大量 lint 规则，并有一个由插件组成的生态添加更多。★ 但 ESLint 是完全可配置的，你可以定义一个配置文件，把 ESLint 调成恰好强制你想要的那些规则、且只有那些规则。**

#### 17.2 JavaScript Formatting with Prettier（p637）

> [!abstract] Prettier 的定位
> **有些项目使用 linter 的原因之一，是强制一致的编码风格，以便当一个程序员团队在共享代码库上工作时，他们使用兼容的代码约定。这包括代码缩进规则，但也可以包括：偏好哪种引号、`for` 关键字与其后的左括号之间是否应有空格等等。**
> ★ **通过 linter 强制代码格式规则的现代替代方案是：采用像 Prettier 这样的工具，自动解析并重新格式化你的全部代码。**

```javascript
// 原始（能工作，但格式不合常规）
function factorial(x)
{
         if(x===1){return 1}
           else{return x*factorial(x-1)}
}
```

```javascript
// Prettier 处理后
$ prettier factorial.js
function factorial(x) {
  if (x === 1) {
    return 1;
  } else {
    return x * factorial(x - 1);
  }
}
```

> [!note] Prettier 做了什么
> **修正缩进、补上缺失的分号、在二元运算符周围加空格、并在 `{` 之后和 `}` 之前插入换行，得到看起来传统得多的代码。**

> [!abstract] 两种用法
> | 用法 | 说明 |
> |---|---|
> | **`--write`** | ★ **就地重新格式化指定文件，而不是打印重新格式化后的版本** |
> | **git commit hook** | ★ **如果你用 git 管理源代码，可以在一个 commit hook 里以 `--write` 选项调用 Prettier，这样代码在签入前会被自动格式化** |
> | **编辑器保存时自动运行** | ★ **如果你把代码编辑器配置成每次保存文件时自动运行它，Prettier 尤其强大。作者的话："写得很潦草的代码，看到它被自动修好，我觉得这是一种解放。"** |

> [!note] 配置哲学 + 作者的自白
> - **Prettier 是可配置的，但它只有很少几个选项：可以选择最大行长度、缩进量、是否使用分号、字符串用单引号还是双引号，以及其他几项。★ 一般而言，Prettier 的默认选项相当合理。思想是：你为项目采用 Prettier，然后就再也不用考虑代码格式化了。**
> - ★ **作者个人很喜欢在 JavaScript 项目上使用 Prettier，但本书中的代码没有用它 —— 因为在他很多代码里，他依赖仔细的手工排版来让注释垂直对齐，而 Prettier 会把它们弄乱。**

#### 17.3 Unit Testing with Jest（p638）

> [!abstract] 为什么选 Jest
> **编写测试是任何非平凡编程项目的重要部分。像 JavaScript 这样的动态语言支持能大幅减少编写测试所需工作量的测试框架，几乎让写测试变得有趣！**
> ★ **JavaScript 有很多测试工具和库，许多是以模块化方式编写的，因此你可以挑一个库做 test runner、另一个库做断言、第三个做 mocking。不过本节描述 Jest —— 它是一个流行的框架，把你需要的一切都包含在单个包里。**

> [!abstract] 被测函数
> ```javascript
> const getJSON = require("./getJSON.js");
> /**
>  * getTemperature() takes the name of a city as its input, and returns
>  * a Promise that will resolve to the current temperature of that city,
>  * in degrees Fahrenheit. It relies on a (fake) web service that returns
>  * world temperatures in degrees Celsius.
>  */
> module.exports = async function getTemperature(city) {
>     // Get the temperature in Celsius from the web service
>     let c = await getJSON(
>         `https://globaltemps.example.com/api/city/${city.toLowerCase()}`
>     );
>     // Convert to Fahrenheit and return that value.
>     return (c * 5 / 9) + 32;  // TODO: double-check this formula
> };
> ```
> ★ **注意代码里的 `// TODO: double-check this formula` —— 这个公式其实是错的（后面测试会抓出来）。**

> [!abstract] 测试目标与手段
> **对这个函数的一组好的测试可能会验证：`getTemperature()` 抓取的是正确的 URL，并且它正确地进行温标转换。**
> ★ **手段：定义 `getJSON()` 的一个 mock 实现，使测试不会真的发起网络请求。★ 而且因为 `getTemperature()` 是 async 函数，测试也是 async 的 —— 测试异步函数可能很棘手，但 Jest 让它相对容易。**

```javascript
// Import the function we are going to test
const getTemperature = require("./getTemperature.js");
// And mock the getJSON() module that getTemperature() depends on
jest.mock("./getJSON");
const getJSON = require("./getJSON.js");
// Tell the mock getJSON() function to return an already resolved Promise
// with fulfillment value 0.
getJSON.mockResolvedValue(0);
// Our set of tests for getTemperature() begins here
describe("getTemperature()", () => {
    // This is the first test. We're ensuring that getTemperature() calls
    // getJSON() with the URL that we expect
    test("Invokes the correct API", async () => {
        let expectedURL = "https://globaltemps.example.com/api/city/vancouver";
        let t = await(getTemperature("Vancouver"));
        // Jest mocks remember how they were called, and we can check that.
        expect(getJSON).toHaveBeenCalledWith(expectedURL);
    });
    // This second test verifies that getTemperature() converts
    // Celsius to Fahrenheit correctly
    test("Converts C to F correctly", async () => {
        getJSON.mockResolvedValue(0);                // If getJSON returns 0C
        expect(await getTemperature("x")).toBe(32);  // We expect 32F
        // 100C should convert to 212F
        getJSON.mockResolvedValue(100);              // If getJSON returns 100C
        expect(await getTemperature("x")).toBe(212); // We expect 212F
    });
});
```

> [!abstract] Jest 核心 API 速查
> | API | 作用 |
> |---|---|
> | **`jest.mock("./getJSON")`** | **mock 掉被测模块依赖的那个模块** |
> | **`getJSON.mockResolvedValue(0)`** | ★ **告诉 mock 的 `getJSON()` 返回一个已兑现、兑现值为 0 的 Promise** |
> | **`describe(name, fn)`** | **一组测试的容器** |
> | **`test(name, asyncFn)`** | **单个测试** |
> | **`expect(fn).toHaveBeenCalledWith(arg)`** | ★ **Jest 的 mock 会记住它们是如何被调用的，可以据此断言** |
> | **`expect(v).toBe(x)`** | **`Object.is` 相等性断言** |

> [!abstract] 第一次运行：测试抓住了 bug
> ```
> $ jest getTemperature
>  FAIL  ch17/getTemperature.test.js
>   getTemperature()
>     ✓ Invokes the correct API (4ms)
>     ✕ Converts C to F correctly (3ms)
>   ● getTemperature() › Converts C to F correctly
>     expect(received).toBe(expected) // Object.is equality
>     Expected: 212
>     Received: 87.55555555555556
>       29 |         // 100C should convert to 212F
>       30 |         getJSON.mockResolvedValue(100); // If getJSON returns 100C
>     > 31 |         expect(await getTemperature("x")).toBe(212); // Expect 212F
>          |                                           ^
>       32 |     });
>       33 | });
>       34 |
>       at Object.<anonymous> (ch17/getTemperature.test.js:31:43)
> Test Suites: 1 failed, 1 total
> Tests:       1 failed, 1 passed, 2 total
> Snapshots:   0 total
> Time:        1.403s
> Ran all test suites matching /getTemperature/i.
> ```
>
> ★ **诊断：`getTemperature()` 的实现用了错误的 C→F 转换公式。它乘 5 除 9，而不是乘 9 除 5。**

> [!abstract] 修好后：`--coverage` 覆盖率报告
> ```
> $ jest --coverage getTemperature
>  PASS  ch17/getTemperature.test.js
>   getTemperature()
>     ✓ Invokes the correct API (3ms)
>     ✓ Converts C to F correctly (1ms)
> ------------------|--------|---------|---------|---------|------------------|
> File              | % Stmts| % Branch|  % Funcs|  % Lines| Uncovered Line #s|
> ------------------|--------|---------|---------|---------|------------------|
> All files         |   71.43|      100|    33.33|    83.33|                  |
>  getJSON.js       |   33.33|      100|        0|       50|                 2|
>  getTemperature.js|     100|      100|      100|      100|                  |
> ------------------|--------|---------|---------|---------|------------------|
> Test Suites: 1 passed, 1 total
> Tests:       2 passed, 2 total
> Snapshots:   0 total
> Time:        1.508s
> Ran all test suites matching /getTemperature/i.
> ```
>
> ★ **结论：运行测试给了我们被测模块的 100% 代码覆盖率，这正是我们想要的。它只给了 `getJSON()` 部分覆盖，但我们 mock 了那个模块、并不想测试它，所以这是预期的。**

#### 17.4 Package Management with npm（p641）

> [!abstract] 包管理器的两个核心价值
> 1. **让你轻松找到并安装像 Express、React、LitElement、Angular 这样的第三方包；**
> 2. ★ **同样重要的是：包管理器会记录你的代码依赖哪些包，并把这个信息保存进一个文件 —— 这样当别人想试用你的程序时，他们可以下载你的代码和你的依赖列表，然后用自己的包管理器安装你的代码需要的全部第三方包。**

> [!note] 交叉引用
> **npm 是与 Node 捆绑在一起的包管理器，在 §16.1.5 已介绍过。★ 但它对客户端 JavaScript 编程同样有用，就像它对用 Node 做服务器端编程一样。**

> [!abstract] 常用命令
> | 命令 | 作用 |
> |---|---|
> | **`npm install`** | ★ **读取 `package.json` 文件中列出的依赖，下载项目需要的第三方包，并把它们保存到 `node_modules/` 目录** |
> | **`npm install <package-name>`** | **安装某个特定包到项目的 `node_modules/` 目录。★ 除安装该包外，npm 还会在项目的 `package.json` 文件中记录这条依赖 —— 正是这种记录方式让其他人只需输入 `npm install` 就能安装那些依赖** |
> | ★ **`npm install --save-dev prettier`** | **安装并记"dev dependency"（开发依赖）：开发者做项目所需的工具，但实际运行代码并不需要。例如项目用 Prettier 确保所有代码格式一致，那么 Prettier 就是一个 dev dependency** |
> | ★ **`npm install -g eslint jest`** | **`-g`（global）全局安装开发者工具，这样即使代码不属于一个有 `package.json` 文件和 `node_modules/` 目录的正式项目，也能随处访问** |
> | **`npm uninstall` / `npm update`** | **顾名思义** |
> | ★ **`npm audit --fix`** | **有意思的命令：用于发现并修复依赖中的安全漏洞** |

```
$ npm install -g eslint jest
/usr/local/bin/eslint -> /usr/local/lib/node_modules/eslint/bin/eslint.js
/usr/local/bin/jest -> /usr/local/lib/node_modules/jest/bin/jest.js
+ jest@24.9.0
+ eslint@6.7.2
added 653 packages from 414 contributors in 25.596s
$ which eslint
/usr/local/bin/eslint
$ which jest
/usr/local/bin/jest
```

```
$ npm audit --fix
                       === npm audit security report ===
found 0 vulnerabilities
 in 876354 scanned packages
```

> [!tip] `npx`：运行本地安装的工具
> ★ **当你为一个项目在本地安装像 ESLint 这样的工具时，`eslint` 脚本会出现在 `./node_modules/.bin/eslint`，这让命令跑起来很别扭。**
> ⇒ **幸运的是，npm 捆绑了一个名为 "npx" 的命令，你可以用它以 `npx eslint` 或 `npx jest` 这样的命令来运行本地安装的工具。★（而且如果你用 `npx` 调用一个尚未安装的工具，它会替你安装它。）**

> [!note] 生态
> **npm 背后的公司还维护着 https://npmjs.com 包仓库，里面有数十万个开源包。★ 但你不必非要用 npm 这个包管理器来访问这个包仓库：替代品包括 yarn 和 pnpm。**

#### 17.5 Code Bundling（p642）

> [!abstract] 打包器做什么（核心机制）
> **如果你在写一个要在 web 浏览器中运行的大型 JavaScript 程序，你可能会想用一个代码打包工具，尤其是当你使用以模块形式交付的外部库时。**
> ★ **Web 开发者使用 ES6 模块（§10.3）已经有多年了，远早于 `import` 和 `export` 关键字在 web 上被支持。为了做到这一点，程序员使用一个打包器工具：它从程序的主入口点（或各入口点）出发，沿着 `import` 指令的树找到程序依赖的所有模块，然后把所有那些单独的模块文件合并成单个 JavaScript 代码 bundle，并重写 `import` 和 `export` 指令使代码以这种新形式工作。**
> ⇒ **结果是一个能被加载进不支持模块的 web 浏览器的单一代码文件。**

> [!warning] 现在浏览器普遍支持 ES6 模块了，为什么还打包？
> ★ **ES6 模块如今几乎被 web 浏览器普遍支持，但 web 开发者仍然倾向于使用代码打包器，至少在发布生产代码时如此。**
> ★ **开发者发现：当用户首次访问网站时加载"一个中等大小的 bundle"，比加载许多小模块，用户体验更好。**

> [!note] 原书边栏：web 性能的唯一确定变量
> **web 性能是一个 notoriously tricky 的话题，有大量变量要考虑，包括浏览器厂商持续的改进，所以确定加载代码最快方式的唯一办法是彻底测试并仔细测量。**
> ★ **但请记住，有一个变量完全在你掌控之中：代码体积。更少的 JavaScript 代码总是比更多的 JavaScript 代码加载和运行得更快！**

> [!abstract] 三个主流打包器的取舍（原书对比）
> | 打包器 | 特点 |
> |---|---|
> | **webpack** | ★ **存在时间长、有大量插件生态、高度可配置、能支持较老的非模块库。★ 但它也可能复杂且难以配置。** |
> | **Rollup** | **（与 webpack、Parcel 一起被列为常用打包器）** |
> | **Parcel** | ★ **位于另一端：意图作为"零配置"替代方案，只做正确的事。** |
>
> **原书的总体判断：打包器的基本特性大致相同，它们的区别在于可配置程度或使用难易程度。**

> [!abstract] 打包器提供的附加特性（★ 原书逐条）
> | # | 特性 |
> |---|---|
> | **1** | **多入口点：一个多页面 web 应用可以为每个页面写不同的入口点。打包器通常允许你为每个入口点创建一个 bundle，或创建一个支持多入口点的单一 bundle。** |
> | **2** | ★ **动态 `import()`：程序可以用函数形式的 `import()`（§10.3.6）代替静态形式，在实际需要时动态加载模块，而不是在程序启动时静态加载它们。这常常是改善程序启动时间的好办法。支持 `import()` 的打包器可能输出多个 bundle：一个在启动时加载，一个或多个在需要时动态加载。★ 如果程序中只有少数几处 `import()` 调用、且它们加载的模块依赖集相对不相交，这能工作得很好；如果动态加载的模块共享依赖，那么要算出该产出多少个 bundle 就变得棘手，你很可能必须手动配置打包器来解决。** |
> | **3** | ★ **source map：打包器通常能输出一个 source map 文件，定义 bundle 中的代码行与原始源文件中对应行之间的映射。这让浏览器开发者工具能在原始的、未打包的位置自动显示 JavaScript 错误。** |
> | **4** | ★ **tree-shaking：有时你 `import` 一个模块却只用到了它的少数几个特性。好的打包器能分析代码以确定哪些部分未被使用、可以从 bundle 中省略。这个特性有个异想天开的名字 "tree-shaking"（摇树）。** |
> | **5** | ★ **插件式架构：支持让你 import 并打包"实际上不是 JavaScript 代码文件"的"模块"。例如你的程序包含一个大型 JSON 兼容数据结构，可以配置打包器让你把该数据结构移到一个单独的 JSON 文件，然后用 `import widgets from "./big-widget-list.json"` 这样的声明把它 import 进程序。类似地，把 CSS 嵌入 JavaScript 程序的 web 开发者可以用打包器插件来 import CSS 文件。★ 但要注意：如果你 import 任何非 JavaScript 文件的东西，你就是在用一个非标准的 JavaScript 扩展，并使你的代码依赖于打包器工具。** |
> | **6** | ★ **文件系统监视器：在像 JavaScript 这种不需要编译的语言里，运行打包器感觉像是一个编译步骤，而每次改完代码都要先跑一次打包器才能在浏览器里运行，令人沮丧。打包器通常支持文件系统监视器，检测项目目录中任何文件的编辑并自动重新生成必要的 bundle。有了这个特性，你通常可以保存代码然后立刻刷新浏览器窗口来试用。** |
> | **7** | ★ **hot module replacement（热模块替换）：有些打包器还支持面向开发者的这个模式 —— 每次 bundle 被重新生成时，它会被自动加载进浏览器。当它工作时，对开发者来说是一种神奇的体验，但底层有一些技巧在起作用，而且它并不适合所有项目。** |

#### 17.6 Transpilation with Babel（p644）

> [!abstract] Babel 是什么
> ★ **Babel 是一个把"用现代语言特性编写的 JavaScript"编译成"不使用那些现代语言特性的 JavaScript"的工具。因为它把 JavaScript 编译成 JavaScript，Babel 有时被称为 "transpiler"（转译器）。**
> **Babel 被创造出来，是为了让 web 开发者能使用 ES6 及以后的新语言特性，同时仍然 targeting 只支持 ES5 的 web 浏览器。**

> [!abstract] 转换难易度与 source map
> - **像 `**` 求幂运算符和箭头函数这样的语言特性，可以相对容易地被转换成 `Math.pow()` 和函数表达式。**
> - ★ **其他语言特性，如 `class` 关键字，需要复杂得多的转换，而且一般而言 Babel 输出的代码并不打算让人读懂。**
> - ★ **但和打包工具一样，Babel 能产出 source map，把转换后的代码位置映射回它们的原始源位置，这在处理转换后的代码时帮助极大。**

> [!tip] 现在还需要 Babel 吗？
> **浏览器厂商在跟上 JavaScript 语言演进方面做得更好了，今天已经不太需要把箭头函数和 class 声明编译掉了。**
> ★ **但当你想使用最新的特性时（比如数值字面量中的下划线分隔符），Babel 仍然能帮忙。**

> [!abstract] 安装／配置／预设
> | 项 | 说明 |
> |---|---|
> | **安装与运行** | **像本章描述的大多数其他工具一样，你可以用 npm 安装 Babel，用 npx 运行它** |
> | **配置文件** | **Babel 读取一个 `.babelrc` 配置文件，告诉它你希望 JavaScript 代码如何被转换** |
> | **presets** | ★ **Babel 定义"预设（presets）"，你可以根据想使用哪些语言扩展、以及想多激进地转换标准语言特性来从中选择。★ 其中一个有意思的预设用于通过 minification（压缩：去掉注释和空白、重命名变量等）来压缩代码** |
> | **与打包器配合** | ★ **如果你同时使用 Babel 和一个代码打包工具，你也许可以把打包器设置成在为你构建 bundle 时自动对你的 JavaScript 文件运行 Babel。这可以是一个方便的选择，因为它简化了产出可运行代码的过程。例如 webpack 支持一个 "babel-loader" 模块，你可以安装并配置它，在每个 JavaScript 模块被打包时对其运行 Babel。** |

> [!note] Babel 的另一个主要用途
> ★ **尽管今天转换核心 JavaScript 语言的需求变少了，Babel 仍被普遍用于支持对语言的非标准扩展 —— 接下来的两节将描述其中两个这样的语言扩展。**

#### 17.7 JSX: Markup Expressions in JavaScript（p645）

> [!abstract] JSX 是什么
> ★ **JSX 是核心 JavaScript 的一个扩展，它使用 HTML 风格的语法来定义一棵元素树。JSX 与用于 web 用户界面的 React 框架联系最紧密。在 React 中，用 JSX 定义的元素树最终作为 HTML 被渲染进 web 浏览器。**
> ★ **即使你自己没有使用 React 的计划，它的流行意味着你很可能会看到使用 JSX 的代码。本节解释你需要知道什么才能看懂它。**
> **（本节是关于 JSX 语言扩展，而不是关于 React；它只解释足够多的 React 来为 JSX 语法提供上下文。）**

> [!note] 原书笔误（照录并标注）
> **原文 "what you need to know to make sense of of it" 中多了一个 `of`。此为原书笔误。**

> [!abstract] 类比的语法定位
> **你可以把一个 JSX 元素看作一种新的 JavaScript 表达式语法：**
> | 字面量 | 定界符 |
> |---|---|
> | **字符串字面量** | **引号** |
> | **[[正则表达式]] 字面量** | **斜杠** |
> | ★ **JSX 表达式字面量** | **尖括号** |

```javascript
let line = <hr/>;
```

> [!abstract] Babel 的转换：JSX → 函数调用
> **如果你使用 JSX，你需要用 Babel（或类似工具）把 JSX 表达式编译成常规 JavaScript。★ 这个转换足够简单，以至于有些开发者选择不使用 JSX 而使用 React。**
> **Babel 把这个赋值语句中的 JSX 表达式转换成一个简单的函数调用：**
> ```javascript
> let line = React.createElement("hr", null);
> ```

> [!abstract] 属性 → 第二个参数对象
> **JSX 语法是类 HTML 的，而且像 HTML 元素一样，React 元素可以有属性：**
> ```javascript
> let image = <img src="logo.png" alt="The JSX logo" hidden/>;
> ```
> ★ **当一个元素有一个或多个属性时，它们变成作为第二个参数传给 `createElement()` 的那个对象的属性：**
> ```javascript
> let image = React.createElement("img", {
>               src: "logo.png",
>               alt: "The JSX logo",
>               hidden: true
> ```

> [!abstract] 子元素与任意深度嵌套（p646）
> **像 HTML 元素一样，JSX 元素可以有字符串和其他元素作为子元素。正如 JavaScript 的算术运算符可以用来写任意复杂的算术表达式，JSX 元素也可以任意深度嵌套来创建元素树：**

```javascript
let sidebar = (
  <div className="sidebar">
    <h1>Title</h1>
    <hr/>
    <p>This is the sidebar content</p>
  </div>
);
```

> ★ **常规的 JavaScript 函数调用表达式也可以任意深度嵌套，这些嵌套的 JSX 表达式翻译成一组嵌套的 `createElement()` 调用。**
> ★ **当一个 JSX 元素有子元素时，那些子元素（通常是字符串和其他 JSX 元素）作为第三个及后续参数被传入：**

```javascript
let sidebar = React.createElement(
    "div", { className: "sidebar"},  // This outer call creates a <div>
    React.createElement("h1", null,  // This is the first child of the <div/>
                        "Title"),    // and its own first child.
    React.createElement("hr", null), // The second child of the <div/>.
    React.createElement("p", null,   // And the third child.
                        "This is the sidebar content"));
```

> [!abstract] `React.createElement()` 的返回值与可配置性
> - **`React.createElement()` 返回的值是一个普通的 JavaScript 对象，React 用它来在浏览器窗口中渲染输出。**（★ 本节是关于 JSX 语法而不是 React，所以不深入返回的 `Element` 对象或渲染过程。）
> - ★ **值得注意的是：你可以配置 Babel，把 JSX 元素编译成对一个不同函数的调用。所以如果你认为 JSX 语法是表达其他种类的嵌套数据结构的有用方式，你可以把它用于你自己的非 React 用途。**

> [!abstract] 在 JSX 中嵌入 JavaScript 表达式（p647）
> ★ **JSX 语法的一个重要特性是：你可以在 JSX 表达式中嵌入常规的 JavaScript 表达式。在 JSX 表达式内，花括号中的文本被解释为纯 JavaScript。这些嵌套表达式既可作为属性值，也可作为子元素。**

```javascript
function sidebar(className, title, content, drawLine=true) {
  return (
    <div className={className}>
      <h1>{title}</h1>
      { drawLine && <hr/> }
      <p>{content}</p>
    </div>
  );
}
```

> [!tip] 类比的解释
> **花括号语法可能让你想起用 `${}` 在字符串中包含 JavaScript 表达式的模板字面量。既然我们知道 JSX 表达式编译成函数调用，那么"可以包含任意 JavaScript 表达式"就不应令人惊讶 —— 因为函数调用本来也可以用任意表达式来书写。**

```javascript
// Babel 翻译结果
function sidebar(className, title, content, drawLine=true) {
  return React.createElement("div", { className: className },
                             React.createElement("h1", null, title),
                             drawLine && React.createElement("hr", null),
                             React.createElement("p", null, content));
}
```

> [!abstract] `&&` 短路惯用法（★ 高频）
> **注意这里对 `drawLine` 参数和短路 `&&` 运算符做的一个巧妙手法：**
> - **如果只用三个参数调用 `sidebar()`，那么 `drawLine` 默认为 `true`，外层 `createElement()` 调用的第四个参数就是 `<hr/>` 元素；**
> - ★ **但如果给 `sidebar()` 传 `false` 作为第四个参数，那么外层 `createElement()` 调用的第四个参数求值为 `false`，于是 `<hr/>` 元素永远不会被创建。**
> - ★ **这种 `&&` 的用法是 JSX 中"根据某个其他表达式的值有条件地包含或排除一个子元素"的常见惯用法。（它之所以在 React 中有效，是因为 React 简单地忽略为 `false` 或 `null` 的子元素，不为它们产生任何输出。）**

> [!abstract] 表达式不限于简单值：对象、数组、函数（p647）
> **当你在 JSX 表达式中使用 JavaScript 表达式时，你并不局限于前面例子里那种简单值（字符串和布尔值）。任何 JavaScript 值都是允许的。事实上，在 React 编程中使用对象、数组和函数相当常见。**

```javascript
// Given an array of strings and a callback function return a JSX element
// representing an HTML <ul> list with an array of <li> elements as its child.
function list(items, callback) {
  return (
    <ul style={ {padding:10, border:"solid red 4px"} }>
      {items.map((item,index) => {
        <li onClick={() => callback(index)} key={index}>{item}</li>
      })}
    </ul>
  );
}
```

> [!note] 三个要点
> 1. ★ **`<ul>` 元素的 `style` 属性值是对象字面量 —— 注意这里需要双层花括号（外层是 JSX 的"嵌入表达式"，内层才是对象字面量本身）。**
> 2. ★ **`<ul>` 元素只有一个子元素，但那个子元素的值是一个数组 —— 即对输入数组用 `map()` 创建出的 `<li>` 元素数组。（这在 React 中有效，因为 React 库在渲染时会把元素的子元素"拍平"：一个带有一个数组子元素的元素，等同于把该数组的每个元素都作为子元素。）**
> 3. **每个嵌套的 `<li>` 元素有一个 `onClick` 事件处理器属性，其值是一个箭头函数。**

> [!warning] 原书疑似笔误（照录并标注）
> ★ **上面 `items.map((item,index) => { ... })` 用的是花括号块体，块体内只有一条 JSX 语句却没有 `return`，因此该回调会返回 `undefined`。而原书紧接着给出的 Babel 编译结果却是表达式体（`items.map((item, index) => React.createElement(...))`）。二者不一致 —— 按编译结果反推，JSX 版本应为 `(item,index) => ( <li .../> )`。此处按原书照录并标注。**

```javascript
// 编译后的纯 JavaScript（作者用 Prettier 格式化过）
function list(items, callback) {
  return React.createElement(
    "ul",
    { style: { padding: 10, border: "solid red 4px" } },
    items.map((item, index) =>
      React.createElement(
        "li",
        { onClick: () => callback(index), key: index },
        item
      )
    )
  );
}
```

> [!abstract] 对象展开运算符 `...`（p648，参见 §6.10.4）
> **在 JSX 中使用对象表达式的另一个用途，是用对象展开运算符一次指定多个属性。假设你发现自己在写大量重复同一组属性的 JSX 表达式，你可以把那些属性定义为一个对象的属性，然后把它们"展开进"你的 JSX 元素：**

```javascript
let hebrew = { lang: "he", dir: "rtl" }; // Specify language and direction
let shalom = <span className="emphasis" {...hebrew}>שלום</span>;
```

```javascript
// Babel 编译为使用一个 _extends() 函数（原书省略其定义），
// 把 className 属性与 hebrew 对象中包含的属性合并起来：
let shalom = React.createElement("span",
                                 _extends({className: "emphasis"}, hebrew),
                                 "\u05E9\u05DC\u05D5\u05DD");
```

> [!abstract] 大写标识符 = 组件（★ 最后一条重要特性，p648）
> **如你所见，所有 JSX 元素都在左尖括号之后紧跟一个标识符。**
> | 首字母 | 解释 | 传给 `createElement()` 的第一个参数 |
> |---|---|---|
> | ★ **小写** | **标识符被当作字符串传入**（到目前为止所有例子都是小写） | **字符串** |
> | ★ **大写** | **标识符被当作真正的标识符，传给 `createElement()` 的是该标识符的 JavaScript 值** | **该标识符的值** |
>
> ⇒ **这意味着 JSX 表达式 `<Math/>` 编译成的 JavaScript 代码会把全局 `Math` 对象传给 `React.createElement()`。**

> [!abstract] React 组件（p649）
> ★ **对 React 而言，这种"把非字符串值作为第一个参数传给 `createElement()`"的能力使得创建组件成为可能。组件是这样一种写法：用一个简单的 JSX 表达式（使用大写的组件名）来代表一个更复杂的表达式（使用小写的 HTML 标签名）。**
> **在 React 中定义一个新组件最简单的方式是：写一个函数，接受一个 "props 对象"作为参数，并返回一个 JSX 表达式。★ props 对象只是一个表示属性值的 JavaScript 对象，就像作为第二个参数传给 `createElement()` 的那些对象。**

```javascript
function Sidebar(props) {
  return (
    <div>
      <h1>{props.title}</h1>
      { props.drawLine && <hr/> }
      <p>{props.content}</p>
    </div>
  );
}
```

> [!note] 与之前的 `sidebar()` 的两点区别
> - **名字以大写字母开头；**
> - ★ **接受单个对象参数而不是多个独立参数。**
> ⇒ **这使它成为一个 React 组件，意味着它可以在 JSX 表达式中代替一个 HTML 标签名被使用：**

```javascript
let sidebar = <Sidebar title="Something snappy" content="Something wise"/>;
```

```javascript
// 这个 <Sidebar/> 元素编译为：
let sidebar = React.createElement(Sidebar, {
  title: "Something snappy",
  content: "Something wise"
});
```

> [!tip] 渲染时发生了什么
> ★ **这是一个简单的 JSX 表达式，但当 React 渲染它时，它会把第二个参数（Props 对象）传给第一个参数（`Sidebar()` 函数），并用该函数返回的 JSX 表达式来替代 `<Sidebar>` 表达式的位置。**

#### 17.8 Type Checking with Flow（p650）

> [!abstract] Flow 的工作流（四步）
> 1. **开始用 Flow 语言扩展写代码，添加类型注解；**
> 2. **运行 Flow 工具分析你的代码并报告类型错误；**
> 3. **修好错误、准备运行代码时，★ 用 Babel（也许作为代码打包过程的一部分自动进行）把 Flow 类型注解从代码中剥离出去；**
> 4. **运行标准的 JavaScript。**
>
> ★ **Flow 语言扩展的一个好处是：不存在任何 Flow 必须编译或转换的新语法 —— 你用 Flow 语言扩展给代码加注解，而 Babel 所要做的全部事情就是把那些注解剥离掉，把你的代码还原成标准 JavaScript。**

> [!abstract] TypeScript Versus Flow（p650）
> | 对比项 | **Flow** | **TypeScript** |
> |---|---|---|
> | **本质** | ★ **一个狭窄的语言扩展：只给 JavaScript 加类型注解，此外无他** | ★ **JavaScript 的一个扩展，既加类型也加其他语言特性** |
> | **工具** | **Flow 类型检查工具** | ★ **TypeScript 编译器 `tsc` 把 TypeScript 程序编译成 JavaScript 程序，并在过程中分析它们、报告类型错误，方式与 Flow 大致相同。★ `tsc` 不是 Babel 插件，它是自己的独立编译器** |
> | **注解语法** | **简单类型注解通常与 TypeScript 写法相同；★ 更高级的类型标注上两者语法分道扬镳，但意图与价值相同** | 同左 |
> | **诞生时间** | —— | **2012 年发布，早于 ES6 —— 那时 JavaScript 还没有 `class` 关键字、`for/of` 循环、[[模块]] 或 [[Promise]]** |
> | **额外关键字** | **无** | ★ **有 JavaScript 中根本不存在的 `enum` 和 `namespace` 关键字** |
> | **IDE 集成** | —— | ★ **在 2020 年，TypeScript 与 IDE 和代码编辑器（尤其是 VSCode，它和 TypeScript 一样来自微软）的集成比 Flow 更好** |

> [!note] 作者为什么在本节讲 Flow 而不是 TypeScript
> ★ **归根结底，这是一本关于 JavaScript 的书，我在这里覆盖 Flow 而不是 TypeScript，是因为我不想把焦点从 JavaScript 上移开。**
> ★ **但你在这里学到的关于"给 JavaScript 加类型"的一切，如果你决定为你的项目采用 TypeScript，都会对你有帮助。**

> [!abstract] 作者对 Flow 的亲身体会
> - **使用 Flow 需要投入（commitment），但我发现对于中型和大型项目，这些额外的努力是值得的。给代码加类型注解、每次编辑代码后运行 Flow、修复它报告的类型错误 —— 这都要花额外时间。**
> - ★ **但作为回报，Flow 会强制执行良好的编码纪律，不允许你走那些可能导致 bug 的捷径。当我在使用 Flow 的项目上工作时，它在我自己的代码中发现的错误数量让我印象深刻。能在那些问题变成 bug 之前修掉它们，这种感觉很棒，并让我对自己的代码正确性更有信心。**
> - **刚开始用 Flow 时，我发现有时很难理解它为什么抱怨我的代码。但经过一些练习，我开始理解它的错误消息，并发现通常只需对我的代码做很小的改动，就能让它更安全并满足 Flow。**
> - ★ **作者的忠告：如果你仍然觉得自己还在学习 JavaScript 本身，我不推荐使用 Flow。但一旦你对这门语言有了信心，把 Flow 加入你的 JavaScript 项目会推动你把编程技能提升到下一个层次。而这，真的就是我把本书最后一节献给一个 Flow 教程的原因：因为学习 JavaScript 类型系统让我们得以一窥另一种层次、或者说另一种风格的编程。**

> [!note] 原书脚注 1（p669）
> **如果你用 Java 编过程，你可能在第一次写一个使用类型参数的泛型 API 时经历过类似的事情。我发现 Flow 的学习过程与我 2004 年 Java 加入泛型时所经历的非常相似。**

> [!note] 本节范围
> **本节是一个教程，并不试图全面覆盖 Flow。如果你决定试用 Flow，你几乎肯定最终会花时间读 https://flow.org 的文档。★ 但另一方面，你不需要先掌握 Flow 类型系统才能开始在项目中实际使用它 —— 这里描述的 Flow 的简单用法就能带你走很远。**

##### 17.8.1 Installing and Running Flow（p651）

> [!abstract] 安装与运行
> | 操作 | 命令 |
> |---|---|
> | **全局安装** | **`npm install -g flow-bin` → 之后用 `flow` 运行** |
> | **项目本地安装** | **`npm install --save-dev flow-bin` → 之后用 `npx flow` 运行** |
> | ★ **初始化** | **`flow --init`（在项目根目录第一次运行），创建一个 `.flowconfig` 配置文件。你可能永远不需要往这个文件里加任何东西，★ 但 Flow 需要它来知道你的项目根目录在哪里** |

> [!warning] 选择性加入（opt-in）机制（★ 关键设计）
> ★ **当你运行 Flow 时，它会找到项目中所有的 JavaScript 源代码，但它只对那些"选择加入"了类型检查的文件报告类型错误 —— 加入的方式是在文件顶部添加 `// @flow` 注释。**
> ★ **这种 opt-in 行为很重要，因为它意味着你可以为既有项目采用 Flow，然后开始一个文件一个文件地转换你的代码，而不会被那些尚未转换的文件上的错误和警告打扰。**

> [!abstract] 不加注解也能查错：两个真实例子
> **即使你做的全部事情只是用 `// @flow` 注释选择加入，Flow 也可能在你的代码中发现错误。★ 即使你不用 Flow 语言扩展、不给代码加任何类型注解，Flow 类型检查工具仍然能对你程序中的值做出推断，并在你不一致地使用它们时提醒你。**

```
Error ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈ variableReassignment.js:6:3
Cannot assign 1 to i.r because:
 • property r is missing in number [1].
     2│ let i = { r: 0, i: 1 };    // The complex number 0+1i
 [1] 3│ for(i = 0; i < 10; i++) {  // Oops! The loop variable overwrites i
     4│     console.log(i);
     5│ }
     6│ i.r = 1;                   // Flow detects the error here
```

> [!note] 解读
> **这里我们先声明变量 `i` 并给它赋一个对象。然后我们再次把 `i` 用作循环变量，覆盖掉那个对象。Flow 注意到了这一点，并在我们试图把 `i` 当作仍然持有对象来用时标记错误。（★ 一个简单的修法是写成 `for(let i = 0;`，使循环变量成为循环的局部变量。）**

```
Error ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈ size.js:3:14
Cannot get x.length because property length is missing in Number [1].
     1│ // @flow
     2│ function size(x) {
     3│     return x.length;
     4│ }
 [1] 5│ let s = size(1000);
```

> [!note] 解读
> **Flow 看到 `size()` 函数接受单个参数。它不知道那个参数的类型，但它能看到该参数被期望有一个 `length` 属性。当它看到这个 `size()` 函数被以一个数字参数调用时，它正确地把它标记为错误 —— 因为数字没有 `length` 属性。**

##### 17.8.2 Using Type Annotations（p653）

> [!abstract] 变量注解
> **当你声明一个 JavaScript 变量时，可以在变量名后面跟一个冒号和类型来给它添加 Flow 类型注解：**
> ```javascript
> let message: string = "Hello world";
> let flag: boolean = false;
> let n: number = 42;
> ```
> ★ **即使你不加注解，Flow 也会知道这些变量的类型：它能看到你给每个变量赋了什么值，并对此保持跟踪。**
> ★ **但如果你加了类型注解，Flow 就既知道变量的类型，也知道你表达了"该变量应当始终是该类型"这一意图。于是如果你给该变量赋了一个不同类型的值，Flow 会标记错误。**
> ⇒ **如果你倾向于在函数的顶部先把所有变量都声明出来、然后才使用它们，变量的类型注解尤其有用。**

> [!abstract] 函数注解
> **函数参数的类型注解与变量的类似：在函数参数名后面跟一个冒号和类型名。★ 给函数加注解时，通常也为函数的返回类型加注解 —— 它位于参数列表的右括号与函数体的左花括号之间。★ 不返回任何东西的函数使用 Flow 类型 `void`。**

```javascript
function size(s: string): number {
    return s.length;
}
```

> [!warning] 加了注解后，Flow 变得更严格（原书演示）
> ```
> Error ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈ size2.js:5:18
> Cannot call size with array literal bound to s because array literal [1]
> is incompatible with string [2].
>  [2] 2│ function size(s: string): number {
>      3│     return s.length;
>      4│ }
>  [1] 5│ console.log(size([1,2,3]));
> ```
> ★ **注意：现在如果我们给函数传一个数组，Flow 会标记错误 —— 即使在这种情况下函数其实是能工作的。**

> [!abstract] 箭头函数注解
> **给箭头函数加类型注解也可以，不过它会把这种通常很简洁的语法变得冗长一些：**
> ```javascript
> const size = (s: string): number => s.length;
> ```

> [!warning] `null` 与 `undefined` 的类型（★ 必背）
> ★ **关于 Flow 要理解的一件重要事情是：JavaScript 值 `null` 的 Flow 类型是 `null`，JavaScript 值 `undefined` 的 Flow 类型是 `void`。★ 但这两个值都不是任何其他类型的成员（除非你显式地加入它们）。**
> ⇒ **如果你把一个函数参数声明为 `string`，那么它必须是一个字符串；传 `null`、传 `undefined`、或省略该参数（这基本上等同于传 `undefined`）都是错误。**

```
Error ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈ size3.js:3:18
Cannot call size with null bound to s because null [1] is incompatible
with string [2].
    1│ // @flow
 [2] 2│ const size = (s: string): number => s.length;
 [1] 3│ console.log(size(null));
```

> [!abstract] 允许 null/undefined：`?` 前缀
> **如果你想允许 `null` 和 `undefined` 作为一个变量或函数参数的合法值，只需在类型前面加一个问号。例如用 `?string` 或 `?number` 代替 `string` 或 `number`。**
> ★ **但这样改之后，Flow 会有别的事情要抱怨：**

```
Error ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈ size4.js:3:14
Cannot get s.length because property length is missing in null or
undefined [1].
    1│ // @flow
 [1] 2│ function size(s: ?string): number {
    3│     return s.length;
    4│ }
    5│ console.log(size(null));
```

> [!tip] 这正是 Flow 的价值所在：逼你做 null 检查
> ★ **Flow 在这里告诉我们：写 `s.length` 是不安全的，因为在我们代码的这个位置上，`s` 可能是 `null` 或 `undefined`，而那些值没有 `length` 属性。这就是 Flow 确保我们"不走任何捷径"的地方。如果一个值可能是 null，Flow 会坚持要求我们在做任何"依赖该值不为 null"的事情之前先检查那种情况。**

```javascript
function size(s: ?string): number {
    // At this point in the code, s could be a string or null or undefined.
    if (s === null || s === undefined) {
        // In this block, Flow knows that s is null or undefined.
        return -1;
    } else {
        // And in this block, Flow knows that s is a string.
        return s.length;
    }
}
```

> [!note] 原理与简化
> - **函数刚被调用时，参数可以有不止一种类型。但通过添加类型检查代码，我们在代码里创建了一个块，在这个块中 Flow 确定地知道该参数是一个字符串。当我们在那个块中使用 `s.length` 时，Flow 不会抱怨。**
> - ★ **注意 Flow 并不要求你写这么啰嗦的代码。如果我们把 `size()` 函数体替换成 `return s ? s.length : -1;`，Flow 也会满意。**

> [!abstract] 两个问号位置的区别（★ 高频易混）
> | 写法 | 含义 |
> |---|---|
> | **`?string`（类型前的问号）** | ★ **除指定类型外，`null` 和 `undefined` 也可以作为值** |
> | **`s?: string`（参数名后的问号）** | ★ **该参数本身是可选的 —— 不传参数（或传 `undefined`，等同于省略）也可以；但如果传了一个非 `undefined` 的参数，那它必须是 `string`。★ 在这种情况下 `null` 不是合法值** |

> [!note] 已有类型小结
> **到目前为止我们讨论了基本类型 `string`、`number`、`boolean`、`null` 和 `void`，并演示了如何把它们用于变量声明、函数参数和函数返回值。下面的小节描述 Flow 支持的一些更复杂的类型。**

##### 17.8.3 Class Types（p655）

> [!abstract] 内置类作为类型
> **除了 Flow 知道的基本类型，它还知道 JavaScript 的所有内置类，并允许你用类名作为类型。下面这个函数用类型注解表明它应当以一个 `Date` 对象和一个 `RegExp` 对象被调用：**

```javascript
// @flow
// Return true if the ISO representation of the specified date
// matches the specified pattern, or false otherwise.
// E.g: const isTodayChristmas = dateMatches(new Date(), /^\d{4}-12-25T/);
export function dateMatches(d: Date, p: RegExp): boolean {
    return p.test(d.toISOString());
}
```

> [!abstract] 自定义 [[类]] 自动成为 Flow 类型
> ★ **如果你用 `class` 关键字定义自己的类，那些类自动成为有效的 Flow 类型。但为了让这件事生效，Flow 确实要求你在类中使用类型注解。★ 特别是，类的每个属性都必须声明其类型。**

```javascript
// @flow
export default class Complex {
    // Flow requires an extended class syntax that includes type annotations
    // for each of the properties used by the class.
    i: number;
    r: number;
    static i: Complex;
    constructor(r: number, i:number) {
        // Any properties initialized by the constructor must have Flow type
        // annotations above.
        this.r = r;
        this.i = i;
    }
    add(that: Complex) {
        return new Complex(this.r + that.r, this.i + that.i);
    }
}
// This assignment would not be allowed by Flow if there was not a
// type annotation for i inside the class.
Complex.i = new Complex(0,1);
```

> [!warning] 两条规则
> 1. ★ **Flow 要求一种扩展的 class 语法：类所使用的每个属性都要有类型注解。**
> 2. ★ **由构造器初始化的任何属性，都必须在上面有 Flow 类型注解。**（**如果类里没有为 `i` 加类型注解，上面的 `Complex.i = new Complex(0,1);` 这个赋值就不会被 Flow 允许。**）

##### 17.8.4 Object Types（p656）

> [!abstract] 对象类型字面量
> ★ **描述一个对象的 Flow 类型看起来很像对象字面量，只是属性值被替换成了属性类型。**

```javascript
// @flow
// Given an object with numeric x and y properties, return the
// distance from the origin to the point (x,y) as a number.
export default function distance(point: {x:number, y:number}): number {
    return Math.hypot(point.x, point.y);
}
```

> [!note] **`{x:number, y:number}` 这段文本是一个 Flow 类型，就像 `string` 或 `Date` 是类型一样。★ 和任何类型一样，你可以在前面加一个问号表示 `null` 和 `undefined` 也应被允许。**

> [!abstract] 可选属性、多余属性与精确对象类型
> | 概念 | 写法 | 说明 |
> |---|---|---|
> | **可选属性** | **`{x: number, y: number, z?: number}`** | ★ **在对象类型中，你可以在任何属性名后跟一个问号，表示该属性是可选的、可以被省略。例：一个表示 2D 或 3D 点的对象的类型** |
> | **必需属性** | **`{x: number, y: number}`** | ★ **如果某个属性在对象类型中未标记为可选，那么它就是必需的；如果实际值中不存在相应的属性，Flow 会报告错误** |
> | **多余属性** | —— | ★ **但通常情况下，Flow 容忍额外的属性。如果你给上面的 `distance()` 函数传一个带有 `w` 属性的对象，Flow 不会抱怨** |
> | ★ **精确对象类型** | **`{\| x: number, y: number \|}`** | **如果你想让 Flow 严格强制一个对象不具有其类型中显式声明之外的属性，可以在花括号里加竖线来声明一个精确对象类型** |

> [!abstract] 对象作为字典／映射
> ★ **JavaScript 的对象有时被用作字典或字符串到值的映射。这样使用时，属性名事先未知、无法在 Flow 类型中声明。如果你这样使用对象，你仍然可以用 Flow 描述该数据结构。**
> **假设你有一个对象，其属性是世界主要城市的名称、其属性值是指定那些城市地理位置的对象。你可以这样声明这个数据结构：**

```javascript
// @flow
const cityLocations : {[string]: {longitude:number, latitude:number}} = {
    "Seattle": { longitude: 47.6062, latitude: -122.3321 },
    // TODO: if there are any other important cities, add them here.
};
export default cityLocations;
```

##### 17.8.5 Type Aliases（p657）

> [!abstract] 为什么需要类型别名
> **对象可以有 many 属性，而描述这样一个对象的 Flow 类型会很长、很难输入。而且即使是相对短的对象类型也可能令人困惑，因为它们看起来太像对象字面量了。**
> ★ **一旦超出 `number` 和 `?string` 这样的简单类型，能够为我们的 Flow 类型定义名字通常就很有用。而事实上 Flow 用 `type` 关键字正是做这件事：在 `type` 关键字后面跟一个标识符、一个等号、和一个 Flow 类型。一旦你这样做了，那个标识符就成为该类型的别名。**

```javascript
// @flow
export type Point = {
    x: number,
    y: number
};
// Given a Point object return its distance from the origin
export default function distance(point: Point): number {
    return Math.hypot(point.x, point.y);
}
```

> [!warning] `import type` 是 Flow 语言扩展，不是真的 JS import
> ★ **注意这段代码既导出 `distance()` 函数，也导出 `Point` 类型。其他模块可以用 `import type Point from './distance.js'` 来使用那个类型定义。**
> ★ **但请记住：`import type` 是一个 Flow 语言扩展，而不是真正的 JavaScript import 指令。类型导入和导出被 Flow 类型检查器使用，★ 但像所有其他 Flow 语言扩展一样，它们在代码运行之前就被剥离掉了。**

> [!tip] 作者的建议
> ★ **最后值得注意的是：与其为一个表示点的 Flow 对象类型定义一个名字，更简单、更干净的做法大概是直接定义一个 `Point` 类并用那个类作为类型。**

##### 17.8.6 Array Types（p658）

> [!abstract] 数组类型
> **描述数组的 Flow 类型是一个复合类型，它还包括数组元素的类型。**

```
Error ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈ average.js:8:16
Cannot call average with array literal bound to data because string [1]
is incompatible with number [2] in array element.
 [2]  2│ function average(data: Array<number>) {
      3│     let sum = 0;
      4│     for(let x of data) sum += x;
      5│     return sum/data.length;
      6│ }
      7│
 [1]  8│ average([1, 2, "three"]);
```

> [!abstract] 两种写法 + 元组类型
> | 类型 | 写法 | 说明 |
> |---|---|---|
> | **数组** | ★ **`Array<T>`（元素类型放在尖括号里）** 或 ★ **`T[]`（元素类型后跟一对方括号）** | **适用于元素数量任意、且所有元素类型相同的数组。作者偏好尖括号记法，因为还有其他 Flow 类型也使用这种尖括号语法** |
> | **元组（tuple）** | ★ **`[number, string]`** | **Flow 用不同语法描述元组的类型：元素数量固定的数组，每个元素可以有不同的类型。写法很简单：写出其每个元素的类型，用逗号分隔，全部包在方括号里** |

```javascript
function getStatus():[number, string] {
    return [getStatusCode(), getStatusMessage()];
}
```

> [!note] 原书提醒
> ★ **返回元组的函数用起来很别扭，除非你使用解构赋值：**
> ```javascript
> let [code, message] = getStatus();
> ```

> [!tip] 元组 + 类型别名：简单数据类型的替代方案
> ★ **解构赋值，加上 Flow 的类型别名能力，使元组好用得足以让你把它们当作简单数据类型的类的替代品：**
> ```javascript
> // @flow
> export type Color = [number, number, number, number];  // [r, g, b, opacity]
> function gray(level: number): Color {
>     return [level, level, level, 1];
> }
> function fade([r,g,b,a]: Color, factor: number): Color {
>     return [r, g, b, a/factor];
> }
> let [r, g, b, a] = fade(gray(75), 3);
> ```

> [!abstract] `Array<mixed>`：任意类型的数组
> **回到前面的 `size()` 函数，把它改成期待一个数组参数而不是字符串参数。我们希望该函数能接受任意长度的数组，所以元组类型不合适。但我们又不想把函数限制为只能处理"所有元素类型都相同"的数组。★ 解决方案是类型 `Array<mixed>`：**
> ```javascript
> // @flow
> function size(s: Array<mixed>): number {
>     return s.length;
> }
> console.log(size([1,true,"three"]));
> ```
>
> | 元素类型 | 说明 |
> |---|---|
> | ★ **`mixed`** | **表示数组的元素可以是任意类型。★ 如果我们的函数真的去索引数组并试图使用其中任何元素，Flow 会坚持要求我们用 `typeof` 检查或其他测试先确定该元素的类型，然后才能对它执行任何不安全的操作。** |
> | ★ **`any`** | **如果你愿意放弃类型检查，也可以用 `any` 代替 `mixed`：它允许你对数组中的值做任何你想做的事，而不必确保这些值是你期望的类型。** |

##### 17.8.7 Other Parameterized Types（p659）

> [!abstract] 类型参数（type parameter）
> ★ **我们已经看到：当你把一个值注解为 `Array` 时，Flow 要求你在尖括号内同时指定数组元素的类型。这个额外的类型被称为类型参数，而 `Array` 并不是唯一被参数化的 JavaScript 类。**

> [!abstract] 三个例子
> | 类型 | 写法 | 说明 |
> |---|---|
> | **`Set`** | **`Set<number>`** | ★ **JavaScript 的 `Set` 类像数组一样是元素的集合，你不能单独用 `Set` 作为类型，必须在尖括号内包含一个类型参数来指定集合中所含值的类型。（如果集合可能包含多种类型的值，你可以用 `mixed` 或 `any`。）** |
> | **`Map`** | **`Map<string, Color>`** | ★ **另一个参数化类型。这里必须指定两个类型参数：键的类型和值的类型** |
> | ★ **自定义类** | **`class Result<E, V>`** | **Flow 也允许你为自己的类定义类型参数** |

```javascript
// @flow
// Return a set of numbers with members that are exactly twice those
// of the input set of numbers.
function double(s: Set<number>): Set<number> {
    let doubled: Set<number> = new Set();
    for(let n of s) doubled.add(n * 2);
    return doubled;
}
console.log(double(new Set([1,2,3])));  // Prints "Set {2, 4, 6}"
```

```javascript
// @flow
import type { Color } from "./Color.js";
let colorNames: Map<string, Color> = new Map([
    ["red", [1, 0, 0, 1]],
    ["green", [0, 1, 0, 1]],
    ["blue", [0, 0, 1, 1]]
]);
```

> [!abstract] 自定义参数化类：`Result<E, V>`
> **下面的代码定义了一个 `Result` 类，但用一个 Error 类型和一个 Value 类型参数化该类。我们在代码中用占位符 `E` 和 `V` 表示这些类型参数。当这个类的使用者声明一个 `Result` 类型的变量时，他们会指定用来替换 `E` 和 `V` 的实际类型。变量声明可能像这样：**
> ```javascript
> let result: Result<TypeError, Set<string>>;
> ```

```javascript
// @flow
// This class represents the result of an operation that can either
// throw an error of type E or a value of type V.
export class Result<E, V> {
    error: ?E;
    value: ?V;
    constructor(error: ?E, value: ?V) {
        this.error = error;
        this.value = value;
    }
    threw(): ?E { return this.error; }
    returned(): ?V { return this.value; }
    get():V {
        if (this.error) {
            throw this.error;
        } else if (this.value === null || this.value === undefined) {
            throw new TypeError("Error and value must not both be null");
        } else {
            return this.value;
        }
    }
}
```

> [!abstract] 甚至函数也可以有类型参数
> ```javascript
> // @flow
> // Combine the elements of two arrays into an array of pairs
> function zip<A,B>(a:Array<A>, b:Array<B>): Array<[?A,?B]> {
>     let result:Array<[?A,?B]> = [];
>     let len = Math.max(a.length, b.length);
>     for(let i = 0; i < len; i++) {
>         result.push([a[i], b[i]]);
>     }
>     return result;
> }
> // Create the array [[1,'a'], [2,'b'], [3,'c'], [4,undefined]]
> let pairs: Array<[?number,?string]> = zip([1,2,3,4], ['a','b','c'])
> ```

##### 17.8.8 Read-Only Types（p660）

> [!abstract] 两个实用类型
> ★ **Flow 定义了一些特殊的参数化"工具类型（utility types）"，其名字以 `$` 开头。其中大多数有我们不打算在这里覆盖的高级用例。但其中两个在实践中相当有用：**
> | 类型 | 作用 |
> |---|---|
> | **`$ReadOnly<T>`** | **如果你有一个对象类型 `T`，想造一个该类型的只读版本，就写 `$ReadOnly<T>`** |
> | **`$ReadOnlyArray<T>`** | **描述一个元素类型为 `T` 的只读数组** |

> [!warning] 用它们的真正理由（★ 不是为了保证不可变）
> ★ **使用这些类型的理由，并不是它们能提供"对象或数组不能被修改"的任何保证（如果你想要真正的只读对象，参见 §14.2 的 `Object.freeze()`），而是因为它让你能抓住由"无意修改"引起的 bug。**
> ⇒ **如果你写的函数接受一个对象或数组参数，且不改变该对象的任何属性或数组的任何元素，那么你可以用 Flow 的只读类型之一来注解该函数参数。★ 如果你这样做了，那么当你忘记并不小心修改了输入值时，Flow 会报告错误。**

```javascript
// @flow
type Point = {x:number, y:number};
// This function takes a Point object but promises not to modify it
function distance(p: $ReadOnly<Point>): number {
    return Math.hypot(p.x, p.y);
}
let p: Point = {x:3, y:4};
distance(p)  // => 5
// This function takes an array of numbers that it will not modify
function average(data: $ReadOnlyArray<number>): number {
    let sum = 0;
    for(let i = 0; i < data.length; i++) sum += data[i];
    return sum/data.length;
}
let data: Array<number> = [1,2,3,4,5];
average(data) // => 3
```

##### 17.8.9 Function Types（p661）

> [!abstract] 为什么需要函数类型
> **我们已经看到如何添加类型注解来指定函数参数的类型和返回类型。★ 但当函数的一个参数本身就是一个函数时，我们需要能够指定那个函数参数的类型。**

> [!abstract] 写法
> ★ **要用 Flow 表达一个函数的类型：写出每个参数的类型，用逗号分隔，包在圆括号里，然后跟一个箭头和该函数的返回类型。**

```javascript
// @flow
// The type of the callback function used in fetchText() below
export type FetchTextCallback = (?Error, ?number, ?string) => void;
export default function fetchText(url: string, callback: FetchTextCallback) {
    let status = null;
    fetch(url)
        .then(response => {
            status = response.status;
            return response.text()
        })
        .then(body => {
            callback(null, status, body);
        })
        .catch(error => {
            callback(error, status, null);
        });
}
```

> [!tip] 原书提示
> **注意我们为回调函数的类型定义了一个类型别名 —— 这让签名可读性大幅提升。**

##### 17.8.10 Union Types（p662）

> [!abstract] 动机与写法
> **我们再回到 `size()` 函数。有一个"除了返回数组长度之外什么都不做"的函数并没有多大意义 —— 数组有一个非常好的 `length` 属性可以做这件事。但 `size()` 如果能接受任何种类的集合对象（数组、`Set` 或 `Map`）并返回集合中元素的数量，它可能就有用了。**
> ★ **在常规的无类型 JavaScript 中，写一个这样的 `size()` 函数很容易。用 Flow，我们需要一种方式来表达一个"允许数组、Set 和 Map，但不允许任何其他类型的值"的类型。**
> ★ **Flow 把这样的类型称为 Union 类型，并允许你通过简单地列出期望的类型、用竖线字符分隔来表达它们：**

```javascript
// @flow
function size(collection: Array<mixed>|Set<mixed>|Map<mixed,mixed>): number {
    if (Array.isArray(collection)) {
        return collection.length;
    } else {
        return collection.size;
    }
}
size([1,true,"three"]) + size(new Set([true,false])) // => 5
```

> [!note] 三个要点
> 1. ★ **Union 类型可以用"或"这个词来读 —— "一个数组或一个 Set 或一个 Map" —— 所以这种 Flow 语法使用与 JavaScript 的 OR 运算符相同的竖线字符，是有意为之的。**
> 2. ★ **我们前面看到在类型前加问号允许 `null` 和 `undefined` 值；现在你可以看出，`?` 前缀只是给类型加一个 `|null|void` 后缀的简写。**
> 3. ★ **一般而言，当你用一个 Union 类型注解一个值时，Flow 不允许你使用那个值，除非你已经做了足够的测试来弄清实际值的类型是什么。在上面的 `size()` 例子中，我们需要在试图访问参数的 `length` 属性之前显式检查参数是否是数组。★ 注意我们不必区分 `Set` 参数和 `Map` 参数 —— 那两个类都定义了 `size` 属性，所以只要参数不是数组，else 子句中的代码就是安全的。**

##### 17.8.11 Enumerated Types and Discriminated Unions（p663）

> [!abstract] 字面量类型与枚举类型
> ★ **Flow 允许你把原始字面量用作"只由那一个值组成"的类型。如果你写 `let x:3;`，那么 Flow 不允许你给该变量赋 3 以外的任何值。**
> **定义只有一个成员的类型不常有用，但一组字面量类型的 union 可能有用：**
> ```javascript
> type Answer = "yes" | "no";
> type Digit = 0|1|2|3|4|5|6|7|8|9;
> ```

> [!warning] 只接受字面量值（★ 易错）
> ```javascript
> let a: Answer = "Yes".toLowerCase(); // Error: can't assign string to Answer
> let d: Digit = 3+4;                  // Error: can't assign number to Digit
> ```
> ★ **当你使用由字面量组成的类型时，你需要理解：只有字面量值才是被允许的。**
> ★ **Flow 检查你的类型时，它实际上并不做那些计算 —— 它只是检查那些计算的类型。Flow 知道 `toLowerCase()` 返回一个字符串、`+` 运算符作用于数字时返回一个数字。即便我们知道这两个计算返回的值都在该类型范围内，Flow 无法知道这一点，于是对这两行都标记错误。**

> [!abstract] 枚举类型的典型用例
> | 例子 | 代码 |
> |---|---|
> | **扑克花色** | **`type Suit = "Clubs" \| "Diamonds" \| "Hearts" \| "Spades";`** |
> | **HTTP 状态码** | **`type HTTPStatus = \| 200 // OK \| 304 // Not Modified \| 403 // Forbidden \| 404; // Not Found`** |

> [!tip] Flow 改变了"避免字面量"这条老建议
> **新程序员常听到的一条建议是：避免在代码中使用字面量，而是定义符号常量来代表那些值。一个实际的理由是避免拼写错误问题：如果你把 `"Diamonds"` 这样的字符串字面量拼错了，JavaScript 可能永远不会抱怨，但你的代码可能不会正常工作；而如果你把一个标识符打错了，JavaScript 很可能会抛出一个你会注意到的错误。**
> ★ **有了 Flow，这条建议并不总是适用。如果你把一个变量注解为 `Suit` 类型，然后试图给它赋一个拼错的花色，Flow 会提醒你这个错误。**

> [!abstract] 可辨识联合（Discriminated Unions，p664）
> - **字面量类型的另一个重要用途是创建可辨识联合。★ 当你使用联合类型（由真正不同的类型组成，而不是由字面量组成）时，你通常必须写代码来在可能的类型之间进行区分。**
> - ★ **如果你想创建一组 Object 类型的联合，你可以通过在每个单独的 Object 类型中使用一个字面量类型，使这些类型易于区分。**
>
> **例子（承接 §16.11 的 Node worker 线程场景）：假设你在 Node 中使用一个 worker 线程，用 `postMessage()` 和 `"message"` 事件在主线程与 worker 线程之间发送基于对象的消息。worker 可能想发给主线程的消息有多种类型，但我们想写一个描述所有可能消息的 Flow Union 类型：**

```javascript
// @flow
// The worker sends a message of this type when it is done
// reticulating the splines we sent it.
export type ResultMessage = {
    messageType: "result",
    result: Array<ReticulatedSpline>, // Assume this type is defined elsewhere.
};
// The worker sends a message of this type if its code failed with an exception.
export type ErrorMessage = {
    messageType: "error",
    error: Error,
};
// The worker sends a message of this type to report usage statistics.
export type StatisticsMessage = {
    messageType: "stats",
    splinesReticulated: number,
    splinesPerSecond: number
};
// When we receive a message from the worker it will be a WorkerMessage.
export type WorkerMessage = ResultMessage | ErrorMessage | StatisticsMessage;
// The main thread will have an event handler function that is passed
// a WorkerMessage. But because we've carefully defined each of the
// message types to have a messageType property with a literal type,
// the event handler can easily discriminate among the possible messages:
function handleMessageFromReticulator(message: WorkerMessage) {
    if (message.messageType === "result") {
        // Only ResultMessage has a messageType property with this value
        // so Flow knows that it is safe to use message.result here.
        // And Flow will complain if you try to use any other property.
        console.log(message.result);
    } else if (message.messageType === "error") {
        // Only ErrorMessage has a messageType property with value "error"
        // so knows that it is safe to use message.error here.
        throw message.error;
    } else if (message.messageType === "stats") {
        // Only StatisticsMessage has a messageType property with value "stats"
        // so knows that it is safe to use message.splinesPerSecond here.
        console.info(message.splinesPerSecond);
    }
}
```

> [!note] 原书笔误（照录并标注）
> **上面两处注释 "so knows that it is safe to..." 缺少主语（应为 "so Flow knows..."）。此为原书笔误。**

#### 17.9 Summary（p665）

> [!abstract] 全书结语（原书原文要点）
> ★ **JavaScript 是当今世界上使用最多的编程语言。它是一门"活的语言"—— 一门持续演进和改进的语言 —— 被一个繁荣的库、工具和扩展生态所环绕。**
> **本章介绍了其中一些工具和扩展，但还有更多值得学习。JavaScript 生态之所以繁荣，是因为 JavaScript 开发者社区活跃而充满生机，满是那些通过博客文章、视频和会议演讲分享知识的同行。**
> ★ **当你合上这本书、走出去加入这个社区时，你会发现不乏让你保持投入并持续学习 JavaScript 的信息来源。**
>
> > [!note] 署名
> > **Best wishes, David Flanagan, March 2020**

> [!info] 语料后续内容说明
> **第 17 章至此结束（语料第 29229 行）。此后（语料 29230-31357 行）为原书的 Index（索引）部分，按字母顺序列出符号与术语及其页码，属于检索工具而非可复习的知识内容，本轮未作逐条转换。**

---

## 附录：原书索引（未展开）

> [!info] 结论
> 语料第 **29230–31357** 行经抽查确认为原书 **Index（索引）** 及书末附属页，**无新增章节正文**，因此未逐条转换。

抽查确认的分段（以语料行号计）：

| 语料行号 | 内容 | 处理 |
| --- | --- | --- |
| 29229 | `<<<PAGE 685>>>`（第 17 章末） | 已转换至 17.9 Summary |
| 29230–31306 | **Index**：先 `Symbols`（`!`、`!=`、`+`、`?.`、`??`、`=>` 等），再 A–Z 字母序术语 + 印刷版页码 | 未展开 |
| 31307–31310 | 索引尾页页码 | 未展开 |
| 31311–31318 | About the Author（David Flanagan 简介） | 未展开 |
| 31319–31347 | Colophon（封面爪哇犀牛、字体与排版说明） | 未展开 |
| 31348–31357 | O'Reilly 在线学习广告页与版权行 | 未展开 |

**为什么不逐条转换**：索引是「按字母序排列的检索工具」，其中每个条目在正文第 1–17 章中都已出现并展开；搬运成笔记只会产生 ~2000 条重复条目，对复习零增量，且会淹没正文结构。

替代检索方式（推荐）：

1. **全文搜索**：Obsidian `Ctrl+Shift+F` 搜本笔记——正文保留了全部原书英文术语（`Worker`、`preventExtensions`、`Symbol.toPrimitive` 等）与中英对照，命中率等同于查索引。
2. **页码定位**：每节标题已标注原书页码，如 `#### 14.7 Proxy Objects（p417）`，可用「p + 页码」反查。
3. **API 细节**：第 7 版已删除印刷版参考手册部分，官方建议直接查 MDN（core / client-side）与 Node.js 官方文档（server-side）。
4. **目录概览**：见本笔记开头 `## 目录概览`，按「语言核心 → 浏览器 → Node → 工具链」四层跳转。

---

## 复习检查清单

> [!tip] 使用方法
> 遮住右侧自测；**能说出要点 + 至少一个反例/坑**才算过关。括号内为原书章节号，可回正文定位。建议按「语言核心 → 宿主环境」两轮刷。

### 一、类型、值与变量（第 2–3 章）

1. JS 的两大类类型是什么？7 种原始类型分别是什么？（3.1）
2. `typeof null` 返回什么？为什么？（3.5）
3. `0.1 + 0.2 !== 0.3` 的成因与工程上的应对方式？（3.2）
4. `NaN` 有哪些反直觉特性？判断 NaN 的正确写法？（3.2）
5. `BigInt` 与 `number` 的边界：能否混算？`1n === 1` ？（3.2）
6. 字符串的 UTF-16 编码：码元 vs 码点，为什么 `length` 对 emoji 不准？如何正确遍历？（3.3）
7. **原始值不可变 + 对象引用可变**：它如何决定赋值、传参、`==` 比较、深浅拷贝的一切行为？（3.8）
8. `==` 的类型转换规则？哪些情况下 `==` 与 `===` 结果不同？（3.9 / 4.9）
9. 对象到原始值转换：`Symbol.toPrimitive` / `valueOf` / `toString` 的优先级与"+"、比较运算下的差异？（3.9）
10. `var` / `let` / `const` 在**作用域、提升、TDZ、重复声明、全局对象属性**五点上的差异？（3.10）
11. 全局变量、`var` 声明的全局、与 `globalThis` 的关系？（3.7）
12. 可选分号（ASI）的规则：哪些行首字符会"吃掉"上一行的换行？（2.6）

### 二、表达式与运算符（第 4 章）

13. `??`、`||`、`&&` 三者在**判定基准**与短路行为上的差异？（4.10 / 4.13）
14. `?.` 可选链的三种形式（`?.`、`?.[`、`?.(`）与短路范围？（4.4 / 4.13）
15. `+` 何时做加法、何时做字符串拼接？对象参与时的顺序规则？（4.8）
16. `**` 的右结合性，以及为什么 `-2 ** 2` 是语法错误？（4.8）
17. `in`、`delete`、`typeof`、`instanceof`、`void` 各自的语义边界与坑？（4.13）
18. 求值顺序与副作用：`i++ + ++i` 这类表达式为什么不该写？（4.7）

### 三、语句（第 5 章）

19. `switch` 用的是哪种相等比较？漏写 `break` 会怎样？（5.3）
20. `for`、`for/in`、`for/of` 各自遍历什么？为什么遍历数组不该用 `for/in` ？（5.4）
21. 带标签的 `break` / `continue` 用在什么场景？（5.5）
22. `try/catch/finally` 中 `finally` 里有 `return` 会覆盖什么？（5.5）
23. `"use strict"` 的生效范围（函数级 / 脚本级 / 模块默认）与主要限制？（5.6）

### 四、对象与数组（第 6–7 章）

24. 原型链的查找过程，以及**属性赋值时的屏蔽（shadowing）与 setter / 只读拦截**？（6.3 / 9.1）
25. `in`、`hasOwnProperty`、`Object.hasOwn`、`propertyIsEnumerable` 四者的区别？（6.5）
26. 属性枚举顺序规则？`for/in`、`Object.keys`、`getOwnPropertyNames`、`Reflect.ownKeys` 各枚举什么？（6.6）
27. 对象字面量扩展语法：简写属性、计算属性名、方法简写、getter/setter、展开 `...` ？（6.10）
28. 稀疏数组的 `length` 与 `forEach` / `map` 的行为差异？（7.3）
29. `map` / `filter` / `reduce` / `forEach` 的返回值与可中断性？`reduce` 省略初始值时种子怎么取？（7.8）
30. 哪些数组方法**修改原数组**（`push/pop/shift/unshift/splice/sort/reverse/fill/copyWithin`），哪些返回新数组？（7.8）
31. 类数组对象如何转成真数组？`Array.from` 与 `Array.prototype.slice.call` 的取舍？（7.9）
32. `JSON.stringify` 会忽略哪些值？`toJSON()` 方法与 replacer 的作用？（6.8 / 11.6）

### 五、函数与闭包（第 8 章）

33. 四种调用方式（函数 / 方法 / 构造器 / 间接调用）下 `this` 的绑定规则？箭头函数的 `this` 有何不同？（8.2）
34. **闭包**的本质是什么？循环里用 `var` 注册回调的经典陷阱及三种修法？（8.6）
35. 参数默认值、剩余参数、解构参数三者与 `arguments` 的关系？（8.3）
36. `call` / `apply` / `bind` 的区别？手写 `bind` 时要注意 `new` 的情况？（8.7）
37. 函数声明提升 vs 函数表达式 vs 箭头函数：提升、`this`、`arguments`、`new` 四项对比？（8.1）

### 六、类与模块（第 9–10 章）

38. `class` 与「构造函数 + 原型」的等价关系？类字段、`static`、`#private` 各自的语义？（9.3）
39. `extends` / `super` 的两条硬约束（必须先调 `super`；原型链与静态链两条继承链）？（9.5）
40. 用闭包 / 对象 / 类实现模块各自的优劣？（10.1）
41. CommonJS 与 ES Module 在**加载时机、导出的是值还是绑定、顶层 `this`、循环依赖**上的差异？（10.2 / 10.3）
42. `import` 声明的提升与只读绑定意味着什么？（10.3）

### 七、标准库（第 11 章）

43. `Map` 相对于用对象做字典的优势？`WeakMap` 为什么不可枚举？（11.1）
44. `Set` 的成员相等用的是哪种比较？（11.1）
45. 类型化数组与普通数组的差异？`DataView` 解决什么问题（字节序）？（11.2）
46. 正则的贪婪 vs 惰性、捕获组与非捕获组、`g`/`y` 下 `lastIndex` 的坑？（11.3）
47. `Date` 的月份从 0 开始、本地时间 vs UTC 方法、解析字符串的不可靠性？（11.4）
48. `Intl` API 能解决哪些格式化问题？（11.7）

### 八、迭代器、生成器与异步（第 12–13 章）

49. 可迭代协议与迭代器协议分别是什么？`Symbol.iterator` 该挂在哪？（12.1）
50. `yield` 的双向传值？`return()` 与 `throw()` 的作用？（12.3 / 12.4）
51. callback → Promise → async/await 的演化，每一代解决了什么问题、留下了什么坑？（13.1–13.3）
52. `Promise.all` / `allSettled` / `race` / `any` 四者的成败语义差异？（13.2）
53. Promise 的三种状态与 `then` 的**微任务**调度？"回调是宏/微任务"的判断？（13.2）
54. `await` 的错误处理？循环中 `await` 串行化的性能陷阱与并行改写？（13.3）
55. `for await` 与异步生成器用在什么场景？（13.4）
56. 事件循环：宏任务与微任务的执行顺序，能写出一段 `setTimeout` + `Promise` 的输出顺序？（13.2）

### 九、元编程（第 14 章）

57. 属性描述符的四类特性？`Object.defineProperty` 与字面量定义的默认值差异？（14.1）
58. `preventExtensions` / `seal` / `freeze` 三档不可变强度的递进关系？（14.2）
59. `Reflect` 存在的意义？它与 `Object` 同名方法的差异？（14.6）
60. `Proxy` 的常用 trap 与**不变量（invariant）**约束违反会怎样？（14.7）
61. 常见 well-known symbol：`Symbol.iterator`、`Symbol.toPrimitive`、`Symbol.toStringTag`、`Symbol.asyncIterator` ？（14.4）

### 十、浏览器宿主（第 15 章）

62. DOM 查询 API 的选择：`getElementById` / `querySelector` / `getElementsBy*` 返回值的差异（live vs static）？（15.3）
63. 事件的**捕获 → 目标 → 冒泡**三阶段？`stopPropagation` 与 `preventDefault` 的区别？（15.2）
64. 事件委托为什么高效？实现要点是什么？（15.2）
65. Web Components 三件套：Custom Elements、Shadow DOM、`<template>` 各自解决什么？（15.6）
66. `localStorage` / `sessionStorage` / `cookie` / `IndexedDB` 的容量、生命周期与取舍？（15.12）
67. `fetch` 与 XHR 的差异？为什么 `fetch` 只在网络错误时 reject？（15.11）
68. Worker 的限制（无 DOM、不能共享内存）与 `postMessage` 结构化克隆 / `MessagePort` ？（15.13）
69. Canvas（立即模式）与 SVG（保留模式）如何取舍？（15.7 / 15.8）
70. `location` / `history` 与 SPA 路由的基础？（15.10）

### 十一、Node 宿主（第 16 章）

71. "Node 默认异步"体现在哪？错误优先回调（error-first callback）约定？（16.2）
72. `Buffer` 与 TypedArray 的关系？（16.3）
73. Stream 的四种类型？`pipe` 与**背压（backpressure）**如何处理？（16.5）
74. `fs` 的同步 / 回调 / promise 三套 API 该在什么场景用？（16.7）
75. `exec` / `execFile` / `spawn` / `fork` 四种子进程方式的差异？（16.10）
76. `worker_threads` 与 `child_process` / `cluster` 的适用场景区别？（16.11）

### 十二、工具与扩展（第 17 章）

77. ESLint 与 Prettier 的分工？为什么二者要一起用？（17.1 / 17.2）
78. Jest 测试的基本结构、`describe/it/expect` 与 mock 的用途？（17.3）
79. `dependencies` / `devDependencies` / `peerDependencies` 的区别？（17.4）
80. **Transpile（Babel）** 与 **Bundle（打包）** 的区别？tree-shaking 生效的前提？（17.5 / 17.6）
81. JSX 的本质：它被编译成什么？（17.7）
82. Flow / TypeScript 的价值？结构化类型（structural typing）与可辨识联合（discriminated union）？（17.8）

> [!warning] 高频"必翻车"清单（优先自测）
> `this` 绑定 · 闭包里的 `var` · `==` 隐式转换 · 原始值/引用值可变性 · 微任务 vs 宏任务 · Promise 并行化 · 原型链与 `class` 的等价 · `length` 与稀疏数组 · 事件冒泡与委托 · 类型化数组的字节序。

---

## 相关笔记

> [!note] 主题入口
> - [[JavaScript]] — 语言总入口，本笔记的上一级索引
> - [[Node.js]] — 第 16 章（服务器端 JavaScript）的延伸与实践

> [!note] 同系列 / 进阶阅读
> - [[深入理解ES6]] — 对应本书第 8–13 章的函数、类、模块、迭代器、Promise 部分
> - [[JavaScript The New Toys]] — 本书 ES2020 之后的新语法补遗（ES2020–ES2023），可作为"下一版"延伸
> - [[TypeScript]] — 第 17.8 章类型检查（Flow）的工程化延伸

> [!note] 正文已深度链接的知识点笔记
> - [[原型]] / [[闭包]] / [[作用域]] — 语言核心三大基石（第 6、8、3 章）
> - [[Promise]] / [[async/await]] / [[生成器]] — 异步主线（第 13、12 章）
> - [[DOM]] / [[事件]] — 浏览器宿主（第 15 章）
> - [[模块]] — CommonJS 与 ESM（第 10 章）
> - [[正则表达式]] — 第 11.3 章
> - [[迭代器]] — 第 12 章

> [!tip] 复习路线建议
> 第一轮按**暗线**串（原型链 → 值的可变性 → 异步演化，见开头 abstract）；第二轮按本笔记 `## 复习检查清单` 逐条自测；第三轮只刷 `高频"必翻车"清单`。
