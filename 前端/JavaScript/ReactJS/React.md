---
title: "React 入门到 Redux 实战（TodoList 主线）"
source: "5b24e4df8f7480c2.txt"
author: ""
tags:
  - 前端/JavaScript
  - 前端/React
  - 前端/Redux
  - 前端/脚手架
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 11749
---

# React 入门到 Redux 实战（TodoList 主线）

> [!abstract] 全文主线
> 这是一门**以 TodoList 为唯一主线贯穿始终**的 React 实战课：
> **脚手架搭建 → 工程目录 → 组件/**JSX** → 响应式与事件绑定 → 增删改 → 组件拆分与传值 → **虚拟DOM** → ref → **组件生命周期** → 动画 → **Redux** → 异步中间件 → react-redux**。
> 后半段本质是把同一个 TodoList 从「组件内 `state`」逐步搬到「全局 `store`」，再逐步抽离 `actionTypes` / `actionCreator` / UI 组件 / 中间件 —— **每一步重构的动机都要背下来**，这正是本笔记的价值。

> [!tip] 复习建议
> 别按 API 记，按**重构动机链**记：
> `type` 硬编码易写错 → 拆 `actionTypes`；`action` 散落各处 → 收 `actionCreator`；异步逻辑塞组件 → 用 `redux-thunk` / `redux-saga`；组件又管 UI 又管逻辑 → 拆 UI 组件 / 容器组件。

> [!warning] 关于语料形态（重要，先读）
> 源文件为 **docx 抽取**，原文绝大多数代码是**截图/图片形式**，抽取后**只剩标题与讲解文字，代码块未被抽出**。
> 因此本笔记中**凡标有「（源文件代码块未抽取，按原文描述还原的标准写法）」的代码**，均为依据原文明确点名的标识符（如 `handleInputChange`、`setState`、`e.target.value`、`store.dispatch`）还原的标准写法，**不是原文逐字原文**。
> 原文**点名的命令、文件名、属性名、报错信息**则一律**原样保留**。

---

## 目录概览

| 编号 | 主题 |
|---|---|
| 1-5 | 脚手架 / 工程目录 / [[React]] 组件 / **JSX** / 响应式与事件绑定 |
| 6-9 | TodoList 增删 / 组件拆分与传值 / 代码优化 / 编程范式思考 |
| 10-11 | PropTypes 与 DefaultProps / props、state 与 render |
| 12-14 | 虚拟 DOM / 深入虚拟 DOM / diff 算法 |
| 15-17 | ref / 生命周期函数 / 生命周期使用场景（含 Ajax） |
| 18-19 | Charles mock 数据 / CSS 过渡动画 |
| 20-27 | **Redux** 概述 / 工作流 / 创建 store / action 与 reducer / 删除 / actionTypes / actionCreator / 总结 |
| 28-30 | UI 组件与容器组件拆分 / 无状态组件 |
| 31-35 | 异步请求 / redux-thunk / 中间件原理 / redux-saga / react-redux |

---

## 1 使用 react 官方脚手架搭建 demo

### 1.1 四步操作流程

| 步骤 | 操作 | 说明 |
|---|---|---|
| 1 | **切换 NPM 源** | **optional（可选）**。国内网络下常用，非必需 |
| 2 | **安装 react 官方脚手架** | 即 `create-react-app` |
| 3 | **通过脚手架构建应用** | 生成项目骨架 |
| 4 | **进入构建的应用并启动** | `cd` 进目录后启动开发服务器 |

```bash
# 源文件代码块未抽取，按原文描述还原的标准命令
npm install -g create-react-app      # 第 2 步：安装脚手架
create-react-app my-app              # 第 3 步：构建应用
cd my-app                            # 第 4 步：进入应用
npm start                            # 第 4 步：启动
```

> [!note] 核心考点
> 原文把「切 NPM 源」明确标为 **optional** —— 它不是构建流程的必需步骤，只是网络优化。

---

## 2 工程目录文件简介

### 2.1 package.json —— node 的入口

> [!note] 关键机制
> **运行 `npm start` 的命令实际就是在 `package.json` 中运行 `scripts` 里的 `start`，即 `npm run start`。**
> 然后会调用 **`react-scripts start`**。

```json
{
  "scripts": {
    "start": "react-scripts start"
  }
}
```

- 记住这条调用链：**`npm start` → `npm run start` → `react-scripts start`**。
- 这就是为什么项目里**看不到 webpack 配置**：`react-scripts` 把它封装起来了。

### 2.2 public 目录

| 文件 | 作用 |
|---|---|
| `favicon.ico` | **它控制左上角的图标**（浏览器标签页图标） |
| `Index.html` | **就是展示的页面**（HTML 模板，React 会把组件挂载进它的某个节点） |

### 2.3 src 目录

| 文件 | 要点 |
|---|---|
| **`Index.js`** | **程序运行的入口**，它引入 `app.js` |
| **`app.js`** | **将 logo 相关部分删除，则首页中的图片会消失** —— 说明首页内容完全由这个组件的 JSX 决定 |

**`index.js` 中的 `registerServiceWorker`**：

| 要点 | 说明 |
|---|---|
| 作用 1 | **用于将页面缓存到浏览器**，如果断网的情况下，**仍能看到页面** |
| 作用 2 | **它会和 `public/manifest.json` 配合使用**，用于**将它作为桌面上的快捷方式直接进入网页** |
| `manifest.json` 字段 | **`Short_name` 是快捷方式名称，`icons` 是快捷方式图标** |

```json
{
  "short_name": "...",
  "icons": [ ... ]
}
```

> [!warning] 易错点
> `short_name` 在原文里写作 **`Short_name`**（首字母大写）。JSON 的实际字段名是 **`short_name`**（全小写），`manifest.json` 里写错大小写会导致快捷方式名称不生效。**此处按原文笔误标注。**

---

## 3 React 组件

### 3.1 如何定义 react 组件

**继承 `React.component`** —— 即 class 组件写法。

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
class TodoList extends React.Component {
  render() {
    return <div>TodoList</div>;
  }
}
```

> [!warning] 原文笔误标注
> 原文写的是 **`React.component`**（首字母小写 c）。正确的 API 是 **`React.Component`**（大写 C）。
> 这是文档笔误 —— 实际代码里必须写 `React.Component`，否则报错。

### 3.2 引入组件（index.js）

在 `index.js` 中 `import` 组件后即可使用。

### 3.3 等价写法（解构引入）

使用解构写法，**就无需在继承时使用 `React.component`，而是直接使用 `Component`**：

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import React, { Component } from 'react';

class TodoList extends Component {   // 直接写 Component
  render() { return <div/>; }
}
```

### 3.4 挂载组件 —— ReactDom

> [!note] 定义
> **`ReactDom` 是将一个组件挂载到某个 html 元素下**，因此通过 **`import ReactDom from 'react-dom'`** 去引入它。

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import ReactDom from 'react-dom';
ReactDom.render(<App />, document.getElementById('root'));
```

### 3.5 不能删掉 `import React from 'react'`

> [!warning] 必考易错点
> **删除 `index.js` 中的 `import React from 'react'` 会导致失败**，因为**它用于编译 `<App/>` 这个 **JSX** 语法**。
> 即：哪怕你表面上没直接用到 `React` 这个变量，**只要文件里有 JSX，就必须引入 React** —— JSX 会被编译成 `React.createElement(...)`。

---

## 4 基础 JSX 语法

### 4.1 JSX 与普通 HTML 的区别

| 对比项 | 普通 HTML（写在 JS 里） | JSX |
|---|---|---|
| 引号 | **要使用单引号包含** | **不需要**（直接写标签） |

### 4.2 自定义标签与大小写约定

- JSX **不仅可以使用 html 的标签**（如 `div`），**也可使用自己定义的标签**（如 `<App/>`）。
- **自定义标签可以用于使用自定义的组件。**

> [!note] 大小写铁律（必背）
> **如果在 JSX 中使用自定义标签，那么组件的开头必须是大写，用于和 html 标签区分。**
> **大写字母开头的都是组件，小写字母开头的是元素。**

| 写法 | 被解释为 |
|---|---|
| `<App />` | **组件**（去作用域里找同名变量） |
| `<div />` | **HTML 元素**（字符串标签） |

> [!warning] 原文笔误标注
> 原文第 36 行写作「如果在 **JXS** 中使用自定义标签」—— 应为 **JSX**（拼写笔误）。

### 4.3 必须包裹到单一标签 + React 16 占位符

**这种写法会报错**：一次 `return` 两个并列标签。

> [!note] 规则
> **JSX 要求返回的 html 标签需要包裹到一个标签中。**

| 方案 | 做法 | 代价 |
|---|---|---|
| 方案 1 | 外层包一个 `<div>` | **多了一层无意义的 DOM 节点** |
| 方案 2（推荐） | 使用 **React 16 中的一个占位符标签** —— `<Fragment>` / 短语法 `<>` | **不产生额外 DOM** |

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import React, { Fragment } from 'react';
render() {
  return (
    <Fragment>
      <div />
      <div />
    </Fragment>
  );
}
// 或短语法：<> ... </>
```

### 4.4 如何在 JSX 中写注释

JSX 中的注释**不能用 HTML 的 `<!-- -->`**，要用 JS 注释并用 `{}` 包裹。

```jsx
{/* 这是 JSX 中的单行注释 */}
{
  // 也可以用单行 // 注释（注意 } 要另起一行）
}
```

### 4.5 给 input 框增加红色边框（className 的由来）

```css
/* 源文件代码块未抽取，按原文描述还原的标准写法 */
.input { border: 1px solid red; }
```

```jsx
import './index.css';          // 导入 css
<input className="input" />    // 使用
```

> [!warning] 核心考点：为什么是 `className` 而不是 `class`
> 现象：**可以显示，但是控制台报错**。
> 原因：**因为 React 认为 `class` 是一个 js 的类**，因此**使用 `className` 代替 `class`**。
> （同理，6.2 里的 `<label for>` 要写成 `htmlFor`，见第 6 章。）

| HTML | JSX |
|---|---|
| `class="..."` | `className="..."` |
| `for="..."` | `htmlFor="..."` |

---

## 5 React 中响应式设计思想和事件绑定

### 5.1 场景与数据建模

**场景**：点击提交，input 里的内容自动加入到下面的 `ul`。

> [!abstract] React 的核心思想（必背）
> **React 强调不要直接操作 dom，而是操作数据；react 自动感知数据变化并自动生成 dom。**

- 上述 UI **只要两组数据**：一组存储 input value，另一组存储列表中的项 → **定义两个数据项**。

### 5.2 构造函数与固定写法

| 要点 | 说明 |
|---|---|
| 类组件 | 由于 TodoList 是一个类，因此**需要写构造函数** |
| 固定写法 | **`constructor(props)` 是固定写法** |
| 调父类 | 构造函数里必须 `super(props)` |

### 5.3 `this.state` 定义数据

**`this.state` 是组件状态，用于定义数据**。下面定义了两组数据：`inputValue` 和列表中的项（`list`）。

### 5.4 UI 与 state 绑定

**需要将 UI 的输入和 `this.state` 中数据绑定**，使用 **`{this.state.inputValue}`**。
**加 `{}` 是因为在 JSX 中使用 JS 必须用 `{}` 包裹。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
class TodoList extends Component {
  constructor(props) {
    super(props);
    this.state = {
      inputValue: '',
      list: []
    };
  }
  render() {
    return (
      <div>
        <input value={this.state.inputValue} />
        <ul>{ /* list 渲染 */ }</ul>
      </div>
    );
  }
}
```

### 5.5 现象：无法输入内容

> [!warning] 反直觉现象（必考）
> **此时发现无法输入内容，即使输入 text 也不会变化。**
> 原因：**因为上述代码只给 `inputValue: ''` 赋值为 `''`，因此无论怎么输入都不会改变。**
> 即：`<input value={...}>` 是**受控组件**——显示什么完全由 `state` 决定，`state` 不变则界面不变。

### 5.6 修改方法：onChange + setState（三步踩坑）

**踩坑链条（必背，三步各对应一个知识点）**：

| 步骤 | 做法 | 结果 / 报错 |
|---|---|---|
| ① | 在 html 中加入 `onchange` 事件；**在 JSX 中事件的函数需要用驼峰命名 `onChange`** | 输入时 log 会打印输入的值，**但 input 仍然不显示输入的值，因为状态中数据没有变化** |
| ② | 试着将 `handleInputChange` 改为去修改 state 中数据 | **报错** —— **`this` 在该方法中是 undefined** |
| ③ | 使用 **ES6 中的 bind 函数**在调用处将其绑定 this | 再次输入 —— **input text 仍然没有变化**，因为 **React 中改变 state 的值不能使用引用的方式，而是需要使用原生函数 `setState()`** |

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
<input
  value={this.state.inputValue}
  onChange={this.handleInputChange.bind(this)}   // ② 用 bind 修正 this
/>
```

```jsx
handleInputChange(e) {
  // this.setState({ inputValue: e.target.value });   // ③ 必须用 setState，不能直接 this.state.inputValue = ...
}
```

> [!note] 事件命名对照表
> | HTML | JSX |
> |---|---|
> | `onchange` | `onChange` |
> | `onclick` | `onClick` |
> | `onblur` | `onBlur` |
> **规律：JSX 里一律小驼峰。**

> [!warning] 三大易错点汇总
> 1. **忘了 `bind(this)` → `this` 是 `undefined`**（因为 ES6 class 的方法不会自动绑定 this）。
> 2. **直接改 `this.state.xxx = ...` → 界面不更新**（必须 `setState`）。
> 3. `setState` **不是立刻同步生效**（见第 14 章：它是异步的、可合并的）。

---

## 6 实现 TodoList 新增删除功能

### 6.1 新增

#### 6.1.1 在 button 处新增 js 函数用于添加 to-do 项

#### 6.1.2 将之前静态的 to-do 项改为通过 `state.list` 动态生成

#### 6.1.3 通过点击按钮新增项 —— 修改 handleBtnClick

> [!note] 展开运算符与清空输入
> 通过 **`setState` 去修改 state 中 list**；**`...this.state.list` 是 ES6 中展开运算符**，**将之前 list 的值放在这，然后拼接 `inputValue` 中的值**。
> **第二行是将 `inputValue` 中的值在输入完成后点击增加清空。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
handleBtnClick() {
  this.setState({
    list: [...this.state.list, this.state.inputValue],  // 展开旧 list + 新增项
    inputValue: ''                                       // 清空输入框
  });
}
```

#### 6.1.4 控制台 warning —— key 值

> [!warning] 必考 warning
> **因为 react 中当做循环渲染的时候需要给每项增加 `key` 值。**
> **可以临时使用 `index` 作为 key，实际编程不是好的 practice。**

```jsx
{this.state.list.map((item, index) => <li key={index}>{item}</li>)}
```

> [!info] 为什么 index 作 key 不好（第 14 章会展开）
> 见 **14.2 同层比对 + key**：删除首项后**所有后续项的 key 都会平移**，导致 diff 全部失配，性能下降且可能产生错误状态。**14.3 的重构方案是用 `item` 作为 key。**

### 6.2 删除

#### 6.2.1 绑定删除函数

**删除函数的第二个参数是点击的 to-do 项的索引**。

```jsx
{this.state.list.map((item, index) =>
  <li key={index} onClick={this.handleItemDelete.bind(this, index)}>{item}</li>
)}
```

#### 6.2.2 immutable：先拷贝再删除

> [!note] 做法
> **先拷贝之前的 list 作为副本，然后使用 `splice` 删除副本中固定索引的值，最后将 state 中 list 设置为临时变量的值。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
handleItemDelete(index) {
  const list = [...this.state.list];   // 1. 拷贝副本
  list.splice(index, 1);               // 2. 删除副本中该索引的值
  this.setState({ list: list });        // 3. 副本赋回
}
```

> [!warning] 核心考点：state 是 immutable 的
> 「直接改原数组再 setState」**也可以实现，但是 React 不推荐**。
> 原因：**因为 React 对 state 认为是 immutable 的**，**不能直接修改它，而是修改其副本再赋值给原来的**。
> 这条原则在 **Redux 的 reducer 里会再次出现（28 章）**，是贯穿全文的红线。

#### 6.2.3 将输入值中的 html 直接转义为 html 语法并添加到 to-do 项中

- **其中内层的 `{}` 表示 js 对象。**

```jsx
<li dangerouslySetInnerHTML={{ __html: item }}></li>
//                          ↑外层 {} = JSX 里的 JS 表达式
//                            ↑内层 {} = JS 对象字面量
```

> [!warning] 安全提醒
> `dangerouslySetInnerHTML` 会把字符串当 HTML 解析 —— **名字里的 "dangerously" 就是在警告 XSS 风险**。
> 除非内容完全可信，否则不要用；用户输入场景必须做转义。

#### 6.2.4 当点击 label 时光标聚焦到输入区域

**当点击「输入内容」这个 label 时，光标自动聚焦。上面这种方式是纯 html 的语法。**

```html
<label for="insertArea">输入内容</label>
<input id="insertArea" />
```

> [!warning] 报错与修法
> **发现控制台有错误。**
> **错误的原因是 `for` 关键词在 react 中表示循环，需要使用 `htmlFor` 代替 `for`。**

```jsx
<label htmlFor="insertArea">输入内容</label>
<input id="insertArea" className="input" />
```

### 6.3 源文件编号缺失说明

> [!warning] 原文编号笔误标注
> 原文「删除」小节下的条目编号依次为 **1、2、3、7** —— **缺失 4、5、6**。
> 抽取语料本身即如此，**未做填补**；本笔记按顺序重排为 6.2.1-6.2.4。

---

## 7 拆分组件和组件之间传值

> [!warning] 原文笔误标注
> 原文 H1 标题写作「**拆分组件和组件之前传值**」—— 应为「**组件之间传值**」（"之前" 系 "之间" 笔误）。本笔记标题已修正，此处显式标注。

### 7.1 将每个增加的条目变成一个单独的组件

#### 7.1.1 新增加一个 TodoItem 组件

#### 7.1.2 在 TodoList 组件中引入 TodoItem 组件

#### 7.1.3 将之前渲染 item 的逻辑替换为该组件

- **直接 return 该组件。**
- **每次点击添加都只会添加 item，即添加了一个 TodoItem 组件。**
- **由于 `'item'` 是 TodoItem 里 render 返回的 div 的内容，因此每次都会显示一个 item 在页面。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
// TodoItem.js
class TodoItem extends Component {
  render() { return <div>item</div>; }
}
// TodoList.js 中
{this.state.list.map((item, index) => <TodoItem />)}
```

> [!note] 现象解释
> 此时页面上每一项显示的都是**固定的字符串 `item`** —— 因为还没有传值。这正是 7.2 要解决的问题。

### 7.2 父组件传递值去子组件

#### 7.2.1 通过 `this.props` 传值

**如果希望 input 框输入点击增加后就显示什么，此时需要父组件向子组件传递要实现的数据，通过 `this.props` 将父组件的值传递给子组件的属性 `content`。**
**通过在组件标签上设置属性 `content`。**

```jsx
// 父组件 TodoList
<TodoItem content={item} />
// 子组件 TodoItem
render() { return <div>{this.props.content}</div>; }
```

#### 7.2.2 如何做到点击 to-do 项去删除

1. 首先需要在**子组件增加删除的绑定函数**。
2. 其次**由于 to-do 项实际上是作为 list 数据存储在父组件中并显示**。
3. 那么此时就**需要在子组件中改变父组件的内容**。

### 7.3 子组件中改变父组件的内容

#### 7.3.1 父组件中已经有用于删除 to-do 项的函数

**需要做的是在子组件中调用它即可**，此时**需要将 `index` 传入子组件**，**在父组件调用子组件时传入 `index`**。
**此时已经可以在子组件中获取 index。**

```jsx
<TodoItem
  content={item}
  index={index}
  deleteItem={this.handleItemDelete.bind(this)}
/>
```

#### 7.3.2 重构 `this.handleClick.bind(this)` —— 构造函数里一次绑定

> [!note] 性能优化动机
> **如果有多个函数需要调用，每次点击都 `bind(this)` 会导致性能损耗。**
> 所以如下重构，**在构造函数中一次绑定**。

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
constructor(props) {
  super(props);
  this.handleBtnClick = this.handleBtnClick.bind(this);
  this.handleItemDelete = this.handleItemDelete.bind(this);
  this.handleInputChange = this.handleInputChange.bind(this);
}
// 之后 JSX 里直接写 onChange={this.handleInputChange}
```

#### 7.3.3 将父组件删除 item 的方法传递给子组件

- **将父组件函数作为属性传递给子组件。**
- **子组件调用。**

```jsx
// 子组件 TodoItem
handleClick() { this.props.deleteItem(this.props.index); }
render() {
  return <div onClick={this.handleClick}>{this.props.content}</div>;
}
```

> [!warning] 必考报错与修法
> **但是点击 to-do 项做删除时会报错** —— **因为子组件调用 `this.props.deleteItem` 时相当于在调用 `this.handleItemDelete` 方法，但是子组件中没有该方法，因此报错。**
> 修法：**在传递时，将该方法的 `this` 绑定到父组件即可，调用时就会去找父组件下该方法。**

```jsx
deleteItem={this.handleItemDelete.bind(this)}   // ← 关键：bind(this) 里的 this 是父组件
```

> [!note] 记忆锚点
> **父组件传方法时一定要 `.bind(this)`**，否则方法内部的 `this` 指向子组件（undefined），`this.state.list` 取不到。

---

## 8 To-doList 代码优化

### 8.1 对 TodoItem.js 使用 ES6 解构赋值

**将 `this.props` 中内容赋值给一个临时 `const` 变量。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
render() {
  const { content } = this.props;      // 解构
  return <div onClick={this.handleClick}>{content}</div>;
}
```

### 8.2 对 TodoList.js 的代码抽出函数

**增加一个函数将其中内容包含，然后直接调用函数。**

```jsx
render() {
  return (
    <Fragment>
      <div>{this.getListArea()}</div>
    </Fragment>
  );
}
getListArea() { /* 原来 render 里的列表 JSX */ }
```

### 8.3 改写 setState 的调用方式为 ES6 函数形式

**改写为**（`setState` 传函数而非对象）。

> [!warning] 报错与修法（必考）
> **但是此时发现会报错。**
> **原因是使用函数时，应该将 `e.target.value` 放到外层。**

```jsx
// ❌ 错误：异步回调里 e 已失效
this.setState(() => ({ inputValue: e.target.value }));
// ✅ 正确：先把值取到外层
const value = e.target.value;
this.setState(() => ({ inputValue: value }));
```

**同样修改 `handleBtnClick`**。
**由于 `setState` 函数有一个参数 `preState` 表示 `this.state`，因此上述方法可改为**：

```jsx
this.setState((prevState) => ({
  list: [...prevState.list, prevState.inputValue],
  inputValue: ''
}));
```

**同样修改 `handleItemDelete`**。

> [!note] 为什么要改成函数形式
> 对象形式拿到的是**调用那一刻的 `this.state`**；函数形式的 `prevState` 是 **React 保证的最新 state**，连续多次 `setState` 不会互相覆盖（详见 14.2 的「setState 是异步的」）。

---

## 9 围绕 React 衍生出的思考

### 9.1 命令式编程 vs 声明式编程

> [!note] 结论
> **React 是声明式编程。**

| 范式 | 做法 | React 中的地位 |
|---|---|---|
| **命令式** | 一步步告诉电脑「怎么改 DOM」 | jQuery 式做法，React 不这么做 |
| **声明式** | 只描述「数据是什么样、UI 应该是什么样」，**React 自动感知数据变化并自动生成 DOM** | **React** |

### 9.2 可以与其他框架并存

> [!note] 机制
> **因为 React 只会渲染一个指定 dom，其他 dom 可以用 JQuery 渲染。**
> **在 `index.html` 中，`div=root` 的 div 被 React 渲染，那么其他 div 比如 `child1`，就可以用 JQuery 渲染，两者不冲突。**

```html
<div id="root"></div>     <!-- React 接管 -->
<div id="child1"></div>   <!-- jQuery 接管，互不干扰 -->
```

### 9.3 单向数据流

> [!note] 规则
> **父组件可以向子组件传递内容，子组件只能使用这个值，不能改变这个值，否则报错。**

> [!warning] 为什么要单向（必背理由）
> **单向数据流的原因是**：假设有多个子组件都需要使用父组件的某个内容，父组件都传递给他们，**一旦传递的内容中有 bug，就很难定位是哪个子组件导致的。**

| 方向 | 是否允许 |
|---|---|
| 父 → 子（props） | ✅ 允许 |
| 子 → 父（直接改 props） | ❌ 禁止，报错 |
| 子 → 父（**调用父组件传下来的方法**） | ✅ 允许（见 7.3） |

### 9.4 视图层框架

> [!abstract] 为什么 React 只说自己是个视图层框架
> **由于是单向数据流**，假设紫色组件要和右上方组件通信，**需要先将属性传递到树根，再传递到想通信的右上方组件**。
> 因此，**当出现这种复杂数据传递的时候，就需要配合一些数据层框架比如 **Flux**、**Redux** 等帮忙解决这种传值问题**。
> **所以，React 只把自己定义为视图层框架，并不是要解决任何问题。**

### 9.5 函数式编程

> [!note] 收益
> **更容易写出自动化测试。**
> （对应 28 章 reducer 必须是**纯函数**：固定输入 → 固定输出、无副作用，天然可测。）

---

## 10 PropTypes 与 DefaultProps

### 10.1 PropTypes

#### 10.1.1 不校验的后果

**对于之前子组件接受的传递内容，如果父组件给 `content` 不传递字符串而是传递函数也不会报错。**

#### 10.1.2 使用 PropTypes 做属性类型强校验

**如果想限制父组件传递的类型，则可以使用 PropTypes 做属性类型强校验。**

**通过 `import` 引入 PropTypes**，下面的对象设置中，**`PropTypes.string` 类型表示 `content` 为 string**。另外，**其中的 `PropTypes` 必须和 `import` 后的一致**。如果传递属性值的类型不一致，**会在控制台出现警告**。

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import PropTypes from 'prop-types';
TodoItem.propTypes = {
  content: PropTypes.string
};
```

> [!warning] 易错点
> 1. **「其中的 `PropTypes` 必须和 `import` 后的一致」** —— 若写成 `import PropTypes from 'prop-types'` 却用别的对象名去设 `propTypes`，会直接报错。
> 2. 校验失败**只是控制台警告（warning），不是错误**，不会中断渲染。

### 10.2 DefaultProps

#### 10.2.1 未传值的属性表现

**假设此时在子组件中新写一个属性，但是父组件没有给其传值。**

- **PropTypes 还可以使用「或者」的语法**（即 `PropTypes.oneOfType([...])`）。
- **此时页面添加 to-do 项后，不会报错但属性 `{test}` 是空。**

#### 10.2.2 修改 test 的 propTypes

#### 10.2.3 定义默认值

**如果父组件无法传递值给 `test` 属性，此时可以给 `test` 定义默认值。通过 `defaultProps`。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
TodoItem.propTypes = {
  test: PropTypes.string.isRequired          // 或者用 oneOfType
};
TodoItem.defaultProps = {
  test: 'hello world'
};
```

| API | 作用 | 失败后果 |
|---|---|---|
| `propTypes` | **类型强校验** | 控制台 **warning** |
| `propTypes.xxx.isRequired` | 必传校验 | 不传则 warning |
| `defaultProps` | **默认值** | 父组件没传时使用默认值 |

---

## 11 Props、State 与 render 函数

### 11.1 输入框自动显示的完整流程

> [!note] 执行流程（必背）
> 1. **`Value` 值和 `state.inputValue` 绑定**，因此 **`state.inputValue` 是什么它就显示什么**。
> 2. 另外，有一个 **`handleInputChange` 方法绑定了 `onChange` 事件**，一旦在 input 框输入内容时，`onChange` 的 `handleInputChange` 就会执行。
> 3. `handleInputChange` **将会更新 `state.inputValue` 的值**。
> 4. `state` 变 → `render` 重新执行 → 新的 value 渲染出来。

### 11.2 render 何时重新执行

> [!note] 触发条件（必考）
> **当组件的 `state` 或 `props` 发生改变的时候，`render` 函数就会重新执行。**
> **如果是 `props` 发生改变，那么子组件的 `render` 函数也会和父组件一样同时被重新执行。**

| 变化 | 谁重渲染 |
|---|---|
| 自身 `state` 变 | 自己 |
| 父组件 `render` 执行 | **子组件默认也跟着执行**（⇒ 性能问题，见 17.1 `shouldComponentUpdate`） |
| 父组件传的 `props` 变 | 子组件 |

---

## 12 什么是虚拟 DOM

### 12.1 自己实现自动渲染的三种方案演进

| 方案 | 做法 | 缺陷 |
|---|---|---|
| **方案 1**（第 1 步） | state 变 → 生成完整 DOM → **整体替换** | **完整替换 DOM 开销巨大** |
| **方案 2**（第 3 步） | state 变 → 生成新 DOM → **与新 DOM 比对找出差异** → 只替换差异部分 | **虽然在替换时不做完整 DOM 替换提升性能，但是在找出差异进行对比时会有性能损耗，性能提升并不明显** |
| **方案 3（React 采用）** | **虚拟 DOM** | — |

### 12.2 为什么虚拟 DOM 反而更快

> [!note] 核心论证（必背）
> **在第 4 步似乎生成一个虚拟 DOM 会导致性能损耗**，但**相比通过 JS 生成一个 DOM 对象和 JS 生成一个虚拟 DOM（JS 对象）而言，后者性能损耗小得多**，
> **因为 JS 生成 DOM 要调用 web application 级别 API，其性能消耗很大。**
> **第 6/7 步都是操作虚拟 DOM，性能极大提升。**

| 操作 | 成本 |
|---|---|
| JS 创建**真实 DOM** | **调用 Web Application 级 API，消耗很大** |
| JS 创建**虚拟 DOM（JS 对象）** | 只是 `new` 一个普通对象，**消耗极小** |
| 比对 | 在 JS 对象间做 diff，纯内存运算 |

---

## 13 深入了解虚拟 DOM

### 13.1 JSX → JS 对象 → 真实 DOM

> [!note] 渲染链路
> **根据之前的渲染过程，JSX 先转换为 JS 对象，JS 对象再转换为真实 DOM。**
> 因此，**JSX 上的一些 html 标签并不是真实的 DOM，它会先转换为 JS 对象。**

### 13.2 JSX 如何变为 JS 对象

**下面两种 `return` 方式一样。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
return <div>item</div>;
// 完全等价于
return React.createElement('div', {}, 'item');
```

> [!note] 结论
> **因此 JSX 上的 div 会通过 `React.createElement` 转换为虚拟 DOM（js）对象。**
> 这也解释了第 3 章的坑：**删掉 `import React` 会失败，因为 JSX 要靠 `React.createElement` 编译。**

### 13.3 虚拟 DOM 优点

| # | 优点 | 说明 |
|---|---|---|
| ① | **性能提升** | 比对发生在 JS 对象层，避免频繁调用 DOM API |
| ② | **它使得跨端应用得以实现。React Native** | 因为虚拟 DOM 只是 JS 对象，**可以被渲染成原生控件而非 HTML** |

---

## 14 虚拟 DOM 的 diff 算法

### 14.1 何时触发 diff

> [!note] 触发时机
> **当调用 `setState` 导致数据发生变化时，需要进行 DOM 的比对，此时会使用 diff 算法。**

### 14.2 setState 是异步的 + diff 三大策略

> [!warning] 必考
> **`setState` 是异步的**，假设**连续调用三次 `setState` 方法**，因为是异步的，**所以 React 可以把三次 `setState` 合并为一次，提高性能**。

#### 14.2.1 同层比对（tree diff）

> [!note] 策略
> **假设一致，比较第二层。假设不一致，会把需要更新的 dom 除第一层外全部替换到原始的 dom 的对应位置。**
> **这样的好处是 diff 算法简单，比对速度快。虽然可能造成 dom 重新渲染的浪费，但是它减少了算法上的性能消耗。**

| 层级比较结果 | 行为 |
|---|---|
| 一致 | 继续往下比第二层 |
| **不一致** | **除第一层外全部替换**，不再往下比 |

> [!warning] 设计权衡
> 同层比对**牺牲了「精确」换「速度」**：可能多做无用渲染，但算法复杂度从 $O(n^3)$ 降到近似 $O(n)$。

#### 14.2.2 key 值比对（component/element diff）

> [!note] 策略
> **DOM 树上的每个节点都有 `key` 值**，这样当进行比较时，**就会清楚 a-a 进行比较，而不是随意比较，效率会高**。

> [!warning] 这就表明了为什么之前说用 index 作为 key 会有性能问题（必考）
> 假设现在提交了如下 to-do item：
> **则 a 的 key 对应的是 index 值是 0，b 是 1，c 是 2，依次类推。此时删除 a，那么 b 的 key 变为 0，c 是 1。**

| 项 | 删除 a 前的 key | 删除 a 后的 key |
|---|---|---|
| a | 0 | ——（被删） |
| b | 1 | **0** |
| c | 2 | **1** |

⇒ **所有后续项的 key 都平移了**，diff 时会认为「每一项都变了」，**本来只需删 1 个节点，结果整段都要重比/重渲染**。

#### 14.2.3 重构方案：使用 item 作为 key

**重构后可使用 `item` 作为 key。**

```jsx
{this.state.list.map((item) => <TodoItem key={item} content={item} />)}
```

> [!warning] 仍有前提
> 用 `item` 作 key 的前提是**列表项本身不重复**。若列表可能重复，应使用**稳定唯一 id**。

---

## 15 React 中的 ref 的使用

### 15.1 通过 `e.target` 获取事件对应元素

**在 React 中可以使用 `e.target` 获取事件对应的元素。**
**当每次在 input 框中输入时，打印 `e.target`。看到它就是 input 元素。**

### 15.2 通过 ref 获取元素

**React 中，另一种获取事件对应元素的方式是 ref。**
**可使用 `this.input.value` 替换之前的 `e.target.value` 去获取输入的内容。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
<input ref={(input) => { this.input = input; }} />
// 之后：this.input.value
```

### 15.3 使用建议

> [!warning] 核心建议
> **一般尽量不要使用 ref 去操作 dom。**
> 理由与第 5 章一致：**React 强调不要直接操作 dom，而是操作数据。** ref 是与声明式范式相悖的「逃生舱」，只在**焦点控制、动画测量、集成第三方 DOM 库**等少数场景使用。

---

## 16 React 中生命周期函数

> [!note] 定义
> **生命周期函数指在某一时刻组件会自动执行的函数。**
> **比如 `render` 函数，在组件内容改变时会自动执行。**

### 16.1 Initialization

- **`constructor` 函数调用。**

| 阶段 | 函数 | 说明 |
|---|---|---|
| Initialization | `constructor` | 初始化 `state`、绑定方法 this（见 7.3.2） |

### 16.2 Mounting

- **有三个函数**（以 `TodoList.js` 为例）。
- **第一次进入页面时，可以看到执行顺序。**
- **当在 input 框输入内容时，只有 render 会被重新执行，这两个函数不会。**

| 顺序 | 函数 | 执行次数 |
|---|---|---|
| 1 | `componentWillMount` | **只在挂载时一次** |
| 2 | `render` | **每次数据变都执行** |
| 3 | `componentDidMount` | **只在挂载时一次** |

> [!warning] 易错点
> `componentWillMount` / `componentDidMount` **在整个生命周期里只执行一次**。
> 输入框输入 → 只触发 `render`，**不会**再次触发 Mounting 阶段的两个函数。

### 16.3 Updation

> [!note] 关键开关
> **`shouldComponentUpdate` 该函数如果返回 `false`，之后的函数包括 `render` 都不会执行。**

| 顺序 | 函数 | 触发条件 |
|---|---|---|
| 0 | `shouldComponentUpdate(nextProps, nextState)` | **返回 false 则后续全部不执行** |
| 1 | `componentWillUpdate` | — |
| 2 | `render` | — |
| 3 | `componentDidUpdate` | — |
| — | `componentWillReceiveProps` | **子组件接收 props 时**（原文以 `TodoItem.js` 标注） |

原文记录的观察顺序（**每次输入内容，都会有如下执行顺序**）：`shouldComponentUpdate` → `componentWillUpdate` → `render` → `componentDidUpdate`。

> [!warning] 反直觉观察（原文记录，必看）
> 关于 `componentWillReceiveProps`：
> - **当先输入 a，此时该函数不执行**（因为 props 没变）。
> - **点击添加，依然没执行。**
> - **再次输入 b，执行。**
>
> ⇒ 它**不是**「父组件 render 就执行」，而是**子组件接收到新的 props 时**才执行。
> **注意：首次挂载时 `componentWillReceiveProps` 也不会执行。**

### 16.4 Unmounting

- **把组件从页面上去除的过程。**

| 函数 | 时机 |
|---|---|
| `componentWillUnmount` | 组件被移除前，常用于**清除定时器、解绑事件、取消未完成的请求** |

---

## 17 生命周期函数的使用场景

### 17.1 shouldComponentUpdate

#### 17.1.1 性能问题的来源

> [!warning] 问题
> **父组件的 render 函数执行，其子组件默认的 render 函数也会被执行**，`render` 函数渲染就会导致 **React 底层去生成新的虚拟 DOM 并进行比对**。
> **在某些场景下这样比较消耗性能。比如，下面每次输入都会导致子组件重新渲染。**

#### 17.1.2 优化做法

> [!note] 解法
> **可使用子组件中 `shouldComponentUpdate()` 去优化。**
> **当 `nextProps.content` 即将要更新的 content 和当前 content 中如果不一致才返回 true 进行重新渲染。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
shouldComponentUpdate(nextProps, nextState) {
  return nextProps.content !== this.props.content;
}
```

| 返回值 | 后果 |
|---|---|
| `true` | 继续 `componentWillUpdate` → `render` → `componentDidUpdate` |
| `false` | **之后的函数包括 render 都不会执行** |

### 17.2 React 中调用 Ajax

#### 17.2.1 不能放在 render 里

> [!warning] 反例（必考）
> **假设放到 `render()` 函数中如下，调用 ajax 获取数据并作为参数传递给子组件。**
> **但是这样会导致无限循环** —— **因为每次输入 input 内容 render 函数都会被渲染，ajax 会重新调用，但是其实只想在 ajax 第一次调用的时候加载数据。**

#### 17.2.2 应该放在 componentDidMount

> [!note] 结论
> **因此需要找到一个只会被执行一次的生命周期函数 `componentDidMount`。**

| 候选 | 是否可行 | 评价 |
|---|---|---|
| `render` | ❌ | **无限循环** |
| **`componentDidMount`** | ✅ | **规范推荐** |
| `componentWillMount` | 浏览器端可行 | **对 React Native 等就不可行** |
| `constructor` | 也可行（只执行一次） | **规范建议放到 `componentDidMount`** |

> [!warning] 必考简答
> 为什么不用 `componentWillMount`？—— **它在 React Native / SSR 等环境下行为不一致**，且 React 16.3+ 已标记为不安全的遗留 API。
> 为什么不用 `constructor`？—— 能做，但**不符合规范**。

#### 17.2.3 使用第三方插件 axios

**① 安装**：

```bash
npm install axios
```

**② 引入并在 `componentDidMount` 中调用**：

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import axios from 'axios';
componentDidMount() {
  axios.get('/api/todolist')
    .then((res) => { /* 成功：setState 或 dispatch */ })
    .catch(() => { /* 失败 */ });
}
```

> [!note] 原文观察
> **当载入页面时，会调用到 `catch` 的代码块，但也会有一个 ajax 调用。**
> （原因：接口 `/api/todolist` 尚不存在 → 请求失败进 `catch`。这正是下一章要用 **Charles** mock 数据的动机。）

---

## 18 使用 Charles 进行接口数据模型

### 18.1 步骤

| 步骤 | 操作 |
|---|---|
| 1 | **下载 Charles 并安装** |
| 2 | **在本地创建一个 `todolist.json` 并加入如下内容** |
| 3 | **希望在发送 `todolist` 这个 get 请求时可以把上面创建的数据文件中内容返回，使用 Charles 创建 api 到本地文件的映射** |
| 4 | **之后访问我们的页面，则 api 会返回 mock 的数据** |

### 18.2 mock 数据内容

```json
["Dell", "Lee", "IMOOC"]
```

> [!note] Charles 的 Map Local 机制
> 抓包工具 Charles 的 **Map Local** 功能：**把线上 API 请求映射到本地文件**，前端无需后端即可联调。
> 这是本章与 17.2.3「走 catch」的直接衔接点。

---

## 19 React 的 CSS 过渡动画效果

### 19.1 步骤

| 步骤 | 操作 |
|---|---|
| 1 | **创建一个新的组件 `App.js`** —— **就是引入一个 `<div>` 和 `<button>`，每次点击 button 的时候 `<div>` 会在 `show` 和 `hide` 之前切换** |
| 2 | **在 `index.js` 中引入** |
| 3 | **通过点击，发现控制台的 element 里显示 div 的属性确实变化** |
| 4 | **定义 `hide` 和 `show` 这两个 css 并引入 App 组件中** |
| 5 | **修改 css 加入过渡动画效果（渐进）** —— **此时就可以工作** |

```css
/* 源文件代码块未抽取，按原文描述还原的标准写法 */
.show { opacity: 1; transition: all 1s ease-in; }
.hide { opacity: 0; transition: all 1s ease-in; }
```

> [!warning] 原文笔误标注
> 原文写「`<div>` 会在 show 和 hide **之前**切换」—— 应为「**之间**切换」（同第 7 章的"之前/之间"笔误）。

> [!note] 复习要点
> 这里用的是**纯 CSS class 切换 + `transition`**，**没有引入任何动画库**。
> React 只负责切换 `className`，动画交给 CSS —— 这是最简单也最常用的方案。

---

## 20 Redux 概述

> [!abstract] 为什么需要 Redux
> 1. **React 只是轻量级的视图框架，如果要写大型应用基本不可能，因为组件树间传值过于复杂。**
> 2. **需要配套一个数据层框架配合使用 —— Redux = Reducer + **Flux**（最原始的数据层框架）。**

| 概念 | 说明 |
|---|---|
| Redux | **Reducer + Flux** |
| Flux | **最原始的数据层框架** |
| 定位 | 数据层框架，**与 React 的「视图层」互补**（呼应 9.4） |

> [!note] 词源记忆
> **Redux = Reduc-er + Fl-ux**（拆词记忆法）。

---

## 21 Redux 的工作流程

> [!info] 建议复习原书图表：Redux 工作流程图（借书模型）
> 一句话概括：**用户 → ActionCreators → Store → Reducers → Store → 用户**，构成**单向闭环**；
> 核心结论是**组件不直接改数据，只能 dispatch action，由 reducer 算出新 state 交回 store**。

**借书类比（原文，务必记住这张表）**：

| Redux 角色 | 借书类比 | 实际含义 |
|---|---|---|
| **React Component** | **借书的用户** | 发起需求的一方 |
| **Action Creators** | **要借什么书的这句话** | 描述"要做什么" |
| **Store** | **图书馆管理员** | **存储数据的公共区域**，接收需求、派发、返回结果 |
| **Reducers** | **图书记录本** | 根据记录本算出新的库存 |
| — | **从借书到得到书中间这个流程就是 Redux 的流程** | — |

```mermaid
flowchart LR
    C["React Component<br/>（借书人）"] -->|"dispatch(action)"| S["Store<br/>（管理员）"]
    S --> R["Reducers<br/>（记录本）"]
    R -->|"newState"| S
    S -->|"subscribe 通知"| C
```

---

## 22 使用 antd 编写 TodoList 页面布局

> [!warning] 原文仅有标题，无正文
> 源文件在此标题下**没有任何讲解文字**（抽取语料为空）。
> 本笔记**不做任何补充或臆测**，如实标注为「**源文档此处无正文**」。

- 已知信息只有：本章使用 **antd**（Ant Design，阿里出品的 React UI 组件库）改写 TodoList 的页面布局。
- 涉及能力可参照：`Input`、`Button`、`List` 等 antd 组件替换原生标签。

---

## 23 创建 Redux 中的 Store

### 23.1 安装 redux

```bash
npm install redux
```

### 23.2 在 src 下创建文件夹存放 store 代码

### 23.3 store 下的 index.js —— 创建一个最简单的 store

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import { createStore } from 'redux';
const store = createStore(reducer);
export default store;
```

### 23.4 store 下创建 reducer.js

- **Reducer 只需要 `export` 返回一个函数即可。**
- **在 store 中引入 reducer，并将其作为参数传递给创建 store。**
- **此时图中的右半部分的关系已经建立**（即 Store ↔ Reducers 打通）。

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
const defaultState = { inputValue: '', list: [] };
export default (state = defaultState, action) => {
  return state;
};
```

### 23.5 在 reducer 的 defaultState 中定义两个数据

| 数据 | 初值 |
|---|---|
| `inputValue` | `''` |
| `list` | `[]` |

### 23.6 建立组件和 store 的关系

**修改 `TodoList.js`**：**引入 store，并且在组件构建时打印 store 中数据。**
**上述将 mock data 注释，在 List 中使用空数据。**
**重新加载页面，打印 store 中数据，`inputValue` 为空，`list` 是空数组。**

```jsx
import store from './store';
constructor(props) {
  super(props);
  console.log(store.getState());   // { inputValue: '', list: [] }
}
```

### 23.7 在 reducer 中加入数据并让组件读取

**在 todoList 组件中，将 store 赋给 state**，并且：
- **在 Input 输入框中引入 `this.state.value` 作为默认输入值**
- **在 List 中引入 `this.state.list` 作为列表值**

**刷新页面。**

```jsx
this.state = store.getState();
```

> [!warning] 注意这里的命名不一致
> 23.5 里 reducer 的字段叫 **`inputValue`**，而 23.7 原文写的是组件里用 **`this.state.value`**。
> 二者不一致（要么 reducer 字段叫 `value`，要么组件写 `inputValue`）。**此处按原文笔误/不一致标注，不做统一修改。**

---

## 24 Action 和 Reducer 的编写

### 24.1 需求与监听

**需要在 input 输入内容时 store 一起变化。**
**首先创建 `onChange` 事件监听输入变化。**

### 24.2 创建 action

**在 `handleInputChange` 中创建一个 action，用于描述 input 框需要做的变化以及变化的值。**

```jsx
const action = {
  type: 'change_input_value',
  value: e.target.value
};
```

### 24.3 dispatch 给 store

**之后使用 `store.dispatch` 将 action 传递给 store，如图左半部分。**

```jsx
store.dispatch(action);
```

### 24.4 store 自动转发给 reducer

**`store` 会自动将 action 以及当前该组件的值传递给 reducer，让 reducer 去计算需要改变成的 state 的值。**

| reducer 参数 | 含义 |
|---|---|
| **`state`** | **指 store 里上一次存储的数据** |
| **`action`** | **指当前用户想要做的操作**（即 `handleInputChange` 中 action） |

### 24.5 reducer 计算（immutable）

> [!note] 铁律
> **reducer 可以接受 state 但是绝不能修改 state，因此需要拷贝。**
> 通过**使用 action 中的 value 改变拷贝的 state 的 `inputValue`**，然后**返回这个 state**，**这个 state 就会返回给 store**。
> 然后 **store 会用返回 state 中的新的数据替换掉老的数据**。

```jsx
export default (state = defaultState, action) => {
  if (action.type === 'change_input_value') {
    const newState = JSON.parse(JSON.stringify(state));  // 深拷贝
    newState.inputValue = action.value;
    return newState;
  }
  return state;
};
```

### 24.6 组件订阅 store 变化

> [!warning] 关键一步（容易漏）
> **上述过程后，但组件中的值并没有随着 store 变化。组件需要做如下改变。**
> **需要订阅 store 的变化，并且调用回调 `handleStoreChange`。**
> **回调：使用原生函数 `setState` 去改变组件的状态，状态值来自 store。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
constructor(props) {
  super(props);
  this.state = store.getState();
  this.handleStoreChange = this.handleStoreChange.bind(this);
  store.subscribe(this.handleStoreChange);   // 订阅
}
handleStoreChange() {
  this.setState(store.getState());           // 用 store 的最新数据 setState
}
```

> [!note] 为什么必须 subscribe
> `store.dispatch` 只改 store 里的 state，**不会自动触发 React 组件的 setState**。
> 必须 `store.subscribe(...)` 建立「store 变 → 组件 setState → render」这条链。
> （后续第 35 章的 **react-redux `connect`** 就是把这段样板代码封装掉了。）

### 24.7 添加 to-do item 项

**① 绑定 `onClick` 事件，将 action 分发。**

```jsx
const action = { type: 'add_todo_item' };
store.dispatch(action);
```

**② reducer 处理从 store 传递过来的 action。**

> [!note] 逻辑
> **`newState.list.push` 是将 store 里的 `inputValue` 放入到 `newState` 的 `list` 中**，**增加完毕后，就将 `inputValue` 清空。**

```jsx
if (action.type === 'add_todo_item') {
  const newState = JSON.parse(JSON.stringify(state));
  newState.list.push(newState.inputValue);   // push 的是 store 里的 inputValue
  newState.inputValue = '';                  // 增加完毕后清空
  return newState;
}
```

---

## 25 使用 Redux 完成 TodoList 的删除功能

> [!note] 做法
> **在 item 项上增加 `onClick` 用于处理点击删除**，`renderItem` 时**增加传入的参数 `index`**，然后**将 `index` 作为 action 的值，通过 store 分发出去**。
> **2、在 reducer 中通过 index 删除 list 中数据。**

```jsx
// 组件
const action = { type: 'delete_todo_item', index: index };
store.dispatch(action);
```

```jsx
// reducer
if (action.type === 'delete_todo_item') {
  const newState = JSON.parse(JSON.stringify(state));
  newState.list.splice(action.index, 1);
  return newState;
}
```

> [!warning] 原文编号笔误标注
> 本章正文编号从 **「1、在 item 项上…」直接跳到「2、在 reducer 中…」**，但第一条前面**没有写「1、」**。抽取语料即如此，如实标注。

---

## 26 ActionTypes 的拆分

### 26.1 为什么要拆

> [!warning] 动机（必考）
> **有时候发现在 `TodoList.js` 中 action 里的 `type` 和 reducer 中的不一样，这样不会报错但是功能却无法正常工作**，此时**需要对 actionType 拆分**。

| 现象 | 后果 |
|---|---|
| `type` 字符串写错 | **不报错，但功能失效** —— 静默失败，最难排查 |

### 26.2 创建 actionTypes.js

```jsx
export const CHANGE_INPUT_VALUE = 'change_input_value';
export const ADD_TODO_ITEM = 'add_todo_item';
export const DELETE_TODO_ITEM = 'delete_todo_item';
```

### 26.3 在 todoList.js 中使用常量代替 hardcode

- **引入**
- **替换**

```jsx
import { CHANGE_INPUT_VALUE, ADD_TODO_ITEM, DELETE_TODO_ITEM } from './store/actionTypes';
const action = { type: CHANGE_INPUT_VALUE, value: e.target.value };
```

### 26.4 收益

> [!note] 核心价值
> **如果此时在 action 中把常量写错，那么就会编译错误了。**
> ⇒ 把**运行时静默失败**提前变成**编译期/导入期报错**，这就是拆 `actionTypes` 的全部意义。

---

## 27 使用 ActionCreator 统一创建 Action

### 27.1 为什么

> [!note] 动机
> **由于上述 action 散乱在不同的方法中**，因此需要**使用 ActionCreator 去统一管理**。

### 27.2 创建 actionCreator.js

```jsx
import { CHANGE_INPUT_VALUE, ADD_TODO_ITEM, DELETE_TODO_ITEM } from './actionTypes';
export const getInputChangeAction = (value) => ({ type: CHANGE_INPUT_VALUE, value });
export const getAddItemAction = () => ({ type: ADD_TODO_ITEM });
export const getDeleteItemAction = (index) => ({ type: DELETE_TODO_ITEM, index });
```

### 27.3 在 todoList.js 组件中使用该 actionCreator

```jsx
import { getInputChangeAction } from './store/actionCreator';
handleInputChange(e) {
  store.dispatch(getInputChangeAction(e.target.value));
}
```

### 27.4 为其他的 action 在 ActionCreator 中创建它们

| action | creator |
|---|---|
| 输入变化 | `getInputChangeAction(value)` |
| 新增项 | `getAddItemAction()` |
| 删除项 | `getDeleteItemAction(index)` |

---

## 28 Redux 知识总结

> [!abstract] 三条铁律（必背）
> 1. **`store` 是唯一的。**
> 2. **只有 `store` 才能改变自己的数据** —— 虽然 reducer 会做数据处理，但是**数据返回给 store 后仍然是 store 做自己的更新**。另外，**reducer 在处理数据时，不能直接改变 store 的值，需要复制 store 做改变**。
> 3. **`reducer` 必须是纯函数**（**给固定的输入一定会有固定的输出，而且不会有任何副作用**）。

**不纯函数举例（必考）**：

| 例子 | 为什么不纯 |
|---|---|
| **`new Date()`** | **会随着时间变换而不同** —— 同样输入不同输出 |
| **有 ajax 请求** | **也不会是纯函数**（依赖外部状态、有副作用） |

> [!warning] 实践推论
> **因此 reducer 中不应该有 ajax 请求或者日期相关操作。**
> 异步逻辑必须外移到**组件**（第 31 章）或**中间件**（第 32、34 章）。

| Redux 角色 | 唯一性 / 约束 |
|---|---|
| `store` | **唯一** |
| 改数据 | **只有 store 自己能改**（通过 reducer 返回新 state） |
| `reducer` | **纯函数 + immutable** |

---

## 29 UI 组件和容器组件的拆分

### 29.1 步骤

| 步骤 | 操作 |
|---|---|
| 1 | **创建一个新的 UI 组件文件** |
| 2 | **将之前 TodoList 中 UI 渲染的部分全部放到新组件的 render** |
| 3 | **修改之前 TodoList 组件的 render** |
| 4 | **将新的 TodoListUI 组件的多个错误解决** |

### 29.2 数据与方法的传递规则

> [!note] 铁律
> **新 UI 组件中 `this.state` 中的值都要从父组件传递过去，UI 组件通过 `props` 接受。**
> **方法也是一样。**

```jsx
// 父组件（容器组件 TodoList）
<TodoListUI
  inputValue={this.state.inputValue}
  list={this.state.list}
  handleInputChange={this.handleInputChange}
  handleBtnClick={this.handleBtnClick}
  handleItemDelete={this.handleItemDelete}
/>
// UI 组件
<div>{this.props.inputValue}</div>
```

| 组件类型 | 职责 |
|---|---|
| **容器组件**（TodoList） | 管**逻辑**：state、action、dispatch、ajax |
| **UI 组件**（TodoListUI） | 只管**渲染**：接收 `props`，不持有业务 state |

---

## 30 无状态组件

### 30.1 定义

> [!note] 定义
> **无状态组件就是一个函数。**

### 30.2 改造

**将之前 render 函数中 JSX 内容放到里面，并修改 props 指向（去掉 `this`）。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
const TodoListUI = (props) => {
  return <div>{props.inputValue}</div>;   // 注意：props 而非 this.props
};
```

### 30.3 何时用 / 为什么用

> [!note] 条件与收益
> **当一个函数只有 render 函数时，可以使用无状态组件替换掉它。**
> **为什么使用无状态组件？因为它的性能比较高，就只是简单函数。**
> 而 **`component` 是一个类，它还要执行生命周期函数**。

| 对比 | 无状态组件（function） | class 组件 |
|---|---|---|
| 形态 | **函数** | **类** |
| `props` | `props.xxx`（**无 this**） | `this.props.xxx` |
| 生命周期 | **无** | 有完整 **组件生命周期** |
| 性能 | **较高** | 较低（要跑生命周期） |

---

## 31 Redux 中发送异步请求获取数据

### 31.1 使用 axios，修改 TodoList 组件

### 31.2 获取数据修改 store，以及定义新的 action，最后修改 reducer

**定义新的 action，`initListAction`。该 action 就是返回传递给它的 data。并且在 `actionTypes` 定义 `INIT_LIST_ACTION` 常量。**

```jsx
export const initListAction = (data) => ({ type: INIT_LIST_ACTION, data });
```

**修改 reducer**：

```jsx
if (action.type === INIT_LIST_ACTION) {
  const newState = JSON.parse(JSON.stringify(state));
  newState.list = action.data;
  return newState;
}
```

```jsx
// 组件里
axios.get('/api/todolist').then((res) => {
  store.dispatch(initListAction(res.data));
});
```

> [!warning] 局限（引出下一章）
> 把 ajax 写在组件里，**异步逻辑和 UI 逻辑混在一起** → 组件臃肿 → 这正是 32 章引入 **redux-thunk** 的动机。

---

## 32 使用 Redux-thunk 中间件进行 ajax 请求发送

### 32.1 动机

> [!note] 为什么需要 thunk
> **当异步请求逻辑非常复杂，并且都放入到组件中时，组件会显得比较复杂和臃肿。因此可以将这些逻辑移动到其他地方管理，比如 redux-thunk。**

### 32.2 安装

```bash
npm install redux-thunk
```

### 32.3 使用（六步）

**① 在 store 的 `index.js` 中引入 `applyMiddleware`**，**它可以让 store 可以使用中间件**。
**② 再引入 redux-thunk 这个模块。**
**③ 创建 store 时引入该中间件。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import reducer from './reducer';
const store = createStore(reducer, applyMiddleware(thunk));
```

**④ 将异步操作的代码从 TodoList 组件中移除，移除到 action 中。**
**首先注释掉之前 TodoList 代码；在 `actionCreator` 中加入一个 action，定义如下代码返回一个函数。**

```jsx
export const getTodoList = () => {
  return (dispatch) => {
    axios.get('/api/todolist').then((res) => {
      dispatch(initListAction(res.data));
    });
  };
};
```

**⑤ 在之前 TodoList 移除代码的地方加入如下代码，将 action 分发（action 可以是函数，分发的时候被执行）。**

```jsx
store.dispatch(getTodoList());
```

**⑥ 修改之前新定义的 action，然后把 `store.dispatch` 改为 `dispatch`，因为并没有 store 在 action 中。并在函数的参数中加入 `dispatch`。**

> [!note] 关键差异
> | 场景 | 写法 |
> |---|---|
> | 组件里 | `store.dispatch(action)` |
> | actionCreator 里（thunk 返回的函数内） | **`dispatch(action)`** —— 由 thunk 注入，没有 `store` |

---

## 33 什么是 Redux 中间件

> [!abstract] 定义（必背）
> **redux 中间件指的是 action 和 store 之间。**
> **没使用中间件前，action 只能是对象；但是使用了中间件后，action 可以是函数。**
> **Action 是通过 `dispatch` 方法传递给 store，中间件其实就是对 `dispatch` 方法的一个封装**，
> **因此当传递一个函数给 `dispatch` 后，它会让函数先执行，得到的结果再传递给 `dispatch`。**

| 有无中间件 | `dispatch` 能接收 | 行为 |
|---|---|---|
| **无** | **只能是对象** | 直接把 action 交给 reducer |
| **有（thunk）** | **可以是函数** | **先执行这个函数（函数内可再 dispatch 对象）** |

```mermaid
flowchart LR
    A["action（对象 或 函数）"] --> MW["中间件<br/>（dispatch 的封装）"]
    MW -->|"若是函数：先执行它"| MW
    MW --> S["store → reducer"]
```

---

## 34 Redux-saga 中间件的使用

### 34.1 安装

```bash
npm install redux-saga
```

### 34.2 在 index.js 引入 redux-saga

**第二行是创建一个 saga middleware。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import createSagaMiddleware from 'redux-saga';
const sagaMiddleware = createSagaMiddleware();          // 第二行：创建 saga middleware
const store = createStore(reducer, applyMiddleware(sagaMiddleware));
```

### 34.3 创建 sagas.js

**saga 会把异步处理的代码放到单独文件中。**

### 34.4 在 index 下引入 sagas.js 并运行

**使用之前创建的 saga 中间件去运行 saga。**

```jsx
import todoSagas from './sagas';
sagaMiddleware.run(todoSagas);
```

### 34.5 saga 内容必须是 generator 函数

**在 `sagas.js` 中加入如下内容，saga 中间件规定 saga 的内容必须是一个 ES6 的 generator 函数。**

```jsx
function* mySaga() { }
export default mySaga;
```

### 34.6 修改 actionCreator，新增一个 action

### 34.7 在 TodoList 组件中使用

> [!note] 关键机制
> **此时 `dispatch` 不仅 reducer 可以接收到 action，而且 saga 中也可以接收到**（**因为有 saga 中间件对 dispatch 的封装，该中间件也让 saga 同时接受 action**）。

### 34.8 修改 saga，让其处理接收到的 action

> [!note] takeEvery
> **Generator 函数 `mySaga` 每次接收到 dispatch 的 `GET_INIT_LIST` 这个 action 都去执行 `getInitList` 另一个 generator 函数**
> —— **`takeEvery` 表示每次执行 `mySaga` 函数**。

```jsx
import { takeEvery } from 'redux-saga/effects';
function* mySaga() {
  yield takeEvery(GET_INIT_LIST, getInitList);
}
```

### 34.9 增加 getInitList 函数的逻辑

**从 `redux-saga/effects` 中引入 `put`**，**`put` 表示将 action 再次发送给 store 并最终给 reducer 去处理。**

```jsx
import { takeEvery, put } from 'redux-saga/effects';
function* getInitList() {
  const res = yield axios.get('/api/todolist');
  yield put(initListAction(res.data));      // 等价于 dispatch
}
```

| saga API | 作用 |
|---|---|
| `takeEvery(type, fn)` | **每次**该 action 到来都执行 fn |
| `put(action)` | **把 action 再发给 store**（等价于 `dispatch`） |
| `call(fn, ...args)` | 调用函数（便于测试） |

### 34.10 redux-thunk vs redux-saga

| 维度 | redux-thunk | redux-saga |
|---|---|---|
| action 形态 | **可以是函数** | **仍是对象**（异步在 saga 里监听） |
| 写法 | 函数里写 promise | **generator + `yield`** |
| 异步代码位置 | `actionCreator.js` | **独立的 `sagas.js`** |
| 复杂流程控制 | 弱（手写 promise 链） | **强**（`takeEvery` / `takeLatest` / `race` 等） |
| 测试 | 一般 | **好**（effect 是纯对象，易断言） |

---

## 35 React-Redux 的使用

### 35.1 定位与安装

- **它是一个第三方模块，方便在 react 中使用 Redux。**

```bash
npm install react-redux
```

### 35.2 搭建步骤

| 步骤 | 操作 |
|---|---|
| 3 | **创建一个组件 TodoList** |
| 4 | **创建一个 store** |
| 5 | **在 store 目录下创建 reducer** |
| 6 | **store 中使用 reducer** |
| 7 | **在 TodoList 中使用创建的 store** |

> [!warning] 原文编号笔误标注
> 本章步骤编号**从 3 开始**，缺 1、2（1、2 实际被「安装 react-redux」占用）。抽取语料即如此，如实标注。

### 35.3 使用 react-redux 修改 index.js（Provider）

> [!note] Provider 的功能
> **引入 react-redux 中的一个组件 `Provider`**，**它的功能是连接 store，并将所有包含在内部的组件都有能力获取 store 的数据了。**

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import { Provider } from 'react-redux';
import store from './store';
ReactDom.render(
  <Provider store={store}>
    <TodoList />
  </Provider>,
  document.getElementById('root')
);
```

### 35.4 修改 TodoList 组件获取 store 的方法（connect）

**将如下部分删除**（即 `store.getState()` / `store.subscribe` 那段样板代码），**替换为 `connect`**。

> [!note] connect 的作用
> **`Connect` 是 react-redux 另一个组件**，**表示将 TodoList 组件和 store 连接**，**因为 TodoList 被定义在 Provider 组件下，因此有能力去连接 store**。

```jsx
// 源文件代码块未抽取，按原文描述还原的标准写法
import { connect } from 'react-redux';
const mapStateToProps = (state) => ({ inputValue: state.inputValue, list: state.list });
const mapDispatchToProps = (dispatch) => ({
  handleInputChange: (e) => dispatch(getInputChangeAction(e.target.value)),
  handleBtnClick: () => dispatch(getAddItemAction()),
  handleItemDelete: (index) => dispatch(getDeleteItemAction(index))
});
export default connect(mapStateToProps, mapDispatchToProps)(TodoList);
```

| API | 作用 |
|---|---|
| **`<Provider store>`** | 让**所有内部组件**都有能力拿到 store |
| **`connect(mapStateToProps, mapDispatchToProps)(组件)`** | 把 **store 数据 → props**、**dispatch → props 方法**，**消灭 24.6 的 subscribe 样板代码** |

> [!note] 与第 24 章的呼应
> 24.6 手动 `store.subscribe(this.handleStoreChange)` + `this.setState(store.getState())` ——
> 这一整套**被 react-redux 的 `connect` 封装掉了**。这就是 react-redux 存在的唯一理由。

---

## 复习检查清单

> [!question] 自测（合上文件能答出来才算过关）
> 1. `npm start` 实际执行的是 `package.json` 里 `scripts` 的哪一项？最终调用什么命令？
> 2. `public/` 下 `favicon.ico` 和 `Index.html` 分别管什么？`manifest.json` 里 `Short_name`、`icons` 管什么？
> 3. `registerServiceWorker` 的两个作用？
> 4. 为什么删掉 `import React from 'react'` 会失败？（答：JSX 要编译成 `React.createElement`）
> 5. JSX 自定义标签为什么必须大写开头？
> 6. React 16 用什么占位符避免多包一层 div？
> 7. 为什么用 `className` 而不是 `class`？为什么用 `htmlFor` 而不是 `for`？
> 8. JSX 事件名与 HTML 事件名的命名差异？（`onchange` → ?）
> 9. 输入框「输不进去」的三个坑分别是什么？各怎么修？
> 10. `setState` 为什么必须用，不能直接赋值？它是同步还是异步？
> 11. 为什么 React 认为 state 是 immutable 的？删除某项的正确三步是什么？
> 12. 循环渲染为什么要 `key`？**用 index 当 key 有什么问题？**（用 a/b/c 的例子说明）
> 13. 父组件向子组件传**方法**时，为什么必须 `.bind(this)`？不 bind 会报什么错？
> 14. `setState` 改成函数形式时，`e.target.value` 为什么要放到外层？
> 15. React 是命令式还是声明式？它为什么只把自己定义为**视图层框架**？
> 16. 单向数据流的**理由**是什么？（不是"是什么"，是"为什么"）
> 17. `propTypes` 校验失败是 error 还是 warning？`defaultProps` 解决什么问题？
> 18. 什么时候 `render` 会重新执行？父组件 render 时子组件默认会不会跟着 render？
> 19. 虚拟 DOM 为什么比直接操作 DOM 快？（答：JS 生成真实 DOM 要调 Web Application 级 API）
> 20. `React.createElement` 与 JSX 的关系？虚拟 DOM 的两个优点是什么？
> 21. diff 的**同层比对**策略是什么？不一致时怎么办？代价是什么？
> 22. `shouldComponentUpdate` 返回 false 会怎样？用它优化的正确写法？
> 23. Ajax 为什么**不能**放 `render`？为什么推荐放 `componentDidMount` 而不是 `componentWillMount` 或 `constructor`？
> 24. `componentWillReceiveProps` 什么时候执行？首次挂载执行吗？
> 25. Mounting 阶段有哪三个函数？输入内容时哪个会再执行？
> 26. Redux = ? + ?（拆词）用借书类比说出四个角色分别对应什么。
> 27. Redux 三分钟内说出三条铁律。
> 28. reducer 为什么必须是纯函数？`new Date()` 和 ajax 为什么不纯？
> 29. 为什么组件 dispatch 后界面不更新？必须补哪一步？（答：`store.subscribe`）
> 30. 为什么要拆 `actionTypes`？拆完的**核心价值**是什么？（答：把静默失败变成报错）
> 31. 为什么要用 `actionCreator`？
> 32. UI 组件和容器组件的职责怎么分？无状态组件为什么性能更高？
> 33. Redux 中间件指的是哪两者之间？**用了中间件后 action 可以是什么？**
> 34. redux-thunk 装完要在哪里接入？actionCreator 里为什么用 `dispatch` 而不是 `store.dispatch`？
> 35. redux-saga 的 `takeEvery` 和 `put` 分别做什么？saga 文件为什么必须是 generator？
> 36. react-redux 的 `Provider` 和 `connect` 各自解决什么？`connect` 消灭了哪段样板代码？

## 相关笔记

- [[React]]
- **JSX**
- **虚拟DOM**
- **Redux**
- **Flux**
- **react-redux**
- **redux-thunk**
- **redux-saga**
- **组件生命周期**
- [[JavaScript]]
- **React Native**
- **声明式编程**
- **函数式编程**
- **diff算法**
- **单向数据流**

## 未纳入源文件

- 本语料为该文档的**完整抽取**，覆盖全部 35 个一级标题与 2 个二级标题分组，**无章节遗漏**。
- **第 22 章「使用 antd 编写 TodoList 页面布局」源文件仅有标题、无正文**，本笔记已如实标注，未做任何补充。
- 已知的**原文笔误 / 不一致**（已在正文对应位置标注）：`React.component`（应为 `React.Component`）、`JXS`（应为 JSX）、`Short_name`（应为 `short_name`）、「组件**之前**传值」「show 和 hide **之前**切换」（均应为「之间」）、第 6 章条目编号缺 4/5/6、第 25 章缺「1、」、第 35 章步骤从 3 开始、以及 `this.state.value` 与 reducer 字段 `inputValue` 的命名不一致。
