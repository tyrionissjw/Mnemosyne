---
title: "AngularJS 过滤器（Filter）：uppercase / lowercase / filter"
source: "Filter.html.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - AngularJS
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 1063
---

# AngularJS 过滤器（Filter）：uppercase / lowercase / filter

> [!abstract] 主线
> 本文讲 **AngularJS 过滤器** 的基本用法：用**管道符 `|` + 过滤器名**对表达式输出做变换，常见能力包括**字符串大小写转换、货币格式转换、数组过滤取子集**。一句话记忆：**`表达式 | 过滤器` 是 AngularJS 的管道语法，字符串用 `uppercase`/`lowercase`，数组筛选用 `filter:模型名`**。

---

## 正文

### 1. 过滤器语法与能力

> [!note] 核心语法
> 过滤器用法固定为：**管道字符 `|` + 过滤器名**。可实现的常见变换：
> - **字符串大小写转换**：`uppercase` / `lowercase`
> - **货币格式转换**：`currency`（语料提及，未给样例）
> - **数组过滤**：`filter` 从数组中选出一个子集

### 2. 大小写转换：uppercase / lowercase

> [!info] 样例片段
> ```html
> <div ng-app="">
>   请输入: <input type="text" ng-model="name">
>   结果为： {{ name | uppercase}}
> </div>
> ```
> 要点：`[[ng-model]]` 把输入框绑定到 `name`；插值里 `{{ name | uppercase }}` 实时把输入转成**大写**。`lowercase` 用法相同，方向相反。

### 3. 数组过滤：filter 取子集

> [!abstract] filter 总览
> `[[filter]]` 过滤器**过滤数组并从中选出一个子集**，用法是 `filter:模型名称`——把输入框的模型作为筛选关键字。

> [!info] 样例片段
> ```html
> <div ng-app="" ng-init="friends = [
>    {name:'tom', age:16}, {name:'jerry', age:20}, {name:'garfield', age:22}]">
>   输入过滤:<input type="text" ng-model="name" >
>   <ul style="list-style-type:none">
>     <li>   姓名，年龄</li>
>     <li  ng-repeat="x in friends | filter:name">
>       {{ x.name + ' , ' + x.age }}
>     </li>
>   </ul>
> </div>
> ```
> 要点：`ng-repeat` 与 `filter:name` **链式组合**：`x in friends | filter:name` 表示「先按 `name` 输入过滤 `friends`，再遍历结果」。输入为空时不过滤（显示全部）。

> [!warning] 易错点：filter 与 ng-repeat 的顺序
> 管道是**从左到右**生效的：`friends | filter:name` 先得到子集，再交给 `ng-repeat` 渲染。写反（先 repeat 再 filter）不符合本语法，应始终把 `filter:` 作为 ng-repeat 表达式里的管道后缀。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. AngularJS 过滤器的统一语法是什么？
> 2. 字符串转大写、转小写分别用哪个过滤器？
> 3. 货币格式转换用哪个过滤器（语料提及）？
> 4. `filter` 过滤器对数组的作用是什么？
> 5. `filter:模型名称` 里「模型名称」指什么？
> 6. 写一句「输入框绑定 name + 插值大写输出」的代码。
> 7. `ng-repeat="x in friends | filter:name"` 的求值顺序是怎样的？
> 8. 输入过滤框为空时 filter 的结果是什么？

## 相关笔记

- [[AngularJS]]
- **过滤器 filter**
- **uppercase**
- **lowercase**
- **currency**
- **ng-model**
- **ng-repeat**
- **双向数据绑定**
- **管道符**
- **数据绑定**
- **插值表达式**
- **数组过滤**
