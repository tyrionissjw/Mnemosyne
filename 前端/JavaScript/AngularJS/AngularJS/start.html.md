---
title: "AngularJS start.html —— 启动引导、编译器与控制器"
source: "40316545c3017faf.txt"
author: ""
tags:
  - 前端/JavaScript
  - 前端/AngularJS
  - 前端/启动引导
  - 前端/依赖注入
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 10873
---

# AngularJS start.html —— 启动引导、编译器与控制器

> [!abstract] 全文主线
> 这份源文件是一个**教学用空壳 HTML**：`<body>` 里什么都没有，真正的全部内容写在开头的 `<!-- ... -->` 注释里。
> 注释讲透一条主线：**引入 `angular.min.js` 之后 [[AngularJS]] 还只是「库」（library），必须通过「启动引导」（bootstrap）才变成「框架」（framework）**。
> 引导三步固定不变：**① 创建注入器 `$injector` → ② 创建根作用域 `$rootScope` → ③ 以 `$compile` 编译 DOM 子树**。
> 之后才是编译器如何识别 **指令**（directive）、控制器如何给 `$scope` 挂模型与方法。

> [!tip] 复习建议
> 这篇是 AngularJS 的「开机自检清单」。复习时**默写引导三步**比背 API 更有用；再默写**指令名规范化规则**和**控制器四不做**。

---

## 目录概览

| 部分 | 内容 | 对应源文件位置 |
|---|---|---|
| 第一部分 | HTML 源文件结构逐段讲解 | 第 311-323 行的实际标签 |
| 第二部分 | 为什么「看起来没有动画」——库阶段 vs 框架阶段 | 注释开头 |
| 第三部分 | 启动引导（自动 / 手工 / 三步拆解） | 注释中段 |
| 第四部分 | 编译器 `$compile` 与 compile/link 分离 | 注释中段 |
| 第五部分 | 指令 directive 与名称规范化 | 注释后段 |
| 第六部分 | 控制器 controller 与 `$scope` | 注释末段 |

---

## 第一部分 HTML 源文件结构逐段讲解

### 1.1 文件全貌

```html
<!--
  （第 1-311 行：整篇教程正文，全部写在 HTML 注释里）
-->

<html>
<head>
	<script src="http://lib.sinaapp.com/js/angular.js/angular-1.2.19/angular.min.js"></script>
</head>
<body>

</body>
</html>
```

| 段落 | 行号 | 作用 |
|---|---|---|
| `<!-- ... -->` 注释块 | 1-311 | **教程正文**。浏览器完全忽略它，它是给人读的教材，不是给浏览器执行的代码 |
| `<html>` | 316 | **注意：这里没有 `ng-app`** —— 这正是示例「动画显示不出来」的原因 |
| `<head>` + `<script>` | 317-319 | 引入 AngularJS **1.2.19**（来自 `lib.sinaapp.com` CDN） |
| `<body>` | 320-322 | **空容器**，等待指令（如 `<ez-duang>`）被放进来进行编译 |

> [!warning] 源文件的关键「坑」
> 这份 `start.html` 的 `<html>` 上**故意没写 `ng-app`**，`<body>` 也是空的。
> 它是一个**待填空的模板**：把注释里的代码贴进 `<body>`、给 `<html>` 加上 `ng-app="ezstuff"`，示例才会动起来。
> 阅读时不要误以为「代码写完了但没效果」是 bug——**是源文件故意留的练习**。

### 1.2 `<head>` 中的脚本引入（第 317-319 行）

```html
<script src="http://lib.sinaapp.com/js/angular.js/angular-1.2.19/angular.min.js"></script>
```

| 要点 | 说明 |
|---|---|
| 版本 | **AngularJS 1.2.19** —— 属于 1.x 时代（Angular 2+ 是完全重写的另一个框架，本文件全部结论**只对 1.x 成立**） |
| 产物 | `angular.min.js` 压缩版；加载后只做一件事：**建立全局 `angular` 对象** |
| 加载时机 | 放在 `<head>` 里同步加载，因此脚本执行时 DOM 尚未建立 —— 所以后续引导代码都要包在 `angular.element(document).ready(...)` 里 |

> [!note] 核心考点：脚本加载 ≠ 应用启动
> `<script>` 执行完，只得到一个**带若干方法的全局 `angular` 对象**。此时**你定义的指令、控制器、服务、模板，全都「静静地躺在那里」，没有被整合在一起**。

---

## 第二部分 库阶段 vs 框架阶段

### 2.1 问题的提出

注释开头设定的场景：

> 我们定义了一个指令 `ez-duang`，它应该会展开成一个动画显示出来。但是，看起来没有什么动画显示出来。AngularJS 似乎没有工作，为什么？

### 2.2 两个阶段对比

| 维度 | 库阶段（library） | 框架阶段（framework） |
|---|---|---|
| 触发条件 | 仅仅 `<script src="angular.min.js">` | 执行了**启动引导** |
| 你能做什么 | `angular.element()` 操作 DOM、`angular.injector()` 创建注入器 | 指令被展开、控制器被执行、`$scope` 与视图双向绑定 |
| 你的组件状态 | 指令 / 控制器 / 服务 / 模板**都还没被整合** | 所有组件被**拼接在一起**，应用真正运转 |
| 类比 | 原文比喻：**有点像操作系统**——AngularJS 也有「启动引导」的概念 | 引导完成，框架接管 |

> [!note] 一句话记忆
> **引导前：你调用 AngularJS；引导后：AngularJS 调用你。**

### 2.3 最小修复方案

```html
<html ng-app="ezstuff">
	....
</html>
```

```javascript
angular.module("ezstuff",[])
	.directive("ezDuang",function(){
		return {
			restrict : "E",
			template : "<img src='http://ww4.sinaimg.cn/bmiddle/757eb2ffjw1eptcr4qobjg209205dthh.gif'>"
		};
	});
```

- `restrict : "E"` —— 只匹配**元素名**（Element），即 `<ez-duang></ez-duang>`。
- `template` —— 指令展开后替换进去的 HTML，这里是一张 GIF 动图。
- **注册名是驼峰 `ezDuang`，HTML 里写 `ez-duang`** —— 匹配原理见 5.2「指令的规范化」。

---

## 第三部分 启动引导 / bootstrap

> [!abstract] 本章主线
> 只要 HTML 模板中有某个标签带 `ng-app` 属性，**当 DOM 树建立成功后，AngularJS 就会自动进入引导过程**。
> 引导的本质只有三行代码：创建注入器 → 创建根作用域 → 编译 DOM 子树。

### 3.1 自动引导：`ng-app`

```html
<html ng-app="ezstuff"> ... </html>
```

- 自动引导时，**`ng-app` 所在的 DOM 节点就是应用的根节点**，也是根作用域对应的节点。
- 一个 HTML 文件中**只能有一个** `ng-app` 会被自动引导（多个的话只引导第一个，见 3.2）。

### 3.2 手工引导：`angular.bootstrap()`

#### 3.2.1 为什么需要手工引导

> [!warning] 硬限制（必考）
> **如果一个 HTML 文件中有多个 `ng-app`，AngularJS 只会自动引导启动它找到的第一个 `ng-app` 应用。**
> 这是需要手工引导的最典型场景。

#### 3.2.2 方法签名与参数

```javascript
angular.bootstrap(element, [modules], [config]);
```

| 参数 | 必填 | 说明 | 示例 |
|---|---|---|---|
| `element` | **必须** | 一个 DOM 元素，作为 Angular 应用的**根**，等同自动引导时 `ng-app` 所在的元素 | `document`、`document.body` |
| `modules` | 通常要传 | 引导时需要**载入的模块数组** | `[]`、`["ezstuff"]` |
| `config` | 可选 | 引导配置项，教程中**先忽略** | — |

> [!note] 为什么必须传 `["ezstuff"]`
> 因为 HTML 里引用了 **`ezstuff` 模块中定义的 `ez-duang` 指令**。
> 不载入该模块 → 编译器不认识 `<ez-duang>` → 元素原样留在页面上，**没有任何动画**。

#### 3.2.3 完整手工引导示例

```html
<html>
<head>
	<script src="http://lib.sinaapp.com/js/angular.js/angular-1.2.19/angular.min.js"></script>
</head>
<body>
	<button id="bootstrap">手动引导</button>
	<p>应该在下面看到一幅动画才对！</p>
	<ez-duang></ez-duang>
</body>
</html>
```

```javascript
angular.element(document).ready(function(){
	var e = document.querySelector("#bootstrap");
	angular.element(e)
	.on("click",function(){
		angular.bootstrap(document,["ezstuff"]); 
	})
})
;
angular.module("ezstuff",[])
.directive("ezDuang",function(){
	return {
		restrict : "E",
		template : "<img src='http://ww4.sinaimg.cn/bmiddle/757eb2ffjw1eptcr4qobjg209205dthh.gif'>"
	};
});
```

执行顺序：**等到 DOM ready → 点按钮 → 才引导 → 动图出现**。这个例子把「引导是可延迟的、由人控制的动作」体现得非常直观。

> [!warning] 源文件排版问题（原文笔误，显式标注）
> 上例中 `})` 之后换行跟着一个**孤零零的 `;`**，即 `})\n;\nangular.module(...)`。
> 这不是笔误导致报错，但语法上那个 `;` 是**多余的分号**（`angular.element(document).ready(...)` 整体是一条语句，分号出现在语句块结束的下一行）。复习时按「排版瑕疵」理解即可，**不要照抄这个多余分号**。

### 3.3 引导第 1 步：创建注入器 `$injector`

> [!note] 为什么第一步是注入器
> [[AngularJS]] **深入骨髓地使用着依赖注入**（[[依赖注入]]）。注入器是**通向 AngularJS 所有功能的入口**。
> 而 AngularJS 的功能是**通过模块的方式组织的**，所以创建注入器时必须告诉它**要载入哪些模块**。

```javascript
//模拟引导启动过程
angular.element(document).ready(function(){
	//第一步：创建注入器并保存到根对象的data中
	var injector = angular.injector(["ng","ezstuff"]);
	angular.element(document).data("$injector",injector);
})
;
angular.module("ezstuff",[])
.directive("ezDuang",function(){
	return {
		restrict : "E",
		template : "<img src='http://ww4.sinaimg.cn/bmiddle/757eb2ffjw1eptcr4qobjg209205dthh.gif'>"
	};
});
```

| 要点 | 说明 |
|---|---|
| **自动引导** | `ng-app="xx"` = 创建 `$injector` + **载入 `ng` 模块** + 载入 `xx` 模块 |
| **手动引导** | `angular.injector(["ng","ezstuff"])` 显式列出 |
| **`ng` 模块** | **内置载入，不需要显式指定**（自动引导场景）。上面模拟代码里显式写了 `"ng"` 只是为了还原内部过程 |
| **存放位置** | `angular.element(document).data("$injector", injector)` —— 注入器被存进**根对象的 `data`** 里 |

> [!warning] 自相矛盾标注（原文，不替它圆过去）
> 正文写「**`ng` 模块是内置载入的，不需要显式指定**」，但紧随其后的「模拟引导启动过程」代码里却写的是 `angular.injector(["ng","ezstuff"])`，**显式带上了 `"ng"`**。
> 二者不冲突（显式写也能工作，只是冗余），但**与「不需要显式指定」的表述不一致**。记住结论即可：**自动引导时你不用写 `ng`，模拟/手工过程里写上也无害。**

### 3.4 引导第 2 步：创建根作用域 `$rootScope`

> [!note] 为什么第二步是 `$rootScope`
> **scope 对象是 AngularJS 实现 **数据绑定** 的重要服务**（原文用词）。注入器一建好，立刻在应用根节点上创建根作用域 `$rootScope`。

```javascript
//模拟引导启动过程
angular.element(document).ready(function(){
	//第一步：创建注入器并保存到根对象的data中
	var injector = angular.injector(["ng","ezstuff"]);
	angular.element(document).data("$injector",injector);
	//第二步：创建根作用域并保存到根对象的data中
	var rootScope = injector.get("$rootScope");
	angular.element(document).data("$rootScope",rootScope);
})
;
angular.module("ezstuff",[])
.directive("ezDuang",function(){
	return {
		restrict : "E",
		template : "<img src='http://ww4.sinaimg.cn/bmiddle/757eb2ffjw1eptcr4qobjg209205dthh.gif'>"
	};
});
```

| 要点 | 说明 |
|---|---|
| 取得方式 | `injector.get("$rootScope")` —— **从注入器里取**，体现依赖注入 |
| 存放位置 | `angular.element(document).data("$rootScope", rootScope)` |
| 反查方法 | `angular.element(approot).data("$rootScope");` |
| **自动引导** | `ng-app` 所在的 DOM 节点 ⟶ 对应根作用域 |
| **手工引导** | `bootstrap()` 的**第一个参数**（那个 element）⟶ 对应根作用域 |

> [!warning] 原文笔误标注
> 第 87 行原文写作 `ng-app="XXX"创建$injector、创建$rootScope对象该对象被存入app根元素的data对象` —— **中间缺标点**，「对象」与「该对象」粘连。
> 正确断句：`ng-app="XXX"` ⟶ 创建 `$injector`、创建 `$rootScope` 对象，**该对象**被存入 app 根元素的 `data` 对象。

### 3.5 引导第 3 步：编译 DOM 子树

> [!note] 最后一步
> 以 **`ng-app` 所在 DOM 节点为根节点**，对这棵 **DOM 子树**进行编译。
> 一句话串三步：`ng-app="XXX"` ⟶ 创建 `$injector` ⟶ 创建 `$rootScope` 对象 ⟶ **编译 app 为根的 DOM 子树**。

```javascript
//模拟引导启动过程
angular.element(document).ready(function(){
	//第一步：创建注入器并保存到根对象的data中
	var injector = angular.injector(["ng","ezstuff"]);
	angular.element(document).data("$injector",injector);
	//第二步：创建根作用域并保存到根对象的data中
	var rootScope = injector.get("$rootScope");
	angular.element(document).data("$rootScope",rootScope);
	//第三步：编译DOM树
	var compile = injector.get("$compile")
	compile(document)(rootScope);
})
;
angular.module("ezstuff",[])
.directive("ezDuang",function(){
	return {
		restrict : "E",
		template : "<img src='http://ww4.sinaimg.cn/bmiddle/757eb2ffjw1eptcr4qobjg209205dthh.gif'>"
	};
});
```

**两个关键细节**：

1. `var compile = injector.get("$compile")` —— 编译器**同样是从注入器里取的服务**。
2. `compile(document)(rootScope);` —— **柯里化调用**：`compile(根DOM)` 返回一个函数，再用 `(rootScope)` 调用它，把**模板和 scope 链接起来**。

> [!question] 自测：三步能否默写？
> 合上文件，写出 `var injector = ...` / `var rootScope = ...` / `var compile = ...` 三行，并说明每一步**存到了哪里**（答：都存进根元素的 `data`，键名分别是 `$injector`、`$rootScope`）。

---

## 第四部分 编译器 / `$compile`

### 4.1 `$compile` 是什么

> [!note] 定义
> **`$compile` 是一个 AngularJS 的内置服务**，负责**遍历 DOM 树来查找匹配指令**，并调用指令的实现代码进行处理。
> 原文评价：编译过程是 **AngularJS 相当有特点的一个存在**。

### 4.2 HTML 编译的 3 个步骤

| 步骤 | 做什么 | 关键细节 |
|---|---|---|
| **① 匹配指令** | `$compile` 遍历 DOM 树，发现元素匹配某个指令，就把该指令**加入这个 DOM 元素的指令列表** | **一个 DOM 元素可能匹配多个指令** |
| **② 执行指令的编译函数** | 当元素的所有指令都找齐后，编译器**根据指令的优先级 / `priority` 排序**，依次执行每个指令的 `compile` 函数 | 每个 `compile` 执行结果**产生一个 link 函数**；这些 link 函数**合并成一个复合 link 函数** |
| **③ 执行生成的链接函数** | `$compile` 执行 link 函数，**将模板和 scope 链接起来** | 结果就是 **DOM 视图和 scope 对象模型之间的动态数据绑定** |

```mermaid
flowchart TD
    A["遍历 DOM 树：匹配指令"] --> B["按 priority 排序<br/>依次执行 compile()"]
    B --> C["多个 link 函数合并为<br/>复合 link 函数"]
    C --> D["执行 link()：模板 ⟷ scope"]
    D --> E["动态数据绑定（视图 ↔ 模型）"]
```

### 4.3 为何将编译和连接两个步骤分开

> [!abstract] 核心结论（必考简答）
> **当数据模型的变化会导致 DOM 结构变化时**，指令就需要分别定义 `compile()` 和 `link()`。
> 典型例子：**`ng-repeat` 需要为数据集合中的每个成员复制 DOM 元素**。

| 阶段 | 执行次数 | 原因 |
|---|---|---|
| **`compile()`** | **仅执行一次** | DOM 的**复制/模板变换**放在这里，一次做完 |
| **`link()`** | **执行多次** | 链接**发生在每个生成的 DOM 元素上**，集合里有 N 项就执行 N 次 |

**性能收益**：把「结构复制」和「逐实例绑定」拆开，**复制只做一次**，避免每条数据都重新解析模板。

> [!note] 实践结论
> **指令很少需要 `compile` 函数**——因为大多数指令考虑的是**作用于特定的 DOM 元素实例**，而不是改变 DOM 结构。所以 **`link` 函数更常用**。

> [!warning] 易错点
> 不要把「编译=只跑一次、链接=跑多次」理解反了。
> 记住 `ng-repeat`：`compile` 造出**一个模板片段**，然后 `link` 给**每个实例**绑各自的数据。

---

## 第五部分 指令 / directive

### 5.1 什么是指令

> [!note] 定义
> 指令是 **DOM 元素（属性、元素、CSS 类等）上的标记符**，用来告诉 AngularJS 的 HTML 编译器（`$compile` 服务）**将特定的行为绑定到 DOM 元素，或者改变 DOM 元素**。
> 实现上：**指令本质上是一个类工厂（factory），返回一个「指令定义对象」**，编译器根据这个对象操作。

```javascript
// $compile 读到 <ezstuff></ezstuff> 时发现匹配，然后调用工厂方法进行指令展开
angular.module("ezstuff",[]).directive("ezDuang",function() { ... });
```

### 5.2 指令可以放在哪里（4 种写法）

指令可以放置在**元素名、属性、CSS 类名称及备注中**。下面是**等效触发 `ng-bind` 指令**的三种写法：

```html
<span ng-bind="exp"></span>
<span class="ng-bind: exp;"></span>
<ng-bind></ng-bind>
```

| 写法 | 位置 | 备注 |
|---|---|---|
| `ng-bind="exp"` | **属性** | 最常用、最标准 |
| `class="ng-bind: exp;"` | **CSS 类** | 老式写法，可读性差 |
| `<ng-bind></ng-bind>` | **元素名** | 需要配合 `restrict: "E"` |

> [!info] 补充（原文未展开，标注为扩展信息）
> 教程只列出上面 3 种，但正文提到还有「**备注**」（即 HTML 注释）形式。
> 另外 `class="ng-bind: exp;"` 这种**冒号 + 分号的 class 写法在 AngularJS 1.3 之后已被移除**，现代 1.x 项目基本不用。若复习时发现它不生效，**先查版本**。

### 5.3 指令的规范化（normalization）

> [!question] 原文提出的问题
> **HTML 中的 `ez-duang`，怎么就匹配到了 JavaScript 中的 `ezDuang`？**

**规范化三步算法**（AngularJS 在匹配检测**之前**对 HTML 元素的标签和属性名做处理）：

1. **去除**名称前缀的 `x-` 和 `data-`
2. 以 **`:`、`-` 或 `_`** 为分隔符，将字符串**切分成单词**；**除第一个单词外**，其余单词**首字母大写**
3. **重新拼接**各单词 → 得到驼峰式字符串

因此下面 5 种写法**都等效地匹配 `ngBind` 指令**：

```html
<span ng-bind="name"></span> <br/>
<span ng:bind="name"></span> <br/>
<span ng_bind="name"></span> <br/>
<span data-ng-bind="name"></span> <br/>
<span x-ng-bind="name"></span> <br/>
```

| HTML 写法 | 规范化过程 | 匹配到的指令名 |
|---|---|---|
| `ng-bind` | 按 `-` 切分 → `ng`/`bind` → 后者首字母大写 | `ngBind` |
| `ng:bind` | 按 `:` 切分 | `ngBind` |
| `ng_bind` | 按 `_` 切分 | `ngBind` |
| `data-ng-bind` | **先去 `data-` 前缀**，再按 `-` 切分 | `ngBind` |
| `x-ng-bind` | **先去 `x-` 前缀**，再按 `-` 切分 | `ngBind` |

> [!warning] 易错点：注册名与 HTML 名的不对称
> **`JS 里注册必须写驼峰**：`.directive("ezDuang", ...)`；**HTML 里推荐写连字符**：`<ez-duang>`。
> 反过来在 JS 里写 `directive("ez-duang")` 是**错的**。
> 另外：**`data-` 前缀的意义是让 HTML 通过 W3C 校验**（自定义属性在纯 HTML 里不合法）。

---

## 第六部分 控制器 / controller

> [!abstract] 本章主线
> 控制器解决的问题只有一个：**没有控制器，我们没有地方定义业务模型**。
> 之后是四个子问题：怎么声明、怎么实现、为什么只执行一次、以及**绝对不要往里塞什么**。

### 6.1 为什么需要控制器

| 已有的手段 | 局限 |
|---|---|
| `ng-init` 指令 | 可以在 scope 上定义**数据**，例如 `<div ng-init="sb={name:'somebody',gender:'male',age:28}">` |
| **`ng-init` 的死穴** | **它的值是一个 AngularJS 表达式，没有办法定义方法（函数）** |

```html
<div ng-init="sb={name:'somebody',gender:'male',age:28}">
```

> [!note] 控制器能做的两件事
> 1. **对 scope 对象进行初始化**
> 2. **向 scope 对象添加方法**

### 6.2 在模板中声明控制器

```html
<div ng-controller="myController">...</div>
```

在一个 HTML 元素上使用 **`ng-controller` 指令**，就引入了一个控制器对象。

### 6.3 控制器的实现

```javascript
//控制器类定义
var myControllerClass = function($scope){
	//模型属性定义
	$scope.text = "...";
	//模型方法定义
	$scope.do = function(){...};
};
//在模块中注册控制器
angular.module('someModule',[]).controller("myController",myControllerClass);
```

- 控制器**实际上就是一个 JavaScript 的类 / 构造函数**。
- `$scope` 是**通过参数注入进来的**（依赖注入），不需要自己 new。
- 注册方式是 `angular.module(...).controller(名字, 类)`，与 `.directive(名字, 工厂)` 对称。

### 6.4 控制器的一次性

> [!warning] 反直觉考点
> **控制器构造函数仅在 AngularJS 对 HTML 文档进行编译时被执行一次。**
> 一旦控制器创建完毕，就意味着 **scope 对象上的业务模型构造完毕**，**此后就不再需要控制器了 —— scope 对象接管了一切**。

这也是为什么原文把控制器称作「**对 scope 对象的增强**」：`controller` 是一次性的**增强器**，不是长期运行的对象。

### 6.5 控制器对 scope 的影响（原型继承链）

```html
<html ng-app="xxx">        <!-- $rootScope: {} -->
<body ng-init="sb={name:'somebody'}">   <!-- $rootScope: { sb: {name:'somebody'} } -->
<div ng-controller="mycontroller">      <!-- scope: {prototype: $rootScope, text:'demo text', do:"function(){}"} -->
```

| 节点 | scope 情况 |
|---|---|
| `<html ng-app="xxx">` | `ng-app` 引发 **`$rootScope` 对象的创建**。开始时，它是一个**空对象** `{}` |
| `<body ng-init="sb={name:'somebody'}">` | body 对应的 scope **还是 `$rootScope`**。`ng-init` 把 `sb` 对象**挂在了 `$rootScope` 上** |
| `<div ng-controller="mycontroller">` | **`ng-controller` 总是创建一个新的 scope 对象**，这个对象的**原型是 `$rootScope`** |

```javascript
var myControllerClass = function($scope){
	//模型属性定义
	$scope.text = "...";
	//模型方法定义
	$scope.do = function(){$scope.sb.name="bettername"};
};
```

> [!note] 原型链的实际效果
> 因为**原型继承**的关系，在 `do` 函数中对 `sb` 的引用**指向 `$rootScope.sb`** ——
> 即：子 scope 上**读不到 `sb`**，就会沿原型链**找到 `$rootScope` 上的 `sb`** 并修改它。

> [!warning] 易错点：原型继承的经典陷阱
> 原型继承只在**读**的时候向上查找。
> 如果写 `$scope.sb = {...}`（整体赋值），只会在**子 scope 上新建** `sb`，`$rootScope.sb` **不受影响**；
> 而 `$scope.sb.name = "bettername"`（改属性）才是**修改父级对象**。
> 这个差异是 AngularJS scope 最经典的坑（外层用 `ng-model` 绑基本类型会「绑不住」，解决方法是**始终用「点号」**——也就是本例 `vm.sb` 这种写法）。

### 6.6 初始化 `$scope` 对象

通常在应用启动时，需要初始化 scope 上的数据模型。**使用控制器比 `ng-init` 更规范**。

```html
<html ng-app="ezstuff">
	<head>
		<script src="http://lib.sinaapp.com/js/angular.js/angular-1.2.19/angular.min.js"></script>
	</head>
	<body>
		<div ng-controller="ezController">
			<div>name : {{vm.sb.name}}</div>
			<div>gender : {{vm.sb.gender}}</div>
			<div>age : {{vm.sb.age}}</div>
			<div>career : {{vm.sb.career}}</div>
			<div><img ng-src="{{vm.sb.photo}}"></div>
		</div>
	</body>
</html>
```

```javascript
var ezControllerClass = function($scope){
	//view model
	$scope.vm = {
		sb : {
			name : "Jason Stantham",
			gender : "male",
			age : 48,
			career : "actor",
			photo : "xxx"
		}
	};
};
angular.module("ezstuff",[]).controller("ezController",ezControllerClass);
```

| 要点 | 说明 |
|---|---|
| **`vm` 命名** | 注释写 `//view model`，把整个业务模型**挂在一个 `vm` 对象下**，而不是散着挂 `name`/`age` —— 这就是规避 6.5 原型链陷阱的标准做法 |
| **`{{ }}` 插值** | `{{vm.sb.name}}` 是 AngularJS 表达式插值，把模型值渲染进 DOM |
| **`ng-src`** | 用 `ng-src="{{vm.sb.photo}}"` 而**不是** `src="{{...}}"` —— 否则浏览器会先去请求字面量 `{{...}}` 这个 URL，报一次 404 |

> [!note] 职责边界（原文强调）
> **控制器仅仅负责在编译时在 scope 对象上建立视图对象 `vm`**；**视图对象和模板的绑定则是由 scope 负责管理的**。
> 即：**控制器建模型，scope 管绑定，两者分工明确。**

### 6.7 向 scope 对象添加方法

业务模型是动态的，**在数据之外，需要给业务模型添加动作**。示例增加一个 `shuffle` 方法：从小型名人库中**随机选一个名人**来更新模型的 `sb` 属性。

```html
<html ng-app="ezstuff">
<head>
	<script src="http://lib.sinaapp.com/js/angular.js/angular-1.2.19/angular.min.js"></script>
</head>
<body>
	<div ng-controller="ezController">
		<button ng-click="vm.shuffle();">shuffle</button>
		<div>name : {{vm.sb.name}}</div>
		<div>gender : {{vm.sb.gender}}</div>
		<div>age : {{vm.sb.age}}</div>
		<div>career : {{vm.sb.career}}</div>
		<div><img ng-src="{{vm.sb.photo}}"></div>
	</div>
</body>
</html>
```

```javascript
var ezControllerClass = function($scope){
//view model
	$scope.vm = {
		sb : {
			name : "Jason Stantham",
			gender : "male",
			age : 48,
			career : "actor",
			photo : "http://b.hiphotos.baidu.com/baike/w%3D268/sign=a03742145bee3d6d22c680cd7b176d41/359b033b5bb5c9eae4c45250d739b6003af3b34a.jpg"
		},
		shuffle : function(){
				var repo = [
					{name:"Jason Stantham",gender:"male",age:48,career:"actor",photo:"xx"},
					{name:"Jessica Alba",gender:"female",age:32,career:"actress",photo:"xxx"},
					{name:"Nicolas Cage",gender:"male",age:53,career:"actor",photo:"xx"},
					{name:"崔永元",gender:"male",age:48,career:"independent journalist",photo:"xx"},
					{name:"Sheetal Sheth",gender:"female",age:36,career:"actress",photo:"xx"},
					{name:"Barack Obama",gender:"male",age:58,career:"president",photo:"xx"},
					{name:"Владимир Владимирович Путин",gender:"male",age:63,career:"president",photo:"xxx"}
				];
				var idx = Math.floor(Math.random()*repo.length);
				$scope.vm.sb = repo[idx];
		}
	};
};
angular.module("ezstuff",[]).controller("ezController",ezControllerClass);
```

**关键机制拆解**：

| 行 | 作用 |
|---|---|
| `<button ng-click="vm.shuffle();">shuffle</button>` | `ng-click` 把**模型的 `shuffle` 方法**绑定到**鼠标点击事件**上 |
| `var idx = Math.floor(Math.random()*repo.length);` | 随机下标：`Math.random()` 返回 `[0,1)`，乘 `length`（这里是 **7**）后向下取整 → `0..6` |
| `$scope.vm.sb = repo[idx];` | **整体替换 `vm.sb`** —— 因为改的是 `vm` 的属性，不是裸变量名，**不会掉进原型链陷阱** |

> [!note] 为什么点击后视图会自动更新
> 事件回调改了 `$scope.vm.sb` → AngularJS 的 **脏检查（**双向绑定** 的底层机制）** 发现模型变了 → 重新渲染 `{{vm.sb.name}}` 等插值。
> **你完全没有写任何 DOM 操作代码** —— 这就是 `ng-click` + `{{ }}` 组合的价值。

### 6.8 别把任何代码都塞到控制器里！

> [!warning] 控制器的四不做（必背）
> 控制器的设计出发点是**封装单个视图的业务逻辑**，因此**不要**进行以下操作：

| 禁止做的事 | 应该交给谁 |
|---|---|
| **DOM 操作** | 应当将 DOM 操作使用**指令 / directive** 进行封装 |
| **变换输出形式** | 应当使用**过滤器 / filter** 对输出显示进行转化 |
| **跨控制器共享代码** | 对于需要复用的基础代码，应当使用**服务 / service** 进行封装 |
| （隐含）**数据持久化 / 与后端通信** | 同样归 service（`$http` 等），控制器只调用 |

> [!question] 自测
> 「我要把日期格式化成 `2026-09-25`」—— 该写在哪？答：**filter**。
> 「我要封装一个可拖拽的日历控件」—— 该写在哪？答：**directive**。
> 「两个控制器都要读同一份用户配置」—— 该写在哪？答：**service**。

---

## 复习检查清单

> [!question] 自测（合上文件能答出来才算过关）
> 1. `<script src="angular.min.js">` 执行完，AngularJS 处于什么阶段？此时**哪些东西还没被整合**？
> 2. 引导的三步**按顺序**是什么？每一步的产物**存到了哪里、键名是什么**？
> 3. `$rootScope` 是怎么拿到的？（答：`injector.get("$rootScope")`）这体现了什么机制？
> 4. 一个 HTML 里有多个 `ng-app`，会怎样？怎么解决？
> 5. `angular.bootstrap(element, [modules], [config])` 三个参数分别是什么？哪个必填？
> 6. `compile(document)(rootScope)` 这种**柯里化写法**怎么理解？
> 7. `$compile` 的三个步骤是什么？第 2 步按什么排序？
> 8. **为什么要把 `compile()` 和 `link()` 分开？**用 `ng-repeat` 说明执行次数差异。
> 9. 大多数自定义指令应该写 `compile` 还是 `link`？为什么？
> 10. `ez-duang` 为什么能匹配到 `ezDuang`？写出**规范化三步**。
> 11. 写出 5 种等效匹配 `ngBind` 的 HTML 写法，并说明 `data-` / `x-` 前缀的作用。
> 12. `ng-init` 的死穴是什么？控制器补上了哪两件事？
> 13. 控制器构造函数**执行几次**？执行完谁接管一切？
> 14. `ng-controller` 会不会创建新 scope？它的原型是谁？
> 15. `$scope.sb.name = x` 与 `$scope.sb = {...}` 在原型链上的行为**差在哪**？
> 16. 为什么示例用 `vm.sb` 而不是直接用 `sb`？（提示：点号规则）
> 17. `<img>` 为什么必须用 `ng-src` 而不是 `src="{{...}}"`？
> 18. 控制器**四不做**分别是什么？各自的替代方案是什么？
> 19. `shuffle()` 里 `Math.floor(Math.random()*repo.length)` 生成的下标范围是多少？
> 20. 源文件 `start.html` 的 `<html>` 上**缺了什么**才导致动画不显示？

## 相关笔记

- [[AngularJS]]
- [[依赖注入]]
- **双向绑定**
- **指令**
- **数据绑定**
- [[JavaScript]]
- [[React]]
- **虚拟DOM**
- **组件生命周期**
- [[MVC]]

## 未纳入源文件

- 本语料为一个 HTML 源文件的**完整抽取**，无分页/分章结构，未出现内容缺失或乱码。
- 原文为教学注释体裁，**无正式章节编号**；本笔记的层级编号（第 X 部分 / X.Y）为**按内容主题补建的复习结构**，非原文编号。
- 教程中提到的 **过滤器 / filter** 与 **服务 / service** 只在 6.8 中以「应该交给谁」的形式出现，**源文件未展开讲解**，本笔记同样未展开，避免伪造。
