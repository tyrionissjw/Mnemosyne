---
title: "30-Flux 模式 · view：View / MenuView / ContentView 源码解读"
source: "b7c4ada71389d3b9.txt; 8cbc2c0fb4cb4a99.txt; 1fc87748462df84b.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1320
---

# 30-Flux 模式 · view：View / MenuView / ContentView 源码解读

> [!abstract] 主线
> `view` 包是 **Flux** 单向数据流的**两端**：**起点**（用户操作 → 派发 Action）和**终点**（Store 变更 → 重新渲染）。
> 三个文件的分工：
>
> - `View` —— **视图接口**，只有两个方法：`storeChanged(Store)`（被 Store 通知）和 `render()`（画自己）
> - `MenuView` —— **具体视图**：既是"菜单渲染器"，又是**事件源头**（`itemClicked` → `Dispatcher.menuItemSelected`）
> - `ContentView` —— **具体视图**：只负责渲染主内容区，是纯粹的"终点"
>
> 一句话：**View 自己不改数据——它只"发事件"和"被通知后重画"。**

> [!tip] 定位
> 本包属于 `com.iluwatar.flux.view`，与 **30-Flux模式-dispatcher**、**30-Flux模式-action**、**30-Flux模式-store**、**30-Flux模式-app** 构成完整 Flux 示例。
> 这里的 `storeChanged` 回调机制，本质是[[观察者模式]]在 Flux 中的落地。

## 文件清单与角色映射

| 文件 | 类/接口 | 角色 | 关键成员 |
| --- | --- | --- | --- |
| `View.java` | `interface View` | **抽象视图**（观察者） | `storeChanged(Store)`、`render()` |
| `MenuView.java` | `class MenuView implements View` | **具体视图 · 菜单**（兼事件源） | `selected` 字段、`itemClicked()` |
| `ContentView.java` | `class ContentView implements View` | **具体视图 · 内容区** | `content` 字段 |

**两个视图在数据流中的位置：**

```
[MenuView] 用户点击 ──itemClicked()──> Dispatcher.menuItemSelected(item)   ← 流的起点
                                              │
                                        （Action → Store）
                                              │
                              Store 通知已注册的 View
                                    │                 │
                          storeChanged()       storeChanged()
                                    ▼                 ▼
                             [MenuView]          [ContentView]               ← 流的终点
                              render()             render()
```

---

## View.java

```java
package com.iluwatar.flux.view;

import com.iluwatar.flux.store.Store;

/**
 * 
 * Views define the representation of data.
 *
 */
public interface View {

	public void storeChanged(Store store);

	public void render();
}
```

### 要点解读

**职责**：视图的抽象（注释原文：*Views define the representation of data.* —— **视图定义数据的呈现方式**）。

| 方法 | 参数 | 作用 |
| --- | --- | --- |
| `storeChanged(Store store)` | `Store` | **回调钩子**：Store 状态变化后通知视图；参数是**变化的那个 Store**，视图从中取新数据 |
| `render()` | 无参 | 把当前状态**画出来** |

> [!note] 为什么 `storeChanged` 要带一个 `Store` 参数？
> 因为一个 View 可能**同时关注多个 Store**。带上参数，视图就能自己判断"变的是哪一个"、从而决定要不要重新取数据。
> 本例的两个视图都只关心一个 Store，所以拿到参数后**直接向下转型**取数据（见下文）。

> [!warning] 这里没有"注册"方法
> 接口里只有**被通知**和**渲染**两个方法，**没有 `registerTo(Store)`**——注册动作由外部（**30-Flux模式-app**）完成。
> 也就是说：**View 是被动的观察者，谁把它注册进 Store 由客户端决定。**

> [!tip] 顺序约定
> 两个方法的典型调用顺序是**先 `storeChanged`（取新数据）→ 后 `render()`（重画）**。本组两个实现类都在 `storeChanged` 内部最后一行调 `render()`，印证了这个约定。

---

## MenuView.java

```java
package com.iluwatar.flux.view;

import com.iluwatar.flux.action.MenuItem;
import com.iluwatar.flux.dispatcher.Dispatcher;
import com.iluwatar.flux.store.MenuStore;
import com.iluwatar.flux.store.Store;

/**
 * 
 * MenuView is a concrete view.
 *
 */
public class MenuView implements View {

	private MenuItem selected = MenuItem.HOME;
	
	@Override
	public void storeChanged(Store store) {
		MenuStore menuStore = (MenuStore) store;
		selected = menuStore.getSelected();
		render();
	}

	@Override
	public void render() {
		for (MenuItem item: MenuItem.values()) {
			if (selected.equals(item)) {
				System.out.println(String.format("* %s", item.toString()));
			} else {
				System.out.println(item.toString());
			}
		}
	}
	
	public void itemClicked(MenuItem item) {
		Dispatcher.getInstance().menuItemSelected(item);
	}
}
```

### 要点解读

**职责**：菜单视图——**渲染菜单列表**，并作为**用户点击的入口**。

| 成员 | 作用 |
| --- | --- |
| `private MenuItem selected = MenuItem.HOME;` | 当前选中项，**初始值 `HOME`** |
| `storeChanged(Store)` | 收到通知 → **向下转型为 `MenuStore`** → 取 `getSelected()` → `render()` |
| `render()` | 遍历**所有** `MenuItem.values()`，选中的那项前加 `* ` |
| `itemClicked(MenuItem)` | **事件入口**：把点击交给 `Dispatcher` |

**四个关键点：**

1. **向下转型 `(MenuStore) store`**
   接口方法给的是抽象 `Store`，视图**知道**自己关心的是 `MenuStore`，所以强转后调 `getSelected()`。
   这是本实现**最脆弱的一环**：如果传进来的是 `ContentStore`，会抛 `ClassCastException`。

2. **`render()` 遍历整个枚举 + 打星号**
   `MenuItem.values()` 返回枚举的全部取值；选中项用 `String.format("* %s", ...)` 输出为 `* HOME` 形式，**未选中项原样输出**。
   这就是"菜单高亮"的最小实现。

3. **`itemClicked` 是整条数据流的起点**
   ```java
   Dispatcher.getInstance().menuItemSelected(item);
   ```
   - 通过**单例** `Dispatcher.getInstance()` 拿到全局 dispatcher
   - View **不直接改 Store**，只把"用户点了什么"告诉 Dispatcher——**严格遵守单向数据流**
   - 后续会派发 `MenuAction(item)` 和对应的 `ContentAction`（详见 **30-Flux模式-dispatcher**）

4. **`selected` 是视图自己的一份缓存状态**
   它从 Store 拉取后**存了一份在本地**。这也是 Flux 实现里常见做法：视图持有渲染所需的最小状态副本。

> [!warning] 易错点：View 有两个"入口"，别混淆
> | 方法 | 谁调用 | 方向 |
> | --- | --- | --- |
> | `itemClicked(item)` | **用户/App** 调用 | View → Dispatcher（**出**） |
> | `storeChanged(store)` | **Store** 调用 | Store → View（**入**） |
>
> 记住：**出用 Dispatcher，入靠 storeChanged。** 二者合起来就是 Flux 闭环。

> [!question] 自测
> `MenuView` 初始 `selected = MenuItem.HOME`，但界面上要显示 `*` 在 HOME 前面，必须发生什么？
> → 必须**先有一次 `storeChanged`**（或至少一次 `render()`）。因为 `render()` 只在 `storeChanged` 里被调用（以及外部显式调用时）。**未触发通知前不会自动打印。**

---

## ContentView.java

```java
package com.iluwatar.flux.view;

import com.iluwatar.flux.action.Content;
import com.iluwatar.flux.store.ContentStore;
import com.iluwatar.flux.store.Store;

/**
 * 
 * ContentView is a concrete view.
 *
 */
public class ContentView implements View {

	private Content content = Content.PRODUCTS;

	@Override
	public void storeChanged(Store store) {
		ContentStore contentStore = (ContentStore) store;
		content = contentStore.getContent();
		render();
	}

	@Override
	public void render() {
		System.out.println(content.toString());
	}
}
```

### 要点解读

**职责**：内容区视图——**只负责显示当前主内容**，是纯粹的"终点视图"。

| 成员 | 作用 |
| --- | --- |
| `private Content content = Content.PRODUCTS;` | 当前显示的内容，**初值 `PRODUCTS`** |
| `storeChanged(Store)` | 强转为 `ContentStore` → `getContent()` → `render()` |
| `render()` | 一行 `println(content.toString())` |

> [!note] 与 `MenuView` 的结构对比（高度对称）
> | | `MenuView` | `ContentView` |
> | --- | --- | --- |
> | 状态字段 | `MenuItem selected` | `Content content` |
> | 初始值 | `MenuItem.HOME` | `Content.PRODUCTS` |
> | 关注的 Store | `MenuStore` | `ContentStore` |
> | 取值方法 | `getSelected()` | `getContent()` |
> | `render()` 复杂度 | 遍历枚举 + 打星号 | 单行打印 |
> | 是否发事件 | **是**（`itemClicked`） | **否** |
>
> **结论**：两个视图**结构完全同构**，差异只在"要不要接收用户输入"。
> 这正体现了 Flux 里 View 的两种典型形态：**带交互的（菜单/按钮）** 与 **纯展示的（内容区）**。

> [!warning] `ContentView` 同样存在向下转型风险
> `ContentStore contentStore = (ContentStore) store;`
> 若被 `MenuStore` 通知（注册到了不相关的 Store），会抛 `ClassCastException`。
> **实际运行中不会发生**，因为注册关系由 App 正确建立——但这依赖"**注册到正确的 Store**"这一约定，编译器不保证。

> [!tip] 为什么两个视图的 `storeChanged` 都会被触发，却不会互相串味？
> 因为 **Dispatcher 广播 Action 给所有 Store，但 Store 只通知注册在自己身上的 View**。
> `MenuView` 注册在 `MenuStore`、`ContentView` 注册在 `ContentStore`，所以各自只会收到自己那个 Store 的通知。详见 **30-Flux模式-store**。

---

## 两个视图的渲染输出示例

`MenuView.render()` 在 `selected = COMPANY` 时的输出形如：

```
HOME
PRODUCTS
* COMPANY
```

`ContentView.render()` 的输出形如：

```
COMPANY
```

> [!info] 完整闭环回顾
> ```
> MenuView.itemClicked(COMPANY)
>   → Dispatcher.menuItemSelected(COMPANY)
>        → MenuAction(COMPANY)      → MenuStore     → MenuView.storeChanged   → "… * COMPANY"
>        → ContentAction(COMPANY)   → ContentStore  → ContentView.storeChanged → "COMPANY"
> ```
> **一次点击，触达两个 Store、刷新两个 View**——这正是 Flux "单向数据流 + 广播"的效果。

## 复习检查清单

1. `View` 接口的注释原文是怎么定义视图的？
2. `View` 接口有哪两个方法？各自的参数和作用？
3. 为什么 `storeChanged` 要带 `Store` 参数？
4. `View` 接口里有没有"注册到 Store"的方法？注册由谁负责？
5. `storeChanged` 与 `render()` 的典型调用顺序是什么？
6. `MenuView` 的状态字段叫什么？初值是什么？
7. `MenuView.storeChanged` 中做了向下转型，转成哪个类？调用哪个取值方法？
8. 向下转型可能抛出什么异常？什么情况下会触发？
9. `MenuView.render()` 如何标记选中项？
10. `MenuView.render()` 遍历的是什么（`values()` 是谁的方法）？
11. `itemClicked` 内部调用了什么？通过什么方式拿到 Dispatcher？
12. `itemClicked` 有没有直接修改 Store？为什么这样设计？
13. `ContentView` 的状态字段叫什么？初值是什么？
14. `ContentView` 关注哪个 Store？调用哪个取值方法？
15. 对比 `MenuView` 与 `ContentView`：两者结构上的同构点有哪些？
16. 两者最本质的差异是什么（一个有一个没有的能力）？
17. 为什么两个视图不会互相收到对方 Store 的通知？
18. 在 Flux 数据流中，View 处于哪两端？
19. 一次 `itemClicked(COMPANY)` 最终会导致哪两个 View 刷新？
20. 本包中的 `storeChanged` 机制，本质是哪个 GoF 模式的落地？

## 相关笔记

- [[设计模式]]
- **Flux**
- **30-Flux模式-dispatcher**
- **30-Flux模式-action**
- **30-Flux模式-store**
- **30-Flux模式-app**
- [[观察者模式]]
- [[MVC]]
- **前端架构**
- **Java基础**
