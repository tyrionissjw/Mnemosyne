---
title: "AngularJS 中的 jQuery 与 jqLite"
source: "jquery.html.txt"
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
source_chars: 3636
---

# AngularJS 中的 jQuery 与 jqLite

> [!abstract] 主线
> 本文讲清 [[AngularJS]] 与 **jQuery** 的关系：AngularJS 通过内置的精简版 jQuery——**jqLite**，向 jQuery「致敬」；jqLite 以 `angular.element` 暴露，兼容 jQuery API 的**子集**，但**不支持选择符**。开发者要么用浏览器原生 `querySelector` 先拿 DOM 再交给 jqLite，要么在 AngularJS 之前引入完整 jQuery 让 jqLite 自动「升级」成 jQuery。一句话记忆：**jqLite = 去选择符的 jQuery 子集，angular.element 是它的入口**。

---

## 正文

### 1. jQuery 的开发范式

> [!note] 核心范式
> **jQuery** 让开发**无刷新动态页面（[[Ajax]]）/单页应用 SPA** 变得简单。它本身**没引入新概念**，只是让你更低成本地操作 **DOM**，三步范式：
> 1. 用**选择符**选定一组 DOM 节点；
> 2. **操作**选中的节点：改文本、改属性、挂事件监听、变换 DOM；
> 3. **基本不用考虑跨浏览器兼容性**。

> [!warning] 易错点：jQuery 像 C 语言
> 语料直言 jQuery「有点像 C 语言，威力很大，但要弄出像样界面还得处理大量琐事」——它解决的是 DOM 操作，不是应用架构。

### 2. AngularJS 引入的三大概念

为让前端开发更系统化，[[AngularJS]] 引入三个主要概念（对比 jQuery 只做 DOM）：

| 概念 | 作用 |
|---|---|
| 声明式界面开发 | 用静态 HTML 声明结构 |
| **双向数据绑定** | 视图与模型自动同步 |
| [[依赖注入]]解耦 | 用 DI 解耦组件 |

> [!tip] 定位
> AngularJS 最显著特点：**用静态的 HTML 文档就能生成具有动态行为的页面**。

### 3. jqLite：内置精简版 jQuery

> [!abstract] jqLite 总览
> AngularJS 内置精简版 jQuery——**jqLite**，通过 `angular.element` 接口提供，兼容 jQuery API 的一个子集。AngularJS 所有 API 里的 `element` 对象**都不是纯 DOM 对象，而是 jqLite 封装过的**。

### 4. 选择符的缺失与绕过

> [!warning] 易错点：jqLite 不支持选择符
> jqLite 最明显的精简是**不支持选择符**——你只能向 `angular.element` 传入一个**已有的 DOM 对象**。AngularJS 把选择功能「让位」给浏览器原生支持：
> ```javascript
> var tpl = document.querySelector('#clock');   // 先用原生 API 拿 DOM
> angular.element(tpl).text(...);               // 再交给 jqLite 操作
> ```

### 5. 引入完整 jQuery 时的兼容性

> [!note] 关键结论
> 若在 AngularJS **之前**引入完整 jQuery 库，AngularJS 会**自动把 jqLite 升级成 jQuery**，此时 `angular.element` 等同于 `$`，又能用熟悉的选择符了：
> ```html
> <script src=".../jquery/1.11.1/jquery.min.js"></script>
> ```
> 引入 jQuery 库后创建一个全局对象 `$`（类工厂，负责把指定 DOM 对象转成 jQuery 对象）。

### 6. jqLite 扩展的方法（适配框架）

> [!info] jqLite 专有的框架方法
> | 方法 | 作用 |
> |---|---|
> | `controller(name)` | 获得元素对应的**控制器对象** |
> | `injector()` | 获得元素对应的**注入器对象** |
> | `scope()` | 获得元素对应的**作用域对象** |
> | `isolateScope()` | 获得元素对应的**隔离作用域**对象（若有） |
> | `inheritedData()` | 同 `data()`，但当前元素没有指定数据时会**向上级节点继续查找** |

### 7. jqLite 扩展的事件：$destroy

> [!warning] 易错点：清理时机
> jqLite 额外提供 **`$destroy` 事件**：当 DOM 对象**从 DOM 树被删除**时，AngularJS 触发此事件，供**指令做善后清理工作**。不注意会在指令销毁时泄漏监听/定时器。

### 8. 实战样例：时钟（querySelector + jqLite.text）

> [!info] 样例要点
> 模板 `<div id="clock"></div>` 作为时钟容器；用 `$(document).ready()`（常简写 `$(...)`）监听 DOM 就绪，启动定时器，在定时器里用选择符 `div#clock` 取到节点并调 `.text()` 更新文本。注意：`$(document).ready()` 是 jQuery 写法；纯 jqLite 需改用 `document.querySelector('#clock')` + `angular.element(...)`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. jQuery 的三步开发范式是什么？
> 2. jQuery 相比「引入新概念」实际做了什么？
> 3. AngularJS 引入的与 jQuery 互补的三大概念是哪三个？
> 4. jqLite 通过哪个接口暴露？AngularJS API 里的 element 是纯 DOM 吗？
> 5. jqLite 最明显的精简是什么（不支持什么）？如何绕过？
> 6. 写一句「先 querySelector 再 angular.element」的代码。
> 7. 在 AngularJS 之前引入完整 jQuery 后，angular.element 与 $ 的关系？
> 8. jqLite 扩展的 5 个框架方法分别取什么对象？
> 9. `inheritedData()` 与 `data()` 的区别？
> 10. `$destroy` 事件何时触发、给谁用？
> 11. `$(document).ready()` 的作用与简写形式？

## 相关笔记

- **jQuery**
- **jqLite**
- [[AngularJS]]
- **DOM**
- [[Ajax]]
- **单页应用 SPA**
- **双向数据绑定**
- [[依赖注入]]
- **选择符**
- **作用域 scope**
- **指令 directive**
- **querySelector**
