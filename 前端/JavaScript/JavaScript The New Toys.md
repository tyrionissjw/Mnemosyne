---
title: JavaScript: The New Toys
source: "JavaScript The New Toys.pdf"
author: "T.J. Crowder"
tags:
  - 前端
  - JavaScript
  - ES2015-ES2020
  - TC39
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 865
status: 精读中
rating: 核心必复习
source_chars: 1853376
---

# JavaScript: The New Toys

> [!abstract] 全书主线
> 一本把 **ES2015 → ES2020（外加第 18、19 章的在途提案）** 讲透的"新玩具说明书"。四条暗线贯穿全书：
> 1. **作用域现代化**：`var` → `[[let]]` / `[[const]]`，块级作用域、TDZ、循环里的 per-iteration binding（第 2 章）；
> 2. **异步现代化**：回调 → `[[Promise]]`（第 8 章）→ `async/await`（第 9 章）→ 异步迭代器 / `for-await-of`；
> 3. **数据与元的现代化**：`class`（第 4 章）、`[[Symbol]]`/`Proxy`/`Reflect`（第 5、14 章）、`Map`/`Set`/`WeakMap`/`WeakSet`（第 12 章）、`[[BigInt]]`（第 17 章）、共享内存 `SharedArrayBuffer`/`Atomics`（第 16 章）；
> 4. **语法糖层面的"旧习惯 → 新写法"**：几乎每章末尾都有一节 **Old Habits to New**，可直接当作重构清单用。
>
> 第 1 章是**必读的术语与流程章**：**TC39** 是谁、ES6/ES2015 命名规则、Stage 0-4 提案流程、Babel 转译；跳过它后面会被术语绊住（作者原话）。
> 第 16 章（共享内存）作者明说**多数人可以先跳过**，需要时再回来。

> [!tip] 本书定位与使用方式
> - 面向"至少有基础 JavaScript 能力、想把近几年新特性补齐"的日常程序员，**不是学院派读物**。
> - 建议**：顺序阅读**（8 章 Promise → 9 章 async 是强依赖），或按需跳读；但作者建议至少**通读/略读全部章节**（16 章除外）。
> - 配套代码：<https://thenewtoys.dev/bookcode> 或 <https://www.wiley.com/go/javascript-newtoys>；持续更新见 <https://thenewtoys.dev>。
> - 本书**只覆盖 ECMA-262**；ECMA-402 国际化 API 不在此书范围（见 <https://thenewtoys.dev/internationalization>）。

> [!warning] 用 Node.js 跑本书例子时的坑
> `node script.js` 默认在 **module 作用域**运行，不是全局作用域。书里少数演示"只在全局作用域才发生的行为"（典型的：`var` 在全局会创建 `globalThis`/`window` 属性，`let`/`const` 不会）的例子**必须改用 REPL**：
> ```bash
> node < script.js
> ```
> （`<` 重定向在 Unix/Linux/macOS 与 Windows 上都可用。注意 Node 12+ 的 REPL 与 `<` 重定向在部分 Windows shell 下行为有差异，不行就用浏览器跑。）

---

## 目录概览

| 章 | 标题 | 起始页 | 核心主题一句话 |
|---|---|---|---|
| Intro | Introduction | p33 | 本书覆盖什么、读者是谁、怎么用；作者联系方式 |
| 1 | The New Toys in ES2015–ES2020, and Beyond | p39 | **TC39** / Ecma / 版本号规则 / Stage 0-4 流程 / Babel 转译 |
| 2 | Block-Scoped Declarations: let and const | p65 | 真块级作用域、TDZ、循环中的绑定、`const`、"新全局" |
| 3 | New Function Features | p89 | 箭头函数、默认参数、rest 参数、`name`、块内函数声明 |
| 4 | Classes | p105 | `class` 语法、继承、`super`、`new.target`、子类化内建对象 |
| 5 | New Object Features | p131 | 计算属性名、简写、原型读写、`[[Symbol]]`、新 `Object` 方法、属性顺序、对象展开 |
| 6 | Iterables, Iterators, for-of, Iterable Spread, Generators | p165 | 迭代协议、`for-of`、可迭代 spread、生成器 |
| 7 | Destructuring | p181 | 对象/数组解构、默认值、rest、重命名、嵌套、参数解构 |
| 8 | **Promise** | p221 | Promise 基础/链/工具方法/模式/反模式 |
| 9 | Asynchronous Functions, Iterators, and Generators | p241 | `async/await`、异步迭代器与生成器、`for-await-of` |
| 10 | Templates, Tag Functions, and New String Features | p263 | 模板字面量、标签函数、`String.raw`、Unicode、新字符串方法 |
| 11 | New Array Features, Typed Arrays | p293 | 新数组方法、稳定排序、定型数组、`ArrayBuffer`/`DataView` |
| 12 | Maps and Sets | p319 | `Map`/`Set`/`WeakMap`/`WeakSet` 与典型用例 |
| 13 | Modules | p365 | ESM 基础、浏览器/Node 用法、动态 import、加载流程、打包与 tree shaking |
| 14 | Reflection—Reflect and Proxy | p397 | `Reflect` 函数集、`Proxy` 13 个陷阱、可撤销代理 |
| 15 | Regular Expression Updates | p417 | `y`/`u`/`s` 标志、具名捕获组、后行断言、Unicode 属性转义 |
| 16 | Shared Memory | p461 | `SharedArrayBuffer` + `Atomics`、竞态/撕裂/乱序存储 |
| 17 | Miscellany | p493 | **BigInt**、新整数字面量、新 `Math` 方法、`**`、`[[空值合并]]`、`[[可选链]]`、`globalThis`、`matchAll`、Annex B |
| 18 | Upcoming Class Features | p517 | 公共/私有类字段、私有方法与访问器、静态字段（在途提案） |
| 19 | A Look Ahead … | p539 | **顶层await**、**WeakRef** 与清理回调、RegExp match indices、`replaceAll`、`Atomics.asyncWait`、数字分隔符 |
| Appendix | Fantastic Features and Where to Find Them | p559 | 新玩具总表 + 各特性对应章节反向索引 |

> [!info] 页码约定
> 本笔记标题中的 `p` 取自语料里的 `<<<PAGE n>>>` 标记（PDF 物理页码）。它与书内印刷页码的关系是：**前言部分**印刷页码用罗马数字（`xxxi` ≈ `p33`）；**正文部分**印刷页码 = `p 值 − 38`（例如第 1 章正文印刷页 1 ≈ `p39`，第 2 章印刷页 17 ≈ `p55`）。复习查书时按这个差值换算。

---

## 前言 Introduction（p33）

> [!tip] 前言定位
> 前言只有 4 页（p33–p36），信息密度低，但它交代了**读者画像**、**阅读顺序建议**和**第 16 章可以先跳过**这条重要特许。

| 小节 | 要点 |
|---|---|
| **What Does This Book Cover?**（p33） | 逐章说明覆盖内容；详见本文「目录概览」表 |
| **Who Should Read This Book**（p35） | 门槛只有两条：① 至少有 JavaScript 基础；② 想学最近几年新增的特性。**不是给专家的学术书，是给日常 JS 程序员的实用书** |
| **How to Use This Book**（p35） | 见下方 `[!warning]` |
| **How to Contact the Author**（p36） | 勘误：<errata@wiley.com>；代码：<https://thenewtoys.dev/bookcode>；讨论：<https://thenewtoys.dev>；Twitter `@tjcrowder`；Stack Overflow 的 JavaScript 标签 |

> [!warning] 作者明确的两条阅读建议
> 1. **第 1 章不要跳过** —— 全书大量术语（TC39、Stage 3、transpile/polyfill…）在第 1 章定义，跳过会一路被绊。
> 2. **建议通读或至少略读所有章节**（第 16 章除外）。作者的理由很实在："即使你以为自己懂某个特性，这里大概仍有你不知道的、或只是**以为**自己知道的东西。"
>    - 他举的例子：`for (let i = 0; i < 10; ++i) { setTimeout(() => console.log(i)); }` 为什么创建**十个不同的 `i`**？为什么全局 `let a = "ay"` 不产生 `window.a` 而 `var b = "bee"` 会？—— 答案见第 2 章。
> 3. **第 16 章（共享内存）是特例**：多数 JS 程序员不需要跨线程共享内存；需要时再回来读即可。
>
> 另外：**一定要动手跑例子**（`run the examples, experiment with them`）。

---

## 第 1 章 The New Toys in ES2015–ES2020, and Beyond（p39）

> [!abstract] 本章主线
> 回答五个问题：**谁管 JavaScript**（Ecma / **TC39**）→ **版本到底怎么叫**（ES6 vs ES2015）→ **"新玩具"指哪些**（宏观清单）→ **新玩具是怎么被造出来的**（Stage 0–4）→ **老环境怎么用新玩具**（Babel 转译）。
> 本章还有一句定调的话值得记住：**TC39 的核心原则之一是 "Don't break the web"** —— 你不喜欢的新特性可以永远不用，老写法会一直有效。

> [!note] 历史坐标（p39）
> - **1999 年 12 月**：第 3 版规范（ES3）发布。之后整整 **10 年**没有新版本，外界以为语言停滞（其实各家在自己的方向上做了很多工作，只是没能落到规范和多引擎里）。
> - **2008 年 7 月，奥斯陆会议**：各方就前进路线达成一致。Brendan Eich（JavaScript 创造者）后来把这块共识基础称为 **Harmony**。
> - **2009 年 12 月**：第 5 版规范（ES5）发布（**第 4 版从未完成**）。Harmony 同时为后续持续演进奠定了基础。
> - **2015 年起**：进入"每年一版"的节奏，语言变化剧烈。

### Definitions, Who's Who, and Terminology（p40）

#### Ecma? ECMAScript? **TC39**?（p40）

| 名词 | 含义 |
|---|---|
| **Ecma International** | 标准组织，负责多项计算标准。原名 European Computer Manufacturer's Association（ECMA），现在**只有首字母 E 大写**写作 Ecma |
| **ECMAScript** | 我们口语说的 "JavaScript" 在 Ecma 那里的标准名，标准编号 **ECMA-262** |
| **TC39** | Ecma International 第 39 号技术委员会，职责原文：*"Standardization of the general purpose, cross platform, vendor-neutral programming language ECMAScript. This includes the language syntax, semantics, and libraries and complementary technologies that support the language."* |
| TC39 还管什么 | **ECMA-404**（JSON 语法规范）、**ECMA-402**（ECMAScript 国际化 API 规范） |
| JavaScript vs ECMAScript | 本书与日常用法中**两者等同**。历史上 "JavaScript" 一度特指 Mozilla 在开发的方言（其中若干特性从未进 ECMAScript，或进来时已大改），**Harmony 之后这种用法已过时** |

> [!warning] 易错点
> 别把 "JavaScript = Netscape/Mozilla 方言" 的老用法带到今天。规范层面的正式名称始终是 **ECMAScript / ECMA-262**；[[JavaScript]] 是它的通用叫法。

#### ES6? ES7? ES2015? ES2020?（p40）

**为什么会有两套叫法**：TC39 从 **2015 年第 6 版**开始改用"持续改进流程"——规范变成**活的主编草稿（living editor's draft）**，每年出一版快照，并在语言名里加年份。

> [!info] 建议复习原书图表：第 40 页 - 两版规范标题对比
> 核心结论：**5 版及以前是"版次命名"（5th Edition / December 2009），6 版起是"年份命名"（6th Edition / June 2015 → ECMAScript® 2015）**。两套叫法由此并存。

```text
Standard ECMA-262
5th Edition / December 2009
ECMAScript Language Specification

Standard ECMA-262
6th Edition / June 2015
ECMAScript® 2015 Language Specification
```

**对照表（必背）**：

| 版次风格 | 年份风格 | 说明 |
|---|---|---|
| ES5 | — | 本书记法：**ES5 及更早用版次风格** |
| ES6 | **ES2015** | ES6 在出版前就成了流行词，**常被误用来泛指 ES2016/ES2017… 的特性** |
| ES7 | ES2016 | |
| ES8 | ES2017 | |
| ES9 | ES2018 | |
| ES10 | ES2019 | |
| ES11 | **ES2020** | 本书出版时的最新版本 |
| `ESnext` / `ES.next` | — | 指**即将到来**的变更（非正式） |

> [!tip] 作者的取舍
> - 本书用"**新兴共识**"的混搭：**ES5 及更早用老风格，ES2015 及以后用新风格**。
> - 但作者也说得很实在：`Array.prototype.includes` 出自 ES2016、`Object.values` 出自 ES2017，**这些具体年份其实没那么重要**。真正重要的是两件事：
>   1. 你的**目标运行环境**到底支持什么；
>   2. 不支持时，你是**不用**这个特性，还是 **transpile / polyfill**。

#### JavaScript "Engines," Browsers, and Others（p41）

**JavaScript 引擎（engine）= 跑 JS 代码的软件组件**，也叫虚拟机（VM）。它必须能做三件事：

1. **Parse**（解析）JavaScript；
2. **解释执行**或**编译成机器码**（或两者结合）；
3. 在符合规范描述的环境中**运行**结果。

| 宿主 | 引擎 | 备注 |
|---|---|---|
| Google Chrome / Chromium / Opera / **Edge v79+** | **V8** | 注意 iOS 上例外 |
| Chromium / Opera | V8 | |
| Microsoft Edge（Chromium 版） | V8 | **2020 年 1 月发布 Edge v79**，版本号从 44 直接跳到 79 以对齐 Chromium |
| Apple Safari（macOS / iOS） | **JavaScriptCore** | |
| Mozilla Firefox | **SpiderMonkey** | iOS 上例外 |
| Microsoft Internet Explorer | **JScript** | 越来越过时，**只收安全补丁**；本书新特性一个都不支持（见下方 warning） |
| Legacy Edge（v44 及更早） | **Chakra** | 仍被 Microsoft WebView 控件使用（如 Office JS 插件）；WebView2（Chromium Edge）2020 年初处于 developer preview |

> [!warning] 易错点（高频考点）：为什么 iOS 上的 Chrome/Firefox 不是自己的引擎？
> 要**编译并运行** JS（而非仅解释），必须分配**可执行内存**；而 iOS 上**只有 Apple 自己的 app 被允许这么做**。
> 因此 iOS 上的 Chrome/Firefox/Edge 只能用 Apple 的 **JavaScriptCore**，尽管它们在桌面和 Android 上用自己的引擎。
> V8 团队 2019 年加了 **"interpreter only" 模式**（不需要可执行内存），理论上给 iOS 上的 V8 留了门。
> **本书约定**：说"Chrome 支持 X / Firefox 支持 X"，指的是**非 iOS 版本**（V8 / SpiderMonkey），除非另有说明。

- 引擎**不只存在于浏览器**：桌面应用（Electron、React Native）、服务端（Node.js）、非 Web 应用、嵌入式应用——几乎无处不在。
- 还有三类 JS 环境基因厂商/deployment：V8 系（Chrome/Chromium/Opera/新 Edge/Node.js）、JavaScriptCore（Safari/iOS）、SpiderMonkey（Firefox）。

### What Are the "New Toys"?（p42）

> [!note] 定义
> 本书的 "new toys" = **ES2015 到 ES2020 这六次更新中新增的特性**（外加少量即将到来的预览）。附录 A 有更完整的清单。

**全景清单（原书 p42–p43，逐条整理）**：

| 类别 | 具体特性 | 章 |
|---|---|---|
| 可选择使用的块级作用域 | `let` / `const`：更窄的作用域、`for` 循环体作用域的巧妙处理、值不可变的"变量" | 2 |
| "箭头"函数 | 轻量简洁；尤其适合作回调，因为**闭包捕获 `this`**，而不是调用时才确定 `this` | 3 |
| 函数参数改进 | 默认值、参数解构、rest 参数、尾随逗号 | 3、7 |
| 可迭代对象 | 定义良好的**生成/消费语义**；语言级迭代构造 `for-of` / `for-await-of`；生成器函数（含异步序列） | 6、9 |
| **展开语法（spread）** | 把数组的条目展开进新数组、把对象的属性展开进新对象、把可迭代条目展开成离散的函数实参；函数式编程 / 不可变结构利器 | 6、7 |
| **剩余语法（rest）** | 把对象剩余属性、可迭代剩余值、函数剩余实参**收集**成对象或数组 | 3、7 |
| 其他语法改进 | 函数调用参数列表尾随逗号、`catch` 省略未使用的绑定、新式八进制字面量、**二进制字面量**、数值字面量分隔符 | 3、17、19 |
| 解构 | 用镜像对象/数组字面量的语法，简洁地取出数组/对象里的值 | 7 |
| `class` | 显著更简单的**声明式**语法来创建构造函数与关联的原型对象，**同时保留 JS 固有的原型本质** | 4、18 |
| 异步编程改进 | **Promise**、`async` 函数与 `await`——显著降低"回调地狱" | 8、9 |
| 对象字面量改进 | 计算属性名、简写属性、方法语法、属性定义后的尾随逗号 | 5 |
| 模板字面量 | 声明式地构造带动态内容的字符串；配合**标签函数**可超越字符串本身 | 10 |
| 定型数组（typed arrays） | 底层真数组，用于 native API 等 | 11 |
| 共享内存 | **真正跨线程共享内存**（含线程间协调原语） | 16 |
| Unicode 字符串改进 | Unicode 码点转义序列；支持按**码点**而非码元访问 | 10 |
| 正则改进 | 后行断言、具名捕获组、捕获索引、Unicode 属性转义、Unicode 大小写不敏感 | 15、19 |
| `Map` | 键**不必是字符串**的键/值集合 | 12 |
| `Set` | 语义明确的唯一值集合 | 12 |
| `WeakMap` / `WeakSet` / `[[WeakRef]]` | 只持有**弱引用**的内建工具（允许对象被 GC） | 12、19 |
| 标准库增补 | `Object`、`Array`、`Array.prototype`、`String`、`String.prototype`、`Math` 等上的新方法 | 5、11、17 |
| 动态元编程 | `Proxy` 与 `Reflect` | 14 |
| **Symbol** | 保证唯一的值（尤其适合做唯一的属性名） | 5 |
| **BigInt** | 任意精度整数 | 17 |
| …以及**非常多其他的** | | |

> [!warning] 别被新语法吓到（p44）
> TC39 坚守的一条核心原则就是 **"Don't break the web"** —— JavaScript 必须保持 "web 兼容"，即与世界上已存在的庞大代码库兼容。
> 结论：**不需要就不必采用新特性，你的老写法会一直有效**。
> 但新特性多半有令人信服的理由：语法类特性让代码**更简单、更不易写错**；`Proxy`、`WeakMap`/`WeakSet`、共享内存这类则是**开启了以前基本做不到的事**。

> [!info] 本书范围边界（p44）
> 篇幅所限，本书**只覆盖 ECMA-262 本身**。ECMA-402（国际化 API）里同样有令人兴奋的新玩具，作者在自己的站点介绍：<https://thenewtoys.dev/internationalization>。

### How Do New Toys Get Created?（p44）

#### Who's in Charge（p44）

- **TC39** 由这些人组成：JavaScript 开发者、框架作者、大型网站作者/维护者、编程语言研究者、**所有主要 JS 引擎的代表**、有影响力的 JavaScripter，以及其他利益相关方。
- 例会：历史上**每年 6 次、每次 3 天**。要以成员身份参会，你所在的组织可以加入 Ecma。
- TC39 要在"开发者诉求 / 实现复杂度 / 安全顾虑 / 向后兼容"等多重设计输入之间掌舵。

**公开透明的渠道（记住这几个 URL）**：

| 资源 | 地址 |
|---|---|
| TC39 主页 / 如何参与 | <https://tc39.es/> |
| TC39 如何运作 | <https://github.com/tc39/how-we-work> |
| 最新规范草稿 | <https://tc39.es/ecma262/> |
| ecma262 GitHub 仓库 | <https://github.com/tc39/ecma262> |
| 提案仓库 | <https://github.com/tc39/proposals> |
| 会议记录 | <https://github.com/tc39/notes> |
| TC39 Discourse 讨论组 | <https://es.discourse.group/> |
| 流程文档 | <https://tc39.es/process-document/> |
| 非成员贡献者登记 | <https://tc39.es/agreements/contributor/> |
| test262 测试套件 | <https://github.com/tc39/test262> |
| 行为准则 | <https://tc39.es/code-of-conduct/> |

#### The Process（p45）

> [!note] 关键时间点
> TC39 在 **2013 年 11 月** 采用、**2014 年 1 月** 首次发布这套流程。提案有 **Stage 0 → 4** 五个阶段，每阶段有清晰的期望值与晋级标准；达到晋级标准后，委员会以**共识（consensus）**决定是否推进。

| 阶段 | 名称 | 在做什么 | 晋级/完成标准 |
|---|---|---|---|
| **Stage 0** | Strawperson | 有人觉得某个想法值得考虑，稍微写下来就提出来。（"这几乎不算一个阶段"，该词在不同时期指不同东西） | 提出人**如果不是 TC39 成员**，需登记为 non-member contributor（任何人都能登记）。Stage 0 提案**不一定**都被列入 proposals 仓库——通常只有找到了**潜在的 champion（委员会成员）**的才会被列入 |
| **Stage 1** | Proposal | 提给委员会并**达成共识继续研究**；由一名 champion 引导。建 GitHub repo，社区（不限于委员会）讨论、研究其他语言的同类技术、收窄范围、定方案雏形。产出：初步的规范语言 / API / 语义草案 | 提交给 TC39 考虑进 Stage 2。此阶段也可能发现**收益不抵成本**，或被拆分合并 |
| **Stage 2** | Draft | 送出 Expec tation：这个提案大概率会走完全流程。此阶段由社区精化**精确的语法、语义、API**，并用**正式规范语言**描述方案。此阶段常出现 polyfill / Babel 插件以便真实验证 | 按提案范围不同，**可能长期停留在 Stage 2** |
| **Stage 3** | Candidate | 终稿形态 + 正式规范语言完成。此阶段**提案本身近乎稳定**，变更仅限于实现驱动的反馈（边界情况、web 兼容问题、实现难度） | 送 PR 把规范改动**合并进 editor's draft**，由 ECMAScript 编辑组接受 |
| **Stage 4** | Finished | 特性完成，准备加进 <https://tc39.es/ecma262/> | 硬性条件：① **test262 里有验收测试**；② **至少两个互不相同的兼容实现通过测试**（例：Chrome Canary 的 V8 + Firefox Nightly 的 SpiderMonkey，或 Firefox 的 SpiderMonkey + Safari Tech Preview 的 JavaScriptCore） |

> [!info] 建议复习阅读：Stage 表（第 45–46 页）
> 核心结论：**Stage 3 是"提案本身几乎冻结"的分水岭**——到这一步才只接收"实现层反馈"，所以给 Stage 3 提案提修改意见通常无效（除非你是引擎实现者且真撞到了问题）。

> [!warning] 易错点：并非所有改动都走"提案流程"（p46）
> **小改动**可以基于对规范的 pull request，在 TC39 会议上以共识直接通过。三类典型：
> 1. 编辑性改动；
> 2. 反映**引擎早已这么做**但规范没写的现实；
> 3. TC39 认为可取且 **web 兼容**的行为调整。
>
> 书中给的两个真实例子：
> - **ES2017 → ES2018 之间 `Date.prototype.toString` 输出变了**（第 17 章）——源于 PR 共识，不是分阶段提案；
> - **ES2019 把 `Array.prototype.sort` 改成稳定排序**（第 11 章）——同上。
>
> **怎么盯着这类改动**：看 <https://github.com/tc39/ecma262> 的 **`needs consensus`** 标签（ECMA-402 对应 ecma402 仓库）；已完成的看 **`has consensus` / `editorial change` / `normative change`** 标签。

#### Getting Involved（p46）

> [!note] 最重要的一条：**尽早参与**
> 提案一旦到 **Stage 3**，通常只考虑基于实现经验的关键性改动。**最佳介入时机是 Stage 0、1、2**——那时你可以用自己的经验提供洞见、参与定义语义、用 Babel 试写试跑。
> Stage 3 并非无事可做（还有规范文本定稿、开发者文档等任务），但**提改动建议通常没用**，除非你就是要在引擎里实现它的人并且遇到了问题。

**具体怎么做（作者的三条建议）**：

1. **做足功课**：细读提案的 explainer（proposals 列表里链过去的 `README.md`）及相关文档；若引用了 prior art（其他语言的同类特性），去读；有初步规范文本的也读。推荐辅助读物：<https://timothygu.me/es-howto/>。**目标是确保你的输入是经过充分研究的**。
2. **动手试**：即使现在用不了，也可以写 speculative code（跑不了、但能用来思考的代码）来检验提案解决问题的方式；有 Babel 插件就真写真跑，然后反馈。
3. **找能帮上忙的地方**：除了提建议，还可以接手那些"已达成共识但没人有空做"的 issue——调研 prior art、更新 explainer、更新规范文本。可以在 GitHub issue 里与提案作者协调。

> [!warning] 参与礼仪
> 尊重他人、友善、耐心、包容、体谅，谨慎措辞。**好好待人 + 展现协作精神，比显得暴躁/轻蔑/阻挠更容易产生影响。**
> TC39 会议与线上空间受 **Code of Conduct** 约束；不当行为请提交给 TC39 的 Code of Conduct 委员会。

### Keeping Up with the New Toys（p47）

> [!question] 自测：一个反直觉的事实
> 流程保证了什么？→ **新特性先进入真实世界，尔后才被加进规范**（"the spec follows the new features rather than the other way around"）。
> 对比：ES5（2009）与 ES2015（2015）发布时，其中描述的**大部分特性在当时任何已发布的 JS 引擎里都不存在**（以规范描述的形态）。
> 那么问题来了：既然规范是跟着实现走的，**你怎么知道下一个特性是什么？**

**四个渠道**：

1. **Watch 提案仓库** <https://github.com/tc39/proposals> ——到了 **Stage 3，大概一两年内就会被加进来**；**Stage 2** 至少"最终有可能"加入（任何特性在几乎任何阶段都可能被 TC39 否决）。
2. **读会议记录** <https://github.com/tc39/notes>。
3. **参与 Discourse 讨论组** <https://es.discourse.group/>（它在很大程度上取代了非正式的 `es-discuss` 邮件列表；该列表仍在，但**许多 TC39 代表建议别再用了**）。
4. **关注工具动向**（下一节讨论的工具）。
5. 作者的持续更新站点：<https://thenewtoys.dev>。

### Using Today's Toys in Yesterday's Environments, and Tomorrow's Toys Today（p48）

> [!tip] 先别急
> **仅仅为了学本书内容，你不需要操心兼容性**——除第 18、19 章外，几乎本书全部内容都被当前版本的 **Chrome / Firefox / Safari / Edge 桌面浏览器**以及 **Node.js** 支持。用它们跑代码即可。

**什么时候才需要工具**：要在**不支持**的环境中用新特性时。典型场景仍是 Web：不同浏览器的引擎获得新特性的时间点不同（**IE 完全不支持本书讨论的任何新特性**，但在本书写作时仍有一定全球市场份额，尤其在政府与大公司内网）。

> [!warning] 补充：IE 的 `let`/`const`
> 原书注释明说 IE **不支持**（at least not properly）——它有一个**不完整的** `let` 与 `const` 版本。

**polyfill vs transpile 的分工**：

| 手段 | 解决什么 | 代表项目 |
|---|---|---|
| **Polyfill**（引入额外脚本补上缺失的对象/函数） | **标准库**层面的缺失；ES5 大部分是新增标准库特性而非语法改动，所以可以 polyfill | `es5-shim.js`、<https://github.com/zloirock/core-js>、`es-shims` |
| **Transpile / compile**（源码到源码转换） | **语法**层面的缺失 | Traceur、**Babel**（前身 6to5）；TypeScript 早在 ES2015 完成前就支持了其主体部分 |

> [!note] 历史小故事（p49）
> 2010–2015 开发 ES2015 时有个表面上的 **catch-22**：**新语法需要真实世界的使用反馈才能设计好**，但当时各 JS 实现还没有这些语法。
> 解法：工具作者造了 Traceur 和 Babel，把新语法的输入转成老语法输出（可选带上 polyfill 与运行时辅助函数），从而让你写新语法、给老环境发老代码。
> 截至本书写作时：**Traceur 已沉寂，Babel 被全球很大比例的 JavaScript 开发者使用**。Babel 甚至对 **Stage 1** 的特性就有 transform（**风险自负**——它们可能大改）；**Stage 3 及以后基本可以安全使用**。

#### Transpiling an Example with Babel（p49）

> [!tip] 本节价值
> 一个**端到端跑通的最小 Babel 流水线**：配 `package.json` → 装 `@babel/core` + `@babel/cli` → 装 preset → 写 `.babelrc`（target IE11）→ `npm run build`。照做一遍即可复现；构建产物（`lib/index.js`）的变化能直观解释"箭头函数为什么又称 lexical `this`"。

**操作步骤（原书 p50–p52，保留命令原文）**：

1. 为本例创建一个目录（例如家目录下的 `example`）。
2. 打开终端并 `cd` 进去。
3. 用 npm 生成 `package.json`：输入 `npm init` 并回车，回答（或一路回车）后写出 `package.json`。
4. 安装 Babel 核心与命令行工具：

```bash
npm install --save-dev @babel/core @babel/cli
```

> （可能出现与 `fsevents` 模块相关的警告和/或一些 deprecation 警告，**没关系**。）

5. 在 `package.json` 里加 npm script（若没有顶层 `scripts` 就创建一个）：

```json
"build": "babel src -d lib"
```

得到 LISTING 1-1（示例 `package.json`）：

```json
{
  "name": "example",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "build": "babel src -d lib"
  },
  "author": "",
  "license": "MIT",
  "devDependencies": {
    "@babel/cli": "^7.2.3",
    "@babel/core": "^7.2.2"
  }
}
```

6. Babel 高度模块化，还没告诉它做什么。本例用一个 preset 把 ES2015 转成 ES5：

```bash
npm install --save-dev babel-preset-env
```

7. 创建 Babel 配置文件 `.babelrc`（**注意前导点**）：

```json
{
  "presets": [
    [
      "env",
      {
        "targets": {
          "ie": "11"
        }
      }
    ]
  ]
}
```

`env` preset 被官方描述为 *". . . a smart preset that allows you to use the latest JavaScript without needing to micromanage which syntax transforms . . . are needed by your target environment(s)."*；`"ie": "11"` 即告诉它目标是 **IE11**。

**目录结构**：

```text
example/
+−− node_modules/
|   +−− (various directories and files)
+−− src/
|   +−− index.js
+−− .babelrc
+−− package.json
+−− package-lock.json
```

**LISTING 1-2：输入 `src/index.js`**（只用了 1 个 ES2015+ 特性：箭头函数）

```javascript
var obj = {
    rex: /\d/,
    checkArray: function(array) {
        return array.some(entry => this.rex.test(entry));
    }
};
console.log(obj.checkArray(["no", "digits", "in", "this", "array"])); // false
console.log(obj.checkArray(["this", "array", "has", "1", "digit"]));  // true
```

8. 运行构建：

```bash
npm run build
```

Babel 会创建输出目录 `lib`，写出 ES5 版本。

**LISTING 1-3：输出 `lib/index.js`**

```javascript
"use strict";

var obj = {
  rex: /\d/,
  checkArray: function checkArray(array) {
    var _this = this;

    return array.some(function (entry) {
      return _this.rex.test(entry);
    });
  }
};
console.log(obj.checkArray(["no", "digits", "in", "this", "array"])); // false

console.log(obj.checkArray(["this", "array", "has", "1", "digit"])); // true
```

> [!note] 输入 vs 输出：两个关键差异
> 1. **多了 `"use strict";`** —— Babel 默认加；若你的代码依赖 loose mode 可以关掉。
> 2. **箭头函数被重写的方式**：在 `checkArray` 里建了局部变量 `_this`，赋值为 `this`，回调改成传统函数并在其中用 `_this` 替代 `this`。
>    → 这正是"箭头函数**像闭包捕获变量那样捕获 `this`**"的可执行证据：调用 `obj.checkArray(...)` 时，即使在 `some` 回调内部 `this` 也指向 `obj`，于是 `this.rex` 是 `obj.rex`；**换成传统函数就不成立**。

> [!warning] 版本提示（对照现代 Babel）
> 本节用的是 **`babel-preset-env`**（Babel 7 时代的叫法），今天的对应物是 **`@babel/preset-env`**，`babel-preset-env` 已被废弃。学习目的在于理解 **transpile 的机制**，实操请照现行文档配置 `@babel/preset-env` + `browserslist`。

- **集成**：Babel 可以接进任何构建系统 —— Gulp、Grunt、Webpack、Browserify、Rollup 等；安装页 <https://babeljs.io/docs/setup/#installation> 有各家说明。
- Babel 也支持**不在 TC39 流程内**的转换，例如 **JSX**（React 等框架使用）；足够大胆的人还可以**自己写 transform 插件**仅供自己项目用。

### Review（p53）

> [!abstract] 第 1 章收总线
> 1. JavaScript 在过去几年变化极大（尤其 2015 之后），未来还会继续变。**不必担心被淹没**——JS 永远向后兼容，不需要就不必用。
> 2. 新特性的范围跨度极大：一端是**允许函数调用参数列表尾随逗号**、**标准库新增便利方法**这类小改动；另一端是**声明式 `class` 语法**（第 4 章）、**async 函数**（第 9 章）、**模块**（第 13 章）这类重大改进。
> 3. 推动语言前进的最终决策者是 **TC39**（成员构成见上），但**任何人都可以参与**。
> 4. 流程是**公开且开放**的：GitHub 仓库、公开的会议记录、TC39 Discourse 组都能跟进；作者在其站点 <https://thenewtoys.dev> 持续补记。
> 5. 本书绝大部分特性已被 Chrome / Firefox / Safari / Edge 这些前沿浏览器，以及 Node.js、Electron、React Native 等非浏览器环境的近期版本支持。
> 6. 老环境（如 IE）可通过 **JS→JS 编译（transpilation）** 支持，工具（如 Babel）可集成进构建系统。**部分特性无法这样完全支持**（典型：**第 14 章的 `Proxy`**），但很多可以。

> [!info] ⚠ 原文笔误标注
> p53 Review 段原文写的是 "converting **old-style code into new-style code**"，与上下文及全书语境相反——转译（transpilation）的方向应是 **new-style → old-style**（把新语法代码转成老环境能跑的代码）。此处应为原文笔误，已在笔记中按正确语义记录。

---

## 第 2 章 Block-Scoped Declarations: let and const（p55）

> [!abstract] 本章主线
> 一句话：**`let` 和 `const` 是新的 `var`，`var` 在现代 JavaScript 里已经没有位置了。**
> 六个主题串起来：① 真块级作用域 → ② 重复声明报错 → ③ 提升与 **TDZ（Temporal Dead Zone）** → ④ **新型全局**（不挂到 global object 上）→ ⑤ `const` 常量语义（**引用不变，对象仍可变**）→ ⑥ **循环里的块作用域与 per-iteration binding**（经典"闭包 in loop"问题的终结）。
> 本章是全书的**作用域地基**：不理解"绑定（binding）+ 环境对象（environment object）链"，第 4 章 `super`、第 6 章生成器、第 13 章模块 TDZ 都会被卡住。

### An Introduction to let and const（p56）

| 声明 | 能不能不初始化 | 值能否改 | 作用域 |
|---|---|---|---|
| `var` | 能（默认 `undefined`） | 能 | 函数 / 全局 |
| `let` | 能（默认 `undefined`） | 能 | **块** |
| `const` | **不能**（没有初始值 != 默认值；必须提供 initializer） | **不能**（immutable binding） | **块** |

```javascript
let x = 2;
x += 40;
console.log(x); // 42

let a;
console.log(a); // undefined

const value = Math.random();
console.log(value < 0.5 ? "Heads" : "Tails");
```

> [!note] 核心结论
> `let` 与 `var` 的相似之处**到此为止**（都在所要位置 consistent 声明变量、都可以用于任何 `var` 能用的地方）。除此之外二者行为差异巨大。
> `const` 除了"创建常量且必须有 initializer"之外，**与 `let` 完全一致**。而且它比你想象的更有用——本章会逐渐展开。

### True Block Scope（p56）

> [!warning] `var` 跳出块 —— 两个坏处
> ```javascript
> function jumpOut() {
>     var a = [1, 2, 3];
>     for (var i = 0; i < a.length; ++i) {
>         var value = a[i];
>         console.log(value);
>     }
>     console.log("Outside loop " + value);  // Why can we use 'value' here?
> }
> jumpOut();
> ```
> `value`（以及 `i`）在循环外依然可见，尽管作者的意图显然不是这样。坏处有二：
> 1. **可维护性** —— 变量的作用域应尽可能窄，"只在需要它的时候存在"。
> 2. **代码表面意图与实际行为不一致** —— 这就是在招 bug 和维护灾难。

用 `let` 后：

```javascript
function stayContained() {
    var a = [1, 2, 3];
    for (var i = 0; i < a.length; ++i) {
        let value = a[i];
        console.log(value);
    }
    console.log("Outside loop" + value); // ReferenceError: 'value' is not defined
}
stayContained();
```

> [!tip] 作者的刻意保留
> 上面这个函数里 **`a` 和 `i` 仍是 `var`**——作者故意只改 `value`，用来强调"**真正起作用的是改动 `value` 的声明**"。实践里自然可以把其他的也改成 `let`/`const`。

### Repeated Declarations Are an Error（p57）

| 行为 | `var` | `let` / `const` |
|---|---|---|
| 同一作用域重复声明 | **允许**，引擎完全忽略重复，只创建一个变量 | **`SyntaxError: Identifier 'x' has already been declared`** |
| 报错时机 | — | **解析时（proactive）**，不会等到函数调用才告诉你 |

```javascript
function redundantRepetition() {
    let x = "alpha";
    console.log(x);
    // ...lots of code here...
    let x = "bravo";     // SyntaxError: Identifier 'x' has already been declared
    console.log(x);
    // ...lots of code here...
    return x;
}
redundantRepetition();
```

> [!note] 为什么这是"最好的错误"
> **预防性的**——在**解析阶段**就抛错，不用等到调用。
> 场景复盘：`x` 原本是想返回 `"alpha"`，后来有人在中间插入了一段代码、没发现 `x` 已被使用 → `var` 版会静默改行为，`let` 版直接报错。
> 当然，函数写短一点 / lint 工具 / 好 IDE 也能帮上忙——**但现在 JavaScript 语言本身也能帮了**。

### Hoisting and the Temporal Dead Zone（p58）

**`var` 的提升**（可以在声明前使用）：

```javascript
function example() {
    console.log(answer);   // undefined
    answer = 42;
    console.log(answer);   // 42
    var answer = 67;
}
example();
```

> [!warning] `var` 提升的真相
> 在进入函数的那一刻，引擎**先扫描整个函数处理 `var` 声明、建好变量**，再开始执行逐行代码——声明被"hoist（提升）"到函数顶部，**并且被初始化为 `undefined`**。
> **只有声明被提升，初始化式（如 `= 67` 那部分）没有被提升。**

**`let` / `const` 的 TDZ**：

```javascript
function boringOldLinearTime() {
    answer = 42;            // ReferenceError: 'answer' is not defined
    console.log(answer);
    let answer;
}
boringOldLinearTime();
```

> [!note] ⚠ 常见误解纠正：`let`/`const` **也提升**，只是提升方式不同
> ```javascript
> let answer;                 // The outer 'answer'
> function hoisting() {
>     answer = 42;            // ReferenceError: 'answer' is not defined
>     console.log(answer);
>     let answer;             // The inner 'answer'
> }
> hoisting();
> ```
> 如果内层 `answer` 真的"直到 `let answer;` 那行才存在"，那么 `answer = 42;` 就该赋值给外层的 `answer`。
> **语言没有这样设计**——在同一个作用域里，前半段标识符指一件事、后半段指另一件事，是在制造 bug。
> 实际做法：引擎照样先扫出 `let`/`const` 声明，但不是把它们设为 `undefined` 使其可用，而是把它们标记为 **"not yet initialized"**。

```javascript
let answer;                 // The outer 'answer'
function notInitializedYet() {
                            // Reserve 'answer' here  ← TDZ 开始
    answer = 42;            // ReferenceError: 'answer' is not defined
    console.log(answer);
    let answer;             // The inner 'answer'  ← TDZ 结束
}
notInitializedYet();
```

**TDZ 的精确定义**：
- **起点**：代码执行**进入**该声明所在作用域的那一刻（标识符被"预留"）；
- **终点**：该声明**被执行**（连同其 initializer）的时刻；
- **性质**：是 **temporal（时间上的）**，**不是 spatial（空间/位置上的）** —— 它不是"作用域顶部的一段代码区域"，而是"一段时间"。

LISTING 2-1：证明 TDZ 是**时间性**的

```javascript
function temporalExample() {
    const f = () => {
        console.log(value);
    };
    let value = 42;
    f();
}
temporalExample();
```

> [!note] 这条最值得记
> 如果 TDZ 是"空间性的"（作用域顶部一块不能用的区域），上面这段代码**根本跑不通**。它是时间性的，所以到 `f` 使用 `value` 时声明早已执行过，没问题。
> **但若把最后两行对调**（把 `f();` 移到 `let value = 42;` 之前），就会失败——因为 `f` 会在初始化前使用 `value`。（**动手试试！**）

**TDZ 同样适用于块**（加工横线主体）：

```javascript
function blockExample(str) {
    let p = "prefix";                // The outer 'p' declaration
    if (str) {
        p = p.toUpperCase();         // ReferenceError: 'p' is not defined
        str = str.toUpperCase();
        let p = str.indexOf("X");    // The inner 'p' declaration
        if (p != -1) {
            str = str.substring(0, p);
        }
    }
    return p + str;
}
```

> [!warning] 易错点：遮蔽（shadowing）也会触发 TDZ
> 即使 `p` 已在函数体里声明，**只要块内有更近的遮蔽声明**，那个标识符在块内就只能指新的内层 `p`，且必须等 `let` 声明执行过才能用。
> 好处：**杜绝"这个 `p` 到底指哪个"的歧义**——这正是 TDZ 存在的价值。

### A New Kind of Global（p60）

> [!note] ES5 及更早 vs ES2015+
> - **ES5 及更早**：所有全局变量都是 global object 的属性。
> - **ES2015 起**：JavaScript 有**两种全局**：
>   - **传统全局**（`var` 创建）——同时也是 global object 的属性；
>   - **新型全局**（`let` / `const` / `class` 创建）——**不是** global object 的属性。

> [!info] 补充：怎么拿到 global object
> 在全局作用域用 `this`；或用环境提供的全局名：浏览器上的 `window` / `self`、Node.js 上的 `global`。（在浏览器上它严格说不是真正的 global object，而是它的 facade，但够接近。）

```javascript
// 全局作用域运行（Node.js 用户注意：别在 module 作用域跑）
var answer = 42;
console.log("answer == " + answer);
console.log("this.answer == " + this.answer);
console.log("has property? " + ("answer" in this));
// answer == 42
// this.answer == 42
// has property? true
```

```javascript
// 新开一个 window / REPL 再试
let answer = 42;
console.log("answer == " + answer);
console.log("this.answer == " + this.answer);
console.log("has property? " + ("answer" in this));
// answer == 42
// this.answer == undefined
// has property? false
```

**脱离 global object 的三个好处**：

1. **给过度拥挤的 global object 减负** —— 浏览器里不仅所有 `var` 全局都挂上去，还自动挂：所有带 `id` 的元素、大多数带 `name` 的元素、以及大量其他"自动全局"。服务器/专业术语：它**过于拥挤（dramatically overburdened）**。止住这个趋势是好事。
2. **更难被别的"发现"** —— 要用一个 `let`/`const` 全局，你必须**知道它的名字**；不能靠遍历 global object 的属性名来挖掘。（作者自嘲：这不是特别有用——想要隐私就别建全局——但**信息泄漏稍微少一点**。）
3. **可能让引擎优化得更好** —— 尤其 `const`，引擎在访问这些全局时的优化手段不能施加于 global object 的属性。

> [!warning] 高频考点：`let`/`const` 能遮蔽"自动全局"，`var` 不能
> 浏览器里 global object 是页面的 `Window` 对象，它有个 `name` 属性（强制字符串），**`var` 全局无法遮蔽它**：
> ```javascript
> // On a browser at global scope
> var name = 42;
> console.log(typeof name); // "string"
> ```
> 而 `let` / `const` 全局**能成功遮蔽它**（或任何其他自动全局 / window 属性）：
> ```javascript
> // On a browser at global scope
> let name = 42;
> console.log(typeof name); // "number"
> ```

> [!tip] 大背景
> 把 `let`/`const` 与 global object 解耦，本质上是语言**远离依赖 global object** 这一方向的一部分——后续章节尤其**第 13 章 Modules** 会继续这条线。

### const: Constants for JavaScript（p62）

#### const Basics（p62）

```javascript
const answer = 42;
console.log(answer); // 42
answer = 67;         // TypeError: invalid assignment to const 'answer'
```

> [!note] `const` = `let` 的全部规则 + 不可赋值
> 作用域规则、TDZ 等**完全相同**；唯一区别是**不能给常量赋新值**（immutable binding vs mutable binding）。
> **错误类型**：永远是 **`TypeError`**，但**文案各引擎不同**。作者吐槽：写作本书时至少有一个实现写着自相矛盾的 *"TypeError: Assignment to constant variable"*（"赋值给常量变量"）。

> [!question] `const` 只能用来消灭魔法数字吗？
> 初看好像只适合这种：
> ```javascript
> const BUSY_DISPLAY_DELAY = 300; // milliseconds
> ```
> **远不止。**作者的观察：我们确实经常改变量的值，**但同样经常并不改它们**——只是用它们存放不变的信息。

LISTING 2-2：ES5 版的 div 更新循环（看似很普通的变量用法）

```javascript
var list, n, element, text;
list = document.querySelectorAll("div.foo");
for (n = 0; n < list.length; ++n) {
    element = list[n];
    text = element.classList.contains("bar") ? " [bar]" : "[not bar]";
    element.appendChild(document.createTextNode(text));
}
```

> [!tip] 先自己找不同
> 四个变量里有一个"值从不改变"：**`list`**（是常量）；其余三个（`n`、`element`、`text`）才是真正的变量。
> 作者的作业：在**不删掉任何标识符**的前提下，用 `let`/`const` 改写它 —— 答案见 `#### const in Loop Blocks`。

#### Objects Referenced by a const Are Still Mutable（p63）

> [!warning] 本章最容易记错的一条
> `const` 不变的是**常量的值**。如果这个值是**对象引用**，**完全不意味着对象是不可变的（immutable）**——对象**依然可变（mutable）**。
> `const` 只是不让你把常量**指向另一个对象**（因为那会改变常量的值）。

```javascript
const obj = {
    value: "before"
};
console.log(obj.value);       // "before"

obj.value = "after";          // ✅ 改对象状态
console.log(obj.value);       // "after"

obj = {};                     // ❌ TypeError: invalid assignment to const 'obj'
obj = null;                   // ❌ 同理
```

> [!info] 建议复习原书图表：第 63 页 - 图 2-1 / 图 2-2
> - 图 2-1：`obj: [Ref55462]` → `(Object) value: "before"`；图 2-2：改完之后 `value: "after"` 而**引用仍是 Ref55462**。
> - 核心结论：**常量里装的是对象引用（reference），不是对象本身**；改属性没有改变常量的值，但 `obj = {}` 会。

**实战例子**（为什么这个区分很有用）：

```javascript
function addParagraph(parent, html) {
    const p = document.createElement("p");
    p.innerHTML = html;
    parent.appendChild(p);
    return p;
}
```

> [!note] 可以用 `const` 的依据
> 这段代码**只改变元素的状态**（设置 `innerHTML`），**没有改变 `p` 指向哪个元素对象**。所以 `p` 可以（也应该）是 `const`。

### Block Scope in Loops（p64）

> [!note] 本章最重要的一句话
> **每一次循环迭代都拿到属于自己的块变量**——几乎就像"每次调用函数都拿到自己的局部变量"一样。这正是**ES2015 能用块作用域终结"闭包 in loop"问题**的原因。

#### The "Closures in Loops" Problem（p64）

**LISTING 2-3：问题现场**

```javascript
function closuresInLoopsProblem() {
    for (var counter = 1; counter <= 3; ++counter) {
        setTimeout(function() {
            console.log(counter);
        }, 10);
    }
}
closuresInLoopsProblem();
// 期望 1, 2, 3 —— 实际输出 4, 4, 4
```

> [!warning] 为什么是 4、4、4
> 每个定时器要到**循环结束之后**才跑回调；那时 `counter` 已是 4。因为用 `var` 声明，`counter` 在**整个函数范围内只有一份**，三个回调**闭包同一个 `counter` 变量** → 都看到 4。
> （书中强调：`setTimeout` 本身可能也有别的手段帮忙解决这问题，这里它**只是任何异步操作的占位符**。）

**LISTING 2-4：ES5 的标准解法** —— 引入一个函数、`counter` 作实参传入，回调里用该参数：

```javascript
function closuresInLoopsES5() {
    for (var counter = 1; counter <= 3; ++counter) {
        (function(value) {       // The beginning of the anonymous function
            setTimeout(function() {
                console.log(value);
            }, 10);
        })(counter);             // The end of it, and the call to it
    }
}
closuresInLoopsES5();
// 1, 2, 3
```

**LISTING 2-5：ES2015 的解法 —— 只把 `var` 改成 `let`**：

```javascript
function closuresInLoopsWithLet() {
    for (let counter = 1; counter <= 3; ++counter) {
        setTimeout(function() {
            console.log(counter);
        }, 10);
    }
}
closuresInLoopsWithLet();
// 1, 2, 3
```

> [!note] 一个字的改动，巨大的效果
> 就像 ES5 解法里"每次调用匿名 wrapper 函数会生成各自的 `value` 形参"一样，`let` 版循环会为**每次迭代生成各自的 `counter` 变量**供定时器回调闭包。
> 只是**更高效**，且不需要额外的函数和函数调用。

#### Bindings: How Variables, Constants, and Other Identifiers Work（p66）

> [!abstract] 这一节是第 2 章的"内功"
> 要真正理解循环里的 `let`，必须知道**变量到底是什么**。规范里的答案是：**绑定（binding）**。

| 概念 | 定义 |
|---|---|
| **binding**（精确说是 **identifier binding**） | **标识符**与其**值的存储空间**之间的链接。`let` 创建的是 **mutable binding**（值可变）；`const` 创建的是 **immutable binding**（值不可变） |
| **environment object** | 装绑定的容器。规范里它被拆成 *Lexical Environment* + 它包含的 *Environment Record*——作者说这个拆分在此不重要 | 
| **outer environment 链** | 每个 environment object 都有一个指向"外层"的链接，形成**作用域链** |

```javascript
let a = 1;
const b = 2;
// 对应 environment object：
//   a → Value: 1, Type: identifier, Mutable: true
//   b → Value: 2, Type: identifier, Mutable: false
```

**outer environment 是怎么设置的**（两条规则）：

| 场景 | 外层环境 |
|---|---|
| 进入一个含块级标识符的**块** | 该块的 environment object 的外层 = **包含该块的代码**的 environment object |
| **函数调用** | 该次调用的 environment object 的外层 = **函数创建时所在的环境**（保存在函数的 `[[Environment]]` 内部插槽里）→ **这就是闭包的原理** |

> [!note] 标识符查找
> 代码需要某个标识符但当前 environment object 里没有时，就**顺着 outer 链接向外找**，一层层重复，直到 global environment（**全局变量正是这么工作的**）。

**完整走查示例**（全局作用域）：

```javascript
let x = 1;
function example() {
    const y = 2;
    return function() {
        let z = 3;
        console.log(z, y, x);
    };
}
const f = example();
f();
```

引擎执行步骤 → environment 结构：

1. 创建 **global environment（EnvObject1）**，加入 `x`、`f`、`example` 三个 binding；
2. 创建 `example` 函数，把它**保存的环境链接**设为当前环境（EnvObject1），并把 `example` binding 的值设为该函数；
3. 执行 `let x = 1;` → `x` 置为 1；
4. 执行 `const f = example();`：
   1. 为本次调用创建新 environment object（**EnvObject2**），外层设为 `example` 的保存环境（EnvObject1）；
   2. 在该环境对象里创建 binding `y`；
   3. 执行 `const y = 2;` → `y` 置为 2；
   4. 创建内部函数，把它保存的环境设为**当前环境**（EnvObject2，即本次 `example` 调用的环境）；
   5. 从调用中返回该函数；
   6. 把函数赋给 `f`；
5. 执行 `f();`：
   1. 为本次调用创建 **EnvObject3**，外层指向 `example` 那次调用的 EnvObject2，创建 binding `z`；
   2. `z` 置为 3；
   3. 执行 `console.log(z, y, x);` —— `z` 在当前环境找到；`y` 要**往上 1 层**；`x` 要**往上 2 层**。

> [!info] 建议复习原书图表：第 67–68 页 - 图 2-4
> 三个 environment object 纵向串成链：`EnvObject3 (z:3)` → `EnvObject2 (y:2)` → `EnvObject1 (x, f, example)` → Global Environment。
> 核心结论：**闭包不是一个函数"拷贝了变量"，而是这次调用所持环境对象被保留了下来**——这正是 `[[Environment]]` 插槽的意义。

**回到 `closuresInLoopsWithLet`（LISTING 2-6），引擎的完整 9 步**：

1. 为本次调用创建 environment object，称作 **CallEnvObject**；
2. 把 CallEnvObject 的 outer environment 指向 `closuresInLoopsWithLet` 函数保存的环境（此处即 global environment）；
3. 开始处理 `for`：**记住 initialization 部分里用 `let` 声明的变量清单**（本例只有一个 `counter`，也可以有更多）；
4. 为循环的 **initialization 部分**创建一个新的 environment object（外层 = CallEnvObject），在其上为 `counter` 创建 binding，值为 **1**；
5. 为**第一次迭代**创建新的 environment object **LoopEnvObject1**（外层 = CallEnvObject）；
6. 参照第 3 步的清单，在 LoopEnvObject1 上为 `counter` 创建 binding，值来自 initialization 环境对象的值（此时为 **1**）；
7. 把 **LoopEnvObject1** 设为当前 environment object；
8. 条件 `counter <= 3` 为真 → 执行循环体：创建第一个定时器函数（`timerFunction1`），把 **LoopEnvObject1** 作为它的保存环境对象；
9. 调用 `setTimeout`，把 `timerFunction1` 的引用传进去。

**第 10–15 步（第二次迭代）**：

10. 创建新的 environment object **LoopEnvObject2**（外层 = CallEnvObject）；
11. 依据第 3 步的 binding 清单，在 LoopEnvObject2 上为 `counter` 创建 binding，值设为 **LoopEnvObject1 里 `counter` 的当前值**（此处是 1）；
12. 把 LoopEnvObject2 设为当前 environment object；
13. 执行 `for` 的 increment 部分 `++counter` —— 递增的是**当前 environment object（LoopEnvObject2）**里的那个 `counter`，所以它从 1 变成 **2**；
14. 条件为真 → 执行循环体：创建第二个定时器函数 `timerFunction2`，让它持有 **LoopEnvObject2** 的引用以闭包其中的信息；
15. 调用 `setTimeout` 传入 `timerFunction2`。

第三次迭代如法炮制。

> [!info] 建议复习原书图表：第 69–71 页 - 图 2-5 / 2-6 / 2-7
> 图中 `timerFunction1/2/3` 分别指向 `LoopEnvObject1/2/3`（`counter` 分别为 1 / 2 / 3），三个 LoopEnvObject 的 outer 都指向 `CallEnvObject`，Timers List 里挂着三个 timer。
> 核心结论：**`for` 循环真正的独特之处只有一个 SPOT——它会把 initialization 里声明的 `let` binding 的值，从"上一个迭代的 environment object"拷贝到"下一个迭代的"**。而"每个块有自己的 environment object"这件事本身**完全不限于 `for`**。

> [!note] 一句话总结机制
> 循环里块作用域的机制，做的事**和 ES5 解法里的匿名函数一模一样**（给每个定时器函数一个不同的 environment object，各自持有一份 binding 拷贝——`let` 解法里是 `counter`，ES5 解法里是 `value`），只是**更高效**，且不需要额外的函数和函数调用。
> **如果你还想要老行为**：把变量声明到循环外面（这正是 `var` 当年的行为）。

#### while and do-while Loops（p71）

> [!warning] `while` / `do-while` 的区别
> 它们**没有 `for` 那样的 initialization 表达式**，所以**不会**把 initial 里声明的 binding 值向前拷贝。
> 但**与每次迭代关联的块依然各自拥有 environment object**，因此同样受益。

**LISTING 2-7：while 里的闭包**

```javascript
function closuresInWhileLoops() {
    let outside = 1;
    while (outside <= 3) {
        let inside = outside;
        setTimeout(function() {
            console.log("inside = " + inside + ", outside = " + outside);
        }, 10);
        ++outside;
    }
}
closuresInWhileLoops();
// inside = 1, outside = 4
// inside = 2, outside = 4
// inside = 3, outside = 4
```

> [!note] 输出解读
> 所有定时器回调闭包**同一个 `outside` 变量**（因为它在循环外声明，最终值是 4），但**各自闭包自己的 `inside` 变量**（每次迭代一份）。
> → 这就是"`while` 没有值向前拷贝、但块仍有自己的环境"的可观测证据。

> [!info] 建议复习原书图表：第 72 页 - 图 2-8
> `timerFunction1/2/3` 各指向自己的 `LoopEnvObject1/2/3`（`inside` = 1 / 2 / 3），三者 outer 都指向 `CallEnvObject`（其中 `outside: 4`）。
> 核心结论：**只有声明在循环体"里面"的变量才是 per-iteration 的；声明在外面的依旧共享一份**。

#### Performance Implications（p72）

> [!question] 自测题
> 你可能会想："如果引擎要为每次迭代创建 environment object、串好链、`for` 还要把迭代 binding 的值从一个拷到下一个，**我的循环不会变慢吗？**"

作者给了**两个答案**：

1. **你大概不在乎** —— 记住 premature optimization（过早优化）就是过早。**等真遇到性能问题时再去操心**。
2. **既会也不会** ——
   - **会**：如果引擎没把这层差异优化掉，开销确实更大；有些时候（包括我们的"闭包 in loop"例子）**引擎无法把差异优化掉**。
   - **不会**：其他时候（没创建闭包，或引擎能判定这些闭包不使用 per-iteration 变量），它很可能**把差异优化掉**。现代引擎做了大量优化。

> [!note] 历史事实（值得记）
> ES2015 的 `let` 刚出时，**Chrome V8 里用 `let` 做循环变量比用 `var` 明显慢**。后来随着 V8 工程师找到优化办法（在**不创建闭包**这类场景下），**这个速度差消失了**。

**真遇到循环性能/内存问题时怎么办**（两个选择）：

```javascript
// 方案 A：把变量移到外层作用域
let n;
for (n = 0; n < aReallyReallyBigNumber; ++n) {
    // ...
}
```

```javascript
// 方案 B：用匿名块把整个循环包起来，在块里声明变量
function wrappingInAnonymousBlock() {
    // ...some unrelated code...

    // Now we've identified a performance/memory problem with the per-iteration
    // initialization of 'n', so we use an anonymous block to have just one 'n'
    {
        let n;
        for (n = 0; n < aReallyReallyBigNumber; ++n) {
            // ...
        }
    }

    // ...more unrelated code...
}
wrappingInAnonymousBlock();
```

#### const in Loop Blocks（p73）

**LISTING 2-8（即前文的 LISTING 2-2）**：

```javascript
var list, n, element, text;
list = document.querySelectorAll("div.foo");
for (n = 0; n < list.length; ++n) {
    element = list[n];
    text = element.classList.contains("bar") ? " [bar]" : "[not bar]";
    element.appendChild(document.createTextNode(text));
}
```

**LISTING 2-9：ES2015 版答案**

```javascript
const list = document.querySelectorAll("div.foo");
for (let n = 0; n < list.length; ++n) {
    const element = list[n];
    const text = element.classList.contains("bar") ? " [bar]" : "[not bar]";
    element.appendChild(document.createTextNode(text));
}
```

> [!tip] 关键洞察
> 一开始你多半不会想到把 `element` 和 `text` 移进 `for` 的块里；即便想到了，也可能留它们为 `let`。
> 但它们在块里的值**从不改变**（而且**每个块各有自己的拷贝**），所以在块的这个作用域里它们就是常量——用 `const` 可以**把"我只要用它、不会改它"的意图标记出来**。

> [!question] 是否所有"不改的东西"都要写 `const`？
> **不必。**这是**风格问题**，应由团队讨论达成一致（用 / 不用 / 交给个人风格）。
> 但在**开发期**有实打实的好处：如果你想改某个同事声明为 `const` 的东西，会**立刻拿到 early error**；然后要么有意地改声明，要么就不改那个值。
> 当然，如果你的团队有完整的测试套件，这个错误**也会被找到**——只是（如作者所注）**会晚一些**。

#### const in for-in Loops（p74）

> [!note] 除了经典的四段式 `for`（initialization / test / increment / body），JavaScript 还有 `for-in`、`for-of`（第 6 章）、`for-await-of`（第 9 章）。

```javascript
var obj = {a: 1, b: 2};
for (var key in obj) {
    console.log(key + ": " + obj[key]);
}
```

> [!question] 改成 ES2015+，这里 `key` 用 `let` 还是 `const`？
> **两者都可以。**带词法声明的 `for-in` 循环**像 `while` 一样，每次迭代都有单独的 environment object**。既然循环体不改 `key`，**用 `const` 完全没问题**：
> ```javascript
> const obj = {a: 1, b: 2};
> for (const key in obj) {
>     console.log(key + ": " + obj[key]);
> }
> ```

### Old Habits to New（p74）

#### Use const or let Instead of var（p74）

- **Old habit**：用 `var`。
- **New habit**：改用 `const` 或 `let`。

> [!note] `var` 仅存的用例
> **遗留代码**场景，例如顶层写
> ```javascript
> var MyApp = MyApp || {};
> ```
> 并让同一页面加载的多个脚本各自往 `MyApp` 的不同部分写。
> **而这个场景已被 modules（第 13 章）取代。**

> [!tip] 一个反直觉的体验
> 如果你对"不打算改的变量"都用 `const`，你会发现**用 `const` 的频率远高于原本预期**——因为对于对象引用，`const` **不意味着你不能改对象状态**，只意味着不能改它指向哪个对象。
> 作者结论：**在几乎不可避免对象密集的 JS 代码里，你最终会惊讶地发现"真正的变量"少得可怜。**

#### Keep Variables Narrowly Scoped（p75）

- **Old habit**：把 `var` 全列在函数顶部（反正 `var` 会被提升到那里）。
- **New habit**：在**合理且尽可能窄**的作用域内用 `let` / `const` 声明，**提升可维护性**。

#### Use Block Scope Instead of Inline Anonymous Functions（p75）

**Old habit** —— 用内联匿名函数解决"闭包 in loop"问题：

```javascript
for (var n = 0; n < 3; ++n) {
    (function(value) {
        setTimeout(function() {
            console.log(value);
        }, 10);
    })(n);
}
```

**New habit** —— 用块作用域：

```javascript
for (let n = 0; n < 3; ++n) {
    setTimeout(function() {
        console.log(n);
    }, 10);
}
```

> 作者的评语：**Much cleaner and easier to read.**（干净得多、易读得多）

> [!warning] 但别把它当万金油
> 不要毫无理由地把**命名良好、可复用**的函数替换掉：
> ```javascript
> // If it's already like this, with a reusable named function, no need
> // to move the function code into the loop
> function delayedLog(msg, delay) {
>     setTimeout(function() {
>         console.log(msg);
>     }, delay);
> }
> // ...later...
> for (let n = 0; n < 3; ++n) {
>     delayedLog(n, 10);
> }
> ```
> **块作用域不是"函数应有的合适尺寸"的替代品**，但它是消除令人困惑的内联匿名函数的好工具。

**另一个替换：scoping function → scoping block（甚至 module）**

> [!note] 实用技巧
> 如果你在全局作用域用 scoping function 来避免创建全局变量，**现在可以用一个块替代**（或 module，第 13 章）。
> **块不一定要挂在 `if` / `for` 这类流控制语句上，它可以自由独立存在（free-standing）**：
> ```javascript
> {                         // Scoping block
>     let answer = 42;      // 'answer' is local to the block, not global
>     console.log(answer);
> }
> ```

---

## 第 3 章 New Function Features（p77）

> [!abstract] 本章主线
> 函数相关的五大件：**箭头函数**（含 lexical `this`/`super`/`new.target`/`arguments`）→ **默认参数值**（是表达式、有独立作用域、不计入 arity）→ **rest 参数**（真正的数组，取代 `arguments`）→ **`name` 属性**（ES2015 标准化了它，并让大量原本匿名的函数"有名了"）→ **块内函数声明**（历史三难局的收场：标准语义 + 遗留 web 语义）。
> 本章**明确推迟**三个主题：解构参数（第 7 章）、生成器函数（第 6 章）、`async` 函数（第 9 章）。

### Arrow Functions and Lexical this, super, etc.（p78）

#### Arrow Function Syntax（p78）

**箭头函数有两种形式**：

| 形式 | 别名 | 特征 |
|---|---|---|
| **concise body**（简洁体） | concise arrow function | 参数 + `=>` + **一个表达式**（该表达式的值即返回值）。无 `function`、无 `{}`、无 `return` |
| **function body**（函数体） | verbose arrow function（作者自称，其实比传统函数还是简洁） | 箭头后紧跟 `{`，用 `return` 返回值 |

```javascript
// ES5 传统写法
var array = [42, 67, 3, 23, 14];
var filtered = array.filter(function(entry) {
    return entry < 30;
});
console.log(filtered); // [3, 23, 14]

// 箭头函数（concise）
const array = [42, 67, 3, 23, 14];
const filtered = array.filter(entry => entry < 30);
console.log(filtered); // [3, 23, 14]
```

> [!info] 术语：`parameter` vs `argument`
> 两者经常被混用，但严格区分：**parameter（形参）是函数声明并使用的**；**argument（实参）是调用函数时传进来的具体值**。
> ```javascript
> function foo(bar) {      // bar 是 parameter
>     console.log(bar * 6);
> }
> foo(7);                  // 7 是 argument
> ```

**多个参数必须加括号** —— 否则会有歧义：

```javascript
const array = [42, 67, 3, 23, 14];
array.sort((a, b) => a - b);
console.log(array); // [3, 14, 23, 42, 67]
```

> [!warning] 为什么多参数一定要括号？
> 若不加括号写成 `array.sort(a, b => a - b);`，解析器会认为你给 `sort` 传了**两个实参**：变量 `a`，以及箭头函数 `b => a - b`。
> 单参数时括号**可选**（加了也行，为了一致性可以一直加）。**无参数**时留空括号：`setTimeout(() => console.log("timer fired"), 200);`

```javascript
// concise 形式也不必写在一行——它要求的是"一个表达式"，不是"一行"
const array = [42, 67, 3, 23, 14];
array.sort((a, b) =>
    a % 2 ? b % 2 ? a - b : -1 : b % 2 ? 1 : a - b
);
console.log(array); // [3, 23, 67, 14, 42]
```

```javascript
// verbose 形式：箭头后紧跟 { 告诉解析器这是函数体；需要显式 return
const array = [42, 67, 3, 23, 14];
array.sort((a, b) => {
    const aIsOdd = a % 2;
    const bIsOdd = b % 2;
    if (aIsOdd) {
        return bIsOdd ? a - b : -1;
    }
    return bIsOdd ? 1 : a - b;
});
console.log(array); // [3, 23, 67, 14, 42]
```

> [!note] verbose 形式两要点
> 1. **紧贴箭头之后有一个 `{`** —— 这是解析器判断"用的是 verbose 形式"的唯一依据；函数体就像传统函数那样在花括号里。
> 2. **要用 `return` 返回值** —— 不写就和传统函数一样，返回 `undefined`。
> 反过来也一样：concise 不必写在一行，verbose 也不必写成多行——**换行位置全凭你和团队的风格**。

> [!warning] 经典陷阱 ①：concise 形式返回对象字面量必须加括号
> ```javascript
> const a = ["Joe", "Mohammed", "María"];
> const b = a.map(name => {name: name});        // Doesn't work
> console.log(b);
> ```
> 结果不是对象数组，而是一堆 **`undefined`**（取决于你创建的对象，也可能是 SyntaxError）。
> **原因**：紧跟箭头的 `{` 让解析器认为你在用 verbose 形式，于是 `name: name` 成了函数体——等价于：
> ```javascript
> const b = a.map(function(name) {              // Doesn't work
>     name: name
> });
> ```
> 它没有 `return`，所以返回 `undefined`。
> **为什么这段函数体本身不是语法错误？**（本例中）因为它长得像一个 **label**（就是用来配合嵌套循环 `break` 外层循环的那个东西）后面跟一个独立的变量引用——语法有效，只是什么也不做。
>
> **解法**：用括号包住对象字面量，让解析器在箭头后看不到花括号：
> ```javascript
> const a = ["Joe", "Mohammed", "María"];
> const b = a.map(name => ({name: name}));        // Works
> console.log(b);
> ```
> 当然也可以用 verbose 形式 + `return`。这里的 `{name: name}` 还可以靠**简写属性**（第 5 章）进一步缩短为 `{name}`。

> [!warning] 经典陷阱 ②：逗号运算符 + 箭头函数（`野外很常见`）
> 因为 concise 形式在 `=>` 后需要一个**表达式**，一些程序员用**逗号运算符**来"在简洁体里干两三件事"。
> 复习逗号运算符（JS 里比较怪的一个运算符）：**求值左操作数 → 丢弃结果 → 求值右操作数并把它的值作为结果**。
> ```javascript
> function returnSecond(a, b) {
>     return a, b;
> }
> console.log(returnSecond(1, 2)); // 2
> ```
> 套用到箭头函数：
> ```javascript
> handlers = handlers.map(handler =>
>     (unregister(handler), register(handler.item))
> );
> ```
> （通常写成一行。）**括号是必须的**，否则解析器会以为你给 `map` 传了两个实参。这样写比 verbose 形式唯一省下的就是 `return` 关键字。
> 作者的中立态度：无论你认为这是逗号运算符的**巧妙用法还是滥用**，总之**你很可能在野生代码里见到**。

#### Arrow Functions and Lexical this（p82）

> [!note] 箭头函数的"主把戏"（main trick）
> 简洁本身就有用，但**不是主要价值**。主要价值是：**箭头函数没有自己的 `this`**——它们闭包捕获**创建时所在上下文**的 `this`，就像闭包捕获变量一样。

```javascript
// ES5：用变量 workaround
Thingy.prototype.delayedPrepAndShow = function() {
    var self = this;
    this.showTimer = setTimeout(function() {
        self.prep();
        self.show();
    }, this.showDelay);
};

// 箭头函数：不需要 self
Thingy.prototype.delayedPrepAndShow = function() {
    this.showTimer = setTimeout(() => {
        this.prep();
        this.show();
    }, this.showDelay);
};
```

> [!note] 箭头函数还闭包捕获什么？
> 不只是 `this`，还有：
> - **`arguments`**（自动的、伪数组形式的实参集合）；
> - **`super`** 与 **`new.target`**（第 4 章）。
> （第 1 章的 Babel 例子正是把"`this` 像变量那样被闭包捕获"编译成了 `_this = this`。）

#### Arrow Functions Cannot Be Constructors（p83）

```javascript
const Doomed = () => { };
const d = new Doomed(); // TypeError: Doomed is not a constructor
```

> [!note] 为什么必须禁止，以及好处
> - 既然没有自己的 `this`，就**没法当构造函数**：构造函数的主要目的就是**用 `this` 填充新构造的对象**（新对象是以 `this` 传入的）。不能往新对象上写属性，当构造函数就没意义 → **明确不允许**。
> - **好处：箭头函数更轻量。**传统函数必须挂一个 `prototype` 属性和一个对象给它——因为 new 出来的对象的原型是从函数的 `prototype` 取的：
> ```javascript
> function Thingy() {
> }
> var t = new Thingy();
> console.log(Object.getPrototypeOf(t) === Thingy.prototype); // true
> ```
> 引擎**无法预知**你是否会把某个传统函数当构造函数用，所以**每一个传统函数都得挂** `prototype` 属性及其对象（当然要受优化影响）。
> 箭头函数不能构造 → **它们没有 `prototype` 属性**：
> ```javascript
> function traditional() {
> }
> const arrow = () => {
> };
> console.log("prototype" in traditional); // true
> console.log("prototype" in arrow);       // false
> ```

### Default Parameter Values（p83）

```javascript
// ES5：用代码兜底
function animate(type, duration) {
    if (duration === undefined) { // (Or any of several similar checks)
        duration = 300;
    }
    // ...do the work...
}

// ES2015：声明式
function animate(type, duration = 300) {
    // ...do the work...
}
```

> [!note] 三条要点
> 1. 更简洁，**并且更便于工具支持**。
> 2. **触发条件**：调用时该参数的值是 `undefined` —— 不管是**没传实参**，还是**显式传了 `undefined`**。
> 3. 处理默认值的代码相当于**被引擎插到函数开头**（但注意：它位于**自己的作用域**里，见后）。

**LISTING 3-1：**

```javascript
function animate(type, duration = 300) {
    console.log(type + ", " + duration);
}
animate("fadeout");            // "fadeout, 300"
animate("fadeout", undefined); // "fadeout, 300" (again)
animate("fadeout", 200);       // "fadeout, 200"
```

```javascript
function animate(type = "fadeout", duration = 300) { /* ... */ }  // 都可以有默认值（OK）
function animate(type = "fadeout", duration)       { /* ... */ }  // 前面有、后面没有（也 OK）
```

> [!warning] 与某些语言不同：JS 允许"前面的参数有默认值、后面的没有"
> **LISTING 3-2：**
> ```javascript
> function animate(type = "fadeout", duration) {
>     console.log(type + ", " + duration);
> }
> animate("fadeout", 300);    // "fadeout, 300"
> animate(undefined, 300);    // "fadeout, 300" (again)
> animate("fadein",  300);    // "fadein, 300"
> animate();                  // "fadeout, undefined"
> ```
> 看起来有点怪（作者也说 arguably it is a bit odd），但根源就是"默认值只在值为 `undefined` 时生效"——而 `undefined` 既可能因为没传，也可能因为显式传了。

#### Defaults Are Expressions（p84）

> [!note] 规则
> 默认值是**表达式**，不必是字面量，**甚至可以调用函数**。
> **求值时机**：**函数调用时**，不是函数定义时；而且**只有那次调用真的需要这个默认值时才求值**。

```javascript
function animate(type, duration = getDefaultDuration(type)) {
    // ...do the work...
}
// getDefaultDuration isn’t called unless needed.

// 几乎等价于：
function animate(type, duration) {
    if (duration === undefined) {
        duration = getDefaultDuration(type);
    }
    // ...do the work...
}
```

> [!warning] 顺序规则（必背）：默认值只能用**排在它前面**的参数
> ```javascript
> function animate(duration = getDefaultDuration(type), type) {
>     // ...do the work...
> }
> animate(undefined, "dissolve"); // ReferenceError: type is not defined
> ```
> 从引擎视角看，这段代码约等于（除作用域外）：
> ```javascript
> function animate() {
>     let duration = /*...get the value of argument 0...*/;
>     if (duration === undefined) {
>         duration = getDefaultDuration(type);   // type 还在 TDZ 里！
>     }
>     let type = /*...get the value of argument 1...*/;
>     // ...do the work...
> }
> ```
> → **这与第 2 章里"在 `let` 声明前访问该变量"是同一类错误**：用到 `type` 时它正处于 **Temporal Dead Zone**。
> **一句话规则**：默认值可以引用**列在它之前**的参数，不能引用**列在它之后**的参数。

#### Defaults Are Evaluated in Their Own Scope（p85）

> [!note] 默认值的可见范围
> 可以引用：① 排在它前面的参数；② **外层作用域**里的东西（如前面例子里的 `getDefaultDuration`）。
> **不能引用：函数体里定义的任何东西，即使是被提升的那些。**

**LISTING 3-3：**（作者特意用 `var`，因为它**没有 TDZ**、会被提升到声明所在作用域的顶部——但默认值表达式**仍然不能用它**）

```javascript
function example(value = x) {
    var x = 42;
    console.log(value);
}
example(); // ReferenceError: x is not defined
```

> [!info] 建议复习原书图表：第 86 页 - 图 3-1（三层作用域）
> 三层由外到内：**Outer Scope** → **Parameter List Scope** → **Function Body Scope**。
> 图例：`function example(a = x, b = a, c = y)` 中：
> - `a = x` ✅ —— `x` 在外层作用域（参数列表作用域的父作用域）；
> - `b = a` ✅ —— `a` 在参数列表作用域里；
> - `c = y` ❌ —— `y` 在**函数体作用域**里，而那时它还不存在。
>
> 核心结论：**参数的默认值是在一个"夹在包含该函数的作用域与函数体作用域之间"的独立作用域中求值的**。

```javascript
// 概念上就像被包了一层处理默认值的函数（不是字面意义上这么实现，但非常接近）：
function example(value) {
    if (value === undefined) {
        value = x;
    }
    const exampleImplementation = () => {
        var x = 42;
        console.log(value);
    };
    return exampleImplementation();
}
example(); // ReferenceError: x is not defined
```

> [!tip] 为什么这不难理解
> 光看一个带参数列表的函数，**参数列表与函数体在视觉上天然分离**——所以"参数列表有自己的作用域"很好接受。

#### Defaults Don't Add to the Arity of the Function（p87）

> [!note] arity 定义
> 通常定义为函数的**形式声明参数个数**；在 JavaScript 里可从函数的 **`length` 属性**取得。

```javascript
function none() {
}
console.log(none.length); // 0
function one(a) {
}
console.log(one.length);  // 1
function two(a, b) {
}
console.log(two.length);  // 2
```

> [!warning] 易错点：有默认值的参数**不计入 arity**，而且会**连带导致它后面的参数也不计入**
> ```javascript
> function stillOne(a, b = 42) {
> }
> console.log(stillOne.length);    // 1
>
> function oneYetAgain(a, b = 42, c) {
> }
> console.log(oneYetAgain.length); // 1
> ```
> - `stillOne`：1 个无默认值参数 + 1 个有 → arity **1**（符合直觉）。
> - `oneYetAgain`：**`c` 自己没有默认值**，但因为**排它前面的 `b` 有**，它**也不被计入** → 仍是 **1**。这是最容易记错的一点。

> [!warning] 重要旁注：非简单参数列表（non-simple parameter list）与 strict mode
> - **simple parameter list** = 只是一串裸参数，**没有默认值、也没有其他 ES2015+ 参数特性**；反之称 **non-simple**（作者的吐槽：creative, eh?）。
> - **带 non-simple 参数列表的函数不能有 `"use strict"` 指令**：
> ```javascript
> function example(answer = 42) {
>     "use strict";        // SyntaxError: Illegal 'use strict' directive
>                          // in function with non-simple parameter list
>     console.log(answer);
> }
> ```
> **为什么是错误？** 因为如果该函数定义在 loose mode 代码里，这条指令会在函数内开启严格模式；而 non-simple 参数列表意味着**参数列表内部会发生自动处理（如套用默认值）**。那么问题来了：**参数列表里的代码算严格模式还是松散模式？**
> ```javascript
> function example(callback = o => { with (o) { return answer; } }) {
>     "use strict";
>     console.log(callback({answer: 42}));
> }
> ```
> 这该算语法错误（strict 不允许 `with`）还是不算？→ 为了避免这个混乱问题，语言干脆禁止。
> **更进一步**：为了避免解析复杂度，**即使函数定义本身已处于严格上下文**，只要参数列表是 non-simple，就**依然不能写 `"use strict"` 指令**——它**只能继承**所处上下文的严格性。

### "Rest" Parameters（p88）

> [!note] 场景
> 多数函数的参数个数是固定的，但有些函数需要接受**可变数量的参数**。典型例子：`Object.assign`（ES2015 加入）之前，几乎每个 JS 程序员的工具箱里都有一个 **`extend`**：接受一个 target 和一个或多个 source，把 source 的属性拷到 target 上。

**ES5 写法（`arguments` 伪数组）**：

```javascript
function extend(target) {
    var n, source;
    for (n = 1; n < arguments.length; ++n) {
        source = arguments[n];
        Object.keys(source).forEach(function(key) {
            target[key] = source[key];
        });
    }
    return target;
}
var obj = extend({}, {a: 1}, {b: 2});
console.log(obj); // {a: 1, b: 2}
```

> [!warning] `arguments` 的五个问题（这就是为什么需要 rest 参数）
> 1. **松散模式下有性能问题**（源于它与形式参数的联动方式）—— 用严格模式可以缓解；
> 2. **它包含全部实参** —— 你必须跳过与形参对应的那几个（这就是上例 `for` 从 `n = 1` 开始而不是 `n = 0` 的原因：要跳过 `target`）；
> 3. **它是 array-like 而不是真数组** —— 没有 `forEach`、`map` 等数组方法；
> 4. **箭头函数没有自己的 `arguments` 对象**；
> 5. **主观上**：名字别扭（`arguments`），没体现"这些实参相对于本函数"的含义。

**ES2015 的 rest 参数**：把**最后一个参数**前面加省略号 `...`，引擎会把从那个位置起的**所有实参（"剩下的"）收集成一个真正的数组**放进该参数。

```javascript
function extend(target, ...sources) {
    sources.forEach(source => {
        Object.keys(source).forEach(key => {
            target[key] = source[key];
        });
    });
    return target;
}
const obj = extend({}, {a: 1}, {b: 2});
console.log(obj); // {a: 1, b: 2}
```

```javascript
// 更进一步：既然不再需要自己的 arguments 伪数组，extend 本身可以是箭头函数
const extend = (target, ...sources) => {
    sources.forEach(source => {
        Object.keys(source).forEach(key => {
            target[key] = source[key];
        });
    });
    return target;
};
const obj = extend({}, {a: 1}, {b: 2});
console.log(obj); // {a: 1, b: 2}
```

> [!question] 一个参数都没传给 rest 参数时会怎样？
> 调用 `extend({})` —— 只给 target、不给任何 source。此时 `sources` 是 **空数组**（`[]`）。
> 这正是上面的实现**不需要先检查 `sources` 是否是数组**的原因——所以 `forEach` 直接可用。
> （设计者本来也可以让它是 `undefined`，但为了**一致性**选择了空数组。）

> [!warning] 术语纠正：`...` 不是运算符
> 你会听到别人叫它"the rest operator"，但 **`...` 不是运算符**，它只是**语法 / 记号（syntax / notation）**（此处即 rest parameter syntax/notation）。
> 更多关于 `...` 为什么不是（也不可能是）运算符的内容在第 5 章。

### Trailing Commas in Parameter Lists and Function Calls（p90）

> [!note] 痛点
> 一些编码风格会把参数逐个换行（为了放逐行注释等），调用时也常把每个实参单独成行。
> 于是**加第三个参数时**，你必须在**上一行补一个逗号**：
> - 忘了补是常见错误；
> - 而且这让一次"与那几行无关"的改动，在 commit diff 里**显示为涉及了那几行**——只因为你加了个逗号。

**ES2017 起，参数列表和实参列表都允许尾随逗号**：

```javascript
function example(
    question,   // (string) The question, must end with a question mark
    answer,     // (string) The answer, must end with appropriate punctuation
) {
    // ...
}

example(
    "Do you like building software?",
    "Big time!",
);
```

> [!warning] 关键：这是**纯语法变更**，不改变任何其他语义
> **不存在什么"第三个未命名参数"。**这个函数仍然只有两个参数，`length`（arity）仍是 **2**。
> 之后加第三个参数时，只需**新增行**，不用改已有行：
> ```javascript
> function example(
>     question,   // (string) The question, must end with a question mark
>     answer,     // (string) The answer, must end with appropriate punctuation
>     required,   // (boolean) Coerced if necessary (so default is false)
> ) {
>     // ...
> }
> example(
>     "Do you like building software?",
>     "Big time!",
>     true,
> );
> ```

### The Function name Property（p91）

> [!note] ES2015 正式标准化了函数的 `name` 属性
> 此前它在某些引擎里作为**非标准扩展**存在多年。ES2015 标准化的方式**非常有意思且强大**，效果之一是：**许多过去是匿名的函数，现在不再是匿名的了。**

**常规途径**：

```javascript
// Declaration
function foo() {
}
console.log(foo.name); // "foo"

// Named function expression
const f = function bar() {
};
console.log(f.name);   // "bar"
```

> [!note] 名字有什么用？
> **便于报告（reporting purposes）**，尤其在做错的**调用栈（call stacks）**里非常有用。

**从上下文推导名字**（这才是重点）：

```javascript
// 匿名函数表达式赋值给变量/常量 —— 依然能拿到名字
let foo = function() {
};
console.log(foo.name); // "foo"

// 不是什么"引擎魔法猜测"，规范里清楚且仔细地规定了名字何时、在哪里被设置
let foo;
foo = function() {     // 声明变量时赋值还是之后赋值都无所谓，
};                     // 关键在创建函数的那一刻
console.log(foo.name); // "foo"

// 箭头函数表达式与匿名函数表达式一视同仁
let foo = () => {
};
console.log(foo.name); // "foo"

// 对象字面量里赋值给属性 —— 函数名就是属性名
const obj = {
    foo: function() {
    }
};
console.log(obj.foo.name); // "foo"
// （用第 5 章的方法语法也一样）

// 甚至是作为默认参数值的函数
(function(callback = function() { }) {
    console.log(callback.name); // "callback"
})();
```

> [!warning] 唯一不设置名字的常见操作：赋值给**已存在对象**的属性
> ```javascript
> const obj = {};
> obj.foo = function() {
> };
> console.log(obj.foo.name); // "" - there's no name
> ```
> **为什么？** TC39 认为这种用法**信息泄漏风险太大**。设想：一个 app 用与某个用户相关的**秘密信息**做 key 缓存 handler，并且需要把 handler 传给外部代码：
> ```javascript
> cache[getUserSecret(user)] = function() {};
> ```
> 如果这个操作会给函数设置 `name`，那么**把这个 handler 函数交给第三方代码就等于泄漏了 `getUserSecret(user)` 的值**。
> → 委员会**故意**把这一操作排除在"会设置函数名的操作"之外。

### Function Declarations in Blocks（p93）

> [!abstract] 历史背景
> 多年来，**在块里放函数声明**这件规范**没有覆盖但也没有禁止**的事，各引擎可以当作"allowable extension（可允许的扩展）"自行实现。
> **ES2015 起块内函数声明进入规范**，并给出**标准语义** + **仅在 web 浏览器松散模式下生效的 "legacy web semantics"**。

```javascript
function simple() {
    if (someCondition) {
        function doSomething() {
        }
        setInterval(doSomething, 1000);
    }
}
simple();
```

> [!question] 问题的源头
> 函数声明是**被提升的**、在逐行代码之前就被处理。那么"块里的函数声明"到底是什么意思？
> 正因为语法未定义也未禁止，引擎作者可以自由定义语义 → **不同引擎做法不同** → 一团乱。

**LISTING：麻烦的例子**

```javascript
function branching(num) {
    console.log(num);
    if (num < 0.5) {
        function doSomething() {
            console.log("true");
        }
    } else {
        function doSomething() {
            console.log("false");
        }
    }
    doSomething();
}
branching(Math.random());
```

**ES5 世界里至少有三种处理方式**：

| 选项 | 做法 | 结果 |
|---|---|---|
| **1** | 直接定为 **SyntaxError**（最直观） | 报错 |
| **2** | 当成函数表达式 → 赋值（`var doSomething; if (...) { doSomething = function doSomething() {...}; } ...`） | 依随机数输出 `"true"` 或 `"false"`——**很可能是作者的本意** |
| **3** | 当成同一作用域里的多个提升声明（都提升到顶部） | **永远输出 `"false"`**（同一作用域里重复的声明，最后一个赢）——本例中多半不是作者本意，但**更符合"函数声明是被提升而非逐行处理"的事实** |

> [!note] 引擎作者们做了什么？**三种全做了。**
> 少数引擎（还有一些）走 1，一些走 2，另一些走 3。**It was a mess.**
> TC39 定义语义时的难题：**既要合理且一致，又不能让世界上大量已有代码失效**。于是他们做了两件事：
> 1. 定义**标准语义（standard semantics）**，与 ES2015 其余部分保持一致；
> 2. 定义**仅适用于 web 浏览器松散模式代码的 "legacy web semantics"**。

#### Function Declarations in Blocks: Standard Semantics（p95）

> [!note] 规则
> 标准语义**在严格模式下总是生效**（**即使在 web 浏览器上**）。
> 含义：**函数声明被有效地转换为"赋值给 `let` 变量的函数表达式"**（所以作用域限于它所在的块），并**提升到块的顶部**。

```javascript
"use strict";
function branching(num) {
    console.log(num);
    if (num < 0.5) {
        console.log("true branch, typeof doSomething = " + typeof doSomething);
        function doSomething() {
            console.log("true");
        }
    } else {
        console.log("false branch, typeof doSomething = " + typeof doSomething);
        function doSomething() {
            console.log("false");
        }
    }
    doSomething();
}
branching(Math.random());
```

等价于：

```javascript
"use strict";
function branching(num) {
    console.log(num);
    if (num < 0.5) {
        let doSomething = function doSomething() {
            console.log("true");
        };
        console.log("true branch, typeof doSomething = " + typeof doSomething);
    } else {
        let doSomething = function doSomething() {
            console.log("false");
        };
        console.log("false branch, typeof doSomething = " + typeof doSomething);
    }
    doSomething();
}
branching(Math.random());
```

> 注意：**每个声明都被有效地提升到了它所在块的顶部**（越过前面的 `console.log`）。
> 自然，运行它会**失败**——因为最后的 `doSomething` 不是函数顶层作用域里的标识符；每个块里的 `doSomething` 都是**块作用域**的。

> [!tip] 作者建议
> **使用严格模式**，以免不小心写出依赖 legacy 语义的代码。

**LISTING 3-4：能跑的版本（把函数存到外层变量）**

```javascript
"use strict";
function branching(num) {
    let f;
    console.log(num);
    if (num < 0.5) {
        console.log("true branch, typeof doSomething = " + typeof doSomething);
        f = doSomething;
        function doSomething() {
            console.log("true");
        }
    } else {
        console.log("false branch, typeof doSomething = " + typeof doSomething);
        f = doSomething;
        function doSomething() {
            console.log("false");
        }
    }
    f();
}
branching(Math.random());
```

> [!note] 运行结果
> `f` 最终指向两个函数之一，输出 `"true"` 或 `"false"`。
> **因为提升**，即便 `f = doSomething;` 写在声明**之前**，`doSomething` 在赋值时也已指向该函数。

#### Function Declarations in Blocks: Legacy Web Semantics（p96）

> [!note] 适用范围
> **仅**在 web 浏览器的**松散模式**下适用，由规范的 **Annex B** 定义（**有些引擎在浏览器之外也应用它**）。

> [!warning] 只有三种场景可跨浏览器依赖
> 规范指出：在不把块内函数声明当语法错误的前提下，只有**当时各 JS 引擎行为交集（intersection）**覆盖到的场景才可靠：
> 1. 函数被声明**且只在同一个块内被引用**；
> 2. 函数被声明、可能在同一个块内被使用，**还被一个不在该块内的内层函数定义引用**；
> 3. 函数被声明、可能在同一个块内被使用，**还在后续块内被引用**。
>
> 本章的 `branching` 例子**不属于其中任何一种**——它在两个不同的块里用同一个名字声明了两个函数，然后在这些块之后的代码里引用这个名字。
> **但如果你手上有符合这三种场景之一的遗留松散模式代码，可以预期它跨浏览器可用。**这不代表你应该写依赖 legacy web semantics 的新代码——**应该只依赖标准语义（可以用严格模式来保证这一点）**。

> [!info] legacy 语义的机制
> 与标准语义大体相同，但**除了块内的 `let` 变量之外，还在包含它的函数作用域（若不在函数里则为全局作用域）额外创建一个 `var` 变量**。
> 与块内的 `let` 不同，**这个 `var` 的赋值不会被提升到块顶，而是在代码执行到该声明时才发生**。（看着奇怪，但这是为了支持上面"交集场景"里的第 2 种。）

**LISTING 3-5（去掉 `"use strict"`，前后都加日志）**：

```javascript
function branching(num) {
    console.log("num = " + num + ", typeof doSomething = " + typeof doSomething);
    if (num < 0.5) {
        console.log("true branch, typeof doSomething = " + typeof doSomething);
        function doSomething() {
            console.log("true");
        }
        console.log("end of true block");
    } else {
        console.log("false branch, typeof doSomething = " + typeof doSomething);
        function doSomething() {
            console.log("false");
        }
        console.log("end of false block");
    }
    doSomething();
}
branching(Math.random());
```

> 这次**末尾的 `doSomething` 没有越界**。在松散模式下引擎的有效处理相当于下面这样（当然实际两个变量都叫 `doSomething`）：

```javascript
function branching(num) {
    var varDoSomething;
    console.log("num = " + num + ", typeof doSomething = " + typeof varDoSomething);
    if (num < 0.5) {
        let letDoSomething = function doSomething() {
            console.log("true");
        };
        console.log("true branch, typeof doSomething = " + typeof letDoSomething);
        varDoSomething = letDoSomething; // where the declaration was
        console.log("end of true block");
    } else {
        let letDoSomething = function doSomething() {
            console.log("false");
        };
        console.log("false branch, typeof doSomething = " + typeof letDoSomething);
        varDoSomething = letDoSomething; // where the declaration was
        console.log("end of false block");
    }
    varDoSomething();
}
branching(Math.random());
```

> [!note] 要点
> 由于函数还被赋给了一个**函数作用域的 `var` 变量**，所以它在块外也能访问；**但声明仍然在自己的块内被提升**。
> ⚠ **再次强调**：不要写依赖这些 legacy 语义的新代码；**严格模式的一致性才是正道**。

### Old Habits to New（p98）

#### Use Arrow Functions Instead of Various this Value Workarounds（p98）

**Old habit** —— 为了让回调里能访问调用上下文的 `this`，用各种 workaround：

```javascript
// Using a variable
var self = this;
this.entries.forEach(function(entry) {
    if (entry.matches(str)) {
        self.appendEntry(entry);
    }
});

// Using Function.prototype.bind
this.entries.forEach(function(entry) {
    if (entry.matches(str)) {
        this.appendEntry(entry);
    }
}.bind(this));

// Using 'thisArg'
this.entries.forEach(function(entry) {
    if (entry.matches(str)) {
        this.appendEntry(entry);
    }
}, this);
```

**New habit** —— 用箭头函数：

```javascript
this.entries.forEach(entry => {
    if (entry.matches(str)) {
        this.appendEntry(entry);
    }
});
```

#### Use Arrow Functions for Callbacks When Not Using this or arguments（p99）

```javascript
// Old habit
someArray.sort(function(a, b) {
    return a - b;
});

// New habit
someArray.sort((a, b) => a - b);
```

> [!note] 适用范围很广
> **多数数组回调**（`sort`、`forEach`、`map`、`reduce`…）、**字符串 `replace` 调用的回调**、**Promise 创建与解决的回调**（第 8 章）等等，通常都可以用箭头函数。
> 理由：**箭头函数更轻量、更简洁**。

#### Consider Arrow Functions Elsewhere As Well（p99）

```javascript
// Old habit
function initialCap(str) {
    return str.charAt(0).toUpperCase() + str.substring(1);
}

// New habit（即使不是回调，也可以考虑）
const initialCap = str =>
    str.charAt(0).toUpperCase() + str.substring(1);
```

> [!note] 取舍要点
> - 理论上箭头函数没有传统函数那套 cruft；
> - 另外可以配合 `const` 防止标识符被重新赋值（不想防止就用 `let`）。
> - **传统函数当然不会消失**：提升有时很有用；有人就喜欢 `function` 关键字把函数醒目地标记出来；而且如果追求简短，要注意
>   `let x = () => { /*...*/ };` **比** `function x() { /*...*/ }` **略长**，
>   尽管 `let x=()=>{ /*...*/ };` 确实**略短**。
> - **结论**：主要取决于你（和你团队）的风格偏好。

#### Don't Use Arrow Functions When the Caller Needs to Control the Value of this（p100）

> [!warning] New habit：**照旧用传统函数**（作者的幽默："Um...keep doing that."）
> 有些场合**必须由调用方决定 `this`**：
> - **浏览器里用 jQuery** —— 你经常希望由 jQuery 控制回调里的 `this`；
> - **用 `addEventListener` 挂 DOM 事件** —— 它会把 `this` 设为**该元素**（虽然你也可以用事件对象的 `currentTarget` 属性替代）；
> - **定义被多个对象共享的对象方法**（例如放在原型上的）—— 必须允许 `this` 在调用时被设置。
>
> → 所以在某些场合切到箭头函数是有用的，但**另一些场合，老式的传统函数（或第 4、5 章的方法语法）才是你想要的**。

#### Use Default Parameter Values Rather Than Code Providing Defaults（p100）

```javascript
// Old habit
function doSomething(delay) {
    if (delay === undefined) {
        delay = 300;
    }
    // ...
}

// New habit
function doSomething(delay = 300) {
    // ...
}
```

#### Use a Rest Parameter Instead of the arguments Keyword（p101）

- **Old habit**：在接受可变数量实参的函数里使用 `arguments` 伪数组。
- **New habit**：用 **rest 参数**。

#### Consider Trailing Commas if Warranted（p101）

```javascript
// Old habit（因为当时不允许）
function example(
    question,   // (string) The question, must end with a question mark
    answer      // (string) The answer, must end with appropriate punctuation
) {
    // ...
}
// ...
example(
    "Do you like building software?",
    "Big time!"
);

// New habit
function example(
    question,   // (string) The question, must end with a question mark
    answer,     // (string) The answer, must end with appropriate punctuation
) {
    // ...
}
// ...
example(
    "Do you like building software?",
    "Big time!",
);
```

> [!note] 收益
> 随着代码演进，往后追加参数/实参时**不需要改动原来最后一项所在的那行**。
> **However, this is a matter of style.**（作者原话：这终究是风格问题。）

---

## 第 4 章 Classes（p103）

> [!abstract] 本章主线
> 一句话：**`class` 语法并没有把 JavaScript 变成基于类的语言——它只是给"用原型实现封装 + 继承"这件事提供了声明式写法。**
> 六段式：① **class 到底是不是真的类**（哲学 + 定义）→ ② **基本语法**（constructor / 实例属性 / 原型方法 / 静态方法 / 访问器 / 计算名）→ ③ **与旧写法逐项对照** → ④ **子类化**（两条继承链、`super`、`this` 必须在 `super` 之后、`Symbol.species`、子类化内建对象、`[[HomeObject]]`、`extends null`）→ ⑤ **`new.target`**（抽象类 / final 类 / 双模函数）→ ⑥ **class 声明 vs 表达式**。
> 本章**不覆盖**可能落在 ES2020/ES2021 的公共类字段、私有字段、私有方法——那些在第 18 章。

### What Is a Class?（p104）

> [!question] 直面房间里的大象：JavaScript 真的有类吗？它只是用原型模拟类，对吧？
> 这是个流行看法，根源是**把 Java/C# 那种"基于类的语言"提供的（多半静态的）class，与计算机科学里 class 的一般概念混为一谈**。
> 但从一般意义上讲，一门语言要有类，只需提供两点：
> 1. **封装（encapsulation）** —— 把数据和方法捆绑在一起¹；
> 2. **继承（inheritance）**。
>
> **"有类（having classes）" ≠ "基于类（being class-based）"** —— 前者只要求语言支持封装与继承。**原型语言可以（也确实）拥有类**，而且在 JavaScript 发明之前就有了；它们用来满足第二个要求（继承）的机制就是**原型对象**。

> [!note] JavaScript 的位置
> - JavaScript **一直是你所能找到的最面向对象的语言之一**；至少从 ECMAScript 1 起它就能以类的方式做事。
> - 有人较真说：直到 ES5 加入 `Object.create` 直接支持继承，才算有严格意义上的类（在此之前得用辅助函数模拟 `Object.create`）。
> - 还有人更较真：连 ES5 都不算，因为它缺乏**声明式构造**与引用父类方法的简便方式。
> - **作者的定论**：这些挑剔可以停止了——**自 ES2015 起，JavaScript 有类**。

> [!info] 注释 1 的补充（p104）
> "封装"一词也可指**数据隐藏**（私有属性等），但**那不是"语言有类"的必要条件**。不过 JavaScript **确实提供**数据隐藏：通过**闭包**、通过 **`WeakMap`**（第 12 章），并且不久后还会有 **private fields**（第 18 章）。

### Introducing the New class Syntax（p104）

**LISTING 4-1：完整形态一览（一个 RGB 颜色的类）**

```javascript
class Color {
    constructor(r = 0, g = 0, b = 0) {
        this.r = r;
        this.g = g;
        this.b = b;
    }

    get rgb() {
        return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
    }

    set rgb(value) {
        // ...code shown later...
    }

    toString() {
        return this.rgb;
    }

    static fromCSS(css) {
        // ...code shown later...
    }
}

let c = new Color(30, 144, 255);
console.log(String(c));           // "rgb(30, 144, 255)"
c = Color.fromCSS("00A");
console.log(String(c));           // "rgb(0, 0, 170)"
```

这个类包含：一个 **constructor**；三个**数据属性**（`r`/`g`/`b`）；一个**访问器属性**（`rgb`）；一个**原型方法**（`toString`）；一个**静态方法**（`fromCSS`）。

> [!note] 术语约定（作者明确给过）
> - **prototype method**（原型方法）—— 也有人叫 instance method，因为通常通过实例访问；但 **prototype method 更准确**，因为真正的 instance method 应该只存在于实例上，而不是从原型继承来的。
> - **static method**（静态方法）—— 也有人叫 class method。

**首先：类定义本身。和函数一样，可以用声明或表达式**：

```javascript
// Class declaration
class Color {
}

// Anonymous class expression
let Color = class {
};

// Named class expression
let C = class Color {
};
```

> [!warning] class 声明**不是**像函数声明那样被提升的
> 它们是**像 `let` / `const` 那样被提升（或说 half-hoisted）**：**只提升标识符，不提升初始化**，并且完整带有第 2 章学的 **Temporal Dead Zone**。
> 同样地：在**全局作用域**声明 class 时，类的标识符是一个全局，但**不是 global object 的属性**。

#### Adding a Constructor（p106）

```javascript
class Color {
    constructor(r = 0, g = 0, b = 0) {
        this.r = r;
        this.g = g;
        this.b = b;
    }
}
```

> [!note] 语法要点
> **全程不用 `function` 关键字**：写 `constructor`，左括号、参数列表、右括号，然后用花括号定义 constructor body。
> （真实代码里可能会校验 `r`/`g`/`b` 的取值，示例省略了。）

> [!warning] 分号 note
> **constructor 定义与方法定义的右花括号之后没有分号** —— class body 里的 constructor/method 定义**像声明一样**，后面不带分号。
> **不过如果写了分号也能容忍** —— 语法为此做了专门的宽容处理，以免这种容易犯的错误变成 SyntaxError。

**与旧写法的等价关系**：

```javascript
// Older (~ES5) near-equivalent  —— 但这不是完全等价！
function Color(r, g, b) {
    // ...
}

// 更接近的 ES5 写法（因为 class 声明不像函数声明那样提升）：
var Color = function Color(r, g, b) {
    // ...
};
```

> [!note] 为什么新语法要"整体结构 + 内部的 constructor 定义"这种形式？
> 用旧语法时你只是定义了一个函数，**它到底是个普通函数还是某个类的构造函数，取决于你怎么用它**。
> 新语法是"为整个类写一个结构，在其中单独写 constructor 定义"，这样你就可以**在同一个容器（class 结构）里声明式地定义类的其他方面**。

> [!note] 不写 constructor 会怎样？
> 提供显式 constructor **是可选的**。如果没提供，**引擎会为你创建一个什么都不做的**，完全等价于写了 `constructor() {}`。
> **但在子类里它会做些事情**（后面讲）。

> [!warning] 用 class 定义的构造函数只能作为对象创建过程的一部分调用
> 运行 constructor 函数的起因必须是 `new`（直接或间接地对子类用 `new`），或者调用 **`Reflect.construct`**（第 14 章）。
> ```javascript
> Color();      // TypeError: Class constructor Color cannot
>               // be invoked without 'new'
> ```
> 这解决了一整类旧语法吃过的 bug：以前"本该是构造函数"的函数也能不带 `new` 被调用，导致令人困惑的结果（或者为防止这一点写出一堆臃肿代码）。
> ES5 里"臃肿代码"的样子（**相当地**禁止非 new 调用）：
> ```javascript
> // Older (~ES5) near-equivalent
> var Color = function Color(r, g, b) {
>     if (!(this instanceof Color)) {
>         throw new TypeError(
>             "Class constructor Color cannot be invoked without 'new'"
>         );
>     }
>     // ...
> };
> ```
> 上面这版**并不真的强制**它必须作为对象构造过程的一部分被调用（你仍可以用 `Color.call` / `Color.apply` 配一个已有对象来调用），但至少是个尝试。

> [!note] 更重要的是：**class 内部的代码永远是严格模式**
> 即使周围的代码不是。所以要把 ES5 例子做到位，还得把上述全部包进一个 scoping function 并在其中使用严格模式。
> 结论：**即使是一个最小化的类，你已经在健壮性上拿到了实实在在的好处，同时砍掉了样板代码。**

#### Adding Instance Properties（p108）

```javascript
class Color {
    constructor(r = 0, g = 0, b = 0) {
        this.r = r;
        this.g = g;
        this.b = b;
    }
}
```

- **至少在当下**，为实例建立属性（除了第 18 章的字段声明）的标准方式就是**在 constructor 里赋值**，和 ES5 一样。
- 由于这些属性是**通过基本赋值创建的**，它们是 **configurable、writable、enumerable** 的。
- 当然也可以赋不从构造函数参数来的值，比如让所有实例初始为黑色：

```javascript
class Color {
    constructor() {
        this.r = 0;
        this.g = 0;
        this.b = 0;
    }
}
```

> [!info] 预告（原书 p108 注释）
> 第 18 章会讲一个**大概率进 ES2020 或 ES2021、但已经因转译而被广泛使用**的特性：**公共类字段（属性）声明（public class field declarations）**。

#### Adding a Prototype Method（p108）

```javascript
class Color {
    constructor(r = 0, g = 0, b = 0) {
        this.r = r;
        this.g = g;
        this.b = b;
    }

    toString() {
        return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
    }
}
const c = new Color(30, 144, 255);
console.log(c.toString());            // "rgb(30, 144, 255)"
```

> [!warning] class 定义**不是**对象字面量 —— **不要用逗号分隔成员**
> 注意 constructor 定义与 `toString` 定义之间**没有逗号**。（写了就是 SyntaxError。）

**方法语法的四个优势**（对比 ES5 的 `Color.prototype.toString = function toString() {...}`）：

| # | 优势 | 说明 |
|---|---|---|
| 1 | **更声明式、更简洁** | ES2015 的 method syntax |
| 2 | **把它明确标记为方法** | 从而能用只有方法才有的特性，例如 **`super`** |
| 3 | **方法是 non-enumerable** | 这对原型上的方法是合理的默认旧写法做不到——ES5 版要做到必须用 `Object.defineProperty` |
| 4 | **方法不是构造函数** | 引擎**不会**给它挂 `prototype` 属性及其对象 |

```javascript
class Color {
    // ...
    toString() {
        // ...
    }
}
const c = new Color(30, 144, 255);
console.log(typeof c.toString.prototype); // "undefined"  ← 方法不是构造函数，用 new 调用会报错
```

对比 ES5（引擎无从预知哪个函数会被当构造函数，所以**每个传统函数都必须拿到 `prototype` 属性与一个对象**）：

```javascript
// Older (~ES5) near-equivalent
var Color = function Color(r, g, b) {
    // ...
};
Color.prototype.toString = function toString() {
    // ...
};
var c = new Color(30, 144, 255);
console.log(typeof c.toString.prototype); // "object"
```

> [!note] 内存效率
> 从理论上说，**方法语法比旧函数语法更省内存**。作者也很务实：实践中就算引擎已经能把 ES5 方法上多余的 prototype 属性优化掉，也不奇怪。

#### Adding a Static Method（p110）

```javascript
class Color {
    // ...

    static fromCSS(css) {
        const match = /^#?([0-9a-f]{3}|[0-9a-f]{6});?$/i.exec(css);
        if (!match) {
            throw new Error("Invalid CSS code: " + css);
        }
        let vals = match[1];
        if (vals.length === 3) {
            vals = vals[0] + vals[0] + vals[1] + vals[1] + vals[2] + vals[2];
        }
        return new this(
            parseInt(vals.substring(0, 2), 16),
            parseInt(vals.substring(2, 4), 16),
            parseInt(vals.substring(4, 6), 16)
        );
    }
}
const c = Color.fromCSS("#1E90FF");
console.log(c.toString());           // "rgb(30, 144, 255)"
```

> [!note] `static` 的含义与调用方式
> `static` 告诉引擎**把方法放在 `Color` 本身上，而不是 `Color.prototype` 上**，所以在 `Color` 上直接调用。
> ES5 里等效做法是往 `Color` 函数对象上赋属性：`Color.fromCSS = function fromCSS(css) { /* ... */ };`
> 与原型方法一样，**用方法语法意味着 `fromCSS` 没有 prototype 属性、不能被当构造函数调用**——ES5 版则有。

> [!tip] 为什么 `new this(...)` 而不是 `new Color(...)`？（p110 注释的重点，后面 `Inheriting Static Methods` 会再用）
> `fromCSS` 用 **`new this(/*...*/)`** 创建并返回新实例：调用 `Color.fromCSS(...)` 时，调用中的 `this` 被设为**访问该属性所在的对象**（此处是 `Color`），所以 `new this(...)` 等价于 `new Color(...)`。
> **正是这一点让子类调用同一个静态方法时能产出子类实例。**

> [!info] ⚠ 原文疑笔误
> `fromCSS` 里的正则 `/^#?([0-9a-f]{3}|[0-9a-f]{6});?$/i` 末尾那处 **`;?`**（允许一个可选的分号）对 CSS 颜色码而言看起来是多余的，很可能是原文笔误。此处按原文保留。

#### Adding an Accessor Property（p111）

```javascript
class Color {
    // ...

    get rgb() {
        return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
    }

    toString() {
        return this.rgb;
    }
}
let c = new Color(30, 144, 255);
console.log(c.rgb);           // "rgb(30, 144, 255)"
```

| 对比项 | class 结构中的访问器 | 对象字面量中的访问器（ES5） |
|---|---|---|
| 语法 | 与 ES5 对象字面量里定义访问器**一样** | `get x() {...}` / `set x(v) {...}` |
| **enumerable** | **non-enumerable** ✅（对原型上的东西合理） | **enumerable** |

**加 setter**（目前只有 getter，是只读的）：

```javascript
class Color {
    // ...

    get rgb() {
        return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
    }

    set rgb(value) {
        let s = String(value);
        let match = /^rgb\((\d{1,3}),(\d{1,3}),(\d{1,3})\)$/i.exec(
            s.replace(/\s/g, "")
        );
        if (!match) {
            throw new Error("Invalid rgb color string '" + s + "'");
        }
        this.r = parseInt(match[1], 10);
        this.g = parseInt(match[2], 10);
        this.b = parseInt(match[3], 10);
    }

    // ...
}
let c = new Color();
console.log(c.rgb);           // "rgb(0, 0, 0)"
c.rgb = "rgb(30, 144, 255)";
console.log(c.r);             // 30
console.log(c.g);             // 144
console.log(c.b);             // 255
console.log(c.rgb);           // "rgb(30, 144, 255)"
```

> [!note] 旧写法之痛
> ES5 里如果你想把访问器加到 prototype 属性**现有的那个对象上**（而不是用一个新对象替换它），写法相当难受：
> ```javascript
> // Older (~ES5) near-equivalent
> Object.defineProperty(Color.prototype, "rgb", {
>     get: function() {
>         return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
>     },
>     set: function(value) {
>         // ...
>     },
>     configurable: true
> });
> ```

**静态访问器也能定义**（作者说可能比较少见）——只需在访问器前加 `static`：

```javascript
class StaticAccessorExample {
    static get cappedClassName() {
        return this.name.toUpperCase();
    }
}
console.log(StaticAccessorExample.cappedClassName); // STATICACCESSOREXAMPLE
```

#### Computed Method Names（p112）

> [!note] 场景
> 有时你想创建的**方法名是在运行时确定的**，而不是字面写在代码里的。**在使用 **Symbol**（第 5 章）时尤其重要。**

```javascript
// Older (~ES5) example
var name = "foo" + Math.floor(Math.random() * 1000);
SomeClass.prototype[name] = function() {
    // ...
};

// ES2015
let name = "foo" + Math.floor(Math.random() * 1000);
class SomeClass {
    [name]() {
        // ...
    }
}
```

> [!note] 方括号的规则与属性访问器里的完全一致
> 1. 里面可以放**任意表达式**；
> 2. 表达式**在类定义被求值时**求值；
> 3. 若结果**不是字符串或 Symbol**，就**被转换成字符串**；
> 4. 结果用作方法名。

**静态方法与访问器方法也能用计算名**：

```javascript
class Guide {
    static [6 * 7]() {
        console.log("Life, the Universe, and Everything");
    }
}
Guide["42"](); // "Life, the Universe, and Everything"
```

### Comparing with the Older Syntax（p113）

> [!info] 建议复习原书代码：第 113–115 页 - LISTING 4-2（新语法）vs LISTING 4-3（旧语法）
> 两边都是同一个完整的 `Color` 类。核心结论：**功能等价，但新语法少了三类样板**——① `this instanceof` 校验；② `Object.defineProperty` 定义访问器并设置 `configurable: true`；③ 顶部 `"use strict";` + scoping function。
> 另外旧式版用 `this.r = r || 0;` 兜底参数（会误伤 `0`）而新式版用默认参数 `r = 0`——**这正是第 3 章默认参数的收益**。

**LISTING 4-3 的关键片段（旧语法）**：

```javascript
"use strict";
var Color = function Color(r, g, b) {
    if (!(this instanceof Color)) {
        throw new TypeError(
            "Class constructor Color cannot be invoked without 'new'"
        );
    }
    this.r = r || 0;
    this.g = g || 0;
    this.b = b || 0;
};

Object.defineProperty(Color.prototype, "rgb", {
    get: function() {
        return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
    },
    set: function(value) { /* ... */ },
    configurable: true
});

Color.prototype.toString = function() {
    return this.rgb;
};
Color.fromCSS = function(css) { /* ... */ };
```

### Creating Subclasses（p115）

> [!note] 新语法真正的优势在这里
> 在 ES5 里，**仅仅是"建立构造函数之间的继承"就相当复杂且易错**；**在子类里使用方法的"super 版本"更是如此**。用 class 语法，这些困难**统统被扫荡掉了**。

```javascript
class ColorWithAlpha extends Color {
}
```

> **真的就这一行。**就这么一句 `extends` 做了四件事：
> 1. 创建 **`ColorWithAlpha`** 这个**子类构造函数**；
> 2. 让 **`Color`（超类构造函数）成为 `ColorWithAlpha` 的原型** —— 于是 `Color` 上的任何**静态属性/方法**都能从 `ColorWithAlpha` 访问。（作者提醒：一个函数的原型不是 `Function.prototype` 而是别的函数，这个想法很新，可能让人有点惊讶。）
> 3. 创建**子类原型对象** `ColorWithAlpha.prototype`；
> 4. 让 **`Color.prototype` 成为该对象的原型** —— 于是用 `new ColorWithAlpha` 创建的对象继承超类的属性和方法。

> [!info] 建议复习原书图表：第 116 页 - 图 4-1（第 124 页的图 4-2 是它的副本）
> 图中是**两条平行的继承链**：
> - **构造函数链**：`ColorWithAlpha` → `Color` → `Function.prototype` → `Object.prototype`
> - **由这些构造函数创建的对象链**：`ColorWithAlpha.prototype` → `Color.prototype` → `Object.prototype`
>
> 核心结论：**静态成员的继承走"构造函数链"，实例成员的继承走"prototype 链"——两条链必须同时建立，`extends` 一次做到。**

**LISTING 4-4 的用法**：

```javascript
class ColorWithAlpha extends Color {
}

// Usage:
const c = new ColorWithAlpha(30, 144, 255);
console.log(String(c)); // "rgb(30, 144, 255)"
```

> [!note] 为什么没写 constructor 也能用？
> 因为引擎提供了**默认 constructor**。但它**不是**基类那种"什么都不做"的默认——**子类的默认 constructor 会调用超类的构造函数，并把它收到的所有实参传过去**。
> ⚠ 术语纠正（作者明确）：你可能听人说"子类**继承了** constructor"——**并没有**；引擎**创建了一个单独的函数**去调用超类构造函数。
> 作者评价：**This is a very powerful default**（非常强大的默认行为）——多数情况下子类根本不需要写显式 constructor。

> [!warning] 与 Java / C# 的重要差异（p118 边栏，高频考点）
> Java/C#（及许多同类语言）的默认构造函数**不接受参数**，并以无参方式调用超类构造函数：
> ```java
> // Java
> Subclass() {
>     super();
> }
> ```
> ```csharp
> // C#
> Subclass() : base() {
> }
> ```
> **而 JavaScript 子类的默认构造函数接受任意数量的实参，并把全部都传进去**：
> ```javascript
> // JavaScript
> constructor(/*...any number of parameters here...*/) {
>     super(/*...all are passed to super here...*/);
> }
> ```
> **原因**：JavaScript 不像 Java/C# 那样有**函数重载（overloading）和函数签名**的概念。Java/C# 里你可以有多个重载的构造函数，各自接受不同数量/类型的参数；**JavaScript 只有一个构造函数**，参数列表的种种变化都在它内部处理。
> 所以让默认版本**把收到的所有实参传给超类**比传一个都没有更合理——这样"不需要改变构造函数接受什么"的子类**可以完全不写 constructor**。

**ES5 近似等价写法**（对比之下，样板多、易错，而且**没有**把 `Color` 的静态属性方法挂到 `ColorWithAlpha` 上）：

```javascript
// Older (~ES5) near-equivalent
var ColorWithAlpha = function ColorWithAlpha() {
    Color.apply(this, arguments);
};
ColorWithAlpha.prototype = Object.create(Color.prototype);
ColorWithAlpha.prototype.constructor = ColorWithAlpha;
```

#### The super Keyword（p119）

`super` 用于在构造函数和方法里**引用超类的相关方面**，两种用法：

| 用法 | 含义 |
|---|---|
| **`super()`** | 在子类构造函数中，像调用函数那样调用它 —— **创建对象**，并让超类完成对该对象的初始化 |
| **`super.property` / `super.method()`** | 访问超类**原型**上的属性和方法（点号或方括号记号均可：`super.property` 或 `super["property"]`） |

> [!info] 预告（p119 注释）
> `super` **不只用于类**。第 5 章会看到：在**用对象字面量创建**的对象的方法里，`super` 也同样可用。

#### Writing Subclass Constructors（p119）

> [!note] 前提
> `ColorWithAlpha` 需要一个 `Color` 没有的属性：**不透明度（opacity）**，用 `a`（alpha）存储，取值 **0–1（含）**，例如 `0.7` 表示 70% 不透明（30% 透明）。
> 脚注解释为何叫 alpha：`ColorWithAlpha` 用 **RGBA**，其中的 **A 就是 alpha**，指存储/传输透明度信息的"alpha 通道"。

```javascript
class ColorWithAlpha extends Color {
    constructor(r = 0, g = 0, b = 0, a = 1) {
        super(r, g, b);
        this.a = a;
    }
}
```

> `ColorWithAlpha` **做的第一件事**就是调用 `super`，传入 `r`/`g`/`b` —— 这**创建了对象**并让 `Color` 完成初始化。

```javascript
// Older (~ES5) near-equivalent
var ColorWithAlpha = function ColorWithAlpha(r, g, b, a) {
    Color.call(this, r, g, b);
    this.a = a;
};
```

> [!warning] ★ 高频考点：class 里**对象不是一开始就存在的**
> ES5 里，对象在 `ColorWithAlpha` 第一行代码运行**之前**就已创建 —— 所以两行顺序可以颠倒（虽然这是坏习惯）：
> ```javascript
> var ColorWithAlpha = function ColorWithAlpha(r, g, b, a) {
>     this.a = a;                 // Works even though it's before the call to Color
>     Color.call(this, r, g, b);
> };
> ```
> **用 class 不行。**在 `ColorWithAlpha` 代码的开头，**对象还没有被创建**。如果你试图使用 `this`，会报错。
> **只有调用了 `super` 之后才能用 `this`。**

**LISTING 4-5：在 super 之前访问 this**：

```javascript
class Color {
    constructor(r = 0, g = 0, b = 0) {
        this.r = r;
        this.g = g;
        this.b = b;
    }
}

class ColorWithAlpha extends Color {
    constructor(r = 0, g = 0, b = 0, a = 1) {
        this.a = a;                  // ERROR HERE
        super(r, g, b);
    }
}

// Usage:
const c = new ColorWithAlpha(30, 144, 255, 0.5);
```

> [!note] 实际报错文案因引擎而异（记住是 ReferenceError 家族）：
> - `ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor`
> - `ReferenceError: must call super constructor before using |this| in ColorWithAlpha class constructor`
> - `ReferenceError: this is not defined`

**三条硬性规则**：

1. 在 `super()` 之前**不能用 `this`**（也不能用任何实例相关的东西）；
2. 可以在调用 `super` 之前写代码，只要它不用 `this`；
3. **必须在子类构造函数里的某处调用 `super`** —— 不调用，构造函数返回时会出错；
4. **`super` 不能调用两次** —— 对象已经存在了，不能再"创建"一次。

> [!note] 为什么要有这个要求？
> 为了保证**正在构造的对象是从基类向上逐层完成初始化的**。

#### Inheriting and Accessing Superclass Prototype Properties and Methods（p121）

**覆盖（override）**很简单 —— 子类写自己的 `toString`：

```javascript
class ColorWithAlpha extends Color {
    // ...

    toString() {
        return "rgba(" + this.r + ", " +
                         this.g + ", " +
                         this.b + ", " +
                         this.a + ")";
    }
}
```

**需要调用超类版本**（LISTING 4-6）：给 `Color` 加一个计算亮度（luminance）的 `brightness` 方法：

```javascript
class Color {
    // ...

    brightness() {
        return Math.sqrt(
            (this.r * this.r * 0.299) +
            (this.g * this.g * 0.587) +
            (this.b * this.b * 0.114)
        );
    }
}
```

> [!note] 那三个常数在做什么
> 作者不展开数学（并指出这只是 luminance 的**一种**定义，还有别的），这三个常数用于调整三色权重，以适应**人眼对红、绿、蓝亮度感知不同**这一事实。

`ColorWithAlpha` 需要自己的版本 —— 至少要按透明度把亮度调暗，理想情况下还要知道背后的背景色（因为背景色会**部分透出来**）：

```javascript
class ColorWithAlpha extends Color {
    // ...

    brightness(bgColor) {
        let result = super.brightness() * this.a;
        if (bgColor && this.a !== 1) {
            result = (result + (bgColor.brightness() * (1 - this.a))) / 2;
        }
        return result;
    }
}
```

> [!note] 机制
> 显然 `this.methodName()` 行不通（那会调用自己），必须**上溯一层** → `super.methodName()`。
> 这里用 `super.brightness()` 取 `Color` 算出的基础亮度，再套用不透明度；若给了背景色且当前色不完全不透明，则把背景色亮度也计入。

**LISTING 4-6 的运行结果（真实数值，复习时用来验证）**：

```javascript
// Start with dark gray, full opacity
const ca = new ColorWithAlpha(169, 169, 169);
console.log(String(ca));                      // "rgba(169, 169, 169, 1)"
console.log(ca.brightness());                 // 169
// Make it half-transparent
ca.a = 0.5;
console.log(String(ca));                      // "rgba(169, 169, 169, 0.5)"
console.log(ca.brightness());                 // 84.5
// Brightness when over a blue background
const blue = new ColorWithAlpha(0, 0, 255);
console.log(ca.brightness(blue));             // 63.774477345571015
```

> [!info] ES5 里同一件事的三种写法，全都别扭（p124）
> ```javascript
> // Older (~ES5) near-equivalent
> ColorWithAlpha.prototype.brightness = function brightness(bgColor) {
>     var result = Color.prototype.brightness.call(this) * this.a;   // ← 显式引用 Color，重构父类时不利
>     if (bgColor && this.a !== 1) {
>         result = (result + (bgColor.brightness() * (1 - this.a))) / 2;
>     }
>     return result;
> };
>
> // 变体 1：用 Object.getPrototypeOf 取原型
> var superproto = Object.getPrototypeOf(ColorWithAlpha.prototype);
> var result = superproto.brightness.call(this) * this.a;
>
> // 变体 2：两次 Object.getPrototypeOf
> var superproto = Object.getPrototypeOf(Object.getPrototypeOf(this));
> var result = superproto.brightness.call(this) * this.a;
> ```
> **全都 awkward，全都得自己用 `call` 管理 `this`。ES2015+ 里 `super` 直接替你处理了。**

> [!warning] 补充
> 该语法**不只用于方法**——也可以用它访问原型上的**非方法属性**。但 class 的原型对象上很少放非方法属性，更少直接访问它们（而不是通过实例访问）。

#### Inheriting Static Methods（p124）

**LISTING 4-7：在子类上调用超类定义的静态方法**

```javascript
const ca = ColorWithAlpha.fromCSS("#1E90FF");
console.log(String(ca));                      // "rgba(30, 144, 255, 1)"
console.log(ca.constructor.name);             // "ColorWithAlpha"
console.log(ca instanceof ColorWithAlpha);    // true
```

> [!note] 两个关键观察
> 1. **`fromCSS` 定义在 `Color` 上，却能在 `ColorWithAlpha` 上调用**；
> 2. 而且结果是 **`ColorWithAlpha` 实例，不是 `Color` 实例**。

> [!info] 建议复习原书图表：第 125 页 - 图 4-2（两条继承链）
> 核心结论：**"构造函数的继承链"是 ES2015 的新东西** —— ES5 及更早**没有标准方式**让一个真正的 JavaScript 函数的原型不是 `Function.prototype`。（本书 p124 原文此处写作 "Up through ES5"，与 p116 的同源表述一致；注意本书前文 p82 提到过 "Up through ES5, there was no ..." 的同义表达。）
> 让**子类的构造函数以超类构造函数为原型**、从而继承它的属性和方法，**非常自然**。

**为什么返回的是子类实例？**（回到 `fromCSS` 的实现）

```javascript
return new this(          // ← 关键
    parseInt(vals.substring(0, 2), 16),
    parseInt(vals.substring(2, 4), 16),
    parseInt(vals.substring(4, 6), 16)
);
```

> [!note] 答案
> 因为它是用 **`new this`** 而不是 `new Color` 创建对象。
> 调用 `Color.fromCSS` 时，调用里的 `this` 是 `Color`；调用 `ColorWithAlpha.fromCSS` 时，`this` 是 `ColorWithAlpha` —— 于是 `new this` 调用的就是**那个**构造函数。
> （建议动手：把书中的 `accessing-static-method-through-subclass.js` 复制一份、改成 `new Color` 试试。）

#### super in Static Methods（p126）

> [!note] 前提
> 既然**子类构造函数真正继承自超类构造函数**，你就可以在**静态**子类方法里用 `super` 引用超类版本。

**LISTING 4-8：给 `ColorWithAlpha.fromCSS` 增加第二个参数（不透明度）**

```javascript
class ColorWithAlpha extends Color {
    // ...

    static fromCSS(css, a = 1) {
        const result = super.fromCSS(css);
        result.a = a;
        return result;
    }
}

const ca = ColorWithAlpha.fromCSS("#1E90FF", 0.5);
console.log(String(ca));                      // "rgba(30, 144, 255, 0.5)"
```

> 实现就是**先调用 `super.fromCSS`，再给结果对象加上 opacity**。

#### Methods Returning New Instances（p126）

> [!note] 两种返回新实例的场景
> **静态方法**（如 `Color.fromCSS`）和**实例方法**（如数组上的 `slice`、`map`）。

| 场景 | 拿到构造器的方式 |
|---|---|
| **静态方法**里 | `new this(/*...*/)`（上面已有例子） |
| **实例方法**里 | `this.constructor`（因为 `this.constructor` 通常指该对象的构造函数） |

```javascript
// Color 的一个实例方法：返回亮度为一半的颜色
halfBright() {
    const ctor = this.constructor || Color;
    return new ctor(
        Math.round(this.r / 2),
        Math.round(this.g / 2),
        Math.round(this.b / 2)
    );
}
```

> [!question] 痛点：如果某个子类希望这些方法返回**基类**实例怎么办？
> 用当前实现，你必须**逐个覆盖**——一个方法还好，`Color` 若有很多创建实例的操作，你就要覆盖全部。（想想数组那些创建新数组的方法 `slice`/`map`…要在一个数组子类里全覆盖有多麻烦。）
> **更好的替代：`Symbol.species`。**

> [!info] 关于 Symbol（先记住这么多，第 5 章细讲）
> - 一种新的**原始类型**；
> - 可以用作**属性键**（像字符串那样，但它们不是字符串）；
> - 有一批"**well known**"的，挂在 `Symbol` 函数上作为属性，包括这里要用的 **`Symbol.species`**。

**species 模式**：方法不再直接用 `this` / `this.constructor`，而是**查 `this` / `this.constructor` 上的 `Symbol.species` 属性**来决定用哪个构造函数；若结果是 `null` 或 `undefined`，就用**类定义的默认值**。

```javascript
// 静态方法形态
static fromCSS(css) {
    // ...
    let ctor = this[Symbol.species];
    if (ctor === null || ctor === undefined) {
        ctor = Color;
    }
    return new ctor(/*...*/);
}

// 由于 null/undefined 都是 falsy，而构造函数按定义永不 falsy，可简化为：
static fromCSS(css) {
    // ...
    const ctor = this && this[Symbol.species] || Color;
    return new ctor(/*...*/);
}
```

```javascript
// 原型方法形态
halfBright() {
    const ctor = this && this.constructor &&
                 this.constructor[Symbol.species] || Color;
    return new Color(
        Math.round(this.r / 2),
        Math.round(this.g / 2),
        Math.round(this.b / 2)
    );
}
```

> [!tip] 第 19 章的预告
> 第 19 章讲的**可选链**能把 `halfBright` 的第一句简化为：`const ctor = this?.constructor?.[Symbol.species] || Color;`

> [!note] 为什么代码写得这么"防御性"？
> 因为 **class 里的代码处于严格模式，`this` 可以是任意值（包括 `undefined`）**，所以要检查 `this` 是否为 truthy。

**基类定义 species 的巧妙写法 —— 一个返回 `this` 的访问器**：

```javascript
class Color {
    static get [Symbol.species]() {
        return this;
    }
    // ...
}
```

> [!note] 效果
> **子类不覆盖** `Symbol.species` 时，效果**完全等同于 `new this(/*...*/)`**（用调用该方法的那个构造函数：`Color` 或 `ColorWithAlpha`）；**子类覆盖**了，就用覆盖里的构造函数。

**LISTING 4-9：一个更贴近标准库用法的综合示例（`using-Symbol-species.js`）**

```javascript
class Base {
    constructor(data) {
        this.data = data;
    }

    static get [Symbol.species]() {
        return this;
    }

    static create(data) {
        // Doesn't use `Symbol.species`
        const ctor = this || Base;
        return new ctor(data);
    }

    clone() {
        // Uses `Symbol.species`
        const ctor = this && this.constructor &&
                     this.constructor[Symbol.species] || Base;
        return new ctor(this.data);
    }
}
// Sub1 uses the default behavior, which is often what you want
class Sub1 extends Base {
}

// Sub2 makes any method that respects the pattern use Base instead of Sub2
class Sub2 extends Base {
    static get [Symbol.species]() {
        return Base;
    }
}

const a = Base.create(1);
console.log(a.constructor.name);        // "Base"
const aclone = a.clone();
console.log(aclone.constructor.name);   // "Base"

const b = Sub1.create(2);
console.log(b.constructor.name);        // "Sub1"
const bclone = b.clone();
console.log(bclone.constructor.name);   // "Sub1"

const c = Sub2.create(3);
console.log(c.constructor.name);        // "Sub2"
const d = new Sub2(4);
console.log(d.constructor.name);        // "Sub2"
console.log(d.data);                    // 4
const dclone = d.clone();
console.log(dclone.constructor.name);   // "Base"
console.log(dclone.data);               // 4
```

> [!note] 结果解读（p130）
> `Sub1.create(2)` 创建 `Sub1` 实例，**对它的实例调 `clone` 也创建 `Sub1` 实例**；
> `Sub2.create(3)` 创建 `Sub2` 实例，但**对 `Sub2` 实例调 `clone` 创建的是 `Base` 实例**。

> [!warning] 为什么默认值要写显式的 `Base`（或 `Color`）而不是用 `this`？
> 这正是**内建类如 `Array` 的做法**。它们本可以用 `this`（静态方法里）或 `this.constructor`（原型方法里）作默认，但**用显式默认值的意义在于**：给"子类的子类"一个途径去要求**最初的默认值**，而不是当前子类的构造函数。
> ```javascript
> class Sub extends Base {
> }
>
> class SubSub1 extends Sub {
> }
>
> class SubSub2 extends Sub {
>     static get [Symbol.species]() {
>         return null;
>     }
> }
>
> const x = new SubSub1(1).clone();
> console.log(x.constructor.name); // "SubSub1"
>
> const y = new SubSub2(2).clone();
> console.log(y.constructor.name); // "Base", not "SubSub2" or "Sub"
> ```
> → `SubSub2` 的 `clone` 用的是 **`Base` 的默认值**，而不是某个子类的东西。

> [!info] 标准库的实际取向（p129）
> **标准库中用 species 模式的对象，只把它用于原型方法和实例方法，不用于静态方法。**
> 两个理由：① 静态方法里没有强烈理由用它；② 用了会出现 `ColorWithAlpha.fromCSS` 返回 `Color` 实例这种**奇怪甚至误导性**的代码。

#### Subclassing Built-ins（p131）

> [!note] 历史修复
> 在 ES5 里，某些内建构造函数（如 **`Error`** 和 **`Array`**）**出了名地无法正确子类化**；**ES2015 修复了这一点**。
> 用 class 子类化内建对象**和子类化任何其他东西一样**。（也可以不用 class、通过 `Reflect.construct` 来做，第 14 章。）

**LISTING 4-10：`Elements extends Array`**

```javascript
class Elements extends Array {
    select(source) {
        if (source) {
            if (typeof source === "string") {
                const list = document.querySelectorAll(source);
                list.forEach(element => this.push(element));
            } else {
                this.push(source);
            }
        }
        return this;
    }

    style(props) {
        this.forEach(element => {
            for (const name in props) {
                element.style[name] = props[name];
            }
        });
        return this;
    }
}

// Usage
new Elements()
    .select("div")
    .style({color: "green"})
    .slice(1)
    .style({border: "1px solid red"});
```

**"Usage" 代码逐步做了什么**：

1. 创建 `Elements` 实例（`Array` 的子类）；
2. 用它的 `select` 方法把页面上**所有 div 元素**加进该实例（用数组方法 `push` 添加）；
3. 给这些元素设置**绿色文字**；
4. 用数组方法 **`slice`** 创建一个**新的 `Elements` 实例**，只取第 2、第 3 个 div；
5. 给这些 div 加**红色边框**。

> [!note] 关键观察
> 用 `slice` 创建的是**新的 `Elements` 实例，而不只是一个新的 `Array`** —— 因为 **`Array` 使用了上一节的 `Symbol.species` 模式**，而 `Elements` 没有覆盖默认值。

> [!info] 实现上的建议（p132）
> 真实实现里，你大概会**把选择器传进 `Elements` 构造函数**，而不是构造后再调一次 `select` 来填充。但要稳健地做到这点，需要用到尚未学到的特性（**iterable spread**，第 6 章）。想提前看的话，参看书里下载包中的 `subclassing-array-using-later-chapter-features.js`（它还用了 `for-of`〔第 6 章〕、`Object.entries`〔第 5 章〕和**解构**〔第 7 章〕）。

#### Where super Is Available（p132）

> [!note] 术语的精确化（ES2015 带来的新区分）
> ES2015 之前，"method" 在 JavaScript 里被**宽松地**用来指任何赋给对象属性的函数（或只指那些用 `this` 的）。
> **从 ES2015 起**，虽然有这个说法仍常见（informally），但**真正的 method 与"赋给属性的函数"之间有了区别**：
> **真正的方法内部的代码可以访问 `super`；传统函数赋给属性的则不可以。**

**LISTING 4-11：证明它**

```javascript
class SuperClass {
    test() {
        return "SuperClass's test";
    }
}
class SubClass extends SuperClass {
    test1() {
        return "SubClass's test1: " + super.test();
    }
}
SubClass.prototype.test2 = function() {
    return "SubClass's test2: " + super.test();      // ERROR HERE
};

const obj = new SubClass();
obj.test1();
obj.test2();
```

> [!warning] 报错性质
> 引擎会**拒绝解析**这段代码（在标注的那一行抱怨没有预料到 `super`）。
> **为什么不行？** 因为**方法拥有指向"它们被创建在哪个对象上"的链接，而赋给属性的传统函数没有**。

**机制：`[[HomeObject]]`**

```javascript
// Pseudocode：super.foo 这类属性查找操作的流程
let method = (the running method);
let homeObject = method.[[HomeObject]];
let proto = Object.getPrototypeOf(homeObject);
let value = proto.foo;
```

> [!question] 反问：为什么 `super` 不能基于 `this`？它不就是去" `this` 的原型"或"`this` 的原型的原型"找吗？
> **不行。** 看 LISTING 4-12 的三层继承：
> ```javascript
> class Base {
>     test() {
>         return "Base test";
>     }
> }
> class Sub extends Base {
>     test() {
>         return "Sub test > " + super.test();
>     }
> }
> class SubSub extends Sub {
>     test() {
>         return "SubSub test > " + super.test();
>     }
> }
>
> // Usage:
> const obj = new SubSub();
> console.log(obj.test()); // SubSub test > Sub test > Base test
> ```
> 对象 `obj` 的原型链：**`obj` → `SubSub.prototype` → `Sub.prototype` → `Base.prototype` → `Object.prototype`**

> [!info] 为什么基于 `this` 会崩（原书的核心论证，务必跟一遍）
> 假设 `super` 基于 `this`，并且"因为用在原型方法里所以它知道该往上走两层"。
> 1. 调用 `obj.test` 时 `this` = `obj`。用 `super.test()`：取"原型的原型"——`obj` 的原型是 `SubSub.prototype`，它的原型是 `Sub.prototype` → 从 `Sub.prototype` 拿到 `test`。**到此为止一切正常。**
> 2. 然后它**以 `this` = `obj`** 调用 `Sub.prototype` 的 `test`。
> 3. `Sub.prototype.test` 的代码里**也调用了 `super.test()`**。此时引擎**卡住了**：`this` 仍然是 `obj`，所以"this 的原型的原型"**还是 `Sub.prototype`**，于是它**只会跑回同一个地方**。
>
> LISTING 4-13 把这个死循环具象化（伪 super 版）：
> ```javascript
> function getFakeSuper(o) {
>     return Object.getPrototypeOf(Object.getPrototypeOf(o));
> }
> class Base {
>     test() {
>         console.log("Base's test");
>         return "Base test";
>     }
> }
> class Sub extends Base {
>     test() {
>         console.log("Sub's test");
>         return "Sub test > " + getFakeSuper(this).test.call(this);
>     }
> }
> class SubSub extends Sub {
>     test() {
>         console.log("SubSub's test");
>         return "SubSub test > " + getFakeSuper(this).test.call(this);
>     }
> }
>
> // Usage:
> const obj = new SubSub();
> console.log(obj.test()); // "SubSub's test", then "Sub's test" repeatedly
>                          // until a stack overflow error occurs
> ```
> → 因为 `Sub.prototype.test` 反复调用自己，**最终抛 stack overflow**。

> [!info] 建议复习原书图表：第 133–135 页 - 图 4-3 / 图 4-4
> 图 4-3：三层原型链。图 4-4：三个 `test` 函数各自带着自己的 `[[HomeObject]]`（分别指向 `Base.prototype`、`Sub.prototype`、`SubSub.prototype`）。
> 核心结论：**方法必须携带"定义在哪个对象上"的信息（`[[HomeObject]]`），引擎才能取该对象的原型去访问 super 版本**——这就是 `super` 不能基于 `this` 的根本原因。
> 走查：`obj.test` 的 `[[HomeObject]]` 是 `SubSub.prototype` → 取其原型得 `Sub.prototype` → 调其 `test`；处理 `Sub.prototype.test` 里的 `super.test()` 时，取 `Sub.prototype.test` 的 `[[HomeObject]]`（`Sub.prototype`）的原型 → `Base.prototype` → 调其 `test`。

> [!warning] 重要推论：Mixin 的陷阱（p135）
> **把方法从一个对象拷到另一个对象**（熟悉的做法：mixin —— 带工具函数的对象，被拷进多个原型）**不会改变该方法的 `[[HomeObject]]`**。
> 后果：如果你在 mixin 方法里用 `super`，它**继续使用原 home 对象的原型，而不是被拷到的那个对象的原型** —— 这会在"方法原来的家"与"你把它拷到的对象"之间造成**微妙的串扰**。
> - 有意为之（就是要使用 mixin 原父级的某个特性）→ 没问题；
> - 期待 `super` 在新家的继承链里工作 → **这是 bug**。
>
> 历史插曲：ES2015 开发过程中曾有一个函数可以**修改方法的 `[[HomeObject]]`**（专门为了支持 mixin），但**在规范完成前被移除，此后也没再加回来**。
> → 目前的可行策略三选一：**用传统函数定义 mixin**；或**不在其中用 `super`**；或用、`super` 但要明确知道它会在**原继承链**里工作而非新继承链。

#### Leaving Off Object.prototype（p135）

> [!note] 默认情况：**即使是基类也有效地是 `Object` 的子类**
> 它的实例**继承 `Object.prototype`** —— 那就是它们默认的 `toString`、`hasOwnProperty` 等方法的来源。下面两个类**实际上是同一个东西**：
> ```javascript
> class A {
>     constructor() {
>     }
> }
>
> class B extends Object {
>     constructor() {
>         super();
>     }
> }
> ```
> **唯一的小差别**：**`A` 函数的原型是 `Function.prototype`，而 `B` 函数的原型是 `Object`**；不过 **`A.prototype` 与 `B.prototype` 的原型都是 `Object.prototype`**。

**如果你不想让实例继承 `Object.prototype`**（极罕见的需求）：

```javascript
class X extends null {
}
const o = new X();
console.log(o.toString); // undefined
console.log(Object.getPrototypeOf(X.prototype) === null); // true
```

> [!note] `extends null` 的含义
> 告诉引擎**用 `null` 作为 `X.prototype` 对象的原型**，而不是照常使用 `Object.prototype`。

> [!warning] 现实不支持：这是本书写作时的已知状态
> 虽然该特性的**意图一直很明确**，但关于 `extends null` 的**精确技术细节**在 ES2015 及其后的规范里存在**小问题**，给实现造成了麻烦。
> → 结果：**截至本书写作时，`extends null` 在多数主流 JS 引擎里还不能工作**（在 `new X()` 时失败）。如果你的用例确实需要它，**务必在你的目标环境里测试**。

#### new.target（p136）

> [!note] 函数和构造函数的两种调用方式
> 1. **直接调用**（虽然用 class 语法创建的构造函数**禁止**这种调用）；
> 2. **作为创建对象的一部分**（通过 `new`、`super`，或 `Reflect.construct`〔第 14 章〕）。

**`new.target` 三种取值情况**：

| 情况 | `new.target` 的值 |
|---|---|
| 函数**被直接调用**（不是通过 `new`） | **`undefined`** |
| 当前函数是 `new` 运算符的**直接目标** | **当前函数** |
| 当前函数**通过 `super` 被调用** | **`new` 的目标那个子类构造函数** |

```javascript
function example() {
    console.log(new.target);
}
example(); // undefined
```

```javascript
class Base {
    constructor() {
        console.log(new.target.name);
    }
}
new Base(); // "Base"
```

```javascript
class Base {
    constructor() {
        console.log(new.target.name);
    }
}

class Sub extends Base {
    // (This is exactly what the default constructor would be, but I've included
    // it for clarity, to explicitly show the `super()` call.)
    constructor() {
        super();
    }
}

new Sub();  // "Sub"
```

**三个用例**（LISTING 4-14 / 4-15 / 4-16）：

> **① 抽象类（LISTING 4-14）** —— 不能被直接实例化，只能通过子类实例化。
> 做法：在 constructor 里检测 `new.target === Shape`，为真就抛错（这意味着有人在做 `new Shape` 或等价操作）。实例化 `Triangle` 时 `new.target` 是 `Triangle` 而非 `Shape`，所以不抛错。

```javascript
class Shape {
    constructor(color) {
        if (new.target === Shape) {
            throw new Error("Shape can't be directly instantiated");
        }
        this.color = color;
    }

    toString() {
        return "[" + this.constructor.name + ", sides = " +
               this.sides + ", color = " + this.color + "]";
    }
}
class Triangle extends Shape {
    get sides() {
        return 3;
    }
}
class Rectangle extends Shape {
    get sides() {
        return 4;
    }
}
const t = new Triangle("orange");
console.log(String(t));     // "[Triangle, sides = 3, color = orange]"

const r = new Rectangle("blue");
console.log(String(r));     // "[Rectangle, sides = 4, color = blue]"

const s = new Shape("red"); // Error: "Shape can't be directly instantiated"
```

> [!note] 局限
> 即使有这个校验，**仍然可能创建出直接以 `Shape.prototype` 为原型的对象**（因为你不必调用 `Shape` 就能做到——用 `Object.create`）。但那预设了有人**主动绕过** `Shape` 的定义方式。

> **② final 类（LISTING 4-15）** —— 反过来，禁止子类实例。做法是**反向做 `Shape` 的那个检查**：若 `new.target` **不等于**类自己的构造函数就抛错。

```javascript
class Thingy {
    constructor() {
        if (new.target !== Thingy) {
            throw new Error("Thingy subclasses aren't supported.");
        }
    }
}
class InvalidThingy extends Thingy {
}

console.log("Creating Thingy...");
const t = new Thingy();         // works
console.log("Creating InvalidThingy...");
const i = new InvalidThingy();  // Error: "Thingy subclasses aren't supported."
```

> [!warning] 局限
> 目前**无法让这个错误更"主动"**——即无法在 `InvalidThingy` **类定义被求值时**就抛错，而只能在之后 `new InvalidThingy` 时才抛。（作者用了 "Unfortunately"。）
> 同样，用 `Object.create` 仍可能创建出原型继承自 `Thingy.prototype` 的对象，也算某种意义上的"子类对象"。

> **③ 依调用方式而表现不同的函数（LISTING 4-16）** —— 注意：**只能用传统函数做**，因为 **class 定义的构造函数只能在对象构造过程中被调用**。

```javascript
const TwoWays = function TwoWays() {
    if (!new.target) {
        console.log("Called directly; using 'new' instead");
        return new TwoWays();
    }
    console.log("Called via 'new'");
};
console.log("With new:");
let t1 = new TwoWays();
// "Called via 'new'"

console.log("Without new:");
let t2 = TwoWays();
// "Called directly; using 'new' instead"
// "Called via 'new'"
```

> 这个例子检测到自己**没有**被 `new` 调用，于是**转换成带 `new` 的调用**。

### class Declarations vs. class Expressions（p139）

> [!note] 判定规则（与 function 完全同构）
> 取决于它出现的位置：**出现在语句或表达式都合法的位置 → 声明；出现在只有表达式合法的位置 → 表达式。**

```javascript
// Declaration
class Class1 {
}

// Anonymous class expression
let Color = class {
};

// Named class expression
let C = class Color {
};
```

#### class Declarations（p139）

**与函数声明相同之处**：

- 把类的名字**加入当前作用域**；
- 右花括号**之后不需要分号**（写了也行，因为 JS 会忽略多余的分号，但声明并不需要它）。

**与函数声明不同之处**：

- **不被提升，而是 half-hoisted**：标识符在整个作用域内被预留，**但直到逐行执行到声明处才被初始化**；
- **参与 Temporal Dead Zone**；
- 在全局作用域使用时**不会**在 global object 上创建同名属性，而是创建**不是 global object 属性的全局**。

> [!tip] 最后这几条应该很眼熟
> 它们**与第 2 章学的 `let` / `const` 规则完全一样** —— 这些规则同样适用于 class 声明。

**LISTING 4-17（必须在全局作用域运行；回顾第 1 章：`node script.js` 跑不了，要用浏览器或 `node < script.js`）**

```javascript
// Trying to use `TheClass` here would result in a ReferenceError
// because of the Temporal Dead Zone

let name = "foo" + Math.floor(Math.random() * 1000);

// The declaration
class TheClass {
    // Since the declaration is processed as part of the
    // step-by-step code, we can use `name` here and know that
    // it will have the value we assigned it above
    [name]() {
        console.log("This is the method " + name);
    }
} // <== No semicolon expected here

// A global was created
console.log(typeof TheClass);      // "function"

// But no property on the global object
console.log(typeof this.TheClass); // "undefined"
```

#### class Expressions（p140）

**五条要点**：

1. 有**命名**与**匿名**两种形式；
2. **不会**把类的名字加入出现它的作用域，但**会在类定义内部**让类的名字可用（如果它有名字）；
3. 产生一个**值（类的构造函数）**，可以赋给变量/常量、传进函数、或被忽略；
4. 对**匿名 class 表达式**创建的类，引擎会用**第 3 章里匿名函数表达式那套规则从上下文推断 `name` 属性**；
5. 用作赋值右侧时**不会终结赋值表达式** —— 如果 class 表达式是赋值表达式的最后一项，**后面应该跟一个分号**（多数情况下 ASI 能补上缺失的分号，**但不总是**）。

**LISTING 4-18**

```javascript
let name = "foo" + Math.floor(Math.random() * 1000);

// The expression
const C = class TheClass {
    [name]() {
        console.log("This is the method " + name +
                    " in the class " + TheClass.name);
        // The class name is in-scope -^
        // within the definition
    }
}; // <== Semicolon needed here (although ASI will supply it
   //     if possible)

// The class's name was not added to this scope
console.log(typeof TheClass);      // "undefined"

// The value of the expression is the class
console.log(typeof C);             // "function"
```

### More to Come（p141）

> [!note] 预告（第 18 章）
> 还有若干特性**即将加入 class 定义**（**可能在 ES2021**）：
> - **public class field（property）declarations**（公共类字段声明）
> - **private fields**（私有字段）
> - **private methods**（私有方法）
> - **public and private static fields**（公共与私有静态字段）
> - **private static methods**（私有静态方法）
>
> 其中很多**今天就可以通过转译使用**。全部在第 18 章。

### Old Habits to New（p142）

#### Use class When Creating Constructor Functions（p142）

```javascript
// Old habit（因为当时没得选）
var Color = function Color(r, g, b) {
    this.r = r;
    this.g = g;
    this.b = b;
};
Color.prototype.toString = function toString() {
    return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
};
console.log(String(new Color(30, 144, 255)));

// New habit
class Color  {
    constructor(r, g, b) {
        this.r = r;
        this.g = g;
        this.b = b;
    }
    toString() {
        return "rgb(" + this.r + ", " + this.g + ", " + this.b + ")";
    }
};
console.log(String(new Color(30, 144, 255)));
```

> [!warning] 作者的限定语（别过度推广）
> 这不意味着**如果你本来不用构造函数，就该开始用 `class`** —— 构造函数及其 `prototype` 属性（无论 ES5 还是 ES2015+）**只是使用 JavaScript 原型继承的一种方式**。
> 但**如果你确实用构造函数**，考虑到在**简洁性、表达力、功能性**上的种种好处，**改用 `class` 显然是有利的**。

---

## 第 5 章 New Object Features（p143）

> [!abstract] 本章主线
> 对象侧的九块内容：**计算属性名 → 简写属性 → 原型读写（`Object.setPrototypeOf` / `__proto__`）→ 对象字面量里的方法语法与 `super` → **Symbol**（为什么要有 / 创建与使用 / 不是拿来私用的 / 全局 Symbol / well-known Symbols）→ 新 `Object` 函数 → `Symbol.toPrimitive` → 属性顺序 → 属性展开语法**。
> 本章是后续章节的"元数据地基"：`Symbol.iterator`（第 6 章）、`Symbol.asyncIterator`（第 9 章）、`Symbol.toStringTag`、`Proxy`（第 14 章）都要用到它。

### Computed Property Names（p144）

```javascript
// ES5：必须先创建对象，再把属性作为独立的一步加上去
var name = "answer";
var obj = {};
obj[name] = 42;
console.log(obj); // {answer: 42}

// ES2015：计算属性名
var name = "answer";
var obj = {
    [name]: 42
};
console.log(obj); // {answer: 42}
```

> [!note] 规则
> 属性定义里的方括号**与一直用于取/设属性值的方括号工作方式完全一致**：里面可以放**任意表达式**，表达式的结果作为名字。

```javascript
let prefix = "ans";
let obj = {
    [prefix + "wer"]: 42
};
console.log(obj); // {answer: 42}
```

> [!warning] 求值时机 —— 立即求值，且按源码顺序
> 作为对象字面量求值的一部分，**每个属性定义被求值时**（按源码顺序）求值。
> 下面这段与前面的例子等价，只是多了 `temp` 和 `name` 两个临时变量：
> ```javascript
> let prefix = "ans";
> let temp = {};
> let name = prefix + "wer";
> temp[name] = 42;
> let obj = temp;
> console.log(obj); // {answer: 42}
> ```
> 顺序的可观测证据（**记住这个输出**）：
> ```javascript
> let counter = 0;
> let obj = {
>     [counter++]: counter++,
>     [counter++]: counter++
> };
> console.log(obj);        // {"0": 1, "2": 3}
> ```
> `counter` 的使用/自增顺序为：先取第一个属性的**名字**（0 → 转为 `"0"`）→ 再取该属性的**值**（1）→ 再取第二个属性的**名字**（2 → `"2"`）→ 最后取它的**值**（3）。

### Shorthand Properties（p144）

```javascript
// ES5 —— min/max 各写了两次（一次作属性名，一次作值）
function getMinMax(nums) {
    var min, max;
    // (omitted - find `min` and `max` by looping through `nums`)
    return {min: min, max: max};
}

// ES2015 —— 简写属性
function getMinMax(nums) {
    let min, max;
    // (omitted - find `min` and `max` by looping through `nums`)
    return {min, max};
}
```

> [!warning] 限制
> 只有当值来自**一个简单的、处于作用域内的标识符**（变量、参数等）时才能这样做；如果值来自**任何其他表达式的结果**，你仍然必须用 `name: expression` 形式。

### Getting and Setting an Object's Prototype（p145）

> [!note] 沿革
> - 一直可以：通过构造函数创建继承某个特定原型对象的对象。
> - **ES5** 加入：可以直接用 `Object.create` 做到；以及用 `Object.getPrototypeOf` 取一个对象的原型。
> - **ES2015** 加入：**可以设置一个已存在对象的原型**。作者的评价：*"It’s a very unusual thing to want to do, but it’s now possible."*

#### Object.setPrototypeOf（p145）

```javascript
const p1 = {
    greet: function() {
        console.log("p1 greet, name = " + this.name);
    }
};
const p2 = {
    greet: function() {
        console.log("p2 greet, name = " + this.name);
    }
};
const obj = Object.create(p1);
obj.name = "Joe";
obj.greet(); // p1 greet, name = Joe
Object.setPrototypeOf(obj, p2);
obj.greet(); // p2 greet, name = Joe
```

> [!warning] 性能提醒（作者原话）
> **在对象创建之后再改变它的原型是不寻常的做法，而且这样做很可能"去优化"（de-optimize）该对象，使其上的属性查找慢很多。**
> 但如果实在必须做，现在有了标准机制。

#### The __proto__ Property on Browsers（p146）

```javascript
const obj = Object.create(p1);
obj.name = "Joe";
obj.greet(); // p1 greet, name = Joe
obj.__proto__ = p2;
obj.greet(); // p2 greet, name = Joe
```

> [!warning] 不要在**新代码**里用 `__proto__`
> 在浏览器环境里，你可以用一个叫 `__proto__` 的**访问器属性**来取/设对象的原型。但：
> - 官方**不为非浏览器的 JS 引擎定义它**（尽管引擎自己可能还是提供）；
> - 它是一个**遗留特性**，被标准化的**唯一目的**是正式描述它作为非标准扩展时已有的行为；
> - **新代码里应该用 `getPrototypeOf` / `setPrototypeOf`。**
>
> 另外：`__proto__` 是 **由 `Object.prototype` 定义的**访问器属性，所以用它的那个对象**必须（直接或间接）继承自 `Object.prototype`**。例如用 `Object.create(null)` 创建的对象**没有 `__proto__`**，任何以它为原型的对象也没有。

#### The __proto__ Literal Property Name on Browsers（p147）

```javascript
const p = {
    hi() {
        console.log("hi");
    }
};
const obj = {
    __proto__: p
};
obj.hi(); // "hi"
```

> [!warning] 这是**显式语法**，不是 `__proto__` 访问器属性的副产品 —— **而且只在字面写出时有效**
> 你**不能**用计算属性名来做这件事：
> ```javascript
> const p = {
>     hi() {
>         console.log("hi");
>     }
> };
> const name = "__proto__";
> const obj = {
>     [name]: p
> };
> obj.hi(); // TypeError: obj.hi is not a function
> ```
> **结论**：新代码别用 `__proto__`。创建时就该用 `Object.create` 给出正确的原型；之后需要取/设原型就用 `Object.getPrototypeOf` / `Object.setPrototypeOf`。这样你就不必担心代码是否跑在浏览器里、以及（对访问器属性而言）对象是否继承自 `Object.prototype`。

### Method Syntax, and super Outside Classes（p147）

```javascript
// 以前：带 function 关键字的啰嗦写法
var obj1 = {
    name: "Joe",
    say: function() {
        console.log(this.name);
    }
};
obj1.say(); // "Joe"

// ES2015 方法语法
const obj2 = {
    name: "Joe",
    say() {
        console.log(this.name);
    }
};
obj2.say(); // "Joe"
```

> [!note] 就是**把冒号和 `function` 关键字全部省掉**。

> [!warning] 方法语法**不只是**"在对象字面量里定义函数的简写"（虽然多数情况下当成简写也没问题）
> 就像在类里那样，**方法语法做的事既"更多"也"更少"**：
> 1. **更少**：该方法**没有带对象的 `prototype` 属性**，**不能作为构造函数使用**；
> 2. **更多**：该方法获得了一个指向**它被定义所在的那个对象（home object）**的链接。
>    - `obj1`（传统函数）只建立了**从对象到函数**的链接（通过对象的 `say` 属性）——图 5-1；
>    - `obj2`（方法语法）建立了**双向**链接：从对象到函数（经 `say` 属性），以及**从函数回到它的 home object（`obj2`）**，这个反向链接就是第 4 章学的 **`[[HomeObject]]`** ——图 5-2。

> [!info] 建议复习原书图表：第 148 页 - 图 5-1 / 图 5-2
> 图 5-1：`obj1` → `say` → 函数，`[[HomeObject]]: null`。
> 图 5-2：`obj2` ⇄ 函数（`say` 属性向下、`[[HomeObject]]` 指回 `obj2`）。
> 核心结论：**这条从方法回到对象的链接，存在的目的就是为了支持在方法里使用 `super`。**

```javascript
// ES5：显式调用原型上的函数
var obj = {
    toString: function() {
        return Object.prototype.toString.call(this).toUpperCase();
    }
};
console.log(obj.toString()); // "[OBJECT OBJECT]"

// ES2015+：方法语法 + super
const obj = {
    toString() {
        return super.toString().toUpperCase();
    }
};
console.log(obj.toString()); // "[OBJECT OBJECT]"
```

**方法名可以是字符串字面量或计算名**：

```javascript
const s = "ple";
const obj = {
    "biz-baz"() {       // String literal method name
        console.log("Ran biz-baz");
    },
    ["exam" + s]() {    // Computed method name
        console.log("Ran example");
    }
};
obj["biz-baz"](); // "Ran biz-baz"
obj.example();    // "Ran example"
```

> [!question] 对象字面量里的对象的原型就是 `Object.prototype`，那 `super` 在此用处有限吧？
> 初看确实如此。但 ES2015+ **你可以在对象创建之后改变它的原型**；在浏览器上还可以在字面量里用 `__proto__` 把它设成别的东西（虽然新代码最好别这么做）。
> **`super` 的实现方式保证了这样做时它按预期工作**：
> ```javascript
> const obj = {
>     toString() {
>         return super.toString().toUpperCase();
>     }
> };
> Object.setPrototypeOf(obj, {
>     toString() {
>         return "a different string";
>     }
> });
> console.log(obj.toString()); // "A DIFFERENT STRING"
> ```

**这就是 `[[HomeObject]]` 起作用的地方** —— 引擎处理 `super` 上的属性引用（如 `super.toString`）的流程（略去部分细节）：

1. 取得当前函数的 `[[HomeObject]]` 内部插槽的值（本例中就是 `obj` 所指的对象）；
2. 取得**该对象当前的原型**（**是在 `super.toString` 这段代码运行时取，而不是在函数创建时取**）；
3. 在那个原型对象上查找该属性并使用它。

> [!note] 为什么上例能生效
> 到 `obj.toString()` 被调用时，代码**已经改过**了 `obj` 的原型，所以用的是**新原型的 `toString`** 而不是原来那个。
> **理论上**：`[[HomeObject]]` 链接**无论方法是否用 `super` 都存在**。**实际上**：如果你**不用 `super`**（也不用 `eval` 这类限制优化的东西），JS 引擎**很可能把这个链接优化掉**。

### Symbol（p150）

> [!note] 定义
> 直到 ES5，**属性名（"keys"）始终是字符串**（连那些常被写成数字的数组索引也是）。**从 ES2015 起变了：属性键可以是字符串或 Symbol。**
> **Symbol 是一个唯一的原始值（unique primitive value）。**"唯一"就是它的**主要目的与特性**。
> （Symbol 的用途不局限于对象属性，作者放在本章讲，因为你通常正是在那里用它们。）

> [!info] 术语澄清："NAME" 还是 "KEY"？（原书 p150 边栏）
> 规范原文：*"Properties are identified using key values. A property key value is either an ECMAScript String value or a Symbol value. All String and Symbol values, including the empty string, are valid as property keys. A property name is a property key that is a String value."*
> 所以理论上：可能是字符串也可能是 Symbol 时用 **key**；确定是字符串时用 **name**。
> **但别太较真** —— 规范文本自己也会写"a property named P"（P 可能是 Symbol）；而且 ES5 的 **`Object.keys` 只包含字符串、不包含 Symbol**（如果它是 ES2015 才加的，也许就会被叫 `Object.names`，或者干脆把 Symbol 也包含进去）。
> → 人们常说 **name**，而按规范定义其实该说 **key**。

#### Why Symbols?（p150）

> [!question] 为什么"保证唯一的值"这么重要，值得专门加一个原始类型？
> 保证唯一的值本身就普遍有用（**GUID 的流行**就是证明），但在 JavaScript 里，**Symbol 的一个关键动因是：它让好几样 ES2015 的东西成为可能**，否则根本加不进来。
> 若干新特性需要**在对象上查找新属性、存在就使用** —— **如果这些属性键是字符串，就不向后兼容。**

**示例：`Object.prototype.toString`**

- `Object.prototype.toString` 产生形如 `"[object XYZ]"` 的字符串。对内建构造函数（`Date`、`Array` 等）创建的对象，XYZ 是构造函数名（`"[object Date]"`、`"[object Array]"`）。
- **ES2015 之前**，对你自己的构造函数创建的实例（或普通对象），字符串只会是 **`"[object Object]"`**。
- ES2015 里 TC39 想让程序员**通过指定一个对象属性来决定默认 `toString` 里的 XYZ 是什么**。但问题在于：
  - **找不到安全的字符串属性名** —— 任何字符串名都可能在野外的代码里被用于别的用途，用它会破坏既有代码；
  - **也不能直接开始用构造函数名** —— 那同样会破坏依赖看到 `"[object Object]"` 的既有代码。
  - → **这个新特性必须是 opt-in（选择加入）的。**

> [!note] Symbol 来救援
> `Object.toString` 查找的是**由 Symbol 标识的属性，而不是字符串**。这意味着它**不可能与 ES2015 之前定义的对象上的任何其他属性冲突**（因为那时 Symbol 还不存在）。

```javascript
class Example1 {
}
class Example2 {
   get [Symbol.toStringTag]() {
     return "Example2";
   }
}
console.log(new Example1().toString()); // "[object Object]"
console.log(new Example2().toString()); // "[object Example2]"
```

> [!note] `Symbol.toStringTag` 的机制
> 它是一个**预定义的 well-known Symbol**，`Object.prototype.toString` 会去找它：
> - 当 ES5 里本会返回 `"[object Object]"` 时，ES2015+ 会**先查找 `Symbol.toStringTag` 属性**；
> - 若其值为字符串，`toString` **用它的值**作为结果串里 XYZ 的部分；
> - 否则**照旧使用 `Object`**。
>
> 上例中 `new Example1().toString()` 返回 `"[object Object]"`，因为对象上没有带相应 Symbol 名的属性；`new Example2().toString()` 返回 `"[object Example2]"`，因为属性存在（**从 `Example.prototype` 继承**）且值为 `"Example2"`。
>
> **常见用例是类**，但对**普通对象**同样有效（如果你偏好其他类型的对象工厂而不是构造函数）：
> ```javascript
> // Direct usage
> const obj1 = {
>     [Symbol.toStringTag]: "Nifty"
> };
> console.log(obj1.toString()); // "[object Nifty]"
>
> // Via a prototype
> const p = {
>     [Symbol.toStringTag]: "Spiffy"
> };
> const obj2 = Object.create(p);
> console.log(obj2.toString()); // "[object Spiffy]"
> ```

#### Creating and Using Symbols（p152）

```javascript
const mySymbol = Symbol();
const obj = {
    [mySymbol]: 6                  // Computed property name
};
const anotherSymbol = Symbol();
obj[anotherSymbol] = 7;            // Brackets notation
console.log(obj[mySymbol]);        // 6
console.log(obj[anotherSymbol]);   // 7
```

> [!warning] `Symbol` **不是构造函数** —— 不能 `new`
> **记住：Symbol 是原始值（primitives）。**

**description（描述）**：

| 版本 | 能力 |
|---|---|
| ES2015 起 | 创建时传入字符串作为**调试辅助**：`const mySymbol = Symbol("my symbol");` → `console.log(mySymbol)` 显示 `Symbol(my symbol)`（这是 Symbol 上 `toString` 返回的字符串） |
| **ES2019** 起 | 描述可作为 Symbol 上的 **`description` 属性**拿到：`mySymbol.description` → `"my symbol"` |

> [!warning] 描述**纯粹只是描述**，没有其他含义
> （后面你会看到 `Symbol.for` 里描述还用于另一个用途。）
> **描述不是 Symbol 的值** —— **两个不同的 Symbol 可以有相同的描述，但仍然是不同的 Symbol**：
> ```javascript
> const a = Symbol("my symbol");
> console.log(a);       // Symbol(my symbol)
> const b = Symbol("my symbol");
> console.log(b);       // Symbol(my symbol)
> console.log(a === b); // false
> const obj = {
>    [a]: 6,
>    [b]: 7
> };
> console.log(obj[a]);  // 6
> console.log(obj[b]);  // 7
> ```

> [!note] **以 Symbol 为键的属性不出现在 `for-in` 循环里，也不出现在 `Object.keys` 返回的数组里** —— 即使它们是可枚举属性（对 `Object.keys` 而言还要求是自己拥有的属性）。

#### Symbols Are Not for Privacy（p153）

```javascript
const everUpward = (() => {
    const count = Symbol("count");
    return {
        [count]: 0,
        increment() {
            return ++this[count];
        },
        get() {
            return this[count];
        }
    };
})();
console.log(everUpward.get());            // 0
everUpward.increment();
console.log(everUpward.get());            // 1
console.log(everUpward["count"]);         // undefined
console.log(everUpward[Symbol("count")]); // undefined
```

> [!warning] 常见误解：**Symbol 是用来做私有属性的** —— **不是！**
> 上面的代码看起来像是拿不到 `count`（并不是 `"count"` 属性，且 `count` 常量对外不可见）—— **但存在 `count` 里的那个 Symbol 并不私有**（尽管指向它的那个常量是私有的），因为 **Symbol 是可被发现的（discoverable）**。
> 例如你可以用名字贴切的 **`Object.getOwnPropertySymbols`** 拿到一个对象用到的 Symbol。
> **既然可被发现，Symbol 就不提供任何属性隐私。**也许提供一点"晦涩性"（尤其你不给描述时），但**没有隐私**。
>
> **真正私有的属性**要另走两条路：
> 1. **ES2020 或更晚**通过一套完全不同的机制引入（见**第 18 章**）；
> 2. 现在就可以用 **`WeakMap`**（**第 12 章**）为对象保存真正私有的信息。

> [!info] 这个误解是怎么来的？（p153，有意思的语言史）
> **部分源自 Symbol 进入 JavaScript 的路径**：它们起初是 **"private Name objects"**，原本确实被期望用作**创建对象私有属性的机制**。
> 随着时间推移：**名字变了 → 变成了原始值 → 用于私有属性这条路没走通**，但"**保证唯一的标识符**"被证明相当有用，于是 Symbol 保留了下来。

#### Global Symbols（p153）

> [!note] 前提：调用 `Symbol` 创建的 Symbol，**只有你的代码知道它**（除非你设法让别的代码能访问它，例如把它做成某个对象的属性键）。**通常这正是你想要的。**
> **但有个复杂情况**，尤其对**库的作者**，尤其当你需要**跨 realm 使用 Symbol** 时。

> [!note] 什么是 realm？（本书的定义）
> 代码所生活的**整体容器**，由这些东西构成：**一个全局环境**、该环境的**内部对象（intrinsics）**（`Array`、`Object`、`Date` 等）、**加载到该环境的所有代码**，以及其他一些状态等等。
> 以浏览器为例：你的代码所在的 realm 就是**你所嵌入的那个页面的 window** 及其所有相关东西（作者自嘲 technical jargon）。
> - 你的代码**不只**能访问自己的 realm，也能拿到**其他 realm**里的东西：**子 window 的 realm 与其父 window 的不同**；**web worker 有独立于创建它的那个 realm 的另一个 realm**。
> - 很多情况下这些 realm 的代码可以**互相传递对象** —— 这本身没问题；**但如果两个不同 realm 的代码需要共享对一个由 Symbol 标识的属性的访问，那么那个 Symbol 也必须被共享。** → **这就是 global Symbols 的用武之地。**

**LISTING 5-1：`BarkCounter` 第 1 版（作者自评 "fairly silly"，纯粹用来演示）**

```javascript
const BarkCounter = (() => {
    const barks = Symbol("nifty-barks");

    return class BarkCounter {
        constructor(other = null) {
            this[barks] = other && barks in other ? other[barks] : 0;
        }

        bark() {
            return ++this[barks];
        }

        showBarks(label) {
            console.log(label + ": Barks = " + this[barks]);
        }
    };
})();
```

- 实例统计你对它调用 `bark` 的次数，`bark` 会**递增计数并返回新值**；计数存在**以 `barks` 常量里的 Symbol 为键的属性**上。
- 构造函数若收到一个**带着该 Symbol 键属性**的对象，就**从这个实例拷贝 barks 计数**；否则**从 0 开始**。
- 你可以让它在 console 里**显示** barks 的数量，**但不能让它把数量交给**你。

```javascript
const b1 = new BarkCounter();
b1.bark();
b1.bark();
b1.showBarks("b1");           // b1: Barks = 2

const b2 = new BarkCounter(b1);
b2.showBarks("b2");           // b2: Barks = 2
```

> [!note] 为什么会成功拷贝？
> 因为创建 `b2` 的代码把 `b1` 传进的是**同一个 `BarkCounter` 构造函数**（就是创建它的那个），所以查找 `b1` 上的 barks 数用的是**同一个 Symbol**。

**跨 realm 场景**（LISTING 5-2 / 5-3：main window 与 iframe）：

```html
<!-- LISTING 5-2: barkcounter-main-1.html -->
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>BarkCounter Across Realms - Main - Version 1</title>
</head>
<body>
<script src="barkcounter-version-1.js"></script>
<script>
var barkCounterFrame = document.createElement("iframe");
barkCounterFrame.addEventListener("load", function() {
    const b1 = new BarkCounter();
    b1.bark();
    b1.bark();
    b1.showBarks("main");           // main: Barks = 2
    barkCounterFrame.contentWindow.useBarkCounter(b1);
});
barkCounterFrame.src = "barkcounter-frame-1.html";
document.body.appendChild(barkCounterFrame);
</script>
</body>
</html>
```

```html
<!-- LISTING 5-3: barkcounter-frame-1.html -->
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>BarkCounter Across Realms - Frame - Version 1</title>
</head>
<body>
<script src="barkcounter-version-1.js"></script>
<script>
function useBarkCounter(b1) {
    b1.showBarks("frame-b1");
    const b2 = new BarkCounter(b1);
    b2.showBarks("frame-b2");
}
</script>
</body>
</html>
```

**实际输出（原文的实验结果）**：

```text
main: Barks = 2
frame-b1: Barks = 2
frame-b2: Barks = 0
```

> [!warning] 为什么拷贝失败？
> **barks 属性没有被拷贝过去**（若成功了，最后一行会显示 2 而不是 0）。
> 根因：**加载进主窗口的那份 `BarkCounter` 与加载进 iframe 窗口的那份是彼此独立的**，它们**各自创建自己的 `barks` Symbol**。
> 按定义这两个 Symbol **不相等**，于是 `BarkCounter` 构造函数试图从 `b1` 取 barks 数时**看不到**，就用 `0` 作为起点。
>
> **理想情况**：所有加载的 `BarkCounter` 副本应**共享同一个用于 `barks` 的 Symbol**。
> - 土做法 1：把 Symbol 随 `b1` 一起从主窗口传给 iframe —— **很快就变复杂**。
> - 土做法 2：遍历 `b1` 的属性、看是否有用"描述合适的 Symbol"命名的 —— **并非所有情况都适用**（最明显的两例：Symbol **没有描述**时；或**另一个不同的 Symbol 有相同描述**时）。

**正解：用 `Symbol.for` 把 Symbol 发布到与某个字符串键关联的全局 Symbol 注册表**

```javascript
const barks = Symbol("nifty-barks");        // 改前
const barks = Symbol.for("nifty-barks");    // 改后
```

> [!note] `Symbol.for` 的行为
> **检查全局注册表里是否有你给的键对应的 Symbol，有就返回它；没有就用该键作为 description 创建一个新 Symbol、加入注册表、并返回这个新 Symbol。**

换成 `-2` 版本（`barkcounter-version-2.js` 等）后，输出变成：

```text
main: Barks = 2
frame-b1: Barks = 2
frame-b2: Barks = 2
```

> 两份 `BarkCounter` 用的是**同一个全局 Symbol**：主文件的 `Symbol.for` 调用**创建并注册**了它，然后 frame 文件的 `Symbol.for` 调用**检索到**这个已注册的 Symbol。

> [!warning] 使用建议
> **就像全局变量一样：有其他选择时避免使用 global Symbols，但当它们确实是对的工具时就用。**如果要用，**务必使用足够独特的名字**以避免与其他用途冲突，或与未来版本规范里可能定义的那些冲突。
> 第 6 章讲迭代器/可迭代对象时，你会看到 global Symbols 一个**特别有用的用法**。

**最后一点：`Symbol.keyFor`** —— 查某个 Symbol 是否在全局注册表里、若在则它的键是什么：

```javascript
const s = Symbol.for("my-nifty-symbol");
const key = Symbol.keyFor(s);
console.log(key); // "my-nifty-symbol"
```

> **`Symbol.keyFor` 对不在全局注册表里的 Symbol 返回 `undefined`。**

#### Well-Known Symbols（p157）

> [!note] 定义
> 规范定义了若干个 **well-known Symbols**，被语言中各种操作所使用。它们**通过 `Symbol` 函数上的属性访问**。
> 你已经见过两个：第 4 章的 **`Symbol.species`**、本章前面的 **`Symbol.toStringTag`**。

**ES2015–ES2018 的全部 well-known Symbols 及其所在章节**（**ES2019 没加新的，看起来 ES2020 也不会加**）：

| Well-known Symbol | 覆盖章节 |
|---|---|
| `Symbol.asyncIterator` | 第 9 章 |
| `Symbol.hasInstance` | 第 17 章 |
| `Symbol.isConcatSpreadable` | 第 17 章 |
| `Symbol.iterator` | 第 6 章 |
| `Symbol.match` | 第 10 章 |
| `Symbol.replace` | 第 10 章 |
| `Symbol.search` | 第 10 章 |
| `Symbol.species` | 第 4 章 |
| `Symbol.split` | 第 10 章 |
| `Symbol.toPrimitive` | 第 5 章 |
| `Symbol.toStringTag` | 第 5 章 |
| `Symbol.unscopables` | 第 17 章 |

> [!note] 它们也都是全局的
> **当前定义的所有 well-known Symbols 同时也是 global 的**（所以它们跨 realm 共享），尽管规范为"将来有些不是 global 的"留了口子。

### New Object Functions（p158）

> ES2015 与 ES2017 给 `Object` 构造函数加了一些新函数。逐个过一遍。

#### Object.assign（p158）

> [!note] 定位
> `Object.assign` 是 JavaScript 版的、常见的 **"extend" 函数**：把一个或多个 source 对象的属性拷进 target 对象。

**为什么需要它（选项对象的老痛点）**：假设你有一个向用户展示消息框的函数，支持选项 `title`、`text`、`icon`、`className`、`buttons`，且**全部可选（连 options 对象本身都可选）**。若把它们做成函数的离散参数，会有三个问题：

1. 写调用时你**必须记住顺序**（虽然 IDE 可能帮得上）；
2. 若多数可选，函数里判断调用方提供了哪些、省略了哪些的代码**很快变得相当复杂**；
3. 若**几个选项类型相同**（本例多数是字符串），函数代码**不只是复杂，而是根本无法确定**调用方到底提供了哪些。

> （当然你可以用第 3 章的**默认参数值**并对想要默认值的那些传 `undefined`，但那**相当笨拙**。）

**ES5 里不用辅助函数的写法（相当笨重）**：

```javascript
function showDialog(opts) {
    var options = {};
    var optionName;
    var hasOwn = Object.prototype.hasOwnProperty;
    for (optionName in defaultOptions) {
        if (hasOwn.call(defaultOptions, optionName)) {
            options[optionName] = defaultOptions[optionName];
        }
    }
    if (opts) { // remember that `opts` is optional
        for (optionName in opts) {
            if (hasOwn.call(opts, optionName)) {
                options[optionName] = opts[optionName];
            }
        }
    }
    // (Use `options.title`, `options.text`, etc.)
}
```

**用 `Object.assign`**：

```javascript
function showDialog(opts) {
    const options = Object.assign({}, defaultOptions, opts);
    // (Use `options.title`, `options.text`, etc.)
}
```

`Object.assign` 的规则（**对照传统 extend**）：

| 规则 | 说明 |
|---|---|
| 签名 | 接受一个 **target** 对象，然后**任意多个 source** 对象 |
| 拷贝范围 | 只拷 source 的**自己的、可枚举的**属性（**不拷继承的**、**不拷标记为不可枚举的**） |
| 顺序 | **从左到右**处理 source，同名属性时**最后一个"赢"**（它的值覆盖先前的） |
| 返回值 | **target 对象**本身 |
| **跳过 null/undefined 实参** | ✅ 所以上面的代码**完全不需要**为"`opts` 根本没传"这种情形做任何处理 |
| **Symbol 键** | ✅ **也会拷**以 Symbol 为键的属性 —— 这一点是上面 `for-in` 版本做不到的（`for-in` 只遍历字符串名的属性） |

> [!info] 传统 extend 被各个工具库采用而成为惯用法
> 正因为这个操作**如此常见又如此笨重**，"extend" 函数在 **jQuery、Underscore/Lodash** 等众多工具库里变得普遍，并**成为 JavaScript 的一种惯用法**。

> [!tip] 后续替代/补充
> - **第 7 章**：可以用**解构参数**以另一种方式解决这同一个问题；
> - **本章稍后**：ES2018 的**属性展开（property spread）**工作方式很像 `Object.assign`，但**并不能完全取代它**（稍后会讲原因）。

#### Object.is（p159）

> [!note] 定义
> ES2015 的 `Object.is` 按规范的 **SameValue 抽象操作**比较两个值。**SameValue 与 `===`（严格相等）相同，除了两点**：
> 1. **`NaN` 等于它自己**（而 `NaN === NaN` 是 `false`）；
> 2. **`+0` 与 `-0` 不相等**（而 `+0 === -0` 是 `true`）。

```javascript
console.log(Object.is(+0, -0));   // false
console.log(Object.is(NaN, NaN)); // true
```

> 除此之外，**和 `===` 一样**。

#### Object.values（p160）

- ES5 加了 `Object.keys`，给你一个**该对象自己的、可枚举的、键为字符串的属性名**的数组（**不含 Symbol**）。
- **ES2017** 加的 `Object.values` 是逻辑上的对应物：提供**同样这些属性的值**的数组。

```javascript
const obj = {
    a: 1,
    b: 2,
    c: 3
};
console.log(Object.values(obj)); // [1, 2, 3]
```

> **不包括**：继承的属性、不可枚举的属性、以 Symbol 为键的属性。

#### Object.entries（p160）

**ES2017** 加入，给你 **`[name, value]` 数组**的数组：

```javascript
const obj = {
    a: 1,
    b: 2,
    c: 3
};
console.log(Object.entries(obj)); // [["a", 1], ["b", 2], ["c", 3]]
```

> [!note] 组合技
> `Object.entries` 与这三个搭配时威力很大：**第 6 章的 `for-of`**、**第 7 章的解构**、以及……**现在就讲的 `Object.fromEntries`**。

#### Object.fromEntries（p160）

**ES2019** 加入的工具函数：接受一个 **key/value 对的列表（任何可迭代对象）**并由此创建对象：

```javascript
const obj = Object.fromEntries([
    ["a", 1],
    ["b", 2],
    ["c", 3]
]);
console.log(obj);
// => {a: 1, b: 2, c: 3}
```

> [!note] 两个要点
> - 它是 **`Object.entries` 的逆运算**；
> - 也很适合把 **`Map`（第 12 章）转成对象** —— 因为 `Map.prototype.entries` 返回的正是 `Object.fromEntries` 期望的那种列表。

#### Object.getOwnPropertySymbols（p160）

**ES2015** 加入，是 ES5 的 `Object.getOwnPropertyNames` 的对偶：**返回该对象自己的、以 Symbol 命名的属性的 Symbol 数组**（而 `Object.getOwnPropertyNames` 返回的是字符串名的字符串数组）。

#### Object.getOwnPropertyDescriptors（p161）

**ES2017** 加入：返回一个对象，包含该对象**所有自己的属性的属性描述符**（**包括不可枚举的**、以及**用 Symbol 而非字符串作键的**）。

```javascript
const s = Symbol("example");
const o1 = {
   // A property named with a Symbol
   [s]: "one",
   // An accessor property
   get example() {
       return this[s];
   },
   set example(value) {
       this[s] = value;
   },
   // A data property
   data: "value"
};
// A non-enumerable property
Object.defineProperty(o1, "nonEnum", {
   value: 42,
   writable: true,
   configurable: true
});
// Copy those properties to a new object
const descriptors = Object.getOwnPropertyDescriptors(o1);
const o2 = Object.defineProperties({}, descriptors);
console.log(o2.example); // "one"
o2.example = "updated";
console.log(o2[s]);      // "updated", the accessor property wrote to the [s] prop
console.log(o2.nonEnum); // 42
console.log(o2.data);    // "value"
```

> [!note] 一个典型用途
> 把它返回的对象传给另一个对象上的 **`Object.defineProperties`**，把定义拷过去。
>
> **对比 `Object.assign`**：在同一情形下 `Object.assign` **不会**把访问器属性**作为访问器属性**拷贝；它会**拷调用 `Object.assign` 那一刻访问器返回的值**。而且它**也不会拷那个不可枚举属性**。

### Symbol.toPrimitive（p161）

> [!note] 背景
> JavaScript 出了名地会在各种上下文做强制/转换，包括**把对象转换为原始值**。正在进行的操作可能**偏好**结果是 number 或 string，也可能**没有偏好**：
> - `n - obj`（`obj` 是对象）→ **偏好 number**（要做减法）；
> - `n + obj` → **对 number 与 string 没有偏好**；
> - `String(obj)` 或 `someString.indexOf(obj)` → **偏好 string**。
>
> 规范说法：**对 ToPrimitive 操作有一个 "hint"**，取值 **`Number`、`String`，或不存在（即无偏好）**。

**传统做法与它的局限**：

| 方法 | 何时被调用 |
|---|---|
| `toString` | 被**偏好 string** 的操作使用 |
| `valueOf` | 被**其他所有情况**使用 —— 既包括偏好 number 的，也包括没有偏好的 |

> [!warning] 局限
> 这意味着你的对象**无法对"偏好 number"与"完全没有偏好"这两种情况做出不同的事** —— **这两件事都挤在 `valueOf` 里。**

**`Symbol.toPrimitive` 解决了这个问题**：

- 如果你的对象有一个**以 `Symbol.toPrimitive` 为键的方法**（自己拥有的或继承的皆可），**该方法会被使用，而不是 `valueOf` / `toString`**；
- **更好的是：它接收偏好的类型（type hint）作为参数** —— **`"number"`、`"string"`，或操作没有偏好时的 `"default"`**。

```javascript
const obj = {
   [Symbol.toPrimitive](hint) {
       const result = hint === "string" ? "str" : 42;
       console.log("hint = " + hint + ", returning " + JSON.stringify(result));
       return result;
   }
};
```

```javascript
console.log("foo" + obj);
// hint = default, returning 42
// foo42

console.log(2 + obj);
// hint = default, returning 42
// 44

console.log(2 - obj);
// hint = number, returning 42
// -40

console.log(String(obj));
// hint = string, returning "str"
// str

console.log("this is a string".indexOf(obj));
// hint = string, returning "str"
// 10 (the index of "str" in "this is a string")
```

> [!warning] 两条硬规则
> 1. 你的方法**必须返回一个原始值**，否则发生 **`TypeError`**；
> 2. **返回值不必与 hint 匹配** —— hint 只是 hint。即使 hint 是 string 你也可以返回 number，hint 是 number 你也可以返回 boolean。
>
> 注意：`+` 的 hint **恒为 `"default"`**，与另一个操作数是字符串还是数字无关。

> [!info] 历史彩蛋：消除了 `Date` 专属的规范魔法
> 在 ES2015 之前，ToPrimitive 内部用来决定调 `valueOf` 还是 `toString` 的操作（叫 `[[DefaultValue]]`）**对 `Date` 对象有一个特例**：**若没有 type hint，默认按 hint 为 `Number` 行事，唯独 `Date` 对象默认为 `String`。**
> **这就是为什么 `Date` 对象在你对它用 `+` 时被转换成字符串，而用 `-` 时被转换成数字。**
> 在 `Symbol.toPrimitive` 之前，**在你自己的对象里做到这一点是不可能的**。

**兜底实现**（若对象没有 `Symbol.toPrimitive` 方法，规范定义的有效行为）：

```javascript
[Symbol.toPrimitive](hint) {
    let methods = hint === "string"
            ? ["toString", "valueOf"]
            : ["valueOf", "toString"];
    for (const methodName of methods) {
        const method = this[methodName];
        if (typeof method === "function") {
            const result = method.call(this);
            if (result === null || typeof result !== "object") {
                return result;
            }
        }
    }
    throw new TypeError();
}
```

> [!note] 注意顺序
> hint 为 `"string"` 时先试 `toString`；否则先试 `valueOf`。返回结果是 null 或非对象就采纳，都不行就抛 `TypeError`。

### Property Order（p163）

> [!abstract] 曾经这是一件"站在屋顶上喊"的事
> 老教条：**"Object properties have no order!"**
> **但……**人们一直期待对象属性有顺序，尤其是名字像 `1`、`7`、`10` 的那些（例如数组里的那些名字 —— 记住它们是字符串；见下方 "A Myth of Arrays" 插文），人们**压倒性地期待按数值顺序**访问，**即使**使用的是 `for-in` 这种**对象**（而非数组）迭代机制。而且**早期的 JS 引擎赋予了属性一种表面上的顺序，后来的引擎照抄了**（虽然常有细微差异），**并且人们依赖上了**。

> [!info] 插文："A Myth of Arrays"（p163）
> JavaScript 的**标准数组有点"名不副实"**：按规范定义，它们**不是**经典计算机科学意义上的那种"连续内存块划分成等大小槽位"的数组。
> （**JavaScript 现在确实有那种东西了 —— 定型数组（typed arrays），第 11 章**。）
> 数组只是**继承自 `Array.prototype` 的对象**，带有**与 `length` 属性相关的特殊行为**，以及**名字虽是字符串、但按规范定义属于 array index 的属性**。
> **array index 的定义**：**全部由数字组成**的属性名，转为数字后**是一个整数，且满足 `0 ≤ value < 2³²–1`**。
> 除此之外，**数组就是与其他对象一样的对象**。当然引擎会在可能时大量优化数组、很多情况下让它们变成"真正的数组"，**但它们的定义是对象** —— 由此产生的影响之一就是：**对数组用 `for-in` 得到的键是字符串**。

**ES2015 标准化的顺序**（为了可预测性；但**只针对某些操作**、且**只针对"自己的"属性**，不包括继承的属性）：

1. **首先**：键为**整数索引字符串**的属性，**按数值顺序**。
   **整数索引（integer index）**的定义：全是数字的字符串，转成数字后在 **`0 ≤ value < 2⁵³–1`** 范围内。（这与前面的 **array index** 略有不同 —— **整数索引的上限更高**。）
2. **然后**：其他**键为字符串**的属性，**按属性在对象上被创建的顺序**。
3. **然后**：**键为 Symbol** 的属性，**按属性被创建的顺序**。

> [!warning] 适用操作的历史演进（高频易错点）
> - **ES2015–ES2019**：该顺序**不适用于 `for-in` 循环**（连"自己的属性"的顺序也不保证），**也不适用于 `Object.keys` / `Object.values` / `Object.entries` 返回的数组**。
>   → 这样 implementers 就不必冒破坏既有代码的风险去改变这些既有操作的顺序。
> - 该顺序**适用于**许多其他方法，例如 ES5 的 `Object.getOwnPropertyNames` 和 `JSON.stringify`，以及 ES2015 的 `Object.getOwnPropertySymbols` 和 `Reflect.ownKeys`。
> - **ES2020** 甚至**更新了 `for-in` 以及上述那些方法**，前提是**该对象及其任一原型都不是以下四类东西**：
>   1. **`Proxy`**（第 14 章）；
>   2. **定型数组或类似物**（第 11 章）；
>   3. **模块命名空间对象**（第 13 章）；
>   4. **"异质的"（exotic）由宿主提供的对象**（如 DOM 元素）。

> [!warning] 尽管现在有了顺序，**通常依然不建议依赖对象属性的顺序** —— 那样做很脆弱：
> ```javascript
> function example(obj) {
>     obj.answer = 42;
>     obj.question = "Life, the Universe, and Everything";
>     return obj;
> }
> const obj = example({});
> // 顺序可靠地是 answer, 然后 question（代码就是这么加的）
>
> const obj = example({question: "What's the meaning of life?"});
> // 现在顺序是 question, 然后 answer —— 因为 question 先被加到对象上
> // （example 只是更新了该属性的值，而不是创建它）
> ```

### Property Spread Syntax（p165）

> [!note] 场景
> 有时你想创建一个**拥有另一个对象全部属性的对象**，也许还要更新其中几个值。这在做 **"immutable（不可变）"风格**编程时尤其普遍 —— 你**从不修改**对象，而是**创建一个纳入了修改的新替代对象**。
> **ES2018 之前**，要做到这点只能：显式列出要拷的属性；或写 `for-in` 之类；或用辅助函数（如前面提过的常见 extend 惯用法），甚至 JavaScript 自己的 `Object.assign`。
> **ES2018+ 起可以用属性展开语法。**

```javascript
// 旧写法（函数调用）
function showDialog(opts) {
    const options = Object.assign({}, defaultOptions, opts);
    // (Use `options.title`, `options.text`, etc.)
}

// ES2018：语法替代函数调用
function showDialog(opts) {
    const options = {...defaultOptions, ...opts};
    // (Use `options.title`, `options.text`, etc.)
}
```

> [!note] 规则
> 在对象字面量里，你可以在**任意表达式**前用省略号 `...` 来"展开"该表达式结果的**自己的、可枚举的属性**。
> 就像对象字面量里一贯的那样，**属性按源码顺序处理（自上而下、从左到右）**，所以若 `defaultOptions` 和 `opts` 有同名属性，来自 **`opts` 的值"赢"**。

**属性展开 vs `Object.assign`**：

| 对比项 | 属性展开 | `Object.assign` |
|---|---|---|
| 合法位置 | **只在对象字面量内** | 任意位置（是函数调用） |
| 源为 `null` / `undefined` | **什么都不做，不是错误** | 跳过这些实参 |
| 拷贝范围 | 只用自己的、**可枚举的**属性 | 同样只拷自己的、可枚举的 |
| **能否赋值给已存在的对象** | ❌ **只能用于创建新对象时** | ✅ **可以赋给已有对象** |

> [!note] 所以 `Object.assign` 仍有位置
> 初看你似乎可以用属性展开全面替代 `Object.assign`，**但 `Object.assign` 还有它的角色：它可以赋值给一个已存在的对象，而属性展开只能在创建新对象时使用。**

> [!info] 脚注 5 的补充
> 若表达式结果是**原始值**，该原始值**在开始展开操作之前被强制转换为对象**。例如，一个原始字符串被强制转换为 `String` 对象。

> [!warning] ★ 为什么 `...` **不是运算符**（p165 NOTE，重要概念）
> 人们很容易把 `...` 想成运算符，**但它不是，也不可能是**。
> 理由：**运算符就像函数** —— **它有操作数（像函数的实参），并产出一个结果值（像函数的返回值）**。但**没有任何"结果值"能表达"在对象里创建这些属性"这件事**。
> → 所以省略号是**主要语法/记号（primary syntax/notation）**，**不是运算符**。这就像 **`while` 循环条件外面的那对括号**：在那个语境里 `()` **不是分组运算符**，它们**只是 `while` 循环语法的一部分**。
> **这个区分很重要**，因为：**运算符可以用在任何需要表达式的地方；而 `...` 只能用在特定位置**（对属性展开而言，**只能在对象字面量内**）。

### Old Habits to New（p166）

#### Use Computed Syntax When Creating Properties with Dynamic Names（p166）

```javascript
// Old habit：先创建对象，再第二步加上具有运行时名字的属性
let name = "answer";
let obj = {};
obj[name] = 42;
console.log(obj[name]); // 42

// New habit
let name = "answer";
let obj = {
    [name]: 42
};
console.log(obj[name]); // 42
```

#### Use Shorthand Syntax When Initializing a Property from a Variable with the Same Name（p166）

```javascript
// Old habit
function getMinMax() {
    let min, max;
    // ...
    return {min: min, max: max};
}

// New habit
function getMinMax() {
    let min, max;
    // ...
    return {min, max};
}
```

#### Use Object.assign instead of Custom "Extend" Functions or Copying All Properties Explicitly（p167）

- **Old habit**：用自定义的 extend（或类似）函数，或者辛辛苦苦用循环把所有（自己的、可枚举的）属性从一个对象拷贝到另一个**已存在的**对象。
- **New habit**：改用 `Object.assign`。

#### Use Spread Syntax When Creating a New Object Based on an Existing Object's Properties（p167）

```javascript
// Old habit
const s1 = {a: 1, b: 2};
const s2 = {a: "updated", c: 3};
const dest = Object.assign({}, s1, s2);
console.log(dest); // {"a": "updated", "b": 2, "c": 3}

// New habit
const s1 = {a: 1, b: 2};
const s2 = {a: "updated", c: 3};
const dest = {...s1, ...s2};
console.log(dest); // {"a": "updated", "b": 2, "c": 3}
```

#### Use Symbol to Avoid Name Collision（p167）

- **Old habit**：为属性使用**晦涩的字符串名**以避免与你控制范围之外的名字冲突。
- **New habit**：改用 **Symbol**。

#### Use Object.getPrototypeOf/setPrototypeOf Instead of __proto__（p167）

- **Old habit**：通过此前非标准的扩展 `__proto__` 取/设对象的原型。
- **New habit**：改用**标准的** `Object.getPrototypeOf` / `Object.setPrototypeOf`（**尽管 `__proto__` 现在在 web 浏览器上已被标准化**）。

#### Use Method Syntax for Methods（p168）

```javascript
// Old habit
const obj = {
    example: function() {
        // ...
    }
};

// New habit
const obj = {
    example() {
        // ...
    }
};
```

> [!warning] 使用限制（收尾提醒）
> 记住：**如果你用了 `super`，该方法就会有指向其原对象的链接，所以如果你把它拷到另一个对象，它会继续用原对象的原型，而不是新对象的。**
> 如果你**不用 `super`（也不用 `eval`）**，一个好的 JS 引擎**会把这个链接优化掉**。

---

## 第 6 章 Iterables, Iterators, for-of, Iterable Spread, Generators（p169）

> [!abstract] 本章主线
> ES2015 引入的**通用迭代（generalized iteration）** —— 经典 "for each" 惯用法的一半，另一半是**生成器**。
> 两大块：
> ① **迭代器/可迭代对象** + 消费它们的 `for-of` 与**可迭代展开（iterable spread）**；
> ② **生成器函数** —— 让创建迭代器变得容易，并把概念推得更远：**通信变成双向的**。
>
> 心法一句话：**迭代器只产出值；生成器既能产出也能消费值。**

### Iterators, Iterables, the for-of Loop, and Iterable Spread Syntax（p170）

> [!note] 背景
> 许多语言都有某种 "for each" 构造用于遍历数组/列表/其他集合的条目。**多年来 JavaScript 只有 `for-in` 循环**，而它**不是通用工具**（它只是用来遍历对象属性的）。**新的 Iterator 与 Iterable "接口"以及使用它们的新语言构造改变了这一点。**

> [!info] 规范里的 "interface" 是什么？（p170 NOTE）
> 从 ES2015 起，规范第一次提到"接口"（代码接口意义上的）。由于 JavaScript **不是强类型的**，"接口"**纯粹是一种约定**。规范描述：接口 *". . . is a set of property keys whose associated values match a specific specification. Any object that provides all the properties as described by an interface’s specification conforms to that interface. An interface is not represented by a distinct object. There may be many separately implemented objects that conform to any interface. An individual object may conform to multiple interfaces."*

#### Iterators and Iterables（p170）

| 概念 | 定义 |
|---|---|
| **iterator（迭代器）** | **一个有 `next` 方法的对象**。每次调用 `next`，返回序列里的下一个值（如果有），以及**一个表示是否已结束的标志** |
| **iterable（可迭代对象）** | **有一个标准方法用于获取其内容迭代器的对象** |

- **标准库里所有列表式/集合式的对象都是可迭代的**：**数组、字符串、定型数组（第 11 章）、Map（第 12 章）、Set（第 12 章）**。
- **普通对象默认不是可迭代的。**

#### The for-of Loop: Using an Iterator Implicitly（p170）

```javascript
const a = ["a", "b", "c"];
for (const value of a) {
    console.log(value);
}
// =>
// "a"
// "b"
// "c"
```

> `for-of` 语句**在幕后从数组取得一个迭代器**，然后用它遍历值，把每个值以 `value` 的形式提供给循环体。

> [!warning] `for-of` ≠ `for-in`（必背对照）
> ```javascript
> const a = ["a", "b", "c"];
> a.extra = "extra property";
>
> for (const value of a) {
>     console.log(value);
> }
> // 上面输出 "a", "b", "c"
>
> for (const key in a) {
>     console.log(key);
> }
> // 上面输出 "0", "1", "2", "extra"
> ```
> - 对同一个数组用 `for-in` 得到的是 **`"0"`、`"1"`、`"2"`** —— **数组条目的属性名**；
> - `for-of` 提供的是**条目的值**（由数组的迭代器定义），因此**只给数组条目的值，不给你可能加到它上面的其他属性的值**（因为数组也是对象）。

> [!note] `for (const value of ...)` 为什么能用 `const`？
> 回忆第 2 章：用 `let` 在 `for` 循环里声明变量时，**每次迭代都会创建一个新变量** —— 在 `for-of` / `for-in` 里同样成立。
> 但在 `for-of`/`for-in` 中，**循环语句本身从不修改该变量的值**¹，所以**可以用 `const` 声明**（用 `let` 或 `var` 也行，对 `var` 的作用域注意事项照旧）。**如果你想在循环体里改这个值，就用 `let`。**
> 脚注 1 的对比：在经典 `for` 循环里，**控制变量会在一次迭代过程中被修改** —— 具体是从第二次迭代开始的开头处（见第 2 章 "Block Scope in Loops" 里 `Bindings` 小节的详细步骤）。

> [!info] `for-of` 不是唯一"隐式使用迭代器"的语言特性
> 还有若干新特性在底层使用可迭代对象，包括：**可迭代展开语法**（本章稍后）、**解构**（第 7 章）、**`Promise.all`**（第 8 章）、**`Array.from`**（第 11 章）、以及 **Map 与 Set**（第 12 章）。

#### Using an Iterator Explicitly（p171）

```javascript
const a = ["a", "b", "c"];
const it = a[Symbol.iterator](); // Step 1
let result = it.next();          // Step 2
while (!result.done) {           // Step 3.a
    console.log(result.value);   // Step 3.b
    result = it.next();          // Step 3.c
}
```

**逐步解释**：

| 步骤 | 说明 |
|---|---|
| **Step 1** | **从数组取得迭代器**。可迭代对象为此提供的方法名是 well-known Symbol **`Symbol.iterator`**（第 5 章）。**调用该方法来取得迭代器** |
| **Step 2** | 调用迭代器的 **`next`** 函数，得到一个**结果对象（result object）**。结果对象是符合 **`IteratorResult` 接口**的对象：有一个 **`done`** 属性指示迭代器是否迭代完毕，以及一个 **`value`** 属性包含当前迭代的值 |
| **Step 3** | 执行循环：(a) 只要结果对象的 `done` 为 false（至少为 falsy²）就 (b) 使用 `value`，然后 (c) 再次调用 `next` |

> [!note] 迭代用的 Symbol 是**全局 Symbol**
> 用于迭代的 Symbol（`Symbol.iterator`，以及第 9 章会讲的另一个）**都是 global Symbols**（见第 5 章），所以**迭代可以跨 realm 工作**。

> [!info] 小优化：把 `result = it.next()` 收进 while 条件
> ```javascript
> const a = ["a", "b", "c"];
> const it = a[Symbol.iterator]();
> let result;
> while (!(result = it.next()).done) {
>     console.log(result.value);
> }
> ```
> 这样调用只出现在一处，**消除了"在两处写同一个调用"的维护隐患**。当然，**能用 `for-of` 或其他自动构造时优先用它们**。

> [!note] 结果对象的两个可选性
> 虽然结果对象被定义为有 `done` 和 `value` 属性，但：**`done` 在其值应为 `false` 时可省略**；**`value` 在其值应为 `undefined` 时可省略**。

> [!info] 脚注 2：falsy 值复习
> falsy 值在用布尔语境时被视为 false，它们是：**`0`、`NaN`、`""`、`undefined`、`null`，以及当然 `false`**；其他所有值都是 truthy。（**嗯……在浏览器上还有 `document.all`** —— 它的诡异 falsiness 见第 17 章。）

#### Stopping Iteration Early（p173）

> [!question] 场景
> 你在搜索迭代器序列里的某个东西，找到就想停。但**如果只是停止调用 `next`，迭代器并不知道你已经用完它了**。它可能还**握着本可以释放的资源**（当然最终 GC 时也会释放，除非是 GC 管不到的那种资源）。

**解法：可选的 `return` 方法** —— 告诉迭代器你用完了它，它应该清理那些"通常到序列结束才会清理"的资源。

```javascript
const a = ["a", "b", "c", "d"];
const it = a[Symbol.iterator]();
let result;
while (!(result = it.next()).done) {
    if (result.value === "c") {
        if (it.return) {
            it.return();
        }
        break;
    }
}
```

> [!warning] `return` 是可选的 —— **必须先检测再调用**
> 第 19 章的**可选链**可以把上面写得更简洁：`it.return?.();`

> [!note] 关于 `return` 的返回值
> 规范说 `return` 必须返回一个结果对象（像 `next` 那样），**"通常" `done` 为 true**；并且如果你给 `return` 传了参数，结果对象的 `value` **"通常"**是该参数的值 —— **但规范也说这个要求不被强制执行**（后面你会看到打破它的办法）。
> → **所以你大概不该依赖其中任何一种行为。JavaScript 运行时自身提供的迭代器若有 `return` 会那样表现，但第三方库的迭代器不能指望。**

> [!question] 用 `for-of` 时怎么调 `return`？你没有迭代器的显式引用啊……
> **答案：你不需要 —— `for-of` 会在你未完成就退出循环时替你做**（即通过 **`break`**、**`return`** 或**抛错**退出）。所以完全不必操心：
> ```javascript
> const a = ["a", "b", "c", "d"];
> for (const value of a) {
>     if (value === "c") {
>         break; // This is just fine, it calls the iterator's `return`
>     }
> }
> ```

> [!info] 第二个可选方法：`throw`
> 你通常**不会**把它用在简单迭代器上，而且 **`for-of` 从不调用它**（即使你从 `for-of` 的循环体里抛出错误）。本章后面讲生成器函数时会讲 `throw`。

#### Iterator Prototype Objects（p173）

> [!note] 事实
> **JavaScript 运行时提供的所有迭代器对象都继承自一个原型对象**，该原型对象提供了适用于你取得它的那个可迭代对象的相应 `next` 方法。
> 例如：**数组迭代器继承自数组迭代器原型对象**，规范里称作 **`%ArrayIteratorPrototype%`**；字符串迭代器继承自 **`%StringIteratorPrototype%`**；Map（第 12 章）迭代器继承自 **`%MapIteratorPrototype%`**，等等。

> [!info] 怎么拿到这些原型的引用
> **标准运行时里没有公开定义的全局或属性直接提供它们**，但你可以很容易地通过对一个你想要类型的迭代器用 **`Object.getPrototypeOf`** 取得引用（例如一个数组迭代器）。

**所有这些迭代器原型都有一层底层原型，规范创造性地称之为 `%IteratorPrototype%`。它只定义一个属性，而且这个属性看着有点怪**：

```javascript
const iteratorPrototype = { // (This name is conceptual, not actual)
    [Symbol.iterator]() {
        return this;
    }
};
```

> [!question] "等等，那不是给可迭代对象用的吗？为什么会出现在迭代器上？！"
> 答案是：**"是的"**；以及 **"为了让迭代器同时也是可迭代的"**。
> **让迭代器可迭代**，就能把迭代器交给 `for-of` 或其他期待可迭代对象的构造。例如，想遍历数组中除第一个之外的所有条目、又不想用 `slice` 取子集：
> ```javascript
> const a = ["one", "two", "three", "four"];
> const it = a[Symbol.iterator]();
> it.next();
> for (const value of it) {
>     console.log(value);
> }
> // =>
> // "two"
> // "three"
> // "four"
> ```

> [!note] 你多半不需要关心这些原型对象。但至少有两种情形你会想访问它们：
> 1. **想给迭代器增加功能**；
> 2. **在手动实现迭代器**（见下一小节）—— 但你通常不会这么做。

**修改内建对象原型的三条常规告诫**：

> A. 确保你添加的任何属性/方法是 **non-enumerable** 的；
> B. 确保它们的名字**不太可能与将来会加入的特性冲突** —— 可以考虑用 Symbol；
> C. 在**绝大多数情况下**，**库代码**（而非应用代码或页面专用代码）**应当完全避免修改原型**。

**示例：给所有迭代器加一个 `myFind`**（为了避免违反告诫 B，不叫 `find`）：

```javascript
// 第 1 步：拿到 %IteratorPrototype% 的引用
// （规范里甚至有一条注释就是这么说的）
const iteratorPrototype = Object.getPrototypeOf(
    Object.getPrototypeOf([][Symbol.iterator]())
);
```

```javascript
// 第 2 步：加方法（原型上的方法通常 non-enumerable 但 writable + configurable）
Object.defineProperty(iteratorPrototype, "myFind", {
    value(callback, thisArg) {
        let result;
        while (!(result = this.next()).done) {
            if (callback.call(thisArg, result.value)) {
                break;
            }
        }
        return result;
    },
    writable: true,
    configurable: true
});

// 使用
const a = ["one", "two", "three", "four", "five", "six"];
const it = a[Symbol.iterator]();
let result;
while (!(result = it.myFind(v => v.includes("e"))).done) {
    console.log("Found: " + result.value);
}
console.log("Done");
```

> 与数组的 `find` 一样：接受一个回调和一个可选的 `thisArg`，返回**回调返回 truthy 值的第一个结果对象**，若从未返回则**返回最后一个结果对象**（其 `done = true`）。
> ⚠ **这类扩展只在显式使用迭代器时才有用**。后面学到生成器函数时，你会看到一个更简单的做法。

#### Making Something Iterable（p176）

> [!note] 方法
> 你已经看到：通过调用可迭代对象的 `Symbol.iterator` 方法取得迭代器；迭代器**至少**要有一个返回 **`{value, done}`** 结果对象的 `next` 方法。
> **要让某个东西可迭代，只要提供那个 `Symbol.iterator` 方法。**

```javascript
const a = {
    0: "a",
    1: "b",
    2: "c",
    length: 3
};
for (const value of a) { // TypeError: a is not iterable
    console.log(value);
}
```

> [!warning] 错误信息差异（p177 边栏）
> 现在**多数 JS 引擎**会给出相当清楚的错误："**x is not iterable**" 或类似。
> 但**有些引擎上可能没那么清楚**："**undefined is not a function**"。
> 为什么？因为引擎**没有**为这种情况做特殊处理：它在对象上查找 `Symbol.iterator` 并尝试调用得到的值；**若对象没有 `Symbol.iterator` 属性，查找结果就是 `undefined`，而你试图把 `undefined` 当函数调用**，就得到那个错误。**好在现在多数引擎加了特殊处理让错误更清楚。**

**Take 1（手动实现，先不继承 `%IteratorPrototype%`）**：

```javascript
// Take 1
a[Symbol.iterator] = function() {
    let index = 0;
    return {
        next: () => {
            if (index < this.length) {
                return {value: this[index++], done: false};
            }
            return {value: undefined, done: true};
        }
    };
};
```

> [!note] 为什么 `next` 用箭头函数？
> **重要的是它要使用 `Symbol.iterator` 方法被调用时的那个 `this`**，无论它自己被怎么调用，这样 `this` 才指向那个伪数组。
> （替代方案：用**方法语法**并在两处都用 `a` 而不是 `this**，因为本例中 `next` 闭包了 `a`。**但如果你是在一个类上做这件事、需要访问实例信息（如 `length`），你通常除了 `this` 没有别的东西可闭包，所以箭头函数更合适。**）

**Take 2：让它继承 `%IteratorPrototype%`**

```javascript
// Take 2
a[Symbol.iterator] = function() {
    let index = 0;
    const itPrototype = Object.getPrototypeOf(
        Object.getPrototypeOf([][Symbol.iterator]())
    );
    const it = Object.assign(Object.create(itPrototype), {
        next: () => {
            if (index < this.length) {
                return {value: this[index++], done: false};
            }
            return {value: undefined, done: true};
        }
    });
    return it;
};
```

> [!warning] Take 1 缺什么？
> 它**没有让迭代器继承自 `%IteratorPrototype%`**（而所有你从 JS 运行时拿到的迭代器都继承它）。后果有两个：
> 1. 如果你像前面那样给 `%IteratorPrototype%` 加了 `myFind`，**这个迭代器不会有那个新增**；
> 2. 它也**没有继承那个让迭代器变成可迭代的 `prototype` 属性**。

**LISTING 6-2：完整例子（用方法语法写在对象上）**

```javascript
// Basic iterator example when not using a generator function
const a = {
    0: "a",
    1: "b",
    2: "c",
    length: 3,
    [Symbol.iterator]() {
        let index = 0;
        const itPrototype = Object.getPrototypeOf(
            Object.getPrototypeOf([][Symbol.iterator]())
        );
        const it = Object.assign(Object.create(itPrototype), {
            next: () => {
                if (index < this.length) {
                    return {value: this[index++], done: false};
                }
                return {value: undefined, done: true};
            }
        });
        return it;
    }
};
for (const value of a) {
    console.log(value);
}
```

> [!tip] 实践建议
> 如果你**经常**写这种手动迭代器，大概会想要一个**可复用的函数**来替你做大部分工作、你只把 `next` 的实现传进去。**但是，你多半会用生成器函数来代替。**（真的，很快就到那节了。）

**LISTING 6-3：把 `Symbol.iterator` 放到原型上，让一整"类"对象都可迭代**

```javascript
// Basic iterator example on a class when not using a generator function
class LinkedList {
    constructor() {
        this.head = this.tail = null;
    }

    add(value) {
        const entry = {value, next: null};
        if (!this.tail) {
            this.head = this.tail = entry;
        } else {
            this.tail = this.tail.next = entry;
        }
    }

    [Symbol.iterator]() {
        let current = this.head;
        const itPrototype = Object.getPrototypeOf(
            Object.getPrototypeOf([][Symbol.iterator]())
        );
        const it = Object.assign(Object.create(itPrototype), {
            next() {
                if (current) {
                    const value = current.value;
                    current = current.next;
                    return {value, done: false};
                }
                return {value: undefined, done: true};
            }
        });
        return it;
    }
}

const list = new LinkedList();
list.add("one");
list.add("two");
list.add("three");

for (const value of list) {
    console.log(value);
}
```

> [!note] 与上一个例子的差别
> 本质上相同，只是**定义在原型上而非直接定义在对象上**。
> 另外，由于 `next` **不用 `this`**（不像伪数组那个例子需要实例特有的信息；每个节点自己链到下一个），它**可以用方法语法定义**，而不必是一个指向箭头函数的属性。

#### Iterable Iterators（p180）

> [!note] 回顾
> 前面说过，**所有继承自 `%IteratorPrototype%` 的迭代器同时也是可迭代的**，因为 `%IteratorPrototype%` 提供了一个 **`Symbol.iterator` 方法，它 `return this`** —— 就是返回调用它的那个迭代器。

**为什么要把迭代器做成可迭代的？**

1. 如前所述：你可能想**跳过或特殊处理某几个条目**，然后用 `for-of` 或其他**消费可迭代对象**（而非迭代器）的机制来处理其余部分；
2. 或者你想**提供一个不带任何可迭代对象的迭代器**（例如作为函数的返回值），而**调用方可能想对它用 `for-of` 之类** —— 让它可迭代就能满足这一点。

```javascript
// Example that doesn't inherit from %IteratorPrototype% (if it did,
// we wouldn't need to implement the [Symbol.iterator] function)
function parents(element) {
    return {
        next() {
            element = element && element.parentNode;
            if (element && element.nodeType === Node.ELEMENT_NODE) {
                return {value: element};
            }
            return {done: true};
        },
        // Makes this iterator an iterable
        [Symbol.iterator]() {
            return this;
        }
    };
}
```

> [!warning] 作者坦言：你不会真这么写
> 原因有二：① 你大概会写成**生成器函数**（"we’ll get there, I promise!"）；② 就算不写生成器，你也会**让迭代器继承 `%IteratorPrototype%`**，而不是自己实现 `Symbol.iterator`。

**LISTING 6-4：完整页面**

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Iterable Iterator Example</title>
</head>
<body>
<div>
    <span>
        <em id="target">Look in the console for the output</em>
    </span>
</div>
<script>

// Not really how you'd write this, but shows how implementing the Symbol.iterator
// method makes it possible to use an iterator with `for-of`
function parents(element) {
    return {
        next() {
            element = element && element.parentNode;
            if (element && element.nodeType === Node.ELEMENT_NODE) {
                return {value: element};
            }
            return {done: true};
        },
        // Makes this iterator an iterable
        [Symbol.iterator]() {
            return this;
        }
    };
}
for (const parent of parents(document.getElementById("target"))) {
    console.log(parent.tagName);
}
</script>
</body>
</html>
```

#### Iterable Spread Syntax（p181）

> [!note] 定义
> 可迭代展开语法提供了一种**消费可迭代对象**的方式：**把它的结果值展开为离散的值**，用于**调用函数**或**创建数组**。
> （第 5 章学的另一种展开 —— **属性展开语法** —— 相似但不同，且**只能用在对象字面量里**。）
> **数组及其他可迭代对象的展开语法是 ES2015 引入的。**

**用例：找出一组数里最小的那个。** `Math.min` 接受可变数量实参并返回最小者：

```javascript
console.log(Math.min(27, 14, 12, 64)); // 12
```

```javascript
// ES5
var a = [27, 14, 12, 64];
console.log(Math.min.apply(Math, a)); // 12     ← 冗长又怪异

// ES2015+
const a = [27, 14, 12, 64];
console.log(Math.min(...a)); // 12
```

> [!note] 展开用的是省略号（`...`），和第 3 章的 **rest 参数**、第 5 章的**属性展开**用的是同一个记号。

**可以放在实参列表的任意位置**：

```javascript
const num1 = 16;
const num2 = 50;
const a = [27, 14, 12, 64];

console.log(Math.min(num1, num2, ...a)); // Math.min(16, 50, 27, 14, 12, 64) == 12
console.log(Math.min(num1, ...a, num2)); // Math.min(16, 27, 14, 12, 64, 50) == 12
console.log(Math.min(...a, num1, num2)); // Math.min(27, 14, 12, 64, 16, 50) == 12
```

> [!warning] 放的位置会改变实参顺序
> 本例中 `Math.min` 不在乎顺序，但**其他接受可变参数列表的函数很可能在乎**（例如数组的 **`push`** 方法会**按你给的实参顺序**把它们推进数组）。

**另一种用法：在数组字面量里展开数组（或其他可迭代对象）**

```javascript
const defaultItems = ["a", "b", "c"];
function example(items) {
    const allItems = [...items, ...defaultItems];
    console.log(allItems);
}
example([1, 2, 3]); // 1, 2, 3, "a", "b", "c"
```

```javascript
// 顺序很重要：换个顺序结果就不同
const defaultItems = ["a", "b", "c"];
function example(items) {
    const allItems = [...defaultItems, ...items];
    console.log(allItems);
}
example([1, 2, 3]); // "a", "b", "c", 1, 2, 3
```

#### Iterators, for-of, and the DOM（p182）

> [!question] 核心问题
> DOM 有各种集合对象，例如 `querySelectorAll` 返回的 **`NodeList`**，以及 `getElementsByTagName` 等较老方法返回的 **`HTMLCollection`**。**"我能对它们用 `for-of` 吗？它们可迭代吗？"**

| 集合 | 现代最新浏览器（Chrome / Firefox / Edge / Safari 均为最新版） | 规范立场 |
|---|---|---|
| **`NodeList`** | ✅ 可迭代 | **WHAT-WG DOM 规范把 `NodeList` 标记为可迭代** |
| **`HTMLCollection`** | ✅ 可迭代 —— **但除 Chromium 之前的 Edge 版本外** | 规范**没有**把 `HTMLCollection` 标记为可迭代 → **旧版 Edge 才是符合规范的**，其他几家是**在规范没要求的情况下额外给 `HTMLCollection` 加了这个特性** |

**LISTING 6-5：**

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Looping DOM Collections</title>
</head>
<body>
<p>
    Lorem <span class="cap">ipsum</span> dolor sit amet, consectetur adipiscing
    elit, sed do eiusmod <span class="cap">tempor</span> incididunt ut
    <span>labore</span> et dolore <span class="cap">magna</span>
    <span class="other">aliqua</span>.
</p>
<script>
for (const span of document.querySelectorAll("span.cap")) {
    span.textContent = span.textContent.toUpperCase();
}
</script>
</body>
</html>
```

> [!tip] 现在还用把 DOM 集合转成数组吗？
> **现在远不如过去那么必要了。**例如过去为了用 `forEach` 必须把 DOM 集合转成数组 —— **在现代浏览器上不再必要**，因为这些集合**现在已经有 `forEach` 了**。
> 但如果你**确实需要一个数组**（比如想用某些高级数组方法），可以用**可迭代展开**来转换：
> ```javascript
> const niftyLinkArray = [...document.querySelectorAll("div.nifty > a")];
> ```

> [!warning] 转译 + polyfill 的注意事项
> 如果你为了老浏览器做转译，**你大概需要为数组提供一个 polyfill 才能让迭代工作 —— DOM 集合同样如此**。
> 通常你用的转译器会提供迭代相关的 polyfill，**至少覆盖 `Array.prototype`**，也可能包括 **`NodeList.prototype`** —— 但它们**可能是需要你显式启用的可选项**。
> **如果你偏好的 polyfill 只处理 `Array.prototype` 而不管 DOM 集合，你可以把 `Array.prototype` 的那个套用到 DOM 集合上**（`Array.prototype.forEach` 同理）。见 LISTING 6-6，**它以 ES5 写成**，所以**即使在较老环境里也能直接使用**（你应把它放在所用 polyfill 之后打进你的 bundle）。
> **但先确认你用的工具是否已经替你处理了这些 —— 通常更好的做法是用经过维护的 polyfill，而不是自己造。**

**LISTING 6-6：`polyfill-dom-collections.js`**

```javascript
;(function() {
    if (Object.defineProperty) {
        var iterator = typeof Symbol !== "undefined" &&
                    Symbol.iterator &&
                    Array.prototype[Symbol.iterator];
        var forEach = Array.prototype.forEach;
        var update = function(collection) {
            var proto = collection && collection.prototype;
            if (proto) {
                if (iterator && !proto[Symbol.iterator]) {
                    Object.defineProperty(proto, Symbol.iterator, {
                        value: iterator,
                        writable: true,
                        configurable: true
                    });
                }
                if (forEach && !proto.forEach) {
                    Object.defineProperty(proto, "forEach", {
                        value: forEach,
                        writable: true,
                        configurable: true
                    });
                }
            }
        };

        if (typeof NodeList !== "undefined") {
            update(NodeList);
        }
        if (typeof HTMLCollection !== "undefined") {
            update(HTMLCollection);
        }
    }
})();
```

### Generator Functions（p184）

> [!abstract] 本质
> **生成器函数的核心就是：看似能在做的事情中间"暂停"、产出一个值、可选地接受一个新值、然后继续 —— 反复如此，想多少次就多少次（愿意的话可以永远）。**
> 这让它们非常强大，初看似乎复杂，**但实际上它们相当简单**。
>
> **它们并不是真的在中间暂停。**在底层，**生成器函数创建并返回一个生成器对象（generator object）**。
> **生成器对象是迭代器，但带有双向的信息流**：**迭代器只产出值，生成器既能产出也能消费值。**
> 你当然可以手动创建生成器对象，但**生成器函数提供语法来显著简化这个过程**（就像 `for-of` 简化了使用迭代器的过程）。

#### A Basic Generator Function Just Producing Values（p185）

**LISTING 6-7：**

```javascript
function* simple() {
    for (let n = 1; n <= 3; ++n) {
        yield n;
    }
}
for (const value of simple()) {
    console.log(value);
}
// 控制台输出 1、2、3
```

**运行流程三步**：

1. 代码调用 `simple`，**得到一个生成器对象**，然后把它交给 `for-of`；
2. `for-of` **向该生成器对象请求一个迭代器**。生成器对象**返回它自己作为迭代器**（生成器对象**间接继承自 `%IteratorPrototype%`**，所以拥有它提供的那个"return this"的 `Symbol.iterator` 方法）；
3. `for-of` 使用生成器对象的 **`next` 方法**取循环里的值并逐个传给 `console.log`。

**两处新东西**：

| 新东西 | 说明 |
|---|---|
| **`function` 关键字后面的 `*`** | **正是它使这个函数成为生成器函数**。`function` 与 `*` 之间**可以有空白**，纯属风格问题 |
| **新关键字 `yield`** | 它**标记生成器函数看似暂停、然后恢复的位置**。你放在它后面的值（如果有）就是生成器在那一刻产出的值。上例中 `yield n;` 依次产出 1、2、3，然后结束。使用生成器的代码通过 `for-of` 看到这些值（因为生成器也是迭代器） |

> [!info] 上下文敏感关键字（context-sensitive keywords，p185 边栏）
> 若干新特性涉及新关键字，例如 `yield`。但**像 `yield` 一样，许多新关键字在 JavaScript 里不一直是保留字，可能在既有代码中被当作标识符（变量名等）使用过**。那么它们怎么能突然变成关键字而不破坏既有代码？
> 通行的做法有两种，共同点是：**新关键字只在"它以前不可能出现"的上下文中才是关键字；在它以前可能出现的上下文中，它不是关键字，代码可以把它当标识符用。**
> - **方式一**：只在**标识符会造成语法错误的位置**定义新关键字 —— 按定义这就意味着没有既有的、能工作的代码会被这个改动破坏。（第 9 章会看到例子：**`async` 只在紧挨 `function` 之前时是关键字**；在它被加入之前，`async function` 是语法错误，就像 `foo function` 现在仍是语法错误。）
> - **方式二**：只在一个**以前不存在的结构内部**定义新关键字 —— 既然它以前不存在，那里就不可能有既有代码使用标识符。**`yield` 就是这样**：它**只在生成器函数内部**是关键字，而生成器函数是新的；在生成器函数被加入之前，`function*` 是语法错误。**在生成器函数之外，`yield` 可以用作标识符。**

#### Using Generator Functions to Create Iterators（p186）

> [!note] 逻辑链
> 生成器函数创建生成器 → 生成器是一种迭代器 → **所以你可以用生成器函数语法来编写你自己的迭代器** —— 而且**比前面那段"创建带正确原型的迭代器对象 + 实现 `next` 方法"的代码简单得多、简洁得多**。

**LISTING 6-8（= 前面的 6-2，手动版）与 LISTING 6-9（生成器版）对照**：

```javascript
// 手动版
const a = {
    0: "a",
    1: "b",
    2: "c",
    length: 3,
    [Symbol.iterator]() {
        let index = 0;
        const itPrototype = Object.getPrototypeOf(
            Object.getPrototypeOf([][Symbol.iterator]())
        );
        const it = Object.assign(Object.create(itPrototype), {
            next: () => {
                if (index < this.length) {
                    return {value: this[index++], done: false};
                }
                return {value: undefined, done: true};
            }
        });
        return it;
    }
};
```

```javascript
// 生成器版（LISTING 6-9）
const a = {
    0: "a",
    1: "b",
    2: "c",
    length: 3,
    // The next example shows a simpler way to write the next line
    [Symbol.iterator]: function*() {
        for (let index = 0; index < this.length; ++index) {
            yield this[index];
        }
    }
};
for (const value of a) {
    console.log(value);
}
```

> [!note] 评价
> **Much simpler, much clearer**（一旦你知道 `yield` 是什么意思）。**生成器函数替你做了所有重活 —— 你写逻辑，不必操心管道细节。**
> 上例用的是**属性定义语法** `[Symbol.iterator]: function*() {`，但**也可以用方法语法**，因为生成器函数可以作方法。

#### Generator Functions As Methods（p187）

> [!note] 生成器函数**可以作方法**，因而**拥有方法的全部特性**（例如能使用 `super`）。

**LISTING 6-10：用生成器方法重写 `LinkedList` 的迭代器**

```javascript
class LinkedList {
    constructor() {
        this.head = this.tail = null;
    }

    add(value) {
        const entry = {value, next: null};
        if (!this.tail) {
            this.head = this.tail = entry;
        } else {
            this.tail = this.tail.next = entry;
        }
    }

    *[Symbol.iterator]() {
        for (let current = this.head; current; current = current.next) {
            yield current.value;
        }
    }
}

const list = new LinkedList();
list.add("one");
list.add("two");
list.add("three");

for (const value of list) {
    console.log(value);
}
```

> [!note] 生成器方法的声明方式
> **把星号（`*`）放在方法名前面** —— 就像 `function` 关键字后面那个名字前的星号一样。（本例的方法名用了第 4 章学的**计算名语法**；如果我们不是在定义一个以 Symbol 命名的方法，它也可以是个简单名字。）
> **这与 getter / setter 方法声明的语法是同构的** —— 用 `*` 占据 `get` 或 `set` 的那个位置。
> 另外注意：生成器版本比手工编码的版本**简单、清晰、简洁得多**。

#### Using a Generator Directly（p188）

**LISTING 6-11：**

```javascript
function* simple() {
    for (let n = 1; n <= 3; ++n) {
        yield n;
    }
}
const g = simple();
let result;
while (!(result = g.next()).done) {
    console.log(result.value);
}
```

> 这段代码从生成器函数（`simple`）取得生成器对象（`g`），然后**完全按你前面看到的迭代器的用法来使用它**（因为生成器就是迭代器）。
> 这还不算激动人心 —— **但当你开始向生成器传值而不只是从中取值时，它会变得有意思得多**（下一节）。

#### Consuming Values with Generators（p189）

> [!note] 生成器的第二个把戏：**它们也能消费值**
> **yield 运算符的结果**就是**被推入（push）生成器的值** —— 也就是它能消费的值。
> **你不能通过 `for-of` 向生成器推值**，所以你必须**直接使用它们，并在调用 `next` 时把想推入的值传进去**。

**LISTING 6-12：把两个推给它的数相加的生成器**

```javascript
function* add() {
    console.log("starting");
    const value1 = yield "Please provide value 1";
    console.log("value1 is " + value1);
    const value2 = yield "Please provide value 2";
    console.log("value2 is " + value2);
    return value1 + value2;
}

let result;
const gen = add();
result = gen.next();    // "starting"
console.log(result);    // {value: "Please provide value 1", done: false}
result = gen.next(35);  // "value1 is 35"
console.log(result);    // {value: "Please provide value 2", done: false}
result = gen.next(7);   // "value2 is 7"
console.log(result);    // {value: 42, done: true}
```

**十步走查（务必跟一遍）**：

1. `const gen = add()` 调用生成器函数，把返回的生成器对象存入 `gen` 常量。**生成器函数内部的逻辑一行都还没运行 —— "starting" 那行没有出现在日志里。**
2. `gen.next()` 运行生成器代码**直到第一个 `yield`**。输出 `"starting"` 行，然后**第一个 `yield` 的操作数 `"Please provide value 1"` 被求值并由生成器提供给调用方**。
3. 该值被**调用代码**在第一个结果对象里收到，并存入 `result`。
4. `console.log(result)` 显示第一个结果：`{value: "Please provide value 1", done: false}`。
5. `gen.next(35)` **把值 35 发送给生成器**。
6. 生成器代码继续：**该值（35）成为那个 `yield` 的结果**（这正是生成器**消费**传进来的值）。代码把它赋给 `value1`、记录它，并**产出（yield）**值 `"Please provide value 2"`。
7. 调用代码在**下一个**结果对象上收到该值，并记录这个新的结果对象：`{value: "Please provide value 2", done: false}`。
8. `gen.next(7)` 把值 7 发送给生成器。
9. 生成器代码继续：该值（7）成为 `yield` 的结果。代码把它赋给 `value2`、记录该值，并**return `value1 + value2`**。
10. 调用代码收到结果对象，存入 `result`，并记录它。注意这次 **`value` 是那个和（42），且 `done` 为 `true`** —— **`done` 为 true 是因为生成器返回（return）了那个值，而不是产出（yield）了它。**

> [!warning] ★ 高频考点：第一次调用 `gen.next()` 不带参数
> 上例中第一次调用 `gen.next()` **没有任何参数**。事实上，**如果你在那里放一个参数，生成器永远看不到它。**
> 原因：那第一次 `next` 调用把生成器**从函数开头推进到第一个 `yield`**，然后返回一个带有第一个 `yield` 产出的值的结果对象。**既然生成器函数的代码是通过"作为 `yield` 的结果"从 `next` 接收值的，它们就没有办法接收第一次 `next` 调用传入的值。**
> → **要给生成器提供初始输入，请把参数放进生成器函数自己的实参列表**，而不是传给第一次 `next`。（本例若要在一开始就给 `add` 一个值，你应该把它传给 `add`，而不是传给第一次 `next`。）

**LISTING 6-13：根据推入的值来分支的生成器（一个小型"猜身份"页面）**

```javascript
function* guesser() {
    if (yield "Are you employed / self-employed at the moment?") {
        if (yield "Do you work full-time?") {
            return "You're in full-time employment.";
        } else {
            return "You're in part-time employment.";
        }
    } else {
        if (yield "Do you spend time taking care of someone instead of working?") {
            if (yield "Are you a stay-at-home parent?") {
                return "You're a parent.";
            } else {
                return "You must be a caregiver.";
            }
        } else {
            if (yield "Are you at school / studying?") {
                return "You're a student.";
            } else {
                if (yield "Are you retired?") {
                    return "You're a retiree.";
                }
                else {
                    return "You're a layabout! ;-)";
                }
            }
        }
    }
}
```

```javascript
function init() {
    const text     = document.getElementById("text");
    const btnYes   = document.getElementById("btn-yes");
    const btnNo    = document.getElementById("btn-no");
    const btnAgain = document.getElementById("btn-again");

    let gen;

    function start() {
        gen = guesser();
        update(gen.next());
        showRunning(true);
    }

    function update(result) {
        text.textContent = result.value;
        if (result.done) {
            showRunning(false);
        }
    }

    function showRunning(running) {
        const {classList} = document.body;
        classList.remove(running ? "done" : "running");
        classList.add(running ? "running" : "done");
    }

    btnYes.addEventListener("click", () => {
        update(gen.next(true));
    });
    btnNo.addEventListener("click", () => {
        update(gen.next(false));
    });
    btnAgain.addEventListener("click", start);

    start();
}

init();
```

> [!note] 关键洞察
> 生成器**根据它消费的值分支了不少**。**它是一个状态机，但却是用你在其他 JavaScript 代码里用的同一种逻辑流语法写出来的。**

**LISTING 6-14："最近三次输入之和"生成器（带循环，通常是无尽循环）**

```javascript
function* sumThree() {
    const lastThree = [];
    let sum = 0;
    while (true) {
        const value = yield sum;
        lastThree.push(value);
        sum += value;
        if (lastThree.length > 3) {
            sum -= lastThree.shift();
        }
    }
}

const it = sumThree();
console.log(it.next().value);  // 0  (there haven't been any values passed in yet)
console.log(it.next(1).value); // 1  (1)
console.log(it.next(7).value); // 8  (1 + 7)
console.log(it.next(4).value); // 12 (1 + 7 + 4)
console.log(it.next(2).value); // 13 (7 + 4 + 2; 1 "fell off")
console.log(it.next(3).value); // 9  (4 + 2 + 3; 7 "fell off")
```

> [!note] 收益
> 使用它的代码**不必自己记录这些值、也不必操心维护滚动和的逻辑**（包括在值"掉出"窗口时把它减掉）—— 你**只需往里推值，并使用它产出的和**。

#### Using return in a Generator Function（p193）

```javascript
function* usingReturn() {
    yield 1;
    yield 2;
    return 3;
}
console.log("Using for-of:");
for (const value of usingReturn()) {
    console.log(value);
}
// =>
// 1
// 2
console.log("Using the generator directly:");
const g = usingReturn();
let result;
while (!(result = g.next()).done) {
    console.log(result);
}
// =>
// {value: 1, done: false}
// {value: 2, done: false}
console.log(result);
// =>
// {value: 3, done: true}
```

> [!warning] 两个要点（易错）
> 1. **`for-of` 看不到 `done = true` 那个结果对象上的值** —— 和你前面看到的 `while` 循环一样，它**检查 `done` 然后退出，不看 `value`**。
> 2. 最后那句 `console.log(result);` **显示了返回值连同 `done = true`**。
>
> **另外**：生成器**只提供一次返回值**。如果你在拿到 `done = true` 的结果对象之后继续调用 `next`，你会得到 **`done = true`、`value = undefined`** 的结果对象。

#### Precedence of the yield Operator（p193）

> [!warning] `yield` 运算符的**优先级非常低**
> 这意味着 `yield` 后面**尽可能多的表达式会在 `yield` 执行之前先被归组到一起**。意识到这点很重要 —— 否则"看着挺合理的代码"就会坑你。

```javascript
let a = yield + 2 + 30; // WRONG
```

```javascript
function* example() {
    let a = yield + 2 + 30; // WRONG
    return a;
}
const gen = example();
console.log(gen.next());   // {value: 32, done: false}
console.log(gen.next(10)); // {value: 10, done: true}
```

> [!question] 为什么第二次调用的结果就是传进去的值，没加上 2 和 30？
> 线索在第一次调用的结果里：**`value = 32`**。
> 记住：**`yield` 右边的表达式是它的操作数，被求值后成为 `next` 的值**。也就是说上面那行实际在做的是：
> ```javascript
> let a = yield (+ 2 + 30);
> ```
> 由于 `2` 前面的一元 `+` 对 `2` 不起任何作用（它已经是数字了），这就等价于：
> ```javascript
> let a = yield 2 + 30;
> ```

**相关陷阱**：

```javascript
let a = yield * 2 + 30; // ERROR   ← 因为没有一元 * 运算符，所以这是语法错误
let a = 2 + 30 + yield; // ERROR   ← JavaScript 语法不允许（主要是历史与解析复杂度原因）
```

**两种正确写法**：

```javascript
// 写法一（作者称最清晰）：把 yield 放进自己的语句
function* example() {
    let x = yield;
    let a = x + 2 + 30;
    return a;
}
const gen = example();
console.log(gen.next());   // {value: undefined, done: false}
console.log(gen.next(10)); // {value: 42, done: true}
```

```javascript
// 写法二：给 yield 加括号，然后它就可以放在表达式里任何合理的位置
function* example() {
    let a = (yield) + 2 + 30;
    return a;
}
const gen = example();
console.log(gen.next());   // {value: undefined, done: false}
console.log(gen.next(10)); // {value: 42, done: true}
```

#### The return and throw Methods: Terminating a Generator（p195）

> [!note] 事实
> **由生成器函数创建的生成器实现了 Iterator 接口的两个可选方法：`return` 和 `throw`。**
> 用它们，使用生成器的代码**实际上可以向生成器函数的逻辑中"注入"一条 `return` 语句或 `throw` 语句，位置就在当前的那个 `yield` 处。**

**复习：生成器执行 `return` 语句时，调用代码看到的结果对象既有有意义的值、又有 `done = true`**

```javascript
function* example() {
    yield 1;
    yield 2;
    return 3;
}
const gen = example();
console.log(gen.next()); // {value: 1, done: false}
console.log(gen.next()); // {value: 2, done: false}
console.log(gen.next()); // {value: 3, done: true}
```

**LISTING 6-15：用生成器的 `return` 方法注入一个并不真实存在于代码里的 `return`**

```javascript
function* example() {
    yield 1;
    yield 2;
    yield 3;
}
const gen = example();
console.log(gen.next());     // {value: 1, done: false}
console.log(gen.return(42)); // {value: 42, done: true}
console.log(gen.next());     // {value: undefined, done: true}
```

> - 第一次 `gen.next()` 把生成器推进到第一个 `yield` 并产出值 1；
> - `gen.return(42)` **强制生成器返回 42**，**完全等价于它代码里在第一个 `yield`（调用 `return` 时它挂起的那个）的位置有 `return 42`**；
> - 正如它代码里真有 `return 42` 那样，**函数终止**，所以 `yield 2` 与 `yield 3` 两条语句**都被跳过**；
> - **由于生成器已完成，之后所有 `next` 调用都只返回 `done = true`、`value = undefined`** 的结果对象（见 LISTING 6-15 最后一次调用）。

**LISTING 6-16：`throw` 方法 —— 注入 `throw` 而非 `return`**

```javascript
function* example() {
    yield 1;
    yield 2;
    yield 3;
}
const gen = example();
console.log(gen.next());                   // {value: 1, done: false}
console.log(gen.throw(new Error("boom"))); // Uncaught Error: boom
console.log(gen.next());                   // (never executed)
```

> 这**完全等价于生成器的逻辑里在当前 `yield` 处有 `throw new Error("boom");`**。

**就像对待真正的 `return` / `throw` 语句一样，生成器可以用 `try/catch/finally` 与"被注入的 return/throw"交互**。

**LISTING 6-17：捕获被注入的 throw**

```javascript
function* example() {
    let n = 0;
    try {
        while (true) {
            yield n++;
        }
    } catch (e) {
        while (n >= 0) {
            yield n--;
        }
    }
}
const gen = example();
console.log(gen.next());             // {value: 0, done: false}
console.log(gen.next());             // {value: 1, done: false}
console.log(gen.throw(new Error())); // {value: 2, done: false}
console.log(gen.next());             // {value: 1, done: false}
console.log(gen.next());             // {value: 0, done: false}
console.log(gen.next());             // {value: undefined, done: true}
```

> [!note] 结果解读
> 注意生成器**如何处理这个 throw：它从（try 块里的）向上计数切换成（catch 块里的）向下计数**。
> 作者的诚实评价：**这本身并非特别有用，也是你在没有非常强的理由时不该做的事**（更好的做法是把生成器写成"通过 `gen.next()` 传一个值告诉生成器改变方向"）—— **但在生成器串联到另一个生成器时会很有用**，就像 `try/catch` 在一个函数调用另一个函数时有用的那些常见情形。

#### Yielding a Generator or Iterable: yield*（p196）

> [!note] 定义
> 一个生成器**可以把控制权交给另一个生成器（或任何可迭代对象），等那个生成器（或可迭代对象）结束后再接着往下走**，方法是使用 **`yield*`**。

**LISTING 6-18：**

```javascript
function* collect(count) {
    const data = [];
    if (count < 1 || Math.floor(count) !== count) {
        throw new Error("count must be an integer >= 1");
    }
    do {
        let msg = "values needed: " + count;
        data.push(yield msg);
    } while (--count > 0);
    return data;
}

function* outer() {
    // Have `collect` collect two values:
    let data1 = yield* collect(2);
    console.log("data collected by collect(2) =", data1);
    // Have `collect` collect three values:
    let data2 = yield* collect(3);
    console.log("data collected by collect(3) =", data2);
    // Return an array of results
    return [data1, data2];
}

let g = outer();
let result;
console.log("next got:", g.next());
console.log("next got:", g.next("a"));
console.log("next got:", g.next("b"));
console.log("next got:", g.next("c"));
console.log("next got:", g.next("d"));
console.log("next got:", g.next("e"));
```

**输出（原书实际结果，复习时用来验证）**：

```text
next got: { value: "values needed: 2", done: false }
next got: { value: "values needed: 1", done: false }
data collected by collect(2) = [ "a", "b" ]
next got: { value: "values needed: 3", done: false }
next got: { value: "values needed: 2", done: false }
next got: { value: "values needed: 1", done: false }
data collected by collect(3) = [ "c", "d", "e" ]
next got: { value: [ [ "a", "b" ], [ "c", "d", "e" ] ], done: true }
```

> [!note] 机制
> 当 `outer` 用 `yield*` 让位给 `collect` 时，**你对 `outer` 生成器的 `next` 方法的调用会去调用 `collect` 那个生成器的 `next`**，产出它的值、并把它要消费的值传进去。
> 例如 `outer` 里的这行 `let data1 = yield* collect(2);` **大致**（只是大致）等价于：
> ```javascript
> // Indicative, but not exactly correct
> let gen1 = collect(2);
> let result, input;
> while (!(result = gen1.next(input)).done) {
>     input = yield result.value;
> }
> let data1 = result.value;
> ```

> [!warning] 关键补充：`throw` / `return` 的**转发**
> **除此之外，JavaScript 运行时确保**：当一个生成器正在执行 `yield*` 时，**对 `throw` 和 `return` 的调用会沿着管道向下传播到最深的那个生成器/迭代器，并从那里向上生效**。
> 而用上面那段"指示性"代码的话，**对那个生成器调用 `throw` 或 `return` 不会被传递下去** —— 它只会在你调用它的那个生成器里生效。

**LISTING 6-19：Forwarded return**

```javascript
function* inner() {
    try {
        let n = 0;
        while (true) {
            yield "inner " + n++;
        }
    } finally {
        console.log("inner terminated");
    }
}
function* outer() {
    try {
        yield "outer before";
        yield* inner();
        yield "outer after";
    } finally {
        console.log("outer terminated");
    }
}

const gen = outer();
let result = gen.next();
console.log(result);     // {value: "outer before", done: false}
result = gen.next();
console.log(result);     // {value: "inner 0", done: false}
result = gen.next();
console.log(result);     // {value: "inner 1", done: false}
result = gen.return(42); // "inner terminated"
                         // "outer terminated"
console.log(result);     // {value: 42, done: true}
result = gen.next();
console.log(result);     // {value: undefined, done: true}
```

> [!note] 现象解读
> 当 `outer` 的生成器正用 `yield*` 把控制权交给 `inner` 的生成器时，**对 `outer` 生成器调用 `return` 被转发给了 inner 生成器并在那里生效**（可以从它 `finally` 块里的 `console.log` 看到）。
> **但它不只在那儿造成了一次 return，它也在 outer 生成器里造成了一次 return** —— **就好像 inner 生成器里有 `return 42`，而 outer 生成器返回了 inner 的返回值，位置就在各自生成器当时挂起的那些 `yield` 处。**

> [!info] 变体：`forwarded-return-with-yield.js`（下载包里的文件）
> 与 `forwarded-return.js` 相同，只是在 `console.log("outer terminated");` 那行**之上**多加了一行 `yield "outer finally";`。输出是：
> ```text
> const gen = outer();
> let result = gen.next();
> console.log(result);     // {value: "outer before", done: false}
> result = gen.next();
> console.log(result);     // {value: "inner 0", done: false}
> result = gen.next();
> console.log(result);     // {value: "inner 1", done: false}
> result = gen.return(42); // "inner terminated"
> console.log(result);     // {value: "outer finally", done: false}
> result = gen.next();     // "outer terminated"
> console.log(result);     // {value: 42, done: true}
> ```
> **注意**：`gen.return` 调用**没有返回你传进去的值（42）** —— 它返回的是 outer 生成器中那个新 `yield` 产出的 `"outer finally"`，而且 **`done` 仍是 `false`**。但**后来**，在最后一次 `next` 调用之后、生成器结束时，它返回 `value = 42`、`done = true` 的结果对象。
> **42 被保留下来、稍后才返回，看着有点怪 —— 但在生成器函数之外，`finally` 块也是这样工作的**：
> ```javascript
> function example() {
>     try {
>         console.log("a");
>         return 42;
>     } finally {
>         console.log("b");
>     }
> }
> const result = example(); // "a"
>                           // "b"
> console.log(result);      // 42
> ```

> [!warning] 生成器可以返回**不同于**你在 `return` 方法调用里给的值（覆盖）
> 这又和"有一条 `return` 语句"是一样的。看这个非生成器函数返回什么：
> ```javascript
> function foo() {
>     try {
>         return "a";
>     } finally {
>         return "b";
>     }
> }
> console.log(foo());   // "b" —— finally 块里的 return 覆盖了第一个
> ```
> **这通常是不好的实践，但确实可能。生成器函数也能这样，包括覆盖一个被注入的 `return`**：
> ```javascript
> function* foo(n) {
>     try {
>         while (true) {
>             n = yield n * 2;
>         }
>     } finally {
>         return "override";  // (Generally poor practice)
>     }
> }
> const gen = foo(2);
> console.log(gen.next());    // { value: 4, done: false }
> console.log(gen.next(3));   // { value: 6, done: false }
> console.log(gen.return(4)); // { value: "override", done: true }
> ```
> 注意 `return` 返回的结果对象里 **`value = "override"`，而不是 `value = 4`**。

**由于 `yield*` 会把这些调用转发给最内层的生成器，LISTING 6-19 里的 inner 也能做同样的事**（精简示例）：

```javascript
function* inner() {
    try {
        yield "something";
    } finally {
        return "override"; // (Generally poor practice)
    }
}
function* outer() {
    yield* inner();
}
const gen = outer();
let result = gen.next();
console.log(gen.return(42)); // {value: "override", done: true}
```

> 注意 `return` 调用**被从 outer 的生成器转发给了 inner 的** —— 这让 inner 在 `yield` 那一行**实际上发出了一次 return**，但**随后那个 return 被 `finally` 块里的那个覆盖了**。然后，**那个 `return` 调用也让 outer 返回了 inner 的返回值**，尽管 outer 里**没有任何代码做这件事**。

**`throw` 方法在这种情形下更容易理解**：它的行为**完全等同于最内层的活动生成器/迭代器使用了 `throw` 语句**，于是自然地**沿（有效的）调用栈向上传播，直到/除非被 `try/catch` 捕获**（或被 `finally` 块里的 `return` 覆盖，如上例）：

```javascript
function* inner() {
    try {
        yield "something";
        console.log("inner - done");
    } finally {
        console.log("inner - finally");
    }
}
function* outer() {
    try {
        yield* inner();
        console.log("outer - done");
    } finally {
        console.log("outer - finally");
    }
}
const gen = outer();
let result = gen.next();
result = gen.throw(new Error("boom")); // inner - finally
                                       // outer - finally
                                       // Uncaught Error: "boom"
```

### Old Habits to New（p201）

#### Use Constructs That Consume Iterables（p201）

```javascript
// Old habit
for (let n = 0; n < array.length; ++n) {
    console.log(array[n]);
}
// or
array.forEach(entry => console.log(entry));

// New habit（循环体里不需要索引时）
for (const entry of array) {
    console.log(entry);
}
```

> [!note] 但 `for` 和 `forEach` 仍有用例
> 1. **循环体里需要索引变量**³；
> 2. **你传的是一个已存在的函数给 `forEach`，而不是新建一个**。
>
> 脚注 3：第 11 章会讲数组新的 **`entries` 方法**，配合第 7 章的**可迭代解构**，**即使你想要索引也仍可以用 `for-of`**（如果你喜欢）。

#### Use DOM Collection Iteration Features（p201）

```javascript
// Old habit
Array.prototype.slice.call(document.querySelectorAll("div")).forEach(div => {
    // ...
});
// or
Array.prototype.forEach.call(document.querySelectorAll("div"), div => {
    // ...
});

// New habit
for (const div of document.querySelectorAll("div")) {
    // ...
}
```

> 前提：**确保 DOM 集合在你的环境里是可迭代的**（必要时通过 polyfill），然后**直接使用它的可迭代性**。

#### Use the Iterable and Iterator Interfaces（p202）

- **Old habit**：在你自己的集合类型上定义**自定义的迭代技术**。
- **New habit**：改为**让你的集合类型变得可迭代** —— 实现 **`Symbol.iterator` 函数**和一个迭代器（**也许用生成器函数来写**）。

#### Use Iterable Spread Syntax in Most Places You Used to Use Function.prototype.apply（p202）

```javascript
// Old habit
const array = [23, 42, 17, 27];
console.log(Math.min.apply(Math, array)); // 17

// New habit
const array = [23, 42, 17, 27];
console.log(Math.min(...array)); // 17
```

#### Use Generators（p202）

- **Old habit**：编写**极其复杂的状态机**，而它们**本可以用代码流语法更好地建模**。
- **New habit**：改为**把逻辑定义在一个生成器函数里**，然后使用得到的生成器对象。
- ⚠ **不过**：对于那些**用代码流语法并不能更好建模**的状态机，生成器函数**可能不是正确的选择**。

---

## 第 7 章 Destructuring（p203）

> [!abstract] 本章主线
> **解构（destructuring）** = 用语法从结构里把东西取出来。ES2015 加入、ES2018 扩展。
> 全章的"元规则"只有一句：**对象解构模式的语法与对象字面量完全相同，只是作用相反** —— 对象字面量**把结构组装起来**，解构模式**把结构拆开**，**方式一模一样**。数组解构与数组字面量的关系同理。
> 由此自然推出本章其余内容：默认值、重命名、计算属性名、嵌套、rest、参数解构、循环里解构。

### Overview（p203）

```javascript
var first = obj.first; // Manual destructuring
```

> [!note] 定义
> **解构就是把它从它所处的结构里提取出来**，这里是用语法来做。你从开始编程起就一直在做某种"手工解构"（大概没叫过这个名字）—— 例如把对象属性的值取出来放进变量：上面那行**通过从 `obj` 复制 `first` 而解构了它**（把它从对象结构里提取出来）。
>
> 解构语法给了你一种新的做法，**可以更简洁**（虽然并不必然），而且相当强大 —— 提供**默认值、重命名、嵌套、rest 语法**。**它也带来清晰度和表达力，尤其在应用于函数参数时。**

### Basic Object Destructuring（p204）

```javascript
let obj = {first: 1, second: 2};
let a = obj.first;          // Old, manual destructuring
console.log(a);             // 1

let obj = {first: 1, second: 2};
let {first: a} = obj;       // New destructuring syntax
console.log(a);             // 1
```

> [!note] 语义
> 那个解构告诉 JS 引擎：**把 `first` 属性的值放进变量 `a`**。
> 眼下它**既比手工形式更长、更别扭** —— 但你马上会看到它如何变得更简洁、更有表达力。

> [!note] ★ 核心洞察：解构模式与对象字面量互为镜像
> 注意解构模式 `{first: a}` **看起来正好像一个对象字面量**。这是**有意为之** —— **它们的语法完全相同，尽管用途相反**。
> - 在对象字面量 `{first: a}` 中：**`first` 是要创建的属性名，`a` 是该属性值的来源**；
> - 在对象解构模式 `{first: a}` 中：**恰好反过来** —— **`first` 是要读取的属性名，`a` 是要把值放进去的目标**。
>
> **JS 引擎从上下文判断你在写对象字面量还是解构模式**：例如，**对象字面量不能出现在赋值的左手边**；**解构模式不能用在需要值的地方**（如赋值的右手边）。

```javascript
let {first: a} = {first: 42};
console.log(a); // 42
```

> [!info] 建议复习原书图表：第 204 页 - 图 7-1
> 一行代码被标注为左侧"Destructuring pattern"、右侧"Object literal"。
> 核心结论：**先求值对象字面量（创建新对象、把 42 放进它的 `first` 属性），然后在向左侧赋值时，解构模式取出 `first` 属性的值并放进变量 `a`**。

> [!note] 目标（target）可以是什么？
> 上例的目标是**用 `let` 声明的变量 `a`**。但**解构模式的目标可以是任何你能赋值的东西**：**变量、对象属性、数组条目**等 —— **只要它能出现在赋值的左手边，你就可以用解构赋值给它**。
> （这也意味着**你可以让目标是另一个解构模式** —— 见后面的 "Nested Destructuring" 小节。）

**属性不存在时**（与手工解构完全一样）→ 变量得到 **`undefined`**：

```javascript
let obj = {first: 1, second: 2};
let {third: c} = obj;
console.log(c);         // undefined, obj doesn't have a property called 'third'
```

> 这个解构**与 `let c = obj.third;` 完全等价**，所以行为也相同。

**简写：属性名与变量名相同时使用**

```javascript
let obj = {first: 1, second: 2};
let {first: first} = obj;
console.log(first);         // 1

// 省掉冒号及其后面的名字
let obj = {first: 1, second: 2};
let {first} = obj;
console.log(first);         // 1
```

> [!note] 现在它比等价写法**更简洁**了，因为老的等价写法重复了名字：`let first = obj.first;`
> **如果 `{first}` 看着眼熟** —— 那是因为它是第 5 章**简写属性**的**逆运算**：如果那是个对象字面量，它会创建一个叫 `first` 的属性，并从名为 `first` 的处于作用域内的标识符取得该属性的初始值。
> **再一次：对象解构语法与对象字面量语法完全相同；不同之处只在于 JS 引擎拿它做什么。**

**一次取多个属性 —— 表达力就在这里**

```javascript
const obj = {first: 1, second: 2};
let {first, second} = obj;
console.log(first, second); // 1 2

// 等价于
let first = obj.first, second = obj.second;
```

> [!tip] 为什么更有表达力
> 把 `{first, second}` 放在左边、只把对象放右边，**（一旦你习惯了！）你到底要从对象里取什么就相当清楚了**。
> 相比之下，较长的形式里 `second` **埋在语句中间，很容易被忽略**。
> 而且**省了不少打字/阅读量**：老写法要把 `first`、`second`、`obj` 各写（或读）**两遍**，新写法只需**一遍**。

**消除不必要的临时变量**

```javascript
// 之前
const obj = getSomeObject();
let first = obj.first;
let second = obj.second;

// 之后
let {first, second} = getSomeObject();
```

> **完全不需要 `obj` 这个变量！**

> [!warning] ★ 经典陷阱：语句位置上的解构赋值必须加括号
> 解构**不限于变量/常量初始化器** —— 你可以用在**任何赋值**里（以及**参数列表**里，见后）。但有个小 "gotcha"：
> **如果你在一个 JS 解析器期待语句（而非表达式）的地方做这个赋值，你需要把赋值表达式用括号包起来**，否则解析器会把开头的花括号（`{`）当作**块的开始**。
> ```javascript
> let first, second;
> // ...
> {first, second} = getSomeObject();   // SyntaxError: Unexpected token =
> ({first, second} = getSomeObject()); // Works
> ```
> 用括号告诉解析器**它面对的是一个表达式**，所以开头的 `{` 就不可能是块的开始。

> [!question] 自测：`let {first, second} = undefined;` 会怎样？
> 想一下"去糖"后的版本：
> ```javascript
> const temp = undefined;
> let first = temp.first, second = temp.second;
> ```
> **如果你认为会报错，你完全正确。**一如既往：**试图从 `undefined`（或 `null`）读属性就是 `TypeError`。**

> [!question] 那么 `let {first, second} = 42;` 呢？
> **不是错误 —— 这是个有点刁的问题。**记住去糖版本：
> ```javascript
> const temp = 42;
> let first = temp.first, second = temp.second;
> ```
> 就像其他任何把数字当对象对待的情形一样，**这个原始值数字被强制转换为 `Number` 对象**，然后**从那个对象上读取 `first` 和 `second` 属性**。
> 它们当然不存在（**除非有人改过 `Number.prototype`！**），所以 `first` 与 `second` 得到 **`undefined`**。
> （**试试把 `first` 换成 `toString`，并 log 你得到的类型** —— 会得到 `"function"`。）

### Basic Array (and Iterable) Destructuring（p207）

```javascript
const arr = [1, 2];
const [first, second] = arr;
console.log(first, second); // 1 2

// 就像你写了：
const first = arr[0], second = arr[1];
```

> [!note] 规则
> 不出所料，数组解构用**方括号 `[]`**（而对象解构用花括号 `{}`）。
> **就像对象解构用的语法与对象字面量完全相同，数组解构用的语法与数组字面量完全相同。**
> **每个目标接收到什么值取决于它在模式中的位置**：`[first, second]` 中 `first` 得到 `arr[0]`（因为它在第 0 位），`second` 得到 `arr[1]`（因为它在第 1 位）。

**可以留空你不想要的条目**：

```javascript
const arr = [1, 2];
const [, second] = arr;
console.log(second); // 2

// 中间也能留空
const arr = [1, 2, 3, 4, 5];
const [, b, , , e] = arr;
console.log(b, e); // 2 5
```

> 当然，**就像它们所镜像的数组字面量一样，如果留空的条目超过两三个，可读性就会受影响**。（见本章后面的 "Using Different Names" 有替代方案。）

> [!note] 数组解构**不需要**括号
> 与对象解构不同，**在期待语句的位置做赋值（而非初始化）时，你不需要把表达式包进括号** —— 开头的方括号（`[`）**不像开头的花括号（`{`）那样有歧义**，至少在通常情况下如此：
> ```javascript
> const arr = [1, 2];
> let first, second;
> [first, second] = arr;
> console.log(first, second); // 1 2
> ```

> [!warning] ★ ASI 陷阱（依赖自动分号插入的人必看）
> 如果你**习惯依赖 ASI 而不写显式分号**，一如既往要**警惕以方括号开头的语句** —— 如果前一行末尾没有分号告诉它，**ASI 常常会把它当成前一行末尾表达式的一部分**。
> 上面的例子**没有分号也没问题**，但**如果解构之前有（例如）一个函数调用，就不行了**：
> ```javascript
> const arr = [1, 2]
> let first, second
> console.log("ASI hazard")
> [first, second] = arr  // TypeError: Cannot set property 'undefined' of undefined
> console.log(first, second)
> ```
> **为什么会失败？** 因为解析器把 `[first, second]` 当成**属性访问器**（里面是个逗号表达式），在给 `console.log` 的返回值设置属性 —— 就像你写的是：
> ```javascript
> console.log("ASI hazard")[first, second] = arr
> ```
> 经过一系列步骤，最终**试图在 `console.log` 的结果上设置属性值**。由于 `console.log` 返回 `undefined`，这失败了 —— **你不能给 `undefined` 设属性**。
> （**这类 ASI 陷阱不总是报错，有时你只会得到奇怪的 bug。但这个会报错。**）
>
> **解法**：如果你依赖 ASI，你大概已经知道这个陷阱，并且**习惯在"否则会以左方括号开头"的行首放一个分号**：
> ```javascript
> const arr = [1, 2]
> let first, second
> console.log("ASI hazard")
> ; [first, second] = arr
> console.log(first, second) // 1, 2
> ```
> **使用解构只是意味着你可能会有更多以方括号开头的行。**

### Defaults（p208）

```javascript
const obj = {first: 1, second: 2};
const {third} = obj;
console.log(third); // undefined

const obj = {first: 1, second: 2};
const {third = 3} = obj;
console.log(third); // 3
```

> [!note] 与第 3 章的函数参数默认值**完全一样**
> **默认值只在"取属性的结果是 `undefined`"时才被求值并使用** —— 要么因为**对象没有该属性**，要么因为**该属性的值是 `undefined`**。
> 而且**就像函数参数默认值一样**，虽然它类似于 `third = obj.third || 3` 这个技巧，**但它的问题更少**，因为**默认值只在有效值为 `undefined` 时生效，而不是在任何其他 falsy 值时生效**¹：
> ```javascript
> const obj = {first: 1, second: 2, third: 0};
> const {third = 3} = obj;
> console.log(third); // 0, not 3
> ```

**LISTING 7-1：默认值是表达式、按源码顺序求值**

```javascript
function getDefault(val) {
    console.log("defaulted to " + val);
    return val;
}
const obj = {first: 1, second: 2, third: 3, fourth: undefined};
const {
    third = getDefault("three"),
    fourth = getDefault("four"),
    fifth = getDefault("five")
} = obj;
// "defaulted to four"
// "defaulted to five"
console.log(third);  // 3
console.log(fourth); // "four"
console.log(fifth);  // "five"
```

> [!note] 三者对比（必背）
> - **`third`**：`getDefault` **没被调用** —— 因为 `obj` 有一个叫 `third` 的属性，且值**不是 `undefined`**；
> - **`fourth`**：**被调用了** —— 虽然 `obj` 有 `fourth` 属性，但**它的值是 `undefined`**；
> - **`fifth`**：**被调用了** —— `obj` **根本没有 `fifth` 属性**，所以它的有效值是 `undefined`。
> 另外注意 **`getDefault` 的调用是按顺序的**：先是 `fourth` 那个，然后 `fifth` 那个 —— **解构按源码顺序进行**。

> [!info] "FALSY" 与 "TRUTHY" 复习（p209 边栏）
> **falsy 值**：在用作布尔值（如 `if` 条件）时被强制为 false 的值，它们是：**`0`、`""`、`NaN`、`null`、`undefined`，以及当然 `false`**。（**DOM 的 `document.all` 也是 falsy**，第 17 章会讲。）**其他所有值都是 truthy。**

> [!info] 脚注 1 的补充（提前预告第 17 章的 **空值合并**）
> 第 17 章要学的**空值合并运算符**让你更接近：`const third = obj.third ?? 3;` —— **只有当左操作数的值是 `undefined` 或 `null` 时才使用右操作数**。
> 所以二者相似，**但参数默认值与解构默认值都只对 `undefined` 生效**。

**后面的目标可以在默认值里引用前面的目标**（与参数列表里的默认值同理）：

```javascript
const obj = {a: 10, b: 20};
const {a, b, c = a * 3} = obj;
console.log(c);  // 30
```

> [!warning] 只能引用模式中**更早定义**的目标 —— 这样不行：
> ```javascript
> const obj = {a: 10, b: 20};
> const {c = a * 3, b, a} = obj; // ReferenceError: a is not defined
> console.log(c);
> ```
> 看去糖版本就明白了 —— 那时 `a` 还没被声明：
> ```javascript
> const obj = {a: 10, b: 20};
> const c = typeof obj.a === "undefined"
>           ? a * 3       // ReferenceError: a is not defined
>           : obj.c;
> const b = obj.b;
> const a = obj.a;
> console.log(c);
> ```

> [!question] 自测：如果变量**已经声明**过呢？下面这段代码运行结果是什么？
> ```javascript
> let a, b, c;
> const obj = {a: 10, b: 20};
> ({c = a * 3, b, a} = obj);
> console.log(c);
> ```
> **答案是 `NaN`** —— 因为计算 `c` 的默认值时，`a` 的值是 `undefined`，而 **`undefined * 3` 是 `NaN`**。

### Rest Syntax in Destructuring Patterns（p210）

```javascript
const a = [1, 2, 3, 4, 5];
const [first, second, ...rest] = a;
console.log(first);     // 1
console.log(second);    // 2
console.log(rest);      // [3, 4, 5]
```

> [!note] 规则
> `first` 得到第一个数组条目的值，`second` 得到第二个，**`rest` 得到一个包含其余值的新数组**。
> **模式里的 rest 条目必须在最后**（就像 rest 参数必须在函数参数列表的最后一样）。

| 版本 | 能力 |
|---|---|
| **ES2015** | **数组**解构的 rest 语法 |
| **ES2018** | **对象**解构的 rest 语法 —— 它是第 5 章**对象属性展开**的**逆运算** |

```javascript
const obj = {a: 1, b: 2, c: 3, d: 4, e: 5};
const {a, d, ...rest} = obj;
console.log(a);     // 1
console.log(d);     // 4
console.log(rest);  // {b: 2, c: 3, e: 5}
```

> **rest 条目得到一个新对象，包含原对象里未被模式中其他条目消费掉的属性。**
> 上例中它拿到 `b`、`c`、`e`，**但没有 `a` 和 `d`**，因为 `a` 和 `d` 已被模式中靠前的部分消费。
> **就像可迭代解构的 rest 条目一样，它必须是模式里的最后一项。**

### Using Different Names（p211）

> [!note] 目前为止（除本章开头外），你看到的对象解构都用源属性名作为目标变量/常量的名字。如果你有充分理由不想用那个名字呢？

**典型情形：属性名不是合法的标识符**

```javascript
const obj = {"my-name": 1};
let {my-name} = obj;     // SyntaxError: Unexpected token -
let {"my-name"} = obj;   // SyntaxError: Unexpected token }
```

> [!note] 为什么不行？
> **属性名几乎可以包含任何东西，但标识符名有相当严格的规则**（例如不能有连字符），而且**与属性名不同，标识符没有加引号的形式**。
> 手工做法就是换个名字：`const myName = obj["my-name"];`

**解构的等价做法 —— 显式给出变量名，而不是用简写**：

```javascript
const obj = {"my-name": 1};
const {"my-name": myName} = obj;
console.log(myName);      // 1
```

> 这就是上面手工版本的等价物。**记住语法与对象初始化器语法完全一致 —— 包括属性名可以加引号这一点。**

**若属性名是合法标识符、你只是不想用它** —— 就不需要引号：

```javascript
const obj = {first: 1};
const {first: myName} = obj;
console.log(myName);      // 1
```

> [!tip] 另一个用途：从数组里挑出几个特定的索引
> 回忆前面那个在模式里留空的例子：
> ```javascript
> const arr = [1, 2, 3, 4, 5];
> const [, b, , , e] = arr;
> console.log(b, e); // 2, 5
> ```
> 它能用，但**要数清那里有几个空位（尤其是 `e` 之前那几个）让阅读变得困难**。
> **由于数组也是对象**，你也许可以**改用对象解构**让意图更清晰：
> ```javascript
> const arr = [1, 2, 3, 4, 5];
> const {1: b, 4: e} = arr;
> console.log(b, e); // 2 5
> ```
> **数字常量是合法的属性名，但不是合法的标识符**（你不能有叫 `1` 和 `4` 的变量），所以**不需要引号，但确实需要重命名**（这里重命名为 `b` 和 `e`）。
>
> ⚠ **这个索引技巧能成立是因为数组索引就是属性名 —— 所以它对一般的可迭代对象不成立，只对数组成立。**（如果这个可迭代对象是有限的，你可以用 `Array.from` 先拿到数组再用这个技巧，不过那可能有点杀鸡用牛刀。）

> [!note] 显式指定目标时，目标可以是**任何你能赋值的东西** —— 例如**对象属性**：
> ```javascript
> const source = {example: 42};
> const dest = {};
> ({example: dest.result} = source);
> console.log(dest.result); // 42
> ```

### Computed Property Names（p212）

> [!note] 第 5 章学了对象字面量里的计算属性名。**既然对象解构用的语法与对象字面量完全相同，解构时也能用计算属性名**：

```javascript
let source = {a: "ayy", b: "bee"};
let name = Math.random() < 0.5 ? "a" : "b";
let {[name]: dest} = source;
console.log(dest); // "ayy" half the time, "bee" the other half
```

> 这段代码中 `name` 变量**有一半时间取值 `"a"`、一半时间取值 `"b"`**，所以 `dest` 变量**有一半时间从 `a` 属性取值、另一半时间从 `b` 属性取值**。

### Nested Destructuring（p212）

> [!note] 到目前为止你只从数组/对象的**顶层**取值，但**解构语法可以通过在模式里嵌套来深入**。
> 作者幽默："你永远猜不到 —— 你用的方式和你在对象/数组字面量里创建嵌套对象/数组的方式一样！谁想得到呢。"

```javascript
const obj = {a: [1, 2, 3], b: [4, 5, 6]};
let {a: array} = obj;
console.log(array); // [1, 2, 3]
```

> 回看：这里 `array` 是 `a` 属性值的目标。**在所有你见过的例子里，目标（`:` 右边的部分）一直是变量/常量等**，解构出的值就放进去。
> **但如果你只想要那个数组里的前两个条目作为离散变量，你可以把目标改成一个数组解构模式，里面放目标变量**：

```javascript
const obj = {a: [1, 2, 3], b: [4, 5, 6]};
let {a: [first, second]} = obj;
console.log(first, second); // 1 2
```

> 再次注意这**如何精确镜像"创建一个带有新数组初始化属性的对象"**（那个新数组由 `first` 与 `second` 的值构建）。**我们只是把它用在了等号另一侧**，因为我们在**拆开**结构而不是组装它。

```javascript
// 对对象同样适用
const arr = {first: {a: 1, b: 2}, second: {a: 3, b: 4}};
const {first: {a}, second: {b}} = arr;
console.log(a, b); // 1 4
```

> 上面这段代码**从 `first` 属性引用的对象里取出了 `a` 属性**，并**从 `second` 属性引用的对象里取出了 `b` 属性**。

```javascript
// 外层结构也可以是数组
const arr = [{a: 1, b: 2}, {a: 3, b: 4}];
const [{a}, {b}] = arr;
console.log(a, b); // 1 4
```

> 上面这段代码**从第一个数组条目里的对象取出 `a` 属性**，并**从第二个数组条目里的对象取出 `b` 属性**。
> **就像对象和数组字面量一样，你能用的嵌套层数基本没有限制。**

### Parameter Destructuring（p213）

```javascript
function example({a, b}) {
   console.log(a, b);
}
const o = {a: "ayy", b: "bee", c: "see", d: "dee"};
example(o);              // "ayy" "bee"
example({a: 1, b: 2});   // 1 2
```

> [!note] 语义
> 注意参数列表里用的对象解构（`{a, b}`）。**`example` 接受单个参数并把它解构成两个局部绑定**，几乎就像你写了：
> ```javascript
> function example(obj) {
>    let {a, b} = obj;
>    console.log(a, b);
> }
> ```
> **之所以说"几乎"**：① 因为有个临时参数 `obj`；② 因为**如果参数列表包含任何默认参数值，它发生在参数列表特有的作用域里，而不是函数体内**。
> **另外**：**参数更像是 `var` 声明的变量，而不是 `let` 声明的变量**（由于历史原因）。

**被解构的参数不必是第一个、也不必是唯一一个 —— 它可以在参数列表的任意位置**：

```javascript
function example(first, {a, b}, last) {
   console.log(first, a, b, last);
}
const o = {a: "ayy", b: "bee", c: "see", d: "dee"};
example("alpha", o, "omega");               // "alpha" "ayy" "bee" "omega"
example("primero", {a: 1, b: 2}, "ultimo"); // "primero" 1 2 "ultimo"
```

> [!info] 建议复习原书图表：第 214 页 - 图 7-2
> 概念上你可以把它想象成**一个大的嵌套数组解构模式**：**把参数列表用方括号围起来形成数组解构模式**，然后在右边放上等号和实参数组。
> ```javascript
> function example(first, {a, b}, last) {
>    console.log(first, a, b, last);
> }
> example(1, {a: 2, b: 3}, 4); // 1 2 3 4
> // 与下面这个赋值的工作方式完全相同（实参作为数组）：
> let [first, {a, b}, last] = [1, {a: 2, b: 3}, 4];
> console.log(first, a, b, last); // 1 2 3 4
> ```
> 核心结论：**参数列表本身就是一个（隐式的）解构模式。**

```javascript
// 可迭代解构同样可用
function example([a, b]) {
   console.log(a, b);
}
const arr = [1, 2, 3, 4];
example(arr);                  // 1, 2
example(["ayy", "bee"]);       // "ayy", "bee"

// 解构默认值同样可用
function example({a, b = 2}) {
   console.log(a, b);
}
const o = {a: 1};
example(o);              // 1 2
```

> 那里 `b` 被赋予默认值，因为 `o` 没有 `b`。**如果 `o` 有 `b` 但它的值是 `undefined`，同样会被赋予默认值。**

> [!question] 但……一个参数都没传进来会怎样？
> ```javascript
> example();
> ```
> **如果你说会报错，正中靶心。**这就跟这样做一样：
> ```javascript
> let {a, b = 2} = undefined;
> // 或者，若考虑整个参数列表：
> let [{a, b = 2}] = [];
> ```
> **你不能从 `undefined` 读属性 —— 试图这么做就是 `TypeError`。**

> [!note] 解法（回想第 3 章）：**默认参数值**
> ```javascript
> function example({a, b = "prop b def"} = {a: "param def a", b: "param def b"}) {
>    console.log(a, b);
> }
> example();                    // "param def a" "param def b"
> example({a: "ayy"});          // "ayy " "prop b def"
> ```

> [!info] 建议复习原书图表：第 215 页 - 图 7-3（这行代码的三个组成部分）
> - **`{a, b = "prop b def"}`** —— **参数解构模式**；
> - 其中的 **`= "prop b def"`** —— **解构出来的 `b` 属性的默认值**（如果传入的对象里没有它，或它的值是 `undefined`）；
> - **`= {a: "param def a", b: "param def b"}`** —— **默认参数值**（如果这个参数没有传实参，或实参的值是 `undefined`）。

**两个调用的分析**：

| 调用 | 发生了什么 |
|---|---|
| `example()` | **没有为参数传任何东西** → 使用默认参数值 `{a: "param def a", b: "param def b"}`。它有 `b` 的值，所以解构出的 `b` 得到 `"param def b"` |
| `example({a: "ayy"})` | **传入了一个没有 `b` 的对象** → **默认参数值不适用**（我们有一个实参，且它的值不是 `undefined`），但 **`b` 的解构默认值适用**（因为对象没有 `b` 属性）→ `b` 得到 `"prop b def"` |

> [!info] ⚠ 原文不一致标注
> 图 7-3 对应的正文（第 215–216 页）在解释第二个调用时写的是 **'So b got the value "b def"'**，而代码中实际的默认值是 **`"prop b def"`**（同页"去糖"示例里也写作 `"b def"`）。**三者不一致，应为原文笔误**；按代码清单，正确值是 **`"prop b def"`**。

> [!question] ★ 深层洞察（作者的"想一想"）：默认函数参数**其实就是**默认解构值
> 如果参数列表就是隐式的解构模式（想想图 7-3……），那么：
> ```javascript
> function example({a, b = "b def"} = {a: "param def a", b: "param def b"}) { /* ... */ }
> // 用无参调用 example() 时，等价于这个解构：
> let [{a, b = "b def"} = {a: "param def a", b: "param def b"}] = [];
> console.log(a, b); // "param def a", "param def b"
> ```
> 作者的话：**这一个有点绕，如果你还没看出来也别担心！**

> [!warning] 在参数列表里用解构会让参数列表变成 **non-simple**
> 如第 3 章所学，**带 non-simple 参数列表的函数不能包含 `"use strict"` 指令**；**如果你想让它处于严格模式，它必须出现在一个已经处于严格模式的上下文中。**

### Destructuring in Loops（p216）

> [!note] JavaScript 里有些赋值看起来不太像赋值 —— 特别是 **`for-in` 与 `for-of`² 循环在每次迭代开始时给循环变量赋值**。你也可以在它们里面使用解构。
> - 在 `for-in` 里**用处不大**（`for-in` 提供的键**总是字符串**，而你很少想解构一个字符串 —— **虽然可以，因为字符串是可迭代的**）；
> - 但在 **`for-of`** 里**可能非常顺手**。

```javascript
const arr = [
    {name: "one", value: 1},
    {name: "two", value: 2},
    {name: "forty-two", value: 42}
];
for (const {name, value} of arr) {
    console.log("Name: " + name + ", value: " + value);
}
```

**遍历对象的"自己的"（非继承的）属性名与值 —— 三种写法演进**：

```javascript
// 1) for-in + hasOwnProperty
const obj = {a: 1, b: 2, c: 3};
for (const name in obj) {
    if (obj.hasOwnProperty(name)) {
        const value = obj[name];
        console.log(name + " = " + value);
    }
}

// 2) for-of + Object.entries（第 5 章）—— 去掉 hasOwnProperty 检查
const obj = {a: 1, b: 2, c: 3};
for (const entry of Object.entries(obj)) {
    console.log(entry[0] + " = " + entry[1]);
}

// 3) 加上可迭代解构 —— 名字有意义了
const obj = {a: 1, b: 2, c: 3};
for (const [name, value] of Object.entries(obj)) {
    console.log(name + " = " + value);
}
```

> 第 2 版里 `entry[0]` 和 `entry[1]` **不是很有意义的名字**；**用解构可以让这段代码清晰得多**。

> [!info] 脚注 2
> 还有 **`for-await-of`**，你会在第 9 章学到。

### Old Habits to New（p217）

> [!note] 作者的话：**这一节其实可以直接写成"在任何说得通的地方都用解构"。**但这里给出几个具体例子。

#### Use Destructuring When Getting Only Some Properties from an Object（p217）

```javascript
// Old habit
const person = getThePerson();
console.log("The person is " + person.firstName + " " + person.lastName);

// New habit
const {firstName, lastName} = getThePerson();
console.log("The person is " + firstName + " " + lastName);
```

> 适用场景：**你后面任何地方都不再需要这个对象本身时**。

#### Use Destructuring for Options Objects（p217）

- **Old habit**：为有很多选项的函数使用 options 对象。
- **New habit**：**考虑使用解构。**

**解构之前**（接受五个选项、其中第五个的默认值基于第一个的值）：

```javascript
function doSomethingNifty(options) {
    options = Object.assign({}, options, {
        // The default options
        one: 1,
        two: 2,
        three: 3,
        four: 4

    });
    if (options.five === undefined) {
        options.five = options.one * 5;
    }
    console.log("The 'five' option is: " + options.five);
    // ...
}
doSomethingNifty(); // The 'five' option is: 5
```

> [!warning] 这个老写法的问题
> - **默认值藏在函数代码内部** → **任何复杂的默认值都必须特殊处理**；
> - **每次使用一个选项都要在 options 对象上做一次属性访问**。

**解构之后**：

```javascript
function doSomethingNifty({
        one = 1,
        two = 2,
        three = 3,
        four = 4,
        five = one * 5
} = {}) {
    console.log("The 'five' option is: " + five);
    // ...
}
doSomethingNifty(); // The 'five' option is: 5
```

> [!note] 四个改进点
> 1. **把默认值定义为解构默认值**；
> 2. **在解构默认值里处理 `five` 的默认**（`five = one * 5` —— 引用更早定义的目标）；
> 3. **为参数默认值提供一个整体空对象**（`= {}`）；
> 4. **直接使用得到的绑定**（不再 `options.five`）。

---

## 第 8 章 Promises（p219）

> [!abstract] 本章主线
> 本章回答四件事：**为什么要有 Promise**（回调的 5 个痛点）→ **Promise 的基本语义**（三态、三种 settle 方式、三个注册方法）→ **怎么造 Promise**（`new Promise` / `Promise.resolve` / `Promise.reject` / 4 个组合器）→ **怎么别用错**（4 个模式 + 7 个反模式 + 子类化）。
> 一句话记忆：**Promise 自己不产生异步，它只是"观察已经存在的异步操作的结果"的统一接口。**
> 本章是第 9 章 `async/await` 的前置依赖——`async` 函数返回的就是 Promise，`await` 消费的就是 thenable。

> [!warning] 目录概览页码订正（本轮续写时核对原文 `<<<PAGE>>>` 标记发现）
> 本文开头「目录概览」表中 **第 8–19 章及附录的 `p` 值与实际语料页码不符**（第 1–7 章是对的）。正确值如下，复习查书请以**实际页码**为准：
>
> | 章 | 表中误值 | **实际 p** | 书内印刷页 |
> |---|---|---|---|
> | 8 Promises | p221 | **p219** | 181 |
> | 9 异步函数/迭代器/生成器 | p241 | **p259** | 221 |
> | 10 模板与字符串 | p263 | **p279** | 241 |
> | 11 数组与定型数组 | p293 | **p301** | 263 |
> | 12 Maps and Sets | p319 | **p331** | 293 |
> | 13 Modules | p365 | **p357** | 319 |
> | 14 Reflect 与 Proxy | p397 | **p403** | 365 |
> | 15 正则表达式更新 | p417 | **p435** | 397 |
> | 16 Shared Memory | p461 | **p455** | 417 |
> | 17 Miscellany | p493 | **p499** | 461 |
> | 18 即将到来的类特性 | p517 | **p531** | 493 |
> | 19 A Look Ahead | p539 | **p555** | 517 |
> | Appendix 特性索引 | p559 | **p577** | 539 |
>
> 换算关系：**书内印刷页码 = 语料 `p` 值 − 38**（第 7 章起稳定成立）。原文目录（p23–p32）里列出的正是印刷页码。

### What's in This Chapter（p219）

| 本章覆盖 | 说明 |
|---|---|
| Creating and using promises | 创建与使用（p220 起） |
| "Promises" and "thenables" | 两者的区别与互操作（p224） |
| Promise patterns | 4 个模式（p248） |
| Promise anti-patterns | 7 个反模式（p252） |
| 代码下载 | <https://thenewtoys.dev/bookcode> 或 <https://www.wiley.com/go/javascript-newtoys> |

> [!note] 作者先堵了一个流行误解
> "ES2018 有了 async 函数，Promise 就过时了"——**基本不对**。用 async 函数时你**换了一种方式**与 Promise 交互，但仍然在与 Promise 交互，仍然必须懂它的机制；而且**即使在 async 函数内部，也有直接使用 Promise 的场景**（典型：`Promise.all` 做并行）。

> [!info] 历史来源
> JS 的 Promise 是各种语言里 **promises / futures / deferreds** 模式的 JS 版本，**大量借鉴 Promises/A+ 规范**（<https://promisesaplus.com/>）。

### Why Promises?（p220）

**前提**：Promise **自己什么都不做**，它只是观察某个异步操作结果的方式。**Promise 不会让操作变成异步**——它只是给"已经异步的操作"提供观察完成的统一手段。

**裸回调的 5 个问题**（逐一对应 Promise 的解法）：

| # | 裸回调的问题 | Promise 的解法 |
|---|---|---|
| 1 | 组合多个异步操作（串行/并行）很快变成深度嵌套的 **callback hell** | `then` 返回新 promise → 链条扁平化 |
| 2 | **没有标准的报错方式**，每个函数/API 各自定义（Node 风格 `(err, result)`、DOM 风格 `onerror`…），跨库/跨项目组合困难 | 统一为 **rejection**（rejection reason） |
| 3 | 没有标准的成功/失败表示 → **无法用通用工具管理复杂度** | `Promise.all/race/allSettled/any` 等标准组合器 |
| 4 | **给已完成的操作再加回调没有标准**：有的永不调用、有的同步调用、有的异步调用；每次都要查文档，记错就产生隐蔽 bug | 规范保证：**handler 一定被调用；且一定是异步调用**（见 p239） |
| 5 | **加多个回调**：要么不可能，要么没有标准 | 同一个 promise 可以注册任意多个 handler |

### Promise Fundamentals（p220）

#### Overview（p220）

| 概念 | 说明 |
|---|---|
| **Pending** | 未 settled / 未完成 |
| **Fulfilled** | 已 settle 且带一个值，通常表示成功 |
| **Rejected** | 已 settle 且带一个 rejection reason，通常表示失败 |
| **fulfillment value** | 兑现值（通常简称 *value*） |
| **rejection reason** | 拒绝原因（简称 *reason*，也常叫 *error*） |

**状态机的硬性规则（必背）**：

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Fulfilled: resolve(非 thenable)
    Pending --> Rejected: reject(...)
    Pending --> ResolvedToThenable: resolve(thenable)
    ResolvedToThenable --> Fulfilled: 该 thenable 兑现
    ResolvedToThenable --> Rejected: 该 thenable 拒绝
```

1. Promise 起始为 **pending**，**只能被 settle 一次**。
2. settled 后**不能回到 pending**；fulfilled 不能变 rejected，反之亦然。**一旦 settled，状态永不改变。**
3. **resolve ≠ fulfill**：`resolve` 时如果传入**另一个 promise/thenable**，是"**resolve 到**"那个 promise —— 最终可能兑现也可能拒绝；传其他任何值才是"兑现"。所以把第一个参数叫 `fulfill` **不准确**。
4. **不能直接观察** promise 的状态与值/原因，只能通过注册 handler 拿到。

**三个注册 handler 的方法**：

| 方法 | 作用 | 版本 |
|---|---|---|
| `then` | 注册兑现 handler（单参数版）；双参数版还能注册拒绝 handler | ES2015 |
| `catch` | 注册拒绝 handler | ES2015 |
| `finally` | 注册"无论如何都会调用"的 handler | **ES2018** |

> [!note] 核心考点：`then/catch/finally` 都返回**新的 promise**
> 那个新 promise 与原 promise 相连：它兑现还是拒绝，取决于**原 promise 发生了什么** + **你的 handler 做了什么**。这一条贯穿全章。

> [!tip] 用 `Error` 作为 rejection reason（作者的风格约定，p221 inset）
> 本章所有例子都用 `Error` 实例做拒绝原因，理由是**reject 一个 promise 就像 `throw`**，带上 `Error` 的**栈信息**很有用。
> 但这只是风格与最佳实践：**你可以用任意值做 rejection reason**，就像 `throw` 可以抛任意值一样。

> [!info] 建议复习原书图表：第 226–228 页 - 图 8-1 ~ 图 8-8
> 八张图依次演示同一条三操作链 `firstOperation().then(...).then(...).then(...).catch(...)` 的 8 种走法（图 8-1 建链 → 8-2/8-3/8-4 逐步成功 → 8-5 第一步失败 → 8-6 第二步失败 → 8-7 第三步失败 → 8-8 最终 handler 抛错）。
> 核心结论：**链条任意一环 reject/throw，后面所有兑现 handler 全部被跳过，直接落到链尾的 catch** —— 所以 promise 链≈包住三个同步操作的 `try/catch`，错误逻辑与主逻辑彻底分离。

#### Example（p222）

清单 8-1 `simple-promise-example.js`（**一半概率兑现、一半概率拒绝**）：

```javascript
function example() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            try {
                const succeed = Math.random() < 0.5;
                if (succeed) {
                    console.log("resolving with 42 (will fulfill the promise)");
                    resolve(42);
                } else {
                    console.log("rejecting with new Error('failed')");
                    throw new Error("failed");
                }
            } catch (e) {
                reject(e);
            }
        }, 100);
    });
}

example()
.then(value => {  // fulfillment handler
    console.log("fulfilled with", value);
})
.catch(error => { // rejection handler
    console.error("rejected with", error);
})
.finally(() => {  // finally handler
    console.log("finally");
});
```

**一个 promise 例子的三要素**：

1. **创建** promise —— `example` 函数用 `new Promise` 创建并返回；
2. **resolve 或 reject** —— 由 `example` 的定时器回调完成；
3. **使用** promise —— 由调用 `example` 的代码完成。

> [!note] 术语：**executor function**（执行器函数）
> 传给 `Promise` 构造器的那个函数。构造器**同步调用**它，并传入两个函数 `resolve` / `reject`（约定名，你可以随便起名；有时见到 `fulfill`——如上所述**并不准确**）。

**三种结果对照**：

| 场景 | 调用顺序 |
|---|---|
| 原 promise 兑现 | fulfillment handler（带 value）→ finally handler（**不接任何值**） |
| 原 promise 拒绝 | rejection handler（带 reason）→ finally handler |
| 原 promise 兑现但 fulfillment handler 抛错 | rejection handler → finally handler |

> [!note] 记忆锚点：`then / catch / finally` ↔ `try / catch / finally`
> ```javascript
> try {
>     // do something
>     // fulfillment handler
> } catch (error) {
>     // rejection handler
> } finally {
>     // finally handler
> }
> ```
> 作者原话：这只是"**根本上**"的类比，`finally` 有细微差别（后面会讲），但**这样想是对的**。

#### Promises and "Thenables"（p224）

- JS 的 Promise **完全符合 Promises/A+ 规范**，并额外加了 `catch` / `finally`（A+ 规范**故意极简，只定义 `then`**，因为 `catch`/`finally` 都能用双参数 `then` 表达）。
- A+ 规范的两个定义（必背）：

| 术语 | 定义 |
|---|---|
| **promise** | 拥有 `then` 方法、且**行为符合 Promises/A+ 规范**的对象或函数 |
| **thenable** | **仅仅定义了 `then` 方法**的对象或函数 |

> [!warning] 所有 promise 都是 thenable，**反之不成立**
> 一个对象可以有 `then` 方法但干的事跟 Promise 完全无关 → 它是 thenable，**不是 promise**。

**为什么要区分？——互操作性**

- Promise 实现需要判断"拿到的是个普通值（可直接兑现）还是 thenable（要 resolve 到它）"，判断方法是**鸭子类型：是不是对象且有没有 `then` 方法**。
- 这个方案**不完美**（`then` 可能跟 Promise 毫无关系），但当年是最佳解：它让**同时存在的多个 Promise 库（jQuery.Deferred、Q、Bluebird…）无需各自改造就能互相操作**。
- 作者吐槽：如果能给所有库都加个标记，这**本来是 `[[Symbol]]` 的绝佳用例**（可惜做不到）。

### Using an Existing Promise（p224）

> [!tip] 本节定位
> 覆盖 `then / catch / finally` 的细节、链式调用、与回调的对比，以及 Promise 如何解决前面"为什么要 Promise"里列的 5 个问题。

#### The then Method（p225）

```javascript
p2 = p1.then(result => doSomethingWith(result.toUpperCase()));
```

- `p1` 被拒绝 → handler **不被调用**，`p2` **以 p1 的 rejection reason 被拒绝**。
- `p1` 被兑现 → handler 被调用；`p2` 的命运取决于 handler 做了什么：

| handler 里做什么 | `p2` 的结果 |
|---|---|
| **return 一个 thenable** | `p2` **resolve 到**该 thenable（随之兑现或拒绝） |
| **return 其他任何值** | `p2` 以该值**兑现** |
| **throw**（或直接调用的函数抛出） | `p2` 以抛出的东西**拒绝** |

> [!note] 三条规则与 executor 完全同构
> 在 `then` handler 里 `return` ≡ 调用 `resolve`；`throw` ≡ 调用 `reject`。
> **"能返回 thenable"是 Promise 的关键能力之一**——这就是链式调用的基础。

#### Chaining Promises（p225）

**三步串行链**（原书核心示例）：

```javascript
firstOperation()
.then(firstResult => secondOperation(firstResult)) // 或简写：.then(secondOperation)
.then(secondResult => thirdOperation(secondResult * 2))
.then(thirdResult => { /* Use `thirdResult` */ })
.catch(error => { console.error(error); });
```

**等价的同步写法**（对照记忆）：

```javascript
// The same logic with synchronous operations
try {
    const firstResult = firstOperation();
    const secondResult = secondOperation(firstResult);
    const thirdResult = thirdOperation(secondResult * 2);
    // Use `thirdResult` here
} catch (error) {
    console.error(error);
}
```

> [!info] 建议复习原书图表：第 226–228 页 - 图 8-1 ~ 图 8-8
> 核心结论：**只要链上任意一环失败或抛错，后续所有 fulfillment handler 都被跳过，直接触发链尾的 `catch`**；全部成功时 `catch` **完全不执行**。这就是 promise 链替代 callback hell 的机制。
> 配套可跑文件：`basic-promise-chain.js`（用 `Math.random` 让三个操作**各有 20% 概率失败**，最后一个 handler 也有 20% 概率抛错）。

> [!note] Handler 就是普通函数（p229 inset）
> `.then(firstResult => secondOperation(firstResult))` 在"只是把上一步的值传进去"时可以**直接写成 `.then(secondOperation)`**。
> 这样做**是安全的**：**promise handler 永远只收到恰好一个参数**（`then` 收到 value，`catch` 收到 reason），所以**不会出现 `a.map(parseInt)` 那种因为回调收到 3 个参数而翻车的问题**。

#### Comparison with Callbacks（p229）

假定回调约定为 **Node 风格**：成功 `callback(null, result)`，失败 `callback(error)`。同样三步逻辑：

```javascript
firstOperation((error, firstResult) => {
    if (error) {
        console.error(error);
        // (Perhaps you'd use `return;` here to avoid the `else`)
    } else {
        secondOperation(firstResult, (error, secondResult) => {
            if (error) {
                console.error(error);
                // Perhaps: `return;`
            } else {
                thirdOperation(secondResult * 2, (error, thirdResult) => {
                    if (error) {
                        console.error(error);
                        // Perhaps: `return;`
                    } else {
                        try {
                            /* Use `thirdResult` */
                        } catch (error) {
                            console.error(error);
                        }
                    }
                });
            }
        });
    }
});
```

| 对比项 | 裸回调 | Promise 链 |
|---|---|---|
| 嵌套深度 | 每步套在上一步回调里 → **callback hell**（有人被迫用 2 字符缩进防止代码跑出屏幕右侧） | **扁平** |
| 错误检查 | 每层手写 `if (error)`，且**严格说还得在 `secondOperation`/`thirdOperation` 外面各包一层 try/catch** | 一个 `.catch` 兜住全部 |
| 可读性 | 主逻辑与错误逻辑交织 | 主逻辑与错误逻辑**分离** |

> [!info] 可跑文件
> 回调版：`basic-callback-chain.js`；Promise 版：`basic-promise-chain.js`。

#### The catch Method（p230）

```javascript
p2 = p1.catch(error => doSomethingWith(error))
```

- `p1` 兑现 → handler **不调用**，`p2` **以 p1 的兑现值兑现**。
- `p1` 拒绝 → handler 调用；`p2` 的命运与 `then` 的 handler **完全相同**（return thenable → resolve 到它；return 其他 → 兑现；throw → 拒绝）。

> [!warning] 易错点：`catch` 里返回非 thenable **会把拒绝"吃掉"变成兑现**
> 这和 `try/catch` 一样：**除非在 catch 块里 re-throw，否则 catch 会阻止错误继续传播**。
>
> ```javascript
> someOperation()
>     .catch(error => {
>         reportError(error);
>     })
>     .then(result => {
>         console.log(result.someProperty);
>     });
> ```
> 若 `someOperation` 失败：`reportError` 被调用（这部分是对的），但随后会报
> `Uncaught (in promise) TypeError: Cannot read property 'someProperty' of undefined`
> 原因链：catch handler **没有 return** ≡ `return undefined` → catch 返回的 promise **以 `undefined` 兑现** → 后面的 `then` 被调用并拿到 `undefined` → 访问 `someProperty` 抛新错 → **该新错无人处理 → unhandled rejection**。
>
> 逻辑上等价于：
> ```javascript
> let result;
> try {
>     result = someOperation();
> } catch (error) {
>     reportError(error);
>     result = undefined;
> }
> console.log(result.someProperty);
> ```
> 当然，**如果你就是故意要在中间 catch 并提供兜底值让链条继续，那完全没问题**——关键是要**有意为之**。

> [!info] 引擎如何判定 unhandled rejection（p232 inset）
> 判定相当复杂，因为**拒绝 handler 可能在 promise 已经拒绝之后才被挂上**。典型：API 函数可能**同步拒绝**（参数不合法）也可能**异步拒绝**（异步过程失败）；同步拒绝时 promise 在你 `catch` 之前就已经 rejected，但引擎**不应该**抱怨。
> 所以不是简单的"拒绝时有没有 handler"，现代引擎用了相当精细的机制，**但仍可能有误报/漏报（false positive / false negative）**。

#### The finally Method（p232）

`finally` ≈ `finally` 块：无论兑现还是拒绝，**handler 一定被调用**；同样返回新 promise。但与 `then`/`catch` 不同，**它能对流经它的结果施加的影响是受限的**。

```javascript
function doStuff() {
    spinner.start();
    return getSomething()
        .then(result => render(result.stuff))
        .finally(() => spinner.stop());
}
```

> [!note] 这个例子的两个设计点
> 1. `doStuff` **不处理错误**，而是**返回链上最后一个 promise** —— 让**调用方**知道成败，把错误处理放到最高层（入口/事件处理器）。
> 2. 用 `finally` 保证**出错时也一定关掉 spinner**，同时把错误处理权交给调用方。

**`finally` handler 能做什么 / 不能做什么**：

| 行为 | 结果 |
|---|---|
| 返回**非 thenable**（哪怕是另一个值） | **完全被忽略**，不能改变兑现值 |
| 返回**已兑现的 thenable** | 值仍被忽略，但**链条会等它 settle** 才继续（可以**延迟**兑现） |
| 返回**被拒绝的 thenable** | **取代**原结果 → 变成拒绝 |
| `throw` / 调用的函数抛出 | **取代**原结果 → 变成拒绝 |

> [!note] 一句话记忆
> `finally` handler **像一个不能写 `return` 语句的 finally 块**：它不能改兑现值，但可以**把兑现变成拒绝**、**把拒绝原因换成别的**、**延迟兑现**。

**清单 8-2 `finally-returning-value.js` —— 返回值被忽略**：

```javascript
// Function returning promise that gets fulfilled after the given
// delay with the given value
function returnWithDelay(value, delay = 10) {
    return new Promise(resolve => setTimeout(resolve, delay, value));
}

// The function doing the work
function doSomething() {
    return returnWithDelay("original value")
        .finally(() => {
            return "value from finally";
        });
}

doSomething()
    .then(value => {
        console.log("value = " + value); // "value = original value"
    });
```

**为什么要禁止 `finally` 改兑现值？两条理由（p234）**：

1. **用例决定**：`finally` 的主要用途就是"收尾清理但不影响结果"。
2. **机制做不到区分**：promise 机制**分不清**这三种函数——
   ```javascript
   function a() {
   }
   function b() {
       return;
   }
   function c() {
       return undefined;
   }
   console.log(a()); // undefined
   console.log(b()); // undefined
   console.log(c()); // undefined
   ```
   三者的调用结果**都是 `undefined`**。而在 `try/catch/finally` 里，引擎**能分清**"执行流自然落到块尾"和"显式 `return`"。既然分不清、而主要用途又是"只清理不改结果"，那就**一律忽略返回值**。

**清单 8-3 `finally-returning-promise.js` —— 延迟但不改值（约 1110ms，不是 100ms）**：

```javascript
function returnWithDelay(value, delay = 100) {
    return new Promise(resolve => setTimeout(resolve, delay, value));
}

function doSomething() {
    return returnWithDelay("original value")
        .finally(() => {
            return returnWithDelay("unused value from finally", 1000);
        })
}

console.time("example");
doSomething()
    .then(value => {
        console.log("value = " + value); // "value = original value"
        console.timeEnd("example");      // example: 1100ms (or similar)
    });
```

**清单 8-4 `finally-causing-rejection.js` —— finally 里返回被拒绝的 promise → 覆盖原结果**：

```javascript
function returnWithDelay(value, delay = 100) {
    return new Promise(resolve => setTimeout(resolve, delay, value));
}

function rejectWithDelay(error, delay = 100) {
    return new Promise((resolve, reject) => setTimeout(reject, delay, error));
}

console.time("example");
returnWithDelay("original value")
    .finally(() => {
        return rejectWithDelay(new Error("error from finally"), 1000);
    })
    .then(value => {
        // Not called
        console.log("value = " + value);
    })
    .catch(error => {
        console.error("error = ", error);   // "error =  Error: error from finally"
    })
    .finally(() => {
        console.timeEnd("example");         // example: 1100ms (or similar)
    });
```

#### throw in then, catch, and finally Handlers（p236）

**真实场景：`fetch` 的经典坑**

`fetch(url)` 返回的 promise **只在网络错误时拒绝**；**404 / 500 等 HTTP 错误算"网络操作成功了"，所以是兑现**（fulfillment value 是带该状态码的 `Response`）。

```javascript
// WRONG
fetch("/some/url")
    .then(response => response.json())
    .then(data => {
        // Do something with the data...
    })
    .catch(error => {
        // Do something with the error
    });
```

**正确做法：在第一个 then 里检查并 throw**（> [!warning] 原文此处示例代码有一个笔误：`});` 后面多了一个 `;`，会导致链条断掉——实际使用请去掉分号。下面按原样保留原文）

```javascript
fetch("/some/url")
    .then(response => {
        if (!response.ok) {
            throw new Error("HTTP error " + response.status);
        }
        return response.json();
    });
    .then(data => {
        // Do something with the data...
    })
    .catch(error => {
        // Do something with the error
    });
```

> [!note] `response.ok`
> 便捷属性：HTTP 状态码是**成功码**时为 `true`，否则 `false`。
> 作者的经验值：**99.99% 的情况下你不关心"为什么没拿到数据"（网络错误还是 HTTP 错误），只关心"没拿到"** —— 所以直接 throw 转换最省事。

**清单 8-5 `fetch-converting-http-errors.js` —— 封装成工具 + 自定义 Error 子类**（因为错误处理方可能需要访问 response，而 `Error.message` 只是字符串）：

```javascript
class FetchError extends Error {
    constructor(response, message = "HTTP error " + response.status) {
        super(message);
        this.response = response;
    }
}
const myFetch = (...args) => {
    return fetch(...args).then(response => {
        if (!response.ok) {
            throw new FetchError(response);
        }
        return response;
    });
};
```

之后就可以"显而易见地"写：

```javascript
myFetch("/some/url")
    .then(response => response.json())
    .then(data => {
        // Do something with the data...
    })
    .catch(error => {
        // Do something with the error
    });
```

#### The then Method with Two Arguments（p237）

```javascript
doSomething()
    .then(
        /*f1*/ value => {
            // Do something with `value`
        },
        /*f2*/ error => {
            // Do something with `error`
        }
    );
```

> [!warning] 核心区别（必考）：`p.then(f1, f2)` ≠ `p.then(f1).catch(f2)`
> | 写法 | `f2` 何时被调用 |
> |---|---|
> | `p.then(f1, f2)` | **仅当 `p` 拒绝时**；**f1 抛错或返回被拒绝的 promise 时 f2 不会执行** |
> | `p.then(f1).catch(f2)` | **`p` 拒绝时**，或 **`f1` 抛错 / 返回被拒绝的 promise 时** |
>
> 原因：双参数版把**两个 handler 都挂在你调用它的那个 promise 上**；`.then(f1).catch(f2)` 把拒绝 handler 挂在 **`then` 返回的新 promise** 上。

**什么时候该用双参数版**：只想处理**原 promise** 的错误、不想处理 fulfillment handler 的错误。例：请求失败时用默认值顶上，但**解析 JSON 出错则不管**：

```javascript
myFetch("/get-message")
    .then(
        response => response.json(),
        error => ({message: "default data"})
    )
    .then(data => {
        doSomethingWith(data.message);
    })
    .catch(error => {
        // Handle overall error
    });
```

单参数版的"绕路写法"（作者明确说 **Not best practice**，且原文示例代码**少一个 `}`**）：

```javascript
// Awkward version avoiding using the two-argument `then`
// Not best practice
myFetch("/get-message")
    .catch(() => {
        return {json() { return {message: "default data"}; };
    })
    .then(response => response.json())
    .then(data => {
        doSomethingWith(data.message);
    })
    .catch(error => {
        // Handle overall error
    });
```

> [!note] `then` 的两个参数都是可选的；`catch` 和 `finally` 只是 `then` 的包装（p238 inset）
> ```javascript
> catch(onRejected) {
>     return this.then(undefined, onRejected);
> }
> ```
> - 想只挂拒绝 handler：`.then(undefined, rejectionHandler)` —— 但这**就是 `catch` 的用途**。
> - `finally` **也是** `then` 的包装，只不过它传给 `then` 的两个 handler 里有额外逻辑（不像 `catch` 那样原样透传你的 handler）。
> - **`catch` 和 `finally` 是字面上（literally，不只是概念上）用 `then` 实现的**——这一点在后面「Promise 子类」一节会再次用到。

#### Adding Handlers to Already Settled Promises（p239）

这一节正面回应"Why Promises?"里的**第 4、5 个问题**（给已完成操作加回调、加多个回调）。Promise 提供标准语义并**保证两件事**：

1. **handler 一定会被调用**（只要类型匹配：兑现 handler 对兑现，拒绝 handler 对拒绝）；
2. **调用一定是异步的**。

```javascript
console.log("before");
thePromise.then(() => {
    console.log("within");
});
console.log("after");
```

规范保证输出顺序恒为：`"before"` → `"after"` → （稍后）`"within"`。

- 若 promise **稍后**才兑现：handler 的调用被**安排在稍后**。
- 若 promise **已经**兑现：handler 在 `then` 调用期间被**排入队列（但不执行）**。

可跑文件：`then-on-fulfilled-promise.js`。

> [!note] 反直觉结论
> **"确保 handler 永远异步调用（哪怕 promise 早已 settled）"，是 Promise 自身唯一一处"把不异步的东西变成异步"的地方。**

> [!info] 深入：Script Jobs 与 Promise Jobs（p240 inset，必背）
> 每个 JS 线程跑一个**服务 job 队列的循环**。一个 job = 一段从头跑到尾、中间不插入任何其他工作的工作单元。标准有**两个 job 队列**：
>
> | 规范名 | HTML 规范名 | 例子 |
> |---|---|---|
> | **script jobs** | **tasks**（宏任务 macrotasks） | 脚本求值、模块求值（第 13 章）、DOM 事件回调、定时器回调 |
> | **promise jobs** | **microtasks**（微任务） | **promise reactions**（调用兑现/拒绝 handler） |
>
> **调度规则**：一次 promise reaction 的调用 = 往 promise job 队列里加一个 job。**所有 promise job 都在当前 script job 结束时执行完毕，才会跑下一个 script job**——哪怕那个 script job 早就排在队列里了。**promise job 自己新加的 promise job 也算在内**（在同一轮里继续执行）。概念伪代码：
>
> ```javascript
> // Just conceptual, not literal!
> while (running) {
>     if (scriptJobs.isEmpty()) {
>         sleepUntilScriptJobIsAdded();
>     }
>     assert(promiseJobs.isEmpty());
>     const scriptJob = scriptJobs.pop();
>     scriptJob.run(); // May add jobs to promiseJobs and/or scriptJobs
>     while (!promiseJobs.isEmpty()) {
>         const promiseJob = promiseJobs.pop();
>          promiseJob.run(); // May add jobs to promiseJobs and/or scriptJobs
>     }
> }
> ```
>
> **结论：promise reactions 的优先级高于其他 job。**
> 宿主环境可能有别的 job 类型（例：**Node.js 的 `setImmediate`**，其调度方式既不同于 script job 也不同于 promise job）。

### Creating Promises（p240）

**创建 promise 的途径（按使用频率排序）**：

1. 对已有 promise 调用 `then` / `catch` / `finally`（**最主要的方式**）；
2. 调用返回 promise 的 API；
3. 用工具函数把回调式 API 转成 promise（本质是 1 的特例）；
4. `Promise.resolve` / `Promise.reject` 等静态方法；
5. `new Promise`（**很少需要**）。

#### The Promise Constructor（p241）

> [!warning] 常见误解
> **`new Promise` 不会把同步操作变成异步操作。** Promise 不产生异步，只是**为已经异步的东西提供一致的结果报告方式**。

**为什么很少需要 `new Promise`**？因为大多数时候你已经有 promise 或 thenable 了 —— 有 promise 就用 `then` 链上去，是 thenable 就 `Promise.resolve` 转换。**只有真正需要"从零造一个 promise"时才用**（典型：你在写那个把回调 API 转成 promise 的工具函数）。

**场景**：有个回调式 API（选项对象里带 `onSuccess` / `onError` 两个回调）：

```javascript
const noop = () => {}; // A function that does nothing
/* Does something.
 * @param   data        The data to do something with
 * @param   time        The time to take
 * @param   onSuccess   Callback for success, called with two arguments:
 *                      the result, and a status code
 * @param   onError     Callback for failure, called with one argument
 *                      (an error message as a string).
 */
function doSomething({ data, time = 10, onSuccess = noop, onError = noop} = {}) {
    // ...
}
```

**清单 8-6 `mock-api-function-wrapper.js` —— 包装成 promise 版本**：

```javascript
function promiseSomething(options = {}) {
    return new Promise((resolve, reject) => {
        doSomething({
            ...options,
            // Since `doSomething` calls `onSuccess` with two
            // arguments, we need to wrap them up in an object
            // to pass to `resolve`
            onSuccess(result, status) {
                resolve({result, status});
            },
            // `doSomething` calls `onError` with a string error,
            // wrap it in an Error instance
            onError(message) {
                reject(new Error(message));
            }
        });
    });
}
```

使用（配合**参数解构**，第 7 章）：

```javascript
promiseSomething({data: "example"})
    .then(({result, status}) => {
        console.log("Got:", result, status);
    })
    .catch(error => {
        console.error(error);
    });
```

> [!note] executor 的三条要点
> 1. 用 **属性展开**（第 5 章）复制传入的 options，再加自己的 `onSuccess`/`onError`；
> 2. `onSuccess` 收到两个参数 → 打包成 `{result, status}` 再 `resolve`；
> 3. `onError` 收到字符串 → 包成 `Error` 实例再 `reject`。
>
> **注意 executor 是同步调用的**：`promiseSomething` 返回 promise 之前，executor 里的代码就已经跑完了。

**`resolve` / `reject` 的完整规则表（p242，必背）**：

| 规则 | 说明 |
|---|---|
| 参数名随意 | `resolve`/`reject` 只是约定名；也常见 `fulfill`（不准确，见上文） |
| 只有拿到这两个函数才能 settle promise | 它们**不是** promise 对象上的方法 → **你可以把 promise 交给别的代码，对方只能消费、无法 settle** |
| 各接受**一个**参数 | 传 0 个 → 用 `undefined`；传多个 → **只用第一个，其余忽略** |
| 第一次调用之后**再调用无效** | **不报错，但完全被忽略**（promise 一旦 resolved/rejected 就"刻在石头上了"） |
| `resolve(thenable)` | resolve **到**该 thenable（可能要等它 settle） |
| `resolve(非 thenable)` | 以该值**兑现** |
| `reject(x)` | **永远立即拒绝**，用 `x` 作 reason |

> [!warning] `resolve` 与 `reject` 的关键不对称
> **`reject` 遇到 thenable 不会特殊处理**：它不会"resolve 到那个 thenable"，而是**把那个 thenable 本身当作拒绝原因**，而且**不等它 settle**。
>
> ```javascript
> new Promise((resolve, reject) => {
>     const willReject = new Promise((resolve2, reject2) => {
>         setTimeout(() => {
>             reject2(new Error("rejected"));
>         }, 100);
>     });
>     reject(willReject);
> })
> .catch(error => {
>     console.error(error);
> });
> ```
> 上面代码**立即**把 `willReject` 这个 promise 交给 catch handler；**100ms 后** `willReject` 自己拒绝，因为没人处理它 → **产生一个 unhandled rejection 错误**。

#### Promise.resolve（p243）

```javascript
Promise.resolve(x)  // 等价于（但 x 只求值一次）：
x instanceof Promise ? x : new Promise(resolve => resolve(x))
```

| 传入 | 行为 |
|---|---|
| `Promise` **实例** | **直接原样返回**这个参数（注意：不是 thenable 就行，**必须是 Promise 实例**） |
| 其他 thenable | 新建 promise 并 **resolve 到**该 thenable |
| 非 thenable | 新建 promise 并**兑现**为该值 |

**典型用途 1：把 thenable 转成原生 promise**；**用途 2：把"可能是 promise / thenable / 普通值"的东西统一成 promise**：

```javascript
x = Promise.resolve(x);
```

**示例：万能日志函数**

```javascript
function pLog(x) {
    Promise.resolve(x)
    .then(value => {
        console.log(value);
    })
    .catch(error => {
        console.error(error);
    });
}
```

| 调用 | 输出 |
|---|---|
| `pLog(42);` | `42`（**经过一个 "tick"，因为保证异步**） |
| `pLog(new Promise(resolve => setTimeout(resolve, 1000, 42)));` | `42`（约 1000ms 后） |
| `pLog(new Promise((resolve, reject) => { setTimeout(reject, 1000, new Error("failed"));` | `error: failed`（约 1000ms 后）<br>> [!warning] 原文此处代码**缺一个右括号 `)`**，`setTimeout(...)` 后面应有 `});`，实跑需补上 |

**用途 3：给串行 promise 链"起头"**（见后面「Promises in Series」）。

#### Promise.reject（p244）

```javascript
Promise.reject(x)  // 等价于：
new Promise((resolve, reject) => reject(x))
```

**常见用途：在 `then` handler 里把"兑现"转成"拒绝"**。两种风格：

```javascript
// 风格 A：return 一个被拒绝的 promise
.then(value => {
    if (value == null) {
        return Promise.reject(new Error());
    }
    return value;
}

// 风格 B：直接 throw
.then(value => {
    if (value == null) {
        throw new Error();
    }
    return value;
}
```

> [!note] 为什么有人偏好 `Promise.reject`
> 效果完全一样，但**简洁箭头函数体是单个表达式，而 `throw` 是语句** —— 所以可以用一行：
> ```javascript
> .then(value => value == null ? Promise.reject(new Error()) : value);
> ```
> （**throw expressions** 是活跃提案 <https://github.com/tc39/proposal-throw-expressions>，若落地则也可以一行 throw。）

#### Other Promise Utility Methods（p245）

> [!tip] 四个组合器对比（必背）
>
> | 方法 | 成功条件 | 兑现值 | 拒绝时机 / 拒绝值 | 版本 |
> |---|---|---|---|---|
> | `Promise.all` | **全部** thenable 兑现 | 兑现值**数组**（顺序与输入一致） | **第一个**拒绝发生时就拒绝，用它的 reason | ES2015 |
> | `Promise.race` | **第一个** settle 者兑现 | 胜者的兑现值 | 第一个 settle 者拒绝就用它的 reason | ES2015 |
> | `Promise.allSettled` | **永不因拒绝而拒绝**（等全部 settle） | 结果对象**数组**（`{status, value\|reason}`） | 不适用 | **ES2020** |
> | `Promise.any` | **任意一个**兑现 | 第一个兑现的兑现值 | **全部拒绝**才拒绝，用 `[[AggregateError]]`（`errors` 数组） | **写作时 Stage 3 → 现为 ES2021** |
>
> 共同点：都接受 **iterable**；都把输入值先过一遍 **`Promise.resolve`**，所以**非 thenable 值直接透传**。

##### Promise.all（p245）

**丑陋的手写版本**（说明为什么需要 `Promise.all`）：

```javascript
let p1 = firstOperation();
let p2 = secondOperation();
let p3 = thirdOperation();
p1.then(firstResult => {
    return p2.then(secondResult => {
        return p3.then(thirdResult => {
            // Use `firstResult`, `secondResult`, and `thirdResult` here
        });
    });
})
.catch(error) {          // 原文笔误：应为 .catch(error => {
    // Handle error
});
```

**`Promise.all` 版本（并行 + 结果保序）**：

```javascript
Promise.all([firstOperation(), secondOperation(), thirdOperation()])
    .then(([firstResult, secondResult, thirdResult]) => {
        // Use `firstResult`, `secondResult`, and `thirdResult` here
    })
    .catch(error => {
        // Handle error
    });
```

| 要点 | 说明 |
|---|---|
| **顺序保证** | 兑现值数组的顺序**与输入的 iterable 一致**，与谁先完成**无关** |
| **空 iterable** | 立即以**空数组**兑现 |
| **拒绝** | 第一个拒绝者一拒绝就整体拒绝，**不等其他 settle**，也**拿不到之前已完成的兑现值** |
| **副作用** | 但它会**静默"处理"后续到来的拒绝**，使它们不触发 unhandled rejection |
| **非 thenable 透传** | 因为内部对每个值都过 `Promise.resolve` |
| **解构** | 输入条目数**固定已知**时，用数组解构（第 7 章）提升可读性；**动态长度时不要用** |

```javascript
Promise.all([firstOperation(), secondOperation(), 42])
    .then(([a, b, c]) => {
        // `c` will be 42 in this example
    })
    .catch(error => { /* Handle error */ });

Promise.all([firstOperation(), 42, secondOperation()])
    .then(([a, b, c]) => {
        // `b` will be 42 in this example —— 值不必在末尾
    })
    .catch(error => { /* Handle error */ });
```

> [!info] 建议复习原书图表：第 246 页 - 图 8-9
> 输入 `["one", thenableA, thenableB, "two"]` → 兑现数组 `["one", A 的兑现值, B 的兑现值, "two"]`。
> 核心结论：**非 thenable 值原样留在自己的位置上，thenable 位置被替换为其兑现值——顺序恒等于输入顺序**，这是 `Promise.all` 能安全用于"并行取数再按位消费"的根本原因。

##### Promise.race（p247）

- 接受 iterable，**第一个 settle 的 thenable 获胜**：它兑现就整体兑现（用其兑现值），它拒绝就整体拒绝（用其 reason）。
- 同样把输入过 `Promise.resolve`，所以**非 thenable 也参与**（会立即被视为已 settle）。

**典型用例：给没有超时机制的 fetch 加超时**

```javascript
// (Assume timeoutAfter returns a promise that gets rejected with a
// timeout error after the given number of milliseconds)
Promise.race([fetchSomething(), timeoutAfter(1000)])
    .then(data => {
        // Do something with the data
    })
    .catch(error => {
        // Handle the error or timeout
    });
```

> [!warning] 超时"赢"了并不等于取消了 fetch
> fetch 操作**仍在继续**，只是它后来的结果被忽略了。如果底层机制**支持超时或取消，优先用它**。

##### Promise.allSettled（p247）

- 等**全部** settle（无论兑现还是拒绝），返回**结果对象数组**，顺序与输入一致。

| 结果对象 | 含义 |
|---|---|
| `{status: "fulfilled", value: <兑现值>}` | 兑现 |
| `{status: "rejected", reason: <拒绝原因>}` | 拒绝 |

```javascript
Promise.allSettled([Promise.resolve("v"), Promise.reject(new Error("e"))])
.then(results => {
    console.log(results);
});
// Outputs something similar to:
// [
//     {status: "fulfilled", value: "v"},
//     {status: "rejected", reason: Error("e")}
// ]
```

> [!warning] 易错点：拼写
> 判断 `status` 时，**`"fulfilled"` 只有一个 `l` 在 "fil" 之后**——**很容易手滑写成 `"fullfilled"`**（作者原话特别提醒）。

##### Promise.any（p248）

- **写作时 Stage 3**（提案 <https://github.com/tc39/proposal-promise-any>；**现已进入 ES2021**）。
- **是 `Promise.all` 的反面**：`all` 定义成功为"全部兑现"，`any` 定义成功为"**任意一个兑现**"。
- 兑现值 = **第一个兑现的** thenable 的兑现值。
- **全部拒绝**时才拒绝，拒绝值 = 一个 `[[AggregateError]]`，其 **`errors` 属性是拒绝原因数组**（**顺序恒与输入 iterable 一致**）。

### Promise Patterns（p248）

#### Handle Errors or Return the Promise（p248）

> [!note] Promise 的第一定律（作者原话：违反它是使用 promise 时**最大的程序正确性来源**）
> **要么处理错误，要么把 promise 链传播给调用方**（例如返回 `then`/`catch`/`finally` 的最新结果）。

```javascript
// 错：rejection 无人处理
function showUpdatedScore(id) {
    myFetch("getscore?id=" + id).then(displayScore);
}

// 对：返回链尾的 promise
function showUpdatedScore(id) {
    return myFetch("getscore?id=" + id).then(displayScore);
}
```

| 环境 | 未处理拒绝的后果 |
|---|---|
| 浏览器 | 控制台报告 |
| Node.js | 控制台报告，**并可能直接终止整个程序** |

> [!warning] 原文笔误两处（第 248–249 页示例）
> 1. `showUpdatedScore(scoreId, nameId).catch(reportError)` —— `showUpdatedScore` **只接受 1 个参数** `id`，示例却传了两个；
> 2. `const {scoreId, nameId} = this.dataset;` 位于**箭头函数**内，箭头函数没有自己的 `this`，此处的 `this` 并非按钮元素。
> 复习时按"**返回 promise 让顶层 catch**"这个要点记即可，不要照抄这两行。

**正确示范**（顶层必须做最后的拒绝处理，因为它无处可传）：

```javascript
function showUpdates(scoreId, nameId) {
    return Promise.all([showUpdatedScore(scoreId), showUpdatedName(nameId)]);
}
// 顶层：
button.addEventListener("click", () => {
    const {scoreId, nameId} = this.dataset;
    showUpdatedScore(scoreId, nameId).catch(reportError);
}
```

> [!note] 与同步异常的对比
> 同步异常的**传播是内建在机制里的**（沿调用栈冒泡）；promise 的拒绝**不会自动传播**，你必须**返回链上最后一个 promise**。
> **好消息**：第 9 章的 `async` 函数会让这件事**重新变成自动的**。

#### Promises in Series（p249）

**场景**：一串操作必须**一个接一个**执行（或把每个结果喂给下一个）——例如 web 服务器的 **middleware 链**、一串图像滤镜。

**先复习 `reduce`**（带 seed 值）：

```javascript
console.log(["a", "b", "c"].reduce((acc, entry) => acc + " " + entry, "String:"));
console.log(value); // "String: a b c"
```

调用序列：`("String:", "a")` → `("String: a", "b")` → `("String: a b", "c")` → 返回 `"String: a b c"`。
等价于 `callback(callback(callback("String:", "a"), "b"), "c")`，但**能处理任意长度**。

**写法 1：`reduce` 版**

```javascript
function handleTransforms(value, transforms) {
    return transforms.reduce(
        (p, transform) => p.then(v => transform(v)), // The callback
        Promise.resolve(value)                       // The seed value
    );
}
```

**写法 2：`for-of` 版（更易读）**

```javascript
function handleTransforms(value, transforms) {
    let chain = Promise.resolve(value);
    for (const transform of transforms) {
        chain = chain.then(v => transform(v));
    }
    return chain;
}
```

> [!note] 两处的箭头都可以去掉
> `.then(v => transform(v))` 可直接写 `.then(transform)`（handler 只收到一个参数，安全）。

**执行时序**：`handleTransforms` **先建完链再返回**，此时**一个回调都还没跑**（因为对 `Promise.resolve` 的 promise 调 `then` 保证异步）。随后：

1. 几乎立刻跑第一个回调 → 把初始值传入 `a`，`a` 返回值或 promise → 解决第一个 `then` 的 promise；
2. 该兑现触发第二个 `then` 的回调 → 把 `a` 的返回值传入 `b` → 解决第二个 `then` 的 promise；
3. 第三个同理。
   调用方拿到最后的 promise：要么以 `c` 的最终值兑现，要么以 `a`/`b`/`c` 中某个提供的 reason 拒绝。

**第 9 章预览（async 版，最清晰）**：

```javascript
// `async` functions are covered in Chapter 9
async function handleTransforms(value, transforms) {
    let result = value;
    for (const transform of transforms) {
        result = await transform(result);
    }
    return result;
}
```

#### Promises in Parallel（p251）

**模式**：逐个启动 → 收集 promise 到数组 → `Promise.all` 等待全部完成。

```javascript
Promise.all(arrayOfURLs.map(
    url => myFetch(url).then(response => response.json())
))
.then(results => {
    // Use the array of results
    console.log(results);
})
.catch(error => {
    // Handle the error
    console.error(error);
});
```

**async 版预览（第 9 章）**——注意**并行时你仍然需要 `Promise.all`**：

```javascript
// this code must be in an `async` function (Chapter 9)
try {
    const results = await Promise.all(arrayOfURLs.map(
        url => myFetch(url).then(response => response.json())
    ));
    // Use the array of results
    console.log(results);
} catch (error) {
    // Handle/report the error
    console.error(error);
}
```

> [!warning] 易错点
> `async/await` **不会**自动把 `map` 里的操作变成并行；**不套 `Promise.all` 的 `await` 循环是串行**。并行必须显式用 `Promise.all`。

### Promise Anti-Patterns（p252）

> [!abstract] 7 个反模式速查
>
> | # | 反模式 | 一句话纠错 |
> |---|---|---|
> | 1 | Unnecessary `new Promise` | `then`/`catch` 已经返回 promise，别再包一层 |
> | 2 | Not Handling Errors (or Not Properly) | 拒绝不会自动传播 → 必须处理或返回链 |
> | 3 | Letting Errors Go Unnoticed When Converting a Callback API | callback 内部抛错会**永远留 promise 未 settle** |
> | 4 | Implicitly Converting Rejection to Fulfillment | 中途 `catch` 会**把拒绝变成兑现** |
> | 5 | Trying to Use Results Outside the Chain | 异步结果**不可能**在链外同步拿到 |
> | 6 | Using Do-Nothing Handlers | `.then(v => v)` 和 `.catch(e => { throw e; })` 都是废话 |
> | 7 | Branching the Chain Incorrectly | `p.then(...); p.catch(...)` 处理不到 then 里的错 |

#### Unnecessary new Promise(/*...*/)（p252）

```javascript
// INCORRECT
function getData(id) {
    return new Promise((resolve, reject) => {
        myFetch("/url/for/data?id=" + id)
            .then(response => response.json())
            .then(data => resolve(data))
            .catch(error => reject(error));
    });
}
```

```javascript
// CORRECT —— then/catch 已经返回 promise，直接返回即可
function getData(id) {
    return myFetch("/url/for/data?id=" + id)
            .then(response => response.json());
}
```

#### Not Handling Errors (or Not Properly)（p252）

- 不处理错误并非 promise 独有的问题，但**同步异常会自动沿调用栈冒泡**，而 **promise 拒绝不会** → **错误被隐藏**。
- （在 JS 环境开始报告 unhandled rejection 之前，这类错误是真的彻底看不见。）

#### Letting Errors Go Unnoticed When Converting a Callback API（p252）

```javascript
// INCORRECT
function getAllRows(query) {
    return new Promise((resolve, reject) => {
        query.execute((err, resultSet) => {
            if (err) {
                reject(err); // or `reject(new Error(err))` or similar
            } else {
                const results = [];
                while (resultSet.next()) {
                    data.push(resultSet.getRow());
                }
                resolve(results);
            }
        });
    });
}
```

> [!warning] 危险点
> 如果 **`resultSet.next()` 抛错**（例如底层数据库连接断了）：回调被终止 → **`resolve` 和 `reject` 都没被调用** → **promise 永远停在 pending，静默失败**。
> （> [!note] 原文此处另有笔误：声明的是 `const results = []`，循环里却 `data.push(...)`，变量名不一致。）

**修正版：把 callback 里的错误也转成拒绝**

```javascript
function getAllRows(query) {
    return new Promise((resolve, reject) => {
        query.execute((err, resultSet) => {
            try {
                if (err) {
                    throw err; // or `throw new Error(err)` or similar
                }
                const results = [];
                while (resultSet.next()) {
                    data.push(resultSet.getRow());
                }
                resolve(results);
            } catch (error) {
                reject(error);
            }
        });
    });
}
```

> [!note] 为什么不需要包住 `query.execute(...)` 本身
> 如果**executor 函数自己**（而非后来的回调）抛出错误，`Promise` 构造器会**自动**用该错误拒绝 promise。

#### Implicitly Converting Rejection to Fulfillment（p253）

```javascript
// 错：catch 没有返回值 → 链条以 undefined 兑现，永远不拒绝
function getData(id) {
    return myFetch("/url/for/data?id=" + id)
            .then(response => response.json())
            .catch(error => {
                reportError(error);
            });
}
```

> [!warning] 规则是"处理错误 **或** 返回 promise 链"，不是"处理错误 **并** 返回"
> 上面的 `getData` 一旦出错，其 promise **以 `undefined` 兑现** → 调用方的 `then` 必须检查"拿到的是 `undefined` 还是数据"，非常难用。

```javascript
// 对
function getData(id) {
    return myFetch("/url/for/data?id=" + id)
            .then(response => response.json());
}
```

#### Trying to Use Results Outside the Chain（p254）

```javascript
// 错
let result;
startSomething()
.then(response => {
    result = response.result;
});
doSomethingWith(result);   // 此时 result 一定是 undefined
```

```javascript
// 对（并且要么处理拒绝、要么把链返回给上层）
startSomething()
.then(response => {
    doSomethingWith(response.result);
})
.catch(reportError);
```

#### Using Do-Nothing Handlers（p254）

```javascript
// INCORRECT
startSomething()
.then(value => value)
.then(response => {
    doSomethingWith(response.data);
})
.catch(error => { throw error; });
```

- `.then(value => value)`：没改值也没用它 → **无意义**；
- `.catch(error => { throw error; })`：只是让 `catch` 创建的新 promise 再次拒绝 → **无意义**。

```javascript
// 精简后（但仍有一个遗留问题：没有处理错误 / 没有返回链）
startSomething()
.then(response => {
    doSomethingWith(response.data);
});
```

#### Branching the Chain Incorrectly（p255）

```javascript
// INCORRECT
const p = startSomething();
p.then(response => {
    doSomethingWith(response.result);
});
p.catch(handleError);
```

> [!warning] 问题
> `catch` 挂在**原 promise `p`** 上，而不是 `then` 返回的新 promise 上 → **`then` handler 里的错误没人处理**。

**修法 A（想让 handleError 同时处理两者）**：写成一条链

```javascript
startSomething()
.then(response => {
    doSomethingWith(response.result);
})
.catch(handleError);
```

**修法 B（想区分来源）—— 双参数 `then`**（假定 `handleErrorFromOriginalPromise` 不会抛错、不会返回被拒绝的 promise）：

```javascript
startSomething()
.then(
    response => {
        doSomethingWith(response.result);
    },
    handleErrorFromOriginalPromise
)
.catch(handleErrorFromThenHandler);
```

**修法 C —— 保留分支结构，各自挂 handler**：

```javascript
const p = startSomething();
p.catch(handleErrorFromOriginalPromise);
p.then(response => {
    doSomethingWith(response.result);
})
.catch(handleErrorFromThenHandler);
```

### Promise Subclasses（p256）

```javascript
class MyPromise extends Promise {
    // ...custom functionality here...
}
```

> [!warning] 作者提醒：**你多半不需要子类化 Promise**
> 因为太容易"意外拿到原生 promise"：使用提供 promise 的 API 时，你必须把它返回的 promise 包装进你的子类（通常 `YourPromiseSubclass.resolve(theNativePromise)`）。
> **但只要你正确子类化，就可以相信它自己的方法返回的 promise 都是你的子类实例。**

**好消息：不用重写所有方法**

`then`/`catch`/`finally`/`Promise.resolve`/`Promise.reject`/`Promise.all` 等的实现都会**用子类构造器创建新 promise**。所以下面这个**空壳类已经完全可用**：

```javascript
class MyPromise extends Promise {
}
const p1 = MyPromise.resolve(42);
const p2 = p1.then(() => { /*...*/});
console.log(p1 instanceof MyPromise); // true
console.log(p2 instanceof MyPromise); // true
```

**子类化 Promise 的 7 条注意事项（p256–p257）**：

| # | 注意点 |
|---|---|
| 1 | **不需要自定义 constructor**，默认构造够用 |
| 2 | 若自定义：**必须把第一个参数（executor）传给 `super()`** |
| 3 | 若自定义：**不要指望收到其他参数**（`then` 等内部用构造器时不会传别的） |
| 4 | 若覆写 `then`/`catch`/`finally`：**不要破坏基本保证**（例如不要让已 settled 时同步执行 handler） |
| 5 | **`then` 是中心方法**：`catch`/`finally` 是**字面意义上**调用 `then` 实现 → 想挂钩只需覆写 `then` |
| 6 | 覆写 `then` 时记住它有**两个参数**（`onFulfilled` / `onRejected`），**两个都可选** |
| 7 | 新方法里**不要直接 `new MyPromise()`**（对子类不友好）；改用 `[[Symbol.species]]` 模式（第 4 章：实例方法用 `new this.constructor[Symbol.species]()`，静态方法用 `new this[Symbol.species]()`），或直接用 `new this.constructor()` / `new this()`。**原生 `Promise` 用的是后者，不用 species 模式。** |

附加：在 `MyPromise` 的方法里要用 `resolve`/`reject` 时，**不要直接用 `MyPromise.resolve`**，实例方法用 `this.constructor.resolve`，静态方法用 `this.resolve`。

> [!warning] 子类化的"is a"红线
> 别覆写 `then` 让它在 promise 已兑现时**同步**调用 handler —— 那破坏了"handler 永远异步调用"的保证。那样你的子类**是个合法 thenable，但不是 promise**，违反子类化的 "is a" 原则。

### Old Habits to New（p257）

#### Use Promises Instead of Success/Failure Callbacks（p257）

| | 做法 |
|---|---|
| **Old habit** | 启动一次性异步过程的函数接受一个（或两三个）回调来报告成功/失败/完成 |
| **New habit** | **返回一个 promise** —— 显式返回，或**隐式通过 `async` 函数**（第 9 章）返回 |

> [!question] 第 8 章自测
> 1. `resolve(thenable)` 和 `resolve(值)` 有什么区别？为什么把第一个参数叫 `fulfill` 不准确？
> 2. `reject` 收到一个 thenable 时会怎么做？（答：**立即用该 thenable 本身作拒绝原因，不等它 settle**）
> 3. `finally` handler 返回值会改变链条的兑现值吗？返回被拒绝的 promise 呢？返回已兑现的 promise 呢？
> 4. `p.then(f1, f2)` 与 `p.then(f1).catch(f2)` 的区别是什么？
> 5. Promise 保证 handler "一定被调用"和"一定异步调用"，靠的是哪个机制？（答：**promise job / microtask 队列**）
> 6. `Promise.all` / `race` / `allSettled` / `any` 的成功条件与拒绝值分别是什么？`any` 全部拒绝时抛什么？
> 7. `Promise.allSettled` 结果对象里 `status` 的正确拼写是什么？
> 8. 为什么 `finally` 要忽略返回值？（答：**无法区分"自然落到函数尾 / return / return undefined"，三者结果都是 `undefined`**）
> 9. 把回调 API 包装成 promise 时，最容易漏掉的错误来源是什么？（答：**callback 内部抛错导致 promise 永远 pending**）
> 10. 子类化 Promise 时，`catch` 和 `finally` 需要覆写吗？（答：**不需要，它们内部调用 `then`**）

---

## 第 9 章 Asynchronous Functions, Iterators, and Generators（p259）

> [!abstract] 本章主线
> 本章讲 **ES2018** 的三样东西：**`async` 函数** + **`await` 运算符** + **异步迭代器 / 异步生成器 / `for-await-of`**。
> 一句话：**async/await 让你用写同步代码的那套流程控制（`for`、`if`、`try/catch/finally`、函数调用取返回值）去写异步逻辑**——逻辑一样，**时序不同**（会有暂停点）。
> 强依赖：**先读第 8 章（Promise）和第 6 章（迭代器与生成器）**，作者两处都明确要求。

> [!tip] 本章定位
> - `async/await` 在某种意义上"只是"**创建与消费 promise 的语法糖**，但它**彻底改变了异步代码的写法**。
> - 本章**原书没有插图**（与第 8 章的图 8-1~8-9 不同），全靠代码示例理解；建议把清单 9-1～9-6 都跑一遍。

### What's in This Chapter（p259）

| 覆盖项 |
|---|
| async functions |
| `await` operator |
| async iterators and generators |
| `for-await-of` statement |

代码下载：<https://thenewtoys.dev/bookcode> 或 <https://www.wiley.com/go/javascript-newtoys>。

### Async Functions（p260）

**对比：非 async 函数 vs async 函数**

| | 非 async 函数 | async 函数 |
|---|---|---|
| 执行方式 | 引擎**依次执行**，中间不允许发生别的事（见下方 `Single Thread per Realm`） | 有 `await` 标记的**暂停点**，等待期间**线程可以去干别的** |
| 异步部分怎么写 | 把回调传进去，**调用不是立刻发生的** | **直接写 `await`**，像是同步取返回值 |

**同步版本**（对照基线）：

```javascript
function example() {
    let result = getSomething();
    if (result.flag) {
        doSomethingWith(result);
    } else {
        reportAnError();
    }
}
```

> [!info] Single Thread per Realm（p260 inset，必懂前提）
> "不允许别的事发生"隐含了"**在该线程上**"这个限定。JS **为每个 realm（如一个浏览器标签页）只定义单线程语义**，有时这一个线程会在多个 realm 间共享（如同源的多个标签页可以互相直接调用对方代码）。
> - 含义：**只有一个线程能直接访问你代码用到的变量等**。（第 16 章的 `SharedArrayBuffer` 能跨线程**共享数据**，但**不能共享变量**。）
> - 有极少数环境允许同一 realm 内多线程（例如 JVM 通过脚本支持运行 JS），**非常罕见且 JS 没有标准语义**。
> - **本章请假定是 Node.js / 浏览器这种"一个 realm 内只有单线程"的标准环境。**
> - 补充（脚注 1）：任何线程都可能被环境**挂起（暂停）**；不能发生的是"该线程在这个 realm 里接着干别的活"。

**Promise 版（非 async 函数）**：

```javascript
function getTheData(spinner) {
    spinner.start();
    return fetch("/some/resource")
        .then(response => {
            if (!response.ok) {
                throw new Error("HTTP status " + response.status);
            }
            return response.json();
        })
        .then(data => {
            useData();
            return data;
        })
        .finally(() => {
            spinner.stop();
        });
}
```

**async 版（同一逻辑）**：

```javascript
async function getTheData(spinner) {
    spinner.start();
    try {
        let response = await fetch("/some/resource");
        if (!response.ok) {
            throw new Error("HTTP status " + response.status);
        }
        let data = await response.json();
        useData(data);
        return data;
    } finally {
        spinner.stop();
    }
}
```

> [!note] 关键考点：**async 函数的四大特性**（p261–p262，必背）
> 1. **async 函数隐式创建并返回 promise**；
> 2. **async 函数里 `await` 消费 promise**，标记出一个"异步等待该 promise settle"的暂停点；
> 3. **函数等待期间，线程可以运行其他代码**；
> 4. **async 函数里你习惯上认为是同步的代码（`for` 循环、`a + b`、`try/catch/finally`…），只要涉及 `await` 就是异步的**——逻辑相同，**时序不同**（可能有执行暂停以等待被 await 的 promise settle）。
> 5. （第五条，另一处列出）**拒绝即异常、异常即拒绝；兑现即结果、return 即 resolve**（即 `await` 一个 promise 时，你看到的就是它的兑现值）。

#### async Functions Create Promises（p262）

**async 函数在引擎内部的概念性"翻译"**（作者强调：**不是你该手写的代码，只是为了展示机制**）：

```javascript
// NOT how you would write this yourself
function getTheData(spinner) {
    return new Promise((resolve, reject) => {
        spinner.start();
        // This inner promise's executor function is the `try` block
        new Promise(tryResolve => {
            tryResolve(
                Promise.resolve(fetch("/some/resource"))
                .then(response => {
                    if (!response.ok) {
                        throw new Error("HTTP status " + response.status);
                    }
                    return Promise.resolve(response.json())
                        .then(data => {
                            useData(data);
                            return data;
                        });
                })
            );
        })
        .finally(() => {
            spinner.stop();
        })
        .then(resolve, reject);
    });
}
```

> [!note] 时序要点（p262–p263）
> async 函数中**第一个 `await`（或 `return`、或逻辑落到函数尾）之前的部分是同步执行的**——翻译版里它被放进了 promise executor（executor 是同步调用的）。
> - 若这段同步代码**抛错** → **async 函数拒绝它的 promise**。
> - 同步部分完成（正常或出错）后，async 函数**把它的 promise 返回给调用方** —— 这样它就能像 promise executor 那样"**同步启动一个将来异步完成的过程**"。

> [!question] 为什么这里用了两次 `new Promise`？（第 8 章明明说这是反模式）
> 因为 async 函数的机制必须**足够通用**，要保证两件事：
> 1. **返回的 promise 必须是原生 promise**。直接 `return then(...)` 的结果的话，那个结果可能是**第三方 promise**，甚至在 `then` 挂在"thenable 而非 promise"上时**根本不是 promise**。（当然也可以用 `Promise.resolve` 解决。）
> 2. **任何抛出的错误——哪怕发生在同步部分——都必须变成拒绝**，而不是同步异常。
>
> 另外本例还要保证：**即使调用 `fetch` 时抛异常，`finally` 也要执行**——如果单纯链在 fetch 的 promise 上就做不到。
> **用 `new Promise` 虽然在你手写代码时多为反模式，却一次性满足了这两条要求**，规范就这么写了。

#### await Consumes Promises（p263）

- `await` 的**操作数如果不是原生 promise**，引擎会**创建一个原生 promise 并用该值 resolve 它**，然后**等它 settle** 才继续往下执行（相当于用 `then` 同时传了兑现与拒绝 handler）。
- **resolve ≠ fulfill**：如果 `await` 的操作数是 **thenable**，原生 promise 会 **resolve 到该 thenable**，该 thenable 被拒绝时 promise 也随之被拒绝；若不是 thenable，则以该值**兑现**。
- 实现方式：**`await` 在每个使用处都对操作数的值做"相当于 `Promise.resolve` 的操作"**（不是字面上调用 `Promise.resolve`，而是它底层的那套"创建 promise 并 resolve 到该值"的操作）。

#### Standard Logic Is Asynchronous When await Is Used（p263）

```javascript
async function fetchInSeries(urls) {
    const results = [];
    for (const url of urls) {
        const response = await fetch(url);
        if (!response.ok) {
            throw new Error("HTTP error " + response.status);
        }
        results.push(await response.json());
    }
    return results;
}
```

> [!warning] 反直觉：这个 `for-of` 循环是**串行**的
> 如果这是非 async 函数（或不使用 `await`），那几个 `fetch` 调用会**并行**（同时跑）；但因为是 async 函数且 `for-of` 里有 `await`，**循环变成异步执行、一个接一个**。

**等价的手写 promise 版本**（复杂得多）：

```javascript
function fetchInSeries(urls) {
    let chain = Promise.resolve([]);
    for (const url of urls) {
        chain = chain.then(results => {
            return fetch(url)
                .then(response => {
                    if (!response.ok) {
                        throw new Error("HTTP error " + response.status);
                    }
                    return response.json();
                })
                .then(result => {
                    results.push(result);
                    return results;
                });
        });
    }
    return chain;
}
```

> [!note] 对比结论
> 手写版里 `for-of` 只是**搭链**（见第 8 章），在任何异步工作完成前就跑完了；代码**明显更难读**。
> 这就是 async 函数的主要威力：**按老写法写逻辑，用 `await` 处理等待，不必用回调函数切碎你的逻辑流**。

> [!info] 可跑文件（注意：必须通过 HTTP 服务器打开，不能 `file://`）
> async 版：`async-fetchInSeries.html` + `async-fetchInSeries.js` + `1.json` / `2.json` / `3.json`；
> promise 版：`promise-fetchInSeries.html` + `promise-fetchInSeries.js` + 同样三个 json。
> 原因：**大多数浏览器禁止从 `file://` URL 加载的页面发 ajax 请求**。

#### Rejections Are Exceptions, Exceptions Are Rejections; Fulfillments Are Results, Returns Are Resolutions（p265）

| 映射 | 说明 |
|---|---|
| **拒绝 = 异常** | `await` 一个 promise 而它**拒绝** → 变成**异常**，可用 `try/catch/finally` 捕获 |
| **异常 = 拒绝** | 在 async 函数里 `throw`（且未捕获）→ 变成**该函数 promise 的拒绝** |
| **return = resolve** | `return` 的值用来 **resolve** 函数创建的 promise（非 thenable → 兑现；thenable → resolve 到它） |
| **兑现 = 结果** | `await` 一个 promise 时，你看到的是它的**兑现值**（作为 `await` 表达式的结果） |

**清单 9-1 `async-try-catch.js` —— 拒绝变异常**：

```javascript
function delayedFailure() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            reject(new Error("failed"));
        }, 800);
    });
}
async function example() {
    try {
        await delayedFailure();
        console.log("Done"); // (Execution doesn't get here)
    } catch (error) {
        console.error("Caught:", error);
    }
}
example();
```

**清单 9-2 `async-throw.js` —— 异常变拒绝**：

```javascript
function delay(ms, value) {
    return new Promise(resolve => setTimeout(resolve, ms, value));
}
async function delayedFailure() {
    await delay(800);
    throw new Error("failed");
}
function example() {
    delayedFailure()
        .then(() => {
            console.log("Done"); // (Execution doesn't get here)
        })
        .catch(error => {
            console.error("Caught:", error);
        });
}
example();
```

**清单 9-3 `async-more-error-examples.js` —— 用字符串而非 Error**：

```javascript
// `reject` using just a string
function delayedFailure1() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            reject("failed 1"); // Rejecting with a value that isn't an 
Error instance
        }, 800);
    });
}
async function example1() {
    try {
        await delayedFailure1();
        console.log("Done"); // (Execution doesn't get here)
    } catch (error) {
        console.error("Caught:", error); // Caught: "failed 1"
    }
}
example1();
 
// `throw` using just a string
function delay(ms, value) {
    return new Promise(resolve => setTimeout(resolve, ms, value));
}
async function delayedFailure2() {
    await delay(800);
    throw "failed 2"; // Throwing a value that isn't an Error instance
}
function example2() {
    delayedFailure2()
        .then(() => {
            console.log("Done"); // (Execution doesn't get here)
        })
        .catch(error => {
            console.error("Caught:", error); // Caught: "failed 2"
        });
}
example2();
```

> [!note] 用 `Error` 只是惯例（且 arguably 最佳实践）
> JS 允许 `throw` 任意值、也允许用任意值做 rejection reason。但如第 8 章所学，**`Error` 实例自带调用栈信息，调试优势明显**。

> [!warning] 顶层调用 async 函数的必备动作（p266 inset）
> 在脚本顶层调用 async 函数时，**必须**满足其一：
> 1. 你确定它**永不抛错**（即返回的 promise 永不拒绝）——清单 9-1 属于这种（整个函数体都在 `try` 里且挂了 `catch`，除非 `console.error` 自己抛错）；
> 2. **给它返回的 promise 加 `catch` handler**。
>
> 一般情况请写：
> ```javascript
> example().catch(error => {
>     // Handle/report the error here
> });
> ```
> （这正是第 19 章 `[[顶层await]]` 想解决的痛点之一。）

#### Parallel Operations in async Functions（p267）

**错误写法（实际是串行）**：

```javascript
// Don't do this if you want them done in parallel
const data = [
    await fetchJSON("1.json"),
    await fetchJSON("2.json"),
    await fetchJSON("3.json")
];
```

> [!warning] 原因
> 引擎在**创建数组并赋给 `data` 之前**，会先求值数组内容里的各个表达式 → 函数在 `await fetchJSON("1.json")` 处挂起直到该 promise settle，然后在 `"2.json"` 处再挂起…… 所以是**串行**。

**正确写法（并行）—— 即使在 async 函数里也要用 `Promise.all`**：

```javascript
const data = await Promise.all([
    fetchJSON("1.json"),
    fetchJSON("2.json"),
    fetchJSON("3.json")
]);
```

要点：**你 await 的是 `Promise.all` 的 promise，而不是各个 `fetchJSON` 的 promise**——让那些 promise 去填充传给 `Promise.all` 的数组。`Promise.race` 等其他组合器同理。

#### You Don't Need return await（p268）

- `return response.json();` 就够了，**不需要** `return await response.json();`
- 原因：async 函数用你 `return` 的值去 **resolve** 它创建的 promise，所以**如果返回值是 thenable，它已经被"有效地 await"了**。写 `return await` 有点像写 `await await`。

```javascript
async function fetchJSON(url) {
    const response = await fetch(url);
    if (!response.ok) {
        throw new Error("HTTP error " + response.status);
    }
    return response.json();
}
```

> [!warning] `return await` 的代价：多一个异步 tick
> 若操作数是 **thenable 而非原生 promise**，会**多一层 promise 解析**，把事情**拖后一个异步周期（"tick"）**。
>
> 清单 `return-await-thenable.js`：
> ```javascript
> function thenableResolve(value) {
>     return {
>         then(onFulfilled) {
>             // A thenable may call its callback synchronously like this; a native
>             // promise never will. This example uses a synchronous callback to
>             // avoid giving the impression that the mechanism used to make it
>             // asynchronous is the cause of the extra tick.
>             onFulfilled(value);
>         }
>     };
> }
> async function a() {
>     return await thenableResolve("a");
> }
> async function b() {
>     return thenableResolve("b");
> }
> a().then(value => console.log(value));
> b().then(value => console.log(value));
> // b
> // a
> ```
> **`b` 先输出、`a` 后输出**，尽管 `a` 先被调用 —— `a` 因为那个 `await` 多等了一个异步周期。

**ES2020 的规范改动（重要）**：

| 场景 | 是否优化 |
|---|---|
| `return await` **原生 promise** | **ES2020 起规范允许优化掉那个额外 tick** |
| `return await` **thenable（非原生 promise）** | **仍多一个 tick** |

- 已有该优化的引擎：**Node.js v13+**、以及较新的 **Chrome / Chromium / Brave**（它们的 V8 版本已带该优化）。
- 没有该优化的：**Node.js v12 及更早（不带 flag）**、**Chrome v72 及更早**。
- Node.js **v11 / v12 也可用 `--harmony-await-optimization` 开关**打开（脚注 2）。

清单 `return-await-native.js`：

```javascript
async function a() {
    return await Promise.resolve("a");
}
async function b() {
    return Promise.resolve("b");
}
a().then(value => console.log(value));
b().then(value => console.log(value));
```

| 引擎 | 输出顺序 |
|---|---|
| **有**该优化 | `a` → `b` |
| **无**该优化 | `b` → `a` |

> [!note] 结论
> **不需要 `return await`，直接用 `return`。**

#### Pitfall: Using an async Function in an Unexpected Place（p269）

**踩坑过程（三步）**：

```javascript
// 第 1 步：想在 filter 回调里用异步数据 —— 报错：await 不能用在 async 函数外
// Fails
filteredArray = theArray.filter((entry) => {
    const response = await fetch(entry.url);
    const keep = response.ok ? (await response.json()).keep : false;
    return keep;
});
```

```javascript
// 第 2 步（诱惑）：给回调加个 async —— 不报错了，但结果错得离谱
// WRONG
filteredArray = theArray.filter(async (entry) => {
    const response = await fetch(entry.url);
    const keep = response.ok ? (await response.json()).keep : false;
    return keep;
});
```

> [!warning] 为什么错了？
> **async 函数永远返回 promise，而 `filter` 要的是"保留/不保留"的布尔标志。**
> **promise 是对象，对象是 truthy** → `filter` 把每个返回的 promise 都当成"保留该项" → **`filteredArray` 与原数组一模一样**，而且**根本不等 fetch 完成**。

**规则**：**只有当调用方（本例的 `filter`）期望拿到 promise 时，才可以拿 async 函数当回调。**

**一个完全合法的反例**：用 `map` 构造 promise 数组交给 `Promise.all`：

```javascript
// 合法：map 得到的 promise 数组交给 Promise.all
const data = await Promise.all(arrayOfURLs.map(url => fetchJSON(url)));
```

> [!tip] 自检习惯
> 如果你发现自己**把一个 async 函数当作"与 promise 无关的 API"的回调**，先停下来确认没有掉进这个坑。

### Async Iterators, Iterables, and Generators（p270）

**同步 → 异步的三种对应**（第 6 章 → 本章）：

| 概念 | 同步版（第 6 章） | 异步版（ES2018） |
|---|---|---|
| **迭代器** | `next()` 返回 `{done, value}` 结果对象 | `next()` 返回**结果对象的 promise** |
| **可迭代对象** | 有 `[[Symbol]].iterator` 方法，返回迭代器 | 有 **`Symbol.asyncIterator`** 方法，返回**异步迭代器** |
| **生成器函数** | 创建生成器对象（有 `next`/`throw`/`return`），产出/消费**值** | 创建**异步生成器**，产出**值的 promise** |

> [!tip] 前置依赖
> 作者原话：**如果你还没读第 6 章，请先读它再继续本节。**

#### Asynchronous Iterators（p271）

**三种实现方式**：

1. 手写（把 `next` 写成 `async` 方法，或手动返回 promise）；
2. **用异步生成器函数**（异步生成器本身就是异步迭代器）—— **绝大多数时候的最佳选择**；
3. 完全手动，必要时 `new Promise`。

**原型链**：JS 自带的异步迭代器都继承自规范里的 **`%AsyncIteratorPrototype%`**，它提供默认的 **`Symbol.asyncIterator` 方法（返回迭代器自身）**，所以**异步迭代器同时也是异步可迭代对象**（`for-await-of` 依赖这一点）。

与 `%IteratorPrototype%` 一样，**没有公开的全局或属性直接指向它**，而且比同步版更难拿到：

```javascript
const asyncIteratorPrototype =
    Object.getPrototypeOf(
        Object.getPrototypeOf(
            (async function *(){}).prototype
        )
    );
```

**分步拆解（p272 inset）**：

```javascript
let a = (async function *(){}).prototype;  // Get the prototype this async generator
                                           // function would assign to instances
let b = Object.getPrototypeOf(a);          // Its prototype is %AsyncGeneratorPrototype%
let asyncIteratorPrototype =
        Object.getPrototypeOf(b);          // Its prototype is %AsyncIteratorPrototype%
```

链路：`async generator function 的 .prototype` → `%AsyncGeneratorPrototype%` → **`%AsyncIteratorPrototype%`**。

**清单 9-4 `async-iterator-fetchInSeries.js` —— 手写异步迭代器**：

```javascript
function fetchInSeries([...urls]) {
    const asyncIteratorPrototype =
        Object.getPrototypeOf(
            Object.getPrototypeOf(
                async function*(){}
            ).prototype
        );
    let index = 0;
    return Object.assign(
        Object.create(asyncIteratorPrototype),
        {
            async next() {
                if (index >= urls.length) {
                    return {done: true};
                }
                const url = urls[index++];
                const response = await fetch(url);
                if (!response.ok) {
                    throw new Error("Error getting URL: " + url);
                }
                return {value: await response.json(), done: false};
            }
        }
    );
}
```

> [!warning] 原文此处前后不一致（笔误）
> 清单 9-4 里取 `%AsyncIteratorPrototype%` 的代码是
> `Object.getPrototypeOf(Object.getPrototypeOf(async function*(){}).prototype)`，
> 而正文 p271 给出的是
> `Object.getPrototypeOf(Object.getPrototypeOf((async function *(){}).prototype))`。
> **两者不等价**——前者先对函数取原型（得到 `%AsyncGeneratorFunction.prototype%`）再取 `.prototype`，**应以正文 p271 的写法为准**（`.prototype` 应作用在最内层的生成器函数上）。

**参数列表里的解构 `([...urls])` 是"防御性拷贝"**：

> [!note] 为什么不是 `(urls)`
> 用**数组解构 + rest**（第 7 章）复制一份传入的数组，因为**调用方可能修改原数组**。这与异步迭代器本身无关，是"**异步地使用外部传入数组**"的常规做法。

**手动使用方式**（因为在 async 函数里才能 `await`）：

```javascript
// In an async function
const it = fetchInSeries(["1.json", "2.json", "3.json"]);
let result;
while (!(result = await it.next()).done) {
    console.log(result.value);
}
```

> [!warning] 手写 `next` 的并发陷阱（p273）
> 因为 `next` 启动异步操作并返回 promise，**你可以在上一次操作完成前就再次调用 `next`**。上面清单的写法（`const url = urls[index++]` 先把 index 递增再 await）是安全的；但下面这个版本**不行**：
>
> ```javascript
> // WRONG
> async next() {
>     if (index >= urls.length) {
>         return {done: true};
>     }
>     const url = urls[index];
>     const response = await fetch(url);
>     ++index;
>     if (!response.ok) {
>         throw new Error("Error getting URL: " + url);
>     }
>     return {value: await response.json()};
> }
> ```
> 因为**在"`index >= urls.length` 检查"与"`++index`"之间夹着一个 `await`**：两次重叠的 `next` 调用会**取到同一个 URL**（第二个会被跳过）——**极难诊断的 bug**。

> [!info] 可跑文件
> `async-iterator-fetchInSeries.html` + `.js` + `1.json`/`2.json`/`3.json`，**放到本地 web 服务器目录下通过 HTTP 打开**（`file://` 直接打开会因 ajax 限制失败）。

#### Asynchronous Generators（p274）

**async 生成器函数 = async 函数 + 生成器函数**：用 `async` 关键字 **加** 表示生成器的 `*`。

**清单 9-5 `async-generator-fetchInSeries.js`**：

```javascript
async function* fetchInSeries([...urls]) {
    for (const url of urls) {
        const response = await fetch(url);
        if (!response.ok) {
            throw new Error("HTTP error " + response.status);
        }
        yield response.json();
    }
}
```

**比手写简单在哪**：

| 手写版 | async 生成器版 |
|---|---|
| 需要闭包捕获 `index` 变量 | 直接 `for-of` + 内部 `await` |
| 手动 `Object.create(prototype)` + `Object.assign` | **自动获得正确原型**：`fetchInSeries.prototype` → `%AsyncGeneratorPrototype%` → `%AsyncIteratorPrototype%` |

**使用方式（手动版，与迭代器完全一样）**：

```javascript
// In an async function
const g = fetchInSeries(["1.json", "2.json", "3.json"]);
let result;
while (!(result = await g.next()).done) {
    console.log(result.value);
}
```

> [!note] `yield response.json()` 里的 `await` 是多余的（p275）
> 你可能见过写成 `yield await response.json(); // Not best practice` —— **两者看起来效果相同**，因为**在异步生成器函数中，`yield` 会自动对操作数应用 `await`**。
> 这就像 async 函数里的 `return await`：**只是多加一层 promise 解析，可能多延迟一个 tick**（详见本章「You Don't Need return await」）。

**消费值（往 `next` 里传值）—— 有一个不对称之处**：

| 方向 | 是否自动 await |
|---|---|
| **yield 出去**的 promise | **自动 await**（`yield` 自动施加 `await`） |
| **通过 `next(promise)` 传进来**的 promise | **不自动 await**，async 生成器代码看到的 `yield` 表达式结果**就是那个 promise**，必须**显式 `await`**（或用 `then`） |

> [!note] 为什么要这样不对称？
> **让你自己掌控怎么处理传进来的 promise** —— 例如你可以**收集若干个到数组里，再 `await Promise.all(...)`**。不自动 await 给了你这份灵活性。

**清单 9-6 `async-generator-fetchInSeries-with-skip.js` —— 传 skip 标志**：

```javascript
async function* fetchInSeries([...urls]) {
    let skipNext = false;
    for (const url of urls) {
        if (skipNext) {
            skipNext = false;
        } else {
            const response = await fetch(url);
            if (!response.ok) {
                throw new Error("HTTP error " + response.status);
            }
            skipNext = yield response.json();
        }
    }
}
```

> [!warning] async 生成器的排队语义（p276，必记）
> **生成器一旦暂停并从 `next` 返回 promise，它的代码就不会继续，直到那个 promise settle —— 即使你再次调用 `next`。**
> 第二次 `next` 调用**照常返回第二个 promise，但不会推进生成器**。等第一个 promise settle 后，生成器才推进，并（最终）settle 第二个 promise。
> 对生成器的 **`return` 和 `throw` 方法同样成立**。
> （这正是手写版"重叠调用 `next`"会出 bug 的原因，而 async 生成器帮你把排队保证了。）

> [!info] 可跑文件
> `async-generator-fetchInSeries.html`（清单 9-5）；`async-generator-fetchInSeries-with-skip.html` + `.js` + 三个 json（清单 9-6）。**同样需要经 HTTP 打开**。

#### for-await-of（p276）

**手动版**：

```javascript
// In an async function
const it = fetchInSeries(["1.json", "2.json", "3.json"]);
let result;
while (!(result = await it.next()).done) {
    console.log(result.value);
}
```

**`for-await-of` 版**：

```javascript
for await (const value of fetchInSeries(["1.json", "2.json", "3.json"])) {
    console.log(value);
}
```

| 要点 | 说明 |
|---|---|
| 工作机制 | 对传入的对象调用其 **`Symbol.asyncIterator`** 方法取得迭代器，然后**自动 await 每次 `next()` 的结果** |
| 与同步 `for-of` 的关系 | 完全类比：第 6 章的 `for-of` 之于同步迭代器，正如 `for-await-of` 之于异步迭代器 |
| 传迭代器还是可迭代对象 | **都行**——只要你传的异步迭代器**创建正确**（即拥有返回 `this` 的 `Symbol.asyncIterator` 方法），见脚注 3 |

> [!info] 可跑文件
> `for-await-of.html` + `async-generator-fetchInSeries-with-skip.js` + `1.json`/`2.json`/`3.json`，经 HTTP 打开。

### Old Habits to New（p276）

#### Use async Functions and await Instead of Explicit Promises and then/catch（p276）

```javascript
// Old habit: Using explicit promise syntax:
function fetchJSON(url) {
    return fetch(url)
        .then(response => {
            if (!response.ok) {
                throw new Error("HTTP error " + response.status);
            }
            return response.json();
        });
}
```

```javascript
// New habit: Use async/await instead, so you can write the logic of your code
// without having to use callbacks for the asynchronous parts:
async function fetchJSON(url) {
    const response = await fetch(url);
    if (!response.ok) {
        throw new Error("HTTP error " + response.status);
    }
    return response.json();
}
```

> [!question] 第 9 章自测
> 1. async 函数的四大特性是什么？
> 2. async 函数里第一个 `await` 之前的代码是同步还是异步？它抛错会怎样？
> 3. 为什么规范选择用 `new Promise` 来实现 async 函数（哪怕这在手写时是反模式）？
> 4. `await` 一个 thenable 和一个非 thenable 分别会发生什么？
> 5. 「拒绝即异常、异常即拒绝、return 即 resolve」分别对应什么代码现象？
> 6. 想在 async 函数里并行取三个资源，该怎么写？为什么直接写三个 `await` 是串行？
> 7. `return await` 要不要写？ES2020 对原生 promise 做了什么优化？Node.js v13+/Chrome 新版的行为差异是什么？
> 8. 把 async 函数当 `filter` 回调会发生什么？（答：**promise 是 truthy → 全部保留**）
> 9. 怎么拿到 `%AsyncIteratorPrototype%`？原型链是什么？
> 10. 异步生成器里 `yield p` 和 `next(p)` 对待 promise 的方式有什么不对称？为什么？
> 11. 生成器暂停后再次调用 `next` 会推进它吗？（答：**不会，要等前一个 promise settle**）

---

## 第 10 章 Templates, Tag Functions, and New String Features（p279）

> [!abstract] 本章主线
> ES2015 的字符串"三件套"：**模板字面量**（反引号 + `${}` 替换）→ **标签函数**（把模板字面量变成 DSL 语法）→ **Unicode 支持升级**（码点转义、`fromCodePoint` / `codePointAt` / `normalize`、字符串迭代）。
> 外加 **ES2015–ES2019 新增的字符串方法**（`repeat` / `startsWith` / `endsWith` / `includes` / `padStart` / `padEnd` / `trimStart` / `trimEnd`）与 **`match`/`split`/`search`/`replace` 的可扩展改造**（通过 well-known `[[Symbol]]` 委派）。

> [!warning] 语料说明（非原文问题）
> 本章多处示例含 **emoji 与天城文（Devanagari）字形**，语料抽取时**这些字符丢失**了（表现为空字符串或占位）。本笔记按上下文与 Unicode 码点**还原**说明，并对受影响的示例显式标注。

### What's in This Chapter（p279）

| 覆盖项 |
|---|
| Template literals |
| Template tag functions |
| Improved Unicode support in strings |
| String iteration |
| New string methods |
| Updates to `match`, `split`, `search`, and `replace` |

### Template Literals（p279）

- 模板字面量用**反引号**（backtick / grave accent）`` ` `` 定界。
- （作者在英文键盘上提醒位置：通常在**左上角靠近 Esc**，但不同语言键盘布局位置各异。）

#### Basic Functionality (Untagged Template Literals)（p280）

```javascript
console.log(`This is a template literal`);
```

**替换（substitution）语法**：以 `$` 紧跟 `{` 开始，以 `}` 结束；花括号之间是**一个 JavaScript 表达式**；表达式在模板字面量求值时求值，其结果替换整个 `${...}`。

```javascript
const name = "Fred";
console.log(`My name is ${name}`);                  // My name is Fred
console.log(`Say it loud! ${name.toUpperCase()}!`); // Say it loud! FRED!
```

| 要点 | 说明 |
|---|---|
| 类型转换 | 在**无标签**模板字面量里，表达式结果**不是字符串会被转成字符串** |
| 转义 `$` | 想输出真正的 `${`，**转义美元符号**：`` `Not a substitution: \${foo}` `` → `Not a substitution: ${foo}` |
| 何时不必转义 | **`$` 后面不是 `{` 时无需转义** |
| 换行 | 与普通字符串字面量不同，模板字面量**可以包含未转义换行**，且**换行被保留** |
| 缩进 | **换行后的行首空白会被包含进字符串** |
| 转义序列 | `\n`、`\u2122`（™）等标准转义序列**照常工作** → 想输出真正的反斜杠要写 `\\` |

```javascript
console.log(`Line 1
Line 2`);
// 输出：
// Line 1
// Line 2
```

```javascript
for (const n of [1, 2, 3]) {
    console.log(`Line ${n}-1
    Line ${n}-2`);
}
// 输出（注意第二行保留了 4 个空格缩进）：
// Line 1-1
//     Line 1-2
// Line 2-1
//     Line 2-2
// Line 3-1
//     Line 3-2
```

> [!note] 替换体内部的换行/缩进**不会**进入字符串
> 因为那只是**表达式里的空白**：
> ```javascript
> const a = ["one", "two", "three"];
> console.log(`Complex: ${
>     a.reverse()
>      .join()
>      .toUpperCase()
> }`);                    // "Complex: THREE,TWO,ONE"
> ```

**模板字面量可以嵌套**（但作者建议为了可读性把它拆出来）：

```javascript
// 能工作，但难读
const a = ["text", "from", "users"];
const lbl = "Label from user";
show(`<div>${escapeHTML(`${lbl}: ${a.join()}`)}</div>`);
```

```javascript
// 更好的风格：先算出来
const a = ["text", "from", "users"];
const lbl = "Label from user";
const userContent = `${lbl}: ${a.join()}`;
show(`<div>${escapeHTML(userContent)}</div>`);
```

#### Template Tag Functions (Tagged Template Literals)（p281）

**标签调用语法（ES2015 新增的调用风格）**：**不用圆括号**，写成「函数名 + 模板字面量」（中间可有空白）：

```javascript
example`This is the template to pass to the function`;
// or
example `This is the template to pass to the function`;
```

**标签函数收到什么**：

1. **第一个参数**：模板（一个**数组**，包含模板字面量里硬编码的**文本片段**）；
2. **后续参数**：各个替换表达式求值结果的**离散实参**。

**清单 10-1 `tag-function-example.js`**：

```javascript
function example(template, value0, value1, value2) {
    console.log(template);
    console.log(value0, value1, value2);
}
const a = 1, b = 2, c = 3;
example`Testing ${a} ${b} ${c}.`;
```

输出：

```
["testing ", " ", " ", "."]
1 2 3
```

> [!note] 文本片段的组成
> `"testing "`（**含尾随空格**）+ 三个替换之间的空白 `" "` `" "` + 最后一个替换之后的文本 `"."`。

**替换个数不固定时用 rest 参数（第 3 章）**：

```javascript
function example(template, ...values) {
    console.log(template);
    console.log(values);
}
const a = 1, b = 2, c = 3;
example`Testing ${a} ${b} ${c}.`;
// ["testing ", " ", " ", "."]
// [1, 2, 3]
```

> [!warning] 关键差异：**标签函数拿到的是原始值，不是字符串**
> 替换表达式的值**不会被转成字符串**——你的标签函数拿到的是**实际的值**（可能是基本类型、对象引用、函数引用……**任意值**）。

**清单 10-2 `non-string-value-example.js`**：

```javascript
const logJSON = (template, ...values) => {
    let result = template[0];
    for (let index = 1; index < template.length; ++index) {
        result += JSON.stringify(values[index - 1]) + template[index];
    }
    console.log(result);
};
 
const a = [1, 2, 3];
const o = {"answer": 42};
const s = "foo";
logJSON`Logging: a = ${a} and o = ${o} and s = ${s}`;
// Logging: a = [1,2,3] and o = {"answer":42} and s = "foo"
```

**清单 10-3 `non-string-value-example-reduce.js` —— 用 `reduce` 把文本片段与值"拉链式"交错合并**：

```javascript
const logJSON = (template, ...values) => {
    const result = template.reduce((acc, str, index) =>
        acc + JSON.stringify(values[index - 1]) + str
    );
    console.log(result);
};
 
const a = [1, 2, 3];
const o = {"answer": 42};
const s = "foo";
logJSON`Logging: a = ${a} and o = ${o} and s = ${s}`;
```

> [!note] 为什么这里 `reduce` 不带 seed 是安全的
> `template` **保证至少有一个元素**，且**长度恰好比 `values` 多 1**（脚注 1）。所以不会出现"空数组上调 `reduce` 不带 seed 会报错"的问题——**前提是它被当作标签函数调用**。

**用 `reduce` 模拟无标签模板字面量的行为**：

```javascript
function emulateUntagged(template, ...values) {
    return template.reduce((acc, str, index) => acc + values[index - 1] + str);
}
const a = 1, b = 2, c = 3;
console.log(emulateUntagged`Testing ${a} ${b} ${c}.`);
```

**标签函数的真正用武之地：DSL（领域特定语言）**

> [!tip] 作者观点
> 从模板造字符串是很强的用例，但**非字符串用例同样丰富**——标签函数 + 模板字面量让你**几乎可以造出任何你需要的 DSL**。正则表达式就是一个好例子。

**痛点**：`RegExp` 构造器接受**字符串**，所以给正则用的反斜杠要转义（想在正则里表示字面反斜杠要**双重转义：字符串 literal 一次、regex 一次，共四个反斜杠**）。这也是 JS 要有正则字面量的原因之一。但**想在正则里用变量的值**就必须用构造器并跟反斜杠搏斗。

**关键机制：`template.raw`**

> [!question] "template 里的字符串不就是普通字符串吗？转义序列不是已经处理过了？"
> 是的，处理过了 —— 这就是为什么模板数组上有一个额外属性 **`raw`**（利用"数组也是对象，可以有非数组元素属性"这一点）。`raw` 是一个数组，包含各文本片段的**原始文本**。

**清单 10-4 `tag-function-raw-strings.js`**：

```javascript
function example(template) {
    const first = template.raw[0];
    console.log(first);
    console.log(first.length);
    console.log(first[0]);
}
example`\u000A\x0a\n`;
```

输出：

```
\u000A\x0a\n
12
\
```

> [!note] 两条结论
> 1. **反斜杠就是反斜杠**——转义序列**没有被解释**；
> 2. **也没有被规范化成某种标准形式**——**就是你写的样子**。证据：`\u000A`、`\x0a`、`\n` 编码的是**同一个字符**（U+000A 换行），但 raw 版本就是"原始文本"。

**`createRegex` 标签函数（初版，用 `template.raw.reduce`）**：

```javascript
const createRegex = (template, ...values) => {
    // Build the source from the raw text segments and values
    // (in a later section, you'll see something that can replace 
    // this reduce call)
    const source = template.raw.reduce(
        (acc, str, index) => acc + values[index - 1] + str
    );
    // Check it's in /expr/flags form
    const match = /^\/(.+)\/([a-z]*)$/.exec(source);
    if (!match) {
        throw new Error("Invalid regular expression");
    }
    // Get the expression and flags, create
    const [, expr, flags = ""] = match;
    return new RegExp(expr, flags);
};
```

使用（**不用双重转义**）：

```javascript
const alternatives = ["this", "that", "the other"];
const rex = createRegex`/\b(?:${alternatives.map(escapeRegExp).join("|")})\b/i`;
```

**清单 10-5 `createRegex-example.js`（完整版，含 `escapeRegExp`）**：

```javascript
const createRegex = (template, ...values) => {
    // Build the source from the raw text segments and values
    // (in a later section, you'll see something that can replace
    // this reduce call)
    const source = template.raw.reduce(
        (acc, str, index) => acc + values[index - 1] + str
    );
    // Check it's in /expr/flags form
    const match = /^\/(.+)\/([a-z]*)$/.exec(source);
    if (!match) {
        throw new Error("Invalid regular expression");
    }
    // Get the expression and flags, create
    const [, expr, flags = ""] = match;
    return new RegExp(expr, flags);
};
// From the TC39 proposal: https://github.com/benjamingr/RegExp.escape
const escapeRegExp = s => String(s).replace(/[\\^$*+?.()|[\]{}]/g, "\\$&");
 
const alternatives = ["this", "that", "the other"];
const rex = createRegex`/\b(?:${alternatives.map(escapeRegExp).join("|")})\b/i`;
 
const test = (str, expect) => {
    const result = rex.test(str);
    console.log(str + ":", result, "=>", !result == !expect ? "Good" : "ERROR");
};
test("doesn't have either", false);
test("has_this_but_not_delimited", false);
test("has this ", true);
test("has the other ", true);
```

> [!info] `escapeRegExp` 不是标准库的一部分
> 作者原话：它**不在标准 JavaScript 库中**，但在很多程序员的工具箱里。上面那行来自 TC39 提案 <https://github.com/benjamingr/RegExp.escape>。

> [!note] 另一个 DSL 例子（假想代码，p286）
> ```javascript
> // Hypothetical example
> const data = [
>     {type: "widget", price: 40.0},
>     {type: "gadget", price: 30.0},
>     {type: "thingy", price: 10.0},
>     // ...
> ];
>  
> //...called in response to user input...
> function searchClick(event) {
>     const types = getSelectedTypes();           // Perhaps `["widget", "gadget"]`
>     const priceLimit = getSelectedPriceLimit(); // Perhaps `35`
>     const results = search`${data} for type in ${types} and price < ${priceLimit}`;
>     for (const result of results) {
>         // ...show result...
>     }
> }
> ```
> 用**类人类语言的逻辑表达式**查询 JS 对象树，替换既可传值（价格上限）也可传被搜索的树。

> [!warning] 模板字面量中的**非法转义序列**（p285 inset，版本差异必记）
> | 版本 | 行为 |
> |---|---|
> | **ES2015–ES2017** | 转义序列**被限制为合法的 JS 转义序列**。`\ufoo` 会**语法错误**（`\u` 后必须是数字） |
> | **ES2018 起** | **取消该限制**（为了 DSL 的灵活性）。若某文本片段含非法转义序列，它在 `template` 中的对应项为 **`undefined`**，而**原始文本在 `template.raw` 中** |
>
> ```javascript
> const show = (template) => {
>     console.log("template:");
>     console.log(template);
>     console.log("template.raw:");
>     console.log(template.raw);
> };
> show`Has invalid escape: \ufoo${","}Has only valid escapes: \n`;
> ```
> 输出：
> ```
> template:
> [undefined, "Has only valid escapes: \n"]
> template.raw:
> ["Has invalid escape: \\ufoo", "Has only valid escapes: \\n"]
> ```

#### String.raw（p286）

**用作标签函数时**：`String.raw` 返回一个由**原始文本片段** + **替换值**拼成的字符串。

```javascript
const answer = 42;
console.log(String.raw`Answer:\t${answer}`); // Answer:\t42
```

> [!note] `\t` **没有被解释** —— 结果字符串里**真的有一个反斜杠 + 字母 t**。

**什么时候有用？—— 任何你想"要你敲进去的原样字符串（可带替换）而非解释后字符串"的场景**：

| 场景 | 示例 |
|---|---|
| Windows 上写死路径 | `fs.open(String.raw`C:\nifty\stuff.json`)` |
| 造含反斜杠 + 变量部分的正则（`createRegex` 的替代方案） | `new RegExp(String.raw`^\d+${separator}\d+$`)` |
| 输出 **LaTeX 或 PDF** 序列（同样含大量反斜杠） | — |

**另一个重要用途：被其他标签函数调用**（p287）

`createRegex` 里那段"把 raw 文本片段与值拼回一个字符串"的 `reduce` 是**某一类标签函数的共性需求**（把模板与值——可能经过预处理——收集成一个字符串），而这**正是 `String.raw` 干的事**。所以：

```javascript
const source = String.raw(template, ...values);
```

> [!warning] 注意调用形式
> 这里我们**不是用模板字面量调用它**，所以要用**普通 `()` 调用**，不是标签调用语法。

于是 `createRegex` 简化为：

```javascript
const createRegex = (template, ...values) => {
    // Build the source from the raw text segments and values
    const source = String.raw(template, ...values);
    // Check it's in /expr/flags form
    const match = /^\/(.+)\/([a-z]*)$/.exec(source);
    if (!match) {
        throw new Error("Invalid regular expression");
    }
    // Get the expression and flags, create
    const [, expr, flags = ""] = match;
    return new RegExp(expr, flags);
};
```

（可跑文件：`simpler-createRegex.js`）

#### Reusing Template Literals（p287）

> [!question] 常见问题：模板字面量怎么复用？
> 无标签模板字面量的结果**不是"模板对象"，而是一个字符串**，会**立即求值**。那想要可复用的模板怎么办？

作者的评价：**这是一个"想多了"的典型案例（a classic case of overthinking something），但它反复被问到。**

**答案：像所有"怎么复用这个"的问题一样 —— 包进函数**：

```javascript
const formatUser = (firstName, lastName, handle) =>
    `${firstName} ${lastName} (${handle})`;
console.log(formatUser("Joe", "Bloggs", "@joebloggs"));
```

#### Template Literals and Automatic Semicolon Insertion（p288）

- 依赖 **ASI（自动分号插入）**、不写分号的人，已经习惯了**避免以 `(` 或 `[` 开头**新行（否则会与上一行末尾粘连，导致意外的函数调用 / 属性访问被当成数组开头等）。
- **模板字面量引入了一个新的 ASI 隐患**：**以反引号 `` ` `` 开头**的行，可能被当成"对上一行末尾引用的函数做**标签调用**"——**就像 `(` 一样**。

> [!tip] 行动项
> 如果你依赖 ASI，**把反引号加进"行首要前置分号的字符清单"**，和 `(`、`[` 并列。

### Improved Unicode Support（p288）

> [!note] 范围划分
> 本节讲**字符串**方面的 Unicode 改进；**正则**方面的改进在第 15 章。

#### Unicode, and What Is a JavaScript String?（p288）

> [!note] 一句话定义（给已经懂的人）
> **一个 JavaScript 字符串 = 一系列 UTF-16 码元（code unit），且容忍非法代理对（invalid surrogate pairs）。**

**术语铺垫（作者用了大量篇幅，这里压成要点）**：

| 概念 | 说明 |
|---|---|
| **grapheme（字素）** | "在特定书写系统上下文中有最小区分度的书写单位"。英语最简单：26 字母 + 10 数字；法语有**附加符号**（如 `voilà` 的 `à`）；**天城文**（Devanagari，印度/尼泊尔使用）以音节为基础字母 + 元音变音符号；**中文**有几千个不同字素，词通常由 1–3 个字素组成 |
| **code point（码点）** | Unicode 定义的 **0x000000 ~ 0x10FFFF**（0 ~ **1,114,111**）范围内的值，通常写作 `U+` 加 **4–6 位十六进制** |
| **码点 ≠ 字符** | 一个码点可能是"字符"本身（如 `a`）、**基础字符**（如天城文 "na" 音节）、**组合字符**（把 na 变成 ni 的那个变音符），或其他东西；Unicode 还有**不是字素**的码点（如**零宽空格**）以及**根本不是词的组成部分**的码点（如 **emoji**） |
| **UCS-2** | Unicode 最初使用 **0x0000–0xFFFF**（16 位），一个码点可用一个 16 位值表示 |
| **代理对（surrogate pair）** | 扩展到 21 位（0x000000–0x10FFFF）后，为兼容 16 位系统而发明：**0xD800–0xDBFF = leading/high surrogate**，后跟 **0xDC00–0xDFFF = trailing/low surrogate**，两者合起来可用相当简单的计算转成单个码点 |
| **code unit（码元）** | 那 16 位的值叫码元，以区别于码点 |
| **UTF-16** | 把 21 位码点值"变换"成 16 位码元值的方式。**格式良好的 UTF-16 中，leading surrogate 一定后跟 trailing surrogate，反之亦然** |
| **UTF-8 / UTF-32** | UTF-8 把码点编码成 **1–4 个 8 位码元**（若 Unicode 再增长可扩展到 5–6 个）；UTF-32 是**码点到 32 位码元的一对一映射** |

**JS 的特殊之处**：JS 字符串是 UTF-16 码元序列，**但容忍非法代理**（只有一半的代理对），并为其定义了语义：**遇到不完整的代理对时，把它当作码点而不是码元处理**。例如孤立出现的 `0xD820` 会被当作**码点 U+D820**（该码点是保留的、无分配含义，输出时会渲染成"未知字符"字形）。

**结论（必背）**：

- 一个人眼看到的**一个字素**可能对应**一个或多个码点**；
- **一个码点**可能对应**一个或两个 UTF-16 码元**（即 JS 的"字符"）。

> [!info] 建议复习原书图表：第 289 页 - 表 10-1（码点与码元示例）
> > [!warning] 语料说明：表 10-1 中的**天城文（U+0928 U+093F）与笑脸 emoji（U+1F60A）字形在语料中缺失**，下表按原文给出的码点还原。
>
> | "字符" | 码点 | UTF-16 码元 |
> |---|---|---|
> | 英语 `a` | U+0061 | `0061` |
> | 天城文 "ni" | U+0928 U+093F | `0928 093F` |
> | 笑脸 emoji | U+1F60A | `D83D DE0A` |
>
> 核心结论：**英语 `a` 是 1 码点 / 1 码元；天城文 "ni" 是 2 码点但各占 1 码元（共 2 码元）；笑脸 emoji 是 1 码点却占 2 码元** —— 所以 JS 里 `length` 是**码元数**，emoji 的 `length` 为 **2**。
> > [!warning] 原文此处示例有出入：`console.log("☺".length); // 2` 用的是 U+263A（☺，其 `length` 应为 1），与前文一直在讲的 U+1F60A 不一致；应为语料字形替换所致，**按 U+1F60A（length 2）理解**。

```javascript
console.log("a".length);  // 1
console.log("नि".length);   // 2（原文为天城文 "ni"，语料字形缺失）
console.log("☺".length);   // 2（原文应为 U+1F60A 笑脸 emoji）
```

#### Code Point Escape Sequence（p290）

**ES2015 之前**：想用转义序列写出需要两个 UTF-16 码元的码点，必须**自己算出 UTF-16 值并分别写出**：

```javascript
console.log("\uD83D\uDE0A"); // 🙂 (smiling face emoji)
```

**ES2015 新增 Unicode 码点转义序列**：直接写**真正的码点值**，不必再做繁琐的 UTF-16 计算。写法是**花括号里写十六进制**：

```javascript
console.log("\u{1F60A}"); // 🙂 (smiling face emoji)
```

#### String.fromCodePoint（p290）

`String.fromCharCode`（按**码元**工作）的码点版本：

```javascript
console.log(String.fromCodePoint(0x1F60A)); // 🙂 (smiling face emoji)
```

#### String.prototype.codePointAt（p290）

```javascript
console.log("🙂".codePointAt(0).toString(16).toUpperCase()); // 1F60A
```

> [!warning] 易错点：**索引是码元索引，不是码点索引**
> `s.codePointAt(1)` **不是**"取第二个码点"，而是"取**从索引 1 开始**的那个码点"。如果第一个码点占两个码元，`codePointAt(1)` 返回的是**该码点的 trailing surrogate 码元的值**。

```javascript
const charToHex = (str, i) =>
    "0x" + str.codePointAt(i).toString(16).toUpperCase().padStart(6, "0");
 
const str = "🙂🙂"; // Two identical smiling face emojis
for (let i = 0; i < str.length; ++i) {
    console.log(charToHex(str, i));
}
```

输出四个值：**`0x01F60A, 0x00DE0A, 0x01F60A, 0x00DE0A`** —— 因为每个笑脸占两个"字符"，而循环每次只把计数器加 1。第 2、4 位出现的 `0x00DE0A` 就是**定义该笑脸的代理对的 trailing surrogate**。

**两种正确做法**：

| 场景 | 做法 |
|---|---|
| **从头开始遍历** | 用 **`for-of`** 代替 `for` 循环（见下节 Iteration） |
| **落在字符串中间，想找最近码点的开头** | 取当前位置的"码点"，检查它是否落在 **0xDC00–0xDFFF（含）**：<br>· 是 → 它（大概）是某个代理对的 trailing surrogate → **后退一步**到该对开头（必要时重复，以处理非法代理对）；<br>· 或者**前进一步**到下一个码点的开头（必要时重复）。<br>也可顺便检查**孤立的 leading surrogate**（**0xD800–0xDBFF**）。<br>**两个范围相邻，所以可用 0xD800–0xDFFF 一次覆盖"孤立的 leading 或 trailing surrogate"** |

#### String.prototype.normalize（p291）

**为什么需要**：同一个字符串在 Unicode 里**可以有多种写法**。规范化（normalization）就是把它变成某种"标准形式"（**定义了 4 种**）的新字符串。**对比较、高级处理等很重要**。

**例子（法语 c cédille，`Français`）**：

| 写法 | 码点 |
|---|---|
| `ç` 单独码点（因计算机历史原因：法语是最早被计算机支持的语言之一，为带变音符的字母单独分配字符是最简单的做法） | **U+00E7** |
| `c` + 组合用的 cédille 符 | **U+0063 + U+0327** |

```javascript
console.log("Français");       // Français 
console.log("Franc\u0327ais"); // Français
```

```javascript
const f1 = "Français";
const f2 = "Franc\u0327ais";
console.log(f1 === f2);      // false
console.log(f1.normalize() === f2.normalize()); // true
```

> [!note] 其他变体来源
> 有些语言可以**在同一个"字母"上叠加多个变音符号**；**符号顺序不同**的两个字符串在朴素比较下不等，但在**规范化形式下相等**。

**两种规范化类型（引自 Unicode 标准原文）**：

| 类型 | Unicode 标准的定义要点 |
|---|---|
| **Canonical equivalence（规范等价）** | 字符或字符序列之间**表示同一抽象字符**的基本等价，**正确显示时应始终具有相同的视觉外观与行为** |
| **Compatibility equivalence（兼容等价）** | **较弱的**等价：表示同一抽象字符（或序列），但**可能有不同的视觉外观或行为**；兼容形式的视觉外观通常只是原字符预期外观范围的**子集**。这些变体形式**在某些文本上下文中可能表示显著的视觉区分，但在另一些上下文中不显著** → **需要更谨慎地判断何时适用**。若视觉区分只是**风格性**的，可用标记或样式表达；**但某些具有兼容分解的字符在数学记号中用于表示语义上的区分，用格式化替换可能导致问题** |

> [!warning] 兼容规范化的危险示例（标准原文给出）
> 字符串 **"i⁹"**（数学上表示 **i 的 9 次方**）。用**兼容规范化**处理后会变成 **"i9"** —— 上标 9（**U+2079**）被变成了普通数字 9（**U+0039**）。**在数学语境里这两者含义完全不同。**
> **规范（canonical）规范化会保留上标性质。**

**四种形式（`normalize` 的可选参数）**：

| 参数 | 名称 | 行为 |
|---|---|---|
| `"NFD"` | Canonical Decomposition | **规范分解**：把字符串规范地分解成最离散的部分（如把单个 `ç` 码点拆成 `c` + 组合 cédille）；一个基字符上有多个组合码点时排成**规范顺序** |
| `"NFC"` | Canonical Composition（**默认**） | **规范组合**：先规范分解（NFD），再规范重组，**能用单个码点的地方就用单个码点**（如把 `c` + 组合 cédille 合成单个 `ç` 码点） |
| `"NFKD"` | Compatibility Decomposition | **兼容分解**：用**兼容类型**分解到最离散的部分（就是会把上标 9 变成普通 9 的那种） |
| `"NFKC"` | Compatibility Composition | **先兼容分解，再规范组合** |

> [!tip] 选哪个？
> 取决于用例，但**对很多用例来说默认的规范组合形式（NFC）是最佳选择**：它**保留了字符串的完整信息**，同时对有组合码点的形式使用规范码点（如 `ç`）。

#### Iteration（p293）

- 从第 6 章可知：字符串**自 ES2015 起是可迭代的**；迭代访问的是**每个码点（而非每个码元）**。

**清单 10-6 `simple-string-iteration-example.js`**：

```javascript
for (const ch of ">🙂<") {
    console.log(`${ch} (${ch.length})`);
}
```

输出：

```
>    (1)
🙂 (2)
<    (1)
```

（`🙂` 是单个码点但需要两个 UTF-16 码元，而 `length` 是码元数 → 第二次迭代输出 `(2)`。）

> [!note] 副作用：字符串转字符数组的习惯写法要改
>
> | 写法 | 结果 |
> |---|---|
> | **ES2015 之前惯用** `str.split("")` | 拆成**码元**数组 |
> | **ES2015 起** `Array.from(str)` | 拆成**码点**数组（`Array.from` 见第 11 章：遍历你传的可迭代对象，把每个迭代值加进数组） |
>
> ```javascript
> const charToHex = ch =>
>     "0x" + ch.codePointAt(0).toString(16).toUpperCase().padStart(6, "0");
> const show = array => {
>     console.log(array.map(charToHex));
> };
>  
> const str = ">🙂<";
> show(str.split(""));   // ["0x00003E", "0x00D83D", "0x00DE0A", "0x00003C"]
> show(Array.from(str)); // ["0x00003E", "0x01F60A", "0x00003C"]
> ```

> [!warning] 但 `Array.from(str)` 仍会**拆散组合成一个字素的多个码点**
> 天城文 "ni"（基础字符 + 变音符，人眼看作**一个字素**）用码点拆分**依然会被分开**。
> 原文例子：**天城文的 "Devanagari" 这个词有 5 个感知字素，但即使 `Array.from` 也会得到 8 个码点的数组。**
> 更精细的算法需要利用 Unicode 数据库中"哪些码点会**扩展**（extend）一个字素"的信息，**而字符串迭代并不尝试做到那个精细程度**。

### New String Methods（p294）

#### String.prototype.repeat（p294）

```javascript
console.log("n".repeat(3)); // nnn
```

| 参数 | 结果 |
|---|---|
| `0` 或 `NaN` | 返回**空字符串** |
| **小于 0**，或 **`Infinity`**（正负皆可） | **报错** |

#### String.prototype.startsWith, endsWith（p294）

```javascript
console.log("testing".startsWith("test")); // true
console.log("testing".endsWith("ing"));    // true
console.log("testing".endsWith("foo"));    // false
```

| 要点 | 说明 |
|---|---|
| 空子串 | 传空字符串**恒为 `true`**（`"foo".startsWith("")`） |
| `startsWith` 的第二个参数 | **起始索引**，把字符串当作从该索引处开始 |
| `endsWith` 的第二个参数 | **结束索引**，把字符串当作在该索引处结束 |
| 索引 ≥ 长度 | `startsWith` 结果为 `false`（子串非空时），因为那个位置之后没有任何内容可匹配 |
| 索引 = 0 | `endsWith` 结果为 `false`（子串非空时），因为被查找的字符串**相当于空串** |
| 大小写 | **恒为大小写敏感** |

```javascript
console.log("now testing".startsWith("test"));    // false
console.log("now testing".startsWith("test", 4)); // true
// Index 4 ------^

console.log("now testing".endsWith("test"));    // false
console.log("now testing".endsWith("test", 8)); // true
// Index 8 ----------^
```

> [!warning] 传正则会报错（有意为之）
> 在 **ES2015–ES2020（写作时）**，`startsWith` / `endsWith` 被**要求在你传入正则表达式而非字符串时抛出错误**。
> 目的：**防止各实现自行定义正则的额外行为**，以便**后续版本的规范来定义**该行为。

#### String.prototype.includes（p295）

```javascript
console.log("testing".includes("test"));     // true
console.log("testing".includes("test", 1));  // false
```

- 第二个调用返回 `false`，因为**从索引 1 开始检查**，跳过了开头的 `t`（相当于检查 `"esting"`）。
- 传**空子串**结果为 `true`。
- 与 `startsWith`/`endsWith` 一样：传入**负数索引、无穷索引**，或传入**正则而非字符串**，都会**报错**（同样是为将来规范留出空间）。

#### String.prototype.padStart, padEnd（p295）

**ES2017** 加入标准库：

```javascript
const s = "example";
console.log(`|${s.padStart(10)}|`);
// => "|   example|"
console.log(`|${s.padEnd(10)}|`);
// => "|example   |"
```

| 要点 | 说明 |
|---|---|
| 第一个参数 | **结果字符串的总长度**（**不是**要填充的数量） |
| 第二个参数（可选） | 用于填充的字符串，**默认是一个空格** |
| 填充串长度 > 1 | **按需重复和/或截断** |

```javascript
const s = "example";
console.log(`|${s.padStart(10, "-")}|`);
// => "|---example|"
console.log(`|${s.padEnd(10, "-")}|`);
// => "|example---|"
console.log(`|${s.padStart(10, "-*")}|`);
// => "|-*-example|"
console.log(`|${s.padEnd(10, "-*")}|`);
// => "|example-*-|"
console.log(`|${s.padStart(14, "...oooOOO")}|`);
// => "|...oooOexample|"
```

> [!note] 为什么叫 Start/End 而不是 Left/Right
> **TC39** 决定用 "start" / "end"，是为了**避免在从右向左（RTL）语言语境（如现代希伯来语、阿拉伯语）中造成混淆**。

#### String.prototype.trimStart, trimEnd（p296）

**ES2019** 加入：

```javascript
const s = "    testing    ";
const startTrimmed = s.trimStart();
const endTrimmed = s.trimEnd();
console.log(`|${startTrimmed}|`);
// => |testing    |
console.log(`|${endTrimmed}|`);
// => |    testing|
```

> [!info] 命名背后的历史（p296，有趣且值得记）
> 1. ES2015 给字符串加了 `trim` 后，**多数 JS 引擎（最终所有主流引擎）也都加了 `trimLeft` / `trimRight`**，尽管它们**不在规范里**。
> 2. 标准化时，**TC39** 决定用 **`trimStart` / `trimEnd`** 而不是 `trimLeft` / `trimRight`，**以与 ES2017 的 `padStart` / `padEnd` 保持一致**。
> 3. 但 **`trimLeft` / `trimRight` 作为 `trimStart` / `trimEnd` 的别名被列入 Annex B**（Additional ECMAScript Features for Web Browsers）。

### Updates to the match, split, search, and replace Methods（p297）

**ES2015 把 `match` / `split` / `search` / `replace` 变得更通用**：

| | ES2015 之前 | ES2015 起 |
|---|---|---|
| `match` / `search` | **必须**给正则，或给一个它们能转成正则的字符串 | 可以给**你自己的对象** |
| `split` / `replace` | 给正则就用正则，否则把参数**强制转成字符串** | 同上 |

**机制**：这些方法会查找你传入对象上的**特定 well-known `[[Symbol]]` 方法**（第 5 章学过）：

| 字符串方法 | 查找的 Symbol |
|---|---|
| `match` | **`Symbol.match`** |
| `split` | **`Symbol.split`** |
| `search` | **`Symbol.search`** |
| `replace` | **`Symbol.replace`** |

若传入对象有相应方法，字符串方法就**把字符串传给它并直接返回其结果**——即**委派给你的对象**。

**`split` 的概念实现（略去细节）**：

```javascript
// In String.prototype
split(separator) {
    if (separator !== undefined && separator !== null) {
        if (separator[Symbol.split] !== undefined) {
            return separator[Symbol.split](this);
        }
    }
    const s = String(separator);
    const a = [];
    // ...split the string on `s`, adding to `a`...
    return a;
}
```

> [!note] 正则为什么还能用？
> 因为**正则表达式现在也有了 `Symbol.split` 方法**，`String.prototype.split` 就委派给它了。

**清单 10-7 `non-regex-replacer.js` —— 用 `{{token}}` 形式的自定义替换器**：

```javascript
// Defining the token replacer with configurable token matching
class Replacer {
    constructor(rexTokenMatcher = /\{\{([^}]+)\}\}/g) {
        this.rexTokenMatcher = rexTokenMatcher;
    }
 
    [Symbol.replace](str, replaceValue) {
        str = String(str);
        return str.replace(
            this.rexTokenMatcher,
            (_, token) => replaceValue[token] || ""
        );
    }
}
Replacer.default = new Replacer();
 
// Using the default token replacer with `replace`
const str = "Hello, my name is {{name}} and I'm {{age}}.";
const replaced = str.replace(Replacer.default, {
    name: "María Gonzales",
    age: 32
});
console.log(replaced); // "Hello, my name is María Gonzales and I'm 32."
 
// Using a custom token
const str2 = "Hello, my name is <name> and I'm <age>.";
const replacer = new Replacer(/<([^>]+)>/g) ;
const replaced2 = str2.replace(replacer, {
    name: "Joe Bloggs",
    age: 45
});
console.log(replaced2); // "Hello, my name is Joe Bloggs and I'm 45."
```

> [!note] 关键观察
> `String` 的 `replace` **调用了 `Replacer` 的 `Symbol.replace` 方法** —— 它不再是"只接受 `RegExp` 实例或字符串"了。`match` / `split` / `search` 同理。

### Old Habits to New（p298）

#### Use Template Literals Instead of String Concatenation (Where Appropriate)（p298）

```javascript
// Old habit: Using string concatenation to build strings from in-scope variables:
const formatUserName = user => {
    return user.firstName + " " + user.lastName + " (" + user.handle + ")";
};
```

```javascript
// New habit: It's probably a matter of style, but you can use a template literal instead:
const formatUserName = user => {
    return `${user.firstName} ${user.lastName} (${user.handle})`;
};
```

> [!note] "永远用模板字面量代替字符串字面量"可行吗？
> 有些人正在考虑这么做，但**并非到处都行**——仍有几处**只允许字符串字面量**。作者列出的"大头"有三个：
> 1. **对象初始化器里的带引号属性名**（可以改用**计算属性名**，第 5 章）；
> 2. **静态 `import`/`export` 的模块说明符**（第 13 章）；
> 3. **`"use strict"`**。
> 除此之外，**几乎任何你过去用字符串字面量的地方都可以用模板字面量**。

#### Use Tag Functions and Template Literals for DSLs Instead of Custom Placeholder Mechanisms（p299）

| | 做法 |
|---|---|
| **Old habit** | 造 DSL 时自己发明占位符机制 |
| **New habit** | 在合适的地方，用**标签函数 + 模板字面量**，直接享用模板自带的**替换求值**能力 |

#### Use String Iterators（p299）

```javascript
// Old habit: Accessing characters in strings by index:
const str = "testing";
for (let i = 0; i < str.length; ++i) {
    console.log(str[i]);
}
```

```javascript
// New habit: If you want to treat the string as a series of code points
// rather than code units, consider using codePointAt or for-of or other
// Unicode-aware features:
const str = "testing";
for (const ch of str) {
    console.log(ch);
}
```

> [!question] 第 10 章自测
> 1. 无标签模板字面量里，替换表达式的结果不是字符串会怎样？标签函数里呢？
> 2. `template` 数组的 `raw` 属性是什么？`template` 长度与 `values` 长度的关系？
> 3. ES2015–ES2017 与 ES2018 对模板字面量里的**非法转义序列**分别怎么处理？
> 4. `String.raw` 有哪两类用途？从别的标签函数里调用它时用什么调用语法？
> 5. 以反引号开头的行对依赖 ASI 的代码有什么隐患？
> 6. JS 字符串到底是什么序列？它如何处理非法代理对？
> 7. `codePointAt(i)` 的 `i` 是码点索引还是码元索引？`for-of` 遍历字符串时按什么遍历？
> 8. 四种规范化形式（NFD/NFC/NFKD/NFKC）分别是什么？默认值是哪个？兼容规范化有什么危险？
> 9. `str.split("")` 与 `Array.from(str)` 的区别是什么？`Array.from` 仍有什么局限？
> 10. `startsWith`/`endsWith`/`includes` 传入正则会怎样？为什么规范要这么规定？
> 11. `padStart(10, "-*")` 的第一个参数含义是什么？为什么叫 start/end 而不是 left/right？
> 12. `trimLeft`/`trimRight` 与 `trimStart`/`trimEnd` 是什么关系？
> 13. 想让自定义对象能被 `str.replace(obj, ...)` 使用，需要实现什么？

---

## 第 11 章 New Array Features, Typed Arrays（p301）

> [!abstract] 本章主线
> 两大部分：**① 数组新方法**（`Array.of` / `Array.from` / `keys` / `values` / `entries` / `copyWithin` / `find` / `findIndex` / `fill` / `includes` / `flat` / `flatMap` + 稳定排序）→ **② 定型数组**（真正的数组：`ArrayBuffer` + 11 种 typed array + `DataView`）。
> 版本分布：**ES2015 为主**，另有 ES2016（`includes`）、ES2019（`flat` / `flatMap` / **稳定排序**）、ES2020（`BigInt64Array` / `BigUint64Array`）。

> [!note] 术语约定（作者特意说明，p301）
> 数组内容的两种叫法：**"elements"** 与 **"entries"**。虽然 "elements" 可能更常用，但**本书统一用 "entries"**，两个理由：
> 1. 避免与 **DOM element** 混淆；
> 2. **`entries` 正是数组上那个返回条目迭代器的方法名**。
> 你在 JS 规范的大部分地方会听到 "elements"；标准 API 里 **typed array 的 `BYTES_PER_ELEMENT`** 是唯一用到 "element" 的地方。

### What's in This Chapter（p301）

| 覆盖项 |
|---|
| New array features |
| Typed arrays |
| `DataView` objects |

代码下载：<https://thenewtoys.dev/bookcode> 或 <https://www.wiley.com/go/javascript-newtoys>。

### New Array Methods（p302）

> [!note] 版本来源
> **ES2015（主要）+ ES2016 + ES2019** 新增了一批数组方法，既包括**创建数组**的，也包括**访问与修改内容**的。

#### Array.of（p302）

```
arrayObject = Array.of(value0[, value1[, ... ]])
```

```javascript
const a = Array.of("one", "two", "three");
console.log(a); // ["one", "two", "three"]
```

> [!question] 看起来没必要？直接用数组初始化器不就行了？
> **对数组子类来说很有必要——子类没有字面量形式**：
> ```javascript
> class MyArray extends Array {
>     niftyMethod() {
>         // ...do something nifty...
>     }
> }
> const a = MyArray.of("one", "two", "three");
> console.log(a instanceof MyArray); // true
> console.log(a); // ["one", "two", "three"]
> ```
> 因为（第 4 章）`MyArray` 函数的原型是 `Array` 函数，所以 **`MyArray.of` 继承自 `Array`**。而 **`Array.of` 会检查调用它的 `this`**：如果是构造器，就用该构造器创建新数组（若 `this` 不是构造器，则默认用 `Array`）。**所以你无需覆写 `of`，`MyArray.of` 就会创建 `MyArray` 的实例。**

#### Array.from（p302）

```
arrayObject = Array.from(items[, mapFn[, thisArg]])
```

| 特性 | 说明 |
|---|---|
| 第一个参数 | 任何 **iterable** 或 **array-like** 对象 |
| `null` / `undefined` | **抛错** |
| 其他非 iterable 且非 array-like 的值 | 返回**空数组** |
| 第二个参数 `mapFn` | 对每个值应用的**映射函数** |
| 第三个参数 `thisArg` | 决定调用 `mapFn` 时 `this` 的值 |

> [!info] array-like 的定义（脚注 1）
> **任何有 `length` 属性、且其"条目"是名为 `0` 到 `length - 1` 范围内整数的规范字符串形式的属性的对象。**

```javascript
// 从字符串（按码点，见第 10 章）
const str = "123";
const a = Array.from(str);
console.log(a); // ["1", "2", "3"]

// 从 array-like 对象
const a = Array.from({length: 2, "0": "one", "1": "two"});
console.log(a); // ["one", "two"]

// 带 mapFn
const str = "0123456789";
const a = Array.from(str, Number);
console.log(a); // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

**映射函数签名：`mapFn(value, index)`**。与 `Array.prototype.map` 的回调有**两点不同**（必记）：

| # | 差异 |
|---|---|
| 1 | **`Array.from` 的映射回调收不到 `map` 回调的第三个参数（被映射的源对象）**。曾讨论过是否加入，但因为当源是 **iterable** 时对它做索引访问没意义、不太好使，做 `from` 的团队决定**不加入** |
| 2 | **`map` 只为源数组中"存在"的条目调用回调**（跳过稀疏数组的空洞）；而 **`from` 处理 array-like 对象时，对 `0` 到 `length - 1`（含）的每个索引都调用回调**，即使该索引没有对应条目 |

> [!warning] 经典 `parseInt` 陷阱同样适用于 `Array.from` 的映射函数
> ```javascript
> const str = "987654321";
> const a = Array.from(str, parseInt);
> console.log(a); // [9, NaN, NaN, NaN, NaN, 4, 3, 2, 1]
> ```
> `parseInt` 接受两个参数，第二个是 **radix（进制）**；把 index 当 radix 传进去就乱套了。
> - 第一个（`index` = 0）成功：传 radix `0` 时 `parseInt` 会**忽略**它；
> - 第二个失败：`1` 是**非法 radix**；
> - 第三个失败：`2` 是合法 radix（二进制），但数字 `"7"` **在二进制里不合法**。
>
> 修法（而且用 `parseInt` 时你本来就该显式写 radix）：
> ```javascript
> const a = Array.from(str, digit => parseInt(digit, 10));
> console.log(a); // [9, 8, 7, 6, 5, 4, 3, 2, 1]
> ```

**另一个用例：造"范围数组"**

```javascript
const a = Array.from({length: 100}, (_, index) => index);
// Or: const a = Array.from(Array(100), (_, index) => index);
console.log(a); // [0, 1, 2, 3, ... 99]
```

> [!note] 原理与脚注
> `{length: 100}` 与 `Array(100)` 都创建"有值为 100 的 `length` 属性"的对象（前者是普通对象，后者是**稀疏数组**）。`Array.from` 对 `0`–`99`（含）的每个索引调用映射回调，**第一个参数传 `undefined`**（示例里用 `_` 接收；**单个下划线在 JS 中是合法标识符**，常用来命名不使用的参数），第二个传索引。
> 泛化成 `rangeArray`：
> ```javascript
> function rangeArray(start, end, step = 1) {
>     return Array.from(
>         {length: Math.floor(Math.abs(end - start) / Math.abs(step))},
>         (_, i) => start + (i * step)
>     );
> }
>  
> console.log(rangeArray(0, 5));      // [0, 1, 2, 3, 4]
> console.log(rangeArray(6, 11));     // [6, 7, 8, 9, 10]
> console.log(rangeArray(10, 20, 2)); // [10, 12, 14, 16, 18]
> console.log(rangeArray(4, -1, -1)); // [4, 3, 2, 1, 0]
> ```

**`thisArg` 的用法**：

```javascript
const array = Array.from(Array(100), example.method, example);
```

#### Array.prototype.keys（p304）

```
keysIterator = theArray.keys()
```

```javascript
const a = ["one", "two", "three"];
for (const index of a.keys()) {
    console.log(index);
}
// 输出 0，然后 1，然后 2
```

| 要点 | 说明 |
|---|---|
| 返回**迭代器**，**不是数组** | — |
| 返回的值是**数字** | 尽管数组条目的名字技术上**是字符串**（传统数组并非真数组，见第 5 章「Property Order」） |
| **稀疏数组也返回全部索引** | `0 <= n < length` 范围内的所有索引值都会被返回 |
| **不包含**非数组索引的可枚举属性名 | — |

**与 `Object.keys(someArray)` 的对比（必考）**：

| 行为 | `a.keys()` 迭代器 | `Object.keys(a)` |
|---|---|---|
| 返回类型 | 迭代器 | **数组** |
| 索引形式 | **数字** | **字符串** |
| 稀疏数组的空洞索引 | **包含** | **省略** |
| 其他自有可枚举属性名 | **不包含** | **包含** |

```javascript
const a = [, "x", , , "y"];
for (const index of a.keys()) {
    console.log(index, index in a ? "present" : "absent");
}
// 0 "absent"
// 1 "present"
// 2 "absent"
// 3 "absent"
// 4 "present"
```

#### Array.prototype.values（p305）

```
valuesIterator = theArray.values()
```

- 与 `keys` 一样，但迭代的是**值**。**它与从数组本身直接得到的迭代器是同一个。**

```javascript
const a = ["one", "two", "three"];
for (const index of a.values()) {
    console.log(index);
}
// "one", "two", "three"
```

```javascript
const a = [, "x", , , "y"];
for (const value of a.values()) {
    console.log(value);
}
// undefined
// "x"
// undefined
// undefined
// "y"
```

> [!warning] 从 `values` 拿到 `undefined` 时**你无法区分**
> 它既可能是"数组里真有一个值为 `undefined` 的条目"，也可能是"稀疏数组的一个空洞"。**如果你需要区分，别用 `values`**（可以改用 `entries`，见下节）。

#### Array.prototype.entries（p306）

```
entriesIterator = theArray.entries()
```

```javascript
const a = ["one", "two", "three"];
for (const entry of a.entries()) {
    console.log(entry);
}
// [0, "one"]
// [1, "two"]
// [2, "three"]
```

**常用解构（第 7 章）**：

```javascript
const a = ["one", "two", "three"];
for (const [index, value] of a.entries()) {
    console.log(index, value);
}
// 0 "one"
// 1 "two"
// 2 "three"
```

**`entries` 能区分"空洞"与"真正的 `undefined`"**（前提是你能访问原数组）：

```javascript
const a = [, undefined, , , "y"];
for (const [index, value] of a.entries()) {
    console.log(index, value, index in a ? "present" : "absent");
}
// 0 undefined "absent"
// 1 undefined "present"   ← 这个是真实存在的条目
// 2 undefined "absent"
// 3 undefined "absent"
// 4 "y" "present"
```

> [!warning] 但如果迭代器的消费者**拿不到原数组**，就无法区分了
> 因为 `entries` 给出的 `[index, value]` 数组**对稀疏位置也总是同时有 index 和 value**。

#### Array.prototype.copyWithin（p307）

```
obj = theArray.copyWithin(target, start[, end])
```

| 参数 | 说明 |
|---|---|
| `target` | **目标索引**（把复制来的条目放到哪里） |
| `start` | **源起始索引** |
| `end`（可选） | **源结束索引（不含）**，默认为数组长度 |
| 负数参数 | 用作**从数组末尾算起的偏移**：长度 6 的数组里 `start = -2` 等于 `start = 4` |
| `start` 的默认值 | 规范**未把 `start` 定义为可选**，但若省略，由于规范解释其值的方式，其**有效值为 0** |

**把后半部分复制到靠前的位置**：

```javascript
const a = ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k"];
console.log("before", a);
a.copyWithin(2, 8);
console.log("after ", a);
// before ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k"]
// after  ["a", "b", "i", "j", "k", "f", "g", "h", "i", "j", "k"]
```

> [!info] 建议复习原书图表：第 308 页 - 图 11-1
> 核心结论：**`copyWithin` 是"覆盖"而非"插入"**——索引 2-4 上原有的条目被复制来的值**覆盖**掉了，数组长度不变。

**把靠前的部分复制到靠后的位置**：

```javascript
const a = ["a", "b", "c", "d", "e", "f", "g"];
console.log("before", a);
a.copyWithin(4, 2);
console.log("after ", a);
// before ["a", "b", "c", "d", "e", "f", "g"]
// after  ["a", "b", "c", "d", "c", "d", "e"]
```

> [!info] 建议复习原书图表：第 308 页 - 图 11-2
> 核心结论有两条：**① 复制不是朴素的前进式 for 循环**——否则会自己踩自己（把 `"c"` 覆盖到 `"e"` 上，随后又把那个复制来的 `"c"` 当成源去写最后一格）；`copyWithin` **保证被复制的条目是操作开始前的值**。**② 复制不会延长数组**——没有 `end` 参数时默认到数组末尾，所以 `"f"`/`"g"` 没被复制（复制它们会让数组变长），图 11-2 里虽然圈了 5 个源条目，实际只复制了 3 个。

> [!note] 为什么数组要有这个"很专门"的方法？
> 它是**图形应用里的常见操作**。之所以出现在 `Array` 上，**主要是因为定型数组有它**（定型数组用于图形运算等）。**TC39** 决定**让数组与定型数组的 API 尽可能保持一致**。

**稀疏数组的怪癖：`copyWithin` 会"复制空洞"** —— 做法是**删除**目标位置上本该复制到的那个条目：

```javascript
function arrayString(a) {
    return Array.from(a.keys(), key => {
        return key in a ? a[key] : "*gap*";
    }).join(", ");
}
const a = ["a", "b", "c", "d", , "f", "g"];
console.log("before", arrayString(a));
a.copyWithin(1, 3);
console.log("after ", arrayString(a));
// before a, b, c, d, *gap*, f, g
// after  a, d, *gap*, f, g, f, g
```

（索引 4 的空洞被复制到索引 2；后来索引 6 的值被复制进索引 4，那个空洞才被填上。**定型数组永不稀疏**，所以这个怪癖与定型数组无关。）

> [!info] `copyWithin` 的返回值细节（p307 inset，严格来说不完全是"返回被调用的数组"）
> 它取调用时的 **`this` 值**，若不是对象则**转换成对象**，做完工作后**返回那个对象**。
> - 正常情况：在数组上调 → `this` 是该数组 → 返回该数组；
> - 若用 `call`/`apply` 把 `this` 设成 **array-like 对象** → 返回**那个 array-like 对象**，不是数组；
> - 若 `this` 是**基本类型** → 转成对象后返回该对象（除非因为无法完成你请求的复制而抛错）。

#### Array.prototype.find（p309）

```
result = theArray.find(predicateFn[, thisArg])
```

```javascript
const a = [1, 2, 3, 4, 5, 6];
const firstEven = a.find(value => value % 2 == 0);
console.log(firstEven); // 2
```

| 要点 | 说明 |
|---|---|
| 谓词函数参数 | **三个**（与 `forEach`/`map`/`some` 相同）：**值、索引、被调用的对象引用**（通常是数组） |
| 何时停止 | 谓词**第一次返回 truthy 值**时停止，**不再访问后续条目** |
| 找不到 / 空数组 | 返回 **`undefined`**（空数组时谓词根本不会被调用） |
| `thisArg` | 可选，作为谓词调用时的 `this` |

```javascript
const x = [].find(value => true);
console.log(x);         // undefined
```

**在 `find` 过程中修改数组**（不推荐，但**结果是有明确定义的**）：**将被访问的条目范围在 `find` 开始循环之前就已确定**；而**某个条目使用的值是该条目被访问时的值**（不会预先存下来）。因此：

| 操作 | 结果 |
|---|---|
| 末尾**新增**条目 | **不会被访问** |
| 修改**已访问过**的条目 | **不会被再次访问** |
| 修改**尚未访问**的条目 | 访问时使用其**新值** |
| **删除**条目使长度变短 | 末尾的空洞**会被访问**，值为 `undefined` |

```javascript
const a = ["one", "two", "three"];
const x = a.find((value, index) => {
    console.log(`Visiting index ${index}: ${value}`);
    if (index === 0) {
        a[2] = a[2].toUpperCase();
    } else if (index === 1) {
        a.push("four");
    }
    return value === "four";
});
console.log(x);
// Visiting index 0: one
// Visiting index 1: two
// Visiting index 2: THREE
// undefined
```

（"four" 没被访问到，因为它在 `find` 启动时确定的范围之外；`"THREE"` 是大写，因为它在被访问之前就被改了；最终 `find` 返回 `undefined`，因为谓词从未返回 truthy。）

#### Array.prototype.findIndex（p311）

```
result = theArray.findIndex(predicateFn[, thisArg])
```

- **与 `find` 完全一样**，只是返回**条目的索引**而非值；找不到时返回 **`-1`**。

```javascript
const a = [1, 2, 3, 4, 5, 6];
const firstEven = a.findIndex(value => value % 2 == 0);
console.log(firstEven); // 1 -- the first even value is the number 2 at index 1
```

> [!note] 其余全部相同
> 谓词同样收到三个参数；访问范围同样预先确定；访问到的值同样是"被访问时的值"；缩短数组同样会在末尾访问空洞；**空数组上调用恒返回 `-1`**。

#### Array.prototype.fill（p311）

```
obj = theArray.fill(value[, start[, end]])
```

- 用给定值填充数组（或 array-like 对象）；`start` 默认 **0**，`end`（**不含**）默认 **length**；负数参数同样按"从末尾算起的偏移"处理。
- 返回值规则与 `copyWithin` 相同（见前面的 inset）。

```javascript
const a = Array(5).fill(42);
console.log(a); // [42, 42, 42, 42, 42]
```

##### Common Pitfall: Using an Object As the Fill Value（p311）

> [!warning] `fill` 填的是**同一个值**，不是"每次求值一次"
> 效果相当于：
> ```javascript
> const a = Array(5);
> const value = 42;
> for (let i = 0; i < a.length; ++i) {
>     a[i] = value;
> }
> console.log(a); // [42, 42, 42, 42, 42]
> ```

```javascript
const a = Array(2).fill({});
a[0].name = "Joe";
a[1].name = "Bob";
console.log(a[0].name);   // "Bob"  ← 如果你答对了，很好！
```

**原因**：`Array(2).fill({})` 把**同一个对象**放进两个条目（不是填进一堆各自不同的对象）→ `a[0]` 与 `a[1]` **引用同一对象** → 后一次赋值覆盖了前一次。

**想要"每个条目一个独立对象"** —— `Array.fill` 不是合适的工具，用 **`Array.from` 的映射回调**：

```javascript
const a = Array.from({length: 2}, () => ({}));
a[0].name = "Joe";
a[1].name = "Bob";
console.log(a[0].name); // Joe
```

**非要用 `Array.fill` 也行 —— 先 `fill` 再 `map`**：

```javascript
const a = Array(2).fill().map(() => ({}));
a[0].name = "Joe";
a[1].name = "Bob";
console.log(a[0].name); // Joe
```

> [!note] 为什么必须先 `fill()`
> 因为 **`map` 不访问不存在的条目**，而 `Array(2)` 创建的是"length = 2 但没有任何条目"的数组。`fill()`（不传值 → 填 `undefined`）先把条目造出来。

#### Array.prototype.includes（p312）

```
result = theArray.includes(value[, start])
```

- **ES2016** 加入。依据规范定义的 **SameValueZero** 算法判断给定值是否存在；`start` 可选（负数按末尾偏移处理）。

```javascript
const a = ["one", "two", "three"];
console.log(a.includes("two"));     // true
console.log(a.includes("four"));    // false
console.log(a.includes("one", 2));  // false, "one" is before index 2
```

> [!warning] 常见误解：`includes(v)` ≠ `indexOf(v) !== -1`
> | | 比较算法 | `NaN` |
> |---|---|---|
> | `indexOf` | **Strict Equality Comparison**（同 `===`） | **`NaN !== NaN`** |
> | `includes` | **SameValueZero**（ES2015 新增） | **`NaN` 等于自身** |
>
> ```javascript
> const a = [NaN];
> console.log(a.indexOf(NaN) !== -1); // false
> console.log(a.includes(NaN));       // true
> ```
> 除 `NaN` 之外，SameValueZero 与严格相等一致 → **`-0` 与 `+0` 相同**，所以 `[-0].includes(0)` 返回 **`true`**。

#### Array.prototype.flat（p313）

**ES2019** 加入。

```javascript
const original = [
    [1, 2, 3],
    4,
    5,
    [6, 7, 8]
];
const flattened = original.flat();
console.log(flattened);
// => [1, 2, 3, 4, 5, 6, 7, 8]
```

| 要点 | 说明 |
|---|---|
| 替代的老写法 | `[].concat.apply([], original)` 或 `Array.prototype.concat.apply([], original)` |
| 效率 | **更高**（通常无关紧要）—— 因为它**不创建并丢弃临时数组** |
| **不检查 `Symbol.isConcatSpreadable`** | 若你有设了 `Symbol.isConcatSpreadable = true` 的 array-like 对象，`concat` 会展开它而 **`flat` 不会**；**`flat` 只展开真正的数组**。想要那种行为就继续用 `concat`（可配合 spread：`[].concat(...original)`）。详见第 17 章 |
| 默认深度 | **只展开一层**（同 `concat`） |

```javascript
const original = [
    [1, 2, 3],
    [
        [4, 5, 6],
        [7, 8, 9]
    ]
];
const flattened = original.flat();
console.log(flattened);
// => [1, 2, 3, [4, 5, 6], [7, 8, 9]];
```

**`depth` 参数**：`1`（默认）= 一层，`2` = 两层…… **`Infinity` = 完全展开，无论多深**。

```javascript
const flattened = original.flat(Infinity);
console.log(flattened);
// => ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j"]
```

#### Array.prototype.flatMap（p314）

**ES2019** 加入。与 `flat` 的差别：**先把每个值过一个映射函数**，再展开，**且只展开一层**。

```javascript
const original = [1, 2, 3, 4];
const flattened = original.flatMap(e => e === 3 ? ["3a", "3b", "3c"] : e);
console.log(flattened);
// => [1, 2, "3a", "3b", "3c", 4]
```

**等价于先 `map` 后 `flat`**（默认一层）：

```javascript
const flattened = original.map(e => e === 3 ? ["3a", "3b", "3c"] : e).flat();
// => [1, 2, "3a", "3b", "3c", 4]
```

> [!note] 唯一的功能差异
> **`flatMap` 只遍历数组一次，而不是两次。**

### Iteration, Spread, Destructuring（p314）

ES2015 给数组的其他特性，在本书别处讲过：

| 特性 | 章节 |
|---|---|
| 数组变得**可迭代** | 第 6 章 |
| 数组字面量可用 **spread** 记法 | 第 6 章 |
| 数组参与**解构** | 第 7 章 |

### Stable Array Sort（p314）

> [!warning] 重要变更：**ES2019 起 `sort` 必须是稳定排序**
> **ES2019 之前**，规范把 `Array.prototype.sort` 的算法定义为"**不一定稳定**"——即**若两个条目比较结果相等，它们在结果数组中的相对位置可能被调换**。（定型数组如 `Int32Array` 同样如此。）
> **ES2019 起**，实现**被要求实现稳定排序**（普通数组与定型数组都算）。

```javascript
const a = ["b", "B", "a", "A", "c", "C"];
a.sort((left, right) => left.toLowerCase().localeCompare(right.toLowerCase()));
console.log(a);
```

**旧定义下允许的结果（8 种之一）**：

```
["a", "A", "b", "B", "c", "C"] - Equal entries weren't swapped (stable)
["A", "a", "B", "b", "C", "c"] - All equal entries were swapped (unstable)
["a", "A", "b", "B", "C", "c"] - Some equal entries were swapped (unstable)
["a", "A", "B", "b", "c", "C"] - "
["a", "A", "B", "b", "C", "c"] - "
["A", "a", "b", "B", "c", "C"] - "
["A", "a", "b", "B", "C", "c"] - "
["A", "a", "B", "b", "c", "C"] - "
```

**ES2019 起**：实现必须**一致地只产出第一个结果**——`"a"` 必须在 `"A"` 之前（因为排序前就是如此），`"b"` 在 `"B"` 之前，`"c"` 在 `"C"` 之前。

### Typed Arrays（p315）

#### Overview（p315）

> [!note] 传统 JS 数组**不是**真正的数组
> 计算机科学意义上的数组 = **一块连续（all in a row）内存，划分为固定大小的单元**。而 JS 传统数组**只是对象**，加上：
> - 对符合规范"array index"定义的属性名的特殊处理（脚注 3：**规范数字形式的字符串，转换成 `0 <= n < 2³² − 1` 范围内的整数**）；
> - 特殊的 `length` 属性；
> - 方括号字面量记法；
> - 从 `Array.prototype` 继承的方法。
>
> 当然，引擎**在不与规范冲突的地方可以自由优化（而且它们确实这么做了）**。

**为什么需要真数组**：读/写文件、与图形或数学 API 互操作。**ES2015 因此加入了定型数组。**

**定型数组与传统数组的 8 点差异（必背）**：

| # | 差异 |
|---|---|
| 1 | 条目值**永远是基本数值类型**：8 位整数、32 位浮点数等 |
| 2 | **所有值同类型**（取决于数组类型：`Uint8Array`、`Float32Array` 等） |
| 3 | **定长**：构造后**不能改变长度**（脚注 4：第 16 章会讲到一处小小的例外） |
| 4 | 值存放在**连续的内存缓冲区**中，按指定的二进制格式 |
| 5 | **不能稀疏**（不能有空洞）——传统数组可以：`const a = []; a[9] = "nine";` 后只有索引 9 有条目，`8 in a` 为 `false`。**定型数组做不到** |
| 6 | **可以与其他定型数组共享内存**（底层数据缓冲区），**即使类型不同** |
| 7 | 数据缓冲区**可以在线程间转移甚至共享**（浏览器 web worker、Node.js worker threads）—— 第 16 章 |
| 8 | 读写条目值时**总有某种转换**（**唯一例外：`Float64Array` 用数字时无需转换**，因为 JS 的数字就是 Float64） |

> [!info] 建议复习原书图表：第 316–317 页 - 表 11-1（The Eleven Typed Arrays）
> 核心结论：**定型数组共 11 种，按"元素位数 × 有无符号 × 整型/浮点"正交划分，条目大小从 1 字节到 8 字节**；`BigInt64Array` / `BigUint64Array` 是 **ES2020** 新增（见第 17 章）。完整表如下：
>
> | 名称（= 全局构造器名） | 值类型 | 条目大小（字节） | 转换操作 | 说明 |
> |---|---|---|---|---|
> | `Int8Array` | Int8 | 1 | `ToInt8` | 8 位二进制补码有符号整数 |
> | `Uint8Array` | Uint8 | 1 | `ToUint8` | 8 位无符号整数 |
> | `Uint8ClampedArray` | Uint8C | 1 | `ToUint8Clamp` | 8 位无符号整数（**钳制转换**） |
> | `Int16Array` | Int16 | 2 | `ToInt16` | 16 位二进制补码有符号整数 |
> | `Uint16Array` | Uint16 | 2 | `ToUint16` | 16 位无符号整数 |
> | `Int32Array` | Int32 | 4 | `ToInt32` | 32 位二进制补码有符号整数 |
> | `Uint32Array` | Uint32 | 4 | `ToUint32` | 32 位无符号整数 |
> | `Float32Array` | Float32 | 4 | 见脚注 5 | 32 位 IEEE-754 二进制浮点 |
> | `Float64Array` | Float64 / "number" | 8 | **（无需转换）** | 64 位 IEEE-754 二进制浮点 |
> | `BigInt64Array` | BigInt64 | 8 | `ToBigInt64` | **ES2020 新增**，见第 17 章 |
> | `BigUint64Array` | BigUint64 | 8 | `ToBigUint64` | **ES2020 新增**，见第 17 章 |
>
> 脚注 5：数字转 Float32 使用 **IEEE-754-2008 规范**中"64 位二进制值转 32 位二进制值"的规则，舍入模式为 **"round to nearest, ties to even"（就近舍入，平局取偶）**。

**定型数组不只是"带指针的原始数据块"** —— 它们**也是对象**：有原型、方法、`length`；可以像传统数组那样挂非条目属性；**可迭代**；等等。

#### Basic Use（p317）

> [!note] 定型数组**没有字面量形式**。创建方式：调用构造器，或用构造器的 `of` / `from` 方法。

**构造器形式（用 `%TypedArray%` 占位，如规范那样）**：

| 形式 | 行为 |
|---|---|
| `new %TypedArray%()` | 长度为 0 的数组 |
| `new %TypedArray%(length)` | `length` 个条目，**每个条目初始为 all-bits-off（0）** |
| `new %TypedArray%(object)` | 从给定对象复制值：若对象**有迭代器**就用迭代器，否则**当作 array-like**，用其 `length` 与数组索引属性读内容 |
| `new %TypedArray%(typedArray)` | 从给定定型数组复制值。**不走**该定型数组的迭代器，而是**直接操作底层缓冲区**以提高效率（同类型时可以是**极高效的内存复制**） |
| `new %TypedArray%(buffer[, start[, length]])` | 用给定的 buffer 创建（后面 ArrayBuffer 一节讲） |

```javascript
const a1 = new Int8Array(3);
console.log(a1); // Int8Array(3): [0, 0, 0]
```

**赋值时的转换**（走表 11-1 里的转换函数）：

```javascript
const a1 = new Int8Array(3);
a1[0] = 1;
a1[1] = "2"; // Note the string
a1[2] = 3;
console.log(a1); // Int8Array(3): [1, 2, 3] – note 2 is a number
```

**`of` 与 `from`**：

```javascript
// Using `of`:
const a2 = Int8Array.of(1, 2, "3");
console.log(a2); // Int8Array(3): [1, 2, 3] – "3" was converted to 3
// Using `from` with an array-like object:
const a3 = Int8Array.from({length: 3, 0: 1, 1: "2"});
console.log(a3); // Int8Array(3): [1, 2, 0] – undefined was converted to 0
// Using `from` with an array:
const a4 = Int8Array.from([1, 2, 3]);
console.log(a4); // Int8Array(3): [1, 2, 3]
```

> [!note] `a3` 里为什么最后是 `0`
> array-like 对象 `length` 为 3，但**没有 `"2"` 属性** → `from` 读到 `undefined` → 用 `Int8Array` 的转换操作把 `undefined` 转成 **`0`**。

#### Value Conversion Details（p318）

> [!warning] 核心原则：**转换永远产出一个值，而不是在无法转换时抛异常**
> 例如把字符串 `"foo"` 赋给 `Int8Array` 的条目，**该条目被设为 `0`，不会报错**。

**浮点数组（简单）**：

1. 赋给 **Float64** 条目：先按需用常规方式转成标准 JS 数字，然后**原样存储**（因为 JS 数字就是 Float64）。
2. 赋给 **Float32** 条目：先按需转成标准 JS 数字，再按 IEEE-754-2008 规范转成 Float32，舍入模式为 **"round to nearest, ties to even"**。

**整型数组（复杂，5 步）**：

1. 输入值若不是标准 JS 数字，先转成数字。
2. 若第 1 步结果是 **`NaN`、`+0`/`-0`、或负无穷** → 使用 **`0`**，**跳过后续步骤**。
   若结果是**正无穷** → 使用 **`0`**，**除非**数组是 `Uint8ClampedArray`（此时用 **`255`**）；两种情况下都**跳过后续步骤**。
3. **截断小数部分（向零取整）**。
4. 若是 **`Uint8ClampedArray`**，做**范围检查**：小于 0 用 `0`，大于 255 用 `255`，否则原样使用。
5. **否则（非钳制类型）**：
   a) 用**以 2ⁿ 为除数的取模运算**（**不是取余**，见下方 inset）确保值落在该整型条目大小对应的**整体无符号范围**内（n = 位数，如 `Int8Array` 时 n = 8）；
   b) 对于**有符号**条目的数组：若取模结果（恒为零或正数，因为 2ⁿ 是正数）**超出该条目的正数范围**，就**减去 2ⁿ**，用其结果。

> [!info] Modulo vs. Remainder（p319 inset，必懂）
> 定型数组的整数值转换在某一步用的是**取模（modulo）**，这与 **取余运算符 `%`**（尽管常被——错误地——叫做"取模运算符"）**不是同一个运算**。两操作数都为正时二者相同，否则可能不同（取决于你用哪种取模流派）。
> 规范的抽象取模定义：
> > *"x modulo y"（y 必须有限且非零）计算出一个**与 y 同号（或为零）**的值 k，使得 `abs(k) < abs(y)` 且 `x - k = q × y`（q 为某整数）。*
>
> 由于定型数组用的 y 恒为正（如 `Uint8Array` 时 y = 2⁸ = 256），取模结果**恒为落在该条目大小完整无符号范围内的正数**；对有符号数组，再用后续运算把超出该类型正数范围的值变回负数。

```javascript
const a = new Int8Array(1);
a[0] = 25.4;
console.log(a[0]); // 25
a[0] = -25.4;
console.log(a[0]); // -25
```

> [!question] `Uint8Array` 里 `-25.4` 怎么变成 `231` 的？
> ```javascript
> const a = new Uint8Array(1);
> a[0] = -25.4;
> console.log(a[0]); // 231
> ```
> `−25.4` 已是数字（无需转换），**向零截断**得 `−25`，然后取模：
> ```javascript
> const value = -25;
> const max = 256;
> const negative = value < 0;
> const remainder = Math.abs(value) % max;
> const result = negative ? max - remainder : remainder;
> ```
> 走一遍得 **231**。
> **另一种更直接的理解**：**有符号 8 位整数 `−25` 的二进制补码位模式，与无符号 8 位整数 `231` 的位模式完全相同——都是 `11100111`。**规范只是用数学而不是位模式来达成同样结果。

#### ArrayBuffer: The Storage Used by Typed Arrays（p320）

- **所有定型数组都用 `ArrayBuffer` 存储值**。`ArrayBuffer` = 一个带有**关联的、固定大小的连续数据块**（大小以**字节**计）的对象。
- 定型数组按自己的类型在缓冲区里读写：`Int8Array` 按字节访问并把位当作**有符号（二进制补码）8 位整数**；`Uint16Array` 按**字节对**访问，当作**无符号 16 位整数**；等等。
- **你不能直接访问缓冲区里的数据** —— 只能通过**定型数组**或 **`DataView`** 访问。

| 要点 | 说明 |
|---|---|
| 隐式创建 | 前面例子直接创建定型数组时，**会自动创建一个合适大小的缓冲区**：`new Int8Array(5)` → 5 字节；`new Uint32Array(5)` → **20 字节** |
| `buffer` 属性 | 通过定型数组的 **`buffer`** 属性访问其缓冲区 |
| 显式创建 | `new ArrayBuffer(20)` 然后传给构造器；**给 `ArrayBuffer` 构造器的大小单位是字节** |
| 大小不匹配 | **报错**：`new ArrayBuffer(18)` + `new Int32Array(buf)` → `RangeError: byte length of Int32Array should be a multiple of 4` |
| `BYTES_PER_ELEMENT` | 定型数组构造器上的属性，用来算缓冲区大小（**这是标准库里唯一用 "element" 的地方**） |

```javascript
const a = new Int32Array(5);
console.log(a.buffer.byteLength); // 20 (bytes)
console.log(a.length);            // 5 (entries, each taking four bytes)

const buf = new ArrayBuffer(20);
const a = new Int32Array(buf);
console.log(buf.byteLength);      // 20 (bytes)
console.log(a.length);            // 5 (entries, each taking four bytes)

const buf = new ArrayBuffer(Int32Array.BYTES_PER_ELEMENT * 5);
```

**清单 11-1 `read-file-as-arraybuffer.js` —— 读本地文件判断是否 PNG**：

```javascript
const PNG_HEADER = Uint8Array.of(0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A);
function isPNG(byteData) {
    return byteData.length >= PNG_HEADER.length &&
           PNG_HEADER.every((b, i) => b === byteData[i]);
}
function show(msg) {
    const p = document.createElement("p");
    p.appendChild(document.createTextNode(msg));
    document.body.appendChild(p);
}
document.getElementById("file-input").addEventListener(
    "change",
    function(event) {
        const file = this.files[0];
        if (!file) {
            return;
        }
        const fr = new FileReader();
        fr.readAsArrayBuffer(file);
        fr.onload = () => {
            const byteData = new Uint8Array(fr.result);
            show(`${file.name} ${isPNG(byteData) ? "is" : "is not"} a PNG file.`);
        };
        fr.onerror = error => {
            show(`File read failed: ${error}`);
        };
    }
);
```

> [!note] 原理与要点
> PNG 文件以一个**特定的 8 字节头**开头。代码用 File API 的 **`FileReader`** 把文件读成 `ArrayBuffer`（通过 `result` 属性获得），再对原始数据检查那 8 字节。因为处理的是**无符号字节**，所以用 `Uint8Array`。
> **`FileReader` 是中立的**：它只提供 `ArrayBuffer`，由使用方决定是按字节、按 16 位字、按 32 位字还是混合访问。
> 可跑文件：`read-file-as-arraybuffer.js` + `read-file-as-arraybuffer.html`。

#### Endianness (Byte Order)（p322）

**问题**：`ArrayBuffer` 存的是字节，而多数定型数组的条目占多个字节。`Uint16Array` 的每个条目要两个字节：**高位字节（high byte，含 256 的倍数）** 与 **低位字节（low byte，含 1 的倍数）**。值 258（`0x0102`）中 high byte 是 `0x01`、low byte 是 `0x02`，取值为 `1 * 256 + 2 = 258`。**那么这两个字节在内存里谁先谁后？**

| 顺序 | 名称 | 记忆 |
|---|---|---|
| high byte 在前 | **big-endian** | 大端（high byte）在前 |
| low byte 在前 | **little-endian** | 小端（low byte）在前 |

> [!info] 建议复习原书图表：第 323 页 - 图 11-3
> 同一段字节序列在两种字节序下解释出不同值。核心结论：**字节序不是"谁对谁错"，而是由平台架构或文件格式/协议约定决定的**——读文件与网络数据时**绝不能假定它与你所在平台一致**。

**由什么决定字节序？两个层面**：

| 层面 | 说明 |
|---|---|
| **机器架构（尤其 CPU 架构）** | 决定该系统上内存中值的字节序。你让计算机在某一地址存 `0x0102`，CPU 会用它**固有的字节序**写。**Intel/AMD 主流 CPU 的 x86 架构是 little-endian** → 绝大多数台式机用 little-endian。**PowerPC**（Apple 转向 x86 之前的老 Macintosh 所用）**原生 big-endian**（但有模式开关可变成 little-endian） |
| **文件格式 / 网络协议** | 必须**明确规定字节序**以保证跨架构正确处理。有的格式直接规定：**PNG 图像格式用 big-endian**；**TCP**（TCP/IP 里的 TCP）头部中的整数（如端口号）也是 big-endian（**所以 big-endian 有时被称为"网络字节序" network byte order**）。有的格式在数据里自描述：**TIFF** 开头两字节是字符 `II`（"Intel" 字节序 = little-endian）或 `MM`（"Motorola" 字节序 = big-endian）——因为该格式在 1980 年代制定时 Intel CPU 用 little-endian、Motorola CPU 用 big-endian；文件中多字节值按这个初始标记定义的顺序存储 |

> [!note] 定型数组用**所在计算机的字节序**
> 理由：定型数组用于与**原生 API**（如 WebGL）协作，所以送给原生 API 的数据应当是**机器的原生字节序**。你的代码写定型数组 → 定型数组按运行机器的字节序写 `ArrayBuffer` → **你的代码不必操心**；把该 `ArrayBuffer` 交给原生 API 时，API 也会用平台的原生字节序。

> [!warning] 但这并不等于你永远不用操心字节序
> 当你读取**被明确定义为某种字节序**的文件（如 PNG）或网络数据流（如 TCP 包）时，**不能假定那个顺序与你代码运行的平台一致** → 这时**不能用定型数组访问**，需要另一个工具：**`DataView`**。

#### DataView: Raw Access to the Buffer（p324）

`DataView` 提供对 `ArrayBuffer` 数据的**原始访问**，可用定型数组提供的各种数值形式（Int8、Uint8、Int16、Uint16 等）读取，**并且可以选择按 little-endian 或 big-endian 读取多字节数据**。

**PNG 文件结构（读取宽高所需）**：

- 8 字节签名（固定不变）；
- 之后是一系列 **chunk**，每个 chunk 格式为：
  - **`length`**：chunk 数据段长度（**Uint32，big-endian**）
  - **`type`**：chunk 类型（**受限字符集里的 4 个字符**，每字符一字节；**规范鼓励实现把它们当二进制数据而非字符处理**）
  - **`data`**：chunk 数据（`length` 字节，格式随 chunk 类型而定）
  - **`crc`**：chunk 的 CRC 值（**Uint32，big-endian**）
- 规范要求**第一个 chunk**（紧接 8 字节头之后）必须是 **"IHDR"（image header）** chunk，提供图像宽高、色深等基本信息。**宽度是 chunk 数据区的第一个 Uint32，高度是第二个 Uint32，均为 big-endian。**

> [!note] 允许的 chunk 名字符（脚注 7）
> **ISO 646 的一个子集，具体是字母 A–Z 和 a–z**。这些字符在 ISO 646 的所有变体中一致（与 ASCII 和 Unicode 相同）。

**偏移量推算**：8（PNG 头）+ 4（IHDR chunk 的 length）+ 4（IHDR chunk 的 type）= **16** → **宽度在字节偏移 16，高度在偏移 20**。

```javascript
const PNG_HEADER_1 = 0x89504E47; // Big-endian first Uint32 of PNG header
const PNG_HEADER_2 = 0x0D0A1A0A; // Big-endian second Uint32 of PNG header
const TYPE_IHDR = 0x49484452;    // Big-endian type of IHDR chunk
// ...
fr.onload = () => {
    const dv = new DataView(fr.result);
    if (dv.byteLength >= 24 &&
        dv.getUint32(0) === PNG_HEADER_1 &&
        dv.getUint32(4) === PNG_HEADER_2 &&
        dv.getUint32(12) === TYPE_IHDR) {
        const width = dv.getUint32(16);
        const height = dv.getUint32(20);
        show(`${file.name} is ${width} by ${height} pixels`);
    } else {
        show(`${file.name} is not a PNG file.`);
    }
};
```

| 要点 | 说明 |
|---|---|
| `getUint32` 的第二个可选参数 | **`littleEndian`**，设 `true` 则按 little-endian 读取 |
| **默认值** | **big-endian**（如上例不传的情况） |
| 可跑文件 | `read-png-info.html` + `read-png-info.js`（附 `sample.png`） |

> [!warning] 如果这里用 `Uint32Array` 会怎样？
> 它会用**平台的字节序**。若平台不是 big-endian（**大多数系统是 little-endian**），检查 PNG 头与 IHDR chunk 类型的代码就会失败（可跑 `read-png-info-incorrect.html/.js` 看效果）。
> 即便把头与类型检查改成按字节比较、**只用 `Uint32Array` 读宽高**，在 little-endian 平台上也会得到**离谱的错误值**（可跑 `read-png-info-incorrect2.html/.js`）：
> `sample.png` 会得到 **"sample.png is 3355443200 by 1677721600 pixels"**，而正确答案是 **"sample.png is 200 by 100 pixels"**。

#### Sharing an ArrayBuffer Between Arrays（p325）

**两种共享方式**：**不重叠**（各用缓冲区的一部分）与**重叠**（共享同一部分）。

##### Sharing Without Overlap（p325）

**清单 11-2 `sharing-arraybuffer-without-overlap.js`**：

```javascript
const buf = new ArrayBuffer(20);
const bytes = new Uint8Array(buf, 0, 8);
const words = new Uint16Array(buf, 8);
console.log(buf.byteLength); // 20 (20 bytes)
console.log(bytes.length);   // 8 (eight bytes)
console.log(words.length);   // 6 (six two-byte [16 bit] words = 12 bytes)
```

**构造器签名参数**：

| 参数 | 说明 |
|---|---|
| `buffer` | 要使用的 `ArrayBuffer` |
| `start` | **从缓冲区开头算起的偏移（字节）**，默认 `0` |
| `length` | 新定型数组的**长度，单位是条目（不是字节）**；默认为"缓冲区剩余部分能装下多少条目" |

```javascript
console.log(bytes.byteOffset); // 0
console.log(bytes.byteLength); // 8
console.log(words.byteOffset); // 8
console.log(words.byteLength); // 12
```

> [!question] 想显式给 `Uint16Array` 传第三个参数而不改变行为，该传什么？
> **传 `6`** —— 长度**恒以条目计，不是字节**。容易误答 `12`（要用的字节数）或 `20`；"长度恒为条目数"与 `%TypedArray%(length)` 构造器是一致的。

##### Sharing with Overlap（p326）

**清单 11-3 `sharing-arraybuffer-with-overlap.js`**：

```javascript
const buf = new ArrayBuffer(12);
const bytes = new Uint8Array(buf);
const words = new Uint16Array(buf);
console.log(words[0]); // 0
bytes[0] = 1;
bytes[1] = 1;
console.log(bytes[0]); // 1
console.log(bytes[1]); // 1
console.log(words[0]); // 257
```

**为什么是 257？** 两个数组用的是**同一块底层存储（那个 `ArrayBuffer`）**。给 `bytes[0]` 和 `bytes[1]` 各写 1，就是给构成 `words[0]` 这一条目的**两个字节**各写了 1。其中一个 high byte、一个 low byte → `1 * 256 + 1 = 257`（`0x0101`）。

> [!warning] 原文此处笔误（第 327 页）
> 原文接着问"若把 `bytes[1]` 改成赋 `2` 会得到什么"，答案是 **"看情况"**：
> - **little-endian 平台**上 `bytes[1]` 是**高字节** → `2 * 256 + 1 = 513`（`0x0201`）；
> - **big-endian 平台**上 `bytes[1]` 是**低字节** → `1 * 256 + 2 = 258`（`0x0102`）。
>
> 但原文行文写的是："You'd probably get 513 . . . because you're probably running the code on a **little-endian** platform . . . But if you're using a **little-endian** platform, you'd get 258" —— **两处都写了 little-endian，第二处应为 big-endian**。这是原文笔误，按上述两个结果值（513 / 258）理解即可。

#### Subclassing Typed Arrays（p327）

- 可以像往常一样子类化定型数组（为了加自己的方法）：**`class` 语法**，或用 **函数 + `Reflect.construct`**（第 14 章讲 `Reflect`）。
- 作者建议：**大概只在"添加更多工具方法"时才有用**；一般而言，**用聚合（aggregation）——把定型数组作为类的一个字段在背后使用——比继承更好**。

> [!warning] 若真要子类化，注意下一节讲的 **`map` / `filter` 限制**。

#### Typed Array Methods（p327）

##### Standard Array Methods（p327）

- 定型数组用**相同的算法**实现了传统数组的大部分方法（少数有本节讨论的微调）。

**没有的方法（因为定长）**：`pop`、`push`、`shift`、`unshift`、`splice`。
**也没有**：`flat`、`flatMap`、`concat` —— 因为定型数组**不能包含嵌套数组**，展开语义无意义；`concat` 的其他操作可以用 `of` + spread 记法实现（定型数组是可迭代的）：

```javascript
const a1 = Uint8Array.from([1, 2, 3]);
const a2 = Uint8Array.from([4, 5, 6]);
const a3 = Uint8Array.from([7, 8, 9]);
const all = Uint8Array.of(...a1, ...a2, ...a3);
console.log(all); // Uint8Array [ 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
```

> [!warning] 会创建新数组的方法（`filter` / `map` / `slice`）**创建的是同类型**的定型数组
> 对 `filter` / `slice` 通常不会意外，但 **`map` 会**：
> ```javascript
> const a1 = Uint8Array.of(50, 100, 150, 200);
> const a2 = a1.map(v => v * 2);
> console.log(a2); // Uint8Array [ 100, 200, 44, 144 ]
> ```
> **后两个条目发生了回绕（wrap）**，因为新数组也是 `Uint8Array`，装不下 `300`（150×2）和 `400`（200×2）。

**另一条限制：子类化定型数组时不能用 `Symbol.species` 让 `map`/`slice` 产生非定型数组**

```javascript
class ByteArray extends Uint8Array {
    static get [Symbol.species]() {
        return Array;
    }
}
const a = ByteArray.of(3, 2, 1);
console.log(a.map(v => v * 2));
// => TypeError: Method %TypedArray%.prototype.map called on
//    incompatible receiver [object Array]
```

- 你可以让它们创建**另一种定型数组**（虽然有点怪），但**不能是非定型数组**。
- 想要那种子类，得**在子类里覆写这些方法**：

```javascript
class ByteArray extends Uint8Array {
    static get [Symbol.species]() {
        return Array;
    }
    map(fn, thisArg) {
        const ctor = this.constructor[Symbol.species];
        return ctor.from(this).map(fn, thisArg);
    }
    // ...and similar for `filter`, `slice`, and `subarray`
}
const a = ByteArray.of(3, 2, 1);
console.log(a.map(v => v * 2)); // [ 6, 4, 2 ]
```

##### %TypedArray%.prototype.set（p328）

```
theTypedArray.set(array[, offset])
```

- 从你提供的 "array" 一次设置多个值（可以是**定型数组、非定型数组、或 array-like 对象**——但**不能只是 iterable**）；
- `offset` 是**条目偏移（不是字节）**；
- **`set` 总是复制你提供的整个数组**（没有参数可以选源数组的某个范围）。

```javascript
const all = new Uint8Array(a1.length + a2.length + a3.length);
all.set(a1);
all.set(a2, a1.length);
all.set(a3, a1.length + a2.length);
```

> [!note] 要点
> 第二次 `set` 从第一次写到的最后一个条目之后开始写，第三次同理。
> **`set` 明确要求数组 / 定型数组 / array-like 对象，不处理 iterable。**要用 iterable，先 spread 成数组，或用相应构造器（数组或定型数组）的 `from` 方法。

##### %TypedArray%.prototype.subarray（p329）

```
newArray = theTypedArray.subarray(begin, end)
```

- 创建一个**共享原数组缓冲区**的新定型数组（即**共享同一份数据**）。

| 参数 | 说明 |
|---|---|
| `begin` | 要共享的**第一个条目的索引**；负数按末尾偏移；省略则用 `0` |
| `end` | **第一个不共享**的条目的索引；负数按末尾偏移；**规范上未定义为可选**，但省略则用数组长度 |
| 两个索引 | **单位是条目，不是字节** |

```javascript
const wholeArray = Uint8Array.of(0, 1, 2, 3, 4, 5, 6, 7, 8, 9);
const firstHalf = wholeArray.subarray(0, 5);
console.log(wholeArray); // Uint8Array [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
console.log(firstHalf);  // Uint8Array [ 0, 1, 2, 3, 4 ]
firstHalf[0] = 100;
console.log(wholeArray); // Uint8Array [ 100, 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
console.log(firstHalf);  // Uint8Array [ 100, 1, 2, 3, 4 ]
const secondHalf = wholeArray.subarray(-5);
console.log(wholeArray); // Uint8Array [ 100, 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
console.log(secondHalf); // Uint8Array [ 5, 6, 7, 8, 9 ]
secondHalf[1] = 60;
console.log(wholeArray); // Uint8Array [ 100, 1, 2, 3, 4, 5, 60, 7, 8, 9 ]
console.log(secondHalf); // Uint8Array [ 5, 60, 7, 8, 9 ]
```

> [!note] 共享语义
> 给 `firstHalf[0]` 赋值会同时改变 `wholeArray[0]`（两者共享同一缓冲区，且 `firstHalf` 从缓冲区最开头开始）；给 `secondHalf[1]` 赋值会改变 `wholeArray[6]`（`secondHalf` 只用后半部分）。

### Old Habits to New（p330）

#### Use find and findIndex to Search Arrays Instead of Loops (Where Appropriate)（p330）

```javascript
// Old habit: Finding entries (or their indexes) in arrays using a for loop or the some method, etc.:
let found;
for (let n = 0; n < array.length; ++n) {
    if (array[n].id === desiredId) {
        found = array[n];
        break;
    }
}
```

```javascript
// New habit: Consider using find (or findIndex) instead:
let found = array.find(value => value.id === desiredId);
```

#### Use Array.fill to Fill Arrays Rather Than Loops（p330）

```javascript
// Old habit: Filling arrays of values with loops:
// Static value
const array = [];
while (array.length < desiredLength) {
    array[array.length] = value;
}
 
// Dynamic value
const array = [];
while (array.length < desiredLength) {
    array[array.length] = determineValue(array.length);
}
```

```javascript
// New habit: Use Array.fill or Array.from instead:
// Static value
const array = Array(desiredLength).fill(value);
 
// Dynamic value
const array = Array.from(
    Array(desiredLength),
    (_, index) => determineValue(index)
);
```

#### Use readAsArrayBuffer Instead of readAsBinaryString（p330）

| | 做法 |
|---|---|
| **Old habit** | 在 `FileReader` 实例上用 `readAsBinaryString`，再用 `charCodeAt` 处理结果数据 |
| **New habit** | 改用 **`readAsArrayBuffer`**，通过**定型数组**处理数据 |

> [!question] 第 11 章自测
> 1. 为什么 `Array.of` 对数组子类有意义？`Array.of` 如何知道该用哪个构造器？
> 2. `Array.from` 的映射回调与 `Array.prototype.map` 的回调有哪两点不同？
> 3. `Array.from(str, parseInt)` 为什么会得到一堆 `NaN`？怎么修？
> 4. `a.keys()` 与 `Object.keys(a)` 有哪四点不同？
> 5. 为什么从 `values()` 拿到 `undefined` 无法区分空洞与真实条目？`entries()` 为什么能（前提是什么）？
> 6. `copyWithin` 是"覆盖"还是"插入"？它如何避免"自己踩自己"？
> 7. `find` 过程中修改数组的四条规则是什么？
> 8. `Array(2).fill({})` 之后 `a[0].name = "Joe"; a[1].name = "Bob";`，`a[0].name` 是什么？为什么？
> 9. `includes` 与 `indexOf` 在比较算法上的差别是什么？`[-0].includes(0)` 结果？
> 10. `flat` 与 `concat` 在 `Symbol.isConcatSpreadable` 上的差别？`flatMap` 相比 `map().flat()` 的优势？
> 11. ES2019 对 `sort` 做了什么要求？
> 12. 定型数组有哪 11 种？`BigInt64Array` 是哪个版本加入的？为什么 `Float64Array` 用数字时无需转换？
> 13. `Uint8Array` 里 `-25.4` 变成 `231` 的两步解释是什么？
> 14. 什么时候必须用 `DataView` 而不是定型数组？
> 15. 定型数组为什么没有 `push`/`pop`/`splice`？为什么也没有 `flat`/`flatMap`/`concat`？
> 16. `subarray` 与 `slice` 的关键区别是什么？

---

## 第 12 章 Maps and Sets（p331）

> [!abstract] 本章主线
> 四个集合类型，两两对照：
> **强引用** → `Map`（键/值对，键与值**几乎可以是任何值**）、`Set`（唯一值集合）；
> **弱引用** → `WeakMap`（键是对象且**弱持有**，可被 GC）、`WeakSet`（弱持有唯一对象）。
> 一句话区分强弱：**强引用集合会"留住"它的键/值；弱引用集合不会——键对象一旦只被 WeakMap/WeakSet 引用，条目会被自动移除。**

### What's in This Chapter（p331）

| 覆盖项 |
|---|
| Maps |
| Sets |
| WeakMaps |
| WeakSets |

代码下载：<https://thenewtoys.dev/bookcode> 或 <https://www.wiley.com/go/javascript-newtoys>。

### Maps（p331）

**动机**：我们经常想建"一个东西到另一个东西"的映射（如 ID → 具有该 ID 的对象）。JS 里一直（有人说是"滥用"）用**对象**来做，但**对象并非为此设计**，因此有 4 个实际问题：

| # | 用对象做通用 map 的问题 |
|---|---|
| 1 | **键只能是字符串**（ES2015 起也可以是 `[[Symbol]]`） |
| 2 | **ES2015 之前**遍历条目**不能依赖顺序**；ES2015 虽加了顺序（第 5 章），但**依赖它通常不是好主意**——顺序同时取决于**属性添加顺序**和**属性键的形式**（规范整数索引形式的字符串排在最前，按数值排序） |
| 3 | JS 引擎对对象的优化基于"**主要只是添加和更新属性、很少删除**"这一假设 |
| 4 | **ES5 之前**无法创建不带原型的对象（会有 `toString`、`hasOwnProperty` 等属性）。虽不太可能与你的键冲突，但仍是**轻微的顾虑** |

**`Map` 解决了全部四点**：

| # | Map 的对应保证 |
|---|---|
| 1 | **键和值都可以是任何值**（包括对象）¹ |
| 2 | **条目顺序有定义**：**按添加顺序**（**更新条目的值不改变其位置**） |
| 3 | 引擎对 `Map` 的优化方式与对象**不同**（因为用例不同） |
| 4 | **Map 默认是空的** |

¹ 有一处小例外，见「Key Equality」。

#### Basic Map Operations（p332）

（可跑文件：`basic-map-operations.js`）

```javascript
// 创建
const m = new Map();
// 添加条目
m.set(60, "sixty");
m.set(4, "four");
// set 返回 map，可链式
m.set(50, "fifty").set(3, "three");
// 条目数
console.log(`Entries: ${m.size}`);       // Entries: 4
// 取值
let value = m.get(60);
console.log(`60: ${value}`);             // 60: sixty
console.log(`3: ${m.get(3)}`);           // 3: three
```

| 操作 | 方法 / 属性 | 要点 |
|---|---|---|
| 创建 | `new Map()` | — |
| 添加 / 更新 | **`set(key, value)`** | **返回 map**，可链式调用 |
| 条目数 | **`size`** 属性 | — |
| 取值 | **`get(key)`** | 无匹配条目时返回 `undefined` |
| 删除 | **`delete(key)`** | 删除了返回 `true`，无匹配返回 `false` |
| 判断存在 | **`has(key)`** | 返回 boolean |
| 清空 | **`clear()`** | — |

> [!warning] 三个"不是属性"的要点
> 1. `delete` **是 Map 的方法**，**不要用 `delete` 运算符**。`delete m[2]` 会试图从 map **对象**上删一个叫 `"2"` 的属性，而**条目不是 map 对象的属性**，所以毫无效果。
> 2. 判断存在用 **`has`**，**不要用 `in` 运算符或 `hasOwnProperty`**。
> 3. 用对象时键会被转成字符串，**Map 不会**：
>    ```javascript
>    console.log(`"4": ${m.get("4")}`);       // "4": undefined (the key is 4, not "4")
>    console.log(`4: ${m.get(4)}`);           // 4: four
>    ```

```javascript
// 更新（再次 set），条目数不变
m.set(3, "THREE");
console.log(`3: ${m.get(3)}`);           // 3: THREE
console.log(`Entries: ${m.size}`);       // Entries: 4 (still)
// 删除
m.delete(4);
// 判断存在
console.log(`Entry for 7? ${m.has(7)}`); // Entry for 7? false
console.log(`Entry for 3? ${m.has(3)}`); // Entry for 3? true
```

**键的类型可以混用，也可以是对象**：

```javascript
m.set("testing", "one two three");
console.log(m.get("testing"));           // one two three

const obj1 = {};
m.set(obj1, "value for obj1");
console.log(m.get(obj1));                // value for obj1

const obj2 = {};
m.set(obj2, "value for obj2");
console.log(`obj1: ${m.get(obj1)}`);    // obj1: value for obj1
console.log(`obj2: ${m.get(obj2)}`);    // obj2: value for obj2
```

> [!note] 不同的对象永远是不同的键
> 即使两个对象**属性完全相同**（这里都是空对象 `{}`），它们也是**两个不同的键**。

**`null` / `undefined` / `NaN` 都可以作键**：

```javascript
m.set(null, "value for null");
m.set(undefined, "value for undefined");
m.set(NaN, "value for NaN");
console.log(`null: ${m.get(null)}`);           // null: value for null
console.log(`undefined: ${m.get(undefined)}`); // undefined: value for undefined
console.log(`NaN: ${m.get(NaN)}`);             // NaN: value for NaN
```

（`NaN`  famously 不等于任何东西、包括它自己，但在 Map 里**可以作键**。）

> [!warning] `get` 返回 `undefined` 有两种可能
> ① **没有匹配条目**；② **有条目、其值就是 `undefined`**。（**与对象属性完全一样**。）
> **需要区分时用 `has`。**

```javascript
m.clear();
console.log(`Entries now: ${m.size}`);  // Entries now: 0
```

#### Key Equality（p334）

- 键的比较使用 **SameValueZero** 运算：与严格相等（`===`）相同，**除了 `NaN` 等于自身**。

| 结论 | 说明 |
|---|---|
| **没有类型强制转换** | `"1"` 与 `1` 是**不同的键** |
| **对象互不相同** | 一个对象永远是与任何其他对象不同的键，即使属性相同 |
| **`NaN` 可以作键** | — |

> [!warning] "几乎任何值"的那个"几乎"：**不能有键 `-0`（负零）**
> ```javascript
> const key = -0;
> console.log(key);            // -0
> const m = new Map();
> m.set(key, "value");
> const [keyInMap] = m.keys(); // (`keys` returns an iterator for the map's keys)
> console.log(keyInMap);       // 0
> console.log(`${m.get(0)}`);  // value
> console.log(`${m.get(-0)}`); // value
> ```
> **试图用 `-0` 作键时，Map 用 `0` 作键；用 `-0` 查找时，查的是 `0` 的条目。**
>
> **为什么？为了避免歧义。** `0` 与 `-0` 很难区分：它们是**不同的值**（按 JS 遵循的 IEEE-754 规范），但**严格相等**（`0 === -0` 为 `true`）；`Number` 的 `toString` 对两者都返回 `"0"`；**大多数**（但不是全部）JS 运算把它们当同一个值。
> 设计 `Map` 和 `Set` 时关于这两个零有大量讨论（**甚至一度考虑过一个 flag** 让你决定某个 Map/Set 里它们是否相同），但**其价值不足以抵上复杂度**。所以为了避免"轻易搬起石头砸自己的脚"，**Map 把 `-0` 转成 `0`**。

#### Creating Maps from Iterables（p335）

```javascript
const m = new Map([
    ["one", "uno"],
    ["two", "due"],
    ["three", "tre"]
]);
console.log(m.size);        // 3
console.log(m.get("two"));  // due
```

- **iterable 本身和它的条目都不必是数组**：**任何 iterable 都可以**；条目只要是有 `"0"` 和 `"1"` 属性的对象即可。
- 构造器的概念实现（**notionally, not exactly**）：

```javascript
constructor(entries) {
    if (entries) {
        for (const entry of entries) {
            this.set(entry["0"], entry["1"]);
        }
    }
}
```

| 要点 | 说明 |
|---|---|
| 顺序 | 条目**按迭代器提供的顺序**创建 |
| 多传参数 | 若给 `Map` 构造器传**多个参数，后续参数目前被忽略** |
| 复制 map | 把 map 直接传给 `Map` 构造器即可 `new Map(m1)`（原理见下节） |

```javascript
const m1 = new Map([
    [1, "one"],
    [2, "two"],
    [3, "three"]
]);
const m2 = new Map(m1);
console.log(m2.get(2)); // two
```

#### Iterating the Map Contents（p335）

- Map **可迭代**；**默认迭代器为每个条目产生一个 `[key, value]` 数组**（这就是为什么可以把 map 传给 `Map` 构造器来复制）。
- 另有 **`keys()`**（迭代键）与 **`values()`**（迭代值）方法。

```javascript
// 用解构（第 7 章）
for (const [key, value] of m) {
    console.log(`${key} => ${value}`);
}
// one => uno
// two => due
// three => tre

// 也可以不解构
for (const entry of m) {
    console.log(`${entry[0]} => ${entry[1]}`);
}
```

> [!note] 默认迭代器也可通过 **`entries()`** 方法得到
> 事实上 **`Map.prototype.entries` 与 `Map.prototype[Symbol.iterator]` 指向同一个函数**。

**条目顺序规则（必背）**：

| 操作 | 对顺序的影响 |
|---|---|
| **更新**条目的值（`set` 已存在的键） | **不改变位置** |
| **删除**后再**添加**相同键 | 新条目被放到**"末尾"**（因为删掉之后旧条目已不存在） |

```javascript
// Modify existing entry
m.set("two", "due (updated)");
// one => uno
// two => due (updated)
// three => tre
 
// Remove entry, then add a new one with the same key
m.delete("one");
m.set("one", "uno (new)");
// two => due (updated)
// three => tre
// one => uno (new)
```

**顺序适用于 Map 的所有 iterable**（`entries`、`keys`、`values`）：

```javascript
for (const key of m.keys())   { console.log(key); }   // one / two / three
for (const value of m.values()) { console.log(value); } // uno / due / tre
```

**`forEach`**（与数组的完全一样）：

```javascript
m.forEach((value, key) => {
    console.log(`${key} => ${value}`);
});
// one => uno
// two => due
// three => tre
```

> [!note] 注意参数顺序与数组不同
> 回调收到**三个参数**：**被访问的值、其键、正在遍历的 map**。也可传**第二个实参**控制回调里 `this` 的值。（示例只用了 key 与 value。）

#### Subclassing Map（p337）

**清单 12-1 `subclassing-map.js` —— 给 Map 加 `filter`**：

```javascript
class MyMap extends Map {
    filter(predicate, thisArg) {
        const newMap = new (this.constructor[Symbol.species] || MyMap)();
        for (const [key, value] of this) {
            if (predicate.call(thisArg, key, value, this)) {
                newMap.set(key, value);
            }
        }
        return newMap;
    }
}
 
// Usage:
const m1 = new MyMap([
    ["one", "uno"],
    ["two", "due"],
    ["three", "tre"]
]);
const m2 = m1.filter(key => key.includes("t"));
for (const [key, value] of m2) {
    console.log(`${key} => ${value}`);
}
// two => due
// three => tre
console.log(`m2 instanceof MyMap? ${m2 instanceof MyMap}`);
// m2 instanceof MyMap? true
```

> [!note] 为什么要子类化而不是直接加到 `Map.prototype`
> 内建 `Map` 没有数组那样的 `filter`。虽然可以给 `Map.prototype` 加，**但扩展内建原型是有问题的**（**尤其在库代码而非应用/页面代码中**）。
>
> **`[[Symbol]].species` 的作用**（第 4 章）：`Map` 构造器有一个返回 `this` 的 `Symbol.species` getter。`MyMap` **没有覆写**这个默认，所以它的 `filter` 创建 `MyMap` 实例，**同时允许进一步的子类**（如 `MySpecialMap`）**控制** `filter` 该创建该子类实例、`MyMap` 还是 `Map`（或其他，虽然不太可能）。

#### Performance（p338）

> [!note] 规范的性能要求
> 实现由具体引擎决定，但规范要求它们用"**哈希表或其他机制，平均而言提供对集合中元素数量呈亚线性（sublinear）的访问时间**"。
> 含义：**添加条目在平均情况下必须比"先搜一遍数组看有没有、没有再加"更快**：
>
> ```javascript
> map.set(key, value);
> ```
> 平均而言必须快于：
> ```javascript
> const entry = array.find(e => e.key === key);
> if (entry) {
>     entry.value = value;
> } else {
>     array.push({key, value});
> }
> ```

### Sets（p338）

- **Set 是唯一值的集合**。上一节关于 **Map 键**的一切都适用于 **Set 的值**：
  - 可以持有**除 `-0` 以外**的任何值（`−0` 会被转成 `0`）；
  - 用 **SameValueZero** 比较；
  - **顺序 = 添加顺序**；**重复添加同一值不改变其位置**（**移除后再添加**则会改变）。
- **添加时会先检查是否已持有该值**，只有没有时才添加。

> [!note] Set 之前人们怎么做
> 1. **用对象**（把值转成字符串当属性名）——与用对象做 Map 有同样的缺点；
> 2. **用数组 / array-like 对象**——添加前先搜一遍数组（**jQuery 通常就是 set-based 的**：jQuery 实例是 array-like，但**把同一个 DOM 元素加第二次不会被加进去**）。
>
> 若在 ES2015+ 里实现一个类 jQuery 的库，**可以考虑内部用 `Set`**，甚至做成 `Set` 的子类——**只要你能接受它里面可能装 DOM 元素之外的东西**（这涉及 **Liskov 替换原则**；jQuery 确实允许，虽然不太为人知）。

#### Basic Set Operations（p339）

（可跑文件：`basic-set-operations.js`）

```javascript
const s = new Set();
s.add("two");
s.add("four");
// add 只接受单个值，但返回 Set，可链式
s.add("one").add("three");
console.log(`Has "two"? ${s.has("two")}`);     // Has "two"? true
console.log(`Entries: ${s.size}`);             // Entries: 4
s.add("one").add("three");
console.log(`Entries: ${s.size}`);             // Entries: 4 (still)
s.delete("two");
console.log(`Has "two"? ${s.has("two")}`);     // Has "two"? false
s.clear();
console.log(`Entries: ${s.size}`);             // Entries: 0
```

| 操作 | 方法 / 属性 | 要点 |
|---|---|---|
| 创建 | `new Set()` | — |
| 添加 | **`add(value)`** | **只接受单个值**（多传的不会加入）；**返回 Set**，可链式 |
| 判断存在 | **`has(value)`** | **不要用 `in` 或 `hasOwnProperty`**（条目不是属性） |
| 条目数 | **`size`** | — |
| 删除 | **`delete(value)`** | — |
| 清空 | **`clear()`** | — |

> [!note] Set 的值也"几乎可以是任何 JS 值"（除了负零），**且不必都是同一类型**（示例里用的是字符串只是举例）。

#### Creating Sets from Iterables（p340）

```javascript
const s = new Set(["one", "two", "three"]);
console.log(s.has("two")); // true

// iterable 返回重复值时，Set 里只有一份
const s = new Set(["one", "two", "three", "one", "two", "three"]);
console.log(s.size); // 3
```

#### Iterating the Set Contents（p340）

```javascript
const s = new Set(["one", "two", "three"]);
for (const value of s) {
    console.log(value);
}
// one / two / three

s.add("one"); // Again → 顺序不变：one / two / three

s.delete("one");
s.add("one");  // → 顺序变成：two / three / one
```

**复制 Set**：`const s2 = new Set(s1);`（因为 Set 可从 iterable 构造，而 Set 本身是 iterable）。删除 `s1` 里的元素**不影响** `s2`。

**去重（经典 `unique` 函数）**：

```javascript
const a1 = [1, 2, 3, 4, 1, 2, 3, 4];
const a2 = Array.from(new Set(a1));
console.log(a2.length);     // 4
console.log(a2.join(", ")); // 1, 2, 3, 4
```

> [!tip] 作者提醒
> 如果你**只想要唯一值**，也许**一开始就该用 Set 而不是数组**。

**Set 的三个迭代器方法**：

> [!note] 为了让 Map 与 Set 的接口相似
> **`Set.prototype[Symbol.iterator]`、`Set.prototype.values`、`Set.prototype.keys` 三者指向同一个函数**（默认迭代器迭代的是**值**）。
> 另有 **`entries()`**，返回两项数组（像 Map 的 `entries`），**两项都是该值**——**几乎就像 Set 是一个"键映射到自身"的 Map**。

```javascript
const s = new Set(["a", "b", "c"]);
for (const value of s) { /* or `of s.values()` */ }   // a b c
for (const key of s.keys()) { }                        // a b c
for (const [key, value] of s.entries()) { }
// a => a
// b => b
// c => c
```

#### Subclassing Set（p341）

**清单 12-2 `subclassing-set.js` —— 加 `addAll`**：

```javascript
class MySet extends Set {
    addAll(iterable) {
        for (const value of iterable) {
            this.add(value);
        }
        return this;
    }
}
 
// Usage
const s = new MySet();
s.addAll(["a", "b", "c"]);
s.addAll([1, 2, 3]);
for (const value of s) {
    console.log(value);
}
// a
// b
// c
// 1
// 2
// 3
```

（动机同样是：**写库代码时不该往 `Set.prototype` 上加方法**。）
与 Map 一样，**如果要加一个"产生新 set"的方法，应当考虑用 species 模式**来创建新实例。

#### Performance（p342）

规范对 Set 的要求与 Map 相同（**平均亚线性访问时间**）。所以：

```javascript
set.add(value);
```

平均而言必须快于：

```javascript
if (!array.includes(value)) {
    array.push(value);
}
```

### WeakMaps（p342）

**核心语义**：`WeakMap` 让你**存储与某个对象（键）相关的值，而不强制该键留在内存里**——**键被 map 弱持有**。

| 要点 | 说明 |
|---|---|
| 什么被弱持有 | **只有键**。条目里的**值**（若是对象）**在条目存在期间被 map 正常持有** |
| 何时移除条目 | 若 **map 是该对象留在内存里的唯一原因**，其条目（键与值）会被**自动移除**，键对象变得**可被 GC** |
| 同一对象作多个 WeakMap 的键 | **同样成立**； WeakSet 里持有也同理。**一旦对该键对象的唯一剩余引用都在 WeakMap（或 WeakSet）里，引擎就移除该对象的条目并让它可被 GC** |

**典型场景**：给 DOM 元素存信息而不把信息存成元素上的属性 → 用 DOM 元素作键存进 WeakMap。元素从 DOM 移除且无人引用 → 条目自动移除，元素内存可被回收（连同条目值分配的内存，前提是没有别的东西单独引用那个值）。

#### WeakMaps Are Not Iterable（p343）

> [!warning] 关键限制：**如果你手上没有某个键，你无法从 WeakMap 里取到它**
> 原因：实现可能在"键变得不可达"与"条目被移除"之间**存在延迟**；如果这段时间里你能从 map 里取到键，**就会给相关代码引入不确定性（indeterminacy）**。
> 因此 **WeakMap 不提供任何"在你没有某个键的情况下取得它"的方式**。

**直接后果：WeakMap 不可迭代**，而且提供的信息极少，只有三个方法：

| 方法 | 作用 |
|---|---|
| **`has(key)`** | 是否有该键的条目 |
| **`get(key)`** | 取该键条目的值（无匹配时 `undefined`，同 `Map`） |
| **`delete(key)`** | 删除该键条目；找到并删除返回 `true`，没找到返回 `false` |

**没有 `size`、没有 `forEach`、没有 `keys` 迭代器、没有 `values` 迭代器，等等。**
**`WeakMap` 不是 `Map` 的子类**，但两者 API 的公共部分被**有意设计成互相对应**。

#### Use Cases and Examples（p343）

##### Use Case: Private Information（p343）

**清单 12-3 `private-info.js`**：

```javascript
const Example = (() => {
    const privateMap = new WeakMap();
 
    return class Example {
        constructor() {
            privateMap.set(this, 0);
        }
 
        incrementCounter() {
            const result = privateMap.get(this) + 1;
            privateMap.set(this, result);
            return result;
        }
 
        showCounter() {
            console.log(`Counter is ${privateMap.get(this)}`);
        }
    };
})();
 
const e1 = new Example();
e1.incrementCounter();
console.log(e1);         // (some representation of the object)
 
const e2 = new Example();
e2.incrementCounter();
e2.incrementCounter();
e2.incrementCounter();
 
e1.showCounter();        // Counter is 1
e2.showCounter();        // Counter is 3
```

- **实现被包在 IIFE（inline-invoked function expression）里**，所以 `privateMap` **完全私有于该类的实现**。
- 构造实例时以新对象（`this`）为键在 `privateMap` 里存 `0`；`incrementCounter` 更新它；`showCounter` 显示它。
- **建议在带调试器或交互式控制台的环境运行**，并**深入展开 `console.log(e1)` 打出的那个对象**——**你找不到计数器值的任何踪迹**，尽管对象能访问甚至修改它。**该值对包在 `Example` 类外的那个作用域函数里的代码真正私有**，因为没有其他代码能访问 `privateMap`。

> [!question] 如果这里用 `Map` 而不是 `WeakMap` 会怎样？
> **随着时间推移 Map 会越来越大、越来越大**——不断创建 `Example` 对象却永远不清理，因为 **Map 会把它们留在内存里**。
> 而用 `WeakMap`，当所有其他代码用完某个 `Example` 对象并丢弃引用时，**引擎会移除该对象的 WeakMap 条目**。

> [!info] 展望：私有类字段（p344 inset）
> 第 18 章会讲**提案中的私有类字段**，它们**将进入 ES2021**，为类提供**真正私有**的信息方式（既有实例级的也有静态的）。
> 这里可以有两种用法：① **直接用私有字段存计数器**，不用 WeakMap；② 若有理由仍要用 WeakMap（比如并非所有实例都需要私有信息），**可以把这个 map 本身做成静态私有字段**——这样**就不需要 IIFE 包装了**，实现更简单。

##### Use Case: Storing Information for Objects Outside Your Control（p345）

**场景**：你使用的 API 提供给你一些对象，你需要为这些对象保存自己的相关信息。**给那些对象加属性通常是个坏主意**（而且**该 API 可能根本不允许**——比如给你的是 **proxy** 或**被冻结的对象**）。

**WeakMap 正合适**：以对象为键存信息；因为键被弱持有，**不妨碍 API 对象被 GC**。

**清单 12-4 `storing-data-for-dom.html`**：

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Storing Data for DOM Elements</title>
</head>
<style>
.person {
    cursor: pointer;
}
</style>
<body>
<label>
<div id="status"></div>
<div id="people"></div>
<div id="person"></div>
<script src="storing-data-for-dom.js"></script>
</body>
</html>
```

**清单 12-5 `storing-data-for-dom.js`**：

```javascript
(async() => {
    const statusDisplay = document.getElementById("status");
    const personDisplay = document.getElementById("person");
    try {
        // The WeakMap that will hold the information related to our DOM elements
        const personMap = new WeakMap();
        await init();
        async function init() {
            const peopleList = document.getElementById("people");
            const people = await getPeople();
            // In this loop, we store the person that relates to each div in the
            // WeakMap using the div as the key
            for (const person of people) {
               const personDiv = createPersonElement(person);
                personMap.set(personDiv, person);
                peopleList.appendChild(personDiv);
           }
       }
 
       async function getPeople() {
           // This is a stand-in for an operation that would fetch the person
           // data from the server or similar
           return [
                {name: "Joe Bloggs", position: "Front-End Developer"},
                {name: "Abha Patel", position: "Senior Software Architect"},
                {name: "Guo Wong",   position: "Database Analyst"}
            ];
        }
 
        function createPersonElement(person) {
           const div = document.createElement("div");
           div.className = "person";
           div.innerHTML =
               '<a href="#show" class="remove">X</a> <span class="name"></span>';
           div.querySelector("span").textContent = person.name;
           div.querySelector("a").addEventListener("click", removePerson);
           div.addEventListener("click", showPerson);
           return div;
        }
 
        function stopEvent(e) {
            e.preventDefault();
            e.stopPropagation();
        }
 
        function showPerson(e) {
           stopEvent(e);
           // Here, we get the person to show by looking up the clicked element
           // in the WeakMap
           const person = personMap.get(this);
           if (person) {
               const {name, position} = person;
               personDisplay.textContent = `${name}'s position is: ${position}`;
           }
       }
 
        function removePerson(e) {
            stopEvent(e);
            this.closest("div").remove();
        }
    } catch (error) {
        statusDisplay.innerHTML = `Error: ${error.message}`;
    }
})();
```

##### Values Referring Back to the Key（p346）

> [!question] 如果值反过来引用键呢？
> ```javascript
> for (const person of people) {
>     const person.div = createPersonElement(person);   // 原文笔误
>     personMap.set(person.div, person);
>     peopleList.appendChild(person.div);
> }
> ```
> > [!warning] 原文此处代码**有语法错误**：`const person.div = ...` 不是合法 JS（`const` 后面必须是标识符）。应理解为 `person.div = createPersonElement(person);`。
>
> 此时 **WeakMap 条目的键是 `person.div`，值是 `person`，而值（`person`）又持有对键（`person.div`）的引用**。那么"值引用键"会不会把键留在内存里？

**答案：不会。** 规范的原话（作者称这是规范里**比较容易读懂的部分之一**）：

> *If an object that is being used as the key of a WeakMap key/value pair is only reachable by following a chain of references that start within that WeakMap, then that key/value pair is inaccessible and is automatically removed from the WeakMap.*

（若作为 WeakMap 键值对键的某个对象，**只能从该 WeakMap 内部出发的引用链到达**，那么该键值对就是不可访问的，会被自动从 WeakMap 中移除。）

**清单 12-6 `value-referring-to-key.js` —— 用堆快照证明**：

```javascript
function log(msg) {
    const p = document.createElement("pre");
    p.appendChild(document.createTextNode(msg));
    document.body.appendChild(p);
}
 
const AAAAExample = (() => {
    const privateMap = new WeakMap();
 
    return class AAAAExample {
        constructor(secret, limit) {
            privateMap.set(this, {counter: 0, owner: this});
        }
 
        get counter() {
            return privateMap.get(this).counter;
        }
 
        incrementCounter() {
            return ++privateMap.get(this).counter;
        }
    };
})();
 
const e = new AAAExample();   // 原文为 const e = new AAAAExample();
let a = [];
document.getElementById("btn-create").addEventListener("click", function(e) {
    const count = +document.getElementById("objects").value || 100000;
    log(`Generating ${count} objects...`);
    for (let n = count; n > 0; --n) {
        a.push(new AAAAExample());
    }
    log(`Done, ${a.length} objects in the array`);
});
document.getElementById("btn-release").addEventListener("click", function(e) {
    a.length = 0;
    log("All objects released");
});
```

配套的 HTML：

```html
<label>
    Objects to create:
    <input type="text" id="objects" value="100000">
</label>
<input type="button" id="btn-create" value="Create">
<input type="button" id="btn-release" value="Release">
<script src="value-referring-to-key.js"></script>
```

> [!note] 类名为什么叫 `AAAAExample`
> 作者明说：**这样命名是为了让它出现在按字母排序列表的靠前位置**，方便在堆快照里找到。

**验证步骤（6 步）**：

1. 打开浏览器开发者工具，切到 **Memory** 标签（图 12-1 是 Chrome devtools 停靠在底部时的样子）；
2. 点击页面的 **Create** 按钮 → 用 `AAAAExample` 构造器创建 **100,000 个对象**（或你改成的数量），并用数组 `a` 持有它们；
3. 用浏览器提供的机制查看内存里有多少个 `AAAAExample` 构造器创建的对象。Chrome 里点 **Take Heap Snapshot**（图 12-2），然后按 **Constructor** 查看对象列表（可能需要把 **Retainers** 面板往下拉才能看到 Constructor 面板内容）。**图 12-3 显示此时内存里有 100,001 个**（最初那个永不释放的 + 100,000 个新建的）。**在 Class Filter 里输入 `aaa` 可只显示 `AAAAExample` 那一行**（图 12-4）；
4. 点击 **Release** 按钮 → 从数组里移除这些对象；
5. 用浏览器提供的机制**强制 GC**。Chrome 里用 **Collect Garbage** 按钮（图 12-5）；
6. 再拍一次堆快照，看还剩多少个 `AAAAExample` 对象 → **只剩 1 个**（图 12-6 / 图 12-7）。

> [!info] 建议复习原书图表：第 348–351 页 - 图 12-1 ~ 图 12-7（Chrome 堆快照演示）
> 核心结论：**即使条目里的值对象反过来引用自己的键对象，也不妨碍该条目被清理。** 更进一步——**一个条目的值可以引用另一个条目的键，而那个条目的值又引用第一个条目的键（循环引用）**，只要**任何 WeakMap 之外**再也没有引用指向那些键对象，引擎就会移除条目并让对象可被 GC。

### WeakSets（p352）

**`WeakSet` 是 `WeakMap` 的 Set 等价物**：**对象的集合，且"在集合中"不妨碍该对象被清理**。

> [!note] 两种理解方式
> 1. 把 WeakSet 想成一个 WeakMap：**键就是集合里的值，值（概念上）是 `true`** —— 意思是"是的，这个对象在集合里"。
> 2. 或者：既然 `Set` 的 `entries` 迭代器暗示"Set 就是键与值相同的 Map"，也可以那样理解——**不过 `WeakSet` 没有 `entries` 迭代器**。

**不可迭代**（原因与 WeakMap 相同），只提供三个方法：

| 方法 | 作用 |
|---|---|
| **`add(object)`** | 把对象加入集合 |
| **`has(object)`** | 检查对象是否在集合中 |
| **`delete(object)`** | 从集合中移除对象 |

**`WeakSet` 不是 `Set` 的子类**，但与 Map/WeakMap 一样，**API 的公共部分被有意对齐**。

> [!question] 既然拿不到里面的对象，WeakSet 有什么用？
> 答案就在本节的比喻里：**你可以检查"你手上的某个对象"是否在集合里。** 这适用于检查**你之前是否在代码的某个部分见过这个对象**（即你把它加入集合的那段代码）。

#### Use Case: Tracking（p352）

**场景**：在"使用"一个对象之前，你需要知道它过去是否被"使用"过，但**不想把这个状态作为标志存在对象上**（可能因为那样其他代码就能看到；也可能因为那不是你的对象）。例如某种**一次性访问令牌**。

**清单 12-7 `single-use-object.js`**：

```javascript
const SingleUseObject = (() => {
    const used = new WeakSet();
 
    return class SingleUseObject {
        constructor(name) {
            this.name = name;
        }
        use() {
            if (used.has(this)) {
                throw new Error(`${this.name} has already been used`);
            }
            console.log(`Using ${this.name}`);
            used.add(this);
        }
    };
})();
 
const suo1 = new SingleUseObject("suo1");
const suo2 = new SingleUseObject("suo2");
suo1.use();                               // Using suo1
try {
    suo1.use();
} catch (e) {
    console.error("Error: " + e.message); // Error: suo1 has already been used
}
suo2.use();                               // Using suo2
```

#### Use Case: Branding（p353）

**Branding 是 tracking 的另一种形式**：假设你在设计一个库，库提供对象给外部，之后又**接收**这些对象来做某些事。若库需要**绝对确定**拿回来的对象**确实出自库代码**、不是使用方伪造的，就可以用 `WeakSet`。

**清单 12-8 `only-accept-known-objects.js`**：

```javascript
const Thingy = (() => {
    const known = new WeakSet();
    let nextId = 1;
 
    return class Thingy {
        constructor(name) {
            this.name = name;
            this.id = nextId++;
            Object.freeze(this);
            known.add(this);
        }
 
        action() {
            if (!known.has(this)) {
                throw new Error("Unknown Thingy");
            }
            // Code here knows that this object was created
            // by this class
            console.log(`Action on Thingy #${this.id} (${this.name})`);
        }
    }
})();
 
// In other code using it:
 
// Using real ones
const t1 = new Thingy("t1");
t1.action(); // Action on Thingy #1 (t1)
const t2 = new Thingy("t2");
t2.action(); // Action on Thingy #2 (t2)
 
// Trying to use a fake one
const faket2 = Object.create(Thingy.prototype);
faket2.name = "faket2";
faket2.id = 2;
Object.freeze(faket2);
faket2.action(); // Error: Unknown Thingy
```

> [!note] 机制说明
> `Thingy` 类创建带 `id` 和 `name` 属性的对象，然后 **`Object.freeze(this)`** 冻结它们：属性只读且不可重新配置、不能增删属性、**原型不能改变**。
> 之后若代码在某个 `Thingy` 对象上调 `action`，`action` 会去 `known` 集合里检查该对象**是否是真正的 Thingy 对象**；不是就拒绝执行。
> **由于集合是 `WeakSet`，这不妨碍 `Thingy` 对象被 GC。**
> 伪造对象即使 `Object.create(Thingy.prototype)` 并复制了 `name`/`id` 再冻结，也**不在 `known` 里** → 报错。

### Old Habits to New（p354）

#### Use Maps Instead of Objects for General-Purpose Maps（p354）

```javascript
// Old habit: Using objects as general-purpose maps:
const byId = Object.create(null); // So it has no prototype
for (const entry of entries) {
    byId[entry.id] = entry;
}
// Later
const entry = byId[someId];
```

```javascript
// New habit: Use a Map instead:
const byId = new Map();
for (const entry of entries) {
    byId.set(entry.id, entry);
}
 
// Later
const entry = byId.get(someId);
```

> [!note] 理由
> **Map 更适合做通用映射**，而且**不会强制把键变成字符串**。

#### Use Sets Instead of Objects for Sets（p354）

```javascript
// Old habit: Using objects as pseudo-sets:
const used = Object.create(null);
// Marking something as "used"
used[thing.id] = true;
// Check later if something was used
if (used[thing.id]) {
    // ...
}
```

```javascript
// New habit: Use a Set instead:
const used = new Set();
// Marking something as "used"
used.add(thing.id);          // Or possibly just use `thing` directly
// Check later if something was used
if (used.has(thing.id)) {    // Or possibly just use `thing` directly
    // ...
}
```

```javascript
// Or if appropriate, a WeakSet:
const used = new WeakSet();
// Marking something as "used"
used.add(thing);
// Check later if something was used
if (used.has(thing)) {
    // ...
}
```

#### Use WeakMaps for Storing Private Data Instead of Public Properties（p355）

```javascript
// Old habit: Using a naming convention, such as an underscore (_) prefix,
// to indicate that a property on an object is private...
class Example {
    constructor(name) {
        this.name = name;
        this._counter = 0;
    }
    get counter() {
        return this._counter;
    }
    incrementCounter() {
        return ++this._counter;
    }
}
```

```javascript
// New habit: Use a WeakMap instead, so the data is truly private:
const Example = (() => {
    const counters = new WeakMap();
 
    return class Example {
        constructor(name) {
            this.name = name;
            counters.set(this, 0);
        }
        get counter() {
            return counters.get(this);
        }
        incrementCounter() {
            const result = counters.get(this) + 1;
            counters.set(this, result);
            return result;
        }
    }
})();
```

> [!warning] 这个"新习惯"有两条重要保留意见（作者原话，p356）
> 1. **用 WeakMap 增加了代码复杂度**；在具体场景下，**隐私上的收益是否值得这个复杂度代价，不一定**。许多语言有 "private" 属性却**仍然让人能访问**它们（例如 **Java 的 private 字段可通过反射访问**）。所以**只用命名约定其实并不比 Java 的 private 属性差多少**（尽管访问起来**确实比用 Java 反射更容易**）。
> 2. **用不了多久，class 语法（至少）就会提供不需要 WeakMap 的私有字段方式**（第 18 章）。**现在就养成"用 WeakMap 存私有数据"的习惯，可能只是为你自己安排了一次将来的重构。**
>
> **结论：这是个案判断。** 有些信息**真的需要**对代码严格私有（**记住：没有任何东西对调试器是私有的**）；另一些信息大概**用个约定标一下"别用这个"就够了**。

> [!question] 第 12 章自测
> 1. 用对象做通用 map 有哪 4 个问题？Map 对应解决了什么？
> 2. Map 里为什么不该用 `delete` 运算符 / `in` / `hasOwnProperty`？
> 3. `get` 返回 `undefined` 有哪两种可能？怎么区分？
> 4. Map 的键比较用什么算法？与 `===` 的差别？为什么不能有 `-0` 键？
> 5. Map 条目顺序的三条规则是什么（更新 / 删除再添加 / 各迭代器）？
> 6. `Map.prototype.entries` 与 `Map.prototype[Symbol.iterator]` 是什么关系？
> 7. Set 里哪三个方法/属性指向同一个函数？
> 8. 规范对 Map/Set 的性能要求原话是什么？
> 9. WeakMap 为什么不可迭代？它只提供哪三个方法？
> 10. "值引用回键"会不会阻止条目被清理？规范的原话是什么？
> 11. WeakSet 的两个典型用例分别是什么？branding 为什么要配合 `Object.freeze`？
> 12. 作者对"用 WeakMap 存私有数据"这个新习惯给出的两条保留意见是什么？

---

## 第 13 章 Modules（p357）

> [!abstract] 本章主线
> ES2015 标准化了模块（**ESM** = ECMAScript Module），让代码能被切成小而可维护的片段、按需组合。
> 五条主线：**模块基础**（export/import 语法）→ **模块说明符**（浏览器 vs Node.js）→ **导入是"活绑定"且只读** → **加载三阶段**（Fetching/Parsing → Instantiation → Evaluation，以及 TDZ 与循环依赖）→ **动态 import / tree shaking / 打包 / import.meta / worker 模块**。
> 关键机制词：**module record、module map、module environment object、indirect binding**。

> [!warning] 语料缺失说明
> 原书 **第 375 页的「TABLE 13-2: Export Statements and Export Entries」**其表格内容**未出现在抽取的语料中**（该页只有空白行）。表 13-1（import 形式 → ImportEntry 字段）完整保留，已记入下文；**表 13-2 请回看原书**。

### What's in This Chapter（p357）

| 覆盖项 |
|---|
| Modules introduction |
| `import` and `export` |
| How modules are loaded |
| Dynamic import: `import()` |
| Tree shaking |
| Bundlers |
| `import.meta` |

代码下载：<https://thenewtoys.dev/bookcode> 或 <https://www.wiley.com/go/javascript-newtoys>。

### Introduction to Modules（p357）

**历史**（为什么需要 ESM）：

| 时代 | 做法 |
|---|---|
| 早年 | 直接把代码放进**全局命名空间** |
| 之后 | 因为全局命名空间太拥挤，把代码**包进包装函数（scoping function）**；有时让该函数返回一个对象（有时叫 **namespace object**）并赋给**单个全局变量**——即 **revealing module pattern** |
| 项目变大后 | 遇到**命名冲突**、**复杂的依赖关系**、**如何把代码切成合适大小的文件**等问题 → 催生了**互不兼容**的各种方案：**CommonJS（CJS）**、**Asynchronous Module Definition（AMD）**及其变体 |

> [!note] 多个互不兼容的标准让程序员、工具作者、库作者、以及任何想混用不同来源模块的人都很难受。**ES2015 因此标准化了模块**——为工具和作者提供了**大体上共同的**语法与语义（后面会讲这个"大体上"的例外是什么）。
> 缩写：**ESM 模块**（ECMAScript Module），区别于 CJS 模块、AMD 模块等。

### Module Fundamentals（p358）

**模块的定义与性质**：

- 模块是**自己"编译单元"（宽松说就是文件）**里的一段代码；
- **有自己的作用域**（不像脚本那样在全局作用域运行）；
- 可以加载其他模块，**从它们 import** 东西（函数、变量等）；
- 可以 **export** 东西供其他模块 import；
- 一组互相 import 的模块构成一张**图**，通常叫 **module tree**（图 13-1）。

> [!info] 建议复习原书图表：第 358 页 - 图 13-1
> 模块 A / B / C 互相 `uses`。核心结论：**模块之间是"图"关系（可含环）**，而加载顺序由三阶段机制与深度优先遍历决定，与"谁写在前面"无关。

| 术语 | 说明 |
|---|---|
| **module specifier** | 说明去哪儿找模块的字符串。引擎与宿主环境协作加载 |
| **realm** | 脚注 1（回顾第 5 章）：代码所在的**整体容器**——它的全局环境、该环境的内建对象（`Array`/`Object`/`Date` 等）、加载进该环境的所有代码、以及其他状态。**一个浏览器窗口（标签页/窗口/iframe）是一个 realm；一个 web worker 是一个 realm，与创建它的窗口的 realm 相分离** |
| **每 realm 只加载一次** | 引擎**每个 realm 只加载某模块一次**；多个模块使用同一模块时**共享同一份副本**（但**不跨 realm**，见后文） |
| **导出种类** | 一个模块可以有**命名导出**和/或**单个默认导出** |

**导出**：用 `export` 声明开头。

```javascript
export function example() {
    // ...
}
export let answer = 42;
```

**导入**（静态 import 声明）：`import` 关键字 + 要导入的东西 + `from` + **模块说明符字符串字面量**。

```javascript
import { example } from "./mod.js";
import { answer } from "./mod.js";
// or
import { example, answer } from "./mod.js";
```

> [!note] 花括号的含义
> **花括号表示导入的是命名导出**（细节稍后讲）。

**默认导出**（注意 `default` 关键字）：

```javascript
export default function example() {
    // ...
}
```

一个模块**只能有一个默认导出**（或零个）。导入时**没有花括号**：

```javascript
import example from "./mod.js";
```

**只为副作用导入**：

```javascript
import "./mod.js";
```

> [!warning] 五条硬性限制（p359，必背）
> 1. **只有模块里的代码能用这些声明式 `export`/`import`**，非模块代码不行。非模块代码**可以用动态 import**，但**不能 export 任何东西**。
> 2. **`import`/`export` 声明只能出现在模块的顶层作用域**，**不能在任何控制流结构里**（循环、`if` 等）：
>    ```javascript
>    if (a < b) {
>        import example from "./mod.js"; // SyntaxError: Unexpected identifier
>        example();
>    }
>    ```
> 3. 模块**只能导出它声明的东西，或重新导出它导入的东西**——**不能导出一个全局变量**（因为它没声明它）。
> 4. **模块不能声明全局变量**（因为模块代码不在全局作用域运行）。*（它可以给全局对象加属性，例如浏览器上 `window.varName = 42`，或用第 17 章的 `[[globalThis]]`，但**那不是声明**。）*
> 5. **导入一个导出会创建一个只读的、"活"的间接绑定（indirect binding）**：可以读它的值（**包括看到原模块改变后的新值**），但**不能直接改**。

#### The Module Specifier（p360）

```javascript
import { example } from "./mod.js";
//                     ^^^^^^^^^^ 模块说明符
```

| 要点 | 说明 |
|---|---|
| 必须是**字符串字面量** | 不能是"求值得到字符串的表达式"——因为声明是**静态形式**（引擎和环境必须**不运行代码**就能解释它们）。单引号双引号皆可 |
| 规范几乎没规定 | **模块说明符字符串的形式与语义交给宿主环境** —— 这正是引言里那个"**大体上**共同"的例外所在 |
| 各环境自己定义 | **Web** 的由 **HTML 规范**定义；**Node.js** 的由 Node.js 定义 |
| 趋势 | 各大环境的团队**意识到模块是跨环境创建的**，正努力避免不必要的差异 |

#### Basic Named Exports（p360）

**方式 1：内联**（在声明/定义处加 `export`）

```javascript
export let answer = 42;
export var question = "Life, the Universe, and Everything";
export const author = "Douglas Adams";
export function fn() {
    // ...
}
export class Example {
    // ...
}
```

> [!note] 要点
> 每个语句/声明**与不导出时完全一样，只是在前面加了 `export`**。函数声明和类声明**仍然是声明而非表达式**（所以**后面没有分号**）。
> 上面创建了 5 个命名导出：`answer`、`question`、`author`、`fn`、`Example`。

```javascript
import { answer, question } from "./mod.js";   // 只挑需要的
```

> [!warning] 花括号**不是**解构（p361，必记）
> 虽然花括号让 import 看起来有点像第 7 章的**对象解构**，但它**不是解构**。**import 语法与解构完全独立**：
> - **不允许嵌套**；
> - **重命名方式不同**；
> - **不允许默认值**。
> 它们是**语法表面相似、实质不同的两种东西**。

**方式 2：单独的 export 声明**（可与声明处分离）

```javascript
let answer = 42;
var question = "Life, the Universe, and Everything";
const author = "Douglas Adams";
function fn() {
    // ...
}
class Example {
    // ...
}
export { answer, question, author, fn, Example };
```

- 可以有多条单独声明：`export { answer }; export { question, author, fn, Example };`
- 单独声明的**主要用例**是"把所有导出集中在一处"的编码风格。
- 位置自由：**末尾、开头、中间都可以**。风格可混用（虽然大概不是最佳实践）。
- **唯一真正的限制：导出名必须唯一** —— 不能两次用 `answer` 这个名字导出，也不能同时导出一个名为 `answer` 的变量和一个名为 `answer` 的函数。
- 但**可以把同一样东西导出两次**（不常见）：重命名其中一个导出，或**同时作为命名导出和默认导出**（例如用主名导出函数、同时用别名导出）。

#### Default Export（p362）

| 要点 | 说明 |
|---|---|
| 本质 | **就像名为 `default` 的命名导出**，但有**专门的语法**，且**不会创建名为 `default` 的局部绑定** |
| 写法 | `export` 后加 `default` 关键字 |
| 导入方命名 | **导入者可以使用任意名字**，且**不加花括号** |
| 数量 | 一个模块**只能有一个**默认导出；多于一个 `export default` 是错误 |

```javascript
export default function example() {
    // ...
}
```

```javascript
import x from "./mod.js";        // 名字随便取
import example from "./mod.js";  // 可以用原名
import ex from "./mod.js";       // The name of the import doesn't have to be "example"
// WRONG (for importing a default export)
import { example } from "./mod.js";   // 因为这不是命名导出
```

**也可以先声明再单独导出为默认**：

```javascript
function example() {
}
export default example;
```

**第二种形式：导出任意表达式的结果**

```javascript
export default 6 * 7;
```

> [!note] 这一形式的本质（p362）
> **完全像一个 `let` 导出，只是没有模块代码可用来访问它的标识符**。如果变量能叫 `*default*`，那么
> ```javascript
> export default 6 * 7;
> ```
> 就等同于（概念上，语法不合法）：
> ```javascript
> // Conceptual, not valid syntax
> let *default* = 6 * 7;
> export default *default*;
> ```
> 但 `*default*` **对模块代码不可访问**。
> - 虽然规范**技术上**让这个任意表达式导出创建的是**等价于 `let` 变量**（不是 `const`），但**没有任何代码能改变它的值**，所以**它实际上是常量**。
> - 因为这一形式**要求值一个表达式**，和 `let` 导出一样，**在逐步执行到该导出声明之前它没有值** —— 在那之前它处于 **TDZ**。

> [!info] 导出匿名的函数/类声明（p363 inset，冷知识）
> ```javascript
> export default function() { /*...*/ }
> ```
> 这是**一个被导出的函数声明，不是函数表达式**。**默认导出是唯一可以出现"没有名字的函数声明"的地方**；结果函数的**名字是 `default`**。因为是函数声明，它**像所有函数声明一样被提升**（函数在模块的逐步执行开始前就已创建），虽然这一点很少重要。
> 匿名类声明同理，同样**只在默认导出时允许**：
> ```javascript
> export default class { /*...*/ }
> ```
> 但因为是**类声明**，**类直到执行到该声明时才被创建**；在那之前它处于 **TDZ**。

#### Using Modules in Browsers（p363）

- 典型做法：用**单个入口模块**启动整个模块树的加载（也可以有多个）。
- 用 **`type="module"`** 告诉浏览器 script 元素里的代码是模块：

```html
<script src="main.js" type="module"></script>
```

**清单 13-1 / 13-2 / 13-3 —— 最简单的浏览器模块示例**：

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Simple Module Example</title>
</head>
<body>
<script src="./simple.js" type="module"></script>
</body>
</html>
```

```javascript
// simple.js — entry point module
import { log } from "./log.js";
 
log("Hello, modules!");
```

```javascript
// log.js
export function log(msg) {
    const p = document.createElement("pre");
    p.appendChild(document.createTextNode(msg));
    document.body.appendChild(p);
}
```

> [!note] 关键点
> **`log.js` 在 HTML 里没有任何地方列出** —— `simple.js` 对它的依赖由 **import 语句**表达。
> 你**可以**在 `simple.js` 的 script 标签之前再加一个 `log.js` 的 script 标签，也许是为了**更早开始加载**，但**通常没必要**（而且即便加了，`log.js` **仍然只会被加载一次**）。

##### Module Scripts Don't Delay Parsing（p364）

- **`type="module"` 的 script 标签不会在脚本获取和执行期间阻塞 HTML 解析**（非模块 script 标签会）。模块及其依赖**与解析并行加载**；模块代码在**解析完成时**（或它加载完成时，**取较晚者**）运行。
- 这**就是带 `defer` 属性的 script 标签的处理方式** —— 实际上 **`script type="module"` 隐式带有 `defer`**（**显式指定 `defer` 没有额外效果**）。

> [!warning] 与 `defer` 的一处差别
> **`defer` 属性只延迟"通过 `src` 从外部资源加载内容"的脚本**，**不延迟内联内容的 script 标签**；而 **`type="module"` 也会延迟内联内容的脚本**。

> [!note] 依赖的预加载
> 虽然模块代码要等 HTML 解析完才运行，但**浏览器与引擎会协作**在解析 HTML 的**同时**确定模块的依赖（从 import 声明）并**并行拉取**依赖模块。**模块代码不必运行就能加载其依赖**，因为**模块是可静态分析的**。

- 与非模块 script 一样，可以加 **`async`** 属性让浏览器**一准备好就运行**模块代码，**即使 HTML 解析还没完成**。

> [!info] 建议复习原书图表：第 365 页 - 图 13-2（`<script>` vs `<script async>` vs `<script type="module">` vs `<script type="module" async>` vs `<script defer>` 的时序对比）
> 该图源自 WHAT-WG HTML 规范中描述 `async` 与 `defer` 属性的示意图（<https://html.spec.whatwg.org/multipage/scripting.html#attr-script-defer>）。
> 核心结论：**`type="module"` 默认等价于 `defer`；加 `async` 则变成"一就绪就执行"**，两者在"是否阻塞 HTML Parser"与"执行时机"上明显不同。

##### The nomodule Attribute（p365）

想**给支持模块的浏览器喂模块、给不支持的浏览器（如 IE）喂非模块脚本**，可在非模块脚本上加 **`nomodule`**：

```html
<script type="module" src="./module.js"></script>
<script nomodule src="./script.js"></script>
```

> [!warning] 已知问题
> **Internet Explorer 会下载两个文件**，尽管它只运行 `script.js`。**Safari 有若干版本也这样，Edge 也是**（甚至在它加入模块支持之后）——**不过两者现在都已修复**。

**变通方案：用内联代码来决定加载哪个**：

```html
<script type="module">
import "./module.js";
</script>
<script nomodule>
document.write('<script defer src="script.js"><\/script>');
</script>
```

（如果你不喜欢 `document.write`——很多人不喜欢——可以用 `createElement` + `appendChild`。）

##### Module Specifiers on the Web（p366）

**HTML 规范（写作时）把模块说明符定义得相当窄**，以便将来扩展：**要么是绝对 URL，要么是以 `/`（slash，规范称 solidus）、`./`（dot slash）、`../`（dot dot slash）开头的相对 URL**。

- **相对 URL 的解析基准**：像 CSS 文件里的 URL 一样，**相对于 import 声明所在的资源**，**不是**基准文档。
- **模块由其解析后的 URL 标识**（所以指向同一模块的不同相对路径会解析成同一个模块）。

```javascript
import /*...*/ "http://example.com/a.js"; // Absolute URL
import /*...*/ "/a.js";                   // Starts with /
import /*...*/ './b.js';                  // Starts with ./
import /*...*/ "../c.js";                 // Starts with ../
import /*...*/ './modules/d.js';          // Starts with ./
```

```javascript
import /*...*/ "fs";     // 无效（目前）
import /*...*/ "f.js";   // 无效（目前）
```

> [!note] 为什么同目录也必须写 `./`
> 为了让**裸名字**（如 `"mod.js"`、`"mod"`）的含义**留待将来定义**。目前的提案之一 **import maps**（<https://wicg.github.io/import-maps/>）允许页面**定义"模块说明符 → URL"的映射**，这样模块内容可以使用裸名字，同时让宿主页面灵活决定这些模块实际位置。**该提案当时仍在变动中，但看起来会推进。**

| 其他要点 | 说明 |
|---|---|
| **必须带扩展名** | 没有默认扩展名。用哪个扩展名由你定，同非模块脚本 |
| **`.js` vs `.mjs`** | 许多人坚持 `.js`；也有人选 **`.mjs`** 以标明"这是模块而非脚本"。**若用 `.mjs`，务必把 web 服务器配成以 `text/javascript` MIME 类型提供该文件**——因为**模块没有自己的 MIME 类型** |
| **作者观点** | "**模块是新的常态，所以我坚持用 `.js`**" |

#### Using Modules in Node.js（p366）

- Node.js **同时支持**原生 ESM 与它原本的 **CommonJS 风格（CJS）模块**。
- **写作时 ESM 支持仍标记为 "experimental"，但已相当成熟**：**v12（含 v12 LTS）需要 `--experimental-modules` 开关**；**v13 及以上不再需要**。

> [!info] 版本差异提醒（p366 inset）
> **v8–v11 的 ESM 支持主要基于文件扩展名**；本节描述的是 **v12 及以上的新行为**。

**因为 Node.js 早有自己的 CJS 模块系统，使用 ESM 必须显式"选择加入"，三种方式之一**：

| # | 方式 |
|---|---|
| 1 | 项目里有 **`package.json`，其 `type` 字段值为 `"module"`** |
| 2 | ESM 模块文件使用 **`.mjs`** 扩展名 |
| 3 | 把字符串传给 `node` 时（`--eval`、`--print` 参数，或管道输入），指定 **`--input-type=module`** |

（这**既适用于你给 `node` 命令的入口点，也适用于你 ESM 代码里 import 的任何模块**。）

```json
{
    "name": "mypackage",
    "type": "module",
    ...other usual fields...
}
```

**清单 13-4 / 13-5 / 13-6 —— Node.js 模块示例**：

```javascript
// index.js — main entry point
import { sum } from "./sum.js";
 
console.log(`1 + 2 = ${sum(1, 2)}`);
```

```javascript
// sum.js
export function sum(...numbers) {
    return numbers.reduce((a, b) => a + b);
}
```

```json
{
  "name": "modexample",
  "type": "module"
}
```

运行方式：

```bash
node --experimental-modules index.js   # v12
node index.js                          # v13 及以上
```

（若去掉 `package.json` 里的 `type` 字段或改成 `"commonjs"`，则可通过把文件名改成 `index.mjs` 和 `sum.mjs` 来使用 ESM —— **文件名和 import 语句里的名字都要改**。）

**导入时的扩展名规则（p368）**：

| 导入对象 | 是否带扩展名 |
|---|---|
| **模块文件**（默认） | **必须带**（`./sum.js`，不能只写 `./sum`） |
| **内建包**（如 `"fs"`）或 **`node_modules` 里的包** | **用裸名字**，不带扩展名 |

```javascript
import fs from "fs";
 
fs.writeFile("example.txt", "Example of using the fs module\n", "utf8", err => {
    // ...
});

// 内建模块也都提供命名导出，所以也可以这样写：
import { writeFile } from "fs";
 
writeFile("example.txt", "Example of using the fs module\n", "utf8", err => {
    // ...
});
```

**与 CJS 的互操作（p368，必记）**：

| 方向 | 支持情况 |
|---|---|
| **ESM 导入 `.cjs` 文件** | 无论 `package.json` 里 `type` 是什么，**Node.js 都会把它当 CJS 模块加载**：`import example from "./example.cjs";` |
| **ESM 导入 CJS** | 可以。**CJS 模块里的 `exports` 值被当作默认导出** |
| **CJS 导入 ESM** | **只能通过动态 import** |

```javascript
// mod.cjs
exports.nifty = function() { };
```

```javascript
// ESM 侧
import mod from "./mod.cjs";
const { nifty } = mod;
```

> [!warning] 为什么不能写成 `import { nifty } from "./mod.cjs"`
> 因为那是**静态 import 声明**，必须**可静态分析**；而 **CJS 的导出是动态的、不是静态的**（你用运行时代码给 `exports` 对象赋值来指定导出）。
> 支持从 CJS 做命名导入**需要改动 JavaScript 规范**以允许动态的命名导出。相关讨论一直在进行，但**目前（或可能永远）CJS 的 exports 值只作为默认导出被支持**（**即便使用动态 import 也是如此**）。

##### Module Specifiers in Node.js（p368）

- 导入模块文件时，Node.js 的说明符**默认与 Web 定义的非常相似**：**绝对或相对文件名**（而非 URL），**扩展名必需**。
- **"扩展名必需"这一条与 Node.js 的 CJS 模块加载器不同** —— CJS 加载器允许省略扩展名，然后依次尝试各种扩展名（`.js`、`.json` 等）。**但可以用命令行参数启用那种行为**：

```bash
# v12
node --experimental-modules --es-module-specifier-resolution=node index.js
# v13（不再需要 modules 开关）
node --experimental-specifier-resolution=node index.js
```

启用后可写 `import { sum } from "./sum";`。

- 导入**内建包**或 **`node_modules` 里安装的包**时用**裸名字**：`import { writeFile } from "fs";`

##### Node.js is Adding More Module Features（p369）

Node.js 不止有 `package.json` 的 `type` 属性和本节描述的基础特性，**还有很多工作在进行中**——**export maps**、各种包特性等。**写作时多数仍处于相对早期阶段**，作者因此不展开细节（细节是移动靶）。可在 Node.js 网站的 ECMAScript Modules 部分了解：<https://nodejs.org/api/esm.html>。

### Renaming Exports（p369）

```javascript
let nameWithinModule = 42;
export { nameWithinModule as exportedName };
```

```javascript
import { exportedName } from "./mod.js";
```

- `nameWithinModule` **只在模块内部使用**，对外不可见。
- **只能在"单独导出"时重命名，内联导出时不行**（所以 `export let nameWithinModule` 这种写法不能重命名）。

**创建别名**（例如第 10 章学过的 `trimLeft`/`trimStart` 那种情况）：可以**内联导出一个名字，再用重命名导出另一个名字**：

```javascript
export function expandStart() {       // expandStart is the primary name
    // ...
}
export { expandStart as expandLeft }; // expandLeft is an alias
```

这创建了**两个导出**（`expandStart` 与 `expandLeft`），指向**同一个函数**。

**也可用重命名语法创建默认导出**（**不是最佳实践**）：

```javascript
export { expandStart as default }; // Not best practice
```

> [!note] 为什么等价
> 因为默认导出**就像一个名为 `default` 的命名导出**，所以上式等价于 `export default expandStart;`。

### Re-Exporting Exports from Another Module（p370）

```javascript
export { example } from "./example.js";
```

这叫 **indirect exports（间接导出）**。

**典型用例：roll-up（汇总）模块**。假设你在写一个类 jQuery 的 DOM 操作库：

- 写成**单个巨型模块** → 任何使用它的代码都必须引用那一个模块，**把该模块的全部代码都带进内存**，即使只用一部分（大概如此，详见后文 tree shaking）。
- 更好的做法：**拆成更小的部分**让使用者按需导入：

```javascript
import { selectAll, selectFirst } from "./lib-select.js";
import { animate } from "./lib-animate.js";
// ...code using selectAll, selectFirst, and animate...
```

- 同时对"可能用到全部功能"或"不在乎全量加载"的项目，提供一个 **roll-up 模块**（如 `lib.js`）：

```javascript
export { selectAll, selectFirst, selectN } from "./lib-select.js";
export { animate, AnimationType, Animator } from "./lib-animate.js";
export { attr, hasAttr } from "./lib-manipulate.js";
// ...
```

```javascript
import { selectAll, selectFirst, animate } from "./lib.js";
// ...code using selectAll, selectFirst, and animate...
```

**维护问题 → `export *`**：显式列出导出有维护负担（给 `lib-select.js` 加了新导出，很容易忘了更新 `lib.js`）。因此有个特殊形式：

```javascript
export * from "./lib-select.js";
export * from "./lib-animate.js";
export * from "./lib-manipulate.js";
// ...
```

> [!warning] `export *` **不会导出目标模块的默认导出**，只导出命名导出。

> [!warning] 再导出**只创建导出，不会把该项导入本模块的作用域**
> ```javascript
> export { example } from "./mod.js";
> console.log(example); // ReferenceError: example is not defined
> ```
> 如果你既要导入又要导出，**两件事分开做**：
> ```javascript
> import { example } from "./mod.js";
> export { example };
> console.log(example);
> ```

**再导出时可改名**：

```javascript
export { example as mod1_example } from "./mod1.js";
export { example as mod2_example } from "./mod2.js";
```

（把 `mod1.js` 的 `example` 再导出为 `mod1_example`，`mod2.js` 的 `example` 再导出为 `mod2_example`。）

### Renaming Imports（p371）

```javascript
import { example as aExample } from "./a.js";
import { example as bExample } from "./b.js";
 
// Using them
aExample();
bExample();
```

- 导入**默认导出**时你**本来就在自己起名**，所以 `as` 从句**不适用**：

```javascript
import someName from "./mod.js";
import someOtherName from "./mod.js";
console.log(someName === someOtherName); // true
```

- 也可以用重命名形式导入默认导出（**不是最佳实践**）：

```javascript
import { default as someOtherName }; // Not best practice
```

### Importing a Module's Namespace Object（p371）

```javascript
import * as mod from "./module.js";
mod.example();              // example called
console.log(mod.something); // something
mod.default();              // default called
```

**module namespace object（模块命名空间对象）的性质（p372，必记）**：

| 性质 | 说明 |
|---|---|
| **不是模块本身** | 它是一个**独立的对象** |
| 何时创建 | **第一次被请求时**才构造（**如果没人请求，根本不会构造**）；**一旦构造，其他模块再请求同一模块的命名空间对象时会复用** |
| 属性 | 包含该模块**所有导出**的属性（有默认导出时，其属性名当然是 `default`） |
| 值是动态的 | 属性的值会**随源模块改变其导出的值而动态更新**（如果它改变的话） |
| **只读** | 属性**不可写**，也**不能添加新属性** |

### Exporting Another Module's Namespace Object（p372）

**ES2020 的一项规范性改动**（快速推进了提案 <https://github.com/tc39/proposal-export-ns-from>）：模块可以提供一个**解析为另一个模块命名空间对象的导出**。

```javascript
// In module1.js
export * as stuff from "./module2.js";
```

这在 `module1.js` 里创建了一个名为 `stuff` 的命名导出；导入它时，导入的是 `module2.js` 的模块命名空间对象。于是下面两种写法**做同样的事**：

```javascript
// In module3.js
import { stuff } from "./module1.js";
// 和
import * as stuff from "./module2.js";
```

> [!note] 意义
> ① **在构建 rollup 模块时有用**；② **改善了 import 形式与 `export...from` 形式之间的对称性**：
>
> | import 形式 | 对应的 `export...from` 形式 |
> |---|---|
> | `import { x } from "./mod.js";` | `export { x } from "./mod.js";` |
> | `import { x as v } from "./mod.js";` | `export { x as v } from "./mod.js";` |
> | `import * as name from "./mod.js";` | **`export * as name from "./mod.js";`** |

### Importing a Module Just for Side Effects（p373）

```javascript
import "./mod.js";
```

- 假设这行在 `main.js` 里：它把 `mod.js` 加进 `main.js` 需要的模块列表，但**不从它导入任何东西**。
- 加载 `mod.js` 会**运行它的顶层代码**（在加载完它依赖的模块之后）—— 所以这适用于**你只需要该模块顶层代码的副作用**的场景。

> [!tip] 一般建议
> **一般来说，模块的顶层代码最好不要有副作用**；但对于偶尔确实需要例外的用例，这提供了一种触发方式。
> 前面 **`nomodule`** 一节就见过一个可能的用例：为支持模块的浏览器提供模块入口、为不支持的提供非模块入口，**同时避免某些浏览器（IE、一些旧版 Safari 和 Edge 等）把两份代码都下载下来**。

### Import and Export Entries（p373）

引擎解析模块时会建立两张列表：**import entries**（导入项）与 **export entries**（导出项）。规范用它们描述模块的加载与链接。**你的代码不能直接访问这些列表**，但了解它们有助理解后面几节。

#### Import Entries（p373）

每个 import entry 有**三个字段**：

| 字段 | 说明 |
|---|---|
| **`[[ModuleRequest]]`** | import 声明里的**模块说明符字符串** —— 说明导入来自哪个模块 |
| **`[[ImportName]]`** | 被导入东西的名字。**如果导入的是模块命名空间对象，则为 `"*"`** |
| **`[[LocalName]]`** | 用于该导入项的**局部标识符（绑定）名**。通常与 `[[ImportName]]` 相同，但若用了 `as` 重命名则可能不同 |

> [!info] 建议复习原书图表：第 374 页 - 表 13-1（Import Statements and Import Entries）
> 该表强烈基于规范里的 "Table 44 (Informative): Import Forms Mappings to ImportEntry Records"。核心结论：**一行 import 声明会展开成若干条 import entry，`ImportName` / `LocalName` 的组合完整刻画了"从哪个模块、以什么名字、绑到本地什么名字"**。
>
> | IMPORT STATEMENT FORM | `[[ModuleRequest]]` | `[[ImportName]]` | `[[LocalName]]` |
> |---|---|---|---|
> | `import v from "mod";` | `"mod"` | `"default"` | `"v"` |
> | `import * as ns from "mod";` | `"mod"` | `"*"` | `"ns"` |
> | `import {x} from "mod";` | `"mod"` | `"x"` | `"x"` |
> | `import {x as v} from "mod";` | `"mod"` | `"x"` | `"v"` |
> | `import "mod";` | **不创建 ImportEntry Record** | | |

> [!note] 为什么"只为副作用"的 import 不产生 import entry
> 因为这张列表**专门关于"模块导入了哪些东西（绑定）"**。**模块请求了哪些其他模块**是**另一张列表**（同样在解析时创建）——**只为副作用的 import 会出现在那张表上**。
> 这张 entries 列表告诉引擎"**加载这个模块需要什么**"。

#### Export Entries（p374）

每个 export entry 有**四个字段**：

| 字段 | 说明 |
|---|---|
| **`[[ExportName]]`** | 导出的名字（其他模块导入时用的名字）。**默认导出时为字符串 `"default"`**。**对于 `export * from` 声明，它是 `null`**（改用那个模块的导出列表） |
| **`[[LocalName]]`** | 被导出的**局部标识符（绑定）名**。通常与 `[[ExportName]]` 相同，重命名时不同。**对于 `export ... from` 再导出，它是 `null`**（不涉及局部名字） |
| **`[[ModuleRequest]]`** | 对再导出而言，是 `export ... from` 声明里的模块说明符字符串。**模块自己的导出为 `null`** |
| **`[[ImportName]]`** | 对再导出而言，是**另一个模块里那个导出的名字**。通常与 `[[ExportName]]` 相同，若用了 `as` 则可能不同。**模块自己的导出为 `null`** |

> [!info] 建议复习原书图表：第 375 页 - 表 13-2（Export Statements and Export Entries）
> > [!warning] 语料缺失：该表基于规范 "Table 46 (Informative): Export Forms Mappings to ExportEntry Records"，但**其表格内容未出现在抽取的语料中**（第 375 页只剩空白行）。**请回看原书第 375 页**。
> 这张 entries 列表告诉引擎"**加载这个模块时它能提供什么**"。

### Imports Are Live and Read-Only（p376）

- 导入一个东西时，你得到的是**一个只读的、活（live）的绑定**，称为 **indirect binding（间接绑定）**，指向原始的那个东西。
- **只读** → 你的代码**不能给该绑定赋新值**；
- **活** → 你的代码**能看到原模块给它赋的新值**。

**清单 13-7 `mod.js`**：

```javascript
const a = 1;
let c = 0;
export { c as counter };
export function increment() {
    ++c;
}
```

**清单 13-8 `main.js`**：

```javascript
import { counter, increment as inc } from "./mod.js";
console.log(counter); // 0
inc();
console.log(counter); // 1
counter = 42;         // TypeError: Assignment to constant variable.
```

> [!note] 报错信息因引擎而异
> 清单里显示的是 **V8（Chrome）当前的消息**；**SpiderMonkey（Firefox）说的是 `TypeError: "counter" is read-only`**。

**底层机制（回顾第 2 章「Bindings」+ 图 13-3 / 13-4）**：

- 变量、常量等标识符**概念上都是环境对象里的绑定**（很像对象的属性）：有**名字**、**是否可变的标志**、**当前值**。
- **每个模块都有一个 module environment object**（**别和 "module namespace object" 混淆**，它们是不同的东西）。
- 模块环境对象里有**该模块所有导出与导入的绑定**（但**不包括它从其他模块再导出的东西**），以及其他既非导出也非导入的顶层绑定。
- 在模块环境对象里，绑定可以是 **direct（直接的，用于导出和非导出绑定）**或 **indirect（间接的，用于导入）**。**间接绑定存储的是"指向源模块的链接 + 该模块环境里绑定名"，而不是直接存值。**

> [!info] 建议复习原书图表：第 377 页 - 图 13-4（main.js 与 mod.js 的环境对象与间接绑定）
> 核心结论：**main.js 里的 `counter` 是一条 indirect binding，`Module` 指向 mod.js、`Binding Name` 是 `"c"`**；读 `counter` 时引擎**顺着链接去 mod.js 的环境对象取 `c` 的当前值**。
> 这就是"**导入是活绑定**"的实现方式；也解释了为什么**模块命名空间对象的属性同样只能读不能写**。
> （`main.js` 怎么知道它导入的 `counter` 对应 mod.js 里的 `c`？**引擎从 mod.js 的 export entries 列表里得到这个信息。**）

### Module Instances Are Realm-Specific（p378）

- 前面提过：**模块每个 realm 只加载一次** —— 引擎**在该 realm 内**记录已加载的模块并复用。
- 但**不同 realm 之间不共享模块实例**。

> [!note] 例子
> 一个窗口里有个 iframe → **主窗口与 iframe 的窗口是不同的 realm**。若两边代码都加载 `mod.js`，**它会被加载两次**（主窗口 realm 一次、iframe window realm 一次）。**这两份副本彼此完全独立**——甚至比两个窗口的全局环境更独立（后者还通过主窗口的 `frames` 数组和 iframe 窗口的 `parent` 变量互有链接）。
> **`mod.js` 加载的任何模块也会被加载两次**，其依赖同理，**依此类推**。**模块只在 realm 内共享，不在 realm 之间共享。**

> [!info] 模块命名空间对象的属性描述符（p378 inset，冷知识但很妙）
> 对模块命名空间对象上某个导出对应的属性调用 `Object.getOwnPropertyDescriptor`，**得到的描述符永远长这样**：
> ```javascript
> {
>     value: /*...the value...*/,
>     writable: true,
>     enumerable: true,
>     configurable: false
> }
> ```
> **除 value 外不变化** —— 表示 `const` 导出的描述符与表示 `let` 导出的描述符**看起来完全一样**。
> **但尽管属性声称 writable，你写它时会得到"read-only"错误**（模块命名空间对象有一个特殊的内部 `[[Set]]` 方法阻止设置任何属性的值）。
>
> **为什么明明不可写却标成 writable？两条理由：**
> 1. **不该把模块内部结构信息透露到模块外** —— 所以让 `const` 导出与 `let` 导出（或函数导出等）**看起来一样**很重要。（虽然可以争论说导出一个 `const` 意味着你不仅导出了它的存在、还导出了"它是 const"这件事，但至少目前这个信息是隐藏的。）
> 2. **如果标成 `writable: false`，人们可能会误以为值不会改变** —— 但**如果它不是 `const` 且导出模块的代码改了它，值当然会变**。事实上规范规定的重要对象行为保证之一是：**若一个不可配置、不可写的数据属性（非访问器属性）已被观察到有某个值，之后再读它必须返回同一个值**（见规范 "Invariants of the Essential Internal Methods"，第 14 章会详述）。**任何对象都不允许破坏这条规则** —— 所以这些属性**必须**被定义为 writable。

### How Modules Are Loaded（p379）

**三阶段加载**（这是本章最核心的机制）：

| 阶段 | 做什么 |
|---|---|
| **1. Fetching and Parsing** | 获取模块源码文本并解析它，**确定它的 imports 与 exports** |
| **2. Instantiation** | 创建模块的**环境及其绑定**，**包括其所有 import 与 export 的绑定** |
| **3. Evaluation** | **运行模块的代码** |

**清单 13-9 ~ 13-12（本节的示例）**：

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Module Loading</title>
</head>
<body>
<script src="entry.js" type="module"></script>
</body>
</html>
```

```javascript
// entry.js — Module loading entry point
import { fn1 } from "./mod1.js";
import def, { fn2 } from "./mod2.js";
 
fn1();
fn2();
def();
```

```javascript
// mod1.js
import def from "./mod2.js";
 
const indentString = "  ";
 
export function indent(nest = 0) {
    return indentString.repeat(nest);
}
 
export function fn1(nest = 0) {
    console.log(`${indent(nest)}mod1 - fn1`);
    def(nest + 1);
}
```

```javascript
// mod2.js
import { fn1, indent } from "./mod1.js";
 
export function fn2(nest = 0) {
    console.log(`${indent(nest)}mod2 - fn2`);
    fn1(nest + 1);
}
export default function(nest = 0) {
    console.log(`${indent(nest)}mod2 - default`);
}
```

> [!note] 这个例子的特殊性
> `entry.js` 导入两个模块，而这两个模块**互相依赖**：`mod1.js` 用 `mod2.js` 的默认导出，`mod2.js` 用 `mod1.js` 的命名导出 `fn1` 与 `indent` → **循环关系**。
> **你大多数的模块不会有这种循环关系**，但保留它正好能演示**这种情况是怎么被处理的**。

**运行结果**：

```
mod1 - fn1
  mod2 - default
mod2 - fn2
  mod1 - fn1
    mod2 - default
mod2 - default
```

#### Fetching and Parsing（p380）

1. 宿主（浏览器）看到 `<script src="entry.js" type="module"></script>`，**获取 `entry.js`** 并把源码文本交给引擎**作为模块解析**。
2. 与非模块脚本不同，**模块脚本不会阻塞 HTML 解析器** —— 解析和加载模块的工作进行期间 HTML 解析器继续。具体来说，**模块脚本默认是 deferred**（如同带 `defer` 属性）→ **它的代码直到 HTML 解析器解析完页面才会被求值**。（**也可以指定 `async`**，让求值尽早发生，甚至在 HTML 解析器完成之前。）
3. 引擎解析它并创建 **module record（模块记录）**，其中包含：**解析后的代码**、**该模块需要的模块列表**、**import entries 与 export entries 列表**、以及其他簿记细节如**模块状态（在加载与求值流程中的进度）**。

> [!note] 全部信息都是**静态**确定的
> **仅仅通过解析模块代码**就确定了，**没有执行它**。

> [!info] 建议复习原书图表：第 381 页 - 图 13-5（entry.js 的 module record 关键部分）与 图 13-6（Module Map）
> 核心结论：**module record 的 `[[RequestedModules]]` 列出它请求的模块说明符，`[[ImportEntries]]` 逐条记录 ModuleSpecifier / ImportName / LocalName**；宿主把 module record **按"完全解析后的模块说明符"（如 `http://localhost/entry.js`）存进 module map**，以后引擎需要时向宿主索取。

4. 引擎把 module record **返回给宿主**，宿主把它存进 **resolved modules 的映射（module map）**。
5. 之后需要某个模块的记录时，引擎向宿主索取；宿主在 module map 里查找并（找到就）返回。
6. 此时 `entry.js` 已获取并解析，引擎**开始它的实例化阶段**：第一件事基本就是让浏览器解析 `mod1.js` 与 `mod2.js`（过程和 `entry.js` 一样）。都解析完后，**module map 里就有三个模块的条目**（图 13-7）。
7. module record 里的信息让引擎**确定需要被实例化和求值的模块树**（图 13-8）。

> [!note] 树还是图？
> 脚注 7：**爱挑刺的人喜欢指出它是图而不是树，因为可能有循环关系；但几乎所有其他人仍叫它模块树。**

#### Instantiation（p382）

- 此阶段引擎**创建每个模块的环境对象及其顶层绑定**，**包括该模块所有 import 与 export 的绑定**（以及它可能有的其他局部绑定，如 `mod1.js` 里的 `indentString`）。
- **局部绑定（包括被导出的那些）是 direct bindings**；**导入的绑定是 indirect bindings**，引擎把它们**接到导出模块的对应绑定上**。
- **实例化采用深度优先遍历**，所以**最底层的模块先被实例化**。

> [!info] 建议复习原书图表：第 383 页 - 图 13-9（三个模块实例化后的环境对象）
> 核心结论：**实例化后，函数声明这类"可提升声明"已处理完（函数已创建），而 `let`/`const`/`class` 这类词法绑定仍是 uninitialized（处于 TDZ）** —— 所以图里 `indent`、`*default*` 等有值（函数），而 `indentString` 是 `uninitialized`。

> [!note] `*default*` 这个绑定名（p384）
> 如果默认导出的是**匿名的东西**（匿名函数声明、匿名类声明、或任意表达式的结果），那么**它的局部绑定名就是 `*default*`**。因为 `mod2.js` 的默认导出是一个匿名函数声明，它的局部绑定就叫 `*default*`。（**但模块代码实际上不能使用这个绑定。**）

**为什么"先建环境、处理可提升声明，再逐步执行"听着耳熟？**
→ **因为这很像调用函数的前半部分**：也是先为这次调用创建环境、完成所有可提升的工作，然后才开始逐步执行。

#### Evaluation（p384）

- 此阶段引擎**运行模块的顶层代码**，**同样是深度优先顺序**，并逐个标记为 "evaluated"。
- 这**像函数调用的后半部分**（逐步执行）。随着代码运行，**任何顶层未初始化的绑定**（如 `mod1.js` 的 `indentString`）**在执行到它们时被初始化**。
- **JS 模块系统保证每个模块的顶层代码只运行一次** —— 这很重要，因为模块可能有副作用（**尽管一般情况下最好不要有**，页面/应用的主模块除外）。
- **浏览器上**：若入口点的 script 标签**没有 `async` 属性**，**求值要等 HTML 解析器解析完文档**才开始；**若有 `async`**，则**实例化一完成就尽快开始求值**，即使 HTML 解析器还在工作。

#### Temporal Dead Zone (TDZ) Review（p384）

**回顾第 2 章**：词法绑定（`let`、`const`、`class`）**在其作用域的环境对象创建时就被创建**，但**直到逐步执行到该声明时才被初始化**。创建与初始化之间它们处于 **TDZ**，试图使用会报错：

```javascript
function example() {
    console.log(a); // ReferenceError: a is not defined
    const a = 42;
}
example();
```

**TDZ 之所以叫 "temporal"（时间上的）**，是因为它关乎**创建与初始化之间的时间**，而不是代码在声明"上面"还是"下面"的**相对位置**：

```javascript
function example() {
    const fn = () => {
        console.log(a); // 42
    };
    const a = 42;
    fn();
}
example();
```

（能工作是因为：虽然使用 `a` 的那行在代码里位于声明**之前**，但**那行直到声明被执行到之后才执行**。）

**TDZ 只关乎词法绑定**，不关乎通过可提升声明创建的绑定：**`var` 声明的变量立即被初始化为 `undefined`**；**函数声明创建的绑定立即用它所声明的函数初始化**。

**这与模块的关系**：**TDZ 适用于任何"环境对象被创建并拿到绑定"的时刻 —— 包括模块的环境。** 模块的环境对象**在实例化阶段创建**，其代码**在之后的求值阶段运行** → **模块顶层作用域里的任何词法绑定，从实例化到求值期间执行到该声明为止，都处于 TDZ**。

#### Cyclic Dependencies and the TDZ（p385）

- 在模块加载的例子里，`mod1.js` 与 `mod2.js` 互相引用 → **循环依赖**（一个简单直接的环）。**这对 JS 模块系统不是问题**，因为有三阶段的加载与求值流程。
- **注意：两个模块都没有在自己的顶层代码里使用从对方导入的东西** —— 它们**只在响应函数调用时**才用导入的东西。

**清单 13-13 `mod2-updated.js` —— 改成在顶层使用**：

```javascript
import { fn1, indent } from "./mod1.js";
 
console.log(`${indent(0)}hi there`);
 
export function fn2(nest = 0) {
    console.log(`${indent(nest)}mod2 - fn2`);
    fn1(nest + 1);
}
export default function(nest = 0) {
    console.log(`${indent(nest)}mod2 - default`);
}
```

重新加载后得到：

```
ReferenceError: indentString is not defined
```

> [!warning] 为什么？
> 因为 **`mod2.js` 在 `mod1.js` 被求值之前就试图使用 `indent`**。
> 调用 `indent` **本身是成功的**（因为 `mod1.js` 已被实例化、其**可提升声明已处理**）；但 **`indent` 内部使用 `indentString` 时失败**，因为 **`indentString` 仍在 TDZ 中**。

**再改一次**：把 `indentString` 的声明从 `const` 改成 `var`，重新加载，得到**不同的错误**：

```
TypeError: Cannot read property 'repeat' of undefined
```

> [!warning] 为什么换了个错？
> 因为用 `var` 声明的绑定**在实例化时就被初始化为 `undefined`**；而 **`mod1.js` 的顶层代码还没被求值**，所以它还没被赋成那个两空格的字符串。

> [!tip] 循环依赖的应对原则（p386）
> **通常，循环依赖提示你也许该重构。** 但**当无法避免时**，记住：
> - **可提升的声明没问题**（除了 `var` 变量的值会是 `undefined`）；
> - **其他声明只要只在函数内部使用（且那些函数不被顶层代码直接调用）、不在模块顶层代码里使用，就没问题。**

### Import/Export Syntax Review（p386）

#### Export Varieties（p386）

**A. 声明一个局部绑定并导出（用绑定名作导出名）**：

```javascript
export var a;
export var b = /*...some value...*/;
export let c;
export let d = /*...some value...*/;
export const e = /*...some value...*/;
export function f() { // (and async and generator forms)
}
export class G() {
}
```

**B. 为在模块别处声明的局部绑定声明导出**（声明可以在 export 声明的上方或下方）：

```javascript
export { a };
export { b, c };
export { d as delta };      // The exported name is `delta`
export { e as epsilon, f }; // The local `e` is exported as `epsilon`
export { g, h as hotel, i}; // You can mix the various forms
```

- 每个绑定**默认用其绑定名作导出名**，除非带 `as`（此时用 `as` 后的名字）。花括号里的导出列表**可多可少**。

**C. 间接导出 / 再导出 `mod.js` 的一个或多个导出**，可用 `as` 改名：

```javascript
export { a } from "./mod.js";
export { b, c } from "./mod.js";
export { d as delta } from "./mod.js";
export { e, f as foxtrot } from "./mod.js"; // You can do a mix of the above
```

**D. 再导出 `mod.js` 的所有命名导出**：

```javascript
export * from "./mod.js";
```

**E. 声明一个局部绑定并把它作为默认导出**（**以下每个在一个模块里只能出现一个**，因为一个模块只能有一个默认导出）：

```javascript
export default function a() { /*...*/ }
export default class B { /*...*/ }
export default let c;
export default let d = "delta";
export default const e = "epsilon";
export default var f;
export default var g = "golf";
```

**F. 声明一个名为 `*default*` 的局部绑定**（因为以下每个都是匿名的）**并作为默认导出** —— **你的代码无法访问它**，因为 `*default*` 是个非法标识符：

```javascript
export default function() { /*...*/ }
export default class { /*...*/ }
export default 6 * 7; // Any arbitrary expression
```

> [!note] 匿名声明创建的函数/类的**名字是 `"default"`**。

#### Import Varieties（p388）

```javascript
import { example } from "./mod.js";          // 导入命名导出 example，本地名也叫 example
import { example as e } from "./mod.js";     // 导入命名导出 example，本地名改为 e
import example from "./mod.js";              // 导入默认导出，本地名 example
import * as mod from "./mod.js";             // 导入模块命名空间对象，本地名 mod
```

**组合规则（必记）**：

```javascript
import def, * as ns from "./mod.js";            // Valid
import * as ns, def from "./mod.js";            // INVALID, default must be first
import def, { a, b as bee} from "./mod.js";     // Valid
import * as ns, { a, b as bee} from "./mod.js"; // INVALID, can't combine these
```

| 规则 | 说明 |
|---|---|
| 默认导出**可以**与"命名空间对象"或"命名导入"组合 | ✅ |
| 命名空间对象**不能**与命名导出组合 | ❌ |
| **三者不能同时** | ❌ |
| 若有默认导出，**它必须在最前**（在 `*` 或 `{` 之前） | 为了**避免解析复杂度** |

```javascript
import "./mod.js";   // 只为副作用
```

### Dynamic Import（p388）

**静态机制的三条限制**：

| # | 限制 |
|---|---|
| 1 | **模块说明符是字符串字面量**，不能是"求值得到字符串的表达式" |
| 2 | import/export **只能在模块顶层声明**，不能在 `if`/`while` 等控制流语句里 |
| 3 | 模块的 import/export **可以通过解析代码确定**（可静态分析），无需运行 |

→ 结果：**模块无法使用它在运行时得到的信息来决定"导入什么"或"从哪里导入"**。

> [!note] 绝大多数情况下这正是你想要的
> 它让工具能做非常强大的事，例如 **tree shaking**（后面讲）和**自动打包**（无需单独的 bundle manifest 就能算出该把哪些模块打进统一 bundle —— 那清单是个维护负担）。

**ES2020 加入动态 import**（提案 <https://github.com/tc39/proposal-dynamic-import>）。**写作时已被广泛支持**；主流浏览器中**只有旧的非 Chromium 版 Edge，以及当然还有 IE 不支持**。

#### Importing a Module Dynamically（p389）

**新语法：把 `import` 当函数调用。调用时返回一个"模块命名空间对象"的 promise**：

```javascript
import(/*...some runtime-determined name...*/)
.then(ns => {
    // ...use `ns`...
})
.catch(error => {
    // Handle/report error
});
```

> [!warning] 它**看起来**像函数调用，但**不是函数调用** —— 它是一个叫 **ImportCall** 的新语法。因此**不能这样写**：
> ```javascript
> // DOESN'T WORK
> const imp = import;
> imp(/*...some runtime-determined name...*/)
> .then(// ...
> ```
> **两条理由：**
> 1. **这个调用需要携带普通函数调用不携带的上下文信息**；
> 2. **禁止给它起别名**（上面的 `imp` 例子）**使静态分析能够知道某个模块里是否使用了动态 import**（即使它无法确定那个动态 import 具体做了什么）—— 这一点在后面 **tree shaking** 一节会看到为什么重要。

**典型应用 1：插件**（Electron / Windows Universal Application 等里的图形编辑器，允许扩展提供变换或自定义画笔）：

```javascript
// Loads the plugins in parallel, returns object with `plugins` array
// of loaded plugins and `failed` array of failed loads (with `error`
// and `pluginFile` properties).
async function loadPlugins(editor, discoveredPluginFiles) {
    const plugins = [];
    const failed = [];
    await Promise.all(
        discoveredPluginFiles.map(async (pluginFile) => {
            try {
                const plugin = await import(pluginFile);
                plugin.init(editor);
                plugins.push(plugin);
            } catch (error) {
                failed.push({error, pluginFile});
            }
        })
    )
    return {plugins, failed};
}
```

**典型应用 2：按 locale 加载本地化模块**：

```javascript
async function loadLocalizer(editor, locale) {
    const localizer = await import(`./localizers/${locale}.js`);
    localizer.localize(editor);
}
```

> [!note] 缓存与依赖
> **动态加载的模块与静态加载的模块一样会被缓存。**
> **动态导入一个模块会启动"加载它表达的所有静态依赖、及其依赖……"的过程**，与加载入口模块时一样。

#### Dynamic Module Example（p390）

**清单 13-14 ~ 13-19**（运行 `dynamic-example.html`）：

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Dynamic Module Loading Example</title>
</head>
<body>
<script src="dynamic-example.js" type="module"></script>
</body>
</html>
```

```javascript
// dynamic-example.js — static entry point
import { log } from "./dynamic-mod-log.js";
 
log("entry point module top-level evaluation begin");
(async () => {
    try {
        const modName = `./dynamic-mod${Math.random() < 0.5 ? 1 : 2}.js`;
        log(`entry point module requesting ${modName}`);
        const mod = await import(modName);
        log(`entry point module got module ${modName}, calling mod.example`);
        mod.example(log);
    } catch (error) {
        console.error(error);
    }
})();
log("entry point module top-level evaluation end");
```

```javascript
// dynamic-mod-log.js
log("log module evaluated");
export function log(msg) {
    const p = document.createElement("pre");
    p.appendChild(document.createTextNode(msg));
    document.body.appendChild(p);
}
```

```javascript
// dynamic-mod1.js
import { log } from "./dynamic-mod-log.js";
import { showTime } from "./dynamic-mod-showtime.js";
 
log("dynamic module number 1 evaluated");
export function example(logFromEntry) {
    log("Number 1! Number 1! Number 1!");
    log(`log === logFromEntry? ${log === logFromEntry}`);
    showTime();
}
```

```javascript
// dynamic-mod2.js
import { log } from "./dynamic-mod-log.js";
import { showTime } from "./dynamic-mod-showtime.js";
 
log("dynamic module number 2 evaluated");
export function example(logFromEntry) {
    log("Meh, being Number 2 isn't that bad");
    log(`log === logFromEntry? ${log === logFromEntry}`);
    showTime();
}
```

```javascript
// dynamic-mod-showtime.js
import { log } from "./dynamic-mod-log.js";
 
log("showtime module evaluated");
function nn(n) {
    return String(n).padStart(2, "0");
}
export function showTime() {
    const now = new Date();
    log(`Time is ${nn(now.getHours())}:${nn(now.getMinutes())}`);
}
```

**实际输出**（在页面上而非控制台）：

```
log module evaluated
entry point module top-level evaluation begin
entry point module requesting ./dynamic-mod1.js
entry point module top-level evaluation end
showtime module evaluated
dynamic module number 1 evaluated
entry point module got module ./dynamic-mod1.js, calling mod.example
Number 1! Number 1! Number 1!
log === logFromEntry? true
Time is 12:44
```

**逐步发生了什么（6 步）**：

1. 宿主与引擎对**入口模块**和它静态导入的 `dynamic-mod-log.js`（本书简称 "log module"）走完**获取解析、实例化、求值**流程 —— **整个静态树就这两个模块**（图 13-10）。因为**求值是深度优先**，**log module 先被求值**（"log module evaluated"），然后入口模块被求值（"entry point module top-level evaluation begin" 等）。
2. 入口模块在求值过程中**随机挑一个动态模块**并调用 `import()`，用 `await` 等待结果。**它的顶层求值到此结束**；之后当 `import()` 的 promise 兑现时，它才继续并使用该模块。
3. 宿主与引擎**重新启动**"获取解析 → 实例化 → 求值"流程，从那个动态模块开始。动态模块有**两个静态导入**：log module 的 `log`，和 `dynamic-mod-showtime.js`（简称 "showtime module"）的 `showTime`。showtime 模块也导入 log module 的 `log`。解析完成后，**这次 import 调用要处理的模块树包含这三个模块，但它连接到已有的树（来自最初的静态导入）上**（图 13-11）。
   - **log module 的状态 `[[Status]]` 是 `"evaluated"`** → 它已走完加载流程的全部三部分，**不会被再处理一次**；
   - **showtime module 还没被加载** → 它与动态模块一起走流程，且因为**在加载树里更深**，它**先被求值**（"showtime module evaluated"），然后动态模块被求值（"dynamic module number 1 evaluated"）。
   - （本例之所以要有 showtime 模块，**只是为了演示它和 log module 的区别**：log module 已被求值，而 showtime 模块是**第一次**被动态模块加载的。）
4. `import()` 调用的加载流程完成 → **其 promise 以该动态模块的模块命名空间对象兑现**。
5. 入口模块的 async 函数从 `await` 继续（"entry point got module ./dynamic-mod1.js, calling mod.example"），并调用 `mod.example`，**把自己持有的 log 函数引用传进去**。
6. 动态模块的 `example` 函数运行，输出其模块专属消息，然后输出 "log === logFromEntry? true"。**这个 `true` 表明静态与动态流程使用的是同一套 module record 及关联的环境** —— **log 模块只加载了一份，所以只有一个 log 函数**。最后动态模块调用 `showTime`。

#### Dynamic Import in Non-Module Scripts（p394）

**与静态 import 不同，动态 import 也可以在脚本（script）里用，不限于模块。**

**清单 13-20 / 13-21**（复用前面例子的其余文件）：

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Dynamic Module Loading in Script - Example</title>
</head>
<body>
<script src="dynamic-example-2.js"></script>
</body>
</html>
```

```javascript
// dynamic-example-2.js
(async() => {
    try {
        const {log} = await import("./dynamic-mod-log.js");
        log("entry point module got log");
        const modName = `./dynamic-mod${Math.random() < 0.5 ? 1 : 2}.js`;
        log(`entry point module requesting ${modName}`);
        const mod = await import(modName);
        log(`entry point module got module ${modName}, calling mod.example`);
        mod.example(log);
    } catch (error) {
        console.error(error);
    }
})();
```

（注意 script 标签**没有 `type="module"`** —— `dynamic-example-2.js` 是**作为脚本加载**的。）

**输出**：

```
log module evaluated
entry point module got log
entry point module requesting ./dynamic-mod1.js
showtime module evaluated
dynamic module number 1 evaluated
entry point module got module ./dynamic-mod1.js, calling mod.example
Number 1! Number 1! Number 1!
log === logFromEntry? true
Time is 12:44
```

**与静态例子的差别**：入口点代码**无法记录"顶层求值开始/结束"**，因为**它必须等 log 模块，而 log 模块在顶层求值完成之后才到**。

> [!note] 底层基本一致，只有一处例外
> **入口点与 log 模块之间的关系不再能通过静态分析确定**（不过由于代码用**字符串字面量**调用 `import()`，**聪明的工具还是能算出来**）。
> **另一个关键差别**：动态版本导入的是 **log 模块的整个命名空间对象**（再用**解构**挑出 `log` 函数），而静态例子里**模块命名空间对象根本没被创建**，因为**没人要它**。

### Tree Shaking（p395）

**定义**：tree shaking 是**死代码消除（dead code elimination）**的一种形式。

| 术语 | 含义 |
|---|---|
| **live code（活代码）** | 页面/应用**可能用到**的代码 |
| **dead code（死代码）** | 页面/应用（**在其当前形态下**）**肯定不会用到**的代码 |
| **tree shaking** | **分析模块树以去掉死代码**的过程 |

> [!info] 词源
> *"tree shaking" 来自"用力摇一棵树，让枯枝掉下来、活枝留在树上"的意象。*

**清单 13-22 ~ 13-24 —— 给本章第一个例子的 log 模块加一个函数**：

```html
<!doctype html>
<html>
<head>
<meta charset="UTF-8">
<title>Revised Simple Module Example</title>
</head>
<body>
<script src="simple2.js" type="module"></script>
</body>
</html>
```

```javascript
// simple2.js — entry point module
import { log } from "./log2.js";
log("Hello, modules!");
```

```javascript
// log2.js
export function log(msg) { 
   const p = document.createElement("pre");
   p.appendChild(document.createTextNode(msg));
   document.body.appendChild(p);
} 
export function stamplog(msg) { 
   return log(`${new Date().toISOString()}: ${msg}`); 
}
```

**要留意的五件事**：

1. **没有任何东西请求命名导出 `stamplog`**；
2. **没有任何东西请求 log 模块的模块命名空间对象**（如果有人请求了，**聪明的 tree shaking 工具仍可能对该对象做逃逸分析**，看它的 `stamplog` 属性是否被用过）；
3. **log 模块的顶层代码没有使用 `stamplog`**；
4. **log 模块的其他导出函数、以及它们调用的函数，都没有使用 `stamplog`**；
5. **只使用了静态 import 声明，没有 `import()` 调用**。

**关键：以上全部信息都能通过静态分析确定**（只解析和检查代码，**不运行**）。这意味着如果你让一个 JS 打包器去打包，`simple.html` 对应的代码，它**能在不运行代码的情况下**判定 `stamplog` 没有任何地方用到，**可以省掉**。

**这就是 tree shaking。** 用某个打包器（这里是 **Rollup.js**，输出选项设为 **iife**，但任何 tree shaking 打包器结果类似）处理这个简单例子的结果：

```javascript
(function () { 
   "use strict"; 
   function log(msg) {
       const p = document.createElement("pre");
       p.appendChild(document.createTextNode(msg)); 
       document.body.appendChild(p);
   } 
   log("Hello, modules!"); 
}()); 
```

（`stamplog` 函数**完全不见了**。）

> [!note] 为什么打包器不会消失
> **tree shaking 正是"尽管浏览器已原生支持模块，JS 打包器在可预见的未来仍不会消失"的原因之一。**

> [!warning] 第 5 点的代价：动态 import 会削弱 tree shaking
> **理论上，只要模块树里任何地方有一次 `import()` 调用（且参数不是字符串字面量），工具就无法做 tree shaking，因为它们无法证明某个东西确实未被使用。**
> 实践中**不同打包器会以不同方式优化动态 import 的影响**，并**很可能提供配置选项**让你控制是否、以及多激进地对它们做 tree shaking。

### Bundling（p397）

- 虽然**现代浏览器已原生支持模块**，人们**用这个语法已经有一段时间了**（通过 JS 打包器把模块转成能在不支持模块的浏览器上运行的优化文件）。**Rollup.js**（<https://rollupjs.org>）与 **Webpack**（<https://webpack.js.org>）非常流行且功能丰富。
- **在任何有一定规模的项目上，即使你只面向支持原生模块的浏览器，你多半仍想用打包器**。理由：**tree shaking 是一个**；另一个很朴素：**通过 HTTP（即便 HTTP/2）传输全部单个模块资源，仍然可能比传输单个资源慢**（**如果只能用 HTTP/1.1，那就肯定更慢**）。

> [!info] Google 的分析（脚注 9–12）与结论
> Google 做了一项分析，比较**原生模块加载**与**加载 bundle**，用了两个流行的真实库 —— **Moment.js**（<https://momentjs.com/>）和 **Three.js**（<https://threejs.org/>），以及大量**合成生成的模块**，以确定打包是否仍有价值、以及 Chrome 加载流水线里的瓶颈在哪。
> - 他们测试的 **Moment.js 版本使用 104 个模块，最大树深度 6**；
> - **Three.js 版本使用 333 个模块，最大深度 5**。
>
> **Addy Osmani 与 Mathias Bynens（均在 Google）的建议**：
> 1. **开发期间用原生支持**；
> 2. **生产环境：对"小于 100 个模块、依赖树浅（最大深度 < 5）、且只面向现代浏览器"的小型 web 应用，可用原生支持**；
> 3. **生产环境：比这更大的项目，或面向不支持模块的浏览器的项目，用打包**。
>
> 两种做法各有权衡，**尤其当你因为某种原因只能用 HTTP 1.1 时**。完整文章值得一读：<https://developers.google.com/web/fundamentals/primers/modules>。

### Import Metadata（p398）

- **ES2015 的模块当时没有提供任何方式让模块了解自身信息**（从什么 URL/路径加载的、是否是"主"模块——在 Node.js 这种有单一主模块的环境里——等）。
- **ES2020 增加了 `import.meta`**（提案 <https://github.com/tc39/proposal-import-meta>）：**一个对象，特定于该模块**，包含关于该模块的属性。

| 要点 | 说明 |
|---|---|
| **属性由宿主规定** | 会随环境而异（浏览器 vs Node.js） |
| **Web 环境** | 属性由 HTML 规范在其 **HostGetImportMetaProperties** 部分定义（<https://html.spec.whatwg.org/multipage/webappapis.html#hostgetimportmetaproperties>）。**目前只定义了一个属性：`url`** —— 给出模块**完全解析后的 URL** 的字符串 |
| 例子 | `mod.js` 从 `http://localhost` 加载时，`import.meta.url` 的值为 `"http://localhost/mod.js"` |
| **Node.js** | 也支持 `url`，给出模块的**绝对 `file:` URL** |
| 何时创建 | **第一次被访问时**创建，通过引擎与宿主的协作。因为它是**模块专属的**，某种程度上**归该模块所有** —— 这体现在**它没有被以任何方式锁死**：**你可以为了自己的目的给它加属性**（虽然不清楚你为什么要这么做），**甚至可以改它自带的默认属性**（除非宿主阻止它这么做 —— **宿主是允许阻止的**） |

### Worker Modules（p398）

- **默认情况下 web worker 作为 classic script 加载，而不是模块**。它们可以通过 `importScripts` 加载其他脚本，但那是**老派做法**：与加载它的脚本之间通过**worker 的全局环境**通信。
- **但 web worker 可以是模块**，这样它们就能使用 `import` 与 `export` 声明。**Node.js 的 worker 同样现在也可以是 ESM 模块。**

#### Loading a Web Worker as a Module（p398）

```javascript
const worker = new Worker("./worker.js", {type: "module"});
```

- 给 `Worker` 构造器的**第二个参数（options 对象）**传 **`type` 选项**。
- 你可以**从模块内部或 classic script 里**这样启动 worker。
- **与 classic script worker 不同**：**你可以跨域启动 module worker**，前提是它们**带有允许发起方来源使用它们的 CORS（Cross Origin Resource Sharing）信息**。

> [!warning] 支持度（写作时，2020 年初）
> **worker 模块的浏览器支持当时还不普遍**，不过 **Chrome** 及其他基于 Chromium 项目的浏览器（Chromium、较新版本的 Edge）**支持它们**。

**清单 13-25 / 13-26 / 13-27**：

```html
<!doctype html> 
<html> 
<head> 
<meta charset="UTF-8">
<title>Web Worker Module Example</title> 
</head>
<body> 
<script>
const worker = new Worker("./worker-example-worker.js", {type: "module"});
worker.addEventListener("message", e => { 
   console.log(`Message from worker: ${e.data}`); 
}); 
</script>
</body>
</html>
```

```javascript
// worker-example-worker.js
import { example } from "./worker-example-mod.js"; 
postMessage(`example(4) = ${example(4)}`); 
```

```javascript
// worker-example-mod.js
export const example = a => a * 2;
```

#### Loading a Node.js Worker as a Module（p399）

Node.js 对 ESM 模块的支持**延伸到 worker threads**。**适用同样的规则**：可以通过**最近的 `package.json` 里有 `type: "module"` 设置**，或**给 worker 文件加 `.mjs` 扩展名**，来把 worker 作为模块启动。

#### A Worker Is in Its Own Realm（p399）

- **worker 被创建时被放进一个新的 realm**：它有自己的全局环境、自己的内建对象等。**若 worker 是模块，它加载的任何模块都在该 realm 内加载，与其他 realm 里加载的模块相分离。**

> [!info] 建议复习原书图表：第 400 页 - 图 13-12（main realm 与 worker realm 各自加载 mod1.js）
> 核心结论：**main realm 的 `main.js` → `mod1.js` 与 worker realm 的 `worker.js` → `mod1.js`/`mod2.js` 是两份互不相干的 `mod1.js`。** 若 worker 又加载 `mod2.js` 而 `mod2.js` 也导入 `mod1.js`，**那些模块与 worker 模块共享同一份 `mod1.js` 副本，但它们不共享主窗口加载的那份副本。**

| 要点 | 说明 |
|---|---|
| **worker realm 彼此也隔离** | 不只与主窗口 realm 隔离 —— **启动十个都加载 `mod1.js` 的 worker，它会被加载十次（每个 worker 一次）**。因为**每个 worker 在自己的 realm 里，各有各的模块树** |
| **适用范围** | **web 浏览器与 Node.js 都成立** |

### Old Habits to New（p400）

#### Use Modules Instead of Pseudo-Namespaces（p400）

```javascript
// Old habit: Using a "namespace" object to provide a single public symbol for your code
// (perhaps in a library, like jQuery's $ global):
var MyLib = (function(lib) { 
   function privateFunction() {
       // ... 
   } 
   lib.publicFunction = function() { 
       // ... 
   }; 
   return lib; 
})(MyLib || {}); 
```

```javascript
// New habit: Use modules:
function privateFunction() { 
   // ...
} 
export function publicFunction() {
   // ...
} 
```

> [!warning] 注意（作者强调）
> **不要导出"带有打算被单独使用的属性/方法的对象"。改用命名导出。**

#### Use Modules Instead of Wrapping Code in Scoping Functions（p401）

```javascript
// Old habit: Using a "scoping function" around your code to avoid creating globals:
(function() { 
   var x = /* ... */;
   function doSomething() { 
       // ... 
   } 
   // ...
})(); 
```

```javascript
// New habit: Use modules, since the top-level scope of a module is not the global scope:
let x = /* ... */; 
function doSomething() {
   // ...
} 
// ...
```

#### Use Modules to Avoid Creating Megalithic Code Files（p401）

| | 做法 |
|---|---|
| **Old habit** | 用**单个巨大代码文件**以避免操心"为生产环境把小文件合并起来"的问题（*"但你没这个习惯，对吧？对吧？"*） |
| **New habit** | 用**一批尺寸合适的模块**，模块之间用**静态声明的依赖**连接。**什么尺寸算合适是风格问题，需要和团队达成一致**：**每个函数一个模块大概是过度**；而**一个巨型模块导出这个那个**大概又不够模块化 |

#### Convert CJS, AMD, and Other Modules to ESM（p401）

| | 做法 |
|---|---|
| **Old habit** | 使用 CJS、AMD 及其他模块格式（因为当时没有原生 JS 模块格式） |
| **New habit** | 使用 ESM，**把你的旧模块转换过来**（要么一步到位，更可能是**慢慢地、逐步地**） |

#### Use a Well-Maintained Bundler Rather Than Going Homebrew（p401）

| | 做法 |
|---|---|
| **Old habit** | 用若干**临时拼凑的机制**把开发用的各个文件合并成生产用的一个（或少数几个）文件 |
| **New habit** | 使用**维护良好的、有社区支持的打包器** |

> [!question] 第 13 章自测
> 1. 模块为什么说是"大体上"统一的语法与语义？那个例外是什么？
> 2. import/export 声明的五条硬性限制是什么？
> 3. 为什么 Web 上同目录的模块也必须用 `./` 前缀？
> 4. Node.js 里使用 ESM 的三种"选择加入"方式？v12 与 v13 的命令差异？
> 5. 为什么 ESM 不能对 CJS 模块做命名导入？
> 6. `export * from` 会不会导出默认导出？再导出会不会把东西导入本模块作用域？
> 7. 模块命名空间对象的四条性质是什么？它的属性描述符为什么是 `writable: true` 却不可写？
> 8. 模块加载的三阶段分别做什么？为什么循环依赖通常没问题？
> 9. 顶层 `const` 在循环依赖里报什么错？改成 `var` 又报什么错？为什么？
> 10. import 形式的四条组合规则（哪个合法、哪个非法）？
> 11. 为什么 `const imp = import` 不行？两条理由？
> 12. 模块实例为什么是 realm-specific？worker 为什么也会重复加载同一模块？
> 13. tree shaking 的"五件事"是什么？为什么用了非字面量的 `import()` 就无法 tree shake？
> 14. `import.meta` 是哪个版本加入的？Web 与 Node.js 各自定义了什么属性？

## 14 Reflection—Reflect and Proxy

`<<<PAGE 403>>>`

> [!abstract] 本章地图
> - **`Reflect`**：把对象的"基本操作"（取/设属性、取/设原型、删属性……）统一包装成**函数**
> - **`Proxy`**：终极门面（façade）模式——拦截发往目标对象的基本操作，可监听、可改写、可拒绝
> - 13 个 **trap** 逐一详解 + 各自的**不变量（essential invariant）限制**
> - 两个综合示例：Logging Proxy（监听全部操作）、Hiding Properties（隐藏属性）
> - 可撤销代理 `Proxy.revocable`
>
> 覆盖 p403–p433（书内印刷页 365–395）

### WHAT'S IN THIS CHAPTER?

- The Reflect object
- Proxy objects

> [!note] 二者的关系
> `Reflect` 与 `Proxy` **设计上配套使用**，但各自都能单独用。本章先简要介绍 `Reflect`，之后主要在 `Proxy` 的语境里展开它。
> 二者配合的价值在于：每个 trap 都有**签名完全一致**的 `Reflect` 方法实现"默认行为"，因此写 trap 时只需 `return Reflect.xxx(...)` 就能做到"只修改行为、不替换行为"。

### REFLECT

`Reflect` 于 **ES2015** 加入，提供一批与对象基本操作一一对应的方法。

第一反应通常是："这些事用运算符不就完了？"——**部分成立**；不成立的那些，`Object` 上通常也有函数（或函数组合）能做。但 `Reflect` 额外带来了四点：

| # | `Reflect` 的独有价值 | 说明 |
|---|---|---|
| 1 | **薄封装的统一入口** | 所有基本操作都是函数，而不再是"有的是语法（`in`、`delete`）、有的是 `Object` 函数、有的是 `Object` 函数组合"。于是基本操作**可以被当作值传来传去** |
| 2 | **用返回值表示成功/失败** | 部分修改类操作返回 `true`/`false`，而对应的 `Object` 版本是**抛错** |
| 3 | **与 proxy trap 一一对应** | 每个 trap 都有同名同参的 `Reflect` 方法实现其默认行为，写 trap 极简单 |
| 4 | **`Reflect.construct` 的 `newTarget`** | 提供了**类语法之外唯一**能控制 `new.target` 的手段 |

#### Reflect 与 Object 的同名函数

同名且大体同用途的有 5 个：

- `defineProperty`
- `getOwnPropertyDescriptor`
- `getPrototypeOf`
- `setPrototypeOf`
- `preventExtensions`

> [!warning] 两组同名函数的两个系统性差异
> 1. **非对象实参**：`Reflect` 版本**抛 TypeError**；`Object` 版本多数情况下会**把基本类型装箱**后操作，或直接**静默忽略**。（例外：`Object.defineProperty` 也抛错，与 `Reflect` 一致。）
> 2. **返回值**：`Reflect` 的**修改类**函数返回**成功/失败标志**；`Object` 版本返回**被修改的那个对象**（传基本类型时返回装箱对象，若对基本类型是空操作则原样返回），失败时**抛错**。

另外 `Reflect.ownKeys` 名字上像 `Object.keys`，但**实质**是 `Object.getOwnPropertyNames` + `Object.getOwnPropertySymbols` 的合体（详见后文）。

### Reflect.apply

`<<<PAGE 405>>>`

做和函数的 `apply` 方法一样的事：以指定 `this` 和**数组（或类数组）**参数列表调用函数。

```js
function example(a, b, c) {
    console.log(`this.name = ${this.name}, a = ${a}, b = ${b}, c = ${c}`);
}

const thisArg = {name: "test"};
const args = [1, 2, 3];
Reflect.apply(example, thisArg, args); // this.name = test, a = 1, b, = 2, c = 3
```

换成 `example.apply(thisArg, args);` 输出相同。那为什么还要 `Reflect.apply`？

- 即使 `example.apply` 被**覆盖/改写**成别的东西，它照样工作
- 即使函数的**原型被改掉**（如 `Object.setPrototypeOf`）导致它不再继承 `Function.prototype`、因而没有 `apply`，它照样工作
- 它对**任何可调用对象**（任何带 `[[Call]]` 内部方法的对象）都有效，哪怕它不是真正的 JS 函数——宿主提供的"函数"过去常常不是真函数，没有 `apply`

> [!note] 原文笔误
> 上一代码块的注释 `// this.name = test, a = 1, b, = 2, c = 3` 中 `b, = 2` 多了一个逗号（原文两处均如此）。代码本身无误。

### Reflect.construct

`<<<PAGE 406>>>`

像 `new` 一样通过构造函数创建实例，但比 `new` 多两件事：

1. **构造参数以数组（或类数组）形式传入**
2. **可以把 `new.target` 设为别的东西**

##### 参数数组：ES5 的老写法 vs ES2015+

```js
// In ES5
var o = Thing.apply(Object.create(Thing.prototype), theArguments);
```

> [!note] ES5 写法成立的前提
> `Thing` 必须使用**被调用时传入的 `this`**（这是常规做法），而不是自己另建对象返回。

```js
// In ES2015+
let o = new Thing(...theArguments);
// or
let o = Reflect.construct(Thing, theArguments);
```

> [!tip] 展开语法 vs `Reflect.construct`（二者能力互补）
> - 展开语法走 **iterator**，因此支持**非类数组的可迭代对象**
> - `Reflect.construct` 直接读 `length`、`0`、`1`…… 因此支持**类数组但不可迭代**的对象
>
> 通常性能差异不重要。

##### 控制 new.target：不用 class 也能正确子化内置类型

`Error`、`Array`、`HTMLElement`（Web Components） notoriously **无法只用 ES5 特性正确子类化**。若你不想用 `class` / `new`，`Reflect.construct` 是正解：

```js
// Defining the function that builds custom errors
function buildCustomError(...args) {
    return Reflect.construct(Error, args, buildCustomError);
}
buildCustomError.prototype = Object.assign(Object.create(Error.prototype), {
    constructor: buildCustomError,
    report() {
        console.log(`this.message = ${this.message}`);
    }
});

// Using it
const e = buildCustomError("error message here");
console.log("instanceof Error", e instanceof Error);
e.report();
console.log(e);
```

> [!abstract] 关键点
> 调用 `Error` 但把 `buildCustomError` 作为 **`newTarget`** 传入 ⇒ 新对象的原型被设为 `buildCustomError.prototype`（而非 `Error.prototype`），于是实例继承了自定义的 `report` 方法，同时 `e instanceof Error` 仍为 `true`。

### Reflect.ownKeys

`<<<PAGE 407>>>`

返回**全部**自有属性键的数组，**包括**不可枚举的、以及 **Symbol** 键名的。

> [!warning] 名字骗人
> 尽管叫 `ownKeys`，它**不像** `Object.keys`，而更像 `Object.getOwnPropertyNames()` 与 `Object.getOwnPropertySymbols()` 的**并集**。

### Reflect.get、Reflect.set

`<<<PAGE 407>>>`

读写属性，但多了一个实用能力：如果目标是**访问器属性**，你可以**指定访问器调用时的 `this`**——相当于"访问器属性版的 `Reflect.apply`"。

##### 为什么需要它：super 的本质

```js
class Product {
    constructor(x, y) {
        this.x = x;
        this.y = y;
    }
    get result() {
        return this.x * this.y;
    }
}
class DoubleProduct extends Product {
    get result() {
        return super.result * 2;
    }
}

const d = new DoubleProduct(10, 2);
console.log(d.result);          // 40
```

`DoubleProduct` 的 `result` 必须用 `super.result` 去跑 `Product` 的版本——否则就是**调用自己**，递归爆栈。但调用 `Product` 版本时，`this` 又必须是**实例**，才能取到正确的 `x`、`y`。

> [!note] 核心矛盾
> **取访问器的对象**（`Product.prototype`）与 **调用访问器时 `this` 应指向的对象**（实例）**不是同一个**。

##### 没有 super 时：手写很别扭

```js
get result() {
    const proto = Object.getPrototypeOf(Object.getPrototypeOf(this));
    const descriptor = Object.getOwnPropertyDescriptor(proto, "result");
    const superResult = descriptor.get.call(this);
    return superResult * 2;
}
```

##### 用 Reflect.get 就一行

```js
get result() {
    const proto = Object.getPrototypeOf(Object.getPrototypeOf(this));
    return Reflect.get(proto, "result", this) * 2;
}
```

> [!note] 原文不一致
> 原文在讲解时把实例称作 `d1`，而代码示例中变量名为 `d`。此处以代码为准。

##### 签名

```js
value = Reflect.get(target, propertyName[, receiver]);
result = Reflect.set(target, propertyName, value[, receiver]);
```

| 参数 | 含义 |
|---|---|
| `target` | 取属性（的**描述符**）的对象 |
| `propertyName` | 属性名 |
| `value` | （仅 `set`）要设置的值 |
| `receiver` | **可选**——属性是访问器时，用作访问器调用中的 `this` |

> [!abstract] 语义
> `Reflect.get` 先从 `target` 取 `propertyName` 的描述符：
> - **数据属性** ⇒ 直接返回 `descriptor.value`（`receiver` 无用）
> - **访问器属性** ⇒ 以 `receiver` 为 `this` 调用 getter
>
> `Reflect.set` 同理，成功返回 `true`，失败返回 `false`。

`<<<PAGE 408>>>`

> [!tip] 什么时候真的需要它
> 上面那个例子因为有 `super` 其实**不需要** `Reflect.get`。真正需要它的场景是：**没有 `super` 可用**（例如在 **Proxy** 的 trap handler 里）或 **`super` 不适用**时。

### 其他 Reflect 函数

`<<<PAGE 408>>>`

> [!info] 建议复习原书图表：第 370 页 - 表 14-1（Other Reflect Functions）
> **`Reflect` 与 `Object` 同名函数的差异可归纳为"抛错 vs 静默"与"返回标志 vs 返回对象"两条主线**，表 14-1 就是这两条主线在具体方法上的展开。

TABLE 14-1：Other Reflect Functions（原文照录）

| 方法 | 说明 |
|---|---|
| `defineProperty` | 同 `Object.defineProperty`，但**返回 `true`/`false`** 而不是抛错 |
| `deleteProperty` | `delete` 运算符的函数版，但**总是**返回 `true`/`false`（严格模式下 `delete` 运算符失败会抛错，它不会） |
| `getOwnPropertyDescriptor` | 同 `Object.getOwnPropertyDescriptor`，但传非对象时**抛异常**（`Object` 版会装箱） |
| `getPrototypeOf` | 同 `Object.getPrototypeOf`，但传非对象时**抛异常**（`Object` 版会装箱） |
| `has` | `in` 运算符的函数版（**不是** `hasOwnProperty`——`has` 会查原型链） |
| `isExtensible` | 同 `Object.isExtensible`，但传非对象时**抛异常**（`Object` 版直接返回 `false`） |
| `preventExtensions` | 同 `Object.preventExtensions`，但 1) 传非对象**抛错**而不是什么都不做并原样返回；2) 失败**返回 `false`** 而不是抛错 |
| `setPrototypeOf` | 同 `Object.setPrototypeOf`，但 1) 传非对象**抛错**；2) 失败**返回 `false`** 而不是抛错 |

### PROXY

`<<<PAGE 409>>>`

**Proxy（代理）** 是这样一种对象：你可以在它**通往目标对象（target）的途中**拦截对象的基本操作。创建时可为若干 **trap（陷阱）** 定义 handler。

> [!abstract] 典型用例
> - 记录（log）对象上发生的所有操作
> - 让"读/写不存在的属性"变成**错误**（而不是返回 `undefined` 或凭空创建属性）
> - 在两块代码之间充当**边界**（例如 API 与其使用方）
> - 创建可变对象的**只读视图**
> - **隐藏**对象里的信息，或让它**看起来**拥有更多它其实没有的信息
>
> 由于能挂钩（且多数情况下能改写）基本操作，**几乎没有什么限制**。

##### 首个示例

LISTING 14-1: Initial Proxy example—initial-proxy-example.js（原文照录）

```js
const obj = {
    testing: "abc"
};
const p = new Proxy(obj, {
    get(target, name, receiver) {
        console.log(`(getting property '${name}')`);
        return Reflect.get(target, name, receiver);
    }
});
```

`<<<PAGE 410>>>`

```js
console.log("Getting 'testing' directly...");
console.log(`Got ${obj.testing}`);
console.log("Getting 'testing' via proxy...");
console.log(`Got ${p.testing}`);
console.log("Getting non-existent property 'foo' via proxy...");
console.log(`Got ${p.foo}`);
```

输出：

```
Getting 'testing' directly...
Got abc
Getting 'testing' via proxy...
(getting property 'testing')
Got abc
Getting non-existent property 'foo' via proxy...
(getting property 'foo')
Got undefined
```

> [!abstract] 三点观察
> 1. 创建代理 = `new Proxy(target, { 若干 trap handler })`
> 2. **直接对 target 做的操作不会触发代理**——只有"经由代理"的操作才会（注意第一、二行之间没有 `(getting property 'testing')`）
> 3. `get` trap **不限定某个属性**：代理上**所有**属性访问都过它，**包括不存在的属性**（末尾的 `foo`）

##### 改写返回值

LISTING 14-2: Simple Proxy example with modification—simple-mod-proxy-example.js（原文照录）

```js
const obj = {
    testing: "abc"
};
const p = new Proxy(obj, {
    get(target, name, receiver) {
        console.log(`(getting property '${name}')`);
        let value = Reflect.get(target, name, receiver);
        if (value && typeof value.toUpperCase === "function") {
            value = value.toUpperCase();
        }
        return value;
    }
});
```

`<<<PAGE 411>>>`

```js
console.log("Getting directly...");
console.log(`Got ${obj.testing}`);
console.log("Getting via proxy...");
console.log(`Got ${p.testing}`);
```

输出：

```
Getting directly...
Got abc
Getting via proxy...
(getting property 'testing')
Got ABC
```

##### 13 个 trap 一览

> [!warning] 语料缺失说明（非原文问题）
> 原书 **Table 14-2（Trap 名称与其拦截的基本操作）** 位于 p412；本语料中 p412 所在区域为**空白页**，表格内容**缺失**。下表由本章正文与 ECMAScript 规范的基本操作名称**重建**，非原文照录，请以原书表格为准核对。

| Trap | 拦截的基本操作 | 典型触发场景 | 对应的 `Reflect` 方法 |
|---|---|---|---|
| `apply` | `[[Call]]` | 调用函数/方法 | `Reflect.apply` |
| `construct` | `[[Construct]]` | `new` | `Reflect.construct` |
| `defineProperty` | `[[DefineOwnProperty]]` | `Object.defineProperty`、**赋值创建/修改数据属性** | `Reflect.defineProperty` |
| `deleteProperty` | `[[Delete]]` | `delete` | `Reflect.deleteProperty` |
| `get` | `[[Get]]` | 读属性（含原型链） | `Reflect.get` |
| `getOwnPropertyDescriptor` | `[[GetOwnProperty]]` | `getOwnPropertyDescriptor`、`Object.keys`、**`[[Set]]` 内部** | `Reflect.getOwnPropertyDescriptor` |
| `getPrototypeOf` | `[[GetPrototypeOf]]` | `Object.getPrototypeOf`、`instanceof`、`Object.prototype.__proto__` getter | `Reflect.getPrototypeOf` |
| `has` | `[[HasProperty]]` | `in`、`with` | `Reflect.has` |
| `isExtensible` | `[[IsExtensible]]` | `Object.isExtensible` | `Reflect.isExtensible` |
| `ownKeys` | `[[OwnPropertyKeys]]` | `Object.keys`、`getOwnPropertyNames`、`getOwnPropertySymbols`、`Object.assign` | `Reflect.ownKeys` |
| `preventExtensions` | `[[PreventExtensions]]` | `Object.preventExtensions`、`seal`、`freeze` | `Reflect.preventExtensions` |
| `set` | `[[Set]]` | 赋值（**数据属性与访问器属性都触发**） | `Reflect.set` |
| `setPrototypeOf` | `[[SetPrototypeOf]]` | `Object.setPrototypeOf` | `Reflect.setPrototypeOf` |

> [!info] `Reflect` 与 trap 的机械对应
> 因为 `Reflect` 的方法名**与 trap 同名**、且**期望的参数与 trap 提供的完全一致**，所以想"把所有操作都记一笔日志然后照常执行"时，甚至可以用一个**简单循环**把二者接起来，而不必逐个手写。

##### 被移除的第 14 个 trap：enumerate

> [!note] ES2015 → ES2016 的删减（参见 **TC39** 流程）
> ES2015 原本定义了第 14 个 trap `enumerate`（由 `for-in` 循环在代理上初始化时触发，配套有 `Reflect.enumerate`），**ES2016 中被移除**，原因是引擎实现者提出的**性能与可观测性**问题：
> - 要做到**高效**，它就会有**可观测的副作用**（例如能让人分辨出"这是不是个代理"）
> - 要想**无可观测副作用**，它就**低效**
>
> 这正是第 1 章讲的**新流程的价值**所在：特性进入规范前需要**多个实现**，从而在这类问题落地为规范之前就把它暴露出来。

> [!tip] 没写 handler 的 trap 会怎样
> 直接**转发给 target**。这就是为什么 Listing 14-2 只需定义 `get` 一个 handler。

### 示例：Logging Proxy

一个记录对象上**所有**基本操作的代理。代码在下载包的 `logging-proxy.js` 里。

> [!warning] 为什么要给对象"起名字"
> 示例用一张 **WeakMap** 记录对象 → 名字的映射，日志里输出**名字**而非对象内容。这既是为了可读性，也是**必需**的：需要记录的对象若是**代理本身**，打印其内容会**触发 trap**，某些 trap 下会导致**递归爆栈**。

##### log 函数与名字表

`<<<PAGE 413>>>`

```js
const names = new WeakMap();
function log(label, params) {
    console.log(label + ": " + Object.getOwnPropertyNames(params).map(key => {
        const value = params[key];
        const name = names.get(value);
        const display = name ? name : JSON.stringify(value);
        return `${key} = ${display}`;
    }).join(", "));
}
```

```js
const example = {"answer": 42};
names.set(example, "example");
log("Testing 1 2 3", {value: example});
```

```
Testing 1 2 3: value = example
```

##### 全部 13 个 handler

`<<<PAGE 414>>>`

```js
const handlers = {
    apply(target, thisValue, args) {
        log("apply", {target, thisValue, args});
        return Reflect.apply(target, thisValue, args);
    },
    construct(target, args, newTarget) {
        log("construct", {target, args, newTarget});
        return Reflect.construct(target, args, newTarget);
    },
    defineProperty(target, propName, descriptor) {
        log("defineProperty", {target, propName, descriptor});
        return Reflect.defineProperty(target, propName, descriptor);
    },
    deleteProperty(target, propName) {
        log("deleteProperty", {target, propName});
        return Reflect.deleteProperty(target, propName);
    },
    get(target, propName, receiver) {
        log("get", {target, propName, receiver});
        return Reflect.get(target, propName, receiver);
    },
    getOwnPropertyDescriptor(target, propName) {
        log("getOwnPropertyDescriptor", {target, propName});
        return Reflect.getOwnPropertyDescriptor(target, propName);
    },
    getPrototypeOf(target) {
        log("getPrototypeOf", {target});
        return Reflect.getPrototypeOf(target);
    },
    has(target, propName) {
        log("has", {target, propName});
        return Reflect.has(target, propName);
    },
    isExtensible(target) {
        log("isExtensible", {target});
        return Reflect.isExtensible(target);
    },
    ownKeys(target) {
        log("ownKeys", {target});
        return Reflect.ownKeys(target);
    },
    preventExtensions(target) {
        log("preventExtensions", {target});
        return Reflect.preventExtensions(target);
    },
    set(target, propName, value, receiver) {
        log("set", {target, propName, value, receiver});
        return Reflect.set(target, propName, value, receiver);
    },
    setPrototypeOf(target, newProto) {
        log("setPrototypeOf", {target, newProto});
        return Reflect.setPrototypeOf(target, newProto);
    }
};
```

##### 被测的计数器类

```js
class Counter {
    constructor(name) {
        this.value = 0;
        this.name = name;
    }
    increment() {
        return ++this.value;
    }
}
```

```js
const c = new Counter("counter");
const cProxy = new Proxy(c, handlers);
names.set(c, "c");
names.set(cProxy, "cProxy");
```

##### 逐步观察输出

**① 读属性（get）**

`<<<PAGE 415>>>`

```
---- Getting cProxy.value (before increment):
get: target = c, propName = "value", receiver = cProxy
cProxy.value (before) = 0
```

> [!note] receiver 是什么
> `receiver` = **接收到该 `[[Get]]` 调用的对象**，这里就是代理 `cProxy` 自身。

**② 调用方法（get + get + set + getOwnPropertyDescriptor + defineProperty）**

```
---- Calling cProxy.increment():
get: target = c, propName = "increment", receiver = cProxy
get: target = c, propName = "value", receiver = cProxy
set: target = c, propName = "value", value = 1, receiver = cProxy
getOwnPropertyDescriptor: target = c, propName = "value"
defineProperty: target = c, propName = "value", descriptor = {"value":1}
```

一次调用触发**四种** trap，其中一个两次。为什么最后两条？

> [!abstract] 普通对象默认 `[[Set]]` 的实现方式（为代理而设计）
> 1. 先（**不经过代理**）判断属性是**数据属性**还是**访问器属性**
> 2. 访问器 ⇒ 调用 setter
> 3. 数据属性 ⇒ **经代理** `[[GetOwnProperty]]` 取描述符 → 改其 `value` → 用 `[[DefineOwnProperty]]` 写回
> 4. 属性尚不存在 ⇒ 造一个数据属性描述符，再用 `[[DefineOwnProperty]]` 创建
>
> 看似绕，但好处是：**所有修改属性的操作**（可写性、可配置性、可扩展性、乃至值本身）都汇入**同一个中心操作 `[[DefineOwnProperty]]`**。

**③ 再读、取键、删除、in**

```
---- Getting cProxy.value (after increment):
get: target = c, propName = "value", receiver = cProxy
cProxy.value (after) = 1
---- Getting cProxy's own enumerable string-named keys:
ownKeys: target = c
getOwnPropertyDescriptor: target = c, propName = "value"
getOwnPropertyDescriptor: target = c, propName = "name"
["value", "name"]
---- Deleting cProxy.value:
deleteProperty: target = c, propName = "value"
---- Checking whether cProxy has a 'value' property:
has: target = c, propName = "value"
"value" in cProxy? false
```

> [!tip] `Object.keys` 为何额外触发两次 `getOwnPropertyDescriptor`
> `ownKeys` 只给出**键列表**；`Object.keys` 还要**逐个查 `enumerable`** 才能决定是否纳入结果数组。

**④ 原型相关**

`<<<PAGE 417>>>`

```
---- Getting the prototype of cProxy:
getPrototypeOf: target = c
Object.getPrototypeOf(cProxy) === Counter.prototype? true
---- Setting the prototype of cProxy to Object.prototype:
setPrototypeOf: target = c, newProto = {}
---- Getting the prototype of cProxy again:
getPrototypeOf: target = c
Object.getPrototypeOf(cProxy) === Counter.prototype? false
```

> [!warning] 重要事实
> 代理把操作**透传给 target**，所以取到的是 **target 的原型**，不是代理自己的。事实上由于代理是这种工作方式，**它们根本没有自己的原型**，而且 **`Proxy` 构造函数没有 `prototype` 属性**。

**⑤ 可扩展性**

```
---- Is cProxy extensible?:
isExtensible: target = c
Object.isExtensible(cProxy) (before)? true
---- Preventing extensions on cProxy:
preventExtensions: target = c
---- Is cProxy still extensible?:
isExtensible: target = c
Object.isExtensible(cProxy) (after)? false
```

**⑥ 函数代理：apply 与 construct**

`<<<PAGE 418>>>`

```js
const func = function() { console.log("func ran"); };
const funcProxy = new Proxy(func, handlers);
names.set(func, "func");
names.set(funcProxy, "funcProxy");
```

```
---- Calling funcProxy as a function:
apply: target = func, thisValue = undefined, args = []
func ran
---- Calling funcProxy as a constructor:
construct: target = func, args = [], newTarget = funcProxy
get: target = func, propName = "prototype", receiver = funcProxy
func ran
```

> [!note] `construct` 为何带出一次 `get`
> 传统函数都能当构造器用；构造过程中需要取 `prototype` 属性，于是又触发一次 `get`。

**⑦ 非构造器的代理：**Construct** 根本不存在**

`<<<PAGE 419>>>`

```js
const arrowFunc = () => { console.log("arrowFunc ran"); };
const arrowFuncProxy = new Proxy(arrowFunc, handlers);
names.set(arrowFunc, "arrowFunc");
names.set(arrowFuncProxy, "arrowFuncProxy");
```

```
---- Calling arrowFuncProxy as a function:
apply: target = arrowFunc, thisValue = undefined, args = []
arrowFunc ran
---- Calling arrowFuncProxy as a constructor:
TypeError: arrowFuncProxy is not a constructor
```

> [!abstract] 关键结论
> 代理**只有在 target 具备某个内部方法时**才具备它：target 没有 `[[Construct]]`（箭头函数、方法）⇒ 代理也**没有** ⇒ 试图 `new` 时**连 trap 都不会触发**，直接失败。

**⑧ 收尾：函数也是对象**

```
---- Getting name of arrowFuncProxy:
get: target = arrowFunc, propName = "name", receiver = arrowFuncProxy
arrowFuncProxy.name = arrowFunc
```

### Proxy Traps（逐一详解）

`<<<PAGE 419>>>`

#### 共同特征

> [!abstract] 任何 trap handler 都可以
> - **自己处理**该操作，**完全不碰** target
> - **调整**该操作（有时只能在限定范围内调整）
> - **拒绝**该操作——返回失败标志或抛错
> - 执行**任何副作用**（如打日志），因为 handler 就是任意代码

存在限制的地方，限制来自**所有对象（包括代理这类异质对象）都必须遵守的基本不变量**（essential invariant behavior）。

#### apply trap

`<<<PAGE 420>>>`

拦截可调用对象的 `[[Call]]`。**仅当 target 可调用时**代理才有 `[[Call]]`（否则调用代理直接 TypeError）。

| 参数 | 含义 |
|---|---|
| `target` | 代理的目标 |
| `thisValue` | 调用时用作 `this` 的值 |
| `args` | 调用参数数组 |

返回值被用作**调用操作的返回值**（无论是否真的调用了目标函数）。

> [!tip] 无限制
> 与某些其他 trap 不同，**`apply` handler 没有任何限制**——可以调用、也可以不调用底层函数，可以返回任意值，也可以抛错。

#### construct trap

拦截构造器的 `[[Construct]]`。**仅当 target 是构造器**（class 构造器或传统函数）时适用。

| 参数 | 含义 |
|---|---|
| `target` | 代理的目标 |
| `args` | 调用参数数组 |
| `newTarget` | `new.target` 的值（见第 4 章） |

返回值作为构造操作的结果。**唯一限制**：如果返回（而非抛错），返回值**必须是对象**——返回 `null` 或基本类型会导致代理抛错。

#### defineProperty trap

拦截 `[[DefineOwnProperty]]`。注意它**不只是** `Object.defineProperty` / `Reflect.defineProperty` 会触发——**数据属性被赋值**、**属性通过赋值被创建**时也会触发。

| 参数 | 含义 |
|---|---|
| `target` | 代理的目标 |
| `propName` | 要定义/重定义的属性名 |
| `descriptor` | 要应用的描述符 |

成功返回 `true`（包括"属性已经与描述符一致"的情形），错误返回 `false`（真值/假值会被按需强制转换）。

> [!warning] 返回 `true` 时的不变量限制——不能"撒谎说成功了"
> 下列情形若报告成功，处理结束后**抛错**：
> - 属性**不存在**，且 target **不可扩展**
> - 属性**不存在**，且描述符把它标记为**不可配置**
> - 属性**存在且可配置**，但描述符把它标记为**不可配置**
> - 属性**存在**且应用该描述符会抛错（如属性不可配置、描述符却在改其配置）
>
> 返回 `false`（失败）时**没有任何限制**，即使属性实际上与描述符完全一致（本来该返回 `true`）也行。

> [!note] `defineProperty` 不会让 `set` 变多余
> 设置**数据属性**的值会触发 `defineProperty`，但设置**访问器属性**的值只触发 `set`。二者覆盖的场景不同。

LISTING 14-3: defineProperty trap example—defineProperty-trap-example.js（原文照录）

```js
const obj = {};
const p = new Proxy(obj, {
    defineProperty(target, propName, descriptor) {
        if ("writable" in descriptor && !descriptor.writable) {
            const currentDescriptor =
                Reflect.getOwnPropertyDescriptor(target, propName);
            if (currentDescriptor && currentDescriptor.writable) {
                return false;
            }
        }
        return Reflect.defineProperty(target, propName, descriptor);
    }
});
```

`<<<PAGE 422>>>`

```js
p.a = 1;
console.log(`p.a = ${p.a}`);
console.log("Trying to make p.a non-writable...");
console.log(
    `Result of defineProperty: ${Reflect.defineProperty(p, "a", {writable: false})}`
);
console.log("Setting pa.a to 2...");
p.a = 2;
console.log(`p.a = ${p.a}`);
```

> [!question] 为什么这里用 `Reflect.defineProperty` 而不是 `Object.defineProperty`？
> 因为想展示 **`false` 这个返回值**以及"调用之后 `a` 依然可写"。若用 `Object.defineProperty`，它会**抛错**而不是返回 `false`，那就得写 `try/catch`。
> **用哪个取决于你要返回值还是要异常**，两种调用各有用途。

> [!note] 原文笔误
> 上一块的 `console.log("Setting pa.a to 2...")` 应为 `p.a`（多了一个 `a`）。

> [!warning] 描述符对象是"新建"的
> 若 trap 由 `defineProperty`（`Object` 版或 `Reflect` 版）调用触发，handler **不会**收到传入该函数的描述符对象**本身**，而是一个**专为 trap 新建**的对象，**只含合法的属性名**。因此即使调用方在描述符上挂了额外属性，trap 也**收不到**。

#### deleteProperty trap

`<<<PAGE 423>>>`

拦截 `[[Delete]]`。参数：`target`、`propName`。成功返回 `true`，失败返回 `false`（与非严格模式下 `delete` 运算符一致；严格模式下失败的 `delete` 会抛错，真值/假值会被强制转换）。

> [!warning] 不变量
> 属性**存在于 target 且不可配置**时不能返回 `true`，否则抛错。

LISTING 14-4: deleteProperty trap example—deleteProperty-trap-example.js（原文照录）

```js
const obj = {value: 42};
const p = new Proxy(obj, {
    deleteProperty(target, propName, descriptor) {
        if (propName === "value") {
            return false;
        }
        return Reflect.deleteProperty(target, propName, descriptor);
    }
});
console.log(`p.value = ${p.value}`);
console.log("deleting 'value' from p in loose mode:");
console.log(delete p.value); // false
(() => {
    "use strict";
    console.log("deleting 'value' from p in strict mode:");
    try {
        delete p.value;
    } catch (error) {
        // TypeError: 'deleteProperty' on proxy: trap returned
        // falsish for property 'value'
        console.error(error);
    }
})();
```

> [!warning] 原文笔误
> `deleteProperty` trap **只接收两个参数**（`target`、`propName`）。Listing 14-4 中多写了第三个形参 `descriptor`，并把它传给了 `Reflect.deleteProperty`（该调用只使用前两个参数）。功能上无害，但属原文笔误。

#### get trap

拦截 `[[Get]]`。

| 参数 | 含义 |
|---|---|
| `target` | 代理的目标 |
| `propName` | 属性名 |
| `receiver` | 接收到该 `[[Get]]` 调用的对象 |

返回值即属性访问看到的值。

> [!abstract] receiver 的意义
> 只在属性是**访问器属性**（而非数据属性）时才重要——它是"若无 handler，访问器调用中 `this` 会是什么"。
> - 通常 `receiver` 就是代理
> - 但也可能是**把代理当原型用**的对象——代理也是对象，没人禁止把它当原型
>
> 因此转发给 `Reflect.get` 时，你**可以选择不传 `receiver`**（让访问器里的 `this` 变成 target），也可以**换成别的对象**。

`<<<PAGE 424>>>`

> [!warning] get 的两条不变量（违反即抛错）
> - target 的属性是**不可配置、只读的数据属性**时，返回的值**与底层值不同**
> - target 的属性是**不可配置的只写访问器**（只有 setter 没有 getter）时，返回了 **`undefined` 以外**的值

#### getOwnPropertyDescriptor trap

拦截 `[[GetOwnProperty]]`。参数：`target`、`propName`。

期望返回**属性描述符对象**，属性不存在时返回 `undefined`；返回**其他任何东西（含 `null`）**都抛错。

> [!abstract] 属性描述符的全部字段（按属性类型组合使用）
> | 字段 | 含义 |
> |---|---|
> | `writable` | 是否可写（**仅数据属性**）；缺省 `false` |
> | `enumerable` | 是否可枚举；缺省 `false` |
> | `configurable` | 是否可配置；缺省 `false` |
> | `value` | 数据属性的值；访问器属性**不含**此字段 |
> | `get` | 访问器属性的 getter（**不能**与 `value`/`writable` 同现） |
> | `set` | 访问器属性的 setter（**不能**与 `value`/`writable` 同现） |

> [!note] 返回的描述符也"不是原样返回"
> trap 返回的对象**不会直接交给**请求方；引擎会**新建一个描述符对象**，只从中取**合法属性**，其余静默忽略。

`<<<PAGE 425>>>`

> [!warning] 四条不变量（违反即抛错）
> - 返回 `undefined`，而 target **有**该属性且 target **不可扩展**
> - 返回 `undefined`，而 target **有**该属性且该属性**不可配置**
> - 返回一个**不可配置**属性的描述符，而该属性**不存在**或**是可配置的**
> - 返回了该属性的描述符，但该属性**不存在**且 target **不可扩展**

> [!tip] 主要用途
> **隐藏** target 上真实存在的属性。但这件事**不简单**——要同时处理好几个 trap。见后文"Example: Hiding Properties"。

#### getPrototypeOf trap

拦截 `[[GetPrototypeOf]]`。只接收 `target`。期望返回**对象或 `null`**。

- target **可扩展** ⇒ 可以返回**任意**对象
- target **不可扩展** ⇒ **必须**返回 target 真实的原型

> [!warning] 何时**不会**被调用
> 在代理上做 `[[Get]]`、因代理本身没有该属性而要**沿原型链查找**时，**不会**调用代理的 `getPrototypeOf`：因为 `[[Get]]`（正常情况下）被**转发给了 target**，此刻沿原型链所用的 `[[GetPrototypeOf]]` 是**在 target 上**调用的。

LISTING 14-5: getPrototypeOf trap example—getPrototypeOf-trap-example.js（原文照录）

```js
const proto = {
    testing: "one two three"
};
const obj = Object.create(proto);
const p = new Proxy(obj, {
    getPrototypeOf(target) {
        return null;
    }
});
console.log(p.testing);                // one two three
console.log(Object.getPrototypeOf(p)); // null
```

> [!abstract] 反直觉之处
> 原型**仍然参与属性解析**（`p.testing` 拿到 `"one two three"`），但**对外报告**的原型是 `null`。

#### has trap

`<<<PAGE 426>>>`

拦截 `[[HasProperty]]`（自身或经原型链是否有该属性）。参数：`target`、`propName`；返回 `true`/`false`（真值/假值会被强制转换）。

> [!warning] 两条不变量（违反即抛错）
> - 属性**存在且不可配置**却返回 `false`
> - target **不可扩展**、属性存在却返回 `false`
>
> 反过来：即使 target 不可扩展，handler **允许**为**不存在**的属性返回 `true`。

典型用法就是隐藏属性 / 虚报属性。

#### isExtensible trap

拦截 `[[IsExtensible]]`。只接收 `target`，返回 `true`/`false`。

> [!warning] 最受限制的 trap
> **必须返回与 target 自身一致的值**。因此它**只对副作用（如日志）有用**。

#### ownKeys trap

`<<<PAGE 427>>>`

拦截 `[[OwnPropertyKeys]]`——生成对象**自有**属性键的数组，**包括不可枚举的**以及 **Symbol** 键名的。只接收 `target`。

期望返回**数组或类数组对象**（**不能**只返回可迭代对象，必须是类数组的）。

> [!warning] 返回的数组会抛错的四种情形
> - 有**重复项**
> - 含有**非字符串、非 Symbol** 的项
> - target **不可扩展**时有**缺失或多余**的项
> - **缺少** target 上某个**不可配置**属性的项
>
> 换言之：可以**隐藏**属性（前提是可配置且 target 可扩展），也可以**多报**属性（前提是 target 可扩展）。

#### preventExtensions trap

拦截 `[[PreventExtensions]]`。只接收 `target`，返回 `true`/`false`。

> [!warning] 不变量
> 返回 `true` 但 target **仍可扩展** ⇒ 抛错；但 target **不可扩展**时允许返回 `false`（即可以失败）。

LISTING 14-6: preventExtensions trap example—preventExtensions-trap-example.js（原文照录）

```js
const obj = {};
const p = new Proxy(obj, {
    preventExtensions(target) {
        return false;
    }
});
console.log(Reflect.isExtensible(p));      // true
console.log(Reflect.preventExtensions(p)); // false
console.log(Reflect.isExtensible(p));      // true
```

#### set trap

`<<<PAGE 428>>>`

拦截 `[[Set]]`。**数据属性与访问器属性的赋值都会触发**；若 handler 放行且被设置的是**数据属性**，则 `defineProperty` trap **也会**被触发来写入值。

| 参数 | 含义 |
|---|---|
| `target` | 代理的目标 |
| `propName` | 属性名 |
| `value` | 要设置的值 |
| `receiver` | 接收到该操作的对象 |

返回 `true`/`false`。

> [!warning] 两条不变量（返回 `true` 时违反即抛错）
> - 属性**存在于 target**，是**不可配置、不可写的数据属性**，且其值与被设置的值**不符**
> - 属性**存在于 target**，是**不可配置的访问器属性**且**没有 setter**
>
> 反过来：通过返回 `false`，`set` **可以阻止赋值**，即使属性不可配置、即使 target 不可扩展。

#### setPrototypeOf trap

拦截 `[[SetPrototypeOf]]`。参数：`target`、`newProto`；返回 `true`/`false`。

> [!warning] 不变量
> target **不可扩展**时，除非要设置的原型**已经是** target 的原型，否则不能返回 `true`。但可以**拒绝**（返回 `false`）。

LISTING 14-7: setPrototypeOf trap example—setPrototypeOf-trap-example.js（原文照录）

```js
const obj = {foo: 42};
const p = new Proxy(obj, {
    setPrototypeOf(target, newProto) {
        // Return false unless `newProto` is already `target`'s prototype
        return Reflect.getPrototypeOf(target) === newProto;
    }
});
console.log(Reflect.getPrototypeOf(p) === Object.prototype); // true
console.log(Reflect.setPrototypeOf(p, Object.prototype));    // true
console.log(Reflect.setPrototypeOf(p, Array.prototype));     // false
```

### 示例：Hiding Properties

`<<<PAGE 429>>>`

> [!abstract] 难度分层
> 隐藏**不可变对象**的属性相当容易；当对象上的操作**可能改动**被隐藏的属性时，就相当复杂了。

#### 先问：真的需要吗？

> [!note] 多数情况下不需要
> 大多数有"声明式私有属性"的语言都留了**后门**（通过反射）让人拿到私有信息。有趣的是，**JavaScript 自己的私有字段没有后门**（见第 18 章）。
> 所以多数场景里，**命名约定**或一句"别访问这个属性"的文档就够用了。

若确实不够，至少**四条路**：

1. 在构造器里把方法做成**闭包**而非挂到原型上，"属性"存在构造器作用域的变量/参数里
2. 用 **WeakMap**（第 12 章）——想隐藏的属性**根本不在对象上**
3. 用**私有字段**（第 18 章）——等实现落地（作者写作时处于 **Stage 3**）或靠转译
4. 用**代理**隐藏属性

> [!tip] 何时只能选第 4 条
> 当你**无法修改**被代理对象的实现，前三条都用不上时。

#### 被隐藏的目标

```js
class Counter {
    constructor(name) {
        this._value = 0;
        this.name = name;
    }
    increment() {
        return ++this._value;
    }
    get value() {
        return this._value;
    }
}
```

`<<<PAGE 430>>>`

```js
const c = new Counter("c");
console.log("c.value before increment:");
console.log(c.value);                     // 0
console.log("c._value before increment:");
console.log(c._value);                    // 0
c.increment();
console.log("c.value after increment:");
console.log(c.value);                     // 1
console.log("c._value after increment:");
console.log(c._value);                    // 1
console.log("'_value' in c:");
console.log('_value' in c);               // true
console.log("Object.keys(c):");
console.log(Object.keys(c));              // ["name", "_value"]
c._value = 42;
console.log("c.value after changing _value:");
console.log(c.value);                     // 42
```

（对应下载包中的 `not-hiding-properties.js`。）

#### 至少需要挂钩的操作

| Trap | 用它做什么 |
|---|---|
| `get` | 对该属性返回 `undefined` 而不是它的值 |
| `getOwnPropertyDescriptor` | 返回 `undefined` 而不是描述符 |
| `has` | 不报告该属性存在 |
| `ownKeys` | 同上（键列表里排除它） |
| `defineProperty` | 不允许设置该属性（直接赋值、`Object.defineProperty`、`Reflect.defineProperty 都不行），也不允许改其可枚举性等 |
| `deleteProperty` | 不允许删除该属性 |

> [!tip] 为什么**不需要** `set`
> 所有修改**数据属性**的操作最终都走 `defineProperty` trap。
> （若要隐藏的是**访问器属性**，那就需要 `set`——因为只有数据属性的改动才走 `defineProperty`。）

#### 第一版：会失败

LISTING：hiding-properties-1.js（原文照录）

```js
function getCounter(name) {
    const p = new Proxy(new Counter(name), {
        get(target, name, receiver) {
            if (name === "_value") {
                return undefined;
            }
            return Reflect.get(target, name, receiver);
        },
        getOwnPropertyDescriptor(target, propName) {
            if (name === "_value") {
                return undefined;
            }
            return Reflect.getOwnPropertyDescriptor(target, propName);
        },
        defineProperty(target, name, descriptor) {
            if (name === "_value") {
                return false;
            }
            return Reflect.defineProperty(target, name, descriptor);
        },
```

`<<<PAGE 431>>>`

```js
        has(target, name) {
            if (name === "_value") {
                return false;
            }
            return Reflect.has(target, name);
        },
        ownKeys(target) {
            return Reflect.ownKeys(target).filter(key => key !== "_value");
        }
    });
    return p;
}
```

看似天衣无缝，但同样的操作序列跑下来：

```js
const p = getCounter("p");
console.log("p.value before increment:");
console.log(p.value);                     // 0
console.log("p._value before increment:");
console.log(p._value);                    // undefined
p.increment();                            // Throws an error!
```

```
TypeError: 'defineProperty' on proxy: trap returned falsish for property '_value'
```

> [!warning] 原文笔误
> `getOwnPropertyDescriptor(target, propName)` 里判断的是 **`name`** 而不是 **`propName`**。这里的 `name` 是外层 `getCounter` 的形参（计数器的名字，如 `"p"`），**永远不等于** `"_value"`，所以这个分支实际**永不生效**。正确写法应为 `if (propName === "_value")`。

> [!question] 为什么 `Counter` 内部的那一行也会经过代理？
> `p.increment()` 的执行过程：
> 1. 对对象做 `[[Get]]` 取 `increment`——名字不是 `"_value"`，`get` handler 经 `Reflect.get` 返回该函数
> 2. 对 `increment` 做 `[[Call]]`，`this` 设为……**代理**，不是 target（毕竟写的是 `p.increment()`）
>
> 于是 `++this._value` 里的 `this` 是 `p`，写入 `_value` 走 `defineProperty` 被拒 ⇒ 抛错。

#### 第二版：给函数套一层可复用的代理

```js
function getCounter(name) {
    const functionProxies = new WeakMap();
    const p = new Proxy(new Counter(name), {
        get(target, name) {
            if (name === "_value") {
                return undefined;
            }
            let value = Reflect.get(target, name);
            if (typeof value === "function") {
                let funcProxy = functionProxies.get(value);
                if (!funcProxy) {
                    funcProxy = new Proxy(value, {
                        apply(funcTarget, thisValue, args) {
                            const t = thisValue === p ? target : thisValue;
                            return Reflect.apply(funcTarget, t, args);
                        }
                    });
                    functionProxies.set(value, funcProxy);
                    value = funcProxy;
                }
            }
            return value;
        },
        // ...no changes to the other trap handlers...
    });
    return p;
}
```

> [!abstract] 关键一招
> `apply` trap 中：`thisValue === p ? target : thisValue`——**若调用时的 `this` 是代理，就换成真正的 target**。于是 `increment` 内部的 `this` 是 target，`++this._value` 直写底层对象，不再经过代理。
> 用 **WeakMap** 缓存"原函数 → 函数代理"，避免每次调用都新建代理（也保留函数的 `name`、`length` 等属性）。

#### 仍然可能绕过

`<<<PAGE 432>>>`

```js
const { increment } = Object.getPrototypeOf(p);
increment.call(p);
// => Throws TypeError: 'defineProperty' on proxy: trap returned falsish...
```

或者：**给代理再套一层代理**、或**把被代理的计数器当原型用**——两种情况里 `thisValue === p` 都不再成立。

- "被当原型"这种情况**可以**处理：遍历 `thisValue` 的原型链，看代理是否在其中
- **代理套代理**这种情况，**大概无法**work around

> [!warning] 本章最重要的 takeaway
> 除了"**极其彻底地测试你的代理**"之外，就是：代理**极其强大**，但在真实使用中**也可能极其复杂**。

### Revocable Proxies（可撤销代理）

`<<<PAGE 432>>>`

在"API ↔ 使用方"的边界场景里尤其有用：**时机到了就把你交出去的那个（代理）对象撤销掉**。撤销做两件重要的事：

1. 让被撤销代理上的**所有操作都以错误失败**——最彻底的门禁
2. **断开**代理与 target 的链接 ⇒ 尽管使用方代码仍持有代理引用，**target 可以被垃圾回收**。这把"被使用方强引用的已撤销代理"的内存影响降到最低

> [!info] 实测数字（原文）
> 一次快速测试显示：Chrome 的 V8 引擎里，一个已撤销的代理**只有 32 字节**（当然这可能变化），而 target 对象通常要大得多。

创建方式：调用 `Proxy.revocable`（而非 `new Proxy`），返回带 `proxy`（代理）和 `revoke`（撤销方法）的对象。

`<<<PAGE 433>>>`

LISTING 14-8: Revocable proxy example—revocable-proxy-example.js（原文照录）

```js
const obj = {answer: 42};
const { proxy, revoke } = Proxy.revocable(obj, {});
console.log(proxy.answer); // 42
revoke();
console.log(proxy.answer); // TypeError: Cannot perform 'get' on
                           // a proxy that has been revoked
```

> [!note] 示例为何没有 trap handler
> 纯粹为了简短。它完全可以带与本章其他代理相同的 handler 和行为。

### OLD HABITS TO NEW

`Reflect` 与 `Proxy` 本质上是**全新特性**，主要解决**新问题**而非给老问题提供新解法。但仍有两点习惯值得改。

#### 用代理，而不是指望使用方不改 API 对象

| | 做法 |
|---|---|
| **旧习惯** | 直接把 API 对象交给使用方代码 |
| **新习惯** | 交出**代理**（最好是可撤销的）。这样你能**控制**使用方的访问，包括（若给的是可撤销代理）在**适当的时机取消全部访问** |

#### 用代理把实现代码与插桩代码分离

| | 做法 |
|---|---|
| **旧习惯** | 把**插桩代码**（用于了解对象使用模式、性能等的代码）与**实现代码**混写在一起 |
| **新习惯** | 用一层代理承载插桩，让对象自身的代码保持干净 |

> [!question] 第 14 章自测
> 1. `Reflect` 相对"运算符 + `Object` 函数"的四点额外价值是什么？
> 2. `Reflect` 与 `Object` 同名函数的两条系统性差异是什么？哪个是例外？
> 3. 为什么有了 `example.apply` 还需要 `Reflect.apply`？三条理由？
> 4. `Reflect.construct` 比 `new` 多哪两件事？展开语法与它在"实参类型"上的互补之处？
> 5. 不用 `class` 怎么正确子化 `Error`？`newTarget` 决定了什么？
> 6. `Reflect.ownKeys` 更像哪两个函数的合体？与 `Object.keys` 差在哪？
> 7. `Reflect.get(target, name, receiver)` 的 `receiver` 在什么情况下才起作用？
> 8. 13 个 trap 分别拦截哪个内部操作？其中哪两个**只适用于函数**（且依赖 target 是否有该内部方法）？
> 9. 被移除的第 14 个 trap 叫什么？为什么被移除？这件事说明了什么？
> 10. 为什么 `Object.keys(proxy)` 会在 `ownKeys` 之后再触发若干 `getOwnPropertyDescriptor`？
> 11. 为什么设置数据属性会连带触发 `getOwnPropertyDescriptor` + `defineProperty`？`[[Set]]` 为什么这么设计？
> 12. 为什么箭头函数的代理 `new` 时连 `construct` trap 都不触发？
> 13. 哪些 trap **几乎没有限制**，哪些是**最受限制**的？最受限制的那个只能用来干什么？
> 14. `defineProperty`、`deleteProperty`、`has`、`ownKeys`、`preventExtensions`、`set`、`setPrototypeOf` 各自的不变量是什么？
> 15. `getPrototypeOf` trap 在什么情况下**不会**被调用？为什么？
> 16. 隐藏 `_value` 至少需要哪 6 个 trap？为什么**不需要** `set`（什么情况下才需要）？
> 17. 第一版隐藏实现为什么 `increment()` 会抛错？第二版用哪一行代码修好？为什么还要用 `WeakMap`？
> 18. 撤销代理做的两件重要的事分别是什么？V8 里一个已撤销代理实测多大？

## 15 Regular Expression Updates

`<<<PAGE 435>>>`

> [!abstract] 本章地图
> - `flags` 属性（ES2015）
> - 三个新标志：`y`（sticky，ES2015）、`u`（Unicode，ES2015）、`s`（dotAll，ES2018）
> - **命名捕获组**（ES2018）：`(?<name>…)`、`groups` 对象、`\k<name>` 反向引用、`$<name>` 替换令牌
> - **后行断言**（ES2018）：`(?<=Y)`、`(?<!Y)`，含"从右往左"处理带来的三个后果
> - **码点转义** `\u{…}`（ES2015+`u`）、**Unicode 属性转义** `\p{…}` / `\P{…}`（ES2018+`u`）
>
> 覆盖 p435–p453（书内印刷页 397–415）

### WHAT'S IN THIS CHAPTER?

- The flags property
- The `y`, `u`, and `s` flags
- Named capture groups
- Lookbehind assertions
- Unicode code point escapes
- Unicode property escapes

> [!note] 版本归属
> 这些特性主要来自 **ES2015** 与 **ES2018**。
>
> **原文笔误**：本章导语写的是 "added in **ES015** and ES2018"，应为 **ES2015**。

### THE FLAGS PROPERTY

`<<<PAGE 436>>>`

ES2015 起，正则实例有了 `flags` **访问器属性**，返回**包含该表达式全部标志的字符串**。

在此之前，想知道一个 `RegExp` 对象有哪些标志，只能：
- 逐个看反映单个标志的属性（`rex.global`、`rex.multiline`……）
- 或用 `toString()` 然后看字符串末尾

```js
const rex = /example/ig;
console.log(rex.flags); // "gi"
```

> [!abstract] 顺序由规范规定
> 标志**按字母序**给出，**与创建时的书写顺序无关**：`gimsuy`。
> 上例创建时写的是 `ig`，输出却是 `gi`，正是这个规则在起作用。
> （其中 `s`、`u`、`y` 三个新标志见后文。）

### NEW FLAGS

| 标志 | 名称 | 版本 | 作用 |
|---|---|---|---|
| `y` | sticky（粘滞） | ES2015 | 只从正则对象的 `lastIndex` 处**尝试匹配**，**不向后搜索** |
| `u` | Unicode | ES2015 | 启用默认关闭的一系列 Unicode 特性 |
| `s` | dotAll（点通配） | ES2018 | 让"任意字符"标记 `.` **也匹配行终止符** |

#### 粘滞标志（y）

引擎**不**在字符串中搜索，只检查**从 `lastIndex` 开始**是否匹配。

LISTING 15-1: Sticky flag example—sticky-example.js（原文照录）

```js
function tryRex(rex, str) {
    console.log(`lastIndex: ${rex.lastIndex}`);
    const match = rex.exec(str);
    if (match) {
        console.log(`Match:     ${match[0]}`);
        console.log(`At:        ${match.index}`);
    } else {
        console.log("No match");
    }
}
```

`<<<PAGE 437>>>`

```js
const str = "this is a test";

// Non-sticky, searches string:
tryRex(/test/, str);
// lastIndex: 0
// Match:     test
// At:        10

// Sticky, doesn't search, matches only at `lastIndex`:
const rex1 = /test/y;  // `rex.lastIndex` defaults to 0
tryRex(rex1, str);
// lastIndex: 0
// No match

const rex2 = /test/y;
rex2.lastIndex = 10;   // Sets where in the string we want to match
tryRex(rex2, str);
// lastIndex: 10
// Match:     test
// At:        10
```

> [!abstract] 结果解读
> - 无 `y`：`lastIndex` 是 0，但表达式**搜遍字符串**在索引 10 找到 "test"
> - 有 `y` 且 `lastIndex = 0`：索引 0 处不是 "test" ⇒ **不匹配**
> - 有 `y` 且 `lastIndex = 10`：匹配

> [!tip] 典型场景：逐 token 解析
> 在字符串里**逐 token 前进**，逐个尝试若干 token 模式时非常趁手。
> **在 `y` 出现之前**的做法：在表达式开头加 `^`（输入起始锚点），并且**把已处理的字符从字符串上切掉**，使匹配总发生在字符串开头。
> `y` 更简单，而且**避免了创建那些截断字符串**，因此更高效。

检查方式：看 `flags`，或看表达式的 **`sticky`** 属性（`true` 表示已设置）。

#### Unicode 标志（u）

ES2015 在很多方面改善了 JS 的 Unicode 支持（字符串方面见第 10 章），正则也包括在内。但**为了不破坏既有代码**，正则里新的 Unicode 特性**默认关闭**，用 `u` 开启。需要 `u` 的特性见后文"Unicode Features"。

检查方式：看 `flags`，或看表达式的 **`unicode`** 属性。

#### "Dot All" 标志（s）

`<<<PAGE 438>>>`

ES2018 加入。**许多正则流派**（含 JS）里 `.` **不匹配行终止符**（`\r`、`\n`，外加两个 Unicode 的 `\u2028`、`\u2029`）这一点经常让人踩坑。"dot all" 是常见解法。

ES2018 之前 JS 不支持，只能用变通写法：

| 变通写法 | 含义 |
|---|---|
| `[\s\S]` | 是空白或不是空白 ⇒ 任意 |
| `[\w\W]` | 是词字符或不是 ⇒ 任意 |
| `[^]` | **JS 特有**的空否定字符类——"不是无"等于"任意" |

LISTING 15-2: DotAll flag example—dotAll-example.js（原文照录）

```js
const str = "Testing\nAlpha\nBravo\nCharlie\nJavaScript";
console.log(str.match(/.[A-Z]/g));  // ["aS"]
console.log(str.match(/.[A-Z]/gs)); // ["\nA", "\nB", "\nC", "aS"]
```

> [!abstract] 结果解读
> - 无 `s`：只有 "JavaScript" 里的 `"aS"` 匹配（`.` 匹配 `a`，`[A-Z]` 匹配 `S`）
> - 有 `s`："Alpha" 的 `A`、"Bravo" 的 `B`、`Charlie` 的 `C` **前面的换行符**也能被 `.` 匹配

检查方式：看 `flags`，或看表达式的 **`dotAll`** 属性。

> [!warning] 原文编号不一致
> 正文写的是 "See **Listing 15‑3** for a 'dot all' example"，但该代码块自身的标题是 **LISTING 15-2**（文件名 `dotAll-example.js`）。后续"Parsing U.S. date format with anonymous capture groups"又标为 **LISTING 15-3**。这里的编号在原文中错位了一格。

### NAMED CAPTURE GROUPS

ES2018 加入，与既有的**匿名捕获组**并存。写法：

```
(?<name>pattern)
```

即：在组开头的 `?` 之后，用**尖括号**写上组名。

> [!abstract] 兼容使用方式
> 命名捕获组**完全**像匿名捕获组一样工作，因此照样可以：
> - 在匹配结果里按位置取（`result[1]` 等）
> - 在表达式后面作为**反向引用**（`\1` 等）
> - 在 `replace` 的**替换令牌**里使用（`$1` 等）
>
> 此外还能**按名字**引用它。

#### 基本功能

匿名捕获组：

```js
const rex = /testing (\d+)/g;
const result = rex.exec("This is a test: testing 123 testing");
console.log(result[0]);     // testing 123
console.log(result[1]);     // 123
console.log(result.index);  // 16
console.log(result.input);  // This is a test: testing 123 testing
```

`<<<PAGE 439>>>`

改成名为 `number` 的命名捕获组：

```js
const rex = /testing (?<number>\d+)/g;
const result = rex.exec("This is a test: testing 123 testing");
console.log(result[0]);     // testing 123
console.log(result[1]);     // 123
console.log(result.index);  // 16
console.log(result.input);  // This is a test: testing 123 testing
console.log(result.groups); // {"number": "123"}
```

> [!abstract] `groups` 对象
> 捕获值**仍然**出现在索引 1；新增的 `groups` 属性是一个对象，为每个命名捕获组提供同名属性。

> [!warning] `groups` **没有原型**
> 如同用 `Object.create(null)` 创建——**一个属性都没有**，连 `toString`、`hasOwnProperty` 这些通常继承自 `Object.prototype` 的都没有。
> 目的：你**不必担心**命名捕获组的名字与 `Object.prototype` 上的属性**冲突**。

#### 匿名 vs 命名：加一种日期格式的对比

##### 匿名版（单格式）

LISTING 15-3: Parsing U.S. date format with anonymous capture groups—anon-capture-groups1.js（原文照录）

```js
const usDateRex =
    /^(\d{1,2})[-\/](\d{1,2})[-\/](\d{4})$/;
function parseDate(dateStr) {
    const parts = usDateRex.exec(dateStr);
    if (parts) {
        let year  = +parts[3];
        let month = +parts[1] - 1;
        let day   = +parts[2];
        if (!isNaN(year) && !isNaN(month) && !isNaN(day)) {
            if (year < 50) {
                year += 2000;
            } else if (year < 100) {
                year += 1900;
            }
            return new Date(year, month, day);
        }
    }
    return null;
}
function test(str) {
    let result = parseDate(str);
    console.log(result ? result.toISOString() : "invalid format");
}

test("12/25/2019"); // Parses; shows date
test("2019/25/12"); // Doesn't parse; shows "invalid format"
```

> [!note] 已经有点不理想
> 你必须**记住**"年在索引 3、月在索引 1、日在索引 2"。

##### 匿名版（加第二种格式）

`<<<PAGE 440>>>`

LISTING 15-4: Adding a second date format with anonymous capture groups—anon-capture-groups2.js（原文照录）

```js
const usDateRex =
    /^(\d{1,2})[-\/](\d{1,2})[-\/](\d{4})$/;
const yearFirstDateRex =
    /^(\d{4})[-\/](\d{1,2})[-\/](\d{1,2})$/;
function parseDate(dateStr) {
    let year, month, day;
    let parts = yearFirstDateRex.exec(dateStr);
    if (parts) {
        year  = +parts[1];
        month = +parts[2] - 1;
        day   = +parts[3];
    } else {
        parts = usDateRex.exec(dateStr);
        if (parts) {
            year  = +parts[3];
            month = +parts[1] - 1;
            day   = +parts[2];
        }
    }
    if (parts && !isNaN(year) && !isNaN(month) && !isNaN(day)) {
        if (year < 50) {
            year += 2000;
        } else if (year < 100) {
            year += 1900;
        }
        return new Date(year, month, day);
    }
    return null;
}
function test(str) {
    let result = parseDate(str);
    console.log(result ? result.toISOString() : "invalid format");
}

test("12/25/2019"); // Parses; shows date
test("2019-12-25"); // Parses; shows date
test("12/25/19");   // Doesn't parse; shows "invalid format"
```

> [!warning] 维护代价
> 能用，但你得**依据哪个表达式匹配上了**，按"组在表达式中的次序"去索引匹配数组里**不同的下标**。**难读、难改、易错**。

##### 命名版（单格式）

`<<<PAGE 441>>>`

LISTING 15-5: Parsing U.S. date format with named capture groups—named-capture-groups1.js（原文照录）

```js
const usDateRex =
    /^(?<month>\d{1,2})[-\/](?<day>\d{1,2})[-\/](?<year>\d{4})$/;
function parseDate(dateStr) {
    const parts = usDateRex.exec(dateStr);
    if (parts) {
        let year  = +parts.groups.year;
        let month = +parts.groups.month - 1;
        let day   = +parts.groups.day;
        if (!isNaN(year) && !isNaN(month) && !isNaN(day)) {
            if (year < 50) {
                year += 2000;
            } else if (year < 100) {
                year += 1900;
            }
            return new Date(year, month, day);
        }
    }
    return null;
}
function test(str) {
    let result = parseDate(str);
    console.log(result ? result.toISOString() : "invalid format");
}

test("12/25/2019"); // Parses; shows date
test("12/25/19");   // Doesn't parse; shows "invalid format"
```

##### 命名版（加第二种格式）——改动极小

LISTING 15-6: Adding a second date format with named capture groups—named-capture-groups2.js（原文照录）

```js
const usDateRex =
    /^(?<month>\d{1,2})[-\/](?<day>\d{1,2})[-\/](?<year>\d{4})$/;
const yearFirstDateRex =
    /^(?<year>\d{4})[-\/](?<month>\d{1,2})[-\/](?<day>\d{1,2})$/;
function parseDate(dateStr) {
    const parts = yearFirstDateRex.exec(dateStr) || usDateRex.exec(dateStr);
    if (parts) {
        let year  = +parts.groups.year;
        let month = +parts.groups.month - 1;
        let day   = +parts.groups.day;
        if (!isNaN(year) && !isNaN(month) && !isNaN(day)) {
            if (year < 50) {
                year += 2000;
```

`<<<PAGE 442>>>`

```js
            } else if (year < 100) {
                year += 1900;
            }
            return new Date(year, month, day);
        }
    }
    return null;
}
function test(str) {
    let result = parseDate(str);
    console.log(result ? result.toISOString() : "invalid format");
}

test("12/25/2019"); // Parses; shows date
test("2019-12-25"); // Parses; shows date
test("12/25/19");   // Doesn't parse; shows "invalid format"
```

> [!tip] 对比结论
> 从 Listing 15-5 到 15-6，**只有两个表达式本身和 `parts` 的获取方式变了**，解析主体**一行未动**。简单太多。

#### 反向引用

命名组让反向引用**更清晰、更好维护**。

先用匿名组捕获前导引号、再用 `\1` 反向引用匹配成对引号：

```js
const rex = /(["']).+?\1/g;
const str = "testing 'a one', \"and'a two\", and'a three";
console.log(str.match(rex)); // ["'a one'", "\"and'a two\""]
```

命名反向引用的形式是 **`\k<name>`**：

```js
const rex = /(?<quote>["']).+?\k<quote>/g;
const str = "testing 'a one', \"and'a two\", and'a three";
console.log(str.match(rex)); // ["'a one'", "\"and'a two\""]
```

> [!question] `\k<name>` 以前不是有别的含义吗？
> 是的：它以前表示"**被多余转义的 `k`** 后面跟文本 `<name>`"。这种写法在野外**确实可能存在**（人们经常做不必要的转义）。
> 因此规范规定：**只有当表达式中存在命名捕获组时**，`\k<name>` 才被解释为命名反向引用，否则**回退到旧含义**。
> 这是安全的，因为 `(?<name>x)` 这个序列在命名捕获组加入之前是**语法错误**——所以任何含命名捕获组的表达式都必然是"带着命名捕获组这个意图"写的新表达式。

`<<<PAGE 443>>>`

> [!note] 也可以混用
> 命名捕获组本质就是"匿名捕获组 + 名字相关的额外能力"，所以你**也可以**用旧式的匿名形式（如 `\1`）引用一个命名组——尽管为了清晰，最好还是用命名反向引用。

#### 替换令牌

用正则做替换（通常是 `String.prototype.replace`）时，除了熟悉的 `$1`、`$2` 等，还可以用 **`$<name>`** 形式的命名令牌。

```js
const rex = /^(?<year>\d{2}|\d{4})[-\/](?<month>\d{1,2})[-\/](?<day>\d{1,2})$/;
const str = "2019-02-14".replace(rex, "$<day>/$<month>/$<year>");
console.log(str); // "14/02/2019"
```

（与反向引用、匹配结果一样，命名组也**可以**照旧用 `$1` 这类匿名形式。）

### LOOKBEHIND ASSERTIONS

ES2018 加入，**正向后行断言**与**负向后行断言**都有，与 JS 早已具备的**先行断言**配平。

| 形式 | 名称 | 含义 |
|---|---|---|
| `(?<=Y)` | positive lookbehind | 匹配 X，仅当 X **跟在 Y 之后**（不匹配 Y 本身） |
| `(?<!Y)` | negative lookbehind | 匹配 X，仅当 X **不跟在 Y 之后** |

> [!tip] 两个值得注意的点
> 1. 与某些其他语言不同，JS 的后行断言**不限于定长结构**——你可以在后行断言里使用 JS 正则的**全部能力**
> 2. **JS 的后行断言是从右往左测试的**，而不是正则通常的左往右处理
>
> 第 2 点会在后面几节反复出现。

本节所有示例（按顺序）都在下载包的 `lookbehind.js` 里。

#### 正向后行断言

`(?<=Y)`，`Y` 是要查找的东西。例如匹配英镑符号 `£` 后面的数字、但**不匹配**英镑符号本身：

```js
const str1 = "We sold 10 cases for £20 each, and 5 cases for £12.99 each";
const rex1 = /(?<=£)[\d.]+/g;
console.log(str1.match(rex1)); // ["20", "12.99"]
```

> [!note] 示例简化说明（原文自述）
> 这里用 `[\d.]+` 匹配数字**并不严谨**，只是为了保持示例简单。
> 注意 `10` 和 `5` **没**被匹配，因为前面没有英镑符号。

##### 匹配过程的心智模型

`<<<PAGE 444>>>`

概念上：引擎**先**为非断言部分（`[\d.]+`）找到匹配，**然后**应用后行断言——把断言里的各部分**逐个、从右往左**地对匹配位置**前面的文本**做测试。（实际实现很可能更高效，但这个模型有助于理解。）

更复杂的例子：

```js
const str2 = 'The codes are: 1E7 ("blue fidget"), 2G9 ("white flugel"),' +
             'and 17Y7 ("black diamond")';
const rex2 = /(?<=\d+[a-zA-Z]\d+ \(").+?(?="\))/g;
console.log(str2.match(rex2));
// => ["blue fidget", "white flugel", "black diamond"]
```

该表达式包含三部分：

| 部分 | 作用 |
|---|---|
| `(?<=\d+[a-zA-Z]\d+ \(")` | 正向后行断言：匹配编码格式（`1E7`、`2G9` 等）加一个左括号-引号组合 |
| `.+?` | 匹配描述文本 |
| `(?="\))` | **正向先行断言**：匹配闭合的引号-右括号组合 |

> [!info] 建议复习原书图表：第 444 页 - 图 15-1
> 图 15-1 演示后行断言 `(?<=\d+[a-zA-Z]\d+ \(")` 的**从右往左**逐段核对：先最近三个字符（空格、左括号、双引号）→ 再一段数字 → 再一个 a-z/A-Z 字符 → 再一段数字。**记住这个"倒着读"的顺序，后面三节的古怪结果都由它而来。**

#### 负向后行断言

`(?<!Y)`。想匹配前面例子里的 `10` 和 `5`（而不是英镑后的金额），第一反应大概是把 `(?<=£)` 改成 `(?<!£)`：

```js
const str3 = "We sold 10 cases for £20 each, and 5 cases for £12.99 each";
const rex3 = /(?<!£)[\d.]+/g;
console.log(str3.match(rex3)); // ["10", "0", "5", "2.99"]
```

> [!question] 咦？为什么多匹配了数字？
> 想想 `£20` 里的 `0` 为什么匹配上了：
> **`0` 前面紧挨着的不是 `£`**（它前面是 `2`）；`£12.99` 里的 `2.99` 同理（它前面是 `1`）。

修法：把数字和小数点也加进**负向**后行断言（原文自述：生产代码里还应更严谨）：

```js
const str4 = "We sold 10 cases for £20 each, and 5 cases for £12.99 each";
const rex4 = /(?<![£\d.])[\d.]+/g;
console.log(str4.match(rex4)); // ["10", "5"]
```

> [!abstract] 与正向后行断言一致
> 负向后行断言**同样**是逐段、从右往左处理的。

#### 后行断言中的贪婪是从右往左的

`<<<PAGE 445>>>`

在后行断言里使用**贪婪量词**时，贪婪方向是**从右往左**，而不是通常的左往右。这自然源于后行断言的从右往左处理。

用后行断言内的捕获组可以观察到：

```js
const behind = /(?<=(?<left>\w+)(?<right>\w+))\d$/;
const behindMatch = "ABCD1".match(behind);
console.log(behindMatch.groups.left);
// => "A"
console.log(behindMatch.groups.right);
// => "BCD"
```

> [!abstract] 结果解读
> "左边的" `\w+` 只拿到**一个**字符，而"右边的" `\w+` 拿走了**其余全部**——**贪婪是从右往左**的。

对照：后行断言**之外**（包括先行断言中），贪婪是左往右的：

```js
const ahead  = /\d(?=(?<left>\w+)(?<right>\w+))/;
const aheadMatch = "1ABCD".match(ahead);
console.log(aheadMatch.groups.left);
// => "ABC"
console.log(aheadMatch.groups.right);
// => "D"
```

> [!note] 这并非特例
> 它就是 JS 后行断言"从右往左"本性的一部分。

#### 捕获组的编号与引用

> [!abstract] 编号规则不变
> 尽管后行断言是**从右往左处理**的，其中捕获组的**编号仍然按它们在表达式中出现的先后（左往右）**分配——**为了保持编号简单**。编号看的是"在表达式里的位置"，不是"被处理的次序"。

把上例改成匿名组、按位置引用：

```js
const behindAgain = /(?<=(\w+)(\w+))\d$/;
const behindMatchAgain = "ABCD1".match(behindAgain);
console.log(behindMatchAgain[1]);
// => "A"
console.log(behindMatchAgain[2]);
// => "BCD"
```

贪婪是从右往左的，但组号**依然**按左往右分配。

`<<<PAGE 446>>>`

> [!warning] 但**求值**仍然是从右往左——用反向引用可以验证
> 后行断言**之外**，如果引用在组的**左边**，这个引用没有意义：
> ```js
> const rex = /\1\w+(["'])/; // Doesn't make sense
> ```
> 这不是语法错误，但 `\1` 匹配不到任何东西——因为用到它的时候那个捕获**还没被求值**。
>
> **完全同样的道理**，在后行断言里，引用放在捕获的**右边**就没有意义：
> ```js
> const referring1 = /(?<=(["'])\w+\1)X/;     // Doesn't make sense
> console.log(referring1.test("'testing'X"));
> // => false
> ```
> 因为处理是从右往左的，所以要把捕获放在**右边**、从**左边**引用它：
> ```js
> const referring2 = /(?<=\1\w+(["']))X/;
> console.log(referring2.test("'testing'X"));
> // => true
> ```
> 匿名组、命名组都一样：
> ```js
> const referring3 = /(?<=\k<quote>\w+(?<quote>["']))X/;
> console.log(referring3.test("'testing'X"));
> // => true
> ```

> [!tip] 怎么理解"backreference"里的 "back"
> 把 "back" 理解为"在**表达式的处理过程**中往回看"，而不是"在**表达式的定义**里往回看"。

### UNICODE FEATURES

第 10 章讲的 ES2015 及之后 Unicode 支持的改善，也延伸到了正则。**为保持向后兼容**，新特性必须由 **`u` 标志**启用。

> [!abstract] 为什么要 `u`
> 例如新语法赋予了 `\p`、`\P` 含义，而它们以前只是"对字母 `p`/`P` 的多余转义"。**直接改含义会破坏**任何写了多余转义的既有正则；但在**用新的 `u` 标志创建**的表达式里赋予新含义，就是安全的。

#### 码点转义（Code Point Escapes）

`<<<PAGE 447>>>`

旧的 Unicode 转义 `\uNNNN` 定义的是**单个 UTF-16 码元**——而一个码元可能只是**代理对的一半**（见第 10 章）。

要匹配"smiling face with smiling eyes" emoji（**U+1F60A**），得写两个基本 Unicode 转义，表示该 emoji 的两个 UTF-16 码元（`0xD83D` 和 `0xDE0A`）：

```js
const rex = /\uD83D\uDE0A/;
const str = "Testing: ";
console.log(rex.test(str)); // true
```

> [!warning] 语料说明（非原文问题）
> 本语料中该 emoji 字形已丢失，示例字符串实际应为 `"Testing: 😊"`。结论不变：`/\uD83D\uDE0A/` 能匹配它。

手工算出一个码位的 UTF-16 码元很麻烦。ES2015 起，带 **`u`** 标志的正则可以用**码点转义**：`\u` 后跟花括号 `{`、十六进制码点值、闭合花括号 `}`：

```js
const rex = /\u{1F60A}/u;
const str = "Testing: ";
console.log(rex.test(str)); // true
```

> [!tip] 还能用在字符类里
> 码点转义不只单独使用，还能放进**字符类**匹配一段码位范围。下面匹配整个 "Emoticons" Unicode 区（U+1F600–U+1F64F）：
> ```
> /[\u{1F600}-\u{1F64F}]/
> ```

#### Unicode 属性转义（Property Escapes）

Unicode 标准不只给字符编号，还提供了**海量**关于字符本身的信息。例如：字符 `í` 是拉丁文、字母性、非数字、非标点；字符 `¿` 是跨多种文字共用的标点……这些统称为 **Unicode 属性**。

ES2018 起，带 **`u`** 标志的正则可以用 Unicode 属性转义按属性匹配字符。**这很新——照例，先确认目标环境是否支持。**

> [!abstract] 两类属性
> - **binary（二元）属性**：非真即假
> - **enumerated（枚举）属性**：有一张可能取值列表

##### 二元属性

`\p{` 开头、`}` 结尾，中间是属性名：

```js
const rex1 = /\p{Alphabetic}/gu;
const s1 = "Hello, I'm James.";
console.log(s1.match(rex1));
// => ["H", "e", "l", "l", "o", "I", "m", "J", "a", "m", "e", "s"]
```

`<<<PAGE 448>>>`

否定形式用**大写 `P`**（与 `\d`/`\D` 的惯例一致）：

```js
const rex2 = /\P{Alphabetic}/gu;
const s2 = "Hello, I'm James.";
console.log(s2.match(rex2));
// => [",", " ", "\"", " ", "."]
```

> [!note] 可以用别名
> 例如 `Alpha` 代替 `Alphabetic`。可用的布尔属性名与别名列在规范的 "Binary Unicode property aliases and their canonical property names" 表中。
> 本节所有示例都在下载包的 `unicode-property-escapes.js` 里。

##### 三个可用的枚举属性

| 属性 | 别名 | 说明 |
|---|---|---|
| `General_Category` | `gc` | 最基础的总体分类：Letters、Punctuation、Symbols、Marks、Numbers、Separators、Other（各有子类别）。 UTS #18 |
| `Script` | `sc` | 给字符一个文字类别：Latin、Greek、Cyrillic……跨文字共用的为 `Common`；继承前一基字符的为 `Inherited`；无法归类的为 `Unknown`。 UTS #24 |
| `Script_Extensions` | `scx` | 给字符一组文字类别（而不只是 `Common`），更精确地指明字符出现在哪些文字中。取值名与 `Script` 相同。 UTS #24 |

```js
const rex3 = /\p{Script_Extensions=Greek}/gu;
const s3 = "The greek letters alpha (α), beta (β), and gamma (γ) are used...";
console.log(s3.match(rex3));
// => ["α", "β", "γ"]
```

`<<<PAGE 449>>>`

（也可以用别名：`/\p{scx=Greek}/gu`。）

##### General_Category 的简写

最常用的枚举属性是 `General_Category`，所以它有一种**简写**：可以**省略 `General_Category=`** 部分。

```js
const rex4a = /\p{General_Category=Punctuation}/gu;
const rex4b = /\p{Punctuation}/gu;
const s4 = "Hello, my name is Pranay. It means \"romance\" in Hindi.";
console.log(s4.match(rex4a));
// => [",", "'", ".", "\"", "\"", "."]
console.log(s4.match(rex4b));
// => [",", "'", ".", "\"", "\"", "."]
```

> [!question] 这不就是指定二元属性（如 `Alphabetic`）的写法吗？
> 是的。但由于**合法的 `General_Category` 取值/别名与二元属性名/别名之间没有重叠**，对正则解析器而言**没有歧义**。
> 不过对"恰好不知道这个别名"的未来读者来说可能不够清楚——**是否用简写属于风格取舍**。

> [!warning] 大小写敏感
> 属性名与属性值**区分大小写**：`Script` 合法，`script` 不合法。

##### JavaScript 的实现相当严格

如果你用过其他正则流派里的类似特性，请注意：**JS 的 Unicode 属性转义范围窄、规则严**（至少目前如此），规范**不支持**各种简写/变体形式，也**不允许**引擎自行扩展：

| 不支持的写法 | 说明 |
|---|---|
| 省略花括号 | 某些流派允许把 `\p{L}` 写成 `\pL` ⇒ **JS 不支持** |
| 用 `:` 代替 `=` | 某些流派允许 `\p{scx:Greek}` ⇒ **JS 必须是等号 `=`** |
| 加 "is" | 某些流派允许 `\p{Script=IsGreek}` ⇒ **JS 不允许** |
| 其他属性 | 除二元属性、`General_Category`、`Script`、`Script_Extensions` 之外（如 `Name`）⇒ **JS 目前不支持** |

> [!tip] 为什么要这么小、这么严
> 以**小范围、规则明确**的方式加入新特性，**引擎实现者更容易实现、使用者更容易用**。
> 后续提案若获得足够支持，**随时可以再加**。

> [!warning] 原文笔误
> 上一节列表中出现了 `Script _ Extensions`（`Script` 与 `Extensions` 之间多了一个空格）。正确写法是 `Script_Extensions`。

##### 实战示例：Unicode 感知的 `\w`

`<<<PAGE 450>>>`

众所周知 `\w` **以英语为中心**，被定义为 `[A-Za-z0-9_]`——它甚至匹配不到许多英语外来词里的字符（如 "résumé"、"naïve"），更别说其他语言的词了。

UTS #18 给出的 Unicode 感知版本：

```
[\p{Alphabetic}\p{Mark}\p{Decimal_Number}\p{Connector_Punctuation}\p{Join_Control}]
```

或用简写别名：

```
[\p{Alpha}\p{M}\p{digit}\p{Pc}\p{Join_C}]
```

LISTING 15-7: Unicode-aware version of `\w`—unicode-aware-word.js（原文照录）

```js
// From: https://github.com/tc39/proposal-regexp-unicode-property-escapes
// (Modified to use shorthand properties for page-formatting reasons)
const regex = /([\p{Alpha}\p{M}\p{digit}\p{Pc}\p{Join_C}]+)/gu;
const text = `
Amharic: 
Bengali: 
Georgian: 
  
  
  
  
  
Macedonian: Моето летачко возило е полно со јагули
Vietnamese: Tàu cánh ng m c a tôi đ y lươn
`;

let match;
while (match = regex.exec(text)) {
    const word = match[1];
    console.log(`Matched word with length ${ word.length }: ${ word }`);
}

// Result:
// Matched word with length 7: Amharic
// Matched word with length 2: 
// Matched word with length 6: 
// Matched word with length 3: 
// Matched word with length 5: 
// Matched word with length 5: 
// Matched word with length 7: Bengali
// Matched word with length 4: 
// Matched word with length 11: 
// Matched word with length 5: 
// Matched word with length 3: 
// Matched word with length 1: 
// Matched word with length 3: 
// Matched word with length 3: 
// Matched word with length 4: 
// Matched word with length 8: Georgian
// Matched word with length 4: 
// Matched word with length 7: 
// Matched word with length 7: 
```

`<<<PAGE 451>>>`

```js
// Matched word with length 7: 
// Matched word with length 6: 
// Matched word with length 12: 
// Matched word with length 10: Macedonian
// Matched word with length 5: Моето
// Matched word with length 7: летачко
// Matched word with length 6: возило
// Matched word with length 1: е
// Matched word with length 5: полно
// Matched word with length 2: со
// Matched word with length 6: јагули
// Matched word with length 10: Vietnamese
// Matched word with length 3: Tàu
// Matched word with length 4: cánh
// Matched word with length 4: ng m
// Matched word with length 3: c a
// Matched word with length 3: tôi
// Matched word with length 3: đ y
// Matched word with length 4: lươn
```

> [!warning] 语料说明（非原文问题）
> Listing 15-7 的 `text` 中 **Amharic、Bengali、Georgian 三行的非拉丁字符在本语料中已丢失**（原文应为阿姆哈拉文、孟加拉文、格鲁吉亚文示例词）；越南语一行也缺了若干带附加符号的字母，输出里的 `ng m`、`c a`、`đ y` 原文应分别为 **`ngầm`**、**`của`**、**`đầy`**。
> 因此上面"length"数字与被匹配词**无法逐一核对**。核心结论不受影响：**`\w` 只认 `[A-Za-z0-9_]`，Unicode 感知版能正确切分各种文字的词**。

### OLD HABITS TO NEW

以下旧习惯都可以换成新写法——**前提**是你的目标环境支持（或转译器能转；作者写作时 **Babel 对本章大部分特性已有插件**）。

#### 用粘滞标志（y）代替"切子串 + ^"

| | 做法 |
|---|---|
| **旧习惯** | 要在**指定位置**匹配时，在该位置**切开字符串**以便使用起始锚点 `^` |
| **新习惯** | 用 **`y`** 标志：**不切字符串、也不用 `^`** |

```js
const digits = /^\d+/;
// ...then somewhere you have `pos`...
let match = digits.exec(str.substring(pos));
if (match) {
    console.log(match[0]);
}
```

```js
const digits = /\d+/y;
// ...then somewhere you have `pos`...
digits.lastIndex = pos;
let match = digits.exec(str);
if (match) {
    console.log(match[0]);
}
```

#### 用 dotAll 标志（s）代替各种"匹配任意字符"的变通写法

`<<<PAGE 452>>>`

```js
const inParens = /\(([\s\S]+)\)/;
const str =
`This is a test (of
line breaks inside
parens)`;
const match = inParens.exec(str);
console.log(match ? match[1] : "no match");
// => "of\nline breaks inside\nparens"
```

```js
const inParens = /\((.+)\)/s;
const str =
`This is a test (of
line breaks inside
parens)`;
const match = inParens.exec(str);
console.log(match ? match[1] : "no match");
// => "of\nline breaks inside\nparens"
```

#### 用命名捕获组代替匿名捕获组

```js
// If you change this, be sure to change the destructuring assignment later!
const rexParseDate = /^(\d{2}|\d{4})-(\d{1,2})-(\d{1,2})$/;
const match = "2019-02-14".match(rexParseDate);
if (match) {
    // Depends on the regular expression's capture order!
    const [, year, month, day] = match;
    console.log(`day: ${day}, month: ${month}, year: ${year}`);
} else {
    console.log("no match");
}
// => "day: 14, month: 02, year: 2019"
```

```js
const rexParseDate = /^(?<year>\d{2}|\d{4})-(?<month>\d{1,2})-(?<day>\d{1,2})$/;
const match = "2019-02-14".match(rexParseDate);
if (match) {
    const {day, month, year} = match.groups;
    console.log(`day: ${day}, month: ${month}, year: ${year}`);
```

`<<<PAGE 453>>>`

```js
} else {
    console.log("no match");
}
// => "day: 14, month: 02, year: 2019"
```

> [!warning] 原文笔误
> 正文里把命名反向引用写成 `\k{captureName}`（**花括号**）。规范形式是 **`\k<captureName>`**（**尖括号**），与本章前面 `\k<quote>` 的写法一致。

#### 用后行断言代替各种变通写法

| | 做法 |
|---|---|
| **旧习惯** | 因为 JS 没有后行断言，用各种变通做法（多余的捕获组等） |
| **新习惯** | 直接用 JS **能力完整**的后行断言 |

#### 用码点转义代替正则里的代理对

```js
const rex = /(?:\uD83D[\uDE00-\uDE4F]|[\u2700-\u27BF])/;
```

> [!note] 旧写法为何复杂
> 需要**交替（alternation）**：Emoticons 区要用一个**代理对**处理，Dingbats 区要**单独一段范围**。

```js
const rex = /[\u{1F600}-\u{1F64F}\u{1F680}-\u{1F6FF}]/u;
```

> [!tip] 新写法的好处
> 现在它是**一个**字符类，里面放几段范围即可。

#### 用 Unicode 模式代替变通写法

| | 做法 |
|---|---|
| **旧习惯** | 为绕开"没有 Unicode 模式"，手写**庞大且难维护**的字符类去挑 Unicode 区间 |
| **新习惯** | 用 **Unicode 属性转义**（**先确认**目标环境或转译器支持） |

> [!question] 第 15 章自测
> 1. `flags` 属性按什么顺序返回标志？创建时写的顺序有影响吗？
> 2. 三个新标志各自的名称、版本、作用？各自的"检查属性"叫什么（`sticky`/`unicode`/`dotAll`）？
> 3. 粘滞标志出现之前，逐 token 解析是怎么做的？为什么 `y` 还**更高效**？
> 4. `.` 默认不匹配哪些字符？ES2018 之前的三种变通写法分别是什么？
> 5. 命名捕获组怎么写？`groups` 对象为什么**没有原型**？
> 6. 命名反向引用与命名替换令牌分别是什么形式？`\k<name>` 在没有命名组的表达式里是什么意思？为什么这样兼容是安全的？
> 7. 正/负向后行断言的形式？JS 的后行断言有什么**与其他语言不同**的能力？
> 8. 为什么 `(?<!£)[\d.]+` 会多匹配出 `0` 和 `2.99`？怎么修？
> 9. 后行断言里的**贪婪方向**是什么？用一个例子说明。
> 10. 后行断言里捕获组的**编号**是按什么顺序？**求值**又是按什么顺序？各用什么例子验证？
> 11. 在后行断言里，反向引用应该放在捕获组的**左边还是右边**？为什么？
> 12. 码点转义怎么写？必须配合哪个标志？它相比代理对写法好在哪？
> 13. 二元属性与枚举属性各是什么？三个可用的枚举属性及其别名？
> 14. `\p{Punctuation}` 这种简写省略了什么？为什么不会产生歧义？属性名大小写敏感吗？
> 15. JS 的 Unicode 属性转义**不支持**哪四类写法？这样设计的好处是什么？
> 16. `\w` 的定义是什么？Unicode 感知版由哪些属性构成（给出简写形式）？

## 16 Shared Memory

`<<<PAGE 455>>>`

> [!abstract] 本章地图
> - **跨线程共享内存**：`SharedArrayBuffer`（**ES2017**）
> - **`Atomics` 对象**：底层共享内存操作 + 基于共享内存事件的**线程挂起/恢复**
> - 临界区 / 锁 / 条件变量；生产者-消费者队列完整实现
> - 与 `postMessage` + **transferables** 方案的**实测对比**
>
> 覆盖 p455–p498（书内印刷页 417–460）

### WHAT'S IN THIS CHAPTER?

- Sharing memory across threads (`SharedArrayBuffer`)
- The `Atomics` object

### INTRODUCTION

浏览器上的 JavaScript 有**大约十年**时间**不是**单线程的了（感谢 web workers），但那时**无法跨线程共享内存**：

| 阶段 | 能力 | 代价 |
|---|---|---|
| 最初 | 线程间用 `postMessage` 互发消息 | 数据是**复制**的；数据量大或来回频繁时是问题 |
| 几年后（typed arrays，第 11 章；最初定义在 JS 之外，后加入 ES2015） | 很多情况下可以**转移**数据而不复制 | 发送线程**必须放弃**对数据的访问权 |
| **ES2017** | **`SharedArrayBuffer`**——一个线程里的 JS 代码可以与另一个线程**共享内存** | 见下文 "HERE THERE BE DRAGONS!" |

### HERE THERE BE DRAGONS!（Or: Do You Really Need Shared Memory?）

`<<<PAGE 456>>>`

> [!danger] 核心警告
> 跨线程共享内存会打开**一大堆数据同步问题**，而典型 JS 环境下的程序员**此前根本不必处理**它们：数据竞争（data races）、重排序的写（reordered stores）、被提升的读（hoisted reads）、CPU 线程缓存……
>
> 本章**只**能讲这些问题的**最基础部分**；要在真实世界使用共享内存，你必须**透彻理解**它们，或至少**熟知并严格遵守**规避它们的最佳实践与模式。否则你会花几小时甚至几天去追那些**微妙、且往往难以复现**的 bug——或者更糟：你没追到，然后收到来自用户现场、**几乎无法复现**的 bug 报告。
>
> **涉足共享内存不是可以轻率对待的事。**

##### 多数场景不需要：transferables

多数用例**不需要**共享内存，部分要归功于 **transferables**：可以在线程间**转移**（而非复制）的对象。各种对象都可转移（浏览器上包括某些图像类型、canvas），**包括 `ArrayBuffer`**。

```js
const MB = 1024 * 1024;
let array = new Uint8Array(20 * MB);
// ...fill in 20MB of data...
worker.postMessage({array}, [array.buffer]);
```

- 第一个参数：**要发送的数据**（该数组）
- 第二个参数：**要转移而非复制的 transferables 数组**

> [!abstract] 交接棒比喻
> worker 线程收到的是数组对象的一个**副本**，但它的数据是**被转移**的——因为该数组的 `ArrayBuffer` 被列进了 transferables 列表。
> 就像接力赛交棒：`postMessage` 之后，**发送线程的数组不再能访问该 buffer**——上例中的 `array` 实际上变成了**零长度数组**。

worker 收到后可以随意使用和操作数据，**不必担心**其他线程同时操作它；合适时再把它转移回原线程（或别的线程）。

> [!tip] 先问一句
> 这样来回转移**相当高效**，并且**避免了"真正共享底层 buffer"所带来的整整一类问题**。用共享内存之前，**非常值得**先问自己：**转移是否已经够用**？你可能会因此省下大量时间和麻烦。

### BROWSER SUPPORT

`<<<PAGE 457>>>`

**2018 年 1 月**，浏览器因 CPU 的 **Spectre 与 Meltdown** 漏洞**禁用了**共享内存。Chrome 于**同年 7 月**在启用了 site isolation 的平台上恢复了部分用例的支持；**2019 年末**出现了更通用的方案，**2020 年初**进入各浏览器。

现在又能共享内存了，但**只能在 secure contexts 之间**。

> [!abstract] 两个必要条件（"how" 的简短版）
> **A.** 通过 **https**（或类似）或 **localhost**（或类似）**安全地或本地地**提供文档与脚本
> **B.** 随它们发送**这两个 HTTP 头**：
> ```
> Cross-Origin-Opener-Policy: same-origin
> Cross-Origin-Embedder-Policy: require-corp
> ```
> （第一个头对用于 frame 的内容、以及脚本**不是必需的**，但带上也无妨。）

##### "why"：context 与 context group

- **context**：web 规范里的概念，指 window/tab/frame 或 worker 的**容器**。窗口内的导航会**复用**同一个 context（即便跨 origin），DOM 与 JS realm 会在导航时丢弃重建，但仍在**同一个** context 内
- **context group**：浏览器把相关的 context 归为一组。例如 window 与其 iframe 传统上在同一组（因为可以通过 `window.parent`、`window.frames` 交互）；window 与它打开的 popup 也同组

> [!question] 为什么这很重要？
> 因为**同一 context group 里的所有 context 通常使用同一个操作系统进程内的内存**。现代浏览器是多进程应用：一个总体协调进程 + 每个 context group 一个进程。这让浏览器更健壮——一个组的崩溃不影响其他组。**但同一组内的所有东西通常在同一进程里。**

**Spectre 与 Meltdown** 是**硬件漏洞**，利用现代 CPU 的**分支预测**，让代码可以**绕过进程内的一切访问检查**、读取当前进程的**全部内存**。它们不限于浏览器，但在浏览器里，**共享内存 + 高精度计时器**使得从 JS 代码利用这些漏洞成为可能：恶意代码可以读取进程内**任何**内存——包括另一个 window 或 web worker 的内存。

解决方案：**确保资源内容未被篡改**（要求安全或本地投递）+ **让资源能限制自己可被加载进哪些 context group**（通过上述 HTTP 头）。

| 头 | 作用 |
|---|---|
| `Cross-Origin-Opener-Policy` (COOP) | 让顶层窗口确保自己**只**与具有相同头值（通常 `same-origin`）的同源顶层窗口同处一个 context group。顶层导航时若新内容的 origin/头与旧的不匹配，浏览器会在**新的 context group** 里创建新 context |
| `Cross-Origin-Embedder-Policy` (COEP) | 让资源规定自己**只能**被同源窗口、或它通过 **CORP** 头/**CORS** 明确授权的窗口加载 ⇒ 资源**无法被嵌入它不信任的容器** |

> [!note] 延伸阅读（原文推荐）
> Artur Janc、Charlie Reis、Anne van Kesteren 的 "COOP and COEP explained"。

`<<<PAGE 458>>>`

### SHARED MEMORY BASICS

#### Critical Sections, Locks, and Condition Variables

> [!abstract] 临界区（critical section）
> 指线程上运行的一段代码，它需要**以相对于其他并发线程而言是原子的**方式访问（读和/或写）共享内存。
>
> 例如在临界区里，**两次读同一块内存必须总是得到相同的值**：
> ```js
> const v1 = shared[0];
> const v2 = shared[0];
> // In a critical section, `v1` and `v2` MUST contain the same value here
> ```
>
> 同理，在临界区里"读-改-写"**绝不允许**覆盖掉期间别的线程写入的值：
> ```js
> const v = shared[0] + 1;
> shared[0] = v; // MUST NOT overwrite a value written by another thread after
>                // the read above (in a critical section)
> ```

`<<<PAGE 459>>>`

**锁（lock）**：通过给持锁线程**独占**访问权来保护临界区——**同一时刻只有一个线程能拿到锁**，也只有它能访问共享内存。（锁有时也叫 **mutex**，即 "mutual-exclusion"。）

> [!warning] 原文笔误
> 原文 "which is **sort** for 'mutual-exclusion'" 应为 **short for**。

**条件变量（condition variable）**：让使用某个锁的线程**等待某个条件成立**，并在它成立时**互相通知**。

- 线程可以在条件上**等待**，也可以**通知**等待中的线程"条件已成立"
- 被通知后，线程可以尝试**获取**该条件变量所关联的锁，去做它需要做的事——**"条件刚刚成立过"**，并发编程里的时态就像时间旅行一样微妙

> [!abstract] 为什么锁与条件变量是两个概念
> 简单情况下一个锁只需一个条件变量（"锁可用"），二者甚至可以合并。但真实情况往往更复杂——**同一个锁 + 同一块共享内存需要多个条件变量**。
>
> 经典例子：用队列分发工作给线程。**生产者**放入工作，**消费者**取出并执行。队列就是共享内存。
> - "放入工作"是**临界区**（不能两个线程同时改队列内部状态，会互相踩踏）
> - "取出工作"同样
> - 队列容量有限（假设 100 条）⇒ 队列**满**时生产者要等
> - 队列**空**时消费者要等
>
> ⇒ **同一个锁**上挂着**两个不同的条件**：消费者等 "queue has work"，生产者等 "queue has room"。

> [!warning] 只用一个条件变量为什么低效（两条理由）
> 1. 只有一个条件时，生产者与消费者**都得等在它上面**——而它成立**未必意味着自己能干活**。例如 4 个 worker 在等工作，来了 1 份工作 ⇒ 4 个全被通知、抢锁，1 个抢到并取走，另外 3 个继续等；然后它释放锁又通知所有人，大家再抢一次——**可这次通知其实是给生产者的**（告知有空位了），消费者根本不该被唤醒
> 2. 只有一个条件时，条件成立**必须通知所有用锁的线程**；分成两个条件后，**每个条件成立只需通知一个线程**

#### Creating Shared Memory

创建带共享内存的数组：**先**创建 `SharedArrayBuffer`，**再**用它创建数组。由于 `SharedArrayBuffer` 的大小以**字节**计、而非条目数，通常要乘以数组构造器的 **`BYTES_PER_ELEMENT`**。

```js
const sharedBuf = new SharedArrayBuffer(5 * Uint16Array.BYTES_PER_ELEMENT);
const sharedArray = new Uint16Array(sharedBuf);
```

> [!note] 术语（原文脚注）
> 条目（entries）常被称为 elements，这就是属性叫 `BYTES_PER_ELEMENT` 的原因。本书用 **entries** 以免与 DOM elements 混淆。

与 web worker 共享：通过 `postMessage` 放进消息里。

```js
worker.postMessage(sharedArray);
```

通常更有用的是**带一个说明消息用途的指示**：

```js
worker.postMessage({type: "init", sharedArray});
```

worker 会在 message 事件的 **`data`** 属性上收到该对象。

##### 基本示例

`<<<PAGE 461>>>`

LISTING 16-1: Basic SharedArrayBuffer usage (main thread)—basic-SharedArrayBuffer-main.js（原文照录）

```js
const sharedBuf = new SharedArrayBuffer(5 * Uint16Array.BYTES_PER_ELEMENT);
const sharedArray = new Uint16Array(sharedBuf);
const worker = new Worker("./basic-SharedArrayBuffer-worker.js");
let counter = 0;
console.log("initial: " + formatArray(sharedArray));
worker.addEventListener("message", e => {
    if (e.data && e.data.type === "ping") {
        console.log("updated: " + formatArray(sharedArray));
        if (++counter < 10) {
            worker.postMessage({type: "pong"});
        } else {
            console.log("done");
        }
    }
});
worker.postMessage({type: "init", sharedArray});

function formatArray(array) {
    return Array.from(
        array,
        b => b.toString(16).toUpperCase().padStart(4, "0")
    ).join(" ");
}
```

LISTING 16-2: Basic SharedArrayBuffer usage (worker)—basic-SharedArrayBuffer-worker.js（原文照录）

```js
let shared;
let index;
const updateAndPing = () => {
    ++shared[index];
    index = (index + 1) % shared.length;
    this.postMessage({type: "ping"});
};
this.addEventListener("message", e => {
    if (e.data) {
        switch (e.data.type) {
            case "init":
                shared = e.data.sharedArray;
                index = 0;
                updateAndPing();
                break;
            case "pong":
                updateAndPing();
                break;
        }
    }
});
```

> [!info] 建议复习原书图表：第 462 页 - 图 16-1 / 图 16-2
> 图 16-1：主线程与 worker 线程同时指向**同一块 shared memory**，初值 `0000 0000 0000 0000 0000`。
> 图 16-2：worker 执行 `++shared[index]` 后，主线程 `formatArray(sharedArray)` 立刻看到 `0001 0000 0000 0000 0000`——**主线程看到的是 worker 在共享内存上的更新**。

##### 输出

`<<<PAGE 463>>>`

```
initial: 0000 0000 0000 0000 0000
updated: 0001 0000 0000 0000 0000
updated: 0001 0001 0000 0000 0000
updated: 0001 0001 0001 0000 0000
updated: 0001 0001 0001 0001 0000
updated: 0001 0001 0001 0001 0001
updated: 0002 0001 0001 0001 0001
updated: 0002 0002 0001 0001 0001
updated: 0002 0002 0002 0001 0001
updated: 0002 0002 0002 0002 0001
updated: 0002 0002 0002 0002 0002
done
```

> [!warning] 运行前提（原文强调）
> 必须从 **web server** 提供文件（不能直接从文件系统打开 `.html`）、必须**安全地或本地地**提供、且必须带上 "Browser Support" 一节的**那两个 HTTP 头**。也可以用书上托管的版本：
> `https://thenewtoys.dev/bookcode/live/16/basic-SharedArrayBuffer-example.html`

##### postMessage 是同步边（synchronization edge）

> [!question] 我们怎么知道更新已经可以被主线程读到了？如果更新还在线程专属缓存里（JS 虚拟机里，甚至是 CPU 的每线程缓存）呢？
> 对本例而言答案是：**`postMessage` 被定义为一条同步边**（即"跨之会发生同步"的边界）。
>
> - worker 用 `postMessage` 通知主线程"我做完了"
> - 主线程只在**收到该消息时**才去读结果
>
> ⇒ **保证**写在读之前完成，且**任何每线程缓存里的陈旧内容都已失效**，因此读到的必是新值。
> 本例还依赖另一点：**在主线程发 "ping" 之前 worker 不会再改数组**，所以主线程不必担心读到"写了一半"的值。
>
> `postMessage` **不是**唯一的同步边——后面还会见到 `Atomics.wait` 与 `Atomics.notify`。

##### 只使用 buffer 的一部分 + 内存对齐

```js
const sab = new SharedArrayBuffer(24);
const uint8array  = new Uint8Array(sab, 0, 12);
const uint32array = new Uint32Array(sab, 12, 3);
```

buffer 24 字节：`Uint8Array` 占前 12 字节（12 个 1 字节条目），`Uint32Array` 占后 12 字节（3 个 4 字节条目）。

> [!warning] 不能随便挪：对齐
> 若只需要 10 个 `Uint8Array` 条目，把 buffer 缩小 2 字节、让 `Uint32Array` 从索引 10 开始——**不行**：
> ```js
> const sab = new SharedArrayBuffer(22);
> const uint8array  = new Uint8Array(sab, 0, 10);
> const uint32array = new Uint32Array(sab, 10, 3);
> // => RangeError: start offset of Uint32Array should be a multiple of 4
> ```
>
> **内存对齐**：现代 CPU 能以**多字节块**读写内存；当块在内存中**对齐**（块地址能被块大小整除）时高效得多。读 16 位值时，从 `0x0000` 或 `0x0002` 读远比从 `0x0001` 高效。
>
> 因此 `SharedArrayBuffer` 实例**总是指向按 CPU 最大粒度对齐的块**（由 JS 引擎处理），且你**只能**在为该数组类型**对齐过的**偏移上创建多字节 typed array：
> - `Uint8Array`：任意偏移
> - `Uint16Array`：偏移 0、2、4……
> - `Uint32Array`：偏移 0、4、8……

> [!info] 建议复习原书图表：第 464 页 - 图 16-3
> 图 16-3 是一列按地址排列的字节（`0x0000`=0x08、`0x0001`=0x10、`0x0002`=0x27、`0x0003`=0x16……）——**对齐读 16 位值应从偶数地址开始**，直观说明上面的 RangeError。

#### MEMORY IS SHARED, NOT OBJECTS

`<<<PAGE 464>>>`

> [!abstract] 关键区分
> 共享内存时，**被共享的只是内存**。包装对象（`SharedArrayBuffer` 及使用它的 typed arrays）**并不共享**。
>
> 接收端会**新建** `Uint16Array` 与 `SharedArrayBuffer` 对象，并把它们**挂到发送端 `SharedArrayBuffer` 的底层内存块**上。

> [!info] 建议复习原书图表：第 464 页 - 图 16-4
> 图 16-4：主线程与 worker 线程各有**自己的** `Uint16Array` 与 `SharedArrayBuffer` 对象（各自独立的 `[[ArrayBufferData]]`），但两侧的 `buffer` 都指向**同一块 actual memory storage** `0000 0000 0000 0000 0000`。**共享的是内存，不是对象。**

##### 自证：给 buffer 与数组加自定义属性

`<<<PAGE 465>>>`

LISTING 16-3: Objects aren't shared (main)—objects-not-shared-main.js（原文照录）

```js
const sharedBuf = new SharedArrayBuffer(5 * Uint16Array.BYTES_PER_ELEMENT);
const sharedArray = new Uint16Array(sharedBuf);
sharedArray[0] = 42;
sharedBuf.foo = "foo";
sharedArray.bar = "bar";
const worker = new Worker("./objects-not-shared-worker.js");
console.log("(main) sharedArray[0] = " + sharedArray[0]);
console.log("(main) sharedArray.buffer.foo = " + sharedArray.buffer.foo);
console.log("(main) sharedArray.bar = " + sharedArray.bar);
worker.postMessage({type: "init", sharedArray});
```

LISTING 16-4: Objects aren't shared (worker)—objects-not-shared-worker.js（原文照录）

```js
this.addEventListener("message", e => {
    if (e.data && e.data.type === "init") {
        let {sharedArray} = e.data;
        console.log("(worker) sharedArray[0] = " + sharedArray[0]);
        console.log("(worker) sharedArray.buffer.foo = " + sharedArray.buffer.foo);
        console.log("(worker) sharedArray.bar = " + sharedArray.bar);
    }
});
```

```
(main) sharedArray[0] = 42
(main) sharedArray.buffer.foo = foo
(main) sharedArray.bar = bar
(worker) sharedArray[0] = 42
(worker) sharedArray.buffer.foo = undefined
(worker) sharedArray.bar = undefined
```

> [!abstract] 结论
> buffer 使用的**内存**是共享的（`[0]` 两边都是 42），但 **buffer 对象**与使用它的**数组对象**不是。

### RACE CONDITIONS, OUT-OF-ORDER STORES, STALE VALUES, TEARING, AND MORE

> [!danger] Again: Here There Be Dragons
> 我们只是**非常轻地**覆盖其中几只龙——关于"正确地跨线程处理共享内存"，**整本书**都写得完。

场景：`Uint8Array` 使用 `SharedArrayBuffer`，初值到位后共享给另一个线程，**双方不做任何同步/协调**。

```js
const sharedBuf = new SharedArrayBuffer(10);
const sharedArray = new Uint8Array(sharedBuf);
sharedArray[0] = 100;
sharedArray[1] = 200;
```

主线程写（先 0 后 1）：

```js
sharedArray[0] = 110;
sharedArray[1] = 220;
```

worker 线程**反序**读（先 1 后 0）：

```js
console.log(`1 is ${sharedArray[1]}`);
console.log(`0 is ${sharedArray[0]}`);
```

| 可能的输出 | 解释 |
|---|---|
| `1 is 220` / `0 is 110` | 正常：worker 在主线程更新**之后**读 |
| `1 is 200` / `0 is 100` | 可能：worker 在更新**之前**读；**也**可能是更新之后读却**仍看到旧值** |
| **`1 is 220` / `0 is 100`** | **最棘手的那个**——见下 |

> [!question] 怎么会看到 220（新）却随后看到 100（旧）？
> 主线程**先写 0 再写 1**，worker **先读 1 再读 0**！
>
> 答案是：**读和写都可能被 JS 编译器或 CPU 为了优化而重排序**。
> 在**单线程内**这种重排序**永远不可见**；但一旦**跨线程共享内存**，若不做正确同步，它就**变得可观测**。

`<<<PAGE 466>>>`

> [!note] 为什么"更新后仍读到旧值"
> 为了最大化性能，**操作系统、CPU 和/或 JS 引擎**可能为每个线程**短暂地**（有时不那么短暂）保留一小块内存的**缓存副本**。除非你采取动作确保内存同步，这种"写入了新值却读到旧值"的反直觉结果**就会发生**。

##### 撕裂（tearing）

`<<<PAGE 467>>>`

依平台架构不同，除了整值陈旧之类的问题，还可能发生**读撕裂（tear）**：**只读到一次进行中的写的一部分**。

- `Float32Array`（一个条目 = 4 字节）：可能读到**旧值的前 2 字节 + 新值的后 2 字节**
- `Float64Array`（8 字节）：可能读到旧值前 4 字节 + 新值后 4 字节
- 通过 `DataView` 读多字节值也会有此问题

> [!tip] 整数类型化数组**不会**撕裂
> `Int32Array` 等**整数** typed arrays **没有**这个问题——**规范要求这些操作是 tear-free 的**。
> 被问及此事时，提案作者之一 **Lars T. Hansen** 说：JS 引擎可能实现于其上的**所有相关硬件都提供了这个保证**，因此提案把它写进了规范。（若某引擎实现在不提供该保证的硬件上，它就得自己保证。）
> 这也呼应第 1 章的 **TC39** 流程价值。

> [!abstract] 解法
> 若你需要"一个线程写、另一个线程读"，就必须**确保某种形式的同步**。
> - 浏览器环境特有的一条：`postMessage`
> - **由 JavaScript 自身定义**的那条：**`Atomics` 对象**

### THE ATOMICS OBJECT

`Atomics` 提供**高层与底层**工具，以**一致、顺序化、同步**的方式处理共享内存：

- 它的方法**为操作强加顺序**
- 确保 **read-modify-write 操作不被打断**
- 提供**线程间信令**，并**保证一条同步边**（类似浏览器通过 `postMessage` 提供的那条）

##### "ATOMIC"?

`<<<PAGE 468>>>`

> [!note] 词源
> 得名于它支持**原子操作**：从外部看，操作**像是一步完成**的，没有机会让其他线程在操作进行中接触到其数据——**不可分割**。
> 物理学上早就知道原子并非不可分割，但 "atom" **最初**正是此意（源自希腊语 *atomos*，"未切割的、未雕琢的；不可分割的"），这也是 **John Dalton 约 1805 年**用它指称他认为是铁、氧等自然元素之不可分割组分的原因。

#### store / load

回到前面的 `sharedArray`（索引 0 = 100，索引 1 = 200）：

```js
sharedArray[0] = 110;
sharedArray[1] = 220;
```

要确保这些写**被其他线程看到**、且**按顺序**被看到，用 `Atomics.store`：

```js
Atomics.store(sharedArray, 0, 110);
Atomics.store(sharedArray, 1, 220);
```

worker 端用 `Atomics.load`：

```js
console.log(Atomics.load(sharedArray, 1));
console.log(Atomics.load(sharedArray, 0));
```

> [!abstract] 现在保证什么
> 若主线程在 worker 读之前完成写 ⇒ worker **保证**看到更新后的值，且**保证不会**先看到索引 1 的更新再看到索引 0 的更新——用 `Atomics` 方法可确保这些操作**不会被 JS 编译器或 CPU 重排序**。
>
> （不过若 worker **按另一顺序**读，时机凑巧时它仍可能看到"索引 0 的新值 + 索引 1 的旧值"——即它在主线程写 0 之后、写 1 之前读。）

#### add 与 read-modify-write（Table 16-1）

`<<<PAGE 468>>>`

假设多个 worker 都要周期性地递增共享内存里的一个计数器。** tempting 的错误写法**：

```js
// INCORRECT
const old = Atomics.load(sharedArray, index);
Atomics.store(sharedArray, index, old + 1);
```

> [!danger] 问题在"缝隙"
> load 与 store **之间有缝**。缝里另一个线程**可以**读写该条目——**即使用了 `Atomics`**，因为这发生在两次 `Atomics` 调用**之间**。

> [!info] 建议复习原书图表：第 469 页 - 图 16-5
> 图 16-5 展示两个线程的竞态：A 读到 40、B 也读到 40，A 存 41、B 也存 41 ⇒ **B 的递增被 A 覆盖**，计数器停在 **41 而应为 42**。这正是"load + store 之间有缝"的代价。

正解：`Atomics.add`。它**读条目值 → 加给定值 → 存回结果**，**全部作为一个原子操作**，并**返回条目的旧值**：

```js
oldValue = Atomics.add(sharedArray, index, 1);
```

> [!abstract] 为什么这样就够了
> 在 `add` 读到旧值之后、写入新值之前，**其他线程无法更新该条目**。上面 A/B 的竞态**不可能发生**。

TABLE 16-1：其余同型操作（原文照录——读值 → 按运算修改 → 存回 → 返回**旧值**）

| METHOD | OPERATION | ATOMIC VERSION OF: |
|---|---|---|
| `Atomics.add` | Addition | `array[index] = array[index] + newValue` |
| `Atomics.sub` | Subtraction | `array[index] = array[index] - newValue` |
| `Atomics.and` | Bitwise AND | `array[index] = array[index] & newValue` |
| `Atomics.or` | Bitwise OR | `array[index] = array[index] | newValue` |
| `Atomics.xor` | Bitwise XOR | `array[index] = array[index] ^ newValue` |

#### 底层 Atomics 特性

`<<<PAGE 470>>>`

##### exchange（原子交换）

`Atomics.exchange(array, index, value)`：读 `array[index]` 的值 → 存入给定值 → **返回先前的值**，全部原子完成。

##### compareExchange（原子比较并交换）

`Atomics.compareExchange(array, index, expectedValue, replacementValue)`：读旧值，**仅当**它与 `expectedValue` **匹配**时才替换为 `replacementValue`；**返回旧值**（无论是否匹配）。

实现锁的利器：

```js
if (Atomics.compareExchange(locksArray, DATA_LOCK_INDEX, 0, 1) === 0) {
    //                                                   ↑  ↑     ↑
    //                                                   |  |      |
    //                              Expect it to be 0 −−/   |      |
    //                                  If it is, write 1 −/       |
    // Check that the previous value was the expected value (0) −−/
    // Got the lock, do some work on the data the lock protects
    for (let i = 0; i < dataArray.length; ++i) {
        dataArray[i] *= 2;
    }
    // Release the lock
    Atomics.store(locksArray, DATA_LOCK_INDEX, 0);
}
```

> [!abstract] 要点
> - `locksArray` 里的一个条目充当 `dataArray` 的**看门人**：线程**只有**成功把 `DATA_LOCK_INDEX` 处从 `0` 原子地改成 `1`，才被允许访问/修改 `dataArray`
> - 干完活后**原子地**写回 `0` 释放锁
> - **重要**：这个锁**只有在你确保所有可能访问 `dataArray` 的代码都用同一个锁时**才有效。如此使用 `compareExchange` 可确保当前线程"拥有"该共享数组，且数组是**最新的**（没有待处理的变更还留在 CPU 每线程缓存里）

> [!question] 为什么要自己写锁，而不是在循环里用 `Atomics.load` 这类？
> **两条理由**：
> 1. **确保整个数组被原子地处理**——`Atomics.load` 之类只保证**它自己那一个操作**是原子的；数组其他部分仍可能被别的代码同时访问，甚至几乎同时对同一条目操作
> 2. **效率**——访问多个条目时，**整段操作锁一次**远比让 `Atomics` 在**每一次**单独操作上都做同步与加锁**高效得多**

`<<<PAGE 471>>>`

对照：只靠 `Atomics` 逐条目改写的版本——

```js
for (let i = 0; i < dataArray.length; ++i) {
    let v;
    do {
        v = Atomics.load(dataArray[i]);
    } while (v !== Atomics.compareExchange(dataArray, i, v, v * 2));
}
```

> [!warning] 原文笔误
> 上一行 `Atomics.load(dataArray[i])` 缺了索引参数，应为 **`Atomics.load(dataArray, i)`**。

三个差别：

| 方面 | 锁版本 | 逐条 `Atomics` 版本 |
|---|---|---|
| 原子范围 | **整个 `dataArray`** 作为一个整体 | 两个线程可**同时**操作数组的不同部分 |
| 复杂度 | 简单 | 每个条目都要 `do-while`（因为取值与存值之间条目可能被改） |
| 开销 | 一次加锁/解锁 | **每条目至少两次**底层加锁/解锁；`do-while` 真循环起来更多 |

> [!note] 并发未必是 bug
> 允许两个线程同时操作数组不同部分**可能是有用的**，取决于你的用例——但**除非你有意允许**这种并发访问，否则它很可能是**一个等着绊倒你的 bug**。

#### 用 Atomics 挂起与恢复线程

自 **ES2017** 起，一个线程可以**在一个 job 的中途被挂起**，之后再**恢复**继续处理该 job。多数环境**不允许挂起主线程**，但**允许挂起 worker 线程**。

##### Atomics.wait

```js
result = Atomics.wait(theArray, index, expectedValue, timeout);
```

```js
result = Atomics.wait(sharedArray, index, 42, 30000);
```

> [!abstract] 语义
> `Atomics.wait` 读 `sharedArray[index]`，**若等于 42 则挂起线程**。线程保持挂起，直到**有东西恢复它**或**超时**（上例 30000ms = 30 秒）。
> **省略 timeout** 时默认为 **`Number.Infinity`**——永远等待。

返回值（字符串）：

| 返回值 | 含义 |
|---|---|
| `"ok"` | 线程被挂起、随后**被恢复**（而非超时） |
| `"timed-out"` | 线程被挂起、因**超时**而恢复 |
| `"not-equal"` | **没有**被挂起，因为数组里的值**不等于**给定值 |

##### Atomics.notify

`<<<PAGE 472>>>`

```js
result = Atomics.notify(theArray, index, numberToResume);
```

```js
result = Atomics.notify(sharedArray, index, 1);
```

> [!abstract] 语义
> 传入的数字（上例 1）是**要恢复多少个等待线程**——即便有多个线程等在该条目上，也只恢复 1 个。
> 返回值是**实际被恢复的线程数**（没有等待者时为 `0`）。

> [!warning] 挂起期间不再处理任何 job
> 因为 JS 的 **run-to-completion** 语义：线程**必须先完成当前 job** 才能从队列取下一个；而它若**在 job 中途被挂起**，就做不到这一点。
> 这正是**多数环境不允许挂起主线程**的原因——它通常**必须持续处理 job**（浏览器里主线程就是 UI 线程，挂起它会让 UI 无响应）。
>
> 原文脚注补充：并非"通过本机制"不能挂起主线程——浏览器上 `alert`/`confirm`/`prompt` 这类老函数**会**挂起 UI 线程直到模态框被关掉，不过浏览器厂商正在慢慢削弱这种绝对阻塞（例如 Chrome 已不再在后台标签页里因 `alert` 阻塞）。

### SHARED MEMORY EXAMPLE

`<<<PAGE 472>>>`

本章综合示例：计算内存块的**哈希**（MD5、SHA-1 等）的**生产者/消费者队列**。

| 角色 | 职责 |
|---|---|
| 主线程 | 创建缓冲与队列、起线程、收哈希 |
| **1 个**生产者线程 | 填入待哈希的块并放入队列 |
| **4 个**消费者线程 | 从队列取块、算哈希、把结果 `postMessage` 给主线程 |

实际有**两个队列**：等待被哈希的块、以及可供装入新数据的块。用到的机制：**临界区 + 锁**、**条件变量**、`Atomics.wait` 挂起、`Atomics.notify` 恢复。

#### Lock 与 Condition 类（Listing 16-5）

`<<<PAGE 473>>>`

LISTING 16-5: Lock and Condition classes—lock-and-condition.js（原文照录，含原注释）

```js
// Lock and Condition are inspired by Lars T. Hansen's work in this github repo:
// https://github.com/lars-t-hansen/js-lock-and-condition
// The API of these is not the same as the ones there, but the inner workings are
// very similar. But if you find a bug, assume it's mine, not Hansen's.

/**
 * Utility function used by `Lock` and `Condition` to check arguments to their
 * constructors and certain methods that take the arguments this function takes.
 *
 * @param   {SharedArrayBuffer} sab         The buffer to check.
 * @param   {number}            byteOffset  The offset to validate.
 * @param   {number}            bytesNeeded The number of bytes needed at
 *                                          that offset.
 * @throws  {Error} If any of the requirements aren't met.
 */
function checkArguments(sab, byteOffset, bytesNeeded) {
    if (!(sab instanceof SharedArrayBuffer)) {
        throw new Error("`sab` must be a SharedArrayBuffer");
```

`<<<PAGE 473>>>`（续）

```js
    }
    // Offset must be an integer identifying a position within the buffer,
    // divisible by four because we use an Int32Array so we can use
    // `Atomics.compareExchange`. It needs to have at least the given number of
    //  bytes available at that position.
    if ((byteOffset|0) !== byteOffset
        || byteOffset % 4 !== 0
        || byteOffset < 0
        || byteOffset + bytesNeeded > sab.byteLength
       ) {
        throw new Error(
            `byteOffset` must be an integer divisible by 4 and identify a ` +
            `buffer location with ${bytesNeeded} of room`
        );
    }
}

// State values used by `Lock` and `Condition`; these MUST be the values 0, 1,
// and 2 as below or the implementation of `unlock` will fail (the names are
// just for reading clarity):
const UNLOCKED = 0;     // The lock is unlocked, available to be acquired.
const LOCKED = 1;       // The lock is locked, and no threads are waiting.
const CONTENDED = 2;    // The lock is locked, and there may be at least one
                        // thread waiting to be notified that the lock was
                        // released.
```

> [!warning] 语料/原文排版问题
> 上面 `checkArguments` 里的模板字符串在书中被写作 `` ```byteOffset`` must be... ``（反引号成对错位），本语料保留了这一错排。按语意应为：
> ```js
> throw new Error(
>     `\`byteOffset\` must be an integer divisible by 4 and identify a ` +
>     `buffer location with ${bytesNeeded} of room`
> );
> ```
> 后文 `LockingInt32Queue` 构造函数中的同类代码即为这种正确形式。

```js
/**
 * Class implementing a lock using a given region of a `SharedArrayBuffer`.
 *
 * You create a new lock within a SAB by using `new Lock` to initialize the SAB
 * and get a `Lock` instance for accessing it. To use an existing `Lock` in a
 * SAB, you must use `Lock.deserialize` to deserialize the object created by
 * `serialize`, **NOT** `new Lock`.
 */
export class Lock {
    // Implementation Notes:
    //
    // Lock state is a single 32-bit entry in a SharedArrayBuffer (via
    // Int32Array). That entry must be initialized to a known state before it
    // can be used for locking (`Lock.initialize`). Once initialized, the entry
    // may have the value `UNLOCKED`, `LOCKED`, or `CONTENDED`.
    //
    // This class makes no attempt to ensure that the code unlocking a lock
    // is the code that acquired the lock in the first place. This is for
    // simplicity and performance.

    constructor(sab, byteOffset) {
        checkArguments(sab, byteOffset, Lock.BYTES_NEEDED);
        this.sharedState = new Int32Array(sab);
        this.index = byteOffset / 4; // byte offset => Int32Array index
        Atomics.store(this.sharedState, this.index, UNLOCKED);
    }

    /**
     * Gets the `SharedArrayBuffer` this `Lock` instance uses.
     */
    get buffer() {
        return this.sharedState.buffer;
    }

    /**
     * Gets the lock. Waits forever until it succeeds. Cannot be used by the main
     * thread of many environments (including browsers), because the thread may
     * need to enter a wait state, and the main thread isn't allowed to do that in
     * many environments.
     */
    lock() {
        const {sharedState, index} = this;
        // Try to get the lock by replacing an existing `UNLOCKED` value with
        // `LOCKED`. `compareExchange` returns the value that was at the given
        // index before the exchange was made, whether the exchange was made
        // or not.
        let c = Atomics.compareExchange(
                    sharedState,
                    index,
                    UNLOCKED,   // If the entry contains `UNLOCKED`,
                    LOCKED      // replace it with `LOCKED`.
                );
        // If `c` is `UNLOCKED`, this thread got the lock. If not, loop until
        // it does.
        while (c !== UNLOCKED) {
            // Wait if `c` is already `CONTENDED` or if this thread's attempt
            // to replace `LOCKED` with `CONTENDED` didn't find that it has
            // been replaced with `UNLOCKED` in the meantime.
            const wait =
                c === CONTENDED
                ||
                Atomics.compareExchange(
                    sharedState,
                    index,
                    LOCKED,     // If the entry contains `LOCKED`,
                    CONTENDED   // replace it with `CONTENDED`.
                ) !== UNLOCKED;
            if (wait) {
                // Only enter a wait state if the value as of when this thread
                // starts waiting is `CONTENDED`.
                Atomics.wait(sharedState, index, CONTENDED);
            }
```

`<<<PAGE 475>>>`

```js
            // The thread gets here in one of three ways:
            // 1. It waited and got notified, or
            // 2. It tried to replace `LOCKED` with `CONTENDED` and found that
            // `UNLOCKED` was there now.
            // 3. It tried to wait, but the value that was there when it would
            // have started waiting wasn't `CONTENDED`.
            // Try to replace `UNLOCKED` with `CONTENDED`.
            c = Atomics.compareExchange(sharedState, index, UNLOCKED, CONTENDED);
        }
    }

    /**
     * Releases the lock.
     */
    unlock() {
        const {sharedState, index} = this;
        // Subtract one from the current value in the state and get the old value
        // that was there. This converts `LOCKED` to `UNLOCKED`, or converts
        // `CONTENDED` to `LOCKED` (or if erroneously called when the lock is not
        // locked) converts `UNLOCKED` to `-1`.
        const value = Atomics.sub(sharedState, index, 1);
        // If the old value was `LOCKED`, we're done; it's `UNLOCKED` now.
        if (value !== LOCKED) {
            // The old value wasn't `LOCKED`. Normally this means it was
            // `CONTENDED` and one or more threads may be waiting for the lock to
            // be released. Do so, and notify up to one thread.
            Atomics.store(sharedState, index, UNLOCKED);
            Atomics.notify(sharedState, index, 1);
            // max number of threads to notify ^
        }
    }

    /**
     * Serializes this `Lock` object into an object that can be used with
     * `postMessage`.
     * 
     * @returns The object to use with `postMessage`.
     */
    serialize() {
        return {
            isLockObject: true,
            sharedState: this.sharedState,
            index: this.index
        };
    }
```

`<<<PAGE 476>>>`

```js
    static deserialize(obj) {
        if (!obj || !obj.isLockObject ||
            !(obj.sharedState instanceof Int32Array) ||
            typeof obj.index !== "number"
            ) {
            throw new Error("`obj` is not a serialized `Lock` object");
        }
        const lock = Object.create(Lock.prototype);
        lock.sharedState = obj.sharedState;
        lock.index = obj.index;
        return lock;
    }
}
Lock.BYTES_NEEDED = Int32Array.BYTES_PER_ELEMENT; // Lock uses just one entry
```

```js
export class Condition {
    constructor(lock, byteOffset, noInit = false) {
        if (!(lock instanceof Lock)) {
            throw new Error("`lock` must be a `Lock` instance");
        }
        const sab = lock.buffer;
        checkArguments(sab, byteOffset, Condition.BYTES_NEEDED);
        this.sharedState = new Int32Array(sab);
        this.index = byteOffset / 4; // byte offset => Int32Array index
        this.lock = lock;
        Atomics.store(this.sharedState, this.index, 0);
    }

    /**
     * Unlocks this `Condition`'s `Lock` and waits to be notified of the condition.
     * The calling code must have the lock.
     */
```

`<<<PAGE 477>>>`

```js
    wait() {
        const {sharedState, index, lock} = this;
        const sequence = Atomics.load(sharedState, index);
        lock.unlock();
        Atomics.wait(sharedState, index, sequence);
        lock.lock();
    }

    /**
     * Notify one waiting thread. Typically code does this when the condition has
     * become "true" (whatever meaning that has for a particular condition).
     * The calling code must have the lock.
     */
    notifyOne() {
        const {sharedState, index} = this;
        Atomics.add(sharedState, index, 1);     // Move the sequence on by one
        Atomics.notify(sharedState, index, 1);  // 1 = notify one thread
    }

    /**
     * Notify all waiting threads. Typically code does this when the condition has
     * become "true" (whatever meaning that has for a particular condition).
     * The calling code must have the lock.
     */
    notifyAll() {
        const {sharedState, index} = this;
        Atomics.add(sharedState, index, 1);     // Move the sequence on by one
        Atomics.notify(sharedState, index);     // No 3rd arg = notify all threads
    }

    serialize() {
        return {
            isConditionObject: true,
            sharedState: this.sharedState,
            index: this.index,
            lock: this.lock.serialize()
        };
    }

    static deserialize(obj) {
        if (!obj || !obj.isConditionObject ||
            !(obj.sharedState instanceof Int32Array) ||
            typeof obj.index !== "number"
            ) {
            throw new Error("`obj` is not a serialized `Condition` object");
        }
        const condition = Object.create(Condition.prototype);
        condition.sharedState = obj.sharedState;
        condition.index = obj.index;
        condition.lock = Lock.deserialize(obj.lock);
        return condition;
    }
}
Condition.BYTES_NEEDED = Int32Array.BYTES_PER_ELEMENT;
```

> [!warning] 原文不一致
> `Condition` 构造函数有第三个形参 `noInit = false`，但**函数体内从未使用**；`Condition` 也**没有**注释里提到的 `Condition.initialize` 静态方法（注释见于 `Condition` 类的 JSDoc 与 `Lock` 的实现注释）。应理解为原文遗留的设计痕迹。

##### Lock 的用法

`<<<PAGE 478>>>`

```js
const lock = new Lock(sab, offset);
```

- 构造函数把锁的初始状态写进 `SharedArrayBuffer`，并返回可用的 `Lock` 实例
- 因为锁用 `Int32Array`，**偏移必须能被 4 整除**以保证条目对齐（否则 `RangeError`，见前面"内存对齐"）
- `Lock.BYTES_NEEDED` 告诉你它需要多少字节（便于在同一个 buffer 里放其他东西，或把 buffer 做得刚好够用）

跨线程共享：`serialize()` 得到一个可用 `postMessage` 发送的**普通对象**：

```js
worker.postMessage({type: "init", lock: lock.serialize()});
```

接收线程用 `Lock.deserialize`：

```js
const lock = Lock.deserialize(message.lock);
```

> [!abstract] 两侧的 `Lock` 实例**共享同一份底层数据**（在 `SharedArrayBuffer` 里）。

获取锁（取得所有权，阻止其他线程拿到）：

```js
lock.lock();
```

- **无限期等待**直到拿到锁（更复杂的 `Lock` 类可以提供超时机制）
- 由于它通过 `Atomics.wait` 让当前线程等待，**多数环境里不能在主线程调用**——必须用 worker 线程

释放锁：

```js
lock.unlock();
```

##### Condition 的用法

`<<<PAGE 479>>>`

```js
const myCondition = new Condition(lock, conditionOffset);
```

> [!abstract] 为什么要传 `Lock` 实例
> 因为该条件**必须使用**其他条件或代码在访问同一块共享内存时所用的**同一个锁**。
> 例如本例的队列：一个锁管住"放入/取出"这类基本队列操作，**也**管住这些操作所用的"queue has room"、"queue has work"两个条件。

调用条件的 `wait` 让线程等待——**调用时线程必须持有该条件所用的锁**。看似奇怪，但看到条件如何被使用就明白了：

```js
put(value) {
    this.lock.lock();
    try {
        while (/*...the queue is full...*/) {
            this.hasRoomCondition.wait();
        }
        // ...put the value in the queue...
    } finally {
        this.lock.unlock();
    }
}
```

> [!question] 为什么是 `while` 而不是 `if`？
> 因为**不可避免地存在一瞬间**：条件已成立，但等待中的线程**还没拿到锁**。所以线程一旦拿到锁，**不能假定条件仍然成立**——**另一个线程可能已经抢先一步**！
> 这就是等待代码必须放在 `while` 循环里的原因。
>
> （再次注意：`this.lock` 必须与 `this.hasRoomCondition` 用的是**同一个**保护整个队列的锁。）

条件如何变为成立？以 "queue has room" 为例：另一个线程必须执行一个**从队列取出条目**的操作，然后通知等待者"有空位了"——这在队列的 `take` 里：

```js
take() {
    this.lock.lock();
    try {
        // ...ensure the queue isn't empty...
        const value = /* ...take the next value from the queue, making room... */;
        this.hasRoomCondition.notifyOne();
        return value;
    } finally {
        this.lock.unlock();
    }
}
```

> [!tip] 第二个条件
> 上面两段略去了队列的第二个条件 "queue has work"，它也由 `put`/`take` 管理，只是**方向相反**（`take` 等待、`put` 通知）。

#### LockingInt32Queue（Listing 16-6）

`<<<PAGE 480>>>`

LISTING 16-6: LockingInt32Queue implementation—locking-int32-queue.js（原文照录，节选关键部分）

```js
// Ring buffer implementation drawn in part from
// https://www.snellman.net/blog/archive/2016-12-13-ring-buffers/
// Note that it relies on Uint32 wrap-around from 2**32-1 to 0
// on increment.

import {Lock, Condition} from "./lock-and-condition.js";

// Indexes of the head and tail indexes in the `indexes` array of
// `LockingInt32Queue`.
const HEAD = 0;
const TAIL = 1;

function validateCapacity(capacity) {
    const capLog2 = Math.log2(capacity);
    if (capLog2 !== (capLog2|0)) {
        throw new Error(
            "`capacity` must be a power of 2 (2, 4, 8, 16, 32, 64, etc.)"
        );
    }
}

function toUint32(n) {
    // The unsigned right-shift operator converts its operands to Uint32 values,
    // so shifting `n` by 0 places converts it to Uint32 (and then back to number)
    return n >>> 0;
}
```

`<<<PAGE 481>>>`

> [!note] 原文注释提到的未来特性
> 源码注释写着 "These will be useful **private methods** when private methods are further along."（指私有方法提案推进后可将这些工具函数改为私有方法，见第 18 章 **私有字段** / 私有方法。）
> 该注释上方小标题原文写作 "Utility functions for **LockingInt32 Queue**"（多了一个空格）。

```js
function size(queue) {
    // Conversion to Uint32 (briefly) handles the necessary wrap-around so that
    // when the head index is (for instance) 1 and the tail index is (for
    // instance) 4294967295, the result is 2 (there's an entry at index
    // 4294967295 % capacity and also one at index 0), not -4294967294.
    return toUint32(queue.indexes[HEAD] - queue.indexes[TAIL]);
}
function full(queue) {
    return size(queue) === queue.data.length;
}
function empty(queue) {
    return queue.indexes[HEAD] === queue.indexes[TAIL];
}
function checkValue(v) {
    if (typeof v !== "number" || (v|0) !== v) {
        throw new Error(
            "Queue values must be integers between -(2**32) and 2**32-1, inclusive"
        );
    }
}
function internalPut(queue, value) {
    queue.data[queue.indexes[HEAD] % queue.data.length] = value;
    ++queue.indexes[HEAD];
}
```

`<<<PAGE 482>>>`

```js
export class LockingInt32Queue {
    static getBytesNeeded(capacity) {
        validateCapacity(capacity);
        const bytesNeeded = Lock.BYTES_NEEDED +
                            (Condition.BYTES_NEEDED * 2) +
                            (Uint32Array.BYTES_PER_ELEMENT * 2) +
                            (Int32Array.BYTES_PER_ELEMENT * capacity);
        return bytesNeeded;
    }

    constructor(capacity, sab = null, byteOffset = 0, initialEntries = null) {
        const bytesNeeded = LockingInt32Queue.getBytesNeeded(capacity);
        if (sab === null) {
            if (byteOffset !== 0) {
                throw new Error(
                    "`byteOffset` must be omitted or 0 when `sab` is " +
                    "omitted or `null`"
                );
            }
            sab = new SharedArrayBuffer(byteOffset + bytesNeeded);
        }
        if ((byteOffset|0) !== byteOffset
            || byteOffset % 4 !== 0
            || byteOffset < 0
            || byteOffset + bytesNeeded > sab.byteLength
        ) {
            throw new Error(
                `\`byteOffset\` must be an integer divisible by 4 and ` +
                `identify a buffer location with ${bytesNeeded} of room`
            );
        }

        // Create the lock and conditions
        this.byteOffset = byteOffset;
        let n = byteOffset;
        this.lock = new Lock(sab, n);
        n += Lock.BYTES_NEEDED;
        this.hasWorkCondition = new Condition(this.lock, n);
        n += Condition.BYTES_NEEDED;
        this.hasRoomCondition = new Condition(this.lock, n);
        n += Condition.BYTES_NEEDED;
        // Create the indexes and data arrays
        this.indexes = new Uint32Array(sab, n, 2);
        Atomics.store(this.indexes, HEAD, 0);
        Atomics.store(this.indexes, TAIL, 0);
        n += Uint32Array.BYTES_PER_ELEMENT * 2;
        this.data = new Int32Array(sab, n, capacity);
        if (initialEntries) {
            if (initialEntries.length > capacity) {
                throw new Error(
                    `\`initialEntries\` has ${initialEntries.length} entries, ` +
                    `queue only supports ${capacity} entries`
                );
            }
            for (const value of initialEntries) {
                checkValue(value);
                internalPut(this, value);
            }
        }
    }

    get capacity() {
        return this.data.length;
    }
```

`<<<PAGE 484>>>`

```js
    put(value) {
        checkValue(value);
        this.lock.lock();
        try {
            // If the queue is full, wait for the "queue has room" condition to
            // become true. Since waiting releases and reacquires the lock, after
            // waiting check again whether the queue is full in case another thread
            // snuck in and used up the space that became available before this
            // thread could use it.
            while (full(this)) {
                this.hasRoomCondition.wait();
            }
            internalPut(this, value);
            const rv = size(this);
            // Notify one thread waiting in `take`, if any, that the queue has work
            // available now
            this.hasWorkCondition.notifyOne();
            return rv;
        } finally {
            this.lock.unlock();
        }
    }
```

`<<<PAGE 485>>>`

```js
    take() {
        this.lock.lock();
        try {
            // If the queue is empty, wait for the "queue has work" condition to
            // become true. Since waiting releases and reacquires the lock, after
            // waiting check again whether the queue is empty in case another
            // thread snuck in and took the work that was just added before this
            // thread could use it.
            while (empty(this)) {
                this.hasWorkCondition.wait();
            }
            const value = this.data[this.indexes[TAIL] % this.data.length];
            ++this.indexes[TAIL];
            // Notify one thread waiting in `put`, if any, that there's room for
            // a new entry in the queue now
            this.hasRoomCondition.notifyOne();
            return value;
        } finally {
            this.lock.unlock();
        }
    }

    serialize() {
        return {
            isLockingInt32Queue: true,
            lock: this.lock.serialize(),
            hasWorkCondition: this.hasWorkCondition.serialize(),
            hasRoomCondition: this.hasRoomCondition.serialize(),
            indexes: this.indexes,
            data: this.data,
            name: this.name
        };
    }

    static deserialize(obj) {
        if (!obj || !obj.isLockingInt32Queue ||
            !(obj.indexes instanceof Uint32Array) ||
            !(obj.data instanceof Int32Array)
            ) {
            throw new Error(
               "`obj` is not a serialized `LockingInt32Queue` object"
            );
        }
        const q = Object.create(LockingInt32Queue.prototype);
        q.lock = Lock.deserialize(obj.lock);
        q.hasWorkCondition = Condition.deserialize(obj.hasWorkCondition);
        q.hasRoomCondition = Condition.deserialize(obj.hasRoomCondition);
        q.indexes = obj.indexes;
        q.data = obj.data;
        q.name = obj.name;
        return q;
    }
}
```

> [!warning] 原文不一致
> `serialize()` 里返回了 `name: this.name`，但 `LockingInt32Queue` 的构造函数**从不设置** `this.name`（只有 `deserialize` 会从传来的对象里读回它）。

> [!abstract] 设计小结
> - 共享内存里的**环形缓冲（ring buffer）**队列，用**一个 `Lock` + 两个 `Condition`**（`hasWorkCondition`、`hasRoomCondition`）
> - 创建与共享沿用 `Lock`/`Condition` 的模式：`constructor` 创建、`serialize`/`deserialize` 共享
> - `LockingInt32Queue.getBytesNeeded(capacity)` 告知所需字节数（随容量变化）
> - 由于队列**可能由主线程创建**（主线程**不能等待**）且主线程可能需要**预填**一些值，构造函数可选接受 `initialEntries`

#### 主线程（Listing 16-7）

`<<<PAGE 487>>>`

LISTING 16-7: Example main module—example-main.js（原文照录，节选）

```js
// This example uses one producer worker and multiple consumer workers to calculate
// hashes of data buffers. The work is managed using two queues. The queues and the
// data buffers are all contained in a single `SharedArrayBuffer`. The producer
// gets an available buffer ID from the `availableBuffersQueue`, fills that buffer
// with random data, and then adds the buffer's ID to the `pendingBuffersQueue` to
// be processed by consumers. When a consumer takes a buffer ID from the pending
// queue, it calculates the hash, then puts the buffer ID back into the available
// queue and posts the hash to the main thread.

import {log, setLogging} from "./example-misc.js";
import {LockingInt32Queue} from "./locking-int32-queue.js";
const fullspeed = location.search.includes("fullspeed");
setLogging(!fullspeed);

// The capacity of the queues
const capacity = 8;

// The size of each data buffer
const dataBufferLength = 4096;

// The number of buffers, must be at least as many as queue capacity
const dataBufferCount = capacity;

// The size of the SAB we'll need; note that since the data buffers are byte
// arrays, there's no need to multiply by Uint8Array.BYTES_PER_ELEMENT.
const bufferSize = (LockingInt32Queue.getBytesNeeded(capacity) * 2) +
                    (dataBufferLength * dataBufferCount);

// The number of consumers we'll create
const consumerCount = 4;

// The number of hashes received from consumers
let hashesReceived = 0;

// Create the SAB, the data buffers, and the queues. Again, since the data buffers
// are byte arrays this code doesn't need to use `Uint8Array.BYTES_PER_ELEMENT`.
let byteOffset = 0;
const sab = new SharedArrayBuffer(bufferSize);
const buffers = [];
for (let n = 0; n < dataBufferCount; ++n) {
    buffers[n] = new Uint8Array(sab, byteOffset, dataBufferLength);
    byteOffset += dataBufferLength;
}
const availableBuffersQueue = new LockingInt32Queue(
    capacity, sab, byteOffset, [...buffers.keys()]
    //                         ^-- Initially, all the buffers are available
);
byteOffset += LockingInt32Queue.getBytesNeeded(capacity);
const pendingBuffersQueue = new LockingInt32Queue(
```

`<<<PAGE 488>>>`

```js
    capacity, sab, byteOffset // Initially empty
);

// Handle a message posted from a consumer.
function handleConsumerMessage({data}) {
    const type = data && data.type;
    if (type === "hash") {
        const {consumerId, bufferId, hash} = data;
        ++hashesReceived;
        log(
            "main",
            `Hash for buffer ${bufferId} from consumer${consumerId}: ${hash}, ` +
            `${hashesReceived} total hashes received`
        );
    }
}

// Create the producer and the consumers, get them started
const initMessage = {
    type: "init",
    availableBuffersQueue: availableBuffersQueue.serialize(),
    pendingBuffersQueue: pendingBuffersQueue.serialize(),
    buffers,
    fullspeed
};
const producer = new Worker("./example-producer.js", {type: "module"});
producer.postMessage({...initMessage, consumerCount});
const consumers = [];
for (let n = 0; n < consumerCount; ++n) {
    const consumer = consumers[n] =
        new Worker("./example-consumer.js", {type: "module"});
    consumer.postMessage({...initMessage, consumerId: n});
    consumer.addEventListener("message", handleConsumerMessage);
}

// Tell the producer to stop producing new work after one second
setTimeout(() => {
    producer.postMessage({type: "stop"});
    setLogging(true);
    const spinner = document.querySelector(".spinner-border");
    spinner.classList.remove("spinning");
    spinner.role = "presentation";
    document.getElementById("message").textContent = "Done";
}, 1000);
// Show the main thread isn't blocked
let ticks = 0;
(function tick() {
    const ticker = document.getElementById("ticker");
    if (ticker) {
        ticker.textContent = ++ticks;
        setTimeout(tick, 10);
    }
})();
```

> [!warning] 原文可疑之处
> `spinner.role = "presentation";` 直接给 DOM 元素赋 `role` 属性在多数浏览器里**不会**产生对应的 ARIA 角色（通常应写 `spinner.setAttribute("role", "presentation")`）。原文如此。

> [!abstract] 主线程做了什么
> 1. 建 **8 个**数据缓冲 + **2 个**容量为 8 的队列（`availableBuffersQueue` 装"待填充"的缓冲 ID，`pendingBuffersQueue` 装"待哈希"的）
> 2. 起 **1 个**生产者 + **4 个**消费者 worker（`{type: "module"}`），把缓冲与**序列化后的队列**及其他初始化信息发给它们
> 3. 给消费者加 message 监听以接收算出的哈希
> 4. **一秒后**通知生产者停止生产，并让它转告消费者也停止
>
> 末尾的 `tick()` 每 10ms 更新一次计数器——**用来证明主线程没被阻塞**。

#### 杂项模块（Listing 16-8）

`<<<PAGE 489>>>`

LISTING 16-8: Example miscellaneous module—example-misc.js（原文照录）

```js
let logging = true;
export function log(id, message) {
    if (logging) {
        console.log(String(id).padEnd(10, " "), message);
    }
}
export function setLogging(flag) {
    logging = flag;
}
```

#### 生产者（Listing 16-9）

流程：从 `availableBuffersQueue` 取一个可用缓冲 ID（消费者落后时**可能等待**）→ 用随机数据填满 → 把它的 ID 放进 `pendingBuffersQueue`。**每 500ms 左右**中断循环并用 `setTimeout` 几乎立刻重启，以便能收到 `postMessage` 发来的消息；收到 `stop` 时，往 `pendingBuffersQueue` 里放 **`-1` 之类的标志值**而非缓冲 ID，告知消费者停止。

LISTING 16-9: Example producer—example-producer.js（原文照录，节选核心）

```js
import {log, setLogging} from "./example-misc.js";
import {LockingInt32Queue} from "./locking-int32-queue.js";

// The basic flag for whether this producer should keep running. Set by
// `actions.init` (called by an `init` message from the main thread), cleared by
// the `stop` message or on receipt of a buffer ID of -1.
let running = false;

// The ID this producer uses when calling `log`, set by `actions.init`
let logId = "producer";

// The queues and buffers to use, and the number of consumers main has running (set
// by `actions.init`).
let availableBuffersQueue;
let pendingBuffersQueue;
let buffers;
let consumerCount;
let fullspeed;

// Fills buffers until either the `running` flag is no longer true or it's time
// to yield briefly to the event loop in order to receive any pending messages.
function fillBuffers() {
    const yieldAt = Date.now() + 500;
    while (running) {
        log(logId, "Taking available buffer from queue");
        const bufferId = availableBuffersQueue.take();
        const buffer = buffers[bufferId];
```

`<<<PAGE 490>>>`

```js
        log(logId, `Filling buffer ${bufferId}`);
        for (let n = 0; n < buffer.length; ++n) {
            buffer[n] = Math.floor(Math.random() * 256);
        }
        log(logId, `Putting buffer ${bufferId} into queue`);
        const size = pendingBuffersQueue.put(bufferId);
        if (Date.now() >= yieldAt) {
            log(logId, "Yielding to handle messages");
            setTimeout(fillBuffers, 0);
            break;
        }
    }
}

// Handle messages, take appropriate action
const actions = {
    // Initialize the producer from data in the message
    init(data) {
        ({consumerCount, buffers, fullspeed} = data);
        setLogging(!fullspeed);
        log(logId, "Running");
        running = true;
        availableBuffersQueue =
            LockingInt32Queue.deserialize(data.availableBuffersQueue);
        pendingBuffersQueue =
            LockingInt32Queue.deserialize(data.pendingBuffersQueue);
        fillBuffers(data);
    },
    // Stop this producer
    stop() {
        if (running) {
            running = false;
            log(logId, "Stopping, queuing stop messages for consumers");
            for (let n = 0; n < consumerCount; ++n) {
                pendingBuffersQueue.put(-1);
            }
            log(logId, "Stopped");
        }
    }
}
self.addEventListener("message", ({ data }) => {
    const action = data && data.type && actions[data.type];
    if (action) {
        action(data);
    }
});
```

> [!warning] 原文笔误
> `init` 里调用的是 `fillBuffers(data);`，但 `fillBuffers` **不接受任何形参**。多余实参无害，但属原文笔误。

#### 消费者（Listing 16-10）

`<<<PAGE 491>>>`

与生产者非常相似，只是方向相反：从 `pendingBuffersQueue` 取缓冲 ID（可能等待）→ 计算"哈希"（本例是**简单的 XOR**，外加一个人为延迟以模拟更复杂的哈希函数）→ 把该缓冲 ID 放回 `availableBuffersQueue` → 把哈希 `postMessage` 给主线程。**看到缓冲 ID 为 `-1` 就停止。**

LISTING 16-10: Example consumer—example-consumer.js（原文照录，节选核心）

```js
// The "now" function we'll use to time waiting for queue operations
const now = typeof performance !== "undefined" && performance.now
                ? performance.now.bind(performance)
                : Date.now.bind(Date);

// An array we use to wait within `calculateHash`, see below
const a = new Int32Array(new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT));

// Calculates the hash for the given buffer.
function calculateHash(buffer) {
    // A real hash calculation like SHA-256 or even MD5 would take much longer than
    // the below, so after doing the basic XOR hash (which isn't a reliable hash,
    // it's just to keep things simple), this code waits a few milliseconds to
    // avoid completely overloading the main thread with messages. Real code
    // probably wouldn't do that, since the point of offloading the work to a
    // worker is to move work that takes a fair bit of time off the main thread.
    const hash = buffer.reduce((acc, val) => acc ^ val, 0);
    if (!fullspeed) {
        Atomics.wait(a, 0, 0, 10);
    }
    return hash;
}

// Processes buffers until either the `running` flag is no longer true or it's time
// to yield briefly to the event loop in order to receive any pending messages.
function processBuffers() {
    const yieldAt = Date.now() + 500;
    while (running) {
        log(logId, "Getting buffer to process");
        let waitStart = now();
```

`<<<PAGE 492>>>`

```js
        const bufferId = pendingBuffersQueue.take();
        let elapsed = now() - waitStart;
        log(logId, `Got bufferId ${bufferId} (elapsed: ${elapsed})`);
        if (bufferId === -1) {
            // This is a flag from the producer that this consumer should stop
            actions.stop();
            break;
        }
        log(logId, `Hashing buffer ${bufferId}`);
        const hash = calculateHash(buffers[bufferId]);
        postMessage({type: "hash", consumerId, bufferId, hash});
        waitStart = now();
        availableBuffersQueue.put(bufferId);
        elapsed = now() - waitStart;
        log(logId, `Done with buffer ${bufferId} (elapsed: ${elapsed})`);
        if (Date.now() >= yieldAt) {
            log(logId, `Yielding to handle messages`);
            setTimeout(processBuffers, 0);
            break;
        }
    }
}
```

> [!tip] 值得注意的小技巧
> 注意 `calculateHash` 里用了一个**长度为 1 的共享 `Int32Array`** `a`，然后 `Atomics.wait(a, 0, 0, 10)`——因为 `a[0]` 恒为 `0`、等于期望值，所以**必然进入等待**，10ms 后超时返回。**这是用 `Atomics.wait` 做"睡眠 10ms"的惯用写法**（即便这里其实不需要共享内存，只是为了借用这个计时原语）。

#### 运行结果

`<<<PAGE 493>>>`

用下载包里的 `example.html`、开着控制台、用较新的 Chrome 运行（也可以用 `https://thenewtoys.dev/bookcode/live/16/example.html`，它已处理安全投递与正确的头）。

> [!abstract] 观察
> 示例会跑**一秒多一点**，算出**几百个**缓冲哈希，通过 JS 的共享内存、wait 与通知特性在各 worker 线程间**高效地调度**工作。
> 从主线程显示的 spinner 与计数器可以看出：这一切**没有占用浏览器 UI**（多亏了 workers）。

### HERE THERE BE DRAGONS!（AGAIN）
#### Or: No, Seriously, Do You Really Need Shared Memory?

`<<<PAGE 493>>>`

> [!danger] 值得重复
> 跨线程共享内存会打开一大堆数据同步问题，而典型 JS 环境下的程序员此前根本不必处理它们。
> **多数用例你并不需要共享内存**——部分要归功于 transferables。

Listings 16-11 至 16-13 是**同一个"块哈希"任务的另一种实现**：用 `postMessage` + **transferable 内存缓冲**，而不是共享内存与 `Atomics.wait`/`Atomics.notify`。

> [!abstract] 简化程度
> **不需要**锁、条件变量、或 `LockingInt32Queue`（它不使用那几个文件；只复用了 `example-misc.js`），其余文件里的代码**简单得多、易懂得多**。

LISTING 16-11: Example postMessage main—pm-example-main.js（原文照录，节选核心）

```js
// This is the `postMessage`+transferables version of example-main.js

import {log, setLogging} from "./example-misc.js";
const fullspeed = location.search.includes("fullspeed");
setLogging(!fullspeed);

// The capacity of the queues (which is also the number of data buffers we have,
// which is really how the queues in this example are limited)
const capacity = 8;

// The size of each data buffer
const dataBufferLength = 4096;

// The number of buffers, must be at least as many as queue capacity
const dataBufferCount = capacity;

// The number of consumers we'll create
const consumerCount = 4;

// The number of hashes received from consumers
let hashesReceived = 0;

// Flag for whether we're running (producer and consumers no longer need this flag,
// they just respond to what they're sent)
let running = false;

// Create the data buffers and the queues (which can be simple arrays, since
// only this thread accesses them)
const buffers = [];
const availableBuffersQueue = [];
for (let id = 0; id < dataBufferCount; ++id) {
    buffers[id] = new Uint8Array(dataBufferLength);
    availableBuffersQueue.push(id);
}
const pendingBuffersQueue = [];
```

`<<<PAGE 494>>>`

```js
// Handle messages, take appropriate action
const actions = {
    hash(data) {
        // Got a hash from a consumer
        const {consumerId, bufferId, buffer, hash} = data;
        buffers[bufferId] = buffer;
        availableBuffersQueue.push(bufferId);
        availableConsumersQueue.push(consumerId);
        ++hashesReceived;
        log(
            "main",
            `Hash for buffer ${bufferId} from consumer${consumerId}: ` +
            `${hash}, ${hashesReceived} total hashes received`
        );
        if (running) {
            sendBufferToProducer();
            sendBufferToConsumer();
        }
    },
    buffer(data) {
        // Got a buffer from the producer
        const {buffer, bufferId} = data;
        buffers[bufferId] = buffer;
        pendingBuffersQueue.push(bufferId);
        sendBufferToProducer();
        sendBufferToConsumer();
    }
};
function handleMessage({data}) {
    const action = data && data.type && actions[data.type];
    if (action) {
        action(data);
    }
}
```

`<<<PAGE 495>>>`

```js
// Send a buffer to the producer to be filled, if we're running and there are
// any buffers available
function sendBufferToProducer() {
    if (running && availableBuffersQueue.length) {
        const bufferId = availableBuffersQueue.shift();
        const buffer = buffers[bufferId];
        producer.postMessage(
            {type: "fill", buffer, bufferId},
            [buffer.buffer] // Transfer underlying `ArrayBuffer` to producer
        );
    }
}

// Send a buffer to a consumer to be hashed, if there are pending buffers and
// available consumers
function sendBufferToConsumer() {
    if (pendingBuffersQueue.length && availableConsumersQueue.length) {
        const bufferId = pendingBuffersQueue.shift();
        const buffer = buffers[bufferId];
        const consumerId = availableConsumersQueue.shift();
        consumers[consumerId].postMessage(
            {type: "hash", buffer, bufferId},
            [buffer.buffer] // Transfer underlying `ArrayBuffer` to consumer
        );
    }
}
```

LISTING 16-12: Example postMessage producer—pm-example-producer.js（原文照录，节选）

```js
// This is the `postMessage`+transferables version of example-producer.js
import {log, setLogging} from "./example-misc.js";

// The ID this producer uses when calling `log`, set by `actions.init`
let logId = "producer";

// Handle messages, take appropriate action
const actions = {
    // Initialize the producer from the message
    init(data) {
        const {fullspeed} = data;
        setLogging(!fullspeed);
        log(logId, "Running");
    },
    // Fill a buffer
    fill(data) {
        const {buffer, bufferId} = data;
        log(logId, `Filling buffer ${bufferId}`);
        for (let n = 0; n < buffer.length; ++n) {
            buffer[n] = Math.floor(Math.random() * 256);
        }
        self.postMessage(
            {type: "buffer", buffer, bufferId},
            [buffer.buffer] // Transfer the underlying `ArrayBuffer` back to main
        );
    }
}
self.addEventListener("message", ({ data }) => {
    const action = data && data.type && actions[data.type];
    if (action) {
        action(data);
    }
});
```

LISTING 16-13: Example postMessage consumer—pm-example-consumer.js（原文照录，节选）

```js
// This is the `postMessage`+transferables version of example-consumer.js
import {log, setLogging} from "./example-misc.js";

// The ID this consumer uses when calling `log`, set by `init`
let logId;

// This consumer's ID and the fullspeed flag
let consumerId = null;
let fullspeed;

// An array we use to wait within `calcluateHash`, see below
const a = new Int32Array(new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT));
```

`<<<PAGE 497>>>`

```js
// Handle messages, take appropriate action
const actions = {
    // Initialize this consumer with data from the message
    init(data) {
        ({consumerId, fullspeed} = data);
        setLogging(!fullspeed);
        logId = `consumer${consumerId}`;
        log(logId, "Running");
    },
    // Hash the given buffer
    hash(data) {
        const {buffer, bufferId} = data;
        log(logId, `Hashing buffer ${bufferId}`);
        const hash = calculateHash(buffer);
        self.postMessage(
            {type: "hash", hash, consumerId, buffer, bufferId},
            [buffer.buffer] // Transfer the underlying `ArrayBuffer` back to main
        );
    }
}
self.addEventListener("message", ({data}) => {
    const action = data && data.type && actions[data.type];
    if (action) {
        action(data);
    }
});
```

> [!warning] 原文笔误
> Listing 16-13 的注释里把函数名写成 `calcluateHash`（字母顺序颠倒），实际函数名是 `calculateHash`。

`<<<PAGE 498>>>`

#### 实测对比（真实数字）

| 版本 | 普通模式（带日志 + 人为 10ms 延迟） | `?fullspeed`（关闭大部分日志 + 去掉人为延迟） |
|---|---|---|
| 共享内存版 | 约 **380** 个哈希 | 约 **18,000** 个 |
| `postMessage` + transferables 版 | 约 **350** 个 | 约 **10,000** 个 |

（具体数字取决于你的硬件。）

> [!abstract] Take-away
> 和 `example.html` 一样，跑 `pm-example.html` 也**不会占用浏览器 UI**，而且算出的哈希数**几乎一样多**（普通模式下 350 vs 380）。
> 加上 `?fullspeed` 后**差距变大**（约 10k vs 约 18k），这时**共享内存版确实更快**——不过两个版本大概都还能进一步优化。
>
> **结论**：**在你知道自己真的需要共享内存之前，不要用它**——它带来的**复杂性**与**制造微妙 bug 的机会**都是实实在在的。但如果**真的需要**，希望本章给了你一些上手的基本工具。

> [!note] `fullspeed` 标志
> 由 URL 查询串 `?fullspeed` 触发（`location.search.includes("fullspeed")`），作用是 `setLogging(!fullspeed)` 关闭大部分日志，并让消费者的 `calculateHash` **跳过** `Atomics.wait(a, 0, 0, 10)` 这个人人为延迟。

### OLD HABITS TO NEW

本章大多内容属于"以前做不到的新事"，很可能只在**非常特定的场景**才需要。但在那些场景里，有两点可以做：

#### 用共享块代替反复交换大数据块

| | 做法 |
|---|---|
| **旧习惯** | 在线程间**来回发送**大块数据 |
| **新习惯** | 若**真的需要**（即 transferables 不够用），就用**恰当的同步/协调**在线程间**共享**一个数据块 |

#### 用 Atomics.wait / Atomics.notify 代替"为照顾事件循环而拆分 worker 任务"

| | 做法 |
|---|---|
| **旧习惯** | 为了能处理 job 队列里的下一条消息，**人为地**把 worker 里的工作拆成能完成的若干 job |
| **新习惯** | 在合适的地方（**有时合适，有时不合适**），考虑改用 `Atomics.wait` / `Atomics.notify` **挂起/恢复**该 worker |

> [!question] 第 16 章自测
> 1. 浏览器上跨线程数据传递经历了哪三个阶段？每个阶段的代价是什么？
> 2. transferables 是怎么工作的？`postMessage` 之后发送线程那个数组会怎样？
> 3. 现在要在浏览器里使用共享内存，需要满足哪两个条件？两个 HTTP 头分别叫什么、各自作用是什么？
> 4. context 与 context group 是什么？同一 group 通常共享什么？Spectre/Meltdown 与共享内存 + 高精度计时器的关系？
> 5. 什么是临界区？举出"两次读必须同值"和"读-改-写不得覆盖"两个例子。
> 6. 锁（mutex）与条件变量为什么是两个概念？只用一个条件变量为什么低效（两条理由）？
> 7. 为什么多字节 typed array 的偏移必须对齐？`Uint16Array`/`Uint32Array` 分别允许哪些偏移？
> 8. "共享的是内存，不是对象"如何用示例证明？自定义属性为什么在 worker 里是 `undefined`？
> 9. 无同步时，两个线程读写同一共享数组可能出现哪三种输出？第三种为什么会发生？
> 10. 什么是 tearing？哪些类型**不会**撕裂？规范为什么敢给出这个保证？
> 11. `Atomics` 这个词从哪来？"atomic" 在这里指什么？
> 12. 为什么 `Atomics.load` + `Atomics.store` 做递增是错的？正确做法是什么？`Atomics.add` 返回什么？
> 13. Table 16-1 里五个方法分别对应什么运算？它们的共同返回语义是什么？
> 14. `exchange` 与 `compareExchange` 的区别？用 `compareExchange` 实现锁的三行关键逻辑是什么？锁生效的前提是什么？
> 15. 自己写整段锁相比逐条 `Atomics` 的两条理由？逐条版本为什么每个条目都需要 `do-while`？
> 16. `Atomics.wait` 的三个返回值分别是什么意思？省略 timeout 时默认是什么？
> 17. 为什么被挂起的线程**不再处理任何 job**？为什么多数环境不允许挂起主线程？
> 18. `Lock` 的三个状态值是什么？`unlock` 为什么用 `Atomics.sub(…, 1)`？
> 19. `Condition.wait()` 做了哪三步？为什么调用前线程必须持有锁？为什么等待要放在 `while` 而不是 `if`？
> 20. `notifyOne` 与 `notifyAll` 的区别？它们为什么先 `Atomics.add(…, 1)`？
> 21. 示例里的两个队列分别是什么？生产者/消费者各几个？停止信号用什么表示？
> 22. 两种实现的实测哈希数各是多少（普通模式 / fullspeed）？本章的 take-away 是什么？

## 17 Miscellany

`<<<PAGE 499>>>`

> [!abstract] 本章地图（"放在别处都不合适"的东西）
> - **BigInt**（ES2020）、新的整数（二进制/八进制）字面量
> - 新的 `Math` 方法、**幂运算符 `**`**（含优先级陷阱）
> - **尾调用优化**（以及为什么你不能依赖它）
> - **空值合并** `??`、**可选链** `?.`（均 ES2020）
> - 可选 catch 绑定、JSON 相关微调、`Symbol` 与标准库增补、**globalThis**、`String.prototype.matchAll`
> - **Annex B：浏览器专属特性**
>
> 覆盖 p499–p530（书内印刷页 461–492）

### WHAT'S IN THIS CHAPTER?

- BigInt
- Binary integer literals
- Octal integer literals, take II
- Optional catch bindings
- New Math methods
- Exponentiation operator
- Tail call optimization
- Nullish coalescing
- Optional chaining
- Other syntax tweaks and standard library additions
- Annex B: Browser-only features

### BIGINT

`<<<PAGE 500>>>`

**BigInt**（ES2020）是 JavaScript 里用于**大整数**的**新基本类型**。

- 可以容纳**任意大小**的整数，仅受**可用内存**和/或引擎实现者设定的"合理上限"限制（实现者的上限很可能**非常高**——**V8 目前允许最多 10 亿个二进制位**）
- 想把 `1,234,567,890,123,456,789,012,345,678`（28 位有效数字）放进变量？`Number` 根本没法**精确**表示它；`BigInt` 可以
- 因为是**新的基本类型**，`typeof` 把它识别为 **`"bigint"`**

BigInt 有**字面量形式**（数字后跟 `n`），且**所有常见数学运算符**（`+`、`*` 等）都能用：

```js
let a = 10000000000000000000n;
let b = a / 2n;
console.log(b); // 5000000000000000000n
let c = b * 3n;
console.log(c); // 15000000000000000000n
```

> [!warning] `Math` 方法不适用
> `Math.min` 之类的标准 `Math` 方法**不能**用于 BigInt——那些方法是 **Number 专属**的。
> （很可能有**后续提案**为 BigInt 提供其中一部分，如 `min`、`max`、`sign` 等；而 `sin`、`cos` 之类对"只有整数"的类型大概没什么意义。）

##### 两个主要用例

| # | 用例 | 说明 |
|---|---|---|
| 1 | **大整数** | 名字已经说了：处理的整数**可能超出 `Number` 能精确表示的范围**（即大于 `2^53`） |
| 2 | **金融信息** | `Number` 的浮点不精确（著名的 `0.1 + 0.2 !== 0.3`）使它**不适合金融场景**，然而很多购物车代码仍然天真地用它。改用 BigInt：**以货币最小单位（有时甚至更小）的整数来运算**——例如在美国可以令 `$1 = 100n`（用"分"而非"元"）。（某些用途下 `$1 = 10000n`——"百分之一分"——也不罕见，把四舍五入推迟到最终结果。） |

> [!note] 关于 Decimal
> 有一个从 **Stage 1** 起步的 **Decimal** 类型提案可能更适合金融数据。提案能否推进尚不明朗，但鉴于数据库以及 C#、Java 等语言里 decimal 类型的先例，作者表示"不会赌它失败"。

#### 创建 BigInt

字面量：像 `Number` 的整数（几乎）一样写，后面加字母 **`n`**：

```js
let i = 1234567890123456789012345678n;
console.log(i);          // 1234567890123456789012345678n
```

`<<<PAGE 501>>>`

十进制、十六进制、**现代八进制**（不是遗留形式！）都支持：

```js
console.log(10n);   // 10n
console.log(0x10n); // 16n
console.log(0o10n); // 8n
```

> [!warning] 不支持科学计数法
> 你**不能**写 `1e9n` 代替 `1000000000n`。
> 主要原因：**其他有类似记法的语言也不支持**（尽管那些语言并没有 `n` 后缀，所以它们的理由未必完全适用于 JS）。若用例充分，**后续提案**可能加入 e-notation 支持。

也可以用 **`BigInt` 函数**，传入**字符串**或**数字**：

```js
let i;
// Calling BigInt with a string:
i = BigInt("1234567890123456789012345678");
console.log(i);          // 1234567890123456789012345678n
// Calling BigInt with a number:
i = BigInt(9007199254740992);
console.log(i);          // 9007199254740992n
```

> [!question] 为什么用字符串时是 28 位数，用数字时却小得多？
> 因为 **BigInt 的全部意义**就在于它能可靠地容纳比 `Number` 大得多的数。若你把一个巨大数字作为 `Number` 传进去，**精度已经丢了**：
> ```js
> // Don't do this
> let i = BigInt(1234567890123456789012345678);
> console.log(i);          // 1234567890123456850245451776n ?!??!!
> ```
> 字面量 `1234567890123456789012345678` 定义的是一个 **Number**；等它传到 `BigInt` 函数时，它**早已经**变成了 `1,234,567,890,123,456,850,245,451,776`（**偏差超过 610 亿**）。
> **这就是为什么我们需要 BigInt。**

#### 显式与隐式转换

> [!danger] 绝不隐式互转
> BigInt 与 Number **都不会**被隐式转换为对方；你**不能**把它们混作数学运算符的操作数：
> ```js
> console.log(1n + 1);
> // => TypeError: Cannot mix BigInt and other types, use explicit conversions
> ```
>
> 主要因为**精度损失**：`Number` 装不下 BigInt 处理的大整数，`BigInt` 装不下 `Number` 处理的分数。
> 与其给程序员一套"混用时会发生什么"的复杂规则，JS **干脆不让混用**。
> 另一个动机：为将来给 JS 加入**泛化的值类型（value types）**留门。

`<<<PAGE 502>>>`

**显式转换是允许的**：

- **Number → BigInt**：用 `BigInt` 函数。若 Number 有**小数部分**，`BigInt` **抛错**：
  ```js
  console.log(BigInt(1.7));
  // => RangeError: The number 1.7 cannot be converted to a BigInt
  //    because it is not an integer
  ```
- **BigInt → Number**：用 `Number` 函数。若值太大导致 `Number` 无法精确容纳，则按 `Number` 的惯例**静默**选最接近的可表示值。若你想要"**不丢精度**"的转换（改为抛错或返回 `NaN`），自己写个工具函数：
  ```js
  function toNumber(b) {
      const n = Number(b);
      if (BigInt(n) !== b) {
          const msg = typeof b === "bigint"
              ? `Can't convert BigInt ${b}n to Number, loss of precision`
              : `toNumber expects a BigInt`;
          throw new Error(msg);
          // (or return NaN, depending on your needs)
      }
      return n;
  }
  ```

> [!warning] 与字符串不同：一元 `+` / `-` **不能**把 BigInt 转成 Number
> ```js
> console.log(+"20");
> // => 20
> console.log(+20n);
> // => TypeError: Cannot convert a BigInt value to a number
> ```
> 这起初可能令人意外——毕竟在此之前 `+n` 与 `Number(n)` 一直等价（假定 `Number` 没被遮蔽）。
> 但结果表明这对 **asm.js** 很重要：asm.js 是 JS 的一个严格子集，为**极致可优化**而设计；虽然可以手写，它的主要用途是作为 C、C++、Java、Python 等语言的**编译器输出**。**不破坏 asm.js 的既有假设**是 BigInt 设计的重要考量。

> [!abstract] 其余转换规则
> - **可以**隐式转字符串（常规方式）：`console.log("$" + 2n); // $2`；也支持 `toString` 与 `toLocaleString`
> - **可以**隐式转布尔：**`0n` 是假值**，其余 BigInt 都是真值
> - **只有一种零**（不像 Number 有 `0` 与 `-0`）
> - **总是有穷**（没有 `Infinity` / `-Infinity`）
> - **总有数值**（没有 `NaN`）

#### 性能

`<<<PAGE 503>>>`

由于 BigInt **不是定长**（不像 32 位/64 位整数类型，它可以按需变大），它的性能**不像 `Number` 那样恒定**。

- 一般而言：**BigInt 越大，对它的操作耗时越长**（当然取决于实现细节）
- 与多数新特性一样，随着引擎实现者收集真实使用信息并把优化投向有真实收益的地方，**BigInt 性能无疑会随时间改善**

#### BigInt64Array 与 BigUint64Array

不少应用需要的整数**超出 `Number` 的能力**，但**能放进 64 位整数类型**。为此 BigInt 提案提供了两个额外的 typed array：

- **`BigInt64Array`**
- **`BigUint64Array`**

它们是 **64 位整数**的数组；在 JS 代码中取出其值时，得到的是 **BigInt**（正如 `Int32Array` / `Uint32Array` 是 32 位整数数组，取出时得到的是 `Number`）。

#### 工具函数

`BigInt` 函数上有两个方法，可把 BigInt 的值**按给定位数回绕**，分别按**有符号**（`asIntN`）与**无符号**（`asUintN`）：

```js
console.log(BigInt.asIntN(16, -20000n));
// => -20000n
console.log(BigInt.asUintN(16, 20000n));
// => 20000n
console.log(BigInt.asIntN(16, 100000n));
// => -31072n
console.log(BigInt.asUintN(16, 100000n));
// => 34464n
```

> [!abstract] 参数与语义
> - 第一个操作数：**位数**；第二个：**（可能被）回绕的 BigInt**
> - 由于 **100,000 装不进 16 位整数**，该值按通常的**二进制补码方式回绕**
> - 回绕为**有符号**值时：把 BigInt 当作**正被写入 N 位二进制补码类型**来处理
> - 回绕为**无符号**值时：相当于对 `2^n` 取**余数**（`n` 为位数）

### NEW INTEGER LITERALS

ES2015 新增了两种整数（无小数形式的数值）字面量：**二进制**与**八进制**。

#### 二进制整数字面量

以 **`0b`**（零后跟字母 B，**大小写不敏感**）开头，后跟二进制数字：

```js
console.log(0b100); // 4 (in decimal)
```

> [!note] 与十六进制一样：**没有小数点**。它们是**整数字面量**而非数值字面量，只能写整数。不过结果仍然是 JS 标准的**浮点** `Number`。

`<<<PAGE 504>>>`

`b` 之后可以加**任意多个前导零**——它们**不具数值意义**，但可用于**对齐代码**或**强调位宽**：

```js
const bitFlags = {
    something:        0b00000001,
    somethingElse:    0b00000010,
    anotherThing:     0b00000100,
    yetAnotherThing:  0b00001000
};
```

（那些额外的零是**完全可选**的；下面这段定义了**完全相同**的标志，只是从风格上看不够清楚：）

```js
const bitFlags = {
    something:        0b1,
    somethingElse:    0b10,
    anotherThing:     0b100,
    yetAnotherThing:  0b1000
};
```

#### 八进制整数字面量（第二版）

ES2015 新增的八进制（base 8）形式：前缀 **`0o`**（零后跟字母 O，大小写不敏感）+ 八进制数字（0–7）：

```js
console.log(0o10); // 8 (in decimal)
```

> [!question] JS 不是早就有八进制形式了吗？
> 对！以前**仅靠前导零**后跟八进制数字就定义为八进制：`06` 是六，`011` 是九。
> 那个格式**问题多多**：太容易与十进制混淆；而且若数字里含 `8` 或 `9`，引擎会**按十进制**解析，导致 **`011` 与 `09` 都定义"九"**这种令人困惑的情况：
> ```js
> // In loose mode only
> console.log(011 === 09); // true
> ```
>
> 历史沿革：
> - **第三版规范（1999）**：把该遗留八进制形式**从语言中移除**，但留在"兼容性"章节，实现可自行选择支持与否
> - **ES5（2009）**：进一步规定**严格模式**下实现**不得再支持**遗留八进制字面量，并把该兼容性信息移入**浏览器专属的 Annex B**
> - **ES2015**：进一步**禁止** `09` 这类"看起来像八进制的十进制"字面量
>
> **禁用遗留格式是使用严格模式的众多理由之一**：`011` 与 `09` 在严格模式下**都是语法错误**，从而避免混淆。

> [!tip] 现在怎么办
> 想写八进制 ⇒ 用新的 **`0o11`** 形式；想写十进制 ⇒ **去掉**多余的前导零（要表示九就用 `9`，不要用 `09`）。
> （前导零后跟小数点是**没问题**的，如 `0.1`；只有"前导零后跟数字"才被禁止，如 `03`、`01.1`。）

### NEW MATH METHODS

`<<<PAGE 505>>>`

ES2015 给 `Math` 对象加入了一大堆新函数，大致分两类：

1. **通用数学函数**——在图形、几何等广泛应用中常有用
2. **底层支持函数**——如数字信号处理（DSP）、以及从其他语言**编译到 JS** 的代码

（两类有重叠，分类本身有点随意。）

#### 通用数学函数（Table 17-1）

主要是**三角与对数**函数，对图形处理、3D 几何等有用。每个都返回其数学运算的"**由实现决定的近似值**"。

TABLE 17-1：General Math Functions（原文照录）

| FUNCTION | OPERATION |
|---|---|
| `Math.acosh(x)` | The inverse hyperbolic cosine of x |
| `Math.asinh(x)` | The inverse hyperbolic sine of x |
| `Math.atanh(x)` | The inverse hyperbolic tangent of x |
| `Math.cbrt(x)` | The cube root of x |
| `Math.cosh(x)` | The hyperbolic cosine of x |
| `Math.expm1(x)` | Subtracting 1 from the exponential function of x (e raised to the power of x, where e is the base of the natural logarithms) |
| `Math.hypot(v1, v1, ...)` | The square root of the sum of squares of its arguments |
| `Math.log10(x)` | The base 10 logarithm of x |
| `Math.log1p(x)` | The natural logarithm of 1 + x |
| `Math.log2(x)` | The base 2 logarithm of x |
| `Math.sinh(x)` | The hyperbolic sine of x |
| `Math.tanh(x)` | The hyperbolic tangent of x |

`<<<PAGE 506>>>`

> [!question] `Math.expm1` / `Math.log1p` 看起来很奇怪？
> `Math.expm1(x)` 逻辑上等于 `Math.exp(x) − 1`，`Math.log1p(x)` 逻辑上等于 `Math.log(x + 1)`。
> 但在 **`x` 接近零**时，二者能给出**更精确**的结果——因为 JS number 类型的精度极限：
> - 实现可以用**比 JS number 类型更高的精度**完成 `expm1(x)` 的计算，**最后**再转换回 JS number（此时才丢精度）
> - 而不是先做 `Math.exp(x)`、转成 JS number（**此时已丢精度**）、**再**在 number 类型的精度范围内减 1
>
> 对这两个运算，**当 x 接近零时，把精度损失推迟到 `− 1` / `1 +` 之后**是有帮助的。

> [!warning] 原文笔误
> 表格里 `Math.hypot` 的参数写作 `Math.hypot(v1, v1, ...)`——第二个参数应为 **`v2`**。

#### 底层数学支持函数（Table 17-2）

近年来把 JS 作为**从 C、C++ 等语言交叉编译的目标**备受关注。做这件事的工具通常编译到 **asm.js**（高度可优化的 JS 子集），也通常能**改为或额外输出 WebAssembly**。例如 **Emscripten**（LLVM 编译器后端）与 **Cheerp**（原 Duetto）。

这些工具要以 asm.js 为目标完成工作，就需要以**既快、又与"内建 32 位整数与浮点"的语言一致**的方式做一些底层操作。底层操作在**压缩**与**数字信号处理**中也常有用。

> [!warning] 语料缺失说明（非原文问题）
> 原书 **Table 17-2（Low-Level Math Support Functions）** 位于 **p507**；本语料中 p507 为**空白页**，表格内容**缺失**。
> 从 ES2015 规范与本章后文（"Old Habits to New" 中提到 `Math.imul`、`Math.trunc`）可确认其成员为下列五个（**非原文照录**，请以原书表格为准）：
>
> | FUNCTION | OPERATION |
> |---|---|
> | `Math.clz32(x)` | 把 x 转成 32 位无符号整数后，其二进制表示的**前导零个数** |
> | `Math.fround(x)` | x 的**最接近的单精度（32 位浮点）**表示 |
> | `Math.imul(a, b)` | 把 a、b 当作 **32 位整数**相乘（避免超过 `2^53` 时的精度损失） |
> | `Math.sign(x)` | x 的符号：`+1` / `-1` / `±0` / `NaN` |
> | `Math.trunc(x)` | 去掉 x 的小数部分（向零取整），不做任何舍入 |

> [!abstract] 为什么要有这些函数
> 除了完成功能本身，它们还为 JS 引擎提供了一个**优化目标**——有时可以把该函数调用**替换为一条 CPU 指令**。
> 像其他所有 `Math` 函数一样：**若输入不是 number，会先转成 number** 再运算。

### EXPONENTIATION OPERATOR (`**`)

**幂运算符**（`**`）是 `Math.pow` 的运算符形式。（事实上 `Math.pow` 的定义被更新为"返回使用 `**` 的结果"。）

```js
console.log(2**8); // 256
```

> [!danger] 优先级陷阱（gotcha）
> 在底数 `x` 前面**混合一元运算符**时，例如 **`-2**2`**：
> - 数学里 `-2²` 意味着 `-(2²)` = **-4**
> - 但 JS 里我们习惯了**一元 `-` 优先级很高**，很多人（大多数？）会把 `-2**2` 读成 `(-2)**2` = **4**
>
> 经过**大量讨论与辩论**后，**TC39** 把 **`-2**2` 定为语法错误**——你必须写 **`(-2)**2`** 或 **`-(2**2)`** 来消除歧义。
> 支持"数学惯例"的理由很强，支持"一元运算符优先级高于幂运算符"的理由也很强；**最后 TC39 没有在这场赛跑中挑赢家**，而是选择"**先做成语法错误，日后若有必要再定义**"。

`<<<PAGE 508>>>`

不同实现给出的错误信息**有用程度不一**：

- `"Unexpected token **"`
- `"Unparenthesized unary expression can't appear on the left-hand side of '**'"`
- `"Unary operator used immediately before exponentiation expression. Parenthesis (sic) must be used to disambiguate operator precedence"`

> [!tip] 排错提示
> 如果你盯着一个"看起来完全合理使用 `**`"的错误发呆，**检查它前面是否有一元 `-` 或 `+`**。

### DATE.PROTOTYPE.TOSTRING CHANGE

ES2018 首次**标准化**了 `Date.prototype.toString`。直到 ES2017，规范只说返回"**由实现决定的**字符串值，以当前时区、用方便人类阅读的形式表示该日期时间"。但**所有重要的 JS 引擎最终都彼此一致**，于是 TC39 决定**把这种一致性写进规范**。

按规范现在它可靠地是（**各部分之间用一个空格分隔**）：

1. **三个字母的星期缩写**（英文），如 `"Fri"`
2. **三个字母的月份缩写**（英文），如 `"Jan"`
3. **日**，必要时补零，如 `"05"`
4. **年**，如 `"2019"`
5. **时间**，24 小时制，如 `"19:27:11"`
6. **时区**，形如 `GMT` 后跟 `+`/`–` 与偏移量
7. （可选）**由实现定义的**、放在括号里的时区名字符串，如 `"Pacific Standard Time"`

```js
console.log(new Date(2018, 11, 25, 8, 30, 15).toString());
// => Tue Dec 25 2018 08:30:15 GMT-0800 (Pacific Standard Time)
// or
// => Tue Dec 25 2018 08:30:15 GMT-0800
```

### FUNCTION.PROTOTYPE.TOSTRING CHANGE

`<<<PAGE 509>>>`

近年的规范一直在标准化 `Function.prototype.toString`，**ES2019** 继续推进：通过**使用创建该函数的实际源码文本**（若可得）来提高返回结果的**保真度**，但**不要求宿主保留源码文本**（出于内存消耗考虑，宿主可能在解析后就丢弃了）。

- **绑定函数**（bound functions）以及由 JS 引擎/环境提供的其他函数，返回如下"**原生函数**"形式：
  ```
  function name(parameters) { [native code] }
  ```
- **由 JS 源代码直接定义**的函数，返回**定义它们的实际源码文本**（若可得），否则返回上面的"原生函数"形式

> [!note] 相比 ES2018 的变化
> ES2018 说的是引擎提供"**由实现定义的**字符串……"并需满足某些条件；ES2019 改为上述规则。
> （另有一个 **Stage 2** 提案提供"**censored**"形式的可选加入：从不存储函数源码文本，于是 `toString` 永远返回"原生函数"形式。）

### NUMBER ADDITIONS

#### "Safe" Integers

JS 的 number 类型（**IEEE-754 双精度二进制浮点**的实现）**并非完全精确**——要在只用 64 位的情况下处理如此巨大的取值范围（含小数），它做不到。通常它保存的是**非常接近**该数的近似值：装不下 `0.1`，只能装一个极其接近 `0.1` 的数；`0.2`、`0.3` 同理，于是有了著名的 `0.1 + 0.2 != 0.3`。

人们往往只在**小数**上想到这种不精确，但**当数足够大时，整数上也会发生**：

```js
console.log(33333333333333333333); // 33333333333333330000
```

> [!abstract] 安全整数（safe integer）的定义
> 一个数是**安全整数**，当且仅当它是整数且值 **大于 `–2^53` 且小于 `2^53`**。
> （`53` 来自 number 类型**有效具有 53 位二进制精度**；其余位是阶码。）
>
> 在该范围内你可以确信：
> 1. 该整数**被精确地**表示为 number 类型
> 2. 该整数**保证不是**另一个整数因浮点不精确而被**舍入**成的结果

`<<<PAGE 510>>>`

> [!question] 第 2 条为什么重要
> `2^53` **能**被精确表示，但 number 类型**无法表示 `2^53 + 1`**——试一下，结果就是 `2^53`：
> ```js
> const a = 2**53;
> console.log(a);   // 9007199254740992 (2**53)
> const b = a + 1;
> console.log(b);   // 9007199254740992 (2**53) (again)
> ```
> 因为**它可能是舍入的结果**，所以 `2^53` **不"安全"**。但 **`2^53 – 1` 是安全的**，因为 number 类型不会把任何不精确的整数舍入成它：
> ```js
> const a = 2**53 - 1;
> console.log(a);   // 9007199254740991
> const b = a + 1;
> console.log(b);   // 9007199254740992
> const c = a + 2;
> console.log(c);   // 9007199254740992
> const d = a + 3;
> console.log(d);   // 9007199254740994
> ```

#### Number.MAX_SAFE_INTEGER / Number.MIN_SAFE_INTEGER

- **`Number.MAX_SAFE_INTEGER`** = `2^53 – 1`（最大安全整数）
- **`Number.MIN_SAFE_INTEGER`** = `–2^53 + 1`（最小安全整数）

#### Number.isSafeInteger

静态方法：参数是 **number 类型**、**是整数**、且**在安全整数范围内** ⇒ 返回 `true`；否则 `false`。

```js
console.log(Number.isSafeInteger(42));           // true
console.log(Number.isSafeInteger(2**53 - 1));    // true
console.log(Number.isSafeInteger(-(2**53) + 1)); // true
console.log(Number.isSafeInteger(2**53));        // false (not safe)
console.log(Number.isSafeInteger(-(2**53)));     // false (not safe)
console.log(Number.isSafeInteger(13.4));         // false (not an integer)
console.log(Number.isSafeInteger("1"));          // false (string, not number)
```

> [!tip] 两条实用规则
> 做 `c = a + b` 或 `c = a - b` 时，只有当 `Number.isSafeInteger(a)`、`Number.isSafeInteger(b)`、`Number.isSafeInteger(c)` **三者都为 `true`** 时，你才能确信 `c` 的结果；否则结果**可能不正确**。
> **只测 `c` 是不够的**。

#### Number.isInteger

参数是 number **且**是整数 ⇒ `true`。**不会**把参数强制转换为 number，所以 `Number.isInteger("1")` 是 `false`。

#### Number.isFinite / Number.isNaN

`<<<PAGE 511>>>`

与全局的 `isFinite` / `isNaN` 一样，**只是不先强制转换**参数——传非 number 一律返回 `false`。

```js
const s = "42";
console.log(Number.isFinite(s));        // false: it's a string, not a number
console.log(isFinite(s));               // true: the global function coerces
console.log(Number.isFinite(42));       // true
console.log(Number.isFinite(Infinity)); // false
console.log(Number.isFinite(1 / 0));    // false: in JavaScript x / 0 = Infinity
```

```js
const s = "foo";
console.log(Number.isNaN(s));   // false: it's a string, not a number
console.log(isNaN(s));          // true: the global function coerces
const n1 = 42;
console.log(Number.isNaN(n1));  // false
console.log(isNaN(n1));         // false
const n2 = NaN;
console.log(Number.isNaN(n2));  // true
console.log(isNaN(n2));         // true
```

> [!warning] 语料/原文排版问题
> 上面第一段 `Number.isFinite` 示例里写作 `const s = “42”;`（左右均为**弯引号**）。JS 中这是**非法**的，应为 `const s = "42";`。

#### Number.parseInt / Number.parseFloat

与全局的 `parseInt` / `parseFloat` 是**同一个函数**（**字面上**相同：`Number.parseInt === parseInt` 为 `true`）。它们是"**减少对默认全局变量的依赖**"这一持续工作的一部分。

#### Number.EPSILON

`<<<PAGE 512>>>`

数据属性，值为 **1 与"可表示为 JS number 的、大于 1 的最小值"之差**（约 **`2.2204460492503130808472633361816 × 10^−16`**）。

> [!note] 术语来源
> 来自 **machine epsilon**（机器 ε）——数值分析中衡量**浮点舍入误差**的量，用希腊字母 **epsilon（ϵ）** 或粗体罗马 **u** 表示。

### SYMBOL.ISCONCATSPREADABLE

数组的 `concat` 接受任意多个参数，生成一个"原数组条目 + 所给参数"的新数组；若某个参数是**数组**，它会把该数组的条目（**一层**）"摊平"进结果：

```js
const a = ["one", "two"];
const b = ["four", "five"];
console.log(a.concat("three", b));
// => ["one", "two", "three", "four", "five"]
```

> [!note] 历史
> 最初 `concat` **只**以这种方式摊开**标准数组**的条目。众所周知，它对 `arguments` 伪数组、或 DOM 的 `NodeList` 这类类数组对象**不做**摊开。

自 **ES2015** 起，`concat` 被更新为：会摊开任何**标准数组**（按 `Array.isArray` 判断）**或**带有 **`Symbol.isConcatSpreadable`** 属性且值为**真值**的参数。

```js
const a = ["one", "two"];
const obj = {
    0: "four",
    1: "five",
    length: 2
};
console.log(a.concat("three", obj));
// => ["one", "two", "three", {"0": "four", "1": "five", length: 2}]
```

加上真值的 `Symbol.isConcatSpreadable` 后就会被摊开：

```js
const a = ["one", "two"];
const obj = {
    0: "four",
    1: "five",
    length: 2,
    [Symbol.isConcatSpreadable]: true
};
console.log(a.concat("three", obj));
// => ["one", "two", "three", "four", "five"]
```

`<<<PAGE 513>>>`

放在**不继承自 `Array` 的类数组类的原型**上会很方便：

```js
class Example {
    constructor(...entries) {
        this.length = 0;
        this.add(...entries);
    }
    add(...entries) {
        for (const entry of entries) {
            this[this.length++] = entry;
        }
    }
}
Example.prototype[Symbol.isConcatSpreadable] = true;

const a = ["one", "two"];
const e = new Example("four", "five");
console.log(a.concat("three", e));
// => ["one", "two", "three", "four", "five"]
```

> [!warning] 两个事实
> - 定义 ES2015 时曾讨论让 DOM 的 `NodeList` 之类加上该属性以便可摊开，**但至今没有发生**
> - **JS 标准库中没有任何对象默认带有** `Symbol.isConcatSpreadable` 属性——**连数组也没有**（如前所述，`concat` 会**显式地**检查数组）

### VARIOUS SYNTAX TWEAKS

#### Nullish Coalescing（**空值合并**）

处理对象上的可选属性时，程序员常用功能强大的逻辑或 `||` 提供默认值：

```js
const delay = this.settings.delay || 300;
```

> [!warning] `||` 的问题
> `||` 求值左操作数，**若为真值就取它**；否则求值右操作数并取其值。
> 于是上面这行在 `this.settings.delay` 是**假值**时用 `300`。
> 但程序员的本意大概是"**仅当**属性不存在或值为 `undefined` 时才用 300"——而 `this.settings.delay` 为 **`0`** 时也会用 300，因为 **`0` 是假值**。

**ES2020** 的新运算符——**空值合并运算符 `??`**——解决了这个问题：

```js
const delay = this.settings.delay ?? 300;
```

> [!abstract] 语义
> 若 `this.settings.delay` **不是 `null` 或 `undefined`** 就取它，否则取 `300`。
>
> 等价于下面这个使用条件运算符的语句——
> ```js
> // Recall that `== null` (loose equality) checks for both `null` and `undefined`
> const delay = this.settings.delay == null ? 300 : this.settings.delay;
> ```
> ——**只是**在 `??` 表达式里 `this.settings.delay` **只被求值一次**。

`<<<PAGE 514>>>`

> [!tip] 短路同样成立
> 与 `||` 一样，`??` **短路**：左操作数不是 `null`/`undefined` 时，右操作数**根本不会被求值**，因此其中的副作用**不会**发生：
> ```js
> obj.id = obj.id ?? nextId++;
> ```
> 只有 `obj.id` 为 `null` 或 `undefined` 时，`nextId` 才会自增。

#### Optional Chaining（**可选链**）

你是否写过这样的代码？

```js
x = some && some.deeply && some.deeply.nested && some.deeply.nested.value;
y = some && some[key] && some[key].prop;
```

或者：

```js
if (x.callback) {
    x.callback();
}
```

有了 **ES2020** 的**可选链运算符 `?.`**，可以写成：

```js
x = some?.deeply?.nested?.value;
y = some?.[key]?.prop;
```

以及：

```js
x.callback?.();
```

> [!abstract] 语义
> `?.` 求值其左操作数：
> - 若是 **`null` 或 `undefined`** ⇒ 结果为 **`undefined`** 并**短路**链的其余部分
> - 否则 ⇒ 做属性访问，链继续
>
> 第二种形式（`x.callback?.()`）：左操作数**不是** `null`/`undefined` 时，允许**调用**继续。

典型场景：属性**可能存在也可能不存在**（或存在但值为 `undefined`/`null`）；或从 API 函数拿到一个**可能返回 `null`** 的对象、又想取它上面的属性：

```js
const x = document.getElementById("#optional")?.value;
```

```js
document.getElementById("optional")?.addEventListener("click", function() {
    // ...
});
```

##### 更多示例

`<<<PAGE 515>>>`

```js
const some = {
    deeply: {
        nested: {
            value: 42,
            func() {
                return "example";
            }
        },
        nullAtEnd: null
    },
    nullish1: null,
    nullish2: undefined
};
console.log(some?.deeply?.nested?.value);    // 42
console.log(some?.missing?.value);           // undefined, not an error
console.log(some?.nullish1?.value);           // undefined, not an error, not null
console.log(some?.nullish2?.value);          // undefined, not an error
let k = "nested";
console.log(some?.deeply?.[k]?.value);       // 42
k = "nullish1";
console.log(some?.deeply?.[k]?.value);       // undefined, not an error, not null
k = "nullish2";
console.log(some?.deeply?.[k]?.value);       // undefined, not an error
k = "oops";
console.log(some?.deeply?.[k]?.value);       // undefined, not an error
console.log(some?.deeply?.nested?.func?.()); // "example"
console.log(some?.missing?.stuff?.func?.()); // undefined, not an error
console.log(some?.deeply?.nullAtEnd?.());    // undefined, not an error
console.log(some?.nullish1?.func?.());       // undefined, not an error
k = "nullish2";
console.log(some?.[k]?.func?.());            // undefined, not an error
```

> [!abstract] 两个关键点
> 1. **即使被测试的属性是 `null`，可选链的结果也是 `undefined`**（见 `some?.nullish1?.value` 那行）
> 2. **只在开头用一次 `?.` 不会让"可选性"延续到后续的属性访问或调用**

```js
const obj = {
    foo: {
        val: 42
    }
};
console.log(obj?.bar.val); // TypeError: Cannot read property 'val' of undefined
```

`<<<PAGE 516>>>`

> [!warning] 为什么上面这行会抛错
> `obj?.bar` 防住了 `obj` 为 `null`/`undefined`。但 `obj` **是个对象** ⇒ `obj.bar` 被求值 ⇒ 没有 `bar` 属性 ⇒ `undefined`。
> 而访问 `val` 时**没有**用可选链防护 ⇒ 代码试图从 `undefined` 上取 `val` ⇒ 报错。
>
> 修法：访问 `val` 时也用可选链：
> ```js
> console.log(obj?.bar?.val);
> ```
> 同理，下面这句也会失败：
> ```js
> obj?.bar(); // TypeError: obj.bar is not a function
> ```
> **`bar` 后面没有 `?.`，所以调用之前没有任何检查。**
>
> 规则是：**`?` 紧跟在"可能为 nullish 的那个东西"之后。**

#### Optional catch Bindings

有时你**不关心**出了什么错，只需要知道成功与否。常见写法：

```js
try {
    theOperation();
} catch (e) {
    doSomethingElse();
}
```

注意代码**完全没有用到** `e`。自 **ES2019** 起，可以**把括号与绑定整个省掉**：

```js
try {
    theOperation();
} catch {
    doSomethingElse();
}
```

> [!note] 支持情况（原文）
> 现代浏览器**几乎普遍支持**，只有 **Edge Legacy 不支持**（基于 Chromium 的新版 Edge 支持）。IE 这类过时浏览器当然不支持。

#### Unicode Line Breaks in JSON

> [!abstract] 一条不太可能影响日常编码的改动
> 名义上 **JSON 是 JS 的严格子集**，但在 **ES2019** 做出一项改动之前**并非如此**：JS 字符串字面量里此前**必须转义**的两个字符现在**可以不转义**——Unicode 的 **"line separator"（U+2028）** 与 **"paragraph separator"（U+2029）**。
> JSON 允许它们在字符串中不经转义出现，JS 却不允许，给规范造成了不必要的复杂性。自 ES2019 起，两者在 JS 字符串字面量中**都无需转义即为合法**。

#### Well-Formed JSON from JSON.stringify

`<<<PAGE 517>>>`

> [!abstract] 另一条可能不会进入你视野的改动
> 严格来说，在某些**边缘情况**下 `JSON.stringify` 一直在产出**无效的 JSON**。
> 回忆第 10 章：JS 字符串是一系列 UTF-16 码元，**容忍无效（未配对）的代理项**。若被 stringify 的字符串值含有**未配对的代理项**，结果 JSON 就会**按字面**包含这些未配对代理项 ⇒ **该 JSON 无效**。
>
> **ES2019 的改动**：把未配对代理项**输出为 Unicode 转义**。例如不再把未配对代理项 **U+DEAD** 作为字面字符输出，而是输出转义序列 **`\uDEAD`**。

### VARIOUS STANDARD LIBRARY / GLOBAL ADDITIONS

#### Symbol.hasInstance

可以用 `Symbol.hasInstance` 这个 well-known symbol **定制 `instanceof` 对某个函数的行为**。

- 通常 `x instanceof F` 检查 `F.prototype` 是否在 `x` 的原型链上
- 但若 `F[Symbol.hasInstance]` 是一个**函数**，就**改为调用它**，返回值被**转成布尔**并作为 `instanceof` 的结果

```js
function FakeDate() { }
Object.defineProperty(FakeDate, Symbol.hasInstance, {
    value(value) { return value instanceof Date; }
});
console.log(new Date() instanceof FakeDate); // true
```

> [!tip] 何时有用
> 对某些**宿主提供的对象**有用；也适用于"**基本不用原型与构造函数**"、改用 **builder 函数**（把每个对象的属性与方法直接赋上）的代码库——它们可以用 `Symbol.hasInstance` 对"**具有恰当属性/方法**"的对象返回 `true`，即便原型并不匹配。

#### Symbol.unscopables

`<<<PAGE 518>>>`

这个 Symbol 是**为支持遗留代码**而存在的；除非你在写一个 **A) 可能被加入带有遗留代码的站点、且 B) 会向内置原型添加方法**的库，否则你大概**不需要**用它。

`Symbol.unscopables` 让你可以指定：当该对象与 **`with` 语句**一起使用时，**哪些属性应被排除**。现代 JS 代码通常不用 `with`（严格模式下被禁止），但要记得 `with` 会把对象的**所有**属性加入 `with` 块内的作用域链，**包括**不可枚举的和/或继承来的属性（如 `toString`）：

```js
const obj = {
    a: 1,
    b: 2
};
with (obj) {
    console.log(a, b, typeof toString); // 1 2 "function"
}
```

通过在 `Symbol.unscopables` 属性上的对象里**以真值列出**属性名，可以让 `with` 忽略它们：

```js
const obj = {
    a: 1,
    b: 2,
    [Symbol.unscopables]: {
        b: true     // Makes `b` unscopable, leaving it out of `with` blocks
    }
};
with (obj) {
    console.log(a, b, typeof toString); // ReferenceError: b is not defined
}
```

> [!question] 为什么会需要这种东西？
> 正是因为 **TC39** 需要它：给 `Array.prototype` 添加新方法时，新方法**与既有的使用 `with` 的代码冲突**。
>
> 假想一段遗留代码：
> ```js
> function findKeys(arrayLikes) {
>     var keys = [];
>     with (Array.prototype) {
>         forEach.call(arrayLikes, function(arrayLike) {
>             push.apply(keys, filter.call(arrayLike, function(value) {
>                 return rexIsKey.test(value);
>             }));
>         });
>     }
>     return keys;
> }
> ```
> 它用 `with` 把 `forEach`、`push`、`filter` 放进块内作用域，以便方便地用在传入的类数组对象上。
> **ES2015 加入 `keys` 方法时这段代码就会被破坏**——因为在 `with` 块内，标识符 `keys` 会解析到**那个属性**，而不是函数正在使用的 `keys` 变量。
>
> 多亏 `Symbol.unscopables`：`Array.prototype` 的 `Symbol.unscopables` 属性列出了 **ES2015 及之后**加到 `Array.prototype` 上的**所有字符串名方法**（含 `keys`），所以 `keys` 在 `with` 块中**被跳过**，这段代码没有被破坏。

#### globalThis

`<<<PAGE 518>>>`

JS 得到了一个新的**默认全局**：**globalThis**。它就是**全局作用域下 `this` 的值**——通常是对全局对象的引用，不过**宿主**（例如浏览器）可以把全局作用域下的 `this`（从而 `globalThis`）定义为任意值。

> [!abstract] 为什么需要它
> 在浏览器上你可能知道已有 `window` 这个全局变量（实际上**至少有三个**，不过那是题外话）。但在 `globalThis` 之前，**浏览器之外**没有标准的全局可用，在（相对罕见的）需要**跨环境**访问全局对象时相当别扭：
> - **Node.js** 提供 `global`——但**无法在浏览器上标准化为它**，因为会破坏 web 上的一些既有代码
> - 在**全局作用域**下可以用 `this`（`globalThis` 的名字就是这么来的）——但**很多代码并不在全局作用域运行**（例如模块内的代码，见第 13 章）
>
> `globalThis` 让你轻松拿到"全局作用域下 `this` 的值"，而这在几乎所有环境里都是**对全局对象的引用**。

#### Symbol description 属性

`<<<PAGE 519>>>`

**Symbol** 可以有描述（第 5 章）：

```js
const s = Symbol("example");
console.log(s); // Symbol(example)
```

最初只能通过 `toString` 取得该描述。自 **ES2019** 起，Symbol 有了 **`description`** 属性：

```js
const s = Symbol("example");
console.log(s.description); // example
```

#### String.prototype.matchAll

若你有一个带 **global 或 sticky 标志**的正则，常常想处理字符串中**所有**匹配。可以用 `RegExp` 对象的 `exec` 加循环：

```js
const s = "Testing 1 2 3";
const rex = /\d/g;
let m;
while ((m = rex.exec(s)) !== null) {
    console.log(`"${m[0]}" at ${m.index}, rex.lastIndex: ${rex.lastIndex}`);
}
// => "1" at 8, rex.lastIndex: 9
// => "2" at 10, rex.lastIndex: 11
// => "3" at 12, rex.lastIndex: 13
```

> [!warning] 老写法的两个问题
> 有点冗长，而且**会修改 `RegExp` 对象的 `lastIndex` 属性**（这是 `RegExp` 对象一个**有据可查的问题**）。

**ES2020** 加入了 **`String.prototype.matchAll`**，它返回一个**迭代器**，并且**不改动 `RegExp` 对象的属性**：

```js
const rex = /\d/g;
for (const m of "Testing 1 2 3".matchAll(rex)) {
    console.log(`"${m[0]}" at ${m.index}, rex.lastIndex: ${rex.lastIndex}`);
}
```

`<<<PAGE 520>>>`

```
// => "1" at 8, rex.lastIndex: 0
// => "2" at 10, rex.lastIndex: 0
// => "3" at 12, rex.lastIndex: 0
```

> [!tip] 与解构（尤其配合命名捕获组）一起用格外强大
> ```js
> const s = "Testing a-1, b-2, c-3";
> for (const {index, groups: {type, num}} of s.matchAll(/(?<type>\w)-(?<num>\d)/g)) {
>     console.log(`"${type}": "${num}" at ${index}`);
> }
> // => "a": "1" at 8
> // => "b": "2" at 13
> // => "c": "3" at 18
> ```

### ANNEX B: BROWSER-ONLY FEATURES

> [!danger] 先说清楚
> **其中一部分在严格模式下不能用，而且你大概根本不该用这里的任何东西。** Annex B 是关于**为浏览器中运行的 JS 引擎定义遗留行为**的。**新代码不要依赖遗留行为。**

> [!question] 两个自然的问题
> **① Annex B 有什么意义？**
> 它在规范中是为了**记录并约束**浏览器里的 JS 引擎所做的、大多**在标准语言之外**的事情——但**任何想把这个引擎用于浏览器、处理真实世界代码的人都必须知道（并做到）**。
>
> **② 为什么一本讲"新玩具"的书要包含 Annex B 特性？**
> 仅为**完整性**而（极简地）收录 ES2015+ **新记录**的那些遗留特性。

##### Annex B 的来历

- 一些早期 JS 特性**问题多多**（如日期的 `getYear`/`setYear`，对应 `getFullYear`/`setFullYear`），**ES2** 记录了它们但注明"**不是本规范的一部分**"
- **ES3** 把这类东西（以及容易被误认为十进制的**遗留八进制字面量**等）挪到末尾的"**信息性**"兼容章节：**Annex B**
- 几乎从 JS 诞生起，浏览器就在**扩展** JS 超出规范描述；一些浏览器定义的次要特性（`escape`、`unescape` 等）被收入 Annex B，用以**记录并（当时是软性地）规定**它们的共同行为
- **ES5** 往附录里加了一个方法，其他方面变化不大
- **ES2015** 才是**大举记录**大量浏览器常见扩展的共同行为（在可能的情况下），并**首次要求**浏览器托管的 JS 引擎**必须提供** Annex B 中的特性
- **理论上**，浏览器之外的 JS 引擎不实现 Annex B 特性；**实践中**，一个同时面向浏览器内外使用的引擎不大可能为了在非浏览器环境禁用它们而增加复杂度

`<<<PAGE 521>>>`

本节涵盖 ES2015+ 对 Annex B 的增补：**类 HTML 注释**、正则的增补/改动、`Object.prototype`/`String.prototype`/`RegExp.prototype` 上的额外属性与方法、对象初始化器语法的一项增补、各种为向后兼容而放宽或冷僻的语法，以及 **`document.all` 的一些非常特殊的行为**。

> [!warning] 再说一遍
> **别在新代码里用它们。**
> （唯一例外：在一个**真正的、被正确投递的 XHTML 页面**里，若脚本确实必须内联，可以使用类 HTML 注释。真正的、被正确投递的 XHTML 页面很罕见。）

#### HTML-Like Comments

JS 引擎长期容忍**包裹脚本代码的 HTML 注释**。这主要是为了支持"把内联代码注释掉"的做法——要么针对**根本不处理 `<script>` 标签、会把内容显示在文档里**的极老浏览器，要么作为 **XHTML 浏览器的 CDATA 包装**的一部分：

```html
<script type="text/javascript"><!--//--><![CDATA[//><!--
// ...code...
//--><!]]></script>
```

> [!note] 注意
> 本该是 JS 代码的地方，**第一个东西就是一个类 HTML 注释**。ES2015 更新了 Annex B 来规定这一行为。

#### Regular Expression Tweaks

Annex B 对正则的改动相当小：对**字符类中的控制转义**做很小的扩展、容忍**不匹配的右方括号**（`]`）与**无效的量词组**（`{}`、`{foo}`）、以及新增一个 **`compile`** 方法。

##### 控制字符转义（`\cX`）扩展

Annex B 允许控制转义（**`\cX`**）中出现**数字**（除通常的字母外），**但仅当**该控制转义**位于字符类（`[]`）内**。决定匹配哪个控制字符的公式与字母时相同：**`X` 的码位 % 32**。

```js
console.log(/\cC/.test("\u0003")); // true
```

> [!abstract] 为什么
> `\cC` 指定控制字符 **#3**（"control c"）：`C` 的码位是 **67**，`67 % 32 = 3`。

标准（非 Annex B）正则中，`\c` 后**只能**跟英文字母（A–Z，大小写不敏感）。Annex B 还允许数字，**但只在字符类里**：

```js
console.log(/[\c4]/.test("\u0014")); // true
console.log(/\c4/.test("\u0014"));   // false
console.log(/\c4/.test("\\c4"));     // true
```

> [!abstract] 三行解读
> - 第 1 行匹配 `\u0014`：`\c4` **在字符类里**，`4` 的码位是 **52**，`52 % 32 = 20` = 十六进制 **0x14**
> - 第 2 行不匹配：不在字符类里 ⇒ `\c4` **不是**控制转义，退化为按字面匹配 `\`、`c`、`4` 三个字符
> - 第 3 行印证了这一点（匹配字符串 `"\\c4"`）

`<<<PAGE 522>>>`

##### 容忍无效序列

Annex B 允许若干主规范语法不允许的无效序列，例如**没有左方括号配对的、未转义的右方括号**（`]`），以及**不构成量词的、未转义的左花括号**：

```js
const mismatchedBracket = /]/;   // Should be /\]/
console.log(mismatchedBracket.test("testing ] one two three")); // true
console.log(mismatchedBracket.test("no brackets here"));        // false
const invalidQuanitfier = /{}/;  // Should be /\{\}/
console.log(invalidQuanitfier.test("use curly braces ({})"));   // true
console.log(invalidQuanitfier.test("nothing curly here"));      // false
```

> [!warning] 原文笔误
> 变量名 `invalidQuanitfier` 拼写有误，应为 **`invalidQuantifier`**（字母顺序颠倒）。

##### RegExp.prototype.compile

Annex B 给 `RegExp` 对象加了 **`compile`** 方法。它**彻底重新初始化**被调用的对象，把它变成一个**完全不同的正则**：

```js
const rex = /^test/;
console.log(rex.test("testing")); // true
rex.compile(/^ing/);
console.log(rex.test("testing")); // false
rex.compile("ing$");
console.log(rex.test("testing")); // true
```

> [!abstract] 参数与差异
> `compile` 接受**基本与 `RegExp` 构造器相同**的参数：第一个参数可以是 **`RegExp` 实例**（此时使用该实例的 pattern 与 flags），或**字符串**（此时第二个参数可选地给出 flags）。
> **一个小的差异**：`RegExp` 构造器允许"第一个参数传 `RegExp` 对象 + 第二个参数传新的 flags 字符串"；**`RegExp.compile` 不允许**——若第一个参数是 `RegExp` 实例，你**不能**指定新 flags。
>
> Annex B 提到：使用 `compile` 可以作为给引擎的一个**信号**，表明该正则打算被复用、可能是优化的良好候选。不过 JS 引擎通常是**基于实测**来优化频繁使用的代码，所以这个提示对某个引擎**可能毫无价值**。

#### Additional Built-In Properties

##### 额外的 Object 属性

`<<<PAGE 523>>>`

第 5 章已介绍过一个 Annex B 对对象的增补：**`__proto__`**（既包括 `Object.prototype` 上定义的访问器属性，也包括对象初始化器里为它准备的语法）。

Annex B 还在 `Object.prototype` 上定义了另一些属性，用于向后兼容那些**依赖 SpiderMonkey（Mozilla 的 JS 引擎）在标准之前为访问器属性所加扩展**的代码：

- **`__defineGetter__`**
- **`__defineSetter__`**
- **`__lookupGetter__`**
- **`__lookupSetter__`**

它们做的就是名字听起来的事——定义与查找属性的 getter/setter 函数：

```js
"use strict";
const obj = {x: 10};
obj.__defineGetter__("xDoubled", function() {
    return this.x * 2;
});
console.log(obj.x);
// => 10
console.log(obj.xDoubled);
// => 20
try {
    obj.xDoubled = 27;
} catch (e) {
    console.error(e.message);
    // => Cannot set property xDoubled of #<Object> which has only a getter
}
obj.__defineSetter__("xDoubled", function(value) {
    this.x = value / 2;
});
obj.xDoubled = 84;
console.log(obj.x);        // 42

console.log(obj.__lookupGetter__("xDoubled").toString());
// =>
// "function() {
//     return this.x * 2;
// }"
console.log(obj.__lookupSetter__("xDoubled").toString());
// =>
// "function(value) {
//     this.x = value / 2;
// }"
```

> [!note] 一个不显然的点
> **"define" 方法**把访问器定义在**你调用它的那个对象**上；但 **"lookup" 方法**在**该对象没有相应访问器时会沿原型链查找**。（这就像属性：设置属性是直接赋到对象上，而读取属性会沿原型链向上。）因此 lookup 方法返回的函数**可能**定义在对象自身、其原型、其原型的原型……上。

> [!tip] 新代码该用什么
> 别用这些方法。初次创建对象时用**标准的访问器属性记法**（`get foo()`、`set foo()`）；若想事后添加访问器，用 **`Object.defineProperty`** 或 **`Object.defineProperties`**。要取得访问器的函数，用 **`Object.getOwnPropertyDescriptor`**（若想像 lookup 方法那样沿原型链查找，配合 `Object.getPrototypeOf`）。

##### 额外的 String 方法

`<<<PAGE 524>>>`

Annex B 加了几个字符串方法：**`substr`**，以及**一堆把字符串包进 HTML 标签的方法**。

`substr` 与 `substring` 一样产生子字符串，但**参数不同**：它接受**起始索引与长度**，而不是 `substring` 的**起始与结束索引**。它还允许**起始索引为负**（此时表示**从字符串末尾起算**的偏移）：

```js
const str = "testing one two three";
console.log(str.substr(8, 3)); // "one"
console.log(str.substr(-5));   // "three"
```

HTML 方法共有 13 个：**`anchor`、`big`、`blink`、`bold`、`fixed`、`fontcolor`、`fontsize`、`italics`、`link`、`small`、`strike`、`sub`、`sup`**。它们就是**字面地**给字符串加上起止标签：

```js
console.log("testing".sub()); // "<sub>testing</sub>"
```

> [!warning] 原文笔误
> 上一行原文写作 `console.log("testing".sub()); "<sub>testing</sub>"`——**缺少**第二个表达式前的 **`//`**。已按语意补上。

> [!danger] 别在新代码里用它们
> 更不用说这**大多数 HTML 标签本身就已经废弃**了。

#### Various Bits of Loosened or Obscure Syntax

Annex B 允许一些**主规范没有**的、**宽松模式**下的语法。以下全部**在严格模式下都不是合法**的，都会产生**语法错误**。既然强烈建议在所有新代码中使用严格模式（而且它是**模块与 class 结构中的默认**），这些同样只是"你可能在老代码里遇到的东西"的信息。

##### 函数声明前的标签

```js
label: function example() { }
```

> [!note] 有什么用？
> 看不出这个标签有什么意义——但（和多数 Annex B "特性"一样）**当年某个引擎允许了它**，于是引擎们为了支持过时代码就必须继续允许。

##### 挂在 `if` 或 `else` 上（无块）的函数声明

```js
if (Math.random() < 0.5)
    function example() {
        console.log("1");
    }
else
    function example() {
        console.log("2");
    }
example();
```

> [!note] 为何需要 Annex B
> 即便现在函数声明已允许出现在块里（第 3 章），上面这个例子**若没有 Annex B 语义也是非法的**——因为函数声明**周围没有块**。为兼容老代码，它们**只在宽松模式下**被允许。

##### 在 catch 块里用 `var` 重复声明 catch 绑定

```js
try {
    // ...
} catch (e) {
    var e;
    // ...
}
```

`<<<PAGE 525>>>`

> [!abstract] 语义
> （那个 `var` 也可以出现在 `for` 或 `for-in` 循环的初始化式中，但**不能**是 `for-of`。）
> 没有 Annex B 语法时这会是**语法错误**。有了 Annex B 语法：它在代码所在的**函数（或全局）作用域**声明一个变量，**但 catch 块内的 `e` 仍然是 catch 绑定**，给它赋值是**赋给 catch 绑定**而不是那个变量：
> ```js
> "use strict";
> function example() {
>     e = 1;
>     console.log(e);        // 1
>     try {
>         throw new Error("blah");
>     } catch (e) {
>         var e;             // Would be a SyntaxError if not for Annex B syntax
>         e = 42;
>         console.log(e);    // 42
>     }
>     console.log(e);        // 1
> }
> example();
> ```
>
> **别在新代码里这么做。** 但网上可能还有 1996 年的遗留代码带着它……

##### `for-in` 循环里的变量初始化式

```js
const obj = {
    a: 1,
    b: 2
};
for (var name = 42 in obj) {
    console.log(name);
}
// =>
// "a"
// "b"
```

> [!abstract] 细节
> - **只**对 `var` 有效，`let`/`const` 不行，且**严格模式下不工作**
> - 初始化式**会被求值并赋给该变量**，但**立即**被对象里的第一个属性名**覆盖**，所以你在循环里**永远看不到**它
> - 不过**带副作用的初始化式是可观察的**：
>   ```js
>   for (var name = console.log("hi") in {}) { // "hi"
>   }
>   let n = 1;
>   for (var name2 = n = 42 in {}) {
>   }
>   console.log(n);                            // => 42
>   ```
>
> 你**永远不会**这么写，但如果你在遗留代码里看到它——至少现在你知道它为什么不报错、以及它干了什么（于是可以安全地修掉它）。

#### When `document.all` Isn't There . . . or Is It?

`<<<PAGE 526>>>`

> [!abstract] 一段值得一讲的故事
> **早期 web**，`document.all` 是 **Internet Explorer（IE）** 里的一个微软特性：文档中**所有元素**的集合（另有各种子集属性），可以迭代，也可以按 `id` 或 `name` 查元素。
> 另一大浏览器 **Netscape Navigator** 用的是羽翼未丰的 **DOM 标准**（`getElementById` 等）。要同时兼容两者的代码得二选一。有时程序员这么写：
> ```js
> if (document.getElementById) { // or various variations
>     // ...use getElementById and other DOM-isms...
> } else {
>     // ...use document.all and other Microsoft-isms...
> }
> ```
> **有时他们反过来写——问题就出在这里**：
> ```js
> if (document.all) {
>     // ...use document.all and other Microsoft-isms...
> } else {
>     // ...use getElementById and other DOM-isms...
> }
> ```
> （他们也可能写 `if (typeof document.all !== "undefined")` 或 `if (document.all != undefined)`，意图一样。）
>
> 后来微软实现了 DOM 标准，**但并非所有网页都更新了脚本**。Chrome 等较新的浏览器为了支持为 IE 编写的页面，**包含了** `document.all`（以及全局 `event` 变量等）这类微软特性。
>
> 又过几年，**任何用 `document.all` 判断的页面，走 DOM 路径其实同样能正常工作**——浏览器厂商希望让这一点成真。一种做法当然是**干脆去掉** `document.all`，但他们**不想**完全去掉对它的支持，因为还要继续支持那些**不做检查就直接用**的页面。怎么办？

> [!danger] 解决方案：既巧妙又可怕
> 他们让 **`document.all` 成为唯一一个"假值对象"**。更具体地说，给了它一些非常有趣的特性：
>
> | 特性 | 表现 |
> |---|---|
> | 转布尔 | 转为 **`false`** 而不是 `true` |
> | `typeof` | 结果是 **`"undefined"`** |
> | `==` 比较 | 与 **`null`** 或 **`undefined`** 比较结果为 **`true`**（自然，`!=` 比较为 `false`） |
>
> 如此一来，`if (document.all)` 之类的检查**表现得就像 `document.all` 不存在**；但**完全不做检查**的代码**仍然能工作**，因为 `document.all` 确实还在（目前）也确实还能用。
>
> Annex B 为带有名为 **`[[IsHTMLDDA]]`** 内部槽的对象定义了这一功能。`document.all` 是**唯一**这样的对象——至少目前是。

### TAIL CALL OPTIMIZATION

**理论上**，ES2015+ **要求** JS 引擎实现**尾调用优化（TCO）**——它主要在**递归**场景中很有用。**事实上**只有**一个** JS 引擎支持 TCO，而且似乎短期内不会改变。

##### 栈与栈帧回顾

`<<<PAGE 527>>>`

```js
"use strict";
function first(n) {
    n = n - 1;
    return second(n);
}
function second(m) {
    return m * 2;
}
const result = first(22);
console.log(result); // 42
```

> [!info] 建议复习原书图表：第 527 页 - 图 17-1
> 无 TCO 时：调用 `first` 压入一个栈帧（返回地址、实参 `22`、其他簿记信息）→ `first` 调 `second` 再压一帧 → `second` 返回时其帧弹出 → `first` 返回时其帧弹出。图 17-1 用四个步骤（1. first 被调用 2. first 调用 second 3. second 返回 4. first 返回）展示这一过程。

> [!abstract] 栈不是无限的
> 栈只能容纳**有限个**栈帧，用完就溢出。你可能不小心写过无限自我调用（直接或间接）的代码，见过：
> ```
> RangeError: Maximum call stack size exceeded
> ```
>
> 但看 `first`：调用 `second` 是它在返回前**做的最后一件事**，且 `first` **返回的就是**调用 `second` 的结果 ⇒ 对 `second` 的调用是一个**尾调用**（**处于尾位置**的调用）。

> [!info] 建议复习原书图表：第 527 页 - 图 17-2
> **有 TCO 时**：引擎可以在调用 `second` **之前**把 `first` 的栈帧弹出——只需把 `first` 本该返回的地址交给 `second` 的栈帧。除此之外 `first` 的栈帧没有太多用途，于是 TCO 可以**消除**它。图 17-2 中 `second` 的帧直接带着 `first` 的返回地址 `0x13245267`。

`<<<PAGE 528>>>`

##### 递归时差别很大

上面 `first`/`second` 的例子省掉一帧其实没多大差别。但**尤其在递归时**，避免把这些帧堆在栈上**差别巨大**。经典阶乘函数：

```js
function fact(v) {
    if (v <= 1n) {
        return v;
    }
    return v * fact(v - 1n);
}
console.log(fact(5n)); // 120
```

> [!note] 原文说明
> 上面用 **BigInt** 是为了不受 number 类型容量的限制。

**栈的大小限制了 `fact` 能算多大的阶乘**——起始数字够大时（比如 100000），递归调用的那些栈帧会**撑爆栈**：

```js
console.log(fact(100000n));
// => RangeError: Maximum call stack size exceeded
```

> [!question] 但 `fact` 对自己的调用**不在**尾位置？
> 很接近，但**不是**：调用 `fact` **之后**还要把结果**乘以 `v`** 并返回那个乘积。
>
> 改造成能利用 TCO 很容易——加第二个参数，把乘法挪进去：
> ```js
> function fact(v, current = 1n) {
>     if (v <= 1n) {
>         return current;
>     }
>     return fact(v - 1n, v * current);
> }
> ```
> 现在 `fact` 对自己的调用**处于尾位置**。有 TCO 时，每次自我调用**新调用的栈帧替换掉上一次调用的栈帧**（就像前面 `second` 的帧替换 `first` 的帧），而不是一直压栈直到找到最终结果再全部弹出 ⇒ **栈不再限制 `fact` 能算多大的阶乘**。

> [!danger] 但现实是：只有一个引擎实现 TCO
> 目前只有**一个**主要 JS 引擎实现 TCO：Safari（以及 iOS 上的其他浏览器）里的 **JavaScriptCore**。
> **V8、SpiderMonkey、Chakra 都不支持 TCO**，而且至少 **V8 与 SpiderMonkey 团队目前没有任何计划**。（V8 曾有段时间有**部分**支持，但随着引擎演进而被移除。）
>
> **主要卡点是对栈追踪（stack traces）的影响**：回到前面的 `first`/`second` 例子——假设 `second` 抛了错。由于 TCO 让 `second` 的帧**替换**了 `first` 的帧，栈追踪会**看起来像是 `second` 是在 `first` 被调用的地方被调的**，而不是从 `first` 内部调的。
>
> 解决这个问题有各种办法，也有人提议替代方案（包括**改为可选的、而非自动的** TCO），但目前**没有共识**去推进。也许有一天吧。

> [!note] iOS 上的引擎限制（原文脚注）
> 在 iOS 上，Chrome、Firefox 这类浏览器**无法使用它们惯常的 JS 引擎**，因为非 Apple 应用**不能分配可执行内存**——而 V8 与 SpiderMonkey 的 JIT 编译需要它。（V8 最近推出了"仅解释器"版本，所以 Chrome 可能会开始在 iOS 上用它。）

### OLD HABITS TO NEW

`<<<PAGE 529>>>`

#### 用二进制字面量

```js
const flags = {
    something:       0x01,
    somethingElse:   0x02,
    anotherThing:    0x04,
    yetAnotherThing: 0x08
};
```

```js
const flags = {
    something:       0b00000001,
    somethingElse:   0b00000010,
    anotherThing:    0b00000100,
    yetAnotherThing: 0b00001000
};
```

#### 用新的 Math 函数代替各种数学变通写法

| | 做法 |
|---|---|
| **旧习惯** | 用各种数学变通写法，例如模拟 32 位整数运算，或者用 `value = value < 0 ? Math.ceil(value) : Math.floor(value)` 来截断 |
| **新习惯** | 合适时改用新的 `Math` 函数，如 **`Math.imul`** 或 **`Math.trunc`** |

#### 用空值合并提供默认值

```js
const delay = this.settings.delay || 300;
// or
const delay = this.settings.delay == null ? 300 : this.settings.delay;
```

```js
const delay = this.settings.delay ?? 300;
```

> [!tip] 好处
> 不再让**所有假值**（例如 `0`）都触发默认值。

#### 用可选链代替 `&&` 检查

```js
const element = document.getElementById("optional");
if (element) {
    element.addEventListener("click", function() {
        // ...
    });
}
```

`<<<PAGE 530>>>`

```js
document.getElementById("optional")?.addEventListener("click", function() {
    // ...
});
```

#### 不用 error 时省略 catch 的绑定 `(e)`

```js
try {
    theOperation();
} catch (e) {
    doSomethingElse();
}
```

```js
try {
    theOperation();
} catch {
    doSomethingElse();
}
```

> [!note] 前提
> 使用现代语法（转译，或**只**面向已知支持可选 catch 绑定的环境）。

#### 用幂运算符（`**`）而不是 `Math.pow`

```js
x = Math.pow(y, 32);
```

```js
x = y**32;
```

> [!tip] 两个理由
> 1. **`Math.pow` 可以被覆盖**，而幂运算符不会
> 2. 用幂运算符**不需要**对 `Math` 的标识符查找、也不需要对 `pow` 的属性查找

> [!question] 第 17 章自测
> 1. 为什么需要 **BigInt**？两个主要用例是什么？V8 目前允许的最大位数是多少？
> 2. BigInt 字面量怎么写？支持哪些进制？**不支持**什么记法？
> 3. 为什么 `BigInt(1234567890123456789012345678)` 会得到错值？
> 4. 为什么不能把 BigInt 与 Number 混用？一元 `+` 为什么对 BigInt 不行（与什么有关）？
> 5. BigInt → Number 转换如何做到"不丢精度"？BigInt 有几个零？有没有 `Infinity`/`NaN`？
> 6. `BigInt.asIntN` / `asUintN` 的语义差别？`BigInt.asIntN(16, 100000n)` 是多少、为什么？
> 7. 新的二进制/八进制字面量前缀分别是什么？遗留八进制形式有什么问题？严格模式下如何？
> 8. `Math.expm1` / `Math.log1p` 存在的意义是什么（与精度损失时机有关）？
> 9. 为什么 `-2**2` 是语法错误？TC39 为什么这样决定？应改写成什么？
> 10. `Date.prototype.toString` 在 ES2018 后由哪几部分组成、以什么分隔？
> 11. ES2019 对 `Function.prototype.toString` 做了什么改动？绑定函数返回什么形式？
> 12. 什么是安全整数？`2^53` 为什么**不安全**而 `2^53 – 1` 安全？两个常量分别是什么？
> 13. 判断 `c = a + b` 结果可信需要测哪三个？只测 `c` 够吗？
> 14. `Number.isFinite`/`isNaN` 与全局版本的关键差别是什么？`Number.parseInt === parseInt` 是真是假？
> 15. `Number.EPSILON` 是什么？"machine epsilon" 指什么？
> 16. `Symbol.isConcatSpreadable` 的作用？标准库里哪些对象默认带它？
> 17. `??` 与 `||` 的差别？`??` 相比条件运算符版的优势是什么？是否短路？
> 18. `?.` 的三种形式？被测试的属性是 `null` 时结果是什么？"只在开头用一次"为什么会失败？规则是什么？
> 19. 可选 catch 绑定是哪一年的特性？哪些环境不支持？
> 20. ES2019 在 JSON 方面做了哪两项改动？
> 21. `Symbol.hasInstance` 与 `Symbol.unscopables` 各解决什么问题？`Array.prototype` 的 `Symbol.unscopables` 为什么存在？
> 22. **globalThis** 为什么必要？浏览器与 Node.js 此前各有什么？
> 23. `String.prototype.matchAll` 相比 `exec` 循环的两个优势？
> 24. Annex B 存在的意义是什么？ES2015 对它做了什么？
> 25. `document.all` 的"假值对象"有哪三个特性？规范里对应什么内部槽？
> 26. 什么是尾调用？如何改造 `fact` 使其处于尾位置？为什么你不能依赖 TCO（卡点是什么）？

## 18 Upcoming Class Features

`<<<PAGE 531>>>`

> [!abstract] 本章地图
> - **公有类字段（public class fields）**声明
> - **私有字段**、**私有实例方法与访问器**
> - **静态公有字段**、**静态私有字段**、**静态私有方法**
>
> 这些特性几乎必然会进入 **ES2021**，且已**足够稳定**（或接近稳定），**今天就可以靠转译使用**（某些情况下在现代环境中甚至无需转译）。
>
> 覆盖 p531–p554（书内印刷页 493–516）

### WHAT'S IN THIS CHAPTER?

- Public class fields
- Private class fields, instance methods, and accessors
- Static class fields and private static methods

### PUBLIC AND PRIVATE CLASS FIELDS, METHODS, AND ACCESSORS

ES2015 的 `class` 语法**有意只作为起点**。多个**很可能在 ES2021 被采纳**的提案扩展了它：

- Public field (property) definitions —— 公有字段（属性）定义
- Private fields —— 私有字段
- Private instance methods and accessors —— 私有实例方法与访问器

`<<<PAGE 532>>>`

- Public static fields —— 公有静态字段
- Private static fields —— 私有静态字段
- Private static methods —— 私有静态方法

> [!abstract] 价值
> 它们让本已（对使用构造函数的人）有用的 `class` 语法**明显更有用**，把过去需要"**藏在闭包里**"、"**事后赋值**"、"**在幕后用 WeakMap**"、"**别扭的语法**"等才能完成的任务，变成**简单的语法**；并且**还可能**改善 JS 引擎对结果的优化方式。

##### 提案与阶段（**2020 年初全部处于 Stage 3**）

| 提案 | 链接 |
|---|---|
| Class field declarations for JavaScript（常称"class fields 提案"） | `https://github.com/tc39/proposal-class-fields` |
| Private methods and getter/setters for JavaScript classes | `https://github.com/tc39/proposal-private-methods` |
| Static class features | `https://github.com/tc39/proposal-static-class-features/` |

> [!note] 现状（原文）
> 这些特性**目前已被转译器支持**。处于 **Stage 3** 意味着 JS 引擎正在**原生实现**它们——例如 **private 与 public 字段在 V8 中可用，Chrome 74 及以上默认启用（无需 flag）**。

#### Public Field (Property) Definitions

ES2015 的 class 语法里，能**声明式**定义的只有**构造器、方法、访问器属性**；**数据属性**只能通过赋值**临时**创建，通常（但不总是）在构造器里：

```js
class Example {
    constructor() {
        this.answer = 42;
    }
}
```

class fields 提案加入了**公有字段定义**（本质上就是属性定义）。下面定义的类与上面**完全相同**：

```js
class Example {
    answer = 42;
}
```

> [!abstract] 语法
> 定义就是**属性名**，后跟可选的**等号（`=`）+ 初始化表达式**，以**分号（`;`）**结束。
> 注意：定义中属性名**前面没有 `this.`**。

`<<<PAGE 533>>>`

> [!warning] 不能链式定义
> 多个属性必须**分别**定义；不能像 `var`/`let`/`const` 那样链式：
> ```js
> class Example {
>     answer = 42, question = "...";
>     //         ^--- SyntaxError: Unexpected token, expected ";"
> }
> ```
> 要写成各自独立的一条：
> ```js
> class Example {
>     answer = 42;
>     question = "...";
> }
> ```

初始值**不依赖**构造器参数时，新语法**更简洁**；若**依赖**构造器参数，加上字段定义会**略微啰嗦**（至少目前如此）：

```js
class Example {
    answer;

    constructor(answer) {
        this.answer = answer;
    }
}
```

> [!question] 这个例子里字段定义是多余的，为什么还要有公有属性定义？
> 就"新对象上会有哪些属性"而言，开头的 `answer;` 是**冗余**的——无论如何对象都会有 `answer` 属性。但把公有属性定义加入语言有**好几条理由**：
>
> 1. **提前告诉引擎**对象会有哪些属性 ⇒ 减少对象经历的 **shape 变化**（其属性集合等的变更），改善引擎**快速优化**该对象的能力（见下文插述框）
> 2. 对**人类读者**也有用：提前定义对象的形状，并提供一个**方便书写文档注释**描述这些属性的位置。（记住：**读代码的频率远高于写代码**，多为读者花点力气通常是值得的）
> 3. 为公有属性提供这种语法，是为了与下一节的**私有字段定义**保持**对等（parity）**
> 4. 它为"给属性**应用装饰器**"提供了一个位置——若装饰器提案推进的话

> [!note] "PUBLIC FIELD" 与 "PROPERTY"
> 由于 class fields 提案给语言加入了**私有字段**，而私有字段**不是属性**，所以越来越常见地把"属性与私有字段"统称为 **fields**，进而把属性称为 **public fields**。
> **公有字段仍然是属性**，这只是它们的另一个名字。

##### 初始化器的执行时机

若属性定义**带有初始化器**，该初始化器代码的运行**完全就像它在构造器内部一样**（除了：它**访问不到**构造器的参数，如果有的话）。

- 这意味着：在初始化器里用 `this`，它的值与在构造器里一样——**指向正在被初始化的那个对象**
- 这样创建的实例属性是 **configurable、writable、enumerable** 的，**完全就像**在构造器里通过赋值创建的一样

> [!info] 建议复习原书图表：第 534 页 - 插述框 "THE 'SHAPE' OF AN OBJECT, AND SHAPE CHANGES"
> 对象的 **shape** 是"它具有的字段与属性集合 + 它的原型是什么"。现代 JS 引擎**激进地优化对象**，shape 是其中重要一环；**避免对象的 shape 随时间变化**有助于引擎更高效工作。
> 书中示例：`Example` 的实例刚构造完只有 `a`；之后可能得到 `b`、`c`，**每次**引擎都要调整优化。若你**提前**告诉引擎它会有这些属性（在构造器开头**无条件**赋值，或用属性定义语法声明），引擎就能**一开始一次性**把这些属性考虑进去。

##### 无初始化器 ⇒ 默认值 `undefined`

`<<<PAGE 535>>>`

```js
class Example {
    field;
}
const e = new Example();
console.log("field" in e);   // true
console.log(typeof e.field); // "undefined"
```

> [!warning] 转译提醒（原文）
> class fields 提案**仅处于 Stage 3**，但本节描述的基本特性**早已通过转译被使用**。在 JS 引擎随特性发布之前（**V8 与 SpiderMonkey 已支持**，其他引擎很快会跟上），你需要**转译**才能使用它；当然，取决于目标环境，你可能还需要在相当长一段时间里为支持老引擎而转译。

##### 初始化器中的箭头函数

由于初始化器**就像在构造器内运行**，一些程序员习惯用"**指向箭头函数的属性**"来方便地创建一个**绑定到实例**的函数：

```js
class Example {
   handler = event => {
       event.currentTarget.textContent = this.text;
   };

   constructor(text) {
       this.text = text;
   }

   attachTo(element) {
       element.addEventListener("click", this.handler);
   }
}
```

> [!abstract] 为什么能工作
> 箭头函数**闭包捕获 `this`**；而箭头函数定义处的 `this` 指向**正在被初始化的实例**（就像初始化器在构造器内一样）。

> [!danger] 但有一些反对理由
> 它把 `handler` 放在**实例自身**上，而不是 `Example.prototype` 上，这意味着：
> 1. **测试时难以 mock**——测试框架通常在**原型层面**工作
> 2. **干扰继承**——假如有 `class BetterExample extends Example` 并定义了一个新的/更好的 `handler`，它**无法通过 `super` 访问** `Example` 的版本
>
> **替代做法**：把方法放在**原型**上以便复用（并可能被 mock 用于测试），在需要时/需要处绑定到实例。可以：
> - 在构造器里绑定
> - 在 `attachTo` 方法里绑定
> - 或者……在一个**属性定义的属性初始化器**里绑定！

`<<<PAGE 536>>>`

```js
class Example {
   handler = this.handler.bind(this);

   constructor(text) {
       this.text = text;
   }

   handler(event) {
       event.currentTarget.textContent = this.text;
   }

   attachTo(element) {
       element.addEventListener("click", this.handler);
   }
}
```

> [!tip] 为什么这样可行
> 它取**原型上**的 `handler`，绑定到 `this`，把结果**赋为实例属性**。由于**初始化器在属性创建之前运行**，初始化器里的 `this.handler` 指向的是**原型上**的那个。
> 这个模式足够常见，以至于它是**装饰器的示例用例之一**（通常称为 **`@bound`** 装饰器）。

##### 计算属性名

公有字段的名字**可以是计算出来的**——像在对象字面量里那样用**方括号**包住定义属性键的表达式。当属性键是 **Symbol** 时尤其有用：

```js
const sharedUsefulProperty = Symbol.for("usefulProperty");
class Example {
    [sharedUsefulProperty] = "example";

    show() {
        console.log(this[sharedUsefulProperty]);
    }
}

const ex = new Example();
ex.show(); // "example"
```

##### 初始化顺序

`<<<PAGE 537>>>`

带初始化器的公有字段定义**按源代码顺序**执行，就像它们被写在：

- **基类**：构造器的**最开头**
- **子类**：`super()` 调用**之后**（记住：新实例是由 `super()` 调用创建的，在那之前 `this` 不可访问）

> [!abstract] 顺序的意义
> **后面的属性可以依赖前面的属性**——因为前面的属性会先被创建并初始化。

LISTING 18-1: Public property definition order—property-definition-order.js（原文照录）

```js
function logAndReturn(str) {
    console.log(str);
    return str;
}
class BaseExample {
    baseProp = logAndReturn("baseProp");
    constructor() {
        console.log("BaseExample");
    }
}
class SubExample extends BaseExample {
    subProp1 = logAndReturn("example");
    subProp2 = logAndReturn(this.subProp1.toUpperCase());
    constructor() {
        console.log("SubExample before super()");
    super();
        console.log("SubExample after super()");
        console.log(`this.subProp1 = ${this.subProp1}`);
        console.log(`this.subProp2 = ${this.subProp2}`);
    }
}
new SubExample();
```

输出：

```
SubExample before super()
baseProp
BaseExample
example
EXAMPLE
SubExample after super()
this.subProp1 = example
this.subProp2 = EXAMPLE
```

> [!warning] 原文笔误
> 该清单标题原文写作 **"LISTING 18.1"**（用的是点号，本章其余清单均为 "LISTING 18-2" 这种连字符形式）；另 `super();` 一行的**缩进**与同块其他语句不一致（少了 4 个空格）。代码语义不受影响。

#### Private Fields

`[[私有字段]]`

class fields 提案还给 class 语法加入了**私有字段**。私有字段与对象属性（公有字段）在若干方面不同，**关键区别**是：顾名思义，**只有类内部的代码**能访问该类的私有字段。

LISTING 18-2: Simple private fields example—private-fields.js（原文照录）

`<<<PAGE 538>>>`

```js
class Counter {
    #value;

    constructor(start = 0) {
        this.#value = start;
    }

    increment() {
        return ++this.#value;
    }

    get value() {
        return this.#value;
    }
}
const c = new Counter();
console.log(c.value); // 0
c.increment();
console.log(c.value); // 1
// console.log(c.#value); // Would be a SyntaxError
```

> [!abstract] 示例要点
> - 定义私有字段的方式**与定义公有字段相同**，只需给它一个**以井号（`#`）开头**的名字来标记私有。这个（`#value` 部分）叫做**私有标识符（private identifier）**
> - 访问该字段时，在访问器表达式里用它的私有标识符：`this.#value`
> - **`Counter` 类定义之外**的代码**无法**访问该字段，而且是**语法错误**、不是求值错误（多数情况下如此）——也就是说，这是那种**友好的、主动的、在解析代码时就发生**的错误，而不是稍后运行代码时才发生 ⇒ **你能及早发现**

> [!note] 转译插件（原文）
> 你可能需要转译器（及相应插件）来运行该示例。Babel v7 的插件是 **`@babel/plugin-proposal-class-properties`**。

##### 私有字段与属性的关键差别

| # | 差别 |
|---|---|
| 1 | 私有字段**只能**通过私有字段定义创建；**不能**通过赋值或 `defineProperty`/`defineProperties` 临时创建。试图使用一个**未定义**的私有字段是**语法错误** |
| 2 | 你在代码里写的私有标识符（如 `#value`）**并不是**该字段的真实名字（尽管它是你在代码里用的名字）。引擎在底层给该字段分配一个**全局唯一的名字**，叫做 **Private Name**，**你永远看不到**它。私有标识符实际上是**类定义作用域中的一个常量**，其值为那个 Private Name。访问字段时（如 `this.#value`），在当前作用域**查找**私有标识符 `#value` 的值，再用得到的 Private Name 去对象里找该字段。（**对比**：属性名——你在代码里写的就是该属性的**真实**名字） |
| 3 | 私有字段**与对象属性分开存储**，位于对象上一个名为 **`[[PrivateFieldValues]]`** 的内部槽中——在规范里它是一个**名字/值对的列表**（当然引擎可以自由优化，因为你永远看不到这个列表）。其中的名字是 **Private Name**，不是私有标识符 |
| 4 | 私有字段**不能从对象上移除**。对它用 `delete` 运算符是**语法错误**（毕竟 `delete` 删的是属性，而私有字段不是属性），而且**没有**对应的删除手段。这一点加上"必须用字段定义来定义私有字段"意味着：**类内可用的私有字段集合是固定的、永不变化**（因而**高度可优化**） |
| 5 | 私有字段**无法通过反射访问**。它们不是属性，所以 `Object.getOwnPropertyNames`、`Reflect.ownKeys` 这类**面向属性**的方法都不适用；`Object`/`Reflect` 上**也没有**任何让你可以访问它们的新方法 |
| 6 | 私有字段**不能用方括号记法**访问（`this["#value"]` 不起作用）；事实上**根本没有**动态访问它们的机制。名字**必须用字面形式**书写。（后续提案可能改变这一点） |

`<<<PAGE 539>>>`

| # | 差别（续） |
|---|---|
| 7 | 私有字段**在子类中不可访问**。若类 `A` 定义了私有字段，**只有 `A` 中的代码**能访问它；若 `class B extends A`，**`B` 中的代码不能**访问 `A` 的私有字段。这是"私有标识符属于**类作用域**"的自然结果：它在子类里**不在作用域内**，所以你无法使用。（后面关于**嵌套类**会讲到一个细节） |
| 8 | 承接上一点：类 `A` 与类 `B` **完全可以**各有一个同名私有标识符（比如都叫 `#value`）的私有字段。这两个字段**完全独立**，因为它们各自会得到**自己的 Private Name**，而私有标识符是**用各自类的作用域**解析到 Private Name 的。`A` 的代码里的 `#value` 指 `A` 的私有字段，`B` 的代码里的 `#value` 指 `B` 的私有字段 |

##### 私有标识符如何解析为 Private Name

回忆第 2 章中变量（与常量）所存储的**环境对象（environment object）**。私有标识符存储在一个类似的对象里，叫做 **private name environment（私有名环境）**。

> [!info] 建议复习原书图表：第 540 页 - 图 18-1
> 图 18-1 展示四者的关系：**私有标识符 → private name environment → Private Name → 类实例**。
> 图中以 `++this.#value` 为例给出引擎的 4 步：① 从当前函数的 `[[PrivateNameEnvironment]]` 链接取得 **PNE**；② 在 PNE 中查找 `#value`，得到 **PrivateName5536**；③ 用 PrivateName5536 从对象的 `[[PrivateFieldValues]]` 列表里取到字段值 **0**；④ 自增后写回该列表项（变成 **1**）。
> 图的另一半说明了 PNE 是怎么来的：**解析类定义时创建 PNE 条目、解析函数时创建函数对象并通过 `[[PrivateNameEnvironment]]` 链接回 PNE**。

> [!abstract] 词法作用域 ⇒ 嵌套类可以访问外层类的私有字段
> 由于私有标识符是**词法作用域**的（标识符 → Private Name 的解析**基于作用域**），若有**嵌套类**（类里的类），**内部类可以访问外部类的私有字段**。见 Listing 18-3。

LISTING 18-3: Private fields in nested classes—private-fields-in-nested-classes.js（原文照录）

```js
class Outer {
    #outerField;
    constructor(value) {
        this.#outerField = value;
    }
    static createInner() {
        return class Inner {
            #innerField;
            constructor(value) {
                this.#innerField = value;
            }
            access(o) {
                console.log(`this.#innerField = ${this.#innerField}`);
                // Works, because #outerField is in scope:
                console.log(`o.#outerField = ${o.#outerField}`);
            }
        };
    }
}
```

`<<<PAGE 541>>>`

```js
const Inner = Outer.createInner();
const o = new Outer(1);
const i = new Inner(2);
i.access(o);
// =>
// this.#innerField = 2
// o.#outerField = 1
```

> [!abstract] 原因
> `Inner` 中的代码能看到 `Outer` 中的私有字段，因为 **`Inner` 定义在 `Outer` 之内**——即**普通的（词法）作用域规则**适用于私有标识符（`#outerField`）。

##### 同一个类定义被求值多次 ⇒ 两份拷贝互不相通

这种**基于作用域**的解析确保了私有标识符**与定义它的类紧密绑定**。即便你**多次求值同一个类定义**、得到**两份类的拷贝**，其中一份的私有字段**也不能**被另一份访问——因为一份类作用域里的私有标识符所具有的 **Private Name 值**与另一份里的**不同**。

这就像"一个函数返回另一个闭包捕获某个变量/常量的函数"：

```js
let nextId = 0;
function outer() {
    const id = ++nextId;
    return function inner() {
        return id;
    };
}
const f1 = outer();
const f2 = outer();
```

两个 `inner`（`f1` 与 `f2`）都闭包捕获了一个叫 `id` 的常量，但**那两个常量彼此独立、值不同**。**私有标识符完全同理。**

> [!note] 什么情况下会出现多份拷贝
> - 在**多个 realm** 里加载同一个类（例如主窗口与 iframe 各一份），然后在两者之间交换数据
> - **同一个 realm 内**也可能有多份拷贝——**只要把类定义求值多次**即可（就像上面那个例子把内层函数定义求值了多次）

LISTING 18-4: Private fields in class copies—private-fields-in-class-copies.js（原文照录）

`<<<PAGE 542>>>`

```js
function makeCounterClass() {
    return class Counter {
        #value;

        constructor(start = 0) {
            this.#value = start;
        }

        increment() {
            return ++this.#value;
        }

        get value() {
            return this.#value;
        }

        static show(counter) {
            console.log(`counter.#value = ${counter.#value}`);
        }
    };
}

const Counter1 = makeCounterClass();
const Counter2 = makeCounterClass();

const c = new Counter1();
c.increment();
Counter1.show(c);   // "counter.#value = 1"
Counter2.show(c);   // TypeError: Cannot read private member #value from an
                    // object whose class did not declare it
```

> [!note] 错误信息（原文）
> 具体错误**因 JS 引擎或所用转译器而异**。另一种版本是 `"TypeError: attempted to get private field on non-instance."`

> [!abstract] 访问私有字段失败的**两种**方式
> 1. 私有标识符**在使用它的作用域中未定义** ⇒ 友好的**早期语法错误**（前面 Listing 18-2 里被注释掉的那行 `c.#value` 就是这种情况）
> 2. 私有标识符**在使用它的作用域中已定义**，但它的 **Private Name 值**被用在一个**没有**该 Private Name 私有字段的对象上（`Counter1` / `Counter2` 就是这种情况）

##### 深入：两步机制的模拟（Listing 18-5）

LISTING 18-5: Private fields in class copies with emulation—private-fields-in-class-copies-emulated.js（原文照录）

`<<<PAGE 543>>>`

```js
// ==== Start: Code to emulate specification operations ====

// The names of the operations (NewPrivateName, PrivateFieldFind,
// PrivateFieldGet, and PrivateFieldFind) and their parameters
//  (description, P, O, value) are from the spec.

// Creates a new Private Name with the given description.
// Private Names aren't described as objects in the spec, but it's
// convenient to use an object in this emulation.
function NewPrivateName(description) {
    return {description};
}

// Finds the given private field in the given object.
// P = the private name, O = the object.
function PrivateFieldFind(P, O) {
    const privateFieldValues = O["[[PrivateFieldValues]]"];
    const field = privateFieldValues.find(entry => entry["[[PrivateName]]"] === P);
    return field;
}

// Adds a new private field to an object (only possible during initial
// construction). P = the private name, O = the object, value = the value.
function PrivateFieldAdd(P, O, value) {
    if (PrivateFieldFind(P, O)) {
        throw new TypeError(`Field ${P.description} already defined for object`);
    }
    const field = {
        "[[PrivateName]]": P,
        "[[PrivateFieldValue]]": value
    };
    O["[[PrivateFieldValues]]"].push(field);
    return value;
}

// Gets the value of the given private field of the given object.
// P = the private name, O = the object.
function PrivateFieldGet(P, O) {
    const field = PrivateFieldFind(P, O);
    if (!field) {
        throw new TypeError(
            `Cannot read private member ${P.description} from an object ` +
            `whose class did not declare it`
        );
    }
    return field["[[PrivateFieldValue]]"];
}

// Sets the value of the given private field of the given object.
// P = the private name, O = the object, value = the value.
function PrivateFieldSet(P, O, value) {
    const field = PrivateFieldFind(P, O);
    if (!field) {
        throw new TypeError(
            `Cannot write private member ${P.description} to an object ` +
            `whose class did not declare it`
        );
    }
    field["[[PrivateFieldValue]]"] = value;
    return value;
}

// ==== END: Code to emulate specification operations ====
```

`<<<PAGE 544>>>`

```js
// Here's the code from private-fields-in-class-copies.js, updated to use the
// "spec" code above to emulate the private fields, to show approximately how
// they work under the covers.
function makeCounterClass() {
    // These next two lines emulate what the JavaScript engine does when it
    // starts processing the `class` definition:
    // 1. Creating the private name environment and linking it to the `class`
    //    definition (in this code, the "link" is that code in the class closes
    //    over the `privateNameEnvironment` constant).
    // 2. Doing the once-per-class part of the `#value;` definition: Creating
    //    the Private Name for the private name identifier and storing it in the
    //    private name environment.
    const privateNameEnvironment = new Map();
    privateNameEnvironment.set("#value", NewPrivateName("#value"));
    return class Counter {
        // Original code: #value;

        constructor(start = 0) {
            // Emulates the part of object construction that creates the
            // [[PrivateFieldValues]] internal slot.
            this["[[PrivateFieldValues]]"] = [];

            // Emulates the per-object part of the `#value;` definition
            PrivateFieldAdd(privateNameEnvironment.get("#value"), this, undefined);

            // Original code: this.#value = start;
            PrivateFieldSet(privateNameEnvironment.get("#value"), this, start);
        }

        increment() {
            // Original code: return ++this.#value;
            const privateName = privateNameEnvironment.get("#value");
            const temp = PrivateFieldGet(privateName, this);
            return PrivateFieldSet(privateName, this, temp + 1);
        }

        get value() {
            // Original code: return this.#value;
            return PrivateFieldGet(privateNameEnvironment.get("#value"), this);
        }

        static show(counter) {
            // Original code: console.log(`counter.#value = ${counter.#value}`);
            const value =
                PrivateFieldGet(privateNameEnvironment.get("#value"), counter);
            console.log(`counter.#value = ${value}`);
        }
    };
}

const Counter1 = makeCounterClass();
const Counter2 = makeCounterClass();

const c = new Counter1();
c.increment();
Counter1.show(c);   // "counter.#value = 1"
Counter2.show(c);   // TypeError: attempted to get private field on non-instance
```

> [!warning] 原文说明
> 这段模拟**纯粹是为了帮助你理解私有字段如何工作**；它**不是** polyfill，也远不是。

#### Private Instance Methods and Accessors

`<<<PAGE 545>>>`

"Private methods and getter/setters for JavaScript classes" 提案**建立在** class fields 提案的私有机制之上，为 class 语法加入（正如其名）**私有方法与访问器**。

##### Private Methods

定义私有方法只需在方法名**前面加 `#`**。

LISTING 18-6: Private methods—private-methods.js（原文照录）

```js
class Example {
    #value;
    #x;
    #y;

    constructor(x, y) {
        this.#x = x;
        this.#y = y;
        this.#calculate();
    }

    #calculate() {
        // Imagine an expensive operation here...
        this.#value = this.#x * this.#y;
    }

    get x() {
        return this.#x;
    }
    set x(x) {
        this.#x = x;
        this.#calculate();
    }

    get y() {
        return this.#y;
    }
    set y(y) {
        this.#y = y;
        this.#calculate();
    }

    get value() {
        return this.#value;
    }
}

const ex = new Example(21, 2);
console.log(`ex.value = ${ex.value}`); // 42
// This would be a syntax error:
//ex.#calculate();
```

> [!abstract] 与私有字段的**相同**与**不同**
> - **相同**：私有方法**必须**在 class 结构里定义，不能像公有原型方法那样事后添加（例如 `MyClass.prototype.newMethod = function() {...}`）；方法标识符（`#calculate`）也是**词法作用域**的
> - **不同**：私有方法**不存储在实例（对象）自身**上，而是在**各对象（类的实例）之间共享**。这意味着上例的 `#calculate` **不等于**"定义一个私有字段并把一个函数赋给它"——后者会为**每个实例创建一个新函数**，而不是在各实例间共享同一个
>
> 你可能会以为私有方法会被放到类的原型对象（`MyClass.prototype`）上——**但那不是**它们在实例间共享的方式。具体的共享机制在本书写作与提案被采纳之间**可能略有变化**，所以此处不宜深入；关键 takeaway 是：**它们与类的实例绑定，但在实例之间共享**。

> [!info] 建议复习原书图表：第 546 页 - 插述框 "HOW PRIVATE METHODS ARE LINKED TO OBJECTS"
> 与私有字段一样，私有方法的私有标识符是词法作用域的，其值是一个 **Private Name**。但这里的 Private Name **不只是列表中的一个键**——它**直接持有该方法**。
> 引擎：在 private name environment 里查私有标识符 ⇒ 得到 Private Name ⇒ **直接从该 Private Name 取到方法**。
>
> 如果引擎只做这些，那你就能从**任何**对象上"取到"该私有方法（`x.#privateMethod`，`x` 是**任何东西**都行，哪怕它不是该类的实例），因为方法是 `#privateMethod` 所解析到的 Private Name 的一部分。那样至少会**令人困惑**，而且**限制**语言的进一步增强。
>
> 所以规范有一个**显式检查**确保你"从"其取方法的那个实例**确实**应当拥有该方法：
> - 每个私有方法都有一个内部字段 **`[[Brand]]`**，即它所属类的 **brand**
> - 实例则有一份 **`[[PrivateBrands]]`** 列表，记录它属于哪些类
> - 允许代码从实例取私有方法之前，引擎会确认该方法的 `[[Brand]]` **在**该实例的 `[[PrivateBrands]]` 列表上
>
> 当然这是**规范机制**——只要外部结果与规范一致，引擎可以自由优化。该机制在提案被采纳前**可能改变**（存在多种达成同一结果的途径），但"**私有方法在实例之间共享**"这一事实**不会**改变。

##### 私有方法可以用任意 `this` 调用

`<<<PAGE 546>>>`

私有方法可以像任何其他方法一样**用任意 `this` 值**调用——`this` **不必**指向该方法所属类的实例。例如可以把一个私有方法用作 **DOM 事件处理器**：

```js
class Example {
    constructor(element) {
        element.addEventListener("click", this.#clickHandler);
    }

    #clickHandler(event) {
        // Because of how it was hooked up, `this` here is the DOM element
        // this method was attached to as an event handler
        console.log(`Clicked, element's contents are: ${this.textContent}`);
    }
}
```

> [!tip] 但常见需求是"绑定到实例"
> 通常你仍希望把方法**绑定到类的实例**，以便访问实例的属性、字段与其他方法。（否则你就该定义**静态私有方法**——见后文。）
>
> 对**公有**方法，你可能用过下面这种模式：
> ```js
> class Example {
>     clickHandler = this.clickHandler.bind(this);
>
>     constructor(element) {
>         element.addEventListener("click", this.clickHandler);
>     }
>
>     clickHandler(event) {
>         // ...
>     }
> }
> ```
> 或者在构造器里做：
> ```js
> class Example {
>     constructor(element) {
>         this.clickHandler = this.clickHandler.bind(this);
>         element.addEventListener("click", this.clickHandler);
>     }
>
>     clickHandler(event) {
>         // ...
>     }
> }
> ```
> 两种情况都是：从实例读 `clickHandler`（实例尚无该自有属性 ⇒ 从**原型**取到）⇒ 为它创建**绑定函数** ⇒ 把它作为**自有属性**赋回实例。
>
> **私有方法不能用同名做到**（私有字段与私有方法**不能同名**——见下文插述框；而且你**不能**给私有方法赋值，好像它是字段/属性一样）。但你可以**另定义一个私有字段**来存放这个绑定函数：

`<<<PAGE 548>>>`

```js
class Example {
    #boundClickHandler = this.#clickHandler.bind(this);

    constructor(element) {
        element.addEventListener("click", this.#boundClickHandler);
    }

    #clickHandler(event) {
        // ...
    }
}
```

或者（同样地）在构造器里做——不过你**仍然需要**那个字段定义，所以像上例那样把初始化器写在它上面是合理的：

```js
class Example {
    #boundClickHandler;

    constructor(element) {
        this.#boundClickHandler = this.#clickHandler.bind(this);
        element.addEventListener("click", this.#boundClickHandler);
    }

    #clickHandler(event) {
        // ...
    }
}
```

> [!tip] 什么时候不值得绑
> 如果像上例那样**只用一次**这个绑定函数，就没必要在定义（或构造器）里绑定——直接在 `addEventListener` 调用处绑定即可。但如果你要**多次**使用这个绑定函数，**绑一次再复用**就很有用。

> [!warning] PRIVATE IDENTIFIERS MUST BE UNIQUE IN THE CLASS
> 一个私有方法与一个私有字段**不能**有相同的标识符。下面这样是**无效的**：
> ```js
> // INCORRECT
> class Example {
>    #a;
>
>    #a() { // SyntaxError: Duplicate private element
>        // ...
>    }
> }
> ```
> 虽然有些语言允许这么做，但真这么做会**令人困惑**——**JavaScript 不允许**。
> 事实上本章学到的**所有私有特性都遵循同一规则**：**同一个类里不能有两个不同的类元素**（例如一个私有字段与一个私有方法）使用**同一个私有标识符**。
> 在底层，这是因为**所有私有标识符共享同一个 private name environment**。

##### Private Accessors

`<<<PAGE 549>>>`

私有访问器的工作方式**与私有方法完全一样**：用私有标识符命名，**只有类内的代码**能访问它们。

```js
class Example {
    #cappedValue;

    constructor(value) {
        // Saving the value via the accessor's setter
        this.#value = value;
    }

    get #value() {
        return this.#cappedValue;
    }
    set #value(value) {
        this.#cappedValue = value.toUpperCase();
    }

    show() {
        console.log(`this.#value = ${this.#value}`);
    }

    update(value) {
        this.#value = value;
    }
}

const ex = new Example("a");
ex.show(); // "this.#value = A"
ex.update("b")
ex.show(); // "this.#value = B"
// ex.#value = "c"; // Would be a SyntaxError, `#value` is private
```

> [!warning] 原文笔误
> 上面 `ex.update("b")` 一行**缺少分号**。

> [!abstract] 用途与共享
> 私有访问器对**调试、监控变更**等很有用。与私有方法一样（并且**通过同样的机制**），访问器函数**在各实例之间共享**。

#### Public Static Fields, Private Static Fields, and Private Static Methods

ES2015 的 class 语法只有**一个**静态特性：**公有静态方法**（挂在类构造器而非实例原型上的方法）。**"Static class features" 提案**建立在 class fields 与 private methods 提案之上，把特性网格补齐为：**静态字段、私有静态字段、私有静态方法**。

##### Public Static Fields

`<<<PAGE 550>>>`

公有静态字段**在类构造器上创建属性**。想这么做并不罕见，但在 ES2015 的 class 语法里你只能**事后**做。例如你在写一个类，有几个"标准"实例希望代码复用，可以**在 class 结构之后**给类赋上这些属性：

```js
class Thingy {
    constructor(label) {
        this.label = label;
    }
}
Thingy.standardThingy = new Thingy("A standard Thingy");
Thingy.anotherStandardThingy = new Thingy("Another standard Thingy");

console.log(Thingy.standardThingy.label);        // "A standard Thingy"
console.log(Thingy.anotherStandardThingy.label); // "Another standard Thingy"
```

有了 "Static class features" 提案的新语法，可以**声明式**地做，用 **`static`** 关键字：

```js
class Thingy {
    static standardThingy = new Thingy("A standard Thingy");
    static anotherStandardThingy = new Thingy("Another standard Thingy");

    constructor(label) {
        this.label = label;
    }
}

console.log(Thingy.standardThingy.label);        // "A standard Thingy"
console.log(Thingy.anotherStandardThingy.label); // "Another standard Thingy"
```

> [!abstract] 两个要点
> 1. 公有字段**按源代码顺序初始化**，所以**后面的字段**的初始化器**可以引用前面的字段**：
>    ```js
>    class Thingy {
>        static standardThingy = new Thingy("A standard Thingy");
>        static anotherStandardThingy = new Thingy(
>            Thingy.standardThingy.label.replace("A", "Another")
>        );
>
>        constructor(label) {
>            this.label = label;
>        }
>    }
>
>    console.log(Thingy.standardThingy.label);        // "A standard Thingy"
>    console.log(Thingy.anotherStandardThingy.label); // "Another standard Thingy"
>    ```
>    （反过来**不行**：前面的字段的初始化器引用后面的字段会得到 `undefined`，因为那个属性还不存在。）
> 2. 用新语法时，静态字段的初始化器**能访问该类的私有特性**。若你**事后**把它加到类构造器上，就**没有**这个访问权——因为那段代码不在 private name environment 所附着那个类作用域内。

##### Private Static Fields

`<<<PAGE 551>>>`

定义私有静态字段的方式——不出所料——就是**像定义公有静态字段那样定义，但用私有标识符命名**。例如你在写一个"根据构造器收到的参数值**复用实例**"的类，可以把已知实例的缓存放在一个私有静态字段上：

```js
class Example {
    static #cache = new WeakMap();

    constructor(thingy) {
        const cache = Example.#cache;
        const previous = cache.get(thingy);
        if (previous) {
            return previous;
        }
        cache.set(thingy, this);
    }
}

const obj1 = {};
const e1 = new Example(obj1);
const e1again = new Example(obj1);
console.log(e1 === e1again); // true, the same instance was returned
const obj2 = {};
const e2 = new Example(obj2);
console.log(e1 === e2);      // false, a new instance was created
```

> [!tip] 为什么用 **WeakMap**
> 用 `new WeakMap()` 做缓存，键（`thingy`）**不会**因为被缓存而常驻内存——与第 12 章的用法一致。

##### Private Static Methods

最后补齐：还可以定义**与类构造器相关联**（而非与实例相关联）的**静态私有方法**，用于**不需要操作 `this`** 的私有工具方法：

```js
class Example {
    static #log(...msgs) {
        console.log(`${new Date().toISOString()}:`, ...msgs);
    }
    constructor(a) {
        Example.#log("Initializing instance, a =", a);
    }
}

const e = new Example("one");
// => "2018-12-20T14:03:12.302Z: Initializing instance, a = one"
```

> [!warning] 必须通过构造器访问
> 与 ES2015 的公有静态方法一样，你必须**通过构造器**访问它们（即 **`Example.#log`**，而不是光写 `#log`），因为它们**关联到类构造器**上。
> （可能有**后续提案**为私有方法补充"**类作用域的独立工具函数**"——你可以直接调用它们。）

### OLD HABITS TO NEW

`<<<PAGE 552>>>`

#### 用属性定义代替在构造器里创建属性（合适时）

```js
class Example {
    constructor() {
        this.created = new Date();
    }
}
```

```js
class Example {
    created = new Date();
}
```

> [!abstract] 三条理由
> 最小化类 **shape 的变化**、更**简洁**、并且可以在需要时给它们**应用装饰器**。

#### 用私有字段代替前缀（合适时）

```js
let nextExampleId = 1;
class Example {
    constructor() {
        this._id = ++nextExampleId;
    }
    get id() {
        return this._id;
    }
}
```

```js
let nextExampleId = 1;
class Example {
    #id = ++nextExampleId;
    get id() {
        return this.#id;
    }
}
```

#### 用私有方法代替类外的函数来做私有操作

`<<<PAGE 553>>>`

```js
// (The wrapper function isn't needed if this is module code; module
// privacy is usually sufficient)
const Example = (() => {
    // (Pretend it uses lots of stuff from Example, not just two things)
    function expensivePrivateCalculation(ex) {
        return ex._a + ex._b;
    }
    return class Example {
        constructor(a, b) {
            this._a = a;
            this._b = b;
            this._c = null;
        }
        get a() {
            return this._a;
        }
        set a(value) {
            this._a = value;
            this._c = null;
        }
        get b() {
            return this._b;
        }
        set b(value) {
            this._b = value;
            this._c = null;
        }
        get c() {
            if (this._c === null) {
                this._c = expensivePrivateCalculation(this);
            }
            return this._c;
        }
    };
})();
const ex = new Example(1, 2);
console.log(ex.c); // 3
```

改用**私有方法**（这个例子也可以用私有字段，但这里没用，以免把两件事混在一起）：

```js
class Example {
    constructor(a, b) {
        this._a = a;
        this._b = b;
        this._c = null;
    }
    // (Pretend it uses lots of stuff from `this`, not just two things)
    #expensivePrivateCalculation() {
        return this._a + this._b;
    }
    get a() {
        return this._a;
    }
    set a(value) {
        this._a = value;
        this._c = null;
    }
```

`<<<PAGE 554>>>`

```js
    get b() {
        return this._b;
    }
    set b(value) {
        this._b = value;
        this._c = null;
    }
    get c() {
        if (this._c === null) {
            this._c = this.#expensivePrivateCalculation();
        }
        return this._c;
    }
}
const ex = new Example(1, 2);
console.log(ex.c); // 3
```

> [!tip] 更进一步：连私有字段一起用
> 话说回来，你大概也会想**顺便用上私有字段**：
> ```js
> class Example {
>     #a;
>     #b;
>     #c = null;
>
>     constructor(a, b) {
>         this.#a = a;
>         this.#b = b;
>     }
>     // (Pretend it uses lots of stuff from `this`, not just two things)
>     #expensivePrivateCalculation() {
>         return this.#a + this.#b;
>     }
>     get a() {
>         return this.#a;
>     }
>     set a(value) {
>         this.#a = value;
>         this.#c = null;
>     }
>     get b() {
>         return this.#b;
>     }
>     set b(value) {
>         this.#b = value;
>         this.#c = null;
>     }
>     get c() {
>         if (this.#c === null) {
>             this.#c = this.#expensivePrivateCalculation();
>         }
>         return this.#c;
>     }
> }
> const ex = new Example(1, 2);
> console.log(ex.c); // 3
> ```

> [!question] 第 18 章自测
> 1. 本章涉及哪几个提案？2020 年初它们处于什么阶段？Babel v7 的插件叫什么？哪个浏览器版本原生支持了字段？
> 2. 公有字段定义怎么写？为什么**不能**链式？为什么"新语法在某些场合反而更啰嗦"却仍值得用（四条理由）？
> 3. "public field" 与 "property" 的关系是什么？
> 4. 字段初始化器的执行时机？基类和子类分别"相当于写在哪"？为什么后面的字段能依赖前面的？
> 5. 对象的 **shape** 是什么？为什么提前声明属性能帮助引擎优化？
> 6. 用箭头函数做初始化器来绑定 `this` 有什么**两条**反对理由？替代写法是什么、为什么可行？
> 7. 私有字段怎么定义与访问？类外访问是什么类型的错误（时机）？
> 8. 私有字段与属性的**八条**差别分别是什么？
> 9. 私有标识符与 **Private Name** 的关系？私有字段存在对象的哪个内部槽里？
> 10. 为什么私有字段**在子类中不可访问**？为什么两个类可以有同名的 `#value`？
> 11. 嵌套类为什么能访问外层类的私有字段？
> 12. 同一个类定义被求值两次会怎样？访问私有字段失败的**两种方式**分别是什么？
> 13. 私有方法与私有字段在**存储/共享**上的关键差别是什么？`[[Brand]]` 与 `[[PrivateBrands]]` 解决什么问题？
> 14. 私有方法为什么"可以用任意 `this` 调用"？想把私有方法绑到实例该怎么做（两种写法）？
> 15. 为什么私有字段与私有方法**不能同名**？底层原因是什么？
> 16. 私有访问器怎么写？访问器函数在实例间如何共享？
> 17. 公有静态字段的初始化顺序？"前面的引用后面的"会得到什么？为什么静态字段初始化器**能**访问类的私有特性？
> 18. 私有静态字段的典型用途（书中例子）？为什么用 `WeakMap`？
> 19. 静态私有方法必须通过什么访问？为什么？

## 19 A Look Ahead . . .

`<<<PAGE 555>>>`

> [!abstract] 本章地图（写作时处于 **Stage 3** 的提案）
> - **顶层await** Top-Level await
> - **WeakRef** 与**清理回调（cleanup callbacks / finalizers）**
> - **RegExp match indices**（匹配索引）
> - **`String.prototype.replaceAll`**
> - **`Atomics.asyncWait`**
> - 各种语法改动（**数值分隔符**、**hashbang**）
> - **遗留的、已废弃的 RegExp 特性**
>
> 覆盖 p555–p576（书内印刷页 517–538）

### WHAT'S IN THIS CHAPTER?

- Top-Level await
- WeakRefs and cleanup callbacks
- RegExp match indices
- `String.prototype.replaceAll`
- `Atomics.asyncWait`
- Various syntax changes
- Legacy deprecated RegExp features
- Thank you!

> [!warning] STAGE 3 PROPOSALS MAY CHANGE
> **记住：Stage 3 的特性在完成之前仍可能变化，极少数情况下可能永远不会完成。**
> 本章讲的是它们在 **2020 年初**的样子，之后可能改变。请以各提案的 GitHub 仓库（以及 `https://thenewtoys.dev`）为准获取最新信息。
>
> 本章涵盖**大部分**进行中的特性，但有些已在别处讲过：
> - 几个即将到来的 promise 工具特性 —— 第 8 章
> - `import.meta` —— 第 13 章
> - 公有/私有类字段、私有方法与访问器（含静态的）—— 第 18 章

> [!note] 为什么没有 Decorators
> 有些读者可能会惊讶本章**没有**装饰器。装饰器在提案流程里已经待了一段时间，某个版本通过转译器与 TypeScript **被广泛使用**。但提案**仍处于 Stage 2**，并且已历经**三次重大修订**，第三版（"Static Decorators"）的初始版本在推进前**仍可能大幅变化**——因此它太不稳定，不适合在本章讲述。

### TOP-LEVEL AWAIT（**顶层await**）

Top-Level Await 提案（**2020 年初处于 Stage 3**）将使**在模块的顶层使用 `await`** 成为可能。

#### Overview and Use Cases

第 9 章讲过：在 `async` 函数里可以用 `await` 等一个 promise 落定再继续函数逻辑。Top-Level Await 提案把这一点带到了**模块**——允许**模块顶层代码**等一个 promise 落定后再继续。

先简要回顾 `await` 在 async 函数里如何工作。考虑这个 `fetchJSON` 函数：

```js
function fetchJSON(url, options) {
    const response = await fetch(url, options);
    if (!response.ok) {
        throw new Error("HTTP error " + response.status);
    }
    return response.json();
}
```

> [!warning] 原文笔误
> 上面这个函数**缺少 `async` 关键字**——含有 `await` 的函数必须是 `async function fetchJSON(url, options) {`。原文此处应为笔误（后文说"当你调用 `fetchJSON`……`fetchJSON` 等待该 promise"正是 async 函数的行为）。

调用 `fetchJSON` 时，函数里的代码**同步**运行到（含）对 `fetch` 的调用，`fetch` 返回一个 promise。`fetchJSON` **await** 该 promise ⇒ **挂起 `fetchJSON` 的执行**，并返回一个**新的 promise**。等 `fetch` 的 promise 落定后，`fetchJSON` 里的逻辑继续，最终使它返回的那个 promise 落定。

> [!abstract] 模块里的顶层 await 本质相同
> 当**模块体被求值**时，它一直运行到 await 某个 promise；然后它的执行被**挂起**，等该 promise 落定后**恢复**。
> 粗略地说：**对模块求值返回的是"其导出的一个 promise"**，而不是直接返回导出——**就像 async 函数返回"其返回值的一个 promise"**一样。
>
> 想用 `fetchJSON` 返回的数据的任何代码，都得等 `fetchJSON` 的 promise 落定。**概念上**，模块里的顶层 await 完全一样：想用该模块导出的任何东西，都得等模块的 promise 落定。
> 只不过在模块的情况下，等待模块 promise 的**不是你的代码**（至少不直接是），而是**宿主环境的模块加载器**（例如浏览器或 Node.js）。**模块加载器会等一个模块的 promise 落定，然后才完成加载任何依赖它的模块。**

##### 什么时候需要顶层 await？

通用答案是：**只要你的模块的导出在"模块异步加载的某个东西"可用之前没有意义**。具体看两个例子：

**① 从动态加载的模块导入**

若你的模块从"通过调用 `import()` 动态加载"的模块导入东西（第 13 章），且你需要那些导入的东西**先到位**才能让导出可用，就可以 await `import()` 的 promise。提案给了一个很好的例子：**根据当前浏览器语言加载本地化信息**：

```js
const strings = await import(`./i18n/${navigator.language}.js`);
```

> [!abstract] 假设
> 假设上面这行出现在一个模块里，该模块导出一个**同步**使用 `strings` 里数据的翻译函数。那个函数在拿到 `strings` 之前没法使用，所以"在拿到之前阻止模块加载完成"是合理的。

`<<<PAGE 557>>>`

> [!tip] 等待的不必是 `import()`——**任何 promise 都行**
> 例如字符串来自数据库（Node.js 模块）：
> ```js
> const strings = await getStringsFromDatabase(languageToUse);
> ```

**② 用 `import()` + await 回退到备用模块**

```js
const strings = await
    import(`./i18n/${navigator.language}.js`)
    .catch(() => import(`./i18n/${defaultLanguage}.js`));
```

或：

```js
let strings;
try {
    strings = await import(`./i18n/${navigator.language}.js`);
} catch {
    strings = await import(`./i18n/${defaultLanguage}.js`);
}
```

> [!danger] 在模块顶层使用 await 的**两个重要后果**
> 1. **延迟**任何依赖它的模块的**求值**，直到它所 await 的 promise 落定
> 2. 若它 await 的 promise **被拒绝**且你的代码**没有处理**该拒绝 ⇒ 就像模块顶层代码里有一个**未捕获的同步错误**——**你的模块加载失败，任何依赖它的模块也加载失败**
>
> 因此：**只**在你的导出必须等该 promise 落定才可用时，才使用顶层 await。

#### Example

Listing 19-1 是入口模块（`main.js`），它从 `mod1`（Listing 19-2）、`mod2`（Listing 19-3）、`mod3`（Listing 19-4）导入。**`mod2` 使用了顶层 await。**

LISTING 19-1: Top-level await example—main.js（原文照录）

```js
import { one   } from "./mod1.js";
import { two   } from "./mod2.js";
import { three } from "./mod3.js";

console.log("main evaluation - begin");

console.log(one, two, three);

console.log("main evaluation - end");
```

LISTING 19-2: Top-level await example—mod1.js（原文照录）

```js
console.log("mod1 evaluation - begin");
export const one = "one";
console.log("mod1 evaluation - end");
```

LISTING 19-3: Top-level await example—mod2.js（原文照录）

```js
console.log("mod2 evaluation - begin");

// Artificial delay function
function delay(ms, value) {
    return new Promise(resolve => setTimeout(() => {
        resolve(value);
    }, ms));
}
```

`<<<PAGE 559>>>`

```js
// export const two = "two";                  // Not using top-level `await`
export const two = await delay(10, "two"); // Using top-level `await`

console.log("mod2 evaluation - end");
```

LISTING 19-4: Top-level await example—mod3.js（原文照录）

```js
console.log("mod3 evaluation - begin");
export const three = "three";
console.log("mod3 evaluation - end");
```

##### 如何运行

> [!note] 历史（原文）
> 作者初次写这一章时，**Node.js 与任何浏览器都不支持**顶层 await，要运行示例必须**单独安装 V8 引擎**（见插述框）。
> 但在本书付印时，**Node.js v14 发布了带 `--harmony-top-level-await` flag 的支持**（到你读到这里时可能已经不需要 flag 了）。

```bash
# V8 直接运行：
v8 --module --harmony-top-level-await main.js
# Node.js v14+（确保 package.json 有 "type": "module"，见第 13 章）：
node main.js
# 若你的版本还需要 flag：
node --harmony-top-level-await main.js
```

浏览器：用 `<script type="module">` 引入 `main.js` 即可。

> [!info] 插述框：INSTALLING V8（如何单独安装 V8 试用前沿特性）
> 用 **jsvu**（"JavaScript (engine) Version Updater"）安装最简单：
> 1. 打开 shell
> 2. `npm install jsvu -g`
> 3. 把 jsvu 放可执行文件的目录加入 PATH：**Windows** 是 `%USERPROFILE%\.jsvu`；**\*nix** 是 `${HOME}/.jsvu`（加到 shell 初始化脚本里：`export PATH="${HOME}/.jsvu:${PATH}"`）
> 4. 关掉并重开 shell
>
> 然后安装 V8：
> 1. `jsvu --engines=v8`
> 2. 首次运行会让你确认操作系统，直接回车
> 3. **Windows 注意**：2020 年初 jsvu 有个 Windows 特有问题，导致它**不会创建** `v8.cmd`。检查 `dir %USERPROFILE%\.jsvu\v8.cmd`；若不存在，自己创建一个，内容**共两行**（第二行很长、会折行）：
>    ```
>    @echo off
>    "%USERPROFILE%\.jsvu\engines\v8\v8" --snapshot_blob="%USERPROFILE%\.jsvu\engines\v8\snapshot_blob.bin" %*
>    ```

##### 输出与解读

`<<<PAGE 560>>>`

```
mod1 evaluation - begin
mod1 evaluation - end
mod2 evaluation - begin
mod3 evaluation - begin
mod3 evaluation - end
mod2 evaluation - end
main evaluation - begin
one two three
main evaluation - end
```

> [!abstract] 逐步发生了什么
> 宿主环境的模块加载器**抓取并解析**各模块、**实例化**它们（第 13 章）并构建依赖树，然后开始**求值**。
> 若各模块都没用 `await`，由于依赖树就是 `main.js` 导入三个模块，它们会**按在 `main.js` 的 import 中出现的顺序**依次求值。但从输出可见：**`mod2` 开始求值后，`mod3` 却在 `mod2` 结束之前被求值了**：
>
> 1. 加载器求值 **`mod1`**（`main.js` 导入的第一个模块）的顶层代码；它不用 `await`，一路跑完：
>    ```
>    mod1 evaluation - begin
>    mod1 evaluation - end
>    ```
> 2. 加载器开始求值 **`mod2`** 的顶层代码：
>    ```
>    mod2 evaluation - begin
>    ```
> 3. 代码遇到 `await` ⇒ **被挂起**，等待 promise 落定
> 4. 与此同时，由于 **`mod3` 不依赖 `mod2`**，加载器求值它；`mod3` 没有任何 `await`，一路跑完：
>    ```
>    mod3 evaluation - begin
>    mod3 evaluation - end
>    ```
> 5. `mod2` 所 await 的 promise 落定 ⇒ `mod2` 的求值继续；那是它唯一的 `await`，于是跑到结束：
>    ```
>    mod2 evaluation - end
>    ```
> 6. 它的所有依赖现在都已求值 ⇒ 加载器求值 **`main.js`**，使用它从各模块导入的东西：
>    ```
>    main evaluation - begin
>    one two three
>    main evaluation - end
>    ```

`<<<PAGE 561>>>`

##### 对照：如果 `mod2` 不用顶层 await

把 `mod2.js` 里那两行的注释标记**从第一行挪到第二行**：

```js
export const two = "two";                  // Not using top-level `await`
// export const two = await delay(10, "two"); // Using top-level `await`
```

再运行 `main.js`，这次输出是：

```
mod1 evaluation - begin
mod1 evaluation - end
mod2 evaluation - begin
mod2 evaluation - end
mod3 evaluation - begin
mod3 evaluation - end
main evaluation - begin
one two three
main evaluation - end
```

> [!abstract] 差别
> 由于 `mod2` 不再 await 任何 promise，它**一路求值完**之后 `mod3` 才开始求值。

> [!tip] 注意：`mod1` 能导出一个"值来自被 await 的东西"的 const
> 原代码里：
> ```js
> export const two = await delay(10, "two"); // Using top-level `await`
> ```
> 它在**一条**语句里做完，且带有 `export` 声明——但**不必**非得写在一起。例如用动态 `import()` 时，promise 会以"被加载模块的**模块命名空间对象**"兑现：
> ```js
> const { example, value } = await import("./dynamic.js");
> export { value };
> example("some", "arguments");
> ```
> 或者保留命名空间对象的引用——不过通常**最好只挑出你需要的部分**以便 **tree shaking**（第 13 章）：
> ```js
> const dynamic = await import("./dynamic.js");
> export const { value } = dynamic;
> dynamic.example("some", "arguments");
> ```

#### Error Handling

`<<<PAGE 562>>>`

上一节的"回退"示例只处理了**第一次** `import()` 的 promise 被拒绝，**没有**处理第二次的。若你记得第 8 章的基本 promise 规则——"**要么处理错误，要么把 promise 链传播给你的调用者**"——这可能看起来像红旗。

> [!question] 这段代码违反规则了吗？
> **没有**，但产生这个疑问是合理的。
> 它不违反的理由**与 async 函数里同类代码不违反的理由相同**：**若被 await 的 promise 被拒绝，模块的 promise 就被拒绝**；而模块的 promise 被**返回给"调用者"**（在这里是模块加载器）——所以"**把 promise 链传播给你的调用者**"这条规则是**隐式**被遵守的。
>
> 就像 async 函数**总是**返回 promise、函数里任何未捕获的错误都会**拒绝**那个 promise 一样：**异步模块总是（向模块加载器）返回 promise，任何未捕获的错误都会拒绝那个 promise**。加载器则通过宿主定义的机制（通常是某种控制台消息）**报告该错误**，并把该模块**标记为失败**（这会使所有依赖它的模块加载失败）。

> [!abstract] 回到那个例子
> 若 `navigator.language` 的模块**和** `defaultLanguage` 的模块**都**加载不了会怎样？⇒ 模块加载器**加载该代码所在模块失败**（以及任何依赖它的模块），并在控制台（或类似处）报告。
>
> **与 async 函数一样：你不必显式地把链传播给调用者——它是隐式的。**

### WEAKREFS AND CLEANUP CALLBACKS

`<<<PAGE 563>>>`

本节讲 **WeakRefs 提案**（**2020 年初处于 Stage 3**，正被积极加入各 JS 引擎），它为 JavaScript 带来**弱引用**与**清理回调**（也叫 **finalizers**）。

> [!note] 作者说明（原文）
> 若你阅读该提案的开发者文档或基于它的其他文档，可能会发现本节的例子等与之**高度相似**——因为**作者本人略微参与了该提案：他写了它的开发者文档**。

#### WeakRefs

通常，当你持有一个对象的引用时，**该对象会一直保留在内存中**，直到（且除非）你释放对它的引用（且没有别的引用）。无论你是**直接**持有，还是通过某个/某些中间对象**间接**持有，都是如此。这就是普通的对象引用，也叫**强引用（strong reference）**。

用 **`WeakRef`**，你可以改为持有一个对象的**弱引用**。若 JS 引擎的垃圾回收器决定回收该对象的内存，**弱引用不会阻止它被回收**。

```js
const ref = new WeakRef({"some": "object"});
```

需要用到该对象时，用它的 **`deref`**（"解引用"）方法从 `WeakRef` 取得一个**强引用**：

```js
let obj = ref.deref();
if (obj) {
    // ...use `obj`...
}
```

（然后在某个时刻让 `obj` 离开作用域、或给它赋 `undefined`/`null` 等，从而释放该强引用。）

> [!abstract] `deref` 语义
> 返回 `WeakRef` 所持有的目标对象；**若目标已被回收，返回 `undefined`**。

> [!danger] WEAKREFS AND CLEANUP CALLBACKS ARE ADVANCED FEATURES
> 正如提案所说：**正确使用 WeakRefs 与清理回调需要仔细思考，能不用就最好不用。垃圾回收很复杂，而且可能看起来发生在奇怪的时刻。请谨慎使用！**

##### 为什么需要"可能消失"的引用？

`<<<PAGE 564>>>`

**主要用例之一是缓存**。假设你的页面/应用有一些数据资源，从存储里取回**代价高昂**（且宿主环境不会缓存它们），而它需要的具体资源在页面/应用的生命周期中**会变化**。第一次取到某个资源时，可以用**弱引用**把它存进缓存——这样页面之后若再需要它，**只要该资源在此期间没被回收**，就可能避免那次昂贵的取回。
（**真实世界的缓存**大概会**强引用**最常用/最近用的条目，对其余的用弱引用。）

另一个用例是：**通过 WeakRefs 与清理回调的组合来检测资源泄漏**——见下一节。

##### 基本示例（Listing 19-5）

该示例创建一个占 **1 亿字节**的 `ArrayBuffer` 并持有它的弱引用；然后周期性地分配其他 `ArrayBuffer` 实例并**强引用**它们，同时检查那个被弱持有的 `ArrayBuffer` 是否已被回收。最终，引擎的垃圾回收器**很可能**决定回收那个只被弱持有的大 `ArrayBuffer`。

LISTING 19-5: WeakRef example—weakref-example.js（原文照录）

```js
const firstSize = 100000000;
console.log(`main:    Allocating ${firstSize} bytes of data to hold weakly...`);
let data = new ArrayBuffer(firstSize);
let ref = new WeakRef(data);
data = null; // Releases the strong reference, leaving us with only the weak ref
let moreData = [];
let counter = 0;
let size = 50000;

setTimeout(tick, 10);

function tick() {
    ++counter;
    if (size < 100000000) {
        size *= 10;
    }
    console.log();
    console.log(`tick(${counter}): Allocating ${size} bytes more data...`);
    moreData.push(new ArrayBuffer(size));
    console.log(`tick(${counter}): Getting the weakly held data...`);
    const data = ref.deref();
    if (data) {
        console.log(`tick(${counter}): weakly held data still in memory.`);
        // This `if` is just a sanity check to avoid looping forever if the weakly
        // held data is never reclaimed.
        if (counter < 100) {
            setTimeout(tick, 10);
        } else {
```

`<<<PAGE 565>>>`

```js
            console.log(`tick(${counter}): Giving up`);
        }
    } else {
        console.log(`tick(${counter}): weakly held data was garbage collected.`);
    }
}
```

运行方式：

```bash
# Node.js v14（写作时 WeakRefs 在 flag 之后；到你读这里时可能已不需要）
node --harmony-weak-refs weakref-example.js
# 或单独安装的 V8
v8 --harmony-weak-refs weakref-example.js
```

（2020 年初，Firefox 的 nightly 版本也支持 WeakRefs。）

输出因系统而异，大致如下：

```
main:    Allocating 100000000 bytes of data to hold weakly...

tick(1): Allocating 500000 bytes more data...
tick(1): Getting the weakly held data...
tick(1): weakly held data still in memory.

tick(2): Allocating 5000000 bytes more data...
tick(2): Getting the weakly held data...
tick(2): weakly held data still in memory.

tick(3): Allocating 50000000 bytes more data...
tick(3): Getting the weakly held data...
tick(3): weakly held data still in memory.

tick(4): Allocating 500000000 bytes more data...
tick(4): Getting the weakly held data...
tick(4): weakly held data still in memory.

tick(5): Allocating 500000000 bytes more data...
tick(5): Getting the weakly held data...
tick(5): weakly held data was garbage collected.
```

> [!abstract] 结果解读
> 在该输出中，**第四次与第五次 `tick` 之间**，V8 回收了那个被弱持有的 buffer。（实际可能比这个例子跑得久得多，差异相当大。）

##### 关于 WeakRefs 的收尾要点

`<<<PAGE 566>>>`

| # | 要点 |
|---|---|
| 1 | 若你的代码**刚**为某目标对象创建了 `WeakRef`，或**刚**从某个 `WeakRef` 的 `deref` 取得了目标对象，那么该目标对象**直到当前 JavaScript job 结束之前都不会被回收**（包括在一个 script job 末尾运行的任何 promise reaction jobs）。也就是说：**你只能在事件循环的两"轮"之间"看到"对象被回收** |
| 2 | 若**多个 `WeakRef` 有同一目标**，它们彼此**一致**：在同一个 job 里，对其中一个调用 `deref` 的结果会与对另一个的**匹配**——你不会从一个拿到目标对象、却从另一个拿到 `undefined` |
| 3 | 若某 `WeakRef` 的目标同时在一个 **`FinalizationRegistry`** 里，则该 `WeakRef` 的目标会在**与该注册表关联的清理回调被调用之前或同时**被清空 |
| 4 | 你**不能改变**一个 `WeakRef` 的目标。它永远只会是**最初那个目标对象**，或在该目标被回收后是 `undefined` |
| 5 | 即使**没有任何东西强引用**目标，一个 `WeakRef` 也可能**永远不从 `deref` 返回 `undefined`**——因为垃圾回收器**可能永不决定**回收该对象 |

> [!abstract] 第 1 点为什么重要（以及示例为什么用 `setTimeout`）
> 这样做**主要是为了避免让"某个 JS 引擎的垃圾回收器行为"在代码中变得可见**——因为一旦可见，人们就会**写出依赖该行为的代码**，而当垃圾回收器的行为改变时这些代码就会**坏掉**。
> （垃圾回收是个**难题**；JS 引擎实现者在**不断打磨与改进**它的工作方式。）
>
> **这就是前面示例使用 `setTimeout` 的原因**：如果示例只是在循环里调用 `tick`，那个被弱持有的 `ArrayBuffer` **永远不会被回收**。

#### Cleanup Callbacks

WeakRefs 提案还提供了**清理回调**，也叫 **finalizers**。

清理回调是一个函数，**垃圾回收器在某对象被回收时"可能"调用**它。与某些其他语言的 finalizer、destructor 等不同：
> **在 JavaScript 里，清理回调不会收到"正在/已经被回收的那个对象"的引用。**
> 事实上，就你的代码所能判断的而言，**在你的清理回调被调用之前，那个对象已经被回收了**（它很可能真的已经被回收了，但那属于垃圾回收器实现的细节）。

> [!abstract] 这样设计的原因
> 避免某些其他环境遇到过的复杂性问题：**当一个不可达的对象（你的代码无法访问它）因为 finalizer 收到该对象的引用并把它存到某处而重新变为可达**时会发生什么？
> JS 的做法（**不把对象提供给清理回调**）让清理回调**更容易推理**，也让引擎实现者**更灵活**。

##### 为什么需要清理回调？

**① 释放与被回收对象相关联的其他对象**

例如你有一个由 `WeakRef` 组成的缓存，弱持有若干对象；其中一个被回收后，缓存**仍然**在内存里留着它的条目——**至少**有键和那个 `WeakRef`，也许还有其他信息。可以用清理回调在该条目相关的目标对象被回收时**释放该缓存条目**。

> [!tip] 不限于 WeakRefs
> 还有其他"若某对象被回收、你就不再需要某些对象"的情形：
> - **Wasm 对象**：若对应的 JS 对象被回收，就可以释放它
> - **跨 worker 代理**：你在某个线程（通常是主线程）为 worker 线程里的一个对象持有一个代理；若该代理被回收，worker 里的对象就可以被释放

**② 检测并报告资源泄漏**

假设你有一个代表**打开的文件**或**数据库连接**等的类。使用该类的开发者应当在用完时调用它的 **`close`** 方法，以释放文件描述符或关闭数据库连接等。

`<<<PAGE 567>>>`

若用户**不调用 `close`** 就直接释放对象，你的类就**不会**释放文件描述符或底层数据库连接。在**长时间运行的程序**里，这最终可能出问题——进程**耗尽文件描述符**，或数据库**达到同一客户端的并发连接上限**。
你可以用清理回调**向开发者发出警告**——告诉他们忘了调用 `close`。清理回调**也许还能**释放文件描述符或数据库连接，但它的**主要目的是提醒开发者修正自己的代码**（让它调用 `close`）。

##### 如何使用清理回调

要请求清理回调，先通过 **`FinalizationRegistry`** 构造器创建一个 **finalization registry**，把你希望被调用的函数传进去：

```js
const registry = new FinalizationRegistry(heldValue => {
    // ....do your cleanup here...
});
```

然后用它的 **`register`** 方法把对象注册进去以获得回调。对每个目标对象，传入**该对象**与一个**held value**（下例中是 `"some value"`）：

```js
registry.register(theObject, "some value");
```

> [!abstract] `register` 的三个参数
> | 参数 | 说明 |
> |---|---|
> | **`target`** | 你想要 finalization 回调的那个对象。注册表**不会**强引用该对象——否则会阻止它被垃圾回收 |
> | **`heldValue`** | 注册表**持有**的一个值，以便在目标对象被回收时提供给你的清理回调。可以是基本类型或对象。**未提供时**用 `undefined` |
> | **`unregisterToken`** | （上例中未出现）**可选**的对象，供你日后在不再需要该对象的清理回调时**注销**它。稍后详述 |

一旦注册了目标对象，**若它被回收**，你的清理回调**可能在将来某个时刻**被以你为它提供的 held value 调用。那就是你做清理的地方——也许会用到 held value 里的信息。
**held value**（也叫 "**memo**"）可以是你喜欢的**任何值**：基本类型、对象、甚至 `undefined`。**若 held value 是对象，注册表会强引用它**（以便日后能传给你的清理回调）——这意味着**除非目标对象被回收**（这会把它的条目从注册表移除）**或你注销了该目标对象**，否则 held value 不会被回收。

##### 注销

若你以后可能想注销某个对象，给 `register` 传**第三个参数**——前面提到的 **unregistration token**。**常见的做法是把对象本身当作 unregister token**，这完全没问题：

```js
registry.register(theObject, "some value", theObject);
// ...some time later, if you don't care about `theObject` anymore...
registry.unregister(theObject);
```

但它**不必**是目标对象，也可以是另一个对象：

```js
registry.register(theObject, "some value", tokenObject);
// ...some time later, if you don't care about `theObject` anymore...
registry.unregister(tokenObject);
```

> [!note] 注册表对 token 只持弱引用
> 注册表**只**持有该 unregistration token 的**弱引用**——尤其因为它**可能就是目标对象本身**。

##### 完整示例（来自提案，略有修改）

`<<<PAGE 568>>>`

```js
class FileStream {
    static #cleanUp(fileName) {
        console.error(`File leaked: ${fileName}!`);
    }

    static #finalizationGroup = new FinalizationRegistry(FileStream.#cleanUp);

    #file;

    constructor(fileName) {
        const file = this.#file = File.open(fileName);
        FileStream.#finalizationGroup.register(this, fileName, this);
        // ...eagerly trigger async read of file contents...
    }

    close() {
        FileStream.#finalizationGroup.unregister(this);
        File.close(this.#file);
        // ...other cleanup...
    }

    async *[Symbol.iterator]() {
        // ...yield data from file...
    }
}
```

> [!abstract] 各部分都在起作用
> 创建 `FinalizationRegistry` → 往里添加对象 → 响应清理回调 → 在对象被**显式关闭**时从注册表注销。
>
> 这正是前面讲的**第二个用例**：若 `FileStream` 的使用者不调用 `close`，底层 `File` 对象**永不关闭** ⇒ 可能**泄漏一个文件描述符**。于是清理回调把**文件名**打进日志，**警告开发者它从未被关闭**，好让他们修自己的代码。

> [!question] "为什么不总是用清理回调来释放那些资源？为什么还要有 `close` 方法？"
> 答案是：**因为你可能永远收不到清理调用，而且即便收到，也可能远晚于你的预期。**
> 前面我说的是"**一个垃圾回收器在某对象被回收时_可能_调用的函数**"，而不是"**_将_调用**"。
>
> **没有任何保证**说垃圾回收器会在某个给定实现里调用清理回调。**引自提案**：
> > The proposed specification allows conforming implementations to **skip calling finalization callbacks for any reason or no reason**.
>
> 这意味着：**你不能用清理回调来管理外部资源**。就第二个用例（以及 `FileStream` 例子）而言：**你的文件或数据库 API 需要那个 `close` 方法，而开发者需要调用它**。在该 API 里放一个清理回调的理由是：若某开发者在**有**清理回调的平台上工作、并且在**没调用 `close`** 的情况下释放了你 API 里的一个对象，**你的 API 可以警告他们没调用 `close`**——因为他们的代码**可能稍后运行在"不调用清理回调"的平台上**。

`<<<PAGE 569>>>`

> [!note] 不过好消息是
> 种种迹象表明，主要 JS 引擎**在正常情况下会调用**清理回调。但即便它们通常会调用，也有**两种情形不太可能**调用：
> 1. **JS 环境正在被拆除**（例如浏览器里关闭一个窗口或标签页）——多数情况下这会让你的清理变得多余
> 2. **该回调所关联的 `FinalizationRegistry` 对象被你的代码释放了**（你不再持有它的引用）——既然你已释放对注册表的引用，把它继续留在内存里并执行回调就没什么意义了。**若你想要这些回调，就别释放注册表。**

> [!question] 但清理回调可能不发生，那用 WeakRefs 的缓存怎么办？
> 既然不能依赖清理回调来移除"已回收对象"的条目，是不是该做某种**增量扫描**，找出 `deref` 返回 `undefined` 的条目并移除？
>
> **提案相关人士的建议是：不要。** 那样会**不必要地复杂化代码**，而收益相对很小（多释放一点内存）；而且对一个**活跃的缓存**来说，你很可能**自然而然地**发现并替换掉那些条目（当与它们对应的资源再次被请求时）。

##### 实际示例（Listing 19-6）

LISTING 19-6: Cleanup callback example—cleanup-callback-example.js（原文照录）

```js
let stop = false;
const registry = new FinalizationRegistry(heldValue => {
    console.log(`Object for '${heldValue}' has been reclaimed`);
    stop = true;
});
const firstSize = 100000000;
console.log(`main:    Allocating ${firstSize} bytes of data to hold weakly...`);
let data = new ArrayBuffer(firstSize);
registry.register(data, "data", data);
data = null; // Releases the reference
let moreData = [];
```

`<<<PAGE 570>>>`

```js
let counter = 0;
let size = 50000;

setTimeout(tick, 10);

function tick() {
    if (stop) {
        return;
    }
    ++counter;
    if (size < 100000000) {
        size *= 10;
    }
    console.log();
    console.log(`tick(${counter}): Allocating ${size} bytes more data...`);
    moreData.push(new ArrayBuffer(size));
    // This `if` is just a sanity check to avoid looping forever if the weakly held
    // data is never reclaimed or the host never calls the cleanup callback.
    if (counter < 100) {
        setTimeout(tick, 10);
    }
}
```

运行方式：

```bash
# V8:
v8 --harmony-weak-refs cleanup-callback-example.js
# Node:
node --harmony-weak-refs cleanup-callback-example.js
```

> [!warning] 版本兼容提示（原文）
> Node.js v14 与 V8 本身的 WeakRefs **都在 flag 之后**，但取决于你的版本，它们可能是**较旧的语义**而非新语义（该提案在流程后期改动过一点）。
> 若你得到 `FinalizationRegistry is not defined` 的错误，或者回调被调用时看到的是 `Object for ‘[object FinalizationRegistry Cleanup Iterator]’ has been reclaimed` 而不是 `Object for ‘data’ has been reclaimed`，请改运行 **`cleanup-callback-example-older-semantics.js`**。

输出大致如下：

```
main:    Allocating 100000000 bytes of data to hold weakly...

tick(1): Allocating 500000 bytes more data...

tick(2): Allocating 5000000 bytes more data...

tick(3): Allocating 50000000 bytes more data...

tick(4): Allocating 500000000 bytes more data...
Finalizer called
Object for 'data' has been reclaimed
```

> [!abstract] 结果解读
> 该输出显示：**在第四次定时器调用之后**，对象被垃圾回收了。
>
> **说明**：其中 `Finalizer called` 一行由 V8 自身输出（并非示例代码的 `console.log`）；示例代码只会输出 `Object for 'data' has been reclaimed`。

##### `cleanupSome`

`<<<PAGE 571>>>`

`FinalizationRegistry` 对象还有一个**可选**方法 **`cleanupSome`**，调用它可以**触发**注册表中"已被回收但回调尚未被调用"的、**由实现选择的若干**对象的回调：

```js
registry.cleanupSome?.();
```

> [!warning] 通常你不该调用它
> 把它交给 JS 引擎的垃圾回收器按需要去做。
> 这个方法**主要**是为了支持"**长期运行、不向事件循环让出**"的代码——这在 **WebAssembly** 里比在普通 JS 代码里更可能出现。

你可以给 `cleanupSome` 传一个**不同的回调**，覆盖注册表对象上注册的那个，**仅对这批**清理回调生效：

```js
registry.cleanupSome?.(heldValue => {
    // ...
});
```

> [!abstract] 数量由实现决定
> 即便有待处理的回调，**一次 `cleanupSome` 调用触发的数量也是由实现定义的**：某个实现可能一个都不做，也可能把待处理的全做了，或介于两者之间。
>
> 注意上面这些例子用了第 17 章学的 **可选链** 语法——这样若某实现没有定义 `cleanupSome`，该调用会被**跳过而不报错**。

### REGEXP MATCH INDICES

`RegExp.prototype.exec` 返回的**匹配数组**有一个 **`index`** 属性，给出匹配在字符串中的**起始索引**，但**没有说明各捕获组出现在哪里**。

**RegExp Match Indices** 提案通过增加一个 **`indices`** 属性改变了这一点。`indices` 属性包含一个由 **`[start, end]` 数组**组成的数组：**第一项**是**整体匹配**的，其后的各项对应**各捕获组**。

```js
const rex = /(\w+) (\d+)/;
const str = "==> Testing 123";
const match = rex.exec(str);
for (const [start, end] of match.indices) {
    console.log(`[${start}, ${end}]: "${str.substring(start, end)}"`);
}
```

> [!abstract] 示例解读
> 该正则搜索"一串'词'字符 + 一个空格 + 一串数字"，词与数字**都被捕获**。在有 match indices 的实现上，输出为：
> ```
> [4, 15]: "Testing 123"
> [4, 11]: "Testing"
> [12, 15]: "123"
> ```

##### 支持命名捕获组

`<<<PAGE 572>>>`

回忆第 15 章：若表达式里有命名捕获组，匹配数组会有一个名为 **`groups`** 的对象属性，含各命名组的内容。该提案**如法炮制**，在 **`match.indices.groups`** 上提供各组内容的**索引**：

```js
const rex = /(?<word>\w+) (?<num>\d+)/;
const str = "==> Testing 123";
const match = rex.exec(str);
for (const key of Object.keys(match.groups)) {
    const [start, end] = match.indices.groups[key];
    console.log(
        `Group "${key}" - [${start}, ${end}]: "${str.substring(start, end)}"`
    );
}
```

```
Group "word" - [4, 11]: "Testing"
Group "num" - [12, 15]: "123"
```

> [!info] 完整的匹配数组（伪 JSON）
> 有了命名捕获组与 indices 数组，匹配数组已经变成一个**相当丰富**的对象。下面是前一个例子的**完整**匹配数组（含其非数组属性），以"伪 JSON"格式给出（之所以说"伪"，是因为它用方括号表示数组，同时又带 `name: value` 对表示数组上额外的非数组属性）：
>
> ```
> [
>     "Testing 123",
>     "Testing",
>     "123",
>     index: 4,
>     input: "==> Testing 123",
>     "groups": {
>         word: "Testing",
>         num: "123"
>     },
>     "indices": [
>         [4, 15],
>         [4, 11],
>         [12, 15],
>         "groups": {
>             "word": [4, 11],
>             "num": [12, 15]
>         }
>     ]
> ]
> ```

### STRING.PROTOTYPE.REPLACEALL

`<<<PAGE 573>>>`

多年来，刚接触 `String.prototype.replace` 的人一直在犯**同一个错误**：没意识到如果你传的是**字符串**或**非 global 的正则**，它**只替换第一处**。

```js
console.log("a a a".replace("a", "b")); // "b a a", not "b b b"
```

要替换**所有**出现，必须传入一个**带 global 标志**的正则：

```js
console.log("a a a".replace(/a/g, "b")); // "b b b"
```

> [!warning] 问题在于"要替换的文本来自用户输入"时
> 若那是你**字面敲进去**的文本，还不算太糟；但若来自**用户输入**之类，你就得**转义**在正则里有特殊含义的字符——**而没有内置函数做这件事**（尽管几年前有人尝试加一个，未果）。

**replaceAll 提案**让这件事容易得多——它替换**所有**出现：

```js
console.log("a a a".replaceAll("a", "b")); // "b b b"
```

> [!abstract] `replaceAll` 与 `replace` 的**两处**行为差异
> 1. 若你传**字符串**作为搜索参数 ⇒ 它替换**所有**出现而非仅第一处——这正是 `replaceAll` 的全部意义
> 2. 若你传**不带 global 标志的正则** ⇒ **抛错**。这是为了避免混淆：缺了 global 标志是表示"不要全部替换"？还是该标志被忽略？本提案的答案是**抛错**
>
> 除此之外：`replaceAll` 与 `replace` 若传入**带 global 标志的正则**，行为**完全相同**。

### ATOMICS ASYNCWAIT

第 16 章讲了共享内存与 `Atomics` 对象，包括它的 **`wait`** 方法。简要回顾：可以用 `Atomics.wait` **同步地**在共享内存的某个位置上等待，直到被另一个线程"通知"（通过 `Atomics.notify`）。你可以在 **worker 线程**里用 `Atomics.wait`，但**通常不能**在**主线程**里用（例如浏览器的主线程、Node.js 的主线程），因为那些线程**必须是非阻塞的**。

**Stage 3 的 `Atomics.asyncWait` 提案**使得：**通过 promise** 等待共享内存位置上的通知，**而不阻塞**。

> [!abstract] 返回值差别
> 调用 `Atomics.asyncWait` 时，你得到的**不是**像 `Atomics.wait` 那样的字符串返回值，而是一个**将以某个字符串兑现的 promise**。可能的兑现字符串与 `Atomics.wait` 返回的**相同**：
>
> | 字符串 | 含义 |
> |---|---|
> | `"ok"` | 线程被"挂起"、随后**被恢复**（而非超时） |
> | `"timed-out"` | 线程被"挂起"、因**达到超时**而恢复 |
> | `"not-equal"` | **没有**被"挂起"，因为数组里的值**不等于**给定值 |
>
> 上面把"挂起"加了引号，是因为**主线程从不曾被真正挂起**（worker 线程被 `Atomics.wait` 挂起才是真的），它只是"**该 promise 在一段时间内保持未落定**"而已。
>
> **来自 `asyncWait` 的 promise 永不被拒绝**——它**总是**以这三个字符串之一兑现。

```js
Atomics.asyncWait(sharedArray, index, 42, 30000)
.then(result => {
    // ...here, `result` will be "ok", "timed-out", or "not-equal"...
});
```

> [!abstract] 上例流程
> - 若引擎检查时 `sharedMemory[index]` 处的值**不是 42** ⇒ 兑现回调看到 **`"not-equal"`**
> - 否则引擎会**等待通知**再兑现 promise。若在超时（上例 **30000 毫秒**）之前**没有**通知 ⇒ 以 **`"timed-out"`** 兑现
> - 若**收到**通知 ⇒ 以 **`"ok"`** 兑现

> [!danger] 老规矩：Here There Be Dragons
> 与共享内存和线程有关的一切一样。详见第 16 章关于危险与陷阱的说明。

> [!note] 笔记补充（**非本书原文**）
> 本书写作时该提案名为 `Atomics.asyncWait`。提案最终以 **`Atomics.waitAsync`** 之名落定并进入规范（ES2024），语义与本章描述一致：返回 promise、永不被拒绝、兑现值为 `"ok"` / `"timed-out"` / `"not-equal"`。请以运行环境实际支持为准。

### VARIOUS SYNTAX TWEAKS

#### Numeric Separators

`<<<PAGE 574>>>`

有时数值字面量有点难读：

```js
const x = 10000000;
```

——十万？一百万？一千万？一亿？

写给人看的数字时，我们倾向于**给数字分组**。例如某些文化里按**每三位**用逗号分组：`10,000,000`。

**numeric separators 提案**（当前 Stage 3）允许在数值字面量中用**下划线**作分隔符：

```js
const x = 10_000_000;
```

这让人一眼看出它是 **一千万**。

> [!abstract] 可用位置
> 可以用在：**十进制**字面量（整数部分与小数部分都行）、**二进制**字面量、**十六进制**字面量、以及**现代八进制**字面量。

`<<<PAGE 575>>>`

> [!warning] 禁止的位置（原文给出 Invalid / Valid 对照）
> | 禁止情形 | 非法 | 合法 |
> |---|---|---|
> | 紧跟在**进制前缀**之后 | `0x_AAAA_BBBB` | `0xAAAA_BBBB` |
> | 紧挨着**小数点** | `12_345_.733_444` / `12_345._733_444` | `12_345.733_444` |
> | 在数字**末尾**（最后一个数字之后） | `12_345_` | `12_345` |
> | 紧挨着**另一个分隔符** | `10__123_456` | `10_123_456` |
>
> 另外也**不能以下划线开头**（如 `_1234`）——那是**标识符**，不是数字。

#### Hashbang Support

命令行宿主（如 Node.js）允许 JS 文件以 **hashbang** 开头是很常见的：

```
#!/home/tjc/bin/node/bin/node
console.log("Hello from Node.js command line script");
```

严格来说按规范这是**非法语法**。因此规范正在更新（目前 Stage 3）以允许它。

### LEGACY DEPRECATED REGEXP FEATURES

一个 **Stage 3 提案**在**标准化**一些长期被支持、但**不在规范里**的 RegExp "特性"的同时，**正式废弃**它们。

例如：**捕获组不只在 `exec` 得到的匹配对象里可用**，还作为 **`RegExp` 函数本身**（**不是 RegExp 实例**，是那个函数）上的属性可用：`$1` 是第一个捕获组、`$2` 是第二个……一直到 **`$9`**：

`<<<PAGE 576>>>`

```js
const s = "Testing a-1 b-2 c-3";
const rex = /(\w)-(\d)/g;

while (rex.exec(s)) {
    // NOT RECOMMENDED!
    console.log(`"${RegExp.$1}": "${RegExp.$2}"`);
}
// => "a": "1"
// => "b": "2"
// => "c": "3"
```

> [!note] 提案可能还会收录另一个遗留特性，但 2020 年初尚未确定。

> [!danger] 别开始使用 `RegExp` 上的这些静态属性
> 之所以要**标准化**它们，是为了确保各实现的**行为一致**——**特别是关于能否删除它们**：该提案使得**可以通过 `delete` 移除这些属性**。
>
> 想一想：如果你的代码用了捕获组，那么**代码库里任何地方的任何代码**都能通过这些静态属性 `RegExp.$1` 等**看到最近一次匹配的结果**。该提案**重新定义**它们，使得**注重安全的代码可以在做完一次匹配后把它们删掉**。
>
> 该提案还确保**这些遗留特性不由 `RegExp` 的子类提供**——因为 `RegExp` 的子类可能会调整它们所提供的信息，而不会考虑对遗留特性的影响。

### THANK YOU FOR READING!

> [!abstract] 收尾（原文）
> 本章涵盖的提案大多是"**以前做不到的事**"，所以没什么"旧习惯换新"可讲——除了：**在你觉得合适的地方使用这些新特性，并留意其中几处的警告**。
>
> 因此这里不写 "Old Habits to New"，而是要说：**感谢阅读！** 希望你觉得这本书有用。别忘了关注第 1 章讲到那些"即将到来"的东西，以及本书网站 `https://thenewtoys.dev`。**Happy coding!**

> [!question] 第 19 章自测
> 1. 为什么本章不包括 Decorators？Stage 3 意味着什么（与"是否已完成"的关系）？
> 2. 顶层 await 在模块里的语义与 async 函数的**类比**是什么？谁在等待模块的 promise？
> 3. 顶层 await 的**两个重要后果**是什么？因此应当只在什么条件下使用它？
> 4. 示例里为什么 `mod3` 会在 `mod2` 结束之前被求值？若 `mod2` 不用 await，顺序会变成怎样？
> 5. 顶层 await 的错误处理为什么**没有**违反第 8 章的基本 promise 规则？
> 6. `WeakRef` 的 `deref` 返回什么？为什么刚创建/刚 deref 的目标对象在当前 job 结束前不会被回收？示例为什么必须用 `setTimeout`？
> 7. WeakRefs 的两个主要用例是什么？
> 8. 清理回调**为什么不收到**被回收对象？这样设计避免了什么问题？
> 9. `FinalizationRegistry.register` 的三个参数分别是什么？held value 若是对象会怎样？token 通常用什么？
> 10. 为什么**不能**用清理回调来管理外部资源（引述提案原文）？哪两种情形下回调不太可能被调用？
> 11. 缓存里"已回收对象的条目"要不要主动扫描清理？提案相关人士的建议是什么、为什么？
> 12. `cleanupSome` 有什么用？为什么通常不该调用？触发数量由什么决定？为什么示例里写 `?.()`？
> 13. RegExp match indices 的 `indices` 属性结构是什么？命名组的信息放在哪里？
> 14. `replaceAll` 相对 `replace` 的**两处**行为差异是什么？传带 global 标志的正则时两者关系如何？
> 15. `Atomics.asyncWait` 与 `Atomics.wait` 的差别？三个兑现字符串分别是什么？promise 会被拒绝吗？
> 16. 数值分隔符可以用在哪些字面量里？**四**种禁止位置分别是什么？
> 17. hashbang 提案解决什么问题？
> 18. 遗留的 `RegExp.$1`…`$9` 为什么被标准化却同时被废弃？注重安全的代码能做什么？

## APPENDIX：Fantastic Features and Where to Find Them

`<<<PAGE 577>>>`

> [!abstract] 附录性质
> 附录标题（原文带一行小字）：**（With apologies to J.K. Rowling）**。
> 它是一张**"特性 → 所在章节"的速查表**，分六种组织方式：**按字母序**、**新基础**、**新语法/关键字/运算符/循环**、**新字面量形式**、**标准库增补与改动**、**杂项**。后五类是字母序表的**主题化子集**。
>
> 覆盖 p577–p594（书内印刷页 539–556）

### FEATURES IN ALPHABETICAL ORDER（按字母序）

> [!tip] 用法
> 想不起某个新特性在哪一章时，先在这里查名字，再跳到对应章节。带 **(Annex B)** 的是浏览器专属的遗留特性（第 17 章）。

| 特性 | 章 | 特性 | 章 |
|---|---|---|---|
| `__defineGetter__` (Annex B) | 17 | `Object.values` | 5 |
| `__defineSetter__` (Annex B) | 17 | octal integer literals | 17 |
| `__lookupGetter__` (Annex B) | 17 | optional catch bindings | 17 |
| `__lookupSetter__` (Annex B) | 17 | optional chaining | 17 |
| `__proto__` (Annex B) | 5 | parameter destructuring | 7 |
| `...` | 见下 | private fields (classes) | 18 |
| `**` | 见下 | private methods and accessors (classes) | 18 |
| `#` | 见下 | private static methods and accessors (classes) | 18 |
| array destructuring | 7 | promises | 8 |
| array iteration | 6 | property declarations (classes) | 18 |
| `Array.from` | 11 | property order | 5 |
| `Array.of` | 11 | property spread syntax | 5 |
| `Array.prototype.copyWithin` | 11 | Proxy | 14 |
| `Array.prototype.entries` | 11 | public property declarations ("fields") (classes) | 18 |
| `Array.prototype.fill` | 11 | Reflect | 14 |
| `Array.prototype.find` | 11 | RegExp flags property | 15 |
| `Array.prototype.findIndex` | 11 | RegExp lookbehind assertions | 15 |
| `Array.prototype.flat` | 11 | RegExp match indices | 19 |
| `Array.prototype.flatMap` | 11 | RegExp named capture groups | 15 |
| `Array.prototype.includes` | 11 | RegExp `s` flag | 15 |
| `Array.prototype.keys` | 11 | RegExp tweaks (Annex B) | 17 |
| `Array.prototype.values` | 11 | RegExp `u` flag | 15 |
| `ArrayBuffer` | 11 | RegExp Unicode code point escapes | 15 |
| arrow functions | 3 | RegExp Unicode property escapes | 15 |
| async | 9 | RegExp `y` flag | 15 |
| async functions | 9 | rest parameters | 3 |
| asynchronous generators | 9 | rest syntax | 7 |
| asynchronous iterators | 9 | rest syntax (destructuring) | 7 |
| Atomics object | 16 | resuming threads | 16 |
| `Atomics.asyncWait` | 19 | revocable Proxy | 14 |
| await | 9 | `s` flag (RegExp) | 15 |
| await at top level | 19 | "safe" integers (number) | 17（另见 BigInt） |
| **BigInt** | 17 | Set | 12 |
| binary integer literals | 17 | setting object prototype | 5 |
| block scope | 2 | shared memory | 16 |
| class | 4 | `SharedArrayBuffer` | 16 |
| cleanup callbacks | 19 | shorthand properties | 5 |
| computed method names | 4, 5 | spread syntax | 5, 6 |
| computed property names | 5 | stable array sort | 11 |
| const | 2 | static methods | 4 |
| `DataView` | 11 | static properties ("fields"), methods, and accessors (classes) | 18 |
| `Date.prototype.toString` change | 17 | String HTML methods (Annex B) | 17 |
| default export | 13 | string iteration | 10 |
| default import | 13 | string: improved Unicode support | 10 |
| default parameter values | 3 | `String.fromCodePoint` | 10 |
| destructuring | 7 | `String.prototype.codePointAt` | 10 |
| destructuring default values | 7 | `String.prototype.endsWith` | 10 |
| destructuring rest syntax | 7 | `String.prototype.includes` | 10 |
| `document.all` behavior (Annex B) | 17 | `String.prototype.match` update | 10 |
| dynamic import | 13 | `String.prototype.matchAll` | 17 |
| exponentiation operator | 17 | `String.prototype.normalize` | 10 |
| export | 13 | `String.prototype.padEnd` | 10 |
| extends | 4 | `String.prototype.padStart` | 10 |
| fields (classes) | 18 | `String.prototype.repeat` | 10 |
| finalizers | 见 cleanup callbacks | `String.prototype.replace` update | 10 |
| `FinalizationRegistry` | 19 | `String.prototype.replaceAll` | 19 |
| flags property (RegExp) | 15 | `String.prototype.search` update | 10 |
| `for-await-of` | 9 | `String.prototype.split` update | 10 |
| `for-of` | 6 | `String.prototype.startsWith` | 10 |
| function declarations in blocks | 3 | `String.prototype.substr` (Annex B) | 17 |
| function `name` property | 3 | `String.prototype.trimEnd` | 10 |
| `Function.prototype.toString` change | 17 | `String.prototype.trimLeft` (Annex B) | 10 |
| generator functions | 6 | `String.prototype.trimRight` (Annex B) | 10 |
| generators | 6 | `String.prototype.trimStart` | 10 |
| global variables—new type | 2 | `String.raw` | 10 |
| **globalThis** | 17 | subclassing built-ins | 4 |
| hashbang support | 19 | super | 4 |
| HTML-like comments (Annex B) | 17 | super outside classes | 5 |
| import, `import()` | 13 | suspending threads | 16 |
| `import.meta` | 13 | **Symbol** | 5 |
| integer literals—binary | 17 | Symbol description property | 17 |
| integer literals—octal | 17 | `Symbol.asyncIterator` | 9 |
| iterable destructuring | 7 | `Symbol.hasInstance` | 17 |
| iterable spread syntax | 6 | `Symbol.isConcatSpreadable` | 17 |
| iterables | 6 | `Symbol.iterator` | 6 |
| iterators | 6 | `Symbol.match` | 10 |
| JSON: Unicode escapes for unpaired surrogates | 17 | `Symbol.replace` | 10 |
| JSON: Unicode line breaks | 17 | `Symbol.search` | 10 |
| legacy deprecated RegExp features documented | 19 | `Symbol.species` | 4 |
| let | 2 | `Symbol.split` | 10 |
| lexical `this` | 3 | `Symbol.toPrimitive` | 5 |
| lookbehind assertions (RegExp) | 15 | `Symbol.toStringTag` | 5 |
| Map | 12 | `Symbol.unscopables` | 17 |
| match indices (RegExp) | 19 | tail call optimization | 17 |
| `Math.acosh` | 17 | TDZ (temporal dead zone) | 2 |
| `Math.asinh` | 17 | template literals | 10 |
| `Math.atanh` | 17 | template tag functions / tagged template literals | 10 |
| `Math.cbrt` | 17 | temporal dead zone (TDZ) | 2 |
| `Math.clz32` | 17 | **顶层await** top-level await | 19 |
| `Math.cosh` | 17 | trailing commas in parameter list | 3 |
| `Math.expm1` | 17 | typed arrays | 11 |
| `Math.fround` | 17 | untagged template literals | 10 |
| `Math.hypot` | 17 | `u` flag (RegExp) | 15 |
| `Math.imul` | 17 | Unicode code point escapes (RegExp) | 15 |
| `Math.log10` | 17 | Unicode property escapes (RegExp) | 15 |
| `Math.log1p` | 17 | **WeakMap** | 12 |
| `Math.log2` | 17 | **WeakRef** | 19 |
| `Math.sign` | 17 | WeakSet | 12 |
| `Math.sinh` | 17 | well-known Symbols | 5 |
| `Math.tanh` | 17 | workers as modules | 13 |
| `Math.trunc` | 17 | `y` flag (RegExp) | 15 |
| method syntax | 5 | yield | 6 |
| modules | 13 | | |
| named capture groups (RegExp) | 15 | | |
| named export | 13 | | |
| named import | 13 | | |
| `new.target` | 4 | | |
| **空值合并** nullish coalescing | 17 | | |
| `Number.EPSILON` | 17 | | |
| `Number.isFinite` | 17 | | |
| `Number.isInteger` | 17 | | |
| `Number.isNaN` | 17 | | |
| `Number.isSafeInteger` | 17 | | |
| `Number.MAX_SAFE_INTEGER` | 17 | | |
| `Number.MIN_SAFE_INTEGER` | 17 | | |
| `Number.parseFloat` | 17 | | |
| `Number.parseInt` | 17 | | |
| numeric separators | 19 | | |
| object destructuring | 7 | | |
| `Object.assign` | 5 | | |
| `Object.entries` | 5 | | |
| `Object.fromEntries` | 5 | | |
| `Object.getOwnPropertyDescriptors` | 5 | | |
| `Object.getOwnPropertySymbols` | 5 | | |
| `Object.is` | 5 | | |
| `Object.setPrototypeOf` | 5 | | |

> [!note] 三个"符号"条目的展开（原文 "see ..." 交叉引用）
> - `...` → 见 **iterable spread syntax、property spread syntax、rest parameters、rest syntax、rest syntax (destructuring)、spread syntax**
> - `**` → 见 **exponentiation operator**（第 17 章）
> - `#` → 见 **private fields (classes)、private methods and accessors (classes)、private static methods and accessors (classes)**（均第 18 章）

### NEW FUNDAMENTALS（新的基础机制）

`<<<PAGE 585>>>`

> [!abstract] 这一类是"语言层面的新机制"，不只是新语法糖
> `#`（见私有字段/私有方法与访问器/私有静态方法与访问器）、arrow functions(3)、async functions(9)、asynchronous generators(9)、asynchronous iterators(9)、Atomics object(16)、`Atomics.asyncWait`(19)、await at top level(19)、**BigInt**(17)、block scope(2)、cleanup callbacks(19)、const(2)、`DataView`(11)、default export(13)、default import(13)、default parameter values(3)、dynamic import(13)、fields (classes)(18)、`FinalizationRegistry`(19)、finalizers（见 cleanup callbacks）、generator functions(6)、generators(6)、global variables—new type(2)、iterables(6)、iterators(6)、let(2)、lexical `this`(3)、modules(13)、named export(13)、named import(13)、`Object.setPrototypeOf`(5)、private fields (classes)(18)、private methods and accessors (classes)(18)、private static methods and accessors (classes)(18)、**Promise** promises(8)、property declarations (classes)(18)、property order(5)、Proxy(14)、public property declarations ("fields") (classes)(18)、Reflect(14)、resuming threads(16)、revocable Proxy(14)、setting object prototype(5)、shared memory(16)、static methods(4)、static properties ("fields")/methods/accessors (classes)(18)、subclassing built-ins(4)、suspending threads(16)、**Symbol**(5)、TDZ / temporal dead zone(2)、template literals(10)、template tag functions / tagged template literals(10)、**顶层await** top-level await(19)、typed arrays(11)、untagged template literals(10)、**WeakMap**(12)、**WeakRef**(19)、WeakSet(12)、well-known Symbols(5)

### NEW SYNTAX, KEYWORDS, OPERATORS, LOOPS, AND SIMILAR（新语法 / 关键字 / 运算符 / 循环）

`<<<PAGE 587>>>`

> `...`（同上）、`**`（见 exponentiation operator）、`#`（同上）、array destructuring(7)、async(9)、await(9)、await at top level(19)、class(4)、computed method names(4, 5)、computed property names(5)、const(2)、default parameter values(3)、destructuring(7)、destructuring default values(7)、destructuring rest syntax(7)、dynamic import(13)、exponentiation operator(17)、export(13)、extends(4)、fields (classes)(18)、`for-await-of`(9)、`for-of`(6)、generator functions(6)、generators(6)、HTML-like comments (Annex B)(17)、import / `import()`(13)、`import.meta`(13)、iterable destructuring(7)、iterable spread syntax(6)、let(2)、method syntax(5)、`new.target`(4)、**空值合并** nullish coalescing(17)、numeric separators(19)、object destructuring(7)、optional catch bindings(17)、**可选链** optional chaining(17)、parameter destructuring(7)、private fields (classes)(18)、private methods and accessors (classes)(18)、private static methods and accessors (classes)(18)、property declarations (classes)(18)、property spread syntax(5)、public property declarations ("fields") (classes)(18)、rest parameters(3)、rest syntax(7)、rest syntax (destructuring)(7)、shorthand properties(5)、spread syntax(5, 6)、static methods(4)、static properties ("fields")/methods/accessors (classes)(18)、string: improved Unicode support(10)、super(4)、super outside classes(5)、template literals(10)、template tag functions / tagged template literals(10)、**顶层await** top-level await(19)、trailing commas in parameter list(3)、untagged template literals(10)、yield(6)

### NEW LITERAL FORMS（新的字面量形式）

`<<<PAGE 589>>>`

| 特性 | 章 |
|---|---|
| **BigInt** | 17 |
| binary integer literals | 17 |
| numeric separators | 19 |
| octal integer literals | 17 |
| template literals | 10 |

### STANDARD LIBRARY ADDITIONS AND CHANGES（标准库增补与改动）

`<<<PAGE 589>>>`

`Array.from`(11)、`Array.of`(11)、`Array.prototype.copyWithin`(11)、`Array.prototype.entries`(11)、`Array.prototype.fill`(11)、`Array.prototype.find`(11)、`Array.prototype.findIndex`(11)、`Array.prototype.flat`(11)、`Array.prototype.flatMap`(11)、`Array.prototype.includes`(11)、`Array.prototype.keys`(11)、`Array.prototype.values`(11)、`ArrayBuffer`(11)、Atomics object(16)、`Atomics.asyncWait`(19)、`DataView`(11)、`Date.prototype.toString` change(17)、`FinalizationRegistry`(19)、flags property (RegExp)(15)、function `name` property(3)、`Function.prototype.toString` change(17)、**globalThis**(17)、lookbehind assertions (RegExp)(15)、legacy deprecated RegExp features documented(19)、Map(12)、match indices (RegExp)(19)、`Math.acosh` / `Math.asinh` / `Math.atanh` / `Math.cbrt` / `Math.clz32` / `Math.cosh` / `Math.expm1` / `Math.fround` / `Math.hypot` / `Math.imul` / `Math.log10` / `Math.log1p` / `Math.log2` / `Math.sign` / `Math.sinh` / `Math.tanh` / `Math.trunc`(17)、named capture groups (RegExp)(15)、`Number.EPSILON`(17)、`Number.isFinite`(17)、`Number.isInteger`(17)、`Number.isNaN`(17)、`Number.isSafeInteger`(17)、`Number.MAX_SAFE_INTEGER`(17)、`Number.MIN_SAFE_INTEGER`(17)、`Number.parseFloat`(17)、`Number.parseInt`(17)、`Object.assign`(5)、`Object.entries`(5)、`Object.fromEntries`(5)、`Object.getOwnPropertyDescriptors`(5)、`Object.getOwnPropertySymbols`(5)、`Object.is`(5)、`Object.setPrototypeOf`(5)、`Object.values`(5)、**Promise** promises(8)、Proxy(14)、Reflect(14)、RegExp flags property(15)、RegExp lookbehind assertions(15)、RegExp match indices(19)、RegExp named capture groups(15)、RegExp `s` flag(15)、RegExp `u` flag(15)、RegExp Unicode code point escapes(15)、RegExp Unicode property escapes(15)、RegExp `y` flag(15)、`s` flag (RegExp)(15)、"safe" integers (number)(17)、Set(12)、setting object prototype(5)、`SharedArrayBuffer`(16)、stable array sort(11)、String HTML methods (Annex B)(17)、`String.fromCodePoint`(10)、`String.prototype.codePointAt`(10)、`String.prototype.endsWith`(10)、`String.prototype.includes`(10)、`String.prototype.match` update(10)、`String.prototype.matchAll`(17)、`String.prototype.normalize`(10)、`String.prototype.padEnd`(10)、`String.prototype.padStart`(10)、`String.prototype.repeat`(10)、`String.prototype.replace` update(10)、`String.prototype.replaceAll`(19)、`String.prototype.search` update(10)、`String.prototype.split` update(10)、`String.prototype.startsWith`(10)、`String.prototype.substr` (Annex B)(17)、`String.prototype.trimEnd`(10)、`String.prototype.trimLeft` (Annex B)(10)、`String.prototype.trimRight` (Annex B)(10)、`String.prototype.trimStart`(10)、`String.raw`(10)、**Symbol**(5)、Symbol description property(17)、`Symbol.asyncIterator`(9)、`Symbol.hasInstance`(17)、`Symbol.isConcatSpreadable`(17)、`Symbol.iterator`(6)、`Symbol.match`(10)、`Symbol.replace`(10)、`Symbol.search`(10)、`Symbol.species`(4)、`Symbol.split`(10)、`Symbol.toPrimitive`(5)、`Symbol.toStringTag`(5)、`Symbol.unscopables`(17)、typed arrays(11)、`u` flag (RegExp)(15)、Unicode code point escapes (RegExp)(15)、Unicode property escapes (RegExp)(15)、**WeakMap**(12)、**WeakRef**(19)、WeakSet(12)、well-known Symbols(5)、`y` flag (RegExp)(15)

### MISCELLANEOUS（杂项）

`<<<PAGE 593>>>`

> [!note] 这一类是"不好归类"的：遗留/浏览器专属行为、规范文本级改动、以及第 17 章的杂项
> `__defineGetter__` (Annex B)(17)、`__defineSetter__` (Annex B)(17)、`__lookupGetter__` (Annex B)(17)、`__lookupSetter__` (Annex B)(17)、`__proto__` (Annex B)(5)、array iteration(6)、`document.all` behavior (Annex B)(17)、function declarations in blocks(3)、hashbang support(19)、HTML-like comments (Annex B)(17)、JSON: Unicode escapes for unpaired surrogates(17)、JSON: Unicode line breaks(17)、RegExp tweaks (Annex B)(17)、string iteration(10)、tail call optimization(17)、workers as modules(13)

> [!info] 关于原书 **INDEX（索引，p595–p606）** 与语料后续内容
> 按处理规则，**索引不做转换**。原书正文即止于附录（p594）与索引（p595–p606）、以及 p607 的 Wiley 最终用户许可协议说明。
>
> **语料污染说明（非原书内容）**：本语料在 p607 之后（约第 28178 行起）**混入了另一本书的内容**——*JavaScript: The Definitive Guide*（第 7 版）第 15 章 "JavaScript in Web Browsers" 及其后续章节，一直延续到语料末尾（p865 / 第 39440 行）。这部分**不属于**《JavaScript: The New Toys》，**未作转换**。

## 复习检查清单

> [!tip] 用法
> 按章勾选。若某一章有超过 2 项答不上来，回到对应章节重读该节。

### 基础与流程（第 1–2 章）
- [ ] 能说清 **TC39** 的 **5 个阶段**（Stage 0–4）各自含义，以及"进入规范前要有多个实现"的价值
- [ ] 能解释为什么 `enumerate` trap 与 TCO 的遭遇能印证新流程的价值
- [ ] 知道 Babel 在流程中的定位，以及"转译 + 目标环境支持"的决策方式
- [ ] `let` / `const` 的**块级作用域**、**TDZ**、**不重复声明**、`const` 的"绑定不可变 ≠ 值不可变"
- [ ] 循环里的 `let` 为何每次迭代都有新绑定（闭包陷阱的解法）
- [ ] `var` 的函数/全局作用域、提升、与 `let` 的差别

### 函数与类（第 3–4 章）
- [ ] 默认参数值（惰性求值、TDZ）、剩余参数、参数列表尾逗号
- [ ] 箭头函数的**四条**关键性质（尤其 `this` 是词法的、没有 `prototype`）
- [ ] 块内函数声明、`name` 属性推断规则
- [ ] `class` 语法与 ES5 构造函数写法的对应关系；`extends` / `super` / `new.target`
- [ ] **子化内置类型**（`Error`、`Array`）；`Reflect.construct` 为何是类语法之外的另一条路
- [ ] `Symbol.species` 的作用；静态方法与实例方法的区别

### 对象、Symbol、迭代、解构（第 5–7 章）
- [ ] `Object.assign` / `entries` / `fromEntries` / `getOwnPropertyDescriptors` / `getOwnPropertySymbols` / `is` / `setPrototypeOf` / `values`
- [ ] 属性顺序规则；简写属性；计算属性名；方法语法
- [ ] **Symbol** 的语义、well-known symbols、`Symbol.toPrimitive` / `toStringTag`、`description`
- [ ] 迭代协议：`Symbol.iterator`、`for-of`、可迭代对象 vs 迭代器
- [ ] 生成器：`function*`、`yield`、`yield*`、提前终止（`return()`/`throw()`）
- [ ] 解构的数组/对象/参数形式、默认值、剩余语法、与展开语法的对照

### Promise 与异步（第 8–9 章）
- [ ] **Promise** 三态、executor、thenable、微任务 vs 宏任务
- [ ] `then` / `catch` / `finally` 的链式与返回值规则；`then` 的两参数形式
- [ ] `Promise.all` / `race` / `allSettled` / `any` 的语义差别
- [ ] **七条** Promise 反模式；"要么处理错误，要么把链传给调用者"
- [ ] async 函数的**四大特性**；`await` 消费 thenable；`return await` 的取舍
- [ ] `filter` + async 的经典陷阱及其解法
- [ ] **异步迭代**：`Symbol.asyncIterator`、`%AsyncIteratorPrototype%`、异步生成器、`for-await-of`

### 字符串、数组、集合、模块（第 10–13 章）
- [ ] 模板字面量与标签函数；`String.raw`；ASI 陷阱
- [ ] **码位 vs 码元**、代理对、`normalize` 四种形式
- [ ] `repeat` / `startsWith` / `endsWith` / `includes` / `padStart` / `padEnd` / `trimStart` / `trimEnd` / `matchAll`
- [ ] `Array.of` / `from` / `keys` / `values` / `entries` / `copyWithin` / `find` / `findIndex` / `fill` / `includes` / `flat` / `flatMap`；**稳定排序（ES2019）**
- [ ] 11 种 typed array、值转换（模 vs 余数）、`ArrayBuffer`、字节序、`DataView`、`subarray`
- [ ] Map / Set 的键相等性（`SameValueZero`、`-0`）、**WeakMap** / WeakSet 的四类用例
- [ ] ESM：说明符、命名/默认导出、重命名、再导出、`export * as ns`、命名空间对象
- [ ] 加载三阶段（Fetching/Parsing → Instantiation → Evaluation）、TDZ 与循环依赖
- [ ] 动态 `import()`、tree shaking、`import.meta`、worker 模块

### 反射、正则、共享内存（第 14–16 章）
- [ ] **Reflect** 的四点价值；`Reflect` vs `Object` 的两条系统性差异
- [ ] **Proxy** 的 **13 个 trap** 及各自的不变量；`Proxy.revocable`
- [ ] "共享的是内存，不是对象"；隐藏属性为何需要 6 个 trap
- [ ] `flags`、`y` / `u` / `s` 三个新标志
- [ ] 命名捕获组、`\k<name>`、`$<name>`；后行断言及其**从右往左**的三个后果
- [ ] 码点转义 `\u{…}`、Unicode 属性转义 `\p{…}` / `\P{…}`
- [ ] `SharedArrayBuffer` 的两个 HTTP 头与 Spectre/Meltdown 背景
- [ ] `Atomics` 的 store/load、add 等 RMW 操作、`exchange`/`compareExchange`、`wait`/`notify`
- [ ] 为什么"**在你知道真的需要之前不要用共享内存**"（实测数字 350/380 与 10k/18k）

### 杂项与前瞻（第 17–19 章）
- [ ] **BigInt**：两个用例、`n` 后缀、不可与 Number 混用、`asIntN`/`asUintN`
- [ ] 二进制/八进制字面量；`**` 的优先级陷阱（`-2**2` 是语法错误）
- [ ] 安全整数、`Number.EPSILON`、`Number.isXxx` 系列、`globalThis`
- [ ] **空值合并** `??` 与 `||` 的差别；**可选链** `?.` 的三种形式与"`?` 紧跟可能 nullish 的东西"
- [ ] 尾调用优化：为什么你不能依赖它（栈追踪是卡点）
- [ ] **私有字段** / 私有方法与访问器 / 静态私有成员；Private Name 与 `[[PrivateFieldValues]]`
- [ ] **WeakRef** + `FinalizationRegistry`：为什么不能用清理回调管理外部资源
- [ ] **顶层await**：语义、求值顺序影响、错误处理的"隐式传播"
- [ ] `replaceAll`、RegExp match indices、数值分隔符、hashbang

## 相关笔记

> [!note] 横向关联（复习时可跳转）
> **语言基础**：[[JavaScript]]、**ECMAScript 版本演进**、**TC39**、**Babel 与转译**
> **异步**：**Promise**、**异步编程**、**异步迭代**、**事件循环与任务队列**、**顶层await**
> **对象与元编程**：**Proxy与Reflect**、**Symbol**、**属性描述符**、**迭代器与生成器**
> **数据与集合**：**Map与Set**、**WeakMap**、**WeakRef**、**TypedArray 与 ArrayBuffer**
> **类与封装**：**类与继承**、**私有字段**、**装饰器提案**
> **语法糖**：**解构赋值**、**可选链**、**空值合并**、**模板字面量**
> **内置对象**：**BigInt**、**globalThis**、**正则表达式**、**Unicode与字符编码**
> **并发与性能**：**Web Worker**、**共享内存与 Atomics**、**内存管理与垃圾回收**、**尾调用优化**
> **工程化**：**ES Modules**、**tree shaking**、**import.meta**

