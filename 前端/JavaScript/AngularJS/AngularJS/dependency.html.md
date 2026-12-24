---
title: "dependency.html（AngularJS 依赖注入 DI）"
source: "dependency.html.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 3380
---

# dependency.html（AngularJS 依赖注入 DI）

> [!abstract] 主线
> 本文讲 AngularJS 的**依赖注入（DI / IoC）**机制：所有功能组件（如 `$http`、`$rootScope`）都挂在**注入器（injector）**这个容器里，组件之间不能直接互调，必须通过 injector 取实例。核心三件事：**注册 provider（配方）** → **按需 get/invoke 取实例** → **两种注入方式（参数名注入 / 依赖数组注入，后者抗压缩）**。

> [!tip] 复习定位
> 配 [[AngularJS]]、[[依赖注入]]、**注入器**、**Provider**、**$http** 一起看。重点记：**参数名注入会被压缩破坏 → 必须用依赖数组注入**；`$get` 是 provider 的工厂方法。

## 为什么需要 DI

> [!warning] 与旧库不同
> Angular 也暴露全局 `angular` 对象、也封装 `$http`，但**不能** `angular.$http` 直接拿！必须通过**依赖注入**这个中介（`angular.injector(['ng'])`）取组件实例。

> [!note] 容器思维
> DI 模式下，所有组件必须经**容器**才能互相访问——你必须通过中介才能获得某组件实例。这个中介叫**注入器（injector）**。

## 注入器 / injector

> [!note] 本质
> 注入器是 AngularJS 框架实现与开发的关键，是一个 **DI / IoC 容器**实现。Angular 把功能分成不同类型组件，统称**供给者 / provider**（`$injector` 可自动注入 `$httpProvider`、`$rootScopeProvider` 等）。

> [!note] 组件解耦
> 组件之间**不可直接互相调用**，必须经注入器。好处：组件相互解耦，对象生命周期管理甩给注入器。

> [!note] 注入器的两个重要功能
> 1. **集中存储所有 provider 的配方**：配方 = 名称 + 类构造函数。启动时 provider 用配方在注入器内注册（如 `$httpProvider` 以 `"$http"` 注册）。
> 2. **按需提供实例**：其他组件（如控制器）用 `"$http"` 这个名字向注入器请求，即得 http 服务实例。

## 注册服务组件

> [!note] Provider 定义
> 从 injector 视角，组件=功能提供者，称 **Provider**，以 JS 类（构造函数）形式封装。
> - 服务名用字符串标识：`"$http"`（http 调用）、`"$rootScope"`（根作用域）、`"$compile"`（编译服务）。
> - Provider 类必须提供 **`$get` 函数（类工厂）**，injector 调它得到服务实例。
> - **名称 + 类函数 = 配方（recipe）**；注入器维护集中配方库（一个 Hash：key=服务名，value=类定义）。

> [!note] 示例：注册 ezHello 服务
> ```js
> angular.module("ezstuff",[])
> .provider("ezHello", function(){
> 	this.$get = function(){
> 		return "hello,world!";
> 	};
> });
> ```

## 获得注入器对象

> [!note] 两种方式
> 1. **新建注入器**：`angular.injector(modules, [strictDi])`。
> 2. **取已创建的注入器**（框架已启动）：`var injector = angular.element(dom_element).injector();`

## 通过注入器调用 API

> [!note] invoke() 与 get()
> | 方法 | 用途 | 示例 |
> |---|---|---|
> | `injector.invoke(fn)` | 直接调用户函数，按参数名注入依赖（推荐惯例） | `angular.injector(['ng']).invoke(function($http){...})` |
> | `injector.get(name)` | 取指定名称的服务实例 | `var my$http = angular.injector(['ng']).get('$http')` |

> [!note] 推荐用法 invoke
> ```js
> angular.injector(['ng']).invoke(function($http){
> 	// do sth. with $http
> });
> ```

## 注入的方式和原理

### 参数名注入

> [!note] 原理
> 执行 `invoke()` 时，Angular 把待注入函数**定义转成字符串**，用正则检查参数表，发现并注入依赖：

```js
var myfunc = function($http){
	// do sth. with $http
};
injector.invoke(myfunc); // 函数定义被转字符串做参数名检查
```

> [!warning] 易错点（压缩破坏）
> 对 JS 代码**压缩混淆**时，`$http` 可能被改名 → 注入失败。这是参数名注入的致命缺陷。

### 依赖数组注入

> [!note] 抗压缩写法
> 传入 invoke 的是一个**数组**：最后一项是实际函数，其余项声明要注入的服务名。注入器按数组顺序依次注入，函数参数名无关紧要：

```js
var myfunc = ["$http", "$compile", function(p1, p2){
	// do sth. with p1($http), p2($compile)
}];
injector.invoke(myfunc);
```

> [!tip] 结论
> 生产环境务必用**依赖数组注入**（或 `ng-annotate` 自动加注解），避免压缩后 DI 失效。

> [!info] 建议复习原示例
> `dependency.html` 用 `angular.injector(["ng","ezstuff"]).invoke(function(ezHello){...})` 演示了**自定义 provider 的注入**；核心结论是 AngularJS 的"自动注入"本质是**把函数转字符串解析参数名（或读数组注解）匹配配方库**——所以压缩场景必须显式声明。

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么不能 `angular.$http` 直接访问？必须通过什么？
> 2. 注入器（injector）是什么？它实现了哪两个功能？
> 3. 组件之间为何不能直接互调？好处是什么？
> 4. Provider 的配方由哪两部分组成？配方库存的是什么结构？
> 5. `$get` 函数的作用？
> 6. 取注入器有哪两种方式？
> 7. invoke() 与 get() 的区别？
> 8. 参数名注入的原理？为何压缩后会失败？
> 9. 依赖数组注入怎么写？为何能抗压缩？
> 10. 注册一个自定义服务（如 ezHello）用哪个 API、怎么写 $get？

## 复习检查清单

- [ ] 为什么不能写 `angular.$http` 直接取 http 服务？必须经过什么中介、写出取实例的表达式。
- [ ] 注入器（injector）的本质是什么？它作为容器实现了哪两个功能？
- [ ] 注入器集中存储的"配方（recipe）"由哪两部分组成？配方库是什么数据结构？
- [ ] 为什么 AngularJS 里组件之间不能直接互相调用？带来的两个好处是什么？
- [ ] Provider 是什么？以什么形式封装？Provider 类必须提供哪个函数、它叫什么名字、作用是什么？
- [ ] 写出用 `angular.module(...).provider("ezHello", ...)` 注册一个返回 `"hello,world!"` 的自定义服务的完整代码。
- [ ] 获取注入器对象有哪两种方式？分别写出 API（新建 / 从已有 DOM 元素取）。
- [ ] `injector.invoke(fn)` 与 `injector.get(name)` 的区别是什么？各举一个调用示例。
- [ ] 参数名注入的原理是什么（Angular 对函数定义做了什么操作）？为什么代码压缩后会失效？
- [ ] 依赖数组注入怎么写？数组最后一项是什么、前面各项是什么？为什么它能抗压缩？
- [ ] 生产环境避免压缩导致 DI 失效有哪两种做法？
- [ ] `dependency.html` 示例中如何把自定义 provider 所在模块 `ezstuff` 一起注入？写出调用形式。

## 相关笔记

- [[AngularJS]]
- [[依赖注入]]
- **注入器**
- **Provider**
- **配方**
- **$http**
- **$rootScope**
- **$compile**
- **IoC容器**
- **服务**
- **代码压缩**
- [[JavaScript]]
