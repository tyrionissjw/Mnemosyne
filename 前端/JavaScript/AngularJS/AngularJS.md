---
title: "AngularJS"
source: "第1章 Angular之禅.txt; 第2章 构建与测试.txt; 第3章 与后端服务器通信.txt; 第4章 显示与格式化数据.txt; 第5章 创建高级表单.txt; 第6章 导航.txt; 第7章 安全.txt; 第8章 创建自定义指令.txt; 第9章 创建高级指令.txt; 第11章 开发健壮的AngularJS应用.txt; 第12章 打包和部署AngularJS Web.txt"
author: ""
tags:
  - JavaScript
  - AngularJS
  - 前端/框架
  - 前端/工程化
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 130579
---

# AngularJS

> [!abstract] 全书主线
> 一本书解决一个核心矛盾：**用 HTML 这种"静态标记语言"去写富客户端（CRUD + Ajax）应用**。
> AngularJS 的答案是给 HTML 加一套词汇（**指令** directive），让浏览器学会解释自定义标签/属性，再用 **双向绑定**（**脏检查** $digest）把 **$scope** 模型和 DOM 自动同步。
> 全书推进路径：**第 1 章 心智模型（MVC/MVW + [[依赖注入]] + 模块）** → **第 2-3 章 工程化与后端通信（构建、测试、**$http**/$resource）** → **第 4-6 章 表现层（过滤器、**表单校验**、**路由**）** → **第 7 章 安全** → **第 8-9 章 **指令** 进阶（compile/link）** → **第 11-12 章 健壮性与部署**。
>
> 贯穿全书的三个"隐形主角"：**$scope**（作用域树 + 原型继承）、**[[依赖注入]]**（`$provide` 注册 / `$injector` 装配）、**指令**（DOM 与模型的唯一合法接触面）。

> [!tip] 复习建议
> 这是一本 **1.x 时代**的书（示例里 CDN 地址写的是 `angular.js 1.0.7` / `1.0.2`）。复习时把它当作**"前端框架设计思想的考古学"**——重点是 `$digest` 脏检查、`$scope` 原型继承陷阱、DI 的 provider/factory/service 区别，这些概念在 Vue/React 里换了个名字继续存在。
> 具体 API 已过时，但**设计取舍的推理过程**值得逐条复述。

---

## 目录概览

| 章节 | 主题 | 一句话考点 |
|---|---|---|
| [第 1 章](#第-1-章-angular-之禅) | Angular 之禅 | `ng-app`/`ng-model`/`ng-controller`；**$scope** 原型继承陷阱；provider/factory/service/value/constant 五件套 |
| [第 2 章](#第-2-章-构建与测试) | 构建与测试 | 语料极短（约 3.1k 字符），仅剩骨架要点 |
| [第 3 章](#第-3-章-与后端服务器通信) | 与后端服务器通信 | `$http` 与 `$resource` 的分工；`$q` Promise；拦截器 |
| [第 4 章](#第-4-章-显示与格式化数据) | 显示与格式化数据 | 内置过滤器 + 自定义过滤器；`ng-repeat` 与 `track by` |
| [第 5 章](#第-5-章-创建高级表单) | 创建高级表单 | `ngModel` 的 `$dirty/$valid/$error` 状态机；`ngModelController` 与自定义校验 |
| [第 6 章](#第-6-章-导航) | 导航 | `$route` vs `ui-router`；`$routeProvider` 与 `resolve` |
| [第 7 章](#第-7-章-安全) | 安全 | `$sce` 与 XSS；模板注入；CSRF/XSRF 双 cookie 方案 |
| [第 8 章](#第-8-章-创建自定义指令) | 创建自定义指令 | directive 定义对象配置项；`restrict`、`scope: {}` 隔离作用域 |
| [第 9 章](#第-9-章-创建高级指令) | 创建高级指令 | 语料极短（约 3.0k 字符），compile/link 仅存片段 |
| [第 11 章](#第-11-章-开发健壮的angularjs-应用) | 开发健壮的 AngularJS 应用 | `$digest` 性能、内存泄漏、`$apply` 的误用 |
| [第 12 章](#第-12-章-打包和部署angularjs-web) | 打包和部署 | Grunt/Gulp 打包、模板预缓存 `$templateCache` |
| — | **未纳入源文件** | 第 10 章缺失，见文末 |

> [!warning] 语料状态说明（先读这条）
> 本次语料是**纯 txt 抽取件**，无页码标记、无图、无完整代码缩进；部分章节（第 2、9、12 章）内容明显短于同书其他章节，判断为**抽取不全**。
> 所有"原文缺失/乱码"处已在正文用 `> [!warning]` 显式标注，**未做任何补写**。

---

### 第 1 章 Angular 之禅

> [!tip] 本章定位
> 全书的"世界观"章。读完必须能回答四件事：**AngularJS 凭什么敢用 HTML 当模板语言？** `$scope` 是什么、从哪来、怎么继承？**为什么控制器里绝对不能碰 DOM？** **DI 容器的五种注册方式到底差在哪？**
> 这一章的概念（作用域原型继承、provider vs factory、声明式 vs 命令式）后面 11 章全部反复调用，属于**必须默写级别**。

#### 1.1 熟悉框架

| 要点 | 具体内容 |
|---|---|
| 定位 | 采用 JavaScript 编写的**客户端 MVC 框架** |
| 适用场景 | **大量 CRUD 操作**、**Ajax 风格的富客户端应用** |
| 模板系统三个独特性 | ① **使用 HTML 作为模板语言**（不是另造一门模板语法） |
| | ② **无需显式刷新 DOM**——由用户动作、浏览器事件、**模型变化**共同决定何时刷新模板 |
| | ③ **可扩展的子系统**，教会浏览器如何解释**自定义 HTML 标签与属性** |

> [!note] 核心考点：AngularJS 与"传统模板系统"的根本分歧
> 传统模板（JSP/Thymeleaf/Handlebars）是**单向、一次性**的：模型 + 模板 → 渲染出一段标记字符串；模型之后变了，必须**重新计算整个模板**。
> AngularJS 把渲染结果留在 DOM 里，用绑定关系持续维护，**模型的改变立刻传递到模板，视图的改变也立刻回写模型**。这就是 **双向绑定**。

#### 1.2 速成

**最小 Hello World（原文代码，原样保留）**：

```html
<html>
	<head>
		<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.0.7/angular.js"></script>
	</head>
	<body ng-app ng-init="name = 'World'">
		<h1> Hellow, {{name}}! </h1>
	</body>
</html>
```

| 要素 | 说明 |
|---|---|
| **引导（bootstrap）** | 只引入 `angular.js` **不会自动运行**，必须引导它；最简方式就是 `ng-app` 这个自定义 HTML 属性 |
| `ng-init` | 在**模板渲染之前**初始化模型（model）`name` |
| `{{name}}` | **双花括号**是输出模型值表达式的**分隔符** |
| `ng-app` | 标记 AngularJS 接管的 DOM 根节点 |

> [!warning] 原文笔误（照实标注，不要照抄）
> ① 原文 `<h1> Hellow, {{name}}! </h1>` 中 **`Hellow` 拼写有误**，应为 `Hello`（后文 1.2 第二段代码已写作 `Hello`，属原文内部不一致）。
> ② 原文把 model 写成 **`modle`**（"ng-init 初始化模型(modle)name"），为排版笔误。
> ③ 示例 CDN 版本号 `1.0.7` 与 1.3 节的 `1.0.2` **不一致**，是书中不同小节先后写成所致。

**加入输入栏 → 见证 双向绑定**：

```html
<body ng-app ng-init="name = 'World'">
	Say hello to: <input type="text" ng-model="name">
	<h1> Hello, {{name}}! </h1>
</body>
```

- 在 `input` 中输入，`<h1>` 里的文字**实时跟着变**。
- 对比传统模板系统：**它是单线过程**（模型 ⊕ 模板 → 结果标记），任何模型改变都要**重算模板**；AngularJS 则是**任何用户引发的视图（view）改变都映射回模型，任何模型改变立刻传遍整个模板**。

> [!note] 术语定义（原文原话）
> 在 AngularJS 中，**所有能被框架理解和解释的特殊 HTML 标签和属性，统称为「指令」（directive）**。
> `ng-app` / `ng-init` / `ng-model` / `ng-controller` / `ng-repeat` 全都是指令，不是"属性"。见 **指令**。

#### 1.3 AngularJS 中的 MVC 模式

| 要点 | 内容 |
|---|---|
| 现状 | 大部分 Web 应用都使用 MVC 的某种形态，且有大量变种（**MVP**、**MVVM**） |
| AngularJS 的自称 | 宣布自己基于 **MVW（Model-View-Whatever）** 模式——即"模型-视图-**随便什么**"，不硬性规定中间那层叫什么 |
| Hello World 的问题 | **没有分层**：数据初始化、逻辑、视图混在同一个文件里 |
| 正解 | 实际应用需要**把职责分派给每个抽象层**，AngularJS 提供了**架构级别的结构体**来做这件事 |

**分层改写版（原文代码，原样保留）**：

```html
<html>
<head>
    <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.0.2/angular.js"></script>
    <script type="text/javascript">
        var HelloCtrl = function ($scope) {
            $scope.name = 'World';

            $scope.getName = function() {
                return $scope.name;
            };
        }
    </script>
</head>
<body ng-app>
<div ng-controller="HelloCtrl">
    Say hello to: <input type="text" ng-model="name"><br>
    <h1>Hello, {{name}}!</h1>
</div>
</body>
</html>
```

- 改动核心：**移除 `ng-init`**，改用 `ng-controller` 指向 JS 函数 `HelloCtrl`，该函数**接收参数 `$scope`**。

##### 1.3.1 作用域（`$scope`）

| 要点 | 说明 |
|---|---|
| 定义 | `[[$scope]]` 对象是**模板的域模型（domain model）**，也称**作用域实例（instance）** |
| 传数据 | 给它**属性赋值**，即可把数据传给模板渲染 |
| 加行为 | 可以加入与模板相关的**数据和功能**，例如给作用域实例**定义方法**，封装 UI 交互逻辑供模板使用 |
| 精确控制 | `$scope` 可以**精确控制领域模型中哪些数据和操作在视图上有效**——等于视图的"白名单" |

```javascript
$scope.getName = function() {
    return $scope.name;
};
```

```html
<h1>Hello, {{getName()}}! </h1>
```

> [!warning] 原文笔误
> 原文写"ng-controller 对应的 Javascript 函数 **HelloCrtl**"（应为 `HelloCtrl`，`Ctrl` 打成 `Crtl`）。

##### 1.3.2 控制器（controller）

| 要点 | 说明 |
|---|---|
| 主要职责 | **初始化作用域实例** |
| 初始化逻辑拆两块 | a. **提供模型的初始值**；b. **增加 UI 相关的行为（函数）以扩展 `$scope` 对象** |
| 本质 | **就是普通 JavaScript 函数**——**不需要扩展任何 AngularJS 特定的类，也不需要调用任何特定的 AngularJS API** |
| 与 `ng-init` 的关系 | 设定模型初始值时二者**做的是同样的工作**；差别在于控制器**让你在 JavaScript 代码中表达初始化逻辑，而不是污染 HTML 模板** |

##### 1.3.3 模型（model）

- AngularJS 的模型**就是普通的 JavaScript 对象**。
- 与控制器类似：**不需要扩展任何 AngularJS 底层类，也不需要构造模型对象**。
- 可以复用现存的任何 JavaScript 类或对象；模型属性**不限于原始值**，**任何有效的 JavaScript 对象或数组都可以**。
- 唯一要求：**把模型简单地指派给 `$scope`**，AngularJS 就能确认它的存在。

> [!note] 记忆锚点（1.3 全节）
> AngularJS 的"**零侵入**"设计：控制器是普通函数、模型是普通对象、服务是普通构造函数。
> 这一点直接决定了后续的**可测试性**——单测里可以 `new` 一个控制器，塞一个假 `$scope` 进去，完全不需要启动浏览器（见第 2 章）。

#### 1.4 深入作用域

- 每个 `$scope` 都是 **`Scope` 类的实例**。
- `Scope` 类的方法用于：控制**作用域生命周期**、提供**事件传播（event-propagation）**功能、**支持模板渲染**。

##### 1.4.1 作用域层级

```javascript
var HelloCtrl = function ($scope) {
	$scope.name = 'World';
}
```

**`$scope` 从哪来？**

1. `ng-controller` 指令会调用 scope 对象的 **`$new()` 方法**创建新的作用域 `$scope`。
2. **至少要有一个作用域实例才能创建新作用域**——AngularJS 拥有 **`$rootScope`**，它是**所有其他作用域的父作用域**，**在新应用启动时自动创建**。
3. `ng-controller` 是**作用域创建（scope-creating）指令**：DOM 中每遇到它，就创建一个新 `Scope` 实例。
4. 新作用域实例拥有 **`$parent` 属性**指向父作用域；众多作用域形成**以 `$rootScope` 为根的树结构**——因为**DOM 树驱动了作用域的创建，作用域模仿 DOM 树结构很正常**。

**其他会创建子作用域的指令：`ng-repeat`**

```javascript
var WorldCtrl = function ($scope) {
	$scope.population = 7000;
	$scope.countries = [
		{name:'France', population:63.1},
		{name:'United Kingdom', population:61.8}
	];
};
```

```html
<body ng-app>

<div  ng-controller="WorldCtrl" class="container">
    <hr>
    <ul>
        <li ng-repeat="country in countries">
            {{country.name}} has population of {{country.population}} millions
        </li>
    </ul>
    <hr>
    World's population: {{population}} millions
</div>
</body>
```

- `ng-repeat` 为集合中**每个国家创建新的 DOM 元素**，同时为每项**创建新变量 `country`** 并暴露给 `$scope` 供渲染。
- **为了不覆盖之前的 `country` 变量**，AngularJS 给集合中**每个元素创建新的作用域**——相当于**每一项都有自己的命名空间**（每个 `<li>` 有自己的作用域、自己的 `country`）。

> [!warning] 原文笔误
> 原文把变量写成 **`county`**（"对应每项创建新变量 county"），应为 `country`。

##### 1.4.2 作用域层级和继承

**规则**：**作用域中定义的属性对所有子作用域可见，只要子作用域没有定义同名属性。**

在父作用域加函数：

```javascript
var WorldCtrl = function ($scope) {
	$scope.population = 7000;
	$scope.countries = [
		{name:'France', population:63.1},
		{name:'United Kingdom', population:61.8}
	];

	$scope.worldsPercentage = function (countryPopulation) {
		return (countryPopulation / $scope.population)*100;
	};
};
```

在 `ng-repeat` 创建的**子作用域**里直接调用父作用域的函数：

```html
<li ng-repeat="country in countries">
    {{country.name}} has population of {{country.population}} millions,
    {{worldsPercentage(country.population)}} % of the World's population
</li>
```

##### 1.4.3 在作用域层级中继承的风险（**本章第一大坑**）

**读操作直观，写操作复杂。** 看这个反例：

```html
<body ng-app ng-init="name='World'">
<h1>Hello, {{name}}</h1>
<div ng-controller="HelloCtrl">
    Say hello to: <input type="text" ng-model="name">
    <h2>Hello, {{name}}!</h2>
</div>
</body>
```

| 现象 | 解释 |
|---|---|
| `name` 定义在**最顶层作用域**（`$rootScope`，由 `ng-init` 设定） | 它**在整个应用中可见**，变量沿作用域层级**向下继承**，所以 `<h1>` 读得到 |
| 在 `<input ng-model="name">` 里输入 | **`HelloCtrl` 生成的作用域中创建了"新的" `name` 变量**，而**不是修改** `$rootScope` 上的 `name` |
| 结果 | 父子两个 `name` **互不影响**，`<h1>` 不会跟着 `<input>` 变——**绑定"断"了** |

**两种解决方案对比**：

| 方案 | 写法 | 评价 |
|---|---|---|
| ① 显式引用 `$parent` | `<input type="text" ng-model="$parent.name">` | **不可靠，应当避免** |
| ② 绑定到**对象的属性** | `ng-init="thing = {name: 'World'}"` + `ng-model="thing.name"` | **推荐** |

方案 ① 为什么不可靠（原文论证）：问题出在 **`ng-model` 所用的表达式对 DOM 结构做了武断的假设**。如果在 `<input>` 标签的某处**插入了另外的作用域创建指令**，`$parent` 就会**指向不同的作用域**。`$parent` 在 **AngularJS 表达式**和**模板创建的 DOM 结构**之间建立了**强关联**，**对 HTML 结构的轻微改变会毁掉整个应用**。

方案 ② 的正确写法（原文示意）：

```html
<body ng-app ng-init="thing = {name='World'}">
<h1>Hello, {{thing.name}}</h1>
<div ng-controller="HelloCtrl">
    Say hello to: <input type="text" ng-model="thing.name">
    <h2>Hello, {{thing.name}}!</h2>
</div>
</body>
```

> [!warning] 原文笔误 + 本章最该记住的一条
> ① 原文 `ng-init="thing ={name='World'}"` **不是合法 JS 对象字面量**，正确应为 `thing = {name: 'World'}`（对象字面量用冒号 `:` 赋值，不是 `=`）。这是原文明显的语法笔误。
> ② **结论（务必背下）**：**永远不要直接把变量绑定给作用域对象，而要绑定为某个对象的属性**——即社区常说的 "**always have a dot in your ng-model**"。
> 原因：JS **原型链**上，写 `child.name = x` 会在子对象上**新建属性并遮蔽（shadow）**父级同名属性；而写 `child.thing.name = x` 时，`thing` 会沿原型链**读到父级同一个对象**，写操作落在**同一个对象**上，父子自然同步。

##### 1.4.4 作用域层级与事件系统

- 作用域层级可以看成**传送事件的列车**：允许**跨作用域层级**传播**带有信息的命名事件**。
- 事件可从**任何作用域**开始分发，然后**向上分发（`$emit`）**或**向下广播（`$broadcast`）**。

```javascript
$scope.$on('$locationChangeSuccess', function(event, newURl, oldUrl) {
	...
});
```

| 机制 | 说明 |
|---|---|
| 注册处理器 | 每个作用域实例都有 **`$on`**，用于注册作用域事件的处理器 |
| 例子 | `[[$locationChangeSuccess]]` 事件由 **`$rootScope` 广播**，地址变化时你会收到通知 |
| `event.preventDefault()` | 阻止默认行为 |
| `event.stopPropagation()` | **阻止事件通过作用域层级冒泡**——**仅在事件向上分发时有效** |
| 与 DOM 事件的关系 | AngularJS 事件系统与 DOM 事件系统**类似，但完全独立** |

> [!warning] 使用原则（原文明确要求）
> **作用域事件应当谨慎使用**——**通常依赖 **双向绑定** 就够了**。
> 滥用 `$broadcast`/`$emit` 会让数据流变得像 DOM 事件一样难以追踪，等于放弃了 AngularJS 最大的优势。

##### 1.4.5 作用域生命周期

| 要点 | 说明 |
|---|---|
| 命名空间 | 作用域提供**独立的命名空间**，**避免变量名冲突** |
| 省内存 | 组织良好的作用域能节约内存——**作用域不再需要后会被销毁**，其中暴露的**模型和函数都会被垃圾回收** |
| 自动 | 作用域通常**依赖作用域创建指令**而创建和消耗 |
| 手动 | 也可以调用 `Scope` 类上的 **`$new()`** 和 **`$destroy()`** 方法，手动创建和销毁 |

> [!question] 自测
> `$rootScope` 是什么时候被创建的？——**新应用启动时自动创建**。它上面适合放什么？——**只应该放被很多模板访问的属性，且尽量少**（见 1.7.3）。

#### 1.5 视图

##### 1.5.1 AngularJS 与 HTML/DOM 的关系

**执行顺序（重要）**：

1. AngularJS **依靠浏览器解析模板文本**；
2. 浏览器把文本转成 **DOM 树**之后，**AngularJS 才参与进来**；
3. AngularJS **遍历（traverse）已解析好的 DOM 结构**；
4. **遇到指令时执行相关逻辑**，把指令转换成页面的动态部分。

**由此推出的硬约束**：

| 结论 | 说明 |
|---|---|
| 必须是**有效 HTML** | 因为 AngularJS 靠浏览器解析，**尤其要小心闭合好任何 HTML 标签**——**AngularJS 只有在有效的 DOM 树下才能好好工作** |
| 本质 | AngularJS **扩展了 HTML 的词汇库**，类似**创建一门基于 HTML 的领域特定语言（DSL）**，并指导浏览器如何理解它 |

##### 1.5.2 声明式模板视图 vs 命令式控制器逻辑

| | 声明式（declarative） | 命令式（imperative） |
|---|---|---|
| 用在哪 | **模板** | **JavaScript 代码（业务逻辑）** |
| 关注点 | **描述所需要的效果，而非其实现** | 底层步骤、会涉及**底层 DOM 操作** |
| 是否需要改 DOM | **不需要修改 DOM 元素**，只专注于**模型的改变** | 需要 |

> [!warning] 铁律（原文加粗级别的要求）
> **永远不要在控制器中操作 DOM 元素**——这违背了 AngularJS 用声明式构建 UI 之道。
> 需要碰 DOM 的唯一合法场所是**指令**（第 8、9 章）。

> [!note] 为什么还要学底层机制
> 声明式编程需要**有正确解释高级命令的机制**，AngularJS 接管了"如何操作 DOM 树"的底层。
> 类比 **SQL**：一般无需关心底层怎么用，**但当遇到性能问题时，了解内部机制就很重要**——这正是第 11 章讲 `$digest` 性能时的前置知识。

#### 1.6 模块与依赖注入

**动机**：前面的例子都用**全局函数**定义控制器，但**全局状态是危险的**（代码难以维护、难以测试）。AngularJS **不建议使用全局状态**，它提供了 API 来**定义模块**以及**在模块中注册对象**。

##### 1.6.1 模块

| | 全局定义（旧） | 模块化（新） |
|---|---|---|
| 代码 | `var HelloCtrl = function ($scope) { $scope.name = 'World'; }` | `angular.module('hello', []).controller('HelloCtrl', function($scope) { $scope.name = 'World'; });` |

```javascript
angular.module('hello', []).controller('HelloCtrl', function($scope) {
	$scope.name = 'World';
});
```

| 要点 | 说明 |
|---|---|
| 全局命名空间 | AngularJS 为自己定义了全局命名空间 **`angular`**（原文写作 `anguler`，笔误），提供不少函数，**`module` 便是其一** |
| `module` 的角色 | 为 AngularJS 管理的对象**扮演容器角色** |
| 第 1 个参数 | **模块的名字** |
| 第 2 个参数 | **此模块依赖哪些其他模块**（数组） |
| 返回值 | 调用 `angular.module` 会**返回新创建模块的实例**，之后即可链式定义控制器 |
| `controller(name, ctor)` | a. 控制器的**名字（字符串）**；b. 控制器的**构造函数** |
| 使用 | 模板里写 `<body ng-app="hello">` |

##### 1.6.2 协作对象

- 除了在模块中**注册对象**，还可以**声明这些对象之间的相互依赖关系**。

##### 1.6.3 依赖注入

上面例子中 **`$scope` 被注入到控制器里**。AngularJS 拥有**内建的 [[依赖注入]]（DI）引擎**，职责三条：

1. **理解对象以及其协作对象的需求**；
2. **找到所需的协作对象**；
3. **连接协作对象，以形成功能完备的应用**。

> [!note] 收益
> **声明依赖关系后，无需担心协作对象的生命周期**（谁创建、什么时候创建、创建几次）。

##### 1.6.4 注册服务

**前提**：AngularJS **只连接它认识的对象**。所以接入 DI 的第一步是**把对象注册在模块（module）上**。
**关键区别**：**不直接注册对象实例**，而是**把对象创建的"方案（recipe）"抛给依赖注入系统**，由 AngularJS 解释这些方案来初始化对象并连接它们。

| 角色 | 职责 |
|---|---|
| **`$provide` 服务** | 注册**不同对象的创建方案** |
| **`$injector` 服务** | **解释**这些方案，生成**已解决全部依赖关系的完备对象实例** |
| **服务（service）** | `$injector` 创建出来的对象，就叫服务 |
| **单例性** | **在整个应用生命周期中，每种方案 AngularJS 仅解释一次** → **每个对象仅有一个实例** |
| 谁持有 | **AngularJS 模块保存对象的实例，而我们控制这些对象的创建** |

###### 1.6.4.1 值（value）

**最容易的方式：注册一个已经初始化好的对象。**

```javascript
// 第一个 js 文件
var NotificationsArchive = function() {
  this.archivedNotifications = [];
};
NotificationsArchive.prototype.archive = function(notification) {
  this.archivedNotifications.push(notification);
};
NotificationsArchive.prototype.getArchived = function() {
  return this.archivedNotifications;
};
```

```javascript
// 另一个 js 文件
var myMod = angular.module('myMod', []);
myMod.value('notificationArchive', new NotificationArchive());
```

| 要点 | 说明 |
|---|---|
| 注册名 | DI 机制管理的名字需要**独立**，如 `notificationArchive` |
| 限制 | 通过 **value** 注册的对象**不能依赖于其他对象** |
| 适用范围 | 实际应用里**只对非常简单的对象有效** |

> [!warning] 原文笔误（不一致，照实标注）
> 构造函数定义为 **`NotificationsArchive`**，但注册时写的是 **`new NotificationArchive()`**（少了一个 `s`）——**会导致 `ReferenceError`**。另外注册名是 `notificationArchive`，后文 1.6.5/1.8 又用 `notificationsArchive`，**大小写与单复数在原文中前后不一致**。

###### 1.6.4.2 服务（service）

**场景**：`NotificationsService` **依赖归档服务**，所以**不能注册为值对象**——改用 `service` 方法**注册构造函数**。

```javascript
var NotificationsService = function (notificationsArchive) {
  this.MAX_LEN = 10;
  this.notificationsArchive = notificationsArchive;
  this.notifications = [];
};

NotificationsService.prototype.push = function (notification) {

  var notificationToArchive;
  var newLen = this.notifications.unshift(notification);
  if (newLen > this.MAX_LEN) {
    notificationToArchive = this.notifications.pop();
    this.notificationsArchive.archive(notificationToArchive);
  }
};

NotificationsService.prototype.getCurrent = function () {
  return this.notifications;
};
```

```javascript
// 另一个 js 文件
var myMod = angular.module('myMod', []);
myMod.service('notificationservice', NotificationsService);
```

| 要点 | 说明 |
|---|---|
| 注册内容 | **构造函数本身**（`NotificationsService`） |
| 依赖表达 | 依赖写在**构造函数的参数**里：`function (notificationsArchive)` |
| 与 value 的区别 | service 方法中**可以消除 `new` 关键词**——实例化由 `$injector` 负责 |
| 好处 | 此服务**不再依赖其他对象的初始化**，可以**接受任何归档服务**，应用变得非常灵活 |

> [!warning] 原文笔误
> 注册名写的是 **`notificationservice`**（全小写 s），而正文引用时写作 `notificationsService`。**DI 按字符串精确匹配，两者不是同一个服务**。原文最后"全部代码"里用的是 `notificationsService`。

###### 1.6.4.3 Factory

**另一条注册方案：`factory` 方法。任何能创建对象的函数都能被注册，因此它比 `service` 更灵活。**

```javascript
var myMod = angular.module('myMod', []);
myMod.factory('notificationservice', function(notificationservice) {
  this.MAX_LEN = 10;

  return {
	push: function (notification) {

	  var notificationToArchive;
	  var newLen = this.notifications.unshift(notification);
	  if (newLen > this.MAX_LEN) {
		notificationToArchive = this.notifications.pop();
		this.notificationsArchive.archive(notificationToArchive);
	  }
	},
	//  NotificationService其让他方法
  }
});
```

**完整链路（app.js，原文原样保留）**：

```javascript
angular.module('notificationsApp', [])
  .controller('NotificationsCtrl', function ($scope, notificationsService) {

    $scope.addNotification = function () {
      notificationsService.push($scope.notification);
      $scope.notification = '';
    };

    $scope.getNotifications = function () {
      return notificationsService.getCurrent();
    };

  })
  .factory('notificationsService', function (notificationsArchive) {
    var MAX_LEN = 10;
    var notifications = [];

    return {
      push:function (notification) {
	  ...
  };
  })
  .factory('notificationsArchive', function () {

    var archivedNotifications = [];
    return {
      archive:function (notification) {
        archivedNotifications.push(notification);
      },
});	  
```

| 要点 | 说明 |
|---|---|
| 返回什么 | **可以是任何有效的 JavaScript 对象，也包括 `function` 对象** |
| 地位 | **让对象加入 DI 系统最常用的方法** |
| 最大价值 | **可以模拟私有变量**（闭包里的 `var MAX_LEN`、`var notifications`），**对隐藏服务的实现细节很有用** |

> [!warning] 原文这段代码问题较多（逐条标注，不要照抄）
> ① `myMod.factory('notificationservice', function(notificationservice) {...})` —— **参数名与自身注册名相同**，会形成**自依赖**；按上下文应为 `function (notificationsArchive)`。
> ② 工厂函数里用 `this.MAX_LEN = 10` —— **工厂函数不是构造函数，`this` 不指向返回的对象**（严格模式下甚至是 `undefined`），这行**不会生效**。
> ③ 返回对象内又用 `this.notifications.unshift(...)` —— `this` 指向返回的字面量对象，而它**没有 `notifications` 属性** → 运行时报错。
> ④ 注释 `// NotificationService其让他方法` 有错别字（"其让"应为"其他"）。
> ⑤ 末尾"全部代码"里 `notificationsService` 的 `push` 写成 `push:function (notification) { ... }` 后**直接截断为 `...`**，且 `notificationsArchive` 的 factory **缺少右花括号**（`});` 后少了 `}`），**原文代码片段不完整**。

###### 1.6.4.4 常量（constant）

```javascript
myMod.constant('MAX_LEN', 10);
```

- 常量**注册在模块级别**，且可以**像其他协作对象一样被注入**。
- **唯一缺点**：当服务声明对某常量的依赖时，**必须提供那个常量的值**（不能是"稍后再定"的方案）。

```javascript
angular.module('notificationsApp', [])
  .constant('MAX_LEN', 10)
  .controller('NotificationsCtrl', function ($scope, notificationsService) {
  ...
```

###### 1.6.4.5 Provider（最通用）

**前述所有注册方法，都是最通用方法 `provider` 的特殊类型。**

```javascript
angular.module('notificationsApp', [])
  .controller('NotificationsCtrl', function ($scope, notificationsService) {
    $scope.addNotification = function () {
      notificationsService.push($scope.notification);
      $scope.notification = '';
    };
    $scope.getNotifications = function () {
      return notificationsService.getCurrent();
    };
  })
  .provider('notificationsService', function () {
    var config = {
      maxLen : 10,
      shouldArchive : true
    };
    var notifications = [];
    return {
      setMaxLen : function(maxLen) {
        config.maxLen = maxLen || config.maxLen;
      },
      $get : function(notificationsArchive) {
        return {
          push:function (notification) {
            var notificationToArchive;
            var newLen = notifications.unshift(notification);
            if (newLen > config.maxLen) {
              notificationToArchive = notifications.pop();
              notificationsArchive.archive(notificationToArchive);
            }
          },
          getCurrent:function () {
            return notifications;
          }
        };
      }
    };
  }).config(function(notificationsServiceProvider){
    notificationsServiceProvider.setMaxLen(5);
  }).factory('notificationsArchive', function () {
    var archivedNotifications = [];
    return {
      archive:function (notification) {
        archivedNotifications.push(notification);
      },
      getArchived:function () {
        return archivedNotifications;
      }};
  });
```

| 机制 | 说明 |
|---|---|
| provider 是什么 | 一个**函数**，它返回**包含 `$get` 属性的对象** |
| `$get` | 是一个**工厂函数**，被调用时**返回 service 的实例** |
| 可配置性 | **`$get` 方法被调用之前**，还能通过 **`config` 方法**配置信息 |
| 注入名 | 配置阶段注入时要用 **`xxxProvider` 后缀**（`notificationsServiceProvider`） |
| 本例效果 | `setMaxLen(5)` 把默认 `maxLen: 10` 改成 **5** |

> [!note] 五种注册方式速记（复习用）
> | 方法 | 注册内容 | 能否依赖别的对象 | 能否在 config 阶段配置 |
> |---|---|---|---|
> | `value` | **已初始化好的对象** | **否** | 否 |
> | `constant` | **常量值** | 否 | 否（但**可注入进 config**） |
> | `service` | **构造函数**（由 `$injector` 帮你 `new`） | **是** | 否 |
> | `factory` | **返回对象的函数**（可闭包私有变量） | **是** | 否 |
> | `provider` | **带 `$get` 的对象** | **是** | **是**（`xxxProvider`） |

#### 1.7 模块的生命周期

##### 1.7.1 两个阶段

| 阶段 | 干什么 |
|---|---|
| **① 配置阶段（config）** | **收集对象创建方案，并进行配置** |
| **② 运行阶段（run）** | **执行所有初始化后的逻辑** |

##### 1.7.2 配置阶段

```javascript
myMod.config(function(notificationsServiceProvider) {
	...
});
```

- **配置 Provider 只能在配置阶段做**。
- 被注入的对象名带 **`provider` 后缀**（`notificationsServiceProvider`），表明它是**即将执行的对象创建方案**——配置阶段允许对它做**最后的调整**。

##### 1.7.3 运行阶段

- 运行阶段**不像其他语言那样有 `main` 方法入口**：因为 **AngularJS 模块可以有多个配置块和运行块**，**应用没有单一的入口**。

```javascript
angular.module('upTimeApp', []).run(function($rootScope) {
	$rootScope.appStarted = new Date();
});
```

```html
Application started at: {{appStarted}}
```

> [!warning] `$rootScope` 使用纪律
> **`$rootScope` 是全局变量**，因此**只应该定义被很多模板访问的属性，且尽量少**。
> 随手往 `$rootScope` 上挂东西 = 回到 1.6 开头批判的"全局状态"，是 AngularJS 明确反对的做法。

##### 1.7.4 不同的阶段与不同的注册方法（原文表格，照实收录）

| 对象种类 | 说明 | 可在**配置阶段**注入 | 可在**运行阶段**注入 |
|---|---|---|---|
| **Constant** | 常量值 | **Yes** | **Yes** |
| **Variable** | 变量值 | - | **Yes** |
| **Service** | 构造函数创建的新对象 | - | **Yes** |
| **Factory** | 工厂函数返回的新对象 | - | **Yes** |
| **Provider** | `$get` 工厂函数创建的新对象 | **Yes** | - |

> [!warning] 原文表格需修正理解（不要机械背）
> ① 表中 "**Variable / 变量值**" 这一行，正文 1.6 讲的对应方法是 **`value`**（`myMod.value(...)`），原文表格用词是 **Variable**，**属术语不统一**。
> ② **Provider 一行写"运行阶段 -"应理解为**：运行阶段注入的是 **`$get` 产出的那个服务对象**，而**不是** provider 本身；带 `Provider` 后缀的 provider 只在**配置阶段**可注入。原文表述容易造成"provider 创建的对象不能在运行阶段使用"的误解——**实际上 `$get` 返回的实例正是运行阶段注入的东西**。
> ③ **Constant 是唯一两个阶段都能注入的东西**，这也是它能用来存全局配置的原因。

#### 1.8 模块依赖

##### 1.8.1 模块作为可重用服务库

因为 AngularJS **考虑了模块的依赖**，所以很容易**把相关服务组织进一个模块**，进而创建**（可重用的）服务库**。

```javascript
angular.module('application', ['notifactions', 'archive'])
```

- 每个服务（或一组相关服务）被组织进**可重用的模块**，最顶层（应用级）模块**声明对应用所需全部模块的依赖**。
- **不只是最顶层模块能依赖其他模块**——**每个模块都能表述其对子模块的依赖**，于是**模块也形成了层级结构**。
- 因此在 AngularJS 中存在**两组不同而又相关的层级关系**：**模块层级** 和 **服务层级**。
- 一句话总结：**Angular 的模块相互依赖，每个模块包含一些服务，服务之间也相互依赖。**

> [!warning] 原文笔误
> `notifactions` 拼写有误（应为 `notifications`，`notifications` 被打成 `notifactions`）。

##### 1.8.2 服务的跨模块可见性

**① 子模块的服务可以注入父模块的服务**：

```javascript
angualr.module('app', ['engines'])
	.factory('car', function($log, dieselEngine)) {
		return 
		...
	});
angular.module('engines', [])
	.factory('dieselEngine', fucntion() {...});
```

- `car` 定义在 `app` 模块中，`app` 依赖 `engines` 模块，后者定义 `dieselEngine`，因此 **`car` 可以注入 `dieselEngine`**（体现在构造函数的参数里）。

**② 兄弟模块的服务也相互可见**：

```javascript
angualr.module('app', ['engines', 'car'])
angular.module('car',[])
	.factory('car', function($log, dieselEngine)) {
		return 
		...
	});	
angular.module('engines', [])
	.factory('dieselEngine', fucntion() {...});	
```

**③ 总结（原文核心结论）**：**模块的层级不影响服务对其他模块的透明度。** AngularJS 在引导应用启动时，**把所有模块中定义的服务全部导入应用**，**相当于一个全局命名空间**。

##### 1.8.3 服务覆盖规则（**易错**）

由于**所有服务混入同一个命名空间**，所以**每个服务只能有唯一一个名字**。利用这一点，可以在**依赖某模块的同时去覆盖此模块提供的服务**：

```javascript
angualr.module('app', ['engines', 'car'])
	.controller('AppCrtl', function($scope, car) {
		car.start();
	});
angular.module('car',[])	
	.factory('car', function($scope, dieselEngine) {
		...
	})
	.factory('dieselEngine', function() {
		..
	});
```

- `car` 服务被**定义在同模块的 `dieselEngine`** 注入了 → **`car` 模块的 `dieselEngine` 覆盖了 `engines` 模块的 `dieselEngine`**。
- **规则：AngularJS 中，父模块中的服务会覆盖子模块中的同名服务。**

> [!warning] 原文这段代码问题（照实标注）
> ① `angualr.module` —— **拼写错误**，应为 `angular.module`（原文多处出现）。
> ② `.factory('car', function($log, dieselEngine)) {` —— **括号错位**，正确应为 `.factory('car', function($log, dieselEngine) {`；且 `dieselEngine` **缺少引号**（应写 `'dieselEngine'`）。
> ③ `function() {..}` 写成 **`fucntion() {...}`** —— `function` 拼写错误。
> ④ `AppCrtl` 应为 `AppCtrl`。
> ⑤ **逻辑硬伤**：`.factory('car', function($scope, dieselEngine) {...})` —— **`$scope` 不能注入 factory**。factory 是单例、生命周期与作用域无关，注入 `$scope` 会直接报 **Unknown provider** 错误。上一处用的是 `$log`（合法），此处换成 `$scope` 应是原文笔误。

##### 1.8.4 为什么要用模块

- **有助于在应用中组织多个 JavaScript 文件**；
- **有助于测试**。

> [!question] 第 1 章自测（合上书能答出来才算过关）
> 1. `ng-model="name"` 写在 `ng-controller` 里为什么会"断绑定"？怎么改？（答：**原型链遮蔽**；改成绑定对象属性 `thing.name`）
> 2. `$rootScope` 什么时候创建？子作用域由谁创建？（**应用启动时**；**`ng-controller` / `ng-repeat` 等 scope-creating 指令调 `$new()`**）
> 3. `value / service / factory / provider / constant` 五者分别注册什么？哪个能在 config 阶段配置？
> 4. 为什么控制器里不能操作 DOM？
> 5. 父模块和子模块有同名服务，谁赢？（**父模块覆盖子模块**）

---

### 第 2 章 构建与测试

> [!warning] 语料严重不全（先声明）
> 本章语料**仅约 3 142 字符**，**直接从 2.3 节开始**，**2.1、2.2 两节在语料中完全缺失**（推测为构建工具入门 / 测试入门，但**未做任何补写**）。
> 章节标题虽叫"构建与测试"，但语料**没有出现任何测试框架（Karma / Jasmine）的实际内容**，只有目录与模块组织规范。
> 因此本章笔记只覆盖 **2.3、2.4** 两节，且**不虚构测试部分**。

> [!tip] 本章定位
> 讲**工程骨架**：目录怎么摆、文件怎么命名、一个 JS 文件对应几个模块、配置块怎么写。
> 这部分和 AngularJS 1.x 的 API 关系不大，属于**至今仍通用的前端工程规范**，价值反而比具体 API 更长久。

#### 2.3 组织文件和目录

##### 2.3.1 根目录

**设计目录布局时的四个假设（原文四条，即布局原则）**：

| # | 原则 | 理由 |
|---|---|---|
| ① | **应用的源代码和测试应该分清楚** | 保证构建系统维护容易，因为**源代码和测试通常是两套不同的构建任务** |
| ② | **外部库的第三方代码应与内部代码库隔离** | 外部库与内部库**变化不在同一个步调**；想让外部库**升级更容易**，就不能把它们和自己的代码混在一起 |
| ③ | **构建脚本应安置在专属目录** | 而不是**散布在整个应用中** |
| ④ | **构建结果输出到单独目录** | 且输出的内容和结构**应匹配生产环境部署的需求**，便于直接部署到最终目的地 |

**顶级目录清单（原文原样）**：

| 目录 / 文件 | 用途 |
|---|---|
| `src` | 应用源代码 |
| `test` | 相关测试代码 |
| `vendor` | 第三方依赖库 |
| `build` | 构建脚本 |
| `dist` | 构建结果，**准备部署到生产环境** |
| `gitignore` | 与 git 版本控制相关，包括**指明哪些文件不应该进入 git 资源池的规则** |
| `LICENSE` | **MIT** 版本协议 |
| `Gruntfile.js` | **grunt.js 构建的起点**（在 **node.js 平台**运行，用于构建 AngularJS 应用） |
| `package.json` | node.js 应用的包描述 |

> [!note] 记忆锚点
> 五目录 + 四文件：**src / test / vendor / build / dist** + **gitignore / LICENSE / Gruntfile.js / package.json**。
> 这个"**源码、测试、第三方、脚本、产物**"五分法，后来被 Yeoman 的 `angular-generator` 直接采纳成事实标准。

##### 2.3.2 进入源代码库

**`src` 下的结构**：

| 目录 / 文件 | 用途 |
|---|---|
| `app` | 保存 **AngularJS 特定代码** |
| `assets` | 保存**与 AngularJS 无关**的代码，保存**图像和图表** |
| `common` | 保存 **AngularJS 特定代码**（通用组件） |
| `less` | 保存**与 AngularJS 无关**的代码，保存 **LESS 变量**，用于 **Bootstrap CSS** |
| `index.html` | **应用的起点** |

###### 2.3.2.1 AngularJS 的特定文件

- AngularJS 应用由**两类文件**组成：**脚本**和 **HTML 模板**。
- 三种组织流派：**按特性（feature）组织**、**按架构层次组织**、**按文件类型组织**；本书采用**混合方案**：

| 场景 | 组织方式 | 理由 |
|---|---|---|
| **a. 大部分应用代码** | **按特性组织** | 功能更相关的**脚本和子模板放在一起**；有利于在应用的**垂直切面**上工作，因为被修改的所有文件**同属于一组** |
| **b. 封装基础组件的文件**（持久化存储访问、本地化、通用指令） | **按架构层次组织** | **通用类变化不频繁**，因此基础组件最好按架构层次组织 |

**目录树（原文原样保留）**：

```
src
  app
	admin
		projects
		users
	dashbord
	login
	projects
		productbacklog
		sprints
			tasks
   assets
     img
   common
	 directives
	 resources
	 services
		authentication
    less
```

| 要点 | 说明 |
|---|---|
| 深目录的价值 | 和功能相关的代码（`app -> admin -> projects` 等）有很深的目录结构，**这些目录结构可以和分级导航匹配**——**看看 UI 就知道代码在哪** |
| 演进策略 | **好的办法是用非常简单的目录启动应用，然后逐步演进、增加子目录**（不要一开始就铺满） |
| 控制器与子模板 | **共同演变的控制器与子模板要放在一起**：控制器 `.js` 与子模板 `.tp.html` |
| 测试目录 | **`test` 目录和 `src` 目录结构一致**（镜像结构） |

> [!warning] 原文笔误
> 目录树中 **`dashbord`** 拼写有误，应为 `dashboard`（少了 `a`）。

###### 2.3.2.2 文件命名约定

| 类型 | 约定 |
|---|---|
| JavaScript 文件 | 扩展名 **`.js`** |
| 子模板 | 后缀 **`.tp.html`** |
| 测试文件 | **与它测试的目标文件命名一致**，后缀**按测试类型区分**，如**单元测试以 `.specjs` 结尾** |

> [!warning] 原文笔误
> `.specjs` 应为 **`.spec.js`**（Angular/Karma 社区约定是 `xxx.spec.js`）。原文漏了中间的点号。

#### 2.4 AngularJS 模块和文件

##### 2.4.1 一个文件、一个模块

- 由于 AngularJS 应用中**模块相互依赖**，因此需要**同时处理目录层级和模块层级**。
- 把单个文件和 AngularJS 模块关联起来，基本有**三种方法**：

| 方案 | 做法 | 评价 |
|---|---|---|
| **a** | 允许**一个 JS 文件中存在多个 AngularJS 模块** | **非常有害**——导致**单个文件代码行数过多** |
| **b** | 让**一个 AngularJS 模块跨越多个 JavaScript 文件** | **也应该避免**：模块代码分布在多个文件时，**必须考虑那些文件的加载顺序**（**模块需要定义在注册 provider 之前**）；此外这样的模块会**越来越大、难以维护** |
| **c** | **每个 JavaScript 文件仅定义且只定义一个 AngularJS 模块** | **最明智**：**利于测试和维护，也无需关心加载顺序** |

> [!note] 为什么 c 能"无需关心加载顺序"
> 因为每个文件的模块定义（`angular.module('x', [])`）和它自己的 provider 注册在**同一个文件里**完成，模块定义必然先于 provider 注册。
> 方案 b 的痛点恰恰是"**模块需要定义在注册 provider 之前**"这条约束被跨文件打散了。

##### 2.4.2 模块内部

| 要点 | 说明 |
|---|---|
| provider 是什么 | 模块一旦定义，就可用来**注册对象创建方案**，这些方案在 Angular 中称为 **providers** |
| 执行结果 | **每个 provider 在执行时，都会产生一个运行时服务实例** |
| 形式多样、结果一致 | 服务创建方案可以有多种形式（**factory、service、providers 和变量**），但**最后结果都一样：配置过的服务实例** |

###### 2.4.2.1 注册 provider 的不同语法

**方式 ①：中间变量**（`var adminProjects`，原文示例）

```javascript
var adminProjects = angular.module('admin-projects', []);
adminProjects.controller('ProjectsListCtrl', function($scope) {
	// 控制器的代码
});
adminProjects.controller('ProjectsEditCtrl', function($scope) {
	// 控制器的代码
});
```

> [!warning] 原文评价：这种方式不好
> **中间变量可能会进入全局命名空间**（`var adminProjects` 在文件顶层就是全局变量）。

**方式 ②：每次重新取回模块实例**（原文给出的"理想方法"）

```javascript
angular.module('admin-projects', []).controller('ProjectsListCtrl', function($scope) {
	// 控制器的代码
});
angular.module('admin-projects', []).controller('ProjectsEditCtrl', function($scope) {
	// 控制器的代码
});
```

- 理想做法是**不声明中间变量**，而是**以某种方法取回声明过的模块实例**。

> [!warning] 原文这段示例代码有严重错误（照实标注，千万别照抄）
> **第二次调用 `angular.module('admin-projects', [])` 会"重新定义"模块，而不是取回已有模块！**
> 在 AngularJS 中：`angular.module(name, [deps])` = **创建/覆盖**模块；`angular.module(name)`（**不传第二个参数**）= **取回**已有模块。
> 原文第二次调用仍传了 `[]`，**会把前一次注册的 `ProjectsListCtrl` 清掉**，最终只剩 `ProjectsEditCtrl`。正确写法应是 `angular.module('admin-projects')`。

**方式 ③：链式调用（原文推荐）**

```javascript
angular.module('admin-projects', [])
.controller('ProjectsListCtrl', function($scope) {
	// 控制器的代码
});
controller('ProjectsEditCtrl', function($scope) {
	// 控制器的代码
});
```

- 方式 ② 存在**代码重复**：**如果模块名字更新，需要多处更新**。用**连锁（链式）调用**解决。

> [!warning] 原文笔误
> 上面这段**第二个 `controller(...)` 前面漏了 `.`** —— 应为 `.controller('ProjectsEditCtrl', ...)`。漏掉点号后它变成了一个**独立的全局函数调用**，会抛 `controller is not defined`。这是原文明显的排版/代码笔误。

###### 2.4.2.2 声明配置和运行块的语法

| 要点 | 说明 |
|---|---|
| 两阶段 | 启动 AngularJS 应用的过程分为**配置阶段**和**运行阶段** |
| 数量无限制 | **每个阶段可以有多个配置和运行块**——**并没有限制必须使用唯一的块** |

**注册配置块的两种方式**：

**方式 ①：作为 `angular.module` 的第三个参数**

```javascript
angular.module('admin-projects',[], function() {
});
```

> [!warning] 缺点（原文原话）
> 采用这种声明**仅允许注册一个配置块**，且**模块声明变得冗长**。

**方式 ②：使用 `config` 方法（推荐）**

```javascript
angular.module('admin-projects', [])
	.config(function() {
	})
	.config(function() {
	});
```

- 可**注册多个配置块**，且可链式书写。

> [!note] 与第 1 章呼应
> 1.7.2 讲过"**配置 Provider 只能在配置阶段**"，这里补上了语法细节。
> 1.7.3 讲过"**应用没有单一的入口**"，这里给出了成因：**可以有多个 config 块和多个 run 块**，AngularJS 按注册顺序依次执行。

> [!question] 第 2 章自测
> 1. 五目录 + 四文件分别是什么？`dist` 和 `build` 有何区别？（**`build` 放脚本、`dist` 放产出**）
> 2. 三种"文件 vs 模块"的对应方案，哪个被推荐？为什么 b 要避免？（**c**；**加载顺序：模块必须先于 provider 注册**）
> 3. 取回已有模块的正确调用是什么？（**`angular.module(name)`，不传第二个参数**）

---

### 第 3 章 与后端服务器通信

> [!abstract] 本章主线
> AngularJS 通过 **XMLHttpRequest（XHR）** 和 **JSONP** 与后端交流，提供**两层** API：
> **通用层 `[[$http]]`**（做 XHR 和 JSONP 调用）+ **专用层 `$resource`**（专门面向 **RESTful** 后端接口）。
> 两者都建立在 **`$q`（Promise）** 之上——`$http` 服务本身就依赖 `$q`。
> 章末讲 **拦截器** 和 **`$httpBackend` 模拟测试**。

#### 3.1 使用 `$http` 进行 XHR 和 JSONP 请求

##### 3.1.1 `$http` APIs

```javascript
var futureResponse = $http.get('data.json');
futureResponse.success(function(data, status, headers, config) {
	$scope.data = data;
});
futureResponse.error(function(data, status, headers, config) {
	throw new Error('...');
});
```

| HTTP 方法 | 快捷调用 |
|---|---|
| GET | `$http.get(url, config);` |
| POST | `$http.post(url, data, config);` |
| PUT | `$http.put(url, data, config);` |
| DELETE | `$http.delete(url, config);` |
| HEAD | `$http.head` |

- **必须在 `$http` 对象上注册成功和失败回调函数**。

##### 3.1.2 配置对象说明（config）

| 属性 | 含义 |
|---|---|
| `method` | 所用 HTTP 方法 |
| `url` | 请求的目标 URL |
| `params` | URL 的参数 |
| `headers` | 额外的请求头 |
| `timeout` | **XHR 请求终止前的超时时间（毫秒）** |
| `cache` | **XHR GET 请求**的缓存开关 |
| `transformRequest` / `transformResponse` | **在与后端交换数据前 / 后**，对数据进行处理的**数据变换函数** |

> [!note] 通用形式
> 因为 config 对象**可以包含 `method` 和 `url`**，所以上述 5 种 XHR 调用可以统一成一种更通用的形式：
> ```javascript
> $http(configObject);
> ```

> [!warning] 原文笔误
> "上述 **5 中** XHR" 应为 **5 种**。

##### 3.1.3 转换请求数据

| 要点 | 说明 |
|---|---|
| 接受类型 | `$http.post` 和 `$http.put` 接受**任何 JavaScript 对象（或字符串）**值作为 `data` 参数 |
| 默认行为 | 如果 `data` 是 JS 对象，**默认会被转换为 JSON 字符串** |
| **坑点** | 默认的 data→JSON 转换机制会**忽略任何以 `$` 开头的属性**——因为在 AngularJS 中**以 `$` 开头意味着"私有属性"** |
| 解决办法 | 如果确实要发送这类数据，**手动转换**，例如使用 **`JSON.stringify`** |

```javascript
var userAdd= {
	name: 'Test',
	email: '...'
}
$http.post('http:...', userAdd, {params:{apiKey: '...'}});
```

##### 3.1.4 处理 HTTP 响应

- 请求可能成功或失败，Angular 提供**两种**注册结果的回调：**`success`** 和 **`error`**。
- 它们接受的 callback 函数会被传入 4 个参数：

| 参数 | 含义 |
|---|---|
| `data` | **实际的响应数据** |
| `status` | **响应的 HTTP 状态** |
| `headers` | **访问 HTTP 响应头信息的函数** |
| `config` | **请求触发时提供的配置对象** |

> [!warning] 不注册回调会怎样
> **没有注册回调，响应会被忽略。**

##### 3.1.5 转换响应数据

- `$http` **会试图把响应中的 JSON 字符串转换为 JavaScript 对象**。
- 转换**发生在成功或失败回调之前**。
- **默认转换行为可以定制**。
- 触发条件：`$http` 会对**任何"看起来像 JSON 的响应"（以 `{` 或 `[` 开始，以 `]` 或 `}` 结束）**执行转换。

##### 3.1.6 处理同源政策约束

- Web 浏览器**仅对目标资源来自同源**（**协议、主机、端口**的结合）的 XHR 互动授权，并对"外部"资源的互动加以限制。
- 即：**不同域的客户端脚本，在没有明确授权的情况下，不能读写对方的资源**。
- 要访问外部服务提供的数据，只能**绕过同源政策约束**，例如使用 **JSONP**。

##### 3.1.7 利用 JSONP 克服同源政策约束

| 要点 | 说明 |
|---|---|
| 原理 | JSONP 的实现**有赖于浏览器能自由通过 `<script>` 标签从外部服务器获取 JavaScript** |
| 机制 | **JSONP 调用不触发 XHR 请求**，而是**生成一个 `<script>` 标签**，其源指向外部资源 |
| 服务端配合 | `<script>` 进入 DOM 后浏览器请求外部服务器，**服务器在 Web 应用的上下文中以函数调用填补响应** |

```javascript
$http.jsonp('http://angularjs.org/greet.php?callback=JSON_CALLBACK', {
	params: {
		name: 'World'
	}
}).success(function data) {
	$scope.greeting = data;
});
```

**AngularJS 动态创建的 `<script>`（原文原样）**：

```html
<script type="text/javascript" src="http://angularjs.org/greet.php?callback=angular.callback._k&name=World"></script>
```

**响应体遵循的模式**：

```javascript
angular.callback._k({"name": "World", "saluation": "Hello", "greeting": "Hello World!"});
```

> [!warning] 原文问题（逐条标注）
> ① 原文说"AngularJS 产生的 JSONP 回调名拥有 **`angular.callbacks._[variable]`** 的形式"，但**同一段生成的 `<script>` 里写的是 `angular.callback._k`** —— 一处是 `callbacks`（复数），一处是 `callback`（单数），**原文自相矛盾**。
> ② `.success(function data) {` **语法错误**，应为 `.success(function (data) {...})`。
> ③ 响应示例里 **`"saluation"`** 拼写有误，应为 `salutation`。
> ④ 本节标题"利用 JSONP **客服**同源政策约束"应为**克服**（3.1.6 标题"克服"是对的，本节打成"客服"）。这是原文笔误。

##### 3.1.8 利用 CORS 解决同源政策约束

| 要点 | 说明 |
|---|---|
| 是什么 | **CORS 是一套 W3C 标准**，致力于**标准、可靠、安全**地解决 JSONP 所面对的问题 |
| 基础 | CORS 标准**基于 `XMLHttpRequest` 对象**，采用**可控的方式**做跨域 AJAX 请求 |
| 核心思想 | **浏览器和外界服务器需要协同**（通过发送适当的请求和响应）进行**有条件的跨域请求**；**外界服务器需要配置以加入 CORS 会话** |
| 浏览器要求 | **对浏览器有要求，不支持 IE8 和 IE9** |

##### 3.1.9 服务端代理

- JSONP 和 CORS **都不完美**；如果两者都不能用，另一种解决方法是**为外界服务器配置本地服务器做代理**。
- 应用正确配置后，可以**通过自己的服务器代理跨域请求**，这样**浏览器只会把自己的服务器作为目标**。
- 优点：**这种技术对所有浏览器有效**。

> [!note] 三种跨域方案对比（复习用）
> | 方案 | 原理 | 限制 | 浏览器兼容 |
> |---|---|---|---|
> | **JSONP** | 动态插 `<script>`，服务端返回函数调用 | **只能 GET**；需要服务端配合；有安全风险 | 最好（无限制） |
> | **CORS** | W3C 标准，基于 XHR 的受控跨域 | 需要**服务端配置**响应头 | **不支持 IE8/IE9** |
> | **服务端代理** | 自己的服务器转发请求 | 需要后端配合；多一跳 | **所有浏览器有效** |

#### 3.2 promise API 与 `$q`

**为什么需要 Promise**：异步 API **不像同步 API 那样可以简单链式调用**，而**需要回调**；回调处理**一个**异步事件很好，**异步事件多了就不好用**，**尤其难处理异常状况**。
Promise API 的目的：**在异步世界中使用同步编程的便利**——**链式方法调用**和**错误处理**。
AngularJS 的实现非常轻量，就是 **`$q`**；**`$http` 服务就依赖于它**。

##### 3.2.1 工作中的 promise 和 `$q` 服务

**类比场景（原文）**：打电话订披萨，无非两种结果——**披萨按时送达** / **接到告知订单有问题**。顾客的行为包括**享用披萨**，或**在订单没按时送达时感到失望**。

```javascript
var Person = function(name, $log) {
	this.eat = function(food) {
		$log.info(...);
	};
	this.beHungry = function(reason) {
		$log.warn(...);
	};
};
```

```javascript
// defer() 方法得到一个延迟对象 pizzaOrderFulfillment，该对象反映了未来将完成的（或失败的）任务
// 此对象有两项职责：
// ① 保存一个承诺(promise)对象（在 promise 属性上），这是被延迟任务未来结果（成功或失败）的占位符
// ② 提供方法以使此未来的任务完成(resolve)或失败(reject)
var pizzaOrderFulfillment = $q.defer();

// 保存一个承诺(promise)对象
var pizzaDelivered = pizzaOrderFulfillment.promise;

// 注册回调表示对结果感兴趣；错误回调可省略（未来任务失败可被忽略）
pizzaDelivered.then(pawel.eat, pawel.beHungry);

// resolve() 的参数会提供给注册过的成功回调；reject() 触发错误回调
pizzaOrderFulfillment.resolve('Margherita');
$rootScope.$digest();
```

| 概念 | 定义 |
|---|---|
| **延迟对象（deferred）** | 反映**未来将要完成或失败**的对象；职责是**保存 promise** + **提供 `resolve`/`reject`** |
| **承诺对象（promise object）** | 此任务**在未来执行结果的占位符** |

> [!warning] 关键细节：为什么后面要跟 `$rootScope.$digest()`
> `$q` 的回调**不是立刻执行的**，它被排进 AngularJS 的事件队列，**只有在 `$digest` 循环里才会真正触发**。
> 这是 AngularJS 的 Promise 与原生 Promise / Q 库最大的区别——**`$q` 和 **脏检查** 是耦合的**。
> 在**单元测试**里必须手动调 `$rootScope.$digest()` 或 `$scope.$apply()`（见 3.10 的 `$httpBackend.flush()` 起同样作用）。

#### 3.3 promise 是第一类 JavaScript 对象

##### 3.3.1 promise 作为返回值封装异步服务

**promise 是第一类 JavaScript 对象**：它**可以作为函数调用的参数与返回值**，因此可以很轻松地把**异步操作封装为服务**。

```javascript
var Restaurant = function ($q, $rootScope) {
	var currentOrder;
	this.takeOrder = function(orderedItems) {
		currentOrder = {
			deferred: $q.defer(),
			items: orderedItems
		};
		return currentOrder.deferred.promise;
	}
};

this.deliverOrder = function() {
	currentOrder.deferred.resolve(currentOrder.item);
	$rootScope.$digest();
}

this.problemWithOrder = function(reason) {
	currentOrder.deferred.reject(reason);
	$rootScope.$digest();
}
```

```javascript
var pizzaDelivered = pizzaPit.takeOrder('Capricciosa');
pizzaDelivered.then(pawel.eat, pawel.beHungry);
pizzaPit.problemWithOrder('no Cap...');
```

- 餐馆把异步封装好了，**仅在 `takeOrder` 中返回承诺对象**。

> [!warning] 原文代码问题
> ① `currentOrder.deferred.resolve(currentOrder.item)` —— 但 `currentOrder` 里存的是 **`items`**（复数），此处写成 **`item`**（单数），**属性名不一致**，会 resolve 出 `undefined`。
> ② `deliverOrder` / `problemWithOrder` 写在**构造函数体外面**（`this.` 指向全局/调用者），**位置错误**，应为 `this.deliverOrder = ...` 放在构造函数内。原文排版把它们挪出了 `Restaurant` 函数体。

##### 3.3.2 聚合回调

**可以在同一承诺对象上注册多个回调。**

```javascript
var pizzaDelivered = pizzaPit.takeOrder('Capricciosa');
pizzaDelivered.then(pawel.eat, pawel.beHungry);
pizzaDelivered.then(pate.eat, pate.beHungry);
pizzaPit.deliverOrder();
```

- 履行承诺（`deliverOrder()`）时，**上述注册的多个 `then` 回调都被调用**。
- 同理，**拒绝承诺时也会调用所有注册的错误回调**。

##### 3.3.3 注册回调和承诺生命周期

> [!note] 核心结论
> **promise 一旦被履行或拒绝，就不能再改变它的状态。**
> **任何在承诺履行"之后"才注册的回调，将会与起始的回调得到同样的结果**（即后注册者仍能拿到当初那个值）。

##### 3.3.4 异步动作的链式调用

**场景**：朋友请吃披萨——主人先订披萨，**送达后**再切好上桌。这是一串异步事件：**先要"餐馆承诺送餐"，然后"主人承诺切好上桌"**，两个 promise 都要 resolve 才能吃上。

```javascript
var slice = function(pizza) {
	return "sliced"+pizza;
}
pizzaPit.takeOrder('Capricciosa').then(slice).then(pawel.eat);
pizzaPit.deliverOrder();
```

- 这形成了一条 **promise 链**，其结构与同步代码十分相似：

```javascript
pawel.eat(slice(pizzaPit));
```

> [!warning] 成立条件（原文明确）
> **仅当 `then` 方法返回新的承诺对象时，承诺链才成立。** 这个返回的承诺对象**将以回调的返回结果为参数来履行承诺**。
> 上面 `slice` 返回的是**字符串**（不是 promise），所以严格说这里只是"值传递"，链是靠 `$q` 的自动包装维持的——复习时注意区分**返回 promise** 与**返回普通值**两种情况。

**异常处理三选一（Promise API 中，错误回调与 `catch` 块起同样作用）**：

| 策略 | 做法 |
|---|---|
| **恢复** | **从捕获块返回值** |
| **宣布传播失败** | **再次抛出异常** |

**恢复的例子**（主人想点的披萨没货时改订另一种）：

```javascript
var retry = function(reason) {
	return pizzaPit.takeOrder('Matro').then(slice);
}
pizzaPit.takeOrder('Capricciosa').then(slice, retry).then(pawel.eat, pawel.beHungry);
pizzaPit.deliverOrder();
```

- **能从错误回调中返回新的承诺对象** → **最终消费者不会注意到有些东西出错**。

**不可恢复的场景，应该重新抛出异常**：

```javascript
var explain = function(reason) {
	return $q.reject('Matro').then(slice);
}
pizzaPit.takeOrder('Capricciosa').then(slice, explain).then(pawel.eat, pawel.beHungry);
pizzaPit.problemWithOrder('no Cap...');
```

> [!note] `$q.reject` 的定位
> **`$q.reject` 方法相当于异步中的抛出异常**：它**返回一个新的、已被拒绝的 promise 对象**，并用参数指定拒绝理由。

#### 3.4 关于 `$q` 的其他

##### 3.4.1 聚合承诺

- **`$q.all`** 方法能**同时启动多个异步任务**，并在**所有任务都完成后**获得通知。
- 它**从多个异步动作聚合承诺，并返回单一的、组合后的承诺作为结合点**。

```javascript
var ordersDelivered = $q.all([pizzaPit.takeOrder("Pepperonai"), saladBar.takeOrder("Fresh salaed")]);
ordersDelivered.then(pawel.eat);
pizzaPit.deliverOrder();
saladBar.deliverOrder();
```

| 规则 | 说明 |
|---|---|
| 履行条件 | **仅当所有单个承诺都履行后，聚合承诺才会被履行** |
| 拒绝条件 | **一旦某个单个动作失败，整个聚合承诺就会被拒绝**（原文重复表述了两次） |
| 履行值 | 一个**数组**，按传入顺序对应各 promise 的结果 |

> [!warning] 原文笔误
> 示例里 `"Pepperonai"`（应为 `Pepperoni`）与 `"Fresh salaed"`（应为 `Fresh salad`）**拼写有误**。

##### 3.4.2 将值包装为承诺

- 当**混用异步动作与同步动作的结果**时，**把所有结果都当成异步来处理往往更容易**。
- **`$q.when` 方法能将 JavaScript 对象包装成承诺对象**。

```javascript
var ordersDelivered = $q.all([pizzaPit.takeOrder('Pepperoni'), $q.when('home made salad')]);
ordersDelivered.then(pawel.eat, pawel.beHungry);
pizzaPit.deliverOrder();
```

- **`$q.when` 返回的承诺对象，其履行值就是调用 `when` 方法时提供的参数。**

#### 3.5 AngularJS 中的 `$q` 集成

##### 3.5.1 promise 可直接暴露在作用域下并自动渲染

**promise 可以直接暴露在模型作用域之下，而且承诺一旦得到履行，就会被自动渲染**——这允许我们**把承诺视为模型的值**。

```html
<h1>Hello, {{name}} ! </h1>
```

```javascript
$scope.name = $timeout(function() {
	return "World";
}, 2000);
```

- **2 秒后自动渲染**。
- **`$timeout` 服务返回承诺**，它将以 **timeout 回调所返回的值**来履行。

##### 3.5.2 不会自动渲染的写法

```html
<h1>Hello, {{getName}} ! </h1>
```

```javascript
$scope.getName = function() {
	return $timeout(function() {
		return "World";
	}, 2000);
};
```

> [!warning] 易错点：为什么这个不渲染
> 区别在于**求值时机**：
> - 3.5.1 把 **promise 对象本身**赋给 `$scope.name`，AngularJS 的模板引擎**识别 promise 并自动在其 resolve 后取值渲染**。
> - 3.5.2 每次 **脏检查** 都**重新调用 `$scope.getName()`**，而它**每次都返回一个"新的" promise**，AngularJS 无法稳定追踪 → **不会自动渲染**。
> 另外模板里 `{{getName}}` **没有加括号**，引用的是函数本身而非调用结果，也是一处需要留意的写法。

#### 3.6 promise API 与 `$http`

##### 3.6.1 用 `then` 注册回调

- **`$http` 对象返回的是一个完整的 promise 对象**，它还有两种额外的便利方法：**`success`** 和 **`error`**。
- 像任何承诺一样，`$http` 返回的承诺对象也有 `then` 方法：

```javascript
var responsePromise = $http.get('data.json');
responsePromise.then(function(response) {
	$scope.data = response.data;
}, function(response) {
	throw new Error('...');
});
```

> [!note] 关键差异（必考）
> | | `then(fn)` | `success(fn)` / `error(fn)` |
> |---|---|---|
> | 回调参数 | **一个 `response` 对象**，含 `data`、`status`、`headers`、`config` | **四个独立参数** `(data, status, headers, config)` |
> | 返回值 | 返回**新 promise**，可链式 | 返回**原 `$http` promise**（便于继续链 `.success/.error`） |
>
> **`$http` 返回的承诺以响应对象 `response` 为参数履行**，该对象属性：`data`、`status`、`headers`、`config`。
> （注：`success`/`error` 在 AngularJS 1.4+ 已被**弃用**、1.6 移除，但本书年代（1.0.x）仍在用。）

##### 3.6.2 使用 `success`、`error` 简便方式

- 对于回调，**也可以使用 `success`、`error` 两种简便方式注册**（见 3.1.1 与 3.1.4）。

#### 3.7 与 RESTful 端点通信

##### 3.7.1 `$resource` 服务

| 要点 | 说明 |
|---|---|
| 用途 | **专门用于 RESTful 通信** |
| 背景 | RESTful 端点通常提供 **CRUD** 操作，通过**在一组类似的 URL 上调用不同的 HTTP 方法**来访问 |
| 价值 | **消除重复代码**，让我们在**更高的抽象级别**上操作——**用对象（资源，resource）的形式思考数据操作，用方法调用代替低级别的 HTTP 调用** |
| 分发 | **`$resource` 服务分发在单独的文件 `angular-resource.js` 中**，专属模块 **`ngResource`** |
| 启用条件 | **① 包含 `angular-resource.js` 文件；② 在应用模块中声明对 `ngResource` 模块的依赖** |

```html
<html>
<head>
    <meta charset="utf-8">
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.0.2/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.0.2/angular-resource.js"></script>
...
```

```javascript
angular.module('resource', ['ngResource'])
  .factory('Users', function ($resource) {
    var Users = $resource('https://api.mongolab.com/api/1/databases/ascrum/collections/users/:id', {
      apiKey:'xxxxxxxxxxxxxxxxxxxxxx',
      id:'@_id.$oid'
    });
})；
```

```javascript
.controller('ResourceCrtl', funtion($scope, Users) {
	$scope.users = Users.query();
});
```

**`$resource` 的两个参数**：

| 参数 | 说明 |
|---|---|
| **第 1 个** | **URL 模式**，包含**有名字的占位符**，命名**以冒号开始**（`:id`） |
| **第 2 个** | 定制**每次请求所发送的默认参数**；可以用第 1 个参数中的占位符 |

**参数处理顺序**：**AngularJS 首先为 URL 模板"填洞"，然后再将剩下的参数加入 URL 查询字符串。**

**默认参数的两种形式**：

| 形式 | 例子 | 说明 |
|---|---|---|
| **静态值** | `apiKey:'xxxxxxxxxxxxxxxxxxxxxx'` | 直接写死 |
| **动态参数** | `id:'@_id.$oid'` | **以 `@` 字符串为前缀**，表示**从资源对象上取值** |

> [!note] 动态参数怎么读
> `id:'@_id.$oid'` 的含义：发起请求时，AngularJS **从被操作的资源实例上**读 `_id.$oid` 属性的值，填进 URL 的 `:id` 位置。
> 这就是为什么后面 `user.$save()` / `user.$delete()` 能自动拼出正确的 URL。

**`$resource` 返回的构造函数自带的方法**：**`query`、`get`、`save` 和 `delete`**。
`Users.query()` 调用时，`$resource` 生成的代码会**发起 `$http` 调用**，收到的 **JSON 响应字符串会被转化为 JS 数组，其中每个元素都为 `User` 类型**。

> [!warning] 原文笔误（本章最多的一节）
> ① 模块文件名写成 **`angular-resouce.js`**（少了 `r`），正确是 `angular-resource.js`。
> ② 控制器名 **`ResourceCrtl`** 应为 `ResourceCtrl`。
> ③ **`funtion`** 应为 `function`。
> ④ 结尾用了**中文全角分号 `）．`**：`})；` —— 应为英文半角 `;}`，**直接复制会语法错误**。
> ⑤ 本节 3.7 的编号从 **2 直接跳到 4**（见下方 3.7.3 说明）。

##### 3.7.2 构造级与实例级方法

- `$resource` 服务**自动生成两套方法**：

| 级别 | 作用对象 | 目的 |
|---|---|---|
| **构造级（类级）** | **给定资源的列表** | 操作**资源列表**，或在**没有任何资源实例被创建**时提供所需功能 |
| **实例级（原型级）** | **特定资源的某个实例** | 与**单个资源**（数据存储中的单条记录）交互 |

**构造级方法（`Users.xxx`）**：

| 方法 | HTTP | 说明 |
|---|---|---|
| `Users.query(params, successcb, errorcb)` | **GET** | 期望返回 **JSON 响应数组**，用于**取得条目的列表** |
| `Users.get(params, successcb, errorcb)` | **GET** | 期望 JSON 响应返回**单个对象**，用于**取得单个条目** |
| `Users.save(params, payloadData, successcb, errorcb)` | **POST** | **请求体从 `payloadData` 中产生** |
| `Users.delete(params, successcb, errorcb)` | **DELETE** | 发布 HTTP DELETE 请求 |

**实例级方法**：`$resource` 不仅生成构造函数，还会**添加原型（实例）级别的方法**，与类级方法等效，但操作对象变成单个实例。

```javascript
Users.delete({}, user);   // 类级
user.$delete();           // 实例级
```

```javascript
var user = new Users({
	name:'Superhero'
});
user.$save();

var user = {
	name:'Superhero'
};
Users.save(user);
```

> [!note] 命名规律
> **实例级方法 = 类级方法名前加 `$`**（`save` → `$save`、`delete` → `$delete`、`remove` → `$remove`）。前缀 `$` 是 AngularJS 的"框架私有"约定（呼应 1.3.3 里"模型是普通对象"与 3.1.3 里"以 `$` 开头的属性被 JSON 转换忽略"）。

##### 3.7.3 【原文编号缺失】

> [!warning] 原文编号跳号
> 原文在 3.7 下从 **"2、构造级与实例级方法"** 直接跳到 **"4、自定义方法"**，**没有第 3 项**。
> 语料本身也没有该部分内容，此处**如实标注缺失，不做补写**。

##### 3.7.4 自定义方法

- 如果后端某些操作使用**不同的 HTTP 动词**（如 **PUT**），**在资源级别上添加自定义方法也可以**。
- **PUT 用于更新操作，因此需要自定义 `update`**。

```javascript
angular.module('resource', ['ngResource'])
  .factory('Users', function ($resource) {
    var Users = $resource('https://api.mongolab.com/api/1/databases/ascrum/collections/users/:id', {
      apiKey:'xxxxxxxxxxxxxxxxxxxxxx',
      id:'@_id.$oid'
    }, {
		update: {method: 'PUT'}
	});
})；
```

**自定义方法的参数形式（必背）**：

```
action: {method:?, param:?, isArray:?, headers:?}
```

| 字段 | 说明 |
|---|---|
| `method` | HTTP 动词 |
| `param(s)` | 用于保存**动作的默认参数** |
| `isArray` | 指定**从后端返回的数据是否为数组** |
| `headers` | 请求头 |

> [!warning] 原文笔误
> ① 原文写作 **`$resourc`**（漏了 `e`），应为 `$resource`。
> ② 原文写 **`param:?`**，但正文描述用的是 `params`（"**params** 用于保存动作的默认参数"）——**字段名 `param` 与正文 `params` 不一致**；实际 AngularJS API 是 **`params`**。

##### 3.7.5 为资源对象添加行为

**需求**：在 user 级别拥有新方法，根据姓名输出用户名。

```javascript
.factory('Users', function ($resource) {
    var Users = $resource('https://api.mongolab.com/api/1/databases/ascrum/collections/users/:id', {
      apiKey:'xxxxxxxxxxxxxxxxxxxxxx',
      id:'@_id.$oid'
    });

    Users.prototype.getFullName = function() {
      return this.firstName + ' ' + this.lastName;
    };

    return Users;
  })
```

- 做法：**给 `Users.prototype` 挂方法**，然后 **`return Users`**。
- **可以通过此种方法覆盖 AngularJS 为类自动生成的方法**，如 `put`、`get` 等。

> [!warning] 与 3.7.1 对比（易忽略）
> 3.7.1 的 factory **没有 `return Users`**（原文代码在 `});` 处结束，`Users` 未被返回）——那是一个**不完整的片段**。
> 本节补上了 `return Users`。**factory 必须返回对象**，否则注入 `Users` 会得到 `undefined`。

##### 3.7.6 `$resource` 创建异步方法

**"看起来同步"的假象**：

```javascript
$scope.users = Users.query();
$scope.users.length   // ← 可能不是你想要的
```

- `Users.query()` 是**看起来同步、实际异步**的写法。
- 机制：**AngularJS 会立即从 `query()` 调用中返回一个"空数组"作为结果，然后当异步调用成功时，用真实数据填充这个空数组**。
- **为什么这样也能工作**：因为**双向绑定**——**数据到达时返回数组的内容会改变，对应模板也会自动刷新**。
- **什么时候会出问题**：紧接着就想读 `$scope.users.length`（此时还是 0）。

**改成回调风格**：

```javascript
Users.query(function(users)) {
	$scope.users = users;
	$scope.users.length
}
```

> [!warning] 原文笔误
> `Users.query(function(users)) {` **括号错位**，应为 `Users.query(function(users) { ... });`。

#### 3.8 使用 `$http` 自定义 REST 适配器

**动机**：`$resource` 工厂**有一些限制**，所以**基于 `$http` 服务创建自定义的、类似 `$resource` 的工厂也可以**。

##### 3.8.1 自定义资源工厂的完整实现（原文代码原样保留）

```javascript
angular.module('mongolabResource', [])
  .factory('mongolabResource', function ($http, MONGOLAB_CONFIG) {
    return function (collectionName) {
      // 基础配置
      var collectionUrl =
        'https://api.mongolab.com/api/1/databases/' +
          MONGOLAB_CONFIG.DB_NAME +
          '/collections/' + collectionName;

      var defaultParams = {apiKey:MONGOLAB_CONFIG.API_KEY};

      // 功能性方法
      var getId = function (data) {
        return data._id.$oid;
      };

      //新的资源构造函数
      var Resource = function (data) {
        angular.extend(this, data);
      };
	  
      Resource.query = function (params) {
        return $http.get(collectionUrl, {
          params:angular.extend({q:JSON.stringify({} || params)}, defaultParams)
        }).then(function (response) {
            var result = [];
            angular.forEach(response.data, function (value, key) {
              result[key] = new Resource(value);
            });
            return result;
          });
      };
	 // 定义类级别的save方法
      Resource.save = function (data) {
        return $http.post(collectionUrl, data, {params:defaultParams})
          .then(function (response) {
            return new Resource(data);
          });
      };
	  // 定义实例级别的save方法，委托给对应类级别
      Resource.prototype.$save = function (data) {
        return Resource.save(this);
      };

      Resource.remove = function (data) {
        return $http['delete'](collectionUrl + '', defaultParams)
          .then(function (response) {
            return new Resource(data);
          });
      };

      Resource.prototype.$remove = function (data) {
        return Resource.remove(this);
      };

      //其他CRUD方法

      //快捷方法
      Resource.prototype.$id = function () {
        return getId(this);
      };

      return Resource;
    };
  });
```

| 设计点 | 说明 |
|---|---|
| **工厂返回函数** | factory 返回的是一个**函数** `function (collectionName) {...}`，调用它才得到具体资源类（呼应 1.6.4.3："factory 返回的对象也包括 function 对象"） |
| **URL 拼装** | 由 `MONGOLAB_CONFIG.DB_NAME` + `collectionName` 拼出 collectionUrl |
| **默认参数** | `defaultParams = {apiKey: MONGOLAB_CONFIG.API_KEY}` |
| **构造函数** | `Resource` 用 **`angular.extend(this, data)`** 把数据拷到实例上 |
| **类级 save** | `$http.post(collectionUrl, data, {params:defaultParams})` → `.then` 里 `new Resource(data)` |
| **实例级 `$save`** | **委托给类级**：`return Resource.save(this);` |
| **delete 的写法** | `$http['delete'](...)` —— 因为 `delete` 是 JS 保留字，用**方括号属性访问**绕过 |
| **快捷方法** | `Resource.prototype.$id()` 返回 `getId(this)`，即 `data._id.$oid` |

> [!warning] 原文代码问题（照实标注）
> ① `params:angular.extend({q:JSON.stringify({} || params)}, defaultParams)` —— **`{} || params` 永远是 `{}`**（空对象字面量是 truthy），**`params` 参数根本传不进去**。这是明显的逻辑笔误，应为 `params || {}` 或直接 `params`。
> ② `Resource.remove` 里 `$http['delete'](collectionUrl + '', defaultParams)` —— **`+ ''` 无意义**，且**第二个参数应是 config 对象**（`{params: defaultParams}`），而不是直接传 `defaultParams`；同时**没有把资源 id 拼进 URL**，删除目标不明确。
> ③ `angular.forEach(response.data, function (value, key) { result[key] = new Resource(value); })` —— 对**数组**用 `key` 作下标可行，但语义上应用 `result.push(...)`。

##### 3.8.2 使用自定义资源工厂

```javascript
angular.module('customResourceDemo', ['mongolabResource'])
  .constant('MONGOLAB_CONFIG', {
    DB_NAME: 'ascrum',
    API_KEY: 'xxxxxxxxxxxxxxxxxxxxxx'
  })

  .factory('Users', function (mongolabResource) {
    return mongolabResource('users');
  })
  
  .controller('CustomResourceCtrl', function ($scope, Users, Projects) {
    $scope.addSuperhero = function () {
      new Users({name: 'Superhero'}).$save();
    };
});	
```

> [!note] 复习要点
> - `MONGOLAB_CONFIG` 用 **`constant`** 注册（呼应 1.6.4.4：constant 可在 config 阶段注入）。
> - `Users` 与 `Projects` 都是**同一个 `mongolabResource` 工厂按 collectionName 生产出来的**，这就是"自定义适配器"的复用价值。
> - `new Users({...}).$save()` —— **实例级方法**（3.8.1 里的 `Resource.prototype.$save`）。

##### 3.8.3 自定义的好处

- **自定义 `$http` 资源工厂的好处是能够享用到 Promise API 的全部好处**（链式、聚合 `$q.all`、错误恢复等，见 3.2-3.4）。

#### 3.9 使用 `$http` 的高级特性

##### 3.9.1 截取响应（拦截器）

- **`$http` 服务允许注册拦截器**，它将**在每个请求前后执行**。
- 适用场景：**需要对大量（可能是全部）请求进行特殊处理时**非常有用。

**例子：重试失败的请求**——用一个拦截器检查响应状态码并重试：

```javascript
angular.module('httpInterceptors', [])
	.config(function($httpProvider) {
		$httpProvider.responseInterceptors.push('retryInterceptor');
	});
    .factory('retryInterceptor', function($injector, $q) {
			return function(responsePromise) {
				return responsePromise.then(null, function(errResponse) {
						if(errResponse.status == 503) {
							return $inject.get('$http')(errResponse.config);
						} else {
							return $q.reject(errResponse);
						}
				});
			}
	});
```

| 要点 | 说明 |
|---|---|
| 拦截器是什么 | **一个函数**，它**接受原始请求的承诺作为参数**，并**返回一个将履行成为拦截器结果的承诺** |
| 判断失败 | 通过 **`errResponse.status == 503`** 判断请求是否失败 |
| 重试手段 | **重新发起一次 `$http(errResponse.config)`** —— 用原请求的 config 原样重放 |
| 不重试时 | **`$q.reject(errResponse)`** 把失败继续往下传 |
| 注册方式 | **只要把新拦截器（工厂创建的 AngularJS 服务）的引用加入 `$httpProvider` 维护的拦截器数组** |

> [!warning] 原文代码问题（照实标注）
> ① `});` 后面又跟 `.factory(...)` —— **`});` 已经结束语句，后面的 `.factory` 前面没有可链的对象**，会语法错误。正确应是 `.config(...).factory(...)` 链式，或分两句写。
> ② **`$inject.get('$http')`** 应为 **`$injector.get('$http')`**（变量名是 `$injector`）。
> ③ **为什么必须用 `$injector.get()` 而不是直接注入 `$http`**：因为**拦截器本身由 `$http` 的调用链触发**，直接注入 `$http` 会产生**循环依赖**；通过 `$injector` **延迟取用**是标准解法。原文没有解释这一点，但这是这段代码里最值得记住的设计。
> ④ **`responseInterceptors` 是 1.0.x/1.1.x 时代的 API**，1.2 之后被统一的 `$httpProvider.interceptors`（含 `request`/`response`/`requestError`/`responseError`）取代。本书年代用的是前者。

#### 3.10 测试与 `$http` 交互的代码

##### 3.10.1 `$httpBackend` 是什么

| 要点 | 说明 |
|---|---|
| 定位 | AngularJS 提供**模拟 HTTP 响应的 mocks**。`$http` 服务**依赖于另一个低级服务 `$httpBackend`** |
| 类比 | 可以把它想象成**对 `XMLHttpRequest` 对象的包装**，并允许 JSONP 请求 |
| **纪律** | **在开发中不要调用 `$httpBackend`**（它只用于测试） |

##### 3.10.2 被测控制器 + 完整测试代码（原文原样保留）

**被测控制器**：

```javascript
angular.module('test-with-http-backend', [])
  .controller('UsersCtrl', function ($scope, $http) {
    $scope.queryUsers = function () {
      $http.get('http://localhost:3000/databases/ascrum/collections/users')
        .success(function (data, status, headers, config) {
          $scope.users = data;
        }).error(function (data, status, headers, config) {
          throw new Error('Something went wrong...');
        });
    };
  });
```

**测试代码（Jasmine 风格）**：

```javascript
describe('$http basic', function () {

  var $http, $httpBackend, $scope, ctrl;
  beforeEach(module('test-with-http-backend'));
  beforeEach(inject(function (_$http_, _$httpBackend_) {
    $http = _$http_;
    $httpBackend = _$httpBackend_;
  }));
  beforeEach(inject(function (_$rootScope_, _$controller_) {
    $scope = _$rootScope_.$new();
    ctrl = _$controller_('UsersCtrl', {
      $scope : $scope
    });
  }));

  it('should return all users', function () {

    //指定期望的请求，对于每个HTTP动词，都有一组whenXXX。其中的URL参数可以是正则表达式
    $httpBackend
      .whenGET('http://localhost:3000/databases/ascrum/collections/users')
	  // 并准备虚假的响应
      .respond([{name: 'Pawel'}, {name: 'Peter'}]);

    // 调用查询
    $scope.queryUsers();

    //使用flush控制响应机器时机，单元测试能同步运行，即使$http服务在设计上是异步的。
    $httpBackend.flush();

    // 验证结果
    expect($scope.users.length).toEqual(2);
  });

  afterEach(function() {
	// 确定所有调用都如期执行($http方法被调用，响应也被刷新)
    $httpBackend.verifyNoOutstandingExpectation();
	// 确定没有触发任何额外的XHR调用，使用这两个方法就能确定测试代码已执行并且只执行预期中的方法
    $httpBackend.verifyNoOutstandingRequest();
  });
});  
```

**测试套路拆解（复习用）**：

| 步骤 | API | 作用 |
|---|---|---|
| ① 加载模块 | `beforeEach(module('test-with-http-backend'))` | 注意这个 `module` 是 **`angular-mocks` 提供的**，不是 `angular.module` |
| ② 注入 | `inject(function (_$http_, _$httpBackend_) {...})` | **下划线包裹**（`_$http_`）是 angular-mocks 的约定，用于"注入同名服务但保留原名的局部变量" |
| ③ 造作用域 | `$scope = _$rootScope_.$new()` | 呼应 1.4.1：作用域由 `$new()` 创建 |
| ④ 造控制器 | `_$controller_('UsersCtrl', {$scope: $scope})` | 手动传局部依赖，见 1.3.2"控制器就是普通函数" |
| ⑤ 打桩 | `$httpBackend.whenGET(url).respond([...])` | **每个 HTTP 动词都有一组 `whenXXX`**；**URL 参数可以是正则表达式** |
| ⑥ 触发 | `$httpBackend.flush()` | **控制响应时机**——**单元测试能同步运行，即使 `$http` 在设计上是异步的** |
| ⑦ 收尾校验 | `verifyNoOutstandingExpectation()` / `verifyNoOutstandingRequest()` | 前者确认**所有期望的调用都执行了**，后者确认**没有触发任何额外的 XHR** |

> [!info] 建议复习原书图表：第 3 章 - `$http` 与 `$httpBackend` 分层示意
> 核心结论：**`$http` 是门面，`$httpBackend` 才是真正发 XHR 的那一层**；测试时把 `$httpBackend` 换成 mock，上层的 `$http` 与业务代码**一行都不用改**。这正是"依赖注入换实现"带来的直接收益。

> [!question] 第 3 章自测
> 1. `$http` 的 config 对象有哪些属性？`timeout` 的单位是什么？（**毫秒**）
> 2. `$http.post` 默认把对象转成 JSON 时**会丢掉什么**？（**以 `$` 开头的属性**）怎么解决？（**`JSON.stringify` 手动转**）
> 3. JSONP / CORS / 服务端代理三者的取舍？（**只能 GET / 需服务端配响应头且不支 IE8-9 / 全浏览器可用**）
> 4. `$q` 的回调为什么需要 `$digest` 才执行？
> 5. `$q.all` 的履行与拒绝条件？
> 6. `$resource` 的类级与实例级方法分别叫什么？实例级怎么命名？（**`$save`/`$delete`/`$remove`**）
> 7. `$resource` 第 2 个参数里 `'@_id.$oid'` 的 `@` 是什么意思？（**从资源实例上取属性值**）
> 8. `Users.query()` 立刻返回的到底是什么？（**一个空数组，异步到达后被填充**）

---

### 第 4 章 显示与格式化数据

> [!abstract] 本章主线
> 解决"**模型怎么变成屏幕上的像素**"：插值与转义（4.2）→ 条件显示（4.3）→ 集合渲染 `ngRepeat`（4.4）→ DOM 事件（4.5）→ 模板技巧（4.6）→ **过滤器**（4.7-4.12）。
> 真正的隐藏主线是 **脏检查**：过滤器"会被频繁求值"、"不稳定过滤器导致 `10 $digest() iterations reached`"，都是 `$digest` 机制的直接后果。

> [!warning] 语料起始说明
> 本章语料**从 4.2 节开始**，**4.1 节在语料中缺失**（未见 4.1 标题与内容），**不做补写**。

#### 4.2 显示表达式的求值结果

##### 4.2.1 插值指令

- **插值指令是显示模型数据时最基础的指令**，它接受**用花括号定界的表达式**：

```html
<span>{{expression}}</span>
```

- 该指令会简单地**对 `expression` 求值，并在屏幕上渲染结果**。

##### 4.2.2 定界符可配置

```javascript
myModule.config(function($interpolateProvider) {
	$interpolateProvider.startSymbol('[[');
	$interpolateProvider.endSymbol(']]');
});
```

> [!note] 为什么要改
> 默认 `{{ }}` 与 **服务端模板（Jinja / Blade / Twig / JSP EL）** 冲突时，改成**方括号形式的定界符**（见上方代码里的 `startSymbol` / `endSymbol`）即可共存。**配置必须在 config 阶段**（呼应 1.7.2：Provider 只能在配置阶段配）。

##### 4.2.3 用 `ngBind` 渲染模型值

- 插值指令拥有名为 **`ng-bind`** 的**等效指令**，它可以被用作 **HTML 属性**：

```html
<span ng-bind="expression"></span>
```

> [!tip] 实战价值
> `{{ }}` 在 AngularJS 加载完成前会**把花括号原文闪一下给用户看（FOUC）**；`ng-bind` 写在属性里，**没渲染时是空元素**，可以避免闪烁。首屏推荐 `ng-bind`。

##### 4.2.4 AngularJS 表达式中的 HTML 内容（**安全相关**）

**① 默认转义**：

```javascript
$scope.msg = 'Hello, <b>World</b>!';
```

```html
<p>{{msg}}</p>
```

渲染结果（原文原样）：

```html
<p>Hello, &lt;b&gt;World&lt;b&gt;!</p>
```

- **默认 AngularJS 会对插值表达式（模型）中的任何 HTML 标记进行转义**，它们**显示为纯文本而非标记**。
- 目的：**对所有 HTML 内容进行转义，防止 HTML 注入攻击**。

| 指令 | 行为 | 使用纪律 |
|---|---|---|
| **默认插值 `{{...}}` / `ng-bind`** | **全部转义** | 默认选项，最安全 |
| **`ng-bind-html-unsafe`** | **关闭 HTML 标签转义** | **只应用于完全信任的表达式上** |
| **`ng-bind-html`** | **选择性净化指定 HTML 标签**，同时允许其他标签被浏览器解释 | 需要 **`ngSanitize` 模块** |

```html
<p ng-bind-html-unsafe="msg"></p>
<p ng-bind-html="msg"></p>
```

```javascript
angular.module('expressionsEscaping', ['ngSanitize'])
	.controller('expressionsEscapingCtrl', function($scope) {
		$scope.msg = 'Hello, <b>World</b>!';
	});
```

> [!warning] 原文笔误 + 本章最重要的安全原则
> ① 原文渲染结果写成 `&lt;b&gt;World&lt;b&gt;!` —— **结束标签的转义写成 `&lt;b&gt;` 而非 `&lt;/b&gt;`**，正确应为 `Hello, &lt;b&gt;World&lt;/b&gt;!`。属原文笔误。
> ② 原文"会对所有HTML内容进行**转移**"应为**转义**。
> ③ **原则（原文明确要求）：应当避免在模型中出现 HTML 标记。** 净化（sanitize）永远是下策，最好别让 HTML 进模型。详见第 7 章 **安全**。

#### 4.3 条件化显示

**总览**：显示和隐藏部分 DOM 是很普遍的做法，AngularJS 对此拥有**四套不同的指令集**：

| 指令集 | 机制 | 是否移出 DOM | 语法成本 |
|---|---|---|---|
| **`ng-show` / `ng-hide`** | **利用 CSS 显示规则**（`style="display:none;"`） | **否，元素不从 DOM 树中移除** | 最低 |
| **`ng-switch-*`** | **在 DOM 树上增加/移除 DOM 元素** | **是** | 冗长 |
| **`ng-if`** | **在 DOM 树上增加/移除 DOM 元素** | **是** | **非常简单** |
| **`ng-include`** | 按表达式**加载子模板** | 是（替换内容） | 低 |

##### 4.3.1 `ng-show` / `ng-hide`

```html
<div ng-show="showSecret">Sercre</div>
<div ng-hide="!showSecret">Sercre</div>
```

- 二者**等价**（互为取反）。
- **只是简单应用 `style="display:none;"` 来隐藏 DOM 元素，这些元素不从 DOM 树中移除。**

> [!warning] 原文笔误
> `Sercre` 拼写有误，应为 `Secret`（后文 4.3.2/4.3.4 都写作 `Secret`，属原文内部不一致；4.3.4 又写成 `showSecre`，亦为笔误）。

##### 4.3.2 `ng-switch` 指令集

```html
<div ng-switch on="showSecret">	
	<div ng-switch-when="true">Secret</div>
	<div ng-switch-default>haha</div>
</div>
```

| 要点 | 说明 |
|---|---|
| 类比 | **`ng-switch` 与 JS 的 `switch` 语句相近**，可以有多个 **`ng-switch-when`** |
| 与 `ng-show` 的区别 | **`ng-switch` 会在 DOM 树上增加/移除 DOM 元素** |
| **副作用** | **它创建了新的作用域**（呼应 1.4.1：作用域创建指令） |

##### 4.3.3 性能取舍

> [!note] 选谁？
> **`ng-show`/`ng-hide` 在大量 DOM 节点上可能会导致性能下降。**
> **如果你的性能问题与 DOM 树的大小相关，那么应该倾向于 `ng-switch`。**
> 反之，如果切换非常频繁、DOM 很小，用 `ng-show` 更省（避免反复创建/销毁作用域）。

##### 4.3.4 `ng-if`

- `ng-switch` 语法冗长；另一套指令集合 **`ng-if`** 与 `ng-switch` **行为类似**（在 DOM 树上增加/移除 DOM 元素），**但语法却非常简单**：

```html
<div ng-if="showSecre">Secret</div>
```

> [!warning] 原文笔误
> **`showSecre`** 应为 `showSecret`（漏了 `t`）。

##### 4.3.5 根据条件包含内容块

**① `<ng-include>` 按表达式加载子模板**——可创建高度动态化的页面（例：按用户角色加载不同的用户编辑单）：

```html
<div ng-include="user.admin && 'edit.admin.html' || 'edit.user.html'></div>
```

**② `ng-include` 为其包含的每个子模板都创建了新的作用域。**

**③ `ng-include` 指令接收表达式作为参数**——如果打算使用**指向给定子模板的定值**，就需要**传递单引号括起来的字符串**：

```html
<div ng-include="'header.tp.html'"></div>
```

> [!warning] 原文笔误
> ① 4.3.5 ① 的示例 **少了一个右单引号**：`'edit.user.html'` 后缺 `'`，且 `<div ...>` 的 `"` 也未闭合，正确应为 `<div ng-include="user.admin && 'edit.admin.html' || 'edit.user.html'"></div>`。
> ② **引号套引号是这里最容易忘的点**：外层 `"` 是 HTML 属性定界，内层 `'` 才是 AngularJS 表达式里的字符串定界。**写 `'header.tp.html'` 才是"字符串字面量"，写 `header.tp.html` 会被当成"作用域上的变量"。**

#### 4.4 用 `ngRepeat` 指令渲染集合

**① 基本行为**：`ng-repeat` **对集合的项进行迭代，为集合中每个条目创建新的 DOM 元素**。
**② 不只是初次渲染**：它还**对数据源进行持续监视**，以在任何变化发生时**重新渲染模板**。

> [!note] 内部机制（原文要点）
> 在内部，`ng-repeat` 会选择**移动 DOM 节点**（数组中移动元素）、**删除 DOM 节点**（数组中删除元素）、**插入新的节点**（数组新增元素）。
> **无论它选择何种策略，都要认识到：这不只是运行一次单纯的 for 循环，它会持续观察变化。**

##### 4.4.1 熟悉 `ng-repeat` 指令

```html
<table>
	<tr ng-repeat="user in users">
		<td>{{user.name}}</td>
		<td>{{user.email}}</td>
	</tr>
</table>
```

- `users` 数组定义在作用域上，包含典型的用户对象（如 `name`、`email` 等属性）。
- `ng-repeat` 迭代此集合，并为每个条目创建 `<tr>` DOM 元素。

> [!warning] 原文笔误
> "如 name、**emial** 等属性" —— `emial` 应为 `email`。

##### 4.4.2 特殊变量

**为每个独立条目创建作用域时，都会声明一组特殊变量**：

| 变量 | 含义 |
|---|---|
| **`$index`** | 指代**元素在集合中的索引数字（从 0 开始）** |
| **`$first` / `$middle` / `$last`** | 这些变量**会根据元素的位置获得对应的布尔值** |

##### 4.4.3 迭代对象的属性

`ng-repeat` 除用于数组外，**还可以用于迭代对象的属性**，此时语法不同：

```html
<li ng-repeat="(name, value) in user">
	Property {{$index}} with {{name}} has value {{value}}
</li>
```

- **必须为属性名和属性值指定变量名，并用括号注解 `(name, value)`**。

> [!warning] 迭代顺序不可控（原文明确的两条限制）
> ① **`ng-repeat` 会在输出结果前对属性按照其名字的字母顺序排序**，**此行为不能改变**，**没办法控制 `ng-repeat` 的迭代顺序**。
> ② 如果想改变迭代对象属性的顺序，**只能在控制器中将这些属性排序，并把结果存入数组**。

##### 4.4.4 `ngRepeat` 模式（原文此处编号重复）

> [!warning] 原文编号问题
> 4.4 下**出现了两个"5、"**——"5、迭代对象的属性"之后又是"**5、ngRepeat 模式**"。
> 为保持可复习，本笔记把后者编为 **4.4.4**，但**如实记录原文编号重复**这一事实。

###### 4.4.4.1 列表和细节模式

- 模式描述：**一个列表，它的项被点击时可以展开以显示更多细节**。
- **两种变化**：**仅展开一个元素** / **同时展开多个元素**。

###### 4.4.4.2 显示单行细节（仅展开一个）

```html
<body ng-app="listAndDetails">
<div>
    <table class="table table-bordered" ng-controller="ListAndOneDetailCtrl">
        <thead>
            <tr>
                <th>Name</th>
                <th>e-mail</th>
            </tr>
        </thead>
        <tbody ng-repeat="user in users" ng-click="selectUser(user)" ng-switch on="isSelected(user)">
        <tr>
            <td>{{user.name}}</td>
            <td>{{user.email}}</td>
        </tr>
        <tr ng-switch-when="true" class="light-gray">
            <td colspan="2">{{user.desc}}</td>
        </tr>
        </tbody>
    </table>
</div>
...
</body>
```

```javascript
angular.module('listAndDetails', [])

  .value('users', [
    { name:'Pawel', email:'pawel@domain.com', desc:'Pawel details go here...'},
    { name:'Peter', email:'peter@domain.com', desc:'Peter details go here...' }
  ])

  .controller('ListAndOneDetailCtrl', function ($scope, users) {
    $scope.users = users;

    $scope.selectUser = function (user) {
      $scope.selectedUser = user;
    };

    $scope.isSelected = function (user) {
      return $scope.selectedUser === user;
    };
  })
```

| 要点 | 说明 |
|---|---|
| 状态存在哪 | **利用同一作用域**（定义在整个表格的 DOM 元素上）来存储指向列表激活项的指针 **`selectedUser`** |
| 判定方式 | **`$scope.selectedUser === user`** —— 用**引用相等**判断，不是值比较 |
| 配合 | `ng-switch` + `ng-switch-when="true"` 决定是否渲染那一行细节 |

###### 4.4.4.3 显示多行细节（可同时展开多个）

**关键差别**：**对细节的选定状态应该存储在单个元素的级别上**。
**`ng-repeat` 为其迭代的集合中的每个元素都创建新的作用域**，利用这个新作用域来存储每个项的"选定"状态。

```html
<div ng-controller="ListAndManyDetailsCtrl">
    <table class="table table-bordered">
        <thead>
        <tr>
            <th>Name</th>
            <th>e-mail</th>
        </tr>
        </thead>
        <tbody ng-repeat="user in users" ng-controller="UserCtrl" ng-click="toggleSelected()" ng-switch on="isSelected()">
        <tr>
            <td>{{user.name}}</td>
            <td>{{user.email}}</td>
        </tr>
        <tr ng-switch-when="true" class="light-gray">
            <td colspan="2">{{user.desc}}</td>
        </tr>
        </tbody>
    </table>
</div>
```

```javascript
  .controller('ListAndManyDetailsCtrl', function ($scope, users) {
    $scope.users = users;
  })
```

```javascript
  .controller('UserCtrl', function ($scope) {

    $scope.toggleSelected = function () {
      $scope.selected = !$scope.selected;
    };

    $scope.isSelected = function (user) {
      return $scope.selected;
    };
  });
```

> [!note] 这个模式的精髓（必背）
> **在 `ng-repeat` 作用的 DOM 元素上指定控制器，即由此控制器来管理重复器生成的新作用域。**
> **实践中意味着：可以用专属的控制器来管理集合中的单个项。**
> 这是 AngularJS 里"**一行一个 controller**"的经典写法——每个 `<tbody>` 有自己的 `UserCtrl` 实例和自己的 `$scope`。

> [!warning] 原文不一致
> 模板里调用的是 **`isSelected()`**（无参），但 `UserCtrl` 里定义的是 **`$scope.isSelected = function (user)`**（声明了 `user` 参数却没使用）。**参数多余**，属原文不一致。

##### 4.4.5 改动表格、行和类（斑马纹）

**① 专用指令**：AngularJS 由一对指令 **`ngClassEven`** 和 **`ngClassOdd`** 处理斑马纹：

```html
<tr ng-repeat="user in users" ng-class-even="'light-gray'" ng-class-odd="'dark-gray'">
	...
</tr>
```

**② 更通用的 `ngClass`**：`ng-class-even`/`ng-class-odd` **只是更通用的 `ngClass` 指令的特例**。`ngClass` 是可用于多种情况的**多面手**：

```html
<tr ng-repeat="user in users"	ng-class="{'dark-gray': !$index%2, 'light-gray': $index%2}">
```

> [!note] `ngClass` 的对象语法（必背）
> **键是 CSS 类名，值是条件表达式**，会根据表达式的值**移除或添加 CSS 类**。
> 注意类名上的**单引号**：`'dark-gray'` 里的短横线如果不加引号会被当成减号运算符。

#### 4.5 DOM 事件处理器

##### 4.5.1 注册事件处理器

```html
<button ng-click="clicked()">Click me!</button>
```

- **`clicked()` 表达式在当前的 `$scope` 上求值**，所以能轻易调用此作用域上的任何方法。
- **不只局限于简单的函数调用**，也可以使用更复杂的表达式，**包括能接受参数的表达式**：

```html
<input ng-model="name">
<button ng-click="hello(name)">Click me!</button>
```

> [!warning] 常见错误写法（原文明确指出）
> **不需要这样注册**：`<button ng-click="hello({{name}})">Click me!</button>`（**不要在事件处理器里套 `{{ }}`**）。
> 原因：**AngularJS 会在处理 DOM 时对插值表达式进行解析和求值，求值的结果才会成为真正注册的事件处理器**——`ng-click` 的属性值**本身就是表达式**，不需要再插值。

##### 4.5.2 内置事件指令一览

| 类别 | 指令 |
|---|---|
| **点击事件** | **`ngClick`**、**`ngDblClick`** |
| **鼠标事件** | **`ngMousedown`**、**`ngMouseup`**、**`ngMouseenter`**、**`ngMouseleave`**、**`ngMousemove`**、**`ngMouseover`** |
| **键盘事件** | **`ngKeydown`**、**`ngKeyup`**、**`ngKeypress`** |
| **输入变动事件** | **`ngChange`** 指令——**和 `ngModel` 配合工作**，在用户输入引起模型变动时做出反应 |

> [!warning] 原文笔误
> 鼠标事件列表中的 **`ngMouseleavee`** 多了一个 `e`，正确为 **`ngMouseleave`**。

##### 4.5.3 `$event` 特殊变量

- 上述 DOM 事件处理器**都能接收特别的参数 `$event`，以表示原始的 DOM事件**。
- 有了它可以：**访问事件的底层属性、阻止默认发生的动作、停止事件传播**等。

```html
<body ng-app="eventHandlers" ng-controller="EventhandlersCtrl">
<ul>
    <li ng-repeat="item in items" ng-click="logPosition(item, $event)">
        {{item}}
    </li>
</ul>
</body>
```

```javascript
angular.module('eventHandlers', [])
  .controller('EventhandlersCtrl', function ($scope) {
    $scope.items = ['foo', 'bar', 'baz'];
    $scope.readPosition = function (item, $event) {
      console.log(item + ' was clicked at: ' + $event.clientX + ',' + $event.clientY);
    };
  });
```

> [!warning] 原文不一致 + 使用纪律
> ① 模板调用的是 **`logPosition(item, $event)`**，但控制器里定义的是 **`$scope.readPosition`** —— **函数名不一致**，照抄会报 `logPosition is not defined`。
> ② **纪律（原文明确）：暴露事件处理器的 `$event` 特殊变量，不应滥用于 DOM 操作中。所有 AngularJS 中声明式的 UI 和 DOM 操作都应限制在指令上。**（呼应 1.5.2"永远不要在控制器中操作 DOM"）
> ③ 原文"这可以让我们访问事件的底层属性、阻止默认发生的动作、停止事件传播等。"**连续重复了两遍**，属原文排版问题。

#### 4.6 基于 DOM 的模板

##### 4.6.1 条件逻辑放模板还是控制器（原文示例）

```html
<div ng-switch on="items.length>0">
	<span ng-switch-when="true">
		There are {{items.length}} items in the list
	</span>
</div>
<span ng-switch-when="false">
	There are no items in the list.
</span>  
</div>
```

| 要点 | 说明 |
|---|---|
| 原文评价 | 这种构造函数写法**有些啰嗦** |
| 改进方向 | **可以将准备信息的逻辑部分移动到控制器中**，以避免模板中出现 `switch` 语句 |
| 但也别走极端 | **在视图层中有这类简单的条件逻辑也并不为过** |

> [!warning] 原文这段代码标签不平衡
> `<div>` 与 `</div>` 数量不匹配（多出一个 `</div>`），且 **`ng-switch-when="false"` 的 `<span>` 被放到了 `ng-switch` 的 `<div>` 外面** —— 这样它**永远不会生效**（`ng-switch-when` 必须位于 `ng-switch` 内部）。属原文代码错误。

##### 4.6.2 `ngRepeat` 和多个 DOM 元素

**问题**：**`ng-repeat` 不能管理一组相邻元素**。

**场景**：列表项有名字和描述，希望**名字和描述渲染为分离的两行 `<tr>`**。**要加上 `<tbody>` 标签给 `ng-repeat` 找一个挂靠的地方**：

```html
<table>
	<tbody ng-repeat="item in items">
		<tr>
			<td>{{item.name}}</td>
		</tr>
		<tr>
			<td>{{item.desc}}</td>
		</tr>
	</tbody>
</table>
```

**但有时候并没有可以让 `ng-repeat` 挂靠的 HTML 元素**：

```html
<ul>
	<!-- 想在这加入repater -->
	<li><strong>{{item.name}}</strong></li>
	<li>{{item.description}}</li>
	<!-- 在这结束 -->
</ul>
```

**新版 AngularJS 提供的解法**：

```html
<ul>	
	<li ng-repeat-start="item in items"><strong>{{item.name}}</strong></li>
	<li ng-repeat-end>{{item.description}}</li>
</ul>
```

> [!note] `ng-repeat-start` / `ng-repeat-end`
> 两个指令**成对使用**，把**区间内的所有兄弟元素**当作一个重复单元——解决了"没有容器元素可挂"的问题。

> [!warning] 原文笔误
> 注释里的 **"repater"** 应为 **repeater**。

##### 4.6.3 不能在运行时修改元素的属性

```html
<input type="{{my.type}}" ng-model="myobject[myinput.model]">
```

| 要点 | 说明 |
|---|---|
| 问题 | 由于 AngularJS 的目标是浏览器中的 DOM 树，**但有些浏览器元素插入 DOM 树后就不能修改了** |
| 具体例子 | **IE 不能修改刚创建好的 `input` 的 `type` 属性**；这些浏览器认为 `{{my.type}}` 是**不可识别的**，**它会被翻译为 `type="text"`** |

**两种解决方案**：

| # | 方案 | 示例 |
|---|---|---|
| ① | **自定义指令** | 见第 8、9 章 |
| ② | **利用内置 `ng-include` 指令，为不同的输入类型封装静态模板** | 见下 |

```html
<ng-include src="'input'+myinput.type+'.html'"></ng-include>
```

- **被包含的片段用静态字符串指定输入的类型**。

> [!warning] 注意作用域
> **使用此技术时要注意作用域的问题，因为 `ng-include` 创建了新作用域**（呼应 4.3.5 ②）。
> 也就是说 `<ng-include>` 里的 `ng-model` **不会自动写回外层作用域的标量**——又会踩到 1.4.3 的原型继承坑。

#### 4.7 使用过滤器处理模型变换

##### 4.7.1 过滤器语法

```html
{{user.signedUp | date: 'yyyy-MM-dd'}}
```

- Angular 表达式支持名为**过滤器**的**特殊格式化函数**；`date` 过滤器用于格式化用户的注册日期。
- **过滤器是全局的命名函数**，在视图中**用管道 `|` 符调用**，**接收用冒号 `:` 分割的参数**。

**等价写法（用作用域上的函数）**：

```html
{{formatDate(user.signed, 'yyyy-MM-dd')}}
```

> [!note] 过滤器的双重优点（原文原话）
> ① **它们不需要在作用域上注册函数**（所以**在每个模板上都有效**）；② **语法更简洁**。

**管道串联**：几个过滤器可以**混合成一个变换管道**——限制长度为 80 个字符，同时全部转小写：

```html
{{myLongString|limitTo:80|lowercase}}
```

> [!warning] 原文笔误
> ① 上面"用作用域上的函数"的示例参数写的是 **`user.signed`**，而前面管道写法是 **`user.signedUp`** —— **属性名不一致**。
> ② "限制他的长度为 **80s个**字符" —— 多了一个 `s`，应为 **80 个**。

##### 4.7.2 内置过滤器

###### 4.7.2.1 格式化过滤器

| 过滤器 | 作用 |
|---|---|
| **`currency`** | 用**两个小数位数和一个货币符号**来格式化数字 |
| **`date`** | 根据指定格式格式化日期；模型中的日期**可表达为 `Date` 对象或字符串**（**字符串会在格式化前被解析为 `Date` 对象**） |
| **`number`** | 用**参数指定小数位数量**来格式化输入 |
| **`lowercase` / `uppercase`** | 把字符串格式化为小写 / 大写 |
| **`json`** | **用于调试**，可以打印 pretty 的 JS 对象 |

###### 4.7.2.2 数组变换过滤器

| 过滤器 | 作用 |
|---|---|
| **`limitTo`** | 把数组**收缩到指定参数长度**；**可以从集合的头或尾开始保留元素（如果是尾部，参数必须为负数）** |
| **`filter`** | 提供**通用的过滤功能**，非常灵活，支持很多可精确从集合中选择元素的选项 |
| **`orderBy`** | 根据条件**对对象数组中的元素排序** |

> [!warning] 适用范围
> **上述三个"数组变换"过滤器只对数组有效，用于其他元素会单纯返回原对象**（不会报错，静默返回）。

###### 4.7.2.3 使用 "filter" 过滤器进行过滤

> [!note] 术语歧义（原文明确说明）
> "**filter**" 可能指代**任何通用过滤器**，也可能指代**这个名为 `filter` 的特殊过滤器**。
> `filter` 过滤器是一个**通用过滤器函数**，用于**从数组中选择子集**（或合并一些被排除在外的元素）。

**① 字符串匹配**（最简单）：提供**一个字符串**，**集合中所有元素的所有字段**都会检查**是否含有此字符串作为子串**。

```html
<label>
	Search: <input type="text" ng-model="criteria">
</label>
```

```html
<tr ng-repeat="backlogItem in backlog | filter:criteria">
	<td>{{backlogItem.name}}</td>
	<td>{{backlogItem.desc}}</td>
</tr>
```

**② 对象匹配**（精确控制属性）：

```html
ng-repeat="backlogItem in backlog | filter:{name:criteria, done:false}"
```

**③ 匹配全部属性名：`$`**

```html
ng-repeat="backlogItem in backlog | filter:{$:criteria, done:false}"
```

**④ 函数匹配**（条件过于复杂时）：

```javascript
$scope.doneAndBigEffort = function (backlogItem) {
	return backItem.done && backlogItem.estimation > 20;
};
```

```html
ng-repeat="backlogItem in backlog | filter:doneAndBigEffort"
```

- **此函数会作用于源列表的每个单独元素，结果数组中仅包含过滤函数返回 `true` 的那些元素。**

> [!warning] 原文笔误
> 函数体里 **`backItem.done`** 应为 **`backlogItem.done`**（漏了 `log`），照抄会 `ReferenceError`。

##### 4.7.3 对过滤结果计数

**❌ 不好的方式**：把过滤器**复制**到计数表达式里：

```html
<tr ng-repeat="item in backlog | filter:{$:criteria, done: false}}">
```

```html
Total: {{(backlog | filter: {$:criteria, done: false}).length}}
```

> [!warning] 为什么不好
> **不仅重复代码，而且同一个过滤器要在两个不同地方执行好几次**（性能翻倍损耗，见 4.11）。

**✅ 正确方式：创建中间变量保存过滤后的数组**：

```html
ng-repeat="item in filterBacklog=(backlog | filter: {$:criteria, done:false})"
```

```html
Total: {{filterBacklog.length}}
```

> [!note] 原理
> `filterBacklog=(...)` 是**赋值表达式**，AngularJS 会把结果**挂到当前作用域**上，之后其它表达式可直接复用。
> 注意：这里 `filterBacklog` **没有经过 1.4.3 的"加点"处理**——如果 `ng-repeat` 在子作用域里而其他地方在外层读它，仍可能踩原型继承坑。

##### 4.7.4 用 `orderBy` 过滤器排序

**需求**：点击列头排序，**再次点击反序**。

```html
<thead>
	<th ng-click="sort('name')">Name</th>
	<th ng-click="sort('desc')">Desc</th>
	..
</thead>
<tbody>
	<tr ng-repeat="item in filterBacklog = (backlog | filter: criteria | orderBy: sortField: reverse)">
			<td>{{item.name}}</td>
			<td>{{item.desc}}</td>
			...		
	</tr>
</tbody>
```

**`orderBy` 接收两个参数**：

| 参数 | 含义 |
|---|---|
| **`sortField`** | 用于排序依据的**属性名** |
| **`reverse`**（排序顺序） | 该参数指示**排序数组是否应反转顺序** |

```javascript
$scope.sortField = undefined;
$scope.reverse = false;
$scope.sort = function(fieldName) {
	if ($scope.sortField === fieldName) {
		$scope.reverse = !$scope.reverse;
	} else {
		$scope.sortField = fieldName;
		$scope.reverse = false;
	}
}
```

| 要点 | 说明 |
|---|---|
| 排序逻辑 | **点同一列 → 反转 `reverse`；点新列 → 换 `sortField` 且 `reverse` 归 `false`** |
| **顺序原则** | **`orderBy` 过滤器放在 `filter` 过滤器之后** —— **相比过滤，排序要付出更大代价，因此在越小的数据集上排序越好** |

**排序图标**：`ng-class` 大显身手

```html
<th ng-click="sort('name')">Name
	<i ng-class="{'icon-up': isSortUp('name'), 'icon-down':isSortDown('name')}"></i>
</th>
```

```javascript
$scope.isSortUp = function(fieldName) {
	return $scope.sortField === fieldName && !$scope.reverse;
};
$scope.isDown = function(fieldName) {
	return $scope.sortField === fieldName && $scope.reverse;
};
```

> [!warning] 原文笔误
> 模板调用的是 **`isSortDown('name')`**，但控制器里定义的是 **`$scope.isDown`** —— **函数名不一致**（与 4.5.3 的 `logPosition`/`readPosition` 是同一类错误）。

#### 4.8 编写自定义过滤器 —— 分页实例

**动机**：**AngularJS 并未提供任何基于起始和结束位置精确选择数组子集的过滤器**，为了支持分页要创建新过滤器。

##### 4.8.1 使用方式

```html
<tr ng-repeat="item in filteredBacklog = (backlog | filter:criteria | orderBy:sortField:reverse) | pagination:pageNo:pageSize">
```

- **`pagination` 接收两个参数**：**将显示的页（它的索引）** 以及 **此页的大小（每页的条目数量）**。

##### 4.8.2 基本实现

```javascript
angular.module('arrayFilters', [])
   .filter('pagination', function(){
     return function(inputArray, selectedPage, pageSize) {
       var start = selectedPage*pageSize;
       return inputArray.slice(start, start + pageSize);
     };
  });
```

| 要点 | 说明 |
|---|---|
| 注册方式 | **过滤器和其他提供者（provider）一样，需要在模块的实例上注册** |
| `filter` 方法签名 | **`filter(name, factoryFn)`**；**已注册的工厂函数必须返回实际的过滤器对象** |
| 第一个参数 | **代表将被过滤的输入项**（`inputArray`） |
| 后续参数 | **声明用来支持过滤器的可选项**（`selectedPage`、`pageSize`） |

> [!note] 分页算法
> `start = selectedPage * pageSize`，`slice(start, start + pageSize)`。
> **注意 `selectedPage` 是从 0 开始的索引**——第一页传 `0`，不是 `1`。

#### 4.9 从 JavaScript 中访问过滤器

- 过滤器**通常在标记中调用（管道符）**，但**也可以从 JS 代码（控制器、服务、其他过滤器）中访问过滤器实例**——可以**混合现有过滤器以提供新功能**。

##### 4.9.1 两种声明依赖的方式

| 方式 | 写法 | 适用场景 |
|---|---|---|
| **① `$filter` 服务** | 注入 `$filter`，然后 `$filter('limitTo')` | **在同一个地方获取多个过滤器实例，或基于变量获取过滤器实例**（`$filter(filterName)`） |
| **② 以 `Filter` 为后缀的过滤器名称** | 直接注入 `limitToFilter` | 更简单、更常用 |

- **`$filter` 服务是一个查找函数**，它**能根据名字获得过滤器的实例**。

##### 4.9.2 示例：`trim` 过滤器（复用 `limitTo` 裁剪字符串）

**方式 ①（`$filter` 服务）**：

```javascript
angular.module('trimFilter', [])
  .filter('trim', function($filter)) {
	var limitToFilter = $filter('limitTo');
		return function(input, limit) {
			if (input.length > limit) {
				return limitToFilter(input, limit-3)+ '...';
			}
			return input;
		};
  });
```

**方式 ②（后缀注入，更简单的写法）**：

```javascript
.filter('trim', function(limitToFilter) {
	return function(input, limit) {
		if (input.length > limit) {
			return limitToFilter(input, limit-3)+ '...';
		}
		return input;
	};
});
```

- **通过名称 `[filter name]Filter` 声明依赖关系**，其中 `[filter name]` 是想获取的过滤器的名字。
- 逻辑：超长时**截到 `limit-3` 个字符再拼 `'...'`**，保证总长度不超过 `limit`。

> [!warning] 原文笔误
> 方式 ① 的 `.filter('trim', function($filter)) {` **括号错位**，应为 `.filter('trim', function($filter) {`。

#### 4.10 过滤器做什么与不做什么

##### 4.10.1 过滤器与 DOM 操作

> [!warning] 核心原则（原文明确）
> **从过滤器的执行结果返回 HTML 标记（输出 HTML 的过滤器），不是一个好主意。**

**主要问题**：渲染这类过滤器时**需要用到绑定指令 `ngBindUnsafeHtml` 或 `ngBindHtml`**，导致：
1. **语法更冗长**；
2. **还可能受到 HTML 注入攻击**。

**反面例子：`highlight` 过滤器**

```javascript
angular.module('highlight', [''])
  .filter('highlight', function(){
    return function(input, search) {
      if (search) {
        return input.replace(new RegExp(search, 'gi'), '<strong>$&</strong>');
      } else {
        return input;
      }
    };
  });
```

```html
<body ng-app="highlight" ng-init="phrase='The quick brown fox jumps over the lazy dog'">
    <input ng-model="search">
	<span ng-bind-html="phrase | highlight:search"></span>
</body>
```

> [!warning] 最该记住的一条 + 原文笔误
> **过滤器输出的 HTML 标记不能包含任何 AngularJS 指令，因为它们不会被求值。**
> 原因：过滤器的输出是**字符串**，直接塞进 DOM，**不会走 `$compile`**，所以里面的 `{{}}` / `ng-xxx` 都只是普通文本。
>
> 笔误：`angular.module('highlight', [''])` —— 依赖数组里是**一个空字符串 `''`**，这是无效模块名；而且用到 `ng-bind-html` **必须依赖 `ngSanitize`**（见 4.2.4），正确应是 `angular.module('highlight', ['ngSanitize'])`。

#### 4.11 过滤器中代价高昂的数据变换

**在模板中应用的过滤器，会被频繁求值。**

```javascript
angular.module('filterPerf', [])
 .filter('logUppercase', function(uppercaseFilter) {
	return function(input) {
		console.log(input);
		return uppercaseFilter(input);
	};
 });
```

```html
<input ng-model="name"> {{name|logUppercase}}
```

> [!warning] 性能结论（原文要点）
> **在每次点击时至少记录一次日志语句。过滤器被执行的非常频繁，因此最好能执行得快一些。**
> 机制解释：**脏检查** 每跑一轮 `$digest` 就要**重新求值一次全部表达式**，过滤器**不在"值没变就跳过"的保护范围内**（除非你自己缓存）。
> 实践建议：**重计算（排序、分组、格式化大集合）尽量放进控制器/服务，而不是写进模板过滤器。**

#### 4.12 不稳定的过滤器

##### 4.12.1 什么叫稳定过滤器

- 过滤器会被调用多次；**如果输入不变，过滤器的返回值也不变，这样的过滤器随参数稳定**。

##### 4.12.2 不稳定过滤器的灾难性后果

**反例：返回数组随机项的过滤器**

```javascript
...
var idx = Math.floor(Math.random() * inputArray.length);
return inputArray[idx];
..
```

```html
{{items|random}}
```

**实际结果**：控制台报错

```
Uncaught Error: 10 $digest() iterations reached. Aborting!
```

| 机制 | 说明 |
|---|---|
| 报错含义 | **一个表达式在每次求值产生了不同的结果** |
| AngularJS 的反应 | 发现后**重新求值，希望它能稳定化** |
| 放弃条件 | **重复 10 次后该过程被放弃**，**打印出最后的结果，并在控制台记录此错误** |

> [!info] 建议复习原书图表：第 4 章 - `$digest` 循环与 TTL（10 次迭代上限）
> 核心结论：**`$digest` 靠"反复求值直到结果不再变化"来收敛**，默认最多 **10 轮**（`TTL = 10`）；**不稳定过滤器会让这个过程永不收敛**，因此必须保证过滤器是**纯函数**（输入同 → 输出同）。

##### 4.12.3 解决方案

**在控制器中计算随机值，在渲染模板之前就准备好**：

```javascript
  .controller('RandomCtrl', function ($scope) {

    $scope.items = new Array(1000);
    for (var i=0; i<$scope.items.length; i++) {
      $scope.items[i] = i;
    }

    $scope.randomValue = Math.floor(Math.random() * $scope.items.length);
  });
```

- **随机值会在模板处理过程之前计算**，就能安全使用 `{{randomValue}}` 表达式输出准备好的值。

> [!question] 第 4 章自测
> 1. 四套"条件显示"指令集各是什么？哪些从 DOM 移除节点、哪些只改 CSS？
> 2. `ng-repeat` 的特殊变量有哪些？（**`$index`/`$first`/`$middle`/`$last`**）迭代对象属性时顺序怎么定？（**按属性名字母序，不可改**）
> 3. `ng-repeat-start` / `ng-repeat-end` 解决什么问题？
> 4. `ng-class` 的对象语法怎么用？
> 5. 为什么 `ng-click` 里不能写 `{{ }}`？
> 6. 内置过滤器分哪两类？数组变换类用于非数组会怎样？（**静默返回原对象**）
> 7. 计数时如何避免过滤器重复执行？（**中间变量 `filterBacklog=(...)`**）
> 8. `orderBy` 为什么要放在 `filter` 之后？
> 9. 自定义过滤器怎么注册？第一个参数是什么？
> 10. 在 JS 里获取过滤器的两种方式？
> 11. 为什么过滤器不该输出 HTML？"10 $digest() iterations reached" 是什么引起的？

---

### 第 5 章 创建高级表单

> [!abstract] 本章主线
> 表单是 AngularJS **双向绑定** 价值最大化的地方。全章围绕两个控制器对象展开：
> **`ngModelController`**（单个输入字段：值转换 `$formatters`/`$parsers`、状态 `$dirty`/`$valid`）
> **`ngFormController`**（整个表单：聚合所有子 `ngModelController` 的状态，并可嵌套）。
> 记忆锚点：**`ngModel` 不是"绑定值"这么简单，它是一个带转换管道和状态机的控制器。**

#### 5.1 AngularJS 表单与传统表单的比较

##### 5.1.1 传统 HTML 表单的痛点

- 在标准 HTML 表单中，**输入元素的值会在表单提交时发送到服务器**。
- **麻烦在于：你被用户输入的值限制了。**
- 例子：**日期输入域允许用户输入遵循格式的字符串，如 `"12 Mar 2013"`**；但在你的代码里，**也许值是一个 JS `Date` 对象更好**。通常**需要编写这类转换**。

##### 5.1.2 AngularJS 的解耦

**分工**：**让输入指令关心"如何显示输入值"**，**让 AngularJS 关心"如何根据输入值的变化更新模型"**。
**收益**：**可以自由地利用工作模型（比如通过控制器），而不用担心数据是如何被输入和显示的。**

```
Form<------------------------>Model---------->Server
			DataBinding					 ↑
									CONTROLLER
```

> [!info] 建议复习原书图表：第 5 章 - Form ⇄ Model → Server 数据流图
> 核心结论：**Controller 只面对 Model，不面对 Form**；Form 与 Model 之间是 **DataBinding**，Model 到 Server 由 Controller 发起。
> 这正是"**模型与视图解耦**"的落地形态——也因此控制器里**永远不需要读 DOM 拿表单值**。

**实现手段**：为了达到这种分离效果，**AngularJS 利用 `form` 和 `input` 指令来验证指令和控制器，以增强 HTML 表单效果**。
**这些指令和控制器覆盖了 HTML 表单的内置行为**（例如阻止默认提交，见 5.8）。

##### 5.1.3 介绍 `ngModel` 指令

| 绑定方式 | 单向 / 双向 | 说明 |
|---|---|---|
| **`{{ }}`** 或 **`ngBind`** | **单向** | 模型变 → 视图变；**改视图文本不会回写模型** |
| **`ngModel`** | **双向** | 输入框改值 → **模型立刻更新**，该更新也会在别处的单向绑定中可见 |

```html
<div>Hello <span ng-bind="name/></div>
<div>Hello <input ng-model="name"/></div>
```

> [!warning] 原文笔误
> 第一个 div 里 **`ng-bind="name/`** 少了右引号与 `">`，正确应为 `<span ng-bind="name"></span>`。

#### 5.2 创建用户信息表单

**完整示例（原文原样保留）**：

```html
<!doctype html>
<html ng-app >
<head>
  <meta charset="utf-8">
  <title>Chapter 8 - User Edit Form</title>
  <script>document.write("<base href=\"" + document.location + "\" />");</script>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.0.2/angular.js"></script>
  <link href="http://netdna.bootstrapcdn.com/twitter-bootstrap/2.1.1/css/bootstrap-combined.min.css" rel="stylesheet">
</head>
<body>
  <h1>User Info</h1>
  <label>E-mail</label>
  <input type="email" ng-model="user.email">
  <label>Last name</label>
  <input type="text" ng-model="user.lastName">
  <label>First name</label>
  <input type="text" ng-model="user.firstName">
  <label>Website</label>
  <input type="url" ng-model="user.website">
  <label>Description</label>
  <textarea ng-model="user.description"></textarea>
  <label>Password</label>
  <input type="password" ng-model="user.password">
  <label>Password (repeat)</label>
  <input type="password" ng-model="repeatPassword">
  <label>Roles</label>
  <label class="checkbox"><input type="checkbox" ng-model="user.admin"> Is Administrator</label>
  
  <pre ng-bind="user | json"></pre>
</body>
</html>
```

| 要点 | 说明 |
|---|---|
| 绑定目标 | **每个 input 元素的值绑定给当前作用域下 `user` 对象上的一个字段** |
| 控制器取值 | `$log($scope.user.userName);` |
| **值得注意** | **这里并没有使用 `form` 元素，也没有为任何 input 元素设置 `name` 或 `id` 属性** —— 纯 `ng-model` 就能工作 |

> [!warning] 原文不一致
> ① 控制器示例写 **`$scope.user.userName`**，但表单里**根本没有 `userName` 字段**（有 `firstName`/`lastName`），属原文笔误。
> ② 页面 `<title>` 写的是 **"Chapter 8 - User Edit Form"**，但本章是第 5 章 —— **原文此处沿用了另一版章节编号**（5.7 的 title 同样写 "Chapter 8 - repeated forms"）。**如实标注，不做推测性修正**。

#### 5.3 理解输入指令

- 在表单中**可以运用所有的标准 HTML 输入类型**。
- **输入指令与 `ngModel` 协同工作**，可以提供诸如**验证**或**模型绑定**这样的附加功能。
- **AngularJS input 指令用于检查 `type` 属性以辨认何种功能要被加到输入元素上**。

##### 5.3.1 添加所需验证

- **所有基本输入指令都支持 `required`（或 `ngRequired`）属性**。
- 为输入元素添加这一属性，**AngularJS 就知道 `ngModel` 的值不能是 `null`、`undefined` 或 `" "`（空字符串）**。

| 指令 | 说明 |
|---|---|
| `required` | 静态必填 |
| `ng-required` | **接收表达式**，可动态开关必填 |

##### 5.3.2 使用基于文本的输入（text、textarea、e-mail、URL、number）

| 类型 | 验证行为 |
|---|---|
| **`type="text"` / `textarea`** | **接受任何字符串作为值** |
| **`e-mail`、`URL` 等** | **有正则进行验证** |

> [!note] 模型与视图解耦的一大好处（原文重点）
> **除非输入有效的 e-mail 字符串，否则模型中的 e-mail 字段会一直为空** —— **模型将永远不会包含无效的 e-mail 地址**。
> 即：**脏数据根本进不了模型**，而不是"进去了再校验"。

**长度与正则约束**：

```html
<input type="password" ng-model="user.password
	ng-minlength="3" ng-maxlength="10"
	ng-pattern="...">
```

| 指令 | 作用 |
|---|---|
| **`ngMinLength`** | 指定文本的最小值长度 |
| **`ngMaxLength`** | 指定文本的最大长度 |
| **`ngPattern`** | 指定必须匹配的正则 |

> [!warning] 重要限制 + 原文笔误
> ① **这种验证特性不能阻止用户输入无效的字符串**——**输入指令只在字符串无效时清除模型上的字段**（视图照旧显示用户输入的垃圾，模型为空）。
> ② 示例代码 **`ng-model="user.password` 漏了右引号**，应为 `ng-model="user.password"`。
> ③ 原文把 e-mail 写作 **`e-mial`**（"如 e-mial、URL 等"），拼写有误。

##### 5.3.3 使用 checkbox 输入

**① 布尔绑定**：checkbox 表示布尔输入，**输入指令为 `ngModel` 指定的模型字段赋 `true` 或 `false`**。

```html
<input type="checkbox" ng-model="user.admin"/>
```

- **checkbox 选中 → `user.admin` 为 `true`，否则为 `false`**；反过来 **`user.admin` 为 `true` 时 checkbox 也会被勾选**。

**② 自定义真假值对应的字符串**：

```html
<input type="checkbox" ng-model="user.role" ng-true-value="admin" ng-false-value="basic">
```

- 例如可以在 `role` 字段中使用 **`admin`** 和 **`basic`** 而不用 `true`/`false`。

##### 5.3.4 radio 输入

**实现**：**把一组内的所有 radio 按钮绑定给同一模型字段**，**标准的 HTML `value` 属性用于指定当 radio 被选中时赋予模型字段的值**。

```html
<label><input type="radio" ng-model="user.sex" value="male">Male</label>
<label><input type="radio" ng-model="user.sex" value="femal">Femal</label>
```

> [!warning] 原文笔误
> `value="femal"` 与显示文本 `Femal` 都应为 **`female` / `Female`**（漏了 `e`）。

##### 5.3.5 使用 select 输入

**总述**：AngularJS 可以为下拉列表中的条目**指定静态 options**，或**指定作用域上的数组**。

###### 5.3.5.1 指定简单的字符串 options

```html
<select ng-model="sex">
	<option value="m" ng-selected="sex=='m'">Male</option>
	<option value="f" ng-selected="sex=='f'">Female</option>
</select>
```

> [!warning] 限制
> **因为 `value` 属性只能接受字符串，所以它绑定的值也只能是一个字符串。**

###### 5.3.5.2 利用 `ngOptions` 指令提供动态 options

- **如果想把 `select` 指令的值绑定给一个对象，而不是一个字符串，就要使用 `ngOptions`。**
- **`ngOptions` 使用"理解表达式"（comprehension expression）**。

**理解表达式由两部分组成**：

| 部分 | 说明 |
|---|---|
| **a. `dataSource` 表达式** | 描述 **options 的信息来源**，即**数组中的元素或对象的属性**。**对 dataSource 表达式中的每一个条目，都会生成一个 option** |
| **b. `optionBinding` 表达式** | 描述**可从每个数据源条目中解析出什么内容**，以及**这个条目如何与 option 绑定** |

###### 5.3.5.3 `ngOptions` 的典型示例

**① 数组数据源**：

```html
ng-options="user.email for user in users"
ng-options="getFullName(user) for user in users"
ng-options="user.email as getFullName(user)  for user in users"
ng-options="getFullName(user) group by user.sex for user in users"
```

| 表达式 | 效果 |
|---|---|
| `user.email for user in users` | **使用 `user.email` 作为 label** 选择**用户对象** |
| `getFullName(user) for user in users` | 使用**计算过的 label**（函数定义在作用域上）选择用户对象 |
| `user.email as getFullName(user) for user in users` | 选中时绑定 **`user.email`**（而非完整对象），label 用全名 |
| `getFullName(user) group by user.sex for user in users` | **按性别分组**选择用户对象 |

**② 对象数据源**：

```javascript
$scope.countriesByCode = {
	'AF': 'AFGHANISTAN',
	'AX': 'ALND ISKLAN',
	...
};
$scope.countriesByName = {
	'AFGHANISTAN': 'AF',
	'ALND ISKLAN': 'AX',
	...
};
```

```html
ng-options="code as name for (code, name) in countriesByCode"
ng-options="code as name for (name, code) in countriesByName"
```

| 表达式 | 效果 |
|---|---|
| `code as name for (code, name) in countriesByCode` | **通过国家名字选择国家代码**，并按**国家代码**排序 |
| `code as name for (name, code) in countriesByName` | 通过国家名字选择国家代码，并按**国家名字**排序 |

> [!warning] 原文数据疑似有误
> `'AF': 'AFGHANISTAN'` 正确；但 `'AX': 'ALND ISKLAN'` —— **AX（奥兰群岛）通常对应 "ÅLAND ISLANDS"**，原文 `ALND ISKLAN` 明显是 OCR/转写错误。**如实标注，不擅自改正数据**。

###### 5.3.5.4 理解 `dataSource` 表达式

| 数据源类型 | 行为 |
|---|---|
| **数组** | `arrayExpression` 用于此数组；指令**迭代数组中每一个条目**，**把当前条目赋值给 value 变量**。**options 显示顺序与数组中条目顺序一致** |
| **对象** | `objExpression` 用于此对象；指令**迭代对象的每一个属性**，**把属性的值赋给 value 变量、属性的键赋给 key 变量**。**options 顺序会按照对应 key 的字母顺序排序** |

> [!note] 与 4.4.3 呼应
> `ng-repeat` 迭代对象属性时也是**按 key 字母序**（不可控），`ngOptions` 同理——两条规则一致。

###### 5.3.5.5 理解 `optionBinding` 表达式

- `optionBinding` 表达式定义了**如何获取每个 option 的 label 和值**，以及**如何将由 dataSource 表达式提供的条目生成的 options 分组**。
- **此表达式可以利用所有的 AngularJS 表达式语法，包括过滤器。**
- **通用语法**：

```
value as label group by grouping
```

| 规则 | 说明 |
|---|---|
| 没提供 `value` 表达式 | **option 被选中时，其数据源的数据条目自身会被用作赋给模型的值** |
| 提供了分组表达式 | **直接使用组名作为赋给模型的值** |

> [!warning] 原文笔误
> 原文写的是 **`dataSoruce` 表达式**（字母顺序颠倒），应为 **`dataSource`**。

###### 5.3.5.6 `select` 指令与空的 options

| 要点 | 说明 |
|---|---|
| 自动空 option | **当绑定的模型值没有匹配 options 列表中的任何值时，`select` 指令会在 options 列表顶端显示一个空的 option** |
| 选中它的后果 | **如果用户手动选择了空的 option，模型的值会被设为 `null`** |
| 自定义空 option | **可通过为 `select` 添加一个 `option` 子元素来定义** |

```html
<select ng-model="sex" ng-options="...">
	<option value="">--No selection--</option>
</select>
```

- **自己定义的空 option 会一直显示。**

###### 5.3.5.7 理解 `select` 和对象判等（**易错**）

> [!warning] 核心机制
> **`select` 指令借助对象判等操作符（`===`）将对象的值与 option 的值进行匹配。**
> **这意味着：如果 option 的值是对象而非简单值，那么必须使用"实际指向 option 值的引用"来与模型值比较，否则 `select` 会认为对象不同而不能匹配。**

```javascript
var app = angular.module('myApp', []);

app.controller('MainCtrl', function($scope) {
  $scope.sourceList = [
    {'id': '10005', 'name': "Anne"},
    {'id': '10006', 'name': "Brian"},
    {'id': '10007', 'name': "Charlie"}
  ];

  $scope.selectedItemSimilar = {'id': '10005', 'name': "Anne"};
  $scope.selectedItemExact = $scope.sourceList[0];
});
```

```html
<body ng-controller="MainCtrl">

  <label>Selected Item is exactly the same object at the first option</label>
  <select ng-model="selectedItemExact" ng-options="item.name for item in sourceList"></select> {{selectedItemExact}}

  <label>Selected Item looks the same as the first option but has a different identity</label>
  <select ng-model="selectedItemSimilar" ng-options="item.name for item in sourceList"></select> {{selectedItemSimilar}}
  
</body>
```

| 变量 | 与 `sourceList[0]` 的关系 | 结果 |
|---|---|---|
| **`selectedItemExact`** | **就是 `sourceList[0]` 的引用** | **正确选中第一项** |
| **`selectedItemSimilar`** | **字段值完全相同的另一个对象** | **不会被选中**（`===` 判等失败） |

> [!note] 实战对策
> 后端返回的对象**不可能**与前端 options 里的对象是同一个引用。
> 解法：**用 `track by`**（1.x 后期）/ 或 **绑定 id 而非对象**（`item.id as item.name for item in sourceList`），然后在提交时按 id 回查。

###### 5.3.5.8 选择多个 options

- **只需为 `select` 指令加入 `multiple` 属性即可**。
- **绑定到此指令的 `ng-model` 就成为数组**，包括**指向每个被选择的 option 值的引用**。
- **也可以使用 `ngMultiple` 指令**，该指令**接收一个表达式，以决定是否多选**。

##### 5.3.6 运用传统的 HTML hidden input 字段

**① 立场**：**在 AngularJS 中，所有模型数据都存储在作用域上，几乎没有对 hidden input 字段的需求。因此 AngularJS 没有 hidden input 指令。**

**② 一般只在两种情况下需要 hidden input**：

1. **嵌入来自服务器的值**；
2. **提交传统的 HTML 表单**。

###### 5.3.6.1 嵌入来自服务器的值

- 如果使用**服务器端模板引擎**创建 HTML 并通过模板从服务器传递数据给 AngularJS，那么**只要在 HTML 中加入由服务器生成的 `ng-init` 指令就行**，此指令**会在作用域上添加值**。

```html
<form ng-init=>>user.hash='123456'>>>
```

- 服务器发送的 HTML 包括一个 `form` 元素，其中包含 `ng-init` 指令，**该指令会在 form 的作用域上初始化 `user` 和 `hash`**。

> [!warning] 原文乱码（如实标注）
> 上面这行 **`ng-init=>>user.hash='123456'>>>` 明显是抽取/转写乱码**，正确的写法应是类似：
> ```html
> <form ng-init="user.hash='123456'">
> ```
> **此处原文不可信，未做补写**，只按原文照录。另外注意：用 `ng-init` 传服务端数据是**不推荐**的做法（更好的方式是 `$http` 拉取或内联 JSON + `constant`）。

#### 5.4 详解 `ngModel` 数据绑定

##### 5.4.1 理解 `ngModelController`

**每个 `ngModel` 指令都会创建 `ngModelController` 的一个实例，该控制器对 input 元素上的所有指令都有效。**

```
	text input directive						ng-required directive
			 |														  |
  |-------|-------|											  |
<input type="text" ng-model="myField" ng-required/>
			↓								|							↓	
			↓						 data binding				↓	
			↓								↓							↓
			↓							create						↓
			↓								↓							↓
			↓---use----> ngModel Controller<--use-↓
```

| 职责 | 说明 |
|---|---|
| 数据绑定 | 负责管理**存储在模型（由 `ngModel` 指定）中的值**与 **input 元素显示值**之间的数据绑定 |
| 有效性 | **追踪视图上的值是否有效** |
| 修改状态 | **追踪值是否已经被 input 元素修改** |

> [!info] 建议复习原书图表：第 5 章 - input 指令与 `ngModelController` 的关系图
> 核心结论：**`ng-model` 与 `ng-required` 这类指令并不直接互相通信**，它们都**通过共享的 `ngModelController` 协作**（一个 create，其余 use）。这是"**同元素多指令共享控制器**"的经典范式，第 8、9 章 `require: 'ngModel'` 就是这套机制。

##### 5.4.2 在模型与视图之间转换值

**在每次更新数据绑定的时候，`ngModelController` 都会应用它的转换管道。**

```
										ngModel Controller
						|				formatters				  |
Model----------|------->!==null   Date.toString--|--->    View
Date Object<---|-------Date.parse   !== ""	<---|---Date String
						|			Parsers						  |
```

| 管道 | 方向 | 说明 |
|---|---|---|
| **`$formatters`** | **模型 → 视图** | 处理从模型到视图的转换 |
| **`$parsers`** | **视图 → 模型** | 处理从视图到模型的转换 |

- **input 元素上的每个指令都可以添加它们自己的 formatters 和 parsers 到此管道，以定制数据绑定行为。**
- 图中具体例子：**`!=null` 和 `Date.toString` 用于 date 指令解析和格式化数据**；**`Date.parse` 和 `!== ""` 用于 required 指令检查是否缺失**。

> [!note] 自定义校验挂在哪？（第 9 章的伏笔）
> 想加自定义校验规则，就是**往 `$parsers` 数组里 `unshift` 一个函数**（返回 `undefined` 即判为无效），或往 `$formatters` 里加格式化函数。这是 `ngModelController` 最重要的扩展点。

> [!warning] 原文笔误
> 原文写"上述 **formmter** 中" —— 应为 **formatter**（拼写错误）。

##### 5.4.3 追踪值是否变化（pristine / dirty）

| 状态 | 时机 | CSS 类 |
|---|---|---|
| **纯净（pristine）** | **首次初始化时**，即**没有被修改** | **`ng-pristine`** |
| **脏（dirty）** | **视图改变时**（例如在输入框中键入值） | **`ng-dirty`**（**替换掉 `ng-pristine`**） |

```css
.ng-pristine {border:solid black 1px;}
.ng-dirty {border:solid black 3px;}
```

- **通过为这些 CSS 提供样式，就能基于用户是否输入或修改数据来改变输入元素的外观**（示例：用户输入值后让边框更粗）。

##### 5.4.4 跟踪 input 字段有效性（valid / invalid）

- **input 元素上的指令也能将值的 valid 或 invalid 状态通知给 `ngModelController`**，**这通常通过加入转换管道的挂钩来完成**（**它是检查值而不是转换**）。
- **`ngModelController` 跟踪值是否有效，并相应应用 `ng-valid` 或 `ng-invalid` CSS 类。**

```css
.ng-pristine .ng-valid {border:solid green 1px;}
.ng-dirty .ng-invalid {border:solid red 1px;}
```

> [!warning] 原文笔误
> 原文写的是 **`ng-invailid`**（应为 **`ng-invalid`**，`invalid` 的字母顺序被打乱）。

> [!note] 状态类汇总表（复习用，结合 5.4.3 / 5.4.4 / 5.5）
> | 类 | 含义 | 挂在哪 |
> |---|---|---|
> | `ng-pristine` | 用户还没动过 | input / form |
> | `ng-dirty` | 用户改过了 | input / form |
> | `ng-valid` | 当前值通过所有校验 | input / form |
> | `ng-invalid` | 当前值未通过校验 | input / form |

#### 5.5 校验 AngularJS 表单

##### 5.5.1 理解 `ngFormController`

| 要点 | 说明 |
|---|---|
| 创建 | **每个 `form`（或 `ngForm`）指令都创建 `ngFormController` 的一个实例** |
| 职责 | **管理表单的 valid/invalid、pristine/dirty 状态** |
| 协作 | **与 `ngModelController` 协同工作，可以跟踪表单中的每个 `ngModel` 表单** |
| **注册机制** | **当 `ngModelController` 被创建时，它将自己注册给其父元素列表中最近的 `ngFormController`。** 这样 `ngFormController` 就了解它应该追踪哪些输入指令 |

##### 5.5.2 运用 `name` 属性将表单附加到作用域上

- **可以给表单命名，以使 `ngFormController` 出现在本地作用域上。**
- **表单中任何有名字的输入元素也会有它们的 `ngModelController` 对象，其作为属性会被附加到 `ngFormController` 对象。**

```
	HTML											Scope											Controller
<form name="form1">		model1, model2, ...								ngFormController
										form1: {
											$valid, $invalid,
											$pristine, $dirty,
											...
										
<input name="field1"	  field1: {													ngModelController
	ng-model="model1"        $valid, $invalid,
/>										   $pristine, $dirty,
									  },
<input name="field2"	  field2: {													ngModelController
	ng-model="model2"        $valid, $invalid,
/>										   $pristine, $dirty,
									  },
									  }
```

> [!note] 访问路径（必背）
> 表单名 `form1` → 作用域上的 `$scope.form1`（`ngFormController`）；
> 字段 `name="field1"` → `$scope.form1.field1`（`ngModelController`）；
> 状态：`$scope.form1.field1.$valid` / `.$invalid` / `.$pristine` / `.$dirty` / `.$error`。
> **没有 `name` 属性的输入字段不会挂到 form 控制器上**——这是 5.2 的示例能跑但没法做校验的原因。

##### 5.5.3 为用户信息表单增加动态行为

**① 目标**：**根据表单字段的状态，相应改变表单中按钮的状态。**
**② 手段**：**作用域上的 `ngFormController` 和 `ngModelController` 对象可以用编程的方式与表单状态协作**，**使用像 `$invalid` 和 `$dirty` 这样的值来改变用户可见信息与可操作的组件**。

**完整示例（原文原样保留）**：

```html
  <form name="userInfoForm">
  <div class="control-group" ng-class="getCssClasses(userInfoForm.email)">
    <label>E-mail</label>
    <input type="email" ng-model="user.email" name="email" required>
    <span ng-show="showError(userInfoForm.email, 'email')" class="help-inline">You must enter a valid email</span>
    <span ng-show="showError(userInfoForm.email, 'required')" class="help-inline">This field is required</span>
  </div>
  <label>Last name</label>
  <input type="text" ng-model="user.lastName" name="lastName" required>
  <label>First name</label>
  <input type="text" ng-model="user.firstName" name="firstName" required>
  <label>Website</label>
  <input type="url" ng-model="user.website" name="website">
  <label>Description</label>
  <textarea ng-model="user.description" name="description"></textarea>
  <label>Password</label>
  <input type="password" ng-model="user.password" name="password" required>
  <label>Password (repeat)</label>
  <input type="password" ng-model="repeatPassword" name="repeatPassword" required>
  <label>Roles</label>
  <label class="checkbox"><input type="checkbox" ng-model="user.admin" name="admin"> Is Administrator</label>
  <button ng-click="save()" ng-disabled="!canSave()">Save</button>
  </form>
```

```javascript
var app = angular.module('myApp', []);

app.controller('MainCtrl', function($scope) {
  $scope.toJSON = function(obj) {
    return JSON.stringify(obj, null, 2);
  };
  
  $scope.getCssClasses = function(ngModelContoller) {
    return {
      error: ngModelContoller.$invalid && ngModelContoller.$dirty,
      success: ngModelContoller.$valid && ngModelContoller.$dirty
    };
  };
  
  $scope.showError = function(ngModelController, error) {
    return ngModelController.$error[error];
  };
});
```

| 机制 | 说明 |
|---|---|
| `ng-class` 更新 | **更新包含 label、输入和帮助文本的 div 上的 CSS 类**；调用 `getCssClasses()` 并**传送对象和错误名作为参数** |
| 参数是什么 | **对象参数实际上是 `ngModelController`**，它被暴露给 `ngFormController`，后者又被暴露在 `scope.userInForm.email` 作用域上 |
| `getCssClasses()` 返回 | **一个对象，键是 CSS 类名，值为 true 时该类被添加** |
| 规则 | **模型是 dirty 且 invalid → `error`；dirty 且 valid → `success`**（**注意两个类都要求 `$dirty`**，pristine 时不给任何提示） |
| `showError(ctrl, error)` | **`ngModelController.$error[error]`** —— 按**错误类型名**取布尔值 |

> [!warning] 原文笔误与不一致（本节点密集）
> ① 形参名 **`ngModelContoller`** 拼写有误（应为 `ngModelController`，少了第二个 `l`）；同一个函数体内前后用法一致，不影响运行，但**与 5.5.3 后面 `showError` 的形参名不一致**。
> ② 正文说表单暴露在 **`scope.userInForm.email`**，但模板里 `<form name="userInfoForm">`、控制器里也用 **`$scope.userInfoForm`**（见 5.9）——**`userInForm` 是笔误**。
> ③ 原文"**ng-class 指令讲更新**"应为"**将**更新"。
> ④ **复用要点**：`error`/`success` 这组 CSS 类名是 **Bootstrap 2.x** 的表单校验类，不是 AngularJS 定义的。

##### 5.5.4 让保存按钮无效

```html
  <button ng-click="save()" ng-disabled="!canSave()">Save</button>
```

- **`ng-disabled` 指令，当其表达式求值为真时，按钮无效。**
- 完整判定见 5.9 的 `canSave()`：**`$scope.userInfoForm.$valid && !angular.equals($scope.user, original)`**（**表单有效 且 相对原始值有改动**）。

#### 5.6 在其他表单中嵌套表单

##### 5.6.1 嵌套规则

- **不像标准 HTML 表单，AngularJS 的表单可以嵌套**，使用 **`ngForm` 指令**。
- **每个提供了名字的表单都会被添加到它们的父表单**；**如果没有父表单，则会直接被加入到作用域上**。

##### 5.6.2 将子表单作为可重用组件

> [!note] 价值
> **嵌套表单的行为像复合字段**：**它基于包含的字段暴露自己的验证信息**，这样的表单**可作为子表单复用在更大的容器表单中**。

**完整示例（原文原样保留）**：

```html
<body>
<script type="text/ng-template" id="password-form">
  <ng-form name="passwordForm">
    <div ng-show="user.password != user.password2">Passwords do not match</div>
    <label>Password</label><input ng-model="user.password" type="password" required>
    <label>Confirm Password</label><input ng-model="user.password2" type="password" required>
  </ng-form>
</script>

<form name="form1" novalidate>
  <legend>User Form</legend>
  <label>Name</label><input ng-model="user.name" required>
  <ng-include src="'password-form'"></ng-include>
</form>

</body>
```

| 步骤 | 说明 |
|---|---|
| ① 定义子模板 | **在子模板中定义子表单（`<ng-form name="passwordForm">`），存放在同文件的 `<script type="text/ng-template">` 块中** |
| ② 包含 | **容器表单 `form1` 使用 `ng-include` 指令包含子表单** |
| ③ 校验 | 子表单用 **`user.password != user.password2`** 直接比较两次输入 |

> [!warning] 两个要注意的点
> ① **`novalidate`**：加在 `<form>` 上用于**关闭浏览器原生校验气泡**，否则 AngularJS 的校验与 HTML5 原生校验会打架。
> ② **作用域**：`ng-include` 会创建新作用域（见 4.3.5 ②），但这里绑定的都是 **`user.xxx`（带点）**，所以**不会踩 1.4.3 的原型遮蔽坑**——这是"always have a dot"的又一次实践验证。

#### 5.7 重复子表单

**场景**：**基于模型的数据，有时在表单中有些字段需要一定次数的重复**；**当想要在单个表单中显示一对多的数据关系时，这种情况相当普遍**（例：0 到多个网站 URL）。

```html
<!doctype html>
<html ng-app="myApp" >
<head>
  <meta charset="utf-8">
  <title>Chapter 8 - repeated forms</title>
  <script>document.write("<base href=\"" + document.location + "\" />");</script>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.0.2/angular.js"></script>
  <link href="http://netdna.bootstrapcdn.com/twitter-bootstrap/2.1.1/css/bootstrap-combined.min.css" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
  <script src="app.js"></script>
</head>
<body ng-controller="MainCtrl">
  <h1>User Info</h1>
  <label>Websites</label>
  <div class="input-append" ng-repeat="website in user.websites">
    <input type="url" ng-model="website.url">
	<button class="btn" ng-click="remove($index)">X</button>
  </div>
  <button class="btn btn-small" ng-click="add()">Add Website</button>

  <pre ng-bind="user | json"></pre>
</body>
</html>
```

```javascript
var app = angular.module('myApp', []);

app.controller('MainCtrl', function($scope) {
  $scope.user = {
    websites: [
      {url: 'http://www.bloggs.com'},
      {url: 'http://www.jo-b.com'}
    ]
  };
  
  $scope.remove = function(index) {
    $scope.user.websites.splice(index, 1);
  };
  
  $scope.add = function() {
    $scope.user.websites.push({ url: ''});
  };
  
});
```

| 操作 | 实现 | 关键点 |
|---|---|---|
| **删除一项** | `ng-click="remove($index)"` → `splice(index, 1)` | 用 **`$index`** 特殊变量（见 4.4.2） |
| **新增一项** | `ng-click="add()"` → `push({url: ''})` | **直接操作模型数组**，`ng-repeat` 自动补 DOM |
| **双向绑定** | `ng-model="website.url"` | 绑定到 `ng-repeat` **子作用域上的 `website` 对象的属性**——**有点，所以不会遮蔽** |

> [!warning] 原文不一致
> ① `<title>` 又是 **"Chapter 8 - repeated forms"**，与第 5 章不符（同 5.2 的问题，如实标注）。
> ② 5.9 的 `$scope.user` 里 `websites` 是**对象** `{url: 'www.bloggs.com'}`，而 5.7 里是**数组** `[{url:...}]` —— **同一模型在两个示例中形态不一致**，属原文矛盾。

#### 5.8 处理传统的 HTML 表单提交

##### 5.8.1 直接向服务器提交表单

```html
<form method="get" action="...">
	<input name="q">
</form>
```

- **在 AngularJS 中，如果表单包含 `action` 属性，表单就会向 `action` 所定义的 URL 进行正常（传统）提交。**

##### 5.8.2 处理表单提交事件

- **如果没包含 `action`，则假定我们想要在客户端处理提交事件**，**通过在作用域上调用一个函数实现**。
- **此时 AngularJS 将阻止表单对服务器的直接提交**（呼应 5.1.2"覆盖了 HTML 表单的内置行为"）。

> [!warning] 不要重复提交（原文明确警告）
> **可以利用 button 上的 `ngClick` 指令，或 form 上的 `ngSubmit` 指令，来触发客户端函数，但不应该重复使用它们两个，会造成双重提交。**

##### 5.8.3 使用 `ngSubmit` 处理表单提交

```html
<form ng-submit="showAlert(q)">
	<input ng-model="q">
</form>
```

| 要点 | 说明 |
|---|---|
| 用法 | **`ngSubmit` 需要提供一个表达式，它会在表单被提交时求值** |
| 触发时机 | **用户在表单输入之一按下 Enter 键，或点击按钮** |
| **适用限制** | **`ngSubmit` 应只用于仅有一个输入和不多于一个按钮的表单** |

##### 5.8.4 使用 `ngClick` 处理表单提交

```html
<form >
	<input ng-model="q">
	<button ng-click="showAlert(q)">...</button>
</form>
```

- **要在 `button` 或 `input[type=submit]` 上应用 `ngClick`**，提供**一个表达式，它将在按钮点击时求值**。

> [!note] 二者取舍
> | | `ngSubmit` | `ngClick`（在 button 上） |
> |---|---|---|
> | 响应 Enter 键 | **是** | 否 |
> | 多输入/多按钮 | **不适合** | 适合 |
> | 典型场景 | 搜索框这类单输入表单 | 复杂表单的保存按钮 |

#### 5.9 重置用户信息表单

**目标**：**取消做出的改变并重设表单到它的初始状态**，做法是**保存原始模型的一份拷贝**，这样就能抹掉用户做出的任何改变。

**模板**：

```html
<form name="userInForm">
...
<button ng-click="revert()" ng-disabled="!canRevert()"> .. </button>
</form>
```

**控制器（原文原样保留）**：

```javascript
var app = angular.module('myApp', []);

app.controller('MainCtrl', function($scope) {
  // This method is here so that we can display the full JSON of the passed in object
  // The built in json filter removes anythign starting with a $ so you don't get to see the
  // $dirty, $pristine, etc flags
  $scope.toJSON = function(obj) {
    return JSON.stringify(obj, null, 2);
  };

  // 从服务端初始化用户信息
  $scope.user = {
    email: 'jo@bloggs.com',
    firstName: 'Jo',
    lastName: 'Bloggs',
    websites: {
      url: 'www.bloggs.com'
    },
    description: 'Jo is a real team worker',
    password: 'xxx',
    admin: true
  };
  $scope.passwordRepeat = $scope.user.password;

  // 做一个用户的拷贝
  var original = angular.copy($scope.user);
  
  // 重置，将原始模型拷贝回工作中的user模型，并将表单设置为纯净状态，这样所有ng-dirty css类都重置
  $scope.revert = function() {
    $scope.user = angular.copy(original);
    $scope.passwordRepeat = $scope.user.password;
    $scope.userInfoForm.$setPristine();   // Requires >= v1.1.1
  };
  
  $scope.canRevert = function() {
    return !angular.equals($scope.user, original);
  };

  $scope.canSave = function() {
    return $scope.userInfoForm.$valid && !angular.equals($scope.user, original);
  };
  
});
```

| 要点 | 说明 |
|---|---|
| **深拷贝** | **`var original = angular.copy($scope.user);`** —— 必须是**深拷贝**，否则原始值会随模型一起被改 |
| **重置** | **`$scope.user = angular.copy(original);`** + **`$scope.userInfoForm.$setPristine();`** |
| **`$setPristine()`** | **把表单设为纯净状态，这样所有 `ng-dirty` CSS 类都重置**；注释标明 **Requires >= v1.1.1** |
| **能否重置按钮** | **`!angular.equals($scope.user, original)`** —— 用**深比较**判断有无改动 |
| **能否保存** | **`$scope.userInfoForm.$valid && !angular.equals($scope.user, original)`** —— **表单有效 且 有改动** |
| **为什么自己写 `toJSON`** | **内置的 `json` 过滤器会移除任何以 `$` 开头的属性**，所以看不到 `$dirty`/`$pristine` 等标志（呼应 3.1.3"以 `$` 开头被视为私有"） |

> [!warning] 原文矛盾（本章最明确的一处内部不一致，务必标注）
> **模板里 `<form name="userInForm">`，但控制器里用的是 `$scope.userInfoForm.$setPristine()` 和 `$scope.userInfoForm.$valid`。**
> 两者**名字不同**（`userInForm` vs `userInfoForm`），**照抄必然报错**（`Cannot read property '$setPristine' of undefined`）。
> 5.5.3 的模板用的是 `userInfoForm`，所以 **`userInForm` 是笔误**。**不替它圆过去，如实记录。**
> 另：注释里 **`anythign`** 拼写有误（应为 `anything`）。

> [!question] 第 5 章自测
> 1. `ngBind` 与 `ngModel` 的绑定方向差别？
> 2. `required` 与 `ng-required` 的区别？`required` 禁止哪三种值？（**`null`/`undefined`/空字符串**）
> 3. 输入无效时，视图和模型各是什么状态？（**视图照旧显示，模型字段被清空**）
> 4. checkbox 怎么绑定非布尔值？（**`ng-true-value` / `ng-false-value`**）
> 5. `ngOptions` 的理解表达式通用语法？（**`value as label group by grouping`**）
> 6. 为什么"值相同但引用不同"的对象在 select 里选不中？（**`===` 判等**）
> 7. `$formatters` 和 `$parsers` 各管哪个方向？
> 8. 四个状态 CSS 类是什么？（**`ng-pristine`/`ng-dirty`/`ng-valid`/`ng-invalid`**）
> 9. 表单和字段的控制器怎么挂到作用域上？（**靠 `name` 属性**）
> 10. `ngSubmit` 和 button 上的 `ngClick` 能不能同时用？为什么？
> 11. 重置表单要调哪个方法把状态清回 pristine？（**`$setPristine()`，需 >= v1.1.1**）

---

### 第 6 章 导航

> [!abstract] 本章主线
> 单页应用（SPA）的导航 = **在不重新加载页面的前提下改变 URL 并驱动视图**。
> 三层递进：**URL 方案（hashbang vs HTML5 history API）** → **`$location` 服务（统一抽象）** → **`$route` / `$routeProvider`（路由表 + `ng-view`）**。
> 章末讲 `$route` 的两个硬局限（**只有一个 `ng-view`、不支持嵌套路由**），这也是社区转向 **`ui-router`** 的直接原因。

#### 6.1 单页 Web 应用的 URL

**问题**：**一些重度依赖 Ajax 的应用，地址栏往往只能看到一个 URL（加载应用的首页）**，之后都是通过 **HTTP 交互 XHR** 实现，**而浏览器地址不会有任何变化**。

##### 6.1.1 HTML5 之前的 Hashbang URL

**技巧**：**修改 URL 地址中 `#` 符号之后的部分，而不会触发当前页面重新加载。这部分称为 URL 片段。**

| 要点 | 说明 |
|---|---|
| 历史堆栈 | **通过修改 URL 片段，可以将新的元素加入浏览器的 history 堆栈**，而**前进/后退按钮正好依赖浏览器的 history 堆栈**；**只要保证 history 记录正确，这些导航按钮就有用** |
| 不重载 | **改变井号后面的参数不会触发页面的重新加载，但是会留下一个历史记录** |
| 不发给服务器 | **井号后面的数据不会发送到 HTTP 请求中** |
| 原本含义 | **井号在 URL 中指定的是页面中的一个位置** |

**例子（原文三元组）**：

| 原始 URL | 用途 |
|---|---|
| `/admin/users/list` | 显示用户列表 |
| `/admin/users/new` | 显示新增用户表单 |
| `/admin/users/[userId]` | 显示编辑用户表单，用户 ID 等于 `[userId]` |

**改造后**：

```
http://myhost.com/#/admin/users/list
http://myhost.com/#/admin/users/new
http://myhost.com/#/admin/users/[userId]
```

| 要点 | 说明 |
|---|---|
| 效果 | **可以修改地址栏的 URL 而不需要重新刷新页面**；**浏览器会选取 `#` 后面的差异部分供前进后退按钮使用**；**同时它不会发起任何请求到服务器** |
| **还差什么** | **仅修改 URL 格式还不够，还需要 JS 监控 URL 片段的变化，并相应更新客户端状态** —— 这正是 `$location` + `$route` 要做的 |
| 术语 | **指向单页 Web 应用内部功能的 URL 部分一般称为 "hashbang URL"** |

##### 6.1.2 HTML5 和 history API

| 要点 | 说明 |
|---|---|
| 动因 | **上述方法使 URL 变得太长**，HTML5 规范的 **history API** 可以解决同样的问题 |
| 机制 | **可以模拟访问网页而不是真正向服务器发送请求**；使用新的 **`history.pushState`** 方法，**可以把这些完整而直观的 URL 推送到浏览器的 history 堆栈** |
| 收益 | **在单页 Web 中应用直观的 URL（不带 `#` 技巧）**，**用户也可以收藏 URL、使用前进后退按钮** |

```
http://http://myhost.com/admin/users/list
```

> [!warning] 原文笔误与重要限制
> ① 示例 URL 写成 **`http://http://myhost.com/...`** —— 重复的协议头，属原文笔误。
> ② 原文"浏览器还是会向服务 **qui** 发送请求" —— **`qui` 为乱码**，应为**服务器**。
> ③ **关键限制（原文要点）：如果这些 URL 直接在浏览器中输入，浏览器还是会向服务器发送请求** —— 因此 HTML5 模式**必须**有服务端配合（见 6.2.3.2）。

#### 6.2 使用 `$location` 服务

**定位**：**AngularJS 的 `$location` 服务为 URL 提供一个抽象层，让开发者可以使用统一的 API，而不关心所使用的浏览器、以及 hashbang 与 HTML5 之间的区别。**

##### 6.2.1 理解 `$location` 服务 API 与 URL 关系

**假设 URL**：`/admin/users/list？active=true#bottom`
**语义**：在后台管理面板**列出所有活跃的用户**，并将**屏幕滚到最下方**。

| 模式 | 完整 URL |
|---|---|
| **hashbang** | `http://myhost.com/#/admin/users/list？active=true#bottom` |
| **HTML5** | `http://myhost.com/admin/users/list？active=true#bottom` |

**无论哪种方式，`$location` 服务的 API 都会把差异屏蔽掉，提供统一的 API**：

| API | 返回值 |
|---|---|
| `$location.url()` | `/admin/users/list？active=true#bottom` |
| `$location.path()` | `/admin/users/list` |
| `$location.search()` | `{active:true}` |
| `$location.hash()` | `Bottom` |

- **都可以通过它们设置和获取 URL 部分的值**：如**用 `$location.path()` 获取 URL 片段的值**，也可以**用 `$location.path('top')` 设置它**。
- **还有其他方法访问 URL 的任何部分**（**协议、主机、端口、绝对地址**）——**这些都是只读的**。

> [!warning] 原文笔误
> 表格里写成了 **`$locaton.serach()`** —— 应为 **`$location.search()`**（`locaton` 漏 `i`、`serach` 字母颠倒）。**这是两个不同的错字叠在一起**。

##### 6.2.2 哈希、页面内导航和 `$anchorScroll`

**冲突来源**：**一般 `#` 之后的 URL 是用来定位的，现在被单页 Web 应用用来导航，就会产生冲突。**

- 在 **hashbang 方式**下，URL 将**包含两个 `#` 符号**：

```
http://myhost.com/myapp#/admin/users/list?active=true#bottom
```

- **浏览器无法识别第二个 `#` 来进行页面内定位**（`bottom` 代表底部）→ **需要使用 AngularJS 提供帮助，这就是 `$anchorScroll` 服务的用武之地**。

| 要点 | 说明 |
|---|---|
| **默认行为** | **`$anchorScroll` 服务会监控 URL 片段。一旦检测到有需要用于页内定位的哈希，它就会滚动到相应的位置** |
| **手动控制** | 可通过 **`$anchorScrollProvider`** 服务的 **`disableAutoScrolling()`** 禁用 URL 片段监测 |

```javascript
angular.module('myModule', []).config(function ($anchorScrollProvider) {
	$anchorScrollProvider.disableAutoScrolling();
});
```

**完整示例（原文原样保留）**：

```html
<!doctype html>
<html ng-app="myModule">
<head>
    <meta charset="utf-8">
    <script src="angular.min.js"></script>
    <script>
        angular.module('myModule', []).config(function ($anchorScrollProvider) {
            $anchorScrollProvider.disableAutoScrolling();
        });
    </script>
</head>
<body>
<div>
    <span id="top">Top of the text. <a href="#bottom">Go to bottom</a></span>
		<p>...</p>
		<p>...</p>
		<p>...</p>
    <span id="bottom">Bottom of the text. <a href="#top">Go to top</a></span>
</div>
</body>
</html>
```

- **当点击 "Go to bottom" 时，会自动到页面底部**；同理点击 "Go to top" 会到页面顶部。

> [!warning] 原文笔误
> 正文小标题写的是 **`$anchorScrollProvier`**（应为 **`$anchorScrollProvider`**，漏了 `d`）。

##### 6.2.3 配置 HTML5 方式的 URL

**前提**：**AngularJS 的 URL 会默认使用 hashbang 方式**；想要使用直观的 HTML5 方式，**需要修改 AngularJS 的默认配置，以及让服务端也支持可收藏的 URL 格式**。

###### 6.2.3.1 客户端

```javascript
angular.module('location', []).config(function ($anchorScrollProvider) {
	$anchorScrollProvider.html5Mode(true);
});
```

> [!warning] 原文代码错误（照实标注，别照抄）
> ① 要开启 HTML5 模式，**注入的必须是 `$locationProvider`**，而这里写的是 **`$anchorScrollProvider`** —— **`$anchorScrollProvider` 上根本没有 `html5Mode()` 方法**。
> ② 正确写法应是：
> ```javascript
> angular.module('location', []).config(function ($locationProvider) {
> 	$locationProvider.html5Mode(true);
> });
> ```
> ③ 另外正文写的是 **`$locationProvier`**（漏 `d`），是第三处拼写问题。

###### 6.2.3.2 服务端

**为了让 HTML5 模式正常使用，还需要服务端支持**：**当浏览器访问深层链接时，服务端要能重定向到单页 Web 应用的起始页面（包含 `ng-app` 指令）**。

**为什么需要重定向（原文例子）**：

1. 用户收藏的 URL（HTML5 模式）指向某个项目的待办事项列表：
   ```
   http://host.com/projects/50547faee4b023b611/productbacklog
   ```
2. **浏览器认为这是一个正常的 URL，并向服务端发送请求**；
3. **但这个 URL 只在单页 Web 页面的客户端有效**，**服务器根本没有 `projects/50547faee4b023b611/productbacklog` 这个静态页面，也无法动态生成**；
4. **只能重定向到起始页面，让客户端重新加载 AngularJS 应用**；
5. **之后 `$location` 服务会获取浏览器地址栏的 URL，这样客户端就可以进行处理了**。

###### 6.2.3.3 用前缀区分 URL

**服务器可以使用常用地址前缀区分 URL**：

| 前缀 | 含义 |
|---|---|
| **`/static` 开头** | **静态资源获取** |
| **`/database` 开头** | **修改后端数据** |
| **其余 URL** | **定向到 SCRUM 页面的起始位置（`index.html`）** |

##### 6.2.4 使用 `$location` 导航

###### 6.2.4.1 需要做的工作

使用该服务提供单页面导航，**至少需要做如下三件事**：

1. **以统一且易于维护的方式定义路由**；
2. **URL 变化时更新应用**；
3. **用户进行导航（点击链接、使用前进后退按钮等）时更新 URL**。

###### 6.2.4.2 手工实现路由的例子（原文原样保留）

```html
<!doctype html>
<html ng-app="location_and_include">
<head>
    <meta charset="utf-8">
    <link href="http://netdna.bootstrapcdn.com/twitter-bootstrap/2.1.1/css/bootstrap-combined.min.css" rel="stylesheet">
    <script src="angular.min.js"></script>
    <script src="location_and_include.js"></script>
</head>
<body ng-controller="NavigationCtrl">
<div class="navbar">
    <div class="navbar-inner">
        <ul class="nav">
            <li><a href="#/admin/users/list">List users</a></li>
            <li><a href="#/admin/users/new">New user</a></li>
        </ul>
    </div>
</div>
<!-- 动态URL:selectedRoute.templateUrl -->
<div class="container-fluid" ng-include="selectedRoute.templateUrl">
    <!-- Route-dependent content goes here -->
</div>
</body>
</html>
```

```javascript
angular.module('location_and_include', [])

  .factory('Users', function(){

    var users = [
      {name: 'Pawel'},
      {name: 'Peter'}
    ];

    return {
      query: function() { return users;},
      add : function(user) { return users.push(user);},
      get : function(id) { return users[id];},
      update : function(id, user) { users[id] = user;}
    };
  })
  /* 
	routes对象给出了应用的基础结构，它将所有可能的局部模板和URL对应起来。通过这个路由定义，可以看出应用是由
	哪些页面组成的，每一个路由将使用哪些局部模板
  */
  .controller('NavigationCtrl', function ($scope, $location) {
    var routes = {
      '/admin/users/list': {templateUrl: 'templates/users/list.html'},
      '/admin/users/new': {templateUrl: 'templates/users/new.html'},
      '/admin/users/edit': {templateUrl: 'templates/users/edit.html'}
    };
    var defaultRoute =  routes['/admin/users/list'];
	/* 
		除了简单的路由结构，还需要使用当前的URL来同步激活路由，通过检测当前URL的path()组件就可以实现
		这样，每次组件变化都会去查找路由，只要找到相应的路由就会直接使用，否则使用默认路由
	*/
    $scope.$watch(function () {
      return $location.path();
    }, function (newPath) {
      $scope.selectedRoute = routes[newPath] || defaultRoute;
    });
  })

  .controller('ListUsersCtrl', function($scope, Users){
    $scope.users = Users.query();
  })
```

| 要点 | 说明 |
|---|---|
| 路由表 | `routes` 对象 **给出应用的基础结构**，**把所有可能的局部模板和 URL 对应起来** |
| 同步机制 | **`$scope.$watch(function () { return $location.path(); }, function (newPath) {...})`** —— **监控 `$location.path()` 的变化**（这里用的是 **`$watch` 监视函数**形式，见第 11 章的 `$watch` 三形态） |
| 兜底 | **`routes[newPath] || defaultRoute`** —— 找不到就用默认路由 |
| 渲染 | **`ng-include="selectedRoute.templateUrl"`** —— 把匹配到的局部模板包含进来 |
| 实际 URL | 点击 "List users" → **`http://myhost.com/index.html#/admin/users/list`**；点击 "New user" → **`http://myhost.com/index.html#/admin/users/new`** |

> [!note] 为什么还需要 `$route`
> 上面这套"手搓路由"已经能用，但**每件事都要自己做**（定义表、watch、兜底、指定控制器）。
> 6.3 的 `$route` 就是把这套流程标准化、并补上 **`resolve`、`$routeParams`、路由级 controller** 等工具。

###### 6.2.4.3 定义路由时指定控制器

| 要点 | 说明 |
|---|---|
| 加载流程 | **当某条路由匹配成功时，就会加载相应的局部模板，`ng-include` 指令会将它显示在页面上** |
| 作用域 | **之前提到的 `ng-include` 会创建一个新的 scope**，一般会为这个 scope 提供一些数据（例如用户列表、需要编辑的用户信息等） |
| 谁来提供 | **AngularJS 使用控制器来接管数据以及行为** |
| **最直接的办法** | **为每一个局部模板定义一个控制器**，即在**每个局部模板的根元素上使用 `ng-controller` 指令** |

```html
<div ng-controller="EditUserCtrl">
	<h1>Edit User</h1>
	..
</div>
```

> [!warning] 这种方法的缺点（原文原话）
> **这种方法的缺点是：不同的控制器不能重用相同的局部模板。**
> 解法见 6.3.8：**把控制器声明从模板挪到路由定义里**。

> [!warning] 原文笔误
> 正文写的是"删除 **ng-contoller** 指令"（应为 `ng-controller`）。

#### 6.3 使用 AngularJS 自带的路由服务

| 要点 | 说明 |
|---|---|
| 定位 | **AngularJS 框架内置 `$route` 来处理单页 Web 应用的路由转换**；**它不只包含了视图使用 `$location` 服务实现的所有功能，还有一些特别有用的工具** |
| **模块化** | **从 1.2 开始，AngularJS 将路由系统分离到单独的文件（`angular-route.js`）中，全名为 `ngRoute` 模块** |
| 启用 | **需要包含 `angular-route.js` 文件，并依赖 `ngRoute` 模块** |

> [!info] 建议复习原书图表：第 6 章 - `$location` / `$route` / `ng-view` 协作图
> 核心结论：URL 变化 → **`$route` 匹配路由表** → 取 `templateUrl` 加载局部模板 → **替换 `ng-view` 的内容** → 实例化路由级 `controller` → （若有 `resolve`）**等所有 promise 完成后才切换**。
> **注意顺序：AngularJS 默认"先渲染后取数"**，这正是 6.3.9 的 UI 抖动问题根源。

##### 6.3.1 基础路由定义

```javascript
angular.module('routing_basics', [])
  .config(function($routeProvider) {
    $routeProvider
      .when('/admin/users/list', {templateUrl: 'tpls/users/list.html'})
      .when('/admin/users/new',  {templateUrl: 'tpls/users/new.html'})
      .when('/admin/users/edit', {templateUrl: 'tpls/users/edit.html'})
      .otherwise({redirectTo: '/admin/users/list'});
  })
```

| 要点 | 说明 |
|---|---|
| 定义位置 | **使用 `$routeProvider` 定义应用的配置**；用法大致与 `$location` 类似 |
| `when(path, route)` | **以链接（链式）的方式定义新的路由** |
| `otherwise(route)` | **定义默认路由** |
| **限制** | **初始化后不能再修改路由** |

##### 6.3.2 显示匹配的路由内容

| 方案 | 写法 |
|---|---|
| 基于 `$location`（手工） | `<div class="container-fluid" ng-include="selectedRoute.templateUrl">` |
| 基于 `$routeProvider` | **`<div class="container-fluid" ng-view>`** |

```html
<div class="container-fluid" ng-view>
    <!-- Route-dependent content goes here -->
</div>
```

> [!warning] 原文笔误
> 正文两处把 **`$location`** 写成 **`$locaiton`**、把 **`$routeProvider`** 写成 **`$routePriveder`**（应为 `$routeProvider`，`Provider` 被打成 `Priveder`）。

##### 6.3.3 匹配灵活的路由

```javascript
.when('/admin/users/:userid', {templateUrl: 'tpls/users/edit.html'})
```

| 要点 | 说明 |
|---|---|
| 语法 | **将用户 ID 作为嵌入 URL**，用 **`:userid` 通配符** |
| 匹配 | **将匹配任何可以替换 `:userid` 通配符的 URL**，例如 `/users/edit/1234`、`/users/edit/dcassf354` |
| **不匹配** | **如果 URL 中没有 `:userid` 部分，或者 `:userid` 只有 `/`，不会被匹配** |

> [!warning] 原文不一致
> 路由定义写的是 **`/admin/users/:userid`**，但紧跟的例子写的是 **`/users/edit/1234`**、**`/users/edit/dcassf354`** —— **前缀不一致**（`/admin/users/` vs `/users/edit/`）。属原文笔误。

##### 6.3.4 定义默认路由

- **`otherwise` 定义**，它使用 **`redirectTo` 属性**，**跳转到某个已定义的路由**。
- **没有指定路径或无效的 URL（没有匹配到路由）都会匹配到默认路由。**

##### 6.3.5 访问路由参数

| 要点 | 说明 |
|---|---|
| 服务 | **`$routeParams`** |
| 结构 | **它的键是参数名，值是从匹配的 URL 解析出来的字符串** |
| 注入 | **作为一个服务，也可以被 AngularJS 依赖注入系统注入任何对象** |

```javascript
  .controller('EditUsersCtrl', function($scope,$routeParams, Users){
    $scope.users = Users.get({id: $routeParams.userid});
  })
```

- **`$routeParams` 服务可以兼容 URL 路径中、或者查询参数（`?` 符号之后）中的参数**。
- **以上代码同时适用于 `/admin/users/1234/edit` 以及 `/admin/users/edit?usersid=1234` 两种 URL。**

> [!warning] 原文术语与笔误
> ① 原文写"AngularJS **依赖反转**系统" —— 应为**依赖注入**（DI）。本章 6.3.9 也出现同样说法。
> ② 参数名不一致：控制器里取的是 **`$routeParams.userid`**，查询串例子里写的是 **`usersid=1234`**（多了个 `s`）——**照抄取不到值**。

##### 6.3.6 多个控制器重用局部模板

**做法**：**AngularJS 路由系统允许在路由级别上定义控制器**，**将控制器从局部模板抽离，可以降低耦合度**。

| 做法 | 代码 |
|---|---|
| **常规（耦合）** | `<div ng-controller="EditUserCtrl"> <h1>Edit User</h1> ... </div>` |
| **改进（解耦）** | **删除 `ng-controller` 指令**，改为在路由里声明 |

```html
<div>
    <h1>Edit User</h1>
	...
</div>
```

```javascript
.when('/admin/users/edit', {templateUrl: 'tpls/users/edit.html', controller: 'EditUserCtrl'})
```

> [!note] 收益（原文要点）
> ① **将控制器声明移动到路由定义中，相同的控制器就可以用于不同的局部模板**；
> ② **更有用的是：多个控制器能重用相同的局部模板**。
> 典型场景：**一个局部模板包含编辑项目的表单**——**通常想让新增与修改项目的表单输入项保持一致，但行为上会有些许差别**（例如**新增时是保存操作，修改已有项目则是更新操作**）。

##### 6.3.7 路由改变时避免 UI 抖动

**渲染新页面的两种方式**：

| 方式 | 描述 |
|---|---|
| **a** | **尽早显示新页面元素（尽管数据还没有准备好），从后端获取到数据后再重新渲染显示 UI** |
| **b** | **等待所有后端数据都获取到后再显示新页面元素** |

> [!warning] AngularJS 默认选 a，代价是"抖动"
> **AngularJS 使用第一种（a）。**
> **同时定义了 `templateUrl` 以及控制器属性的路由，AngularJS 匹配路由后不会等待控制器获取数据，而直接渲染局部模板的内容。**
> **当数据就绪（并绑定到作用域）之后会再次渲染局部模板** —— 此时**用户可能注意到难看的抖动效果**，因为**在短时间内，相同的局部模板渲染了两次：第一次没有数据，第二次才绑定了数据**。

**方式 b 的支持：`resolve` 属性**

```javascript
.when('/admin/users/edit', {templateUrl: 'tpls/users/edit.html', 
		   controller: 'EditUserCtrl',
			resolve: {
				user: function($route, Users) {
					return User.getById($route.current.params.userid);
				}
			}
})
```

| 要点 | 说明 |
|---|---|
| `resolve` 是什么 | **一个对象，哈希键定义的新变量会被注入路由控制器** |
| 值从哪来 | **这些变量的值由一个函数提供**；**函数参数也可以由 AngularJS 依赖注入系统注入**（这里是 `$route` 与 `Users`） |
| **返回值类型** | **`resolve` 服务可以返回简单的 JavaScript 值、对象或 promise** |
| **promise 的作用** | **当返回的是 promise 时，AngularJS 会等待 promise 处理完成之后才更新路由**；**如果有多个 resolve 函数返回 promise，AngularJS 会确保所有 promise 都已完成** |
| 注入控制器 | **所有定义在 `resolve` 属性的变量都处理完毕后，它们将被注入路由控制器** |

```javascript
.controller('EditUserCtrl', function($scope, user) {
	$scope.user = user;
	...
});
```

> [!note] 记忆锚点
> **这种模式非常强大、实用，它允许我们定义本地路由变量，然后注入路由控制器。**
> 换句话说：`resolve` 让"**路由级依赖**"成为可能——把异步取数从控制器里挪到路由配置里，控制器就变得**同步、好测**（呼应第 3 章 `$q` 的 promise 语义）。

> [!warning] 原文笔误
> `return User.getById(...)` —— 注入的是 **`Users`**（复数），函数体里用的是 **`User`**（单数），**名字不一致**，照抄会 `ReferenceError`。

##### 6.3.8 取消路由更新

**场景**：路由 `/users/edit/:userid` 用于编辑用户数据，**当用户不存在时需要保证不能跳转到根本不存在的用户进行编辑**。

| 机制 | 说明 |
|---|---|
| 如何取消 | **`resolve` 属性支持终止页面跳转，只要 `resolve` 键值中的 promise 被拒绝（rejected），Angular 就会取消页面跳转，保持 UI 不变** |
| **副作用（重要）** | **如果取消路由更新，则浏览器地址栏的 URL 不会被恢复** |

**原文例子**：

1. `/users/list` 显示所有用户；
2. 点击用户记录的链接指向相应编辑表单（`/users/edit/:userid`）；
3. 点击后 URL 会变为类似 `/users/edit/1234` 的地址；
4. **如果导航被取消，虽然 UI 会保持 `/users/list` 路由的内容，但浏览器地址栏不会恢复之前的 URL，仍然显示 `/users/edit/1234`。**

> [!warning] 原文笔误
> 末句写成 **`/users/eidt/1234`**（`eidt` 应为 `edit`）。

#### 6.4 `$route` 服务的局限

##### 6.4.1 一个路由只对应页面中的一个区域

- **`ng-view` 表示 DOM 元素内容要被路由定义的内容替换**（根据 `template` 或 `templateUrl` 属性）。
- 即：**在 `$route` 服务中，一个路由只能影响 UI 中的一块内容**。
- **事实上，当路由变化时，经常需要更新页面上的多个区域**——例如**多个路由可能会共用菜单**。

```
	  |----------------------|
	  |	Navigation Bar		   |
	  |----------------------|
	  |---------------| |-----------|
	  |	 Admin Menu|  | Admin	 |
	  |---------------|  |   Content|
```

> [!info] 建议复习原书图表：第 6 章 - 需要同时更新"Admin Menu"与"Admin Content"两个区域的布局图
> 核心结论：**`$route`/`ng-view` 天生只能驱动一个区域**；要驱动多个区域必须退回 `ng-include` 手工拼装，**这正是 `ui-router`（多命名视图 / 嵌套状态）诞生的直接动因**。

##### 6.4.2 使用 `ng-include` 处理多个 UI 区域

**变通办法**：**路由定义对象是普通的 JavaScript 对象，也可以包含自定义的属性。**

```javascript
$routeProvider.when('/admin/users/edit', {templateUrl: 'tpls/users/edit.html', 
								    contentUrl: 'admin/users/users-edit.tpl.html',
									menuUrl: 'admin/menu.tpl.html',
									controller: 'UsersEditCtrl',
									...
});
```

```html
<div>
	<div ng-include='$route.current.contentUrl'>
		<!-- menu goes here -->
	</div>
	<div ng-include='$route.current.menuUrl'>
		<!-- content goes here -->
	</div>	
</div>				
```

| 要点 | 说明 |
|---|---|
| 访问方式 | **`$route.current.xxxUrl`** —— 取当前路由对象上的自定义属性 |
| **代价** | **这种变通方法虽然能达到效果，但是每次更新路由时菜单的 DOM 元素都会被重新渲染，这些操作是没必要的** |
| 适用条件 | **如果局部模板比较简单、不需要从后端获取数据，那么问题不大** |

> [!warning] 原文注释错位
> 代码里 `ng-include='$route.current.contentUrl'` 的注释写的是 `<!-- menu goes here -->`，而 `menuUrl` 那条注释写的是 `<!-- content goes here -->` —— **两条注释正好写反了**。

##### 6.4.3 不支持嵌套路由

> [!warning] 硬限制
> **路由系统不支持嵌套路由，只能有一个 `ng-view` 指令。即不能在局部模板中使用 `ng-view` 指令。**

#### 6.5 路由相关的模式以及技巧

##### 6.5.1 处理链接

- **AngularJS 会对 HTML 链接标记 `<a>` 进行特殊处理。**

##### 6.5.2 创建可点击的链接

**① `ng-click` 方式**：**当链接的 `href` 属性没有被指定时，AngularJS 会防止链接跳转**。只要使用一个 `a` 标记和 `ng-click` 指令就可以创建可点击的链接：

```html
<a ng-click='listUsers()'> ... </a>
```

```javascript
$scope.listUsers = function() {
	$location.path("/admin/users/list");
}
```

- 它代替了 `<a href='/admin/user/list>...</a>`。

**② 哪种更好**：**第二种方法（真 `href`）更适合导航链接，因为它可以通过右击链接、选择在浏览器的标签页打开。**

> [!warning] 原文笔误
> 被代替的写法写成 **`<a href='/admin/user/list>...</a>`** —— **属性引号未闭合**，且路径是 `/admin/user/list`（而函数里是 `/admin/users/list`，**复数形式不一致**）。
> 另：正文中"用户 **ID**"示例里有一个 `user.$id()`，其中 `$` 前缀是自定义资源方法（见 3.8.1 的 `Resource.prototype.$id`）。

##### 6.5.3 兼容 HTML5 及 hashbang 模式

- AngularJS 应用的 `$location` 服务**可以配置使用 hashbang 或者 HTML5 两种模式**，**需要预先指定，链接也要根据所选模式创建**。

| 模式 | 链接写法 |
|---|---|
| **hashbang** | `<a ng-href="#/admin/users/{{user.$id()}}">Edit user</a>` |
| **HTML5** | `<a ng-href="/admin/users/{{user.$id()}}">Edit user</a>` |

> [!warning] 代价（原文要点）
> **由于每个应用会包含很多链接，当需要修改 html5 还是 hashbang 的配置后，就要找出应用的所有链接，添加（或删除）`#` 符号。**
> 实践建议：**用 `ng-href` 配合一个"生成 URL 的服务"集中管理**，避免散落手写。

> [!warning] 原文笔误
> "由于每个应用 **汇** 包含很多链接" —— 应为**会**。

##### 6.5.4 链接外部页面

- **AngularJS 假设所有使用 `a` 标记创建的链接都指向应用的内部功能**，点击后**直接更新应用的状态，而不会重新加载页面**。
- 但**有时想让链接指向某个资源，则浏览器可以进行下载**。
- **在 HTML5 模式下，通过 URL 是区分不了究竟应该是下载外部资源还是更新应用状态**，**可使用 `target` 属性解决**：

```html
<a ng-href="/admin/users/{{user.$id()}}" target="_self">Download</a>
```

##### 6.5.5 组织路由定义

**问题**：**一个大型的 Web 应用会有很多路由。**

**解法：将路由定义分离到多个模块**——**AngularJS 的模块可以调用 `config` 函数，通过注入 `$routeProvider` 服务来定义路由**。

```javascript
angular.module('admin-users', [])
.config(function($routeProvider) {
	$routeProvider.when('/admin/users', {....});
	$routeProvider.when('/admin/users/new', {....});
	...
});
angular.module('admin-projects', [])
.config(function($routeProvider) {
	$routeProvider.when('/admin/users', {....});
	$routeProvider.when('/admin/users/new', {....});
	...
});
angular.module('admin', ['admin-projects', 'admin-users']);
```

- **采用这种方法可以将路由定义分离到多个模块，以避免维护一个包含所有路由定义的大文件。**

> [!warning] 原文笔误
> 第二个模块是 **`admin-projects`**，但里面定义的路由仍是 **`/admin/users`、`/admin/users/new`** —— **应为 `/admin/projects` 之类**，复制到第二个模块时忘了改。属原文复制粘贴错误。

##### 6.5.6 减少路由定义的重复代码

**问题**：**在 CRUD 这一类应用中，每个功能都有相同的模式，代码块和配置包含大量重复代码。**

**解法**：**编写自定义的 provider，对 `$routeProvider` 封装**，减少重复代码：

```javascript
angular.module('admin-users', ['services.crud'])
.config(function(crudRouteProvider) {
	crudRouteProvider.routesFor('Users')
		.whenList({
			users: function(Users) {return Users.all();}
		})
		.whenNew({
			users: function(Users) {return new Users();}
		})
		.whenEdit({
			users: function($route, Users) {return User.getById($route.current.params.userid);}
		})		
});
```

- **这就是一个 CRUD 应用所需的全部路由。**

> [!note] 设计要点
> - 自定义 provider `crudRouteProvider` 来自模块 **`services.crud`**；它内部持有 `$routeProvider` 并按约定生成 `when(...)`。
> - `routesFor('Users')` 返回**链式 API**（`whenList` / `whenNew` / `whenEdit`），**每个方法传入的其实就是 `resolve` 对象**。
> - 这是 1.6.4.5「provider 是通用注册方式」的一次实战应用：**provider 的价值就在于"可被 config 阶段配置的工厂"**。

> [!warning] 原文笔误
> 最后一处又是 **`User.getById`**（单数），而注入的是 **`Users`**（复数）——与 6.3.7 同一类错误。

> [!question] 第 6 章自测
> 1. hashbang URL 的三条性质？（**不重载 / 留历史记录 / 不发给服务器**）
> 2. `$location` 的四个 API 各返回什么？（`url()` / `path()` / `search()` / `hash()`）
> 3. 为什么需要 `$anchorScroll`？（**hashbang 下有两个 `#`，浏览器认不出第二个**）
> 4. 开启 HTML5 模式要注入哪个 provider？服务端还要做什么？（**`$locationProvider.html5Mode(true)`**；**深层链接重定向回起始页**）
> 5. `ng-view` 与 `ng-include` 在路由里的角色差别？
> 6. `:userid` 通配符在什么情况下**不**匹配？（**缺失该段 或 只有 `/`**）
> 7. `resolve` 返回 promise 时 AngularJS 会怎么做？（**等 promise 完成才更新路由**）
> 8. 取消路由更新后，地址栏会恢复吗？（**不会**）
> 9. `$route` 的两大局限？（**一个路由只影响一个区域 / 不支持嵌套路由**）
> 10. 为什么导航链接更适合用真 `href` 而不是 `ng-click`？（**可右键在新标签打开**）

---

### 第 7 章 安全

> [!abstract] 本章主线（一句话）
> **客户端没有任何安全可言，安全必须由服务端兜底**——AngularJS 能做的是"**不主动制造漏洞**"（转义、XSRF token、JSON 前缀）和"**优雅地处理 401**"（拦截器 + 重试队列 + 登录弹窗 + 路由 `resolve` 拦截）。
> 记忆锚点：**"认证/授权在服务端，体验优化在客户端"**。

> [!warning] 本章最该背的一条
> **对于 B/S 结构应用来说，只有服务端的数据才是安全的。服务端不能信赖校验过的客户端数据。**

#### 7.1 提供服务端认证和授权

##### 7.1.1 基本原则

- **对于 B/S 结构应用来说，只有服务端的数据才是安全的。**
- **服务端不能信赖（客户端）校验过的数据。**

##### 7.1.2 处理未授权的访问

**流程**：**当用户访问某个 URL 时，服务端会检查这个 URL 是否需要验证用户、用户是否有权限访问。**

**服务端返回 401（未认证）的两种情形**：

| # | 情形 |
|---|---|
| ① | **未认证用户发起任何 non-GET 请求（例如 POST、PUT 等）** |
| ② | **非管理员用户对用户或项目数据库发起 non-GET 请求** |

- **通过上面两点可以阻止未授权数据（JSON 请求）的访问。**

> [!warning] 原文笔误
> "当用户访问某个URL时，**服务单**会检查" —— **`服务单` 应为 `服务端`**（本章多处出现这个错字，一并标注）。

##### 7.1.3 提供服务端验证 API

**客户端可以通过服务端的 HTTP API 来验证用户**：

| 端点 | 作用 |
|---|---|
| **`POST /login`** | **通过 POST 请求的 `username` 和 `password` 参数验证用户** |
| **`POST /logout`** | **通过删除已认证的 cookie 信息来实现用户退出** |
| **`GET /current-user`** | **获取当前用户信息** |

> [!note] 与 7.4 的 `security` 服务对应
> 7.4 里 `security.login()` 发 `$http.post('/login', {email, password})`、`logout()` 发 `POST /logout`、`requestCurrentUser()` 发 `GET /current-user` —— **正好是这三个端点的客户端封装**。

#### 7.2 保护局部模板

**问题场景**：**有些情况下，当不希望用户访问 AngularJS 路由时，由于权限不足获取不到数据，却仍能看到局部模板（HTML）的内容**——**特别是模板包含了敏感信息**。

##### 7.2.1 服务端侧的三条措施

1. **服务端要认证访问这些模板的请求**；
2. **首先，应用启动时不能预加载这些局部模板**；
3. **然后，当用户请求访问这些局部模板时，由服务端检查权限**，**对于未授权的用户，会返回 HTTP 401 错误**。

**必须设置的响应头（防止缓存）**：**当需要服务端对每个局部模板请求进行身份验证时，浏览器（或任何代理）不能缓存局部模板**，即服务端返回这些局部模板时要指定：

```http
Cache-Control: no-cache、no-store、must-revalidate
Pragma：no-cache
Expires：0
```

##### 7.2.2 客户端侧的 `$templateCache` 问题

- **AngularJS 会缓存所使用 `$templateCache` 服务获取的模板**。
- **如果要保护这些模板，就不能在用户验证通过前进行缓存。**
- **用户登录前，必须从 `$templateCache` 服务中删除这些模板**，**以避免用户无意中看到这些内容**。
- 例子：**当用户导航到其他页面或者退出时，则删除当前受保护的模板。**

> [!warning] 原文给出的"最安全办法"
> **这种方式不利于管理，最安全的办法可能是重新加载页面** —— 即**当用户退出时，重新刷新浏览器**；**重新刷新浏览器可以完全清除 Angular 服务缓存的所有数据**。
> （这也是现实中很多应用在 logout 后直接 `window.location.reload()` 的原因。）

#### 7.3 阻止恶意攻击

**总纲**：**服务端与浏览器之间必须有一种相互信任的机制来允许合法用户的正常访问。但是，许多攻击手法也正是利用了这种机制。只要服务端提供支持，AngularJS 就可以提供安全防护。**

##### 7.3.1 防止 cookie 监听、中间人攻击

| 措施 | 说明 |
|---|---|
| **用 HTTPS** | **当通过 HTTP 在客户端和服务端交互时，第三方可能窃取到 cookie 而伪装成服务端与客户端通信**。**防止这种方式最好的方法是使用 HTTPS** —— **它加密链接，防止未授权用户获取已验证的 cookie 来劫持会话** |
| **URL 不写协议** | **在客户端，只要确保连接服务端的 URL 没有指定 HTTP 协议**；**最简单的方法是所有 URL 都不要使用协议** |
| **cookie 加限制** | **还应该限制已认证的 cookie 只能用于 HTTPS 请求**；**当服务端创建 cookie 时，只要设置 `httpOnly` 以及 `secure` 参数为 `true`** |

```javascript
angular.module('app').constant('MONGOLAB_CONFIG', {
	baseUrl: '/database',
	dbName: 'ascrum'
});
```

> [!note] 协议相对 URL 的含义
> `baseUrl: '/database'` **不带协议、不带主机**，浏览器会**沿用当前页面的协议与主机**——在 HTTPS 页面下自动走 HTTPS，避免"HTTPS 页面里嵌 HTTP 资源"被浏览器拦截。

##### 7.3.2 防止跨站脚本攻击（XSS）

**定义**：**跨站脚本攻击（XSS）是指攻击者注入客户端脚本到某些用户能访问到的页面。**

| 要点 | 说明 |
|---|---|
| 为什么危险 | **如果注入脚本向服务端发起请求，这非常危险，因为服务端会认为这是由已认证用户发起的合法请求** |
| **最常见的成因** | **用户提供的内容没有经过正确转义，导致恶意 HTML 代码被显示出来** |

> [!warning] 原文笔误
> 本节标题正文写的是"跨**脚本**攻击(XSS)"，缺了"站"字，标准术语是**跨站脚本攻击（XSS）**。

##### 7.3.3 确保 AngularJS 表达式内 HTML 内容的安全性

**默认行为**：**通过 `ng-bind` 指令或者模板内插（`{{ }}` 花括号内的文本）显示的内容，AngularJS 都会将 HTML 符号进行转义。**

```javascript
$scope.msg = 'Hello, <b>World</b>!';
```

```html
<p ng-bind="msg"></p>
```

```html
<p>Hello, &lt;b&gt;World&lt;/b&gt;!</p>
```

- **这种方法能有效防止 XSS 攻击**。
- **如果确实要显示 HTML 标记的文本，则可以使用 `ng-bind-html-unsafe` 指令。**

##### 7.3.4 净化 HTML

**`ng-bind-html` 指令**：**可以选择性净化某些 HTML 标记，而允许其他标记被浏览器解释**，用法类似 unsafe 指令：

```html
<p ng-bind-html="msg"></p>
```

**白名单机制**：**它有一个安全 HTML 标记的白名单**，而以下会被过滤：

| 被过滤的内容 | 具体 |
|---|---|
| 标签 | **`<script>`、`<style>`** |
| 属性 | **以 URL 为值的属性**，如 **`href`、`src` 以及 `usemap`** |

> [!warning] 原则（原文明确）
> **除非面对的是一个遗留系统（如 HTML 是后端生成），否则避免在模型中使用 HTML 标记。**（与 4.2.4 的结论一致）

> [!warning] 原文笔误
> "可以选择性**精华**某些 HTML 标记" —— 应为**净化**（sanitize）。

##### 7.3.5 防止 JSON 注入攻击

**攻击原理**：**只要服务端返回的是 JSON 数组，就可能获取到这些数据**——**只要在网页中以 `<script>` 方式加载 JSON，然后执行即可实现**。

**示例 JSON 数组（原文原样保留）**：

```json
{ "users":[
　　{ "UserName": "xxser", "PassWord":" xxser ", "email": "xxser@xxser.com" }
　　{ "UserName": "admin", "PassWord":" admin88 ", "email": "admin@xxser.com" }
　　{ "UserName": "root", "PassWord":" root 123", "email": "root@xxser.com" }
　　{ "UserName": "hacker", "PassWord":"nike", "email": "hack@xxser.com" }
　　{ "UserName": "2cto", "PassWord":"2cto", "email": "xxser@xxser.com" }
　　] }
```

**注入导致的破坏**：如果恶意用户输入的 `PassWord` 值为 `admin"888`，那么组装成的 JSON 数据如下：

```
"PassWord":" admin"888"
```

- **`PassWord` 中的引号将会破坏整个 JSON 的结构，导致 JSON 解析失败。**

**AngularJS 的内置解法（重点）**：

1. **为了防止浏览器执行从服务端返回的 JSON，服务器要为所有 JSON 添加 `)]}',\n` 前缀字符串**——**变成非法的 JavaScript 对象，浏览器就无法执行**。
2. **只要这个前缀字符串出现在 JSON 响应中，`$http` 服务就会自动过滤**（剥掉前缀再解析）。

| 服务端返回 | 后果 |
|---|---|
| `['a','b','c']`（无前缀） | **是合法 JS，可被 `<script>` 加载执行 → 存在 JSON 注入漏洞** |
| `)]}'\n['a','b','c']`（有前缀） | **不是合法 JavaScript，无法被浏览器执行 → 不存在漏洞** |

> [!warning] 原文表述有歧义/笔误（如实标注）
> ① 原文写"服务器要为所有 JSON 添加 **`")]}', \n"` 前缀字符串**" —— **引号位置有误**，正确前缀是 **`)]}',\n`**（先 `)]}'` 后逗号换行，不是 `")]}'`）。后文单独一行写的 `)]}'` 才是正确的。
> ② 原文中间一句"$http 服务就会自动过滤，返回以下数据的 JSON：`['a','b','c']` **这就会存在 JSON 注入漏洞**"——**表述顺序混乱**：有漏洞的是"**服务端没有加前缀**"的情况。**本笔记已按技术事实重排，但原文此处易误读。**
> ③ 示例 JSON 数组**缺少元素之间的逗号**（每行结尾都没有 `,`），**不是合法 JSON**，属原文排版问题。

##### 7.3.6 防止跨站请求伪造（XSRF / CSRF）

**定义**：**其他网站用户伪装成已登录另一个网站的用户，对该网站进行恶意操作，这就是所谓的跨站请求伪造（XSRF）。**
**前提**：**如果在访问恶意网站之前，用户已经登录过安全网站，恶意网站就可能会向安全的网站发送请求，而安全网站会认为是你在操作。**

**典型攻击手法**：**这类攻击通常会将 `<img>` 标记的 `src` 指向目标网站**——当用户登录了目标网站后不小心访问到恶意网页，**浏览器就会尝试加载图片，而实际上是向目标网站发送请求**：

```html
<img src="http://...?username=badgur">
```

**解决思路**：**服务端向浏览器提供加密字符串，且只要（只让）被 JavaScript 处理，而 `src` 属性是无法获取的**。**任何向服务端发送的请求都需要在 header 中包含该加密字符串才能通过校验。**

**AngularJS 的内置方案（必背）**：

| 步骤 | 说明 |
|---|---|
| ① 服务端下发 | **服务端接受到第一个 GET 请求时，需要在 session cookie 中设置一个名为 `XSRF-TOKEN` 的 token**；**这个 token 在整个连接过程中必须是唯一的** |
| ② 客户端携带 | **客户端的 `$http` 服务将从 cookie 获取到 token，随后所有的 HTTP 请求都会在 header 中带上该 token（名为 `X-XSRF-TOKEN`）** |
| ③ 服务端校验 | **服务端必须校验每一个请求的 token，一旦 token 无效就阻止访问** |
| ④ 增强建议 | **Angular 建议将认证 cookie 以及 salt 的摘要值作为 token，以增强安全性** |

> [!note] Cookie 名 / Header 名对照（默写级）
> | | 名称 |
> |---|---|
> | **Cookie** | **`XSRF-TOKEN`** |
> | **HTTP Header** | **`X-XSRF-TOKEN`** |
>
> 为什么能防住 `<img src>` 攻击：`<img>` 发出的请求**由浏览器自动携带 cookie**，但**无法设置自定义 header**；XSRF token 要求放在 header 里，脚本拿不到 cookie 内容（受同源策略保护），第三方页面就造不出这个 header。

#### 7.4 客户端安全

**前提**：**实际上，Angular 并未提供身份认证和授权的功能，需要自己开发。**

```
login-toolbar			login-form
	   ↓     ↓--------------↓		↑
	   ↓    ↓							    ↑
  security------------------>$dialog
```

- **两个用户界面 `login-toolbar`、`login-form`，两者都依赖 `security` 服务。**
- **`login-form` 的 `security` 服务使用 `$dialog` 服务创建对话框。**

##### 7.4 「2」创建 `security` 服务（原文 7.4 的第 2 项，未单独编号）

**定位**：**`security` 服务是一个组件，可以为应用提供一些 API 管理用户登录退出，以及获取当前用户信息。**
**可以将这个服务注入控制器和指令**，模板即可访问以下属性和方法：

| 成员 | 说明 |
|---|---|
| **`currentUser`** | **如果用户已登录，则此属性将包含当前用户的信息** |
| **`getLoginReason()`** | **返回本地化信息，表明需要登录的原因**，例如当前用户权限不足 |
| **`showLogin()`** | **在用户点击登录按钮、服务端返回 HTTP 401 未授权错误时显示登录表单** |
| **`login(email, password)`** | **向服务端发送认证信息**。提交登录表单时调用；**登录成功则关闭表单，否则重试（再次发送请求）** |
| **`logout(redirectTo)`** | **用于用户退出、页面重定向**。点击退出时调用 |
| **`cancelLogin(redirectTo)`** | **用于登录取消，所有未认证的请求将被取消，应用跳转到其他页面**。关闭或取消登录表单时调用 |

> [!warning] 原文笔误（三个方法名都拼错了）
> ① **`getLoginReaseon()`** 应为 **`getLoginReason()`**（`Reason` 打成 `Reaseon`）。
> ② **`cacelLogin(redirectTo)`** 应为 **`cancelLogin(redirectTo)`**（`cancel` 打成 `cacel`）。后者在 7.4.1 的实际代码里是正确拼写的 `cancelLogin`。

##### 7.4.1 显示登录表单

**组成**：登录表单页面由**页面（`form.tpl.html`）**和**控制器（`LoginFormController`）**组成。

**`form.tpl.html`（原文原样保留）**：

```html
<form name="form" novalidate class="login-form">
    <div class="modal-header">
        <h4>Sign in</h4>
    </div>
    <div class="modal-body">
        <div class="alert alert-warning" ng-show="authReason">
            {{authReason}}
        </div>
        <div class="alert alert-error" ng-show="authError">
            {{authError}}
        </div>
        <div class="alert alert-info">Please enter your login details</div>
        <label>E-mail</label>
        <input name="login" type="email" ng-model="user.email" required autofocus>
        <label>Password</label>
        <input name="pass" type="password" ng-model="user.password" required>
    </div>
    <div class="modal-footer">
        <button class="btn btn-primary login" ng-click="login()" ng-disabled='form.$invalid'>Sign in</button>
        <button class="btn clear" ng-click="clearForm()">Clear</button>
        <button class="btn btn-warning cancel" ng-click="cancelLogin()">Cancel</button>
    </div>
</form>
```

**`LoginFormController`（原文原样保留）**：

```javascript
angular.module('security.login.form', ['services.localizedMessages'])
// The LoginFormController provides the behaviour behind a reusable form to allow users to authenticate.
// This controller and its template (login/form.tpl.html) are used in a modal dialog box by the security service.
.controller('LoginFormController', ['$scope', 'security', 'localizedMessages', function($scope, security, localizedMessages) {
  // The model for this form 
  $scope.user = {};

  // Any error message from failing to login
  $scope.authError = null;

  // The reason that we are being asked to login - for instance because we tried to access something to which we are not authorized
  // We could do something diffent for each reason here but to keep it simple...
  $scope.authReason = null;
  if ( security.getLoginReason() ) {
    $scope.authReason = ( security.isAuthenticated() ) ?
      localizedMessages.get('login.reason.notAuthorized') :
      localizedMessages.get('login.reason.notAuthenticated');
  }

  // Attempt to authenticate the user specified in the form's model
  $scope.login = function() {
    // Clear any previous security errors
    $scope.authError = null;

    // Try to login
    security.login($scope.user.email, $scope.user.password).then(function(loggedIn) {
      if ( !loggedIn ) {
        // If we get here then the login failed due to bad credentials
        $scope.authError = localizedMessages.get('login.error.invalidCredentials');
      }
    }, function(x) {
      // If we get here then there was a problem with the login request to the server
      $scope.authError = localizedMessages.get('login.error.serverError', { exception: x });
    });
  };

  $scope.clearForm = function() {
    user = {};
  };

  $scope.cancelLogin = function() {
    security.cancelLogin();
  };
}]);
```

| 要点 | 说明 |
|---|---|
| 数组注解写法 | `['$scope', 'security', 'localizedMessages', function(...)]` —— **显式声明依赖名**，压缩后仍可用（对比第 1 章的隐式推断写法） |
| 表单禁用 | **`ng-disabled='form.$invalid'`** —— 直接引用表单名 `form` 的 `ngFormController`（呼应 5.5.2：靠 `name` 挂到作用域） |
| `novalidate` | 关闭浏览器原生校验（同 5.6.2） |
| 登录流程 | `security.login(...).then(成功回调, 失败回调)`；**失败分两类**：凭据错误（`invalidCredentials`）与服务端错误（`serverError`） |
| 登录原因 | **`isAuthenticated()` 为真 → `notAuthorized`（权限不足）；为假 → `notAuthenticated`（未认证）** |

> [!warning] 原文代码 bug（明确标注）
> `$scope.clearForm = function() { user = {}; }` —— 少了 **`$scope.`**！
> 这行不会清空 `$scope.user`，而是**在严格模式下抛 `ReferenceError`，非严格模式下给全局对象挂一个 `user`**。正确应为 `$scope.user = {};`。
> 另：注释里 **`diffent`** 拼写有误（应为 `different`）。

**`retryQueue` 服务（`retryQueue.js`，原文原样保留）**：

```javascript
angular.module('security.retryQueue', [])

// This is a generic retry queue for security failures.  Each item is expected to expose two functions: retry and cancel.
.factory('securityRetryQueue', ['$q', '$log', function($q, $log) {
  var retryQueue = [];
  var service = {
    // The security service puts its own handler in here!
    onItemAddedCallbacks: [],
    
    hasMore: function() {
      return retryQueue.length > 0;
    },
    push: function(retryItem) {
      retryQueue.push(retryItem);
      // Call all the onItemAdded callbacks
      angular.forEach(service.onItemAddedCallbacks, function(cb) {
        try {
          cb(retryItem);
        } catch(e) {
          $log.error('securityRetryQueue.push(retryItem): callback threw an error' + e);
        }
      });
    },
    pushRetryFn: function(reason, retryFn) {
      // The reason parameter is optional
      if ( arguments.length === 1) {
        retryFn = reason;
        reason = undefined;
      }

      // The deferred object that will be resolved or rejected by calling retry or cancel
      var deferred = $q.defer();
      var retryItem = {
        reason: reason,
        retry: function() {
          // Wrap the result of the retryFn into a promise if it is not already
          $q.when(retryFn()).then(function(value) {
            // If it was successful then resolve our deferred
            deferred.resolve(value);
          }, function(value) {
            // Othewise reject it
            deferred.reject(value);
          });
        },
        cancel: function() {
          // Give up on retrying and reject our deferred
          deferred.reject();
        }
      };
      service.push(retryItem);
      return deferred.promise;
    },
    retryReason: function() {
      return service.hasMore() && retryQueue[0].reason;
    },
    cancelAll: function() {
      while(service.hasMore()) {
        retryQueue.shift().cancel();
      }
    },
    retryAll: function() {
      while(service.hasMore()) {
        retryQueue.shift().retry();
      }
    }
  };
  return service;
}]);
```

| 成员 | 作用 |
|---|---|
| `retryQueue`（内部） | 存放 `retryItem` 的数组 |
| `onItemAddedCallbacks` | **回调数组**；`security` 服务把自己的处理器放进来（**解耦：队列不知道"要弹窗"，只负责通知**） |
| `hasMore()` | 队列是否还有项 |
| `push(retryItem)` | 入队并**触发所有 `onItemAdded` 回调**；**回调抛错会被 `try/catch` 吞掉并 `$log.error`**（不让一个坏回调拖垮队列） |
| **`pushRetryFn(reason, retryFn)`** | **核心**：`reason` 可选（**只有一个参数时把它当 `retryFn`**）；**创建 deferred → 构造带 `retry`/`cancel` 的 item → 入队 → 返回 `deferred.promise`** |
| `retryReason()` | 返回队首的 reason |
| `cancelAll()` | **逐个 `shift().cancel()`** —— 全部 reject |
| `retryAll()` | **逐个 `shift().retry()`** —— 全部重放 |
| `retry()` 内部 | **用 `$q.when(retryFn())` 把返回值包成 promise**（无论 `retryFn` 返回的是普通值还是 promise 都能处理）——呼应 3.4.2 |

> [!note] 设计精髓
> **`pushRetryFn` 返回一个 promise 给最初的调用者，而这个 promise 由后续"重试成功/取消"来决定 resolve/reject。**
> 于是**业务代码完全不需要知道发生了 401**——它只是"等得久了一点"。这正是 7.5.1 流程图想表达的效果。

> [!warning] 原文笔误
> 注释里 **`Othewise`** 拼写有误（应为 `Otherwise`）。

**`security` 服务（`security.js`，原文原样保留）**：

```javascript
// Based loosely around work by Witold Szczerba - https://github.com/witoldsz/angular-http-auth
angular.module('security.service', [
  'security.retryQueue',    // Keeps track of failed requests that need to be retried once the user logs in
  'security.login',         // Contains the login form template and controller
  'ui.bootstrap.dialog'     // Used to display the login form as a modal dialog.
])

.factory('security', ['$http', '$q', '$location', 'securityRetryQueue', '$dialog', function($http, $q, $location, queue, $dialog) {

  // Redirect to the given url (defaults to '/')
  function redirect(url) {
    url = url || '/';
    $location.path(url);
  }

  //
  var loginDialog = null;
  function openLoginDialog() {
    if ( !loginDialog ) {
      loginDialog = $dialog.dialog();
      loginDialog.open('security/login/form.tpl.html', 'LoginFormController').then(onLoginDialogClose);
    }
  }
  function closeLoginDialog(success) {
    if (loginDialog) {
      loginDialog.close(success);
      loginDialog = null;
    }
  }
  function onLoginDialogClose(success) {
    if ( success ) {
      queue.retryAll();
    } else {
      queue.cancelAll();
      redirect();
    }
  }

  // Register a handler for when an item is added to the retry queue
  queue.onItemAddedCallbacks.push(function(retryItem) {
    if ( queue.hasMore() ) {
      service.showLogin();
    }
  });

  // The public API of the service
  var service = {

    // Get the first reason for needing a login
    getLoginReason: function() {
      return queue.retryReason();
    },

    // Show the modal login dialog
    showLogin: function() {
      openLoginDialog();
    },

    // Attempt to authenticate a user by the given email and password
    login: function(email, password) {
      var request = $http.post('/login', {email: email, password: password});
      return request.then(function(response) {
        service.currentUser = response.data.user;
        if ( service.isAuthenticated() ) {
          closeLoginDialog(true);
        }
      });
    },

    // Give up trying to login and clear the retry queue
    cancelLogin: function() {
      closeLoginDialog(false);
      redirect();
    },,

    // Logout the current user and redirect
    logout: function(redirectTo) {
      $http.post('/logout').then(function() {
        service.currentUser = null;
        redirect(redirectTo);
      });
    },

    // Ask the backend to see if a user is already authenticated - this may be from a previous session.
    requestCurrentUser: function() {
      if ( service.isAuthenticated() ) {
        return $q.when(service.currentUser);
      } else {
        return $http.get('/current-user').then(function(response) {
          service.currentUser = response.data.user;
          return service.currentUser;
        });
      }
    },

    // Information about the current user
    currentUser: null,

    // Is the current user authenticated?
    isAuthenticated: function(){
      return !!service.currentUser;
    },
    
    // Is the current user an adminstrator?
    isAdmin: function() {
      return !!(service.currentUser && service.currentUser.admin);
    }
  };

  return service;
}]);
```

**`security` 服务 API 与实现对照**：

| 方法 | 实现要点 |
|---|---|
| `redirect(url)` | **默认 `'/'`**；用 **`$location.path(url)`**（第 6 章） |
| `openLoginDialog()` | **幂等**：`if (!loginDialog)` 才创建，避免重复弹窗；用 **`$dialog.dialog().open(templateUrl, controllerName)`** |
| `closeLoginDialog(success)` | 关闭并把 `loginDialog` 置回 `null` |
| **`onLoginDialogClose(success)`** | **成功 → `queue.retryAll()`；失败 → `queue.cancelAll()` + `redirect()`** |
| **`queue.onItemAddedCallbacks.push(...)`** | **注册回调：只要队列有新项且 `hasMore()`，就 `showLogin()`** |
| `getLoginReason()` | 转发 `queue.retryReason()` |
| `login(email, password)` | **`$http.post('/login', {email, password})`** → 成功后 **`service.currentUser = response.data.user`** 并 `closeLoginDialog(true)` |
| `cancelLogin()` | `closeLoginDialog(false)` + `redirect()` |
| `logout(redirectTo)` | **`$http.post('/logout')`** → `currentUser = null` → `redirect(redirectTo)` |
| `requestCurrentUser()` | **已认证 → `$q.when(service.currentUser)`（同步值包成 promise，见 3.4.2）；未认证 → `$http.get('/current-user')`** |
| `isAuthenticated()` | **`!!service.currentUser`** |
| `isAdmin()` | **`!!(service.currentUser && service.currentUser.admin)`** |

> [!warning] 原文代码笔误
> ① `cancelLogin: function() { ... },` 后面**多了一个逗号**：`},,` —— **重复的逗号会导致语法错误**。
> ② 注释里 **`adminstrator`** 拼写有误（应为 `administrator`）。
> ③ 出处注释：本服务**基于 Witold Szczerba 的 `angular-http-auth`** 改写 —— 这是社区里最经典的 401 重试方案。

> [!info] 建议复习原书图表：第 7 章 - `login-toolbar` / `login-form` / `security` / `$dialog` 依赖关系图
> 核心结论：**两个 UI（`login-toolbar`、`login-form`）都只依赖 `security` 服务这一个门面**，`security` 内部再依赖 `$dialog`（弹窗）与 `securityRetryQueue`（队列）。
> 这是典型的 **Facade 模式**：UI 不需要知道"401 拦截器 / 重试队列 / 弹窗"这些内部细节。

##### 7.4.2 创建安全的菜单及工具栏

###### 7.4.2.1 隐藏无权访问的功能

> [!warning] 重要认知（原文明确）
> **用户无权访问的功能都应该隐藏。**
> **但隐藏功能并不是为了提高安全性，而仅仅是为了避免用户点击访问功能时发现权限不足的情况**（提升体验而已）。
> ——**真正的拦截必须靠服务端**（7.1）和**路由 `resolve`**（7.6）。

###### 7.4.2.2 隐藏菜单项

- **应该只显示当前用户有权限访问的菜单项。**
- **导航菜单的元素使用 `ng-show` 指令检查当前用户是否拥有相关授权，根据检查结果决定显示或隐藏菜单。**

###### 7.4.2.3 创建登录工具栏

**目标**：**创建一个可复用的 `login-toolbar` 组件指令**——**用户登录前显示一个登录按钮，登录后则显示当前用户的昵称和一个退出按钮**。

```html
<ul class="nav pull-right">
  <li class="divider-vertical"></li>
  <li ng-show="isAuthenticated()">
      <a href="#">{{currentUser.firstName}} {{currentUser.lastName}}</a>
  </li>
  <li ng-show="isAuthenticated()" class="logout">
      <form class="navbar-form">
          <button class="btn logout" ng-click="logout()">Log out</button>
      </form>
  </li>
  <li ng-hide="isAuthenticated()" class="login">
      <form class="navbar-form">
          <button class="btn login" ng-click="login()">Log in</button>
      </form>
  </li>
</ul>
```

> [!note] 注意
> 这里 `isAuthenticated()` / `currentUser` / `logout()` / `login()` 都直接出现在模板里，说明 **toolbar 指令的作用域上挂了这些成员**（通常来自注入的 `security` 服务）。

#### 7.5 支持客户端认证

##### 7.5 「1-3」富客户端 vs 传统服务端应用的认证差别（原文 7.5 的第 1-3 项，未单独编号）

| | **传统基于服务端的应用** | **富客户端应用** |
|---|---|---|
| 状态 | **无状态**，**每一次交互都是向服务端发送新的请求** | **会维护自身的状态，并且只向服务端发送及接受数据** |
| 验证时机 | **服务器每次对请求进行身份验证** | **服务端不知道应用的状态** |
| 失败处理 | **验证失败则跳转到登录页面**；**成功登录后再跳转回之前请求的页面** | **很难实现传统的登录页面跳转** |
| 客户端代价 | 无 | **客户端需要序列化（serialize）所有的当前状态，并发送给服务端**；**成功登录后服务端再将状态返回给客户端，客户端再继续后面的操作** |

##### 7.5.1 处理认证失败

**问题**：**当服务拒绝处理未认证请求时，返回 HTTP 401 未认证错误**，我们需提示用户登录后再重新发送请求。
**难点**：**这个请求可能是客户端复杂流程中的一环，且无法通过 URL 识别**。**此时如果重新定向到登录页面，那么就得中断当前的操作，登录后可能又得重新操作一遍。**

**解法（原文要点）**：**在服务端未认证的请求响应返还给调用者之前进行拦截，暂停当前业务逻辑流程，先进行认证。之后再通过重新发送失败的请求，恢复流程。**

```
User					Client App									  Server
   |----view item---->|------Request Item data------>
   |<---show login----|<----Auth Error----------------
   |							|
   |-----login-------->|-------Authenticate-----------
   |							|<------Ok----------------------
   |						    |-----Retry item request-------
   |<---show item----|<-------Item data--------------
```

> [!info] 建议复习原书图表：第 7 章 - 401 拦截重试时序图
> 核心结论：**"请求 → 401 → 弹登录 → 认证 → 重试原请求 → 返回数据"这一整条链路，对最初的调用者是完全透明的**——它只看到一个 promise，只是 resolve 得晚了一点。
> 这是**拦截器 + 重试队列**组合的最大价值：**把"认证"这个横切关注点从业务代码里彻底剥离**。

##### 7.5.2 拦截响应

**HTTP 响应拦截器**：

| 要点 | 说明 |
|---|---|
| 是什么 | **一个简单的函数，接收服务端响应的 promise 对象作为参数，最后同样返回一个 promise 对象** |
| 工作方式 | **每一个 `$http` 请求响应的 promise 对象都被传递到一个个拦截器，并在返还给最初调用者之前进行处理** |
| 典型实现 | **拦截器函数将 promise 的 `then()` 方法串联各个处理器，最后创建一个新的 promise 返回**；**可以通过这些处理器读取和修改 promise 对象** |

```javascript
function myInterceptor(promise) {
	return promise.then(function(response) {
		if (response.headers()['content-type'] == "text/plain") {
			response.data = $sanitize(response.data);
		};
		return response;
	});
}
```

> [!warning] 原文笔误
> "对每一个 **%http** 请求响应" —— 应为 **`$http`**（`%` 是 `$` 的误识别）。

##### 7.5.3 创建 `securityInterceptor` 服务

**目标**：**创建一个 `securityInterceptor` 服务与服务端响应的 promise 对象配合工作。**
**在拦截器中检查响应的 promise 对象是否包含被拒绝的 401 未认证错误，如果是，则创建一个新的 promise 重试之前的请求，以代替最初的 promise 返回给调用者。**

```javascript
angular.module('security.interceptor', ['security.retryQueue'])
// 不能直接注入到$http到拦截器，否则会导致循环依赖；而是注入$injector服务，再通过它获取$http服务
.factory('securityInterceptor', ['$injector', 'securityRetryQueue', function($injector, queue) {
  return function(promise) {
    //拦截器会监测401代码，通过处理器调用实现，第一个参数null表示不对成功处理的promise对象进行拦截
    return promise.then(null, function(originalResponse) {
	//当一个请求返回401时，拦截器会在securityRetryQueue服务添加一条记录，这个服务会在登录成功后处理这条记录，并重试失败请求
      if(originalResponse.status === 401) {
        // 当最初返回401时，会返回一个新的promise用于securityRetryQueue服务进行重试。如果服务端返回成功，则这个promise将被处理；
		// 而如果securityRetryQueue被取消或响应返回另一个错误，则promise会被拒绝。
        promise = queue.pushRetryFn('unauthorized-server', function retryRequest() {
          // We must use $injector to get the $http service to prevent circular dependency
          return $injector.get('$http')(originalResponse.config);
        });
      }
      return promise;
    });	
  };
}])

// 创建securityInterceptor作为服务，加入$http服务的responseInterceptors数组，这里通过securityInterceptor服务名称来指定，而不是对象，
// 因为它所依赖的服务在config代码块中还不存在
.config(['$httpProvider', function($httpProvider) {
  $httpProvider.responseInterceptors.push('securityInterceptor');
}]);
```

| 要点 | 说明 |
|---|---|
| **为什么用 `$injector.get('$http')`** | **不能直接注入 `$http` 到拦截器，否则会导致循环依赖**；**而是注入 `$injector` 服务，再通过它获取 `$http` 服务**（呼应 3.9.1 的 `retryInterceptor`） |
| **为什么只拦错误** | **`promise.then(null, function(originalResponse){...})`** —— **第一个参数 `null` 表示不对成功处理的 promise 对象进行拦截** |
| **401 判定** | **`originalResponse.status === 401`** |
| **重试手段** | **`queue.pushRetryFn('unauthorized-server', function retryRequest() {...})`** —— 返回新 promise 取代原 promise |
| **重放原请求** | **`$injector.get('$http')(originalResponse.config)`** —— 用原请求的 config 原样重放 |
| **注册方式** | **`$httpProvider.responseInterceptors.push('securityInterceptor')`** |
| **为什么传字符串而非对象** | **因为它所依赖的服务在 config 代码块中还不存在** —— config 阶段只能"登记名字"，运行时才由 injector 解析 |

**最终效果**：**最初调用者等待服务端返回响应时，会弹出登录窗口提示用户登录，最后重新发送队列中的请求。当最初调用者接收到成功的响应时，就会像一直处于已认证状态一样，继续执行下一步操作。**

> [!warning] 原文笔误
> 正文中 **"promsie"** 出现两次（应为 **promise**）。另："不能直接注入到 **$http 到**拦截器"语句不通，应为"**不能把 `$http` 直接注入到拦截器中**"。

#### 7.6 防止导航到安全受限路由

##### 7.6.1 纯客户端拦截不安全

> [!warning] 原文明确
> **使用客户端代码来防止受限路由的访问是不安全的。**
> **唯一安全的方式是：确保用户不能导航到应用的未授权页面，一旦访问就重载页面；服务端也会拒绝访问 URL。不过这种方式不理想，富客户端优势体现不出。**

##### 7.6.2 折中方案

- **既然能决定哪些数据显示给用户，当路由改变时，客户端可以直接停止导航到未授权的路由。**

##### 7.6.3 使用路由 `resolve` 函数

**机制**：**每一个通过 `$routeProvider` 服务定义的路由都包含一系列的路由 `resolve` 函数。**
**这些函数都会返回一个 promise 对象**——**成功导航到路由之前，这些对象必须被成功处理（resolved），否则取消导航**（呼应 6.3.7、6.3.8）。

```javascript
$routeProvider.when('/admin/users', {
	resolve: [security, function requireAdminUser(security) {
		var promise = security.requestCurrentUser();
		return promise.then(function(currentUser) {
			if (!currentUser.isAdmin()) {
				return $q.reject();
			}
			return currentUser();
		});
	}]
});
```

- **从 `security` 服务获取当前用户作为 promise**；**如果用户不是管理员，则 promise 会被拒绝**。

> [!warning] 原文这段代码有三处问题（照实标注，不要照抄）
> ① **数组注解缺引号**：`resolve: [security, function requireAdminUser(security) {...}]` —— 依赖数组里的依赖名**必须是字符串**，应为 **`['security', function requireAdminUser(security) {...}]`**；而且箭头函数形式还要额外注入 **`$q`**（代码里用了 `$q.reject()` 却没声明依赖）。
> ② **`return currentUser();`** —— `currentUser` 是**对象**不是函数，**加括号调用会抛 TypeError**；应直接 `return currentUser;`。
> ③ **`!currentUser.isAdmin()`** —— 前面 7.4.2 的 `security` 服务里，`isAdmin()` 是 **security 服务的方法**（`security.isAdmin()`），**不是 user 对象的方法**。此处写法与前面的服务定义**不一致**。
> ④ **原文自己承认的不足**：**唯一的不足是，用户无法再进行登录认证，整个路由会被中断。**

##### 7.6.4 让 `resolve` 失败也能重试（改进版）

**思路**：**这与处理服务器 HTTP 401 错误认证类似，也可以导航到一个路由之前重试失败的认证请求**——**只要添加重试项目到 `securityRetryQueue` 服务，只要路由 resolve 失败，在用户登录之后就会再一次尝试处理。**

```javascript
requireAdminUser: function() {
var promise = security.requestCurrentUser().then(function(userInfo) {
  if ( !security.isAdmin() ) {
	return queue.pushRetryFn('unauthorized-client', service.requireAdminUser);
  }
});
return promise;
}
```

**效果**：**只要非管理员用户想要访问某个带有 resolve 函数的路由，就会向 `securityRetryQueue` 服务添加一个新的项目，并触发 `security` 服务显示登录表单**；**用户就能以管理员用户登录，一旦登录 `requireAdminUser` 就会重试。**

> [!note] 两条防线汇总（本章收尾，复习用）
> | 层级 | 机制 | 失败后果 |
> |---|---|---|
> | **服务端** | 非 GET 请求校验身份与权限，不合法返回 **401** | **真正的安全边界** |
> | **`$http` 响应拦截器** | 401 → `queue.pushRetryFn` → 弹登录窗 → `retryAll()` | 请求被"暂停"后自动重放 |
> | **路由 `resolve`** | 非管理员 → `$q.reject()` 或 `pushRetryFn` | **取消导航**（地址栏不回退，见 6.3.8） |
> | **UI（`ng-show`/`ng-hide`）** | 隐藏无权限菜单 | **仅体验优化，不是安全措施** |

> [!question] 第 7 章自测
> 1. 为什么说"客户端安全"是个伪命题？（**只有服务端的数据才是安全的**）
> 2. 保护局部模板要设置哪三个响应头？
> 3. 为什么退出登录最安全的做法是刷新页面？（**彻底清空 `$templateCache` 等服务缓存**）
> 4. cookie 要设哪两个参数为 true？（**`httpOnly`、`secure`**）
> 5. XSS 最常见的成因是什么？（**用户内容未正确转义**）
> 6. `ng-bind-html` 的白名单会过滤什么？（**`<script>`、`<style>` 标签；`href`/`src`/`usemap` 等 URL 属性**）
> 7. JSON 注入的前缀是什么？为什么它能防住？（**`)]}',\n`**；**让响应变成非法 JS，`<script>` 加载后无法执行**）
> 8. XSRF 的 cookie 名和 header 名分别是什么？（**`XSRF-TOKEN` / `X-XSRF-TOKEN`**）
> 9. 为什么拦截器里要用 `$injector.get('$http')` 而不是直接注入？（**循环依赖**）
> 10. `securityRetryQueue` 的 `retryAll` / `cancelAll` 分别在什么时候调用？（**登录成功 / 登录取消**）
> 11. 路由 `resolve` 被拒绝会发生什么？地址栏会回退吗？（**取消导航；不会回退**）

---

### 第 8 章 创建自定义指令

> [!abstract] 本章主线
> **指令 是 AngularJS 最强大的功能，它是粘合"程序逻辑"与"HTML DOM"的胶水。**
> 全章推进：**什么是指令（8.1）** → **编译生命周期 compile / link（8.2）** → **指令定义对象（8.4）** → **改 DOM 的样式指令（8.5）** → **组件型指令 + 隔离作用域三种接口 `@`/`=`/`&`（8.6）** → **与 `ngModelController` 集成的校验指令（8.7）** → **异步校验（8.8）**。
> 记忆锚点：**编译函数只跑一次（无作用域），链接函数每次迭代都跑（有作用域）**。

#### 8.1 什么是 AngularJS 指令

##### 8.1.1 定位：业务逻辑与 DOM 之间的胶水

```
Business Logic														User interface
App Logic  Controller-------scopes---->Directives		Html
	Service  				<------digests-----
```

| 要点 | 说明 |
|---|---|
| 地位 | **指令是 AngularJS 最强大的功能** |
| 本质 | **它是粘合程序逻辑与 HTML DOM 的胶水** |
| 数据流 | **Controller / Service →（scopes）→ Directives → Html**；反向是 **digests** |

##### 8.1.2 价值与底层实现

- **指令通过扩展和自定义浏览器处理 HTML 的行为**，从而使**应用开发者或设计师可以将精力集中在应用的业务逻辑或视觉风格上**。
- **指令是声明式的，而不是通过和 DOM 进行交互实现的，开发效率高。**
- **在指令内部，会有低级代码来操作 DOM。**

| 条件 | DOM 操作类库 |
|---|---|
| **在 AngularJS 之前加载 jQuery** | **AngularJS 会将 jQuery 作为 DOM 操作类库** |
| **否则** | **AngularJS 会假定你没有使用 jQuery，它就会实现简化版的 jQuery，也就是 jqLite** |

> [!warning] 原文笔误
> 本节把 AngularJS 写成 **`AngluarJS`**（字母顺序有误）。

##### 8.1.3 指令的职责

**指令的职责是修改 DOM 结构，并将作用域和 DOM 连接在一起。** 即：

1. **既要操作 DOM，将作用域内的数据绑定到 DOM 节点上**；
2. **又要为 DOM 绑定事件，调用作用域内的对应方法。**

##### 8.1.4 在 HTML 标签中使用指令

**① 呈现形式**：**指令可以以 HTML 元素、属性、注释或 CSS 类等几种形式呈现。另外，任何指令都以多种格式识别。**

**② 示例**：

```html
<my-directive></my-directive>
<input my-directive>
<input class="my-directive>
```

| 要点 | 说明 |
|---|---|
| **命名规范** | **在 JS 中定义和调用指令时，指令名称必须使用驼峰式命名**，如 **`myDirective`** |
| HTML 侧 | 用**连字符**形式：`my-directive` |

> [!warning] 原文笔误
> 第三个示例 **`<input class="my-directive>` 缺少右引号**，应为 `<input class="my-directive">`。

#### 8.2 指令的编译生命周期

**① 编译流程**：**当 AngularJS 编译一个 HTML 模板时，它会遍历浏览器提供的 DOM 树，尝试参照已注册的指令集来匹配每个元素、属性、注释以及 CSS 类。每当匹配一个指令时，AngularJS 就会调用该指令的编译函数，该函数会返回一个链接函数。AngularJS 会收集所有的链接函数。**

**② 编译时没有作用域**：**编译工作是在作用域之前执行的，所以在编译函数中没有任何可用的作用域。**

**③ 链接阶段**：**一旦所有指令都被编译完成，AngularJS 就会创建作用域，然后通过调用每个指令对应的链接函数将指令和作用域连接起来。在连接阶段，作用域已经被附加到指令上，所以链接函数可以将作用域和 DOM 绑定起来。**

**④ 性能含义**：**编译阶段通常做一些优化工作，有可能指令的几乎所有工作都会在链接函数中完成。对于重复指令（如 `ng-repeat` 内部），指令的编译函数只会被调用一次，但链接函数在每次迭代时都会被调用，每次迭代对应的数据也会随之变化。**

**⑤ 编译阶段图示**：

```
模板																	编译步骤
<ul my-dir>														myDir编译函数
	<li ng-repeat="obj in objs" my-dir>				ngRepeat编译函数
	</li>																myDir编译函数
</ul>
```

**⑥ 链接阶段图示**：

```
模板																	编译步骤
<ul my-dir>														myDir链接函数
<!-- <li ng-repeat="obj in objs" > -->					ngRepeat链接函数
	<li my-dir></li>												myDir链接函数
	<li my-dir></li>												myDir链接函数
	<li my-dir></li>												myDir链接函数
</ul>
```

> [!info] 建议复习原书图表：第 8 章 - 编译阶段 vs 链接阶段调用次数对比图
> 核心结论：**`myDir` 的编译函数在整个模板里只被调用 1 次，而它的链接函数在 `ng-repeat` 的每一次迭代中各被调用 1 次。**
> **推论（可直接用于性能优化）：如果指令中有一些不依赖于作用域数据的复杂功能，那么这些功能应该放在编译函数中，这样该功能只会被调用一次。**

> [!warning] 原文编号跳号
> 本章从 **8.2 直接跳到 8.4**，**没有 8.3 节**（语料中也没有）。**如实标注缺失，不做补写。**

#### 8.4 定义指令

##### 8.4.1 注册方式

- **每个指令都必须在模块上注册。定义指令的方法是在模块上调用 `directive()` 方法**，调用时需要传递**指令的标准名称**和**一个返回指令的工厂函数**。

```javascript
angular.module('app', []).directive('myDir', function() {
	return myDirectiveDefinition;
});
```

| 要点 | 说明 |
|---|---|
| 工厂函数 | **可以注入服务以便指令使用** |
| 指令定义对象 | **它包含的字段告诉编译器该指令要做什么** |
| **声明式字段** | 例如 **`replace: true`**（告知编译器使用模板替换原有的元素） |
| **命令式字段** | 例如 **`link: function(...)`**（为编译器提供了链接函数） |

##### 8.4.2 指令定义对象的全部字段（必背表）

| 字段 | 描述 |
|---|---|
| **`name`** | 指令名称 |
| **`restrict`** | 指令可以使用哪些标签形式 |
| **`priority`** | 提示编译器该指令执行的顺序（优先级） |
| **`terminal`** | 编译器是否在该指令之后继续编译其他指令 |
| **`link`** | 定义指令与作用域链接起来的链接函数 |
| **`template`** | 用于生成指令标签的字符串 |
| **`templateUrl`** | 指向指令模板的 URL 地址 |
| **`replace`** | 是否使用模板内容替换指令的现有元素 |
| **`transclude`** | 是否为指令模板和编译函数提供指令元素中的内容 |
| **`scope`** | 是否为指令创建一个新的子作用域，还是创建一个独立作用域 |
| **`controller`** | 一个作为指令控制器的函数 |
| **`require`** | 设置要注入当前指令链接函数中的其他指令的控制器 |
| **`compile`** | 定义编译函数；**编译函数会操作原始 DOM，而且会在没有提供 `link` 设置的情况下创建链接函数** |

> [!warning] 原文笔误
> 表格里 `controller` 的描述写成"一个**座位**指令控制器的函数" —— 应为**作为**。

#### 8.5 使用指令修改按钮样式

##### 8.5.1 动机

**原始代码使用 CSS 保证美观**：

```html
<button type="submit"  class="btn btn-primary btn-large">Click me!</button>
```

- **可以定义一个指令包含这些 CSS，不用每次都写这些 CSS**。

##### 8.5.2 编写一个按钮指令（原文原样保留）

```javascript
// myModule是已经定义好的
myModule.directive('button', function() {
	return {
		restrict: 'E'
		compile: function(element, attributes) {
			element.addClass('btn');
			if (attributes.type == 'submit') {
				element.addClass('btn-primary');
			}
			if (attribute.size) {
				element.addClass('btn-'+attributes.size);
			}
		}
	};
});
```

```html
<button type='submti' size='large'>Submit</button>
```

##### 8.5.3 要点解读

| 要点 | 说明 |
|---|---|
| 名称与限制 | **指令名称是 `'button'`，被限制只能以元素形式出现（`restrict: 'E'`）** —— 表示**该指令会在 AngularJS 编译器遇到任何 `button` 元素时被执行**，即**给标准 button 追加了自定义行为** |
| 剩余部分 | **就是一个编译函数**，**会在编译器匹配到按钮指令时被调用** |
| `element` | **编译函数的 `element` 元素就是一个 jQuery 对象，引用指令对应的 DOM 元素** |
| `attributes` | **可以使用注入的属性参数来获取元素的属性值** |
| 逻辑 | **根据元素的属性给元素追加 CSS 类**：`type == 'submit'` → `btn-primary`；`size` 存在 → `btn-<size>` |

##### 8.5.4 为什么全放在 compile 里

- **这个指令在编译函数中完成所有操作，完全没有用链接函数。**
- **原因：对元素的修改完全没有依赖绑定在元素上的作用域数据。**
- **反例**：**也可以将这些功能全部挪到链接函数中**，这样**如果按钮出现在 `ng-repeat` 循环中，那么每次迭代都会调用 `addClass()` 方法**。
- **放在编译函数中只会被调用一次，而 `ng-repeat` 指令只会简单复制按钮。**

> [!warning] 原文代码笔误（三处）
> ① **`restrict: 'E'` 后面漏了逗号**，应为 `restrict: 'E',` —— 照抄会语法错误。
> ② **`if (attribute.size)`** —— 应为 **`attributes.size`**（前面是 `attributes`，这里漏了 `s`）。
> ③ 使用示例 **`<button type='submti' ...>`** —— **`submti` 应为 `submit`**（字母颠倒），照抄则 `btn-primary` 不会加。

#### 8.6 理解 AngularJS 的组件指令

**指令最强大的功能之一就是能让你创建自己的领域特定标签。** 例如**可以创建一个 `<user>` 元素来显示用户信息**。

##### 8.6.1 编写一个分页指令

###### 8.6.1.1 目标标签

```html
<pagination num-pages="tasks.pageCount"  current-page="tasks.currentPage">
</pagination>
```

- **Bootstrap CSS 类提供一个分页组件**，把它编写为一个**可复用的组件指令**。

###### 8.6.1.2 模板

**分页组件需要生成一些 HTML 标签替换指令标签，最简单的办法就是为指令使用模板。**

```html
<div class="pagination">
<ul>
	<li ng-class="{disabled:noPrevious()}">
		<a ng-click="selectPrevious()">Previous</a>
	</li>
	<li ng-repeat="page in pages"	ng-class="{active: isActive(page)}">
		<a ng-click="selectPage(page)">{{page}}</a>
	</li>
	<li ng-class="{disabled: noNext()}">
		<a ng-click="selectNext()">Next</a>
	</li>
</ul>
</div>
```

| 要点 | 说明 |
|---|---|
| 模板依赖 | **使用了一个名为 `pages` 的数组和一些辅助函数**，如 **`selectPage()`** 和 **`noNext()`** |
| 放哪 | **它们要被放置在一个作用域内以便模板可以接收到这些内容**，**但它们不应该在某个具体分页组件的作用域内出现** |
| **解法** | **可以要求编译函数为模板创建一个独立的作用域** |

###### 8.6.1.3 从父作用域中隔离指令

**① 为什么要隔离**：**无法知晓在指令的具体使用场景中作用域会包含什么内容，因此定义一个开放接口的指令是一种很好的做法。这样可以保证指令不依赖于具体使用场景的作用域，也不会被作用域的任何属性影响。**

**② `scope` 的三个设置选项**：

| 选项 | 行为 | 定义语句 |
|---|---|---|
| **a** | **复用组件具体使用位置所在的作用域**（**默认设置**） | **`scope: false`** |
| **b** | **创建一个子作用域，该作用域原型继承自组件具体使用位置所在的作用域** | **`scope: true`** |
| **c** | **创建一个独立的作用域，该作用域没有原型继承，所以与其父作用域完全隔离** | **`scope: {....}`**（给 `scope` 属性传递一个对象） |

**推荐使用 c**：**要将组件模板与应用的其他部分完全解耦，这样它们之间就不存在数据泄露的风险，所以会使用独立作用域。**

```
			Parent	Scope						Parent Scope
prototype ↑        ↑$Parent						↑ 
				 ↑		  ↑										↑$Parent
			Child   Scope						Isolated Scope	--- widget directive
```

> [!warning] 关于 `$parent`
> **虽然独立作用域与其父作用域不存在原型继承关系，但仍然可以通过 `$parent` 属性来访问父作用域。**
> **不建议使用该属性，这样会破坏隔离**（呼应 1.4.3 对 `$parent` 的警告）。

**③ 需要显式声明映射**：**由于指令作用域与父作用域完全隔离开来，所以需要明确指定父作用域与独立作用域之间的数据映射关系**，**通过在指令元素的属性上使用 AngularJS 表达式实现**。

**④ 三种隔离作用域接口（必背）**：

> [!note] 定义方式
> **定义元素属性与独立作用域之间的关系，共有 3 种接口：插入 `@`、数据绑定 `=` 和表达式 `&`。**
> **在指令定义中会以名-值对的方式定义这些接口。**
> **通过监视来使用属性表达式与模板作用域中的属性保持同步**——这种同步**可以手动设置，也可以要求 AngularJS 来实现**。

```javascript
scope: {
	isolated1: '@attribute1',
	isolated2: '=attribute2',
	isolated3: '&attribute3',
}			
```

- **此处为独立作用域定义了 3 个字段，AngularJS 会将具体指令元素上的特定属性映射到对应的字段上。**

**⑤ 省略属性名的简写**：**如果定义字段值时省略了属性名称，那么就表示该映射属性与对应的独立作用域字段名完全一致。**

```javascript
scope: {isolated1: '@'}
```

- **上句属性名就是 `isolated1`。**

###### 8.6.1.4 使用 `@` 插入属性

**① 语义**：**`@` 表示 AngularJS 会将特定属性的值插入作用域**；**当模板属性值发生变化时，也会同步更新独立作用域中的对应属性**。
**插入是用花括号 `{{}}` 包裹父作用域中的属性值，生成一个字符串来插入。**

> [!warning] 常见误解（原文明确指出）
> **一种常见误解是，以为插入的对象还是原来那个对象，而实际上插入永远返回字符串。**
> **假设有一个对象 `user` 有一个属性 `username`，那么插入 `user` 对象就会转换为一个字符串，无法再访问这个字符串的 `username` 属性。**

**② 示例（原文原样保留）**：

```html
<!doctype html>
<html ng-app='myApp'> 
 <head>   

 </head> 
 <body>     
  
 <div ng-controller="listCtrl">   
    <input type="text"  ng-model="t" />
	 <kid title="{{t}}" >  //这个必须指定的，这里的title是指令里scope的@对应的，t就是控制域scope下的
	    <span>我的angularjs</span>
	</kid>
</div> 
<script type="text/javascript" src="angular.js"></script>
<script type="text/javascript" src="main05.js"></script>
</body></html>
```

```javascript
var myApp=angular.module('myApp',[]);
myApp.controller('listCtrl',function($scope){
   $scope.logchore="motorola";
});


myApp.directive('kid',function(){
	return {
		'restrict':'E',
		scope:{
			title:"@"
		},
		template:'<div >{{title}}</div>'
		
	}
});
```

- **在输入框输入数字会绑定到指令模板（`template:'<div>{{title}}</div>'`）的 `title` 中。**

> [!warning] 原文代码笔误
> `<kid title="{{t}}" >` **缺少结束标签对应的属性引号闭合问题不大**，但注意：**注释里写"t 就是控制域 scope 下的"，而控制器里定义的是 `$scope.logchore`，并没有 `t`** —— **`t` 是靠 `ng-model` 动态创建到作用域上的**，这点原文没说明，容易困惑。

###### 8.6.1.5 使用 `=` 绑定数据

**语义**：**`=` 表示 Angular 会保持特定属性表达式与独立作用域属性值双向同步。**
**这是一种**双向绑定**，允许对象和值在组件内外直接映射。**

**示例（原文原样保留）**：

```html
<div ng-controller="listCtrl">   
    <input type="text"  ng-model="t" />
	 <kid title="t" > //和上面相比，这个直接赋值等于scope域下的t了
	    <p>{{title}}</p>
	    <span>我的angularjs</span>
	</kid>
</div> 
```

```javascript
myApp.directive('kid',function(){
	return {
		'restrict':'E',
		scope:{
			title:"="
		},
		template:'<div >{{title}}</div>'
		
	}
});
```

> [!note] `@` vs `=` 一句话区分
> | | `@` | `=` |
> |---|---|---|
> | 写法 | `title="{{t}}"` | `title="t"` |
> | 传入的是什么 | **插值后的字符串** | **父作用域上那个对象的引用** |
> | 方向 | **单向（父 → 子）** | **双向同步** |
> | 能否传对象 | **不能**（永远变字符串） | **能** |

###### 8.6.1.6 使用 `&` 提供一个回调表达式

**语义**：**`&` 表示属性中设置的表达式会被当成作用域中的一个函数，当属性被调用时，该表达式函数就会被执行。**
**这个接口可以用来创建组件的回调函数。**

###### 8.6.1.7 实现分页组件

**① 指令定义（原文原样保留）**：

```javascript
myModule.directive('pagination', fucntion() {
	return {
		retrict:'E',
		scope: {
			numPages: '=',
			currentPage: '=',
		},
		template: ...,
		replace: true,
...
```

- **组件使用独立作用域**，包含 **`numPages`** 和 **`currentPage`** 两个字段，分别绑定在 **`num-pages`** 和 **`current-page`** 属性上。
- **指令元素会被 `template` 里的内容直接替换掉。**

**`template` 内容**：

```html
<div class="pagination">
<ul>
	<li ng-class="{disabled:noPrevious()}">
		<a ng-click="selectPrevious()">Previous</a>
	</li>
	<li ng-repeat="page in pages"	ng-class="{active: isActive(page)}">
		<a ng-click="selectPage(page)">{{page}}</a>
	</li>
	<li ng-class="{disabled: noNext()}">
		<a ng-click="selectNext()">Next</a>
	</li>
</ul>
</div>
```

**② 链接函数（接 ①，原文原样保留）**：

```javascript
link: function(scope) {
	scope.$watch('numPages', function(value)) {
		scope.pages = [];
		for (var i=1 ; i<value ; i++) {
			scope.pages.push(i);
		}
		if (scope.currentPage > value) {
			scope.selectPage(value);
		}
	});
	...
	scope.isActive = function(page) {
		return scope.currentPate == page;
	};
	
	scope.selectPage = function(page) {
		if (!scope.isActive(page)) {
			scope.currentPage = page;
		}
	}
	..
	scope.selectNext = function() {
		if (!scope.noNext()) {
			scope.selectPage(scope.currentPage+1);
		}
	}
}
```

| 要点 | 说明 |
|---|---|
| `$watch` | **链接函数在 `numPages` 上设置了一个监视（`$watch`）**，并**根据 `numPages` 的属性值来创建分页数组** |
| 辅助函数 | **另外还为独立作用域增添了各种在指令模板中使用的辅助函数**（`isActive`、`selectPage`、`selectNext`） |
| 边界处理 | **`if (scope.currentPage > value) { scope.selectPage(value); }`** —— 总页数变少时把当前页拉回最后一页 |

> [!warning] 原文代码笔误（本节密集）
> ① **`fucntion()`** 应为 **`function()`**。
> ② **`retrict:'E'`** 应为 **`restrict:'E'`**。
> ③ `scope: {...}` 里 **`currentPage: '=',`** 尾部多了一个**尾逗号**（在旧 IE 中会报错，现代浏览器可接受）。
> ④ **`scope.$watch('numPages', function(value)) {`** —— **括号错位**，应为 `function(value) {` 然后 `});`。
> ⑤ **`scope.currentPate`** 应为 **`scope.currentPage`**（`Page` 打成 `Pate`）——**这会导致 `isActive` 永远返回 false**。
> ⑥ 循环 **`for (var i=1; i<value; i++) push(i)`** —— 结果是 `[1..value-1]`，**最后一页 `value` 不会被生成**（应为 `i<=value`）。**这是逻辑 bug，如实标注。**

> [!warning] 原文编号跳号
> 8.6.1 下从 **"7、实现分页组件"** 直接跳到 **"9、为指令添加分页跳转回调"**，**没有第 8 项**。**如实标注缺失。**

###### 8.6.1.8 为指令添加分页跳转回调（原文编号 9）

**① 需求**：**为组件提供一个回调函数或表达式，在分页跳转时执行**——**可以为指令设计一个新的属性，然后使用 `&` 将其映射到独立作用域上**。

```html
<pagination num-pages="..."  current-page="..." on-select-page="selectPage(page)">
```

- **只要发生分页跳转，指令就调用 `selectPage(page)`，并为其传递新的分页序号作为参数。**

**② 实现**：**在独立作用域的定义中追加一个字段**：

```javascript
scope: {
	...
	onSelectPage: '&'
}
```

- **独立作用域中就有了一个 `onSelectPage()` 函数，当这个函数被调用时，它就会执行 `on-select-page` 属性上传递的表达式。**

#### 8.7 创建一个自定义验证指令

**需求**：**密码确认框检查用户输入的密码是否一致。** 创建一个**自定义的验证指令**，**该指令可以应用到 input 元素上，以检查某个 input 元素的模型值与另一个 input 的值是否一致**。

```html
<form name="passwordForm">
	<input type="password"	name="password"	ng-model="user.password">
	<input type="password"   name="confirmPassword"		ng-model="confirmPassword"	validate-equals="user.password">
</form>
```

| 要点 | 说明 |
|---|---|
| **必须集成** | **这个自定义的验证指令必须与 `ngModelController` 集成，以便提供一致的验证体验** |
| **如何暴露** | **可以通过给 `form` 和 `input` 设置 `name` 来将 `ngModelController` 暴露给作用域**（呼应 5.5.2） |
| 收益 | **这样就可以访问控制器中的模型验证方法了** |

##### 8.7.1 需要其他指令的控制器

| 要点 | 说明 |
|---|---|
| 场景 | **验证指令需要访问 `ngModelController`，`ngModelController` 是 `ngModel` 的控制器** |
| 方式 | **可以在指令定义的 `require` 字段中指定需要的控制器** |
| 类型 | **这个字段接受字符串或字符串数组，每个字符串必须是所需控制器对应的指令名称** |
| **注入位置** | **当所需的指令被找到之后，该指令的控制器会被注入自定义指令的链接函数中，作为第 4 个参数** |

```javascript
require: 'ngModel',
link: function(scope, element, attrs, ngModelController) {...}
```

- **如果需要多个控制器，那么第 4 个参数将会是一个由所需控制器按顺序（`require` 字段中的排列顺序）组成的数组。**

> [!note] 链接函数签名（必背）
> **`link(scope, element, attrs, ctrl1, ctrl2, ...)` 或 `link(scope, element, attrs, [ctrl1, ctrl2])`**
> 前三个固定：**作用域、jQuery/jqLite 元素、属性集合**。

##### 8.7.2 可选的依赖控制器

- **`require` 字段中的控制器可设置为可选，方式是在指令名称前加一个 `?`**，如 **`require: '?ngModel'`**。
- **这样，如果对应的指令尚不存在，那么第 4 个参数将会是 `null`（不再报错）。**
- **如果自定义指令依赖多个外部控制器，那么注入的控制器数组中对应的值将会是 `null`。**

##### 8.7.3 查找祖先元素的控制器

| 前缀 | 含义 |
|---|---|
| **`^`** | **如果允许所需的指令控制器存在于当前元素上，或者也可以存在于当前元素的任意祖先元素上，那么可以在指令名前加 `^`**，如 **`require: '^ngModel'`**；**这样编译器就会从包含当前指令的元素开始向上查找，并返回第一个匹配的控制器** |
| **组合 `^?`** | **可以组合使用可选前缀和祖先前缀**，如 **`'^?form'`** —— **这样就可以查找 `form` 指令的控制器，即使 `ng-model` 指令没有将自己注册到 `form` 元素上，也是可以的** |

> [!warning] 原文笔误
> 本小节把 `require` 写成了 **`required:'^ngModel'`** —— **字段名应为 `require`**（不是 `required`），且**前缀写成了一个中文弯引号 `’^'`**，照抄会失败。

##### 8.7.4 使用 `ngModelController`

**拿到了 `ngModelController`，就可以用它的 API 来给 input 元素设定验证方法。这类指令的通用方法**：

| API | 说明 |
|---|---|
| **`$parsers`** | **input 的值发生变化时会被依次调用的函数管线** |
| **`$formatters`** | **模型发生变化时会被依次调用的函数管线** |
| **`$setValidity(validationErrorKey, isValid)`** | **用于设置模型验证结果的函数，参数中设定了验证错误时的标识** |
| **`$valid`** | **如果验证通过，则值为 `true`** |
| **`$error`** | **包含验证错误信息的对象** |

- **`$parsers`、`$formatters` 都是接收前一个函数的输出值**；**这些函数中放置验证逻辑，并会调用 `$setValidity`**。

> [!warning] 原书参数顺序与 AngularJS 实际 API 不一致（如实标注）
> 原文表格写的是 **`$setValidity(val, idationErrorKey)`**（先布尔值、后错误键），但**实际 AngularJS API 是 `$setValidity(validationErrorKey, isValid)`**（**先错误键、后布尔值**）。
> 8.7.5 的实际代码 `$setValidity('euqal', valid)` 用的是**先键后值**的顺序，与表格**自相矛盾**。另外表格里 **`idationErrorKey`** 明显是 `validationErrorKey` 被截断了首字母。**按"先键后值"使用。**

##### 8.7.5 实现自定义指令

```javascript
module.directive('validateEquals', function() {
	return {
		require: 'ngModel',
		link: function(scope, elm, attrs, ngModelCtrl) {
			function validateEqual(myValue) {
				var valid = (myValue == scope.$eval(attrs.validateEquals));
				ngModelCtrl.$setValidity('euqal', valid);
				return valid? myValue:undefined;
			}
			
			ngModelCtrl.$parsers.push(validateEqual);
			ngModelCtrl.$formatters.push(validateEqual);
			
			scope.$watch(attrs, validateEquals, function() {
				ngModelCtrl.$setViewValue(ngModelCtrl.$viewValue);
			});
		}
	};
});
```

| 步骤 | 说明 |
|---|---|
| ① 校验函数 | **`validateEqual(myValue)`**：**比较传入的值与属性表达式指定的值是否相等**（用 **`scope.$eval(attrs.validateEquals)`** 求值） |
| ② 注册到管线 | **将函数压入 `$parsers` 和 `$formatters` 管线** —— **每次模型值或输入值发生变化时都会调用该验证函数** |
| ③ 无效返回值 | **`return valid ? myValue : undefined;`** —— 无效时返回 `undefined`（见 8.8.5 通用规则） |
| ④ 监视参考模型 | **从链接函数的 `attrs` 参数中获取属性表达式（`validateEquals`），为其设置一个监视器** |
| ⑤ 手工触发 | **当该模型发生变化时，可以通过 `$setViewValue()` 手工触发 `$parsers`** —— **这样就确保了任何对相关的模型修改都会触发执行所有可能的 `$parsers`** |

> [!warning] 原文代码问题（照实标注）
> ① **`$setValidity('euqal', valid)`** —— 错误键 **`euqal` 拼写有误**，应为 **`equal`**。
> ② **`scope.$watch(attrs, validateEquals, function() {...})`** —— **第一个参数传了整个 `attrs` 对象而非表达式字符串**，且**第二个参数 `validateEquals` 是属性名字符串不是函数**。正确形式应是：
> ```javascript
> scope.$watch(attrs.validateEquals, function() {
> 	ngModelCtrl.$setViewValue(ngModelCtrl.$viewValue);
> });
> ```
> ③ 正文里把 `$setViewValue` 写成 **`$setViewValeu`**（字母颠倒）。

#### 8.8 创建一个异步模型验证器

##### 8.8.1 场景

- **有些验证只有与远程服务交互才能完成**，这时**由于是异步的，给模型验证增加了复杂度**。
- 例子：**管理员检查 e-mail 是否被占用**，创建一个 **`uniqueEmail` 指令**，**该指令会通过后端服务器来检查 e-mail 地址是否被占用**。

```html
<input ng-model="user.email" unique-mail>
```

> [!warning] 原文命名不一致
> 正文说指令叫 **`uniqueEmail`**，但使用示例写的属性是 **`unique-mail`**（对应指令名 **`uniqueMail`**）。**两者不一致**，照抄会导致指令不生效。

##### 8.8.2 实现（原文原样保留）

```javascript
myModule.directive('uniqueEmail', ["Users", function(Users) {
	return {
		require: 'ngModel',
		link: function(scope, eleemnt, attrs, ngModelCtrl) {
			var original;
			ngModelCtrl.$formatters.unshift(function(modelValue) {	
				original = modelValue;
				return modelValue;
			});
			
			ngModelCtrl.$parsers.push(function(viewValue) {
				if (viewValue && viewValue !== original) {
					Users.query({email: ViewValue}, function(users) {
						if (users.length == 0) {
							ngModelCtrl.$setValidity('uniqueEmail', true);
						} else {
							ngModelCtrl.$setValidity('uniqueEmail', false);
						}
					});
					return ViewValue;
				}
			});
		}
	};
}]);
```

| 要点 | 说明 |
|---|---|
| **为什么用 `$formatters.unshift`** | **在 `$formatters` 中追加的函数用来跟踪模型中设置的 input 的默认值**；**这样避免用户输入与原始值一样的内容时向服务器发送请求** |
| **判断条件** | **`viewValue !== original`** |
| **异步查询** | **`Users.query({email: viewValue}, function(users){...})`** —— 命中 0 条 → `$setValidity('uniqueEmail', true)`；否则 `false` |
| **触发时机** | **`$parsers` 方法向服务器发送检查，也就是用户修改了 input 的时候作为了检查** |
| **模型改动不算** | **如果 input 通过模型做了修改，则认为应用的业务逻辑保证了这是一个合法的 email 地址** —— 例如**加载一个用户信息进行修改，那么该用户 e-mail 地址即使在数据库中已存在，也可以通过验证** |

##### 8.8.3 通用规则

> [!note] 无效时返回什么（必背）
> **通常在验证函数中，如果验证非法，则返回 `undefined`，会阻止模型去更新未通过验证的值。**

> [!warning] 原文笔误 + 语料截断
> ① **`function(scope, eleemnt, attrs, ngModelCtrl)`** —— **`eleemnt` 拼写有误**（应为 `element`）。
> ② 两处 **`ViewValue`**（大写 V）应为 **`viewValue`** —— **JS 区分大小写，`ViewValue` 是未定义变量**，照抄会 `ReferenceError`。
> ③ **语料在本节末尾截断**：最后一行只剩 **`viewValue !== original表示`** —— **句子未完成，原文本身到此结束**。**如实标注，不做补写。**

> [!question] 第 8 章自测
> 1. 指令的两个职责是什么？（**修改 DOM 结构 + 把作用域和 DOM 连起来**）
> 2. 编译函数与链接函数的调用次数差别？为什么 compile 里没有作用域？
> 3. 指令定义对象有哪些字段？（**name / restrict / priority / terminal / link / template / templateUrl / replace / transclude / scope / controller / require / compile**）
> 4. `restrict: 'E'` 是什么意思？按钮指令为什么把工作全放 compile？
> 5. `scope` 的三个选项分别是什么？（**`false` 复用 / `true` 原型继承子作用域 / `{...}` 独立作用域**）
> 6. `@` / `=` / `&` 三种接口各干什么？`@` 最大的坑是什么？（**永远返回字符串**）
> 7. `require` 的控制器被注入到 link 的第几个参数？（**第 4 个**）
> 8. `?` 和 `^` 前缀各是什么意思？组合怎么写？（**`^?form`**）
> 9. `$setValidity` 的参数顺序到底是什么？（**先错误键、后布尔值**；原书表格写反了）
> 10. 验证函数判定非法时应该返回什么？（**`undefined`**）

---

### 第 9 章 创建高级指令

> [!abstract] 本章主线
> 全章只讲一件事：**嵌入（transclude）**——把指令的原始内容"搬家"到模板里的某个位置，同时**带着它原来的作用域一起搬**。
> 前半讲概念与 `transclude: true / 'element'` + `ng-transclude`（9.1），后半讲底层的**嵌入函数**与 **`$compile` 服务**（9.2）。

> [!warning] 语料严重不全（先声明）
> 本章语料**仅约 2 989 字符**，是全书**最短的一章**（对比第 1 章约 15.8k、第 7 章约 17.8k）。
> 语料**在 9.2.4 处戛然而止**（最后一句只剩 `compile: function(element, attrs, transcludeFn) {`），**9.2.4 之后的内容完全缺失**。
> 判断为**抽取不全**，**未做任何补写**。

#### 9.1 使用嵌入

**定义**：**当将元素从 DOM 中的一个地方移动到另一个地方时，必须说明与其关联的作用域如何变化。**

| 方案 | 说明 |
|---|---|
| 简单直接的办法 | **为该元素关联其"新位置"定义的新作用域** |
| **问题** | **这样可能会影响应用逻辑，因为元素无法再访问其原始作用域中的数据** |
| **嵌入（transclude）** | **这种"移动元素时将其关联作用域一起移动"的方法就称为嵌入** |

##### 9.1.1 在指令中嵌入

**触发条件**：**当一个指令的原始标签内容被新元素替换，但同时又需要在新元素的某些地方用到原始内容时，就必须使用嵌入。**

**例子：`ng-repeat`**——**它会嵌入和克隆它的原始元素**，**按照迭代元素列表复制出多个嵌入元素的副本**，**每个副本都关联一个新作用域**，**该作用域是原始元素作用域的子作用域**。

##### 9.1.2 在独立作用域的指令中使用嵌入

- **`ng-repeat` 比较特殊，它先克隆自己的副本，再进行嵌入。**
- **嵌入最常见的做法是：创建一个由模板组成的指令，然后在模板中的某个位置插入原始元素的内容。**

##### 9.1.3 创建一个使用嵌入的提示指令（`alert`）

**① 用法**：**`alert` 元素内容包含在 alert 指令中显示的信息**，这种情况**就要将 alert 嵌入指令模板**。要显示一组提示信息，可以使用 `ng-repeat` 指令：

```html
<alert type="alert.type" close="closeAlert($index)" ng-repeat="alert in alerts">
	{{alert.msg}}
</alert>
```

- **`close` 属性包含的表达式会在用户点击关闭 alert 时执行。**

**指令实现（原文原样保留）**：

```javascript
myModule.directive('alert', function() {
	return {
		restrict: 'E',
		replace: true,
		transclude: true,
		template: '<div class="alert alert-{{type}}">'+'<button tpye="button" class="close"'+'ng-click="close()">&times;'+'</button>'+'<div ng-transclude></div>'+'</div>',
		scope: {type:'=', close: '&'}
	};
});
```

**② `replace` 的作用**：

| 情况 | 行为 |
|---|---|
| **只提供 `template` 没 `replace`** | **编译器将模板追加到指令元素中** |
| **使用 `replace: true`** | **`replace` 属性告诉编译器使用 `template` 字段的模板来替换原始的指令元素**；**编译器同时将原始元素上的所有属性复制到模板元素上** |

**③ `transclude` 的两个取值**：**`transclude` 要么是 `true`，要么是 `'element'`。告诉编译器取出原始 `<alert>` 元素的内容，保证其在嵌入模板时可用。**

| 取值 | 含义 |
|---|---|
| **`transclude: true`** | **指令元素的内容（子元素）会被嵌入**；**模板替换了指令元素，然后嵌入元素内容** |
| **`transclude: 'element'`** | **整个元素会被嵌入，包括那些尚未编译的属性指令**；**`ng-repeat` 就是这种模式** |

**④ 用 `ng-transclude` 指定插入位置**：**`ng-transclude` 得到嵌入元素，然后将嵌入元素追加到模板元素中 `ng-transclude` 所在的位置。**

> [!warning] 原文代码笔误
> 模板字符串里 **`<button tpye="button"`** —— **`tpye` 应为 `type`**（字母颠倒）。
> 另外注意：**`scope: {type:'=', close: '&'}` 是独立作用域**，但**被嵌入的内容（`{{alert.msg}}`）并不使用这个独立作用域**——这正是 9.1.4 要讲的。

##### 9.1.4 理解嵌入作用域（**本章最该记住的一节**）

**① 基本事实**：**所有经过 AngularJS 编译的 DOM 元素都有一个与其关联的作用域。**
**大多数情况下，DOM 元素关联的作用域都不是该元素直接定义的，而是从它们的祖先元素那里继承的。**

**② 哪些指令会创建新作用域**：**在指令定义时指定 `scope` 属性则会创建一个新的作用域。只有少数指令定义了新的作用域**，具体包括：

| 会创建新作用域的指令 |
|---|
| **`ng-controller`** |
| **`ng-repeat`** |
| **`ng-include`** |
| **`ng-view`** |
| **`ng-switch`** |

- **这些指令全部创建了从父作用域原型继承而来的子作用域。**

**③ 嵌入作用域规则（核心结论）**：**当元素被嵌入模板中某个位置时，它们会带着之前绑定在它们身上的原始作用域一起迁徙。**
**嵌入元素会绑定一个新的作用域，而该作用域继承自该元素当初诞生所在的作用域。**

> [!note] 记忆锚点：为什么 `alert` 里能读到 `alert.msg`
> `<alert ... ng-repeat="alert in alerts"> {{alert.msg}} </alert>` 中：
> - `ng-repeat` **先**创建了子作用域（上面有 `alert` 变量）；
> - `alert` 指令的 `scope: {type:'=', close:'&'}` 创建的是**独立作用域**，但**它只作用于指令自己的模板**；
> - **`{{alert.msg}}` 是被嵌入的内容，它绑定的是"诞生时"的那个 `ng-repeat` 子作用域**，**不是**指令的独立作用域。
> **结论：嵌入内容看的是"出生地"的作用域，不是"落脚地"的作用域。** 这是 transclude 与"直接把内容写进模板"的根本差别。

> [!warning] 原文笔误
> 指令列表里写的是 **`ng-swtich`** —— 应为 **`ng-switch`**（字母颠倒）。

#### 9.2 创建和使用嵌入函数

**① 本质**：**Angular 中可以使用嵌入函数实现嵌入，嵌入函数实际上就是调用 `$compile` 服务创建的链接函数。**

**② 当一个指令要求嵌入时，Angular 会从 DOM 中提取对应的嵌入元素，然后对它编译**，大致如下（原文原样保留）：

```javascript
var elementsToTransclude = directiveElement.contents();
directiveElement.html('');
var transcludeFunction = $compile(elementsToTransclude);
```

| 行 | 作用 |
|---|---|
| 第 1 行 | **获取到了请求嵌入的指令元素的内容** |
| 第 2 行 | **清空指令元素** |
| 第 3 行 | **编译嵌入内容以生成一个嵌入函数，该函数会返回给指令以供其使用** |

##### 9.2.1 使用 `$compile` 创建一个嵌入函数

- **Angular 的编译器对外以 `$compile` 服务形式暴露出来**，**只需传递一个 DOM 节点列表（或者一个可被解析的 DOM 节点的字符串）作为参数即可**。

```javascript
var linkingFn = $compile('<div som-directive>Some {{"ted"}} values </div>');
```

- **返回一个链接函数**；**调用该链接函数，传递一个作用域作为参数，则会生成一个编译后绑定在指定作用域上的 DOM 元素**。

```javascript
var compileElement = linkingFn(someScope);
```

> [!warning] 原文笔误
> 示例里的指令写成 **`som-directive`** —— 应为 **`some-directive`**（漏了 `e`）。

##### 9.2.2 在嵌入时克隆元素

- **如果在调用链接函数时传递一个回调函数，那么链接函数不会像上节那样返回编译后的元素，而是返回该元素的一个克隆副本。**
- **同时，回调函数也会被传入的克隆元素作为参数进行调用。**

```javascript
var clone = linkingFn(scope, function callback(clone) {
	element.apppend(clone);
});
```

- **如果想对原始的子元素制作副本，这个特性很有用**；**`ng-repeat` 就是作了这样的处理**（呼应 9.1.1、9.1.2：ng-repeat 先克隆再嵌入）。

> [!warning] 原文笔误
> **`element.apppend(clone)`** —— **`apppend` 多了一个 `p`**，正确为 **`append`**。

##### 9.2.3 在指令中访问嵌入函数

- **编译器会将嵌入函数传回指令。**
- **有两个地方可以访问嵌入函数：编译函数中 和 指令控制器。**

```javascript
myModule.directive('myDirective', function() {
	return {
		transclude: true,
		compile: function(element, attrs, transcludeFn) {...},
		controller: function($scope, $transclude){..}
	};
});
```

| 位置 | 形参名 |
|---|---|
| **编译函数的第 3 个参数** | **`transcludeFn`** |
| **控制器注入** | **`$transclude`** |

- **声明 `transclude: true` 表示指令使用嵌入，`transcludeFn` 和 `$transclude` 都表示可以访问嵌入函数。**

> [!note] 编译函数签名（补全版）
> **`compile(element, attrs, transcludeFn)`** —— 对比 8.2 只提到 `(element, attributes)`，这里补上了第三个参数。

##### 9.2.4 通过编译函数中的 `transcludeFn` 来获取嵌入函数

**要点**：**由于编译阶段作用域尚未确定，因此调用 `transcludeFn` 时，需要传递作用域参数给它。**

```javascript
compile: function(element, attrs, transcludeFn) {
}
```

> [!warning] 语料在此处截断（如实标注）
> 原文**停在这个空的大括号处就结束了**，**9.2.4 的具体用法示例、以及 9.2.4 之后的全部内容在语料中缺失**。
> **不做任何推测性补写。**
> 结合 9.2.1 的知识可推断的方向是：`transcludeFn(scope, function(clone) { element.append(clone); })` —— 但**这属于推断，原文并未给出**，仅作复习线索记录。

> [!question] 第 9 章自测（基于现有语料）
> 1. 什么叫"嵌入"？为什么不能简单地给移动后的元素换一个作用域？
> 2. `transclude: true` 与 `transclude: 'element'` 的区别？`ng-repeat` 用哪个？
> 3. `replace: true` 与不写 `replace` 的差别？`replace` 时属性怎么处理？
> 4. `ng-transclude` 指令干什么？
> 5. 哪 5 个内置指令会创建新作用域？（**ng-controller / ng-repeat / ng-include / ng-view / ng-switch**）
> 6. **嵌入内容绑定的是哪个作用域？**（**它诞生时所在作用域的子作用域，不是指令的独立作用域**）
> 7. 嵌入函数本质是什么？（**`$compile` 生成的链接函数**）
> 8. 链接函数传了回调时会返回什么？（**克隆副本**）
> 9. 访问嵌入函数的两个位置？（**compile 第 3 参 `transcludeFn` / 控制器注入 `$transclude`**）

---

### 第 11 章 开发健壮的 AngularJS 应用

> [!abstract] 本章主线
> 回答两个问题：**AngularJS 内部到底怎么工作（11.1）** 和 **怎么让它跑得快、不漏内存（11.3）**。
> 核心答案：AngularJS **不是字符串模板引擎**，而是靠 **`$parse` + `$watch` + **脏检查**（`$digest`）** 实现的双向绑定；
> 性能优化的全部手段，本质上都是**减少 `$digest` 的轮数和每轮里监视表达式的数量**。

#### 11.1 理解 AngularJS 的内部运作机制

##### 11.1.1 AngularJS 不是基于字符串的模板引擎

**假象**：**查看一个 AngularJS 的简单代码，会有一个假象：AngularJS 是基于字符串的模板引擎。**

```
Hello, {{name}}
```

**真相**：**只有在添加如下代码，才显示出它不是一个简单基于字符串的模板引擎。**

```html
<input ng-model="name"> Hello {{name}}
```

- **DOM 会根据用户的输入实时更新**，这种**双向绑定**的效果很神奇。

##### 11.1.2 响应 DOM 事件更新模型

**① 机制**：**AngularJS 通过不同指令注册的 DOM 事件监视器来将 DOM 树的变化传播给模型。事件监视器中的代码通过修改 `$scope` 暴露的变量来更新模型。**

**② 模拟 `ng-model` 的极简指令（原文原样保留）**：

```html
<div ng-init="name = 'World'">
    <input simple-model='name'>
    <span simple-bind="name"></span>
</div>
```

```javascript
angular.module('internals', [])
  .directive('simpleModel', function ($parse) {
    return function (scope, element, attrs) {

      var modelGetter = $parse(attrs.simpleModel);
      var modelSetter = modelGetter.assign;
	  
      element.bind('input', function () {
		  var value = element.val();
		  modelSetter(scope, value);
      });
    };
  })
```

- **根据元素的 `input` 事件函数兼容着输入框的变化，随时根据用户输入的值更新模型。**

**③ `$parse` 服务（必背）**：

| 能力 | 说明 |
|---|---|
| 读 | **既可以用来根据作用域计算 AngularJS 表达式的值** |
| 写 | **又可以在某个作用域上设置值** |
| 调用形式 | **当输入一个表达式作为参数调用 `$parse` 服务，它会返回一个 getter 函数** |
| **可赋值条件** | **如果传入的表达式可被赋值，那么这个 getter 函数就会带有一个 `assign` 属性** |

##### 11.1.3 将模型变化传播给 DOM

**模拟 `ng-bind` 指令（原文原样保留）**：

```javascript
  .directive('simpleBind', function ($parse) {
    return function (scope, element, attrs) {

      var modelGetter = $parse(attrs.simpleBind);
      element.text(modelGetter(scope));
    };
  });
```

- **`simple-bind` 指令获取一个表达式（由 DOM 元素上的 `simpleBind` 属性提供），然后套上一个作用域进行计算，最后将求得的值更新为 DOM 元素中的文字。**

##### 11.1.4 同步 DOM 和模型变化

**① 但上述两个指令写好后仍"得不到期望的效果"**：**`<input>` 变化不会触发 `<span>` 更新**，**因为 `simple-bind` 指令没有监视模型变化的代码**。

```javascript
  .directive('simpleBind', function ($parse) {
    return function (scope, element, attrs) {

      var modelGetter = $parse(attrs.simpleBind);
      scope.$watch(modelGetter, function(newVal, oldVal){
        element.text(newVal);
      });
    };
  });
```

| 要点 | 说明 |
|---|---|
| `$watch` 的作用 | **可以监视模型的变化，每当有变化时，执行一个函数做响应** |
| **第 1 个参数** | **既可以是一个函数，也可以是一个 AngularJS 表达式** |
| **第 2 个参数** | **是个回调函数，它接收第一个参数的变化前后的值作为参数** |

**② `simple-model` 上也要加 `$watch`（从 Model 更新 DOM 那一路）**：

```javascript
  .directive('simpleModel', function ($parse) {
    return function (scope, element, attrs) {

      var modelGetter = $parse(attrs.simpleModel);
      var modelSetter = modelGetter.assign;

      //从Model更新DOM
      scope.$watch(modelGetter, function(newVal, oldVal){
        element.val(newVal);
      });

      //从DOM更新Model
      element.bind('input', function () {
		   modelSetter(scope, element.val());
      });
    };
  })
```

**③ 但"上述看似完美的代码仍然不能运行"**——**忽略了一个基本问题：AngularJS 在何时以何种形式监视模型的变化。**

##### 11.1.5 `Scope.$apply`

**① 设计哲学（不是轮询）**：**AngularJS 模型变化监控机制并没有使用类似的轮询机制定期检查模型变化，而是使用一种"善后"的思路。因为模型变化的情况是有限的**，这些情况包括：

| # | 会引发模型变化的四种情况 |
|---|---|
| **a** | **DOM 事件**（用户修改了 input 的值，然后点击按钮，调用一个 JS 函数） |
| **b** | **XHR 响应触发回调** |
| **c** | **浏览器的地址变化** |
| **d** | **计时器触发回调** |

- **如果上面任何一种情况都未发生，那么监控模型的变化是没意义的。此时页面什么也没发生，重绘 DOM 毫无必要。**

**② 启动方式**：**Angular 只会在被明确告知的情况下才启动它的模型监控机制**，为了让这种复杂的机制运作，**需要 scope 对象上执行 `$apply` 方法**。

**③ 加上 `$apply`（原文原样保留）**：

```javascript
  .directive('simpleModel', function ($parse) {
    return function (scope, element, attrs) {

      var modelGetter = $parse(attrs.simpleModel);
      var modelSetter = modelGetter.assign;

       //从Model更新DOM
      scope.$watch(modelGetter, function(newVal, oldVal){
        element.val(newVal);
      });

       //从DOM更新Model
      element.bind('input', function () {
        scope.$apply(function () {
          modelSetter(scope, element.val());
        });
      });
    };
  })
```

- **对于之前的 `simple-model` 指令，可以在 input 值每次发生变化后执行 `$apply` 方法**——**这样每次按键的变化都会传播给模型，这也是 `ng-model` 指令的默认行为**。

**④ 什么时候不用自己写**：**模型变化监控机制需要被告知何时启动。标准的指令的实现都是通过调用 `$apply` 方法，标准的指令已经帮你处理好了模型变化中的监控工作。**

> [!warning] 实践结论（第 11 章最实用的规则之一）
> **只有当你自己绑定原生 DOM 事件、或调用非 AngularJS 的第三方库回调（如 jQuery 插件、setTimeout 裸调用）时，才需要手动 `scope.$apply()`。**
> `ng-click` / `$http` / `$timeout` / `$location` 等内置服务**已经帮你调了**。

##### 11.1.6 深入 `$digest` 循环

**① 定义**：**在 AngularJS 中，把检测模型变化的过程称为 `$digest` 循环。这个名字来源于 `Scope` 实例上的 `$digest` 方法，这种方法被作为 `$apply` 中的重要一步来调用，它会检测注册在所有作用域上的所有监视对象。**

**② 为什么要有 `$digest`（两个目标）**：

| # | 目标 |
|---|---|
| **a** | **判定模型的哪些部分发生了变化，以及 DOM 中的哪些属性应该被更新**。目的是**让检测模型变化的过程对开发者保持尽可能简单**——**开发时只需要修改属性值，之后 AngularJS 会自动找出网页中哪些部分应该被重绘** |
| **b** | **减少不必要的重绘以提高性能，避免 UI 界面闪烁**。为此 **AngularJS 会将 DOM 重绘尽可能推迟到最后一刻，此时模型已趋于稳定** |

**③ 与浏览器 UI 线程的关系**：

- **因为浏览器只有一个 UI 线程**用于**渲染 DOM 元素、监视 DOM 事件、以及执行 JS 代码**；**浏览器不停地在 JavaScript 执行环境和 DOM 渲染环境之间切换**。
- **AngularJS 确保在将控制权交给 DOM 渲染环境前，所有模型都已完成运算且已"稳定"。**
- **这种方法保证了 UI 一次性重绘，而不会响应某个单独的模型变化而不停地重绘** → **更快的执行速度（很少切换环境）+ 更好的视觉效果（所有重绘一次完成）**。

**④ 解剖 `$watch`（脏检查机制）**：

> [!note] 脏检查的工作机制
> **AngularJS 使用脏检查机制来判定某个模型值是否真正发生变化。**
> **脏检查的工作机制是将"之前保存的模型值"和"能导致模型变化的事件（DOM 事件、XHR 事件等）发生后计算的新模型值"来做对比。**

**注册监视器的语法**：

```javascript
$scope.$watch(watchExpression, modelChangeCallback)
```

**执行流程**：

1. **当作用域上添加一个新的 `$watch` 时，AngularJS 会运算 `watchExpression` 表达式，然后在内部将运算所得的值存储起来**；
2. **紧接着进入 `$digest` 循环，`watchExpression` 会被再次运算，运算所得的新值会和之前保存的值进行对比**；
3. **`modelChangeCallback` 只会在新值和旧值不同时才会执行**；
4. **这个新值也会保存下来以备下次使用，整个过程会一直持续下去**。

**谁在注册监视器**：**任何插值表达式 `{{expr}}` 都会在作用域上注册一个新的监视。任何指令（AngularJS 的内置核心指令和任何第三方指令）都可以设置自己的监视。**

**⑤ 循环次数**：**任何一个 `$digest` 循环至少都会运行一次，一般情况下会运行两次。** 这意味着**每一个被监视的表达式在每个 `$digest` 循环中都至少会被运算两次**（在浏览器离开 JavaScript 环境转向 UI 渲染之前）。

**⑥ 不稳定模型的后果**：

```html
randomon value: {{random()}}
```

| 要点 | 说明 |
|---|---|
| 问题 | **这极大可能导致每次 `$digest` 循环运算所得的值都不一样** → **每次检查的结果都是"脏"的，需要重启新一轮检查** |
| 后果 | **会导致一遍又一遍的循环，直到 AngularJS 认为模型不稳定，然后强制跳出 `$digest` 循环** |
| **上限** | **默认最多只需 10 次**，之后**会声明该模型是不稳定的，然后中断 `$digest` 循环** |
| 报错内容 | **中断后 AngularJS 会抛出一个错误，抛出的错误中会包含 5 个最新的不稳定的监视信息** |
| 兜底 | **大多数情况下只有一个不稳定的监视模型。用户会使用最后一次运行所得的模型值渲染页面** |

> [!info] 建议复习原书图表：第 11 章 - `$digest` 循环流程图（dirty → 再循环 → 至多 10 次 → 抛错）
> 核心结论：**`$digest` 靠"反复求值直到值不再变化"来收敛，默认 TTL = 10**；**超过 10 次就抛错并列出 5 个最不稳定的 watcher**。
> 这与 4.12 的 `Uncaught Error: 10 $digest() iterations reached. Aborting!` 是**同一个机制**——不稳定过滤器和不稳定表达式是同一个坑的两种表现。

> [!warning] 原文笔误
> ① 小标题写的是"**解刨** `$watch`" —— 应为**解剖**。
> ② **`AggularJS`**（"为什么 AggularJS 要有 $digest"）字母有误。
> ③ 示例 **`randomon value: {{random()}}`** —— **`randomon` 应为 `random`**（原文多出 `on`）。

##### 11.1.7 整合（完整时序，必背）

**例子**：

```html
<input ng-model='name'>
{{name}}
```

- **上面的代码在 `$scope` 上注册了两个监听器，每一个监听器都在监听模型中的 `name` 变量。**

**完整时序**：

| 步骤 | 说明 |
|---|---|
| ① | **在初始加载后，页面没有发生变化，浏览器等待事件发生** |
| ② | **当用户开始在输入框中输入时，机制开始运作** |
| ③ | **DOM 中的 `input` 事件被触发，浏览器进入 JavaScript 执行环境** |
| ④ | **由 input 指令注册的 DOM 事件处理函数被执行。该处理函数会更新模型值，然后在实例作用域上调用 `$scope.$apply` 方法** |
| ⑤ | **JavaScript 执行进入"AngularJS 世界"，`$digest` 循环启动。第一次 `$digest` 循环中发现有一个表达式是"脏"的（`{{name}}` 插值表达式注册的监视），此时需要再循环一次** |
| ⑥ | **一旦检测到一个模型变化，就会触发一个 `$watch` 的回调函数，该回调函数会更新插值表达式所在位置的 `text` 属性** |
| ⑦ | **第二次 `$digest` 循环重新运算了所有监视表达式，但这次没有发现任何变化。AngularJS 宣布该模型"稳定"，然后退出 `$digest` 循环** |
| ⑧ | **JavaScript 执行上下文处理其他任何非 AngularJS 代码，之后浏览器退出 JavaScript 执行环境** |
| ⑨ | **UI 线程切换到 DOM 渲染环境，浏览器重绘 `text` 属性发生变化的 DOM 节点** |
| ⑩ | **重绘完成后，浏览器继续等待事件发生** |

> [!warning] 原文编号跳号
> 本章从 **11.1 直接跳到 11.3**，**没有 11.2 节**（语料中也没有）。**如实标注缺失，不做补写。**

#### 11.3 AngularJS 应用的性能优化

##### 11.3.1 CPU 使用率

**总纲**：**`$digest` 会消耗 CPU 资源。要确保 `$digest` 循环特别快，需要组织代码保证 AngularJS 尽可能少进入 `$digest` 循环。**

###### 11.3.1.1 加速 `$digest` 循环

> [!note] 量化目标
> **需要保证 `$digest` 循环执行时间少于 50 毫秒，人的肉眼就不会注意到它。**
> **两种方式：① 让每个监视表达式运行得更快；② 限制每个 `$digest` 需要运算的监视表达式的数量。**

###### 11.3.1.2 保持监视器简单快速

**① 两个参数的执行频率差**：

```javascript
$scope.$watch(watchExpression, modelChangeCallback)
```

- **`watchExpression` 比 `modelChangeCallback` 执行得更频繁** —— **它用来比较模型值的变化，而后者只在变化时才执行。**

**② 原则与反例**：

| 反例 | 问题 |
|---|---|
| **`{{myComplexCompute()}}`** | **表达式是执行函数，该函数会成为监视器表达式的一部分！** 有可能该函数中有 `console.log` 这样的代码，**会减慢执行速度** |
| **`{{myModel \| myComplexFilter}}`** | **过滤器只不过是使用特殊语法嵌入 AngularJS 表达式的一种函数**，**如果它的逻辑复杂，也会导致 `$digest` 循环慢** |

> [!warning] 明确要求
> **一定要在生产环境中移除所有 `console.log`，jshint 工具可以用于检测。**

###### 11.3.1.3 避免在监视表达式中访问 DOM

**有时可能要在 `watchExpression` 中访问 DOM 属性。这种方法有两个问题**：

| # | 问题 |
|---|---|
| **① 慢** | **访问 DOM 属性很慢**——**因为 DOM 属性是在被访问时实时计算、实时更新的**。**只需要监视一个 DOM 属性，就足以使表达式变得极其耗时，从而拖慢整个 `$digest` 循环**。例如**在表达式中获取元素的位置和尺寸属性，这会强迫浏览器重新计算元素的位置和大小，这比访问 JavaScript 属性慢好几个数量级** |
| **② 违背哲学** | **整个 AngularJS 哲学基于一条原则：真理的源头是模型**。也就是说**模型驱动了声明式 UI**。但是**如果在表达式中访问 DOM 属性，就让事情本末倒置了，导致 DOM 开始驱动模型，模型又返回来驱动 UI** |

###### 11.3.1.4 限制监视器数量 —— 删除不必要的监视

- **不要在一些静态场合使用 AngularJS 双向数据绑定特性。**
- **每当使用 AngularJS 双向数据绑定时，评估一下是否能受益于此**——**或许模板中的值可以通过服务端生成**。

###### 11.3.1.5 不监视隐藏元素

**问题**：**AngularJS 提供的 `ng-show` 和 `ng-hide`，通过加入 `display:none` 来隐藏元素。但这些元素仍存在于 DOM 中，由这些元素（或其子元素）注册的监视器依然会在每次 `$digest` 循环中被执行。**

```html
<input ng-model='name'>
<div ng-show='false'>
	{{getNameLog()}}
</div>
```

- **在输入框中打字时，`getNameLog()` 在每次击键时都被调用。**

> [!note] 对策
> 需要频繁切换且内容重的区块，用 **`ng-if` / `ng-switch`**（**真正移除 DOM**）而不是 `ng-show/ng-hide`（呼应 4.3.3：性能问题与 DOM 树大小相关时偏向 `ng-switch`）。

###### 11.3.1.6 在受影响作用域明确的情况下用 `Scope.$digest` 替代 `Scope.$apply`

| | `$apply` | `$digest` |
|---|---|---|
| 遍历范围 | **AngularJS 在执行一次 `$apply` 循环时需要遍历整个应用的所有作用域** | **会在指定作用域子集上运行 `$digest` 循环** |
| 为什么要全遍历 | **目的是应对"一个作用域的变化可能触发其父作用域同时变化"的情况** | — |
| 何时可用 | 默认 | **如果明确知道哪个作用域变化，就可以在最顶层的受影响作用域上调用 `scope.$digest`** |
| 效果 | — | **只有在这个作用域（以及其子作用域）上注册的监视器才会检查模型的变化**；**可以极大地减少运行时监视表达式的数量，提升 `$digest` 循环的速度** |

###### 11.3.1.7 删除不用的监视器

**场景**：**注册的监视器可能只需要在应用运行的某段时间内发挥作用。**

```javascript
var watchUnregisterFn = $scope.$watch('name', function(newValue, oldValue) {
	...
});
// 不需要时
watchUnregisterFn();
```

- **`$scope.$watch` 返回一个函数，该函数即可用来在不需要监视器时注销之前注册的监视器。**

###### 11.3.1.8 尽可能少进入 `$digest` 循环

**① 四种触发 `$apply` 的事件**（与 11.1.5 ① 相同，原文重复列出）：

| # | 事件 |
|---|---|
| a | **DOM 事件** |
| b | **XHR 响应触发回调** |
| c | **浏览器的地址变化** |
| d | **计时器触发回调** |

**② 减少网络事件调用**：**组织 API，将多个用户操作所需的结果合并在一个 XHR 响应中返回。**

**③ `$timeout` 的第三个参数（重点）**：**默认，计时器服务 `$timeout` 后会调用 `scope.$apply`，可能造成无法预料的后果。**

**时钟指令（原文原样保留）**：

```javascript
.directive('clock', function ($timeout, dateFilter) {
return {
  restrict: 'E',
  link: function (scope, element, attrs) {

	function update() {
	  var timeNow = new Date();
	  element.text(dateFilter(timeNow, 'hh:mm:ss'));
	  // 1秒后重复该操作
	  $timeout(update, 1000, false);
	}

	update();
  }
};
});
```

- **这样一个指令，使用 `<clock></clock>` 标签初始化，就会在每秒触发一次 `$digest` 循环。这就是为什么要想 `$timeout` 服务传递第 3 个可选的参数**——**这个参数用于决定在计时服务中是否调用 `scope.$apply`**。

```javascript
function update() {
	element.text(dataFilter(new Date(), 'hh:mm:ss'));
	$timeout(update, 1000, false);
}
```

- **`false` 避免触发 `$digest` 循环。**

> [!warning] 原文笔误
> 改进版里写的是 **`dataFilter(...)`**，而上面注入/使用的是 **`dateFilter`** —— **名字不一致**（`data` vs `date`）。另外"使用 `<clock></clock>` 标签**初始**"应为**初始化**。

**④ 大量 DOM 事件处理函数的问题**：

```html
<div ng-class='{active:isActive}' ng-mouseenter='isActive=true' ng-mouseleave='isActive=false'>Some content</div>
```

- **可能在注册大量特定的 DOM 事件处理函数后，从而触发大数量的 `$digest` 循环。**
- **对于上述方法的改进是：根据 DOM 事件和模型变化直接进行 DOM 修改**（即：能纯 CSS/DOM 解决就不要进 `$digest`）。

###### 11.3.1.9 限制每个 `$digest` 循环的执行轮数

- **高度不稳定的表达式不应该被引入监视表达式，而应该在 `$digest` 循环之外对其单独计算**（呼应 4.12：随机值在控制器里算好）。

> [!note] `$watch` 的几种形态汇总（复习表）
> | 形态 | 写法 | 适用场景 | 代价 |
> |---|---|---|---|
> | **① 字符串表达式** | `$scope.$watch('user.name', cb)` | 最常用 | 每轮都要解析 + 求值 |
> | **② 函数** | `$scope.$watch(function(scope){ return ...; }, cb)` | 需要组合多个值 / 自定义取值逻辑 | **函数每轮都执行**（即使值没变） |
> | **③ 深度比较**（第 3 参 `true`） | `$scope.$watch('user', cb, true)` | 监视整个对象/数组内部变化 | **拷贝并保存整个对象，慢且费内存** |
> | **④ 注销** | `var un = $scope.$watch(...); un();` | 只需在某段时间内监视 | — |
>
> **共同点**：`watchExpression` **可以是一个函数，也可以是一个 AngularJS 表达式**（11.1.4 ①）；回调只在**新旧值不同**时才执行（11.1.6 ④）。
> **注意**：原文把 `ng-mouseenter` 这类"事件触发"与 `$watch` 分开讲，但两者都会进 `$digest`——**`$digest` 的总成本 = 轮数 × 每轮监视表达式数**。

> [!warning] 原文编号重复
> 11.3.1 下**出现了两个"3、"**：先是"**3、在受影响作用域明确的情况下使用 Scope.$digest 替代 Scope.$apply**"，紧接着又是"**3、删除不用的监视器**"。**如实标注原文编号重复。**

##### 11.3.2 优化内存占用

###### 11.3.2.1 尽可能避免深度监视

**① 基本机制**：**AngularJS 使用一致性对比（针对对象）或值对比（针对基本类型）来检测模型变化。** **这类变化比较快速直接**，**但有些情况下要对对象的属性逐个对比（深度对比）**。

**示例模型（原文原样保留）**：

```javascript
    $scope.user = {
      firstName: 'AngularJS',
      lastName: 'Superhero',
      age: 4,
      superpowers: 'unlimited'
    };
```

**方案 A：深度监视整个对象**

```javascript
$scope.$watch('user', function (changedUser) {
  $scope.fullName = changedUser.firstName + ' ' + changedUser.lastName;
}, true);
```

| 要点 | 说明 |
|---|---|
| 第 3 个参数 `true` | **表明 AngularJS 会使用 `angular.equals` 函数对整个对象进行深度对比** |
| 缺点 1（CPU） | **在深度监视模式上中对比运算过程会比较慢** |
| 缺点 2（内存） | **AngularJS 会拷贝和保存整个对象以供将来的对比计算。从内存占用角度来看这是浪费**——**不停地拷贝和存储对象的所有属性，实际上只对部分属性感兴趣** |

**方案 B：监视"全名的计算函数"（推荐）**

```javascript
$scope.$watch(function(scope) {
  return scope.user.firstName + ' ' + scope.user.lastName;
}, function (newFullName) {
  $scope.fullName2 = newFullName;
});
```

| | 评价 |
|---|---|
| **优势** | **内存只会存储"全名"的运算结果以备下次对比** |
| **缺点** | **即使用户属性没有发生变化，全名运算函数在每次 `$digest` 循环中都会被执行** |
| **取舍** | **使用这种技术可以减少内存使用，但拖累了 CPU 运算周期** |

**方案 C：模板里放函数**

```javascript
$scope.fullNameFn = function () {
  return $scope.user.firstName + ' ' + scope.user.lastName;
};
```

**完整 HTML（原文原样保留）**：

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.0.2/angular.js"></script>
    <script src="deepWatch.js"></script>
</head>
<body ng-app="deepWatch">

<div ng-controller="DeepWatchCtrl">
    <input type="text" ng-model="user.firstName"/>
    {{fullName}}
    {{fullName2}}
    {{fullNameFn()}}
</div>

</body>
</html>
```

**完整 JS（原文原样保留）**：

```javascript
angular.module('deepWatch', [])
  .controller('DeepWatchCtrl', function ($scope) {

    $scope.user = {
      firstName: 'AngularJS',
      lastName: 'Superhero',
      age: 4,
      superpowers: 'unlimited'
    };

    $scope.$watch('user', function (changedUser) {
      $scope.fullName = changedUser.firstName + ' ' + changedUser.lastName;
    }, true);

    $scope.$watch(function(scope) {
      return scope.user.firstName + ' ' + scope.user.lastName;
    }, function (newFullName) {
      $scope.fullName2 = newFullName;
    });

    $scope.fullNameFn = function () {
      return $scope.user.firstName + ' ' + scope.user.lastName;
    };
  });
```

> [!note] 三种方案对比（复习用）
> | 方案 | 内存 | CPU | 备注 |
> |---|---|---|---|
> | **A 深度监视 `$watch('user', cb, true)`** | **最差**（存整个对象副本） | 差（深比较） | 只在确实要监视整个对象时用 |
> | **B 监视计算函数** | **最好**（只存结果） | 中（函数每轮都跑） | **推荐** |
> | **C 模板里调函数 `{{fullNameFn()}}`** | 最好 | 中 | 等价 B，但**散落在模板里更难管控**（呼应 4.11） |

> [!warning] 原文笔误
> "一个拥有不同属性的 **USer** 对象" —— 应为 **`User`**（大小写有误）。

###### 11.3.2.2 注意监视表达式的大小

**问题**：**AngularJS 监视和比较的真实值在处理模板时会暴露问题**——**一段长文字中间有一个 AngularJS 表达式**：

```html
<p>This is very long text that .... {{variable}}  .... </p>
```

- **AngularJS 实际会将 `<p>` 中整段文字当做表达式，而不只是 `{{variable}}`。**
- **这表示这个长文本会在内存中被存储和拷贝。**

**解法**：**可以使用 `<span>` 标签将需要数据绑定的部分文字围起来，就可以减少表达式的长度**：

```html
<p>This is very long text that .... <span ng-bind='variable'></span>  .... </p>
```

- **这样 AngularJS 只会注册一个只包含 `variable` 变量的监视表达式。**

> [!warning] 原文笔误
> 本小节把 AngularJS 写成 **`AnuglarJS`**（字母颠倒）。

##### 11.3.3 `ng-repeat` 的性能

**① 为什么 `ng-repeat` 极其耗费性能（两个原因）**：

| # | 原因 |
|---|---|
| 1 | **它需要在每轮 `$digest` 循环时对一批元素集合进行检查** |
| 2 | **当检测到变化后，对应的 DOM 元素需要重绘，由此可能导致一系列的 DOM 操作** |

**② 应对超大集合**：**当在一个极其庞大的集合上使用 `ng-repeat` 时，可能导致瞬间在作用域上注册大量监视器。**
**当需要面对这种情况时，自定义指令，不要为每个元素创建双向数据绑定，而只是根据数据集合渲染出对应的 DOM 元素。**

> [!note] 一句话总结
> **大列表不要用 `ng-repeat` 做双向绑定**——改成"**一次性渲染 DOM**"的自定义指令（只渲染、不 watch），或做分页/虚拟滚动。
> 呼应 4.8 的 `pagination` 过滤器：分页的本质就是**把"监视器数量"限制在一页之内**。

> [!question] 第 11 章自测
> 1. 为什么说 AngularJS 不是字符串模板引擎？（**DOM 会随输入实时更新**）
> 2. `$parse` 服务返回什么？什么时候有 `assign`？（**getter 函数；表达式可赋值时**）
> 3. 没有 `$apply` 会发生什么？（**DOM 事件改了模型，但 `$digest` 不启动，视图不更新**）
> 4. 会触发模型变化的四种情况？（**DOM 事件 / XHR 回调 / 地址变化 / 计时器回调**）
> 5. `$digest` 一般跑几轮？上限多少？超了会怎样？（**至少 1 次、一般 2 次；上限 10 次；抛错并列出 5 个不稳定 watcher**）
> 6. 加速 `$digest` 的两条路？（**让表达式更快 / 减少监视数量**）
> 7. 为什么不要在 watch 里读 DOM？（**慢 + 违背"模型是真理之源"**）
> 8. `$digest` 与 `$apply` 的区别？（**`$digest` 只跑当前作用域及子作用域**）
> 9. `$timeout` 第三个参数 `false` 干什么？（**不触发 `$apply`/`$digest`**）
> 10. 深度监视的代价？（**拷贝保存整个对象，费内存且慢**）
> 11. `ng-repeat` 慢的两个原因？超大集合怎么办？

---

### 第 12 章 打包和部署 AngularJS Web

> [!abstract] 本章主线
> 部署阶段的两类优化：**减少网络传输（12.1：压缩与依赖注入声明、模板预加载）** + **优化首屏体验（12.2：`ng-cloak` / `ng-bind`、脚本位置、AMD）**。
> 隐藏主线：**AngularJS 的 DI 靠"参数名"推断依赖，而压缩会改参数名 → 必须用数组风格注解**；**模板散成小文件 → 必须预填充 `$templateCache`**。

#### 12.1 提升网络性能

##### 12.1.1 基本目标

- **缩减网页加载时间的方法之一，就是减少 Web 服务器和浏览器之间传输的字节数量。**

##### 12.1.2 如何判断 Angular 依赖关系

**① 背景**：**在 Angular 中严重依赖"[[依赖注入]]"模式，很容易通过注册服务表明依赖关系，并将依赖的服务注入代码。**

**② 依赖推断机制**：**AngularJS 可以判断出一个指定函数的依赖关系，然后通过 `$injector` 服务获取这些依赖服务，之后将这些作为参数提供给函数。**

```javascript
angular.module('projects', ['resources.projects'])
	.controller('ProjectsViewCtrl', function($scope, $location) {
	});
```

- **`ProjectsViewCtrl` 函数声明该函数依赖两个服务：`$scope` 和 `$location`。**
- **Angular 会将函数定义转换成字符串，然后使用正则表达式来匹配依赖函数的名称，从而解析出依赖关系。**

**③ 压缩后的问题（关键）**：**上例中如果使用 JavaScript 压缩工具进行压缩，由于压缩工具一般会对函数参数名重命名，所以压缩后代码类似**：

```javascript
angular.module('projects', ['resources.projects'])
	.controller('ProjectsViewCtrl', function(e, f) {
	});
```

- **此时，Angular 无法在压缩代码中找出依赖关系，因为 `e` 和 `f` 不是有效的服务名称。**

> [!warning] 这是 AngularJS 1.x 最著名的坑
> **"隐式依赖推断"只在未压缩时有效。** 一旦上线压缩，就会报 **`Unknown provider: eProvider <- e`**。
> 解法就是 12.1.3 的数组风格注解。

##### 12.1.3 编写会被安全压缩的 JavaScript 代码

###### 12.1.3.1 数组风格参数定义（推荐）

```javascript
angular.module('projects', ['resources.projects'])
	.controller('ProjectsViewCtrl', ['$scope', '$location', function($scope, $location){}
	]);
```

**压缩后代码**：

```javascript
angular.module('projects', ['resources.projects'])
	.controller('ProjectsViewCtrl', ['$scope', '$location', function(e, f){}
	]);	
```

| 要点 | 说明 |
|---|---|
| 为什么安全 | **压缩工具不会修改数组中的元素**，这样 **Angular 就有足够信息找出指定函数的依赖关系** |
| 规则 | **如果想让代码被安全压缩，那么就使用数组替换掉函数（至少一个有依赖）原先的参数定义** |
| 数组结构 | **该数组应该包含依赖服务对应的函数名称**；**最后一个数组元素应该是当前函数本身** |

###### 12.1.3.2 其他风格：`config` / `run` 函数的依赖

**模块上的 `config` 和 `run` 函数可以注入依赖。**

```javascript
angular.module('app')
	.config(['$routeProvider', '$locationProvider', function($routeProvider, $locationProvicer) {
		$locationProvicer.html5Mode(true);
		$routeProvider.otherwise({redirectTo: '/projectsinfo'});
	}]);
```

```javascript
angular.module('app')	
	.run(['security', function(security) {
		security.requestCurrentUser();
	}]);
```

> [!warning] 原文笔误
> `config` 示例中形参名写的是 **`$locationProvicer`**（应为 **`$locationProvider`**，漏了 `d`）—— 与数组里的字符串 `'$locationProvider'` **不一致**。虽然此处按位置注入仍能工作，但**数组元素与形参名不一致是坏味道**。

###### 12.1.3.3 其他风格：provider

- **Angular 提供几种注册 provider 的方法（也就是对象实例化的方法）。**
- **其中，工厂函数应该是创建单例对象最常用的方法。**

> [!warning] 语料在此处截断（如实标注）
> 原文在"工厂函数应该是创建单例对象最常用的方法，代码如下："之后**只留下了一行孤立的 `}]);`**，**示例代码与后续说明在语料中完全缺失**。**不做补写。**

##### 12.1.4 数组风格依赖注入的缺陷

| # | 缺陷 / 对策 |
|---|---|
| ① | **数组风格依赖注入伴随着代码重复**——**需要把每个参数写两遍，这样容易把参数漏掉或顺序搞错** |
| ② | **尝试使用编译工具，自动添加依赖注入声明**（社区方案：`ng-annotate`、`gulp-ng-annotate`、`babel-plugin-angularjs-annotate`） |

> [!warning] 原文编号重复
> 12.1 下**出现了两个"3、"**：先是"**3、编写会被安全压缩的 javascript 代码**"，后面又是"**3、数组风格依赖注入的缺陷**"。**如实标注原文编号重复。**

##### 12.1.5 模板预加载

###### 12.1.5.1 问题：小模板文件的网络代价

**① 收益与代价**：**使用 Angular 之后，有机会将 HTML 代码拆分成微小的、可复用的局部模板。Angular 允许将每个局部模板存储为单独文件，然后在需要时下载。**
**使用大量局部模板的单独小文件，从代码组织有好处，但对性能有影响。**

```javascript
angular.module('routing_basics',[])
	.config(function($routeProvider) {
		$routeProvider.when('/admin/users/list', {templateUrl: 'tpls/users/list.html'})
	});
```

- **如果将路由模板保存为一个单独文件 `tpls/users/list.html`，那么 Angular 在跳转到该路由时必须先下载这个文件。**
- **通过网络下载模板文件，导致 UI 渲染之前必须等待一段时间。**
- **`ng-include` 指令也可以引用模板，也会存在该问题。**

**② 解法：模板预加载**——**大幅减少网络通信，提升 UI 界面响应速度。**

**Angular 提供两种方法用于在初次使用模板之前对它们进行预加载**：

| 方法 | 说明 |
|---|---|
| **`<script>` 指令** | 见 12.1.5.2 |
| **`$templateCache` 服务** | 见 12.1.5.3 |

- **Angular 能缓存所有已请求过的模板（使用 `$templateCache` 服务）**，**Angular 在获取模板前，先检查 `$templateCache` 服务是否已经缓存**。
- **使用 `$templateCache` 服务保证局部模板在应用启动之后全部加载就绪。**

###### 12.1.5.2 使用 `<script>` 指令预加载模板

```html
<script type="text/ng-template"	id="tpls/users/list.html">
	<table class="table table-bordered table-condensed">
		...
	</table>
<script>
```

| 要点 | 说明 |
|---|---|
| 怎么做 | **要预加载一个模板，需要把其内容放到 `<script>` 标签中** |
| `type` | **将其 `type` 设置为 Angular 特有的类型：`text/ng-template`** |
| `id` | **局部模板的 URL 则必须以 `id` 属性方式指定** |
| **位置要求（关键）** | **包含局部模板的 `<script>` 标签需要放置在含有 `ng-app` 指令的 DOM 元素之中作为其子元素** |
| **放错位置的后果** | **如果放置其外，那么 Angular 就无法识别它，结果就是模板不会被预加载；在模板初次使用时，Angular 仍会尝试通过网络去下载该模板** |
| 工程建议 | **在 `index.html` 中维护所有嵌入的局部模板非常麻烦**；**在开发过程中每个局部模板一个单独文件，最终的 `index.html` 文件应该在构建过程中生成** |

> [!warning] 原文笔误
> 示例代码的**闭合标签写成了 `<script>` 而非 `</script>`**（缺少斜杠）。另外"Angular **扔**会尝试"应为**仍**会。

###### 12.1.5.3 填充 `$templateCache` 服务

**① 为什么不用 `<script>`**：**使用 `<script>` 指令加载少量局部模板是可以的，但对多数模板最重要的问题是要将生成 `index.html` 纳入构建流程**；**而 `index.html` 文件中通常会包含大量的手写代码**，**将自动生成代码和手写代码混在一起不好**——**最好将每个预加载模板放在单独文件**。

**② 做法**：**可以在应用启动时，预先填充 `$templateCache` 的内容**；**每条 `$templateCache` 服务内容都按照这样的格式：模板 URL 作为键名，模板内容（转化为 JS 字符串）作为值。**

**示例（原文原样保留）**：

```html
<div class='hello'>Hello, {{world}}!</div>
```

```javascript
angualr.module('app', []).run(function($templateCache) {
	$templateCache.put('tpls/hello.tpl.html', <div class=\'hello\'>Hello, {{world}}!</div>');
});
```

**③ 用构建任务自动生成**：**"手动"为 `$templateCache` 添加模板还是非常麻烦的，因为要小心处理引号。**
**为了解决该问题，使用一个构建时任务，该任务会迭代查找工程中所有的模板，然后生成填充 `$templateCache` 所需的 JS 代码。**

**④ 组织方式（原文两层结构）**：

| 层级 | 写法 |
|---|---|
| **每个模板一个模块** | **`angular.module('header.tpl.html',[]).run(["$templateCache", function($templateCache) { $templateCache.put('header.tpl.html', ...); }]);`** —— **系统为每个模板单独创建 Angular 模块，模板的 URL 就是模块名称** |
| **`templates` 聚合模块** | **`angular.module('templates', ['header.tpl.html', ...])`** —— **随后，所有单独的模板模块都会被设置为 `templates` 模块的依赖模块** |
| **应用主模块** | **`angular.module('app', ['dashboard', 'projects', ... ,'templates']);`** —— **这样应用只需依赖 `templates` 一个模块，从而引入所有模板** |

- **好处：可以准确控制需要加载哪些模板。**

> [!warning] 原文笔误
> ① **`angualr.module`** 应为 **`angular.module`**（字母颠倒）。
> ② 模块名写成 **`tempaltes`**（应为 **`templates`**）。
> ③ **`$templateCache.put('tpls/hello.tpl.html', <div ...>...</div>')`** —— **第二个参数不是合法 JS 字符串**：开头应该是引号（`'<div ...>'`）。原文明显漏了左引号，**照抄会语法错误**。
> ④ 这个"模板即模块"的组织方式正是社区工具 **`grunt-html2js` / `gulp-ng-html2js`** 的产物形态。

#### 12.2 优化首页

##### 12.2.1 问题背景

- **对于单页 Web 应用来说，通常会有大量网络通信，在 JS 引擎工作前需要下载很多脚本文本。**

##### 12.2.2 避免显示未经处理的模板

**现象**：**由于需要下载 AngularJS 代码，可能在加载瞬间看到 Angular 模板原始的未经处理的格式**。以经典的 "Hello World" 为例，**假设代码需要下载很长时间，那么在 JS 代码下载和解析完成之前，用户会看到**：

```
Hello, {{name}}!
```

**两个后果**：

1. **在所有 JS 脚本下载完成后，AngularJS 应用启动，会将 `name` 替换** —— **这一方面导致用户看到奇怪的显示**；
2. **另一方面，在表达式被替换为真实值插入时，UI 界面会闪烁。**

- **AngularJS 提供 `ng-cloak` 和 `ng-bind` 两个指令解决。**

##### 12.2.3 使用 `ng-cloak` 指令隐藏 DOM 元素

```html
<div ng-controller="HelloCtrl" ng-cloak>
	<h1>Hello, {{name}} !</h1>
</div>
```

| 要点 | 说明 |
|---|---|
| 机制 | **`ng-cloak` 指令可以隐藏 DOM 树中的任意节点，直到 Angular 为处理整个页面做好准备之后，才会将 DOM 元素显示出来** |
| 用法 | **为了隐藏 DOM 元素，只需将该指令放入对应的 DOM 元素即可** |
| **全动态首页** | **如果应用的首页是由很多动态部分组成，可以将 `ng-cloak` 放置在 `<body>` 元素上，从而隐藏整个页面的内容** |
| **半静态首页** | **如果是由一部分静态、一部分动态组成，那么将 `ng-cloak` 放入动态部分的元素上更好，因为 Angular 加载启动时就可以看到静态元素** |
| 底层实现 | **`ng-cloak` 底层使用 CSS 规则隐藏那些元素，然后在 Angular 准备就绪后再将这些元素显示，之后在编译 DOM 树**；**隐藏 DOM 元素所对应的 CSS 规则（匹配 `ng-cloak` 属性）** |

> [!warning] `ng-cloak` 的经典陷阱
> **`ng-cloak` 依赖一段 CSS 才能生效**（`[ng-cloak]{display:none !important;}`）。
> 这段 CSS 由 `angular.js` **在加载时动态注入**——如果 `angular.js` 本身还没加载完，或者你把 CSS 放在了别处，就会出现"**`ng-cloak` 没起作用、花括号照样闪**"的现象。
> 稳妥做法：**在自己的 CSS 里手写一条 `[ng-cloak] { display: none !important; }`**。

##### 12.2.4 使用 `ng-bind` 指令隐藏表达式

**① `ng-cloak` 没解决的问题**：**`ng-cloak` 解决 UI 界面闪烁问题，但它并没有解决另一个问题——用户在动态脚本完全解析之前无法看到任何内容。**

**② 理想方案与现实**：**理想情况下，应该在服务端预渲染首页，然后在 AngularJS 准备就绪时将首页与动态 JavaScript 结合，但没有好的技术支持 Angular 服务端的渲染。**
**因此，如果首页主要是静态内容构成，可以使用 `ng-bind` 指令来替换插值表达式。**

```html
<div ng-controller="HelloCtrl">
	Hello, {{name}}
</div>
```

替换为：

```html
<div ng-controller="HelloCtrl">
	Hello, <span ng-bind="name"></span>!
</div>
```

| 要点 | 说明 |
|---|---|
| 为什么有效 | **使用 `ng-bind` 保证花括号的 Angular 表达式不会在 HTML 中出现**；**浏览器无法识别自定义属性（`ng-bind`），所以就忽略它们** |
| **额外收益：默认值** | **使用该技术还可以通过原始的 HTML 代码为表达式提供默认值** |
| **适用范围（重要）** | **此处介绍使用 `ng-bind` 隐藏表达式的技术只应该用于首页**；**在随后的页面可以安全地使用插值表达式，因为 Angular 已经加载完成并准备就绪** |

**带默认值的写法**：

```html
<div ng-controller="HelloCtrl">
	Hello, <span ng-bind="name">Your name</span>!
</div>
```

> [!warning] 原文编号重复
> 12.2 下**出现了两个"3、"**：先是"**3、使用 ng-cloak 指令隐藏 DOM 元素**"，紧接着又是"**3、使用 ng-bind 指令隐藏表达式**"。**如实标注原文编号重复。**

##### 12.2.5 引用 Angular 和应用脚本文件

###### 12.2.5.1 引用脚本文件：放 `<head>` 还是放底部

| 页面类型 | 建议 |
|---|---|
| **大量静态内容 + 极少量 JS** | **将 `<script>` 放在首页底部是很好的做法**——**JS 的文件下载和解析不会阻塞其他内容的下载，也不阻塞 HTML 的渲染**；**同时使用 `ng-bind` 指令以便在页面加载和处理中隐藏数据绑定** |
| **高度动态的、由 JS 驱动的 Web 应用** | **这种方法不好**；**否则，就将 `<script>` 放到 `<head>` 标签中，然后使用 `ng-cloak` 指令** |

> [!note] 决策树
> **静态为主 → `<script>` 放底部 + `ng-bind`；动态为主 → `<script>` 放 `<head>` + `ng-cloak`。**

###### 12.2.5.2 Angular 和异步模块定义（AMD）

| 概念 | 说明 |
|---|---|
| **AMD** | **异步模块定义（AMD）是由 Require.js 和类似的 JS 库推行的一种规范**，**其目标是为异步加载的可复用 JS 模块制定一套通用规则** |
| AMD 模块能力 | **可以按需加载，并能实现各模块相互依赖**；**主要关心脚本加载问题**，**它允许将应用拆分成多个小文件，然后在需要时仅异步加载所需的那部分文件** |
| **Angular 的模块** | **Angular 中模块（modules）用于定义不同 JS 类和对象在运行时应该如何组合在一起**；**Angular 模块不会执行任何脚本加载操作，相反，Angular 期望在应用启动前所有模块已经加载** |
| **结论** | **当前 Angular 版本，所有脚本在应用启动前必须全部加载到浏览器，因此异步按需加载完全没用** |

> [!warning] 原文笔误
> "由于压缩工具一般会对函数参数名**重名命**" 应为**重命名**；"它允许**讲**应用拆分成多个小文件" 应为**将**。
> 另：**"AMD 对 AngularJS 完全没用"这一结论是 1.x 时代的判断**——后来通过 `ocLazyLoad`、以及 Angular 2+ 的路由级懒加载，按需加载才成为可能。原文结论有时代局限，**按原文记录**。

> [!question] 第 12 章自测
> 1. 为什么压缩后 AngularJS 会找不到依赖？（**压缩把参数名改成 `e`/`f`，DI 靠参数名推断**）
> 2. 数组风格注解的结构是什么？（**前面是依赖名字符串，最后一个元素是函数本身**）
> 3. 数组风格的缺陷是什么？怎么解决？（**参数要写两遍、易漏易错；用 ng-annotate 之类工具自动生成**）
> 4. 预加载模板的两种方法？（**`<script type="text/ng-template">` + 预填充 `$templateCache`**）
> 5. `<script type="text/ng-template">` 放错位置会怎样？（**Angular 认不出，仍然走网络下载**）
> 6. 模板模块是怎么组织的？（**每个模板一个模块（模块名=模板 URL）→ 聚合进 `templates` 模块 → 主模块依赖 `templates`**）
> 7. `ng-cloak` 与 `ng-bind` 各解决什么问题？`ng-cloak` 解决不了什么？
> 8. `ng-bind` 的额外收益是什么？（**可以在 HTML 里写默认值**）
> 9. 脚本放 `<head>` 还是底部？怎么选？
> 10. 为什么 AMD 对当时的 AngularJS 没用？（**Angular 模块不做脚本加载，启动前必须全部加载完**）

---

## 未纳入源文件

> [!warning] 缺失章节清单（如实标注，不做补写）
> 本次合并组共 11 个成员，对应原书 **第 1、2、3、4、5、6、7、8、9、11、12 章**。
> **第 10 章在语料中完全不存在**（`groups.json` 的 11 个成员里没有它，`corpus/` 下也没有对应文件）。
> **本章标题与内容均未知，不做任何推测性补写。**

| 缺失位置 | 状态 | 说明 |
|---|---|---|
| **第 10 章（整章）** | **语料缺失** | 标题与内容均未知 |
| 2.1、2.2 | **语料缺失** | 第 2 章语料直接从 2.3 开始（该章仅约 3.1k 字符，且完全没有出现测试框架内容） |
| 4.1 | **语料缺失** | 第 4 章语料直接从 4.2 开始 |
| 8.3 | **语料缺失** | 第 8 章从 8.2 直接跳到 8.4 |
| 11.2 | **语料缺失** | 第 11 章从 11.1 直接跳到 11.3 |
| 3.7 之第 3 项 | **原文跳号** | 从"2、构造级与实例级方法"直接跳到"4、自定义方法" |
| 8.6.1 之第 8 项 | **原文跳号** | 从"7、实现分页组件"直接跳到"9、为指令添加分页跳转回调" |
| 9.2.4 之后 | **语料截断** | 第 9 章语料停在 `compile: function(element, attrs, transcludeFn) {` |
| 12.1.3.3（provider 风格） | **语料截断** | 只剩一行孤立的 `}]);` |
| 8.8 结尾 | **语料截断** | 停在 `viewValue !== original表示` |

> [!note] 语料整体质量提示
> 本批语料为 **txt 纯文本抽取件**：**无页码标记、无图、无完整代码缩进**，且**存在大量拼写/括号/引号笔误**（如 `angualr`、`fucntion`、`retrict`、`$locaton.serach`、`AnuglarJS`）。
> 笔记中所有已发现的问题**均已在对应小节用 `> [!warning]` 就地标注**，**没有替原文圆过去**。
> 另：第 5 章两处 `<title>` 写作 **"Chapter 8 - ..."**，与本章编号不符，判断为**原文沿用了另一版章节编号**，已就地标注。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> **框架与心智模型（第 1 章）**
> 1. AngularJS 的模板系统有哪三个独特性？为什么"不要显式刷新 DOM"？
> 2. `$scope` 从哪来？`$rootScope` 什么时候创建？哪些指令会创建新作用域？
> 3. **`ng-model="name"` 写在 `ng-controller` 里为什么会"断绑定"？正确写法是什么？**（原型链遮蔽 → 绑定 `thing.name`）
> 4. 为什么不推荐用 `$parent`？
> 5. 作用域事件的 `$emit`/`$broadcast`/`$on` 与 DOM 事件什么关系？为什么原文说"应当谨慎使用"？
> 6. 为什么控制器里绝对不能操作 DOM？
> 7. `value` / `constant` / `service` / `factory` / `provider` 五者各注册什么？哪个能在 config 阶段配置？注入时叫什么名字？
> 8. 模块的两个阶段各干什么？为什么"应用没有单一入口"？
> 9. 父模块与子模块有同名服务，谁覆盖谁？
>
> **工程组织（第 2 章）**
> 10. 五个顶级目录 + 四个根目录文件分别是什么？`build` 与 `dist` 的区别？
> 11. 文件命名约定：子模板后缀？测试文件后缀？
> 12. "一个文件一个模块"为什么最明智？取回已有模块的正确调用是什么？
>
> **后端通信（第 3 章）**
> 13. `$http` 的 config 有哪些属性？`timeout` 单位？
> 14. `$http.post` 默认转 JSON 时会丢掉什么？怎么破？
> 15. JSONP / CORS / 服务端代理三者取舍？
> 16. `$q` 的 deferred 与 promise 各是什么？为什么回调需要 `$digest` 才执行？
> 17. `$q.all` 的履行/拒绝条件？`$q.when` 干什么？
> 18. `then(fn)` 与 `success(fn)` 的回调参数差别？
> 19. `$resource` 的类级/实例级方法名？`'@_id.$oid'` 的 `@` 是什么？
> 20. `Users.query()` 立刻返回的是什么？紧接着读 `.length` 会怎样？
> 21. 拦截器里为什么要用 `$injector.get('$http')`？
> 22. 测试 `$http` 的六个步骤？（`module` → `inject` → `$new()` → `$controller_` → `whenGET().respond()` → `flush()`）
>
> **显示与格式化（第 4 章）**
> 23. 四套条件显示指令集？哪些移除 DOM、哪些只改 CSS？性能上怎么选？
> 24. `ng-repeat` 的四个特殊变量？迭代对象属性时顺序由什么决定？
> 25. `ng-repeat-start`/`ng-repeat-end` 解决什么？
> 26. 为什么 `ng-click` 里不能写 `{{ }}`？
> 27. 内置过滤器两大类？数组变换类用于非数组会怎样？
> 28. 避免过滤器重复执行的技巧？（中间变量 `filterBacklog=(...)`）
> 29. `orderBy` 为什么要放在 `filter` 之后？
> 30. 自定义过滤器怎么注册？第一个参数是什么？在 JS 里取过滤器的两种方式？
> 31. 为什么过滤器不该输出 HTML？`10 $digest() iterations reached` 由什么引起？
>
> **表单（第 5 章）**
> 32. `ngBind` 与 `ngModel` 的方向差别？`required` 禁止哪三种值？
> 33. 输入无效时视图和模型各是什么状态？
> 34. `ng-true-value` / `ng-false-value` 干什么？
> 35. `ngOptions` 理解表达式的通用语法？"值相同但引用不同"为什么选不中？
> 36. `$formatters` 与 `$parsers` 各管哪个方向？
> 37. 四个状态 CSS 类？表单/字段的控制器靠什么挂到作用域上？
> 38. `ngSubmit` 与 button 上 `ngClick` 能同时用吗？
> 39. 重置表单要把状态清回 pristine 用哪个方法？最低版本要求？
>
> **导航（第 6 章）**
> 40. hashbang URL 的三条性质？
> 41. `$location` 的 `url()`/`path()`/`search()`/`hash()` 各返回什么？
> 42. 为什么需要 `$anchorScroll`？
> 43. 开 HTML5 模式要注入哪个 provider？服务端要做什么？
> 44. `:userid` 在什么情况下不匹配？
> 45. `resolve` 返回 promise 时 AngularJS 会怎么做？取消路由更新后地址栏会恢复吗？
> 46. `$route` 的两大局限？
>
> **安全（第 7 章）**
> 47. 为什么说"客户端安全"是伪命题？
> 48. 保护局部模板要设哪三个响应头？退出时最安全的做法是什么？
> 49. cookie 要设哪两个参数为 true？
> 50. `ng-bind-html` 的白名单过滤什么？
> 51. JSON 注入的前缀是什么？它为什么能防住？
> 52. XSRF 的 cookie 名与 header 名？
> 53. `securityRetryQueue` 的 `retryAll` / `cancelAll` 何时调用？
> 54. 路由 `resolve` 被拒绝会怎样？地址栏回退吗？
>
> **指令（第 8、9 章）**
> 55. 指令的两个职责？
> 56. 编译函数 vs 链接函数的调用次数差别？为什么 compile 里没有作用域？
> 57. 指令定义对象的 13 个字段？
> 58. `scope` 的三个选项？`@` / `=` / `&` 三种接口？`@` 最大的坑？
> 59. `require` 的控制器注入到 link 的第几个参数？`?` 与 `^` 前缀？
> 60. `$setValidity` 的参数顺序？验证非法时返回什么？
> 61. `transclude: true` 与 `'element'` 的区别？`ng-repeat` 用哪个？
> 62. **嵌入内容绑定的是哪个作用域？**
> 63. 嵌入函数本质是什么？访问它的两个位置？
>
> **健壮性与部署（第 11、12 章）**
> 64. 为什么说 AngularJS 不是字符串模板引擎？
> 65. `$parse` 返回什么？何时有 `assign`？
> 66. 不写 `$apply` 会怎样？哪四种情况会引发模型变化？
> 67. `$digest` 一般跑几轮？上限？超出后抛的错包含什么信息？
> 68. 加速 `$digest` 的两条路？为什么不要在 watch 里读 DOM？
> 69. `$digest` 与 `$apply` 的范围差别？`$timeout` 第三参 `false` 的作用？
> 70. 深度监视的代价？三种"全名"方案的取舍？
> 71. `ng-repeat` 慢的两个原因？
> 72. 为什么压缩后 AngularJS 找不到依赖？数组注解的结构？
> 73. 模板预加载的两种方法？`<script type="text/ng-template">` 放错位置的后果？
> 74. `ng-cloak` 与 `ng-bind` 各解决什么？`ng-cloak` 的经典陷阱？
> 75. 脚本放 `<head>` 还是底部，怎么选？为什么 AMD 对当时 AngularJS 没用？

## 相关笔记

- [[AngularJS]]
- **双向绑定**
- **脏检查**
- **$scope**
- [[依赖注入]]
- **指令**
- **$http**
- **路由**
- **表单校验**
- **端到端测试**
- [[JavaScript]]
- **前端工程化**

