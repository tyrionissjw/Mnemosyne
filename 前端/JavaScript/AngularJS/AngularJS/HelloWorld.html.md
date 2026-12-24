---
title: "HelloWorld.html（AngularJS 入门与内置指令）"
source: "HelloWorld.html.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 2648
---

# HelloWorld.html（AngularJS 入门与内置指令）

> [!abstract] 主线
> AngularJS 1.x 入门示例，覆盖框架五大特性与一组**内置指令**（`ng-app` / `ng-init` / `ng-model` / `ng-bind` / `ng-click` / `ng-hide`）和 `{{ }}` 表达式。主线：Angular 扩展 HTML 语法，把模板当 **DOM** 遍历编译，用指令为 DOM 指定行为，实现 **model↔view 双向绑定**。

> [!tip] 复习定位
> 配 [[AngularJS]]、**指令**、**双向绑定**、**ng-app**、**ng-model**、**ng-bind** 一起看。重点记：**ng-bind 比 `{{}}` 更适首屏**（防闪未编译模板）、**一个页面只能有一个 `ng-app` 生效**。

## AngularJS 概述与特点

> [!note] 定位
> AngularJS 是为动态 Web 应用设计的结构框架，扩展 HTML 语法以弥补静态文本构建动态应用的不足。五大特点：

| 特性 | 说明 |
|---|---|
| **双向数据绑定** | model 与 view 完全绑定：model 变 view 变，反之亦然 |
| **模板** | 模板即被浏览器解析进 DOM 的 HTML；Angular 遍历 DOM、当 DOM 操作，生成指令完成数据绑定 |
| **MVVM** | 吸收 MVC 但不严格 MVC，更接近 **MVVM（Model-View-ViewModel）** |
| **依赖注入** | 内建 DI 子系统，便于开发/理解/测试 |
| **指令** | 创建自定义标签、装饰元素或操作 DOM 属性 |

> [!note] 指令集与 DSL
> AngularJS 指令集让 HTML 变成**特定领域语言（DSL）**，是扩展浏览器能力的技术。编译 DOM 期间，关联指令被检测并执行，从而为 DOM 指定行为或改变它。

## 指令与编译

> [!note] 指令本质
> - 指令以**前缀 `ng-`** 的新属性扩展 HTML（也称"指令属性"），是绑定在 DOM 元素上的函数。
> - 指令指示"当关联 HTML 结构进入**编译阶段**时应执行的操作"，本质只是编译器编译到相关 DOM 时要执行的函数。

> [!warning] 编译顺序
> 浏览器解析 HTML 时，指令属性像普通属性一样被解析；Angular 应用启动后，编译器遍历 DOM 树找指令属性，在一个 DOM 元素上找到多个指令会被**收集、排序、按优先级执行**。

## 内置指令示例

### ng-app

> [!note] 应用根
> `ng-app` 标明一个 AngularJS 应用，触发**自动初始化**并标记应用根作用域、载入相关模块，以其所在标签为根节点开始编译 DOM。其内的指令都会被编译器编译解析。

> [!warning] 易错点
> **一个页面只能有一个 `ng-app` 生效**——多余的 `ng-app` 不会生效（示例里第二个 `ng-app=""` 实际不参与引导）。

### ng-init

> [!note] 初始化数据
> `ng-init` 为应用定义初始值，如 `ng-init="quantity=1;price=5"` 或 `ng-init="names=['Tom','Jerry','Gaffey']"`。通常**会用控制器或模块代替它**（生产不推荐 ng-init 写逻辑）。

### 数据绑定 `{{ }}` 表达式

> [!note] 插值表达式
> 双花括号 `{{ }}` 把数据绑定到 HTML，类似 JS 代码片段，可含文字、运算符、变量；支持数字、字符串、对象、数组：`{{ quantity * price }}`、`{{ names[0] }}`。

```html
<div ng-app="" ng-init="name='World'">
	Hello {{ name }}！
</div>
```

### ng-model（双向绑定）

> [!note] 视图→模型
> `ng-model` 把应用数据绑定到 HTML 元素，实现 **model 与 view 双向绑定**，并把相关处理事件（如 change）绑到标签上，无需手工处理事件即可完成数据展现。

```html
<div ng-app="">
	请输入任意值：<input type="text" ng-model="name"/>
	你的输入：{{ name }}
</div>
```

### ng-bind

> [!note] 与 `{{}}` 的差别
> `ng-bind` 与 `{{}}` 异曲同工，但 **`ng-bind` 在 Angular 解析渲染完毕后才显示数据**。

> [!warning] 首屏防闪
> 用 `{{}}` 时，浏览器先加载渲染页面、Angular 才解析，所以**首屏数据绑定建议用 `ng-bind`**，避免用户看到未渲染的模板（花括号闪烁）。

```html
<div ng-app="">
	请输入一个名字：<input type="text" ng-model="name1" />
	Hello <span ng-bind="name1"></span>
</div>
```

### ng-click 与 ng-hide

> [!note] 事件与显隐
> - `ng-click`：定义 AngularJS 单击事件，把 DOM `mousedown` 点击绑到方法；示例 `ng-click="click = !click"` 切换布尔。
> - `ng-hide="true"`：设置 HTML 元素不可见。

```html
<div ng-app="" ng-init="click=false">
	<button ng-click="click = !click">隐藏/显示</button>
	<div ng-hide="click">
		请输入一个名字：<input type="text" ng-model="name" />
		Hello <span ng-bind="name"></span>
	</div>
</div>
```

> [!info] 建议复习原示例
> `HelloWorld.html` 四个 `ng-app` 小例分别演示插值、`ng-model` 双向绑定、`ng-bind` 防闪、`ng-click`+`ng-hide` 显隐切换；核心结论是 **Angular 1.x 的"响应式"靠指令在编译期挂行为 + 运行时脏检查**，而非框架自动追踪。

> [!question] 自测（合上书能答出来才算过关）
> 1. AngularJS 五大特点是什么？它更接近 MVC 还是 MVVM？
> 2. 指令的本质是什么？为什么叫"指令属性"？
> 3. 编译器遇到一个 DOM 上多个指令会怎么处理？
> 4. ng-app 的作用？一个页面可以有几个 ng-app 生效？
> 5. ng-init 通常该用什么替代？为什么？
> 6. {{ }} 表达式能绑定哪些类型？可含运算符吗？
> 7. ng-model 实现的绑定方向？它省去了什么手工操作？
> 8. ng-bind 与 {{ }} 的关键差别？为何首屏推荐 ng-bind？
> 9. ng-click 把什么事件绑到方法？ng-hide="true" 的效果？
> 10. 模板在 Angular 里被当成什么来操作？

## 复习检查清单

- [ ] 说出 AngularJS 的五大特点，并说明它更接近 MVC 还是 MVVM、为什么。
- [ ] 指令（Directive）的本质是什么？为什么被称为"指令属性"、以什么前缀扩展 HTML？
- [ ] 编译器在同一个 DOM 元素上发现多个指令时，按什么流程处理（收集/排序/优先级）？
- [ ] `ng-app` 的作用是什么？它触发了哪三件事？一个页面能有几个 `ng-app` 生效？
- [ ] `ng-init` 用来做什么？生产中通常用什么替代它、为什么？
- [ ] `{{ }}` 插值表达式能绑定哪些数据类型？能否包含运算符和数组下标？举两个表达式例子。
- [ ] `ng-model` 实现的绑定方向是什么？它替开发者省去了什么手工操作？
- [ ] `ng-bind` 与 `{{ }}` 的关键差别是什么？为什么首屏推荐 `ng-bind`？
- [ ] `ng-click` 把哪个 DOM 事件绑到方法上？`ng-hide="true"` 的效果是什么？写出一个点击切换显隐的完整片段。
- [ ] 在 AngularJS 里"模板"被当成什么来操作？编译器遍历 DOM 时做了什么？
- [ ] 为什么说 AngularJS 指令集把 HTML 变成了 DSL？
- [ ] `HelloWorld.html` 的四个 `ng-app` 小例分别演示了什么？核心结论（Angular 1.x 的响应式靠什么实现）是什么？

## 相关笔记

- [[AngularJS]]
- **指令**
- **ng-app**
- **ng-init**
- **ng-model**
- **ng-bind**
- **ng-click**
- **ng-hide**
- **双向绑定**
- **MVVM**
- **模板**
- [[依赖注入]]
- [[JavaScript]]
