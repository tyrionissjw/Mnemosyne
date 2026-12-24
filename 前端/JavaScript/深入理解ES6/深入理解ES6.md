---
title: 深入理解ES6
source: "深入理解ES6.md"
author: ""
tags:
  - 前端/JavaScript
  - JavaScript/ES6
  - JavaScript/异步
  - JavaScript/模块化
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 103737
---

# 深入理解ES6

> [!abstract] 全书主线
> 一条主线：**ES6 让 JS 从"能写"变成"能写好"**。前半（第 1-6 章）修语言地基——**块级作用域**（`let`/`const`）、字符串与正则、函数（默认参数 / 剩余参数 / 箭头函数）、对象字面量增强、**解构**、**Symbol**；中段（第 7-10 章）补数据结构与抽象能力——`Set`/`Map`、**迭代器**与**生成器**、`class`、数组新方法；后段（第 11-13 章）解决工程化三件套——**Promise** 异步、**Proxy**/**Reflect** 元编程、**模块化**（ES Module）。
> 复习时抓两个贯穿点：**① 一切"增强"都尽量做成可拦截、可遍历、可组合的协议（迭代协议 / thenable / 陷阱）；② ES6 大量设计是为了消除 ES5 里的 hack（IIFE 造块级作用域、`||` 造默认参数、`Object.create` 造假类、回调地狱）。**

> [!warning] 语料说明（务必先看，避免误判为原文）
> 本笔记语料由 docx 抽取为纯文本，**原书的代码块在抽取中几乎全部丢失**（抽取结果只留下"示例如下"这类引导句）。
> 因此笔记中的代码块是**依据原文叙述复原的等价示例**（遵循原书同名变量名与写法），**不是原文逐字复制**；凡原文明确给出代码（如 `npm install`、JSON 配置、Mongoose Schema）的地方，笔记按语料原样保留。
> 另外原文少量 OCR/排版笔误（如把 hoisting 写成 hosting、把 Express 拼成 Epxress）已在笔记中**显式标注**，不替它圆过去。

---

## 目录概览

| 章 | 小节 |
|---|---|
| **第1章 块级绑定** | 1.1 var 声明与变量提升 · 1.2 块级声明（let / 禁止重复声明 / 常量声明 / TDZ / 循环中的块级绑定 / 全局块级绑定 / 最佳实践） |
| **第2章 字符串与正则表达式** | 2.1 更好的 Unicode 支持 · 2.2 正则 u 标志 · 2.3 字符串的其他改动 · 2.4 正则的其他改动（y 标志 / 复制正则） · 2.5 模板字面量 · 2.6 多行字符串 · 2.7 制造替换位 · 2.8 标签化模板 |
| **第3章 函数** | 3.1 带参数默认值的函数 · 3.2 使用不具名参数 · 3.3 剩余参数 · 3.4 函数构造器的增强 · 3.5 扩展运算符 · 3.6 name 属性 · 3.7 明确函数的双重用途 · 3.8 块级函数 · 3.9 箭头函数 · 3.10 尾调用优化 · 3.11 函数声明 vs 函数表达式 |
| **第4章 扩展的对象功能** | 4.1 对象类别 · 4.2 对象字面量语法的扩展 · 4.3 新方法（is / assign） · 4.4 重复属性 · 4.5 枚举顺序 · 4.6 更强大的原型 · 4.7 正式的"方法"定义 · 附录A 类与私有成员的 ES5 实现 |
| **第5章 解构** | 5.1 解构为何有用 · 5.2 对象解构 · 5.3 数组解构 · 5.4 混合解构 · 5.5 参数解构 · 5.6 解构的参数是必需的 |
| **第6章 符号与符号属性** | 6.1 创建符号值 · 6.2 使用符号值 · 6.3 共享符号值 · 6.4 符号值的转换 · 6.5 检索符号属性 · 6.6 使用知名符号暴露内部方法 |
| **第7章 Set与Map** | 7.1 ES5 中的 Set 与 Map · 7.2 变通方法的问题 · 7.3 ES6 的 Set（含 Weak Set） · 7.4 ES6 的 Map · 7.5 Weak Map（含对象私有数据） |
| **第8章 迭代器与生成器** | 8.1 循环的问题 · 8.2 何为迭代器 · 8.3 何为生成器 · 8.4 可迭代对象与 for-of · 8.5 内置的迭代器 · 8.6 扩展运算符与非数组可迭代对象 · 8.7 迭代器高级功能 · 8.8 异步任务运行 |
| **第9章 JS的类** | 9.1 ES5 中的仿类结构 · 9.2 类的声明 · 9.3 类表达式 · 9.4 作为一级公民的类 · 9.5 访问器属性 · 9.6 需计算的成员名 · 9.7 生成器方法 · 9.8 静态成员 · 9.9 使用派生类进行继承 |
| **第10章 增强的数组功能** | 10.1 创建数组 · 10.2 所有数组上的新方法 · 10.3 类型化数组 · 10.4 与常规数组的相似点 · 10.5 与常规数组的区别 |
| **第11章 Promise与异步编程** | 11.1 异步编程的背景 · 11.2 事件循环和任务队列 · 11.3 Promise 基础 · 11.4 全局的 Promise 拒绝处理 · 11.5 串联 Promise · 11.6 响应多个 Promise · 11.7 继承 Promise |
| **第12章 代理与反射接口** | 12.1 数组的问题 · 12.2 代理与反射是什么 · 12.3-12.7 set / get / has / deleteProperty 陷阱 · 12.8 原型代理 · 12.9 对象可扩展性 · 12.10 属性描述符 · 12.11 apply 与 construct · 12.12 调用构造器而无须 new · 12.13 可被撤销的代理 |
| **第13章 用模块封装代码** | 13.1 何为模块 · 13.2 基本的导出 · 13.3 基本的导入 · 13.4 重命名导出与导入 · 13.5 模块的默认值 · 13.6 绑定的再导出 · 13.7 无绑定的导入 · 13.8 加载模块 · 13.9 浏览器模块说明符方案 |

---

## 正文

### 第1章 块级绑定

> [!tip] 本章定位
> 全书最短但**最根本**的一章：ES6 一切新语法都建立在"作用域可控"之上。
> 一句话记住：**var 是函数作用域 + 提升 + 可重复声明；let/const 是块作用域 + TDZ + 不可重复声明。**
> 本章的三个必考场景：**循环闭包（var 输出 10 十次）、TDZ 下 typeof 抛错、全局 var 污染 window**。

#### 1.1 var 声明与变量提升

| 要点 | 说明 |
|---|---|
| 类 C 语言的行为 | 变量（绑定）在**它被声明的地方**创建 |
| JS 的行为 | 变量**实际创建的位置取决于你如何声明它**——ES6 提供额外选择，让作用域更可控 |
| 提升（hoisting） | 用 `var` 声明的变量，**无论实际声明位置在哪**，都被视为声明于**所在函数的顶部**；不在任何函数内则视为**全局作用域顶部** |
| 提升的粒度 | **只提升声明，不提升初始化**——初始化工作保留在原处 |

```js
// 你写的
function getValue(condition) {
    if (condition) {
        var value = "blue";
        return value;
    } else {
        // 此处 value 可访问，值为 undefined
        return null;
    }
}

// JS 引擎眼中的等价形式
function getValue(condition) {
    var value;                 // 声明被提升到函数顶部
    if (condition) {
        value = "blue";        // 初始化留在原处
        return value;
    } else {
        return null;
    }
}
```

> [!warning] 易错点：`condition` 为 false 时 `value` 依然存在
> 直觉是"只有条件为真才创建变量"，**实际上 `value` 无论如何都会被创建**，只是 `undefined`。
> 不理解这条就会写出 bug——**这正是 ES6 引入块级作用域的直接动因**。

> [!note] 原文笔误
> 语料此处把变量提升写成 **hosting**（"这就是所谓的变量提升(hosting)"），正确拼写应为 **hoisting**。本书中译本此处的排版/勘误问题，笔记保留原样标注。

#### 1.2 块级声明

**定义**：块级声明 = 所声明的变量**在指定块的作用域之外无法被访问**。

**块级作用域（又称词法作用域 lexical scope）在两种情况下被创建**：

1. 在**一个函数内部**
2. 在**一个代码块内部**（由一对花括号 `{ }` 包裹）

**动因**：块级作用域是很多类 C 语言的工作机制；ES6 引入它是为了给 JS 添加**灵活性**以及**与其他语言的一致性**。

##### 1.2.1 let 声明

- 语法与 `var` 一致，**基本可以用 `let` 直接替代 `var`**，但会把作用域限制在**当前代码块**中。
- **`let` 声明不会被提升到当前代码块的顶部** → 想让变量在整个块内可用，**必须手动把 `let` 声明放到块的顶部**（这是与 `var` 的写法习惯差异）。

```js
function getValue(condition) {
    if (condition) {
        let value = "blue";
        return value;
    } else {
        // value 在此处不可访问（不在同一块内）
        return null;
    }
    // value 在此处也不可访问
}
```

##### 1.2.2 禁止重复声明

| 场景 | 结果 |
|---|---|
| 同一代码块内，标识符已被定义，再用 `let` 声明同名标识符 | **抛出错误（SyntaxError）** |
| 已用 `var` 声明，再在同一作用域 `let` 同名 | 报错 |
| **嵌套作用域**内用 `let` 声明同名新变量 | **不报错**——在内部块创建了新变量，**屏蔽（shadow）**外层变量 |

```js
var count = 30;
let count = 40;        // SyntaxError：同一作用域内重复声明

// 嵌套作用域：合法
var count = 30;
if (condition) {
    let count = 40;    // 新建块级 count，屏蔽全局 count
    // 此处访问的是块内的 40
}
// 此处访问的是全局的 30
```

> [!warning] 易错点
> "禁止重复声明"的判定单位是**同一作用域级别**，不是"同一函数"。
> 但**屏蔽同名变量**会让读代码的人分不清用的是哪一个，实战中通常**避免同名屏蔽**。

##### 1.2.3 常量声明

| 特性 | 说明 |
|---|---|
| 语法 | `const`，声明的变量被认为是**常量（constant）** |
| 初始化 | **必须在声明时初始化**，否则报错 |
| 作用域 | 与 `let` 一样是**块级声明**：块外无法访问，**声明不提升** |
| 重复声明 | 同作用域内定义已有变量（`var` 或 `let` 声明的）都会**抛出错误** |
| 再次赋值 | **无论严格模式还是非严格模式都会抛错** |

```js
const maxItems = 30;
const name;              // SyntaxError：缺少初始化

if (condition) {
    const maxItems = 5;  // 合法：嵌套块
}
// 块外访问 maxItems 报错

const maxItems = 30;
maxItems = 50;           // TypeError：常量不可再赋值
```

###### 1.2.3.1 使用 const 声明对象

> [!note] 核心考点（面试高频）
> **`const` 阻止的是"变量绑定"与"变量自身值"的修改，并不阻止对变量成员（属性）的修改。**

```js
const person = { name: "Nicholas" };
person.name = "Greg";        // 合法：改的是成员，不是绑定
person = { name: "Greg" };   // TypeError：改的是绑定本身
```

> [!warning] 易错点
> `const` 不是"值不可变"，是"**绑定不可变**"。想真正冻结对象需要 `Object.freeze()`（且只冻结一层）。

##### 1.2.4 暂时性死区

**定义**：使用 `let` 或 `const` 声明的变量，**在达到声明处之前都无法访问**，试图访问会**抛引用错误（ReferenceError）**——**即使是使用 `typeof` 这种通常被认为安全的操作**。

```js
if (condition) {
    console.log(typeof value);   // ReferenceError！
    let value = "blue";
}
```

**引擎内部机制（必背）**：

1. JS 引擎检视接下来的代码块，发现变量声明；
2. 面对 **`var`** → 把声明**提升到函数或全局作用域的顶部**；
3. 面对 **`let` / `const`** → 把声明放进**暂时性死区（temporal dead zone，TDZ）**；
4. **任何在 TDZ 内访问该变量的企图都会导致"运行时"错误（runtime error）**；
5. **只有执行到变量的声明语句时**，该变量才从 TDZ 中被移除，可以安全使用。

> [!warning] 易错点：`typeof` 在块外的表现完全不同
> 在**定义变量的代码块之外**使用 `typeof`，此时**没有 TDZ**（因为不在该块内），也**没有 value 绑定**，`typeof` 只是单纯返回 `"undefined"`：
> ```js
> console.log(typeof value);   // "undefined"（块外，无绑定）
> if (condition) {
>     let value = "blue";
> }
> ```
> 同一句 `typeof value`，**在块内抛错、在块外返回 "undefined"**——差别只在于是否处于 TDZ。

> [!note] 记忆锚点
> TDZ 只是块级绑定的**独特表现之一**，另一个独特表现是**在循环中使用块级绑定**（见 1.2.5）。

##### 1.2.5 循环中的块级绑定

**动机**：开发者最需要块级作用域的场景就是 `for` 循环——希望**一次性的循环计数器仅在循环内部可用**。

| 声明方式 | 循环结束后 `i` 是否可访问 |
|---|---|
| `var i` | **可访问**（`var` 提升到函数/全局作用域） |
| `let i` | **不可访问**（仅在 `for` 循环内部可用） |

```js
for (var i = 0; i < 10; i++) { ... }
console.log(i);   // 10 —— 循环外依然可访问

for (let i = 0; i < 10; i++) { ... }
console.log(i);   // ReferenceError：i 不存在
```

###### 1.2.5.1 循环内的函数

**经典问题**：`var` 让循环变量在循环外仍可访问，**同一变量被所有迭代共享**，于是循环内创建的函数**全都持有对同一变量的引用**。

```js
var funcs = [];
for (var i = 0; i < 10; i++) {
    funcs.push(function() { console.log(i); });
}
funcs.forEach(function(func) {
    func();          // 输出 10，共十次（不是 0..9）
});
```

**原因**：循环结束后 `i` 的值是 `10`，每次调用 `console.log(i)` 读的都是**同一个** `i`。

**ES5 的修正方案 —— IIFE（立即调用函数表达式）**：在每次迭代强制创建变量的一个新副本。

```js
var funcs = [];
for (var i = 0; i < 10; i++) {
    funcs.push((function(value) {
        return function() {
            console.log(value);
        };
    }(i)));
}
funcs.forEach(function(func) {
    func();          // 输出 0、1、2 ... 9
});
```

> [!note] IIFE 解法要点
> `i` 被作为参数传给 IIFE，创建出**自身的副本 `value`** 并存储其值；迭代中的函数使用的是 `value`，因此每次调用返回预期值。

###### 1.2.5.2 循环内的 let 声明

**`let` 通过有效模仿 IIFE 的作用而简化了循环**：每次迭代都会**创建一个新的同名变量并用上一轮的值初始化它**。

```js
var funcs = [];
for (let i = 0; i < 10; i++) {
    funcs.push(function() { console.log(i); });
}
funcs.forEach(function(func) {
    func();          // 输出 0、1、2 ... 9
});
```

| 机制 | 说明 |
|---|---|
| 每次迭代 | 创建一个新的 `i` 变量并初始化 |
| 循环内的函数 | 各自获得**它自己的 `i` 副本** |
| 副本的值 | 在**每次循环迭代声明变量的时候**被确定 |
| 对比 | 与 `var` + IIFE 效果相同，**但代码简洁得多** |

**`for-in` 与 `for-of` 同样适用**：

```js
var funcs = [];
var object = { a: true, b: true, c: true };

for (let key in object) {
    funcs.push(function() { console.log(key); });
}
funcs.forEach(function(func) {
    func();          // 输出 "a"、"b"、"c"
});
```

> [!warning] 易错点
> 上例若把 `let key` 换成 **`var key`**，则所有函数**只会输出 `"c"`**（循环结束时 key 的最终值）。

###### 1.2.5.3 循环内的常量声明

| 循环类型 | `const` 的行为 |
|---|---|
| 常规 `for` 循环 | 初始化处**可以用 `const`**，但**一旦试图改变该变量的值就抛错**（`i++` 处抛错） |
| `for-in` / `for-of` | 与 `let` **效果相同**，不会出错 |

```js
var funcs = [];
// 常规 for：第一次迭代成功（i 为 0），执行 i++ 时抛错
for (const i = 0; i < 10; i++) {
    funcs.push(function() { console.log(i); });   // TypeError at i++
}

// for-in / for-of：每次迭代创建新绑定，合法
for (const key in object) {
    funcs.push(function() { console.log(key); });
}
```

> [!note] 关键结论
> `const` 能在 `for-in` / `for-of` 中工作，是因为**循环为每次迭代创建了一个新的变量绑定**，而**不是试图去修改已绑定的变量的值**。
> 结论：**循环中只能使用 `const` 声明一个不会被更改的变量。**

> [!warning] 易错点
> ES6 规范**没有明确禁止**在循环中使用 `const`，行为随循环方式而异——**不要笼统说"循环里不能用 const"**。

##### 1.2.6 全局块级绑定

| 声明方式（全局作用域） | 是否创建全局绑定 | 是否成为全局对象属性（浏览器为 `window`） | 能否覆盖已有全局属性 |
|---|---|---|---|
| `var` | 是 | **是** | **能**——可能无意覆盖已有全局（如声明 `var RegExp = ...` 覆盖原有对象） |
| `let` / `const` | 是 | **否** | **不能覆盖，只能屏蔽** |

```js
// 浏览器环境
var RegExp = "hello";
console.log(window.RegExp);   // "hello" —— 原有全局 RegExp 被覆盖！

let RegExp2 = "hello";
console.log(RegExp2);         // "hello"
console.log("RegExp2" in window);   // false —— 未添加到全局对象
```

> [!tip] 何时仍必须用 var
> 若想让代码**能从全局对象中被访问**，仍然需要使用 `var`。
> 典型场景：**在浏览器中跨越帧（frame）或窗口（window）去访问代码**。

##### 1.2.7 块级绑定新的最佳实践

| 阶段 | 主流建议 |
|---|---|
| ES6 发展阶段 | **默认情况下应当使用 `let` 而不是 `var`** |
| 更多开发者迁移到 ES6 之后 | **默认使用 `const`，并且只在知道变量值需要被更改时才使用 `let`** |

> [!note] 核心考点（当前推荐）
> **`const` 优先，`let` 次之，`var` 基本不用。**
> 理由：`const` 能防止意外重新赋值，并且让读代码的人立刻知道"这个绑定不会变"。

> [!question] 自测
> 1. `var` 提升时，被提升的是声明还是初始化？
> 2. 为什么 `for (var i...)` 里创建的 10 个函数都输出 10，而 `let` 能输出 0..9？
> 3. 为什么 `for (const i = 0; ...)` 会在第二轮出错，而 `for (const key in obj)` 不会？
> 4. 全局 `var` 与全局 `let` 最本质的区别是什么？（提示：`window` 属性）
> 5. TDZ 里 `typeof x` 会怎样？块外呢？

---

### 第2章 字符串与正则表达式

> [!tip] 本章定位
> 三条线并行：**① Unicode 补全**（`codePointAt` / `fromCodePoint` / `normalize` / `u` 标志）；**② 字符串与正则的实用新增**（`includes` / `repeat` / `y` 标志 / 复制正则）；**③ 模板字面量**（多行、替换位、**标签化模板**）。
> 复习重点：**`u` 标志 = 按字符而非码元工作**；**`y` 标志 = 粘连，必须从 `lastIndex` 处命中**；**标签函数收到 `literals` 与 `substitutions` 两个数组，且 `substitutions.length === literals.length - 1`**。

#### 2.1 更好的 Unicode 支持

| 概念 | 要点 |
|---|---|
| ES6 之前 | JS 字符串以 **16 位字符编码（UCS-2）** 为基础 |
| 码元（code unit） | 每个 **16 位序列** 是一个码元，用于表示一个字符 |
| 受影响的 API | 字符串**所有**属性与方法（如 `length`、`charAt()`）都基于 **16 位码元** |
| 为什么不够用 | 16 位曾足以容纳任何字符，但 **Unicode 引入扩展字符集**后就不再够用 |
| UTF-16 vs UCS-2 | **UTF-16 是变长编码**（16 位与 32 位两种情况）；**JS 原先用的是固定 16 位（双字节）的 UCS-2** |

##### 2.1.1 UTF-16 代码点

| 术语 | 定义 |
|---|---|
| **代码点（code point）** | Unicode 给世界上所有字符提供的**全局唯一标识符**，是从 0 开始的简单数字（用数字代表字符） |
| 码元 | 字符编码要求把**代码点转换为内部一致的码元**；**UTF-16 中一个代码点可由多个码元组成** |
| **BMP（Basic Multilingual Plane，多语言基本平面）** | 前 2^16 个代码点范围，表示**单个 16 位码元**即可 |
| **扩展平面（supplementary planes）** | 超出 BMP 范围的代码点，**不能用单个 16 位码元表示** |
| **代理对（surrogate pairs）** | UTF-16 为解决上述问题引入的机制：**用两个 16 位码元表示单个代码点** |

> [!note] 由此得出的字符长度规则
> 字符串内任意单个字符：**1 个码元（共 16 位）= 基本平面字符**，或 **2 个码元（共 32 位）= 扩展平面字符**。

**ES5 的后果**：所有字符串操作基于 16 位码元，**处理含代理对的 UTF-16 字符时会出现预期外的结果**：

```js
var text = "𠮷";          // 一个使用代理对的字符（语料中该字符显示为乱码/缺失）
console.log(text.length);          // 2 —— 应为 1
console.log(/^.$/.test(text));     // false —— 意图匹配单个字符却失败
console.log(text.charAt(0));       // 每 16 位都不是可打印字符，无法返回有效字符
console.log(text.charCodeAt(0));   // 只能返回每个码元的 16 位数字
```

> [!warning] 易错点（4 条后果，背下来）
> 1. `length` 是 **2 而不是 1**；
> 2. 意图匹配单个字符的**正则匹配失败**（它认为有两个字符）；
> 3. `charAt()` **无法返回有效字符**；
> 4. `charCodeAt()` 只能返回每个码元的 16 位数字——**在 ES5 中这已经是能获取到的最精确的值**。

> [!note] 原文笔误 / 语料缺失
> 语料此处写作"在 UTF-16 中的第一个 2 代码点表示单个 16 位码元"，**明显缺字**，应为"**前 2^16（65536）个代码点**"；另文中示例字符在抽取中丢失（显示为空串），笔记以 `𠮷` 代示。

##### 2.1.2 codePointAt() 方法

- **ES6 为全面支持 UTF-16 而新增**的方法之一：在给定字符串中**按位置提取 Unicode 代码点**。
- **接受的是码元位置，而非字符位置**，返回一个**整数值**。

```js
var text = "𠮷a";
console.log(text.length);            // 3（第一个字符占两个码元）
console.log(text.charCodeAt(0));     // 55362（只返回位置 0 的第一个码元）
console.log(text.codePointAt(0));    // 134071（完整代码点，即使跨多个码元）
console.log(text.charCodeAt(1));     // 57271
console.log(text.codePointAt(1));    // 57271（第二个码元，两方法相同）
console.log(text.charCodeAt(2));     // 97
console.log(text.codePointAt(2));    // 97（"a"，两方法相同）
```

| 对比 | `charCodeAt()` | `codePointAt()` |
|---|---|---|
| BMP 字符 | 一般**相同** | 一般**相同** |
| 非 BMP 字符 | 只返回**位置上的第一个码元** | 返回**完整代码点**（即使占用多个码元） |
| 参数含义 | 码元位置 | **码元位置（不是字符位置）** |

> [!note] 实用技巧
> **判断一个字符包含 1 个还是 2 个码元，最简单的方法就是对该字符调用 `codePointAt()`。**
> 判定依据：**16 位字符的上边界用十六进制表示是 `FFFF`，任何大于该数字的代码点必须用两个码元（共 32 位）表示。**

##### 2.1.3 String.fromCodePoint() 方法

- 与 `codePointAt()` 互为**相反操作**：用**给定的代码点**产生**包含单个字符的字符串**。
- 可视为 **`String.fromCharCode()` 的完善版本**：处理 BMP 字符时两者返回相同结果，**只有处理 BMP 范围之外的字符时才有差异**。

```js
console.log(String.fromCodePoint(134071));   // "𠮷"
console.log(String.fromCharCode(134071));    // 错误结果（超出 BMP）
```

##### 2.1.4 normalize() 方法

**背景**：Unicode 中**不同的字符在排序或比较操作中可能被认为是相同的**。两种关联性：

| 关联性 | 定义 | 例子 |
|---|---|---|
| **规范相等性（canonical equivalence）** | 两个代码点序列**在所有方面都被认为可互换** | 两个字符的组合按规范等同于另一个字符 |
| **兼容性（compatibility）** | 两个兼容的代码点序列**看起来有差别，但在特定条件下可互换使用** | — |

- 后果：**根本相同的两个字符串可以包含不同的代码点序列**。例如字符 `"æ"` 与双字符字符串 `"ae"` 或许能互换使用，但**并不严格相等**，除非使用某种手段标准化。

```js
var normalized = values.map(function(text) {
    return text.normalize();      // 默认 NFC
});
normalized.sort(function(first, second) {
    // 排序前必须标准化为同一种形式
});
```

| 要点 | 说明 |
|---|---|
| 方法 | `normalize()`，接受**单个可选的字符串参数**，指示使用哪种 Unicode 标准形式 |
| 默认值 | **NFC**（示例中未传参即使用 NFC） |
| 可选形式 | NFC / NFD / NFKC / NFKD——**语料中该形式对照表在抽取中丢失**，此处按 Unicode 标准的四种标准形式列出，供复习参照 |
| **核心结论** | **当比较字符串时，它们必须被标准化为同一种形式** |

> [!warning] 易错点
> 不标准化的直接后果：**排序结果不符合预期**——所以上例先把 `values` 数组中的字符串全部转换为一种标准形式，再排序。

#### 2.2 正则表达式 u 标志

- **问题**：正则表达式假定单个字符使用**一个 16 位的码元**来表示。
- **解决**：ES6 为正则定义了用于处理 Unicode 的 **`u` 标志**。
- **效果**：设置 `u` 后，正则的工作模式**从"针对码元"切换到"针对字符"**，**不会被代理对混淆**。

```js
var text = "𠮷";
console.log(/^.$/.test(text));     // false —— 只匹配码元，两个码元匹配不上
console.log(/^.$/u.test(text));    // true  —— 按字符比较
```

> [!note] `/^.$/` 的含义：**匹配只包含单个字符的任意输入字符串**。

##### 2.2.1 计算代码点数量

**ES6 并没有添加方法用于判断一个字符串包含多少个代码点**，但可以借助 `u` 标志用正则计算：

```js
function codePointLength(text) {
    var result = text.match(/[\s\S]/gu);
    return result ? result.length : 0;
}

console.log(codePointLength("abc"));   // 3
console.log(codePointLength("𠮷bc"));  // 3
```

| 要点 | 说明 |
|---|---|
| 正则 | `/[\s\S]/gu`——使用 `[\s\S]` 以确保**能匹配换行符** |
| 标志 | 启用**全局（g）与 Unicode（u）**特性 |
| 返回值 | 匹配至少成功一次时 `result` 是**包含匹配结果的数组**，其 `length` 就是**代码点数量** |
| 结论 | 在 Unicode 语义下 `"abc"` 与 `"𠮷bc"` **同样包含 3 个字符** |

##### 2.2.2 判断是否支持 u 标志

**动机**：在**不兼容 ES6 的 JS 引擎**中试图使用 `u` 会**抛出语法错误**。

```js
function hasRegExpU() {
    try {
        var pattern = new RegExp(".", "u");
        return true;
    } catch (ex) {
        return false;
    }
}
```

> [!note] 原理
> 该函数把 `u` **作为参数传给 `RegExp` 构造器**——**这种语法即使在旧版 JS 引擎中也是有效的**（不会被解析为语法错误），而**构造器在 `u` 未被支持的情况下会抛出错误**，从而被 `try/catch` 捕获。
> 这是"**用运行时探测替代语法级特性检测**"的经典写法。

#### 2.3 字符串的其他改动

##### 2.3.1 字符串的其他改动（子串识别三件套）

> [!note] 语料标注
> 原文中本小节标题与父级标题**同名**（均为"字符串的其他改动"），属原文结构如此，笔记保留（未擅自改名）。

| 方法 | 返回 true 的条件 |
|---|---|
| `includes()` | 给定文本存在于字符串中的**任意位置** |
| `startsWith()` | 给定文本出现在字符串的**起始处** |
| `endsWith()` | 给定文本出现在字符串的**结尾处** |

**参数规则**：每个方法都接受两个参数 —— ① 需要搜索的文本；② **可选的**搜索起始位置索引。

| 方法 | 第二个参数的作用 |
|---|---|
| `includes()` / `startsWith()` | **从该索引位置开始**尝试匹配 |
| `endsWith()` | 用**字符串长度减去该参数**作为起点尝试匹配 |
| 未提供第二个参数时 | `includes()` / `startsWith()` 从字符串**起始处**查找；`endsWith()` 从**尾部**开始 |

> [!note] 参数的意义：**第二个参数减少了需要搜索的字符串的次数**（即缩小搜索范围）。

> [!warning] 易错点：传入正则会抛错
> 向 `startsWith()` / `endsWith()` / `includes()` **传入正则表达式而不是字符串，会抛出错误**。
> 这与 **`indexOf()` 与 `lastIndexOf()` 形成反差**——后两者会**把正则表达式转换为字符串并搜索它**。

##### 2.3.2 repeat() 方法

- **ES6 方法**：接受**一个参数作为字符串的重复次数**，返回一个**将初始字符串重复指定次数的新字符串**。
- **原字符串不变**（返回新字符串）。

```js
console.log("x".repeat(3));        // "xxx"
console.log("hello".repeat(2));    // "hellohello"
console.log("abc".repeat(0));      // ""
```

#### 2.4 正则表达式的其他改动

##### 2.4.1 正则表达式 y 标志

- **`y` 标志影响正则搜索时的粘连（sticky）属性**。
- 含义：**从正则表达式的 `lastIndex` 属性值的位置开始检索字符串中的匹配字符；如果在该位置没有匹配成功，正则将停止检索。**

```js
var text = "hello1 hello2 hello3";
var pattern = /hello\d\s?/;
var globalPattern = /hello\d\s?/g;
var stickyPattern = /hello\d\s?/y;

var result = pattern.exec(text);
var globalResult = globalPattern.exec(text);
var stickyResult = stickyPattern.exec(text);

console.log(result[0]);          // "hello1 "
console.log(globalResult[0]);    // "hello1 "
console.log(stickyResult[0]);    // "hello1 "

pattern.lastIndex = 1;
globalPattern.lastIndex = 1;
stickyPattern.lastIndex = 1;

result = pattern.exec(text);
globalResult = globalPattern.exec(text);
stickyResult = stickyPattern.exec(text);

console.log(result[0]);          // "hello1 " —— 无标志：完全忽略 lastIndex
console.log(globalResult[0]);    // "hello2 " —— g：从第二个字符"e"起持续向后搜索
console.log(stickyResult);       // null      —— y：第二个字符处没匹配上，停止
```

| 行为 | `y`（粘连） | `g`（全局） |
|---|---|---|
| 匹配成功后 | 把**匹配结果之后的那个字符的索引**保存在 `lastIndex` | 相同 |
| 匹配失败后 | `lastIndex` **重置为 0** | 相同 |
| 示例数值 | 上例中 `stickyPattern` 与 `globalPattern` 第一次调用后 `lastIndex` 均为 **7**，第二次均为 **14** | — |

> [!warning] 关于粘连标志的两条关键注意点（必考）
> 1. **只有调用正则表达式对象上的方法（如 `exec()` 与 `test()`）时，`lastIndex` 属性才会生效**；
>    **把正则作为参数传给字符串上的方法（如 `match()`）并不会体现粘连特性**。
> 2. 使用 `^` 匹配起始处时，**粘连正则只会匹配字符串的起始处**（多行模式下为行首）。
>    - `lastIndex` 为 0 时，`^` **不会**让粘连与非粘连有任何区别；
>    - 若 `lastIndex` 在**单行模式下不对应整个字符串起始处**，或在**多行模式下不对应行首**，**粘连正则永远不会匹配成功**。

**检测方式**：与其他标志一样，可以检查属性 —— `y` 标志对应 **`sticky` 属性**：

```js
var pattern = /hello\d/y;
console.log(pattern.sticky);    // true
```

##### 2.4.2 复制正则表达式

| 版本 | 行为 |
|---|---|
| **ES5** | 可以把正则传给 `RegExp` 构造器来复制：`var re2 = new RegExp(re1);` → `re2` 只是 `re1` 的副本 |
| **ES5 的限制** | 若**再传第二个参数（标志）**，代码**无法工作**——报错说"第一个参数已是正则表达式时不能再使用第二个参数" |
| **ES6** | **修改了该行为**：**允许使用第二个参数，并让它覆盖第一个参数中的标志** |

```js
var re1 = /hello/i;
var re2 = new RegExp(re1);        // ES5/ES6 均可：复制
var re3 = new RegExp(re1, "g");   // ES6 允许：标志被覆盖为 g；ES5 抛错
```

#### 2.5 模板字面量

**定义**：ES6 的**模板字面量（template literal）**提供了创建**领域专用语言（domain-specific language，DSL）**的语法。

| 作用 | 说明 |
|---|---|
| DSL 能力 | 允许语言库提供 DSL，以便**制作、查询并操纵来自于其他语言的内容** |
| 安全 | 对**注入攻击（如 XSS、SQL 注入等）能够免疫或具有抗性** |

**三大功能**：

1. **多行字符串**：针对多行字符串的形式概念；
2. **基本的字符串格式化**：将字符串部分替换为**已存在的变量值**的能力；
3. **HTML 转义**：能转换字符串以便将其**安全插入到 HTML** 中的能力。

##### 2.5.1 基本语法

| 规则 | 说明 |
|---|---|
| 定界符 | 使用**反引号（`` ` ``）** 包裹普通字符串，而不是双引号或单引号 |
| 产物 | 模板字面量语法**创建的是一个字符串值**（可以赋给变量，如 `message`） |
| 包含反引号 | 用**反斜杠 `\` 转义** |
| 引号 | 在模板字面量中**无需对双引号或单引号进行转义** |

```js
let message = `Hello world!`;            // 就是一个普通 JS 字符串
let backtick = `\``;                     // 转义反引号
let quotes = `He said "hi" and 'bye'`;   // 单双引号无需转义
```

#### 2.6 多行字符串

##### 2.6.1 ES6 之前的权宜之计

| 方案 | 问题 |
|---|---|
| 双引号/单引号字符串 | **整个字符串只能放在单独一行** |
| 行尾反斜线 `\`（续延符号） | **打印输出时不会有换行**，因为反斜线被视为**续延符号而不是新行符号**；要显示换行必须**手动包含 `\n`** |
| 上述写法的地位 | 虽然**所有主流 JS 引擎都会输出两行**，但该行为**被认定为一个 bug**，许多开发者建议**应避免这么做** |
| 其他尝试 | 一般基于**数组或字符串的拼接** |

```js
// 权宜写法（不推荐：被认定为 bug 行为）
var message = "Multiline \
string";

// 想要换行必须手动加 \n
var message2 = "Multiline \n\
string";
```

##### 2.6.2 多行字符串的简单解决方法

- **ES6 模板字面量让多行字符串更易创建**：**不需要特殊语法**，只需**在想要的位置包含换行**，它就会显示在结果中。

> [!warning] 易错点：缩进也是字符串的一部分
> **反引号之内的所有空白符都是字符串的一部分**，因此需要留意缩进。

```js
// 推荐写法：第一行空置，之后缩进，最后用 trim() 去掉起始空行
let html = `
<div>
    <h1>Title</h1>
</div>`.trim();
```

> [!note] 技巧
> 若希望多行文本**保持合适的缩进**，请考虑**将模板字面量的第一行空置**并在此后进行缩进：HTML 标签的缩进增强了可读性，之后再调用 **`trim()` 方法移除起始的空行**。

#### 2.7 制造替换位

- **替换位由起始的 `${` 与结束的 `}` 来界定**，之间**允许放入任意的 JS 表达式**。

```js
let name = "Nicholas";
let message = `Hello, ${name}.`;      // 最简单：嵌入本地变量

// 替换位里可以是任意表达式
let count = 10, price = 0.25;
let message2 = `${count} items cost $${(count * price).toFixed(2)}.`;

// 模板字面量本身也是表达式 → 可以嵌套
let message3 = `Hello, ${`my name is ${name}`}.`;
```

| 要点 | 说明 |
|---|---|
| 作用域 | 模板字面量**能访问到作用域中任意的可访问变量** |
| 未定义变量 | **试图使用未定义的变量会抛出错误**，**无论严格模式还是非严格模式** |
| 可嵌入内容 | 不仅是简单变量名，还可以是**计算、函数调用**等 |
| 嵌套 | 模板字面量本身是 JS 表达式 → **可以嵌入另一个模板字面量内部** |

#### 2.8 标签化模板

- **模板字面量真正的力量来源于标签化模板**。
- **模板标签（template tag）** 能对模板字面量进行**转换并返回最终的字符串值**；标签在**模板的起始处**被指定，即**在第一个 `` ` `` 之前**。

```js
let message = tag`Hello world`;   // tag 就是应用到该模板字面量上的模板标签
```

##### 2.8.1 定义标签

- **一个标签仅是一个函数**，被调用时接收**需要处理的模板字面量数据**。
- 标签接收的数据**被划分为独立片段**，**必须将它们组合起来以创建结果**。

**参数结构（必背）**：

1. **第一个参数**是个**数组**，包含**被 JS 解释过的字面量字符串**；
2. **随后的参数**是**每个替换位的解释值**。
3. 标签函数的参数**一般定义为剩余参数形式**，以便更容易处理数据。

```js
function tag(literals, ...substitutions) {
    // literals: 字面量字符串数组
    // substitutions: 各替换位的解释值
}
```

**实例拆解**：

```js
let count = 10, price = 0.25;
let message = passthru`${count} items cost $${(count * price).toFixed(2)}.`;
```

`passthru()` 会接收到三个参数：

| 参数 | 内容 |
|---|---|
| `literals[0]` | 首个替换位**之前的空字符串** `""` |
| `literals[1]` | 首个替换位与第二个替换位之间的字符串 `" items cost $"` |
| `literals[2]` | 第二个替换位之后的字符串 `"."` |
| `substitutions[0]` | `10`——`count` 变量的解释值 |
| `substitutions[1]` | `"2.50"`——`(count * price).toFixed(2)` 的解释值 |

> [!note] 核心恒等式（必考）
> - `literals` 的**第一个元素总是空字符串**，以确保 **`literals[0]` 总是字符串的起始部分**，正如 **`literals[literals.length - 1]` 总是字符串的结尾部分**。
> - 替换位的元素数量**总是比字面量元素少 1**，即 **`substitutions.length === literals.length - 1` 恒为 `true`**。

**模拟模板字面量默认行为**（交替使用两个数组）：

```js
function passthru(literals, ...substitutions) {
    let result = "";
    // 用 substitutions.length 而不是 literals.length，避免 substitutions 越界
    for (let i = 0; i < substitutions.length; i++) {
        result += literals[i];
        result += substitutions[i];
    }
    result += literals[literals.length - 1];   // 补上最后一段字面量
    return result;
}
```

> [!warning] 易错点
> 循环中必须使用 **`substitutions.length`** 而不是 `literals.length`，**以避免 `substitutions` 数组越界**（因为它比 `literals` 少一个元素）。

##### 2.8.2 使用模板字面量中的原始值

- 模板标签**也能访问字符串的原始信息**，主要指**可以访问字符在转义之前的形式**。
- 获取原始字符串值的**最简单方式是使用内置的 `String.raw()` 标签**。

```js
let message1 = `Multiline\nstring`;
let message2 = String.raw`Multiline\nstring`;

console.log(message1);   // "Multiline" 换行 "string" —— \n 被解释为换行
console.log(message2);   // "Multiline\\nstring" —— \n 保留原始形式（反斜线与 n 两个字符）
```

> [!note] 价值
> 像这样**提取原始字符串信息**，可以在必要时进行**更复杂的处理**（如自定义转义、DSL 解析）。

> [!question] 自测
> 1. `codePointAt()` 的参数是字符位置还是码元位置？
> 2. 如何判断一个字符是 BMP 字符还是扩展平面字符？边界值是多少？
> 3. `u` 标志切换了正则的什么工作模式？
> 4. `y` 与 `g` 在 `lastIndex` 上有哪两点相同、哪一点不同？为什么 `str.match(/re/y)` 不体现粘连？
> 5. `endsWith("x", 3)` 的第二个参数 3 是怎么用的？
> 6. 标签函数里 `substitutions.length` 与 `literals.length` 的关系是什么？`literals[0]` 是什么？

---

### 第3章 函数

> [!tip] 本章定位
> 函数章节是 ES6 改动量最大的一章，七块内容：**默认参数 → 剩余参数 → 扩展运算符 → name 属性 → `new.target` → 块级函数 → **箭头函数** → 尾调用优化**。
> 必背三条：**① 参数默认值有 TDZ，只能引用前面的参数；② 箭头函数没有 `this` / `arguments` / `prototype` / `[[Construct]]`；③ 尾调用优化只在严格模式且满足三个条件时生效。**

#### 3.1 带参数默认值的函数

**背景**：JS 函数的独特之处是**可以接受任意数量的参数，而无视函数声明处的参数数量**；调用时未提供的参数经常**使用默认值来代替**。

##### 3.1.1 在 ES5 中模拟参数默认值

**模式一：逻辑或 `||`**

```js
function makeRequest(url, timeout, callback) {
    timeout = timeout || 2000;
    callback = callback || function() {};
    // ...
}
```

| 要点 | 说明 |
|---|---|
| 原理 | `||` 在**左侧的值为假**时总会返回右侧的操作数 |
| 为何可行 | 函数的具名参数在未被明确提供时会是 **`undefined`** |
| **瑕疵** | 若 `timeout` 的有效值实际是 **0**，因为 **0 是假值**，`timeout` 会被替换成 **2000** |

**模式二：`typeof` 检测（更安全）**

```js
function makeRequest(url, timeout, callback) {
    timeout = (typeof timeout !== "undefined") ? timeout : 2000;
    callback = (typeof callback !== "undefined") ? callback : function() {};
}
```

> [!note] 评价
> 更安全，但**依然为实现一个基本需求书写了过多代码**——它代表了一种**公共模式**，流行的 JS 库中充斥着类似代码。这正是 ES6 要内置化的动因。

##### 3.1.2 ES6 中的参数默认值

**初始化形式**：在参数未被正式传递进来时使用默认值。

```js
function makeRequest(url, timeout = 2000, callback = function() {}) {
    // 只要求第一个参数始终被传递
}
```

| 调用方式 | 结果 |
|---|---|
| `makeRequest("/foo")` | 使用两个默认值 |
| `makeRequest("/foo", 500)` | `timeout = 500`，`callback` 用默认值 |
| `makeRequest("/foo", 500, function(body) { ... })` | **默认值都不会被使用** |
| `makeRequest("/foo", undefined, cb)` | `timeout` 使用默认值（**明确传 `undefined` 也触发默认值**） |
| `makeRequest("/foo", null, cb)` | **`null` 是有效值**，不会使用默认值 |

> [!note] 关键结论
> **只有在未传递第二个参数、或明确将第二个参数值指定为 `undefined` 时，`timeout` 的默认值才会被使用。**
> 可以在**任意位置**指定默认值，**即使该参数排在未指定默认值的参数之前也可以**：
> ```js
> function makeRequest(url, timeout = 2000, callback) { }   // 合法
> ```

##### 3.1.3 参数默认值如何影响 arguments 对象

| 环境 | `arguments` 是否反映具名参数的变化 |
|---|---|
| **ES5 非严格模式** | **会**——`arguments` 对象总是被更新以反映具名参数的变化 |
| **ES5 严格模式** | **不会**——消除了这种混乱情况 |
| **ES6 使用参数默认值的函数** | **总是与 ES5 严格模式一致**，**无论此时函数是否明确运行在严格模式下** |

```js
// ES5 非严格模式
function mixArgs(first, second) {
    console.log(first === arguments[0]);    // true
    first = "c"; second = "d";
    console.log(first === arguments[0]);    // true —— arguments 被同步更新
    console.log(second === arguments[1]);   // true
}

// ES6 带默认值 → 严格模式行为
function mixArgs(first, second = "b") {
    console.log(arguments.length);          // 1（只传了 first）
    console.log(first === arguments[0]);    // true
    first = "c";
    console.log(first === arguments[0]);    // false —— 不再同步
}
```

##### 3.1.4 参数默认值表达式

**默认值并不要求一定是基本类型的值**——可以调用函数产生默认值。

```js
function getValue() {
    return 5;
}
function add(first, second = getValue()) {
    return first + second;
}
console.log(add(1, 1));   // 2
console.log(add(1));      // 6
```

| 要点 | 说明 |
|---|---|
| 求值时机 | **仅在调用 `add()` 而未提供第二个参数时才调用 `getValue()`**；**`getValue()` 的函数声明初次被解析时并不会调用** |
| 可变默认值 | 若 `getValue()` 写为可变的，则**可能返回可变的值** |

```js
let value = 5;
function getValue() {
    return value++;
}
function add(first, second = getValue()) {
    return first + second;
}
console.log(add(1));   // 6
console.log(add(1));   // 7 —— value 已递增
```

**引用前面的参数作为后面参数的默认值**：

```js
function add(first, second = first) {
    return first + second;
}
console.log(add(1, 1));   // 2
console.log(add(1));      // 2 —— 只传一个参数会让两个参数获得相同的值

// 也可以把 first 传给函数来产生 second 的值
function add(first, second = getValue(first)) {
    return first + second;
}
```

> [!warning] 易错点：只能引用前方的参数
> ```js
> function add(first = second, second) {   // 允许写
>     return first + second;
> }
> console.log(add(1, 1));         // 2
> console.log(add(undefined, 1)); // 抛出错误
> ```
> 调用 `add(undefined, 1)` 出错是因为 **`second` 在 `first` 之后定义，不能将其作为后者的默认值**——原因要回到**暂时性死区**。

##### 3.1.5 参数默认值的暂时性死区

- 参数默认值**同样有着无法访问特定参数的暂时性死区**。
- **与 `let` 声明相似，函数每个参数都会创建一个新的标识符绑定**，**在初始化之前不允许被访问**，否则抛错。
- **参数初始化会在函数被调用时进行**——无论是给参数传递了值，还是使用了默认值。

```js
function add(first = second, second) {
    return first + second;
}
console.log(add(1, 1));          // 2
console.log(add(undefined, 1));  // 抛出错误

// 调用 add(1, 1) 相当于：
// let first = 1;
// let second = 1;

// 调用 add(undefined, 1) 相当于：
// let first = second;   // ← second 尚在 TDZ 中，抛错
// let second = 1;
```

> [!note] 核心结论
> **`second` 可以使用 `first` 来初始化，因为此时 `first` 总是已完成初始化；反之则不行。** 这与第 1 章 `let` 绑定的行为一致。

> [!warning] 易错点：参数作用域与函数体作用域是分离的
> **函数参数拥有各自的作用域和暂时性死区，与函数体的作用域相分离**——这意味着**参数的默认值不允许访问在函数体内部声明的任意变量**。

#### 3.2 使用不具名参数

- JS 早就提供 `arguments` 对象用于查看传递给函数的所有参数，**不必分别指定每个参数**。

```js
function pick(object) {
    let result = Object.create(null);
    // 从索引 1 开始：跳过第一个具名参数 object
    for (let i = 1, len = arguments.length; i < len; i++) {
        result[arguments[i]] = object[arguments[i]];
    }
    return result;
}
```

> [!warning] `arguments` 方案的两个缺点
> 1. **完全看不出该函数能处理多个参数**——你可以再多定义几个参数，但依然不足以标明"能处理任意数量"；
> 2. 由于第一个参数被命名并直接使用，**寻找需要复制的属性时必须从 `arguments` 索引位置 1 开始，而不是 0**——多了一件需要留意的事。
>
> ES6 引入**剩余参数**就是为了解决这两个问题。

#### 3.3 剩余参数

**语法**：三个点（`...`）与一个紧跟着的具名参数；它是**包含传递给函数的其余参数的一个数组**。

```js
function pick(object, ...keys) {
    let result = Object.create(null);
    for (let i = 0, len = keys.length; i < len; i++) {
        result[keys[i]] = object[keys[i]];
    }
    return result;
}
```

| 对比 | `arguments` | 剩余参数 `...keys` |
|---|---|---|
| 包含范围 | **包含所有参数**（连第一个也算） | **只包含 `object` 之后的参数** |
| 迭代 | 需从索引 1 开始 | **可以从头到尾迭代，无需顾虑** |
| 语义 | 看不出能处理多个参数 | **签名本身就表明了可变参数** |

##### 3.3.1 剩余参数的限制条件

| 限制 | 说明 |
|---|---|
| ① 只能有一个剩余参数，且**必须放在最后** | `function pick(object, ...keys, last) { }` → **语法错误**（`last` 跟在剩余参数后面） |
| ② **不能在对象字面量的 setter 属性中使用** | `let obj = { set name(...value) { } }` → **语法错误** |

> [!note] 限制②的原因
> **对象字面量的 setter 被限定只能使用单个参数**；而剩余参数**按定义不限制参数数量**，因此不被许可。

##### 3.3.2 剩余参数如何影响 arguments 对象

- `arguments` 对象在函数被调用时**反映传入的参数**，**与剩余参数能协同工作**。
- **核心结论：`arguments` 对象总能正确反映被传入函数的参数，而无视剩余参数的使用。**

```js
function checkArgs(...args) {
    console.log(args.length);        // 2
    console.log(arguments.length);   // 2 —— 依然正确
    console.log(args[0], arguments[0]);
    console.log(args[1], arguments[1]);
}
checkArgs("a", "b");
```

#### 3.4 函数构造器的增强能力

- `Function` 构造器允许**动态创建新函数**，在 JS 中并不常用；**传给该构造器的参数都是字符串**，它们就是目标函数的参数与函数体。
- **ES6 增强**：允许使用**默认参数**与**剩余参数**。

```js
// 默认参数：为参数名称添加 = 与默认值
var add = new Function("first", "second = first",
                       "return first + second");
console.log(add(1, 1));   // 2
console.log(add(1));      // 2 —— 只传一个参数时 first 的值被赋给 second

// 剩余参数：在最后一个参数前添加 ...
var pickFirst = new Function("...args", "return args[0]");
console.log(pickFirst(1, 2));   // 1
```

> [!note] 语法一致性
> 这里的语法**与不使用 `Function` 的函数声明完全一致**。

#### 3.5 扩展运算符

| 运算符 | 方向 |
|---|---|
| 剩余参数 | 把**多个独立的参数合并到一个数组中** |
| **扩展运算符** | 将**一个数组分割**，并把各个项作为**分离的参数**传给函数 |

```js
let values = [25, 50, 75, 100];

// 只处理两个值很简单
console.log(Math.max(25, 50));        // 50

// ES5：Math.max() 不允许传入数组 → 用 apply
console.log(Math.max.apply(Math, values));   // 100（额外语法混淆了真实意图）

// ES6：扩展运算符
console.log(Math.max(...values));     // 100

// 与其他参数混用：确保最小值不小于 0
console.log(Math.max(...values, 0));  // 100
console.log(Math.max(0, ...[-1, -2]));  // 0
```

> [!note] 核心结论
> **用扩展运算符传递参数，使得更容易将数组作为函数参数使用——在大部分场景中，扩展运算符都是 `apply()` 方法的合适替代品。**

#### 3.6 ES6 的名称属性

**ES6 中所有函数都有适当的 `name` 属性值。**

##### 3.6.1 选择合适的名称

```js
function doSomething() { }
var doAnotherThing = function() { };

console.log(doSomething.name);      // "doSomething" —— 函数声明，用声明名
console.log(doAnotherThing.name);   // "doAnotherThing" —— 匿名函数表达式，用被赋值的变量名
```

##### 3.6.2 名称属性的特殊情况

| 场景 | `name` 的值 | 规则 |
|---|---|---|
| 具名函数表达式赋给变量 | `"doSomethingElse"` | **函数表达式自己的名称优先级高于赋值目标的变量名** |
| 对象字面量的方法 `person.sayName()` | `"sayName"` | 正如对象字面量指定的那样 |
| getter | `"get firstName"` | 带 **`get` 前缀**以标明特征 |
| setter | `"set firstName"` | 带 **`set` 前缀** |
| `bind()` 创建的函数 | `"bound doSomething"` | 名称前带 **`bound` 前缀** |
| `Function` 构造器创建的函数 | `"anonymous"` | 带 **`anonymous` 前缀** |

```js
var doSomething = function doSomethingElse() { };
var person = {
    get firstName() { return "Nicholas"; },
    sayName: function() { console.log(this.name); }
};
console.log(doSomething.name);                // "doSomethingElse"
console.log(person.sayName.name);             // "sayName"
// getter/setter 必须用 Object.getOwnPropertyDescriptor() 检索
var descriptor = Object.getOwnPropertyDescriptor(person, "firstName");
console.log(descriptor.get.name);             // "get firstName"

var doSomething2 = function() { };
console.log(doSomething2.bind(null).name);    // "bound doSomething2"
console.log((new Function()).name);           // "anonymous"
```

#### 3.7 明确函数的双重用途

- **ES5 及更早版本**：函数根据**是否使用 `new` 调用**而有双重用途；使用 `new` 时，函数内部的 **`this` 是一个新对象，并作为函数的返回值**。

```js
function Person(name) {
    this.name = name;
}
var person = new Person("Nicholas");
var notAPerson = Person("Nicholas");
console.log(person);        // Person 实例
console.log(notAPerson);    // undefined —— 并且在非严格模式下给全局对象添加了 name 属性
```

> [!note] 约定
> **`Person` 首字母大写是指示其应当使用 `new` 来调用的唯一标识**——这在 JS 编程中十分普遍。函数双重角色的混乱情况在 ES6 中发生了改变。

**JS 为函数提供了两个不同的内部方法**：

| 内部方法 | 触发条件 | 行为 |
|---|---|---|
| **`[[Call]]`** | **未使用 `new`** 调用 | 执行**代码中显示的函数体** |
| **`[[Construct]]`** | **使用 `new`** 调用 | 负责创建**被称为新目标（new target）的新对象**，并使用该新目标作为 `this` 去执行函数体 |

- **拥有 `[[Construct]]` 方法的函数被称为构造器。**
- **并不是所有函数都拥有 `[[Construct]]` 方法**，因此**不是所有函数都能用 `new` 调用**——**箭头函数就没有该方法**。

##### 3.7.1 在 ES5 中判断函数如何被调用

```js
function Person(name) {
    if (this instanceof Person) {
        this.name = name;
    } else {
        throw new Error("You must use new with Person.");
    }
}
```

| 要点 | 说明 |
|---|---|
| 原理 | 对 `this` 值进行检查，判断其**是否为构造器的一个实例**；是则继续，否则抛错 |
| 为何奏效 | `[[Construct]]` 方法创建了 `Person` 的一个新实例并将其赋值给 `this` |
| **缺陷（不可靠）** | **在不使用 `new` 的情况下 `this` 仍然可能是 `Person` 的实例** |

```js
var person = new Person("Nicholas");
var notAPerson = Person.call(person, "Michael");   // 能正常工作！
```

> [!warning] 易错点
> 调用 `Person.call()` 并把 `person` 作为第一个参数传入，意味着**把 `Person` 内部的 `this` 设置为了 `person`**——**对于该函数来说，没有任何方法能将这种方式与使用 `new` 调用区分开来**。

##### 3.7.2 new.target 元属性

- **元属性**：指"非对象"（例如 `new`）上的一个属性，并提供关联到它的目标的附加信息。

| 调用方式 | `new.target` 的值 |
|---|---|
| `[[Construct]]` 被调用（用了 `new`） | 被填入 **`new` 运算符的作用目标**——**通常是新创建的对象实例的构造器**，并且会成为函数体内部的 `this` 值 |
| `[[Call]]` 被执行（没用 `new`） | **`undefined`** |

```js
function Person(name) {
    if (typeof new.target !== "undefined") {
        this.name = name;
    } else {
        throw new Error("You must use new with Person.");
    }
}
var person = new Person("Nicholas");       // OK
var notAPerson = Person("Nicholas");       // 抛出错误
```

**也可以检查 `new.target` 是否为特定构造器**：

```js
function Person(name) {
    if (new.target === Person) {
        this.name = name;
    } else {
        throw new Error("You must use new with Person.");
    }
}
function AnotherPerson(name) {
    Person.call(this, name);      // 此处 Person 内部的 new.target 为 undefined → 抛错
}
var person = new Person("Nicholas");            // OK
var anotherPerson = new AnotherPerson("Nicholas");  // 抛出错误
```

> [!warning] 易错点
> **在函数之外使用 `new.target` 会有语法错误。**

#### 3.8 块级函数

| 版本 | 块中声明函数的行为 |
|---|---|
| **ES3 或更早** | 严格来说**应当是一个语法错误**，但**所有浏览器都支持**该语法，**每个浏览器都有轻微的行为差异** → 最佳实践：**不要在代码块中声明函数**（更好的选择是使用函数表达式） |
| **ES5 严格模式** | 为代码块内部的函数声明**引入了一个错误** |
| **ES6** | 将 `doSomething()` 视为**块级声明**，**允许它在定义所在的代码块内部被访问** |

```js
"use strict";
if (true) {
    console.log(typeof doSomething);   // "function" —— 被提升到块顶部
    function doSomething() { }
    doSomething();
}
console.log(typeof doSomething);       // "undefined" —— 块执行完毕后不复存在
```

> [!note] 提升规则
> **块级函数会被提升到定义所在的代码块的顶部**，因此 `typeof doSomething` 返回 `"function"`，**即便该检查位于函数定义位置之前**。一旦 `if` 代码块执行完毕，`doSomething()` 也就不复存在。

##### 3.8.1 决定何时使用块级函数

| 对比 | 块级函数 | `let` 函数表达式 |
|---|---|---|
| 跳出块之后 | **函数定义被移除**（二者相似） | 函数定义被移除 |
| **是否提升** | **会被提升到所在代码块的顶部** | **不会**，存在 TDZ |

```js
"use strict";
if (true) {
    console.log(typeof doSomething);   // 抛出错误
    let doSomething = function() { };  // let 声明尚未执行 → doSomething 在 TDZ 中
    doSomething();
}
```

> [!note] 选择依据
> **根据是否想要提升来选择应当使用块级函数还是 `let` 表达式。**

##### 3.8.2 非严格模式的块级函数

- ES6 **在非严格模式下同样允许使用块级函数**，但**行为有细微不同**：**块级函数的作用域会被提升到所在函数或全局环境的顶部，而不是代码块的顶部**。

```js
if (true) {
    console.log(typeof doSomething);   // "function"
    function doSomething() { }
    doSomething();
}
console.log(typeof doSomething);       // "function" —— 非严格模式下被提升到全局，块外仍存在
```

> [!note] 目的
> ES6 标准化了这种行为，**以移除浏览器之前存在的不兼容性**——于是在所有 ES6 运行环境中其行为都会遵循相同的方式。

#### 3.9 箭头函数

**为什么要有箭头函数**（两个理由）：

1. **最重要**：在 JS 编程中 **`this` 绑定是发生错误的常见根源之一**——嵌套函数中会因调用方式不同而**丢失对外层 `this` 值的追踪**，导致预期外的程序行为；
2. 箭头函数**使用单一的 `this` 值来执行代码**，使得 **JS 引擎可以更容易对代码的操作进行优化**；而常规函数**可能会作为构造函数使用**（导致 `this` 易变而不利优化）。

> [!note] `name` 属性
> **箭头函数也拥有 `name` 属性，并且遵循与其他函数相同的规则。**

##### 3.9.1 箭头函数语法

**通式**：`参数 → 箭头 → 函数体`。

| 变体 | 写法 |
|---|---|
| 单个参数、表达式体 | `var reflect = value => value;`（等价于 `return value;`，**即使没有明确的 `return` 语句也会返回**） |
| 多个参数 | `var sum = (num1, num2) => num1 + num2;`（**参数必须放在括号内**，逗号分隔） |
| 无参数 | `var getName = () => "Nicholas";`（**必须使用一对空括号**） |
| 传统函数体（多语句） | `var sum = (num1, num2) => { return num1 + num2; };`（**用花括号包裹并明确定义返回值**） |
| 空函数 | `var doNothing = () => { };`（**必须使用空的花括号**） |
| 返回对象字面量 | `var getTempItem = id => ({ id: id, name: "Temp" });`（**必须把字面量包裹在圆括号内**） |

> [!warning] 易错点：返回对象字面量必须加括号
> 花括号被用于表示函数主体，所以**若想从函数体内向外返回一个对象字面量，就必须将该字面量包裹在圆括号内**——**标示括号内是一个字面量而不是函数体**。

> [!note] 花括号内基本可当传统函数对待，**唯一例外是 `arguments` 对象不可用**。

##### 3.9.2 创建立即调用函数表达式

**IIFE（immediately-invoked function expression）**：定义一个匿名函数并**在未保存引用的情况下立刻调用它**；用于**创建一个作用域并隔离在程序其他部分外**。

```js
let person = function(name) {
    return {
        getName: function() {
            return name;          // name 有效地成为所返回对象的私有成员
        }
    };
}("Nicholas");
console.log(person.getName());    // "Nicholas"
```

**箭头函数版本**：

```js
let person = ((name) => {
    return {
        getName: function() {
            return name;
        }
    };
})("Nicholas");
```

> [!warning] 易错点：括号位置不同
> **括号仅包裹了箭头函数的定义，并未包裹 `("Nicholas")`**。
> 这有别于传统函数——**传统函数的括号既可以连函数定义与参数调用一起包裹，也可以只包裹函数定义**。

##### 3.9.3 没有 this 绑定

**问题**：函数内部的 `this` 值可以被改变，取决于调用该函数时的上下文，**完全可能错误地影响了一个对象**。

```js
var PageHandler = {
    id: "123456",
    init: function() {
        document.addEventListener("click", function(event) {
            this.doSomething(event.type);     // 出错！
        }, false);
    },
    doSomething: function(type) {
        console.log("Handling " + type + " for " + this.id);
    }
};
```

> [!warning] 错误原因
> **`this` 是对事件目标对象（本例中是 `document`）的一个引用**，而不是被绑定到 `PageHandler` 上——**`this.doSomething()` 并不存在于 `document` 对象上**。

**修正方案一：`bind()`**

```js
init: function() {
    document.addEventListener("click", (function(event) {
        this.doSomething(event.type);
    }).bind(this), false);
}
```
（通过调用 `bind(this)` 创建了一个新函数，其 `this` 被绑定到当前 `this`（即 `PageHandler`）上。）

**修正方案二（更好）：箭头函数**

```js
var PageHandler = {
    id: "123456",
    init: function() {
        document.addEventListener("click",
            event => this.doSomething(event.type), false);
    },
    doSomething: function(type) {
        console.log("Handling " + type + " for " + this.id);
    }
};
```

| 要点 | 说明 |
|---|---|
| 核心机制 | **箭头函数没有 `this` 绑定**——箭头函数内部的 `this` 值**只能通过查找作用域链来确定** |
| 被非箭头函数包含时 | `this` 值**与该函数的相等** |
| 否则 | `this` 值就是**全局对象**（浏览器中是 `window`，Node.js 中是 `global`） |
| **`prototype`** | **箭头函数被设计为"抛弃型"函数，不能被用于定义新的类型；`prototype` 属性的缺失让这个特性显而易见** |
| **`new`** | 对箭头函数使用 `new` 会**导致错误**——因为箭头函数**不存在 `[[Construct]]` 方法** |
| **`call/apply/bind`** | 由于 `this` 由包含它的函数决定，**不能使用 `call()`、`apply()` 或 `bind()` 来改变其 `this` 值** |

##### 3.9.4 箭头函数与数组

```js
// 传统写法：为一个非常简单的工序使用了过多代码
var result = values.sort(function(a, b) {
    return a - b;
});

// 箭头函数
var result = values.sort((a, b) => a - b);
```

> [!note] 结论
> **能使用回调函数的数组方法（例如 `sort()`、`map()` 与 `reduce()`），都能从箭头函数的简洁语法中获得收益**——它将看似复杂的需求转换为简单的代码。

##### 3.9.5 没有 arguments 绑定

- 箭头函数**没有自己的 `arguments` 对象**，但**仍然能访问包含它的函数的 `arguments` 对象**——**无论此后箭头函数在何处执行，该对象都是可用的**。

```js
function outerFunction() {
    return () => arguments[0];     // 访问的是 outerFunction 的 arguments
}
var arrowFunction = outerFunction(5);
console.log(arrowFunction());     // 5
```

> [!note] 原理
> 尽管箭头函数已不在创建它的函数的作用域内，但**由于 `arguments` 标识符的作用域链解析，`arguments` 对象依然可被访问**。

##### 3.9.6 识别箭头函数

- 尽管语法不同，**箭头函数依然属于函数，并能被照常识别**（`typeof` 返回 `"function"`，有 `name` 属性）。
- **仍然可以对箭头函数使用 `call()`、`apply()` 与 `bind()` 方法，虽然函数的 `this` 绑定并不会受影响。**

#### 3.10 尾调用优化

- **尾调用（tail call）**：**调用函数的语句是另一个函数的最后语句**。
- ES6 中对函数最有趣的改动之一，是**一项引擎优化**，它改变了尾部调用的系统。

```js
function doSomething() {
    return doSomethingElse();     // 尾调用
}
```

**ES5 引擎的处理**：尾调用**与其他函数调用一样处理**——**一个新的栈帧（stack frame）被创建并推到调用栈之上**。这意味着**之前每个栈帧都被保留在内存中，当调用栈太大时会出问题**。

##### 3.10.1 有何不同？

- **ES6 在严格模式下力图为特定尾调用减少调用栈的大小**（**非严格模式的尾调用则保持不变**）。
- 满足以下条件时，**尾调用优化会清除当前栈帧并再次利用它，而不是为尾调用创建新的栈帧**：

| 条件 | 说明 |
|---|---|
| ① | **尾调用不能引用当前栈帧中的变量**（意味着该函数**不能是闭包**） |
| ② | 进行尾调用的函数**在尾调用返回结果后不能做额外操作** |
| ③ | **尾调用的结果作为当前函数的返回值** |

```js
"use strict";
// ✅ 满足全部三个条件，能被轻易优化
function doSomething() {
    return doSomethingElse();
}

// ❌ 不返回结果 → 无法优化
function doSomething() {
    doSomethingElse();
}

// ❌ 返回结果后做了额外操作 → 无法优化
function doSomething() {
    return 1 + doSomethingElse();
}

// ❌ 结果先存入变量再返回 → 无法优化（值没有被立即返回）
function doSomething() {
    var result = doSomethingElse();
    return result;
}

// ❌ 闭包访问局部变量 num → 优化被关闭
function doSomething() {
    var num = 1,
        func = () => num;
    return func();
}
```

> [!warning] 易错点：闭包是最难避免的情况
> **使用闭包或许就是需要避免的最困难情况**——闭包能访问上层作用域的变量，**会导致尾调用优化被关闭**（即便调用后立即返回了结果）。

##### 3.10.2 如何控制尾调用优化

- 实践中，**尾调用优化在后台进行，所以不必考虑太多**，除非要尽力去优化一个函数。
- **主要用例是在递归函数中，而且在其中的优化具有最大效果。**

```js
// ❌ 不会被优化：递归调用之后还要执行乘法运算
function factorial(n) {
    if (n <= 1) {
        return 1;
    } else {
        return n * factorial(n - 1);   // 乘法在调用之后 → 调用栈增长，可能堆栈溢出
    }
}

// ✅ 能被优化：用默认参数把乘法移出 return 语句
function factorial(n, p = 1) {
    if (n <= 1) {
        return 1 * p;
    } else {
        let result = n * p;
        return factorial(n - 1, result);   // 最后的调用之后不做任何运算
    }
}
```

> [!note] 核心结论
> **尾调用优化是书写任意递归函数时都需要考虑的因素**——它能提供**显著的性能提升**，尤其是被应用到计算复杂度很高的函数时。

#### 3.11 补充：`var f = function() {}` 与 `function f() {}` 的区别

| 写法 | 名称 | 定义时机 |
|---|---|---|
| `var functionOne = function() { };` | **函数表达式** | **只会在到达赋值的那一行才会被真正定义** |
| `function functionTwo() { }` | **函数声明** | **会在包含它的函数或 script 脚本执行的时候马上被定义**（提升） |

> [!note] 语料原文结论
> 原文示例中形如 `if (test) { function functionThree() { } }` 的写法，**无论 `test` 的值是真是假，实际上已经定义了 `functionThree` 函数**。

> [!tip] 倾向
> 原作者倾向**使用"函数表达式"声明（第一种方式）**，因为**这种方式可以控制可见性**。

> [!question] 自测
> 1. `||` 做默认参数有什么瑕疵？ES6 默认值对 `null` 和 `undefined` 分别怎么处理？
> 2. 使用参数默认值的函数中，`arguments` 表现得像 ES5 的哪种模式？
> 3. 为什么 `function add(first = second, second) {}` 调用 `add(undefined, 1)` 会抛错？
> 4. 剩余参数有哪两条限制？setter 里为什么不能用？
> 5. `new.target` 在 `[[Call]]` 和 `[[Construct]]` 下分别是什么？函数外用会怎样？
> 6. 箭头函数缺哪四样东西（`this` / `arguments` / `prototype` / `[[Construct]]`）？
> 7. 尾调用优化的三个条件是什么？阶乘函数为什么要加一个 `p` 默认参数？

---

### 第4章 扩展的对象功能

> [!tip] 本章定位
> 六块内容：**对象类别 → 对象字面量三项扩展（速记属性 / 方法简写 / 计算属性名）→ `Object.is` / `Object.assign` → 重复属性与枚举顺序 → 原型增强（`setPrototypeOf` + `super`）→ 方法的正式定义（`[[HomeObject]]`）**。
> 必背：**`Object.is` 只在 `+0/-0` 与 `NaN` 两点上不同于 `===`；`Object.assign` 是浅拷贝且会把访问器属性降级为数据属性；`super` 只能用在方法简写里。**

#### 4.1 对象类别

| 类别 | 定义 | 备注 |
|---|---|---|
| **普通对象（ordinary object）** | 拥有 JS 对象**所有默认的内部行为** | — |
| **奇异对象（exotic object）** | 其内部行为**在某些方面有别于默认行为** | — |
| **标准对象（standard object）** | **在 ES6 中被定义的对象**，例如 `Array`、`Date` 等 | 标准对象**可以是普通的，也可以是奇异的** |
| **内置对象（built-in object）** | **在脚本开始运行时由 JS 运行环境提供的对象** | **所有的标准对象都是内置对象** |

> [!note] 关系记忆
> **标准对象 ⊆ 内置对象**；普通/奇异是按"内部行为是否符合默认"划分的**另一条轴**，与标准/内置**不冲突**。

#### 4.2 对象字面量语法的扩展

**背景**：对象字面量是 JS 中**最流行的模式之一**（**JSON 就是基于这种语法**），因为它是一种**创建对象的简洁语法**；ES6 从几个方面把它变得更强大、更简洁。

##### 4.2.1 属性初始化器的速记法

**ES5 的重复问题**：属性名与（提供值的）本地变量名相同，看起来重复了。

```js
// ES5
function createPerson(name, age) {
    return {
        name: name,
        age: age
    };
}

// ES6：只写名称，省略冒号与值
function createPerson(name, age) {
    return {
        name,
        age
    };
}
```

| 要点 | 说明 |
|---|---|
| 触发条件 | 对象的**一个属性名称与本地变量名相同** |
| 引擎行为 | 当对象字面量中的属性**只有名称**时，JS 引擎会**在周边作用域查找同名变量**；若找到，**该变量的值会被赋给同名属性** |
| 收益 | 初始化更简洁，**有助于消除命名错误** |
| 为何流行 | **用局部变量为对象同名属性赋值在 JS 中是极其常见的模式** |

##### 4.2.2 方法简写

```js
// ES5：指定名称 + 完整函数定义
var person = {
    name: "Nicholas",
    sayName: function() {
        console.log(this.name);
    }
};

// ES6：省略冒号与 function 关键字
var person = {
    name: "Nicholas",
    sayName() {
        console.log(this.name);
    }
};
```

| 要点 | 说明 |
|---|---|
| 名称 | **方法简写语法（concise method syntax）** |
| 产物 | 与上例一样在 `person` 中创建了一个方法——`sayName()` 属性被**一个匿名函数**所赋值，**具备 ES5 `sayName()` 方法的所有特征** |
| **关键区别** | **方法简写能使用 `super`，而非简写的方法则不能** |
| `name` 属性 | **就是括号之前的名称**——上例中 `person.sayName()` 的 `name` 属性是 `"sayName"` |

##### 4.2.3 需计算属性名

| 版本 | 用法 |
|---|---|
| ES5 | 对象**实例**上可以用"需计算的属性名"——**用方括号表示法代替小数点表示法**；方括号允许把**变量或字符串字面量**指定为属性名，**字符串中允许存在作为标识符时会导致语法错误的特殊字符** |
| ES5 | 也可以**在对象字面量中将字符串字面量直接用作属性** |
| **ES6** | **需计算属性名是对象字面量语法的一部分**，用的也是**方括号表示法**，与此前在对象实例上的用法一致 |

```js
var person = {};
var lastName = "last name";

person["first name"] = "Nicholas";       // ES5：实例上的方括号表示法
person[lastName] = "Zakas";              // 用变量作属性名

// ES5：对象字面量中直接用字符串字面量
var person2 = {
    "first name": "Nicholas"
};

// ES6：对象字面量中的需计算属性名（可含表达式）
var suffix = " name";
var person3 = {
    ["first" + suffix]: "Nicholas",
    ["last" + suffix]: "Zakas"
};
```

> [!note] 核心结论
> **对象字面量内的方括号表明该属性名需要计算，其结果是一个字符串**——因此其中**可以包含表达式**（上例被计算为 `"first name"` 与 `"last name"`）。
> **任何能放在对象实例方括号内的东西，都可以作为需计算属性名用在对象字面量中。**

#### 4.3 新的方法

> [!note] ES5 以来的设计意图（理解新增方法的放置位置）
> **避免创建新的全局函数，避免在 `Object` 对象的原型上添加新方法**，而是**尝试寻找哪些对象应该被添加新方法**；因此**对其他对象不适用的新方法就被添加到全局的 `Object` 对象上**。
> ES6 在 `Object` 上引入了两个新方法：`Object.is()` 与 `Object.assign()`。

##### 4.3.1 Object.is() 方法

**背景**：比较值时可用 `==` 或 `===`；为避免强制类型转换，许多开发者倾向 `===`。但**严格相等运算符也并不完全准确**：

1. 它认为 **`+0` 与 `-0` 相等**，即使这两者在 JS 引擎中有**不同的表示**；
2. **`NaN === NaN` 会返回 `false`**，因此有必要使用 `isNaN()` 函数来正确检测 `NaN`。

**`Object.is()`**：接受两个参数，在**二者类型相同并且值也相等**时返回 `true`。

| 比较 | `===` | `Object.is()` |
|---|---|---|
| `+0` vs `-0` | `true` | **`false`** |
| `NaN` vs `NaN` | `false` | **`true`** |
| 其他情况 | — | **与 `===` 相同** |

```js
console.log(+0 === -0);              // true
console.log(Object.is(+0, -0));      // false
console.log(NaN === NaN);            // false
console.log(Object.is(NaN, NaN));    // true
console.log(Object.is(5, "5"));      // false
```

> [!note] 使用建议
> **仍然没必要停止使用严格相等运算符**——选择 `Object.is()` 还是 `==` / `===`，**取决于代码的实际情况**。

##### 4.3.2 Object.assign() 方法

**混入（Mixin）**：在 JS 中**组合对象时最流行的模式**——一次混入中，**一个对象会从另一个对象中接收属性与方法**。

```js
// 库里常见的 mixin()
function mixin(receiver, supplier) {
    Object.keys(supplier).forEach(function(key) {
        receiver[key] = supplier[key];
    });
    return receiver;
}
```

| 要点 | 说明 |
|---|---|
| 迭代范围 | 在 `supplier` 对象的**自有属性**上迭代 |
| 复制方式 | **浅复制**——当属性值为对象时，**仅复制其引用** |
| 收益 | `receiver` **获得了新的属性而无须使用继承** |

```js
mixin(myObject, EventTarget.prototype);
// myObject 现在能使用 emit() 发布事件、on() 订阅事件
```

**ES6 的 `Object.assign()`**：接受**一个接收者**以及**任意数量的供应者**，并**返回接收者**。

```js
Object.assign(myObject, EventTarget.prototype);

// 多个供应者：按参数顺序依次接收，后者覆盖前者
var receiver = {};
Object.assign(receiver,
    { type: "js", name: "file.js" },
    { type: "css" }
);
console.log(receiver.type);   // "css" —— 第二个供应者覆盖了第一个
console.log(receiver.name);   // "file.js"
```

> [!warning] 易错点：访问器属性会被"降级"
> **`Object.assign()` 并未在接收者上创建访问器属性，即使供应者拥有访问器属性。**
> 由于 `Object.assign()` **使用赋值运算符**，供应者的**访问器属性会转变成接收者的数据属性**：
> ```js
> var supplier = {
>     get name() { return "file.js"; }
> };
> var receiver = {};
> Object.assign(receiver, supplier);
> // receiver.name 是一个数据属性，值为 "file.js"
> // —— 因为调用 Object.assign() 时 supplier.name 返回的值就是 "file.js"
> ```

#### 4.4 重复的对象字面量属性

| 版本 | 行为 |
|---|---|
| **ES5 严格模式** | 为重复的对象字面量属性**引入了一个检查**，**若找到重复的属性名就会抛出错误** |
| **ES6** | **移除了重复属性的检查**——**严格模式与非严格模式都不再检查**；**排在后面的属性的值会成为该属性的实际值** |

```js
// ES5 严格模式下报错；ES6 合法
var person = {
    name: "Nicholas",
    name: "Greg"        // ES6：实际值为 "Greg"
};
console.log(person.name);   // "Greg"
```

#### 4.5 自有属性的枚举顺序

- **ES5 并没有定义对象属性的枚举顺序**，而是把该问题留给了 JS 引擎厂商；**ES6 严格定义了对象自有属性在被枚举时返回的顺序**。

**基本顺序（必背）**：

1. **所有的数字类型键**，按**升序**排列；
2. **所有的字符串类型键**，按**被添加到对象的顺序**排列；
3. **所有的符号类型键**（详见第 6 章），也按**添加顺序**排列。

```js
var obj = {
    a: 1,
    0: 1,
    c: 1,
    2: 1,
    b: 1,
    1: 1
};
obj.d = 1;
console.log(Object.getOwnPropertyNames(obj).join(""));   // "012acbd"
```

> [!note] 解析
> `Object.getOwnPropertyNames()` 按 **`0`、`1`、`2`、`a`、`c`、`b`、`d`** 的顺序返回。
> **数值类型的键会被合并并排序**，即使这未遵循在对象字面量中的顺序；**字符串类型的键跟在数值键之后**，按被添加的顺序——**对象字面量中定义的键先出现，接下来是此后动态添加的键**（如 `d`）。

#### 4.6 更强大的原型

> [!abstract] 主线
> **原型是在 JS 中进行继承的基础**，ES6 继续让原型更强大：`Object.setPrototypeOf()` + `super` 引用。

##### 4.6.1 修改对象的原型

- 一般来说，**对象的原型会在通过构造器或 `Object.create()` 方法创建该对象时被指定**。
- 直到 ES5 为止，JS 编程**最重要的假定之一**就是**对象的原型在初始化完成后会保持不变**；ES5 添加了 `Object.getPrototypeOf()`，但**仍缺少在初始化之后更改对象原型的标准方法**。
- **ES6 通过添加 `Object.setPrototypeOf()` 改变了这种假定**：允许修改任意指定对象的原型，接受两个参数 —— ① 需要被修改原型的对象；② 将会成为前者原型的对象。

```js
let person = {
    getGreeting() {
        return "Hello";
    }
};
let dog = {
    getGreeting() {
        return "Woof";
    }
};
// 以 person 为原型
let friend = Object.create(person);
console.log(friend.getGreeting());                       // "Hello"
console.log(Object.getPrototypeOf(friend) === person);   // true

// 修改原型
Object.setPrototypeOf(friend, dog);
console.log(friend.getGreeting());                       // "Woof"
console.log(Object.getPrototypeOf(friend) === dog);      // true
```

> [!note] 内部机制
> **对象原型的实际值被存储在一个内部属性 `[[Prototype]]` 上**：`Object.getPrototypeOf()` 返回该属性存储的值，`Object.setPrototypeOf()` 能够修改该值。

##### 4.6.2 使用 super 引用的简单原型访问

**ES5 写法：覆盖方法但仍要调用原型同名方法**

```js
let friend = {
    getGreeting() {
        // 相当于：Object.getPrototypeOf(this).getGreeting().call(this)
        return Object.getPrototypeOf(this).getGreeting.call(this) + ", hi!";
    }
};
```

| 要点 | 说明 |
|---|---|
| `Object.getPrototypeOf()` | 确保能**调用正确的原型**，并在其返回结果上附加字符串 |
| `.call(this)` | 确保**正确设置原型方法内部的 `this` 值** |
| 缺点 | **有点复杂难懂** → 这正是 ES6 引入 `super` 的原因 |

**ES6 的 `super`**：

```js
let friend = {
    getGreeting() {
        return super.getGreeting() + ", hi!";     // 简洁得多
    }
};
```

> [!note] 定义
> **`super` 是指向当前对象的原型的一个指针，实际上就是 `Object.getPrototypeOf(this)` 的值。**

> [!warning] 易错点：`super` 的使用限制
> **你能使用 `super` 引用来调用对象原型上的任何方法，只要这个引用是位于简写的方法之内。**
> **试图在方法简写之外使用 `super` 会导致语法错误**——例如用一个**普通函数**作为具名方法时，`super.getGreeting()` 就会报语法错误，因为**在这种上下文中 `super` 不可用**。

**多级继承下 `super` 的强大之处**：

```js
let relative = Object.create(friend);   // relative → friend → person

// ❌ ES5 写法会出事
relative.getGreeting = function() {
    return Object.getPrototypeOf(this).getGreeting.call(this) + ", hey!";
};
// 调用 relative.getGreeting() 时报错：
// this 是 relative，relative 的原型是 friend，
// 于是 friend.getGreeting().call() 触发反复递归调用，直到堆栈错误
```

> [!warning] 易错点：为什么 ES5 写法会栈溢出
> 因为 `Object.getPrototypeOf(this)` 中的 **`this` 始终是 `relative`**，拿到的是 `friend`，而 `friend.getGreeting()` 里又用 `Object.getPrototypeOf(this)` 再次拿到 `friend` 自身 → **无限递归**。
> **此问题在 ES5 中很难解决，但用 ES6 的 `super` 就很简单**（`super` 由 `[[HomeObject]]` 静态决定，不随 `this` 漂移）。

#### 4.7 正式的"方法"定义

- **在 ES6 之前，"方法"的概念从未被正式定义**——此前仅指**对象的函数属性（而非数据属性）**。
- **ES6 的正式定义：方法是一个拥有 `[[HomeObject]]` 内部属性的函数，此内部属性指向该方法所属的对象。**

**`super` 引用的解析三步（必背）**：

1. 在 **`[[HomeObject]]`** 上调用 **`Object.getPrototypeOf()`** 来获取**对原型的引用**；
2. 接下来，**在该原型上查找同名函数**；
3. 最后，**创建 `this` 绑定并调用该方法**。

```js
let person = {
    getGreeting() {
        return "Hello";
    }
};
let friend = {
    getGreeting() {          // 简写方法 → 有 [[HomeObject]]，指向 friend
        return super.getGreeting() + ", hi!";
    }
};
Object.setPrototypeOf(friend, person);
let relative = Object.create(friend);
console.log(relative.getGreeting());   // "Hello, hi!" —— super 不会因 this 漂移而递归
```

> [!note] 核心结论
> **任何对 `super` 的引用都会使用 `[[HomeObject]]` 属性来判断要做什么。**
> 这就是为什么 `super` **只在方法简写（有 `[[HomeObject]]`）中可用**，也是它能正确处理多级继承的原因。

#### 附录A JavaScript实现类的private、protected、public、static以及继承

> [!info] 语料说明
> 本附录在原文档中是与第 4 章同级的独立文章（语料中为独立 `H1`），内容涉及**用 ES5 手段模拟类与私有成员**，提前涉及第 6 章 **Symbol** 与第 7 章 **WeakMap**，故附在本章之后。

##### A.1 JavaScript中的类

- **定义 JS 中的类，实际上用的是 `function`**（众所周知该语法本是用来定义函数的）；不同于定义函数的是，**可以在 `function` 中通过 `this.xxx` 的方式来定义属性和方法**。

```js
function People(name) {
    this.name = name;             // 公有属性
    this.sayName = function() {   // 公有方法
        return this.name;
    };
    function dec() {              // 私有函数（闭包），不可被外界访问
        // ...
    }
}
```

> [!note] 私有属性怎么做？
> `this.xxx` 只能定义公有属性和方法，**私有属性要用到 JS 闭包的知识来解决**——在构造器内定义局部变量，它就成了私有属性（如 `age`）。

##### A.2 JavaScript中的prototype

**问题**：若一个类有很多方法、又被实例化很多次，**每次实例化都会执行构造器里的代码，这些方法和属性就会被拷贝到每个实例中** → "**吃内存**"。

**`prototype` 的作用**：**给一个类添加一系列常量或方法**；**每当类被实例化之后，实例化的对象会自动获取类的 `prototype` 中定义的方法和属性**。

> [!note] 关键区别
> 这里的获取**类似于 C++ 里面的引用**——**不会在内存里对这些方法和属性进行复制，而是指向**这些方法和属性。

```js
function People(name) {
    this.name = name;
}
People.prototype.sayName = function() {   // 方法只存在一份，实例共享
    return this.name;
};
```

> [!warning] 代价
> 这种方法**可以节约内存，但美中不足的是：无法定义私有属性**。
> 结论：**节省内存（prototype）与定义私有属性（闭包）两者无法兼得**。

##### A.3 类的继承

**JS 没有提供继承的函数，只能自己写**（此处借用 `lufylegend.js` 中的继承方法 `base`）。

**继承函数的原理**：**复制类的方法和属性**——只要做到这点就可以实现继承。

```js
function base(derived, baseClass) {
    // 1. 遍历 prototype，获取原型链中定义的方法和属性
    for (var p in baseClass.prototype) {
        derived.prototype[p] = baseClass.prototype[p];
    }
    // 2. 用 apply 调用父类的构造器，复制构造器中的属性和方法
    derived.prototype.initialize = function() {
        baseClass.apply(this, arguments);
    };
}
```

| 步骤 | 做法 |
|---|---|
| ① | **通过遍历 `prototype` 来获取原型链中定义的方法和属性** |
| ② | **通过 `apply` 调用父类的构造器，进行构造器中属性和方法的复制** |

##### A.4 静态属性和方法的定义

```js
// 静态类：直接用对象字面量定义（JS 中的静态类也可以这样定义）
var StaticClass = {};
StaticClass.staticMethod = function() { };   // 添加静态类中的方法和属性

// 向"类"中添加静态属性或方法：直接挂在构造器函数上
People.staticProp = "value";
People.staticMethod = function() { };
```

> [!note] 要点
> **静态属性和方法的定义在 JS 中非常简单**：静态类用对象字面量；类的静态成员直接挂在构造器函数上即可。

##### A.5 实现一个功能丰富的类

**难点**：上文提到**节省内存和定义私有属性两者无法兼得**——因为 JS 没有实现私有属性的定义，**除了闭包可以阻止外部访问，没有别的办法**（标准做法下），因此要实现"功能丰富的类"需要一些"歪门邪道"的方法。

##### A.6 JavaScript Set/Get访问器

- **Set/Get 访问器是 ES5 的标准**。

```js
var obj = {
    _age: 0,
    get age() {
        return this._age;
    },
    set age(value) {
        if (value < 0) throw new Error("age 不能为负");
        this._age = value;
    }
};
obj.age = 18;
console.log(obj.age);   // 18
```

##### A.7 ES6的private实现（四种方案对比）

###### A.7.1 方案1：约定（如 `_name` 下划线前缀）

| 优点 | 缺点 |
|---|---|
| 写法简单 | **外部可以访问和修改** |
| 调试方便 | **语言没有配合的机制**，如 `for in` 语句会将所有属性枚举出来 |
| 兼容性好 | **命名冲突** |

###### A.7.2 方案2：闭包

**实现一**：

| 优点 | 缺点 |
|---|---|
| 无命名冲突 | **`constructor` 的逻辑变得复杂**——构造函数应该只做对象初始化的事情，现在为实现私有变量必须包含部分方法的实现，代码组织上略不清晰 |
| 外部无法访问和修改 | **方法存在于实例，而非原型上**，**子类也无法使用 `super` 调用** |
| — | **构建增加一点点开销** |

**实现二**：

| 优点 | 缺点 |
|---|---|
| 无命名冲突 | 写法有一点复杂 |
| 外部无法访问和修改 | 构建增加一点点开销 |

> [!note] 对比
> 实现二**修正了实现一"方法不在原型上"的问题**，代价是**写法稍复杂**。

###### A.7.3 方案3：Symbol

| 优点 | 缺点 |
|---|---|
| 无命名冲突 | 写法稍微复杂 |
| 外部无法访问和修改 | 兼容性也还好（原文表述） |
| **无性能损失** | — |

> [!info] 关联
> 详见第 6 章 **Symbol**：用 `Symbol()` 作为属性键，键不出现在 `for in` / `Object.keys()` 中，但可通过 `Object.getOwnPropertySymbols()` 拿到——**是"弱私有"**。

###### A.7.4 方案4：WeakMap

| 优点 | 缺点 |
|---|---|
| 无命名冲突 | 写法比较麻烦 |
| 外部无法访问和修改 | 兼容性有点问题 |
| — | **有一定性能代价** |

> [!info] 关联与原文笔误
> 详见第 7 章 **WeakMap**（弱引用，键必须是对象）。
> **原文此处层级不一致**：方案 1/2/3 是三级标题，方案 4（WeakMap）却用了二级标题——笔记在此统一归为 A.7 下的四级标题以便对照。
> 原文还提到"**如果这样写，你可能觉得封装性不够，你也可以这样写**"，暗示 WeakMap 有两种写法（直接 `weakMap.set(this, ...)` 与把整个私有空间封装进 IIFE）。

> [!question] 自测
> 1. `Object.is()` 与 `===` 有哪两处不同？
> 2. `Object.assign()` 复制访问器属性时会发生什么？为什么？
> 3. ES6 自有属性枚举顺序的三条规则是什么？`{a,0,c,2,b,1}` 再加 `d` 的枚举结果是？
> 4. 为什么 ES5 的 `Object.getPrototypeOf(this).xxx.call(this)` 在多级继承下会栈溢出，而 `super` 不会？
> 5. ES6 对"方法"的正式定义是什么？`super` 解析的三步是什么？
> 6. 四种 ES6 私有属性实现方案各自的致命缺点是什么？

---

### 第5章 解构：更方便的数据访问

> [!tip] 本章定位
> 解构（destructuring）= **将一个数据结构分解为更小的部分的过程**。
> 两条语法线（对象按**属性名**、数组按**位置**）+ 三个通用规则（**默认值只在 `undefined` 时生效**、**右侧为 `null`/`undefined` 必抛错**、**声明时必须给初始化器**）+ 两个高级场景（**混合解构**、**参数解构**）。
> 最实用的三个技巧：**变量互换 `[a, b] = [b, a]`、数组克隆 `[...cloned] = colors`、函数 options 参数解构**。

> [!abstract] 为什么要有解构
> 对象与数组的字面量在 JS 中**是最常用的两种表示法**，并且**感谢流行的 JSON 数据格式，它们已成为这门语言中格外重要的部分**。
> ES5 中从对象/数组提取信息要**书写许多相似的代码**：变量多时要逐个赋值；**嵌套结构则可能要为了一点数据而挖掘整个结构**。ES6 添加解构就是为了让"从中提取你要的数据"容易许多。

#### 5.1 解构为何有用？

**ES5 的痛点写法**：

```js
var options = { repeat: true, save: false };
// 从对象中提取数据并存入本地变量
var repeat = options.repeat,
    save = options.save;
```

| 痛点 | 说明 |
|---|---|
| 重复劳动 | 若有**大量变量**需要处理，**必须逐个为其赋值** |
| 嵌套挖掘 | 若有**嵌套的数据结构**，可能**为了一点数据而挖掘整个结构** |

#### 5.2 对象解构

**语法**：对象解构语法在**赋值语句的左侧**使用了**对象字面量**。

```js
let node = {
    type: "Identifier",
    name: "foo"
};
let { type, name } = node;
console.log(type);   // "Identifier"
console.log(name);   // "foo"
```

| 要点 | 说明 |
|---|---|
| 标识符的双重作用 | `type` 与 `name` **既声明了本地变量，也读取了对象的相应属性值** |
| **必须提供初始化器** | 使用解构配合 `var`、`let` 或 `const` 声明变量时，**必须提供初始化器（等号右边的值）**；缺失会抛出错误 |

```js
var { type, name };              // 语法错误：缺失初始化器
let { type, name };              // 语法错误
const { type, name };            // 语法错误
```

##### 5.2.1 解构赋值

**在赋值时使用解构**（而非声明）——例如想在变量声明之后改变它们的值：

```js
let node = { type: "Identifier", name: "foo" };
let type = "Literal", name = 5;

// 必须用圆括号包裹
({ type, name } = node);
console.log(type);   // "Identifier"
console.log(name);   // "foo"
```

> [!warning] 易错点：为什么要加圆括号
> **暴露的花括号会被解析为代码块语句，而块语句不允许在赋值操作符（等号）左侧出现。**
> **圆括号标示了里面的花括号并不是块语句、而应该被解释为表达式**，从而允许完成赋值操作。

| 要点 | 说明 |
|---|---|
| **表达式的值** | 解构赋值表达式的值为**表达式右侧（在 `=` 之后）的值**——即**在任何期望有个值的位置都可以使用解构赋值表达式** |
| 传参示例 | `outputInfo({ type, name } = node);`——该表达式计算结果为 `node`，对 `type` 与 `name` 的赋值正常进行，**同时 `node` 也被传入了 `outputInfo()` 函数** |
| **右侧为 `null`/`undefined`** | **会抛出错误**——因为**任何读取 `null` 或 `undefined` 的企图都会导致"运行时"错误** |

##### 5.2.2 默认值

- 若**所指定的本地变量在对象中没有找到同名属性**，该变量会被赋值为 **`undefined`**。
- 可以**在属性名后面添加一个等号并指定默认值**。

```js
let node = { type: "Identifier", name: "foo" };
let { type, name, value } = node;
console.log(value);   // undefined

// 指定默认值
let { type, name, value = true } = node;
console.log(value);   // true
```

> [!note] 默认值生效条件（与函数参数默认值一致）
> **只有在对应属性缺失、或对应的属性值为 `undefined` 的情况下，该默认值才会被使用**（`null` 不算）。

##### 5.2.3 赋值给不同的本地变量名

**语法看起来就像对象字面量的非简写属性初始化**，但**方向相反**：

```js
let node = { type: "Identifier", name: "foo" };
let { type: localType, name: localName } = node;
console.log(localType);   // "Identifier"
console.log(localName);   // "foo"
```

| 要点 | 说明 |
|---|---|
| 语义 | `type: localType` 表示**读取名为 `type` 的属性，并把它的值存储在变量 `localType` 上** |
| **方向** | **与传统对象字面量语法相反**——传统语法是**名称在冒号左边、值在冒号右边** |
| 加默认值 | **依然是在本地变量名称后添加等号与默认值** |

```js
let { type: localType, name: localName = "bar" } = node;
```

##### 5.2.4 嵌套的对象解构

**用类似于对象字面量的语法，深入到嵌套的对象结构中去提取数据**：

```js
let node = {
    type: "Identifier",
    name: "foo",
    loc: {
        start: { line: 1, column: 1 },
        end:   { line: 1, column: 4 }
    }
};
let { loc: { start } } = node;
console.log(start.line);    // 1
console.log(start.column);  // 1
```

| 要点 | 说明 |
|---|---|
| 花括号的含义 | 解构模式中的花括号表示**应当下行到 `node` 对象的 `loc` 属性内部去寻找 `start` 属性** |
| 冒号的含义 | **每当有一个冒号在解构模式中出现，就意味着冒号之前的标识符代表需要检查的位置，冒号右侧则是赋值的目标** |
| 冒号右侧有花括号 | 表示**目标被嵌套在对象的更深一层中** |
| 可改名 | 嵌套解构中同样能为本地变量使用不同名称：`let { loc: { start: localStart } } = node;` |
| 深度 | **解构模式可以被嵌套在任意深度的层级，并且在每个层级的功能都一样** |

> [!warning] 易错点：空白花括号是合法但不做事
> ```js
> let { loc: {} } = node;   // 合法，但没有任何效果
> ```
> **空白花括号在对象解构中是合法的，然而它不会做任何事**——使用嵌套解构时需要小心，**你可能无意中就创建了一个没有任何效果的语句**。

#### 5.3 数组解构

**区别**：数组解构时，**解构作用在数组内部的位置上，而不是作用在对象的具名属性上**。

```js
let colors = ["red", "green", "blue"];
let [firstColor, secondColor] = colors;
console.log(firstColor);    // "red"
console.log(secondColor);   // "green"

// 忽略不感兴趣的项
let [, , thirdColor] = colors;
console.log(thirdColor);    // "blue"
```

| 要点 | 说明 |
|---|---|
| 未指定的项 | **任何没有在解构模式中明确指定的项都会被忽略** |
| 数组是否被改变 | **数组本身并没有以任何方式被改变** |
| 初始化器 | 与对象解构相似，使用 `var`、`let`、`const` 时**必须提供初始化器** |

##### 5.3.1 解构赋值

```js
let colors = ["red", "green", "blue"];
let firstColor = "black", secondColor = "purple";
[firstColor, secondColor] = colors;      // 数组解构不必用圆括号包裹
```

> [!warning] 与对象解构的差异
> **数组解构赋值不需要圆括号**（对象解构需要，因为花括号会被当成块语句）。

**经典用例：互换两个变量的值**

```js
// ES5：需要第三个变量作为临时变量（排序算法中十分常用）
let a = 1, b = 2, temp;
temp = a;
a = b;
b = temp;

// ES6：数组解构赋值，不再需要额外变量
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a);   // 2
console.log(b);   // 1
```

> [!note] 机制
> 赋值语句**左侧**的解构模式正如其他数组解构范例，**右侧则是为了互换而临时创建的数组字面量**；`b` 与 `a` 的值分别被复制到临时数组的第一个与第二个位置，并对该数组进行解构，**结果两个变量就互换了它们的值**。

> [!warning] 易错点
> **与对象解构赋值相同，若等号右侧的计算结果为 `null` 或 `undefined`，数组解构赋值表达式也会抛出错误。**

##### 5.3.2 默认值

数组解构赋值**同样允许在数组任意位置指定默认值**；**当指定位置的项不存在、或其值为 `undefined` 时**，默认值被使用。

```js
let colors = ["red"];
let [firstColor, secondColor = "green"] = colors;
console.log(firstColor);    // "red"
console.log(secondColor);   // "green"
```

##### 5.3.3 嵌套的解构

**在整个解构模式中插入另一个数组模式，解构操作就会下行到嵌套的数组中**：

```js
let colors = ["red", ["green", "lightgreen"], "blue"];
let [firstColor, [secondColor]] = colors;
console.log(firstColor);    // "red"
console.log(secondColor);   // "green"
```

> [!note] 要点
> `secondColor` 指向 `colors` 中的 `"green"` 值，**该项被包含在第二个数组中，因此解构模式就要把 `secondColor` 包裹上方括号**。与对象解构相似，**你也能使用任意深度的数组嵌套**。

##### 5.3.4 剩余项

**剩余项（rest items）**：使用 `...` 语法**将剩余的项目赋值给一个指定的变量**。

```js
let colors = ["red", "green", "blue"];
let [firstColor, ...restColors] = colors;
console.log(firstColor);     // "red"
console.log(restColors.length);   // 2
console.log(restColors[0]);  // "green"
console.log(restColors[1]);  // "blue"
```

**另一个有用的功能：克隆数组**

```js
// ES5：用 concat() 克隆数组（方便地克隆数组在 JS 中是个明显被遗漏的功能）
var clonedColors = colors.concat();
console.log(clonedColors);   // ["red","green","blue"]

// ES6：剩余项语法达到同样效果
let [...clonedColors] = colors;
console.log(clonedColors);   // ["red","green","blue"]
```

#### 5.4 混合解构

**对象与数组解构能被用在一起**，以创建更复杂的解构表达式；在对象与数组混合而成的结构中，**能准确提取其中你想要的信息片段**。

```js
let node = {
    type: "Identifier",
    name: "foo",
    loc: {
        start: { line: 1, column: 1 },
        end:   { line: 1, column: 4 }
    },
    range: [0, 3]
};
let {
    loc: { start },
    range: [startIndex]
} = node;
console.log(start.line);     // 1
console.log(startIndex);     // 0
```

> [!note] 关键提醒
> **解构模式中的 `loc:` 与 `range:` 只是对应于 `node` 对象中属性的位置**——混合使用对象与数组解构，**`node` 的任何部分都能提取出来**。
> **对于从 JSON 配置结构中抽取数据来说，这种方法尤其有用，因为它不需要探索整个结构。**

> [!note] 原文笔误
> 语料中此处写作 "**JOSN** 配置结构"，应为 **JSON**。

#### 5.5 参数解构

**场景**：JS 函数接收大量可选参数时，常用模式是**创建一个 `options` 对象**，其中包含了附加的参数。

```js
// 常用 options 模式
function setCookie(name, value, options) {
    options = options || {};
    var secure = options.secure,
        path = options.path,
        domain = options.domain,
        expires = options.expires;
    // ...
}
setCookie("type", "js", { secure: true, expires: 60000 });
```

| 评价 | 说明 |
|---|---|
| 优点 | `name` 与 `value` 是必需参数，`secure`/`path`/`domain`/`expires` 不是；**因为对其余数据没有顺序要求，作为 `options` 对象的具名属性会更有效率，而无须列出一堆额外的具名参数** |
| **缺点** | **无法仅通过查看函数定义就判断出函数所期望的输入**——你必须阅读函数体的代码 |

**参数解构**：使用**对象或数组解构的模式替代具名参数**。

```js
function setCookie(name, value, { secure, path, domain, expires }) {
    // ...
}
setCookie("type", "js", { secure: true, expires: 60000 });
```

| 收益 | 说明 |
|---|---|
| 必需 vs 可选 | 对使用者来说，**解构参数之外的参数明显是必需的**；**可选项目存在于额外的参数组中，这同样非常明确** |
| 参数内容 | **若使用了第三个参数，其中应当包含什么值也极其明确** |
| 未传值时 | **解构参数在没有传递值的情况下类似于常规参数，它们会被设为 `undefined`** |

#### 5.6 解构的参数是必需的

> [!warning] 易错点（参数解构的怪异点）
> **默认情况下，调用函数时未给参数解构传值会抛出错误。**
> ```js
> setCookie("type", "js");   // 出错！
> ```
> **原因**：第三个参数缺失 → 等于 `undefined` → 出错。
> 因为**参数解构实际上只是解构声明的简写**，JS 引擎实际上是这么做的：
> ```js
> function setCookie(name, value, options) {
>     let { secure, path, domain, expires } = options;   // options 为 undefined → 抛错
> }
> ```
> **既然在赋值右侧的值为 `null` 或 `undefined` 时解构会抛出错误，那么未传递第三个参数就同样会出错。**

**若要求该参数是可选的**：给解构的参数**提供默认值**。

```js
function setCookie(name, value, { secure, path, domain, expires } = {}) {
    // ...
}
setCookie("type", "js");   // 不再出错
```

> [!note] 效果
> **给解构的参数提供默认值（此处是空对象），意味着若未传递第三个参数，则 `secure`、`path`、`domain` 与 `expires` 的值全都会是 `undefined`，此时不会有错误被抛出。**
> 若你让解构的参数作为**必选**参数，那么默认的抛错行为并不会令人困扰。

##### 5.6.1 参数解构的默认值

**可以为参数解构提供"可解构的默认值"**——在其中**每个参数后面添加等号并指定默认值**：

```js
const setCookieDefaults = {
    secure: false,
    path: "/",
    domain: "example.com",
    expires: new Date(Date.now() + 360000000)
};

function setCookie(name, value,
    {
        secure = setCookieDefaults.secure,
        path = setCookieDefaults.path,
        domain = setCookieDefaults.domain,
        expires = setCookieDefaults.expires
    } = setCookieDefaults
) {
    // ...
}
```

> [!note] 收益与代价
> **参数解构给每个属性都提供了默认值，所以你可以避免检查指定属性是否已被传入**（以便在未传入时使用正确的值）。
> **整个解构的参数同样有一个默认值（一个空对象），令该参数成为可选参数。**
> 这么做**使得函数声明看起来比平时要复杂一些，但却是为确保每个参数都有可用的值而付出的微小代价**。

> [!question] 自测
> 1. 对象解构赋值为什么必须用圆括号包起来？数组解构为什么不用？
> 2. 解构赋值表达式自身的"值"是什么？
> 3. 解构默认值在什么条件下生效？`null` 会触发默认值吗？
> 4. `let { type: localType } = node` 里冒号两侧分别表示什么？
> 5. 如何用一行代码互换两个变量？如何克隆数组？
> 6. `function f(a, {b, c}) {}` 在只传 `a` 时会怎样？怎么让它变成可选？

---

### 第6章 符号与符号属性

> [!tip] 本章定位
> ES6 引入的**第七种基本类型**：**Symbol**（符号）。
> 主线：**创建 → 使用 → 共享（全局注册表）→ 转换 → 检索 → 知名符号（well-known symbols）暴露内部方法**。
> 必背：**`Symbol()` 每次都返回唯一值、`Symbol.for()` 走全局注册表、`typeof` 返回 `"symbol"`、符号属性不出现在 `for-in` / `Object.keys()` 中（`Object.getOwnPropertySymbols()` 才能拿到）、符号不能转字符串/数值但逻辑运算视为 `true`**。

> [!abstract] 设计动因
> 在 JS 已有的基本类型（字符串、数值、布尔、`null`、`undefined`）之外，ES6 引入符号。
> **符号起初被设计用于创建对象私有成员**——这也是 JS 开发者期待已久的特性。
> **在符号诞生之前，将字符串作为属性名称导致属性可以被轻易访问，无论命名规则如何**；而**"私有名称"意味着开发者可以创建非字符串类型的属性名称**，由此**可以防止使用常规手段来探查这些名称**。

#### 6.1 创建符号值

| 要点 | 说明 |
|---|---|
| 字面量 | **符号没有字面量形式**——这在 JS 的基本类型中是**独一无二**的，有别于布尔的 `true` 或数值的 `42` |
| 创建方式 | 使用**全局 `Symbol` 函数**创建一个符号值 |
| **不是构造器** | **符号值是基本类型的值，因此调用 `new Symbol()` 将会抛出错误** |

```js
let firstName = Symbol();
let person = {};
person[firstName] = "Nicholas";
console.log(person[firstName]);   // "Nicholas"
```

> [!note] 建议
> **为符号变量适当命名是个好主意**，这样你就可以很容易地说明它的含义；**每次访问该属性都要使用这个符号值**。
> 通过 `new Object(yourSymbol)` 可以创建一个符号实例，但**尚不清楚这能有什么作用**（原文原话）。

**描述信息**：`Symbol` 函数**还可以接受一个额外的参数用于描述符号值**。

```js
let firstName = Symbol("first name");
let person = {};
person[firstName] = "Nicholas";
console.log("first name" in person);   // false —— 描述不能用于访问属性
console.log(person[firstName]);        // "Nicholas"
console.log(firstName);                // "Symbol(first name)" —— 调试用
```

| 要点 | 说明 |
|---|---|
| 用途 | **描述并不能用来访问对应属性，但它能用于调试** |
| 存储 | 描述信息被存储在**内部属性 `[[Description]]`** 中 |
| 读取时机 | 当符号的 **`toString()`** 方法被**显式或隐式调用**时，该属性都会被读取（上例中 `console.log()` 隐式调用了 `toString()`） |
| 直接访问 | **没有任何办法可以从代码中直接访问 `[[Description]]` 属性** |
| 建议 | **始终应给符号提供描述信息**，以便更好地阅读代码或进行调试 |

**识别符号值**：由于符号是**基本类型的值**，可以使用 `typeof` 判断；**ES6 扩充了 `typeof`，使其在作用于符号值时返回 `"symbol"`**。

```js
let symbol = Symbol("test symbol");
console.log(typeof symbol);   // "symbol"
```

> [!note] Symbol 是唯一的
> **每个 `Symbol()` 调用返回的值都是唯一的**——这是符号能当"私有名称"的根基（即使描述相同，`Symbol("a") !== Symbol("a")`）。

#### 6.2 使用符号值

**可以在任意能使用"需计算属性名"的场合使用符号**：

1. **方括号用法**（`person[firstName]`）
2. **对象的"需计算字面量属性名"**
3. **`Object.defineProperty()` 或 `Object.defineProperties()` 调用**

```js
let firstName = Symbol("first name");

// 需计算字面量属性名
let person = {
    [firstName]: "Nicholas"
};

// defineProperty
Object.defineProperty(person, firstName, { writable: false });

let desc = Object.getOwnPropertyDescriptor(person, firstName);
console.log(desc.enumerable);   // true —— 可枚举
console.log(desc.value);        // "Nicholas"
```

> [!warning] 易错点：可枚举但遍历不到
> 该属性用 `getOwnPropertyDescriptor` 查看时显示为**可枚举（`enumerable: true`）**，但**无法用 `for-in` 循环遍历，也不会显示在 `Object.keys()` 的结果中**。

#### 6.3 共享符号值

**问题**：你或许想**在不同的代码段中使用相同的符号值**（例如在两个不同的对象类型中使用同一个符号属性来表示唯一标识符）——**跨越文件或代码来追踪符号值是很困难并且易错的**。
**解决**：ES6 提供了**"全局符号注册表"**供你在任意时间点进行访问。

**`Symbol.for()`**：仅接受**单个字符串类型的参数**，作为目标符号值的**标识符**，同时**此参数也会成为该符号的描述信息**。

```js
let uid = Symbol.for("uid");
let object = {
    [uid]: "12345"
};
console.log(object[uid]);       // "12345"
console.log(uid);               // "Symbol(uid)"

let uid2 = Symbol.for("uid");
console.log(uid === uid2);      // true —— 同一个键值返回同一个符号
console.log(object[uid2]);      // "12345"
console.log(uid2);              // "Symbol(uid)"
```

| 步骤 | `Symbol.for()` 的行为 |
|---|---|
| ① | **首先搜索全局符号注册表**，看是否存在一个键值为 `"uid"` 的符号值 |
| ② | 若**存在** → **返回这个已存在的符号值** |
| ③ | 若**不存在** → **创建一个新的符号值，并使用该键值将其记录到全局符号注册表中，然后返回这个新的符号值** |

**`Symbol.keyFor()`**：在全局符号注册表中**根据符号值检索出对应的键值**。

```js
let uid  = Symbol.for("uid");
let uid2 = Symbol.for("uid");
let uid3 = Symbol("uid");        // 用 Symbol() 创建 → 不在注册表中

console.log(Symbol.keyFor(uid));   // "uid"
console.log(Symbol.keyFor(uid2));  // "uid"
console.log(Symbol.keyFor(uid3));  // undefined
```

> [!warning] 易错点
> **符号值 `uid3`（用 `Symbol()` 创建）在全局符号注册表中并不存在，因此没有关联的键值，`Symbol.keyFor()` 只会返回 `undefined`。**
> 即：**`Symbol()` 创建的符号永远查不到 key，`Symbol.for()` 创建的才能。**

#### 6.4 符号值的转换

> [!note] 总原则
> **符号类型在进行转换时非常不灵活**，因为**其他类型缺乏与符号值的合理等价**——**尤其是符号值无法被转换为字符串值或数值**。
> 因此**将符号作为属性所达成的效果，是其他类型所无法替代的**。

| 操作 | 结果 |
|---|---|
| `console.log(sym)` / `String(sym)` | **正常**——自动（或显式）调用了符号的 `String()` 方法来产生输出 |
| `sym + ""`（拼接） | **引发错误**——拼接要求先把它转为字符串，从而阻止了转换行为 |
| `sym / 1` 等数学运算 | **引发错误**——**无论对符号使用哪种数学运算符都会导致错误** |
| 逻辑运算符 | **不会报错**——**符号值在逻辑运算中会被认为等价于 `true`（就像 JS 中其他的非空值那样）** |

```js
let uid = Symbol.for("uid");
console.log(String(uid));      // "Symbol(uid)" —— String() 调用了 uid.toString()
let desc = uid + "";           // TypeError！
let sum = uid / 1;             // TypeError！
if (uid) { /* 不会报错，符号被视为 true */ }
```

#### 6.5 检索符号属性

| 方法 | 能返回什么 | 是否返回符号属性 |
|---|---|---|
| `Object.keys()` | **所有的可枚举属性名称** | **否** |
| `Object.getOwnPropertyNames()` | **所有属性名称而无视其是否可枚举** | **否** |
| **`Object.getOwnPropertySymbols()`**（ES6 新增） | 对象**自有属性名中的符号值** | **是** |

> [!note] 设计理由
> 前两者**都不能返回符号类型的属性，以保持它们在 ES5 中的功能不发生变化**——所以 ES6 新增了 `Object.getOwnPropertySymbols()`，**返回一个数组，包含了对象自有属性名中的符号值**。

```js
let uid = Symbol.for("uid");
let object = {
    [uid]: "12345"
};
let symbols = Object.getOwnPropertySymbols(object);
console.log(symbols.length);          // 1
console.log(symbols[0]);              // Symbol(uid)
console.log(object[symbols[0]]);      // "12345"
```

#### 6.6 使用知名符号暴露内部方法

> [!abstract] 设计思想
> **ES5 的中心主题之一是披露并定义了一些"魔术般的成分"**（当时开发者无法自行模拟）；**ES6 延续了这些工作，对原先属于语言内部逻辑的部分进行了进一步的暴露，允许使用符号类型的原型属性来定义某些对象的基础行为**。
> **ES6 定义了"知名符号"（well-known symbols）来代表 JS 中一些公共行为，而这些行为此前被认为只能是内部操作。每一个知名符号都对应全局 `Symbol` 对象的一个属性。**

> [!warning] 语料缺失 + 原文过时表述（如实标注）
> 1. 原文在此处写道"这些知名符号是："后**列出了一张清单，该清单在语料抽取中丢失**。
> 2. 原文举例 **`Symbol.create`**——这是**早期 ES6 草案中的名称，后被移除/更名为 `Symbol.species`**，属**过时表述**，笔记不替它圆过去。
>
> 为便于复习，下面按 ES6 规范补充完整清单（**标注为语料外补充**）：
> `Symbol.hasInstance`、`Symbol.isConcatSpreadable`、`Symbol.iterator`、`Symbol.match`、`Symbol.replace`、`Symbol.search`、`Symbol.species`、`Symbol.split`、`Symbol.toPrimitive`、`Symbol.toStringTag`、`Symbol.unscopables`（后续版本又增加了 `Symbol.asyncIterator`）。

##### 6.6.1 Symbol.hasInstance 属性

| 要点 | 说明 |
|---|---|
| 谁拥有 | **每个函数都具有一个 `Symbol.hasInstance` 方法**，用于判断指定对象是否为本函数的一个实例 |
| 定义位置 | **定义在 `Function.prototype` 上**，因此**所有函数都继承了面对 `instanceof` 运算符时的默认行为** |
| 属性特性 | **`Symbol.hasInstance` 属性自身是不可写入、不可配置、不可枚举的**，从而**保证它不会被错误地重写** |
| 参数 | **只接受单个参数，即需要检测的值** |
| 返回 | 如果该值是本函数的一个实例，**返回 `true`** |

```js
// instanceof 的本质
obj instanceof Array;
// 等价于（ES6 从本质上将 instanceof 重定义为下面这个方法调用的简写语法）：
Array[Symbol.hasInstance](obj);
```

```js
// 自定义：让任意对象都不会被判断为 MyObject 的实例
function MyObject() { }
Object.defineProperty(MyObject, Symbol.hasInstance, {
    value: function(v) {
        return false;
    }
});
let obj = new MyObject();
console.log(obj instanceof MyObject);   // false —— 即使确实是实例
```

> [!note] 核心结论
> **ES6 从本质上将 `instanceof` 运算符重定义为上述方法调用的简写语法**——使用 `instanceof` 便会触发一次方法调用，**实际上允许你改变该运算符的工作**。

> [!warning] 易错点
> **要重写一个不可写入的属性，你必须像上例一样使用 `Object.defineProperty()`**（直接赋值无效）。
> 你可以**重写所有内置函数（例如 `Date` 或 `Error`）的 `Symbol.hasInstance` 属性，但并不建议这么做**——**这会让代码变得难以预测而又混乱**。**最好仅在必要时对你自己的函数重写 `Symbol.hasInstance`。**

##### 6.6.2 Symbol.isConcatSpreadable

**背景**：JS 在数组上设计了 `concat()` 方法用于将两个数组连接到一起；**`concat()` 也可以接受非数组参数**，此时这些参数**只是简单地被添加到数组末尾**。

```js
let colors1 = ["red", "green"];
let colors2 = colors1.concat(["blue", "black"]);
console.log(colors2);   // ["red","green","blue","black"]

let colors3 = colors1.concat("brown");
console.log(colors3);   // ["red","green","brown"] —— 非数组参数被整体追加
```

| 要点 | 说明 |
|---|---|
| 类型 | **布尔类型的属性** |
| 含义 | 表示目标对象**拥有 `length` 属性与数值类型的键**，并且**数值类型键所对应的属性值在参与 `concat()` 调用时需要被分离为个体** |
| 默认存在性 | **与其他知名符号不同，默认情况下并不会作为任意常规对象的属性**；**它只出现在特定类型的对象上**，用来标示该对象在作为 `concat()` 参数时应如何工作，从而**有效改变该对象的默认行为** |

```js
let collection = {
    0: "Hello",
    1: "world",
    length: 2,
    [Symbol.isConcatSpreadable]: true
};
let messages = ["hi"].concat(collection);
console.log(messages.length);   // 3
console.log(messages);          // ["hi", "Hello", "world"]
```

> [!note] 解析
> `collection` 的特征类似于数组（**拥有 `length` 属性以及两个数值类型的键**），且 `Symbol.isConcatSpreadable` 被设为 `true`，用于指示**该对象在被添加到数组时应该使用分离的属性值**；于是 `"Hello"` 与 `"world"` 被分离为独立的项，跟在 `"hi"` 之后。

> [!tip] 反向用法
> **你也可以将数组的子类的 `Symbol.isConcatSpreadable` 属性值设为 `false`，用于在 `concat()` 调用时避免项目被分离。**

##### 6.6.3 Symbol.match、Symbol.replace、Symbol.search 与 Symbol.split

**背景**：在 JS 中**字符串与正则表达式有着密切的联系**，尤其是字符串有几个**可以接受正则表达式作为参数的方法**（`match()`、`replace()`、`search()`、`split()`）。

| 版本 | 情况 |
|---|---|
| ES6 之前 | 这些与正则交互的方法，**其实现细节对开发者隐藏**，使得开发者**无法将自定义对象模拟成正则表达式**（并把它们传给字符串的这些方法） |
| **ES6** | **定义了 4 个符号以及对应的方法，将原生行为外包到内置的 `RegExp` 对象上** |

**含义**：这 4 个符号表示**可以将正则表达式作为字符串对应方法的第一个参数传入**；**在对象上定义这些属性，允许你创建能够进行模式匹配的对象，而无需使用正则表达式**，并且**允许在任何需要正则表达式的方法中使用该对象**。

```js
// 用法骨架（示意）
let obj = {
    [Symbol.match](value) { /* ... */ },
    [Symbol.replace](value, replacement) { /* ... */ },
    [Symbol.search](value) { /* ... */ },
    [Symbol.split](value) { /* ... */ }
};
"some string".match(obj);        // 调用 obj[Symbol.match]("some string")
```

> [!warning] 语料截断
> 原文在此处写道"**这里有一个例子，展示了这些符号的用法：**"之后，**语料的本章内容即告结束**——该示例（通常是一个自定义 `RegExp` 替代品对象）**在语料中缺失，笔记不予伪造**。

> [!question] 自测
> 1. `Symbol()` 能加 `new` 吗？为什么？
> 2. 符号的描述信息存在哪里？能否用描述字符串访问属性？
> 3. `Symbol.for("uid")` 与 `Symbol("uid")` 有何区别？`Symbol.keyFor()` 对二者分别返回什么？
> 4. 符号能拼接字符串吗？能做数学运算吗？逻辑运算呢？
> 5. 想拿到对象的符号属性该用什么方法？`Object.keys()` 行吗？
> 6. `obj instanceof Array` 在 ES6 中本质上是什么调用？为什么重写要用 `Object.defineProperty()`？

---

### 第7章 Set与Map

> [!tip] 本章定位
> 四种集合类型：**Set（无重复值有序列表）→ Weak Set → Map（键值对有序列表）→ Weak Map**。
> 必背：**Set/Map 内部比较用 `Object.is()`（唯一例外：`+0` 与 `-0` 在 Set 中被认为相等）；Weak 版本只存对象、不可迭代、无 `size`、无 `forEach`、无 `clear`（WeakMap）；Weak Map 的键是弱引用而值不是**。

> [!abstract] 为什么要有 Set / Map
> - 数组在 JS 中的使用与其他语言一样，但**缺少更多类型的集合**导致数组经常被当作队列与栈使用；**数组只使用数值型索引**，若需要非数值型索引，开发者便会使用非数组对象 → 引出 **Set 与 Map**。
> - **Set 是不包含重复值的列表**——一般**不会像对待数组那样访问 Set 中的某个项**，更常见的是**只在 Set 中检查某个值是否存在**。
> - **Map 则是键与相对应值的集合**——每个项存储两块数据，**通过指定所需读取的键即可检索对应的值**；**Map 常被用作缓存**，存储数据以便此后快速检索。
> - **由于 Set 与 Map 并不正式存在于 ES5 中，开发者就只能使用非数组的对象**——ES6 添加了 Set 与 Map。

#### 7.1 ES5 中的 Set 与 Map

**用对象属性模拟 Set**：

```js
var set = Object.create(null);
set.foo = true;

// 检查存在性
if (set.foo) {
    // do something
}
```

| 要点 | 说明 |
|---|---|
| 为什么用 `Object.create(null)` | **`set` 变量是一个原型为 `null` 的对象，确保在此对象上没有继承属性** |
| 值的约定 | 当一个属性被添加到 `set` 对象时，**它的值也被设为 `true`**，因此条件判断语句（如 `if`）就能简单判断该值是否存在 |
| 流行度 | **使用对象的属性作为需要检查的唯一值在 ES5 中是很常用的方法** |

**用对象属性模拟 Map**：

```js
var map = Object.create(null);
map.foo = "bar";      // 把字符串值 "bar" 存储在 foo 键上
var value = map.foo;
console.log(value);   // "bar"
```

> [!note] 与 Set 的区别
> **使用对象模拟 Set 与模拟 Map 之间唯一真正的区别是所存储的值**——**Map 多数被用来提取数据，而不是仅检查键的存在性**。

#### 7.2 变通方法的问题

> [!abstract] 核心
> 尽管**简单情况下**把对象当 Set / Map 用是可行的，**一旦接触到对象属性的局限性，此方式就会遇到更多麻烦**。

| 问题 | 说明与例子 |
|---|---|
| **① 键只能是字符串** | **对象属性的类型必须为字符串，你必须保证任意两个键不能被转换为相同的字符串**。例：`map[5] = "foo"` → 数值键在内部被转换为字符串，**`map["5"]` 与 `map[5]` 实际上引用了同一个属性**；当你想让数值与字符串都作为键时会出问题 |
| **② 对象作键会撞车** | `map[key1]` 与 `map[key2]` 引用同一个值——**对象默认的字符串表达形式是 `"[object Object]"`，`key1` 与 `key2` 被转换为同一个字符串**。**这种行为导致的错误不太显眼**，因为貌似合乎逻辑的假设是"不同对象就应当是不同的键" |
| **③ 假值歧义** | 在需要布尔值的位置（如 `if` 语句内），**任何假值都会被自动转换为 `false`**。例：`if (map.count)` 是想检查**属性存在性**还是**非零值**？**若 `map.count` 为 0 或该属性不存在，`if` 内的代码都不会执行** |
| **④ `in` 运算符的陷阱** | `in` 运算符**若属性存在于对象中就返回 `true`，而无须读取属性值**，但**`in` 会搜索对象的原型**，这使得它**只有在处理原型为 `null` 的对象时才是安全的**。即使原型没问题，**许多开发者仍然错误地使用与上例类似的代码，而不使用 `in` 运算符** |

> [!note] 结论
> **在大型应用中，这类问题都是难以确认、难以调试的——这也是 ES6 新增 Set 与 Map 类型的首要原因。**
> 将对象转换为默认的字符串表现形式，**使得对象很难被当作 Map 的键来使用**（**此问题同样存在于将对象作为 Set 来使用的尝试上**）。

#### 7.3 ES6 的 Set

**定义**：**Set 是一种无重复值的有序列表**；**允许对它包含的数据进行快速访问**，从而**增加了一个追踪离散值的更有效方式**。

##### 7.3.1 创建 Set 并添加项目

```js
let set = new Set();
set.add(5);
set.add("5");
console.log(set.size);   // 2 —— 数值 5 与字符串 "5" 是两个独立项
```

| 要点 | 说明 |
|---|---|
| 创建 | `new Set()` |
| 添加 | `add()` 方法 |
| 数量 | `size` 属性 |
| **无强制类型转换** | **Set 不会使用强制类型转换来判断值是否重复**——可以同时包含 `5` 与 `"5"` |
| **比较算法** | **内部比较使用了第 4 章的 `Object.is()` 方法来判断两个值是否相等** |
| **`Object.is()` 的例外** | **唯一的例外是 `+0` 与 `-0` 在 Set 中被判断为是相等的** |
| 对象作成员 | **可以向 Set 添加多个对象，它们不会被合并为同一项**（`key1` 与 `key2` 不会被转换为字符串 → 是两个不同的项；若被转换，都会等于 `"[object Object]"`） |

```js
let set = new Set();
let key1 = {}, key2 = {};
set.add(key1);
set.add(key2);
console.log(set.size);   // 2

// 重复 add 相同值：第一次之后的调用会被忽略
set.add(5);
set.add(5);
console.log(set.size);   // 1

// 用数组初始化（构造器确保去重）
let set2 = new Set([1, 2, 3, 3, 4, 5, 5]);
console.log(set2.size);  // 5

// has() 检查存在性
console.log(set2.has(5));   // true
console.log(set2.has(6));   // false
```

> [!note] 构造器的参数
> **Set 构造器实际上可以接收任意可迭代对象作为参数**——能用数组是因为**数组默认就是可迭代的**，**Set 与 Map 也是一样**；**Set 构造器会使用迭代器来提取参数中的值**（详见第 8 章 **迭代器**）。

##### 7.3.2 移除值

| 方法 | 作用 |
|---|---|
| `delete(value)` | **移除单个值** |
| `clear()` | **将所有值从 Set 中移除** |

```js
let set = new Set([1, 2, 3, 4, 5]);
set.delete(5);
console.log(set.has(5));   // false
console.log(set.size);     // 4
set.clear();
console.log(set.size);     // 0
```

##### 7.3.3 Set 上的 forEach() 方法

**回调接受三个参数**：

1. **Set 中下个位置的值**；
2. **与第一个参数相同的值**；
3. **目标 Set 自身**。

```js
let set = new Set([1, 2]);
set.forEach(function(value, key, ownerSet) {
    console.log(key === value);       // true —— key 与 value 总是相同
    console.log(ownerSet === set);    // true —— ownerSet 始终等于 set
});
```

> [!warning] 易错点：为什么 Set 的 forEach 前两个参数相同？
> 这看起来像是错误，**但这种行为却有个正当理由**：
> - 具有 `forEach()` 的其他对象（**数组与 Map**）都会给回调传递三个参数，**前两个分别是下个位置的值与键**（数组的键是数值索引）；
> - **然而 Set 却没有键**。标准制定者本可以让 Set 版回调只接受两个参数，**但这会让它不同于另外两个版本**；
> - 于是他们**将 Set 中的每一项同时认定为键与值**，**为了让 Set 的 `forEach()` 与数组及 Map 的保持一致，回调的前两个参数就始终相同了**。

**`this` 的处理**：与数组相同，若想在回调中使用 `this`，**可以给 `forEach()` 传入一个 `this` 值作为第二个参数**；也可以用箭头函数（无须传第二个参数）。

```js
let processor = {
    output(value) { console.log(value); },
    process(dataSet) {
        // 方式一：传 this 作为第二个参数
        dataSet.forEach(function(value) {
            this.output(value);
        }, this);

        // 方式二：箭头函数（读取包含它的 process() 函数的 this 值）
        dataSet.forEach(value => this.output(value));
    }
};
```

> [!note] 要点
> 上例回调**仅使用了第一个参数 `value`，其余参数被省略**；箭头函数版本**能正确地将 `this.output()` 解析为调用 `processor.output()`**。
> **除了参数特点的差异外，在 Set 上使用 `forEach()` 与在数组上基本相同。**

##### 7.3.4 将 Set 转换为数组

| 方向 | 做法 |
|---|---|
| 数组 → Set | **把数组传递给 Set 构造器** |
| **Set → 数组** | **使用扩展运算符（`...`）**——它能将数组中的项分割开并作为函数的分离参数 |

```js
let set = new Set([1, 2, 3, 3, 4]);
let array = [...set];
console.log(array);   // [1, 2, 3, 4]
```

> [!tip] 经典去重用法
> **当已经存在一个数组，而你想用它创建一个无重复值的新数组时**：
> ```js
> function eliminateDuplicates(items) {
>     return [...new Set(items)];
> }
> let numbers = [1, 2, 3, 3, 3, 4, 5];
> let noDuplicates = eliminateDuplicates(numbers);
> console.log(noDuplicates);   // [1, 2, 3, 4, 5]
> ```

##### 7.3.5 Weak Set

**为什么叫 "Strong Set"**：由于 Set 类型**存储对象引用的方式**，它也可以被称为 **Strong Set**。对象存储在 Set 实例中时，**实际上相当于把对象存储在变量中**——**只要对于 Set 实例的引用仍然存在，所存储的对象就无法被垃圾回收机制回收，从而无法释放内存**。

```js
let set = new Set();
let key = {};
set.add(key);
console.log(set.size);   // 1

// 清除对 key 的一个引用，但 Set 内部还留有另一个引用
key = null;
console.log(set.size);   // 1 —— 依然无法被回收

// 仍然可以取回原对象
key = [...set][0];
```

> [!note] 何时需要"弱"引用
> 有时，**当其他引用消失之后若 Set 内部的引用也能消失，那就更好**。
> **典型场景（内存泄漏）**：JS 代码在网页中运行，你想保持与 DOM 元素的联系，**在该元素可能被其他脚本移除的情况下，你不希望自己的代码保留对该 DOM 元素的最后一个引用**——这种情况被称为**内存泄漏**。

**Weak Set 的定义**：ES6 包含的 **Weak Set** **只允许存储对象弱引用，而不能存储基本类型的值**；**对象的弱引用在它自己成为该对象的唯一引用时，不会阻止垃圾回收**。

###### 7.3.5.1 创建 Weak Set

**Weak Set 使用 `WeakSet` 构造器来创建，并包含 `add()`、`has()` 与 `delete()` 方法**。

```js
let set = new WeakSet();
let key = {};
set.add(key);
console.log(set.has(key));    // true
set.delete(key);
console.log(set.has(key));    // false

// 也可以用可迭代对象初始化
let key1 = {}, key2 = {};
let set2 = new WeakSet([key1, key2]);
```

> [!warning] 易错点
> **若数组中包含了非对象的值，就会抛出错误，因为 `WeakSet` 构造器不接受基本类型的值。**
> 使用 Weak Set 很像使用正规的 Set：**可以添加、移除或检查引用，也可以给构造器传入可迭代对象来初始化**。

###### 7.3.5.2 Set 类型之间的关键差异

**最大区别是对象的弱引用**：

```js
let set = new WeakSet();
let key = {};
set.add(key);
key = null;      // 此后 Weak Set 中的 key 引用就不能再访问了
```

> [!warning] 易错点：无法验证
> **核实这一点是不可能的**——因为需要**把对于该对象的一个引用传递给 `has()` 方法**（而只要存在其他引用，Weak Set 内部的弱引用就不会消失）。**这会使得难以对 Weak Set 的引用特征进行测试，但 JS 引擎已经正确地将引用移除了，这一点你可以信任。**

| Weak Set 缺失的能力（与正规 Set 对比） | 说明 |
|---|---|
| **不可迭代** | **不能被用在 `for-of` 循环中** |
| **无迭代器** | **无法暴露出任何迭代器（例如 `keys()` 与 `values()` 方法）**，因此**没有任何编程手段可用于判断 Weak Set 的内容** |
| **无 `forEach()`** | — |
| **无 `size` 属性** | — |

> [!note] 结论
> **Weak Set 看起来功能有限，而这对于正确管理内存而言是必要的。**
> **一般来说，若只想追踪对象的引用，应当使用 Weak Set 而不是正规 Set。**

#### 7.4 ES6 的 Map

| 要点 | 说明 |
|---|---|
| 定义 | **键值对的有序列表**，**键和值都可以是任意类型** |
| **键的比较** | **使用的是 `Object.is()`**，因此**能将 `5` 与 `"5"` 同时作为键（类型不同）** |
| 对比 ES5 变通法 | 与用对象属性作为键**截然不同**——**对象的属性会被强制转换为字符串** |
| 添加 | `set(key, value)` |
| 读取 | `get(key)` |
| **对象作键** | **可以将对象作为键**——这是从前用对象属性创建 Map 的变通方法**所无法做到的** |

```js
let map = new Map();
map.set("name", "Nicholas");
map.set("age", 25);
console.log(map.get("name"));   // "Nicholas"

let key1 = {}, key2 = {};
map.set(key1, 5);
map.set(key2, 42);
console.log(map.get(key1));   // 5
console.log(map.get(key2));   // 42
```

> [!note] 对象作键的价值
> 由于这些键**不会被强制转换成其他形式，每个对象就都被认为是唯一的**——**这允许你给对象关联额外数据，而无须修改对象自身**。

##### 7.4.1 Map 的方法

**以下三个方法在 Map 与 Set 上都存在**（语料在"以下三个方法在 Map 与 Set 上都存在"后未逐条列出，按上下文为 `has()`、`delete()`、`clear()`——**标注为语料未明示、按上下文补全**）：

| 方法 | 作用 |
|---|---|
| `has(key)` | 判断指定键是否存在 |
| `delete(key)` | 移除指定键及其值 |
| `clear()` | 移除所有键值对 |

##### 7.4.2 Map 的初始化

**能将数组传递给 Map 构造器**；**该数组中的每一项也必须是数组**：**内部数组的首个项作为键，第二项为对应值**，**整个 Map 就被这些"双项数组"填充**。

```js
let map = new Map([["name", "Nicholas"], ["age", 25]]);
console.log(map.has("name"));    // true
console.log(map.get("name"));    // "Nicholas"
console.log(map.has("age"));     // true
console.log(map.get("age"));     // 25
console.log(map.size);           // 2
```

> [!note] 为什么是"数组的数组"
> **虽然由数组构成的数组看起来有点奇怪，这对于准确表示键来说却是必要的**——**因为键允许是任意数据类型，将键存储在数组中，是确保它们在被添加到 Map 之前不会被强制转换为其他类型的唯一方法**。

##### 7.4.3 Map 上的 forEach 方法

**回调接受三个参数**：

1. **Map 中下个位置的值**；
2. **该值所对应的键**；
3. **目标 Map 自身**。

```js
let map = new Map([["name", "Nicholas"], ["age", 25]]);
map.forEach(function(value, key, ownerMap) {
    console.log(key + " " + value);       // "name Nicholas" / "age 25"
    console.log(ownerMap === map);        // true —— ownerMap 与 map 相等
});
```

> [!warning] 易错点：遍历顺序
> **传递给 `forEach()` 的回调接收了每个键值对，按照"键值对被添加到 Map 中的顺序"**。
> **这种行为与在数组上调用 `forEach()` 有所不同**——**数组版回调会按数值索引的顺序接收到每一个项**。

#### 7.5 Weak Map

| 要点 | 说明 |
|---|---|
| 键的类型 | **所有的键都必须是对象**（**尝试使用非对象的键会抛出错误**） |
| 引用性质 | **这些对象都是弱引用，不会干扰垃圾回收** |
| 移除时机 | **当 Weak Map 中的键在 Weak Map 之外不存在引用时，该键值对会被移除** |

**最佳用武之地：在浏览器中创建一个关联到特定 DOM 元素的对象**。

```js
// 传统做法的问题
let library = {
    cache: {},                       // 内部对象缓存：DOM 元素 → 自定义对象
    // 困难：如何判断一个 DOM 元素已不复存在于网页中？
    // 若做不到，库就会继续保持对 DOM 元素的无效引用 → 内存泄漏
};
```

> [!note] 价值
> **使用 Weak Map 来追踪 DOM 元素，依然允许将自定义对象关联到每个 DOM 元素，而在此对象所关联的 DOM 元素不复存在时，它就会在 Weak Map 中被自动销毁。**

> [!warning] 易错点（必考）
> **必须注意的是，Weak Map 的键才是弱引用，而值不是。**
> **在 Weak Map 的值中存储对象会阻止垃圾回收，即使该对象的其他引用已全都被移除。**

##### 7.5.1 使用 Weak Map

**定义**：**ES6 的 `WeakMap` 类型是键值对的"无序"列表，其中键必须是非空的对象，值则允许是任意类型**；**接口与 Map 非常相似，都使用 `set()` 与 `get()`**。

```js
let map = new WeakMap();
let element = document.querySelector(".element");
map.set(element, { timesClicked: 0 });

element.addEventListener("click", function() {
    let data = map.get(element);
    data.timesClicked++;
}, false);

// 随后将此 DOM 元素从页面文档中移除、并把引用它的变量设为 null，
// 则对应的数据也会在 Weak Map 中被移除
```

> [!note] 无法确认是否为空
> **类似于 Weak Set，没有任何办法可以确认 Weak Map 是否为空，因为它没有 `size` 属性。**
> 在其他引用被移除后，**由于对键的引用不再有残留，也就无法调用 `get()` 提取对应的值**；**Weak Map 已经切断了对于该值的访问，其所占的内存在垃圾回收器运行时便会被释放**。

##### 7.5.2 Weak Map 的 initialization

**和正规 Map 一样**——可以用"双项数组"的数组来初始化（语料此处仅一句"和正规Map一样"，未给出示例代码）。

```js
let key1 = {}, key2 = {};
let map = new WeakMap([[key1, "Hello"], [key2, 42]]);
console.log(map.has(key1));   // true
console.log(map.get(key1));   // "Hello"
```

##### 7.5.3 Weak Map 的方法

**Weak Map 只有两个附加方法能用来与键值对交互**：

| 方法 | 作用 |
|---|---|
| `has(key)` | **判断指定的键是否存在于 Map 中** |
| `delete(key)` | **移除一个特定的键值对** |

> [!warning] 易错点：为什么没有 `clear()`
> **`clear()` 方法不存在**——这是因为**没必要对键进行枚举，并且枚举 Weak Map 也是不可能的**，这与 Weak Set 相同。

##### 7.5.4 对象的私有数据

**背景**：**Weak Map 的一个实际应用就是在对象实例中存储私有数据**。**在 ES6 中对象的所有属性都是公开的**，若想让数据**对于对象自身可访问、而在其他条件下不可访问**，就需要一些创造力。

**方案一：下划线约定（无效）**

```js
function Person(name) {
    this._name = name;
}
Person.prototype.getName = function() {
    return this._name;
};
```

> [!warning] 缺陷
> 下划线只是**表示私有属性的公共约定**（意图是只允许用 `getName()` 访问 `this._name`），但**毫无办法阻止任何人写入 `_name` 属性，所以它依然能够被有意或无意地改写**。

**方案二：ES5 的 IIFE + 私有数据表（几乎真正私有）**

```js
var Person = (function() {
    var privateData = {},
        privateId = 0;

    function Person(name) {
        Object.defineProperty(this, "_id", {
            value: privateId++,
            enumerable: false, configurable: false, writable: false
        });
        privateData[this._id] = { name: name };
    }

    Person.prototype.getName = function() {
        return privateData[this._id].name;
    };

    return Person;
}());
```

| 要点 | 说明 |
|---|---|
| 私有成员 | IIFE 内含两个私有属性：**`privateData`**（存储每个实例的私有信息）与 **`privateId`**（为每个实例产生唯一 ID） |
| `_id` 属性 | 构造器调用时添加**不可枚举、不可配置、不可写入**的 `_id` 属性 |
| 取值 | `getName()` 用 `this._id` 作为 `privateData` 的键来提取值 |
| 安全性 | **`privateData` 无法从 IIFE 外部访问 → 实际数据是安全的**，**尽管 `this._id` 依然是公开暴露的** |

> [!warning] 致命问题
> **`privateData` 中的数据永不会消失**——因为在对象实例被销毁时**没有任何方法可以获知**该数据，**`privateData` 对象就将永远包含多余的数据**。

**方案三：Weak Map（推荐）**

```js
let Person = (function() {
    let privateData = new WeakMap();

    function Person(name) {
        privateData.set(this, { name: name });
    }

    Person.prototype.getName = function() {
        return privateData.get(this).name;
    };

    return Person;
}());
```

| 要点 | 说明 |
|---|---|
| 为什么不再需要 ID | **由于 `Person` 对象的实例本身能被作为键来使用，于是也就无须再记录单独的 ID** |
| 存值 | 构造器被调用时，**将 `this` 作为键在 Weak Map 上建立入口**，**包含私有信息的对象成为对应的值**（其中只存放 `name` 属性） |
| 取值 | **通过将 `this` 传递给 `privateData.get()` 方法获取值对象并访问其 `name` 属性** |
| **收益** | **这种技术让私有信息能够保持私有状态，并且当与之关联的对象实例被销毁时，私有信息也会被同时销毁** |

> [!info] 关联
> 这正是第 4 章附录 A.7.4「ES6 的 private 实现 —— WeakMap 方案」的完整版——**优点：无命名冲突、外部无法访问与修改；缺点：写法比较麻烦、兼容性有点问题、有一定性能代价**。

##### 7.5.5 Weak Map 的用法与局限性

| 决策点 | 选择 |
|---|---|
| 是否只想使用**对象类型的键**？ | 若是 → **最好的选择就是 Weak Map**——**它能确保额外数据在不再可用后被销毁，从而优化内存使用并规避内存泄漏** |
| 是否需要**检测功能**（`forEach()` / `size` / `clear()`）？ | 若需要 → **正规 Map 是更好的选择**，但**一定要留意内存的使用**（**Weak Map 只为内容提供了很小的可见度**） |
| 是否想使用**非对象的键**？ | 若是 → **正规 Map 就是唯一选择** |

> [!question] 自测
> 1. ES5 用对象模拟 Set/Map 有哪几个致命问题？（键转字符串、假值歧义、`in` 查原型）
> 2. Set 内部用什么算法判重？与 `Object.is()` 有一处不同，是什么？
> 3. 为什么 Set 的 `forEach` 回调第 1、2 个参数相同？
> 4. 如何用 Set 给数组去重？
> 5. Weak Set 相比 Set 少了哪些能力？为什么必须少？
> 6. Weak Map 的键和值，哪个是弱引用？为什么没有 `clear()`？
> 7. 用 Weak Map 存私有数据相比 ES5 的 IIFE + privateData 方案，解决了什么问题？

---

### 第8章 迭代器与生成器

> [!tip] 本章定位
> 全书的枢纽章：**迭代器是协议，`for-of` / 扩展运算符 / `Symbol.iterator` 都建立在它之上；**生成器**是写迭代器的语法糖，也是 ES6 时代"用同步写法写异步"的基石（第 11 章 **Promise** 之前的主流方案）**。
> 必背：**迭代器 = 有 `next()` 且返回 `{value, done}` 的对象；可迭代对象 = 有 `Symbol.iterator`；`yield` 不能穿越函数边界；`next(x)` 的 `x` 会成为上一个 `yield` 表达式的值；首次 `next()` 的参数被忽略**。

#### 8.1 循环的问题

```js
var colors = ["red", "green", "blue"];
for (var i = 0, len = colors.length; i < len; i++) {
    console.log(colors[i]);
}
```

| 问题 | 说明 |
|---|---|
| 直观性 | 这个循环**非常直观** |
| **复杂度** | **当它被嵌套使用并要追踪多个变量时，情况就会变得非常复杂**；**额外的复杂度会引发错误** |
| **样板代码** | **`for` 循环的样板性也增加了自身出错的可能性**，因为**相似的代码会被写在多个地方** |

> [!note] 结论
> **迭代器正是用来解决此问题的。**

#### 8.2 何为迭代器？

**定义**：迭代器是**被设计专用于迭代的对象，带有特定接口**。

| 要点 | 说明 |
|---|---|
| `next()` 方法 | **所有的迭代器对象都拥有 `next()` 方法**，会返回一个**结果对象** |
| 结果对象 | 两个属性：**`value`**（对应下一个值）与 **`done`**（布尔值，**为 `true` 时表示没有更多值可供使用**） |
| 内部指针 | **迭代器持有一个指向集合位置的内部指针**，每当调用 `next()`，就返回相应的下一个值 |
| **耗尽后** | 若在最后一个值返回后再调用 `next()`，**`done` 为 `true`，`value` 是迭代器自身的返回值（return value，即用 `return` 语句明确返回的值）** |
| "返回值"的性质 | **该"返回值"不是原数据集的一部分**，却会成为相关数据的最后一个片段，**或在迭代器未提供返回值的时候使用 `undefined`**；**迭代器自身的返回值类似于函数的返回值，是向调用者返回信息的最后手段** |

**ES5 中创建迭代器**（手工实现）：

```js
function createIterator(items) {
    var i = 0;
    return {
        next: function() {
            var done = (i >= items.length);
            var value = !done ? items[i++] : undefined;
            return { done: done, value: value };
        }
    };
}
var iterator = createIterator([1, 2]);
console.log(iterator.next());   // { value: 1, done: false }
console.log(iterator.next());   // { value: 2, done: false }
console.log(iterator.next());   // { value: undefined, done: true }
```

#### 8.3 何为生成器？

**定义**：**生成器（generator）是能返回一个迭代器的函数**。
**语法**：由放在 `function` 关键字之后的**星号（`*`）**表示，并能使用新的 **`yield`** 关键字；**将星号紧跟在 `function` 关键字之后，或是在中间留出空格，都是没问题的**。

```js
function *createIterator() {
    yield 1;
    yield 2;
    yield 3;
}
let iterator = createIterator();     // 生成器能像任意其他函数那样被调用
console.log(iterator.next().value);  // 1
console.log(iterator.next().value);  // 2
console.log(iterator.next().value);  // 3
```

| 要点 | 说明 |
|---|---|
| 星号的作用 | **`createIterator()` 前面的星号让此函数变成一个生成器** |
| `yield` | **ES6 新增的关键字，指定了迭代器在被 `next()` 调用时应当按顺序返回的值** |
| **每 `yield` 后停止** | **生成器函数最有意思的方面可能就是它们会在每个 `yield` 语句后停止执行**——`yield 1` 执行后函数不再做任何操作，**直到迭代器的 `next()` 被调用，此时才继续执行 `yield 2`** |
| `yield` 可用表达式 | **`yield` 可以和值或表达式一起使用**，因此可以通过生成器给迭代器添加项目，**而不是机械化地将项目一个个列出** |
| 用途广泛 | **生成器函数是 ES6 的一个重要特性，并且因为它就是函数，就能被用于所有可用函数的位置** |

在 `for` 循环内使用 `yield`：

```js
function *createIterator(items) {
    for (let i = 0; i < items.length; i++) {
        yield items[i];     // 每当遇到 yield 循环就停止；下次 next() 再执行到 yield 处
    }
}
```

> [!warning] 易错点：`yield` 不能穿越函数边界
> **`yield` 关键字只能用在生成器内部，用于其他任意位置都是语法错误，即使在生成器内部的函数中也不行**：
> ```js
> function *createIterator(items) {
>     items.forEach(function(item) {
>         yield item;      // 语法错误！
>     });
> }
> ```
> **尽管 `yield` 严格位于 `createIterator()` 内部，此代码仍然有语法错误，因为 `yield` 无法穿越函数边界。**
> **从这点上来说，`yield` 与 `return` 非常相似**——在一个被嵌套的函数中无法将值返回给包含它的函数。

##### 8.3.1 生成器函数表达式

**在 `function` 关键字与圆括号之间使用一个星号（`*`）**即可用函数表达式创建生成器：

```js
let createIterator = function *(items) {
    for (let i = 0; i < items.length; i++) {
        yield items[i];
    }
};
```

> [!warning] 易错点
> **不能将箭头函数创建为生成器**（箭头函数没有 `*` 形式）。

##### 8.3.2 生成器对象方法

由于生成器就是函数，因此也可以被添加到对象中。

```js
// ES5 风格：函数表达式
var o = {
    createIterator: function *(items) {
        for (let i = 0; i < items.length; i++) {
            yield items[i];
        }
    }
};

// ES6 方法速记法：在方法名之前加上星号（*）
var o = {
    *createIterator(items) {
        for (let i = 0; i < items.length; i++) {
            yield items[i];
        }
    }
};
```

#### 8.4 可迭代对象与 for-of 循环

| 概念 | 定义 |
|---|---|
| **可迭代对象（iterable）** | **包含 `Symbol.iterator` 属性的对象** |
| `Symbol.iterator` | 这个**知名符号定义了为指定对象返回迭代器的函数** |
| 哪些内置对象可迭代 | **在 ES6 中，所有的集合对象（数组、`Set` 与 `Map`）以及字符串都是可迭代对象**，因此**它们都被指定了默认的迭代器** |
| 设计目的 | **可迭代对象被设计用于与 ES 新增的 `for-of` 循环配合使用** |
| 生成器与可迭代 | **生成器创建的所有迭代器都是可迭代对象，因为生成器默认就会为 `Symbol.iterator` 属性赋值** |

**`for-of` 循环的机制**：

1. **循环每次执行时调用可迭代对象的 `next()` 方法**，并将结果对象的 `value` 存储在一个变量上；
2. **循环过程持续到结果对象的 `done` 属性变成 `true` 为止**。

```js
let values = [1, 2, 3];
for (let num of values) {
    console.log(num);     // 1、2、3
}
```

> [!note] 后台流程（必背）
> 这个 `for-of` 循环**首先调用了 `values` 数组的 `Symbol.iterator` 方法，获取了一个迭代器**（**对 `Symbol.iterator` 的调用发生在 JS 引擎后台**）；接下来 `iterator.next()` 被调用，结果对象的 `value` 被读出并放入 `num` 变量。
> **`num` 变量的值开始为 1，接下来是 2，最后变成 3。当结果对象的 `done` 变成 `true`，循环就退出了，因此 `num` 绝不会被赋值为 `undefined`。**

| 建议 / 注意 | 说明 |
|---|---|
| 何时用 `for-of` | **如果只是简单地迭代数组或集合的值，使用 `for-of` 而不是 `for` 就是个好主意**——**`for-of` 一般不易出错，因为需要留意的条件更少** |
| 何时保留 `for` | **传统的 `for` 循环被保留用于处理更复杂的控制条件** |
| **错误情形** | **在不可迭代对象、`null` 或 `undefined` 上使用 `for-of` 语句，会抛出错误** |

##### 8.4.1 访问默认迭代器

```js
let values = [1, 2, 3];
let iterator = values[Symbol.iterator]();
console.log(iterator.next());   // { value: 1, done: false }
console.log(iterator.next());   // { value: 2, done: false }
console.log(iterator.next());   // { value: 3, done: false }
console.log(iterator.next());   // { value: undefined, done: true }
```

> [!note] 要点
> 此代码**获取了 `values` 数组的默认迭代器并用它迭代数组中的项——这个过程与使用 `for-of` 循环时在后台发生的过程一致**。

**检测对象是否可迭代**：既然 `Symbol.iterator` 指定了默认迭代器，就可以用它来检测。

```js
function isIterable(object) {
    return typeof object[Symbol.iterator] === "function";
}
console.log(isIterable([1, 2, 3]));      // true
console.log(isIterable("Hello"));        // true
console.log(isIterable(new Map()));      // true
console.log(isIterable(new Set()));      // true
console.log(isIterable(new WeakMap()));  // false
console.log(isIterable(new WeakSet()));  // false
```

> [!note] 原理
> **`isIterable()` 仅仅查看对象是否存在一个类型为函数的默认迭代器——`for-of` 循环在执行之前会做类似的检查。**

##### 8.4.2 创建可迭代对象

**开发者自定义对象默认情况下不是可迭代对象**，但可以**创建一个包含生成器的 `Symbol.iterator` 属性**，让它们成为可迭代对象。

```js
let collection = {
    items: [],
    *[Symbol.iterator]() {
        for (let item of this.items) {
            yield item;
        }
    }
};
collection.items.push(1);
collection.items.push(2);
collection.items.push(3);
for (let x of collection) {
    console.log(x);     // 1、2、3
}
```

| 要点 | 说明 |
|---|---|
| 定义位置 | 为 `collection` 对象定义了一个**默认的迭代器**，用 **`Symbol.iterator` 方法**创建，**此方法是一个生成器**（**注意名称之前依然有星号**） |
| 实现方式 | 该生成器使用了一个 **`for-of` 循环**来对 `this.items` 中的值进行迭代，并**使用 `yield` 返回每个值** |
| **关键** | **`collection` 对象依靠 `this.items` 的默认迭代器来工作，而非在定义的值上手动进行迭代** |

#### 8.5 内置的迭代器

> [!tip] 何时自定义
> **只有当内置的迭代器无法满足你的需要时，才有必要创建自定义迭代器**——这**最常发生在定义你自己的对象或类时**，否则**完全可以依靠内置的迭代器来完成工作**。**最常用的迭代器或许就是集合上的迭代器。**

##### 8.5.1 集合的迭代器

**ES6 具有三种集合对象类型：数组、Map 与 Set**，**这三种类型都拥有如下的迭代器**：`entries()`、`values()`、`keys()`。

###### 8.5.1.1 entries() 迭代器

**每次 `next()` 被调用时返回一个双项数组**，此数组代表集合中每个元素的**键与值**：

| 集合类型 | 第一项（键） |
|---|---|
| **数组** | **数值索引** |
| **Set** | **也是值**（因为它的值也会被视为键） |
| **Map** | **就是键** |

###### 8.5.1.2 values() 迭代器

**仅仅能返回存储在集合内的值**。

###### 8.5.1.3 keys() 迭代器

**能返回集合中的每一个键**。

| 集合类型 | `keys()` 的行为 |
|---|---|
| 数组 | **只返回数值类型的键**，**永不返回数组的其他自有属性** |
| Set | **键与值是相同的，因此它的 `keys()` 与 `values()` 返回了相同的迭代器** |
| Map | **返回了每个不重复的键** |

> [!warning] 易错点：数组 `keys()` vs `for-in`
> **对于数组对象来说，只有数值类型索引被打印了，即使你向数组添加了具名属性也依然如此。**
> **这与在数组上使用 `for-in` 循环是不同的——`for-in` 循环会迭代所有属性而不仅是数值索引。**

###### 8.5.1.4 集合类型的默认迭代器

**当 `for-of` 循环没有显式指定迭代器时，每种集合类型都有一个默认的迭代器供循环使用**：

| 集合类型 | 默认迭代器 |
|---|---|
| **数组** | **`values()`** |
| **Set** | **`values()`** |
| **Map** | **`entries()`**（**Map 返回的是可以直接传给 Map 构造器的数组格式**） |

```js
// Map 默认迭代器 + 数组解构
let map = new Map([["name", "Nicholas"], ["age", 25]]);
for (let [key, value] of map) {
    console.log(key + " = " + value);    // "name = Nicholas"、"age = 25"
}
```

> [!tip] 记忆点
> **Map 默认迭代器的行为有助于在 `for-of` 循环中使用解构**——使用这种方式，**你能轻易同时处理键与值，而无须访问一个双项数组，或是回到 Map 中去获取键或值**。
> **在 Map 上进行 `for-of` 循环时使用数组解构，能让这种循环像在处理 Set 或数组时一样有用。**

##### 8.5.2 字符串的迭代器

**背景**：**从 ES5 发布开始，JS 的字符串就慢慢变得越来越像数组**——例如 **ES5 标准化了字符串的方括号表示法**（用 `text[0]` 获取第一个字符）。

> [!warning] 易错点：方括号表示法工作在"码元"而非"字符"上
> **方括号表示法工作在码元而非字符上，因此它不能被用于正确访问双字节的字符**：
> ```js
> var message = "A𠮷B";
> for (let i = 0; i < message.length; i++) {
>     console.log(message[i]);
> }
> ```
> **由于双字节字符被当作两个分离的码元来对待，此处的输出在 A 与 B 之间就有了四个空行**（原文描述）。

**解决：字符串默认迭代器**

> [!note] 结论
> **ES6 旨在为 Unicode 提供完全支持，字符串的默认迭代器就是解决字符串迭代问题的一种尝试**——**借助字符串默认迭代器就能处理字符而不是码元**：
> ```js
> var message = "A𠮷B";
> for (let c of message) {
>     console.log(c);     // A、𠮷、B
> }
> ```
> **作用对象是字符，让本次的结果更符合预期：循环成功地打印出了这个 Unicode 字符以及其余字符。**

##### 8.5.3 NodeList 的迭代器

| 要点 | 说明 |
|---|---|
| NodeList | **文档对象模型（DOM）具有一种 `NodeList` 类型，用于表示页面文档中元素的集合** |
| 与数组的相似点 | **NodeList 对象与数组都使用了 `length` 属性来标明项的数量，并且都使用方括号表示法来访问各个项** |
| 本质差异 | **然而本质上来说，NodeList 与数组的行为是完全不同的，这会引发许多混乱** |
| **ES6 的改进** | **DOM 关于 NodeList 的规定也包含了一个默认迭代器**（**此规定在 HTML 规范而非 ES6 规范中**），**其表现方式与数组的默认迭代器一致** |
| 收益 | **可以将 NodeList 用于 `for-of` 循环，或用于其他使用对象默认迭代器的场合** |

```js
var divs = document.getElementsByTagName("div");
for (let div of divs) {
    console.log(div.id);     // 与在标准数组上使用并无二致
}
```

#### 8.6 扩展运算符与非数组的可迭代对象

```js
let set = new Set([1, 2, 3, 3, 4]);
let array = [...set];        // [1, 2, 3, 4]
```

| 要点 | 说明 |
|---|---|
| 机制 | **扩展运算符能作用于所有可迭代对象，并且会使用默认迭代器来判断需要使用哪些值**；**所有的值都从迭代器中被读取出来并插入数组，遵循迭代器返回值的顺序** |
| Map | **扩展运算符将 map 转换为一个由数组构成的数组**——**由于 Map 的默认迭代器返回的是键值对，最终的数组看起来与调用 `new Map()` 时所传入的参数一模一样** |
| 次数与位置 | **你能不限次数地在数组字面量中使用扩展运算符，而且可以在任意位置用扩展运算符将可迭代对象的多个项插入数组**——这些项在新数组中会出现在扩展运算符对应的位置 |
| 通用性 | **既然扩展运算符能用在任意可迭代对象上，它就成为了将可迭代对象转换为数组的最简单方法** |

```js
let map = new Map([["name", "Nicholas"], ["age", 25]]);
let array = [...map];        // [["name","Nicholas"], ["age",25]]

let chars = [..."A𠮷B"];      // ["A", "𠮷", "B"] —— 字符而非码元
let smallNumbers = [1, 2, 3], bigNumbers = [100, 101];
let allNumbers = [0, ...smallNumbers, ...bigNumbers];   // 多处、任意位置

let divsArray = [...document.getElementsByTagName("div")];   // NodeList → 节点数组
```

#### 8.7 迭代器高级功能

##### 8.7.1 传递参数给迭代器

**机制**：**当一个参数被传递给 `next()` 方法时，该参数就会成为生成器内部 `yield` 语句的值**。这种能力**对于更多高级功能（例如异步编程）来说是非常重要的**。

```js
function *createIterator() {
    let first = yield 1;
    let second = yield first + 2;      // 4 + 2 = 6
    yield second + 3;                  // 5 + 3 = 8
}
let iterator = createIterator();
console.log(iterator.next());    // { value: 1, done: false }
console.log(iterator.next(4));   // { value: 6, done: false }
console.log(iterator.next(5));   // { value: 8, done: false }
console.log(iterator.next());    // { value: undefined, done: true }
```

| 调用 | 发生了什么 |
|---|---|
| `next()` 首次 | **传给它的任意参数都会被忽略** |
| `next(4)` | **4 最终被赋值给了生成器函数内部的 `first` 变量**；第二个 `yield` 使用了第一个 `yield` 的结果并加上 2 → 返回 **6** |
| `next(5)` | **5 被赋给了 `second` 变量**，随后用在第三个 `yield` 中 → 返回 **8** |

> [!warning] 易错点：为什么首次 `next()` 的参数被忽略
> **由于传递给 `next()` 的参数会成为 `yield` 语句的值，而该 `yield` 语句指的是"上次生成器中断执行处的语句"；`next()` 第一次被调用时，生成器函数才刚刚开始执行，没有所谓的"上一次中断处的 `yield` 语句"可供赋值。**
> 因此在第一次调用 `next()` 时，不存在任何向其传递参数的理由。

> [!note] 赋值时机（关键）
> 在包含赋值操作的第一个 `yield` 语句中，**表达式右侧在第一次调用 `next()` 时被计算，而表达式左侧则在第二次调用 `next()` 时、并在生成器函数继续执行前被计算**。

> [!info] 建议复习原书图表：图 8-1（next() 调用与代码执行顺序示意）
> 该图用**颜色**演示代码在 `yield` 之前如何执行：**黄色 = `next()` 第一次调用及其执行的代码；水蓝色 = `next(4)` 调用及其执行的代码；紫色 = `next(5)` 调用及其执行的代码**。
> 核心结论：**棘手的部分在于——左侧代码执行之前，右侧的各个表达式是如何执行与停止的；这使得调试错综复杂的生成器要比调试正规函数更麻烦。**

> [!note] 记忆锚点
> **当一个值传递给 `next()` 方法时，`yield` 的表现就好像 `return` 一样。**

##### 8.7.2 在迭代器中抛出错误

**`throw()` 方法**：迭代器可以选择实现它，**用于指示迭代器应在恢复执行时抛出一个错误**。

| 价值 | 说明 |
|---|---|
| 异步编程 | **这是对异步编程很重要的一个能力** |
| 灵活度 | **能够既模仿返回一个值，又模仿抛出错误（也就是退出函数的两种方式）** |
| 用法 | **可以传递一个错误对象给 `throw()` 方法，当迭代器继续进行处理时应当抛出此错误** |

```js
function *createIterator() {
    let first = yield 1;
    let second = yield first + 2;      // throw() 在此行之前抛出错误
    yield second + 3;
}
let iterator = createIterator();
console.log(iterator.next());                     // { value: 1, done: false }
console.log(iterator.next(4));                    // { value: 6, done: false }
console.log(iterator.throw(new Error("Boom")));   // 从生成器内部抛出错误
```

> [!note] 执行过程
> **前两个 `yield` 表达式照常被运算，但当 `throw()` 被调用时，一个错误在 `let second` 运算之前就被抛出了。这有效停止了代码执行，类似于直接抛出错误——唯一区别是错误在何处被抛出。**

**在生成器内部用 `try-catch` 捕捉**：

```js
function *createIterator() {
    let first = yield 1;
    let second;
    try {
        second = yield first + 2;
    } catch (ex) {
        second = 6;            // 出错时赋予替代值
    }
    yield second + 3;
}
let iterator = createIterator();
console.log(iterator.next());                     // { value: 1, done: false }
console.log(iterator.next(4));                    // { value: 6, done: false }
console.log(iterator.throw(new Error("Boom")));   // { value: 9, done: false }
console.log(iterator.next());                     // { value: undefined, done: true }
```

> [!warning] 易错点：`throw()` 也返回结果对象
> 要注意一件有趣的事情：**`throw()` 方法就像 `next()` 方法一样返回了一个结果对象。**
> **由于错误在生成器内部被捕捉，代码继续执行到下一个 `yield` 处并返回了下一个值，也就是 9。**

> [!info] 建议复习原书图表：图 8-2（throw() 的每一步）
> 该图演示 `throw()` 介入时生成器内部代码的分段执行顺序；核心结论是**错误是在"上次中断处"被注入的，因此 `try-catch` 必须包裹那个 `yield` 表达式才能捕获到**。

##### 8.7.3 生成器的 Return 语句

**由于生成器是函数，你可以在它内部使用 `return` 语句**——既可以**让生成器早一点退出执行**，也可以**指定在 `next()` 最后一次调用时的返回值**。

```js
// 单纯使用 return 让生成器更早返回
function *createIterator() {
    yield 1;
    return;
    yield 2;          // 不可到达
    yield 3;          // 不可到达
}
let iterator = createIterator();
console.log(iterator.next());   // { value: 1, done: false }
console.log(iterator.next());   // { value: undefined, done: true }
```

| 要点 | 说明 |
|---|---|
| `done` | **在生成器内，`return` 表明所有的处理已完成，因此 `done` 属性会被设为 `true`** |
| `value` | **如果提供了返回值，就会被用于 `value` 字段** |
| 不可达代码 | **`return` 表明将不会再有任何值，因此剩余的 `yield` 语句就不会再执行（它们是不可到达的）** |

```js
function *createIterator() {
    yield 1;
    return 42;
}
let iterator = createIterator();
console.log(iterator.next());   // { value: 1, done: false }
console.log(iterator.next());   // { value: 42, done: true }
console.log(iterator.next());   // { value: undefined, done: true }
```

> [!warning] 易错点：返回值只出现一次
> **你在 `return` 语句中指定的任意值都只会在结果对象中出现一次，此后 `value` 字段就会被重置为 `undefined`。**

> [!note] 重要差异
> **扩展运算符与 `for-of` 循环会忽略 `return` 语句所指定的任意值**——**一旦它们看到 `done` 的值为 `true`，就会停止操作而不会读取对应的 `value` 值**。
> **不过，在生成器进行委托时，迭代器的返回值会非常有用。**

##### 8.7.4 生成器委托

**语法**：生成器可以用**星号（`*`）配合 `yield`** 这一特殊形式来委托其他的迭代器——**正如生成器的定义，星号出现在何处是不重要的，只要落在 `yield` 关键字与生成器函数名之间即可**（即 `yield*`）。

```js
function *createNumberIterator() {
    yield 1;
    yield 2;
}
function *createColorIterator() {
    yield "red";
    yield "green";
}
function *createCombinedIterator() {
    yield *createNumberIterator();
    yield *createColorIterator();
    yield true;
}
let iterator = createCombinedIterator();
console.log(iterator.next());   // { value: 1, done: false }
console.log(iterator.next());   // { value: 2, done: false }
console.log(iterator.next());   // { value: "red", done: false }
console.log(iterator.next());   // { value: "green", done: false }
console.log(iterator.next());   // { value: true, done: false }
console.log(iterator.next());   // { value: undefined, done: true }
```

| 要点 | 说明 |
|---|---|
| 外部观感 | **返回的迭代器从外部看来就是一个单一的迭代器，用于产生所有的值** |
| 调度 | **每次对 `next()` 的调用都会委托给合适的生成器**，直到被委托的两个迭代器全部清空为止，**然后最终的 `yield` 会被执行以返回 `true`** |
| **另一用途** | **生成器委托也能让你进一步使用生成器的返回值**——**这是访问这些返回值的最简单方式，并且在执行复杂任务时会非常有用**（如 `let result = yield *createNumberIterator();`） |

#### 8.8 异步任务运行

> [!abstract] 动因
> **由于生成器能让你在执行过程中有效地暂停代码操作，它就开启了与异步编程相关的许多可能性。**
> 执行异步操作的传统方式是**调用一个包含回调的函数**：
> ```js
> let fs = require("fs");
> fs.readFile("config.json", function(err, contents) {
>     if (err) throw err;
>     doSomethingWith(contents);
> });
> ```
> **当你拥有数量少而有限的任务需要完成时，这么做很有效**；然而**当你需要嵌套回调函数，或者要按顺序处理一系列的异步任务时，此方式就会非常麻烦**——**在这种场合下，生成器与 `yield` 会很有用**。

##### 8.8.1 一个简单的任务运行器

**原理**：**由于 `yield` 能停止运行，并在重新开始运行前等待 `next()` 被调用，你就可以在没有回调函数的情况下实现异步调用**。

```js
function run(taskDef) {
    // 创建迭代器，并让它在其他地方可用
    let task = taskDef();

    // 启动任务
    let result = task.next();

    // 递归函数来保持对 next() 的调用
    function step() {
        if (!result.done) {
            result = task.next();
            step();
        }
    }
    step();     // 启动处理过程
}

run(function*() {
    yield 1;
    yield 2;
    yield 3;
});
```

| 要点 | 说明 |
|---|---|
| `run()` 的参数 | **一个任务定义（即一个生成器函数）** |
| `task` 变量 | 调用生成器创建一个迭代器，存放在 `task` 上；**`task` 放在函数的外层，因此它可以被函数内的其他函数访问到**（后面的章节会发现这么做的好处） |
| 首次 `next()` | **启动了迭代器，并将结果存储下来以便稍后使用** |
| `step()` | **查看 `result.done` 是否为 `false`，如果是就在递归调用自身之前调用 `next()` 方法**；每次调用 `next()` 都会把返回的结果保存在 `result` 上（**总是被最新信息重写**） |
| 启动 | **对 `step()` 的初始调用启动了处理过程** |

##### 8.8.2 带数据的任务运行

**最简单的方式：把 `yield` 返回的值传入下一次的 `next()` 调用**——仅需传递 `result.value`。

```js
function run(taskDef) {
    let task = taskDef();
    let result = task.next();
    function step() {
        if (!result.done) {
            result = task.next(result.value);     // ← 关键改动
            step();
        }
    }
    step();
}

run(function*() {
    let value = yield 1;
    console.log(value);        // 1
    value = yield value + 3;
    console.log(value);        // 4
});
```

> [!note] 数据流
> 上例输出 **1** 与 **4**：**数值 1 由 `yield 1` 语句而来，随之 1 又被传回给了 `value` 变量；数值 4 是在 `value` 上加了 3 的结果，并将运算结果再度赋值给 `value`。**
> **现在数据在对 `yield` 的调用之间流动了起来，仅需再来个微小改动，就能支持异步调用。**

##### 8.8.3 异步任务运行器

**差异**：上个例子只是在 `yield` 之间来回传递静态数据，但**等待一个异步处理与此稍微有点差异**。
**约定**：**由于 `yield` 表达式将它们的值传递给了任务运行器，这就意味着任意函数调用都必须返回一个值，并以某种方式标明该返回值是个异步操作调用，而任务运行器应当等待此操作。**

**标明异步操作的做法：让函数返回一个"能够执行回调函数的函数"**。

```js
function fetchData() {
    return function(callback) {
        callback(null, "Hi!");
    };
}
```

| 要点 | 说明 |
|---|---|
| 约定 | **任何打算让任务运行器调用的函数，都应当返回一个能够执行回调函数的函数** |
| `fetchData()` | **所返回的函数能接受一个回调函数作为参数**；当返回的函数被调用时，**它会执行回调函数并附加一点额外数据（即 `"Hi!"` 字符串）** |
| 回调来源 | **该回调函数需要由任务运行器提供**，以确保回调能与当前的迭代器正确交互 |
| 同步 → 异步 | **虽然 `fetchData()` 是同步的，但你能延迟对回调函数的调用，从而轻易地将它改造为异步函数**（如 `setTimeout(function() { callback(null, "Hi!"); }, 50);`） |

**任务运行器：若 `result.value` 是函数就执行它，而不是仅仅传给 `next()`**。

```js
function run(taskDef) {
    let task = taskDef();
    let result = task.next();

    function step() {
        if (!result.done) {
            if (typeof result.value === "function") {
                result.value(function(err, data) {
                    if (err) {
                        result = task.throw(err);
                        return;
                    }
                    result = task.next(data);
                    step();
                });
            } else {
                result = task.next(result.value);
                step();
            }
        }
    }
    step();
}
```

| 要点 | 说明 |
|---|---|
| 判断 | **当 `result.value` 是个函数时（用 `===` 判断类型），它会被使用一个回调函数进行调用** |
| 回调约定 | **遵循 Node.js 的惯例：任何潜在错误作为第一个参数（`err`），处理结果作为第二个参数（`data`）** |
| 出错 | **若 `err` 非空，需要使用该错误对象去调用 `task.throw()`，而不是 `task.next()`，这样错误就会在恰当的位置被抛出** |
| 正常 | **若不存在错误，`data` 参数会被传入 `task.next()`，其调用结果也会被保存下来**，接下来**调用 `step()` 继续处理** |
| 非函数 | **若 `result.value` 并非函数，它就会被直接传递给 `next()` 方法** |

**在 Node.js 中读取文件的封装**：

```js
let fs = require("fs");
function readFile(filename) {
    return function(callback) {
        fs.readFile(filename, callback);      // 回调直接交给 fs.readFile()
    };
}

run(function*() {
    let contents = yield readFile("config.json");
    doSomethingWith(contents);
    console.log("Done");
});
```

> [!note] 价值
> **此例执行了异步的 `readFile()` 操作，而在主要代码中并未暴露出任何回调函数——除了 `yield` 之外，此代码看起来与同步代码并无二致。**
> **既然执行异步操作的函数都遵循了同一接口，你就可以用貌似同步的代码来书写处理逻辑。**

> [!warning] 该模式的缺点（原文明示，且是第 11 章的引子）
> **你无法完全确认一个能返回函数的函数是异步的。**
> **但现在唯一重要的是让你理解任务运行背后的原理——**Promise** 提供了更强有力的方式来调度异步任务，第 11 章会进一步介绍这个主题。**

> [!question] 自测
> 1. 迭代器与可迭代对象分别是什么？如何检测一个对象可迭代？
> 2. `for-of` 在后台做了哪两件事？为什么循环变量绝不会是 `undefined`？
> 3. 数组 / Set / Map 的默认迭代器分别是什么？
> 4. 为什么字符串要用 `for-of` 而不是 `for` + 方括号？
> 5. 为什么第一次 `next()` 传参会被忽略？`next(4)` 里的 4 会赋给谁？
> 6. `throw()` 与 `next()` 有什么共同点？生成器内如何捕获它？
> 7. 生成器的 `return 42` 会出现在结果对象的哪个字段？出现几次？`for-of` 会读到它吗？
> 8. 异步任务运行器如何判断"这是异步操作"？回调的 Node.js 惯例是什么？

---

### 第9章 JS的类

> [!tip] 本章定位
> **类只是语法糖**——`class` 声明"**实际上创建了一个拥有 `constructor` 方法及其行为的函数**"，所以 `typeof PersonClass` 依然是 `"function"`。
> 本章真正要背的是**类语法与 ES5 仿类结构的 6 点差异**，以及**继承的 4 个进阶议题（屏蔽 / 静态成员继承 / 从表达式派生 / 继承内置对象 + `Symbol.species` / `new.target` 抽象基类）**。

#### 9.1 ES5 中的仿类结构

**JS 在 ES5 及更早版本中都不存在类**。与类最接近的是：**创建一个构造器，然后将方法指派到该构造器的原型上**——这种方式通常被称为**创建一个自定义类型**。

```js
function PersonType(name) {
    this.name = name;
}
PersonType.prototype.sayName = function() {
    console.log(this.name);
};

let person = new PersonType("Nicholas");
person.sayName();   // "Nicholas"

console.log(person instanceof PersonType);   // true
console.log(person instanceof Object);       // true
```

| 要点 | 说明 |
|---|---|
| 构造器 | `PersonType` 是一个**构造器函数**，创建了单个属性 `name` |
| 方法 | **`sayName()` 被指派到原型上**，因此在 `PersonType` 对象的**所有实例上都共享**了此方法 |
| 实例 | 使用 `new` 创建 `person`，**此对象会被认为是一个通过原型继承了 `PersonType` 与 `Object` 的实例** |

#### 9.2 类的声明

##### 9.2.1 基本的类声明

**语法**：类声明以 **`class` 关键字**开始，其后是类的名称；**剩余部分的语法看起来就像对象字面量中的方法简写，并且在方法之间不需要使用逗号**。

```js
class PersonClass {
    // 等价于 PersonType 构造器
    constructor(name) {
        this.name = name;
    }
    // 等价于 PersonType.prototype.sayName
    sayName() {
        console.log(this.name);
    }
}
let person = new PersonClass("Nicholas");
person.sayName();   // "Nicholas"

console.log(person instanceof PersonClass);   // true
console.log(person instanceof Object);        // true
console.log(typeof PersonClass);              // "function"
console.log(typeof PersonClass.prototype.sayName);   // "function"
```

| 要点 | 说明 |
|---|---|
| 构造器 | **类声明允许使用特殊的 `constructor` 方法名称直接定义一个构造器**，**不需要先定义一个函数再把它当作构造器使用** |
| `function` 关键字 | **由于类的方法使用了简写语法，就不再需要使用 `function` 关键字** |
| **自有属性（Own properties）** | **该属性出现在实例上而不是原型上，只能在类的构造器或方法内部进行创建**（本例中 `name` 就是自有属性） |
| 建议 | **应在构造器函数内创建所有可能出现的自有属性**，这样**在类中声明变量就会被限制在单一位置**（有助于代码检查） |
| `typeof` | **`PersonClass` 声明实际上创建了一个拥有 `constructor` 方法及其行为的函数，这也是 `typeof PersonClass` 会得到 `"function"` 的原因** |
| 方法位置 | **`sayName()` 最终也成为 `PersonClass.prototype` 上的一个方法**，与 ES5 中 `sayName()` 与 `PersonType.prototype` 的关系相同 |
| 实用结论 | **这些相似处允许你把自定义类型与类混合使用，而不必太担忧到底该用哪个** |

##### 9.2.2 为何要使用类的语法

**类语法与 ES5 仿类结构的 6 点差异（必背）**：

| # | 差异 |
|---|---|
| ① | **类声明不会被提升**，这与函数定义不同。**类声明的行为与 `let` 相似**，因此**在程序的执行到达声明处之前，类会存在于暂时性死区内** |
| ② | **类声明中的所有代码会自动运行在严格模式下，并且也无法退出严格模式** |
| ③ | **类的所有方法都是不可枚举的**——这是对于自定义类型的显著变化，**后者必须用 `Object.defineProperty()` 才能将方法改变为不可枚举** |
| ④ | **类的所有方法内部都没有 `[[Construct]]`**，因此**使用 `new` 来调用它们会抛出错误** |
| ⑤ | **调用类构造器时不使用 `new`，会抛出错误** |
| ⑥ | **试图在类的方法内部重写类名，会抛出错误** |

**等价的非类语法写法**（`PersonClass` 声明直接等价于）：

```js
// 直接等价于 PersonClass
let PersonType2 = (function() {
    "use strict";
    const PersonType2 = function(name) {
        // 确保使用 new 调用
        if (typeof new.target === "undefined") {
            throw new Error("Constructor must be called with new.");
        }
        this.name = name;
    };
    Object.defineProperty(PersonType2.prototype, "sayName", {
        value: function() {
            // 确保不使用 new 调用
            if (typeof new.target !== "undefined") {
                throw new Error("Method cannot be called with new.");
            }
            console.log(this.name);
        },
        enumerable: false, writable: true, configurable: true
    });
    return PersonType2;
}());
```

> [!note] 不变的类名（difference ⑥ 的细节）
> **只有在类的内部，类名才被视为是使用 `const` 声明的。**
> **这意味着你可以在外部重写类名，但不能在类的方法内部这么做**：
> ```js
> class Foo {
>     constructor() {
>         Foo = "bar";    // 抛出错误
>     }
> }
> // 但外部可以
> Foo = "baz";            // OK
> ```
> **类构造器内部的 `Foo` 与类外部的 `Foo` 是不同的绑定**：**内部的 `Foo` 就像是用 `const` 定义的，不能被重写**；**外部的 `Foo` 就像是用 `let` 声明的，可以随时重写**。

#### 9.3 类表达式

**类与函数有相似之处，即它们都有两种形式：声明与表达式。**

##### 9.3.1 基本的类表达式

```js
let PersonClass = class {
    constructor(name) {
        this.name = name;
    }
    sayName() {
        console.log(this.name);
    }
};
```

| 要点 | 说明 |
|---|---|
| 等价性 | **除了语法差异，类表达式的功能等价于类声明** |
| 选择依据 | **使用类声明还是类表达式，主要是代码风格问题** |
| 与函数的关键差异 | **相对于函数声明与函数表达式之间的区别，类声明与类表达式都不会被提升**，因此**对代码运行时的行为影响甚微** |

##### 9.3.2 具名类表达式

**为类表达式命名：在 `class` 关键字后添加标识符**。

```js
let PersonClass = class PersonClass2 {
    constructor(name) {
        this.name = name;
    }
    sayName() {
        console.log(this.name + " / " + typeof PersonClass2);
    }
};
console.log(typeof PersonClass);    // "function"
console.log(typeof PersonClass2);   // "undefined" —— 外部无此绑定
```

> [!note] 作用域
> **`PersonClass2` 标识符只在类定义内部存在，因此只能用在类方法内部**（例如本例的 `sayName()` 内）。
> **在类的外部，`typeof PersonClass2` 的结果为 `"undefined"`，这是因为外部不存在 `PersonClass2` 绑定。**

#### 9.4 作为一级公民的类

| 概念 | 说明 |
|---|---|
| **一级公民（first-class citizen）** | **能被当作值来使用**——意味着**能作为参数传给函数、能作为函数返回值、能用来给变量赋值** |
| JS 函数 | **JS 的函数就是一级公民**（有时又被称为**一级函数**），**此特性让 JS 独一无二** |
| **ES6 的类** | **ES6 延续了传统，让类同样成为一级公民** |

```js
// 类作为参数传入函数
function createObject(classDef) {
    return new classDef();
}
let obj = createObject(class {
    sayHi() {
        console.log("Hi!");
    }
});
obj.sayHi();   // "Hi!"
```

**立即调用类构造器创建单例（Singleton）**：

```js
let person = new class {
    constructor(name) {
        this.name = name;
    }
    sayName() {
        console.log(this.name);
    }
}("Nicholas");
person.sayName();   // "Nicholas"
```

> [!note] 要点
> - **必须使用 `new` 来配合类表达式，并在表达式后面添加括号**；
> - 此模式**使用类语法创建单例**，**从而不留下任何可被探查的类引用**（回想 `PersonClass` 的例子：**匿名类表达式只在类的内部创建了绑定，而外部无绑定**）；
> - **类表达式后面的圆括号表示要调用前面的函数，并且还允许传入参数**。

#### 9.5 访问器属性

- **自有属性需要在类构造器中创建**，而**类还允许你在原型上定义访问器属性**。
- **创建 getter：使用 `get` 关键字，并要与后方标识符之间留出空格**；**创建 setter 用相同方式，只是换用 `set` 关键字**。

```js
class CustomHTMLElement {
    constructor(element) {
        this.element = element;
    }
    get html() {
        return this.element.innerHTML;
    }
    set html(value) {
        this.element.innerHTML = value;
    }
}
var descriptor = Object.getOwnPropertyDescriptor(CustomHTMLElement.prototype, "html");
console.log("get" in descriptor);          // true
console.log("set" in descriptor);          // true
console.log(descriptor.enumerable);        // false —— 不可枚举
```

> [!note] 结论
> **该访问器属性被创建在 `CustomHTMLElement.prototype` 上，并且像其他类属性那样被创建为不可枚举属性。**

#### 9.6 需计算的成员名

**类方法与类访问器属性也都能使用需计算的名称**——**语法与对象字面量中的需计算名称相同**：**无须使用标识符，而是用方括号来包裹一个表达式**。

```js
let methodName = "sayName";
class PersonClass {
    constructor(name) {
        this.name = name;
    }
    [methodName]() {          // 需计算的方法名
        console.log(this.name);
    }
}
let me = new PersonClass("Nicholas");
me.sayName();   // "Nicholas"

// 访问器属性同样可以
let propertyName = "html";
class CustomHTMLElement {
    constructor(element) {
        this.element = element;
    }
    get [propertyName]() {
        return this.element.innerHTML;
    }
    set [propertyName](value) {
        this.element.innerHTML = value;
    }
}
```

> [!note] 解析
> **字符串 `"sayName"` 被赋值给了 `methodName` 变量，而 `methodName` 变量则被用于声明方法。**

#### 9.7 生成器方法

**在类中使用生成器方法**（方法名前加 `*`，见第 8 章 **生成器**）：

```js
class MyClass {
    *createIterator() {
        yield 1;
        yield 2;
        yield 3;
    }
}
let instance = new MyClass();
let iterator = instance.createIterator();
```

> [!tip] 何时用
> **当你使用一个对象来表示值的集合、并要求能简单迭代这些值，那么生成器方法就非常有用。**

**更进一步：定义类的默认迭代器**

```js
class Collection {
    constructor() {
        this.items = [];
    }
    *[Symbol.iterator]() {
        yield *this.items.values();
    }
}
var collection = new Collection();
collection.items.push(1);
collection.items.push(2);
collection.items.push(3);
for (let x of collection) {
    console.log(x);     // 1、2、3
}
```

| 要点 | 说明 |
|---|---|
| 做法 | **使用 `Symbol.iterator` 来定义生成器方法**，从而定义出类的默认迭代器 |
| 本例 | **为生成器方法使用了一个需计算名称，并将此方法委托到 `this.items` 数组的 `values()` 迭代器上** |
| **结论** | **任意管理集合的类都包含一个默认迭代器**，这是因为**一些集合专用的操作都要求目标集合具有迭代器**。现在 **`Collection` 的任意实例都可以在 `for-of` 循环内被直接使用，也能配合扩展运算符使用** |

#### 9.8 静态成员

**ES5 的做法**：**直接在构造器上添加额外方法来模拟静态成员**——这是 ES5 及更早版本中另一个通用模式。

```js
function PersonType(name) {
    this.name = name;
}
// 静态方法
PersonType.create = function(name) {
    return new PersonType(name);
};
// 实例方法
PersonType.prototype.sayName = function() {
    console.log(this.name);
};
```

**ES6 的简化**：**只要在方法与访问器属性的名称前添加正式的 `static` 标注**。

```js
class PersonClass {
    constructor(name) {
        this.name = name;
    }
    sayName() {                          // 实例方法
        console.log(this.name);
    }
    static create(name) {                // 静态方法
        return new PersonClass(name);
    }
}
let person = PersonClass.create("Nicholas");
```

| 要点 | 说明 |
|---|---|
| 限制 | **唯一限制是不能将它用于 `constructor` 方法的定义** |
| 访问方式 | **静态成员不能用实例来访问，你始终需要直接用类自身来访问它们** |

#### 9.9 使用派生类进行继承

**ES6 之前，实现自定义类型的继承是个繁琐的过程**：

```js
function Rectangle(length, width) {
    this.length = length;
    this.width = width;
}
Rectangle.prototype.getArea = function() {
    return this.length * this.width;
};

function Square(length) {
    Rectangle.call(this, length, length);       // 调用父类构造器
}
Square.prototype = Object.create(Rectangle.prototype, {
    constructor: {
        value: Square,
        enumerable: true, writable: true, configurable: true
    }
});
var square = new Square(3);
console.log(square.getArea());              // 9
console.log(square instanceof Square);      // true
console.log(square instanceof Rectangle);   // true
```

> [!note] 繁琐之处
> **`Square` 继承了 `Rectangle`，为此它必须使用 `Rectangle.prototype` 所创建的一个新对象来重写 `Square.prototype`，并且还要调用 `Rectangle.call()` 方法——过于复杂。**

**ES6 的 `extends` + `super()`**：

```js
class Rectangle {
    constructor(length, width) {
        this.length = length;
        this.width = width;
    }
    getArea() {
        return this.length * this.width;
    }
}
class Square extends Rectangle {
    constructor(length) {
        // 等价于 Rectangle.call(this, length, length)
        super(length, length);
    }
}
var square = new Square(3);
console.log(square.getArea());              // 9
console.log(square instanceof Square);      // true
console.log(square instanceof Rectangle);   // true
```

| 要点 | 说明 |
|---|---|
| `extends` | **使用熟悉的 `extends` 关键字来指定当前类所需要继承的函数** |
| 自动调整 | **生成的类的原型会被自动调整** |
| `super()` | **你还能调用 `super()` 方法来访问基类的构造器** |
| 术语 | **继承了其他类的类被称为派生类（derived classes）** |
| **必须 `super()`** | **如果派生类指定了构造器，就需要使用 `super()`，否则会造成错误** |
| 不写构造器 | **若你选择不使用构造器，`super()` 方法会被自动调用，并会使用创建新实例时提供的所有参数** |

```js
// 以下两个类完全相同
class Square extends Rectangle {
    // 没有构造器 → super() 被自动调用，使用创建实例时提供的所有参数
}
class Square extends Rectangle {
    constructor(...args) {
        super(...args);
    }
}
```

> [!warning] 使用 `super()` 的三条铁律（必背）
> 1. **你只能在派生类中使用 `super()`**。若尝试在**非派生的类**（即没有使用 `extends` 关键字的类）**或函数**中使用它，**就会抛出错误**。
> 2. **在构造器中，你必须在访问 `this` 之前调用 `super()`**。由于 **`super()` 负责初始化 `this`**，因此**试图先访问 `this` 自然就会造成错误**。
> 3. **唯一能避免调用 `super()` 的办法，是从类构造器中返回一个对象。**

##### 9.9.1 屏蔽类方法

**派生类中的方法总是会屏蔽基类的同名方法**。

```js
class Square extends Rectangle {
    constructor(length) {
        super(length, length);
    }
    // 屏蔽并重新定义 Rectangle.prototype.getArea()
    getArea() {
        return this.length * this.length;
    }
}
```

> [!note] 要点
> **由于 `getArea()` 已经被定义为 `Square` 的一部分，`Rectangle.prototype.getArea()` 方法就不能在 `Square` 的任何实例上被调用。**
> **当然，你总是可以使用 `super.getArea()` 方法来调用基类中的同名方法。**

```js
class Square extends Rectangle {
    constructor(length) {
        super(length, length);
    }
    getArea() {
        return super.getArea();     // 调用基类版本
    }
}
```

##### 9.9.2 继承静态成员

**如果基类包含静态成员，那么这些静态成员在派生类中也是可用的**。

```js
class Rectangle {
    constructor(length, width) { this.length = length; this.width = width; }
    static create(length, width) { return new Rectangle(length, width); }
}
class Square extends Rectangle {
    constructor(length) { super(length, length); }
}
var square = Square.create(3, 3);   // 继承自 Rectangle 的静态方法
```

##### 9.9.3 从表达式中派生类

> [!tip] 最强大的能力
> **在 ES6 中派生类的最强大能力，或许就是能够从表达式中派生类**——**只要一个表达式能够返回一个具有 `[[Construct]]` 属性以及原型的函数，你就可以对其使用 `extends`。**

```js
function Rectangle(length, width) {          // ES5 风格构造器
    this.length = length;
    this.width = width;
}
Rectangle.prototype.getArea = function() {
    return this.length * this.width;
};
class Square extends Rectangle {            // 类继承 ES5 构造器
    constructor(length) {
        super(length, length);
    }
}
var x = new Square(3);
console.log(x.getArea());               // 9
console.log(x instanceof Rectangle);    // true
```

> [!note] 为何可行
> **由于 `Rectangle` 具有 `[[Construct]]` 以及原型，`Square` 类就能直接继承它。**

**动态决定基类**：

```js
function getBase() {
    return Rectangle;
}
class Square extends getBase() {          // getBase() 作为类声明的一部分被直接调用
    constructor(length) {
        super(length, length);
    }
}
```

**由此带来的巨大可能性 —— 混入（mixin）代替传统继承**：

```js
let SerializableMixin = {
    serialize() { return JSON.stringify(this); }
};
let AreaMixin = {
    getArea() { return this.length * this.width; }
};
function mixin(...mixins) {
    var base = function() {};
    Object.assign(base.prototype, ...mixins);
    return base;
}
class Square extends mixin(AreaMixin, SerializableMixin) {
    constructor(length) {
        super();                          // 仍然使用了 extends → 必须调用 super()
        this.length = length;
        this.width = length;
    }
}
var x = new Square(3);
console.log(x.getArea());       // 9
console.log(x.serialize());     // "{"length":3,"width":3}"
```

> [!note] mixin 机制
> **`mixin()` 函数接受代表混入对象的任意数量的参数**，它**创建了一个名为 `base` 的函数，并将每个混入对象的属性都赋值到新函数的原型上**，**此函数随后被返回**，于是 `Square` 就能对其使用 `extends`。
> **注意由于仍然使用了 `extends`，你就必须在构造器内调用 `super()`。**

> [!warning] 易错点：并非所有表达式都能作基类
> **任意表达式都能在 `extends` 关键字后使用，但并非所有表达式的结果都是一个有效的类。特别的，下列表达式类型会导致错误：**
> - **`null`**；
> - **生成器函数**。
>
> **试图使用结果为上述值的表达式来创建一个新的类实例，都会抛出错误，因为不存在 `[[Construct]]` 可供调用。**

##### 9.9.4 继承内置对象

**背景**：**几乎从 JS 数组出现那天开始，开发者就想通过继承机制来创建他们自己的特殊数组类型**；**在 ES5 及早期版本中，这是不可能做到的——试图使用传统继承并不能产生功能正确的代码**。

```js
// ES5 传统继承：失败
function MyArray() {
    Array.apply(this, arguments);
}
MyArray.prototype = Object.create(Array.prototype, {
    constructor: { value: MyArray, enumerable: true, writable: true, configurable: true }
});
var colors = new MyArray();
colors[0] = "red";
console.log(colors.length);   // 0 —— 预期外！数值索引没有更新 length
colors.length = 0;
console.log(colors[0]);       // "red" —— 预期外！
```

> [!warning] 根因：`this` 的创建顺序不同
> **在 ES5 的传统继承中，`this` 的值会先被派生类（例如 `MyArray`）创建，随后基类构造器（例如 `Array.apply()`）才被调用。**
> **这意味着 `this` 一开始就是 `MyArray` 的实例，之后才使用了 `Array` 的附加属性对其进行了装饰**——`length` 与数值属性的行为**并未被涵盖在 `Array.apply()` 或数组原型中**。
>
> **在 ES6 基于类的继承中，`this` 的值会先被基类（`Array`）创建，随后才被派生类的构造器（`MyArray`）所修改。**
> **结果是 `this` 初始就拥有作为基类的内置对象的所有功能，并能正确接收与之关联的所有功能。**

```js
// ES6：正确
class MyArray extends Array { }
var colors = new MyArray();
colors[0] = "red";
console.log(colors.length);   // 1 —— 正确
colors.length = 0;
console.log(colors[0]);       // undefined —— 正确
```

> [!note] 结论
> **与数值索引属性的互动更新了 `length` 属性，而操纵 `length` 属性也能更新索引属性。这意味着你既能适当地继承 `Array` 来创建你自己的派生数组类，也同样能继承其他的内置对象。**

##### 9.9.5 Symbol.species 属性

**现象**：**继承内置对象一个有趣的方面是：任意能返回内置对象实例的方法，在派生类上却会自动返回派生类的实例**。

```js
class MyArray extends Array { }
let items = new MyArray(1, 2, 3, 4),
    subitems = items.slice(1, 3);

console.log(items instanceof MyArray);      // true
console.log(subitems instanceof Array);     // true
console.log(subitems instanceof MyArray);   // true —— slice() 返回了 MyArray 实例
```

> [!note] 原因
> **`slice()` 方法是从 `Array` 上继承的，原本应当返回 `Array` 的一个实例**——**而 `Symbol.species` 属性在后台造成了这种变化**。

| 要点 | 说明 |
|---|---|
| 定义 | **`Symbol.species` 知名符号被用于定义一个能返回函数的静态访问器属性** |
| 作用时机 | **每当类实例的方法（构造器除外）必须创建一个实例时，前面返回的函数就被用为新实例的构造器** |
| 内置定义 | **下列内置类型都定义了 `Symbol.species`**——⚠️ **语料此处的内置类型清单丢失**；按 ES6 规范为：`Array`、`ArrayBuffer`、`Map`、`Promise`、`RegExp`、`Set` 以及各 Typed Array 类型（**标注为语料外补充**） |
| 默认值 | **以上每个类型都拥有默认的 `Symbol.species` 属性，其返回值为 `this`**，意味着**该属性总是会返回自身的构造器函数** |

```js
// 在自定义类上实现
class MyClass {
    static get [Symbol.species]() {
        return this;
    }
    constructor(value) {
        this.value = value;
    }
    clone() {
        return new this.constructor[Symbol.species](this.value);
    }
}
```

##### 9.9.6 在类构造器中使用 new.target

**简单情况下，`new.target` 就等于本类的构造器函数**：

```js
class Rectangle {
    constructor(length, width) {
        console.log(new.target === Rectangle);
        this.length = length;
        this.width = width;
    }
}
// new.target 就是 Rectangle
var obj = new Rectangle(3, 4);   // 输出 true
```

| 要点 | 说明 |
|---|---|
| **始终有值** | **类构造器被调用时不能缺少 `new`，因此 `new.target` 属性就始终会在类构造器内被定义** |
| **但值不总相同** | 例：`Square` 调用了 `Rectangle` 构造器，**因此当 `Rectangle` 构造器被调用时，`new.target` 等于 `Square`** |

```js
class Rectangle {
    constructor(length, width) {
        console.log(new.target === Rectangle);   // Square 调用时为 false
        // ...
    }
}
class Square extends Rectangle {
    constructor(length) {
        super(length, length);
    }
}
var obj = new Square(3);   // 输出 false（new.target === Square）
```

> [!note] 价值
> **这很重要，因为构造器能根据如何被调用而有不同行为，并且这给了更改这种行为的能力。**

**用 `new.target` 创建抽象基类（不能被实例化的类）**：

```js
class Shape {
    constructor() {
        if (new.target === Shape) {
            throw new Error("This class cannot be instantiated directly.");
        }
    }
}
class Rectangle extends Shape {
    constructor(length, width) {
        super();          // new.target === Rectangle → 不抛错
        // ...
    }
}
var x = new Shape();       // 抛出错误
var y = new Rectangle(3, 4);   // 无错误
```

> [!note] 机制
> **此例中的 `Shape` 类构造器会在 `new.target` 为 `Shape` 的时候抛出错误**，意味着 **`new Shape()` 永远都会抛出错误**；
> **然而，你依然可以将 `Shape` 用作一个基类**——**`super()` 的调用执行了 `Shape` 构造器，而且 `new.target` 的值等于 `Rectangle`，因此该构造器能够无错误地继续执行**。

> [!question] 自测
> 1. ES6 类与 ES5 仿类结构有哪 6 点差异？
> 2. 类声明会提升吗？类内部的类名绑定像 `const` 还是 `let`？外部呢？
> 3. 静态成员能不能用实例访问？`static` 能不能用于 `constructor`？
> 4. 派生类中使用 `super()` 的三条铁律是什么？
> 5. `extends` 后面可以放什么？放 `null` 或生成器函数会怎样？
> 6. 为什么 ES5 继承 `Array` 会失败，而 ES6 `class extends Array` 能成功？
> 7. `Symbol.species` 是干什么用的？默认值是什么？
> 8. 如何用 `new.target` 实现抽象基类？

---

### 第10章 增强的数组功能

> [!tip] 本章定位
> 三块：**① 创建数组（`Array.of` / `Array.from`）；② 数组新方法（`find` / `findIndex` / `fill` / `copyWithin`）；③ **类型化数组**（Typed Array：缓冲区 + 视图）**。
> 类型化数组是本章最"非 JS"的一节，核心是：**ArrayBuffer 是内存，DataView / 类型化数组是操作这块内存的视图**。

> [!note] 语料说明
> 本章语料由 5 个同级 `H1` 组成（"创建数组"/"所有数组上的新方法"/"类型化数组"/"类型化数组与常规数组的相似点"/"类型化数组与常规数组的区别"），笔记按原文层级展开为 10.1 - 10.5 五个部分，小节一个不合并。
> 文中有 3 处"下列……"清单在抽取中丢失（八种数值类型、四种可初始化对象、公共方法/遗漏方法列表），均已**显式标注**。

#### 10.1 创建数组

**背景**：**在 ES6 之前创建数组主要存在两种方式：`Array` 构造器与数组字面量写法**。这两种方式**都需要将数组的项分别列出，并且还要受到其他限制**。
**将"类数组对象"（即：拥有数值类型索引与长度属性的对象）转换为数组也并不自由，经常需要书写额外的代码。**
**为了使数组更易创建，ES6 新增了 `Array.of()` 与 `Array.from()` 方法。**

##### 10.1.1 Array.of() 方法

**`new Array()` 的混乱行为**：**根据传入参数的类型与数量的不同，实际上会导致一些不同的结果**。

| 调用 | 结果 |
|---|---|
| `new Array(2)` | **数组的长度属性被设置为该参数** → 长度为 2 的空数组 |
| `new Array("2")` | **该参数成为目标数组的唯一项** → `["2"]` |
| `new Array(2, 3)` | **这些参数成为目标数组的项** → `[2, 3]`（无论是否为数值类型） |

> [!warning] 易错点
> **数组的这种行为既混乱又有风险，因为有时可能不会留意所传参数的类型。**

**`Array.of()` 解决此问题**：**作用非常类似 `Array` 构造器，但在使用单个数值参数的时候并不会导致特殊结果**——**`Array.of()` 总会创建一个包含所有传入参数的数组，而不管参数的数量与类型**。

```js
let items = Array.of(1, 2);
console.log(items.length);   // 2
console.log(items[0]);       // 1
console.log(items[1]);       // 2

items = Array.of(2);
console.log(items.length);   // 1
console.log(items[0]);       // 2 —— 而不是长度为 2 的空数组

items = Array.of("2");
console.log(items.length);   // 1
console.log(items[0]);       // "2"
```

> [!note] 使用建议
> **这个结果类似于使用数组字面量写法，通常你都可以在原生数组上使用字面量写法来代替 `Array.of()`**；
> **但若想向函数传递参数（例如把构造器当回调传），使用 `Array.of()` 而非 `Array` 构造器能够确保行为一致。**

```js
function createArray(value) { return Array.of(value); }   // 行为一致
```

##### 10.1.2 Array.from() 方法

**ES5 的两种转换方式**：

```js
// 方式一：手写函数（为一个简单操作书写了过多代码）
function makeArray(arrayLike) {
    var result = [];
    for (var i = 0, len = arrayLike.length; i < len; i++) {
        result.push(arrayLike[i]);
    }
    return result;
}
function doSomething() {
    var args = makeArray(arguments);
}

// 方式二：借用 slice()
function doSomething() {
    var args = Array.prototype.slice.call(arguments);
}
```

| 方式 | 说明 |
|---|---|
| 手写 | **手动创建 result 数组并复制所有项**——有效但代码过多 |
| `slice()` | **能正常工作是因为将 `slice()` 的 `this` 设置为类数组对象**——**`slice()` 只需要有数值类型的索引与长度属性就能正常工作，而类数组对象能满足这些要求** |
| `slice()` 的缺点 | **尽管代码量更少，但调用 `Array.prototype.slice.call(arrayLike)` 并没有明确体现出"要将类数组对象转换为数组"的目的** |

**ES6 的 `Array.from()`**：提供一种**明确清晰**的方式。

```js
function doSomething() {
    var args = Array.from(arguments);
}
// args 是一个数组实例，包含 arguments 的所有项，并保持项的顺序
```

###### 10.1.2.1 映射转换

**可以向 `Array.from()` 传递一个映射用的函数作为第二个参数**——**此函数会将类数组对象的每一个值转换为目标形式，并存储在目标数组的对应位置**。

```js
function translate() {
    return Array.from(arguments, (value) => value + 1);
}
let numbers = translate(1, 2, 3);
console.log(numbers);   // [2, 3, 4]
```

**映射函数需要在对象上工作？传第三个参数指定 `this`**：

```js
let helper = {
    diff: 1,
    add(value) {
        return value + this.diff;
    }
};
function translate() {
    return Array.from(arguments, helper.add, helper);
}
let numbers = translate(1, 2, 3);
console.log(numbers);   // [2, 3, 4]
```

> [!note] 要点
> **由于 `helper.add()` 使用了 `this.diff` 属性，你必须向 `Array.from()` 传递第三个参数用于指定 `this`。**
> **借助这个参数，`Array.from()` 就可以方便地进行数据转换，而无须调用 `bind()` 方法、或用其他方式去指定 `this` 值。**

###### 10.1.2.2 在可迭代对象上使用

**`Array.from()` 不仅可用于类数组对象，也可用于可迭代对象**——**意味着该方法可以将任意包含 `Symbol.iterator` 属性的对象转换为数组**。

```js
let numbers = {
    *[Symbol.iterator]() {
        yield 1;
        yield 2;
        yield 3;
    }
};
let numbers2 = Array.from(numbers, (value) => value + 1);
console.log(numbers2);   // [2, 3, 4]
```

> [!warning] 易错点：既类数组又可迭代时
> **如果一个对象既是类数组对象，又是可迭代对象，那么迭代器就会使用 `Array.from()` 方法来决定需要转换的值**（即**优先使用迭代器**）。

#### 10.2 所有数组上的新方法

##### 10.2.1 find() 与 findIndex() 方法

**背景**：**ES5 增加了 `indexOf()` 与 `lastIndexOf()`**，允许在数组中查找特定值——**这虽然是很大的进步，但依然受到了一些限制，因为你每次只能用它们来查找某个特定值**（例如想找"第一个偶数"就必须自己写代码）。

**`find()` 与 `findIndex()`** 解决了这类问题。

| 要点 | 说明 |
|---|---|
| 参数 | **均接受两个参数：一个回调函数、一个可选值用于指定回调函数内部的 `this`** |
| 回调参数 | **数组的某个元素、该元素对应的索引位置、以及该数组自身**——**与 `map()` 和 `forEach()` 的回调参数一致** |
| 回调职责 | **应当在给定的元素满足你定义的条件时返回 `true`** |
| 停止时机 | **二者均会在回调函数第一次返回 `true` 时停止查找** |
| **唯一区别** | **`find()` 返回匹配的值，而 `findIndex()` 返回匹配位置的索引** |

```js
let numbers = [25, 30, 35, 40, 45];
console.log(numbers.find(n => n > 33));         // 35
console.log(numbers.findIndex(n => n > 33));    // 2

// 找 NaN（indexOf 做不到）
console.log([1, NaN, 3].find(Number.isNaN));    // NaN
```

##### 10.2.2 fill() 方法

**`fill()` 能使用特定值填充数组中的一个或多个元素**。

| 用法 | 说明 |
|---|---|
| 一个参数 | **用该参数的值填充整个数组** |
| 加起始/结束位置 | **只改变其中一部分**——**结束位置不包含在内** |
| **负数位置** | **如果提供的起始位置或结束位置为负数，则它们会被加上数组的长度来算出最终的位置**（指定 `-1` 等于 `array.length - 1`） |

```js
let numbers = [1, 2, 3, 4];
numbers.fill(1);
console.log(numbers.toString());    // "1,1,1,1"

numbers = [1, 2, 3, 4];
numbers.fill(1, 2);
console.log(numbers.toString());    // "1,2,1,1"

numbers.fill(0, 1, 3);
console.log(numbers.toString());    // "1,0,0,1"

numbers.fill(0, -1);                // 等价于 numbers.fill(0, numbers.length - 1)
```

##### 10.2.3 copyWithin() 方法

**与 `fill()` 类似，可以一次性修改数组的多个元素**；**不同的是 `copyWithin()` 允许你在数组内部复制自身元素**（`fill()` 用单个值填充）。

**参数**：① **从什么位置开始进行填充**；② **被用来复制的数据的起始位置索引**；③ **可选，复制停止的位置（不包含该位置自身）**。

| 要点 | 说明 |
|---|---|
| 默认行为 | **默认情况下，`copyWithin()` 总是会一直复制到数组末尾** |
| 第三参数 | **限制到底有多少元素会被覆盖** |

```js
let numbers = [1, 2, 3, 4];
// 将数组的前两个元素复制到数组的最后两个位置
numbers.copyWithin(2, 0);
console.log(numbers.toString());    // "1,2,1,2"

numbers = [1, 2, 3, 4];
// 结束位置指定为 1 → 只有索引 0 的元素被复制，最后一个元素未被修改
numbers.copyWithin(2, 0, 1);
console.log(numbers.toString());    // "1,2,1,4"
```

#### 10.3 类型化数组

**背景与定位**：

| 要点 | 说明 |
|---|---|
| 用途 | **类型化数组是有特殊用途的数组，被设计用来处理数值类型数据** |
| 动因 | **JS 原生的数学运算实在太慢，因为它使用 64 位浮点数格式来存储数值，并在必要时将其转换为 32 位整数** |
| 收益 | **引入类型化数组突破了格式限制并带来了更好的数学运算性能** |
| 设计概念 | **单个数值可以被视为由"位"构成的数组，并且可以对其使用与 JS 数组现有方法类似的方法** |
| ES6 的地位 | **ES6 采纳了类型化数组，将其作为语言的一个正式部分**，以**确保在 JS 引擎之间有更好的兼容性，并确保与 JS 数组有更好的互操作性** |

##### 10.3.1 数值数据类型

- **JS 数值使用 IEEE 754 标准格式存储，使用 64 位来存储一个数值的浮点数表示形式**；**该格式在 JS 中被同时用来表示整数与浮点数**；**当值改变时，可能会频繁发生整数与浮点数之间的格式转换**。
- **类型化数组则允许存储并操作八种不同的数值类型**。

> [!warning] 语料缺失
> 原文在此处的"八种数值类型"对照表在抽取中丢失。按 ES6 规范补充（**语料外补充**）：
> `Int8`（8 位有符号）、`Uint8`（8 位无符号）、`Int16`、`Uint16`、`Int32`、`Uint32`、`Float32`、`Float64`。
> 第 10.3.6 节还提到 **`Uint8ClampedArray`** 作为处理 uint8 的"额外选择"（见下文）。

> [!note] 为什么要类型化
> **如果你将一个 int8 范围内的数表示为常规的 JS 数值，你就浪费了 56 个位**，而**这些浪费的位本可用来存储额外的 int8 值、或任意需求小于 56 位的数值**——**更有效地利用"位"是类型化数组处理的用例之一**。
> **为了使用它们，你首先需要创建一个数组缓冲区用于存储数据。**

##### 10.3.2 数组缓冲区

**定义**：**数组缓冲区（array buffer）是内存中包含一定数量字节的区域，而所有的类型化数组都基于数组缓冲区**。

```js
let buffer = new ArrayBuffer(10);       // 分配 10 字节
console.log(buffer.byteLength);         // 10
```

| 要点 | 说明 |
|---|---|
| 类比 | **创建数组缓冲区类似于在 C 语言中使用 `malloc()` 来分配内存**，而**不需要指定这块内存包含什么** |
| 构造 | **`ArrayBuffer` 构造器只需要传入单个数值用于指定缓冲区包含的字节数** |
| 查询 | **通过检查 `byteLength` 属性来获取缓冲区的字节数** |
| `slice()` | **可以创建一个新的、包含已有缓冲区部分内容的数组缓冲区**——**类似于数组上的同名方法，使用起始位置与结束位置参数，返回一个新的 `ArrayBuffer` 实例** |
| **必须写数据** | **当然，仅仅创建一个存储区域而不能写入数据没有什么意义——为了写入数据，你需要创建一个视图（view）** |
| **容量不可变** | **数组缓冲区总是保持创建时指定的字节数——你可以修改其内部的数据，但永远不能修改它的容量** |

```js
let buffer1 = new ArrayBuffer(10);
let buffer2 = buffer1.slice(4, 6);
console.log(buffer2.byteLength);   // 2
```

##### 10.3.3 使用视图操作数组缓冲区

**定义**：**数组缓冲区代表了一块内存区域，而视图（views）则是你操作这块区域的接口**。
**视图工作在数组缓冲区或其子集上，可以读写某种数值数据类型的数据**。
**`DataView` 类型是数组缓冲区的通用视图，允许你对前述所有八种数值数据类型进行操作**。

```js
let buffer = new ArrayBuffer(10);
let view = new DataView(buffer);        // 使用全部 10 个字节

// 在缓冲区的一部分上创建视图：字节偏移量 + 所要包含的字节数
let view2 = new DataView(buffer, 5, 2); // 只能使用索引为 5 与 6 的字节
```

| 要点 | 说明 |
|---|---|
| 参数 | **可选参数：字节偏移量、以及所要包含的字节数** |
| 省略最后一个参数 | **该 `DataView` 视图会默认包含从偏移位置开始、到缓冲区末尾为止的元素** |
| **价值** | **使用这种方式，你可以在同一个数组缓冲区上创建多个不同的视图**，这样**有助于将单块内存区域供给整个应用使用，而不必每次在有需要时才动态分配内存** |

##### 10.3.4 获取视图信息

**通过查询以下只读属性来获取视图的信息**（语料未逐条列出，按规范为 `buffer`、`byteOffset`、`byteLength`——**标注为语料未明示**）：

| 属性 | 含义 |
|---|---|
| `buffer` | 该视图所对应的数组缓冲区 |
| `byteOffset` | 该视图在缓冲区中的字节偏移量 |
| `byteLength` | 该视图包含的字节数 |

```js
let buffer = new ArrayBuffer(10);
let view1 = new DataView(buffer);
let view2 = new DataView(buffer, 5, 2);
console.log(view1.buffer === buffer);      // true
console.log(view1.byteOffset);             // 0
console.log(view1.byteLength);             // 10
console.log(view2.byteOffset);             // 5
console.log(view2.byteLength);             // 2
```

> [!note] 用途
> **使用这些属性，你就可以查出所操作视图的准确位置。**

##### 10.3.5 读取与写入数据

**方法命名规则**：**对应于 JS 所有八种数值数据类型，`DataView` 的原型分别提供了在数组缓冲区上写入数据的一个方法、以及读取数据的一个方法**；**所有方法名都以 `set` 或 `get` 开始，其后跟随着对应数据类型的缩写**。

| 方法（int8 / uint8 为例） | 说明 |
|---|---|
| `getInt8(byteOffset, littleEndian)` | 读取 int8 |
| `setInt8(byteOffset, value, littleEndian)` | 写入 int8 |
| `getUint8(byteOffset, littleEndian)` | 读取 uint8 |
| `setUint8(byteOffset, value, littleEndian)` | 写入 uint8 |

> [!note] 参数细节
> 方法名后跟**字节偏移量**，以及**可选的布尔值**——**后者用于指定读取的值是否采用低字节优先方式（注：默认值为 `false`）**。
> **只要将方法名中的 8 替换为 16 或 32，便可以用来操作 16 位或 32 位值**。
> **除了整数类方法，`DataView` 也提供了处理浮点数的读写方法**（`getFloat32` / `setFloat32` / `getFloat64` / `setFloat64`——**语料此处清单丢失，按规范补充**）。

**低字节优先（Little-endian，小端字节序）**：

- **在存储数据的多个内存字节中，第一个内存字节存储着数据的最低字节数据，而最后一个内存字节存储着最高字节数据。**
- 例：**十进制数 5882 用十六进制表示是 `16FA`**，若采用低字节优先方式并使用 4 字节（32 位）存储，则该数字在内存中会被存储为 **`FA 16 00 00`**；
- 相反的高字节优先（Big-endian，大端字节序）则存储为 **`00 00 16 FA`**。

```js
let buffer = new ArrayBuffer(2);
let view = new DataView(buffer);
view.setInt8(0, 5);
view.setInt8(1, -1);
console.log(view.getInt8(0));    // 5
console.log(view.getInt8(1));    // -1
```

> [!warning] 易错点（也是最有意思的特性）
> **视图允许你使用任意格式对任意位置进行读写，而无须考虑这些数据此前是使用什么格式存储的。**
> **例如，向缓冲区写入两个 int8 值，并将其作为一个 int16 值读取出来，这是完全可行的：**
> ```js
> let buffer = new ArrayBuffer(2);
> let view = new DataView(buffer);
> view.setInt8(0, 5);
> view.setInt8(1, -1);
> console.log(view.getInt16(0));    // 1535
> console.log(view.getInt8(0));     // 5
> console.log(view.getInt8(1));     // -1
> ```

> [!info] 建议复习原书图表：setInt8() 操作对缓冲区造成的变化示意图
> 该图揭示每次 `setInt8()` 对缓冲区 16 个位的影响；核心结论是**写入格式与读取格式可以完全解耦**：
> 起初缓冲区 **16 个位均为 0**；`setInt8(0, 5)` 后该字节出现一对 1（**5 = 8 位二进制 `00000101`**）；`setInt8(1, -1)` 使该字节**所有位都变成 1**（**-1 的二进制补码形式**）；随后 `getInt16(0)` 把这 16 位作为**单个 16 位整数**读出，十进制值就是 **1535**。

##### 10.3.6 类型化数组即为视图

**定义**：**ES6 的类型化数组实际上也是针对数组缓冲区的特定类型视图**——**你可以使用这些数组对象来处理特定的数据类型，而不必使用通用的 `DataView` 对象**。

> [!note] 数量与语料差异
> 原文说"**一共存在八种特定类型视图，对应着八种数值数据类型，为处理 uint8 值提供了额外的选择**"——**语料中的类型清单丢失**，按规范补充（**语料外补充**）：
> `Int8Array`、`Uint8Array`、`Uint8ClampedArray`、`Int16Array`、`Uint16Array`、`Int32Array`、`Uint32Array`、`Float32Array`、`Float64Array`。
> 其中 **`Uint8ClampedArray`** 就是那个"额外选择"。

**`Uint8ClampedArray` 的特性**：与 `Uint8Array` 基本相同，**只有当缓冲区包含的值小于 0 或者大于 255 的时候才有区别**：

| 值 | `Uint8Array` | `Uint8ClampedArray` |
|---|---|---|
| `-1` | 回绕为 255 | **转换为 0 存储** |
| `300` | 回绕为 44 | **转换为 255 存储** |

**其他要点**：

- **类型化数组只能在特定的一种数据类型上工作**——例如 **`Int8Array` 的所有操作都只能处理 int8 值**。
- **每种类型化数组的单个元素大小也取决于对应类型**——**`Int8Array` 中每个元素都是单字节的，而 `Float64Array` 则使用了八个字节来存储单个元素**。

**元素大小（BYTES_PER_ELEMENT）**：**每一种类型化数组都由一定数量的元素构成，而"元素大小"代表每个类型的单个元素所包含的字节数**；**这个数字被存储在类型化数组每个构造器与每个实例的 `BYTES_PER_ELEMENT` 属性中**。

```js
console.log(Int8Array.BYTES_PER_ELEMENT);     // 1
console.log(Int16Array.BYTES_PER_ELEMENT);    // 2
console.log(Float64Array.BYTES_PER_ELEMENT);  // 8
let ints = new Int8Array(5);
console.log(ints.BYTES_PER_ELEMENT);          // 1
```

##### 10.3.7 创建特定类型视图

**类型化数组的构造器可以接受多种类型的参数，因此存在几种创建方式**：

**方式一：与 `DataView` 相同的参数**（数组缓冲区 + 可选字节偏移量 + 可选字节数量）

```js
let buffer = new ArrayBuffer(10);
let view1 = new Int8Array(buffer);        // 全部 10 字节
let view2 = new Int8Array(buffer, 5, 2);  // 只用索引 5、6
```

**方式二：传递单个数值 = 元素数量（而不是分配的字节数）**

```js
let ints = new Int16Array(2);        // 2 个元素 × 2 字节 = 4 字节
let floats = new Float64Array(5);    // 5 个元素 × 8 字节 = 40 字节
console.log(ints.length);            // 2
console.log(floats.length);          // 5
console.log(ints.buffer.byteLength); // 4 —— 可以用 buffer 属性访问各自的缓冲区
```

> [!note] 要点
> **构造器将会创建一个新的缓冲区，分配正确的字节数以便容纳指定数量的数组元素**，而**你也可以使用 `length` 属性来获取这个元素数量**；**在必要时都可以使用 `buffer` 属性来访问各自的缓冲区**。

**方式三：传递单个对象参数**

> [!warning] 语料缺失
> 原文"**可以是下列四种对象之一**"的清单在抽取中丢失。按 ES6 规范补充（**语料外补充**）：**① 类型化数组；② 可迭代对象；③ 数组；④ 类数组对象**。
> **在上述任意可能中，新的类型化数组都会从原对象获取数据**——**若想用一些值来初始化一个类型化数组，这种方式就特别有用**。

```js
let ints1 = new Int16Array([25, 50]);              // 从数组
let ints2 = new Int32Array(ints1);                 // 从另一个类型化数组
let ints3 = new Int16Array(new Set([1, 2, 3]));    // 从可迭代对象
```

#### 10.4 类型化数组与常规数组的相似点

| 相似点 | 说明 |
|---|---|
| `length` | **可以使用 `length` 属性来获取类型化数组包含的元素数量** |
| 索引访问 | **可以使用数值类型的索引值来直接访问元素** |
| **差异** | **与常规数组不同的是，你不能使用 `length` 属性来改变类型化数组的大小**——**该属性是不可写的，在非严格模式下写入操作会被忽略，而严格模式下则会抛出错误** |

##### 10.4.1 公共方法

**可以对类型化数组使用下列这些方法**——⚠️ **语料中的方法清单丢失**；按 ES6 规范（**语料外补充**）：`copyWithin()`、`entries()`、`every()`、`fill()`、`filter()`、`find()`、`findIndex()`、`forEach()`、`indexOf()`、`join()`、`keys()`、`lastIndexOf()`、`map()`、`reduce()`、`reduceRight()`、`reverse()`、`slice()`、`some()`、`sort()`、`values()`、`toString()` / `toLocaleString()`。

> [!warning] 关键差异（必考）
> **对于这些方法，类型化数组的方法会进行额外的类型检查以确保安全，并且返回值会是某种类型化数组，而不是常规数组**——**这归结于 `Symbol.species` 属性**（见 9.9.5）。
> ```js
> let ints = new Int16Array([1, 2, 3]);
> let mapped = ints.map(v => v * 2);
> console.log(mapped instanceof Int16Array);   // true —— 返回了新的 Int16Array
> ```

##### 10.4.2 相同的迭代器

**与常规数组相同，类型化数组也拥有三个迭代器：`entries()`、`keys()` 与 `values()`**。
**这意味着你可以对类型化数组使用扩展运算符，或者对其使用 `for-of` 循环，就像对待常规数组。**

```js
let ints = new Int16Array([1, 2, 3]);
let intsArray = [...ints];      // 借助扩展运算符转换为常规数组
console.log(intsArray);         // [1, 2, 3]
```

> [!note] 结论
> **借助扩展运算符能轻易地将类型化数组转换为常规数组，就像处理其他可迭代对象那样。**

##### 10.4.3 of() 与 from() 方法

**所有的类型化数组都包含静态的 `of()` 与 `from()` 方法，作用类似于 `Array.of()` 与 `Array.from()` 方法**。
**其中的区别是：类型化数组的版本会返回类型化数组，而不返回常规数组。**

```js
let ints = Int16Array.of(1, 2, 3);
console.log(ints instanceof Int16Array);   // true
let ints2 = Int16Array.from([1, 2, 3]);
console.log(ints2 instanceof Int16Array);  // true
```

#### 10.5 类型化数组与常规数组的区别

> [!note] 最重要的区别
> **类型化数组并不是常规数组——类型化数组并不是从 `Array` 对象派生的，使用 `Array.isArray()` 去检测会返回 `false`。**
> ```js
> let ints = new Int16Array([1, 2]);
> console.log(Array.isArray(ints));   // false
> ```
> **由于 `ints` 是一个类型化数组，它并不是 `Array` 对象的实例，于是就不会被识别为数组。**

##### 10.5.1 行为差异

| 对比 | 常规数组 | 类型化数组 |
|---|---|---|
| 大小 | **可以被伸展或是收缩** | **始终保持自身大小不变** |
| 越界赋值 | 可以给不存在的索引位置赋值（会伸展数组） | **这么做则会被忽略** |
| 数据类型 | 任意 | **会对数据类型进行检查以保证只使用有效的值**；**当无效的值被传入时，将会被替换为 0** |

> [!note] 纠错行为的价值
> **多亏这种纠错行为，类型化数组的内容永远不会是无效值，因此相关方法就无须再担心传入无效值导致错误。**

##### 10.5.2 遗漏的方法

**尽管类型化数组拥有常规数组的很多同名方法，但仍然缺少了几个数组方法**——⚠️ **语料中的清单丢失**。
**根据原文给出的判据"除了 `concat()` 方法之外，该列表中的其余方法都会改变数组的大小"**，按规范补充（**语料外补充**）：**`concat()`、`pop()`、`push()`、`shift()`、`splice()`、`unshift()`**。

> [!note] 原因
> **除了 `concat()` 之外，该列表中的其余方法都会改变数组的大小，而由于类型化数组的大小不可变，因此这些方法都不能作用于类型化数组。**
> （`concat()` 被排除是因为它返回新数组而非改变原数组——原文并未解释为何它也不可用，属**原文未说明**之处，笔记不代为猜测。）

##### 10.5.3 附加的方法

**类型化数组还有两个常规数组所不具备的方法：`set()` 与 `subarray()`**——**这两个方法作用相反**。

| 方法 | 作用 | 参数 |
|---|---|---|
| **`set()`** | **从另一个数组中复制元素到当前的类型化数组** | ① 一个数组参数（**无论是类型化的还是常规的**）；② **可选的偏移量**，指示从什么位置开始插入数据（**默认值为 0**）。**数据会被复制到目标类型化数组中，并会确保数据值有效** |
| **`subarray()`** | **将当前类型化数组的一部分提取为新的类型化数组** | ① 可选的**开始位置索引**；② 可选的**结束位置索引**（**像 `slice()` 一样，结束位置的元素不会被包含在结果中**）。**可以同时省略这两个参数，从而创建原类型化数组的一个复制品** |

```js
let ints = new Int16Array(4);
ints.set([25, 50]);              // 从 0 开始插入
ints.set([75, 100], 2);          // 从 2 开始插入
console.log(ints.toString());    // "25,50,75,100"

let sub = ints.subarray(1, 3);   // 提取索引 1、2
console.log(sub.toString());     // "50,75"
let copy = ints.subarray();      // 复制品
```

> [!question] 自测
> 1. `new Array(2)`、`Array.of(2)`、`new Array("2")` 分别得到什么？
> 2. `Array.from()` 的三个参数分别是什么？既类数组又可迭代的对象按哪种方式转换？
> 3. `find()` 与 `findIndex()` 的返回值有何不同？回调什么时候停止？
> 4. `fill()` 与 `copyWithin()` 的参数含义？负数位置怎么算？
> 5. ArrayBuffer 与视图的关系？`DataView` 的第二个、第三个参数是什么？
> 6. 5882（0x16FA）在小端/大端 4 字节下分别怎么存？
> 7. 写入 int8 的 5 和 -1，用 `getInt16(0)` 读出是多少？为什么？
> 8. 类型化数组与常规数组的三点区别？`Array.isArray()` 对它返回什么？
> 9. `set()` 与 `subarray()` 的作用分别是什么？

---

### 第11章 Promise与异步编程

> [!tip] 本章定位
> 主线：**为什么需要异步（单线程事件循环）→ 事件模型 → 回调模式（回调地狱）→ **Promise** 基础 → 全局拒绝处理 → 串联 → 响应多个 → 继承**。
> 必背：**三态（pending / fulfilled / rejected）、`then` 返回新 Promise、`Promise.all` 全完成才完成且结果按输入顺序、`Promise.race` 第一个解决即解决、未附加拒绝处理会静默失败**。

#### 11.1 异步编程的背景

| 要点 | 说明 |
|---|---|
| 引擎基础 | **JS 引擎建立在单线程事件循环的概念上** |
| **单线程（Single-threaded）** | **同一时刻只能执行一段代码**——与 Java 或 C++ 这种**允许同时执行多段不同代码的多线程语言形成反差** |
| 多线程的代价 | **多段代码可以同时访问或修改状态，维护并保护这些状态就变成了难题**，这也是**基于多线程的软件中出现 bug 的常见根源之一** |
| **作业队列（job queue）** | JS 引擎在同一时刻只能执行一段代码，**所以引擎无须留意那些"可能"运行的代码**；**代码会被放置在作业队列中，每当一段代码准备被执行，它就会被添加到作业队列** |
| **事件循环（event loop）** | **JS 引擎的一个内部处理线程，能监视代码的执行并管理作业队列**；当 JS 引擎结束当前代码的执行后，**事件循环就会执行队列中的下一个作业** |
| 队列性质 | **既然是一个队列，作业就会从队列中的第一个开始，依次运行到最后一个** |

##### 11.1.1 事件模型

```js
let button = document.getElementById("my-btn");
button.onclick = function(event) {
    console.log("Clicked");
};
```

| 要点 | 说明 |
|---|---|
| 触发 | 当用户**点击按钮或按下键盘上的一个键**时，**一个事件（event）——例如 `onclick`——就被触发了** |
| 入队 | **该事件可能对此交互进行响应，从而将一个新的作业添加到作业队列的尾部** |
| 执行时机 | **事件处理程序代码直到事件发生后才会被执行**，此时它会拥有合适的上下文——`console.log("Clicked")` **直到 button 被点击后才会执行**，并在**队列前部所有任务结束之后**才执行 |
| 地位 | **这就是 JS 关于异步编程的最基本形式** |

> [!warning] 事件模型的三个不足
> 1. **将多个分离的异步调用串联在一起会很麻烦**——**必须追踪每个事件的事件对象**（如 `button`）；
> 2. **必须确保所有的事件处理程序都能在事件第一次触发之前被绑定完毕**——**若 `button` 在 `onclick` 被绑定之前就被点击，那就不会有任何事发生**；
> 3. 结论：**虽然在响应用户交互或类似的低频功能时事件很有用，但它在面对更复杂的需求时仍然不够灵活**。

##### 11.1.2 回调模式

**当 Node.js 被创建时，它通过普及回调函数编程模式提升了异步编程模型**；**回调模式类似于事件模型**（异步代码也在后面的一个时间点才执行），**不同之处在于需要调用的函数（即回调函数）是作为参数传入的**。

```js
readFile("example.txt", function(err, contents) {
    if (err) {
        throw err;
    }
    console.log(contents);
});
console.log("Hi!");
```

| 要点 | 说明 |
|---|---|
| **Node.js 惯例** | **错误优先（error-first）的回调函数风格** |
| `readFile()` | 读取第一个参数指定的磁盘文件，**并在读取完毕后执行第二个参数（回调）**；**若存在错误，回调的 `err` 参数是一个错误对象**；否则 **`contents` 参数以字符串形式包含文件内容** |
| **执行顺序** | **`readFile()` 会立即开始执行，并在开始读取磁盘时暂停**——**`console.log("Hi!")` 会在 `readFile()` 被调用后立即输出，要早于 `console.log(contents)`** |
| 入队 | **当 `readFile()` 结束操作后，它会将回调函数以及相关参数作为一个新的作业添加到作业队列的尾部**，在之前的作业全部结束后才执行 |
| 串联 | **回调模式要比事件模型灵活得多，因为使用回调串联多个调用会相对容易** |
| **回调地狱** | **你可能会迅速察觉陷入了回调地狱（callback hell）——这会在嵌套过多回调函数时发生** |

```js
// 串联
readFile("example.txt", function(err, contents) {
    if (err) { throw err; }
    writeFile("example.txt", function(err) {
        if (err) { throw err; }
        console.log("File was written!");
    });
});
```

> [!warning] 回调函数模式的两个未解问题（Promise 的出场理由）
> 1. **要是你想让两个异步操作并行运行，并且在它们都结束后提醒你，那该怎么做？**
> 2. **要是你想同时启动两个异步操作，但只采用首个结束的结果，那又该怎么做？**
>
> **Promise 能大幅度改善这种情况。**

#### 11.2 补充：事件循环和任务队列

> [!info] 语料说明
> 本节在语料中是第 11 章内的独立 `H1` 文章（"事件循环和任务队列"），是对 11.1 的深入补充，笔记按原文层级完整保留。

##### 11.2.1 事件循环

- **JS 是单线程的**，但**像 Ajax、DOM 事件这种很耗时的操作，需要用并发处理，否则单线程会长时间等待，什么也做不了**。
- **单线程循环就是并发的一种形式**——**一个线程中只有一个事件循环**。
- **任务队列是用来配合事件循环完成操作的**——**一个线程可以拥有多个任务队列**。

##### 11.2.2 任务队列

| 概念 | 说明 |
|---|---|
| **任务** | **WebAPIs 返回的一个个通知**，让 JS 主线程在读取任务队列时**得知这个异步任务已经完成，下一步该执行这个任务的回调函数了** |
| 多个队列 | **主线程拥有多个任务队列**——**不同的任务队列用来排列来自不同任务源的任务** |
| **任务源** | 像 **`setTimeout` / `Promise` / DOM 事件**等都是任务源；**来自同类任务源的任务称为同源**（**`setTimeout` 与 `setInterval` 就是同源的**） |
| **ES6 的分类** | **任务队列又分为宏观任务队列和微观任务队列** |

##### 11.2.3 ES5中事件循环

**三大块**：**① 函数调用栈（即执行栈）；② WebAPIs（浏览器的接口）；③ 任务队列们**。

**具体流程（4 步，必背）**：

1. **主线程在遇到 Ajax 或 `setTimeout` 这种异步操作时会交给浏览器的 WebAPIs，然后继续执行后边的代码，直到最后执行栈为空。**
2. **浏览器会在不确定的时间将完成的任务返回，排到相应的任务队列后。**
3. **执行栈为空后，主线程会到任务队列中去取任务**，这些任务会告诉下一步应该执行哪些回调函数。**任务队列是具有优先级的，按照优先级决定访问的先后顺序**——**而优先级在不同的环境中会有所不同，所以不能给出一个固定的优先级**。
4. **每访问一个队列，执行栈会执行完这个任务队列的所有代码，然后再取下一个任务队列需要执行的代码。**
   **如果在执行中遇到了当前属于任务队列的异步任务，此次任务的返回不会直接排到当前任务队列之后**——**因为这属于两次不同的事件循环，会被区分开来**。

> [!note] 循环终止
> **就这样循环执行，直到三大块全为空，这称为事件循环。**

##### 11.2.4 微观任务队列

| 队列类型 | 成员 |
|---|---|
| **宏观任务队列（macrotask queue）** | **`setTimeout`、网络请求 Ajax、用户 I/O** 等 |
| **微观任务队列（microtask queue）** | **Promise** |

**添加了微观任务队列之后事件循环的变化（必背）**：
**在执行栈执行的过程中会把属于微观任务队列的任务分配到相应的微观任务队列中去；而在调用栈执行空之后，主线程读取任务队列时，会先读取所有微观任务队列，然后读取一个宏观任务队列，再读取所有的微观任务队列。**

> [!info] 建议复习原书图表：微观任务队列与事件循环示意图
> 原文在此处配图说明"宏任务 → 微任务"的交替顺序；核心结论是**微任务优先于宏任务，且每轮宏任务之后会把当时积累的微任务全部清空**——这正是 `Promise` 回调总比 `setTimeout(fn, 0)` 先执行的根源。

#### 11.3 Promise 基础

**定义**：**Promise 是为异步操作的结果所准备的占位符**。
**函数可以返回一个 Promise，而不必订阅一个事件或向函数传递一个回调参数。**

```js
let promise = readFile("example.txt");
// readFile() 实际上并未立即开始读取文件，这将会在稍后发生；
// 此函数返回一个 Promise 对象以表示异步读取操作，因此你可以在将来再操作它。
```

> [!note] 关键
> **你能对结果进行操作的确切时刻，完全取决于 Promise 的生命周期是如何进行的。**

##### 11.3.1 Promise 的生命周期

**每个 Promise 都会经历一个短暂的生命周期**：

| 状态 | 说明 |
|---|---|
| **挂起态（pending state）** | **初始状态，表示异步操作尚未结束**；**一个挂起的 Promise 也被认为是未决的（unsettled）** |
| **已完成（fulfilled）** | 异步操作**已成功结束** |
| **已拒绝（rejected）** | 异步操作**未成功结束**，可能是一个错误，或由其他原因导致 |

- **一旦异步操作结束，Promise 就会被认为是已决的（settled）**，并进入上述两种可能状态之一。
- **内部的 `[[PromiseState]]` 属性会被设置为 `"pending"`、`"fulfilled"` 或 `"rejected"`**，以反映状态；**该属性并未在 Promise 对象上被暴露出来，因此你无法以编程方式判断 Promise 到底处于哪种状态**。
- **不过你可以使用 `then()` 方法在 Promise 的状态改变时执行一些特定操作。**

**`then()` 方法**：

| 要点 | 说明 |
|---|---|
| 存在性 | **`then()` 在所有的 Promise 上都存在** |
| 参数 | **接受两个参数**——**第一个是 Promise 被完成时要调用的函数**（**与异步操作关联的任何附加数据都会被传入**）；**第二个是 Promise 被拒绝时要调用的函数**（**会被传入与拒绝相关联的任何附加数据**） |
| **thenable 定义** | **用这种方式实现 `then()` 方法的任何对象都被称为一个 thenable**——**所有的 Promise 都是 thenable，反之则未必成立** |
| 参数可选 | **传递给 `then()` 的两个参数都是可选的**，因此**你可以监听完成与拒绝的任意组合形式** |
| `catch()` | **行为等同于只传递拒绝处理函数给 `then()`** |

```js
let promise = readFile("example.txt");
promise.then(function(contents) {
    // 完成
    console.log(contents);
}, function(err) {
    // 拒绝
    console.error(err.message);
});

promise.then(function(contents) {
    console.log(contents);
});
promise.catch(function(err) {
    console.error(err.message);
});
// 以下二者功能等效：
// promise.catch(fn)  ≡  promise.then(null, fn)
```

> [!note] 相比事件与回调的优势
> **此系统要优于事件与回调函数，因为它让操作是成功还是失败变得完全清晰**——**事件模式倾向于在出错时不被触发，而在回调模式中你必须始终记得检查错误参数**。

> [!warning] 易错点（重要）
> **若你未给 Promise 附加拒绝处理函数，所有的错误就会静默发生**——**建议始终附加一个拒绝处理函数，即使该处理程序只是用于打印错误日志**。

| 其他要点 | 说明 |
|---|---|
| **迟到的处理函数** | **即使完成或拒绝处理函数在 Promise 已经被解决之后才添加到作业队列，它们仍然会被执行**——**这允许你随时添加新的完成或拒绝处理函数，并保证它们会被调用** |
| 作业队列 | **每次调用 `then()` 或 `catch()` 都会创建一个新的作业**，它会在 Promise 已决议时被执行；**但这些作业最终会进入一个完全为 Promise 保留的作业队列**——**这个独立队列的确切细节对于理解如何使用 Promise 是不重要的**，你只需理解作业队列通常来说是如何工作的 |

##### 11.3.2 创建未决的 Promise

**新的 Promise 使用 `Promise` 构造器来创建**；**构造器接受单个参数：一个被称为执行器（executor）的函数**，包含初始化 Promise 的代码；**该执行器会被传递两个名为 `resolve()` 与 `reject()` 的函数作为参数**。

| 函数 | 含义 |
|---|---|
| `resolve()` | **在执行器成功结束时被调用**，用于示意**该 Promise 已经准备好被决议（resolved）** |
| `reject()` | 表明**执行器的操作已失败** |

```js
// Node.js 示例
let fs = require("fs");
function readFile(filename) {
    return new Promise(function(resolve, reject) {
        // 触发异步操作
        fs.readFile(filename, { encoding: "utf8" }, function(err, contents) {
            if (err) {
                reject(err);
                return;
            }
            resolve(contents);
        });
    });
}
let promise = readFile("example.txt");
promise.then(function(contents) {
    console.log(contents);           // 完成
}, function(err) {
    console.error(err.message);      // 拒绝
});
```

> [!note] 包装关系
> **Node.js 原生的 `fs.readFile()` 异步调用被包装在一个 Promise 中**——**执行器要么传递错误对象给 `reject()`，要么传递文件内容给 `resolve()`**。

> [!warning] 易错点：执行器同步执行，处理函数异步执行
> **Promise 的执行器会立即执行，早于源代码中在其之后的任何代码。**
> ```js
> let promise = new Promise(function(resolve, reject) {
>     console.log("Promise");
>     resolve(42);
> });
> promise.then(function(value) {
>     console.log(value);
> });
> console.log("Hi!");
> // 输出顺序：Promise → Hi! → 42
> ```
> **尽管对 `then()` 的调用出现在 `console.log("Hi!")` 之前，它实际上稍后才会执行**（与执行器中的 `"Promise"` 不同）——**因为完成处理函数与拒绝处理函数总是会在执行器的操作结束后被添加到作业队列的尾部**。
> **调用 `resolve()` 触发了一个异步操作**：传递给 `then()` 与 `catch()` 的函数会**异步地被执行**，并且**也被添加到了作业队列（先进队列再执行）**。

##### 11.3.3 创建已决的 Promise

> [!note] 取舍
> **基于 Promise 执行器行为的动态本质，`Promise` 构造器就是创建未决的 Promise 的最好方式**；但若你想让一个 Promise **代表一个已知的值**，那么**安排一个单纯传值给 `resolve()` 的作业并没有意义**——**有两种方法可使用指定值来创建已决的 Promise**。

###### 11.3.3.1 使用 Promise.resolve()

**`Promise.resolve()` 接受单个参数并返回一个处于完成态的 Promise**——**这意味着没有任何作业调度会发生**，并且**你需要向 Promise 添加一个或更多的完成处理函数来提取这个参数值**。

```js
let promise = Promise.resolve(42);
promise.then(function(value) {
    console.log(value);        // 42
});
```

> [!note] 结论
> **若一个拒绝处理函数被添加到此 Promise，该拒绝处理函数将永不会被调用，因为此 Promise 绝不可能再是拒绝态。**

###### 11.3.3.2 使用 Promise.reject()

**`Promise.reject()` 创建一个已拒绝的 Promise**——**像 `Promise.resolve()` 一样工作，区别是被创建的 Promise 处于拒绝态**。

```js
let promise = Promise.reject(42);
promise.catch(function(value) {
    console.log(value);        // 42
});
```

> [!note] 结论
> **任何附加到这个 Promise 的拒绝处理函数都将会被调用，而完成处理函数则不会执行。**

> [!warning] 易错点：传入 Promise 时的行为
> **若你传递一个 Promise 给 `Promise.resolve()` 或 `Promise.reject()`：**
> - **对挂起态或完成态的 Promise 使用 `Promise.resolve()` 没问题，会返回原 Promise**；
> - **对拒绝态的 Promise 使用 `Promise.reject()` 也没问题**；
> - **而除此之外的情况全都会在原 Promise 上包装出一个新的 Promise**。

###### 11.3.3.3 非 Promise 的 Thenable

**`Promise.resolve()` 与 `Promise.reject()` 都能接受非 Promise 的 thenable 作为参数**——**当传入了非 Promise 的 thenable 时，这些方法会创建一个新的 Promise，此 Promise 会在 `then()` 函数之后被调用**。

**判定标准**：**当一个对象拥有一个能接受 `resolve` 与 `reject` 参数的 `then()` 方法，该对象就会被认为是一个非 Promise 的 thenable**。

```js
let thenable = {
    then: function(resolve, reject) {
        resolve(42);
    }
};
let p1 = Promise.resolve(thenable);
p1.then(function(value) {
    console.log(value);        // 42
});

// 创建一个已拒绝的 Promise
let thenable2 = {
    then: function(resolve, reject) {
        reject(42);
    }
};
let p2 = Promise.resolve(thenable2);
p2.catch(function(value) {
    console.log(value);        // 42
});
```

> [!note] 机制
> **`Promise.resolve()` 调用了 `thenable.then()`，以确定这个 thenable 的 Promise 状态**：由于 `resolve(42)` 在 `thenable.then()` 内部被调用，这个 thenable 的 Promise 状态就被设为已完成；**一个名为 `p1` 的新 Promise 被创建为完成态，并从 thenable 中接收到值（42）**，于是 `p1` 的完成处理函数就接收到 42。

> [!tip] 为什么要有这个功能（重要）
> **在 Promise 被引入 ES6 之前，许多库都使用了 thenable，因此将 thenable 转换为正规 Promise 的能力就非常重要了，能对之前已存在的库提供向下兼容。**
> **当你不能确定一个对象是否是 Promise 时，将该对象传递给 `Promise.resolve()` 或 `Promise.reject()`（取决于你的预期结果）是能找出的最好方式——因为传入真正的 Promise 只会被直接传递出来，并不会被修改**（但请注意前面译注提到的特殊情况）。

##### 11.3.4 执行器错误

**如果在执行器内部抛出了错误，那么 Promise 的拒绝处理函数就会被调用。**

```js
let promise = new Promise(function(resolve, reject) {
    throw new Error("Explosion!");
});
promise.catch(function(err) {
    console.log(err.message);      // "Explosion!"
});

// 等价于显式 try-catch
let promise2 = new Promise(function(resolve, reject) {
    try {
        throw new Error("Explosion!");
    } catch (ex) {
        reject(ex);
    }
});
```

> [!note] 机制
> **此处在每个执行器之内并没有显式的 try-catch，因此错误就被捕捉并传递给了拒绝处理函数**——**执行器处理程序捕捉了抛出的任何错误，以简化这种常见处理**。

> [!warning] 易错点
> **但在执行器内抛出的错误仅当存在拒绝处理函数时才会被报告，否则这个错误就会被隐瞒。**
> **这在开发者早期使用 Promise 的时候是一个问题，但 JS 环境通过提供钩子（hook）来捕捉被拒绝的 Promise，从而解决了此问题**（见 11.4）。

#### 11.4 全局的 Promise 拒绝处理

**Promise 最有争议的方面之一**：**当一个 Promise 被拒绝时若缺少拒绝处理函数，就会静默失败。**
**由于 Promise 的本质，判断一个 Promise 的拒绝是否已被处理并不直观**——**无论 Promise 是否已被解决，你都可以在任何时候调用 `then()` 或 `catch()` 并使它们正确工作，这导致很难准确知道一个 Promise 何时会被处理**（例：Promise 被立刻拒绝，但后来才被处理）。

##### 11.4.1 Node.js 的拒绝处理

**在 Node.js 中，`process` 对象上存在两个关联到 Promise 的拒绝处理的事件**——**这两个事件旨在共同帮助识别已被拒绝但未曾被处理的 Promise**：

| 事件 | 参数 | 触发时机 |
|---|---|---|
| **`unhandledRejection`** | **① 拒绝原因（常常是一个错误对象）；② 已被拒绝的 Promise** | Promise 被拒绝但未附加拒绝处理函数 |
| **`rejectionHandled`** | **只有一个参数：已被拒绝的 Promise** | **在拒绝处理函数最终被调用时触发** |

```js
let rejected;
process.on("unhandledRejection", function(reason, promise) {
    console.log(reason.message);            // "Explosion!"
    console.log(rejected === promise);      // true
});
rejected = Promise.reject(new Error("Explosion!"));
```

```js
let rejected;
process.on("rejectionHandled", function(promise) {
    console.log(rejected === promise);      // true
});
rejected = Promise.reject(new Error("Explosion!"));
// 等待，之后再附加拒绝处理函数
setTimeout(function() {
    rejected.catch(function(value) {
        console.log(value.message);         // "Explosion!"
    });
}, 1000);
```

> [!warning] 易错点：`rejectionHandled` 何时不触发
> **若在 `rejected` 被创建后直接将拒绝处理函数附加到它上面，那么此事件就不会被触发**——**因为立即附加的拒绝处理函数在 `rejected` 被创建的事件循环的同一个轮次内就会被调用，这样 `rejectionHandled` 就不会起作用**。

**正确追踪未被处理的拒绝**：使用 `rejectionHandled` 与 `unhandledRejection` 保持一个列表，之后等待一段时间再检查。

```js
let possiblyUnhandledRejections = new Map();

process.on("unhandledRejection", function(reason, promise) {
    possiblyUnhandledRejections.set(promise, reason);
});
process.on("rejectionHandled", function(promise) {
    possiblyUnhandledRejections.delete(promise);
});
setInterval(function() {
    possiblyUnhandledRejections.forEach(function(reason, promise) {
        console.log(reason.message ? reason.message : reason);
        // 做点别的事情来处理这些拒绝
    });
    possiblyUnhandledRejections.clear();
}, 60000);
```

> [!note] 关键设计点
> **此例使用了一个 `Map` 而不是 Weak Map**——**这是因为你需要定期检查此 Map 来查看哪些 Promise 存在，而这是使用 Weak Map 所无法做到的**（Weak Map 无法枚举、没有 `size`、没有 `forEach`，见第 7 章）。

##### 11.4.2 浏览器的拒绝处理

**浏览器同样能触发两个事件，来帮助识别未处理的拒绝**——**这两个事件会被 `window` 对象触发，并完全等效于 Node.js 的相关事件**。

| 差异 | Node.js 实现 | 浏览器实现 |
|---|---|---|
| 事件参数 | **传递分离的参数给事件处理函数** | **事件处理函数只会接收到包含下列属性的一个对象** |
| 属性 | — | **① `type`（事件名）；② `reason`（拒绝值，两种事件中都可用）；③ `promise`** |

```js
let rejected;
window.onunhandledrejection = function(event) {
    console.log(event.type);                 // "unhandledrejection"
    console.log(event.reason.message);       // "Explosion!"
    console.log(rejected === event.promise); // true
};
window.onrejectionhandled = function(event) {
    console.log(event.type);                 // "rejectionhandled"
    console.log(event.reason.message);       // "Explosion!"
    console.log(rejected === event.promise); // true
};
rejected = Promise.reject(new Error("Explosion!"));
```

> [!note] 浏览器版追踪器
> **以下代码在浏览器中追踪未被处理的拒绝，与 Node.js 的代码非常相似**——同样用 `Map`（不能用 Weak Map）：
> ```js
> let possiblyUnhandledRejections = new Map();
> window.onunhandledrejection = function(event) {
>     possiblyUnhandledRejections.set(event.promise, event.reason);
> };
> window.onrejectionhandled = function(event) {
>     possiblyUnhandledRejections.delete(event.promise);
> };
> setInterval(function() {
>     possiblyUnhandledRejections.forEach(function(reason, promise) {
>         console.log(reason.message ? reason.message : reason);
>     });
>     possiblyUnhandledRejections.clear();
> }, 60000);
> ```

#### 11.5 串联 Promise

> [!abstract] 核心
> **Promise 貌似不过是个对组合使用回调函数与 `setTimeout()` 函数的增量改进，然而 Promise 的内容远比表面上所看到的更多**——**存在多种方式将 Promise 串联在一起，以完成更复杂的异步行为**。
> **每次对 `then()` 或 `catch()` 的调用实际上创建并返回了另一个 Promise**，**仅当前一个 Promise 被完成或拒绝时，后一个 Promise 才会被决议**。

```js
let p1 = new Promise(function(resolve, reject) {
    resolve(42);
});
p1.then(function(value) {
    console.log(value);          // 42
}).then(function() {
    console.log("Finished");     // "Finished"
});

// 无串联版本（等价）：p1.then() 的结果存在 p2 中，随后 p2.then() 被调用
let p2 = p1.then(function(value) {
    console.log(value);
});
p2.then(function() {
    console.log("Finished");
});
// 注意：p2.then() 也返回了一个 Promise，本例只是未使用此 Promise
```

##### 11.5.1 捕获错误

**Promise 链允许你捕获前一个 Promise 的完成或拒绝处理函数中发生的错误**。

```js
let p1 = new Promise(function(resolve, reject) {
    resolve(42);
});
p1.then(function(value) {
    throw new Error("Boom!");
}).catch(function(error) {
    console.log(error.message);   // "Boom!"
});
```

| 要点 | 说明 |
|---|---|
| 抛出位置 | **完成处理函数中抛出的错误**会被链上的后续拒绝处理函数捕获 |
| **拒绝处理函数抛错** | **情况也是一样**——**若一个拒绝处理函数抛出了错误，也会被后续的拒绝处理函数捕获** |
| **最佳实践** | **为了确保能正确处理任意可能发生的错误，应当始终在 Promise 链尾部添加拒绝处理函数** |

##### 11.5.2 在 Promise 链中返回值

**Promise 链的另一重要方面是能从一个 Promise 传递数据给下一个 Promise**——**你可以指定完成处理函数的返回值，以便沿着链继续传递数据**。

```js
let p1 = new Promise(function(resolve, reject) {
    resolve(42);
});
p1.then(function(value) {
    console.log(value);      // "42"
    return value + 1;
}).then(function(value) {
    console.log(value);      // "43"
});
```

**拒绝处理函数也能返回值**——**该值会被用于完成下一个 Promise**。

```js
let p1 = new Promise(function(resolve, reject) {
    reject(42);
});
p1.catch(function(value) {
    console.log(value);      // "42"
    return value + 1;
}).then(function(value) {
    console.log(value);      // "43" —— 链被恢复了
});
```

> [!note] 关键结论
> **若有必要，一个 Promise 的失败可以通过传递返回值来恢复整个 Promise 链。**

##### 11.5.3 在 Promise 链中返回 Promise

**若返回的是一个 Promise，那么需要采取一个额外步骤来决定如何处理。**

```js
let p1 = new Promise(function(resolve, reject) {
    resolve(42);
});
let p2 = new Promise(function(resolve, reject) {
    resolve(43);
});
p1.then(function(value) {
    console.log(value);      // 42
    return p2;               // 返回一个已决议的 Promise
}).then(function(value) {
    console.log(value);      // 43
});

// 等价写法：清楚说明第二个完成处理函数是附加到 p3 而不是 p2
let p3 = p1.then(function(value) {
    console.log(value);      // 42
    return p2;
});
p3.then(function(value) {
    console.log(value);      // 43
});
```

> [!warning] 易错点（细微但重要）
> **关于此模式需认识的首要重点是：第二个完成处理函数并未被添加到 `p2` 上，而是被添加到第三个 Promise。**
> **正因为此，若 `p2` 被拒绝，则第二个完成处理函数就不会被调用**（此时需要附加拒绝处理函数）：
> ```js
> let p2 = new Promise(function(resolve, reject) {
>     reject(43);          // p2 被拒绝
> });
> p1.then(function(value) {
>     console.log(value);  // 42
>     return p2;
> }).catch(function(value) {
>     console.log(value);  // 43 —— 需要 catch 才能接住
> });
> ```

| 其他要点 | 说明 |
|---|---|
| 执行器时机不变 | **从完成或拒绝处理函数中返回 thenable，不会对 Promise 执行器何时被执行有所改变**——**第一个被定义的 Promise 将会首先运行它的执行器，接下来才轮到第二个 Promise 的执行器执行，以此类推** |
| 本质 | **返回 thenable 只是让你能在 Promise 结果之外定义附加响应** |
| **推迟技巧** | **你能通过在完成处理函数中创建一个新的 Promise，来推迟完成处理函数的执行** |

```js
let p1 = new Promise(function(resolve, reject) {
    resolve(42);
});
p1.then(function(value) {
    console.log(value);   // 42
    // 创建一个新的 Promise
    let p2 = new Promise(function(resolve, reject) {
        resolve(43);
    });
    return p2;
}).then(function(value) {
    console.log(value);   // 43 —— 直到 p2 被完成之后才执行
});
```

> [!tip] 何时用
> **若你想等待前面的 Promise 被解决，之后才去触发另一个 Promise，那么这种模式就非常有用。**

#### 11.6 响应多个 Promise

##### 11.6.1 Promise.all() 方法

**`Promise.all()` 接收单个可迭代对象（如数组）作为参数，并返回一个 Promise**；**这个可迭代对象的元素都是 Promise**，**只有在它们都完成后，所返回的 Promise 才会被完成**。

```js
let p1 = new Promise(function(resolve, reject) { resolve(42); });
let p2 = new Promise(function(resolve, reject) { resolve(43); });
let p3 = new Promise(function(resolve, reject) { resolve(44); });

let p4 = Promise.all([p1, p2, p3]);
p4.then(function(value) {
    console.log(Array.isArray(value));   // true
    console.log(value[0]);               // 42
    console.log(value[1]);               // 43
    console.log(value[2]);               // 44
});
```

| 要点 | 说明 |
|---|---|
| 结果 | **是一个包含每个决议值（42、43、44）的数组** |
| **顺序（必考）** | **这些值的存储顺序保持了待决议的 Promise 的顺序（与完成的先后顺序无关）**——因此**你可以将结果匹配到每个 Promise** |
| **任一被拒绝** | **那么方法所返回的 Promise 就会立刻被拒绝，而不必等待其他的 Promise 结束**（**它们仍然会各自结束执行，只是 `p4` 不等它们**） |
| **拒绝值** | **拒绝处理函数总会接收到单个值，而不是一个数组**——**该值就是被拒绝的 Promise 所返回的拒绝值** |

```js
let p2 = new Promise(function(resolve, reject) { reject(43); });
let p4 = Promise.all([p1, p2, p3]);
p4.catch(function(value) {
    console.log(value);   // 43 —— 单个值，不是数组
});
```

##### 11.6.2 Promise.race() 方法

**`Promise.race()` 提供了监视多个 Promise 的一个稍微不同的方法**——**也接受一个包含需监视的 Promise 的可迭代对象，并返回一个新的 Promise**，但**一旦来源 Promise 中有一个被解决，所返回的 Promise 就会立刻被解决**。

```js
let p1 = Promise.resolve(42);
let p2 = new Promise(function(resolve, reject) { resolve(43); });
let p3 = new Promise(function(resolve, reject) { resolve(44); });

let p4 = Promise.race([p1, p2, p3]);
p4.then(function(value) {
    console.log(value);   // 42
});
```

| 要点 | 说明 |
|---|---|
| 机制 | **传递给 `Promise.race()` 的 Promise 确实在进行赛跑，看哪一个首先被解决** |
| 胜负 | **若胜出的 Promise 是被完成，则返回的新 Promise 也会被完成**；**胜出的 Promise 若是被拒绝，则新 Promise 也会被拒绝** |

```js
let p1 = new Promise(function(resolve, reject) {
    setTimeout(function() { resolve(42); }, 100);
});
let p2 = Promise.reject(43);      // 立刻被拒绝
let p3 = new Promise(function(resolve, reject) { resolve(44); });
let p4 = Promise.race([p1, p2, p3]);
p4.catch(function(value) {
    console.log(value);   // 43
});
```

#### 11.7 继承 Promise

**你可将一个 Promise 用作派生类的基类**——**这允许你自定义变异的 Promise，在内置 Promise 的基础上扩展功能**。

```js
class MyPromise extends Promise {
    // 使用默认的构造器
    success(resolve, reject) {
        return this.then(resolve, reject);
    }
    failure(reject) {
        return this.catch(reject);
    }
}
let promise = new MyPromise(function(resolve, reject) {
    resolve(42);
});
promise.success(function(value) {
    console.log(value);            // 42
}).failure(function(value) {
    console.log(value);
});
```

| 要点 | 说明 |
|---|---|
| 自定义方法 | **`success()` 方法模拟了 `resolve()`，`failure()` 方法则模拟了 `reject()`**（本质是对 `then()` / `catch()` 的封装） |
| **静态方法继承** | **由于静态方法被继承了，`MyPromise.resolve()`、`MyPromise.reject()`、`MyPromise.race()` 与 `MyPromise.all()` 在派生的 Promise 上都可用** |
| **行为差异** | **后两个方法（`race()` 与 `all()`）的行为等同于内置的方法，但前两个方法（`resolve()` 与 `reject()`）则有轻微的不同** |

> [!warning] 易错点
> 派生类的 `resolve()` / `reject()` **与内置的略有不同**——它们会返回 **`MyPromise` 实例**而非 `Promise` 实例（这与第 9 章 9.9.5 的 **`Symbol.species`** 机制直接相关）。

> [!question] 自测
> 1. 作业队列与事件循环分别是什么？为什么单线程还需要它们？
> 2. 宏观任务队列与微观任务队列各包含什么？事件循环读取它们的顺序是什么？
> 3. Promise 有哪三种状态？`[[PromiseState]]` 能否被程序读取？
> 4. 什么是 thenable？所有的 Promise 都是 thenable 吗？反之呢？
> 5. 执行器里的代码是同步还是异步执行的？`then()` 的回调呢？
> 6. 为什么追踪未处理拒绝的列表要用 `Map` 而不是 Weak Map？
> 7. `Promise.all()` 的结果数组顺序由什么决定？被拒绝时 `catch` 收到什么？
> 8. 在链中返回 Promise 时，后续的 `then` 是附加在哪个 Promise 上的？

---

### 第12章 代理与反射接口

> [!tip] 本章定位
> **Proxy 是元编程的入口**：把"JS 引擎的内部能力"开放出来，让你拦截对象的底层操作。
> 全章骨架：**动机（数组问题）→ 概念（`Proxy` / 陷阱 / `Reflect`）→ 逐陷阱展开（set / get / has / deleteProperty / 原型 / 可扩展性 / 属性描述符 / apply / construct）→ 三个实战（验证参数、调用构造器无须 new、可撤销代理）**。
> 必背：**每个陷阱函数在 `Reflect` 上都有一个同名同参的方法；陷阱不写就走默认行为；返回值不对会抛"运行时"错误**。

#### 12.1 数组的问题

**在 ES6 之前，JS 的数组对象拥有特定的行为方式，无法被开发者在自定义对象中进行模拟**：

```js
let colors = ["red", "green", "blue"];
console.log(colors.length);   // 3

colors[3] = "black";
console.log(colors.length);   // 4 —— 给元素赋值影响了 length

colors.length = 2;
console.log(colors.length);   // 2
console.log(colors[3]);       // undefined —— 修改 length 移除了最末两个元素
```

| 要点 | 说明 |
|---|---|
| 行为一 | **当你给数组元素赋值时，数组的 `length` 属性会受到影响** |
| 行为二 | **你也可以通过修改 `length` 属性来变更数组的元素**——**设置 `length` 为 2 会移除数组的最末两个元素，从而只保留起始处的两个元素** |
| **ES5** | **开发者无法模拟实现这种行为** |
| **ES6** | **代理的出现改变了这种情况** |

#### 12.2 代理与反射是什么？

| 概念 | 说明 |
|---|---|
| **`new Proxy()`** | **创建一个代理用来替代另一个对象（被称为目标）**；**这个代理对目标对象进行了虚拟**，因此**该代理与该目标对象表面上可以被当作同一个对象来对待** |
| **拦截** | **代理允许你拦截在目标对象上的底层操作，而这原本是 JS 引擎的内部能力**；拦截行为使用了一个**能够响应特定操作的函数（被称为陷阱 trap）** |
| **`Reflect`（反射接口）** | **被 `Reflect` 对象所代表的反射接口，是给底层操作提供默认行为的方法的集合**，这些操作是能够被代理重写的 |
| **一一对应** | **每个代理陷阱都有一个对应的反射方法**——**每个方法都与对应的陷阱函数同名，并且接收的参数也与之一致** |

> [!note] 核心关系
> **每个陷阱函数都可以重写 JS 对象的一个特定内置行为，允许你拦截并修改它。**
> **如果你仍然需要使用原先的内置行为，则可使用对应的反射接口方法。**
> **一旦创建了代理，你就能清晰了解代理与反射接口之间的关系。**

#### 12.3 创建一个简单的代理

**`Proxy` 构造器需要传递两个参数**：**① 目标对象；② 一个处理器（handler）——后者是定义了一个或多个陷阱函数的对象**。
**如果未提供陷阱函数，代理会对所有操作采取默认行为。**

```js
let target = {};
let proxy = new Proxy(target, {});      // 仅进行传递的代理（无陷阱）

proxy.name = "proxy";
console.log(proxy.name);      // "proxy"
console.log(target.name);     // "proxy" —— target 上也创建了

target.name = "target";
console.log(proxy.name);      // "target"
console.log(target.name);     // "target"
```

> [!note] 要点
> 该例中的 `proxy` 对象**将所有操作直接传递给 `target` 对象**。
> 当 `proxy.name` 被赋值为 `"proxy"` 时，**`target.name` 属性也同时被创建**——**代理对象 `proxy` 自身其实并没有存储该属性，它只是简单将值传递给 `target`**。
> 同样，**`proxy.name` 与 `target.name` 的属性值总是相等**，因为**它们都指向 `target.name`**——这意味着**为 `target.name` 设置一个新值会在 `proxy.name` 上反映出相同的改变**。

#### 12.4 使用 set 陷阱函数验证属性值

**需求**：创建一个对象，**要求其属性值只能是数值**——**每个新增属性都要被验证，并且在属性值不为数值类型时应当抛出错误**。

**`set` 陷阱函数接受四个参数**：

| 参数 | 含义 |
|---|---|
| `trapTarget` | 属性将被设置的对象（即代理的目标） |
| `key` | 需要写入的属性的键（字符串或符号） |
| `value` | 需要写入的属性的值 |
| `receiver` | 操作发生的对象（通常是代理） |

- **`Reflect.set()` 是 `set` 陷阱函数对应的反射方法，同时也是 set 操作的默认行为**；**它与 `set` 陷阱一样接受这四个参数**，从而**能在陷阱函数内部被方便使用**。
- **该陷阱函数需要在属性被设置完成的情况下返回 `true`，否则就要返回 `false`**；**`Reflect.set()` 也会基于操作是否成功而返回相应的结果**。

```js
let target = {
    name: "target"
};
let proxy = new Proxy(target, {
    set(trapTarget, key, value, receiver) {
        // 忽略已有属性，避免影响它们
        if (!trapTarget.hasOwnProperty(key)) {
            if (isNaN(value)) {
                throw new TypeError("Property must be a number.");
            }
        }
        // 添加属性
        return Reflect.set(trapTarget, key, value, receiver);
    }
});

// 添加一个新属性
proxy.count = 1;
console.log(proxy.count);    // 1
console.log(target.count);   // 1

// 由于目标已有 name 属性，因此可以赋值
proxy.name = "proxy";
console.log(proxy.name);     // "proxy"
console.log(target.name);    // "proxy"

// 抛出错误
proxy.anotherName = "proxy"; // TypeError: Property must be a number.
```

> [!note] 执行解析
> 当执行 `proxy.count = 1` 时，`set` 陷阱函数被调用：**`trapTarget` 等于 `target` 对象，`key` 是字符串 `"count"`，`value` 是 1，`receiver` 是 `proxy`**。
> **`target` 上尚不存在名为 `count` 的属性**，因此代理把 `value` 传给 `isNaN()` 验证；**若结果是 NaN 表示不是数值，需要抛出错误**；验证通过后，**代理使用一致的四个参数去调用 `Reflect.set()`，从而创建了新属性**。

#### 12.5 使用 get 陷阱函数进行对象外形验证

**JS 有趣但有时令人困惑的特性之一**：**读取对象不存在的属性时并不会抛出错误，而会把 `undefined` 当作该属性的值**。

```js
let target = {};
console.log(target.name);   // undefined —— 不报错
```

**对象外形（Object Shape）**：**指的是对象已有的属性与方法的集合**；**JS 引擎使用对象外形来进行代码优化，经常会创建一些类来表示对象**。

**`get` 陷阱函数接受三个参数**：

| 参数 | 含义 |
|---|---|
| `trapTarget` | 属性被读取的对象（即代理的目标） |
| `key` | 需要读取的属性的键（字符串或符号） |
| `receiver` | 操作发生的对象（通常是代理） |

- **由于该属性验证只须在读取属性时被触发，因此只要使用 `get` 陷阱函数**——**它会在读取属性时被调用，即使该属性在对象中并不存在**。
- **`Reflect.get()` 同样接收这三个参数，并且默认会返回属性的值**。

```js
let proxy = new Proxy({}, {
    get(trapTarget, key, receiver) {
        // 注意：这里用 receiver 而不是 trapTarget
        if (!(key in receiver)) {
            throw new TypeError("Property " + key + " doesn't exist.");
        }
        return Reflect.get(trapTarget, key, receiver);
    }
});

// 添加属性，程序正常运作
proxy.name = "proxy";
console.log(proxy.name);   // "proxy"

// 不存在的属性抛出错误
console.log(proxy.nme);    // TypeError: Property nme doesn't exist.
```

> [!warning] 易错点：为什么用 `receiver` 而不是 `trapTarget` 做 `in` 判断
> `get` 陷阱函数**使用 `in` 运算符来判断 `receiver` 对象上是否已存在对应属性**。
> **`receiver` 并没有使用 `trapTarget`，而是用了 `in`，这是因为 `receiver` 本身就是拥有一个 `has` 陷阱函数的代理对象**——**在此处使用 `trapTarget` 会跳过 `has` 陷阱函数，并可能给你一个错误的结果**。
> **如果查找的属性不存在，就抛出错误；否则执行默认行为。**

#### 12.6 使用 has 陷阱函数隐藏属性

**`in` 运算符**：用于判断指定对象中是否存在某个属性；**如果对象的属性名与指定的字符串或符号值相匹配，`in` 应当返回 `true`**，**无论该属性是对象自身的属性还是其原型的属性**。

**`has` 陷阱函数**：**会在使用 `in` 运算符的情况下被调用**，**并被传入两个参数**：

| 参数 | 含义 |
|---|---|
| `trapTarget` | 属性被读取的对象（即代理的目标） |
| `key` | 需要检查的属性的键（字符串或符号） |

**`Reflect.has()` 接受相同的参数，并向 `in` 运算符返回默认响应结果。**

```js
let target = {
    name: "target",
    value: 42
};
let proxy = new Proxy(target, {
    has(trapTarget, key) {
        if (key === "value") {
            return false;      // 隐藏 value
        } else {
            return Reflect.has(trapTarget, key);
        }
    }
});

console.log("value" in proxy);      // false —— 被隐藏了
console.log("name" in proxy);       // true
console.log("toString" in proxy);   // true —— 原型上的属性
```

> [!note] 要点
> **使用 `has` 陷阱函数以及 `Reflect.has()`，允许你修改部分属性在接受 `in` 检测时的行为，但保留其他属性的默认行为。**
> **虽然 `value` 属性确实存在于目标对象中，但 `in` 运算符会对该属性返回 `false`；其他的属性（`name` 与 `toString`）则会正确地返回 `true`。**

#### 12.7 使用 deleteProperty 陷阱函数避免属性被删除

**`delete` 运算符**：**能够从指定对象上删除一个属性，在删除成功时返回 `true`，否则返回 `false`**。
**如果试图用 `delete` 删除一个不可配置的属性，在严格模式下将会抛出错误；而非严格模式下只是单纯返回 `false`。**

```js
let target = {
    name: "target",
    value: 42
};
Object.defineProperty(target, "name", { configurable: false });
console.log("value" in target);   // true
let result1 = delete target.value;
console.log(result1);             // true
console.log("value" in target);   // false

// 严格模式下删除不可配置属性会抛错
let result2 = delete target.name; // （非严格模式）false
```

**`deleteProperty` 陷阱函数**：**会在使用 `delete` 运算符删除对象属性时被调用**，**并被传入两个参数**：

| 参数 | 含义 |
|---|---|
| `trapTarget` | 属性将被删除的对象（即代理的目标） |
| `key` | 需要删除的属性的键（字符串或符号） |

```js
let target = {
    name: "target",
    value: 42
};
let proxy = new Proxy(target, {
    deleteProperty(trapTarget, key) {
        if (key === "value") {
            return false;      // 不允许删除 value
        } else {
            return Reflect.deleteProperty(trapTarget, key);
        }
    }
});
console.log(delete proxy.value);   // false —— 删除被拒绝
console.log("value" in proxy);     // true
```

#### 12.8 原型代理的陷阱函数

**代理允许你通过 `setPrototypeOf` 与 `getPrototypeOf` 陷阱函数来拦截这两个方法的操作**；**由于存在两个陷阱函数与原型代理相关联，因此分别有一组方法对应着每个陷阱函数**。

| 陷阱 / 方法 | 参数 |
|---|---|
| **`setPrototypeOf` 陷阱** | **接受三个参数**：`trapTarget`（需要设置原型的对象）、`proto`（需使用的原型，即新原型对象）、`receiver`（实际发生操作的对象） |
| `Object.setPrototypeOf()` / `Reflect.setPrototypeOf()` | **会被传入相同的参数** |
| **`getPrototypeOf` 陷阱** | **只接受 `trapTarget` 参数** |
| `Object.getPrototypeOf()` / `Reflect.getPrototypeOf()` | 同样只接受该参数 |

##### 12.8.1 原型代理的陷阱函数如何工作

| 陷阱 | 返回值要求 |
|---|---|
| **`getPrototypeOf`** | **返回值必须是一个对象或者 `null`**——**其他任何类型的返回值都会引发"运行时"错误**。对于返回值的检测**确保了 `Object.getPrototypeOf()` 会返回预期的结果** |
| **`setPrototypeOf`** | **必须在操作没有成功的情况下返回 `false`**，这样会**让 `Object.setPrototypeOf()` 抛出错误**；**若返回值不是 `false`，则 `Object.setPrototypeOf()` 就会认为操作已成功** |

```js
let target = {};
let proxy = new Proxy(target, {
    getPrototypeOf(trapTarget) {
        return null;                  // 隐藏原型
    },
    setPrototypeOf(trapTarget, proto) {
        return false;                 // 禁止修改原型
    }
});

let targetProto = Object.getPrototypeOf(target);
let proxyProto = Object.getPrototypeOf(proxy);
console.log(targetProto === Object.prototype);   // true
console.log(proxyProto === Object.prototype);    // false
console.log(proxyProto);                         // null —— 陷阱生效

// 对 target 成功，对 proxy 抛错
Object.setPrototypeOf(target, {});               // 成功
Object.setPrototypeOf(proxy, {});                // 抛出错误
```

> [!note] 差异凸显
> **使用 `target` 调用 `Object.getPrototypeOf()` 会返回一个对象值；而使用 `proxy` 调用该方法会返回 `null`，因为 `getPrototypeOf` 陷阱函数被调用了。**
> 类似地，**使用 `target` 调用 `Object.setPrototypeOf()` 会成功；而由于 `setPrototypeOf` 陷阱的存在，使用 `proxy` 则会引发错误**。

**使用默认行为**：只需调用 `Reflect` 上的相应方法。

```js
let proxy = new Proxy({}, {
    getPrototypeOf(trapTarget) {
        return Reflect.getPrototypeOf(trapTarget);
    },
    setPrototypeOf(trapTarget, proto) {
        return Reflect.setPrototypeOf(trapTarget, proto);
    }
});
```

#### 12.9 对象可扩展性的陷阱函数

| 版本 | 机制 |
|---|---|
| **ES5** | **通过 `Object.preventExtensions()` 与 `Object.isExtensible()` 给对象增加了可扩展性** |
| **ES6** | **通过 `preventExtensions` 与 `isExtensible` 陷阱函数允许代理拦截对于底层对象的方法调用** |

- **这两个陷阱函数都接受名为 `trapTarget` 的单个参数**，此参数**代表方法在哪个对象上被调用**。
- **`isExtensible` 陷阱必须返回一个布尔值用于表明目标对象是否可被扩展**；**`preventExtensions` 陷阱也需要返回一个布尔值，用于表明操作是否已成功**。
- **同时存在 `Reflect.preventExtensions()` 与 `Reflect.isExtensible()` 方法用于实现默认行为**——**这两个方法都返回布尔值，因此可以在对应的陷阱函数内直接使用**。

| 方法 | 说明 |
|---|---|
| **`Object.preventExtensions()`** | **让一个对象变得不可扩展，也就是永远不能再添加新的属性** |
| **`Object.isExtensible()`** | **判断一个对象是否是可扩展的（是否可以在它上面添加新的属性）** |

##### 12.9.1 两个基本范例

**修改默认行为**：如果不想让代理上的 `Object.preventExtensions()` 操作成功，**可以强制 `preventExtensions` 陷阱返回 `false`**。

```js
let target = {};
let proxy = new Proxy(target, {
    preventExtensions(trapTarget) {
        return false;    // 让操作失败
    }
});

Object.preventExtensions(proxy);             // 被有效忽略（不抛错但也不生效）
console.log(Object.isExtensible(proxy));     // true —— 依然可扩展
```

> [!note] 效果
> **对于 `Object.preventExtensions(proxy)` 的调用被有效地忽略了**——**因为 `preventExtensions` 陷阱返回了 `false`，该操作并不会被传递到 `target` 对象上**，于是后面的 **`Object.isExtensible()` 仍然会返回 `true`**。

**默认行为实现**：

```js
let proxy = new Proxy({}, {
    isExtensible(trapTarget) {
        return Reflect.isExtensible(trapTarget);
    },
    preventExtensions(trapTarget) {
        return Reflect.preventExtensions(trapTarget);
    }
});
```

##### 12.9.2 可扩展性的重复方法

**`Object` 与 `Reflect` 在可扩展性方面再次出现了重复的方法**，差异相对小得多：

| 对比 | `Object` 版本 | `Reflect` 版本 |
|---|---|---|
| **`isExtensible()`** | **几乎一样**——**只在接收到的参数不是一个对象时才有例外**：**`Object.isExtensible()` 总是返回 `false`** | **`Reflect.isExtensible()` 会抛出一个错误** |
| **`preventExtensions()`** | **总是将传递给它的参数值作为自身的返回值**，即使该参数不是一个对象 | **会在参数不是对象时抛出错误** |

```js
let result1 = Object.isExtensible(2);    // false
Reflect.isExtensible(2);                 // 抛出错误
let result2 = Object.preventExtensions(2);   // 返回 2
Reflect.preventExtensions(2);            // 抛出错误
```

> [!note] 规律（重要）
> **这种区别与 `Object.getPrototypeOf()` 和 `Reflect.getPrototypeOf()` 之间的区别相似**——**底层功能的方法（`Reflect.*`）与对应的高层方法（`Object.*`）相比，会进行更严格的错误检查**。

#### 12.10 属性描述符的陷阱函数

**背景**：**ES5 最重要的特征之一就是引入了 `Object.defineProperty()` 用于定义属性的特性**——**在 JS 之前的版本中，没有方法可以定义一个访问器属性，也不能让属性变成只读或是不可枚举**；这些特性都能用 `Object.defineProperty()` 实现，**并且可以利用 `Object.getOwnPropertyDescriptor()` 来检索这些特性**。

**代理允许使用 `defineProperty` 与 `getOwnPropertyDescriptor` 陷阱函数来拦截二者的调用**。

| 陷阱 | 参数 | 返回值 |
|---|---|---|
| **`defineProperty`** | **三个参数**：`trapTarget`（需定义属性的对象）、`key`（属性的键）、`descriptor`（属性的描述符对象） | **要求你在操作成功时返回 `true`，否则返回 `false`** |
| **`getOwnPropertyDescriptor`** | **只接受 `trapTarget` 与 `key`** | **返回对应的描述符** |

**`Reflect.defineProperty()` 与 `Reflect.getOwnPropertyDescriptor()` 作为对应方法，接受相同的参数。**

**默认行为实现**：

```js
let proxy = new Proxy({}, {
    defineProperty(trapTarget, key, descriptor) {
        return Reflect.defineProperty(trapTarget, key, descriptor);
    },
    getOwnPropertyDescriptor(trapTarget, key) {
        return Reflect.getOwnPropertyDescriptor(trapTarget, key);
    }
});
```

##### 12.10.1 阻止 Object.defineProperty()

**`defineProperty` 陷阱要求返回一个布尔值用于表示操作是否已成功**——**返回 `true` 时 `Object.defineProperty()` 正常执行；返回 `false` 时 `Object.defineProperty()` 会抛出错误**。

```js
let proxy = new Proxy({}, {
    defineProperty(trapTarget, key, descriptor) {
        if (typeof key === "symbol") {
            return false;      // 阻止定义符号类型的属性
        }
        return Reflect.defineProperty(trapTarget, key, descriptor);
    }
});
Object.defineProperty(proxy, "name", { value: "proxy" });     // 成功
console.log(proxy.name);   // "proxy"
Object.defineProperty(proxy, Symbol("sym"), { value: 1 });    // 抛出错误
```

##### 12.10.2 描述符对象的限制

**为了确保 `Object.defineProperty()` 与 `Object.getOwnPropertyDescriptor()` 的行为一致**：
**① 传递给 `defineProperty` 陷阱函数的描述符对象必须是正规的；② 出于同一原因，`getOwnPropertyDescriptor` 陷阱函数返回的对象也始终需要被验证。**

| 限制 | 说明 |
|---|---|
| **传入 `defineProperty` 的描述符** | **任意对象都能作为 `Object.defineProperty()` 的第三个参数**；然而**传递给 `defineProperty` 陷阱函数的描述符对象，只有 `enumerable`、`configurable`、`value`、`writable`、`get` 与 `set` 这些属性是被许可的** |
| **`getOwnPropertyDescriptor` 的返回值** | **必须是 `null`、`undefined`，或者是一个对象**；**如果返回值是对象，则只允许拥有 `enumerable`、`configurable`、`value`、`writable`、`get` 或 `set` 这些自有属性**——**若包含了不被许可的自有属性，程序会抛出错误** |

```js
let proxy = new Proxy({}, {
    defineProperty(trapTarget, key, descriptor) {
        console.log(descriptor.value);   // "proxy"
        console.log(descriptor.name);    // undefined —— 非标准属性被丢弃
        return Reflect.defineProperty(trapTarget, key, descriptor);
    }
});
Object.defineProperty(proxy, "name", { value: "proxy", name: "custom" });
```

> [!warning] 易错点：描述符对象不是原对象
> **当 `defineProperty` 陷阱被调用时，`descriptor` 对象不会拥有 `name` 属性，却拥有一个 `value` 属性。**
> **这是因为 `descriptor` 对象实际上并不是原先传递给 `Object.defineProperty()` 的第三个参数，而是一个新的对象，其中只包含了被许可的属性（因此 `name` 属性被丢弃了）。**
> **`Reflect.defineProperty()` 同样会忽略描述符上的非标准属性。**

##### 12.10.3 重复的描述符方法

###### 12.10.3.1 defineProperty() 方法

**`Object.defineProperty()` 与 `Reflect.defineProperty()` 几乎一模一样，只是返回值有区别**：

| 方法 | 返回值 |
|---|---|
| **`Object.defineProperty()`** | **返回调用它时的第一个参数** |
| **`Reflect.defineProperty()`** | **操作成功时返回 `true`、失败时返回 `false`** |

> [!note] 实践结论
> **由于 `defineProperty` 代理陷阱需要一个布尔值作为返回值，因此最好在必要时使用 `Reflect.defineProperty()` 来实现默认的行为。**

###### 12.10.3.2 getOwnPropertyDescriptor() 方法

| 方法 | 对基本类型值参数的处理 |
|---|---|
| **`Object.getOwnPropertyDescriptor()`** | **会在接收的第一个参数是一个基本类型值时，将该参数转换为一个对象** |
| **`Reflect.getOwnPropertyDescriptor()`** | **会在第一个参数是基本类型值的时候抛出错误** |

```js
let descriptor1 = Object.getOwnPropertyDescriptor(2, "name");
console.log(descriptor1);   // undefined —— 2 被转换为对象，该对象不含 name 属性

Reflect.getOwnPropertyDescriptor(2, "name");   // 抛出错误
```

> [!note] 解释
> **`Object.getOwnPropertyDescriptor()` 返回了 `undefined`，因为它将 2 转换为对象，转换后的对象并不包含 `name` 属性**，而**返回 `undefined` 是指定属性名在目标对象中不存在时的标准行为**。
> **然而 `Reflect.getOwnPropertyDescriptor()` 立刻抛出了错误，因为该方法不接受基本类型值作为第一个参数。**

#### 12.11 使用 apply 与 construct 陷阱函数的函数代理

> [!note] 唯一性（必考）
> **在所有的代理陷阱中，只有 `apply` 与 `construct` 要求代理目标对象必须是一个函数。**
> **函数拥有两个内部方法：`[[Call]]` 与 `[[Construct]]`**——**前者在函数被直接调用时执行，后者在函数被使用 `new` 运算符调用时执行**；**`apply` 与 `construct` 陷阱对应着这两个内部方法，并允许你对其进行重写**。

| 陷阱 | 触发条件 | 参数 |
|---|---|---|
| **`apply`** | **不使用 `new` 去调用函数时** | **三个参数**：`trapTarget`（被执行的函数）、`thisArg`（调用过程中函数内部的 `this` 值）、`argumentsList`（传递给函数的参数数组） |
| **`construct`** | **使用 `new` 去执行函数时** | **两个参数**：`trapTarget`（被执行的函数）、`argumentsList`（传递给函数的参数数组） |

- **`Reflect.apply()` 也会接收 `apply` 陷阱的那三个参数**。
- **`Reflect.construct()` 同样会接收 `construct` 陷阱的两个参数，还会收到可选的第三参数 `newTarget`**——**如果提供了此参数，则它就指定了函数内部的 `new.target` 值**。

**模拟函数的默认行为**：

```js
let target = function() { return 42; };
let proxy = new Proxy(target, {
    apply: function(trapTarget, thisArg, argumentList) {
        return Reflect.apply(trapTarget, thisArg, argumentList);
    },
    construct: function(trapTarget, argumentList) {
        return Reflect.construct(trapTarget, argumentList);
    }
});
console.log(typeof proxy);          // "function"
console.log(proxy());               // 42
var instance = new proxy();
console.log(instance instanceof proxy);   // true
```

> [!note] 结论
> **`apply` 与 `construct` 陷阱结合起来就完全控制了任意的代理目标对象函数的行为。**

##### 12.11.1 验证函数的参数

**`apply` 与 `construct` 陷阱在函数执行方式上开启了很多可能性**——例如**保证所有参数都是某个特定类型**：

```js
// 将所有参数相加
function sum(...values) {
    return values.reduce((previous, current) => previous + current, 0);
}
let sumProxy = new Proxy(sum, {
    apply: function(trapTarget, thisArg, argumentList) {
        argumentList.forEach((arg) => {
            if (typeof arg !== "number") {
                throw new TypeError("All arguments must be numbers.");
            }
        });
        return Reflect.apply(trapTarget, thisArg, argumentList);
    },
    construct: function(trapTarget, argumentList) {
        throw new TypeError("This function can't be called with new.");
    }
});

console.log(sumProxy(1, 2, 3, 4));      // 10
// 抛出错误
console.log(sumProxy(1, "2", 3));       // TypeError: All arguments must be numbers.
console.log(new sumProxy(1, 2));        // TypeError: This function can't be called with new.
```

> [!note] 设计要点
> **此代码通过将 `sum()` 函数封装在 `sumProxy()` 代理中，在函数运行之前拦截了函数调用，以保证每个参数都是数值。**
> **出于安全的考虑，这段代码使用 `construct` 陷阱抛出错误，以确保该函数不会被使用 `new` 运算符调用。**

#### 12.12 调用构造器而无须使用 new

**`new.target` 元属性**：**在使用 `new` 运算符调用函数时，这个属性就是对该函数的一个引用**——**你可以使用 `new.target` 来判断函数被调用时是否使用了 `new`**。

```js
function Numbers(...values) {
    if (typeof new.target === "undefined") {
        throw new TypeError("This function must be called with new.");
    }
    this.values = values;
}
```

**假设 `Numbers` 函数是硬编码的、无法被修改**，已知该代码依赖于 `new.target`，而你想在调用时避免这个检查——**可以使用 `apply` 陷阱来规避**：

```js
function Numbers(...values) {
    if (typeof new.target === "undefined") {
        throw new TypeError("This function must be called with new.");
    }
    this.values = values;
}

let NumbersProxy = new Proxy(Numbers, {
    apply: function(trapTarget, thisArg, argumentsList) {
        return Reflect.construct(trapTarget, argumentsList);
    }
});

let instance = NumbersProxy(1, 2, 3, 4);     // 无须 new！
console.log(instance.values);                // [1, 2, 3, 4]
```

> [!note] 机制
> **`NumbersProxy` 函数允许你调用 `Numbers` 而无须使用 `new`，并且让这种调用的效果与使用了 `new` 的情况保持一致**——**为此，`apply` 陷阱使用传给自身的参数去调用 `Reflect.construct()`，于是 `Numbers` 内部的 `new.target` 就被设置为 `Numbers`，从而避免抛出错误**。
> （**尽管这只是修改 `new.target` 的一个简单例子，但你还可以做得更加直接。**）

##### 12.12.1 重写抽象基础类的构造器

**可以进一步指定 `Reflect.construct()` 的第三个参数，用于给 `new.target` 赋值**——**当函数把 `new.target` 与已知值进行比较时**（例如创建抽象基础类的构造器），这么做很有帮助。

```js
class AbstractNumbers {
    constructor(...values) {
        if (new.target === AbstractNumbers) {
            throw new TypeError("This function must be inherited from.");
        }
        this.values = values;
    }
}
new AbstractNumbers(1, 2);   // 抛出错误：new.target 等于 AbstractNumbers
```

**用代理手动指定 `new.target` 以绕过限制**：

```js
let AbstractNumbersProxy = new Proxy(AbstractNumbers, {
    construct: function(trapTarget, argumentList) {
        return Reflect.construct(trapTarget, argumentList, function() {});
    }
});
let instance = new AbstractNumbersProxy(1, 2, 3, 4);
console.log(instance.values);   // [1, 2, 3, 4]
```

> [!note] 机制
> **`AbstractNumbersProxy` 使用 `construct` 陷阱拦截了对于 `new AbstractNumbersProxy()` 的调用**，**该陷阱将一个空函数作为第三个参数传递给 `Reflect.construct()`，让这个空函数成为构造器内部的 `new.target`**。
> **由于此时 `new.target` 的值并不等于 `AbstractNumbers`，就不会抛出错误，构造器可以执行完成。**

##### 12.12.2 可被调用的类构造器

**第 9 章说明了构造器必须始终使用 `new` 来调用，原因是类构造器的内部方法 `[[Call]]` 被明确要求抛出错误**。
**然而代理可以拦截对于 `[[Call]]` 方法的调用**——意味着**你可以借助代理有效创建一个可被调用的类构造器**。

```js
class Person {
    constructor(name) {
        this.name = name;
    }
}
let PersonProxy = new Proxy(Person, {
    apply: function(trapTarget, thisArg, argumentList) {
        return new trapTarget(...argumentList);
    }
});
let me = PersonProxy("Nicholas");     // 没有使用 new！
console.log(me.name);                 // "Nicholas"
console.log(me instanceof Person);    // true
console.log(me instanceof PersonProxy);   // true
```

> [!note] 要点
> **`PersonProxy` 对象是 `Person` 类构造器的一个代理**——**类构造器实际上也是函数，因此在使用代理时它的行为就像函数一样**。
> **`apply` 陷阱重写了默认行为，返回 `trapTarget`（这里等于 `Person`）的一个实例**：
> - **此代码使用 `trapTarget` 以保证通用性，避免了手动指定特定的类**；
> - **此处还使用了扩展运算符，将 `argumentList` 展开并传递给 `trapTarget`**；
> - **在没有使用 `new` 的情况下调用 `PersonProxy()`，获得了 `Person` 的一个新实例。**

#### 12.13 可被撤销的代理

**动机**：**有的情况下你可能想撤销一个代理以便让它不能再被使用**——**当你想通过公共接口向外提供一个安全的对象，并且要求随时都能切断对某些功能的访问**，这种情况下可被撤销的代理非常有用。

**`Proxy.revocable()`**：**接受的参数与 `Proxy` 构造器相同**（**一个目标对象、一个代理处理器**），**返回值是包含下列属性的一个对象**：

| 属性 | 说明 |
|---|---|
| **`proxy`** | 可被撤销的代理对象 |
| **`revoke`** | 用于撤销代理的函数 |

```js
let target = {
    name: "target"
};
let { proxy, revoke } = Proxy.revocable(target, {});
console.log(proxy.name);   // "target"

revoke();                  // 撤销代理
console.log(proxy.name);   // 抛出错误
```

> [!warning] 易错点：撤销后的行为
> **当 `revoke()` 函数被调用后，就不能再对该 `proxy` 对象进行更多操作**——**任何与该代理对象交互的意图都会触发代理的陷阱函数，从而抛出一个错误**。
> 上例**对 `Proxy.revocable()` 返回的对象进行了解构赋值**，把同名属性的值赋给了 `proxy` 与 `revoke` 变量；**此时 `proxy` 可以像一个不可被撤销的代理那样被使用**；**然而一旦 `revoke()` 被调用，`proxy` 就不再是一个函数**，之后**试图访问 `proxy.name` 会抛出错误，同时其他对于 `proxy` 对象的操作也都会触发陷阱函数**。

> [!question] 自测
> 1. 为什么说数组的行为在 ES5 中无法模拟？代理解决了什么？
> 2. `Proxy` 与 `Reflect` 的一一对应关系是什么？不写陷阱会怎样？
> 3. `set` 陷阱有哪四个参数？`get` 陷阱的三个参数是什么？
> 4. 做对象外形验证时，为什么 `get` 陷阱里要用 `in receiver` 而不是 `in trapTarget`？
> 5. `getPrototypeOf` 陷阱的返回值有什么硬限制？`setPrototypeOf` 返回 `false` 会怎样？
> 6. `Object.isExtensible()` 与 `Reflect.isExtensible()` 在非对象参数上的差异？规律是什么？
> 7. 传给 `defineProperty` 陷阱的描述符对象，哪些属性是被许可的？
> 8. 哪两个陷阱要求目标必须是函数？`Reflect.construct()` 的第三个参数做什么用？
> 9. 如何让类构造器在不使用 `new` 的情况下也能调用？
> 10. `Proxy.revocable()` 返回什么？撤销后再操作代理会怎样？

---

### 第13章 用模块封装代码

> [!tip] 本章定位
> 两件事：**① 语法（`export` / `import` / 重命名 / 默认值 / 再导出 / 无绑定导入）；② 加载（浏览器 `<script type="module">`、`defer` 语义、`async`、Worker、模块说明符格式）**。
> 必背：**模块的 6 条语义差异、导入绑定"只读且受 TDZ"、模块只执行一次、导入的是"绑定"而非值的副本**。

> [!abstract] 为什么要有模块
> **JS "共享一切"的代码加载方式是该语言混乱且最易出错的方面之一。** 其他语言使用**包（package）**之类的概念来定义代码作用域，然而**在 ES6 之前，一个应用的每个 JS 文件所定义的所有内容都由全局作用域共享**。
> 当 web 应用变得更复杂、需要越来越多的 JS 代码时，**这种方式导致了诸多问题，例如命名冲突、安全问题等**。
> **ES6 的设计目标之一就是要解决作用域问题，并让 JS 应用变得更有条理——这便是模块的切入点。**

#### 13.1 何为模块？

**模块（Modules）是使用不同方式加载的 JS 文件**（与 JS 原先的脚本加载方式相对）。**这种不同模式很有必要，因为它与脚本（script）有大大不同的语义**：

| # | 模块语义 |
|---|---|
| ① | **模块代码自动运行在严格模式下，并且没有任何办法跳出严格模式** |
| ② | **在模块的顶级作用域创建的变量，不会被自动添加到共享的全局作用域**——**它们只会在模块顶级作用域的内部存在** |
| ③ | **模块顶级作用域的 `this` 值为 `undefined`** |
| ④ | **模块不允许在代码中使用 HTML 风格的注释**（这是 JS 来自于早期浏览器的历史遗留特性） |
| ⑤ | **对于需要让模块外部代码访问的内容，模块必须导出它们** |
| ⑥ | **允许模块从其他模块导入绑定** |

#### 13.2 基本的导出

**你可以使用 `export` 关键字将已发布代码部分公开给其他模块**——**最简单方法就是将 `export` 放置在任意变量、函数或类声明之前**。

```js
// 导出变量
export var color = "red";
export let name = "Nicholas";
export const magicNumber = 7;

// 导出函数
export function sum(num1, num2) {
    return num1 + num2;
}
// 导出类
export class Rectangle { /* ... */ }

// 这个函数是模块私有的
function subtract(num1, num2) {
    return num1 - num2;
}
// ……之后也可以导出引用
export { subtract };
```

| 要点 | 说明 |
|---|---|
| 名称要求 | **每个被导出的函数或类都有名称**——**不能使用这种语法来导出匿名函数或匿名类，除非使用了 `default` 关键字** |
| 导出引用 | **你不仅能导出声明，还可以导出引用**（上例中 `multiply()` 类函数没有在定义时被导出，而是之后用 `export { }` 导出） |

#### 13.3 基本的导入

**`import` 语句有两个部分**：**① 需要导入的标识符；② 需导入的标识符的来源模块**。

```js
import { identifier1, identifier2 } from "./example.js";
```

| 要点 | 说明 |
|---|---|
| 花括号 | **在 `import` 之后的花括号指明了从给定模块导入对应的绑定** |
| `from` | **指明了需要导入的模块** |
| **模块说明符（module specifier）** | **模块由一个表示模块路径的字符串来指定** |
| 浏览器 | **在浏览器环境中导入模块，使用与 `<script>` 元素相同的路径格式**——这表示**你必须在其中包含文件扩展名** |
| Node.js | **遵循了它的传统惯例，基于文件系统前缀来分辨本地文件与包（package）**——例如，**`example` 代表一个包，而 `./example.js` 则代表一个本地文件** |

> [!warning] 导入绑定的三条限制（必考）
> **当从模块导入了一个绑定时，该绑定表现得就像使用了 `const` 的定义。** 这意味着：
> 1. **你不能再定义另一个同名变量**（包括导入另一个同名绑定）；
> 2. **不能在对应的 `import` 语句之前使用此标识符**（也就是**要受暂时性死区限制**）；
> 3. **更不能修改它的值**。

##### 13.3.1 导入单个绑定

```js
// 只导入一个标识符
import { sum } from "./example.js";
console.log(sum(1, 2));   // 3
sum = 1;                  // 抛出错误 —— 不允许对已导入的绑定重新赋值
```

| 要点 | 说明 |
|---|---|
| 选择性 | **尽管 `example.js` 并非只导出了一个 `sum()` 函数，但本例仅仅导入了此函数** |
| 重赋值 | **假若你尝试给 `sum` 赋一个新值，由于不允许对已导入的绑定重新赋值，于是就会导致错误** |
| 路径前缀 | **要确保在导入的文件名前面使用 `/`、`./` 或 `../`，以便在浏览器与 Node.js 之间保持良好兼容性** |

##### 13.3.2 导入多个绑定

> [!warning] 语料缺失
> 原文本小节（"导入多个绑定"）在语料中**只有标题、没有正文与示例**（代码在抽取中丢失）。按本章语法补充等价写法（**语料外补充**）：
> ```js
> import { sum, multiply, magicNumber } from "./example.js";
> console.log(sum(1, 2));          // 3
> console.log(multiply(2, 3));     // 6
> console.log(magicNumber);        // 7
> ```

##### 13.3.3 完全导入一个模块

**还有一种特殊情况**：**允许你将整个模块当作单一对象进行导入，该模块的所有导出都会作为对象的属性存在**。

```js
// 命名空间导入（namespace import）
import * as example from "./example.js";
console.log(example.sum(1, 2));          // 3
console.log(example.multiply(2, 3));     // 6
console.log(example.magicNumber);        // 7
```

| 要点 | 说明 |
|---|---|
| 产物 | **`example.js` 中所有导出的绑定都被加载到一个名为 `example` 的对象中**——**具名导出（`sum()` 函数、`multiply()` 函数与 `magicNumber`）都成为 `example` 的可用属性** |
| 名称 | **这种导入格式被称为命名空间导入（namespace import）** |
| **关键** | **该 `example` 对象并不存在于 `example.js` 文件中，而是作为一个命名空间对象被创建使用**，其中包含了 `example.js` 的所有导出成员 |

> [!note] 原文笔误
> 语料此处写的是 "**multiple() 函数**"，而 13.2 的导出示例中对应函数为 **`multiply()`**——应为笔误/异文，笔记统一为 `multiply()`。

**模块只执行一次（必考）**：

```js
import { sum } from "./example.js";
import { multiply } from "./example.js";
import { magicNumber } from "./example.js";
```

> [!note] 机制
> **无论你对同一个模块使用了多少次 `import` 语句，该模块都只会被执行一次。**
> **在导出模块的代码执行之后，已被实例化的模块就被保留在内存中，并随时都能被其他 `import` 所引用。**
> **尽管此处使用了三个 `import` 语句，但 `example.js` 只会被执行一次。若同一个应用中的其他模块打算从 `example.js` 导入绑定，则那些模块都会使用这段代码中所用的同一个模块实例。**

**模块语法的限制（Module Syntax Limitations）**：

> [!warning] 易错点
> **`export` 与 `import` 都有一个重要的限制：它们必须被用在其他语句或表达式的外部——只能用在顶级作用域。**
> ```js
> if (flag) {
>     export flag;         // 语法错误
> }
> function tryImport() {
>     import flag from "./example.js";   // 语法错误
> }
> ```

##### 13.3.4 导入绑定的一个微妙怪异点

**ES6 的 `import` 语句为变量、函数与类创建了只读绑定，而不像普通变量那样简单引用了原始绑定。**
**尽管导入绑定的模块无法修改绑定的值，但负责导出的模块却能做到这一点。**

```js
// 导出模块 example.js
export var name = "Nicholas";
export function setName(newName) {
    name = newName;      // 导出模块内部可以修改
}

// 导入模块
import { name, setName } from "./example.js";
console.log(name);       // "Nicholas"
setName("Greg");
console.log(name);       // "Greg" —— 导入的绑定自动反映变化
// name = "New";         // 错误：导入方不能修改绑定
```

> [!note] 机制
> **调用 `setName("Greg")` 会回到导出 `setName()` 的模块内部，并在那里执行，从而将 `name` 设置为 `"Greg"`。**
> **注意这个变化会自动反映到所导入的 `name` 绑定上——这是因为绑定的 `name` 是导出的 `name` 标识符的本地名称，二者并非同一个事物（即导入的是"绑定"而非"值副本"）。**

#### 13.4 重命名导出与导入

**你可能并不想使用从模块中导出的变量、函数或类的原始名称**——**无论在导出过程中，还是导入过程中，都可以更改名称**。

**导出时改名（用 `as`）**：

```js
function sum(num1, num2) {
    return num1 + num2;
}
export { sum as add };      // sum 是本地名称，add 是导出名称
```

> [!note] 术语
> **`sum()` 函数被作为 `add()` 导出**——**前者是本地名称（local name），后者则是导出名称（exported name）**。
> **这意味着当另一个模块要导入此函数时，它必须改用 `add` 这个名称。**

**导入时改名**：

```js
import { add as sum } from "./example.js";
console.log(typeof add);   // "undefined" —— 此模块中不存在名为 add 的标识符
console.log(sum(1, 2));    // 3
```

> [!note] 术语
> **此代码导入了 `add()` 函数，并使用了导入名称（import name）将其重命名为 `sum()`（本地名称）**——**这意味着在此模块中并不存在名为 `add` 的标识符**。

#### 13.5 模块的默认值

**模块的默认值（default value）是使用 `default` 关键字所指定的单个变量、函数或类**；**你在每个模块中只能设置一个默认导出**——**将 `default` 关键字用于多个导出会是语法错误**。

##### 13.5.1 导出默认值

**三种方式**：

```js
// 方式一：直接导出匿名函数（函数不需要名称，因为它就代表这个模块自身）
export default function(num1, num2) {
    return num1 + num2;
}

// 方式二：先定义，再用标识符导出（若默认值需要计算才能得出，或许会选择这种方式）
function sum(num1, num2) {
    return num1 + num2;
}
export default sum;

// 方式三：使用重命名语法
function sum(num1, num2) {
    return num1 + num2;
}
export { sum as default };
```

| 要点 | 说明 |
|---|---|
| 方式一 | **`default` 关键字标明了这是一个默认导出**；**此函数并不需要有名称，因为它就代表这个模块自身** |
| 方式二 | **`sum()` 函数先被定义，随后作为模块的默认值被导出** |
| **方式三（`default` 作重命名）** | **`default` 标识符有特别含义，既作为重命名导出，又标明了模块需要使用的默认值** |
| **`default` 是关键字** | **由于 `default` 在 JS 中是一个关键字，它就不能被用作变量、函数或类的名称**（**但它可以被用作属性名称**） |
| 为何算特例 | **使用 `default` 来重命名一个导出是个特例，与非默认导出的语法保持了一致性** |
| 何时用 | **若你想用单个语句一次性进行多个导出，并要求包含默认导出，这种语法就非常有用** |

##### 13.5.2 导入默认值

```js
// 从 example.js 导入默认值（注意：没有花括号）
import sum from "./example.js";
console.log(sum(1, 2));   // 3
```

| 要点 | 说明 |
|---|---|
| 花括号 | **注意此处并未使用花括号，与之前在非默认导入中看到的不同** |
| 本地名称 | **`sum` 被用于代表目标模块所默认导出的函数**——**这种语法是最简洁的** |

**同时导入默认值与非默认绑定**：

```js
// example.js 中：export let color = "red"; export default function(...) {...}
import sum, { color } from "./example.js";
```

> [!warning] 易错点：顺序
> **逗号将默认的本地名称与非默认的名称分隔开，后者仍旧被花括号所包裹。**
> **要记住在 `import` 语句中默认名称必须位于非默认名称之前。**

**使用重命名语法导入默认值（等价写法）**：

```js
import { default as sum, color } from "./example.js";
// 与上例等效：默认的导出（default）被重命名为 sum，附加的 color 导出也一并导入
```

#### 13.6 绑定的再导出

**也许有时你会想将当前模块已导入的内容重新再导出**（例如**要用几个小模块来创建一个库**）。

```js
// 方式一：先 import 再 export
import { sum } from "./example.js";
export { sum };

// 方式二（单个语句）：
export { sum } from "./example.js";

// 用不同名称导出：
export { sum as add } from "./example.js";

// 完全导出另一个模块的所有值：
export * from "./example.js";
```

| 要点 | 说明 |
|---|---|
| 方式二 | **这种形式的 `export` 会进入指定模块查看 `sum` 的定义，随后将其导出** |
| 星号模式 | **若你想将来自另一个模块的所有值完全导出，可以使用星号（`*`）模式** |
| **副作用（易错）** | **使用完全导出，就可以导出目标模块的默认值及其所有具名导出，但这可能影响你从当前模块所能导出的值**——例如，**假设 `example.js` 具有一个默认导出，当你使用这种语法时，你就无法为当前模块另外再定义一个默认导出** |

#### 13.7 无绑定的导入

**有些模块也许没有进行任何导出，相反只是修改全局作用域的对象。**

> [!note] 重要澄清
> **尽管这种模块的顶级变量、函数或类最终并不会自动被加入全局作用域，但这并不意味着该模块无法访问全局作用域**——**诸如 `Array` 与 `Object` 之类的内置对象的共享定义在模块内部是可访问的，并且对于这些对象的修改会反映到其他模块中**。

```js
// 无导出、无导入的有效模块：为所有数组添加 pushAll() 方法
Array.prototype.pushAll = function(arguments) { /* ... */ };

// 使用：执行模块代码但不导入任何绑定
import "./example.js";
let colors = ["red", "green", "blue"];
colors.pushAll(["black", "brown"]);
```

| 要点 | 说明 |
|---|---|
| 有效性 | **这是一个有效的模块，尽管此处没有任何导出与导入**——**此代码可以作为模块或脚本来使用** |
| 简化导入 | **由于它没有导出任何东西，你可以使用简化的导入语法来执行此模块的代码，而无须导入任何绑定** |
| 效果 | **此代码导入并执行了包含 `pushAll()` 的模块，于是 `pushAll()` 就被添加到数组的原型上**——**这意味着现在 `pushAll()` 在当前模块内的所有数组上都可用** |
| 典型用途 | **无绑定的导入最有可能被用于创建 polyfill 与 shim**（**为新语法在旧环境中运行提供向下兼容的两种方式**） |

#### 13.8 加载模块

##### 13.8.1 在 Web 浏览器中使用模块

**即使在 ES6 之前，web 浏览器都有多种方式在 web 应用中加载 JS**，这些可能的脚本加载选择是：

| # | 方式 |
|---|---|
| ① | **使用 `<script>` 元素以及 `src` 属性来指定代码加载的位置**，以便加载 JS 代码文件 |
| ② | **使用 `<script>` 元素但不使用 `src` 属性**，来嵌入内联的 JS 代码 |
| ③ | **加载 JS 代码文件并作为 Worker**（例如 **Web Worker 或 Service Worker**）来执行 |

###### 13.8.1.1 在 script 标签中使用模块

- **`<script>` 元素默认以脚本方式（而非模块）来加载 JS 文件**，只要 **`type` 属性缺失**，或 **`type` 属性含有与 JS 对应的内容类型**（例如 `"text/javascript"`）。
- **`<script>` 元素能够执行内联脚本，也能加载在 `src` 中指定的文件**。
- **为了支持模块，添加了 `"module"` 值作为 `type` 的选项**——**将 `type` 设置为 `"module"`，就告诉浏览器要将内联代码或是指定文件中的代码当作模块，而不是当作脚本**。

```html
<!-- 使用 src 加载外部模块文件：与加载脚本唯一的区别是 type="module" -->
<script type="module" src="module.js"></script>

<!-- 直接嵌入到网页内的模块 -->
<script type="module">
    import { sum } from "./example.js";
    let result = sum(1, 2);
</script>
```

> [!note] 要点
> **`result` 变量并未被暴露到全局，因为它只在使用 `<script>` 元素定义的这个模块内部存在，因此也没有被添加为 `window` 对象的属性。**

> [!tip] 向下兼容
> **此外，当 `type` 属性无法辨认时，浏览器就会忽略 `<script>` 元素**——因此**不支持模块的浏览器也就会自动忽略 `<script type="module">` 声明，从而提供良好的向下兼容性**。

###### 13.8.1.2 Web 浏览器中的模块加载次序

| 要点 | 说明 |
|---|---|
| **独特之处** | **模块相对脚本的独特之处在于：它们能使用 `import` 来指定必须要加载的其他文件，以保证正确执行** |
| **`defer` 语义** | **为了支持此功能，`<script type="module">` 总是表现得像是已经应用了 `defer` 属性** |
| **`defer` 属性** | **是加载脚本文件时的可选项，但在加载模块文件时总是自动应用的** |
| 下载 vs 执行 | **当 HTML 解析到拥有 `src` 属性的 `<script type="module">` 标签时，就会立即开始下载模块文件，但并不会执行它，直到整个网页文档全部解析完为止** |
| 顺序 | **模块也会按照它们在 HTML 文件中出现的顺序依次执行**——**第一个 `<script type="module">` 总是保证在第二个之前执行，即使其中有些模块不是用 `src` 指定而是包含了内联脚本** |
| **依赖图** | **每个模块可能都用 `import` 导入了一个或多个其他模块**——**这也就是模块为何首先需要被解析，因为这样才能识别所有的 `import` 语句**；**每个 `import` 语句又会触发一次 fetch（无论是从网络还是从缓存中获取）**，并且**在所有用 `import` 导入的资源被加载与执行完毕之前，没有任何模块会被执行** |
| 总体 | **所有模块，无论是用 `<script type="module">` 显式包含的，还是用 `import` 隐式包含的，都会依照次序加载与执行** |
| 执行时机 | **一旦加载完毕，直到页面文档被完整解析之前，都不会有任何代码被执行** |
| 内联模块 | **内联模块除了不必先下载代码之外，与其他两个模块的行为一致——加载 import 的资源与执行模块的次序都是完全一样的** |

> [!warning] 语料缺失
> 原文此处的"完整加载次序清单"与"文档解析完毕后会发生下列行为"的具体条目在语料中**未列出**（清单缺失），笔记不代为补充。

###### 13.8.1.3 Web 浏览器中的异步模块加载

**`async` 属性**：**当配合脚本使用时，`async` 会导致脚本文件在下载并解析完毕后就立即执行**；**带有 `async` 的脚本在文档中的顺序并不会影响脚本执行的次序**，**脚本总是会在下载完成后就立即执行，而无须等待包含它的文档解析完毕**。

```html
<script type="module" async src="module1.js"></script>
<script type="module" async src="module2.js"></script>
```

| 要点 | 说明 |
|---|---|
| 应用于模块 | **`async` 属性也能同样被应用到模块上**——**在 `<script type="module">` 上使用 `async` 会导致模块的执行行为与脚本相似** |
| **唯一区别** | **模块中所有 `import` 导入的资源会在模块自身被执行前先下载**——**这保证了模块中所有需要的资源会在模块执行前被下载，你只是不能保证模块何时会执行** |
| 顺序不可预测 | **仅查看代码就判断出哪个模块会被先执行，这是不可能的**——**若 `module1.js` 首先结束下载（包括它的所有导入资源），那么它就会首先执行**；`module2.js` 同理 |

###### 13.8.1.4 将模块作为 Worker 加载

**诸如 Web Worker 与 Service Worker 之类的 worker，会在网页上下文外部执行 JS 代码**；**创建一个新的 worker 调用，也就会创建 Worker（或其他 worker 类）的一个实例，并会向其传入 JS 文件的位置**。

| 场景 | 写法 |
|---|---|
| **默认（当脚本加载）** | `let worker = new Worker("script.js");` |
| **作为模块加载** | `let worker = new Worker("module.js", { type: "module" });` |

> [!note] 机制
> **为了支持模块加载，HTML 标准的开发者为这些 worker 构造器添加了第二个参数**——**此参数是一个有 `type` 属性的对象，该属性的默认值是 `"script"`**；**你也可以将 `type` 设置为 `"module"` 以便加载模块文件**。
> **`type` 属性也就是模拟了 `<script>` 标签在模块与脚本之间的 `type` 区别。**
> **这第二个参数在浏览器中的所有 worker 类型中都得到了支持。**

#### 13.9 浏览器模块说明符方案

**浏览器要求模块说明符应当为下列格式之一**：

| 格式 | 含义 |
|---|---|
| **以 `/` 为起始** | 表示**从根目录开始解析** |
| **以 `./` 为起始** | 表示**从当前目录开始解析** |
| **以 `../` 为起始** | 表示**从父级目录开始解析** |
| **URL 格式** | 完整 URL |

```js
// 位于 https://www.example.com/modules/module.js 的模块内
import { first } from "/modules/example1.js";                          // 根目录
import { second } from "./example2.js";                                // 当前目录
import { third } from "../example3.js";                                // 父级目录
import { fourth } from "https://www2.example.com/example4.js";         // 完整 URL
```

> [!note] 关于跨域
> **你无须确保 `ww2.example.com` 已经正确配置了它的 CORS 响应头来允许跨域加载**——**这会影响是否能跨域加载，却不会影响语法的有效性**。

> [!warning] 易错点：看似正常却无效
> **这些是浏览器默认情况下仅能使用的模块说明符格式**（不过**未完成的模块加载器规范将会提供对其他格式的支持**）。
> **这意味着某些看似正常的模块说明符实际上在浏览器中是无效的，并且会导致错误**，例如：
> ```js
> import { first } from "example.js";      // 无效！浏览器要求 / ./ ../ 或 URL
> ```
> **尽管它在 `<script>` 标签中作为 `src` 来使用是有效的**——**这是在 `<script>` 与 `import` 之间有意制造的行为差异。**

> [!question] 自测
> 1. 模块与脚本相比有哪 6 条语义差异？
> 2. 导入的绑定表现得像 `const`——具体有哪三条限制？
> 3. 为什么"模块只执行一次"很重要？
> 4. 导入的绑定是"值的副本"还是"活的绑定"？谁才能修改它？
> 5. 默认导出有哪三种写法？`import sum, { color }` 中谁必须排在前面？
> 6. `export * from` 有什么副作用？
> 7. 无绑定导入的典型用途是什么？
> 8. `<script type="module">` 默认带有什么语义？加 `async` 后有何不同？
> 9. Worker 加载模块的写法？浏览器允许哪些模块说明符格式？

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. `var` / `let` / `const` 在**提升、作用域、重复声明、全局对象属性**四个维度上的差异？
> 2. TDZ 是什么？TDZ 内 `typeof x` 与块外 `typeof x` 分别怎样？
> 3. 为什么 `for (var i...)` 里创建的 10 个函数都输出 10？`let` 为什么能修好？`const` 在三种循环里的表现差异？
> 4. `codePointAt()` 的参数是码元位置还是字符位置？如何判断一个字符占 1 个还是 2 个码元？边界值是多少？
> 5. `u` 标志与 `y` 标志各自改变了正则的什么行为？为什么 `str.match(/re/y)` 不体现粘连？
> 6. 标签函数收到的 `literals` 与 `substitutions` 满足什么恒等式？`literals[0]` 一定是什么？
> 7. 参数默认值何时求值？为什么只能引用前面的参数？使用默认值的函数里 `arguments` 表现得像 ES5 的哪种模式？
> 8. 剩余参数的两条限制？为什么 setter 里不能用？扩展运算符替代了什么？
> 9. 箭头函数缺哪四样东西？为什么它能修好 `this` 丢失？
> 10. 尾调用优化的三个条件？为什么阶乘要加一个 `p` 默认参数？
> 11. `Object.is()` 与 `===` 的两处不同？`Object.assign()` 对访问器属性做了什么？
> 12. ES6 自有属性枚举顺序的三条规则？
> 13. `super` 为什么只在方法简写里可用？`[[HomeObject]]` 如何决定 `super` 的解析？
> 14. 解构：默认值何时生效？右侧为 `null`/`undefined` 会怎样？`[a, b] = [b, a]` 的原理？
> 15. 参数解构不传值为什么会抛错？如何变成可选？
> 16. `Symbol()` 与 `Symbol.for()` 的区别？`Symbol.keyFor()` 对各自返回什么？如何检索对象的符号属性？
> 17. Set/Map 的判等算法（含唯一例外）？Weak 版本各自少了哪些能力？Weak Map 的键与值哪个是弱引用？
> 18. 迭代器与可迭代对象的定义？数组 / Set / Map 的默认迭代器分别是什么？
> 19. 首次 `next()` 传参为什么被忽略？`throw()` 与 `next()` 的共同点？生成器 `return` 值会出现几次？
> 20. 异步任务运行器如何识别异步操作？回调的 Node.js 惯例是什么？
> 21. 类与 ES5 仿类结构的 6 点差异？`super()` 的三条铁律？为什么 ES5 继承 `Array` 会失败？
> 22. `Symbol.species` 的作用与默认值？如何用 `new.target` 实现抽象基类？
> 23. `Array.of()` 与 `Array.from()` 各自解决什么问题？`Array.from()` 的三个参数？
> 24. `find` / `findIndex` / `fill` / `copyWithin` 的参数与返回值语义？
> 25. ArrayBuffer 与视图的关系？`DataView` 的第二/三参数？小端与大端的区别（以 5882 为例）？
> 26. 类型化数组与常规数组的三个区别？`set()` 与 `subarray()` 的作用？
> 27. 宏观任务队列与微观任务队列各含什么？事件循环读取它们的顺序？
> 28. Promise 三态？thenable 的定义？执行器与 `then` 回调的同步/异步差异？
> 29. `Promise.all()` 结果数组的顺序由什么决定？被拒绝时 `catch` 收到什么？`Promise.race()` 呢？
> 30. 追踪未处理拒绝为什么用 `Map` 而不是 Weak Map？
> 31. `set` / `get` 陷阱的参数个数与返回值要求？为什么对象外形验证要用 `in receiver`？
> 32. `Reflect.*` 与 `Object.*` 在错误处理上的规律是什么？
> 33. 哪两个陷阱要求目标必须是函数？`Reflect.construct()` 第三个参数的作用？
> 34. 模块的 6 条语义？导入绑定的三条限制？"模块只执行一次"的含义？
> 35. 默认导出的三种写法？`export * from` 的副作用？浏览器允许的模块说明符格式？

## 相关笔记

- **ES6**
- **块级作用域**
- **Symbol**
- **解构**
- **迭代器**
- **生成器**
- **类**
- **类型化数组**
- **Promise**
- **Proxy**
- **Reflect**
- **模块化**
- **Node.js**
- **事件循环**













