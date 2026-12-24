---
title: "30-Flux 模式 · store：Store / MenuStore / ContentStore 源码解读"
source: "532b39ad9782c29a.txt; 840fd01418ed0087.txt; abcf894d9ac1596a.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1480
---

# 30-Flux 模式 · store：Store / MenuStore / ContentStore 源码解读

> [!abstract] 主线
> `store` 包是 **Flux** 的**状态中心**。`Store` 的类注释一句话定性：***Store is a data model.***（**Store 就是数据模型。**）
> 三个文件的分工：
> - `Store`（抽象基类）—— 维护 **View 注册表**，提供 `registerView()` 与 `notifyChange()`，把 `onAction()` 留给子类
> - `MenuStore` —— 存"当前选中的菜单项"，只认领 `MENU_ITEM_SELECTED`
> - `ContentStore` —— 存"当前显示的内容"，只认领 `CONTENT_CHANGED`
>
> 一句话：**Store 做三件事——①被 Dispatcher 广播时按 `ActionType` 认领；②更新自己的状态；③`notifyChange()` 通知所有已注册的 View。**

> [!tip] 定位
> 本包属于 `com.iluwatar.flux.store`，是单向数据流 `View → Action → Dispatcher → Store → View` 中的**第四环**，也是**状态的唯一持有者**。
> 相关：**30-Flux模式-dispatcher**、**30-Flux模式-action**、**30-Flux模式-view**、**30-Flux模式-app**。
> 这里的 `registerView` + `notifyChange` 就是[[观察者模式]]的标准落地（Store = 被观察者/Subject，View = 观察者）。

## 文件清单与角色映射

| 文件 | 类 | 角色 | 状态字段 | 认领的 ActionType |
| --- | --- | --- | --- | --- |
| `Store.java` | `abstract Store` | **抽象 Store**（数据模型基类 + 被观察者） | `List<View> views` | ——（抽象） |
| `MenuStore.java` | `MenuStore extends Store` | **具体 Store · 菜单** | `MenuItem selected` | `MENU_ITEM_SELECTED` |
| `ContentStore.java` | `ContentStore extends Store` | **具体 Store · 内容** | `Content content` | `CONTENT_CHANGED` |

**Store 在数据流中的位置：**

```
Dispatcher.dispatchAction(action)   ← 广播给所有 Store（不挑人）
        │
        ├─► MenuStore.onAction(action)
        │      if type == MENU_ITEM_SELECTED ?  ✅ 认领 : ❌ 忽略
        │          ├─ 更新 selected
        │          └─ notifyChange() → 通知已注册的 MenuView
        │
        └─► ContentStore.onAction(action)
               if type == CONTENT_CHANGED ?  ✅ 认领 : ❌ 忽略
                   ├─ 更新 content
                   └─ notifyChange() → 通知已注册的 ContentView
```

---

## Store.java

```java
package com.iluwatar.flux.store;

import java.util.LinkedList;
import java.util.List;

import com.iluwatar.flux.action.Action;
import com.iluwatar.flux.view.View;

/**
 * 
 * Store is a data model.
 *
 */
public abstract class Store {
	
	private List<View> views = new LinkedList<>();
	
	public abstract void onAction(Action action);

	public void registerView(View view) {
		views.add(view);
	}
	
	protected void notifyChange() {
		views.stream().forEach((view) -> view.storeChanged(this));
	}
}
```

### 要点解读

**职责**：**Store 的抽象基类** = **数据模型** + **观察者模式中的 Subject（被观察者）**。

| 成员 | 说明 |
| --- | --- |
| `private List<View> views = new LinkedList<>();` | **已注册视图列表**（观察者注册表） |
| `public abstract void onAction(Action action);` | **抽象方法**：由具体 Store 实现"收到 Action 怎么办" |
| `public void registerView(View view)` | **注册视图**：View 主动登记进来 |
| `protected void notifyChange()` | **通知变更**：遍历所有 View，回调 `storeChanged(this)` |

**三个关键设计点：**

1. **`onAction` 是抽象的** —— 基类只管"注册/通知"这套通用机制，**"要不要响应这个 Action"完全交给子类判断**。这正是 Store 能从"广播"中挑出自己关心内容的机制所在。

2. **`notifyChange()` 是 `protected`** —— 只有**子类内部**能触发通知，**外部不能随便喊"我变了"**。这保证了**状态变更与通知的一致性**：只有真正改了状态的代码路径才能广播。

3. **`view.storeChanged(this)` 传入 `this`** —— 把自己的引用交给 View，View 就能**从参数里取数据**（这正是 **30-Flux模式-view** 中 `storeChanged(Store store)` 参数带 `Store` 的原因）。

> [!note] 观察者模式落地对照
> | 观察者模式角色 | 本代码 |
> | --- | --- |
> | Subject（被观察者） | `Store`（抽象基类） |
> | ConcreteSubject | `MenuStore`、`ContentStore` |
> | Observer（观察者） | `View` 接口 |
> | ConcreteObserver | `MenuView`、`ContentView` |
> | 注册方法 | `registerView(View)` |
> | 通知方法 | `notifyChange()` → `storeChanged(this)` |

> [!warning] 注意：注册方向是 **View → Store**，通知方向是 **Store → View**
> `registerView` 由**外部（App）**调用，把 View 塞进 Store 的列表；`notifyChange` 由 **Store 自己**调用，把变更推给 View。
> 与 **30-Flux模式-dispatcher** 的 `registerStore` 完全同构——**两套注册表，机制一样**：
> | | 注册表元素 | 注册方法 | 通知方法 | 通知方向 |
> | --- | --- | --- | --- | --- |
> | Dispatcher | `List<Store>` | `registerStore` | `dispatchAction`（**private**） | → `store.onAction(action)` |
> | Store | `List<View>` | `registerView` | `notifyChange`（**protected**） | → `view.storeChanged(this)` |

> [!question] 自测
> `notifyChange()` 为什么设计成 `protected` 而不是 `public`？
> → 防止**外部代码在没有状态变化时乱发通知**，导致 View 无谓重绘或拿到旧数据。`protected` 把触发权**限定在 Store 自身的实现里**。

---

## MenuStore.java

```java
package com.iluwatar.flux.store;

import com.iluwatar.flux.action.Action;
import com.iluwatar.flux.action.ActionType;
import com.iluwatar.flux.action.MenuAction;
import com.iluwatar.flux.action.MenuItem;

/**
 * 
 * MenuStore is a concrete store.
 *
 */
public class MenuStore extends Store {

	private MenuItem selected = MenuItem.HOME;
	
	@Override
	public void onAction(Action action) {
		if (action.getType().equals(ActionType.MENU_ITEM_SELECTED)) {
			MenuAction menuAction = (MenuAction) action;
			selected = menuAction.getMenuItem();
			notifyChange();
		}
	}
	
	public MenuItem getSelected() {
		return selected;
	}
}
```

### 要点解读

**职责**：**菜单状态的唯一持有者**——记录"当前选中了哪个菜单项"。

| 成员 | 说明 |
| --- | --- |
| `private MenuItem selected = MenuItem.HOME;` | 状态字段，**初值 `HOME`** |
| `onAction(Action)` | **认领 `MENU_ITEM_SELECTED`，其余一律忽略** |
| `getSelected()` | 供 View 拉取当前选中项（**只提供 getter**） |

**`onAction` 内部三步：**

```java
if (action.getType().equals(ActionType.MENU_ITEM_SELECTED)) {  // ① 认领：类型匹配才处理
    MenuAction menuAction = (MenuAction) action;                // ② 向下转型，取出载荷
    selected = menuAction.getMenuItem();                        // ③ 更新状态
    notifyChange();                                             // ④ 通知视图
}
```

> [!note] 这就是"Dispatcher 无差别广播，Store 自行认领"的实现
> `Dispatcher.dispatchAction` 会把**每一个** Action 推给**每一个** Store。
> 所以当 `ContentAction` 广播到 `MenuStore` 时，`getType()` 返回 `CONTENT_CHANGED`，**`if` 条件不成立，整个方法体被跳过**——**既不改状态，也不通知视图**。
> 这解释了为什么"一次点击派发两个 Action"，却只有对应的那个 View 会刷新。

> [!warning] 向下转型 `(MenuAction) action` 是安全的吗？
> **是安全的**，因为**先做了类型判断**：只有 `getType() == MENU_ITEM_SELECTED` 才会进来，而**只有 `MenuAction` 的构造器会写入 `MENU_ITEM_SELECTED`**（见 **30-Flux模式-action**）。
> **次序不能颠倒**——如果先转型再判类型，遇到 `ContentAction` 就会抛 `ClassCastException`。

> [!question] 自测
> `MenuStore` 收到 `ContentAction` 时会调用 `notifyChange()` 吗？
> → **不会**。`if` 不成立，`notifyChange()` 在 `if` 块内部，根本不会执行——因此 `MenuView` **不会被无谓刷新**。

---

## ContentStore.java

```java
package com.iluwatar.flux.store;

import com.iluwatar.flux.action.Action;
import com.iluwatar.flux.action.ActionType;
import com.iluwatar.flux.action.Content;
import com.iluwatar.flux.action.ContentAction;

/**
 * 
 * ContentStore is a concrete store.
 *
 */
public class ContentStore extends Store {

	private Content content = Content.PRODUCTS;

	@Override
	public void onAction(Action action) {
		if (action.getType().equals(ActionType.CONTENT_CHANGED)) {
			ContentAction contentAction = (ContentAction) action;
			content = contentAction.getContent();
			notifyChange();
		}
	}
	
	public Content getContent() {
		return content;
	}
}
```

### 要点解读

**职责**：**内容区状态的唯一持有者**——记录"当前显示什么内容"。

| 成员 | 说明 |
| --- | --- |
| `private Content content = Content.PRODUCTS;` | 状态字段，**初值 `PRODUCTS`** |
| `onAction(Action)` | **认领 `CONTENT_CHANGED`** |
| `getContent()` | 供 `ContentView` 拉取当前内容 |

> [!note] 与 `MenuStore` 完全同构
> | | `MenuStore` | `ContentStore` |
> | --- | --- | --- |
> | 状态字段 | `MenuItem selected` | `Content content` |
> | 初值 | `MenuItem.HOME` | `Content.PRODUCTS` |
> | 认领类型 | `MENU_ITEM_SELECTED` | `CONTENT_CHANGED` |
> | 转型目标 | `(MenuAction)` | `(ContentAction)` |
> | 取值方法 | `getMenuItem()` | `getContent()` |
> | 对外 getter | `getSelected()` | `getContent()` |
>
> 两个具体 Store **结构一模一样**，只是"状态类型 + 认领类型"不同。**记住一个就等于记住两个。**

> [!tip] 初值的一致性（一个容易忽略的细节）
> | 类 | 字段初值 |
> | --- | --- |
> | `MenuStore.selected` | `MenuItem.HOME` |
> | `MenuView.selected` | `MenuItem.HOME` |
> | `ContentStore.content` | `Content.PRODUCTS` |
> | `ContentView.content` | `Content.PRODUCTS` |
>
> **Store 与 View 的初值一一对应**。这样即使**一次 Action 都没派发**，View 第一次渲染出来的画面也与 Store 的真实状态一致——不会出现"Store 是 COMPANY、View 却显示 PRODUCTS"的错位。

> [!info] Store 的三个不变式（Flux 的核心纪律）
> 1. **状态私有**：字段 `private`，**只能通过 Action 改变**（没有公开 setter）
> 2. **只读暴露**：对外只给 getter（`getSelected()` / `getContent()`）
> 3. **变更必通知**：改完状态**立刻** `notifyChange()`
>
> 这三条保证了**"状态只有一个真相来源（Single Source of Truth）"**——这正是 **Flux** 要解决的核心问题（对比 [[MVC]] 中 Model 与 View 可以互相改，状态散落各处）。

---

## 完整闭环：一次点击如何走完全程

```
1. MenuView.itemClicked(MenuItem.COMPANY)
        │
2. Dispatcher.menuItemSelected(COMPANY)
        ├─ dispatchAction(new MenuAction(COMPANY))     type=MENU_ITEM_SELECTED
        │       ├─ MenuStore.onAction   ✅ 认领 → selected=COMPANY → notifyChange()
        │       │                                          └─► MenuView.storeChanged → render() → "… * Company"
        │       └─ ContentStore.onAction  ❌ 忽略（类型不匹配，什么都不做）
        │
        └─ dispatchAction(new ContentAction(Content.COMPANY))   type=CONTENT_CHANGED
                ├─ MenuStore.onAction     ❌ 忽略
                └─ ContentStore.onAction  ✅ 认领 → content=COMPANY → notifyChange()
                                                    └─► ContentView.storeChanged → render() → "Company - …"
```

> [!info] 关键结论
> **一次点击 → 2 个 Action → 2×2 = 4 次 `onAction` 调用，但只有 2 次真正生效。**
> 冗余的那两次由 `ActionType` 判断挡掉——**这就是"广播 + 认领"的代价与收益**：代价是做了无用判断，收益是 Dispatcher 完全不需要知道谁关心什么。

## 复习检查清单

1. `Store` 类的注释原文是怎么定义 Store 的？
2. `Store` 抽象类的字段是什么？元素类型是什么？
3. `onAction` 是什么修饰符？由谁实现？
4. `registerView` 的作用是什么？谁调用它？
5. `notifyChange` 的访问权限是什么？为什么不用 `public`？
6. `notifyChange` 里传给 `storeChanged` 的参数是什么？View 拿它做什么？
7. `Store` 的 `views` 列表用什么集合实现？
8. 观察者模式在本包中如何落地（Subject / Observer / 注册 / 通知）？
9. Dispatcher 的 `registerStore` 与 Store 的 `registerView` 有哪四点同构？
10. `MenuStore` 的状态字段叫什么？初值是什么？
11. `MenuStore` 只认领哪种 ActionType？其他的怎么处理？
12. `MenuStore.onAction` 内部有四步，分别是什么？
13. 向下转型 `(MenuAction) action` 为什么是安全的？次序能颠倒吗？
14. `MenuStore` 收到 `ContentAction` 时会调 `notifyChange()` 吗？
15. `ContentStore` 的状态字段叫什么？初值是什么？
16. `ContentStore` 认领哪种 ActionType？转型成什么类？调哪个取值方法？
17. 对比 `MenuStore` 与 `ContentStore` 的六点同构关系。
18. 为什么 Store 与 View 的字段初值要保持一致？
19. Store 的三个不变式是什么？
20. 一次点击 `COMPANY` 会触发几次 `onAction` 调用？几次真正生效？
21. Flux 中"状态的唯一真相来源"是靠哪三条纪律保证的？
22. 为什么 Dispatcher 可以不挑目的地？

## 相关笔记

- [[设计模式]]
- **Flux**
- **30-Flux模式-dispatcher**
- **30-Flux模式-action**
- **30-Flux模式-view**
- **30-Flux模式-app**
- [[观察者模式]]
- [[MVC]]
- **前端架构**
- **Java基础**
