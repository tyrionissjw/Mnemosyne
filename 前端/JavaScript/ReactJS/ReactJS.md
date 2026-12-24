---
title: "ReactJS（深入理解 React 与 Redux）"
source: "5423de163f32c810.txt; d2816ec1e7cddf1a.txt; bea6bd7930a0f870.txt; cb80fa86a7b80030.txt; deea1f3745b747f8.txt"
author: ""
tags:
  - 前端/JavaScript
  - 前端/React
  - 前端/Redux
  - 前端/组件设计
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 34201
---

# ReactJS（深入理解 React 与 Redux）

> [!abstract] 全书主线
> 一条从「**为什么是 React**」到「**怎么把 React 应用组织好**」的递进链：
> **第 1 章**确立 React 的**新思维方式**（函数式编程 + **虚拟DOM** + **JSX** 声明式 UI）；
> **第 2 章**聚焦**如何设计一个高质量的 React 组件**（props vs state、**组件生命周期**、**高阶组件**）；
> **第 3 章**从 **Flux** 走到 **Redux**，解决**组件树间状态共享**；
> **第 4 章**把一个应用**模块化**（代码组织、store 拆分、中间件）；
> **第 6 章**讲 **React 高级组件**（**高阶组件** HOC 与相关模式）。
> 贯穿全书的红线只有一句：**数据驱动视图，组件只负责描述"数据是什么样"。**

> [!tip] 复习建议
> 别按章节孤立记忆，按**同一条主线在不同章的深化**来记：
> `props/state`（第2章）→ `store`（第3章）→ `模块化 store`（第4章）→ `HOC 复用组件逻辑`（第6章）。

> [!warning] 关于语料形态
> 源文件为 **docx 抽取**，原文大量代码以图片形式存在，**抽取后主要保留标题与讲解文字**。
> 本笔记中**标有「（源文件代码块未抽取，按原文描述还原）」的代码**为依据原文点名的标识符/API 还原的标准写法，**不是原文逐字代码**；
> 原文的**命令、配置、文件名、API 名、报错信息、数值**一律**原样保留**。

---

## 目录概览

| 章 | 标题 | 状态 |
|---|---|---|
| 第 1 章 | React 新的前端思维方式 | ✅ 已纳入 |
| 第 2 章 | 设计高质量的 React 组件 | ✅ 已纳入 |
| 第 3 章 | 从 Flux 到 Redux | ✅ 已纳入 |
| 第 4 章 | 模块化 React 和 Redux 应用 | ✅ 已纳入 |
| 第 5 章 | — | ❌ **未纳入源文件**（见「未纳入源文件」一节） |
| 第 6 章 | React 高级组件 | ✅ 已纳入 |

## 第 1 章 React 新的前端思维方式

> [!abstract] 本章主线
> **初始化一个 React 项目 → 增加一个 React 组件 → 分解 React 应用 → React 的工作方式**。
> 核心论点：**React 用「函数式编程」思维解决 UI 渲染问题**：**UI = render(data)**，render 是**纯函数**；开发者只描述"要渲染成什么样"，**增量渲染交给 虚拟DOM**。

### 1.1 初始化一个 React 项目

#### 1.1.1 create-react-app 工具

| 序号 | 要点 |
|---|---|
| 1 | **React 的创建者 Facebook 提供了一个快速开发 React 应用的工具，名叫 `create-react-app`** |
| 2 | **这个工具的目的是将开发人员从配置工作中解脱出来，无需过早关注这些技术栈细节** —— 原文点名的技术栈：**转译 JavaScript 代码需要使用 Babel，模块打包工具又要使用 Webpack，定制 build 过程需要 grunt 或者 gulp** |
| 3 | 做法：**通过创建一个已经完成基本配置的应用，让开发者快速开始 React 应用的开发** |
| 4 | **`create-react-app` 是一个通过 npm 发布的安装包** |
| 5 | **安装过程结束之后，你的电脑中就会有 `create-react-app` 这样一个可以执行的命令**，**这个命令会在当前目录下创建指定参数名的应用目录** |

```bash
# 源文件代码块未抽取，按原文描述还原的标准命令
npm install --global create-react-app
create-react-app first_react_app
cd first_react_app
npm start
```

> [!note] 关键结论
> - **这个命令会在当前目录下创建一个名为 `firstreactapp` 的目录**（原文指定的应用名）。
> - **在这个目录中会自动添加一个应用的框架，随后我们只需要在这个框架的基础上修改文件就可以开发 React 应用，避免了大量的手工配置工作。**
> - **在 create-react-app 命令一大段文字输出之后，根据提示，输入下面的命令**（即 `npm start`）。
> - **该命令启动 localhost。**

| 命令 | 作用 |
|---|---|
| `create-react-app <name>` | 在当前目录创建 `<name>` 应用骨架 |
| `npm start` | **该命令启动 localhost**（开发服务器） |

### 1.2 增加一个新的 React 组件

> [!note] React 的首要思想
> **React 的首要思想是通过组件（Component）来开发应用。**
> **基于组件的应用开发是广泛使用的软件开发模式，用分而治之的方法，把一个大的应用分解成若干小的组件，每个组件只关注于某个小范围的特定功能**，**但是把组件组合起来，就能够构成一个功能庞大的应用**。
> **如果分解功能的过程足够巧妙，那么每个组件可以在不同场景下重用，那样不光可以构建庞大的应用，还可以构建出灵活的应用。**

#### 1.2.1 create-react-app 自动产生的代码

> [!note] 入口与渲染关系
> **`create-react-app` 所创建的应用的入口是 `src/index.js` 文件。**
> **这个应用所做的事情，只是渲染一个名叫 `App` 的组件**，**`App` 组件在同目录下的 `App.js` 文件中定义**，**渲染出来的效果就是界面**。

```jsx
// index.js（源文件代码块未抽取，按原文描述还原）
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
ReactDOM.render(<App />, document.getElementById('root'));
```

#### 1.2.2 新增 ClickCounter 组件

**我们要定义一个新的能够计算点击数的组件，名叫 `ClickCounter`**，**在 `src` 目录下增加一个新的代码文件 `ClickCounter.js`**。

| # | 代码 / 要点 | 说明 |
|---|---|---|
| ① | **`import ClickCounter from './ClickCounter';`** | **ES6 语法的 JavaScript 代码会被 webpack 和 babel 转译成所有浏览器都支持的 ES5 语法** |
| ② | **`import React, { Component } from 'react';`** | **从 react 库中引入了 React 和 Component** |
| ③ | **`class ClickCounter extends Component { ... }`** | **`Component` 作为所有组件的基类，提供了很多组件共有的功能**；**使用的是 ES6 语法来创建一个叫 ClickCounter 的组件类，ClickCounter 的父类就是 Component** |
| ④ | **虽然上面代码中没有直接使用 React，在使用 JSX 的范围内必须要有 React** | **因为 JSX 最终会被转译成依赖于 React 的表达式** |

```jsx
// ClickCounter.js（源文件代码块未抽取，按原文描述还原）
import React, { Component } from 'react';

class ClickCounter extends Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  render() {
    return (
      <div>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Click me
        </button>
        <span id="clickCount">点击计数：{this.state.count}</span>
      </div>
    );
  }
}
export default ClickCounter;
```

> [!warning] 历史 API（必考）
> **在 React 出现之初，使用的是 `React.createClass` 方式来创造组件类，这种方法已经被废弃了。**

| 创建组件类的方式 | 状态 |
|---|---|
| **`React.createClass`** | **已被废弃** |
| **`class Xxx extends Component`**（ES6） | **推荐** |

> [!warning] 原文笔误标注
> 原文第 22 行写作 **`import React,{Component} from 'react1;`** —— 末尾是 **`react1`**（数字 1），且**引号用了中文单引号 ’、且缺少右引号**。
> 正确写法应为 **`import React, { Component } from 'react';`**。此处按笔误显式标注。

#### 1.2.3 JSX

| 序号 | 要点 |
|---|---|
| 1 | **所谓 JSX，是 JavaScript 的语法扩展（extension）**，**让我们在 JavaScript 中可以编写像 HTML 一样的代码**。上面的 js 代码中都出现了 HTML，它们就是 JSX |
| 2 | **首先，在 JSX 中使用的"元素"不局限于 HTML 中的元素，可以是任何一个 React 组件** —— 在 `App.js` 中可以看到，**我们创建的 ClickCounter 组件被直接应用在 JSX 中，使用方法和其他元素一样** |
| 3 | **React 判断一个元素是 HTML 元素还是 React 组件的原则就是看第一个字母是否大写** —— **如果在 JSX 中我们不用 `ClickCounter` 而是用 `clickCounter`，那就得不到我们想要的结果** |
| 4 | **在 JSX 中可以通过 `onClick` 这样的方式给一个元素添加一个事件处理函数**。当然，**在 HTML 中也可以用 `onclick`（注意和 `onClick` 拼写有区别）** |

| JSX 写法 | 被解释为 |
|---|---|
| `<ClickCounter />`（**首字母大写**） | **React 组件** |
| `<clickCounter />`（首字母小写） | **HTML 元素** → **得不到想要的结果** |

#### 1.2.4 JSX 是进步还是倒退

> [!question] 本章的核心争论
> **既然长期以来一直不倡导在 HTML 中使用 `onclick`，为什么在 React 的 JSX 中我们却要使用 `onClick` 这样的方式来添加事件处理函数呢？**

**传统三语言分离的问题**：

> [!note] 作者的批判
> **以前用 HTML 来代表内容，用 CSS 代表样式，用 JavaScript 来定义交互行为** —— **这三种语言分在三种不同的文件里面，实际上是把不同技术分开管理了，而不是逻辑上的"分而治之"**。
> **根据做同一件事的代码应该有高耦合性的设计原则**，**既然我们要实现一个 ClickCounter，那为什么不把实现这个功能的所有代码集中在一个文件里呢？**

**HTML 中直接使用 `onclick` 的三大问题（必背）**：

| # | 问题 |
|---|---|
| ① | **`onclick` 添加的事件处理函数是在全局环境下执行的，这污染了全局环境，很容易产生意料不到的后果** |
| ② | **给很多 DOM 元素添加 `onclick` 事件，可能会影响网页的性能** —— **毕竟，网页需要的事件处理函数越多，性能就会越低** |
| ③ | **对于使用 `onclick` 的 DOM 元素，如果要动态地从 DOM 树中删掉的话，需要把对应的事件处理器注销，假如忘了注销，就可能造成内存泄露，这样的 bug 很难被发现** |

> [!warning] 原文笔误标注
> 原文第 41 行写「需要把对应的**时间处理器**注销」—— 应为「**事件**处理器」（"时间"系"事件"笔误）。

**JSX 中这三点都不存在的对应答案（必背对照表）**：

| HTML 的问题 | JSX 的解决 |
|---|---|
| ① 污染全局环境 | **首先，`onClick` 挂载的每个函数，都可以控制在组件范围内，不会污染全局空间** |
| ② 性能问题 | **我们在 JSX 中看到一个组件使用了 `onClick`，但并没有产生直接使用 `onclick`（注意是 `onclick` 不是 `onClick`）的 HTML，而是使用了事件委托（event delegation）的方式处理点击事件** —— **无论有多少个 `onClick` 出现，其实最后都只在 DOM 树上添加了一个事件处理函数，挂在最顶层的 DOM 节点上**。**所有的点击事件都被这个事件处理函数捕获，然后根据具体组件分配给特定函数** —— **使用事件委托的性能当然要比为每个 `onClick` 都挂载一个事件处理函数要高** |
| ③ 内存泄露 | **因为 React 控制了组件的生命周期，在 unmount 的时候自然能够清除相关的所有事件处理函数，内存泄露也不再是一个问题** |

> [!note] 事件委托机制（复习重点）
> **无论多少个 `onClick`，最终 DOM 树上**只有最顶层一个事件处理函数**；
> 事件被顶层捕获后，**根据具体组件分配给特定函数**。这是 React 事件系统与原生 `onclick` 最本质的区别。

**样式也可以进组件**：

> [!note] 结论
> **④ 除了在组件中定义交互行为，我们还可以在 React 组件中定义样式**，**我们可以修改 `ClickCounter.js` 中的 `render` 函数**。
> **⑤ React 的组件可以把 JavaScript、HTML 和 CSS 的功能在一个文件中，实现真正的组件封装。**

| 传统方式 | React 方式 |
|---|---|
| HTML / CSS / JS **分三个文件** —— **把不同技术分开管理，而非逻辑上分而治之** | **JS + HTML(JSX) + CSS 集中在同一个组件文件** —— **真正的组件封装** |

### 1.3 分解 React 应用

| 序号 | 要点 |
|---|---|
| 1 | **`package.json` 中对 start 脚本的定义** |
| 2 | **`start` 命令实际上是调用了 `react-scripts` 这个命令** —— **`react-scripts` 是 create-react-app 添加的一个 npm 包，所有的配置文件都藏在 `node_modules/react-scripts` 目录下** |
| 3 | **我们当然可以钻进这个目录去一探究竟，但是也可以使用 `eject` 方法来看清楚背后的原理** |
| 4 | **这个 `eject`（弹射）命令做的事情，就是把潜藏在 `react-scripts` 中的一系列技术栈配置都"弹射"到应用的顶层**，**然后我们就可以研究这些配置细节了，而且可以更灵活地定制应用的配置** |

**eject 之后的变化**：

| 变化 | 内容 |
|---|---|
| 新增目录 1 | **`scripts`** |
| 新增目录 2 | **`config`** |
| `package.json` | **文件中的 `scripts` 部分也发生了变化** —— **start 脚本将使用 `scripts` 目录下的 `start.js`，而不是 node_modules 目录下的 `react-scripts`** |

> [!warning] 不可逆操作（必考）
> **弹射成功，再也回不去了。**
> `npm run eject` 是**单向操作**，一旦执行就无法恢复到 `react-scripts` 托管模式。

```bash
npm run eject
```

| eject 前 | eject 后 |
|---|---|
| 配置藏在 `node_modules/react-scripts` | 配置"弹射"到顶层 `scripts/` + `config/` |
| `start` → `react-scripts start` | `start` → `node scripts/start.js` |
| 可回退 | **再也回不去了** |

> [!warning] 原文笔误标注
> 原文第 60 行写作「而不是 **nodemodules** 录下的 **react-scripts**」—— 应为「**node_modules 目录下**」（缺下划线、多"录"字）。此处按排版瑕疵标注。

### 1.4 React 的工作方式

#### 1.4.1 jQuery 思维 vs React 思维

> [!abstract] 核心对照（必背）
> **jQuery 是告诉它如何去做，React 则是告诉它要做成什么样。**
> **这种新的思维方式，对于一个简单的例子也要编写不少代码，感觉像是用高射炮打蚊子** ——
> **但是对于一个大型的项目，这种方式编写的代码会更容易管理**，**因为整个 React 应用要做的就是渲染，开发者关注的是渲染成什么样子，而不用关心如何实现增量渲染。**

| 范式 | 做法 | 适用规模 |
|---|---|---|
| **jQuery** | **告诉它如何去做**（命令式：一步步操作 DOM） | 简单例子省代码 |
| **React** | **告诉它要做成什么样**（声明式：描述目标 UI） | **大型项目更容易管理** |

#### 1.4.2 UI = render(data)，render 是纯函数

> [!note] 定义（必背）
> **用户看到的界面（UI），应该是一个函数（在这里叫 `render`）的执行结果，只接受数据（data）作为参数。**
> **这个函数是一个纯函数** —— **所谓纯函数，指的是没有任何副作用，输出完全依赖于输入的函数**，**两次函数调用如果输入相同，得到的结果也绝对相同**。
> **如此一来，最终的用户界面，在 render 函数确定的情况下完全取决于输入数据。**

$$\text{UI} = \text{render}(\text{data})$$

| 纯函数条件 | 说明 |
|---|---|
| **没有任何副作用** | 不修改外部状态、不发请求、不改 DOM |
| **输出完全依赖输入** | **相同输入 → 绝对相同输出** |

> [!warning] 原文编号缺失标注
> 1.4 节下的子标题在语料中**直接从 1.4 跳到 1.4.3 Virtual DOM**（缺 1.4.1、1.4.2）。
> 抽取语料即如此，**本笔记为对齐后续编号，将上面的两段内容补编为 1.4.1 / 1.4.2**，并在此显式标注「**原编号缺失**」。

#### 1.4.3 Virtual DOM

**Q：重复渲染会不会效率太低？**

> [!note] 疑虑
> **既然 React 应用就是通过重复渲染来实现用户交互，你可能会有一个疑虑：这样的重复渲染会不会效率太低了呢？**
> **毕竟，在 jQuery 的实现方式中，我们可以清楚地看到每次只有需要变化的那一个 DOM 元素被修改了**；
> **可是，在 React 的实现方式中，看起来每次 render 函数被调用，都要把整个组件重新绘制一次，这样看起来有点浪费。**

> [!answer] 答案
> **React 利用 Virtual DOM，让每次渲染都只重新渲染最少的 DOM 元素。**

**为什么必须减少 DOM 操作**：

> [!note] 性能优化原则
> **Web 前端开发关于性能优化有一个原则：尽量减少 DOM 操作。**
> **虽然 DOM 操作也只是一些简单的 JavaScript 语句，但是 DOM 操作会引起浏览器对网页进行重新布局，重新绘制** —— **这就是一个比 JavaScript 语句执行慢很多的过程。**

**JSX → Virtual DOM 的过程**：

> [!note] 关键机制
> **虽然 JSX 看起来很像是一个模板，但是最终会被 Babel 解析为一条条创建 React 组件或者 HTML 元素的语句。**
> **神奇之处在于，React 并不是通过这些语句直接构建 DOM 树，而是首先构建 Virtual DOM。**

| 概念 | 定义 |
|---|---|
| **DOM 树** | **是对 HTML 的抽象** |
| **Virtual DOM** | **就是对 DOM 树的抽象** |

> [!note] Virtual DOM 的三个性质
> 1. **Virtual DOM 不会触及浏览器的部分**，**只是存在于 JavaScript 空间的树形结构**。
> 2. **每次自上而下渲染 React 组件时，会对比这一次产生的 Virtual DOM 和上一次渲染的 Virtual DOM**。
> 3. **对比就会发现差别，然后修改真正的 DOM 树时就只需要触及差别中的部分就行。**

```mermaid
flowchart TD
    A["JSX"] -->|"Babel 解析"| B["创建 React 组件 / HTML 元素的语句"]
    B --> C["构建 Virtual DOM<br/>（JS 空间的树形结构，不触浏览器）"]
    C --> D["与上一次 Virtual DOM 对比"]
    D --> E["只对差异部分修改真实 DOM"]
```

**ClickCounter 实例（必看）**：

> [!note] 例子
> **以 ClickCounter 为例，一开始点击计数为 0，用户点击按钮让点击计数变成 1**，**这一次重新渲染，React 通过 Virtual DOM 的对比发现其实只是 id 为 `clickCount` 的 span 元素中内容从 0 变成了 1 而已**。
> **React 发现这次渲染要做的事情只是更换这个 span 元素的内容而已，其他 DOM 元素都不需要触及**，于是执行类似下面的语句，就完成了任务：

```javascript
// 源文件代码块未抽取，按原文描述还原
document.getElementById('clickCount').textContent = '1';
// 而不是重建整个 <div>
```

#### 1.4.4 React 工作方式的优点

> [!note] 对比
> 1. **当项目逐渐变得庞大时，用 jQuery 写出的代码往往互相纠缠。**
> 2. **使用 React 的方式，就可以避免构建这样复杂的程序结构** —— **无论何种事件，引发的都是 React 组件的重新渲染**，**至于如何只修改必要的 DOM 部分，则完全交给 React 去操作，开发者并不需要关心**。

> [!abstract] 本章总结（原文原话，必背）
> **React 利用函数式编程的思维来解决用户界面渲染的问题**，**最大的优势是开发者的效率会大大提高，开发出来的代码可维护性和可阅读性也大大增强**。
> **React 等于强制所有组件都按照这种由数据驱动渲染的模式来工作** —— **无论应用的规模多大，都能让程序处于可控范围内。**

| 收益 | 内容 |
|---|---|
| 效率 | **开发者的效率会大大提高** |
| 质量 | **代码可维护性和可阅读性大大增强** |
| 可控性 | **强制所有组件按数据驱动渲染模式工作** → **无论规模多大，程序都处于可控范围内** |

## 第 2 章 设计高质量的 React 组件

> [!abstract] 本章主线
> 一个组件要「高质量」，先要回答三个问题：**数据从哪来（prop）** → **数据怎么变（state）** → **什么时候该做事（**组件生命周期**）**，最后是**怎么把数据送出去（回调 prop）**。
> 章末 2.5 直接抛出结论：**state/props 这套机制在复杂应用里会失效**（数据重复 + 多级传递），**这正是第 3 章 **Flux** / **Redux** 的动因**。

> [!warning] 语料起始说明
> 本章语料**从 2.2 节开始**，**2.1 节未包含在源文件中**（见文末「未纳入源文件」）。本笔记从 2.2 开始，不补写 2.1。

### 2.2 React 组件的数据

> [!note] 总纲
> **如何组织数据是程序的最重要问题。**
> **React 组件的数据分为两种：`prop` 和 `state`**，**无论 prop 或者 state 的改变，都可能引发组件的重新渲染**。
> **设计一个组件的时候，什么时候选择用 prop，什么时候选择用 state 呢？其实原则很简单**：
> **`prop` 是组件的对外接口，`state` 是组件的内部状态** —— **对外用 prop，内部用 state**。

**示例应用结构（贯穿本章）**：

> [!note] 例子
> **我们构造一个应用包含两个组件，`Counter` 组件和 `ControlPanel` 组件**，**其中 `ControlPanel` 组件是父组件，包含若干个 `Counter` 组件**。
> **三个 `Counter` 组件有了不同的初始计数值** —— **点击网页中的"+"按钮可以看到对应一行的计数增加，点击"-"按钮可以看到对应一行的计数减少。**

```
ControlPanel（父）
 ├─ Counter（caption="First",  initValue=0）
 ├─ Counter（caption="Second", initValue=10）
 └─ Counter（caption="Third",  initValue=20）
```

#### 2.2.1 React 的 prop

> [!note] 定义
> **在 React 中，prop（property 的简写）是从外部传递给组件的数据。**
> **一个 React 组件通过定义自己能够接受的 prop 就定义了自己的对外公共接口。**
> **每个 React 组件都是独立存在的模块，组件之外的一切都是外部世界** —— **外部世界就是通过 prop 来和组件对话的。**

##### 给 prop 赋值

**在上面的例子中，创建了名为 `SampleButton` 的组件实例，使用了名字分别为 `id`、`borderWidth`、`onClick` 和 `style` 的 prop。**

| 对比 | HTML 元素属性 | React 组件 prop |
|---|---|---|
| 值的类型 | **都是字符串类型**，**即使是内嵌 JavaScript，也依然是字符串形式表示代码** | **所能支持的类型丰富得多** —— **除了字符串，可以是任何一种 JavaScript 语言支持的数据类型** |
| 非字符串值的写法 | — | **当 prop 的类型不是字符串类型时，在 JSX 中必须用花括号 `{}` 把 prop 值包住** |

**具体例子（必看）**：

| prop | 类型 | 说明 |
|---|---|---|
| **`borderWidth`** | **数字类型** | — |
| **`onClick`** | **函数类型** | — |
| **`style`** | **一个包含 `color` 字段的对象** | **所以 `style` 的值有两层花括号**：**外层花括号代表是 JSX 的语法，内层的花括号代表这是一个对象常量** |

```jsx
<SampleButton
  id="sample"
  borderWidth={2}
  onClick={this.onClickButton}
  style={{ color: "red" }}
/>
```

**Counter 的两个 prop**：

> [!note] 用途
> **在每个 `Counter` 组件实例中，都使用了 `caption` 和 `initValue` 两个 prop**。
> **通过名为 `caption` 的 prop，ControlPanel 传递给 Counter 组件实例说明文字**；
> **通过名为 `initValue` 的 prop 传递给 Counter 组件一个初始的计数值。**

**prop 也可以反向传递数据（函数类型的 prop）**：

> [!note] 机制（本章 2.4 的基础）
> **当外部世界要传递一些数据给 React 组件，一个最直接的方式就是通过 prop**；
> **同样，React 组件要反馈数据给外部世界，也可以用 prop** —— **因为 prop 的类型不限于纯数据，也可以是函数**。
> **函数类型的 prop 等于让父组件交给了子组件一个回调函数**，**子组件在恰当的时机调用函数类型的 prop，可以带上必要的参数**，**这样就可以反过来把信息传递给外部世界**。

##### 读取 prop 值

**看 `Counter` 组件内部是如何接收传入的 prop 的，首先是构造函数。**

> [!warning] 必考：super(props)
> **如果一个组件需要定义自己的构造函数，一定要记得在构造函数的第一行通过 `super` 调用父类也就是 `React.Component` 的构造函数。**
> **如果在构造函数中没有调用 `super(props)`，那么组件实例被构造之后，类实例的所有成员函数就无法通过 `this.props` 访问到父组件传递过来的 props 值。**

> [!note] 绑定 this
> **在 Counter 的构造函数中还给两个成员函数绑定了当前 `this` 的执行环境** —— **因为 ES6 方法创造的 React 组件类并不自动给我们绑定 this 到当前实例对象。**

```jsx
// 源文件代码块未抽取，按原文描述还原
class Counter extends Component {
  constructor(props) {
    super(props);                                    // ← 第一行，必须调用
    this.onClickIncrementButton = this.onClickIncrementButton.bind(this);
    this.onClickDecrementButton = this.onClickDecrementButton.bind(this);
    this.state = { count: props.initValue };
  }
  render() {
    const { caption } = this.props;                  // ← 读取 prop
    return <div>{caption}</div>;
  }
}
```

| 读取 prop 的位置 | 方式 |
|---|---|
| **构造函数中** | **通过参数 `props` 获得传入 prop 值** |
| **其他函数中（如 render）** | **通过 `this.props` 访问传入 prop 的值** |

> [!note] 例子
> **在 Counter 组件的 render 函数中，我们就是通过 `this.props` 获得传入的 `caption`。**

##### propTypes 检查

> [!note] 动机
> **既然 prop 是组件的对外接口，那么就应该有某种方式让组件声明自己的接口规范。**
> **一个组件应该可以规范以下这些方面**：
> - **这个组件支持哪些 prop；**
> - **每个 prop 应该是什么样的格式。**
>
> **React 通过 `propTypes` 来支持这些功能。**

**写法与含义**：

> [!note] 要点
> **在 ES6 方法定义的组件类中，可以通过增加类的 `propTypes` 属性来定义 prop 规格** —— **这不只是声明，而且是一种限制**，**在运行时和静态代码检查时，都可以根据 propTypes 判断外部世界是否正确地使用了组件的属性**。

```jsx
// 源文件代码块未抽取，按原文描述还原
Counter.propTypes = {
  caption: PropTypes.string.isRequired,   // 必传，string
  initValue: PropTypes.number             // 非必传，number
};
```

| prop | 类型要求 | `isRequired` |
|---|---|---|
| **`caption`** | **必须是 string 类型** | **带上了 `isRequired`** → **使用 Counter 组件必须要指定 caption** |
| **`initValue`** | **必须是 number 类型** | **没有 `isRequired`** → **如果没有也没关系** |

> [!warning] 原文笔误标注
> 原文写作 **`isRequried`**（少一个 `u`），正确拼写是 **`isRequired`**。此处按笔误显式标注。

**违反时的表现**：

> [!note] 现象
> **假设故意违反，我们在 Chrome 浏览器开发工具的 Console 界面，可以看到一个红色的警告提示。**

**propTypes 的三条重要性质（必背）**：

| # | 性质 |
|---|---|
| 1 | **没有 propTypes 定义，组件依然能够正常工作** |
| 2 | **即使在上面 propTypes 检查出错的情况下，组件依旧能工作** |
| 3 | **也就是说 propTypes 检查只是一个辅助开发的功能，并不会改变组件的行为** |

**为什么产品环境要去掉 propTypes**：

> [!warning] 生产环境注意事项（必考）
> **`propTypes` 虽然能够在开发阶段发现代码中的问题，但是放在产品环境中就不大合适了。**
> **首先，定义类的 propTypes 属性，无疑是要占用一些代码空间，而且 propTypes 检查也是要消耗 CPU 计算资源的。**
> **其次，在产品环境下做 propTypes 检查没有什么帮助** —— **毕竟，propTypes 产生的这些错误信息只有开发者才能看得懂，放在产品环境下，在最终用户的浏览器 Console 中输出这些错误信息没什么意义。**

**最佳实践**：

> [!tip] 推荐做法
> **最好的方式是，开发者在代码中定义 propTypes，在开发过程中避免犯错，但是在发布产品代码时，用一种自动的方式将 propTypes 去掉**，**这样最终部署到产品环境的代码就会更优**。
> **现有的 `babel-react-optimize` 就具有这个功能。**

| 阶段 | propTypes |
|---|---|
| 开发 | **定义 + 检查**，避免犯错 |
| 产品发布 | **自动去掉**（用 **`babel-react-optimize`**） |

#### 2.2.2 React 的 state

> [!note] 定义与动因
> **驱动组件渲染过程的除了 prop，还有 state** —— **`state` 代表组件的内部状态**。
> **由于 React 组件不能修改传入的 prop，所以需要记录自身数据变化，就要使用 state。**

> [!note] Counter 的例子
> **在 Counter 组件中，最初显示初始计数，可以通过 `initValue` 这个 prop 来定制**；
> **在 Counter 已经被显示之后，用户会点击"+"和"-"按钮改变这个计数** —— **这个变化的数据就要 Counter 组件自己通过 state 来存储了。**

##### 初始化 state

| 序号 | 要点 |
|---|---|
| 1 | **通常在组件类的构造函数结尾处初始化 state** —— **在 Counter 构造函数中，通过对 `this.state` 的赋值完成了对组件 state 的初始化** |
| 2 | **`state` 必须是一个 JavaScript 对象** —— **不能是 string 或者 number 这样的简单数据类型**，**即使我们需要存储的只是一个数字类型的数据，也只能把它存作 state 某个字段对应的值**。Counter 组件里，**我们的唯一数据就存在 `count` 字段里** |
| 3 | **对于在 PropType 声明中没有用 isRequired 要求必须有值的 prop（例如上面的 `initValue`），我们需要在代码中判断所给 prop 值是否存在，如果不存在，就给一个默认的初始值** |
| 4 | **不过，让这样的判断逻辑充斥在我们组件的构造函数之中并不是一件美观的事情，而且容易有遗漏。我们可以用 React 的 `defaultProps` 功能，让代码更加容易读懂** |
| 5 | **有了这样的设定，Counter 构造函数中的 `this.state` 初始化中可以省去判断条件** —— **可以认为代码执行到这里，必有 initValue 属性值** |

```jsx
// 源文件代码块未抽取，按原文描述还原
Counter.defaultProps = { initValue: 0 };      // ← defaultProps 兜底

constructor(props) {
  super(props);
  this.state = { count: props.initValue };     // ← 省去判断条件
}
```

> [!warning] 原文笔误标注
> 原文第 41 行写作「通过对 **this,state** 的赋值」—— 应为 **`this.state`**（逗号应为点号）。此处按笔误标注。

##### 读取和更新 state

> [!note] 方式
> **通过给 button 的 `onClick` 属性挂载点击事件处理函数，我们可以改变组件的 state** —— 以点击"+"按钮的响应函数为例。
> **在代码中，通过 `this.state` 可以读取到组件的当前 state。**
> **值得注意的是，我们改变组件 state 必须要使用 `this.setState` 函数，而不能直接去修改 `this.state`。**

| 方式 | 结果 |
|---|---|
| **直接修改 `this.state`** | **虽然事实上改变了组件的内部状态，但只是野蛮地修改了 state，却没有驱动组件进行重新渲染**，**既然组件没有重新渲染，当然不会反应 this.state 值的变化** |
| **`this.setState`** | **首先是改变 this.state 的值，然后驱动组件经历更新过程** —— **这样才有机会让 this.state 里新的值出现在界面上** |

**经典"跳跃"实验（必考）**：

> [!warning] 反直觉现象（一定看懂）
> **如果直接修改 `this.state`，当你点击"+"按钮，也不会看到后面的计数值有任何变化；**
> **但是当你点击"-"按钮，就会立即看到计数值发生变化，而且计数值会发生"跳跃"。**
> **比如在初始计数值为 0 的情况下，连续点击"+"按钮三次，计数值没有任何变化依然为 0；点击了一下"-"按钮一次，就会看到计数值一下子变成了 2。**
> **因为点击"-"的时候触发的 `onClickDecrementButton` 函数依然是用 `this.setState` 改变组件状态，这个函数调用首先把 this.state 中的 count 值从 3 减少为 2，然后触发重新渲染。**

| 步骤 | 内部 `this.state.count` | 界面显示 |
|---|---|---|
| 初始 | 0 | 0 |
| 点 "+" ×1（直接改 state） | 1 | **0**（未渲染） |
| 点 "+" ×2 | 2 | **0** |
| 点 "+" ×3 | 3 | **0** |
| 点 "-" ×1（用 `setState`） | 3-1 = **2** | **2**（**跳跃**） |

> [!note] 一句话总结
> 直接改 `this.state` = **改了但没渲染**；`setState` = **改了 + 触发更新过程**。
> 所以「三次 + 看不见、一次 - 跳到 2」是必然现象，不是玄学。

#### 2.2.3 prop 和 state 的对比

> [!note] 三条区别（必背）
> - **`prop` 用于定义外部接口，`state` 用于记录内部状态；**
> - **`prop` 的赋值在外部世界使用组件时，`state` 的赋值在组件内部；**
> - **组件不应该改变 `prop` 的值，而 `state` 存在的目的就是让组件来改变的。**

| 维度 | **prop** | **state** |
|---|---|---|
| 定位 | **对外接口** | **内部状态** |
| 赋值位置 | **外部世界使用组件时** | **组件内部** |
| 组件能否改 | **不应该改** | **存在的目的就是被改** |
| 类比 | 函数参数 | **组件的记忆** |

**为什么绝不能修改 props（作者的论证，必背）**：

> [!warning] 核心论证
> **组件的 state，就相当于组件的记忆，其存在意义就是被修改** —— **每一次通过 `this.setState` 函数修改 state 就改变了组件的状态，然后通过渲染过程把这种变化体现出来**。
> **但是，组件是绝不应该去修改传入的 props 值的。**
> **我们设想一下**：**假如父组件包含多个子组件，然后把一个 JavaScript 对象作为 props 值传给这几个子组件，而某个子组件居然改变了这个对象的内部值**，那么 ——
> **接下来其他子组件读取这个对象会得到什么值呢？当时读取了修改过的值，但是其他子组件是每次渲染都读取这个 props 的值呢？还是只读一次以后就用那个最初值呢？**
> **一切皆有可能，完全不可预料。**
> **也就是说，一个子组件去修改 props 中的值，可能让程序陷入一团混乱之中。**

> [!warning] 这是"规矩"不是"机制"
> **严格来说，React 并没有办法阻止你去修改传入的 props 对象。**
> **所以，每个开发者就把这当做一个规矩，在编码中一定不要踩这条红线，不然最后可能遇到不可预料的 bug。**

### 2.3 组件的生命周期

> [!note] 定义
> **React 严格定义了组件的生命周期，生命周期可能会经历如下三个过程**：
> - **装载过程（Mount），也就是把组件第一次在 DOM 树中渲染的过程；**
> - **更新过程（Update），当组件被重新渲染的过程；**
> - **卸载过程（Unmount），组件从 DOM 中删除的过程。**
>
> **三种不同的过程，React 库会依次调用组件的一些成员函数，这些函数称为生命周期函数。**
> **所以，要定制一个 React 组件，实际上就是定制这些生命周期函数。**

| 过程 | 含义 |
|---|---|
| **Mount（装载）** | **把组件第一次在 DOM 树中渲染** |
| **Update（更新）** | **组件被重新渲染** |
| **Unmount（卸载）** | **组件从 DOM 中删除** |

#### 2.3.1 装载过程

**当组件第一次被渲染的时候，依次调用的函数是如下这些**：

| 顺序 | 函数 |
|---|---|
| 1 | **`constructor`** |
| 2 | **`getInitialState`** |
| 3 | **`getDefaultProps`** |
| 4 | **`componentWillMount`** |
| 5 | **`render`** |
| 6 | **`componentDidMount`** |

```mermaid
flowchart TD
    A["constructor"] --> B["getInitialState / getDefaultProps"]
    B --> C["componentWillMount"]
    C --> D["render"]
    D --> E["componentDidMount"]
```

##### Constructor

> [!note] 定义
> **`constructor`，也就是 ES6 中每个类的构造函数** —— **要创造一个组件类的实例，当然会调用对应的构造函数。**

> [!note] 什么时候需要构造函数
> **并不是每个组件都需要定义自己的构造函数** —— **无状态的 React 组件往往就不需要定义构造函数**。
> **一个 React 组件需要构造函数，往往是为了下面的目的**：
> **① 初始化 `state`** —— **因为组件生命周期中任何函数都可能要访问 state，那么整个生命周期中第一个被调用的构造函数自然是初始化 state 最理想的地方**；
> **② 绑定成员函数的 `this` 环境。**

| 目的 | 说明 |
|---|---|
| **① 初始化 state** | **构造函数是生命周期中第一个被调用的 → 最理想的初始化位置** |
| **② 绑定 this** | **在 ES6 语法下，类的每个成员函数在执行时的 this 并不是和类实例自动绑定的**；**而在构造函数中，this 就是当前组件实例**，所以**在构造函数中将这个实例的特定函数绑定 this 为当前实例** |

##### getInitialState 和 getDefaultProps

> [!warning] 关键结论（ES6 下无效，必考）
> 1. **`getInitialState` 这个函数的返回值会用来初始化组件的 `this.state`** —— **但是，这个方法只有用 `React.createClass` 方法创造的组件类才会发生作用**。**本书中我们一直使用的 ES6 语法，所以这个函数根本不会产生作用。**
> 2. **`getDefaultProps` 函数的返回值可以作为 props 的初始值** —— **和 `getInitialState` 一样，这个函数只在 `React.createClass` 方法创造的组件类才会用到。**

**ES6 下的等价写法**：

> [!note] 替代方案
> **用 ES6 的话**：
> - **在构造函数中通过给 `this.state` 赋值完成状态的初始化**；
> - **通过给类属性（注意是类属性，而不是类的实例对象属性）`defaultProps` 赋值指定 props 初始值**。
>
> **达到的效果是完全一样的。**

| `React.createClass` 方式 | **ES6 class 等价方式** |
|---|---|
| `getInitialState()` 返回值 | **构造函数里 `this.state = {...}`** |
| `getDefaultProps()` 返回值 | **类属性 `Xxx.defaultProps = {...}`** |

> [!warning] 原文笔误标注
> 原文多处写作 **`getlnitialState`**（`ln` 而非 `In`，即字母 l 误作大写 I）。正确拼写为 **`getInitialState`**。此处显式标注。

##### Render

> [!note] 三条要点（必背）
> 1. **`render` 函数无疑是 React 组件中最重要的函数** —— **一个 React 组件可以忽略其他所有函数都不实现，但是一定要实现 render 函数**，**因为所有 React 组件的父类 `React.Component` 类对除 render 之外的生命周期函数都有默认实现**。
> 2. **`render` 函数并不做实际的渲染动作，它只是返回一个 JSX 描述的结构，最终由 React 来操作渲染过程。** **某些特殊组件的作用不是渲染界面**，**或者，组件在某些情况下选择没有东西可画，那就让 render 函数返回一个 `null` 或者 `false`** —— **等于告诉 React，这个组件这次不需要渲染任何 DOM 元素。**
> 3. **`render` 函数应该是一个纯函数** —— **完全根据 `this.state` 和 `this.props` 来决定返回的结果，而且不要产生任何副作用**。**在 render 函数中去调用 `this.setState` 毫无疑问是错误的**，**因为一个纯函数不应该引起状态的改变。**

| 要点 | 说明 |
|---|---|
| 唯一必须实现 | **除 render 外所有生命周期函数都有默认实现** |
| 不做实际渲染 | **只返回 JSX 结构**，渲染由 React 完成 |
| 不渲染时 | **返回 `null` 或 `false`** |
| **纯函数** | **完全由 `this.state` + `this.props` 决定**；**禁止 `this.setState`** |

##### componentWillMount 和 componentDidMount

| 序号 | 要点 |
|---|---|
| 1 | **在装载过程中，`componentWillMount` 会在调用 render 函数之前被调用，`componentDidMount` 会在调用 render 函数之后被调用** |
| 2 | **`componentWillMount` 发生在"将要装载"的时候** —— **这个时候没有任何渲染出来的结果，即使调用 `this.setState` 修改状态也不会引发重新绘制，一切都迟了**。**换句话说，所有可以在这个 `componentWillMount` 中做的事情，都可以提前到 constructor 中间去做** —— **可以认为这个函数存在的主要目的就是为了和 `componentDidMount` 对称** |
| 3 | **`render` 函数被调用完之后，`componentDidMount` 函数并不是会被立刻调用** —— **`componentDidMount` 被调用的时候，render 函数返回的东西已经引发了渲染，组件已经被"装载"到了 DOM 树上** |
| 4 | **虽然 `componentWillMount` 都是紧贴着自己组件的 render 函数之前被调用，`componentDidMount` 可不是紧跟着 render 函数被调用** —— **当所有三个组件的 render 函数都被调用之后，三个组件的 `componentDidMount` 才连在一起被调用** |

**为什么 componentDidMount 是"三个连在一起"才调用（必考）**：

> [!note] 原因（原文完整论证）
> **因为 `render` 函数本身并不往 DOM 树上渲染或者装载内容，它只是返回一个 JSX 表示的对象，然后由 React 库来根据返回对象决定如何渲染。**
> **而 React 库肯定是要把所有组件返回的结果综合起来，才能知道该如何产生对应的 DOM 修改。**
> **所以，只有 React 库调用三个 Counter 组件的 render 函数之后，才有可能完成装载，这时候才会依次调用各个组件的 `componentDidMount` 函数作为装载过程的收尾。**

```
render(Counter1) → render(Counter2) → render(Counter3)
                                   ↓
        componentDidMount(1) → componentDidMount(2) → componentDidMount(3)
```

| 函数 | 调用时机 | 与 render 的关系 |
|---|---|---|
| `componentWillMount` | **紧贴本组件 render 之前** | 一对一紧邻 |
| `componentDidMount` | **所有组件 render 全部完成后，才依次调用** | **集中调用，作为装载收尾** |

**两端渲染的差异（必考）**：

> [!note] 要点
> **`componentWillMount` 和 `componentDidMount` 这对兄弟函数还有一个区别** ——
> **`componentWillMount` 可以在服务器端被调用，也可以在浏览器端被调用**；
> **而 `componentDidMount` 只能在浏览器端被调用，在服务器端使用 React 的时候不会被调用。**
> **既然"装载"是一个创建组件并放到 DOM 树上的过程，那么，真正的"装载"是不可能在服务器端完成的** —— **因为服务器端渲染并不会产生 DOM 树。**

| 函数 | 服务器端 | 浏览器端 |
|---|---|---|
| `componentWillMount` | ✅ **会**调用 | ✅ 会调用 |
| `componentDidMount` | ❌ **不会**调用 | ✅ 会调用 |

**componentDidMount 的两个典型用途**：

> [!tip] 用途一：AJAX
> **`componentDidMount` 只在浏览器端执行，倒是给了我们开发者一个很好的位置去做只有浏览器端才做的逻辑**，**比如通过 AJAX 获取数据来填充组件的内容**。

> [!tip] 用途二：与 jQuery 等其他 UI 库配合
> **在实际开发过程中，可能会需要让 React 和其他 UI 库配合使用**，**比如，因为项目前期已经用 jQuery 开发了很多功能，需要继续使用这些基于 jQuery 的代码**。
> **如果真的要让 React 和 jQuery 配合，就需要利用 `componentDidMount` 函数** —— **当 `componentDidMount` 被执行时，React 组件对应的 DOM 已经存在，所有的事件处理函数也已经设置好，这时候就可以调用 jQuery 的代码，让 jQuery 代码在已经绘制的 DOM 基础上增强新的功能。**

#### 2.3.2 更新过程

> [!note] 触发条件
> **当组件被装载到 DOM 树上之后，用户在网页上可以看到组件的第一印象**，**但是要提供更好的交互体验，就要让该组件可以随着用户操作改变展现的内容** —— **当 `props` 或者 `state` 被修改的时候，就会引发组件的更新过程。**

**更新过程依次调用下面的生命周期函数（render 函数和装载过程一样，没有差别）**：

| 顺序 | 函数 |
|---|---|
| 1 | **`componentWillReceiveProps`** |
| 2 | **`shouldComponentUpdate`** |
| 3 | **`componentWillUpdate`** |
| 4 | **`render`** |
| 5 | **`componentDidUpdate`** |

> [!warning] 关键提醒
> **并不是所有的更新过程都会执行全部函数。**

##### componentWillReceiveProps(nextProps)

> [!note] 三条要点（必考）
> 1. **只要是父组件的 render 函数被调用，在 render 函数里面被渲染的子组件就会经历更新过程** —— **不管父组件传给子组件的 props 有没有改变，都会触发子组件的 `componentWillReceiveProps` 函数。**
> 2. **通过 `this.setState` 方法触发的更新过程不会调用这个函数** —— **这是因为这个函数适合根据新的 props 值（也就是参数 `nextProps`）来计算出是不是要更新内部状态 state。更新组件内部状态的方法就是 `this.setState`，如果 `this.setState` 的调用导致 `componentWillReceiveProps` 再一次被调用，那就是一个死循环了。**
> 3. **这个函数有必要把传入参数 `nextProps` 和 `this.props` 作必要对比** —— **`nextProps` 代表的是这一次渲染传入的 props 值，`this.props` 代表的是上一次渲染时的 props 值**，**只有两者有变化的时候才有必要调用 `this.setState` 更新内部状态。**

| 触发源 | 是否调用 `componentWillReceiveProps` |
|---|---|
| **父组件 render（无论 props 是否变化）** | ✅ **都会调用** |
| **`this.setState`（自己触发）** | ❌ **不会调用**（否则死循环） |

| 参数 | 含义 |
|---|---|
| **`nextProps`** | **这一次渲染传入的 props 值** |
| **`this.props`** | **上一次渲染时的 props 值** |

**`forceUpdate` 与匿名函数的坑**：

> [!note] 实验手段
> **在 ControlPanel 组件的 render 函数中，我们也做如下修改**：**这个按钮的 `onClick` 事件引发一个匿名函数，当这个按钮被点击的时候，调用 `this.forceUpdate`** —— **每个 React 组件都可以通过 `forceUpdate` 函数强行引发一次重新绘制。**

> [!warning] 不推荐的写法（必考）
> **在 JSX 用直接把匿名函数赋值给 `onClick` 的方法，看起来非常简洁而且方便，其实并不是值得提倡的方法。**
> **因为每次渲染都会创造一个新的匿名方法对象，而且有可能引发子组件不必要的重新渲染。**

```jsx
<button onClick={() => this.forceUpdate()}>强制刷新</button>   // ❌ 不推荐
<button onClick={this.onClickForceUpdate}>强制刷新</button>      // ✅ 推荐（预先 bind）
```

> [!note] 性能原则
> **在 React 的组件组合中，完全可以只渲染一个子组件，而其他组件完全不需要渲染** —— **这是提高 React 性能的重要方式。**

##### shouldComponentUpdate(nextProps, nextState)

> [!abstract] 为什么重要（必背）
> **`render` 函数重要，是因为 render 函数决定了该渲染什么**，**而说 `shouldComponentUpdate` 函数重要，是因为它决定了一个组件什么时候不需要渲染。**

> [!note] 唯二有返回值的函数
> **`render` 和 `shouldComponentUpdate` 函数，也是 React 生命周期函数中唯二两个要求有返回结果的函数。**
> **`render` 函数的返回结果将用于构造 DOM 对象**，**而 `shouldComponentUpdate` 函数返回一个布尔值**，**告诉 React 库这个组件在这次更新过程中是否要继续。**

| 返回值 | 后果 |
|---|---|
| **`true`** | **继续更新过程，接下来调用 render 函数** |
| **`false`** | **立刻停止更新过程，也就不会引发后续的渲染** |

> [!note] 性能价值
> **说 `shouldComponentUpdate` 重要，就是因为只要使用恰当，他就能够大大提高 React 组件的性能** —— **虽然 React 的渲染性能已经很不错了，但是，不管渲染有多快，如果发现没必要重新渲染，那就干脆不用渲染好了，速度会更快。**

> [!warning] 默认实现
> **所有 React 组件父类 `React.Component` 中的默认实现方式，`shouldComponentUpdate` 默认实现方式就是简单地返回 `true`。**

**Counter 实例分析（必看）**：

> [!note] 逐个 prop / state 分析
> **Counter 组件支持两个 props，一个叫 `caption`，一个叫 `initValue`。**
> - **很明显，只有 `caption` 这个 prop 改变的时候，才有必要重新渲染。**
> - **对于 `initValue`，只是创建 Counter 组件实例时用于初始化计数值，在组件实例创建之后，无论怎么改，都不应该让 Counter 组件重新渲染。**
> - **再来看看 state：Counter 组件的 state 只有一个值 `count`，如果 `count` 发生了变化，那肯定应该重新渲染，如果 `count` 没变化，那就没必要了。**

| 数据 | 变化时是否重新渲染 | 理由 |
|---|---|---|
| `caption`（prop） | ✅ **是** | 显示内容变了 |
| `initValue`（prop） | ❌ **否** | **只在创建实例时用于初始化**，之后改了无意义 |
| `count`（state） | ✅ **是（变化才渲染）** | 计数值变了 |

```jsx
// 源文件代码块未抽取，按原文描述还原
shouldComponentUpdate(nextProps, nextState) {
  return (nextProps.caption !== this.props.caption) ||
         (nextState.count !== this.state.count);
}
```

> [!note] 实际效果
> **我们在网页中引发一次 ControlPanel 的重新绘制，三个 Counter 组件的 render 函数都没有被调用** —— **因为这个刷新没有改变 `caption` 的值，更没有引发组件内状态改变，所以完全没有必要重新绘制 Counter。**

##### componentWillUpdate 和 componentDidUpdate

> [!note] 要点
> **如果组件的 `shouldComponentUpdate` 函数返回 `true`，React 接下来就会依次调用对应组件的 `componentWillUpdate`、`render` 和 `componentDidUpdate` 函数。**

> [!warning] 与装载过程的关键差异（必考）
> **和装载过程不同的是，当在服务器端使用 React 渲染时，这一对函数中的 Did 函数，也就是 `componentDidUpdate` 函数，并不是只在浏览器端才执行的** —— **无论更新过程发生在服务器端还是浏览器端，该函数都会被调用。**

| 函数 | 装载过程 | 更新过程 |
|---|---|---|
| `componentDidMount` | **只在浏览器端** | — |
| `componentDidUpdate` | — | **服务器端和浏览器端都会被调用** |

#### 2.3.3 卸载过程

> [!note] 要点
> **React 组件的卸载过程只涉及一个函数 `componentWillUnmount`** —— **当 React 组件要从 DOM 树上删除掉之前，对应的 `componentWillUnmount` 函数会被调用**，**所以这个函数适合做一些清理性的工作**。

> [!warning] 与 componentDidMount 的配对关系
> **`componentWillUnmount` 中的工作往往和 `componentDidMount` 有关** —— **比如，在 `componentDidMount` 中用非 React 的方法创造了一些 DOM 元素，如果撒手不管可能会造成内存泄露，那就需要在 `componentWillUnmount` 中把这些创造的 DOM 元素清理掉。**

| 阶段 | 函数 | 配套动作 |
|---|---|---|
| 装载完成 | `componentDidMount` | 用非 React 方法**创造** DOM 元素 / 发起 AJAX / 注册监听 |
| 卸载之前 | `componentWillUnmount` | **清理**这些 DOM 元素 / 取消请求 / 注销监听 |

### 2.4 组件向外传递数据

> [!note] 问题
> **通过构造 ControlPanel 和 Counter，现在我们已经知道如何通过 prop 从父组件传递数据给子组件**，**但是，组件之间的交流是相互的，子组件某些情况下也需要把数据传递给父组件**。

**具体需求**：

> [!note] 场景
> **在 ControlPanel 中，包含三个 Counter 子组件实例，每个 Counter 都有一个可以动态改变的计数值**，**我们希望 ControlPanel 能够即时显示出这三个子组件当前计数值之和**。
> **要让 ControlPanel"知道"三个子组件当前的计数值，而且是每次变更都要立刻知道** —— **而 Counter 组件的当前值是组件的内部状态，如何让外部世界知道这个值呢？**

> [!abstract] 解法（必背）
> **解决这个问题的方法，依然是利用 prop。**
> **组件的 prop 可以是任何 JavaScript 对象，而在 JavaScript 中，函数是一等公民，函数本身就可以被看做一种对象** —— **既可以像其他对象一样作为 prop 的值从父组件传递给子组件，又可以被子组件作为函数调用。**

#### 2.4.1 应用实例

**实现步骤（6 步）**：

| 步骤 | 内容 |
|---|---|
| 1 | 修改 Counter 的点击处理函数 |
| 2 | 增加 `onUpdate` 的 propTypes / defaultProps |
| 3 | ControlPanel 增加自己的 state（`sum`） |
| 4 | ControlPanel 把 `onCounterUpdate` 作为 `onUpdate` 传给 Counter |
| 5 | ControlPanel 的 render 使用 `this.state.sum` 和 `onCounterUpdate` |

**① 修改 Counter 的事件处理函数**：

> [!note] 要点
> **在 Counter 组件中，对于点击"+"和"-"按钮的事件处理方法做了改动**。
> **`onClickIncrementButton` 函数和 `onClickDecrementButton` 的任务除了调用 `this.setState` 改变内部状态，还要调用 `this.props.onUpdate` 这个函数。**

```jsx
// 源文件代码块未抽取，按原文描述还原
onClickIncrementButton() {
  this.setState((prevState) => ({ count: prevState.count + 1 }));
  this.props.onUpdate(this.state.count + 1, this.state.count);  // 新值, 旧值
}
```

**② propTypes 与 defaultProps 增加 onUpdate**：

> [!note] 要点
> **新增加的 prop 叫做 `onUpdate`，类型是一个函数**，**当 Counter 的状态改变的时候，就会调用这个给定的函数**，**从而达到通知父组件的作用。**

```jsx
// 源文件代码块未抽取，按原文描述还原
Counter.propTypes = {
  caption: PropTypes.string.isRequired,
  initValue: PropTypes.number,
  onUpdate: PropTypes.func
};
Counter.defaultProps = {
  initValue: 0,
  onUpdate: () => {}        // 空函数兜底，避免 undefined 报错
};
```

**③ ControlPanel 增加自己的 state**：

> [!note] 要点
> **从使用 Counter 组件的角度，在 ControlPanel 组件中也要做一些修改，现在 ControlPanel 需要包含自己的 state**，首先是构造函数部分。
> **在 ControlPanel 组件被第一次渲染的时候，就需要显示三个计数器数值的总和** —— **所以我们在构造函数中用 `initValues` 数组记录所有的 Counter 的初始值**，**在初始化 `this.state` 之前，将 `initValues` 数组中所有值加在一起，作为 `this.state` 中 `sum` 字段的初始值**。

**④ 传递 `onCounterUpdate`**：

> [!note] 参数约定
> **ControlPanel 传递给 Counter 组件 `onUpdate` 这个 prop 的值是 `onCounterUpdate` 函数。**
> **`onCounterUpdate` 函数的参数和 Counter 中调用 `onUpdate` prop 的参数规格一致** —— **第一个参数为新值，第二个参数为之前的值**，**两者之差就是改变值**，**将这个改变作用到 `this.state.sum` 上就是新的 sum 状态**。

```jsx
// 源文件代码块未抽取，按原文描述还原
onCounterUpdate(newValue, previousValue) {
  const valueChange = newValue - previousValue;
  this.setState({ sum: this.state.sum + valueChange });
}
```

**⑤ render 中使用**：

> [!note] 要点
> **ControlPanel 组件的 render 函数中需要增加对 `this.state.sum` 和 `onCounterUpdate` 的使用。**

```jsx
// 源文件代码块未抽取，按原文描述还原
<Counter caption="First"  initValue={initValues[0]} onUpdate={this.onCounterUpdate} />
<Counter caption="Second" initValue={initValues[1]} onUpdate={this.onCounterUpdate} />
<Counter caption="Third"  initValue={initValues[2]} onUpdate={this.onCounterUpdate} />
<div>Total Count: {this.state.sum}</div>
```

```mermaid
sequenceDiagram
    participant C as Counter（子）
    participant P as ControlPanel（父）
    C->>C: this.setState({count: 新值})
    C->>P: this.props.onUpdate(newValue, previousValue)
    P->>P: sum += (newValue - previousValue)
    P->>P: this.setState({sum}) → 重新渲染
```

> [!warning] 原文笔误标注
> 原文 2.4.1 下的第 1 条编号为空（`1、` 后无内容），抽取语料即如此，如实标注。

### 2.5 React 组件 state 和 prop 的局限

> [!abstract] 本章最重要的转折点 —— 引出第 3 章
> 前面这套 `state` + `prop` 方案**并不精妙**，有两个致命问题：**数据重复** 与 **多级传递**。

#### 2.5.1 问题一：数据重复（duplicate state）

> [!note] 现象
> **在上面修改的代码中，不难发现其实实现得并不精妙** —— **每个 Counter 组件有自己的状态记录当前计数，而父组件 ControlPanel 也有一个状态来存储所有 Counter 计数总和**，**也就是说，数据发生了重复**。
> **数据如果出现重复，带来的一个问题就是如何保证重复的数据一致** —— **如果数据存多份而且不一致，那就很难决定到底使用哪个数据作为正确结果了。**

> [!info] 建议复习原书图表：图 2-5
> 一句话概括：**逻辑上应该相同的状态，被分别存放在不同组件中**，于是每个组件都持有"一份真相"；
> 核心结论是**状态重复存放必然导致一致性难题**，**单一数据源才是解法**，这直接导向 2.5.4 的 Store 概念。

> [!note] 原文原话
> **如图 2-5 所示，逻辑上应该相同的状态，分别存放在不同组件中，就会导致这种困局。**

#### 2.5.2 尝试方案一：「领头羊」组件 —— 难以实施

> [!note] 思路与否定
> **一个直观的解决方法是以某一个组件的状态为准，这个组件是状态的"领头羊"，其余组件都保持和"领头羊"的状态同步** —— **但是在实际情况下这种方法可能难以实施**。
> **比如上面的例子中，每个 Counter 记录自己的计数值是很自然的，但是有三个 Counter 组件，也就有三只"领头羊"** —— **让 ControlPanel 跟着三只"领头羊"走，似乎不是一个好主意。**

#### 2.5.3 尝试方案二：全局状态 —— Store 的由来

> [!abstract] 正确解法（必背，第 3 章的引子）
> **另一种思路，就是干脆不要让任何一个 React 组件扮演"领头羊"的角色** —— **把数据源放在 React 组件之外形成全局状态，这就是 Flux 和 Redux 中 Store 的概念。**

| 方案 | 做法 | 评价 |
|---|---|---|
| 领头羊组件 | 以某组件 state 为准，其余同步 | **有三只领头羊时难以实施** |
| **全局状态（Store）** | **数据源放在组件之外** | ✅ **Flux / Redux 的做法** |

#### 2.5.4 问题二：prop 的多级传递（prop drilling）

> [!warning] 低耦合被破坏
> **除了 state，利用 prop 在组件之间传递信息也会遇到问题。**
> **设想一下，在一个应用中，包含三级或者三级以上的组件结构，顶层的祖父级组件想要传递一个数据给最低层的子组件** —— **用 prop 的方式，就只能通过父组件中转**。
> **也许中间那一层父组件根本用不上这个 prop，但是依然需要支持这个 prop，扮演好"搬运工"的角色，只因为子组件用得上** —— **这明显违反了低耦合的设计要求。**
> **第 3 章中我们会探讨如何解决这样的困局。**

| 层级 | 是否用得上该 prop | 行为 |
|---|---|---|
| 祖父组件 | 持有数据 | 往下传 |
| **中间父组件** | **根本用不上** | **仍要支持，只充当搬运工** ❌ 违反低耦合 |
| 最底层子组件 | 真正需要 | 使用 |

> [!warning] 原文笔误标注
> 原文多次把 **prop** 写作 **`pmp`**（字母 r 误作 m），例如「每个 **pmp** 应该是什么样的格式」「依然需要支持这个 **pmp**」。此处显式标注为 OCR / 排版笔误。

## 第 3 章 从 Flux 到 Redux

> [!abstract] 本章主线
> **Flux 用「更严格的数据流控制」推翻 [[MVC]]** → 但 Flux 有三大不足（Store 依赖 / 难服务端渲染 / 逻辑与状态混杂）→ **Redux 作为 Flux 的一种实现，用三条基本原则修掉这些问题：唯一数据源、状态只读、纯函数（reducer）改数据**。
> 记忆锚点：**Redux = Reducer + Flux**（原文原话）。

### 3.1 Flux

> [!note] 定位
> 1. **React 是用来替换 jQuery 的，那么 Flux 就是以替换 Backbone.js、Ember.js 等 MVC 一族框架为目的。**
> 2. **在 MVC（Model-View-Controller）的世界里，React 相当于 V（也就是 View）的部分，只涉及页面的渲染** —— **一旦涉及应用的数据管理部分，还是交给 Model 和 Controller**。
>    **不过，Flux 并不是一个 MVC 框架** —— **事实上，Flux 认为 MVC 框架存在很大问题，它推翻了 MVC 框架，并用一个新的思维来管理数据流转。**

**MVC 三角色**：

| 角色 | 职责 |
|---|---|
| **Model（模型）** | **负责管理数据，大部分业务逻辑也应该放在 Model 中** |
| **View（视图）** | **负责渲染用户界面，应该避免在 View 中涉及业务逻辑** |
| **Controller（控制器）** | **负责接受用户输入，根据用户输入调用对应的 Model 部分逻辑，把产生的数据结果交给 View 部分，让 View 渲染出必要的输出** |

#### 3.1.1 MVC 框架的缺陷

> [!note] Facebook 的原话
> **对于非常巨大的代码库和庞大的组织，按照他们的原话说就是"MVC 真的很快就变得非常复杂"。**
> **每当工程师想要增加一个新的功能时，对代码的修改很容易引入新的 bug** —— **因为不同模块之间的依赖关系让系统变得"脆弱而且不可预测"**。
> **对于刚刚加入团队的新手，更是举步维艰** —— **因为不知道修改代码会造成什么样的后果**。**如果要保险，就会发现寸步难移；如果放手去干，有可能引发很多 bug。**

**核心缺陷：Model 与 View 的双向缠绕**：

> [!warning] 必考
> **Model 和 View 之间缠绕着蜘蛛网一样复杂的依赖关系** —— **根据箭头的方向，我们知道有的是 Model 调用了 View，有的是 View 调用了 Model，好乱。**
> **MVC 框架提出的数据流很理想**：**用户请求先到达 Controller，由 Controller 调用 Model 获得数据，然后把数据交给 View** ——
> **但是，在实际框架实现中，总是允许 View 和 Model 可以直接通信。**

| 理想 MVC | 实际 MVC |
|---|---|
| 请求 → Controller → Model → View | **View ↔ Model 可直接通信**，形成网状依赖 |

> [!note] 正确的 MVC 应该是
> **对于 MVC 框架，为了让数据流可控，Controller 应该是中心** —— **当 View 要传递消息给 Model 时，应该调用 Controller 的方法**；**同样，当 Model 要更新 View 时，也应该通过 Controller 引发新的渲染。**

**Flux 的四个组成部分**：

> [!info] 建议复习原书图表：图 3-3（Flux 框架结构）
> 一句话概括：**数据只能沿 `Action → Dispatcher → Store → View` 单向流动，View 若要改数据必须回头派发新的 Action**；
> 核心结论是**Flux 用"单向数据流"替代 MVC 的双向网状依赖**，代价是多引入了一个 Action 概念，收益是**逻辑关系可追溯**。

> [!note] 粗略了解（必背四件套）
> **一个 Flux 应用包含四个部分**：
> - **`Dispatcher`，处理动作分发，维持 Store 之间的依赖关系；**
> - **`Store`，负责存储数据和处理数据相关逻辑；**
> - **`Action`，驱动 Dispatcher 的 JavaScript 对象；**
> - **`View`，视图部分，负责显示用户界面。**

**与 MVC 的角色对应（必背对照表）**：

| Flux | MVC | 说明 |
|---|---|---|
| **`Dispatcher`** | **Controller** | **Flux 的 Dispatcher 相当于 MVC 的 Controller** |
| **`Store`** | **Model** | **Flux 的 Store 相当于 MVC 的 Model** |
| **`View`** | **View** | **Flux 的 View 当然就对应 MVC 的 View** |
| **`Action`**（多出来的） | **用户请求** | **至于多出来的这个 Action，可以理解为对应给 MVC 框架的用户请求** |

> [!note] 扩展性差异（必考）
> **当需要扩充应用所能处理的"请求"时，MVC 方法就需要增加新的 Controller** —— **而对于 Flux 则只是增加新的 Action。**

| 框架 | 扩展"请求"的方式 |
|---|---|
| MVC | **增加新的 Controller** |
| **Flux** | **只是增加新的 Action** |

**安装**：

```bash
npm install --save flux
```

> [!warning] 原文笔误标注
> 原文第 20 行写作 **`npminstall——saveflu`**（无空格、连字符被破折号替代、flux 写作 `flu`）。
> 正确命令为 **`npm install --save flux`**。此处显式标注。

#### 3.1.2 Flux 应用

##### Dispatcher

> [!note] 要点
> **首先，我们要创造一个 Dispatcher，几乎所有应用都只需要拥有一个 Dispatcher。**
> **在 `src/AppDispatcher.js` 中，我们创造这个唯一的 Dispatcher 对象** —— **引入 flux 库中的 Dispatcher 类，然后创造一个新的对象作为这个文件的默认输出就足够了。**
> **在其他代码中，将会引用这个全局唯一的 Dispatcher 对象。**

```javascript
// src/AppDispatcher.js（源文件代码块未抽取，按原文描述还原）
import { Dispatcher } from 'flux';
export default new Dispatcher();
```

##### Action

> [!note] 定义（必背）
> **action 顾名思义代表一个"动作"，不过这个动作只是一个普通的 JavaScript 对象，代表一个动作的纯数据，类似于 DOM API 中的事件（event）。**
> **甚至，和事件相比，action 其实还是更加纯粹的数据对象** —— **因为事件往往还包含一些方法，比如点击事件就有 `preventDefault` 方法，但是 action 对象不自带方法，就是纯粹的数据。**

| 对比 | 事件（event） | action |
|---|---|---|
| 形态 | 对象 | **普通的 JavaScript 对象（纯数据）** |
| 方法 | **往往还包含一些方法**（如 `preventDefault`） | **不自带方法** |

> [!warning] 强制约定
> **作为管理，action 对象必须有一个名为 `type` 的字段，代表这个 action 对象的类型**；
> **为了记录日志和 debug 方便，这个 `type` 应该是字符串类型。**

**两个文件的分工**：

> [!note] 要点
> **定义 action 通常需要两个文件，一个定义 action 的类型，一个定义 action 的构造函数（也称为 action creator）。**
> **分成两个文件的主要原因是在 Store 中会根据 action 类型做不同操作，也就有单独导入 action 类型的需要。**

| 文件 | 内容 |
|---|---|
| **`src/ActionTypes.js`** | **定义 action 的类型** |
| **`src/Actions.js`** | **定义 action 构造函数（action creator）** |

> [!note] 例子
> **在这个例子中，用户只能做两个动作，一个是点击"+"按钮，一个是点击"-"按钮，所以我们只有两个 action 类型：`INCREMENT` 和 `DECREMENT`。**

> [!warning] 命名陷阱（必考）
> **虽然出于业界习惯，这个文件被命名为 `Actions.js`，但是要注意里面定义的并不是 action 对象本身，而是能够产生并派发 action 对象的函数。**

```javascript
// src/ActionTypes.js（源文件代码块未抽取，按原文描述还原）
export const INCREMENT = 'increment';
export const DECREMENT = 'decrement';
```

```javascript
// src/Actions.js（源文件代码块未抽取，按原文描述还原）
import AppDispatcher from './AppDispatcher';
import * as ActionTypes from './ActionTypes';

export const increment = (counterCaption) => {
  AppDispatcher.dispatch({
    type: ActionTypes.INCREMENT,
    counterCaption: counterCaption
  });
};
export const decrement = (counterCaption) => {
  AppDispatcher.dispatch({
    type: ActionTypes.DECREMENT,
    counterCaption: counterCaption
  });
};
```

> [!note] 关键差异（Flux vs Redux，3.2.2 会对照）
> **这个 `Actions.js` 导出了两个 action 构造函数 `increment` 和 `decrement`** —— **当这两个函数被调用的时候，创造了对应的 action 对象，并立即通过 `AppDispatcher.dispatch` 函数派发出去。**

> [!warning] 原文笔误标注
> 原文第 27 行写作 **`preventDefauh`**（末尾 `h` 应为 `t`），正确拼写为 **`preventDefault`**。此处显式标注。

##### Store

> [!note] 定义
> **一个 Store 也是一个对象，这个对象存储应用状态，同时还要接受 Dispatcher 派发的动作，根据动作来决定是否要更新应用状态。**

> [!note] 例子
> **对于上一章的例子，我们创造两个 Store** —— **一个是为 Counter 组件服务的 `CounterStore`，另一个就是为总数服务的 `SummaryStore`。**

###### CounterStore

**EventEmitter 机制（必考）**：

> [!note] 为什么要扩展 EventEmitter
> **当 Store 的状态发生变化的时候，需要通知应用的其他部分做必要的响应。**
> **在我们的应用中，做出响应的部分当然就是 View 部分** —— **但是我们不应该硬编码这种联系，应该用消息的方式建立 Store 和 View 的联系。**
> **这就是为什么我们让 `CounterStore` 扩展了 `EventEmitter.prototype`** —— **等于让 CounterStore 成了 EventEmitter 对象**。

**EventEmitter 的三个相关函数**：

| 函数 | 作用 | 参数 |
|---|---|---|
| **`emit`** | **可以广播一个特定事件** | **第一个参数是字符串类型的事件名称** |
| **`on`** | **可以增加一个挂在这个 EventEmitter 对象特定事件上的处理函数** | **第一个参数是字符串类型的事件名称，第二个参数是处理函数** |
| **`removeListener`** | **和 `on` 函数做的事情相反，删除挂在这个 EventEmitter 对象特定事件上的处理函数** | **和 on 函数一样，第一个参数是事件名称，第二个参数是处理函数** |

> [!warning] 易错点
> **要注意，如果要调用 `removeListener` 函数，就一定要保留对处理函数的引用。**

**register 回调 —— Flux 流程最核心的部分**：

> [!note] 机制
> **上面实现的 Store 只有注册到 Dispatcher 实例上才能真正发挥作用。**
> **`register` 接受的这个回调函数参数，这是 Flux 流程中最核心的部分** —— **当通过 `register` 函数把一个回调函数注册到 Dispatcher 之后，所有派发给 Dispatcher 的 action 对象，都会传递到这个回调函数中来。**
> **那在 CounterStore 注册的回调函数就会被调用，唯一的一个参数就是那个 action 对象** —— **回调函数要做的，就是根据 action 对象来决定该如何更新自己的状态。**

**action 对象的实例解读（必考）**：

> [!note] 传统约定
> **作为一个普遍接受的传统，action 对象中必有一个 `type` 字段，类型是字符串**，用于表示这个 action 对象是什么类型。
> **比如上面派发的 action 对象，`type` 为 `"increment"`，表示是一个计数器的"加一"的动作**；
> **如果有必要，一个 action 对象还可以包含其他的字段** —— **上面的 action 对象中还有一个 `counterCaption` 字段值为 `"First"`，标识名字为 "First" 的计数器**。
> **上面例子中的动作含义就是："名字为 First 的计数器要做加一动作。"**

```javascript
{ type: "increment", counterCaption: "First" }
// 含义：名字为 First 的计数器要做加一动作
```

**回调函数的固定模式**：

> [!note] 写法
> **根据不同的 `type`，会有不同的操作，所以注册的回调函数很自然有一个模式** —— **就是函数体是一串 if-else 条件语句或者 switch 条件语句，而条件语句的跳转条件，都是针对参数 action 对象的 `type` 字段。**

```javascript
// 源文件代码块未抽取，按原文描述还原
CounterStore.dispatchToken = AppDispatcher.register((action) => {
  switch (action.type) {
    case ActionTypes.INCREMENT:
      counterValues[action.counterCaption]++;
      break;
    case ActionTypes.DECREMENT:
      counterValues[action.counterCaption]--;
      break;
    default:
      break;
  }
  CounterStore.emitChange();   // 最后都要调用 emitChange
});
```

> [!note] 收尾
> **最后都要调用 `CounterStore.emitChange` 函数** —— **假如有调用者通过 `CounterStore.addChangeListener` 关注了 CounterStore 的状态变化，这个 `emitChange` 函数调用就会引发监听函数的执行。**

> [!warning] 原文笔误标注
> 原文第 48 行写作「**ounterStore**.emitChange」「**addChangeListner**」—— 正确应为 **`CounterStore.emitChange`** 与 **`addChangeListener`**（Listener 少了一个 `e`）。此处显式标注。

###### SummaryStore.js

> [!note] 要点
> **SummaryStore 也有 `emitChange`、`addChangeListener` 还有 `removeChangeListener` 函数，功能一样也是用于通知监听者状态变化**，**这几个函数的代码和 CounterStore 中完全重复** —— **不同点是对获取状态函数的定义**。

> [!abstract] 关键认知（必考）
> **SummaryStore 并没有存储自己的状态** —— **当 `getSummary` 被调用时，它是直接从 CounterStore 里获取状态计算的。**
> **可见，虽然名为 Store，但并不表示一个 Store 必须要存储什么东西** —— **Store 只是提供获取数据的方法，而 Store 提供的数据完全可以另一个 Store 计算得来。**

| 认知 | 说明 |
|---|---|
| ❌ 常见误解 | Store 一定要存状态 |
| ✅ 正确 | **Store 只是提供获取数据的方法**，数据**可以由另一个 Store 计算得来** |

**waitFor 解决的问题（本章最难点，必考）**：

> [!warning] 问题根源
> **既然一个 action 对象会被派发给所有回调函数，这就产生了一个问题，到底是按照什么顺序调用各个回调函数呢？**
> **即使 Flux 按照 register 调用的顺序去调用各个回调函数，我们也完全无法把握各个 Store 哪个先装载从而调用 register 函数。**
> **所以，可以认为 Dispatcher 调用回调函数的顺序完全是无法预期的。**

**出错场景（原文完整推演，务必看懂）**：

> [!note] 反例
> **设想一下，当一个 `INCREMENT` 类型的动作被派发了，如果首先调用 SummaryStore 的回调函数**：
> 1. 在这个回调函数中**立即用 `emitChange` 通知了监听者**；
> 2. 这时**监听者会立即通过 SummaryStore 的 `getSummary` 获取结果**；
> 3. 而这个 `getSummary` 是通过 **CounterStore 暴露的 `getCounterValues` 函数**获取当前计数器值，计算出总和返回……
> 4. **然而，这时候，INCREMENT 动作还没来得及派发到 CounterStore 啊！**
> 5. **也就是说，CounterStore 的 `getCounterValues` 返回的还是一个未更新的值，那样 SummaryStore 的 `getSummary` 返回值也就是一个错误的值了。**

**解决方案 `waitFor`**：

> [!note] 机制（必背）
> **怎么解决这个问题呢？这就要靠 Dispatcher 的 `waitFor` 函数了。**
> **在 SummaryStore 的回调函数中，之前在 CounterStore 中注册回调函数时保存下来的 `dispatchToken` 终于派上了用场。**
> **`Dispatcher` 的 `waitFor` 可以接受一个数组作为参数** —— **数组中每个元素都是一个 Dispatcher `register` 函数的返回结果，也就所谓的 `dispatchToken`**。
> **这个 `waitFor` 函数告诉 Dispatcher，当前的处理必须要暂停，直到 dispatchToken 代表的那些已注册回调函数执行结束才能继续。**

```javascript
// 源文件代码块未抽取，按原文描述还原
SummaryStore.dispatchToken = AppDispatcher.register((action) => {
  if (action.type === ActionTypes.INCREMENT || action.type === ActionTypes.DECREMENT) {
    AppDispatcher.waitFor([CounterStore.dispatchToken]);   // ← 等 CounterStore 先处理完
    SummaryStore.emitChange();
  }
});
```

| 概念 | 含义 |
|---|---|
| **`dispatchToken`** | **`register` 函数的返回结果**，标识一个已注册的回调 |
| **`waitFor([token...])`** | **暂停当前处理，直到这些 token 对应的回调执行完毕** |

**Dispatcher 只广播、不筛选（设计取舍）**：

> [!note] 要点
> **`Dispatcher` 的 `register` 函数，只提供了注册一个回调函数的功能，但却不能让调用者在 register 时选择只监听某些 action。**
> **当一个动作被派发的时候，Dispatcher 就是简单地把所有注册的回调函数全都调用一遍** —— **至于这个动作是不是对方关心的，Flux 的 Dispatcher 不关心**，**要求每个回调函数去鉴别。**

> [!tip] 作者评价
> **但是这个设计让 Flux 的 Dispatcher 逻辑最简单化** —— **Dispatcher 的责任越简单，就越不会出现问题。**

##### View

> [!note] 定位
> **Flux 框架下，View 并不是说必须要使用 React** —— **View 本身是一个独立的部分，可以用任何一种 UI 库来实现**。
> **除非项目有大量历史遗留代码需要利用，否则实在没有理由不用 React 来实现 View。**

**Flux 框架中的 React 组件需要实现的三个功能（必背）**：

| # | 功能 |
|---|---|
| 1 | **创建时要读取 Store 上状态来初始化组件内部状态** |
| 2 | **当 Store 上状态发生变化时，组件要立刻同步更新内部状态保持一致** |
| 3 | **View 如果要改变 Store 状态，必须而且只能派发 action** |

###### ControlPanel.js 中的 ControlPanel 组件

> [!note] 变化点
> **和以前面章节中的 ControlPanel 不同，Counter 组件实例只有 `caption` 属性，没有 `initValue` 属性。**
> **因为我们把计数值包括初始值全都放到 CounterStore 中去了。**

| 之前（纯 React） | Flux 版本 |
|---|---|
| `<Counter caption initValue />` | **`<Counter caption />`** —— 计数值与初始值**全放进 CounterStore** |

###### Counter.js 中定义的 Counter 组件

> [!note] 三个要点
> 1. **把 `this.state` 初始化为对应 caption 字段的值** —— **也就是说 Counter 组件的 store 来源不再是 prop，而是 Flux 的 Store。**
> 2. **Counter 组件中的 state 应该成为 Flux Store 上状态的一个同步镜像** —— **为了保持两者一致，除了在构造函数中的初始化之外，在之后当 CounterStore 上状态变化时，Counter 组件也要对应变化。**
> 3. **看 React 组件如何派发 action。**

```jsx
// 源文件代码块未抽取，按原文描述还原
constructor(props) {
  super(props);
  this.state = { count: CounterStore.getCounterValues()[props.caption] };  // ① 从 Store 初始化
}
componentDidMount() {
  CounterStore.addChangeListener(this.onChange);      // ② 监听 Store 变化
}
componentWillUnmount() {
  CounterStore.removeChangeListener(this.onChange);   // ③ 清理（配对！）
}
onClickIncrementButton() {
  Actions.increment(this.props.caption);              // ③ 派发 action —— 唯一改数据的方式
}
```

#### 3.1.3 Flux 的优势

> [!note] 对比起点
> 1. **完全只使用 React 实现的版本，应用的状态数据只存在于 React 组件之中** —— **每个组件都要维护驱动自己渲染的状态数据**，**单个组件的状态还好维护，但是如果多个组件之间的状态有关联，那就麻烦了**。
> 2. **Flux 的架构下，应用的状态被放在了 Store 中** —— **React 组件只是扮演 View 的作用，被动根据 Store 的状态来渲染**。
>    **React 组件依然有自己的状态，但是已经完全沦为 Store 组件的一个映射，而不是主动变化的数据。**

| 方案 | 状态存放位置 | React 组件的地位 |
|---|---|---|
| 纯 React | **只存在于 React 组件之中** | 自己维护状态 |
| **Flux** | **放在 Store 中** | **只扮演 View，被动按 Store 渲染；自身 state 只是 Store 的映射** |

> [!abstract] 最重要的好处：单向数据流（必背）
> **Flux 带来了哪些好处呢？最重要的就是"单向数据流"的管理方式。**
> **① 在 Flux 的理念里，如果要改变界面，必须改变 Store 中的状态；如果要改变 Store 中的状态，必须派发一个 action 对象** —— **这就是规矩。在这个规矩之下，想要追溯一个应用的逻辑就变得非常容易。**
> **② Flux 中的 Store，在 Flux 中，Store 只有 `get` 方法，没有 `set` 方法，根本不可能直接去修改其内部状态** —— **View 只能通过 get 方法获取 Store 的状态，无法直接去修改状态**；**如果 View 想要修改 Store 状态的话，只有派发一个 action 对象给 Dispatcher。**

| 要素 | 约束 |
|---|---|
| 改界面 | **必须先改 Store 中的状态** |
| 改 Store 状态 | **必须派发一个 action 对象** |
| Store 的 API | **只有 get，没有 set** |
| 收益 | **追溯应用逻辑变得非常容易** |

#### 3.1.4 Flux 的不足

##### Store 之间依赖关系

> [!warning] 不足一
> **在 Flux 的体系中，如果两个 Store 之间有逻辑依赖关系，就必须用上 Dispatcher 的 `waitFor` 函数**（比如之前的 SummaryStore 对 CounterStore 的依赖）。
> **SummaryStore 如何标识 CounterStore 呢？靠的是 `register` 函数的返回值 `dispatchToken`**，**而 `dispatchToken` 的产生，当然是 CounterStore 控制的**，换句话说，要这样设计：
> - **`CounterStore` 必须要把注册回调函数时产生的 `dispatchToken` 公之于众；**
> - **`SummaryStore` 必须要在代码里建立对 CounterStore 的 `dispatchToken` 的依赖。**

> [!note] 代价
> ⇒ 两个 Store 之间形成**显式依赖**，耦合度上升，应用复杂度增加（3.2.1 会用「唯一数据源」来解决）。

##### 难以进行服务器端渲染

> [!note] 前提
> **如果要在服务器端渲染，输出不是一个 DOM 树，而是一个字符串** —— **准确来说就是一个全是 HTML 的字符串。**

> [!warning] 不足二（必考）
> **在 Flux 的体系中，有一个全局的 Dispatcher，然后每一个 Store 都是一个全局唯一的对象** —— **这对于浏览器端应用完全没有问题，但是如果放在服务器端，就会有大问题。**
> **和一个浏览器网页只服务于一个用户不同，在服务器端要同时接受很多用户的请求** —— **如果每个 Store 都是全局唯一的对象，那不同请求的状态肯定就乱套了。**

| 环境 | 服务用户数 | 全局唯一 Store |
|---|---|---|
| 浏览器端 | **1 个** | ✅ 没问题 |
| 服务器端 | **同时很多用户** | ❌ **不同请求的状态乱套** |

> [!note] 官方态度
> **并不是说 Flux 不能做服务器端渲染，只是说让 Flux 做服务器端渲染很困难** —— **实际上，Facebook 也说的很清楚，Flux 不是设计用作服务器端渲染的，他们也从来没有尝试过把 Flux 应用于服务器端。**

##### Store 混杂了逻辑和状态

> [!warning] 不足三
> **当我们需要动态替换一个 Store 的逻辑时，只能把这个 Store 整体替换掉，那也就无法保持 Store 中存储的状态。**

**为什么需要替换 Store（两个场景）**：

| 场景 | 说明 |
|---|---|
| **开发调试** | **在开发模式下，开发人员要不停地对代码进行修改** —— **如果 Store 在某个状态下引发了 bug，如果能在不毁掉状态的情况下替换 Store 的逻辑，那就最好了**，**开发人员就可以不断地改进逻辑来验证这个状态下 bug 是否被修复了** |
| **热加载（Hot Load）** | **还有一些应用，在生产环境下就要根据用户属性来动态加载不同的模块**，**而且动态加载模块还希望不要网页重新加载** —— **这时候也希望能够在不修改应用状态的前提下重新加载应用逻辑，这就是热加载（Hot Load）** |

> [!note] 根因
> **Store 混杂了逻辑和状态** → 换逻辑必然连状态一起换。
> Redux 的解法：**把"存储 state"抽出来交给框架，reducer 只负责计算 → 逻辑可单独替换**（见 3.2.1 第三原则）。

### 3.2 Redux

> [!note] 定位
> **我们把 Flux 看作一个框架理念的话，Redux 是 Flux 的一种实现** —— **除了 Redux 之外，还有很多实现 Flux 的框架，比如 Reflux、Fluxible 等。**

| 层次 | 成员 |
|---|---|
| 理念 | **Flux** |
| 实现 | **Redux**、**Reflux**、**Fluxible** …… |

#### 3.2.1 Redux 的基本原则

> [!abstract] 三条基本原则（必背）
> **Flux 的基本原则是"单向数据流"，Redux 在此基础上强调三个基本原则**：
> - **唯一数据源（Single Source of Truth）；**
> - **保持状态只读（State is read-only）；**
> - **数据改变只能通过纯函数完成（Changes are made with pure functions）。**

| # | 原则 | 英文 |
|---|---|---|
| 1 | **唯一数据源** | **Single Source of Truth** |
| 2 | **保持状态只读** | **State is read-only** |
| 3 | **数据改变只能通过纯函数完成** | **Changes are made with pure functions** |

##### 唯一数据源

> [!note] 定义与对比
> **唯一数据源指的是应用的状态数据应该只存储在唯一的一个 Store 上。**
> **在 Flux 中，应用可以拥有多个 Store，往往根据功能把应用的状态数据划分给若干个 Store 分别存储管理。**

**多 Store 的问题**：

> [!warning] 必考
> **如果状态数据分散在多个 Store 中，容易造成数据冗余，这样数据一致性方面就会出问题。**
> **虽然利用 Dispatcher 的 `waitFor` 方法可以保证多个 Store 之间的更新顺序，但是这又产生了不同 Store 之间的显式依赖关系** —— **这种依赖关系的存在增加了应用的复杂度，容易带来新的问题。**

**Redux 的解法**：

> [!note] 结论
> **Redux 对这个问题的解决方法就是，整个应用只保持一个 Store，所有组件的数据源就是这个 Store 上的状态。**
> **这个唯一 Store 上的状态，是一个树形的对象** —— **每个组件往往只是用树形对象上一部分的数据** —— **而如何设计 Store 上状态的结构，就是 Redux 应用的核心问题。**

| 项 | 说明 |
|---|---|
| Store 数量 | **只有 1 个** |
| 状态形状 | **树形对象** |
| 组件使用 | **每个组件只用树上的一部分** |
| **核心问题** | **如何设计 Store 上状态的结构** |

##### 保持状态只读

> [!question] 悖论与解答（必考）
> **保持状态只读，就是说不能去直接修改状态，要修改 Store 的状态，必须要通过派发一个 action 对象完成。**
> **`UI = render(state)`，我们已经说过驱动用户界面更改的是状态** —— **如果状态都是只读的不能修改，怎么可能引起用户界面的变化呢？**

> [!answer] 答案
> **当然，要驱动用户界面渲染，就要改变应用的状态** —— **但是改变状态的方法不是去修改状态上值，而是创建一个新的状态对象返回给 Redux，由 Redux 完成新的状态的组装。**
> **这就直接引出了下面的第三个基本原则。**

| 常见误解 | 正确理解 |
|---|---|
| 「只读 = 状态永远不变」 | ❌ |
| **「只读 = 不能原地修改，只能创建新对象返回」** | ✅ |

##### 数据改变只能通过纯函数完成

> [!note] 词源
> **纯函数就是 Reducer** —— **Redux 名字的含义是 Reducer + Flux。**

**先理解 reduce / reducer（JavaScript 原生类比）**：

> [!note] 类比
> **Reducer 不是一个 Redux 特定的术语，很多语言和框架都有对 Reducer 函数的支持。**
> **就以 JavaScript 为例，数组类型就有 `reduce` 函数，接受的参数就是一个 reducer** —— **`reduce` 做的事情就是把数组所有元素依次做"规约"，对每个元素都调用一次参数 reducer，通过 reducer 函数完成规约所有元素的功能。**
> **reducer（注意不是 reduce）函数接受两个参数，第一个参数是上一次规约的结果，第二个参数是这一次规约的元素**，**函数体是返回两者之和，所以这个规约的结果就是所有元素之和。**

```javascript
[1, 2, 3].reduce((prev, curr) => prev + curr, 0);   // 6
//          ↑ reducer：(上一次规约结果, 本次元素) => 新的规约结果
```

**Redux 中 reducer 的函数签名（必背）**：

```javascript
reducer(state, action)
```

> [!note] 要点
> **第一个参数 `state` 是当前的状态，第二个参数 `action` 是接收到的 action 对象** —— **而 reducer 函数要做的事情，就是根据 `state` 和 `action` 的值产生一个新的对象返回**。
> **注意 reducer 必须是纯函数** —— **也就是说函数的返回结果必须完全由参数 `state` 和 `action` 决定，而且不产生任何副作用，也不能修改参数 `state` 和 `action` 对象。**

| 参数 | 含义 |
|---|---|
| **`state`** | **当前的状态** |
| **`action`** | **接收到的 action 对象** |
| 返回 | **一个新的状态对象** |
| 约束 | **纯函数：结果完全由参数决定；无副作用；不修改参数** |

**Flux Store 回调 vs Redux reducer（核心差异，必考）**：

> [!note] 对比
> **回顾一下 Flux 中的 Store 是如何处理函数的**：**Flux 更新状态的函数只有一个参数 `action`** —— **因为状态是由 Store 直接管理的，所以处理函数中会看到代码直接更新 state**。
> **Redux 中，一个实现同样功能的 reducer 代码** 还接受 `state` 为参数。

| 维度 | Flux Store 回调 | **Redux reducer** |
|---|---|---|
| 参数 | **只有 `action`** | **`state` + `action`** |
| 状态由谁管 | **Store 直接管理** → 回调里直接改 state | **Redux 框架存储** |
| 职责 | 既存状态又算状态 | **只负责计算状态，并不负责存储状态** |
| 返回值 | — | **返回一个新状态对象** |

> [!note] 原文原话
> **可以看到 reducer 函数不光接受 action 为参数，还接受 state 为参数。也就是说，Redux 的 reducer 只负责计算状态，却并不负责存储状态。**

#### 3.2.2 Redux 实例

> [!note] 前提
> **React 和 Redux 事实上是两个独立的产品** —— **一个应用可以使用 React 而不使用 Redux，也可以使用 Redux 而不使用 React**。
> **但是，如果两者结合使用，没有理由不使用一个名叫 `react-redux` 的库** —— **这个库能够大大简化代码的书写。**

**① action 定义（与 Flux 的关键差异）**：

> [!note] 文件对比
> **首先看关于 action 对象的定义，和 Flux 一样，Redux 应用习惯上把 action 类型和 action 构造函数分成两个文件定义** —— **其中定义 action 类型的 `src/ActionTypes.js` 和 Flux 版本没有任何差别**，**但是 `src/Actions.js` 文件就不大一样了**。

| 版本 | action 构造函数的行为 |
|---|---|
| **Flux** | **并不返回什么**，而是**把构造的动作函数立刻通过调用 Dispatcher 的 dispatch 函数派发出去** |
| **Redux** | **每个 action 构造函数都返回一个 action 对象** |

```javascript
// Redux 版 src/Actions.js（源文件代码块未抽取，按原文描述还原）
import * as ActionTypes from './ActionTypes';
export const increment = (counterCaption) => ({
  type: ActionTypes.INCREMENT,
  counterCaption: counterCaption
});   // ← 只返回对象，不派发
```

> [!note] 设计哲学（必背）
> **在 Redux 中，很多函数都是这样不做什么产生副作用的动作，而是返回一个对象** —— **把如何处理这个对象的工作交给调用者。**

**② 没有 Dispatcher 了**：

> [!warning] 关键差异（必考）
> **在 Flux 中我们要用到一个 Dispatcher 对象，但是在 Redux 中，就没有 Dispatcher 这个对象了** ——
> **Dispatcher 存在的作用就是把一个 action 对象分发给多个注册了的 Store，既然 Redux 让全局只有一个 Store，那么再创造一个 Dispatcher 也的确意义不大。**
> **所以，Redux 中"分发"这个功能，从一个 Dispatcher 对象简化为 Store 对象上的一个函数 `dispatch`** —— **毕竟只有一个 Store，要分发也是分发给这个 Store，就调用 Store 上一个表示分发的函数。**

| 框架 | 分发机制 |
|---|---|
| **Flux** | **独立的 `Dispatcher` 对象** |
| **Redux** | **Store 上的一个 `dispatch` 函数** |

**③ createStore**：

> [!note] 签名与状态设计
> **Redux 库提供的 `createStore` 函数** —— **这个函数第一个参数代表更新状态的 reducer，第二个参数是状态的初始值，第三个参数可选，代表 Store Enhancer。**

```javascript
createStore(reducer, preloadedState, enhancer)
//         ①        ②              ③（可选）
```

> [!note] 状态结构设计（必看）
> **确定 Store 状态，是设计好 Redux 应用的关键。**
> **从 Store 状态的初始值看得出，我们的状态是这样一个格式**：**状态上每个字段名代表 Counter 组件的名（caption），字段的值就是这个组件当前的计数值** —— **根据这些状态字段，足够支撑三个 Counter 组件。**

```javascript
// 源文件代码块未抽取，按原文描述还原
const initValues = { 'First': 0, 'Second': 10, 'Third': 20 };
const store = createStore(reducer, initValues);
```

> [!abstract] 为什么没有给 Summary 单独立状态（必考）
> **为什么没有状态来支持 Summary 组件呢？**
> **因为 Summary 组件的状态，完全可以通过把 Counter 状态数值加在一起得到，没有必要制造冗余数据存储** —— **这也符合 Redux"唯一数据源"的基本原则。**
> **记住，Redux 的 Store 状态设计的一个主要原则：避免冗余的数据。**

**④ Reducer 函数**：

> [!note] 写法
> **和 Flux 应用中每个 Store 注册的回调函数一样，reducer 函数中往往包含以 `action.type` 为判断条件的 if-else 或者 switch 语句。**
> **和 Flux 不同的是，多了一个参数 `state`** —— **在 Flux 的回调函数中，没有这个参数，因为 state 是由 Store 管理的，而不是由 Flux 管理的**。**Redux 中把存储 state 的工作抽取出来交给 Redux 框架本身，让 reducer 只用关心如何更新 state，而不要管 state 怎么存。**
> **使用了三个句点组成的扩展操作符（spread operator）**，**这表示把 state 中所有字段扩展开，后面对 `counterCaption` 值对应的字段会赋上新值**。

```javascript
// 源文件代码块未抽取，按原文描述还原
function reducer(state = initValues, action) {
  const { counterCaption } = action;
  switch (action.type) {
    case ActionTypes.INCREMENT:
      return { ...state, [counterCaption]: state[counterCaption] + 1 };
    case ActionTypes.DECREMENT:
      return { ...state, [counterCaption]: state[counterCaption] - 1 };
    default:
      return state;
  }
}
```

> [!note] 效果
> **像下面这样的代码这样：创造了一个 `newState` 完全复制了 state，通过对 `newState` 的修改避免了对 `state` 的修改。**

> [!warning] 反例（必考，原文标注"注意下面的代码不是正确写法"）
> **和 Flux 很不一样的是，在 reducer 中，绝对不能去修改参数中的 `state`** —— **如果我们直接修改 state 并返回 state**：
> **像上面这样写，似乎更简单直接，但实际上犯了大错**，**因为 reducer 应该是一个纯函数，纯函数不应该产生任何副作用**。

```javascript
// ❌ 错误写法（原文明确标注不是正确写法）
function reducer(state, action) {
  state[action.counterCaption]++;   // 直接修改 state
  return state;                      // 副作用！非纯函数
}
```

**⑤ View（Redux 版）**：

> [!note] 要点
> **ControlPanel 和 Flux 一样，但是 Counter 组件不一样。**
> **① 首先是构造函数** —— **在这个视图文件中我们要引入 Store**，**只不过这次我们引入的 Store 不叫 CounterStore，而是一个唯一的 Redux Store，所以名字就叫 `store`**。
> **通过 `store.getState()` 能够获得 store 上存储的所有状态** —— **不过每个组件往往只需要使用返回状态的一部分数据**。**为了避免重复代码，我们把从 store 获得状态的逻辑放在 `getOwnState` 函数中，这样任何关联 Store 状态的地方都可以重用这个函数。**
> **② 和 Flux 实现的例子一样，仅仅在构造组件时根据 store 来初始化 `this.state` 还不够，要保持 store 上状态和 `this.state` 的同步** —— **在 `componentDidMount` 函数中，我们通过 Store 的 `subscribe` 监听其变化，只要 Store 状态发生变化，就会调用这个组件的 `onChange` 方法**；**在 `componentWillUnmount` 函数中，我们把这个监听注销掉** —— **这个清理动作和 `componentDidMount` 中的动作对应。**
> **③ 除了从 store 同步状态，视图中可能会想要改变 store 中的状态** —— **和 Flux 一样，改变 store 中状态唯一的方法就是派发 action**。**在 render 函数中的 JSX 中需要使用这两种函数**（即 increment / decrement 两个派发函数）。
> **组件的 render 函数所显示的动态内容，要么来自于 props，要么来自于自身状态。**

```jsx
// 源文件代码块未抽取，按原文描述还原
getOwnState() {
  return { count: store.getState()[this.props.caption] };   // 只取树上的一部分
}
constructor(props) {
  super(props);
  this.state = this.getOwnState();                          // ①
}
componentDidMount() {
  store.subscribe(this.onChange);                           // ② 订阅
}
componentWillUnmount() {
  store.unsubscribe(this.onChange);                         // ② 注销（配对）
}
onClickIncrementButton() {
  store.dispatch(Actions.increment(this.props.caption));    // ③ 派发
}
```

**Summary 组件**：

> [!note] 要点
> **Summary 组件的套路和 Counter 组件差不多，唯一值得一提的就是 `getOwnState` 函数的实现。**
> **因为 Store 的状态中只记录了各个 Counter 组件的计数值，所以需要在 `getOwnState` 状态中自己计算出所有计数值总和出来。**

#### 3.2.3 容器组件和展示组件

> [!note] 一个 React 组件在 Redux 下的两个职责
> **在 Redux 框架下，一个 React 组件基本上就是要完成以下两个功能**：
> **① 和 Redux Store 打交道** —— **读取 Store 的状态，用于初始化组件的状态，同时还要监听 Store 的状态改变；当 Store 状态发生变化时，需要更新组件状态，从而驱动组件重新渲染；当需要更新 Store 状态时，就要派发 action 对象；**
> **② 根据当前 props 和 state，渲染出用户界面。**

> [!abstract] 拆分原则
> **让一个组件只专注做一件事** —— **如果发现一个组件做的事情太多了，就可以把这个组件拆分成多个组件，让每个组件依然只专注做一件事。**
> **我们可以考虑拆分，拆分为两个组件，分别承担一个任务，然后把两个组件嵌套起来，完成原本一个组件完成的所有任务。**

| 组件类型 | 位置 | 职责 |
|---|---|---|
| **容器组件（Container Component）** | **外层** | **负责和 Redux Store 打交道** |
| **展示组件（Presentational Component）** | **内层** | **只专心负责渲染界面** |

> [!note] 两个关键判断（必背）
> 1. **让展示组件无状态，是我们拆分的主要目的之一** —— **傻瓜组件只需要根据 props 来渲染结果，不需要 state。**
> 2. **拆分容器组件和展示组件，是设计 React 组件的一种模式，和 Redux 没有直接关系** —— **在 Flux 或者任何一种其他框架下都可以使用这种模式。**

```jsx
// 展示组件：只有一个 render 函数（源文件代码块未抽取，按原文描述还原）
const Counter = (props) => (
  <div>
    <button onClick={props.onIncrement}>+</button>
    <button onClick={props.onDecrement}>-</button>
    <span>{props.caption} count: {props.count}</span>
  </div>
);

// 容器组件：承担所有和 Store 关联的工作
class CounterContainer extends Component {
  render() {
    return <Counter caption={this.props.caption}
                    count={this.state.count}
                    onIncrement={this.onIncrement}
                    onDecrement={this.onDecrement} />;
  }
}
```

> [!note] 原文原话
> **展示组件只有一个 render 函数**；**而 CounterContainer 组件承担了所有的和 Store 关联的工作，它的 render 函数所做的就是渲染组件 Counter 而已，只负责传递必要的 prop。**

#### 3.2.4 组件 Context

> [!warning] 直接导入 Store 的问题
> **虽然 Redux 应用全局就一个 Store，如下的导入方式有问题**：
> **当开发一个独立的组件的时候，都不知道自己这个组件会存在于哪个应用中，当然不可能预先知道定义唯一 Redux Store 的文件位置了** —— **所以，在组件中直接导入 Store 是非常不利于组件复用的。**

> [!note] 正确做法
> **一个应用中，最好只有一个地方需要直接导入 Store** —— **这个位置当然应该是在调用最顶层 React 组件的位置**。**在我们的 ControlPanel 例子中，就是应用的入口文件 `src/index.js` 中**，**其余组件应该避免直接导入 Store。**

**用 props 传递的缺陷**：

> [!warning] 问题
> **不让组件直接导入 Store，那就只能让组件的上层组件把 Store 传递下来了。**
> **首先想到的当然是用 props** —— **毕竟，React 组件就是用 props 来传递父子组件之间的数据的。**
> **不过，这种方法有一个很大的缺陷，就是从上到下，所有的组件都要帮助传递这个 props** —— **设想在一个嵌套多层的组件结构中，只有最里层的组件才需要使用 store，但是为了把 store 从最外层传递到最里层，就要求中间所有的组件都需要增加对这个 store prop 的支持，即使根本不使用它，这无疑很麻烦。**

> [!note] 这正是第 2 章 2.5.4「prop 搬运工」问题的重演 —— **Context 就是为解决它而生的**。

**Context 机制**：

> [!note] 用法
> **React 提供了一个叫 Context 的功能，能够完美地解决这个问题。**
> **首先，上级组件要宣称自己支持 context，并且提供一个函数来返回代表 Context 的对象。**
> **然后，这个上级组件之下的所有子孙组件，只要宣称自己需要这个 context，就可以通过 `this.context` 访问到这个共同的环境对象。**

```mermaid
flowchart TD
    A["顶层组件（宣称支持 context）"] --> B["中间组件 1（不感知）"]
    B --> C["中间组件 2（不感知）"]
    C --> D["最里层组件（宣称需要 context）<br/>this.context.store"]
```

**Context 的风险与使用边界（必背）**：

> [!warning] 谨慎使用
> **Context 这个功能相当于提供了一个全局可以访问的对象** —— **但是全局对象或者说全局变量肯定是我们应该避免的用法**。**只要有一个地方改变了全局对象的值，应用中其他部分就会受影响，那样整个程序的运行结果就完全不可预期了。**
> **所以，单纯来看 React 的这个 Context 功能的话，必须强调这个功能要谨慎使用** —— **只有对那些每个组件都可能使用，但是中间组件又可能不使用的对象才有必要使用 Context，千万不要滥用。**

> [!tip] 为什么 Redux 用 Context 传 Store 是合理的
> **对于 Redux，因为 Redux 的 Store 封装得很好，没有提供直接修改状态的功能** —— **就是说一个组件虽然能够访问全局唯一的 Store，却不可能直接修改 Store 中的状态**，**这样部分克服了作为全局对象的缺点**。
> **而且，一个应用只有一个 Store，这个 Store 是 Context 里唯一需要的东西，并不算滥用** —— **所以，使用 Context 来传递 Store 是一个不错的选择。**

| 判断项 | 结论 |
|---|---|
| Context 的一般评价 | **相当于全局变量，应避免、谨慎使用** |
| Redux Store 能否被直接修改 | **不能**（无 set 接口）→ **部分克服了全局对象的缺点** |
| 是否滥用 | **Context 里只有 Store 一个东西，不算滥用** |
| 结论 | **用 Context 传递 Store 是一个不错的选择** |

#### 3.2.5 React-Redux

> [!note] 入口改造
> **index.js** —— **从 react-redux 库导入 `Provider`。**

##### Connect

> [!note] 形态
> **react-redux 的例子中没有定义 `CounterContainer` 这样命名的容器组件，而是直接导出了一个这样的语句。**
> **`connect` 是 react-redux 提供的一个方法** —— **这个方法接收两个参数 `mapStateToProps` 和 `mapDispatchToProps`** —— **执行结果依然是一个函数，所以才可以在后面又加一个圆括号**，**把 connect 函数执行的结果立刻执行，这一次参数是 Counter 这个展示组件。**

```javascript
export default connect(mapStateToProps, mapDispatchToProps)(Counter);
//                    ①                 ②                  ③
// connect(...) 返回一个函数 → 立刻用 (Counter) 调用它
```

**容器组件的两件事（connect 要干的活）**：

| # | 职责 |
|---|---|
| 1 | **把 Store 上的状态转化为内层傻瓜组件的 prop** |
| 2 | **把内层傻瓜组件中的用户动作转化为派送给 Store 的动作** |

**mapStateToProps**：

> [!note] 命名与实现
> **第一个 `mapStateToProps` 函数该做的事情。**
> **这个函数命名是业界习惯，因为它只是一个模块内的函数，所以实际上叫什么函数都行** —— **如果觉得 `mapStateToProps` 这个函数名太长，也可以叫 `mapState`，也是业界惯常的做法。**

```javascript
// 源文件代码块未抽取，按原文描述还原
function mapStateToProps(state, ownProps) {
  return { count: state[ownProps.caption] };
}
```

**mapDispatchToProps**：

> [!note] 作用
> **把内层展示组件中用户动作转化为派送给 Store 的动作** —— **也就是把内层展示组件暴露出来的函数类型的 prop 关联上 `dispatch` 函数的调用**。
> **每个 prop 代表的回调函数的主要区别就是 dispatch 函数的参数不同**，**这就是 `mapDispatchToProps` 函数做的事情**。
> **这么长的函数名只是习惯问题，`mapDispatchToProps` 也可以叫做 `mapDispatch`。**

```javascript
// 源文件代码块未抽取，按原文描述还原
function mapDispatchToProps(dispatch, ownProps) {
  return {
    onIncrement: () => dispatch(Actions.increment(ownProps.caption)),
    onDecrement: () => dispatch(Actions.decrement(ownProps.caption))
  };
}
```

| 参数 | 别名 | 作用 |
|---|---|---|
| `mapStateToProps` | **`mapState`** | **Store 状态 → 展示组件的 prop** |
| `mapDispatchToProps` | **`mapDispatch`** | **展示组件的用户动作 → 派发给 Store 的动作** |

##### Provider

> [!warning] store 的接口要求（必考）
> **react-redux 要求 store 不光是一个 object，而且是必须包含三个函数的 object，这三个函数分别是**：
> - **`subscribe`**
> - **`dispatch`**
> - **`getState`**

**唯一性检查**：

> [!note] 机制
> **react-redux 定义了 Provider 的 `componentWillReceiveProps` 函数** —— **在 React 组件的生命周期中，`componentWillReceiveProps` 函数在每次重新渲染时都会调用到**。
> **react-redux 在 `componentWillReceiveProps` 函数中会检查这一次渲染时代表 store 的 prop 和上一次的是否一样** —— **如果不一样，就会给出警告**。
> **这样做是为了避免多次渲染用了不同的 Redux Store** —— **每个 Redux 应用只能有一个 Redux Store，在整个 Redux 的生命周期中都应该保持 Store 的唯一性。**

| 检查点 | 行为 |
|---|---|
| 时机 | **Provider 的 `componentWillReceiveProps`（每次重新渲染都调用）** |
| 内容 | **本次 store prop ≠ 上次 store prop** |
| 结果 | **给出警告** |
| 目的 | **保证整个 Redux 生命周期中 Store 的唯一性** |

## 第 4 章 模块化 React 和 Redux 应用

> [!abstract] 本章主线
> 前三章解决了"怎么写"，本章解决"**怎么组织**"。
> 三件必须想清楚的事：**代码文件的组织结构 → 确定模块的边界 → Store 的状态树设计**，再加**开发工具链**。
> 一句话：**`UI = render(state)`** 由 React 负责，**应用状态由 **Redux** 负责** —— 模块化就是让这两边的目录、接口、状态树彼此对齐。

### 4.1 模块化应用要点

> [!note] 职责边界（必背）
> **用 React 和 Redux 来构建前端网页应用，这两者都奉行这样一个公式 `UI = render(state)` 来产生用户界面。**
> **React 才适合于视图层面的东西，但是不能指望靠 React 来管理应用的状态，Redux 才适合担当应用状态的管理工作。**

| 技术 | 职责 |
|---|---|
| **React** | **视图层面** |
| **Redux** | **应用状态的管理** |

> [!tip] 架构出发时要考虑清楚的三件事（必背）
> **从架构出发，当我们开始一个新的应用的时候，有几件事情是一定要考虑清楚的**：
> - **代码文件的组织结构；**
> - **确定模块的边界；**
> - **Store 的状态树设计。**

| # | 事项 | 对应小节 |
|---|---|---|
| 1 | **代码文件的组织结构** | 4.2 |
| 2 | **确定模块的边界** | 4.3 |
| 3 | **Store 的状态树设计** | 4.4 |

### 4.2 代码文件的组织方式

#### 4.2.1 按角色组织

> [!note] 目录划分
> **在 Redux 应用的构建中，文件目录列表如下**：

| 目录 | 内容 |
|---|---|
| **`reducer/`** | **包含所有 Redux 的 reducer** |
| **`actions/`** | **包含所有 action 构造函数** |
| **`components/`** | **包含所有的傻瓜（展示）组件** |
| **`containers/`** | **包含所有的容器组件** |

```
src/
 ├─ reducer/      所有 reducer
 ├─ actions/      所有 action 构造函数
 ├─ components/   所有傻瓜（展示）组件
 └─ containers/   所有容器组件
```

> [!warning] 缺点（必考）
> **"按角色组织"的方法管理 Redux 应用实际上非常不利于应用的扩展。**
> **当你需要对一个功能进行修改，需要在不同目录跳转修改。**

| 组织方式 | 修改一个功能时 |
|---|---|
| 按角色组织 | **要在 reducer / actions / components / containers 多个目录间跳转** ❌ 不利于扩展 |

#### 4.2.2 按功能组织

> [!abstract] 推荐方式（必背）
> **Redux 应用适合于"按功能组织"（Organized by Feature）** —— **也就是把完成同一应用功能的代码放在一个目录下，一个应用功能包含多个角色的代码。**

```
src/
 ├─ todoList/
 │   ├─ index.js        ← 模块接口
 │   ├─ actionTypes.js
 │   ├─ actions.js
 │   ├─ reducer.js
 │   ├─ view/           （组件）
 │   └─ ...
 └─ filter/
     ├─ index.js
     ├─ actions.js
     ├─ reducer.js
     └─ view/
```

> [!note] 例子
> **拿 Todo 应用为例子，这个应用的两个基本功能就是 `TodoList` 和 `Filter`。**

| 组织方式 | 依据 | 评价 |
|---|---|---|
| 按角色 | 按"它是 reducer 还是 component" | **不利于扩展** |
| **按功能** | **按"它属于 TodoList 还是 Filter"** | ✅ **Redux 应用适合** |

> [!warning] 原文笔误标注
> 原文写作 **`OrganziedbyFeature`**（`Organized` 误作 `Organzied`，且缺空格）→ 正确为 **Organized by Feature**。此处显式标注。

### 4.3 模块接口

> [!note] 背景
> **功能模块就是 `todoList` 和 `filter`，这两个功能模块分别用各自的 React 组件、reducer 和 action 定义。**
> **有依赖关系，比如 filter 模块想要使用 todoList 的 action 构造函数和视图** —— 那么我们希望对方如何导入呢？

**❌ 错误写法**：

> [!warning] 反例
> **一种写法是像下面的代码这样**（直接深入对方内部去 import）。
> **这种写法当然能够完成功能，但是却非常不合理** —— **因为这让 filter 模块依赖于 todoList 模块的内部结构，而且直接伸手到 todoList 内部去导入想要的部分。**

```javascript
// ❌ 不合理：直接伸手到对方内部
import { toggleTodo } from '../todoList/actions';
import TodoList from '../todoList/view/TodoList';
```

**✅ 正确写法：index.js 作为模块接口**：

> [!note] 机制
> **我们的 `todoList` 和 `filter` 模块目录下，都有一个 `index.js` 文件** —— **这个文件就是我们的模块接口**。
> **如果 filter 中的组件想要使用 todoList 中的功能，应该导入 todoList 这个目录** —— **因为导入一个目录的时候，默认导入的就是这个目录下的 `index.js` 文件**。
> **`index.js` 文件中导出的内容，就是这个模块想要公开出来的接口。**

```javascript
// todoList/index.js（源文件代码块未抽取，按原文描述还原）
import * as actions from './actions';
import reducer from './reducer';
import view from './view';
export { actions, reducer, view };     // ← 模块公开的接口
```

```javascript
// filter 中使用（源文件代码块未抽取，按原文描述还原）
import { actions, view } from '../todoList';    // ← 只导入目录，不深入内部
```

> [!abstract] actionTypes 不应作为接口导出（必考）
> **通常不会把 `actionTypes` 中内容作为模块的接口之一导出** —— **因为 action 类型只有两个部分依赖，一个是 reducer，一个是 action 构造函数** —— **而且只有当前模块的 reducer 和 action 构造函数才会直接使用 action 类型**。
> **模块之外，不会关心这个模块的 action 类型** —— **如果模块之外要使用这个模块的动作，也只需要直接使用 action 构造函数就行。**

| 内容 | 是否作为模块接口导出 | 理由 |
|---|---|---|
| `actions`（构造函数） | ✅ 导出 | 外部要用模块的**动作** |
| `reducer` | ✅ 导出 | 要挂到 Store 上 |
| `view` | ✅ 导出 | 外部组件可能复用 |
| **`actionTypes`** | ❌ **不导出** | **只有本模块的 reducer 和 action 构造函数依赖**；外部直接用 action 构造函数即可 |

### 4.4 状态树的设计

> [!abstract] 为什么先设计状态树（必背）
> **因为所有的状态都存在 Store 上，Store 的状态树设计，直接决定了要写哪些 reducer，还有 action 怎么写** —— **所以是程序逻辑的源头。**

**状态树设计三原则**：

| # | 原则 |
|---|---|
| **①** | **一个模块控制一个状态节点** |
| **②** | **避免冗余数据** |
| **③** | **树形结构扁平** |

#### 4.4.1 一个状态节点只属于一个模块

> [!warning] 这不是"规则"而是"限制"（必考）
> **这个规则与其说是规则，不如说是 Redux 中模块必须遵守的限制，完全无法无视这个限制。**
> **在 Redux 应用中，Store 上的每个 state 都只能通过 reducer 来更改** —— **而我们每个模块都有机会导出一个自己的 reducer** —— **这个导出的 reducer 只能最多更改 Redux 的状态树上一个节点下的数据**。
> **因为 reducer 之间对状态树上的修改权是互斥的** —— **不可能让两个 reducer 都可以修改同一个状态树上的节点。**

| 要点 | 说明 |
|---|---|
| 修改权 | **互斥** —— 一个节点只能被一个 reducer 改 |
| 后果 | **不可能让两个 reducer 修改同一节点** |
| 强度 | **是限制，完全无法无视** |

> [!note] 例子
> **比如，如果 A 模块的 reducer 负责修改状态树上 `a` 字段下的数据，那么另一个模块 B 的 reducer 就不可能有机会修改 `a` 字段下的数据。**

**"拥有权" = 修改权，不是读取权（必考辨析）**：

> [!warning] 易错点
> **这里所说的"拥有权"指的是"修改权"，而不是"读取权"** ——
> **实际上，Redux Store 上的全部状态，在任何时候，对任何模块都是开放的** —— **通过 `store.getState()` 总能够读取整个状态树的数据** ——
> **但是只能更新自己相关那一部分模块的数据。**

| 权限 | 范围 |
|---|---|
| **读取权** | **任何模块、任何时刻，整个状态树**（`store.getState()`） |
| **修改权** | **只能改自己模块对应的那个节点** |

#### 4.4.2 避免冗余数据（原则 ②）

> [!note] 原则回顾
> 4.4 节列出的三原则之二是 **避免冗余数据**。
> **源文件在 4.4.1 之后直接跳到 4.4.3，`4.4.2` 未包含在语料中**（见文末「未纳入源文件」），此处仅按 4.4 节列出的原则原文照录，**不补写内容**。

> [!note] 该原则在第 3 章已实证
> 3.2.2 中「为什么没有状态来支持 Summary 组件」即此原则的应用：**Summary 的状态可由 Counter 状态相加得到，没有必要制造冗余数据存储**；**Redux 的 Store 状态设计的一个主要原则：避免冗余的数据。**

#### 4.4.3 树形结构扁平

> [!note] 原则（必背）
> **一个树形结构可以有很深的层次** —— **但是我们在设计 Redux Store 的状态树时，要尽量保持树形结构的扁平。**
> **如果树形结构层次很深，往往意味着树形很复杂** —— **一个很复杂的状态树是难以管理的。**

| 状态树 | 评价 |
|---|---|
| **层次很深** | **往往意味着树形很复杂 → 难以管理** ❌ |
| **扁平** | ✅ **推荐** |

### 4.6 开发工具（源文件仅含 4.6.1 - 4.6.3）

> [!warning] 语料编号说明
> 源文件在 4.4 之后**直接跳到 4.6.1**，**4.5 节与 4.6 节标题本身未包含在语料中**。本笔记按原文出现的子编号照录，并补编「4.6 开发工具」作为容器标题。

#### 4.6.1 Chrome 扩展包

| # | 工具 | 功能 |
|---|---|---|
| 1 | **React Devtools** | **可以检视 React 组件的树形结构** |
| 2 | **Redux Devtools** | **可以检视 Redux 数据流**，**可以将 Store 状态跳跃到任何一个历史状态** —— **也就是所谓的"时间旅行"功能** |
| 3 | **React Perf** | **可以发现 React 组件渲染的性能问题** |

> [!note] "时间旅行"的来源
> Redux 的状态是**只读 + 每次产生新对象**，历史状态天然可保留 —— 这就是 Redux Devtools 能**把 Store 状态跳跃到任何一个历史状态**的根本原因（对比：直接原地改 state 的框架做不到）。

#### 4.6.2 redux-immutable-state-invariant 辅助包

> [!note] 要解决的问题
> **每一个 reducer 函数都必须是一个纯函数，不能修改传入的参数 `state` 和 `action`** —— **否则会让应用重新陷入状态不可预料的境地。**

> [!note] 工具机制
> **有一个 `redux-immutable-state-invariant` 包，提供了一个 Redux 的中间件** —— **能够让 Redux 在每次派发动作之后做一个检查**。
> **如果发现某个 reducer 违反了作为一个纯函数的规定擅自修改了参数 state，就会给一个大大的错误警告** —— **从而让开发者意识到自己犯了一个错误，必须要修正。**

| 项目 | 说明 |
|---|---|
| 形态 | **一个 Redux 中间件** |
| 检查时机 | **每次派发动作之后** |
| 检查内容 | **reducer 是否擅自修改了参数 state** |
| 结果 | **给一个大大的错误警告** |

> [!warning] 生产环境不启用（必考）
> **但是在产品环境下，这样的出错提示意义不大** —— **只是徒耗计算资源和增大 JavaScript 代码体积** —— **所以我们通常在产品环境中不启用 `redux-immutable-state-invariant`。**

| 环境 | 是否启用 |
|---|---|
| 开发 | ✅ 启用（帮助发现非纯函数的 reducer） |
| **产品** | ❌ **不启用**（**徒耗计算资源 + 增大代码体积**） |

> [!note] 与 propTypes 的对照
> 这和第 2 章 2.2.1 的 `propTypes` 思路完全一致：**开发期校验、发布期用工具自动去掉**（`babel-react-optimize` / 不启用中间件）。

#### 4.6.3 工具应用

> [!note] 要点
> **首先需要从 Redux 引入多个函数。**
> **为了使用 React Perf 插件，需要添加如下代码。**

```javascript
// 源文件代码块未抽取，按原文描述还原
import { createStore, applyMiddleware, compose } from 'redux';
// React Perf 相关
import Perf from 'react-addons-perf';
window.Perf = Perf;     // 挂载到 window 供 Chrome 扩展访问
```

> [!warning] 原文笔误标注
> 原文第 48 行写作「需要添加如下代码，**代码如下、**」（末尾多了顿号），属行文瑕疵。此处显式标注。

## 第 6 章 React 高级组件

> [!abstract] 本章主线
> 主题只有一个：**高阶组件（HOC）**。
> 三个要点：**① HOC 不是 API，是使用 React 的一种模式**；**② HOC = 接受一个组件、返回一个新组件的函数**；**③ 实现方式分两大类：代理方式 / 继承方式**。
> 存在的意义也只有两条：**重用代码** 与 **无侵入修改现有组件行为**。

> [!warning] 语料不完整（重要，先读）
> 本章语料**仅 1417 字符**，在第 33 行「**操纵 prop**」标题之后**即结束**，**无任何后续正文**。
> 因此 **6.1.1 的「操纵 prop」无内容**，**「访问 ref」「抽取状态」「包装组件」三个场景未纳入**，**6.1.2「继承方式的高阶组件」未纳入**。
> 本笔记**如实标注，不做补写、不做臆测**。

### 6.1 高阶组件

> [!note] 定义（必背）
> 1. **高阶组件（Higher Order Component, HOC）并不是 React 提供的某种 API，而是使用 React 的一种模式** —— **用于增强现有组件的功能。**
> 2. **一个高阶组件就是一个函数** —— **这个函数接受一个组件作为输入，然后返回一个新的组件作为结果**，**而且，返回的新组件拥有了输入组件所不具有的功能。**
> 3. **这里提到的组件指的并不是组件实例，而是一个组件类，也可以是一个无状态组件的函数。**

| 要素 | 说明 |
|---|---|
| 本质 | **一个函数**（**不是 React API**） |
| 输入 | **一个组件**（**组件类** 或 **无状态组件的函数**；**不是组件实例**） |
| 输出 | **一个新的组件** |
| 效果 | **新组件拥有输入组件所不具有的功能** |

> [!note] 记忆锚点
> HOC 与「高阶函数」同构：**函数 → 函数** 的映射。这里把"值"换成了"组件"。

**第一个例子：`removeUserProp`**：

> [!note] 示例说明
> **这样一个高阶组件做的工作非常简单** —— **它有一个参数，名叫 `WrappedComponent`，代表一个组件类**，**这个函数返回一个新的组件，所做的事情和 `WrappedComponent` 一模一样，只是忽略名为 `user` 的 prop。**
> **函数 `removeUserProp` 直接返回了一个 class 的定义，这个 class 名叫 `WrappingComponent`，这个 `WrappingComponent` 继承自 `React.Component`** —— **表明返回的结果依然是一个组件类**。**像上面说过的，高阶组件就是根据一个组件类产生一个新的组件类。**

```jsx
// 源文件代码块未抽取，按原文描述还原
const removeUserProp = (WrappedComponent) => {
  class WrappingComponent extends React.Component {
    render() {
      const { user, ...otherProps } = this.props;   // 见下方第 5 点
      return <WrappedComponent {...otherProps} />;
    }
  }
  return WrappingComponent;
};
```

**解构技巧（必考）**：

> [!note] 机制
> **这是一个利用 ES6 语法的技巧，可以简洁地把一个对象中特定字段过滤掉，结果赋值给一个新的对象。**
> **经过上面的语句，`otherProps` 里面就有 `this.props` 中所有的字段，除了 `user`。**

```javascript
const { user, ...otherProps } = this.props;
// otherProps = this.props 的所有字段，除了 user
```

> [!warning] 原文笔误标注
> 原文第 11 行写作「`otherProps` 里面就有 **this.pmps** 中所有的字段」—— 应为 **`this.props`**（字母 r 误作 m）。此处显式标注。

**使用方式**：

> [!note] 用法
> **假如我们现在不希望某个组件接收到 `user` 的 prop，那么我们就不要直接使用这个组件** —— **而是把这个组件作为参数传递给 `removeUserProp` 函数，然后我们把这个函数的返回结果当做组件来使用**。

```jsx
// 源文件代码块未抽取，按原文描述还原
const NewComponent = removeUserProp(SampleComponent);
// 使用 <NewComponent user="x" ... /> → user 会被忽略
```

> [!note] 效果
> **`NewComponent` 拥有和 `SampleComponent` 完全一样的行为，唯一的区别就是即使传递 `user` 属性给它，它也会当没有 `user` 来处理。**

#### 定义高阶组件的意义（两条，必背）

> [!abstract] 意义一：重用代码
> **首先，重用代码。有时候很多 React 组件都需要公用同样一个逻辑** —— **比如说 react-redux 中容器组件的部分** —— **没有必要让每个组件都实现一遍 `shouldComponentUpdate` 这些生命周期函数**。
> **把这部分逻辑提取出来，利用高阶组件的方式应用出去，就可以减少很多组件的重复代码。**

> [!abstract] 意义二：修改现有 React 组件的行为（无侵入）
> **其次，修改现有 React 组件的行为。**
> **有些现成 React 组件并不是开发者自己开发的，来自于第三方**，**或者，即使是我们自己开发的，但是我们不想去触碰这些组件的内部逻辑** —— **这时候高阶组件有了用武之地**。
> **通过一个独立于原有组件的函数，可以产生新的组件，对原有组件没有任何侵害。**

| 意义 | 场景 | 关键收益 |
|---|---|---|
| **① 重用代码** | 多个组件公用同一逻辑（如容器组件部分、`shouldComponentUpdate`） | **减少重复代码** |
| **② 修改现有组件行为** | 组件来自第三方 / 不想碰其内部逻辑 | **对原有组件没有任何侵害**（无侵入） |

> [!note] 与第 3 章的呼应
> react-redux 的 **`connect`** 就是最典型的 HOC：**`connect(mapStateToProps, mapDispatchToProps)(Counter)`** —— 把「和 Store 打交道」的逻辑**从展示组件中抽走**，正对应意义①。

**两大实现方式**：

> [!note] 分类
> **根据返回的新组件和传入组件参数的关系，高阶组件的实现方式可以分为两大类**：
> - **代理方式的高阶组件；**
> - **继承方式的高阶组件。**

| 方式 | 状态 |
|---|---|
| **代理方式** | ✅ 本章有讲解（6.1.1） |
| **继承方式** | ❌ **未纳入源文件**（语料在此前即结束） |

### 6.1.1 代理方式的高阶组件

> [!note] 定义（必背）
> **上面的 `removeUserProp` 例子就是一个代理方式的高阶组件** —— **特点是返回的新组件类直接继承自 `React.Component` 类**。
> **新组件扮演的角色是传入参数组件的一个"代理"** —— **在新组件的 render 函数中，把被包裹组件渲染出来**，**除了高阶组件自己要做的工作，其余功能全都转手给了被包裹的组件。**

| 特征 | 说明 |
|---|---|
| 继承关系 | **新组件类直接继承自 `React.Component`** |
| 角色 | **被包裹组件的"代理"** |
| render | **把被包裹组件渲染出来** |
| 分工 | **HOC 只做自己的工作，其余全转手给被包裹组件** |

> [!warning] 原文笔误标注
> 原文第 23 行写作「在**新组建**的 render 函数中」—— 应为「**新组件**」（"组"后多一"建"）。此处显式标注。

**简化写法：直接返回纯函数**：

> [!note] 条件与写法
> **如果高阶组件要做的功能不涉及除了 render 之外的生命周期函数，也不需要维护自己的状态** —— **那也可以干脆返回一个纯函数** —— **像上面的 `removeUserProp`，代码可以简写成下面这样**：

```jsx
// 源文件代码块未抽取，按原文描述还原
const removeUserProp = (WrappedComponent) => (props) => {
  const { user, ...otherProps } = props;
  return <WrappedComponent {...otherProps} />;
};
```

| 条件 | 可否返回纯函数 |
|---|---|
| **不涉及 render 之外的生命周期函数** 且 **不需要维护自己的状态** | ✅ **可以返回无状态组件（纯函数）** |
| 需要生命周期 / 自身 state | ❌ 必须返回 class |

**代理方式高阶组件的四个应用场景**（原文列举）：

| # | 场景 | 语料状态 |
|---|---|---|
| 1 | **操纵 prop** | ⚠️ **标题存在，正文缺失** |
| 2 | **访问 ref** | ❌ **未纳入源文件** |
| 3 | **抽取状态** | ❌ **未纳入源文件** |
| 4 | **包装组件** | ❌ **未纳入源文件** |

#### 操纵 prop

> [!warning] 语料缺失（如实标注）
> 源文件在「**操纵 prop**」这个三级标题之后**即结束，没有任何正文内容**（语料第 33 行为 `1、` 后即终止）。
> 本笔记**不补写、不臆测**。
> 依据 6.1 节的 `removeUserProp` 示例，可以明确「操纵 prop」这一场景**确实在本章被举例说明过**（即过滤掉 `user` prop），但**源文件中该小节的讲解文字未被抽取**。

### 6.1.2 继承方式的高阶组件

> [!warning] 未纳入源文件（如实标注）
> 6.1 节明确列出了 HOC 的两大类实现方式：**代理方式** 与 **继承方式**。
> 但**源文件语料在 6.1.1「操纵 prop」处即结束**，**继承方式的高阶组件未包含在源文件中**，本笔记**不做补写**。

---

## 复习检查清单

> [!question] 自测（合上文件能答出来才算过关）
> **第 1 章**
> 1. `create-react-app` 解决什么问题？它替你屏蔽了哪些技术栈（Babel/Webpack/grunt/gulp）？
> 2. `npm start` 实际调用的是哪个命令？
> 3. React 判断一个 JSX 元素是 HTML 元素还是 React 组件的**原则**是什么？
> 4. HTML 里直接写 `onclick` 有哪**三个**问题？JSX 的 `onClick` 分别怎么解决？**事件委托**机制是什么？
> 5. `npm run eject` 做了什么？**为什么"再也回不去了"**？
> 6. jQuery 与 React 思维方式的根本差别？（"如何做" vs "做成什么样"）
> 7. `UI = render(data)` 中，为什么 render 必须是**纯函数**？
> 8. 为什么必须减少 DOM 操作？Virtual DOM 是对什么的抽象？它存在于哪里？
> 9. React 工作方式的两大优点是什么？
>
> **第 2 章**
> 10. prop 和 state 的三条区别？
> 11. `style={{color:'red'}}` 为什么有**两层**花括号？
> 12. 构造函数里**不写 `super(props)`** 会怎样？
> 13. `propTypes` 检查失败会中断渲染吗？**为什么产品环境要去掉它？用什么工具？**
> 14. `defaultProps` 解决什么问题？
> 15. 直接改 `this.state` 与 `setState` 的区别？**"点三次 + 显示 0、点一次 - 跳到 2"** 如何解释？
> 16. 为什么**绝不能**修改 props？（用"多个子组件共享同一个对象"论证）
> 17. 装载过程依次调用哪 6 个函数？**`getInitialState` / `getDefaultProps` 在 ES6 下有效吗？**
> 18. 为什么组件的构造函数常用于**两件事**？
> 19. `render` 返回 `null` / `false` 意味着什么？**render 里能调 setState 吗？**
> 20. 为什么**三个组件的 render 都跑完**才依次调用 `componentDidMount`？
> 21. `componentWillMount` 与 `componentDidMount` 在**服务器端**的表现差异？
> 22. `componentDidMount` 的两个典型用途？
> 23. 更新过程依次调用哪 5 个函数？**`componentWillReceiveProps` 在 `setState` 触发的更新中会调用吗？为什么？**
> 24. 为什么不应在 JSX 里直接写匿名函数给 `onClick`？
> 25. `shouldComponentUpdate` 的默认返回值？Counter 里如何判断 caption / initValue / count 哪个变了要重渲染？
> 26. 生命周期函数中**唯二有返回值**的是哪两个？
> 27. 卸载过程只有哪个函数？它和 `componentDidMount` 什么关系？
> 28. 子组件如何向父组件传数据？`onUpdate(newValue, previousValue)` 的参数约定是什么？
> 29. **state/prop 的两大局限**是什么？「领头羊」方案为什么不行？**Store 是怎么被引入的？**
>
> **第 3 章**
> 30. MVC 三角色职责？**Flux 为什么认为 MVC 有缺陷？**（网状依赖）
> 31. Flux 四部分及其与 MVC 的对应关系？**Action 对应 MVC 的什么？**
> 32. 扩展"请求"时，MVC 与 Flux 分别怎么做？
> 33. action 对象与 DOM 事件的差别？**action 必须有什么字段、什么类型？**
> 34. 为什么 action 类型和 action 构造函数要分两个文件？
> 35. Store 为什么扩展 `EventEmitter.prototype`？`emit` / `on` / `removeListener` 各做什么？**用 removeListener 要注意什么？**
> 36. `waitFor` 解决什么问题？**用 INCREMENT + SummaryStore/CounterStore 的例子完整推演一遍。**
> 37. `dispatchToken` 是什么？
> 38. Dispatcher 会不会帮 Store 筛选 action？这种设计的理由？
> 39. Flux 框架中的 React 组件要实现哪三个功能？
> 40. Flux 最重要的好处是什么？**Store 为什么只有 get 没有 set？**
> 41. **Flux 的三大不足**分别是什么？（Store 依赖 / 服务端渲染 / 逻辑与状态混杂）热加载是什么？
> 42. Redux 的三条基本原则（英文也要会）？
> 43. 为什么 Redux 不需要 Dispatcher？
> 44. reducer 的函数签名？**为什么它必须是纯函数？**直接修改 state 并返回会怎样？
> 45. Flux 的 Store 回调 与 Redux 的 reducer，**参数与职责**差别是什么？
> 46. Redux 版 Actions.js 与 Flux 版 Actions.js 的行为差别？
> 47. `createStore` 的三个参数？
> 48. **Redux Store 状态设计的一个主要原则**是什么？为什么不给 Summary 单独立状态？
> 49. 容器组件与展示组件的分工？**这种模式和 Redux 有直接关系吗？**
> 50. 为什么在组件中直接 import Store 不好？**应用里应该只有哪个文件直接导入 Store？**
> 51. 用 props 传 Store 有什么缺陷？Context 怎么用？**为什么 Context 要谨慎使用？为什么 Redux 用它是合理的？**
> 52. `connect` 的两个参数各做什么？**为什么 `connect(...)()` 后面还要加一个圆括号？**
> 53. react-redux 要求 store 必须包含哪三个函数？
> 54. Provider 如何在 `componentWillReceiveProps` 里保证 Store 唯一性？
>
> **第 4 章**
> 55. 开始一个新应用要**先想清楚哪三件事**？
> 56. 「按角色组织」的四个目录？它的缺点？
> 57. 「按功能组织」是什么？Todo 应用的两个基本功能是什么？
> 58. 模块的 `index.js` 有什么作用？**为什么 `actionTypes` 不该作为模块接口导出？**
> 59. 状态树设计的三个原则？
> 60. 「一个状态节点只属于一个模块」是规则还是限制？**"拥有权"是修改权还是读取权？**
> 61. 为什么状态树要尽量扁平？
> 62. 三个 Chrome 扩展各做什么？**"时间旅行"功能指什么？**
> 63. `redux-immutable-state-invariant` 是什么？**产品环境要不要启用？为什么？**
>
> **第 6 章**
> 64. 高阶组件是 React 的 API 吗？它的输入/输出各是什么？**输入是组件实例吗？**
> 65. `const { user, ...otherProps } = this.props` 这行做了什么？
> 66. 定义高阶组件的两条意义？
> 67. 高阶组件的两大实现方式？
> 68. 代理方式高阶组件的特点？**什么条件下可以返回纯函数而不是 class？**
> 69. 代理方式高阶组件的**四个应用场景**是哪四个？（其中哪几个在本语料中缺失？）

## 相关笔记

- [[React]]
- **JSX**
- **虚拟DOM**
- **React-Redux**
- **Redux**
- **Flux**
- [[MVC]]
- **高阶组件**
- **组件生命周期**
- **容器组件**
- **展示组件**
- **单向数据流**
- **纯函数**
- **EventEmitter**
- **Context**
- [[JavaScript]]
- [[AngularJS]]
- **双向绑定**

## 未纳入源文件

- 本章合集共纳入 **5 个成员文件**：第 1、2、3、4、6 章。**第 5 章未纳入** —— 源文件集合中**不存在第 5 章的语料**，合集中**确实缺第 5 章**，本笔记**不做补写**。
- **各章内部缺失的小节**（语料层面缺失，已如实标注、未补写）：
  - **第 2 章：2.1 节缺失** —— 本章语料从 **2.2 React 组件的数据** 开始。
  - **第 4 章：4.4.2 缺失**（4.4 列出的三原则中「避免冗余数据」无对应小节，源文件从 4.4.1 直接跳到 4.4.3）；**4.5 节与 4.6 节标题本身缺失**（源文件从 4.4.3 直接跳到 4.6.1）。
  - **第 6 章：6.1.1 的「操纵 prop」小节标题存在但正文为空**；**「访问 ref」「抽取状态」「包装组件」三个应用场景未纳入**；**6.1.2「继承方式的高阶组件」未纳入**。
- **已显式标注的原文笔误 / 排版问题**：
  - 第 1 章：`import ... from 'react1;`（应为 `'react'`）、「时间处理器」（应为「事件处理器」）、「nodemodules 录下」、`getlnitialState`（应为 `getInitialState`）。
  - 第 2 章：`isRequried`（应为 `isRequired`）、`this,state`（应为 `this.state`）、**`pmp`**（应为 **prop**，多处）、「渣染」（应为「渲染」）、2.4.1 空编号条目。
  - 第 3 章：`npminstall——saveflu`（应为 `npm install --save flux`）、`preventDefauh`（应为 `preventDefault`）、`ounterStore`（应为 `CounterStore`）、`addChangeListner`（应为 `addChangeListener`）、「和 cm 函数一样」（应为「和 on 函数一样」）。
  - 第 4 章：`OrganziedbyFeature`（应为 `Organized by Feature`）、「代码如下、」多顿号。
  - 第 6 章：`this.pmps`（应为 `this.props`）、「新组建」（应为「新组件」）。
- **语料形态说明**：全部 5 个成员均为 docx 抽取，**原文代码示例多为图片形式未被抽出**；笔记中标注「（源文件代码块未抽取，按原文描述还原）」的代码为依据原文点名标识符与 API 还原的标准写法，**非原文逐字代码**；原文的**命令、文件名、API 名、目录结构、术语**均原样保留。

