---
title: "Ajax（XMLHttpRequest / jQuery / ExtJS / Prototype 详解）"
source: "第1章 Ajax概述.txt; 第2章 XMLHttpRequest对象详解.txt; 第3章 jQuery库详解.txt; 第5章 ExtJS核心技术详解.txt; 第6章 ExtJS界面组件详解.txt; 第7章 Prototype库详解.txt"
author: ""
tags:
  - JavaScript
  - 前端
  - Ajax
  - jQuery
  - ExtJS
  - Prototype
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 198669
---

# Ajax（XMLHttpRequest / jQuery / ExtJS / Prototype 详解）

> [!abstract] 全书主线
> 一条**技术栈由底向上**的线索：先讲清 [[Ajax]] 的本质（第 1 章）→ 再用**原生 XMLHttpRequest** 手写一个请求（第 2 章）→ 然后依次上三层**封装库**：**jQuery**（第 3 章）、**ExtJS**（第 5、6 章）、**Prototype**（第 7 章）。
> 一句话记住全书骨架：**「一个内核（XMLHttpRequest）+ 三种封装风格」**——jQuery 走「选择器 + 链式调用」，ExtJS 走「组件化 + 布局 + Store 数据模型」，Prototype 走「对原生 JS 对象的原型增强（``$()`` / `Ajax.Request`）」。
> 复习时真正要能默写的是第 2 章的 **`readyState` 五态 + `status` 状态码 + 请求/响应头 API**，其余库 API 只需记住「它与原生 API 的对应关系」。

> [!tip] 复习建议：先内核，后封装
> 1. 第 2 章是**地基**，`readyState`、`open()`、`send()`、`setRequestHeader()`、`getResponseHeader()` 五个点必须能闭眼写。
> 2. 第 3/5/6/7 章别逐个死记 API，改成**对照着记**：同一个「发 GET 请求」在三/四个库里分别怎么写。
> 3. ExtJS（第 5、6 章）信息量最大（约占全书 64%），重点放在**组件-布局-Store 三件套**，组件清单当作速查表。
> 4. 本书技术栈偏**2008-2012 年**（IE6/ActiveX、ExtJS 3.x、jQuery 1.x），复习时请把「当年的兼容写法」与「至今仍有效的原理」区分开。

---

## 目录概览

| 章节 | 主题 | 语料字符数 | 核心考点数 | 复习权重 |
|---|---|---|---|---|
| 第 1 章 | Ajax 概述 | 1,304 | 3 节（1.3 / 1.3.1 / 1.3.6） | ★★☆ 概念章 |
| 第 2 章 | **XMLHttpRequest** 对象详解 | 13,063 | 对象属性/方法/事件 + 请求与响应全流程 | ★★★★★ **最核心** |
| 第 3 章 | **jQuery** 库详解 | 43,790 | 选择器、DOM 操作、事件、动画、`$.ajax` | ★★★★☆ |
| 第 4 章 | —— | 0 | **未纳入源文件**（见文末「未纳入源文件」） | — |
| 第 5 章 | **ExtJS** 核心技术详解 | 38,425 | 核心工具、组件模型、布局、Store/数据代理 | ★★★★☆ |
| 第 6 章 | **ExtJS** 界面组件详解 | 89,519 | 表单/表格/树/菜单/工具栏/窗口等全部组件 | ★★★★☆ 速查 |
| 第 7 章 | **Prototype** 库详解 | 12,568 | `$()`、`$$()`、`Element`、`Ajax.Request`、`Enumerable` | ★★★☆☆ |

> [!note] 三库同类 API 速查对照（全书最该背下来的一张表）
> | 需求 | 原生 **XMLHttpRequest** | **jQuery** | **ExtJS** | **Prototype** |
> |---|---|---|---|---|
> | 按 id 取元素 | `document.getElementById('id')` | `$('#id')` | `Ext.get('id')` | `$('id')` |
> | 取元素集合 | `document.getElementsByTagName()` | `$('.cls')` | `Ext.select('.cls')` | `$$('.cls')` |
> | 发送 Ajax 请求 | `xhr.open()/send()` | `$.ajax({...})` / `$.get()` / `$.post()` | `Ext.Ajax.request({...})` | `new Ajax.Request(url, {...})` |
> | 请求回调 | `xhr.onreadystatechange` | `success` / `error` / `complete` | `success` / `failure` / `callback` | `onSuccess` / `onFailure` / `onComplete` |
> | 序列化表单 | 手工拼串 | `$('#form').serialize()` | `Ext.Ajax.request({form:'f'})` | `Form.serialize($('f'))` |
> | 周期执行 | `setInterval` | 无直接对应 | `Ext.util.TaskRunner` | `new PeriodicalExecuter()` |

---

## 第一部分 Ajax 核心原理

### 第 1 章 Ajax 概述

> [!abstract] 本章主线
> 回答三个问题：**[[Ajax]] 是什么**（全称与技术组合）→ **它怎么工作**（三层结构 + **XMLHttpRequest** 三步流程）→ **它和传统 Web 应用有什么本质区别**（「浏览器只是视图」 vs 「浏览器是应用」）。
> 全章最关键的一句话：**服务器的响应不再是整个页面内容，而只是必须更新的部分数据。**

> [!tip] 本章定位
> 概念章，篇幅最小（语料仅 1,304 字符）。真正的考点就两个：**异步的工作过程三步**，以及 **Ajax 三大特征**。适合当全书背诵总纲。

#### 1.1 本章语料完整性说明

> [!warning] 语料缺失（如实标注，不伪造）
> 本章语料**只保留下了 3 个小节编号**：`1.3 Ajax技术介绍`、`1.3.1 Aajx的工作方式`、`1.3.6 Ajax的特征`。
> - **1.1、1.2 两节在语料中完全没有出现**，无法还原，此处不臆造内容。
> - **1.3.2 ～ 1.3.5 四个小节缺失**（编号从 1.3.1 直接跳到 1.3.6），原文内容未知。

> [!warning] 原文笔误（显式标注，未替原文修正）
> 1. 章节标题原文写作 **`1.3.1 Aajx的工作方式`**（`Aajx` 字母顺序颠倒，应为 `Ajax`）——下面为**保留原编号**照录。
> 2. 原文「Ajax的**全程**是 Asynchronous JavaScript And Xml」——**「全程」应为「全称」**（full name）。
> 3. 原文「③JavaScript**脚不**通过 **DOM** 动态更新 HTML 页面」——**「脚不」应为「脚本」**。
> 4. 原文第 1 行「Ajax是一种开源的 RIA 技术」——严格说 **[[Ajax]] 不是某一个开源产品，而是若干既有技术的组合用法**（原文下一句自己也是这么说的），此处按原文照录但需注意表述。

#### 1.3 Ajax 技术介绍

**核心定义（必背）**

| 项 | 内容 |
|---|---|
| 全称 | **Asynchronous JavaScript And XML**（异步 JavaScript 和 XML） |
| 最大优势 | **异步交互**——浏览页面时可同时向服务器发请求，甚至**不必等前一次请求完全响应**即可再次发送 |
| 技术核心 | **异步请求** |
| 三个直接结果 | ① 浏览器**无须频繁重新加载新页面**；② 服务器响应**只是必须更新的部分数据**，不再是整个页面；③ **减轻服务器带宽** |
| 归类 | 一种开源的 **RIA（Rich Internet Application，富 Internet 应用）** 技术 |
| 本质 | **不是新技术**，而是**一些传统技术的组合** |

> [!note] 核心考点：到底「组合」了哪些传统技术？
> 从后文（1.3.1）可以反推出来，这组技术至少包括：
> 1. **JavaScript**（客户端脚本，驱动一切）
> 2. **XMLHttpRequest**（异步发送请求的载体，第 2 章主角）
> 3. **DOM**（用服务器返回的数据**动态更新 HTML 页面**）
> 4. **CSS**（为响应数据增加样式表现）
> 5. **XML / 文本**（早期的数据交换格式；后期被 [[JSON]] 取代）
> 记忆法：**「JS 发请求 → XHR 传数据 → DOM 改页面 → CSS 管外观」**。

##### 1.3.1 Ajax 技术的工作机制（原文编号 1.3 的第 1 点）

**结构变化：多出来的「Ajax 层」**

```
传统 Web：浏览器  ────────直接提交请求────────▶ 服务器（返回整页）
Ajax Web：浏览器  ──▶ [Ajax 层 / XMLHttpRequest] ──▶ 服务器（返回数据）
```

- Ajax **在浏览器和服务器之间添加了一个 Ajax 层**，该层**允许浏览器异步发送请求**，同时**允许动态加载服务器响应**。
- 关键改变：**用户的请求不再直接向服务器提交**，而是使用 `XMLHttpRequest` 异步发送，从而**避免丢失当前页面**。

> [!note] 为什么「直接提交」就一定丢页面？
> 传统表单提交是一次**整页导航**：浏览器丢弃当前文档的所有 DOM、所有 JS 变量、所有 UI 状态，再加载一个新 HTML。
> 走 Ajax 层后请求是「旁路」发出的，当前文档**从未被卸载**，所以页面上的一切状态都保留下来——这就是下面 1.3.6「浏览器中保存会话状态」得以成立的前提。

##### 1.3.1 Aajx 的工作方式（原文 1.3.1，标题笔误照录）

**要点 1：核心对象是 XMLHttpRequest**

| 要点 | 说明 |
|---|---|
| 首次引入 | **Internet Explorer 5**（以 `XMLHTTP` ActiveX 组件形式，原文 1.3.1 第 4 点） |
| 出身 | 最早是从**微软的 `XMLHTTP` ActiveX 组件**扩展而来 |
| 能力 | 提供**异步发送请求**的能力 |
| 好处 | 通过 JavaScript 向服务器发送异步请求，**避免阻塞用户动作** |
| 工作方式 | 浏览器通过**客户端脚本**与服务器交换数据，Web 页面**无需频繁重新加载**，页面内容由**客户端脚本动态更新** |

> [!warning] 易错点：「避免阻塞用户动作」指的是什么？
> 阻塞的不是服务器，而是**浏览器主线程**。同步请求期间浏览器会卡住（不能点击、不能滚动）；
> 异步请求把等待时间交给 `onreadystatechange` 回调，主线程立刻释放，用户可继续操作。

**要点 2：什么是「异步」**

> 异步指 **[[Ajax]] 与服务器通信的方式**：**请求发出后无需等待，即可发送第二次请求**。

**要点 3：整个 Ajax 的工作过程（三步，必背）**

```text
① JavaScript 脚本使用 XMLHttpRequest 对象发送服务器请求
   —— 发送请求时，既可以发送 GET，也可以发送 POST

② JavaScript 脚本使用 XMLHttpRequest 对象解析服务器响应数据

③ JavaScript 脚本通过 DOM 动态更新 HTML 页面
   —— 可以为服务器响应数据增加 CSS 等表现层处理
```

```mermaid
flowchart LR
    A["① JS 调用 XMLHttpRequest<br/>发送 GET / POST"] --> B["② 服务器返回数据<br/>（非整页）"]
    B --> C["JS 解析响应数据"]
    C --> D["③ 通过 DOM 动态更新页面<br/>+ CSS 美化"]
```

> [!question] 自测
> 能不能不看书写出「Ajax 工作过程三步」？注意第 ① 步里必须同时写出 **GET 和 POST 两种可选**，第 ③ 步里必须提到 **DOM + CSS**。

#### 1.3.6 Ajax 的特征

**三大特征（原文列出 3 条）**

| # | 特征 | 展开 |
|---|---|---|
| 1 | **异步发送请求** | 见 1.3 与 1.3.1 要点 2 |
| 2 | **服务器响应是数据，而不是页面内容** | 这是带宽与体验改善的根源 |
| 3 | **浏览器中的是应用，而不是简单视图** | 见下表「传统 Web vs Ajax」 |

##### 特征 3 详解：浏览器角色的转变

| 对比维度 | 传统 Web 应用 | Ajax 应用 |
|---|---|---|
| 浏览器角色 | **只是简单视图**：负责显示系统状态、收集信息交给服务器 | **是一个应用**：可包含业务逻辑 |
| 浏览器是否有逻辑 | **没有任何逻辑** | **不仅可以包含简单逻辑，甚至可以保存用户会话状态在客户端** |
| 为什么传统 Web 不敢在浏览器放逻辑 | 一旦用户提交请求，**页面被丢弃（刷新整个页面），所有逻辑都将丢失** | **无须刷新页面即可完成内容动态更新**，状态不会丢 |
| 状态保存在哪 | 服务器端（如 `session`） | **客户端 JS 变量**（只在需要持久化时才回传服务器） |
| 后台逻辑位置 | 全部在服务器 | **部分后台逻辑前移**到浏览器 |

> [!note] 核心考点：购物系统例子（原文给出的完整例证，建议整段记住）
> - **传统 Web 购物**：用户**每次购物都必须提交一次请求**，把购买的物品信息提交到服务器的 `session` 里。
> - **Ajax 购物**：**无须使用 `session`**，改用 **JS 变量**保存用户购买的物品；用户每次购买物品也**无须提交给服务器 `session`**，而是**直接修改 JS 变量**。
> - 于是 **Web 页面既保存了用户状态信息，也保存了部分业务逻辑**；
> - 一直持续到**用户提交购买、数据需要持久化**时，**JS 才将请求发送给服务器**。
> - 原文结论：**相当于将部分后台逻辑前移**。

> [!warning] 易错点 / 反直觉结论
> 「浏览器保存会话状态」**不等于**「不需要服务器状态」。客户端 JS 变量**易失**（刷新即丢、可被篡改），
> 所以它只适合保存**过程态**；一旦涉及**持久化、鉴权、金额**这类必须可信的数据，**仍必须回传服务器校验**。
> 原文自己给出的边界也正是「**直到用户提交购买，数据需要持久化时**，JS 才将请求发送给服务器」。

> [!info] 建议复习原书图表：第 1 章 - Ajax Web 应用模型图（传统 Web 与 Ajax Web 的对比图）
> 一句话概括：该图在浏览器与服务器之间画出**额外的 Ajax 引擎层**，说明请求由「整页提交」变成「经 Ajax 层异步收发数据」；
> 核心结论是**多出的这一层把「页面导航」降级为「数据交换」，从而让浏览器从视图升级为应用**。
> （本章语料为纯文本抽取，图号在语料中未保留，仅能确定图意。）

> [!question] 自测（第 1 章）
> 1. Ajax 的全称是哪四个单词？最大的优势是什么？
> 2. 传统 Web 应用为什么**不敢**在浏览器端放业务逻辑？
> 3. 「服务器响应是数据而不是页面内容」这句话带来的两个直接好处是什么？
> 4. 购物系统例子中，Ajax 版用**什么**替代了服务器的 `session`？什么时候才回传服务器？

### 第 2 章 XMLHttpRequest 对象详解

> [!abstract] 本章主线
> 全书**最核心**的一章，后续 jQuery / ExtJS / Prototype 三个库只是本章的封装。
> 主线是**一个对象的完整生命周期**：
> `创建（跨浏览器）` → `open() 建立连接` → `setRequestHeader() 设头` → `send() 发送（GET/POST/XML）` → `onreadystatechange 回调` → `判 readyState==4 && status==200/304` → `responseText / responseXML 取数据` → `DOM 更新页面` → `销毁/回收进池`。
> **一句话**：*异步请求是根本，不刷新页面动态加载只是表面现象。*

> [!tip] 本章定位（复习权重最高 ★★★★★）
> 必背三张表：**① 6 个方法**（2.2.1）、**② 6 个属性 / readyState 五态**（2.2.2）、**③ 10 个状态码**（2.2.2 第 3 点）。
> 必背一段代码：**跨浏览器创建 `XMLHttpRequest` 的通用函数**（2.6.1，全书出现 3 次，是标准写法）。
> 易错点集中在 **2.3.4 编码问题**与 **2.4.1 处理时机**。

#### 2.1 开篇：对象是核心（原文开篇第 1 点，无小节编号）

> [!note] 核心考点（原文开篇原话）
> **`XMLHttpRequest` 对象是整个 [[Ajax]] 技术的核心。[[Ajax]] 的核心是异步发送请求。
> 异步请求是根本，不刷新页面动态加载是表面现象。**

| 层次 | 是什么 | 是否可替代 |
|---|---|---|
| **根本** | 异步请求（`XMLHttpRequest` 提供的能力） | **不可替代**，没有它就只是普通表单提交 |
| **表象** | 页面不刷新、动态加载数据 | 只是异步带来的副作用 |

> [!warning] 易错点
> 很多人把 Ajax 等同于「局部刷新页面」。按原文：**局部刷新只是结果**，
> 真正的判据是「**请求是否异步**」——同步的 `XMLHttpRequest`（`open()` 第三参传 `false`）也能局部刷新，但那不是 Ajax 的用法。

#### 2.2 XMLHttpRequest 的方法和概述

##### 2.2.1 XMLHttpRequest 的方法

**6 个基本方法（必背，原样保留）**

| 方法 | 作用 | 备注 |
|---|---|---|
| `abort()` | **停止发送当前请求** | 常用于「用户取消 / 输入联想时打断上一次请求」 |
| `getAllResponseHeaders()` | 获取服务器返回的**全部响应报头** | 返回**字符串**不是数组（见下） |
| `getResponseHeader("headerLable")` | **根据响应头的名字**，获取对应的响应报头 | 参数名 `headerLable` 为原文写法（疑为 `headerLabel` 笔误，见下方标注） |
| `open("method", "URL"[, asyncFlag[, "userName"[, "password"]]])` | **建立与服务器 URL 的连接**，并设置请求的方法、以及**是否使用异步请求**；如果服务需要用户名、密码，则提供对应信息 | 共 5 个参数，后 3 个可选 |
| `send(content)` | **发送请求**，`content` 是请求参数 | 无参时必须传 `null`（见 2.3.2 第 4 点） |
| `setRequestHeader("lable", "value")` | **发送请求前**，先设置报头 | 必须在 `open()` 之后、`send()` 之前调用 |

> [!note] 调用顺序是硬约束（三步不可乱）
> ```javascript
> xhr.open(method, url, true);              // 1. 先建立连接
> xhr.setRequestHeader("Content-Type", …);  // 2. 再设请求头（必须在 open 之后）
> xhr.onreadystatechange = callback;        //    绑定回调（习惯在 send 之前）
> xhr.send(content);                        // 3. 最后发送
> ```
> `setRequestHeader()` 放在 `open()` **之前**会抛异常——因为此时还没有「请求」可设头。

**`getAllResponseHeaders()` 的返回形态（考点）**

> 返回的是**字符串**而不是数组：由所有响应头的 **「名:值」对**组成的字符串。

```text
Server: Apache-Coyote/1.1 Content-Type: text/html;charset=GBK Content-Length:38
```

> [!warning] 易错点：返回值是「一整条串」，需要自己切
> 各报头之间以**换行**分隔（CRLF），不是逗号；要取单个头请用 `getResponseHeader(name)`，
> 不要自己对这个大字符串做 `split(",")`——值本身可能含逗号。

**完整示例（原样保留，2.2.1 第 3 点）**

```javascript
var XMLHttpReq;
function createXMLHttpRequest() {
	if (window.XMLHttpRequest) {
		xmlrequest = new XMLHttpRequest();
	} else  {
		// 将IE内置的所有XMLHTTP ActiveX控制设置成数组
		var MSXML = ["MSXML2.XMLHTTP.5.0", "MSXML2.XMLHTTP.4.0",
		             "MSXML2.XMLHTTP.3.0", "MSXML2.XMLHTTP", "Microsoft.XMLHTTP"];
		for (var n=0 ; n<MSXML.length ; n++) {
			try {			
				xmlrequest = new ActiveXObject(MSXML[n]);
				break;
			} catch(e) {
			}
		}
	}
	// Mozilla某些版本没有readyState属性
	if (xmlrequest.readyState == null) {
		// 直接设置readyState为0
		xmlrequest.readyState = 0;
		// 对于没有readyState属性的浏览器，将load动作与下面的函数关联起来
		xmlrequest.addEventListener("load", function() {
			// 当从服务器加载完成后，将readyState状态设置为4
			xmlrequest.readyState = 4;
			if (typeof xmlrequest.onreadystatechange == "function") {
				xmlrequest.onreadystatechange();
			}
		}, false);
	}
}

function initXMLHttpRequest() {
	createXMLHttpRequest();
	// 当使用Servlet时，使用上下文名称+servlet url：/MyAjax/chooseBook
	var uri = "sencod.jsp";
	XMLHttpReq.open("POST",uri, true);
	XMLHttpReq.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
	// 设置回调函数
	XMLHttpReq.onreadystatechange = processResponse;
	XMLHttpReq.send(null);
}

function processResponse() {
	// 响应完成且正常
	if (XMLHttpReq.readyState == 4) {
		if (XMLHttpReq.status == 200) {
			var headers = XMLHttpReq.getAllResponseHeaders();
		}
	}
}
```

> [!warning] 原文代码问题（显式标注，不替原文修正）
> 1. **`var uri = "sencod.jsp";`** —— 即 `second` 的拼写笔误；同章 2.3.2 里写的是 `"second.jsp"`，**前后不一致**。
> 2. **`xmlrequest` 未用 `var` 声明**却赋给 `XMLHttpReq` 之外的全局变量；`createXMLHttpRequest()` 内部用的是 `xmlrequest`，而 `initXMLHttpRequest()` 用的是 `XMLHttpReq`——**两个变量名不一致**，照抄会报 `XMLHttpReq is not defined`。
> 3. `createXMLHttpRequest()` 内部**没有 `return xmlrequest;`**，也**没把结果赋给 `XMLHttpReq`**。
> 4. `POST` + `send(null)`：POST 请求体为空，实际等价于无参请求。

> [!tip] 调试忠告（原文原话，很实用）
> **「在调试 Ajax 前，需要先调试服务器响应完全正确。**
> **因为 JS 代码缺乏有效的错误提示机制，如果后台错误而一直纠结于 JavaScript 代码。」**
> → 实操顺序：**先用浏览器直接访问该 URL 确认后台返回正确 → 再调前端**。

##### 2.2.2 XMLHttpRequest 属性

**6 个常用属性（必背）**

| 属性 | 作用 | 考点 |
|---|---|---|
| `onreadystatechange` | **`XMLHttpRequest` 对象状态改变时的事件处理函数** | 赋值的是**函数引用**（不加括号） |
| `readyState` | 用于**获取 `XMLHttpRequest` 对象的处理状态** | 五态，见下 |
| `responseText` | 用于**获取服务器的响应文本** | 字符串 |
| `responseXML` | 获取服务器响应的 **XML 文档对象** | 需要服务端 `Content-Type` 为 XML |
| `status` | **服务器返回状态码**，**只有当服务器响应已经完成，才会有该代码** | 见状态码表 |
| `statusText` | 服务器返回的状态信息，**同样只有当服务器响应已经完成才会有** | 如 `"OK"` |

##### readyState 五态（必背中的必背）

| 值 | 含义（原文） | 通俗理解 |
|---|---|---|
| **0** | `XMLHttpRequest` **还没有初始化** | 刚 `new` 出来 / 未 `open()` |
| **1** | `XMLHttpRequest` **开始发送请求** | 已 `open()`，未 `send()` |
| **2** | `XMLHttpRequest` **请求发送完成** | 已 `send()`，请求已发出 |
| **3** | `XMLHttpRequest` **开始读取服务器响应** | 响应头已收到、正在收 body |
| **4** | `XMLHttpRequest` **读取服务器响应结束** | **响应完成，可以取数据** |

```mermaid
stateDiagram-v2
    [*] --> 0: new XMLHttpRequest()
    0 --> 1: open()
    1 --> 2: send()
    2 --> 3: 开始接收响应
    3 --> 4: 响应接收结束
    4 --> [*]: responseText / responseXML 可取
```

> [!note] 核心考点：`onreadystatechange` 与 `readyState` 的关系
> - `onreadystatechange` 用于指定 `XMLHttpRequest` 对象的**状态改变函数**；当对象状态改变时该函数触发。
> - 它是一个**函数**，因此**将一个函数引用赋给该属性**时，**每次**发生 `readystatechange` 事件都会触发监听函数。
> - **`readyState` 每改变一次，`onreadystatechange` 就触发一次** → 一次成功请求通常触发 **4 次**（1、2、3、4）。
>
> [!warning] 易错点 1：**必须在回调里判断 `readyState == 4`**
> 因为 `readyState` 从 0→4 会触发多次回调，**不判断就会在响应还没收完时就去读 `responseText`**，读到空串或残缺数据。
>
> [!warning] 易错点 2：大小写
> 原文明确指出：**这两个属性在 IE 中不区分大小写，但在其他浏览器区分。**
> 所以永远写标准大小写：`onreadystatechange`（小写 `s`）、`readyState`（驼峰）。写成 `onReadyStateChange` 在 Firefox 里**静默失效**——`readyState` 会一直停在 0。

##### status 与 statusText：为什么还要判状态码

> [!note] 核心考点（原文逻辑链，务必理解）
> **服务器响应完成后（`readyState == 4`），依然不能直接获取服务器响应。**
> 因为服务器响应有很多种情况（比如 **404**）——**即使 `readyState` 为 4，从服务器获取的响应依然可能是错误的**。
> 因此必须再检测 `status` / `statusText`，**只有当服务器响应正常时，JavaScript 才应该读取服务器响应信息**。

**状态码含义（原文列出的 10 个，原样保留）**

| 状态码 | 原文释义 | 复习补充 |
|---|---|---|
| **200** | 服务器响应正常 | `OK` |
| **304** | 该资源在上次请求后没有发生改变。**通常用于浏览器缓存机制，使用 GET 请求时可能发生** | `Not Modified`，**应视为成功**（见 2.4.1） |
| **400** | 无法找到请求的资源 | **⚠ 原文释义不准确**：400 标准是 **Bad Request（请求语法错误）**；「找不到资源」是 404。见下方标注 |
| **401** | 访问资源的权限不够 | `Unauthorized`，未认证 |
| **403** | 没有权限访问资源 | `Forbidden`，已认证但被拒 |
| **404** | 资源不存在 | `Not Found` |
| **405** | 需要访问的资源被禁止 | **⚠ 原文释义不准确**：405 标准是 **Method Not Allowed（请求方法不被允许）**。见下方标注 |
| **407** | 访问的资源需要代理身份验证 | `Proxy Authentication Required` |
| **414** | 请求的 URL 太长 | `Request-URI Too Long` |
| **500** | 服务器内部错误 | `Internal Server Error` |

> [!warning] 原文笔误（显式标注）
> - 原文写「**服务器*区*返回状态码**」，应为「服务器返回状态码」。
> - **400** 的原文释义「无法找到请求的资源」与 **404**「资源不存在」重复，且与 HTTP 标准（400 = Bad Request）不符。
> - **405** 的原文释义「需要访问的资源被禁止」实际描述的是 **403**；标准 405 = **Method Not Allowed**（例如用 GET 去请求只接受 POST 的接口）。
> 以上均**按原文照录**，复习时以 HTTP 标准为准。

#### 2.3 发送请求

> [!note] 前提（原文 2.3 开篇）
> **传统 Web 应用**采用**表单**或**请求某个资源 URL** 的方式发送请求；**[[Ajax]] 则采用异步方式在后台发送请求**。

##### 2.3.1 发送简单请求

| 项 | 说明 |
|---|---|
| 定义 | **不包含任何参数**的请求 |
| 典型应用 | **自动刷新**类应用，例如**证券交易所的实时信息发送** |
| 响应性质 | 通常用于**公告性质**的响应，**无须客户端的任何请求参数，服务器自动生成数据** |
| GET / POST 选择 | 因为无须请求参数，**采用 POST 和 GET 没太大区别** |

```javascript
function getPrice() {
	createXMLHttpRequest();
	var uri = "xxx.jsp";
	// 通常建议使用POST
	xmlrequest.open("GET", uri, true);
	xmlrequest.onreadystatechange = processResponse;
	xmlrequest.send(null);
}
function processResponse() {
	if (xmlrequest.readyState == 4) {
		if (xmlrequest.status == 200) {
			var prices  = xmlrequest.responseText.split("$");
		}
	}
}
```

> [!warning] 原文矛盾（显式标注）
> 代码里注释写「**通常建议使用 POST**」，但下一行 `xmlrequest.open("GET", uri, true);` **实际用的是 GET**。正文又说「采用 POST 和 GET 没太大区别」——**注释与代码矛盾**，此处按原文照录。
> （结合 2.3.2 第 3 点「Ajax 使用异步发送请求时，建议使用 POST」，可判断该注释应是全文通用建议的残留。）

##### 2.3.2 发送 GET 请求

**GET vs POST（本书给出的对照，必背）**

| 维度 | GET | POST |
|---|---|---|
| 用途（原文） | **通常 GET 请求用于从服务器上获取数据** | **POST 请求用于向服务器发送数据** |
| 参数位置 | 将请求参数转换为**一个查询字符串添加到 URL 后** | 将参数放到 **HTML header** 中传输，**用户看不到** |
| 数据量 | **较小，一般小于 2KB** | **较大** |
| 可见性 | 参数暴露在 URL 中 | 参数在请求体中，用户不可见 |
| Ajax 中的建议 | — | **Ajax 使用异步发送请求时，建议使用 POST** |

```javascript
var uri = "second.jsp?id="+id;
xmlrequest.open("GET", uri, true);
xmlrequest.send(null);
```

> [!warning] 易错点：`send()` 必须传参，不能空着
> 原文第 4 点明确：**虽然 GET 请求参数是附加到 URL 后，但使用 `send` 方法时，还应该为 `send` 方法传入参数。**
> - 若无须发送请求参数 → 使用 **`null`** 作为参数：`send(null)`。
> - **如果直接使用 `send()`（不传参），IE 中可运行，Firefox 中不能运行。**
>
> 这是当年最经典的跨浏览器坑之一。**永远写 `send(null)`**。

> [!warning] 原文笔误
> 原文第 4 点「虽然 GET 请求参数是**附件**到 URL 后」——「附件」应为「**附加**」。2.3.3 中同样出现「**附件**到请求的 URL 之后」。

##### 2.3.3 发送 POST 请求

```javascript
var uri = "second.jsp";
xmlrequest.onreadystatechange = processResponse;
xmlrequest.open("POST", uri, true);
// POST请求通常应设置Content-Type报头
xmlrequest.setRequestHeader("Content-Type", "applicaiton/x-www-form-urlencoded");
xmlrequest.send("id="+id);
```

| 要点 | 说明 |
|---|---|
| 必须设头 | **POST 请求通常应设置 `Content-Type` 报头** |
| 参数去哪 | 放在 `send()` 的参数里，形如 `"id="+id` |
| 变体 | **使用 POST 时，一样可以将请求参数附加到请求的 URL 之后**，此时最后一行改为 `xmlrequest.send(null);` |

> [!warning] 原文笔误（重要，别抄错）
> 示例代码里的 Content-Type 写作 **`"applicaiton/x-www-form-urlencoded"`** —— **`applicaiton` 拼写错误**，正确为 **`application`**。
> 这个头写错会导致服务端（尤其 Java Servlet）**解析不到 POST 参数**。2.2.1 与 2.3.5 的示例里是正确的 `application`。

##### 2.3.4 发送请求时的编码问题（本章最绕的一节）

**场景：请求参数里含中文**

| 请求方式 | 默认行为 | 服务端处理 |
|---|---|---|
| **异步 POST** | **默认采用 UTF-8 字符集编码请求参数** | 只需 `request.setCharacterEncoding("UTF-8")` 即可 |
| **GET** | 参数附加在 URL 后，**中文参数值不再以中文方式传递，而是转换成 URL 的格式** | 需要按 ISO-8859-1 回退再解码（见下） |

**服务端分支处理代码（原样保留）**

```java
if (request.getMethod().equalsIgnoreCase("POST")) {
	request.setCharacterEncoding("UTF-8");
	String value = request.getParameter("a");
} else if(request.getMethod().equalsIgnoreCase("GET")) { 
	String tmp = request.getParameter("value");
	String a = new String(tmp.getBytes("ISO-8859-1"), "UTF-8");
}
```

> [!warning] 易错点：上面这段解法**只对 Firefox 有效，换到 IE 又乱码**
> **原因（原文）**：与客户端浏览器有关——**不同的浏览器在发送 GET 请求参数时使用了不同的字符集**，
> 而服务器始终使用 `new String(tmp.getBytes("ISO-8859-1"), "UTF-8")` 解码，
> 因此 **UTF-8 这个字符集需要根据客户端浏览器进行改变**：此时改用 **GBK** 解码就不会乱码，
> 但**切换到 Firefox（它使用 UTF-8）又乱码**。→ **治标不治本，来回横跳。**

**根本解法：客户端固定 URL 编码**

```java
// 在 jsp 上，对请求参数使用 GBK 字符集进行编码
java.net.URLEncoder.encode(请求参数, "GBK");
// 服务端对应：
String a = new String(tmp.getBytes("ISO-8859-1"), "GBK");
```

**结论：为什么建议用 POST 少用 GET（原文 4 条理由，必背）**

| # | 理由 |
|---|---|
| ① | **服务器端和客户端处理 GET 请求参数繁琐**（要在 JSP 里写 Java 代码做 URLEncode） |
| ② | **当请求参数包含太多数据，GET 可能会丢失请求参数**（受 URL 长度限制，见 2.3.2 的 2KB / 状态码 414） |
| ③ | **当两次 GET 请求的参数相同时，IE 将直接使用缓存**，这对于刷新页面不利 |

> [!note] IE 缓存问题的标准解法（原文给出，面试常考）
> **无论是否需要发送请求参数，发送 Ajax 请求时总是额外增加一个参数，参数随机，可以使用当前时间**，
> 这样就保证每次请求有不同的请求参数。
>
> ```javascript
> // 增加一个额外的randum请求参数，防止IE缓存服务器响应
> if (url.indexOf("?") > 0) {
> 	url += "&randum="+Math.random();
> } else {
> 	url += "?randum="+Math.random();
> }
> ```
> 现代等价做法：`Cache-Control: no-cache` / `If-Modified-Since: 0`。注意 `randum` 为原文拼写（疑为 `random` 笔误，代码里实际用的是 `Math.random()`）。

##### 2.3.5 发送 XML 请求

| 项 | 说明 |
|---|---|
| 何时用 | **当请求参数特别多、请求参数结构复杂时**，可以考虑发送 XML 请求 |
| 实质 | **XML 请求的实质还是 POST 请求**——只是在发送请求时**将请求参数封装成 XML 字符串**的形式，**服务器解析该 XML 字符串** |
| 场景举例 | 一次选取多个国家 → 服务器返回多个国家对应的城市，请求参数采用 XML 发送 |

```javascript
function createXML() {
	// 开始创建XML,countrys是跟元素
	var xml = "<countrys>";
	...
	xml = xml + "<\/countrys>";
}

function getPrice() {
	createXMLHttpRequest();
	var uri = "xxx.jsp";
	// 通常建议使用POST
	xmlrequest.open("POST", uri, true);
	xmlrequest.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
	xmlrequest.onreadystatechange = processResponse;
	xmlrequest.send(createXML());
}
```

> [!note] 关键细节：闭合标签为什么要写 `<\/countrys>`
> 原文：**生成 XML 时，避免系统对斜线 `/` 进行特殊处理，使用转义符 `\`**。
> 更深层原因：在 HTML 内联 `<script>` 里出现 `</` 会被解析成**结束标签**，因此必须转义。同理 `createXML()` **没有返回 `xml`**，照抄会 `send(undefined)`——原文此处缺失 `return`。
>
> [!warning] 原文笔误
> 「`countrys` 是**跟元素**」——应为「**根元素**」（root element）。另 `countrys` 本身也是不规范的复数写法。

#### 2.4 处理服务器响应

> [!note] 前提（原文 2.4 开篇）
> **完整的异步请求包含三个步骤：① 发送请求、② 与服务器交互、③ 获取服务器响应。**

##### 2.4.1 处理的时机

| 要点 | 说明 |
|---|---|
| 依赖属性 | 获得服务器响应依赖两个属性：**`responseText`** 和 **`responseXML`** |
| 为什么不能早取 | **如果服务器响应还没结束，或没生成正确响应，则调用这两个属性不能获取正确响应** |

**标准判断式（原样保留，全书最重要的一行）**

```javascript
// 304表示直接读取缓存
if (objXMLHttp.readyState == 4 && (objXMLHttp.status == 200 || objXMLHttp.status == 304))
```

> [!warning] 易错点：别忘了 `304`
> 很多教材只写 `status == 200`。但 **GET 请求命中缓存时服务器返回 304**，
> 此时**响应同样可用**（数据来自本地缓存）。漏掉 304 → **刷新类应用会「有时正常有时无响应」**。
> 参见 2.2.2 状态码表：304 = 资源在上次请求后没有发生改变。

##### 2.4.2 使用文本响应

| 项 | 说明 |
|---|---|
| 属性 | **`responseText`** 用于生成文本响应 |
| 返回值 | 该属性返回**服务器响应的字符串** |
| 适用 | **适用于简单字符串情形** |

##### 2.4.3 使用 JSON 响应

> [!warning] 原文结构问题（显式标注）
> 本节标题是「**使用 JSON 响应**」，但**第 1-3 点讲的却是 XML 响应（`responseXML`）的缺点**，第 4 点才给出 JSON 示例。
> 合理推断：原文先介绍「复杂响应该用 XML」，再**论证 XML 的三大缺点**、引出 JSON 更优。下面**严格按原文 4 点顺序**展开，不做合并。

**① XML 响应的机制（原文第 1-2 点）**

- 如果服务器需要生成**特别复杂的响应**，则可以生成 **XML 响应**。生成 XML 响应**需要借助 `XMLHttpRequest` 的 `responseXML` 属性**，该属性生成一个 **XML 文档对象**。
- **几乎所有浏览器都提供了解析 XML 文档对象的方法**；JavaScript 可以访问到 XML 文档的节点值，**一旦访问到 XML 文档的节点值，就可以通过 **DOM** 动态加载到页面中显示出来**。

**② 使用 XML 作为响应的三大缺点（原文第 3 点，必背）**

| # | 缺点 |
|---|---|
| ① | **同样的数据，转换为 XML 格式比转换为 [[JSON]] 格式的数据量更大** |
| ② | **使用 XML 响应必须在服务器端生成符合 XML 格式的字符串，编程复杂** |
| ③ | **浏览器获取 XML 响应后，需要使用 DOM 解析 XML 响应，编程复杂** |

**③ JSON 响应完整示例（原样保留）**

```java
// 服务端（Java）
List<Book> books = new BookService().getBookByCatalog(id);
response.setContentType("text/html;charset=GBK");
PrintWriter out = response.getWriter();
out.println(new JSONArray(books));
```

```javascript
// 客户端
function processResponse() {
	if (xmlrequest.readyState == 4) {
		if (xmlrequest.status == 200) {
			/*
				获取服务器的JSON响应，并调用eval()函数将响应解析成Javascript数组
				eval()解析json字符串可能存在潜在安全问题，为了避免，可以使用更安全
				的js库(如Prototype)提供的函数解析json
			*/
			var books = eval(xmlrequest.responseText);
			for (var i=0, len = books.length ; i < len ;i++) {
				alert(books[i].id);
				alert(books[i].name);
				alert(books[i].auther);
			}
		} else {
			window.alert("异常");
		}
	}
}
```

> [!warning] 安全隐患（原文自己点出，务必记住）
> **`eval()` 解析 JSON 字符串可能存在潜在安全问题**——`eval` 会执行字符串里的**任意 JS 代码**，
> 若响应被劫持/污染就是 XSS + 远程代码执行。
> 原文给出的替代：**可以使用更安全的 JS 库（如 **Prototype**）提供的函数解析 JSON**。
> 现代正解：**`JSON.parse()`**（对应第 7 章 Prototype 的做法）。
>
> [!warning] 原文笔误
> 示例代码里 `alert(books[i].auther);` —— **`auther` 应为 `author`**。服务端 Java 侧字段若为 `author`，此处会 `undefined`。
>
> [!note] 性能细节（呼应 2.6.3 第 2 点）
> 循环写成 `for (var i=0, len = books.length ; i < len ; i++)` —— **先缓存数组长度再遍历**，是原文 2.6.3 明确推荐写法。

#### 2.5 XMLHttp 对象的运行周期

**完整生命周期四步（原文 4 点，必背）**

| 步骤 | 内容 |
|---|---|
| ① | **Ajax 应用总是从创建 `XMLHttpRequest` 对象开始**，它允许客户端发送 HTTP 请求；使用它发送请求 |
| ② | **`XMLHttpRequest` 也是一个普通的 JavaScript 对象，可以触发事件**——当它改变时触发 **`onreadystatechange`** 事件。为该事件**指定处理函数，该函数在事件触发时调用，即回调函数** |
| ③ | 当状态 **`readyState` 为 4 且 `status` 为 200** 时，表示**服务器响应已经完成**，此时事件处理函数可以处理服务器响应 |
| ④ | 进入事件处理函数后，调用 `XMLHttpRequest` 对象的 **`responseText` 或 `responseXML`** 获取服务器响应。**至此，`XMLHttpRequest` 对象运行周期结束** |

```mermaid
sequenceDiagram
    participant JS as JavaScript
    participant XHR as XMLHttpRequest
    participant S as 服务器
    JS->>XHR: ① 创建对象 / open / send
    XHR->>S: HTTP 请求
    S-->>XHR: 响应到达
    XHR->>XHR: ② readyState 变化 → 触发 onreadystatechange
    Note over JS,XHR: ③ readyState==4 && status==200/304
    JS->>XHR: ④ 读 responseText / responseXML
    JS->>JS: DOM 更新页面（周期结束）
```

> [!warning] 原文笔误
> 本节第 ③ 点原文写作「当 `XMLHttpRquest` 状态 **`readyStatus`** 为 4」——**属性名应为 `readyState`，没有 `readyStatus` 这个属性**；
> 且 `XMLHttpRquest` 通篇是 `XMLHttpRequest` 的**拼写笔误**（本章 2.5、2.6 多处出现）。此处照录但复习时以 `readyState` 为准。

> [!info] 建议复习原书图表：第 2 章 - XMLHttpRequest 对象运行周期图 / 生命周期图
> 一句话概括：该图把一次异步请求画成「创建对象 → 发送请求 → readyState 变化触发回调 → 判 4/200 → 取响应 → 更新页面」的闭环；
> 核心结论是 **`XMLHttpRequest` 的状态机（readyState 0→4）是整套 Ajax 编程模型的驱动轴，所有库封装都只是给它套壳**。
> （语料为纯文本抽取，图号未保留。）

#### 2.6 Ajax 必须解决的问题

> [!note] 问题总览（原文开篇）
> 由于 Ajax 本身存在**跨浏览器问题**，因此 `XMLHttpRequest` 对象在不同浏览器实现也不同。此外还有：
> **① Ajax 异步通信带来的安全问题**、**② 大量 JavaScript 脚本运行时的性能问题**。

| 三类问题 | 对应小节 |
|---|---|
| 跨浏览器问题 | 2.6.1 |
| 安全性问题 | 2.6.2 |
| 性能问题 | 2.6.3 |

##### 2.6.1 跨浏览器问题

**通用创建函数（原样保留，与 2.2.1 示例相同，全书标准写法）**

```javascript
function createXMLHttpRequest() {
	if (window.XMLHttpRequest) {
		xmlrequest = new XMLHttpRequest();
	} else  {
		// 将IE内置的所有XMLHTTP ActiveX控制设置成数组
		var MSXML = ["MSXML2.XMLHTTP.5.0", "MSXML2.XMLHTTP.4.0",
		             "MSXML2.XMLHTTP.3.0", "MSXML2.XMLHTTP", "Microsoft.XMLHTTP"];
		for (var n=0 ; n<MSXML.length ; n++) {
			try {			
				xmlrequest = new ActiveXObject(MSXML[n]);
				break;
			} catch(e) {
			}
		}
	}
	// Mozilla某些版本没有readyState属性
	if (xmlrequest.readyState == null) {
		// 直接设置readyState为0
		xmlrequest.readyState = 0;
		// 对于没有readyState属性的浏览器，将load动作与下面的函数关联起来
		xmlrequest.addEventListener("load", function() {
			// 当从服务器加载完成后，将readyState状态设置为4
			xmlrequest.readyState = 4;
			if (typeof xmlrequest.onreadystatechange == "function") {
				xmlrequest.onreadystatechange();
			}
		}, false);
	}
}
```

**逐段拆解（考点）**

| 代码段 | 解决的问题 |
|---|---|
| `if (window.XMLHttpRequest)` | **特性检测**（不是浏览器嗅探）：现代浏览器走 `new XMLHttpRequest()` |
| `MSXML` 数组 + `try/catch` 循环 | IE6 及更早用 **`new ActiveXObject(progID)`**；数组按版本**从新到旧**排列（`5.0 → 4.0 → 3.0 → MSXML2.XMLHTTP → Microsoft.XMLHTTP`），**逐个试，成功即 `break`** |
| `if (xmlrequest.readyState == null)` 补丁 | **Mozilla 某些版本没有 `readyState` 属性** → 手工补 0，并用 `addEventListener("load", …)` 在加载完成时**把 `readyState` 置 4 并手动调用 `onreadystatechange()`** |

> [!note] 核心考点：为什么用「特性检测」而不是「判断浏览器」
> 判断 `window.XMLHttpRequest` 是否存在，比判断 `navigator.userAgent` 更健壮——**新浏览器自动走原生分支**，无需维护 UA 字符串表。
>
> [!warning] 易错点
> 原文明确：**创建 `XMLHttpRequest` 后，避免使用浏览器特定才支持的属性和方法。**
> 否则跨浏览器兼容就白做了。
>
> [!warning] 原文代码缺陷（显式标注）
> 函数内 `xmlrequest` **未用 `var` 声明**（隐式全局），且**没有 `return`**——调用方只能靠全局变量拿到结果。第 3 个缺点在 2.2.1 已标注，此处同理。

##### 2.6.2 安全性问题

**① JavaScript 本身的安全性**

| 项 | 内容 |
|---|---|
| 浏览器限制 JS 不能做的事 | **不能访问客户端文件**、**不能查询客户端网络连接**、**不能执行操作系统命令或程序** |
| 其他受限功能 | 访问**浏览器历史记录**、**上载文件**、**提交**、**发送邮件**、**改变菜单栏**等 |
| 同源策略 **同源策略**（SOP） | **通常建议 JavaScript 只能读取和修改同源文档的属性**，这种策略为**同源策略（SOP）** |
| SOP 的覆盖范围 | **它也涵盖端口和协议**——如果一个脚本的源**端口是 80 且协议是 HTTP**，它就**不能操作源端口为 21 以及 FTP 协议的文档** |
| SOP 与 Cookie | **同源策略还应用于 Cookie** |
| 例外 | **同源策略对拥有 `UniversalBrowserRead` 权限的脚本不起作用**，该权限的脚本**可以读取和修改非同源文档** |
| 沙箱 | 任何 JavaScript **在所有浏览器中，都运行在一个沙箱中**；本质上，JavaScript 在浏览器的功能是**受限的** |

> [!note] 核心考点：SOP 三要素
> **协议（scheme）+ 域名（host）+ 端口（port）三者全相同**才算同源，任一不同即**跨域** **跨域**。
> 例：`http://a.com:80` 与 `https://a.com:443` **不同源**（协议不同）；`http://a.com` 与 `http://a.com:8080` **不同源**（端口不同）。
> → 这正是后续 **JSONP** / CORS / 代理方案要解决的问题（本书未展开，标注：语料未提供跨域解决方案）。

**② 数据在网络上传输的安全**

> **使用 HTTPS。**

**③ 客户端调用远程服务的安全（架构原则，重要）**

> [!note] 核心考点（原文原话，架构级建议）
> - **Ajax 的应用应局限在表现层，而不要扩散到其他层。**
> - **所有请求只能向应用的控制器请求，而不是直接访问业务逻辑组件。**
> - **控制器负责系统安全**，控制器检查调用者是否有权限访问资源，而**所有业务逻辑组件都隐藏在控制器后面**。
> - 原文结论：**这种策略能提供更好的安全性和解耦**。

```mermaid
flowchart LR
    B["浏览器<br/>Ajax（表现层）"] --> C["控制器 Controller<br/>（安全检查 / 权限校验）"]
    C --> S["业务逻辑组件<br/>（隐藏在控制器之后）"]
    B -.->|"❌ 禁止直连"| S
```

> [!warning] 易错点
> 把 Ajax 的 URL 直接指向 DAO / 业务方法 = **把权限校验点暴露到公网**。
> 因为 **URL 是客户端可任意构造的**，任何绕过控制器的入口都是漏洞。

##### 2.6.3 性能问题

**12 条 JavaScript 性能优化建议（原文逐条，必背清单）**

| # | 建议 | 原因（原文） |
|---|---|---|
| 1 | **优先用 `for(;;)`；`for(in)` 效率最差** | 三种循环 `for(;;)`、`while()`、`for(in)` 中 **`for(in)` 需要查询 Hash 键**，效率最差；其余两个持平 |
| 2 | **缓存数据长度后遍历数组** | 避免每次循环都读 `length` |
| 3 | **尽量用局部变量，少用全局变量** | 全局变量是 **`window` 对象的成员**，局部变量放在**函数的栈中**，后者访问更快 |
| 4 | **少使用 `eval`** | `eval` **需要消耗大量时间**（且有安全风险，见 2.4.3） |
| 5 | **尽量避免对象嵌套查询** | `obj1.obj2.obj3.obj4` **至少进行 3 次查询**：先查 obj1 是否含 obj2，再查 obj2 是否含 obj3……。**应尽量用局部变量把 `obj4` 保存下来** |
| 6 | **使用 `+=`、`-=`、`*=` 等运算符**，不要直接赋值 | — |
| 7 | **数组转字符串用 `""+1` 方式** | 性能排序见下 |
| 8 | **浮点转整数用 `Math.floor()` 或 `Math.round()`**，不要用 `parseInt("5.0")` | `parseInt` 用于将**字符串**转换为数字；**`Math` 是内部对象，所以快** |
| 9 | **尽量用 JSON 格式创建对象**，而不是 `var obj = new Object()` | 前者是**复制**，后者**需要调用构造器** |
| 10 | **数组也尽量用 JSON 语法** `[parma1, param2, param3...]`，而不是 `new Array(param1, param2, ...)` | **JSON 格式的语法是引擎直接解释的**，后者**调用构造器** |
| 11 | **字符串的循环操作（查找、替换）使用正则表达式** | **JavaScript 循环速度慢，而正则表达式是用 C 写成的 API，性能比较好** |
| 12 | **大对象考虑缓存（对象池）**，例如 `XMLHttpRequest` | **创建时间和空间开销比较大**；**使用池的技术管理该对象** |

**第 7 条的性能排序（原文给出，记住顺序）**

```text
(""+)  >  String()  >  .toString()  >  new String()
eg：""+1 > String(1) > 1.toString() > new String(1)
```

| 方式 | 为什么快/慢（原文） |
|---|---|
| `""+1` | 最快，引擎直接拼接 |
| `String(1)` | **`String()` 属于内部函数，所以快** |
| `1.toString()` | **要查询原型中的函数，所以稍微慢** |
| `new String(1)` | **创建新对象，速度最慢** |

**第 12 条：`XMLHttpRequest` 对象池（原样保留，本章最大一段代码）**

```javascript
// 定义一个对象，XMLHttp
var XMLHttp = {
	// 定义一个属性，该属性用于缓存XMLHttpRequest对象数组
	XMLHttpRequestPool: [],
	// 对象第一个方法，该方法用于返回一个XMLHttpRequest对象
	getInstance: function() {
		// 从XMLHttpRequestPool中抽取一个空闲的XMLHttpRequest
		for (var i=0 ; i<this.XMLHttpRequestPool.length ; i++) {
			// readyState为4或0都是空闲对象
			if (this.XMLHttpRequestPool[i].readyState == 4 || this.XMLHttpRequestPool[i].readyState == 0) {
				return this.XMLHttpRequestPool[i];
			}
		}
		// 如果没有空闲，将创建一个新的
		this.XMLHttpRequestPool[this.XMLHttpRequestPool.length] = this.createXMLHttpRequest();
		// 返回刚创建的
		return this.XMLHttpRequestPool[this.XMLHttpRequestPool.length - 1];
	},
	// 创建新的XMLHttpRequest对象
	createXMLHttpRequest: function() {
		if (window.XMLHttpRequest) {
			xmlrequest = new XMLHttpRequest();
		} else  {
			var MSXML = ["MSXML2.XMLHTTP.5.0", "MSXML2.XMLHTTP.4.0",
						 "MSXML2.XMLHTTP.3.0", "MSXML2.XMLHTTP", "Microsoft.XMLHTTP"];
			for (var n=0 ; n<MSXML.length ; n++) {
				try {			
					xmlrequest = new ActiveXObject(MSXML[n]);
					break;
				} catch(e) {
				}
			}
		}
		if (xmlrequest.readyState == null) {
			xmlrequest.readyState = 0;
			xmlrequest.addEventListener("load", function() {
				xmlrequest.readyState = 4;
				if (typeof xmlrequest.onreadystatechange == "function") {
					xmlrequest.onreadystatechange();
				}
			}, false);
		}
	},
	// 定义发送请求的方法
	sendRequest: function(method, url, data, callback) {
		var objXMLHttp = this.getInstance();
		// with建立默认对象，减少代码量
		with(objXMLHttp) {
			try {
				// 增加一个额外的randum请求参数，防止IE缓存服务器响应
				if (url.indexOf("?") > 0) {
					url += "&randum="+Math.random();
				} else {
					url += "?randum="+Math.random();
				}
				// 打开与服务器连接
				open(method, url ,true);
				// 对于使用POST
				if (method == "POST") {
					setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
					send(data);
				}
				// get
				if (method == "GET") {
					send(null);
				}
				// 设置状态改变回调函数
				onreadystatechange = function() {
					if (objXMLHttp.readyState == 4 && (objXMLHttp.status == 200 || objXMLHttp.status == 304)) {
						// 调用回调函数处理响应
						callback.call(null, objXMLHttp);
					}
				}
			} catch(e) {
				alert(e)
			}
		}
	}
}
// 调用方式
XMLHttp.sendRequest("POST", url, data, callback);
```

**对象池设计拆解**

| 组件 | 作用 |
|---|---|
| `XMLHttpRequestPool: []` | 缓存 `XMLHttpRequest` 对象的数组 |
| `getInstance()` | 遍历池，**找出 `readyState` 为 4 或 0 的空闲对象**返回；没有则新建并加入池 |
| **空闲判据** | **`readyState == 4`（已完成）或 `readyState == 0`（未初始化）都是空闲对象** |
| `sendRequest(method, url, data, callback)` | 统一入口：取对象 → **加随机参数防 IE 缓存** → `open` → 按 method 分派 → 绑定回调 |
| `with(objXMLHttp)` | 原文注释：**「with 建立默认对象，减少代码量」** |
| `callback.call(null, objXMLHttp)` | 把 XHR 对象交给回调，由调用方决定怎么解析响应 |

> [!warning] 原文代码缺陷（显式标注，照抄会踩坑）
> 1. **`createXMLHttpRequest()` 内部没有 `return xmlrequest;`** → `getInstance()` 里 `this.XMLHttpRequestPool[len] = this.createXMLHttpRequest();` 存进去的是 **`undefined`**。池扩容后取出的对象是 `undefined`，会直接抛错。
> 2. `xmlrequest` **未用 `var` 声明**，是隐式全局变量，多线程/并发请求下会互相覆盖。
> 3. **`with(objXMLHttp) { ... }`** —— `with` 在 ES5 严格模式下**被禁用**，现代引擎也会因此丧失优化。原文用它只为省代码，现代写法应直接 `objXMLHttp.open(...)`。
> 4. `catch(e) { alert(e) }` **缺少分号**（原文本就如此）。
> 5. 随机参数名 `randum` 疑为 `random` 笔误。

> [!tip] 这段代码的真正价值
> 它是**全书第一个「Ajax 封装」雏形**——后面 jQuery 的 `$.ajax`、ExtJS 的 `Ext.Ajax.request`、Prototype 的 `Ajax.Request`，
> 本质都在做同一件事：**把「取对象 + 拼参数 + open + setHeader + send + 判 4/200 + 调回调」这 8 步收进一个函数**。
> 看懂这个池，后面三章的库 API 就不用死记了。

> [!question] 自测（第 2 章，全章最高优先级）
> 1. 默写 `XMLHttpRequest` 的 **6 个方法**与 **6 个属性**。
> 2. `readyState` 五个状态值分别代表什么？一次成功请求会触发几次 `onreadystatechange`？
> 3. 判断响应可用的**完整条件**是什么？为什么不能只判 `status == 200`？
> 4. `send()` 不传参数会怎样？（IE vs Firefox）
> 5. POST 请求必须设置哪个头？原文示例里那个头的**拼写错误**是什么？
> 6. GET 中文参数乱码的根因是什么？根本解法是什么？
> 7. XML 响应相比 JSON 有哪三个缺点？`eval()` 解析 JSON 有什么风险？替代方案？
> 8. 同源策略判定同源的**三个要素**是什么？Ajax 请求为什么必须只打控制器？
> 9. 数组转字符串的四种方式**性能从高到低**怎么排？为什么？
> 10. 对象池里判定 `XMLHttpRequest` 空闲的 `readyState` 值是哪两个？

### 第 3 章 jQuery 库详解

> [!abstract] 本章主线
> **jQuery 是一个纯粹的 JavaScript 代码库**，可在任何 Web 应用中使用，**可以跨浏览器运行**。
> 核心设计一句话：**使用 jQuery 后，你操作的不是 **DOM** 对象，而是 jQuery 对象**——
> 「jQuery 对象是 DOM 对象的包装」，**改动 jQuery 对象 → 被包装的 DOM 随之改变 → HTML 页面更新**。
> 全章脉络：`$()` 取对象（3.1-3.2） → **类数组 jQuery 对象**的操作与过滤/导航（3.3） → DOM 操作六大类方法（3.4） → 事件（3.5） → 回调列表（3.7） → **Ajax 四件套**（3.8） → **`Deferred` 异步**（3.9） → 插件扩展（3.10）。

> [!tip] 本章定位
> - jQuery 版本：**`jquery-1.8.0.js`**（语料示例统一引用该版本）。`attr`/`prop` 分家发生在 **1.6**，`Deferred` 从 **1.5** 起。
> - 复习主线抓两条：**① 选择器 → jQuery 对象 → 链式调用**（jQuery 的招牌）；**② `$.ajax(options)` 的全部选项**（与第 2 章原生 API 一一对应）。
> - 3.3 的「jQuery 对象 ↔ DOM 对象互转」是理解整个库的钥匙。

> [!warning] 语料缺失（如实标注）
> - **3.1.2 整节缺失**（编号从 3.1.1 直接跳到 3.1.3）。
> - **3.6 整节缺失**（编号从 3.5.3 直接跳到 3.7）。从上下文推断 3.6 大概率是「动画相关方法」（3.9.4 提到了 `fadeIn()`/`fadeOut()` 与动画队列），但**语料无内容，此处不臆造**。

#### 3.1 jQuery 入门

##### 3.1.1 理解 jQuery 的设计

**1. 使用 `$()` 函数**

```html
<body>
<div id="lee"></div>
<script type="text/javascript" src="jquery-1.8.0.js"></script>
<script type="text/javascript">
	var target = $("#lee")
	target.html("我要学习jQuery")
			.height(60)
			.width(150)
			.css("border", "2px solid black");			
</script>
</body>
```

| 要点 | 说明 |
|---|---|
| `$()` 返回什么 | **返回的是一个 jQuery 对象，而不是 DOM 对象** |
| `$()` 的真实身份 | **`$()` 函数其实是 `jQuery()` 函数的简化名**（别名） |
| 跨浏览器的原理 | 操作的不是 DOM 对象而是 jQuery 对象，**通过这种方式无须理会不同浏览器处理 DOM 对象存在的差异** |

**2. 动态更新 HTML 页面只需两步（必背）**

```
① 获取 jQuery 对象 —— jQuery 对象通常是对 DOM 对象的包装
② 调用 jQuery 对象的方法来改变自身
   → 当 jQuery 对象被改变，jQuery 包装的 DOM 对象也随之改变
   → HTML 页面内容随之更新
```

> [!note] 核心考点：**链式调用的实现原理**
> **「jQuery 很多改变自身属性的方法都返回该对象本身，因此可以链式调用。」**
> 即每个 setter 方法 `return this`。上面示例里 `.html().height().width().css()` 之所以能连写，就是因为四个方法都返回同一个 `target`。
>
> [!warning] 易错点：getter 会中断链式
> **取值型**调用（如 `.html()`、`.css("border")`）返回的是**值**而不是 jQuery 对象，链到它这里就断了。
> 只有**设值型**调用才继续返回 jQuery 对象。

##### 3.1.3 让 jQuery 与其他 JavaScript 库共存

**问题**：**Prototype 库中也有 `$()` 函数，它返回的是一个 DOM 对象**（见第 7 章），与 jQuery 的 `$()` 冲突。

```javascript
jQuery.noConflict();   // 放在 javascript 代码的第一行
```

| 用法 | 效果 |
|---|---|
| `jQuery.noConflict();` | **取消 jQuery 的 `$()` 函数别名**，但**依然可以使用 `jQuery()` 代替原来的 `$()`** |
| `var jq = jQuery.noConflict();` | **自己指定别名**，之后用 `jq("#lee")` |

```javascript
<script type="text/javascript">
// 指定别名
var jq = jQuery.noConflict();
var target = jq("#lee");
</script>
```

> [!note] 核心考点：三个库 `$()` 的语义差别（最易混）
> | 库 | `$()` 返回 | 参数 |
> |---|---|---|
> | **jQuery** | **jQuery 对象**（DOM 的包装） | CSS 选择器，如 `"#lee"` |
> | **Prototype** | **DOM 对象**（原生元素，且已被原型增强） | **id 字符串**，如 `"lee"` |
> | **ExtJS** | `Ext.get()` 取 **Ext.Element**；取组件用 `Ext.getCmp()` | id |
> → 一句话记：**jQuery 的 `$()` 带 `#`，Prototype 的 `$()` 不带 `#`。**

#### 3.2 获取 jQuery 对象

**两种获取方式（原文开篇）**

| # | 方式 |
|---|---|
| ① | **使用 `$()` 函数**，或用 jQuery 对象提供的、**利用父子关系返回 jQuery 对象** |
| ② | **jQuery 对象调用方法改变自身后再次返回该 jQuery 对象** |

> [!note] 选择器支持范围
> `$()` 函数获取 jQuery 对象时，**支持 CSS1 - CSS3 选择器访问 DOM 元素，也支持用 XPath 语法访问 DOM 元素**。

##### 3.2.1 jQuery 核心函数

**5 种重载（必背）**

| 重载 | 说明 |
|---|---|
| `jQuery(expression, [context])` | 获取 `expression` 对应的 DOM 对象包装成的 jQuery 对象。`expression` **既支持 CSS1-3 选择器，也支持 XPath 语法**。因为可能对应单个或多个 DOM，所以**可能返回单个、也可能返回多个 DOM 包装成的 jQuery 对象**。`context` 可选，**指定仅获取 context 的子元素** |
| `jQuery(elements)` | 将**一个或多个 DOM 元素**包装为 jQuery 对象 |
| `jQuery(html, [ownerDocument])` | **根据 html 字符串创建一个或多个 DOM 对象**并返回其 jQuery 对象；`ownerDocument` 可选，表示用哪个 document 来创建 |
| `jQuery(html, props)` | 根据 html 字符串创建 DOM，并用 `props`（形如 `{prop1:value, prop2:value}`）**在创建时附加属性** |
| `jQuery(object)` | **把普通对象包装成 jQuery 对象** |

```javascript
// 获取所有<div.../>标签对应的DOM对象
$("div").append("新增内容");
// 直接将一个DOM对象包装成jQuery对象
$(document.getElementById("lee"))
		.css("background-color", "#aaffaa")
		.css("border", "1px solid black");
// 使用HTML字符串创建一个DOM对象，并将其添加到body元素内
$("<input type='button' value='单击我'/>").appendTo(document.body);
// 使用HTML字符串创建一个DOM对象，并在创建时添加属性
$("<input/>", {
	type: 'button',
	value: '有惊喜',
	click: function() {alert('hi');}
}).appendTo(document.body);
```

> [!note] 核心考点：`$(html, props)` 是最优雅的建元素写法
> 第二个参数对象里 **`click: function(){...}` 直接就是事件绑定**——jQuery 会自动识别同名方法作为事件处理器。
> 这比 `document.createElement()` + `setAttribute()` + `addEventListener()` 省了三步。
>
> [!warning] 原文笔误
> 重载 ④ 描述里「该对象指定的属性将被**附件**到 HTML 字符串所创建的 DOM 对象上」——**「附件」应为「附加」**（同第 2 章 2.3.2 的笔误）。

##### 3.2.2 jQuery 与 jQuery.holdReady

| 用法 | 说明 |
|---|---|
| `jQuery(callback)` | **是 `$(document).ready()` 的缩写**。`callback` 指定一个函数，**在页面加载完成时自动激发**；该函数返回**页面 document 对象包装成的 jQuery 对象** |
| `jQuery.holdReady(true\|false)` | 指定**是否需要延迟 jQuery 的 `ready()` 事件绑定的事件处理函数** |

```javascript
$(function() {
	alert('页面加载完成');
});
```

**`holdReady` 的配对规则（易错）**

> [!warning] 易错点：必须成对调用
> **可以多次调用 `jQuery.holdReady(true)` 来延迟；如果绑定了多个（多次 hold），需要多次调用 `jQuery.holdReady(false)` 来解除延迟，否则 `ready()` 事件绑定的事件处理函数将不会被激发。**
> → 是一个**计数器**，不是布尔开关。

```javascript
$(function() {
	alert('页面加载完成');
});
// 延迟ready()事件处理函数
$.holdReady(true);
// 设置2秒后取消ready()事件函数
window.setTimeout("$.holdReady(false);", 2000);
```

**典型用途：等动态脚本加载完再执行**

```javascript
$.holdReady(true);
$.getScript("aa.js", function() {
		$.holdReady(false);
});
// 只有在aa.js加载完成后，才解除ready()事件
```

> [!note] 使用场景
> 「当需要页面装载完成，**并且某些脚本和代码动态加载完成后**才激发指定函数时，就可以借助 `jQuery.holdReady`。」
>
> [!warning] 原文笔误
> - 注释「延迟 ready() 事件处理**汉化**」应为「**函数**」。
> - 「保证页面**装在**完成后」应为「**装载**」（本章多处出现，下面不再逐条标注）。

##### 3.2.3 以 CSS 选择器访问 DOM 元素

**规则**：每个 CSS 选择器可以对应一个或多个元素；**`$(selector)` 将获取该选择器对应的一个或多个 HTML 元素包装成的 jQuery 对象**。

| 选择器 | 返回 |
|---|---|
| `#id` | 由指定 id 对应的 HTML 元素包装成的 jQuery 对象 |
| `tagName` | 由**所有** tagName 标签对应的 HTML 元素包装成的 jQuery 对象数组 |
| `tagName[attribute]` | 由所有 tagName 标签生成**且包含 attribute 属性**的元素包装成的 jQuery 对象数组 |
| `tagName[attribute=value]` | 由 tagName 生成且 `attribute` **等于** value 的元素 |
| `tagName[attribute!=value]` | `attribute` **不等于** value 的元素 |
| `tagName[attribute^=value]` | `attribute` 值**以 value 开头**的元素 |
| `tagName[attribute$=value]` | `attribute` 值**以 value 结尾**的元素 |
| `tagName[attribute*=value]` | `attribute` 值**包含 value** 的元素 |
| `tagName[attrFilter1][attrFilter2]...` | 由 tagName 生成**且具有 attrFilter1、attrFilter2 等任意一个属性特征**的元素 |
| `.className` | class 属性为 className 的所有元素 |
| `outerSelector innerSelector` | outerSelector 之内的**所有** innerSelector（**不管处于多少层之内**） |
| `parentSelector > childSelector` | **直接位于** parentSelector 之内**第一层**的 childSelector |
| `preSelector+nextSelector` | **紧跟在** preSelector **之后的第一个** nextSelector |
| `selector1, selector2...selectorN` | 匹配**任何一个**选择器的所有元素（并集） |
| `*` | **所有** HTML 元素 |
| `:header` | h1、h2、h3 之类的**标题元素** |

> [!note] 核心考点：后代 vs 子代 vs 相邻
> - `A B`（空格）= **后代**，任意层级；
> - `A > B`（大于号）= **直接子元素**，仅第一层；
> - `A + B`（加号）= **紧邻的下一个兄弟**，只取第一个。
>
> [!warning] 语料缺口（如实标注）
> 示例中使用了 **`$("#ajax~li")`**（`~` = **后继兄弟选择器**，取 #ajax 之后的所有同级 li），
> 但**上面的选择器清单里没有列出 `~`**，只列了 `+`。此处按原文照录，补充：`A ~ B` = A 之后**所有**同级的 B。

**原文示例（原样保留）**

```html
<body>
<ul>
	<li id="java">疯狂Java</li>
	<li id="javaee" class="test">java ee</li>
	<li id="ajax">疯狂Ajax</li>
	<li id="xml">疯狂Xml</li>
	<li id="ejb">ejb</li>
	<li><span id="android">疯狂android</span></li>
</ul>
<script type="text/javascript" src='jquery-1.8.0.js'></script>
<script type="text/javascript">
	// 获取id为java的元素
	$("#java").append("<b>是id为java的元素</b>");
	// 获取所有包含id属性的li元素，为它们增加背景色
	$("li[id]").css("backgroud-color", "#bbbbff");
	// 获取class属性为test的元素，为它们增加边框
	$(".test").css("border", "3px dotted black");
	// 同时获取id为xml、android的元素
	//$("#xml, #android").append("<b>是id为xml、adroid其中之一的元素</b>");
	// 获取ul之内，id为android的元素
	$("ul #android").append("<br /><b>位于ul之内、id为android的子元素</b>");
	// 获取ul之内，id为ajax的直接子元素
	$("ul>#ajax").append("<b>ul之内、id为ajax的子元素</b>").css("border", "2px solid black");
	// 获取id为ajax之后的所有li元素
	$("#ajax~li").css("backgroud-color", "#ff5555");	
</script>
</body>
```

> [!warning] 原文笔误（照抄会静默失效）
> 示例中两处 **`"backgroud-color"`** —— 正确拼写是 **`background-color`**。写错后 **jQuery 不会报错，只是样式不生效**，是极难排查的低级错误。

##### 3.2.4 选择器的附加限定词

> 前置说明：前面的选择器往往可以匹配一个以上的元素，而**下面的限定词则用于增加额外的限制**。

| 限定词 | 返回 |
|---|---|
| `:first` | 匹配指定选择器的**第一个**元素 |
| `:last` | 匹配指定选择器的**最后一个**元素 |
| `:not(selector)` | 匹配指定选择器但**去除** selector 匹配的元素 |
| `:even` | 匹配指定选择器中**索引为偶数**的元素（**元素索引从 0 开始**） |
| `:odd` | 匹配指定选择器中**索引为奇数**的元素 |
| `:eq(index)` | 索引**等于** index 的元素 |
| `:gt(index)` | 索引**大于** index 的元素 |
| `:lt(index)` | 索引**小于** index 的元素 |
| `:animated` | 匹配指定选择器，且**当前正在执行动画效果**的元素 |
| `:contains(text)` | 匹配指定选择器，且**包含 text 文本**的元素 |
| `:empty` | 匹配指定选择器，且**不包含任何内容**（含字符串也不行）的元素 |
| `:has(selector)` | 匹配指定选择器，且**包含 selector 对应元素**的元素 |
| `:parent` | 匹配指定选择器，且**包含子元素或者文本**的元素 |
| `:hidden` | 匹配指定选择器，且**当前不可见**的元素 |
| `:visible` | 匹配指定选择器，且**当前可见**的元素 |

> [!warning] 原文笔误 / 自相矛盾（重要，显式标注）
> 1. **`:even` / `:odd` 的释义在原文中被写反了**：原文写「`:even`：索引为**奇数**」「`:odd`：索引为**偶数**」。
>    但**同一节的示例代码注释却写着「`$("ul>li:even")` → 返回 ul 元素之内，**索引为偶数**的 li 子元素」**。
>    **正文与示例矛盾**。以 jQuery 官方语义为准：**`:even` = 偶数索引（0,2,4…），`:odd` = 奇数索引（1,3,5…）**，上表按官方语义给出。
> 2. 原文 `:animated` 释义为「当前**没有**执行动画效果」——同样与 jQuery 官方语义（`:animated` = **正在执行**动画的元素）**相反**，上表已按官方语义修正并标注。
> 3. 原文 `selector1, selecotr2...` 中 **`selecotr`** 为 `selector` 拼写笔误。

```javascript
// 访问ul元素下第一个li子元素
$("ul>li:first").append("<b>是ul元素之内的第一个li子元素</b>");
// 返回ul元素之内，没有id属性的li子元素
$("ul>li:not([id])").append("<b>是ul元素之内、没有id属性子元素</b>");
// 返回ul元素之内，索引为偶数的li子元素，并为它们添加背景色
$("ul>li:even").css("background-color", "red");
// 返回ul元素之内，索引大于4的li子元素(元素索引从0开始)
$("ul>li:gt(4)").append("test").css("border", "1px dashed black");
// 访问ul元素之内，且包含span元素的li子元素
$("ul>li:has('span')").append("test1");
// 访问li元素之内，且可见的span子元素
$("li>span:visible").append("test2").css("background-color", "#bbbbbb");
```

##### 3.2.5 表单相关的选择器

| 选择器 | 返回 / 备注 |
|---|---|
| `:input` | 所有 `input`、`textarea`、`select` 和 `button` 元素。**⚠ 已过时**——不是 CSS 规范，只是 jQuery 扩展选择器，**不能利用 DOM 的性能优势**，建议用 `.filter(":input")` 代替 |
| `:text` | 所有 `type="text"` 的 input。**⚠ 已过时**，建议用 `[type="text"]` 代替 |
| `:password` | 所有 `type="password"` 的 input。**⚠ 已过时**，建议用 `[type="password"]` 代替 |
| `radio / checkbox / submit / image / reset / file / hidden` | 同理，用于返回 `input type=xxx` 的元素 |
| `:button` | 所有按钮元素（**包括 `type="button"` 的 input**）。**⚠ 已过时**，建议用 `.filter(":button")` |
| `:enable` | 所有**可用**的（未指定 `disabled="disabled"`）表单控件 |
| `:disabled` | 所有**被禁用**的（指定 `disabled="disabled"`）表单控件 |
| `:checked` | 所有指定 `checked="checked"` 的表单控件 |
| `:focus` | 所有**当前获得焦点**的表单控件 |
| `:selected` | 所有指定了 `selected="selected"` 的表单控件 |

> [!note] 核心考点：为什么 `:input` / `:text` 会被标记「过时」
> 它们是 **jQuery 自定义扩展**，不是 CSS 规范选择器 → **浏览器原生 `querySelectorAll()` 不认识它们**，
> jQuery 只能退回**自己遍历全部元素**来实现，**无法享受原生选择器的性能**。
> 改用 `[type="text"]`（合法 CSS）就能走原生快路径。
>
> [!warning] 原文笔误
> 原文写「`:disabled`：返回所有**可用的**(指定 `disabled="disabled"`)的表单控件」——
> 「可用」应为「**不可用 / 被禁用**」，与 `:enable` 的描述自相矛盾。

#### 3.3 操作类数组的 jQuery 对象

> 前提：当 `$(...)` 返回的是一个**类似数组的 jQuery 对象**时，jQuery 提供如下方法操作它。

| 成员 | 说明 |
|---|---|
| `length` | 该属性返回 jQuery 里**包含的 DOM 元素的个数** |
| `context` | 返回获取该 jQuery 对象时传入的 **context 参数** |
| `jquery` | 返回 **jQuery 的版本** |
| `each(fn(index))` | **迭代器**，用 fn 处理 jQuery 里包含的每个元素。fn 里 **`this` 代表当前正在处理的 DOM 元素**；想取 jQuery 对象用 **`$(this)`**；`index` 是索引 |
| `get()` | 返回由 jQuery 里包含的**所有 DOM 元素组成的数组** |
| `get(index)` | 返回 jQuery 里包含的**第 index+1 个 DOM 元素** |
| `index(element\|selector)` | 返回 element（或匹配 selector 的元素）**在当前 jQuery 对象中的索引** |
| `toArray` | 将该 jQuery 对象中包含的**所有 DOM 对象转换为数组** |

```javascript
// 获取div之内所有的div元素，并迭代处理每个元素
$("div>div").each(function(i){
	this.innerHTML += "添加内容"+i;
});
// 返回div之内的所有div元素个数
alert($("div>div").length);
// 获取div之内的第二个div元素，
alert($("div>div").get(1).innerHTML);
// 获取id为java的div元素，
alert($("#java").get()[0].innerHTML);
// 所有div元素之内，id为ejb的div索引
alert($("div>div").index($("#ejb").get(0)));
```

**jQuery 对象 ↔ DOM 对象互转（全书最该记住的一张图）**

```
				--------------get()/get(index)--------->
jQuery对象														DOM对象
				<-------------$()/jQuery()-------------
```

> [!note] 核心考点
> - **jQuery → DOM**：`get()` / `get(index)`，或直接用下标 `$("div")[0]`。
> - **DOM → jQuery**：`$(domElement)`。
> - **`each()` 里的 `this` 是 DOM 元素**（所以示例里写的是 `this.innerHTML` 而不是 `$(this).html()`）；要用 jQuery 方法就必须 `$(this)`。

##### 3.3.1 过滤相关方法

> 这些方法将**过滤掉** jQuery 对象里包含的部分 DOM 对象。

| 方法 | 说明 |
|---|---|
| `eq(position)` | 返回由第 **position+1** 个元素包装成的 jQuery 对象 |
| `filter(expr)` | **删除所有不匹配 expr 的 DOM 对象**。expr 可以是 selector、含多元素的数组、或 jQuery 对象 |
| `filter(fn(index))` | 迭代器；fn 里 `this` = 当前 DOM，`$(this)` = jQuery 对象；**当前元素传入 fn 后返回 true 则保留，否则删除** |
| `first()` | 返回由**第一个**元素包装成的 jQuery 对象 |
| `is(expr)` | 检查元素集合，**任意一个符合就返回 true**；没有元素符合**或表达式无效**返回 false |
| `is(fn(index))` | 迭代器版；**任意元素传入 fn 后返回 true，则该方法返回 true** |
| `last()` | 返回由**最后一个**元素包装成的 jQuery 对象 |
| `map(callback(index))` | 将 jQuery 里的一系列 DOM 对象**转换成其他元素**；**每次 callback 的返回值将作为 jQuery 对象里包含的新元素**；index 从 0 开始 |
| `not(selector\|elements\|jQuery)` | 删除匹配 expr 的 DOM 对象，**与 `filter` 作用相反** |
| `not(fn(index))` | 与 `filter(fn(index))` 相反 |
| `slice(start, end)` | 返回索引从 **start 到 end** 的 DOM 元素组成的 jQuery 对象 |

```javascript
// 对div之内的div元素的第四个元素设置字体24
$("div>div").eq(3).css("font-size", "24pt");
// 对div之内的div元素进行过滤，必须满足id为ajax
$("div>div").filter("#ajax").css("backgroud-color", "#aaa");
// 对div之内的div元素过滤，要求div内的字符长度大于8
$("div>div").filter(function() {
	return this.innerHTML.length > 8;
}).css("border", "1px solid black");
// 对div之内的div元素进行过滤，必须满足id不为ajax
$("div>div").not("#ajax").css("font-weight", "bold");
// 对div之内的div元素进行过滤，取出索引从3到5的元素
$("div>div").slice(3,5).height(40);
// 将div之内的div元素映射成另一个数组，它的值是{0,1,2,3,4,5}
$("div>div").map(function(i) {
	return i;
});
```

> [!warning] 易错点：`filter` 与 `not` 是**互补**的
> `filter(expr)` = 保留匹配的；`not(expr)` = 剔除匹配的。二者**参数完全相同**，只是结果取反。
> 另：示例里 `"backgroud-color"` 又是拼写笔误（应为 `background-color`）。
>
> [!warning] 原文笔误
> `first()` / `last()` 的释义写「该方法**绘制**由 jQuery 对象中包含的第…个元素包装成的 jQuery 对象」——**「绘制」应为「返回」**。
> `filter(fn)` 释义里「如果当前元素**出入** fn 函数后返回 true」——**「出入」应为「传入」**。

##### 3.3.2 仿 DOM 导航查找的相关方法

```javascript
// 获取body>div之内的所有内容(包括节点和文本)，实际返回div下的6个子div
// contents():查找当前jQuery对象内的全部内容，包括DOM元素和文本
$("body>div").contents();
// 获取id为ajax节点的下一个兄弟节点
$("#ajax").next();
// 获取id为ajax节点后面的、id为android的节点之前的所有兄弟节点
$("#ajax").nextUntil("#android");
// 获取id为ajax节点的上一个兄弟节点
$("#ajax").prev();
// 获取id为ajax节点之前的、id为java的节点之后的所有兄弟节点
$("#ajax").prevUntil("#java");
// 获取id为ajax节点的、id为java的兄弟节点
// siblings([selector])：查找当前jQuery对象所有兄弟元素，找出匹配selector的兄弟元素
// 如果没有指定selector，返回所有兄弟元素。返回值都包装为jQuery对象
$("#ajax").siblings("#java");
// 取出div元素的父元素
$("div").parent();
```

| 方法 | 方向 | 说明 |
|---|---|---|
| `contents()` | 向下 | 查找当前 jQuery 对象内的**全部内容，包括 DOM 元素和文本** |
| `next()` / `nextUntil(sel)` | 向后（弟弟） | 下一个兄弟 / **到 sel 之前的所有兄弟** |
| `prev()` / `prevUntil(sel)` | 向前（哥哥） | 上一个兄弟 / **到 sel 之后的所有兄弟** |
| `siblings([selector])` | 两侧 | **所有兄弟元素**；指定 selector 则只取匹配的。**返回值都包装为 jQuery 对象** |
| `parent()` | 向上 | 父元素 |

#### 3.4 jQuery 支持的方法

> 前提：一旦取得 DOM 包装成的 jQuery 对象，就可调用 jQuery 方法操作 DOM。
> **jQuery 提供大量方法简化 DOM 操作并且统一各个浏览器的操作代码。**

##### 3.4.1 jQuery 命名空间的方法

> [!note] 概念
> jQuery 还提供了一个 **jQuery 命名空间**，开发者可以直接使用其下的属性和方法。
> **可以把 jQuery 命名空间下的方法当成 jQuery 的静态方法**，可直接用 `jQuery.方法名` 或 `$.方法名` 调用。

**① 浏览器 / 特性检测**

| 属性 | 说明 |
|---|---|
| `jQuery.browser` | 返回当前浏览器相关信息，返回值是一个 JavaScript 对象。**⚠ 过时** |
| `jQuery.browser.version` | 返回浏览器版本号。**⚠ 过时** |
| `jQuery.boxModel` | 如果用户浏览器当前使用的是 **CSS Box Model**，返回 true，否则 false。**⚠ 过时** |
| `jQuery.support` | 返回一个对象，**包含浏览器是否支持某个特性** |

> [!note] 核心考点：为什么 `browser` 系列被弃用、改用 `support`
> 原文：**「上面三个属性过时，建议使用 `jQuery.support.feature` 直接判断浏览器是否支持某个特性。
> 这样可以避免开发者获得浏览器后，再根据浏览器判断是否支持某个特性。」**
> → 即 **特性检测（feature detection）优于浏览器嗅探（browser sniffing）**：
> 嗅探要维护一张「哪个版本支持什么」的表，永远滞后；特性检测直接问浏览器「你支持吗」，永远准确。
> **这与第 2 章 2.6.1「用 `window.XMLHttpRequest` 特性检测而不是 UA 嗅探」是同一原则。**

**`jQuery.support` 常用属性（必背）**

| 属性 | 返回 true 的含义 |
|---|---|
| `ajax` | **浏览器支持创建 `XMLHttpRequest` 对象** |
| `checkOn` | 复选框在**没有指定 value** 时**默认处于勾选状态** |
| `leadingWhitespace` | 通过 `.innerHTML` 指定元素内容时，字符串中的**前导空格可以被保留** |
| `optDisabled` | 处于 disabled 状态的 `<select>` 中的 `<option>` **不会自动标记为 disabled** |
| `optSelected` | 被选中的 `<option>` **默认有 selected 属性** |
| `style` | 可以通过 DOM 元素的 `style` 属性**访问它的内联 CSS 样式** |
| `tbody` | `<table>` 元素**可以不包含 `<tbody>` 单独存在** |

**② 类型判断与工具方法**

| 方法 | 说明 |
|---|---|
| `jQuery.error(string)` | 抛出一个 Error 对象，传入 string 作为 Error 对象描述 |
| `jQuery.globalEval(code)` | 用于执行 code 代码，**类似 `eval()` 函数** |
| `jQuery.isArray(object)` | 判断 object 是否为数组 |
| `jQuery.isEmptyObject(object)` | 判断 object 是否为**空对象**（不包含任何属性） |
| `jQuery.isFunction(obj)` | 判断 obj 是否为函数 |
| `jQuery.isNumeric(value)` | 判断 value 是否为数值 |
| `jQuery.isPlainObject(obj)` | 判断 obj 是否为**普通对象**（用 `{}` 或 `new Object` 创建的） |
| `jQuery.isWindow(obj)` | 是否为窗口对象 |
| `jQuery.isXMLDoc(node)` | 判断 node 是否位于 XML 文档内，或 node 本身就是 XML 文档 |
| `jQuery.noop()` | 代表一个**空函数** |
| `jQuery.now()` | 返回当前时间的数值 |

**③ 字符串 / 数组 / 对象相关工具方法（原文：「不是用以操作对象，而是用于操作普通字符串」）**

| 方法 | 说明 |
|---|---|
| `jQuery.trim(str)` | **截断字符串前后的空白** |
| `jQuery.each(obj, callback)` | 遍历 **JavaScript 对象和数组**（**不是遍历 jQuery 对象**）。callback 形如 `function(idx, val)`；**想中途退出 each() 遍历，返回 false 即可** |
| `jQuery.extend(target, object1, [objectN])` | 将 object1、objectN 的属性**合并到 target**。同名则**覆盖**，不同名则**新增** |
| `jQuery.grep(array, callback, [invert])` | 对数组筛选。callback 形如 `function(idx, val)`；**返回 true 则保留**，否则删除；**invert 为 true 则逻辑相反** |
| `jQuery.inArray(value, array)` | 返回 value 在 array 中出现的位置；**不包含则返回 -1** |
| `jQuery.makeArray(obj)` | 将**类数组对象**（如 HTMLCollections）**转换为真正的数组对象** |
| `jQuery.map(array, callback)` | 将 array 转换为另一个数组；**每次 callback 返回的值将作为新数组的元素** |
| `jQuery.merge(first, second)` | 合并两个数组；**不会删除重复值** |
| `jQuery.type(obj)` | 返回 obj 代表的类型（见下） |
| `jQuery.parseJSON(string)` | 将符合 [[JSON]] 规范的字符串**解析成 JavaScript 对象或数组** |
| `jQuery.parseXML(string)` | 将符合 XML 规范的字符串解析成 XML 节点 |
| `jQuery.unique(array)` | 删除 array 数组中的**重复值** |

**`jQuery.type(obj)` 返回值对照（原文给出）**

| obj | 返回 |
|---|---|
| 不存在 / `undefined` | `"undefined"` |
| `null` | `"null"` |
| `true` / `false` | `"boolean"` |
| **数组** | `"array"` |
| 字符串 | `"string"` |
| 函数 | `"function"` |
| 正则表达式 | `"regexp"` |

> [!warning] 原文笔误
> 原文写「当 obj 为**数组**时返回 **`"number"`**」——**错误**，应为 **`"array"`**（`number` 才是数值）。
> 另外原文**漏写了数值类型 `"number"` 的条目**。上表已按 jQuery 官方语义给出并标注。
> `jQuery.isFunction(obje)` 的参数名 `obje` 也是 `obj` 的笔误。

```javascript
// 访问浏览器属性
for (var key in $.browser) {
	document.write("当前浏览器的"+key+"属性为: "+$.browser[key]+"<br/>");
}
// 测试jQuery.support
document.write("浏览器是否支持创建XMLHttpRequest: "+$.support.ajax+"<br/>");
// 去除字符串前后空白
document.writeln("$.trim('        add'));的结果是 "+$.trim("        add")+"<br/>");
// 遍历数组
$.each(["java", "ajax", "java ee"], function(index, val) {
	document.writeln("['java', 'ajax', 'java ee']的第"+index+"个元素为: "+val+"<br/>");
});
// 以指定函数过滤数组
var grepResult = $.grep(["java", "ajax", "java ee"], function(index, val) {
	// 将数组元素的字符个数大于5的保留
	return val.length > 5;
});
// 以旧数组创建新数组
var mapResult = $.map(["java", "ajax", "java ee"], function(index, val) {
	// 当数组和索引值连缀在一起作为新的数组元素
	return val + index;
});
// 创建div元素
var div = $("<div>aa<div>");
var str = "aa";
// 以两个相同字符串创建数组
var strArr = [str, str];
alert($.unique(strArr).length);
// 解析json字符串
var result = $.parseJSON('[{"name": "孙悟空", "age": 500}, '+'{"name":"白骨精", "age": 21}]');
for (var i=0, len = result.length ; i < len ;i++) {
	document.writeln("第"+i+"个角色"+result[i].name+" 年龄"+result[i].age+"<br/>");
}
```

> [!note] 核心考点：`$.parseJSON` vs 第 2 章的 `eval()`
> 第 2 章 2.4.3 用 `eval(xmlrequest.responseText)` 解析 JSON，原文自己警告了**安全隐患**。
> 本章的 **`$.parseJSON()`** 就是**安全替代**——它只解析 JSON 文本，**不执行任意 JS**。
> 同理 `$.support.ajax` 与第 2 章的 `window.XMLHttpRequest` 特性检测是同一个判断的两种写法。
>
> [!warning] 原文笔误
> 示例第一行 HTML 里 `<textarea id=""desc"" name="desc" >` —— **id 属性出现了两层双引号**，是明显的排版错误（应为 `id="desc"`）。该 HTML 片段位于 3.8.1 的表单示例中。

##### 3.4.2 数据存储的相关方法

> 概念：**jQuery 允许把 jQuery 对象当作一个临时的「数据存储中心」**，以 key-value 形式存/取/删数据。
> 存入的数据**既可以是基本类型值，也可以是数组、JavaScript 对象等**。

**实例方法（挂在 jQuery 对象上）**

| 方法 | 说明 |
|---|---|
| `data(name, value)` | 向 jQuery 对象里存储 `name:value` 数据对 |
| `data(object)` | 一次存入**多个** name:value 对（object 形如 `{name:value...}`） |
| `data(name)` | 获取 key 为 name 的数据 |
| `data()` | 获取**所有**数据，返回 `{name:value...}` 形式的对象 |
| `removeData([name])` | 删除 key 为 name 的数据 |
| `removeData([list])` | 删除 list 列出的多个 key。list 可以是**数组**，也可以是**空格隔开的多个 key** |

**静态方法（jQuery 命名空间下，把数据存到某个元素上）**

| 方法 | 说明 |
|---|---|
| `jQuery.data(element, key, value)` | 在 element 元素上存储 key:value |
| `jQuery.data(element, key)` | 获取 element 上指定 key 的 value |
| `jQuery.data(element)` | 获取 element 上**所有** key:value 对 |
| `jQuery.removeData(element, [,key])` | 删除 element 上指定 key 的数据项 |
| `jQuery.hasData(element)` | 判断 element 上**是否已存储数据** |

> [!tip] 为什么需要 `data()` 而不是直接给 DOM 加属性
> 直接 `dom.myValue = x` 会**造成内存泄漏**（老 IE 的 DOM/JS 循环引用），且**只能存字符串**（写在 HTML 属性上时）。
> jQuery 的 `data()` 把数据存在一个**独立的缓存对象**里，DOM 只持一个 key → **不泄漏、可存任意类型**。

##### 3.4.3 操作属性的相关方法

> 这是一组**操作 DOM 对象属性的通用方法**，可操作通用属性如 `title`、`alt`、`src` 等。

| 方法 | 说明 |
|---|---|
| `attr(name)` | 访问 jQuery 对象里**第一个**匹配元素的 name 属性值。**如果所有 DOM 都没有 name 属性，返回 `undefined`** |
| `attr(map)` | 为**所有** DOM 对象同时设置**多个**属性（map 形如 `{name1:value1, name2:value2...}`） |
| `attr(name, value)` | 为所有 DOM 对象设置**单个**属性值 |
| `attr(key, fn)` | 用 **fn 计算**各元素的属性值，fn 形如 `function(index){}` |
| `removeAttr(name)` | 删除所有 DOM 对象里的 name 属性 |
| `prop(propName)` | 访问第一个匹配元素的 propName 属性值 |
| `prop(properties)` | 为所有 DOM 同时设置多个属性值 |
| `prop(name, value)` | 为所有 DOM 设置单个属性值 |

> [!note] 核心考点：`attr()` vs `prop()`（jQuery 1.6 的分水岭，必考）
> **「jQuery 1.6 前，`attr()` 和 `prop()` 方法功能相同。jQuery 1.6 之后，`attr()` 系列方法专门用于操作元素的 *Attribute* 属性，而 `prop()` 系列方法则专门用于操作 *Property* 属性。」**
>
> | 维度 | Attribute（用 `attr()`） | Property（用 `prop()`） |
> |---|---|---|
> | 来源 | **HTML 标签上写死的**属性 | **DOM 对象上的 JS 属性**（运行时状态） |
> | 例子 | `<input value="初始">` 的 `value` | 用户**输入后**的当前 `value` |
> | 典型 | `checked="checked"`（初始） | `checked`（**当前是否勾上，true/false**） |
> | 取值 | 总是**字符串** | 可以是 boolean / 对象 / 数字 |
>
> [!warning] 易错点
> **判断复选框是否被勾选必须用 `prop("checked")`，不能用 `attr("checked")`**——
> `attr()` 拿到的是 HTML 里写死的初始值，**用户点了之后它不会变**。这是 jQuery 升级到 1.6+ 后最常见的 bug。

```javascript
// 获取body下的img元素，并为这些元素设置src属性
$("body>img").attr("src", "log.jpg").attr("alt", "Test");
// 获取div下的img元素，并且这些img元素设置src属性值
$("div>img").attr("src", function(index) {
	return index + 1 + ".gif";
});
```

##### 3.4.4 操作 CSS 属性的相关方法

**① 类（class）操作**

| 方法 | 说明 |
|---|---|
| `addClass(class)` | 将指定的 CSS 定义**添加**到所有 DOM 对象之上 |
| `hasClass(class)` | 判断是否**至少有一个** DOM 具有该 CSS 定义。**只要有一个就返回 true**，否则 false |
| `removeClass(class)` | 删除所有 DOM 对象上指定 CSS 定义 |
| `toggleClass(class)` | **有则删除，无则添加**（原文：如果所有 DOM 都具有该定义则删除，否则添加） |

**② 内联样式 `css()`**

| 方法 | 说明 |
|---|---|
| `css(name)` | 返回**第一个**匹配 DOM 的名为 name 的 CSS 属性值（即返回该 DOM 的 `style.name` 属性值）；**否则返回 `undefined`** |
| `css(name, value)` | 为所有 DOM **设置单个** CSS 属性（**内联 CSS**），如 `.css("border", "1px solid black")` |
| `css(properties)` | 为所有 DOM **同时设置多个** CSS 属性，`properties` 形如 `{key1:val1, key2:val2, ...}` |

**③ 位置与尺寸**

| 方法 | 说明 |
|---|---|
| `offset()` | 第一个匹配 DOM **相对于该文档**的位置，返回 `{left:n, top:m}` |
| `position()` | 第一个匹配 DOM **相对于其父元素**的位置，返回 `{left:n, top:m}` |
| `scrollTop()` / `scrollTop(val)` | 获取/设置 scroll top（**会考虑垂直滚动条里滑块的位置**） |
| `scrollLeft()` / `scrollLeft(val)` | 获取/设置 scroll left（**会考虑水平滚动条里滑块的位置**） |
| `height()` / `height(val)` | 获取/设置**当前高度**（px）；取值时返回**第一个**匹配元素 |
| `width()` / `width(val)` | 获取/设置**当前宽度**（px） |
| `innerHeight()` / `innerWidth()` | **内部**高度/宽度 = 高度 **减去边框**、**再减去 padding** |
| `outerHeight([options])` / `outerWidth([options])` | **外部**高度/宽度（**包括边框和默认的 padding**）；**对隐藏元素同样有效**；**options 为 true 时页边距（margin）也会算进去** |

> [!note] 核心考点：四类尺寸的含意（由内到外）
> `height`（内容）→ `innerHeight`（+padding）→ `outerHeight`（+border）→ `outerHeight(true)`（+margin）
> 注意原文对 `innerHeight` 的定义：**「内部高度就是该元素的高度减去边框高度，再减去 padding 的大小」**——即 `height - border - padding`（此处「高度」指 outer 高度）。
> 复习时记住**方向**：**inner 更小（去掉 padding 与 border），outer 更大（加上 border 与 padding）**。
>
> [!warning] 易错点：`offset()` vs `position()`
> `offset()` 相对**文档原点**；`position()` 相对**父元素**（且父元素需有定位）。做「拖拽」时用 `offset()`，做「相对父容器布局」时用 `position()`。

```javascript
// 为id为test1的元素设置class="text"
$("#test1").addClass("test");
// 为id为test2的元素设置内联的CSS样式
$("#test2").css({border:"1px solid blakc", color:"#888"});
// 获取id为test3的元素
var target = $("#test3")
				// 设置背景色
				.css("background-color", "#cccccc")
				.css("padding", 10)
				// 设置宽度
				.width(20)
				// 设置高度
				.height(80)
				// 设置位置
				.css("left", 40)
				.css("top", 64);
// 获取target的位置
var posi = target.position();
alert("x坐标: "+posi.left+"\ny坐标："+posi.top);
```

**④ `jQuery.cssHooks`（自定义 CSS 属性）**

```javascript
$.cssHooks["customCss"] = {
	get : function(elem, computed, extra) {
		// 实现获取自定义CSS属性值的代码
	},
	set : function(elem, value) {
		// 实现设置自定义CSS属性值的代码
	}
}
```

> [!note] 用途（原文）
> 该工具函数**允许开发者自定义设置 CSS 样式的代码，从而可以创建自定义的 CSS 属性名**。
> 例：**CSS 3 规范允许用户自定义渐变背景，但不同浏览器对渐变背景的支持并不相同** → 通过 `jQuery.cssHooks` **统一不同 CSS 的接口**。
> `get` 和 `set` 两个函数分别用于**获取**和**设置**自定义 CSS 属性值。
>
> [!warning] 原文笔误
> 示例里 `"1px solid blakc"` —— **`blakc` 应为 `black`**（同 3.2.3 的 `backgroud` 类拼写错误，样式会静默失效）。
> 另：`css(name)` 释义中用了中文分号「`css(name)；`」。

##### 3.4.5 操作元素内容的相关方法

| 方法 | 说明 |
|---|---|
| `html()` | 返回**第一个**匹配 DOM 的 HTML 内容（即返回其 **`innerHTML`** 属性值） |
| `html(val)` | 设置**所有** DOM 的 HTML 内容（即设置 `innerHTML`） |
| `text()` | 返回**所有** DOM 的**文本内容**（**会剔除该 DOM 元素里的所有 XML、HTML 标签**）。**对 XML 文档和 HTML 文档都有作用** |
| `text(val)` | 设置所有 DOM 的文本内容 |
| `val()` | 返回**第一个**匹配 DOM 的 **value 值**（表单控件的 value）。**可返回字符串和数组（例如多选框）** |
| `val(val)` | 为所有 DOM 设置单个 value 值 |
| `val(Array<String>)` | 为所有 DOM 设置多个 value 值，**主要用于操作复选框** |

> [!note] 核心考点：`html()` vs `text()`（安全相关）
> - `html(val)` 会把字符串**当作 HTML 解析**，插入 `<script>` 会被执行 → **XSS 风险**。
> - `text(val)` 会**转义**后作为纯文本插入 → 安全。
> - 取值时：`html()` 只取**第一个**；`text()` 取**所有**元素的文本拼接。
>
> [!warning] 原文笔误
> 原文释义里写的是 **`innertHTML`**（应为 **`innerHTML`**），且 `text(val)` 释义写「设置 **Query** 对象」——漏了 `j`，应为 **jQuery**。

##### 3.4.6 操作 DOM 节点的相关方法

**① 在指定节点「内」插入新节点**

| 方法 | 说明 |
|---|---|
| `append(content)` | 在所有 DOM 节点**内的尾部**插入 content（HTML 字符串 / DOM 元素 / jQuery 对象均可） |
| `append(function(index, html))` | 迭代处理每个节点，在**尾部**插入函数返回值。index = 索引，html = 该 DOM 节点的内容 |
| `appendTo(selector)` | 将**当前** jQuery 对象包含的 DOM 添加到 **selector 匹配的所有 DOM 内部的尾端** |
| `prepend(content)` | 在所有 DOM 节点**内的顶部**插入 |
| `prepend(function(index, html))` | 迭代版，插在**顶部** |
| `prependTo(selector)` | 插到 selector 匹配 DOM 的**顶端** |

> [!note] 核心考点：`append()` vs `appendTo()`（方向相反）
> 原文：**「`append()` 是在当前 jQuery 对象内部插入其他元素；而 `appendTo()` 方法是将当前 jQuery 对象插入到其他元素内部。`A.append(B)` 和 `B.appendTo(A)` 效果类似。」**
> 记忆法：**谁在前面谁是被插入的容器**——`A.append(B)` → B 进 A；`B.appendTo(A)` → B 进 A。结果一样，只是**链式调用的主体不同**（`appendTo` 后链继续操作的是 B）。

```javascript
// 直接将一段HTML字符串添加到id为test1的元素内部的尾端
$("#test1").append("<b>疯狂XML</b>");
// 创建一个<span.../>元素
var span = document.createElement("span");
span.innerHTML = "疯狂Java";
// 将一个DOM元素添加到id为test1的元素的内部的顶端
$("#test1").prepend(span);
// 将id为test1的元素添加到id为test2的元素内部的尾端	
$("#test1").appendTo("#test2");
```

**② 在指定节点「外」添加节点**

| 方法 | 说明 |
|---|---|
| `after(content)` | 在所有 DOM 节点**之后**添加 content |
| `after(function(index))` | 迭代版，在**后面**插入返回值 |
| `before(content)` | 在所有 DOM 节点**之前**添加 content |
| `before(function(index))` | 迭代版，在**前面**插入返回值 |
| `insertAfter(selector)` | 将当前 jQuery 对象包含的所有 DOM **插入到 selector 匹配的所有节点之后** |
| `insertBefore(selector)` | 插入到 selector 匹配的所有节点**之前** |

```javascript
// 直接将一段HTML字符串插入到id为test1的元素的前面
$("#test1").before("<b>Ajax</b>");
// 直接将一段HTML字符串插入到id为test1的元素的后面
$("#test1").after("<b>xml</b>");
// 将id为test2的元素插入hr元素之后
$("#test2").insertAfter("hr");
// 使用函数在不同节点前添加不同内容
$("body>div").before(function(i) {
	return "<div style='font-size:14px'>"+i+"</div>";
}) ;
```

**③ 包裹（wrap）**

| 方法 | 说明 |
|---|---|
| `wrap(wrappingElement)` | 包裹**每个** DOM 节点。`wrappingElement` 可以是有开始/结束标签的 HTML 字符串（如 `<div></div>`），也可是对应 DOM 元素 |
| `wrap(function(index))` | 用函数返回值**逐个**包裹 |
| `wrapAll(wrappingElement)` | 把所有 DOM 节点**当成一个整体**包裹 |
| `wrapInner(wrappingElement)` | **仅包裹节点内部成分**（不再包裹节点全部） |
| `wrapInner(function(index))` | 迭代版 |
| `unwrap()` | **`wrap()` 的逆向操作**，去除所有 DOM 节点的父元素 |

> [!note] 核心考点：`wrap()` vs `wrapAll()`
> 原文：**「`wrap()` 是把 jQuery 对象里的**每个** DOM 元素都进行包裹，有几个元素就包裹几次；而 `wrapAll()` 是将 jQuery 对象里的**所有** DOM 元素当成一个整体进行包裹，不管有几个元素都只包裹一次。」**

**④ 替换**

| 方法 | 说明 |
|---|---|
| `replaceWith(newContent)` | 将当前 jQuery 包含的所有 DOM **替换成** newContent（HTML 字符串 / DOM / jQuery 对象） |
| `replaceWith(function(index))` | 迭代版，用返回值替换 |
| `replaceAll(selector)` | 将当前 jQuery 包含的所有 DOM **替换成 selector 匹配的元素** |

**⑤ 删除**

| 方法 | 说明 |
|---|---|
| `empty()` | 删除所有 DOM 节点**里的内容**（**仅保留每个 DOM 节点对应的开始标签和结束标签**） |
| `remove([selector])` | 删除所有 DOM 节点；指定 selector 则**只删除匹配的** |
| `detach([selector])` | 功能与 `remove()` 相似。**区别：`detach()` 会保留被删除元素上关联的 jQuery 数据**，需要**在后面某个时刻重新插入**时很有用 |

> [!warning] 易错点：`remove()` vs `detach()` vs `empty()`
> - `empty()`：**清空内容，保留元素自己**。
> - `remove()`：**连元素带数据、事件一起删**。
> - `detach()`：**删掉元素但保留数据和事件** → 适合「剪切-粘贴」场景（把节点挪个位置）。

**⑥ 复制**

| 方法 | 说明 |
|---|---|
| `clone([withDataAndEvents])` | 复制所有 DOM 元素**并选中这些副本**。`withDataAndEvents` 为 **true** 时**会复制 DOM 元素上的事件处理函数** |

```javascript
// 将div元素内容全部清空
$("div").empty().append("重新添加");
// 删除所有id为test2的span元素
$("span").remove("#test2");
// 取得页面中的div元素，并复制该元素
$("div").clone().css("background-color", "#cdcdcd").appendTo("body");
```

> [!warning] 原文笔误
> - `after(document)` 应为 **`after(content)`**（参数名写错；释义里用的也是 content）。
> - `wrap()` 释义中把参数写成 `node`（「其中 **node** 既可以是…」），与签名 `wrappingElement` 不一致。
> - `clone()` 释义里有重复句「当需要把 DOM 文档。**当需要把 DOM 文档中元素的副本**添加到其他位置」，属原文冗余。

#### 3.5 jQuery 事件相关方法

> 「jQuery 对 JavaScript 事件模型进行了简化，提供了**一致的事件模型**。」

##### 3.5.1 绑定事件处理函数

| 方法 | 说明 |
|---|---|
| `ready(fn)` | 当 jQuery 对应的 DOM 对象**装载完成时执行 fn()**。**该函数中可以指定一个参数代替原有的 jQuery 函数，避免命名冲突** |
| `bind(type[,data], fn(eventObject))` | 为所有 DOM 元素的 type 事件绑定 fn。`data` 可选，形如 `{key1:val1}`；函数内通过 **`eventObject.data`** 访问 |
| `delegate(selector, eventType, [,eventData], handler(eventObject))` | 为**匹配 selector 的所有子元素**的 eventType 事件绑定处理函数（**事件委托**） |
| `on(events, [,selector] [,data], handler(eventObject))` | 为**匹配 selector 的所有子元素**的一个或多个事件绑定处理函数 |
| `off(events, [,selector] [,handler])` | **`on()` 的反向操作**；指定 handler 则只删除该函数 |
| `one(type, data, fn)` | 与 `bind()` 基本一致，**区别是只会执行一次**——**被激发后 jQuery 将解除该绑定** |
| `trigger(type, [data])` | **以编程方式触发**所有 DOM 上的 type 事件。可触发 `bind()` 绑定的**自定义事件**；**也会导致 DOM 元素执行同名的事件动作**（如触发 submit → 表单真的被提交）。`data` 是可选的**数组类型**参数 |
| `triggerHandler(type, [data])` | 与 `trigger` 基本相似，**只是不会导致 DOM 元素执行同名的事件动作** |
| `unbind([type], [fn])` | `bind()` 的反向操作。无参 → 删除**所有**事件处理函数；指定 type → 只删该类型；指定 fn → 只删该函数 |
| `undelegate(selector, eventType)` | `delegate()` 的反向操作 |
| `hover(over, out)` | 为每个 DOM 的 **`onmouseover`、`onmouseout`** 绑定 over、out 两个函数 |
| `toggle(fn1, fn2, [fn3, fn4, ...])` | 为每个 DOM 的 **click** 事件绑定**多个**处理函数，**依次触发** |

> [!note] 核心考点：`on()` = `bind()` + `delegate()` 的合体
> 原文：**「`on()` 相当于 bind 与 delegate 的综合版。**如果不指定 `on()` 方法中的 selector，就相当于 **bind**；指定了，就相当于 **delegate**。」
> → 有 selector = **事件委托**（绑定到父元素，靠冒泡匹配子元素，**动态新增的子元素自动生效**）；无 selector = 直接绑定。
>
> [!note] 核心考点：事件处理函数的三种「阻止」方式（必背）
> | 目的 | 做法 |
> |---|---|
> | **同时**阻止默认行为**和**事件冒泡 | 让 fn **`return false`** |
> | **只**取消默认行为 | 调用 **`event.preventDefault()`** |
> | **只**阻止冒泡 | 调用 **`event.stopPropagation()`** |
>
> [!warning] 易错点：`ready()` 的触发条件（原文明确）
> **「一定要保证在 `<body/>` 元素中没有指定 `onload` 属性，否则不会触发 `$(document).ready()` 里指定的函数。」**
> 另：**同一个页面可以无限次调用 `$(document).ready()`**，**多次注册的函数按代码中的先后顺序依次执行**。

```javascript
// 为id为test1的元素的click事件绑定事件处理函数
$("#test1").on("click", {book: "疯狂Ajax讲义"}, function(event) {
	alert("id为test1的按钮被单击!\n"+"事件为: "+event+ "\n事件上data的book属性为："+event.data.book);
});
// 为id为test2的元素的click事件绑定事件处理函数
$("#test2").on("click", function(event) {
	// 使用代码触发id为check的元素的单击事件，而且只执行默认行为		
	$("#check").trigger("click");		
});
// 使用toggle为id为test3的元素绑定3个事件处理函数
$("#test3").toggle(
	function(event) {
		alert("1");
	}, 
	function(event) {
		alert("2")
	});
```

> [!warning] 原文笔误
> 注释写「使用 toggle 为 id 为 test3 的元素绑定 **3 个**事件处理函数」，**代码里实际只传了 2 个函数**（`alert("1")`、`alert("2")`）。**注释与代码矛盾**，照录。

##### 3.5.2 特定事件相关方法

| 分类 | 方法 |
|---|---|
| **鼠标相关** | `click()`、`dblclick()`、`hover()`、`mousedown()`、`mouseenter()`、`mouseleave()`、`mousemove()`、`mouseout()`、`mouseover()`、`mouseup()`、`focusin()`、`focusout()` |
| **键盘相关** | `focusin()`、`focusout()`、`keydown()`、`keypress()`、`keyup()` |
| **表单相关** | `blur()`、`change()`、`select()`、`submit()` |
| **HTML 文档相关** | `load()`、`ready()`、`unload()` |
| **浏览器相关** | `resize()`、`scroll()` |

> [!note] 核心考点：**同一个方法，传不传函数决定语义**（必背）
> 原文：**「如果调用这些方法时指定了函数作为参数，则该函数将作为 jQuery 对象里 DOM 对象的**事件处理函数**；如果没有指定函数，就是通过代码**触发** jQuery 对象里 DOM 对象的事件。」**
> 语法统一为：`xxx([eventData], handler(eventObject))`。
> → `$("#b").click(fn)` = **绑定**；`$("#b").click()` = **触发**。
>
> [!warning] 原文笔误（照抄会 undefined is not a function）
> - 鼠标相关里写 **`dblick()`** —— 应为 **`dblclick()`**。
> - **`foucusout()`** —— 应为 **`focusout()`**（键盘相关里也出现一次）。
> - 示例里 `alert("移入")；` 用了**中文分号 `；`**。
> - 示例 HTML 片段末尾多了一个 `</body>`。

```javascript
/**
	对象执行了两次click方法。第一次调用传入一个函数，表明该函数绑定为
	#test1的click事件处理函数；第二次调用click方法时没有传入任何参数，
	表明使用代码触发click事件
**/
$("#test1").click({book: "疯狂Ajax讲义"}, function(event) {
	alert("id为test1的按钮被单击: "+event);
	alert(event.data.book);
}).click();
// 当鼠标移入该元素触发第一个函数，移出触发第二个
$("#test2").hover(function(event) {
	alert("移入");
}, function() {
	alert("移出");
}); 
```

> [!warning] 原文笔误
> 注释里「第一次调用**出入**一个函数」——应为「**传入**」。

##### 3.5.3 事件对象

**背景（为什么要 jQuery 的事件对象）**

| 浏览器 | 原生获取事件对象的方式 |
|---|---|
| **IE** | 程序可通过**隐式的、全局的 `event` 对象**获取事件 |
| **Firefox 等** | 通过**事件处理函数的第一个参数**获取事件 |

> [!note] 核心考点
> **jQuery 消除了这个差异：在 jQuery 中，事件对象总是作为参数传入事件处理函数。**

**jQuery 事件对象的属性（原文列出 9 个）**

| 属性 / 方法 | 说明 |
|---|---|
| `currentTarget` | 代表**冒泡阶段中事件对象当前所处的 DOM 元素** |
| `data` | 代表通过 `bind()`、`on()`、`delegate()` 等方法绑定事件函数时**传入的 data 参数** |
| `delegateTarget` | 返回**在 jQuery 中绑定事件处理函数的对象** |
| `isDefaultPrevented()` | 返回**是否调用了 `preventDefault()`**，即是否阻止了默认行为 |
| `pageX` / `pageY` | 返回鼠标**距离文档左边界 / 上边界**的位置 |
| `preventDefault()` | **阻止事件的默认行为** |
| `target` | 返回**触发该事件的初始事件源** |
| `type` | 返回**事件类型** |
| `timeStamp` | 返回 **1970-01-01 到浏览器创建该事件的时间差，以毫秒为单位** |

> [!note] 核心考点：`target` vs `currentTarget` vs `delegateTarget`
> - **`target`**：**最初**触发事件的那个元素（**事件源**，冒泡过程中不变）。
> - **`currentTarget`**：**当前**正在处理该事件的元素（冒泡到哪一层就是哪一层）。
> - **`delegateTarget`**：**绑定**了处理函数的那个元素（委托的容器）。
> → 事件委托里三者常常各不相同，这正是 `on(events, selector, handler)` 的价值所在。
>
> [!warning] 原文笔误
> - **`targt`** 应为 **`target`**。
> - **`isDefalutPrevented()`** 应为 **`isDefaultPrevented()`**（`Defalut` → `Default`）。

#### 3.7 jQuery 的回调支持

> [!warning] 编号说明
> 原文从 3.5.3 直接跳到 **3.7**，**3.6 整节在语料中缺失**（见本章开头标注）。

##### 3.7.1 回调支持的基本方法

| 方法 | 说明 |
|---|---|
| `jQuery.Callbacks(flags)` | 根据 flags **创建并返回 Callbacks 对象**；**Callbacks 对象代表一个回调函数列表** |

```javascript
function fn1(value) {
	alert(value);
	document.writeln("fn1的输出 "+value+"<br/>");
}
function fn2(value) {
	document.writeln("fn2的输出 "+value+"<br/>");
	return false;
}	
// 创建一个回调函数列表，可创建多个
var callbacks = $.Callbacks();
// 向回调函数列表中添加第一个回调函数
callbacks.add(fn1);
// 触发回调函数列表中的所有回调函数
callbacks.fire("疯狂Ajax");
// 再次添加一个回调函数
callbacks.add(fn2);
document.writeln("<hr/>");
// 触发回调函数列表中的所有回调函数(fn1，fn2)
callbacks.fire("疯狂Java");
// 从回调函数列表中删除fn1
callbacks.remove(fn1);
document.writeln("<hr/>");
// 触发回调函数列表中的所有回调函数(fn2)
callbacks.fire("fkjava.org");
```

**管理回调函数的方法（8 个）**

| 方法 | 说明 |
|---|---|
| `add(callbacks)` | 将**一个或多个**函数添加到 Callbacks 对象中 |
| `disable()` | **禁用** Callbacks 对象 |
| `empty()` | 从该 Callbacks 对象中**删除所有**回调函数 |
| `fire(argument)` | 使用指定参数 argument **激发**所有回调函数 |
| `fired()` | 判断该 Callbacks 中的回调函数**是否被调用至少一次** |
| `has(callback)` | 判断是否包含 callback 回调函数 |
| `lock()` | 将该 Callbacks 对象**锁定在当前状态** |
| `locked()` | 判断是否处于锁定状态 |
| `remove(callbacks)` | 删除**一个或多个**回调函数（可传单个函数或函数数组） |

> [!note] 核心考点：`Callbacks` 是 jQuery 内部的「观察者模式」基础设施
> 它是 `$.Deferred`、`$.ajax` 的底层——**把「一堆回调 + 触发时机 + 触发参数」抽象成一个可管理的列表**。
> 理解 `add/fire/remove` 三件套，后面 3.9 的 `done/fail/resolve` 就是它的语义化包装。

##### 3.7.2 创建 Callbacks 支持的选项

**flags 是一个以空格分割的字符串列表**，代表如何改变回调函数列表的行为。

| flag | 作用 |
|---|---|
| `once` | **保证整个 Callbacks 对象只能被 `fire()` 一次** |
| `memory` | **缓存前一次调用的参数**。当执行完 `fire()` 之后**添加的任何回调函数，jQuery 将会自动调用这些回调函数**，并**以上一次传入的参数作为参数** |
| `unique` | **保证一个回调函数最多只添加一次**，列表中不会出现重复回调 |
| `stopOnFalse` | 当**某个回调函数返回 false 时，立即中断调用** |

```javascript
/**** once选项 ***/
var callbacks = $.Callbacks("once");
callbacks.add(fn1);
callbacks.fire("java");
callbacks.add(fn2);
document.writeln("<hr/>");
// 再次触发，不会起任何作用
callbacks.fire("xml");

/**** memory选项 ***/
callbacks = $.Callbacks("memory");
callbacks.add(fn1);
// 触发，参数疯狂java被缓存
callbacks.fire("疯狂java");
// 再次向回调函数列表添加一个回调函数，将会以前一次调用的参数为参数自动触发调用该回调
callbacks.add(fn2);
document.writeln("<hr/>");
callbacks.fire("疯狂xml");
callbacks.remove([fn1, fn2]);
callbacks.add(fn1);

/**** stopOnFalse选项 ***/
function fn3(value) {
	document.writeln("fn3的输出 "+value+"<br/>");
	return false;
}
function fn4(value) {
	document.writeln("fn4的输出 "+value+"<br/>");
	return false;
}	
callbacks = $.Callbacks("stopOnFalse");
callbacks.add(fn1);
callbacks.fire("NBA");
callbacks.add(fn2);
document.writeln("<hr/>");
// 触发两个回调函数(fn1, fn2)，但只有fn1被触发，因为fn1返回false，它阻止了fn2被触发
callbacks.fire("CBA");
```

> [!note] 多个 flag 可叠加
> **「可以传入多个空格隔开的选项，多个选项的效果将会被『累加』。`$.Callbacks("unique memory")` 既会缓存前一次调用 `fire()` 方法的参数，也会保证 Callbacks 对象中不允许出现重复的回调函数。」**
>
> [!warning] 原文笔误 / 前后不一致（显式标注）
> - **flag 名称前后不一致**：选项清单里写作 **`stopOneFire`**，但示例代码与注释里写作 **`stopOnFalse`**。
>   jQuery 官方的正确名称是 **`stopOnFalse`**（与 `return false` 中断的语义一致）。上表采用官方名称。
> - 示例代码里 `fn3`、`fn4` 定义后**并未被 `add` 进 `stopOnFalse` 的列表**（加的是 fn1、fn2），**代码与注释不符**。
> - 示例注释「触发两个回调函数列表中所有回调(fn1, fn2)，但只有 fn1 被触发，因为 **fn1 返回 false**」——但 **`fn1` 并没有 `return false`**（`fn2` 才有）。**注释与代码矛盾**。
> - `once` 示例注释写「/**** once选项 ***/」（三个星号），其余为四个，属排版小瑕疵。

#### 3.8 Ajax 相关方法（与第 2 章原生 API 的对照，重点）

##### 3.8.1 三个工具方法

> 这三个方法**不仅可以处理表单，也可以处理一个或多个表单控件**。

| 方法 | 说明 |
|---|---|
| `jQuery.param(obj)` | 将 obj 参数（**对象或数组**）**转换成查询字符串** |
| `serialize()` | 将 jQuery 对象包含的**表单或表单控件**转换为**查询字符串** |
| `serializeArray()` | 将表单/控件转换为**一个数组**，每个元素形如 `{name:fieldName, value:fieldValue}`；fieldName 是控件的 **name 属性**，fieldValue 是 **value 属性** |

```javascript
$("#bn1").click(function() {
	// 将id为test的表单转换为查询字符串
	// 输出：user=1&desc=1&book=java
	$("#show").html($("#test").serialize());
});
$("#bn2").click(function() {
	// 将所有输入元素转换为数组
	var arr = $(":input").serializeArray();
	$("#show").empty();
	for (var index in arr) {
		// 输出表单控件名(name)和值(value)
		$("#show").append(arr[index].name+" "+arr[index].value)
	}
});
$("#bn3").click(function() {
	// {name: "java", price:109}转换后输出name=java&price=109 
	$("#show").html('{name: "java", price:109}'+'转换后: <br/>'+$.param({name: "java", price:109}));
});
```

> [!note] 三者的关系（一张图记住）
> ```
> 表单 ──serialize()──▶ "user=1&book=java"        （查询字符串，直接当 data 发）
>      ──serializeArray()──▶ [{name:'user',value:'1'}, ...]  （数组，便于遍历/加工）
> 普通对象 ──$.param()──▶ "name=java&price=109"   （序列化任意对象）
> ```
> 对应第 2 章：这三件事就是**手工拼 `send("id="+id)`** 的自动化版本。

##### 3.8.2 使用 load 方法

| 项 | 说明 |
|---|---|
| 签名 | `load(url[,data][,callback])` |
| 作用 | 向远程 url 发送异步请求，并**直接将服务器响应插入当前 jQuery 对象匹配的 DOM 元素之内** |
| `data` | 形如 `{key1:val1, key2:val2...}` 的 JavaScript 对象，代表请求参数 |
| 特点 | **可以无需指定回调函数**——响应会被**自动塞进**匹配的 DOM |

```javascript
$("#load").click(function() {
	$("#show").load("pro", $("#userForm").serializeArray());
});
```

**配套后台 Servlet（原文）**

```java
response.setContentType("text/html; charset=GBK");
PrintWriter out = response.getWriter();
// 获取请求参数
String user = request.getParameter("user");
String[] books = request.getParameterValues("books");
// 生成HTML响应
out.println(user+"你好,现在时间是: "+new java.util.Date());
```

> [!note] 核心考点：`load()` 的定位
> **「`load` 发送 Ajax 简单，如果需要发送 Ajax 请求的细节，可以考虑使用 `jQuery.ajax(options)` 方法。」**
> → `load()` = 「取回 HTML 片段直接塞进容器」的**最短路**，一行顶十行；但它**没有错误处理、不能控制超时、不能指定 dataType**。
>
> [!warning] 原文 bug（显式标注）
> 后台代码用 `getParameterValues("books")` 取多选值，但**前端表单里 `<select>` 的 name 是 `book`（单数）**，
> 两者**不一致** → `books` 会取到 `null`。应为 `getParameterValues("book")`。

##### 3.8.3 jQuery.ajax(options) 与 jQuery.ajaxSetup(options)（★ 本章最重要）

| 项 | 说明 |
|---|---|
| 能力 | **既可以发送 GET 请求，也可以发送 POST 请求，甚至可以发送同步请求**。**可以获取 Ajax 交互的全部控制权** |
| 地位 | **是 jQuery Ajax 支持的底层实现** |
| 返回值 | **返回其创建的 `XMLHttpRequest` 对象**（jQuery 1.5+ 实际返回 jqXHR，见 3.9） |
| 参数 | 只需一个 `options`，形如 `{key1:val1, key2:val2...}` |

**options 全部选项（原文逐项，必背表）**

| 选项 | 说明 |
|---|---|
| `async` | 是否异步，**默认 true** |
| `beforeSend` | **发送前触发**的函数，形如 `function(xhr){}`，**xhr 就是本次 Ajax 请求所使用的 `XMLHttpRequest` 对象**。可在发送前**添加自定义的请求头**。**如果该函数返回 false，即可取消本次 Ajax 请求** |
| `cache` | **false 则不会从浏览器缓存加载信息。默认 true**；**如果服务器响应是 `"script"`，则该选项默认是 false** |
| `complete` | Ajax 交互**完成后**的回调，**在 success 或 error 回调之后被执行**。形如 `function(xhr, textStatus)`，`textStatus` 是服务器响应状态的描述信息 |
| `contentType` | 指定编码类型。**默认 `"application/x-www-form-urlencoded"`** |
| `data` | 发送的请求参数，**既可以是 JavaScript 对象，也可以是查询字符串**。指定对象时**系统自动转换为查询字符串**（除非 `processData` 设为 false）。**当 val 是数组时系统自动转换为多个请求参数**，例如 `{foo:["bar1","bar2"]}` → `'&foo=bar1&foo=bar2'` |
| `dataFilter` | 对服务器响应**预处理**的回调，形如 `function(data, type){...}`，`data` 是服务器响应，`type` 是 `dataType` 指定的值 |
| `dataType` | 指定服务器响应的数据类型。**不指定时 jQuery 自动根据 MIME 信息返回 `responseXML` 或 `responseText`**。支持 6 种（见下表） |
| `error` | 服务器响应**出现错误**的回调，`function(xhr, textStatus, errorThrown){...}`；`textStatus` 是错误描述信息，`errorThrown` 是引起错误的错误对象 |
| `global` | 设置是否触发 **Ajax 的全局事件处理函数**，**默认 true** |
| `ifModified` | 设置是否**仅在服务器数据改变时**获取新数据。系统根据 HTTP 的 **`Last-Modified` 响应报头**判断，**默认 false** |
| `password` | 指定密码。URL 需要安全授权时使用 |
| `processData` | 是否**处理**请求参数（是否把 JavaScript 对象转成字符串）。**默认 true**；不希望转换则设 false |
| `scriptCharset` | **仅对 `dataType` 为 `"jsonp"` 或 `"script"` 有效**。指定系统用哪个字符集解释响应，**仅当服务器响应和本地页面使用不同字符集时需要** |
| `success` | Ajax 响应**成功后**的回调，形如 `function(xhr, textStatus){...}` |
| `timeout` | 设置 Ajax 请求**超时时长** |
| `type` | 发送请求的方式，**`"POST"` 或 `"GET"`，默认 GET** |
| `url` | 请求目标 URL |
| `username` | 指定用户名。URL 需要安全授权时使用 |
| `xhr` | 指定一个**用于创建 `XMLHttpRequest` 对象的函数**。只想通过自己的方式创建 XHR 时才需要 |

**`dataType` 的 6 种取值（必背）**

| 值 | 说明 |
|---|---|
| `xml` | 返回**可使用 jQuery 处理的 XML 文档** |
| `html` | 返回 **HTML 文本** |
| `script` | 返回 **JavaScript 脚本**，**此时将禁止从浏览器缓存里加载信息**；**jQuery 将自动执行服务器响应的 JavaScript 脚本** |
| `json` | 返回 JSON 格式字符串，**jQuery 自动转换为 JavaScript 对象** |
| `jsonp` | 指定使用 **JSONP** 加载 JSON 块。**应在请求 URL 之后额外添加 `"?callback=?"`**，其中 callback 将作为回调函数 |
| `text` | 普通文本 |

> [!note] 核心考点：`$.ajax` 选项 ↔ 第 2 章原生 API 的映射（对着记，不用死背）
> | `$.ajax` 选项 | 对应的原生写法（第 2 章） |
> |---|---|
> | `url` + `type` | `xhr.open("POST", uri, true)` |
> | `async: false` | `xhr.open(m, u, false)` —— **同步**，会卡住浏览器 |
> | `beforeSend(xhr)` | `xhr.setRequestHeader(...)` 的位置（2.2.1） |
> | `contentType` | `setRequestHeader("Content-Type", "application/x-www-form-urlencoded")`（2.3.3） |
> | `data` | `xhr.send("id="+id)` |
> | `success` / `error` / `complete` | `onreadystatechange` 里判 `readyState==4 && status==200/304`（2.4.1） |
> | `timeout` | **`xhr.abort()`**（第 2 章有 `abort()` 方法但没有超时机制，这是 jQuery 的增强） |
> | `username` / `password` | `open(method, URL, async, userName, password)` 的第 4、5 参数 |
> | `cache: false` | 第 2 章 2.3.4 的**加随机参数防 IE 缓存** |
> | `ifModified` | 第 2 章的 **304** 状态码（2.2.2 / 2.4.1） |
> | `dataType: "json"` | 第 2 章 2.4.3 手工 `eval(responseText)` 的安全替代 |
> | `xhr` | 第 2 章 2.6.1 的跨浏览器创建函数 |
>
> [!question] 自测
> 第 2 章的手写 Ajax 有「防缓存加随机参数」「判 304」「POST 要设 Content-Type」三个坑，在 `$.ajax` 里分别由哪个选项接管？
> 答：`cache: false`、`ifModified` + jQuery 内部处理 304、`contentType`（默认已是正确的 `application/x-www-form-urlencoded`）。

| 方法 | 说明 |
|---|---|
| `jQuery.ajaxSetup(options)` | 设置**全局 Ajax 选项**，options 与上面完全相同。使用 `getXxx`/`post` 简便方法时，**jQuery 将使用全局 Ajax 选项** |

> [!tip] 什么时候用哪个
> 原文：**「大部分请求下，不需要使用 `$.ajax` 这种方式发送请求。使用另外两个简便的方式 `getXxx` 和 `post`。」**
> → 需要精细控制（超时、beforeSend、dataFilter、同步、自定义 xhr）才用 `$.ajax`；日常用 `$.get` / `$.post` / `$.getJSON` / `load`。
>
> [!warning] 原文笔误
> - `complete` 释义里写 `funciton(xhr, textStatus)` —— **`funciton` 应为 `function`**。
> - `success` 释义写「形如 `function(xhr, textStatus){...}`」——jQuery 官方 `success` 的签名是 `function(data, textStatus, jqXHR)`，**第一个参数是响应数据而不是 xhr**。原文此处**与 3.8.4 中 `$.get` 的 `function(data, statusText, jqXHR)` 不一致**，照录但以 3.8.4 / 官方为准。

##### 3.8.4 使用 get / post 方法

**GET 系列**

| 方法 | 说明 |
|---|---|
| `jQuery.get(url, [data], [callback], [type])` | 向 url 发送**异步 GET 请求**。`data` 是 JavaScript 对象（请求参数）；`callback` 形如 **`function(data, statusText, jqXHR)`**——`data` 是服务器响应，`statusText` 是响应类型描述信息，**`jqXHR` 代表异步请求的 `XMLHttpRequest` 对象**；`type` 支持 **xml、json、script、text、html** |
| `jQuery.getJSON(url, [data], [callback])` | 前一个函数的 **JSON 版本**，**相当于 type 参数是 json** |
| `jQuery.getScript(url, [data], [callback])` | 前一个函数的 **script 版本**，**相当于 type 参数是 script** |
| `jQuery.post(...)` | **与 `get` 一样，只不过使用异步 POST 请求** |

```javascript
$("#load").click(function() {
	$.get("pro", $("#userForm").serializeArray(), function(data, statusText) {
		$("#show").empty();
		$("#show").append("服务器响应: "+data+" 状态:"+statusText);
	}, "html");
	// 服务器端直接生成javascript脚本，使用getScript()直接调用返回的脚本：alert
	$.getScript("script.jsp");
});
```

**配套后台 script.jsp（原文）**

```jsp
<%@ page language="java" contentType="text/html; charset=GBK"
    pageEncoding="GBK"%>
alert('你好jQuery');
```

> [!note] 核心考点：`getScript` 的妙用与风险
> 服务器返回的**不是数据而是可执行 JS**，`$.getScript` 会**自动执行它**（对应 `dataType: "script"`）。
> 用途：**按需加载脚本**（配合 3.2.2 的 `$.holdReady` 使用）。
> 风险：等于把远程代码 `eval` 进页面 → **必须保证脚本源可信**（呼应第 2 章 2.6.2 的安全性问题）。

#### 3.9 jQuery 的 Deferred 对象

**问题背景（原文）**

> 在 JavaScript 中，需要调用某个**耗时的函数**——该函数可能是**远程 Ajax 调用**，也可能是**本地的耗时操作**，总之**不能立即返回结果**。
> 此时需要采用**回调函数**来监听该耗时操作的执行结果，当耗时操作执行完成后，**自动激发相应的回调函数**。**使用 Deferred 对象完成。**

##### 3.9.1 jQuery 的异步调用

**旧写法的问题（jQuery 1.5 之前）**

```javascript
$.ajax({
	url:"pro",
	data:$("#userForm").serializeArray(),
	success:succFn,
	error:succFn
});
```

> [!note] 为什么不好
> 原文：**「上面的编程一致性不好，调用不同的耗时操作时可能需要不同的选项来指定回调函数。」**
> → 每个 API 都用自己那套选项名（`success`/`error`、`onSuccess`/`onFailure`、`callback`…），**无法复用、无法组合**。

**新写法（jQuery 1.5+）**

```javascript
$("#load").click(function() {
	$.ajax({url:'pro', data:$("#userForm").serializeArray()})
		.done(function(data, statusText) {
			$("#show").empty();
			$("#show").append("服务器响应状态为: "+statusText+"<br/>");
			$("#show").append(data);
		})
		.fail(function() {
			alert("服务器响应出错");
		});
});
```

> [!note] 核心考点
> **「jQuery 1.5 后，`$.ajax()` 返回的就是 Deferred 对象」** → 可以用 `.done()` / `.fail()` 链式注册回调。

**Deferred 的三种状态**

| 状态 | 含义 | 添加回调的方法 | 改变状态的方法 |
|---|---|---|---|
| **执行中、未完成** | pending | **`progress()`** | `notify(args)` |
| **任务完成** | resolved | **`done()`** | **`resolve(args)`** |
| **任务失败** | rejected | **`fail()`** | **`reject(args)`** |

**Deferred 对象支持的方法（原文 11 个）**

| 方法 | 说明 |
|---|---|
| `done(callbacks)` | 添加**成功**回调 |
| `fail(callbacks)` | 添加**失败**回调 |
| `always(callbacks[,callbacks])` | **相当于 `done()` 和 `fail()` 的合体**，无论失败还是成功总激发 |
| `notify(args)` | 调用通过 `progress()` 添加的回调，args 作为参数传入 |
| `notifyWith(context, [,args])` | 类似上方法，只是多传入参数（指定 this） |
| `progress(callback)` | 添加**进行中**回调 |
| `promise([target])` | 返回 Deferred 对应的 **Promise 对象**（相当于 Deferred 的副本，**不允许通过它修改 Deferred 状态**）。指定 target 则**在该对象上增加 Deferred 接口** |
| `reject(args)` | 状态转为 **rejected**，激发 `fail()` 添加的函数，args 作为参数传入 |
| `rejectWith(context [,args])` | 类似 `reject(args)`，激发时多传入参数 |
| `resolve(args)` / `resolveWith(context [,args])` | 状态转为 **resolved**，激发 `done()` 添加的函数 |
| `state()` | 返回异步操作所处状态，三个字符串：**`pending`（执行中未完成）、`resolved`（任务完成）、`rejected`（任务失败）** |
| `then(doneCallbacks, failCallbacks [,progressCallbacks])` | **相当于 `done`、`fail`、`progress` 的综合版本** |

> [!note] 核心考点：`Deferred` vs `Promise`
> **`Deferred` 既能注册回调，也能改状态（`resolve`/`reject`）；`Promise` 只能注册回调，不能改状态。**
> → 惯例：**函数内部持有 Deferred（负责改状态），对外只返回 `dfd.promise()`（调用方只能注册回调）**。
> 这样调用方**无法伪造成功/失败**，是封装异步 API 的标准做法。

```javascript
var calPrime = function(start, end) {
		var dfd = $.Deferred();
		try {
			var result = "";
			// 耗时操作
			search:
				for(var n=start; n<=end ; n++) {
					for (var i=2; i<=Math.sqrt(n) ;i++) {
						if (n%i == 0) {
							continue search;
						}
					}
					result += (n+",");
				}
			// 整个耗时任务执行完成时，将Deferred对象状态改为resolved
			dfd.resolve(result);
		} catch(e) {
			// 如果程序异常，将Deferred对象状态改rejected
			alert(e);
			dfd.reject("任务失败");
		}
		return dfd.promise();
	}
	calPrime(1, 1000000)
		.done(function(result) {
			$("body").append(result);
		})
		.fail(function(result) {
			alert(result);
		});
```

> [!note] 这段代码的两个看点
> 1. **`search:` 标签 + `continue search;`** —— 用**带标签的 continue** 从内层循环直接跳出到外层循环，是「跳过非素数」的简洁写法（呼应 2.6.3「用 `for(;;)`」的性能建议）。
> 2. **`return dfd.promise()`** —— 只对外暴露 Promise，外部无法 `resolve` 它。

##### 3.9.2 为多个耗时操作指定回调函数

```javascript
$.when($.ajax({url:"pro"}), calPrime(1,10000))
	.done(function() {})
	.fail(function() {})
```

> [!note] 核心考点（必背）
> **`jQuery.when(deferreds)`** 用于将**多个 Deferred 对象组成一个 Deferred 对象**，从而为多个耗时操作**同时**指定回调。
> - **两个都执行成功** → 激发 `done()` 添加的回调；
> - **只要任意一个执行失败** → 激发 `fail()` 添加的回调。
> → 这就是现代 `Promise.all()` 的 jQuery 版本。

##### 3.9.3 为普通对象增加 Deferred 接口

```javascript
// 已有对象
var obj = {
	hello: function(name) {
		document.write(name+", 您好<br/>");
	}
};
// 创建一个Deferred对象
var defer = $.Deferred();
// 为obj对象增加Deferred接口
defer.promise(obj); 
// 将obj当成Promise对象使用
obj.done(function(name) {
	obj.hello(name);
}).done(function(name) {
	document.write("执行完成: "+name+"<br/>");
});
// 将Deferred对象的状态设为resolved
// 这将激发obj对象上通过done()方法添加的回调函数
defer.resolve("孙悟空");
```

> [!note] 核心考点
> **「如果调用 Deferred 对象的 `promise()` 方法时传入参数，Deferred 对象将会为该对象增加 Deferred 接口，这样即可在该对象上调用 Deferred 对象的方法添加回调函数。」**
> → 一个**普通对象**（这里是 `obj`）被「Mixin」成了可注册回调的对象，而**状态仍由原始的 `defer` 控制**。

##### 3.9.4 jQuery 对象的 promise 方法

```javascript
// 为button元素的click事件绑定处理函数
$("button").click(function() {
	$("p").append("开始动画...");
	$("div").each(function(i) {
		$(this).fadeIn().fadeOut(1000*(i+1));
	});
	// 为所有div元素上动画执行完成时指定回调函数
	$("div").promise().done(function() {
		$("p").append("动画完成!");
	});
})
```

> [!note] 核心考点
> **「从 jQuery 1.5 后，所有 jQuery 对象都增加了 `promise()` 方法」，该方法返回一个 Promise 对象，
> 通过该 Promise 对象可以监听 jQuery 上**动画队列**的执行进度：即为动画队列的执行失败、执行完成后添加回调。」
> → **`$("div").promise()` 会等所有 div 上的动画队列全部跑完**才 resolve，是控制动画时序的利器。
>
> [!info] 补充推断（语料未明说）
> 示例中出现的 `fadeIn()` / `fadeOut()` 属于**动画方法**——**缺失的 3.6 节很可能就是「jQuery 动画相关方法」**。
> 此为**推断**，语料无 3.6 正文，不作展开。

#### 3.10 扩展 jQuery 和 jQuery 插件

> 如果需要为 jQuery 增加新的函数和功能，通过 jQuery 提供的以下两个方法扩展：

| 方法 | 作用 | object 形态 |
|---|---|---|
| `jQuery.fn.extend(object)` | **为所有 jQuery 对象扩展新的方法** | `{name1:fn1, name2:fn2, ...}`；扩展后**所有 jQuery 对象都可以使用 name1、name2 等方法** |
| `jQuery.extend(object)` | **为 jQuery 命名空间扩展新的方法** | 同上；扩展后 **jQuery 命名空间下会增加 name1、name2 等方法** |

```javascript
$.extend({
	// 为jQuery命名空间扩展新方法
	test:function() {
		alert("new func");
	}
})
// 调用新方法
$.test();
```

> [!note] 核心考点：`$.extend` vs `$.fn.extend`（插件开发的分水岭）
> | 写法 | 扩展目标 | 调用方式 | 典型用途 |
> |---|---|---|---|
> | `$.extend({...})` | **jQuery 命名空间**（静态） | `$.myMethod()` | **工具函数**（如 `$.trim`） |
> | `$.fn.extend({...})` | **`jQuery.prototype`**（实例） | `$("#id").myMethod()` | **DOM 操作方法**（如 `.addClass`） |
> → 记忆：**`fn` = prototype = 实例方法**。写插件时想让 `$(...)` 能链式调用，就必须挂到 `$.fn` 上，并且**方法里要 `return this`** 才能继续链下去（呼应 3.1.1 的链式原理）。

> [!info] 建议复习原书图表：第 3 章 - jQuery 对象与 DOM 对象转换关系图
> 一句话概括：该图画出 `jQuery对象 --get()/get(index)--> DOM对象` 与 `DOM对象 --$()--> jQuery对象` 的双向通路；
> 核心结论是 **jQuery 对象是 DOM 对象的「包装器（wrapper）」，所有跨浏览器差异都被吸收在这层包装里**——这正是「无须理会不同浏览器处理 DOM 的差异」的实现方式。
> （语料为纯文本抽取，图号未保留。）

> [!question] 自测（第 3 章）
> 1. `$()` 到底是哪个函数的别名？它返回的是 DOM 还是 jQuery 对象？**Prototype** 的 `$()` 又返回什么？
> 2. jQuery 链式调用能成立的根本原因是什么？什么时候链会断？
> 3. `jQuery.noConflict()` 解决什么问题？如何自定义别名？
> 4. `A.append(B)` 与 `B.appendTo(A)` 有什么区别？`wrap()` 与 `wrapAll()` 呢？
> 5. `attr()` 与 `prop()` 在 jQuery 1.6 之后的分工是什么？判断复选框勾选状态该用哪个？
> 6. `html()` 与 `text()` 的区别（含安全含义）？`empty()` / `remove()` / `detach()` 三者区别？
> 7. `remove()` 与 `detach()` 的唯一区别是什么？什么场景必须用 `detach()`？
> 8. `on()` 不传 selector 相当于什么？传了又相当于什么？事件委托的好处？
> 9. 事件处理函数里「同时阻止默认行为与冒泡」「只阻止默认行为」「只阻止冒泡」分别怎么写？
> 10. `Callbacks` 的四个 flag 分别是什么效果？`memory` 尤其记住什么行为？
> 11. `$.ajax` 的 `beforeSend` 返回 false 会怎样？`cache:false` 与 `ifModified` 分别解决什么问题？
> 12. `dataType` 支持哪 6 种？`jsonp` 要求 URL 后额外加什么？
> 13. Deferred 有哪三种状态？分别用哪个方法注册回调、哪个方法改变状态？`Deferred` 与 `Promise` 的区别？
> 14. `$.when()` 的成功/失败判定规则是什么？
> 15. `$.extend` 与 `$.fn.extend` 分别扩展什么？写链式插件该用哪个？

## 第二部分 ExtJS 体系

> [!tip] 这一部分在学什么
> 第 5 章是 ExtJS 的**内核**（类系统、DOM/元素、动画、事件、拖放、Ajax），第 6 章是它的**外壳**（组件、布局、表单、Grid、Tree）。两章合起来才是一个完整的 UI 框架。

### 第 5 章 ExtJS 核心技术详解

> [!abstract] 本章主线
> **ExtJS 基本可以分为两个部分：JavaScript 功能库 + UI 组件库。**
> - **JavaScript 功能库**与 **jQuery** 的功能相似，**解决 JavaScript 在不同浏览器的兼容问题**；
> - **UI 组件库**提供丰富的界面组件，可以**「面向对象」的方式创建界面组件**（第 6 章展开）。
>
> 本章（核心技术）脉络：**安装与引入（5.1）→ Ext 命名空间核心工具（5.2）→ 对 JS 内置类的扩展（5.3）→ 简化 DOM 操作（5.4）→ 动画（5.5）→ 事件（5.6）→ 实用工具类（5.7）→ 拖放（5.8）→ **Ajax 支持（5.9）**。

> [!tip] 本章定位
> 版本：**Ext JS 4.1.1**（语料明确使用的最新稳定版本）。示例脚本路径为 `bootstrap.js`。
> 与 jQuery 对照着学最快：**jQuery 是「选择器 + 链式」，ExtJS 是「类系统 + 组件 + 配置对象」**。
> ExtJS 的一切都是 **`Ext.define` 定义类 → `Ext.create(类名, {配置})` 创建实例**，配置项用 JS 对象传入。

> [!warning] 语料缺失（如实标注）
> 原文直接从开篇跳到 **`5.1.1 下载和安装 Ext JS`**——**`5.1` 这一级标题在语料中缺失**（标题文字未知），只有 `5.1.1`。
> 另：**`5.5` 只有 `5.5.1` 一节**（`5.5.2` 及之后缺失），**`5.9` 无子小节编号**。

#### 5.1.1 下载和安装 Ext JS

**发行包目录结构（6 项，必背）**

| 子文件夹 / 文件 | 作用 |
|---|---|
| `docs` | 存放 ExtJS 的**说明文档** |
| `examples` | ExtJS 的**示例** |
| `locale` | **国际化**相关的各种 JavaScript 库。**简体中文的库文件为 `ext-lang-zh_CN.js`** |
| `resources` | 存放 ExtJS 运行时必须的**各种 CSS 资源、图片** |
| `src` | **源文件** |
| `ext.js` / `ext-all.js` / `ext-all-debug.js` / `ext-all-dev.js` | JS 库本体。**`ext-all.js` 是压缩版，适合产品发布；`ext-all-debug.js` 是未压缩版本，适合学习、开发** |

**在页面中使用（4 步）**

| 步骤 | 代码 / 说明 |
|---|---|
| ① 直接导入 | `<script type="text/javascript" src="ext-all.js"></script>`（可替换为 `ext-all-dev.js`） |
| ② 或用 bootstrap 自动选择 | `<script type="text/javascript" src="bootstrap.js"></script>`（需先复制 `bootstrap.js` 到 web 目录） |
| ③ 导入 CSS | `<link href="resources/css/ext-all.css" rel="stylesheet" type="text/css"/>` |
| ④ 需要中文时 | `<script type="text/javascript" src="ext-lang-zh_CN.js"></script>` |

**`bootstrap.js` 选择 `ext-all-dev.js` 的 3 条标准（必背）**

| # | 条件 |
|---|---|
| a | 当前访问的应用所在的**主机名为 localhost** |
| b | 当前访问的应用所在的**主机名是 IPv4 地址** |
| c | 访问网页的**协议是 `file`** |

> [!note] 核心考点：为什么要有 bootstrap.js
> 满足以上三条之一时，**`bootstrap.js` 智能判断当前处于开发模式，因此导入 `ext-all-dev.js`**；
> 否则导入压缩的 `ext-all.js`。→ **开发/生产自动切换，不用改 HTML**。
>
> [!warning] 原文不一致（显式标注）
> 目录清单里写的是 **`ext-all-debug.js`（未压缩，适合学习、开发）**，
> 但 ② 与「3 条标准」里说的是导入 **`ext-all-dev.js`**。**同一个文件出现了 `-debug` 与 `-dev` 两种后缀**，前后不一致，此处照录。

#### 5.2 核心工具方法

> **Ext JS 类库以 Ext 命名空间为核心。Ext 命名空间下主要提供各种核心工具方法。**

##### 5.2.1 Ext 的属性和获取浏览器特性

```javascript
// 判断浏览器是否为FireFox5
alert(Ext.isFF5);
// 判断浏览器的FireFox的版本
alert(Ext.firefoxVersion);
// 判断浏览器是否运行在桌面操作系统上
alert(Ext.is.Desktop);
// 判断浏览器是否运行在Android系统上
alert(Ext.is.Android);
```

| 对象 / 属性 | 说明 |
|---|---|
| `Ext.isFF5` | 判断浏览器是否为 **Firefox 5** |
| `Ext.firefoxVersion` | 判断浏览器的 **Firefox 版本** |
| `Ext.is` | 支持 **Android、iOS、Linux、Windows** 等大量属性，用于判断**浏览器所在的运行平台** |
| `Ext.supports` | 支持 **AudioTag、CSS3DTransform** 等大量属性，用来判断**浏览器是否支持这些 HTML5、CSS3 的新特性** |

> [!note] 核心考点：与 jQuery 的对照
> `Ext.is` ≈ jQuery 的 `$.browser`（**判断环境与平台**）；`Ext.supports` ≈ jQuery 的 `$.support`（**判断特性**）。
> 复习时与第 3 章 3.4.1「特性检测优于浏览器嗅探」一起记。**ExtJS 同时提供了两者，jQuery 已把 `$.browser` 标为过时。**

##### 5.2.2 onReady 方法

| 项 | 说明 |
|---|---|
| 身份 | **`onReady` 是 `Ext.Loader.onReady()` 方法的别名** |
| 作用 | 用于**监听 Ext JS 以及所有 HTML 页面是否加载完成**，当一切加载完成后执行 |
| 语法 | `Ext.onReady(Object fn, Object scope, Object options)` |
| 参数 1 `fn` | 指定**加载完成后的回调函数** |
| 参数 2 `scope` | 可选，**指定执行该方法的范围**（即函数内的 `this` 指向谁） |
| 参数 3 `options` | 可选，**指定一些附加选项，如 `delay` 等** |

```javascript
var fn = function() {
	alert("此用户的名字是: "+this.name);
}
var user = {
	name: '孙悟空'
}	
// 以user对象作为函数的执行范围，此时fn函数内部的this将代表user对象
Ext.Loader.onReady(fn, user);
```

> [!note] 核心考点：`scope` 就是「函数里的 `this`」
> 传了 `user`，`fn` 里的 `this.name` 就取到 `'孙悟空'`。**这是 ExtJS 全框架最常见的参数**（事件、Ajax、延时任务都有它），
> 对应 jQuery 里用 `$.proxy()` 或 `Function.bind()` 才能达到的效果。
>
> [!warning] 原文笔误
> 释义里「第三个参数执行一些**附件**选项」——应为「**附加**」（本书第 2、3 章已多次出现同类笔误）。

##### 5.2.3 Ext.defer 方法

| 项 | 说明 |
|---|---|
| 语法 | `defer(function fn, Number millis, [Object scope], [Array args])` |
| `fn` | 需要**延迟执行**的函数 |
| `millis` | 延迟**多少毫秒**后执行 fn |
| `scope` | 可选，指定执行 fn 函数的**范围** |
| `args` | 可选，**传入 fn 函数的参数**（数组） |
| 别名 | **`Ext.defer()` 方法是 `Ext.Function.defer()` 的别名** |

```javascript
var fn = function(msg) {
	alert(this.name + " "+msg);
}
var user = {
	name: '孙悟空'
}
// 延迟3秒执行
Ext.defer(fn, 3000, user, ["欢迎您"]);
```

##### 5.2.4 Ext.apply 和 Ext.applyIf 方法

| 方法 | 行为 |
|---|---|
| `Ext.apply(target, source)` | 把 source 的属性复制到 target，**会覆盖** target 中同名的属性 |
| `Ext.applyIf(target, source)` | **只复制 target 中没有、而 source 中有的属性**，**不发生属性覆盖** |

```javascript
var user = {
	name: "孙悟空",
	age: 500,
	gender: "男"
}
var cat = {
	name : "Garfield",
	Color: "橙色"
}
// 指定将user对象的属性复制到cat对象中
Ext.apply(cat, user);
/*
	输出：孙悟空 橙色 500 男
	如果修改为Ext.applyIf()，输出：
	Garfield 橙色 500 男 
*/
for (var propName in cat) {
	document.writeln(cat[propName]);
}
```

> [!note] 核心考点：三参数形式的优先级
> 语法：`apply(Object object, Object config, Object defaults)` —— 把 **config、defaults 两个对象的属性都复制到 object 中**；
> **当 config 与 defaults 的属性值发生冲突时，按 config 的属性取。**
> → 优先级：**`config` > `defaults`**。这正是「用户配置覆盖默认配置」的标准套路（ExtJS 组件的配置几乎都走这条路径）。
>
> [!warning] 易错点
> `apply` 与 `applyIf` 的**参数顺序都是 (目标, 源)**，`applyIf` 是「**目标缺什么补什么**」——
> 与 jQuery 的 `$.extend(target, obj1, objN)`（**后面覆盖前面**）方向一致，但 `applyIf` 是 jQuery **没有**的。

##### 5.2.5 Ext.define、Ext.create 和 Ext.extend 方法

> **Ext.define 和 Ext.extend 都用于定义类，但从 4.0 开始，`Ext.extend()` 方法就已经过时，不再推荐。推荐使用 `Ext.define()` 定义类。**

**语法**：`Ext.define(String className, Object data, [Function createdFn])`

| 参数 | 说明 |
|---|---|
| `className` | 自定义类的类名，**推荐采用与 Java 命名相同的规范** |
| `data` | 用于为该类**定义属性、方法** |
| `createdFn` | 可选，**该类创建成功的回调函数** |

```javascript
Ext.define("Crazyit.Person", 
// 该对象用于为Crazyit.Person类指定属性
{
	name: "匿名",
	age: 0,
	walk: function() {
		alert(this.name+"正在走..");
	}
}, function() { // 指定类创建成功的回调函数
	alert("Crazyit.Person创建成功!");
	// 该回调函数中的this代表了Crazyit.Person类本身
	alert(this.self == Crazyit.Person.Class);
});
var p = new Crazyit.Person();
p.walk();
```

> [!note] 补充
> **`Ext.define()` 方法相当于 `Ext.ClassManager.create()` 方法的别名**，而且 `Ext.define()` **还支持 `override`**，因此通常**推荐使用 `Ext.define()` 来代替 `Ext.ClassManager.create()`**。

**`data` 对象中的特殊属性（12 个，必背）**

| 属性 | 作用 |
|---|---|
| `self` | **引用当前类本身** |
| `alias` | 为该类**定义别名** |
| `alternateClassName` | 为该类定义**可选的类名** |
| `config` | 为该类**指定配置选项**，**ExtJS 会自动为 config 指定的选项添加 setter 和 getter 方法** |
| `extend` | 指定**该类继承的父类** |
| `inheritableStatics` | 定义静态方法和静态属性，**其定义的静态成员可以被子类继承** |
| `mixins` | **列出所有要被混入的类** |
| `override` | 指定**要覆盖的类** |
| `requires` | 列出**在实例化该类之前，必须预先加载的类** |
| `singleton` | **设为 true 则该类的实例将是单例的** |
| `statics` | 为该类定义**静态方法和静态属性** |
| `uses` | 列出**必须与该类同时使用的类** |
| `constructor` | 为该类**指定构造器** |

> [!warning] 原文笔误
> `override` 的释义写「用于**注定**要覆盖的类」——应为「**指定**」。
> `className` 释义写「用于**执行**自定义类的类名」——应为「**指定**」。

**继承示例**

```javascript
Ext.define("Crazyit.Animal", {
	weight:30.0
});
Ext.define("Crazyit.Dog", {
	// 指定该类继承了Crazyit.Animal
	extend: Crazyit.Animal,
	// 定义构造器
	constructor: function(name, age) {
		this.name = name;
		this.age = age;
	}
});
var d = new Crazyit.Dog("Snoopy", 2);
// 输出Snoopy 2 30 
document.writeln(d.name+" "+d.age+" "+d.weight);
```

**`config` 自动生成 setter/getter（重要机制）**

```javascript
Ext.define("Crazyit.User", {
	// 指定配置项
	config: {
		name: "fkjava",
		password: "1234"
	},
	// 定义构造器，直接接受config指定的选项
	constructor: function(cfg) {
		this.initConfig(cfg);
	}
});
var user = new Crazyit.User();
// User类的name、password属性拥有对应的setter和getter方法
user.setName("crazyit");
user.setPassword("9876");
alert(user.getName()+ " " +user.getPassword());
```

> [!note] 核心考点：`config` + `initConfig()` 是 ExtJS 组件的基石
> 只要在 `config` 里声明了 `name`，ExtJS 就**自动生成** `getName()` / `setName()`。
> **构造器里必须调用 `this.initConfig(cfg)`**，否则 setter/getter 不会被初始化。
> → 第 6 章所有组件的「配置项」都是这套机制：**你在 `Ext.create()` 里传的每个 key，本质上都是走 `config` 的 setter。**

**`Ext.create()`**

| 项 | 说明 |
|---|---|
| 语法 | `create(String name, Object args)` |
| `name` | 要创建对象的**类名** |
| `args` | JavaScript 对象，**向新生成的对象传入构造参数值**（即为 config 属性指定的选项传入参数值） |

```javascript
var user = Ext.create("Crazyit.User", {
	name: "w",
	password: "a"
});
```

**`statics` vs `inheritableStatics`**

```javascript
Ext.define("Crazyit.Factory", {
	inheritableStatics: {
		desc: "制造产品的地方",
		make: function() {
			alert("工厂制造方法");
		}
	}
});
// 调用Crazyit.Factory的静态属性和静态方法
alert(Crazyit.Facory.desc);
Crazyit.Facory.make();
Ext.define("Crazyit.ComputerFactory", {
	extend : Crazyit.Factory
});
//  直接调用它的父类静态方法
Crazyit.ComputerFactory.make();
```

> [!note] 核心考点
> **`statics`** 定义的静态成员**不会被子类继承**；**`inheritableStatics`** 定义的**可以被子类继承**。
> 上例中 `Crazyit.ComputerFactory` 只写了 `extend`，却能直接 `.make()`，就是因为用了 `inheritableStatics`。
>
> [!warning] 原文笔误（照抄会报错）
> 示例代码里两处 **`Crazyit.Facory`** —— 类名应为 **`Crazyit.Factory`**（少了 `t`）。照抄会 `Cannot read property 'desc' of undefined`。

##### 5.2.6 Ext.isXxx 方法

> **`Ext.isXxx()` 方法代表系列的方法**，它们都用于**判断是否为某某对象**，`isXxx()` **总是返回 Boolean 值**。

```javascript
document.writeln("'abc'是否为字符串: "+Ext.isString('abc')+"<br/>");
document.writeln("5是否为数值: "+Ext.isNumber(5)+"<br/>");
document.writeln("5是否为函数："+Ext.isFunction(5)+"<br/>");
document.writeln("''是否为字符串："+Ext.isEmpty('', false)+"<br/>");
document.writeln("window.abc是否已定义："+Ext.isDefined(window.abc)+"<br/>");
```

| 方法 | 判断 |
|---|---|
| `Ext.isString(x)` | 是否为**字符串** |
| `Ext.isNumber(x)` | 是否为**数值** |
| `Ext.isFunction(x)` | 是否为**函数** |
| `Ext.isEmpty(x, allowEmptyString)` | 是否为**空**；第二参 `false` 表示**空字符串也算空** |
| `Ext.isDefined(x)` | 是否**已定义** |

> [!note] 与 jQuery 对照
> `Ext.isString` / `Ext.isNumber` / `Ext.isFunction` ≈ jQuery 的 `$.type(x) === 'string'` 等；
> `Ext.isDefined` ≈ `$.type(x) !== 'undefined'`。
>
> [!warning] 原文笔误
> 第二行注释「`''` 是否为**字符串**」实际问的是**是否为空**（用的是 `Ext.isEmpty`），**注释与代码不符**。

##### 5.2.7 Ext.each 和 Ext.iterate 方法

| 方法 | 说明 |
|---|---|
| `Ext.each()` | 用于**遍历数组**，**是 `Ext.Array.each()` 方法的别名** |
| `Ext.iterate()` | 相当于 **`Ext.Array.each()` 和 `Ext.Object.each()` 的「综合体」**：**被遍历的数据是数组**时底层调 `Ext.Array.each()`；**是对象**时底层调 `Ext.Object.each()` |

```javascript
// 定义一个数组
var books = ['java','xml', 'javaee'];
// 遍历数组
Ext.each(books, function(book,index, arr) {
	document.writeln("第"+index+"本图书是："+book+"</br>");
});
// 定义一个对象
var user = {
	name:"fkjava",
	password:"crazyit"
};
// 遍历user对象的属性
Ext.iterate(user, function(key,value,myself) {
	document.writeln(key+"---->"+value);
});
```

> [!note] 核心考点：回调签名不同
> - **数组**遍历：`function(item, index, arraySelf)`
> - **对象**遍历：`function(key, value, objSelf)`
> → `Ext.iterate()` 的价值就在于**不用自己判断是数组还是对象**。

##### 5.2.8 Ext.namespace 方法

> **`Ext.namespace()` 方法用于创建一个或多个命名空间**，命名空间可用于**限定函数、类的范围和作用域**。

```javascript
// 创建了Crazyit、Crazyit.Element、Crazyit.Element.data三个命名空间
Ext.namespace("Crazyit.Element.data");
// 在Crazyit命名空间下定义sum()函数
Crazyit.sum = function(a, b) {
	return a+b;
}
// 在Crazyit.Element命名空间下定义create()函数
Crazyit.Element.create = function(tag) {
	return document.createElement(tag);
}
// 调用函数
alert(Crazyit.sum(2,4));
alert(Crazyit.Element.create("div"));
```

> [!note] 核心考点
> 传入 `"Crazyit.Element.data"` 会**一次性创建整条链上的三个命名空间**（`Crazyit`、`Crazyit.Element`、`Crazyit.Element.data`）。
> 作用等价于 Java 的 `package`——**防止全局命名冲突**。

#### 5.3 ExtJS 扩展的工具方法

> **Ext JS 对一些 JavaScript 的内置类进行了扩展**，这种扩展为 JavaScript 内置类增加了许多方法。
> **ExtJS 扩展的所有工具方法都直接位于 Ext 命名空间下。**

##### 5.3.1 为 Array 扩展的工具方法

**原生数组的四种角色（原文）**

> JavaScript 的数组本身就是一种功能非常强大的「容器」：它不仅可以代表数组，
> **也可以用作长度可变的线性表，还可以用作栈和队列**。

| 角色 | 方法 | 返回值 |
|---|---|---|
| **栈** | `push(ele)`（**元素入栈**） | 返回**入栈后数组的长度** |
| | `pop()`（**元素出栈**） | 返回**出栈的数组元素** |
| **队列** | `unshift(ele)`（**元素入队列**） | 返回**入队列后数组的长度** |
| | `shift()`（**元素出队列**） | 返回**出队列的数组元素** |

> [!warning] 原文笔误
> 原文写「**java 数组**作为队列使用的两个方法是」——应为「**JavaScript 数组**」。

**ExtJS 的 `Ext.Array` 扩展**

```javascript
var arr = [20,10,5,8,20,9];
// 计算数组元素的和
document.writeln("arr数组的元素的和为:"+Ext.Array.sum(arr)+"<br/>");
// 计算数组元素的平均数
document.writeln("arr数组的元素的平均数："+Ext.Array.mean(arr)+"<br/>");
// 在数据元素中插入新数组 输出：20,10,java,ajax,5,8,20,9
Ext.Array.insert(arr, 2, ["java", "ajax"]);
document.writeln(arr+"</br>");
var arr1 = ["a", "b", "c"];
var arr2 = ["d", "a", "e", "c"];
// 计算两个数组的共有的元素
document.writeln("arr1与arr2求交集："+Ext.Array.intersect(arr1, arr2)+"<br/>");
// 计算两个数组的并集
document.writeln("arr1与arr2求并集："+Ext.Array.union(arr1, arr2)+"<br/>");
```

| 方法 | 作用 |
|---|---|
| `Ext.Array.sum(arr)` | 计算数组元素的**和** |
| `Ext.Array.mean(arr)` | 计算数组元素的**平均数** |
| `Ext.Array.insert(arr, index, newItems)` | 在指定索引处**插入**新数组（上例：在索引 2 处插入 `["java","ajax"]`） |
| `Ext.Array.intersect(arr1, arr2)` | 求**交集**（共有的元素） |
| `Ext.Array.union(arr1, arr2)` | 求**并集** |

##### 5.3.2 为 Date 扩展的工具方法

```javascript
// 创建当前日期
var d1 = new Date();
// 格式化日期对象
document.writeln("d1 格式化的结果为："+Ext.Date.format(d1, 'Y年m月d日')+"<br/>");
alert(new Date(2012,7,15,22,43));
// 计算两个时间差
document.writeln("d1是否在指定时间范围之内："+Ext.Date.between(d1, new Date(2012,7,15,22,43), new Date(2014,10,20))+"<br/>");
```

| 方法 | 作用 |
|---|---|
| `Ext.Date.format(date, format)` | **格式化**日期对象，如 `'Y年m月d日'` |
| `Ext.Date.between(date, start, end)` | 判断 date **是否在指定时间范围之内** |

> [!note] 易错点：`new Date(2012,7,15,22,43)` 的**月份是 7**
> JS 的 `Date` 构造函数里**月份从 0 开始**，所以 `7` 实际是**八月**。`Ext.Date.format` 里的 `m` 同理输出的是 `08`。
> 这是原生 JS 的经典坑，ExtJS 并未改变它。

##### 5.3.3 为 Function 扩展的工具方法

```javascript
// 创建一个延迟函数
var fn = Ext.Function.createDelayed(function() {
	alert('函数被调用!');
}, 2000);
// 调用该函数，但函数会延迟执行2000ms之后才执行
fn();
var user = {
	name:'A',
	sayHi: function() {
		document.writeln(this.name+"打招呼<br/>");
	}
}
// 在user的sayHi()方法执行后插入行为
Ext.Function.interceptAfter(user, "sayHi", function() {
	document.writeln("打招呼后的行为！</br>");
});
// 在user的sayHi()方法执行之前插入行为
Ext.Function.interceptBefore(user, "sayHi", function() {
	document.writeln("打招呼前的行为！</br>");
});
user.sayHi();
```

| 方法 | 作用 |
|---|---|
| `Ext.Function.createDelayed(fn, millis)` | 创建一个**延迟函数**（调用后延迟 millis 毫秒才真正执行） |
| `Ext.Function.interceptAfter(obj, methodName, fn)` | 在 obj 的 methodName 方法**执行后**插入行为 |
| `Ext.Function.interceptBefore(obj, methodName, fn)` | 在 obj 的 methodName 方法**执行前**插入行为 |

> [!note] 核心考点：这就是 **AOP（面向切面编程）**
> `interceptBefore` / `interceptAfter` = **前置通知 / 后置通知**，不改原方法就能给它加行为。
> 与 5.2.3 的 `Ext.defer`（`Ext.Function.defer` 的别名）同属 `Ext.Function` 命名空间。

##### 5.3.4 为 Number 扩展的工具方法

> `Ext.Number` 为 JavaScript 的数值类型**增加了 4 个工具方法**。

```javascript
// 输出20
document.writeln("20 截取到10~30范围内："+Ext.Number.constrain(20, 10, 30)+"</br>");
// 输出35
document.writeln("35 截取到10~30范围内："+Ext.Number.constrain(35, 10, 30)+"</br>");
// 输出10
document.writeln("7 截取到10~30范围内："+Ext.Number.constrain(7, 10, 30)+"</br>");	
document.writeln("字符串123转换为数值："+Ext.Number.from("123", 20)+"</br>");
// 输出20，转换错误的默认值为20
document.writeln("字符串abc转换为数值："+Ext.Number.from("abc", 20)+"</br>");
// 输出21
document.writeln("返回离23最近的7的倍数(必须在10~30之间)："+Ext.Number.snap(23, 7, 10, 30)+"</br>");
// 输出34.22
document.writeln("34.215保留2位小数点："+Ext.Number.toFixed(34.215, 2)+"</br>");
// 输出3.3
document.writeln("3.2545保留1位小数点："+Ext.Number.toFixed(3.2545, 1)+"</br>");
```

| 方法 | 作用 |
|---|---|
| `Ext.Number.constrain(v, min, max)` | 把 v **截取（钳制）到 min~max 范围内** |
| `Ext.Number.from(v, defaultValue)` | 转换为数值，**转换失败则返回 defaultValue** |
| `Ext.Number.snap(v, increment, min, max)` | 返回**离 v 最近的 increment 的倍数**（且必须在 min~max 之间） |
| `Ext.Number.toFixed(v, n)` | **保留 n 位小数** |

> [!warning] 原文矛盾（显式标注，不替原文圆过去）
> 第二行注释写 **「`35` 截取到 10~30 范围内 → 输出 `35`」**。
> 按 `constrain` 的定义（把值**限制在** 10~30 之间），**35 超出上界，正确结果应为 `30`**。
> 第一行的 `20`（在范围内 → 20）和第三行的 `7`（低于下界 → 10）都正确，**唯独第二行的输出与函数定义矛盾**。
> 此处照录原文，复习时以「`constrain` = 钳制到 [min,max]」为准。

##### 5.3.5 为 Object 扩展的工具方法

> **JavaScript 的对象不仅可以作为对象使用，还可以作为 Java Map 集合使用**——对象的每个**属性名、属性值**就相当于 **Map 的 key-value 对**。

```javascript
var user = {
	name : "孙悟空",
	age : 500
}
Ext.Object.each(user, function(key, value, myself) {
	document.writeln(key+"---------->"+value+"<br/>");
});
// 将对象转换为查询字符串
// 输出： name=%E5%AD%99%E6%82%9F%E7%A9%BA&age=500
document.writeln("user转换的查询字符串为："+Ext.Object.toQueryString(user)+"<br/>");
// 将查询字符串转换为对象	
var dog = Ext.Object.fromQueryString("name=Garfield&color=yellow");
// 获取指定对象的所有key
// 输出：name,color
document.writeln("dog的所有key为："+Ext.Object.getKeys(dog)+"</br>");
// 获取指定对象的所有value
// 输出：name,color
document.writeln("dog的所有value为："+Ext.Object.getValues(dog)+"</br>");
```

| 方法 | 作用 |
|---|---|
| `Ext.Object.each(obj, fn)` | 遍历对象，fn 形如 `function(key, value, myself)` |
| `Ext.Object.toQueryString(obj)` | **对象 → 查询字符串**（输出会做 **URL 编码**，如 `%E5%AD%99...` = 「孙」） |
| `Ext.Object.fromQueryString(str)` | **查询字符串 → 对象** |
| `Ext.Object.getKeys(obj)` | 获取**所有 key** |
| `Ext.Object.getValues(obj)` | 获取**所有 value** |

> [!note] 与 jQuery 对照
> `Ext.Object.toQueryString` ≈ jQuery 的 **`$.param()`**（3.8.1）。两者都对应第 2 章手工拼 `send("id="+id)`。
>
> [!warning] 原文笔误
> `getValues(dog)` 的注释写「输出：**name,color**」——那是 **key** 的输出；
> `dog = {name:'Garfield', color:'yellow'}` 的 value 应为 **`Garfield,yellow`**。原文注释复制了上一行，属笔误。

##### 5.3.6 为 String 扩展的工具方法

```javascript
// 对字符串的首字母大写
document.writeln("i love js首字母大写："+Ext.String.capitalize("i love js")+"</br>");
// 返回HTML字符串的源码
document.writeln("<b>疯狂java讲义</b>的HTML源码为："+Ext.String.htmlEncode("<b>疯狂java讲义</b>")+"</br>");
// 重复字符串 输出：java/java/java
document.writeln("java字符串重复3次"+Ext.String.repeat("java",3,"/")+"</br>");
// 对字符串模板进行替换
document.writeln(Ext.String.format("{0}{1}{2}","a","b","c")+"</br>");
// 对字符串进行补长 输出：-----JavaScript 
document.writeln(Ext.String.leftPad("JavaScript",15,"-"));
```

| 方法 | 作用 |
|---|---|
| `Ext.String.capitalize(s)` | **首字母大写** |
| `Ext.String.htmlEncode(s)` | **HTML 转义**，返回 HTML 源码（防 XSS） |
| `Ext.String.repeat(s, n, sep)` | **重复**字符串 n 次，用 sep 连接 |
| `Ext.String.format(tpl, args...)` | **模板替换**，`{0}{1}{2}` 为索引占位符 |
| `Ext.String.leftPad(s, len, ch)` | **左补齐**到指定长度 |

> [!note] 安全提示
> `Ext.String.htmlEncode()` 与 jQuery 的 `.text()`（3.4.5）是同一类防护：**把 `<b>` 转成 `&lt;b&gt;`**，
> 防止用户输入的 HTML 被当成标签执行。呼应第 2 章 2.6.2 的安全性问题。

##### 5.3.7 JSON 支持

> **`Ext.JSON` 提供 3 个工具方法来完成 JavaScript 对象与 JSON 字符串的相互转化。**

```javascript
var user = {
	name : "孙悟空",
	age: 500
}
// 将对象转换成JSON字符串 输出：{"name":"\u5b59\u609f\u7a7a","age":500}
document.writeln("user转换得到的JSON字符串为:"+Ext.JSON.encode(user)+"<br/>");
var str = '[{"name":"Garfield", "color":"blue"}'+',{"name":"kitty", "color":"white"}]';
// 将JSON字符串转换为数组
var arr = Ext.JSON.decode(str);
// 输出：2
document.writeln("str转换得到的数组长度为："+arr.length+"<br/>");
// 输出：Garfield_white
document.writeln("str转换得到的数组为："+arr[0].name+"_"+arr[1].color);
```

| 方法 | 作用 |
|---|---|
| `Ext.JSON.encode(obj)` | **对象 → JSON 字符串**（非 ASCII 会被转义成 `\uXXXX`） |
| `Ext.JSON.decode(str)` | **JSON 字符串 → 对象/数组** |
| （第 3 个方法原文未列出） | — |

> [!warning] 语料缺失（如实标注）
> 原文说「提供 **3 个**工具方法」，但**示例中只用到 `encode` 与 `decode` 两个**，**第三个方法名在语料中未给出**，此处不臆造。
>
> [!note] 三方对照（第 2 章 + 第 3 章 + 本章）
> | 需求 | 第 2 章 | jQuery（3.4.1） | ExtJS（5.3.7） |
> |---|---|---|---|
> | JSON → JS | `eval(responseText)` ⚠ 不安全 | `$.parseJSON(str)` | `Ext.JSON.decode(str)` |
> | JS → JSON | 手工拼 | 无直接对应 | `Ext.JSON.encode(obj)` |
> → 结论：**第 2 章的 `eval()` 方案已被两个库的专用解析器取代**，这正是 2.4.3 里原文预警的安全问题。

#### 5.4 简化 DOM 操作

> **ExtJS 用 `Ext.dom.Element` 来封装 DOM 元素，开发者面向 `Ext.dom.Element` 编程即可**；
> 而且 **`Ext.dom.Element` 都继承了 `Ext.fx.Anim` 的动画方法**，因此可以轻松为 DOM 元素增加动画效果。

##### 5.4.1 Ext.get、Ext.getXxx 和 Ext.fly 方法

| 方法 | 说明 |
|---|---|
| `Ext.get(el)` | **`Ext.dom.get()` 的别名**。语法：`Ext.get(String/HTMLElement/Ext.dom.Element el)`——**根据 HTML 元素的 ID、HTML 元素本身或 Ext.dom.Element 本身**，获取对应的 `Ext.dom.Element` 对象 |
| `getDoc()` | 返回**该 HTML 页面本身**包装成的 `Ext.dom.Element` 对象 |
| `getHead()` | 返回 `<head/>` 元素对应的 `Ext.dom.Element` 对象 |
| `getBody()` | 返回 `<body/>` 元素对应的 `Ext.dom.Element` 对象 |

```javascript
Ext.onReady(function() {
	Ext.get("target")
		.setWidth(200)
		.setHeight(80)
		.setStyle("border","2px solid black");
	Ext.getBody()
	.setStyle("background-color", "#afa");
});
```

**`Ext.fly()` 与 `Ext.get()` 的区别（本章最重要的性能考点）**

| 维度 | `Ext.get()` | `Ext.fly()` |
|---|---|---|
| 对象创建 | **每个 DOM 元素都会生成一个全新的 `Ext.dom.Element` 对象** | **共享同一个 Flyweight 对象** |
| 开销 | 频繁调用会**造成大量的内存开销** | 低 |
| 适用 | 需要**长期持有**该元素对象时 | **即时使用**的 DOM 元素 |

> [!note] 核心考点：Flyweight（享元）设计模式
> 原文：**「不同的 `Ext.dom.Element` 对象除了需要持有不同的 DOM 元素之外，其他很多方法都共享。
> 因此 Flyweight 设计模式的关键是：让多个 `Ext.dom.Element` 对象**共享同一个 Flyweight 对象**（这个 Flyweight 封装了共享的数据和方法），
> 不同的 `Ext.dom.Element` 对象只要为它们传入不同的 DOM 元素即可。」**
>
> ```mermaid
> flowchart LR
>     A["Ext.dom.Element 实例1"] --> F["共享 Flyweight 对象<br/>（方法 + 共享数据）"]
>     B["Ext.dom.Element 实例2"] --> F
>     C["Ext.dom.Element 实例3"] --> F
>     A -.持有.-> D1["DOM 元素 A"]
>     B -.持有.-> D2["DOM 元素 B"]
>     C -.持有.-> D3["DOM 元素 C"]
> ```
>
> [!warning] 易错点：`Ext.fly()` 拿到的是**共享对象**，不能缓存！
> 因为下一次 `Ext.fly()` 会把同一个对象「指向」另一个 DOM 元素。
> 原文建议：**「对于那些即时使用的 DOM 元素，推荐使用 `Ext.fly()` 方法获取它们，而不是 `Ext.get()` 方法。」**
> 示例里的 `Ext.get("target").setWidth(200)...` 链式用完即弃，**改用 `Ext.fly()` 更好**。

##### 5.4.2 Ext.query、Ext.select 方法与 Ext.dom.Query 工具类

| 方法 | 返回值 | 推荐度 |
|---|---|---|
| `Ext.query(selector)` | **标准 JS 数组**，数组元素是 **`HTMLElement` 对象**（原生 DOM） | — |
| `Ext.select(selector)` | **`Ext.dom.CompositeElementLite` 对象** | **推荐**（用起来更方便） |

> [!note] 核心考点
> 两者「**作用是相同的**，它们都可根据 CSS 选择器查找出一个或多个元素，**区别在于返回值不同**」。
> - 遍历 `Ext.query()` 的结果时，**每个元素都是标准的 HTML 元素，需要使用 DOM 原生方法和原生属性**（`div.innerHTML`、`div.style.border`）。
> - `Ext.dom.CompositeElementLite` **相当于 `Ext.dom.Element` 的集合**，提供了系列方法过滤集合元素；
>   **它支持的方法几乎与 `Ext.dom.Element` 完全相同**，调用时**会对包装的所有 DOM 元素一起起作用**（批量操作）。

```javascript
Ext.onReady(function() {
	// 获取页面上所有的div元素，返回是一个数组
	var divs = Ext.query("div");
	// 遍历div元素的数组
	Ext.each(divs, function(div, index, myself) {
		// 依次修改每个div元素的内容
		div.innerHTML = "第"+index+"个元素";
		//依次修改每个div元素的CSS样式
		div.style.border = "2px solid black";
	});
});

// 使用select获取所有div元素，返回Ext.dom.CompositeElementLite对象		
Ext.select("div")
	// 设置对象中每个元素的属性
   .setWidth(240)
   .setHeight(65)
   .insertHtml("beforeEnd", "<b>div元素</b>");
```

**`Ext.dom.Query` 工具类的方法**

| 方法 | 说明 |
|---|---|
| `filter(HTMLElement[] el, String selector, Boolean nonMatches)` | 对 HTML 元素数组用 selector **过滤**，**只有匹配的元素才被保留**，返回匹配的数组 |
| `is(el, String selector)` | 判断 el **是否符合 selector** |
| `jsSelect(String selector, [root])` | **完全用 JavaScript 实现**来获取 DOM 节点数组；指定 root 则**只搜索 root 的子节点** |
| `select(String selector, [root])` | **这是 `Ext.select` 的别名**；指定 root 则只搜索 root 的子节点 |
| `selectNode(String selector, [root])` | 获取**符合的第一个 DOM 节点** |
| `selectNumber(String selector, [root], [defaultValue])` | 获取第一个匹配节点的**内容转换得到的数值**；**转换失败返回 defaultValue** |
| `selectValue(String selector, [root], [defaultValue])` | 获取第一个匹配节点的**文本内容**；**转换失败返回 defaultValue** |

**ExtJS 支持的 CSS3 选择器语法（4 大类）**

**① 元素选择符**

| 语法 | 含义 |
|---|---|
| `*` | 任意元素 |
| `E` | 匹配所有标签为 E 的元素 |
| `E F` | 匹配 **E 的所有后代**中标签为 F 的元素 |
| `E>F` | 匹配 E 的**所有子元素**（**不包括孙子等后代**）中标签为 F 的元素 |
| `E+F` | 匹配**紧跟着 E 元素的下一个兄弟**且标签为 F 的元素 |
| `E~F` | 匹配 E 标签后**所有兄弟元素**中标签为 F 的元素 |

**② 属性选择符**

| 语法 | 含义 |
|---|---|
| `E[foo]` | 匹配拥有 foo 属性的 E 元素 |
| `E[foo=bar]` | 属性值**等于** bar |
| `E[foo^=bar]` | 属性值**以 bar 开头** |
| `E[foo$=bar]` | 属性值**以 bar 结尾** |
| `E[foo*=bar]` | 属性值**包含 bar** |
| `E[foo!=bar]` | 属性值**不等于** bar |
| `E[foo%=2]` | 属性值**能被 2 整除** |

> [!warning] 原文缺失（如实标注）
> `E[foo=bar]` 与 `E[foo!=bar]` **两条在原文中只有语法、没有释义**（原文留空）。上表按选择器语义补全，但**非原文内容**，标注区分。
>
> [!note] 与 jQuery 对照
> 这 7 个属性选择符**与 jQuery（3.2.3）完全一致**——因为都源自 CSS 规范。
> **`E[foo%=2]`（能被 2 整除）是 ExtJS 扩展**，标准 CSS 与 jQuery 都没有。

**③ class 选择器**

| 语法 | 含义 |
|---|---|
| `E.foo` | 匹配 class 属性值为 foo 的 **E 元素** |
| `.foo` | 匹配 class 属性值为 foo 的**任意元素** |

**④ 伪类选择符**

| 语法 | 含义 |
|---|---|
| `E:first-child` / `E:last-child` | E 的**第一个 / 最后一个**子元素 |
| `E:nth-child(n)` | 第 n 个子元素，**n 从 1 开始** |
| `E:nth-child(odd)` / `E:nth-child(even)` | 第**奇数 / 偶数**个子元素 |
| `E:checked` | 标签为 E 且**已经被勾选**的元素 |
| `E:first` / `E:last` | 标签为 E 的**第一个 / 最后一个**元素 |
| `E:nth` | 标签为 E 的第 n 个元素 |
| `E:odd` | **等价于 `E:nth-child(odd)`** |
| `E:even` | **等价于 `:nth-child(even)`** |
| `E:contains(foo)` | 标签为 E 且 **`innerHTML` 属性值包含 foo 子串**的元素 |
| `E:nodeValue(foo)` | 标签为 E 且**包含一个 nodeValue 为 foo 的 textNode 节点**的元素 |
| `E:not(S)` | 标签为 E 且**不匹配 S 选择器**的元素 |
| `E:has(S)` | 标签为 E 且**它的任意一个后代节点能匹配 S 选择器**的元素 |
| `E:next(S)` | 标签为 E 且**它的下一个兄弟节点匹配 S** 的元素 |
| `E:prev(S)` | 标签为 E 且**它的上一个兄弟节点匹配 S** 的元素 |

> [!warning] 原文笔误
> `jsSelect(String selecotr, ...)` —— 参数名 **`selecotr`** 应为 **`selector`**。
> 另：`select(String selector，[HTMLElement root])` 用了**中文逗号「，」**。

##### 5.4.3 DOM 元素的常用操作

**① 动画**

```javascript
Ext.onReady(function() {
	// 简单设置跨度，不使用动画
	Ext.get("my-div").setWidth(100).setStyle("border","1px solid black");
	// 启用默认动画
	Ext.get("my-div").setWidth(100, true);
	// 启动自定义动画
	Ext.get("my-div").setWidth(100, {
		duration:1, // 指定动画持续时间
		easing: 'elasticIn', // 指定动画的执行方式
		callback: this.foo //指定动画结束时的回调函数
	});
});
```

> [!note] 三种写法
> | 写法 | 含义 |
> |---|---|
> | `setWidth(100)` | **不使用动画** |
> | `setWidth(100, true)` | 启用**默认动画** |
> | `setWidth(100, {duration, easing, callback})` | **自定义动画** |

**② 控制显示/隐藏**

| 方法 | 说明 |
|---|---|
| `hide()` | 隐藏元素 |
| `show()` | 显示元素 |
| `setVisible(true/false)` | 显示/隐藏元素 |
| `setVisibilityMode(number)` | 设置控制显示、隐藏的**模式**（见下） |

**`setVisibilityMode` 两种模式（核心考点）**

| 模式常量 | 行为 |
|---|---|
| `Ext.dom.Element.DISPLAY` | 隐藏元素后，**元素占据的空间会被释放**（相当于 `display:none`） |
| `Ext.dom.Element.VISIBILITY` | 隐藏元素后，**元素占据的空间依然被保留**（相当于 `visibility:hidden`） |

```html
<div id="a" style="width:200px; height:80px; background-color:#aaa;"></div>
<button onclick="Ext.fly('a').setVisibilityMode(Ext.dom.Element.VISIBILITY).show(true);">显示</button>
<button onclick="Ext.fly('a').setVisibilityMode(Ext.dom.Element.VISIBILITY).hide(true);">隐藏</button> 
<button onclick="Ext.fly('a').setVisibilityMode(Ext.dom.Element.DISPLAY).setVisible(true, true);">完全显示</button>
<button onclick="Ext.fly('a').setVisibilityMode(Ext.dom.Element.DISPLAY).setVisible(false, true);">完全隐藏</button>
```

> [!warning] 易错点：**必须配对使用**（原文明确，极易踩坑）
> - `show()`、`hide()`、`setVisible()` 后面**多带的 `true` 表示使用动画**。
> - **「`setVisible(true)` 和 `setVisible(false)` 配对使用，`show()` 和 `hide()` 配对使用；
>    如果使用 `hide()` 再使用 `setVisible(true)`，则隐藏的元素不会出现。」**
> - 效果差异：`VISIBILITY` 模式下调用 `hide()` 后 **div 隐藏但不释放空间，4 个按钮还在原先位置**；
>   `DISPLAY` 模式下 `setVisible(false, true)` 后 **div 释放空间，4 个按钮上移**。

**③ 控制大小、位置**

| 方法 | 说明 |
|---|---|
| `setWidth()` | 设置元素的**宽度** |
| `setHeight()` | 设置元素**高度** |
| `setSize()` | **同时设置**宽度、高度 |
| `setLeft()` / `setTop()` | 设置元素的 `left` / `top` 属性，**相当于设置 `style.left` / `style.top`** |
| `setX()` / `setY()` | 设置元素 **X / Y 坐标** |
| `setLocation()` | **同时设置 X、Y** |
| `center()` | **居中** |

```javascript
Ext.onReady(function() {
	Ext.select("div")
		.setSize(200, 80)
		.setStyle("backgroud-color", "#afa")
		.setStyle("border", "1px solid black");
	Ext.fly("b").setLocation(80,20);
	Ext.fly("c").setX(120).setY(75);
	Ext.fly("d").center();
});
```

> [!warning] 原文笔误（两处，照抄均会失效）
> 1. 方法列表里写 **`setHeigth()`** —— 应为 **`setHeight()`**（`height` 拼写为 `heigth`）。
> 2. 示例里 `.setStyle("backgroud-color", "#afa")` —— **`backgroud` 应为 `background`**（本书第 3 章同样出现）。

##### 5.4.4 使用 Ext.DomHelper、Ext.Template 动态生成 HTML

> **`Ext.DomHelper` 是一个工具类，它允许开发者通过 DOM 或 HTML 字符串创建 HTML 元素和 HTML 模板，简化页面的 DOM 操作。**

| 方法 | 说明 |
|---|---|
| `append(el, o, [returnEL])` | 根据 o 创建 DOM 节点，**插入 el 的最后一个子节点**；returnEL 指定是否返回新创建的子节点 |
| `applyStyles(el, styles)` | 为 el 应用样式。styles 可以是 `"width:100px"` 字符串、`{width:'100px'}` 对象，**也可以是返回上述两种的函数** |
| `createDom(o)` | 根据参数 o **创建一个 HTML 元素** |
| `createTemplate(o)` | 根据 o 创建**模板**，返回 **`Ext.Template` 对象** |
| `insertAfter(el, o, [returnEL])` | 创建元素并**插入成 el 的下一个兄弟节点**（基本等同于 `Ext.dom.Element` 的 `insertAfter`） |
| `insertBefore(el, o, [returnEL])` | 插入成 el 的**上一个兄弟节点** |
| `insertFirst(el, o, [returnEL])` | 插入成 el 的**第一个子节点** |
| `insertHTML(where, el, html)` | 根据 html 创建元素，**插入到 el 元素的 where 位置** |
| `markup(o)` | 根据 o 创建元素，再**返回该元素对应的 HTML 字符串** |
| `overwrite(el, o, [returnEL])` | 创建新元素，并**用新元素替代 el 元素的内容** |

**DomHelper 元素规范对象（4 个特殊属性）**

> 上面方法中的 Object 参数是一个 **DomHelper 元素规范对象**，**除了如下 4 个属性外，该对象的其他属性将直接附加到新创建的 HTML 元素上**：

| 属性 | 说明 |
|---|---|
| `tag` | 指定新创建 HTML 元素的**标签名，默认值 div** |
| `children` 或 `cn` | 指定该元素包含的**子元素数组**。每个数组元素都是 DomHelper 元素规范对象 |
| `cls` | 指定 HTML 元素的 **class 属性值** |
| `html` | 指定 HTML 元素的 **innerHTML 属性值** |

```javascript
Ext.onReady(function() {
	// 将新建的对象添加到a元素的最后一个子节点
	Ext.DomHelper.append("a", {
		tag:"table", // 指定创建表格
		// 下面两个属性指定附加到表格上
		style: "border-collapse:collapse",
		width: "540px",
		// 指定子元素，也可使用children
		cn:[
		    {
		    	tag:"tr",
		    	html:"<td>java</td><td>109</td>"
		    },
		    {
		    	tag:"tr",
		    	html:"<td>xml</td><td>80</td>"
		    }
		]
	});
	// 为所有元素添加border样式
	Ext.select("td").setStyle("border", "1px solid black");
});
```

**`Ext.Template` 模板（两种占位符）**

> `Ext.DomHelper.createTemplate(Object obj)` 创建的模板**可以包含占位符**：
> **既可以是索引占位符（`{0}`、`{1}`），也可以是命名占位符（`{name}`、`{age}`）**。
> 通过传入**不同的数组**（为索引占位符传值）或**对象**（为命名占位符传值），就可以得到不同的 HTML 字符串。

```javascript
// 创建一个Ext.Template对象，包含索引占位符
var tpl = Ext.DomHelper.createTemplate({
	tag:"tr",
	html:"<td>{0}</td><td>{1}</td><td>{2}</td>"
});
var bookArr = [
	["java", "1009", "yeeku"],
	["xml", "1009", "yeeku"],
	["ajax", "1009", "yeeku"]
];
for (var i=0; i < bookArr.length ;i++) {
	// 各数组元素依次填充Ext.Template的各个索引占位符
	tpl.append(table, bookArr[i]);
}

tpl = Ext.DomHelper.createTemplate({
	// 指定元素的标签名
	tag: "dl",
	html: "<dt>{name}</dt><dd>{price}</dd>",
	style: "background-color: #afa"
});
bookArr = [
	{name: "java", price:"109"},
	{name:"xml", price: "32"}
] 
for (var i=0; i < bookArr.length ;i++) {
	tpl.append(a, bookArr[i]);
}
```

> [!note] `Ext.Template` 也提供 `insertXxx()` 和 `appendXxx()` 方法。
>
> [!warning] 原文笔误
> 1. 第二个模板示例里 `Ext.DomHelper.append("a", {...  widht: "540px"})` —— **`widht` 应为 `width`**（表格宽度会失效）。
> 2. 第二个循环的注释仍写「**`bookArr[i]` 依然是数组** / 填充各个**索引占位符**」——但此时 `bookArr` 已改成**对象数组**、模板用的是**命名占位符**。注释未同步更新。
> 3. 释义里「下面两个属性指定**附件**到表格上」——**「附件」应为「附加」**。

#### 5.5 动画处理

> **`Ext.dom.Element` 对象状态的改变都支持动画处理。动画处理靠 `Ext.fx.Anim` 和 `Ext.fx.Animator` 两个类完成。**

| 类 | 用途 |
|---|---|
| **`Ext.fx.Anim`** | 用于定义**简单的 Tween 动画** |
| **`Ext.fx.Animator`** | 用于定义**多关键帧动画** |

> [!warning] 语料缺失
> 5.5 只有 **5.5.1** 一节（`Ext.fx.Anim`），**`Ext.fx.Animator` 的说明与示例在语料中缺失**，不臆造。

##### 5.5.1 使用 Ext.fx.Anim 实现简单动画

**配置项（8 个，必背）**

| 选项 | 说明 |
|---|---|
| `alternate` | **当 `iterations` 大于 1、动画需要重复播放时**，设为 true 可保证动画播放结束后**从结束状态变为开始状态**，而不是再次从开始状态变为结束状态 |
| `callback` | **动画执行结束后**的回调 |
| `delay` | 动画**延迟多长时间**播放 |
| `duration` | 动画的**持续时间** |
| `easing` | 指定动画的**执行方式**。该选项支持 **`backIn`、`backOut`** 等 |
| `from` | 动画的**开始状态** |
| `iterations` | 动画**循环次数，默认 1** |
| `target` | 指定要执行动画的**目标**：可以是 HTML 元素、HTML 元素的 ID、`Ext.dom.Element` 等**任何可见的组件** |
| `to` | 动画**结束的状态** |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.fx.Anim', {
		target: 'a',
		duration: 2000,
		alternate: true,
		iterations: 10,
		from: {
			width: 160,
			height: 60
		},
		to: {
			width:300,
			height:150,
			opacity:0.5
		}
	});
});
```

> [!note] 核心考点：`alternate` 到底解决什么
> 不加 `alternate` 时，重复播放 = 「从 from 冲到 to」→ **瞬间跳回 from** → 再冲到 to（**抖动感**）。
> 加了 `alternate` 后 = to → from → to → from…（**来回往复，平滑**）。
> → 这就是 CSS 动画里 `animation-direction: alternate` 的同一个概念。
>
> [!note] 与 `setXxx()` 的关系
> 原文：**「`Ext.dom.Element` 提供的大量 `setXxx()` 方法在改变元素大小、位置时，都允许额外传入一个动画配置对象，
> 该配置对象支持的选项与创建 `Ext.fx.Anim` 选项大致相同，**通常无需指定 `from`、`to` 两个选项**。」**
> （呼应 5.4.3 的 `setWidth(100, {duration, easing, callback})`——起始即当前值、结束即目标值，所以不用写 from/to。）

#### 5.6 ExtJS 的事件处理

##### 5.6.1 使用 Ext.EventManager 管理事件处理函数与 Ext.EventObject 事件对象

> **`Ext.EventManager` 是专门用于管理事件处理的工具类。**

| 方法 | 说明 |
|---|---|
| `addListener(el, event, handler, [scope], [options])` | 为 el 元素的 event 事件添加 handler 处理函数。**`scope` 指定事件处理函数的「执行范围」；`options` 指定更多额外选项，比如延迟等** |
| `getId(el)` | 获取 element 元素的 **ID** |
| `getPageX(event)` / `getPageY(event)` / `getPageXY(event)` | 获取 event 事件的 **X / Y / XY 坐标** |
| `getRelatedTarget(event)` | 获取 event 事件**相关的目标元素** |
| `getTarget(event)` | 获取 event 事件的**事件源** |
| `on()` | **`addListener` 的别名** |
| `onDocumentReady(handler, [scope], [options])` | 为 **HTML 页面加载完成**事件注册处理函数 |
| `onWindowResize(handler, scope, options)` | 为**浏览器窗口大小改变**事件注册处理函数 |
| `preventDefault(event)` | **阻止 event 事件的默认行为**。例：submit 按钮的默认行为是提交表单，超链接的默认行为是让浏览器导航到指定 URL |
| `purgeElement(el, [eventName])` | **递归删除** el 元素上为 event 事件绑定的**所有**事件处理函数 |
| `removeAll(el)` | 类似 `purgeElement` |
| `removeListener(el, event, fn, [scope])` | 删除指定的事件处理函数 |
| `stopEvent(event)` | **相当于同时调用 `preventDefault()` 和 `stopPropagation()`** |
| `stopPropagation(event)` | **阻止 event 事件的传播**（阻止冒泡） |
| `un()` | **`removeListener()` 的别名** |

**`Ext.dom.Element` 直接提供的事件方法**

| 方法 | 说明 |
|---|---|
| `addListener(eventName, fn, [scope], [options])` | 功能**等同** `Ext.EventManager` 的 `addListener()` |
| `removeAllListener()` | 等同于 `Ext.EventManager` 的 `removeAll()` |
| `clearListeners()` | **`removeAllListener()` 的别名** |
| `removeListeners(eventName, fn, scope)` | 删除指定处理函数 |

> [!note] 与 jQuery 对照（3.5.1 / 3.5.3）
> | 需求 | jQuery | ExtJS |
> |---|---|---|
> | 绑定 | `on(type, fn)` | `Ext.EventManager.on(el, event, fn)` 或 `el.on(event, fn)` |
> | 解绑 | `off()` / `unbind()` | `un()` / `removeListener()` / `removeAll()` / `purgeElement()` |
> | 阻止默认 | `event.preventDefault()` | `Ext.EventManager.preventDefault(event)` |
> | 阻止冒泡 | `event.stopPropagation()` | `Ext.EventManager.stopPropagation(event)` |
> | 两者都阻止 | `return false` | **`Ext.EventManager.stopEvent(event)`** |
> | 事件源 | `event.target` | `Ext.EventManager.getTarget(event)` |
> → **ExtJS 把「阻止」做成了 EventManager 的静态方法，jQuery 挂在事件对象上。**
>
> [!warning] 原文笔误
> - **`stopProgagation`** 应为 **`stopPropagation`**（少了 `pa`）；`stopEvent` 的释义里也出现同样的错拼。
> - `removeAllListener()` 释义写「等同于 **Ext.EventManger** 的 `removeAll()`」—— **`EventManger` 应为 `EventManager`**。

##### 5.6.2 事件处理函数的执行范围和附加选项

> **上面的事件处理函数，如果不指定 `scope`，默认使用事件源作为 scope 对象。**

```javascript
Ext.onReady(function() {
	// 定义user对象
	var user = {
		name: "孙悟空"	
	};
	var handler = function() {
		alert("name变量值为："+this.name);
	}
	// 提示this.name为undefined
	Ext.get("a").on("click", handler);
	// 提示this.name为孙悟空
	Ext.get("b").on("click", handler, user);
	// 延迟2s提示this.name为孙悟空
	Ext.get("c").on("click", handler, user, {delay:2000});
});
```

| 调用 | 第三个参数 `scope` | 第四个参数 `options` | 结果 |
|---|---|---|---|
| `on("click", handler)` | 无（**默认为事件源**，即那个 button 元素） | 无 | `this.name` 为 **`undefined`**（button 没有 name 属性） |
| `on("click", handler, user)` | `user` | 无 | `this.name` 为 **`孙悟空`** |
| `on("click", handler, user, {delay:2000})` | `user` | `{delay:2000}` | **延迟 2 秒**后提示 `孙悟空` |

> [!note] 核心考点
> **`scope` 决定处理函数里的 `this` 是谁**；不传则 `this` = 事件源元素（DOM）。
> 这与 5.2.2 的 `Ext.onReady(fn, scope)`、5.2.3 的 `Ext.defer(fn, millis, scope, args)` 是**同一套 `scope` 语义**，全框架统一。
>
> [!warning] 原文笔误
> 小节标题写「执行范围和**附件**选项」——应为「**附加**选项」。

##### 5.6.3 使用 Ext.util.Observable 实现内部事件

> **`Ext.util.Observable` 是一个有用的基类。如果需要为自定义组件实现内部事件，可以通过继承 `Ext.util.Observable` 类来实现。**

**实现内部事件的 3 个步骤（必背）**

```
① 定义 Ext.util.Observable 的子类，并在该子类中定义多个事件
② 创建该子类的实例，该实例即可作为事件源使用，
   同样可以通过 addEventListener() 方法或 on() 方法绑定事件处理函数
③ 调用该子类实例的 fireEvent() 方法触发事件，
   该事件将触发该事件源上绑定的事件处理函数
```

```javascript
// 自定义Crazyit.User类，Ext.util.Observable的子类
Ext.define('Crazyit.User', {
	extend: 'Ext.util.Observable',
	constructor: function(config) {
		this.name = config.name;
		// 增加两个自定义事件
		this.addEvents({
			"fired": true,
			"quit": true
		});
		// 添加监听器
		this.listeners = config.listeners;
		// 回调父类的方法
		this.callParent(arguments);
	}
});
user = new Crazyit.User({
	name: "孙悟空",
	// 为fired事件绑定事件监听器
	listeners: {
		fired: function(evt) {
			alert(this.name+"的fired事件被触发");
		}
	}
});
// 为quit事件绑定事件监听器
user.on("quit", function(evt) {
	alert(this.name+"的quit事件被触发");
});
```

```html
<button onclick="user.fireEvent('quit');">触发quit事件</button>
<button onclick="user.fireEvent('fired');">触发fired事件</button>
```

> [!note] 核心考点：两种注册监听器 + 一种触发
> | 方式 | 代码 |
> |---|---|
> | **声明式**（构造时传 `listeners` 配置） | `new Crazyit.User({listeners: {fired: fn}})` |
> | **命令式**（事后 `.on()`） | `user.on("quit", fn)` |
> | **触发** | `user.fireEvent('事件名')` |
> | 声明事件名 | 构造器里 `this.addEvents({...})` |
> | 调父类构造 | **`this.callParent(arguments)`** —— ExtJS 版的 `super()` |
>
> → **这就是第 6 章所有 ExtJS 组件事件机制的基础**：Grid 的 `itemclick`、Form 的 `actioncomplete` 全靠 `Observable`。
> 与 jQuery 的 `$.Callbacks`（3.7）/ `Deferred`（3.9）是同一问题的不同解法：**ExtJS 走「事件源 + 事件名」，jQuery 走「回调列表 + Promise」**。
>
> [!warning] 原文笔误
> - 步骤 ③ 里写 **`Ext.util.Observale`** —— 应为 **`Ext.util.Observable`**（少了一个 `b`）。
> - HTML 注释「为 **quite** 事件绑定事件监听器」——应为 **`quit`**。

#### 5.7 实用工具类

> **ExtJS 在 `Ext.util` 命名空间下提供了工具类。**

##### 5.7.1 Ext.util.HashMap 与 Ext.util.MixedCollection

> **`Ext.util.HashMap` 类似 Java 的 Map 对象，key 不允许重复。**

```javascript
var map = new Ext.util.HashMap();
// 向Map中添加4个key-value对
map.add("java", 89);
map.add("Spring", 82);
map.add("ajax", 86);
map.add("Hibernate", 87);
// 判断是否包含某个key
document.writeln(map.containsKey("java")+"</br>");
// 判断是否包含某个value
document.writeln(map.contains(92)+"</br>");
// 判断该map中包含的key-value对
document.writeln(map.getCount()+"</br>");
// 删除指定key
map.remove("Spring");
document.writeln("Ajax的成绩是："+map.get("ajax")+"</br>");
// 遍历key-value对
map.each(function(key, value, length){
	document.writeln(key+"--->"+value+"</br>");
});
```

| 方法 | 作用 |
|---|---|
| `add(key, value)` | 添加 key-value 对 |
| `containsKey(key)` | 是否包含某个 **key** |
| `contains(value)` | 是否包含某个 **value** |
| `getCount()` | 返回 key-value 对的**数量** |
| `remove(key)` | 删除指定 key |
| `get(key)` | 取值 |
| `each(fn)` | 遍历，fn 形如 `function(key, value, length)` |

> [!note] `Ext.util.MixedCollection` 与 HashMap **功能类似，任选其一即可**（原文原话）。
>
> [!warning] 原文笔误
> 示例里 `map.contains(92)` —— **92 从未被 add 进 map**（加入的值是 89/82/86/87），因此必然返回 `false`。
> 疑为 `map.contains(89)` 之类的笔误。另外 `map.get("ajax")` 的注释写「**Ajax** 的成绩」，而 key 是小写 `"ajax"`。

##### 5.7.2 使用 Ext.util.Cookies 操作 Cookie

| 方法 | 说明 |
|---|---|
| `set(name, value, [expires], [path], [domain], [secure])` | 设置 Cookie。`name`/`value` 为名值；**`expires` 指定过期时间**；**`path` 指定路径，默认是 `/`**；`domain` 指定所属域；`secure` 指定是否安全 |
| `get(name)` | 获取 Cookie 的值 |
| `clear(name, [path])` | 清除指定 Cookie |

```html
<input type="text" id="myName"/></br>
<button onclick="Ext.util.Cookies.set('name', Ext.fly('myName').getValue(), new Date(2020,1,1));"/>添加Cookie</button>
<button onclick="alert(Ext.util.Cookies.get('name'));"/>访问Cookie</button>
<button onclick="Ext.util.Cookies.clear('name');"/>清除Cookie</button>
```

> [!note] 与第 2 章的关联
> 2.6.2 的**同源策略原文明确指出「同源策略还应用于 Cookie」**——Cookie 受同源限制。
> `Ext.util.Cookies` 只是对 `document.cookie` 的封装，**并未绕过同源策略** **同源策略**。
>
> [!warning] 原文笔误
> `set()` 的释义里写「**expire** 指定 cookie 的过期时间」——签名中是 **`expires`**，释义漏了 `s`。

##### 5.7.3 使用 Ext.util.DelayedTask 处理延时任务

> **`Ext.util.DelayedTask` 用于定义一个延迟任务。每创建一个 `Ext.util.DelayedTask` 对象，就代表一个延时任务；
> 当程序试图「延时执行」该任务时，调用 `Ext.util.DelayedTask` 的 `delay()` 方法即可。**

| 方法 | 说明 |
|---|---|
| `delay(delay, [newFn], [newScope], [newArgs])` | 指定**延迟 delay 毫秒**后执行任务。`newFn` 可选，用于**覆盖**创建时指定的函数；`newScope` 指定执行范围；`newArgs` 指定参数 |
| `cancel()` | **取消上一次设置的延时任务** |

```javascript
// 将指定任务包装成延时任务
var task = new Ext.util.DelayedTask(function() {
	alert("最开始包装的函数!");
});
// 指定延迟1秒执行
task.delay(1000);
// 指定延迟2秒执行，并使用新函数覆盖原有的函数
task.delay(2000, function() {
	alert("最新");
});
```

> [!warning] 核心考点（反直觉，必背）
> **「`Ext.util.DelayedTask` 并未使用队列管理延时任务，每次调用 `delay()` 方法就会取消前一次已经设置的延时任务。
> 因此上面两行代码实际只有最后一个 `delay` 起作用。」**
> → 它不是「排队执行两次」，而是 **「后一次覆盖前一次」**。最终只会 `alert("最新")`。
> 这正是**输入框实时搜索防抖（debounce）** 的实现原理：**连续输入时不断 `delay()`，只有最后一次生效。**
>
> [!warning] 原文笔误
> `delay()` 签名里 **`newArrgs`** 应为 **`newArgs`**；释义里写「`newArgs` 参数用于**执行**执行函数的参数」——应为「**指定**」。

##### 5.7.4 包装单击事件：Ext.util.ClickRepeater

> **它是一个能对任意元素包装的包装类，当用户按下鼠标时，被包装的元素就会激发 click 事件。**
> 除此之外它还有个作用：**当用户单击一次后，Ext JS 会自动按指定时间间隔不断激发「click」事件。**

```javascript
var cl = new Ext.util.ClickRepeater("bn", {
	delay:1000, // 指定开始重复触发click事件之前的延迟时间
	interval:4000, // 指定重复触发click事件之间的时间间隔
	stopDefault:true, // 停止该元素上的click事件的默认行为
	handler:function() {
		alert('单击了');
	},
	pressedCls: 'pressed'
});
// 系统每隔4s模拟一次click事件
```

| 选项 | 说明 |
|---|---|
| `delay` | 开始**重复触发之前**的延迟时间 |
| `interval` | **重复触发之间**的时间间隔 |
| `stopDefault` | **停止该元素上 click 事件的默认行为** |
| `handler` | 事件处理函数 |
| `pressedCls` | 按下时附加的 CSS class |

##### 5.7.5 使用 Ext.util.TaskRunner 与 Ext.TaskManager

> **`Ext.util.TaskRunner` 可以周期性执行某个任务，它与 `Ext.TaskManager` 功能基本类似。**

| 方法 | 说明 |
|---|---|
| `start(task)` | **开启** task 任务 |
| `stop(task)` | **停止**已存在的 task 任务 |
| `stopAll()` | 停止**所有**任务 |

**两者的唯一区别（原文）**

> **`Ext.util.TaskRunner` 启动任务时，需要先创建 `Ext.util.TaskRunner` 对象；
> 使用 `Ext.TaskManager` 启动任务时，直接调用 `Ext.TaskManager` 类的方法启动即可。**
> （即 `new Ext.util.TaskRunner().start(task)` ≡ `Ext.TaskManager.start(task)`）

**任务对象可指定的属性（6 个）**

| 属性 | 说明 |
|---|---|
| `run` | **指定该任务包装的函数**。每次调用该任务其实就是执行该函数 |
| `interval` | 指定**每隔多少毫秒**执行一次任务 |
| `args` | 可选。指定的**数组**用于作为调用函数的参数 |
| `scope` | 可选。指定**执行函数的范围** |
| `duration` | 可选。指定**执行函数持续时间，默认是不限时间** |
| `repeat` | 可选。可用于**指定任务的执行次数** |

```javascript
// 定义一个需要执行的任务
var task = {
	run: function() {
		for (var i=0 ; i<1000 ; i++) {
			Ext.DomHelper.overwrite("time", Ext.util.Format.date(new Date(), 'H时i分s秒'));
		}
	},
	// 指定每隔1秒执行一次
	interval: 1000,
	// 执行重复执行次数
	repeat: 2000
};
var runner = new Ext.util.TaskRunner();
// 启动任务
runner.start(task);
// 上面两行代码与下面完全相同
// 	Ext.TaskManager.start(task); 
```

> [!note] 三个「时间」类的对照（易混，必背）
> | 类 | 执行次数 | 多次调用的行为 |
> |---|---|---|
> | **`Ext.util.DelayedTask`** | **只执行一次** | 后一次 **取消** 前一次（**防抖**） |
> | **`Ext.util.TaskRunner` / `Ext.TaskManager`** | **周期性重复** | 可同时管理多个任务（有 `stop` / `stopAll`） |
> | **`Ext.util.ClickRepeater`** | 按住不放时**自动重复**触发 click | — |
> | `Ext.defer`（5.2.3） | 只执行一次 | 每次调用都是**独立的**延时 |
>
> [!warning] 原文笔误
> 「**他两**启动都需要传入一个 JavaScript 对象作为任务」——应为「**它们**」。

##### 5.7.6 使用 Ext.util.KeyMap 与 Ext.util.KeyNav 为元素处理按键事件

**构造函数**：`Ext.util.KeyMap(el, binding, [event])`

| 参数 | 说明 |
|---|---|
| `el` | 指定为**哪个元素**处理按键事件 |
| `binding` | 指定**按键处理的详细信息**（见下） |
| `event` | 指定为哪种按键事件进行处理，**默认是处理 `keydown` 事件** |

**`binding` 对象可指定的 7 个属性**

| 属性 | 说明 |
|---|---|
| `key` | 指定**单个按键的 keycode** 或**多个按键的 keycode 数组** |
| `shift` | 指定是否需要**同时按 Shift** 才激发 |
| `ctrl` | 指定是否需要**同时按 Ctrl** 才激发 |
| `alt` | 指定是否需要**同时按 Alt** 才激发 |
| `handler` | 指定事件处理函数 |
| `fn` | **`handler` 的别名** |
| `scope` | 指定事件处理函数的**执行范围** |
| `defaultEventAction` | 指定针对该事件的**默认动作**，可指定为 **`stopEvent`、`stopPropagation`、`preventDefault`** 这 3 个字符串 |

```javascript
Ext.onReady(function() {
	function handler() {
		alert('1');
	};
	// 为ID为a的元素绑定按键事件处理函数
	var keymap = new Ext.KeyMap("a", {
		key: 13, // 此处写为Ext.EventObject.ENTER也可以
		ctrl:true, //必须同时按下Ctrl键
		fn:handler
	});
	// 禁用该对象，按键事件就会失效
	//kemap.disable();
	// 再次调用keymap.enable()方法，即可启用该按键事件的处理函数
	keymap.enable();
});
```

> [!note] 核心考点
> - `key: 13` = **回车键**，也可以用 **`Ext.EventObject.ENTER`** 这个常量（可读性更好）。
> - `keymap.disable()` / `keymap.enable()` 可以**临时开关**按键响应。
> - 组合键用 `ctrl` / `shift` / `alt` 三个布尔值声明。
>
> [!warning] 原文不一致 / 笔误（显式标注）
> 1. 小节标题是 **`Ext.util.KeyMap`**，但示例代码里写的是 **`new Ext.KeyMap(...)`**（少了 `.util`）。**前后不一致。**
> 2. 注释 **`kemap.disable()`** —— 变量名应为 **`keymap`**（少了一个 `y`）。
> 3. 注释里 **「Crtl」** 出现两次 —— 应为 **「Ctrl」**。
> 4. 小节标题提到 **`Ext.util.KeyNav`**，但**正文与示例均未讲解 `KeyNav`**，语料缺失该类说明。

#### 5.8 拖放

**ExtJS 为拖放提供的 8 个类（必背清单）**

| 类 | 作用 |
|---|---|
| `Ext.dd.DD` | 将指定元素创建成**可拖放元素** |
| `Ext.dd.DDProxy` | 与 `DD` 类似；**移动时会额外生成一个方框**代表正在拖放的元素。**而 `DD` 创建的拖放元素在移动时直接显示正在移动的元素** |
| `Ext.dd.DragDropElement` | 代表**正在被拖放的元素**，一般无需直接创建 |
| `Ext.dd.DragSource` | 将指定元素创建成**可拖放元素（拖动源）** |
| `Ext.dd.DropTarget` | 将指定元素创建成**可放置拖动源的目标元素** |
| `Ext.dd.DDTarget` | **与 `DropTarget` 类似，性能好** |
| `Ext.dd.DragZone` | 将指定元素所包含的**一批子元素**创建成可拖动元素 |
| `Ext.dd.DropZone` | 将指定元素所包含的**一批子元素**创建成放置拖动源的目标元素 |

> [!note] 记忆法
> - **`DD` / `DDProxy`** = 单纯的「**可移动**」元素（拖到哪放哪）；
> - **`DragSource` + `DropTarget`/`DDTarget`** = **单个**拖动源 + 单个放置目标；
> - **`DragZone` + `DropZone`** = **批量**（把容器的一批子元素变成源/目标）。

##### 5.8.1 使用 Ext.dd.DD 和 Ext.dd.DDProxy 创建可拖放元素

**构造器**：`Ext.dd.DD(String id, String sGroup, Object config)`

| 参数 | 说明 |
|---|---|
| `id` | 要创建成可拖放元素的**元素 ID** |
| `sGroup` | 指定**拖放组** |
| `config` | 指定额外的**附加选项** |

```javascript
Ext.onReady(function() {
	//将target元素创建成可拖放元素，并将其加入组a
	new Ext.dd.DD('target', 'a');
});
```

**拖放组的作用（核心考点）**

> **通过「拖放组」限制节点按我们期望的方式行动。一个拖动源只能被拖动到同一个组的其他放置目标中。**
> 原文例子：**购物车分为「电子产品购物车」和「生活用品购物车」两个组**。

```mermaid
flowchart LR
    subgraph G1["拖放组 A"]
        S1["拖动源 A"] --> T1["放置目标 A"]
    end
    subgraph G2["拖放组 B"]
        S2["拖动源 B"] --> T2["放置目标 B"]
    end
    S1 -.->|"❌ 不能跨组"| T2
```

> [!warning] 原文笔误
> - 构造器释义里「`config` 用于指定额外的**附件**选项」——应为「**附加**」。
> - 示例 HTML 里 `style="backgroud:#afa;..."` —— **`backgroud` 应为 `background`**（第 3 次出现该笔误）。

##### 5.8.2 用 Ext.dd.DragSource 创建拖动源与用 Ext.dd.DropTarget 创建拖放目标

> **直接使用 `Ext.dd.DD` 或 `Ext.dd.DDProxy` 创建出来的拖放元素，本质上是一种可移动元素，用户将它拖动到哪里，它就放置在哪里。**
> 实际上，拖放操作包括两方面元素：
> **① 拖动源**：页面上可以被用户拖动的元素；**② 放目标**：可以接受拖动源的元素。
> **当用户在页面上拖动元素时，该元素只能被「放置」到对应的目标元素中；当用户「放下」拖动元素时，程序可以对拖动源的元素或数据进行处理**（比如将拖动源的元素或数据复制到放目标中）。

```javascript
Ext.onReady(function() {
	// 定义一个数组
	var arr = ['book', 'pad'];
	// 采用循环遍历数组
	Ext.Array.each(arr, function(ele, index){
		// 将ele元素创建成拖动源并指定该元素放入ele拖放组
		var proxy = new Ext.dd.DragSource(ele, {group:ele});
		// 将ele+'Target'元素创建成"放目标"
		var target = new Ext.dd.DDTarget(ele+'Target', ele);
		// 为拖放源的"放下"事件绑定事件处理函数
		proxy.afterDragDrop = function(target,e,id) {
			// 获取放下事件的目标元素
			var destEl = Ext.get(id);
			// 获取拖动的源元素
			var srcEl = proxy.getEl();
			// 复制srcEl元素
			var newEl = srcEl.cloneNode(true);
			// 将newEl元素添加到destEl元素的后面
			Ext.get(newEl).appendTo(destEl);
		};
	});
});
```

> [!note] 核心考点：购物车的实现套路
> 1. `new Ext.dd.DragSource(元素id, {group: 组名})` → 拖动源；
> 2. `new Ext.dd.DDTarget(目标id, 组名)` → 放置目标（**用 `DDTarget` 而非 `DropTarget`，原文说它性能好**）；
> 3. 重写 **`proxy.afterDragDrop = function(target, e, id)`** → 放下时的处理；
> 4. 处理动作：`Ext.get(id)` 取目标 → `proxy.getEl()` 取源 → **`cloneNode(true)` 深拷贝** → `appendTo(destEl)`。
> → 注意是**复制**不是移动：源图还在原位，目标里多了一份副本。这正是「加入购物车」的语义。
>
> [!warning] 原文笔误
> 注释「为拖放源的『**方下**』事件绑定事件处理函数」——应为「**放下**」（后文 5.8.3 同样出现「方下」）。

##### 5.8.3 用 Ext.dd.DragZone 创建拖动源与用 Ext.dd.DropZone 创建放目标

> **它们用于批量创建拖动源与拖放目标。**

**`Ext.dd.DragZone` 的额外选项**

| 选项 | 说明 |
|---|---|
| `getDragData` | 指定一个函数，**该函数的返回值将作为可拖动元素携带的数据** |
| `getRepairXY` | 指定一个函数，**该函数返回的 X、Y 坐标将指定元素拖动失败时恢复到的位置** |

**`Ext.dd.DropZone` 的额外选项**

| 选项 | 说明 |
|---|---|
| `getTargetFromEvent` | 指定一个函数，**该函数返回的元素将作为可「放目标」对象** |
| `onNodeEnter` | 当「拖动源」对象**进入**「放目标」对象时激发 |
| `onNodeOut` | 当「拖动源」对象**离开**「放目标」对象时激发 |
| `onNodeOver` | 当「拖动源」对象在「放目标」对象上**移动**时激发 |
| `onNodeDrop` | 当「拖动源」对象在「放目标」对象上**「放下」元素**时激发 |

```javascript
// 创建、并执行创建拖动的函数
(function(){
	// 获取需要创建"拖动源"的元素
	source = Ext.get('source');
	// 将source元素的子元素创建成拖放源
	source.dragZone = Ext.create('Ext.dd.DragZone',source, {
		// 函数返回值作为"拖动源"携带的数据
		getDragData: function(e) {
			var sourceEl = e.getTarget();
			// 如果sourceEl元素存在
			if (sourceEl) {
				// 复制
				var d = sourceEl.cloneNode(true);
				// 生成一个新ID，作为d元素ID
				d.id = Ext.id();
				return source.dragData = {
					sourceEl: sourceEl,
					repairXY: Ext.fly(sourceEl).getXY(),
					ddel: d, // 指定拖动时的元素
					myData: {name: sourceEl} //指定拖动源携带的数据
				};
			}
			// 如果sourceEl元素不存在，则将dragData添加到source对象中
			return source.dragData = {
					repairXY: Ext.fly(sourceEl).getXY()
			}
		},
		getRepairXY: function() {
			return v.dragData.repairXY;
		}
	});
})();
// 创建、并执行创建"放目标"的函数
(function() {
	// 获取需要创建"放目标"的元素
	target = Ext.fly('target');
	target.dropZone = Ext.create('Ext.dd.DropZone', target, {
		// 通过事件获取可以作为放的目标
		getTargetFromEvent: function(e) {
			// 指定只有td元素才能作为"放目标"
			return e.getTarget('td');
		},
		//将用户"放下"拖动元素时激发该函数
		onNodeDrop: function(target, dd, e, data) {
			// 复制data.myData对应的节点
			var newEl = data.myData.name.cloneNode(true);
			// 将复制出来的newEl节点添加到target节点后
			Ext.get(newEl).appendTo(Ext.get(target));
			return true;
		}
	});
})();
```

> [!note] 核心考点：`DragZone`/`DropZone` 与 `DragSource`/`DropTarget` 的区别
> | 对比 | `DragSource` / `DropTarget` | `DragZone` / `DropZone` |
> |---|---|---|
> | 创建方式 | `new Ext.dd.DragSource(id, {group})` | **`Ext.create('Ext.dd.DragZone', el, {...})`** |
> | 粒度 | **一个元素 = 一个源** | **一个容器，其一批子元素都成为源** |
> | 数据处理 | 在 `afterDragDrop` 里自己取元素 | 用 **`getDragData` 返回携带的数据对象**，`onNodeDrop(data)` 直接拿到 |
> | 目标筛选 | 靠 **拖放组** | 靠 **`getTargetFromEvent` 返回目标元素**（上例：`e.getTarget('td')` 限定只有 `td` 能接） |
> | 失败恢复 | — | **`getRepairXY`** 指定拖动失败时飞回的坐标 |
>
> [!warning] 原文代码问题（显式标注）
> 1. **`getRepairXY: function() { return v.dragData.repairXY; }`** —— 变量 **`v` 未定义**（应为 `source`）。照抄会抛 `v is not defined`。
> 2. **`source`、`target` 均未用 `var` 声明**（隐式全局）。
> 3. `getDragData` 的 else 分支里，`sourceEl` 若为 `null`，`Ext.fly(sourceEl).getXY()` 会出错。
> 4. 原文有一大段被 `/* */` 注释掉的示例（`(function(){alert('1');})();`），属演示「创建函数并调用」的写法残留。

#### 5.9 Ajax 支持

> [!note] 三个要点（原文开篇）
> 1. **ExtJS 许多 UI 组件都自带了 Ajax 的支持。**
> 2. ExtJS 提供了一个 **`Ext.data.Connection` 类**，该工具类用于提供简单的 Ajax 支持。
> 3. **ExtJS 又为该类提供了一个单例对象：`Ext.Ajax`**，因此**实际开发时总会通过 `Ext.Ajax` 对象来提交异步请求**。

**`Ext.Ajax` 的两个方法**

| 方法 | 说明 |
|---|---|
| `request(Object options)` | **采用 `XMLHttpRequest` 对象来发送 Ajax 请求** |
| `upload(form, url, params, options)` | **采用隐藏 `<iframe/>` 元素向 url 提交 form 表单**。`params` 用于增加额外的请求参数 |

> [!note] 核心考点：为什么要有 `upload()`（用 iframe 而不是 XHR）
> 原文：**「第二个方法主要用于上传文件，因为采用 `XMLHttpRequest` 很难异步上传文件。」**
> → 在 `FormData` / XHR2 普及之前，**`<iframe>` + `multipart/form-data` 同步提交**是唯一能做到「页面不跳转地上传文件」的方案。
> 这也是 **`isUpload: true`** 选项存在的理由（见下）。

**`request()` 的 options 全部选项（13 个，必背）**

| 选项 | 说明 |
|---|---|
| `url` | 发送请求的 **URL 地址** |
| `params` | 请求参数，**通常是一个 JavaScript 对象**：**对象属性 = 请求参数名，属性值 = 请求参数值** |
| `method` | 发送请求的方式，**要么 `GET`，要么 `POST`** |
| `callback` | 指定**服务器响应的回调函数** |
| `success` | 指定**服务器响应成功**的回调函数 |
| `failure` | 指定**服务器响应失败**的回调函数 |
| `timeout` | 指定**请求超时的时长，默认 30000，即 30 秒** |
| `form` | 要么是代表表单的 `Ext.dom.Element` 对象，要么是 HTML 表单，**要么是 HTML 表单的 ID**。指定该选项表明**以该表单的表单域为请求参数** |
| `isUpload` | 为 true 表示要上传文件。**只有当指定 `form` 选项时，该选项设为 true 才有效**。实际上，**当 `<form/>` 元素的 `enctype` 配置为 `multipart/form-data` 时，该选项默认为 true**。如果为 true，**`request` 方法不采用 `XMLHttpRequest` 方式发送异步请求，而是用隐藏 `<iframe/>` 来提交同步请求** |
| `headers` | 为请求**增加额外的请求头** |
| `xmlData` | 指定**发送 XML 文档**作为请求参数。**如果指定了该选项，将会覆盖 `params` 选项指定的请求参数** |
| `jsonData` | 指定一个 **JSON 对象或 JSON 字符串**作为请求参数。**如果指定了该选项，将会覆盖 `params` 选项指定的请求参数** |
| `disableCaching` | 设为 true 将**禁止浏览器缓存数据作为响应** |
| `withCredentials` | 设为 true 将会为 `XMLHttpRequest` 对象增加 **`withCredentials` 属性** |

```javascript
Ext.onReady(function() {
	Ext.fly("load").on("click", function() {
		Ext.Ajax.request({
			url:'/pro', // 向该URL发送Ajax请求
			method: 'POST',
			form: 'userForm',
	/* 		params: { // 指定请求参数
				user: Ext.fly('user').getValue();
				books: Ext.fly('books').getValue();
			}, */
			// 
			success: function(response) {
				Ext.DomHelper.overwrite('show', response.responseText);
			}
		});
	});
});
```

> [!note] 三方 Ajax API 对照（全书收口表，必背）
> | 项 | 原生（第 2 章） | jQuery（3.8.3） | ExtJS（5.9） |
> |---|---|---|---|
> | 入口 | `xhr.open()/send()` | `$.ajax({...})` | **`Ext.Ajax.request({...})`** |
> | 载体 | `XMLHttpRequest` | `XMLHttpRequest` | **`Ext.data.Connection` 的单例 `Ext.Ajax`** |
> | URL | `open(m, url, async)` 第 2 参 | `url` | `url` |
> | 方法 | `open("POST",...)` | `type`（默认 GET） | **`method`（GET 或 POST）** |
> | 参数 | `send("id="+id)` | `data` | **`params`（对象）/ `form`（表单）/ `xmlData` / `jsonData`** |
> | 成功 | `onreadystatechange` 判 4/200 | `success` | **`success`** |
> | 失败 | `else` 分支 | `error` | **`failure`** |
> | 无论成败 | `complete`（success/error 之后） | `complete` | **`callback`** |
> | 超时 | 无（需 `abort()` 自己实现） | `timeout` | **`timeout`（默认 30000ms = 30 秒）** |
> | 加请求头 | `setRequestHeader()` | `beforeSend(xhr)` / `headers` | **`headers`** |
> | 防缓存 | 手工加随机参数 | `cache: false` | **`disableCaching: true`** |
> | 文件上传 | 无（很难） | 无（需插件/FormData） | **`upload()` 或 `isUpload:true`（隐藏 iframe）** |
> | 跨域凭证 | — | `xhrFields` | **`withCredentials: true`** |
>
> [!note] 核心考点：`Ext.Ajax` 的响应对象
> 回调签名是 `success: function(response)`，响应文本通过 **`response.responseText`** 取到
> （示例中 `Ext.DomHelper.overwrite('show', response.responseText)`）。
> **注意不是 `response.text` 也不是直接 `response`**——这与原生 `xhr.responseText`（第 2 章 2.4.2）同名，好记。
>
> [!warning] 原文代码问题（显式标注）
> 被注释掉的 `params` 示例里写的是 `books: Ext.fly('books').getValue();`，
> 但**表单里 `<select>` 的 name 是 `book`（单数）**——**`'books'` 应为 `'book'`**（同第 3 章 3.8.2 的同类错误）。
> 另：对象字面量里用了**分号 `;` 分隔属性**（应为逗号 `,`），照抄会语法错误（该段已被注释掉，仅为示意）。
>
> [!warning] 原文笔误
> `withCredentials` 释义里写「为 **`XMLHttpRqeust`** 对象增加 `withCredentials` 属性」——
> **`XMLHttpRqeust` 应为 `XMLHttpRequest`**（本书第 2 章 2.5、2.6 已多次出现该拼写错误）。

> [!info] 建议复习原书图表：第 5 章 - ExtJS 类系统与组件体系图 / Ext.Ajax 请求流程图
> 一句话概括：该图展示 `Ext.Ajax`（`Ext.data.Connection` 的单例）如何把「配置对象 → XHR 请求 → 响应回调」串起来；
> 核心结论是 **ExtJS 把 Ajax 请求抽象成「一个单例 + 一个 options 配置对象」，组件（Grid/Form/Store）内部都复用它**——所以学会 `Ext.Ajax.request` 就等于学会了第 6 章所有组件的数据加载机制。
> （语料为纯文本抽取，图号未保留。）

> [!question] 自测（第 5 章）
> 1. ExtJS 由哪两部分组成？各自解决什么问题？
> 2. `bootstrap.js` 在什么条件下会导入 `ext-all-dev.js`？（3 条）
> 3. `Ext.apply` 与 `Ext.applyIf` 的区别？三参数形式下 `config` 与 `defaults` 谁优先？
> 4. `Ext.define` 的 `data` 对象里 `config`、`extend`、`statics`、`inheritableStatics`、`requires`、`singleton` 各是什么作用？
> 5. `config` 里声明的属性，ExtJS 会自动做什么？构造器里必须调用什么？
> 6. `Ext.get()` 与 `Ext.fly()` 的区别？底层用了什么设计模式？为什么 `fly` 的结果不能缓存？
> 7. `Ext.query()` 与 `Ext.select()` 返回值分别是什么？推荐哪个？
> 8. `Ext.dom.Element.DISPLAY` 与 `VISIBILITY` 两种隐藏模式的行为差异？
> 9. `show()/hide()` 与 `setVisible(true/false)` 为什么必须配对使用？
> 10. `Ext.fx.Anim` 与 `Ext.fx.Animator` 的分工？`alternate` 选项解决什么问题？
> 11. `Ext.EventManager.stopEvent()` 等价于哪两个方法的组合？
> 12. 事件处理函数不指定 `scope` 时，`this` 是谁？
> 13. 用 `Ext.util.Observable` 实现内部事件的三步是什么？如何触发？
> 14. `Ext.util.DelayedTask` 连续调用两次 `delay()` 会发生什么？这对应什么实用场景？
> 15. `DelayedTask` / `TaskRunner` / `ClickRepeater` 三者的执行次数与区别？
> 16. 拖放组的作用是什么？`DragSource`/`DropTarget` 与 `DragZone`/`DropZone` 的粒度区别？
> 17. `Ext.Ajax.request` 中 `params`、`xmlData`、`jsonData` 同时指定时谁覆盖谁？
> 18. `isUpload: true` 时 `request` 会改用什么机制？为什么？默认超时是多少？

### 第 6 章 ExtJS 界面组件详解

> [!abstract] 本章主线
> 第 5 章讲的是 ExtJS 的「内核」（类系统、DOM 操作、事件机制、Ajax），本章讲的是「外壳」——**界面组件体系**。主线是：**组件继承树（Component → Container → Panel → Window / TabPanel）→ 布局（决定子组件怎么摆）→ 具体控件（菜单 / 按钮 / 进度条 / 表单域）→ 数据中心（Model / Proxy / Store）→ 两大重量级视图（Grid 与 Tree）**。学 ExtJS UI 的关键，是把「配置对象 + `xtype` + `layout` + `items` 嵌套」这套**声明式写法**，与第 5 章的 `Ext.define` / `Ext.create` / `Ext.onReady` 串成一条线。

> [!tip] 复习顺序建议
> 先记「容器—布局」这对搭档（组件永远装在容器里，容器永远要指定 `layout`），再记各控件本身。`Ext.grid.Panel` 和 `Ext.tree.Panel` 放最后，因为它们的难点不在组件本身，而在背后的数据源四件套：`Model` + `Proxy` + `Reader` + `Store`。

#### 6.1 容器、面板和窗口

##### 6.1.1 组件体系的两个总前提

1. **所有 UI 组件都继承了 `Ext.Component`**。`Ext.Component` 有一个重要子类 `Ext.container.Container`，它代表可以装其他组件的容器，其他 UI 组件都需要装在 `Ext.container.Container` 中。
2. **所有 UI 组件都需要 CSS 样式**。ExtJS 所需的 CSS 样式位于 `resources\css` 目录下，导入该目录下的 `ext-all.css`、`ext-all-access.css`、`ext-all-gray.css` 的任意一个即可，它们分别代表 UI 组件的 3 种风格。如果需要 UI 组件显示中文，还需要导入 `locale` 目录下的 `ext-lang-zh_CH.js`，并将 HTML 页面设置为 **utf-8** 字符集。

```mermaid
graph TD
    A[Ext.Component 组件基类] --> B[Ext.container.Container 容器]
    B --> C[Ext.panel.Panel 面板]
    C --> D[Ext.tab.Panel 标签面板]
    C --> E[Ext.window.Window 窗口]
    C --> F[Ext.form.Panel 表单]
    C --> G[Ext.grid.Panel 表格]
    C --> H[Ext.tree.Panel 树]
    B --> I[Ext.container.Viewport 视口]
    B --> J[Ext.toolbar.Toolbar 工具条]
    B --> K[Ext.container.ButtonGroup 按钮组]
    A --> L[Ext.button.Button 按钮]
    A --> M[Ext.form.field.* 表单域]
```

> [!warning] 原文笔误：语言包文件名前后不一致
> 正文写 `ext-lang-zh_CH.js`，而 6.1.2 的示例代码中导入的是 `ext-lang-zh_CN.js`。按 ExtJS 官方发行包，正确文件名是 **`ext-lang-zh_CN.js`**（`_CN` 才是国家代码）。照正文抄会 404，组件依旧显示英文。

> [!note] 复用第 5 章的两个约定
> ① 页面入口一律写在 `Ext.onReady(function(){...})` 里（见 5.2.2）；② 组件既可以用**类名**（`Ext.create('Ext.panel.Panel', {...})`）标识，也可以用 **`xtype`**（`{xtype:'panel'}`）标识，后者是 ExtJS 声明式嵌套的基础。

##### 6.1.2 使用 Ext.Component

1. `Ext.Component` 是最普通、没有额外附加行为的组件，该组件原本是「一无所有」的区域。**如果开发者需要在一块"空白区域"上定制自己的内容，才考虑使用 `Ext.Component`**，否则应该使用其他组件。
2. 示例：

```html
<body>
<script type="text/javascript" src="bootstrap.js"></script>
<script type="text/javascript">
	var comp = Ext.create('Ext.Component', {
		html:'疯狂<b>java</b>',
		width: 300, 
		height: 200,
		padding: 20, // 内补丁距离
		shadow: true,
		resizable: true,
		style: {
			color: '#f66',
			backgroundColor:'#afa'
		},
		renderTo: Ext.getBody() // 追加到<body/>元素中
	});
	// 将组件定位到页面中间
	comp.center();
</script>
</body>
```

> [!warning] 原文笔误与易错点
> ① 注释「内补丁距离」应为「**内边距**（padding）」；② `renderTo: Ext.getBody()` 是最常见的挂载方式，等价于把它塞进 `<body>`；若省略，组件只创建不渲染，必须手动调用 `render()`。③ `resizable: true` 的背后就是 6.2.3 的 `Ext.resizer.Resizer`。

> [!note] 每个组件都能用 xtype 代替类名
> 文中强调：**不同的 UI 组件除了可以直接使用它们的类名外，还可以使用 `xtype` 作为标识**。记住常用 xtype：`component` / `container` / `panel` / `tabpanel` / `window` / `button` / `splitbutton` / `cycle` / `textfield` / `datefield` / `toolbar` / `splitter` / `menuseparator` / `menucheckitem`。

##### 6.1.3 使用 Ext.container.Container 创建容器

1. `Ext.container.Container` 有一个抽象父类 `Ext.container.AbstractContainer`，但通常不会直接使用这个抽象父类。`Ext.container.Container` 代表一个空白的容器，**如果开发者需要先将多个组件"组合"在一起，再将它们放到页面上显示出来**，就可以考虑使用 Container。
2. 示例：

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<link href="ext-all.css" rel="stylesheet" type="text/css"/>
<script type="text/javascript" src="bootstrap.js"></script>
<script type="text/javascript" src="ext-lang-zh_CN.js"></script>
</head>
<body>
<script type="text/javascript">
	Ext.onReady(function() {
		// 创建容器对象
		var con = Ext.create('Ext.container.Container',{
			// 指定布局方式
			layout: {
				type: 'vbox',
				align: 'center'
			},
			width: 300,
			height: 160,
			renderTo: Ext.getBody(), 
			style: {
				border: '1px solid black',
				backgroundColor: '#afa'
			},
			// 指定对该容器中添加项进行默认设置
			defaults: {
				labelWidth: 120,
				flex: 1 // 控制包含的组件缩放时所占的比例
			},
			// 指定该容器包含的组件
			items: [
				{
					xtype: 'datefield',
					name: 'startDate',
					fieldLabel: '开始日期'
				},
				{
					xtype: 'datefield',
					name: 'endDate',
					fieldLabel: '结束日期'
				},				
			]
		});
	});
</script>
</body>
</html>
```

> [!note] 容器的三个核心配置项（贯穿全章）
> | 配置项 | 作用 | 本例取值 |
> |---|---|---|
> | `layout` | 决定子组件如何排列 | `{type:'vbox', align:'center'}` |
> | `defaults` | 对所有子组件生效的默认配置，避免在 `items` 里重复写 | `{labelWidth:120, flex:1}` |
> | `items` | 子组件数组，元素可以是配置对象（带 `xtype`）或已创建的对象 | 两个 `datefield` |

> [!warning] `Ext.container` 的定位
> `Ext.container.Container` 是**没有任何附加行为的容器**，除了盛放其他组件之外，并不提供额外的"装饰"功能。如果需要更强大的容器（带标题、工具按钮、工具条），则考虑使用 `Ext.panel.Panel`。

##### 6.1.4 使用 Ext.panel.Panel 创建面板

1. `Ext.panel.Panel` 继承了 `Ext.container.Container`，功能更丰富：可添加标题、工具等。由于是继承关系，`Ext.panel.Panel` 的配置选项与 Container 都是相似的。
2. 示例：

```javascript
Ext.onReady(function() {
	// 创建Ext.panel.Panel对象
	var con = Ext.create('Ext.panel.Panel', {
		// 指定布局方式
		layout: {
			align: 'center'
		},
		title: '查询图书',
		height: 280,
		renderTo: Ext.getBody(),
		// 指定对该容器中所有添加项进行的默认设置
		defaults: {
			style: {
				padding: '5px',
			},
			bodyPadding: 5
		},
		// 为该Panel设置工具按钮，无需指定xtype，默认就是tool值，即工具栏
		tools: [
			{
				// 指定刷新工具按钮
				type: 'refresh',
				// 工具提示
				tooltip: '刷新页面',
				// 单击该工具按钮的事件处理函数
				handler: function(event, toolEl, panel) {
					alert('用户数据');
				}
			},
			{
				type: 'save',
				tooltip: '保存数据',
				handler: function(event, toolEl, panel) {
					alert('保存数据');
				}
			}
		],
		items: [
			// 没有指定xtype，默认是panel，表明嵌套一个panel
			{
				title: '出版社信息',
				height: 120,
				items: [{
					fieldLabel: '输入出版社',
					xtype: 'textfield'
				}],
				flex: 2
			},
			{
				title: '作者信息',
				height: 120,
				items: [{
					fieldLabel: '输入作者',
					xtype: 'textfield'
				}],
				flex: 2
			}	    
		]
	});
});
```

3. 为 `Ext.panel.Panel` 添加工具栏时，**每个工具栏按钮都是一个 `Ext.panel.Tool` 对象**，该对象的 `xtype` 是 `tool`（无需指定，默认 `tool`）。`Ext.panel.Tool` 的 `type` 属性主要用于控制工具栏的图标。

> [!warning] 语料缺失：`Ext.panel.Tool` 的 type 取值表未抽取出来
> 原文在此处是「它支持如下属性：」后接一张图片 / 表格，文本抽取时丢失。可确定使用的有 `refresh`、`save`；ExtJS 4 官方还提供 `close` / `minimize` / `maximize` / `restore` / `toggle` / `gear` / `pin` / `unpin` / `help` / `search` / `print` / `prev` / `next` / `left` / `right` / `up` / `down` / `expand` / `collapse` 等。**复习时请以原书该表为准。**

> [!note] `tools` 的 handler 签名
> `handler: function(event, toolEl, panel)` —— 依次是**事件对象**、**工具按钮的 DOM 元素**、**所属的 Panel**。想要刷新面板内容时，第三个参数 `panel` 最常用。

##### 6.1.5 使用 Ext.toolbar.ToolBar 添加工具条

1. `Ext.panel.Panel` 与 `Ext.container.Container` 相比，另一个额外的附加功能就是**可以添加工具条**。为 `Ext.panel.Panel` 添加工具条有两种方式：
   - ① 直接使用 `tbar`、`bbar` / `fbar`、`lbar`、`rbar` 选项在上、下、左、右工具条中添加工具项；
   - ② 使用 `dockedItems` 选项来添加工具条。
2. 示例（上 / 下 / 左 / 右各 2 个按钮）：

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		renderTo: Ext.getBody(),
		title: '查询图书',
		height: 120,
		// 直接通过html指定该panel显示的内容，不指定items属性
		html: '疯狂java',
		// 为该panel设置工具按钮
		// 无须指定xtype属性，默认就是tool值，即工具按钮
		tools: [{
			type: 'save',
			tooltip: '保存数据',
			handler: function(event, toolEl, panel) {
				alert('用户保存数据');
			}
		}],
		tbar: [
		   {xtype:'button', text:'顶部按钮1'},
		   {xtype:'button', text:'顶部按钮2'}
		],
		bbar: [
		   {xtype:'button', text:'底部按钮1'},
		   {xtype:'button', text:'底部按钮2'}			       
		],
		lbar: [
		   {xtype:'button', text:'左边按钮1'},
		   {xtype:'button', text:'左边按钮2'}				       
		],
		rbar: [
		   {xtype:'button', text:'右边按钮1'},
		   {xtype:'button', text:'右边按钮2'}				       
		]		
	})
});
```

3. 通过 `tbar`、`bbar`、`lbar`、`rbar` 选项添加的工具条**都是 `Ext.toolbar.Toolbar` 实例**。如果需要创建复杂的工具条，比如 `Ext.toolbar.Paging`（分页工具条），**则必须使用 `dockedItems` 选项**进行添加：

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		renderTo: Ext.getBody(),
		title: '查询图书',
		height: 120,
		html: '疯狂java',
		tools: [{
			type: 'save',
			tooltip: '保存数据',
			handler: function(event, toolEl, panel) {
				alert('用户保存数据');
			}
		}],
		// dockedItems定义了工具条，并为该工具条添加了多个分隔符和空白分隔符
		dockedItems: [
		   {
			   xtype:'toolbar',
			   dock:'bottom',
			   items:[
				 {
					 text:'按钮一'
				 },
				 ' ', // 使用空格添加空白分隔符
				 '-', // 使用中划线添加分隔符
				 '普通文本', // 直接使用字符串添加文本项
				 {xtype:'tbspacer'}, // 空白分隔符,
				 '合计信息',
				 {xtype: 'tbseparator'}, // 添加分隔符
				 {xtype: 'tbfill'}, // 添加填充符
				 {
					 text: '按钮二'
				 }
			   ]
		   }
		]		
	})
});
```

> [!note] 工具条里 4 种「特殊字符串 / xtype」
> | 写法 | 含义 | 等价 xtype |
> |---|---|---|
> | `' '`（空格） | 空白分隔符 | `tbspacer` |
> | `'-'`（中划线） | 分隔符（一条竖线） | `tbseparator` |
> | 普通字符串 | 文本项 | `tbtext` |
> | `{xtype:'tbfill'}` | 填充符，把后面的项推到另一侧（常用于按钮居中） | — |

> [!tip] 「前后各一个 tbfill」= 居中
> 在 `bbar` 里写 `[{xtype:'tbfill'}, 按钮, {xtype:'tbfill'}]`，按钮就会水平居中——这是 ExtJS 里最常用的居中技巧，6.1.6、6.2.2 都会再见。

4. 与工具条相关的类：

| 类 | 说明 |
|---|---|
| `Ext.toolbar.Toolbar` | 工具条。它是其他工具按钮的容器，**因此也继承了 `Ext.container.Container`** |
| `Ext.toolbar.Paging` | 分页工具条，`Ext.toolbar.Toolbar` 的子类（Grid 分页必用，见 6.8） |
| `Ext.toolbar.Fill` | 工具条上的填充区域（`tbfill`） |
| `Ext.toolbar.Separator` | 工具条上的分隔符，相当于直接使用字符串 `"-"` |
| `Ext.toolbar.Spacer` | 工具条上的空白分隔符，相当于直接使用字符串 `" "` |
| `Ext.toolbar.TextItem` | 工具条上的文字项 |

> [!warning] 原文笔误 / 表述问题
> ① 本节出现了**两个编号「2、」**（第二个应为「3、」）；② `dockedItems` 数组中添加**两个** `{xtype:'toolbar', dock:'bottom', ...}` 对象，会生成**两个**工具条（原文明确说明）；③ 原文写「`Ext.toolbar.Spacer`：相当于直接使用字符串 `""`」，与示例中「`' '` 使用空格添加空白分隔符」矛盾——按示例应为**空格字符串**。

##### 6.1.6 使用 Ext.tab.Panel 创建 Tab 面板

1. `Ext.tab.Panel` 是 `Ext.panel.Panel` 的子类，本质上还是面板，同样可以包括面板标题（**被自动删除**）、主体与工具条。与 `Ext.panel.Panel` 不同的是，这种标签面板**可同时容纳多个标签页**。
2. 与 Tab 面板相关的类：

| 类 | 说明 |
|---|---|
| `Ext.tab.Panel` | 代表 Tab 面板，是所有 Tab 页的容器 |
| `Ext.tab.Tab` | 代表单独的 Tab 页。创建 `Ext.tab.Panel` 时可指定生成多个 tab 页，也可调用 `Ext.tab.Panel` 的 `add()` 添加、`remove()` 删除 |
| `Ext.tab.Bar` | 代表 Tab 面板上方的按钮条。**开发者无须面向该类编程**，创建 `Ext.tab.Panel` 时 ExtJS 会自动创建 `Ext.tab.Bar` 对象；它会自动删除由 `Ext.panel.PanelHeader` 生成的标题，即 **`Ext.tab.Panel` 生成的面板是没有标题的** |

```javascript
Ext.onReady(function() {
	// 创建Ext.tab.Panel对象
	var tabPanel = Ext.create('Ext.tab.Panel', {
		renderTo: Ext.getBody(),
		height: 200,
		items: [{
			title: '默认的tab页',
			html: '默认tab页面的内容'
		}],
		bbar:[
		  // 前后添加填充区域，保证按钮处于中间
		  {xtype: 'tbfill'},
		  {
			  xtype:'button',
			  text:'添加',
			  // 为"添加"按钮绑定事件处理函数
			  listeners: {
				  click: function() {
					  // 添加tab页
					  var tab = tabPanel.add({
						 title: '新增的Tab',
						 html: '添加时间：'+Ext.util.Format.date(new Date(), 'H 时 i 分 s 秒'),
						 closable: true // 允许关闭
					  });
				  }
			  }
		  },
		  {
			  xtype:'button',
			  // 为"关闭"按钮绑定事件处理函数
			  text:'关闭',
			  listeners: {
				  click: function() {
					  // 删除当前处于激活的tab页
					  tabPanel.remove(tabPanel.getActiveTab());
				  }
			  }
		  },
		  {xtype: 'tbfill'}
		]
	});
});
```

> [!note] Tab 面板动态操作的三个 API
> `add(config)` 增加一页、`remove(tab)` 删除指定页、`getActiveTab()` 取当前激活页。配合 `closable: true` 才能在页签上出现 ×。

##### 6.1.7 使用 Ext.container.Viewport 整体布局

1. `Ext.container.Viewport` 是一个布局容器，它**会自动把自己输出到 HTML 页面的 `<body/>` 元素中**，并且在页面上分出上、下、左、右、中 5 个区域（使用 `region:`），页面可以分别在这 5 个区域添加内容。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.container.Viewport', {
		layout: 'border',
		items: [{
			// 不指定xtype，默认是Ext.panel.Panel
			region: 'north', // 上
			html: '<h1 class="x-panel-header">Page Title</h1>',
			autoHeight: true,
			border: false,
			margins: '0 0 5 0'
		}, {
			region: 'west', // 左
			collapsible: true,
			title: 'Navigation',
			width: 150
		}, {
			region: 'south', // 下
			title: 'South Panel',
			collapsible: true,
			html: 'Information goes here',
			split: true,
			height: 100,
			minHeight: 100
		}, {
			region: 'east', // 右
			title: 'East Panel',
			collapsible: true,
			split: true,
			width: 150
		}, {
			region: 'center',
			xtype: 'tabpanel',  // 中
			activeTab: 0,    
			items: {
				title: 'Default Tab',
				html: 'The first tab\'s content. Others may be added dynamically'
			}
		}]
	});

});
```

> [!note] Viewport 与 border 布局是天生一对
> | region | 位置 | 本例关键配置 |
> |---|---|---|
> | `north` | 上 | `autoHeight: true`、`border: false`、`margins` |
> | `south` | 下 | `split: true`（可拖动分隔条）、`minHeight: 100` |
> | `west` | 左 | `collapsible: true`、`width: 150` |
> | `east` | 右 | `collapsible: true` + `split: true` |
> | `center` | 中 | **必须存在**，无需指定宽高，自动占据剩余空间 |

> [!warning] 常见坑
> ① `margins: '0 0 5 0'` 的顺序是**上 右 下 左**（同 CSS）；② Viewport 会自动挂到 `<body>`，**不要再写 `renderTo`**；③ 一个页面通常只能有一个 Viewport。

##### 6.1.8 使用 Ext.window.Window 创建窗口

1. `Ext.window.Window` 继承 `Ext.panel.Panel`，它也是一个容器。与 `Ext.panel.Panel` 不同的是，它**代表一个可独立存在的窗口，因此无需放入其他组件**。它与 Panel 生成的结构大体一致，同样包括窗口标题、窗口工具按钮、窗口主体和工具条等。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.window.Window', {
		titile: '查询图书',
		width: 400, 
		height: 200,
		// 直接通过html制定该panel主体显示内容，不指定items属性
		html: 'java',
		tools: [
			{
				type:'save',
				tooltip: '保存',
				handler: function(event, toolEl, panel) {
					alert('保存');
				}
			}
		],
		dockedItems: [{
			xtype:'toolbar',
			dock: 'bottom',
			items: [
				{xtype:'tbfill'},
				{
					text: '按钮一'
				},
				' ','-',
				{
					text: '按钮二'
				},
				{xtype:'tbfill'}
			]
		}]
	}).show(); // 显示窗口
});
```

> [!warning] 原文笔误（必须记住，否则窗口无标题）
> ① `titile` 应为 **`title`**；② 注释「通过 html **制定**」应为「指定」。由于 `titile` 拼错，窗口标题不会显示——这是全章最典型的笔误。

> [!tip] Window 默认不显示
> `Ext.create('Ext.window.Window', {...})` 之后**必须调用 `.show()`**，否则窗口只创建不显示（Panel 则靠 `renderTo` 直接渲染）。

##### 6.1.9 使用 Ext.window.MessageBox 创建对话框

1. `Ext.window.MessageBox` 是用于创建各种简易对话框的工具类。使用它创建对话框时**无需控制对话框布局、也无需在对话框中添加元素**，只要调用它的静态方法即可生成相应的对话框。
2. `Ext.window.MessageBox` 生成对话框的主要方法：

| 方法 | 作用 |
|---|---|
| `alert(String title, String msg, [Function fn], [Object scope])` | 警告对话框。`title` 标题、`msg` 内容；单击按钮时激发 `fn`，**并将该按钮的 ID 作为参数传入 `fn`**；`scope` 代表 `fn` 的执行范围 |
| `confirm(String title, String msg, [Function fn], [Object scope])` | 确认对话框，包含 **Yes、No** 两个按钮 |
| `prompt(String title, String msg, [Function fn], [Object scope], [Boolean/Number multiline], [String value])` | 输入对话框。**用户输入的内容作为第二个参数传入 `fn`** |
| `progress(String title, String msg, [String progressText])` | 进度对话框，`progressText` 是进度条文本。**没有按钮**，必须调用 `updateProgress()` 修改进度，进度完成后**必须通过程序关闭** |
| `wait(String msg, [String title], [Object config])` | 带进度的等待对话框，**必须调用 `close()` 关闭** |
| `show(config)` | 通用对话框，根据 `config` 参数生成各种对话框 |

3. `wait()` 的 `config` 参数可指定的等待选项：

| 选项 | 含义 |
|---|---|
| `duration` | 等待对话框的等待时间 |
| `interval` | 每隔多少毫秒修改一次进度 |
| `animate` | 是否使用动画 |
| `increment` | 每次修改进度的增量 |
| `text` | 进度条上的文本 |
| `fn` | 等待完成后激发 |
| `scope` | `fn` 的执行范围 |

4. 示例（6 种对话框一次看全）：

```html
<body>
<button onclick='
	Ext.Msg.alert("提醒","这是一个警告框",function(id) {
		Ext.DomHelper.overwrite("target", id+"按钮被单击！");
	})
'>警告对话框</button>

<button onclick='
	Ext.Msg.confirm("提醒","这是一个确认对话框",function(id) {
		Ext.DomHelper.overwrite("target", id+"按钮被单击！");
	})
'>确认对话框</button>

<button onclick='
	Ext.Msg.prompt("提醒","这是一个输入对话框",function(id, txt) {
		Ext.DomHelper.overwrite("target", id+"按钮被单击!<br/>输入的名字是: "+txt);
	})
'>输入对话框</button>

<button onclick='
	var percent=0;
	var progress = Ext.Msg.progress("上传文件", "文件上传中...", "文件正在上传...");
	// 启动任务来修改进度条的进度
	Ext.TaskManager.start({
		run: function() {
			progress.updateProgress(percent+=0.05);
			if (percent >= 1.0) {
				progress.close();
			}
		},
		interval: 200,
		repeat: 20
	});
'>进度条对话框</button>

<button onclick='
	var msg=Ext.Msg.wait("请等待", "等待执行...", {
		interval:500,
		duration:5000,
		increment: 10,
		text: "请等待...",
		scope: this,
		fn: function() {
			Ext.DomHelper.overwrite("target", "等待结束, 请继续操作!");
			msg.close();
		}
	})
'>等待</button>

<!-- 生成的既是一个输入对话框，也是一个带进度条的对话框 -->
<button onclick='
	Ext.Msg.show({
		title: "选项",
		msg: "选项对话框",
		multiline: true,
		buttons:Ext.Msg.YESNOCANCEL, // 带三个按钮 
		progress: true, // 带进度条
		fn: function(id) {
			Ext.DomHelper.overwrite("target", id+"按钮被单击！");
		}
	})
'>选项对话框</button>

<div id="target"></div>
</body>
```

> [!note] `Ext.Msg` 是 `Ext.window.MessageBox` 的单例
> 代码里写的都是 **`Ext.Msg.xxx`**，即 ExtJS 预先创建好的 MessageBox 实例。这与第 5 章 `Ext.Ajax` 是 `Ext.data.Connection` 的单例是同一套路（5.9）。

> [!note] 进度对话框必须「手动推进 + 手动关闭」
> `progress()` 返回的对话框**没有按钮**，`updateProgress(0~1)` 改进度、`close()` 关闭。示例用 5.7.5 的 **`Ext.TaskManager.start({run, interval, repeat})`** 每 200ms 推进 0.05，20 次后关闭——这是把「定时任务」和「进度对话框」串起来的经典组合。

> [!warning] 易错点
> ① `wait()` 的回调里必须 `msg.close()`，否则等待框不会消失；② `Ext.Msg.show()` 中 `buttons: Ext.Msg.YESNOCANCEL` 用的是**常量**而非字符串；③ `multiline: true` 与 `progress: true` 可同时出现，生成一个既有输入框又有进度条的混合对话框。

#### 6.2 布局

> [!abstract] 布局这一节的主线
> 除 `Ext.tab.Panel` 外，上述容器通常都要**与布局结合使用**。布局决定容器内子组件如何排列与伸缩，是 ExtJS UI 的骨架。

##### 6.2.1 容器与布局的关系

1. **所有容器在创建时都可以指定一个 `layout` 选项，用于控制布局**。写法有两种：`layout: 'vbox'`（字符串简写）与 `layout: {type:'vbox', align:'center'}`（对象形式，可带更多子选项）。

##### 6.2.2 垂直布局与水平布局

1. 它们是最常用的布局：**垂直布局从上向下排列容器中每个组件，水平布局从左向右排列**。垂直布局由 `Ext.layout.container.VBoxlayout` 类表示，它的 `xtype` 是 **`vbox`**；水平布局由 `Ext.layout.container.HBoxlayout` 代表，它的 `xtype` 是 **`hbox`**。
2. 示例：窗口使用垂直布局，并在垂直布局中嵌套水平布局：

```javascript
Ext.onReady(function() {
	Ext.create('Ext.window.Window', {
		// 没有指定布局方式，默认为垂直布局
		title: "test",
		width: 600,
		height: 220,
		items: [
		  {
			  fieldLabel: '作者',
			  xtype: 'textfield'
		  },
		  {
			  fieldLabel: '出版社',
			  xtype: 'textfield'
		  },
		  // 没有指明xtype，默认为panel
		  {
			  title: '输入时间',
			  layout: 'hbox',
			  bodyPadding: 5,
			  height: 50,
			  items: [
				 {
					fieldLabel: '起始时间',
					xtype: 'datefield' 
				 },
				 {
					 fieldLabel: '结束时间',
					 xtype: 'datefield' 
				  }				     
			  ],
			  flex: 2
		  }
		],
		bbar: [
		   {xtype: 'tbfill'},
		   {xtype: 'button', text:'查询'},
		   {xtype: 'button', text:'取消'},
		   {xtype: 'tbfill'}
		]
	}).show();
});
```

> [!warning] 原文笔误：布局类名写错了
> 原文写 `Ext.layout.container.VBoxlayout` / `HBoxlayout`，正确类名是 **`Ext.layout.container.VBox`** 与 **`Ext.layout.container.HBox`**（`layout` 是包名，不是类名的一部分）。`xtype` 的 `vbox` / `hbox` 才是对的。

> [!note] `flex` 是盒布局的灵魂
> `flex: 2` 表示该项在**剩余空间**中占 2 份。只有 `vbox`/`hbox` 才认 `flex`；在 `auto` 布局中写 `flex` 无效。

##### 6.2.3 使用 Ext.resizer.Resizer 为组件增加大小调整功能

1. `Ext.resizer.Resizer` 是专门为其他组件增加大小调整功能的组件，它会根据配置让被包装组件在上、下、左、右这些方向上调整大小。
2. 为组件增加大小调整功能有两种方式：
   - ① 创建目标组件时通过 **`resizable`** 选项进行配置，该选项要么是 `true`/`false`，要么是一个 `Ext.resizer.Resizer` 对象；
   - ② 直接创建 `Ext.resizer.Resizer` 对象，由该对象指定要包装哪个目标组件。

3. 常用配置选项：

| 选项 | 说明 |
|---|---|
| `handles` | 指定可在哪些方向调整大小，可取 `'all'`，或 `'n s e w ne nw se sw'` 的组合，`all` 代表全部方向 |
| `height` / `minHeight` / `maxHeight` | 默认高度 / 最小高度 / 最大高度 |
| `width` / `minWidth` / `maxWidth` | 默认宽度 / 最小宽度 / 最大宽度 |
| `heightIncrement` / `widthIncrement` | 调整高度 / 宽度时的增量 |
| `listeners` | 大小调整事件监听器 |
| `pinned` | 是否**总是**显示大小调整按钮；为 true 时组件周围会有方框包围 |
| `preserveRatio` | 是否保持横纵比 |
| `target` | 设置包装哪个元素 |

4. 示例（两种用法同时演示）：

```javascript
	Ext.onReady(function() {
		Ext.create('Ext.window.Window', {
			title:'test',
			width: 600,
			height: 220,
			items: [
			  {
				  id: 'author',
				  fieldLabel: '作者',
				  xtype: 'textfield'
			  },
			  {
				  fieldLabel: '出版社',
				  xtype: 'textfield'				  
			  },
			  {
				  title: '输入时间',
				  bodyPadding: 5,
				  resizable: {
					  handles: 'n s ns',
					  minWidth: 200,
					  minHeight: 80,
					  maxWidth: 500,
					  maxHeight: 400,
					  widthIncrement: 10,
					  transparent: false,
					  pinned: true // 设置是否总是显示大小调整按钮
				  }
			  }
			]
		}).show();
		
		Ext.create('Ext.resizer.Resizer', {
			el: 'author',
			handles: 'all',
			minWidth: 200,
			minHeight: 60,
			maxWidth: 500,
			maxHeight: 400,		
			pinned: false // 设置是否总是显示大小调整按钮,xian
		});
	});
```

> [!warning] 原文疑点
> ① `handles: 'n s ns'` 中 `ns` 并非标准方位（标准为 `n/s/e/w/ne/nw/se/sw`），疑为原书笔误；② 第二种用法传的是 **`el: 'author'`**（目标元素 id），而上表列出的选项名是 `target`——两种写法在 ExtJS 4 中都可接受，复习时以能跑通为准；③ 注释末尾的 `,xian` 为原文残留字符。

##### 6.2.4 使用 Ext.resizer.Splitter 为盒布局增加大小调整的功能

1. `Ext.resizer.Splitter` 主要为 `VBoxLayout`、`HBoxLayout` 的**两个相邻元素添加分隔条**，使开发者可通过分隔条调整相邻组件大小。
2. 用法极其简单：**直接把 `Ext.resizer.Splitter` 作为子组件添加到 VBox / HBox 布局中即可**。

```javascript
	Ext.create('Ext.panel.Panel', {
		title:'test',
		width: 500,
		height: 200,
		renderTo: Ext.getBody(),
		layout: {
			type: 'hbox',
			align: 'center'
		},
		
		items: [
		  {
			  title: '第一块面板',
			  height: '100%',
			  flex: 2
		  },
		  // 增加一个Splitter对象，则第一块面板和第二块面板之间有分隔条可以拖动调整大小
		  {
			  xtype: 'splitter',
		  },
		  {
			  title: '第二块面板',
			  height: '100%',
			  flex: 4				  
		  },
		  {
			  title: '第三块面板',
			  height: '100%',
			  flex: 4				  
		  }			  
		]
	});
```

> [!note] Resizer vs Splitter
> | 对比 | `Ext.resizer.Resizer` | `Ext.resizer.Splitter` |
> |---|---|---|
> | 作用对象 | 单个组件自身 | 盒布局中**相邻两个**组件之间 |
> | 用法 | `resizable: {...}` 或 `new Resizer({el:...})` | 直接作为 `{xtype:'splitter'}` 放进 `items` |
> | 视觉 | 组件边缘出现拖拽把手 | 出现一条可拖动的分隔条 |

##### 6.2.5 使用 Ext.layout.container.Accordion 实现折叠布局

1. 折叠布局经常用于实现**左侧导航**的效果：**当一个面板展开时，其他面板内容都处于折叠状态**。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		title:'test',
		width: 500,
		height: 200,
		renderTo: Ext.getBody(),
		layout: 'accordion',
		items: [
		  {
			  title: '第一块面板',
			  html: '<h3>员工系统功能列表1</h3>'
		  },
		  {
			  title: '第二块面板',
			  html: '<h3>员工系统功能列表2</h3>'
		  },
		  {
			  title: '第三块面板',
			  html: '<h3>员工系统功能列表3</h3>'
		  },
		  {
			  title: '第四块面板',
			  html: '<h3>员工系统功能列表4</h3>'
		  } 
		]
	});
});
```

> [!warning] Accordion 的硬性要求
> 折叠布局的子组件**必须是 Panel（或有标题的组件）**，否则没有可点击的标题栏。通常与 6.2.6 的 `region:'west'` 搭配，构成「左侧可折叠导航 + 中间主体」的经典后台框架。

##### 6.2.6 使用 Ext.layout.container.Border 实现边框布局

1. `Ext.layout.container.Border` 布局会将整个容器分成「上、下、左、右、中」5 个区域，每个区域可以放置一个组件或嵌套容器。
2. 特征：
   - ① 如果「上、下、左、右」没有组件，**「中间」区域的组件会自动占据它们的空间**。一般地，**「中间」区域必须有组件**；
   - ② 「上、下、左、右」可以通过 `split` 设置是否可通过拖动分隔条改变大小，通过 `collapsible` 设置该区域是否可被折叠。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		title:'test',
		width: '100%',
		height: 400,
		renderTo: Ext.getBody(),
		layout: 'border',
		items: [
		  {
			  html: '<h3>员工系统功能列表1</h3>',
			  region: 'north', // 设置该组件放在上方
			  xtype: 'panel',
			  height: 100,
			  margins: '0 5 5 5'
		  },
		  {
			  title: '第二块面板',
			  region: 'south',
			  height: 80,
			  split: true, //设置可改变大小
			  margins: '0 5 5 5'				  
		  },
		  {
			  title: '第三块面板',
			  region: 'west', // 设置该组件放置在左边
			  layout: 'accordion', // 使用可折叠布局
			  width: 200,
			  collapsible: true, // 设置可折叠
			  items: [
				 {title:'模块一', html:'模块一功能列表'},
				 {title:'模块二', html:'模块二功能列表'}
			  ]
			  
		  },
		  {
			  title: '主体',
			  region: 'center', // 中间区域必须指定，无须指定高度、宽度
			  margins: '0 5 5 5'			
		  } 
		]
	});
});
```

> [!warning] 原文笔误
> 正文 ② 中写的是 `collapsiable`，正确写法是 **`collapsible`**（示例代码中写法正确）。

> [!info] 建议复习原书图表：第 6 章 - 边框布局示意图
> 边框布局把容器切成 north/south/west/east/center 五块，**center 必填且自适应剩余空间**，其余四块靠 `width`/`height` + `split` + `collapsible` 控制。这是后台管理系统的标准骨架。

##### 6.2.7 使用 Ext.layout.container.Table 实现表格布局

1. Table 布局将容器分成**指定列数**的表格，容器中的组件依次分布到表格的每个单元格中。使用时**必须指定 `columns` 属性**，用于控制该表格可分为多少列。
2. 添加子组件时的额外选项：

| 选项 | 说明 |
|---|---|
| `rowspan` | 指定该子组件占多少行 |
| `colspan` | 指定该子组件占多少列 |
| `cellId` | 为该子组件所在的单元格起个 ID |
| `cellCls` | 为该子组件所在的单元格指定 CSS 样式 |

```javascript
	Ext.onReady(function() {
		Ext.create('Ext.panel.Panel',{
			title: 'test',
			width: 400,
			height: 200,
			layout: {
				type: 'table',	// 指定使用表格布局
				columns: 3 // 指定该表格包含3列
			},
			defaults: {
				bodyPaddings: 10
			},
			item: [
			   {
				   title: '标题',
				   html: '跨两行的组件',
				   rowspan: 2
			   },
			   {
				   html: '跨两列的组件',
				   colspan: 2,
				   width: 300
			   },
			   {
				   html: '为单元格指定id',
				   cellId: 'cellC'
			   },
			   {
				   html: '为单元格指定CSS样式',
				   cellCls: 'fkjava'
			   }
			],
			renderTo: Ext.getBody()
		});
	});
```

> [!warning] 原文笔误（照抄会完全失效）
> ① `item: [` 应为 **`items: [`**（少了 s，子组件根本不会被创建）；② `bodyPaddings: 10` 应为 **`bodyPadding: 10`**。这两处是本例最常见的复制错误。

##### 6.2.8 使用 Ext.layout.container.Column 实现列布局

1. 列布局非常简单易用，通常用于实现网页上的**多栏布局**；它把容器横向分为「多栏」，容器中的多个子组件依次填充到各栏中。
2. **甚至不需要指定总共有多少列，系统会自动计算**：每个子组件占一列，有多少个子组件就有多少列。
3. Column 布局添加子组件时没有额外配置项，**各子组件管理各自的宽度**。子组件可通过如下两个选项之一控制宽度：
   - `width`：精确设置组件的宽度，单位是 px；
   - `columnWidth`：设置该组件占父容器宽度的百分比，**取值必须是 0~1.0 之间的数值**，而且所有列指定的 `columnWidth` 加起来应该为 1。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel',{
		title: 'tests',
		width: 350,
		height: 150,
		layout: 'column', //列布局
		items: [
		   {
			   title: '第一栏',
			   html: '导航栏',
			   columnWidth: 0.15
		   },
		   {
			   title: '页面的主栏',
			   html: '内容区',
			   columnWidth: 0.65
		   },
		   {
			   title: '右边栏',
			   html: '右边栏',
			   columnWidth: 0.20
		   }
		],
		renderTo: Ext.getBody()
	});
	
	Ext.create('Ext.panel.Panel',{
		title: 'tests1',
		width: 350,
		height: 150,
		layout: 'column', //列布局
		items: [
		   {
			   title: 'Column 1',
			   columnWidth: 0.3 // 设置占剩下宽度的30%(占比是总宽度减去设置的实际宽度80px后所占)
		   },
		   {
			   title: 'Column 2',
			   width: 80 //设置栏目实际宽度为80px
		   },
		   {
			   title: 'Column 3',
			   columnWidth: 0.7 // 设置占剩下宽度的70%(占比是总宽度减去设置的实际宽度80px后所占)
		   }
		],
		renderTo: Ext.getBody()
	});		
});
```

> [!note] 混用 width 与 columnWidth 时的算法（易错）
> 第二个例子说明：**`columnWidth` 的百分比不是占总宽度，而是占「总宽度减去所有固定 `width` 之后剩余的宽度」**。即先扣掉 Column 2 的 80px，剩下 270px 再由 Column 1(0.3) 与 Column 3(0.7) 分。

> [!warning] 原文笔误
> 正文 1 中「网页上的**多兰**布局」应为「**多栏**布局」。

##### 6.2.9 使用 Ext.layout.container.Auto 实现自动布局

1. 自动布局是 **ExtJS 容器默认的布局**，如果没有指定布局，则自动使用它。
2. 自动布局没有额外附加行为，**与页面上使用 `<div/>` 元素的效果类似**。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel',{
		title: 'test',
		width: 400,
		height: 200,
		title: '自动布局',
		layout: 'auto', //使用自动布局
		// 由于宽度都是60%，这两个panel占不满主panel，并且它们从上到下排列，
		items: [
		   {
			   title: '1',
			   width: '60%',
			   height: 100
		   },
		   {
			   title: '2',
			   width: '60%',
			   height: 100
		   }
		],
		renderTo: Ext.getBody()
	});
});
```

> [!warning] 原文笔误：`title` 重复指定
> 示例中 `title: 'test'` 与 `title: '自动布局'` 同时出现（6.2.10 同样问题），后者生效。这不影响运行，但属于明显的复制残留。

##### 6.2.10 使用 Ext.layout.container.Fit 实现自适应布局

1. 自适应布局适合管理**容器中只有唯一组件**的情况。当容器中只有唯一组件、且该容器使用 `Ext.layout.container.Fit` 布局时，ExtJS 会让该组件的大小**与父组件保持一致**。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel',{
		title: 'test',
		width: 400,
		height: 200,
		title: '自适应布局',
		layout: 'fit', //使用自适应布局
		// 内部Panel充满父Panel
		items: [
		   {
			   title: '内部Panel',
			   html: '内部Panel的内容',
			   bodyPadding: 10
		   }
		],
		renderTo: Ext.getBody()
	});
});
```

> [!warning] Fit 布局只能有一个子组件
> 如果放了多个，ExtJS **只会显示第一个**，其余被忽略。想让多个子组件平分空间请用 `hbox`/`vbox`（6.2.2）。

##### 6.2.11 使用 Ext.layout.container.Card 布局实现卡片布局

1. 卡片布局采用「卡片」方式管理子组件：各子组件像卡片一样叠放，**在任意给定时刻只能看到其中一个组件**。控制显示哪个组件的方法：

| 方法 | 说明 |
|---|---|
| `prev()` | 显示上一张 Card 的组件 |
| `next()` | 显示下一张 Card 的组件 |
| `setActiveItem(Ext.Component/Number/String newCard)` | 显示 `newCard` 参数对应的组件 |
| `hasPrev()` | 返回是否还有上一张卡片 |
| `hasNext()` | 返回是否还有下一张卡片 |

2. 用卡片布局实现「安装向导」：

```javascript
Ext.onReady(function() {
	var navigate = function(panel, direction) {
		// 获取panel的布局管理器
		var layout = panel.getLayout();
		// 根据"prev"或"next"字符串控制显示上一个、下一个Card中的组件
		layout[direction]();
		// 如果layout没有上一张Card，禁用move-prev按钮，否则启用该按钮
		Ext.getCmp("move-prev").setDisabled(!layout.getPrev());
		// 如果layout没有下一张Card，禁用move-next按钮，否则启用该按钮
		Ext.getCmp("move-next").setDisabled(!layout.getNext());
	};
	
	Ext.create('Ext.panel.Panel', {
		title: '安装向导',
		width: 300,
		height: 200,
		layout: 'card', // 使用卡片向导
		bodyPadding: 10,
		defaults: {
			border: false
		},
		bbar: [
		   {
			   id: 'move-prev',
			   text: '上一步',
			   handler: function(btn) {
				   // 打开上一个Card中的组件
				   navigate(btn.up("panel"), "prev");
			   },
			   disabled: true // 默认不可用
		   },
		   {xtype: 'tbfill'}, // 设置位置填充符
		   {
			   id: 'move-next',
			   text: '下一步',
			   handler: function(btn) {
					// 打开下一个Card中的组件
				   navigate(btn.up("panel"), "next");
			   }
		   }
		],
		// 定义子组件，每个子组件都充满父panel
		items: [
		   {
			   id: 'card-0',
			   html: '0'
		   },
		   {
			   id: 'card-1',
			   html: '1'
		   },
		   {
			   id: 'card-2',
			   html: '2'
		   }
		],
		renderTo: Ext.getBody()
	});
});
```

> [!warning] 原文前后不一致（重要）
> 方法表列出的是 **`hasPrev()` / `hasNext()`**，但示例代码调用的是 **`layout.getPrev()` / `layout.getNext()`**，且用 `!layout.getPrev()` 作为布尔判断。按 ExtJS 4 官方 API，卡片布局提供的是 `getPrev()`/`getNext()`（返回下一个卡片对象，无则 `undefined`）与 `prev()`/`next()`（切换显示）。**复习时以官方 API 为准，示例代码更能跑通。**

> [!tip] 两个通用技巧
> ① `btn.up("panel")` 由按钮向上查找最近的 Panel（ExtJS 的组件向上遍历）；② `Ext.getCmp(id)` 按 id 取组件，`setDisabled(true/false)` 控制可用状态——首步禁用「上一步」、末步禁用「下一步」就是靠它。

##### 6.2.12 使用 Ext.layout.container.Anchor 实现锚布局

1. 与自动布局相比，锚布局只多了一个功能：**它可以根据父容器的大小动态控制每个子组件的大小**。
2. 锚布局增加配置选项 `anchor`，该选项**接收两个参数**，分别用于控制子组件的宽度和高度。`anchor` 指定的值支持两种形式：
   - **百分比**：指定该子组件的宽度或高度占父容器宽度、高度的百分比；
   - **整数值**：指定该子组件的宽度或高度**减去**父容器宽度、高度的差值。

```javascript
	Ext.onReady(function() {
		Ext.create('Ext.panel.Panel',{			
			renderTo: Ext.getBody(),
			width: 500,
			height: 400,
			title: 'test',
			layout: 'anchor',
			resizable: true, // 该容器可以改变大小
			// 子组件从上到下一次排列
			items:[
			  {
				  xtype: 'panel',
				  title: '宽度:75%、高度:20%',
				  anchor: '75% 20%'
			  },
			  {
				  xtype: 'panel',
				  title: '使用差值',
				  html: '宽度为父容器宽度-100，<br/>高度为父容器高度-200',
				  anchor: '-100 -200'
			  },
			  {
				  xtype: 'panel',
				  title: '混合方式',
				  html: '宽度为父容器宽度的50%, <br/>高度为父容器的-300',
				  anchor: '50% -300'
			  }
			]
		});
	});
```

> [!note] anchor 三种写法对照
> | 写法 | 宽度 | 高度 |
> |---|---|---|
> | `anchor: '75% 20%'` | 父容器宽 × 75% | 父容器高 × 20% |
> | `anchor: '-100 -200'` | 父容器宽 − 100px | 父容器高 − 200px |
> | `anchor: '50% -300'` | 父容器宽 × 50% | 父容器高 − 300px（可混用） |

> [!tip] 为什么叫「锚」
> 子组件尺寸**锚定**在父容器上，父容器一变（示例中 `resizable: true` 允许拖动改变大小），子组件跟着变——这就是它与 `auto` 布局的唯一区别。

#### 6.3 菜单及菜单项

> [!note] 菜单的两种存在形态
> 菜单既可以直接放入某个容器（作为普通面板一样渲染出来），也可以**与按钮结合使用，形成带菜单的按钮**（见 6.4.2）。

##### 6.3.1 使用菜单

1. ExtJS 为菜单支持提供了如下几个类：

| 类 | 说明 |
|---|---|
| `Ext.menu.Manager` | 管理页面菜单的**单例类** |
| `Ext.menu.Menu` | 代表菜单的类 |
| `Ext.menu.Item` | 代表普通菜单项 |
| `Ext.menu.CheckItem` | 代表可勾选的菜单项 |
| `Ext.menu.Separator` | 代表菜单分隔符 |
| `Ext.menu.ColorPicker` | 代表颜色选择菜单项 |
| `Ext.menu.DatePicker` | 代表日期选择菜单项 |

2. `Ext.menu.Menu` **继承了 `Ext.panel.Panel` 类，它本质上还是一个面板容器**，可以容纳其他菜单项，或其他普通组件。
3. `Ext.menu.Menu` 常用选项：

| 选项 | 说明 |
|---|---|
| `width` | 指定菜单宽度 |
| `floating` | 指定菜单是否采用绝对定位（`absolute: true`）。**默认 true**；若为 false，菜单将会添加成其他组件的子组件 |
| `plain` | 指定是否为普通菜单。**为了在菜单中添加其他普通组件，建议设为 true**，这样菜单项左边不会出现分隔线 |

```javascript
Ext.onReady(function() {
	Ext.create("Ext.menu.Menu", {
		width: 120,
		floating: false, // 设置不使用绝对定位
		renderTo: Ext.getBody(),
		// 定义菜单项，依次从上到下生成菜单项，每行有横线分隔
		items: [
		   {text: '菜单项一'},
		   {xtype: 'menuseparator'}, // 菜单分隔符
		   {text: '菜单项二'},
		   {xtype: 'menuseparator'}, // 菜单分隔符
		   {text: '菜单项三'}
		]
	});
	
	Ext.create("Ext.menu.Menu", {
		width: 120,
		floating: false, // 设置不使用绝对定位
		plain: true,
		renderTo: Ext.getBody(),
		// 定义菜单项，依次从上到下生成菜单项，每行有横线分隔
		items: [
		   {text: '菜单项一'},
		   // 将普通组件添加进去
		   {xtype: 'textfield', name:'username'},
		   {xtype: 'datefield', name:'birth'},
		]
	});		
});
```

> [!note] 菜单分隔符的简写
> `{xtype:'menuseparator'}` 可以直接写成字符串 **`'-'`**（见 6.3.2 示例），与 6.1.5 工具条里的 `'-'` 同理。

##### 6.3.2 使用 Ext.menu.CheckItem 实现可勾选菜单

1. 它的 `xtype` 是 **`menucheckitem`**。与普通菜单相比，它多了一个事件：**`checkchange`**。

```javascript
Ext.onReady(function() {
	Ext.create("Ext.menu.Menu", {
		width: 120,
		floating: false, // 设置不使用绝对定位
		renderTo: Ext.getBody(),
		// 定义菜单项，依次从上到下生成菜单项，每行有横线分隔
		items: [
		   {
			   text: '新建',
			   handler: function(item, evt) {
				   alert(item.text+"菜单被点击了!");
			   }
		   },
		   '-', // 使用-代表{xtype: 'menuseparator'}
		   {
			   text: '是否已婚',
			   xtype:'menucheckitem',
			   checkHandler: function(item, checked) {
				   alert(checked);
			   }
		   }
		]
	});
});
```

> [!warning] 原文笔误 / 表述不一致
> ① 小节标题写作 `Ext.menu.Checkitem`（i 小写），正确类名是 **`Ext.menu.CheckItem`**；② 正文说「多了一个事件 `checkchange`」，示例中绑定的却是配置项 **`checkHandler: function(item, checked)`**。两者在 ExtJS 中都存在：`checkHandler` 是**配置项式的回调**，`checkchange` 是**事件名**（可用 `listeners:{checkchange:...}` 绑定）。复习时别把二者混为一谈。

##### 6.3.4 使用 Ext.menu.DatePicker 创建日期选择菜单

1. 当用户单击执行菜单项时，系统将显示一个日期选择面板供用户选择日期。
2. 它**继承自 `Ext.menu.Menu`，属于一个二级菜单，不能直接以 item 形式添加，应该以子菜单形式添加**。

```javascript
Ext.onReady(function() {
	var datemenu = Ext.create("Ext.menu.DatePicker", {
		handler: function(dp, date) {
			alert('您的生日: '+Ext.Date.format(date, 'Y年m月j日'));
		}
	});
	
	Ext.create("Ext.menu.Menu", {
		width: 120,
		floating: false, // 设置不使用绝对定位
		renderTo: Ext.getBody(),
		// 定义菜单项，依次从上到下生成菜单项，每行有横线分隔
		items: [
		   {
			   text: '新建',
			   handler: function(item, evt) {
				   alert(item.text+"菜单被点击了!");
			   }
		   },
		   '-', // 使用-代表{xtype: 'menuseparator'}
		   {
			   text: '是否已婚',
			   // 添加二级子菜单
			   menu: datemenu
		   }
		]
	});
});
```

> [!warning] 语料缺失：缺 6.3.3
> 原文从 **6.3.2 直接跳到 6.3.4**。按 6.4.2 示例中使用了 `Ext.menu.ColorPicker`（`{value:'000000'}`）推断，缺失的 6.3.3 极可能是「使用 `Ext.menu.ColorPicker` 创建颜色选择菜单」。**此处属语料抽取遗漏，笔记不臆造内容。**

> [!note] 二级菜单的通用写法
> 任何菜单项都可以用 **`menu:`** 挂一个子菜单（一个 `Ext.menu.Menu` 对象或菜单项数组），这与 6.4.2 中按钮挂菜单的写法完全一致。

#### 6.4 按钮

##### 6.4.1 使用按钮

1. 有两种方式使用按钮：
   - ① 直接创建一个 `Ext.button.Button` 对象；
   - ② 在其他组件的 `items` 属性中配置 `xtype` 为 `button` 的组件。
2. 创建按钮时可指定的选项：

| 选项 | 说明 |
|---|---|
| `text` | 按钮上的文本 |
| `icon` | 按钮的图标 |
| `iconAlign` | 图标对齐方式，支持 `'top'`/`'right'`/`'bottom'`/`'left'`，**默认 left** |
| `scale` | 按钮大小，支持 `'small'`/`'medium'`/`'large'` |
| `enableToggle` | 是否为**开关按钮** |
| `handler` | 为单击事件绑定处理函数 |
| `listeners` | 为不同事件绑定处理函数 |

```javascript
Ext.onReady(function() {
	var sizes = ["small", "medium", "large"];
	Ext.DomHelper.append(Ext.getBody(), "简单按钮");
	Ext.Array.each(sizes, function(size, index) {
		Ext.create("Ext.button.Button", {
			text: '简单按钮',
			scale: size, //大小
			iconAlign: 'right', // 对齐方式
			enableToggle: true, // 带开关按钮
			// 单击事件
			handler: function(evt) {
				if (!this.count) {
					alert("first");
					this.count = 1;
				} else {
					alert(++this.count+"次单击该按钮!");
				}
			},
			renderTo: Ext.getBody()
		});
	});
});
```

> [!note] `handler` 里的 `this` 是谁
> 示例中 `this.count` 说明：**`handler` 默认作用域是按钮自身**（这与 5.6.2 中 `Ext.EventManager` 默认 scope 是事件源一致）。所以 `this` 就是按钮对象，可以直接往按钮上挂自定义属性。

##### 6.4.2 带菜单的按钮

1. 按钮添加菜单只要在配置时指定 **`menu`** 属性即可，该属性的值是一个菜单数组。
2. 与菜单相关的选项与事件：

| 名称 | 类型 | 说明 |
|---|---|---|
| `menu` | 选项 | 指定按钮对应的菜单组，或直接配置一个 `Ext.menu.Menu` 对象 |
| `arrowAlign` | 选项 | 菜单箭头位置，支持 `'right'`、`'bottom'` |
| `menuhide` | 事件 | 菜单隐藏时激发 |
| `menushow` | 事件 | 菜单显示时激发 |
| `menutriggerout` | 事件 | 移除菜单时激发 |
| `menutriggerover` | 事件 | 在菜单上移动时激发 |

```javascript
Ext.onReady(function() {
	var dateMenu = Ext.create('Ext.menu.DatePicker', {
		handler: function(dp, date) {
			alert(Ext.Date.format(date, 'Y年m月j日'));
		}
	});
	var colorMenu = Ext.create('Ext.menu.ColorPicker', {
		value: '000000'
	});
	Ext.create('Ext.panel.Panel', {
		title: '带菜单的按钮',
		renderTo: Ext.getBody(),
		height: 80,
		items: [
		  {
			  xtype:'button',
			  text: '带菜单的按钮',
			  arrowAlign: 'bottom', // 箭头在文字下
			  scale: 'medium',
			  menu: [
				 {text: '菜单一'},
				 {text: '菜单二'},
				 {text: '菜单三'}
			  ]
		  },
		  {
			  xtype:'button',
			  text: '带菜单的按钮',
			  scale: 'medium',
			  arrowAlign: 'right', // 箭头在文字右
			  menu: [
				 {text: '复选菜单', xtype:"menucheckitem"},
				 {text: '日期选择菜单', menu:dateMenu},
				 {text: '颜色选择菜单', menu:colorMenu}
			  ]				  
		  }
		]
	});
});
```

##### 6.4.3 带分隔线的按钮：Ext.button.Split

1. 它与普通按钮的区别是**默认提供一个箭头，箭头可以触发 `arrowclick` 事件**。Split 的典型用法还是为按钮增加菜单——当用户单击箭头时打开该按钮的菜单。`xtype`：**`splitbutton`**。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		title: 'test',
		renderTo: Ext.getBody(),
		height: 80,
		items: [
		  {
			  xtype:'splitbutton',
			  text: '带分隔线的按钮',
			  arrowAlign: 'bottom', // 箭头在文字下
			  scale: 'medium',
			  listeners: { // 触发该事件
				  arrowclick: function(evt) {
					  alert("a");
				  }
			  }
		  },
		  {
			  xtype:'splitbutton', // 箭头和按钮之间有一个分隔线
			  text: '带菜单的按钮',
			  scale: 'medium',
			  arrowAlign: 'right', 
			  menu: [
					 {text: '菜单一'},
					 {text: '菜单二'},
					 {text: '菜单三'}
			  ]				  
		  }
		]
	});
});
```

> [!tip] Split 与普通 Button 的差异一句话
> 普通 button 点哪儿都是 `click`；**splitbutton 的按钮主体与箭头是两个热区**——箭头单独触发 `arrowclick`，因此「直接执行默认操作 + 箭头展开更多操作」这种模式（如 Word 的粘贴按钮）必须用它。

##### 6.4.4 多状态按钮：Ext.button.Cycle

1. 它代表多状态按钮，**它的多个状态由它所带的下拉菜单决定，每个菜单项就是它的一个状态**。用户单击时，按钮会在各个状态之间自动切换。`xtype`：**`cycle`**。
2. 两个额外选项：

| 选项 | 说明 |
|---|---|
| `showText` | 是否在按钮上显示状态字符串 |
| `prependText` | 指定在状态字符串前面加入的字符串 |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		title: 'test',
		renderTo: Ext.getBody(),
		height: 80,
		items: [
		  {
			  xtype:'cycle',
			  text: '带分隔线的按钮',
			  showText: true, 
			  prependText: '您的性别：',
			  scale: 'medium',
			  // 使用Ext.button.Cycle创建多状态按钮时，menu选项配置的菜单不能是
			  // 一个普通的菜单项数组，而是必须使用{}定义菜单对象，并在该对象中使用items选择配置所有菜单项
			  menu: {
				  items: [
					 {text: '菜单一'},
					 {text: '菜单二'},
					 {text: '菜单三'}
				  ]
			  },
			  // 点击菜单激发
			  changeHandler: function(cycleBtn, activeItem) {
				  alert(activeItem.text);
			  }
		  }
		]
	});
});
```

> [!warning] Cycle 的 menu 必须写成对象
> 原文强调：`menu` **不能是数组**，必须写成 `{items:[...]}`。写成数组会导致状态不切换——这是 Cycle 独有的坑（6.4.2 的普通按钮 `menu` 反而可以直接写数组）。

##### 6.4.5 使用 Ext.container.ButtonGroup 创建按钮组

1. `Ext.container.ButtonGroup` 继承了 `Ext.container.Container`，它本身只是一个容器，但**主要以表格化的方式管理一组具有相似功能的按钮**。

```javascript
Ext.onReady(function() {
	Ext.create('Ext.panel.Panel', {
		title: 'test',
		width: 300,
		height: 200,
		renderTo: Ext.getBody(),
		bodyPadding: 10,
		
		tbar: [
		  {
			  xtype:'buttongroup',
			  columns: 3, // 按钮组分成3列
			  title: 'aa',
			  items:[
				 // 定义按钮组中按钮，无需指定xtype
				 // 该按钮单独占一列，由于rowspan:3
				 {
					 text:'普通按钮',
					 scale: 'large',
					 rowspan: 3				    	 
				 },
				 // 该按钮单独占一列, 由于rowspan:3
				 {
					 xtype:'splitbutton',
					 text:'复制',
					 rowspan:3,
					 menu: [
					   {text:'复制内容'},
					   {text:'复制格式'}
					 ]
				 },
				 // 下面3个按钮在一列
				 {
					 xtype:'splitbutton',
					 text:'剪切',
					 menu: [
					   {text:'剪切单词'},
					   {text:'剪切整行'}
					 ]
				 },
				 {text:'复制'},
				 {text:'格式化'}
			  ]
		  }
		]
	});
});
```

> [!note] ButtonGroup 的布局规则（像 Office 功能区）
> `columns: 3` 指定列数；子组件可用 **`rowspan`** 跨行（本例中前两个大按钮各 `rowspan: 3`，独占一列，后三个小按钮挤在第三列）——这与 6.2.7 的 **Table 布局**用的是同一套 `rowspan`/`colspan` 思路。

#### 6.5 其他组件及实现功能

##### 6.5.1 使用 Ext.ProgressBar 创建进度条

1. 直接创建该对象并将它添加到指定容器中显示即可。创建 `Ext.ProgressBar` 时可指定如下选项：

| 选项 | 说明 |
|---|---|
| `text` | 指定进度条上显示的文本内容 |
| `textEl` | 指定将进度条文本显示在 `textEl` 元素上，而不是直接显示在进度条上 |

2. 进度条有两种用法：
   - ① **显示任务完成进度**：随着任务完成，调用进度条的 **`updateProgress()`** 方法更新进度即可；
   - ② **显示系统等待状态**：调用进度条的 **`wait()`** 方法指定进度条需要等待多久完成即可。`wait()` 可指定如下选项：

| 选项 | 说明 |
|---|---|
| `interval` | 每隔多长时间更新一次进度 |
| `duration` | 指定进度条显示多长时间 |
| `increment` | 进度条被分作 `increment` 段，该数值越大增长效果越细腻，**默认 10** |
| `fn` | 等待结束后的回调函数 |

```html
<body>
<script type="text/javascript">
	Ext.onReady(function() {
		// 创建一个充足执行的模拟任务来更新pbar进度条的进度值
		// pbar代表要进度的进度条，count代表要更新的次数
		var mockTask = function(pbar, btn, count, cb) {
			// 代表已经执行的次数
			var complete = 0;
			// 禁用该按钮(dom是返回对应的HTML)
			btn.dom.disabled = true;
			var task = {
				run: function() {
					// i代表任务完成的百分比
					var i = ++complete/count;
					// 更新进度条
					pbar.updateProgress(i, "已经完成 "+Math.round(100*i)+'%...');
					// complete>count代表任务已经完成
					if (complete >= count) {
						btn.dom.disabled = false;
						cb.call();
					}
				},
				// 每隔1s执行一次
				interval: 200,
				// 重复次数
				repeat: count
			};
			// 启动重复执行的任务 
			Ext.TaskManager.start(task);
		};
		// 创建进度条
		var pbl = Ext.create('Ext.ProgressBar', {
			id: 'pbl',
			text: '任务进行中...'
		});
		var btn1 = Ext.get('btn1');
		btn1.on('click', function() {
			// 更新p1text元素的文本内容
			Ext.fly('p1text').update('<b>任务执行中...</b>');
			/*
			     如果pbar1进度条没有渲染出来，将它渲染到p1元素中
			   指定用户单击按钮时才将第1个进度条显示出来，任务完成时将其隐藏
			*/
			if (!pbl.rendered) {
				pbl.render('p1');
			} else { // 如果已经渲染过进度条，直接显示
				pbl.show();
			}
			// 使用mockTest更新进度条
			mockTask(pbl, Ext.get('btn1'), 20, function() {
				pbl.reset(true);
				// 更新pltext组件的文本
				Ext.fly('p1text').update('任务完成').show();
			});
		});
	});
</script>
<button id="btn1">单击显示进度条</button>
<div id="p1text">显示任务完成的状态</div>
<div id="p1" style="width:400px"></div>
</body>
```

> [!note] 这个例子把第 5 章的知识全串起来了
> `Ext.get()` / `Ext.fly()`（5.4.1，注意 fly 不能缓存）、`Ext.TaskManager.start({run, interval, repeat})`（5.7.5）、`rendered` 属性 + `render(el)` / `show()`、`update()`、`reset(true)`、`setOpacity()`（见 6.5.2）。**`pbl.rendered` 判断「是否已渲染」**是延迟渲染的常用技巧。

> [!warning] 原文笔误
> 注释中「创建一个**充足**执行的模拟任务」应为「**重复**执行」；「使用 mockTest 更新进度条」应为 `mockTask`（函数名前后不一致）；「更新 pltext 组件的文本」应为 `p1text`。

##### 6.5.2 使用 Ext.slider.Single 创建滑动条

1. 直接创建该对象即可。可指定如下选项：

| 选项 | 说明 |
|---|---|
| `width` / `height` | 滑动条宽度 / 高度 |
| `minValue` / `maxValue` | 最小值 / 最大值 |
| `increment` | 每次滑动滑块时改变的步长 |
| `filedLabel` | 为滑动条指定标签（**原文拼写，正确应为 `fieldLabel`**） |
| `hideLabel` | 指定隐藏标签 |
| `tipText` | `function(thumb)`，指定自定义的提示信息 |
| `useTips` | 是否显示默认提示 |
| `vertical` | 是否垂直滑动条（**必须有 `height` 属性**） |

2. 两个事件：

| 事件 | 说明 |
|---|---|
| `change` | 拖动滑块时**不断**触发 |
| `changecomplete` | 滑动**完成**时触发 |

```javascript
Ext.onReady(function() {
	Ext.DomHelper.append(Ext.getBody(),'<div id="a" style="width:40px;height:40px;background-color:red;"></div>');
	Ext.create('Ext.slider.Single', {
		renderTo: Ext.getBody(),
		width: 360,
		minValue:0,
		maxValue: 100,
		fieldLabel: '滑动条标签',
		useTips: true, // 默认提示是滑动条所在的百分比
		increment: 10,
		vertical: true,// 垂直滑动条,必须有height属性
		height: 100,
		tipText: function(thumb) {
			// thumb.value也是滑动条所在的百分比
			return Ext.String.format('当前值:{0}', thumb.value);
		},
		listeners: {
			change:function(slider, newValue, thumb) {
				// 改变div背景色
				Ext.get('a').setOpacity(newValue/100);
			},
			changecomplete: function(slider, newValue, thumb) {
				alert(newValue);
			}
		}
	});
});
```

> [!warning] 原文笔误
> ① 选项表写 **`filedLabel`**，示例代码写的是正确的 **`fieldLabel`**；② 「改变的**补长**」应为「**步长**」；③ 同时写了 `width: 360` 与 `vertical: true`，垂直滑动条实际起作用的是 `height`。

> [!tip] `change` vs `changecomplete`
> 需要实时联动（如示例中用 `setOpacity(newValue/100)` 实时改变透明度）用 `change`；只关心最终值（如弹窗、发请求）用 `changecomplete`，可避免高频触发。

##### 6.5.4 使用 Ext.Img 创建图片

1. `Ext.Img` 只是生成 `<img/>` 标签显示图片。创建该对象后，可以调用该对象的方法改变它的状态。

```javascript
Ext.onReady(function() {
	var img = Ext.create('Ext.Img', {
		src: 'a.jpg',
		//使用div包裹该图片，如果不使用div包裹，那么按钮出现在图片右侧，否则出现在下面
		autoEl: 'div', 
		renderTo: Ext.getBody()
	});
	Ext.create('Ext.button.Button', {
		text: '改变图片',
		renderTo: Ext.getBody(),
		handler: function(e) {
			// 改变图片
			img.setSrc('http://www.crazyit.org/logo.jpg');
		}
	});
});
```

> [!note] `autoEl: 'div'` 的作用
> 指定用 `<div>` 包裹图片，影响后续组件的排列位置：不包裹时按钮出现在图片**右侧**，包裹后按钮出现在**下面**。

> [!warning] 语料缺失：缺 6.5.3
> 原文从 **6.5.2 直接跳到 6.5.4**，6.5.3 缺失（语料抽取遗漏）。按常见 ExtJS 章节编排，该处可能是「使用 `Ext.ToolTip` 创建提示框」一类内容，**笔记不臆造**。

##### 6.5.5 使用 Ext.Editor 创建编辑器

1. `Ext.Editor` 可以把其他元素（如 `<div>`）转换成可编辑元素（**其实是在该元素内部创建一个编辑器**）。使用只要两个步骤：
   - ① 创建 `Ext.Editor` 对象；
   - ② 调用 `Ext.Editor` 对象的 **`startEdit()`** 方法即可把指定元素变成可编辑元素。
2. 创建 `Ext.Editor` 的选项：

| 选项 | 说明 | 默认 |
|---|---|---|
| `field` | 指定该编辑器底层实际使用哪种编辑器，通常是一个表单域 | `Ext.form.field.Field` |
| `completeOnEnter` | 按下回车键是否代表输入完成 | `true` |
| `cancelOnEsc` | 输入时按下 Esc 键是否结束编辑 | `true` |
| `swallowKeys` | 处理 `keydown`、`keypress` 事件，保证该事件不会传播 | — |
| `revertInvalid` | 输入完成且校验失败时，是否自动恢复之前的值 | `true` |
| `ignorNoChange` | 输入的值与之前完全相同时，是否忽略编辑操作（不保存、不激发事件） | `false` |
| `updateEl` | 编辑完成且校验通过时，是否用输入值更新被编辑元素 | `true` |

```html
<body>
<script type="text/javascript">
	Ext.onReady(function() {
		// 创建文本编辑器
		var textEditor = new Ext.Editor({
			updateEl: true,
			field: {
				xtype: 'textfield'
			}
		});
		// 创建时间编辑器
		var timeEditor = new Ext.Editor({
			updateEl: true,
			field: {
				xtype: 'timefield'
			}
		});
		// 创建数值编辑器
		var numberEditor = new Ext.Editor({
			updateEl: true,
			field: {
				xtype: 'numberfield'
			}
		});
		var a = Ext.get('a');
		// 指定当用户双击该组件时，开始编辑该组件
		a.on('dblclick', function(e) {
			textEditor.startEdit(a);
		});
		var b = Ext.get('b');
		b.on('dblclick', function(e) {
			timeEditor.startEdit(b);
		});
		var c = Ext.get('c');
		c.on('dblclick', function(e) {
			numberEditor.startEdit(c);
		});
	});
</script>
<div id='a'>a</div>
<div id='b'>b</div>
<div id='c'>c</div>
</body>
```

> [!note] 就地编辑（Edit-in-place）的思路
> 普通 `<div>` + `dblclick` 事件 → `editor.startEdit(元素)` → 元素内生成一个表单域 → 回车完成 / Esc 取消 → `updateEl: true` 时把值写回元素。这正是后面 6.8 Grid **CellEditing / RowEditing 插件**的底层原理。

> [!warning] 原文笔误
> ① `swallowKeys` 说明中的 **`keydonw`** 应为 `keydown`；② `ignorNoChange` 官方拼写为 **`ignoreNoChange`**（少了 e）；③ 示例用 `new Ext.Editor({...})` 而非 `Ext.create`，两种都可以，但与全书其他示例风格不一致。

#### 6.6 表单

> [!abstract] ExtJS 表单的 5 个优点
> ① **与生俱来支持 Ajax**；② 功能强大；③ **输入校验**；④ 良好的布局；⑤ 一致的界面风格。

##### 6.6.1 使用 Ext.form.Panel 与 Ext.form.Basic 创建表单

1. `Ext.form.Panel` 是一个表单面板，它**继承了 `Ext.panel.Panel`，因此也是一个容器**。默认采用 **`Ext.layout.container.Anchor`** 作为布局管理器，同样支持 `title` 以及上、下、左、右配置工具条。
2. 定义 `Ext.form.Panel` 时的基本配置选项：

| 选项 | 说明 |
|---|---|
| `errorReader` | 指定一个 `Ext.data.reader.Reader` 对象，用于读取服务器响应的**错误信息** |
| `method` | 提交请求的方式，POST 或 GET |
| `reader` | 指定一个 `Ext.data.reader.Reader` 对象，当表单以 `load` 方式提交时，负责读取服务器响应数据 |
| `standardSubmit` | 设为 true 时**不再以 Ajax 方式提交表单**（默认为 Ajax 方式） |
| `timeout` | 超时时间，**默认 30 秒** |
| `trackResetOnLoad` | 设为 true 时，调用 `reset()` 会恢复到最近一次 `load()` 或 `setValues()` 的状态，而不是表单创建时的状态。**默认 false** |
| `url` | 提交请求的 URL 地址 |
| `waitMsgTarget` | 在哪个 HTML 元素上显示等待消息，**默认使用 `Ext.window.MessageBox` 显示** |
| `waitTitle` | 提交请求后的等待消息 |
| `fieldDefaults` | 为所有表单控件设置默认选项 |

3. 当开发者创建 `Ext.form.Panel` 时，**ExtJS 自动创建 `Ext.form.Basic`**，它负责管理所有表单控件的输入校验、表单提交、表单 loading 等服务。
4. `Ext.form.Basic` 支持的常用事件：

| 事件 | 说明 |
|---|---|
| `beforeaction` | 提交表单之前触发，**该函数返回 false 即可阻止表单提交** |
| `actionfailed` | 表单提交失败时触发 |
| `actioncomplete` | 表单提交完成时触发 |
| `validatychange` | 整个表单的有效性发生改变时触发（**原文拼写，正确应为 `validitychange`**） |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		title:'简单表单',
		bodyPadding: 5,
		width: 350,
		// 使用全路径
		url: 'http://localhost:8080/MyAjax/loginPro',
		method: 'POST',
		layout: 'anchor', // 默认布局
		// 设置表单控件默认沾满整个容器
		defaults: {
			anchor: '100%'
		},
		// 设设表单组件的默认类型
		defaultType: 'textfield',
		// 为所有表单控件设置默认属性
		fieldDefaults: {
			labelAlign: 'left',
			labelWidth: 100
		},
		items: [
		   {
			   fieldLabel: '用户名',
			   name: 'name',
			   allowBlank: false
		   },
		   {
			   fieldLabel: '密码',
			   name: 'passwd',
			   allowBlank: false
		   }
		],
		// 为表单设置按钮
		buttons: [
		   {
			   text: '重设',
			   handler: function() {
				   this.up('form').getForm().reset();
			   }
		   },
		   {
			   text: '提交',
			   formBind: true, // 只有当表单输入校验通过时，该按钮才可用
			   disabled: true, // 设置该按钮不可用 
			   // 单击按钮的事件函数
			   handler: function() {
				   // 获取表单，实际返回的是Ext.form.Basic对象
				   var form = this.up('form').getForm();
				   // 如果表单输入校验通过
				   if (form.isValid()) {
					   // Ajax方式提交
					   form.submit({
						   // 提交成功，第一个参数是Ext.form.Basic对象
						   // 第二个参数是Ext.acion.Action
						   success: function(form, action) {
							   alert(action.result.msg);
						   },
						   // 提交失败
						   failure: function(form, action) {
							   alert(action.result.msg);
						   }
					   });
				   }
			   }
		   }
		],
		renderTo: Ext.getBody()
	})
});
```

> [!note] 表单提交的固定四步（必背）
> 1. `this.up('form')` 由按钮向上找到表单 Panel；
> 2. `.getForm()` 取到 **`Ext.form.Basic`** 对象；
> 3. `form.isValid()` 做整表校验；
> 4. `form.submit({success, failure})` 以 **Ajax** 方式提交，`action.result` 就是服务器返回的 JSON 解析结果。

> [!warning] 原文笔误
> ① 事件名 **`validatychange`** 应为 `validitychange`；② 注释中 `Ext.acion.Action` 应为 `Ext.form.action.Action`；③ 注释「**设设**表单组件的默认类型」为重复字；④ `defaultType: 'textfield'` 让 `items` 里无需每项都写 `xtype`。

##### 6.6.2 配置输入校验选项

1. 在 `fieldDefaults` 中可配置校验选项，如 `allowBlank: false`（不允许为空）。其他校验选项：

| 选项 | 说明 |
|---|---|
| `minLength` / `maxLength` | 输入字符串的最小 / 最大长度 |
| `regex` | 输入的字符串必须匹配该正则表达式 |
| `regexText` | 配合 `regex` 指定校验失败的信息 |
| `pollForChanges` | 是否周期性对表单执行输入校验检查，**默认 false**；设为 true 时 ExtJS 每隔 `pollInterval` 毫秒对所有控件校验一次 |
| `validateOnChange` | 每当控件值改变时是否自动执行校验，**默认 true** |
| `checkChangeEvents` | 指定哪些事件算「值发生了改变」。IE 默认 `['change','propertychange']`；其他浏览器默认 `['change','input','textInput','keyup','dragdrop']` |
| `formBind` | 为 true 时，表单校验失败该组件自动变不可用，表单有效时自动变可用 |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		title:'简单表单',
		bodyPadding: 5,
		width: 350,
		// 使用全路径
		url: 'http://localhost:8080/MyAjax/loginPro',
		method: 'POST',
		layout: 'anchor', // 默认布局
		// 设置表单控件默认沾满整个容器
		defaults: {
			anchor: '100%'
		},
		// 设设表单组件的默认类型
		defaultType: 'textfield',
		// 为所有表单控件设置默认属性
		fieldDefaults: {
			labelAlign: 'left',
			labelWidth: 100
		},
		items: [
		   {
			   fieldLabel: '用户名',
			   name: 'name',
			   allowBlank: false,
			   minLength: 4,
			   maxLength: 8
		   },
		   {
			   fieldLabel: '电话',
			   name: 'phone',
			   allowBlank: false,
			   regex: /^020\-\d{8}$/, //正则表达式校验
			   regexText: '输入格式必须是020-xxxxx'
		   }
		],
		// 为表单设置按钮
		buttons: [
		   {
			   text: '重设',
			   handler: function() {
				   this.up('form').getForm().reset();
			   }
		   },
		   {
			   text: '提交',
			   formBind: true, // 只有当表单输入校验通过时，该按钮才可用
			   disabled: true // 设置该按钮不可用 
		   }
		],
		renderTo: Ext.getBody()
	})
});
```

> [!warning] `formBind: true` 必须配合 `disabled: true`
> 「提交」按钮写 `formBind: true` 的同时还要写 **`disabled: true`**（初始不可用），之后由表单校验状态自动切换可用/不可用。只写 `formBind` 不写 `disabled`，初始状态会是可用。

##### 6.6.3 使用 vtype 选项配置输入校验

1. 通过为表单控件的 **`vtype`** 选项指定 `Ext.form.field.VTypes`，可支持更复杂的校验规则。ExtJS 默认支持如下校验器：

| vtype | 说明 |
|---|---|
| `alpha` | 字母校验器：只能包含**半角字母和下画线** |
| `alphanum` | 字母、数字校验器：只能包含半角字母、数字和下划线 |
| `email` | E-mail 校验器 |
| `url` | URL 校验器 |

2. 还可以创建**自定义校验器**：只需要为 `Ext.form.field.VTypes` 增加一个方法即可。例如增加 `abc` 方法，就表明增加了一个名为 `abc` 的校验；还可以通过 **`abcText`** 指定校验失败后的提示信息，**`abcMask`** 表明表单只能输入哪些字符。

```javascript
Ext.onReady(function() {
	var timeTest = /^([1-9]|1[0-9]):([0-5][0-9])(\s[a|p]m)$/i;
	// 定义一个自定义校验器：time
	Ext.apply(Ext.form.field.VTypes, {
		time: function(val, field) {
			return timeTest.test(val);
		},
		timeText: '时间无效,必须输入"12:34 PM"格式',
		timeMask: '/[\d\s:amp]/i'			
	});
	// 创建表单
	Ext.create('Ext.form.Panel', {
		title:'简单表单',
		bodyPadding: 5,
		width: 350,
		url: 'http://localhost:8080/MyAjax/loginPro',
		method: 'POST',
		layout: 'anchor',
		defaults: {
			anchor: '100%'
		},
		defaultType: 'textfield',
		fieldDefaults: {
			labelAlign: 'left',
			labelWidth: 100
		},
		items: [
		  {
			  fieldLabel: '用户名',
			  name: 'name',
			  allowBlank: false,
			  vtype: 'alpha'
		  },
		  {
			  fieldLabel: '密码',
			  name: 'passwd',
			  allowBlank: false,
			  vtype: 'alphanum'
		  },
		  {
			  fieldLabel: '电子邮件',
			  name: 'email',
			  allowBlank: false,
			  vtype: 'email'
		  },
		  {
			  fieldLabel: '时间',
			  name: 'addTime',
			  allowBlank: false,
			  vtype: 'time'
		  }			  
		],
		buttons: [
				   {
					   text: '重设',
					   handler: function() {
						   this.up('form').getForm().reset();
					   }
				   },
				   {
					   text: '提交',
					   formBind: true, // 只有当表单输入校验通过时，该按钮才可用
					   disabled: true // 设置该按钮不可用 
				   }
				],
		renderTo: Ext.getBody()		    
	});
});
```

> [!tip] 自定义 vtype 的三件套命名规则
> 以 `time` 为例：校验函数 `time(val, field)` + 失败提示 `timeText` + 输入掩码 `timeMask`。**名字必须严格是「vtype 名 + Text / Mask」**，否则 ExtJS 找不到提示信息。这里用的 `Ext.apply` 正是 5.2.4 的内容。

> [!warning] 原文笔误
> 正文写 `Ext.form.field.Vtypes`，示例代码写 `Ext.form.field.VTypes`，**正确为 `VTypes`**。

##### 6.6.4 使用 Ext.form.action.Submit 提交表单

1. ExtJS 使用 **`Ext.form.action.Action`** 代表对表单执行的动作。当表单调用 `submit()`、`load()` 或 `doAction()` 方法时，**该方法参数的属性将会作为 `Ext.form.action.Action` 的配置选项**。
2. 常用的 `Ext.form.action.Action` 选项：

| 选项 | 说明 |
|---|---|
| `failure` | 动作失败时的回调 |
| `success` | 执行动作成功的回调 |
| `form` | 指定执行动作的表单（哪个表单调用 `submit()`/`load()`/`doAction()`，就代表哪个表单） |
| `headers` | 为请求增加额外的请求头 |
| `method` | POST 或 GET，**默认使用表单定义时的 method** |
| `params` | 提交时增加的额外参数 |
| `reset` | 设为 true，提交成功后表单自动触发 `reset()` |
| `scope` | 指定 `success`、`failure` 回调的范围 |
| `submitEmptyText` | 设为 true，值为空字符串的表单控件也会被提交 |
| `timeout` | 本次提交的超时时间 |
| `url` | 提交的 URL，**默认使用表单定义的 url** |
| `waitMsg` / `waitTitle` | 等待消息（原文未展开说明） |

3. 一般不使用 `Ext.form.action.Action` 本身提交请求，而是用它的子类。子类关系：

```mermaid
graph TD
    A[Ext.form.action.Action] --> B[Ext.form.action.Submit]
    A --> C[Ext.form.action.Load]
    B --> D[Ext.form.action.StandardSubmit]
    B --> E[Ext.form.action.DirectSubmit]
    C --> F[Ext.form.action.DirectLoad]
```

4. 当表单使用 `submit()` 提交时，**默认使用 `Ext.form.action.Submit`**。它还有一个额外选项：
   - **`clientValidation`**：指定是否使用客户端校验，**默认 true**。
5. 如果请求失败，需要获取更详细的错误信息，可通过 `Ext.form.action.Action` 的 **`failureType`** 属性判断，该属性可能返回：

| failureType | 含义 |
|---|---|
| `Ext.form.action.Action.CLIENT_INVALID` | **客户端校验失败** |
| `Ext.form.action.Action.CONNECT_FAILURE` | 服务器资源出错，包括资源不存在、资源运行错误等 |
| `Ext.form.action.Action.LOAD_FAILURE` | 加载服务器数据出错，包括响应数据 `success` 为 false，或响应 `data` 中没有对应 field 值 |
| `Ext.form.action.Action.SERVER_INVALID` | 服务器返回错误信息，当响应数据的 `success` 属性为 false 时导致 |

```javascript
function failureHandler = function(form, action) {
	switch(aciton.failureType) {
		case Ext.form.action.Action.CLIENT_INVALID:
			alert('1');
			break;
		case Ext.form.action.Action.CONNECT_FAILURE:
			alert('2');
			break;
	    case Ext.form.action.Action.LOAD_FAILURE:
			alert('3');
			break;		
	}
}
Ext.create('Ext.form.Panel', {
	....
	buttons: [
	  {
		text:'提交',
		formBind: true,
		disabled: true,
		handler: function() {
			var form = this.up('form').getForm();
			if (form.isValid()) {
				form.submit({
					url: 'xxx.jsp'
					success: function(form, action) {...}
					failure: failureHandler;
				})
			}
		}
	  }
	]
}	
```

> [!warning] 原文示例代码有三处致命笔误（照抄必然报错）
> ① `function failureHandler = function(...)` 语法错误，应为 **`var failureHandler = function(...)`**；② `switch(aciton.failureType)` 中 **`aciton`** 应为 `action`；③ `form.submit({...})` 的对象里 `url: 'xxx.jsp'` 后**少了逗号**，`failure: failureHandler;` 的**分号应为逗号**。此外 `....` 与 `}` 末尾的括号也是省略/缺失。复习时请以修正后的写法为准。

> [!note] failureType 与 6.6.1 的 success/failure 回调关系
> `failure` 回调的第二个参数 `action` 上挂着 `failureType`（失败类型）与 `result`（服务器响应解析后的对象）。判断顺序通常是：**先看是不是客户端校验失败，再看是不是连不上，最后才是服务器返回的业务错误**。

##### 6.6.5 使用 Ext.form.action.Load 为表单装载数据

1. 它**并不是用于提交数据**，而是用于从指定 URL 加载服务器响应。因此使用 `Ext.form.action.Load` 时应该通过 **`params`** 指定请求参数，ExtJS 自动将服务器响应数据显示在对应的表单控件中。调用表单的 **`load()`** 方法时，使用的就是 `Ext.form.action.Load` 对象。

```javascript
Ext.onReady(function() {
	var itemHandler = function(item, e) {
		Ext.getCmp('bookForm').load({
			params: {bookId: item.value},
			failure: function(form, action) {
				alert(action.result?action.result.msg:'服务器响应错误');
			}
		})
	}
	// 创建表单
	Ext.create('Ext.form.Panel', {
		id: 'bookForm',
		title:'简单表单',
		bodyPadding: 5,
		width: 350,
		url: 'http://localhost:8080/MyAjax/getBook',
		method: 'POST',
		layout: 'anchor',
		defaults: {
			anchor: '100%'
		},
		defaultType: 'textfield',
		fieldDefaults: {
			labelAlign: 'left',
			labelWidth: 100
		},
		items: [
		  {
			  fieldLabel: '用户名',
			  name: 'name',
			  readOnly: true
		  },
		  {
			  fieldLabel: '作者',
			  name: 'author',
			  readOnly: true
		  },
		  {
			  fieldLabel: '价格',
			  name: 'price',
			  readOnly: true
		  }		  
		],
		bbar: [
		  {xtype: 'tbfill'},
		  {
			  text:'选择图书',
			  xtype:'splitbutton',
			  widht:100,
			  menu:[
				{text:'图书1',value:1, handler:itemHandler},
				{text:'图书2',value:2, handler:itemHandler},
				{text:'图书3',value:3, handler:itemHandler},
			  ]
		  }
		],
		renderTo: Ext.getBody()		    
	});
});
```

2. 服务器响应的数据应该满足如下格式：

```javascript
{
	"success":true,
	"data": {
	   name:"疯狂java",
	   author: "李刚",
	   price: 109
	}
}
```

> [!note] 响应格式与字段回填的对应关系
> `success` 决定走 success 还是 failure 回调；**`data` 对象里的 key 必须与表单控件的 `name` 一一对应**（`name`/`author`/`price`），ExtJS 才能自动回填。这与 6.7 中 `Reader` 的 `root`/`successProperty` 是同一套约定。

> [!warning] 原文笔误
> ① `widht:100` 应为 **`width:100`**；② `failure` 回调里 `action.result?...:...` 的三元写法依赖 `result` 可能为 `undefined`（服务器无响应时），这个防御式写法值得记住。

##### 6.6.6 使用 Ext.form.action.StandardSubmit 提交表单

1. 如果将表单的 **`standardSubmit`** 选项设为 true，ExtJS 将会以**传统方式**提交表单：即提交表单会**丢弃当前页面的全部内容**，当服务器响应到达时，浏览器自动装载并显示服务器响应。

> [!warning] 什么时候用 StandardSubmit
> 需要**文件上传**（见 6.6.x 的 File 字段）或需要服务器返回整个新页面时，才退化为传统提交。**只要设了 `standardSubmit: true`，就不再是 [[Ajax]] 异步提交**——这是本节与全书主线的关键分界。

> [!warning] StandardSubmit 与服务器响应的匹配
> 对于普通的 `Ext.form.Panel` 提交时如果加入 `standardSubmit: true`，服务器仍然返回一个 **JSON 数据**，则页面就直接显示这段 JSON；**因此服务器此时应该返回整个页面的源码**。

##### 6.6.7 单行文本框、密码框

1. ExtJS 使用 **`Ext.form.field.Text`** 代表单行文本框、密码框等。可以指定一个 `inputType` 选项，它的取值与 HTML 的 `<input/>` 标签支持的值完全相同，支持 `text`、`password`、`radio` 等，**默认为单行文本框**。一般只指定 `password`，对于其他类型 ExtJS 有其他类支持。
2. `Ext.form.field.Text` 支持的选项：

| 选项 | 说明 |
|---|---|
| `id` | 为表单控件指定 ID |
| `name` | 指定 `name` 属性值，**该属性值将作为请求参数名** |
| `fieldLabel` | 为该表单控件指定标签 |
| `readOnly` | 指定是否为只读 |
| `inputType` | 指定该 `<input/>` 元素的类型 |
| `emptyText` | 用户没有输入时的提示信息 |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		id: 'bookForm',
		title:'简单表单',
		bodyPadding: 5,
		width: 350,
		renderTo: Ext.getBody(),
		items: [
		   {
			   xtype:'textfield',
			   name: 'name',
			   fieldLabel: '用户名',
			   emptyText: '请输入用户名',
			   allowblank: false,
		   },
		   {
			   xtype:'textfield',
			   name: 'passwd',
			   inputType: 'password',
			   fieldLabel: '密码',
			   emptyText: '请输入密码',
			   vtype: 'alphanum'
		   }
		]
	});
});
```

> [!warning] 原文笔误
> ① 选项表写 **`fieldLable`**，正确为 `fieldLabel`；② 示例代码写 **`allowblank: false`**，正确为 **`allowBlank: false`**（大小写错了校验会失效）；③ 第一个字段末尾多了一个逗号（ExtJS 容错，但 IE 旧版本可能报错）。

##### 6.6.8 使用 Ext.form.field.Number 创建数值框

1. 该控件代表**只能输入数字**的文本框，可额外指定如下选项：

| 选项 | 说明 |
|---|---|
| `minValue` | 该文本框能接受的最小数值 |
| `maxValue` | 该文本框能接受的最大数值 |
| `allowDecimals` | 指定该文本框是否可以使用小数（**原文写作 `allowDcimals`**） |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		id: 'bookForm',
		title:'简单表单',
		bodyPadding: 5,
		width: 350,
		renderTo: Ext.getBody(),
		items: [
		   {
			   xtype:'numberfield',
			   anchor: '100%',
			   name: 'minPrice',
			   fieldLabel: '用户名',
			   value: 40,
			   maxValue:50,
			   minValue:10
		   }
		],
		buttons: [
		   {
			   text: '减小',
			   handler: function() {
				   // 获取minPrice组件使用spinDown()方法减小数值输入框的值
				   // 增加使用spinUp()
				   this.up('form').down('[name=minPrice]').spinDown();
			   }
		   }
		]
	});
});
```

> [!tip] 组件查询的两个利器
> `this.up('form')` **向上**找表单，`this.up('form').down('[name=minPrice]')` **向下**按属性定位控件——这比 `Ext.getCmp(id)` 更灵活，不必给每个控件都起 id。方法 `spinUp()` / `spinDown()` 直接用代码增减数值框的值。

##### 6.6.9 使用 Ext.form.field.Date 创建日期选择框

1. 该组件生成一个日期选择框，可指定的额外选项：

| 选项 | 说明 |
|---|---|
| `minValue` / `maxValue` | 最小 / 最大日期 |
| `disabledDays` | 指定星期几不允许选择。例如 `[1, 2]` 表明**周一、周二**不允许选择 |
| `disabledDates` | 指定哪些日期不允许选择，**支持通配符** |
| `format` | 指定解析日期字符串的格式 |
| `altFormats` | 指定解析日期字符串的**候选格式**。当 `format` 指定的格式不符合时该选项生效 |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		renderTo: Ext.getBody(),
		width: 300,
		bodyPadding: 10,
		items: [
		   {
			   xtype: 'datefield',
			   anchor: '100%',
			   name: 'fromDate',
			   fieldLabel: '开始日期',
			   minValue: '2014/12/20',
			   maxValue: new Date(), // 当天 
			   disabledDays: [1,2],
			   format: 'm-d-Y',
			   /*
				用竖线分隔表示多种格式，不定义该选项
				由于format是'm-d-Y'，所以会导致
				无法支持minValue
			   */
			   altFormats: 'Y,m,d|Y/m/d' 
		   },
		   {
			   xtype: 'datefield',
			   anchor: '100%',
			   name: 'fromDate',
			   fieldLabel: '结束日期',
			   minValue: new Date(),
			   disabledDates: ['09-16', '09-20'], // 9月16、20日不可选择
			   format: 'm-d-Y'
		   }
		]
	});
});
```

> [!warning] 原文笔误 / 易错点
> ① 正文中 `disabledDays: [1，2]` 使用了**全角逗号**；② 两个字段的 `name` 都是 `fromDate`（重复，提交时会互相覆盖），应为 `fromDate` / `toDate`；③ 注释说明很关键：**`minValue: '2014/12/20'` 的格式是 `Y/m/d`，而 `format` 是 `m-d-Y`，若不定义 `altFormats` 就无法解析 minValue**。

##### 6.6.10 使用 Ext.form.field.Spinner 创建微调选择框

1. 它生成的控件类似 `Ext.form.field.Number`，但与它不同的是**该控件一般不直接使用，而是用于被继承**。
2. 开发者定义继承它的子类，并**为 `onSpinUp` 和 `onSpinDown` 两个事件绑定处理函数**，就可控制用户单击「向上按钮」「向下按钮」改变微调选择框的值。

```javascript
Ext.onReady(function() {
	Ext.define('Ext.ux.ArraySpinner', {
		extend: 'Ext.form.field.Spinner',
		alias: 'widget.arrayspinner',
		onSpinUp: function() {
			var me = this;
			if (!me.readOnly) {
				var val = Ext.Array.indexOf(me.array, me.getValue());
				val = val > 0 ? val : 0;
				// 如果val索引还不是数组最小索引
				if (val > 0) {
					val--;
				}
				// 将数组元素的值设为该控件的值
				me.setValue(me.array[val]);
			}
		},
		onSpinDown: function() {
			var me = this;
			if (!me.readOnly) {
				var val = Ext.Array.indexOf(me.array, me.getValue());
				if (val < me.array.length-1) {
					val++;
				}
				// 将数组元素的值设为该控件的值
				me.setValue(me.array[val]);
			}				
		}
	});
	
	
	Ext.create('Ext.form.Panel', {
		renderTo: Ext.getBody(),
		width: 300,
		bodyPadding: 10,
		items: [
		   {
			   // 使用Ext.define中的alias选项
			   xtype: 'arrayspinner',
			   fieldLabel: '选择图书',
			   array: [
				  'java',
				  'xml',
				  'webservice',
				  'hadoop'
			   ]
		   }
		]
	});
});
```

> [!note] 这个例子复习了第 5 章的自定义类写法
> `Ext.define(..., {extend: ..., alias: 'widget.arrayspinner'})` → 之后就能用 `xtype: 'arrayspinner'` 声明式创建（5.2.5）。`alias` 前缀必须是 **`widget.`**，这正是 ExtJS 把类名和 xtype 关联起来的机制。

> [!warning] 原文笔误与逻辑说明
> ① 正文「**并未** onSpinUp 和 onSpinDown 两个事件绑定处理函数」应为「**并为**」；② 示例中 `onSpinUp` 是 `val--`（索引往前），`onSpinDown` 是 `val++`（索引往后），即「向上」对应数组中前一个元素——与原书数组 `['java','xml','webservice','hadoop']` 的排列方向有关，照抄时注意方向是否符合预期。

##### 6.6.11 使用 Ext.form.field.TextArea 创建文本域

1. 该控件生成一个多行文本域，用于代替 HTML 的 `<textarea/>` 控件。它支持除 `Ext.form.field.Text` 之外的额外选项：

| 选项 | 说明 |
|---|---|
| `grow` | 为 true 时，文本域内容增加时高度自动增加 |
| `growMin` | `grow` 为 true 时，文本域所能增加的**最小**高度 |
| `growMax` | `grow` 为 true 时，文本域所能增加的**最大**高度 |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		renderTo: Ext.getBody(),
		width: 300,
		bodyPadding: 10,
		items: [
		   {
			   xtype: 'textareafield',
			   fieldLabel: '留言内容',
			   anchor: '100%', // 占父容器宽度100%
			   grow: true,
				// 即如果小于该高度时，滚动条不会出现,
				// 即一屏显示所有信息，文本域自动增加高度
			   growMin: 60, 
			   growMax: 300
		   }
		]
	});
});
```

##### 6.6.12 使用 Ext.form.field.HtmlEditor 创建富文本编辑器

1. 用于在页面上创建富文本编辑器。**该组件上方有一条格式工具条，但必须通过 `Ext.tip.QuickTipManager` 初始化后，才默认显示**。该控件的选项：

| 选项 | 说明 | 默认 |
|---|---|---|
| `enableAlignments` | 是否显示文本对齐按钮 | true |
| `enableColors` | 是否显示字体、背景颜色按钮 | true |
| `enableFonts` | 是否显示选择字体的下拉菜单 | true |
| `enableFontSize` | 是否显示设置字号的按钮 | true |
| `enableFormat` | 是否显示设置字体格式的按钮 | true |
| `enableLinks` | 是否显示添加超链接的按钮 | true |
| `enableLists` | 是否显示「编号、列表」按钮 | true |

```javascript
Ext.onReady(function() {
	// 初始化QuickTips提示
	Ext.tip.QuickTipManager.init();
	new Ext.form.Panel({
		title: 'test',
		widht: 600,
		height: 250,
		bodyPadding: 5,
		renderTo: Ext.getBody(),
		frame: true,
		items: {
			xtype:'htmleditor',
			anchor: '100%',
			name: 'content'				
		}
	});
});
```

> [!warning] 两个必须记住的点
> ① **`Ext.tip.QuickTipManager.init()`** 不调用的话，工具条按钮的提示不会出现；② 示例中的 **`widht: 600`** 是原文笔误（应为 `width`），此笔误在本章多次出现（6.6.5、6.6.13）。

##### 6.6.13 使用 Ext.form.field.File 上传文件

1. 用于生成一个上传域控件。**由于没有跨浏览器方式修改文件上传组件的值，因此该组件没有 `setValue()` 方法，只有 `getValue()`**，其返回值取决于底层浏览器实现：有些浏览器只返回文件名，有些返回全路径，有些返回伪路径。
2. **标准 Ajax 方式（即通过 XMLHttpRequest 的方式）不能直接完成文件上传**，因此该控件底层会**添加隐藏的 `<iframe/>` 标签**完成文件上传：
   - 当表单面板内包含文件上传域控件时，表单内部的 `Ext.form.Basic` 对象的 **`hasUpload()` 返回 true**；
   - `Ext.form.Basic` 自动生成隐藏的 `<form/>` 元素，该元素**只能以传统文件上传的方式提交请求**；
   - 使用隐藏的 `<iframe/>` 作为提交请求的 `target`，当服务器响应到来且处理完成后，ExtJS **自动删除该 `<iframe/>` 元素**。
3. 由于使用 `<iframe/>` 作为提交请求的 target，服务器响应将由浏览器负责解析并创建 iframe 内的 document 对象，**因此如果打算使用 [[JSON]] 响应，一样要将服务器响应类型设为 `"text/html"`**。

```javascript
	Ext.onReady(function() {
		// 初始化QuickTips提示
		Ext.tip.QuickTipManager.init();
		new Ext.form.Panel({
			title: 'test',
			widht: 600,
			height: 250,
			bodyPadding: 5,
			renderTo: Ext.getBody(),
			frame: true,
			items: [
			   {
				   xtype: 'filefield',
				   name: 'photo', // 请求参数的名称
				   fieldLabel: '招聘',
				   msgTarget: 'side',
				   allowBlank: false,
				   anchro: '100%',
				   buttonText: '选择照片..', // 浏览按钮文本
				   emptyText: '还没有选择文本' 
			   }
			],
			buttons: [
			   {
				   text: '上传',
				   handler: function() {
					   var form = this.up('form').getForm();
					   // 如果该表单有效，提交表单
					   if (form.isValid()) {
						   form.submit({
							  url: 'http://localhost:8080/MyAjax/photoUpload',
							  waitMsg: '正在上传...',
							  // 必须加入
							  headers:{
		                            'Content-Type': 'multipart/form-data; charset=utf-8'
		        			  },
							  success: function(fp, o) {
								  // 创建窗口
								  Ext.create('Ext.window.Window',{
									  title: '照片上传成功',
									  width: 400,
									  height: 220,
									  autoScroll: true,
									  items:[
									     {
									    	 xtype: 'image',
									    	 src: 'uploadFiles/'+o.result.file
									     }
									  ]
								  }).show();
							  }
						   });
					   }
				   }
			   }
			]
		});
	});
```

服务端 Servlet（适用于 Tomcat 7.0）：

```java
@WebServlet("/photoUpload")
@MultipartConfig
public class PhotoUploadServlet extends HttpServlet {
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setCharacterEncoding("utf-8");
		// 获取上传文件
		Part part = request.getPart("photo");
		System.out.println("上传文件类型: "+part.getContentType());
		System.out.println("上传文件大小："+part.getSize());
		// cotent-disposition中包含了上传文件的文件名
		String disposition = part.getHeader("content-disposition");
		// 获取disposition字符串中filename="子串出现的位置
		int formIndex = disposition.indexOf("filename=\"")+10;
		// 获取原来的文件名
		String rawFileName = disposition.substring(formIndex, disposition.lastIndexOf("\""));
		// 生成随机文件名,并添加原始文件后缀
		String fileName = UUID.randomUUID()+rawFileName.substring(rawFileName.lastIndexOf("."));
		// 将上传文件的内容写入服务器磁盘
		part.write(getServletContext().getRealPath("/uploadFiles")+"/"+fileName);
		Map<String, Object> result = new HashMap<String,Object>();
		result.put("success", true);
		result.put("file", fileName);
		// 准备输出服务器响应
		response.setContentType("text/html;charset=utf-8");
		PrintWriter out = response.getWriter();
		out.print(JSONObject.fromObject(result));
	}
}	
```

> [!abstract] 文件上传的完整链路（高频考点）
> 1. 表单含 `filefield` → `Ext.form.Basic.hasUpload()` 返回 true → 自动生成隐藏 `<form>`；
> 2. 提交时以隐藏 `<iframe>` 为 target（**不是 XMLHttpRequest**）；
> 3. 请求头 `Content-Type: multipart/form-data; charset=utf-8` 必须显式加上；
> 4. 服务器解析 `content-disposition` 取原始文件名，用 **UUID 重命名**防覆盖/防注入，写到磁盘；
> 5. 响应 **`Content-Type: text/html;charset=utf-8`**（不能是 `application/json`，否则浏览器会当作文件下载）；
> 6. 前端 `success: function(fp, o)` 中 `o.result.file` 取回文件名，拼接路径显示图片。

> [!warning] 原文笔误
> ① `anchro: '100%'` 应为 **`anchor: '100%'`**；② `widht: 600` 应为 `width`；③ 注释 `cotent-disposition` 应为 `content-disposition`；④ 字段名 `fieldLabel: '招聘'` 与「选择照片」语义不符，疑为原书照搬；⑤ **`headers` 里手动设置 `Content-Type: multipart/form-data` 而不带 boundary** 在部分浏览器下会失败，实践中通常交给浏览器自动生成。

##### 6.6.14 使用 Ext.form.field.Checkbox 创建复选框

1. 与传统 HTML 复选框不同，**`Ext.form.field.Checkbox` 的 `value` 属性用于标识该控件的勾选状态**——如果处于被勾选状态，`value` 为 true。**只要将 `value` 设为如下 4 个值之一，就会被勾选：`true`、`'true'`、`'1'`、`'on'`**。
2. 使用 **`inputValue`** 选项指定复选框提交请求参数的值，即相当于 HTML 中 `<input type='checkbox' value=.../>` 的 `value` 属性。

```javascript
Ext.onReady(function() {
	// 定义一个事件处理函数
	var chooseHandler = function(item, e) {
		// 获取要操作的复选框
		var target = Ext.getCmp(item.value+'Checkbox');
		// 改变复选框的勾选状态
		target.setValue(target.getValue()?false:true);
	}
	Ext.create('Ext.form.Panel', {
		title:'test',
		width: 300,
		bodyPadding: 10,
		renderTo: Ext.getBody(),
		items: [
		   {
			   // 定义一个容器，用于盛放多个复选框
			   xtype: 'fieldcontainer',
			   fieldLabel: '选择颜色',
			   defaultType: 'checkboxfield', // 设置组件默认类型是复选框
			   defaults: {flex:1},
			   layout:'hbox',
			   items: [
				  {
					  boxLabel: '红色', // 设置复选框标签
					  name: 'color',
					  inputValue: 'red', // 设置复选框代表的参数值
					  id: 'redCheckbox'
				  },
				  {
					  boxLabel: '绿色', 
					  name: 'color',
					  inputValue: 'green', 
					  id: 'greenCheckbox'
				  }			      
			   ]
		   }
		],
		bbar: [{
			   text: '设置颜色',
			   menu: {
				   items: [
					  {
						  text: '红色',
						  value: 'red',
						  handler: chooseHandler // 相当于toggle功能
					  },
					  {
						  text: '绿色',
						  value: 'green',
						  handler: chooseHandler // 相当于toggle功能
					  }			    	      
				   ]
			   }
		}]
	});
});
```

3. 为了管理多个复选框，容器可使用 **`Ext.form.CheckboxGroup`（xtype: `checkboxgroup`）** 盛装并管理它们：

```javascript
Ext.create('Ext.form.Panel', {
	title:'test',
	width: 300,
	height: 125,
	bodyPadding: 10,
	renderTo: Ext.getBody(),
	items: [
	   {
		   xtype: 'checkboxgroup',
		   fieldLabel: '两列复选框组',
		   columns: 2, // 平均分布成2列
		   vertical: true,
		   // 该容器内包含多个复选框
		   items: [
			   {boxLabel:'项目1', name:'rb', inputValue:'1'},
			   {boxLabel:'项目2', name:'rb', inputValue:'1', checked:true}
		   ]
	   }
	]
});
```

> [!note] `value` vs `inputValue`（必考易混）
> **`value` = 勾选状态**（true/false），**`inputValue` = 提交出去的参数值**。多个复选框共用同一个 `name`（如 `color`），各自 `inputValue` 不同，提交后服务器收到 `color=red&color=green` 这样的多值参数。

> [!warning] 原文笔误
> ① 第二个示例中两个 `inputValue` 都是 `'1'`，明显应分别为 `'1'`、`'2'`；② `Ext.form.field.CheckBox` 在 6.6.15 中又被写作 `CheckBox`，正确类名是 **`Checkbox`**。

##### 6.6.15 使用 Ext.form.field.Radio 创建单选按钮

1. 它的 `value` 属性同 `Ext.form.field.Checkbox`。它的 `xtype` 是 **`radiofield`**。
2. 同样，关于 `Ext.form.field.Radio` 也有 **`Ext.form.RadioGroup`（xtype: `radiogroup`）**。
3. 例子同 `Ext.form.field.Checkbox`。

> [!note] Checkbox / Radio 三兄弟对照
> | 控件 | xtype | 分组容器 xtype |
> |---|---|---|
> | `Ext.form.field.Checkbox` | `checkboxfield` | `checkboxgroup` |
> | `Ext.form.field.Radio` | `radiofield` | `radiogroup` |
> 两者都用 `boxLabel` 显示文字、`name` 作为分组参数名、`inputValue` 作为参数值。

##### 6.6.16 使用 Ext.form.field.ComboBox 创建复合框

1. 它相当于**单行文本框与下拉菜单的组合**，用户既可以通过单行文本框输入，也可以通过下拉菜单选择值。**如果不希望让用户自由输入内容，可以将 `forceSelection` 设为 true**。
2. 它的数据通过 **`Ext.data.Store`** 提供，既可以是本地数据，也可以是远程服务器数据。
3. 选项：

| 选项 | 说明 |
|---|---|
| `store` | 哪个 Store 为下拉菜单列表提供数据 |
| `displayField` | Store 中记录的哪个 field 作为**列表项的显示文本** |
| `valueField` | Store 中记录的哪个 Field 作为**列表项的值** |
| `minChars` | 最少输入多少个字符后打开下拉菜单。`queryMode='remote'` 时为 **4**，`queryMode='local'` 时为 **0** |
| `multiSelect` | 是否允许多选 |
| `editable` | 是否允许在文本框中直接编辑 |
| `forceSelection` | 是否强制只能通过下拉菜单选择 |
| `queryCaching` | 为 true 时对上一次查询结果缓存，参数相同则避免重新查询 |
| `queryDelay` | 文本框中字符改变后，延迟多少毫秒重新发送请求 |
| `queryMode` | `local`：字符改变时**不再**发送请求；`remote`：字符改变时**重新**发送请求 |
| `queryParam` | 发送用户输入前缀时使用的请求参数名，**默认 `query`** |

```javascript
Ext.onReady(function() {
	var bookStore = Ext.create('Ext.data.Store', {
		// 指定读取数据的name、id字段
		fields: ['name', 'id'],
		data: [
		   {"id":1, "name":"java"},
		   {"id":2, "name":"xml"},
		   {"id":3, "name":"j2ee"},
		]
	});
	Ext.create('Ext.form.Panel', {
		title:'test',
		width: 300,
		bodyPadding: 10,
		renderTo: Ext.getBody(),
		defaults: {
			anchor: '100%'
		},
		items: [
		   {
			   xtype: 'combobox',
			   fieldLabel: '选择图书',
			   width: 300,
			   store: bookStore,
			   displayField: 'name',
			   valueField: 'id',
			   queryMode: 'local'
		   }
		]
	});
});
```

> [!warning] 原文笔误
> ① 小节标题与正文多次写作 **`ComboxBox`**，正确类名是 **`ComboBox`**；② `minChars` 说明中的 **`quryMode`** 应为 `queryMode`；③ `data` 数组最后一项后多一个逗号。

##### 6.6.17 使用远程数据、queryMode 为 local 的复合框

1. **即使将 `queryMode` 设为 `local`，Store 中的数据同样可以来自远程**，只要 Store 中已经加载了远程数据即可。设为 `local` 只是表明**用户输入字符发生改变时，不再调用 Store 的方法加载远程数据**。

```javascript
var bookStore = Ext.create('Ext.data.Store', {
	field: ['name', 'id'],
	proxy: {
		type: 'ajax',
		url: 'getAllBooks',
		reader: {
			type: 'json',
			root: 'data'
		}
	},
	autoLoad: true
});
```

> [!note] 「远程加载 + 本地过滤」是性能优化的常用组合
> `autoLoad: true` 让 Store 在页面加载时**一次性**把数据拉全；`queryMode: 'local'` 让之后的输入过滤全在内存里做，**不再发请求**。适合数据量不大（几百条内）的字典表。

> [!warning] 原文笔误
> 示例中写的是 **`field: ['name','id']`**，正确应为 **`fields:`**（6.6.19 同样笔误）。只有 `fields` 才是 Store 的合法选项。

##### 6.6.18 queryMode 为 remote 的复合框

1. 如果将 `queryMode` 设为 `remote`，**当输入框内字符改变时，该复合框将控制 Store 向服务器发送请求**，并重新装载服务器响应的数据。其中 `minChars` 表示**至少输入几个字符才会发送请求**（remote 下默认为 4）。

> [!tip] local vs remote 的选择
> | 场景 | queryMode | 请求次数 |
> |---|---|---|
> | 数据量小、字典表 | `local` + `autoLoad: true` | 1 次（页面加载时） |
> | 数据量大、需服务端搜索 | `remote` + `minChars: 4` + `queryDelay` | 每次输入达标后发一次 |
> 注意 `queryCaching: true` 可避免相同参数的重复查询。

##### 6.6.19 为 Ext.form.field.ComboBox 增加分页

1. 因为 ComboBox 的本质就是显示 Store 中保存的数据，**如果使用分页工具条来控制 Store 中数据的分页，即可对 ComboBox 显示的下拉列表进行分页控制**。
2. `Ext.toolbar.Paging` 是一个非常「智能」的组件：当用户单击分页按钮时，它会控制所关联的 Store 重新加载远程服务器数据，并在重新加载时发送分页相关参数（**每页显示记录条数、第几页、该页第一条记录序号**）。而 ComboBox 总是直接显示对应 Store 提供的数据，这样即可实现分页。它的选项：

| 选项 | 说明 |
|---|---|
| `displayInfo` | 是否显示 `displayMsg` 信息 |
| `displayMsg` | 有数据时的显示信息 |
| `emptyMsg` | 没有数据时的显示信息 |
| `firstText` / `lastText` | 「第一页」/「最后一页」按钮上的提示文本 |
| `nextText` / `preText` | 「下一页」/「上一页」按钮上的提示文本 |
| `refreshText` | 刷新按钮上的提示文本 |
| `store` | 指定该分页控制条控制哪个 Store，**必须指定** |

```javascript
Ext.onReady(function() {
	var bookStore = Ext.create('Ext.data.Store', {
		field: ['name', 'id'],
		pageSize: 2, // 每页显示2条
		proxy: {
			type: 'ajax',
			url: 'getAllBooks',
			reader: {
				type: 'json',
				root: 'data',
				totalProperty: 'total'
			}
		},
		autoLoad: true
	});
	Ext.create('Ext.form.Panel', {
		title:'test',
		width: 300,
		bodyPadding: 10,
		renderTo: Ext.getBody(),
		defaults: {
			anchor: '100%'
		},
		items: [
		   {
			   id: 'books_combo',
			   xtype: 'combobox',
			   fieldLabel: '选择图书',
			   autoSelect: true,
			   width: 300,
			   store: bookStore,
			   displayField: 'name',
			   valueField: 'id',
			   queryMode: 'local'
		   }
		],
		// 定义一个分页工具条
		bbar: {
			id:'pagebar',
			xtype: 'pagingtoolbar',
			region:'south',
			store: bookStore, // 指定对bookStore分页
			emptyMsg: '没有记录',
			listeners: {
				change: function(paging, pageData) {
					// 当分页完成时，重设books_combo组件						
					Ext.getCmp('books_combo').reset();
				}
			}
		}
	});
});
```

> [!note] 分页工具条与 ComboBox 联动的关键
> 分页条换页 → Store 重新加载 → ComboBox 列表随之变化 → `change` 事件里 **`Ext.getCmp('books_combo').reset()`** 清空已选值（否则会残留上一页的选项）。这就是「分页 + 复合框」必须处理的一步。

##### 6.6.20 实现 Ext.form.field.ComboBox 二级联动

1. 实现联动，只要在**其中一个复合框的 `select` 事件**绑定事件处理函数：当用户在该复合框选中某个列表项时，立即调用**另一个复合框对应的 Store** 加载服务器响应，并发送相应的请求参数。当该 Store 中数据发生改变时，对应复合框的下拉列表也会改变。
2. 示例（先定义两个 `Ext.data.Store`，再在需要联动的 ComboBox 中定义 `select` 事件）：

```javascript
listeners: {
  select: function(combo, ecords) {
	Ext.getCmp('book_combo').reset();
	// 加载另一个Store
	bookStore.load({
		params: {
			categoryId: combo.value
		}
	});
  }
}
```

> [!warning] 原文笔误
> ① 回调参数 **`ecords`** 应为 **`records`**；② 正文多处把「复合框（ComboBox）」写成「**复选框**」，二者是完全不同的控件；③ 联动套路本质就三步：**reset 子框 → 取父框的值 → 子 Store 带参数重新 load**。

##### 6.6.21 使用 Ext.form.FieldSet 组合表单控件

1. 它用于生成标准的 `<fieldset/>` HTML 元素。
2. 该类**继承了 `Ext.container.Container`，因此本质就是容器**。通常用来盛装普通表单控件，也可放其他组件，包括嵌套容器（如 `Ext.panel.Panel`）。**默认使用 anchor 布局**。可指定选项：

| 选项 | 说明 |
|---|---|
| `title` | 为控件集配置标题 |
| `collapsed` | 设置初始处于折叠状态 |
| `collapsible` | 在标题上显示折叠按钮 |
| `checkboxToggle` | 在标题上显示**复选框**，通过它改变折叠状态（选中=展开，取消=折叠） |
| `checkboxName` | 若希望标题上的复选框也作为请求参数，用该选项指定参数名 |

```javascript
Ext.onReady(function() {
	Ext.create('Ext.form.Panel', {
		title: 'test',
		labelWidth: 75,
		url: 'save-form.php',
		frame: true,
		width: 500,
		layout: 'column',
		renderTo: Ext.getBody(),
		defaults: {
			bodyPadding: 4
		},
		// 两个fieldset纵向排列
		items: [
		   {
			   // 定义一个控件集容器
			   xtype: 'fieldset',
			   columnWidth: 0.48, // 第一列宽度
			   title: 'test1',
			   collapsible: true,
			   defaultType: 'textfield',
			   defaults: {anchro: '100%'},
			   layout: 'anchor',
			   items: [
				  {
					  fieldLabel: '用户名',
					  name: 'name'
				  },
				  {
					  fieldLabel: '密码',
					  name: 'password'
				  }
			   ]
		   },
		   {
				// 定义一个控件集容器
				xtype: 'fieldset',
				title: 'test2',
				columnWidth: 0.48,
				// 通过复选框控制折叠/展开状态
				checkboxToggle: true,
				// 初始处于折叠状态
				collapsed: true, 
				layout: 'anchor',
				items: [
				   {
					   xtype: 'panel',
					   anchor: '100%',
					   title: 't1',
					   frame: true,
					   height: 52
				   }
				]
		   }
		]
	});
});
```

> [!warning] 原文笔误
> ① `defaults: {anchro: '100%'}` 中的 **`anchro`** 应为 **`anchor`**；② 注释说「两个 fieldset **纵向**排列」，但实际用了 `layout: 'column'` + `columnWidth: 0.48`，是**横向两列**——注释与代码矛盾，以代码为准。

#### 6.7 ExtJS 的数据中心

> [!abstract] 为什么需要 Store
> ExtJS 界面组件需要动态提供数据时总需要一个数据存储中心：**Store**。Store 为 ExtJS 所有界面组件提供了**一致的数据模型**，而且 Store 也可通过 `proxy` 加载远程服务器数据。**Store 负责管理浏览器已经加载的数据、并为 UI 组件提供数据。**

```mermaid
graph LR
    A[远程服务器 / 本地内存 / WebStorage] -->|Ext.data.Proxy 读取| B[Ext.data.reader.Reader 解析]
    B --> C[Ext.data.Store 缓存与管理]
    C --> D[Ext.grid.Panel]
    C --> E[Ext.tree.Panel]
    C --> F[Ext.form.field.ComboBox]
    G[Ext.data.Model 定义记录结构] --> C
    H[Ext.data.Field 定义字段] --> G
```

##### 6.7.1 Ext.data.Model 与 Ext.data.Field

1. **Model 代表应用程序所管理的实体**，包括系统的 User、Book 等各种类，DTO 对象都可以为之定义 Model 类。
2. **Store 负责管理从服务器响应的多个 Model**。
3. 一般继承 `Ext.data.Model` 来实现自己的 Model 对象，可指定如下选项：

| 选项 | 说明 |
|---|---|
| `associations` | 定义该 Model 与其他 Model 的系列关联关系 |
| `belongsTo` | 定义该 Model 属于哪个主 Model（主从关系） |
| `fields` | 指定该 Model 对象包含的所有属性 |
| `hasMany` | 定义该 Model 包含的从属 Model（主从关系） |
| `idProperty` | Model 的唯一标识 |
| `listeners` | 监听器 |
| `proxy` | 指定一个 proxy 去加载服务器数据 |
| `validations` | 指定对该实体执行校验的校验器 |

4. `fields` 选项指定一个 `Ext.data.Field` 数组，用于定义该 Model 类包含的所有属性。定义 `Ext.data.Field` 可指定：

| 选项 | 说明 |
|---|---|
| `name` | 该 Field 的名称 |
| `type` | 该 Field 的类型 |
| `convert` | 指定一个函数对 Field 的值进行转化，**所有传给 Field 的值都会经过该函数** |
| `dateFormat` | 当 type 为 `date` 时，用该格式字符串转换为 Date |
| `defaultValue` | 默认值 |
| `persist` | 为 false 表示该 Field 不进行存储 |
| `sortDir` | `ASC` / `DESC` |
| `sortType` | 自定义排序函数 |
| `useNull` | 为 true 时，把数据转换为 int/float/boolean 失败时使用 `null`，**默认 false** |

```javascript
Ext.define('Book', {
	extend: 'Ext.data.Model',
	fields: [
		{name: 'name', type:'string'},
		{name: 'price', type:'float'},
		{name: 'publisDate', type: 'date', dateFormat: 'y-m-d'}
	],
	changeName: function(newName) {
		this.set('name', newName);
	}
});
```

5. 如果希望对 Model 数据进行校验，可以为 Model 子类指定 **`validations`** 选项，支持的校验器：

| 校验器 | 说明 |
|---|---|
| `presence` | 验证该字段是否给定了值，没有则校验失败 |
| `email` | 验证是否符合 E-mail 格式 |
| `exclusion` | 属性值是否在**黑名单**中，在则失败 |
| `inclusion` | 属性值是否在**白名单**中，不在则失败 |
| `length` | 验证属性值长度是否在 `min` 和 `max` 之间 |
| `format` | 是否匹配正则表达式 |

```javascript
Ext.onReady(function() {
	Ext.define('Book', {
		extend: 'Ext.data.Model',
		fields: [
			{name: 'name', type:'string'},
			{name: 'author', type:'string'},
			{name: 'price', type:'float'},
			{name: 'publishDate', type: 'date', dateFormat: 'y-m-d'}
		],
		changeName: function(newName) {
			this.set('name', newName);
		},
		validations:[
			{type:'presence', field:'name'}, // 必填
			{type:'length', field:'name', min:2, max:20},
			{type:'inclusion', field:'author', list:['李航', 'yeeku']}
		]
	});
	var book = Ext.create('Book', {
		name: 'java',
		author: '孙悟空',
		price: '6.0',
		publishDate: '2012-09-12'
	});
	// 对book校验
	var errors = book.validate();
	// 校验失败
	if (!errors.isValid()) {
		for (var i=0 ; i<errors.length; i++) {
			alert(errors.getAt(i).field+" "+errors.getAt(i).message);
		}
	}
});
```

> [!note] Model 校验的用法
> `model.validate()` 返回一个 `Ext.data.Errors` 集合：`errors.isValid()` 判整体是否通过，`errors.getAt(i).field` 取出错字段名，`errors.getAt(i).message` 取提示信息。示例中 `author: '孙悟空'` 不在白名单 `['李航','yeeku']` 内，因此 `inclusion` 校验会失败。

> [!warning] 原文笔误
> ① 第一个 Model 定义里字段名写作 **`publisDate`**，与第二个例子的 **`publishDate`** 不一致（应为 `publishDate`）；② 正文写「指定 **validation** 选项」，正确选项名是 **`validations`**（代码里是对的）。

##### 6.7.2 使用 Ext.data.Proxy 与 Ext.data.reader.Reader 读取数据

1. Store 依靠 **`Ext.data.Proxy`** 来加载和保存 Model 数据，**Proxy 是与数据提供中心交换数据的代理**。实际的数据中心可以是远程服务器，也可以是浏览器本地内存或本地 WebStorage。
2. Proxy 的子类：

| Proxy | 说明 |
|---|---|
| `Ext.data.proxy.Ajax` | 以 **Ajax** 方式读取远程服务器响应数据 |
| `Ext.data.proxy.JsonP` | 以 **JSONP** 方式向远程服务器发送请求 |
| `Ext.data.proxy.Direct` | 使用 Ext.Direct 功能读取远程服务器数据 |
| `Ext.data.proxy.Rest` | 读取远程服务器的 **REST** 风格数据 |
| `Ext.data.proxy.Memory` | 读取**本地内存**中的数据 |
| `Ext.data.proxy.LocalStorage` | 从浏览器 **Local Storage** 读取 |
| `Ext.data.proxy.SessionStorage` | 从浏览器 **Session Storage** 读取 |

通常使用 `Ext.data.proxy.Ajax` 与 `Ext.data.proxy.JsonP` 与远程服务器交互；读取本地内存数据用 `Ext.data.proxy.Memory`。

3. 通过 Proxy 读取数据后，可以为 Proxy 指定一个 **`reader`** 选项，该选项指定一个 `Ext.data.reader.Reader` 对象，不同的 Reader 读取不同格式的数据：

| Reader | 读取格式 |
|---|---|
| `Ext.data.reader.Json` | [[JSON]] 格式 |
| `Ext.data.reader.Array` | 数组格式 |
| `Ext.data.reader.Xml` | XML 格式 |

4. Reader 的配置选项：

| 选项 | 说明 |
|---|---|
| `successProperty` | 代表服务器响应状态的属性名，**默认 `success`**。为 true 代表响应成功，false 代表失败 |
| `totalProperty` | 代表总记录条数的属性名，**默认 `total`**。为 7 即表示有 7 条数据 |
| `root` | 该 Reader **只读取 `root` 指定的属性**，不会读取服务器响应的全部属性 |

5. 三者分工：**Proxy 负责与实际的数据提供中心通讯，Proxy 使用 Reader 读取不同格式的数据，最后读取的数据交给 Store 保存、管理**。因此通常都是**在创建 Store 时通过 `proxy` 选项指定 Proxy 对象，定义 Proxy 时用 `reader` 选项指定 Reader 对象**。

> [!warning] 原文笔误
> 正文中的 **`Prxoy`** 应为 **`Proxy`**。

> [!info] 建议复习原书图表：第 6 章 - 数据中心（Proxy / Reader / Store / Model）关系图
> 一句话记住：**Model 定结构、Proxy 管通信、Reader 管解析、Store 管缓存并喂给 UI 组件**。四者缺一不可，Grid / Tree / ComboBox 都只是 Store 的不同「视图」。

##### 6.7.3 Ext.data.Store 及其子类

1. 创建 Store 时的选项：

| 选项 | 说明 |
|---|---|
| `autoLoad` | 是否自动加载服务器响应 |
| `autoSync` | 指定每次编辑 Record 后，是否自动保存 |
| `data` | 直接使用本地数据，**使用该选项后无需指定 proxy** |
| `fields` | 指定读取的数据包含哪些字段；如果指定了 `model` 选项，无须该选项 |
| `filterOnLoad` | 为 true 时，每次加载服务器响应后自动执行过滤 |
| `filters` | 指定过滤函数对 Store 加载的数据进行过滤 |
| `groupDir` | 分组时的排序规则，`ASC` 或 `DESC` |
| `groupField` | 根据哪个字段分组 |
| `model` | Store 管理的 Model 类 |
| `pageSize` | 分页时每页显示的记录数 |
| `proxy` | 与数据中心通信 |

> [!warning] 原文笔误
> 选项表中 `pageSize；` 使用了**全角分号**，正确为 `pageSize`。

#### 6.8 使用 Ext.grid.Panel 生成表格

> [!note] Grid 的两个前提
> 1. 这种表格的数据**由 `Ext.data.Store` 提供**。
> 2. **`Ext.grid.Panel` 与 `Ext.tree.Panel` 都是 `Ext.panel.Table` 的子类**，而 `Ext.panel.Table` 继承了 `Ext.panel.Panel`，因此 `Ext.panel.Table` 本质是一个 Panel 容器。`Ext.panel.Table` **聚合**了如下内容：选择模式、View 组件、Store、滚动器、`Ext.grid.header.Container`。

##### 6.8.1 使用 Ext.grid.Panel 生成表格

1. `Ext.grid.Panel` 继承自 `Ext.panel.Panel`，有类似选项。但 **`Ext.grid.Panel` 必须指定如下两个选项**：
   - **`store`**：该选项指定的 Store 对象负责为该表格提供数据；
   - **`columns`**：指定 `Ext.grid.column.Column` 数组，或一个包含 `items` 属性的对象，用于指定表格包含的所有列。

```javascript
Ext.onReady(function() {
	Ext.define('Book', {
		extend: 'Ext.data.Model',
		fields: [
			{name: 'name', type:'string'},
			{name: 'author', type:'string'},
			{name: 'price', type:'float'},
			{name: 'publishDate', type: 'date'}
		]
	});
	var bookStore = Ext.create('Ext.data.Store', {
		model: 'Book',
		data: [
		   {"id":1, name:"java", author:"tom", price:109, publishDate:'2012-01-01'},
		   {"id":2, name:"xml", author:"tom1", price:109, publishDate:'2013-01-01'},
		   {"id":3, name:"j2ee", author:"tom2", price:109, publishDate:'2014-01-01'}
		]
	});
	Ext.create('Ext.grid.Panel', {
		title: 'test',
		width: 550,
		renderTo: Ext.getBody(),
		columns: [
		   {text:'书名', dataIndex: 'author', flex: 1},
		   {text:'作者', dataIndex: 'name', flex: 1},
		   {text:'价格', dataIndex: 'price', flex: 1},
		   {text:'出版时间', dataIndex: 'publishDate', xtype:'datecolumn', format:'Y年m月d日', flex: 1}
		],
		store: bookStore
	});
});
```

> [!warning] 原文笔误：列名与 dataIndex 错位（照抄必然显示错乱）
> `{text:'书名', dataIndex: 'author'}` 与 `{text:'作者', dataIndex: 'name'}` —— **列名「书名」取的却是 `author` 字段，「作者」取的却是 `name` 字段**，二者应互换。这个笔误在 6.8.4 的分页示例中同样存在。

##### 6.8.2 使用 Ext.grid.column.Column 定义列

1. 创建 `Ext.grid.Panel` 时必须指定 `columns` 选项，它要么是 `Ext.grid.column.Column` 数组，要么是一个 javascript 对象——**该对象必须包含一个 `items` 属性，其值依然是 `Ext.grid.column.Column` 数组**。
2. `Ext.grid.column.Column` 可定义的选项：

| 选项 | 说明 |
|---|---|
| `text` | 该列的列名 |
| `sortable` | 是否可对该列排序 |
| `hideable` | 该列是否可以隐藏 |
| `menuDisabled` | 是否禁用该列上默认的右键菜单 |
| `draggable` | 该列是否可通过拖动改变排列顺序 |
| `groupable` | 是否可以对该列进行分组 |
| `dataIndex` | 读取底层 `Ext.data.Store` 数据中哪个数据字段 |
| `renderer` | 指定一个函数对该列数据转换后再显示，可自定义显示格式 |

3. `Ext.grid.column.Column` 是所有列定义的基类，常用子类：

| 列类型 | xtype | 说明 |
|---|---|---|
| `Ext.grid.column.Boolean` | `booleancolumn` | 显示 boolean 数据，可指定 `trueText` / `falseText` |
| `Ext.grid.column.Date` | `datecolumn` | 显示日期，用 `format` 指定格式 |
| `Ext.grid.column.Number` | `numbercolumn` | 显示数值，用 `format` 指定格式 |
| `Ext.grid.column.Template` | `templatecolumn` | 用 `tpl` 指定模板字符串决定显示内容 |
| `Ext.grid.column.Action` | `actioncolumn` | 定义包含多个「动作」按钮的列，点击不同按钮触发不同处理函数 |
| `Ext.grid.RowNumberer` | `rownumberer` | 序号列 |

```javascript
Ext.tip.QuickTipManager.init();
var userStore = Ext.create('Ext.data.Store', {
	data: [
	   {name: "孙悟空", iMarried:false, birthDate: '0178-12-12', height:1.65},
	   {name: "孙悟空1", iMarried:false, birthDate: '0178-12-12', height:1.65},
	   {name: "孙悟空2", iMarried:true, birthDate: '0178-12-12', height:1.65},
	],
	fields:[
	   'name','isMarried',
	   {name:'birthDate', type:'date', format:'Y-m-d'},
	   'height'
	]
});
Ext.create('Ext.grid.Panel', {
	title: 'test',
	width: 650,
	renderTo: Ext.getBody(),
	columns: [
	   // 定义一个序号列
	   {text: '序号', xtype:'rownumberer', width: 30},
	   // 没指定xtype，默认是普通类型
	   {text: '人名', dataIndex: 'name'},
	   {text: '是否已魂', xtype:'booleancolumn', trueText: '已婚', falseText: '未婚', dataIndex:'iMarried'},
	   // 定义一个日期列
	   {text: '出生时间', xtype:'datecolumn', dataIndex:'birthDate', format:'Y年m月d日'},
	   // 定义一个数值列
	   {text: '身高', xtype:'numbercolumn', dataIndex:'height', format:'0.00米'},
	   {text: '描述', xtype:'templatecolumn', tpl:'人名:{name}, 身高:{height}', flex:1},
	   {text: '操作', xtype:'actioncolumn', width:50, items:[
			{
				icon: 'edit.gif',
				tooltip: '编辑',
				handler: function(grid, rowIndex, colIndex) {
					var rec = grid.getStore().getAt(rowIndex);
					alert(rec.get('name'));
				}
			},
			{
				icon: 'delete.gif',
				tooltip: '删除',
				handler: function(grid, rowIndex, colIndex) {
					var rec = grid.getStore().getAt(rowIndex);
					alert(rec.get('name'));
				}
			}
	   ]}
	],
	store:userStore
});
});
```

> [!warning] 原文笔误（本例共 5 处）
> ① 数据里字段名是 **`iMarried`**，`fields` 里却声明 **`isMarried`** ——布尔列将取不到值（应统一为 `isMarried`）；② 列名 **`是否已魂`** 应为「是否已婚」；③ `data` 数组最后一项后多一个逗号；④ 示例末尾**多了一个 `});`**（`Ext.create(...)` 外的括号不匹配）；⑤ 日期字段用的是 `format`，而 6.7.1 里 `Ext.data.Field` 用的是 `dateFormat`，两处写法不一致。

> [!note] actioncolumn 的 handler 签名
> `handler: function(grid, rowIndex, colIndex)` —— 要拿当前行数据，固定写法是 **`grid.getStore().getAt(rowIndex)`**，然后用 `rec.get('字段名')`。这个套路在 6.8.10 里会演变成完整的增删改。

##### 6.8.3 使用 Ext.grid.Panel 显示远程数据

1. `Ext.grid.Panel` **只是显示 Store 的数据，至于它是远程数据还是本地数据，并不关心**。因此，**Store + proxy 就可以显示远程数据**。

> [!note] 视图与数据源解耦
> 这是 ExtJS 架构上最值得学习的一点：**换掉 Store 的 proxy，Grid 代码一行都不用改**。本地调试用 `pagingmemory`（6.8.5），上线换成 `ajax`（6.8.4），表格定义完全不变。

##### 6.8.4 对 Ext.grid.Panel 表格进行分页

1. 通过 **`Ext.toolbar.Paging`** 工具条，可以控制它关联的 Store 加载指定页码的数据。**分页工具条控制 Store 里保存的数据改变时，`Ext.grid.Panel` 显示的数据自然也发生改变**。

```javascript
Ext.onReady(function() {
	Ext.define('Book', {
		extend: 'Ext.data.Model',
		fields: [
			{name: 'name', type:'string'},
			{name: 'author', type:'string'},
			{name: 'price', type:'float'},
			{name: 'publishDate', type: 'date'}
		]
	});
	var bookStore = Ext.create('Ext.data.Store', {
		model: 'Book',
		pageSize: '2', // 每页显示2条记录
		proxy: {
			type:'ajax',
			url:'getBookByPage',
			reader: {
				type: 'json',
				totalProperty: 'total',
				root: 'data' // 响应数据名称为data
			}
		}
	});
	Ext.create('Ext.grid.Panel', {
		title: 'test',
		width: 550,
		renderTo: Ext.getBody(),
		columns: [
		   {text:'书名', dataIndex: 'author', flex: 1},
		   {text:'作者', dataIndex: 'name', flex: 1},
		   {text:'价格', dataIndex: 'price', flex: 1},
		   {text:'出版时间', dataIndex: 'publishDate', xtype:'datecolumn', format:'Y年m月d日', flex: 1}
		],
		store: bookStore,
		// 分页工具条
		bbar: {
		   xtype: 'pagingtoolbar',
		   store: bookStore, 
		   displayInfo: true
		}
	});
});
```

> [!note] 服务端分页的三要素
> ① Store 指定 **`pageSize`**；② Reader 指定 **`totalProperty`（总条数）与 `root`（数据数组）**；③ 后台 Servlet 根据请求中的分页参数（页码、每页条数、起始序号）**只返回当前页数据**，而不是全部数据。每当页码改变，分页条会控制 Store 重新加载。

> [!warning] 原文笔误
> `pageSize: '2'` 用了**字符串**，虽然 ExtJS 会容错，但规范写法应是数字 `2`。

##### 6.8.5 对本地数据进行分页

1. 对本地数据分页，只能使用「读取本地数据」的 Proxy。ExtJS 提供了 `Ext.data.proxy.Memory`、`Ext.data.proxy.LocalStorage` 和 `Ext.data.proxy.SessionStorage`，但**这些 Proxy 都没有提供分页功能**。
2. 为了实现本地分页，可以对 `Ext.data.proxy.Memory` 扩展：扩展后的 Proxy 也是读取浏览器的本地数据，但**不是一次就把本地数据全部读取到 Store 中，而是根据分页工具条提交的请求参数，动态获取当前页要显示的数据**。已有现成的扩展组件：**`Ext.ux.data.PagingMemoryProxy`（xtype/type: `pagingmemory`）**，需要在页面上单独导入它的 js 脚本（位于 `example\ux\data` 目录下）。

```javascript
Ext.onReady(function() {
	// 定义本地数据
	var data = {
		users: [
		   {id:1, name:'孙悟空1', email:'sun1@163.com'},
		   {id:2, name:'孙悟空2', email:'sun2@163.com'},
		   {id:3, name:'孙悟空3', email:'sun3@163.com'},
		   {id:4, name:'孙悟空4', email:'sun4@163.com'},
		   {id:5, name:'孙悟空5', email:'sun5@163.com'},
		],
		total: 5
	};
	var userStore = Ext.create('Ext.data.Store', {
		fields: ['id', 'name', 'email'],
		pageSize: 2,
		proxy: {
			type: 'pagingmemory',
			data:data,
			reader: {
				type: 'json',
				root: 'users',
				totalProperty: 'total'
			}
		},
		autoLoad: true
	});
	Ext.create('Ext.grid.Panel', {
		title: 'test',
		store: userStore,
		columns: [
		   {header: 'ID', dataIndex:'id'},
		   {header: '姓名', dataIndex:'name'},
		   {header: 'Email', dataIndex:'email', flex:1}
		],
		width: 400,
		bbar: {
		  xtype: 'pagingtoolbar',
		  store: userStore,
		  displayInfo: true
		},
		renderTo:Ext.getBody()
	});
});
```

> [!note] 三种分页方案对照
> | 方案 | Proxy | 谁在分页 | 适用场景 |
> |---|---|---|---|
> | 远程分页 | `type:'ajax'` + `pageSize` + `totalProperty` | **服务器** | 数据量大 |
> | 本地分页 | `type:'pagingmemory'`（Ext.ux） | **浏览器** | 数据量小、一次性拿到 |
> | 内存全量 | `type:'memory'` / `data:[]` | 不分页 | 字典表、几十条 |

##### 6.8.6 表格数据排序和过滤

1. `Ext.data.Store` 可以对已有的数据进行过滤和排序，通过如下选项完成：

| 选项 | 说明 |
|---|---|
| `filters` | 指定 `Ext.util.Filter` 对象数组或**函数数组**对数据过滤。ExtJS 会用每个 Filter/函数过滤 Store 中每条记录，**只有当它们都返回 true 时该记录才被保留** |
| `filterOnLoad` | 指定是否每次数据加载时都会执行过滤 |
| `sorters` | `Ext.util.Sorter` 数组。**可以是简单字符串**（如 `'name'`，以 name 升序）；**可以是对象**（如 `{property:'name', direction:'DESC'}`，以 name 降序）；**还可以是自定义比较函数 `fn(o1,o2)`**：返回整数表示 o1 > o2，返回 0 表示相等，返回负整数表示 o1 < o2 |
| `sortOnFilter` | 指定是否每次数据过滤后都执行排序，**默认 true** |
| `sortOnLoad` | 指定每次加载数据后都执行排序，**默认 true** |

2. 当 `Ext.data.Store` 对数据排序后，再用 `Ext.grid.Panel` 显示该数据时，**生成的表格默认已经是排序的**。

```javascript
Ext.onReady(function() {
	var data = {
			users: [
			   {id:1, name:'孙悟空1', email:'sun1@163.com'},
			   {id:2, name:'孙悟空2', email:'sun2@163.com'},
			   {id:3, name:'孙悟空3', email:'sun3@163.com'},
			   {id:4, name:'孙悟空4', email:'sun4@163.com'},
			   {id:5, name:'孙悟空5', email:'sun5@163.com'},
			],
			total: 5
		};
		var userStore = Ext.create('Ext.data.Store', {
			fields: ['id', 'name', 'email'],
			proxy: {
				type: 'pagingmemory',
				data:data,
				reader: {
					type: 'json',
					root: 'users',
					totalProperty: 'total'
				}
			},
			sorters: [{property: 'name', direction:'DESC'}],
			filters: [
			   // 指定对图书名的长度进行过滤
			   function(item) {
				   return item.data.name.length<10;
			   },
			   // 指定对作者名的长度进行过滤
			   function(item) {
				   return item.data.id < 10;
			   }
			],				
			autoLoad: true
		});
		Ext.create('Ext.grid.Panel', {
			title: 'test',
			store: userStore,
			columns: [
			   {header: 'ID', dataIndex:'id'},
			   {header: '姓名', dataIndex:'name'},
			   {header: 'Email', dataIndex:'email', flex:1}
			],
			width: 400,
			renderTo:Ext.getBody()
		});
});
```

> [!warning] 原文结论与代码矛盾
> 示例代码设置的排序是 `sorters: [{property: 'name', direction:'DESC'}]`（**按 name 降序**），但文末却写道「**数据按 id 倒序排列**」。二者不一致——按代码应为 name 降序。

> [!note] 过滤函数的写法
> 过滤函数接收 **`item`（一条记录）**，函数内用 **`item.data.字段名`** 取值（注意不是 `item.get()`）。返回 true 保留、false 剔除；多个过滤函数是**与（AND）**关系。

##### 6.8.7 通过表格特性对表格数据进行分组

1. ExtJS 在 `Ext.grid.feature` 包下提供如下 4 个常用特性：

| 特性 | ftype | 说明 |
|---|---|---|
| `Grouping` | `grouping` | 启用对表格数据进行分组 |
| `GroupingSummary` | `groupingsummary` | 分组 + **计算摘要信息** |
| `RowBody` | `rowbody` | 为单条记录增加额外描述信息（每行后增加一行描述） |
| `Summary` | `summary` | 为表格计算摘要信息 |

2. 对表格进行数据分组需要 **2 个步骤**：
   - ① 在定义 `Ext.data.Store` 对象时通过 **`groupField`** 选项指定分组字段；
   - ② 在创建 `Ext.grid.Panel` 时指定启用 `Ext.grid.feature.Grouping` 或 `GroupingSummary` 特性。
3. 启用分组功能后的表格可指定如下事件处理函数：

| 事件 | 触发时机 |
|---|---|
| `groupclick` | 单击分组时 |
| `groupdblclick` | 双击分组时 |
| `groupexpand` | 展开分组时 |
| `groupcollapse` | 折叠分组时 |

```javascript
Ext.onReady(function() {
	Ext.define('Book', {
		extend: 'Ext.data.Model',
		fields: [
		  {name:'id', type:'int'},
		  {name:'name', type:'string'},
		  {name:'author', type:'string'}
		]
	});
	var data = {
			users: [
			   {id:1, name:'孙悟空1', author:'sun1@163.com'},
			   {id:2, name:'孙悟空2', author:'sun2@163.com'},
			   {id:3, name:'孙悟空3', author:'sun3@163.com'},
			   {id:4, name:'孙悟空4', author:'sun4@163.com'},
			   {id:5, name:'孙悟空5', author:'sun5@163.com'},
			],
			total: 5
		};		
	var bookStore = Ext.create('Ext.data.Store', {
		model:'Book',
		groupField: 'author', // 指定分组列
		proxy: {
			type: 'pagingmemory',
			data:data,
			reader: {
				type: 'json',
				root: 'users',
				totalProperty: 'total'
			}
		},
		autoLoad: true
	});
	Ext.create('Ext.grid.Panel', {
		title:'test',
		width: 550,
		renderTo: Ext.getBody(),
		columns: [
		   {text:'图书ID', dataIndex: 'id', flex:1},
		   {text:'书名', dataIndex: 'name', flex:1},
		   {text:'作者', dataIndex: 'author', flex:1},
		   {text:'价格', dataIndex: 'price', flex:1},
		   {text:'统计图书', dataIndex: 'name', summaryType: 'count',
			   summaryRenderer: function(value) {
				   return Ext.String.format('<b>总共:{0}', value);
			   }
			},
		],
		features:[
			//通过features启用分组特性
			{
				ftype:'groupingsummary',
				groupHeaderTpl: '{name}图书' // 数据分组、计算摘要信息的特性
			},
			// 通过features选项启用rowbody特性
			{
				ftype:'rowbody', // rowBody，会在grid每行后增加一行描述文字
				getAdditionalData: function(data, rowIndex, record, orig) {
					var headerCt = this.view.headerCt;
					var colspan = headerCt.getColumnCount();
					return {
						rowBody: '<div style="backgroud: #ccc;">这是'+record.get('author')+'的图书.</div>',
						rowBodyColspan: colspan
					}
				}
			}
		],
		store: bookStore
	});
});
```

> [!note] 摘要列的两件套
> 列上写 `summaryType: 'count'`（还可取 `sum`/`avg`/`min`/`max`）指定统计方式，再用 **`summaryRenderer`** 定制显示文本（示例中用 `Ext.String.format('<b>总共:{0}', value)`）。分组标题模板用 `groupHeaderTpl: '{name}图书'`。

> [!warning] 原文笔误
> ① `rowBody` 里的 HTML 写作 **`backgroud: #ccc`**，正确为 **`background`**；② 列定义中有 `{text:'价格', dataIndex: 'price'}`，但 Model 与数据中**都没有 `price` 字段**（该列将显示空白）；③ 正文 ① 写「在定义 `Ext.data.Data` 对象时」，应为 **`Ext.data.Store`**。

##### 6.8.8 开发动态编辑的表格

1. ExtJS 在 `Ext.grid.plugin` 包下提供了允许编辑表格的插件，共有 3 个与表格编辑有关的类：

| 类 | 说明 |
|---|---|
| `Ext.grid.plugin.Editing` | 为表格增加编辑功能的**基类** |
| `Ext.grid.plugin.RowEditing` | 为表格**行**增加编辑功能的插件（ptype: `rowediting`） |
| `Ext.grid.plugin.CellEditing` | 为**单元格**增加编辑功能的插件（ptype: `cellediting`） |

2. 使用后两种时可指定 4 个常见事件处理函数：

| 事件 | 触发时机 |
|---|---|
| `beforeedit` | 编辑之前触发 |
| `canceledit` | 取消编辑时触发 |
| `edit` | 编辑完成时触发 |
| `validateedit` | 编辑完成后、**值被保存到 Store 之前**触发。**返回 false 可取消编辑** |

3. 为表格增加动态编辑功能需要 **两步**：
   - ① 定义 `Ext.grid.Panel` 时通过 **`plugins`** 选项为表格增加单元格编辑插件或行编辑插件；
   - ② 使用 `fields` 选项定义表格列时，**为需要编辑的单元格通过 `editor` 选项指定单元格编辑器**。

```javascript
Ext.onReady(function() {
Ext.define('Book', {
	extend: 'Ext.data.Model',
	fields: [
	  {name:'id', type:'int'},
	  {name:'name', type:'string'},
	  {name:'author', type:'string'}
	]
});
var data = {
		users: [
		   {id:1, name:'孙悟空1', author:'sun1@163.com'},
		   {id:2, name:'孙悟空2', author:'sun2@163.com'},
		   {id:3, name:'孙悟空3', author:'sun3@163.com'},
		   {id:4, name:'孙悟空4', author:'sun4@163.com'},
		   {id:5, name:'孙悟空5', author:'sun5@163.com'},
		],
		total: 5
};		
var bookStore = Ext.create('Ext.data.Store', {
	model:'Book',
	proxy: {
		type: 'pagingmemory',
		data:data,
		reader: {
			type: 'json',
			root: 'users',
			totalProperty: 'total'
		}
	},
	autoLoad: true
});
var grid = Ext.create('Ext.grid.Panel', {
	title: 'test',
	width: 550,
	renderTo: Ext.getBody(),
	columns: [
	   {text:'图书ID', dataIndex: 'id', flex:1},
	   {text:'书名', dataIndex: 'name', flex:1, editor:{xtype:'textfield', allowPattern:false}},
	   {text:'作者', dataIndex: 'author', flex:1, editor:{xtype:'textfield', allowPattern: false}},
	],
	selType: 'rowmodel', // 行选项模式
	plugins: [
	   {
		   // 增加表格行编辑插件
		   ptype: 'rowediting',
		   clicksToEdit: 1
	   }
	],
	store: bookStore
});
grid.on('edit', function(editor, e) {
	alert(e.newValues.name+" "+e.newValues.author);
});
```

> [!note] 行编辑三件套
> `selType: 'rowmodel'`（行选择模式）+ `plugins:[{ptype:'rowediting', clicksToEdit:1}]`（单击进入编辑）+ 列上 `editor:{xtype:'textfield'}`（用什么控件编辑）。`clicksToEdit: 1` 表示**单击**即进入编辑（默认通常是双击）。
> `edit` 事件的回调参数 `e` 上可拿到 **`e.newValues`**（编辑后的新值）与对应的旧值，用于提交到服务器。

> [!warning] 原文笔误
> 编辑器配置写作 **`allowPattern: false`**，ExtJS 中并无此选项，应为 **`allowBlank: false`**（不允许为空）。

##### 6.8.9 允许拖动数据的表格

1. `Ext.grid.Panel` 允许通过 **`viewConfig`** 选项配置额外的视图选项，该选项的值是一个 `Ext.grid.View` 对象。`Ext.grid.View` 用于为 `Ext.grid.Panel` 提供一些额外的功能。**无须直接创建 `Ext.grid.View` 对象，只需为 `viewConfig` 配置即可**。
2. 通过 `viewConfig` 配置时，可额外指定 `Ext.grid.plugin.DragDrop` 插件，可指定如下选项：

| 选项 | 说明 |
|---|---|
| `ddGroup` | 指定拖放组的组名称 |
| `dragGroup` | 指定**拖**操作的组名称 |
| `dragText` | 指定拖动时的文本内容 |
| `dropGroup` | 指定**放**操作的组名称 |
| `enableDrag` | 是否允许作为「拖动源」 |
| `enableDrop` | 是否允许作为「放目标」 |

```javascript
Ext.onReady(function() {
	// 定义本地数据
	var data = {
			users: [
			   {id:1, name:'孙悟空1', email:'sun1@163.com'},
			   {id:2, name:'孙悟空2', email:'sun2@163.com'},
			   {id:3, name:'孙悟空3', email:'sun3@163.com'},
			   {id:4, name:'孙悟空4', email:'sun4@163.com'},
			   {id:5, name:'孙悟空5', email:'sun5@163.com'},
			],
			total: 5
	};
	var userStore = Ext.create('Ext.data.Store', {
		fields: ['id', 'name', 'email'],
		proxy: {
			type: 'pagingmemory',
			data: data,
			reader: {
				type: 'json',
				root: 'users',
				totalProperty: 'total'
			}
		},
		autoLoad: true
	});
	Ext.create('Ext.grid.Panel', {
		title: 'test',
		store: userStore,
		columns:[
			{header: 'ID', dataIndex: 'id'},
			{header: '姓名', dataIndex: 'name'},
			{header: 'Email', dataIndex: 'email'},
		],
		width: 400,
		viewConfig: {
			plugins: {
				// 指定使用Ext.grid.plugin.DragDrop插件
				ptype: 'gridviewdragdrop',
				dragText: '拖放数据'
			}
		},
		renderTo: Ext.getBody()
	});
});
```

> [!note] 与第 5 章拖放的关系
> 这里的 `ddGroup` / `dragGroup` / `dropGroup` 正是 **5.8 拖放**里的「拖放组」概念：只有 **dragGroup 与 dropGroup 相同**的两个组件之间才能拖放。Grid 的 `gridviewdragdrop` 插件把这个能力封装到了 `viewConfig` 里。

##### 6.8.10 使用 Ext.grid.column.Action 操作表格数据

1. 通过使用 `Ext.grid.column.Action` 列类型，可以为表格增加「按钮」列，**当用户单击不同按钮时激发不同的事件处理函数**：比如单击「编辑」按钮时弹出浮动窗口修改当前记录；单击「删除」按钮时删除指定记录。

```javascript
...
var editWin;
// 单击"编辑"按钮的事件处理函
var editFun = function(grid, rowIndex, colIndex) {
	var rec = grid.getStore().getAt(rowIndex);
	if (editWin) {
		editWin.setTitle('编辑<'+rec.get('name')+'>');
		var formFields = editWin.items.get(0).items;
		formFields.get(0).setValue(rec.get('id'));
		formFields.get(1).setValue(rec.get('name'));
		formFields.get(2).setValue(rec.get('email'));
	} else {
		editWin = Ext.create('Ext.window.Window', {
			title: '编辑<'+rec.get('name')+">",
			items: [
			  {
				  url: 'updateBooks',
				  xtype: 'form',
				  width: '100%',
				  bodyPadding: 10,
				  items: [
					{
						xtype: 'textfield',
						name: 'id',
						readOnly: true,
						value: rec.get('id'),
						fieldLabel: 'ID'
					},
					{
						xtype: 'textfield',
						name: 'name',
						readOnly: true,
						value: rec.get('name'),
						fieldLabel: 'name'
					},
					{
						xtype: 'textfield',
						name: 'email',
						readOnly: true,
						value: rec.get('email'),
						fieldLabel: 'email'
					},						    
				  ]
			  }
			],
			listeners: {
				beforedestory: function(cmp) {
					this.hide();
					return false;
				}
			}
		});
	}
	editWin.setVisible(true);
};
// 定义单击"删除"按钮的事件处理函数
var deleteFn = function(grid, rowIndex, colIndex) {
	if (confirm("确认删除", "是否真删除该记录")) {
		alert('删除');
	}
};
Ext.create('Ext.grid.Panel', {
	title: 'test',
	store: userStore,
	columns:[
		{text: 'ID', dataIndex: 'id'},
		{text: '姓名', dataIndex: 'name'},
		{text: 'Email', dataIndex: 'email'},
		{
			text: '操作',
			xtype: 'actioncolumn', // 
			width: 50,
			items: [
			   {
				   icon: 'edit.gif',
				   tooltip: '编辑',
				   handler: editFun
			   },
			   {
				   icon: 'delete.gif',
				   tooltip: '删除',
				   handler: deleteFn
			   }				   
			]
		}			    
	],
	width: 400,
	renderTo: Ext.getBody()
});
});
```

> [!tip] 「编辑窗口复用」的经典写法
> `var editWin;` 定义在外部 → 第一次点击时 `Ext.create` 创建窗口，之后**只改标题与字段值再 `setVisible(true)`**，避免重复创建。配合 `beforedestroy` 中 `this.hide(); return false;`（**阻止真正销毁**）实现「关闭即隐藏、下次复用」。

> [!warning] 原文笔误（本例 4 处）
> ① 事件名 **`beforedestory`** 应为 **`beforedestroy`**（少了 r）；② `confirm("确认删除", "是否真删除该记录")` 用的是**浏览器原生 `confirm`**，它**只接受一个参数**，第二个参数会被忽略；要两个按钮的确认框应使用 **`Ext.Msg.confirm(title, msg, fn)`**（6.1.9）；③ 注释「事件处理**函**」漏了「数」；④ 窗口内三个字段都设了 `readOnly: true`，与「编辑」的语义矛盾——既然只读就无法修改，原书此处存疑。

> [!info] 建议复习原书图表：第 6 章 - 组件继承体系图 / 常见布局示意图
> 组件继承体系的核心结论：一切界面元素都是 `Ext.Component`，容器是 `Ext.container.Container`，**带标题和工具条的是 `Ext.panel.Panel`**，`Window`/`TabPanel`/`Grid`/`Tree`/`Form` 都是它的子类。布局的核心结论：**布局决定子组件排列方式，`flex`（盒布局）、`region`（边框布局）、`anchor`（锚布局）、`columns`（表格/列布局）是最常用的四个控制项。**

> [!question] 自测（第 6 章）
> 1. 使用 ExtJS 界面组件前必须导入哪两类文件？中文语言包的正确文件名是什么？
> 2. `Ext.Component` → `Ext.container.Container` → `Ext.panel.Panel` 这条继承链上，每一级各增加了什么能力？
> 3. 容器的 `layout`、`defaults`、`items` 三个配置项分别负责什么？
> 4. 工具条里 `' '`、`'-'`、`{xtype:'tbfill'}` 分别表示什么？如何让按钮居中？
> 5. `tbar/bbar/lbar/rbar` 与 `dockedItems` 的分工？什么时候必须用 `dockedItems`？
> 6. `Ext.tab.Panel` 为什么没有标题？动态增删 Tab 用哪三个 API？
> 7. `Ext.container.Viewport` 与 border 布局的 5 个 `region` 中，哪个是必须有的？
> 8. `Ext.Msg` 的 alert / confirm / prompt / progress / wait / show 六个方法各适用于什么场景？进度框如何推进与关闭？
> 9. vbox 与 hbox 的 `flex` 是什么意思？`Ext.resizer.Resizer` 与 `Ext.resizer.Splitter` 有何区别？
> 10. Accordion / Border / Table / Column / Auto / Fit / Card / Anchor 八种布局各自的适用场景与关键配置项？
> 11. `columnWidth` 与 `width` 混用时，百分比是按什么基数计算的？
> 12. Card 布局实现向导时，`prev()`/`next()` 与按钮禁用状态如何联动？
> 13. `anchor: '75% 20%'`、`'-100 -200'`、`'50% -300'` 三种写法分别代表什么尺寸？
> 14. ExtJS 菜单相关的 7 个类分别是什么？`floating` 与 `plain` 选项各有什么用？
> 15. 普通 Button、SplitButton、Cycle 三者的区别？`arrowclick` 事件由谁触发？
> 16. `Ext.ProgressBar` 的 `updateProgress()` 与 `wait()` 两种用法分别适用于什么场景？
> 17. `Ext.Editor` 把普通元素变成可编辑元素需要哪两步？`updateEl` 的作用是什么？
> 18. `Ext.form.Panel` 与 `Ext.form.Basic` 是什么关系？提交表单的固定四步是什么？
> 19. `formBind: true` 为什么要配合 `disabled: true`？
> 20. 自定义 vtype 需要按什么命名规则提供几个方法？`Ext.form.field.VTypes` 的正确拼写是？
> 21. `Ext.form.action.Action` 的 4 个 `failureType` 分别代表什么失败？判断顺序应该是怎样的？
> 22. `Ext.form.action.Load` 加载数据时，服务器响应必须满足什么格式才能自动回填表单？
> 23. 文件上传为什么不能用标准 Ajax？ExtJS 底层用了什么机制？服务器响应类型必须设成什么？
> 24. Checkbox 的 `value` 与 `inputValue` 有什么区别？哪 4 个值会让 Checkbox 被勾选？
> 25. ComboBox 的 `queryMode` 为 local 与 remote 的本质区别是什么？各自适合什么场景？
> 26. ComboBox 如何实现分页？如何实现二级联动？
> 27. Store / Proxy / Reader / Model 四者如何分工？`root`、`totalProperty`、`successProperty` 各是什么？
> 28. ExtJS 有哪些 Proxy？本地分页用什么？需要额外导入什么脚本？
> 29. Grid 必须指定哪两个选项？`rownumberer`/`booleancolumn`/`datecolumn`/`numbercolumn`/`templatecolumn`/`actioncolumn` 各用于什么？
> 30. Grid 行编辑功能需要哪三处配置？`validateedit` 返回 false 会发生什么？
> 31. Grid 的 4 种 feature 各是什么？启用分组需要哪两步？
> 32. 树的 6 个相关类分别是什么？`Ext.data.NodeInterface` 的常用配置项有哪些？
> 33. 树的节点增删改分别用什么方法？右键菜单是怎么实现的？
> 34. 表格树必须包含哪种列？`dropPosition` 的 3 个取值分别代表什么？如何把拖放同步到数据库？

#### 6.9 使用 Ext.tree.Panel 生成树

> [!note] 树的三种典型用途
> ExtJS 的树既可用于**显示结构化数据**，也可用于显示**导航菜单**，还可为树增加「**拖放**」功能来改变底层数据。

##### 6.9.1 树有关的类及简单树

1. 与树相关的类：

| 类 | 说明 |
|---|---|
| `Ext.data.TreeStore` | 树组件管理数据中心，与 `Ext.data.Store` 类似 |
| `Ext.data.NodeInterface` | 代表 `Ext.data.TreeStore` 管理的「数据项」，**每条数据代表一个树节点** |
| `Ext.data.Tree` | 后台支撑类。`TreeStore` 管理的数据交给它管理，它是系列节点的数据容器，负责各节点的管理 |
| `Ext.tree.Panel` | 代表 ExtJS 的树 |
| `Ext.tree.View` | 与 `Ext.grid.View` 都继承 `Ext.view.Table`。与 `Ext.grid.View` 类似，也提供额外功能（如拖放） |
| `Ext.tree.plugin.TreeViewDragDrop` | 功能类，可在 `viewConfig` 中指定该对象以增加拖放功能 |

2. 在创建 `Ext.tree.Panel` 前**必须先定义 `Ext.data.TreeStore`**。TreeStore 最终得到的数据格式有如下两种形式：
   - **数组**：每个数组元素都是一个 `Ext.data.NodeInterface` 对象，这些对象自己也记录父子关系；
   - **对象**：该对象包含一个 **`root`** 属性，其值为 `Ext.data.NodeInterface` 对象，代表树的根节点。

3. `Ext.data.NodeInterface` 对象可配置项：

| 配置项 | 说明 |
|---|---|
| `text` | 该节点显示的文本 |
| `root` | 是否为根节点 |
| `children` | `Ext.data.NodeInterface` 对象数组，指示该节点的所有子节点 |
| `checked` | 该节点是否已勾选 |
| `depth` | 该节点的深度（根节点为 0，根节点的子节点为 1） |
| `expandable` | 该节点是否可展开 |
| `expanded` | 该节点是否已经处于展开状态 |
| `href` | 为该节点的文本指定超链接（把树当导航树时使用） |
| `hrefTarget` | 单击该节点时在哪个窗口打开超链接（类似 HTML `<a>` 的 `target`） |
| `icon` | 该节点图标 |
| `index` | 该节点在父节点中的位置（第三个节点是 2） |
| `isFirst` / `isLast` | 是否为第一个 / 最后一个节点 |
| `leaf` | 是否为叶子节点 |
| `parentId` | 该节点的父节点 ID |
| `qtip` / `qtitle` | 该节点提示信息 / 提示信息的标题 |

> [!note] 节点可以携带任意业务属性
> 除上表之外，`Ext.data.NodeInterface` 对象都可以指定**其他任意属性**，这些属性对树的构成不产生影响，**可作为业务数据**（这正是 6.9.4 表格树的基础）。

4. `Ext.tree.Panel` 继承 `Ext.panel.Panel`，需要指定如下选项：

| 选项 | 说明 |
|---|---|
| `store` | 树的数据中心（`Ext.data.TreeStore`） |
| `rootVisible` | 指定根节点是否可见 |
| `useArrows` | 是否使用 Vista 风格的箭头作为树节点展开/折叠按钮 |

```javascript
Ext.onReady(function() {
	// 定义一个静态树
	window.treeStore = Ext.create('Ext.data.TreeStore', {
		// 定义根节点
		root: {
			// 根节点的文本
			text: '中国',
			expanded: true,
			// 指定节点包含的子节点
			children:[
			   {text: '广东', expanded:true, 
				   children:[
					  {text: '广州', children:[
						 //leaf:false默认图标是一个文件夹，之前有展开+图标，但是点击后由于没有子节点，因此没反应
						  {text:'天河', leaf:false}, 
						  {text:'东山', leaf:true},  // leaf:true默认图标是一个小表格
						  {text:'越秀', leaf:false}
					  ]},
					  {text: '深圳', children:[
						  {text:'南山', leaf:false},
						  {text:'福田', leaf:true}
					  ]}
				   ]
			   },
			   {text:'陕西', expanded: true, children:[
				  {text:'西安', leaf:true},
				  {text:'宝鸡', leaf:true}
			   ]}
			]
		}
	});
	var tree = Ext.create('Ext.tree.Panel', {
		title: 'test',
		useArrows: true, // 使用true则展开的图标变成箭头
		width: 300,
		height: 250,
		store: treeStore,
		rootVisible: true,
		renderTo: Ext.getBody()
	})
});
```

> [!note] `leaf` 决定节点图标与行为
> 原书注释说明得很清楚：**`leaf: false` 默认图标是一个文件夹**，前面有展开 + 图标，但点击后由于没有子节点因此没反应；**`leaf: true` 默认图标是一个小表格**。所以「没有子节点但写了 `leaf: false`」会出现「能点但点不开」的怪现象。

##### 6.9.2 添加、删除、修改树节点

1. 当树创建完成后，**树的每个节点都是一个 `Ext.data.NodeInterface` 对象**，该对象提供如下方法动态添加、删除、修改节点：

| 方法 | 说明 |
|---|---|
| `appendChild()` | 传入 `Ext.data.NodeInterface` 对象或其数组，可为该节点添加多个子节点 |
| `remove()` | 删除该节点 |
| `set('text', xxx)` | 修改节点的 `text` 属性，改变该节点 |

```javascript
Ext.onReady(function() {
	// 禁止整个页面的右键
	Ext.getDoc().on('contextmenu', function(e) {
		e.stopEvent();
	});
	// 定义一个变量，用于保存当前正在操作的节点
	var curNode;
	// 创建菜单
	var menu = Ext.create('Ext.menu.Menu', {
		width: 100,
		bodyPadding: 5,
		items: [
		   {
			   text: '添加子节点',
			   handler: function() {
				   Ext.Msg.prompt('输入节点名', '请输入想添加的节点名', 
						   function(buttonId, text) {
							 if (buttonId == "ok") {
								 alert(curNode);
								 if (curNode) {						   				 
									 // 将它设为非子节点
									 curNode.data.leaf = false;
									 // 添加子节点
									 curNode.appendChild({text:text, leaf:true});
									 // 展开该节点
									 curNode.expand();
								 }
							 }
						   }
				   );
			   }
		   },
		   // 定义第二个菜单项
		   {
			   text:'修改节点',
			   handler: function() {
				   Ext.Msg.prompt('输入新名称', '请输入节点的新名称',
						   function(buttonId, text) {
							if (buttonId == "ok") {
								if(curNode) {					   		 			 
									curNode.set('text', text);
								}
							}
						   }
				   );
			   }
		   },
		   // 定义第三个菜单项
		   {
			   text:'删除',
			   handler: function() {
				   if(curNode) {
					   curNode.remove();
				   }
			   }
		   },
		]
	});
	// 定义一个静态树
	window.treeStore = Ext.create('Ext.data.TreeStore', {
		// 定义根节点
		root: {
			// 根节点的文本
			text: '中国',
			expanded: true,
			// 指定节点包含的子节点
			children:[
			   {text: '广东', expanded:true, 
				   children:[
					  {text: '广州', children:[
						 //leaf:false默认图标是一个文件夹，之前有展开+图标，但是点击后由于没有子节点，因此没反应
						  {text:'天河', leaf:false}, 
						  {text:'东山', leaf:true},  // leaf:true默认图标是一个小表格
						  {text:'越秀', leaf:false}
					  ]},
					  {text: '深圳', children:[
						  {text:'南山', leaf:false},
						  {text:'福田', leaf:true}
					  ]}
				   ]
			   },
			   {text:'陕西', expanded: true, children:[
				  {text:'西安', leaf:true},
				  {text:'宝鸡', leaf:true}
			   ]}
			]
		}
	});
	var tree = Ext.create('Ext.tree.Panel', {
		title: 'test',
		useArrows: true, // 使用true则展开的图标变成箭头
		width: 300,
		height: 250,
		store: treeStore,
		rootVisible: true,
		renderTo: Ext.getBody(),
		listeners: {
			itemmousedown: function(tree, record, item, index, evt) {
				if (evt.button == 2) {
					menu.showAt(evt.getPoint());
					curNode = record;
				}
			}
		}
	})
});
```

> [!note] 右键菜单树的实现套路（值得背下来）
> 1. `Ext.getDoc().on('contextmenu', e => e.stopEvent())` **屏蔽浏览器默认右键菜单**（`stopEvent` 见 5.6.1）；
> 2. 树的 `itemmousedown` 事件里判断 **`evt.button == 2`**（2 = 右键）；
> 3. `menu.showAt(evt.getPoint())` 在鼠标位置弹出菜单，同时把 `record` 存到外部变量 `curNode`；
> 4. 菜单项里用 `Ext.Msg.prompt()` 输入名字，再 `curNode.appendChild({text:text, leaf:true})` + `curNode.expand()`。

> [!warning] 原文笔误与注意点
> ① 添加子节点前用 **`curNode.data.leaf = false`** 直接改 data，绕过了 `set()`，属于非标准写法（标准应为 `curNode.set('leaf', false)`）；② 示例中 `alert(curNode)` 只是调试输出，实际使用应删除。

##### 6.9.3 带复选框的树节点

1. 可以为 `Ext.data.NodeInterface` 指定 **`checked`** 选项：**只要为节点指定了该选项（无论值是 true 还是 false），该节点就会带一个复选框**。值为 true 表明该节点已处于勾选状态，否则处于未勾选状态。

```javascript
window.treeStore = Ext.create('Ext.data.TreeStore', {
	// 定义根节点
	root: {
		// 根节点的文本
		text: '中国',
		expanded: true,
		// 指定节点包含的子节点
		children:[
		   {text: '广东', expanded:true, 
			   children:[
				  {text: '广州', children:[
					 //leaf:false默认图标是一个文件夹，之前有展开+图标，但是点击后由于没有子节点，因此没反应
					  {text:'天河', leaf:false, checked:false}, 
					  {text:'东山', leaf:true, checked:false},  // leaf:true默认图标是一个小表格
					  {text:'越秀', leaf:false, checked:false}
				  ],checked:false},
				  {text: '深圳', children:[
					  {text:'南山', leaf:false, checked:false},
					  {text:'福田', leaf:true}
				  ]}
			   ]
		   },
		   {text:'陕西', expanded: true, children:[
			  {text:'西安', leaf:true, checked:false},
			  {text:'宝鸡', leaf:true}
		   ]}
		]
	}
});
var tree = Ext.create('Ext.tree.Panel', {
	title: 'test',
	useArrows: true, // 使用true则展开的图标变成箭头
	width: 300,
	height: 250,
	store: treeStore,
	rootVisible: true,
	renderTo: Ext.getBody()
})
```

> [!warning] 原文笔误
> 示例中部分节点（如『福田』『宝鸡』）**没有写 `checked`**，因此这些节点不带复选框。这说明「写不写 `checked`」决定「有没有复选框」，而「值是 true 还是 false」只决定「是否勾选」。

##### 6.9.4 表格树

1. `Ext.tree.Panel` 可以指定一个 **`columns`** 选项，用于指定该树包含的全部数据列，`Ext.tree.Panel` 可以支持与 `Ext.grid.Panel` 相同的数据列。**为 `Ext.tree.Panel` 指定数据列时，一定要包含一个 `Ext.tree.Column`（xtype: `treecolumn`）列**，该列代表树形结构的列；其他列可以是任意 `Ext.grid.Panel` 支持的列。
2. 由于 `Ext.tree.Panel` 需要指定 `columns` 数据列，因此**创建 `Ext.data.TreeStore` 时每个节点除了包含必要的节点信息外，还应该包含额外的业务信息**（否则没法显示网格列）。

```javascript
Ext.onReady(function() {
	// 定义一个静态树
	window.treeStore = Ext.create('Ext.data.TreeStore', {
		// 定义根节点
		root: {
			// 根节点的文本
			text: '中国',
			expanded: true,
			// 指定节点包含的子节点
			children:[
			   // desc是额外的业务数据
			   {text: '广东',desc: '广东',expanded:true, 
				   children:[
					  {text: '广州', desc: '广州',children:[					  
						  {text:'天河', desc:'天河', leaf:false, checked:false}, 
						  {text:'东山', desc:'东山',leaf:true, checked:false},  
						  {text:'越秀', desc:'越秀',leaf:false, checked:false}
					  ],checked:false},
					  {text: '深圳', desc: '深圳',children:[
						  {text:'南山', desc:'南山',leaf:false, checked:false},
						  {text:'福田', desc:'福田',leaf:true}
					  ]}
				   ]
			   },
			   {text:'陕西', expanded: true, children:[
				  {text:'西安', desc:'福田',leaf:true, checked:false},
				  {text:'宝鸡', desc:'宝鸡',leaf:true}
			   ]}
			]
		},
		fields: ['text', 'desc']
	});
	var tree = Ext.create('Ext.tree.Panel', {
		title: 'test',
		useArrows: true, // 使用true则展开的图标变成箭头
		width: 300,
		height: 250,
		store: treeStore,
		rootVisible: true,
		renderTo: Ext.getBody(),
		columns:[
		   {
			   xtype: 'treecolumn',
			   text: '名称',
			   flex: 1,
			   sortable: true,
			   dataIndex: 'text'
		   },
		   {
			   xtype: 'gridcolumn',
			   text: '描述',
			   flex: 1,
			   sortable: true,
			   dataIndex: 'desc'
		   }			   
		]
	})
});
```

> [!note] 表格树的三个必要条件
> ① `columns` 中必须有 **`xtype: 'treecolumn'`** 的一列（通常 `dataIndex: 'text'`）；② TreeStore 上要声明 **`fields: ['text', 'desc']`** 把业务字段纳入；③ 每个节点除 `text`/`leaf` 等节点信息外还要带上业务字段（示例中的 `desc`）。

> [!warning] 原文笔误
> 节点 `{text:'西安', desc:'福田', ...}` 的 `desc` 写成了「**福田**」（深圳的一个区），应为「西安」。

##### 6.9.6 树节点的拖放与通过拖放更新底层数据

1. ExtJS 提供 **`Ext.tree.plugin.TreeViewDragDrop`** 插件，开发者只要为树组件通过 **`viewConfig`** 选项配置该插件，该树就会增加拖放功能。
2. **只配置 `viewConfig` 只是在界面上拖放，并未真正把数据「写入」底层数据库**。如果希望拖动时把对树组件的改变同步到底层数据库，可为「**放置**」事件（`drop`）添加事件处理函数：当用户放下节点时，**将拖动节点的 ID、新父节点的 ID 作为参数发送给服务器**，这样即可把拖动操作写入底层数据库。

```javascript
	var tree = Ext.create('Ext.tree.Panel', {
		title: 'test',
		useArrows: true, // 使用true则展开的图标变成箭头
		width: 300,
		height: 250,
		store: treeStore,
		rootVisible: true,
		renderTo: Ext.getBody(),
		viewConfig: {
			plugins:{
				ptype: 'treeviewdragdrop'
			}
		},
		columns:[
		   {
			   xtype: 'treecolumn',
			   text: '名称',
			   flex: 1,
			   sortable: true,
			   dataIndex: 'text'
		   },
		   {
			   xtype: 'gridcolumn',
			   text: '描述',
			   flex: 1,
			   sortable: true,
			   dataIndex: 'desc'
		   }			   
		]
	});
	/*
		dropPosition代表拖放的位置，有"before"，"after"或"append"3个值
		data的records代表正在被拖动的Model
		overModel代表放下的节点			
	*/
	tree.view.on('drop', function(node, data, overModel, dropPosition) {
		// 如果拖动成子节点
		if (dropPosition == 'append') {
			mgrId = overModel.data.id;
		}
		// 如果拖动成兄弟节点
		else if (dropPosition == 'before' ||
				 dropPosition == 'after') {
			mgrId = overModel.parentNode.data.id;
		}
	})
```

> [!abstract] drop 事件四个参数的含义（核心考点）
> | 参数 | 含义 |
> |---|---|
> | `node` | 事件源（树的 view） |
> | `data` | **`data.records` 代表正在被拖动的 Model** |
> | `overModel` | **放下的节点（目标节点）** |
> | `dropPosition` | 拖放的位置，取值 **`before`** / **`after`** / **`append`** |

> [!note] 目标父节点 ID 的推导规则
> - `dropPosition == 'append'`（成为子节点）→ 新父节点就是 **`overModel`** 自己，取 `overModel.data.id`；
> - `dropPosition == 'before'` 或 `'after'`（成为兄弟节点）→ 新父节点是 **`overModel.parentNode`**，取 `overModel.parentNode.data.id`。
> 拿到「被拖节点 ID + 新父节点 ID」后发 [[Ajax]] 请求即可把拖放持久化到数据库。

> [!warning] 语料缺失与笔误
> ① 原文从 **6.9.4 直接跳到 6.9.6，缺 6.9.5**（语料抽取遗漏，笔记不臆造内容）；② `drop` 回调中 `mgrId` **未用 `var` 声明**，会泄漏为全局变量，应写 `var mgrId = ...`；③ 示例只计算了 `mgrId` 并未真正发请求，落库部分需自行补全。

## 第三部分 Prototype 轻量库

> [!tip] 为什么把 Prototype 放最后
> Prototype 不提供任何 UI 组件，它只是一组**工具函数 + 混入机制**。放在 jQuery 与 ExtJS 之后复习，正好可以横向对比：同样一件事（取元素、发请求、解析 [[JSON]]），三个库各自怎么写。

### 第 7 章 Prototype 库详解

> [!abstract] 本章主线
> 前两章的 jQuery 与 ExtJS 都是「大而全」的库，Prototype 走的是另一条路：**它是一个纯粹的 JavaScript 代码库（只是一组函数），不提供任何 UI 组件**。本章主线是：**`Prototype` 对象（版本/浏览器判断）→ 8 个 `$` 系工具函数（`$( ) / $$( ) / $A( ) / $F( ) / $w( ) / $H( ) / $R( ) / Try.these( )`）→ JSON 支持 → 自定义对象与类（`Element` / `Element.Methods` / `Enumerable`）**。核心思想是**用少量工具函数把原生 **DOM** 操作变短、变得可链式、变得跨浏览器**。

> [!tip] 复习建议
> Prototype 的价值不在 API 数量，而在「**混入（mixin）**」这个设计：`Element.Methods` 的方法被混入 DOM 元素本身，`Enumerable` 的方法被混入 Array/Hash 等集合类——**所以你能直接写 `$('up').addClassName('solid')`**。理解这一点，本章所有 API 就串起来了。

#### 7.1 下载和安装 Prototype

1. 使用 **Prototype.js 的 1.7 版本**。Prototype.js 是一个**纯粹的 javascript 代码库**，因为它只是一个函数库，所以它可以应用到任何页面，包括静态页面、jsp、asp 等，并且**跨浏览器**。
2. 使用时**只需引入 Prototype.js 文件即可**（不需要 CSS、不需要图片资源）。

```html
<script type="text/javascript" src="prototype.js"></script>
```

> [!note] 三个库的安装成本对比
> | 库 | 需要引入什么 | 是否提供 UI 组件 |
> |---|---|---|
> | **jQuery** | 1 个 js | 否（UI 由 jQuery UI 提供） |
> | **ExtJS** | js + CSS（3 种风格）+ 语言包 | **是**（整套组件体系） |
> | **Prototype** | **仅 1 个 js** | 否（纯函数库） |

> [!warning] 语料缺失：缺 7.1.1、7.1.2
> 原文在「7.1 下载和安装」之后**直接是 7.1.3 使用 Prototype 对象**，7.1.1、7.1.2 两小节未被抽取进来。本章语料**只到 7.4.3 为止**，7.4.4 之后（包括 Prototype 的 Ajax 支持 `Ajax.Request`、`Ajax.Updater`、`Ajax.PeriodicalUpdater`、`Form.serialize`、`Event` 事件等）**全部未纳入语料**，笔记不臆造内容，详见文末「未纳入源文件」。

##### 7.1.3 使用 Prototype 对象

1. Prototype 库提供一个 **`Prototype` 对象**，该对象有几个属性：

| 属性 / 子属性 | 说明 |
|---|---|
| `Version` | 返回 Prototype 库的版本号 |
| `Browser` | 用于判断用户的浏览器 |
| `Browser.IE` | 如果是 IE 浏览器，返回 true |
| `Browser.Opera` | Opera 浏览器 |
| `Browser.WebKit` | 浏览器为 Safari、Chrome 等，返回 true |
| `Browser.Gecko` | 浏览器为 Mozilla、FireFox，返回 true |
| `Browser.MobileSafari` | 移动版 Safari |
| `BrowserFeatures` | 用于判断浏览器是否**支持指定特性** |

2. 还提供如下两个方法：

| 方法 | 说明 |
|---|---|
| `emptyFunction` | 一个空函数，对应 `function() {}` |
| `K` | **直接返回参数本身**的函数，对应 `function(x) {return x}` |

```html
<body>
<script type="text/javascript" src="prototype.js"></script>
<script type="text/javascript">
	document.writeln("Prototype库的版本为："+Prototype.Version+"<br/>");
	document.writeln("客户端浏览器是否为FireFox："+Prototype.Browser.Gecko+"<br/>");
	document.writeln(Prototype.K("测试"));
</script>
</body>
</html>
```

> [!warning] 原文笔误
> 属性表中的 **`BrowsFeatrues`** 应为 **`BrowserFeatures`**（原书漏了一个 e）。

> [!note] 与 jQuery / ExtJS 的浏览器判断对比（呼应 3.4.2 / 5.2.1）
> | 库 | 浏览器判断 | 特性判断 |
> |---|---|---|
> | Prototype | `Prototype.Browser.IE/Opera/WebKit/Gecko/MobileSafari` | `Prototype.BrowserFeatures` |
> | jQuery | `$.browser`（1.9 起移除） | `$.support` |
> | ExtJS | `Ext.is`（`Ext.isIE` 等） | `Ext.supports` |
> 三者的演进方向一致：**从「判断浏览器」转向「判断特性」**。

#### 7.2 Prototype 工具函数

> [!abstract] 8 个工具函数速查
> | 函数 | 作用 | 返回 |
> |---|---|---|
> | `$(idOrElement...)` | 按 id 取元素 | 单个元素 / 元素数组 |
> | `$$(cssSelector...)` | 按 CSS 选择器取元素 | **数组** |
> | `$A(iterable)` | 把集合或字符串转成 Array | Array |
> | `$F(idOrElement)` | 取**表单控件的值** | 字符串 |
> | `$w(str)` | 按空格分割字符串 | 字符串数组 |
> | `$H(obj)` | 把对象转成 Hash（类似 Java Map） | Hash 对象 |
> | `$R(start, end[, exclusive])` | 构造 ObjectRange 区间对象 | ObjectRange |
> | `Try.these(fn1, fn2...)` | 依次调用函数，取第一个成功返回的值 | 第一个成功返回值 / `undefined` |

##### 7.2.1 使用 $() 函数

1. 利用 `$()` 函数访问元素：
   - `$(String tagName)`：直接获取 id 为 tagName 的 HTML 元素；
   - `$(String tagName1, String tagName2)`：获取 id 为 tagName1、tagName2 的 HTML 元素**数组**，可以传入不止 2 个。

```html
<script type="text/javascript">
function clickHandler() {
	$('out').innerHTML= $("name1","name2");
}
</script>
<input onclick="clickHandler();" type="button" value="按钮"/></br>
<input id="name1" name="name1" type="text" value="first"/></br>
<input id="name2" name="name2" type="text" value="first"/></br>
<div id="out"></div> 
</body>
</html>
```

2. **如果一个页面有两个 ID 相同的 HTML 元素，只返回第一个**。
3. **对于 IE 6.0**：其 `getElementById()` 可以根据 HTML 元素的 **`name` 属性**来获取（传入 name 也能得到 DOM 对象）。由于 `$()` 底层使用 `getElementById()`，**因此也会出现这种情况**：如果有两个元素，其中一个的 name 和另一个的 id 相同，在 IE 6.0 中 `$()` 返回第一个元素。
4. **`$()` 不仅可以使用 HTML 元素的 id 属性作为参数，还可以使用元素本身作为参数**。

> [!warning] 三个必须记住的坑
> ① 页面上 **id 重复时 `$()` 只返回第一个**（HTML 规范本不允许重复 id）；② **IE6 会把 name 当 id 用**，这是 `$()` 在老 IE 上行为不一致的根源；③ `$()` 传元素本身会原样返回——这个特性常被用来「统一参数类型」。

##### 7.2.2 使用 $$() 函数

1. `$$()` 和 `$()` 作用一致，**只是该函数的参数是一个或多个合法的 CSS 选择器**，返回该选择器所对应的 HTML 元素组成的**数组**。

```html
<body>
<script type="text/javascript" src="prototype.js"></script>
<span id="a">Test</span>
<span>java</span>
<span class="pt9">j2ee</span> 
<div class="pt9">xml</div>
<hr/>
<script type="text/javascript">
	// 返回页面中所有<span../>元素
	var eleList = $$('span');
	for (var i=0 ; i<eleList.length; i++) {
		document.writeln('$$("span")的'+i+"个元素为："+eleList[i].innerHTML+"<br/>");		
	}
	// 返回页面中ID为a的元素
	eleList = $$("#a");
	for (var i=0 ; i<eleList.length ; i++) {
		document.writeln('$$("#a")的'+i+"个元素为："+eleList[i].innerHTML+"<br/>");	
	}
	// 返回页面中class为pt9的元素
	eleList = $$(".pt9");
	for (var i=0 ; i<eleList.length ; i++) {
		document.writeln('$$(".pt9")的'+i+"个元素为："+eleList[i].innerHTML+"<br/>");	
	}
</script>
</body>
```

2. 也支持复杂选择器：

```javascript
// 返回所有位于id为java元素之内且具有rel属性的<a.../>元素
$$('#java a[rel]')
// 返回所有href属性为http://的<a.../>元素
$$('a[herf="http://..."]')
// 返回位于id为crazyit、leegang的元素之内的所有<a.../>元素
$$('#crazyit a', "#leegang a");
```

> [!warning] 原文笔误
> 第二个复杂选择器写作 **`a[herf="http://..."]`**，正确属性名是 **`href`**（`herf` 拼错）。另外注释说「返回所有 href 属性为 http:// 的元素」，与实际选择器语义（精确等于某个 URL）也不完全一致。

> [!note] `$()` 与 `$$()` 的核心区别
> `$()` 参数是 **id**（或元素），返回**单个元素**（多参数时返回数组）；`$$()` 参数是 **CSS 选择器**（可多个），**永远返回数组**。这与 jQuery 的 `$('#id')` / `$('.cls')` 统一返回 jQuery 对象的设计思路不同——Prototype 更贴近原生。

##### 7.2.3 使用 $A() 函数

1. `$A()` 能把单个集合对象转换为一个 **Array 对象**。结合 Prototype 的 Array 类，能方便地把任何可枚举列表转换或拷贝到一个 Array 对象。**比较常用的用途是遍历 HTML 的节点列表**。

```html
<body>
<script type="text/javascript" src="prototype.js"></script>
<div id="menuBar">
	<div>文件</div>
	<div>编辑</div>
	<div>查看</div>
</div>
<script type="text/javascript">
	// 获得id为menuBar的元素，再获取该元素的所有div子元素
	// 返回一个HTMLCollection
	var fileList = $("menuBar").getElementsByTagName("div");
	// 将fileList转换成一个数组
	var fileArray = $A(fileList);
	// 输出
	for (var i=0 ; i<fileArray.length; i++) {
		
		document.writeln(fileArray[i].innerHTML+"<br/>");
	}
	// 该函数还可以操作字符串，它把字符串转换成数组，每个字符作为一个数组元素
	var str = "crazyit";
	var strArray = $A(str);
	for (var i=0 ; i<strArray.length ; i++) {
		document.writeln(strArray[i]+"<br/>");
	}
</script>
</body>
```

2. **如果传入的不是一个集合，而是一个普通变量，返回空数组**。

> [!note] 为什么需要 $A()
> `getElementsByTagName()` 返回的是 **HTMLCollection**（类数组，没有 `map`/`filter`/`each` 等方法）。`$A()` 把它变成真正的 Array，之后就能用 7.4.3 `Enumerable` 混入进来的 `each`/`collect`/`findAll` 等一整套方法——这就是「工具函数 + 混入」组合的价值。

##### 7.2.4 使用 $F() 函数

1. `$F()` 函数用于**获取表单控件的值**（如 input、textArea、select 元素等）。该函数**既可以用表单控件的 id 作为参数，也可直接使用表单控件作为参数**。
2. **`$F()` 不要求表单控件处于 `<form/>` 元素内**；它不管表单控件位于哪个 `<form/>` 元素内，**总是返回第一个满足要求的表单控件**。

```html
<body>
<script type="text/javascript" src="prototype.js"></script>
<input type="text" id="text1" name="text1"/>
<input type="text" id="text2" name="text2"/>
<textarea cols="40" rows="2" id="text3"></textarea><br/>
<input type="button" onclick="clickHandler()" value="显示"/>
<div id="show"></div>
<script type="text/javascript">
	function clickHandler() {
		$("show").innerHTML=$F("text1")+"</br>"+$F("text2")+"</br>"+$F("text3");
	}
</script>
</body>
```

3. **`$()` 函数获取的是表单域本身（一个 HTML 元素），而 `$F()` 获取的是表单域的值**。

> [!note] 一句话区分
> `$('text1')` → `<input>` 元素；`$F('text1')` → 输入框里**填的字符串**。类比 jQuery：`$('#text1')` vs `$('#text1').val()`。

##### 7.2.5 使用 $w() 函数

1. `$w()` 用于将字符串**以空格作为分隔符**分割成字符串数组。

```html
<body>
<script type="text/javascript" src="prototype.js"></script>
<script type="text/javascript">
	var str = "www crzaiy java";
	var strArray = $w(str);
	for (var i=0 ;i<strArray.length ; i++) {
		document.writeln(strArray[i]+"<br/>");
	}
</script>
</body>
```

> [!warning] 原文笔误
> 示例字符串 **`"www crzaiy java"`** 中的 `crzaiy` 应为 **`crazyit`**（字母顺序打乱）；另外正文「分割符」规范写法为「分隔符」。

##### 7.2.6 使用 $H() 函数

1. 用于将 javascript 对象转换成 **Hash 对象**。**Hash 类是 Prototype 库提供的一个类，它类似 java 语言里的 Map 数据结构**。

```javascript
	// 将navigator对象的属性名和值转换成对应的HashMap对象
	var nav = $H(navigator);
	// 输出HashMap对象
	alert(nav.inspect());
```

> [!note] Hash 的定位
> JS 原生对象当 Map 用会有原型链污染等问题，Prototype 用 `Hash` 类封装了一层（`inspect()` 可打印内容）。这与 ExtJS 的 **`Ext.util.HashMap`**（5.7.1）是同一类需求的不同实现。

##### 7.2.7 使用 $R() 函数

1. 用于构造 **`ObjectRange`** 对象。`ObjectRange` 也是 Prototype 库的自定义类，包含一些简单工具方法，可以很方便地枚举该对象里的元素。
2. **`$R(start, end[, exclusive=false])`**：`start` 指定起始值，`end` 指定结束值，**`exclusive` 指定是否排除两个边界值，默认不排除**。

```javascript
// 构造一个ObjectRange对象
var range = $R(10, 20, false);
// 遍历ObjectRange对象的每个元素
range.each(function(value, index) {
	document.writeln(value+"<br/>");
});
```

##### 7.2.8 使用 Try.these() 函数

1. `Try.these()` 允许传入**一系列函数**作为参数，它将**依次调用**这些函数，**找到第一个能成功返回值的函数**，并把该函数的返回值作为 `Try.these()` 的返回值。**如果这一系列函数都没有返回值，`Try.these()` 将返回 `undefined`**。
2. 该函数主要为满足 JS 在不同浏览器上运行的需要：同样的 JS 函数在不同浏览器可能有不同的结果，甚至运行失败。传统做法是循环调用每个函数并用 `try..catch` 捕获异常，例如：

```javascript
var MSXML = ["MSXML2.XMLHTTP.5.0", "MSXML2.XMLHTTP.4.0","MSXML2.XMLHTTP.3.0", "MSXML2.XMLHTTP", "Microsoft.XMLHTTP"];
for (var n=0 ; n<MSXML.length ; n++) {
	try {			
		xmlrequest = new ActiveXObject(MSXML[n]);
		break;
	} catch(e) {
	}
}
```

可使用 `Try.these()` 修改为：

```javascript
var objXMLHttp = Try.these(
	function() {return new XMLHttpRequest();},
	function() {return new ActiveXObject('MSXML2.XMLHTTP.5.0');},
	function() {return new ActiveXObject('MSXML2.XMLHTTP.4.0');},
	function() {return new ActiveXObject('MSXML2.XMLHTTP.3.0');},
	function() {return new ActiveXObject('MSXML2.XMLHTTP');},
	function() {return new ActiveXObject('Microsoft.XMLHTTP');},
);
```

> [!abstract] 这是本章与第 2 章最重要的呼应点
> 上面这段循环正是 **2.6.1 创建跨浏览器 **XMLHttpRequest** 对象**的标准写法！`Try.these()` 把它压缩成一行声明：**优先 `new XMLHttpRequest()`，失败则依次降级到各版本 ActiveX**。这也解释了为什么 `Try.these()` 的参数是**函数引用而不是函数调用**——只有引用才能延迟到真正需要时才执行、才抛异常。

> [!warning] 原文笔误
> 示例最后一个参数后**多了一个逗号**（`...'Microsoft.XMLHTTP');` 之后的 `,`），在旧版 IE 中会导致语法错误。实际使用应去掉尾部逗号。

#### 7.3 Prototype 的 JSON 支持

1. Prototype 为 **`Object` 类提供一个 `toJSON()` 静态方法**，该方法用于将 **Date、Object、Array、Hash、Number** 等对象转换为 [[JSON]] 格式字符串。
2. 还为 **`String` 类**增加了三个与 JSON 相关的方法：

| 方法 | 说明 |
|---|---|
| `isJSON()` | 判断指定字符串是否为合法的 JSON 字符串 |
| `evalJSON([sanitize=false])` | 将指定字符串转换成 JSON 对象 |
| `toJSON()` | 将指定字符串转换成 JSON 字符串 |

```javascript
	var date = new Date();
	// 将Date转换成JSON字符串
	document.writeln("日期对应的JSON字符串为："+date.toJSON()+"<br/>");
	var p = {
		name: 'yeeku',
		age: 30		
	};
	// 将对象转换为JSON字符串
	document.writeln("普通对象对应的JSON字符串为："+Object.toJSON(p)+"<br/>");
	var books = ["java", "xml"];
	// 将数组转换成JSON字符串 ["java","xml"]
	document.writeln("数组的JSON字符串为："+Object.toJSON(books)+"<br/>");
	var hash = $H({name:"yeeku", age:30});
	// 将Hash对象转换成JSON字符串
	document.writeln("Hash对象的JSON字符串为："+Object.toJSON(hash)+"<br/>");
	// 将数值对象转换成JSON字符串
	document.writeln("数值的JSON字符串："+Object.toJSON(45)+"<br/>");
	// 定义一个JSON格式字符串
	var str = '{"name":"yeeku", "age":30}';
	// 将JSON格式字符串转换成JSON对象
	var author = str.evalJSON();
	document.writeln('author对象的name值为:'+author.name+"</br>");
	// 合法的JSON字符串 
	// true。""crazyit""是合法json，而"crazyit"不是
	document.writeln('"\"crazyit\"".isJSON()的结果为: '+"\"crazyit\"".isJSON()+"<br/>");
```

> [!note] 原书给出的重要结论
> **JSON 的格式要求所有 key 都处于引号之内**（指 JSON **字符串**），但从前面的程序可以看出，**实际定义 JSON 对象时 key 则无须处于引号之内**（指 JS 对象字面量 `{name:'yeeku', age:30}`）。另外：`"\"crazyit\""`（即带引号的 `crazyit`）才是合法 JSON，裸的 `crazyit` 不是。

> [!warning] 与 2.4.3、5.3.7 的对照与安全提醒
> | 库 | 序列化 | 反序列化 |
> |---|---|---|
> | 原生（无） | 需自己拼 | `eval("("+str+")")`（**不安全**，见 2.4.3） |
> | Prototype | `Object.toJSON(obj)` | `str.evalJSON()` |
> | jQuery | `$.param()` / `JSON.stringify` | `$.parseJSON()` |
> | ExtJS | `Ext.JSON.encode()` | `Ext.JSON.decode()` |
> `evalJSON()` 的 `sanitize` 参数（默认 false）若设为 true 会对字符串做安全过滤，处理不可信来源的 JSON 时应开启。

#### 7.4 Prototype 的自定义对象和类

##### 7.4.1 使用 Element 对象

1. 该类提供了一系列方法用于简化 HTML 元素的操作，包括**通过 CSS 改变 HTML 元素的外观**，或**直接提供一系列方法为 HTML 元素提供动态显示效果**。`Element` 类大致提供如下常用方法：

| 方法 | 说明 |
|---|---|
| `addClassName(element, className)` | 为某个 HTML 元素增加 CSS 样式。`element` 可以是 ID 也可以直接是该元素 |
| `classNames(element)` | 返回某个 HTML 元素上所有的 CSS 样式 |
| `removeClassName(element, className)` | 删除 CSS 类 |
| `hasClassName(element, className)` | 判断某个元素是否包含指定的 CSS |
| `cleanWhitespace(element)` | 如果该元素的某个子元素只有文本值且文本值是空白，则该子元素被删除 |
| `empty(element)` | 判断某个元素是否为空，或只包含空字符串 |
| `getDimensions(element)` | 获取某个 HTML 元素的大小，返回值有 `height` 和 `width` 两个属性 |
| `hide(elem1[, elem2[, elem3[...]]])` | 同时隐藏多个 HTML 元素，通过设置 `style.display='none'` 隐藏，**会释放元素在页面上占有的空间** |
| `insert(element, {position:content})` / `insert(element, content)` | 在 element 的**之前、之后、顶端、底端**插入 content。position 可取 `before`、`after`、`top`、`bottom`；**不指定 position 时默认插入 element 的底端** |
| `makeClipping(element)` | 通过 `overflow` 设置内容溢出 |
| `makePositioned(element)` | 将某个元素的内联 CSS `style.position` 设置为 `relative` |
| `remove(element)` | 从 document 对象中删除指定的 HTML 元素 |
| `scrollTo(element)` | 将 window 滚动到对象所在位置 |
| `show(elem1[, elem2[, elem3[...]]])` | 将多个 HTML 元素显示出来，通过设置 `style.display` 为 `""` 完成，**与 hide 正好相反** |
| `toggle(elem1[, elem2[, elem3[...]]])` | 控制传入的多个 HTML 元素在显示、隐藏之间切换 |
| `undoClipping(element)` | 恢复元素的 `style.overflow` 的值 |
| `undoPositioned(element)` | 将元素的 `style.position` 设置为 `""` |
| `update(element, html)` | 设置给定 HTML 元素的 `innerHTML` 属性。**如果 html 参数中包含 `<script>`，它们不会被包含进去，但是会被执行** |
| `visible(element)` | 判断某个 HTML 元素是否可见，可见返回 true，否则 false |

```html
<body>
<input type="button" onclick="chg()" value="增加立体效果"/>
<div id="up">有立体效果的层</div>
<div id="div1">层1</div>
<div id="div2">层2</div>
<div id="div3">层3</div>
<br/>
<input type="button" onclick="set()" value="设置position"/>
<input type="button" onclick="unset()" value="取消position"/>
<div id="div4" style="left:80px;top:20px">
移动的层
</div>
<br/>
<!-- insert()动态更新HTML -->
<div id="test" style="border:2px solid black;width:200px;">
	<div>test元素的第一个子元素</div>
	<div>test元素的最后一个子元素</div>
</div>
<!-- 在div边框外之下插入 -->
<input type="button" value="After插入" onclick="Element.insert($('test'), {after:'<b>After插入的内容</b><br/>'});"/>
<!-- 在div边框外之上插入 -->
<input type="button" value="Before插入" onclick="Element.insert($('test'), {before:'<b>Before插入的内容</b><br/>'});"/>
<!-- 在div边框内test元素下插入 -->
<input type="button" value="Top插入" onclick="Element.insert($('test'), {top:'<b>Top插入的内容</b><br/>'});"/>
<!-- 在div边框内test元素上插入 -->
<input type="button" value="Bottom插入" onclick="Element.insert($('test'), {bottom:'<b>Bottom插入的内容</b><br/>'});"/>
<script type="text/javascript" src="prototype.js"></script>
<script type="text/javascript">
function chg() {
	// 为up元素增加solid的CSS样式
	Element.addClassName("up", "solid");
	// 同时控制div1、div2、div3三个元素的显示和隐藏
	Element.toggle("div1");
	Element.toggle("div2");
	Element.toggle("div3");
}
function set() {
	// 设置style.position属性为relative
	Element.makePositioned("div4");
}
function unset() {
	// 设置style.position属性为""
	Element.undoPositioned("div4");
}
</script>
</body>
```

> [!note] insert() 的 4 个位置（必考）
> | position | 插入位置 |
> |---|---|
> | `before` | **元素之外**、元素之前（同级） |
> | `after` | **元素之外**、元素之后（同级） |
> | `top` | **元素之内**、作为第一个子元素 |
> | `bottom` | **元素之内**、作为最后一个子元素（**默认**） |
> 这与 jQuery 的 `before()/after()/prepend()/append()`（3.4.6）一一对应，只是 Prototype 用一个函数 + position 参数实现。

> [!warning] 原文笔误
> ① `removeClassName` 的说明写成「删除 **cass**」，应为 **css**；② position 的取值写成 **`botton`**，应为 **`bottom`**；③ `update` 的说明中 `<scirpt>` 应为 **`<script>`**；④ 示例中 `</br>` 应为 `</br>`→`<br/>`（`</br>` 不是标准标签，本章多处出现）。

##### 7.4.2 使用 Element.Methods

1. `Element.Methods` 里包含的方法与 `Element` 里包含的方法**大致相似**，只是 **`Element.Methods` 里定义的方法被直接混入（mix in）DOM Element 元素，因此可以直接使用 DOM Element 元素来调用这些方法**：

```javascript
$("up").addClassName("solid")
```

2. **`Element.Methods` 更符合面向对象的思维方式**。

> [!note] 混入（mixin）带来的两种等价写法
> | 写法 | 示例 | 风格 |
> |---|---|---|
> | 静态方法式 | `Element.addClassName("up", "solid")` | 面向过程，第一个参数是目标 |
> | 混入式（推荐） | `$("up").addClassName("solid")` | **面向对象**，方法属于元素自己 |
> 这正是 Prototype 最重要的设计思想：**把工具方法「注入」到原生对象上**。同样的思想也体现在 7.4.3 的 `Enumerable`（注入到 Array/Hash）。

##### 7.4.3 使用 Enumerable

1. `Enumerable` 提供大量**操作数组、集合和枚举**的方法。**通常不能直接创建 `Enumerable` 对象**，它是 Prototype 库的基础，它的方法被**混入其他类、对象**中，从而允许其他类或对象调用这些方法。
2. 在 `Enumerable` 里许多方法**可以使用函数作为参数**：

| 方法 | 说明 |
|---|---|
| `each(iterator)` | 遍历每个元素。`iterator` 形如 `function(value, index)` |
| `all([iterator])` | 测试集合中**所有**元素是否满足条件。任一元素返回 false/null 则整体返回 false，否则 true。不传 iterator 时，只要有一个元素是 false 或 null 就返回 false |
| `any(iterator)` | 测试集合中是否**存在任一**元素满足条件 |
| `collect(iterator)` | 用 iterator 依次处理每个元素，把处理结果收集成数组返回 |
| `detect(iterator)` | 获取集合中**第一个**满足条件的元素（iterator 返回 true 时） |
| `find(iterator)` | **与 detect 效果相同** |
| `findAll(iterator)` | 获取集合中**所有**满足条件的元素，返回数组 |
| `grep(pattern [, iterator])` | 找出所有**匹配 pattern 正则表达式**的元素并返回 |
| `include(obj)` | 判断集合是否包含对象 |
| `inject(initValue, iterator)` | 递归执行。`iterator` 形如 `function(accumulator, value, index)`，**上一次执行的结果总是传给 `accumulator`**；第一次迭代时 `accumulator` 等于 `initValue`，最后返回 accumulator 的值 |
| `invoke(methodName[, arg1[, arg2[...]]])` | 依次用每个元素作 this 调用 `methodName` 方法，并额外传入 arg1、arg2 等参数，返回所有返回值组成的数组 |
| `map(iterator)` | **与 collect 相同** |
| `max([iterator])` | 指定 iterator 时返回处理结果的最大值；否则返回集合中的最大值 |
| `member(obj)` | **与 include() 相同** |
| `min([iterator])` | 指定 iterator 时返回处理结果的最小值；否则返回集合中的最小值 |
| `partition([iterator])` | 处理结果为 true 的元素组成**第一个数组**，其余组成**第二个数组**返回 |
| `pluck(propertyName)` | 返回集合所有元素的指定属性值组成的数组 |
| `reject(iterator)` | **与 findAll() 相反** |
| `sortBy(iterator)` | 根据 iterator 返回值对集合元素排序，返回排序后的数组 |
| `toArray()` | **与 entries() 方法完全相同** |
| `zip(collection[, collection2[, ...collectionN[, transform]]])` | 把 collection1 到 collectionN 中**相同索引**的元素抽取出来组成一个一维数组，最后返回多个一维数组组成的**二维数组** |

> [!note] 与 ES5 数组方法的对照（帮助记忆）
> | Prototype / Enumerable | ES5+ 等价 |
> |---|---|
> | `each` | `forEach` |
> | `collect` / `map` | `map` |
> | `findAll` / `select` | `filter` |
> | `detect` / `find` | `find` |
> | `all` / `any` | `every` / `some` |
> | `inject` | `reduce` |
> | `pluck` | `map(o => o[prop])` |
> **`inject` 就是 `reduce`、`pluck` 就是「map 取属性」——这样记最快。**

> [!warning] 原文笔误
> `reject(iterator)` 的说明写作「**有** findAll() 相反」，应为「**与** findAll() 相反」（漏了「与」字）。

> [!warning] 语料缺失：本章在 7.4.3 处中断
> 语料**到 `zip()` 说明即结束**，7.4.4 及其后所有小节（按 Prototype 常见章节编排，应包含 `Ajax.Request` / `Ajax.Updater` / `Ajax.PeriodicalUpdater`、`Form.serialize`、`Event` 事件机制、`Template` 模板等）**均未纳入语料**。这意味着：**本书第 7 章最关键的「Prototype 如何发 Ajax 请求」在本笔记中没有原始语料支撑，故不作任何补充**，请对照原书复习。

## 未纳入源文件

> [!warning] 整章缺失：第 4 章
> 本次合并的 6 个成员为第 1、2、3、5、6、7 章，**第 4 章整章未纳入语料**（`groups.json` 中该组 `n_members: 6`，没有第 4 章对应的语料文件）。**该章标题、主题与内容在语料中均无任何记录，本笔记不臆造**。
> 从全书结构推断：第 1 章概述、第 2 章原生 **XMLHttpRequest**、第 3 章 **jQuery**、第 5/6 章 **ExtJS**、第 7 章 **Prototype**，第 4 章大概率是另一个 Ajax 相关库或框架的详解（原书目录需查纸质版确认）。

> [!note] 各章内部的语料缺口（原书小节/图表在文本抽取中丢失）
> | 位置 | 缺失内容 |
> |---|---|
> | 第 1 章 | 缺 1.1、1.2 两小节，以及 1.3.2～1.3.5（正文由 1.3.1 直接跳到 1.3.6） |
> | 第 3 章 | 缺 3.1.2、3.6 两小节 |
> | 第 5 章 | 缺 `5.1` 小节标题（直接进入 5.1.1），5.5.2 之后的小节未展开 |
> | 第 6 章 | 缺 **6.3.3**（疑为 `Ext.menu.ColorPicker`）、**6.5.3**、**6.9.5** |
> | 第 7 章 | 缺 **7.1.1、7.1.2**；且**语料在 7.4.3 `zip()` 处整体中断**，7.4.4 之后全部缺失（含 Prototype 的 Ajax 支持 `Ajax.Request` 等） |
> | 全书 | 所有原书**插图与图号**在文本抽取中丢失，笔记中以「建议复习原书图表」提示，需回原书对照 |

> [!warning] 原书正文中的笔误（已在对应小节用 `[!warning]` 标注，此处汇总以便速查）
> | 章节 | 原文 | 正确写法 |
> |---|---|---|
> | 第 1 章 | 全程 / 全称、脚不、`Aajx` | 全程（Asynchronous…）、脚本、`Ajax` |
> | 第 2 章 | `sencod.jsp`、`applicaiton`、`auther`、`readyStatus`、`XMLHttpRquest` | `second.jsp`、`application`、`author`、`readyState`、`XMLHttpRequest` |
> | 第 3 章 | `dblick`、`foucusout`、`targt`、`isDefalutPrevented`、`stopOneFire` | `dblclick`、`focusout`、`target`、`isDefaultPrevented`、`stopOnFalse` |
> | 第 5 章 | `Crazyit.Facory`、`widht`、`setHeigth`、`backgroud`、`selecotr`、`Ext.KeyMap`、`XMLHttpRqeust` | `Crazyit.Factory`、`width`、`setHeight`、`background`、`selector`、`Ext.util.KeyMap`、`XMLHttpRequest` |
> | 第 6 章 | `titile`、`anchro`、`allowblank`、`allowPattern`、`beforedestory`、`backgroud`、`comboxBox`、`fieldLable`、`publisDate`、`Prxoy` | `title`、`anchor`、`allowBlank`、`allowBlank`、`beforedestroy`、`background`、`ComboBox`、`fieldLabel`、`publishDate`、`Proxy` |
> | 第 7 章 | `BrowsFeatrues`、`a[herf=...]`、`crzaiy`、`botton`、`<scirpt>`、`cass` | `BrowserFeatures`、`a[href=...]`、`crazyit`、`bottom`、`<script>`、`css` |

> [!note] 原书内容上的矛盾（已在正文标注）
> 1. **第 3 章**：`:even` / `:odd` / `:animated` 等选择器说明前后不一致；`$.type` 示例把数组判为 `"number"`。
> 2. **第 5 章**：`Ext.Number.constrain(35, 10, 30)` 结果写成 `35`（与「约束到区间」语义矛盾）；`Ext.util.HashMap.contains(92)` 示例值与 key 不符。
> 3. **第 6 章**：6.2.11 方法表写 `hasPrev()/hasNext()`，示例却调用 `getPrev()/getNext()`；6.6.21 注释说「纵向排列」而代码是 `layout:'column'` 横向两列；6.8.6 排序结论写「按 id 倒序」而代码是按 name 降序。
> 4. **第 6 章**：6.8.1 / 6.8.4 中列名「书名」绑定 `author`、「作者」绑定 `name`，明显错位。

## 复习检查清单

> [!question] 全书自测（先盖住答案，能答出 80% 才算真正掌握）
> 1. Ajax 的全称是什么？它由哪 5 种既有技术组合而成？它的 3 个特征是什么？
> 2. 原生 `XMLHttpRequest` 的 6 个方法、6 个属性分别是什么？调用顺序如何？
> 3. `readyState` 的 5 个状态分别代表什么？`onreadystatechange` 一共会触发几次？
> 4. 常见 HTTP 状态码（200/304/400/401/403/404/405/407/414/500）各代表什么？判断响应成功的条件怎么写？
> 5. GET 与 POST 在 Ajax 中的 6 点区别（大小限制、参数位置、编码、缓存、用途等）？
> 6. IE 的 Ajax 缓存问题怎么解决？为什么加随机参数或时间戳有效？
> 7. 为什么 `eval()` 解析 [[JSON]] 不安全？三个库各自用什么方法解析 JSON？
> 8. **同源策略** 的三要素是什么？它对 Ajax 造成了什么限制？书中提到的规避思路有哪些？
> 9. 书中给出的 12 条 JavaScript 性能优化建议，你能说出其中 8 条吗？
> 10. 为什么要做 XMLHttpRequest 对象池？判断「空闲」的条件是什么？
> 11. jQuery 的链式操作是怎么实现的？`$.extend` 与 `$.fn.extend` 的区别？
> 12. `attr()` 与 `prop()` 的区别从哪个版本开始分裂？哪些属性必须用 `prop()`？
> 13. `$.ajax()` 的 20 个常用选项中，你能说出 10 个吗？`dataType` 的 6 个取值是什么？
> 14. jQuery `Deferred` 的 3 种状态与 `done/fail/progress/always/then` 的关系？`$.when` 用来做什么？
> 15. `Ext.define` / `Ext.create` 的用法？`config` + `initConfig` 自动生成什么？
> 16. `Ext.get()` 与 `Ext.fly()` 的区别？为什么 flyweight 元素不能被缓存？
> 17. `Ext.util.DelayedTask` 的「后一次取消前一次」对应什么实用场景（防抖）？
> 18. `Ext.Ajax.request` 与原生 `XMLHttpRequest`、`$.ajax` 的 API 对照关系？`isUpload` 走什么机制？
> 19. ExtJS 组件继承树是怎样的？`Ext.panel.Panel` 比 `Ext.container.Container` 多了什么？
> 20. 8 种布局（vbox/hbox/accordion/border/table/column/auto/fit/card/anchor）各自的关键配置项？
> 21. Store / Proxy / Reader / Model 如何分工？`root`、`totalProperty`、`successProperty` 各是什么？
> 22. Grid 行编辑需要哪三处配置？`actioncolumn` 的 handler 如何拿到当前行数据？
> 23. 树的 `drop` 事件四个参数的含义？`dropPosition` 的 3 个取值如何推导新父节点 ID？
> 24. Prototype 的 8 个 `$` 系工具函数各做什么？`$()` 与 `$$()`、`$()` 与 `$F()` 的区别？
> 25. `Try.these()` 解决了什么问题？它与第 2 章创建跨浏览器 XHR 的代码是什么关系？
> 26. Prototype 的「混入」思想体现在哪两个类上？它带来了什么写法上的便利？
> 27. 同样一件事（取元素 / 改样式 / 发 Ajax / 解析 JSON），三个库分别怎么写？能默写出对照表吗？
> 28. 本次合并缺失第 4 章，回原书确认它的主题是什么？

## 相关笔记

- [[Ajax]] —— 本篇的主线概念，异步无刷新通信的统称
- **XMLHttpRequest** —— 第 2 章主角，原生 Ajax 的核心对象（`readyState` / `status` / `send`）
- **jQuery** —— 第 3 章主角（选择器、链式、`$.ajax`、`Deferred`）
- **ExtJS** —— 第 5、6 章主角（类系统、组件体系、布局、Grid/Tree）
- **Prototype** —— 第 7 章主角（`$` 系工具函数、Element、Enumerable）
- [[JavaScript]] —— 三库共同的语言基础
- **DOM** —— 元素操作、节点增删改查的公共底层
- [[JSON]] —— 第 2 章引入、第 5/7 章反复使用的数据交换格式
- **同源策略** —— 第 2 章 2.6.2，Ajax 必须面对的安全限制
- **跨域** —— **同源策略** 的直接后果与应对方向
- **JSONP** —— 第 5 章 `Ext.data.proxy.JsonP`、**跨域** 的经典解决方案
- [[HTTP]] —— 第 2 章状态码与请求头的知识背景

