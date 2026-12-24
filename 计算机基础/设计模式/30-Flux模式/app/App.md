---
title: "30-Flux 模式 · app：App.java 源码解读（装配与启动）"
source: "e1da13669c32888e.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2233
---

# 30-Flux 模式 · app：App.java 源码解读（装配与启动）

> [!abstract] 主线
> `App` 是整个 Flux 示例的**装配层（wiring）与启动入口**，两段注释给出定义：
> **Flux 是 Facebook 用于架构客户端 Web 应用的设计模式。Flux 避免使用 MVC，以支持单向的数据流。**
> 当用户与 React View 交互时，View 通过**中心 dispatcher** 传播 action 到各个 store，store 存储应用的数据和业务逻辑，并**更新所有受影响的 view**。
>
> `main` 方法只做了三件事：**①装配（注册 Store 到 Dispatcher、注册 View 到 Store）→ ②首次渲染 → ③模拟一次用户点击**。
>
> 一句话：**其他包定义了零件，`App` 负责把它们接成一条能跑的单向数据流。**

> [!tip] 定位
> 本文件属于 `com.iluwatar.flux.app`，是 Flux 示例的**总装图**。
> 读懂 `main` 这十几行，就能把 **30-Flux模式-dispatcher**、**30-Flux模式-action**、**30-Flux模式-store**、**30-Flux模式-view** 全部串起来。相关：**Flux**、[[MVC]]、[[React]]、**前端架构**。

---

## App.java

```java
package com.iluwatar.flux.app;

import com.iluwatar.flux.action.MenuItem;
import com.iluwatar.flux.dispatcher.Dispatcher;
import com.iluwatar.flux.store.ContentStore;
import com.iluwatar.flux.store.MenuStore;
import com.iluwatar.flux.view.ContentView;
import com.iluwatar.flux.view.MenuView;

/**
 * 
 * Flux is the application architecture that Facebook uses for building client-side web 
 * applications. Flux eschews MVC in favor of a unidirectional data flow. When a user interacts with 
 * a React view, the view propagates an action through a central dispatcher, to the various stores that 
 * hold the application's data and business logic, which updates all of the views that are affected.  
 * <p>
 * This example has two views: menu and content. They represent typical main menu and content area of
 * a web page. When menu item is clicked it triggers events through the dispatcher. The events are
 * received and handled by the stores updating their data as needed. The stores then notify the views
 * that they should rerender themselves.
 * <p>
 * http://facebook.github.io/flux/docs/overview.html
 *
 */
 
/*
	1、Facebook用于架构客户端 web应用的设计模式。Flux避免使用MVC以支持单向的数据流。当一个用户与React
	View交互时，这个view可以传播一些动作(action)通过一个中心的dispatcher到不同的store中，这些store存储
	应用的数据和业务逻辑，它们可以更新受影响的所有view
	2、这个例子包含两个view：menu和conent。当menu被点击后，它通过dispatch触发一些事件，这些事件会被
	store使用用于更新数据，store然后更新视图，视图自己重新渲染。
*/
public class App {
	
	/**
	 * Program entry point
	 * @param args command line args
	 */
    public static void main( String[] args ) {
    	
    	// initialize and wire the system
    	MenuStore menuStore = new MenuStore();
    	Dispatcher.getInstance().registerStore(menuStore);
    	ContentStore contentStore = new ContentStore();
    	Dispatcher.getInstance().registerStore(contentStore);
    	MenuView menuView = new MenuView();
    	menuStore.registerView(menuView);
    	ContentView contentView = new ContentView();
    	contentStore.registerView(contentView);
    	
    	// render initial view
    	menuView.render();
    	contentView.render();
    	
    	// user clicks another menu item
    	// this triggers action dispatching and eventually causes views to render with new content
    	menuView.itemClicked(MenuItem.COMPANY);
    }
}
```

---

## 要点解读

### 1）类的两段注释：Flux 的官方定义

**英文 Javadoc（第一段）拆解：**

| 原文要点 | 含义 |
| --- | --- |
| Flux is the application architecture that **Facebook** uses for building **client-side web applications** | 出处与定位：Facebook 的客户端 Web 应用架构 |
| **Flux eschews MVC in favor of a unidirectional data flow** | 🔑 **Flux 避开（eschews）MVC，转而采用单向数据流** |
| When a user interacts with a **React view**, the view **propagates an action through a central dispatcher** | 用户操作 → View → 通过**中心 dispatcher** 传播 action |
| to the various **stores** that hold the application's **data and business logic** | 目的地：**store**（持有**数据与业务逻辑**） |
| which **updates all of the views that are affected** | 最终**更新所有受影响的 view** |
| `http://facebook.github.io/flux/docs/overview.html` | 官方资料链接 |

**中文注释（第二段）两条：**

| 编号 | 原文要点 | 解读 |
| --- | --- | --- |
| ① | Facebook 用于架构客户端 Web 应用的**设计模式**；**Flux 避免使用 MVC 以支持单向的数据流**；用户与 **React View** 交互时，view 传播 **action** 通过**中心 dispatcher** 到不同 **store**，store 存储**数据和业务逻辑**，可**更新受影响的所有 view** | 与英文 Javadoc 一致，是其中译 |
| ② | 这个例子包含**两个 view：menu 和 conent**；当 **menu 被点击**后，通过 **dispatch 触发一些事件**，事件被 **store 使用以更新数据**，store 然后**更新视图，视图自己重新渲染** | 说明本示例的具体构成与流程 |

> [!warning] 原文笔误：`conent`
> 中文注释 ② 中写的是 **"menu 和 conent"**，应为 **content**。
> 这是**原文的拼写笔误**，本笔记**原样保留、不作修正**，阅读时请按 `content` 理解。

> [!note] 本例中"React view"去哪了？
> Javadoc 提到的是 React，但**本示例是纯 Java 控制台程序**：`MenuView.render()` / `ContentView.render()` 用 `System.out.println` **模拟**了 React 组件的渲染。
> **机制一致（单向数据流），载体不同（println 代替 DOM）**——这是理解本示例的关键前提。

> [!abstract] 记住这句定义句
> ***Flux eschews MVC in favor of a unidirectional data flow.***
> （**Flux 刻意避开 MVC，取而代之的是单向数据流。**）
> `eschew` = 刻意回避、摈弃。这句话是 Flux 与 [[MVC]] 最本质的分界线，几乎必考。

### 2）`main` 方法的三阶段

#### 阶段一：装配系统（`// initialize and wire the system`）

```java
MenuStore menuStore = new MenuStore();                       // ① 建菜单 Store
Dispatcher.getInstance().registerStore(menuStore);           // ② 注册到 Dispatcher
ContentStore contentStore = new ContentStore();              // ③ 建内容 Store
Dispatcher.getInstance().registerStore(contentStore);        // ④ 注册到 Dispatcher
MenuView menuView = new MenuView();                          // ⑤ 建菜单 View
menuStore.registerView(menuView);                            // ⑥ 注册到 MenuStore
ContentView contentView = new ContentView();                 // ⑦ 建内容 View
contentStore.registerView(contentView);                      // ⑧ 注册到 ContentStore
```

**装配关系表（本例的"接线图"）：**

| 步骤 | 谁被注册 | 注册到谁 | 建立的关系 |
| --- | --- | --- | --- |
| ② | `menuStore` | `Dispatcher` | Dispatcher 能广播 Action 给 MenuStore |
| ④ | `contentStore` | `Dispatcher` | Dispatcher 能广播 Action 给 ContentStore |
| ⑥ | `menuView` | `menuStore` | MenuStore 变更后**只**通知 MenuView |
| ⑧ | `contentView` | `contentStore` | ContentStore 变更后**只**通知 ContentView |

> [!note] 两套注册，缺一不可
> | 注册表 | 持有方 | 元素 | 方法 |
> | --- | --- | --- | --- |
> | `List<Store>` | `Dispatcher` | `menuStore`、`contentStore` | `registerStore` |
> | `List<View>` | 每个 `Store` | `MenuStore`→`menuView`；`ContentStore`→`contentView` | `registerView` |
>
> - **少了 `registerStore`** → Action 广播不到 Store，点击毫无反应
> - **少了 `registerView`** → Store 变了但没人通知，画面永远不刷新
>
> 这也解释了 **30-Flux模式-store** 中提出的疑问：**为什么 Store 之间不会"串味"**？——因为 **`menuView` 只注册在 `menuStore` 上**，它根本不在 `contentStore` 的通知列表里。

> [!warning] `registerView` 是**实例方法**，`registerStore` 是**单例上的方法**
> ```java
> Dispatcher.getInstance().registerStore(menuStore);   // 单例 → 全局唯一 dispatcher
> menuStore.registerView(menuView);                    // 实例 → 各自的 store
> ```
> 注意 `Dispatcher` 必须通过 **`getInstance()`** 访问（构造器是 `private`），而 Store 是**直接 `new` 出来的普通对象**。

#### 阶段二：首次渲染（`// render initial view`）

```java
menuView.render();      // 渲染菜单
contentView.render();   // 渲染内容区
```

> [!note] 为什么这里直接调 `render()`，而不是靠 `storeChanged`？
> 因为**此时还没有任何 Action 发生**，Store 不会触发通知。
> 首次画面必须由**装配者显式调用 `render()`** 来画出来。
> 而两个 View 的字段初值（`MenuView.selected = HOME`、`ContentView.content = PRODUCTS`）与对应 Store 的初值**恰好一致**，所以首次渲染出来的画面与 Store 的真实状态是**吻合的**。

**预期输出（依据源码推导）：**

```
* Home                                                          ← menuView.render()：HOME 被选中，加 *
Products                                                        ← menuView.render()：遍历 MenuItem.values()
Company                                                         ← menuView.render()
Products - This page lists the company's products.              ← contentView.render()
```

#### 阶段三：模拟用户点击（`// user clicks another menu item`）

```java
menuView.itemClicked(MenuItem.COMPANY);
```

注释原文：*"this triggers action dispatching and eventually causes views to render with new content"*
（这会触发 action 派发，最终导致各 view 以新内容重新渲染。）

**这一行引发的完整连锁反应：**

```
menuView.itemClicked(MenuItem.COMPANY)
   │
   ▼
Dispatcher.menuItemSelected(COMPANY)
   │
   ├─① dispatchAction(new MenuAction(COMPANY))          type = MENU_ITEM_SELECTED
   │      ├─ MenuStore.onAction     ✅ 认领 → selected = COMPANY → notifyChange()
   │      │                                        └─► menuView.storeChanged → render()
   │      └─ ContentStore.onAction  ❌ 忽略（类型不匹配）
   │
   └─② dispatchAction(new ContentAction(Content.COMPANY))  type = CONTENT_CHANGED
          ├─ MenuStore.onAction     ❌ 忽略（类型不匹配）
          └─ ContentStore.onAction  ✅ 认领 → content = COMPANY → notifyChange()
                                                    └─► contentView.storeChanged → render()
```

**预期输出（依据源码推导）：**

```
Home                                                            ← 菜单重绘：COMPANY 被选中
Products                                                        ←
* Company                                                       ←
Company - This page displays information about the company.     ← 内容区重绘
```

> [!info] 完整运行输出（8 行，依据源码推导，非实际执行结果）
> ```
> * Home
> Products
> Company
> Products - This page lists the company's products.
> Home
> Products
> * Company
> Company - This page displays information about the company.
> ```
> 前 4 行是**首次渲染**，后 4 行是**点击 COMPANY 后的重绘**。
> 注意菜单从 `* Home` 变成了 `* Company`——**这正是单向数据流跑通的证据**。

> [!warning] 关于输出的说明
> 以上输出是**根据 `MenuView.render()`、`ContentView.render()`、`Dispatcher.menuItemSelected` 的源码逻辑推导**的结果。
> 具体依据：`MenuItem.toString()` 返回 `Home/Products/Company`（见 **30-Flux模式-action**）；`Content.toString()` 返回整句描述。
> **本笔记未实际运行程序**，推导结果与源码逻辑一致。

### 3）`main` 方法的 Javadoc

```java
/**
 * Program entry point
 * @param args command line args
 */
```

| 标签 | 内容 |
| --- | --- |
| 描述 | *Program entry point*（程序入口点） |
| `@param` | `args` —— *command line args*（命令行参数，本例未使用） |

> [!question] 自测
> 若把装配顺序改成"先 `registerView`、后 `registerStore`"，程序还能正常工作吗？
> → **能**。这两类注册**互不依赖**（注册的是不同的表），顺序颠倒不影响结果。
> 只有**"在 `itemClicked` 之前完成全部装配"**这一条是必须满足的——否则点击时某些 Store/View 还没接上。

---

## Flux 单向数据流：完整闭环（本文件给出的全景）

```
        ┌─────────────────────────────────────────────────────────┐
        │                                                         │
        ▼                                                         │
   [MenuView] ──itemClicked(COMPANY)──> [Dispatcher]              │
        ▲                                    │                    │
        │                                    │ 广播 Action        │
        │                          ┌─────────┴─────────┐          │
        │                          ▼                   ▼          │
        │                    [MenuStore]         [ContentStore]   │
        │                          │                   │          │
        └── storeChanged ──────────┘                   │          │
                                                       │          │
   [ContentView] <──────────── storeChanged ───────────┘          │
                                                                  │
        （数据永远按 View → Action → Dispatcher → Store → View 流动）
```

> [!abstract] Flux vs MVC：一句话辨析
> | | MVC | Flux |
> | --- | --- | --- |
> | 数据流 | **双向/网状**（Model ↔ View，Controller 居中） | **单向**（View → Action → Dispatcher → Store → View） |
> | Model 与 View | **可以互相引用、互相修改** | **View 绝不直接改 Store** |
> | 中心 | Controller | **Dispatcher**（单例） |
> | 状态存放 | 散落在多个 Model | **集中在 Store**（唯一真相来源） |
> | Flux 的态度 | **eschews（刻意避开）** | —— |
>
> 这正是注释里那句 **"Flux eschews MVC in favor of a unidirectional data flow"** 的含义。

> [!tip] 从 `App` 学到的通用经验：装配与零件分离
> `App` **只包含装配代码**，不包含任何业务逻辑：
> - 业务逻辑在 `Store`（`onAction`）
> - 渲染逻辑在 `View`（`render`）
> - 派发逻辑在 `Dispatcher`
> - 事件定义在 `action` 包
>
> **好处**：想改交互规则，改 Store；想换 UI，改 View；**都不用碰 `App`**。
> 这就是**依赖注入 / 组合根（Composition Root）**思想在架构层面的体现——所有 `new` 和注册表建立**集中在一个地方**。

> [!warning] 本例的局限（客观记录，不属批评）
> 1. **只有一次点击**：`main` 末尾只模拟了 `MenuItem.COMPANY` 一次交互，没有演示 `HOME`/`PRODUCTS` 的分支。
> 2. **无真实 UI**：用 `println` 代替 React 渲染。
> 3. **无异步**：全部同步执行，真实 Flux 中 Store 更新与网络请求常常是异步的。
> 4. **`MenuItem` 的 `HOME`/`PRODUCTS` 分支未被触发**：点它们会走 dispatcher 的 fall-through 分支得到 `Content.PRODUCTS`（详见 **30-Flux模式-dispatcher**），本例未演示。

## 复习检查清单

1. 英文 Javadoc 中那句定义 Flux 与 MVC 关系的原话是什么？`eschews` 是什么意思？
2. Flux 是哪家公司、用于什么场景的架构？
3. 用户与 React View 交互后，action 经过什么到达哪里？
4. Store 中存放的是什么（两样东西）？
5. 谁负责更新受影响的 view？
6. 中文注释 ② 说本例包含哪两个 view？
7. 注释中的拼写笔误是哪个词？笔记如何处理？
8. 本例是 React 程序吗？View 的渲染实际用什么实现？
9. `main` 的三个阶段分别是什么？
10. 装配阶段一共做了几次注册？分别是什么？
11. `registerStore` 与 `registerView` 分别由谁提供？
12. 为什么必须通过 `Dispatcher.getInstance()` 而不是 `new Dispatcher()`？
13. 少了 `registerStore` 会怎样？少了 `registerView` 会怎样？
14. 为什么 MenuView 不会收到 ContentStore 的通知？
15. 首次渲染为什么必须显式调用 `render()`？
16. `MenuView` 与 `ContentView` 的字段初值分别是什么？与对应 Store 是否一致？
17. 首次渲染的 4 行输出是什么？
18. `itemClicked(MenuItem.COMPANY)` 一共触发了几个 Action？
19. 两个 Action 的类型与载荷分别是什么？
20. 点击后 MenuStore 与 ContentStore 各自认领了哪个 Action、忽略了哪个？
21. 点击后重绘的 4 行输出是什么？
22. 完整的 8 行输出是什么？哪些是首次渲染、哪些是重绘？
23. 装配顺序颠倒（`registerView` 在前）会影响结果吗？什么是必须满足的？
24. `main` 的 Javadoc 写了什么？`@param args` 是什么？
25. Flux 与 MVC 在数据流方向、Model/View 关系、中心、状态存放四方面的差异？
26. 本例有哪四点局限？

## 相关笔记

- [[设计模式]]
- **Flux**
- **30-Flux模式-dispatcher**
- **30-Flux模式-action**
- **30-Flux模式-store**
- **30-Flux模式-view**
- [[MVC]]
- [[React]]
- **前端架构**
- [[观察者模式]]
- [[单例模式]]
- **Java基础**
