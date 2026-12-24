---
title: "Controller.html（AngularJS MVVM 与控制器 $scope）"
source: "Controller.html.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 2528
---

# Controller.html（AngularJS MVVM 与控制器 $scope）

> [!abstract] 主线
> 本文落到 AngularJS 的 **MVVM 分层**与 **Controller / `$scope`**：Angular 吸收 MVC 但更接近 MVVM——Model、ViewModel（`$scope`）、View、Controller 各司其职；Controller 无状态、只初始化和参数化 `$scope`；`$scope` 是把 DOM 连到控制器的执行上下文，且**所有 `$scope` 遵循原型继承**向上回溯到 `$rootScope`。

> [!tip] 复习定位
> 配 [[AngularJS]]、**MVVM**、**控制器**、**作用域**、**$scope**、**ng-controller** 一起看。重点记：**Controller 不保存状态、不连远程服务**；**`$scope` 原型继承，找不到属性就向上找父 `$scope` 直到 `$rootScope`**。

## MVVM 模式

> [!note] 三层组成
> MVVM = **Model - View - ViewModel**，由视图、视图模型、模型三部分实现 UI 逻辑、呈现逻辑、状态控制、数据与业务逻辑的分离。Angular 吸收传统 MVC 原则但不严格 MVC，更接近 MVVM。

### Model

> [!note] 职责
> 封装与业务逻辑相关的数据及对数据的处理方法，有直接访问数据的权利（如访问数据库）。Model **不依赖 View 和 ViewModel**——不关心如何显示或被操作，也**不含任何界面相关逻辑**。

### ViewModel

> [!note] 职责
> ViewModel 是**提供特定数据和方法以维护指定 view 的对象**，它就是 **`$scope` 对象**，仅存在于 AngularJS 应用中。`$scope` 只是个简单 JS 对象，用简单 API **侦测和广播状态变化**。Model 通过 `$scope` 与 ViewModel 互动、监听 Model 变化。

### Controller

> [!note] 职责
> 负责设置**初始状态**和**参数化 `$scope` 方法**以控制行为。需指出：**Controller 不保存状态，也不和远程服务互动**（无状态）。

### View

> [!note] 职责
> View 是 Angular 解析后**渲染并绑定生成的 HTML**。它帮你在 `$scope` 拥有数据参考、controller 定义行为的基础上，处理布局与互动。View 可通过 `$routeProvider` 支配。

### MVVM 的好处

> [!note] 四大优点
> | 优点 | 说明 |
> |---|---|
> | **低耦合** | View 可独立于 Model 变化；一个 ViewModel 可绑不同 View；View 变 Model 不变，Model 变 View 不变 |
> | **可重用性** | 把视图逻辑放 ViewModel，多个 View 可重用 |
> | **独立开发** | 开发专注业务逻辑/数据（ViewModel），设计专注界面（View） |
> | **可测试性** | 可针对 ViewModel 对 View 做测试 |

## $scope 与 ng-controller

### 创建控制器

> [!note] ng-controller
> `ng-controller` 创建控制器定义（一个 JS 对象如 `MyController`）。示例通过 `ng-controller="MyController"` 把 DOM 连到控制器，`$scope` 是这个连接对象，提供绑定到该 DOM（及其子元素）的**执行上下文**。

```html
<div ng-app="" ng-controller="MyController">
	请输入一个名字：<input type="text" ng-model="person.name">
	Hello <span ng-bind="person.name"></span>
</div>
<script>
	function MyController($scope) {
		$scope.person = { name: "World" };
	}
</script>
```

> [!note] 明确创建 $scope
> 要给 DOM 元素安上 controller 对象（用 `ng-controller` 指令属性），才明确创建出对应的 `$scope` 对象，从而操作作用域内任何对象数据。

### $scope 原型继承

> [!warning] 易错点（向上回溯）
> **所有 `$scope` 遵循原型继承**——都能访问父 `$scope`。对任意属性/方法，若 Angular 在当前 `$scope` 找不到，就到父 `$scope` 找；父级也没有就继续向上，直到 **`$rootScope`**（最顶级 `$scope`，对应含 `ng-app` 的那个 DOM 元素 = 根作用域关联的 DOM）。

> [!tip] 结论
> 根作用域的 DOM 就是 `ng-app` 定义处；这把 **层级的作用域**（Clock.html 笔记）串起来了——`ng-controller` 创建的新 `$scope` 正是原型继承自 `$rootScope`。

### 控制器声明方法

> [!note] 属性 + 方法
> 控制器不仅声明属性，也可声明方法。可把控制器写进外部文件：`<script src="MyController.js"></script>`。

```html
<div ng-app="" ng-controller="MyController">
	Your name:
	<input type="text" ng-model="username">
	<button ng-click="sayHello()">打招呼</button>
	<hr />
	{{ greeting }}
</div>
<script>
	function MyController($scope) {
		$scope.username = 'World';
		$scope.sayHello = function() {
			$scope.greeting = 'Hello ' + $scope.username + '!';
		};
	}
</script>
```

> [!info] 建议复习原示例
> `Controller.html` 两个 `ng-controller` 例分别演示「属性 `person.name` 双向绑定」与「方法 `sayHello()` 经 `ng-click` 改写 `greeting`」；核心结论是 **Controller 只往 `$scope` 放初始状态与方法，状态变更与同步由 `$scope` + 脏检查完成**，Controller 本身无状态。

> [!question] 自测（合上书能答出来才算过关）
> 1. AngularJS 更接近 MVC 还是 MVVM？MVVM 三层是什么？
> 2. Model 是否依赖 View/ViewModel？它能含界面逻辑吗？
> 3. ViewModel 在 Angular 里对应什么对象？它用什么机制侦测变化？
> 4. Controller 的两个职责？为什么说它"无状态、不连远程服务"？
> 5. View 是什么？它可通过哪个对象支配？
> 6. MVVM 四大好处？
> 7. ng-controller 的作用？怎么明确创建出 $scope？
> 8. 所有 $scope 遵循什么继承规则？找不到属性时怎么回溯？终点是谁？
> 9. $rootScope 对应哪个 DOM 元素？
> 10. 控制器除属性外还能声明什么？方法如何被视图调用（如 ng-click）？

## 复习检查清单

- [ ] AngularJS 更接近 MVC 还是 MVVM？MVVM 三层分别是什么、各自解决什么问题？
- [ ] Model 的职责是什么？它是否依赖 View 和 ViewModel？能否包含界面相关逻辑？
- [ ] ViewModel 在 AngularJS 里具体对应哪个对象？它用什么机制侦测和广播状态变化？
- [ ] Controller 的两个职责是什么？为什么说它"不保存状态、也不和远程服务互动"？
- [ ] View 在 AngularJS 里是什么？可通过哪个 Provider 支配？
- [ ] 说出 MVVM 的四大好处（低耦合、可重用性、独立开发、可测试性）并各解释一句。
- [ ] `ng-controller` 的作用是什么？怎样才算"明确创建"出一个 `$scope` 对象？
- [ ] 所有 `$scope` 遵循什么继承规则？在当前 `$scope` 找不到属性时如何回溯？终点是谁？
- [ ] `$rootScope` 对应哪个 DOM 元素？根作用域的 DOM 由哪个指令定义？
- [ ] 控制器除属性外还能声明什么？视图通过哪个指令调用控制器方法？写出 `sayHello()` 的示例。
- [ ] 写出一个 `ng-controller` + `ng-model` + `ng-bind` 实现 `person.name` 双向绑定的完整 HTML+JS 片段。
- [ ] 结合 Clock.html 的层级作用域，说明 `ng-controller` 新建的 `$scope` 与 `$rootScope` 的关系。

## 相关笔记

- [[AngularJS]]
- **MVVM**
- [[MVC]]
- **控制器**
- **作用域**
- **$scope**
- **$rootScope**
- **ng-controller**
- **ng-click**
- **ng-model**
- **Model**
- **ViewModel**
- [[View]]
- [[JavaScript]]
