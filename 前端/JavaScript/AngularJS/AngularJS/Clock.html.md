---
title: "Clock.html（AngularJS 指令与作用域与数据绑定）"
source: "Clock.html.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 6264
---

# Clock.html（AngularJS 指令与作用域与数据绑定）

> [!abstract] 主线
> 用 `ez-clock` / `ez-namecard` 示例串起 Angular 1.x 的核心心智模型：**静态 HTML 模板 + 指令实现**由框架拼装成"会动的视图"。本文覆盖五块：模板与指令、启动引导过程、数据如何传给指令、**作用域**（$rootScope / 层级 scope / ng-controller）、以及**数据绑定**（`$watch` 数据→视图、`$apply` 视图→数据，合起来是双向绑定）。

> [!tip] 复习定位
> 配 [[AngularJS]]、**指令**、**作用域**、**数据绑定**、**双向绑定** 一起看。重点记清：**编译只一次、link 只调用一次，故必须用 `$watch` 持续监听**；改数据要用 `$apply` 触发监听。

## 模板与指令

> [!note] 两个部件
> - **模板**：含特殊标记（如 `ng-app`、`ez-clock`）的静态 HTML 文件。这些标记叫**指令（directive）**。
> - **指令实现**：JavaScript 文件。
> - AngularJS 把"模板"和"指令实现"拼装成最终**视图**。

> [!note] 指令为何叫"指令"
> `ez-clock` 这类非标准标签，框架看到它会**解释**并展开成浏览器能懂的东西（HTML 元素 + 脚本），这个解释过程叫**编译（compile）**。指令是一种新型 API：在静态 HTML 中"植入"动态行为。

> [!tip] 声明式思维
> 用 Angular 开发要从**构造声明式界面模板**开始；现成指令不够用就自定义指令，是迭代过程。把 DOM 操作封装成指令，便于分工与复用（有人写指令、有人写模板），且模板语义性更强、指令升级不影响模板。

## 启动引导过程

> [!note] angular.min.js 载入后的动作
> 浏览器建好 DOM 树后，Angular 执行：
> 1. 找到有 `ng-app` 属性的 DOM 节点；
> 2. 以该节点为根搜索自定义指令（如发现 `ez-clock`）；
> 3. 调用 `ez-clock` 的指令实现（指令工厂）展开；
> 4. 展开操作用一个 `div` 替换自定义标签，并创建定时器刷新 `div.innerText`。

## 将数据传递给指令

> [!note] 用属性传参
> 声明式模板里显示数据，常用"给指令加属性"指定数据对象变量名，相当于向指令（解释器）传参：

```html
<ez-namecard data='window.sb'></ez-namecard>
```

> 早期实现用 `eval(attrs.data)` 取 `sb` 值并填充 DOM。

> [!warning] 命名空间污染
> `sb` 默认挂在 `window` 上（`window.sb`），全挂 window 迟早命名冲突。Angular 引入自用命名空间 **`$rootScope`**，让 `sb` 挂到 `$rootScope.sb`。

## 作用域 / Scope

> [!note] $rootScope 与内置指令
> - `ng-app`：启动引导时创建 **`$rootScope`** 对象。
> - `ng-init`：在作用域上初始化变量（示例中在 `$rootScope` 上建 `sb` 对象）。
> - 实现里改用 `scope.$eval(attrs.data)` 替代 `eval`（不再依赖全局 window）。

> [!warning] link 里的 scope 是 $rootScope 吗？
> `link` 函数的 `scope` 参数与 `$rootScope` **通常是同一个**（在 `ng-app` 根下未建新作用域时）。

## 层级的作用域

> [!note] 每个 DOM 有对应 scope
> 从 `ng-app` 开始的 DOM 子树上，每个 DOM 对象都有对应 scope：
> - `body`（有 `ng-app`）的 scope = `$rootScope`。
> - **默认子元素不创建新作用域**，其 scope 就是最近祖先的 scope（故 `ez-namecard` 及其 3 个 div 子元素 scope 都是 `$rootScope`）。
> - 某些指令（如 **`ng-controller`**）会创建**新作用域**，新 scope 的原型是其最近祖先的 scope（原型继承），所以仍能访问 `sb`。

> [!warning] 易错点
> 新作用域是**原型继承**老作用域——能读到父级变量，但往新 scope 写同名属性只会"遮蔽"父级，不会改父级。

## 监听数据的变化

> [!note] 编译只执行一次
> 编译只在启动引导时执行一次 → `link` 函数只调用一次。若数据变化、不监听，界面与数据就会不同步。

> [!note] $watch 单向绑定（数据→界面）
> ```js
> $watch(watchExpression, listener, [objectEquality]);
> ```
> - `watchExpression`：要监听的表达式，如 `"sb"`。
> - `listener`：变化时的回调，Angular 传入**新值 `nv` 与旧值 `ov`**。
> - `objectEquality`：若监听值是**对象**，须置 `true`（深比较）。
> - 数据变 → 界面自动更新，即**数据→界面单向绑定**。

```js
scope.$watch(attrs.data, function(nv, ov){
	var fields = element.find("span");
	fields[0].textContent = nv.name;
	fields[1].textContent = nv.gender;
	fields[2].textContent = nv.age;
}, true);
```

## 如何修改数据

> [!note] 界面→数据单向绑定
> 给 `input` 挂监听（如 `keyup`），在回调里改 `sb` 变量 → 用户操作自动同步到数据，即**界面→数据单向绑定**。示例用 `ez-logger` 指令把 DOM 内容绑定到指定变量验证效果。

## 数据变化的传播

> [!note] 双向绑定的两个方向
> | 方向 | 机制 |
> |---|---|
> | 数据 → 界面 | `scope.$watch()` 监听变化，更新界面 |
> | 界面 → 数据 | 在 DOM 上监听事件改数据，并用 **`$apply()`** 传播变化 |

> [!note] $watch 与 $apply
> - 每个 scope 维护私有**监听队列**；每次 `$watch` 向队列塞一个监听函数。
> - 改数据必须用 `$apply`，它会自动调用监听队列里的函数：

```js
// 方法1：直接改，不会自动触发监听
scope.sb.name = 'Tonny';

// 方法2：用 $apply，改完自动触发监听
scope.$apply("sb.name = 'Tonny'");

// 方法3：直接改，再手动 $apply 传播
scope.sb.name = 'Tonny';
scope.$apply("");
```

> [!warning] 易错点（必须 $apply）
> 对数据变化的监听**总要靠 `$apply` 调用激活**。某些情况 Angular 自动调 `$apply`（如初次编译）；但 Angular 没机会调时就得**手工调**。否则直接改对象，界面不刷新。

## 实现指令

> [!note] 三种实现演进
> 1. **eval 版**：`var sb = eval(attrs.data);` 依赖全局 window，已不推荐。
> 2. **$eval 版**：`var sb = scope.$eval(attrs.data);` 走 scope，避免全局污染。
> 3. **$watch 版**：用 `scope.$watch` 监听 + `setInterval` 里 `scope.$apply(...)` 驱动变化。

```js
angular.module("ezstuff",[])
.directive("ezNamecard", function(){
	return {
		restrict : "E",
		template : "<div class='namecard'>",
		replace : true,
		link : function(scope, element, attrs){
			var sb = scope.$eval(attrs.data);
			element.append("<div>name : " + sb.name + "</div>")
				.append("<div>gender : " + sb.gender + "</div>")
				.append("<div>age : " + sb.age + "</div>")
		}
	};
});
```

> [!note] 指令定义对象字段
> - `restrict : "E"` → 作为**元素（Element）**使用；`"A"` 表示作为**属性（Attribute）**（如 `ez-logger`）。
> - `template`：替换用的 HTML 片段。
> - `replace : true`：用 template 替换原自定义标签。
> - `link(scope, element, attrs)`：编译后对每个匹配元素调用一次，做 DOM 操作与监听。

```js
.directive("ezLogger", function(){
	return {
		restrict : "A",
		link : function(scope, element, attrs){
			var model = attrs.data;
			scope.$watch(model, function(nv){
				var cnt = JSON.stringify(nv, null, "\t");
				element.html("<pre>" + cnt + "</pre>");
			}, true);
		}
	};
});
```

> [!info] 建议复习原示例
> `Clock.html` 配套 `ez-clock`（定时器刷新 `innerText`）与 `ez-namecard`/`ez-logger`（演示 `$watch`+`$apply` 双向绑定）；核心结论是 **Angular 1.x 的"自动同步"本质是 `$watch` 队列 + `$apply` 脏检查触发**，并非语言级响应式。

> [!question] 自测（合上书能答出来才算过关）
> 1. AngularJS 的"两个部件"是什么？模板与指令实现如何拼成视图？
> 2. 启动引导时 Angular 对 ng-app 节点做了哪几步？
> 3. 用属性给指令传参（如 data='sb'）的初衷是什么？为什么后来不用 eval？
> 4. ng-app 与 ng-init 分别创建了/初始化了什么？
> 5. link 里的 scope 和 $rootScope 什么关系？
> 6. 默认子元素会创建新作用域吗？哪个指令会创建新作用域？新 scope 如何访问父变量？
> 7. 为什么编译只一次就必须用 $watch？
> 8. $watch 的三个参数含义？监听对象为何要 objectEquality=true？
> 9. 数据→界面 与 界面→数据 各靠什么机制？
> 10. 直接改 scope.sb.name 为何界面不刷新？$apply 的三种调用方式？
> 11. restrict "E" 与 "A" 的区别？
> 12. replace:true 的作用？

## 复习检查清单

### 模板、指令与启动引导

- [ ] AngularJS 的"两个部件"是什么？它们如何被拼装成最终视图？
- [ ] 为什么 `ez-clock` 这类非标准标签需要"编译"？编译这个过程的含义是什么？
- [ ] 启动引导时，Angular 找到 `ng-app` 节点后依次做了哪四步？
- [ ] 用属性给指令传参（如 `data='window.sb'`）的初衷是什么？为什么后来要换成 `scope.$eval`？

### 作用域

- [ ] `ng-app` 启动时创建了什么对象？`ng-init` 在作用域上做了什么？
- [ ] `link` 函数里的 `scope` 与 `$rootScope` 通常是什么关系？
- [ ] 默认子元素会创建新作用域吗？哪个指令会创建新作用域？新 scope 通过什么机制访问父变量？
- [ ] 原型继承下，往子 scope 写同名属性会改到父级吗？实际发生了什么？

### 数据绑定与监听

- [ ] 为什么说"编译只执行一次"就必须用 `$watch`？如果不用会怎样？
- [ ] `$watch(watchExpression, listener, objectEquality)` 三个参数各是什么含义？
- [ ] 监听的值是对象时为什么要传 `objectEquality=true`？
- [ ] 数据→界面 与 界面→数据 两个方向各自靠什么机制实现？
- [ ] 直接写 `scope.sb.name = 'Tonny'` 为什么界面不刷新？`$apply` 有哪三种调用方式？
- [ ] 每个 scope 维护的"监听队列"是什么？`$watch` 和 `$apply` 分别往/从它做什么？

### 指令实现

- [ ] 指令实现的三种演进版本（eval / $eval / $watch）各自的写法与问题是什么？
- [ ] `restrict: "E"` 与 `"A"` 的区别是什么？各举一个示例指令。
- [ ] `replace: true` 的作用是什么？`link(scope, element, attrs)` 何时被调用、用来做什么？
- [ ] 写出 `ezNamecard` 指令的完整定义，包含 restrict、template、replace、link 四个字段。
- [ ] `ez-clock` 与 `ez-logger` 两个示例分别演示了什么？核心结论（Angular 1.x 自动同步的本质）是什么？

## 相关笔记

- [[AngularJS]]
- **指令**
- **作用域**
- **$rootScope**
- **$watch**
- **$apply**
- **数据绑定**
- **双向绑定**
- **ng-app**
- **ng-controller**
- **ng-init**
- **声明式模板**
- **脏检查**
- [[JavaScript]]
