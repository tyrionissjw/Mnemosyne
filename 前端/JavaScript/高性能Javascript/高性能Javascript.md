---
title: "高性能 JavaScript（含 JavaScript 设计模式相关章节）"
source: "4d7b13f2e35e7a5d.txt; baae17302924b7ed.txt; f1f705bdbb73b4da.txt; 22253476597feb43.txt; 9abec9172de33c49.txt; ca37c31a1a85577a.txt; 44bbc09c2844681c.txt; 4289544c3241232d.txt; 9d3b7d06332bf41c.txt; 88164cc7c10a0fec.txt; 6b138c8eae15a790.txt"
author: "Nicholas C. Zakas（高性能 JavaScript）；曾探（JavaScript 设计模式与开发实践）"
tags:
  - 前端/JavaScript
  - JavaScript/性能
  - JavaScript/设计模式
  - DOM
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 132532
---

# 高性能 JavaScript（含 JavaScript 设计模式相关章节）

> [!abstract] 本笔记由两本（实际三本）书混合而成，先分清来源再看细节
> **来源 A ——《高性能 JavaScript》（Nicholas C. Zakas）**：回答"**为什么我的 JS 慢**"。八章一条主线：**加载与执行 → 数据访问（作用域链/原型链）→ DOM 编程（重排重绘）→ 算法与流程控制（循环/递归）→ 字符串与正则 → 响应接口（定时器/Worker）→ Ajax（传输与格式）→ 编程实践（位运算/原生方法/构建部署/性能分析）**。核心世界观：**JS 的瓶颈 80% 不在语言本身，而在「阻塞的脚本加载」「跨作用域/跨原型的标识符解析」和「DOM 访问引发的重排重绘」**。
> **来源 B ——《JavaScript 设计模式与开发实践》（曾探）三个基础章**：回答"**怎么写才像一个懂 JS 的人**"。第 1 章讲**面向对象与原型链**（动态类型 + **鸭子类型** → 多态 → 封装 → 原型模式）；第 2 章讲 **this / **call 与 apply** / bind**（`this` 的四种指向、"丢失的 this"、借用方法）；第 3 章讲 **闭包 与 高阶函数**（变量作用域与生命周期、封装变量、AOP、**柯里化**、**函数节流**、分时函数、惰性加载）。
> **两本书的连接点**：来源 B 的"**闭包**/高阶函数"是**写法**，来源 A 的"作用域链深度、**重排与重绘**"是**代价**——用 B 的写法，就要付 A 的账。

> [!warning] 语料实况（务必先看）
> 本组 11 个语料成员里，**除 A、B 两本书外，还混入了《Effective JavaScript》的片段**（第 1 章"让自己习惯 JavaScript"、第 2 章变量作用域、第 4 章对象和原型等）。这些内容**不属于来源 A 也不属于来源 B**，本笔记不丢弃它们，统一收进文末**附录 C** 并显式标注来源。
> 语料为 OCR/笔记整理稿，**存在少量缺字、编号错位、代码截断**，凡遇到处均用 `> [!warning]` 标注"原文此处疑似缺失/笔误"，**未作脑补**。

---

## 目录概览

### 第一部分　来源 A：《高性能 JavaScript》

| 章 | 主题 | 一句话考点 |
|---|---|---|
| 第 1 章 | 加载和运行 | `<script>` 阻塞 → 成组/延期/动态/XHR 四种非阻塞方案 |
| 第 2 章 | 数据访问 | 直接量 < 变量 < 数组项 < 对象成员；**作用域链**越深越慢；**原型链**越深越慢 |
| 第 3 章 | DOM 编程 | DOM 是"浏览器里的另一座岛"，跨桥一次收一次费；HTML 集合是活的；**重排与重绘**要用队列摊掉 |
| 第 4 章 | 算法和流程控制 | 四种循环对比、`for-in` 最慢；倒序、`Duff's Device`；`if-else` vs `switch` vs 查表法；递归与制表 |
| 第 5 章 | 字符串和正则表达式 | `+=` 与 `Array.join` 的浏览器差异；回溯是正则慢的元凶，要"具体化" |
| 第 6 章 | Responsive Interfaces | 浏览器 UI 线程；100ms 法则；**定时器**让出时间片；**Web Worker** |
| 第 7 章 | Ajax | 五种传输技术 × 六种数据格式；缓存、HTTP 头、本地存储 |
| 第 8 章 | 编程实践 | 避免二次评估、直接量、延迟加载、位运算、原生方法 |
| 第 9-10 章 | 构建部署 / 性能分析 | 合并、预处理、紧凑、压缩；`Date` 打点与 YUI Profiler |

### 第二部分　来源 B：《JavaScript 设计模式与开发实践》

| 章 | 主题 | 一句话考点 |
|---|---|---|
| 第 1 章 | 面向对象的 JavaScript | 动态类型 + **鸭子类型** → 多态；封装数据/实现/类型；**原型模式 = 克隆** |
| 第 2 章 | this、call 和 apply | `this` 四种指向；丢失的 `this`；`call`/`apply`/`bind`；借用方法 |
| 第 3 章 | 闭包和高阶函数 | 变量作用域/生命周期；封装变量；AOP；**柯里化**/反柯里化；节流；分时；惰性加载 |

### 附录 C　语料混入的《Effective JavaScript》片段

| 小节 | 原书章节 | 条目范围 |
|---|---|---|
| C.1 | 第 1 章 让自己习惯 JavaScript | 第 1-6 条；第 54-56、58-59 条；第 61-62 条 |
| C.2 | 第 2 章 变量作用域 | 第 8-17 条 |
| C.3 | 第 5 章 数组和字典 | 第 43-52 条 |
| C.4 | 第 3 章 使用函数 | 第 18-26、28 条（第 27 条缺失） |
| C.5 | 第 4 章 对象和原型 | 第 30-39、42 条（第 40、41 条缺失） |

---

## 第一部分　来源 A：《高性能 JavaScript》

> [!abstract] 第一部分主线
> JS 慢的**三类根因**，每章打一类：
> 1. **加载**（第 1 章）：`<script>` 阻塞 → 让脚本**不阻塞**。
> 2. **执行**（第 2、4、5、8 章）：标识符解析、循环、正则、二次评估 → 让**单次操作更快**。
> 3. **环境交互**（第 3、6、7 章）：**DOM** 跨桥、UI 线程独占、网络请求 → 让**等待不浪费**。
> 记忆口诀：**能不下载就不下载；能不下桥就不下桥；能不让用户等就不让用户等。**

### 第 1 章 加载和运行（来源 A）

> [!tip] 本章定位
> 全书的**第一性问题**：为什么 JS 会卡住页面？答案在**浏览器的单进程模型**。本章给出 4 种非阻塞加载方案 + 3 个现成库（YUI3 / LazyLoad / **LABjs**）。
> 复习建议：把「4 种非阻塞方案的对比表」和 `loadScript()` 的跨浏览器写法**默写**出来。

#### 1.0 为什么 `<script>` 会阻塞页面（来源 A）

| 事实 | 说明 |
|---|---|
| **单进程模型** | 大多数浏览器**使用单进程处理 UI 和 JavaScript 运行**等多个任务，**同一时间只有一个任务能被执行** |
| 推论 | JS 运行**多长时间**，浏览器就要**闲下来、等待用户输入同样长的时间** |
| `<script>` 的代价 | 遇到 `<script>` → 浏览器**停下来，运行 JS 代码，然后再继续解析、翻译页面**。必须如此，**因为脚本可能修改页面内容** |
| 外链脚本更贵 | 使用 `src` 加载 JS 时，浏览器必须**停下来下载代码 → 解析 → 运行**，这期间**页面解析和用户交互被完全阻塞** |

> [!note] 核心考点：串行的三个"停"
> ① 停渲染（`<body>` 前不渲染任何东西）→ ② 停解析（后续 HTML 不解析）→ ③ 停交互（用户点击无响应）。
> 三者同源：**JS 可能改 DOM，浏览器不敢并行。**

#### 1.1 脚本的位置（来源 A）

**反例（低效脚本定位）**：

```html
<html>
	<head>
		<title>Script Example</title>
		<-- Example of inefficient script positioning -->
		<script type="text/javascript" src="file1.js"></script>
		<script type="text/javascript" src="file2.js"></script>
		<script type="text/javascript" src="file3.js"></script>
		<link rel="stylesheet" type="text/css" href="styles.css">
	</head>
	<body>
		<p>Hello world!</p>
	</body>
</html>
```

| 问题 | 后果 |
|---|---|
| `<head>` 里塞了 3 个 JS | 每个 `<script>` 都阻塞解析，直到下载并运行完外部 JS |
| 浏览器遇到 `<body>` 之前**不渲染任何代码** | 用户在这期间只看到**空白页** |
| 文件下载与运行**一般不是并行的** | 即使 **IE8 / Firefox 3.5 / Chrome 2** 允许并行下载 JS，**JS 的下载仍会阻塞其他资源（如图片）的下载** |

> [!warning] 易错点：并行下载 ≠ 不阻塞
> 书里明确说：即便浏览器支持 JS 并行下载，**"该问题并没有解决，脚本阻塞仍然是一个问题"**。
> 并行只解决"JS 之间互相等"，解决不了"JS 挡住图片和渲染"。

**解决方案**：把 `<script>` 标签放在**尽可能接近 `</body>` 底部**的位置，减少对整个页面下载的影响。

> [!info] 建议复习原书图表：第 1 章 - 脚本位置与页面渲染时间线对比图
> 核心结论：脚本放在 `<head>` 时，**首屏内容出现时间被推迟到所有脚本下载执行完**；放到 `</body>` 前，用户先看到内容，脚本再执行——**感知性能差距远大于真实下载时间差距**。

#### 1.2 成组脚本（来源 A）

- **原理**：每个 `<script>` 下载时都阻塞页面解析 → **限制页面的 `<script>` 总数**可改善性能。
- **原因**：每个 HTTP 请求都产生**额外的性能负担**。
- **量化结论（背下来）**：**下载一个 100KB 的文件，比下载四个 25KB 的文件要快**。

> [!note] 核心考点
> 合并的本质不是"体积变小"，而是**去掉 3 次 HTTP 请求的固定开销**（DNS、TCP、请求头、响应头）。这也是第 9 章"合并 JS 文件"的理论基础。

#### 1.3 非阻塞脚本（来源 A）

> [!abstract] 本节主线
> 非阻塞脚本 = **等页面加载完成后再加载 JS 源码**，即**在 `window` 的 `load` 事件之后才开始下载代码**。
> 四种手段：`defer` → 动态脚本元素 → XHR 脚本注入 → 推荐的非阻塞模式。

**为什么光靠"合并"不够**：下载**一个大 JS 文件只产生一个 HTTP 请求，但会锁定浏览器很长时间**。

##### 1、延期脚本 `defer`（来源 A）

| 要点 | 说明 |
|---|---|
| 出处 | **HTML4** 为 `<script>` 定义的扩展属性 |
| 语义 | 声明**所包含的脚本不打算修改 DOM**，可稍后执行 |
| 兼容性 | **不是跨浏览器好方案**：支持 **IE4+ 和 Firefox 3.5+** |
| 位置 | 带该属性的标签**可以放在页面任何位置** |
| 时机 | 对应的 JS 文件将在 `<script>` 被解析时**下载**，但**不运行**，直到 **DOM 加载完成**（在 `onload` 事件句柄被调用前） |
| 关键收益 | `defer` 的 JS 下载时**不阻塞浏览器的其他处理过程**，可与页面其他资源**并行下载** |

> [!warning] 易错点
> `defer` 只保证"下载不阻塞 + DOM 就绪后执行"，**不保证多个 `defer` 脚本之间的执行顺序在所有浏览器上都正确**，且旧浏览器支持面窄——所以它**不是首选方案**。

##### 2、动态脚本元素（来源 A）

**核心洞察**：`script` 标签和其他 **DOM** 元素**没有差异**——可以被创建、删除。

```javascript
var script = document.createElement('script');
script.type = "text/javascript";
script.src = "file1.js";
document.getElementByTagName("head")[0].appendChild(script);
```

> [!warning] 原文笔误（照实标注，未改写代码）
> 语料中写作 `document.getElementByTagName("head")` 与 `document.getElementsByTagName_r("head")`，正确 API 应为 **`document.getElementsByTagName("head")`**。
> 疑似 OCR/笔记整理时产生的错误（`_r` 后缀尤其可疑），**原样保留代码，此处标注**。

**要点 ①**：新 `<script>` 元素**添加到页面之后立刻开始下载**。重点——**无论在何处启动下载，文件的下载和运行都不会阻塞其他页面处理过程**。

**要点 ②（行为差异）**：使用动态脚本节点下载时，**返回的代码通常立即执行**——**例外：Firefox 和 Opera 会等待此前所有动态脚本节点执行完毕**。

> [!warning] 易错点：自运行脚本 vs 接口脚本
> - 脚本是"**自运行**"类型 → 该机制正常工作。
> - 脚本**只包含供其他脚本调用的接口** → 会出问题：**必须跟踪"脚本下载完成并准备妥善"**。

**要点 ③：跨浏览器监听加载完成**

```javascript
// FF、Opera、Chrome
script.onload = function() {
	...
}
script.src = "file1.js";
```

**IE 用 `readyState`**（配合 `readystatechange` 事件），**五种取值**：

| 取值 | 含义 |
|---|---|
| `"uninitialized"` | 默认状态 |
| `"loading"` | 下载开始 |
| `"loaded"` | 下载完成 |
| `"interactive"` | 下载完成但尚不可用 |
| `"complete"` | 所有数据已经准备好 |

> [!note] 实践做法
> **一般同时监听 `loaded` 和 `complete`** 表示脚本下载完毕——因为不同 IE 版本停在哪一个不确定。

**要点 ④：完整跨浏览器 `loadScript()`**

```javascript
function loadScript(url, callback){
	var script = document.createElement ("script")
	script.type = "text/javascript";
	if (script.readyState){ //IE
		script.onreadystatechange = function(){
		if (script.readyState == "loaded" || script.readyState == "complete"){
			script.onreadystatechange = null;
			callback();
		}
	};
	} else { //Others
		script.onload = function(){
			callback();
		};
	}
	script.src = url;
	document.getElementsByTagName_r("head")[0].appendChild(script);
}
```

**用法**：

```javascript
loadScript("file1.js", function(){
	alert("File is loaded!");
});
```

**顺序问题**：可同时发起多个调用，但**浏览器不保证加载顺序**。要串联（保证顺序）就嵌套回调：

```javascript
loadScript("file1.js", function(){
	loadScript("file2.js", function(){
		loadScript("file3.js", function(){
			alert("All files are loaded!");
		});
	});
});
```

**要点 ⑤**：**动态脚本是非阻塞 JavaScript 下载中最常用的模式**。

##### 3、XMLHttpRequest Script Injection（XHR 脚本注入，来源 A）

**流程**：创建 `XMLHttpRequest` 对象 → 下载 JS 文件 → 用**动态 `<script>` 元素**把代码注入页面。

```javascript
var xhr =  new XMLHttpRequest();
// 向服务器发送一个获取file1.js的GET请求
xhr.open("get", "file1.js", true);
xhr.onreadystatechange=function() {
	// 检测是不是为4
	if (xhr.readyState == 4) {
		// 状态码是不是有效
		if (xhr.status >= 200 && xhr.status <300 || xhr.status == 304) {
			var script = document.createElement("script");
			script.type="text/javascript";
			// 将其文本属性设置为从服务器接受到的responseText字符串，创建一个代码内联代码的<script>元素
			script.text=xhr.responseText;
			// 一旦被添加到文档，立即执行
			document.body.appendChild(script);
		}
	}
};
xhr.send(null);
```

| 要点 | 说明 |
|---|---|
| 状态码判定 | `xhr.readyState == 4` 且 `status >= 200 && status < 300` **或** `status == 304`（命中缓存） |
| 注入方式 | 把 `script.text` 设为 `xhr.responseText`，创建**内联代码的 `<script>`**；`appendChild` 后立即执行 |
| **可延迟执行** | 因为代码返回在 `<script>` 标签之外（只是字符串），**可以不设置 `script.text` 从而推迟执行** |
| **致命限制** | **必须保证 JS 文件和页面在同一个域** → **大型网站一般不适用此方法**（跨域/CDN 场景直接出局） |

> [!info] 建议复习原书图表：第 1 章 - 四种非阻塞下载方式对比图
> 核心结论：`defer` 省事但不跨浏览器；**动态脚本元素**兼容性最好且最常用；**XHR 注入**能拿到源码字符串从而**自由控制执行时机**，代价是**被同源策略锁死**。

##### 4、推荐的非阻塞模式（来源 A）

**两步走**：

1. **第一步**：包含**动态加载 JavaScript 所需的代码**（尽量小，可能只包含 `loadScript()` 函数），然后加载页面初始化所需的其余部分。
2. **第二步**：初始化代码就绪后，再加载其余 JavaScript。

```html
<script type="text/javascript" src="loader.js"></script>
<script type="text/javascript">
loadScript("the-rest.js", function(){
	Application.init();
});
</script>
```

| 好处 | 说明 |
|---|---|
| 放在 `</body>` 之前 | 确保 JS 运行**不影响页面其他部分** |
| 第二段 JS 下载完成时 DOM 已创建 | **可以直接访问 DOM，避免使用额外的事件处理来判断页面是否就绪**（例如不用 `window.onload`） |

**变体：把 `loadScript()` 内联进页面，再省一次 HTTP 请求**

```html
<script type="text/javascript">
function loadScript(url, callback){
	var script = document.createElement ("script")
	script.type = "text/javascript";
	if (script.readyState){ //IE
		script.onreadystatechange = function(){
		if (script.readyState == "loaded" || script.readyState == "complete"){
			script.onreadystatechange = null;
			callback();
		}
	};
	} else { //Others
		script.onload = function(){
			callback();
		};
	}
	script.src = url;
	document.getElementsByTagName_r("head")[0].appendChild(script);
}
loadScript("the-rest.js", function(){
	Application.init();
});
</script>
```

> [!tip] 配套建议
> 用这种方式时，建议用 **YUI Compressor 把初始化脚本压到最小字节**。页面初始化下载完成后，还可以继续用 `loadScript()` 加载额外功能函数。

#### 1.4 YUI3（来源 A）

| 要点 | 说明 |
|---|---|
| 核心理念 | **用一个很小的初始化代码，下载其余的功能代码** |
| 第一步 | 包含 YUI 的**种子文件**（seed），约 **10KB**（**gzip 压缩后 6KB**） |
| 第二步 | 用 `YUI().use()` 声明需要的模块 |

```html
<script type="text/javascript" src="http://..."></script>
```

```javascript
YUI().use("dom", function() {
	Y.DOM.addClass(document.body, "loaded");
});
```

**内部机制**：`YUI()` 创建一个新实例，指定 `"dom"` 实际上**建立一个由所有依赖文件组成的"联合句柄（combo handler）URL"**，并**创建一个动态脚本元素**下载并执行这些文件。**所有代码可用时回调被调用**，YUI 实例作为参数传入，可立即使用新下载的功能。

> [!note] 记忆点
> YUI3 是"**种子 + combo URL + 动态脚本**"三件套——它就是把 1.3 节的动态脚本方案**产品化**了。

#### 1.5 LazyLoad（来源 A）

| 要点 | 说明 |
|---|---|
| 本质 | 一个**更强大的 `loadScript()` 函数** |
| 体积 | 约 **1.5KB** |

**单文件用法**：

```html
<script type="text/javascript" src="lazyload-min.js"></script>
<script type="text/javascript">
	LazyLoad.js("the-rest.js", function(){
		Application.init();
	});
</script>
```

**多文件用法（关键卖点）**：

```html
<script type="text/javascript" src="lazyload-min.js"></script>
<script type="text/javascript">
	LazyLoad.js(["first.js", "second.js"], function() {
		Application.init();
	});	
</script>
```

> [!note] 为什么比手写 `loadScript()` 强
> 它可以下载多个文件，并**保证它们在所有浏览器上都能按正确的顺序执行**（手写嵌套回调虽能保证顺序，但下载是串行的、代码也难看）。
> **回调在所有文件都下载完成后才调用**。仍然建议**尽量减少下载数量**。

#### 1.6 LABjs（来源 A）

| 要点 | 说明 |
|---|---|
| 体积 | 约 **4.5KB（不压缩）** |
| 两个核心方法 | **`$LAB.script()` 下载文件；`$LAB.wait()` 指出一个等待下载完成并运行后才被调用的函数** |
| 链式 | `$LAB` **可以链式调用，每个函数都返回一个 `$LAB` 对象的引用** |

**基本用法**：

```html
<script type="text/javascript" src="lab.js"></script>
<script type="text/javascript">
	$LAB.script("the-rest.js").wait(function(){
		Application.init();
	});
</script>
```

**下载多个文件（不保证顺序）**：

```html
<script type="text/javascript" src="lab.js"></script>
<script type="text/javascript">
// 下载多个文件
$LAB.script("first-file.js").script("the-rest.js").wait(function(){
	Application.init();
});
</script>
```

> [!warning] 易错点（本章最经典的一个坑）
> 上面这段代码**不保证 `first-file.js` 在 `the-rest.js` 之前运行**！
> 若要保证顺序，**必须在两者之间插入一个 `wait()`**：

```javascript
$LAB.script("first-file.js").wait().script("the-rest.js").wait(function(){
	Application.init();
});
```

> **此时顺序有保证，并且下载是并行的**——这就是 LABjs 相对"嵌套 `loadScript()`"的优势：**并行下载 + 串行执行**。

#### 1.7 总结（来源 A）

**根本事实**：每次遇到 `<script>` 标签，页面必须**停下来等待代码下载（如果是外部的）并执行**，然后再继续处理页面其他部分。

**三条减少 JS 性能影响的规则**：

1. 将 `<script>` 放在**页面底部、`</body>` 之上**，保证页面在脚本运行之前完成解析。
2. **将脚本打包**：页面的 `<script>` **越少，加载速度越快**，无论外部代码还是内联代码。
3. 用上述方法**非阻塞加载**。

> [!question] 自测（第 1 章）
> 1. 浏览器为什么必须让 `<script>` 阻塞解析？（答：脚本可能修改页面内容）
> 2. IE8/FF3.5/Chrome2 支持 JS 并行下载，为什么脚本阻塞问题依然存在？（答：JS 下载仍阻塞图片等其他资源）
> 3. `defer` 的下载时机与执行时机分别是什么？（答：解析时下载；DOM 加载完成、`onload` 前执行）
> 4. IE 的 `readyState` 五取值是哪五个？实际该监听哪两个？
> 5. XHR 脚本注入为什么不适合大型网站？（答：必须同域）
> 6. LABjs 里 `$LAB.script(a).script(b).wait(fn)` 为什么不保证 a 先于 b 执行？怎么修？

### 第 2 章 数据访问（来源 A）

> [!tip] 本章定位
> 全书**理论性最强**的一章。核心结论一句话：**"数据存在哪儿，决定了访问它要多贵"**。
> 四种存储位置（直接量 / 变量 / 数组项 / 对象成员）× 两种解析链（**作用域链** / **原型链**），构成一张**成本表**。
> 全章唯一的优化手段：**把远处的东西存成局部变量**。

#### 2.1 JavaScript 中的四种数据类型（来源 A）

| 类型 | 定义 |
|---|---|
| **直接量（literal）** | **仅仅代表自己，而不存储于特定位置**。包括：字符串、数字、布尔、对象、数组、函数、具有特殊意义的空值，以及未定义 |
| **变量** | 用 `var` 关键字声明，**用于存储数据值** |
| **数组项** | **具有数字索引**，存储一个 JavaScript 数组对象 |
| **对象成员** | **具有字符串索引**，存储一个 JavaScript 对象 |

**性能排序（本章基石）**：

```
直接量  ≈  局部变量   <   数组项   <   对象成员
（差距微不足道）        （代价更高，高多少很大程度上依赖浏览器）
```

> [!note] 核心考点
> **大多数情况下，访问一个直接量和一个局部变量的性能差异微不足道**；**访问数组项和对象成员代价更高**。
> **如果对象性能要求严格，尽量使用直接量和局部变量。**

#### 2.2 管理作用域（来源 A）

##### 1、作用域链和标识符解析（来源 A）

| 概念 | 说明 |
|---|---|
| 函数即对象 | 每个 JS 函数都被表示为一个**函数实例**；有可访问的属性和不可访问的属性 |
| **`[[scope]]`（内部属性）** | 包含**函数被创建的作用域中对象的集合**，即**作用域链**，**决定哪些数据可被函数访问** |
| 可变对象 | 作用域链中的每个对象称为**可变对象**，每个可变对象都以"**键**"的形式存在 |
| 填充时机 | 函数创建后，它的作用域被填充以对象，**这些对象代表创建此函数的环境中可访问的数据** |

```javascript
function add(num1, num2) {
	var sum=num1+num2;
	return sum;
}
```

```
			Add
[[scope]] |    |--------->scope chain
									0  |     |------------>global object
																this  | window
																window | object
																document | object
																add | function
```

**运行时上下文（execution context）**：

```javascript
var total = add(5,10);
```

| 要点 | 说明 |
|---|---|
| 定义 | 函数执行时建立的一个**内部对象**，**定义了函数运行时的环境** |
| 唯一性 | **对函数的每次运行而言都是独一无二的**——**多次调用创建多次**；**函数运行完即被销毁** |
| 作用域链初始化 | 创建时，`[[scope]]` 包含的对象**按照它们出现的顺序被复制到运行期上下文的作用域链中** |
| **激活对象（Activation Object）** | 初始化完成后新建，作为**函数执行期的可变对象**，包含**局部变量、命名参数、参数集合**等，**被推入作用域链的顶端** |

```
	execution context
var total = add(5,10);
Scope chain |        |------------->Scope chain
												0   |     |----------------------------------->Activation Object
												1    |     |------>global object					 this  | window
																		...								 window | object
																										document | object
																										add | function
																										total | undefined
```

**标识符解析规则**：函数运行中每遇到一个变量，就**从运行时上下文作用域链的前端（下标 0）开始搜索**；找到就用；否则搜索下一个对象；**都没找到则是 `undefined`**。

> [!info] 建议复习原书图表：第 2 章 - 图 2-1 / 2-2（`add()` 的 `[[scope]]` 与运行期上下文作用域链）
> 核心结论：**局部变量位于作用域链第 0 位，全局变量位于第 1 位**，这就是"局部变量比全局变量快"的全部原因——**不是什么编译器魔法，就是下标差 1**。

##### 2、标识符性能（来源 A）

- **搜索过程耗费性能**；**局部变量在作用域链的 0 处，global object 在 1 处** → **局部变量比全局变量访问快**。
- **好的做法**：**用局部变量存储用于多于一次的全局变量**。

```javascript
function tt() {
	var bd = document.body;
	...
	bd
	...
	bd
	...
}
```

> [!warning] 易错点：只缓存"要用多次"的
> 缓存本身也要一次赋值开销。**只被访问一次的全局变量，缓存它反而更慢**。书里的条件是"**用于多于一次**"。

##### 3、改变作用域链（来源 A）

**一般规则**：运行期上下文的作用域链**不会改变**。
**例外**：**两种表达式可以在运行时临时改变它**——`with` 表达式、`try-catch` 的 `catch` 子句。

**① `with` 表达式**

```javascript
function initUI(){
	with (document){ //avoid!
		var bd = body,
		links = getElementsByTagName_r("a"),
		i = 0,
		len = links.length;
		while(i < len){
			update(links[i++]);
		}
		getElementById("go-btn").onclick = function(){
		start();
	};
		bd.className = "active";
	}
}
```

**代价**：代码执行到 `with` 时，运行期上下文的作用域链被**临时改变**——**一个新的可变对象被创建**（包含指定对象的所有属性），**被插入作用域链前端**。这意味着**函数的所有局部变量都被推入第二个作用域链对象中，所以访问代价更高**。

```
	execution context
Scope chain |        |------------->Scope chain
												0    |    |--------------------------------------------------------------------------->with variable object
												1    |     |----------------------------------->Activation Object							body   |  object
												2    |     |------>global object					 this  | window								getElementById | object
																		...								 window | object							getElementByTagName | object	
																										document | object
																										add | function
																										total | undefined
```

**② `try-catch` 的 `catch` 子句**

- **具有相同功能**：`try` 发生错误进入 `catch` 块时，**异常对象被推入作用域链前端的一个可变对象中**。
- 后果同样是：`catch` 块中**函数的所有局部变量现在被放在第二个作用域链对象中**。
- **只要 `catch` 子句执行完，作用域链就返回原状态**（这一点与 `with` 不同，`with` 是块内持续）。

**优化写法**：**缩减 `catch` 子句的代码**，最好的方式是**将错误交给一个函数处理**：

```javascript
try {
}catch(ex) {
	handleError(ex);
}
```

> [!note] 为什么这样写更快
> `handleError` 是 `catch` 子句中运行的**唯一代码**，**没有局部变量访问**，因此**作用域链的临时改变不会影响代码性能**。

##### 4、动态作用域链（来源 A）

- **动态作用域**包括：`with` 表达式、`try-catch` 的 `catch` 子句，以及**包含 `eval()` 的函数**。
- **一个动态作用域只因代码运行而存在**，因为**无法通过静态分析来确定**。

```javascript
function execute(code) {
	(code);
	function subroutine(){
		return window;
	}
	var w = subroutine();
	//what value is w?
};
execute("var window={};");
```

> [!warning] 反直觉（书里最烧脑的一个例子）
> `execute()` 因为使用了 `eval()`（语料此处写作 `()`，实为 `eval()` 脱字）而看起来像动态作用域。**`w` 的值与传入的 `code` 有关**：
> - 大多数情况下 `w` 等价于**全局 `window` 对象**；
> - 但 `execute("var window={};")` 会在 `execute()` 里**创建一个局部 `window` 变量**，于是 **`w` 等价于这个局部变量而不是全局的那个**。
> **不运行这段代码，标识符 `window` 的含义不能提前确定。**

> [!note] 结论
> **一些优化的 JavaScript 引擎无法优化动态作用域** → **只有在必要的时候才建议使用它**。

#### 2.3 闭包、作用域和内存（来源 A）

> [!abstract] 本节主线
> **闭包** 的性能代价 = **激活对象无法销毁（内存）** + **作用域链变长（速度）**。

```javascript
function assignEvents(){
var id = "xdi9592";
	document.getElementById("save-btn").onclick = function(event){
		saveDocument(id);
	};
}
```

- 当 `assignEvents` 执行时，该 **DOM** 元素的**事件处理句柄可以访问内部变量 `id`，该事件处理句柄就是闭包**。**用闭包访问 `id`，必须创建一个特定作用域。**

**内存代价的机制（三步）**：

1. `assignEvents` 执行时创建一个**激活对象**，包含变量 `id` 等内容；运行环境中此时有 **Activation Object 和 Global Object** 两个对象。
2. **闭包的 `[[Scope]]` 属性包含与运行期上下文作用域链相同对象的引用**。
3. 后果：**通常一个函数的激活对象与运行期上下文一同销毁；但涉及闭包时，激活对象无法销毁，因为引用仍存在于闭包的属性中** → **闭包比非闭包函数需要更多内存**。

```
Closure
execution context
scope |  |-------------------->Scope chain
										0 |          |-------------->Activation object(clousre)
										1  |		  |-------------->Activation object(assignEvents)
										2 |		  |-------------->Global object
```

> [!note] 执行时的解析成本
> 闭包被执行时，一个运行期上下文被创建，它的作用域链与 `[[Scope]]` 中引用的**两个相同对象**被同时初始化。
> **闭包中的两个标识符 `id` 和 `saveDocument` 存在于作用域链第一个对象之后的位置**——即**要跨 1~2 层才能取到**。

> [!tip] 书里给出的止血方案
> **脚本中小心使用闭包**；**将常用作用域外的变量存入局部变量，然后直接访问局部变量**。
> （这正是 IE6/7 时代"闭包导致内存泄漏"担忧的技术根源，虽然泄漏本身另有原因——见「相关笔记」**闭包**。）

#### 2.4 对象成员（来源 A）

**背景**：JS 大多代码以面向对象形式编写，无论通过**创建自定义对象**还是使用**内置对象如 DOM 和 BOM**。对象成员包括**属性和方法**。

**结论**：**对象成员比直接量或局部变量访问速度慢**。

##### 3、Prototype 原型（来源 A）

| 要点 | 说明 |
|---|---|
| 基于原型 | JS 中的对象**基于原型**；**原型是其他对象的基础**，定义并实现一个新对象必须具有的成员，**定义了创建新对象的过程** |
| 共享 | **原型对象为所有给定类型的对象实例所共享** |
| 绑定 | 对象内部通过**一个内部属性**绑定到它的原型——**Firefox、Chrome 开放这一属性（`__proto__`），其他浏览器不允许访问** |
| 默认原型 | **任何时候创建一个内置类型的实例（如 `Object` 或 `Array`），这些实例自动拥有一个 `Object` 作为它们的原型** |

**两类成员**：

| 类型 | 说明 |
|---|---|
| **实例成员** | **直接存在于实例本身** |
| **原型成员** | **从对象原型继承** |

```javascript
var book = {
	title: "",
	publisher: "",
};
alert(boo.toString())
```

```
	book
_proto_  ------------------>book prototype
title   ""							_proto_   null
publisher ""						toString  function
										valueOf   function
										...
```

> [!warning] 原文笔误（照实标注）
> 语料中写作 `alert(boo.toString())`，变量名与上面的 `book` 不一致，应为 `alert(book.toString())`。**原样保留并标注，未替原文修改。**

**解析过程**：`toString()` 并没有在 `book` 上定义却能被调用于是——**先从对象实例开始搜索**；`book` 没有名为 `toString` 的成员 → **转向搜索原型对象**。可以访问原型所拥有的每个属性和方法。

**两个判定工具**：

```javascript
book.hasOwnProperty("title") // true
book.hasOwnProperty("toString")  // false
alert("title" in book) // true
alert("toString" in book) // true
```

| 工具 | 判定范围 |
|---|---|
| `hasOwnProperty()` | **仅实例成员** |
| `in` 操作符 | **实例成员 + 原型成员** |

##### 4、原型链（来源 A）

- **对象的原型决定了一个实例的类型**。**默认所有对象都是 `Object` 的实例**，并继承其所有方法。
- 用"**构造器**"可以创建另一类型的原型：

```javascript
function Book(title, publisher) {
	this.title = tile;
	this.publisher = publisher;
}
Book.prototype.sayTitle=function(){..}
var book1 = new Book("a", "b");
book1 instanceof Book  //true
book1 instanceof Object //true
```

```
book1
_proto_-------------------->Book.prototype
title			""						_proto_	------------------------------------------>Book.prototype.prototype(Object)
publisher   ""						constructor------------>Book									_proto_				null
									sayTitle    function		prototype							toString  function
```

> [!warning] 原文笔误（照实标注）
> 构造函数内语料写作 `this.title = tile;`，应为 `this.title = title;`。原样保留并标注。

| 要点 | 说明 |
|---|---|
| 链的形成 | `book1` 的原型 `__proto__` 是 `Book.prototype`，`Book.prototype` 的原型是 `Object` → **创建了一条原型链**，`book1` 继承它们的成员 |
| 性能结论 | **由于会搜索原型链中的对象，搜索成员变量的过程比访问直接变量或局部变量都慢** |

> [!info] 建议复习原书图表：第 2 章 - 图 2-3 / 2-4（原型链与 `instanceof`）
> 核心结论：**原型链越深，成员解析越慢**；`instanceof` 本质上就是沿原型链找 `constructor.prototype`。

#### 2.5 嵌套成员（来源 A）

- **每遇到一个点号，JavaScript 引擎就要在对象成员上执行一次解析过程** → **成员嵌套越深，访问速度越慢**（例：`window.location.href`）。
- **如果这些属性不是对象的实例属性**，那么成员解析**还要在每个点上搜索原型链** → **更慢**。

**优化前 / 优化后对照**：

```javascript
// 优化前：每比较一次都要重新解析 element1.className
function fun() {
	return element1.className == c1 || element1.className == c2;
}
```

```javascript
// 优化后：只解析一次，其余走局部变量
function fun() {
	var currentClassName = element1.className;
	return currentClassName == c1 || currentClassName == c2;
}
```

#### 2.6 总结（来源 A）

> [!note] 全章一句话（必背）
> **将经常使用的对象成员、数组项和域外变量存入局部变量中，然后访问局部变量以代替访问原始变量。**

| 场景 | 优化手段 | 原理解释 |
|---|---|---|
| 全局变量用多次 | `var doc = document` | 作用域链从 1 层降到 0 层 |
| 嵌套成员用多次 | `var cn = el.className` | 少做一次成员解析（+原型链搜索） |
| `with` / `catch` | 避免 / 委托给函数 | 避免作用域链被临时推长 |
| **闭包** 中访问外层变量 | 转存局部变量 | 避免跨 1~2 层作用域解析 |
| `eval()` | 尽量避免 | 动态作用域使引擎无法优化 |

> [!question] 自测（第 2 章）
> 1. 四种数据类型的访问成本从低到高怎么排？
> 2. 为什么局部变量比全局变量快？（答：作用域链下标 0 vs 1）
> 3. `with` 和 `catch` 改变作用域链的机制各是什么？哪个会在执行结束后自动恢复？
> 4. 为什么闭包会让激活对象无法销毁？
> 5. `hasOwnProperty` 与 `in` 的区别？
> 6. `window.location.href` 这种嵌套成员的代价由哪两部分叠加而成？

### 第 3 章 DOM 编程（来源 A）

> [!tip] 本章定位
> **全书最重要的一章，没有之一。** 核心隐喻：**DOM 和 JS 是两座岛，中间一座桥，过桥要收费。**
> 三件事：**少过桥**（3.1-3.6）→ **过了桥别触发重排重绘**（3.7-3.9）→ **别给每个孩子都配一个电话**（3.10 **事件委托**）。

#### 3.1 浏览器世界中的 DOM（来源 A）

| 要点 | 说明 |
|---|---|
| DOM 是什么 | **独立于语言**的、**用于操作 XML 和 HTML 文档的应用程序接口（API）**；浏览器中主要使用 HTML |
| 与 JS 的关系 | 尽管 DOM 与语言无关，**浏览器中的接口却是以 JavaScript 实现的**；客户端大多数脚本与文档打交道 → **DOM 成为 JS 日常行为的重要组成部分** |
| **两岛分离（关键事实）** | **浏览器通常要求 DOM 实现和 JavaScript 实现保持相互独立** |
| 实例：IE | JS 实现（**JScript**）位于 **`jscript.dll`**；DOM 实现位于另一个库 **`mshtml.dll`**。这种分离**允许其他语言受益于 `mshtml.dll` 提供的 DOM 功能和渲染功能** |
| 实例：Chrome | 使用 **WebKit 的 WebCore** 渲染页面，实现自己的 JS 引擎 **V8** |

> [!note] 核心考点（本章第一原理）
> **两种独立的接口意味着需要连接它们，会带来性能损耗。**
> **每次 ECMAScript 需要访问 DOM 时，就需要连接；操作 DOM 的次数越多，性能损耗越大。**
> 记住这个画面：**JS 岛 —— 桥（收费）—— DOM 岛**。所有优化都是"少过桥"或"一次多带点东西"。

#### 3.2 DOM 访问和修改（来源 A）

- **访问 DOM 元素会消耗建立连接的性能**；**修改元素费用更贵，因为它导致页面重绘**。
- **最坏情况**：**使用循环执行此操作，特别是在 HTML 集合中使用循环**。

**反例（15000 次循环，每次访问 DOM 两次）**：

```javascript
for (var count=0 ; count < 15000 ; count++) {
	document.getElementById('here').innerHTML += 'a';
}
```

> [!note] 量化对照（背下来）
> 上面这段代码**每次循环都对 DOM 元素访问两次：一次读取 `innerHTML` 属性，另一次写入** → 共 **30000 次过桥**。
> 优化后只在循环结束时写入一次 → **2 次过桥**。

**优化版**：

```javascript
var content = "";
for (var count=0 ; count < 15000 ; count++) {
	content += 'a';
}
document.getElementById('here').innerHTML += content;
```

> [!warning] 核心结论
> **访问 DOM 越多，代码执行速度越慢。**（语料原文"代码指向速度"应为"执行速度"）

#### 3.3 `innerHTML` 与 DOM 方法比较（来源 A）

**问题**：更新页面时，用**虽不被标准支持的 `innerHTML`** 更好，还是纯 DOM 方法 `document.createElement()` 更好？

| 对比项 | `innerHTML` | `document.createElement()` 等纯 DOM 方法 |
|---|---|---|
| 标准性 | **不被标准支持**（当时） | 标准 DOM 方法 |
| 老式浏览器 | **更快** | 较慢 |
| 新浏览器 | 较慢 | **更快** |
| 总体性能差别 | **差别不大** | **差别不大** |

> [!note] 书里的结论
> **性能差别不大……大多数情况使用 `innerHTML`。**
> 考点是"**不要因为听说 `innerHTML` 快就无脑用，也不要因为听说 DOM 方法'标准'就无脑用——差距很小，按可读性选**"。

#### 3.4 节点克隆（来源 A）

- 另一种更新页面的方法是**克隆已有 DOM 元素 `element.cloneNode()`**，而不是新建 `document.createElement()`。
- **在大多数浏览器中，克隆节点更高效，但提高不是很多。**

```javascript
var otr = document.createEleemnt('tr');
var tr;
for (var i=0 ; i<100000 ; i++) {
	// true表示克隆所有后代
	tr = otr.cloneNode(false);
}
```

> [!warning] 原文笔误/矛盾（照实标注，不替原文圆过去）
> ① 语料写作 `document.createEleemnt('tr')`，正确拼写应为 **`document.createElement('tr')`**。
> ② 注释写"**`true` 表示克隆所有后代**"，但代码中实际传的是 **`false`**（`false` 表示**只克隆节点自身，不克隆后代**）。**注释与代码矛盾，此处显式标注。**

#### 3.5 HTML 集合（来源 A）

> [!abstract] 本节主线
> **HTML 集合是"活的（live）"** —— 它不是快照，而是**每次访问都在重新查询文档**。这是 DOM 章最大的性能陷阱。

**定义**：**HTML 集合是存放 DOM 节点引用的类数组对象。**

**返回集合的函数/属性**：

```javascript
document.getElementsByName();
document.getElementsByClassName();
document.getElementsByTagName_r();
```

```javascript
document.images // 页面中所有<img>元素
document.links // 页面中所有<a>元素
```

| 特性 | 说明 |
|---|---|
| 类型 | 返回 **`HTMLCollection`** 对象，是一种**类似数组的列表** |
| **不是数组** | **没有 `slice()` 或 `push()` 等方法** |
| 有 `length` | 提供 `length` 属性，可以像数组一样用下标访问（`document.images[1]` 返回第二个元素） |
| **活的** | **当底层文档更新时，它们将自动更新** |

> [!warning] 致命点
> **HTML 集合实际上是在查询文档，当更新信息时，每次都要重复执行这种查询操作。** 例如**读取集合中元素的数目（`.length`）**——**这比较低效**。

##### 4、昂贵的集合（来源 A）

**死循环示例（极其经典）**：

```javascript
var alldivs = document.getElementsByTagName_r('div');
for (var i = 0; i < alldivs.length; i++) {
	document.body.appendChild(document.createElement('div'))
}
```

> [!warning] 这是**死循环**
> 本意是"倍增页面中的 `div`"，遍历现有 `div` 并每次创建一个新的附加到 `body` 上。
> **因为 `alldivs` 是活的，每 `append` 一个，`length` 就 +1，循环永远结束不了。**
> 附带结论：**不建议用集合的 `length` 作为循环判断条件——访问集合的 `length` 比数组还慢，因为每次都要重新查询。**

**优化①：缓存 length**

```javascript
var coll = document.getElementsByTagName_r('div'),
len = coll.length;
for (var count = 0; count < len; count++) {
}
```

**优化②（更好）：缓存 length + 把集合拷进数组，遍历数组**

```javascript
function toArray(coll) {
	for (var i = 0, a = [], len = coll.length; i < len; i++) {
		a[i] = coll[i];
	}
	return a;
}
```

##### 5、访问集合元素时使用局部变量（来源 A）

**规则**：对于任何类型的 DOM 访问，**如果同一个 DOM 属性或方法被访问一次以上，最好使用一个局部变量缓存此 DOM 成员**。遍历集合时：**① 先将集合引用存入局部变量；② 在循环外缓存 `length`；③ 循环体内若多次访问同一个集合元素，也用局部变量缓存它。**

```javascript
// fastest
function collectionNodesLocal() {
	var coll = document.getElementsByTagName_r('div'),
	len = coll.length,
	name = '',
	el = null;
	for (var count = 0; count < len; count++) {
		el = coll[count];
		name = el.nodeName;
		name = el.nodeType;
		name = el.tagName;
	}
	return name;
};
```

#### 3.6 DOM 漫谈（来源 A）

> [!tip] 本节主旨
> DOM API 提供多种访问文档结构特定部分的方法，**在多种可行方法之间选择时，应针对特定操作选择最有效的 API**。

##### 2、抓取 DOM（来源 A）

**两种非递归遍历子节点的方法**：

```javascript
// 获取这个元素的第一个子节点，然后遍历该子节点的所有兄弟节点
function testNextSibling() {
	var el = document.getElementById('mydiv'),
	ch = el.firstChild,
	name = '';
	do {
		name = ch.nodeName;
	} while (ch = ch.nextSibling);
	return name;
};
```

```javascript
// 直接变量该元素的所有子节点
function testChildNodes() {
	var el = document.getElementById('mydiv'),
	ch = el.childNodes,
	len = ch.length,
	name = '';
	for (var count = 0; count < len; count++) {
		name = ch[count].nodeName;
	}
	return name;
};
```

> [!note] 实测结论（原样保留）
> **在 IE 上 `nextSibling` 比 `childNodes` 效率高，其他浏览器差不多。**

##### 3、元素节点（来源 A）

**问题**：`childNodes`、`firstChild`、`nextSibling` **不区分元素节点和其他类型节点**（如**注释节点和文本节点**）。一般只有元素需要被访问，但**在循环中做类型检查、过滤非元素节点，这些检查都是不必要的 DOM 操作**。

**解法**：**现代浏览器提供了只返回元素节点的 API，比在 JavaScript 中过滤更快。**

| **只表示元素节点（HTML 标签）** | **表示所有节点** |
|---|---|
| `children` | `childNodes` |
| `childElementCount` | `childNodes.length` |
| `firstElementChild` | `firstChild` |
| `lastElementChild` | `lastChild` |
| `nextElementSibling` | `nextSibling` |
| `previousElementSibling` | `previousSibling` |

> [!note] 兼容性与性能双结论
> - **IE6、7、8 只支持 `children`**；**其他浏览器所有属性都支持**。
> - **遍历 `children` 比遍历 `childNodes` 更快，因为集合项更少**——**HTML 源码中的空格实际上是文本节点，它们不包含在 `children` 中，但包含在 `childNodes` 中**。

> [!warning] 原文笔误（照实标注）
> 语料表格与正文中多次写作 `nextSlibing` / `nextElementSlibing` / `previousElementSlibing`，正确拼写应为 **`nextSibling` / `nextElementSibling` / `previousElementSibling`**。原样保留并标注。

##### 4、选择器 API（来源 A）

**背景**：识别 DOM 元素时常需要精细控制，不仅用 `getElementById()` 之类；**结合这些函数调用并迭代它们返回的节点来获取所需元素，这种方式效率太低**。

```javascript
var elements = document.querySelectorAll('#menu a');
```

| 要点 | 说明 |
|---|---|
| 返回值 | 接收一个 **CSS 选择器字符串**参数，返回一个 **`NodeList`**（符合条件的节点构成的类数组对象） |
| **关键差异** | **此函数不返回 HTML 集合** → **底层文档更新时不会自动更新** → **避免了活集合的潜在问题** |
| 性能 | **比使用 JavaScript 和 DOM 迭代并缩小元素列表更快** |
| 联合查询 | `var errs = document.querySelectorAll('div.warning, div.notice');` —— 一次拿到两类节点；不用它就得**迭代 div 元素并过滤** |

- **`querySelector()`**：**只返回符合查询条件的第一个节点**。
- **作用域**：这两个函数**都是 DOM 节点的属性**——`document.querySelector(".myclass")` 查整个文档；`elref.querySelector('.myclass')` 在子树中查询（`elref` 是 DOM 元素引用）。

#### 3.7 重绘和重排版（来源 A）

> [!abstract] 本节主线
> 术语先分清：**重排（reflow / 重排版）= 重新计算几何属性**；**重绘（repaint）= 重新画像素**。
> **重排一定触发重绘，重绘不一定触发重排。二者负担都很重，尽量避免。**

**第一步：浏览器建两棵树**

当浏览器下载完所有页面 HTML 标记、JavaScript、CSS、图片之后，它解析文件并创建**两个内部数据结构**：

1. **一棵 DOM 树** —— 表示**页面结构**
2. **一棵渲染树** —— 表示 **DOM 节点如何显示**

| 要点 | 说明 |
|---|---|
| 渲染树节点 | **为每个需要显示的 DOM 树节点存放至少一个节点**；**隐藏的 DOM 元素在渲染树中没有对应节点** |
| 框 / 盒 | 渲染树上的节点称为**框（frame）或盒（box）**，符合 CSS 模型定义——**将页面元素看做一个具有填充、边距、边框和位置的盒** |
| 显示时机 | **一旦 DOM 树和渲染树构造完成，浏览器就可以显示页面上的元素了** |

**重排版的触发**：**当 DOM 改变影响到元素的几何属性（宽和高）**——例如**改变了边框宽度，或在段落中添加文字**（**只改变背景颜色不会**）——会发生一系列后续动作：

1. 浏览器**重新计算几何属性**，且**其他元素的几何属性也将受到影响**
2. 浏览器**使渲染树上受到影响的部分失效，然后重构渲染树** → 这就是**重排版（reflow）**
3. **重排版完成时，浏览器会重新绘制受到影响的部分** → **重绘（repaint）**

##### 5、重排版何时发生（来源 A，必背清单）

1. **添加或删除可见的 DOM 元素**
2. **元素位置改变**
3. **元素尺寸改变**（因为**边距、填充、边框宽度、宽度、高度**等属性改变）
4. **内容改变**，如**图片被另一个尺寸的图片代替**
5. **最初的页面渲染**
6. **浏览器窗口改变尺寸**

> [!note] 影响范围
> **根据改变的性质，渲染树上或大或小的一部分需要重新计算**；**某些改变可能导致重排版整个页面**——例如**当一个滚动条出现**。

##### 6、查询并刷新渲染树（来源 A）

**浏览器的优化**：因为计算量与每次重排有关，**大多数浏览器通过「队列化修改 + 批量显示」来优化重排版过程**。

**但有些操作会强迫队列刷新并立即应用**——**获取布局信息的操作会导致刷新队列的动作**。这些方法/属性是：

```
offsetTop, offsetLeft, offsetWidth, offsetHeight
scrollTop, scrollLeft, scrollWidth, scrollHeight
clientTop, clientLeft, clientWidth, clientHeight
getComputedStyle()
```

> [!warning] 易错点（第 3 章最容易踩的坑）
> **因为布局信息由这些属性和方法返回最新的数据，所以浏览器不得不运行渲染队列中待改变的项目并重排版，以返回正确的值。**
> **任何一个访问都会强制刷新队列，**即使你正在获取的**是最近未发生改变的、或者与最新改变无关的布局信息**。**在改变风格时最好不要使用上面的属性。**

**对照实验（原书经典）**：

```javascript
var computed,
tmp = '',
bodystyle = document.body.style;
if (document.body.currentStyle) { // IE, Opera
	computed = document.body.currentStyle;
} else { // W3C
	computed = document.defaultView.getComputedStyle(document.body, '');
}
// bodystyle的前景色改变了三次，每次改变后，都获取computed stlye的一个属性，这些属性和颜色无关，然而浏览器需要刷新并重新渲染，因为computed风格被查询
bodystyle.color = 'red';
tmp = computed.backgroundColor;
bodystyle.color = 'white';
tmp = computed.backgroundImage;
bodystyle.color = 'green';
tmp = computed.backgroundAttachment;
```

**优化后（把查询搬到末尾）**：

```javascript
bodystyle.color = 'red';
bodystyle.color = 'white';
bodystyle.color = 'green';
tmp = computed.backgroundColor;
tmp = computed.backgroundImage;
tmp = computed.backgroundAttachment;
```

> [!note] 结论
> **通过延迟访问避免重排版。**
> 提高程序响应速度的好策略是**减少此类操作发生的机会**；**为减少发生次数，应将多个 DOM 和风格改变合并到一个批次中一次性执行**。

##### 7、改变风格（来源 A）

**问题代码**：

```javascript
var el = document.getElementById('mydiv');
el.style.borderLeft = '1px';
el.style.borderRight = '2px';
el.style.padding = '5px';
```

- **改变三个属性，每次改变都影响到元素的几何属性 → 导致浏览器重排了三次**。
- **大多数浏览器可以自动优化这种情况，保证只有一次重排；老式浏览器不行。**
- **如果其他代码在运行该代码时查询布局信息，将导致三次重排发生。**

**优化方法一：`cssText` 一次改完**

```javascript
var el = document.getElementById('mydiv');
// 覆盖当前css
el.style.cssText = 'border-left: 1px; border-right: 2px; padding: 5px'
// 这种写法是追加css
el.style.cssText += '; border-left: 1px;';
```

**优化方法二：改 CSS 类名而不是改内联代码**

> [!tip] 适用条件
> 这种方法**适用于那些风格不依赖于运行逻辑、不需要计算的情况**。

##### 8、批量修改 DOM（来源 A）

**三步法（把 N 次重排压缩成 2 次）**：

1. **从文档中摘除该元素**（第 1 次重排）
2. **对其应用多重改变**（0 次重排）
3. **将元素带回文档**（第 2 次重排）

> [!note] 量化对照
> **此过程在 a 和 c 上引发重排，共两次；如果不使用，则 b 步骤每次都会重排（N 次）。**

**三种"摘除"方法**：

| 方法 | 做法 |
|---|---|
| a. 隐藏元素 | **隐藏元素 → 进行修改 → 再显示它** |
| b. 文档片段 | **使用文档片段在已存在 DOM 之外创建一个子树，然后将它拷贝到文档中** |
| c. 拷贝副本 | **将原始元素拷贝到一个脱离文档的节点中，修改副本，然后覆盖原始元素** |

**待优化的 HTML**：

```html
<ul id="mylist">
	<li><a href="http://phpied.com">Stoyan</a></li>
	<li><a href="http://julienlecomte.com">Julien</a></li>
</ul>
```

```javascript
// 使用下面的方法，会导致data队列上每个条目新追加到DOM树都重排
function appendDataToElement(appendToElement, data) {
var a, li;
	for (var i = 0, max = data.length; i < max; i++) {
		a = document.createElement('a');
		a.href = data[i].url;
		a.appendChild(document.createTextNode(data[i].name));
		li = document.createElement('li');
		li.appendChild(a);
		appendToElement.appendChild(li);
	}
};
```

**优化方法一：改 `display` 临时移除**

```javascript
var ul = document.getElementById('mylist');
ul.style.display = 'none';
appendDataToElement(ul, data);
ul.style.display = 'block';
```

**优化方法二（推荐）：文档片段 `DocumentFragment`**

```javascript
var fragment = document.createDocumentFragment();
appendDataToElement(fragment, data);
document.getElementById('mylist').appendChild(fragment);
```

> [!note] 为什么最优
> **文档片段是一个轻量级的 `document` 对象；实际添加的是文档片段的子节点群，而不是它自己。**
> **下面的代码只引发一次重排版。**
> **推荐方法二，因为它涉及最少数量的 DOM 操作和重排版。**

**优化方法三：克隆副本再覆盖**

```javascript
var old = document.getElementById('mylist');
var clone = old.cloneNode(true);
appendDataToElement(clone, data);
old.parentNode.replaceChild(clone, old);
```

> [!info] 建议复习原书图表：第 3 章 - DOM 树 / 渲染树双树结构图
> 核心结论：**DOM 树管"有什么"，渲染树管"长什么样"**；**隐藏元素不进渲染树**，所以"display:none 后再改"能省重排——**改完再显示时才第一次建框**。

#### 3.8 布局缓冲信息（来源 A）

**机制**：浏览器将修改放入队列；**当查询布局信息（如偏移量、滚动条位置）时，浏览器刷新队列并执行所有修改操作，以返回最新值**。

**低效写法（动画场景）**：

```javascript
myElement.style.left = 1 + myElement.offsetLeft + 'px';
myElement.style.top = 1 + myElement.offsetTop + 'px';
if (myElement.offsetLeft >= 500) {
	stopAnimation();
}
```

> [!warning] 问题
> **每次元素移动，代码都查询偏移量，导致浏览器刷新渲染队列，效率低。**（一次循环里刷新了 3 次）

**优化写法**：**获取起始值并存入局部变量 `var current = myElement.offsetLeft;`，然后使用 `current` 参与计算**

```javascript
current++
myElement.style.left = current + 'px';
myElement.style.top = current + 'px';
if (current >= 500) {
stopAnimation();
}
```

> [!tip] 通行规则
> **尽量减少布局信息的查询次数；查询时将它赋给局部变量，并用局部变量参与计算。**

#### 3.9 将元素提出动画流（来源 A）

**场景**：展开/折叠动画——**区域扩大的几何动画，将页面其他部分推向下方**。

**问题**：**当页面顶部动画推移了差不多整个页面时，将引发巨大的重排版操作，导致卡顿——渲染树大多数节点需要重新计算**。

**三步解法**：

1. **使用绝对坐标定位页面动画的元素，使它位于页面布局流之外**
2. **启动元素动画**——当它扩大时，**它临时覆盖部分页面**。这是**一个重绘过程，只影响一小部分**，避免重排版重绘一大块页面。**此时其他元素坐标没改变，只是被覆盖**
3. **动画结束时重新定位**，从而**只一次下移文档其他元素的位置**——**界面"跳"了一下**

> [!note] 权衡
> 用"结束时跳一下"换"过程中不卡"。**动画里宁可跳一下，也不能每一帧都全页重排。**

#### 3.10 事件托管（事件委托，来源 A）

> [!abstract] 本节主线
> **100 个子元素挂 100 个句柄 → 改成父元素挂 1 个。** 这就是 **事件委托**（event delegation / 事件托管）。

**动机（为什么逐个挂句柄不好）**：

| 代价 | 说明 |
|---|---|
| 连接代价 | **连接每个句柄都是有代价的**，无论形式上加重负担（更多代码）还是运行期 |
| 时机糟糕 | **事件连接过程都发生在 `onload` 事件中**，对任何一个网页来说**这一般是一个繁忙的时间段** |
| 内存 | **需要保存句柄，占用内存** |
| **浪费** | **某些句柄不一定会被用到** |

**原理**：**事件注册冒泡，总能被父元素捕获**。采用事件托管后，**只需要在一个包装元素上挂接一个句柄，用于处理子元素发生的所有事件**。

**事件三阶段（标准）**：

1. **捕获**
2. **到达目标**
3. **冒泡**

> [!note] 兼容性
> **IE 不支持捕获，但实现托管技术，冒泡就够了。**

**示例结构**：

```html
<html>
	<head>
	</head>
	<body>
		<div>
			<ul id="menu">
				<li>
					<a href="menu.html">menu #1</a>
				</li>
			</ul>
		</div>
</html>
```

**冒泡路径**：点击 `menu #1` → 事件**首先被 `<a>` 接收** → 沿 DOM 树冒泡，被 `<li>` 接收 → 然后 `<ul>` → **一直到达文档的顶层，甚至 `window`**。

```javascript
// 监听事件
document.getElementById('menu').onclick = function(e) {
	// x-browser target
	e = e || window.event;
	var target = e.target || e.srcElement;
	var pageid, hrefparts;
	 // 找出感兴趣元素
	// exit the function on non-link clicks
	if (target.nodeName !== 'A') {
		return;
	}
	// figure out page ID from the link
	hrefparts = target.href.split('/');
	pageid = hrefparts[hrefparts.length - 1];
	pageid = pageid.replace('.html', '');
	// update the page
	ajaxRequest('xhr.php?page=' + id, updatePageContents);
	// x-browser prevent default action and cancel bubbling
	if (typeof e.preventDefault === 'function') {
		e.preventDefault();
		e.stopPropagation();
	} else {
		e.returnValue = false;
		e.cancelBubble = true;
	}
};
```

| 要点 | 说明 |
|---|---|
| 跨浏览器事件对象 | `e = e \|\| window.event` |
| 跨浏览器 target | `var target = e.target \|\| e.srcElement` |
| 过滤非目标元素 | `if (target.nodeName !== 'A') return;` |
| 阻止默认 + 取消冒泡（W3C） | `e.preventDefault(); e.stopPropagation();` |
| 阻止默认 + 取消冒泡（IE） | `e.returnValue = false; e.cancelBubble = true;` |

> [!warning] 原文笔误（照实标注）
> 代码倒数处使用 `ajaxRequest('xhr.php?page=' + id, ...)`，但上面声明并赋值的变量名为 **`pageid`**，语料中未定义 `id`。正确应为 **`pageid`**。原样保留并标注。

> [!question] 自测（第 3 章）
> 1. 为什么访问 DOM 比访问 JS 对象慢？（答：两套独立实现，中间要"连接"）
> 2. 15000 次 `innerHTML +=` 循环有多少次过桥？优化后呢？（答：30000 → 2）
> 3. HTML 集合为什么是"昂贵"的？举例说明死循环是怎么产生的。
> 4. `children` 与 `childNodes` 差在哪？为什么 `children` 遍历更快？
> 5. `querySelectorAll` 返回的是 `NodeList` 还是 `HTMLCollection`？差别是什么？
> 6. 哪些属性/方法会强制刷新渲染队列？（答：offset*/scroll*/client*/getComputedStyle）
> 7. 批量修改 DOM 的三步法？为什么文档片段方案最优？
> 8. 事件三阶段是什么？IE 不支持哪一个？托管技术靠哪一阶段？

### 第 4 章 算法和流程控制（来源 A）

> [!tip] 本章定位
> **性能损失与组织代码的方式有关**——**代码量少不一定运行速度快，代码量多也不一定运行速度慢**。（本章开篇第一句，也是全章总纲）
> 四条主线：**循环（4.1-4.3）→ 条件（4.4-4.5）→ 递归（4.6-4.7）→ 制表（4.8）**。

#### 4.1 Loops 循环（来源 A）

##### 1、循环的类型（来源 A）

**① 标准 `for`** —— **大概是最常用的 JavaScript 循环结构**，由**四部分组成**：**初始化体、前测条件、后执行体、循环体**。

```javascript
for (var i=0 ; i<10 ; i++) {
}
```

**② `while`** —— **前测循环**：由**前测条件 + 循环体**构成，**没有初始化体和后执行体**（需自己在循环外初始化、循环内自增）。

```javascript
var i=0
while (i<10) {
	i++;
}
```

**③ `do-while`** —— **后测循环**：由**循环体 + 后测条件**构成。**循环体至少运行一次**。

```javascript
var i=0;
do {
}while (i++<10)
```

**④ `for-in`** —— **可以枚举任何对象的命名属性**。

```javascript
for (var prop in object) {}
```

| 要点 | 说明 |
|---|---|
| 每次循环 | **属性变量都被填充以对象属性的名字（一个字符串）**，直到所有对象属性遍历完成才返回 |
| 枚举范围 | **返回的属性包括对象的实例属性和它从原型链继承而来的属性** |

#### 4.2 循环性能（来源 A）

##### 1、`for-in` 最慢（来源 A）

> [!note] 核心结论
> **`for-in` 最慢，因为每次迭代要搜索实例或原型的属性。**
> **除非需要对数目不详的对象属性进行操作，否则避免使用 `for-in` 循环。**
> **如果遍历已知的循环列表，其他循环更快。**

**替代写法（已知属性名列表时）**：

```javascript
var props = ["prop1", "prop2"], i=0;
while (i < props.length) {
	process(object[props[i]]);
}
```

##### 2、减少迭代工作量（来源 A）

**优化第一步：减少对象成员和数组项查找的次数**（缓存 `length`）

原始三种写法：

```javascript
for (var i=0 ; i<items.length ; i++) {
	process(item[i]);
}

var j = 0;
while (j <= items.length) {
	process(items[j++]);
}

var k=0;
do {
	process(items[k++]);
} while (k < items.length)
```

优化后（把 `items.length` 缓存进局部变量）：

```javascript
for (var i=0, len=items.length; i < len; i++){
process(items[i]);
}

var j=0,
count = items.length;
while (j < count){
process(items[j++]]);
}

var k=0,
num = items.length;
do {
process(items[k++]);
} while (k < num);
```

**优化第二步：倒序**（从最后一个开始，直到第一个）

```javascript
for (var i=items.length; i--; ){
process(items[i]);
}

var j = items.length;
while (j--){
process(items[j]]);
}

var k = items.length-1;
do {
process(items[k]);
} while (k--);
```

> [!note] 倒序为什么快（原书解释，必背）
> **控制条件简单地与 0 比较，不与 `length` 比较**；**任何非零数字自动强制转换为 `true`，而 0 等同于 `false`**。
> **控制条件的比较次数从 2 次（迭代少于总数吗？它等于 true 吗？）减少到 1 次（它等于 true 吗？）**。

##### 3、减少迭代次数：达夫设备（Duff's Device，来源 A）

**定义**：**一个循环体展开技术，在一次迭代中实际上执行了多次迭代操作。**

```javascript
var iterations = Math.floor(items.length / 8),
startAt = items.length % 8,
i = 0;
do {
	switch(startAt){
		case 0: process(items[i++]);
		case 7: process(items[i++]);
		case 6: process(items[i++]);
		case 5: process(items[i++]);
		case 4: process(items[i++]);
		case 3: process(items[i++]);
		case 2: process(items[i++]);
		case 1: process(items[i++]);
	}
startAt = 0;
} while (--iterations);
```

**运行机制（原书例子）**：**每次循环最多可以调用 8 次 `process` 函数，循环迭代次数为元素总数除以 8**。总数不一定是 8 的倍数，所以 **`startAt` 变量存放余数，指出第一次循环中应当执行多少次 `process()`**。

> [!info] 数值例子（原样保留）
> **比方 12 次循环，第一次会 4 次，第二次 8 次，用 2 次循环代替了 12 次循环。**

**更优化的方法（去掉 `switch`）**：

```javascript
var i = items.length % 8;
while(i){
	process(items[i--]);
}
i = Math.floor(items.length / 8);
while(i){
	process(items[i--]);
	process(items[i--]);
	process(items[i--]);
	process(items[i--]);
	process(items[i--]);
	process(items[i--]);
	process(items[i--]);
	process(items[i--]);
}
```

> [!note] 性能数据（原样保留，必背）
> **去掉了循环体中的 switch 表达式，更快。**
> **如果循环少于 1000 次（语料此处表述不完整，疑有缺字）——例如迭代 500000 次迭代中，运行时间比普通循环减少到 70%。**
> 即：**50 万次迭代场景，Duff's Device 耗时约为普通循环的 70%（提速约 30%）。**

> [!warning] 语料缺失标注
> 原句"**如果循环少于1000次。例如迭代500000次迭代中**"语义不完整（前半句结论缺失）。**照抄原文并标注，未作脑补。**

#### 4.3 基于函数的迭代（来源 A）

- **`forEach()` 用于遍历本地数组，并在每个成员上执行一个函数**：

```javascript
items.forEach(function(value, index, array) {
	process(value);
});
```

| 要点 | 说明 |
|---|---|
| 原生支持 | **在 Firefox、Chrome、Safari 是原生函数**；**大部分 JS 框架都有等价实现** |
| **性能结论** | **它比基于循环的要慢**——**每个数组项要关联额外的函数调用，这是造成速度慢的原因** |

> [!warning] 易错点：这里和第 2 章不矛盾吗？
> 不矛盾。第 2 章说"用局部变量替换域外变量"是**降维打击**（省掉作用域链搜索）；
> 本章说 `forEach` 的**每次迭代多一次函数调用**（要建新的执行上下文 + 激活对象）。
> **取舍**：`forEach` 可读性更好，性能略差——**数据量小用 `forEach`，热路径用 `for`**。

#### 4.4 条件表达式（来源 A）

##### 1、`if-else` 与 `switch` 比较（来源 A）

| 结论 | 说明 |
|---|---|
| **当条件数量较大，倾向于 `switch`** | — |
| **大多数情况下 `switch` 速度更快** | **但只有当条件数目很大时才会展现** |

> [!note] 言下之意
> 条件少（2-3 个）时两者差别可忽略，**按可读性选**；条件多时 `switch` 胜出（多数引擎会用跳转表）。

##### 2、优化 `if-else`（来源 A）

**手段一：将最常见的条件放在首位。**

**手段二：把长串 `if-else` 组织成嵌套的 `if-else`（二分化）。**

**问题代码（长串，最坏 10 次判断）**：

```javascript
if (value == 0){
return result0;
} else if (value == 1){
return result1;
} else if (value == 2){
return result2;
} else if (value == 3){
return result3;
} else if (value == 4){
return result4;
} else if (value == 5){
return result5;
} else if (value == 6){
return result6;
} else if (value == 7){
return result7;
} else if (value == 8){
return result8;
} else if (value == 9){
return result9;
} else {
return result10;
}
```

> [!note] 量化分析（原样保留）
> **所计算的最大数目是 10**；**假设 `value` 在 0~10 之间平均分布，那么会增加平均运行时间。**

**优化后（嵌套 / 二分）**：

```javascript
if (value < 6){
	if (value < 3) {
		if (value == 0){
			return result0;
		} else if (value == 1){
			return result1;
		} else {
			return result2;
		}
	} else {
		if (value == 3){
			return result3;
		} else if (value == 4){
			return result4;
		} else {
			return result5;
		}
	}
} else {
	if (value < 8){
		if (value == 6){
			return result6;
		} else {
			return result7;
		}
	} else {
		if (value == 8){
			return result8;
		} else if (value == 9){
			return result9;
		} else {
			return result10;
		}
	}
}
```

> [!note] 核心结论（必背）
> **每次抵达正确分支最多判断四个条件**——**它使用二分搜索法将值域分成一系列区间，然后逐步缩小范围**。
> **此方法适用于连续值；离散值用 `switch` 更合适。**

#### 4.5 查表法（来源 A）

- **当有大量离散值需要测试时，`if-else` 或 `switch` 都比查表法慢**。
- **在 JS 中，查表法可使用数组或普通对象实现**。

```javascript
var results = [result0, result1, result2, result3, result4, result5, result6, result7, result8, result9, result10]
return results[value];
```

| 优势 | 说明 |
|---|---|
| **没有条件判断** | **当候选值数量增加时，没有性能开销** |

> [!info] 建议复习原书图表：第 4 章 - `if-else` / `switch` / 查表法 三种方式随条件数增长的性能曲线
> 核心结论：**条件数少时三者接近；条件数大时查表法几乎是一条平线（O(1)），`if-else` 线性增长（O(n)），`switch` 介于两者之间。**

#### 4.6 递归（来源 A）

##### 1、调用栈限制（来源 A）

**当栈溢出时，可以使用 `try-catch` 捕获**：

```javascript
try {
	recurse();
} catch (ex) {
	
}
```

#### 4.7 递归模式（来源 A）

**当陷入调用栈尺寸限制时，第一步应该定位代码中的递归实例**。两个递归模式值得注意：

| 模式 | 结构 | 定位难度 |
|---|---|---|
| **直接递归**（如 `factorial()`） | `function recurse() { recurse(); } recurse();` —— **一个函数调用自身** | **当发生错误时，这种模式比较容易定位** |
| **相互递归（间接递归）** | `function first() { second(); } function second() { first(); } first();` | 难定位 |

```javascript
function first() {
	second();
}
function second() {
	first();
}
first();
```

> [!warning] 关键
> 排查栈溢出时，**需要找到终止条件**——相互递归的终止条件分散在两个函数里，最容易漏。

#### 4.8 制表（Memoization，来源 A）

> [!abstract] 本节主旨
> **减少工作量是最好的性能优化技术。代码所做的事越少，性能越高。**
> **多次执行相同的任务也在浪费时间——制表即缓存结果，避免重复。**

**问题代码**：

```javascript
var fact6 = factorial(6);
var fact5 = factorial(5);
var fact4 = factorial(4);
```

> [!note] 量化（原样保留，必背）
> **上述代码 `factorial` 被调用 18 次。**
> 因为 **6 的阶乘 = 6 × 5 的阶乘，5 的阶乘 = 5 × 4 的阶乘** → **4 的阶乘被计算了三次，5 的两次**。

**改写：保存并重利用结果**

```javascript
function memfactorial(n){
	if (!memfactorial.cache){
		memfactorial.cache = {
			"0": 1,
			"1": 1
		};
	}
	if (!memfactorial.cache.hasOwnProperty(n)){
		memfactorial.cache[n] = n * memfactorial (n-1);
	}
	return memfactorial.cache[n];
}
```

**机制**：**预置了两个最简单的阶乘：0 和 1。在计算阶乘之前，首先检查缓存中是否已经存在相应的计算结果；如果没有则说明是第一次计算，计算完成后缓存结果。**

**通用版 `memoize()`**：

```javascript
function memoize(fundamental, cache){
	cache = cache || {};
	var shell = function(arg) {
		if (!cache.hasOwnProperty(arg)){
			cache[arg] = fundamental(arg);
		}
		return cache[arg];
	};
	return shell;
}
```

| 要点 | 说明 |
|---|---|
| 参数 | **接收两个参数：一个是用来制表的函数，另一个是缓存对象** |
| 预设缓存 | `var f = memoize(factorial, {"0":1, "1": 1});` |
| 否则 | **创建一个新的缓存对象** |
| 外壳函数 | **创建一个外壳函数将原始函数封装，确保只有当一个此前没有被计算过的值传入时才真正进行计算** |

> [!question] 自测（第 4 章）
> 1. 四种循环类型分别由哪几部分构成？哪种循环体至少执行一次？
> 2. 为什么 `for-in` 最慢？什么情况下不得不用它？
> 3. 倒序循环为什么更快？（答：控制条件与 0 比较，比较次数 2 → 1）
> 4. Duff's Device 的原理？50 万次迭代时耗时约为普通循环的百分之多少？
> 5. `forEach` 为什么比 `for` 慢？
> 6. `if-else` 二分化的收益？（答：最多判断 4 个条件而非 10 个）
> 7. 查表法相对 `if-else` 的复杂度优势？
> 8. 直接递归 vs 相互递归，哪个更难定位栈溢出？
> 9. `factorial(6)/(5)/(4)` 连算，未制表时共调用多少次？

### 第 5 章 字符串和正则表达式（来源 A）

> [!tip] 本章定位
> 两件事：**字符串怎么拼最快**（答案随浏览器而变，IE 是异类）；**正则为什么会慢**（答案只有一个：**回溯**）。
> 本章是全书**最短**但**结论最反直觉**的一章。

> [!warning] 语料体量说明
> 本章语料仅约 2.8k 字符，明显**短于其他章**（第 3 章 10.8k、第 7 章 12.1k），**疑为节选/摘录而非全章**。笔记按语料实际内容展开，**不伪造缺失部分**。

#### 5.1 字符串连接（来源 A）

**问题**：**通过循环向字符串末尾不断添加内容来创建一个字符串，此类处理在一些浏览器上表现糟糕。**

##### 2、使用字符串连接函数（来源 A）

```javascript
array.join()  str =["a","b","c"].join("");
string.concat()  str="a"; str=str.concat("b", "c");
```

##### 3、加（`+`）和加等于（`+=`）操作（来源 A）

- **浏览器对其优化得很好。**

**例子：`str += "one" + "two";` 在浏览器中的过程**

| 步骤 | 动作 |
|---|---|
| a | **内存中创建了一个临时字符串** |
| b | **临时字符串的值被赋予 `"onetwo"`** |
| c | **临时字符串与 `str` 的值进行连接** |
| d | **结果赋予 `str`** |

**优化写法（拆成两个离散表达式，避免 a、b 两步）**：

```javascript
str += "one";
str += "two";
```

> [!note] 性能数据（原样保留，必背）
> **通过两个离散表达式直接将内容附加在 `str` 上，避免了临时字符串（上面列表中的 a 和 b）——大多数浏览器上这样做可加快 10%~40%。**

**可简化为一行**：

```javascript
str = str + "one" + "two";
```

> [!note] 为什么这样有效（内存分配机制，原书核心解释）
> **因为赋值表达式开头以 `str` 为基础，一次追加一个字符串，从左至右依次连接。**
> **如果改变连接顺序（`str = "one" + str + "two"`），会失去这种优化。**
> 原因：**这与浏览器合并字符串时分配内存的方法有关**——**除 IE 外，浏览器尝试扩展表达式左端字符串的内存，然后简单地将第二个字符串拷贝到它的尾部**。
> **如果在一个循环中，基本字符串位于最左端，可以避免多次复制一个越来越大的基本字符串。**

> [!warning] IE 是异类（必背）
> **这些计算不适用于 IE，IE8 上甚至比 IE7 的早期版本更慢。**
> IE8 的机制：**连接字符串只是记录下构成新字符串的各部分字符串的引用**，**在最后时刻（当真正使用连接字符串时），各部分字符串才逐个拷贝到一个新的"真正的"字符串中**，然后用它取代先前的字符串引用——**所以并非每次使用字符串时都发生合并操作**。

#### 5.2 FireFox 和编译期合并（来源 A）

- **在赋值表达式中所有字符串连接都属于编译期常量时，Firefox 自动在编译过程中合并它们。**

**源码 → Firefox 中的等价形式**：

```javascript
function foldingDemo() {
	var str = "compile"+"time"+"folding";
	str += "this"+"works"+"too";
	str = str + "but";
}
```

```javascript
// 在FF中，代码是这样的：
function foldingDemo() {
	var str = "compiletimefolding";
	str += "thisworkstoo";
	str = str + "but";
}
```

> [!note] 收益与局限
> **由于运行时没有中间字符串，所以连接它们的时间和内存可以减少到零。**
> **但这种功能只适用于从编译期常量创建字符串，而不是从运行期数据创建字符串。**
> 注意第三行 `str = str + "but"` **没有被折叠**——因为 `str` 是变量，不是编译期常量。

#### 5.3 数组联接（来源 A）

- **`Array.prototype.join` 方法将数组的所有元素合并成一个字符串，并在每个元素之间插入一个分隔符字符串；如果分隔符为空，则简单地将数组元素联接在一起。**

| 方法 | 性能结论 |
|---|---|
| `Array.prototype.join` | **大多数浏览器上，比连接字符串的其他方法慢**；**但在 IE7 和更早的浏览器上，它更快** |
| `String.prototype.concat` | **接受任意数目的参数，并将每个参数都追加在调用函数的字符串上**；**它比简单的 `+` 和 `+=` 慢** |

```javascript
str = str.concat(s1); 
str = str.concat(s1,s2,s3);
str = String.prototype.concat.apply(str, array);
```

> [!info] 建议复习原书图表：第 5 章 - 各浏览器字符串连接方法性能对比表
> 核心结论：**没有 universally 最优的方法**——**IE7 及更早版本 `join` 最快，其他浏览器 `+=` 最快**，`concat` 几乎总是最慢。这也是"**性能优化必须先量后改**"的经典例证。

#### 5.4 正则表达式优化（来源 A）

> [!abstract] 本节主线
> **两个匹配相同文本的正则表达式，不意味着它们有相同的速度。**
> 三条经验：**部分匹配比完全不匹配用时长**；**每种浏览器的正则引擎有不同的内部优化**；**回溯是影响性能的唯一原因**。

##### 2、正则表达式工作原理（来源 A，四步，必背）

| 步骤 | 说明 |
|---|---|
| **① 编译** | 正则对象创建后（用正则直接量或 `RegExp` 构造器），**浏览器会检查模板是否有错，然后将它转化为机器代码**。**如果将正则表达式赋给一个变量，可以避免重复执行此步骤** |
| **② 设置起始位置** | 确定目标字符串中开始搜索的位置——**字符串的起始位置，或由 `lastIndex` 属性指定**。**当它从第 ④ 步返回时，将位于最后一次尝试起始位置推后一个字符的位置上** |
| **③ 匹配每个正则表达式的字元** | 找好起始位置后，**逐个扫描目标文本和正则模板**。**当一个特定字元匹配失败时，正则将回溯到扫描之前的位置，然后进入其他可能的路径** |
| **④ 匹配成功或失败** | **当前位置上发现完全匹配 → 成功**；**所有可能路径都尝试过 → 失败，回到第 ② 步，从字符串的下一个字符重新尝试**；**只有字符串中每个字符都经历这样的过程后仍未匹配成功，才彻底失败** |

> [!note] 优化点①：早期预测
> **浏览器通过早期预测来进行优化**——例如**正则以 `^` 开头时，IE 和 Chrome 通常判断在字符串起始位置上是否能匹配，然后避免继续向后搜索**。

> [!note] 优化点②：复用已编译的正则
> 第 ① 步说明：**把正则赋给一个变量重复使用，可以省掉反复编译**（不要在循环里写正则直接量）。

##### 3、第三步：回溯（来源 A）

> [!warning] 核心论断（本章最重要一句）
> **回溯是影响（正则）性能的唯一原因。**

**回溯机制**：正则从左到右逐个扫描组成部分，在每个位置测试能否找到匹配。

- **遇到分支（操作符 `|`）时，它必须从这些选项中选择一个进行尝试**；**每当这样做，它都会记住另一个选项，以备后来回来使用**。
- **如果匹配不成功，正则回溯到最后一个决策点，然后在剩余选项中选择一个继续**。
- **直到找到匹配，或者量词和分支选项的所有可能排列组合都失败了，它将放弃这一过程，然后移动到此过程开始的下一个字符上重复。**

**灾难性回溯示例（匹配整个 HTML 文件）**：

```javascript
/<html>[\s\S]*?<head>[\s\S]*?<title>[\s\S]*?<\/title>[\s\S]*?<\/head>[\s\S]*?<body>[\s\S]*?<\/body>[\s\S]*?<\/html>/
```

> [!warning] 失败路径的代价（原书最精彩的分析）
> **匹配正常 HTML 时工作良好**；**但如果目标字符串缺失一个或多个标签，性能极低。**
> 例如**缺失 `</html>`**：
> 1. **最后一个 `[\s\S]*?` 扩展到字符串的末尾**（因为那里没有发现 `</html>` 标签）；
> 2. **然后并没有放弃**——正则将查看**此前的 `[\s\S]*?` 队列记录的回溯位置**，使它们进一步扩大；
> 3. **正则尝试扩展倒数第二个 `[\s\S]*?`，然后继续查找第二个 `</body>` 标签直到字符串末尾**；
> 4. **如果失败，倒数第三个 `[\s\S]*?` 将被扩展至字符串末尾，依此类推**。
> → **回溯路径呈组合爆炸。**

##### 4、解决方法：具体化（来源 A）

> [!note] 核心处方
> **解决此类问题的方法是尽可能指出分隔符之间的字符匹配形式。**
> 例：`".?"`（语料原文，意为 `.?` / `.*?` 这类宽泛写法）用于匹配双引号包围的一个字符串时，
> **用更具体的 `[^"\r\n]*` 取代 `.?`，就去除回溯可能发生的情况。**

| 优化前（宽泛，可回溯） | 优化后（具体，无回溯） |
|---|---|
| `.?` / `.*?` 一类**能匹配分隔符本身**的模式 | **`[^"\r\n]*`** —— 显式排除分隔符（引号、回车、换行），**匹配失败即终止，不必回溯** |

> [!warning] 原文笔误（照实标注）
> 语料中写作 `[^"\rn]*`（`\rn` 缺一个 `\`），标准写法应为 **`[^"\r\n]*`**。原样保留并标注。

> [!question] 自测（第 5 章）
> 1. `str += "one" + "two"` 在浏览器里产生几步？拆成两句能省哪两步？提速多少？
> 2. 为什么"基本字符串位于最左端"能避免多次复制？IE 为什么不受用？
> 3. 编译期合并（Firefox）的适用条件是什么？`str = str + "but"` 会被折叠吗？
> 4. `join` 与 `concat` 各自在什么情况下快/慢？
> 5. 正则工作的四步是什么？哪一步可以靠"把正则赋值给变量"来省掉？
> 6. 回溯为什么是"影响性能的唯一原因"？举出书中 HTML 正则的例子。
> 7. "具体化"的处方是什么？把 `.*?` 改成什么？

### 第 6 章 Responsive Interfaces 响应接口（来源 A）

> [!tip] 本章定位
> 前几章让代码"跑得快"，本章让代码"**不挡路**"。
> 主线：**UI 线程是独占的（6.1）→ 用 **定时器** 让出时间片（6.2-6.4）→ 定时器的性能陷阱（6.5）→ 用 **Web Worker** 彻底绕开（6.6-6.9）**。
> **全章最关键的数字：100 毫秒。**

#### 6.1 浏览器 UI 线程（来源 A）

> [!abstract] 核心模型
> **JavaScript 和 UI 更新共享的进程通常被称作浏览器 UI 线程。**
> **此线程围绕一个简单的队列工作：任务被保存到队列中直至进程空闲；一旦空闲，队列中的下一个任务被检索和运行。**
> **这些任务不是 JavaScript 代码，就是 UI 更新（包括重绘、排版）。**
> **每次输入均导致一个或多个任务被加入队列。**

**示例**：

```html
<html>
<head>
<title>Browser UI Thread Example</title>
</head>
<body>
<button onclick="handleClick()">Click Me</button>
<script type="text/javascript">
	function handleClick(){
		var div = document.createElement("div");
		div.innerHTML = "Clicked!";
		document.body.appendChild(div);
	}
</script>
</body>
</html>
```

**一次点击产生的任务序列**：

| 顺序 | 任务 |
|---|---|
| 1 | **按钮的 UI 任务**——需要改变外观以显示它被按下 |
| 2 | **JavaScript 运行任务**——包含 `handleClick()` 的代码 |
| 3 | `handleClick()` 创建新 `div` 并追加到 `body` → **其效果引发另一次 UI 改变，一个新的 UI 任务被添加到队列**；**当 JavaScript 运行完后，UI 还会再更新一次** |

> [!warning] 关键推论
> **如果用户想在任务运行时与页面交互，不仅没有即时的 UI 更新，也不会有新的 UI 任务被创建和加入队列。**

##### 3、浏览器限制（来源 A）

**浏览器在 JavaScript 运行时间上采取了限制，以避免恶意代码**。两种方法：

| 限制方式 | 说明 |
|---|---|
| **调用栈尺寸限制** | — |
| **长时间脚本限制** | **基本思想是浏览器记录一个脚本的运行时间，一旦到达一定限度就终止它，并弹出对话框** |

**两种计时方法**：

| 方法 | 说明 |
|---|---|
| **统计自脚本运行以来执行过多少语句** | **这意味着脚本在不同的机器上可能运行不同的时间长度**——**可用内存和 CPU 速度可以影响一条独立语句运行所花费的时间** |
| **统计脚本运行的总时间** | **每个浏览器有不同的检测方法** |

> [!warning] 实践提示
> **如果时间超长，会弹出对话框提示**——**没办法改变这个对话框的外观，不能检测到它**，因此**不能用它来提示可能出现的问题**。

##### 4、多久才算久（来源 A）

| 要点 | 说明 |
|---|---|
| 不要顶着限制跑 | **浏览器允许脚本继续运行至某个固定时间，并不意味着可以允许它这样做**；**一般 JS 代码持续运行时间应总小于浏览器实施的限制** |
| **100 毫秒法则（必背）** | **一个单一的 JavaScript 操作使用的总时间（最大）是整 100 毫秒**，**这会让用户感觉"直接操作用户界面中的对象"** |
| 用户交互被吞掉 | **当脚本执行时，UI 不随用户交互而更新**，但**其关联的 JavaScript 任务作为用户交互的结果被创建并放入队列**，**用户交互导致的 UI 更新被自动跳过**。因此——**当一个脚本运行时点击一个按钮，将看不到它被按下的样子，即使它的 onclick 句柄被执行了** |
| **结论** | **需要限制 JavaScript 在 100 毫秒或更少时间内完成，就不会导致间断的用户体验** |

> [!info] 建议复习原书图表：第 6 章 - 浏览器 UI 线程队列示意图
> 核心结论：**JS 任务和 UI 更新任务挤在同一条队列里、串行执行**——所以"JS 跑 200ms"必然意味着"UI 卡 200ms"，**二者不是竞争关系而是排队关系**。

#### 6.2 用定时器让出时间片（来源 A）

> [!abstract] 本节主旨
> **如果有些 JavaScript 无法在 100ms 内完成，理想方法是让出对 UI 线程的控制，使 UI 更新可以进行。**
> **让出控制意味着停止 JavaScript 运行，给 UI 线程机会更新，然后再继续运行 JavaScript。**

##### 2、定时器（来源 A）

| 函数 | 说明 |
|---|---|
| `setTimeout()` | **创建一个只运行一次的定时器** |
| `setInterval()` | **创建一个周期性重复运行的定时器** |
| 共同点 | **两个函数都接收一样的参数：一个要执行的函数，和一个运行它之前的等待时间（单位毫秒）** |

**与 UI 线程的交互方式**：

```javascript
function greeting() {...}
setTimeout(greeting, 250);
```

- **该代码会在 250ms 后向 UI 队列插入一个 JavaScript 任务来运行 `greeting` 函数**。
- **在那之前，所有其他 UI 更新和 JavaScript 任务都在运行中。**
- **250ms 并不是说那时候代码将被执行——它需要等待队列中其他任务执行后才能执行。**

**示例（定时器被长函数推迟）**：

```javascript
var button = document.getElementById("my-button");
button.onclick = function(){
	oneMethod();
	setTimeout(function(){
		document.getElementById("notice").style.color = "red";
	}, 50);
	anotherMethod();
};
```

> [!note] 原书结论（反直觉，必背）
> **定时器代码只有等待创建它的函数运行完后，才有可能执行。**
> **如果 `anotherMethod()` 执行超过 50ms，那么定时器代码将在 onclick 处理完成之前加入到队列，其结果是等待 onclick 处理完成后，定时器代码立即执行，而感觉不出延迟。**
> → **`setTimeout(fn, 50)` 里的 50 是"最早 50ms 后入队"，不是"50ms 后执行"。**

> [!note] 附加收益
> **创建一个定时器导致 UI 线程暂停，就好像它从一个任务切换到另一个任务。因此，定时器代码复位所有浏览器相关限制，包括长运行脚本时间、调用栈。**
> → 这就是为什么"用定时器切分长任务"能**同时**躲过"脚本运行时间限制"和"调用栈溢出"。

##### 3、定时器精度（来源 A）

| 要点 | 数据 |
|---|---|
| 一般情况 | **定时器往往不精准，有几毫秒误差** |
| **Windows 分辨率** | **15 毫秒** |
| 风险 | **小于 15 毫秒的定时器导致 IE 锁定** |
| **建议最小值** | **25 毫秒**，以确保至少 15 毫秒延迟 |

##### 4、数组中使用定时器（来源 A）

**原始同步循环**：

```javascript
for (var i=0, len=items.length; i < len; i++){
	process(items[i]);
}
```

**前提**：**如果上述代码过程不是必须是同步的，并且数据不是必须按顺序处理，那么可以使用定时器分解。**

```javascript
var todo = items.concat(); //create a clone of the original
setTimeout(function(){ // A
	//get next item in the array and process it
	process(todo.shift());
	//if there's more items to process, create another timer
	if(todo.length > 0){
		// arguments.callee当前正在执行的匿名函数A
		setTimeout(arguments.callee, 25);
	} else {
		callback(items);
	}
}, 25);
```

**封装版**：

```javascript
function processArray(items, process, callback){
	var todo = items.concat(); //create a clone of the original
	setTimeout(function(){
		process(todo.shift());
		if (todo.length > 0){
			setTimeout(arguments.callee, 25);
		} else {
			callback(items);			
		}
	}, 25);
}
```

> [!note] 两个细节
> ① **`items.concat()` 创建原数组的克隆**——因为后面要用 `shift()` 弹出，不能破坏原数组。
> ② **`arguments.callee` 指向当前正在执行的匿名函数 A**，用它实现"自我续期"（严格模式下已禁用，现代写法应改用具名函数表达式）。

#### 6.3 分解任务（来源 A）

**原则**：**通常将一个任务分解成一系列子任务。如果一个函数运行时间太长，查看它是否可以分解成一系列能短时间完成的较小的函数。**
**可将一行代码看做一个原子任务，多行代码组合在一起构成一个独立任务。**

**原函数**：

```javascript
function saveDocument(id) {
	openDocument(id);
	writeText(id);
	closeDocument(id);
	updateUI(id);
}
```

**拆分版（每个方法一个时间片）**：

```javascript
function saveDocument(id) {
var tasks = [openDocument, writeText, closeDocument, updateUI];
	setTimeout(function() {
		//execute the next task
		var task = tasks.shift();
		task(id);
		//determine if there's more
		if (tasks.length > 0){
			setTimeout(arguments.callee, 25);
		}
	}, 25);
}
```

**通用版 `multistep()`**：

```javascript
// 第二个参数args必须是数组
function multistep(steps, args, callback){
	var tasks = steps.concat(); //clone the array
	setTimeout(function(){
		//execute the next task
		var task = tasks.shift();
		task.apply(null, args || []);
		//determine if there's more
		if (tasks.length > 0){
			setTimeout(arguments.callee, 25);
		} else {
			callback();
		}
	}, 25);
}
```

**调用**：

```javascript
function saveDocument(id){
var tasks = [openDocument, writeText, closeDocument, updateUI];
	multistep(tasks, [id], function(){
		alert("Save completed!");
	});
}
```

> [!note] 与 `processArray` 的差别
> `processArray` 是"**同一函数 + 不同数据**"；`multistep` 是"**不同函数 + 同一参数**"（`task.apply(null, args || [])`）。

#### 6.4 限时运行代码（来源 A）

> [!abstract] 本节主旨
> **每次只处理一个任务效率不高**——要在"让出时间片"和"批处理"之间取平衡。

**量化对照（原书数据，必背）**：

| 方案 | 计算 | 总耗时 |
|---|---|---|
| 每定时器处理 **1 项**（1000 项，每项 1ms，间隔 25ms） | `(25+1) × 1000` | **26000 毫秒 = 26 秒** |
| 每定时器处理 **50 项**（批间隔 25ms） | `(1000/50) × 25 + 1000` | **1500 毫秒 = 1.5 秒** |

> [!note] 结论
> **批处理方案快了约 17 倍**，而**用户不会察觉界面阻塞**。
> 引出规则：**最长脚本时间只运行 50 毫秒**（留 50ms 余量给 100ms 预算内的其他事）。**通常批处理比每次处理一个总时间快。**

**原生 JavaScript 对象跟踪时间**：

```javascript
// +将Date对象转换为数组毫秒
var start = +new Date();
var stop;
someLongProcess();
stop =+ new Date();
if (stop - start < 50) {
} else {
}
```

**限时版 `timedProcessArray()`**：

```javascript
function timedProcessArray(items, process, callback){
	var todo = items.concat(); //create a clone of the original
	setTimeout(function(){
		var start = +new Date();
		do {
			process(todo.shift());
		} while (todo.length > 0 && (+new Date() - start < 50)); // 通过时间检测机制，可在每个定时器中执行多次处理
		if (todo.length > 0){
			setTimeout(arguments.callee, 25);
		} else {
			callback(items);
		}
	},25);
}
```

> [!tip] 设计要点
> **`do...while` 每处理一项就检查一次 `+new Date() - start < 50`** —— **不是"固定批大小"，而是"固定时间预算"**，这样在不同性能机器上都不会突破 100ms 感知阈值。

#### 6.5 定时器与性能（来源 A）

| 要点 | 说明 |
|---|---|
| **单一定时器原则** | **使用定时器序列，保证同一时间只有一个定时器存在**，**确保不会因为太多定时器引起性能问题** |
| 低频无所谓 | **当多个间隔在 1 秒或以上的定时器，几乎不影响性能** |
| 高频有害 | **多个重复定时器使用更高的频率，如 100~200 毫秒之间，则性能降低** |
| **建议** | **建议重建一个单独的重复定时器，每次执行多个操作** |

> [!warning] 易错点
> 别给 100 个元素各起一个 100ms 的 `setInterval`——**用一个定时器批量处理**（呼应 6.4 的批处理思想）。

#### 6.6 网页工人线程（Web Worker，来源 A）

> [!abstract] 本节主旨
> **网页工人线程改变了"只能在浏览器 UI 线程运行代码"这一事实**——**它引入一个接口，使代码运行而不占用浏览器 UI 线程的时间**，是 **HTML5** 的一部分。
> **新的工人线程在自己的线程运行 JavaScript，它不仅不会影响浏览器 UI 线程，也不会影响其他工人线程的运行。**

**为什么工人线程受限**：**由于不绑定 UI 线程，意味着它们不能访问许多浏览器资源**。
**JavaScript 和 UI 共享同一个线程是因为它们之间互访频繁，网页工人线程修改 **DOM** 会导致用户界面出错。**
**每个网页工人线程有自己的全局运行环境，只有 JavaScript 特性的一个子集可用。**

**工人线程运行环境的组成（八项，必背）**：

| # | 组成 |
|---|---|
| ① | **一个 `navigator` 对象，只包含四个属性：`appName`、`appVersion`、`userAgent`、`platform`** |
| ② | **一个 `location` 对象，和 `window` 里的一样，只读** |
| ③ | **一个 `self` 对象，指向全局工人线程对象** |
| ④ | **一个 `importScripts()` 方法，使工人线程可以加载外部 JavaScript 文件** |
| ⑤ | **所有 ECMAScript 对象** |
| ⑥ | **`XMLHttpRequest` 构造器** |
| ⑦ | **`setTimeout()` 和 `setInterval()`** |
| ⑧ | **`close()` 方法，用于停止工人线程** |

**创建方式**：

```javascript
var worker = new Worker("code.js");
```

> [!note] 关键约束
> **网页工人线程有不同的全局运行环境，不能在 JavaScript 代码中创建。需要创建一个独立的 JavaScript 文件**包含那些线程代码，**必须传入这个 JavaScript 文件的 URL**。
> **此文件异步下载，直到下载完成后才启动工人线程。**

#### 6.7 工人线程交互（来源 A）

- **工人线程和网页代码通过事件接口进行交互**。
- **网页代码通过 `postMessage()` 方法向工人线程传递数据**（接收单个参数，即传递给工人线程的数据）。
- **工人线程中有 `onmessage` 事件句柄用于接收信息。**

```javascript
var worker = new Worker("code.js");
worker.onmessage = function(event) {
	alert(event.data); // Nicholas
};
worker.postMessage("Nicholas");
```

```javascript
// 在code.js里面
self.onmessage = function(event) {
	self.postMessage("Hello, "+event.data+"!");
}
```

| 要点 | 说明 |
|---|---|
| 事件对象 | **事件对象有一个 `data` 属性存放传入的数据** |
| 双向 | **工人线程可通过它自己的 `postMessage()` 方法将信息返回给页面** |
| **唯一途径** | **消息系统是页面和工人线程之间唯一的交互途径** |
| **可传类型限制** | **只有原始类型、`Object` 实例和 `Array` 实例可以通过 `postMessage` 传递，其他类型不允许** |

> [!warning] 原文笔误（照实标注）
> 语料写作"`Objecty` 实例"，应为 **`Object` 实例**。原样保留并标注。
> 深层含义：**`postMessage` 走的是结构化克隆，函数和 DOM 节点传不过去。**

#### 6.8 加载外部文件（来源 A）

- **`importScripts()` 接收一个、多个 URL 参数**。
- **工人线程以阻塞方式调用 `importScripts()`——直到所有文件加载完成并执行后，脚本才继续执行**。
- **由于工人线程在 UI 线程之外，这种阻塞不影响 UI 响应。**（这是 Worker 里少数可以"同步"的地方）

```javascript
//inside code.js
importScripts("file1.js", "file2.js");
self.onmessage = function(event){
	self.postMessage("Hello, " + event.data + "!");
};
```

#### 6.9 实际用途（来源 A）

**适用场景**：**网页工人线程适合纯数据、与浏览器 UI 关系不大的长运行脚本**。

**示例：解析一个很大的 JSON 字符串**

- **假设需要 500ms 完成** → **显然时间太长，不能在 JavaScript 客户端（主线程）上运行它**，**并且它难以分解成小的任务**（`JSON.parse` 是一次性 API，无法切片）。

```javascript
var worker = new Worker("jsonparser.js");
//when the data is available, this event handler is called
worker.onmessage = function(event){
	//the JSON structure is passed back
	var jsonData = event.data;
	//the JSON structure is used
	evaluateData(jsonData);
};
//pass in the large JSON string to parse
worker.postMessage(jsonText);
```

```javascript
// 工人线程jsonparser.js
//this event handler is called when JSON data is available
self.onmessage = function(event){
	//the JSON string comes in as event.data
	var jsonText = event.data;
	//parse the structure
	var jsonData = JSON.parse(jsonText);
	//send back to the results
	self.postMessage(jsonData);
};
```

> [!note] 结论
> **解析发生在独立线程中，所以可以让它一直运行完成解析而不会干扰用户体验。**

**其他用途**：**编码/解码一个大字符串、复杂数学运算、给一个大数组排序**。

> [!tip] 全书金句（本章结尾，必背）
> **没有什么 JavaScript 代码可以重要到允许影响用户体验的程度。**

> [!question] 自测（第 6 章）
> 1. UI 线程队列里跑的是哪两类任务？
> 2. 一次按钮点击产生几个任务？分别是什么？
> 3. 100 毫秒法则的具体表述是什么？
> 4. `setTimeout(fn, 50)` 的 50ms 是"执行时间"还是"入队时间"？`anotherMethod()` 超过 50ms 会怎样？
> 5. Windows 定时器分辨率是多少？为什么最小值建议 25ms？
> 6. 1000 项、每项 1ms：逐个处理 vs 每批 50 个，总耗时分别是多少？
> 7. `timedProcessArray` 的循环退出条件是什么？为什么用时间而不是固定批大小？
> 8. Worker 运行环境包含哪 8 项？为什么不能碰 DOM？
> 9. `postMessage` 能传哪三类数据？
> 10. `importScripts()` 是阻塞的还是异步的？为什么这不影响 UI？

### 第 7 章 Ajax（来源 A）

> [!tip] 本章定位
> 两条线：**怎么传（7.1-7.5，五种技术）** × **传什么（7.6，六种格式）**，再加**怎么省（7.7 缓存）**和**库的坑（7.8）**。
> 决策口诀：**跨域 → 动态脚本；只发不收 → 灯标；批量资源 → MXHR；其余 → XHR。**

#### 7.1 数据传输（来源 A）

- **Ajax 是一种可以和服务器通讯而无需重载当前页面的方法**，**数据可从服务器获得或发送给服务器**。

##### 2、请求数据（来源 A）

**五种常用技术**：

| # | 技术 | 备注 |
|---|---|---|
| 1 | **XMLHttpRequest (XHR)** | 常用 |
| 2 | **Dynamic script tag insertion 动态脚本标签插入** | 常用 |
| 3 | **iframes** | — |
| 4 | **Comet** | — |
| 5 | **Multipart XHR（多部分 XHR，MXHR）** | 常用 |

> [!note] 常用组合
> **一般使用 XHR、动态脚本标签插入和多部分 XHR**（iframes 与 Comet 属特殊场景）。

#### 7.2 XMLHttpRequest（来源 A）

| 要点 | 说明 |
|---|---|
| 用途 | **用来异步收发数据** |
| 兼容性 | **所有浏览器都能支持** |
| 能力 | **可以向请求报文中添加头信息和参数，并读取响应的头信息和响应文本自身** |
| **限制** | **不能从不同域的服务器上获取数据** |

```javascript
var url='/data.jsp';
var params = [
'id=934875',
'limit=20'
];
var req = new XMLHttpRequest();
req.onreadystatechange = function() {
   // 表示整个响应报文已经接受完成，=3表示正在与服务器交互，报文还在传输中。这就是流，它是提高数据请求性能的强大工具
	if (req.readState == 4) {
		var responseHeaders = req.getAllResponseHeaders();
		var data = req.responseText;
	}
}
req.open('GET', url+'?'+param.join('&'), true);
req.setRequestHeader('X-Requested-With', 'XMLHttpRequest');
req.send(null);
```

**流式处理（`readyState === 3`，MXHR 的基础）**：

```javascript
req.onreadystatechange = function() {
	if (req.readyState === 3) { // Some, but not all, data has been received.
		var dataSoFar = req.responseText;
		...
	}
		else if (req.readyState === 4) { // All data has been received.
		var data = req.responseText;
		...
	}
}
```

> [!note] 核心考点
> **`readyState == 4` 表示整个响应报文已经接收完成；`== 3` 表示正在与服务器交互、报文还在传输中——这就是"流"，它是提高数据请求性能的强大工具。**

**XHR 的缺点**：**处理大量数据缓慢**，因为**需要将请求返回的数据像一个字符串或 XML 对象那样对待**。**但它仍然是最常用的技术。**

##### 2、使用 XHR 时应该用 POST 还是 GET（来源 A）

| 规则 | 说明 |
|---|---|
| **默认用 GET** | **如果请求不改变服务器状态则使用 GET** |
| GET 的额外好处 | **GET 请求可以被缓存起来** |
| **何时改用 POST** | **只有当 URL 长度超过 2048 个字符时才使用 POST** |
| 后果 | **超过部分会被截断** |

> [!warning] 原文笔误（照实标注）
> 语料代码中写作 `req.readState == 4`（少一个 `y`）与 `param.join('&')`（变量实际名为 `params`），正确应为 **`req.readyState`** 与 **`params.join('&')`**。原样保留并标注。

#### 7.3 动态脚本标签插入（来源 A）

> [!abstract] 本节主旨
> **该技术克服了 XHR 的最大限制：它可以从不同域的服务器上获取数据。**（这就是 JSONP 的底层机制，也是第 1 章 1.3 节动态脚本方案的"数据版"。）

```javascript
var scriptElement = document.createElement('script');
scriptElement.src = 'http://any-domain.com/javascript/lib.js'; // 将它的源设置一个指向不同域的URL
document.getElementsByTagName_r('head')[0].appendChild(scriptElement);
```

**代价：控制力大幅下降**

| 能力 | 动态脚本插入 | XHR |
|---|---|---|
| 跨域 | ✅ **可以** | ❌ 不可以 |
| 发送请求头 | ❌ **不能通过请求发送信息头** | ✅ |
| 传参方式 | ❌ **参数只能通过 GET 传递** | ✅ GET / POST |
| 超时与重试 | ❌ **不能设置请求超时或重试；实际上，不知道它是否失败了** | ✅ |
| 访问时机 | ❌ **必须等待所有数据返回之后才能访问它们** | ✅ 可流式（`readyState 3`） |
| 响应头 / 整体报文 | ❌ **不能访问响应头信息，或像访问字符串那样访问整个响应报文** | ✅ |

**数据格式约束**：**`src` 必须是可执行的 JavaScript**——**不能使用裸 XML、JSON，必须在一个回调函数中被组装起来。**

```javascript
var scriptElement = document.createElement('script');
scriptElement.src = 'http://any-domain.com/javascript/lib.js'; 
document.getElementsByTagName_r('head')[0].appendChild(scriptElement);
// lib.js调用jsonCallback函数组装数据，这个函数在调用lib.js的页面内
function jsonCallback(jsonString) {
	var data = ('(' + jsonString + ')');
	// Process the data here...
}
```

> [!note] 性能结论（必背）
> **此技术非常迅速——其响应结果是运行 JavaScript，而不是作为字符串必须被进一步处理。它可能是客户端上获取并解析数据最快的方法。**

> [!warning] 安全风险
> **由于动态脚本插入的代码可以完全控制整个页面，因此需要保证安全性。**（等价于"任意代码执行"，必须信任第三方域。）

#### 7.4 多部分 XHR（MXHR，来源 A）

> [!abstract] 本节主旨
> **允许只用一个请求从服务器端获取多个资源。** 做法：**将资源（CSS、HTML 片段、JavaScript 代码、图片）打包成一个由特定分隔符界定的大字符串**，从服务器端发送到客户端；**JavaScript 处理它，根据媒体类型和其他信息头解析出每个资源。**

**① 客户端发起**：

```javascript
var req = new XMLHttpRequest();
req.open('GET', 'rollup_images.php', true);
req.onreadystatechange = function() {
if (req.readyState == 4) {
	splitImages(req.responseText);
}
};
req.send(null);
```

**② 服务端**：**读取图片并将它们转换为字符串，用 UNICODE 的字符（U+0001）连接。**

**③ 客户端解析图片**：

```javascript
function splitImages(imageString) {
	var imageData = imageString.split("\u0001");
	var imageElement;
	for (var i = 0, len = imageData.length; i < len; i++) {
		imageElement = document.createElement('img');
		imageElement.src = 'data:image/jpeg;base64,' + imageData[i];
		document.getElementById('container').appendChild(imageElement);
	}
}
```

**④ 三种资源类型的还原函数**：

```javascript
function handleImageData(data, mimeType) {
	var img = document.createElement('img');
	img.src = 'data:' + mimeType + ';base64,' + data;
	return img;
}
function handleCss(data) {
	var style = document.createElement('style');
	style.type = 'text/css';
	var node = document.createTextNode(data);
	style.appendChild(node);
	document.getElementsByTagName_r('head')[0].appendChild(style);
}
function handleJavaScript(data) {
	(data);
}
```

> [!warning] 原文笔误（照实标注）
> 语料中 `handleJavaScript` 写作 `(data);`（与第 2 章动态作用域例子同样缺字），语义应为 **`eval(data);`**。原样保留并标注。

**⑤ 边收边处理（监听 `readyState 3`）**

> [!note] 必要性
> **由于 MXHR 响应报文很大，有必要在每个资源收到时立刻处理，而不是等待响应报文接收完成**——**通过监听 `readyState 3` 完成。**

```javascript
var req = new XMLHttpRequest();
var getLatestPacketInterval, lastLength = 0;
req.open('GET', 'rollup_images.php', true);
req.onreadystatechange = readyStateHandler;
req.send(null);
```

> [!note] 机制（原样保留）
> **当 `readyState 3` 第一次发出时，启动了一个定时器。每隔 15 毫秒检查一次响应报文中的新数据，新数据片段被收集起来直到发现一个分隔符，然后完整处理。**

```javascript
function readyStateHandler{
	if (req.readyState === 3 && getLatestPacketInterval === null) {
		// Start polling.
		getLatestPacketInterval = window.setInterval(function() {
			getLatestPacket();
		}, 15);
	}
	if (req.readyState === 4) {
		// Stop polling.
		clearInterval(getLatestPacketInterval);
		// Get the last packet.
		getLatestPacket();
	}
}
function getLatestPacket() {
	var length = req.responseText.length;
	var packet = req.responseText.substring(lastLength, length);
	processPacket(packet);
	lastLength = length;
}
```

**⑥ 最大缺点与适用条件**

> [!warning] MXHR 的致命伤
> **此技术最大缺点是获得的资源不能被浏览器缓存。**——**因为整批文件是 JavaScript 字符表示，而不是放入文件中，因此浏览器没办法缓存。**

| 适用 | 不适用 |
|---|---|
| **资源不需要在其他地方使用时（即不需要缓存）** | 需要跨页面复用、需要浏览器缓存 |
| **为每个页面有独一无二的 JavaScript 或 CSS 文件** | — |

> [!note] 性能数据（原样保留，必背）
> **当将 100 个图片请求转换为一个 MXHR 请求时，比逐个请求快 4~10 倍。**

#### 7.5 发送数据（来源 A）

**场景**：**有时不关心接收数据，只将数据发送给服务器。** 两种主要技术：**XHR** 和 **灯标（beacon）**。

##### 2、XHR 发送（来源 A）

| 要点 | 说明 |
|---|---|
| 能力 | **可以用 GET 或 POST 方式发送，以及任意数量的 HTTP 头信息** |
| 何时必须用 | **当向服务器发送的数据量超过浏览器最大的 URL 长度时，XHR 有用** |

```javascript
var url = '/data.php';
var params = [
'id=934875',
'limit=20'
];
var req = new XMLHttpRequest();
// 失败了什么也不做
req.onerror = function() {
// Error.
};
req.onreadystatechange = function() {
	if (req.readyState == 4) {
	}
};
req.open('POST', url, true);
req.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
req.setRequestHeader('Content-Length', params.length);
req.send(params.join('&'));
```

**带失败重试的版本**：

```javascript
function xhrPost(url, params, callback) {
	var req = new XMLHttpRequest();
	req.onerror = function() {
		setTimeout(function() {
			xhrPost(url, params, callback);
		}, 1000);
	};
	req.onreadystatechange = function() {
		if (req.readyState == 4) {
			if (callback && typeof callback === 'function') {
				callback();
			}
		}
	};
	req.open('POST', url, true);
	req.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
	req.setRequestHeader('Content-Length', params.length);
	req.send(params.join('&'));
}
```

> [!warning] 原文矛盾（显式标注，不替原文圆过去）
> 语料写："**当使用 XHR 发送数据时，它（POST）比 GET 要快**，因为**对于少量数据而言，向服务器发送一个 GET 请求要占用一个单独的数据包，一个 POST 请求要至少发送两个数据包，一个用于信息头**。"
> **逻辑与结论自相矛盾**：按文中给出的包数（GET 1 个包 / POST ≥2 个包），应是 **GET 更快**，但结论却写"POST 比 GET 快"。**此处原文存在矛盾，照实标注，未作修正。**

##### 2、灯标（beacon，来源 A）

**机制**：**与动态脚本插入非常类似**——**JavaScript 用于创建一个新的 `Image` 对象，将 `src` 设置为服务器上一个脚本文件的 URL**；**此 URL 包含打算通过 GET 格式发送的键值对数据**。

> [!note] 关键细节
> **注意：并没有创建 `img` 元素或者将它们插入到 DOM 中。**

```javascript
var url = '/status_tracker.php';
var params = [
'step=2',
'time=1248027314'
];
(new Image()).src = url + '?' + params.join('&');
```

| 优点 | 说明 |
|---|---|
| 开销极小 | **服务器不必向客户端返回什么，开销很小** |
| 容错 | **服务器错误不影响客户端** |
| **最高效** | **这种方式是向服务器发送数据最有效的方法** |

| 限制 | 说明 |
|---|---|
| **不能发 POST** | **这种方式意味着不能发送 POST 数据** |
| **URL 长度受限** | — |
| 响应受限 | **唯一缺点是接收到的响应类型是受限的** |

**如何"接收一点点"反馈**：**可以监听 `Image` 对象的 `load` 事件，用于判断服务器是否接受了数据。还可以检查服务器返回图片的高度和宽度，并用这些数字通知服务器的状态，例如宽度 1 表示"成功"，2 表示"重试"。**

```javascript
var url = '/status_tracker.php';
var params = [
'step=2',
'time=1248027314'
];
var beacon = new Image();
beacon.src = url + '?' + params.join('&');
beacon.onload = function() {
if (this.width == 1) {
// Success.
}
else if (this.width == 2) {
// Failure; create another beacon and try again.
}
};
beacon.onerror = function() {
// Error; wait a bit, then create another beacon and try again.
};
```

> [!note] 服务端配合
> **如果不需要为此响应返回数据，那么应该发送一个 `204 No Content` 响应代码，无消息正文。**
> **它将阻止客户端继续等待永远不会到来的消息体。**

**选型**：**如果需要向客户端返回大量数据，那么使用 XHR；如果只关心将数据发送到服务器端，使用灯标技术。**

#### 7.6 数据格式（来源 A）

> [!abstract] 本节主旨
> **在考虑数据格式时，唯一需要考虑的就是速度。有些数据格式传输快，有些解析快。**
> 六种格式：**XML / JSON / JSON-P / HTML / 自定义格式**（+ 上文提到的组合）。

##### 2、XML（来源 A）

**优化写法：把值存为标签的属性**（**数据相同而文件尺寸更小**）：

```xml
<?xml version="1.0" encoding='UTF-8'?>
<users total="4">
<user id="1-id001" username="alice" realname="Alice Smith" email="alice@alicesmith.com" />
<user id="2-id001" username="bob" realname="Bob Jones" email="bob@bobjones.com" />
<user id="3-id001" username="carol" realname="Carol Williams" email="carol@carolwilliams.com" />
<user id="4-id001" username="dave" realname="Dave Johnson" email="dave@davejohnson.com" />
</users>
```

```javascript
function parseXML(responseXML) {
	var users = [];
	var userNodes = responseXML.getElementsByTagName_r('users');
	for (var i = 0, len = userNodes.length; i < len; i++) {
		users[i] = {
			id: userNodes[i].getAttribute('id'),
			username: userNodes[i].getAttribute('username'),
			realname: userNodes[i].getAttribute('realname'),
			email: userNodes[i].getAttribute('email')
		};
	}
	return users;
}
```

**低效写法：值作为单独的元素**

```xml
<?xml version="1.0" encoding='UTF-8'?>
<users total="4">
<user id="1">
<username>alice</username>
<realname>Alice Smith</realname>
<email>alice@alicesmith.com</email>
</user>
<user id="2">
<username>bob</username>
<realname>Bob Jones</realname>
<email>bob@bobjones.com</email>
</user>
...
```

> [!warning] 为什么慢
> **如果将值作为单独的元素，XML 会很大，解析会很慢，因为需要在结构上访问 DOM 多次。**

**XPath**：**它比 `getElementsByTagName` 快得多，但是它并未得到广泛支持。**

##### 3、JSON（来源 A）

```json
[
{"id":1, "username":"alice", "realname": "Alice Smith", "email":"alice@alicesmith.com"},
{"id":2, "username":"bob", "realname": "Bob Jones", "email":"bob@bobjones.com"},
{"id":3, "username":"carol", "realname": "Carol Williams", "email":"carol@carolwilliams.com"},
{"id":4, "username":"dave", "realname": "Dave Johnson", "email":"dave@davejohnson.com"}
]
```

> [!note] 为什么 JSON 天然快
> **由于 JSON 与 JavaScript 中其他数组或对象的写法相同，这意味着 JSON 数据可以是能够运行的 JavaScript 代码。** 在 JavaScript 中解析 JSON 可简单使用 `eval()`（语料写作 `()`）：

```javascript
function parseJSON(responseText) {
	return ('(' + responseText + ')');
}
```

**瘦身版：用数组代替对象（去掉键名）**

```json
[
	[ 1, "alice", "Alice Smith", "alice@alicesmith.com" ],
	[ 2, "bob", "Bob Jones", "bob@bobjones.com" ],
	[ 3, "carol", "Carol Williams", "carol@carolwilliams.com" ],
	[ 4, "dave", "Dave Johnson", "dave@davejohnson.com" ]
]
```

```javascript
function parseJSON(responseText) {
	var users = [];
	// ()将json转换为一个本地的javascript数组
	var usersArray = ('(' + responseText + ')');
	for (var i = 0, len = usersArray.length; i < len; i++) {
		users[i] = {
			id: usersArray[i][0],
			username: usersArray[i][1],
			realname: usersArray[i][2],
			email: usersArray[i][3]
		};
	}
	return users;
}
```

> [!warning] 语料缺字标注
> 语料中多处 `('(' + responseText + ')')` **缺少 `eval` 函数名**（应为 `eval('(' + responseText + ')')`），与 7.4 节 `handleJavaScript` 中的 `(data);` 属同类脱字。**照原样保留并标注，不代为补全。**
> 附注：现代应改用 `JSON.parse()`——既是标准 API，也避免 `eval` 的安全与二次评估问题（见第 8 章 8.1）。

##### 4、JSON-P（来源 A）

**与 XHR + JSON 的差别**：

| | XHR | 动态脚本标签插入 |
|---|---|---|
| 数据形态 | **作为一个字符串返回**，用 `eval()` 转为本地对象 | **被视为另一个 JavaScript 文件并作为本地代码执行** |
| 包装要求 | 无需包装 | **必须把数据包装在回调函数中**——这就是 **JSON-P** |

```javascript
parseJSON([
{"id":1, "username":"alice", "realname":"Alice Smith", "email":"alice@alicesmith.com"},
{"id":2, "username":"bob", "realname":"Bob Jones", "email":"bob@bobjones.com"},
{"id":3, "username":"carol", "realname":"Carol Williams", "email":"carol@carolwilliams.com"},
{"id":4, "username":"dave", "realname":"Dave Johnson", "email":"dave@davejohnson.com"}
]);
```

> [!note] 性能数据（原样保留，必背）
> **文件大小和下载时间与 XHR 基本相似，而解析时间快了 10 倍。**
> 原因：**JSON-P 是"可执行代码"，跳过了字符串 → 对象的 `eval` 解析步骤。**

##### 5、HTML（来源 A）

- **在服务端构建整个 HTML 然后传递给客户端，JavaScript 只是简单下载然后将它放入 `innerHTML` 中**：

```javascript
document.getElementById('data-container').innerHTML = req.responseText;
```

| 评价 | 说明 |
|---|---|
| 代码量 | **虽然只有一行代码，仍需要向页面加载很多数据** |
| 体积 | **HTML 比 XML 更冗长** |
| 适用条件 | **只有在客户端 CPU 比带宽更受限时才使用该技术** |
| 总评 | **它缓慢且臃肿** |

##### 6、自定义格式（来源 A）

**一维（用 `;` 分隔，创建基本数组）**：

```
Jacob;Michael;Joshua;Matthew;Andrew;Christopher;Joseph;Daniel;Nicholas;Ethan;William;Anthony;Ryan;Davi
d;Tyler;John
```

**二维（用不同分隔符创建多维数组）**：

```
1:alice:Alice Smith:alice@alicesmith.com;
2:bob:Bob Jones:bob@bobjones.com;
3:carol:Carol Williams:carol@carolwilliams.com;
4:dave:Dave Johnson:dave@davejohnson.com
```

```javascript
function parseCustomFormat(responseText) {
	var users = [];
	var usersEncoded = responseText.split(';');
	var userArray;
	for (var i = 0, len = usersEncoded.length; i < len; i++) {
		userArray = usersEncoded[i].split(':');
		users[i] = {
			id: userArray[0],
			username: userArray[1],
			realname: userArray[2],
			email: userArray[3]
		};
	}
	return users;
}
```

| 优点 | 说明 |
|---|---|
| **下载快 + 解析快** | **只需要 `split()` 分隔符即可** |
| 分隔符选择 | **分隔符使用 ASCII 字符表中不可见的字符**（避免与正文冲突） |

#### 7.7 Ajax 性能向导（来源 A）

##### 1、缓存数据（来源 A）

两条途径：**① 在服务端设置 HTTP 头，确保返回的报文将缓存在浏览器中；② 在客户端，从缓存获取数据。**

##### 2、设置 HTTP 头（来源 A）

| 条件 | 说明 |
|---|---|
| ① 必须用 GET | **如果希望 Ajax 响应报文能被浏览器缓存，必须在发起请求时使用 GET 方法** |
| ② 设置 `Expires` | **在响应报文的报文头中设置 `Expires`** |
| 收益 | **这种方式不需要改变客户端代码**——**继续使用 Ajax 请求，自动使用缓存** |

##### 3、存储本地数据（来源 A）

**手工缓存**：**除了依赖浏览器缓存，也可以手工实现它——直接存储响应报文，将其放入一个对象，以 URL 为键值索引它。**

```javascript
var localCache = {};
function xhrRequest(url, callback) {
	// Check the local cache for this URL.
	if (localCache[url]) {
		callback.success(localCache[url]);
		return;
	}
	// If this URL wasn't found in the cache, make the request.
	var req = createXhrObject();
		req.onerror = function() {
		callback.error();
	};
	req.onreadystatechange = function() {
		if (req.readyState == 4) {
			if (req.responseText === '' || req.status == '404') {
				callback.error();
				return;
			}
			// Store the response on the local cache.
			localCache[url] = req.responseText;
			callback.success(req.responseText);
		}
	};
	req.open("GET", url, true);
	req.send(null);
}
```

> [!note] 适用场景
> **本地缓存一般用于移动设备，因为此类设备上浏览器缓存小。**

#### 7.8 了解 Ajax 库的限制（来源 A）

**跨浏览器创建 XHR 对象**：

```javascript
function createXhrObject() {
	var msxml_progid = [
		'MSXML2.XMLHTTP.6.0',
		'MSXML3.XMLHTTP',
		'Microsoft.XMLHTTP', // Doesn't support readyState 3.
		'MSXML2.XMLHTTP.3.0', // Doesn't support readyState 3.
	];
	var req;
	try {
		req = new XMLHttpRequest(); // Try the standard way first.
	}
	catch(e) {
		for (var i = 0, len = msxml_progid.length; i < len; ++i) {
			try {
				req = new ActiveXObject(msxml_progid[i]);
				break;
			}
			catch(e2) { }
			}
	}
	finally {
		return req;
	}
}
```

> [!note] 设计要点（呼应 7.4 的流式处理）
> **首先尝试支持 `readyState 3` 的 `XMLHttpRequest`，然后回退到那些不支持的版本。**
> 注释明确标注：**`Microsoft.XMLHTTP` 与 `MSXML2.XMLHTTP.3.0` 不支持 `readyState 3`** → **若落到这两个实现上，MXHR 的"边收边处理"就失效了**。

> [!warning] 原文笔误（照实标注）
> 语料写作 `function readyStateHandler{`（缺参数括号），应为 `function readyStateHandler() {`。原样保留并标注。

> [!question] 自测（第 7 章）
> 1. 五种请求数据技术？常用的是哪三个？
> 2. `readyState == 3` 与 `== 4` 分别意味着什么？为什么 3 是"流"的关键？
> 3. XHR 用 GET 还是 POST 的判据是什么？URL 长度阈值是多少？
> 4. 动态脚本插入相对 XHR 失去了哪些控制能力？换来什么？
> 5. MXHR 用什么分隔符？为什么必须监听 `readyState 3`？最大缺点是什么？100 个图 → 1 个请求提速多少？
> 6. 灯标的原理？为什么返回 `204 No Content`？
> 7. JSON-P 相对 XHR+JSON 的解析提速倍数？为什么快？
> 8. 自定义格式为什么下载快、解析快？分隔符怎么选？
> 9. 让 Ajax 响应可被浏览器缓存的两个必要条件是什么？

### 第 8 章 编程实践（来源 A）

> [!tip] 本章定位
> 前七章的"收尾章"——**不依赖具体场景的通用提速手段**。
> 六条：**别二次评估（8.1）→ 用直接量（8.2）→ 别重复工作（8.3-8.4）→ 用快的部分（8.5）→ 用原生方法（8.6）**。

#### 8.1 避免二次评估（来源 A）

- **JavaScript 与许多脚本一样，允许在程序中获取一个包含代码的字符串然后运行它。有四种标准实现**：

| # | 方式 |
|---|---|
| 1 | **`eval()`**（语料写作 `eval_r()`） |
| 2 | **`Function()` 构造器** |
| 3 | **`setTimeout()`** |
| 4 | **`setInterval()`** |

**每个函数都允许传入一串 JavaScript 代码，然后运行它**：

```javascript
var num1 = 5,
num2 = 6,
//eval_r() evaluating a string of code
result = eval_r("num1 + num2"),
//Function() evaluating strings of code
sum = new Function("arg1", "arg2", "return arg1 + arg2");
//setTimeout() evaluating a string of code
setTimeout("sum = num1 + num2", 100);
//setInterval() evaluating a string of code
setInterval("sum = num1 + num2", 100);
```

**什么是二次评估**：**当在 JavaScript 代码中执行另一段 JavaScript 代码时，需要二次评估**——**此代码首先被评估为正常代码，然后在执行过程中，运行字符串中的代码时发生另一次评估**。
**二次评估是一项昂贵的操作，与直接包含相应代码相比占用更长时间。**

```javascript
//faster
var item = array[0];
//slower
var item = eval_r("array[0]");
```

> [!note] 为什么会慢
> **因为每次调用 `eval()` 都要创建一个新的解释/编译实例**；**同样的过程发生在 `Function()` 构造器、`setTimeout()` 和 `setInterval()`，使代码变慢。**

> [!tip] 处方
> **不要使用 `eval()` 和 `Function()` 构造器运行代码；`setTimeout()` 和 `setInterval()` 通过传递函数代替代码字符串。**

> [!warning] 原文笔误（照实标注）
> 语料全文写作 **`eval_r()`**，正确应为 **`eval()`**。疑为笔记整理者/工具的后缀误加。**代码原样保留，此处标注。**

#### 8.2 使用对象/数组直接量（来源 A）

- **在 JavaScript 中有多种方法创建对象和数组，但没什么比创建对象和数组直接量更快了。**

**非直接量写法**：

```javascript
//create an object
var myObject = new Object();
myObject.name = "Nicholas";
myObject.count = 50;
myObject.flag = true;
myObject.pointer = null;
//create an array
var myArray = new Array();
myArray[0] = "Nicholas";
myArray[1] = 50;
myArray[2] = true;
myArray[3] = null;
```

**直接量写法（更快，代码数更少）**：

```javascript
//create an object
var myObject = {
name: "Nicholas",
count: 50,
flag: true,
pointer: null
};
//create an array
var myArray = ["Nicholas", 50, true, null];
```

| 对比 | 非直接量 | 直接量 |
|---|---|---|
| 语句数 | 对象 5 句 / 数组 5 句 | **各 1 句** |
| 性能 | 较慢 | **更快** |
| 额外风险 | `new Array(n)` 单参数语义不同（见附录 C.2 第 52 条） | 无 |

#### 8.3 不要重复工作（来源 A）

> [!abstract] 主旨
> **不要做不必要的工作，不要重复做已经完成的工作。**

##### 2、延迟加载（lazy loading，来源 A）

**定义**：**第一种消除函数中重复工作的方法称为延迟加载**——**意味着信息被使用前不做任何工作；不需要判断使用哪种方法附加或分离事件句柄，直到有人调用此函数。**

```javascript
function addHandler(target, eventType, handler) {
	//overwrite the existing function
	if (target.addEventListener){ //DOM2 Events
		addHandler = function(target, eventType, handler) {
			target.addEventListener(eventType, handler, false);
		};
	} else { //IE
		addHandler = function(target, eventType, handler) {
			target.attachEvent("on" + eventType, handler);
		};
	}
	//call the new function
	addHandler(target, eventType, handler);
}
```

**机制**：**这两个方法第一次被调用时，检查一次并决定使用哪种方法附加或分离事件句柄，然后，原始函数就被包含适当操作的新函数覆盖了。最后调用新函数并将原始参数传给它。**
**以后再调用 `addHandler()` 或 `removeHandler()` 时不会再次检测，因为检测代码已经被新函数覆盖了。**

| 代价 | 收益 |
|---|---|
| **调用一个延迟加载函数总是在第一次使用时耗时较长**（**必须运行检测然后调用另一个函数以完成任务**） | **后续调用同一函数将非常快，因为不再执行逻辑检测** |

> [!tip] 适用场景
> **延迟加载适用于函数不会在页面上立即被用到的场合。**

#### 8.4 条件预加载（conditional preloading，来源 A）

**定义**：**它在脚本加载之前提前进行检查，而不等待函数调用**——**这样检测仍然只是一次，但此过程来得更早。**

```javascript
var addHandler = document.body.addEventListener ?
function(target, eventType, handler){
	target.addEventListener(eventType, handler, false);
}:
function(target, eventType, handler){
	target.attachEvent("on" + eventType, handler);
};
```

- **它检测 `addEventListener` 是否存在，然后使用三目运算符指定最合适的函数。**
- **它在脚本加载时进行检测。**

| | 延迟加载（8.3） | 条件预加载（8.4） |
|---|---|---|
| 检测时机 | **第一次调用函数时** | **脚本加载时（更早）** |
| 检测次数 | 一次 | 一次 |
| 首次调用代价 | 较慢（检测 + 覆盖 + 再调用） | **无额外代价** |
| 页面加载期代价 | 无 | **加载时即付出** |
| **适用** | **函数不会立即被用到** | **函数马上会被用到，且在整个页面生命周期中会经常使用** |

> [!note] 记忆点
> 两者本质是同一个思想的两种时机：**"分支只判一次"**。早用 → 预加载；晚用 → 延迟加载。

#### 8.5 使用速度快的部分（来源 A）

##### 1、位操作运算符（来源 A）

**原理**：**JavaScript 中的数字以 64 位存储；在位运算中，数字转换为有符号 32 位格式，每种操作均直接操作在这个 32 位数上实现结果**——**它比其他数学和布尔运算快。**

```javascript
var num1 = 25,
num2 = 3;
// 将数组转换为字符串的二进制形式
alert(num1.toString(2)); //"11001"
alert(num2.toString(2)); // "11"
```

**用法一：判断奇偶（代替 `% 2`）**

```javascript
for (var i=0, len=rows.length; i < len; i++){
if (i & 1) {  // 等价于 if (i % 2)
className = "odd";
} else {
className = "even";
}
//apply class
}
```

> [!note] 原理
> **对 2 取模，需要用这个数除以 2 然后查看余数是否为 0**（可重写为位与）。
> **偶数最低位为 0，奇数最低位是 1。如果此数为奇数，那么它和 1 进行位与操作的结果就是 1；如果是偶数，结果就是 0。**

**用法二：掩码（判断选项是否可用）**

```javascript
// 掩码中每个选项的值都等于2的幂
var OPTION_A = 1;
var OPTION_B = 2;
var OPTION_C = 4;
var OPTION_D = 8;
var OPTION_E = 16;
// 通过定义这些选项，可以用位或操作创建一个数字来包含多个选项
var options = OPTION_A | OPTION_C | OPTION_D;
//is option A in the list?
if (options & OPTION_A){
//do something
}
//is option B in the list?
if (options & OPTION_B){
//do something
}
```

> [!note] 规则
> **如果该选项未设置则为 0，否则为 1。** 选项值必须是 **2 的幂**，才能保证一位对一个选项、互不干扰。

#### 8.6 原生方法（来源 A）

> [!tip] 三条结论
> 1. **无论怎样优化 JavaScript 代码，它永远不会比 JavaScript 引擎更快，因为引擎都是编译好在浏览器中的。**
> 2. **使用内置的 `Math` 对象进行数学运算更快，而不要自己在 JavaScript 中计算。**
> 3. **API 选择器，如用 CSS 选择器来查询 DOM 文档更快，如 `querySelector()` 和 `querySelectorAll()`。**

### 第 9 章 构建与部署（来源 A）

> [!tip] 本章定位
> 第 1 章"成组脚本"的落地篇：**合并（9.1）→ 预处理（9.2）→ 紧凑（9.3）→ 压缩（9.4）**。
> 注意区分 **紧凑（minify）** 与 **压缩（gzip）**：前者改文件本身，后者改传输编码。

#### 9.1 合并 JavaScript 文件（来源 A）

- **提高网速的准则之一：减少渲染页面所需的 HTTP 请求数。**

> [!warning] 合并时的陷阱（呼应附录 C 第 6 条"分号插入"）
> **如果所有源文件（可能除了最后一个）不是以分号或终止符结束的，那么合并的结果可能不成为有效的 JavaScript 代码。**
> → 这就是为什么每个文件结尾要写分号，尤其以 `(、[、+、-、/` 开头的文件要在**行首**加防御性分号。

#### 9.2 预处理（来源 A）

| 要点 | 说明 |
|---|---|
| 作用 | **预处理不会使 JavaScript 更快**，但**它允许在代码中加入其他语言才有的一些特性**，例如**用条件插入一些测试代码，来衡量应用程序性能** |
| 工具 | **由于没有专门为 JavaScript 设计的预处理器，有必要使用一个词法处理器，如 C 预处理器（`cpp`）** |

```bash
cpp -P -C(不删除注释) -DEBUG(宏) concatenate.js preprocessed.js
```

> [!note] 命令解读
> **预处理 `concatenate.js`，生成 `preprocessed.js`。** 有了它，可以直接在 JavaScript 中使用**宏定义（`#define`、`#undef`）**和**条件编译（`#if`、`#ifdef`、`#ifndef`、`#else`…）**指令。

**条件嵌入/删除测试代码**：

```javascript
// 条件嵌入或删除测试代码
#ifdef DEBUG
	(new YAHOO.util.YUILoader({
		require: ['profiler'],
		onSuccess: function(o) {
		YAHOO.tool.Profiler.registerFunction('foo', window);
	}
	})).insert();
#endif
```

**用预处理实现 JavaScript 断言（include.js）**：

```c
#ifndef _INCLUDE_JS_
#define _INCLUDE_JS_
#ifdef DEBUG
	function assert(condition, message) {
		// Handle the assertion by displaying an alert message
		// possibly containing a stack trace for example.
	}
	#define ASSERT(x, ...) assert(x, ## __VA_ARGS__)
#else
	#define ASSERT(x, ...)
#endif

#endif
```

**使用**：

```javascript
#include "include.js"
function myFunction(arg) {
	ASSERT(YAHOO.lang.isString(argvar), "arg should be a string");
	...
	#ifdef DEBUG
	YAHOO.log("Log this in debug mode only");
	#endif
	...
}
```

> [!note] 收益
> **`ASSERT` 在 release 构建下被展开为空**——**零运行时开销**，这正是"预处理不提速但能省掉调试代码"的含义。

#### 9.3 紧凑（Minification，来源 A）

**定义**：**指剔除一个 JavaScript 文件中一切与运行无关内容的过程**，**包括注释和不必要的空格**。
**该处理通常可将文件尺寸缩减到一半，其下载速度更快。**

**YUI Compressor 提供的功能**：

| # | 功能 | 示例 |
|---|---|---|
| ① | **将局部变量名替换以更短的形式（1 个、2 个字符），以优化后续压缩工作** | — |
| ② | **尽可能将中括号操作符替换为点操作符** | `foo:["bar"]` 替换为 `foo.bar` |
| ③ | **替换字符串中的转义引号** | `'aaa\'bbb'` 变成 `"aaa'bbb"` |

**用法**：

```bash
java -jar yuicompressor-x.y.z.jar myfile.js -o myfile-min.js --charset utf-8
```

#### 9.4 压缩（gzip，来源 A）

**协商流程**：

1. **当浏览器请求一个资源时，通常发送一个 `Accept-Encoding` 的 HTTP 头，让服务器知道传输支持的编码类型。**
2. **`Accept-Encoding` 的取值范围是：`gzip`、`compress`、`deflate`、`identity`。**
3. **如果网页服务器在请求报头中看到这些信息，它将选择适当的编码方法，并通过 `Content-Encoding` 的 HTTP 头通知浏览器。**

> [!note] 性能数据（原样保留，必背）
> **`gzip` 是最流行的编码格式，它通常将有效载荷减少到 70%。**
> **它用于文本压缩；图片等不应该使用 gzip，因为它们已经被压缩，再次试图压缩只会浪费服务器资源。**

> [!info] 建议复习原书图表：第 9 章 - 构建部署流水线（合并 → 预处理 → 紧凑 → gzip）
> 核心结论：**紧凑（约减 50%）与 gzip（再减到 70%）是相乘关系**——原 100KB → 紧凑后 50KB → gzip 后约 35KB。

### 第 10 章 性能分析（来源 A）

#### 10.1 JavaScript 性能分析（来源 A）

##### 1、用 `Date` 对象测量（来源 A）

**比较「创建新元素」与「克隆已有元素」的时间**：

```javascript
var start = new Date(),
count = 10000,
i, element, time;
for (i = 0; i < count; i++) {
	element = document.createElement ('div');
}
time = new Date() - start;
alert('created ' + count + ' in ' + time + 'ms');
start = new Date();
for (i = 0, i < count; i++) {
	element = element.cloneNode(false);
}
time = new Date() - start;
alert('created ' + count + ' in ' + time + 'ms');
```

> [!warning] 原文笔误（照实标注）
> 第二个循环写作 `for (i = 0, i < count; i++)`，中间的 `,` 应为 **`;`**，正确为 `for (i = 0; i < count; i++)`。另 `Var Timer` 的 `Var` 应为小写 `var`。原样保留并标注。
> 另注：**`count` 为 10000**。

**通用化：定义 `Timer` 对象处理时间计算并存储时间值**

```javascript
Var Timer = {
	_data: {},
	start: function(key) {
		Timer._data[key] = new Date();
	},
	stop: function(key) {
		var time = Timer._data[key];
		if (time) {
			Timer._data[key] = new Date() - time;
		}
	},
	getTime: function(key) {
		return Timer._data[key];
	}
};
```

**应用**：

```javascript
Timer.start('createElement');
for (i = 0; i < count; i++) {
	element = document.createElement ('div');
}
Timer.stop('createElement');
alert('created ' + count + ' in ' + Timer.getTime('createElement');
```

##### 2、YUI Profiler（来源 A）

| 能力 | 说明 |
|---|---|
| 定位 | **除了计时功能，还提供了用于函数、对象和构造函数性能分析的接口，还包括性能分析数据的详细报告** |
| 通用定时器 | **YUI 提供一个通用定时器用于收集性能数据；`Profiler` 提供一些静态函数，用于启动和停止定时器，以获取性能数据** |

```javascript
var count = 10000, i, element;
Y.Profiler.start('createElement');
for (i = 0; i < count; i++) {
	element = document.createElement ('div');
}
Y.Profiler.stop('createElement');
alert('created ' + count + ' in ' + Y.Profiler.getAverage('createElement') + 'ms');
```

**函数分析**：**函数分析只需要注册一下，注册的函数被收集性能数据的代码调用。**

```javascript
Y.Profiler.registerFunction("initUI");
```

**对象方法注册**：**许多函数是与对象绑定的，以防止污染全局命名空间；对象方法也可以通过 `registerFunction` 注册，只要将对象作为第二个参数传入。**

```javascript
Y.Profiler.registerFunction("test1", uiTest);
Y.Profiler.registerFunction("test2", uiTest);
```

**批量注册**：**`registerObject` 自动注册绑定到对象的每个方法。**

```javascript
Y.Profiler.registerObject("uiTest", uiTest); // 第一个参数是对象的名字，第二个参数是对象本身，它会分析uiTest的所有方法
```

**获取对象所有属性和方法的辅助代码**：

```javascript
function displayProp(obj){    
    var names="";       
    for(var name in obj){       
       names+=name+": "+obj[name]+", ";  
    }  
    alert(names);  
} 
```

**构造器注册**：**允许注册构造器函数，它可以调用对象的所有实例中的所有方法。**

```javascript
Y.Profiler.registerConstructor("MyWidget", myNameSpace);
```

**报告结构**：

```javascript
 var initUIReport = Y.Profiler.getReport("initUI");
```

> [!note] 报告内容
> **`initUIReport` 包含一个由时间构成的数组，它们按照调用顺序排列**：

```javascript
{
min: 100,
max: 250,
calls: 5,
avg: 120,
points: [100, 200, 250, 110, 100]
};
```

| 字段 | 含义 |
|---|---|
| `min` | 最小耗时 |
| `max` | 最大耗时 |
| `calls` | 调用次数 |
| `avg` | 平均耗时 |
| `points` | **按调用顺序排列的每次耗时数组** |

> [!warning] 原文笔误（照实标注）
> 语料中 `reguisterFunction` 应为 **`registerFunction`**。原样保留并标注。

> [!question] 自测（第 8-10 章）
> 1. 哪四种 API 会造成"二次评估"？慢的根本原因是什么？
> 2. 延迟加载与条件预加载的差别？各自的适用场景？
> 3. 判断奇偶用位运算怎么写？原理是什么？
> 4. 掩码选项的值必须满足什么条件？
> 5. 紧凑和压缩的区别？各自的效果数据？
> 6. 合并文件时为什么必须注意分号？
> 7. `Y.Profiler` 的报告包含哪五个字段？

## 第二部分　来源 B：《JavaScript 设计模式与开发实践》

> [!abstract] 第二部分主线
> **JS 通过原型委托的方式实现对象与对象之间的继承。**（本部分开篇第一句，也是来源 B 的总纲）
> 三章回答三个问题：
> - 第 1 章：**JS 的"面向对象"到底面向对象在哪？** → **动态类型 + **鸭子类型** → 多态 → 封装 → 原型模式**。
> - 第 2 章：**`this` 到底是谁？怎么改？** → **this** 的四指向、丢失的 `this`、**call 与 apply**、`bind`、借用方法。
> - 第 3 章：**函数能玩出什么花样？** → **闭包** 与 **高阶函数**（AOP、**柯里化**、**函数节流**、分时、惰性加载）。
> 一句话：**来源 B 教你"用 JS 的方式写 JS"——不要拿 Java 的类思维写 JS。**

### 第 1 章 面向对象的 JavaScript（来源 B）

> [!tip] 本章定位
> 全书的**世界观章**。核心论证链条：**动态类型 → 鸭子类型 → 多态与生俱来 → 封装靠作用域模拟 → 原型模式（克隆）**。
> 复习建议：把「原型编程的四条基本规则」和「`a.name` 的四级查找链」**能徒手推演**。

#### 1.1 动态类型语言和鸭子类型（来源 B）

##### 1、静态类型 vs 动态类型（来源 B）

| | 静态类型语言 | 动态类型语言 |
|---|---|---|
| 类型确定时机 | **在编译时确定变量类型** | **在运行时，待变量被赋值后，才会有某种类型** |
| 优点 | **能在编译时发现类型不匹配错误，还能优化编译** | **编写代码简洁** |
| 缺点 | **需要程序员依照契约编写程序**；**变量规定数据类型只是辅助手段，不是编程目的**；**类型声明增加更多代码** | **在运行时可能发生和类型相关的错误** |

> [!note] 核心考点：鸭子类型
> **JavaScript 是典型动态语言。由于无需类型检查，可以尝试调用任何对象的任意方法，而无需考虑它原本是否被设计为拥有该方法。**
> **只关注对象的行为，而不关注对象本身**——**也就是关注 HAS-A，而不是 IS-A**。

```javascript
var duck = {
	duckSinging: function() {
		console.log("...");
	}
};

var chicken = {
	duckSinging: function() {
		console.log("...");
	}	
}

var list=[];

var joinList = function(animal) {
	if (animal && typeof animal.duckSining === 'funcion') {
		list.push(animal);
	}
}
joinList(duck);
joinList(chicken);
```

- **不关心加入的是 `duck` 还是 `chicken`，只需关心是否有 `duckSinging` 方法。**

> [!warning] 原文笔误（照实标注）
> 语料代码中方法名与判断串不一致：`duck` / `chicken` 上定义的是 **`duckSinging`**，但 `joinList` 中检查的是 **`animal.duckSining`**（少一个 `g`），且类型串写作 **`'funcion'`**（应为 **`'function'`**）。
> **照原样保留并标注，未替原文修正**——若照抄运行，`joinList` 将永远不 push。

**面向接口编程**：利用这种特性，**不必借助超类型的帮助，就能轻松在动态语言中实现一个原则——"面向接口编程，而不是实现编程"**。

| 举例 | 说明 |
|---|---|
| 栈 | **一个对象若有 `push` 和 `pop` 方法，并且这些方法提供了正确的实现，它就被当做栈来用** |
| 静态语言中 | **需要通过抽象类或接口对象向上转型**；**对象的真正类型隐藏在它的超类后**，这些对象**只能在类型检查系统的"监视"下相互被替换使用** |
| 前提 | **只有对象能被相互替换，才能体现出多态的价值** |

#### 1.2 多态（来源 B）

**定义**：**同一操作用于不同对象上，可以产生不同的解释和不同的执行结果。**
**即给每个对象发送同一个消息，这些对象根据这个消息分别给出不同反馈。**

##### 1.2.1 JavaScript 的多态代码（来源 B）

**不满意的写法（类型分支）**：

```javascript
var makeSound = function(animal) {
	if (animal instanceof Duck) {
		..
	} else if (animal instanceof Chicken) {
		..
	}	
};
var Duck = function() {};
var Chicken = function() {};

makeSound(new Duck());
makeSound(new Chicken());
```

> [!warning] 为什么不满意
> **这样的多态不令人满意——如果后来增加了狗，则需要更改 `makeSound` 函数。**

**多态的思想（必背）**：
1. **把不变的事物与可能改变的事物分离开来**——**`makeSound` 是不变的，但不同动物具体怎么叫是可变的**。
2. **把不变的分割出来，把可变部分封装。**
3. **即开闭原则，给予程序扩展的能力。**

##### 1.2.2 对象的多态性（来源 B）

**① 把不变部分隔离**：

```javascript
var makeSound = function(animal) {
	animal.sound();
};
```

**② 把各自可变部分封装**：

```javascript
var Duck = function() {}
Duck.prototype.sound = function() {
	...
};
var Chicken = function() {}
Chicken.prototype.sound = function() {
	...
}
makeSound(new Duck());
makeSound(new Chicken());
```

##### 1.2.3 类型检查和多态（来源 B）

**以 Java 为例**：**类型检查是在表现对象多态性之前绕不开的话题**。

```java
public class Duck {
	public void makeSound() {
		...
	}
}
public class Chicken {
	public void makeSound() {
		...
	}
}
public class AnimaSound {
	public void makeSound(Duck duck) {
		duck.makeSound();
	}
}
```

```java
AnimaSound as = new AnimaSound();
Duck duck = new Duck();
as.makeSound(duck);
```

> [!note] 静态语言的困境与出路
> **但 `AnimaSound` 只能接受 `Duck` 类型，所以不能传入 `Chicken` 让它叫。**
> 解决办法：**静态类型语言被设计为可以向上转型——这个变量的类型既可以是这个类本身，也可以是这个类的超类**。
> **`Duck` 和 `Chicken` 对象的类型都隐藏在超类 `Animal` 后，之后它们两个类型可以被交换，这是让对象表现多态性的必经之路。**

##### 1.2.4 使用继承得到多态（来源 B）

**使用继承得到多态是让对象表现出多态性的最常用手段。** 上述代码可修改为——**`Duck` 和 `Chicken` 对象继承一个含有 `makeSound` 方法的 `Animal` 抽象类**。

##### 1.2.5 JavaScript 的多态（来源 B）

> [!note] 核心结论（必背）
> **由于 JS 变量类型在运行期是可变的，它既可以是 Duck 类型，也可以是 Chicken 类型，所以 JS 对象的多态性与生俱来。**
> **由于不存在类型耦合，1.2.2 的代码表现出 JS 的多态。**
> → **JS 不需要向上转型、不需要抽象类，因为它压根不检查类型。**

##### 1.2.6 多态在面向对象中的作用（来源 B）

> [!note] 一句话总结
> **多态的根本好处是：不必再向对象询问"你是什么类型"而后根据得到的答案调用对象的某个行为——只管调用就是了，其他一切多态机制会解决。**

#### 1.3 封装（来源 B）

##### 1.3.1 封装数据（来源 B）

**封装目的**：**将信息隐藏**——**不仅隐藏数据，还隐藏实现细节、设计细节以及隐藏对象的类型等**。

**JS 的困境**：**在许多语言的对象系统中，封装数据是由语法解析实现的。但 JavaScript 并没有提供对这些关键字的支持，只能依赖变量的作用域来实现封装特性，而且只能模拟出 `public` 和 `private` 的访问权限。**

```javascript
var myObject = (function() {
	var _name = 'sven'; // 私有变量
	return {
		getName: function() {  // 公开方法
			return _name;
		}
	}
})();
```

> [!note] 三条结论
> 1. **封装使得对象内部的变化对其他对象而言是透明的**——**其他对象或者用户都不关心它的内部实现**。**当我们修改了一个对象时，可以随意修改它的内部实现，只要对外的接口没变化。**
> 2. **封装类型是静态语言中的一种重要的封装方式**，**封装类型是通过抽象类和接口进行的**。许多静态语言的设计模式中，想方设法地隐藏对象的类型。**而在 JavaScript 中，由于它是一种模糊类型的语言，在封装类型方面，JS 没有能力。**
> 3. **通过封装把系统中稳定不变的模式和容易变化的部分隔离开来。**

#### 1.4 原型模式和基于原型继承的 JavaScript 对象系统（来源 B）

> [!abstract] 本节主旨
> **在原型模式中，类不是必须的，对象未必需要从类中创建而来，一个对象可以从另一个对象克隆。**
> **原型模式不单是一种设计模式，也被称为一种编程泛型。**

##### 1.4.1 使用克隆的原型模式（来源 B）

| 要点 | 说明 |
|---|---|
| 定位 | **它是一种创建对象的模式** |
| 常规做法 | **如果想创建一个对象，一般先指定它的类型，然后通过类来创建这个对象** |
| **原型模式的做法** | **不再关心具体类型，而是克隆之前的对象** |
| 适用 | **如果需要一个和之前对象一模一样的对象，就可以使用原型模式** |
| **实现关键** | **语言本身是否提供了克隆** |

**ECMAScript 5 提供了 `Object.create` 方法，可以用来克隆对象**：

```javascript
var Plan = function() {
	this.blood = 100;
	this.attackLevel = 1;
	this.defenseLevel = 1;
}
var plane = new Plane();
plane.blood = 500;
plane.attackLevel = 10;
plane.defenseLevel = 7;

var clonePlane = Object.create(plane);
```

**在不支持 `Object.create` 方法的浏览器中**：

```javascript
Object.create = Object.create || function(obj) {
	var F = function() {};
	F.prototype = obj;
	
	return new F();
}
```

> [!warning] 原文笔误（照实标注）
> 语料中构造函数写作 **`var Plan = function() {...}`**，但下面 `new` 的是 **`new Plane()`**（`Plan` vs `Plane`）。**二者不一致，照实标注，未代为统一。**

##### 1.4.2 克隆是创建对象的手段（来源 B）

1. **原型克隆的对象是一模一样的，但原型模式的目的不是创建一个一模一样的对象，而是提供了一种便捷的方式创建某个类型的对象——克隆只是创建这个对象的过程和手段。**
2. **通过原型模式，创建对象时不再关心对象具体类型名字。**

##### 1.4.5 JavaScript 中的原型继承（来源 B）

> [!note] 原型编程的四条基本规则（必背，能默写）
> 1. **所有的数据都是对象**
> 2. **要得到一个对象，不要通过实例化类，而是找到一个对象作为原型并克隆它**
> 3. **对象会记住它的原型**
> 4. **如果对象无法响应某个请求，它会把这个请求委托给它自己的原型**

**① 所有的数据都是对象**

- **在 JS 设计时，引入两套类型机制：基本类型和对象类型。** 基本类型包括：**`undefined`、`number`、`boolean`、`string`、`function`、`object`**——**这并不是一个好的想法**。**按照 JS 本意，除了 `undefined`，一切其他都应该是对象。其他的基本数据类型通过"包装类"的方式变成对象类型数据来处理。**
- **不能说在 JS 中所有的数据都是对象，但大部分是。JS 中有一个根对象，所有对象都来源于这个根对象。**
- **JS 中的根对象是 `Object.prototype` 对象**——**`Object.prototype` 对象是一个空的对象**。**在 JS 中遇到的每个对象，实际上都是从 `Object.prototype` 对象克隆而来，`Object.prototype` 对象就是它们的原型。**

```javascript
var obj1 = new Object();
var obj2 = {};
```

```javascript
Object.getPrototypeOf(obj1) === Object.prototype   /// true
```

**② 要得到一个对象，不要通过实例化类，而是找到一个对象作为原型并克隆它**

- **在 JS 内部，不需要关心克隆的细节，这是引擎内部完成的**；**所需做的就是显式调用 `var obj1 = new Object();` 和 `var obj2 = {};`**——**此时，引擎内部会从 `Object.prototype` 上面克隆出一个对象出来**。

**用 `new` 从构造器中得到对象**：

```javascript
function Person(name) {
	this.name = name;
};
Person.prototype.getName = function() {
	return this.name;
};
var a = new Person('sven')
Object.getPrototypeOf(a) === Person.prototype // true
Object.getPrototypeOf(a) === Object.prototype // false
```

> [!note] 关键辨析（必背）
> **在 JS 里没有类的概念**——**这里的 `Person` 不是类，而是函数构造器**。**JS 的函数既可以作为普通函数被调用，也可以作为构造器被调用。当使用 `new` 来调用函数时，此时的函数就是一个构造器。**
> **用 `new` 运算符来创建对象的过程，实际上也只是先克隆 `Object.prototype` 对象，再进行一些其他额外操作的过程（可能不一定每次都是克隆，因为内存问题）。**

**③ 对象会记住它的原型**

- **如果请求可以在一个链条中依次往后传递，那么每个节点都必须知道它的下一个节点。**
- **就 JS 来说，其实不能说"对象有原型"，而只能说"对象的构造器有原型"。对于"对象把请求委托给它自己的原型"，更好的说法是——对象把请求委托给它的构造器的原型。**

**`__proto_`**（语料写作 `_proto_`）：**JS 给对象提供了一个 `__proto__` 的隐藏属性**，**某个对象的 `__proto__` 属性默认会指向它的构造器的原型对象，即 `{Constructor}.prototype`**。**在一些浏览器中 `__proto__` 被公开**，可在 Chrome 或 Firefox 上验证：

```javascript
var a = new Object();
a._proto_ === Object.prototype // true
```

> [!note] 纽带关系
> **`__proto__` 就是对象跟"对象构造器的原型"联系的纽带**——**正因为对象要通过 `__proto__` 属性来记住它的构造器的原型。当创建一个 Object 对象时，需要手动给 obj 对象设置正确的 `__proto__` 指向**：

```javascript
obj._proto_ = Constructor.prototype;
```

> **`obj.__proto__` 指向 `Person.prototype`，而不是原来的 `Object.prototype`。**

**④ 如果对象无法响应某个请求，它会把这个请求委托给它自己的原型**

> [!note] 为什么需要"可以指向别处"
> **在 JS 中，每个对象都是从 `Object.prototype` 对象克隆而来。如果这样，只能得到单一的继承关系（每个对象都继承自 `Object.prototype`），这样的对象系统显然非常受限制。**
> **实际上，虽然 JS 对象最初都是从 `Object.prototype` 对象克隆而来，但对象构造器的原型并不仅限于 `Object.prototype` 上，而是可以动态指向其他对象。**
> **这样一来，当对象 a 需要借用对象 b 的能力时，可以有选择性地把对象 a 的构造器的原型指向对象 b，从而达到继承效果。**

```javascript
var obj = {name: 'sven'};
var A = function() {};
A.prototype = obj;
var a=new A();
a.name // 输出 sven
```

**执行过程（三步）**：

| 步骤 | 动作 |
|---|---|
| a | **首先，尝试遍历对象 a 中的所有属性，但没有找到 `name` 这个属性** |
| b | **查找 `name` 属性的这个请求被委托给对象 a 的构造器的原型，它被 `a.__proto__` 记录着并且指向 `A.prototype`，而 `A.prototype` 被设置为对象 `obj`** |
| c | **在对象 `obj` 中找到了 `name` 属性** |

**模拟"类继承类"**：

```javascript
var A = function(){};
A.prototype = {name: 'sven'};

var B = function(){};
B.prototype = new A();

var b = new B();
b.name // 输出sven
```

**指向过程（四级链）**：

| 步骤 | 动作 |
|---|---|
| a | **首先遍历对象 b 中的所有属性，但没找到 `name`** |
| b | **查找 `name` 属性的请求被委托给对象 b 的构造器的原型，它被 `b.__proto__` 记录着并且指向 `B.prototype`，而 `B.prototype` 被设置为一个通过 `new A()` 创建出来的对象** |
| c | **在该对象中依然没有找到 `name` 属性，于是请求被继续委托给这个对象构造器的原型 `A.prototype`** |
| d | **在 `A.prototype` 中找到** |

**链的终点**：**当尝试访问对象 a 的 `address` 属性，而对象 b 和它的构造器的原型上都没有 `address` 属性，这个请求最终会传递到哪里？**

> [!note] 答案
> **最终请求被传递到构造器原型 `Object.prototype`**——**显然 `Object.prototype` 也没有 `address` 属性，但 `Object.prototype` 的原型是 `null`，说明这时候原型链已经没有别的节点了。**
> **所以该请求就到此打住，`a.address` 返回 `undefined`。**

```javascript
a.address  // 输出:undefined
```

> [!info] 建议复习原书图表：第 1 章 - 原型链查找示意图（`b → B.prototype → A.prototype → Object.prototype → null`）
> 核心结论：**原型继承的本质是"委托"而非"复制"**——**对象自己没有，就顺着 `__proto__` 往上问；问到 `null` 就返回 `undefined`。** 这与来源 A 第 2 章"原型链越深，成员解析越慢"是同一件事的**两面**：一面是能力，一面是成本。

##### 1.4.6 原型继承的未来（来源 B）

- **`Object.create` 创建对象比构造函数创建对象慢**（注意：这是 1.4.6 给出的性能提示，与 1.4.1 把它作为推荐克隆手段并不冲突——**能力 vs 速度**）。
- **`Object.create(null)` 可以创建出没有原型的对象。**

> [!warning] 语料说明
> 语料中本节（1.4.6）**仅两行**，`1.4.3` / `1.4.4` 编号**在语料中缺失**（直接从 1.4.2 跳到 1.4.5）。**章节编号缺失如实标注，不补写内容。**

> [!question] 自测（第 1 章）
> 1. 静态类型 vs 动态类型的取舍？鸭子类型的核心是 HAS-A 还是 IS-A？
> 2. 为什么说"JS 的多态性与生俱来"？
> 3. 封装数据在不依赖语法关键字的 JS 里靠什么实现？
> 4. 原型编程的四条基本规则是什么？
> 5. JS 的根对象是谁？`Object.prototype` 的原型是什么？
> 6. `new Person()` 时，`Person` 是类吗？它是什么？
> 7. `a.__proto__` 指向谁？
> 8. `b.name` 在 `B.prototype = new A()` 下经过几级查找？查不到时终点在哪？

### 第 2 章 this、call 和 apply（来源 B）

> [!tip] 本章定位
> **`this` 是 JS 最容易翻车的概念。** 一句话定调：**`this` 总是指向一个对象，具体指向哪个对象是在运行时基于函数的执行环境动态绑定的，而非函数被声明时的环境。**
> 主线：**四种指向（2.1.1）→ 丢失的 `this`（2.1.2）→ `call`/`apply`（2.2.1-2.2.2）→ `bind`（2.2.3）→ 借用方法（2.2.3）**。

#### 2.1 this（来源 B）

> [!abstract] 总纲（必背）
> **`this` 总是指向一个对象，具体指向哪个对象是在运行时基于函数的执行环境动态绑定的，而非函数被声明时的环境。**

#### 2.1.1 this 指向（来源 B）

**大致分为 4 种**：

| # | 调用方式 | `this` 指向 |
|---|---|---|
| ① | **作为对象的方法调用** | **该对象** |
| ② | **作为普通函数调用** | **全局对象（浏览器中为 `window`）** |
| ③ | **构造器调用** | **通常情况下指向返回的这个对象**（有例外，见下） |
| ④ | **`Function.prototype.call` 或 `Function.prototype.apply` 调用** | **动态改变为传入的对象** |

##### 2、作为对象的方法调用（来源 B）

**当函数作为对象的方法被调用时，`this` 指向该对象**：

```javascript
var obj = {
	a: 1,
	getA: function() {
		alert(this == obj); //输出true
		alert(this.a); // 输出1
	}
};
obj.getA();
```

##### 3、作为普通函数调用（来源 B）

**当函数不作为对象的属性被调用时，也就是普通函数调用——此时的 `this` 总是指向全局对象；在 JS 中，这个全局对象是 `window` 对象。**

```javascript
window.name = 	'globalName';
var getName = function() {
	return this.name;
};
getName();  // 输出globalName
```

**或（方法被"拔出"后调用）**：

```javascript
window.name = 	'globalName';
var myObj = {
	name: 'sven',
	getName: function() {
		return this.name;
	}		
}
var getName = myObject.getName;
getName();  // 输出globalName
```

> [!warning] 原文笔误（照实标注）
> 语料中定义的对象名为 **`myObj`**，但下面取方法时写作 **`myObject.getName`**，二者不一致。原样保留并标注。

##### 4、构造器调用（来源 B）

**① 通常情况**：**构造器里的 `this` 指向返回的这个对象**。

```javascript
var myClass = function() {
	this.name = 'sven';
}
var obj = new MyClass();
alert(obj.name) // 输出sven
```

**② 例外（重要考点）**：**当用 `new` 调用构造器时，如果构造器显式返回一个 `object` 类型的对象，那么此运算结果最终会返回这个对象，而不是之前期待的 `this`。**

```javascript
var myClass = function() {
	this.name = 'sven';
	return { // 显示返回一个对象
		name: 'anne'
	}
}
var obj = new MyClass();
alert(obj.name) // 输出anne
```

**③ 不会出问题的情况**：**如果构造器不显式返回任何数据，或显式返回一个非对象类型的数据，就不会有任何问题。**

```javascript
var myClass = function() {
	this.name = 'sven';
	return 'anne'; // 返回string
}
var obj = new MyClass();
alert(obj.name) // 输出sven
```

> [!note] 记忆表
> | 构造器 `return` | `new` 的结果 |
> |---|---|
> | 无 `return` / 返回非对象（`string`、`number`…） | **`this`（新对象）** |
> | 返回 `object` 类型 | **那个对象** |
>
> 另注：语料中构造函数赋给 **`myClass`**（小写 c），`new` 的却是 **`MyClass`**（大写 C）。**原文大小写不一致，照实标注。** 另"显示返回"应为"**显式**返回"。

##### 5、`Function.prototype.call` 或 `Function.prototype.apply` 调用（来源 B）

**它们可以动态地改变传入函数的 `this`**：

```javascript
var obj1 = {
	name: 'sven',
	getName: function() {
		return this.name;
	}		
}

var obj2 = {
	name: 'anne'
};

obj1.getName(); // 输出sven
obj1.getName().call(obj2) // 输出anne
```

> [!warning] 原文笔误（照实标注）
> 语料写作 `obj1.getName().call(obj2)`——**多了一对括号**：`getName()` 先执行返回字符串 `'sven'`，再对字符串调 `.call` 会报错。正确应为 **`obj1.getName.call(obj2)`**。原样保留并标注。

#### 2.1.2 丢失的 this（来源 B）

**问题代码**：

```javascript
var obj = {
	name: 'sven',
	getName: function() {
		return this.name;
	}		
}
obj.getName(); // 输出sven
var getName2 = obj.getName();
getName2(); // 输出undefined
```

> [!note] 解释（必背）
> **当调用 `obj.getName` 时，`getName` 方法是作为 `obj` 对象的属性被调用的，此时 `this` 指向 `obj` 对象。**
> **当用另一个变量 `getName2` 来引用 `obj.getName` 并调用 `getName2` 时，此时是普通函数调用，`this` 指向的是全局 `window`，所以执行结果是 `undefined`。**

> [!warning] 原文笔误（照实标注）
> 语料写作 `var getName2 = obj.getName();`（带括号），这样 `getName2` 拿到的是**返回值 `'sven'`**（字符串），再调用会报错，不会输出 `undefined`。正确应为 **`var getName2 = obj.getName;`**（不带括号）。原样保留并标注。

##### 2、`document.getElementById` 的短名陷阱（来源 B，经典案例）

**可以工作的写法**：

```javascript
var getId = function(id) {
	return document.getElementById(id);
};
getId('div1');
```

**不行的写法**：

```javascript
var getId = document.getElementById;
getId('div1');
```

```html
<html>
	<body>
		<div id="div1">xxx</div>		
	</body>
	<script>
		var getId = document.getElementById;
		getId('div1');
	</script>
</html>
```

> [!warning] 为什么会抛异常（核心）
> **这是因为引擎的 `document.getElementById` 内部实现需要用到 `this`。**
> **这个 `this` 本来被期望指向 `document`**——**当 `getElementById` 方法作为 `document` 对象的属性被调用时，方法内部的 `this` 确实是指向 `document` 的。**
> **但当用 `getId` 来引用 `document.getElementById` 之后再调用 `getId`，此时就成了普通函数调用，函数内部的 `this` 指向了 `window`，而不是原来的 `document`。**

##### 3、用 `apply` 修正（来源 B）

```javascript
document.getElementById = (function(func) {
	return function() {
		return func.apply(document, arguemnts);
	}
})(document.getElementById);
var getId = document.getElementById;
var div = getId('div1');
alert(div.id); // 输出 div1
```

> [!note] 手法解析
> 用**立即调用的函数表达式**把原 `getElementById` 存进 `func`，再返回一个**永远用 `document` 作接收者**的新函数覆盖它。
> 这样即使被"拔出"成短名，`this` 也永远是 `document`。

> [!warning] 原文笔误（照实标注）
> 语料写作 **`arguemnts`**，正确应为 **`arguments`**。原样保留并标注。

#### 2.2 call 和 apply（来源 B）

- **ECMAScript 3 给 `Function` 的原型定义了两个方法：`Function.prototype.call` 和 `Function.prototype.apply`。**

#### 2.2.1 call 和 apply 区别（来源 B）

| | `apply` | `call` |
|---|---|---|
| 参数个数 | **接受两个参数** | **传入的参数数量不固定** |
| 第一个参数 | **指定函数体内 `this` 对象的指向** | **同左，代表函数体内的 `this` 指向** |
| 第二个参数 | **一个带下标的集合**（**可以为数组，也可以为类数组**）；**`apply` 方法把这个集合中的元素作为参数传递给被调用的函数** | **从第二个参数开始往后，每个参数被依次传入函数** |
| 使用场景 | **参数数量不确定时更方便** | 参数数量确定时可读性好 |

```javascript
var func = function(a, b, c) {
	alert([a,b,c]); // 输出[1,2,3]
};

func.apply(null, [1,2,3]);
```

```javascript
var function = function(a, b, c) {
	alert([a,b,c]); // 输出[1,2,3]
};
func.call(null, 1,2,3);
```

> [!note] 两条重要结论
> 1. **当调用一个函数时，JS 的解释器并不会计较形参和实参在数量、类型以及顺序上的区别——JavaScript 的参数在内部就是用一个数组来表示的。从这个意义上来说，`apply` 比 `call` 的使用效率更高**，**不必关心具体有多少参数被传入函数，只要用 `apply` 一股脑推过去就可以了**。
> 2. **`call` 是包装在 `apply` 上面的语法糖。**

> [!warning] `this` 为 `null` 时
> **当使用 `call` 或 `apply` 的时候，如果我们传入的第一个参数为 `null`，函数体内的 `this` 会指向默认的宿主对象，在浏览器中则是 `window`。**

```javascript
var func = function(a, b, c) {
	alert(this === window); // true	
};
func.apply(null, [1,2,3]);
```

> [!warning] 原文笔误（照实标注）
> `call` 示例中写作 `var function = function(a, b, c) {...}`，**`function` 是保留字，不能作变量名**（应为 `var func = ...`），且下面调用的是 `func.call`。原样保留并标注。

#### 2.2.2 call 和 apply 的用途（来源 B）

##### 1、改变 this 指向（来源 B）

```javascript
var obj1 = {
	name: 'sven'
};

var obj2 = {
	name: 'anne'
};

window.name = 'window';

var getName = function() {
	alert(this.name);
}

getName();  // 输出: window
getName.call(obj1); // 输出: sven
getName.call(obj2); // 输出: anne
```

> [!note] 等价关系
> **当执行 `getName.call(obj1)` 这句代码时，`getName` 函数体内的 `this` 就指向 `obj1` 对象**，所以 `var getName = function() { alert(this.name); }` **相当于** `var getName = function() { alert(obj1.name); }`。

##### 2、事件函数里的嵌套函数（来源 B，高频翻车点）

**问题**：**假如事件函数有一个内部函数 `func`，在事件内部调用 `func`，`func` 函数体内的 `this` 就指向了 `window`，而不是预期的 DOM 元素。**

```javascript
document.getElementById('div1').onclick = function() {
	alert(this.id); // 输出div1
	var func = function() {
		alert(this.id);  // 输出 undefined
	}
	func();
};
```

**用 `call` 修正**：

```javascript
document.getElementById('div1').onclick = function() {
	alert(this.id); // 输出div1
	var func = function() {
		alert(this.id);  // 输出 div1		
	}
	func.call(this);
};
```

> [!tip] 通用处方
> 嵌套函数不会继承外层 `this`。三种修法：**① `var self = this;`（最常用）② `func.call(this)` ③ `func.bind(this)`**。

#### 2.2.3 Function.prototype.bind（来源 B）

**作用**：**大部分浏览器实现了内置的 `Function.prototype.bind`，用来指定函数内部的 `this` 指向。也可以模拟一个 `Function.prototype.bind`。**

```javascript
Function.prototype.bind = function(context) {
	var self = this; // 保存原函数
	return function() { // 返回一个新的函数
		return self.apply(context, arguments);  // 当执行新函数式，会把之前传入的context当做新函数体内的this
	}
};
```

```javascript
var obj = {
	name: 'sven'
};
var func = function() {
	alert(this.name);
}.bind(obj);  // 输出 sven
func();
```

**内部机制（三步，必背）**：

1. **通过 `Function.prototype.bind` 来"包装" `func` 函数，并且传入一个对象 `context` 作为参数，这个 `context` 对象就是想要修正的 `this` 对象。**
2. **在 `Function.prototype.bind` 的内部实现中，先把 `func` 函数的引用保存起来，然后返回一个新的函数。**
3. **当我们执行 `func` 函数时，实际上执行的是这个刚刚返回的新函数；在新函数内部，`self.apply(context, arguments)` 这句才是执行原来的 `func` 函数，并且指定 `context` 对象为 `func` 函数体内的 `this`。**

> [!info] 建议复习原书图表：第 2 章 - `bind` 的包装关系图
> 核心结论：**`bind` 不做调用，只做"预绑定 + 返回新函数"**——它是 `apply` 的**延迟版**（`apply` 立刻执行，`bind` 返回一个执行时自动 `apply` 的函数）。这也是它能用来做**柯里化**的原因（见附录 C.4 第 26 条）。

#### 2.2.4 借用其他对象的方法（来源 B）

> [!abstract] 本节主旨
> **`call`/`apply` 的第二大用途：让一个对象"借用"另一个对象的方法**（本书称之为"借用其他对象的方法"）。

##### 1、使用下面的方法实现继承（来源 B）

```javascript
var A = function(name) {
	this.name = name;
};

var B = function() {
	A.apply(this, arguments);
}

B.prototype.getName = function()  {
	return this.name;
}

var b = new B('sven');
b.getName(); // 输出sven
```

> [!note] 机制
> `B` 的构造器里 `A.apply(this, arguments)` —— **把 `A` 的构造器体"借"过来，在 `this`（即新建的 `B` 实例）上执行一遍**，从而把 `A` 的实例属性复制/初始化到 `B` 的实例上。
> 这就是**构造函数继承（借用构造器）**——它**只继承实例属性，不继承原型**（原型部分要靠 `B.prototype = new A()` 之类的原型链方案，见第 1 章 1.4.5）。

> [!warning] 编号说明（照实标注）
> 语料中"**2.2.3 `Function.prototype.bind`**"之后，下一节编号仍写作"**2.2.3 借用其他对象的方法**"——**两个 2.2.3 重复**。本笔记将其顺延为 **2.2.4** 以便区分，**原文编号重复如实标注**。

> [!question] 自测（第 2 章）
> 1. `this` 的四种指向分别是什么？
> 2. 构造器 `return` 一个对象 / 返回非对象 / 不返回，三种情况 `new` 的结果各是什么？
> 3. "丢失的 this"是怎么产生的？`document.getElementById` 短名为什么会抛异常？怎么用 `apply` 修？
> 4. `call` 与 `apply` 的参数差别？为什么说 `call` 是 `apply` 的语法糖？
> 5. `call/apply` 第一个参数传 `null` 会怎样？
> 6. 事件里的嵌套函数 `this` 指向谁？怎么修（三种方法）？
> 7. `bind` 的内部实现三步是什么？`bind` 和 `apply` 的关键区别？
> 8. `A.apply(this, arguments)` 在 `B` 构造器里实现了什么？它继承了原型吗？

### 第 3 章 闭包和高阶函数（来源 B）

> [!tip] 本章定位
> **来源 B 的"内功章"。** **闭包** 讲**变量的作用域与生命周期**；**高阶函数** 讲**函数当参数/当返回值**，并给出五个杀手级应用：**AOP、**柯里化**、反柯里化、**函数节流**、分时、惰性加载**。
> 与来源 A 的连接：**闭包好用，但来源 A 第 2 章会告诉你它让激活对象无法销毁、作用域链变长**——**本章是"能力"，第 2 章是"账单"。**

#### 3.1 闭包（来源 B）

##### 3.1.1 变量的作用域（来源 B）

**作用域 = 变量的有效范围。**

| 声明方式 | 结果 |
|---|---|
| **在函数中声明一个变量，并没有带 `var`** | **这个变量就会是全局变量**，**容易引起冲突** |
| **带 `var`** | **局部变量，在函数外访问不到** |

**函数创建函数作用域**：**在 JS 中，函数可以用来创建函数作用域。此时，函数里面可以看到外面的变量，但外面看不到里面**——**这是因为（原型/作用域）链的原因逐层向外搜索。**

```javascript
var a=1;
var func1 = function() {
	var b=2;
	var func2=function() {
		var c= 3;
		alert(b); // 2
		alert(a); // 1
	};
	func2();
	alert(c); // undefined		
};
func1();
```

> [!warning] 原文表述存疑（照实标注）
> 语料写"**这是因为原型模式的作用链的原因逐层想外搜索**"——此处说"**原型模式**"应为"**作用域链**"（原型链管的是对象成员查找，与这里的变量查找不是一回事）。**原文表述不准确，如实标注。**

##### 3.1.2 变量的生命周期（来源 B）

**除了变量的作用域外，另一个和闭包相关的概念就是变量的生命周期。**

| 变量 | 生命周期 |
|---|---|
| **全局变量** | **永久的，除非主动销毁** |
| **函数内 `var` 声明的变量** | **随函数退出，变量被销毁** |

**但（例外）—— 闭包让局部变量"活下来"**：

```javascript
var func = function() {
	var a = 1;
	return function() {
		a++;
		alert(a);
	}
}
var f=func();
f(); //2
f(); // 3
f();// 4
```

> [!note] 机制（必背）
> **当退出时，局部变量 `a` 并没有消失。这是因为当执行 `var f = func();` 时，`f` 返回一个匿名函数的引用，它可以访问到 `func()` 被调用时的环境，而局部变量 `a` 一直在这个环境中。**
> **这里产生了一个闭包结构，局部变量的生命看起来被延续了。**

**经典翻车：循环里的闭包（点击第 N 个 div 弹出 N）**

```html
<html>
	<body>
		<div>1</div>
		<div>2</div>
		<div>3</div>
		<div>4</div>
		<div>5</div>
		<script>
			var nodes = document.getElementByTagName("div");
			for (var i=0, len=nodes.length ; i<len ; i++) {
				nodes[i].onclick=function() {
					alert(i);
				}
			}
		</script>
	</body>
</html>
```

> [!warning] 结果：无论点哪个，都弹出 5
> **因为 div 节点的 `onclick` 是异步触发的，当事件触发时，`for` 循环已经结束，此时变量 `i` 的值就是 5。**
> **所以 div 在 onclick 事件函数中顺着作用域链从内到外查找变量 `i` 时，查找到的值总是 5。**

**解决方法**：**在闭包的帮助下，把每次循环的 `i` 值都封闭起来。当在事件函数中顺着作用域链从内到外查找变量 `i` 时，会先找到被封闭在闭包环境中的 `i`。**

```javascript
var nodes = document.getElementByTagName("div");
for (var i=0, len=nodes.length ; i<len ; i++) {
	(function(i) {
		nodes[i].onclick=function() {
			alert(i);
		}
	})(i);
}
```

> [!note] 语法说明（原文原话）
> **这种方式表示声明一个匿名函数，第二个 `()` 表示并执行它**：

```javascript
(function() {...})()
```

> [!warning] 原文笔误（照实标注）
> 语料中写作 **`document.getElementByTagName`**，正确 API 应为 **`document.getElementsByTagName`**（缺 `s`）。与来源 A 第 1 章语料的同类脱字一致。原样保留并标注。

##### 3.1.3 闭包的更多作用（来源 B）

###### 1、封装变量（来源 B）

**闭包可以帮助把一些不需要暴露在全局的变量封装成"私有变量"。**

**原始 `mult`**：接收 number 类型参数并返回它们的乘积。**对于相同的参数来说，每次都进行计算是一种浪费，可以加入缓存机制来提高函数的性能。**

```javascript
var mult = function() {
	var a = 1;
	for (var i=0, l=arguments.length; i<l ; i++) {
		a = a*arguemnts[i];
	}
	return a;
}
```

**加入全局缓存（第一版）**：

```javascript
var cache = {},
var mult = function() {
	var args = Array.prototype.join.call(arguments, ',');
	if (cache[args]) {
		return cache[args];
	}
	var a = 1;
	for (var i=0, l=arguments.length; i<l ; i++) {
		a = a*arguemnts[i];
	}
	return cahce[args] = a;
};
alert(mult(1,2,3)); // 6
alert(mult(1,2,3)); // 6
```

**用闭包把 `cache` 收进函数内部（第二版）**：

```javascript
var mult = (function() {
	var cache  = {};
	return function() {
		var args = Array.prototype.join.call(arguments, ',');
		if (cache[args]) {
			return cache[args];
		}
		var a = 1;
		for (var i=0, l=arguments.length; i<l ; i++) {
			a = a*arguemnts[i];
		}
		return cahce[args] = a;
    }
})();
```

**再提炼出独立的计算函数（第三版）**：

```javascript
var mult = (function() {
	var cache  = {};
	var caculate = function() {
		var a = 1;
		for (var i=0, l=arguments.length; i<l ; i++) {
			a = a*arguemnts[i];
		}
		return a;
	}
	
	return function() {
		var args = Array.prototype.join.call(arguments, ',');
		if (cache[args]) {
			return cache[args];
		}
		return cache[args] = caculate.apply(null, arguments);
    }
})();
```

> [!note] 重构思想（原文原话）
> **提炼函数是重构的一种方式。如果在一个大函数中有一些代码块能独立出来，常常把这些代码块封装在独立的小函数里，利于复用。如果这些小函数不需要在其他地方使用，最好用闭包把它们封装。**

> [!warning] 原文笔误（照实标注）
> 语料多处写作 **`arguemnts`**（应为 `arguments`）、**`cahce`**（应为 `cache`）、**`caculate`**（应为 `calculate`，但作为标识符可自洽，仅拼写非标准）。原样保留并标注。

###### 2、延续局部变量的寿命（来源 B）

**`img` 对象常用于数据上报**：

```javascript
var report = function(src) {
	var img = new Image();
	img.src = src;
};
report('http://xxx.com/getUserInfo');
```

> [!warning] 问题（真实案例）
> **在一些低版本浏览器中，`report` 函数并不是每次都成功发起 HTTP 请求。**
> **丢失数据的原因是：`img` 是 `report` 函数中的局部变量，当 `report` 函数的调用结束后，`img` 局部变量随即被销毁——或许此时还没来得及发出 HTTP 请求，所以此请求会丢失掉。**

**把 `img` 变量用闭包封装（让它活下来）**：

```javascript
var report = (function() {
	var imgs = [];
	return function(src) {
		var img = new Imag();
		imgs.push(img);
		img.src = src;
	}
})();
```

> [!note] 机制
> `imgs` 数组被闭包持有 → 每次上报的 `img` 都被 push 进去 → **引用不消失，图片请求不会在中途被 GC 掉**。

> [!warning] 原文笔误（照实标注）
> 语料写作 **`new Imag()`**，应为 **`new Image()`**。原样保留并标注。

##### 3.1.4 闭包和面向对象设计（来源 B）

> [!note] 核心对比（必背）
> **过程与数据的结合是形容面向对象中的"对象"经常使用的表达——对象以方法的形式包含了过程，而闭包则是在过程中以环境的形式包含了数据。**
> **通常，面向对象思想用闭包也能实现。**

**闭包写法**：

```javascript
var extent = function() {
	var value = 0;
	return {
		call: function() {
			value++;			
		}
	};
}
var extent = extent();
extent.call(); // 1
extent.call(); // 2
extent.call(); // 3
```

**对象字面量写法**：

```javascript
var extent =  {
	var value = 0;
	call: function() {
		this.value++
	}
}
extent.call(); // 1
extent.call(); // 2
extent.call(); // 3
```

**构造器 + 原型写法**：

```javascript
var Extent = function() {
	this.value = 0;
}
Extent.prototype.call = function() {
	this.value++;
}
var extent = new Extent();
extent.call(); // 1
extent.call(); // 2
extent.call(); // 3
```

> [!warning] 原文笔误（照实标注）
> 第二段"对象字面量写法"里写了 **`var value = 0;`** —— **对象字面量中不能用 `var` 声明属性**，且原句末尾注释的输出（`1/2/3`）在该写法下也无从体现（`call` 没有返回值）。**原文代码无法运行，如实标注，未代为改写。**

##### 3.1.6 闭包与内存管理（来源 B）

| 要点 | 说明 |
|---|---|
| 基本规则 | **局部变量本应该在退出时候解除引用，但如果局部变量被封闭在闭包形成的环境中，那么这个局部变量就能一直生存下去** |
| 主动回收 | **如果将来要回收这些变量，手动设置为 `null`** |
| **循环引用风险** | **闭包使用时容易形成循环引用** |
| **DOM 泄漏（关键）** | **如果闭包的作用域链中保存着一些 DOM 节点，可能造成内存泄露** |
| **根因（IE）** | **因为在 IE 中，DOM 的实现使用 C++ 以 COM 对象实现，而 COM 对象的垃圾回收机制使用引用计数策略**；**在该策略下，如果两个对象形成循环引用，那么这两个对象都无法回收** |
| **解法** | **需要将循环引用中的变量设置为 `null`，此时垃圾回收器下次运行时，就会收集这些值并回收它们的内存** |

> [!warning] 编号说明（照实标注）
> 语料中 **3.1.4 之后直接是 3.1.6，`3.1.5` 缺失**。原书该节应为"闭包与内存管理"之前的内容，**语料缺失如实标注，不补写。**

> [!info] 建议复习原书图表：第 3 章 - 闭包形成的作用域链示意图（`Activation(closure) → Activation(outer) → Global`）
> 核心结论：**闭包 = 函数 + 它被创建时的环境**；**环境不释放，是因为"引用还在闭包的 `[[Scope]]` 里"**——这与来源 A 第 2 章 2.3 节的图是同一张图，两边对照看。

#### 3.2 高阶函数（来源 B）

**定义**：**指至少满足下面条件之一的函数**：

1. **函数可以作为参数被传递**
2. **函数可以作为返回值输出**

**JavaScript 中的函数满足该条件。**

##### 3.2.1 函数作为参数传递（来源 B）

> [!abstract] 意义
> **当函数作为参数传递，代表可以抽离一部分容易变化的业务逻辑，把这部分业务逻辑放在函数参数中，这样就可以分离代码中不变和可变的部分。其中一个重要的场景就是回调函数。**

###### 2、回调函数（来源 B）

**异步场景**：**在 Ajax 异步请求中，回调函数经常使用。想在 Ajax 请求返回后做一些事情，但又不知道请求返回的时间，最常见的方案就是把 `callback` 函数当做参数传入发起 Ajax 请求的方法中，待请求完成后执行 `callback` 函数。**

**同步场景也可以"委托"**：**当一个函数不适合执行一些请求时，也可以把这些请求封装成一个函数，并把它作为参数传递给另外一个函数，"委托"给另一个函数执行。**

**例子：创建 100 个 div 并隐藏**

**难复用的写法**：

```javascript
var appendDiv = function() {
	for (var i=0 ; i<100 ; i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
		div.style.display = 'none';
	}
};
appendDiv();
```

> [!note] 问题（原文原话）
> **`appendDiv` 成为一个难以复用的函数，因为 `div.style.display = 'none';` 是硬编码的。** 于是把它抽出来，用回调函数形式传入：

```javascript
var appendDiv = function(callback) {
	for (var i=0 ; i<100 ; i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
		if (typeof callback === 'function') {
			callback(div);
		}
	}
};
appendDiv(function(node) {
	node.style.display = 'none';
});
```

**`Array.prototype.sort` 也是同一思想**：

```javascript
// 从小到大
[1,4,3].sort(function(a,b) {
	return b-a;
})
```

> [!note] 拆分（原文原话）
> **`Array.prototype.sort` 接受一个函数作为参数，这个函数封装了数组元素的排序规则。**
> **目的是对数组排序，这是不变部分；而使用什么规则去排序，则是可变部分。把可变部分封装在函数里，动态传入 `Array.prototype.sort`。**

##### 3.2.2 函数作为返回值输出（来源 B）

- **让函数返回一个可执行的函数，意味着运算过程是可延续的。**

###### 2、判断数据类型（来源 B）

**更好的判定方式**：**用 `Object.prototype.toString` 来计算。`Object.prototype.toString.call(obj)` 返回一个字符串**——**比如 `Object.prototype.toString.call([1,2,3])` 总是返回 `"[object Array]"`，而 `Object.prototype.toString.call("str")` 总是返回 `"[object String]"`。**

```javascript
var isString = function(obj) {
	return Object.prototype.toString.call(obj) === '[object String]';
}
var isArray = function(obj) {
	return Object.prototype.toString.call(obj) === '[object Array]';
}
```

**抽象成返回函数的高阶函数**：

```javascript
var isType = function(type) {
	return function(obj) {
		return Object.prototype.toString.call(obj) === '[object '+type+']';
	}
}
```

```javascript
var isString = isType('String');
var isArray = isType('Array');
```

```javascript
// 判断是否为数组
isArray([1,2,3]);
```

**批量注册**：

```javascript
var Type = {};
for (var i=0, type; type=['String', 'Array', 'Number'][i++];) {
	(function(type) {
		Type['is'+type] = function(obj) {
			return Object.prototype.toString.call(obj) === '[object '+type+']';
		}
	})(type);
};
Type.isArray([]); //输出true
Type.isString([]); // 输出false
```

> [!warning] 原文笔误（照实标注）
> 语料中 `Object.prototype.toString.call("str")` 的结果写作 **`"[Object string]"`**（`O` 大写、`s` 小写），与标准结果 **`"[object String]"`** 不一致。原样保留并标注。

##### 3.2.3 高阶函数实现 AOP（来源 B）

> [!abstract] 概念
> **面向切面编程（AOP）把一些与核心业务逻辑模块无关的功能抽离出来，之后动态植入业务逻辑中。**
> **在 JS 中实现 AOP，指把一个函数动态织入另一个函数中，可通过 `Function.prototype` 实现。**

```javascript
Function.prototype.before = function(beforefn) {	
	var _self = this; // 保存原函数的引用
	return function() { // 返回了包含原函数和新函数的"代理"函数 
		beforefn.apply(this, arguments); // 执行新函数，修正this
		return _self.apply(this, arguments); // 执行原函数
	}
};

Function.prototype.after = function(afterfn) {	
	var _self = this; 
	return function() { 
		var ret = _self.apply(this, arguments);
		afterfn.apply(this, arguments);
		return ret;
	}
};

var func = function() {	
	alert('2');
};

func = func.before(function() {
	alert('1');
}).after(function() {
	alert('3');
});

func();
```

> [!note] 执行顺序与要点
> `func()` 依次弹出 **1 → 2 → 3**。
> 两个关键点：① **`beforefn.apply(this, arguments)` / `_self.apply(this, arguments)` 都显式传 `this`——修正 `this` 指向**；② **`after` 里先存 `ret` 再返回——保证原函数返回值不被吞掉**。

##### 3.2.4 高阶函数的其他应用（来源 B）

###### 1、currying（柯里化）（来源 B）

**定义**：**一个 currying 函数首先会接受一些参数；接受了这些参数后，该函数并不会立即求值，而是继续返回另一个函数，刚才传入的参数都在函数形成的闭包中被保存起来。待到函数被真正需要求值时，之前传入的所有参数都会被一次性用于求值。**

**例子：每月开销**

```javascript
var monthlyCost = 0;
var cost = function(money) {
	monthlyCost += money;
};
cost(100);  //第一天
cost(200); //第二天
cost(300); //第三天
```

> [!note] 需求（原文原话）
> **并不关心每天花多少钱，只关心月底一共花了多少钱。如果在每月前 29 天只保存好当前的开销，直到第 30 天才进行求值计算——`cost` 函数不算是一个 currying 函数的完整实现，但有助于理解。**

```javascript
var cost = (function(){
	var args = [];
	return function() {
		if (arguments.length  === 0) {
			var money = 0;
			for (var i = 0 , l=args.length ; i<l ; i++) {
				money += args[i];
			}
			return money;
		} else {
			[].push.apply(args, arguments);
		}
	}
})();
cost(100); // 未真正求值
cost(200); // 未真正求值
cost(300); // 未真正求值
cost(); // 真正求值
```

**通用 `currying()`**：

```javascript
var currying = function(fn) {
	var args = [];
	return function() {
		if (arguments.length  === 0) {
			return fn.apply(this, args);
		} else {
			[].push.apply(args, arguments);
			return arguments.callee;
		}
	}
};
```

```javascript
var cost = (function(){
	var money = 0;
	return function() {		
		for (var i = 0 , l=arguments.length ; i<l ; i++) {
			money += arguments[i];
		}
		return money;	
	}
})();
```

```javascript
// 或cost为：
var cost = function() {	
	var money = 0;	
	for (var i = 0 , l=arguments.length ; i<l ; i++) {
		money += arguments[i];
	}
	return money;	
}
```

```javascript
var cost = currying(cost); // 转换成currying函数
cost(100); // 未真正求值
cost(200); // 未真正求值
cost(300); // 未真正求值
cost(); // 真正求值
```

> [!tip] 触发求值的判据
> **约定：参数为空（`arguments.length === 0`）时触发真正求值。** 这是本书 currying 实现的特殊约定，不是通用定义。

###### 2、uncurrying（反柯里化）（来源 B）

**动机**：**在 JS 中，当调用一个对象某个方法时，其实不用关心该对象原本是否被设计为拥有某个方法，这是动态语言的特点。同理，一个对象也未必只能使用它自身的方法——那么有什么办法可以让对象去借用一个原本不属于它的方法？**

**`call` / `apply` 都能完成**：

```javascript
var obj1 = {
	name: 'sven'
};
var obj2 = {
	getName: function() {
		return this.name;
	}
};
obj2.getName.call(obj1); // 输出sven
```

**让类数组借用 `Array.prototype` 方法**：

```javascript
(function() {
	Array.prototype.push.call(arguments, 4); // arguments借用Array.prototype.push方法
})(1,2,3);
```

> [!note] 泛化的本质（原文原话）
> **`Array.prototype` 原本只能用来操作 array 对象，但用 `call` 和 `apply` 可以把任意对象（必须有 `length` 属性）当作 `this` 传入某个方法，这样一来，方法中用到 `this` 的地方就不再局限于原来规定的对象，而是加以泛化并得到广泛使用。**

**把泛化 `this` 的过程提取出来 —— `uncurrying`**：

```javascript
Function.prototype.uncurrying = function() {
	var self = this; // self此时是Array.prototype.push
	return function() {
		console.log(arguments); // 输出Arguemnts[3], 4
		var obj = Array.prototype.shift.call(arguments); // obj是[1,2,3]		
		return self.apply(obj, arguments);  // 相当于Array.prototype.push.apply(obj, 4);
	}
}
```

**使用**：

```javascript
var push = Array.prototype.push.uncurrying();
(function() {
	push(arguments, 4);
	alert(arguments); //1,2,3,4
})(1,2,3);
```

**一次性把 `Array.prototype` 上的方法"复制"出来**：

```javascript
for (var i=0, fn, arg=['push', 'shift', 'forEach']; fn=ary[i++]; ) {
	Array[fn] = Array.prototype[fn].uncurrying();
};
var obj = {
	"length":3, 
	"0":1,
	"1":2
}
Array.push(obj,4);
Array.forEach(obj, function(i, n) {
});
```

**另一种实现**：

```javascript
Function.prototype.uncurrying = function() {
	var self = this;
	return function() {
		return Function.prototype.call.apply(self, arguments);
	}
}
```

> [!warning] 原文笔误（照实标注）
> 循环体写作 `fn = ary[i++]`，但上面定义的数组名为 **`arg`**（`arg=['push','shift','forEach']`），**`ary` 未定义**。正确应为 **`arg[i++]`**。原样保留并标注。

###### 3、函数节流（throttle）（来源 B）

**问题场景**：

| 场景 | 说明 |
|---|---|
| **`window.onresize`** | **当浏览器窗口被拖动改变时，会触发；如果在这个函数里加入跟 DOM 节点相关的操作，DOM 节点操作会消耗很大性能，导致浏览器卡顿** |
| **`mousemove`** | **给一个 div 绑定该事件，当 div 拖动时，也会频繁触发** |
| **上传进度** | **对上传进度频繁扫描** |

**原理**：**对上述 `window.onresize` 事件，假如要打印窗口大小，通过拖拽时，打印窗口的工作 1 秒进行了 10 次，其实 1 秒 2、3 次就行，需要忽略掉一些事件请求，比如确保 500ms 只打印一次。需要使用 `setTimeout` 完成。**
**将即将被执行的函数用 `setTimeout` 延迟一段时间执行，如果该延迟执行还没完成，则忽略接下来该函数的请求。**

```javascript
var throttle = function(fn, interval) {
	var _self = fn,// 保存需要被延迟调用的函数
		timer, // 定时器
		firstTime = true; // 是否第一次调用
	return function() {
		var args = arguments;
			_me = this;
		if (firstTime) { // 第一次调用，不需要延迟执行，直接调用
			_self.apply(_me, args);
			return firstTime = false;
		}
		if (timer) { // 如果定时器还在，说明上一次延迟执行还没完成
			return false;
		}
		timer = setTimeout(function() {
			clearTimeout(timer);
			timer = null;
			_self.apply(_me, args);
		}, interval || 500);				
	};
};
// 调用
window.onresize = throttle(function() {
	console.log(1);
}, 500);
```

| 要点 | 说明 |
|---|---|
| 三个状态变量 | `_self`（原函数）、`timer`（定时器）、`firstTime`（是否首次） |
| **首次立即执行** | **第一次调用不需要延迟执行，直接调用**（保证响应不迟钝） |
| **节流判定** | **`if (timer) return false;` —— 定时器还在就忽略本次请求** |
| **默认间隔** | **`interval \|\| 500`**，即默认 **500ms** |

###### 4、分时函数（timeChunk）（来源 B）

**问题**：**某些由用户调用的函数会影响性能。如 WebQQ 中的好友列表——如果好友多，一个好友用一个节点表示，则页面需要渲染很多节点。在短时间内往 DOM 添加大量节点会使浏览器吃不消，看到的结果就是浏览器卡顿。**

```javascript
var ary = [];
for (var i=0 ; i<=1000 ; i++) {	
   ary.push(i); 
}

var renderFriendList = function(data) {
	for (var i=0, l=data.length; i<l ;i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
	}
};
renderFriendList(ary);
```

**解决**：**让创建节点的工作分批进行——比如把 1 秒钟创建 1000 个节点，改为 200 毫秒创建 8 个节点。**

```javascript
// count表示每一批创建节点的数量，fn创建节点逻辑，ary创建节点需要用到的数据
var timeChunck = function(ary, fn, count) {
	var obj, t;
	var len = ary.length;
	var start = function() {
		for (var i=0 ; i<Math.min(count||1, arg.length); i++) {
			var obj = ary.shift();
			fn(obj);
		}
	};
	
	return function() {
		t = setInterval(function() {
			if (ary.length == 0) { // 如果节点全部被创建好
				return clearInterval(t);
			}
			start();
		}, 200); // 分批执行的时间间隔
	}
}
```

**调用（每批只创建 8 个节点，间隔 200ms）**：

```javascript
var ary = [];
for (var i=0 ; i<=1000 ; i++) {	
   ary.push(i); 
}
var renderFriendList = timeChunck(ary, function() {
	for (var i=0, l=data.length; i<l ;i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
	}
}, 8);
renderFriendList();
```

> [!warning] 原文笔误（照实标注）
> ① 函数名在定义处写作 **`timeChunck`**、注释处写作 `timeChunk`，调用处也是 `timeChunck`——**命名不一致**。
> ② `start()` 中循环上界写作 **`arg.length`**，应为 **`ary.length`**（`arg` 未定义）。
> ③ 调用处 `timeChunck(ary, function() {...}, 8)` 的回调**没有接收 `obj` 参数**，且函数体内用的是 `data.length`（`data` 未定义）。
> **以上均为语料原样，如实标注，未代为修正。**

> [!info] 与来源 A 第 6 章对照
> 本节的**分时函数**与来源 A 6.3「分解任务」、6.4「限时运行代码」是**同一个思想**：**把一大坨 DOM 操作切成小片喂给 UI 线程**。
> 差别：来源 A 用**递归 `setTimeout` + 时间预算（50ms）**；本书用 **`setInterval` + 固定批大小（8 个/200ms）**。

###### 5、惰性加载函数（来源 B）

**背景**：**因为浏览器实现差异，一些嗅探工作不可避免。**

**版本一（最差：每次都判）**：

```javascript
var addEvent = function(elem, type, handler) {
	if (window.addEventListener) {
		return elem.addEventListener(type, handler, false);
	} 
	if (window.attachEvent) {
		return elem.attachEvent('on'+type, handler);
	} 	
}
```

> **缺点：每次调用都执行 `if` 分支。**

**版本二（提前嗅探）**：

```javascript
var addEvent = (function() {
	if (window.addEventListener) {
		return function(elem, type, handler) {
			elem.addEventListener(type, handler, false);
		}
	} 
	if (window.attachEvent) {
		return function(elem, type, handler) {
			elem.attachEvent('on'+type, handler);
		}
	} 	
})();
```

> **仍然有缺点：如果从头到尾都没用过 `addEvent` 函数，则（这次嗅探）多余。**

**版本三（惰性载入，推荐）**：**`addEvent` 依然被声明为一个普通函数，在函数里依然有一些条件分支，但在第一次进入条件分支后，在函数内部会重写这个函数；重写之后的函数就是我们所期望的 `addEvent`，下次再进入 `addEvent` 函数的时候，`addEvent` 里不再存在条件分支。**

```javascript
var addEvent = function(elem, type, handler) {
	if (window.addEventListener) {
		addEvent = function(elem, type, handler) {
			elem.addEventListener(type, handler, false);
		}
	} 
	if (window.attachEvent) {
		addEvent = function(elem, type, handler) {
			elem.attachEvent('on'+type, handler);
		}
	} 	
	addEvent(elem, type, handler);
};
var div = document.getElementById('div1');
addEvent(div, 'click', function() {
	alert(1);
});
addEvent(div, 'click', function() {
	alert(2);
});
```

> [!info] 三方案对照（与来源 A 第 8 章合并阅读）
> | 方案 | 检测时机 | 检测次数 | 缺点 |
> |---|---|---|---|
> | 版本一 每次判 | 每次调用 | N 次 | 每次都付判断成本 |
> | 版本二 提前嗅探 | 代码加载时 | 1 次 | 从不用也付了成本（= 来源 A 8.4 条件预加载） |
> | **版本三 惰性载入** | **第一次调用时** | **1 次** | 首次调用略慢（= 来源 A 8.3 延迟加载） |
>
> **来源 A 第 8 章与来源 B 第 3 章在这里讲的是同一件事**，只是名字不同：**延迟加载 / 条件预加载 vs 惰性载入 / 提前嗅探**。

> [!question] 自测（第 3 章）
> 1. 不带 `var` 声明变量会怎样？函数作用域的可见性方向是什么？
> 2. 为什么循环里的 `onclick` 全都弹出 5？怎么用 IIFE 修？
> 3. `img` 上报丢失数据的根因是什么？闭包怎么解决？
> 4. 闭包与对象的对比："对象以方法包含过程，闭包以环境包含数据"怎么理解？
> 5. IE 下闭包 + DOM 为什么泄漏？底层机制是什么？怎么解？
> 6. 高阶函数的两条定义？
> 7. AOP 的 `before`/`after` 实现里，为什么要 `apply(this, arguments)`？`after` 为什么要先存 `ret`？
> 8. 节流函数的三个状态变量？首次调用为什么不延迟？
> 9. 分时函数与来源 A 第 6 章的哪个方案同源？参数有何差别？
> 10. 惰性载入 vs 提前嗅探，各自的代价？

---

## 附录 C　语料混入的《Effective JavaScript》片段

> [!warning] 为什么会有附录 C
> 本组 11 个语料成员里，**有 4 个文件在 A、B 两书内容之外，还夹带了《Effective JavaScript》（68 Specific Ways）的条目摘录**。
> 它们既不属于来源 A 也不属于来源 B，**但确实混在语料里**。为不丢内容、也不混淆来源，统一收在本附录并显式标注。
> 附录条目按**原书条号**组织，保留原编号（第 N 条）。

### C.1 第 1 章 让自己习惯 JavaScript（来自 `4d7b13f2e35e7a5d.txt`）

#### 第 1 条：了解你使用的 JavaScript 版本

| 要点 | 说明 |
|---|---|
| 主流版本 | **ECMAScript 3 是使用最广泛的**；**下一个有重大改进的版本是 ECMAScript 5（ES5）** |
| 非标准特性 | **还存在一些 JavaScript 实现支持一些非标准特性，而另一些却不支持**。例如**许多 JS 引擎支持 `const` 关键字，但 ES 标准没有这个**；**且不同实现之间 `const` 行为也不同**（某些情况下 `const` 修饰的变量不能被更新） |

```javascript
const PI = 3.14;
PI = "modifited";
alert(PI); // 3.14
```

> **需要做大量测试。**

**严格模式**：**ES5 引入另一种版本控制变量——严格模式**，**允许选择在受限制的 JavaScript 版本中禁用一些语言中问题较多或容易出错的特性**。启用方式：**在程序最开始加入特定字符串 `"use strict";`**，**也可以在函数体的开始处加入**。

```javascript
functon x() {
	"use strict";
}
```

> [!note] 为什么用字符串字面量
> **使用字符串字面量的好处是向后兼容**——**由于解释执行字符串字面量并没有任何副作用，所以 ES3 引擎执行这条指令是不会报错的**，即使它不支持严格检查。

**严格检测的一个类型**：

```javascript
functon x() {
	"use strict";
	var arguments = []; // error: 不允许重定义arguments变量
}
```

> **在没有严格检查的环境下会接受这段代码，然后在运行时会报错。所以总应该在兼容 ES5 的环境中启用该特性。**

> [!warning] 部署陷阱（必背）
> **`"use strict"` 只在脚本或函数顶部生效。** 假设有多个文件、部署时需要连接成一个文件：**如果想让一个文件用严格模式、另一个不用，无法做到。**
> - `file1`（严格）在前 → **`file2` 也被迫应用严格模式**；
> - 顺序颠倒 → **则都无法使用严格模式**。
>
> **两种解决方案**：
> ① **不要将进行严格模式的文件和不进行严格模式的文件连接在一起**（至少分成两个文件，一个是、另一个否）。
> ② **通过将其自身包裹在立即调用的函数表达式中的方式连接多个文件**：

```javascript
(function() {
	"use strict";
	function f() {
		...
	}
})();
(function() {	
	function f1() {
		...
	}
})();
```

> **由于每个文件被放置在单独的作用域中，所以使用严格模式指令只影响本文件的内容**；**但这种方式导致这些文件的内容不会在全局作用域内解释**——**例如 `var` 和 `function` 声明的变量不会被视为全局变量**。

#### 第 2 条：理解 JavaScript 浮点数

| 要点 | 说明 |
|---|---|
| 只有一种数字类型 | **不管是浮点数还是整数，都是数字** |

```javascript
typeof 17 //number
typeof 89.6 //number
```

1. **实际上，JavaScript 中所有数字都是双精度浮点数（doubles）**，**它可以表达高达 53 位精度的整数（$-2^{53}$ ~ $2^{53}$）**。
2. **对于算术运算符，JavaScript 不会直接将操作数作为浮点数进行运算，而是会将其隐式转换为 32 位整数后进行运算**（**32 位大端的 2 的补码表示的整数**）。

```javascript
8|1 //9
```

> **JavaScript 中的 8 和 1 都是双精度浮点数，但它们也可以表示为 32 位整数**，即 32 位 0、1 的序列，**可以通过 `toString` 方法查看 32 位的表示**：

```javascript
(8).toString(2); // 1000 不会显示前面剩下的0
```

> **它们将操作数转换为整数，然后使用整数位模式进行运算，最后将结果转换为 JavaScript 浮点数。**

3. **可以使用标准函数库 `parseInt` 将 2 进制转换为 10 进制**：

```javascript
parseInt("1001", 2); //9
```

4. **浮点数产生不精确的运算——它们会四舍五入到最接近的可表示的实数**：

```javascript
0.1+0.2; // 0.300000000000000000004
```

> [!tip] 处方
> **尽可能转换为整数运算，因为在整数表示下不需要舍入。**

#### 第 3 条：当心隐式的强制转换

- **JavaScript 对类型很宽松**：

```javascript
3+true //4
```

- **在极少数的情况下，提供错误类型会抛出一个即时错误**——**例如，调用一个非函数对象，或试图选择 `null` 的属性**：

```javascript
"hello"(1);  // error: not a function
null.x;   // error: cannot read property 'x' of null
```

- **大多数情况下，JavaScript 不会抛出错误，而是按照多种多样的自动转换协议强制转换为期望的类型。**

**`+` 的双重语义**：**它既重载了数字加，又重载了字符串连接操作；具体是哪个，取决于其参数的类型**：

```javascript
"2" + 3;  // "23"
2+ "3"; // "23"
1+2+"3"; // "33"
1+"2"+3; // "123"
```

> [!warning] 记忆点
> **JavaScript 偏爱字符串。** 只要 `+` 的一侧是字符串，就走连接。

- **位运算符（`|`、`~`、`&`、`^`、`<<`、`>>`、`>>>`）和算术运算符会将操作数转换为数字，还会将操作数转换为 32 位整数**：

```javascript
"17" * 3; // 51
```

**强制转换会隐藏错误**：**结果为 `null` 的变量在算术运算中不会导致错误，而是转换为 0**；**一个未定义的变量将被转换为特殊的浮点数 `NaN`**。**这些强制转换不会立刻抛出异常，而是继续运算，产生一个困惑的结果。**

**`NaN` 为什么难测（两个原因）**：

1. **JavaScript 遵循 IEEE 浮点数标准，使 `NaN` 不等于其本身**：

```javascript
var x NaN;
x === NaN; //false
```

2. **`isNaN` 也不可靠，因为它带有自己的隐式强制转换**：

```javascript
isNaN("foo"); // true
isNaN(undefined); // true
isNaN({}); // true
isNaN({valueOf: "foo"}); // true
```

> **只有确认参数是数字时，使用 `isNaN` 才有效。**

**`NaN` 的正确检测法**：**由于 `NaN` 是 JavaScript 中唯一一个不等于其自身的值**：

```javascript
var a=NaN;
a !== a; // true 表示是一个NaN
```

**对象的转换**：**对象通过 `valueOf` 方法强制转换为数字，通过 `toString` 方法强制转换为字符串**。**具有一个 `valueOf` 方法的对象应该实现 `toString` 方法，返回一个 `valueOf` 方法产生的数字的字符串表示。**

**七个假值**：**`false`、`0`、`-0`、`""`、`NaN`、`null` 和 `undefined`**，**其他值都是真值**。

> [!warning] 用真值检查参数是否定义是不安全的
> **由于数字和字符串可能为假值，因此使用真值运算检查函数参数或对象属性是否定义绝对不安全。** 例如：

```javascript
function point(x, y) {
	if (!x) {
		x=320;
	}
	if (!y) {
		y=240;
	}
	return {x:x, y:y};
}
```

> **此函数忽略任何为假值的参数，包括 0**：

```javascript
point(0, 0);  //{x:320, y:240}
```

**更严格的写法是 `typeof`**：

```javascript
function point(x, y) {
	if (typeof x === "undefined") {
		x=320;
	}
	if (typeof y === "undefined") {
		y=240;
	}
	return {x:x, y:y};
}
point(); //{x:320, y:240}
point(0,0); // {x:0, y:0}
```

> **另一种方式与 `undefined` 比较**：`if (x === undefined)`。
> **测试一个值是否为未定义的值，应该使用 `typeof` 或与 `undefined` 进行比较，而不是使用真值运算符。**

#### 第 4 条：原始类型优于封装对象

**5 个原始类型**：**布尔值、数字、字符串、`null` 和 `undefined`**。**对 `null` 类型做 `typeof` 操作得到的结果为 `"object"`。**

**标准库提供构造函数来封装布尔值、数字和字符串作为对象**：

```javascript
var s = new String("hello");
```

| 相似之处 | 不同之处 |
|---|---|
| 可以通过 `+` 连接：`s + " world"; // hello world` | `typeof "hello"; // "string"` |
| 可以提取索引的子字符串：`s[4]; // "o"` | `typeof s; // "object"` |

> [!warning] 关键区别
> **不能使用内置的操作符来比较两个截然不同的 String 对象的内容**：

```javascript
var s1 = new String("hello");
var s2 = new String("hello");
s1 === s2; // false
```

> **因为每个 String 对象都是一个单独的对象，其总是仅等于自身。对于非严格相等运算符，结果同样**：`s1 == s2; // false`
> **由于这些封装行为并不十分正确，所以用处不大。**

**隐式封装**：**当对于原始字符串调用 String 原型对象的一些方法时**：

```javascript
"hello".toUpperCase(); // Hello
```

> **会将 `hello` 原始值转换为其对应的对象封装后再调用方法。**
> **这种隐式封装导致一个奇怪的后果：可以对原始值设置属性，但是对其没影响**：

```javascript
"hello".someProperty = 17;
"hello".somePropery; // undefined
```

> [!note] 结论
> **获取和设置原始类型的属性会隐式地创建封装对象。**

#### 第 5 条：避免对混合类型使用 `==` 运算符

```javascript
"1.0e0" == {valueOf: function() {return true;} };
```

> [!note] 返回 `true` 的原因
> **在比较前，它们被隐式转换为数字。字符串 `1.0e0` 解析为 1；匿名对象（最外层 `{}` 表示）通过调用其自身的 `valueOf` 得到结果 `true`，然后再转换为数字 1。**

**利用强制转换的实际例子（读取表单字段与数字比较）**：

```javascript
var today = new Date();
if (form.month.value == (today.getMonth()+1) && form.day.value == today.getDate()) {
}
```

**显式版本（等价）**：

```javascript
var today = new Date();
if (+form.month.value == (today.getMonth()+1) && +form.day.value == today.getDate()) {
}
```

> **使用 `Number` 函数或一元运算符 `+` 将值转换为数字，这种代码更清晰。**

**更好的方法：使用严格相等运算符**：

```javascript
var today = new Date();
if (+form.month.value === (today.getMonth()+1) && +form.day.value === today.getDate()) {
}
```

> **当两个参数属于同一类型时，`==` 和 `===` 没区别。最好使用 `===`**——**告诉读者在比较操作中没有涉及任何转换**。**否则，需要读者知道在使用 `==` 时的强制转换规则才能理解代码。**

**`==` 的强制转换规则（原表，必背）**：

| 参数 1 | 参数 2 | 强制转换 |
|---|---|---|
| `null` | `undefined` | **不转换，总是返回 true** |
| `null` 或 `undefined` | **其他任何非 null 或 undefined 类型** | **不转换，总是返回 false** |
| **原始类型：string、number 或 boolean** | **Date 对象** | **将原始类型转换为数字；将 Date 转换为原始类型（先尝试 `toString`，再尝试 `valueOf`）** |
| **原始类型：string、number 或 boolean** | **非 Date 对象** | **将原始类型转换为数字；将非 Date 转换为原始类型（先尝试 `valueOf`，再尝试 `toString`）** |
| **原始类型：string、number 或 boolean** | **原始类型：string、number、boolean** | **将原始类型转换为数字** |

**可能失败的代码**：

```javascript
var date = new Date("1999/12/31");
date == "1999/12/31";
```

> **因为 `date` 对象被转换为不同的字符串**：`date.toString(); // "Fri Dec 31 1999 00:00:00"`
> **更好的策略是显式定义应用程序的逻辑转换，并使用严格相等运算符。**

#### 第 6 条：了解分号插入的局限

**ECMAScript 标准制定了自动分号插入机制，因此可选分号机制可以在不同 JavaScript 引擎间移植。但分号插入也有陷阱。**

**规则一**：**分号仅在 `}` 标记之前、一个或多个换行之后和程序输入的结尾被插入。** 也就是说**只能在一行、一个代码块和一段程序结束的地方省略分号**。

```javascript
// 合法
function squ(x) {
	var n = +x
	return n*n
}
function area(x) {return x+1 }
// 不合法
function area(x) {x=+x return x+1 }
```

**规则二**：**分号仅在随后的输入标记不能解析时插入——也就是说分号插入是一种错误校正机制。**

```javascript
a = b
(f());
```

> **能正确解析为一条单独语句**，等价于 `a = b(f());` ——**也就是说，没有分号插入。**

```javascript
a = b
f();
```

> **被解析为两条独立的语句**，因为 `a = b f();` 解析有误。**使用这条规则，总要注意下一条语句的开始，从而发现是否能合适省略分号。**

> [!warning] 五个危险开头字符（必背）
> **如果下一条语句以 `(、[、+、-、/` 开头的话，不会插入分号**：

```javascript
a = b
["r","g"."b"].forEach(...)
```

> **由于不会插入分号，上面的语句其实为**：`a = b["r","g"."b"].forEach(...)`

**脚本连接问题（最常见的坑）**：

```javascript
// file1.js
(function() {
})()

// file2.js
(function() {
})()
```

> **当每个文件作为一个单独的程序加载时，分号能自动插入到末尾，将函数调用转变为一条语句。但是，当这些文件连接时**：

```javascript
(function() {
})()
(function() {
})()
```

> **被视为一条语句**，等价于 `(function() {...})()(function() {...})()`。

> [!tip] 防御性写法
> **为每个以 `(、[、+、-、/` 开头的前缀语句设置一个分号**：

```javascript
// file1.js
;(function() {
})()

// file2.js
;(function() {
})()
```

**语法强制插入分号的情况**：**有时候 JavaScript 的语法限制不允许两个字符之间出现换行，它会强制插入分号。如 `return`——在 `return` 关键字和其他可选参数之间一定不能包含换行符。**

```javascript
return {};      // 返回一个新对象
```

```javascript
return
{};
```

> 被解析为：

```javascript
return;
{}
;
```

> [!warning] 同类限制
> **其他这样的限制包括 `throw`、带有显式标签的 `break` 和 `continue` 语句、后置自增或自减运算符。**

**规则三**：**分号不会作为分隔符在 `for` 循环空语句的头部被自动插入**：

```javascript
for (var i=0   // parse error
i<n
i++)
```

> **空循环体的 `while` 循环也显式需要分号，否则解析错误**：

```javascript
function i() { while(true) }  // parse error 
function i() { while(true); }
```

#### 第 54 条：将 `undefined` 看做"没有值"

**每当 JavaScript 无法提供具体的值时，就产生 `undefined`。**

| 产生 `undefined` 的情形 | 示例 |
|---|---|
| **未赋值的变量的初始值** | `var x; x; // undefined` |
| **访问对象中不存在的属性** | `var obj = {}; obj.x // undefined` |
| **函数体结尾使用未带参数的 `return` 语句，或未使用 `return` 语句** | 都返回 `undefined` |
| **未给函数参数提供实参** | `function f(x) { return x; } f(); // undefined` |

> **上面的操作表明 `undefined` 值并不是一个特定的值——它用来表示缺少某个特定的值。**

**`undefined` 用于可选参数**：

```javascript
function Server(port, hostname) {
	if (arguments.length < 2) {
		hostname = "localhost";
	}
}
var s1 = new  Server(80, "example.com");
var s1 = new  Server(80);
```

> **但如果 `hostname` 给了 `undefined` 值**：`var s1 = new Server(80, config.hostname); // config.hostname是undefined` ——**那么上述代码行不通**，改为：

```javascript
function Server(port, hostname) {
	if (hostname === undefined) {
		hostname = "localhost";
	}
}
```

> 或：

```javascript
function Server(port, hostname) {
	hostname = String(hostname || "localhost"); // 不仅可以判断hostname是否为undefined还可以判断是否为空
}
```

> [!warning] `||` 写法的坑
> **上述判断方法（`xx || default`）不适用于允许空字符串、0、`NaN` 参数的地方，它们会被统一设置为 default**：

```javascript
function Element(width, height) {
	this.width = width || 320;
	..
}
var c1 = new Element(0,0);
c1.width // 320;
```

> 函数需要改为：

```javascript
function Element(width, height) {
	this.width = width === undefiend ? 320 : width;
	..
}
```

#### 第 55 条：接收关键字参数的选项对象

**当一个函数的参数过多时，可以使用选项对象代替参数。一个选项参数就是一个通过其命名属性来提供额外参数数据的参数**：

```javascript
var alert = new Alert({
	x:100,
	y:75,
	width:300,
	...
})
```

| 好处 | 说明 |
|---|---|
| 消除歧义 | **使用普通参数实现时有时会产生歧义**：`var alert = new Alert(app, 150, 150, "Error", ..)` ——**最开始的两个数字是指定 x 和 y 参数还是 width 和 height 参数呢？而选项对象就没有此问题** |
| 参数可选 | **选项对象的另一个好处是参数可选** |

**约定**：**一般情况下，选项对象仅包含可选参数；如果有一两个必需参数，最好使它们独立于选项对象**：

```javascript
var alert = new Alert(app, message, {...})
```

**函数内部对选项对象需要检查**：

```javascript
function Alert(app,message, opts) {
	opts = opts || {};
	this.width = opts.width === undefined ? 320: opts.width;
	..
}
```

#### 第 56 条：避免不必要的状态

| 类型 | 说明 | 例子 |
|---|---|---|
| **无状态 API** | **提供的函数或方法的行为只取决于输入，而与程序状态改变无关** | **字符串的方法是无状态的**——`"foo".toUpperCase()` **总是**产生 `"FOO"` |
| **有状态 API** | 行为取决于对象状态 | **`Date` 对象是有状态的**——**对相同的 `Date` 对象调用 `toString` 方法会产生不同的结果**，这取决于 `Date` 的各种 `set` 方法是否已经将 `Date` 的属性修改 |

> [!tip] 处方
> **尽可能多使用无状态的 API；如果 API 是有状态的，表示出每个操作与哪些状态有关联。**

#### 第 58 条：区分数组对象和类数组对象

**使用 ES5 提供的 `Array.isArray` 方法测试真数组**，**它可以区分类数组**。**在不支持 ES5 的环境中，可以使用标准的 `Object.prototype.toString` 方法测试一个对象是否为数组**：

```javascript
var toString = Object.prototype.toString;
function isArray(x) {
	 return toString.call(x) === "[object Array]";
}
```

#### 第 59 条：避免过度的强制转换

**在那些使用参数类型来决定重载函数行为的函数中，避免强制转换参数。**

#### 第 61 条：不要阻塞 I/O 事件队列

**JavaScript 程序是构建在事件之上的**——**输入可能同时来自于各种各样的外部源**，例如**用户的交互操作、输入的网络数据或定时报警**。

```javascript
var text  = downloadSync("http://...");
console.log(text);
```

> **`downloadSync` 是同步函数，程序会停止做任何工作等待它的输入。**

**在 JavaScript 中，大多数的 I/O 操作都提供了异步或非阻塞的 API**——**程序提供一个回调函数，一旦输入完成就可以被调用，而不是将程序阻塞在等待结果上**：

```javascript
downloadSync("http://...", function(text) {
	..
})
```

> **`downloadSync` 立即返回。**

**事件队列机制**：**JavaScript 维护了一个按照事件发生顺序排列的内部事件队列，一次调用一个已注册的回调函数。它在内部使用一个循环机制来每次拉取队列底部的事件，以接收到这些事件的顺序来调用这些已注册的 JavaScript 事件处理程序，并将事件数据作为参数传入。**

> [!warning] 并发规则（必背）
> 1. **绝对不要在应用程序事件队列中使用阻塞 I/O 的 API。**
> 2. **异步 I/O 是安全的**——**迫使应用程序逻辑在一个独立的事件循环"轮询"中继续处理**。
> 3. 反例推演：**假设 `downloadSync` 需要几秒钟，在这段时间里，数量庞大的其他事件可能发生；同步实现下，这些事件就会堆积在事件队列中被阻塞。**
>
> 总结：**异步 API 使用回调延缓处理代价高昂的操作以避免阻塞主应用；JavaScript 并发接收事件，但会使用一个事件队列按序处理事件处理程序；在应用程序事件队列中绝不要使用阻塞的 I/O。**

#### 第 62 条：在异步序列中使用嵌套或命名的回调函数

```javascript
downloadSync("http://...", function(text) {
	console.log("finished");
});
console.log("start");
```

> [!note] 执行顺序
> **上面的代码会先打印 `start` 再打印 `finished`，即使这两个动作在程序源文件中以相反的顺序出现。**
> **理解异步操作序列最简单的方式是：异步 API 是发起操作，而不是执行操作。**

> [!warning] 语料缺失标注
> 第 62 条第 2 点在语料中**为空**（仅有编号 "2、"），**原文此处缺失，如实标注，不补写**。

### C.2 第 2 章 变量作用域（来自 `22253476597feb43.txt`）

#### 第 8 条：尽量少用全局对象

| 要点 | 说明 |
|---|---|
| 问题 1 | **定义全局对象会污染共享的公共命名空间，并可能导致意外的命名冲突** |
| 问题 2 | **全局变量不利于模块化，因为它会导致程序中独立组件间不必要的耦合** |
| 不可避免 | **全局命名空间是 JavaScript 程序中独立的组件进行交互的唯一途径，因此利用全局命名空间的情况不可避免，因此不能完全避免** |

**反例（共享全局变量的耦合）**：

```javascript
var i, n, sum; // globals
function averageScore(players) {
	sum=0;
	for (i=0, n=players.length; i<n ; i++) {
		sum += score(players[i]);		
	}
	return sum/n;
}
```

> **如果 `score` 函数出于自身的目的使用了任何全局的变量，`averageScore` 函数定义将出现问题。**

**全局对象的暴露形式**：**JavaScript 的全局命名空间也暴露为在程序全局作用域中可以访问的全局对象，该对象作为 `this` 关键字的初始值。在 Web 浏览器中，全局对象被绑定到全局 `window` 变量。**

```javascript
// 全局对象定义
this.foo; // undefined
foo="goal";
this.foo; // "goal" 
// 全局对象定义
var foo = "goal";
this.foo = "changed";
foo; // "changed"
```

> **创建一个全局对象有两种方法可选：在全局作用域中使用 `var` 声明它，或将其加入到全局对象中。`var` 声明的好处是更清晰。**

**特性检测的权宜之计**：**全局对象提供了全局环境的动态反应机制，所以可以使用它查询一个运行环境，检测在这个平台下哪些特性是可用的。** 如 ES5 引入一个全局的 `JSON` 对象来读写 JSON 格式的数据：

```javascript
if (!this.JSON) {
	this.JSON = {
		parse: ..
		stringify:...
	};
}
```

#### 第 9 条：始终声明局部变量

**程序中给一个未绑定的变量赋值会简单地创建一个新的全局变量并赋值给它，而不是引发错误。** ——**这意味着忘记将变量声明为局部变量，那么该变量将会被隐式转变为全局变量**。

```javascript
function swap(a ,i , j) {
	temp = a[i]; // global 
	a[j] = temp;
}
```

```javascript
// 正确实现
function swap(a ,i , j) {
	var temp = a[i]; // global 
	a[j] = temp;
}
```

> [!warning] 原文笔误（照实标注）
> 正确版本的注释仍写着 **`// global`**，实际应为 **local**。**原样保留并标注。**

#### 第 10 条：避免使用 `with`

**`with` 语句用于当程序需要对单个对象依次调用一系列方法时**——**使用 `with` 语句可以很方便地避免对对象的重复引用**：

```javascript
function status(info) {
	var widget = new Widget();
	with(widget) {
		setBackground("blue");
		setForeground("white");
		setText("Status:"+info); 
		show();
	}
}
```

**从模块对象中"导入"变量**：

```javascript
function(x,y) {
	with(Math) {
		return  min(round(x), sqrt(y));
	}
}
```

> **`with` 语句提取对象属性，并将这些属性绑定到局部变量中。**

> [!warning] 危险之处
> **由于 `with` 创建了一个变量作用域，在 `with` 代码块内部，变量搜索从该内部块开始；没有找到，则继续在外部作用域中搜索。**
> **假设 `with` 中每个外部变量（如上面的 `info` 和 `x`、`y`）的引用都隐式地假设在 `with` 对象（以及它的任何原型对象）中没有同名的属性。**
> **假设有人在 `Math` 对象上添加了 `x` 或 `y` 属性，那么上述函数会出错。**

> [!info] 与来源 A 第 2 章对照
> 来源 A 2.2.3 讲 `with` 的**性能代价**（作用域链被临时推长，局部变量降到第 2 层）；
> 本条讲 `with` 的**正确性风险**（标识符解析变得不可静态预测）。**两条理由，都导向"不要用 `with`"。**

#### 第 11 条：熟练掌握闭包

**要理解闭包，只需要掌握三个事实**：

**事实 1：JavaScript 允许引用当前函数以外定义的变量**

```javascript
function makeSandwich() {
	var magicIn = "bur";
	function make(filling) {
		return magicIn+filling;
	}
	return make("jey");
}
makeSandwich();
```

**事实 2：即使外部函数已经返回，当前函数仍然可以引用在外部函数所定义的变量**

```javascript
function makeSandwich() {
	var magicIn = "bur";
	function make(filling) {
		return magicIn+filling;
	}
	return make;
}
var f = makeSandwich();
f("jey");
```

> [!note] 闭包的定义（原文原话）
> **由于 JavaScript 函数值包含了比调用它们时执行所需的代码还要多的信息。而且，JavaScript 函数值还在内部存储它们可能会引用的、定义在其封闭作用域的变量。**
> **那些在其所涵盖的作用域内跟踪变量的函数被称为闭包。**
> **`make` 函数就是一个闭包，其代码引用了两个变量 `magicIn` 和 `filling`，因为该闭包存储了这两个变量。**

**更通用的版本（参数化）**：

```javascript
function makeSandwich(magicIn) {
	function make(filling) {
		return magicIn+filling;
	}
	return make;
}
var hamAnd = makeSandwich("ham");
hamAnd("cheese");
hamAnd("mustard");
var turkeyAnd  = makeSandwich("turkey");
turkeyAnd("Swiss");
turkeyAnd("Provolone");
```

> **该例子创建了 `hamAnd` 和 `turkeyAnd` 两个完全不同的函数**——**尽管它们都是由相同的 `make` 函数定义的，但是它们是截然不同的对象，因为 `magicIn` 不同。**

**事实 4（原文编号跳号，见下）：更简单的字面量语法——函数表达式**

```javascript
function makeSandwich(magicIn) {
	return function (filling) {
		return magicIn+filling;
	}
}	
```

> **函数表达式是匿名的。**

**事实 3：闭包可以更新外部变量的值**

> [!note] 关键
> **实际上，闭包存储的是外部变量的引用，而不是它们的值的副本。因此，对于任何具有访问这些外部变量的闭包，都可以（对它们）进行更新。**

```javascript
function box() {
	var val = undefined;
	return {
		set: function(newVal) {val=newVal;}
		get: function() {return val;}
	}
}
var b = box();
b.set(99);
b.get(); //99
```

> [!warning] 原文编号异常（照实标注）
> 本条中"三个事实"的**排列顺序为 2 → 3 → 4 → 5，且第 3 个事实（可更新外部变量）被放在了最后**。本笔记按**原文给出的顺序**整理并在语义上标注为"事实 1/2/3/4"，**未重排原文编号**。

#### 第 12 条：理解变量声明提升

**JavaScript 支持词法作用域**——**极少数除外，对变量 `foo` 的引用会绑定到声明 `foo` 变量最近的作用域中**。
**但是，JavaScript 不支持块级作用域**——**变量定义的作用域不是离其最近的封闭语句或代码块，而是包含它们的函数**。

```javascript
function isWinner(player, others) {
	var highest = 0;
	for (var i=0, n=others.length ; i<n ; i++) {
		var player = others[i];
		if (player.score > highest) {
			highest = player.score;
		}
	}
	return player.score > highest;
}
```

> [!warning] 问题
> **声明的 `player`（循环内）和参数 `player` 重复。由于 JavaScript 中变量是函数级作用域而不是块级，该循环每次迭代都重写同一个变量**——**`return` 将 `player` 看做 `others` 的最后一个元素，而不是此函数最初的 `player` 参数**。

**理解方式**：**将变量声明看做两部分——声明和赋值。JavaScript 隐式提升声明部分到封闭函数的顶部，而将赋值留在原地。**
**即：变量的作用域是整个函数，但仅在 `var` 语句出现的位置进行赋值。**

**块级作用域的唯一例外：异常处理**

```javascript
function test() {
	var x="var";
	var result=[];
	try {
		throw "ex";
	} catch(x)  {
		x="catch"
	}
	result.push(x);
	return result;
}
test(); // ["var", "var"]
```

> **`try...catch` 捕获异常到一个变量，该变量的作用域只是 `catch` 语句块。**

> [!tip] 建议
> **重声明变量被视为单个变量。考虑手动提升局部变量的声明，从而避免混淆。**

#### 第 13 条：使用立即调用的函数表达式创建局部作用域

**问题代码**：

```javascript
function wrapElement(a) {
	var result = [], i, n;
   for (i=0, n=a.length ; i<n ;i ++)	 {
		result[i] = function() {return a[i]};
   }
   return result;
}
var wrapped = wrapElements([10,20,30,40,50]);
var f = wrapped[0];
f(); 
```

> **希望输出 10，但实际输出 `undefined`。**

**原因（原文详解，必背）**：

> **理解绑定与赋值的区别。在运行时进入一个作用域，JavaScript 会为每个绑定到该作用域的变量在内存中分配一个槽（slot）。**
> **`wrapElements` 函数绑定了三个局部变量 `result`、`i`、`n`，因此当它被调用时，为这三个变量分配"槽"。**
> **在每次循环迭代中，循环体都会为嵌套函数分配一个闭包。希望该函数存储的是嵌套函数创建时变量 `i` 的值，但实际上它存储的是变量 `i` 的引用。**
> **由于每次函数创建后 `i` 的值都发生变化，因此内部函数最终看到的是变量 `i` 的最后的值。**
> **闭包存储的是其外部变量的引用而不是值。因此，不管调用返回值的任何一个闭包（`wrapped[0]`/`[1]`），都会查找数组的索引 5 并返回 `undefined` 值。**

**等价的另一种写法（同样错）**：

```javascript
function wrapElement(a) {
   var result = [];
   for (var i=0,  n=a.length ; i<n ;i ++)	 {
		result[i] = function() {return a[i]};
   }
   return result;
}
```

> **虽然 `i` 和 `n` 的 `var` 声明在循环体的头部，但由于变量声明会被提升到循环的上方，再一次，变量 `i` 只被分配了一个"槽"。**

**解决方法：IIFE 创建新作用域**

```javascript
function wrapElement(a) {
   var result = [];
   for (var i=0,  n=a.length ; i<n ;i ++)	 {
		(function() {
			var j=i;
			result[i] = function() {return a[j]};
		})();
   }
   return result;
}
```

**变体：将局部变量作为形参绑定并传入实参**

```javascript
function wrapElement(a) {
   var result = [];
   for (var i=0,  n=a.length ; i<n ;i ++)	 {
		(function(j) {
			var j=i;
			result[i] = function() {return a[j]};
		})(i);
   }
   return result;
}
```

> [!warning] 原文冗余（照实标注）
> 变体中**既有形参 `j`，又在函数体内 `var j=i;`**（后者覆盖了前者）。**原文如此，照实保留并标注。**

> [!note] 局限
> **使用这种方法创建局部作用域的局限：首先，代码块不能包含任何跳出块的 `break` 语句和 `continue` 语句，因为在函数外使用 `break` 或 `continue` 不合法。**

> [!info] 与来源 B 第 3 章对照
> 本条与来源 B 3.1.2 的"循环里点 div 全弹出 5"是**同一个根因**（闭包存引用不存值），**同一个解法**（IIFE 每次循环造一个新作用域）。两边对照看一次就懂。

#### 第 14 条：当心命名函数表达式笨拙的作用域

```javascript
function double(x) {return x*2}
```

> **假设上述代码在程序最顶层，以上的声明将创建一个名为 `double` 的全局函数。**

```javascript
var f = function double(x) {return x*2}
```

> **此语句将该函数绑定到变量 `f`，而不是变量 `double`。给函数表达式命名也不必要**，如下即可：`var f = function(x) {return x*2}`

**区别**：**命名的函数表达式会绑定到与其函数命名相同的变量上，该变量作为该函数内部的一个局部变量**，这样可以写递归：

```javascript
var f = function double(x) {return double(x)*2}
```

> **但是不能用该命名声明函数**：`double(2); //error`

**使用外部作用域的函数名也能达到类似效果**：

```javascript
var f = function(x) {return f(x)*2}
```

> [!note] 命名函数表达式的真正作用
> **命名函数表达式真正的作用是进行调试——大多数现代的 JavaScript 环境提供对 `Error` 对象的栈跟踪功能。在栈跟踪中，函数表达式名称通常作为其入口使用。**

#### 第 15 条：当心局部块函数声明笨拙的作用域

```javascript
function f() {return "goal"}

function test(x) {
	function f() {return "local"}
	var result = [];
	if (x) {
		result.push(f());
	}
	result.push(f());
	return result;
}
test(true); // ["local", "local"]
test(false); // ["local"]
```

**如果把函数 `f` 移动到局部块里，结果是？**

```javascript
function test(x) {
	var result = [];
	if (x) {
		function f() {return "local"}
		result.push(f());
	}
	result.push(f());
	return result;
}
```

> [!warning] 环境不一致（必背）
> **由于 JavaScript 没有块级作用域，所以 `if` 内部的 `f` 函数作用域应该是整个 `test`，那么结果应该和第一个一样。**
> **而事实上，一些 JavaScript 环境的确如此，但不是所有 JavaScript 环境都这样。**
> **直到 ES5，官方才承认局部块函数声明的存在——ES5 指定函数只能出现在其他函数或程序的最外层。**

#### 第 16 条：避免使用 `eval` 创建局部变量

**调用 `eval` 函数会将其参数作为 JavaScript 程序进行解释，但是该程序运行于调用者的局部作用域中。嵌入到程序的全局变量会创建为调用程序的局部变量。**

```javascript
var y ="global"
function test(x) {
	if (x) {
		eval("var y=‘local';");
	}	
	return y;
}
test(true); // "‘local"
test(false); // "global"
```

**另一个更危险的例子**：

```javascript
var y ="global"
function test(src) {
	eval(src);
	return y;
}
test("var y='local';"); // "local"
test("var yz='local';"); // "global"
```

> [!warning] 安全问题（原文原话）
> **这段代码很不安全，因为它赋予外部调用者改变 `test` 函数内部作用域的能力。**

**保证 `eval` 不影响外部作用域的简单方法：在一个明确的嵌套作用域中运行它**

```javascript
var y ="global"
function test(src) {
	(function() {eval(src);})();
	return y;
}
test("var y='local';"); // "global"
test("var yz='local';"); // "global"
```

#### 第 17 条：间接调用 `eval` 函数优先于直接调用

**大多数函数只能访问定义它们所在的作用域，而 `eval` 函数具有访问调用它时的整个作用域的能力**——**这就导致 JavaScript 编译器需要在调用 `eval` 函数时，确保在运行时整个作用域对 `eval` 函数都是可访问的，这效率太低。**

**折中方案：语言演化出辨别两种不同调用 `eval` 函数的方法。**

| 调用方式 | 判定 | 作用域 | 结果 |
|---|---|---|---|
| **直接调用** | **函数调用涉及 `eval` 标识符** | **编译器确保被执行程序具有完全访问调用者局部作用域的权限** | 见下例 1 |
| **间接调用** | **其他调用 `eval` 函数的方式** | **在全局作用域内对 `eval` 函数的参数求值** | 见下例 2 |

```javascript
// 例1：直接调用
var x ="global"
function test() {
	var x = "local"
	return eval("x");	
}
test(); // local
```

```javascript
// 例2：间接调用
var x ="global"
function test() {
	var x = "local"
	var f= eval;
	return f("x");	
}
test(); // global
```

> [!note] 结论
> **绑定 `eval` 到另一个函数（变量），通过该变量名调用函数会使代码失去对所有局部作用域的访问能力。**

### C.3 第 5 章 数组和字典（来自 `22253476597feb43.txt`）

#### 第 43 条：使用 `Object` 的直接实例构造轻量级的字典

**JavaScript 对象的核心就是一个字符串属性名与属性值的映射表，这使得使用对象实现字典易如反掌**；**JavaScript 提供了枚举对象属性的利器——`for...in`**。

```javascript
var dict = {alice:34, bob:24, chris: 62};
for (var name in dict) {
	...
}
```

**不要使用这种方式实现字典**：

```javascript
var dict = new Array();
dict.alice=34;
dict.bob=24;
dict.chris=62;
```

> [!warning] 为什么不行
> **如果给 `Array` 的原型增加一些属性**：`Array.prototype.first = function () {...}`
> **当使用 `for...in` 遍历 `dict` 时，会将原型属性 `first` 也遍历出来。**

> [!note] 首要原则
> **对象作为轻量级字典的首要原则是：应该将 `Object` 的直接实例作为字典，而不是其子类。**
> 改为 `var dict = new Object();` 或者 `var dict = {}`。
> **虽然仍然不能避免任何人增加属性到 `Object.prototype`，但此时可以将风险仅仅局限于 `Object.prototype` 中。**

#### 第 44 条：使用 `null` 原型以防止原型污染

**防止原型污染最简便的方法就是一开始不要使用原型。** **在 ES5 之前，并没有什么方法创建一个空原型的新对象**，可能会如下构造：

```javascript
function C() {}
C.prototype = null;
```

> **但实例化该构造函数仍然得到的是 `Object` 的实例**：

```javascript
var o = new C();
Object.getPrototypeOf(o) === null; //false
Object.getPrototypeOf(o) === Object.prototype; // true
```

**ES5 的标准方法**：**`Object.create` 函数能使用一个用户指定的原型链和一个属性描述符动态构造对象**，**属性描述符描述了新对象属性的值以及特性**。**通过简单传递一个 `null` 原型参数和一个空的描述符，就可以建立一个真正的空对象**：

```javascript
var x = Object.create(null);
Object.getPrototypeOf(o) === null; //true
```

> [!warning] 原文笔误（照实标注）
> 上一行创建的是 **`x`**，但下面检查的是 **`o`**（`Object.getPrototypeOf(o)`）。**变量名不一致，原样保留并标注。**

**不支持 `Object.create` 的旧环境**：

```javascript
var x= {_proto_: null };
x instanceOf Object; // false
```

> [!warning] 注意
> **不要使用 `__proto__` 名作为字典中的 key，因为一些环境将其作为特殊的属性对待。**

#### 第 45 条：使用 `hasOwnProperty` 方法以避免原型污染

```javascript
var dict = {}; // 一个空的字面量对象也继承了Object.prototype的大量属性
"alice" in dict; // false
"toString" in dict; // true
"valueOf" in dict; // true
```

**使用 `hasOwnProperty` 可以避免原型污染**：`dict.hasOwnProperty("valueOf"); // false`

**但 `hasOwnProperty` 本身也可能被污染**：

```javascript
dict.hasOwnProperty = 10;
dict.hasOwnProperty("alice") // error
```

**解决方法：提前取出 `hasOwnProperty` 方法**

```javascript
var hasOwn = Object.prototype.hasOwnProperty;
// 更为简明为：
var hasOwn = {}.hasOwnProperty;
// 然后可以通过call方法调用
hasOwn.call(dict, "alice");
```

#### 第 46 条：使用数组而不要使用字典来存储有序集合

**一个 JavaScript 对象是一个无序的属性集合**——**获取和设置不同的属性与顺序无关，效率相同**。**但 `for...in` 会挑选一定的顺序来枚举对象的属性，由于标准允许 JavaScript 引擎自由选择一个顺序，它们的选择会改变程序行为。**

```javascript
function report(highScores) {
	var result="";
	var i = 1;
	for (var name in highScore) { // 不可预测的顺序
		result += i + ". "+name+": "+highScore[name]+"\n";
		i++;
	}
	return result;
}
report([{name:"Hank", points:11000}, 
{name:"Steve", points:11000}]);
```

> **不同的环境会选择不同的顺序存储和枚举对象属性。**

**正确写法（用数组）**：

```javascript
function report(highScores) {
	var result="";	
	for (var i=0, n=highScores.length ; i <n ; i++) {
		var score = highScores[i];
		result += (i+1) + ". "+score.name+": "+score.points+"\n";
	}
	return result;
}
report([{name:"Hank", points:11000}, 
{name:"Steve", points:11000}]);
```

> [!tip] 结论（必背）
> **使用 `for...in` 循环来枚举对象属性应当与顺序无关；使用数组而不是字典存储有序集合。**
> （数组版本顺序为 **0 ~ `highScores.length-1`**。）

#### 第 47 条：绝不要在 `Object.prototype` 中增加可枚举的属性

**反例**：**假设在 `Object.prototype` 中增加了一个枚举对象属性的方法**

```javascript
Object.prototype.allKeys = function() {
	var result = [];
	for (var key in this) {
		result.push(key);
	}
	return result;
};
```

> **其自身也被污染**：

```javascript
({a:1, b:2, c:3}).allKeys(); // ["allKeys", "a", "b", "c"] 
```

**正解：用 `Object.defineProperty` 设为不可枚举**

```javascript
Object.defineProperty(Object.prototype, "allKeys", {
	value: function() {
		var result = [];
		for (var key in this) {
			result.push(key);
		}
		return result;
	},
	writable: true,
	enumerable: false, // 将其定义为不可枚举
	configurable: true
});
```

> **这种方式自身不会被污染**：

```javascript
({a:1, b:2, c:3}).allKeys(); // ["a", "b", "c"] 
```

> [!tip] 三条准则
> **避免在 `Object.prototype` 中增加属性；考虑写一个函数代替 `Object.prototype` 中的方法；如果确实需要增加，使用 ES5 的 `Object.defineProperty` 方法将它们定义为不可枚举的。**

#### 第 48 条：避免在枚举期间修改对象

**ECMAScript 对并发修改在不同 JavaScript 环境下的行为的规范不同**：**如果被枚举的对象在枚举期间添加了新的属性，那么在枚举期间并不能保证新添加的属性能够被访问。**

> [!warning] 处方
> **当使用 `for...in` 循环枚举一个对象的属性时，确保不要修改该对象；当迭代一个对象时，如果该对象的内容可能会在循环期间被改变，应该使用 `while` 循环或经典的 `for` 循环来代替 `for...in` 循环。**

#### 第 49 条：数组迭代要优先使用 `for` 循环而不是 `for...in` 循环

```javascript
var scores = [98, 74, 85, 77, 93, 100, 89];
var total = 0;
for (var score in scores) {
	total += score;
}
var mean = total / scores.length;
mean; // ?
```

> [!warning] 答案推演（原书精彩分析，必背）
> **答案不是 88——程序混淆了数组的 key 和 value。`for...in` 循环枚举的是 key。**
> **下一个看似合理的猜测是 `(0+1+2...+6) / 7 = 21`，但这也是不正确的。**
> **请记住：即使数组的索引属性，对象属性 key 始终是字符串。因此 `+=` 操作符执行的是字符串的连接，得到 `00123456`，因此结果为 `17636.678132`。**

**正确写法**：

```javascript
var scores = [98, 74, 85, 77, 93, 100, 89];
var total = 0;
for (var i=0, n=scores.lengthl; i<n ; i++) {
	total += score[i];
}
var mean = total / scores.length;
```

> [!warning] 原文笔误（照实标注）
> 正确写法中写作 **`scores.lengthl`**（多一个 `l`）与 **`score[i]`**（应为 `scores[i]`）。原样保留并标注。
> **结论不变**：**迭代数组的索引属性应当总是使用 `for` 循环而不是 `for...in` 循环。**

#### 第 50 条：迭代方法优于循环

**ES5 提供了 `Array.prototype.forEach` 代替 `for(...)`**：

```javascript
// 原
for (var i=0, n=players.length; i<n ; i++) {
	players[i].score++;
}
// 用forEach代替循环
players.forEach(function(p) {
	p.score++;
});
```

**用 `Array.prototype.map` 从现有数组建立新数组**：

```javascript
// 原
var trimmed = [];
input.forEach(function(s) {
	trimmed.push(s.trim());
});
// 简便方法
var trimmed = input.map(function(s) {
	return s.trim();
});
```

**用 `Array.prototype.filter` 计算只包含部分元素的新数组**：

```javascript
listings.filter(function(listing) {
	return listing.price >= min && listing.price <= max;
});
```

**提前终止：`some` 与 `every`**

> **循环只有一个优点优于迭代函数，就是前者有控制流操作，如 `break` 和 `continue`。** **对于提前终止循环，可以使用 ES5 提供的 `some` 和 `every`。**

```javascript
[1,10,100].some(function(x) {return x>5; }); //true
[1,10,100].some(function(x) {return x<10; }); //false
```

> **`some` 方法返回一个布尔值表示其回调对数组的任何一个元素是否返回了一个真值**；**如果 `some` 方法的回调一旦产生了一个真值，`some` 方法立即返回**。

```javascript
[1,2,3,4,5].every(function(x) { return x >0; }); //true
[1,2,3,4,5].every(function(x) { return x <3; }); //false
```

> **`every` 方法返回一个布尔值表示其回调是否对所有元素返回了一个真值**；**`every` 方法一旦产生一个假值，则立即返回**。

> [!warning] 原文数据存疑（照实标注）
> `[1,10,100].some(function(x) {return x<10; })` 的结果原文标注为 **`false`**，但 `1 < 10` 为真，**按语义应为 `true`**。**原文该行结论存疑，如实标注，不代为改正。**

> [!tip] 结论
> **使用迭代（`forEach` 或 `map`）替换 `for` 使代码更可读；使用自定义函数来抽象未被标准库支持的常见循环模式。**

> [!info] 与来源 A 第 4 章对照（重要）
> 本条说**"迭代方法优于循环"（可读性）**；来源 A 4.3 说**"`forEach` 比基于循环的慢"（性能，因为每个数组项多一次函数调用）**。
> **二者不矛盾**：**非热路径选可读（`forEach`），热路径选速度（`for`）**。

#### 第 51 条：在类数组对象上复用通用的数组方法

**有些时候得到的对象看似是数组其实不是**——**如 `document.getElementsByTagName` 返回的是 `NodeList`，它不是数组**。因此如果想使用数组的 `map` 方法，**可以（通过 `call`）复用**：

```javascript
var items = docuemnt.getElementsByTagName();
[].forEach.call(items, function(s) {
	..
});
```

> **注意：`forEach` 可以用于任何数组或类似数组对象。**

**类数组的判定条件**：**一个数组必须满足有 `length` 属性，以及 `length` 属性大于该对象的最大索引**。因此可以通过对象字面量创建一个类数组：

```javascript
var arrayLike = {0:"a", 1:"b", 2:"c", length:3};
var result=Array.prototype.map.call(arrayLike, function(s) {
	return s.toUpperCase();
});
```

**字符串也可以**：**字符串也表示为不可变数组，因为它们是可索引的，且其长度可通过 `length` 获取**，**因此 `Array.prototype` 中的方法操作字符串时不会修改原始"数组"**：

```javascript
var result=Array.prototype.map.call("abc", function(s) {
	return s.toUpperCase();
});
```

**`concat` 是例外**：**另一个 `Array` 方法 `concat` 不能很好地适用于这种仿真数组**——**该方法会检查参数的 `[[Class]]` 属性，如果参数是一个真实的数组，那么 `concat` 会将数组内容连接起来作为结果；否则，参数将以一个单一的元素来连接**。

```javascript
function namesColumn() {
	return ["Names"].concat(arguments);
}
namesColumn("Alice", "Bob", "Chris"); // ["Names", {0:"Alice", 1:"Bob", 2:"Chris"}]
```

**转换方法**：**为使 `concat` 将一个类数组对象视为真实数组，不得不转换数组——实现该转换的一个流行的方法是在类数组对象上调用 `slice` 方法**：

```javascript
function namesColumn() {
	return ["Names"].concat([].slice.call(arguments));
}
namesColumn("Alice", "Bob", "Chris"); // ["Names", "Alice", "Bob","Chris"]
```

> [!tip] 结论
> **对于类数组对象，通过提取方法并使用 `call` 来复用通用的 `Array` 方法；任意一个具有索引属性和恰当 `length` 属性的对象都可以直接使用通用的 `Array` 方法。**

#### 第 52 条：数组字面量优于数组构造函数

```javascript
var a = [1,2,3,4,5];
// 也可以使用数组构造函数来替代
var a = new Array(1,2,3,4,5);
```

> [!warning] 两个使用 `new Array` 的风险
> 1. **使用 `new Array` 需要确保没人重新包装过 `Array` 变量**：

```javascript
function f(Array) {
	return new Array(1,2,3,4,5);
}
f(String); // new String(1)
```

> 2. **还必须确保没人修改过全局的 `Array` 变量**：

```javascript
Array=String;
new Array(1,2,3,4,5); // new String(1)
```

> [!note] 单参数的陷阱（必背）
> **如果使用单个数组参数来调用 `Array` 构造函数，效果完全不同。它试图创建一个没有元素的数组，但其 `length` 属性为给定的参数。**
> **即 `[17]` 和 `new Array(17)` 是不同的，但 `["Hello"]` 和 `new Array("Hello")` 是相同的。**

> **结论：使用数组字面量替代数组构造函数。**

### C.4 第 3 章 使用函数（来自 `f1f705bdbb73b4da.txt`）

#### 第 18 条：理解函数调用、方法调用及构造函数调用之间的不同

**在面向对象编程中，函数、方法和类的构造函数是三种不同的概念，但在 JavaScript 中，它们只是单个构造对象的三种不同的使用模式。**

**① 最简单的使用方式是函数调用**

```javascript
function hello(username) {
	return "hello, "+username;
}
hello("aaa");
```

**② 第二种是方法调用**——**JavaScript 中的方法不过是对象的属性恰好是函数而已**

```javascript
var obj = {
	hello: function() {
		return "hello, "+this.username;
	},
	username: "Gans"
};
obj.hello();
```

> [!note] 接收者（receiver）
> **`hello` 方法使用 `this` 变量访问 `obj` 对象的属性 `username`。`this` 变量的绑定是在调用时（运行时）确定的**；**绑定到 `this` 变量的对象被称为调用接收者**。
> **表达式 `obj.hello()` 在 `obj` 对象中查找名为 `hello` 的属性，并将 `obj` 对象作为接收者，然后调用该属性。**

**由于方法就是通过特定对象调用函数，一个普通的函数也可以引用 `this` 变量然后作为方法调用**：

```javascript
function hello() {
	return "hello, "+this.username;
}
var obj1 = {
	hello: hello,
	username: "Jhon"
};
obj1.hello(); // hello, Jhon
```

> **但如果将 `hello` 直接作为函数调用将报错（结果不符预期）**：

```javascript
hello(); // hello, undefined
```

> [!warning] 风险（必背）
> **一个非方法（nonmethod）的函数调用会将全局对象作为接收者**，在这种情况下**全局对象没有名为 `username` 的属性，所以产生了 `undefined`**。
> **如果方法需要 `this` 变量，则将方法改为函数不好，因为可能 `this.xxx` 会匹配到全局对象的 `xxx`。**
> **另外，ES5 的 `"use strict"` 模式会将 `this` 变量的默认绑定值改为 `undefined`，会立即抛出错误**：

```javascript
function hello() {
	return "hello, "+this.username;
}
hello(); //error:
```

**③ 函数的第三种用法是通过构造函数使用**——**构造函数也是由 `function` 运算符定义的**

```javascript
function User(name, passwordHash) {
	this.name=namel;
	this.passwordHash=passwordHash;
}
```

```javascript
// 使用new操作符调用User则视其为构造函数
var u = new User("as","bb");
u.name // "aa"
```

> [!note] 与函数调用的区别
> **与函数调用不同，构造函数将一个全新的对象作为 `this` 变量的值，并隐式返回这个新对象作为调用结果。构造函数的主要职责是初始化该新对象。**

> [!warning] 原文笔误（照实标注）
> 构造函数中 `this.name=namel;` 应为 `this.name=name;`；且 `new User("as","bb")` 后注释 `u.name // "aa"` 与传入的 `"as"` 不一致。**原样保留并标注。**

#### 第 19 条：熟练掌握高阶函数

**高阶函数就是那些将函数作为参数或返回值的函数。** **将函数作为参数（通常称为回调函数，因为高阶函数"随后调用"它）。**

**高阶函数可以简化代码**：

```javascript
var names = ["1","2","3"];
var upper = [];
for (var i=0, n=names.length ; i<n; i++) {
	upper[i] = names[i].toUpperCase();
}
upper;
```

```javascript
// 利用高阶函数map可以简化代码：
var names = ["1","2","3"];
var upper = names.map(function(name) {
	return name.toUpperCase();
});
upper;
```

**引入高阶函数的信号：出现重复代码或相似代码**

```javascript
var aIndex = "a".charCodeAt(0); // 97
var alphabet = "";
for (var i=0 ; i<26 ; i++) {
	alphabet += String.fromCharCode(aIndex+i);
}
alphabet; // "abcdefg..."
```

> **假设还有另一段代码类似，是生成数字的，那么可抽象一个通用方法去计算**：

```javascript
function buildString(n, callback) {
	var result = "";
	for (var i=0 ; i<n ; i++) {
		result += callback(i);
	}
	return result;
}
var alphabet = buildString(26, function(i) {
	return String.fromCharCode(aIndex+i);
})
```

#### 第 20 条：使用 `call` 方法自定义接收者来调用方法

**一般函数或方法的接收者（即绑定到特殊关键字 `this` 的值）是由调用者的语法决定的。有时需要使用自定义接收者来调用函数，因为该函数可能并不是期望的接收者对象的属性。**

**不好的做法：临时挂属性**

```javascript
obj.temporary = f;
var result = obj.temporary(arg1, arg2);
delete obj.temporary;
```

> **这种方式不仅难用，而且相当危险**——**如果 `obj` 中有 `temporary` 属性，会导致覆盖**；**一般来说随意给对象添加属性不是好的实践**。

**正确做法：用 `call`**

```javascript
f.call(obj, arg1, arg2, arg3); // obj指定了接收者对象
```

> **此行为与直接调用函数类似**：`f(arg1, arg2, arg3);`

**典型场景**：**当调用的方法已经被删除、修改或覆盖时，`call` 就排上用场了。** **`hasOwnProperty` 对象可以被任意的对象调用，甚至是一个字典对象**——**在字典对象中，查找 `hasOwnProperty` 属性会得到该字典对象的属性值，而不是继承过来的方法**。**即使用 `call` 可以调用在给定的对象中不存在的方法**：

```javascript
var hasOwnProperty = {}.hasOwnProperty;
dict.foo = 1;
delete dict.hasOwnProperty;
hasOwnProperty.call(dict, "foo"); // true
hasOwnProperty.call(dict, "hasOwnProperty"); // false
```

#### 第 21 条：使用 `apply` 方法通过不同数量的参数调用函数

**假设有个函数的参数可变**：

```javascript
average(1,2,3);
average(1);
average(3,2,1,4,5,7);
```

**函数对象配有一个内置的 `apply` 方法，它与 `call` 类似，但是专门为"以不同数量的参数调用函数"这一目的设计的。** **`apply` 方法需要一个参数数组，然后将数组的每一个元素作为调用的单独参数调用该函数。** **除了参数数组，`apply` 方法指定第一个参数绑定到被调用函数的 `this` 变量。**

```javascript
var scores = getAllScores();
average.apply(null, scores);
```

> **由于 `average` 函数没有引用 `this` 变量，因此可以简单地传递 `null`。**
> **如果 `scores` 有三个元素，上述代码等价于 `average(scores[0], scores[1], scores[2])`。**

**`apply` 也可用于可变参数方法**：

```javascript
var buffer = {
	state: [],
	append: function() {
		for (var i=0 , n=arguments.length ; i<n ;i++) {
			this.state.push(arguments[i]);
		}
	}
};
```

```javascript
buffe.append("Hello, ");
buffer.append(firstName, " ", lastName);
buffer.append(newline);
```

```javascript
// 借助于apply方法的this参数，可以重新指定数组调用的append
buffer.append.apply(buffer, getInputStrings());
```

> [!note] 结论
> **使用 `apply` 方法指定一个可计算的参数数组来调用可变参数的函数；使用 `apply` 方法的第一个参数给可变参数的方法提供一个接收者。**

> [!warning] 原文笔误（照实标注）
> 语料中 **`buffe.append("Hello, ");`**（应为 `buffer.append`）。原样保留并标注。

#### 第 22 条：使用 `arguments` 创建可变参数的函数

**每个函数都隐式提供一个 `arguments` 的局部变量**，**它给实参提供了一个类似数组的接口**，**它给每个实参提供一个索引属性去引用**。使用隐式对象 `arguments` 可实现可变参数的函数。

> [!tip] 配套建议
> **如果想使用计算的数组参数来调用可变参数的函数，只能使用 `apply` 方法调用。**
> **好的经验法则是：如果提供了一个便利的可变参数函数，最好也提供一个需要显式指定数组的固定元数的版本。**

```javascript
function average() {
	return averageOfArray(arguments);
}
function averageOfArray(a) {
	for (var i=0 , sum=0, n=a.length..)
}
averageOfArray([2,3,4,5,4,6,7]);
```

> **这样就无需借助 `apply` 方法。**

> [!warning] 语料缺失标注
> `averageOfArray` 的函数体在语料中写作 **`for (var i=0 , sum=0, n=a.length..)`** ——**循环体缺失、结尾多出两个点**。**原文此处不完整，如实标注，不补写。**

#### 第 23 条：永远不要修改 `arguments` 对象

**`arguments` 对象可能看起来像一个数组，但有时表现的不像。** **`arguments` 对象自身不是标准的 `Array` 类型的实例，因此不能直接调用 `arguments.shift()` 方法。**

**反例**：

```javascript
function callMethod(obj, method) {
	var shift = [].shift;
	shift.call(arguments);
	shift.call(arguments);
	return obj[method].apply(obj, arguments);
}
var obj = {
	add: function(x, y) {return x+y;}
};
callMethod(obj, "add", 17, 25); // error
```

> [!warning] 出错原因（原书详解，必背）
> **`arguments` 对象并不是函数参数的副本——所有命名参数都是 `arguments` 对象中对应索引的别名。**
> **即使通过 `shift` 方法移除 `arguments` 对象中的元素之后，`obj` 仍然是 `arguments[0]` 的别名，`method` 仍然是 `arguments[1]` 的别名。**
> **所以函数中 `obj[method]` 看似在提取 `obj["add"]`，其实是提取 `17[25]`，所以报错。**

**严格模式的差异**：**在 ES5 严格模式下，函数参数不支持对其 `arguments` 对象取别名。**

```javascript
function strict(x) {
	"use strict";
	argumengts[0] = "modified";
	return x === arguments[0];
}
strict("3"); // false
```

> **如果去掉 `use strict`，返回 `true`。**

> [!tip] 处方
> **不要修改 `arguments`，最好一开始复制到一个真正的数组中**：

```javascript
var args = [].slice.call(arguments);
```

> **该实例不会有任何别名，并且可以使用 `Array` 标准方法。**

> [!warning] 原文笔误（照实标注）
> 语料写作 **`argumengts[0]`**，应为 **`arguments[0]`**。原样保留并标注。

#### 第 24 条：使用变量保存 `arguments` 的引用

**问题代码**：

```javascript
function values() {
	var i=0, n=arguments.length;
	return {
		hasNext: function() {
			return i<n;
		},
		next: function() {
			if (i>=n) {
				throw new Error("aa");
			}
			return arguments[i++]; // wrong numbers
		}
	}
}
var it = values(1,4,1,4,2,1,3,5,6);
it.next(); // undefined
it.next(); // undefined
it.next(); // undefined
```

> [!warning] 原因（核心）
> **调用 `next` 导致一个新的 `arguments` 变量被隐式绑定到每个函数体内。**
> **由于迭代器的 `next` 函数含有自己的 `arguments` 对象，所以当返回 `arguments[i++]` 时，访问的是 `it.next` 的参数，而不是 `values` 函数中的参数。**

**解决方案：用变量保存外层 `arguments` 的引用**

```javascript
function values() {
	var i=0, n=arguments.length, a=arguments;
	return {
		hasNext: function() {
			return i<n;
		},
		next: function() {
			if (i>=n) {
				throw new Error("aa");
			}
			return a[i++]; // wrong numbers
		}
	}
}
```

> [!tip] 结论
> **当引用 `arguments` 时当心函数嵌套层级。绑定一个明确作用域的引用到 `arguments` 变量，从而可以在嵌套的函数中引用它。**

> [!warning] 原文残留（照实标注）
> 修正版中仍保留注释 **`// wrong numbers`**，实际已修正。**原样保留并标注。**

#### 第 25 条：使用 `bind` 方法提取具有确定接收者的方法

**由于方法与"值为函数的属性"没区别，因此很容易提取方法并将提取出的函数作为回调函数直接传递给高阶函数，但这也很容易忘记将提取出的函数的接收者绑定到该函数被提取出的对象上。**

```javascript
var buffer = {
	entries: [],
	add: function(s) {
		this.entries.push(s);
	},
	join: function() {
		return this.entries.join("")
	}
};
```

**错误写法**：

```javascript
var soruce = ["867", "-", "5309"];
source.forEach(buffer.add); // error: entries is not defined
```

> **提取一个方法不会将方法的接收者绑定到该方法所属的对象上。**
> **由于 `forEach` 使用全局对象作为接收者，全局对象没有 `entries` 属性，因此代码抛出一个错误。**

**修正方案一：利用 `forEach` 的第二个参数（接收者）**：

```javascript
var soruce = ["867", "-", "5309"];
source.forEach(buffer.add, buffer); 
buffer.join();
```

**修正方案二（当高阶函数不支持接收者参数时）：用匿名函数包一层**

```javascript
var soruce = ["867", "-", "5309"];
source.forEach(function(s) {
	buffer.add(s);
}); 
buffer.join()
```

> **当给高阶函数传递对象方法时，使用匿名函数在适当的接收者上调用该方法。**

**修正方案三（ES5）：`bind`**

```javascript
var soruce = ["867", "-", "5309"];
source.forEach(buffer.add.bind(buffer));
buffer.join();
```

> [!note] 关键性质
> **`buffer.add.bind(buffer)` 创建了一个新函数，行为一样，但它的接收者绑定到了 `buffer` 对象，而原有函数的接收者保持不变。**

```javascript
buffer.add === buffer.add.bind(buffer); // false
```

> **结论：使用 `bind` 方法创建绑定到适当接收者的函数。**

> [!warning] 原文笔误（照实标注）
> 语料多处写作 **`var soruce = [...]`**（应为 `source`），但下面 `forEach` 用的是 `source.forEach(...)`。**变量名不一致，原样保留并标注。**

#### 第 26 条：使用 `bind` 方法实现函数柯里化

**函数对象的 `bind` 方法除了将方法绑定到接收者的用途外，还有其他用途。**

```javascript
function simpleURL(protocol, domain, path) {
	return protocol+"://"+domain+"/"+path;
}
```

**原始构造方式**：

```javascript
var urls = paths.map(function(path) {
	return simpleURL("https", siteDomain, path);
});
```

**用 `bind` 自动构造该匿名函数**：

```javascript
var urls = paths.map(simpleURL.bind(null, "http", siteDomain));
```

> [!note] 机制
> **对 `simpleURL.bind` 的调用产生一个委托到 `simpleURL` 的新函数。**
> **`bind` 方法的第一个参数用于提供接收者；由于 `simpleURL` 不需要引用 `this` 变量，所以可以给任何值。**
> **`simpleURL.bind` 的其余参数和提供给新函数的所有参数共同组成传递给 `simpleURL` 的参数（`("https", siteDomain, path)`）。**

> [!note] 定义（必背）
> **将函数与其参数的一个子集绑定的技术称为函数**柯里化**（currying）。**

> [!tip] 结论
> **使用 `bind` 方法实现函数柯里化，即创建一个固定需求参数子集的委托函数；传入 `null` 或 `undefined` 作为接收者的参数来实现函数柯里化，从而忽略其他接收者。**

> [!warning] 原文不一致（照实标注）
> 原始写法中传的是 **`"https"`**，`bind` 版本传的是 **`"http"`**。**两处协议不一致，如实标注，未代为统一。**

#### 第 28 条：不要信赖函数对象的 `toString` 方法

**JavaScript 函数有一个非凡的特性：将源代码重现为字符串的能力。**

```javascript
(function(x) {
	return x+1;
}).toString() // "function (x) {\n reutrn x+1; \n}"
```

> [!warning] 三条限制
> 1. **不同引擎产生的字符串不同，甚至产生和函数无关的字符串。**
> 2. **当函数是使用纯 JavaScript 实现的，那么 JavaScript 引擎会试图提供该函数的源码表示。下面是一个失败的例子，因为使用了由宿主环境的内置库提供的函数**：

```javascript
(function(x) {
	return x+1;
}).bind(16).toString(); // "function (x) {\n [native code] \n}"
```

> **`bind` 函数由其他编程语言（C++）实现，宿主环境提供的是一个编译后的函数，在此环境下该函数没有 JavaScript 的源码可供表示。**
>
> 3. **由 `toString` 生成的源代码并不展示闭包中保存的、与内部变量引用相关的值**：

```javascript
(function(x) {
	return function(y) {
		return x+y;
	}
})(42).toString(); // "function (x) {\n reutrn x+y; \n}"
```

> **尽管函数实际上是一个绑定 `x` 为 42 的闭包，但结果字符串仍然包含了一个引用了 `x` 的变量。**

> [!warning] 原文笔误（照实标注）
> 示例中 `return` 被写作 **`reutrn`**（字母换位）。原样保留并标注。
> 另注：语料中**第 27 条缺失**（第 26 条后直接到第 28 条），**编号缺失如实标注，不补写**。

### C.5 第 4 章 对象和原型（来自 `ca37c31a1a85577a.txt`）

#### 第 30 条：理解 `prototype`、`getPrototypeOf` 和 `__proto__` 之间的不同

**原型包括三个独立但相关的访问器**：

| 访问器 | 用途 |
|---|---|
| **`C.prototype`** | **用于建立由 `new C()` 创建的对象的原型** |
| **`Object.getPrototypeOf(obj)`** | **ES5 中用来获取 `obj` 对象的原型对象的标准方法** |
| **`obj.__proto__`** | **获取 `obj` 对象的原型对象的非标准方法** |

```javascript
function User(name, passwordHash) {
	this.name = name;
	this.passwordHash = passwordHash;
}
User.prototype.toString = function() {
	return "[User "+this.name+"]";
}
User.prototype.checkPassword = function(password) {
	return hash(password) === this.passwordHash
}
var u = new User("aa", "bb");
```

```
Function.prototype
	.apply
	.bind
	.call
	  ↑
	  ↑
  User								User.prototype
	.prototype------------->   .toString
										.checkPassword
												↑
												↑ prototype
												↑
									         u
										  .name
										  .passwordHash
```

> [!note] 查找顺序（原文原话）
> **属性和方法查找会从自身的属性开始搜索**——**例如，`u.name` 以及 `u.passwordHash` 返回的是对象 `u` 的直接属性的当前值**；
> **假如没有在对象 `u` 中找到相应的属性，才会接着查找 `u` 的原型对象**——**例如，访问 `u.checkPassword`，返回的是存储在 `User.prototype` 中的方法**。

```javascript
Object.getPrototyeOf(u) === User.prototype;  u.__proto__ === User.prototype;  //true
```

> [!note] 类的本质（必背）
> **JavaScript 中的类本质上是一个构造函数（`User`）与一个用于在该类（`User.prototype`）实例间共享方法的原型对象的结合。**
> **即：类是由一个构造函数和一个关联的原型组成的一种设计模式。**

#### 第 31 条：使用 `Object.getPrototypeOf` 函数而不要使用 `__proto__` 属性

**由于不是所有 JavaScript 环境都支持 `__proto__` 属性。比如，对于拥有 `null` 原型的对象，不同的环境处理得不一样。**

```javascript
// 在一些环境下，__proto__属性继承自Object.prototype，因此，拥有null原型的对象没有这个特殊的__proto__属性
var empty = Object.create(null); 
"_proto_" in empty; //false
```

```javascript
// 另一些环境总是特殊处理__proto__而不管对象状态
var empty = Object.create(null); 
"_proto_" in empty; //true
```

> [!note] 结论
> **但无论在什么情况下，`Object.getPrototypeOf` 都是有效的。**

**对于没有提供该 ES5 API 的环境，可以利用 `__proto__` 属性来实现 `Object.getPrototypeOf`**：

```javascript
if (type Object.getPrototypeOf === "undefined") {
	Object.getPrototypeOf = function(obj) {
		var t = type obj;
		if (!obj || (t == "object" && t !== "function")) {
			throw new TypeError("not an obj");
		}
		return obj._proto_;
	}
}
```

> [!warning] 原文笔误（照实标注）
> 语料中 `type` 应为 **`typeof`**（出现三次：`type Object.getPrototypeOf`、`var t = type obj`、`if (type Object.create === "undefined")`）。**原样保留并标注。**

#### 第 32 条：始终不要修改 `__proto__` 属性

1. **避免修改 `__proto__` 属性以防引起性能问题。**
2. **使用 `Object.create` 函数给新对象设置自定义的原型。**

> [!info] 呼应来源 A
> 来源 A 第 2 章"原型链"一节说明了原因：**修改原型相关属性会让引擎无法优化属性访问**，且**原型是被所有实例共享的**。

#### 第 33 条：使用构造函数与 `new` 操作符无关

**如果调用者忘记使用 `new` 操作符调用该构造函数，该函数会假设接收者是全局对象**：

```javascript
function User(name, passwordHash) {
	this.name = name;
	this.passwordHash = passwordHash;
}
var u = User("aa","bb");
u; // undefined
this.name; // "aa"
this.passwordHash; // "bb"
```

**方案一：用严格模式让错误尽早暴露**

```javascript
function User(name, passwordHash) {
	"use strict";
	this.name = name;
	this.passwordHash = passwordHash;
}
var u = User("aa","bb"); // error: this is undefined
```

> **这种情况下，错误的调用导致一个运行时错误：`User` 的第一行试图给 `this.name` 赋值，这会抛出 `TypeError` 异常。**
> **因此，使用严格的构造函数至少会帮助调用者尽早发现 bug。**

**方案二：健壮写法（检查接收者）**

```javascript
function User(name, passwordHash) {
	if (!(this instanceof User)) {
		return new User(name, passwordHash);
	}
	this.name = name;
	this.passwordHash = passwordHash;
}
```

> **这种方式，不管以函数的方式还是以构造函数的方式调用 `User` 函数，它都返回一个继承自 `User.prototype` 的对象。**

> [!warning] 方案二的缺点
> **它需要额外的函数调用，很难适用于可变参数函数**，**因为没有一种直接模拟 `apply` 方法将可变参数函数作为构造函数调用的方式**。

**方案三：另一种写法**

```javascript
function User(name, passwordHash) {
	var self = this instanceof User? this: Object.create(User.prototype);
	this.name = name;
	this.passwordHash = passwordHash;
	return self;
}
```

> ① **当没有使用 `new` 方式调用，`Object.create` 创建一个以 `User.prototype` 为原型的对象**，并且该对象已经初始化了 `name` 和 `passwordHash` 属性。
> ② **假设在没有 ES5 的环境中，可以模拟 `Object.create`**：

```javascript
if (type Object.create === "undefined") {
	Object.create = function(prototype) {
		function C() { }
		C.prototype = prototype;
		return new C();
	}
}
```

> ③ **当使用 `new` 调用时，由于 JavaScript 允许 `new` 表达式的结果可以被构造函数中的显式 `return` 语句所覆盖，`new` 表达式的结果为返回的 `self` 对象。**

> [!warning] 原文笔误（照实标注）
> 方案三中给属性赋值用的是 **`this.name = name;`**，但返回的是 **`self`**；在非 `new` 调用下 `this` 是全局对象，**属性并未落到 `self` 上**。应为 `self.name = name;`。**原文逻辑存在缺陷，如实标注，未代为改写。**

#### 第 34 条：在原型中存储方法

**JavaScript 完全可能不借助原型编程**——下面的 `User` 类型完全不用在其原型中定义任何特殊的方法：

```javascript
function User(name, passwordHash) {
	this.name = name;
	this.passwordHash = passwordHash;
	this.toString = function() { return "[User "+this.name+"]"; };
	this.checkPassword = function() { return hash(password) === this.passwordHash; };
}
```

> [!warning] 代价（量化，必背）
> **大多数情况下，这个类和其原始版本一样。但当构造多个 `User` 实例时，就有区别。**

```javascript
var u1 = new User(...);
var u2 = new User(...);
var u3 = new User(...);
```

> **每个实例都包含 `toString` 和 `checkPassword` 方法的副本，而不是通过原型共享这些方法，所以总共有 6 个函数对象。**

```
															User.prototype
		↑----------------------------------------------↑----------------------------------↑
prototype													prototype								prototype

.toString												  .toString									.toString
.checkPassword										  .checkPassword						.checkPassword
name														  name										name
.passwordHash										  .passwordHash							.passwordHash	
```

> [!info] 与来源 A 第 2 章对照
> 本条讲的是**内存**（3 个实例 → 6 个函数对象）；来源 A 2.4 讲的是**速度**（原型链越深越慢）。
> **折中结论：方法放原型（省内存），热路径上的属性访问可考虑实例属性（省查找）。**

#### 第 35 条：使用闭包存储私有数据

**JavaScript 中所有属性名都是一个字符串**——**任意一段程序都可以简单地通过访问属性名来获取相应的对象属性**，例如 **`for...in` 循环、ES5 的 `Object.keys()` 和 `Object.getOwnPropertyNames()` 函数**等特性都能轻易获取到对象的所有属性名。

**约定而非强制**：**通常，JavaScript 使用一些约定而不是强制措施定义私有属性**，如**给私有属性的属性名前置或后置一个下划线字符（`_`）**——**但这并没有强制信息隐藏**。

**当需要强制信息隐藏，可以使用闭包**：

> [!note] 闭包 vs 对象（必背对比）
> **闭包是一种数据结构，它将数据存储在封闭的变量中而不提供对这些变量的直接访问，获取闭包内部结构的唯一方式是该函数显式提供获取它的途径。**
> **对象和闭包有相反的策略：对象的属性会被自动暴露出去，而闭包中的变量会被自动隐藏。**

```javascript
function User(name, passwordHash) {
	this.toString = function() { 
		 return "[User "+name+"]";
	};
	this.checkPassword = function(password) { 
		return hash(password) === passwordHash; 
	};
}						  
```

> **`User` 函数使用变量而不是 `this.xx` 属性的方式引用 `name` 和 `password`，`User` 的实例根本不包含任何实例属性，因此外部代码不能直接访问 `User` 实例的 `name` 和 `passwordHash` 变量。**

> [!warning] 代价（呼应第 34 条）
> **使用这个方法的缺点是：为了让构造函数中的变量在使用它们的方法的作用域内，这些方法必须置于实例对象中**——**如第 34 条讨论的，导致方法副本扩散。**

> [!tip] 结论
> **闭包变量是私有的，只能通过局部的引用获取；将局部变量作为私有数据从而通过方法实现信息隐蔽。**

#### 第 36 条：只将实例状态存储在实例对象中

**由于原型对象和实例对象是一对多的关系，一种错误的做法是不小心将每个实例的数据存储到了其原型中。**

**错误实现**：

```javascript
function Tree(x) {
	this.value = x;
}
Tree.prototype = {
	children: [], // should be instance state
	addChild: function(x) {
		this.children.push(x);
	}
}
var left = new Tree(2);
left.addChild(1);
left.addChild(3);
var right = new Tree(6);
right.addChild(5);
right.addChild(7);
var top = new Tree(4);
right.addChild(left);
right.addChild(right);

top.children // [1,3,5,7,left,right]
```

> [!warning] 后果
> **每次调用 `addChild`，都将值添加到 `Tree.prototype.children` 数组中。`Tree.prototype.children` 数组包含了任何地方按序调用 `addChild` 方法时传入的所有节点。这使得 `Tree` 对象呈现不相干的状态。**

```
																Tree.prototype
																	.children-------->[1,3,5,7,left,right]
																	.addChild
				↑----------------------------------------------↑----------------------------------↑
prototype													prototype								prototype
left															right										top
.value---->2												.value--->6								.value--->4
```

**正确实现**：

```javascript
function Tree(x) {
	this.value = x;
	this.children = [];
}
Tree.prototype = {
	addChild: function(x) {
		this.children.push(x);
	}
}
```

```
																Tree.prototype						
																	.addChild
				↑----------------------------------------------↑----------------------------------↑
prototype													prototype								prototype
left															right										top
.value---->2												.value--->6								.value--->4
.children--->[1,3]										.children--->[5,7]					.children--->[left,right]
```

> [!tip] 三条结论（必背）
> 1. **通常，在一个类的多个实例间共享方法是安全的，因为方法通常无状态。**
> 2. **一般，不可变数据可以被存储在原型中从而被安全共享。**
> 3. **共享可变数据可能会出现问题，因为原型是被其所有的实例共享的；将可变的实例状态存储在实例对象中。**

#### 第 37 条：认识到 `this` 变量的隐式绑定问题

```javascript
function CSVReader(separators) {
	this.separators = separators || [","];
	this.regexp = new RegExp(this.separators.map(function(sep) {
		return "\\"+sep[0];
	}).join("|"))
}
CSVReader.prototype.read = function(str) {
	var lines = str.trim().split(/\n/);
	return lines.map(function(line) {
		return line.split(this.regexp); // wrong
	});
}
var reader = new CSVReader();
reader.read("a,b,c\nd,e,f\n"); 
```

> [!warning] 问题（必背）
> **期望在 `lines.map` 中使用 `regexp` 属性，但是 `map` 函数将其回调函数的接收者绑定到 `lines` 数组，该 `lines` 数组并没有 `regexp` 属性，导致 `this.regexp` 产生 `undefined` 值。**

**解法一：`map` 的第二个参数（接收者）**

```javascript
CSVReader.prototype.read = function(str) {
	var lines = str.trim().split(/\n/);
	return lines.map(function(line) {
		return line.split(this.regexp); 
	}, this);
}
```

**解法二：`var self = this` 别名**

```javascript
CSVReader.prototype.read = function(str) {
	var lines = str.trim().split(/\n/);
	var self = this; // 作为当前作用域的this绑定的额外别名
	return lines.map(function(line) {
		return line.split(self.regexp); 
	});
}
```

**解法三：ES5 的 `bind`**

```javascript
CSVReader.prototype.read = function(str) {
	var lines = str.trim().split(/\n/);
	return lines.map(function(line) {
		return line.split(this.regexp); // wrong
	}.bind(this));
}
```

> [!warning] 原文残留（照实标注）
> 解法三的代码中仍保留注释 **`// wrong`**，但已是修正后的正确写法。**原样保留并标注。**

> [!info] 呼应来源 B 第 2 章
> 这与来源 B 2.2.2 的"事件里嵌套函数 `this` 指向 `window`"是**同一个问题的两个场景**——修法完全一致：`self` / `bind` / 接收者参数。

#### 第 38 条：在子类的构造函数中调用父类的构造函数

**基类 `Scene`**：

```javascript
function Scene(context, width, height, images) {  
    this.context = context;  
    this.width = width;  
    this.height = height;  
    this.images = images;  
    this.actors = [];  
}  
Scene.prototype.register = function(actor) {  
    this.actors.push(actor);  
};  
Scene.prototype.unregister = function(actor) {  
    var i = this.actors.indexOf(actor);  
    if (i >= 0) {  
        this.actors.splice(i, 1);  
    }  
};  
Scene.prototype.draw = function() {  
    this.context.clearRect(0, 0, this.width, this.height);  
    for (var a = this.actors, i = 0, n = a.length; i < n; i++) {  
        a[i].draw();  
    }  
}; 
```

**角色基类 `Actor`**：

```javascript
function Actor(scene, x, y) {  
    this.scene = scene;  
    this.x = x;  
    this.y = y;  
    scene.register(this);  
}  
Actor.prototype.moveTo = function(x, y) {  
    this.x = x;  
    this.y = y;  
    this.scene.draw();  
};  
Actor.prototype.exit = function() {  
    this.scene.unregister(this);  
    this.scene.draw();  
};  
Actor.prototype.draw = function() {  
    var image = this.scene.images[this.type];  
    this.scene.context.drawImage(image, this.x, this.y);  
};  
Actor.prototype.width = function() {  
    return this.scene.images[this.type].width;  
};  
Actor.prototype.height = function() {  
    return this.scene.images[this.type].height;  
};  
```

**子类 `SpaceShip`**：

```javascript
function SpaceShip(scene, x, y) {  
    Actor.call(this, scene, x, y);  
    this.points = 0;  
} 
```

> [!note] 两步（必背）
> **为了让 `SpaceShip` 的实例也能够拥有所有角色应该有的属性，所以在 `SpaceShip` 的构造函数体内首先调用了父类（`Actor`）的构造函数**，**紧接着会初始化 `SpaceShip` 实例自身的属性，比如以上的 `points`。**
> **为了让 `SpaceShip` 类型确确实实地成为 `Actor` 类型的子类型，`SpaceShip` 类型的 `prototype` 对象也必须要继承自 `Actor` 类型的 `prototype` 对象。这可以通过 ES5 提供的 `Object.create` 方法完成**：

```javascript
SpaceShip.prototype = Object.create(Actor.prototype);  
```

> [!warning] 不要用 `new Actor()` 做子类原型（两个问题）
> **如果试图使用 `Actor` 的构造函数来创建 `SpaceShip` 的原型对象，会有几个问题**：`SpaceShip.prototype = new Actor();`
> ① **在调用 `Actor` 构造函数的时候，没法传入合理的参数。因为 `Actor` 接受场景对象和坐标信息作为参数，而 `SpaceShip` 类型的 `prototype` 对象不需要接受这些属性，这些属性应该作为 `SpaceShip` 类型的实例属性。**
> ② **父类型的构造函数只能在子类型的构造函数中被调用，而子类型的 `prototype` 对象是继承自父类型的 `prototype` 对象。**

**原型创建后添加共享属性**：

```javascript
SpaceShip.prototype.type = "spaceShip";  
SpaceShip.prototype.scorePoint = function() {  
    this.points++;  
};  
SpaceShip.prototype.left = function() {  
    this.moveTo(Math.max(this.x - 10, 0), this.y);  
};  
SpaceShip.prototype.right = function() {  
    var maxWidth = this.scene.width - this.width();  
    this.moveTo(Math.min(this.x + 10, maxWidth), this.y);  
}; 
```

> [!tip] 结论
> **在子类构造函数中显式传入 `this` 作为显式的接收者调用父类构造函数；使用 `Object.create` 函数来构造子类的原型对象以避免调用父类的构造函数。**

#### 第 39 条：不要重用父类的属性名

```javascript
function Actor(scene, x, y) {
	this.scene = scene;
	this.x = x;
	this.y = y;
	this.id = ++Actor.nextID;
	scene.register(this);
}
Actor.nextID = 0;
```

```javascript
// 假设它有子类
function Alien(scene, x, y, direction, speed, strength) {
	Actor.apply(this, scene, x, y);
	this.direction = direction;
	this.speed = speed;
	this.strength = strength;
	this.damage = 0;
	this.id = ++Actor.nextID;
}
Actor.nextID = 0;
```

> [!warning] 冲突原因（必背）
> **这段代码导致 `Alien` 类与 `Actor` 类之间有冲突。两个类都试图给实例属性 `id` 写数据。**
> **虽然每个类都认为该属性是"私有"的，事实是该属性存储在实例对象上并命名为一个字符串。**
> **如果在继承中的两个类指向相同的属性名，那么它们指向的是同一个属性。**

> [!tip] 三条准则
> 1. **因此，子类必须始终留意其父类使用的所有属性，即使那些属性在概念上是私有的。**
> 2. **解决方法是使用不同的属性名称。**
> 3. **留意父类使用的所有属性名；不要在子类中重用父类的属性名。**

> [!warning] 原文笔误（照实标注）
> 子类中写作 **`Actor.apply(this, scene, x, y);`** —— `apply` 的第二个参数应为**数组**，正确写法是 **`Actor.apply(this, [scene, x, y]);`** 或改用 `Actor.call(this, scene, x, y);`（与第 38 条一致）。**原样保留并标注。**

#### 第 42 条：避免使用轻率的猴子补丁

**由于对象共享原型，因此每一个对象都可以增加、删除或修改原型的属性，这个有争议的实践被称为猴子补丁（monkey patching）。**

```javascript
Array.prototype.split = function () {	
..
}
```

> **它可以给任何对象添加属性**——**如数组如果缺少一个 `split`，就可以这样添加，这样每个 `Array` 实例都有一个 `split` 方法**。

> [!warning] 风险
> **但是多个库以不兼容的方式给同一个原型打猴子补丁的时候，会冲突**：

```javascript
Array.prototype.split = function () {	
..
}
```

**替代方案：把补丁放进函数，让用户选择是否调用**

```javascript
function addArrayMethods() {
	Array.prototype.split = function(i) {
		return [this.slice(0, i), this.slice(i)];
	};
};
```

> **当调用 `addArrayMethods()` 方法时，才打开补丁。通过将修改置于一个导出函数中，使补丁成为可选的。**

> [!warning] 语料编号缺失（照实标注）
> 语料中**第 40、41 条缺失**（第 39 条后直接到第 42 条）。**编号缺失如实标注，不补写。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> **来源 A《高性能 JavaScript》**
> 1. 为什么 `<script>` 必须阻塞解析？IE8/FF3.5/Chrome2 支持并行下载后问题为何仍在？
> 2. 四种非阻塞加载方案各是什么？XHR 脚本注入为什么不适合大型网站？
> 3. `defer` 的下载时机与执行时机？IE 的 `readyState` 五取值？
> 4. LABjs 里 `$LAB.script(a).script(b).wait(fn)` 为什么不保证顺序？怎么修？
> 5. 四种数据类型的访问成本排序？局部变量为什么比全局变量快？
> 6. `with` / `catch` 改变作用域链的机制？哪个执行完自动恢复？
> 7. 闭包为什么让激活对象无法销毁？
> 8. `hasOwnProperty` 与 `in` 的区别？
> 9. DOM 与 JS 为何要"过桥"？15000 次 `innerHTML +=` 有多少次过桥？优化后呢？
> 10. HTML 集合为什么"活"？举出死循环例子。`children` 为什么比 `childNodes` 快？
> 11. 哪些属性/方法会强制刷新渲染队列？
> 12. 批量修改 DOM 的三步法？为什么文档片段最优？
> 13. 事件三阶段？IE 不支持哪个？**事件委托** 靠哪个阶段？
> 14. 四种循环类型？为什么 `for-in` 最慢？倒序循环为什么快？
> 15. Duff's Device 的原理与 50 万次迭代时的性能数据？
> 16. `if-else` 二分化的收益？查表法的复杂度优势？
> 17. 字符串连接：`str += "one" + "two"` 几步？拆成两句省什么？提速多少？IE 为何例外？
> 18. 正则工作的四步？回溯为什么是"影响性能的唯一原因"？"具体化"处方是什么？
> 19. 100 毫秒法则？`setTimeout(fn, 50)` 的 50 是入队还是执行？
> 20. 1000 项、每项 1ms：逐个处理 vs 每批 50 个，各自总耗时？
> 21. Worker 运行环境 8 项？`postMessage` 能传哪三类数据？
> 22. Ajax 五种请求技术？`readyState 3` 与 `4` 的差别？
> 23. MXHR 的最大缺点？100 图 → 1 请求提速多少倍？
> 24. 灯标原理？为什么返回 `204 No Content`？JSON-P 解析快多少倍？
> 25. 哪四种 API 造成二次评估？延迟加载 vs 条件预加载的差别与适用场景？
> 26. 紧凑与压缩的区别与数据？
>
> **来源 B《JavaScript 设计模式》**
> 27. 鸭子类型的核心是 HAS-A 还是 IS-A？为什么说 JS 的多态性与生俱来？
> 28. 原型编程的四条基本规则？JS 的根对象是谁？`Object.prototype` 的原型是什么？
> 29. `new Person()` 时 `Person` 是类吗？`a.__proto__` 指向谁？
> 30. `this` 的四种指向？构造器 `return` 对象/非对象时 `new` 的结果？
> 31. "丢失的 this" 如何产生？`document.getElementById` 短名为何抛异常？
> 32. `call` vs `apply` 参数差别？`call` 为何是 `apply` 的语法糖？首参 `null` 会怎样？
> 33. `bind` 的内部实现三步？`bind` 与 `apply` 的关键区别？
> 34. 循环里 `onclick` 为何全弹出 5？IIFE 怎么修？`img` 上报为何丢数据？
> 35. 闭包与对象的对比（"对象以方法包含过程，闭包以环境包含数据"）？
> 36. IE 下闭包 + DOM 为何泄漏？底层机制与解法？
> 37. AOP 的 `before`/`after` 实现？为何要 `apply(this, arguments)`？`after` 为何先存 `ret`？
> 38. 节流函数的三个状态变量？首次调用为何不延迟？
> 39. 惰性载入 vs 提前嗅探 vs 每次判断，三者代价？（对照来源 A 8.3 / 8.4）
>
> **附录 C《Effective JavaScript》**
> 40. `"use strict"` 的部署陷阱与两种解法？
> 41. JS 数字的精度范围？`NaN` 为什么不等于自身？正确检测法？
> 42. 七个假值？`==` 的强制转换规则表？
> 43. 分号插入的三条规则？哪五个开头字符会阻止插入？`return` 后换行的后果？
> 44. `with` 的两种危害（性能 + 正确性）？
> 45. 变量声明提升？`var` 的"槽（slot）"解释？IIFE 解法与其局限？
> 46. `for...in` 遍历数组为何得到 `00123456`？（key 是字符串）
> 47. `arguments` 为什么不能修改？为什么嵌套函数里要用变量保存它？
> 48. `bind` 实现**柯里化**的做法？为何首参传 `null`？
> 49. 原型三访问器（`prototype` / `getPrototypeOf` / `__proto__`）各自的用途？
> 50. 为什么"可变实例状态"不能放原型？（`Tree` 反例）

> [!tip] 复习建议
> 1. **先背数字**：100ms 法则、2048 字符、25ms 定时器、10%~40%、4~10 倍、快 10 倍、70%、26 秒 vs 1.5 秒、10000 次 `createElement`、6 个函数对象。
> 2. **再背对照表**：四种循环 / 五种 Ajax 技术 / 六种数据格式 / `call`-`apply`-`bind` / 延迟加载-预加载 / 紧凑-压缩。
> 3. **最后推演两条链**：`b.name` 的四级原型链查找；UI 线程队列里 JS 任务与 UI 更新的排队关系。
> 4. **两本书交叉看**：**闭包**（B 第 3 章的能力 ↔ A 第 2 章的代价）、分时函数（B 3.2.4 ↔ A 6.3/6.4）、惰性载入（B 3.2.4 ↔ A 8.3/8.4）、**事件委托**（A 3.10）。

## 相关笔记

- [[JavaScript]]
- **性能优化**
- **DOM**
- **重排与重绘**
- **事件委托**
- [[Ajax]]
- **Web Worker**
- **定时器**
- **闭包**
- **原型链**
- **作用域链**
- **高阶函数**
- **this**
- **call 与 apply**
- **柯里化**
- **函数节流**
- **鸭子类型**
- [[正则]]
- **LABjs**













