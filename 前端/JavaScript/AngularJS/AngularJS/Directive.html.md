---
title: "AngularJS 内置指令：ng-hide / ng-show / ng-if / ng-repeat"
source: "Directive.html.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - AngularJS
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1744
---

# AngularJS 内置指令：ng-hide / ng-show / ng-if / ng-repeat

> [!abstract] 主线
> 本文聚焦 AngularJS 四个常用内置**指令**：`[[ng-hide]]` / `[[ng-show]]`（显隐切换）、`[[ng-if]]`（条件渲染）与 `[[ng-repeat]]`（列表遍历）。核心考点是 **`ng-show`/`ng-hide` 与 `ng-if` 的性能差异**：前者「隐藏但仍执行绑定」，后者「仅在为真时才创建并执行绑定」。一句话记忆：**显隐用 ng-show 是假的隐藏（绑定照跑），ng-if 才是真的移除（省绑定）**。

---

## 正文

### 1. ng-hide 与 ng-show

> [!note] 核心定义
> - `[[ng-hide]]`：控制元素**可见**（`ng-hide="false"`）与**不可见**（`ng-hide="true"`）。
> - `[[ng-show]]`：与 `ng-hide` **用法相同但行为相反**。

| 指令 | 表达式为 true 时 | 表达式为 false 时 |
|---|---|---|
| `ng-hide` | 隐藏 | 显示 |
| `ng-show` | 显示 | 隐藏 |

### 2. 性能红线：ng-show 的隐藏≠不绑定

> [!warning] 易错点：2000 绑定上限与 ng-show 陷阱
> Angular 建议**一个页面的数据绑定不超过 2000 个**。语料给出实测对比：
> 1. 直接绑定 2000 个 model，加载**非常卡**；
> 2. 把其中 100 个用 `ng-show` 设为不显示——**还是很卡**；
> 3. 把这 100 个换成 `ng-if`——**性能瞬间快得像两个应用**。
>
> **原因**：`ng-show` 虽然隐藏元素，但**仍会执行其中的所有绑定**；`ng-if` 只在表达式为 true（即显示）时才去执行其中的绑定。因此能使用 `ng-if` 的场景，**用它代替所有 `ng-show` / `ng-hide`**。

> [!tip] 选用建议
> 需要「频繁切换显隐、内容已绑定且希望保留状态」用 `ng-show`；需要「条件成立才渲染、省绑定开销」用 `ng-if`。

### 3. 实战样例：ng-click 切换显隐

> [!info] 样例片段
> ```html
> <div ng-app="" ng-init="click=false">
>   <button ng-click="click= !click">我变</button>
>   <p ng-hide="click">显示了。</p>
>   <p ng-hide="!click">隐藏了。</p>
> </div>
> ```
> 要点：`[[ng-init]]` 初始化 `click=false`；`[[ng-click]]` 取反切换；两行 `<p>` 用 `ng-hide` 互斥显隐。

### 4. ng-repeat：列表遍历渲染

> [!abstract] ng-repeat 总览
> `[[ng-repeat]]` **遍历一个数据集合中的每个元素，并加载 HTML 模板把数据渲染出来**。当需要向 HTML 容器节点添加更多「类似」的 DOM 元素时，使用 ng-repeat 是最佳选择。

#### 4.1 实战样例：friends 数组渲染

> [!info] 样例片段
> ```html
> <div ng-app="" ng-init="friends = [
>    {name:'Tom', age:25}, {name:'Jerry', age:28},
>    {name:'Tom', age:25}, {name:'Jerry', age:28}]">
>   <table>
>     <tr ng-repeat="x in friends">
>       <td> {{ 'Name：'+ x.name +' ，Age：'+ x.age}} </td>
>     </tr>
>   </table>
> </div>
> ```
> 每个 `friends` 元素绑定到局部变量 `x`，在 `{{ }}` 插值表达式里访问 `x.name` / `x.age`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. ng-hide 与 ng-show 的行为关系是什么？
> 2. Angular 单页数据绑定数量建议上限是多少？
> 3. 把 ng-show 换成 ng-if 后性能为何「瞬间变快」？
> 4. ng-show 隐藏元素时，内部绑定还执行吗？
> 5. 什么场景该用 ng-if 而非 ng-show？
> 6. ng-click="click= !click" 的作用？
> 7. ng-init 在本例里初始化了什么？
> 8. ng-repeat 的局部遍历变量如何命名、如何在插值里访问？
> 9. ng-repeat 适合解决哪类 DOM 渲染问题？
> 10. 列出本文涉及的 6 个内置指令名。

## 相关笔记

- [[AngularJS]]
- **指令 directive**
- **ng-hide**
- **ng-show**
- **ng-if**
- **ng-repeat**
- **ng-click**
- **ng-init**
- **ng-app**
- **数据绑定**
- **双向数据绑定**
- **插值表达式**
