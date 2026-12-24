---
title: MEAN（MongoDB + Express + AngularJS + Node.js）全栈开发
source: "mean.md"
author: ""
tags:
  - 前端/JavaScript
  - 全栈/MEAN
  - Node.js/Express
  - MongoDB/Mongoose
  - 测试与自动化
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 103831
---

# MEAN（MongoDB + Express + AngularJS + Node.js）全栈开发

> [!abstract] 全书主线
> 一条主线：**用一门语言（JavaScript）打通数据库 → 服务器 → 客户端 UI 三层**。**[[MEAN]] = [[MongoDB]]（数据） + **Express**（服务器框架） + [[AngularJS]]（Web 客户端框架） + **Node.js**（服务器平台）**。
> 三层结构：**数据库 → 服务器逻辑 → 客户端逻辑 → 客户端 UI**。
> 全书的工程脉络：**搭 Express 应用（第 3 章）→ 用 **Mongoose** 建模（第 5 章）→ 用 **Passport** 管用户权限（第 6 章）→ 用 AngularJS 做前端（第 7 章）→ 打通 CRUD 模块（第 8 章）→ 用 Mocha/Chai/SuperTest 测试（第 10 章）→ 用 Grunt/Gulp 做调试与自动化（第 11 章）**。
> 贯穿全书的"胶水"是 **JSON**：**不再需要对数据结构进行串行和并行化操作，只需要使用 JSON 对象来进行数据封装**。

> [!warning] 语料说明（务必先看）
> 1. 本笔记语料由 docx 抽取为纯文本，**部分章节缺失、部分示例表格/图片在抽取中丢失**；凡缺失处均**显式标注"语料缺失"**，不代为编造。
> 2. **原书第 4 章与第 9 章未纳入源文件**（语料中无对应成员），已在文末「未纳入源文件」中说明。
> 3. 语料中保留的命令行、`package.json`、Schema、路由、控制器、测试代码均**按原样保留**；原文少量笔误（如 `Epxress`、`Romaning`）已**显式标注**。
> 4. 本书年代较早，版本号（Express `~4.8.8`、Mongoose `~3.8.15`、AngularJS 1.x、Node.js 0.x/早期 io.js）**按原文保留**，复习时注意与当前生态的差异。

---

## 目录概览

| 章 | 小节 | 核心产出 |
|---|---|---|
| **[[#第1章 MEAN简介]]** | 1.1 三层web应用 · 1.3 MEAN简介 · 1.6 NPM | 四层划分、JSON 直通、NPM 本地/全局与 `--save` |
| **[[#第2章 Node.js入门]]** | 2.1 JavaScript事件驱动程序 · 2.2 JavaScript闭包 · 2.3 Node模块 · 2.4 Node.js web应用开发 | 事件轮询、闭包、CommonJS 五种模块、Connect 中间件 |
| **[[#第3章 使用Express开发web应用]]** | 3.1 简介 · 3.2 安装 · 3.3 第一个应用 · 3.4 三大对象 · 3.5 外部中间件 · 3.6 实现MVC模式 · 3.7 应用配置 · 3.8 环境配置文件 · 3.8 渲染视图（原文编号重复） · 3.9 静态文件服务 · 3.10 配置会话 | 水平/垂直目录结构、`app.route()`、`NODE_ENV`、EJS 渲染、session |
| **[[#第5章 Mongoose入门]]** | 5.1 Mongoose简介 · 5.2 理解Mongoose的模式 · 5.3 扩展Mongoose模式 · 5.4 模型方法自定义 · 5.5 模型的校验 · 5.6 使用Mongoose中间件 · 5.7 使用Mongoose DBRef | ODM、Schema/Model、CRUD、修饰符与虚拟属性、验证器、pre/post、DBRef |
| **[[#第6章 Passport模块管理用户权限]]** | 6.1 Passport · 6.2 理解Passport策略 | `serializeUser`/`deserializeUser`、LocalStrategy、`pbkdf2Sync`、Connect-Flash |
| **[[#第7章 AngularJS简介]]** | 7.1 简介 · 7.2 核心概念 · 7.3 安装 · 7.4 应用结构 · 7.5 引导 · 7.6 MVC实体 · 7.7 路由 · 7.8 服务 · 7.9 管理身份验证 | 双向绑定、依赖注入、Bower、`ngRoute`、Hashbang、`window.user` 填充 |
| **[[#第8章 创建MEAN的CRUD模块]]** | 8.1 CRUD模块简介 · 8.2 配置Express组件 · 8.3 ngResource模块简介 · 8.4 实现AngularJS的MVC模块 · 8.5 最终实现 | Article 模型/控制器/路由、`$resource` 四参数、四个视图、全链路打通 |
| **[[#第10章 MEAN应用的测试]]** | 10.1 JavaScript测试简介 · 10.2 Express应用测试 · 10.3 AngularJS应用测试 | Mocha + Should.js + SuperTest、Jasmine + Karma、`$httpBackend`、Protractor E2E |
| **[[#第11章 MEAN应用的调试与自动化]]** | 11.1 构建工具Grunt · 11.2 Gulp（**语料缺失**） | Gruntfile 三段式、Nodemon、watch/concurrent、`grunt test` |
| **[[#未纳入源文件]]** | 第 4 章 · 第 9 章 | **语料中无对应成员，不做臆造** |

---

## 正文

### 第1章 MEAN简介

> [!tip] 本章定位
> 回答三件事：**MEAN 是什么**（四个字母分别对谁）、**为什么要用它**（一门语言 + 全链路 MVC + JSON 直通）、**怎么装包**（NPM 本地/全局、`package.json`）。
> 本章是全书的环境与概念地基，**NPM 的三组命令（install / uninstall / update）与 `--save` 必须形成肌肉记忆**。

#### 1.1 三层web应用

- **MEAN 是一个强大的 JavaScript 全栈解决方案**：由 **MongoDB（数据）、Express（服务器框架）、AngularJS（Web 客户端框架）、Node.js（服务器平台）** 组成。

| 传统划分 | 现代 Web 开发划分 |
|---|---|
| **数据库** | **数据库** |
| **服务器** | **服务器逻辑** |
| **客户端** | **客户端逻辑** + **客户端 UI** |

> [!note] 关键结论
> **Web 应用大多采用数据库、服务器、客户端三层**；**在现代 web 开发中，它被进一步拆分为数据库、服务器逻辑、客户端逻辑和客户端 UI 四部分**——这个四段划分是后面 MEAN 各组件定位的依据。

#### 1.3 MEAN简介

**MEAN 使用 JavaScript 一种语言驱动程序**，其特点是：

| # | 特点 |
|---|---|
| ① | **整个应用所有部分都支持 MVC，而且必须使用 MVC 架构** |
| ② | **不再需要对数据结构进行串行和并行化操作，只需要使用 JSON 对象来进行数据封装即可** |

> [!note] 核心考点
> 第 ② 条是 MEAN 的**根本收益**：**从 MongoDB 的文档（BSON/JSON）到 Node.js 的对象、再到 AngularJS 前端的模型，全程都是 JSON**，消除了传统栈（如 Java 对象 ↔ SQL 行 ↔ JSON）中反复的序列化/反序列化（**串行与并行化**）转换成本。

> [!info] 语料缺失
> 原文本章在语料中**只保留了 1.1、1.3、1.6 三节**（**1.2、1.4、1.5 在语料中缺失**，推测为各组件简介/环境准备相关内容），笔记不代为补全。

#### 1.6 NPM

**定位**：**Node 只是一个平台，它的功能和 API 将是最小集合**；**想获得更多功能，可以使用模块扩展平台**——**安装模块的方法是使用 NPM 工具**。

**NPM 的两个特性**：

| # | 特性 |
|---|---|
| ① | **作为包注册登记中心**，用于第三方模块的**查阅、下载和安装** |
| ② | **作为命令行界面**，用于**管理项目或系统全局的包** |

> [!note] 安装关系
> **NPM 和 Node.js 一同安装**（装完 Node.js 就有 npm）。

##### 1.6.1 两种安装方式：本地与全局

| 方式 | 说明 |
|---|---|
| **本地（默认）** | **常规做法：将第三方包以本地模式安装到应用目录下的 `node_modules` 文件夹中**——这也是 **NPM 默认的安装方式**。**它不会因为增加一些不必要的全局文件而污染系统** |
| **全局** | **用于安装一些作为全局使用的 Node.js 安装包**，**通常这些包都是一些命令行工具，比如 Grunt**。**全局安装的包可以用于系统中所有 Node.js 应用** |

**全局安装路径**：

| 系统 | 路径 |
|---|---|
| 类 Unix | **`/usr/local/lib/node_modules`** |
| **Windows** | **`C:\Users\%USERNAME%\AppData\Romaning\npm\node_modules`** |

> [!warning] 原文笔误
> 上表 Windows 路径中的 **`Romaning` 应为 `Roaming`**（`%APPDATA%` 即 `AppData\Roaming`）——语料中保留了原书的拼写错误，笔记显式标注不代为修正。

> [!note] 依赖处理
> **如果安装的包存在依赖包，npm 会自动安装其依赖。**

##### 1.6.2 安装 / 删除 / 更新包的命令

```bash
# 在当前应用目录中安装 express
cd my_application
npm install express
# npm 支持多种语义的版本安装：
npm install express@2.x      # 安装 Express 2 的稳定版

# 删除包
npm uninstall <package Unique name>
npm uninstall -g <package Unique name>

# 更新包
npm update <package Unique name>
npm update -g <package Unique name>
```

| 命令 | 作用 | 加 `-g` |
|---|---|---|
| `npm install <pkg>` | 安装包（默认本地） | 全局安装 |
| `npm uninstall <pkg>` | 删除包 | 删除全局包 |
| `npm update <pkg>` | 更新包 | 更新全局包 |

##### 1.6.3 package.json 管理依赖

| 要点 | 说明 |
|---|---|
| 位置 | **放在应用根目录** |
| 格式 | **是一个 JSON 文件** |

```json
{
	"name": "MEAN",
	"version": "0.0.1",
	"dependencies": {
		"express": "latest",
		"grunt": "latest",
	}
}
```

> [!note] 创建方式
> ```bash
> npm init
> ```

| # | 要点 |
|---|---|
| ⑤ | **上述依赖包的版本使用 `latest` 作为关键字**——**为避免在开发周期内应用依赖包不断发生变化，强烈建议指定一个具体的版本号或版本号范围**。原因：**一些包的新版本不一定向前兼容旧版本** |
| ⑥ | **在 `package.json` 目录下执行 `npm install` 安装依赖，依赖包会被安装到本地的 `node_modules` 中** |
| ⑦ | **另一种安装依赖的方法是 `npm update`，这样既能保证所有包都被安装，也能保证安装的包更新到指定的版本（或版本范围）** |

##### 1.6.4 更新 package.json（--save）

**`npm install` 可以在安装包的同时，将包的信息保存到 `package.json` 依赖中**——**只需要在安装包的时候加上 `--save` 参数**：

```bash
npm install express --save
```

> [!warning] 易错点
> 上例中 **`dependencies` 最后一个成员 `"grunt": "latest",` 后多了一个逗号**——**这是原文示例的写法，严格 JSON 不允许尾随逗号**，`npm` 解析时可能报错。笔记保留原样并显式标注。

> [!question] 自测
> 1. MEAN 四个字母分别对应什么？
> 2. 现代 Web 开发的四层划分是什么？
> 3. MEAN 的两大特点是什么？"不再需要串行和并行化"意味着什么？
> 4. NPM 的两个特性？本地安装与全局安装的适用场景？Windows 全局路径？
> 5. `npm uninstall` / `npm update` 加 `-g` 的区别？
> 6. 为什么不建议把依赖版本写成 `latest`？如何将安装同时写入 `package.json`？

---

### 第2章 Node.js入门

> [!tip] 本章定位
> 四条知识线：**事件驱动（为什么快）→ 闭包（回调为何能访问父环境）→ 模块系统（CommonJS 五种模块）→ Connect 中间件（Express 的前身与灵魂）**。
> 必背：**事件轮询 = 单线程无限循环；CommonJS 三件套 `require` / `exports` / `module`；Node 的五类模块查找顺序；中间件 `(req, res, next)` + `app.use()` 的 FIFO 级联**。

#### 2.1 JavaScript事件驱动程序

##### 2.1.1 Javascript事件驱动程序

- **Node.js 利用 JavaScript 的事件驱动来支持平台中的非阻塞操作**，这使得平台**具有了超凡的性能**。
- **JavaScript 是一种事件驱动语言**：**如果某一事件进行了代码注册，当事件触发时，代码便会执行**——这一理念**无缝支持异步代码，同时不阻塞程序其他部分的运行**。

**浏览器的事件模型**（由于 JavaScript 设计之初是为了支持浏览器操作，它基于浏览器事件）：

```html
<input type="button" id="...">
```
```js
var button = document.getElementById("...");
button.addEventListener('click', function() {
    // ...
});
```

> [!note] 关键
> **无论回调中写了什么，`addEventListener` 后的代码都会直接执行，不用等待回调处理完毕。**

**为什么必须异步**：**因为浏览器是单线程的**，所以**如果使用同步编程来实现这个例子，页面的其他部分将会僵死**。

**事件轮询（event loop）机制**：**浏览器使用内循环，即事件轮询，操控线程来执行整个 JavaScript 代码**——**事件轮询是一个由浏览器无限期运行的单线程循环**；**每当触发一个事件，浏览器将其加入事件队列，事件轮询接着从事件队列取出下一个事件，执行事件注册对应的回调函数，接着处理下一个事件**。

```
事件触发器
    ↓
    ↓
事件队列 <----------- 事件轮询（无限循环的单线程）
                              ↓
                              ↓
                        事件处理器
```

> [!info] 建议复习原书图表：事件轮询示意图
> 该图展示"**事件触发器 → 事件队列 → 事件轮询 → 事件处理器**"的闭环；核心结论是**单线程 + 队列 + 无限循环**就能实现并发，这也是 **Node.js** 高并发（非阻塞）的根源。

| 对比 | 浏览器 | Node.js |
|---|---|---|
| 执行的事件来源 | **通常是用户触发的事件** | **执行不同来源的各类事件** |

> [!note] 性能对比
> **使用事件驱动架构可以有效降低服务器负载（apache vs nginx）**，**但是 nginx 的事件轮询架构更加耗费内存**。

#### 2.2 JavaScript闭包

```js
function parent() {
    var message = "hello";
    function child() {
        alert(message);
    }
    return child;
}
var childFn = parent();
childFn();
```

| 要点 | 说明 |
|---|---|
| 现象 | **`childFn` 依然可以访问创建它的函数中的变量** |
| 原因 | **因为闭包不是普通函数，它还包含了函数创建环境** |
| 构成 | **`childFn()` 是一个闭包对象，该对象既包含了 `child()` 函数，也包含了创建该函数时的环境变量** |

**闭包与事件驱动的结合（重点）**：

- **可以创建回调函数，将其作为参数传给事件处理程序**；
- **当事件触发，回调函数被调用**——**就算创建回调函数的父函数已经执行完毕，回调函数依然可操纵父环境中的任一变量**；
- **当进行事件驱动开发时，就不需要将事件内所有状态都传递给事件处理程序**。

> [!note] 核心结论
> 闭包是 Node.js 回调风格能够"**就近捕获上下文**"的语言基础——不需要手动把状态打包进回调参数。

#### 2.3 Node模块

**动因**：**JavaScript 的设计缺陷是公用一个全局空间，同名变量之间会互相覆盖。**

##### 2.3.1 CommonJS模块

**CommonJS 旨在将运行在浏览器之外的 JavaScript 进行标准化**——它解决了很多问题，**包括通过对编写以及包含独立 JavaScript 模块进行规范而解决全局命名空间问题**。

**CommonJS 模块指定的几个关键组件**：

| 组件 | 说明 |
|---|---|
| **`require()`** | **用来将模块加入到应用中** |
| **`exports`** | **这个对象在每个模块中都有**；**当模块加载后，它可以提供对某一段代码的访问** |
| **`module`** | **这个对象原本用于提供模块中的元数据信息**；**它还包含了一个指向 `exports` 对象的指针属性**。常规应用中，**`exports` 对象通常作为独立对象** |

**Node 对 CommonJS 的实现**：**每个模块都会被写进一个单独的 JavaScript 文件中**，并且**每个模块都有其独立的作用域来容纳它们所有的变量**，**模块内的功能用 `exports` 对象进行展示**。

```js
// hello.js —— 方式一：exports.xxx
var mesasge = 'Hello';
// 整个模块只有 sayHello() 方法可以作为 exports 对象的属性暴露给用户
exports.sayHello = function() {
    console.log(message);
}

// server.js —— require() 加载 hello 模块
var hello = require('./hello');
hello.sayHello();
```

```js
// hello.js —— 方式二：module.exports 暴露单个函数
module.exports = function() {
    var message = 'Hello';
    console.log(message);
}

// server.js
var hello = require('./hello');
hello();      // 直接使用，不需要调用作为模块属性的 sayHello()
```

> [!warning] 原文笔误（重要）
> 语料中方式一的 `hello.js` 写作 **`var mesasge = 'Hello';`**（拼写为 `mesasge`），而 `console.log` 里用的是 **`message`**——**同一段示例中变量名前后不一致**。按原文语义应为 `var message = 'Hello';`。笔记保留原样并显式标注矛盾。

| 要点 | 说明 |
|---|---|
| **`exports.x`** | 暴露**多个成员**，使用时 `hello.sayHello()` |
| **`module.exports = fn`** | 暴露**单个函数/对象**，使用时直接 `hello()` |
| 扩展名 | **模块加载时如果省略掉 `.js` 扩展名，Node 会先寻找同名的文件夹，如果找不到，则寻找同名的 `.js` 文件** |
| 价值 | **CommonJS 使 Node.js 进行无限扩展，又不会影响 Node 的核心模块**。开发 Node 应用时并非所有模块都是同一类，通常会遇到好几种（见 2.3.2 - 2.3.5） |

> [!warning] 浏览器不兼容 CommonJS（必考）
> **CommonJS 浏览器用不了，因为不支持 CommonJS 格式。要想让浏览器用上这些模块，必须转换格式。**
> **浏览器不兼容 CommonJS 的根本原因，在于缺少四个 Node.js 环境的变量：`module`、`exports`、`require`、`global`。**
> **Browserify 是目前最常用的 CommonJS 格式转换工具。**

##### 2.3.2 Node.js核心模块

**核心模块是指被编译进 Node 的二进制文件中的模块**——**它被预置在 Node 中**，**提供基本功能：文件访问、HTTP 等**；**要加载核心模块，直接在代码中使用 `require()`**。

```js
fs = require("fs");
fs.readFile("/etc/hosts", "utf-8", function(err, data) {
    if (err) {
    }
    console.log(data);
});
```

##### 2.3.3 Node.js第三方模块

- **NPM 将模块安装到应用根目录的 `node_modules` 下**，然后**就可以像核心模块一样使用第三方模块**。
- **在进行加载的时候，Node 会先在核心模块文件中进行搜索，然后再到 `node_modules` 文件夹中查找**。

```js
var express = require('express');
var app = express();
```

##### 2.3.4 Node.js文件模块

**上述例子都是直接从当前目录获取模块，实际上可从任何目录获取**，**只要加载模块时加上路径**。**绝对路径也可以**。

```js
// 在 server.js 所在目录创建 modules 文件夹，并把 hello.js 移进去
var hello = require('./modules/hello');
```

##### 2.3.5 Node.js文件夹模块

**如何从文件夹加载模块，与从文件加载一样**：

```js
var hello = require('./modules/hello');
```

**解析规则（必背）**：

1. **如果 `modules` 下有一个 `hello` 文件夹，Node 便会在 `hello` 文件夹中搜索 `package.json`**；
2. **如果找到了，Node 将尝试解析它，并查找是否存在一个 `main` 属性**；
3. 若有 `main`，**Node 会尝试加载 `main` 指向的文件**（下例为 `./hello/hello-module.js`）；
4. **如果 `package.json` 不存在或没定义 `main` 属性，Node 默认会去加载 `./hello/index.js` 文件**。

```json
{
	"name": "hello",
	"version": "1.0.0",
	"main": "./hello-module.js"
}
```

> [!note] 五类模块总结
> 核心模块（`require("fs")`）→ 第三方模块（`node_modules`）→ 文件模块（相对/绝对路径）→ 文件夹模块（`package.json` 的 `main` 或 `index.js`）。
> **查找优先级：核心模块 → `node_modules`。**

#### 2.4 Node.js web应用开发

- **Node.js 作为一个平台可以开发各类应用，最常用的是 web 应用开发**。
- **在多个支持 web 应用开发的模块中，最有名的当属 Connect 模块**——**以 Node 底层 API 为核心，Connect 整合了一系列包装程序用以 web 应用框架的开发**。

**一个最基本的 Node web 服务器**（`server.js`）：

```js
var http = require("http");
http.createServer(function(req, res) {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Hello World');
}).listen(3000);
console.log('Server running at ..');
```

```bash
# 进入 server.js 所在目录执行
$ node server
```

> [!note] 引出 Connect 的理由
> **如果要使用这种最基本的 API 完成一个 web 服务器，会很复杂，因此使用 Connect 模块。**

##### 2.4.1 初识Connect模块

- **Connect 是一个拦截所有请求，并以一种更模块化的方法进行拦截处理的模块**。
- **为了实现拦截各种 HTTP 请求，Connect 提供了 API，它使用名为中间件（middleware）的模块化组件，来简化在预定义的 HTTP 请求情景上进行的应用逻辑注册**。
- **Connect 中间件基本以回调函数为主，当 HTTP 请求出现时便开始执行**；**中间件会首先进行一些逻辑处理，然后对请求进行响应，或者调用下一个注册了的中间件**。
- **Connect 也包含一些比较常用的中间件，如日志等**——**只需要按照需要进行中间件自定义即可**。

**调度器（dispatcher）机制**：**Connect 使用 dispatcher（调度器）对象负责处理服务器收到的每个 HTTP 请求，并以级联的方式组织好中间件，依次执行**。

```
调度器                      GET /about                  GET /js/common.js
  ↓                            ↓                              ↓
应用记录器                   next()                          next()
  ↓                            ↓                              ↓
主体解析器                   next()                          next()
  ↓                            ↓                              ↓
静态文件中间件               next()                          res.end()
  ↓                            ↓
自定义中间件                 res.end();
```

> [!info] 建议复习原书图表：Connect 调度器级联示意图
> 该图展示两个不同请求在中间件级联中的流向；核心结论是：**Connect 的调度器启动处理流程，并使用 `next()` 调用下一个处理程序，直到某个中间件使用 `res.end()` 完成响应，整个请求才算处理完毕**——第一个请求由自定义中间件终结，第二个由静态文件中间件终结。

**创建一个 Connect 应用**：

```js
var connect = require('connect');
var app = connect();
app.listen(3000);
console.log('Server running at ..');
```

```bash
# connect 不是核心模块，需要 NPM 安装
npm install connect
$ node server
```

> [!note] "Cannot GET /" 的含义
> 通过浏览器访问 `localhost:3000`，**页面会显示 `Cannot GET /`**。该响应表明**应用里目前还没有任何中间件来响应 HTTP GET 请求**，这意味着两点：
> **① 已经成功安装并使用 Connect 模块；② 可以开始着手编写 Connect 中间件了。**

> [!warning] 原文笔误
> 语料中写"**会安装到 `npm_modules` 目录中**"，应为 **`node_modules`**——保留原样并标注。

##### 2.4.2 Connect中间件

**Connect 中间件其实就是拥有某一特定功能的 JavaScript 函数**，**每个中间件都有如下三个参数**：

| 参数 | 含义 |
|---|---|
| `req` | **包含所有 HTTP 请求信息的对象** |
| `res` | **包含所有 HTTP 响应的信息，可通过它设置响应的各种属性** |
| `next` | **指向 Connect 中间件级联中下一个中间件函数** |

**注册**：**定义好一个中间件后，只需要使用 `app.use()` 注册即可**。

```js
var connect = require('connect');
var app = connect();
var helloWorld = function(req, res, next) {
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello World');
};
app.use(helloWorld);
app.listen(3000);
// 再次 node server 启动，访问 localhost:3000 会显示 Hello World
```

**执行顺序（必考）**：

```js
var connect = require('connect');
var app = connect();
var logger = function(req, res, next) {
    console.log(req.method, req.url)
    next();
};
var helloWorld = function(req, res, next) {
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello World');
};
app.use(logger);
app.use(helloWorld);
app.listen(3000);
```

| 要点 | 说明 |
|---|---|
| 顺序 | **中间件使用 FIFO 的顺序执行**，**直到所有的中间件函数都执行完毕，或者某个中间件函数没调用 `next`** |
| 注册决定顺序 | **注册的顺序决定了中间件的执行顺序** |
| **忘记 `next()` 的后果** | **如果把 `logger` 中的 `next()` 删除，那么程序执行到 `logger` 中间件就会停止下来**；然而**由于没有调用 `res.end()` 方法，请求便会永远得不到响应，一直处于挂起状态** |

> [!note] 原文笔误
> 语料此处写作"**中间使用 FIFO 的顺序**"，应为"**中间件使用 FIFO 的顺序**"——保留原样并标注。

**按路径加载中间件**：**不管请求 web 服务器的哪个路径中间件都会执行，这不符合 web 应用的开发习惯**——**Connect 可以通过不同的路径决定中间件执行与否，在 `app.use()` 中传入路径即可开启加载功能**。

```js
var connect = require('connect');
var app = connect();
var logger = function(req, res, next) {
    console.log(req.method, req.url)
    next();
};
var helloWorld = function(req, res, next) {
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello World');
};
var goodByeWorld = function(req, res, next) {
    res.setHeader('Content-Type', 'text/plain');
    res.end('Goodbye World');
};
app.use(logger);
app.use("/hello", helloWorld);
app.use("/goodbye", helloWorld);
app.listen(3000);
```

> [!warning] 原文笔误
> 上例最后一行 **`app.use("/goodbye", helloWorld);`** —— 前面刚定义了 `goodByeWorld` 却未被使用，**按语义应为 `app.use("/goodbye", goodByeWorld);`**。语料保留原书错误写法，笔记显式标注。

> [!note] 与 **Express** 的关系
> **`logger` 没有路径 → 所有请求都执行**；带路径的中间件只在匹配该路径时执行——这正是 Express 路由中间件与 `app.use(path, fn)` 的直接前身。

> [!question] 自测
> 1. Node.js 为什么能支持非阻塞操作？事件轮询的工作机制是什么？
> 2. 闭包对象包含哪两部分？为什么事件驱动开发特别适合用闭包？
> 3. CommonJS 的三个关键组件分别是什么？`exports.x` 与 `module.exports = fn` 的用法差异？
> 4. 浏览器为什么不兼容 CommonJS？缺哪四个变量？用什么工具转换？
> 5. Node 的五类模块是什么？文件夹模块的解析规则（有/无 `main`）？
> 6. Connect 中间件的三个参数？执行顺序由什么决定？忘记调用 `next()` 会怎样？
> 7. 如何按路径挂载中间件？看到 `Cannot GET /` 说明什么？

---

### 第3章 使用Express开发web应用

> [!tip] 本章定位
> 全书最核心的实操章：**装 Express → 写第一个应用 → 掌握三大对象（app / req / res）→ 中间件 → MVC 目录结构 → 环境配置 → EJS 视图 → 静态文件 → 会话**。
> 必背：**`app.set/get/engine/locals/use/VERB/route/param` 八个方法、`req.query/params/body/param(name)`、`res.send/json/render/status/set/cookie/redirect`、路由两种写法、水平 vs 垂直目录结构、`feature.server.controller.js` 命名约定**。

#### 3.1 Express简介

**Express 是常规 web 框架功能的最小集**，**它基于 Connect，在 Connect 上扩展了多个功能，以满足常用 web 需求**：

| 扩展能力 | 说明 |
|---|---|
| **模块化的 HTML 模板引擎** | 视图渲染 |
| **扩展 response 对象** | **以支持各种各样数据格式的输出** |
| **路由系统** | 按路径 + HTTP 方法分发请求 |

> [!warning] 原文笔误
> 语料中写作 "**在 Conenct 上扩展**"，应为 **Connect**——保留原样并显式标注。

#### 3.2 Express安装

```bash
npm install express
```

> [!note] 为什么不直接装
> **这样直接安装模块并不利于应用的可扩展性**——假设要安装很多模块，并且要在不同的环境中对其进行迁移，这样就不好。
> **在项目中最好使用 `package.json` 来组织应用的元数据，并管理依赖。**

**为新的应用创建一个文件夹，并在其中创建一个 `package.json` 文件**：

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8"
	}
}
```

```bash
npm install     # 对 package.json 中的依赖进行安装
```

#### 3.3 创建第一个Express应用

**新建一个 `server.js` 文件，并为其输入如下代码**：

```js
var express = require('express');
var app = express();
app.use('/', function(req, res) {
	res.send('Hello World');
});
app.listen(3000);
console.log('Server running at ..');
// 返回应用程序对象，用于加载和测试 Express 应用
module.expors = app;
```

| 要点 | 说明 |
|---|---|
| `app.use()` | **用于加载对所有发送到根路径的 HTTP 请求进行响应的中间件函数** |
| **`res.send()`** | **用于发回所有响应**——该方法**是对 Connect 模块功能的封装**，包括两个操作：**① 根据 response 对象类型设置 `Content-Type` 报头；② 用 `res.end()` 发回所有响应** |
| **Content-Type 推断** | **缓冲区 → `application/octet-stream`；字符串 → `text/html`；对象或数组 → `application/json`** |

```bash
node server     # 运行
```

> [!warning] 原文笔误
> 示例代码末行写作 **`module.expors = app;`**，应为 **`module.exports = app;`**——笔记保留原样并显式标注（否则模块导出会失效）。

#### 3.4 应用、请求和响应对象

##### 3.4.1 应用对象

**应用对象包含以下几个用以对应用进行配置的方法**：

| 方法 | 说明 |
|---|---|
| **`app.set(name, value)`** | **用于设置 Express 配置中的环境变量** |
| **`app.get(name)`** | **用于获取 Express 设置中的环境变量** |
| **`app.engine(ext, callback)`** | **用于指定模板引擎中的渲染文件类型**——例如把 HTML 文件指定为 EJS 模板引擎的渲染文件：`app.engine('html', require('ejs').renderFile)` |
| **`app.locals`** | **用于向渲染模板发送应用级变量** |
| **`app.use([path], callback)`** | **用于创建处理 HTTP 请求的中间件**；通常情况下可用于**加载响应某个或某几个路径的中间件** |
| **`app.VERB(path, [callback..], callback)`** | **定义一个或多个中间件函数，以响应特定 HTTP 方法发往某一特定路径的请求**——只响应 GET 用 `app.get()`，POST 用 `app.post()` |
| **`app.route(path).VERB([callback..], callback)`** | **定义一个或多个中间件函数来响应发往某一路径的多种 HTTP 请求方法**——例如同时响应 GET 与 POST：`app.route(path).get(callback).post(callback)` |
| **`app.param([name], callback)`** | **对发往某一路径且包含指定路由参数的请求附加某一特定功能**——例如向所有包含 `userId` 参数的请求映射逻辑：`app.param('userId', callback)` |

##### 3.4.2 请求对象

**请求对象包含一些用于获取当前 HTTP 请求信息的方法**：

| 属性 / 方法 | 说明 |
|---|---|
| **`req.query`** | **已解析为对象的所有 GET 参数** |
| **`req.params`** | **已解析为对象的路由参数** |
| **`req.body`** | **该属性包含在 `bodyParser()` 中间件中**，用于**获取所有请求的 body 部分** |
| **`req.param(name)`** | **用于获取请求参数**——**包括 GET 参数、路由参数、或者请求 body 部分的 JSON 属性** |
| **`req.path` / `req.host` / `req.ip`** | 请求路径 / 主机 / IP |
| **`req.cookies`** | **需要结合 `cookieParser()` 中间件使用**，获取浏览器 cookie |

##### 3.4.3 响应对象

| 方法 | 说明 |
|---|---|
| **`res.status`** | **用于设置响应代码** |
| **`res.set(field, [value])`** | **用于设置响应报头** |
| **`res.cookie(name, value, [opts])`** | **设置 cookie** |
| **`res.redirect([status], url)`** | **将请求重新定位到参数 url 指定的 URL**，**HTTP 状态码可同时添加，默认是 302** |
| **`res.send([body|status], [body])`** | **用于非流式响应** |
| **`res.json([body|status], [body])`** | **若用于发送对象或数组，该方法与 `res.send()` 一致**；**某些情况被用来强制发送 JSON 的空对象**，比如 `null` 或 `undefined` |
| **`res.render(view, [locals], callback)`** | **用于视图渲染，并发送包含 HTML 的响应** |

#### 3.5 外部的中间件

**Express 提供了许多预定义的中间件，覆盖常用 web 框架的功能**：

| 中间件 | 作用 |
|---|---|
| **Morgan** | **记录 HTTP 请求日志** |
| **body-parser** | **对请求 body 进行解析**，**支持多种 HTTP 请求类型** |
| **method-override** | **用于处理客户端不支持的 HTTP 方法**，如 **PUT 和 DELETE** 等 |
| **Compression** | **对响应数据使用 gzip/deflate 进行压缩** |
| **express.static** | **用于提供静态文件服务** |
| **cookie-parser** | **解析 cookies，并将结果组装 `req.cookie` 对象** |
| **Session** | **支持持久化会话** |

> [!warning] 原文笔误
> 语料中写作 "**使用 gizp/deflate 进行压缩**"，应为 **gzip**——保留原样并标注。

#### 3.6 实现MVC模式

**在 Express 中应用 MVC 模式，可通过创建具体的文件夹对 JavaScript 文件按照某种逻辑顺序进行管理**；**所有 JavaScript 文件都按照 CommonJS 的模块化规范进行逻辑划分**。

##### 3.6.1 应用文件结构

###### 3.6.1.1 两种组织法概述

**简单应用需要简洁的文件夹结构，复杂应用需要复杂的文件夹结构**——**两种相对合理的方法：小型项目的水平组织法、复杂应用的垂直组织法**。

###### 3.6.1.2 水平文件夹结构

**按文件夹或文件的功能性角色，而不是它们所具体实现的功能进行划分**——**整个应用的文件都放在一个按 MVC 文件夹结构组合的目录之内**：**所有的控制器放在一个 `controller` 目录中，所有的模型都放在一个 `models` 目录中**。

```
app
  |---controllers
  |---models
  |---routes
  |---views
config   // Express应用的配置，应用中的新增模块，每个模块都有一个对应的配置文件
	 |----env  // Express环境配置
	 |----config.js  // Express应用配置
	 |----express.js // Express应用初始化
public	// 浏览器的静态文件，按MVC模式分为如下目录
	|----config      // AngularJS配置文件
	|----controllers // AngularJS控制器文件
	|----css
	|----directives
	|----filter
	|----img
	|----views
	|----application.js // 用于AngularJS应用的初始化
 |----server.js      // Node程序主文件，启动Express应用
 |----package.json
```

> [!warning] 局限
> **对于大型项目该划分过于简单——每个文件夹包含大量文件，难以分辨。**

###### 3.6.1.3 垂直组织法

**根据实现的功能进行文件夹和文件划分的项目结构**——**每个功能都有各自的按 MVC 模式组织的目录结构**。

```
core
	|----client
			|----config
			|----contorllers
			|----css
			|----services
			|----views
			|----client.application.js
	|----server
			  |---controllers
			  |---models
			  |---routes
			  |---views
			  |---config
feature
		  |---client
				|----config
				|----contorllers
				|----css
				|----services
				|----views
				|----feature.client.model.js // 初始化AngularJS应用组件
		  |---server
				  |---controllers
				  |---models
				  |---routes
				  |---views
				  |---config		  
|---server.js
|---package.json
```

| 要点 | 说明 |
|---|---|
| ② | **每个功能有一个独立的目录**（如用户管理功能）；**`server` 文件夹存放服务器逻辑，`client` 文件夹存放客户端逻辑**，**都按照 MVC 模式的理念** |
| ③ | **垂直文件夹结构适合功能数量不确定、每个功能又包含多个文件的大型项目**——**可以对各自代码进行独立维护，也可以实现功能共享** |
| ④ | **MEAN 可以混合使用这两种模式**——**即总是使用水平法，但 AngularJS 部分使用垂直分布** |

> [!note] 原文笔误
> 目录树中的 **`contorllers`** 应为 **`controllers`**（出现两次）——保留原样并标注。

###### 3.6.1.4 文件名约定

**上述 `client` 和 `server` 都使用 MVC 创建，有相同的目录结构，不少里面的文件都因此重名**。

| 层级 | 命名 |
|---|---|
| 简单做法 | **在文件名中增加文件的功能角色**——某个功能的控制器命名为 **`feature.controller.js`** 而不是都叫 `controller.js` |
| **MEAN 的问题** | **同一个 `feature.controller.js` 可能是 AngularJS 的控制器，也可能是 Express 的控制器** |
| **最终方案** | **在文件名中再增加文件具体的执行目的**：**Express 的控制器 → `feature.server.controller.js`**；**AngularJS 的 → `feature.client.controller.js`** |

###### 3.6.1.5 实践水平文件夹结构

**创建目录**：

```
├─app
│  ├─controllers
│  ├─models
│  ├─routes
│  └─views
├─config
│  └─env
└─public
    ├─css
    ├─img
    └─js
```

**在根目录创建 `package.json`**：

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8"		
	}
}
```

**进入 `app/controllers`，创建 `index.server.controller.js`**：

```js
exports.render = function(req, res) {
	res.send('Hello World');
};
```

> [!note] 下一步
> **一个 Express 控制器创建完毕，接下来创建 Express 路由调用它。**

###### 3.6.1.6 处理路由请求

**Express 支持两种路由组织方式**：

```js
// ① app.route(path).VERB(callback)：以链式方式定义多个中间件
app.route('/').get(function(req, res) {
	// ..
}).post(function(req, res) {
	// ..
});
```

```js
// ② app.VERB(path, callback..)：在单个路由上串多个中间件
var express = require('express');
function hasName(req, res, next) {
	if (req.param('name')) {
		next();
	} else {
		res.send('...')
	}
}
function sayHello(req, res, next) {
	res.send('...');
}
app.get('/', hasName, sayHello);
```

| 方式 | 适用场景 |
|---|---|
| **`app.route(path).VERB()`** | **同一路径下按不同 HTTP 方法链式定义** |
| **`app.VERB(path, cb1, cb2...)`** | **在单个路由上串多个中间件**——**一般用于响应逻辑之前的各类验证，比如验证用户权限和进行资源授权等** |

###### 3.6.1.7 增加路由文件

**在 `app/routes` 里创建 `index.server.routes.js`**：

```js
module.exports = function(app) {
	var index = require('../controllers/index.server.controller');
	app.get('/', index.render);
}
```

| 要点 | 说明 |
|---|---|
| 导出差异 | **控制器通过 `exports` 导出了多个函数，这里使用 `module.exports` 导出单个函数** |
| 第二行 | **创建控制器** |
| 第三行 | **以控制器中的 `render()` 方法作为中间件，以处理所有发送到根路径的 GET 请求** |
| 调用 | **在调用时需要把 Express 应用实例传入** |

###### 3.6.1.8 创建Express应用

**进入 `config` 文件夹，创建 `express.js`**：

```js
var express = require('express');
module.exports = function() {
	var app = express();
	// 调用之前的路由并传入 Express 应用实例
	require('../app/routes/index.server.routes.js')(app);
	// 返回处理好的应用实例
	return app;
}
```

###### 3.6.1.9 创建主文件 server.js

**最后一步，在应用根目录中创建 `server.js`**：

```js
var express = require('./config/express');
var app = express();
app.listen(3000);
module.exports = app;	
console.log('Server running at http://localhost:3000/');
```

#### 3.7 Express应用配置

- **Express 可以根据运行环境改变配置**，如**生产环境关闭日志和开发环境开启日志**。
- **`process.env` 是一个全局变量，它用来访问预定义的环境变量**。最常用的是访问 **`NODE_ENV`** 这个变量，**它用于设置与环境有关的配置**。

**修改 `package.json` 增加日志和压缩的功能**：

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8",
		"morgan": "~1.3.0",
		"compression": "~1.0.11",
		"body-parser": "~1.8.0",
		"method-override": "~2.2.0"
	}
}
```

> [!note] 三个模块的作用
> **`morgan` 提供日志中间件，`compression` 提供响应内容压缩功能，`method-override` 提供对 HTTP DELETE 和 PUT 两个遗留方法的支持。**

**通过修改 `config/express.js` 使用这些模块**：

```js
var express = require('express');
var morgan = require('morgan');
var compress = require('compression');
var bodyParser = require('body-parser');
var methodOverride = require('method-override');
module.exports = function() {
	var app = express();
	// 对环境进行判定
	if (process.env.NODE_ENV == 'development') {
		app.use(morgan('dev'));
	} else if (process.env.NODE_ENV == 'production') {
		app.use(compress());
	}
	app.use(bodyParser.urlencoded({
		extended: true
	}));
	app.use(bodyParser.json());
	app.use(methodOverride());
	// 调用之前的路由并传入 Express 应用实例
	require('../app/routes/index.server.routes.js')(app);
	// 返回处理好的应用实例
	return app;
}
```

**修改 `server.js`**：

```js
// 默认值设置为 development，因为 NODE_ENV 环境变量可能没有设置
process.env.NODE_ENV = prcoess.env.NODE_ENV || 'development';
var express = require('./config/express');
var app = express();
app.listen(3000);
module.exports = app;	
console.log('Server running at http://localhost:3000/');
```

> [!warning] 原文笔误
> 上例第一行写作 **`prcoess.env.NODE_ENV`**，应为 **`process.env.NODE_ENV`**——保留原样并显式标注（照抄会导致运行时报错）。

> [!note] 效果
> **这样通过 `node server` 运行后，在命令行会有日志输出。**

#### 3.8 环境配置文件

**由于生产和开发环境不同，需要对第三方模块进行不同配置**——**为了对第三方模块进行正确配置，需要使用很多 `if` 语句，这样维护很麻烦**。**为了解决这个问题，可以使用不同的环境配置文件对不同配置进行管理**，然后**使用 `process.env.NODE_ENV` 来确定所要加载的配置文件**。

**在 `config/env` 文件夹中创建一个名为 `development.js` 的文件**：

```js
module.exports = {
	
};
```

**管理配置文件的加载，在 `config` 目录里创建一个 `config.js`**：

```js
module.exports = require('./env/'+process.env.NODE_ENV+'.js');
```

> [!note] 扩展方式
> **上述文件根据 `process.env.NODE_ENV` 环境变量对配置文件进行导入**——**想要配置其他配置文件，只需要创建该文件，并将该文件命名设置为 `NODE_ENV` 环境变量的值即可**。

#### 3.8 渲染视图（原文编号与上一节重复）

> [!warning] 原文编号错误
> 语料中本节标题仍为 **"3.8"**，与上一节"3.8 环境配置文件"**编号重复**（后续 3.9 静态文件服务、3.10 配置会话顺延）。按其顺序本节应为 **3.9**。笔记保留原文编号并显式标注，不擅自改动。

**渲染视图是 web 框架的一个基本功能**。**渲染就是将数据传入模板引擎，再由模板引擎渲染出最终视图，通常为 HTML**。**在 MVC 中，控制器利用模型获取数据，利用视图来输出最终的 HTML**。**Express 的可扩展性让使用多种 Node.js 模板引擎实现这一功能成为可能。**

```
        请求数据                    请求模板
  模型 <------------- 控制器 --------------> 视图
         ------------->      ↓      <--------------
           接收数据          ↓       接收模板
                             ↓
                       res.render()
                             ↓
                          HTML输出
```

| 渲染方式 | 说明 |
|---|---|
| **`app.render()`** | **将 HTML 交由一个回调函数进行渲染**——**若需要用 Express 发送 HTML 邮件，则需要使用 `app.render()`** |
| **`res.render()`** | **将视图渲染成 HTML 后直接作为响应输出**——**由于一般都是直接输出 HTML，所以第二种方法更常用** |

> [!info] 建议复习原书图表：MVC 渲染流程图
> 该图展示"**控制器 → 模型取数据 → 控制器 → 视图取模板 → `res.render()` → HTML 输出**"；核心结论是**控制器同时承担"取数据"与"选模板"两件事**，模板引擎只负责把数据填进模板。

##### 3.8.1 配置系统视图

**通过 EJS 引擎实现系统视图的配置**——**第一步就是安装 EJS 引擎**，在 `package.json` 加入依赖：

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8",
		"morgan": "~1.3.0",
		"compression": "~1.0.11",
		"body-parser": "~1.8.0",
		"method-override": "~2.2.0",
		"ejs": "~1.0.0"
}
```

```bash
# 执行更新（语料原文为"node update"）
node update
```

> [!warning] 原文笔误
> 语料写作 "**执行 node update**"——**安装/更新依赖的命令应为 `npm update`（或 `npm install`）**，原文疑为笔误。笔记保留原样并显式标注。
> 另：上例 JSON **缺少闭合的 `}`**（`dependencies` 与外层对象各需一个），为原文排版所致，一并标注。

**修改 `config/express.js`，将 EJS 设置为默认的模板引擎**：

```js
var express = require('express');
var morgan = require('morgan');
var compress = require('compression');
var bodyParser = require('body-parser');
var methodOverride = require('method-override');
module.exports = function() {
	var app = express();
	// 对环境进行判定
	if (process.env.NODE_ENV == 'development') {
		app.use(morgan('dev'));
	} else if (process.env.NODE_ENV == 'production') {
		app.use(compress());
	}
	app.use(bodyParser.urlencoded({
		extended: true
	}));
	app.use(bodyParser.json());
	app.use(methodOverride());
	
	app.set('views', './app/views');
	app.set('view engine', 'ejs');
	// 调用之前的路由并传入 Express 应用实例
	require('../app/routes/index.server.routes.js')(app);
	// 返回处理好的应用实例
	return app;
}
```

| 配置 | 作用 |
|---|---|
| **`app.set('views', './app/views')`** | **设置视图文件的存储目录** |
| **`app.set('view engine', 'ejs')`** | **设置 EJS 作为 Express 应用的模板引擎** |

##### 3.8.2 EJS视图渲染

- **EJS 视图由 HTML 代码和 EJS 标签组成**；**EJS 模板以 `.ejs` 结尾，存储在 `app/views` 中**。
- **使用 `res.render()` 时，EJS 引擎会到 `app.set()` 方法设置的 `views` 目录中对模板进行查找**；**相符的模板找到后便开始对 HTML 代码进行渲染**。

**进入 `app/views` 目录，创建 `index.ejs`**：

```html
<!DOCTYPE html>
<html>
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<h1><%= title %></h1>
	</body>
</html>
```

> [!note] EJS 标签
> **`<%= %>` 标签是需要替换的模板变量。**

**修改控制器 `app/controllers/index.server.controller.js`，让其渲染模板并自动转换为 HTML 响应输出**：

```js
exports.render = function(req, res) {
	res.render('index', {
			title: 'Hello World'
	});
};
```

| 参数 | 说明 |
|---|---|
| 第一个参数 | **EJS 模板去掉扩展名部分**（`'index'`） |
| 第二个参数 | **包含有模板变量的对象** |

> [!note] 渲染流程
> **`res.render()` 使用 EJS 引擎，到 `config/express.js` 中 `app.set('views', './app/views')` 设置的 views 文件夹下搜索模板文件，再传入变量替换。**

> [!warning] 原文笔误
> 语料中控制器路径写作 **`app/contorllers/index.server.controller.js`**，应为 **`controllers`**——保留原样并标注。

#### 3.9 静态文件服务

**Express 通过预置的 `express.static()` 中间件来提供这一功能**——修改 `config/express.js`：

```js
...
require('../app/routes/index.server.routes.js')(app);
app.use(express.static('./public'));
...
```

| 要点 | 说明 |
|---|---|
| 参数 | **`express.static()` 中间件的参数用于指定静态文件所在的路径** |
| **放置位置（重要）** | **中间件启动的位置位于路由中间件之下，即先执行路由逻辑**——**路由没有响应请求的话，再由静态文件服务进行处理** |
| **原因** | **因为静态文件在文件系统中进行路径和文件检索，需要消耗时间在 I/O 上，这会增加一般的路由中间件的响应时间** |

**在 `public/img` 中增加一张图片 `logo.png`，然后在 `app/view/index.ejs` 中修改**：

```html
<!DOCTYPE html>
<html>
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<img src="img/logo.png" alt="Logo">
		<h1><%= title %></h1>
	</body>
</html>
```

> [!warning] 原文笔误
> 本节开头写作 "**Expres 通过预置的...**"，应为 **Express**——保留原样并标注。

#### 3.10 配置会话

**在 Express 中安装 `express-session` 中间件**：

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8",
		"morgan": "~1.3.0",
		"compression": "~1.0.11",
		"body-parser": "~1.8.0",
		"method-override": "~2.2.0",
		"express-session": "~1.7.6",
		"ejs": "~1.0.0"
	}
}
```

**配置会话密钥**：**该模块使用 cookie 来存储用户唯一标识**，**为了标记会话，需要使用一个密钥**，**这可以有效防止恶意的会话污染**。
**为了安全，建议在不同环境使用不同 cookie 密钥**——这就涉及环境加载不同的配置文件。打开 `config/development.js`：

```js
module.exports = {
	// 密钥
	sessionSecret: 'developmentSessionSecret'
};
```

> [!note] 扩展
> **可以对上述示例中密钥字符进行修改，然后在其他环境的配置文件添加 `sessionSecret` 即可。**

**使用上述文件配置 Express，修改 `config/express.js`**：

```js
// 将 session 配置传递给 express
var config = require('./config');
var express = require('express');
var morgan = require('morgan');
var compress = require('compression');
var bodyParser = require('body-parser');
var methodOverride = require('method-override');
// 引入 session 中间件
var session = require('express-session');
module.exports = function() {
	var app = express();
	// 对环境进行判定
	if (process.env.NODE_ENV == 'development') {
		app.use(morgan('dev'));
	} else if (process.env.NODE_ENV == 'production') {
		app.use(compress());
	}
	app.use(bodyParser.urlencoded({
		extended: true
	}));
	app.use(bodyParser.json());
	app.use(methodOverride());
	
	// session 中间件为应用中所有请求对象增加一个 session 对象
	app.use(session({
		saveUninitialized: true,
		resave: true,
		secret: config.sessionSecret
	}));	
	
	app.set('views', './app/views');
	app.set('view engine', 'ejs');
	// 调用之前的路由并传入 Express 应用实例
	require('../app/routes/index.server.routes.js')(app);
	
	app.use(express.static('./public'));
	
	// 返回处理好的应用实例
	return app;
}
```

> [!note] 中间件的效果（必考）
> **session 中间件为应用中所有请求对象增加一个 `session` 对象——通过这个 `session` 对象，可以设置或者获取当前会话的任意属性。**

**修改 `app/controllers/index.server.controller.js`**：

```js
exports.render = function(req, res) {
	if (req.session.lastVisit) {
		console.log(req.session.lastVisit);
	}
	req.session.lastVisit = new Date();
	// ..
}
```

> [!question] 自测
> 1. Express 基于什么？相对 Connect 扩展了哪三类功能？
> 2. `res.send()` 对缓冲区 / 字符串 / 对象分别设置什么 `Content-Type`？
> 3. 应用对象的 8 个方法分别做什么？`app.VERB` 与 `app.route().VERB` 的区别？
> 4. `req.query`、`req.params`、`req.body`、`req.param(name)` 的区别？
> 5. 7 个常用中间件各自的作用？
> 6. 水平组织法与垂直组织法的区别？MEAN 推荐怎么混用？
> 7. 文件命名约定为什么要用 `feature.server.controller.js`？
> 8. 两种路由写法的适用场景？
> 9. `NODE_ENV` 怎么用？环境配置文件如何被加载？
> 10. `app.render()` 与 `res.render()` 的区别？`app.set('views')` 与 `app.set('view engine')` 的作用？
> 11. 为什么 `express.static()` 要放在路由中间件之后？
> 12. session 中间件给请求对象加了什么？密钥为什么分环境？

---

### 第5章 Mongoose入门

> [!tip] 本章定位
> **Mongoose 是 Node.js 的 ODM 模块，让 **Express** 支持 [[MongoDB]]**。
> 主线：**连库 → 定义模式与模型 → CRUD（save / find / findOne / update / delete）→ 模式增强（默认值 / 修饰符 / 虚拟属性 / 索引）→ 自定义方法 → 校验 → 中间件 → DBRef 引用**。
> 必背：**`mongoose.connect()`、**`mongoose.model('User', UserSchema)`**、`find()` 的四个参数、`app.param('userId', users.userById)` 的中间件注入顺序、`Schema.ObjectId` + `ref` + `populate()`**。

#### 5.1 Mongoose简介

**Mongoose 是一个 Node.js ODM 模块，让 Express 支持 MongoDB**。它提供四类能力：**使用模式来模型化实体、提供各类预定义的校验（也可自定义）、定义虚拟属性、使用中间件拦截并处理各类操作**。

**Mongoose 是一个提供了对象模型化，并可将其作为 MongoDB 文档存储的 Node.js 模块**；**MongoDB 是一个无模式的数据库，通过 Mongoose 模型，既可以使用强制模式，也可以使用无模式模式**。

##### 5.1.1 安装Mongoose

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8",
		"morgan": "~1.3.0",
		"compression": "~1.0.11",
		"body-parser": "~1.8.0",
		"method-override": "~2.2.0",
		"express-session": "~1.7.6",
		"ejs": "~1.0.0",
		"mongoose": "~3.8.15"
	}
}
```

##### 5.1.2 连接到MongoDB实例

**连接字符串格式**：

```
mongodb://username:password@hostname:port/database
```

**如果连接的是本地服务器实例，可以省略用户名和密码**：

```
mongodb://localhost/mean-book
```

> [!note] 语料说明
> 语料中连接字符串写作 **`mongodb: //localhost/mean-book`**（冒号后有空格），实际应无空格；笔记按语义规范书写并标注。

**连接 MongoDB 的方法**：**在 `config/express.js` 中定义连接字符串，并使用 Mongoose 模块连接**：

```js
var uri = 'mongodb://localhost/mean-book'
var db = require('mongoose').connect(uri);
```

> [!tip] 最佳实践
> **实际应用中将连接字符串直接写到 `config/express.js` 中不是一个好的实践方案**——**最佳方案是将应用程序变量存在环境配置文件中**，在 `config/env/development.js` 中修改：
> ```js
> module.exports = {
> 	db: 'mongodb://localhost/mean-book',
> 	sessionSecret: 'developmentSessionSecret'
> }
> ```

**在 `config` 目录下创建 `mongoose.js`**：

```js
var config = require('./config');
var mongoose = require('mongoose');
module.exports = function() {
	var db = mongoose.connect(config.db);
}
```

**修改 `server.js` 对 Mongoose 配置进行初始化**：

```js
process.env.NODE_ENV = process.env.NODE_ENV || 'development';

var mongoose = require('./config/mongoose');
var express = require('./config/express');
var db = mongoose();

var express = require('./config/express');
var app = express();
app.listen(3000);
module.exports = app;	
console.log('Server running at http://localhost:3000/');
```

> [!warning] 原文问题（重要）
> 上例 **`var express = require('./config/express');` 出现了两次（重复声明）**，且 **`var mongoose = require('./config/mongoose')` 与 `var express` 混用**——按 CommonJS 语义应为：
> ```js
> var mongoose = require('./config/mongoose');
> var db = mongoose();
> var express = require('./config/express');
> var app = express();
> ```
> 语料保留了原书的写法，笔记显式标注矛盾，不代为掩盖。

```bash
node server     # 启动服务
```

#### 5.2 理解Mongoose的模式

**MongoDB 使用集合存储多个文档，并不要求文档的结构相同**；**但在处理对象时还是需要文档都是类似的**。
**Mongoose 使用模式对象定义文档的各个属性**，**每个属性都有其类型和约束，以便控制文档的结构**；**模式定义完成后，便是定义用于创建 MongoDB 文档实例的模型构造器**。

##### 5.2.1 创建user模式与模型

**进入 `app/models` 文件夹，创建 `user.server.model.js`**：

```js
var Mongoose = require('mongoose');
var Schema = mongoose.Schema;

var UserSchema = new Schema({
	firstName: String,
	lastName: String,
	email: String,
	userName: String,
	password:String
});
mongoose.model('User', UserSchema);
```

> [!note] 两步
> **① 使用模式构造器定义了 `UserSchema` 对象；② 使用模式实例定义了 `User` 模型。**

> [!warning] 原文笔误
> 示例代码首行 **`var Mongoose = require('mongoose');`**（大写 M）与第二行 **`mongoose.Schema`**（小写 m）**大小写不一致**——照抄会报错，笔记保留原样并显式标注。
> 另语料中路径写作 `app/modules`，应为 **`app/models`**。

##### 5.2.2 注册User模型

**在开始使用 User 模型前，需要在 Mongoose 配置文件中包含 `user.server.model.js`（即注册 User 模型）**，修改 `config/mongoose.js`：

```js
var config = require('./conifg');
var mogoose = require('mongoose');
module.exports = function() {
	var db = mongoose.connect(config.db);
	require('../app/models/user.server.model');
	return db;
}
```

> [!note] 加载顺序（必考）
> **Mongoose 配置文件必须是 `server.js` 文件中第一个加载的配置文件**，以便**在 Mongoose 加载完成后，任何模块无须加载便可直接使用 Mongoose 模型**。

> [!warning] 原文笔误
> 语料中写作 **`require('./conifg')`**（应为 `./config`）与 **`var mogoose = require('mongoose')`**（应为 `mongoose`）——两处笔误，保留原样并标注。

##### 5.2.3 使用save()创建新文档

**创建一个 Users 控制器，用它来处理所有与用户相关的操作**。在 `app/controllers` 目录下创建 `users.server.controller.js`：

```js
var User = require('mongoose').model('User');
exports.create = function(req, res, next) {
	// 创建一个新的模型实例，参数是 POST 数据的 body
	var user = new User(req.body);
	// 调用 save 保存
	user.save(function(err) {
			if (err) // 失败将错误传递到下一个中间件
				return next(err);
			else // 保存成功则输出
				res.json(user);
	});
}
```

> [!note] 要点
> **`require('mongoose').model('User')` 返回前面通过调用 Mongoose 模型方法创建的 User 模型**（无需再 `require` 模型文件，因为已在 `config/mongoose.js` 中注册）。

**创建用户路由调用 `create()`**，在 `app/routes` 创建 `users.server.routes.js`：

```js
var user = require('../../app/controllers/users.server.controller');
module.exports = function(app) {
	app.route('/users').post(users.create);
};
```

**修改 `express.js`**：

```js
...
	app.set('views', './app/views');
	app.set('view engine', 'ejs');	
	require('../app/routes/index.server.routes.js')(app);
	// 加入 users.server.routes.js
	require('../app/routes/users.server.routes.js')(app);
...
}
```

**使用 HTTP POST 请求 users 的基础路径**，请求体 JSON：

```json
{
	"firstName": "Firs",
	"lastName": ...
	"email": ..
	"userName": ...
	"password": ..
}
```

> [!warning] 原文笔误
> 路由文件中 **`var user = require(...)` 却使用 `users.create`**——变量名与引用不一致，照抄会报 `users is not defined`；笔记保留原样并显式标注。

##### 5.2.4 使用find()查找多个文档

**`find()` 方法用查询条件从单个集合检索多个文档**，**是 Mongoose 在 MongoDB 集合方法 `find()` 的基础上实现的**。在 `app/controllers/users.server.controller.js` 中增加 `list()`：

```js
exports.list = function(req, res, next) {
	User.find({}, function(err, users) {
			if (err)
				return next(err);
			else
				res.json(users);
	});
}
```

**注册路由**：

```js
var user = require('../../app/controllers/users.server.controller');
module.exports = function(app) {
	app.route('/users').post(users.create).get(users.list);
};
```

**`find()` 的高级查询——实际上 `find()` 可以有四个参数**：

| # | 参数 | 说明 |
|---|---|---|
| ① | **Query** | **MongoDB 查询对象** |
| ② | **[Fields]** | **可选，指定返回字段** |
| ③ | **[Options]** | **可选，查询配置选项对象** |
| ④ | **[Callback]** | **可选，回调函数** |

```js
// 只返回用户名和用户邮件地址字段
User.find({}, "username email", function(err, users) {
	...
});

// 使用 skip 和 limit 检索集合内一部分子集：从第 10 个文档开始，取出 10 个文档返回
User.find({}, "username email", {skip:10, limit:10}, function(err, users) {
	...
})
```

> [!warning] 原文笔误
> 语料中第二段编号又出现了一个"**2、find()高级查询**"（与前面的 2 重复）；另字段名在 `username` / `userName` 之间前后不一致——保留原样并标注。

##### 5.2.5 使用findOne()读取单个文档

**`findOne()` 用于检索单个文档，只获取特定子集中的第一个文档**。在 `app/controllers/users.server.controller.js` 中增加两个方法：

```js
exports.read = function(req, res) {
	res.json(req.user);
};
exports.userById = function(req,res,next,id) {
	User.findOne({
		_id: id
	}, function(err, user) {
		if (err)
			return next(err);
		else {
			req.user = user;
			next();
		}				
	});
}
```

**修改 `app/routes/users.server.routes.js`**：

```js
var user = require('../../app/controllers/users.server.controller');
module.exports = function(app) {
	app.route('/users').post(users.create).get(users.list);
	// read 方法所在的路由包含一个 userId，Express 路由中字符前加冒号，该字符便会当做一个请求参数来处理
	app.route('/users/:userId').get(users.read);
	// app.param 定义中间件负责生成 req.user 对象，会在任何注册时使用 userId 参数的中间件之前执行，
	// 即 users.userById 方法会在 users.read() 这个中间件前执行
	app.param('userId', users.userById);
};
```

> [!note] 关键机制（必考）
> **`app.param('userId', users.userById)` 负责生成 `req.user` 对象**，**会在任何注册时使用 `userId` 参数的中间件之前执行**——所以 `read()` 里可以直接用 `req.user`，无需再查库。

##### 5.2.6 更新已有文档

```js
exports.update = function(req, res, next) {
	User.findByIdAndUpdate(req.user.id, req.body, function(err, user) {
			if (err) {
				return next(err);
			} else {
				res.json(user);
			}
	});
}
```

> [!note] 说明
> **根据用户 id 对文档进行查找并更新。**

**将 `update()` 加入 user 路由模块**，修改 `app/routes/users.server.routes.js`（在 `app.route('/users/:userId')` 后链接一个 PUT 方法的路由）：

```js
var users = require('../../app/controllers/users.server.controller');
module.exports = function(app) {
	app.route('/users').post(users.create).get(users.list);
	app.route('/users/:userId').get(users.read).put(users.update);
	app.param('userId', users.userById);
};
```

##### 5.2.7 删除已有文档

**Mongoose 提供了多个方法删除文档**，包括 **`remove()`、`findOneAndRemove()` 和 `findByIdAndRemove()`**。

```js
exports.delete = function(req, res, next) {
	req.user.remove(function(err) {
		if (err) {
			return next(err);
		} else {
			res.json(req.user);
		}
	})
};
```

**在 `app/routes/users.server.routes.js` 加入处理 HTTP DELETE 请求的路由**：

```js
module.exports = function(app) {
	...
	// 加入处理 HTTP DELETE 请求的路由来调用 delete 方法
	app.route('/users/:userId').get(users.read).put(users.update).delete(users.delete);
	....
};
```

> [!warning] 原文笔误
> 语料中路径写作 **`user.server.contollers.js`**（`contollers` + 单数 `user`），应为 **`users.server.controller.js`**——保留原样并标注。
> 最终路由汇总：`GET /users` → list；`POST /users` → create；`GET /users/:userId` → read；`PUT` → update；`DELETE` → delete。

#### 5.3 扩展Mongoose模式

##### 5.3.1 定义默认值

**默认值是数据建模框架的常规功能**——该功能虽然可以在应用逻辑中实现，但**这样会引起代码混乱**；**Mongoose 在模式中就支持定义默认值，有助于代码组织**。

```js
var Mongoose = require('mongoose');
var Schema = mongoose.Schema;

var UserSchema = new Schema({
	firstName: String,
	lastName: String,
	email: String,
	userName: String,
	password:String,
	created: {
		type: Date,
		default: Date.now
	}
});
mongoose.model('User', UserSchema);
```

> [!warning] 易错点（原文明确说明）
> **对于添加 `created` 字段之前生成的文档，也会有 `created` 字段**——**只不过该字段记录的是对当前文档的查询时间，而并非文档的创建时间**：这些文档在创建时，`created` 字段还没有被创建出来。

##### 5.3.2 使用模式修饰符

**某些情况下，可能需要在文档保存之前，或者读取之后对模式字段执行一些操作**——**Mongoose 提供了修饰符功能**：**修饰符既可以在文档保存之前对字段进行修饰，又可在查询完成时处理之后再返回**。

**预定义修饰符**（对字符串类型使用 `trim` 去空格）：

```js
var UserSchema = new Schema({
	firstName: String,
	lastName: String,
	email: String,
	userName: {
		type: String,
		trim: true
	},
	password:String,
	created: {
		type: Date,
		default: Date.now
	}	
});
```

**自定义 setter 修饰符**（在保存文档前执行数据操作——为 `website` 字段补 `http://` 前缀）：

```js
var UserSchema = new Schema({
	...
	website: {
		type: String,
		set: function(url) {
			if (!url) {
				return url;
			} else {
				if (url.indexOf('http://') !==0 && url.indexOf('https://') !==0 ) {
					url = 'http://'+url;
				} else {
					return url;
				}
			}
		}
	}
});
```

> [!warning] 易错点：setter 的两条路径与 `return`
> 上面这个 setter 在**需要补前缀的分支里修改了 `url` 却没有 `return`**（原书代码如此）——按语义应返回 `'http://'+url`。笔记保留原样并显式标注。
> 另外：**当创建新用户时会对 website 进行格式检查**，但**如果集合里已有很多文档又需要修改数据**：**① 对数据进行迁移（数据量大时影响性能）；② 使用 getter 修饰符**。

**自定义 getter 修饰符**（在将文档向下级输出之前修改文档数据）：

```js
var UserSchema = new Schema({
	...
	website: {
		type: String,
		get: function(url) {
			if (!url) {
				return url;
			} else {
				if (url.indexOf('http://') !==0 && url.indexOf('https://') !==0 ) {
					url = 'http://'+url;
				} else {
					return url;
				}
			}
		}
	}
});
UserSchema.set('toJSON', {getters: true});
```

> [!note] 关键（必考）
> **简单修改 setter 修饰符的 `set` 属性便可作为 getter 修饰符的 `get` 属性。**
> **因为在 `res.json()` 等方法中，文档转换为 JSON 默认不会执行 getter 修饰符的操作，所以这里调用了 `UserSchema.set('toJSON', {getters: true})`，以便保证这种情况下强制执行 getter 修饰符。**

##### 5.3.3 增加虚拟属性

**有时需要一些动态计算的文档属性，但又不需要将它们真正存储**，此时可用虚拟属性（借助模式方法 `virtual()`）：

```js
UserSchema.virtual('fullName').get(function() {
		return this.firstName + ' '+this.lastName;
});
// 配置文档在转换为 JSON 时也增加该属性
UserSchema.set('toJSON', {getters: true, virtuals: true});
```

**虚拟属性的 setter**（把 `fullName` 拆成姓和名分别存储，不需要额外字段）：

```js
UserSchema.virtual('fullName').get(function() {
		return this.firstName + ' '+this.lastName;
}).set(function(fullName) {
	var splitName = fullName.split(' ');
	this.firstName = splitName[0]|| '';
	this.lastName = splitName[1]|| '';
});
```

> [!note] 价值
> **虚拟属性一个功能是：当在不同的应用层级之间对文档进行转移时，可以用它对文档在整个应用中的表示进行修改，而不用将这些修改保存到 MongoDB 中。**

##### 5.3.4 使用索引优化查询

**MongoDB 的索引中最基本的是唯一索引**（索引字段在整个集合中唯一）：

```js
var UserSchema = new Schema({
	...
	userName: {
		type: String,
		trim: true,
		unique: true
	},
	...
```

> [!note] 效果
> **这样 MongoDB 便会在 users 集合为 userName 字段创建唯一索引。**

**辅助索引**（如应用中多次涉及的 email 字段查询）：

```js
var UserSchema = new Schema({
	firstName: String,
	lastName: String,
	email: {
		type: String,
		index: true
	},
...
```

> [!warning] 易错点
> **对已有数据集合，定义唯一索引后，可能导致应用无法启动的错误**（因为已有数据可能违反唯一性约束）。

> [!note] 原文笔误
> 语料写作"**这样 MongoDB 变回在 users 集合**"，应为"**便会**"；另"**修改修改 app/models**"出现重复词——保留原样并标注。

#### 5.4 模型方法自定义

**Mongoose 模型已经预定义了很多方法**；**Mongoose 还支持对模型编写自定义的方法**，**使得应用逻辑能分布到模型的模块中**。

##### 5.4.1 自定义静态方法

**模型的静态方法让我们可以操作模型层**——例如自定义一个增强型的 `find()` 方法按 username 搜索 user，**除了在控制器中写一个方法（不推荐），还可以写一个模型静态方法**。**模型静态方法定义在模式的 `statics` 属性中**。

```js
UserSchema.statics.findOneByUserName = function(username, callback)  {
	this.findOne({username: new RegExp(username, 'i')}, callback)
}
```

```js
User.findOneByUserName('username', function(err, user) {
	..
});
```

> [!note] 要点
> **上述 `findOne` 检索具有特定 username 值的文档**（`'i'` 表示忽略大小写）；**使用新增的 `findOneByUserName()` 和使用普通模型静态方法一样，直接通过模型调用即可**。

> [!warning] 原文笔误
> 语料此处查询字段写作 **`username`**，而模式定义中字段名为 **`userName`**——二者不一致，笔记保留原样并标注。

##### 5.4.2 自定义实例方法

**静态方法不能处理实例化后的对象**，**Mongoose 使用实例方法满足这个需求**——**通过模式的 `methods` 属性成员定义实例方法**。

```js
UserSchema.methods.authenticate = function(passowrd) {
	return this.password == password;
};
```

```js
user.authenticat('passowrd')
```

> [!warning] 原文笔误（三处）
> 语料中：① 参数写作 **`passowrd`** 而方法体内用的是 `password`；② 调用写作 **`user.authenticat(...)`** 而定义的是 `authenticate`；③ 实参写作 **`'passowrd'`**。三处拼写不一致，笔记保留原样并显式标注。

#### 5.5 模型的校验

**对用户输入的信息，在保存前需要校验**——**相对于在应用的逻辑层中进行校验，最好在模型层执行校验**。
**Mongoose 预置一些简单的校验器，同时支持定义复杂的**；**验证器定义在字段这一层**，**文档保存之前它便会被调用来进行数据校验**；**如果校验不通过，会抛出相应的错误给回调函数**。

##### 5.5.1 预定义的验证器

**预定义的验证器大多是针对特定类型的**。

| 验证器 | 用法 |
|---|---|
| **`required`** | **最简单的就是校验对应的值是否存在**——用字段的 `required` 属性实现，**防止保存的文档 username 为空** |
| **`match`** | **正则校验**，如 email 合法性 |
| **`enum`** | **对字段的值域限定** |

```js
var UserSchema = new Schema({
...
	userName: {
		type: String,
		trim: true,
		unique: true,
		required: true // 防止保存的文档 username 为空
	},
...
```

```js
var UserSchema = new Schema({
	firstName: String,
	lastName: String,
	email: {
		type: String,
		index: true,
		match: /.+\@.+\..+/     //正则校验
	},
```

```js
var UserSchema = new Schema({
	role: {
		type: String,
		enum: ['Admin', 'Owner', 'User']
	},	
```

##### 5.5.2 自定义验证器

**定义字段的 `validate` 属性即可**——**该属性是一个数组，包括一个函数和一个报错信息**：

```js
password: {
	type: String,
	validate: [
		function(password) {
			return password.length >= 6;
		},
		'Password should be longer'
	]
},
```

#### 5.6 使用Mongoose中间件

**Mongoose 中间件可以用来中断 `init`、`validate`、`save` 和 `remove` 这几个实例方法**，**它在实例的层级执行**，包括**预处理中间件**与**后置处理中间件**。

##### 5.6.1 预处理中间件

**预处理中间件在操作执行之前触发**——例如，**保存预处理中间件会在文档保存前执行**，**这一特性使得预处理中间件适合复杂的验证器和默认值初始化功能**。

```js
UserSchema.pre('save', function(next) {
	if (..) {
		next()
	} else {
		next(new Error('An Error Ocurred'))
	}
})
```

> [!note] 要点
> **这段代码实现对模型的验证**：**校验通过调用 `next()`，否则 `next(new Error(...))` 把错误传给下一个中间件。**

##### 5.6.2 后置处理中间件

**在操作完成后触发**——例如**保存后处理中间件在保存文档完成之后执行**，**比较适合于实现日志功能**。

```js
UserSchema.post('save', function(next) {
	// isNew 属性确定是否为创建还是更新
	if (this.isNew) {
		console.log('A New user was created.');
	} else {
		console.log('A user updated')
	}
});
```

> [!note] 要点
> **`this.isNew` 属性用于区分"创建"还是"更新"。**

#### 5.7 使用Mongoose DBRef

- **MongoDB 是不支持 join 查询的**，但**可以使用 DBRef 在不同文档之间建立引用关系**。
- **Mongoose 通过模式中的 `ObjectID` 类型以及 `ref` 属性来实现对 DBRef 的支持**；**Mongoose 还支持在查询时将子文档填充到父文档中**。

**为博文创建一个 `PostSchema`**，每个博文都通过 `author` 字段对应作者（该字段由 User 模型的实例构成）：

```js
var PostSchema = new Schema({
	title: {
		type: String,
		required: true
	},
	content: {
		type: String,
		required: true
	},
	author: {
		type: Schema.ObjectId,
		ref: 'User'
	}
});
mongoose.model('Post', PostSchema)
```

> [!note] 要点
> **`ref` 属性指定使用 User 模型填充 `author` 字段。**

**创建 Post 文档时必须先获取 User 模型实例**（通过检索或创建），**再用 User 实例作为博文 `author` 字段的值**：

```js
var user = new User();
user.save();

var post = new Post();
post.author = user;
post.save();
```

**填充（populate）**：**DBRef 中只是存了引用文档的 ObjectID**，**Mongoose 还需要用 user 实例填充 post 实例**——**检索博文文档时，使用 `populate()` 方法便可将用户文档填充过来**：

```js
Post.find().populate('author').exec(function(err, posts) {
		...
});
```

> [!note] 效果
> **上述代码检索整个 post 集合，所有文档的 `author` 字段会使用对应的 user 进行填充。**

> [!question] 自测
> 1. Mongoose 是什么？MongoDB 无模式，Mongoose 带来什么？
> 2. 连接字符串格式？为什么要把 `db` 放进环境配置文件？
> 3. 为什么 `config/mongoose.js` 必须是 `server.js` 里第一个加载的配置？
> 4. Schema 与 Model 的关系？创建模型分哪两步？
> 5. `find()` 的四个参数是什么？`skip/limit` 怎么用？
> 6. `app.param('userId', users.userById)` 的执行时机与作用？
> 7. Mongoose 的删除有哪几个方法？
> 8. 模式增强四件套：默认值 / 修饰符 / 虚拟属性 / 索引，各自的用途与坑？
> 9. 静态方法与实例方法分别定义在模式的哪个属性上？
> 10. 预定义验证器有哪三种？自定义验证器的 `validate` 数组里放什么？
> 11. 中间件能中断哪四个实例方法？`pre` 与 `post` 的区别？`isNew` 的作用？
> 12. DBRef 三要素？`populate()` 做什么？

---

### 第6章 Passport模块管理用户权限

> [!tip] 本章定位
> **Passport 是一个 Node.js 鉴权模块，帮助 **Express** 对收到的各种请求进行身份验证**。
> 主线：**安装 → 配置（initialize / session）→ 本地策略 → User 模型加密改造 → 视图 → 控制器（含 Connect-Flash）→ 路由**。
> 必背：**`serializeUser` / `deserializeUser`、`passport.authenticate('local', {successRedirect, failureRedirect, failureFlash})`、`req.login` / `req.logout`、`pbkdf2Sync(password, salt, 10000, 64)`**。

> [!abstract] 策略机制
> **Passport 通过使用不同的模块来提供大量的身份验证选项，实现不同的身份验证策略**；**每个模块都提供了不同的鉴权方法**（用户/密码验证、OAuth 验证等），**只有安装和配置了相应的策略模块，才能使 Passport 进行身份验证**。
> **通过运用策略，Passport 不仅支持本地用户的身份验证，还支持 OAuth 的登录验证（比如 Google 等）**——**可以用统一的 User 模型为用户提供多种登录方式**。

#### 6.1 Passport

##### 6.1.1 安装

**修改 `package.json`，加入**：

```json
"passport": "~0.2.1"
```

##### 6.1.2 配置

**Passport 需要如下配置**：

**第一步：创建 Passport 配置文件**——**进入 `config` 目录，创建 `passport.js` 空文件**。

**第二步：在 `server.js` 中对创建好的 `passport.js` 进行包含**：

```js
// 默认值设置为 development，因为 NODE_ENV 环境变量可能没有设置
process.env.NODE_ENV = process.env.NODE_ENV || 'development';

var mongoose = require('./config/mongoose');
var express = require('./config/express');
var passport = require('./config/passport');
var db = mongoose();
var express = require('./config/express');
var Passport = passport();
var app = express();
app.listen(3000);
module.exports = app;	
console.log('Server running at http://localhost:3000/');
```

> [!warning] 原文问题
> 上例 **`var express = require('./config/express');` 再次重复出现两次**（与第 5 章的 `server.js` 同样问题）；且 **`var passport = require('./config/passport')` 与 `var Passport = passport()` 大小写混用**。笔记保留原样并显式标注。

**第三步：在 Express 应用中注册 Passport 中间件**，编辑 `config/express.js`：

```js
...
// 引入 passport 中间件
var passport = require('passport');
..
// 启动 passport
app.use(passport.initialize());
// 用于 Express 追踪用户会话
app.use(passport.session());
```

| 中间件 | 作用 |
|---|---|
| **`passport.initialize()`** | **启动 Passport** |
| **`passport.session()`** | **用于 Express 追踪用户会话** |

#### 6.2 理解Passport策略

##### 6.2.1 使用Passport的本地策略

**Passport 本地策略模式实现了基于用户名/密码的身份验证机制**——**首先需要安装本地策略模块，然后为该模块配置 User Mongoose 模式**。

**安装**——修改 `package.json`：

```json
"passport-local": "~1.0.0"
```

**配置**：**Passport 的身份验证策略是基于 Node.js 各个模块的，通过选择模块便可选择策略**；**为了分别维护不同的策略，可以对各个策略分别使用独立的配置文件**——进入 `config` 目录创建 `strategies` 文件夹，在其内创建 `local.js`：

```js
var passport = require('passport');
var LocalStrategy = require('passport-local').Strategy;
var User = require('mongoose').model('User');

module.exports = function() {	
	// 使用 passport.use 方法注册策略，该方法中传入的参数是本地策略模式的实例，
	// 该实例创建时传入回调函数，当需要对用户鉴权时，便执行回调
	// 回调函数三个参数：username、password 和鉴权完成时需要的回调函数 done
	// LocalStrategy 查找鉴权信息通过这两个字段 username 和 password，
	// 如果字段名称在 POST 请求中不一样，需要重新映射
	passport.use(new LocalStrategy({
    usernameField: 'userName',
    passwordField: 'password'
  },function(userName,password, done) {
		console.log("userName:"+userName);
		console.log("passowrd:"+password);
		// Mongoose 根据传入的用户名对用户查找，并鉴权
		User.findOne({
			userName: userName
		}, function(err, user) {
			// 处理错误时，会将错误传给回调函数 done
			 if (err)
				return done(err);
			if (!user) {
				return done(null, false, {message: 'Unknow user'});
			}
			if (!user.authenticate(password)) {
				return done(null, false, {message: 'Invalid password'});
			}
			// 鉴权成功，将 user 对象传给回调函数 done
			return done(null, user);
		});
	}));
};
```

| 要点 | 说明 |
|---|---|
| 注册方式 | **`passport.use(new LocalStrategy(options, callback))`** |
| 回调三参数 | **`username`、`password`、`done`** |
| 字段映射 | **默认查找 `username` 与 `password` 字段**；**若 POST 请求中字段名不同，需要重新映射**（本例将 `usernameField` 映射为 `userName`） |
| `done(err)` | **出错：将错误传给 done** |
| `done(null, false, {message})` | **用户不存在 / 密码错误** |
| `done(null, user)` | **鉴权成功，把 user 传给 done** |

> [!warning] 原文笔误
> 日志行写作 **`console.log("passowrd:"+password);`**（`passowrd`），另提示消息 **`'Unknow user'`**（应为 `Unknown user`）——保留原样并标注。

**修改 `config/passport.js`，用上述本地策略配置本地身份验证**：

```js
var passport = require('passport');
var mongoose = require('mongoose');

module.exports = function() {
	var User = mongoose.model('User');
	// serializeUser 和 deserializeUser 定义 Passport 处理用户信息的方法
	passport.serializeUser(function(user, done) {			
			// 验证完毕后将 _id 属性存到会话中
			done(null, user.id);
	})
	passport.deserializerUser(function(id, done) {
			// 当需要使用 user 时，使用 id 属性从数据库中获取用户信息，
			// 传入 -password -salt 防止读取 password 和 salt 属性
			User.findOne(
				{_id: id},
				'-password -salt', function(err, user) {
					done(err, user);
				}
			);
	});
	// 加载本地策略
	require('./strategies/local.js')();	
}
```

| 方法 | 作用 |
|---|---|
| **`serializeUser`** | **验证完毕后将 `_id` 属性存到会话中**（`done(null, user.id)`） |
| **`deserializeUser`** | **当需要使用 user 时，使用 id 属性从数据库中获取用户信息**——**传入 `'-password -salt'` 防止读取 password 和 salt 属性** |

> [!warning] 原文笔误（重要）
> 语料中写作 **`passport.deserializerUser`**，**Passport 的官方方法名是 `passport.deserializeUser`（无 `r`）**——照抄会导致后续 `req.user` 无法还原。笔记保留原样并显式标注。

##### 6.2.2 修改User模型

**修改 User 模型以实现身份验证**——**主要通过在 `UserSchema` 中增加一个预处理中间件和若干实例方法完成**。

**① 给 UserSchema 增加四个字段并引入 crypto**：

```js
var crypto = require('crypto');
// 用于对密码进行哈希
salt: {
	type: String
},
// 标明注册用户时所采用的 Passport 策略类型
provider: {
	type: String,
	required: 'Provider is required'
},
// 用于标明身份验证策略的用户标志符
providerId: String,
// 用于存储从 OAuth 提供方获取的用户信息
providerData: {},
```

**② 创建一个预处理中间件与两个实例方法，用于对密码哈希**：

```js
// 将接受的参数字符串的哈希结果与数据库中存储的用户密码哈希值对比
UserSchema.methods.authenticate = function(passowrd) {
	return this.password == this.hashPassword(password);
};
// 对原密码哈希
UserSchema.methods.hashPassword = function(password) {	
	return crypto.pbkdf2Sync(password, this.salt, 10000, 64).toString('base64');
};
UserSchema.pre('save', function(next) {
	if (this.password) {
		// 用伪随机方法生成一个 salt
		this.salt = new Buffer(crypto.randomBytes(16).toString('base64'), 'base64');
		// 对原密码哈希
		this.password = this.hashPassword(this.password);
	} 
	next();
});
```

| 要素 | 说明 |
|---|---|
| `salt` | **伪随机生成**：`crypto.randomBytes(16).toString('base64')` |
| **`hashPassword`** | **`crypto.pbkdf2Sync(password, this.salt, 10000, 64).toString('base64')`**——迭代 **10000** 次、密钥长度 **64** |
| **`pre('save')`** | **仅当 `this.password` 存在时才生成 salt 并哈希**，随后必须 `next()` |
| `authenticate` | **把传入密码的哈希值与库中哈希值比对** |

> [!warning] 原文笔误
> `authenticate` 的参数写作 **`passowrd`**，而方法体内用的是 `password`——**参数名拼写错误，照抄会得到 `undefined`**。笔记保留原样并显式标注。

##### 6.2.3 创建身份验证视图

**在 `app/views` 里创建 `signup.ejs`**：

```html
<!DOCTYPE html>
<html>
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<% for (var i in messages) { %>
			<div class="flash"> <%= messages[i] %> </div>
		<% } %>
		<form action="/signup" method="post">
			<div>
				<label>First Name: </label>
				<input type="text" name="firstName" />
			</div>
			<div>
				<label>Last Name: </label>
				<input type="text" name="lastName" />
			</div>			
			<div>
				<label>Email: </label>
				<input type="text" name="email" />
			</div>		
			<div>
				<label>Username: </label>
				<input type="text" name="userName" />
			</div>			
			<div>
				<label>Passwword </label>
				<input type="password" name="password" />
			</div>		
			<div>
				<input type="submit" value="Sign up"/>
			</div>
		</form>
	</body>
</html>
```

**再创建一个 `signin.ejs`**：

```html
<!DOCTYPE html>
<html>
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<% for (var i in messages) { %>
			<div class="flash"> <%= messages[i] %> </div>
		<% } %>
		<form action="/signup" method="post">	
			<div>
				<label>Username: </label>
				<input type="text" name="userName" />
			</div>			
			<div>
				<label>Passwword </label>
				<input type="password" name="password" />
			</div>		
			<div>
				<input type="submit" value="Sign in"/>
			</div>
		</form>
	</body>
</html>
```

> [!note] 视图构成
> **包括一个 HTML 表单、一个用于填充 message 列表变量的 EJS 循环。**

> [!warning] 原文笔误（两处）
> 1. **`signin.ejs` 的 `form action` 写的是 `/signup`**——按语义应为 **`/signin`**；
> 2. 标签文本写作 **`Passwword`**（多一个 w）。
> 两处均保留原样并标注。

##### 6.2.4 修改用户控制器

**进入 `app/controllers` 目录，修改 Users 控制器文件 `users.server.controller.js`**：

```js
var User = require('mongoose').model('User');
var passport = require('passport');

// 该私有方法用于统一处理 Mongoose 错误对象并返回统一格式的错误消息
var getErrorMessage = function(err) {
	var message = '';
	// 主要存在两种错误，一是 MongoDB 索引错误的错误代码，二是 Mongoose 校验错误的 err.errors 对象
	if (err.code) {
			switch(err.code) {
				case 11000:
				case 11001:
					message = 'Username already exists';
					break;
				default:
					message = 'Something went rong';
			}	
	} else {
		for (var errName in err.errors ) {
			if (err.errors[errName].message)
				message = err.errrors[errName].message;
		}
	}
	return message;
}

exports.renderSignin = function(req, res, next) {
	if (!req.user) {
		res.render('signin', {title:'Sign-in Form', messages: req.flash('error')||req.flash('info')});
	} else {
		return res.redirect('/')'
	}
}

exports.renderSignup = function(req, res, next) {
	if (!req.user) {
		res.render('signup', {title:'Sign-up Form', messages: req.flash('error')});
	} else {
		return res.redirect('/')'	
	}	
}

// 尝试用 HTTP 请求创建一个 user 对象并存入 mongodb，一旦出现错误，便调用 getErrorMessage() 将错误转换为便于用户理解的错误信息，
// 如果成功，则使用 Passport 提供的 req.login 创建登录会话，登录操作完成后，user 对象便注册到 req.user 对象中
// 使用 passport.authenticate() 时会自动调用 req.login() 方法，因此只需要在首次使用 req.login() 方法注册新用户时对其进行手动调用即可
exports.signup = function (req, res, next) {
	if (!req.user) {
		var user = new User(req.body);
		var message = null;
		user.provider = 'local'		
		user.save(function(err) {
				if (err) {
					var message = getErrorMessage(err);
					req.flash('error',message);
					return res.redirect('/signup');
				}
				req.login(user, function(err) {
					if (err) return next(err);
					return res.redirect('/');
				});
		});
	}else {
		return res.redirect('/');
	}
}

exports.signout = function(req, res) {
	// 调用 Passport 提供的 req.logout 方法，退出验证的会话
	req.logout();
	res.redirect('/');
}
```

| 要点 | 说明 |
|---|---|
| **`getErrorMessage`** | **统一处理两类错误**：**① MongoDB 索引错误的错误代码（`11000` / `11001` → 'Username already exists'）；② Mongoose 校验错误的 `err.errors` 对象** |
| **`renderSignin` / `renderSignup`** | **若未登录（`!req.user`）渲染表单并传入 flash 消息；已登录则重定向到 `/`** |
| **`signup`** | **创建 user → `user.provider = 'local'` → `save()` → 出错写 flash 并回跳 `/signup` → 成功则 `req.login(user, cb)` 建会话** |
| **`req.login`** | **使用 `passport.authenticate()` 时会自动调用 `req.login()`**，因此**只需在首次注册新用户时手动调用** |
| **`signout`** | **`req.logout()` → 重定向 `/`** |

> [!warning] 原文笔误（4 处）
> 1. `message = 'Something went rong';` —— 应为 **`wrong`**；
> 2. `message = err.errrors[errName].message;` —— **`errrors` 多了一个 r**；
> 3. `return res.redirect('/')'` —— **行尾多了一个单引号**（应为 `;`）；
> 4. 注释中"**Pasport**"应为 **Passport**。
> 全部保留原样并显式标注。

**Connect-Flash：跨请求传递临时消息**

> [!note] 为什么需要它
> **当身份验证失败时，通常的做法是将请求重定向回注册或登录页面。代码中出错便是这样，但如何告知用户所发生的具体错误内容呢？**
> **当对页面重定向时，无法直接将参数传递给目的页面**——这便需要**一种可以在不同的请求之间传递临时消息的机制**，**Node 模块 Connect-Flash 就专门为此而生**。

| 用途 | 说明 |
|---|---|
| 存储位置 | **Connect-Flash 模块用于存储临时消息，它将消息存储在会话对象 flash 中** |
| 生命周期 | **这些消息会被一次性发送给用户** |
| 价值 | **这一架构使得 Connect-Flash 模块可以在把请求重定向到其他页面之前，将错误消息传给新页面** |

**① 安装**——修改 `package.json`：

```json
"connect-flash": "~0.1.1",
```

**② 配置**——在 Express 的配置文件中包含这一新模块并使用 `app.use()` 注册，修改 `config/express.js`：

```js
// 引入 Connect-Flash 中间件
var flash = require('connect-flash');
...
// 使用 Connect-Flash
app.use(flash());
..
```

**③ 使用**——**Connect-Flash 提供了 `req.flash()` 方法用以创建和检索 flash 消息**：

```js
// res.render() 方法通过 title 和 message 来执行，其中 message 变量使用 req.flash() 读取 flash 区域中所存储的信息
req.render('signin', {title:'Sign-in Form', messages: req.flash('error')||req.flash('info')});

// 在 signup() 方法中，该代码将错误信息写入 flash
req.flash('error',message);
```

> [!warning] 原文笔误
> 上例第一行的 **`req.render(...)` 应为 `res.render(...)`**（`req` 上没有 `render` 方法）——保留原样并标注。

> [!note] 过渡
> **直到此时，没有编写 `signin()` 方法，因为 Passport 提供一个专门的身份验证方法，可以直接用于定义路由**——最后一步就是修改 Users 的路由定义文件。

##### 6.2.5 添加用户路由

**模型、视图和控制器都配置好了，最后便是定义 `app/routes/users.server.routes.js`**：

```js
var users = require('../../app/controllers/users.server.controllers');
var passport = require('passport');

module.exports = function(app) {
	app.route('/signup').get(users.renderSignup).post(users.signup);
	// signin 路由 POST 处理使用 passport.authenticate 方法
	// 第一个参数确定哪种策略进行身份验证。第二个参数是 option 对象，包含三个属性
	app.route('/signin').get(users.renderSignin).post(passport.authenticate('local', {
		// 告知 Passport 身份验证成功后跳转的地址
		successRedirect: '/',
		// 告知 Passport 身份验证失败后跳转的地址
		failureRedirect: '/signin',
		// 告知 Passport 是否使用 flash 消息
		failureFlash: true
	}));
	app.get('/signout', users.signout);
	app.route('/users').post(users.create).get(users.list);
	app.route('/users/:userId').get(users.read).put(users.update).delete(users.delete);
	app.param('userId', users.userById);
};
```

| `passport.authenticate()` 参数 | 说明 |
|---|---|
| **第一个参数** | **确定使用哪种策略进行身份验证**（本例 `'local'`） |
| **`successRedirect`** | **身份验证成功后跳转的地址** |
| **`failureRedirect`** | **身份验证失败后跳转的地址** |
| **`failureFlash`** | **是否使用 flash 消息** |

**同时修改 `index.server.controller.js` 和 `index.ejs`**：

```js
exports.render= function(req, res) {
	res.send('Hello World');
};
exports.render = function(req, res) {
	if (req.session.lastVisit) {
		console.log(req.session.lastVisit);
	}
	req.session.lastVisit = new Date();	
	res.render('index', {
			title: 'Hello World',
			userFullName: req.user ? req.user.fullName: ''
	});
};
```

```html
<!DOCTYPE html>
<html>
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<%if (userFullName) {%>
		<h2>Hello <%=userFullName %></h2>
		<a href="/signout">Sign out</a>
		<% } else  %>
			<a href="/signup">Sign up</a>
			<a href="/signin">Sign in</a>
		<%}%>
		<br>
		<img src="img/logo.png" alt="Logo">
		</br>
	</body>
</html>
```

> [!warning] 原文问题（两处）
> 1. `index.server.controller.js` 示例中 **`exports.render` 被定义了两次**（第二个覆盖第一个），应为替换而非并存；
> 2. `index.ejs` 的 **`<% } else %>` 缺少 `{`**（应为 `<% } else { %>`），且 **`</br>` 是无效的 HTML 标签**（应为 `<br/>`）。
> 全部保留原样并显式标注。

> [!note] 关键点
> **`userFullName: req.user ? req.user.fullName : ''`** —— 这里用的是第 5 章定义的**虚拟属性 `fullName`**，说明虚拟属性在视图层直接可用（前提是 `UserSchema.set('toJSON', {virtuals: true})`）。

> [!question] 自测
> 1. Passport 是什么？为什么"策略"要单独装模块？
> 2. `passport.initialize()` 与 `passport.session()` 分别做什么？
> 3. `serializeUser` / `deserializeUser` 各自存/取什么？为什么查询要排除 `-password -salt`？
> 4. LocalStrategy 默认查找哪两个字段？字段名不同怎么办？
> 5. `done()` 的三种调用形式分别代表什么？
> 6. 密码哈希用了哪个算法与参数（迭代次数、长度）？salt 怎么生成？
> 7. `pre('save')` 里为什么要判断 `if (this.password)`？
> 8. Connect-Flash 解决什么问题？消息存在哪？生命周期？
> 9. `passport.authenticate('local', {...})` 的三个 option 分别是什么？
> 10. 为什么注册时要手动调 `req.login()`，登录时不用？

---

### 第7章 AngularJS简介

> [!tip] 本章定位
> **[[AngularJS]] 运用 MVC 理论、针对单页 web 应用设计的 JavaScript 前端框架**。
> 主线：**核心概念（模块 / 双向绑定 / 依赖注入 / 指令 / 引导）→ Bower 安装 → 应用结构 → 引导 → MVC 实体（视图 / 控制器与 scope）→ 路由 ngRoute → 服务 → 身份验证**。
> 必背：**双向绑定"模型是唯一数据来源"、依赖注入的两种写法（含压缩安全数组语法）、`$routeProvider.when/otherwise` + `ng-view`、服务三种创建方式（provider/service/factory）、把 `window.user` 注入前端的身份验证方案**。

#### 7.1 AngularJS简介

- **AngularJS 运用 MVC 理论、针对单页 web 应用设计的 JavaScript 前端框架**。
- **AngularJS 利用特殊的属性将 HTML 元素与 JavaScript 逻辑绑定起来，从而扩展 HTML 的功能**。
- **HTML 经过扩展，可通过浏览器端模板和双向数据绑定来实现模型和视图间的无缝同步，从而简化 DOM 操作**。

#### 7.2 AngularJS的核心概念

##### 7.2.1 核心模块

**AngularJS 核心模块包含了所有启动应用所必需的东西**——**它包含了一些对象和实体，用以完成 AngularJS 应用的基本操作**。

**`angular` 全局对象**：

| 要点 | 说明 |
|---|---|
| 作用 | **`angular` 全局对象包含一系列方法，用以创建和加载 web 应用** |
| 内置 jqLite | **`angular` 全局对象包含一个精简版的 jQuery，可执行一些基本的 DOM 操作** |
| 静态方法 | **`angular` 对象还包含一些静态方法**，用于**应用内基本实体的创建、操作和修改**，**还可以创建和检索模块** |

##### 7.2.2 模块

**AngularJS 的所有东西都使用模块来进行封装**——**无论选择将整个应用封装成一个模块，还是划分为多个模块，AngularJS 都至少需要一个模块才可运行**。

**应用程序模块**：**要启动 AngularJS 应用至少需要一个模块，一般称为应用程序模块**。**AngularJS 利用 `angular.module(name, [requires], [configFn])` 方法创建和检索模块**，该方法包含三个参数：

| 参数 | 说明 |
|---|---|
| **`name`** | **字符串，定义模块名** |
| **`requires`** | **字符串数组，定义依赖的其他模块** |
| **`configFn`** | **函数，在模块注册时执行** |

> [!note] 创建 vs 检索（必考）
> **当省略掉 `requires` 和 `configFn` 参数后，AngularJS 将在所有模块中对以指定 `name` 为名的模块进行查找；如果找不到就抛出错误。**
> **全参数调用 `angular.module()`，AngularJS 会创建出一个新模块。**
> 即：**两个参数及以上 = 创建；只有一个参数 = 检索。**

> [!info] 语料缺失
> 原文本节还包含 **"3、扩展模块"** 与 **"4、第三方模块"** 两个条目，但**语料中仅有标题、没有正文**，笔记不代为补全。

##### 7.2.3 双向数据绑定

**双向数据绑定机制是 AngularJS 最重要的特性**——**这一特性使 AngularJS 应用中模型的数据能同步到相应的视图上，相反，视图上的数据变化亦可同步到模型**。
**这意味着视图填充的结果即为模型的投影。**

**传统的单向数据绑定**（例如 EJS 模板引擎）：**将应用数据与 EJS 模板绑定从而生成 HTML 页面**。

```
模型                        模板
	|-------------↓-----------|
				   	  ↓
				 单向合并
					 ↓
					视图
```

**AngularJS 的双向绑定架构**：

```
				模板
			    	↓
					↓
			↓----视图<----↑
			↓	连续合并	↑
			↓->模型-------↑
```

> [!note] 机制与结论
> **AngularJS 通过使用浏览器编译 HTML 模板，模板里的特殊指令和绑定命令使得视图保持实时更新。**
> **视图上发生的任何事件，都自动更新到模型中；模型中一旦修改，立即在视图中反映。**
> **整个应用中，模型是唯一数据来源。**

##### 7.2.4 依赖注入

**依赖注入是一种开发模式，背后的原理是开发架构中的控制反转（IoC）**。

**不使用依赖注入（难以测试）**：

```js
var Notifier = function() {
	this.userService = new UserService();
};
Notifier.prototype.notify = function() {
	var user = this.userService.getUser();
	if (user.role === 'admin') {
		alert('You are an admin!');
	} else {
		alert('Hello user!');
	}
}
```

> [!warning] 问题
> **如果要对 Notifier 类测试，可以创建一个 Notifier 实例，但却不能通过传入一个假的 `userService` 对象来对 `notify()` 方法的不同输出进行测试。**

**使用依赖注入**：**它把创建 `userService` 对象的责任转交给创建 Notifier 实例的代码**（可能是另一个对象，也可能是一个测试）——**这个代码通常作为注入器**：

```js
var Notifier = function(userService) {
	this.userService = userService;
};
Notifier.prototype.notify = function() {
	var user = this.userService.getUser();
	if (user.role === 'admin') {
		alert('You are an admin!');
	} else {
		alert('Hello user!');
	}
}
```

> [!note] 控制反转
> **创建 Notifier 类的实例时，由注入器负责往构造函数注入 `userService` 对象**；**可以在构造函数之外对 Notifier 实例进行修改，这种设计就是控制反转**。

**AngularJS 中的依赖注入**：**使用模块的 `controller` 方法可以创建 AngularJS 的控制器**。

```js
angular.module('someModule').controller('SomeController', function($scope) {...});
```

| 要点 | 说明 |
|---|---|
| `controller()` 参数 | **接收两个参数：控制器名和控制器的构造函数** |
| 注入机制 | **控制器的构造函数被注入了名为 `$scope` 的 AngularJS 对象**——**injector 对象通过函数的参数名来确定所要注入的对象** |
| **压缩陷阱** | **压缩 JavaScript 文件后参数名被改成 `a`，AngularJS 就不知道该注入哪个对象了**：`function(a) {...}` |

**压缩安全的数组标注语法（必考）**：

```js
angular.module('someModule').controller('SomeController', ['$scope', function($scope) {...}]);
```

> [!note] 结论
> **AngularJS 提供另外一种语法表示依赖，即用标注过的依赖数组来取代"将函数作为第二个参数传入"的方法**，**以防因为代码混淆而导致注入器弄混了哪个依赖是控制器的构造函数需要的**。

##### 7.2.5 AngularJS指令

**AngularJS 并不是要取代 HTML，而只是对其进行扩展**，**扩展是借助指令（directive）这一机制**。
**AngularJS 的指令就是标签，通常是属性或元素名称**；**AngularJS 编译器依此为 DOM 元素和它的下级元素附加一些特殊行为**。
**简单来说，指令是 AngularJS 与 DOM 元素之间交互的方法**，**同时还支撑着 AngularJS 应用中的基本操作**，**还支持自定义指令**。

**核心指令**：

| 指令 | 说明 |
|---|---|
| **`ng-app`** | **最基本指令**，**一般被置于 AngularJS 的应用根元素的 DOM 元素之上**（**通常是 `body` 或 `html` 标签**）——`<body ng-app></body>` |
| **`ng-controller`** | **用于告知编译器当前的元素视图所用的是哪个控制器类** |
| **`ng-model`** | **一般置于用于输入数据的元素之上，将输入与模型的属性进行绑定** |
| **`ng-show` / `ng-hide`** | **根据布尔表达式决定显示还是隐藏元素** |
| **`ng-repeat`** | **遍历集合，为集合中每一个项目都复制一个元素与之对应** |

##### 7.2.6 AngularJS应用的引导

**AngularJS 应用的引导包括两方面**：**① 告诉 Angular 哪个 DOM 元素是应用的根元素；② 何时对应用进行初始化**。
**该应用引导既可以在所有的页面资源加载完成后开始，也可以手工添加相应 JavaScript 代码完成**；**手动引导的好处是更好控制引导流程，确保某些逻辑在 AngularJS 应用启动前执行**。

**自动引导**：**使用 `ng-app` 指令自动引导 AngularJS 应用**——**一旦应用的 JavaScript 文件加载完成，AngularJS 会查找标有 `ng-app` 的 DOM 元素，并为每个元素分别引导应用**。
**`ng-app` 指令作为属性，其值可以为空**；**`ng-app` 也可以是应用模块的名字**，**这里的应用模块必须是 `angular.module()` 方法创建的，否则抛出错误**。

**手动引导**：**使用 `angular.bootstrap(element, [modules], [config])` 方法**：

| 参数 | 说明 |
|---|---|
| **`element`** | **所要引导的应用的 DOM 元素** |
| **`modules`** | **所有想附加给应用的模块数组名称** |
| **`config`** | **应用的配置选项对象** |

> [!note] 调用时机
> **通常在使用 jqLite 的文档加载事件完成之后调用该方法。**

#### 7.3 安装AngularJS

**几种安装方法**：

| 方法 | 缺点 |
|---|---|
| **① 下载 AngularJS 的 JavaScript 文件并放到 `public` 中** | **无法管理第三方的 JavaScript 类库** |
| **② 使用 AngularJS 的 CDN** | **同样无法管理第三方的 JavaScript 类库** |
| **③ Bower** | **前端的依赖管理框架，有一个和 npm 类似的工具** |

##### 7.3.1 Bower包管理器

**Bower 是一个包管理器，专门用于下载和管理前端第三方库**；**作为 Node.js 的一个模块，Bower 可通过 npm 安装，最好安装为全局的**：

```bash
npm install -g bower
```

**安装完成后，Bower 通过 JSON 文件确定所要安装的包和版本**——**在应用根目录中创建一个 `bower.json` 文件**：

```json
{
	name: MEAN,
	version: 0.0.7,
	dependencies: {}
}
```

> [!note] 前置条件
> **要使用 Bower，必须安装 Git。**

> [!warning] 原文笔误
> 上例 **`name: MEAN` 与 `version: 0.0.7` 未加引号**，不是合法 JSON（应为 `"name": "MEAN"`、`"version": "0.0.7"`）。笔记保留原样并标注（下文 7.3.3 的示例则带引号）。

##### 7.3.2 配置Bower

**Bower 在依赖包安装中，将会下载安装包，然后将其放到包存储目录下，默认为应用根目录下的 `bower_components` 文件夹**；
**但实际上前端包应该要作为静态文件提供服务的，而 MEAN 应用的静态文件服务目录是 `public` 文件夹**，因此**需要对 Bower 的默认安装路径进行修改**——**通过 `.bowerrc` 文件即可对 Bower 的安装过程进行配置**。

```json
{
	"directory": "public/lib"
}
```

##### 7.3.3 使用Bower安装AngularJS

**编辑 `bower.json` 文件**：

```json
{
	"name": "MEAN",
	"version": "0.0.7",
	"dependencies": {
		"angular": "~1.2"		
	}
}
```

```bash
# 使用命令行工具进入根目录，执行
bower install
```

> [!note] 结果
> **这样便可以获取 AngularJS 包文件，并将其存储到 `public/lib/angular` 文件夹中。**

> [!warning] 原文笔误
> 语料中文件名写作 **`.bowerrc.`**（末尾多一个点），应为 **`.bowerrc`**——保留原样并标注。

##### 7.3.4 配置AngularJS

**要使用 AngularJS，需要先在 EJS 主视图文件中包含框架的 JavaScript 文件**——**需要在 `app/views/index.ejs` 包含**：

```html
<!DOCTYPE html>
<htm xmlns:ng="http://angularjs.org">
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<%if (userFullName) {%>
		<h2>Hello <%=userFullName %></h2>
		<a href="/signout">Sign out</a>
		<% } else  %>
			<a href="/signup">Sign up</a>
			<a href="/signin">Sign in</a>
		<%}%>
		<br>
		<img src="img/logo.png" alt="Logo">
		</br>
		<script type="text/javascript" src="/lib/angular/angular.js"></script>
	</body>
</html>
```

> [!warning] 原文笔误
> 首标签写作 **`<htm ...>`**，应为 **`<html ...>`**——本书示例中该写法反复出现，笔记保留原样并标注一次，后文不再重复标注。

#### 7.4 AngularJS应用的结构

- **Angular 应用的结构有很多选择**。本例中，**由于 AngularJS 是前端框架，所以 AngularJS 应用的根目录就是 Express 应用的 `public` 目录**，**所有文件都以静态文件的方式提供**。
- **对于简单应用，使用水平结构即可**——**所有实体根据其类型由不同的模块或文件进行组织管理，主应用文件则放在 AngularJS 应用的根目录**。

```
config
controllers
	-contorller1.js
	-contorller2.js
css
directive
	-directive1.js
	-directive2.js	
filters
	..
img
services
	...
tests
views
	...
application.js
```

- **复杂应用，水平结构的每个文件夹会有太多文件**，因此使用**垂直结构**——**它根据文件的功能相关性进行组织**：

```
main
	config
	controllers
		-contorller1.js
		-contorller2.js
	css
	directive
		-directive1.js
		-directive2.js	
	filters
		..
	img
	services
		...
	tests
	views
		...
secion1		
	config
	controllers
		-contorller1.js
		-contorller2.js
	css
	directive
		-directive1.js
		-directive2.js	
	filters
		..
	img
	services
		...
	tests
	views
		...
application.js
```

**命名约束**：**此时不同文件夹下会有重名文件，需要对文件命名进行约束**——**如 `main` 下的 controller 改为 `main.client.controller.js`，而 `section1` 下的 controller 改为 `section1.client.controller.js`**。

> [!note] 与第 3 章呼应
> 这正是 3.6.1.4 的命名约定：服务端用 `*.server.controller.js`，客户端用 `*.client.controller.js`。

> [!warning] 原文笔误
> 目录树中 **`contorller1.js` / `contorller2.js`** 应为 `controller`；**`secion1`** 应为 `section1`——保留原样并标注。

#### 7.5 引导AngularJS应用

**手工引导**：**首先删除应用 `public` 目录下除 `lib` 外的所有文件**，然后**在 `public` 中创建 `application.js` 文件**：

```js
// 应用主模块名
var mainApplicationModuleName = 'mean';
// 创建应用主模块
var mainApplicationModule = angular.module(mainApplicationModuleName, []);
// 运用 angular 对象 jqLite 的功能在文件加载完成后，对新创建的 AngularJS 应用进行初始化
angular.element(document).ready(function() {
		angular.bootstrap(document, [mainApplicationModuleName]);
});
```

**在 `app/views/index.ejs` 中包含上面的 js 文件**：

```html
<!DOCTYPE html>
<htm xmlns:ng="http://angularjs.org">
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<%if (userFullName) {%>
		<h2>Hello <%=userFullName %></h2>
		<a href="/signout">Sign out</a>
		<% } else  %>
			<a href="/signup">Sign up</a>
			<a href="/signin">Sign in</a>
		<%}%>
		<section>
			<input type="text" id="text1" ng-model="name">
			<input type="text" id="text2" ng-model="name">
		</section>
		
		<script type="text/javascript" src="/lib/angular/angular.js"></script>
		<script type="text/javascript" src="/application.js"></script>
	</body>
</html>
```

```bash
node server     # 启动服务
```

> [!note] 验证双向绑定
> **在任意一个文本框中输入文字，另一个回显相同内容**（两个 input 都绑定了 `ng-model="name"`）。

#### 7.6 AngularJS的MVC实体

**按照 MVC 来创建一个模块**：**在 `public` 文件夹中创建一个模块文件夹，命名为 `example`**，进入 `example` 创建 `controller` 和 `views` 文件夹；**在 `example` 中创建 `example.client.module.js` 文件**：

```js
angular.module('example', []);
```

| 步骤 | 说明 |
|---|---|
| ① 创建模块 | **一个 AngularJS 模块就创建完成了** |
| ② 引入文件 | **还需要在应用页面中包含新模块文件** |
| ③ 增加依赖 | **并在应用模块中增加对新模块的依赖** |

```html
<script type="text/javascript" src="/lib/angular/angular.js"></script>
<script type="text/javascript" src="/example/example.client.module.js"></script>
<script type="text/javascript" src="/application.js"></script>
```

```js
// 应用主模块名
var mainApplicationModuleName = 'mean';
// 创建应用主模块，增加对 example 的依赖
var mainApplicationModule = angular.module(mainApplicationModuleName, ['example']);
// 运用 angular 对象 jqLite 的功能在文件加载完成后，对新创建的 AngularJS 应用进行初始化
angular.element(document).ready(function() {
		angular.bootstrap(document, [mainApplicationModuleName]);
});
```

> [!note] 过渡
> **`node server` 启动服务，由于还没有为新建的 example 模块添加任何内容，所以应用没有任何变化，但新定义的模块已经正常运行了**——接着需要定义视图。

##### 7.6.1 视图

**HTML 模板经 AngularJS 编译器的 DOM 操作之后，便是 AngularJS 的视图**。在 `public/example/views` 中创建 `example.client.view.html`：

```html
<section>
	<input type="text" id="text1" ng-model="name">
	<input type="text" id="text2" ng-model="name">
</section>
```

**以视图方式使用上面的 HTML 模板，修改 `app/views/index.ejs`**：

```html
<!-- 在视图上使用html模板example.client.view.html -->
<section ng-include="'example/views/example.client.view.html'"></section>
```

> [!note] 机制
> **通过 `ng-include` 指令，通过指定路径对模板进行加载。**

##### 7.6.2 控制器和scope

**控制器大多是构造函数**，**AngularJS 用它来实例化出新的控制器对象**；这样做的目的**是为了增加数据模型引用对象 —— scope**。**scope 是视图和控制器之间的粘合剂**——**通过 scope 对象，控制器对模型的修改便可快速反应到视图上，反之亦然**。

**使用 `ng-controller` 便可创建控制器实例**：**AngularJS 编译器从指令中获取控制器名**，**通过依赖注入传入 scope 对象**，**初始化新的控制器实例**，**然后控制器便可对 scope 对象进行初始化以及功能扩展了**。

**scope 的树状继承（必考）**：**由于 DOM 中的元素都是树状结构，scope 也模仿这一结构**——**所有 scope 都有父级 scope**，**没有父级 scope 的只有一个，即根 scope**。
**这一点非常重要**：**因为除了能访问自有模型外，scope 还继承了父级 scope 模型**，因此**当前 scope 找不到某一个指定的属性时，Angular 便会查找其父级 scope，不断往上遍历，直到找到或者到达根 scope**。

**在 `public/example/controllers` 创建 `example.client.controller.js`**：

```js
angular.module('example').controller('ExampleController', ['$scope', function($scope) {
		$scope.name = 'MEAN Application';
}
]);
```

> [!note] 三步
> **找到模块后，使用模块的 `controller()` 方法创建一个名为 `ExampleController` 的构造函数**，**函数内使用依赖注入的方法注入 `$scope` 对象**，**最后为 `$scope` 对象定义名为 `name` 的属性**（这一属性在后面的视图中将会用到）。

**在主页面中包含控制器文件**：

```html
<!-- 引入控制器 -->
<script type="text/javascript" src="/example/example.client.controller.js"></script>
```

> [!warning] 原文笔误
> 语料此处写作 "**使用 `ng-controllers` 指令**"，**AngularJS 的指令名是 `ng-controller`（无 s）**——保留原样并标注。

**修改视图 `example/views/example.client.view.html`**：

```html
<section ng-controller='ExampleController'>
	<input type="text" id="text1" ng-model="name">
	<input type="text" id="text2" ng-model="name">
</section>
```

> [!note] 验证
> **启动服务，访问页面，两个文本框将再次出现，不过这次文本框已经初始化为 `"MEAN Application"`。**

#### 7.7 AngularJS路由

- **如果不提供 AngularJS 路由功能，MVC 难以实现**；**`ng-include` 可以提供类似功能，但是如果要用它管理多个视图，会引起混乱**。
- 因此使用 **可以定义不同 URL 路径以及对应模板的模块：`ngRoute`**——**使用它可以根据用户请求路径来实现不同的页面填充**。

**ngRoute 的工作位置（必考）**：**AngularJS 是一个单页面应用框架**，因此 **ngRoute 是在浏览器之内对路由进行管理**——**这意味着 AngularJS 路由并不是从服务器获取相应的 web 页面，而是加载相应的模板对其进行编译，并将得到的结果放入特定的 DOM 元素之中**。
**服务器只是将模板以静态文件的形式发送给浏览器，而且不会响应 ngRoute 控制下的 URL 路径变化。**

**ngRoute 支持两种 URL 模式**：

| 模式 | 说明 |
|---|---|
| **传统模式（兼容老版本浏览器）** | **在 URL 尾部 `#` 之后的兼容模式** |
| **HTML5 路由模式** | **支持浏览器历史记录 API** |

**"#" 的涵义**：

| # | 要点 |
|---|---|
| ① | **`#` 代表网页中的一个位置**，**其右面的字符就是该位置的标识符**。例：`http://www.example.com/index.html#print` 代表网页 `index.html` 的 `print` 位置，**浏览器读取这个 URL 后会自动将 print 位置滚动至可视区域**。**为网页位置指定标识符有两个方法：一是使用锚点 `<a name="print"></a>`，二是使用 id 属性 `<div id="print">`** |
| ② | **HTTP 请求不包括 `#`**——**`#` 是用来指导浏览器动作的，对服务器端完全无用**。访问 `http://www.example.com/index.html#print`，**浏览器实际发出的请求是 `GET /index.html HTTP/1.1`**，根本没有 `#print` 部分 |
| ③ | **第一个 `#` 后面出现的任何字符，都会被浏览器解读为位置标识符**，**这些字符都不会被发送到服务器端**。例：`http://www.example.com/?color=#fff` 实际请求是 `GET /?color= HTTP/1.1`，**`#fff` 被省略**；**只有将 `#` 转码为 `%23` 才会被作为实义字符处理**，即 `http://example.com/?color=%23fff` |

##### 7.7.1 安装ngRoute模块

**打开 `bower.json` 文件，修改**：

```json
{
	"name": "MEAN",
	"version": "0.0.7",
	"dependencies": {
		"angular": "~1.2"，		
		"angular-route": "~1.2"
	}
}
```

```bash
bower update      # 使用 bower update 安装
```

> [!warning] 原文笔误
> 上例 `"angular": "~1.2"` 后使用的是**中文逗号 `，`**——不是合法 JSON；笔记保留原样并标注。

**在应用主页面中包含新的模块文件**：

```html
<script type="text/javascript" src="/lib/angular/angular.js"></script>
<!-- 引入angular-route模块-->
<script type="text/javascript" src="/lib/angular-route/angular-route.js"></script>
```

**在应用主模块中添加 ngRoute 依赖**，修改 `public/application.js`：

```js
// 应用主模块名
var mainApplicationModuleName = 'mean';
// 创建应用主模块
var mainApplicationModule = angular.module(mainApplicationModuleName, ['ngRoute', 'example']);
// 运用 angular 对象 jqLite 的功能在文件加载完成后，对新创建的 AngularJS 应用进行初始化
angular.element(document).ready(function() {
		angular.bootstrap(document, [mainApplicationModuleName]);
});
```

> [!note] 结果
> **ngRoute 模块即安装成功，接下来便可对其进行配置。**

> [!warning] 原文笔误
> 语料中文件夹名写作 **`angualr-route`**，应为 **`angular-route`**——保留原样并标注。

##### 7.7.2 配置URL模式

**默认，ngRoute 使用 URL 中 `#` 之后的部分来进行路由**——**URL 中 `#` 之后部分一般用于页内导航，因此当这部分发生变化时，浏览器不会向服务器发送请求**。
**这一特性使得 AngularJS 的路由模式可以支持很多旧版本的浏览器**，**AngularJS 路由通常类似 `http://localhost:3000/#/example`**。

**Hashbangs 模式**：**由于搜索引擎无法对单页页面进行索引，不利于优化**，**一般可对 URL 进行改造：`http://localhost:3000/#!/example`**——**加入 `!` 后表示搜索引擎抓取被 `!` 标记的页面时，认为它是一个单页面应用，会等到 Ajax 操作执行完成、填充好各路径结构再离开**，**这种模式称为 Hashbangs**。

**通过路由模块配置和 `$locationProvider` 服务实现**，修改 `public/application.js`：

```js
// 应用主模块名
var mainApplicationModuleName = 'mean';
// 创建应用主模块
var mainApplicationModule = angular.module(mainApplicationModuleName, ['ngRoute', 'example']);
<!-- 配置URL模式 -->
mainApplicationModule.config(['$locationProvider', function($locationProvider) {
	$locationProvider.hashPrefix('!');
}]);

// 运用 angular 对象 jqLite 的功能在文件加载完成后，对新创建的 AngularJS 应用进行初始化
angular.element(document).ready(function() {
		angular.bootstrap(document, [mainApplicationModuleName]);
});
```

> [!note] 要点
> **`$locationProvider.hashPrefix('!')` 把 hash 前缀设为 `!`**；**至此，应用的 URL 模式已经配置完成**。

> [!warning] 原文笔误
> 示例中出现了 **HTML 注释 `<!-- 配置URL模式 -->` 写在 JS 文件里**（JS 中应使用 `//`）；另**文件名写作 `applicaiton.js`**、**"搜索引起"应为"搜索引擎"**——保留原样并标注。

##### 7.7.3 AngularJS应用路由

**ngRoute 封装了几个主要实体来对路由进行管理**——**先看 `$routeProvider` 对象**，**它提供了多个用于定义路由行为的方法**。**可在创建模块配置块时，利用依赖注入传入 `$routeProvider` 对象，然后用它来定义路由**。

在 `public/example/config/example.client.routes.js`：

```js
// module获得example模块，再通过config创建新模块的配置块，然后注入'$routeProvider'
angular.module('example').config(['$routeProvider'], function($routeProvider) {
	// 利用'$routeProvider'的when方法创建新路由，when第一个参数即路由的URL，第二个参数可选，定义模块的URL。
	// 当用户进入一个没有定义的路径时，则进入otherwise
	$routeProvider.
	when('/', {
		templateUrl: 'example/views/example.client.view.html'
	}).otherwise({redirectTo: '/'})
});
```

> [!warning] 原文笔误（重要）
> 上例 **`config(['$routeProvider'], function($routeProvider){...})` 的数组写法有误**——**数组标注语法要求最后一个元素是函数**，正确形式应为：
> ```js
> angular.module('example').config(['$routeProvider', function($routeProvider) { ... }]);
> ```
> 保留原样并显式标注。

**`ng-view` 指令**：**该指令用于告诉 AngularJS 将路由中的视图填充到哪个 DOM 元素**——**当用户进入特定 URL，AngularJS 便会将视图填充的结果替换到 `ng-view` 指令标记的 DOM 元素中**。修改 `app/views/index.ejs`：

```html
...
<section ng-view></section>
<!-- 在视图上使用html模板example.client.view.html -->
<section ng-include="'example/views/example.client.view.html'"></section>
...
<!-- 引入路由配置-->
<script type="text/javascript" src="/example/config/example.client.routes.js"></script>		
...
```

> [!note] 验证
> **当访问 `http://localhost:3000/` 时，发现页面自动跳转到 `http://localhost:3000/#!/`，表示 AngularJS 路由模块已经完成。**

#### 7.8 AngularJS服务

**AngularJS 服务都是独立实体，用于 AngularJS 应用之内，以实现不同实体之间的数据共享**（比如从服务器获取数据、共享缓存数据）。
**每个服务作为一个实例（单例）而存在**，因此**可以在 AngularJS 应用内任何两个没有关联的实体之间实现双向数据绑定**。
**服务有两类：一类是 AngularJS 预置的，另一类是自定义的**。

##### 7.8.1 预置服务

| 服务 | 作用 |
|---|---|
| **`$http`** | **用于处理 AJAX 请求** |
| **`$resource`** | **用于处理 REST 风格的 API** |
| **`$location`** | **用于进行 URL 操作** |
| **`$q`** | **用于处理 promise 操作** |
| **`$rootScope`** | **用于返回根 scope 对象** |
| **`$window`** | **用于返回浏览器的 window 对象** |

##### 7.8.2 自定义服务

**用于创建服务的有三个模块方法：`provider()`、`service()` 和 `factory()`**，**都可以通过传入服务名和服务函数来进行创建**，区别如下：

| 方法 | 适用情形 |
|---|---|
| **`provider()`** | **最全面的方法** |
| **`service()`** | **用于将一个服务定义为原型，从服务函数中获取一个新的独立对象的情形** |
| **`factory()`** | **用于提供调用函数返回值一类的服务，一般用于在应用内实现数据和对象的共享访问的情形** |

```js
// 通过 factory() 创建一个服务
angular.module('example').factory('ExampleService', [
function() {
	return ture;
}]);

// service() 创建一个服务
angular.module('example').service('ExampleService', [
function() {
	this.someValue = true;
	this.firstMethod = function {
	};
}]);
```

> [!warning] 原文笔误（三处）
> 1. **`return ture;`** 应为 **`true`**；
> 2. **`this.firstMethod = function { };`** 缺少 **`()`**；
> 3. 正文写作 **"通过 `factroy()`"**，应为 **`factory()`**。
> 全部保留原样并标注。

##### 7.8.3 服务的使用

**只需要将服务注入 AngularJS 组件中即可**：

```js
angular.module('example').controller('ExampleController', ['$scope', 'ExampleService',
	function($scope, ExampleService) {
		$scope.name = 'MEAN';
	}
]);
```

> [!note] 结论
> **这样就可以在控制器中使用 ExampleService 服务了，即可实现信息的共享和利用。**

#### 7.9 管理AngularJS身份验证

**关键在于服务端验证完后，客户端 AngularJS 应用如何知晓并保存状态**：

| 方案 | 评价 |
|---|---|
| ① **使用 `$http` 服务查询用户的身份验证状态** | **缺陷在于整个 AngularJS 应用的所有组件都等待请求的返回** |
| ② **直接由 Express 应用在 EJS 视图中直接填充 user 对象，然后以 AngularJS 服务的方式进行封装** | 推荐 |

##### 7.9.1 将user对象填充到视图

**修改 `app/controllers/index.server.controller.js`**：

```js
exports.render = function(req, res) {
	res.render('index', {
			title: 'Hello World',
			userFullName: JSON.stringify(req.user)
	});	
};
```

**修改 `app/views/index.ejs`**：

```html
<!DOCTYPE html>
<htm xmlns:ng="http://angularjs.org">
	<head>
		<title><%=title %></title>
	</head>
	<body>
		<%if (user) {%>
		<a href="/signout">Sign out</a>
		<% } else  %>
			<a href="/signup">Sign up</a>
			<a href="/signin">Sign in</a>
		<%}%>
		
		<section ng-view></section>
		
		<script type="text/javascript">
			window.user = <%- user || 'null' %>;
		</script>
		
		
		<script type="text/javascript" src="/lib/angular/angular.js"></script>
		<!-- 引入angular-route模块-->
		<script type="text/javascript" src="/lib/angular-route/angular-route.js"></script>
		<!-- 引入新模块 -->
		<script type="text/javascript" src="/example/example.client.module.js"></script>
		<!-- 引入控制器 -->
		<script type="text/javascript" src="/example/example.client.controller.js"></script>
		<!-- 引入路由配置-->
		<script type="text/javascript" src="/example/config/example.client.routes.js"></script>		
		<!-- 引入主模块 -->
		<script type="text/javascript" src="/application.js"></script>
	</body>
</html>
```

> [!note] 机制（必考）
> **user 对象被转换为 JSON 字符串放到应用的主视图里**——**AngularJS 应用引导时，身份验证状态便已经保存好**。**只要用户完成验证，user 对象便会有值，否则会为空（NULL）**。
> 注意 EJS 标签用的是 **`<%- %>`（不转义输出）**，而不是 `<%= %>`——否则 JSON 会被 HTML 转义。

> [!warning] 原文不一致
> 控制器里传的变量名是 **`userFullName: JSON.stringify(req.user)`**，而视图里读取的是 **`user`**；同时视图中 `<%if (user) %>` 也用的是 `user`。**二者变量名不一致**，笔记保留原样并显式标注。

##### 7.9.2 添加身份验证服务

**最好是将所有的用户逻辑包装在一个名为 `users` 的模块之内，再将 Authentication 服务也封装其中**。

**① 在 `public` 目录创建 `users` 目录，其内创建 `services` 目录，新建 `public/users/users.client.module.js`**：

```js
angular.module('users', []);
```

**② 在 `public/users/services` 中创建 `authentication.client.service.js`**：

```js
angular.module('users').factory('Authentication', {
		function() {
			this.user = window.user;
			return {
				user: this.user
			};
		}
});
```

> [!note] 效果
> **这样便实现了 AngularJS 服务中引用的 `window.user` 对象。**

> [!warning] 原文笔误
> **`factory('Authentication', { ... })` 的第二个参数用了对象字面量 `{ }`，而 `factory()` 要求传入函数（或数组标注）**——正确写法应为 `factory('Authentication', function() {...})` 或 `['...', function(){...}]`。保留原样并标注。

**③ 在应用主页面中包含上面创建的服务和模块文件**：

```html
<!-- authentication 服务和模块-->
<script type="text/javascript" src="/users/user.client.module.js"></script>		
<script type="text/javascript" src="/users/services/authentication.client.service.js"></script>		
```

> [!warning] 原文笔误
> 引入路径写作 **`/users/user.client.module.js`**（单数 `user`），而前面创建的文件名是 **`users.client.module.js`**（复数 `users`）——**不一致**，保留原样并标注。

**④ 修改 `public/application.js`，在其中包含 users 模块**：

```js
// 应用主模块名
var mainApplicationModuleName = 'mean';
// 创建应用主模块
var mainApplicationModule = angular.module(mainApplicationModuleName, ['ngRoute', 'users', example']);

mainApplicationModule.config(['$locationProvider', 
	function($locationProvider) {
		$locationProvider.hashPrefix('!');
	}
]);


// 运用 angular 对象 jqLite 的功能在文件加载完成后，对新创建的 AngularJS 应用进行初始化
angular.element(document).ready(function() {
		angular.bootstrap(document, [mainApplicationModuleName]);
});
```

> [!warning] 原文笔误
> 依赖数组写作 **`['ngRoute', 'users', example']`**——**`example'` 缺少开头的单引号**，应为 **`'example'`**。保留原样并标注。

> [!note] 阶段成果
> **users 模块和 Authentication 服务便完成了**——最后一步便是在其他的 Angular 组件中使用这里的 Authentication 服务。

##### 7.9.3 使用身份验证服务

**只需要在身份验证的 AngularJS 实体中注入 Authentication 服务，便可使用 user 对象了**——修改 `public/example/controllers/example.client.controller.js`：

```js
angular.module('example').controller('ExampleController', ['$scope', 'Authentication', function($scope, Authentication) {
		$scope.name = Authentication.user ? Authentication.user.fullName : 'MEAN Application';
}
]);
```

> [!note] 验证方式
> **启动服务 `node server`。运行后访问 `http://localhost:3000/#!/`，注意两个文本框的值，然后登录，成功后再观察两个文本框的值——不一样。**

> [!note] 要点
> 上例**将 Authentication 注入 example 控制器，并引用了模型中的字段**（`fullName`）。

> [!question] 自测
> 1. AngularJS 如何扩展 HTML？双向数据绑定的含义？"唯一数据来源"是什么？
> 2. `angular.module()` 带参数与不带参数的区别？
> 3. 为什么依赖注入要写数组标注语法？压缩会出什么问题？
> 4. 五个核心指令的作用？`ng-app` 的值可以是什么？
> 5. 自动引导与手动引导的区别？`angular.bootstrap()` 的三个参数？
> 6. Bower 的默认安装目录？为什么要改成 `public/lib`？用什么文件配置？
> 7. scope 的树状继承规则是什么？
> 8. ngRoute 在浏览器还是服务器工作？`#` 及 `#!`（Hashbangs）的作用？
> 9. `$routeProvider.when` / `otherwise` / `ng-view` 的配合？
> 10. 六个预置服务？`provider` / `service` / `factory` 的区别？
> 11. 为什么用 EJS 直接填充 user 而不是 `$http` 查询？用哪个 EJS 标签输出？

---

### 第8章 创建MEAN的CRUD模块

> [!tip] 本章定位
> 本章是全书**综合实战章**：把前面 5、6、7 章学到的 **Mongoose** 模型、**Passport** 身份验证、[[AngularJS]] MVC 与 **Express** 路由，组装成一个完整的「文章（Article）增删改查模块」。**一条数据从 HTML 表单一路走到 MongoDB 再走回 HTML** 的完整链路，都在这章。

> [!abstract] 本章主线
> 一个 CRUD 模块 = **两个 MVC 结构**，功能分布在前后端两部分：
> - **Express 端**：Mongoose 模型 + Express 控制器 + Express 路由（对外暴露 REST API）
> - **AngularJS 端**：多个视图 + 控制器 + 服务（`$resource`）+ 路由配置
>
> 两端通过 `ngResource`（`$resource`）通讯，**全程 JSON**。

#### 8.1 CRUD模块简介

> [!note] 核心考点：CRUD 模块的双 MVC 结构
> 一个 CRUD 模块包含**两个 MVC 结构**，功能分布在 AngularJS 和 Express 两部分。
>
> | 端 | MVC 组成 | 具体文件 |
> |---|---|---|
> | **Express 部分** | Model | Mongoose 模型（`article.server.model.js`） |
> | | Controller | Express 控制器（`articles.server.controller.js`） |
> | | Route | Express 路由文件（`articles.server.routes.js`） |
> | **AngularJS 部分** | View | 多个视图（create / view / edit / list） |
> | | Controller | `articles.client.controller.js` |
> | | Service | `articles.client.service.js` |
> | | Route | `articles.client.routes.js` |

> [!warning] 易错点
> 本章原文把 AngularJS 多处写作 `AngualrJS`（字母顺序颠倒），控制器名写作 `AritclesController`（应为 `ArticlesController`），服务注入写作 `'$resoureces'`（应为 `'$resource'`）。这些均为**原文笔误**，下方代码块中**按原文保留**并显式标注，请勿照抄进真实项目。

#### 8.2 配置Express组件

> [!note] 三步骤
> 1. 创建一个 **Mongoose 模型**，用于验证和存储文章数据
> 2. 创建用于处理模块业务逻辑的 **Express 控制器**
> 3. 为控制器方法创建 **REST 风格 API 的路由**

##### 8.2.1 创建Mongoose模型

**第 1 步**：进入 `app/models`，增加 `article.server.model.js`

```javascript
var mongoose = require('mongoose');
var Schema = mongoose.Schema;

var ArticleSchema = new Shcema({
	created: {
		type: Date,
		default: Date.now
	},
	title: {
		type: String,
		default: '',
		trim: true,
		required: 'Title cannot be blank'
	},
	content: {
		type: String,
		default: '',
		trim: true
	},
	creator: {
		type: Schema.ObjectId,
		ref: 'User'
	}
});
// 注册模型，方便以后在控制器中使用
mongoose.model('Article', ArticleSchema);
```

> [!warning] 原文笔误
> 原文写作 `new Shcema({`，应为 `new Schema({)`。此处按原文保留。

> [!note] 字段解析
> | 字段 | 类型 | 约束 | 说明 |
> |---|---|---|---|
> | `created` | `Date` | `default: Date.now` | 创建时间（注意是 `Date.now` **函数引用**，不带括号） |
> | `title` | `String` | `default: ''` / `trim: true` / `required: 'Title cannot be blank'` | 标题；`required` 传的是**字符串**（自定义错误提示） |
> | `content` | `String` | `default: ''` / `trim: true` | 正文；**没有** `required` |
> | `creator` | `Schema.ObjectId` + `ref: 'User'` | —— | **DBRef**：引用 `User` 模型，配合 `populate()` 使用 |

> [!tip] 为什么 `required` 写字符串
> **Mongoose** 的验证器既支持布尔 `required: true`（用默认提示），也支持 `required: '提示语'`（自定义提示）。这里用后者，错误信息会被 `getErrorMessage()` 取出后直接回传给前端 `$scope.error`。

**第 2 步**：将新模型加入应用中，修改 `config/mongoose.js`

```javascript
var config = require('./config');
var mongoose = require('mongoose');
module.exports = function() {
	var db = mongoose.connect(config.db);
	require('../app/models/user.server.model');
	// 加入该模型
	require('../app/models/article.server.model');
	return db;
}
```

> [!info] 关键点
> 模型文件**必须被 `require` 一次**才会执行 `mongoose.model('Article', ...)` 注册。只写文件不加载，后面 `mongoose.model('Article')` 就会取不到模型。
> 注意这里用的是 `require('../app/models/...')` 而**没有接收返回值**——因为模型的注册是副作用。

**第 3 步**：此时模型文件加载完成，应用中便可使用 `Article` 模型。

##### 8.2.2 建立Express控制器

> [!abstract] 控制器职责
> 它包含**一系列的 MongoDB 文档的 CRUD 操作**。进入 `app/controllers` 目录，创建文件 `articles.server.controller.js`。
>
> 先引入依赖，让控制器持有 Mongoose 模型：
>
> ```javascript
> var mongoose = require('mongoose');
> var Article = mongoose.model('Article');
> ```

> [!warning] 原文笔误（路径名不一致）
> 正文里写的是 `articles.server.controller.js`，但后续多处代码注释写的是 `app/controllers/articles.server.controllers.js`（多了个 `s`）；8.2.2 第 9 点又写成 `app/controllers/aritcles.server.controller.js`（`aritcles`）。**以 `articles.server.controller.js` 为准。**

###### 错误处理函数 `getErrorMessage()`

> [!note] 核心考点
> 在逐个实现 CRUD 方法之前，**最好先创建一个用于处理验证和处理各类服务错误的错误处理函数**。
>
> 作用：将 Mongoose 的错误对象转换为简单的错误信息，再返回给控制器的各个方法。

```javascript
var getErrorMessage = function(err) {
	if (err.errors) {
		for (var errName in err.errors) {
			if (err.errors[errName].message)
				return err.errors[errName].message;
		}
	} else {
		return 'Unknown server error';
	}
}
```

> [!tip] 设计意图
> 该方法从错误集合中**遍历，返回第一个有 `message` 属性的错误的 `message`**，这样便不会一下抛出一大堆错误。
> 若 `err` 没有 `errors` 字段（非验证错误），则返回兜底文案 `'Unknown server error'`。

> [!warning] 易错点
> `for...in` 循环在找到第一个 `message` 时 `return`，但**若所有 `err.errors[x]` 都没有 `message`，函数会走完循环返回 `undefined`**（没有兜底）。这是原文实现的一个小缺陷。

###### `create()` 方法

> [!note] 流程
> 创建一个新的 MongoDB article 文档。该方法从 HTTP 请求对象中获取 JSON 对象，用这个 JSON 对象来创建相应的文档，再调用 Mongoose 模型的 `save()` 方法保存到 MongoDB。

```javascript
// 在MongoDB创建article
exports.create = function(req, res) {
	// 通过HTTP req.body创建模型实例，接着将经过Passport身份验证的当前用户设置为文档的creator
	var article = new Article(req.body);
	article.creator = req.user;
	
	article.save(function(err) {
		if (err) {
			return res.status(400).send({message: getErrorMessage(err)});
		} else {
			// 没出错将article转换为json作为响应返回
			res.json(article);
		}
	});
}
```

> [!info] 要点
> - `new Article(req.body)`——直接用请求体构造文档（前端 ngResource 传的就是 JSON，结构天然对齐）
> - `article.creator = req.user`——**`req.user` 由 **Passport** 在 `deserializeUser` 时挂载**，这里把当前登录用户写成创建者
> - 失败用 `res.status(400).send({message: ...})`；成功用 `res.json(article)`

###### `list()` 方法

> [!note] 流程
> 该方法用于实现**返回文章列表**的操作。先使用 Mongoose 模型的 `find()` 方法获取所有文档，再将其转换为 JSON 输出。

```javascript
// 在MongoDB列出所有article
exports.list = function(req, res) {
	// 使用Mongoose的find()方法获取所有文档，并使用created排序。还使用populate方法将user对象的firstName、lastName和fullName属性填充到了articles对象的creator属性中
	Article.find().sort('-created').populate('creator', 'fristName lastName fullName').exec(function(err, articles) {
		if (err) {
			return res.status(400).send({message: getErrorMessage(err)});
		} else {
			res.json(articles);
		}
	});
}
```

> [!warning] 原文笔误
> `populate('creator', 'fristName lastName fullName')` 中 `fristName` 应为 `firstName`。**同一文件下方的 `articleByID` 里写的是正确的 `firstName`**——原文前后不一致，此处按原文保留。

> [!tip] 链式调用拆解
> | 环节 | 作用 |
> |---|---|
> | `Article.find()` | 查出全部文档（返回 Query 对象，尚未执行） |
> | `.sort('-created')` | 按 `created` **降序**（字段名前的 `-` 表示倒序）——最新的文章排最前 |
> | `.populate('creator', 'firstName lastName fullName')` | 把 `creator` 这个 DBRef 替换为真实 User 文档，且只取三个字段 |
> | `.exec(cb)` | 真正执行查询，回调 `(err, articles)` |

> [!question] 自测
> 为什么 `list()` 里要 `populate('creator', ...)`？不 populate 会怎样？前端视图里用到了 `creator` 的哪个字段？

###### `read()` 中间件与 `articleByID()`

> [!note] 核心考点：`read()` 需要的前置中间件
> `read()` 用于提供**从数据库中读取已有文档**这一基本操作，该方法需要读取包含在请求路径中的参数 `articleId`。
>
> Express 的路由提供了 `req.param()` 方法来处理路由参数。通过它，可以设置让包含 `articleId` 路由参数的请求**均先经过特定的中间件处理**，中间件便可通过 `articleId` 从 MongoDB 中检索出对应的 article 对象，并**将其添加到请求对象中**。这样，所有针对已有文档进行操作的控制器方法便可通过请求对象来获取 article 对象。

```javascript
exports.articleByID = function(req, res, next, id) {
	Article.findById(id).populate('creator', 'firstName lastName fullName').exec(function(err, article) {
		if (err)
			return next(err);
		if (!article)
			return next(new Error('Failed to load article '+id));
		req.article = article;
		next();
	});	
}
```

```javascript
exports.read = function(req, res) {
	res.json(req.article);
}
```

> [!info] 要点
> - 签名是 `(req, res, next, id)`——**第四个参数 `id`** 由 `app.param('articleId', articles.articleByID)` 传入
> - 三步处理：查库出错 → `next(err)`；查不到 → `next(new Error('Failed to load article '+id))`；查到 → `req.article = article; next()`
> - 因为 article 对象已经在 `articleByID()` 中间件获取完成了，`read()` 只需 `res.json(req.article)`

> [!tip] 中间件取数的价值
> `update()` / `delete()` / `read()` 三个方法都需要「按 id 取文档」。若不抽中间件，三个方法各查一次库；抽出来后由路由层统一前置，**代码只写一次**。

###### `update()` 方法

```javascript
exports.update = function(req, res) {
	var article = req.article;
	//用 HTTP请求主体中的title字段和content字段更新
	article.title = req.body.title;
	article.content = req.body.content;
	
	article.save(function(err) {
		if (err) {
			return res.status(400).send({message: getErrorMessage(err)});
		} else {
			res.json(article);
		}
	});
}
```

> [!warning] 易错点
> `update()` **没有**用 `findByIdAndUpdate`，而是「取文档 → 改字段 → `save()`」。这样做的好处是**会走 Schema 上的验证器与 `pre('save')` 中间件**；`findByIdAndUpdate` 默认不触发这些。

> [!note] 只更新两个字段
> 只写了 `title` 和 `content`。`created`、`creator` 保持原值——即**不允许通过 update 篡改创建者和创建时间**。

###### `delete()` 方法

```javascript
exports.delete = function(req, res) {
	var article = req.article;
	
	article.remove(function(err) {
		if (err) {
			return res.status(400).send({message: getErrorMessage(err)});
		} else {
			res.json(article);
		}
	});
}
```

> [!info] 要点
> 删除成功后**仍把被删除的 article 以 JSON 返回**。前端 `$remove()` 的回调正是靠这个响应来判断删除完成，并据此从 `$scope.articles` 中移除条目。

###### 身份验证中间件 `requiresLogin()`

> [!abstract] 为什么要抽中间件
> 在编写上述 Express 控制器方法时，发现**大多数是需要对用户身份进行验证的**。比如，如果 `req.user` 对象为空的话，是不能调用 `create()` 方法的。虽然可以在控制器中对其进行检查，但这将导致**大量重复代码**。
>
> 可以用 **Express 链式中间件**禁止未验证的请求调用控制器方法。

> [!note] 放置位置
> 此前的 Express 控制器 `users` 里已经实现一些与身份验证相关的方法，因此**最好在其内实现身份验证中间件**。修改 `app/controllers/user.server.controller.js`，追加：

```javascript
exports.requiresLogin = function(req, res, next) {
	// 验证用户是否通过身份验证
	if (!req.isAuthenticated()) {
		return res.status(400).send({message: 'User is nog logged in'})
	}
	next();
}
```

> [!warning] 原文笔误
> 提示语写作 `'User is nog logged in'`，应为 `'User is not logged in'`（`nog` → `not`）。同时该行结尾**缺少分号**。按原文保留。

> [!info] `req.isAuthenticated()`
> 该方法是 **Passport** 通过 `passport.initialize()` 挂到 `req` 上的，用于判断当前请求是否已登录（内部检查 `req.user` 是否存在）。

###### 授权中间件 `hasAuthorization()`

> [!note] 授权 vs 身份验证
> 上述中间件**无法确定用户是否有操作某个文档的权限**。因此创建授权中间件。
>
> 通常 `update()` 和 `delete()` 方法都**只有创建者才可以调用**，因此对于任何需要执行这些方法的请求，都需要检查编辑者是否的确是文档的创建者。

修改 `app/controllers/articles.server.controller.js`，追加：

```javascript
exports.hasAuthorization = function(req, res, next) {
	// 通过req.article对象和req.user对象确定当前操作的用户是否为创建者
	if (req. article.creator.id !== req.user.id) {
		return res.status(400).send({message: 'User is not Authorized'});
	}
	next();
}
```

> [!warning] 原文笔误
> `req. article.creator.id` 中 `req.` 与 `article` 之间**多了一个空格**（虽不影响 JS 执行，但属明显排版笔误）。另原文把路径写成 `aritcles.server.controller.js`。均按原文保留。

> [!tip] 身份验证 vs 授权（对比表）
> | 中间件 | 检查什么 | 失败提示 | 用在哪些方法 |
> |---|---|---|---|
> | `requiresLogin` | 有没有登录（`req.isAuthenticated()`） | `User is not logged in` | `create` / `update` / `delete` |
> | `hasAuthorization` | 是不是创建者（`req.article.creator.id === req.user.id`） | `User is not Authorized` | `update` / `delete` |

> [!question] 自测
> 1. `requiresLogin` 和 `hasAuthorization` 分别解决什么问题？能否只保留一个？
> 2. `hasAuthorization` 为什么必须放在 `articleByID` **之后**执行？
> 3. `read()` 和 `list()` 为什么不需要这两个中间件？

##### 8.2.3 编写Express路由

> [!abstract] REST 风格架构的三条约定
> REST 风格的架构实现方式多样，但通常基于以下几点实现：
>
> | 约定 | 本文的实现 |
> |---|---|
> | ① 每个资源一个基本 URL | `http://localhost:3000/articles` |
> | ② 使用 **JSON** 作为数据结构，通过请求包体传送 | `req.body` / `res.json()` |
> | ③ 使用标准 HTTP 方法：`GET`、`POST`、`PUT`、`DELETE` | 见下方 API 表 |

> [!note] 文档相关的 API 主要有五个
> | HTTP 方法 | URL | 作用 | 对应控制器方法 |
> |---|---|---|---|
> | `GET` | `http://localhost:3000/articles` | 返回文章列表 | `articles.list` |
> | `POST` | `http://localhost:3000/articles` | 创建并返回文章 | `articles.create` |
> | `GET` | `http://localhost:3000/articles/:articleId` | 请求特定单个文章 | `articles.read` |
> | `PUT` | `http://localhost:3000/articles/:articleId` | 更新并返回文章 | `articles.update` |
> | `DELETE` | `http://localhost:3000/articles/:articleId` | 删除并返回文章 | `articles.delete` |

进入 `app/routes` 文件夹，创建 `articles.server.routes.js`：

```javascript
var users = require('../../app/controllers/users.server.controller');
var articles = require('../../app/controllers/articles.server.controller');

module.export = function(app) {
	// 使用app.route定义了增删改查的基本路由
	// POST方法使用了users.requiresLogin()中间件，确保只有登录用户才能新建文档
	app.route('/api/articles').get(articles.list).post(users.requiresLogin, article.create);
	app.route('/api/articles/:articleId')
		.get(articles.read)
		.post(users.requiresLogin, article.hasAuthorization, articles.update)
		.delete(users.requiresLogin, article.hasAuthorization, articles.delete);
	// app.param()确保有articleId参数的路由都会先调用articles.articleID()中间件
	app.param('articleId', articles.articleByID);
}
```

> [!warning] 原文笔误（本段最密集，务必留意）
> 1. `module.export = function(app)` ——应为 `module.exports`（少了 `s`）。本书前文多处写作 `module.expors`，此处又漏了 `s`，**这是原书反复出现的笔误**。
> 2. `article.create` / `article.hasAuthorization` ——应为 `articles.create` / `articles.hasAuthorization`（变量名为 `articles`，不是 `article`）。
> 3. `POST /api/articles/:articleId` 用于更新——**语义上应为 `PUT`**。原文路由定义里 `.post(...)` 挂的是 `articles.update`，与 REST 约定表里的 `PUT` 不一致。
> 4. 注释里写 `articles.articleID()`，实际方法名是 `articleByID`（大小写不同）。
> 5. API 表中 `DELETE` 的 URL 写作 `http://localhost:3000/aritcles/:articleID`，`aritcles` 拼写有误、参数名 `articleID` 与路由定义的 `articleId` 大小写不一致；且表中写的是 `/articles` 而代码中实际是 `/api/articles`。
>
> 以上均**按原文保留**，请务必理解正确写法。

> [!tip] `app.route()` 链式写法的价值
> `app.route(path).get(...).post(...).delete(...)`——**同一路径的不同 HTTP 方法写在一处**，避免重复书写路径字符串，是 **Express** 推荐的 REST 路由写法。

> [!info] `app.param()` 的触发时机
> `app.param('articleId', articles.articleByID)` 注册后，**任何包含 `:articleId` 参数的路由都会先调用** `articleByID` 中间件。这正是 `hasAuthorization` 能直接读 `req.article` 的前提。

> [!question] 自测
> 1. 为什么 `GET /api/articles` 没挂 `requiresLogin`，而 `POST` 挂了？
> 2. `app.param('articleId', ...)` 的中间件签名为什么是四个参数 `(req, res, next, id)`？
> 3. 若把 `app.param` 那一行删掉，`update()` 会怎样？

##### 8.2.4 配置Express应用

> [!note] 最后一步：加载路由文件
> 为了让 Express 使用新增加的增删改查操作，需要配置应用来加载路由文件。修改 `config/express.js` 文件：

```javascript
...
require('../app/routes/index.server.routes.js')(app);
require('../app/routes/users.server.routes.js')(app);
// 将该路由配置进去
require('../app/routes/articles.server.routes.js')(app);
..
```

> [!warning] 加载顺序
> 路由文件的 `require` **顺序即注册顺序**。按 **Express** 中间件的 FIFO 级联规则，`articles` 的路由追加在 `users` 之后被处理。若后面有通配路由（如 404 兜底），**必须写在更后面**，否则会提前拦截。

#### 8.3 ngResource模块简介

> [!abstract] 为什么需要 ngResource
> 使用 ngResource 模块**更为简便地与 REST 风格数据源通讯**。
>
> 它通过**工厂方法**来表现，用来创建 ngResource 对象以处理 REST 风格资源的基本路由。
>
> 需要使用 **bower** 安装。

> [!info] 对比：手写 `$http` vs `$resource`
> | 方式 | 写法 | 代价 |
> |---|---|---|
> | `$http` | 每个操作手写 `$http.get/post/put/delete(...)` + URL 拼接 | 五个接口五段样板代码 |
> | `$resource` | 一行声明 URL 模板，直接得到 `get/save/query/remove/delete` 五个方法 | 需引入 `angular-resource` |

##### 8.3.1 安装ngResource模块

**第 1 步**：在 `bower.json` 的 `dependencies` 中加入 `angular-resource`，然后执行 `bower update`

```json
{
	"name": "MEAN",
	"version": "0.0.7",
	"dependencies": {
		"angular": "~1.2",		
		"angular-route": "~1.2",
		"angular-resource": "~1.2"
	}
}
```

```bash
bower update
```

> [!tip] `~1.2` 的含义
> `~` 表示「允许补丁与次版本号更新但锁定主版本」，`~1.2` ≈ `1.2.x`。此处 `angular`、`angular-route`、`angular-resource` **三者版本保持一致**，避免 API 不兼容。

**第 2 步**：修改 `app/views/index.ejs`，在主页面包含模块文件

```html
<!DOCTYPE html>
<htm xmlns:ng="http://angularjs.org">
	<head>
		<title><%=title %></title>
	</head>
	<body>
	<% if (userFullName) { %>
	<h2>Hello <%=userFullName%> </h2>
	<a href="/signout">Sign out</a>
	<% } else { %>
	<a href="/signup">Signup</a>
	<a href="/signin">Signin</a>
	<% } %>
		
		<section ng-view></section>
		
		<script type="text/javascript">
			window.user = <$- user|| 'null' %>;
		</script>
		
		
		<script type="text/javascript" src="/lib/angular/angular.js"></script>
		<!-- 引入angular-route模块-->
		<script type="text/javascript" src="/lib/angular-route/angular-route.js"></script>
		<!-- 引入ngResource模块-->
		<script type="text/javascript" src="/lib/angular-resource/angularresource.js"></script>
		<!-- 引入新模块 -->
		<script type="text/javascript" src="/example/example.client.module.js"></script>
		<!-- 引入控制器 -->
		<script type="text/javascript" src="/example/controller/example.client.controller.js"></script>
		<!-- 引入路由配置-->
		<script type="text/javascript" src="/example/config/example.client.routes.js"></script>		
		<script type="text/javascript" src="/users/users.client.module.js"></script>
		<script type="text/javascript" src="/users/services/authentication.client.service.js"></script>		
		<!-- 引入主模块 -->
		<script type="text/javascript" src="/application.js"></script>
	</body>
</html>
```

> [!warning] 原文笔误
> 1. `<htm xmlns:ng="http://angularjs.org">` —— 应为 `<html ...>`。
> 2. `window.user = <$- user|| 'null' %>;` —— EJS 标签写作 `<$- ... %>`，第 7 章中写作 `<%- user || 'null' %>`，此处**明显是第 3 章以来反复出现的标签笔误**。
> 3. `src="/lib/angular-resource/angularresource.js"` —— 官方文件名是 `angular-resource.js`（带连字符），原文写作 `angularresource.js`。
> 4. `src="/example/controller/example.client.controller.js"` —— 路径是单数 `controller`，与第 7 章的 `controllers` 不一致。

> [!note] 引入顺序（重要）
> `angular.js` → `angular-route.js` → `angular-resource.js` → 各业务模块 js → `application.js`（主模块最后加载）
>
> **主模块必须在所有子模块加载完成后再加载**，否则 `angular.module('MEAN', ['ngResource','ngRoute','users','example'])` 找不到依赖。

**第 3 步**：将 ngResource 模块加入应用模块的依赖列表中，修改 `public/application.js`

```javascript
...
var mainApplicationModule = angular.module(mainApplicationModuleName, ['ngResource','ngRoute', 'users', 'example']);
...
```

##### 8.3.2 使用$resource服务

> [!note] 核心考点：`$resource` 工厂方法
> ngResource 模块为开发人员提供了一个**新的工厂模式**，可以将该模块注入 AngularJS 实体中。向 `$resource` 工厂传入一个基础 URL 和配置选项对象，便可实现与后端 REST 风格通信。
>
> 要使用 ngResource 模块，只需要调用 `$resource` 的**工厂方法**即可，该方法将返回一个 `$resource` 对象。工厂方法接收如下**四个参数**：

> [!note] `$resource(url, paramDefaults, actions, options)` 四参数表
> | 参数 | 含义 | 示例 |
> |---|---|---|
> | **URL** | 基础 URL 加**冒号做前缀**的参数 | `/users/:userId` |
> | **ParamDefaults** | URL 参数的默认值，即可以硬编码，也可以用 `@` 做前缀的字符串，这样便可以从数据中获取值作为参数 | `{userId: '@id'}` |
> | **Actions** | 对象，用于表示**扩展默认资源动作集**的自定义方法 | `{update: {method: 'PUT'}}` |
> | **Options** | 对象，用于表示**扩展 `$resourceProvider` 默认行为**的自定义选项 | —— |

> [!note] 返回的 ngResource 对象的五个默认方法
> 可以通过下面的方法处理默认的 REST 风格资源路由，**也可以自定义方法**：
>
> | 方法 | 说明 |
> |---|---|
> | `get()` | 使用 HTTP **GET** 方法请求，并将响应结果导出为 JSON 对象 |
> | `save()` | 使用 HTTP **POST** 方法，创建资源 |
> | `query()` | 使用 HTTP **GET** 方法，请求**集合（数组）** |
> | `remove()` | 使用 HTTP **DELETE** 方法，删除资源 |
> | `delete()` | 同上，删除资源 |

> [!warning] 易错点：`$resource` 返回的是「空对象引用」
> 调用上述方法，将会用到 `$http` 服务，并发起特定 HTTP 方法、URL 和参数的请求。**`$resource` 实例方法立即返回一个空的对象引用**，当服务器响应请求返回数据后，便会用数据来填充对象引用。
>
> 这意味着：**方法调用后不能立刻读取字段**（此时还是空的），但**可以直接把返回值赋给 `$scope`**——AngularJS 的脏检查会在数据填充后自动更新视图。
>
> 也可以传入一个回调函数，当空对象引用被填充时立即执行。

**一个 `$resource` 工厂实例**：

```javascript
// 调用了工厂方法，返回了一个$resource对象
var Users = $resource('/users/:userId', {
	userId: '@id'
});
// 使用$resource的get()方法
var user = Users.get({
	userId: 123
}, function() {
	user.abc = true;
	user.$save();
});
```

> [!info] `'@id'` 的含义
> `ParamDefaults` 中的 `'@id'` 表示：这个 URL 参数的值**从数据对象自身的 `id` 属性上取**。
> 所以调用 `user.$save()` 时，URL 里的 `:userId` 会被替换成 `user.id`——**这就是「从数据中获取值作为参数」**。

> [!question] 自测
> 1. `$resource` 四参数分别是什么？`'@id'` 前缀 `@` 的作用？
> 2. 为什么 `Users.get({userId:123}, cb)` 之后可以立刻 `var user = ...` 但读不到字段？
> 3. `$resource` 默认提供哪五个方法？缺少哪个 HTTP 方法才需要自定义 `update`？

#### 8.4 实现AngularJS的MVC模块

> [!abstract] 组成
> CRUD 模块的第二大部分是 AngularJS MVC 模块，该模块包括：
> - 一个使用 `$resource` 工厂方法与 Express API 进行通信的 **AngularJS 服务**
> - 一个包含客户端模块逻辑的 **AngularJS 控制器**
> - 多个提供给用户进行**增删改查的界面**（视图）

**先创建初始结构**。进入 `public`，创建名为 `articles` 的文件夹，进入 `articles`，创建模块初始化文件 `articles.client.module.js`：

```javascript
angular.module('articles', []);
```

**还需要将新的模块作为依赖添加到主应用模块中**，修改 `public/application.js`：

```javascript
..
var mainApplicationModule = angular.module(mainApplicationModuleName, ['ngResource','ngRoute', 'users', 'example', 'articles']);
...
```

> [!tip] 两次修改 `application.js`
> - 8.3.1：加 `'ngResource'`（引入 ngResource 模块）
> - 8.4：再加 `'articles'`（引入业务模块）
>
> 这样便实现了对新模块的加载，接下来创建模块实体，**先从模块服务部分开始**。

##### 8.4.1 创建模块服务

> [!note] 目的
> 将 `$resource` 工厂方法**封装到单个 AngularJS 服务中**。

进入 `public/articles` 文件夹中，创建名为 `services` 的文件夹，进入该文件夹，创建 `articles.client.service.js` 文件：

```javascript
angular.module('articles').factory('Articles', ['$resoureces', function($resource) {
	return $resource('api/article/:articleId', {
		articleId: '@_id'
	}, {
		update: { // update方法对资源进行扩展的动作参数，其中update()方法使用HTTP PUT方法
			method: 'PUT'
		}
	});
}]);
```

> [!warning] 原文笔误（三处）
> 1. `'$resoureces'` —— 应为 `'$resource'`。**但注意**：数组标注的第一个字符串是**注入名**，写错会导致注入失败。真实项目中必须写 `'$resource'`。
> 2. `'api/article/:articleId'` —— 后端路由是 `/api/articles` 和 `/api/articles/:articleId`（**复数 `articles`**），此处写作单数 `article`，**前后端对不上**。
> 3. `public/aritcles` 文件夹名原文写作 `aritcles`（应为 `articles`）。
>
> 以上均按原文保留。

> [!info] 三个参数逐条解析
> | 参数位置 | 值 | 含义 |
> |---|---|---|
> | 1（URL） | `'api/article/:articleId'` | 冒号前缀的 URL 参数 |
> | 2（ParamDefaults） | `{articleId: '@_id'}` | URL 参数 `articleId` 从数据自身的 `_id` 字段取（MongoDB 主键是 `_id`） |
> | 3（Actions） | `{update: {method: 'PUT'}}` | **自定义 `update` 动作**，使用 HTTP `PUT` |

> [!tip] 为什么要自定义 `update`
> `$resource` 默认只有 `get/save/query/remove/delete`，**没有 `PUT` 方法**。而后端 `update` 用的正是 `PUT`。所以必须用第 3 个参数 `Actions` 扩展。
>
> 这就是为什么后面控制器里能写 `$scope.article.$update(...)`——`update` 动作会被自动映射成实例方法 **`$update`**（前缀 `$`）。

##### 8.4.2 建立模块控制器

> [!note] 定位
> 模块的逻辑全部集中在 AngularJS 控制器里。在这里，控制器提供了**执行增删改查操作所需要的所有方法**。

**第一步**，要创建控制器文件。进入 `public/articles` 创建一个名为 `controllers` 的文件夹，在其中创建 `articles.client.controller.js`：

```javascript
// 新建控制器注入四个服务
// $routeParam：有ngRoute提供，存储后面需要定义的AngularJS路由的路由参数
// $location：用于控制应用的导航
// Authentication：该服务创建于之前的内容，用于提供身份验证信息
// Articles：该服务创建于之前的内容，用于提供一些列同REST风格后端通信的方法
angular.module('articles').controller('ArticleController', ['$scope', '$routeParams', '$location', 'Authentication', 'Articles', function($scope, $routeParam, $location, Authentication, Articles) {
		// 将Authentication服务绑定到控制器的$scope上，这样才能在视图中使用它，
		$scope.authentication = Authentication;
}])
```

> [!warning] 原文笔误与不一致（本段较多）
> 1. 控制器注册名写作 `'ArticleController'`（单数），但**四个视图里写的都是 `ArticlesController` / `AritclesController`**（复数）——**控制器名与视图不一致**，按原文保留。
> 2. 注入数组里是 `'$routeParams'`（复数），但**回调形参写作 `$routeParam`**（单数）。后面 `findOne()` 里用的又是 `$routeParams.articleId`——**形参名与引用名不一致**，这是原文的真实错误，会导致 `undefined`。
> 3. 注释里写 `$routeParam`，与注入名 `$routeParams` 不一致。
> 4. `AngualrJS` / `AngualJS` ——原文多处把 AngularJS 拼成 `AngualrJS`。

> [!note] 四个注入服务的分工
> | 服务 | 来源 | 用途 |
> |---|---|---|
> | `$scope` | AngularJS 内置 | 视图与控制器的**数据桥梁** |
> | `$routeParams` | **ngRoute** 提供 | 存储后面需要定义的 **AngularJS 路由的路由参数**（如 `articleId`） |
> | `$location` | AngularJS 内置 | 用于**控制应用的导航**（跳转） |
> | `Authentication` | 本书前文自建 | 提供**身份验证信息** |
> | `Articles` | 8.4.1 刚建 | 提供一系列同 **REST 风格后端通信**的方法 |

> [!tip] `$scope.authentication = Authentication;`
> 将 `Authentication` 服务绑定到控制器的 `$scope` 上，**这样才能在视图中使用它**。视图里的 `authentication.user._id`、`authentication.user.fullName` 正源于这一行。

###### `create()` 方法

> [!note] 流程
> AngularJS 控制器的 `create()` 方法用于**创建文档**这一基本操作。调用该方法时，从视图获取 `title` 和 `content` 两个字段，通过 `Articles` 服务与对应的后端 REST 接口通信，最终将新文档保存。

```javascript
$scope.create = function() {
	// 创建一个新文档
	var article = new Article({
		title: this.title,
		content: this.content
	});
	// 使用文档资源的$save方法将article对象发送给对应的后端REST接口，同时还传递两个回调函数。
	// 前一个是HTTP请求成功返回200时执行的回调，它使用$location服务导航到刚创建的文档
	// 后一个是HTTP请求服务器失败后返回错误状态吗时执行的回调，将错误信息赋值给$scope，再由视图呈现给用户
	article.$save(function(response) {
		$location.path('articles/'+response_id);
	}, function(errorResponse) {
		$scope.error = errorResponse.data.message;
	});
};
```

> [!warning] 原文笔误（本方法最严重）
> 1. `new Article({...})` 中 `Article` **未定义**——注入的服务叫 `Articles`（复数）。应为 `new Articles({...})`。
> 2. `response_id` —— 应为 `response._id`。
> 3. 注释中「错误状态吗」应为「错误状态码」。
>
> 均按原文保留，请理解正确写法。

> [!info] 两个 `this` 的由来
> `this.title` / `this.content` —— `create()` 是通过 `data-ng-submit="create()"` 调用的，此时 `this` 指向**控制器 `$scope`**，而 `data-ng-model="title"` 已经把输入框绑到了 `$scope.title` 上。所以 `this.title` 取到的就是用户输入。

> [!tip] 双回调模式（本控制器反复出现）
> | 回调 | 触发时机 | 行为 |
> |---|---|---|
> | 第 1 个 | HTTP 请求成功（返回 200） | 用 `$location` 服务**导航**到刚创建/更新的文档 |
> | 第 2 个 | 服务器失败，返回错误状态码 | 把 `errorResponse.data.message` 赋给 `$scope.error`，**由视图呈现给用户** |
>
> 后端 `res.status(400).send({message: getErrorMessage(err)})` 里的 `message` 正是被这里读走的——**前后端错误信息格式在此对齐**。

###### `find()` 和 `findOne()` 方法

> [!note] 两个读取方法
> 控制器需要**两个不同的读取 article 方法**：一个用于检索**单个** article，一个用于检索**多个** article。这两个方法都需要使用 `Articles` 服务与后端 REST 接口通信。

```javascript
$scope.find = function() {
	$scope.articles = Articles.query();
};

$scope.findOne = function() {
	$scope.article = Articles.get({
		articleId: $routeParams.articleId
	});
}
```

> [!info] `query()` vs `get()`
> | 方法 | 返回 | 对应后端 | 用在 |
> |---|---|---|---|
> | `Articles.query()` | **数组**（集合） | `GET /api/articles` → `articles.list` | `list-article` 视图 |
> | `Articles.get({articleId: ...})` | **单个对象** | `GET /api/articles/:articleId` → `articles.read` | `view-article` / `edit-article` 视图 |

> [!warning] 易错点
> `Articles.get()` 返回的是**空对象引用**（见 8.3.2），但这里直接赋给 `$scope.article` 是**正确且推荐**的做法——数据到达后 AngularJS 会自动刷新视图。同理 `Articles.query()` 返回空数组，被填充后 `ng-repeat` 自动渲染。

###### `update()` 方法

> [!note] 流程
> 该方法提供**对现存 article 进行修改**的操作。为此，需要使用 `$scope.article` 对象，并通过视图的 HTML 输入元素对其进行修改，再用 `Articles` 服务与后端 REST 接口通信保存修改后的文档。

```javascript
// 文档资源的$update方法将article对象发送给对应的后端REST接口，同时还传递两个回调函数。
// 前一个是HTTP请求成功返回200时执行的回调，它使用$location服务导航到刚创建的文档
// 后一个是HTTP请求服务器失败后返回错误状态吗时执行的回调，将错误信息赋值给$scope，再由视图呈现给用户
$scope.update = function() {
	$scope.article.$update(function() {
		$location.path('articles/'+$scope.article._id);
	}, function(errorResponse) {
			$scope.error = errorResponse.data.message;
	});
}
```

> [!info] `$update` 从哪来
> 来自 8.4.1 服务定义里第三个参数 `Actions` 的 `{update: {method: 'PUT'}}`。ngResource 会把自定义动作名 `update` 映射成实例方法 **`$update`**。
>
> 因为 `articleId` 的默认值是 `'@_id'`，调用 `$update()` 时 URL 里的 `:articleId` 自动取 `article._id`——**无需手工传参**。

> [!warning] 原文笔误
> 注释中「返回错误状态吗」应为「状态码」；`$scope.update` 结尾缺少分号。按原文保留。

###### `delete()` 方法

> [!note] 流程与两种场景
> 用户可能会在 article 的 **list 视图**和 **read 视图**上执行删除操作，因此 `delete()` 会用到 `$scope.article` 和 `$scope.articles` 两个变量。这意味着删除操作**可能要考虑必要时从 `$scope.articles` 集合中对已删除文档进行移除**的情况。此外还要使用 `Articles` 服务于后端 REST 接口通信删除文档。

```javascript
$scope.delete = function(article) {
	// 用户是在list视图中删除aritcle，不仅需要从后台删除article，用户还需要在前台从$scope.articles中删除相应对象
	if (article) {
		article.$remove(function() {
				for (var i in $scope.articles) {
					if ($scope.articles[i] === article)
						$scope.articles.splice(i, 1);
				}
		});
	} else {
		// 如果是在read视图中，则直接删除$scope.article对象并回到list视图。
		$scope.article.$remove(function() {
			$location.path('articles');
		});
	}
}
```

> [!warning] 原文笔误
> 本节标题下的第一句原文写作「AngularJS 控制器的 **update()** 方法用于删除现存 article」——**应为 `delete()` 方法**。这是原文明显的复制粘贴错误。另注释中 `aritcle` 拼写有误。

> [!note] 分支逻辑
> | 场景 | `article` 实参 | 行为 |
> |---|---|---|
> | **list 视图**删除（`delete(article)` 传了对象） | 有 | 后台 `$remove()` 删除 + 前台遍历 `$scope.articles`，`===` 命中后 `splice(i, 1)` 移除 |
> | **read 视图**删除（`delete()` 无实参） | 无 | 直接 `$scope.article.$remove()`，成功后 `$location.path('articles')` 跳回列表 |

> [!tip] 为什么要 `splice`
> 后端删除成功后，前端的 `$scope.articles` 数组**不会自动同步**。若不手动移除，列表视图上被删的文章仍会显示（直到刷新）。这里用 `===` 引用比较定位下标再 `splice`，是 ngResource 时代的常见写法。

> [!warning] 易错点：`for...in` 遍历数组
> 原文用 `for (var i in $scope.articles)` 遍历数组——`i` 是**字符串**下标。`splice(i, 1)` 中 `splice` 会做类型转换所以能工作，但**在循环中修改正在遍历的数组有风险**。更稳妥的写法是倒序 `for` 循环或用 `indexOf` + `splice`。

> [!question] 自测
> 1. `create()` 里为什么用 `new Articles(...)` 而不是 `new Article(...)`？
> 2. `$update` 方法名是怎么产生的？URL 参数 `articleId` 从哪取值？
> 3. `$scope.delete(article)` 带参与不带参的两条分支分别对应什么视图？为什么要 `splice`？
> 4. `$scope.authentication = Authentication;` 这一行的作用？

##### 8.4.3 实现模块视图

> [!note] 准备
> 进入 `public/articles` 文件夹，创建名为 `view` 的子文件夹（**注意原文是单数 `view`，而 users 模块用的是 `views`**）。

###### create-article 视图

> [!note] 作用
> 该视图提供**创建 article 的界面**。视图包含一个 HTML 表单，它使用控制器的 `create` 方法保存 article。

进入 `public/articles/views` 文件夹，创建 `create-article.client.view.html`：

```html
<section data-ng-controller="AritclesController">
	<h1>New Article</h1>
	<form data-ng-submit="create()" novalidate>
		<div>
			<label for="title">Title</label>
			<div>
				<input type="text" data-ng-model="title" id="title" placeholder="Title" required />
			</div>
		</div>
		
		<div>
			<label for="content">Copntent</label>
			<div>
				<textarea  data-ng-model="content" id="content" rows="10" cols="30" placeholder="content" required></textarea>
			</div>
		</div>		
		
		<div>
			<input type="submit">
		</div>
		
		<div data-ng-show="error">
			<strong data-ng-bind="error"></strong>
		</div>
	</form>
</section>
```

> [!note] 指令解析
> - `ng-model` 指令将用户输入与控制器 scope 中的模型数据绑定
> - 还通过 `ng-controller` 绑定了 `AritclesController` 控制器
> - `ng-submit` 可以让 AngularJS 表单提交后**调用指定的控制器方法**，这里是调用 `create()`
> - 最后部分是显示错误（`data-ng-show="error"` + `data-ng-bind="error"`）

> [!warning] 原文笔误
> 1. `AritclesController` —— 应为 `ArticlesController`（`Aritcles` 拼写颠倒）。**四个视图里这个错反复出现**。
> 2. `<label for="content">Copntent</label>` —— `Copntent` 应为 `Content`。
> 3. `data-ng-model="title"` / `"content"` —— 直接绑在 `$scope` 顶层，与 `create()` 里的 `this.title` / `this.content` 对应。

> [!info] `data-ng-*` 前缀
> 所有指令都写成 `data-ng-xxx` 形式（HTML5 合法属性前缀），等价于 `ng-xxx`。这样可通过 HTML 校验。

###### view-article 视图

> [!note] 作用
> 它给用户提供**查看单个 article** 的界面。其中包含一些 HTML 元素，它使用控制器的 `findOne()` 来获取单个 article。当 article 的**创建者**访问这个视图时，还会显示**删除**和**导航到 edit-article** 的按钮。

创建 `view-article.client.view.html`：

```html
<section data-ng-controller="ArticlesController" data-ng-init="findOne()">
	<h1 data-ng-bind="article.title"></h1>
	<div data-ng-show="authentication.user._id  == article.creator._id" >
		<a href="/#!/articles/{{article._id}}/edit">edit</a>
		<a href="#" data-ng-click="delete();">delete</a>
	</div>
	<small>
		<em>Posted on</em>
		<em data-ng-bind="article.created | data:'mediumDate'"></em>
		<em>by</em>
		<em data-ng-bind="article.creator.fullName"></em>
	</small>
	<p data-ng-bind="article.content"></p>
</section>
```

> [!warning] 原文笔误
> 1. `data-ng-bind="article.created | data:'mediumDate'"` —— 过滤器名写作 **`data`**，应为 **`date`**。这是原文笔误（正确写法 `| date:'mediumDate'`）。
> 2. 本视图的 `data-ng-controller` 写作 `ArticlesController`（正确），与 create/edit/list 三个视图的 `AritclesController`（错误）**不一致**。
> 3. 注释原文写作 `ng-inti` 指令，应为 `ng-init`。
> 4. `authentication.user._id  == article.creator._id` 中有两个空格。

> [!info] 三个关键点
> | 写法 | 作用 |
> |---|---|
> | `data-ng-init="findOne()"` | 打开视图的同时需要加载 article 信息，于是用 `ng-init` 指令让**视图打开时调用**控制器的 `findOne()` |
> | `data-ng-show="authentication.user._id == article.creator._id"` | 用 `ng-show` 控制**只有当访问者是 article 的创建者时**才显示编辑/删除链接 |
> | `href="/#!/articles/{{article._id}}/edit"` | Hashbang 路由（`#!`），跳转到编辑视图；`{{article._id}}` 是插值 |

> [!tip] 前端鉴权 ≠ 后端鉴权
> 这里的 `ng-show` 只是**隐藏按钮**（体验层）。真正的权限拦截必须靠后端 `hasAuthorization` 中间件——否则用户手敲 URL 照样能改别人的文章。

###### edit-article 视图

> [!note] 作用
> 用于**修改 article** 界面。使用 `update()` 方法保存修改的文章。

创建 `edit-article.client.view.html`：

```html
<section data-ng-controller="AritclesController" data-ng-inti="findOne()">
	<h1>Edit Article</h1>
	<form data-ng-submit="create()" novalidate>
		<div>
			<label for="title">Title</label>
			<div>
				<input type="text" data-ng-model="article.title" id="title" placeholder="Title" required />
			</div>
		</div>
		
		<div>
			<label for="content">Copntent</label>
			<div>
				<textarea  data-ng-model="article.content" id="content" rows="10" cols="30" placeholder="content" required></textarea>
			</div>
		</div>		
		
		<div>
			<input type="submit">
		</div>
		
		<div data-ng-show="error">
			<strong data-ng-bind="error"></strong>
		</div>
	</form>
</section>
```

> [!warning] 原文笔误（本视图三处，且第 2 处是功能性错误）
> 1. `data-ng-inti="findOne()"` —— 应为 **`data-ng-init`**。`ng-inti` 不是合法指令，**会导致 `findOne()` 根本不执行**。
> 2. `data-ng-submit="create()"` —— 在**编辑**视图里提交应调用 **`update()`** 而非 `create()`。这是原文的功能性笔误。
> 3. `<label for="content">Copntent</label>` —— 应为 `Content`。
> 4. `data-ng-controller="AritclesController"` —— 应为 `ArticlesController`。

> [!info] 与 create-article 的差别
> | 对比项 | create-article | edit-article |
> |---|---|---|
> | `ng-model` 绑定 | `title` / `content`（`$scope` 顶层） | `article.title` / `article.content`（对象属性） |
> | 提交方法 | `create()` | 应为 `update()`（原文误写为 `create()`） |
> | `ng-init` | 无 | `findOne()`（先加载再编辑） |

> [!tip] 为什么绑定路径不同
> - create：还没有 article 对象，输入框直接绑 `$scope.title`，`create()` 里 `new Articles({title: this.title, ...})` 收集。
> - edit：已有 `$scope.article` 对象，**直接改它的属性**，`update()` 里调 `$scope.article.$update()` 把整个对象 PUT 上去。

###### list-article 视图

> [!note] 作用
> 查看 article **列表**的界面。通过控制器的 `find()` 方法查找所有 article 集合，使用 `ng-repeat` 填充一个 HTML 列表，每条是一个 article。如果还没有任何 article，视图会提供一个导航到 create-article 视图的链接。

创建 `list-article.client.view.html`：

```html
<section data-ng-controller="AritclesController" data-ng-inti="find()">
	<h1>Articles</h1>
	<ul>
		<li data-ng-repeat="article in articles">
			<a data-ng-href="#!/articles/{{article._id}}" data-ng-bind="article.title"></a>
			<br>
			<small data-ng-bind="article.created | date: 'medium'"></small>
			<small></small>
			<small data-ng-bind="article.creator.fullName"></small>
			<p data-ng-bind="article.content"></p>
		</li>
	</ul>
	<div data-ng-hide="!articles || articles.length">
		No articles yet, why don't you <a href="#!/articles/create">create one</a>?
	</div>

</section>
```

> [!warning] 原文笔误
> 1. `data-ng-inti="find()"` —— 应为 `data-ng-init="find()"`（同样会导致 `find()` 不执行）。
> 2. `data-ng-controller="AritclesController"` —— 应为 `ArticlesController`。
> 3. `data-ng-hide="!articles || articles.length"` —— 逻辑有歧义：应理解为「当 articles 为空数组时隐藏」，准确写法是 `data-ng-hide="articles && articles.length"`。原文写法在 `articles` 为 `undefined` 时 `!articles` 为 `true` → `hide` 为 `true` → **反而隐藏了提示**。

> [!info] 三个指令的配合
> | 指令 | 作用 |
> |---|---|
> | `data-ng-init="find()"` | 打开列表视图时立即拉数据 |
> | `data-ng-repeat="article in articles"` | 遍历 `$scope.articles`，每条一个 `<li>` |
> | `data-ng-href="#!/articles/{{article._id}}"` | 点击标题跳到单篇视图（Hashbang） |
> | `article.created \| date: 'medium'` | **此处过滤器名写作 `date`（正确）**——与 view-article 里的 `data` 笔误形成对照 |
> | `article.creator.fullName` | 用到 `list()` 中 `populate('creator', 'firstName lastName fullName')` 填充出来的字段 |

> [!question] 自测
> 1. 四个视图分别叫什么？各自绑定哪个控制器方法？
> 2. `ng-init` 在四个视图里各调用了什么？原文拼写笔误是什么？
> 3. create 与 edit 两个视图的 `ng-model` 绑定路径为何不同？
> 4. `article.creator.fullName` 这个字段是靠后端什么机制填充的？

##### 8.4.4 编写AngularJS路由

> [!note] 最后一步
> 实现 CRUD 模块最后一步，即将视图与 AngularJS 应用路由机制连接起来。这意味着需要**为每个创建的视图指定路由**。

进入 `public/articles` 文件夹，创建名为 `config` 的文件夹，进入新创建的子文件夹，创建 `articles.client.routes.js` 文件：

```javascript
angular.module('articles').config(['$routeProvider', function($routeProvider) {
		$routeProvider.
			when('/articles', {templateUrl: 'articles/views/list-articles.client.view.html'}).
			when('/articles/create', {templateUrl: 'articles/views/create-articles.client.view.html'}).
			when('/articles/:articleId', {templateUrl: 'articles/views/view-articles.client.view.html'}).
			when('/articles/:articleId/edit', {templateUrl: 'articles/views/edit-articles.client.view.html'});
}]);
```

> [!warning] 原文笔误：文件名前后不一致（本段最重要的一处）
> 路由里引用的模板名为 **`list-articles` / `create-articles` / `view-articles` / `edit-articles`**（复数 `articles`），
> 但 8.4.3 中**实际创建的文件名**是 **`create-article.client.view.html` / `view-article.client.view.html` / `edit-article.client.view.html` / `list-article.client.view.html`**（单数 `article`）。
>
> **两者对不上**——照原文抄会导致 404 找不到模板。按原文保留，真实项目中须统一。

> [!info] 路由参数
> 最后两个路由包含了 `articleId` 的路由参数，控制器利用 **`$routeProvider`** 服务提取 `articleId` 参数。
>
> （注：原文此处表述为「利用 `$routeProvider` 服务提取」——实际提取路由参数用的是 **`$routeParams`** 服务，`$routeProvider` 是**配置期**用来定义路由的。这是原文的表述混淆。）

> [!note] 四条路由与视图对应表
> | 路由 | 模板（原文） | 视图 | 控制器方法 |
> |---|---|---|---|
> | `/articles` | `list-articles.client.view.html` | list-article | `find()` |
> | `/articles/create` | `create-articles.client.view.html` | create-article | `create()` |
> | `/articles/:articleId` | `view-articles.client.view.html` | view-article | `findOne()` |
> | `/articles/:articleId/edit` | `edit-articles.client.view.html` | edit-article | `findOne()` + `update()` |

> [!warning] 路由顺序
> `/articles/create` **必须写在 `/articles/:articleId` 之前**。否则访问 `/articles/create` 时，`create` 会被当成 `:articleId` 匹配掉，导致跳转到单篇视图。原文顺序正确。

> [!tip] `otherwise` 去哪了
> 本章路由配置里**没有** `otherwise(...)` 兜底——那是在 `example` 模块的路由配置里统一定义的。业务模块只负责 `when`。

#### 8.5 最终实现

> [!abstract] 收尾三件事
> 1. 在应用主页面中包含模块的 JavaScript 文件
> 2. 在前面的 example 应用中添加一些**连接到新模块的链接**
> 3. 把原本主页的身份验证链接**移入** example 模块的 home 视图

**第 1 步**：修改 `app/views/index.ejs` 文件

```html
..
		<!-- 引入ngResource模块-->
		<script type="text/javascript" src="/lib/angular-resource/angularresource.js"></script>
		
		<script type="text/javascript" src="/articles/articles.client.module.js"></script>
		<script type="text/javascript" src="/articles/controllers/articles.client.controller.js"></script>
		<script type="text/javascript" src="/articles/services/articles.client.services.js"></script>
		<script type="text/javascript" src="/articles/config/articles.client.routes.js"></script>
		
		
		<!-- 引入新模块 -->
		<script type="text/javascript" src="/example/example.client.module.js"></script>
...		
```

> [!warning] 原文笔误：服务文件名不一致
> 8.4.1 中创建的文件名是 **`articles.client.service.js`**（单数 `service`），此处引入的是 **`articles.client.services.js`**（复数 `services`）。**两者对不上**，按原文保留。

> [!tip] 引入顺序（articles 模块内部）
> `module` → `controller` → `service` → `routes`
>
> 即：**先声明模块，再挂实体，最后配路由**。这是 MEAN 项目一致的文件加载约定。

**第 2 步**：把原本主页的身份验证链接去掉，在 example 模块的 home 视图中加上它，并加入 articles 链接。修改 `public/example/views/example.client.view.html`：

```html
<section ng-controller='ExampleController'>
	<div data-ng-show="!authentication.user">
		<a href="/signup">Sign up</a>
		<a href="/signin">Sign in</a>
	</div>
	<div data-ng-show="authentication.user">
		<h1>Hello <span data-ng-bind="authentication.user.fullName"></span></h1>
		<a href="/signout">Sign out</a>
	</div>
	<li><a href="#!/articles">List Articles</a></li>
	<li><a href="#!/articles/create">Create Articles</a></li>
</section>
```

> [!info] 两个 `ng-show` 的互斥
> - `!authentication.user` → 显示 Sign up / Sign in
> - `authentication.user` → 显示 `Hello {{fullName}}` 与 Sign out
>
> 这正是把 `Authentication` 服务绑到 `$scope` 后才能写的视图逻辑（见 8.4.2）。

> [!warning] 原文小问题
> 两个 `<li>` 直接放在 `<section>` 里，外面没有 `<ul>`——HTML 结构不完整。按原文保留。

**第 3 步**：修改 `public/example/controllers/example.client.controller.js`：

```javascript
angular.module('example').controller('ExampleController', ['$scope', 'Authentication', function($scope, Authentication) {
		//$scope.name = Authentication.user ? Authentication.user.fullName : 'MEAN Application';
		$scope.authentication = Authentication;
}
]);
```

> [!info] 变化
> 把原来直接算 `$scope.name` 的写法**注释掉**，改成 `$scope.authentication = Authentication;`——这样 example 视图就可以使用 `Authentication` 服务了（既能读 `user` 又能判空）。
>
> 注意原文的花括号位置：`function(...) { ... \n}` 的 `}` 在下一行——这是原文的排版，不影响执行。

**第 4 步**：运行 `node server`，进入 `http://localhost:3000/#!/`

```bash
node server
```

> [!warning] 原文笔误
> 命令行写作 `node server`，实际项目入口通常是 `server.js`，标准运行命令为 `node server.js`（Node.js 允许省略 `.js` 后缀，所以 `node server` 也能工作）。

> [!tip] 完整链路回顾（本章最有价值的一张图）
> | 步骤 | 层 | 关键代码 |
> |---|---|---|
> | 1 | 视图 | `data-ng-model="title"` 收集输入 → `data-ng-submit="create()"` |
> | 2 | 控制器 | `$scope.create()` → `new Articles({...})` → `article.$save(cb1, cb2)` |
> | 3 | 服务 | `Articles = $resource('api/article/:articleId', {articleId:'@_id'}, {update:{method:'PUT'}})` |
> | 4 | HTTP | `POST /api/articles`（JSON 包体） |
> | 5 | 路由 | `app.route('/api/articles').post(users.requiresLogin, articles.create)` |
> | 6 | 中间件 | `requiresLogin` → `req.isAuthenticated()` |
> | 7 | 控制器 | `exports.create` → `new Article(req.body)` → `article.creator = req.user` → `save()` |
> | 8 | 模型 | `ArticleSchema` 验证 → **Mongoose** → [[MongoDB]] |
> | 9 | 回程 | `res.json(article)` → `cb1` → `$location.path('articles/'+response._id)` → 路由 → view-article 视图 |

> [!question] 自测
> 1. 一个 CRUD 模块在 Express 端与 AngularJS 端分别由哪些文件组成？
> 2. `ArticleSchema` 的 `creator` 字段如何定义？`populate` 的作用？
> 3. `getErrorMessage()` 为什么要「只返回第一个 message」？
> 4. `articleByID` 为什么是四个参数？它挂 `req.article` 的意义？
> 5. `requiresLogin` 与 `hasAuthorization` 的区别？分别用于哪些方法？
> 6. 五个 REST API 分别是什么？`app.route()` 链式写法的好处？`app.param()` 的作用？
> 7. `$resource` 四参数？`'@_id'` 的含义？为什么必须自定义 `update`？
> 8. 控制器的五个方法：`create` / `find` / `findOne` / `update` / `delete` 各自做了什么？
> 9. 四个视图各自绑定什么方法？`ng-init` 的作用？
> 10. 从表单输入到 MongoDB 落库再到视图刷新，完整链路能复述吗？

---

### 第10章 MEAN应用的测试

> [!tip] 本章定位
> 本章把 [[MEAN]] 全栈应用**两端分别测起来**：后端（**Express** + **Mongoose**）用 **Mocha + Should.js + SuperTest**，前端（[[AngularJS]]）用 **Jasmine + Karma（单元测试）+ Protractor（E2E 测试）**。
>
> 注意：**原书第 9 章未纳入本源文件**（详见文末「未纳入源文件」一节），本章直接从第 8 章跳到第 10 章。

> [!abstract] 本章主线
> | 端 | 测试框架 | 断言库 | 运行器 |
> |---|---|---|---|
> | Express（模型） | **Mocha** | Should.js | `mocha` 命令行 |
> | Express（控制器） | **Mocha** | SuperTest（HTTP 断言） | `mocha` 命令行 |
> | AngularJS 单元 | Jasmine | Jasmine 自带 `expect().toBe()` | Karma + PhantomJS |
> | AngularJS E2E | Jasmine | Jasmine | Protractor + WebDriver |

#### 10.1 JavaScript测试简介

> [!note] 核心考点：TDD 与 BDD 的关系
> **BDD**（Behavior-Driven Development，行为驱动开发）是 **TDD 的一个子集**，用于帮助开发人员**确定测试的边界**，并利用**行为术语**来表达测试流程。
>
> - **TDD**：提供测试编写的**大纲**
> - **BDD**：提供编写测试的**具体术语**

> [!info] 一句话区分
> TDD 回答「**测什么**」（大纲/边界），BDD 回答「**怎么描述**」（`describe` / `it` / `should` 这类行为化语言）。
> 本章的 Mocha 与 Jasmine **都采用 BDD 接口**，方法名高度一致：`describe()`、`it()`、`beforeEach()`、`afterEach()`。

#### 10.2 Express应用测试

> [!abstract] 测什么
> 在 MEAN 应用的 Express 部分中，**大部分应用逻辑都封装在控制器中，但 Mongoose 模型也承担部分工作**。要合理覆盖 Express 应用的代码，就需要**同时针对模型和控制器**来编写相应测试。
>
> 为此：
> - 将 **Mocha** 作为**测试框架**
> - 将 **Should.js** 断言库作为**测试模型**（测试 Mongoose 模型/对象）
> - 将 **SuperTest** HTTP 断言库作为**测试控制器**
> - 还需要提供**测试控制文件**（测试环境配置）

> [!warning] 原文笔误
> 本节标题写作 `Epxress应用测试`，应为 `Express应用测试`。本章标题 `10.1 Javascript测试简介` 中 `Javascript` 应为 `JavaScript`。均按原文保留。

> [!question] 自测
> 为什么模型用 Should.js 而控制器必须用 SuperTest？两者测试的「对象」有何本质区别？

##### 10.2.1 Mocha简介

> [!note] 核心考点
> 它**支持 TDD 和 BDD 单元测试**，由 **Node.js** 执行测试，且支持**同步和异步**代码的测试。
>
> Mocha 遵循 **Node.js 扩展的开发理念，并没有内置断言库**。它可支持生成多种报告。Mocha 主要通过**命令行工具**实现和应用。

> [!warning] 关键特性：无内置断言
> Mocha **只负责组织与运行测试，不负责断言**。断言必须外接库——本章用 Should.js（模型）和 SuperTest（控制器）。这与 Jasmine 不同（Jasmine 自带断言）。

> [!note] Mocha 的 BDD 接口（六个描述方法）
> Mocha 测试的 BDD 接口包括多个描述方法，测试人员可以利用这些方法**对测试场景进行描述**：
>
> | 方法 | 作用 |
> |---|---|
> | `describe(description, callback)` | 将**测试集**利用描述进行封装的基本方法，回调函数用于定义测试指标和测试子集 |
> | `it(description, callback)` | 将**测试指标**利用描述进行封装的基本方法，回调函数用于定义实际的测试逻辑 |
> | `before(callback)` | 在**测试集运行前执行一次** |
> | `beforeEach(callback)` | 在**测试指标运行前都执行一次** |
> | `after(callback)` | （原文未给出说明）在测试集运行后执行一次 |
> | `afterEach(callback)` | （原文未给出说明）在每个测试指标运行后执行一次 |

> [!info] 语料缺失补充（语料外补充）
> 原文对 `after(callback)` 与 `afterEach(callback)` 两行的说明**为空**（只有方法名与冒号）。按其对称语义，`after` 在测试集结束后执行一次，`afterEach` 在每个测试指标结束后执行一次——本章 10.2.7 的测试代码正是用 `afterEach` 清理 MongoDB 集合。

> [!note] 为什么还需要断言库
> 通过这些方法，便可以遵循 BDD 范式对单元测试进行定义。不过由于**任何测试都通过判断目标代码的测试结果是否符合开发人员的预期**，从而得出对应的测试结论。**但如果没有断言表达式，将无法对代码进行预期判定**。为了对测试结果进行认定，就需要用到断言库。

##### 10.2.2 Should.js

> [!note] 核心考点
> Should.js 用于编写**兼具可读性和功能性的验证表达式**。它对每个断言都会**封装为对象**，因此可用**链式方式**组织断言：

```javascript
user.should.be.an.Object.and.have.property('name', 'tj');
```

> [!info] 链式结构拆解
> `user.should` → `.be.an.Object` → `.and.have.property('name', 'tj')`
>
> 读起来就是一句英文：「user **should be an Object and have property** 'name' equals 'tj'」——这正是 BDD「用行为术语表达」的体现。

> [!warning] 局限性
> 由于它**不能用来测试 HTTP 服务器端请求**，为此，还需要借助其他断言库（→ SuperTest）。

> [!tip] 常用断言对照
> | 断言 | 含义 |
> |---|---|
> | `should.exist(err)` | 期望 `err` **存在**（用于验证「应当保存失败」） |
> | `should.not.exist(err)` | 期望 `err` **不存在**（用于验证「应当保存成功」） |
> | `x.should.be.an.Object` | 类型为 Object |
> | `x.should.be.an.Array` | 类型为 Array |
> | `x.should.have.property('k', v)` | 有属性 `k` 且值为 `v` |
> | `arr.should.have.lengthOf(1)` | 数组长度为 1 |

##### 10.2.3 SuperTest

> [!note] 核心考点
> 它为测试人员提供了**创建 HTTP 断言的抽象层**。它**并不是用来测试对象的**，而是用来创建**针对 HTTP 服务端的相关测试**的断言表达式的。
>
> 在这里，用它来**测试控制器**，可用来覆盖所有暴露给浏览器的代码。因此，它会使用 **Express 应用程序对象**，用以测试 Express 服务端的响应。

```javascript
request(app).get('/user')
	.set('Accept', 'application/json')
	.expect('Content-Type', '/json/')
	.expect(200, done);
```

> [!info] 四步链式解析
> | 环节 | 作用 |
> |---|---|
> | `request(app)` | 传入 **Express 应用对象** `app`（这就是为什么测试文件要 `require('../../server.js')`） |
> | `.get('/user')` | 发起 GET 请求（对应 `.post()` / `.put()` / `.delete()`） |
> | `.set('Accept', 'application/json')` | 设置请求头 |
> | `.expect('Content-Type', '/json/')` | 断言响应头正则匹配 |
> | `.expect(200, done)` | 断言状态码为 200，并把 `done` 交给 Mocha（异步结束信号） |

> [!tip] 另一个写法：`.end(cb)`
> 除了 `.expect(200, done)`，也可以 `.end(function(err, res) { ... res.body.should... })`——在回调里**拿到响应体 `res.body` 后用 Should.js 做对象断言**。10.2.7 的控制器测试用的正是这种组合：**SuperTest 发请求 + Should.js 验 body**。

##### 10.2.4 Mocha的安装

> [!note] 以全局方式安装
> ```bash
> npm install -g mocha
> ```
>
> 这样将其安装到**全局的 `node_modules` 目录**中。

> [!info] 为什么全局装
> Mocha 是**命令行工具**（`mocha` 命令），不是项目运行时依赖。全局安装后可在任意目录直接执行 `mocha`。（参见 1.6 节：全局包在 Windows 下位于 `AppData\Roaming\npm\node_modules`。）

##### 10.2.5 安装Should.js和SuperTest模块

> [!note] 修改 `package.json`
> 与上节不同，Should.js 与 SuperTest 是**项目依赖**，写进 `devDependencies`：

```json
{
	"name": "MEAN",
	"version": "0.0.3",
	"dependencies": {
		"express": "~4.8.8",
		"morgan": "~1.3.0",
		"compression": "~1.0.11",
		"body-parser": "~1.8.0",
		"method-override": "~2.2.0",
		"express-session": "~1.7.6",
		"ejs": "~1.0.0",
		"connect-flash": 	"~0.1.1",
		"mongoose": "~3.8.15",
		"passport": "~0.2.1",
		"passport-local":"~1.0.0",
		"socket.io": "~1.1.0",
		"connect-mongo": "~0.4.1",
		"cookie-parser": "~1.3.3"
	},
	"devDependencies": {
		"should": "~4.0.4",
		"supertest": "~0.13.0"
	}
}
```

> [!abstract] `dependencies` vs `devDependencies`
> | 字段 | 用途 | 是否随生产环境安装 |
> |---|---|---|
> | `dependencies` | 应用**运行时**需要的包（express / mongoose / passport…） | 是 |
> | `devDependencies` | **开发时**使用（should / supertest / karma…） | 否（`NODE_ENV=production` 时跳过） |
>
> `devDependencies` 用于开发时使用。修改后执行 `npm install`。

> [!warning] 原文笔误
> 正文写作「修改 `pacakge.json`」，应为 `package.json`。另 `"connect-flash": 	"~0.1.1"` 中冒号后有多余制表符。

##### 10.2.6 测试环境配置

> [!note] 新建一个 `test.js`，放在 `config/env` 目录下

```javascript
module.exports= {
	db: 'mongodb://localhost/mean-book-test',
	sessionSecret: 'Your application Session secret',
	viewEngine: 'ejs'
}
```

> [!info] 要点
> **使用了另一个数据库**（`mean-book-test`，对比开发库通常是 `mean-book`），**其他属性没变**。
>
> 这样测试写入/清空数据**不会污染开发库**——这正是 10.2.7 里 `afterEach` 敢直接 `Article.remove()` / `User.remove()` 清表的前提。

> [!warning] 原文笔误
> 正文写作「放在 `config/env` 目录**相爱**」，应为「目录下」。

> [!tip] 环境配置文件如何被选中
> 结合 3.10 节的 `NODE_ENV` 机制：运行时 `NODE_ENV=test` → 应用加载 `config/env/test.js` → 连到 `mean-book-test` 库。**所以执行测试前必须先设 `NODE_ENV=test`**（见 10.2.8）。

##### 10.2.7 编写Mocha测试

> [!abstract] 编写测试第一步：划分可测试单元
> 编写测试第一步，**识别 Express 应用组件，并为其划分为可测试单元**。由于已经划分为模型和控制器了，只需对模型和控制器进行分别测试。
>
> 接下来，需要将这些组件划分为代码逻辑，再逐一单元测试：
> - 可以对**每个方法**都编写单元测试
> - 也可以将**多个方法一起测试**——如果不是每个方法都对重要的操作单独处理的话
> - **Mongoose 模型需要针对每个模型方法单元测试**

> [!note] BDD 范式的两层结构
> 在 BDD 范式中，使用 **`describe` 方法描述测试方案**，在描述完测试方案和结构后，使用 **`it()` 定义测试指标**，测试框架将**每个 `it()` 语句块作为一个单元测试**，每个都需要**一个或多个断言表达式**。

###### 测试Express模型

> [!note] 目标
> 在模型测试中，将编写**两个针对模型的 `save()` 方法测试**。为存放测试 Mongoose Articles 模型的代码，在 `app/tests` 目录中创建文件 `article.server.model.test.js`。

> [!warning] 原文笔误
> 正文写作 `Artciles` 模型（应为 `Articles`）；注释写作「清理 MongoDB 的 **Aricle** 集合」（应为 `Article`）。按原文保留。

```javascript
var app = require('../../server.js');
var should = require('should');
var mongoose = require('mongoose');
var User = mongoose.model('User');
var Article = mongoose.model('Article');
var user, article;

describe('Article Model Unit Tests', function() {
		// 建立新user和article对象，beforeEach在每个测试前都会被执行一遍的代码，before()是在整个测试前只执行一次
		beforeEach(function(done) {
				user = new User({
					firstName: 'Full',
					lastName: 'Name',
					displayName: 'Full Name',
					email: 'test@test.com',
					username: 'username',
					password: 'password'
				});
				
			user.save(function() {
					article = new Article({
						title: 'Article Title',
						content: 'Article Content',
						user: user
					});
			});	
			// 调用回调done()表示可以继续测试
			done();
		});
});

// 测试save方法
describe('Testing the save method', function() {
		it('Should be able to save without problems', function() {
				article.save(function() {
					should.not.exist(err);
				});
		});
		
		it('Should not be able to save without a title', function() {
				article.title = '';
				article.save(function() {
					should.exist(err);
				});
		});		
});


// 清理MongoDB的Aricle集合和User集合，afterEach在每个测试完成的时候运行一次
afterEach(function(done) {
	Article.remove(function() {
			User.remove(function() {
					done();
			});
	});
});
```

> [!warning] 原文代码的几处实际问题（重要）
> 1. `article.save(function() { should.not.exist(err); })` —— **回调函数没有声明 `err` 形参**！应为 `function(err) {...}`。原文两处 `save` 回调都漏了 `err`。
> 2. `new Article({... user: user})` —— 字段名写作 **`user`**，但 8.2.1 的 `ArticleSchema` 定义的是 **`creator`**。应写作 `creator: user`（或 `creator: user._id`）。
> 3. 两个 `it()` 的回调**没有接收 `done` 参数也没调用 `done()`**，Mocha 无法感知异步结束——实际上这两个断言可能根本不会被执行到。正确写法是 `it('...', function(done) { article.save(function(err) { should.not.exist(err); done(); }); })`。
> 4. `describe(...)` 里的 `beforeEach` 在 `done()` 的位置有问题：`done()` 写在了 `user.save()` 回调**之外**，导致异步未等完成就放行。
>
> 以上均按原文保留，但**务必理解正确写法**（见下方对比）。

> [!tip] 正确写法对照（语料外补充，便于复习）
> ```javascript
> it('Should be able to save without problems', function(done) {
>     article.save(function(err) {
>         should.not.exist(err);
>         done();
>     });
> });
> ```
> 三个要点：① `it` 回调接收 `done`；② `save` 回调声明 `err`；③ 断言后调用 `done()` 通知 Mocha 异步结束。

> [!note] 两个测试的设计意图
> | `it` 描述 | 操作 | 断言 | 验证什么 |
> |---|---|---|---|
> | Should be able to save without problems | 正常保存 | `should.not.exist(err)` | 合法数据能通过 `ArticleSchema` 验证 |
> | Should not be able to save without a title | 把 `title` 置为 `''` 再保存 | `should.exist(err)` | `required: 'Title cannot be blank'` 生效 |
>
> **这正是 8.2.1 里 `title` 字段 `required` 约束的回归测试**——前后章呼应。

> [!info] `afterEach` 的清理
> `Article.remove(...)` 与 `User.remove(...)` **嵌套**执行（先清 Article 再清 User），都完成后调用 `done()`。保证每个测试跑完不留脏数据。

###### 测试Express控制器

> [!note] 两种方案
> 用两个测试方法检测控制器的**检索方法**。有两个选择：
> 1. **直接对控制器的方法**进行测试
> 2. **在测试中定义控制器的 Express 路由**（本例采用）
>
> 使用第二种，在 `app/tests` 中创建 `articles.server.controller.tests.js`：

> [!tip] 为什么选第二种
> 直接调控制器方法需要手工伪造 `req` / `res` 对象（还要模拟 `res.json` / `res.status().send()`）。而**让 SuperTest 打真实 HTTP 请求走完整路由链**，能顺带覆盖路由配置、中间件（`articleByID`）与序列化，覆盖度更高。

```javascript
var app = require('../../server.js');
var should = require('should');
var mongoose = require('mongoose');
var User = mongoose.model('User');
var Article = mongoose.model('Article');
var user, article;

describe('Article Controller Unit Tests', function() {
		beforeEach(function(done) {
				user = new User({
					firstName: 'Full',
					lastName: 'Name',
					displayName: 'Full Name',
					email: 'test@test.com',
					username: 'username',
					password: 'password'
				});
				
			user.save(function() {
					article = new Article({
						title: 'Article Title',
						content: 'Article Content',
						user: user
					});
			});	
			// 调用回调done()表示可以继续测试
			done();
		});
});

describe('Testing the GET methods', function() {
	 it('Should be able to get the list of articles', function(done) {
		 request(app).get('/app/articles/')
			.set('Accept', 'application/json')
			.expect('Content-Type', '/json/')
			.expect('200')
			.end(function(err, res) {
					res.body.should.be.an.Array.and.have.lengthOf(1);
					res.body[0].should.have.property('title', article.title);
					res.body[0].should.have.property('content', article.content);
			});
			done();
	 });
	 
	 it('Should be able to get the specific article', function(done) {
		 request(app).get('/app/articles/'+article.id)
			.set('Accept', 'application/json')
			.expect('Content-Type', '/json/')
			.expect('200')
			.end(function(err, res) {
					res.body.should.be.an.Object.and.have.property('title', article.title);
					res.body.should.have.property('content', article.content);

			});
			done();
	 });	 
});

	 
// 清理MongoDB的Aricle集合和User集合，afterEach在每个测试完成的时候运行一次
afterEach(function(done) {
	Article.remove(function() {
			User.remove(function() {
					done();
			});
	});
});
```

> [!warning] 原文笔误（本段较多）
> 1. **`request` 未引入**：文件头部只 `require` 了 `server.js` / `should` / `mongoose`，**没有 `var request = require('supertest');`**。照原文跑会 `request is not defined`。
> 2. **URL 路径写成 `/app/articles/`** —— 8.2.3 里定义的路由是 **`/api/articles`**（`api` 不是 `app`）。
> 3. `.expect('200')` —— SuperTest 的状态码断言应传**数字** `200`，传字符串 `'200'` 不匹配。
> 4. `done()` 写在了 `.end(...)` 回调**外面**，异步未结束就通知 Mocha（正确做法是放在 `end` 回调内部最后一行）。
> 5. 第二个 `it` 中 `res.body.should.be.an.Object.and.have.property('title', ...)` 后又写 `res.body.should.have.property(...)`——链式写法混用，语义上第一条已足够。
> 6. 文件名写作 `articles.server.controller.tests.js`（`tests` 复数），而模型测试文件是 `article.server.model.test.js`（`test` 单数），**命名不统一**。
>
> 以上均按原文保留。

> [!info] 两个 GET 测试对比
> | 测试 | 请求 | 响应断言 | 对应后端 |
> |---|---|---|---|
> | 列表 | `GET /app/articles/` | `res.body` 是**数组**且长度为 1，第 0 项的 `title` / `content` 匹配 | `articles.list` |
> | 单篇 | `GET /app/articles/{id}` | `res.body` 是**对象**且有 `title` / `content` | `articles.read`（经 `articleByID`） |

> [!tip] SuperTest + Should.js 组合拳
> `.end(function(err, res) { res.body.should.be.an.Array... })`
> —— **SuperTest 负责「发请求 + 验状态码/头」**，**Should.js 负责「验响应体结构」**。这就是 10.2 开头说的「Should.js 测模型、SuperTest 测控制器」在实际代码里的落地形态。

##### 10.2.8 执行Mocha测试

> [!note] 运行方式
> 要运行 Mocha 测试，必须借助安装的 **Mocha 命令行工具**。使用命令行工具进入**项目根目录**，然后运行如下命令：

```bash
$ NODE_ENV=test mocha --reporter spec app/tests
```

> [!note] Windows 环境
> 如果是 Windows 环境，则改为：
> ```bash
> set NODE_ENV=test
> ```
> 然后执行
> ```bash
> mocha --reporter spec app/tests
> ```

> [!abstract] 参数拆解
> | 片段 | 含义 |
> |---|---|
> | `NODE_ENV=test` | 首先对**环境变量设置为 `test`**，表示使用**测试环境配置文件**（即 10.2.6 的 `config/env/test.js`，连到 `mean-book-test` 库） |
> | `mocha` | 调用全局安装的 Mocha 命令行工具 |
> | `--reporter spec` | `-reporter` 的两个参数中**第一个表示 Mocha 将使用 `spec` 生成报告** |
> | `app/tests` | **第二个表示报告位置**（即测试文件所在目录） |

> [!warning] 原文表述勘误（语料外补充）
> 原文说「`-reporter` 两个参数第一个表示……第二个表示报告位置」——实际 `--reporter` **只接受一个参数**（报告格式，这里是 `spec`）；后面的 `app/tests` 是**Mocha 要执行的测试文件/目录路径**，并非 `--reporter` 的第二个参数。

> [!tip] Windows 与 Unix 设置环境变量的差异
> | 系统 | 写法 |
> |---|---|
> | Unix / macOS | `NODE_ENV=test mocha ...`（行内前缀，仅对该条命令生效） |
> | Windows（cmd） | 先 `set NODE_ENV=test`（对当前会话生效），再单独执行 `mocha ...` |

> [!question] 自测
> 1. TDD 与 BDD 的关系？
> 2. Mocha 为什么需要外接断言库？Jasmine 呢？
> 3. `describe` / `it` / `before` / `beforeEach` / `after` / `afterEach` 各自的触发时机？
> 4. Should.js 与 SuperTest 的分工？
> 5. 为什么测试要用单独的数据库？配置文件叫什么？怎么被加载？
> 6. `dependencies` 与 `devDependencies` 的区别？
> 7. 模型测试与控制器测试各测什么？控制器测试为什么选「定义路由」而非「直接调方法」？
> 8. 执行测试的命令与两个参数分别是什么？Windows 下怎么设环境变量？

#### 10.3 AngularJS应用测试

> [!abstract] 三层测试体系
> | 层次 | 工具 | 位置 |
> |---|---|---|
> | 单元测试框架 | **Jasmine** | —— |
> | 单元测试运行器 | **Karma**（浏览器：PhantomJS） | `public/*/tests/unit/*.js` |
> | E2E 测试 | **Protractor**（WebDriver） | `public/*/tests/e2e/*.js` |

##### 10.3.1 Jasmine框架简介

> [!note] 核心考点
> 它用来进行**单元和 E2E 测试**对 [[AngularJS]] 应用。它也**是 BDD 范式的测试框架**，采用了**与 Mocha 一样的 BDD 接口**，如 `describe()`、`it()`、`beforeEach()` 和 `afterEach()` 等方法。
>
> **Jasmine 自带断言功能**（与 Mocha 不同），可在 **`expect()` 方法后面链上 Matchers 的断言方法**。
>
> **Matchers 的基本功能是对实际对象和期望值进行布尔比较。**

```javascript
describe('Matchers Example',  function() {
	it('Should present be to Be matcher example', function() {
		var a  =1;
		var b = a;
		expect(a).toBe(b);
		expect(a).not.toBe(null);
	});
});
```

> [!warning] 关键：`toBe` 用 `===` 比较
> **`toBe` 方法使用 `===` 比较**。这意味着 `expect({}).toBe({})` 会**失败**（对象引用不同）——比较对象内容要用 `toEqual`（见 10.3.2 路由测试与指令测试）。

> [!warning] 原文笔误
> 框架名原文写作 **`Jasmin`**（应为 **Jasmine**，结尾缺 `e`）。`it` 的描述 `'Should present be to Be matcher example'` 语序有误。均按原文保留。

> [!tip] Mocha vs Jasmine 对比（语料外补充，便于复习）
> | 对比项 | Mocha | Jasmine |
> |---|---|---|
> | 定位 | 测试**框架** | 测试**框架** |
> | 内置断言 | **无**（需 Should.js / Chai） | **有**（`expect().toBe()`） |
> | BDD 接口 | `describe` / `it` / `before(Each)` / `after(Each)` | 同上，**一样** |
> | 运行环境 | Node.js | 浏览器（经 Karma）或 Node |
> | 本章用途 | 测 Express 端 | 测 AngularJS 端 |

##### 10.3.2 AngularJS单元测试

> [!note] 可测性来源
> AngularJS 可以**分离代码**，它的**控制器、服务、指令**等组件，都可以当做**独立的部分**测试。

###### Karma

> [!note] 定义
> ① 一个 **AngularJS 测试管理实用工具**。
>
> Karma 会**开启一个 web 服务器**，并在选择的浏览器中执行**被测试代码和测试代码**，然后将测试结果显示到命令行工具。它还支持使用**真实设备和浏览器**进行测试，并提供相应的测试结果，支持通过**流程控制 IDE 和命令行**，还支持**各种框架**的测试。它也支持**各类插件**，使得开发人员能使用流行的测试框架。
>
> ② 例子中，选用 **Jasmine 作为测试框架**，**PhantomJS 作为浏览器启动器**。

> [!info] Karma 的工作流程（语料外补充整理）
> 1. 读取 `karma.conf.js`
> 2. 启动本地 web 服务器
> 3. 启动配置的浏览器（此处是 PhantomJS——**无头浏览器**，无需图形界面）
> 4. 把 `files` 列表里的源码 + 测试代码注入浏览器执行
> 5. 收集结果，用 `reporters` 输出到命令行

###### 安装Karma命令行工具

```bash
npm install - g karma-cli
```

> [!warning] 原文笔误
> 命令写作 `npm install - g karma-cli`，`-` 与 `g` 之间**多了空格**。正确写法是 `npm install -g karma-cli`。

**配置依赖**，修改 `package.json`：

```json
...
	"devDependencies": {
		"should": "~4.0.4",
		"supertest": "~0.13.0",
		"karma": "~0.12.23",
		"karma-jasmine": "~0.2.2",
		"karma-phantomjs-launcher": "~0.1.4",
	}
..
```

```bash
npm install
```

> [!warning] 原文笔误：JSON 尾随逗号
> `"karma-phantomjs-launcher": "~0.1.4",` 后面**有一个多余的逗号**（数组/对象最后一项后不能有逗号）。这在严格 JSON 解析下会报错，Node 的 `require` 对 `.json` 比较严格——实际使用时需删掉。按原文保留。

> [!note] 三个 Karma 相关包
> | 包 | 作用 |
> |---|---|
> | `karma` | Karma 核心 |
> | `karma-jasmine` | Karma 的 **Jasmine 框架适配器** |
> | `karma-phantomjs-launcher` | Karma 的 **PhantomJS 浏览器启动器** |

###### 配置Karma

> [!note] 配置文件查找规则
> 测试执行时，Karma 会先在**应用的根目录**中查找名为 **`karma.conf.js`** 的配置文件。这个配置文件是可以使用命令行的参数来自定义的。

进入应用根目录，创建名为 `karma.conf.js` 的文件：

```javascript
module.exports = function(config) {
	config.set({
		// 告诉Karma使用的Jasmie测试框架
		frameworks: ['jasmine'],
		// 测试需要包含的文件列表，可使用shell通配符来匹配文件，上述代码包含javascript库文件和模块文件，但排除测试文件
		files: [
			'public/lib/angular/angular.js',
			'public/lib/angular-resource/angular-resource.js',
			'public/lib/angular-route/angular-route.js',
			'public/lib/angular-mocks/angular-mocks.js',
			'public/application.js',
			'public/*[!lib]*/*.js',
			'public/*[!lib]*/*[!tests]*/*.js',
			'public/*[!lib]*/*tests/unit/*.js',
		],
		// 设置Karma生成测试报告的方式
		reporters: ['progress'],
		// 执行测试的浏览器列表
		browsers: ['PhantomJS'],
		// 测试超时时间
		captureTimeout: 60000,
		// 测试完毕退出Karma
		singleRun: true
	});
}
```

> [!note] 配置项逐条解析
> | 配置项 | 值 | 含义 |
> |---|---|---|
> | `frameworks` | `['jasmine']` | 告诉 Karma 使用 **Jasmine** 测试框架 |
> | `files` | 8 条 | 测试需要包含的**文件列表**，可使用 **shell 通配符**来匹配文件；包含 JavaScript 库文件和模块文件，**但排除测试文件** |
> | `reporters` | `['progress']` | 设置 Karma **生成测试报告的方式** |
> | `browsers` | `['PhantomJS']` | 执行测试的**浏览器列表** |
> | `captureTimeout` | `60000` | **测试超时时间**（60 秒） |
> | `singleRun` | `true` | **测试完毕退出 Karma**（CI 场景必须设为 `true`） |

> [!warning] 原文笔误
> 注释里写作 `Jasmie`（应为 `Jasmine`），与 10.3.1 的 `Jasmin` 又不同——**原书对 Jasmine 的拼写前后三处不一致**（`Jasmin` / `Jasmie`）。另 `files` 数组最后一项后也有尾随逗号。

> [!info] `files` 通配符的含义（语料外补充）
> | 模式 | 匹配 |
> |---|---|
> | `public/lib/angular/angular.js` 等 4 条 | 第三方库（Bower 装到 `public/lib`） |
> | `public/application.js` | 主应用模块 |
> | `public/*[!lib]*/*.js` | 各业务模块根目录下的 js（**不含 lib**） |
> | `public/*[!lib]*/*[!tests]*/*.js` | 各业务模块子目录下的 js（**不含 lib 与 tests**） |
> | `public/*[!lib]*/*tests/unit/*.js` | 各业务模块的**单元测试文件** |
>
> 加载顺序由上到下——**库 → 主模块 → 业务代码 → 测试代码**。

###### 模拟AngularJS组件

> [!abstract] 为什么要 mock
> ① 在进行 AngularJS 应用测试时，**建议后端与前端分开**，以便快速执行单元测试。这样做：
> - 一是为了**保证测试的独立性**
> - 二是让测试**以同步的方式执行**
>
> 这意味着需要**控制依赖的注入**，利用**假的组件模拟真实的组件操作**。

> [!note] 为什么必须注入假的 `$httpBackend`
> 比如，大多数时候使用 **`$http` 服务或 `$resource` 服务**与后端进行通信；此外，`$http` 服务还使用 **`$httpBackend` 服务**向后端服务器发起请求。
>
> 这意味着还需要注入一个**模拟的 `$httpBackend` 服务**，来发起**并不会直接到达服务器的假设 HTTP 请求**。可使用 **ngMock** 模拟这些组件。

> [!note] ngMock 提供的能力
> ② ngMock 模块提供多个重要的模拟方法和模拟服务：
> - **`angular.mock.module()`** 方法——用于创建**模拟模块实例**
> - **`angular.mock.inject()`** 方法——用于**注入模拟的依赖**
>
> 为了便于使用，**这些方法也绑定到了 `window` 这个对象上**——所以测试代码里可以直接写 `module('mean')` 和 `inject(function(...) {...})`（**不加 `angular.mock.` 前缀**）。
>
> ③ ngMock 还提供一些模拟服务，比如**模拟异常服务、超时服务**等。

> [!abstract] `$httpBackend` 的两个核心方法（重点）
> | 方法 | 是否断言 | 说明 |
> |---|---|---|
> | **`$httpBackend.expect('GET', '/user').respond({userId: 'userX'})`** | **有断言** | 可以对发起的 HTTP 请求进行**断言**：如果请求**不是由测试发起**或**请求的顺序有误**，则**返回失败**。**该方法限于单元测试使用** |
> | **`$httpBackend.when('GET', '/user').respond({userId: 'userX'})`** | **无断言** | 该方法针对请求**模拟一个后端返回，不做任何断言判断** |

> [!warning] 原文笔误
> ④ 中原书写作 `$http.backEnd.expect()`（`$http.backEnd`，多了个点、大小写不对），正确为 **`$httpBackend.expect()`**。后面的示例代码用的是正确的 `$httpBackend.expect(...)`。

> [!tip] `expect` vs `when` 怎么选
> - 想**验证「前端确实发了这个请求」** → 用 `expect`（会检查请求是否发生、顺序是否正确，未发生则测试失败）
> - 只想**让请求有个假响应、不关心是否发出** → 用 `when`
>
> 另还有简写形式：`$httpBackend.expectGET(url)`、`expectPOST(url)` 等（10.3.2 第 7 点用的是 `expectGET`）。

**⑥ 安装 ngMock**：修改 `bower.json`

```json
...
"angular-mocks": "~1.2"
...
```

```bash
bower update
```

###### 编写AngularJS单元测试（五类）

> [!abstract] 五类可测组件
> | 组件 | 测试手法 | 关键服务 |
> |---|---|---|
> | ① 模块 | 检查模块是否已定义 | —— |
> | ② 控制器 | `inject()` + `$controller` 创建实例 | `$controller` / `$rootScope` |
> | ③ 服务 | 直接注入 | —— |
> | ④ 路由 | 注入 `$route`，测路径集合 | `$route` |
> | ⑤ 指令 | 提供 HTML 模板 + `$compile` | `$compile` / `$rootScope` |

**① 模块测试**

> [!note] 模块测试非常简单，只需要**检查模块的定义是否正确，它在测试环境是否存在**即可。

```javascript
describe('Testing MEAN Main module', function() {
	var mainModule;
	beforeEach(function() {
		mainModule = angualr.module('mean');
	});
	
	it('Should be registered', function() {
		// 是否定义
		expect(mainModule).toBeDefined();
	});
});
```

> [!warning] 原文笔误
> `angualr.module('mean')` —— 应为 `angular.module('mean')`（`angualr` 字母颠倒）。

> [!info] 关键点
> `angular.module('mean')` **不带第二个参数**即为「获取已注册模块」（若带数组则是「新建模块」）。测试里就是取一次，再用 `toBeDefined()` 断言它存在——**这一步同时也验证了 `files` 里 `public/application.js` 确实被加载了**。

**② 控制器测试**

> [!note] 需要借助 ngMock 的 `inject()` 方法创建一个控制器实例：

```javascript
describe('Testing Articles Controller', function() {
	var _scope, ArticlesController;
	
	beforeEach(function() {
		// 注册主模块
		module('mean');
		// 注入Angular的$controller服务和$rootScope服务，$rootScope服务创建了一个新的scope对象，并用$controller服务创建了一个新的ArticlesController实例
		// 新的控制器会用到模拟的_scope对象，因此可以用它来检验控制器的各个属性是否存在，这里主要检查控制器的增删改查是否存在
		inject(function($rootScope, $controller) {
			_scope = $rootScope.$new();
			ArticlesController = $controller('ArticlesController', {
				$scope: _scope
			});
		});		
	});
	
	it('Should be registered', function() {
		expect(ArticlesController).toBeDefined();
	});
	
	it('Should include CRUD methods', function() {
		expect(_scope.find).toBeDefined();
		expect(_scope.findOne).toBeDefined();
		expect(_scope.create).toBeDefined();
		expect(_scope.delete).toBeDefined();
		expect(_scope.update).toBeDefined();
	});
});
```

> [!info] 三步流程
> | 步骤 | 代码 | 作用 |
> |---|---|---|
> | 1 | `module('mean')` | **注册主模块**（`angular.mock.module` 的 `window` 简写） |
> | 2 | `_scope = $rootScope.$new()` | `$rootScope` 服务**创建了一个新的 scope 对象** |
> | 3 | `$controller('ArticlesController', {$scope: _scope})` | 用 `$controller` 服务**创建一个新的控制器实例**，并**把假的 `_scope` 注入进去** |

> [!tip] 为什么能检验 CRUD 方法
> 新的控制器会用到**模拟的 `_scope` 对象**，控制器里的 `$scope.create = function(){}` 等赋值**实际写在 `_scope` 上**。因此可以用 `_scope.find` / `_scope.create` 等**直接检验控制器的各个属性是否存在**——这里主要检查**增删改查**是否齐全（正好对应 8.4.2 定义的五个方法）。

**③ 服务测试**

> [!note] 只需要把它**直接注入**测试即可：

```javascript
describe('Testing Articles Service', function() {
	var _Articles;
	
	beforeEach(function() {
		module('mean');
		inject(function(Articles){
			_Articles = Articles;
		});
	});
	
	// 验证服务是否存在
	it('Should be registerd', function() {
		expect(_Articles).toBeDefined();
	});
	
	// 验证服务是否包含$resource的一系列方法
	it('Should include $resource methods', function() {
		expect(_scope.get).toBeDefined();
		expect(_scope.query).toBeDefined();
		expect(_scope.remove).toBeDefined();
		expect(_scope.update).toBeDefined();		
	});
})
```

> [!warning] 原文笔误（本段较严重）
> 1. `it('Should be registerd', ...)` —— `registerd` 应为 `registered`。
> 2. 第二个 `it` 里断言的是 **`_scope.get` / `_scope.query` / `_scope.remove` / `_scope.update`** —— 但 `_scope` 在本 `describe` 中**根本没定义**（本块只定义了 `_Articles`）。应为 **`_Articles.get` / `_Articles.query` / ...**。
> 3. `describe` 结尾写作 `})` 缺少分号（其余块是 `});`，此处不一致）。
>
> 均按原文保留。

> [!tip] 正确的对象应该是 `_Articles`
> 8.4.1 里 `Articles` 服务返回的是 `$resource(...)` 对象，自带 `get` / `query` / `save` / `remove` / `delete` 五个默认方法，外加自定义的 `update`。所以断言应写：
> ```javascript
> expect(_Articles.get).toBeDefined();
> expect(_Articles.query).toBeDefined();
> expect(_Articles.remove).toBeDefined();
> expect(_Articles.update).toBeDefined();
> ```

**④ 路由测试**

> [!note] 只需要**注入路由服务，再测试路径集合**：

```javascript
describe('Testing Articles Routing', function() {
	beforeEach(function() {
		module('mean');		
	});
	
	// 只测试一个路由的templateUrl属性
	it('Should map a "list" route', function() {
		inject(function($route){
			expect($route.routes['/articles'].templateUrl).toEqual('articles/views/list-aritcles.view.html');
		});
	});	
});
```

> [!warning] 原文笔误
> 期望值写作 `'articles/views/list-aritcles.view.html'` —— `aritcles` 应为 `articles`。且与 8.4.4 路由配置里的 `list-articles.client.view.html`、8.4.3 实际创建的 `list-article.client.view.html` **三者都不一致**（本章文件名混乱的延续）。

> [!info] 为什么用 `toEqual` 而非 `toBe`
> `templateUrl` 是**字符串**，字符串用 `===` 比较值即可，`toBe` 也能过。但此处用 **`toEqual`**（深比较）是 Jasmine 的习惯写法——**比较对象/数组内容时必须用 `toEqual`**（`toBe` 只比引用）。

**⑤ 指令测试**

> [!note] 测试指令时，**一般需要提供一个 HTML 模板，并用到 Angular 的 `$compile` 服务**：

```javascript
describe('Testing The ngBind Directive', function() {
	beforeEach(module('mean'));
	
	it('Should  bind  a value to an HTML element', function() {
		inject(function($rootScope, $compile) {
			// 创建一个新的scope对象
			var _scope = $rootScope.$new();
			// 通过$compile服务借助scope对象编译HTML模板
			element = $compile('<div data-ng-bind="testValue"></div>')(_scope);
			// 设置scope的testValue属性
			_scope.testValue = 'Hello World';
			// $digest()方法将模型值绑定到指令中
			_scope.$digest();
			// 验证模型的设置是否被正确填充到HTML中
			expect(element.html()).toEqual(_scope.testValue);
		});
	});
});
```

> [!warning] 原文笔误
> `it('Should  bind  a value...')` 中 `bind` 两侧各有两个空格。另 `element` 变量**未用 `var` 声明**（隐式全局）。

> [!abstract] 指令测试五步法（本章最值得背的流程）
> | 步骤 | 代码 | 作用 |
> |---|---|---|
> | 1 | `var _scope = $rootScope.$new();` | 创建一个新的 **scope 对象** |
> | 2 | `element = $compile('<div data-ng-bind="testValue"></div>')(_scope);` | 通过 **`$compile` 服务**借助 scope 对象**编译 HTML 模板** |
> | 3 | `_scope.testValue = 'Hello World';` | **设置 scope 的属性** |
> | 4 | `_scope.$digest();` | **`$digest()` 方法将模型值绑定到指令中**（触发脏检查） |
> | 5 | `expect(element.html()).toEqual(_scope.testValue);` | **验证模型的设置是否被正确填充到 HTML 中** |

> [!tip] 为什么必须 `$digest()`
> AngularJS 的双向绑定靠**脏检查循环**。测试环境里没有自动 digest，必须**手工调用 `$scope.$digest()`**，指令才会把 `testValue` 渲染到 DOM。这是指令测试最容易漏的一步。

###### 编写（Articles 控制器的）单元测试

> [!note] 背景
> 控制器 `ArticlesController` 的方法都是利用 **`$http` 服务**与后端服务通信的，因此需要**适当用到 `$httpBackend` 模拟服务**。
>
> 进入 `public/articles`，创建 `tests` 文件夹，在其中再创建一个 **`unit`** 的目录放置单元测试代码。在 `public/articles/tests/unit` 中创建 `articles.client.controller.unit.tests.js`：

```javascript
describe('Testing Articles Controller', function() {
	var _scope, ArticlesController;
	
	beforeEach(function() {
		module('mean');
		
		// 该匹配器会用angular.equal()方法对普通都系和$resouec()封装的对象进行比较
		//添加该匹配器的原因是，$resource会在对象中增加一些属性，因此普通的对比是检查不了的
		jasmin.addMatchers({
			toEqualData: function(util, customEqualityTesters) {
				return {
					compare: function(actual, expected) {
						return {
							pass: angular.equals(actual, expected);
						}
					}
				}
			}
		});
		
		// 创建新的控制器和scope对象
		inject(function($rootScope, $controller) {
			_scope = $rootScope.$new();
			ArticlesController = $controller('ArticlesController', {
				$scope: _scope
			});
		});
	});
	
	it('Should have a find method that uses $resource to retrive a list of articles',  inject(function(Articles) {
			inject(function($httpBackend) {
				 var sampleArticle = new Articles({
					 title: "An article" ,
					 content: "MEAN rocks!"
				 });
				 var sampleArticles = [sampleArticle];
				 
				 // 只要测试发起的HTTP请求满足断言，就返回给定响应
				 $httpBackend.expectGET('api/articles').respond(sampleArticles);
				 _scope.find();
				 // 在调用了该方法后，便会模仿出来一个来自服务器的响应
				 $httpBackend.flush();
				 // 最后使用模型的值检验结束测试
				 expect(_scope.articles).toEqualData(sampleArticles);
			});
	}));
	
	it('Should have a findOne method that uses $resource to retrive a single of articles',  inject(function(Articles) {
			inject(function($httpBackend) {
				 var sampleArticle = new Articles({
					 title: "An article" ,
					 content: "MEAN rocks!"
				 });
				 // 增加一个路由参数
				 $routeParams.articleId = "abcdef12345678012345678";
				 
				$httpBackend.expectGET(/api\/articles\/([0-9a-fA-F]{24})$/).respond(sampleArticle);
				 _scope.findOne();
				 $httpBackend.flush();
				 
				 expect(_scope.articles).toEqualData(sampleArticle);
			});
	}));
});
```

> [!warning] 原文笔误（本段密集，请留意）
> 1. `jasmin.addMatchers({...})` —— 应为 **`jasmine.addMatchers`**（原书又写成 `jasmin`）。
> 2. `pass: angular.equals(actual, expected);` —— 对象字面量里**用了分号而非逗号**，应为 `pass: angular.equals(actual, expected)`。
> 3. 注释「对普通**都系**和 `$resouec()` 封装的对象」——「都系」应为「对象」，`$resouec` 应为 `$resource`。
> 4. 第二个 `it` 里 **`$routeParams` 未注入**（`inject(function($httpBackend){...})` 里没声明），直接使用会报未定义。
> 5. 第二个 `it` 断言的是 **`_scope.articles`**，但 `findOne()` 赋值的是 **`$scope.article`**（单数）——应为 `expect(_scope.article).toEqualData(sampleArticle)`。
> 6. `retrive` 应为 `retrieve`。
>
> 均按原文保留。

> [!abstract] 自定义匹配器 `toEqualData`（重点）
> 为什么要自己写一个匹配器？
>
> **该匹配器会用 `angular.equal()` 方法对普通对象和 `$resource()` 封装的对象进行比较。添加该匹配器的原因是，`$resource` 会在对象中增加一些属性，因此普通的对比是检查不了的。**
>
> | 匹配器 | 比较方式 | 问题 |
> |---|---|---|
> | `toEqual` | 深比较 | `$resource` 会给对象加上 `$promise` / `$resolved` / `$get` 等方法属性，**两边不完全相等** |
> | **`toEqualData`**（自定义） | `angular.equals(actual, expected)` | `angular.equals` **忽略以 `$` 开头的属性与函数**，只比「数据」，正好适用 |
>
> 注册：`jasmine.addMatchers({ toEqualData: function(util, customEqualityTesters) { return { compare: function(actual, expected) { return { pass: angular.equals(actual, expected) }; } }; } })`

> [!abstract] `$httpBackend` 三步测试法（本章核心模板）
> | 步骤 | 代码 | 作用 |
> |---|---|---|
> | 1. 设期望 | `$httpBackend.expectGET('api/articles').respond(sampleArticles);` | 只要测试发起的 HTTP 请求**满足断言**，就返回给定响应 |
> | 2. 调方法 | `_scope.find();` | 触发控制器方法（内部走 `$resource` → `$http` → `$httpBackend`） |
> | 3. 冲刷 + 断言 | `$httpBackend.flush();` 然后 `expect(_scope.articles).toEqualData(sampleArticles);` | 调用 `flush()` **便会模仿出来一个来自服务器的响应**；最后**使用模型的值检验结束测试** |

> [!tip] `flush()` 是关键
> `$http` 请求是**异步**的。调用 **`$httpBackend.flush()`** 会**同步地冲刷掉挂起的请求**并把预设响应回填，这样后面的 `expect` 才能读到数据。**不调 `flush()`，`$scope.articles` 永远是空的**。

> [!info] 第二个测试的正则匹配
> ```javascript
> $httpBackend.expectGET(/api\/articles\/([0-9a-fA-F]{24})$/).respond(sampleArticle);
> ```
> 用**正则**匹配 URL：`([0-9a-fA-F]{24})` 正好是 **MongoDB ObjectId 的 24 位十六进制**。这样不必硬编码具体 id。

> [!warning] 第二个测试的 URL 与路由参数
> 期望的 URL 是 `/api/articles/{24位id}`，但代码里给 `$routeParams.articleId` 赋的值是 `"abcdef12345678012345678"`——数一下是 **23 位**，与 `{24}` 的正则**不匹配**。这是原文的又一个细节错误。

###### 执行AngularJS单元测试

> [!note] 运行
> 使用 **Karma 命令行工具**进入应用的根目录，然后执行如下测试：
>
> ```bash
> $NODE_ENV= test karma start
> ```
>
> 如果是 Windows：
> ```bash
> set NODE_EVN=test
> ```
> ```bash
> karma start
> ```

> [!warning] 原文笔误
> 1. `$NODE_ENV= test karma start` —— `$` 与 `NODE_ENV` 之间、`=` 与 `test` 之间有空格，正确为 `NODE_ENV=test karma start`。
> 2. **`set NODE_EVN=test`** —— `NODE_EVN` 应为 **`NODE_ENV`**（`V` 与 `N` 颠倒）。这是本章最关键的一处笔误，**照抄会导致环境变量根本没设置，从而连到开发库**。

##### 10.3.3 AngularJS E2E测试

> [!note] 什么是 E2E 测试
> 需要**某一个界面多个组件组合在一起**来测试，称为 **E2E 测试**（End-to-End，端到端测试）。

> [!tip] 单元测试 vs E2E 测试（语料外补充）
> | 对比项 | 单元测试（10.3.2） | E2E 测试（10.3.3） |
> |---|---|---|
> | 测试对象 | 单个控制器 / 服务 / 指令 | **多个组件组合成的整个界面** |
> | 后端 | **mock**（`$httpBackend`） | **真实**（需先 `node server` 启动应用） |
> | 浏览器 | PhantomJS（无头） | 真实浏览器（经 WebDriver） |
> | 工具 | Karma | Protractor |

###### 10.3.3.1 Protractor

> [!note] 定义与安装
> 1. 它是一个 **Node.js 工具**，支持对 **web 浏览器行为进行可编程控制**。**默认使用 Jasmine**。
> 2. 安装：
> ```bash
> npm install -g protractor
> ```
> Protractor 需要运行一个 **WebDriver 服务器**，因此这里需要**运行一个 Selenium 服务器**或者**安装一个独立的 WebDriver 服务器**。通过下面命令安装一个独立的 WebDriver 服务器：
> ```bash
> webdriver-manager update
> ```
> 这便可以安装一个 **Selenium 独立服务器**。

> [!info] 安装链条
> `npm install -g protractor` → 得到 `protractor` 与 **`webdriver-manager`** 两个命令 → `webdriver-manager update` 下载 Selenium Standalone Server 与各浏览器 driver → 测试时 WebDriver 驱动真实浏览器。

###### 配置Protractor

> [!note] 配置文件查找规则
> 在应用根目录创建 Protractor 的配置文件，在执行的时候，Protractor **自动在根目录查找名为 `protractor.conf.js` 的配置文件**。当然，该配置文件名可以使用命令行参数定义。

```javascript
exports.config= {
	specs: ['public/*[!lib]*/tests/e2e/*.js']
}
```

> [!info] 配置项
> | 字段 | 值 | 含义 |
> |---|---|---|
> | `specs` | `['public/*[!lib]*/tests/e2e/*.js']` | **告诉 Protractor 测试文件的位置**（各业务模块下 `tests/e2e/` 目录里的 js，**排除 `lib`**） |

> [!tip] 与 Karma 的 `files` 对比
> Karma 配置的是**源码 + 单测**；Protractor 只配置 **`specs`（E2E 测试脚本）**——因为 E2E 测试是**从外部驱动真实应用**，不需要把源码注入测试进程。

###### 编写E2E测试

> [!note] 位置
> 在 `public/article/tests` 下创建 `e2e` 文件夹，在其中创建 `articles.client.e2e.tests.js`：

```javascript
describe('Articles E2E Tests: ', function() {
	describe('New Article Page', function() {
		it('Should not be able to create a new article', function() {
				browser.get('http://localhost:3000/#!/articles/create');
				element(by.css('input[type=submit]')).click();
				element(by.binding('error')).getText().then(function(errorText) {
					expect(errorText).toBe('User is not logged in');
				});
		});
	})
});
```

> [!warning] 原文小问题
> 1. 目录写作 `public/article/tests`（**单数 `article`**），与单测的 `public/articles/tests`（复数）不一致。
> 2. `describe` 嵌套的结尾是 `})` 缺分号，风格与前面不一致。

> [!abstract] Protractor 四个全局对象（重点）
> | 对象 | 作用 |
> |---|---|
> | **`browser`** | 是对 **WebDriver 的封装**，通过它可以**与浏览器通信**（如 `browser.get(url)` 打开页面） |
> | **`element`** | **辅助功能**，用于**操作 HTML 元素**（`.click()` / `.getText()`） |
> | **`by`** | **元素定位函数**，借助它通过 **CSS 选择器、ID 等查找元素**（`by.css(...)` / `by.binding(...)`） |
> | **`protractor`** | 对 **WebDriver 的命名空间封装**，包括一系列静态类 |

> [!note] 本例三步解读
> | 步骤 | 代码 | 含义 |
> |---|---|---|
> | 1 | `browser.get('http://localhost:3000/#!/articles/create')` | 打开新建文章页（`#!/` 是 Hashbang 路由，见 7.x） |
> | 2 | `element(by.css('input[type=submit]')).click()` | 用 **CSS 选择器**找到提交按钮并点击（此时未登录） |
> | 3 | `element(by.binding('error')).getText().then(...)` | 用 **`by.binding('error')`** 定位绑定了 `error` 的元素，取文本后断言 |

> [!tip] 断言值从哪来
> `expect(errorText).toBe('User is not logged in')`
> —— 正是 **8.2.2 `requiresLogin` 中间件**里 `res.status(400).send({message: 'User is not logged in'})` 的那条消息（原文笔误写作 `'User is nog logged in'`，此处 E2E 断言里写的是**正确的 `not`**）。
>
> 前端 `create()` 的失败回调 `function(errorResponse) { $scope.error = errorResponse.data.message; }` 把它挂到 `$scope.error`，视图里 `data-ng-bind="error"` 渲染出来，**E2E 测试再用 `by.binding('error')` 读回**——**这是前后端错误信息贯通的完整闭环，也是本章最值得记住的一条链路**。

###### 执行E2E测试

> [!note] 步骤（需要两个终端窗口）
> ```bash
> set NODE_ENV=test
> node server
> ```
> 打开一个**新窗口**，进入应用根目录，启动 Protractor 测试执行过程管理工具：
> ```bash
> protractor
> ```
> 便自动测试打印报告。

> [!warning] 关键：E2E 必须先起服务
> 单元测试用 `$httpBackend` mock，**不需要真实后端**；而 E2E 测试要访问 `http://localhost:3000`，**必须先 `node server` 把应用跑起来**，且要用 `NODE_ENV=test` 连到测试库。

> [!question] 自测
> 1. Jasmine 与 Mocha 的异同？Jasmine 自带断言吗？`toBe` 用什么比较？
> 2. Karma 的作用？配置文件名？`frameworks` / `files` / `browsers` / `singleRun` 各是什么？
> 3. ngMock 的 `module()` 与 `inject()` 分别做什么？为什么绑到 `window`？
> 4. `$httpBackend.expect()` 与 `when()` 的区别？`expectGET` 是什么？`flush()` 的作用？
> 5. 五类 AngularJS 单元测试（模块/控制器/服务/路由/指令）各自怎么测？
> 6. 控制器测试里为什么要用 `$rootScope.$new()` + `$controller`？
> 7. 自定义匹配器 `toEqualData` 为什么必要？用什么函数比较？
> 8. 指令测试五步法？为什么必须 `$digest()`？
> 9. Protractor 的 `browser` / `element` / `by` / `protractor` 分别是什么？
> 10. E2E 测试为什么必须先 `node server`？与单元测试 mock 后端有何本质不同？

---

### 第11章 MEAN应用的调试与自动化

> [!tip] 本章定位
> 本章讲**构建自动化**：用 **Grunt** 把前面散落的命令（`NODE_ENV` 设置、`node server`、Mocha / Karma / Protractor 测试、文件监视与代码检查）**串成一个/一组命令**。

> [!warning] 语料缺失（重要）
> 源文件在本章 **11.2 节处截断**——`11.2 ` 之后**没有任何内容**。按原书目录，11.2 应为 **Gulp** 相关（与 11.1 的 Grunt 形成对比），但**本语料中完全没有该节内容**。
>
> 因此本章**只有 11.1 Grunt 一节**及其六个子节（11.1.1 安装、11.1.2 Grunt配置）。**不臆造 11.2 的内容**，在此如实标注。

> [!abstract] 本章主线
> `grunt` 一个命令 → 设环境变量 → 启 Nodemon 跑应用 → 并行监视文件 → 文件改动触发 lint / 重启；
> `grunt test` 一个命令 → 设环境变量 → 跑 Mocha + Karma + Protractor 三种测试。

#### 11.1 构建工具Grunt

> [!note] 核心考点：Grunt 是什么
> **Grunt 是一个 Node.js 命令行工具**，它借助**第三方定义的任务**以及**用户自定义的任务**完成项目的构建。
>
> - 可以**编写自己的自动化任务**
> - 也可以**利用 Grunt 生态系统中的任务**

> [!info] Grunt 的工作模型
> | 概念 | 含义 |
> |---|---|
> | **任务（task）** | 一个可执行的单元（如 `env`、`nodemon`、`mochaTest`） |
> | **第三方任务** | 由 npm 上的 grunt 插件提供（如 `grunt-env`、`grunt-nodemon`） |
> | **自定义任务** | 用 `grunt.registerTask()` 组合多个已有任务（如 `default`、`test`） |
> | **配置文件** | `Gruntfile.js`（根目录，固定名） |

> [!question] 自测
> Grunt 本身提供任务吗？第三方任务怎么来？自定义任务用什么方法组合？

##### 11.1.1 安装

> [!note] 第一步：全局安装命令行工具
> ```bash
> npm install -g grunt-cli
> ```

> [!info] `grunt-cli` vs `grunt`
> `grunt-cli` 是**全局**安装的命令行壳子（提供 `grunt` 命令）；`grunt` 本身是**项目级**依赖，装在 `devDependencies`。**两者都要装**。

> [!note] 第二步：安装第三方任务模块
> 还需要安装其他几个 Grunt 模块，**第三方任务也是通过 npm 安装**。
>
> 比如，用来**设置系统环境变量**的第三方任务 **`grunt-env`**，然后 Grunt 作为任务使用。
>
> 下面将 **Grunt 和 grunt-env 安装到项目文件夹**中，修改 `package.json`：

```json
"devDependencies": {
	...
	"grunt": "~0.4.5",
	"grunt-env": "~0.4.1"
}	
```

```bash
npm install
```

> [!warning] 原文笔误
> 正文写作「将 Grunt 和 **grunt-evn** 安装到项目文件夹中」——`grunt-evn` 应为 **`grunt-env`**（`v` 与 `n` 颠倒）。下面的 `package.json` 代码块里是正确的 `grunt-env`。

##### 11.1.2 Grunt配置

> [!note] 配置文件查找规则
> 在**根目录**创建一个配置文件，Grunt 执行时**自动在根目录中对名为 `Gruntfile.js` 的配置文件进行搜索**。可以通过命令行参数指定配置文件名。
>
> 在根目录中创建 `Gruntfile.js` 的新文件：

```javascript
module.exports = function(grunt) {
	grunt.initConfig ({
		env: {
			dev: {
				NODE_ENV: 'development'
			},
			test: {
				NODE_ENV: 'test'
			}
		}
	});
	
	grunt.loadNpmTasks('grunt-env');
	grunt.registerTask('default', ['env:dev']);
}
```

> [!abstract] Gruntfile 三段式结构（核心）
> | 段落 | 方法 | 作用 |
> |---|---|---|
> | ① **配置** | `grunt.initConfig({...})` | 用来**配置第三方的任务** |
> | ② **加载** | `grunt.loadNpmTasks('模块名')` | **每当要添加一个第三方任务时，都必须用这个方法将其加载到项目中** |
> | ③ **注册** | `grunt.registerTask(任务名, [子任务集])` | 创建一个**自定义任务**：第一个参数是**任务名**，第二个参数是**需要执行的其他的 grunt 任务集** |

> [!note] 原文对本例的解读
> Grunt 配置文件就是**注入 `grunt` 对象的单个模块函数**。在定义了模块函数后，使用了 **`grunt.initConfig()`** 方法来配置第三方的任务。
>
> 其中 **`grunt-env` 任务的配置，主要用它设置两个环境变量**：
> - `env.dev` → `NODE_ENV: 'development'`
> - `env.test` → `NODE_ENV: 'test'`
>
> 接着用 **`grunt.loadNpmTasks()`** 方法加载了 `grunt-env` 模块。**注意，每当要添加一个第三方任务时，都必须用这个方法将其加载到项目中。**
>
> 最后，用 **`grunt.registerTask`** 创建了一个名为 **`default`** 的 grunt 任务。第一个参数是任务名，第二个参数是需要执行的其他的 grunt 任务集。**通常需要自动执行多个任务时，一般用这个方法将不同的任务组合在一起。**
>
> 上述例子 `default` 任务（组）只用一个 `grunt-env` 任务对**环境变量进行了设置**。

> [!tip] 为什么叫 `default`
> `default` 是 Grunt 的**保留任务名**——在根目录直接执行 `grunt`（不带参数）时，运行的正是 `default` 任务。

> [!info] `env:dev` 的冒号语法
> `env:dev` 表示「`env` 任务下的 `dev` 子目标（target）」。对应配置里的 `env: { dev: {...}, test: {...} }`。
> 同理后面会出现 `env:test`、`nodemon:dev`、`karma:unit`、`protractor:e2e`。

> [!note] 运行
> 进入根目录执行 `grunt`，这样可以使用 **`grunt-env` 来设置开发环境的 `NODE_ENV` 环境变量**。

```bash
grunt
```

###### 使用Grunt运行应用

> [!abstract] 问题与方案
> ① 在开发过程，通过命令行运行应用十分麻烦。
>
> 一个名为 **Nodemon** 的工具来解决该问题：它是 Node.js 的一个命令行工具，**对 `node` 基本命令封装**，还可以用于**监视文件的变化**。**当有文件发生修改时，Nodemon 便可以用最新的代码重启应用。**
>
> Nodemon **可以直接使用，也可以作为一个 Grunt 任务来使用**。为此，需要安装第三方的任务 **`grunt-nodemon`**，并在配置文件中配置，然后就可使用。修改 `package.json`：

```json
"devDependencies": {
	...
	"grunt-nodemon": "~0.3.0"
}	
```

> [!warning] 原文笔误
> 正文写作「执行 `npm isntall`」——应为 `npm install`（`isntall` 字母颠倒）。

② 安装完毕后修改 `Gruntfile.js` 文件：

```javascript
module.exports = function(grunt) {
	grunt.initConfig ({
		env: {
			dev: {
				NODE_ENV: 'development'
			},
			test: {
				NODE_ENV: 'test'
			}
		},
		nodemon: {
			dev: {
				script: 'server.js',
				options: {
					ext: 'js, html',
					watch: ['server.js', 'config/**/*.js', 'app/**/*.js']
				}
			}
		}
	});
	
	grunt.loadNpmTasks('grunt-env');
	grunt.loadNpmTasks('grunt-nodemon');
	grunt.registerTask('default', ['env:dev', 'nodemon']);
}
```

> [!note] `nodemon` 配置解析
> 增加新的配置对象 `nodemon`，设置**开发环境**的配置：
>
> | 配置 | 值 | 含义 |
> |---|---|---|
> | `script` | `'server.js'` | **定义应用主文件** |
> | `options.ext` | `'js, html'` | 监视的**文件扩展名**（注意原文写作 `'js, html'`，逗号后有空格） |
> | `options.watch` | `['server.js', 'config/**/*.js', 'app/**/*.js']` | **告诉 nodemon 监视 `config` 目录中所有 js 文件和 html 文件**（以及 `server.js`、`app` 目录下所有 js） |
>
> 最后**加载了 `grunt-nodemon` 模块并将其作为子任务加入 `default` 任务中**。

> [!warning] 原文表述与配置略有出入（语料外补充）
> 原文说 `options` 「告诉 nodemon 监视 config 目录中所有 js 文件和 html 文件」，但 `watch` 数组里明确列的是 `server.js`、`config/**/*.js`、`app/**/*.js`——**并没有 html 路径**，html 主要由 `ext: 'js, html'` 覆盖。此处以配置代码为准。

> [!info] `**` 通配符
> `config/**/*.js` 中的 `**` 表示**任意层级的子目录**；`*.js` 只匹配当前层。所以 `app/**/*.js` 能覆盖 `app/models/`、`app/controllers/`、`app/routes/` 下所有 js。

③ 在根目录下执行：

```bash
grunt
```

> [!note] 效果
> 便可以启动 **`grunt-env`** 和 **`grunt-nodemon`** 任务，并启动应用。
>
> 即：`grunt` → `env:dev`（设 `NODE_ENV=development`）→ `nodemon`（启动并监视 `server.js`）。**从此改完代码不用手工重启。**

###### 使用Grunt测试应用

> [!abstract] 一套命令跑三种测试
> ① 使用 Grunt，它可以运行 **Karma、Mocha 和 Protractor** 三种测试工具。只需要安装 **`grunt-karma`、`grunt-mocha-test` 和 `grunt-protractor-runner`** 三个模块并对其进行配置即可。修改 `package.json`：

```json
"devDependencies": {
	...
		"grunt-mocha-test": "~0.11.0",
		"grunt-karma": "~0.9.0",
		"grunt-protractor-runner": "~1.1.4"
}	
```

执行 `npm install`。接着**还需要安装 Protractor 的 WebDriver 服务器**，执行如下命令：

```bash
node_modules/grunt-protractor-runner/node_modules/protractor/bin/webdriver-manager update
```

> [!tip] 为什么路径这么长
> `grunt-protractor-runner` 把自己的 `protractor` 装在**嵌套的 `node_modules`** 里，所以 `webdriver-manager` 不在顶层 `node_modules/.bin`。必须按这条完整相对路径调用。（现代 npm 会扁平化依赖，通常可直接用 `npx webdriver-manager update`。）

② 安装完成后，配置 Grunt 任务，修改 `Gruntfile.js`：

```javascript
...
		mochaTest: {
			src: 'app/tests/**/*.js',
			options: {
				reporter: 'spec'
			}
		},
		karma: {
			unit: {
				configFile: 'karma.conf.js'
			}
		},
		protractor: {
			e2e: {
				options: {
					configFile: 'protractor.conf.js'
				}
			}
		}
	});
	
	grunt.loadNpmTasks('grunt-env');
	grunt.loadNpmTasks('grunt-nodemon');
	grunt.loadNpmTasks('grunt-mocha-test');
	grunt.loadNpmTasks('grunt-karma');
	grunt.loadNpmTasks('grunt-protractor-runner');
	grunt.registerTask('default', ['env:dev', 'nodemon']);
	grunt.registerTask('test', ['env:dev', 'mochaTest', "karam", "protractor"]);	
}
```

> [!note] 三个测试任务的配置
> | 任务 | 配置项 | 含义 |
> |---|---|---|
> | `mochaTest` | `src: 'app/tests/**/*.js'` | **`src` 属性设置搜索待测试文件的位置** |
> | | `options.reporter: 'spec'` | **`options` 设置 Mocha 的 reporter** |
> | `karma` | `unit.configFile: 'karma.conf.js'` | **Karma 对象的 `unit` 属性中的 `configFile` 设置 Karma 的配置文件名** |
> | `protractor` | `e2e.options.configFile: 'protractor.conf.js'` | Protractor 的 `e2e` 目标指定配置文件 |

> [!warning] 原文笔误（本段最严重的一处）
> `grunt.registerTask('test', ['env:dev', 'mochaTest', "karam", "protractor"]);`
>
> **`"karam"` 应为 `"karma"`**（`a` 与 `m` 颠倒）。照原文执行会因找不到 `karam` 任务而报错。
>
> 另外：
> - 原文说「**最后加载三个任务**」，但代码块里 `loadNpmTasks` 出现了 **5 次**（`grunt-env`、`grunt-nodemon`、`grunt-mocha-test`、`grunt-karma`、`grunt-protractor-runner`）。
> - `test` 任务里写的是 `env:dev`（**开发**环境），而跑测试更合理的是 `env:test`（连到 `mean-book-test` 库，见 10.2.6）。**这是原文的逻辑不一致**——按 dev 跑会把测试数据写进开发库。
> - `protractor` 的 `configFile` 包在 `options` 里，而 `karma` 的 `configFile` 是**直接**放在 `unit` 下（不包 `options`）——**这是两个插件的真实 API 差异**，不是笔误。

> [!info] 原文对本例的解读
> 添加 `mochaTest` 对象，其中 **`src` 属性设置搜索待测试文件的位置**，`options` 设置 Mocha 的 reporter。**Karma 对象的 `unit` 属性中的 `configFile` 设置 Karma 的配置文件名。**
>
> 最后加载任务，并创建**包含三个测试子任务的 `"test"` 任务**。

③ 运行新创建的 `test` 任务，在根目录执行：

```bash
grunt test
```

> [!tip] `grunt` 与 `grunt test`
> | 命令 | 执行的任务 |
> |---|---|
> | `grunt` | `default` → `['env:dev', 'nodemon']`（或后面改成 `['env:dev', 'concurrent']`） |
> | `grunt test` | `test` → `['env:dev', 'mochaTest', 'karma', 'protractor']` |

###### 使用Grunt监视文件修改

> [!abstract] 问题与方案
> ① 对于当前 Grunt 的配置，当文件修改后，**Nodemon 会自动重启应用**。不过，如果**想在文件被修改之后，执行其他任务**，该如何设置？
>
> 可借助 **`grunt-contrib-watch`** 模块来完成，它可以用来**监视文件的修改**；而 **`grunt-concurrent`** 则可**同时运行多个任务**。通过 npm 可以安装这两个模块，修改 `package.json`：

```json
"devDependencies": {
		"grunt-contrib-watch": "~0.6.1",
		"grunt-concurrent": "~1.0.0"	
}
```

② 对 Grunt 配置：

```javascript
...
watch: {
	js: {
		files: ['server.js', 'config/**/*.js', 'app/**/*.js', 'public/js/*.js', 'public/modules/**/*.js'],
		tasks: ['jshint']
	},
	css: {
		files: 'public/modules/**/*.css',
		tasks: ['csslint']
	}
},
concurrent: {
	dev: {
		tasks: ['nodemon', 'watch'],
		options: {
			logConcurrentOutput: true
		}
	}
}
..
grunt.loadNpmTasks('grunt-contrib-watch');
grunt.loadNpmTasks('grunt-concurrent');
grunt.registerTask('default', ['env:dev', 'concurrent']);
..
```

> [!note] 配置解析
> **`watch` 任务用于监视 javascript 文件和 css 文件，当文件发生变化时自动执行 `jshint` 任务和 `csslint` 任务。**
>
> | 配置 | 监视对象 | 触发任务 |
> |---|---|---|
> | `watch.js` | `server.js`、`config/**/*.js`、`app/**/*.js`、`public/js/*.js`、`public/modules/**/*.js` | **`jshint`**（JS 语法/风格检查） |
> | `watch.css` | `public/modules/**/*.css` | **`csslint`**（CSS 检查） |
> | `concurrent.dev` | —— | **同时执行 `nodemon` 和 `watch` 任务**；`options.logConcurrentOutput: true` 表示**并发输出日志** |
>
> **后一个配置（concurrent）用于同时执行 nodemon 和 watch 任务。加载这两个模块，并且在 `default` 中新增子任务 `concurrent`。**

> [!warning] 原文笔误与遗漏
> 1. 正文把 `jshint` 写作 **`jsint`**（漏了 `h`）：「自动执行 **jsint** 任务和 csslint 任务」。
> 2. 配置里引用了 `jshint` 与 `csslint` 两个任务，但**本节没有安装对应的 `grunt-contrib-jshint` / `grunt-contrib-csslint` 模块，也没有 `loadNpmTasks`**——照此配置运行会报「task not found」。
> 3. `default` 任务由 `['env:dev', 'nodemon']` 改为 `['env:dev', 'concurrent']`——**`nodemon` 被挪进 `concurrent` 内部**，不再直接出现在 `default` 里。
>
> 均按原文保留。

③ 运行 `grunt`，当文件修改时，不仅会重启应用（还会执行 lint 检查）。

> [!warning] 原文语句不完整
> 本节最后一句原文为「运行 grunt，当文件修改时，**不仅会重启应用**」——句子**没有说完**（缺「还会执行代码检查」之类的后半句）。按原文保留并如实标注。

> [!question] 自测
> 1. Grunt 是什么？第三方任务从哪来？`grunt-cli` 与 `grunt` 的区别？
> 2. Gruntfile 的三段式结构：`initConfig` / `loadNpmTasks` / `registerTask` 各自作用？
> 3. 配置文件叫什么名字？放在哪？能否改名？
> 4. 为什么每个第三方任务都必须 `loadNpmTasks`？
> 5. Nodemon 解决什么问题？`grunt-nodemon` 的 `script` 与 `options.watch` 分别是什么？
> 6. `grunt test` 串起了哪三个测试工具？对应的 grunt 插件叫什么？
> 7. `mochaTest` 的 `src` 与 `options.reporter` 是什么？Karma / Protractor 的 `configFile` 指向哪个文件？
> 8. `grunt-contrib-watch` 与 `grunt-concurrent` 分别解决什么问题？
> 9. `watch.js` 与 `watch.css` 分别监视什么、触发什么任务？
> 10. 为什么需要 `grunt-concurrent` 而不能直接在 `default` 里写 `['nodemon', 'watch']`？

#### 11.2 Gulp（语料缺失）

> [!warning] 语料缺失
> 源文件在 `11.2 ` 标题之后**即告结束**，**没有任何正文内容**。按原书目录结构，11.2 应为 **Gulp** 一节（与 11.1 的 Grunt 做对比），但**本语料完全没有收录**。
>
> 此处**不做任何臆造补充**，仅如实标注缺失。若需复习 Gulp，请查阅原书对应章节或其他资料。

> [!info] 可自查的方向（语料外补充，仅作提示，非原文内容）
> 复习时可自行对照 Grunt 与 Gulp 的常见差异：配置优先（Grunt，`Gruntfile.js` 中声明式配置对象）vs 代码优先（Gulp，`gulpfile.js` 中用 Node 流 `.pipe()` 串联）；插件生态 `grunt-*`（`grunt-contrib-*`）vs `gulp-*`。

---

## 未纳入源文件

> [!warning] 原书第 4 章与第 9 章未纳入本源文件
> 本笔记共处理 **9 个成员语料**，对应原书的 **第 1、2、3、5、6、7、8、10、11 章**。
>
> **原书第 4 章与第 9 章未纳入源文件**（语料中缺失），因此本笔记**不存在**这两章的内容。

| 缺失章节 | 状态 | 说明 |
|---|---|---|
| **第 4 章** | **未纳入源文件** | 语料中无对应成员文件；按原书目录位置（在第 3 章 Express 与第 5 章 Mongoose 之间）推测与数据/[[MongoDB]] 基础相关，但**无语料支撑，不做臆造** |
| **第 9 章** | **未纳入源文件** | 语料中无对应成员文件；按目录位置（在第 8 章 CRUD 模块与第 10 章测试之间）推测与 **Socket.io**／实时通讯相关（`package.json` 中存在 `"socket.io": "~1.1.0"` 依赖可作旁证），但**无语料支撑，不做臆造** |

> [!tip] 为什么 `package.json` 里有 `socket.io`
> 10.2.5 的 `package.json` 依赖列表中包含 `"socket.io": "~1.1.0"`，而本笔记已处理的 9 章中**没有任何一章讲到 Socket.io 的用法**——这从侧面印证**原书确有讲述实时通讯的章节未被纳入本源文件**（很可能即第 9 章）。

> [!note] 其他语料缺失点汇总
> | 位置 | 缺失内容 |
> |---|---|
> | 1.1 三层 web 应用 | 原书 1.2、1.4、1.5 节语料缺失（1.3 MEAN 简介、1.6 NPM 已收录） |
> | 第 7 章 | 「扩展模块 / 第三方模块」部分语料不完整 |
> | 第 11 章 | **11.2 节语料在标题后即截断**，无正文 |

---

## 复习检查清单

> [!abstract] 使用方式
> 本清单按章节顺序编排，**遮住右侧自问自答**。能流畅答出即算过关，答不出回跳对应小节。

### 自测 · 第1章 MEAN简介

1. MEAN 四个字母分别代表什么？各自在架构中承担什么角色？
2. 三层 web 应用与四层 web 应用分别由哪些层构成？
3. 为什么 MEAN 强调「JSON 全程直通」？省掉了哪两个环节（串行化 / 并行化）？
4. NPM 本地安装与全局安装的区别？Windows 下全局包装在哪？（注意原文笔误 `Romaning`）
5. `npm install` / `npm uninstall` / `npm update` 加 `-g` 与否的语义差别？
6. `package.json` 的作用？`--save` 做了什么？

### 自测 · 第2章 Node.js入门

7. 事件驱动编程与「事件轮询」的关系？Node.js 为什么适合 IO 密集？
8. 闭包的三要素？为什么 Node.js 里到处是回调 + 闭包？
9. CommonJS 的三个关键字（`require` / `exports` / `module`）各自是什么？
10. Node 的五种模块分别怎么定位？（核心 / 第三方 / 文件 / 文件夹 / …）
11. Browserify 解决什么问题？浏览器缺哪四个对象？
12. Connect 中间件签名 `(req, res, next)`？`app.use()` 的执行顺序？忘记 `next()` 会怎样？

### 自测 · 第3章 Express

13. Express 三大对象各有哪些常用方法？（8 + 6 + 7）
14. `res.send()` 如何推断 `Content-Type`？
15. 七个常用中间件分别做什么？
16. 水平文件夹结构 vs 垂直文件夹结构，各自适合什么规模的项目？
17. 文件名约定 `xxx.server.controller.js` 的含义？
18. 两种路由写法的差别？`app.route()` 链式写法的好处？
19. `NODE_ENV` 如何决定加载哪个配置文件？
20. EJS 渲染用哪个方法？静态文件中间件为什么必须放在路由之后？

### 自测 · 第5章 Mongoose

21. ODM 是什么？`mongoose.connect()` 做什么？
22. Schema 与 Model 的关系？CRUD 五个方法？
23. 修饰符（setter/getter）与虚拟属性的区别？虚拟属性能被查询吗？
24. 静态方法（`statics`）与实例方法（`methods`）的区别？
25. 四种验证器？自定义 `validate` 怎么写？
26. `pre` / `post` 中间件的执行时机？
27. DBRef 三件套是什么？`populate()` 的作用？

### 自测 · 第6章 Passport

28. `passport.initialize()` 与 `passport.session()` 各自做什么？
29. `serializeUser` / `deserializeUser` 的分工？分别在什么时机被调用？
30. LocalStrategy 的 `usernameField` 用来做什么？
31. `passport.authenticate('local', {...})` 的四个常用选项？
32. `req.login` / `req.logout` / `req.isAuthenticated()` 各自用途？
33. 密码加盐哈希用什么函数？参数含义？（`pbkdf2Sync(password, salt, 10000, 64)`）
34. Connect-Flash 解决什么问题？

### 自测 · 第7章 AngularJS

35. 双向数据绑定的含义？「唯一数据来源」指什么？
36. 依赖注入为什么要写数组标注？压缩会出什么问题？
37. 五个核心指令（`ng-app` / `ng-controller` / `ng-model` / `ng-show` / `ng-repeat`）？
38. 自动引导与手动引导的区别？`angular.bootstrap()` 参数？
39. Bower 默认安装目录？为什么要改成 `public/lib`？用什么文件配置？
40. scope 的树状继承规则？
41. `ngRoute` 在浏览器还是服务器工作？Hashbang（`#!`）的作用？
42. `provider` / `service` / `factory` 三者的区别？
43. 为什么用 EJS 直接填充 `window.user`，而不用 `$http` 再查一次？

### 自测 · 第8章 CRUD模块

44. 一个 CRUD 模块在 Express 端与 AngularJS 端分别由哪些文件组成？
45. `ArticleSchema` 四个字段？`creator` 如何定义为 DBRef？
46. `getErrorMessage()` 为什么只返回第一个 `message`？
47. `articleByID` 为什么是四个参数？挂 `req.article` 的意义？
48. `requiresLogin` 与 `hasAuthorization` 的区别？分别用在哪些方法？
49. 五个 REST API？`app.route()` 与 `app.param()` 各自作用？
50. `$resource` 四参数？`'@_id'` 的含义？为什么要自定义 `update`？
51. 控制器五个方法（`create` / `find` / `findOne` / `update` / `delete`）各做什么？
52. 四个视图各自绑定什么方法？`ng-init` 的作用？
53. 从表单输入 → `$resource` → REST API → Mongoose → MongoDB → 回程刷新视图，完整链路能复述吗？

### 自测 · 第10章 测试

54. TDD 与 BDD 的关系？
55. Mocha 为什么必须外接断言库？Jasmine 呢？
56. `describe` / `it` / `before` / `beforeEach` / `after` / `afterEach` 的触发时机？
57. Should.js 与 SuperTest 的分工？
58. 测试为什么要用独立数据库？配置文件叫什么？怎么被选中？
59. `dependencies` 与 `devDependencies` 的区别？
60. Karma 的作用？`karma.conf.js` 里 `frameworks` / `files` / `browsers` / `singleRun` 各是什么？
61. `angular.mock.module()` 与 `inject()` 分别做什么？为什么绑到 `window`？
62. `$httpBackend.expect()` 与 `when()` 的区别？`flush()` 的作用？
63. 五类 AngularJS 单元测试各自怎么测？指令测试五步法？
64. 自定义匹配器 `toEqualData` 为什么必要？用什么函数比较？
65. Protractor 的 `browser` / `element` / `by` / `protractor` 分别是什么？
66. E2E 测试为什么必须先 `node server`？与单测 mock 后端的本质区别？
67. 执行 Mocha / Karma / Protractor 的命令各是什么？Windows 下怎么设 `NODE_ENV`？

### 自测 · 第11章 调试与自动化

68. Grunt 是什么？`grunt-cli` 与 `grunt` 的区别？
69. Gruntfile 三段式：`initConfig` / `loadNpmTasks` / `registerTask`？
70. 配置文件叫什么？放哪？能否改名？
71. Nodemon 解决什么问题？`script` 与 `options.watch` 各是什么？
72. `grunt test` 串起哪三个测试？对应插件名？
73. `grunt-contrib-watch` 与 `grunt-concurrent` 分别解决什么问题？
74. `watch.js` / `watch.css` 各监视什么、触发什么？为什么需要 `concurrent`？

### 全局

75. 本笔记共处理了几章？**哪两章未纳入源文件**？
76. 文中标注的原文笔误，你能说出至少 10 个吗？（如 `Romaning`、`module.expors`、`Shcema`、`fristName`、`nog`、`$resoureces`、`AritclesController`、`Copntent`、`karam`、`NODE_EVN`）

---

## 相关笔记

> [!tip] 延伸阅读建议
> 本笔记属于「全栈工程实践」向，与语言基础向的笔记形成互补。

**本笔记涉及的核心主题**

- [[MEAN]] —— MongoDB + Express + AngularJS + Node.js 全栈组合
- **Node.js** —— 事件驱动、CommonJS 模块、事件轮询
- **Express** —— 中间件级联、路由、应用/请求/响应对象
- [[MongoDB]] —— 文档数据库与 DBRef
- **Mongoose** —— ODM、Schema、Model、验证器、中间件
- **Passport** —— 身份验证与授权策略
- [[AngularJS]] —— 双向绑定、依赖注入、指令、路由
- **模块化** —— CommonJS 与前端模块加载（Browserify / Bower）
- [[REST]] —— REST 风格 API 设计（五种方法与资源 URL）
- **事件循环** —— Node.js 事件轮询机制

**工程实践向**

- **npm** —— 包管理、本地/全局安装、`package.json`
- **Bower** —— 前端依赖管理与 `.bowerrc`
- **Mocha** —— Node.js BDD 测试框架
- **Karma** —— 前端单元测试运行器
- **Protractor** —— 端到端（E2E）测试
- **Grunt** —— 构建自动化与任务编排
- **Gulp** —— 流式构建工具（本章语料缺失，可另找资料补充）
- **Nodemon** —— 文件监视与应用自动重启

**可对照复习的姊妹笔记**

- [[深入理解ES6]] —— 本笔记中大量代码使用 ES5 写法，可与 ES6 语法演进对照复习
- [[JavaScript]] —— 闭包、事件驱动等基础概念
- **EJS** —— 服务端模板渲染
- **connect-flash** —— 一次性消息提示
- **Socket.io** —— `package.json` 中存在该依赖，但对应章节（第 9 章）未纳入源文件

> [!note] 备注
> 以上双链为**主题索引**，指向知识库中尚未创建的笔记时会在 Obsidian 中显示为待建链接，可按需补写。
