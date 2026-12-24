---
title: "Programming TypeScript: Making Your JavaScript Applications Scale"
source: "97712ba4462e41b2.txt"
author: "Boris Cherny"
tags:
  - 前端/JavaScript
  - TypeScript/语言
  - TypeScript/类型系统
  - TypeScript/工程实践
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 433
status: 已精读
rating: 核心必复习
source_chars: 545992
---

# Programming TypeScript: Making Your JavaScript Applications Scale

> [!abstract] 全书主线
> 一本书解决两件事：**TypeScript 语言本身怎么工作（理论）** + **怎么写生产级 TypeScript（实践）**。
> 主线推进顺序：**为什么需要类型安全（第 1 章）→ 编译器与类型系统如何工作（第 2 章）→ 有哪些类型（第 3 章）→ 函数（第 4 章）→ 类与接口（第 5 章）→ 高级类型（第 6 章）→ 错误处理（第 7 章）→ 异步（第 8 章）→ 前后端框架（第 9 章）→ 命名空间与模块（第 10 章）→ 与 JS 互操作（第 11 章）→ 构建与运行（第 12 章）+ 附录 A–G**。
> 全书的"隐藏主角"是 **类型推断（inference）与 **结构化类型**（structural typing）**：TS 之所以好用，是因为它**尽量替你推断类型**，并且**只看形状不看名字**。
> 贯穿全书的工程信条：**avoid `any` like fire**（像躲火一样躲开 `any`），能推断就别显式标注，`strict` 全开。

---

## 目录概览

| 编号 | 章 / 附录 | 页码 | 复习优先级 |
|---|---|---|---|
| 1 | Introduction | p13 | 一般（建立动机） |
| 2 | TypeScript: A 10_000 Foot View | p17 | 核心（编译器 + 类型系统 + 工程搭建） |
| 3 | All About Types | p31 | 核心（类型全景） |
| 4 | Functions | p70 | 核心 |
| 5 | Classes and Interfaces | p119 | 核心 |
| 6 | Advanced Types | p157 | 核心（最难） |
| 7 | Handling Errors | p216 | 重点 |
| 8 | Asynchronous Programming, Concurrency, … | p234 | 重点 |
| 9 | Frontend and Backend Frameworks | p268 | 一般 |
| 10 | Namespaces.Modules | p287 | 一般 |
| 11 | Interoperating with JavaScript | p306 | 重点 |
| 12 | Building and Running TypeScript | p331 | 重点 |
| 13 | Conclusion | p354 | 选读 |
| A | Type Operators | p356 | 工具表 |
| B | Type Utilities | p358 | 工具表 |
| C | Scoped Declarations | p359 | 选读 |
| D | Recipes for Writing Declaration Files for Third-Party | p361 | 重点 |
| E | Triple-Slash Directives | p370 | 选读 |
| F | TSC Compiler Flags for Safety | p373 | 重点 |
| G | TSX | p375 | 选读 |

> [!tip] 怎么用这份笔记复习
> 1. 每章先看 `[!abstract]` 拿主线，再看 `[!note]` 记考点，最后做 `[!question]` 自测。
> 2. **代码块建议原样默写一遍**——这本书的精华全在代码里（报错编号 `TSxxxx` 尤其值得记）。
> 3. 第 6 章 + 附录 A/B 是全书难度峰值，建议单独抽出第二轮复习。

## 前言与约定（p6）

> [!note] 本书目标读者与立场
> 面向**所有程序员**（JS / C# / Java / Python / Ruby / Haskell），只要求懂函数、变量、类、错误这些基础。
> 两个 aim：**①深入理解 TypeScript 语言如何工作（理论）；②大量生产实践建议（实践）**。
> 前几章几乎纯理论，后几章几乎纯实践。

**作者推荐的编码风格（"你应该也这么做"的部分）**

| 建议 | 说明 |
|---|---|
| 用最新 JS 语法（**esnext**） | 与最新标准对齐、提升互操作性与可搜索性、降低新人上手成本；可用箭头函数、Promise、generator |
| 数据结构尽量**不可变**，用展开 `...` | 例：`let p = {...o, k: 3}` 而不是 `o.k = 3` |
| **一切都应有类型，能推断就推断** | 别滥用显式类型——显式类型会把错误类型"贴创可贴"盖住 |
| 保持代码**可复用、泛型化** | 多态（polymorphism）是最好的朋友 |

**作者个人风格（不必照抄）**：只在必要时用分号；缩进 2 空格；短变量名 `a / f / _`。

> [!warning] 易错点：本书里 "value" 的含义
> JS 不暴露指针/引用，而是 **value（不可变：string/number/boolean）** 与 **reference（常可变：array/object/function）**。
> 本书说 "value" 时**通常笼统指代二者之一**。

- 练习答案仓库：`https://github.com/bcherny/programming-typescript-answers`
- 勘误页：`https://oreil.ly/programming-typescript`
- ISBN：**978-1-492-03765-1**，2019-04-18 第一版首发。

---

## 第 1 章 Introduction（p13）

> [!abstract] 本章主线
> 回答一个问题：**"safer" 到底指什么？** → 指 **类型安全（type safety）**。
> TypeScript 的真正卖点不是"报错信息更好"，而是**报错的时机提前了：在编辑器里、你打字的同时**。

### 1.1 类型安全的定义（p13）

> [!note] TYPE SAFETY（核心定义）
> **Using types to prevent programs from doing invalid things.**
> ——用类型阻止程序做**无效**的事。

"无效"的典型例子（必背 4 条）：

1. 把 **number 和 list 相乘**
2. 函数需要 **对象数组**，却传了 **字符串数组**
3. 调用对象上**根本不存在**的方法
4. import 一个**刚被移动过**的模块

> [!warning] 注解 1（p15）
> "invalid" 的含义因语言而异：从"运行时会崩"到"不会崩但明显荒谬"，都算。

### 1.2 JavaScript 的"将错就错" vs TypeScript 的"当场报错"（p14）

**同样三段代码，两种语言的反应对比：**

| 代码 | JavaScript | TypeScript |
|---|---|---|
| `3 + []` | 静默求值为字符串 `"3"` | **Error TS2365**: Operator '+' cannot be applied to types '3' and 'never[]' |
| `let obj = {}`<br>`obj.foo` | 静默求值为 `undefined` | **Error TS2339**: Property 'foo' does not exist on type '{}' |
| `function a(b) { return b/2 }`<br>`a("z")` | 静默求值为 `NaN` | **Error TS2345**: Argument of type '"z"' is not assignable to parameter of type 'number' |

```typescript
// JavaScript：尽力而为，不抛异常
3 + []            // 求值为字符串 "3"
let obj = {}
obj.foo           // 求值为 undefined
function a(b) {
  return b/2
}
a("z")            // 求值为 NaN
```

```typescript
// TypeScript：加了类型标注后，编辑器里立刻报错
3 + []            // Error TS2365: Operator '+' cannot be applied to types '3'
                  // and 'never[]'.
let obj = {}
obj.foo           // Error TS2339: Property 'foo' does not exist on type '{}'.
function a(b: number) {
  return b / 2
}
a("z")            // Error TS2345: Argument of type '"z"' is not assignable to
                  // parameter of type 'number'.
```

> [!note] 核心考点：错误发现的**时差**
> JS 只在**你真正运行程序时**才告诉你错了（浏览器测试 / 用户访问 / 单测）。
> TS 在**你打字时**就在编辑器里给红色波浪线 → 不必依赖单测、smoke test 或同事帮你发现。

### 1.3 类型安全带来的思维转变（p15）

- 你会**先在类型层面（type level）勾勒程序，再在值层面（value level）填充实现**。
- 你会**在设计程序时就考虑边界情况**，而不是事后补。
- 结果：程序更简单、更快、更易理解、更易维护。
- 额外收益：**消灭掉整类类型相关 bug**，并且**让大约一半的单元测试变得不必要**。

> [!info] 术语预告
> "type level" 的含义后续章节深入展开（见 **类型系统**、**泛型**）。

---

## 第 2 章 TypeScript: A 10_000 Foot View（p17）

> [!abstract] 本章主线
> 三件事：**①TSC 怎么编译（多了一步 typecheck）→ ②TS 类型系统有什么特点（可标注可推断、渐进式、结构化）→ ③怎么把工程搭起来（tsconfig.json + tslint.json + index.ts）**。
>
> [!tip] 章名彩蛋
> 章名里的 `10_000` 用了 **numeric separator**（数字分隔符，见 3.2.4 的 TIP）——作者全书贯彻"用最新 esnext 语法"。

### 2.1 The Compiler（p17）

**通用编译流程（大多数语言）三步：**

1. Program is **parsed** into an **AST**（抽象语法树；忽略空白、注释、tabs vs spaces）。
2. AST is **compiled** to **bytecode**。
3. Bytecode is **evaluated** by the **runtime**。

> [!note] TypeScript 特殊在哪
> **TS 不直接编译成字节码，而是编译成 JavaScript 代码**，然后照常在浏览器 / NodeJS 里运行。

**关键插曲：类型检查（typecheck）**

> [!note] TYPECHECKER（核心定义）
> **A special program that verifies that your code is typesafe.**
> ——一个专门校验你的代码是否类型安全的程序。
> 时机：**TSC 为程序生成 AST 之后、emit 代码之前**。

**完整流程（图 2-1，p19）：**

1. TSC 把源码 parse 成 AST
2. TSC **typecheck**（用到类型）
3. TSC **emit** JavaScript（**不用类型**）
4. JS runtime parse 成 AST
5. JS runtime 编译成 bytecode
6. JS runtime 求值

> [!info] 建议复习原书图表：第 19 页 - 图 2-1 Compiling and running TypeScript
> 一句话概括：**步骤 1–3 由 TSC 完成，步骤 4–6 由浏览器 / NodeJS 里的 JS 引擎完成**；
> 核心结论是**类型只参与步骤 1–2，emit（步骤 3）根本不看类型**——所以你怎么改类型都不会影响产出物。

> [!warning] 易错点（全书最重要的架构事实之一）
> **TSC 编译 TS → JS 时不看你的类型。** 因此：
> - 类型**永远不会影响生成的输出**；
> - 类型**只用于 typechecking**；
> - 于是可以放心地反复试验、更新、改进类型，而**不会破坏应用**。

> [!note] 补充（NOTE，p19）
> JS 的编译器和运行时通常被揉进一个程序，叫 **engine**：**V8**（NodeJS / Chrome / Opera）、**SpiderMonkey**（Firefox）、**JSCore**（Safari）、**Chakra**（Edge）。这正是 JS "看起来像解释型语言"的原因。

### 2.2 The Type System（p20）

> [!note] TYPE SYSTEM（核心定义）
> **A set of rules that a typechecker uses to assign types to your program.**
> ——typechecker 用来给你的程序指派类型的一套规则。

**两大类类型系统**：①必须显式标注；②自动推断。TS **两者兼取**。

**标注（annotation）形式：`value: type`**

```typescript
// 显式标注：注释是 TypeScript 实际推断出的类型
let a: number = 1                // a is a number
let b: string = 'hello'          // b is a string
let c: boolean[] = [true, false] // c is an array of booleans

// 交给 TypeScript 推断：类型完全一样！
let a = 1                        // a is a number
let b = 'hello'                  // b is a string
let c = [true, false]            // c is an array of booleans
```

> [!tip] 本书约定（NOTE，p21）
> **好风格 = 让 TypeScript 尽可能多地替你推断，把显式类型压到最少。**

### 2.3 TypeScript Versus JavaScript（p21）

> [!note] 表 2-1（p21，必背）：JS 与 TS 类型系统对比
>
> | 类型系统特性 | JavaScript | TypeScript |
> |---|---|---|
> | How are types bound?（类型如何绑定） | **Dynamically**（动态） | **Statically**（静态） |
> | Are types automatically converted?（是否自动转换） | **Yes** | **No（mostly）** |
> | When are types checked?（何时检查） | **At runtime** | **At compile time** |
> | When are errors surfaced?（何时暴露错误） | **At runtime（mostly）** | **At compile time（mostly）** |

##### 2.3.1 How are types bound?（p21）

| 要点 | 说明 |
|---|---|
| 动态绑定 | JS 必须**真的运行程序**才知道类型；运行前 JS 不知道类型 |
| **渐进类型（gradually typed）** | TS 在**编译期知道全部类型时效果最好**，但**不要求知道全部类型也能编译** |
| 渐进类型的代价 | 无类型程序里 TS 仍能推断一部分、抓一部分错，但**大量错误会漏给用户** |
| 用途 | 极适合**把遗留 JS 代码库渐进迁移到 TS**（见第 11 章） |

> [!warning] 目标值
> 除非你**正在迁移**代码库，否则应追求 **100% type coverage**。本书默认如此（除非特别说明）。

##### 2.3.2 Are types automatically converted?（p22）

JS **弱类型**，会套用一堆规则猜你"真正想干什么"。以 `3 + [1]` 为例，JS 的 5 步：

1. 发现 `3` 是 number，`[1]` 是 array
2. 因为用了 `+`，假定你想做**拼接**
3. 把 `3` 隐式转成字符串 `"3"`
4. 把 `[1]` 隐式转成字符串 `"1"`
5. 拼接得到 `"31"`

```typescript
3 + [1]                          // 求值为 "31"
(3).toString() + [1].toString()  // 求值为 "31"（更显式，省掉第 1/3/4 步）
```

```typescript
// 同样的代码过 TSC：
3 + [1]                          // Error TS2365: Operator '+' cannot be applied to
                                 // types '3' and 'number[]'.
(3).toString() + [1].toString()  // 求值为 "31"（TS 不拦你）
```

> [!note] 核心结论
> **如果你做的事看起来不对，TS 就抱怨；如果你显式表达了意图，TS 就让开。**
> 隐式转换是 JS 程序员最难追踪的错误来源，也让**跨大团队扩展代码**变难（每个人都要理解代码里的隐式假设）。
> **In short: if you must convert types, do it explicitly.**（要转就显式转。）

##### 2.3.3 When are types checked?（p22）

- JS 大多数地方**不关心你给什么类型**，尽力转换。
- TS 在**编译期** typecheck（即第 2 章开头列表里的第 2 步），**不需要运行代码**就能看到错误。
- **代码编译不过 = 强烈信号：你写错了，先修再跑。**

> [!info] 建议复习原书图表：第 24 页 - 图 2-2 TypeError reported by VSCode
> 一句话概括：装了 TypeScript 扩展后，错误以**红色波浪线**形式**边打字边出现**；
> 核心结论是**"写码—发现错误—修错误"的反馈回路被极大加速**。

##### 2.3.4 When are errors surfaced?（p23）

| 语言 | 错误暴露时机 | 最好的情况 | 最坏的情况 |
|---|---|---|---|
| JavaScript | **运行时**（抛异常 / 隐式转换） | 单元测试里发现 | 用户愤怒的邮件 |
| TypeScript | **编译时**（语法错误 + 类型错误） | 编辑器里、打字当下 | — |

> [!warning] TS 抓不到的错误（别迷信类型）
> **栈溢出、网络断连、畸形的用户输入** 等仍会产生**运行时异常**。
> TS 做的是：**把原本在纯 JS 世界里属于运行时的错误，尽量提前变成编译时错误。**

### 2.4 Code Editor Setup（p24）

**搭建步骤（原样保留命令）：**

```bash
# Create a new folder
mkdir chapter-2
cd chapter-2

# Initialize a new NPM project (follow the prompts)
npm init

# Install TSC, TSLint, and type declarations for NodeJS
npm install --save-dev typescript tslint @types/node
```

| 组件 | 说明 |
|---|---|
| 编辑器 | 作者推荐 **VSCode**；也可 Sublime Text / Atom / Vim / WebStorm |
| **TSC** | 本身是**用 TypeScript 写的命令行应用**（因此属于自托管编译器 self-hosting compiler），需要 **NodeJS** 才能跑 |
| **NPM** | NodeJS 自带；管理依赖 + 编排构建 |
| **TSLint** | TypeScript 的 linter |

### 2.5 tsconfig.json（p25）

**每个 TS 项目根目录都应有 `tsconfig.json`**，它定义：哪些文件要编译、编译到哪个目录、emit 哪个版本的 JS。

```json
{
  "compilerOptions": {
    "lib": ["es2015"],
    "module": "commonjs",
    "outDir": "dist",
    "sourceMap": true,
    "strict": true,
    "target": "es2015"
  },
  "include": [
    "src"
  ]
}
```

> [!note] 表 2-2（p26，必背）：tsconfig.json 选项
>
> | 选项 | 含义 |
> |---|---|
> | `include` | TSC 应该去**哪些文件夹**找 TypeScript 文件 |
> | `lib` | TSC 假定运行环境里**存在哪些 API**（如 ES5 的 `Function.prototype.bind`、ES2015 的 `Object.assign`、DOM 的 `document.querySelector`） |
> | `module` | 编译到**哪种模块系统**（CommonJS、SystemJS、ES2015 等） |
> | `outDir` | 生成的 JS 放到**哪个文件夹** |
> | `strict` | **尽可能严格地检查非法代码**，强制所有代码都被正确标注类型。本书所有示例都开，你的项目也该开 |
> | `target` | 编译到**哪个 JS 版本**（ES3、ES5、ES2015、ES2016 等） |

> [!tip] 什么时候才需要改 tsconfig（p26）
> - 换模块打包器时调 `module` / `target`
> - 写浏览器端 TS 时给 `lib` 加 `"dom"`（第 12 章详讲）
> - 迁移存量 JS 时调严格度（见"Gradually Migrating from JavaScript to TypeScript"）
> - 完整选项列表见 TypeScript 官网；命令行选项：`./node_modules/.bin/tsc --help`
> - **用 `tsconfig.json` 的好处是可以把配置签进源码管理（source control）**
> - 以后建项目可用 `./node_modules/.bin/tsc --init` 自动生成

### 2.6 tslint.json（p27）

```bash
./node_modules/.bin/tslint --init
```

```json
{
  "defaultSeverity": "error",
  "extends": [
    "tslint:recommended"
  ],
  "rules": {
    "semicolon": false,
    "trailing-comma": false
  }
}
```

> [!note] 为什么要 TSLint（NOTE，p27）
> 可选但**强烈建议**：统一代码风格，**最重要的是让你免于在 code review 时和同事争论风格**。
> 可加自定义规则，或装额外 preset（如 ReactJS）。

### 2.7 index.ts（p28）

```bash
mkdir src
touch src/index.ts
```

**项目目录结构：**

```
chapter-2/
├──node_modules/
├──src/
│ └──index.ts
├──package.json
├──tsconfig.json
└──tslint.json
```

```typescript
console.log('Hello TypeScript!')
```

```bash
# Compile your TypeScript with TSC
./node_modules/.bin/tsc

# Run your code with NodeJS
node ./dist/index.js
```

输出：`Hello TypeScript!`

> [!tip] 两个提速捷径（TIP，p29）
> 1. 装 **ts-node**，一条命令同时编译 + 运行。
> 2. 用脚手架 **typescript-node-starter** 快速生成目录结构。

### 2.8 Exercises（p29）

```typescript
let a = 1 + 2
let b = a + 3
let c = {
  apple: a,
  banana: b
}
let d = c.apple * 4
```

- 悬停 `a, b, c, d` 观察推断结果：`a: number`、`b: number`、`c` 是**有具体形状的对象**、`d: number`（图 2-3，p30）。
- 练习目标：①制造一个红色波浪线（"throwing a TypeError"）→ ②读懂它 → ③修好它。
- 进阶挑战：**写一段 TypeScript 推断不出类型的代码**。

> [!info] 建议复习原书图表：第 30 页 - 图 2-3 TypeScript inferring types for you
> 一句话概括：编辑器悬停即显示 TS 为每个变量推断出的类型；
> 核心结论是**对象字面量会被推断出结构化形状 `{apple: number, banana: number}`，而不是 `object`**——这就是 **结构化类型** 的直接体现。

> [!note] 章末注释里的类型系统光谱（注 1，p30，值得记）
> **JavaScript / Python / Ruby**：运行时推断类型。
> **Haskell / OCaml**：编译期推断并检查缺失的类型。
> **Scala / TypeScript**：需要少量显式类型，其余编译期推断 + 检查。
> **Java / C**：几乎全部需要显式标注，编译期检查。

---

## 第 3 章 All About Types（p31）

> [!abstract] 本章主线
> **TYPE = 一组值 + 你能对这些值做的事。**
> 本章遍历 TS 支持的全部类型：**`any` → `unknown` → `boolean` → `number` → `bigint` → `string` → `symbol` → 对象（含 object 字面量、可选属性、索引签名、只读）→ 类型别名 / 联合 / 交叉 → 数组 → 元组 → `null`/`undefined`/`void`/`never` → 枚举**。
> 两条暗线：**①类型字面量（type literal）让 TS 能表达"单个值"的类型；②**类型推断** 的宽窄由 `let`/`const` 与可变性决定。**

### 3.1 TYPE 的定义（p31）

> [!note] TYPE（核心定义，必背）
> **A set of values and the things you can do with them.**
> ——一组值，以及你能对它们做的事。

| 类型 | 值的集合 | 可执行的操作 |
|---|---|---|
| `boolean` | 全部布尔值（就两个：`true`、`false`） | `\|\|`、`&&`、`!` |
| `number` | 全部数字 | `+ - * / % \|\| && ?`，以及 `.toFixed`、`.toPrecision`、`.toString` 等方法 |
| `string` | 全部字符串 | `+`、`\|\|`、`&&`，以及 `.concat`、`.toUpperCase` 等方法 |

> [!warning] 关键推论
> 看到某个东西是类型 `T` 时，你不仅知道**它是 T**，还知道**你能（和不能）用它做什么**。
> typechecker 判断合法性的依据就是：**你用了哪些类型、以及你怎么用它们**。

> [!info] 建议复习原书图表：第 32 页 - 图 3-1 TypeScript's type hierarchy
> 一句话概括：一张图列出 TS 全部类型及其层级关系；
> 核心结论是**`any` / `unknown` 处在层级顶端（代表任意值），`never` 在底端（代表无值）**——复习时用它快速定位每个类型的位置。

### 3.2 Talking About Types（p32）

```typescript
function squareOf(n) {
  return n * n
}
squareOf(2)     // 求值为 4
squareOf('z')   // 求值为 NaN
```

```typescript
function squareOf(n: number) {
  return n * n
}
squareOf(2)     // 求值为 4
squareOf('z')   // Error TS2345: Argument of type '"z"' is not assignable to
                // parameter of type 'number'.
```

**描述类型的三种说法（必背，第 6 章会形式化）：**

1. `squareOf` 的参数 `n` **被约束（constrained）为 `number`**。
2. 值 `2` 的类型**可赋值（assignable）给** `number`（等价说法：**compatible with**）。
3. 也可以从**界（bounds）**理解：我们告诉 TS `n` 的**上界是 `number`**，传入的值**最多只能是 number**；如果"比 number 更多"（比如可能是 number 也可能是 string），就不可赋值。

> [!note] 核心结论
> **没有类型标注 → 参数不受约束**，可以传任何类型。
> **一旦加上约束 → TS 会校验每一处调用**，实参类型必须可赋值给形参类型。

### 3.3 The ABCs of Types（p34）

本章要覆盖的**类型语言特性**：**type aliases（类型别名）、union types（联合）、intersection types（交叉）**。

#### 3.3.1 `any`（p34）

> [!note] 定义
> `any` 是**所有值的集合**，你可以对它做任何事（加减乘除、调 `.pizza()`……）。
> 它是**当你和 typechecker 都搞不清类型时的默认类型**，属于**最后手段（last resort）**。

> [!warning] 为什么必须躲开 `any`（"Avoid `any` like fire"）
> `any` 让你的值**表现得像在普通 JavaScript 里一样**，**彻底阻止 typechecker 发挥作用**。
> 一旦放 `any` 进代码，你就是**在盲飞（flying blind）**。

```typescript
let a: any = 666            // any
let b: any = ['danger']     // any
let c = a + b               // any
```

> [!note] 注意上面第 3 行
> 本该报错（为什么要拿 number 加 array？），**但因为你说过这是两个 `any`，TS 不报**。

**两条 `any` 的规则：**

1. 要用 `any`，**必须显式标注**（`: any`）——这是你告诉 TS"我知道我在干什么"的方式。
2. 若 **TS 自己推断出某个值是 `any`**（例如**忘了标注函数参数**、或**导入了无类型的 JS 模块**），它会**抛编译时异常**并给红色波浪线。

> [!note] TSC FLAG: noImplicitAny（p35）
> **默认 TS 很宽松，不会抱怨它推断为 `any` 的值。**
> 想让它抱怨隐式 `any`，必须在 `tsconfig.json` 里开启 **`noImplicitAny`**。
> `noImplicitAny` 属于 `strict` 家族，**开了 `strict` 就自动包含**。

#### 3.3.2 `unknown`（p35）

> [!note] 定义与性格（作者的比喻）
> 如果 `any` 是《教父》，那 `unknown` 就是《惊爆点》里基努·里维斯扮演的卧底 FBI 探员 Johnny Utah：
> **混在坏蛋里很随和，但骨子里尊重法律、站在好人这边。**

**`unknown` 支持的操作（就这么点）：**

- 比较：`==`、`===`、`||`、`&&`、`?`
- 取反：`!`
- **精炼（refine）**：用 JS 的 `typeof` / `instanceof` 检查它到底是什么（见"Refinement"）

```typescript
let a: unknown = 30         // unknown
let b = a === 123           // boolean
let c = a + 10              // Error TS2571: Object is of type 'unknown'.
if (typeof a === 'number') {
  let d = a + 10            // number
}
```

**`unknown` 的四条使用规则：**

1. **TS 永远不会把某个值推断为 `unknown`**——你必须显式标注（对应上面 `a`）。
2. **可以和 `unknown` 值做比较**（对应 `b`）。
3. **不能做任何"假定 unknown 是某个具体类型"的操作**（对应 `c`，报错 TS2571）。
4. **必须先向 TS 证明它真的是那个类型**（对应 `d`，`typeof` 精炼后 OK）。

> [!tip] 选型建议
> 少数"我真的不知道这个值是什么类型"的场景，**不要用 `any`，伸手拿 `unknown`**。

#### 3.3.3 `boolean`（p36）

```typescript
let a = true                // boolean
var b = false               // boolean
const c = true              // true
let d: boolean = true       // boolean
let e: true = true          // true
let f: true = false         // Error TS2322: Type 'false' is not assignable
                            // to type 'true'.
```

**四种声明 boolean 的方式：**

| # | 方式 | 例子 |
|---|---|---|
| 1 | 让 TS 推断为 `boolean` | `a`、`b` |
| 2 | 用 `const` 让 TS 推断为**具体布尔** | `c` → `true` |
| 3 | 显式标注为 `boolean` | `d` |
| 4 | 显式标注为**具体布尔（类型字面量）** | `e`、`f` |

> [!note] 使用频率（作者原话）
> 一般只用第 1 或第 2 种；**第 4 种很少用**——只有在它能**换来额外类型安全**时才用；**第 3 种你几乎永远不会用**。

> [!note] TYPE LITERAL（核心定义）
> **A type that represents a single value and nothing else.**
> ——只表示一个值、不表示其他任何值的类型。
> 上例里 `e` 的可能取值被从"所有布尔"收窄到"一个具体布尔"。

**`const` 为什么会推断出字面量类型？**
因为 **TS 知道：用 `const` 赋值的 primitive 其值永不改变**，于是推断**它能推断的最窄类型**——所以 `c` 是 `true` 而不是 `boolean`。详见 "Type Widening"。

> [!tip] 本章金句
> 类型字面量是**极强大的语言特性，能到处挤出额外安全性**；它让 TypeScript 在语言世界里独树一帜，"**是你可以拿去在 Java 朋友面前炫耀的东西**"。

#### 3.3.4 `number`（p37）

`number` = **全部数字的集合**：整数、浮点、正数、负数、`Infinity`、`NaN` 等。

```typescript
let a = 1234                // number
var b = Infinity * 0.10     // number
const c = 5678              // 5678
let d = a < b               // boolean
let e: number = 100         // number
let f: 26.218 = 26.218      // 26.218
let g: 26.218 = 10          // Error TS2322: Type '10' is not assignable
                            // to type '26.218'.
```

> [!note] 同样是四种方式，取舍与 boolean 一致
> ①让 TS 推断（最常用）→ ②`const` 推断具体数字 → ③显式 `number`（**没有好理由这么做**）→ ④显式具体数字。

> [!tip] TIP（p39）：numeric separators（数字分隔符）
> 处理长数字时用 `_` 分隔提升可读性，**类型位置和值位置都可以用**：
> ```typescript
> let oneMillion = 1_000_000        // 等价于 1000000
> let twoMillion: 2_000_000 = 2_000_000
> ```

#### 3.3.5 `bigint`（p39）

- 用途：**处理大整数而不遇到舍入误差**（rounding errors）。
- `number` 只能表示**不超过 $2^{53}$** 的整数，`bigint` 可以表示更大的整数。
- 支持：`+`、`-`、`*`、`/`、`%`、`<` 等。

```typescript
let a = 1234n               // bigint
const b = 5678n             // 5678n
var c = a + b               // bigint
let d = a < 1235            // boolean
let e = 88.5n               // Error TS1353: A bigint literal must be an integer.
let f: bigint = 100n        // bigint
let g: 100n = 100n          // 100n
let h: bigint = 100         // Error TS2322: Type '100' is not assignable
                            // to type 'bigint'.
```

> [!warning] WARNING（p39）
> 写作本书时，**`bigint` 尚未被所有 JavaScript 引擎原生支持**。
> 如果应用依赖 `bigint`，务必确认**目标平台是否支持**。

> [!note] 原文笔误标注
> 语料第 1038 行 "the number type can only represent whole numbers up to 2 ," —— 上标 `53` 在 PDF 抽取时丢失，正确表述为 **$2^{53}$**。

#### 3.3.6 `string`（p40）

```typescript
let a = 'hello'             // string
var b = 'billy'             // string
const c = '!'               // '!'
let d = a + ' ' + b + c     // string
let e: string = 'zoom'      // string
let f: 'john' = 'john'      // 'john'
let g: 'john' = 'zoe'       // Error TS2322: Type "zoe" is not assignable
                            // to type "john".
```

同样是四种方式，原则：**能推断就推断**。

#### 3.3.7 `symbol`（p40）

- 随 **ES2015** 引入。实践中**不常出现**。
- 用途：作为对象/Map 里**字符串 key 的替代品**，用于"**确保别人用的是正确的、well-known 的 key，而不是不小心设错的 key**"。
  - 例：给对象设默认迭代器 `Symbol.iterator`；运行时覆写"对象是否为某物实例"的判断 `Symbol.hasInstance`。

```typescript
let a = Symbol('a')         // symbol
let b: symbol = Symbol('b') // symbol
var c = a === b             // boolean
let d = a + 'x'             // Error TS2469: The '+' operator cannot be applied
                            // to type 'symbol'.
```

> [!note] `Symbol('a')` 的语义
> 创建一个**带给定名字的新 symbol**；该 symbol 是**唯一的**，用 `==` / `===` 与**任何其他 symbol 都不相等**——**哪怕你用完全相同的名字再创建一个**！

```typescript
const e = Symbol('e')                // typeof e
const f: unique symbol = Symbol('f') // typeof f
let g: unique symbol = Symbol('f')   // Error TS1332: A variable whose type is a
                                     // 'unique symbol' type must be 'const'.
let h = e === e             // boolean
let i = e === f             // Error TS2367: This condition will always return
                            // 'false' since the types 'unique symbol' and
                            // 'unique symbol' have no overlap.
```

**创建 unique symbol 的几种方式：**

1. 声明新 symbol 并赋给 **`const` 变量**（不能是 `let` / `var`）→ TS 推断为 **`unique symbol`**；编辑器里显示为 **`typeof 你的变量名`**，而不是 `unique symbol`。
2. 可以显式把 `const` 变量标注为 `unique symbol`。
3. 一个 unique symbol **永远等于它自身**。
4. TS **在编译期就知道**：一个 unique symbol 永远不会等于另一个 unique symbol。

> [!tip] 类比记忆
> 把 unique symbol 想成其他字面量类型（`1`、`true`、`"literal"`）——它是**表示 symbol 里某个特定"居民"的类型**。

#### 3.3.8 Objects（p41）

> [!note] STRUCTURAL TYPING（核心定义，必背）
> **A style of programming where you just care that an object has certain properties, and not what its name is (nominal typing).**
> ——只关心对象**有没有某些属性**，而不关心它**叫什么名字**（后者叫**名义类型 nominal typing**）。
> 在某些语言里也叫 **duck typing**（或："不以封面评判一本书"）。

> [!warning] 关键设计取舍
> TS 的对象类型**只描述对象的形状**，**无法区分**简单对象（`{}` 造的）和复杂对象（`new Blah` 造的）——**这是刻意为之**：JS 通常是结构化类型的，TS 因此**偏爱结构化风格而非名义类型风格**。

**第一种方式：把值声明为 `object`**

```typescript
let a: object = {
  b: 'x'
}
a.b   // Error TS2339: Property 'b' does not exist on type 'object'.
```

> [!warning] `object` 基本没用
> `object` **只比 `any` 窄一点点**：它只告诉你"这个值是个 JS 对象（且不是 `null`）"，别的什么都没说。

**第二种方式：object literal syntax（对象字面量语法）**

```typescript
let a = {
  b: 'x'
}            // {b: string}
a.b          // string

let b = {
  c: {
    d: 'f'
  }
}            // {c: {d: string}}
```

也可以在花括号 `{}` 里**显式描述形状**：

```typescript
let a: {b: number} = {
  b: 12
}            // {b: number}
```

> [!note] TYPE INFERENCE WHEN DECLARING OBJECTS WITH CONST（p44，重要反直觉点）
> ```typescript
> const a: {b: number} = {
>   b: 12
> }            // 依然是 {b: number}
> ```
> 你可能会惊讶：为什么 `b` 被推断成 `number` 而不是字面量 `12`？
> **原因：JS 对象是可变的（mutable），TS 无法保证你创建之后不会去更新它的字段。**
> 所以：**用 `const` 声明对象，不会像 primitive 那样让 TS 推断得更窄。**
> （如何"主动选择更窄的推断"，见 "Type Widening"。）

> [!note] 对象字面量语法的语义
> 它说的是：**"这里有个东西，具有这个形状。"** 这个东西可能是对象字面量，**也可能是一个类的实例**：
> ```typescript
> let c: {
>   firstName: string
>   lastName: string
> } = {
>   firstName: 'john',
>   lastName: 'barrowman'
> }
> ```

#### 3.3.9 对象：多余属性、缺失属性与可选字段（p45）

```typescript
class Person {
  constructor(
    public firstName: string,   // public is shorthand for
                                // this.firstName = firstName
    public lastName: string
  ) {}
}
c = new Person('matt', 'smith') // OK
```

> [!note] 结构化类型的直接后果
> `{firstName: string, lastName: string}` 描述的是**形状**；上面的对象字面量和 `Person` 类实例**都满足该形状**，所以 TS 允许把 `Person` 赋给 `c`。

```typescript
let a: {b: number}

a = {}  // Error TS2741: Property 'b' is missing in type '{}'
        // but required in type '{b: number}'.

a = {
  b: 1,
  c: 2  // Error TS2322: Type '{b: number; c: number}' is not assignable
}       // to type '{b: number}'. Object literal may only specify known
        // properties, and 'c' does not exist in type '{b: number}'.
```

> [!warning] 默认很严格
> 默认情况下 TS 对对象属性**相当严格**：你说对象应该有个 `number` 类型的 `b`，TS 就期望**有且仅有 `b`**。
> **少了会报（TS2741），多了也会报（TS2322：object literal may only specify known properties）。**

> [!note] DEFINITE ASSIGNMENT（p46）
> 先声明变量、后初始化是常见 JS 模式，TS 也支持，但它会确保**你用到该变量时它一定已被赋值**：
> ```typescript
> let i: number
> let j = i * 3  // Error TS2454: Variable 'i' is used before being assigned.
>
> let i
> let j = i * 3  // Error TS2532: Object is possibly 'undefined'.
> ```

#### 3.3.10 可选属性 `?` 与索引签名（p46）

```typescript
let a: {
  b: number
  c?: string
  [key: number]: boolean
}
```

读法：

- `a` 有一个 `number` 类型的属性 `b`；
- `a` **可能**有一个 `string` 类型的属性 `c`；**如果 `c` 被设置了，它也可能是 `undefined`**；
- `a` **可能有任意多个**值为 `boolean` 的**数字**属性。

```typescript
a = {b: 1}
a = {b: 1, c: undefined}
a = {b: 1, c: 'd'}
a = {b: 1, 10: true}
a = {b: 1, 10: true, 20: false}
a = {10: true}          // Error TS2741: Property 'b' is missing in type
                        // '{10: true}'.
a = {b: 1, 33: 'red'}   // Error TS2741: Type 'string' is not assignable
                        // to type 'boolean'.
```

> [!note] INDEX SIGNATURE（索引签名，核心定义）
> `[key: T]: U` 语法叫**索引签名**，是告诉 TS"这个对象可能包含更多 key"的方式。
> 读法：**"对这个对象，所有类型为 `T` 的 key 的值都必须是 `U` 类型。"**
> 作用：**在显式声明的 key 之外，安全地往对象里加更多 key。**

**索引签名唯一规则**：**索引签名 key 的类型 `T` 必须可赋值给 `number` 或 `string`**。

> [!tip] key 名字随便起
> 索引签名的 key **不必叫 `key`**，任何词都行：
> ```typescript
> let airplaneSeatingAssignments: {
>   [seatNumber: string]: string
> } = {
>   '34D': 'Boris Cherny',
>   '34E': 'Bill Gates'
> }
> ```

#### 3.3.11 `readonly` 只读属性（p48）

```typescript
let user: {
  readonly firstName: string
} = {
  firstName: 'abby'
}

user.firstName // string
user.firstName =
  'abbey with an e' // Error TS2540: Cannot assign to 'firstName' because it
                    // is a read-only property.
```

> [!note] 语义
> `readonly` = **字段被赋予初始值之后就不能再改**——相当于**给对象属性用的 `const`**。

#### 3.3.12 空对象类型 `{}` 与 `Object`（p48）

```typescript
let danger: {}
danger = {}
danger = {x: 1}
danger = []
danger = 2
```

> [!warning] 空对象类型的陷阱
> **除 `null` 和 `undefined` 之外的每一个类型，都可赋值给空对象类型 `{}`** —— 这让它很难用。
> **尽量避免空对象类型。**
> `Object`（大写）**基本等同于 `{}`**，同样**最好避免**。

> [!note] 声明对象的四种方式归纳（p48–49，必背）
>
> | # | 方式 | 何时用 |
> |---|---|---|
> | 1 | **Object literal notation**（如 `{a: string}`），也叫 **shape** | **当你知道对象可能有哪些字段**，或**所有值都是同一类型**时。→ **几乎总是用这个** |
> | 2 | **Empty object literal notation**（`{}`） | **尽量避免** |
> | 3 | **The `object` type** | 只想要"一个对象"、**不关心它有哪些字段**时 |
> | 4 | **The `Object` type** | **尽量避免** |
>
> 实践建议：**只坚持第 1 和第 3 种**；对第 2、4 种——用 linter 警告、code review 里吐槽、贴海报，用团队趁手的工具把它们**挡在代码库之外**。

> [!note] 表 3-1（p49）：这个值是合法的 `{}` / `object` / `Object` 吗？
>
> | Value | `{}` | `object` | `Object` |
> |---|---|---|---|
> | `{}` | Yes | Yes | Yes |
> | `['a']` | Yes | Yes | Yes |
> | `function () {}` | Yes | Yes | Yes |
> | `new String('a')` | Yes | Yes | Yes |
> | `'a'` | Yes | **No** | Yes |
> | `1` | Yes | **No** | Yes |
> | `Symbol('a')` | Yes | **No** | Yes |
> | `null` | **No** | **No** | **No** |
> | `undefined` | **No** | **No** | **No** |
>
> 注 3（p68）的技术差异：`{}` 允许你**随意定义 `Object.prototype` 上内建方法**（如 `.toString`、`.hasOwnProperty`）的类型；而 `Object` **强制你声明的类型可赋值给 `Object.prototype` 上的那些**。
> ```typescript
> let a: {} = {toString() { return 3 }}       // typechecks
> let b: Object = {toString() { return 3 }}   // Error TS2322: Type 'number' is
>                                             // not assignable to type 'string'.
> ```

### 3.4 Intermission: Type Aliases, Unions, and Intersections（p49）

> [!abstract] 本节定位
> 前面都是在**值层面**做操作；本节引入**类型层面的操作（type-level operations）**——因为太常用，作者提前讲。

#### 3.4.1 Type aliases 类型别名（p50）

```typescript
type Age = number

type Person = {
  name: string
  age: Age
}
```

```typescript
let age: Age = 55

let driver: Person = {
  name: 'James May'
  age: age
}
```

> [!note] 四条规则
> 1. **`Age` 就是 `number`**（只是让 `Person` 形状更好懂）。
> 2. **别名永远不会被 TS 推断出来**——你必须**显式标注**（`let age: Age = 55`）。
> 3. 因为 `Age` 只是 `number` 的别名，它也**可赋值给 `number`**，所以可以写成 `let age = 55`（推断为 number）再赋给 `Person.age`。
> 4. **凡看到类型别名的地方，都可以把它替换成它别名的那个类型，程序含义不变。**

```typescript
type Color = 'red'
type Color = 'blue'  // Error TS2300: Duplicate identifier 'Color'.
```

```typescript
type Color = 'red'

let x = Math.random() < .5

if (x) {
  type Color = 'blue'  // This shadows the Color declared above.
  let b: Color = 'blue'
} else {
  let c: Color = 'red'
}
```

> [!note] 与 `let` / `const` 的类比（必背）
> - **不能重复声明**同一个类型别名（TS2300）。
> - **类型别名是块级作用域（block-scoped）**：每个块、每个函数都有自己的作用域，**内层声明会遮蔽（shadow）外层**。

> [!tip] 什么时候该抽别名？
> 用途：①**DRY** 掉重复的复杂类型；②**让变量的用途更清楚**（有人更喜欢描述性的**类型名**而不是描述性的变量名）。
> 判断标准：**和"要不要把一个值抽成独立变量"用同一套判断。**

#### 3.4.2 Union 与 Intersection（p51）

> [!note] 集合直觉
> 两个集合 A、B：**union（并集）= 它们的和**（在 A 中或在 B 中或两者都在）；**intersection（交集）= 它们的公共部分**（A、B 都在）。
> TS 的类型操作符：**`|` 表示 union，`&` 表示 intersection**。

> [!info] 建议复习原书图表：第 52 页 - 图 3-2 Union (|) and intersection (&)
> 一句话概括：用圆圈表示集合，**左边是并集（和），右边是交集（积）**；
> 核心结论是**类型很像集合，可以完全按集合论来理解 `|` 与 `&`**。

```typescript
type Cat = {name: string, purrs: boolean}
type Dog = {name: string, barks: boolean, wags: boolean}
type CatOrDogOrBoth = Cat | Dog
type CatAndDog = Cat & Dog
```

| 类型 | 你**知道**什么 | 可以**赋值**什么 |
|---|---|---|
| `CatOrDogOrBoth`（`\|`） | 只知道它有个 `string` 类型的 `name`，**别的几乎不知道** | `Cat`、`Dog`、或**两者皆是** |
| `CatAndDog`（`&`） | 有 `name`，而且**能 purr、能 bark、能 wag** | 必须**同时**满足 Cat 和 Dog 的形状 |

```typescript
// Cat
let a: CatOrDogOrBoth = {
  name: 'Bonkers',
  purrs: true
}

// Dog
a = {
  name: 'Domino',
  barks: true,
  wags: true
}

// Both
a = {
  name: 'Donkers',
  barks: true,
  purrs: true,
  wags: true
}
```

> [!warning] 反直觉结论（作者强调"worth reiterating"）
> **联合类型（`\|`）的值不一定是联合里的某一个具体成员——事实上它可以同时是两个成员！**
> （想让 TS 知道联合是**互斥（disjoint）**的、值必须二选一，见 "Discriminated union types"。）

```typescript
let b: CatAndDog = {
  name: 'Domino',
  barks: true,
  purrs: true,
  wags: true
}
```

**联合类型自然出现的三个地方：**

```typescript
function trueOrNull(isTrue: boolean) {
  if (isTrue) {
    return 'true'
  }
  return null
}
// 返回类型：string | null
type Returns = string | null
```

```typescript
function(a: string, b: number) {
  return a || b
}
// 返回类型：string | number（a truthy 则 string，否则 number）
```

```typescript
// 第三个自然出现的地方：异构数组（heterogeneous arrays）
```

### 3.5 Arrays（p54）

```typescript
let a = [1, 2, 3]           // number[]
var b = ['a', 'b']          // string[]
let c: string[] = ['a']     // string[]
let d = [1, 'a']            // (string | number)[]
const e = [2, 'b']          // (string | number)[]

let f = ['red']
f.push('blue')
f.push(true)                // Error TS2345: Argument of type 'true' is not
                            // assignable to parameter of type 'string'.

let g = []                  // any[]
g.push(1)                   // number[]
g.push('red')               // (string | number)[]

let h: number[] = []        // number[]
h.push(1)                   // number[]
h.push('red')               // Error TS2345: Argument of type '"red"' is not
                            // assignable to parameter of type 'number'.
```

> [!note] NOTE（p54）
> TS 支持两种数组语法：**`T[]` 和 `Array<T>`**，二者**在语义和性能上完全相同**。本书用 `T[]`（更简洁），你自己挑喜欢的风格。

> [!tip] 经验法则：**保持数组同质（homogeneous）**
> 别把苹果、橘子和 number 混在一个数组里——**尽量让每个元素类型相同**。
> 原因：**否则你得做更多工作才能向 TS 证明你的操作是安全的。**

```typescript
let d = [1, 'a']

d.map(_ => {
  if (typeof _ === 'number') {
    return _ * 3
  }
  return _.toUpperCase()
})
```

> [!note] 异质数组的代价
> 每个元素都**可能是 number 也可能是 string**，所以使用前**必须先 `typeof` 查询它到底是哪个**。

> [!warning] `const` 对数组无效
> 与对象一样，**用 `const` 创建数组不会让 TS 推断得更窄**——所以 `d`（`let`）和 `e`（`const`）都被推断成 `(string | number)[]`。

> [!note] `g` 的特例：空数组的"渐进收窄"
> 初始化空数组时 TS **不知道元素该是什么类型**，于是**先给你 `any` 的信任（benefit of the doubt）**。
> 随着你操作数组、往里加元素，TS **逐步拼出数组的类型**。
> **一旦数组离开定义它的作用域**（例如在函数里声明后 return），TS 就给它**定一个不再可扩张的最终类型**：
> ```typescript
> function buildArray() {
>   let a = []                // any[]
>   a.push(1)                 // number[]
>   a.push('x')               // (string | number)[]
>   return a
> }
>
> let myArray = buildArray()  // (string | number)[]
> myArray.push(true)          // Error 2345: Argument of type 'true' is not
>                             // assignable to parameter of type 'string | number'.
> ```
> 结论：**这种 `any` 用法不必太紧张**（它是临时的、会被收窄的）。

### 3.6 Tuples 元组（p56）

> [!note] 定义
> 元组是**数组的子类型**：用来给**固定长度**、且**每个下标上的值类型都已知**的数组定型。
> **与大多数类型不同，元组必须显式标注**——因为 JS 里元组和数组语法相同（都是方括号），而 TS 已经有一套从方括号推断数组类型的规则。

```typescript
let a: [number] = [1]

// A tuple of [first name, last name, birth year]
let b: [string, string, number] = ['malcolm', 'gladwell', 1963]

b = ['queen', 'elizabeth', 'ii', 1926]  // Error TS2322: Type 'string' is not
                                        // assignable to type 'number'.
```

**可选元素（`?`）：**

```typescript
// An array of train fares, which sometimes vary depending on direction
let trainFares: [number, number?][] = [
  [3.75],
  [8.25, 7.70],
  [10.50]
]

// Equivalently:
let moreTrainFares: ([number] | [number, number])[] = [
  // ...
]
```

**rest 元素（用来表达"最小长度"）：**

```typescript
// A list of strings with at least 1 element
let friends: [string, ...string[]] = ['Sara', 'Tali', 'Chloe', 'Claire']

// A heterogeneous list
let list: [number, boolean, ...string[]] = [1, false, 'a', 'b', 'c']
```

> [!tip] 为什么要用元组
> 元组不仅**安全地编码异质列表**，还**捕获了列表的长度**。这两点比普通数组**安全得多**——**多用**。

### 3.7 Read-only arrays and tuples（p57）

| 对比 | 可变性 | 更新方式 |
|---|---|---|
| 普通数组 | 可变（可 `.push` / `.splice` / 原地更新） | 原地改 |
| `readonly` 数组 | **不可原地更新** | 用**非变异**方法 `.concat` / `.slice` 生成新数组 |

```typescript
let as: readonly number[] = [1, 2, 3]     // readonly number[]
let bs: readonly number[] = as.concat(4)  // readonly number[]
let three = bs[2]                         // number
as[4] = 5            // Error TS2542: Index signature in type
                     // 'readonly number[]' only permits reading.
as.push(6)           // Error TS2339: Property 'push' does not
                     // exist on type 'readonly number[]'.
```

**几种等价写法（选哪个是口味问题）：**

```typescript
type A = readonly string[]           // readonly string[]
type B = ReadonlyArray<string>       // readonly string[]
type C = Readonly<string[]>          // readonly string[]

type D = readonly [number, string]   // readonly [number, string]
type E = Readonly<[number, string]>  // readonly [number, string]
```

> [!warning] 性能陷阱（p58）
> 只读数组**底层仍是普通 JS 数组**：即使很小的更新也要**先拷贝原数组**。
> 小数组开销通常不明显，**大数组开销会很显著**。
> TIP：如果重度使用不可变数组，考虑更高效的实现，如 **Lee Byron 的 `immutable`**。

### 3.8 `null`, `undefined`, `void`, and `never`（p58）

> [!note] 四种"缺失"类型（表 3-2，p60，必背）
>
> | Type | Meaning |
> |---|---|
> | `null` | **值的缺失**（absence of a value） |
> | `undefined` | **尚未被赋值的变量** |
> | `void` | **没有 return 语句的函数**的返回类型 |
> | `never` | **永不返回的函数**的返回类型 |

- `undefined` 和 `null` **都是特殊类型**：类型为 `undefined` 的东西**只有 `undefined` 这个值**；类型为 `null` 的东西**只有 `null` 这个值**。
- JS 程序员通常**混用两者**，但有细微语义差别：`undefined` = **还没被定义**；`null` = **值的缺失**（比如你想算一个值，但中途出错了）。
  这只是**约定**，TS **不强制**。

```typescript
// (a) A function that returns a number or null
function a(x: number) {
  if (x < 10) {
    return x
  }
  return null
}

// (b) A function that returns undefined
function b() {
  return undefined
}

// (c) A function that returns void
function c() {
  let a = 2 + 2
  let b = a * a
}

// (d) A function that returns never
function d() {
  throw TypeError('I always error')
}

// (e) Another function that returns never
function e() {
  while (true) {
    doSomething()
  }
}
```

> [!note] `never` 是 bottom type（底类型）
> **如果 `unknown` 是其他所有类型的超类型（supertype），那么 `never` 就是其他所有类型的子类型（subtype）。**
> 含义：**`never` 可赋值给任何其他类型，`never` 类型的值可以安全地用在任何地方。**
> （多半是理论意义，但和别的语言爱好者聊 TS 时会用到。）
> 理解方式（注 6，p69）：**bottom type = 没有任何值的类型**，对应**恒为假的数学命题**。

> [!note] STRICT NULL CHECKING（p61，非常重要）
> 在**老版本 TS**（或 `strictNullChecks: false`）中，**`null` 是除 `never` 之外所有类型的子类型**。
> 后果：**每个类型都可为 null**，你不先检查是否为 null 就**无法真正信任任何类型**：
> ```typescript
> function addDeliciousFish(pizza: Pizza) {
>   return pizza.addAnchovies()  // Uncaught TypeError: Cannot read
> }                              // property 'addAnchovies' of null
>
> // TypeScript lets this fly with strictNullChecks = false
> addDeliciousFish(null)
> ```
> - `null` 被它的发明者（1960 年代）称为 **"billion dollar mistake"（十亿美元的错误）**。
> - 问题在于：**多数语言的类型系统既无法表达 null、也不检查 null** → 运行时抛异常。
> - 现代语言正在把 null 编码进类型系统，**TS 是"怎么做才对"的绝佳范例**：目标是**尽可能在编译期抓 bug**，那么**能在类型系统里检查 null 就是不可或缺的**。

### 3.9 Enums 枚举（p62）

> [!note] 定义
> 枚举用于**列举一个类型可能的取值**。它们是**无序数据结构**，把 key 映射到 value。
> 把它想成**key 在编译期就固定的对象**，所以 TS 能在你访问时**检查该 key 是否真的存在**。

**两种枚举**：string→string 映射，和 string→number 映射。

```typescript
enum Language {
  English,
  Spanish,
  Russian
}
```

> [!note] NOTE（p62）约定
> **枚举名大写且单数**，**key 也大写**。

**显式赋值（上面那段 TS 实际推断的结果）：**

```typescript
enum Language {
  English = 0,
  Spanish = 1,
  Russian = 2
}
```

**取值：点号或方括号，和普通对象一样：**

```typescript
let myFirstLanguage = Language.Russian      // Language
let mySecondLanguage = Language['English']  // Language
```

**拆分到多个声明（声明合并）：**

```typescript
enum Language {
  English = 0,
  Spanish = 1
}

enum Language {
  Russian = 2
}
```

> [!warning] 拆分枚举时的注意
> **TS 只能为其中一个声明推断值**，所以**良好实践是给每个成员显式赋值**。

**计算值 + 不必全部定义（TS 尽力推断缺失的）：**

```typescript
enum Language {
  English = 100,
  Spanish = 200 + 300,
  Russian                 // TypeScript infers 501 (the next number after 500)
}
```

**字符串值、甚至字符串与数字混用：**

```typescript
enum Color {
  Red = '#c10000',
  Blue = '#007ac1',
  Pink = 0xc10050,        // A hexadecimal literal
  White = 255             // A decimal literal
}

let red = Color.Red       // Color
let pink = Color.Pink     // Color
```

> [!warning] 不安全点 1：按 key / 按 value 双向访问
> ```typescript
> let a = Color.Red         // Color
> let b = Color.Green       // Error TS2339: Property 'Green' does not exist
>                           // on type 'typeof Color'.
> let c = Color[0]          // string
> let d = Color[6]          // string (!!!)
> ```
> **你不该能取到 `Color[6]`，但 TS 拦不住你！**

#### 3.9.1 `const enum`（p63）

用 `const enum` 可以**选择进入更安全的枚举行为子集**：

```typescript
const enum Language {
  English,
  Spanish,
  Russian
}

// Accessing a valid enum key
let a = Language.English  // Language

// Accessing an invalid enum key
let b = Language.Tagalog  // Error TS2339: Property 'Tagalog' does not exist
                          // on type 'typeof Language'.

// Accessing a valid enum value
let c = Language[0]       // Error TS2476: A const enum member can only be
                          // accessed using a string literal.

// Accessing an invalid enum value
let d = Language[6]       // Error TS2476: A const enum member can only be
                          // accessed using a string literal.
```

> [!note] `const enum` 的两大特性
> 1. **不允许反向查找（reverse lookups）**，行为很像普通 JS 对象。
> 2. **默认不生成任何 JS 代码**，而是**在使用处内联（inline）枚举成员的值**（TS 会把每处 `Language.Spanish` 直接替换成 `1`）。

> [!note] TSC FLAG: preserveConstEnums（p65）
> **内联会带来安全隐患**：当你**从别人的 TS 代码里 import 一个 const enum** 时，如果枚举作者在你编译之后更新了它，**你的版本和他们的版本在运行时可能指向不同的值，而 TS 毫无察觉**。
> 结论：**用 const enum 时要小心避免内联，只在你自己掌控的 TS 程序里使用**——**不要**在准备发布到 NPM、或作为库给别人用的程序里用。
> 开启运行时代码生成：
> ```json
> {
>   "compilerOptions": {
>     "preserveConstEnums": true
>   }
> }
> ```

#### 3.9.2 数字枚举的安全漏洞（p65）

```typescript
const enum Flippable {
  Burger,
  Chair,
  Cup,
  Skateboard,
  Table
}

function flip(f: Flippable) {
  return 'flipped it'
}

flip(Flippable.Chair)     // 'flipped it'
flip(Flippable.Cup)       // 'flipped it'
flip(12)                  // 'flipped it' (!!!)
```

> [!warning] 反直觉结论（重要）
> **所有 number 都可赋值给枚举！** 这是 TS 可赋值性规则的**不幸后果**。
> **唯一的修法：只使用字符串值的枚举**：
> ```typescript
> const enum Flippable {
>   Burger = 'Burger',
>   Chair = 'Chair',
>   Cup = 'Cup',
>   Skateboard = 'Skateboard',
>   Table = 'Table'
> }
>
> function flip(f: Flippable) {
>   return 'flipped it'
> }
>
> flip(Flippable.Chair)     // 'flipped it'
> flip(Flippable.Cup)       // 'flipped it'
> flip(12)                  // Error TS2345: Argument of type '12' is not
>                           // assignable to parameter of type 'Flippable'.
> flip('Hat')               // Error TS2345: Argument of type '"Hat"' is not
>                           // assignable to parameter of type 'Flippable'.
> ```
> **只要枚举里有一个讨厌的数字值，整个枚举就不安全了。**

> [!warning] WARNING（p66）：作者的最终建议
> **鉴于安全使用枚举有这么多坑，我建议你远离枚举**——TS 里有**大量更好的表达方式**。
> 如果同事坚持要用枚举而你又改变不了他想法，**务必趁他外出时偷偷合入几条 TSLint 规则**，用来警告"数字值枚举"和"非 const 枚举"。

### 3.10 Summary（p66）

> [!note] 表 3-3（p67）：类型及其更具体的子类型
>
> | Type | Subtype |
> |---|---|
> | `boolean` | Boolean literal |
> | `bigint` | BigInt literal |
> | `number` | Number literal |
> | `string` | String literal |
> | `symbol` | `unique symbol` |
> | `object` | Object literal |
> | Array | Tuple |
> | `enum` | `const enum` |
>
> 记忆要点：`const` 会推断出**更具体**的类型，`let` / `var` 推断出**更一般**的类型。大多数类型都有"一般版"和"更具体版"，后者是前者的子类型。

### 3.11 Exercises（p67）

> [!question] 自测 1：下面每个值 TS 会推断成什么类型？
> 1. `let a = 1042`
> 2. `let b = 'apples and oranges'`
> 3. `const c = 'pineapples'`
> 4. `let d = [true, true, false]`
> 5. `let e = {type: 'ficus'}`
> 6. `let f = [1, false]`
> 7. `const g = [3]`
> 8. `let h = null` —— **先在编辑器里试，若结果出乎意料就跳到 "Type Widening"**

> [!question] 自测 2：为什么下面每个都会抛它抛的那个错？
> ```typescript
> let i: 3 = 3
> i = 4 // Error TS2322: Type '4' is not assignable to type '3'.
>
> let j = [1, 2, 3]
> j.push(4)
> j.push('5') // Error TS2345: Argument of type '"5"' is not
>             // assignable to parameter of type 'number'.
>
> let k: never = 4 // Error TSTS2322: Type '4' is not assignable
>                  // to type 'never'.
>
> let l: unknown = 4
> let m = l * 2 // Error TS2571: Object is of type 'unknown'.
> ```

> [!warning] 原文笔误标注
> 练习 2.c 的错误号印成了 **`TSTS2322`**，正确应为 **TS2322**。

> [!note] 章末注释拾遗
> - 注 1（p68）：`unknown` 出现在**联合类型**里时，**整个联合的结果就是 `unknown`**。
> - 注 2（p68）：JS 对象用**字符串**做 key；数组是特殊对象，用**数字** key。
> - 注 4（p68）：**DRY** = "Don't Repeat Yourself"，出自 Andrew Hunt & David Thomas 的《The Pragmatic Programmer: From Journeyman to Master》(Addison-Wesley)。
> - 注 5（p69）：想让 TS 知道你的联合是**互斥（disjoint）**的（值必须二选一，不能两者皆是），见 **"Discriminated union types"**。

---

## 第 4 章 Functions（p70）

> [!abstract] 本章主线
> 作者称函数为 **TypeScript 的 pièce de résistance（压轴之作）**。覆盖：
> **①声明与调用函数的各种方式 → ②可选参数与默认参数 → ③rest 参数 → ④`call` / `apply` / `bind` → ⑤给 `this` 定型 → ⑥generator 函数 → ⑦迭代器 → ⑧调用签名 → ⑨上下文类型推断 → ⑩函数重载（signature overloading）→ ⑪多态函数与泛型 → ⑫polymorphic type aliases**。

### 4.1 Declaring and Invoking Functions（p70）

> [!note] 为什么函数是重点
> 在 JS 里**函数是一等对象（first-class objects）**：可以赋给变量、传给函数、从函数返回、挂到对象和原型上、写属性再读回来……
> TS 用其丰富的类型系统**把这些全部建模**。

```typescript
function add(a: number, b: number) {
  return a + b
}
```

```typescript
function add(a: number, b: number): number {
  return a + b
}
```

> [!note] 参数与返回值的标注规则（p70）
> - **参数**：**通常必须显式标注**——TS 会推断函数体内的类型，但**大多数情况下不会推断参数的类型**（少数可从上下文推断的例外见 "Contextual Typing"）。
> - **返回值**：**会被推断**，想显式标注也可以。
>
> NOTE（p71）：本书只在**有助于读者理解函数做什么**时才显式标注返回类型，否则**交给 TS 推断**（何必重复劳动）。

> [!note] JS/TS 声明函数的五种语法（p71）
> ```typescript
> // Named function
> function greet(name: string) {
>   return 'hello ' + name
> }
>
> // Function expression
> let greet2 = function(name: string) {
>   return 'hello ' + name
> }
>
> // Arrow function expression
> let greet3 = (name: string) => {
>   return 'hello ' + name
> }
>
> // Shorthand arrow function expression
> let greet4 = (name: string) =>
>   'hello ' + name
>
> // Function constructor
> let greet5 = new Function('name', 'return "hello " + name')
> ```
> **除 function constructor 外**（作者吐槽：除非你被蜜蜂追，否则别用，因为它**完全不安全**），其余语法 TS 都**以类型安全的方式支持**，且**遵循同一套规则：参数标注通常必需，返回值标注可选**。

> [!note] 术语 refresher（p72）
> **parameter（形参 / formal parameter）**：函数运行所需的数据，声明在函数声明里。
> **argument（实参 / actual parameter）**：调用函数时传给它的数据。

```typescript
add(1, 2)         // evaluates to 3
greet('Crystal')  // evaluates to 'hello Crystal'

add(1)            // Error TS2554: Expected 2 arguments, but got 1.
add(1, 'a')       // Error TS2345: Argument of type '"a"' is not assignable
                  // to parameter of type 'number'.
```

> [!note] 调用时无需提供类型信息
> 直接传实参，TS 会**检查实参与形参类型是否兼容**。漏传或类型错，立刻报错。

### 4.2 Optional and Default Parameters（p72）

> [!note] 规则
> 与对象和元组类型一样，用 **`?`** 标记可选参数。
> **声明参数时，必填参数必须在前，可选参数在后。**

```typescript
function log(message: string, userId?: string) {
  let time = new Date().toLocaleTimeString()
  console.log(time, message, userId || 'Not signed in')
}

log('Page loaded') // Logs "12:38:31 PM Page loaded Not signed in"
log('User signed in', 'da763be') // Logs "12:38:31 PM User signed in da763be"
```

**默认参数：**

```typescript
function log(message: string, userId = 'Not signed in') {
  let time = new Date().toISOString()
  console.log(time, message, userId)
}

log('User clicked on a button', 'da763be')
log('User signed out')
```

| 对比 | 可选参数 `?` | 默认参数 `=` |
|---|---|---|
| 调用方是否必须传 | 否 | 否 |
| 位置要求 | **必须在参数列表末尾** | **不要求在末尾** |
| 是否需要类型标注 | 要 | **不需要**——TS 从默认值推断类型 |

> [!tip] 注意上面的代码变化
> 给 `userId` 默认值后，**去掉了 `?`，也不必再标注类型** —— **TS 能从默认值推断出参数类型**，代码更简洁易读。
> 也可以照常给默认参数加显式标注：
> ```typescript
> type Context = {
>   appId?: string
>   userId?: string
> }
>
> function log(message: string, context: Context = {}) {
>   let time = new Date().toISOString()
>   console.log(time, message, context.userId)
> }
> ```
> **实践中你会更常使用默认参数而不是可选参数。**

### 4.3 Rest Parameters（p74）

**固定元数（fixed-arity）版本：**

```typescript
function sum(numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0)
}

sum([1, 2, 3]) // evaluates to 6
```

**用 `arguments` 的变参（variadic）写法 —— 不安全：**

```typescript
function sumVariadic(): number {
  return Array
    .from(arguments)
    .reduce((total, n) => total + n, 0)
}

sumVariadic(1, 2, 3) // evaluates to 6
```

> [!warning] `arguments` 为什么不安全（p74–75）
> `arguments` 是"魔法"变量：JS 运行时**自动为每个函数定义它**，并把你传入的实参列表赋给它。
> 它**只是类数组（array-like），不是真正的数组**，所以你得先转成数组才能用 `.reduce`。
> 更糟的是：**TS 把 `total` 和 `n` 都推断成了 `any`，并静默放行**（图 4-1，p75）——直到你真的调用它：
> ```typescript
> sumVariadic(1, 2, 3) // Error TS2554: Expected 0 arguments, but got 3.
> ```
> 因为我们**没声明 `sumVariadic` 接受参数**，在 TS 看来它就不接受任何参数。

> [!info] 建议复习原书图表：第 75 页 - 图 4-1 arguments is unsafe
> 一句话概括：编辑器悬停显示 `n` 与 `total` 都被推断为 `any`；
> 核心结论是 **`arguments` 让类型信息整个丢失，是 `any` 悄悄潜入代码的典型通道**。

**正确做法：rest 参数**

```typescript
function sumVariadicSafe(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0)
}

sumVariadicSafe(1, 2, 3) // evaluates to 6
```

> [!note] 规则
> **一个函数最多只能有一个 rest 参数，且它必须是参数列表的最后一个。**
> 唯一改动就是在参数列表加 `...`，其余都不用变，**完全类型安全**。
> TS 内建的 `console.log` 声明就是例子（interface 见第 5 章）：
> ```typescript
> interface Console {
>   log(message?: any, ...optionalParams: any[]): void
> }
> ```

### 4.4 `call`, `apply`, and `bind`（p76）

```typescript
function add(a: number, b: number): number {
  return a + b
}

add(10, 20)                // evaluates to 30
add.apply(null, [10, 20])  // evaluates to 30
add.call(null, 10, 20)     // evaluates to 30
add.bind(null, 10, 20)()   // evaluates to 30
```

| 方法 | 行为 |
|---|---|
| `apply` | 把值绑定到函数内的 `this`（例中绑到 `null`），并**把第二个参数（数组）展开**到函数参数上 |
| `call` | 同上，但**按顺序逐个应用**参数，而不是展开 |
| `bind` | 同样绑定 `this` 和一串参数，**但不调用函数**——**返回一个新函数**，之后可用 `()` / `.call` / `.apply` 调用它，并可再传参绑定到尚未绑定的参数上 |

> [!note] TSC FLAG: strictBindCallApply（p77）
> 想在代码里**安全地使用 `.call` / `.apply` / `.bind`**，必须在 `tsconfig.json` 开启 **`strictBindCallApply`**（开了 `strict` 就自动包含）。

### 4.5 Typing `this`（p77）

> [!warning] 为什么 `this` 脆弱
> 在 JS 里 **`this` 为每一个函数而定义**（不只是类方法）。**`this` 的值取决于你怎么调用函数**，因此出了名地脆弱、难推理。
> TIP（p77）：因此**很多团队禁止在类方法之外使用 `this`**——用 TSLint 的 **`no-invalid-this`** 规则即可。

**一般规则：`this` 取"点号左边的那个东西"的值。**

```typescript
let x = {
  a() {
    return this
  }
}
x.a() // this is the object x in the body of a()

let a = x.a
a() // now, this is undefined in the body of a()
```

**作者的例子：一个把 `this` 当隐式参数的日期格式化函数**

```typescript
function fancyDate() {
  return `${this.getDate()}/${this.getMonth()}/${this.getFullYear()}`
}

fancyDate.call(new Date) // evaluates to "4/14/2005"
fancyDate() // Uncaught TypeError: this.getDate is not a function
```

> [!note] 解法：把 `this` 类型声明为函数的**第一个参数**
> ```typescript
> function fancyDate(this: Date) {
>   return `${this.getDate()}/${this.getMonth()}/${this.getFullYear()}`
> }
>
> fancyDate.call(new Date) // evaluates to "6/13/2008"
>
> fancyDate() // Error TS2684: The 'this' context of type 'void' is
>             // not assignable to method's 'this' of type 'Date'.
> ```
> **`this` 不是普通参数**——它作为函数签名的一部分时是**保留字**。
> 效果：**把一个运行时错误，变成 TS 能在编译期警告的错误。**

> [!note] TSC FLAG: noImplicitThis（p79）
> 强制函数里的 `this` 类型**总是被显式标注**，开启 **`noImplicitThis`**（`strict` 已包含它）。
> 注意：**`noImplicitThis` 不强制类里的 `this`、也不强制对象上的函数的 `this` 标注。**

### 4.6 Generator Functions（p79）

> [!note] 定义与特性
> Generator 函数（简称 generator）是**生成一串值**的便捷方式：让消费者**精细控制产出的节奏**。
> 因为它是**惰性（lazy）**的——**只在消费者索要时才计算下一个值**——所以能做到别的方式很难做到的事，比如**生成无限列表**。

```typescript
function* createFibonacciGenerator() {
  let a = 0
  let b = 1
  while (true) {
    yield a;
    [a, b] = [b, a + b]
  }
}

let fibonacciGenerator = createFibonacciGenerator() // IterableIterator<number>
fibonacciGenerator.next()   // evaluates to {value: 0, done: false}
fibonacciGenerator.next()   // evaluates to {value: 1, done: false}
fibonacciGenerator.next()   // evaluates to {value: 1, done: false}
fibonacciGenerator.next()   // evaluates to {value: 2, done: false}
fibonacciGenerator.next()   // evaluates to {value: 3, done: false}
fibonacciGenerator.next()   // evaluates to {value: 5, done: false}
```

**要点拆解：**

1. 函数名前的星号 **`*`** 使函数成为 generator；**调用 generator 返回一个 iterable iterator**。
2. 本例的 generator **可以永远生成下去**。
3. generator 用 **`yield`** 产出值：消费者索要下一个值（如调 `next`）时，`yield` 把结果送回并**暂停执行**，直到消费者再索要下一个 —— 所以 `while(true)` **不会**立刻把程序跑崩。
4. 计算下一个斐波那契数：`[a, b] = [b, a + b]` **一步同时重赋值**。
5. **TS 能从你 `yield` 的值的类型推断出 iterator 的类型。**

```typescript
function* createNumbers(): IterableIterator<number> {
  let n = 0
  while (1) {
    yield n++
  }
}

let numbers = createNumbers()
numbers.next()              // evaluates to {value: 0, done: false}
numbers.next()              // evaluates to {value: 1, done: false}
numbers.next()              // evaluates to {value: 2, done: false}
```

> [!note] 显式标注方式
> 把 yield 的类型包进 **`IterableIterator<...>`**。
> 本书不深入 generator（它是 JS 语言特性），详见 MDN。

### 4.7 Iterators（p81）

> [!note] 定义（必背）
> **ITERABLE**：任何**含有名为 `Symbol.iterator` 的属性**、且**该属性的值是返回 iterator 的函数**的对象。
> **ITERATOR**：任何**定义了名为 `next` 的方法**、且**该方法返回含 `value` 和 `done` 属性的对象**的对象。

- Generator 与 iterator 是**一体两面**：generator 用来**产出**值流，iterator 用来**消费**这些值。
- 调用 generator（如 `createFibonacciGenerator`）得到的返回值**既是 iterable 又是 iterator**——即 **iterable iterator**——因为它**既定义了 `Symbol.iterator` 属性，又定义了 `next` 方法**。

**手写 iterator（返回 1 到 10）：**

```typescript
let numbers = {
  *[Symbol.iterator]() {
    for (let n = 1; n <= 10; n++) {
      yield n
    }
  }
}
```

> [!info] 建议复习原书图表：第 82 页 - 图 4-2 Manually defining an iterator
> 一句话概括：编辑器悬停显示 TS 为手写 iterator 推断出的类型；
> 核心结论是 **`numbers` 是 iterator，而调用 `numbers[Symbol.iterator]()` 这个 generator 函数会返回一个 iterable iterator**。

**JS 内建 iterator（Array、Map、Set、String 等）的三种用法：**

```typescript
// Iterate over an iterator with for-of
for (let a of numbers) {
  // 1, 2, 3, etc.
}

// Spread an iterator
let allNumbers = [...numbers] // number[]

// Destructure an iterator
let [one, two, ...rest] = numbers // [number, number, number[]]
```

> [!note] TSC FLAG: downlevelIteration（p83）
> 若把 TS 编译到**早于 ES2015** 的 JS 版本，可用 **`downlevelIteration`** 开启自定义 iterator。
> **如果你的应用对 bundle 体积特别敏感，建议保持关闭**——让自定义 iterator 在老环境里工作需要**大量代码**：上面那个 `numbers` 例子**生成了将近 1 KB（gzip 后）代码**。

### 4.8 Call Signatures 调用签名（p83）

```typescript
function sum(a: number, b: number): number {
  return a + b
}
```

> [!note] `sum` 的类型是什么？
> 最粗的答案是 **`Function`**——但就像 `object` 描述所有对象一样，`Function` 是**所有函数的兜底类型**，**不告诉你任何关于这个具体函数的信息**，多数时候不是你要用的。
> 精确表达：
> ```typescript
> (a: number, b: number) => number
> ```

> [!note] CALL SIGNATURE（核心定义）
> 上面这个语法就是 TypeScript 的**函数类型**写法，也叫**调用签名（call signature）** 或**类型签名（type signature）**。
> **它长得极像箭头函数——这是故意的设计！** 当你**把函数当参数传递**或**从别的函数返回函数**时，就用这个语法来给它定型。
>
> NOTE（p84）：参数名 `a` 和 `b` **只是文档作用**，**不影响**具有该类型的函数的可赋值性。

> [!note] 调用签名只含类型级代码（type-level code）
> 能表达：**参数类型、`this` 类型、返回类型、rest 类型、可选类型**。
> **不能表达：默认值**（因为默认值是值，不是类型）。
> 因为**没有函数体可供推断**，所以调用签名**必须显式标注返回类型**。

> [!note] TYPE LEVEL 与 VALUE LEVEL CODE（p85，重要词汇）
> **type-level code** = **纯粹由类型和类型操作符组成**的代码；**value-level code** = 其余一切。
> **经验法则：如果是合法 JavaScript 代码 → value-level；如果合法 TypeScript 但不合法 JavaScript → type-level。**
> ```typescript
> function area(radius: number): number | null {
>   if (radius < 0) {
>     return null
>   }
>   return Math.PI * (radius ** 2)
> }
>
> let r: number = 3
> let a = area(r)
> if (a !== null) {
>   console.info('result:', a)
> }
> ```
> 其中 `number`、`number | null`、`|` 属于 type-level，其余全是 value-level。

**把本章见过的函数抽成独立的调用签名：**

```typescript
// function greet(name: string)
type Greet = (name: string) => string

// function log(message: string, userId?: string)
type Log = (message: string, userId?: string) => void

// function sumVariadicSafe(...numbers: number[]): number
type SumVariadicSafe = (...numbers: number[]) => number
```

> [!tip] 设计意图
> **函数的调用签名长得和它的实现极其相似**——这是刻意的语言设计选择，让调用签名更容易推理。

**用调用签名 + 函数表达式来实现它：**

```typescript
type Log = (message: string, userId?: string) => void

let log: Log = (
  message,
  userId = 'Not signed in'
) => {
  let time = new Date().toISOString()
  console.log(time, message, userId)
}
```

三条要点：

1. **不需要重复标注参数类型**——`message` 已在 `Log` 的定义里被标为 `string`，这里让 TS **从 `Log` 推断**即可。
2. **默认值要在这里加**——因为 `Log` 是类型，**不能包含值**。
3. **不需要重复标注返回类型**——`Log` 里已声明为 `void`。

### 4.9 Contextual Typing 上下文类型推断（p87）

> [!note] 定义
> 上面这个例子是**本章第一个不需要显式标注函数参数类型**的例子：因为我们已经声明 `log` 是 `Log` 类型，TS 能**从上下文推断出 `message` 必为 `string`**。
> 这个强大的推断特性叫 **contextual typing（上下文类型推断）**。

**另一个出现场景：回调函数**

```typescript
function times(
  f: (index: number) => void,
  n: number
) {
  for (let i = 0; i < n; i++) {
    f(i)
  }
}
```

```typescript
times(n => console.log(n), 4)
```

> [!note] 推断链路
> 我们在 `times` 的签名里声明了 `f` 的参数 `index` 是 `number`，TS 足够聪明地推断出 **`n` 就是那个参数，所以 `n` 必为 `number`**。

> [!warning] 关键限制：必须内联声明
> **如果不内联声明 `f`，TS 就推断不出它的类型**：
> ```typescript
> function f(n) { // Error TS7006: Parameter 'n' implicitly has an 'any' type.
>   console.log(n)
> }
>
> times(f, 4)
> ```

### 4.10 Overloaded Function Types 重载函数类型（p88）

**简写 vs 完整调用签名：**

```typescript
// Shorthand call signature
type Log = (message: string, userId?: string) => void

// Full call signature
type Log = {
  (message: string, userId?: string): void
}
```

> [!note] 两者**在各方面完全等价**，只是语法不同。
> 简单情况（如 `Log`）**优先用简写**；复杂函数才有理由用完整签名——**第一个理由就是重载函数类型**。

> [!note] OVERLOADED FUNCTION（核心定义）
> **A function with multiple call signatures.** ——具有**多个调用签名**的函数。

**为什么要重载？**

- 多数语言里，声明了参数和返回类型后，**只能**用那组参数调用、且**总**得到同一返回类型。
- **JS 不是这样**。因为 JS 极动态，**同一个函数有多种调用方式**是常见模式；**甚至输出类型会依赖输入参数的类型**。
- TS 用静态类型系统**建模了这种动态性**——作者评价：**"这是类型系统能拥有的、真正高级的特性"**，我们可能把这当理所当然。

#### 4.10.1 用重载设计富有表现力的 API：`Reserve` 例子（p88）

```typescript
type Reserve = {
  (from: Date, to: Date, destination: string): Reservation
}
```

```typescript
let reserve: Reserve = (from, to, destination) => {
  // ...
}
```

**扩展成支持单程旅行：**

```typescript
type Reserve = {
  (from: Date, to: Date, destination: string): Reservation
  (from: Date, destination: string): Reservation
}
```

> [!warning] 核心机制（图 4-3，p90；本书必考）
> 声明一组重载签名后：
> - **从调用者视角**：`f` 的类型是**这些重载签名的联合**。
> - **从实现视角**：**必须存在一个单一的、可真正实现的合并类型**。
>
> **你必须手动声明这个合并签名，TS 不会替你推断。**

> [!info] 建议复习原书图表：第 90 页 - 图 4-3 TypeError when missing a combined overload signature
> 一句话概括：只写了两个重载签名就去实现 `Reserve`，TS 在实现处报错；
> 核心结论是**重载签名是给调用者看的，实现签名必须自己手写合并出来**。

```typescript
type Reserve = {
  (from: Date, to: Date, destination: string): Reservation
  (from: Date, destination: string): Reservation
}


let reserve: Reserve = (
  from: Date,
  toOrDestination: Date | string,
  destination?: string
) => {

  // ...
}
```

> [!warning] 合并签名不该被暴露给调用者
> **对调用 `reserve` 的函数来说，合并签名是不可见的**。下面这样写是**错的**：
> ```typescript
> // Wrong!
> type Reserve = {
>   (from: Date, to: Date, destination: string): Reservation
>   (from: Date, destination: string): Reservation
>   (from: Date, toOrDestination: Date | string,
>     destination?: string): Reservation
> }
> ```

**实现里必须向 TS 证明"你检查了它是怎么被调用的"：**

```typescript
let reserve: Reserve = (
  from: Date,
  toOrDestination: Date | string,
  destination?: string
) => {
  if (toOrDestination instanceof Date && destination !== undefined) {
    // Book a one-way trip
  } else if (typeof toOrDestination === 'string') {
    // Book a round trip
  }
}
```

#### 4.10.2 KEEPING OVERLOAD SIGNATURES SPECIFIC（p92）

> [!note] 规则
> 声明重载函数类型时，**每个重载签名（如 `Reserve`）都必须可赋值给实现的签名（如 `reserve`）**。
> 这意味着**实现签名可以写得很宽泛**（下面这样也能过）：
> ```typescript
> let reserve: Reserve = (
>   from: any,
>   toOrDestination: any,
>   destination?: any
> ) => {
>   // ...
> }
> ```

> [!tip] 但仍要**尽可能保持具体**
> **用重载时，尽量让实现的签名尽可能具体，这样函数才更容易实现**——即优先 `Date` 而不是 `any`，优先 `Date | string` 而不是 `any`。
> 为什么？**把参数标成 `any` 却想当 `Date` 用，你就得先向 TS 证明它真的是 Date**：
> ```typescript
> function getMonth(date: any): number | undefined {
>   if (date instanceof Date) {
>     return date.getMonth()
>   }
> }
>
> // 而一开始就标成 Date，实现里什么都不用做：
> function getMonth(date: Date): number {
>   return date.getMonth()
> }
> ```

#### 4.10.3 重载的经典应用：DOM `createElement`（p93）

TS 为每种 HTML 元素内建了类型：**`HTMLAnchorElement`（`<a>`）**、**`HTMLCanvasElement`（`<canvas>`）**、**`HTMLTableElement`（`<table>`）**。

```typescript
type CreateElement = {
  (tag: 'a'): HTMLAnchorElement

  (tag: 'canvas'): HTMLCanvasElement
  (tag: 'table'): HTMLTableElement
  (tag: string): HTMLElement

}

let createElement: CreateElement = (tag: string): HTMLElement => {

  // ...
}
```

**三个关键设计：**

1. **对参数类型做重载，用字符串字面量类型去匹配**。
2. **加一个兜底（catchall）case**：用户传自定义标签名、或还没进 TS 内建声明的前沿实验标签时，返回通用的 `HTMLElement`。
3. **TS 按声明顺序解析重载**——调用 `createElement('foo')` 时没有匹配的具体重载，**就回落到 `HTMLElement`**。

> [!note] 实现参数类型的化简
> 把 `createElement` 所有重载签名里该参数可能的类型合并：`'a' | 'canvas' | 'table' | string`。
> 因为三个字符串字面量类型**都是 `string` 的子类型**，该类型**归约（reduce）为 `string`**。

> [!note] 函数声明的重载语法（NOTE，p94）
> 前面重载的都是**函数表达式**。重载**函数声明**也有等价语法：
> ```typescript
> function createElement(tag: 'a'): HTMLAnchorElement
> function createElement(tag: 'canvas'): HTMLCanvasElement
> function createElement(tag: 'table'): HTMLTableElement
> function createElement(tag: string): HTMLElement {
>   // ...
> }
> ```
> 用哪种取决于你重载的是函数表达式还是函数声明。

#### 4.10.4 完整类型签名还能给函数加属性（p94）

**因为 JS 函数只是可调用的对象**，可以给它赋属性：

```typescript
function warnUser(warning) {
  if (warnUser.wasCalled) {
    return
  }
  warnUser.wasCalled = true
  alert(warning)
}
warnUser.wasCalled = false
```

```typescript
type WarnUser = {
  (warning: string): void
  wasCalled: boolean
}
```

```typescript
let warnUser: WarnUser = (warning: string) => {
  if (warnUser.wasCalled) {
    return
  }
  warnUser.wasCalled = true
  alert(warning)
}
warnUser.wasCalled = false
```

> [!note] TS 的小聪明
> 虽然声明 `warnUser` 时**没有**赋 `wasCalled`，但**紧接着就赋了**——TS 能意识到这一点并放行。

### 4.11 Polymorphism 多态（p95）

> [!abstract] 本节主线
> 到目前为止见到的都是**具体类型（concrete types）**：`boolean`、`string`、`Date[]`、`{a: number} | {b: string}`、`(numbers: number[]) => number` 都是具体类型。
> 具体类型适用于**你精确知道期望什么类型**的场景。但有时**你事先不知道该期望什么类型，也不想把函数行为限制在某个具体类型上**。

#### 4.11.1 从 `filter` 讲起（p96）

```typescript
function filter(array, f) {
  let result = []
  for (let i = 0; i < array.length; i++) {
    let item = array[i]
    if (f(item)) {
      result.push(item)
    }
  }
  return result
}

filter([1, 2, 3, 4], _ => _ < 3) // evaluates to [1, 2]
```

**演进过程（三级跳，必看）：**

```typescript
// 1) 先用 unknown 占位
type Filter = {
  (array: unknown, f: unknown) => unknown[]
}
// 2) 填成 number —— 只对 number 数组有效
type Filter = {
  (array: number[], f: (item: number) => boolean): number[]
}
// 3) 用重载扩展到 string / object —— 开始失控
type Filter = {
  (array: number[], f: (item: number) => boolean): number[]
  (array: string[], f: (item: string) => boolean): string[]
  (array: object[], f: (item: object) => boolean): object[]
}
```

```typescript
let names = [
  {firstName: 'beth'},
  {firstName: 'caitlyn'},
  {firstName: 'xin'}
]

let result = filter(
  names,
  _ => _.firstName.startsWith('b')
) // Error TS2339: Property 'firstName' does not exist on type 'object'.

result[0].firstName // Error TS2339: Property 'firstName' does not exist
                    // on type 'object'.
```

> [!warning] 为什么第 3 版会崩
> 我们告诉 TS 可能传 number 数组、string 数组或 object 数组。传了对象数组后——**记住 `object` 不告诉你对象的形状**——所以**每次访问属性都报错**，因为我们没告诉 TS 这个对象具体是什么形状。

#### 4.11.2 GENERIC TYPE PARAMETER（p97）

> [!note] 核心定义（必背）
> **GENERIC TYPE PARAMETER**：**用于在多个位置强制类型级约束的占位类型**。也称为 **polymorphic type parameter**。

```typescript
type Filter = {
  <T>(array: T[], f: (item: T) => boolean): T[]
}
```

**这句话的意思是**："这个 `filter` 函数使用一个泛型类型参数 `T`；**我们事先不知道它是什么类型**，所以 TypeScript，**如果你能在每次调用 `filter` 时推断出它，那就太好了**。"

> [!note] 机制
> - TS **从你为 `array` 传入的类型推断 `T`**。
> - 一旦推断出某次调用的 `T`，TS 就**把它替换进每个出现 `T` 的地方**。
> - `T` 就像**占位类型**，由 typechecker **从上下文填入**；它**参数化了 `Filter` 的类型**，所以叫 generic type parameter。
>
> NOTE（p98）："generic type parameter" 太长，人们常简称 **generic type** 或 **generic**。本书混用这些术语。

> [!note] 尖括号 `<>` 的语义（p98）
> - `<>` 是**声明**泛型类型参数的方式（把它想成**类型里的 `type` 关键字，不过是给泛型用的**）。
> - **你放尖括号的位置决定了泛型的作用域**（只有少数几个地方能放）。
> - TS 保证**在其作用域内，泛型类型参数的所有实例最终都绑定到同一个具体类型**。
> - 一对尖括号里**可以声明任意多个逗号分隔的泛型类型参数**。

> [!tip] 命名约定（NOTE，p99）
> `T` 只是个类型名，你完全可以用 `A`、`Zebra`、`l33t`。
> **约定：用大写单字母，从 `T` 开始，接着 `U`、`V`、`W`……取决于你需要几个。**
> 如果一次声明很多泛型、或用法复杂，**考虑偏离约定，改用描述性名字如 `Value`、`WidgetType`**。
> 有人喜欢从 `A` 开始：
> - **函数式语言用户偏好 `A, B, C`** —— 因为它们像数学证明里的希腊字母 α、β、γ；
> - **面向对象语言用户用 `T`（代表 "Type"）**。
> - **TypeScript 两种风格都支持，但采用后者（T 约定）。**

**每次调用都得到自己的 `T` 绑定：**

```typescript
type Filter = {
  <T>(array: T[], f: (item: T) => boolean): T[]
}

let filter: Filter = (array, f) => // ...

// (a) T is bound to number
filter([1, 2, 3], _ => _ > 2)

// (b) T is bound to string
filter(['a', 'b'], _ => _ !== 'b')

// (c) T is bound to {firstName: string}
let names = [
  {firstName: 'beth'},
  {firstName: 'caitlyn'},
  {firstName: 'xin'}
]
filter(names, _ => _.firstName.startsWith('b'))
```

**TS 绑定 `T` 的四步（以 (a) 为例，p100）：**

1. 从 `filter` 的类型签名，TS 知道 `array` 是**某个类型 T 的元素组成的数组**。
2. TS 注意到我们传入了 `[1, 2, 3]`，所以 **T 必定是 `number`**。
3. **凡见到 `T` 就替换成 `number`**：`f: (item: T) => boolean` 变成 `f: (item: number) => boolean`，返回类型 `T[]` 变成 `number[]`。
4. TS 检查所有类型是否满足可赋值性，并**检查我们传入的 `f` 是否可赋值给它刚推断出的签名**。

> [!note] 理解泛型的正确姿势：**约束**
> **把泛型想成约束**。就像把参数标注为 `n: number` 把 `n` 的值约束为 `number` 类型一样，**用泛型 `T` 就是约束"绑定到 T 的那个类型"在 T 出现的每一处都是同一个类型**。
>
> TIP（p100）：泛型也可用于 **type aliases、classes、interfaces**。**尽可能多用泛型**——它们让你的代码**更通用、可复用、简洁**。

#### 4.11.3 When Are Generics Bound?（p101）

> [!note] 泛型声明的位置**不仅决定作用域，还决定 TS 何时绑定具体类型**
> ```typescript
> type Filter = {
>   <T>(array: T[], f: (item: T) => boolean): T[]
> }
>
> let filter: Filter = (array, f) =>
>   // ...
> ```
> 因为 `<T>` 声明在**调用签名里**（签名左括号 `()` 正前方），TS 会**在我们实际调用 `Filter` 类型的函数时**绑定具体类型。

**如果把 `T` 的作用域提到类型别名 `Filter` 上：**

```typescript
type Filter<T> = {
  (array: T[], f: (item: T) => boolean): T[]
}

let filter: Filter = (array, f) => // Error TS2314: Generic type 'Filter'
  // ...                           // requires 1 type argument(s).

type OtherFilter = Filter          // Error TS2314: Generic type 'Filter'
                                   // requires 1 type argument(s).

let filter: Filter<number> = (array, f) =>
  // ...

type StringFilter = Filter<string>
let stringFilter: StringFilter = (array, f) =>
  // ...
```

> [!note] 通用规律
> **TS 在你"使用"泛型时绑定具体类型**：
> - **函数** → **调用**时；
> - **类** → **实例化**时（见 "Polymorphism"）；
> - **类型别名和 interface** → **使用或实现**它们时。

#### 4.11.4 Where Can You Declare Generics?（p102）

```typescript
// ① 完整调用签名，T 作用域=单个签名 → 每次调用各自绑定
type Filter = {
  <T>(array: T[], f: (item: T) => boolean): T[]
}
let filter: Filter = // ...

// ② 完整调用签名，T 作用域=所有签名 → 声明 Filter 类型的函数时绑定
type Filter<T> = {
  (array: T[], f: (item: T) => boolean): T[]
}
let filter: Filter<number> = // ...

// ③ 同①，但简写调用签名
type Filter = <T>(array: T[], f: (item: T) => boolean) => T[]
let filter: Filter = // ...

// ④ 同②，但简写调用签名
type Filter<T> = (array: T[], f: (item: T) => boolean) => T[]
let filter: Filter<string> = // ...

// ⑤ 具名函数签名，T 作用域=签名 → 调用时绑定，每次调用各自绑定
function filter<T>(array: T[], f: (item: T) => boolean): T[] {
  // ...
}
```

#### 4.11.5 第二个例子：`map`（p103）

```typescript
function map(array: unknown[], f: (item: unknown) => unknown): unknown[] {
  let result = []
  for (let i = 0; i < array.length; i++) {
    result[i] = f(array[i])
  }
  return result
}
```

**答案：需要两个泛型**

```typescript
function map<T, U>(array: T[], f: (item: T) => U): U[] {
  let result = []
  for (let i = 0; i < array.length; i++) {
    result[i] = f(array[i])
  }
  return result
}
```

> [!note] 为什么是两个
> **`T` = 进来的数组成员类型，`U` = 出去的数组成员类型**。传入 `T` 的数组、一个把 `T` 映射成 `U` 的函数，返回 `U` 的数组。

> [!note] 标准库里的 filter 与 map（p104）
> ```typescript
> interface Array<T> {
>   filter(
>     callbackfn: (value: T, index: number, array: T[]) => any,
>     thisArg?: any
>   ): T[]
>   map<U>(
>     callbackfn: (value: T, index: number, array: T[]) => U,
>     thisArg?: any
>   ): U[]
> }
> ```
> - `filter` 用的是**作用于整个 `Array` interface 的 `T`**。
> - `map` 也用 `T`，**外加一个只作用于 `map` 函数的 `U`**。
> - 含义：**创建数组时 TS 把具体类型绑给 `T`**，该数组上**每次调用 `filter`/`map` 都共享这个已绑定的 `T`**；而**每次调用 `map` 会各自为 `U` 绑定一次**。
> - **JS 标准库里很多函数都是泛型的，尤其 `Array.prototype` 上的那些**：数组可以装任何类型的值，所以把那个类型叫 `T`，于是可以说".push 接受一个 T 类型的参数"、".map 把 T 的数组映射成 U 的数组"。

#### 4.11.6 Generic Type Inference（p104）

```typescript
function map<T, U>(array: T[], f: (item: T) => U): U[] {
  // ...
}

map(
  ['a', 'b', 'c'],  // An array of T
  _ => _ === 'a'    // A function that returns a U
)
// TS infers T is string, U is boolean
```

**也可以显式标注泛型——但是"全有或全无"（all-or-nothing）：**

```typescript
map
<string, boolean>(
  ['a', 'b', 'c'],
  _ => _ === 'a'
)

map
<string>( // Error TS2558: Expected 2 type arguments, but got 1.
  ['a', 'b', 'c'],
  _ => _ === 'a'
)

// OK, because boolean is assignable to boolean | string
map<string, boolean | string>(
  ['a', 'b', 'c'],
  _ => _ === 'a'
)

map<string, number>(
  ['a', 'b', 'c'],
  _ => _ === 'a'  // Error TS2322: Type 'boolean' is not assignable
)                 // to type 'number'.
```

> [!note] 规则
> **要么标注全部必需的泛型类型，要么一个都不标。**
> TS 会**检查每个推断出的泛型类型是否可赋值给对应的显式绑定泛型**；不可赋值就报错。

> [!warning] 经典坑：Promise 推断成 `{}`
> 因为 **TS 只用泛型函数实参的类型来推断泛型**，信息不够时它会**把 `T` 默认为 `{}`**：
> ```typescript
> let promise = new Promise(resolve =>
>   resolve(45)
> )
> promise.then(result => // Inferred as {}
>   result * 4 // Error TS2362: The left-hand side of an arithmetic operation must
> )            // be of type 'any', 'number', 'bigint', or an enum type.
>
> // 修法：显式标注
> let promise = new Promise<number>(resolve =>
>   resolve(45)
> )
> promise.then(result => // number
>   result * 4
> )
> ```

#### 4.11.7 Generic Type Aliases（p106）

```typescript
type MyEvent<T> = {
  target: T
  type: string
}
```

> [!warning] 唯一合法的声明位置
> **在类型别名里声明泛型的唯一合法位置：紧跟在类型别名名字之后、赋值 `=` 之前。**

```typescript
type ButtonEvent = MyEvent<HTMLButtonElement>
```

> [!note] 使用泛型类型时必须显式绑定
> **使用像 `MyEvent` 这样的泛型类型时，必须显式绑定它的类型参数——它们不会被推断出来**：
> ```typescript
> let myEvent: Event<HTMLButtonElement | null> = {
>   target: document.querySelector('#myButton'),
>   type: 'click'
> }
> ```

**用 `MyEvent` 构建另一个类型：**

```typescript
type TimedEvent<T> = {
  event: MyEvent<T>
  from: Date
  to: Date
}
```

**在函数签名里使用泛型类型别名：**

```typescript
function triggerEvent<T>(event: MyEvent<T>): void {
  // ...
}

triggerEvent({ // T is Element | null
  target: document.querySelector('#myButton'),
  type: 'mouseover'
})
```

**TS 的推断步骤（p107–108）：**

1. 我们用一个对象调用 `triggerEvent`。
2. TS 看到：按函数签名，传入的实参必须是 `MyEvent<T>` 类型；并且我们定义 `MyEvent<T>` 为 `{target: T, type: string}`。
3. TS 注意到传入对象的 `target` 字段是 `document.querySelector('#myButton')` → **T 必为 `Element | null`**。
4. TS 把**每处 `T` 都替换成 `Element | null`**。
5. TS 检查所有类型满足可赋值性 → 通过。

#### 4.11.8 Bounded Polymorphism 有界多态（p108）

> [!note] 动机
> 有时只说"这个东西是某个泛型类型 T、那个东西也必须是同一个 T"**还不够**；你还想说 **"类型 U 至少应该是 T"**——这叫**给 U 加上界（upper bound）**。

**NOTE（p108）二叉树基础**（为照顾没接触过的读者）：
二叉树 = 一种数据结构；由**节点**组成；**一个节点持有一个值，最多可指向两个子节点**；节点分两种：**叶节点（leaf node，无子节点）** 和 **内部节点（inner node，至少一个子节点）**。

```typescript
type TreeNode = {
  value: string
}
type LeafNode = TreeNode & {
  isLeaf: true
}
type InnerNode = TreeNode & {
  children: [TreeNode] | [TreeNode, TreeNode]
}
```

**期望的用法：**

```typescript
let a: TreeNode = {value: 'a'}
let b: LeafNode = {value: 'b', isLeaf: true}
let c: InnerNode = {value: 'c', children: [b]}

let a1 = mapNode(a, _ => _.toUpperCase()) // TreeNode
let b1 = mapNode(b, _ => _.toUpperCase()) // LeafNode
let c1 = mapNode(c, _ => _.toUpperCase()) // InnerNode
```

**答案：**

```typescript
function mapNode<T extends TreeNode>(
  node: T,
  f: (value: string) => string
): T {
  return {
    ...node,
    value: f(node.value)
  }
}
```

**四条拆解：**

1. `mapNode` 定义**单个泛型类型参数 `T`**，**`T` 的上界是 `TreeNode`**——即 **T 可以是 `TreeNode` 或它的任何子类型**。
2. 第一个参数是 `T` 类型的 `node`。
3. 因为说了 `node extends TreeNode`，**传一个非 `TreeNode`（如 `{}`、`null`、`TreeNode` 数组）会立刻红波浪线**。
4. 返回 `T` 类型的值——**记住 T 可能是 `TreeNode` 或它的任意子类型**。

> [!warning] 为什么非这么写不可（p110–111，三种写法的对比）
> - **若只写 `T`（不带 `extends TreeNode`）** → **编译时报错**，因为你**不能安全地在无界的 `T` 上读 `node.value`**（万一用户传个 number 呢？）。
> - **若完全不用 `T`，写成 `(node: TreeNode, f) => TreeNode`** → **映射后信息丢失**：`a1`、`b1`、`c1` **全都退化成 `TreeNode`**。
> - **用 `T extends TreeNode`** → **既保留输入节点的具体类型（`TreeNode` / `LeafNode` / `InnerNode`），又能在映射后依然保留**。

**多重约束：extends 交叉类型（p111）**

```typescript
type HasSides = {numberOfSides: number}
type SidesHaveLength = {sideLength: number}

function logPerimeter<
  Shape extends HasSides & SidesHaveLength
>(s: Shape): Shape {
  console.log(s.numberOfSides * s.sideLength)
  return s
}

type Square = HasSides & SidesHaveLength
let square: Square = {numberOfSides: 4, sideLength: 3}
logPerimeter(square) // Square, logs "12"
```

> [!note] 要点
> 想要**多个类型约束**？**extends 这些约束的交叉（`&`）**。
> `logPerimeter` **返回你给它的完全相同的类型**。

**用有界多态建模变参（arity）（p111–113）**

```typescript
function call(
  f: (...args: unknown[]) => unknown,
  ...args: unknown[]
): unknown {
  return f(...args)
}

function fill(length: number, value: string): string[] {
  return Array.from({length}, () => value)
}

call(fill, 10, 'a') // evaluates to an array of 10 'a's
```

**要表达的三个约束：**

1. `f` 应该是**接受某组参数 `T`、返回某类型 `R`** 的函数——**事先不知道有几个参数**。
2. `call` 接受 `f` 以及 **`f` 本身接受的那同一组参数 `T`**。
3. `call` 返回 **`f` 返回的那个类型 `R`**。

```typescript
function call<T extends unknown[], R>(
  f: (...args: T) => R,
  ...args: T
): R {
  return f(...args)
}
```

**逐步拆解（p113）：**

- `call` 是**变参函数**，有两个类型参数 `T` 和 `R`；**`T` 是 `unknown[]` 的子类型**，即 **T 是任意类型的数组或元组**。
- 第一个参数 `f` 也是变参，且**它的参数与 `args` 共享同一个类型**（`args` 是什么类型，`f` 的参数就是完全相同的类型）。
- `...args` 是 **rest 参数**，`args` 的类型是 `T`，且 **T 必须是数组类型**（**如果忘了写 `T extends` 数组类型，TS 会给你红波浪线**），于是 **TS 会根据我们为 `args` 传入的具体实参推断出一个元组类型给 `T`**。
- `call` 返回 `R` 类型的值（`R` 绑定到 `f` 的返回类型）。

```typescript
let a = call(fill, 10, 'a')      // string[]
let b = call(fill, 10)           // Error TS2554: Expected 3 arguments; got 2.
let c = call(fill, 10, 'a', 'z') // Error TS2554: Expected 3 arguments; got 4.
```

> [!tip] 延伸
> 本书后面 "Improving Type Inference for Tuples" 会用**同样的技巧**（利用 TS 为 rest 参数推断元组类型）来改进元组的类型推断。

#### 4.11.9 Generic Type Defaults（p113）

```typescript
type MyEvent<T = HTMLElement> = {
  target: T
  type: string
}
```

```typescript
type MyEvent<T extends HTMLElement = HTMLElement> = {
  target: T
  type: string
}
```

```typescript
let myEvent: MyEvent = {
  target: myElement,
  type: string
}
```

> [!warning] 排序规则（和函数可选参数一样）
> **带默认值的泛型类型必须出现在不带默认值的泛型类型之后**：
> ```typescript
> // Good
> type MyEvent2<
>   Type extends string,
>   Target extends HTMLElement = HTMLElement,
> > = {
>   target: Target
>   type: Type
> }
>
> // Bad
> type MyEvent3<
>   Target extends HTMLElement = HTMLElement,
>   Type extends string  // Error TS2706: Required type parameters may
> > = {                  // not follow optional type parameters.
>   target: Target
>   type: Type
> }
> ```

### 4.12 Type-Driven Development 类型驱动开发（p115）

> [!note] TYPE-DRIVEN DEVELOPMENT（核心定义）
> **A style of programming where you sketch out type signatures first, and fill in values later.**
> ——**先草拟类型签名，后填值**的编程风格。

- 静态类型系统的意义在于**约束一个表达式能持有的值的类型**。**类型系统越富表现力，它告诉你的关于那个值的信息就越多。**
- 把一个富表现力的类型系统用在函数上，**函数的类型签名可能就告诉了你关于这个函数的大部分你需要知道的东西**。

```typescript
function map<T, U>(array: T[], f: (item: T) => U): U[] {
  // ...
}
```

> [!note] 核心结论
> 光看这个签名——**哪怕你从没见过 `map`**——你也该对它是干什么的有些直觉：接受 `T` 的数组 + 一个把 `T` 映射成 `U` 的函数，返回 `U` 的数组。**你不需要看实现就知道！**
>
> **实践建议：写 TS 程序时，先定义函数的类型签名（lead with the types），之后再填实现。先在类型层面勾勒程序，能确保在高层面一切说得通，再下沉到实现。**
> 作者说明：到目前为止本书一直是**反过来**的（先实现后推类型）；从这里开始**切换模式**——**先草拟类型，后填细节**。

### 4.13 Summary（p116）

> [!note] 本章覆盖清单
> ①如何声明与调用函数 ②如何给参数定型 ③如何把常见的 JS 函数特性（默认参数、rest 参数、generator 函数、iterator）表达成 TS ④函数的**调用签名与实现的区别** ⑤**contextual typing** ⑥重载函数的各种方式 ⑦函数与类型别名的**多态**（为什么有用、如何/在哪里声明泛型、TS 如何推断泛型、如何声明并加上**界**和**默认值**） ⑧**type-driven development**。

### 4.14 Exercises（p117）

> [!question] 自测
> 1. 函数类型签名里，**TypeScript 推断哪部分：参数、返回类型、还是两者？**
> 2. **JavaScript 的 `arguments` 对象是类型安全的吗？** 如果不是，你应该用什么替代？
> 3. 你想支持"**立即出发**"的度假预订。请给本章前面的重载函数 `reserve` **增加第三个调用签名——只接受一个 destination，不带显式起始日期**，并更新 `reserve` 的实现以支持这个新重载。

> [!question] 自测（续）
> 4. **[Hard]** 更新本章前面的 `call` 实现（见 "Using bounded polymorphism to model arity"），使它**只对第二个参数是 string 的函数生效**；对所有其他函数，**你的实现应该在编译时失败**。
> 5. 实现一个小型类型安全断言库 `is`。**先草拟类型**。完成后应能这样用：
> ```typescript
> // Compare a string and a string
> is('string', 'otherstring') // false
>
> // Compare a boolean and a boolean
> is(true, false) // false
>
> // Compare a number and a number
> is(42, 42) // true
>
> // Comparing two different types should give a compile-time error
> is(10, 'foo') // Error TS2345: Argument of type '"foo"' is not assignable
>               // to parameter of type 'number'.
>
> // [Hard] I should be able to pass any number of arguments
> is([1], [1, 2], [1, 2, 3]) // false
> ```

> [!note] 第 4 章脚注拾遗（p118）
> - 注 1：**为什么 function constructor 不安全？** 它的类型是 `Function`——一个可调用的对象，带 `Function.prototype` 上的所有原型方法，但**参数和返回类型都没有定型**，所以你想怎么调都行，**TS 只会袖手旁观**。
> - 注 2：`this` 深入见 Kyle Simpson 的 **《You Don't Know JS》** 系列（O'Reilly）。
> - 注 3：**注意 `Object` 和 `Number` 不是 iterator。**
> - 注 4："如果合法 JS → value-level" 这条经验法则的**例外是 enum 和 namespace**：**enum 同时生成类型和值**；**namespace 只存在于 value level**。完整参考见**附录 C**。
> - 注 5：**callback（回调）** = 你作为参数传给另一个函数的函数。
> - 注 6：更多见 "Refinement"。
> - 注 7：**重载解析顺序的小例外**——TS 会**把字面量重载提到非字面量重载之前**，再按顺序解析。不过**别依赖这个特性**，它会让你的重载对不熟悉该行为的工程师来说难以理解。
> - 注 8：为简化实现，我们的 `call` 函数**不考虑 `this`**。
> - 注 9：有些语言（如类 Haskell 的 **Idris**）内建**约束求解器**，能**从你写的签名自动为你实现函数体**！

---

## 第 5 章 Classes and Interfaces（p119）

> [!abstract] 本章主线
> TS 的类**大量借鉴 C#**：支持**可见性修饰符、属性初始化器、多态、**装饰器**（decorators）、接口**。
> 因为 TS 类**编译成普通 JS 类**，所以也能**以类型安全的方式表达 mixin 这类 JS 惯用法**。
>
> [!warning] 关键区分：哪些生成运行时代码？
>
> | 特性 | 是否生成运行时代码 |
> |---|---|
> | **property initializers（属性初始化器）**、**decorators（装饰器）** | **是**（JS 类也支持） |
> | **visibility modifiers（可见性修饰符）**、**interfaces（接口）**、**generics（泛型）** | **否**（TS 独有，**只存在于编译期**） |
>
> 本章用一个**国际象棋引擎**的扩展例子贯穿。

### 5.1 Classes and Inheritance（p119）

**先草拟类型（type-driven development 实践）：**

```typescript
// Represents a chess game
class Game {}

// A chess piece
class Piece {}

// A set of coordinates for a piece
class Position {}
```

**六种棋子：**

```typescript
// ...
class King extends Piece {}
class Queen extends Piece {}
class Bishop extends Piece {}
class Knight extends Piece {}
class Rook extends Piece {}
class Pawn extends Piece {}
```

> [!info] 建议复习原书图表：第 121 页 - 图 5-1 Standard algebraic notation in chess
> 一句话概括：国际象棋坐标用 **(字母, 数字)** 对表示——**字母沿 x 轴从左到右，数字沿 y 轴从下到上**；
> 核心结论是**字母 A–H 叫 "files（列）"、数字 1–8 叫 "ranks（行）"（y 轴是倒置的）**。

```typescript
type Color = 'Black' | 'White'
type File = 'A' | 'B' | 'C' | 'D' | 'E' | 'F' | 'G' | 'H'
type Rank = 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8


class Position {
  constructor(
    private file: File,

    private rank: Rank
  ) {}
}
```

```typescript
class Piece {
  protected position: Position

  constructor(
    private readonly color: Color,

    file: File,
    rank: Rank
  ) {
    this.position = new Position(file, rank)
  }
}
```

> [!note] 为什么要写成类型字面量的联合？
> 因为**颜色、rank、file 的可能取值很少**，可以**手工枚举**成类型字面量。
> 收益：**把这些类型的域从"所有字符串 / 所有数字"收窄到"屈指可数的几个具体字符串和数字"**，挤出额外安全性。

**三个修饰符的语义拆解（p122–123）：**

| 写法 | 语义 |
|---|---|
| 构造函数里的 **`private`** | **自动把参数赋给 `this`**（`this.file` 等），并把可见性设为 private：**`Piece` 实例内部**的代码可读写，**`Piece` 实例外部**的代码不行 |
| **`protected position`** | 像 `private` 一样把它赋给 `this`，但**对 `Piece` 实例和 `Piece` 的任何子类实例都可见** |
| **`private readonly color`** | `private` = 赋给 `this` 且**只能从 `Piece` 实例访问**；`readonly` = **初次赋值之后只能读、不能再写** |

> [!warning] `private` 的一个易错细节
> **`Piece` 的不同实例之间可以访问彼此的 private 成员**；而**任何其他类的实例——哪怕是 `Piece` 的子类——都不行**。

> [!warning] 为什么必须在构造函数里给 `position` 赋值？
> 声明 `position` 时**没赋值**，所以**必须在 `Piece` 的构造函数里赋值**。
> 如果没赋，TS 会告诉你**该变量不是 definitely assigned**——即：**你说它是 `T` 类型，但实际上它是 `T \| undefined`**（因为既没在属性初始化器里、也没在构造函数里赋值），于是你得改签名以表明它**不一定是 `Position`，也可能是 `undefined`**。

> [!note] TSC FLAGS: strictNullChecks 与 strictPropertyInitialization（p123）
> 想**开启类实例变量的 definite assignment 检查**，需要开启 **`strictNullChecks`** 和 **`strictPropertyInitialization`**。**开了 `strict` 就都有了。**

> [!note] 三种访问修饰符（p123，必背）
>
> | 修饰符 | 可见范围 |
> |---|---|
> | **`public`** | **任何地方都可访问**——**默认访问级别** |
> | **`protected`** | **该类及子类的实例**可访问 |
> | **`private`** | **只有该类的实例**可访问 |
>
> 用途：**设计出"不暴露过多实现细节、只暴露定义良好的 API"的类**。

#### 5.1.1 `abstract` 抽象类与抽象方法（p123）

```typescript
// ...
abstract class Piece {
  constructor(
    // ...
```

```typescript
new Piece('White', 'E', 1)  // Error TS2511: Cannot create an instance
                            // of an abstract class.
```

> [!note] `abstract` 的两层含义
> 1. **不能直接实例化该类**（TS2511）。
> 2. **但并不意味着不能在它上面定义方法**：
> ```typescript
> // ...
> abstract class Piece {
>   // ...
>   moveTo(position: Position) {
>     this.position = position
>   }
>   abstract canMoveTo(position: Position): boolean
> }
> ```
> - `abstract canMoveTo`：**告诉子类必须实现一个与该签名兼容的 `canMoveTo`**；**继承 `Piece` 却忘了实现抽象方法的，是编译时类型错误**。
> - `moveTo`：**带默认实现**（子类可覆写）。**没加访问修饰符 → 默认 public**，任何其他代码都可读写。

**实现 `canMoveTo` + 便利函数 `distanceFrom`（p124）：**

```typescript
// ...
class Position {
  // ...
  distanceFrom(position: Position) {
    return {
      rank: Math.abs(position.rank - this.rank),
      file: Math.abs(position.file.charCodeAt(0) - this.file.charCodeAt(0))
    }
  }
}

class King extends Piece {
  canMoveTo(position: Position) {
    let distance = this.position.distanceFrom(position)
    return distance.rank < 2 && distance.file < 2
  }
}
```

**创建 Game 时自动生成棋盘和棋子（p125）：**

```typescript
// ...
class Game {
  private pieces = Game.makePieces()

  private static makePieces() {
    return [

      // Kings
      new King('White', 'E', 1),
      new King('Black', 'E', 8),

      // Queens
      new Queen('White', 'D', 1),
      new Queen('Black', 'D', 8),

      // Bishops
      new Bishop('White', 'C', 1),
      new Bishop('White', 'F', 1),
      new Bishop('Black', 'C', 8),
      new Bishop('Black', 'F', 8),

      // ...
    ]
  }
}
```

> [!info] 建议复习原书图表：第 126 页 - 图 5-2 TypeScript helps us stick to valid ranks and files
> 一句话概括：因为 `Rank` 和 `File` 定得足够严格，输入字母 `'J'` 或越界数字 `12` 会报编译期错误；
> 核心结论是**用类型字面量联合把值域收窄，可以把"运行时才发现的非法输入"提前到编译期拦截**。

> [!note] 类的小结（p126）
> - 用 **`class`** 声明类，用 **`extends`** 继承。
> - 类可以是 **concrete** 或 **abstract**；**抽象类可以有抽象方法和抽象属性**。
> - 方法可以是 **`private` / `protected` / 默认 `public`**；可以是**实例方法**或**静态方法**。
> - 类可以有**实例属性**，同样可 `private` / `protected` / 默认 `public`；可以在**构造函数参数**里声明，也可以作为**属性初始化器**声明。
> - 声明实例属性时可以标记为 **`readonly`**。

### 5.2 `super`（p126）

> [!note] 两种 super 调用
> 1. **方法调用**：如 `super.take`——子类实例用它调用父类版本的方法。
> 2. **构造函数调用**：特殊形式 **`super()`**，**只能从构造函数里调用**。**如果子类有构造函数，你必须从子类构造函数里调用 `super()`** 才能正确接线——**忘了的话 TS 会警告你**（作者比喻：这点上它像一头酷炫的未来机器人大象）。

> [!warning] 限制
> **`super` 只能访问父类的方法，不能访问父类的属性。**

### 5.3 Using `this` as a Return Type（p127）

> [!note] 核心思路
> 就像可以把 `this` 当值用，也可以**把它当类型用**（见 "Typing this"）。**在类里，`this` 类型对标注方法的返回类型很有用。**

```typescript
let set = new Set
set.add(1).add(2).add(3)
set.has(2) // true
set.has(4) // false
```

**第一版：返回 `Set`**

```typescript
class Set {
  has(value: number): boolean {
    // ...
  }
  add(value: number): Set {
    // ...
  }
}
```

```typescript
class MutableSet extends Set {
  delete(value: number): boolean {
    // ...
  }
}
```

> [!warning] 问题：子类必须覆写签名
> `Set` 的 `add` 仍返回 `Set`，所以子类必须**覆写成 `MutableSet`**：
> ```typescript
> class MutableSet extends Set {
>   delete(value: number): boolean {
>     // ...
>   }
>   add(value: number): MutableSet {
>     // ...
>   }
> }
> ```
> **这很 tedious**——每个返回 `this` 的方法都得覆写一遍签名。**如果为了满足 typechecker 你得把每个方法都覆写一遍，那继承基类到底还有什么意义？**

**解法：用 `this` 作为返回类型注解**

```typescript
class Set {
  has(value: number): boolean {
    // ...
  }
  add(value: number): this {
    // ...
  }
}
```

```typescript
class MutableSet extends Set {
  delete(value: number): boolean {
    // ...
  }
}
```

> [!note] 机制
> **`Set` 里的 `this` 指向 `Set` 实例，`MutableSet` 里的 `this` 指向 `MutableSet` 实例**——所以可以从 `MutableSet` 里删掉 `add` 的覆写。
> **这对链式 API（chained APIs）极其方便**，见 "Builder Pattern"。

### 5.4 Interfaces（p129）

> [!note] 与 type alias 的关系
> 和类型别名一样，**接口是给类型命名的方式**，免得内联定义。
> **两者大多是"同一件事的两种语法"**（就像函数表达式与函数声明），但**有几点小差异**。

```typescript
type Sushi = {
  calories: number
  salty: boolean
  tasty: boolean
}
```

```typescript
interface Sushi {
  calories: number
  salty: boolean
  tasty: boolean
}
```

> [!note] 共同点
> **凡是用过 `Sushi` 类型别名的地方，都可以改用 `Sushi` 接口**。两种声明**都定义形状**，且**那些形状互相可赋值（事实上完全相同）**。

**组合类型时的对比：**

```typescript
type Food = {
  calories: number
  tasty: boolean
}
type Sushi = Food & {
  salty: boolean
}
type Cake = Food & {
  sweet: boolean
}
```

```typescript
interface Food {
  calories: number
  tasty: boolean
}
interface Sushi extends Food {
  salty: boolean
}
interface Cake extends Food {
  sweet: boolean
}
```

> [!note] NOTE（p131）
> **接口不必 extends 另一个接口**——事实上，**一个 interface 可以 extends 任何形状**：**对象类型、类、或另一个接口**。

#### 5.4.1 `interface` 与 `type` 的三点差异（p131，必背）

> [!note] 差异 1：**类型别名更通用**
> **类型别名的右侧可以是任何类型，包括类型表达式**（一个类型 + 若干类型操作符如 `&` / `\|`）；**接口的右侧必须是一个形状（shape）**。
> 下面这两个**没法**改写成接口：
> ```typescript
> type A = number
> type B = A | string
> ```

> [!note] 差异 2：**`extends` 会做可赋值性检查，交叉类型不会**
> ```typescript
> interface A {
>   good(x: number): string
>   bad(x: number): string
> }
>
> interface B extends A {
>   good(x: string | number): string
>   bad(x: string): string  // Error TS2430: Interface 'B' incorrectly extends
> }                         // interface 'A'. Type 'number' is not assignable
>                           // to type 'string'.
> ```
> **当你 extends 一个接口时，TS 会确保被扩展的接口可赋值给你的扩展。**
> **用交叉类型（`&`）则不会**：把上例的接口换成类型别名、`extends` 换成 `&`，**TS 会尽力把你的扩展与被扩展的类型合并，结果是给 `bad` 产生一个重载签名，而不是编译时错误**。
> **建模对象类型的继承时，接口做的这个可赋值性检查是帮助你抓错的好工具。**

> [!note] 差异 3：**同名接口自动合并；同名类型别名报错**
> **同一作用域里多个同名接口会被自动合并**；**多个同名类型别名会抛编译时错误**。这个特性叫 **declaration merging（声明合并）**。

### 5.5 Declaration Merging 声明合并（p132）

```typescript
// User has a single field, name
interface User {
  name: string
}

// User now has two fields, name and age
interface User {
  age: number
}

let a: User = {
  name: 'Ashley',
  age: 30
}
```

```typescript
type User = {  // Error TS2300: Duplicate identifier 'User'.
  name: string
}

type User = {  // Error TS2300: Duplicate identifier 'User'.
  age: number
}
```

> [!warning] 两个接口不能冲突（p133）
> **如果一个把某属性定为 `T`，另一个定为 `U`，且 `T` 与 `U` 不相同，就会报错**：
> ```typescript
> interface User {
>   age: string
> }
>
> interface User {
>   age: number  // Error TS2717: Subsequent property declarations must have
> }              // the same type. Property 'age' must be of type 'string',
>                // but here has type 'number'.
> ```
> **如果接口声明了泛型，两个接口要能合并，泛型必须以完全相同的方式声明——连泛型名字都要一样**：
> ```typescript
> interface User<Age extends number> {  // Error TS2428: All declarations of 'User'
>   age: Age                            // must have identical type parameters.
> }
>
> interface User<Age extends string> {
>   age: Age
> }
> ```

> [!note] 有趣的细节
> **这是 TS 少有的、要求两个类型不仅"可赋值"而且"完全相同（identical）"的地方。**

### 5.6 Implementations（`implements`）（p134）

> [!note] 为什么用 `implements`
> 声明类时可用 **`implements`** 关键字表明它满足某个接口。像其他显式类型标注一样，这是**一种方便的方式，用来在尽可能靠近实现的地方加一个类型级约束**，**这样实现出错时的报错不会跑到下游、变得不明所以**。
> 它也是实现**适配器（adapter）、工厂（factory）、策略（strategy）**等常见设计模式的熟悉方式。

```typescript
interface Animal {
  eat(food: string): void
  sleep(hours: number): void
}

class Cat implements Animal {
  eat(food: string) {
    console.info('Ate some', food, '. Mmm!')
  }
  sleep(hours: number) {
    console.info('Slept for', hours, 'hours')
  }
}
```

> [!note] 接口的能/不能
> - `Cat` **必须实现 `Animal` 声明的每个方法**，也**可以额外实现更多方法和属性**。
> - 接口**可以声明实例属性**，但**不能声明可见性修饰符**（`private` / `protected` / `public`），**也不能用 `static` 关键字**。
> - **可以把实例属性标为 `readonly`**（和对象类型里一样）：
> ```typescript
> interface Animal {
>   readonly name: string
>   eat(food: string): void
>   sleep(hours: number): void
> }
> ```

**可以实现多个接口：**

```typescript
interface Animal {
  readonly name: string
  eat(food: string): void
  sleep(hours: number): void
}

interface Feline {
  meow(): void
}

class Cat implements Animal, Feline {
  name = 'Whiskers'
  eat(food: string) {
    console.info('Ate some', food, '. Mmm!')
  }
  sleep(hours: number) {
    console.info('Slept for', hours, 'hours')
  }
  meow() {
    console.info('Meow')
  }
}
```

> [!info] 建议复习原书图表：第 136 页 - 图 5-3 TypeScript throws an error when you forget to implement a required method
> 一句话概括：忘了实现接口要求的方法/属性，或实现错了，编辑器直接报错；
> 核心结论是**`implements` 把"类是否满足契约"的检查点前移到类定义处**。

### 5.7 Implementing Interfaces Versus Extending Abstract Classes（p136）

> [!note] 对比（必背）
>
> | 维度 | Interface | Abstract class |
> |---|---|---|
> | 定位 | **更通用、更轻量** | **更专用、功能更丰富** |
> | 建模对象 | **一种形状**——在值层面可以是**对象、数组、函数、类、或类实例** | **只能是类** |
> | 是否 emit JS 代码 | **不 emit**，**只存在于编译期** | **emit 运行时代码**（一个 JS 类） |
> | 能否有构造函数 | 不能 | **能** |
> | 能否提供默认实现 | 不能 | **能** |
> | 能否设置访问修饰符 | 不能 | **能** |
>
> **怎么选：当实现要在多个类之间共享时 → 用抽象类；当你需要一种轻量的方式说"这个类是个 T" → 用接口。**

### 5.8 Classes Are Structurally Typed（p137）

> [!warning] 反直觉（C# / Java / Scala 背景必看）
> **和 TS 里所有其他类型一样，TS 按结构而非名字比较类。一个类与任何共享其形状的其他类型兼容，包括一个定义了相同属性/方法的普通老对象。**
> 这意味着：**如果你有个函数接受 `Zebra`，你给它一个 `Poodle`，TS 可能毫不在意：**
> ```typescript
> class Zebra {
>   trot() {
>     // ...
>   }
> }
>
> class Poodle {
>   trot() {
>     // ...
>   }
> }
>
> function ambleAround(animal: Zebra) {
>   animal.trot()
> }
>
> let zebra = new Zebra
> let poodle = new Poodle
>
> ambleAround(zebra)   // OK
> ambleAround(poodle)  // OK
> ```
> 作者吐槽：**正如系统发生学家所知，斑马可不是贵宾犬——但 TS 不在乎！** 只要 `Poodle` 可赋值给 `Zebra`，从函数视角二者就是可互换的，**唯一重要的是它们都实现了 `.trot`**。
> **几乎所有名义类型（nominally typed）类的语言都会在这里报错；但 TS 彻头彻尾是结构化类型的，所以这段代码完全可以接受。**

> [!warning] 唯一例外：带 `private` / `protected` 字段的类
> 检查"某形状是否可赋值给一个类"时，**如果该类有任何 private/protected 字段，且该形状不是该类（或其子类）的实例，那么该形状就不可赋值给这个类**：
> ```typescript
> class A {
>   private x = 1
> }
> class B extends A {}
> function f(a: A) {}
>
> f(new A)   // OK
> f(new B)   // OK
>
> f({x: 1})  // Error TS2345: Argument of type '{x: number}' is not
>            // assignable to parameter of type 'A'. Property 'x' is
>            // private in type 'A' but not in type '{x: number}'.
> ```

### 5.9 Classes Declare Both Values and Types（p138）

> [!note] 类型与值是分开命名空间（namespace）的
> ```typescript
> // values
> let a = 1999
> function b() {}
>
> // types
> type a = number
> interface b {
>   (): void
> }
> ```
> **TS 会根据你如何使用一个术语，从上下文判断该解析为类型还是值**：
> ```typescript
> // ...
> if (a + 1 > 3) //... // TypeScript infers from context that you mean the value a
> let x: a = 3         // TypeScript infers from context that you mean the type a
> ```
> 这种**上下文术语解析（contextual term resolution）** 让我们能做**伴生类型（companion types）**（见 "Companion Object Pattern"）。

> [!note] **类和枚举是特殊的**——它们**同时生成一个类型（在类型命名空间）和一个值（在值命名空间）**
> ```typescript
> class C {}
> let c: C
>   = new C
>
> enum E {F, G}
> let e: E
>   = E.F
> ```
> 逐句解释：
> - `let c: C` → 这里的 **`C` 指类 `C` 的实例类型**。
> - `= new C` → 这里的 **`C` 指 `C` 这个值**。
> - `let e: E` → 这里的 **`E` 指枚举 `E` 的类型**。
> - `= E.F` → 这里的 **`E` 指 `E` 这个值**。

**为什么需要两者？**

- 需要说"**这个变量应该是这个类的实例**"（枚举同理："这个变量应该是这个枚举的成员"）→ 因为**类和枚举在类型层面生成了类型**，所以这种 "is-a" 关系很容易表达。
- 也需要在**运行时表示一个类**，以便 `new` 它、调它的静态方法、对它做元编程、用 `instanceof` 操作它 → 所以**类也需要生成一个值**。

#### 5.9.1 `typeof` 与构造函数签名（p139）

> [!note] 怎么谈论"类本身"？
> 上例里 `C` 指的是**类 `C` 的实例**。要谈论 **`C` 这个类本身**，用 **`typeof`** 关键字——**TS 提供的一个类型操作符，类似 JS 值层面的 `typeof`，但作用于类型**。

```typescript
type State = {
  [key: string]: string
}

class StringDatabase {
  state: State = {}
  get(key: string): string | null {
    return key in this.state ? this.state[key] : null
  }
  set(key: string, value: string): void {
    this.state[key] = value
  }
  static from(state: State) {
    let db = new StringDatabase
    for (let key in state) {
      db.set(key, state[key])
    }
    return db
  }
}
```

> [!note] 这个类声明生成了什么类型？（两个！）
> ```typescript
> // ① 实例类型 StringDatabase：
> interface StringDatabase {
>   state: State
>   get(key: string): string | null
>   set(key: string, value: string): void
> }
>
> // ② 构造函数类型 typeof StringDatabase：
> interface StringDatabaseConstructor {
>   new(): StringDatabase
>   from(state: State): StringDatabase
> }
> ```
> - `StringDatabaseConstructor` 有单个方法 `.from`，且 **new 这个构造函数会得到一个 `StringDatabase` 实例**。两者合起来**同时建模了一个类的构造函数侧与实例侧**。
> - **`new()` 这一位叫构造函数签名（constructor signature）**，是 TS 表达"某类型可以用 `new` 操作符实例化"的方式。**因为 TS 是结构化类型的，这是我们描述"类是什么"所能做的最好程度：类 = 任何可以被 new 的东西。**

```typescript
class StringDatabase {
  constructor(public state: State = {}) {}
  // ...
}

interface StringDatabaseConstructor {
  new(state?: State): StringDatabase
  from(state: State): StringDatabase
}
```

> [!note] 总结
> **一个类声明不仅在值层面和类型层面各生成术语，还在类型层面生成两个术语：一个表示类的实例；一个表示类构造函数本身（用 `typeof` 类型操作符可达）。**

### 5.10 Polymorphism（p141）

> [!note] 类和接口**对泛型类型参数有丰富支持，包括默认值和界**。可以**把泛型作用于整个类/接口，也可以只作用于某个方法**。

```typescript
class MyMap<K, V> {

  constructor(initialKey: K, initialValue: V) {

    // ...
  }
  get(key: K): V {

    // ...
  }
  set(key: K, value: V): void {
    // ...
  }
  merge<K1, V1>(map: MyMap<K1, V1>): MyMap<K | K1, V | V1> {

    // ...
  }
  static of<K, V>(k: K, v: V): MyMap<K, V> {

    // ...
  }
}
```

**五条要点：**

1. **声明类时绑定类级泛型**。此处 `K` 和 `V` **对 `MyMap` 上每个实例方法和实例属性都可用**。
2. **不能在构造函数里声明泛型**——**把声明上移到类声明处**。
3. **类内部的任何地方都可以使用类级泛型**。
4. **实例方法既能访问类级泛型，也能在上面再声明自己的泛型**。`.merge` 用了类级的 `K`、`V`，**外加自己声明的 `K1`、`V1`**。
5. **静态方法不能访问类的泛型**——就像在值层面它们不能访问类的实例变量一样。`of` **访问不到 `K`、`V`，而是自己声明了 `K` 和 `V`**。

```typescript
interface MyMap<K, V> {
  get(key: K): V
  set(key: K, value: V): void
}
```

```typescript
let a = new MyMap<string, number>('k', 1) // MyMap<string, number>
let b = new MyMap('k', true) // MyMap<string, boolean>

a.get('k')
b.set('k', false)
```

> [!note] 像函数一样，**既可以显式绑定具体类型，也可以让 TS 推断**。

### 5.11 Mixins（p143）

> [!note] 动机
> **JS 和 TS 都没有 `trait` 或 `mixin` 关键字**，但自己实现很直接。二者都是**模拟多重继承**（一个类 extends 多个类）与**面向角色编程（role-oriented programming）**的方式——后者不说"这个东西是 Shape"，而是描述**一个东西的属性**，如"它是可测量的"或"它有四条边"。**用 "can" 和 "has-a" 关系取代 "is-a" 关系。**

> [!note] mixin 的约定
> - **可以有 state（即实例属性）**
> - **只能提供具体方法（不能是抽象方法）**
> - **可以有构造函数，按它们被混入的顺序被调用**

**实现一个调试库 EZDebug：**

```typescript
class User {
  // ...
}

User.debug() // evaluates to 'User({"id": 3, "name": "Emma Gluzman"})'
```

> [!note] mixin 的本质
> **mixin 就是一个"接受一个类构造函数、返回一个类构造函数"的函数**。

```typescript
type ClassConstructor = new(...args: any[]) => {}


function withEZDebug<C extends ClassConstructor>(Class: C) {

  return class extends Class {

    constructor(...args: any[]) {

      super(...args)

    }
  }
}
```

**六步拆解（p144–145）：**

1. 声明 `ClassConstructor` 类型，代表**任意构造函数**。**因为 TS 完全结构化类型，我们把构造函数定义为"任何可以被 new 的东西"**。不知道参数类型，就说它接受任意数量、任意类型的参数。
2. 用**单个类型参数 `C`** 声明 `withEZDebug`，**用 `extends` 子句强制 `C` 至少是一个类构造函数**。**我们让 TS 推断 `withEZDebug` 的返回类型**，它是 **`C` 与新匿名类的交叉**。
3. 因为 mixin 是"接受构造函数、返回构造函数"的函数，所以**返回一个匿名类构造函数**。
4. 该类构造函数**至少得接受你传入的类可能接受的参数**；由于事先不知道你会传什么类，**只能尽量通用——任意数量、任意类型的参数**，与 `ClassConstructor` 一致。
5. 因为这个匿名类 extends 了另一个类，**为了正确接线，记得也要调用 `Class` 的构造函数**。
6. **和普通 JS 类一样，如果构造函数里没有别的逻辑，可以省略那几行**（本例就会省略）。

**加上 `.debug`：**

```typescript
type ClassConstructor = new(...args: any[]) => {}

function withEZDebug<C extends ClassConstructor>(Class: C) {
  return class extends Class {
    debug() {
      let Name = Class.constructor.name
      let value = this.getDebugValue()
      return Name + '(' + JSON.stringify(value) + ')'
    }
  }
}
```

> [!question] 怎么确保传入的类实现了 `.getDebugValue`？
> **答案：不再接受"随便什么类"，而是用泛型类型确保传入 `withEZDebug` 的类定义了 `.getDebugValue` 方法**：
> ```typescript
> type ClassConstructor<T> = new(...args: any[]) => T
>
>
> function withEZDebug<C extends ClassConstructor<{
>   getDebugValue(): object
>
> }>>(Class: C) {
>   // ...
> }
> ```
> ①给 `ClassConstructor` **加一个泛型类型参数**；②**把一个形状类型绑定到 `ClassConstructor<C>`**，**强制**传给 `withEZDebug` 的构造函数**至少定义了 `.getDebugValue` 方法**。

```typescript
class HardToDebugUser {
  constructor(
    private id: number,
    private firstName: string,
    private lastName: string
  ) {}
  getDebugValue() {
    return {
      id: this.id,
      name: this.firstName + ' ' + this.lastName
    }
  }
}

let User = withEZDebug(HardToDebugUser)
let user = new User(3, 'Emma', 'Gluzman')
user.debug() // evaluates to 'User({"id": 3, "name": "Emma Gluzman"})'
```

> [!tip] 结论
> **你可以给一个类应用任意多个 mixin，得到行为越来越丰富的类，且全程类型安全。** mixin **有助于封装行为**，是**指定可复用行为的富有表现力的方式**。

### 5.12 Decorators 装饰器（p146）

> [!note] 定义与状态
> **装饰器是 TS 的实验性特性**，为**类、类方法、属性、方法参数**的元编程提供干净语法。**它们只是"对你所装饰的东西调用一个函数"的语法。**

> [!note] TSC FLAG: experimentalDecorators（p147）
> 因为它们**仍是实验性的**——意味着**可能以后向不兼容的方式变化，甚至在未来 TS 版本中被完全移除**——**装饰器被藏在 TSC flag 后面**。想玩就在 `tsconfig.json` 里设 **`"experimentalDecorators": true`**。

```typescript
@serializable
class APIPayload {
  getValue(): Payload {
    // ...
  }
}
```

> [!note] 等价写法（不用装饰器）
> ```typescript
> let APIPayload = serializable(class APIPayload {
>   getValue(): Payload {
>     // ...
>   }
> })
> ```

> [!note] 表 5-1（p148，必背）：各类装饰器的期望类型签名
>
> | 装饰对象 | 期望的类型签名 |
> |---|---|
> | **Class** | `(Constructor: {new(...any[]) => any}) => any` |
> | **Method** | `(classPrototype: {}, methodName: string, descriptor: PropertyDescriptor) => any` |
> | **Static method** | `(Constructor: {new(...any[]) => any}, methodName: string, descriptor: PropertyDescriptor) => any` |
> | **Method parameter** | `(classPrototype: {}, paramName: string, index: number) => void` |
> | **Static method parameter** | `(Constructor: {new(...any[]) => any}, paramName: string, index: number) => void` |
> | **Property** | `(classPrototype: {}, propertyName: string) => any` |
> | **Static property** | `(Constructor: {new(...any[]) => any}, propertyName: string) => any` |
> | **Property getter/setter** | `(classPrototype: {}, propertyName: string, descriptor: PropertyDescriptor) => any` |
> | **Static property getter/setter** | `(Constructor: {new(...any[]) => any}, propertyName: string, descriptor: PropertyDescriptor) => any` |

> [!warning] TS **不内建任何装饰器**——你用的装饰器**都得自己实现**（或从 NPM 装）。

```typescript
type ClassConstructor<T> = new(...args: any[]) => T


function serializable<
  T extends ClassConstructor<{

    getValue(): Payload

  }>
>(Constructor: T) {

  return class extends Constructor {

    serialize() {
      return this.getValue().toString()
    }
  }
}
```

**要点：**

- 记住，**`new()` 是我们在 TS 里结构化地给类构造函数定型的方式**。而**对于一个可以被 `extends` 的类构造函数，TS 要求用 `any` 展开来标注它的参数：`new(...any[])`**。
- `@serializable` **可以装饰任何其实例实现了 `.getValue`（返回 `Payload`）方法的类**。
- **类装饰器是接受单个参数（这个类）的函数。如果装饰器函数返回了一个类（如本例），它会在运行时替换被装饰的类；否则返回原来的类。**
- 为了装饰这个类，我们**返回一个 extends 它、并顺路加上 `.serialize` 方法的类**。

> [!warning] 装饰器的致命限制（p149）
> ```typescript
> let payload = new APIPayload
> let serialized = payload.serialize() // Error TS2339: Property 'serialize' does
>                                      // not exist on type 'APIPayload'.
> ```
> **TS 假定装饰器不会改变被装饰物的形状**——即你**没有**添加或删除方法和属性。
> **它在编译期检查你返回的类是否可赋值给你传入的类，但在写作本书时，TS 并不会追踪你在装饰器里做的扩展。**
> **建议：在 TS 装饰器成为更成熟的特性之前，避免使用它们，改用普通函数：**
> ```typescript
> let DecoratedAPIPayload = serializable(APIPayload)
> let payload = new DecoratedAPIPayload
> payload.serialize()                  // string
> ```

### 5.13 Simulating `final` Classes（p150）

> [!note] 背景
> TS **不支持**类或方法的 **`final`** 关键字（某些 OO 语言用它标记"类不可被继承"或"方法不可被覆写"），但**模拟"final 类"很容易**——**利用 private 构造函数**：

```typescript
class MessageQueue {
  private constructor(private messages: string[]) {}
}

class BadQueue extends MessageQueue {}  // Error TS2675: Cannot extend a class
                                        // 'MessageQueue'. Class constructor is
                                        // marked as private.

new MessageQueue([])                    // Error TS2673: Constructor of class
                                        // 'MessageQueue' is private and only
                                        // accessible within the class
                                        // declaration.
```

> [!question] 问题：private 构造函数同时禁止了「继承」和「实例化」，但我们只想要前者
> **解法：加一个静态工厂方法**：
> ```typescript
> class MessageQueue {
>   private constructor(private messages: string[]) {}
>   static create(messages: string[]) {
>     return new MessageQueue(messages)
>   }
> }
>
> class BadQueue extends MessageQueue {}  // Error TS2675: Cannot extend a class
>                                         // 'MessageQueue'. Class constructor is
>                                         // marked as private.
>
> MessageQueue.create([]) // MessageQueue
> ```
> **代价：`MessageQueue` 的 API 变了一点**，但**很好地在编译期阻止了继承**。

### 5.14 Design Patterns 设计模式（p151）

#### 5.14.1 Factory Pattern 工厂模式（p151）

> [!note] 定义
> **工厂模式是一种创建某类型对象的方式，把"具体创建哪个对象"的决定权留给创建该对象的具体工厂。**

```typescript
type Shoe = {
  purpose: string
}

class BalletFlat implements Shoe {
  purpose = 'dancing'
}

class Boot implements Shoe {
  purpose = 'woodcutting'
}

class Sneaker implements Shoe {
  purpose = 'walking'
}
```

> [!note] 注意
> 这个例子用了 `type`，**完全可以用 `interface` 代替**。

```typescript
let Shoe = {
  create(type: 'balletFlat' | 'boot' | 'sneaker'): Shoe {

    switch (type) {

      case 'balletFlat': return new BalletFlat
      case 'boot': return new Boot
      case 'sneaker': return new Sneaker
    }
  }
}
```

> [!note] 关键设计
> **给 `type` 用联合类型**，让 `.create` **尽可能类型安全**，**阻止消费者传入非法的 type**。

> [!note] 工厂模式的取舍（p153）
> - **`switch` on type 让 TS 容易强制你处理了每一种 Shoe。**
> - 本例用了 **companion object pattern**（见 "Companion Object Pattern"）：**声明一个类型 `Shoe` 和一个同名的 值 `Shoe`**（记住 **TS 对值和类型有分开的命名空间**），以此**表示"这个值提供操作该类型的方法"**。
> - 用法：`Shoe.create('boot') // Shoe`
> - **可以走得更远**：在 `Shoe.create` 的签名里表明传 `'boot'` 会给 `Boot`、传 `'sneaker'` 会给 `Sneaker`……**但那会破坏工厂模式给到我们的抽象**（消费者**不该知道**他们会得到哪个具体类，**只知道该类满足某个接口**）。

#### 5.14.2 Builder Pattern 建造者模式（p153）

> [!note] 定义
> **建造者模式是把对象的构造与该对象的实际实现方式分离的一种方式。** 用过 **jQuery** 或 **ES6 的 Map / Set** 的话，这种 API 风格应该很熟悉。

```typescript
new RequestBuilder()
  .setURL('/users')
  .setMethod('get')
  .setData({firstName: 'Anna'})
  .send()
```

```typescript
class RequestBuilder {
  private url: string | null = null

  setURL(url: string): this {
    this.url = url
    return this
  }
}
```

**要点：**

- 用 **private 实例变量 `url`** 记录用户设置的 URL，**初始化为 `null`**。
- **`setURL` 的返回类型是 `this`**（见 "Using this as a Return Type"）——即**用户调用 `setURL` 的那个 `RequestBuilder` 具体实例**。

```typescript
class RequestBuilder {
  private data: object | null = null
  private method: 'get' | 'post' | null = null
  private url: string | null = null

  setMethod(method: 'get' | 'post'): this {
    this.method = method
    return this
  }
  setData(data: object): this {
    this.data = data
    return this
  }
  setURL(url: string): this {
    this.url = url
    return this
  }

  send() {
    // ...
  }
}
```

> [!warning] NOTE（p154）：这个传统 builder 设计**并不完全安全**
> **我们可以在设置 method / URL / data 之前就调用 `.send`**，导致**运行时异常**（记住，那是最糟的一种异常）。
> 改进思路见**练习 4**。

### 5.15 Summary（p155）

> [!note] 第 5 章覆盖清单
> 如何声明类；如何继承类与实现接口；如何用 `abstract` 标记类使其不可实例化；如何用 `static` 把字段/方法放在类上、不加则放在实例上；如何用 `private` / `protected` / `public` 控制字段/方法的访问；如何用 `readonly` 标记字段不可写。
> 还有：安全使用 `this` 与 `super`；**类同时是值和类型**意味着什么；**类型别名与接口的差异**；**声明合并基础**；**类里的泛型类型**。
> 最后：几个更高级的类模式——**mixins、decorators、模拟 final 类**；并推导了几个常见的类设计模式。

### 5.16 Exercises（p155）

> [!question] 自测
> 1. **类和接口的区别是什么？**
> 2. **把类的构造函数标记为 `private` 意味着不能实例化也不能继承。那标记为 `protected` 会怎样？** 在编辑器里试一试，看能不能搞明白。
> 3. 扩展 "Factory Pattern" 的实现**让它更安全**，代价是**稍微破坏抽象**：让消费者**在编译期就知道** `Shoe.create('boot')` 返回 `Boot`、`Shoe.create('balletFlat')` 返回 `BalletFlat`（而不是两者都返回 `Shoe`）。**提示：回想 "Overloaded Function Types"。**
> 4. **[Hard]** 设计**类型安全的 builder 模式**，扩展上文的 Builder 模式以做到：
>    - a. **在编译期保证有人不能在设置至少 URL 和 method 之前调用 `.send`**。如果你**还强制用户按特定顺序调用方法**，这个保证会不会更容易做？（**提示：除了 `this`，你还能返回什么？**）
>    - b. **[Harder]** 如果你想**既做这个保证，又允许人们以任意顺序调用方法**，你会怎么改设计？（**提示：你可以用哪个 TS 特性，让每个方法的返回类型在每次方法调用后"累加"到 `this` 类型上？**）

> [!note] 第 5 章脚注拾遗（p156）
> - 注 1：某些特性**或即将被 JS 类支持**。
> - 注 2：因为 TS 是结构化类型的，**类的关系更像是 "looks-like"（看起来像）**——**任何实现了与你类相同形状的对象都可赋值给你类的类型**。
> - 注 3：**TS 在这里很挑剔**：**一个构造函数类型的参数类型必须是 `any[]`**（**不能是 `void`、`unknown[]` 等**），我们才能 `extends` 它。
> - 注 4：**少数语言（Scala、PHP、Kotlin、Rust 等）实现了 mixin 的精简版，叫 traits（特质）**。Trait 类似 mixin，但**没有构造函数、也不支持实例属性**。这让接线更容易，也**避免了多个 trait 访问与基类共享的 state 时发生冲突**。

---

## 第 6 章 Advanced Types（p157）

> [!abstract] 本章主线（全书难度峰值）
> 1. **类型之间的关系**：subtyping、assignability、**variance（型变）**、**widening（类型拓宽）**
> 2. **基于控制流的类型检查**：**refinement（精炼）**、**totality（穷尽性检查）**
> 3. **类型层面编程**：**keying-in（索引访问类型）**、**mapped types（映射类型）**、**conditional types（条件类型）**、**自定义 type guards**
> 4. **逃生舱**：**type assertions（类型断言）**、**definite assignment assertions（明确赋值断言）**
> 5. **榨取更多安全性的高级模式**：**companion object pattern**、**改进元组类型推断**、**模拟名义类型**、**安全地扩展 prototype**
>
> [!tip] 为什么需要这么强的类型系统？
> 因为 **JavaScript 太动态了**：要建模**原型、动态绑定的 `this`、函数重载、不断变化的对象**，就需要一个富类型系统 + 一整条**类型操作符的"utility belt"**（作者：会让蝙蝠侠都看呆）。

### 6.1 Relationships Between Types（p157）

#### 6.1.1 Subtypes and Supertypes（p158）

> [!note] SUBTYPE（核心定义）
> **如果有两个类型 A 和 B，且 B 是 A 的子类型，那么你可以在任何需要 A 的地方安全地使用 B**（图 6-1，p158）。

**TS 内建的子类型关系（回顾图 3-1）：**

| 关系 | 表述 |
|---|---|
| `Array` 是 `Object` 的子类型 | 任何需要 `Object` 的地方都能用 `Array` |
| `Tuple` 是 `Array` 的子类型 | 任何需要 `Array` 的地方都能用 `Tuple` |
| **一切都是 `any` 的子类型** | 任何需要 `any` 的地方都能用 `Object` |
| **`never` 是一切的子类型** | **你可以在任何地方使用 `never`** |
| `Bird extends Animal` → `Bird` 是 `Animal` 的子类型 | 任何需要 `Animal` 的地方都能用 `Bird` |

> [!info] 建议复习原书图表：第 158 页 - 图 6-1 B is a subtype of A
> 一句话概括：用一大一小两个圆表示 `B ⊆ A`；
> 核心结论是**子类型 = "在任何需要父类型的地方都能安全替换"**，即里氏替换的类型系统版本。

> [!note] SUPERTYPE（核心定义）
> **如果有两个类型 A 和 B，且 B 是 A 的超类型，那么你可以在任何需要 B 的地方安全地使用 A**（图 6-2，p159）。
> 从图 3-1 的流程图读出来：**`Array` 是 `Tuple` 的超类型**；**`Object` 是 `Array` 的超类型**；**`Any` 是一切的超类型**；**`Never` 什么都不是它的超类型**；**`Animal` 是 `Bird` 的超类型**。**这就是子类型的反面，没有更多内容。**

#### 6.1.2 Variance 型变（p160）

> [!question] 三个难题
> 1. **`Array<A>` 什么时候是 `Array<B>` 的子类型？**
> 2. **形状 A 什么时候是形状 B 的子类型？**
> 3. **函数 `(a: A) => B` 什么时候是函数 `(c: C) => D` 的子类型？**
>
> **包含其他类型的类型**（带类型参数的 `Array<A>`、带字段的形状 `{a: number}`、函数 `(a: A) => B`）的**子类型规则更难推理，答案也不那么非黑即白**。事实上——**这类复杂类型的子类型规则是各编程语言之间分歧最大的地方之一，几乎没有两门语言是一样的！**

> [!note] 本书引入的记法（**不是合法 TS**，只是为了讨论方便）
> - **`A <: B`** 表示 "**A 是 B 的子类型或与 B 相同**"。
> - **`A >: B`** 表示 "**A 是 B 的超类型或与 B 相同**"。

##### 6.1.2.1 Shape and array variance（p161）

```typescript
// An existing user that we got from the server
type ExistingUser = {
  id: number
  name: string
}

// A new user that hasn't been saved to the server yet
type NewUser = {
  name: string
}
```

```typescript
function deleteUser(user: {id?: number, name: string}) {
  delete user.id
}

let existingUser: ExistingUser = {
  id: 123456,
  name: 'Ima User'
}

deleteUser(existingUser)
```

> [!warning] 这里有个不易察觉的安全漏洞
> - `deleteUser` 接受 `{id?: number, name: string}`，被传入的是 `{id: number, name: string}`。
> - **`id` 属性的类型（`number`）是期望类型（`number \| undefined`）的子类型** → 因此**整个对象 `{id: number, name: string}` 是 `{id?: number, name: string}` 的子类型** → TS 放行。
> - **但**：**把 `ExistingUser` 传给 `deleteUser` 之后，TS 并不知道该用户的 `id` 已被删除**——如果之后读 `existingUser.id`，**TS 仍然认为它是 `number` 类型！**

> [!note] 为什么 TS 允许这种不安全？
> **因为 TS 的设计目标不是"绝对安全"**，而是在**"抓真实错误"与"易用"之间取平衡**——**不需要你先拿个编程语言理论的学位才能理解为什么某段代码报错**。
> 这个具体的不安全是**实用主义的选择**：**破坏性更新（如删除属性）在实践中相对罕见**，所以 TS **宽松地**允许你**把对象赋值给"期望其超类型"的位置**。

**反方向呢——能把对象赋值给"期望其子类型"的位置吗？**

```typescript
type LegacyUser = {
  id?: number | string
  name: string
}

let legacyUser: LegacyUser = {
  id: '793331',
  name: 'Xin Yang'
}

deleteUser(legacyUser) // Error TS2345: Argument of type 'LegacyUser' is not
                       // assignable to parameter of type '{id?: number |
                       // undefined, name: string}'. Type 'string' is not
                       // assignable to type 'number | undefined'.
```

> [!note] TS 的行为规则（p163，必背）
> **如果你期望一个形状，你可以传入"其属性类型是期望类型的 `<:`（子类型）"的类型，但**不能**传入"其属性类型是期望类型的超类型"的类型。**
> 用术语说：**TS 的形状（对象与类）在其属性类型上是协变的（covariant）**——即：**对象 A 要能赋值给对象 B，A 的每个属性都必须是 B 中对应属性的 `<:`。**

> [!note] 四种型变（variance）（必背）
>
> | 型变 | 含义 |
> |---|---|
> | **Invariance（不变）** | **你想要的正好就是 `T`** |
> | **Covariance（协变）** | 你想要 **`<:T`** |
> | **Contravariance（逆变）** | 你想要 **`>:T`** |
> | **Bivariance（双变）** | **`<:T` 或 `>:T` 都可以** |
>
> **在 TS 中，每个复杂类型在其成员上都是协变的**——**对象、类、数组、以及函数返回类型**——**只有一个例外：函数参数类型是逆变的（contravariant）。**

> [!note] NOTE（p163）：其他语言的不同取舍
> - **有些语言的对象在其属性类型上是不变的（invariant）**，因为如上所见，**协变属性类型会导致不安全行为**。
> - **有些语言对可变对象和不可变对象有不同规则**（自己推一推！）。
> - **有些语言——如 Scala、Kotlin、Flow——甚至有显式语法，让程序员为自己的数据类型指定型变。**
> - **TS 的作者选择了"易用与安全"的平衡**：让对象属性不变虽然更安全，但**会让类型系统用起来很 tedious**——因为你最终会**禁掉实践中其实安全的东西**（例如：如果 `deleteUser` 里不删 `id`，那传入一个"期望类型的超类型"的对象就完全安全）。

##### 6.1.2.2 Function variance（p164）

> [!note] 规则（必背，多读几遍）
> **函数 A 是函数 B 的子类型，当且仅当 A 的 arity（参数个数）小于或等于 B，且：**
> 1. **A 的 `this` 类型要么未指定，要么是 `>:` B 的 `this` 类型。**
> 2. **A 的每个参数都是 `>:` B 中对应的参数。**
> 3. **A 的返回类型是 `<:` B 的返回类型。**

> [!question] 为什么方向会翻转？
> **为什么不是每个组成部分（`this` 类型、参数类型、返回类型）都 `<:`（像对象、数组、联合那样）？**

**自己推导一遍（p164）：**

```typescript
class Animal {}
class Bird extends Animal {
  chirp() {}
}
class Crow extends Bird {
  caw() {}
}
// Crow <: Bird <: Animal
```

```typescript
function chirp(bird: Bird): Bird {
  bird.chirp()
  return bird
}

chirp(new Animal) // Error TS2345: Argument of type 'Animal' is not assignable
chirp(new Bird)   // to parameter of type 'Bird'.
chirp(new Crow)
```

**传子类型工作如预期**（`Crow` 是 `Bird` 的子类型，可传）。

**返回类型的协变推导：**

```typescript
function clone(f: (b: Bird) => Bird): void {
  // ...
}

function birdToBird(b: Bird): Bird {
  // ...
}
clone(birdToBird) // OK

function birdToCrow(d: Bird): Crow {
  // ...
}
clone(birdToCrow) // OK

function birdToAnimal(d: Bird): Animal {
  // ...
}
clone(birdToAnimal) // Error TS2345: Argument of type '(d: Bird) => Animal' is
                    // not assignable to parameter of type '(b: Bird) => Bird'.
                    // Type 'Animal' is not assignable to type 'Bird'.
```

> [!note] 为什么 `birdToAnimal` 报错？
> 想象 `clone` 的实现：
> ```typescript
> function clone(f: (b: Bird) => Bird): void {
>   let parent = new Bird
>   let babyBird = f(parent)
>   babyBird.chirp()
> }
> ```
> **如果传给 `clone` 的 `f` 返回一个 `Animal`，我们就没法对它调 `.chirp` 了！** 所以 **TS 必须在编译期确保传入的函数至少返回 `Bird`**。
> → **函数在返回类型上是协变的（covariant）**：**一个函数要成为另一个函数的子类型，其返回类型必须 `<:` 另一个函数的返回类型。**

**参数类型的逆变推导：**

```typescript
function animalToBird(a: Animal): Bird {
  // ...
}
clone(animalToBird) // OK

function crowToBird(c: Crow): Bird {
  // ...
}
clone(crowToBird) // Error TS2345: Argument of type '(c: Crow) => Bird' is not
                  // assignable to parameter of type '(b: Bird) => Bird'.
```

> [!note] 为什么 `crowToBird` 报错？
> 想一下用户可能怎么实现 `crowToBird`：
> ```typescript
> function crowToBird(c: Crow): Bird {
>   c.caw()
>   return new Bird
> }
> ```
> **如果 `clone` 用一个 `new Bird` 去调 `crowToBird`，就会抛异常**——因为 **`.caw` 只在 `Crow` 上定义，不是所有 `Bird` 都有**。
> → **函数在参数类型和 `this` 类型上是逆变的（contravariant）**：**一个函数要成为另一个函数的子类型，它的每个参数及 `this` 类型都必须 `>:` 另一个函数中对应的参数。**

> [!tip] 不必背诵
> 作者原话：**你不必背诵复述这些规则，只需把它们放在脑子后面**——当编辑器因为你传了个类型不正确的函数而给红波浪线时，你知道 TS 为什么给你那个错。

> [!note] TSC FLAG: strictFunctionTypes（p167，极其重要）
> **出于历史原因，TS 里函数在其参数和 `this` 类型上默认是协变的！**
> 想选择进入**更安全**的、我们刚推导出的**逆变**行为，**务必在 `tsconfig.json` 开启 `{"strictFunctionTypes": true}`**。
> **`strict` 模式包含 `strictFunctionTypes`**，所以开了 `{"strict": true}` 就够了。

#### 6.1.3 Assignability 可赋值性（p167）

> [!note] 规则（必背）
> 当 TS 要回答"**类型 A 可赋值给类型 B 吗？**"时，遵循几条简单规则：
>
> **对非枚举类型**（数组、boolean、number、对象、函数、类、类实例、string，**含字面量类型**），**A 可赋值给 B 当且仅当以下之一成立：**
> 1. **`A <: B`**
> 2. **`A` 是 `any`**
>
> - 规则 1 就是子类型的定义。
> - **规则 2 是规则 1 的例外**，是**为了与 JS 代码互操作提供的便利**。
>
> **对用 `enum` / `const enum` 创建的枚举类型**，**A 可赋值给枚举 B 当且仅当：**
> 1. **A 是枚举 B 的成员**
> 2. **B 至少有一个 number 成员，且 A 是 number**
>
> - 规则 2 是"使用枚举的便利"，但**如 "Enums" 一节所讲，规则 2 是 TS 中不安全的一大来源**——**这也是我建议"连洗澡水带孩子一起倒掉"、彻底避开枚举的原因之一。**

#### 6.1.4 Type Widening 类型拓宽（p168）

> [!note] 核心思想
> **类型拓宽是理解 TS 类型推断如何工作的关键。**
> **一般来说 TS 推断类型时会很宽松，倾向于推断出更一般的类型，而不是能推断出的最具体类型。** 这让程序员的日子更好过，也意味着**更少的时间花在平息 typechecker 的抱怨上**。

```typescript
// 可变声明 → 从字面量值拓宽到该字面量所属的基础类型
let a = 'x'               // string
let b = 3                 // number
var c = true              // boolean
const d = {x: 3}          // {x: number}

enum E {X, Y, Z}
let e = E.X               // E
```

```typescript
// 不可变声明 → 不拓宽
const a = 'x'             // 'x'
const b = 3               // 3
const c = true            // true

enum E {X, Y, Z}
const e = E.X             // E.X
```

> [!tip] 阻止拓宽的两种方式
> **①用显式类型标注：**
> ```typescript
> let a: 'x' = 'x'          // 'x'
> let b: 3 = 3              // 3
> var c: true = true        // true
> const d: {x: 3} = {x: 3}  // {x: 3}
> ```
> **②用 `let` / `var` 重新赋值一个"未被拓宽"的类型时，TS 会替你拓宽它；想保持窄，就要给原始声明加显式类型标注：**
> ```typescript
> const a = 'x'             // 'x'
> let b = a                 // string
>
> const c: 'x' = 'x'        // 'x'
> let d = c                 // 'x'
> ```

> [!warning] 初始化为 `null` / `undefined` 的变量会被拓宽为 `any`
> ```typescript
> let a = null              // any
> a = 3                     // any
> a = 'b'                   // any
> ```
> **但当一个初始化为 `null` / `undefined` 的变量离开它被声明的作用域时，TS 会给它一个确定的类型：**
> ```typescript
> function x() {
>   let a = null            // any
>   a = 3                   // any
>   a = 'b'                 // any
>   return a
> }
>
> x()                       // string
> ```

##### 6.1.4.1 The `const` type（`as const`）（p170）

> [!note] 定义
> TS 提供了一个特殊的 **`const` 类型**（用作**类型断言**，见 "Type Assertions"），让你**逐个声明地选择退出类型拓宽**：
> ```typescript
> let a = {x: 3}                // {x: number}
> let b: {x: 3}                 // {x: 3}
> let c = {x: 3} as const       // {readonly x: 3}
> ```
> **`as const` 让你的类型退出拓宽，并递归地把其成员标为 `readonly`——即使对深度嵌套的数据结构也一样：**
> ```typescript
> let d = [1, {x: 2}]           // (number | {x: number})[]
> let e = [1, {x: 2}] as const  // readonly [1, {readonly x: 2}]
> ```
> **当你想让 TS 尽可能窄地推断你的类型时，用 `as const`。**

##### 6.1.4.2 Excess property checking 多余属性检查（p170）

```typescript
type Options = {
  baseURL: string
  cacheSize?: number
  tier?: 'prod' | 'dev'
}

class API {
  constructor(private options: Options) {}
}

new API({
  baseURL: 'https://api.mysite.com',
  tier: 'prod'
})
```

```typescript
new API({
  baseURL: 'https://api.mysite.com',
  tierr: 'prod'      // Error TS2345: Argument of type '{tierr: string}'
})                   // is not assignable to parameter of type 'Options'.
                     // Object literal may only specify known properties,
                     // but 'tierr' does not exist in type 'Options'.
                     // Did you mean to write 'tier'?
```

> [!question] 悖论：对象类型在其成员上是协变的，TS 怎么能抓到这个错？
> - 期望的类型：`{baseURL: string, cacheSize?: number, tier?: 'prod' | 'dev'}`
> - 传入的类型：`{baseURL: string, tierr: string}`
> - **传入的类型是期望类型的子类型，但 TS 不知怎么就知道要报错。**

> [!note] 答案：**excess property checking（多余属性检查）**
> **当你试图把一个 fresh object literal type T 赋值给另一个类型 U，且 T 含有 U 中不存在的属性时，TS 报错。**
> **fresh object literal type（新鲜对象字面量类型）** = **TS 从对象字面量推断出的类型**。**如果该对象字面量使用了类型断言（见 "Type Assertions"）或被赋给了一个变量，那么 fresh object literal type 就被拓宽为普通对象类型，其"新鲜性"消失。**

```typescript
new API({
  baseURL: 'https://api.mysite.com',
  tier: 'prod'
})                                // OK

new API({
  baseURL: 'https://api.mysite.com',
  badTier: 'prod'    // Error TS2345: ... 'badTier' ...
})

new API({
  baseURL: 'https://api.mysite.com',
  badTier: 'prod'
} as Options)                     // 无错：断言后不 fresh

let badOptions = {
  baseURL: 'https://api.mysite.com',
  badTier: 'prod'
}
new API(badOptions)               // 无错：赋给变量后不 fresh

let options: Options = {
  baseURL: 'https://api.mysite.com',
  badTier: 'prod'    // Error TS2322: Type '{baseURL: string; badTier: string}'
}                    // is not assignable to type 'Options'.
new API(options)
```

> [!note] 五种情形逐个解释
> 1. **正常**：用 `baseURL` 加两个可选属性之一的 `tier` 实例化 `API` → 成功。
> 2. **拼错成 `badTier`**：传给 `new API` 的 options 对象**是 fresh 的**（类型是被推断的、没赋给变量、也没做类型断言），所以 **TS 对它跑多余属性检查**，暴露出多余的 `badTier`。
> 3. **断言成 `Options`**：**TS 不再认为它 fresh，退出多余属性检查 → 无错。**
> 4. **赋给变量 `badOptions`**：**TS 不再认为它 fresh，退出多余属性检查 → 无错。**
> 5. **显式把 `options` 标为 `Options`**：赋给 `options` 的那个对象**是 fresh 的**，所以 **TS 做多余属性检查，抓到 bug**。注意：**此处的多余属性检查发生在"把对象赋给变量 `options`"时，而不是"把 `options` 传给 `new API`"时。**

> [!tip] 不必背诵
> 作者原话：**别担心，你不需要背这些规则。它们是 TS 的内部启发式，目的是以实用的方式尽可能多地抓 bug，同时不成为你（程序员）的负担。**

### 6.2 Refinement 精炼（p174）

> [!note] 定义
> **TS 执行基于流（flow-based）的类型推断**——一种**符号执行**：typechecker 利用控制流语句 **`if`、`?`、`\|\|`、`switch`**，以及类型查询 **`typeof`、`instanceof`、`in`**，**一边走一边精炼类型**，就像程序员读代码时那样。
> **对 typechecker 来说这是个极其方便的特性，但同样地，支持它的语言少之又少。**

```typescript
// We use a union of string literals to describe
// the possible values a CSS unit can have
type Unit = 'cm' | 'px' | '%'

// Enumerate the units
let units: Unit[] = ['cm', 'px', '%']

// Check each unit, and return null if there is no match
function parseUnit(value: string): Unit | null {
  for (let i = 0; i < units.length; i++) {
    if (value.endsWith(units[i])) {
      return units[i]
    }
  }
  return null
}
```

```typescript
type Width = {
  unit: Unit,
  value: number
}

function parseWidth(width: number | string | null | undefined): Width | null {
  // If width is null or undefined, return early
  if (width == null) {

    return null
  }

  // If width is a number, default to pixels
  if (typeof width === 'number') {

    return {unit: 'px', value: width}
  }

  // Try to parse a unit from width
  let unit = parseUnit(width)
  if (unit) {

    return {unit, value: parseFloat(width)}
  }

  // Otherwise, return null
  return null

}
```

**四次精炼的逐条拆解（p175）：**

1. **`if (width == null)`**：TS 足够聪明，**知道用松散相等 `==` 对 `null` 做检查，在 JS 里对 `null` 和 `undefined` 都会返回 true**。它还知道：**如果这个检查通过我们就会 return；如果没 return，说明检查没通过**，于是从那时起 **`width` 的类型是 `number \| string`**（不可能是 `null` 或 `undefined`）。→ **类型从 `number \| string \| null \| undefined` 精炼为 `number \| string`。**
2. **`typeof width === 'number'`**：`typeof` 在运行时查询值的类型；**TS 在编译期也利用 `typeof`**——**在检查通过的 `if` 分支里，TS 知道 `width` 是 `number`；否则（因为那个分支 return 了）`width` 必定是 `string`**——它是唯一剩下的类型。
3. **`if (unit)`**：`parseUnit` 可能返回 `null`，所以我们测试其结果是否 truthy。**TS 知道：如果 `unit` 是 truthy，那么在 `if` 分支里它必为 `Unit` 类型；否则 `unit` 必为 falsy，即必为 `null` 类型**（从 `Unit \| null` 精炼而来）。
4. **最后 `return null`**：**只可能发生在用户传了 string 作为 `width`，但该 string 含有我们不支持的单位**时。

> [!note] 作者的评价
> **我把 TS 在这里执行的每次类型精炼"它在想什么"都拼写出来了，但我希望对你（读这段代码的程序员）来说这已经是直觉且显然的。**
> **TS 做了一件出色的工作：把你读写代码时脑子里在想的东西，结晶成 typechecking 与推断规则。**

### 6.3 Discriminated union types 可辨识联合（p176）

```typescript
type UserTextEvent = {value: string}
type UserMouseEvent = {value: [number, number]}

type UserEvent = UserTextEvent | UserMouseEvent

function handle(event: UserEvent) {
  if (typeof event.value === 'string') {
    event.value  // string
    // ...
    return
  }
  event.value    // [number, number]
}
```

> [!note] 简单版能工作
> **在 `if` 块内，TS 知道 `event.value` 必为 `string`（因为 `typeof` 检查）；这意味着在 `if` 块之后 `event.value` 必为 `[number, number]` 元组（因为 `if` 块里有 `return`）。**

**复杂一点就失效了：**

```typescript
type UserTextEvent = {value: string, target: HTMLInputElement}
type UserMouseEvent = {value: [number, number], target: HTMLElement}

type UserEvent = UserTextEvent | UserMouseEvent

function handle(event: UserEvent) {
  if (typeof event.value === 'string') {
    event.value  // string
    event.target // HTMLInputElement | HTMLElement (!!!)
    // ...
    return
  }
  event.value    // [number, number]
  event.target   // HTMLInputElement | HTMLElement (!!!)
}
```

> [!warning] 为什么 `event.target` 的精炼失效了？
> **当 `handle` 接受一个 `UserEvent` 类型的参数时，那并不意味着我们必须传一个 `UserTextEvent` 或 `UserMouseEvent`——事实上我们可以传一个类型为 `UserMouseEvent \| UserTextEvent` 的实参。**
> **由于联合的成员可能重叠，TS 需要一个更可靠的方式来知道我们处在联合类型的哪一种情形。**

> [!note] 解法：用字面量类型给联合的每个情形**打标签（tag）**
> **一个好的 tag 应该满足：**
> 1. **在联合类型的每个情形里处于相同的位置**——如果是对象类型的联合，就是**同一个对象字段**；如果是元组类型的联合，就是**同一个下标**。**实践中 tagged union 通常用对象类型。**
> 2. **被定型为字面量类型**（字符串字面量、数字、boolean 等）。**可以混用不同类型的字面量，但良好实践是坚持单一类型——通常是字符串字面量类型。**
> 3. **不带泛型**。**tag 不应该接受任何泛型类型参数。**
> 4. **互斥**（即在联合类型内唯一）。

```typescript
type UserTextEvent = {type: 'TextEvent', value: string, target:
HTMLInputElement}
type UserMouseEvent = {type: 'MouseEvent', value: [number, number],
                       target: HTMLElement}

type UserEvent = UserTextEvent | UserMouseEvent

function handle(event: UserEvent) {
  if (event.type === 'TextEvent') {
    event.value  // string
    event.target // HTMLInputElement
    // ...
    return
  }
  event.value    // [number, number]
  event.target   // HTMLElement
}
```

> [!note] 机制
> **现在当我们基于被标记字段（`event.type`）的值来精炼 `event` 时，TS 知道在 `if` 分支里 `event` 必为 `UserTextEvent`，在 `if` 分支之后必为 `UserMouseEvent`。因为 tag 在每个联合类型里唯一，TS 知道两者互斥。**
>
> **何时用：写一个必须处理联合类型不同情形的函数时。** 例如处理 **Flux actions、Redux reducers、React 的 `useReducer`** 时，它们**非常宝贵**。

### 6.4 Totality 穷尽性检查（p179）

> [!note] 定义（引子：作者的冷笑话）
> > A programmer puts two glasses on her bedside table before going to sleep: a full one, in case she gets thirsty, and an empty one, in case she doesn't. ——Anonymous
>
> **Totality，也叫 exhaustiveness checking（穷尽性检查）**，是**让 typechecker 确保你覆盖了所有情形**的能力。它来自 **Haskell、OCaml** 等围绕**模式匹配**构建的语言。

```typescript
type Weekday = 'Mon' | 'Tue'| 'Wed' | 'Thu' | 'Fri'
type Day = Weekday | 'Sat' | 'Sun'

function getNextDay(w: Weekday): Day {
  switch (w) {
    case 'Mon': return 'Tue'
  }
}

// Error TS2366: Function lacks ending return statement and
// return type does not include 'undefined'.
```

> [!note] TSC FLAG: noImplicitReturns（p180）
> **想让 TS 检查你所有函数的代码路径都返回了值**（漏了就抛上面那个警告），在 `tsconfig.json` 开启 **`noImplicitReturns`**。
> **开不开取决于你**：有人喜欢"显式 return 更少"的代码风格；有人则**为了更好的类型安全、更多被 typechecker 抓到的 bug**，接受多几个 return。

> [!note] 这个错误信息的两种修法
> 1. **补上遗漏的 case**，或在末尾加一个**兜底 return**（比如返回 `'Sat'`，那敢情好）；
> 2. **把 `getNextDay` 的返回类型改成 `Day \| undefined`**。
> **给每个 `Day` 加上 case 之后，错误就消失了。**

> [!note] 与控制结构无关
> **不管你用哪种控制结构——`switch`、`if`、`throw` 等等——TS 都会盯着你，确保每个 case 都被覆盖。**

```typescript
function isBig(n: number) {
  if (n >= 100) {
    return true
  }
}
// Error TS7030: Not all code paths return a value.
```

**另一种场景：对象查表漏了键**

```typescript
let nextDay = {
  Mon: 'Tue'
}

nextDay.Mon // 'Tue'
```

> [!warning] 问题
> **虽然下次你访问 `nextDay.Tue` 时 TS 会给你报错，但你本可以在声明 `nextDay` 时就更主动一些。**
> **有两种做法，分别在 "The Record Type" 和 "Mapped Types" 里讲**——在那之前，先绕个小弯，看看**对象类型的类型操作符**。

### 6.5 Advanced Object Types（p181）

#### 6.5.1 The keying-in operator 索引访问类型（p181）

```typescript
type APIResponse = {
  user: {
    userId: string
    friendList: {
      count: number
      friends: {
        firstName: string
        lastName: string
      }[]
    }
  }
}
```

```typescript
function getAPIResponse(): Promise<APIResponse> {
  // ...
}

function renderFriendList(friendList: unknown) {
  // ...
}

let response = await getAPIResponse()
renderFriendList(response.user.friendList)
```

> [!note] 两种做法
> **①把 `FriendList` 抽出来，再用它重新实现顶层 `APIResponse`：**
> ```typescript
> type FriendList = {
>   count: number
>   friends: {
>     firstName: string
>     lastName: string
>   }[]
> }
>
> type APIResponse = {
>   user: {
>     userId: string
>     friendList: FriendList
>   }
> }
>
> function renderFriendList(friendList: FriendList) {
>   // ...
> }
> ```
> **代价：你得为每个顶层类型想名字，而你不总想这么做**（例如你用构建工具**从 GraphQL schema 自动生成 TS 类型**时）。
>
> **②key in（索引进入）你的类型：**
> ```typescript
> type FriendList = APIResponse['user']['friendList']
>
> function renderFriendList(friendList: FriendList) {
>   // ...
> }
> ```

> [!note] keying-in 的规则（p183）
> - **可以 key in 到任何形状**（对象、类构造函数、或类实例），**以及任何数组**。
> - 取单个 friend 的类型：
>   ```typescript
>   type Friend = FriendList['friends'][number]
>   ```
> - **`number` 是 key in 到数组类型的方式**；**对元组，用 `0`、`1` 或其他数字字面量类型**表示你想 key in 的下标。
> - **语法故意做得和普通 JS 对象里查字段一样**——就像你可以在对象里查值，你也可以在形状里查类型。
> - **必须用方括号记号，不能用点记号。**

#### 6.5.2 The `keyof` operator（p184）

> [!note] 定义
> **用 `keyof` 把一个对象的所有 key 取成字符串字面量类型的联合。**

```typescript
type ResponseKeys = keyof APIResponse // 'user'
type UserKeys = keyof APIResponse['user'] // 'userId' | 'friendList'
type FriendListKeys =
  keyof APIResponse['user']['friendList'] // 'count' | 'friends'
```

**组合 keying-in 与 `keyof`，实现类型安全的 getter：**

```typescript
function get<
  O extends object,
  K extends keyof O
>(
  o: O,
  k: K
): O[K] {
  return o[k]
}
```

> [!note] 逐步解释
> - `get` 接受一个对象 `o` 和一个 key `k`。
> - **`keyof O` 是字符串字面量类型的联合**，代表 **`o` 的所有 key**。
> - **泛型类型 `K` extends——并且是——那个联合的子类型**。例如：若 `o` 的类型是 `{a: number, b: string, c: boolean}`，那么 **`keyof o` 就是 `'a' \| 'b' \| 'c'`**，而 **`K`（extends `keyof o`）可以是 `'a'`、`'b'`、`'a' \| 'c'`，或 `keyof o` 的任何其他子类型**。
> - **`O[K]` 是你在 `O` 里查 `K` 得到的类型**。继续上面的例子：**若 `K` 是 `'a'`，我们编译期就知道 `get` 返回 `number`；若 `K` 是 `'b' \| 'c'`，则 `get` 返回 `string \| boolean`。**

```typescript
type ActivityLog = {
  lastEvent: Date
  events: {
    id: string
    timestamp: Date
    type: 'Read' | 'Write'
  }[]
}

let activityLog: ActivityLog = // ...
let lastEvent = get(activityLog, 'lastEvent') // Date
```

**重载 `get` 以支持最多三层 key（p185）：**

```typescript
type Get = {
  <
    O extends object,
    K1 extends keyof O
  >(o: O, k1: K1): O[K1]

  <
    O extends object,
    K1 extends keyof O,
    K2 extends keyof O[K1]
  >(o: O, k1: K1, k2: K2): O[K1][K2]

  <
    O extends object,
    K1 extends keyof O,
    K2 extends keyof O[K1],
    K3 extends keyof O[K1][K2]
  >(o: O, k1: K1, k2: K2, k3: K3): O[K1][K2][K3]
}

let get: Get = (object: any, ...keys: string[]) => {
  let result = object
  keys.forEach(k => result = result[k])
  return result
}

get(activityLog, 'events', 0, 'type') // 'Read' | 'Write'

get(activityLog, 'bad') // Error TS2345: Argument of type '"bad"'
                        // is not assignable to parameter of type
                        // '"lastEvent" | "events"'.
```

> [!note] 拆解
> - 为 `get` 声明了一个**重载函数签名**，三种 case 分别对应**用一个 key、两个 key、三个 key** 调用 `get`。
> - 单 key case 与上例相同：`O` 是 `object` 的子类型，`K1` 是该对象 key 的子类型，返回类型是**用 `K1` key in 到 `O` 得到的那个具体类型**。
> - 双 key case 类似，但**多声明一个泛型 `K2`**，用来建模"用 `K1` key in 到 `O` 之后得到的嵌套对象上可能的 key"。
> - 三 key case 在此基础上再 key in 一次。
> - **真实世界的库你可能要处理更多层。**
>
> 作者金句：**"酷吧？如果你有空，把这个例子拿给你的 Java 朋友们看，并且一边给他们讲解一边得意地炫耀。"**

> [!note] TSC FLAG: keyofStringsOnly（p186）
> **在 JS 里对象和数组可以同时有 string key 和 symbol key**；而按惯例**数组通常用 number key**（**运行时会被强制转换为 string**）。
> 因此 **`keyof` 默认返回 `number \| string \| symbol` 类型的值**（不过**如果你在更具体的形状上调用它，TS 能推断出该联合的更具体子类型**）。
> **这个行为是正确的，但会让使用 `keyof` 变得啰嗦**——你可能得**向 TS 证明你正在操作的那个 key 是 string，而不是 number 或 symbol**。
> 想选择进入 **TS 的历史行为（key 必须是 string）**，开启 **`keyofStringsOnly`**。

#### 6.5.3 The Record Type（p187）

> [!note] 定义
> **TS 内建的 `Record` 类型是一种"把对象描述成从某物到某物的映射"的方式。**
> 回顾 "Totality" 里的 `Weekday` 例子：**有两种方式可以强制一个对象定义了特定一组 key。Record 类型是第一种。**

```typescript
type Weekday = 'Mon' | 'Tue'| 'Wed' | 'Thu' | 'Fri'
type Day = Weekday | 'Sat' | 'Sun'

let nextDay: Record<Weekday, Day> = {
  Mon: 'Tue'
}

// Error TS2739: Type '{Mon: "Tue"}' is missing the following properties
// from type 'Record<Weekday, Day>': Tue, Wed, Thu, Fri.
```

> [!note] `Record` 相比普通索引签名多一份自由
>
> | 方式 | 能约束值的类型 | 能约束 key 的类型 |
> |---|---|---|
> | **普通索引签名** | ✅ | ❌ key 只能是普通的 `string` / `number` / `symbol` |
> | **`Record`** | ✅ | ✅ **key 可以约束为 `string` 和 `number` 的子类型** |

#### 6.5.4 Mapped Types 映射类型（p187）

> [!note] 定义与动机
> **TS 给我们第二种、更强大的方式来声明一个更安全的 `nextDay` 类型：mapped types（映射类型）。** 用它表达"`nextDay` 是一个对象，每个 `Weekday` 都有一个 key，值为 `Day`"：

```typescript
let nextDay: {[K in Weekday]: Day} = {
  Mon: 'Tue'
}

// Error TS2739: Type '{Mon: "Tue"}' is missing the following properties
// from type '{Mon: Weekday; Tue: Weekday; Wed: Weekday; Thu: Weekday;
// Fri: Weekday}': Tue, Wed, Thu, Fri.
```

> [!note] 定位
> **映射类型是 TypeScript 独有的语言特性。** 和字面量类型一样，它们是"**正好适合'静态化 JavaScript'这个挑战**"的实用特性。
> **每个对象最多只能有一个映射类型**（和索引签名一样）：
> ```typescript
> type MyMappedType = {
>   [Key in UnionType]: ValueType
> }
> ```
> 顾名思义，它是**遍历（map over）一个对象的 key 和 value 类型**的方式。
> **事实上，TS 就是用映射类型来实现我们前面用到的内建 `Record` 类型的：**
> ```typescript
> type Record<K extends keyof any, T> = {
>   [P in K]: T
> }
> ```

> [!note] 映射类型比 `Record` 强在哪
> **除了能给对象的 key 和 value 指定类型，把它与 keyed-in 类型结合时，还能对"哪个 value 类型对应哪个 key 名"施加约束。**

```typescript
type Account = {
  id: number
  isEmployee: boolean
  notes: string[]
}

// Make all fields optional
type OptionalAccount = {
  [K in keyof Account]?: Account[K]

}

// Make all fields nullable
type NullableAccount = {
  [K in keyof Account]: Account[K] | null

}

// Make all fields read-only
type ReadonlyAccount = {
  readonly [K in keyof Account]: Account[K]

}

// Make all fields writable again (equivalent to Account)
type Account2 = {
  -readonly [K in keyof ReadonlyAccount]: Account[K]

}

// Make all fields required again (equivalent to Account)
type Account3 = {
  [K in keyof OptionalAccount]-?: Account[K]

}
```

**五种用法逐条解释（p189）：**

| # | 类型 | 做法 |
|---|---|---|
| 1 | `OptionalAccount` | 遍历 `Account`，**把每个字段标为可选** |
| 2 | `NullableAccount` | 遍历 `Account`，**给每个字段加上 `null` 作为可能的值** |
| 3 | `ReadonlyAccount` | 遍历 `Account`，**让每个字段只读**（可读不可写） |
| 4 | `Account2` | 用 **minus（`–`）操作符**遍历 `ReadonlyAccount` 并**移除 `readonly` 修饰符** → 等价于 `Account` |
| 5 | `Account3` | 用 **minus（`–`）操作符**遍历 `OptionalAccount` 并**移除可选（`?`）操作符** → 等价于 `Account` |

> [!note] minus 与 plus 操作符（NOTE，p190）
> **minus（`–`）有一个对应的 plus（`+`）类型操作符。你大概永远不会直接用 `+`，因为它是隐含的**：在映射类型里，**`readonly` 等价于 `+readonly`，`?` 等价于 `+?`**。**`+` 只是为了完整性而存在。**
> **minus 是只在映射类型里可用的特殊类型操作符**，用来**撤销 `?` 和 `readonly`**。

> [!note] 内建映射类型（p190，必背）
>
> | 内建类型 | 作用 |
> |---|---|
> | **`Record<Keys, Values>`** | 一个 key 类型为 `Keys`、value 类型为 `Values` 的对象 |
> | **`Partial<Object>`** | 把 `Object` 里**每个字段标为可选** |
> | **`Required<Object>`** | 把 `Object` 里**每个字段标为必填** |
> | **`Readonly<Object>`** | 把 `Object` 里**每个字段标为只读** |
> | **`Pick<Object, Keys>`** | 返回 `Object` 的一个子类型，**只含给定的 `Keys`** |

### 6.6 Companion Object Pattern 伴生对象模式（p190）

> [!note] 起源与定义
> **伴生对象模式来自 Scala**，用于**把共享同一个名字的对象和类配对**。TS 里有个类似的、同样有用的模式（本书也叫它 companion object pattern），**用来把一个类型和一个对象配对**。

```typescript
type Currency = {
  unit: 'EUR' | 'GBP' | 'JPY' | 'USD'
  value: number
}

let Currency = {
  DEFAULT: 'USD',
  from(value: number, unit = Currency.DEFAULT): Currency {
    return {unit, value}
  }
}
```

> [!note] 机制
> **记住：在 TS 里类型和值活在不同的命名空间里**（详见 "Declaration Merging"）。这意味着**在同一作用域里，你可以让同一个名字（本例是 `Currency`）同时绑定到一个类型和一个值**。
> **伴生对象模式就是利用这种分开的命名空间，把一个名字声明两次：先作为类型，再作为值。**

```typescript
import {Currency} from './Currency'

let amountDue: Currency = {

  unit: 'JPY',
  value: 83733.10
}

let otherAmountDue = Currency.from(330, 'EUR')
```

> [!tip] 三个好处
> 1. **让你把语义上属于同一个名字（如 `Currency`）的类型信息和值信息归拢到一起。**
> 2. **让消费者一次 import 两者**（上例第一行）。
> 3. 用法里 `amountDue: Currency` 是**把 `Currency` 当类型用**；`Currency.from(...)` 是**把 `Currency` 当值用**。
>
> **何时用：当一个类型和一个对象在语义上相关、且该对象提供操作该类型的工具方法时。**

### 6.7 Advanced Function Types（p192）

#### 6.7.1 Improving Type Inference for Tuples 改进元组的类型推断（p192）

> [!note] 问题
> **当你在 TS 里声明一个元组时，TS 对推断该元组的类型很宽松——它会基于你给的东西推断出尽可能一般的类型，忽略元组的长度以及哪个位置放哪种类型：**
> ```typescript
> let a = [1, true] // (number | boolean)[]
> ```

**三种让它变成"真正的元组"的方式：**

| 方式 | 问题 |
|---|---|
| ①用类型断言把它 cast 成元组类型 | 见 "Type Assertions"——**不安全** |
| ②用 `as const` 断言（见 "The const type"） | **推断得尽可能窄**，但**会把它标为只读** |
| ③**利用 TS 为 rest 参数推断类型的方式** | ✅ **推荐** |

```typescript
function tuple<
  T extends unknown[]
>(
  ...ts: T
): T {
  return ts
}

let a = tuple(1, true) // [number, boolean]
```

> [!note] 五步拆解（p193）
> 1. 声明一个 `tuple` 函数，用它来构造元组类型（**而不是用内建的 `[]` 语法**）。
> 2. **声明单个类型参数 `T`，它是 `unknown[]` 的子类型**（即 T 是任意类型的数组）。
> 3. `tuple` 接受可变数量的参数 `ts`。**因为 `T` 描述的是一个 rest 参数，TS 会为它推断出元组类型。**
> 4. `tuple` 返回一个与它推断出的 `ts` 相同的元组类型的值。
> 5. **我们的函数返回的就是我们传给它的同一个实参——魔法全在类型里。**
>
> **当你的代码大量使用元组类型时，用这个技巧来避免类型断言。**

#### 6.7.2 User-Defined Type Guards 用户自定义类型守卫（p193）

```typescript
function isString(a: unknown): boolean {
  return typeof a === 'string'
}

isString('a') // evaluates to true
isString([7]) // evaluates to false
```

```typescript
function parseInput(input: string | number) {
  let formattedInput: string
  if (isString(input)) {
    formattedInput = input.toUpperCase() // Error TS2339: Property 'toUpperCase'
  }                                      // does not exist on type 'number'.
}
```

> [!warning] 为什么 `typeof` 在普通精炼里能用，在这里就不行了？
> **类型精炼的关键限制：它只强大到能精炼"你所在的那个作用域"里的变量类型。一旦你离开那个作用域，精炼不会带到你进入的任何新作用域。**
> 在 `isString` 的实现里，我们用 `typeof` 把 `input` 参数的类型精炼成了 `string`——**但因为类型精炼不会跨作用域延续，它就丢失了**——**TS 只知道 `isString` 返回了一个 `boolean`。**

> [!note] 解法：user-defined type guard（用户自定义类型守卫）
> ```typescript
> function isString(a: unknown): a is string {
>   return typeof a === 'string'
> }
> ```
> **类型守卫是 TS 的内建特性**，**正是它让你能用 `typeof` 和 `instanceof` 精炼类型**。但有时你需要**自己声明类型守卫的能力**——**这就是 `is` 操作符的用途**。
> **当你有一个"精炼其参数类型并返回 boolean"的函数时，可以用用户自定义类型守卫，确保每次使用该函数时这个精炼都会被"流动"下去。**

```typescript
type LegacyDialog = // ...
type Dialog = // ...

function isLegacyDialog(
  dialog: LegacyDialog | Dialog
): dialog is LegacyDialog {
  // ...
}
```

> [!note] 限制与价值
> **用户自定义类型守卫限于单个参数，但不限于简单类型。**
> **你不会经常用它们，但用到时，它们对写出干净、可复用的代码极好。没有它们，你就只能把 `typeof` 和 `instanceof` 类型守卫全部内联，而不能构建 `isLegacyDialog`、`isString` 这样的函数，以封装更好、可读性更高的方式做同样的检查。**

### 6.8 Conditional Types 条件类型（p195）

> [!note] 定义（作者：**"条件类型可能是整个 TypeScript 里最独一无二的特性"**）
> 高层说，条件类型让你说：**"声明一个依赖类型 U 和 V 的类型 T；若 `U <: V`，则把 T 赋成 A，否则赋成 B。"**

```typescript
type IsString<T> = T extends string

  ? true

  : false


type A = IsString<string> // true
type B = IsString<number> // false
```

**逐行拆解：**

1. 声明一个新的条件类型 `IsString`，接受泛型类型 `T`。
2. 条件部分是 **`T extends string`**，即"**T 是 `string` 的子类型吗？**"
3. 若 T 是 `string` 的子类型，解析为类型 **`true`**。
4. 否则解析为类型 **`false`**。

> [!note] 语法直觉
> **注意这个语法看起来就和普通值层面的三元表达式一样，只不过在类型层面。而且和普通三元一样，也可以嵌套。**
> **条件类型不限于类型别名**——你几乎可以在**任何能用类型的地方**使用它们：**类型别名、接口、类、参数类型、以及函数和方法的泛型默认值。**

#### 6.8.1 Distributive Conditionals 分配式条件类型（p196）

> [!note] 为什么条件类型能做到别的做不到的事？
> 因为**它们遵循分配律（distributive law）**。即：**如果你有一个条件类型，那么表 6-1 里右边的表达式等价于左边的。**

> [!note] 表 6-1（p196）：分配条件类型
>
> | This… | Is equivalent to |
> |---|---|
> | `string extends T ? A : B` | `string extends T ? A : B` |
> | `(string \| number) extends T ? A : B` | `(string extends T ? A : B) \| (number extends T ? A : B)` |
> | `(string \| number \| boolean) extends T ? A : B` | `(string extends T ? A : B) \| (number extends T ? A : B) \| (boolean extends T ? A : B)` |

**具体例子：把 T 提升成 `T[]`**

```typescript
type ToArray<T> = T[]
type A = ToArray<number>          // number[]
type B = ToArray<number | string> // (number | string)[]
```

```typescript
type ToArray2<T> = T extends unknown ? T[] : T[]
type A = ToArray2<number> // number[]
type B = ToArray2<number | string> // number[] | string[]
```

> [!warning] 注意上面这个"无意义"的条件
> **这个条件实际上什么都没做**（两个分支都解析成同样的 `T[]`）——**它在这里只是为了告诉 TS 把 T 分配到元组类型上。**
> **当你使用条件类型时，TS 会把联合类型分配到条件的各个分支上**——**就像把这个条件类型映射（呃，分配）到联合里的每个元素上**。

**实战：实现 `Without<T, U>`（计算"在 T 中但不在 U 中"的类型）**

```typescript
type Without<T, U> = T extends U ? never : T

type A = Without<
  boolean | number | string,
  boolean
> // number | string
```

**TS 计算这个类型的五步（p197–198）：**

1. **从输入开始**：`type A = Without<boolean | number | string, boolean>`
2. **把条件分配到联合上**：
   ```typescript
   type A = Without<boolean, boolean>
          | Without<number, boolean>
          | Without<string, boolean>
   ```
3. **代入 `Without` 的定义并应用 T 和 U**：
   ```typescript
   type A = (boolean extends boolean ? never : boolean)
          | (number extends boolean ? never : number)
          | (string extends boolean ? never : string)
   ```
4. **求值条件**：
   ```typescript
   type A = never
          | number
          | string
   ```
5. **化简**：`type A = number | string`

> [!note] 关键结论
> **如果不是条件类型的分配性质，我们最终会得到 `never`**（不信可以自己推一遍）。

#### 6.8.2 The `infer` Keyword（p198）

> [!note] 定义
> **条件类型的最后一个特性：能够把泛型类型声明为条件的一部分。**
> 复习一下：到目前为止我们只见过**一种**声明泛型类型参数的方式——**用尖括号（`<T>`）**。
> **条件类型有自己内联声明泛型类型的语法：`infer` 关键字。**

```typescript
type ElementType<T> = T extends unknown[] ? T[number] : T
type A = ElementType<number[]> // number
```

```typescript
type ElementType2<T> = T extends (infer U)[] ? U : T
type B = ElementType2<number[]> // number
```

> [!note] 为什么必须内联声明 `U`？
> **注意 `infer` 子句声明了一个新的类型变量 `U`——TS 会基于你传给 `ElementType2` 的 `T`，从上下文推断 `U` 的类型。**
> **如果把它像 `T` 一样提前声明会怎样？**
> ```typescript
> type ElementUgly<T, U> = T extends U[] ? U : T
> type C = ElementUgly<number[]> // Error TS2314: Generic type 'ElementUgly'
>                                // requires 2 type argument(s).
> ```
> **糟糕。因为 `ElementUgly` 定义了两个泛型 `T` 和 `U`，实例化时必须两个都传。但如果这么做了，就违背了当初想要 `ElementUgly` 这个类型的初衷——它把"计算 U"的负担推给了调用方，而我们本想让 `ElementUgly` 自己算出这个类型。**

**更复杂的例子：取函数第二个参数的类型**

```typescript
type SecondArg<F> = F extends (a: any, b: infer B) => any ? B : never

// Get the type of Array.slice
type F = typeof Array['prototype']['slice']

type A = SecondArg<F> // number | undefined
```

> [!note] 结论
> **`[].slice` 的第二个参数是 `number \| undefined`——而且我们是在编译期就知道这一点的**（作者吐槽："try doing that in Java"）。

#### 6.8.3 Built-in Conditional Types（p200，必背）

| 内建条件类型 | 作用 | 示例 |
|---|---|---|
| **`Exclude<T, U>`** | 计算 **T 中那些不在 U 中的类型**（就像我们前面的 `Without`） | `type A = number \| string; type B = string; type C = Exclude<A, B>  // number` |
| **`Extract<T, U>`** | 计算 **T 中那些可以赋值给 U 的类型** | `type A = number \| string; type B = string; type C = Extract<A, B>  // string` |
| **`NonNullable<T>`** | 计算 **T 的一个剔除了 `null` 和 `undefined` 的版本** | `type A = {a?: number \| null}; type B = NonNullable<A['a']>  // number` |
| **`ReturnType<F>`** | 计算**函数的返回类型**（**注意：对泛型和重载函数不会如你期望地工作**） | `type F = (a: number) => string; type R = ReturnType<F>  // string` |
| **`InstanceType<C>`** | 计算**类构造函数的实例类型** | `type A = {new(): B}; type B = {b: number}; type I = InstanceType<A>  // {b: number}` |

### 6.9 Escape Hatches 逃生舱（p201）

> [!note] 为什么需要
> 有时你**没有时间把某个东西完美地定型**，只想让 TS 相信你做的事是安全的。比如：你用的第三方模块的**类型声明是错的**，你想在把修复贡献回 **DefinitelyTyped** 之前先测一下代码；或者你**从 API 拿数据、还没用 Apollo 重新生成类型声明**。

> [!warning] NOTE（p201，作者警告）
> **万一不明显的话：你应该尽可能少用下面这些 TS 特性。如果你发现自己依赖它们，你可能做错了什么。**

#### 6.9.1 Type Assertions 类型断言（p201）

> [!note] 规则
> **如果你有类型 B 且 `A <: B <: C`，那么你可以向 typechecker 断言 B 实际上是 A 或 C。**
> **值得注意：你只能断言一个类型是它自己的超类型或子类型**——例如**你不能断言一个 `number` 是 `string`**，因为**那些类型没有关联**。

```typescript
function formatInput(input: string) {
  // ...
}

function getUserInput(): string | number {
  // ...
}

let input = getUserInput()

// Assert that input is a string
formatInput(input as string)


// This is equivalent to
formatInput(<string>input)
```

> [!note] 两种语法
> - **`as` 语法**（推荐）：`input as string`
> - **尖括号语法**（legacy）：`<string>input`
> **两者功能等价。**
>
> **NOTE（p202）：类型断言优先用 `as` 语法而不是尖括号（`<>`）语法。前者无歧义，后者会与 TSX 语法冲突**（见 "TSX = JSX + TypeScript"）。**用 TSLint 的 `no-angle-bracket-type-assertion` 规则自动为你的代码库强制这一点。**

> [!warning] 绕开"类型不够相关"的方法：`as any`（作者强烈讽刺）
> **有时两个类型可能关联不够，你没法断言其中一个是另一个。绕过去的方法很简单——先断言成 `any`**（记住来自 "Assignability"：**`any` 可赋值给任何东西**），**然后花几分钟到墙角去反省你做了什么**：
> ```typescript
> function addToList(list: string[], item: string) {
>   // ...
> }
>
> addToList('this is really,' as any, 'really unsafe')
> ```
> **显然，类型断言是不安全的，你应该尽可能避免使用它们。**

#### 6.9.2 Nonnull Assertions 非空断言（p203）

> [!note] 用途
> **对于可空类型的特殊情况——即 `T \| null` 或 `T \| null \| undefined`——TS 有特殊语法来断言该类型的值是 `T`，而不是 `null` 或 `undefined`。**

```typescript
type Dialog = {
  id?: string
}

function closeDialog(dialog: Dialog) {
  if (!dialog.id) {

    return
  }
  setTimeout(() =>

    removeFromDOM(
      dialog,
      document.getElementById(dialog.id) // Error TS2345: Argument of type
                                         // 'string | undefined' is not assignable
                                         // to parameter of type 'string'.
    )
  )
}

function removeFromDOM(dialog: Dialog, element: Element) {
  element.parentNode.removeChild(element) // Error TS2531: Object is possibly
                                          // 'null'.
  delete dialog.id
}
```

**两个报错的成因（p204）：**

- 因为**我们在箭头函数里，处于一个新的作用域**，**TS 不知道是否有代码在这之间改动了 `dialog`，所以它废止了我们在 `if` 里做的精炼**。
- 而且，虽然**我们知道**如果 `dialog.id` 已定义，那么具有该 ID 的元素一定存在于 DOM 中（因为我们的框架就是这么设计的），**但 TS 只知道调用 `document.getElementById` 返回 `HTMLElement \| null`**。我们知道它永远是非可空的 `HTMLElement`，**但 TS 不知道——它只知道我们给它的类型。**
- 类似地，**我们知道 dialog 一定在 DOM 里、一定有父 DOM 节点，但 TS 只知道 `element.parentNode` 的类型是 `Node \| null`。**

**解法 A：撒一堆 `!`**

```typescript
type Dialog = {
  id?: string
}

function closeDialog(dialog: Dialog) {
  if (!dialog.id) {
    return
  }
  setTimeout(() =>
    removeFromDOM(
      dialog,
      document.getElementById(dialog.id)!

    )
  )
}

function removeFromDOM(dialog: Dialog, element: Element) {
  element.parentNode!.removeChild(element)
  delete dialog.id
}
```

> [!note] 语义
> **当非空断言（`!`）跟在一个可能为 `null` 或 `undefined` 的类型后面时，TS 会假定该类型已定义：**
> **`T \| null \| undefined` 变成 `T`；`number \| string \| null` 变成 `number \| string`，等等。**

**解法 B（更好）：把 `Dialog` 拆成两个类型的联合**

```typescript
type VisibleDialog = {id: string}
type DestroyedDialog = {}
type Dialog = VisibleDialog | DestroyedDialog
```

```typescript
function closeDialog(dialog: Dialog) {
  if (!('id' in dialog)) {
    return
  }
  setTimeout(() =>
    removeFromDOM(
      dialog,
      document.getElementById(dialog.id)!
    )
  )
}

function removeFromDOM(dialog: VisibleDialog, element: Element) {
  element.parentNode!.removeChild(element)
  delete dialog.id
}
```

> [!note] 为什么这样更好（p206）
> **在我们检查了 `dialog` 有一个已定义的 `id` 属性（意味着它是 `VisibleDialog`）之后，即使在箭头函数里，TS 也知道对 `dialog` 的引用没有变化**——**箭头函数里的 `dialog` 就是函数外的那个 `dialog`，所以精炼得以延续，而不是像上个例子那样被废止。**
>
> [!warning] 信号
> **当你发现自己大量使用非空断言时，这通常是个信号：你应该重构你的代码了。**

#### 6.9.3 Definite Assignment Assertions 明确赋值断言（p206）

```typescript
let userId: string

userId.toUpperCase() // Error TS2454: Variable 'userId' is used
                     // before being assigned.
```

> [!note] 背景
> **definite assignment check** 是 TS 用来**确保"你用到某变量时，该变量已被赋值"**的方式。上面 TS 显然帮了大忙——**这个错误如果 TS 没发现，就会是运行时错误！**

**但如果代码长这样？**

```typescript
let userId: string
fetchUser()

userId.toUpperCase() // Error TS2454: Variable 'userId' is used
                     // before being assigned.

function fetchUser() {
  userId = globalCache.get('userId')
}
```

> [!note] 场景
> **我们恰好拥有世界上最好的缓存，查询它 100% 命中。所以调用 `fetchUser` 之后，`userId` 保证已定义。但 TS 无法静态检测到这一点，所以它仍然抛同样的错。**

```typescript
let userId!: string
fetchUser()

userId.toUpperCase() // OK

function fetchUser() {
  userId = globalCache.get('userId')
}
```

> [!warning] 信号
> **和类型断言、非空断言一样，如果你发现自己经常使用明确赋值断言，你可能做错了什么。**
> **写法：注意那个感叹号——`let userId!: string`。**

### 6.10 Simulating Nominal Types 模拟名义类型（p207）

> [!note] 引子（作者的深夜笑话）
> "如果我在凌晨三点把你摇醒、冲你喊 **IS TYPESCRIPT'S TYPE SYSTEM STRUCTURAL OR NOMINAL?!**，你会喊回来 **OF COURSE IT'S STRUCTURAL! NOW GET OUT OF MY HOUSE OR I'LL CALL THE POLICE!**"
> **撇开法律不谈，现实是：有时名义类型真的很有用。**

```typescript
type CompanyID = string
type OrderID = string
type UserID = string
type ID = CompanyID | OrderID | UserID

function queryForUser(id: UserID) {
  // ...
}
```

> [!warning] 问题
> `UserID` 类型的值可能就是一个看起来像 `"d21b1dbf"` 的简单哈希。**所以虽然你可以把它别名为 `UserID`，但它骨子里当然只是个普通 string。**
> **这是很好的文档，能帮助团队其他工程师确定该传哪种 ID；但因为 `UserID` 只是 `string` 的别名，这个做法对防止 bug 几乎没用**——工程师可能不小心传错类型的 ID，**而类型系统毫无察觉**：
> ```typescript
> let id: CompanyID = 'b4843361'
> queryForUser(id) // OK (!!!)
> ```

> [!note] 解法：**type branding（类型烙印 / 品牌化）**
> **虽然 TS 不内建支持名义类型，但我们可以用一种叫 type branding 的技术来模拟它们。**
> NOTE（p208）：**是否这么做取决于你的应用和工程团队规模（团队越大，这个技术越可能派上用场来防止错误）。**

**第一步：为每个名义类型创建一个合成的类型 brand**

```typescript
type CompanyID = string & {readonly brand: unique symbol}
type OrderID = string & {readonly brand: unique symbol}
type UserID = string & {readonly brand: unique symbol}
type ID = CompanyID | OrderID | UserID
```

> [!note] 为什么是这个"胡说八道"的类型？（p209）
> **`string` 与 `{readonly brand: unique symbol}` 的交叉，当然是胡说八道（gibberish）。我选它是因为**不可能自然地构造出那种类型**，**创建该类型值的唯一方式就是用断言**。**
> **这正是 branded types 的关键性质：它们让"不小心用错类型"变得困难。**
> **我用 `unique symbol` 作为"brand"，因为它是 TS 里两种真正名义化的类型之一（另一种是 enum）；我拿那个 brand 与 `string` 做交叉，是为了让我们能断言某个给定的 string 是某个给定的 branded type。**

**第二步：用伴生对象模式为每个 branded type 造一个构造器**

```typescript
function CompanyID(id: string) {
  return id as CompanyID
}

function OrderID(id: string) {
  return id as OrderID
}

function UserID(id: string) {
  return id as UserID
}
```

**第三步：用起来**

```typescript
function queryForUser(id: UserID) {
  // ...
}

let companyId = CompanyID('8a6076cf')
let orderId = OrderID('9994acc1')
let userId = UserID('d21b1dbf')

queryForUser(userId)    // OK
queryForUser(companyId) // Error TS2345: Argument of type 'CompanyID' is not
                        // assignable to parameter of type 'UserID'.
```

> [!note] 优点：运行时开销极小（p210）
> **每次 ID 构造只有一次函数调用**，而且**多半会被你的 JS 虚拟机内联掉**。**在运行时，每个 ID 就是一个 string——brand 纯粹是编译期构造。**
> **对大多数应用来说这个做法是杀鸡用牛刀（overkill）。但对大型应用、以及处理像"不同种类的 ID"这种容易混淆的类型时，branded types 可以是一个杀手级的安全特性。**

### 6.11 Safely Extending the Prototype 安全地扩展原型（p210）

> [!note] 背景
> 传统观点认为**扩展内建类型的原型是不安全的**。这条经验法则可以追溯到 jQuery 之前的年代——那时智慧的 JS 法师们构建像 **MooTools** 这样直接扩展和覆写内建原型方法的库。**但当太多法师同时增强原型时，冲突就出现了。而且没有静态类型系统，你只能从愤怒用户的运行时反馈里发现这些冲突。**
> **在 JS 里你可以在运行时修改任何内建方法**（如 `[].push`、`'abc'.toUpperCase`、`Object.assign`）——**因为它是如此动态的语言，JS 让你直接访问每个内建对象的原型**：`Array.prototype`、`Function.prototype`、`Object.prototype` 等。
> **在过去扩展这些原型不安全，但如果你的代码被像 TS 这样的静态类型系统覆盖，那么你现在可以安全地做这件事。**

> [!note] 安全地扩展原型需要两件事（以给 Array 原型加 `zip` 方法为例，p211）
> **①在一个 `.ts` 文件（比如 `zip.ts`）里扩展 Array 原型的类型；②再用新方法增强该原型。**

```typescript
// Tell TypeScript about .zip
interface Array<T> {

  zip<U>(list: U[]): [T, U][]
}

// Implement .zip
Array.prototype.zip = function<T, U>(
  this: T[],

  list: U[]
): [T, U][] {
  return this.map((v, k) =>
    tuple(v, list[k])

  )
}
```

**要点拆解：**

1. **利用 interface merging（见 "Declaration Merging"）增强全局的 `Array<T>` 接口**，把我们自己的 `zip` 方法加到**已经全局定义好的**接口上。
2. **因为我们的文件没有任何显式的 import 或 export——意味着它处于 script mode**（见 "Module Mode Versus Script Mode"）——**我们才能通过"声明一个与现有 `Array<T>` 接口完全同名的接口"来直接增强全局 Array 接口，并让 TS 替我们合并两者。**
   **如果我们的文件处于 module mode**（例如我们需要 import 某个东西来实现 `zip`），**就必须把我们的全局扩展包在一个 `declare global` 类型声明里**（见 "Type Declarations"）：
   ```typescript
   declare global {
     interface Array<T> {
       zip<U>(list: U[]): [T, U][]
     }
   }
   ```
   **`global` 是一个特殊的命名空间，包含所有全局定义的值**（**任何你可以在 module-mode 文件里不经 import 就能使用的东西**，见第 10 章），**它让你能从 module-mode 的文件里增强全局作用域中的名字**。
3. **用一个 `this` 类型**，这样 **TS 能正确推断出我们调用 `.zip` 的那个数组的 `T` 类型**。
4. **因为 TS 把映射函数的返回类型推断为 `(T \| U)[]`（TS 不够聪明，意识不到它事实上永远是"第 0 位是 T、第 1 位是 U"的元组），我们使用我们的 `tuple` 工具**（来自 "Improving Type Inference for Tuples"）**来创建元组类型，从而不必诉诸类型断言。**

> [!warning] 声明与运行时安装是两回事（p212）
> **注意：当我们声明 `interface Array<T>` 时，我们为整个 TS 项目增强了全局 `Array` 命名空间——这意味着即使我们不从文件里 import `zip.ts`，TS 也会认为 `[].zip` 可用。**
> **但为了真正增强 `Array.prototype`，我们必须确保任何使用 `zip` 的文件先加载 `zip.ts`，以便把 `zip` 方法安装到 `Array.prototype` 上。怎么保证？**
> **简单：更新 `tsconfig.json`，把 `zip.ts` 从项目里显式排除，这样消费者就必须先显式 import 它：**
> ```json
> {
>   "exclude": [
>     "./zip.ts"
>   ]
> }
> ```

```typescript
import './zip'

[1, 2, 3]
  .map(n => n * 2)        // number[]
  .zip(['a', 'b', 'c'])   // [number, string][]
```

```typescript
[
  [2, 'a'],
  [4, 'b'],
  [6, 'c']
]
```

> [!note] 注 6（p215）：其他不扩展原型的理由
> **代码可移植性、让你的依赖图更显式、通过只加载你真正用到的那些方法来提升性能。但是——安全性不再是不扩展的理由之一。**

### 6.12 Summary（p213）

> [!note] 第 6 章覆盖清单
> **variance 的来龙去脉 → flow-based type inference → refinement → type widening → totality → mapped and conditional types**。
> 然后推导了几个高级类型模式：**用 type branding 模拟名义类型**、**利用条件类型的分配性质在类型层面操作类型**、**安全地扩展原型**。
> 作者安慰：**"如果你没有理解或没记住所有内容，没关系——以后再回来看这一章，把它当作你在纠结'怎么把某个东西表达得更安全'时的参考。"**

### 6.13 Exercises（p213）

> [!question] 自测 1：判断第一个类型是否可赋值给第二个类型，并说明为什么/为什么不
> 从**子类型化和型变**的角度思考；不确定就翻本章开头的规则（**还不确定就直接敲进编辑器验证**）：
> 1. `1` 和 `number`
> 2. `number` 和 `1`
> 3. `string` 和 `number \| string`
> 4. `boolean` 和 `number`
> 5. `number[]` 和 `(number \| string)[]`
> 6. `(number \| string)[]` 和 `number[]`
> 7. `{a: true}` 和 `{a: boolean}`
> 8. `{a: {b: [string]}}` 和 `{a: {b: [number \| string]}}`
> 9. `(a: number) => string` 和 `(b: number) => string`
> 10. `(a: number) => string` 和 `(a: string) => string`
> 11. `(a: number \| string) => string` 和 `(a: string) => string`
> 12. `E.X`（定义在 `enum E {X = 'X'}` 里）和 `F.X`（定义在 `enum F {X = 'X'}` 里）

> [!question] 自测 2–4
> 2. 若 `type O = {a: {b: {c: string}}}`，**`keyof O` 是什么类型？`O['a']['b']` 呢？**
> 3. **写一个 `Exclusive<T, U>` 类型**，计算**在 T 或 U 中、但不在两者中都出现的类型**。例如 `Exclusive<1 \| 2 \| 3, 2 \| 3 \| 4>` 应解析为 `1 \| 4`。**并逐步写出 typechecker 如何求值 `Exclusive<1 \| 2, 2 \| 4>`。**
> 4. **重写 "Definite Assignment Assertions" 的例子，避免使用明确赋值断言。**

> [!note] 第 6 章脚注拾遗（p214–215）
> - 注 1：**Symbolic execution（符号执行）** 是一种程序分析形式：用一个叫 **symbolic evaluator** 的特殊程序，像运行时一样运行你的程序，**但不给变量赋确定的值**——**每个变量被建模为一个符号，其值随着程序运行被不断施加约束**。符号执行让你能说"这个变量从未被使用"、"这个函数永不返回"、"在 102 行 if 语句的正分支里，变量 x 保证不为 null"这样的话。
> - 注 2：**Flow-based type inference 被少数语言支持，包括 TypeScript、Flow、Kotlin 和 Ceylon**。它是在一个代码块内精炼类型的方式，是 **C/Java 风格显式类型标注**和 **Haskell/OCaml/Scala 风格模式匹配**之外的另一种选择。**思路是把一个符号执行引擎直接嵌进 typechecker**，以便**以更接近人类程序员的方式**给 typechecker 反馈并推理程序。
> - 注 3：**JavaScript 有七个 falsy 值：`null`、`undefined`、`NaN`、`0`、`-0`、`""`，以及当然的 `false`。** 其他一切都是 truthy。
> - 注 4：**DefinitelyTyped** 是第三方 JavaScript 类型声明的开源仓库（见 "JavaScript That Has Type Declarations on DefinitelyTyped"）。
> - 注 5：**在某些语言里，branded types 也叫 opaque types（不透明类型）。**

---

## 第 7 章 Handling Errors（p216）

> [!abstract] 本章主线
> **TS 尽其所能把运行时异常搬到编译期**——从它提供的富类型系统、到它执行的强大静态与符号分析——**它努力让你不必把周五晚上花在调试拼错的变量和空指针异常上**（也让你的 on-call 同事不必因此迟到他姑妈的生日派对）。
> **但不管你用什么语言写，有时运行时异常还是会溜过去。** TS 非常擅长**预防**它们，**但连它也防不住网络与文件系统故障、解析用户输入时的错误、栈溢出、以及内存耗尽**。
> **TS 能做的——多亏它那茂盛的类型系统——是给你大量方式来处理那些最终溜过来的运行时错误。**
>
> [!tip] 本章要讲的四种错误处理模式
> ①**Returning null** ②**Throwing exceptions** ③**Returning exceptions** ④**The Option type**。
> **用哪种机制取决于你、取决于你的应用。我会边讲边说各自的优缺点。**

> [!note] 开篇笑话（p216）
> 物理学家、结构工程师和程序员开车翻越陡峭的阿尔卑斯山口，刹车失灵……最终靠避险车道停下。
> - 物理学家："我们需要对刹车片的摩擦和由此导致的升温建模，看看能不能搞明白它们为什么失灵。"
> - 结构工程师："我后备箱里有几把扳手，我去看看能不能找出问题。"
> - **程序员："我们要不先看看它能不能复现？"**

### 7.1 Returning null（p217）

```typescript
function ask() {
  return prompt('When is your birthday?')
}

function parse(birthday: string): Date {
  return new Date(birthday)
}

let date = parse(ask())
console.info('Date is', date.toISOString())
```

**加上校验（返回 `null`）：**

```typescript
// ...
function parse(birthday: string): Date | null {
  let date = new Date(birthday)
  if (!isValid(date)) {
    return null
  }
  return date
}

// Checks if the given date is valid
function isValid(date: Date) {
  return Object.prototype.toString.call(date) === '[object Date]'
      && !Number.isNaN(date.getTime())
}
```

```typescript
// ...
let date = parse(ask())
if (date) {
  console.info('Date is', date.toISOString())
} else {
  console.error('Error parsing date for some reason')
}
```

> [!note] 优缺点
>
> | 优点 | 缺点 |
> |---|---|
> | **以类型安全的方式处理错误的最轻量做法** | **丢失信息**：`parse` 不告诉你**究竟为什么**失败 |
> | **有效输入 → `Date`，无效输入 → `null`，类型系统会替我们检查两种情况都处理了** | 对要翻日志排查的工程师、以及只看到"Error parsing date for some reason"弹窗的用户都很糟——**他们得不到像"请以 YYYY/MM/DD 格式输入日期"这样具体、可操作的错误** |
> | | **难以组合**：**每个操作之后都要检查 null**，当你开始嵌套和链式调用操作时会变得冗长 |

### 7.2 Throwing Exceptions（p218）

```typescript
// ...
function parse(birthday: string): Date {
  let date = new Date(birthday)
  if (!isValid(date)) {
    throw new RangeError('Enter a date in the form YYYY/MM/DD')
  }
  return date
}
```

```typescript
// ...
try {
  let date = parse(ask())
  console.info('Date is', date.toISOString())
} catch (e) {
  console.error(e.message)
}
```

> [!warning] 务必小心：不要静默吞掉所有错误
> ```typescript
> // ...
> try {
>   let date = parse(ask())
>   console.info('Date is', date.toISOString())
> } catch (e) {
>   if (e instanceof RangeError) {
>     console.error(e.message)
>   } else {
>     throw e
>   }
> }
> ```

**子类化 error 以区分不同失败原因（p219）：**

```typescript
// ...

// Custom error types
class InvalidDateFormatError extends RangeError {}
class DateIsInTheFutureError extends RangeError {}

function parse(birthday: string): Date {
  let date = new Date(birthday)
  if (!isValid(date)) {
    throw new InvalidDateFormatError('Enter a date in the form YYYY/MM/DD')
  }
  if (date.getTime() > Date.now()) {
    throw new DateIsInTheFutureError('Are you a timelord?')
  }
  return date
}

try {
  let date = parse(ask())
  console.info('Date is', date.toISOString())
} catch (e) {
  if (e instanceof InvalidDateFormatError) {
    console.error(e.message)
  } else if (e instanceof DateIsInTheFutureError) {
    console.info(e.message)
  } else {
    throw e
  }
}
```

> [!note] 优点（p220）
> **我们现在不只能"示意某事失败了"，还能用一个自定义 error 来指示为什么失败。**
> - 排查服务器日志时这些 error 很趁手；
> - 也可以**把它们映射到特定的错误对话框**，给用户**关于他们做错了什么、以及如何修正的可操作反馈**；
> - 而且**可以通过把任意多个操作包进一个 `try/catch` 来有效地链式调用和嵌套操作**（**不必像返回 null 那样每个操作都检查是否失败**）。

> [!warning] 致命缺点：调用方怎么知道要 catch 什么？（p221）
> 假设那个大 `try/catch` 在一个文件里，其余代码在一个从别处 import 的库里。**工程师怎么会知道要去 catch 那些特定类型的 error（`InvalidDateFormatError` 和 `DateIsInTheFutureError`），甚至只是去检查一个普通的老 `RangeError`？**
> **记住：TypeScript 不会把异常编码进函数的签名。**
> 你可以在函数名里示意（`parseThrows`），或者写进 docblock：
> ```typescript
> /**
>  * @throws {InvalidDateFormatError} The user entered their birthday incorrectly.
>  * @throws {DateIsInTheFutureError} The user entered a birthday in the future.
>  */
> function parse(birthday: string): Date {
>   // ...
> ```
> **但实践中，工程师大概根本不会把这段代码包进 `try/catch` 并检查异常——因为工程师是懒的（至少我是），而且类型系统不会告诉他们"你漏了一个 case，应该处理它"。**
> **不过有时——就像这个例子——错误是如此可预期，以至于下游代码真的应该处理它们，否则程序会崩。**

### 7.3 Returning Exceptions（p221）

> [!note] 核心思路
> **TS 不是 Java，不支持 `throws` 子句。但我们用联合类型可以达到类似效果。**

```typescript
// ...
function parse(
  birthday: string
): Date | InvalidDateFormatError | DateIsInTheFutureError {
  let date = new Date(birthday)
  if (!isValid(date)) {
    return new InvalidDateFormatError('Enter a date in the form YYYY/MM/DD')
  }
  if (date.getTime() > Date.now()) {
    return new DateIsInTheFutureError('Are you a timelord?')
  }
  return date
}
```

```typescript
// ...
let result = parse(ask()) // Either a date or an error
if (result instanceof InvalidDateFormatError) {
  console.error(result.message)
} else if (result instanceof DateIsInTheFutureError) {
  console.info(result.message)
} else {
  console.info('Date is', result.toISOString())
}
```

> [!note] 三个收益
> 这里我们成功利用 TS 的类型系统做到了：
> 1. **把可能的异常编码进 `parse` 的签名。**
> 2. **向消费者传达可能"抛出"哪些具体异常。**
> 3. **强制消费者处理（或重新抛出）每一个异常**——否则**编译时就会得到 TypeError**。

**懒惰的消费者可以不必逐个处理，但必须显式这么做：**

```typescript
// ...
let result = parse(ask()) // Either a date or an error
if (result instanceof Error) {
  console.error(result.message)
} else {
  console.info('Date is', result.toISOString())
}
```

> [!warning] 仍然防不住的
> **当然，你的程序仍可能因为内存耗尽错误或栈溢出异常而崩溃**——**但面对那些我们能做的恢复工作也不多**。

> [!note] 优缺点（p223）
>
> | 优点 | 缺点 |
> |---|---|
> | **轻量**，不需要花哨的数据结构 | **链式调用和嵌套"会给出错误的"操作会很快变得冗长** |
> | **信息量足够**：消费者会知道一个错误代表哪种失败、该搜索什么去找更多信息 | 若一个函数返回 `T \| Error1`，那么消费它的函数只有两个选择：①**显式处理 `Error1`**；②**处理 T（成功情形），并把 `Error1` 透传给它的消费者去处理**。**如果这么做多了，消费者要处理的可能错误列表会快速增长**：`function x(): T \| Error1 { // ... }` |

> [!note] 透传错误的链式放大（p223–224）
> ```typescript
> function x(): T | Error1 {
>   // ...
> }
> function y(): U | Error1 | Error2 {
>   let a = x()
>   if (a instanceof Error) {
>     return a
>   }
>   // Do something with a
> }
> function z(): U | Error1 | Error2 | Error3 {
>   let a = y()
>   if (a instanceof Error) {
>     return a
>   }
>   // Do something with a
> }
> ```
> **这个做法冗长（verbose），但给了我们极好的安全性。**

### 7.4 The Option Type（p224）

> [!note] 定位
> 也可以用**专用数据类型**来描述异常。相比"返回值与错误的联合"，这个做法**有一些缺点**（尤其是**与不使用这些数据类型的代码的互操作性**），**但它给了你对"可能出错的计算"进行链式操作的能力**。
> **最流行的三个（heh!）是 Try、Option 和 Either 类型。本章只讲 Option；另外两个精神上类似。**

> [!note] NOTE（p224）
> **注意：Try、Option 和 Either 数据类型并不像 `Array`、`Error`、`Map`、`Promise` 那样内建于 JavaScript 环境。** 想用这些类型，你得**在 NPM 上找实现，或自己写**。

> [!note] 核心思想
> **Option 类型来自 Haskell、OCaml、Scala 和 Rust 等语言。思路是：你不返回一个值，而是返回一个"可能有也可能没有装值"的容器（container）。该容器上定义了几个方法，让你即使里面可能真的没有值，也能对操作进行链式调用。**
> **容器几乎可以是任何数据结构，只要它能装值。**

#### 7.4.1 用数组当容器（p224）

```typescript
// ...
function parse(birthday: string): Date[] {
  let date = new Date(birthday)
  if (!isValid(date)) {
    return []
  }
  return [date]
}

let date = parse(ask())
date
  .map(_ => _.toISOString())
  .forEach(_ => console.info('Date is', _))
```

> [!warning] Option 的缺点（NOTE，p225）
> **正如你可能注意到的，Option 的一个缺点是：和我们最初的"返回 null"做法很像，它不告诉消费者错误为什么发生——它只是示意"出了点问题"。**

**当多个操作都可能失败时，Option 才真正闪光：**

```typescript
function ask() {
  let result = prompt('When is your birthday?')
  if (result === null) {
    return []
  }
  return [result]
}
// ...
ask()
  .map(parse)
  .map(date => date.toISOString())
    // Error TS2339: Property 'toISOString' does not exist on type 'Date[]'.
  .forEach(date => console.info('Date is', date))
```

> [!warning] 嵌套容器问题
> **因为我们把一个 `Date` 数组（`Date[]`）映射成了一个"数组的数组"（`Date[][]`），我们得先把它摊平（flatten）回 `Date` 数组才能继续：**
> ```typescript
> flatten(ask()
>   .map(parse))
>   .map(date => date.toISOString())
>   .forEach(date => console.info('Date is', date))
>
> // Flattens an array of arrays into an array
> function flatten<T>(array: T[][]): T[] {
>   return Array.prototype.concat.apply([], array)
> }
> ```

> [!note] 为什么这不够好（p226）
> **这一切变得有点笨重（unwieldy）。因为类型告诉你的信息不多（一切都是普通数组），很难一眼看懂那段代码在干什么。**
> **修法：把我们在做的事——把值放进容器、暴露一种操作该值的方式、暴露一种从容器里取回结果的方式——包进一个专门的数据类型，用来"文档化我们的思路"。**

**最终期望的用法：**

```typescript
ask()
  .flatMap(parse)
  .flatMap(date => new Some(date.toISOString()))
  .flatMap(date => new Some('Date is ' + date))
  .getOrElse('Error parsing date for some reason')
```

#### 7.4.2 定义 Option 类型（p226）

> [!info] 建议复习原书图表：第 226 页 - 图 7-1 Option\<T\> has two cases: Some\<T\> and None
> 一句话概括：Option 是一个接口，由 `Some<T>` 和 `None` 两个类实现，共两种 Option；
> 核心结论是 **`Some<T>` = 装着 T 类型值的成功结果，`None` = 没有值、代表失败**，而 **`Option` 既是类型又是函数**（类型是接口、作为 `Some`/`None` 的超类型；函数是创建新 Option 的方式）。

```typescript
interface Option<T> {}

class Some<T> implements Option<T> {

  constructor(private value: T) {}
}
class None implements Option<never> {}
```

> [!note] 与数组版实现的对应关系
> - **`Option<T>` 是 `[T] \| []`**
> - **`Some<T>` 是 `[T]`**
> - **`None` 是 `[]`**
>
> `Some<T>` 代表**产生了值的成功操作**，像前面的数组一样，是那个值的容器；`None` 代表**失败的操作，不含值**。

**只定义两个操作：**

| 操作 | 作用 |
|---|---|
| **`flatMap`** | **在一个可能为空的 Option 上链式执行操作的方式** |
| **`getOrElse`** | **从 Option 里取出值的方式** |

```typescript
interface Option<T> {
  flatMap<U>(f: (value: T) => Option<U>): Option<U>
  getOrElse(value: T): T
}
```

> [!note] 语义
> 1. **`flatMap` 接受一个函数 `f`，f 接受类型 T 的值（Option 所含值的类型）并返回一个 `Option<U>`。**
> 2. **`flatMap` 用 Option 的值调用 `f`，并返回一个新的 `Option<U>`。**
> 3. **`getOrElse` 接受一个与 Option 所含值同类型 T 的默认值，并返回：该默认值（若 Option 是空的 `None`）或 Option 的值（若 Option 是 `Some<T>`）。**

```typescript
interface Option<T> {
  flatMap<U>(f: (value: T) => Option<U>): Option<U>
  getOrElse(value: T): T
}
class Some<T> implements Option<T> {
  constructor(private value: T) {}
  flatMap<U>(f: (value: T) => Option<U>): Option<U> {

    return f(this.value)
  }
  getOrElse(): T {

    return this.value
  }
}
class None implements Option<never> {
  flatMap<U>(): Option<U> {

    return this
  }
  getOrElse<U>(value: U): U {

    return value
  }
}
```

**四条行为约定（p228–229）：**

1. **在 `Some<T>` 上调用 `flatMap`：传入函数 `f`，`flatMap` 用 `Some<T>` 的值调用它，产出一个新类型的新 `Option`。**
2. **在 `Some<T>` 上调用 `getOrElse`：直接返回 `Some<T>` 的值。**
3. **因为 `None` 代表一个失败的计算，在它上面调用 `flatMap` 总是返回 `None`——一旦计算失败，我们就无法从该失败中恢复**（至少在我们这个特定的 Option 实现下）。
4. **在 `None` 上调用 `getOrElse` 总是返回我们传进去的那个值。**

#### 7.4.3 用重载让 `flatMap` 的类型更精确（p229）

> [!note] 表 7-1（p229）：在 `Some<T>` 与 `None` 上调用 `.flatMap(f)` 的结果类型
>
> | | From `Some<T>` | From `None` |
> |---|---|---|
> | **To `Some<U>`** | `Some<U>` | `None` |
> | **To `None`** | `None` | `None` |
>
> 即：**对 `None` 做映射永远得到 `None`；对 `Some<T>` 做映射得到 `Some<T>` 或 `None`，取决于调用 `f` 返回什么。**

```typescript
interface Option<T> {
  flatMap<U>(f: (value: T) => None): None
  flatMap<U>(f: (value: T) => Option<U>): Option<U>
  getOrElse(value: T): T
}
class Some<T> implements Option<T> {
  constructor(private value: T) {}
  flatMap<U>(f: (value: T) => None): None
  flatMap<U>(f: (value: T) => Some<U>): Some<U>
  flatMap<U>(f: (value: T) => Option<U>): Option<U> {
    return f(this.value)
  }
  getOrElse(): T {
    return this.value
  }
}
class None implements Option<never> {
  flatMap(): None {
    return this
  }
  getOrElse<U>(value: U): U {
    return value
  }
}
```

**最后实现 `Option` 函数（伴生对象模式，p230）：**

```typescript
function Option<T>(value: null | undefined): None

function Option<T>(value: T): Some<T>

function Option<T>(value: T): Option<T> {

  if (value == null) {
    return new None
  }
  return new Some(value)
}
```

> [!note] 三条要点
> 1. **如果消费者用 `null` 或 `undefined` 调用 `Option`，我们返回一个 `None`。**
> 2. **否则返回一个 `Some<T>`，其中 `T` 是用户传入的值的类型。**
> 3. **最后我们手工计算两个重载签名的上界**：`null \| undefined` 与 `T` 的上界是 `T \| null \| undefined`，**化简为 `T`**；`None` 与 `Some<T>` 的上界是 `None \| Some<T>`，**我们已经有名字了：`Option<T>`**。

```typescript
let result = Option(6)          // Some<number>
  .flatMap(n => Option(n * 3))  // Some<number>
  .flatMap(n => new None)       // None
  .getOrElse(7)                 // 7
```

```typescript
ask()                                              // Option<string>
  .flatMap(parse)                                  // Option<Date>
  .flatMap(date => new Some(date.toISOString()))   // Option<string>
  .flatMap(date => new Some('Date is ' + date))    // Option<string>
  .getOrElse('Error parsing date for some reason') // string
```

> [!note] 优缺点总结（p231–232）
>
> | 优点 | 缺点 |
> |---|---|
> | **处理"一系列可能成功也可能失败的操作"的强大方式** | **用一个 `None` 示意失败，所以你得不到关于"什么失败了、为什么"的更多细节** |
> | **给你极好的类型安全性** | **与使用 Option 的代码之外的代码不互操作**（你得显式包装那些 API 让它们返回 Option） |
> | **通过类型系统向消费者示意某个操作可能失败** | |
>
> 作者夸奖：**"你刚才做的那件事相当漂亮。你加的那些重载让你做到了大多数语言里无法表达的事情——即使是那些依赖 Option 类型处理可空值的语言。通过重载调用签名，在可能的地方把 Option 限定为只有 `Some` 或 `None`，你让你的代码安全了一大截，也让一大群 Haskell 程序员非常嫉妒。现在去给自己拿瓶冰啤酒吧——你值得。"**

### 7.5 Summary（p232）

> [!note] 怎么选（决策树）
>
> | 决策点 | 选 |
> |---|---|
> | 你是想**仅仅示意"某事失败了"**，还是想**给出更多关于为什么失败的信息**？ | 前者 → **null / Option**；后者 → **throwing / returning exceptions** |
> | 你是想**强制消费者显式处理每一个可能的异常**，还是想**写更少的错误处理样板**？ | 前者 → **returning exceptions**；后者 → **throwing exceptions** |
> | 你是需要**一种组合错误的方式**，还是**只在错误出现时处理它们**？ | 前者 → **Option**；后者 → **null / exceptions** |

### 7.6 Exercises（p232）

> [!question] 自测
> 1. 用本章的一种模式，为下面这个 API **设计一种错误处理方式**。在这个 API 里**每个操作都可能失败**——**可以随意更新 API 的方法签名以允许失败（也可以不改）**。想一想**如何执行一串动作，同时处理中途出现的错误**（例如：先获取已登录用户的 ID → 再获取其好友列表 → 再获取每个好友的名字）：
> ```typescript
> class API {
>   getLoggedInUserID(): UserID
>   getFriendIDs(userID: UserID): UserID[]
>   getUserName(userID: UserID): string
> }
> ```

> [!note] 第 7 章脚注拾遗（p233）
> - 注 1：如果没用过 Java——**throws 子句**指示一个方法**可能抛出哪些类型的运行时异常**，这样消费者就必须处理那些异常。
> - 注 2：**Option 也叫 Maybe 类型。**
> - 注 3：想了解 **Try 类型**或 **Either 类型**，请 Google 搜索。

---

## 第 8 章 Asynchronous Programming, Concurrency, and Parallelism（p234）

> [!abstract] 本章主线
> 到目前为止本书主要处理**同步程序**——接受输入、做点事、一趟跑完。但**真正有意思的程序**（发网络请求、与数据库和文件系统交互、响应用户交互、把 CPU 密集的工作卸载到独立线程）**都用到了异步 API：callbacks、promises、streams**。
> **这些异步任务正是 JavaScript 真正发光、与 Java/C++ 等主流多线程语言区别开的地方。** 像 **V8** 和 **SpiderMonkey** 这样的流行 JS 引擎**用一个线程做到了传统上需要许多线程才能做到的事**——通过在其他任务空闲时**把任务多路复用（multiplexing）到单个线程上**。**这个 event loop 是 JS 引擎的标准线程模型**，也是本章假设你使用的模型。
>
> [!note] 为什么这个模型好（p234–235）
> - **它让 JS 避开了多线程编程中司空见惯的所有"自打脚枪（footguns）"**，以及**同步数据类型、mutex、semaphore 等所有多线程术语的开销**。
> - **而当你真的在多线程上运行 JS 时，很少使用共享内存**；**典型模式是消息传递（message passing），并在线程之间发送数据时序列化它。**
> - **这个设计让人想起 Erlang、actor 系统、以及其他纯函数式并发模型，正是它让 JS 里的多线程编程变得 foolproof（傻瓜都不会错）。**
>
> **但异步编程确实让程序更难推理**——**你不能再在脑子里逐行追踪程序；你得知道什么时候暂停、把执行转移到别处，以及何时恢复。**
> **TS 给了我们推理异步程序的工具：类型让我们追踪异步工作，内建的 async/await 支持让我们把熟悉的同步思维应用到异步程序上。**

### 8.1 JavaScript's Event Loop（p235）

```typescript
setTimeout(() => console.info('A'), 1)
setTimeout(() => console.info('B'), 2)
console.info('C')
```

> [!question] 会打印什么？是 A、B、C 吗？
> **如果你是个 JS 程序员，你凭直觉知道答案是否——实际的触发顺序是 C、A、然后 B。**
> **实际上这很直截了当，只是它不遵循 C 里的 `sleep`、或 Java 里"把工作调度到另一个线程"那样的并发模型。**

> [!info] 建议复习原书图表：第 237 页 - 图 8-1 JavaScript's event loop: what happens when you call an asynchronous API
> 一句话概括：主线程调用原生异步 API → 控制权立刻回到主线程继续执行 → 异步操作完成后平台把 task 放进 event queue → 主线程调用栈清空时平台检查 event queue 并运行 task；
> 核心结论是**异步靠"调用栈 + 事件队列"的循环实现，而不是靠多线程**。

**JS 虚拟机模拟并发的四个步骤（p236）：**

1. **主 JS 线程调用原生异步 API**，如 **`XMLHTTPRequest`（AJAX 请求）、`setTimeout`（sleep）、`readFile`（从磁盘读文件）**等。**这些 API 由 JS 平台提供——你没法自己创建它们。**
2. **一旦你调用了原生异步 API，控制权就回到主线程，执行继续，就像那个 API 从没被调用过一样。**
3. **异步操作完成后，平台把一个 task 放进它的 event queue。每个线程有自己的队列，用于把异步操作的结果中继回主线程。** 一个 task 包含**一些关于该调用的元信息**，以及**一个指向主线程中回调函数的引用**。
4. **每当主线程的调用栈被清空，平台就会检查它的 event queue 是否有待处理 task。若有 task 在等，平台就运行它**；那会触发一次函数调用，控制权回到主线程里那个函数。**当那次函数调用产生的调用栈再次为空时，平台又去检查 event queue。** **这个循环一直重复，直到调用栈和事件队列都为空、且所有异步原生 API 调用都已完成。**

**回到 `setTimeout` 例子的七步（p237–238）：**

1. 调用 `setTimeout` → 用我们传入的回调引用和参数 `1` 调用原生 timeout API。
2. 再次调用 `setTimeout` → 用第二个回调引用和参数 `2` 再次调用原生 timeout API。
3. 把 `C` 打印到控制台。
4. 后台：**至少一毫秒后**，JS 平台往 event queue 加一个 task，表示第一个 `setTimeout` 的超时已到、其回调现在可以被调用了。
5. **再过一毫秒**，平台为第二个 `setTimeout` 的回调往 event queue 加第二个 task。
6. **因为调用栈是空的**，第 3 步做完后平台查看 event queue。**如果第 4 和/或第 5 步已完成，它就会找到一些 task。对每个 task，它会调用对应的回调函数。**
7. 一旦两个定时器都已到点、且事件队列与调用栈都空了，程序退出。

> [!note] 结论
> **这就是为什么我们打印的是 C、A、B，而不是 A、B、C。**

### 8.2 Working with Callbacks（p238）

> [!note] 定义
> **异步 JS 程序的基本单元是 callback（回调）。回调就是一个你作为参数传给另一个函数的普通老函数。** 和同步程序里一样，那个函数在做完它做的事（如发网络请求）之后调用你的函数。
> **被异步代码调用的回调就是函数——在它们的类型签名里没有任何"它们会被异步调用"的蛛丝马迹。**

**NodeJS 原生 API 的回调约定**（如 `fs.readFile`、`dns.resolveCname`）：**第一个参数是 error 或 null，第二个参数是 result 或 null。**

```typescript
function readFile(
  path: string,
  options: {encoding: string, flag?: string},
  callback: (err: Error | null, data: string | null) => void
): void
```

> [!warning] 类型帮不上忙
> **注意 `readFile` 的类型和 `callback` 的类型都没有什么特殊之处：两者都是普通 JS 函数。看这个签名，没有任何迹象表明 `readFile` 是异步的、以及控制权会在 `readFile` 被调用后立刻交给下一行（不等它的结果）。**

> [!note] NOTE（p239）：跑例子前先装 NodeJS 类型声明
> ```bash
> npm install @types/node --save-dev
> ```
> 详见 "JavaScript That Has Type Declarations on DefinitelyTyped"。

```typescript
import * as fs from 'fs'

// Read data from an Apache server's access log
fs.readFile(
  '/var/log/apache2/access_log',
  {encoding: 'utf8'},
  (error, data) => {
    if (error) {
      console.error('error reading!', error)
      return
    }
    console.info('success reading!', data)
  }
)

// Concurrently, write data to the same access log
fs.appendFile(
  '/var/log/apache2/access_log',
  'New access log entry',
  error => {
    if (error) {
      console.error('error writing!', error)
    }
  })
```

> [!warning] 一个微妙的 bug（p240）
> **除非你是个熟悉 NodeJS 内建 API 工作方式的 TS/JS 工程师、知道它们是异步的、知道不能靠代码里 API 调用出现的顺序来决定文件系统操作实际发生的顺序——否则你不会知道我们刚引入了一个微妙的 bug：第一个 `readFile` 调用返回的 access log **可能带、也可能不带**我们新追加的那一行，取决于这段代码运行时文件系统有多忙。**
> **你可能是凭经验知道 `readFile` 是异步的，或者看了 NodeJS 文档，或者知道 NodeJS 通常遵循一个约定——如果一个函数的最后一个参数是一个接受两个参数（`Error \| null` 和 `T \| null`，按此顺序）的函数，那么该函数通常是异步的**，或者……（作者的冷幽默：你跑到邻居家借糖、聊了会儿天、聊到了 NodeJS 异步编程、他们讲了几个月前的类似问题）。
> **不管是什么——类型肯定没帮你走到那一步。**

> [!warning] 回调的第二个问题：难以排序（callback pyramids）
> ```typescript
> async1((err1, res1) => {
>   if (res1) {
>     async2(res1, (err2, res2) => {
>       if (res2) {
>         async3(res2, (err3, res3) => {
>           // ...
>         })
>       }
>     })
>   }
> })
> ```
> **排序操作时，你通常想在操作成功时继续沿链往下走、一遇到错误就退出。用回调你得手动做这件事；如果你还要同时考虑同步错误**（例如 **NodeJS 的约定是：当你给它一个类型错误的参数时它直接 throw，而不是用 Error 对象调用你提供的回调**），**正确地排序回调会变得容易出错。**
> **而且排序只是你可能想对异步任务运行的一种操作——你还可能想并行运行函数以知道它们何时全部完成、让它们赛跑以取得第一个完成的结果，等等。**
> **这是"普通老回调"的局限。没有更成熟的抽象来操作异步任务，处理多个以某种方式相互依赖的回调会很快变乱。**

> [!note] To recap（p241）
> 1. **用回调做简单的异步任务。**
> 2. **回调很适合建模简单任务，但当你试图用大量异步任务做事时，它们很快变得毛茸茸（hairy）。**

### 8.3 Regaining Sanity with Promises（p241）

> [!note] 定位
> **幸运的是，我们不是第一批撞上这些局限的程序员。本节我们要 develop 出 Promise 的概念——一种对异步工作进行抽象的方式，以便我们能组合它、排序它等等。**
> **即使你以前用过 promise 或 future，这会是个有用的练习，帮你理解它们如何工作。**
>
> NOTE（p241）：**大多数现代 JS 平台都内建支持 promise。本节我们把开发自己的部分 Promise 实现当作练习，但实践中你应该用内建的或现成的实现。**（在不支持的平台上 polyfill 见 "lib"。）

**期望的用法：先追加到文件，再读回结果**

```typescript
function appendAndReadPromise(path: string, data: string): Promise<string> {
  return appendPromise(path, data)
    .then(() => readPromise(path))
    .catch(error => console.error(error))
}
```

> [!note] 对比回调版
> ```typescript
> function appendAndRead(
>   path: string,
>   data: string
>   cb: (error: Error | null, result: string | null) => void
> ) {
>   appendFile(path, data, error => {
>     if (error) {
>       return cb(error, null)
>     }
>     readFile(path, (error, result) => {
>       if (error) {
>         return cb(error, null)
>       }
>       cb(null, result)
>     })
>   })
> }
> ```
> **注意这里没有回调金字塔——我们有效地把想做的事线性化成一条易懂的异步任务链。一个成功，下一个就跑；若失败，就跳到 catch 子句。**

**从零设计 Promise API（p242）：**

```typescript
class Promise {
}
```

```typescript
type Executor = (
  resolve: Function,
  reject: Function
) => void

class Promise {
  constructor(f: Executor) {}
}
```

> [!note] Executor
> **一个新的 Promise 接受一个我们称为 executor 的函数，Promise 实现会用两个参数调用它：一个 resolve 函数和一个 reject 函数。**

**把回调式 NodeJS API 包成 Promise（p243）：**

```typescript
import {readFile} from 'fs'

function readFilePromise(path: string): Promise<string> {
  return new Promise((resolve, reject) => {
    readFile(path, (error, result) => {
      if (error) {
        reject(error)
      } else {
        resolve(result)
      }
    })
  })
}
```

> [!note] 类型推导
> **resolve 参数的类型取决于我们用的具体 API**（本例中它参数的类型就是 `result` 的类型），**而 reject 参数的类型总是某种 `Error`。**

```typescript
type Executor<T, E extends Error> = (
  resolve: (result: T) => void,
  reject: (error: E) => void
) => void
// ...
class Promise<T, E extends Error> {
  constructor(f: Executor<T, E>) {}
}
```

> [!note] 为什么要泛型化
> **因为我们希望能"只看 Promise 就知道它会 resolve 成什么类型"**（例如 **`Promise<number>` 表示一个结果是 number 的异步任务**），所以**把 Promise 做成泛型，并把它的类型参数传给构造函数里的 Executor 类型**。

**加上 `then` 和 `catch`（p244）：**

```typescript
// ...
class Promise<T, E extends Error> {
  constructor(f: Executor<T, E>) {}
  then<U, F extends Error>(g: (result: T) => Promise<U, F>): Promise<U, F>
  catch<U, F extends Error>(g: (error: E) => Promise<U, F>): Promise<U, F>
}
```

> [!note] 语义
> **`then` 和 `catch` 是两种排序 Promise 的方式**：**`then` 把一个 Promise 的成功结果映射成一个新 Promise；`catch` 通过把一个 error 映射成一个新 Promise 来从 rejection 中恢复。**

```typescript
let a: () => Promise<string, TypeError> = // ...
let b: (s: string) => Promise<number, never> = // ...
let c: () => Promise<boolean, RangeError> = // ...

a()
  .then(b)
  .catch(e => c()) // b won't error, so this is if a errors
  .then(result => console.info('Done', result))
  .catch(e => console.error('Error', e))
```

> [!note] 要点（p245）
> **因为 `b` 的第二个类型参数是 `never`（意味着 `b` 永不抛错），第一个 catch 子句只会在 `a` 出错时被调用。**
> **但注意：使用 Promise 时我们不必关心"`a` 可能抛错而 `b` 不会"这件事——如果 `a` 成功我们就把 Promise 映射到 `b`，否则跳到第一个 catch 子句并映射到 `c`。若 `c` 成功就打印 Done，若它 reject 就再 catch 一次。**
> **这模仿了普通老 `try/catch` 语句的工作方式，为异步任务做了 `try/catch` 为同步任务做的事**（图 8-2，p245）。

> [!info] 建议复习原书图表：第 245 页 - 图 8-2 The Promise state machine
> 一句话概括：展示 Promise 在 pending / fulfilled / rejected 之间流转、以及 `.then` / `.catch` 如何接续的状态机；
> 核心结论是 **`.then` + `.catch` 就是异步版的 `try/catch`**。

> [!warning] 两个不得不接受的现实（p245–246）
> 我们还必须处理"Promise 抛出真正的异常（即 `throw Error('foo')`）"的情况。**实现 `then` 和 `catch` 时，我们会把代码包进 `try/catch`，并在 catch 子句里 reject。这有几个含义：**
> 1. **每个 Promise 都有 reject 的可能，而我们无法静态检查这一点**（因为 **TS 不支持在函数签名里指示该函数可能抛出哪些异常**）。
> 2. **一个 Promise 不总是被 reject 成一个 `Error`。** 因为 **TS 别无选择只能继承 JS 的行为，而在 JS 里你 throw 时可以 throw 任何东西**——**一个 string、一个函数、一个数组、一个 Promise，而不一定是 `Error`——所以我们不能假定 rejection 一定是 `Error` 的子类型。**
> **这很不幸，但这是我们为了"不必强迫消费者给每条 promise 链（可能横跨多个文件或模块！）都写 try/catch"所做的牺牲。**

**据此放宽 Promise 的类型（不标注错误类型）：**

```typescript
type Executor<T> = (
  resolve: (result: T) => void,
  reject: (error: unknown) => void
) => void

class Promise<T> {
  constructor(f: Executor<T>) {}
  then<U>(g: (result: T) => Promise<U>): Promise<U> {
    // ...
  }
  catch<U>(g: (error: unknown) => Promise<U>): Promise<U> {
    // ...
  }
}
```

> [!note] 我们得到了一个"完全烤好"的 Promise 接口。
> **把 `then` 和 `catch` 的实现接起来留作练习。Promise 的实现以"极难写对"著称**——如果你有野心且有几个小时空闲，**去读 ES2015 规范里关于 Promise 状态机应如何工作的讲解**。

### 8.4 `async` and `await`（p247）

> [!note] 定位
> **Promise 是处理异步代码的极强大抽象。它们是如此流行的模式，以至于它们甚至拥有自己的 JavaScript（因而也是 TypeScript）语法：`async` 和 `await`。这个语法让你以与同步操作相同的方式与异步操作交互。**

> [!tip] TIP（p247）
> **把 `await` 想成语言级别的 `.then` 语法糖。当你 await 一个 Promise 时，你必须在一个 `async` 块里做。而代替 `.catch` 的，是把你的 `await` 包进一个普通的 `try/catch` 块。**

**Promise 版：**

```typescript
function getUser() {
  getUserID(18)
    .then(user => getLocation(user))
    .then(location => console.info('got location', location))
    .catch(error => console.error(error))
    .finally(() => console.info('done getting location'))
}
```

**async/await 版：**

```typescript
async function getUser() {
  try {
    let user = await getUserID(18)
    let location = await getLocation(user)
    console.info('got location', user)
  } catch(error) {
    console.error(error)
  } finally {
    console.info('done getting location')
  }
}
```

> [!note] 结论
> **因为 `async` 和 `await` 是 JavaScript 特性，本书不深入讲——只需说：TS 完全支持它们，而且它们完全类型安全。**
> **处理 promise 时随时使用它们，以便更容易推理链式操作、避开一大堆 `then`。**

### 8.5 Async Streams（p248）

> [!note] 动机
> **Promise 非常适合建模、排序和组合"未来的单个值"，但如果你有多个值、且它们会在未来的多个时点变得可用呢？**
> **这没有听起来那么 exotic**——想想**从文件系统读出的一块块文件、从 Netflix 服务器经过互联网流到你笔记本的一个个视频像素、你填表单时的一串按键、来你家参加晚宴的一群朋友、或超级星期二（Super Tuesday）全天投进投票箱的一张张选票**。
> **虽然这些事表面上听起来很不同，但你可以把它们全看作异步流（asynchronous streams）；它们都是"东西的列表，而每个东西在未来的某个时点到达"。**

> [!note] 两种建模方式
> 用 **event emitter**（如 NodeJS 的 `EventEmitter`）或用**响应式编程库**（如 **RxJS**）。**两者的区别就像回调与 promise 的区别：事件快速轻量，而响应式编程库更强大，给你组合和排序事件流的能力。**
> 其他响应式库例子：**RxJS、MostJS、xstream**。

### 8.6 Event Emitters（p249）

```typescript
interface Emitter {

  // Send an event
  emit(channel: string, value: unknown): void

  // Do something when an event is sent
  on(channel: string, f: (value: unknown) => void): void

}
```

> [!note] 为什么在多数语言里不安全（p249）
> **在大多数语言里，像这样的 event emitter 是不安全的。因为 `value` 的类型取决于具体的 channel，而在大多数语言里你无法用类型来表示这种关系。**
> **除非你的语言同时支持重载函数签名和字面量类型，否则你很难说出"这是在这个 channel 上发出的事件的类型"。**
> **常见 workaround 是用宏生成"在每个 channel 上 emit 和 listen"的方法，但在 TypeScript 里你可以用类型系统自然且安全地表达这件事。**

**例子：NodeRedis 客户端（p249）**

```typescript
import Redis from 'redis'

// Create a new instance of a Redis client
let client = redis.createClient()

// Listen for a few events emitted by the client
client.on('ready', () => console.info('Client is ready'))
client.on('error', e => console.error('An error occurred!', e))
client.on('reconnecting', params => console.info('Reconnecting...', params))
```

**方式一：重载类型**

```typescript
type RedisClient = {
  on(event: 'ready', f: () => void): void
  on(event: 'error', f: (e: Error) => void): void
  on(event: 'reconnecting',
     f: (params: {attempt: number, delay: number}) => void): void
}
```

**方式二（更好）：用映射类型（p250）**

```typescript
type Events = {

  ready: void
  error: Error
  reconnecting: {attempt: number, delay: number}
}

type RedisClient = {

  on<E extends keyof Events>(
    event: E,
    f: (arg: Events[E]) => void
  ): void
}
```

> [!note] 拆解
> 1. **先定义一个对象类型，枚举 Redis 客户端可能发出的每一个事件，以及该事件的参数。**
> 2. **然后映射（map over）我们的 `Events` 类型，告诉 TS `on` 可以用我们定义的任何事件来调用。**

**同时把 `emit` 也定型（p251）：**

```typescript
// ...
type RedisClient = {
  on<E extends keyof Events>(
    event: E,
    f: (arg: Events[E]) => void
  ): void
  emit<E extends keyof Events>(
    event: E,
    arg: Events[E]
  ): void
}
```

> [!note] 这个模式的价值（p251）
> **"把事件名与参数抽成一个形状、再映射该形状来生成 listener 和 emitter"的模式在真实世界 TS 代码里很常见。它简洁且非常安全。**
> **当一个 emitter 被这样定型后，你不可能拼错 key、写错参数类型、或忘记传参数。**
> **它还能作为使用你代码的工程师的文档——他们的代码编辑器会提示他们可能监听的事件、以及那些事件回调里参数的类型。**

> [!note] EMITTERS IN THE WILD（p252）：标准库里的同款模式
> **TS 标准库就是用映射类型来给 DOM 事件定型的。`WindowEventMap` 是一个"从事件名到事件类型"的映射，`.addEventListener` 和 `.removeEventListener` 映射它，从而产出比默认 `Event` 类型更好、更具体的事件类型：**
> ```typescript
> // lib.dom.ts
> interface WindowEventMap extends GlobalEventHandlersEventMap {
>   // ...
>   contextmenu: PointerEvent
>   dblclick: MouseEvent
>   devicelight: DeviceLightEvent
>   devicemotion: DeviceMotionEvent
>   deviceorientation: DeviceOrientationEvent
>   drag: DragEvent
>   // ...
> }
>
> interface Window extends EventTarget, WindowTimers, WindowSessionStorage,
>   WindowLocalStorage, WindowConsole, GlobalEventHandlers, IDBEnvironment,
>   WindowBase64, GlobalFetch {
>   // ...
>   addEventListener<K extends keyof WindowEventMap>(
>     type: K,
>     listener: (this: Window, ev: WindowEventMap[K]) => any,
>     options?: boolean | AddEventListenerOptions
>   ): void
>   removeEventListener<K extends keyof WindowEventMap>(
>     type: K,
>     listener: (this: Window, ev: WindowEventMap[K]) => any,
>     options?: boolean | EventListenerOptions
>   ): void
> }
> ```

### 8.7 Typesafe Multithreading（p252）

> [!note] 动机
> 到目前为止谈的都是**可能在单个 CPU 线程上运行的异步程序**——你写的大多数 JS/TS 程序都属此类。但有时在做 CPU 密集任务时，你可能会选择**真正的并行（parallelism）**：**把工作拆分到多个线程上，以便做得更快，或让你的主线程保持空闲与响应**。

#### 8.7.1 In the Browser: With Web Workers（p253）

> [!note] Web Workers 是什么
> **Web Workers 是在浏览器里做多线程的一种被广泛支持的方式。** 你从主 JS 线程**启动一些 worker**——**特殊的、受限的后台线程**——用它们做那些本来会阻塞主线程、让 UI 无响应的事（即 **CPU-bound 任务**）。
> **Web Workers 是在浏览器里真正并行地运行代码的一种方式**：**像 `Promise` 和 `setTimeout` 这样的异步 API 是并发（concurrently）地跑代码，而 Workers 让你能在另一个 CPU 线程上并行（in parallel）地跑代码。**
> Web Workers **可以发网络请求、写文件系统**等，只有少量限制。

> [!note] 为什么用消息传递
> 因为**浏览器代码必须特别安全、把崩溃浏览器和造成糟糕用户体验的机会降到最低**，所以**主线程与 Web Worker 之间、以及 Web Worker 与 Web Worker 之间通信的主要方式是消息传递（message passing）**。
> **写过 C、C++、Objective C，或多线程 Java/Scala 的人都知道并发操作共享内存的坑**——**当多个线程读写同一块内存时，非常容易遇到各种并发问题，如不确定性（nondeterminism）、死锁（deadlocks）等。**

> [!note] NOTE（p254）：跑本节例子前的 tsconfig 设置
> **告诉 TSC 你打算在浏览器里跑这段代码** —— 在 `tsconfig.json` 里 **enable `dom` lib**：
> ```json
> {
>   "compilerOptions": {
>     "lib": ["dom", "es2015"]
>   }
> }
> ```
> **对于跑在 Web Worker 里的代码，用 `webworker` lib：**
> ```json
> {
>   "compilerOptions": {
>     "lib": ["webworker", "es2015"]
>   }
> }
> ```
> **如果你对 Web Worker 脚本和主线程用同一个 `tsconfig.json`，就同时 enable 两者。**

```typescript
// MainThread.ts
let worker = new Worker('WorkerScript.js')

worker.postMessage('some data')
```

```typescript
// WorkerScript.ts
onmessage = e => {
  console.log(e.data) // Logs out 'some data'
}
```

```typescript
// MainThread.ts
let worker = new Worker('WorkerScript.js')
worker.onmessage = e => {
  console.log(e.data) // Logs out 'Ack: "some data"'
}
worker.postMessage('some data')

// WorkerScript.ts
onmessage = e => {
  console.log(e.data) // Logs out 'some data'
  postMessage(`Ack: "${e.data}"`)
}
```

> [!warning] 问题（p255）
> **这个 API 很像我们在 "Event Emitters" 里看过的 event emitter API。它是个传递消息的简单方式，但没有类型，我们不知道我们是否正确处理了所有可能被发送的消息类型。**
> **因为这个 API 其实就是个 event emitter，我们可以套用与常规 event emitter 相同的技术来给它定型。**

#### 8.7.2 用可辨识联合 + `switch` 处理消息（p255）

```typescript
// MainThread.ts
type Message = string
type ThreadID = number
type UserID = number
type Participants = UserID[]

type Commands = {
  sendMessageToThread: [ThreadID, Message]
  createThread: [Participants]
  addUserToThread: [ThreadID, UserID]
  removeUserFromThread: [ThreadID, UserID]
}

type Events = {
  receivedMessage: [ThreadID, UserID, Message]
  createdThread: [ThreadID, Participants]
  addedUserToThread: [ThreadID, UserID]
  removedUserFromThread: [ThreadID, UserID]
}
```

```typescript
// WorkerScript.ts
type Command =

  | {type: 'sendMessageToThread', data: [ThreadID, Message]}

  | {type: 'createThread', data: [Participants]}
  | {type: 'addUserToThread', data: [ThreadID, UserID]}
  | {type: 'removeUserFromThread', data: [ThreadID, UserID]}

onmessage = e =>

  processCommandFromMainThread(e.data)

function processCommandFromMainThread(

  command: Command
) {
  switch (command.type) {

    case 'sendMessageToThread':
      let [threadID, message] = command.data
      console.log(message)
    // ...
  }
}
```

**四条要点（p256–257）：**

1. **我们定义了主线程可能发给 worker 线程的所有可能 command 的联合，以及每个 command 的参数。**
2. **这只是个普通联合类型。定义长联合类型时，把管道符（`\|`）放在开头（leading pipes）会让这些类型更易读。**
3. **我们把通过无类型的 `onmessage` API 发来的消息，委托给我们有类型的 `processCommandFromMainThread` API 来处理。**
4. **因为 `Command` 类型是一个可辨识联合类型（discriminated union type），我们用 `switch` 来穷尽地处理主线程可能发给我们的每一种消息类型。**

#### 8.7.3 `SafeEmitter`：用熟悉的 EventEmitter API 包住 Web Workers（p257）

```typescript
import EventEmitter from 'events'

class SafeEmitter<
  Events extends Record<PropertyKey, unknown[]>
> {
  private emitter = new EventEmitter
  emit<K extends keyof Events>(
    channel: K,
    ...data: Events[K]
  ) {
    return this.emitter.emit(channel, ...data)
  }
  on<K extends keyof Events>(
    channel: K,
    listener: (...data: Events[K]) => void
  ) {
    return this.emitter.on(channel, listener)
  }
}
```

**五条要点：**

1. **`SafeEmitter` 声明了一个泛型类型 `Events`——一个从 `PropertyKey`（TS 内建的"合法对象 key"类型：`string`、`number` 或 `Symbol`）映射到参数列表的 `Record`。**
2. **我们把 `emitter` 声明为 `SafeEmitter` 的一个 private 成员，而不是去 extends `SafeEmitter`。** 原因：**我们为 `emit` 和 `on` 写的签名比 `EventEmitter` 里它们对应的重载**更严格**，**而因为函数在其参数上是逆变的**（记住：**要让函数 a 可赋值给函数 b，a 的参数必须是 b 中对应参数的超类型**），**TS 不会让我们声明这些重载。** ← **这是 **逆变** 规则的一个真实应用场景。**
3. **`emit` 接受一个 channel，加上与我们在 `Events` 类型里定义的参数列表相对应的参数。**
4. **类似地，`on` 接受一个 channel 和一个 listener；listener 接受可变数量的参数，对应 `Events` 类型里定义的参数列表。**
5. **我们可以用 `SafeEmitter` 大幅削减"安全地实现一个监听层"所需的样板代码。**

**worker 侧的接线（p259–260）：**

```typescript
onmessage = command =>
  commandEmitter.emit(
    command.data.type,
    ...command.data.data
  )

// Listen for events issued by the worker, and send them to the main thread
eventEmitter.on('receivedMessage', data =>
  postMessage({type: 'receivedMessage', data})
)
eventEmitter.on('createdThread', data =>
  postMessage({type: 'createdThread', data})
)
// etc.

// Respond to a sendMessageToThread command from the main thread
commandEmitter.on('sendMessageToThread', (threadID, message) =>
  console.log(`OK, I will send a message to threadID ${threadID}`)
)

// Send an event back to the main thread
eventEmitter.emit('createdThread', 123, [456, 789])
```

**主线程侧（p260–261）：**

```typescript
// MainThread.ts
type Commands = {
  sendMessageToThread: [ThreadID, Message]
  createThread: [Participants]
  addUserToThread: [ThreadID, UserID]
  removeUserFromThread: [ThreadID, UserID]
}

type Events = {
  receivedMessage: [ThreadID, UserID, Message]
  createdThread: [ThreadID, Participants]
  addedUserToThread: [ThreadID, UserID]
  removedUserFromThread: [ThreadID, UserID]
}

let commandEmitter = new SafeEmitter
<Commands>()
let eventEmitter = new SafeEmitter
<Events>()

let worker = new Worker('WorkerScript.js')

// Listen for events coming from our worker,
// and re-emit them using our typesafe event emitter
worker.onmessage = event =>
  eventEmitter.emit(
    event.data.type,
    ...event.data.data
  )

// Listen for commands issues by this thread, and send them to our worker
commandEmitter.on('sendMessageToThread', data =>
  worker.postMessage({type: 'sendMessageToThread', data})
)
commandEmitter.on('createThread', data =>
  worker.postMessage({type: 'createThread', data})
)
// etc.

// Do something when the worker tells us a new thread was created
eventEmitter.on('createdThread', (threadID, participants) =>
  console.log('Created a new chat thread!', threadID, participants)
)

// Send a command to our worker
commandEmitter.emit('createThread', [123, 456])
```

> [!note] 结论（p261）
> **就这样！我们为熟悉的 event emitter 抽象创建了一个简单的类型安全包装，可以用于各种场景——从浏览器里的光标事件到跨线程通信，让线程间传递消息变得安全。**
> **这是 TS 里的一个常见模式：即使某个东西是不安全的，你通常也能把它包进一个类型安全的 API。**

> [!tip] 补充建议
> **如果你在自己的代码里用这个模式，可以考虑使用功能更全的 emitter（如 Paolo Fragomeni 的优秀 EventEmitter2），它支持通配符 listener，这样你就不必为每种事件手动加一个 listener。**

#### 8.7.4 Typesafe protocols 类型安全协议（p261）

> [!note] 目标
> 到目前为止我们看了**在两个线程之间来回传消息**。要扩展这个技术、**说"某个特定 command 总是收到某个特定 event 作为响应"**，需要什么？
> **我们来构建一个简单的 call-response 协议，用来把函数求值（function evaluation）搬过线程。我们不能轻易地在线程之间传函数，但可以在 worker 线程里定义函数、把参数发过去，然后把结果发回来。**

**例子：矩阵运算引擎（determinant / dot-product / invert）**

```typescript
type Matrix = number[][]

type MatrixProtocol = {
  determinant: {
    in: [Matrix]
    out: number
  }
  'dot-product': {
    in: [Matrix, Matrix]
    out: Matrix
  }
  invert: {
    in: [Matrix]
    out: Matrix
  }
}
```

> [!note] 设计思路（p262）
> **我们在主线程里定义矩阵，在 worker 里跑所有计算。**
> 再一次，思路是**用一个安全的操作包住一个不安全的操作（从 worker 收发无类型消息）**，**为消费者暴露一个定义良好的、有类型的 API**。
> 在这个朴素实现里：①先定义一个简单的 request-response 协议 `Protocol`，列出 worker 能执行的操作及其期望的输入/输出类型；②然后定义一个泛型函数 `createProtocol`，它接受一个 `Protocol` 和一个 Worker 的文件路径，**返回一个函数，该函数接受该协议里的一个 command，并返回最后一个函数，我们可以调用它来针对一组具体实参真正求值那个 command**。

```typescript
type Protocol = {

  [command: string]: {
    in: unknown[]
    out: unknown
  }
}

function createProtocol<P extends Protocol>(script: string) {

 return <K extends keyof P>(command: K) =>

   (...args: P[K]['in']) =>

    new Promise<P[K]['out']>((resolve, reject) => {

      let worker = new Worker(script)
      worker.onerror = reject
      worker.onmessage = event => resolve(event.data.data)
      worker.postMessage({command, args})
    })
}
```

**五步拆解：**

1. **先定义一个通用的 `Protocol` 类型，它不特定于我们的 `MatrixProtocol`。**
2. **调用 `createProtocol` 时，传入一个 worker 脚本的文件路径，以及一个具体的 `Protocol`。**
3. **`createProtocol` 返回一个匿名函数，我们可以用 command（我们在第 2 步绑定的 Protocol 里的一个 key）来调用它。**
4. **然后用"我们传入的 command 对应的具体 `in` 类型"来调用那个函数。**
5. **这给我们返回一个 Promise，其 resolved 类型是"我们特定协议里为那个 command 定义的具体 `out` 类型"。** **注意我们必须显式给 `Promise` 绑定一个类型参数，否则它会默认为 `{}`。** ← 呼应 4.11.6 的 Promise 坑

```typescript
let runWithMatrixProtocol = createProtocol<MatrixProtocol>(
  'MatrixWorkerScript.js'
)
let parallelDeterminant = runWithMatrixProtocol('determinant')

parallelDeterminant([[1, 2], [3, 4]])
  .then(determinant =>
    console.log(determinant) // -2
  )
```

> [!note] 结论
> **我们把一个完全不安全的东西——线程间的无类型消息传递——抽象成了一个完全类型安全的 request-response 协议。**
> **你能用该协议运行的所有 command 都集中在一处（`MatrixProtocol`），而我们的核心逻辑（`createProtocol`）与具体协议实现（`runWithMatrixProtocol`）分离。**
> **任何时候你需要在两个进程之间通信——无论在同一台机器上、还是网络上多台计算机之间——类型安全协议都是让通信变安全的好工具。**
> **真实应用中你可能会用现成工具：Swagger、gRPC、Thrift 或 GraphQL**（概述见 "Typesafe APIs"）。

> [!warning] 注 6（p267）：这个实现是朴素的
> **因为它每次发出 command 都新建一个 worker；真实世界里你可能想要一个池化机制，保持一个温热的 worker 池，并回收释放的 worker。**

#### 8.7.5 In NodeJS: With Child Processes（p263）

> [!note] NOTE（p264）：跑本节例子前装类型声明
> ```bash
> npm install @types/node --save-dev
> ```

> [!note] 结论
> **NodeJS 里的类型安全并行与浏览器里 Web Worker 线程的做法一样**（见 "Typesafe protocols"）。**虽然消息传递层本身是不安全的，但在它之上构建一个类型安全的 API 很容易。**

```typescript
// MainThread.ts
import {fork} from 'child_process'

let child = fork('./ChildThread.js')


child.on('message', data =>

  console.info('Child process sent a message', data)
)

child.send({type: 'syn', data: [3]})
```

```typescript
// ChildThread.ts
process.on('message', data =>

  console.info('Parent process sent a message', data)
)

process.send({type: 'ack', data: [3]})
```

**要点：**

- **用 NodeJS 的 `fork` API 派生一个新的子进程。**
- **用 `on` API 监听来自子进程的消息。** NodeJS 子进程可能发给父进程的消息有几种，这里我们只关心 `'message'` 消息。
- **用 `send` API 给子进程发消息。**
- **在子线程里，用全局定义的 `process` 上的 `on` API 监听来自父线程的消息，用 `process` 上的 `send` API 给父进程发消息。**
- **因为机制与 Web Workers 如此相似，作者把"实现一个类型安全协议来抽象 NodeJS 里的进程间通信"留作练习。**

### 8.8 Summary（p265）

> [!note] 本章覆盖 + 选型建议
> 从 **JS 的 event loop 基础**开始 → **异步代码的构建块以及如何用 TS 安全表达它们：callbacks、promises、async/await、event emitters** → **多线程（在浏览器与服务端跨线程传消息、构建完整的线程间通信协议）**。
>
> | 场景 | 选什么 |
> |---|---|
> | **简单的异步任务** | **callbacks —— 再直接不过了** |
> | **需要排序和并行化的更复杂任务** | **promises 和 async/await 是你的朋友** |
> | **promise 不够用时**（例如你在**多次**触发一个事件） | **event emitters**，或响应式流库如 **RxJS** |
> | **把这些技术扩展到多线程** | **event emitters、typesafe protocols，或 typesafe APIs**（见 "Typesafe APIs"） |

### 8.9 Exercises（p266）

> [!question] 自测
> 1. **实现一个通用的 `promisify` 函数**：它接受**任何"恰好接受一个参数加一个 callback"的函数**，把它包成一个**返回 promise** 的函数。完成后应该能这样用（先用 `npm install @types/node --save-dev` 装 NodeJS 类型声明）：
> ```typescript
> import {readFile} from 'fs'
>
> let readFilePromise = promisify(readFile)
> readFilePromise('./myfile.ts')
>   .then(result => console.log('success reading file', result.toString()))
>   .catch(error => console.error('error reading file', error))
> ```
> 2. 在 "Typesafe protocols" 一节我们推导了**类型安全矩阵运算协议的一半（运行在主线程的那一半）**。请**实现运行在 Web Worker 线程里的另一半**。
> 3. **用映射类型**（如 "In the Browser: With Web Workers" 那样）**为 NodeJS 的 `child_process` 实现一个类型安全的消息传递协议。**

> [!note] 第 8 章脚注拾遗（p266–267）
> - 注 1：你**可以**创建原生异步 API——**如果你 fork 你的浏览器平台，或写一个 C++ NodeJS 扩展**。
> - 注 2：**眼尖的读者会注意到这个 API 与我们在 "The Option Type" 里开发的 `flatMap` API 有多么相似。这种相似不是偶然！Promise 和 Option 都受到函数式语言 Haskell 发扬的 Monad 设计模式的启发。**
> - 注 3：**Observable 是响应式编程"对随时间变化的值做事情"的基本构建块。目前有一个进行中的提案要标准化 Observable。等该提案被 JS 引擎更广泛采用后，本书未来版本会深入讲 Observable。**
> - 注 4：`postMessage` 可以传几乎任何类型的数据，**除了函数、error、DOM 节点、属性描述符、getter 和 setter、以及原型方法和属性**。详见 HTML5 规范。
> - 注 5：**你也可以用 Transferable API 以引用方式在线程间传递某些类型的数据（如 `ArrayBuffer`）。** 本节不使用 Transferable 显式跨线程转移对象所有权，**但那是实现细节**；**从类型安全的角度看，方法是完全相同的。**

---

## 第 9 章 Frontend and Backend Frameworks（p268）

> [!abstract] 本章主线
> **虽然你可以从零构建应用的每一部分——服务端的网络层与数据库层、前端的 UI 框架与状态管理方案——但你大概不该这么做。** 细节很难做对，而幸运的是，**前端和后端许多难题已经被其他工程师解决了**。
> **本章讲客户端和服务端上解决常见问题的一些最流行工具和框架：每个框架用来干什么，以及如何安全地把它集成进你的 TypeScript 应用。**

### 9.1 Frontend Frameworks（p268）

> [!note] TS 与前端的契合
> **TypeScript 是前端应用世界的天然之选。凭借对 JSX 的丰富支持、以及安全建模可变性的能力，TS 给你的应用带来结构与安全，让你在前端开发这个快节奏环境里更容易写出正确、可维护的代码。**

> [!note] 开启 DOM 类型声明
> ```json
> {
>   "compilerOptions": {
>     "lib": ["dom", "es2015"]
>   }
> }
> ```
> **这会告诉 TypeScript 在 typecheck 你的代码时包含 `lib.dom.d.ts`——它内建的浏览器与 DOM 类型声明。**

> [!warning] NOTE（p269）：`lib` 选项只做类型声明，不做运行时
> **`lib` 这个 tsconfig.json 选项只是告诉 TS 在处理项目代码时包含一组特定类型声明；它不会 emit 任何额外代码、也不会生成任何运行时存在的 JavaScript。**
> **例如，它不会让 DOM 在 NodeJS 环境里神奇地工作**（**你的代码能编译，但运行时会失败**）——**确保类型声明与你的 JS 环境在运行时真正支持的东西相匹配，是你自己的责任。** 详见 "Building Your TypeScript Project"。

```typescript
// Read properties from the global window object
let model = {
  url: window.location.href
}

// Create an <input /> element
let input = document.createElement('input')

// Give it some CSS classes
input.classList.add('Input', 'URLInput')

// When the user types, update the model
input.addEventListener('change', () =>
  model.url = input.value.toUpperCase()
)

// Inject the <input /> into the DOM
document.body.appendChild(input)
```

```typescript
document.querySelector('.Element').value // Error TS2339: Property 'value' does
                                         // not exist on type 'Element'.
```

> [!note] 报错原因
> **TypeScript 会抛错，因为 `querySelector` 的返回类型是可空的（nullable）。**

> [!note] 何时需要框架（p270）
> **对于简单的前端应用，这些底层 DOM API 已经足够**，能给你在浏览器里做安全、类型引导的编程所需的东西。
> **但大多数真实世界的前端应用会用一个框架来抽象掉 DOM 渲染与重渲染、数据绑定、以及事件的工作方式。**

### 9.2 React（p270）

> [!note] 为什么 React 安全
> **React 之所以如此安全，是因为 React 组件——React 应用的基本构建块——既在 TypeScript 里定义、也在 TypeScript 里消费。这个性质在前端框架中很难得，意味着组件定义和消费者都会被 typecheck。**
> **你可以用类型说"这个组件接受一个 user ID 和一个 color"或"这个组件只能有列表项作为 children"。这些约束由 TS 强制执行，验证你的组件确实言行一致。**
> **这种围绕组件定义与消费者（前端应用的视图层）的安全性是杀手级的。视图历来是拼写错误、漏属性、参数类型写错、元素嵌套不当让程序员集体掉头发、愤怒地刷新浏览器的地方。你开始用 TypeScript 和 React 给你的视图定型的那一天，就是你和你的团队在前端生产力翻倍的那一天。**

#### 9.2.1 A JSX primer（p271）

> [!note] 定义
> **使用 React 时，你用一种叫 JSX（JavaScript XML）的特殊 DSL 定义视图，把它直接嵌进你的 JavaScript 代码。它看起来有点像你 JS 里的 HTML。然后你把 JS 通过一个 JSX 编译器跑一遍，编译器把那种古怪的 JSX 语法重写成普通 JS 函数调用。**

**编译前（JSX）：**

```jsx
<ul class='list'>
  <li>Homemade granola with yogurt</li>
  <li>Fantastic french toast with fruit</li>
  <li>Tortilla Española with salad</li>
</ul>
```

**编译后（经 Babel 的 transform-react-jsx 插件）：**

```javascript
React.createElement(
  'ul',
  {'class': 'list'},
  React.createElement(
    'li',
    null,
    'Homemade granola with yogurt'
  ),
  React.createElement(
    'li',
    null,
    'Fantastic French toast with fruit'
  ),
  React.createElement(
    'li',
    null,
    'Tortilla Española with salad'
  )
);
```

> [!note] TSC FLAG: esModuleInterop（p272）
> **因为 JSX 编译成对 `React.createElement` 的调用，务必在你用 JSX 的每个文件里 import React 库，以便作用域里有一个名为 `React` 的变量：**
> ```typescript
> import React from 'react'
> ```
> **别担心——如果你忘了，TS 会警告你：**
> ```typescript
> <ul /> // Error TS2304: Cannot find name 'React'.
> ```
> **另外注意我在 tsconfig.json 里设了 `{"esModuleInterop": true}` 以支持不用通配符（`*`）import 就导入 React。如果你跟着做，要么开 `esModuleInterop`，要么改用通配符 import：**
> ```typescript
> import * as React from 'react'
> ```

> [!note] JSX 的好处
> **JSX 的好处是你可以写看起来很像普通 HTML 的东西，然后自动编译成对 JS 引擎友好的格式。** 作为工程师你只需要用熟悉的高层声明式 DSL，不必处理实现细节。
> **你不需要 JSX 就能用 React**（直接写那段编译后的代码也能正常工作），**也可以不用 React 就用 JSX**（JSX 标签编译成的那个具体函数调用——上例中的 `React.createElement`——是可配置的）；**但 React 与 JSX 的组合是魔法级的，让写视图真的很有趣、而且真的非常安全。**

#### 9.2.2 TSX = JSX + TypeScript（p272）

> [!note] 文件扩展名与开启方式
> **含 JSX 的文件用 `.jsx` 扩展名。含 JSX 的 TypeScript 文件用 `.tsx` 扩展名。**
> **TSX 之于 JSX，正如 TypeScript 之于 JavaScript——一个编译期的安全与辅助层。**
> ```json
> {
>   "compilerOptions": {
>     "jsx": "react"
>   }
> }
> ```

> [!note] `jsx` 指令的三种模式（本书写作时）
>
> | 模式 | 行为 |
> |---|---|
> | **`react`** | **用 JSX pragma（默认 `React.createElement`）把 JSX 编译成 `.js` 文件** |
> | **`react-native`** | **保留 JSX 不编译，但 emit 一个 `.js` 扩展名的文件** |
> | **`preserve`** | **typecheck JSX 但不把它编译掉，emit 一个 `.jsx` 扩展名的文件** |

> [!note] 底层机制（p273）
> **在底层，TS 暴露了几个 hook，以可插拔的方式给 TSX 定型。这些是 `global.JSX` 命名空间上的特殊类型，TS 把它们当作你整个程序里 TSX 类型的真值来源（source of truth）。**
> **如果你只是用 React，不需要走到那么底层；但如果你在构建自己的、使用 TSX 的 TypeScript 库（且不用 React）——或者你好奇 React 的类型声明是怎么做的——去看附录 G。**

#### 9.2.3 Using TSX with React（p273）

> [!note] 两种组件
> **React 让我们声明两种组件：函数组件（function components）和类组件（class components）。两种都接受一些 properties 并渲染一些 TSX。从消费者视角看，它们是相同的。**

**函数组件（p274）：**

```typescript
import React from 'react'


type Props = {

  isDisabled?: boolean
  size: 'Big' | 'Small'
  text: string
  onClick(event: React.MouseEvent<HTMLButtonElement>): void

}

export function FancyButton(props: Props) {

  const [toggled, setToggled] = React.useState(false)

  return <button
    className={'Size-' + props.size}
    disabled={props.isDisabled || false}
    onClick={event => {
      setToggled(!toggled)
      props.onClick(event)
    }}
  >{props.text}</button>
}

let button = <FancyButton

  size='Big'
  text='Sign Up Now'
  onClick={() => console.log('Clicked!')}
/>
```

**六条要点：**

1. **我们必须把 `React` 变量引入当前作用域才能在 React 里使用 TSX。** 因为 **TSX 被编译成对 `React.createElement` 的调用**，意味着**我们需要 import React 以便它在运行时有定义**。
2. **先声明我们可以传给 `FancyButton` 组件的特定 props 集合。`Props` 总是一个对象类型，按约定命名为 `Props`。** 本例中 **`isDisabled` 是可选的，其余 props 都是必填的**。
3. **React 有自己的一套 DOM 事件包装类型。使用 React 事件时，务必用 React 的事件类型而不是常规的 DOM 事件类型。**
4. **函数组件就是一个普通函数，最多有一个参数（props 对象），并返回一个 React 可渲染的类型。** **React 很宽松，能渲染很广的类型：TSX、string、number、boolean、null 和 undefined。**
5. **我们用 React 的 `useState` hook 为函数组件声明局部 state。** **`useState` 是 React 里少数几个可用 hook 之一，你可以组合它们来创建自己的自定义 hook。**
   **注意：因为我们给 `useState` 传了初始值 `false`，TS 能推断出这块 state 是 boolean；如果我们用了 TS 推断不出来的类型——例如数组——我们就得显式绑定类型（例如 `useState<number[]>([])`）。**
6. **我们用 TSX 语法创建 `FancyButton` 的一个实例。`<FancyButton />` 语法几乎等同于调用 `FancyButton`，但它让 React 替我们管理 `FancyButton` 的生命周期。**

> [!note] TypeScript 强制检查三件事（p275）
> 1. **JSX 是良构的（well formed）**：标签闭合、正确嵌套、标签名没拼错。
> 2. **实例化 `<FancyButton />` 时传入所有必填 props（外加任何可选 props）**，且 **props 的类型都正确**。
> 3. **不传任何多余 props 给 `FancyButton`**，只传它要求的那些。

**类组件（p275–276）：**

```typescript
import React from 'react'

import {FancyButton} from './FancyButton'

type Props = {

  firstName: string
  userId: string
}

type State = {

  isLoading: boolean
}

class SignupForm extends React.Component<Props, State> {

  state = {

    isLoading: false
  }
  render() {

    return <>

      <h2>Sign up for a 7-day supply of our tasty
          toothpaste now, {this.props.firstName}.</h2>
      <FancyButton
        isDisabled={this.state.isLoading}
        size='Big'
        text='Sign Up Now'
        onClick={this.signUp}
      />
    </>
  }
  private signUp = async () => {

    this.setState({isLoading: true})
    try {
      await fetch('/api/signup?userId=' + this.props.userId)
    } finally {
      this.setState({isLoading: false})
    }
  }
}

let form = <SignupForm firstName='Albert' userId='13ab9g3' />
```

**要点：**

1. 同样要 **import React** 把它带进作用域。
2. 同样声明 **`Props`** 类型，定义创建 `<SignupForm />` 实例时要传入什么数据。
3. **声明 `State` 类型**来建模组件的局部 state。
4. **声明类组件：extends `React.Component` 基类。**
5. **用属性初始化器（property initializer）为局部 state 声明默认值。**
6. **和函数组件一样，类组件的 `render` 方法返回 React 可渲染的东西**：TSX、string、number、boolean、null 或 undefined。
7. **TSX 支持用特殊的 `<>...</>` 语法写 fragment（片段）。** **fragment 是一个无名的 TSX 元素，用来包裹其他 TSX，是在"你需要返回单个 TSX 元素"的地方避免渲染多余 DOM 元素的方式。** 例如 React 组件的 `render` 方法需要返回单个 TSX 元素；为此我们可以用 `<div>` 或任何其他元素包住代码，**但那会在渲染时带来不必要的开销**。
8. **我们用箭头函数定义 `signUp`，以确保函数里的 `this` 不会被重新绑定。**
9. **最后实例化 `SignupForm`。** 和实例化函数组件时一样，**我们也可以直接用 `new SignupForm({firstName: 'Albert', userId: '13ab9g3'})` 来 new 它**，**但那意味着 React 无法替我们管理该 `SignupForm` 实例的生命周期。**

> [!note] TS 帮我们验证什么（p277）
> 注意本例中**我们把基于值的组件（`FancyButton`、`SignupForm`）和内在（intrinsic）组件（`section`、`h2`）混着用**。我们让 TS 去验证：
> - **所有必填 state 字段都在 state 初始化器或构造函数里被定义了；**
> - **我们在 props 和 state 上访问的任何东西确实存在，且类型是我们以为的那个；**
> - **我们不直接写 `this.state`**（因为在 React 里 state 更新必须走 `setState` API）；
> - **调用 `render` 确实返回了某种 JSX。**

> [!note] NOTE（p277）：不需要 PropTypes
> **我们没有使用 React 的 PropTypes 特性**（一种在运行时声明和检查 props 类型的方式）。**因为 TS 已经在编译期替我们检查类型了，我们不需要再做一遍。**

### 9.3 Angular 6/7（p278）

> [!note] 由 Shyam Seshadri 贡献

> [!note] 定位
> **Angular 是比 React 更全功能（fully featured）的前端框架**，**不仅支持渲染视图，还支持发送和管理网络请求、路由、以及依赖注入**。
> **它是从零开始为与 TypeScript 配合而构建的（事实上，框架本身就是用 TypeScript 写的！）**。
> **Angular 工作方式的核心是 Angular CLI 里内建的 Ahead-of-Time（AoT）编译器**：**它抓取你用 TypeScript 标注给出的类型信息，并用这些信息把你的代码编译成普通 JavaScript。**
> **Angular 不是直接调用 TypeScript，而是在最终委托给 TypeScript 编译成 JavaScript 之前，对你的代码应用一大堆优化和变换。**

**脚手架：**

```bash
npm install @angular/cli --global
ng new my-angular-app
```

#### 9.3.1 Components（p279）

> [!note] Angular 组件由几个文件组成
> 1. **一个 template（模板）**，描述组件渲染的 DOM
> 2. **一组 CSS 样式**
> 3. **一个组件类**——一个 TypeScript 类，决定你组件的业务逻辑

```typescript
import {Component, OnInit} from '@angular/core'

@Component({
  selector: 'simple-message',
  styleUrls: ['./simple-message.component.css'],
  templateUrl: './simple-message.component.html'
})
export class SimpleMessageComponent implements OnInit {
  message: string
  ngOnInit() {
    this.message = 'No messages, yet'
  }
}
```

> [!note] Angular 如何 leverage TypeScript（p279–280）
> 1. **Angular 的生命周期 hook 以 TypeScript 接口的形式提供**——**只需声明你 implements 哪些（`ngOnChanges`、`ngOnInit` 等）。TS 然后强制你实现符合你想要的生命周期 hook 的方法。** 本例中我们 implements 了 `OnInit` 接口，它要求我们实现 `ngOnInit` 方法。
> 2. **Angular 大量使用 TypeScript 装饰器（见 "Decorators"）来声明与你的 Angular 组件、服务、模块相关的 metadata。** 本例中我们用 **`selector`** 声明别人如何消费我们的组件，用 **`templateUrls`** 和 **`styleUrl`** 把一个 HTML 模板和 CSS 样式表链接到我们的组件。

> [!note] TSC FLAG: fullTemplateTypeCheck（p280）
> **要开启你的 Angular 模板的 typechecking（你应该开！），务必在 tsconfig.json 里 enable `fullTemplateTypeCheck`：**
> ```json
> {
>   "angularCompilerOptions": {
>     "fullTemplateTypeCheck": true
>   }
> }
> ```
> **注意 `angularCompilerOptions` 不是给 TSC 指定选项，而是定义 Angular AoT 编译器特有的编译 flag。**

#### 9.3.2 Services（p280）

> [!note] 依赖注入（DI）
> **Angular 自带一个内建的依赖注入器（dependency injector）**——**框架负责实例化服务、并把它们作为参数传给依赖它们的组件和服务**。这让**实例化和测试服务与组件更容易**。

```typescript
import {Component, OnInit} from '@angular/core'
import {MessageService} from '../services/message.service'

@Component({
  selector: 'simple-message',
  templateUrl: './simple-message.component.html',
  styleUrls: ['./simple-message.component.css']
})
export class SimpleMessageComponent implements OnInit {
  message: string
  constructor(
    private messageService: MessageService
  ) {}
  ngOnInit() {
    this.messageService.getMessage().subscribe(response =>
      this.message = response.message
    )
  }
}
```

> [!note] AoT 编译器如何做 DI（p281）
> **Angular 的 AoT 编译器查看你组件的构造函数接受哪些参数，抽出它们的类型（如 `MessageService`），然后在相关依赖注入器的依赖映射里搜索该具体类型的依赖。如果那个依赖还没被实例化，它就实例化它（new 它），并把它传进 `SimpleMessageComponent` 实例的构造函数。**
> **所有这些 DI 的东西相当复杂，但随着应用成长、你可能有多个依赖要按应用配置方式选择**（如 `ProductionAPIService` vs `DevelopmentAPIService`）**或测试时**（`MockAPIService`）**会很方便。**

```typescript
import {Injectable} from '@angular/core'
import {HttpClient} from '@angular/common/http'

@Injectable({
  providedIn: 'root'
})
export class MessageService {
  constructor(private http: HttpClient) {}
  getMessage() {
    return this.http.get('/api/message')
  }
}
```

> [!note] 服务定义（p281–282）
> **每当我们在 Angular 里创建一个服务，我们同样用 TypeScript 装饰器把它注册为 `Injectable`，并定义它是在应用的 root 级别提供、还是在某个子模块里提供。**
> 本例中我们注册了 `MessageService`，**允许我们在应用的任何地方注入它。在任何组件或服务的构造函数里，我们只要"要"一个 `MessageService`，Angular 就会魔法般地负责把它传进来。**

### 9.4 Typesafe APIs（p282）

> [!note] 由 Nick Nance 贡献

> [!note] 问题定义
> **不管你选哪个前端和后端框架，你都需要一种跨机器安全通信的方式**——**从客户端到服务端、服务端到客户端、服务端到服务端、以及客户端到客户端**。
> **我们要解决的问题是：虽然我们的客户端和服务端可能 100% 类型安全——安全的堡垒——但某个时刻它们需要通过无类型的网络协议（HTTP、TCP，或其他基于 socket 的协议）互相通信。我们怎么让这种通信类型安全？**

**自己造一个的起点（p282–283）：**

```typescript
type Request =
  | {entity: 'user', data: User}
  | {entity: 'location', data: Location}

// client.ts
async function get<R extends Request>(entity: R['entity']): Promise<R['data']>
{
  let res = await fetch(`/api/${entity}`)
  let json = await res.json()
  if (!json) {
    throw ReferenceError('Empty response')
  }
  return json
}

// app.ts
async function startApp() {
  let user = await get('user')  // User
}
```

> [!question] 但这个方案会在什么时候崩？（p283）
> **如果你的服务端不是用 TypeScript 写的呢？或者你无法在客户端和服务端之间共享 `Request` 类型（导致两者随时间失同步）呢？或者你不用 REST（也许你用 GraphQL）呢？或者你还要支持其他客户端，比如 iOS 上的 Swift 客户端或 Android 上的 Java 客户端呢？**

> [!note] 答案：typed, code-generated APIs
> 它们有很多种类，**每种都有多种语言（包括 TypeScript）可用的库**：
>
> | 工具 | 用途 |
> |---|---|
> | **Swagger** | RESTful APIs |
> | **Apollo 和 Relay** | GraphQL |
> | **gRPC 和 Apache Thrift** | RPC |
>
> **这些工具依赖一个服务端与客户端共享的单一真值来源**——**Swagger 的 data models、Apollo 的 GraphQL schemas、gRPC 的 Protocol Buffers**——**然后被编译成你所用语言的语言特定绑定（我们这里是 TypeScript）。**
> **正是这种代码生成防止了你的客户端和服务端（或多个客户端）彼此失同步**——**因为每个平台共享同一个 schema，你就不会遇到"你更新了 iOS app 以支持某个字段，却忘了点 Merge 合并那个添加服务端支持的 PR"这种情况。**

### 9.5 Backend Frameworks（p284）

> [!note] 问题：裸 SQL / API 调用本质上是无类型的
> ```typescript
> // PostgreSQL, using node-postgres
> let client = new Client
> let res = await client.query(
>   'SELECT name FROM users where id = $1',
>   [739311]
> ) // any
>
> // MongoDB, using node-mongodb-native
> db.collection('users')
>   .find({id: 739311})
>   .toArray((err, user) =>
>     // user is any
>   )
> ```

**手动标注能去掉大部分 `any`：**

```typescript
db.collection('users')
  .find({id: 739311})
  .toArray((err, user: User) =>
    // user is any
  )
```

> [!warning] 但仍然不够
> **裸 SQL API 仍然相当底层，用错类型、或忘了类型而意外得到 `any` 仍然很容易。**

> [!note] 解法：**ORM（对象关系映射器）**
> **ORM 从你的数据库 schema 生成代码，给你高层的 API 来表达查询、更新、删除等。在静态类型语言里，这些 API 是类型安全的，所以你不必担心正确地标注类型和手动绑定泛型类型参数。**
> **从 TypeScript 访问数据库时，考虑使用 ORM。本书写作时，Umed Khudoiberdiev 的优秀 TypeORM 是最完整的 TypeScript ORM，支持 MySQL、PostgreSQL、Microsoft SQL Server、Oracle，甚至 MongoDB。**
> ```typescript
> let user = await UserRepository
>   .findOne({id: 739311}) // User | undefined
> ```
> **注意这个高层 API 既安全（它防止 SQL 注入攻击之类的事）、又默认类型安全（我们知道 `findOne` 返回什么类型，不必手动标注）。**
> **处理数据库时始终使用 ORM——它更方便，而且能让你免于凌晨四点被叫醒……**（作者的长段吐槽：因为 `saleAmount` 字段是 null——你前一晚把它改成了 `orderAmount`，你同事替你跑了数据库迁移，然后午夜前后你的 PR 失败了但迁移却成功了，你在纽约的销售团队醒来发现所有客户的订单金额恰好是 null 美元。作者说"这事发生在我……一个朋友身上"。）

### 9.6 Summary（p286）

> [!note] 本章覆盖
> **直接操作 DOM；使用 React 和 Angular；用 Swagger、gRPC、GraphQL 等工具给你的 API 加类型安全；用 TypeORM 安全地与数据库交互。**
>
> **JavaScript 框架变化极快——等你读到这时，这里描述的具体 API 和框架可能已经在成为博物馆展品的路上了。**
> **用你新获得的"类型安全框架解决什么问题"的直觉，去识别那些可以借他人之力让你的代码更安全、更抽象、更模块化的地方。**
> **本章要带走的 big idea 不是"2019 年最好的框架是哪个"，而是"哪一类问题可以靠框架解决得更好"。**
> **有了类型安全的 UI 代码 + 有类型的 API 层 + 类型安全的后端三件套，你可以从应用中消灭整类 bug，并因此睡得更好。**

---

## 第 10 章 Namespaces.Modules（p287）

> [!abstract] 本章主线
> **写程序时你可以在多个层次上表达封装**：最底层，**函数封装行为，对象和列表等数据结构封装数据**；你可能**把函数和数据分组进类，或作为带独立 database/store 的命名空间化工具函数保持分离**；**每个文件一个类或一组工具函数是典型做法**；再往上，你可能**把几个类或工具函数组成一个 package，发布到 NPM**。
>
> [!warning] 谈模块时必须区分三件事（p287）
>
> | 角色 | 谁在做 |
> |---|---|
> | **编译器（TSC）如何 resolve 模块** | TypeScript |
> | **构建系统（Webpack、Gulp 等）如何 resolve 模块** | 你的 bundler |
> | **模块在运行时如何真正被加载进应用**（`<script />` 标签、SystemJS 等） | 运行时 loader |
>
> **在 JS 世界里通常有各自独立的程序做这三件事，这可能让模块难以推理。CommonJS 和 ES2015 模块标准让这三个程序更容易互操作，而像 Webpack 这样强大的打包器帮助抽象掉底层发生的三种解析。**
>
> **本章聚焦三者中的第一个：TypeScript 如何 resolve 和编译模块。** 构建系统和运行时 loader 如何处理模块留给第 12 章。本章要谈：
> ①**命名空间化和模块化代码的不同方式** ②**导入和导出代码的不同方式** ③**这些做法随代码库增长如何扩展** ④**module mode 与 script mode** ⑤**什么是声明合并、以及你能拿它做什么**

### 10.1 A Brief History of JavaScript Modules（p288）

> [!note] 1995：JavaScript 不支持任何模块系统
> **没有模块，一切都在全局命名空间里声明**，这让构建和扩展应用非常困难。**你很快就会用完变量名、并遇到变量名冲突；而且不暴露每个模块的显式 API，就很难知道模块的哪些部分是你该用的、哪些是私有实现细节。**

**模拟模块的两种土办法：**

```typescript
window.emailListModule = {
  renderList() {}
  // ...
}

window.emailComposerModule = {
  renderComposer() {}
  // ...
}

window.appModule = {
  renderApp() {
    window.emailListModule.renderList()
    window.emailComposerModule.renderComposer()
  }
}
```

> [!note] 用对象或 IIFE 模拟模块，赋给全局 `window`，让它们对应用里的其他模块（以及同一网页上托管的其他应用）可用。

> [!note] 为什么需要懒加载（p289）
> **因为加载和运行 JS 会阻塞浏览器的 UI，随着 web 应用增长、包含越来越多代码，用户的浏览器会越来越慢。** 因此聪明的程序员开始**在页面加载后动态加载 JS**，而不是一次性全加载。
> **在 JavaScript 首次发布近 10 年后，Dojo（Alex Russell, 2004）、YUI（Thomas Sha, 2005）和 LABjs（Kyle Simpson, 2009）发布了模块加载器**——**在初始页面加载发生之后，惰性（且常常异步）加载 JS 代码的方式。**
>
> **惰性和异步模块加载意味着三件事：**
> 1. **模块需要被良好封装**——否则在依赖流式传入时页面可能是坏的。
> 2. **模块之间的依赖需要显式**——否则我们不知道哪些模块需要加载、以什么顺序。
> 3. **每个模块在应用内需要一个唯一标识符**——否则没有可靠的方式指定哪些模块需要被加载。

```javascript
$LAB
  .script('/emailBaseModule.js').wait()
  .script('/emailListModule.js')
  .script('/emailComposerModule.js')
```

> [!note] 2009：NodeJS（Ryan Dahl）与 CommonJS
> **NodeJS 的创造者从 JS 的成长阵痛和其他语言里吸取教训，决定把模块系统直接建进平台。像任何好的模块系统一样，它需要满足与 LABjs 和 YUI 加载器相同的三条标准。NodeJS 用 CommonJS 模块标准做到了：**
> ```javascript
> // emailBaseModule.js
> var emailList = require('emailListModule')
> var emailComposer = require('emailComposerModule')
>
> module.exports.renderBase = function() {
>   // ...
> }
> ```

> [!note] 2008：AMD（James Burke），由 Dojo 和 RequireJS 推动
> **在 Web 端，AMD 模块标准正在起飞。它支持等价的功能集，并自带构建系统来打包 JS 代码：**
> ```javascript
> define('emailBaseModule',
>   ['require', 'exports', 'emailListModule', 'emailComposerModule'],
>   function(require, exports, emailListModule, emailComposerModule) {
>     exports.renderBase = function() {
>       // ...
>     }
>   }
> )
> ```

> [!note] 2011：Browserify（James Halliday）
> **让前端工程师也能在前端使用 CommonJS。CommonJS 成为模块打包和 import/export 语法的事实标准。**

> [!warning] CommonJS 的几个问题（p290）
> 1. **`require` 调用必然是同步的。**
> 2. **CommonJS 的模块解析算法不适合在 Web 上使用。**
> 3. **使用它的代码在某些情况下无法被静态分析**（**作为 TypeScript 程序员，这条应该让你竖起耳朵**）——因为 **`module.exports` 可以出现在任何地方**（**甚至在永远不会被真正执行到的死代码分支里**），**而 `require` 调用可以出现在任何地方并包含任意字符串和表达式**，这使得**静态链接 JS 程序、并验证所有被引用的文件真的存在且导出了它们声称导出的东西变得不可能**。

> [!note] ES2015（ECMAScript 第六版）引入了新的 import/export 标准
> **语法干净且可静态分析：**
> ```javascript
> // emailBaseModule.js
> import emailList from 'emailListModule'
> import emailComposer from 'emailComposerModule'
>
> export function renderBase() {
>   // ...
> }
> ```
> **这是我们今天在 JS 和 TS 代码里使用的标准。**
> **但在本书写作时，该标准尚未被每个 JS 运行时原生支持，所以我们必须把它编译成受支持的格式**（**NodeJS 环境用 CommonJS；浏览器环境用 globals 或某种模块可加载格式**）。
>
> **TypeScript 给我们几种消费和导出模块中代码的方式：用全局声明、用标准 ES2015 import/export、以及从 CommonJS 模块做向后兼容的导入。**
> **在此之上，TSC 的构建系统让我们能为各种环境编译模块：globals、ES2015、CommonJS、AMD、SystemJS 或 UMD**（**CommonJS、AMD 和 globals 的混合——用消费者环境中恰好可用的那个**）。

### 10.2 `import`, `export`（p291）

> [!tip] 强建议
> **除非你正被狼追，否则你应该在 TypeScript 代码里使用 ES2015 的 import 和 export，而不是用 CommonJS、global 或 namespaced 模块。** 它们看起来就和普通老 JavaScript 一样：

```typescript
// a.ts
export function foo() {}
export function bar() {}

// b.ts
import {foo, bar} from './a'
foo()
export let result = bar()
```

**默认导出：**

```typescript
// c.ts
export default function meow(loudness: number) {}

// d.ts
import meow from './c' // Note the lack of {curlies}
meow(11)
```

**通配符导入（`*`）：**

```typescript
// e.ts
import * as a from './a'
a.foo()
a.bar()
```

**重新导出（部分或全部）：**

```typescript
// f.ts
export * from './a'
export {result} from './b'
export meow from './c'
```

> [!note] 类型与值可以同名导出（p292，重要）
> **因为我们在写 TypeScript 而不是 JavaScript，我们当然也能导出类型和接口，以及值。**
> **又因为类型和值活在不同的命名空间，导出两个同名东西——一个在值层面、一个在类型层面——是完全没问题的。**
> **像任何其他代码一样，TS 会在你真正使用时推断你指的是类型还是值：**
> ```typescript
> // g.ts
> export let X = 3
> export type X = {y: string}
>
> // h.ts
> import {X} from './g'
>
> let a = X + 1         // X refers to the value X
> let b: X = {y: 'z'}   // X refers to the type X
> ```

> [!note] 模块路径 = 文件系统上的文件名（p293）
> **这把模块与它们在文件系统中的布局耦合起来，但对模块加载器来说是个重要特性——它们需要知道该布局才能把模块名解析成文件。**

### 10.3 Dynamic Imports（p293）

> [!note] 动机
> **随着应用变大，它的初始渲染时间会越来越差。** **这对前端应用尤其成问题（网络可能是瓶颈），但也适用于后端应用——你在顶层 import 越多代码，启动耗时越长**（那些代码需要从文件系统加载、解析、编译、求值，**同时阻塞其他代码运行**）。

> [!note] 解法 1：code splitting（代码分割）
> **在前端，处理这个问题的一个办法（除了写更少的代码！）是代码分割：把你的代码切块成一批生成的 JS 文件，而不是把所有东西塞进一个大文件。**
> **有了分割，你就获得了并行加载多个 chunk 的好处，这缓和了大型网络请求的代价。**

> [!info] 建议复习原书图表：第 293 页 - 图 10-1 Network waterfall for JavaScript loaded from facebook.com
> 一句话概括：展示 facebook.com 加载 JS 的网络瀑布图；
> 核心结论是**真实大型应用把 JS 切成多个并行加载的 chunk，而不是单个大文件**——这就是 code splitting 的实际效果。

> [!note] 解法 2：lazy-load（按需懒加载 chunk）
> **真正大型的前端应用（如 Facebook 和 Google 的那些）理所当然地使用这类优化。没有它，客户端可能在初始页面加载时就加载几个 GB 的 JS 代码，那可能要几分钟甚至几小时**（更不用说人们收到手机账单后大概会停止使用那些服务）。
> **懒加载还有其他用途。** 例如：流行的日期处理库 **Moment.js** 带有支持世界各地每种日期格式的包，按 locale 切分。**每个包大约 3 KB。** **为每个用户加载所有这些 locale 可能是无法接受的性能与带宽损失**；相反，你可能想**检测用户的 locale，然后只加载相关的日期包**。
> **LABjs 及其同辈引入了"在真正需要时懒加载代码"的概念，这个概念在 dynamic imports 中被正式化。**

### 10.4 Using CommonJS and AMD Code（p295）

> [!note] 消费 CommonJS / AMD 模块的方式
> 直接像 ES2015 模块一样 `import` 具名导出即可：
> ```typescript
> import {something} from './a/legacy/commonjs/module'
> ```

> [!warning] CommonJS default export 与 ES2015 default import 默认不互通
> 要用 default 导出，必须写成通配符导入：
> ```typescript
> import * as fs from 'fs'
> fs.readFile('some/file.txt')
> ```
> 想写得更顺，就在 **tsconfig** 里打开 `{"esModuleInterop": true}`，之后可以省掉通配符：
> ```typescript
> import fs from 'fs'
> fs.readFile('some/file.txt')
> ```

> [!warning] 能编译 ≠ 运行时能跑（p296）
> 无论用 `import/export`、CommonJS、AMD、UMD 还是 browser globals，**你的模块打包器（bundler）和模块加载器（loader）都必须知道那个格式**，才能在编译时正确打包/切分代码、在运行时正确加载。详见第 12 章。

### 10.5 Module Mode Versus Script Mode（p295）

> [!abstract] 判定启发式只有一条（p296）
> **TS 以两种模式之一解析每个 `.ts` 文件：module mode 或 script mode。它依据一个启发式来决定：你的文件有没有任何 `import` 或 `export`？有 → module mode；没有 → script mode。**

| 维度 | Module mode | Script mode |
|---|---|---|
| 取用其他文件代码 | `import` / `import()` | 无需 import，顶层变量直接全局可见 |
| 暴露给其他文件 | `export` | 顶层声明自动共享 |
| 第三方 UMD 全局导出 | **必须先 import，不能直接用** | **可不 import 直接消费** |
| 典型用途 | 绝大多数真实代码 | ① 快速原型（配合 `{"module": "none"}`，以裸 `<script />` 引入）② 编写类型声明（见 Ch11「Type Declarations」） |

> [!tip] 结论
> **几乎总是应该坚持 module mode**，而只要你写出真正会 import/export 的代码，TS 会自动为你选它。

### 10.6 Namespaces（p297）

> [!note] 定位
> `namespace` 关键字是 TS 提供的另一种封装代码的方式，**对 Java / C# / C++ / PHP / Python 程序员会很眼熟**。

> [!warning] 易错点：不要默认用 namespace（p297）
> **虽然 TS 支持 namespace，但它不是封装代码的首选方式；如果你不确定用 namespace 还是 module，选 module。**

> [!note] namespace 的抽象层次
> 它**屏蔽了文件在文件系统里如何排布的细节**——你不必知道 `.mine` 函数躺在 `schemes/scams/bitcoin/apps` 目录里，而可以用 `Schemes.Scams.Bitcoin.Apps.mine` 这样的短命名空间访问。

基础示例（p297）：

```typescript
// Get.ts
namespace Network {
  export function get<T>(url: string): Promise<T> {
    // ...
  }
}

// App.ts
namespace App {
  Network.get<GitRepo>('https://api.github.com/repos/Microsoft/typescript')
}
```

> [!note] 规则
> **namespace 必须有名字（如 `Network`），可导出函数、变量、类型、interface 或其他 namespace。** **块内没有显式 export 的代码对该块私有。**

#### 10.6.1 嵌套 namespace（p298）

```typescript
namespace Network {
  export namespace HTTP {
    export function get <T>(url: string): Promise
<T> {
      // ...
    }
  }
  export namespace TCP {
    listenOn(port: number): Connection {
      //...
    }
    // ...
  }
  export namespace UDP {
    // ...
  }
  export namespace IP {
    // ...
  }
}
```

因为 namespace 能导出 namespace，可轻松建模嵌套结构；之后从任意文件都能调用 `Network.HTTP.get`、`Network.TCP.listenOn`。

> [!note] 跨文件合并
> **和 interface 一样，namespace 可以被 augment（增强），因此很方便拆分到多个文件里。TS 会递归地为你合并同名的 namespace：**
> ```typescript
> // HTTP.ts
> namespace Network {
>   export namespace HTTP {
>     export function get<T>(url: string): Promise<T> {
>       // ...
>     }
>   }
> }
>
> // UDP.ts
> namespace Network {
>   export namespace UDP {
>     export function send(url: string, packets: Buffer): Promise<void> {
>       // ...
>     }
>   }
> }
>
> // MyApp.ts
> Network.HTTP.get<Dog[]>('http://url.com/dogs')
> Network.UDP.send('http://url.com/cats', new Buffer(123))
> ```

#### 10.6.2 Aliases（p298）

> [!warning] 注意：alias 不支持解构
> 层次很深时可用别名缩短，**但尽管语法相似，ES2015 模块那种解构写法对 alias 并不支持**：
> ```typescript
> // A.ts
> namespace A {
>   export namespace B {
>     export namespace C {
>       export let d = 3
>     }
>   }
> }
>
> // MyApp.ts
> import d = A.B.C.d
>
> let e = d * 3
> ```

#### 10.6.3 Collisions（p299）

> [!warning] 同名导出冲突是不允许的
> ```typescript
> // HTTP.ts
> namespace Network {
>   export function request<T>(url: string): T {
>     // ...
>   }
> }
>
> // HTTP2.ts
> namespace Network {
>   // Error TS2393: Duplicate function implementation.
>   export function request<T>(url: string): T {
>     // ...
>   }
> }
> ```

> [!tip] 唯一例外：重载的 ambient 函数声明（p300）
> 可以用它来**细化**函数类型：
> ```typescript
> // HTTP.ts
> namespace Network {
>   export function request<T>(url: string): T
> }
>
> // HTTP2.ts
> namespace Network {
>   export function request<T>(url: string, priority: number): T
> }
>
> // HTTPS.ts
> namespace Network {
>   export function request<T>(url: string, algo: 'SHA1' | 'SHA256'): T
> }
> ```

#### 10.6.4 Compiled Output（p300）

> [!note] 关键差异
> **与 `import`/`export` 不同，namespace 不理会 tsconfig.json 的 `module` 设置，永远编译成全局变量。**

```typescript
// Flowers.ts
namespace Flowers {
  export function give(count: number) {
    return count + ' flowers'
  }
}
```

经 TSC 生成的 JS：

```javascript
let Flowers
(function (Flowers) {

  function give(count) {
    return count + ' flowers'
  }

  Flowers.give = give

})(Flowers || (Flowers = {}))
```

> [!note] 逐条解释（p301）
> - **`Flowers` 声明在一个 IIFE（立即调用函数）里**，用来创建闭包，**防止未显式 export 的变量泄漏出 Flowers 模块**。
> - TS 把我们导出的 `give` 函数赋给 `Flowers` namespace。
> - **如果 `Flowers` 已全局定义，TS 就增强它（`Flowers`）；否则创建并增强这个新建的 namespace（`Flowers = {}`）。**

> [!tip] PREFER MODULES OVER NAMESPACES WHEN POSSIBLE（p301）
> 优先用普通模块（`import`/`export`）而不是 namespace，理由：
> 1. 更贴近 JS 标准；
> 2. 依赖更显式 → 可读性、模块隔离（**namespace 会自动合并，module 不会**）、静态分析都更好；
> 3. **静态分析对大型前端项目至关重要**，因为剔除死代码（dead code）和把编译产物切成多个文件直接决定性能。
> 4. **NodeJS 环境下 module 是明确的选择**（NodeJS 内建 CommonJS 支持）。浏览器环境下有人为简单而选 namespace，但**中大型项目请坚持 module**。

### 10.7 Declaration Merging（p301）

> [!note] 已见过的三种合并，其实是通用机制的特例（p302）
> 1. **值与类型合并**：同一名字按使用位置（值位置/类型位置）指向值或类型 —— 见 **结构化类型** 相关与「Companion Object Pattern」；
> 2. **多个 namespace 合并成一个**；
> 3. **多个 interface 合并成一个**。

> [!info] 建议复习原书图表：第 302 页 - 表 10-1 Can the declaration be merged?
> 一句话概括：一张「声明种类 × 声明种类」的可合并性矩阵；
> 核心结论是**值可以和 type alias / interface / namespace 合并，class 可以和 interface / namespace 合并，enum 可以和 namespace 合并，而 module 只能和 module 合并**。

> [!tip] 这张表解锁的模式（p303）
> - **同一作用域里声明一个 value 和一个 type alias，TS 允许，并按你用这个名字的位置（值位置 or 类型位置）推断你指的是哪个** → 这正是 Companion Object Pattern 的实现基础。
> - 实现 companion object **不限于「value + type alias」，也可以用 `interface` + `namespace`**。
> - 利用 **module 合并去增强第三方模块声明**（见 Ch11「Extending a Module」）。
> - **把 enum 与 namespace 合并，可以给 enum 加静态方法**（动手试试！）。

#### 10.7.1 moduleResolution 编译选项（p304）

> [!note] 该 flag 控制 TS 解析模块名的算法，支持两种模式：
>
> | 模式 | 建议 | 行为 |
> |---|---|---|
> | `node` | **永远用这个** | 用与 NodeJS 相同的算法。带 `.` `/` `~` 前缀的路径（如 `./my/file`）从本地文件系统解析（相对当前文件，或用绝对路径——相对 `/` 目录或 tsconfig 的 `baseUrl`）；**不带前缀的模块路径从 `node_modules` 加载**，同 NodeJS。 |
> | `classic` | **永远不要用** | 相对路径同 node 模式；**无前缀名字会在当前文件夹找，找不到就一级级往上爬目录树** —— 对 NodeJS/JS 世界的人来说行为极其反直觉，且与其他构建工具互操作性差。 |

> [!note] TS 在 NodeJS 解析策略之上做了两点扩展（p304）
> 1. 除 NodeJS 会看的 `package.json` 的 `main` 字段外，**TS 还看 TS 特有的 `types` 字段**（见 Ch11「Type Lookup for JavaScript」）。
> 2. **导入不带扩展名的文件时，TS 依次查找 `.ts` → `.tsx` → `.d.ts` → `.js`。**
>
> 建议配置：`{"moduleResolution": "node"}`

### 10.8 Summary（p305）

> [!abstract] 本章回顾
> 覆盖 TS 模块系统：**JS 模块系统简史、ES2015 模块、用 dynamic imports 安全懒加载、与 CommonJS/AMD 互操作、module mode vs script mode；然后讲 namespace、namespace 合并，以及 TS 声明合并如何工作。**

> [!tip] 行动建议
> **尽力坚持使用 ES2015 模块。TS 不在乎你用哪种模块系统，但它会让与构建工具的集成更容易**（见第 12 章）。

### 10.9 Exercise（p305）

> [!question] 练习
> 1. 玩一玩 declaration merging，做到：
>    a. **用 namespace + interface 重实现 companion objects**（而不是 value + type）——见「Companion Object Pattern」。
>    b. **给一个 enum 加静态方法。**

> [!note] 原书脚注（p305）
> 作者玩笑：*I really hope this joke ages well, and I don’t end up regretting not investing in Bitcoin.*

## 第 11 章 Interoperating with JavaScript（p306）

> [!tip] 本章定位
> 前 10 章教的是「**用正确的方式写 TypeScript**」，本章教的是「**用务实的方式写 TypeScript**」——在正在从无类型语言迁移的真实代码库里、在用第三方 JS 库的地方、在偶尔为了抢修线上而牺牲类型安全的地方。

> [!note] 现实起点
> **多数情况不是 greenfield，而是在「无类型之海」里的一座 TypeScript 安全岛。** 本章覆盖三件事：
> 1. **使用类型声明（type declarations）**
> 2. **从 JS 渐进迁移到 TS**
> 3. **使用第三方 JS 与 TS**

### 11.1 Type Declarations（p307）

> [!abstract] 定义
> **type declaration 就是扩展名为 `.d.ts` 的文件。** 它和 JSDoc 注解一样，是给本来没有类型的 JS 代码附加 TS 类型的手段。

> [!note] 与常规 TypeScript 的三点语法差异（p307）
> 1. **只能包含类型，不能包含值** —— 不能有函数/类/对象/变量的实现，也不能有参数默认值。
> 2. **虽然不能定义值，但可以「声明」某个值已存在于你的 JS 中** —— 用特殊关键字 `declare`。
> 3. **只为「对消费者可见」的东西声明类型** —— 不导出类型、函数体内部的局部变量类型都不写。

#### 11.1.1 从 .ts 到 .d.ts：RxJS Observable 实例（p307–309）

原始 `Observable.ts`（节选自 RxJS，注意它用到的语言特性：imports、classes、interfaces、class fields、函数重载）：

```typescript
import {Subscriber} from './Subscriber'
import {Subscription} from './Subscription'
import {PartialObserver, Subscribable, TeardownLogic} from './types'

export class Observable<T> implements Subscribable<T> {
  public _isScalar: boolean = false
  constructor(
    subscribe?: (
      this: Observable<T>,
      subscriber: Subscriber<T>
    ) => TeardownLogic
  ) {
    if (subscribe) {
      this._subscribe = subscribe
    }
  }
  static create<T>(subscribe?: (subscriber: Subscriber<T>) => TeardownLogic) {
    return new Observable<T>(subscribe)
  }
  subscribe(observer?: PartialObserver<T>): Subscription
  subscribe(
    next?: (value: T) => void,
    error?: (error: any) => void,
    complete?: () => void
  ): Subscription
  subscribe(
    observerOrNext?: PartialObserver<T> | ((value: T) => void),
    error?: (error: any) => void,
    complete?: () => void
  ): Subscription {
    // ...
  }
}
```

用 `tsc -d Observable.ts` 生成的 `Observable.d.ts`：

```typescript
import {Subscriber} from './Subscriber'
import {Subscription} from './Subscription'
import {PartialObserver, Subscribable, TeardownLogic} from './types'

export declare class Observable<T> implements Subscribable<T> {

  _isScalar: boolean
  constructor(
    subscribe?: (
      this: Observable<T>,
      subscriber: Subscriber<T>
    ) => TeardownLogic
  );
  static create<T>(
    subscribe?: (subscriber: Subscriber<T>) => TeardownLogic
  ): Observable<T>
  subscribe(observer?: PartialObserver<T>): Subscription
  subscribe(
    next?: (value: T) => void,
    error?: (error: any) => void,
    complete?: () => void

  ): Subscription

}
```

> [!note] 三处关键观察（p309）
> 1. **`class` 前多了 `declare`**：我们不能在类型声明里**定义**类，但可以**声明**「在该 `.d.ts` 对应的 JS 文件里定义了这个类」。**把 `declare` 想成一句断言：「我发誓我的 JavaScript 导出了一个这种类型的类。」**
> 2. **因为类型声明不含实现，我们只保留 `subscribe` 的两个重载签名，而丢掉实现签名。**
> 3. **`Observable.d.ts` 就是 `Observable.ts` 减去实现**，换句话说只是 `Observable.ts` 的类型。

> [!note] 为什么库作者要发 `.d.ts` 而不是发源码（p309）
> RxJS 要给 TS 用户在 NPM 上打包类型信息，有两个选择：① 同时打包源码 `.ts`（给 TS 用户）和编译后的 `.js`（给 JS 用户）；② **只发编译后的 JS + 类型声明**。后者：
> - **减小文件体积**；
> - **让「正确的 import 是哪个」不再有歧义**；
> - **显著加快你应用的编译速度**——你的 TSC 不必每次编译你自己的 app 时都重编译 RxJS（**这正是「Project References」优化策略能成立的原因！**）。

> [!info] 类型声明文件的三个用途（p309–310）
> 1. **别人从他们的 TS 应用里用你编译后的 TS 时**，他们的 TSC 会去找与你生成的 `.js` 对应的 `.d.ts`，从而知道你项目的类型。
> 2. **带 TS 支持的代码编辑器（如 VSCode）会读这些 `.d.ts`**，即使用户不用 TS 也能获得类型提示。
> 3. **通过避免不必要的重编译，显著加快编译速度。**

> [!note] 「ambient」这个词的由来（p310）
> **type declaration 是在告诉 TS：「存在这么一个定义在 JavaScript 里的东西，我来向你描述它。」** 为了和「含值的常规声明」区分，我们常称之为 **ambient**：
> - **ambient 变量声明** 用 `declare` 声明「某处 JS 里定义了这个变量」；
> - **非 ambient 的常规变量声明** 就是普通的 `let` / `const`，不使用 `declare`。

> [!tip] 类型声明能做的三件事（p310）
> 1. **告诉 TS 某个在 JS 里定义的全局变量**（例如你 polyfill 了 `Promise` 全局，或在浏览器环境里定义了 `process.env`）。
> 2. **定义全局可用的类型**（ambient type declaration），用之前不必 import。
> 3. **告诉 TS 某个你用 NPM 装的第三方模块**（ambient module declaration）。

> [!warning] 存放位置规则（p310–311）
> - 无论用途，**type declaration 必须放在 script-mode 的 `.ts` 或 `.d.ts` 文件里**（回顾「Module Mode Versus Script Mode」）。
> - 约定：**有对应的 `.js` 文件就用 `.d.ts` 扩展名；否则用 `.ts`。**
> - **文件名无所谓**（作者习惯是用单个顶层 `types.ts`，直到它变得笨重为止）；**单个声明文件里可以放任意多个 type declaration。**
> - **顶层「值」需要 `declare`（`declare let` / `declare function` / `declare class` …），顶层「类型」和 interface 不需要。**

#### 11.1.2 Ambient Variable Declarations（p311）

> [!note] 定义
> **ambient variable declaration 用来告诉 TS 存在一个全局变量，可在项目中任意 `.ts` / `.d.ts` 文件里不经 import 直接使用。**

场景：你在浏览器里跑一个 NodeJS 程序，程序里检查 `process.env.NODE_ENV`（`"development"` / `"production"`），运行后报错：

```
Uncaught ReferenceError: process is not defined.
```

于是你新建 `polyfills.ts` 自己 polyfill：

```typescript
process = {
  env: {
    NODE_ENV: 'production'
  }
}
```

TS 立刻甩出红线：

```
Error TS2304: Cannot find name 'process'.
```

> [!note] 这次 TS 是「过度保护」——你确实想（并且想安全地）增强 window。解法：

```typescript
declare let process: {
  env: {
    NODE_ENV: 'development' | 'production'
  }
}

process = {
  env: {
    NODE_ENV: 'production'
  }
}
```

**你在向 TS 声明：存在一个全局对象 `process`，它有一个属性 `env`，`env` 有属性 `NODE_ENV`。** 声明之后红线消失，可以安全定义你的 `process` 全局。

> [!info] TSC SETTING: LIB
> **TS 自带一套描述 JavaScript 标准库的类型声明**，包括内建 JS 类型（`Array`、`Promise`）、内建类型上的方法（`''.toUpperCase`），以及全局对象（浏览器环境的 `window` / `document`，Web Worker 环境的 `onmessage`）。
> **用 tsconfig.json 的 `lib` 字段引入 TS 内建类型声明。**（详见 12 章「lib」）

#### 11.1.3 Ambient Type Declarations（p312）

> [!note] 规则
> 与 ambient variable declaration 相同：**必须放在 script-mode 的 `.ts` / `.d.ts` 文件里，声明后对项目中其他文件全局可用，无需显式 import。**

示例：在顶层 `types.ts` 里声明一个全局工具类型 `ToArray<T>`（把 `T` 提升为数组，若已是数组则保持）：

```typescript
type ToArray<T> = T extends unknown[] ? T : T[]
```

之后任意文件都能用，无需 import：

```typescript
function toArray<T>(a: T): ToArray<T> {
  // ...
}
```

> [!tip] 建议用法
> **用 ambient type declaration 来建模贯穿整个应用的数据类型。** 例如把「Simulating Nominal Types」里的 `UserID` 做成全局可用：
> ```typescript
> type UserID = string & {readonly brand: unique symbol}
> ```
> 这样在应用任何地方都可以直接用 `UserID`，而不必先 import。

#### 11.1.4 Ambient Module Declarations（p313）

> [!note] 使用场景
> **当你消费一个 JS 模块、想快速给它声明一些类型以便安全使用——而不必先把类型声明贡献回该模块的 GitHub 仓库或 DefinitelyTyped——就用 ambient module declaration。**

语法：普通类型声明外面包一层特殊的 `declare module`：

```typescript
declare module 'module-name' {
  export type MyType = number
  export type MyDefaultType = {a: string}

  export let myExport: MyType
  let myDefaultExport: MyDefaultType
  export default myDefaultExport
}
```

```typescript
import ModuleName from 'module-name'
ModuleName.a  // string
```

> [!warning] 三条要点
> 1. **模块名（这里是 `'module-name'`）对应一个精确的 import 路径。**
> 2. **嵌套模块要把完整路径写进声明里**：
>    ```typescript
>    declare module '@most/core' {
>      // Type declaration
>    }
>    ```
> 3. **只想快速让 TS 闭嘴的话，保留头、省略声明体**：
>    ```typescript
>    // Declare a module that can be imported, where each of its imports are any
>    declare module 'unsafe-module-name'
>    ```
>    ```typescript
>    import {x} from 'unsafe-module-name'
>    x  // any
>    ```

> [!note] 通配符声明（p314）
> **模块声明支持通配符导入，可以给任何匹配该模式的 import 路径赋予类型。用 `*` 匹配路径：**
> ```typescript
> // Type JSON files imported with Webpack's json-loader
> declare module 'json!*' {
>   let value: object
>   export default value
> }
>
> // Type CSS files imported with Webpack's style-loader
> declare module '*.css' {
>   let css: CSSRuleList
>   export default css
> }
> ```
> 之后就能加载 JSON 与 CSS 文件：
> ```typescript
> import a from 'json!myFile'
> a  // object
>
> import b from './widget.css'
> b  // CSSRuleList
> ```

> [!warning] 别踩坑（p315）
> **上面两个例子要生效，你得先配置构建系统去加载 `.json` 和 `.css` 文件。你可以向 TS 声明这些路径模式可以安全 import，但 TS 自己没法构建它们。**

### 11.2 Gradually Migrating from JavaScript to TypeScript（p315）

> [!abstract] 迁移的终点形态
> **代码库 100% 用 TS 写成、具备严格的类型覆盖；依赖的第三方 JS 库自带高质量的严格类型；所有能在编译期抓到的 bug 都在编译期被抓到。**

> [!note] 五个 baby steps（p316）
> 1. **把 TSC 加进项目。**
> 2. **开始对你的既有 JS 代码做类型检查。**
> 3. **逐个文件把 JS 迁移到 TS。**
> 4. **为依赖安装类型声明**（对没类型的依赖先打桩，或写好声明并贡献回 DefinitelyTyped）。
> 5. **为代码库打开 strict 模式。**

#### 11.2.1 Step 1: Add TSC（p316）

```json
{
  "compilerOptions": {
  "allowJs": true
}
```

> [!note] 效果
> **只改这一处，你就可以用 TSC 编译你的 JavaScript 了。** 做法：把 TSC 加进构建流程，**要么让所有既有 JS 都过 TSC，要么让老 JS 继续走既有构建流程、只让新 TS 文件走 TSC**。
> **`allowJs: true` 时，TS 不会类型检查你的既有 JS，但会转译它**（转到你 `target` 指定的 ES3/ES5…），并使用你在 `module` 字段指定的模块系统。**第一步完成，提交它。**

#### 11.2.2 Step 2a: Enable Typechecking for JavaScript (Optional)（p317）

```json
{
  "compilerOptions": {
  "allowJs": true,
  "checkJs": true
}
```

> [!note] 效果与降噪手段
> **之后 TS 编译 JS 文件时会尽力推断类型并顺带类型检查**，就像对常规 TS 代码一样。
> - 代码库太大、一次性报错太多 → **关掉 `checkJs`，改为逐文件在顶部加 `// @ts-check` 指令**。
> - 只有少数大文件贡献了大部分错误 → **保持 `checkJs` 开启，给那几个文件加 `// @ts-nocheck` 指令**。

> [!warning] 迁移期临时放宽（p318）
> **因为 TS 无法推断一切（比如函数参数类型），它会把你 JS 代码里大量类型推断为 `any`。** 若你开着 strict，迁移期间可以临时允许隐式 any：
> ```json
> {
>   "compilerOptions": {
>   "allowJs": true,
>   "checkJs": true,
>   "noImplicitAny": false
> }
> ```
> **迁移了足够多的代码之后，别忘了把 `noImplicitAny` 重新打开！**

> [!note] TS 跑在 JS 代码上时使用更宽松的推断算法，具体三点（p318–319）
> 1. **所有函数参数都是可选的。**
> 2. **函数和类上属性的类型由「用法」推断**（而不必事先声明）：
>    ```typescript
>    class A {
>      x = 0 // number | string | string[], inferred from usage
>      method() {
>        this.x = 'foo'
>      }
>      otherMethod() {
>        this.x = ['array', 'of', 'strings']
>      }
>    }
>    ```
> 3. **声明对象、类或函数之后，你还能给它赋额外的属性。**（底层做法：**为每个 class 和 function 声明生成对应的 namespace，并自动给每个对象字面量加索引签名**。）

#### 11.2.3 Step 2b: Add JSDoc Annotations (Optional)（p319）

> [!note] 场景
> 急着给一个老 JS 文件里新加的函数补一个类型注解，又暂时没空把整个文件转成 TS → **用 JSDoc 注解**。**TS 能理解 JSDoc，并把它当作类型检查器的输入，与显式类型注解同等对待。**

原始函数（3,000 行的 utils 文件里新加的）：

```javascript
export function toPascalCase(word) {
  return word.replace(
    /\w+/g,
    ([a, ...b]) => a.toUpperCase() + b.join('').toLowerCase()
  )
}
```

加 JSDoc：

```javascript
/**
 * @param word {string} An input string to convert
 * @returns {string} The string in PascalCase
 */
export function toPascalCase(word) {
  return word.replace(
    /\w+/g,
    ([a, ...b]) => a.toUpperCase() + b.join('').toLowerCase()
  )
}
```

> [!tip] 收益
> **没有 JSDoc 时，TS 会把 `toPascalCase` 推断为 `(word: any) => string`；加了之后，TS 知道它是 `(word: string) => string`。** 顺带还得到了不错的文档。

#### 11.2.4 Step 3: Rename Your Files to .ts（p320）

> [!note] 操作
> **逐个把扩展名从 `.js`（或 `.coffee`、`.es6` 等）改成 `.ts`。** 一改，编辑器里红波浪线就冒出来，**暴露类型错误、漏掉的分支、忘记的 null 检查和拼错的变量名**。

| 策略 | 做法 |
|---|---|
| **1. Do it right** | 花时间把 shape、field、function 类型写对，以便在**消费它们的所有文件**里都能抓到错误。若开着 `checkJs`，**临时打开 `noImplicitAny` 找出 any 并补类型，然后再关掉**，以降低剩余 JS 文件检查输出的噪声。 |
| **2. Do it fast** | 批量重命名成 `.ts`，**保持 tsconfig.json 宽松（`strict: false`）**以尽量减少报错；把复杂类型先写 `any` 安抚检查器；修掉剩余错误后提交。**完成后再逐个打开 strict 系列 flag**（`noImplicitAny`、`noImplicitThis`、`strictNullChecks` 等），修掉随之冒出的错误（完整列表见附录 F）。 |

> [!tip] 快速路线的实用技巧（p321）
> **定义一个 ambient 类型声明 `TODO` 作为 `any` 的类型别名，用它代替 `any`，这样更容易查找和追踪缺失的类型。** 也可以起个更具体的名字，便于全项目代码搜索：
> ```typescript
> // globals.ts
> type TODO_FROM_JS_TO_TS_MIGRATION = any
>
> // MyMigratedUtil.ts
> export function mergeWidgets(
>   widget1: TODO_FROM_JS_TO_TS_MIGRATION,
>   widget2: TODO_FROM_JS_TO_TS_MIGRATION
> ): number {
>   // ...
> }
> ```

> [!note] 为什么两种都可以（p321）
> **因为 TS 是一门渐进类型（gradually typed）语言，它从底层设计上就是尽可能安全地与无类型 JS 互操作。** 无论你是「严格类型的 TS ↔ 无类型 JS」还是「严格类型的 TS ↔ 松散类型的 TS」，**TS 都会尽力保证互操作尽可能安全，并保证你精心建造的那座严格类型之岛上，一切都尽可能安全。**

#### 11.2.5 Step 4: Make It strict（p321）

> [!note] 操作
> 迁移了足够多代码之后，**逐个打开 TSC 更严格的 flag**（完整列表见附录 F），最后**关掉 JS 互操作 flag，强制所有代码都是严格类型的 TS**：
> ```json
> {
>   "compilerOptions": {
>   "allowJs": false,
>   "checkJs": false
> }
> ```
> 这会暴露最后一轮类型相关错误。修完它们，你就得到一个连最硬核的 OCaml 工程师都会拍拍你肩膀的、纯净安全的代码库。

### 11.3 Type Lookup for JavaScript（p322）

> [!note] 本地（你自己项目里的）JS 文件查找算法（p322）
> 1. **找同名的兄弟 `.d.ts` 文件。存在就用它作为该 `.js` 的类型声明。**
>    ```
>    my-app/
>    ├──src/
>    │ ├──index.ts
>    │ └──legacy/
>    │   ├──old-file.js
>    │   └──old-file.d.ts
>    ```
>    ```typescript
>    // index.ts
>    import './legacy/old-file'
>    ```
>    → TS 使用 `src/legacy/old-file.d.ts` 作为 `./legacy/old-file` 的类型来源。
> 2. **否则，若 `allowJs` 与 `checkJs` 都为 true，就推断该 `.js` 文件的类型**（并参考文件中的 JSDoc 注解）。
> 3. **否则，把整个模块当作 `any`。**

> [!note] 第三方（NPM 装到 node_modules 的）JS 模块查找算法（p323）
> 1. **找该模块的本地类型声明。** 若存在就用它：
>    ```typescript
>    // types.d.ts
>    declare module 'foo' {
>      let bar: {}
>      export default bar
>    }
>    ```
>    ```typescript
>    // index.ts
>    import bar from 'foo'
>    ```
> 2. **否则看该模块的 `package.json`：若有 `types` 或 `typings` 字段，就用该字段指向的 `.d.ts`。**
> 3. **否则一级级往外遍历目录，找含有该模块类型声明的 `node_modules/@types` 目录。** 例如装 React：
>    ```shell
>    npm install react --save
>    npm install @types/react --save-dev
>    ```
>    ```
>    my-app/
>    ├──node_modules/
>    │ ├──@types/
>    │ │ └──react/
>    │ └──react/
>    ├──src/
>    │ └──index.ts
>    ```
>    ```typescript
>    // index.ts
>    import * as React from 'react'
>    ```
> 4. **否则，回到本地查找算法的第 1–3 步。**

> [!info] TSC SETTINGS: TYPES AND TYPEROOTS（p325）
> **默认 TS 会在项目目录及各级父目录的 `node_modules/@types` 里找第三方类型声明。大多数时候保持默认即可。**
> - **要覆盖全局类型声明的默认查找位置，配置 `typeRoots`**（数组）：
>   ```json
>   {
>     "compilerOptions": {
>       "typeRoots" : ["./typings", "./node modules/@types"]
>     }
>   }
>   ```
> - **要更细粒度控制，用 `types` 指定 TS 只为哪些包查类型**（下面这个配置会忽略除 React 之外的所有第三方类型声明）：
>   ```json
>   {
>     "compilerOptions": {
>       "types" : ["react"]
>     }
>   }
>   ```
>
> **原文笔误标注：以上 `"node modules/@types"` 应为 `node_modules/@types`（语料抽取时下划线被拆成空格，正文中多处出现同类现象）。**

### 11.4 Using Third-Party JavaScript（p325）

> [!note] `npm install` 第三方 JS 后只有三种可能（p326）
> 1. **装的代码自带类型声明。**
> 2. **装的代码不带类型声明，但 DefinitelyTyped 上有。**
> 3. **装的代码不带类型声明，DefinitelyTyped 上也没有。**

#### 11.4.1 JavaScript That Comes with Type Declarations（p326）

> [!tip] 判断方法
> **在 `{"noImplicitAny": true}` 下 import 它，TS 没甩红线 → 说明它自带类型声明。**

自带类型的 NPM 包示例：

```shell
npm install rxjs
npm install ava
npm install @angular/cli
```

> [!warning] 风险提示（p326）
> **除非你装的代码真的是从 TS 编译出来的，否则它自带的类型声明总有与代码不符的风险。** 声明与源码一起打包时这个风险相当低（尤其对流行包），但**值得留意**。

#### 11.4.2 JavaScript That Has Type Declarations on DefinitelyTyped（p327）

> [!note] DefinitelyTyped 是什么
> **TS 社区维护的、集中的开源项目 ambient module declaration 仓库。** 查有没有：去 **TypeSearch** 搜，或直接试着装——**所有 DefinitelyTyped 声明都发布在 NPM 的 `@types` scope 下**：

```shell
npm install lodash --save            # Install Lodash
npm install @types/lodash --save-dev # Install type declarations for Lodash
```

> [!tip] 装哪一类依赖
> **大多数时候用 `--save-dev`，把类型声明加进 `package.json` 的 `devDependencies`。**

> [!warning] 风险提示
> **DefinitelyTyped 上的声明是社区维护的，可能不完整、不准确或过时。** 若发现可改进，**花点时间改进并贡献回去**。

#### 11.4.3 JavaScript That Doesn’t Have Type Declarations on DefinitelyTyped（p328）

> [!abstract] 四种方案，从最省事最不安全 → 最费时最安全
>
> | # | 方案 | 安全性 | 做法 |
> |---|---|---|---|
> | 1 | `// @ts-ignore` 白名单单个 import | 最不安全 | 模块及其全部内容都是 `any` |
> | 2 | 建一个空声明文件打桩 | 同样不安全，但集中管理 | `declare module 'xxx'`（无声明体） |
> | 3 | 写完整的 ambient module declaration | 安全 | 填好类型 |
> | 4 | 写好声明并贡献回 NPM / DefinitelyTyped | 最安全且惠及他人 | 提 PR |

**方案 1（p328）：**

```typescript
// @ts-ignore
import Unsafe from 'untyped-module'

Unsafe  // any
```

**方案 2（p328）：**

```typescript
// types.d.ts
declare module 'nearby-ferret-alerter'
```

> [!note] 方案 2 相比方案 1 的改进
> **现在有一个集中的 `types.d.ts` 枚举了应用里所有无类型模块**，但**同样不安全**——`nearby-ferret-alerter` 及其所有导出仍然是 `any`。

**方案 3（p328）：**

```typescript
// types.d.ts
declare module 'nearby-ferret-alerter' {
  export default function alert(loudness: 'soft' | 'loud'):
Promise<void>

  export function getFerretCount(): Promise<number>
}
```

> [!warning] 原文前后不一致（此处标注）
> 代码里写的是 `loudness: 'soft' | 'loud'`，而紧接着正文描述的是 `(loudness: 'quiet' | 'loud') => Promise<void>`。二者字面不一致（`'soft'` vs `'quiet'`），**应为原书笔误**；语义不受影响：现在 `alert` 不再是 `any`。

**方案 4（p329）：**
- 向该模块的 Git 仓库提 PR 直接贡献声明；或
- 若维护者不愿承担维护 TS 声明的责任，**把声明贡献给 DefinitelyTyped**。

> [!info] 延伸
> **为不同种类的 JS 模块（NodeJS 模块、jQuery augmentation、Lodash mixin、React/Angular 组件）写声明时有若干常见模式，见附录 D。**
> **自动生成无类型 JS 的声明是个活跃研究方向，可看 `dts-gen`。**

### 11.5 Summary（p330）

> [!info] 建议复习原书图表：第 330 页 - 表 11-1 Ways to use JavaScript from TypeScript
> 一句话概括：列出「从 TS 里使用 JS」的几种方式及其 tsconfig 与类型安全级别；
> 核心结论是**类型安全从 Poor → OK → Excellent 逐级递增，取决于你是否检查 JS、是否加 JSDoc、是否提供类型声明**。

| Approach | tsconfig.json flags | Type safety |
|---|---|---|
| Import untyped JavaScript | `{"allowJs": true}` | Poor |
| Import and check JavaScript | `{"allowJs": true, "checkJs": true}` | OK |
| Import and check JSDoc-annotated JavaScript | `{"allowJs": true, "checkJs": true, "strict": true}` | Excellent |
| Import JavaScript with type declarations | `{"allowJs": false, "strict": true}` | Excellent |
| Import TypeScript | `{"allowJs": false, "strict": true}` | Excellent |

> [!abstract] 本章回顾
> 覆盖 **不同类型的类型声明及其用法**、**把既有 JS 项目逐块迁移到 TS**、**安全（以及不安全）地使用第三方 JS**。**与 JS 互操作可能是 TypeScript 最棘手的一面之一**，工具齐备后你可以在自己的项目里放手去做。

> [!note] 原书脚注（p330）
> - 通配符 `*` 匹配遵循与常规 glob 相同的规则。
> - DefinitelyTyped 是 JS 类型声明的开源仓库。
> - 超大项目把所有文件都过一遍 TSC 会很慢，可用「Project References」提速。
> - 严格来说「模块名 → 文件」这套逻辑对 module-mode 文件成立，对 script-mode 文件不成立（见「Module Mode Versus Script Mode」）。

## 第 12 章 Building and Running TypeScript（p331）

> [!tip] 本章定位
> **如果你部署运行过生产环境的 JS 应用，那你也知道怎么运行 TS 应用——一旦编译成 JS，两者差别不大。** 本章讲的是「工程化与生产化」，**大部分内容对 JS 应用同样适用**。
> 分四块：
> 1. **构建任何 TS 应用都必须做的事**
> 2. **在服务端构建与运行**
> 3. **在浏览器里构建与运行**
> 4. **为发布到 NPM 而构建与打包**

### 12.1 Project Layout（p331）

> [!note] 建议
> **源码放顶层 `src/`，编译产物放顶层 `dist/`。** 这是流行约定，好处：
> - **把源码与生成代码分成两个顶层文件夹，后续与其他工具链集成时更轻松**；
> - **更容易把生成产物排除出源码管理。**

```
my-app/
├──dist/
│ ├──index.d.ts
│ ├──index.js
│ └──services/
│   ├──foo.d.ts
│   ├──foo.js
│   ├──bar.d.ts
│   └──bar.js
├──src/
│ ├──index.ts
│ └──services/
│   ├──foo.ts
│   └──bar.ts
```

### 12.2 Artifacts（p332）

> [!info] 建议复习原书图表：第 332 页 - 表 12-1 Artifacts that TSC can generate for you
> 一句话概括：列出 TSC 能生成的四种产物及其扩展名、开关与是否默认产出；
> 核心结论是**默认只有 `.js`，`.js.map` / `.d.ts` / `.d.ts.map` 都要显式开 flag**。

| Type | File extension | tsconfig.json flag | Emitted by default? |
|---|---|---|---|
| JavaScript | `.js` | `{"emitDeclarationOnly": false}` | Yes |
| Source maps | `.js.map` | `{"sourceMap": true}` | No |
| Type declarations | `.d.ts` | `{"declaration": true}` | No |
| Declaration maps | `.d.ts.map` | `{"declarationMap": true}` | No |

> [!note] 四种产物各自的作用（p333）
> 1. **JavaScript 文件**：`tsc yourfile.ts` 会类型检查 `yourfile.ts` 并编译成 JS，可在 NodeJS / Chrome 等 JS 平台上运行。
> 2. **Source maps**：**把生成的每一段 JS 链接回生成它的 TS 文件的具体行列。** 用途：① 调试时 **Chrome DevTools 会显示你的 TS 代码而不是生成的 JS**；② 把 JS 异常栈里的行列映射回 TS（如「Error Monitoring」里提到的工具，给它们 source map 就会自动做这个查找）。
> 3. **Type declarations**：**让其他 TS 项目能利用你生成的类型。**
> 4. **Declaration maps**：**用于加快 TS 项目编译速度**（详见「Project References」）。

### 12.3 Dialing In Your Compile Target（p333）

> [!question] 为什么需要「调编译目标」？
> **JS 规范的发布节奏是每年一版，而且作为程序员你并不总能控制运行平台实现了哪个 JS 版本。** 加上很多 JS 程序是同构（isomorphic）的：
> - **跑在你自己控制的服务器上** → 你能精确控制 JS 版本。
> - **作为开源项目发布出去** → 你不知道使用者的平台支持哪个版本；NodeJS 下最多声明支持的 NodeJS 版本范围，**浏览器环境下你就没辙了**。
> - **跑在浏览器里** → 你完全不知道用户用什么浏览器（最新 Chrome/Firefox/Edge、稍旧的版本、IE8 这种老古董、或你车库里 PlayStation 4 上的嵌入式浏览器）。**你能做的是定义最低特性集、尽量 ship polyfill、检测过老的浏览器并提示升级。**
> - **发布同构库** → 同时要支持最低 NodeJS 版本和一票浏览器引擎与版本。

> [!abstract] 两条应对手段（p334）
> 1. **Transpile（转译）**：把最新版本的 JS 自动转换成你目标平台支持的最老版本。**语言特性适用**：`for..of` → `for` 循环，`async/await` → `.then` 调用。
> 2. **Polyfill（垫片）**：为运行时缺失的现代特性提供实现。**标准库特性适用**：`Promise`、`Map`、`Set`，以及原型方法如 `Array.prototype.includes`、`Function.prototype.bind`。

> [!warning] 关键区别，值得重复
> **TSC 内建支持把你的代码转译到更老的 JS 版本，但它不会自动 polyfill 你的代码。** 换句话说：**TSC 会转译大多数 JS 特性，但不会为缺失的特性提供实现。**

> [!note] 三个用来「调目标环境」的设置（p335）
> | 设置 | 作用 |
> |---|---|
> | `target` | **要转译到的 JS 版本**：`es5`、`es2015` 等 |
> | `module` | **要输出的模块系统**：es2015 modules、commonjs modules、systemjs modules 等 |
> | `lib` | **告诉 TS 目标环境里有哪些 JS 特性可用**：es5 特性、es2015 特性、`dom` 等。**它并不实现这些特性（那是 polyfill 的活），只是告诉 TS 这些特性可用（原生可用或经 polyfill 可用）。** |

> [!tip] 不确定时
> **`es5` 对 `target` 和 `lib` 都是安全的默认值。** `module` 取决于你目标是 NodeJS 还是浏览器，以及（后者）用什么模块加载器。
> 若需支持不常见的平台组合，**去查 Juriy Zaytsev（aka Kangax）的兼容性表**。

#### 12.3.1 target（p335）

> [!note] 为什么要转译
> **TSC 内建转译器支持把大多数 JS 特性转换到更老的 JS 版本**，意味着你可以用最新 TS 写代码，再向下转译到你需要支持的任何 JS 版本。（写作时 `async/await` 还没被所有主流 JS 平台支持。）

> [!info] 建议复习原书图表：第 336 页 - 表 12-2 TSC does transpile
> 一句话概括：列出 TSC **会**转译的特性按版本归类；
> 核心结论是**语言语法特性（`const/let`、`for..of`、spread、class、generator、箭头函数、默认/剩余参数、解构、async/await、`**`、async iterator、catch 可选参数、数字分隔符）都能被自动降级**。

| Version | Feature |
|---|---|
| ES2015 | `const`, `let`, `for..of` loops, array/object spread (`...`), tagged template strings, classes, generators, arrow functions, function default parameters, function rest parameters, destructuring declarations/assignments/parameters |
| ES2016 | Exponentiation operator (`**`) |
| ES2017 | async functions, awaiting promises |
| ES2018 | async iterators |
| ES2019 | Optional parameter in catch clause |
| ESNext | Numeric separators (`123_456`) |

> [!info] 建议复习原书图表：第 337 页 - 表 12-3 TSC does not transpile
> 一句话概括：列出 TSC **不会**转译的特性；
> 核心结论是**正则标志（ES5 getter/setter、ES2015 的 `y`/`u` 标志、ES2018 的 `s` 标志）和 `BigInt`（`123n`）必须靠目标环境原生支持或自行降级**。

| Version | Feature |
|---|---|
| ES5 | Object getters/setters |
| ES2015 | Regex `y` and `u` flags |
| ES2018 | Regex `s` flag |
| ESNext | BigInt (`123n`) |

> [!note] 可选值（p336–337）
> - `es3` → ECMAScript 3
> - `es5` → ECMAScript 5（**不确定时的好默认值**）
> - `es6` / `es2015` → ECMAScript 2015
> - `es2016`、`es2017`、`es2018` → 对应年份
> - `esnext` → 最新的 ECMAScript 修订版

```json
{
  "compilerOptions": {
    "target": "es5"
  }
}
```

> [!note] 版本命名沿革（p336）
> **过去每隔几年出一版，版本号递增（ES1、ES3、ES5、ES6）。2015 年起改为每年一版，以发布年份命名（ES2015、ES2016…）。** 有些特性在被正式归到某个 JS 版本之前 TS 就先支持了，我们称之为 **“ESNext”**。

#### 12.3.2 lib（p337）

> [!note] 转译的盲区
> **大多数语言特性可以安全转译（`let` → `var`，`class` → `function`），但新的标准库功能如果目标环境不支持，你得自己 polyfill**——例如 `Promise`、`Reflect` 之类的工具，以及 `Map`、`Set`、`Symbol` 之类的数据结构。
> **目标是最前沿的 Chrome/Firefox/Edge 时通常不需要 polyfill；但目标是落后几版的浏览器或大多数 NodeJS 环境时就需要。**

> [!tip] 不用自己写 polyfill
> **从 `core-js` 之类的流行 polyfill 库安装；或者把类型检查过的 TS 代码交给带 `@babel/polyfill` 的 Babel，自动加 polyfill。**

> [!warning] 别撑爆 bundle（p338）
> **浏览器应用别不管用户浏览器是否需要就把所有 polyfill 都塞进去**——你的目标平台大概已经支持了其中一部分。**改用 Polyfill.io 之类的服务，只加载用户浏览器真正需要的那些 polyfill。**

加完 polyfill 后，告诉 TSC 你的环境已保证支持这些特性——用 `lib`：

```json
{
  "compilerOptions": {
    "lib": ["es2015", "es2016.array.includes"]
  }
}
```

浏览器环境还要加上 DOM 类型声明（`window`、`document` 等）：

```json
{
  "compilerOptions": {
  "lib": ["es2015", "es2016.array.include", "dom"]
  }
}
```

> [!warning] 原文笔误标注（p338 vs p339）
> 上例中 `"es2016.array.include"` 与上一条的 `"es2016.array.includes"` 不一致，**正确写法应为 `es2016.array.includes`**，此处为原书笔误。
> 完整 lib 列表可用 `tsc --help` 查看。

### 12.4 Enabling Source Maps（p339）

> [!note] 定义与用途
> **Source map 是把转译后的代码链接回生成它的源码的一种方式。** 大多数开发者工具（Chrome DevTools）、错误上报与日志框架、构建工具都认识 source map。
> **典型构建流水线产出的代码可能与原始代码差异极大**（例如：TS → ES5 JS → Rollup tree-shake → Prepack 预求值 → Uglify 压缩），**在整条流水线上都用 source map，能极大方便调试最终 JS。**

> [!tip] 建议
> **开发环境一般用 source map；浏览器和服务器生产环境也都建议 ship source map。**
> **唯一例外：如果你的浏览器代码依赖某种「通过 obscurity 获得的安全性」，那就不要在生产环境把 source map 发给浏览器。**

### 12.5 Project References（p339）

> [!question] 动机
> **应用变大后，TSC 类型检查与编译耗时会越来越长，且大致随代码库规模线性增长。本地开发时缓慢的增量编译会严重拖慢开发，让用 TS 变得痛苦。**

> [!abstract] 解法要点
> **project references 能极大加快编译速度（含增量编译）。任何几百个文件以上的项目都该用。**

> [!note] 四步用法（p340）
> **1. 把 TS 项目拆成多个项目。** 一个「项目」就是一个含 `tsconfig.json` 和一些 TS 代码的文件夹。**尽量让「倾向一起被改动的代码」待在同一个文件夹里。**
>
> **2. 每个项目文件夹里建 tsconfig.json，至少包含：**
> ```json
> {
>   "compilerOptions": {
>     "composite": true,
>     "declaration": true,
>     "declarationMap": true,
>     "rootDir": "."
>   },
>   "include": [
>     "./**/*.ts"
>   ],
>   "references": [
>     {
>       "path": "../myReferencedProject",
>       "prepend": true
>     }
>   ],
> }
> ```
>
> 各字段含义（p340–341）：
> | 字段 | 含义 |
> |---|---|
> | `composite` | **告诉 TSC 这个文件夹是一个更大 TS 项目的子项目。** |
> | `declaration` | **告诉 TSC 为该项目产出 `.d.ts`。project references 的工作方式是：项目之间能访问彼此的声明文件和产出的 JS，但看不到彼此的 TS 源码。** 这就**划出了一道边界，TSC 不会越过它去做重新类型检查或重编译：你改了子项目 A 的一行代码，TSC 不必重新检查子项目 B，它只需要 B 的类型声明** —— **这正是 project references 重建大项目如此高效的核心行为。** |
> | `declarationMap` | **为生成的类型声明建立 source map。** |
> | `references` | **该子项目依赖的子项目数组。** 每个 reference 的 `path` 要么指向一个含 `tsconfig.json` 的文件夹，要么直接指向一个 TSC 配置文件（如果你的配置文件不叫 `tsconfig.json`）。**`prepend` 会把被引用子项目生成的 JS 与 source map 拼接到当前子项目生成的 JS 与 source map 前面。注意 `prepend` 只在你用 `outFile` 时有用——不用 `outFile` 就可以丢掉 `prepend`。** |
> | `rootDir` | **显式指定该子项目相对于根项目（`.`）编译。** 也可改为指定一个位于根项目 `outDir` 之下的 `outDir`。 |
>
> **3. 建一个根 `tsconfig.json`，引用那些还没被别的项目引用过的子项目：**
> ```json
> {
>   "files": [],
>   "references": [
>     {"path": "./myProject"},
>     {"path": "./mySecondProject"}
>   ]
> }
> ```
>
> **4. 编译时用 build flag 告诉 TSC 考虑 project references：**
> ```shell
> tsc --build # Or, tsc -b for short
> ```

> [!warning] 使用 project references 的注意事项（p342，写作时该特性较新、有些粗糙）
> 1. **clone 或 refetch 项目后要整体重建（`tsc -b`）**，以重新生成缺失或过期的 `.d.ts`；**或者把生成的 d.ts 也签入仓库。**
> 2. **不要配 `noEmitOnError: false`** —— **TSC 会把该选项硬编码成 `true`。**
> 3. **手工确保某个子项目不会被多于一个其他子项目 `prepend`**。否则那个被双重 prepend 的子项目会在编译产物里出现两次。**只引用不 prepend 就没问题。**

#### 12.5.1 用 extends 减少 tsconfig.json 样板（p343）

> [!note] 做法
> **在根目录建一个「base」tsconfig.json，让各子项目的 tsconfig.json 去 `extends` 它：**

```json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "declarationMap": true,
    "lib": ["es2015", "es2016.array.include"],
    "rootDir": ".",
    "sourceMap": true,
    "strict": true,
    "target": "es5",
  }
}
```

子项目：

```json
{
  "extends": "../tsconfig.base",
  "include": [
    "./**/*.ts"
  ],
  "references": [
    {
      "path": "../myReferencedProject",
      "prepend": true
    }
  ],
}
```

### 12.6 Error Monitoring（p344）

> [!note] 缺口
> **TS 在编译期警告你错误，但你还需要一种手段去发现用户在运行时遇到的异常**，这样才能（在编译期预防，或至少修掉导致运行时错误的那个 bug）。
> **用 Sentry 或 Bugsnag 之类的错误监控工具上报并汇总运行时异常。**

### 12.7 Running TypeScript on the Server（p344）

> [!note] 做法
> **把代码编译到 ES2015 JS（若目标是老 NodeJS 版本则编译到 ES5），并把 `module` 设为 `commonjs`：**

```json
{
  "compilerOptions": {
    "target": "es2015",
    "module": "commonjs"
  }
}
```

> [!note] 效果与配套
> **这会把你的 ES2015 `import` / `export` 分别编译成 `require` / `module.exports`，代码无需进一步打包就能在 NodeJS 上跑。**
> **若用了 source map（你该用！），需要把 source map 喂给你的 NodeJS 进程** —— 装 NPM 上的 `source-map-support` 包并照其说明配置即可。**PM2、Winston、Sentry 这类进程监控/日志/错误上报工具大多内建支持 source map。**

> [!warning] 原文笔误标注（p333）
> 语料此处作 “Chrome DevtTools”，应为 **Chrome DevTools**。

### 12.8 Running TypeScript in the Browser（p344）

> [!abstract] 第一步：选模块系统（p344–345）
> **经验法则：发布给别人用的库（如发到 NPM）时坚持 `umd`，以最大化与各种模块打包器的兼容性。**
> 若只是自用、不发布到 NPM，则取决于你用的打包器（**Webpack 和 Rollup 最适合 ES2015 模块，Browserify 要求 CommonJS 模块**）：
>
> | 场景 | `module` 设置 |
> |---|---|
> | 用 SystemJS 模块加载器 | `systemjs` |
> | 用 ES2015 感知的打包器（Webpack / Rollup） | `es2015` 或更高 |
> | 用 ES2015 感知的打包器 + 代码里有 dynamic imports | `esnext` |
> | 为其他项目构建库、且 `tsc` 之后没有额外构建步骤 | `umd`（最大化与不同加载器的兼容性） |
> | 用 CommonJS 打包器（Browserify） | `commonjs` |
> | 用 RequireJS 或其他 AMD 加载器 | `amd` |
> | 想让顶层导出全局挂在 `window` 上 | `none`（**注意：若你的代码处于 module mode，TSC 仍会编译成 commonjs** —— 见「Module Mode Versus Script Mode」） |

> [!note] 第二步：配构建流水线（p346）
> **把全部 TS 编译成单个 JS 文件（通常叫 bundle）或一组 JS 文件。**
> **小项目可以用 TSC 的 `outFile` flag，但该 flag 只能生成 SystemJS 和 AMD bundle；而且 TSC 不像 Webpack 那样支持构建插件和智能代码分割**，很快你就会想要更强大的打包器。
> **所以前端项目从一开始就该用更强大的构建工具。** 各工具的 TS 插件：
>
> | 构建工具 | TS 插件 |
> |---|---|
> | Webpack | `ts-loader` |
> | Browserify | `tsify` |
> | Babel | `@babel/preset-typescript` |
> | Gulp | `gulp-typescript` |
> | Grunt | `grunt-ts` |

> [!tip] 优化 JS bundle 的简要建议（非 TS 专属，p346–347）
> 1. **保持代码模块化，避免隐式依赖**（比如往 `window` 全局或其他全局上挂东西），**这样构建工具才能更准确地分析项目的依赖图**。
> 2. **用 dynamic imports 懒加载首屏不需要的代码**，避免不必要地阻塞页面渲染。
> 3. **利用构建工具的自动代码分割**，避免一次加载太多 JS 拖慢页面。
> 4. **要有测量页面加载时间的策略**（合成的，或理想情况下用真实用户数据）。**应用变大后初始加载会越来越慢，只有能测量才能优化。New Relic、Datadog 这类工具在这里非常宝贵。**
> 5. **让生产构建尽可能接近开发构建** —— 两者差异越大，越多「只在生产出现」的难修 bug。
> 6. **最后，为浏览器缺失特性准备 polyfill 策略**（每个 bundle 里带一套标准 polyfill，或按用户浏览器支持情况动态下发）。

### 12.9 Publishing Your TypeScript Code to NPM（p347）

> [!note] 四条最佳实践（p347）
> 1. **生成 source map**，方便调试你自己的代码。
> 2. **编译到 ES5**，方便别人构建和运行你的代码。
> 3. **谨慎选择编译到的模块格式**（UMD / CommonJS / ES2015 等）。
> 4. **生成类型声明**，让其他 TS 用户有类型可用。

```json
{
"compilerOptions": {
  "declaration": true,
  "module": "umd",
  "sourceMaps": true,
  "target": "es5"
  }
}
```

> [!warning] 原文笔误标注（p348）
> 上例中 `"sourceMaps": true` 应为 **`"sourceMap": true`**（单数），见第 332 页表 12-1 与第 343 页的 base 配置。

> [!note] 用 ignore 文件控制发布与提交内容（p348）
> **在 `.npmignore` 里把 TS 源码拉黑，避免撑大包体；在 `.gitignore` 里排除生成产物，避免污染仓库：**
> ```
> # .npmignore

> *.ts # Ignore .ts files
> !*.d.ts # Allow .d.ts files
> # .gitignore

> *.d.ts # Ignore .d.ts files
> *.js # Ignore .js files
> ```
>
> **如果你遵循了推荐的 `src/` + `dist/` 目录约定，ignore 文件可以更简单：**
> ```
> # .npmignore

> src/ # Ignore source files
> # .gitignore

> dist/ # Ignore generated files
> ```

> [!note] package.json 收尾（p348–349）
> **加 `"types"` 字段声明本包自带类型声明（非强制，但对使用 TS 的消费者是个有用提示），并加一个发布前构建的脚本，确保包的 JS、类型声明与 source map 始终与编译它们的 TS 同步：**
> ```json
> {
>   "name": "my-awesome-typescript-project",
>   "version": "1.0.0",
>   "main": "dist/index.js",
>   "types": "dist/index.d.ts",
>   "scripts": {
>     "prepublishOnly": "tsc -d"
>   }
> }
> ```
> **现在 `npm publish` 时 NPM 会自动把你的 TS 编译成一种格式：TS 用户可享受完整类型安全，JS 用户（若编辑器支持）也能获得一定的类型安全。**

### 12.10 Triple-Slash Directives（p349）

> [!note] 定位
> **TS 有一个鲜为人知、很少使用、且大多已过时的特性叫 triple-slash directives。** 它们是**特殊格式的 TS 注释，充当给 TSC 的指令**。种类若干，本节只讲两种：
> - **`types`** —— 用于省略「仅类型使用」的完整模块导入；
> - **`amd-module`** —— 用于给生成的 AMD 模块命名。
> 完整参考见附录 E。

#### 12.10.1 The types Directive（p349）

> [!note] 背景：import elision（导入省略）
> **从模块里 import 东西时，TS 并不总需要生成 import / require 调用。如果一个 import 语句的导出只在模块的类型位置被使用（即你只是从模块导入了一个类型），TS 就不会为这个 import 生成任何 JS 代码——可以认为它只存在于类型层面。这个特性叫 import elision。**

> [!warning] 规则的例外：用于副作用的导入（p350）
> **如果你导入整个模块（没有导入具体的导出，也没有用通配符），这个 import 会在编译时生成 JS 代码。** 例如你想确保某个定义在 script-mode 模块里的 ambient 类型在你的程序中可用（就像在「Safely Extending the Prototype」里做的）：
> ```typescript
> // global.ts
> type MyGlobal = number

> // app.ts
> import './global'
> ```
> 用 `tsc app.ts` 编译后你会发现 `./global` 这个 import **没有被省略**：
> ```javascript
> // app.js
> import './global'
> ```

> [!tip] 遇到这种情况，先试两条更好的路（p350）
> 1. **确认你的 import 真的需要副作用**，且**没有别的方式能把代码写得更明确到底引入了哪个值或类型**（例如用 `import {MyType} from './global'`——**TS 会帮你省略它**——而不是 `import './global'`）。
> 2. **或者看能不能把这个 ambient 类型放进 tsconfig.json 的 `types` / `files` / `include` 字段，干脆不用 import。**

> [!note] 实在不行才用 `types` 指令（p350–351）
> **triple-slash directive 就是三个斜杠 `///` 加上若干 XML 标签之一，每种标签有自己的必填属性。** `types` 指令长这样：
> ```typescript
> /// <reference types="./global" />
> ```
> 声明依赖一个 `@types/jasmine/index.d.ts`：
> ```typescript
> /// <reference types="jasmine" />
> ```
>
> **你大概不会经常用到这个指令。如果真的常用，也许该重新思考你在项目里是如何使用类型的，考虑有没有办法减少对 ambient 类型的依赖。**

#### 12.10.2 The amd-module Directive（p351）

> [!note] 场景
> **当把 TS 编译到 AMD 模块格式（tsconfig 里 `{"module": "amd"}`）时，TS 默认生成匿名的 AMD 模块。用 AMD triple-slash 指令可以给产出的模块命名。**

原始代码：

```typescript
export let LogService = {
  log() {
    // ...
  }
}
```

编译到 amd 格式，TSC 生成：

```javascript
define(['require', 'exports'], function(require, exports) {
  exports.__esModule = true
  exports.LogService = {
    log() {
      // ...
    }
  }
})
```

> [!note] 观察
> **熟悉 AMD 格式的话你会注意到，这是一个匿名 AMD 模块。** 要给它命名，使用 `amd-module` triple-slash 指令：

```typescript
/// <amd-module name="LogService" />
export let LogService = {

  log() {
    // ...
  }
}
```

重新编译到 AMD 格式：

```javascript
/// <amd-module name='LogService' />
define('LogService', ['require', 'exports'], function(require, exports) {
  exports.__esModule = true
  exports.LogService = {
    log() {
      // ...
    }
  }
})
```

> [!tip] 结论
> **编译到 AMD 模块时，用 `amd-module` 指令让你的代码更易打包和调试**（或者，如果可以的话，换成更现代的模块格式比如 ES2015 modules）。

### 12.11 Summary（p352）

> [!abstract] 本章回顾
> 覆盖**在浏览器或服务器上生产化构建与运行 TS 应用所需的一切**：
> - 如何选择要编译到的 JS 版本；
> - 如何把库标记为环境里可用（以及缺失时如何 polyfill）；
> - 如何构建并 ship source map，方便生产调试与本地开发；
> - 如何把 TS 项目模块化以保持编译速度；
> - 最后：**如何在服务端和浏览器运行 TS 应用、如何发布到 NPM 供他人使用、import elision 如何工作，以及（对 AMD 用户）如何用 triple-slash 指令给模块命名。**

> [!note] 原书脚注（p353）
> **如果你用了 TSC 不会转译、而目标环境也不支持的语言特性，通常可以找到一个 Babel 插件替你转译。** 搜 “babel plugin <feature name>” 找最新的插件。

## 第 13 章 Conclusion（p354）

> [!abstract] 全书总回顾（作者自述覆盖的范围）
> - 类型是什么、为什么有用；**TSC 如何工作**；
> - TS 支持哪些类型；**TS 类型系统如何处理推断、可赋值性、细化（refinement）、类型拓宽（widening）与完整性（totality）**；
> - **上下文类型（contextual typing）的规则**；**型变（variance）如何工作**；如何使用类型操作符；
> - 函数、类、接口；**迭代器（iterator）、可迭代对象（iterable）与生成器（generator）**；重载；**多态类型**；mixins；**装饰器**；以及**偶尔为了赶 deadline 而牺牲安全性时可使用的各种逃生舱（escape hatches）**；
> - **安全地处理异常的各种方式及其权衡**；**如何用类型让并发、并行与异步程序变得安全**；
> - 在 **Angular 与 React** 等流行框架中使用 TS；**namespace 与 module 如何工作**；
> - 在前端与后端使用、构建、部署 TS；**如何渐进迁移代码到 TS**；**如何使用类型声明**；**如何发布代码到 NPM 供他人使用**；**如何安全使用第三方代码**；**如何构建 TS 项目**。

> [!note] 作者的期望
> 希望**感染你静态类型的福音**：希望你**有时会在实现之前先用类型勾勒程序**，希望你**获得了关于「如何用类型让应用更安全」的深层直觉理解**，希望你**至少有一点点改变了对世界的看法，现在写代码时会用类型思考**。
> **去教别人 TypeScript 吧。为安全发声，让你公司和朋友的代码更好写、更有趣。**
> **最后，继续探索。** TS 大概不是你的第一门语言，也不会是最后一门。**持续学习新的编程方式、新的类型思考方式、以及安全与易用之间权衡的新思路。**

> [!tip] 复习建议
> 读完正文后回到本笔记的「目录概览」，按「核心 / 重点」优先级重刷第 3、4、5、6 章与第 11、12 章。

## 附录（p356）

### 附录 A. Type Operators（p356）

> [!abstract] 定位
> **TS 支持一整套用于操作类型的类型操作符。** 表 A-1 是速查参考。

> [!info] 建议复习原书图表：第 357 页 - 表 A-1 Type operators
> 一句话概括：一张「类型操作符 / 语法 / 用在哪 / 见哪一节」的速查表；
> 核心结论是**类型层面的运算能力（查询、取键、查属性、映射、增删修饰符、条件、断言、守卫）与值层面的表达式一一对应，复习时应成对记忆**。

| Type operator | Syntax | Use it on | 见章节 |
|---|---|---|---|
| Type query | `typeof`, `instanceof` | Any type | 「Refinement」、「Classes Declare Both Values and Types」 |
| Keys | `keyof` | Object types | 「The keyof operator」 |
| Property lookup | `O[K]` | Object types | 「The keying-in operator」 |
| Mapped type | `[K in O]` | Object types | 「Mapped Types」 |
| Modifier addition | `+` | Object types | 「Mapped Types」 |
| Modifier subtraction | `-` | Object types | 「Mapped Types」 |
| Read-only modifier | `readonly` | Object types, array types, tuple types | 「Objects」、「Classes and Inheritance」、「Read-only arrays and tuples」 |
| Optional modifier | `?` | Object types, tuple types, function parameter types | 「Objects」、「Tuples」、「Optional and Default Parameters」 |
| Conditional type | `?` | Generic types, type aliases, function parameter types | 「Conditional Types」 |
| Nonnull assertion | `!` | Nullable types | 「Nonnull Assertions」、「Definite Assignment Assertions」 |
| Generic type parameter default | `=` | Generic types | 「Generic Type Defaults」 |
| Type assertion | `as`, `<>` | Any type | 「Type Assertions」、「The const type」 |
| Type guard | `is` | Function return types | 「User-Defined Type Guards」 |

> [!note] 记忆要点
> 本表把散落在第 3–6 章的类型操作符集中起来了：**`keyof` / `O[K]` / `[K in O]` / `+`/`-` 属于对象类型层面；`?`（条件）/ `=`（泛型默认）属于泛型层面；`!` / `as` / `<>` 属于逃生舱；`is` 属于 **类型守卫**。**

### 附录 B. Type Utilities（p358）

> [!abstract] 定位
> **TS 的类型工具（type utilities）随其标准库一起发布。** 表 B-1 枚举了写作时所有可用的工具。**最新参考见 `es5.d.ts`。**

> [!info] 建议复习原书图表：第 358 页 - 表 B-1 Type utilities
> 一句话概括：一张「类型工具 / 用在哪 / 作用」的速查表；
> 核心结论是**所有工具类型都可以用附录 A 的操作符自己实现一遍**，它们是「映射类型 + 条件类型 + `infer`」的组合封装。

| Type utility | Use it on | Description |
|---|---|---|
| `ConstructorParameters` | Class constructor types | A tuple of a class constructor’s parameter types |
| `Exclude` | Union types | Exclude a type from another type |
| `Extract` | Union types | Select a subtype that’s assignable to another type |
| `InstanceType` | Class constructor types | The instance type you get from new-ing a class constructor |
| `NonNullable` | Nullable types | Exclude `null` and `undefined` from a type |
| `Parameters` | Function types | A tuple of a function’s parameter types |
| `Partial` | Object types | Make all properties in an object optional |
| `Pick` | Object types | A subtype of an object type, with a subset of its keys |
| `Readonly` | Array, Object, and Tuple types | Make all properties in an object read-only, or make an array or tuple read-only |
| `ReadonlyArray` | Any type | Make an immutable array of the given type |
| `Record` | Object types | A map from a key type to a value type |
| `Required` | Object types | Make all properties in an object required |
| `ReturnType` | Function types | A function’s return type |

### 附录 C. Scoped Declarations（p359）

> [!note] 定位
> **TS 声明拥有一整套建模类型与值所需的行为，并且像 JS 一样可以以多种方式重载。** 本附录覆盖其中两类行为：
> 1. **哪些声明会生成类型（哪些生成值）；**
> 2. **哪些声明可以被合并。**

#### C.1 Does It Generate a Type?（p359）

> [!info] 建议复习原书图表：第 359 页 - 表 C-1 Does the declaration generate a type?
> 一句话概括：一张「关键字 → 是否生成类型 / 是否生成值」的两列速查表；
> 核心结论是**`class` 与 `enum` 同时生成类型和值，`function` / `const` / `let` / `var` / `namespace` 只生成值，`interface` / `type` 只生成类型**。

| Keyword | Generates a type? | Generates a value? |
|---|---|---|
| `class` | Yes | Yes |
| `const`, `let`, `var` | No | Yes |
| `enum` | Yes | Yes |
| `function` | No | Yes |
| `interface` | Yes | No |
| `namespace` | No | Yes |
| `type` | Yes | No |

> [!warning] 易错点
> **`namespace` 只生成值、不生成类型**（第 10 章里 namespace 常用于「给 class / enum / function 附带类型」，靠的是与别的声明合并）；**`function` 也只生成值**——想拿到函数类型要用 `typeof fn`。

#### C.2 Does It Merge?（p359）

> [!info] 建议复习原书图表：第 360 页 - 表 C-2 Can the declaration be merged?
> 一句话概括：与第 302 页表 10-1 相同的「声明种类 × 声明种类」可合并性矩阵（本附录重印便于速查）；
> 核心结论是**「竖列 Value / Class / Enum / Function / Type alias / Interface / Namespace」与「横行同类」交叉处的 Yes 即为可合并组合：Value↔Type alias、Value↔Interface、Value↔Namespace、Class↔Interface、Class↔Namespace、Enum↔Namespace、Function↔Type alias / Interface / Namespace、Interface↔Interface / Namespace、Namespace↔Namespace、Module↔Module**。

> [!note] 合并矩阵速读（按行 = From，列 = To）
> | From ↓ / To → | Value | Class | Enum | Function | Type alias | Interface | Namespace | Module |
> |---|---|---|---|---|---|---|---|---|
> | **Value** | No | No | No | No | **Yes** | **Yes** | **Yes** | — |
> | **Class** | — | No | No | No | No | **Yes** | **Yes** | — |
> | **Enum** | — | — | **Yes** | No | No | No | **Yes** | — |
> | **Function** | — | — | — | No | **Yes** | **Yes** | **Yes** | — |
> | **Type alias** | — | — | — | — | No | No | **Yes** | — |
> | **Interface** | — | — | — | — | — | **Yes** | **Yes** | — |
> | **Namespace** | — | — | — | — | — | — | **Yes** | — |
> | **Module** | — | — | — | — | — | — | — | **Yes** |

> [!tip] 为什么这值得单独复习（p360）
> **声明合并是 TS 的核心行为。善用它来创建更丰富的 API、更好地模块化代码、并让代码更安全。**

### 附录 D. Recipes for Writing Declaration Files for Third-Party JavaScript Modules（p361）

> [!note] 定位
> **本附录覆盖在给第三方模块写类型时反复出现的若干关键积木与模式。** 想深入讨论如何给第三方代码写类型，见「JavaScript That Doesn’t Have Type Declarations on DefinitelyTyped」。
> **因为模块声明文件必须放在 `.d.ts` 里、因而不能包含值，所以声明模块类型时必须用 `declare` 关键字来断言「你的模块确实导出了该类型的值」。**

> [!info] 建议复习原书图表：第 361 页 - 表 D-1 TypeScript and its type-only equivalents
> 一句话概括：一张「`.ts` 写法 ↔ `.d.ts` 写法」的对照表；
> 核心结论是**值类声明（`var`/`let`/`const`/`function`/`class`/`namespace`）在 `.d.ts` 里一律加 `declare` 关键字，而类型类声明（`type` / `interface`）写法完全不变**。

| `.ts` | `.d.ts` |
|---|---|
| `var a = 1` | `declare var a: number` |
| `let a = 1` | `declare let a: number` |
| `const a = 1` | `declare const a: 1` |
| `function a(b) { return b.toFixed() }` | `declare function a(b: number): string` |
| `class A { b() { return 3 } }` | `declare class A { b(): number }` |
| `namespace A {}` | `declare namespace A {}` |
| `type A = number` | `type A = number` |
| `interface A { b?: string }` | `interface A { b?: string }` |

#### D.1 Types of Exports（p362）

> [!note] 总原则
> **你的模块是用 global、ES2015 还是 CommonJS 导出，会影响你如何写声明文件。**

##### D.1.1 Globals（p362）

> [!note] 适用
> **如果你的模块只往全局命名空间赋值、并不真的导出任何东西**，就创建一个 **script-mode 文件**（见「Module Mode Versus Script Mode」），并**给变量、函数、类声明加 `declare` 前缀**（**其他种类的声明——`enum`、`type` 等——保持不变**）：

```typescript
// Global variable
declare let someGlobal: GlobalType

// Global class
declare class GlobalClass {}

// Global function
declare function globalFunction(): string

// Global enum
enum GlobalEnum {A, B, C}

// Global namespace
namespace GlobalNamespace {}

// Global type alias
type GlobalType = number

// Global interface
interface GlobalInterface {}
```

> [!tip] 效果（p363）
> **这些声明对项目里的每个文件都全局可用，无需显式 import。** 例如你可以在任何文件里直接用 `someGlobal` 而不必先 import；**但在运行时，`someGlobal` 必须真的被赋到全局命名空间上**（浏览器里是 `window`，NodeJS 里是 `global`）。

> [!warning] 保持 script mode
> **小心不要在声明文件里出现 import 和 export，以保证文件处于 script mode。**

##### D.1.2 ES2015 Exports（p363）

> [!note] 做法
> **如果你的模块用 ES2015 导出（即 `export` 关键字），只需把 `declare`（断言某个全局变量已定义）替换成 `export`（断言某个 ES2015 binding 被导出）：**

```typescript
// Default export
declare let defaultExport: SomeType
export default defaultExport

// Named export
export class SomeExport {
  a: SomeOtherType
}

// Class export
export class ExportedClass {}

// Function export
export function exportedFunction(): string

// Enum export
enum ExportedEnum {A, B, C}

// Namespace export
export namespace SomeNamespace {
  let someNamespacedExport: number
}

// Type export
export type SomeType = {
  a: number
}

// Interface export
export interface SomeOtherType {
  b: string
}
```

##### D.1.3 CommonJS Exports（p364）

> [!note] 背景与做法
> **CommonJS 在 ES2015 之前是事实上的模块标准，写作时仍是 NodeJS 的标准。它也用 `export` 关键字，但语法略有不同：**
> ```typescript
> declare let defaultExport: SomeType
> export = defaultExport
> ```
> **注意我们是「赋值给」`export`，而不是像 ES2015 导出那样把 `export` 当修饰符用。**

> [!warning] 限制
> **一个第三方 CommonJS 模块的类型声明只能包含恰好一个 export。要导出多个东西，就要利用声明合并（见附录 C）。** 例如，要「导出多个东西且没有 default export」，做法是**导出一个单独的 namespace**。

**多个命名导出、没有 default export（p364）：**

```typescript
declare namespace MyNamedExports {
  export let someExport: SomeType
  export type SomeType = number
  export class OtherExport {
    otherType: string
  }
}
export = MyNamedExports
```

**既有 default export 又有命名导出（p365）：同样利用声明合并：**

```typescript
declare namespace MyExports {
  export let someExport: SomeType
  export type SomeType = number
}
declare function MyExports(a: number): string
export = MyExports
```

##### D.1.4 UMD Exports（p364）

> [!note] 做法
> **给 UMD 模块写类型几乎与给 ES2015 模块写类型完全相同。唯一区别是：如果你想让模块对 script-mode 文件全局可用（见「Module Mode Versus Script Mode」），要用特殊的 `export as namespace` 语法。**

```typescript
// Default export
declare let defaultExport: SomeType
export default defaultExport

// Named export
export class SomeExport {
  a: SomeType
}

// Type export
export type SomeType = {
  a: number
}

export as namespace MyModule
```

> [!note] 效果（p365）
> **注意最后一行——如果你项目里有 script-mode 文件，现在可以直接在全局 `MyModule` namespace 上使用该模块，无需先 import：**
> ```typescript
> let a = new MyModule.SomeExport
> ```

#### D.2 Extending a Module（p365）

> [!warning] 作者的劝告
> **扩展一个模块的类型声明比「给模块写类型」少见，可能在写 JQuery 插件或 Lodash mixin 时遇到。尽量避免这么做，考虑改用独立模块**——即：**用普通函数代替 Lodash mixin；至于 JQuery 插件——等等，你为什么还在用 JQuery？**

##### D.2.1 Globals（p365）

> [!note] 做法
> **想扩展另一个模块的全局 namespace 或 interface，只需创建一个 script-mode 文件（见「Module Mode Versus Script Mode」）并增强它。注意这只对 interface 和 namespace 有效，因为 TS 会替你合并它们。**

示例：给 JQuery 加一个 `marquee` 方法。

```shell
npm install jquery --save
npm install @types/jquery --save-dev
```

新建 `jquery-extensions.d.ts`，把 `marquee` 加到 JQuery 的全局 `JQuery` interface 上（作者靠翻阅其类型声明发现 JQuery 把方法定义在 `JQuery` interface 上）：

```typescript
interface JQuery {
  marquee(speed: number): JQuery<HTMLElement>
}
```

之后在任何使用 JQuery 的文件里都能用 `marquee`（当然，你还得补上 `marquee` 的运行时实现）：

```typescript
import $ from 'jquery'
$(myElement).marquee(3)
```

> [!note] 关联
> **这与「Safely Extending the Prototype」里扩展内建全局用的是同一套手法。**

##### D.2.2 Modules（p366）

> [!warning] 三个坑（p366）
> **扩展模块导出更棘手、坑更多：你要①正确地给扩展写类型；②在运行时以正确的顺序加载模块；③当被扩展模块的类型声明结构变化时，记得同步更新你扩展的类型。**

示例：给 React 声明一个新导出。

```shell
npm install react --save
npm install @types/react --save-dev
```

```typescript
import {ReactNode} from 'react'

declare module 'react' {
  export function inspect(element: ReactNode): void
}
```

> [!note] 与扩展 globals 的区别
> **不像扩展 globals 的例子，这里你的扩展文件处于 module mode 还是 script mode 都无所谓。**

> [!note] 扩展某个具体导出（以 React.Component 为例，p367）
> 写作时 React 的类型声明把 `React.Component` 声明为 **一个 interface 加一个 class，两者合并成单个 UMD 导出**：
> ```typescript
> export = React
> export as namespace React
>
> declare namespace React {
>   interface Component<P = {}, S = {}, SS = any>
>     extends ComponentLifecycle<P, S, SS> {}
>   class Component<P, S> {
>     constructor(props: Readonly<P>)
>     // ...
>   }
>   // ...
> }
> ```
>
> 用 `reducer` 方法扩展 `Component`，在项目根目录的 `react-extensions.d.ts` 里写：
> ```typescript
> import 'react'
>
> declare module 'react' {
>   interface Component<P, S> {
>     reducer(action: object, state: S): S
>   }
> }
> ```
>
> 逐条解释（p368）：
> 1. **我们 `import 'react'`，把扩展文件切进 module mode**——消费 React 模块需要这个模式。**注意还有别的切法：import 别的什么、export 点什么、或 `export {}`——不必非得 import `'react'`。**
> 2. **我们声明 `'react'` 模块，向 TS 表明我们要为这个具体 import 路径声明类型。**
> 3. **因为已经装了 `@types/react`（它为完全相同的 `'react'` 路径定义了导出），TS 会把这个模块声明与 `@types/react` 提供的那个合并。**
> 4. **我们通过声明自己的 `Component` interface 来增强 React 提供的 `Component` interface。按 interface 合并的规则（「Declaration Merging」），我们的声明必须使用与 `@types/react` 中完全相同的签名。**
> 5. 最后声明 `reducer` 方法。

声明完这些类型（并假设已在某处实现了对应运行时行为）后，就能以类型安全的方式声明带内建 reducer 的 React 组件：

```typescript
import * as React from 'react'

type Props = {
  // ...
}

type State = {
  count: number
  item: string
}

type Action =
  | {type: 'SET_ITEM', value: string}
  | {type: 'INCREMENT_COUNT'}

  | {type: 'DECREMENT_COUNT'}

class ShoppingBasket extends React.Component<Props, State> {
  reducer(action: Action, state: State): State {
    switch (action.type) {
      case 'SET_ITEM':
        return {...state, item: action.value}
      case 'INCREMENT_COUNT':
        return {...state, count: state.count + 1}
      case 'DECREMENT_COUNT':
        return {...state, count: state.count - 1}
    }
  }
}
```

> [!warning] 作者的收尾劝告（p369）
> **如本节开头所说，尽量避免这个模式（尽管它很酷），因为它会让你的模块变脆并依赖加载顺序。请改用组合（composition）：让你的扩展去消费它所扩展的模块，并导出一个包装器，而不是去修改那个模块。**

### 附录 E. Triple-Slash Directives（p370）

> [!abstract] 定义
> **Triple-slash directives 只是 TS 会去查找的普通 JS 注释**，用途包括**为特定文件调整编译器设置**，或**表明你的文件依赖另一个文件**。**把指令放在文件顶部、任何代码之前。**
> **每个指令都是三个斜杠 `///` 后跟一个 XML 标签：**
> ```typescript
> /// <directive attr="value" />
> ```

> [!info] 建议复习原书图表：第 371 页 - 表 E-1 Triple-slash directives
> 一句话概括：列出最常用的四条指令及其语法与用途（`amd-module` / `lib` / `path` / `type`）；
> 核心结论是**这些指令基本都被 tsconfig.json 或常规 `import` 取代了，日常几乎不该用**。

| Directive | Syntax | Use it to… |
|---|---|---|
| `amd-module` | `<amd-module name="MyComponent" />` | Declare export names when compiling to AMD modules |
| `lib` | `<reference lib="dom" />` | Declare which of TypeScript’s built-in libs your type declarations depend on |
| `path` | `<reference path="./path.ts" />` | Declare which TypeScript files your module depends on |
| `type` | `<reference types="./path.d.ts" />` | Declare which type declaration files your module depends on |

> [!note] 逐条补充（p370–371）
> - **`amd-module`**：见「The amd-module Directive」。
> - **`lib`**：**向 TS 表明你的模块依赖哪些 TS libs**（项目没有 tsconfig.json 时可能需要）。**在 tsconfig.json 里声明依赖的 libs 几乎总是更好的选择。**
> - **`path`**：**用 TSC 的 `outFile` 选项时，用 `path` 指令声明对另一个文件的依赖，使该文件在编译输出中排在依赖它的文件之前。如果你的项目用 imports/exports，你大概永远用不到这个指令。**
> - **`type`**：见「The types Directive」。

> [!info] Internal Directives（p371）
> **你大概永远不会在自己的代码里用到 `no-default-lib` 指令**：`<reference no-default-lib="true" />` —— **告诉 TS 对该文件不使用任何 libs。**

> [!warning] Deprecated Directives（p371）
> **永远不要用 `amd-dependency` 指令**（`<amd-dependency path="./a.ts" name="MyComponent" />`），**改用常规 `import`。**

### 附录 F. TSC Compiler Flags for Safety（p373）

> [!tip] 完整列表
> **完整的编译器 flag 列表见 TypeScript Handbook 网站。**
> **每个 TS 版本都会引入新的检查项，让你能从代码里榨出更多安全性。其中带 `strict` 前缀的一部分被打包进 `strict` flag；你也可以逐个 opt-in 这些 strict flag。**

> [!info] 建议复习原书图表：第 374 页 - 表 F-1 TSC safety flags
> 一句话概括：列出写作时所有与安全性相关的编译 flag 及其作用；
> 核心结论是**开 `strict` 就等于一次性打开 `noImplicitAny` / `noImplicitThis` / `strictNullChecks` / `strictPropertyInitialization` / `strictBindCallApply` / `strictFunctionTypes` 等一批检查**，迁移期可逐个打开。

| Flag | Description |
|---|---|
| `alwaysStrict` | Emit `'use strict'`. |
| `noEmitOnError` | Don’t emit JavaScript when your code has type errors. |
| `noFallthroughCasesInSwitch` | Make sure that every switch case either returns a value or breaks. |
| `noImplicitAny` | Error when a variable’s type is inferred as `any`. |
| `noImplicitReturns` | Make sure that every code path in every function explicitly returns. See 「Totality」. |
| `noImplicitThis` | Error when you use `this` in a function without explicitly annotating the `this` type. See 「Typing this」. |
| `noUnusedLocals` | Warn about unused local variables. |
| `noUnusedParameters` | Warn about unused function parameters. **Prefix your parameter name with `_` to ignore this error.** |
| `strictBindCallApply` | Enforce type safety for `bind`, `call`, and `apply`. See 「call, apply, and bind」. |
| `strictFunctionTypes` | Enforce that functions are contravariant in their parameter and `this` types. See 「Function variance」. |
| `strictNullChecks` | Promote `null` to a type. See 「null, undefined, void, and never」. |
| `strictPropertyInitialization` | Enforce that class properties are either nullable or initialized. See Chapter 5. |

> [!note] 与正文的对应关系（便于回溯）
> | flag | 对应主题 | 本笔记位置 |
> |---|---|---|
> | `noImplicitReturns` | 完整性（totality） | 6.4 |
> | `noImplicitThis` | 给 `this` 加类型 | 4.6 |
> | `strictBindCallApply` | `call` / `apply` / `bind` | 4.5 |
> | `strictFunctionTypes` | 函数型变（**逆变**） | 6.1.2 |
> | `strictNullChecks` | `null` 提升为类型 | 3.8 |
> | `strictPropertyInitialization` | 类属性初始化 | 第 5 章 |
> | `noImplicitAny` | `any` 的推断 | 第 3 章 / 11.2.2 |

### 附录 G. TSX（p375）

> [!note] 定位
> **在底层，TS 暴露了一些钩子（hooks）用于以可插拔的方式给 TSX 定型。这些是 `global.JSX` namespace 上的特殊类型，TS 把它们当作整个程序中 TSX 类型的唯一真相来源。**
> **如果你只是用 React，不需要了解这些底层钩子；但如果你在写一个用 TSX 而不用 React 的 TS 库，本附录是这些钩子的有用参考。**

> [!abstract] 两类 TSX 元素（p375）
> | 类型 | 命名 | 例子 | 定义方式 |
> |---|---|---|---|
> | **Intrinsic elements（内建元素）** | **全小写** | `<li>`、`<h1>`、`<div>` | 内建 |
> | **Value-based elements（基于值的元素）** | **PascalCase** | React（或你用的其他前端框架）创建的元素 | 可定义为函数或类 |

> [!info] 建议复习原书图表：第 376 页 - 图 G-1 The kinds of TSX elements
> 一句话概括：把 TSX 元素分成 intrinsic（小写、内建）与 value-based（PascalCase、用户定义）两类；
> 核心结论是**TS 靠 `global.JSX` namespace 上的一组特殊类型来分别给这两类元素定型**。

> [!note] React 是如何 hook 进 TSX 的（p376–377）
> ```typescript
> declare global {
>   namespace JSX {
>     interface Element extends React.ReactElement<any> {}

>     interface ElementClass extends React.Component<any> {

>       render(): React.ReactNode
>     }
>     interface ElementAttributesProperty {

>       props: {}
>     }
>     interface ElementChildrenAttribute {

>       children: {}
>     }

>     type LibraryManagedAttributes<C, P> = // ...


>     interface IntrinsicAttributes extends React.Attributes {}

>     interface IntrinsicClassAttributes<T> extends React.ClassAttributes<T> {}


>     interface IntrinsicElements {

>       a: React.DetailedHTMLProps<
>         React.AnchorHTMLAttributes<HTMLAnchorElement>,
>         HTMLAnchorElement
>       >
>       abbr: React.DetailedHTMLProps<
>         React.HTMLAttributes<HTMLElement>,
>         HTMLElement
>       >
>       address: React.DetailedHTMLProps<
>         React.HTMLAttributes<HTMLElement>,
>         HTMLElement
>       >
>       // ...
>     }
>   }
> }
> ```

> [!info] 建议复习原书图表：第 376–378 页 - 各 JSX.* 钩子说明
> 一句话概括：逐一解释 `global.JSX` namespace 上每个钩子的含义；
> 核心结论是**只要在全局 JSX namespace 里声明这些类型，你就能 hook 进 TS 对 TSX 的类型检查行为并任意定制**（除非你在写用 TSX 的库，否则大概永远不会碰这些钩子）。

| 钩子 | 含义（React 的对应实现） |
|---|---|
| `JSX.Element` | **value-based TSX 元素的类型。** |
| `JSX.ElementClass` | **value-based 类组件实例的类型。只要你声明一个打算用 `<MyComponent />` 语法实例化的类组件，它的类就必须满足这个 interface。** |
| `JSX.ElementAttributesProperty` | **TS 用来判断「一个组件支持哪些 attribute」所查看的属性名。** 对 React 就是 `props` 属性。**TS 在类实例上查找这个值。** |
| `JSX.ElementChildrenAttribute` | **TS 用来判断「一个组件支持什么类型的 children」所查看的属性名。** 对 React 就是 `children` 属性。 |
| `JSX.IntrinsicAttributes` | **所有 intrinsic 元素都支持的 attribute 集合。** 对 React 就是 `key` attribute。 |
| `JSX.IntrinsicClassAttributes` | **所有类组件（intrinsic 与 value-based 都算）都支持的 attribute 集合。** 对 React 就是 `ref`。 |
| `JSX.LibraryManagedAttributes` | **指定 JSX 元素还能在哪些别的地方声明并初始化属性类型。** 对 React 就是：`propTypes` 作为另一个声明属性类型的地方，`defaultProps` 作为声明属性默认值的地方。 |
| `JSX.IntrinsicElements` | **枚举你在 TSX 里能用的每一种 HTML 元素，把每个元素的 tag 名映射到它的 attribute 类型与 children 类型。** |

> [!warning] 为什么 `IntrinsicElements` 要手工枚举（p378）
> **因为 JSX 不是 HTML**，React 的类型声明必须告诉 TS 某人在 TSX 表达式里可能用到哪些元素；**而且你能在 TSX 里用任何标准 HTML 元素，所以声明必须手工枚举每个元素及其 attribute 类型**（例如 `<a>` 标签的合法 attribute 包括 `href: string` 和 `rel: string`，但**不包括** `value`）**以及它可能拥有的 children 类型。**

---

## 复习检查清单

> [!question] 自检 1：类型系统基础（第 2–3 章）
> 1. TSC 的编译流程是哪三步？类型检查发生在解析 AST 之后还是 emit 之后？
> 2. `any` 与 `unknown` 的区别是什么？为什么 `unknown` 是安全的 `any`？
> 3. `const enum` 与普通 `enum` 的区别？`preserveConstEnums` 是干什么的？
> 4. 数字 enum 的「空洞（hole）」问题出在哪？为什么作者建议尽量别用 enum？
> 5. `{}`、`object`、`Object` 三者的区别与各自的坑？

> [!question] 自检 2：函数（第 4 章）
> 6. 可选参数、默认参数、剩余参数三者的类型写法区别？
> 7. 为什么 `arguments` 在 TS 里不安全？`strictBindCallApply` 解决什么？
> 8. 给 `this` 加类型的写法是什么？`noImplicitThis` 报什么错（错误码）？
> 9. 简写调用签名与写全的调用签名在重载时有什么区别？
> 10. 泛型「何时绑定（bound）」与「在哪里声明」的区别？`filter` 与 `map` 的泛型分别声明在哪？

> [!question] 自检 3：类与接口（第 5 章）
> 11. `interface` 与 `type` 的三点区别？
> 12. 「实现接口」与「继承抽象类」分别适用于什么场景？
> 13. 为什么说类也具有 **结构化类型** 性质？`private` / `protected` 字段的例外是什么？
> 14. 类同时声明值与类型，分别体现在哪？`typeof Class` 拿到的是什么？
> 15. 装饰器的四种签名分别是什么？需要打开哪个编译选项？

> [!question] 自检 4：高级类型（第 6 章，最难）
> 16. 子类型 / 超类型的定义？形状（shape）与数组的协变规则？
> 17. 函数型变的四条规则？`strictFunctionTypes` 影响的是参数还是返回值？
> 18. 类型拓宽（widening）的三种例外？`as const` 的作用？
> 19. 过剩属性检查（excess property checking）什么时候触发、什么时候不触发？
> 20. 可辨识联合（discriminated union）的三要素？ totality 与 `noImplicitReturns` 的关系？
> 21. 映射类型的 `+` / `-` 修饰符怎么用？`Partial` / `Required` / `Readonly` / `Pick` 各自如何用映射类型实现？
> 22. 用户定义类型守卫 `a is string` 与普通返回 `boolean` 的函数有何区别？
> 23. 条件类型的分配律（distributive）是什么？`infer` 用来做什么？
> 24. 三种逃生舱（`as`、`!`、`!:`）分别适用于什么场景？各自的代价？
> 25. 如何用 `string & {readonly brand: unique symbol}` 模拟名义类型？

> [!question] 自检 5：错误与异步（第 7–8 章）
> 26. 处理错误的四种方式及其权衡（返回 null / 抛异常 / 返回异常 / Option 类型）？
> 27. `Option` 类型的 `flatMap` / `getOrElse` 如何避免「层层判空」？
> 28. JS 事件循环的四步？`setTimeout(fn, 0)` 的输出顺序题怎么做？
> 29. 如何用映射类型做出类型安全的 event emitter（`Events` / `WindowEventMap`）？
> 30. 如何用可辨识联合 + `switch` 给 Web Worker 做类型安全协议？

> [!question] 自检 6：框架与工程化（第 9–12 章）
> 31. TSX 的三种 `jsx` 编译模式（react / react-native / preserve）区别？
> 32. Angular 的 `fullTemplateTypeCheck` 放在哪个配置段下？
> 33. `module mode` 与 `script mode` 的判定启发式是什么？
> 34. 为什么优先用 module 而不是 namespace？namespace 编译成什么？
> 35. 动态导入要保持类型安全的两条做法？`module` 必须设成什么？
> 36. `target` / `module` / `lib` 三个设置各自管什么？TSC 会转译但**不会**做什么？
> 37. TSC 的四种产物及其开关？
> 38. Project References 的四个关键字段含义？为什么它能加速？
> 39. `import elision` 是什么？什么情况下 import 不会被省略？
> 40. `.d.ts` 里 `declare` 的作用？CommonJS 声明为什么只能有一个 export？

> [!question] 自检 7：迁移与第三方（第 11 章 + 附录 D）
> 41. 从 JS 迁移到 TS 的五个步骤？`allowJs` / `checkJs` / `@ts-check` / `@ts-nocheck` 分别怎么用？
> 42. TS 在 JS 代码上用的更宽松推断算法有哪三条？
> 43. 第三方模块类型查找的四步算法？`types` 与 `typeRoots` 的区别？
> 44. 给无类型第三方 JS 写声明的四种方案，按安全性排序？
> 45. `export =` 与 `export default` 的区别？`export as namespace` 是干什么的？

> [!question] 自检 8：编译安全 flag（附录 F）
> 46. `strict` 一共打包了哪些 flag？
> 47. `noImplicitReturns` / `noImplicitThis` / `strictBindCallApply` / `strictFunctionTypes` / `strictNullChecks` / `strictPropertyInitialization` 各自报错的场景？
> 48. `noUnusedParameters` 报了但你确实要保留该参数，怎么办？

---

## 相关笔记

- **TypeScript** —— 语言总入口，本笔记的根节点
- **类型系统** —— 第 2、3 章：类型检查器、类型推断、类型拓宽
- **结构化类型** —— 第 3、5、6 章：结构化类型、可赋值性、型变
- **泛型** —— 第 4、6 章：多态、有界多态、泛型默认、条件类型与 `infer`
- **类型推断** —— 第 3、4 章：类型推断、上下文类型、类型拓宽与 `as const`
- **类型守卫** —— 第 6 章：细化（refinement）、用户定义类型守卫 `is`
- **装饰器** —— 第 5 章：四种装饰器签名与 `experimentalDecorators`
- **tsconfig** —— 第 12 章 与附录 F：项目布局、产物、target/module/lib、安全 flag
- **编译选项** —— 附录 F 完整安全 flag 对照表
- **类型安全** —— 第 3、6、11 章：`any` vs `unknown`、逃生舱、第三方代码的类型安全
- **逆变** —— 第 6 章 6.1.2：函数参数与 `this` 的逆变与 `strictFunctionTypes`
- [[图解大模型：生成式AI原理与实战]] —— 同库风格参照笔记

> [!note] 语料覆盖说明
> 本笔记覆盖原书正文第 1–13 章与附录 A–G 的全部实质内容（原书第 379–433 页为 Index 索引与版权/封面说明页，不含实质技术内容，未纳入笔记）。
> 语料中若干处因 PDF 抽取产生的空格/换行问题（如 `node modules` 应为 `node_modules`、数字分隔符与公式拆行）已在正文相应位置以「原文笔误标注」显式标出。
