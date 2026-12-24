---
title: "30-Flux 模式 · action：Action / ActionType / MenuAction / ContentAction / MenuItem / Content 源码解读"
source: "5361a749b3a8316a.txt; 440ee876721f5130.txt; 5477311eede01097.txt; f6780b2ffcfc88c6.txt; 9873bd86b549eacc.txt; 42fd9118331430f5.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1690
---

# 30-Flux 模式 · action：六个类的源码解读

> [!abstract] 主线
> `action` 包是 **Flux** 数据流的**"事件载荷"层**。`Action` 的类注释给出了定义：
> ***Action is the data payload dispatched to the stores when something happens.***
> （**Action 是"有事发生时"被派发给各个 Store 的数据载荷。**）
>
> 六个文件分成两组：
> - **Action 体系**：`Action`（抽象基类）+ `ActionType`（类型枚举）+ 两个具体 `MenuAction` / `ContentAction`
> - **数据载体**：`MenuItem`（菜单项枚举）+ `Content`（内容枚举）
>
> 一句话：**Action = 类型标签（ActionType）+ 数据载荷（MenuItem 或 Content）；Dispatcher 广播它，Store 按 `type` 认领它。**

> [!tip] 定位
> 本包属于 `com.iluwatar.flux.action`，是 Flux 单向数据流 `View → Action → Dispatcher → Store → View` 中的**第二环**。
> 相关：**30-Flux模式-dispatcher**（谁派发）、**30-Flux模式-store**（谁接收）、**30-Flux模式-view**（谁触发）、**30-Flux模式-app**（谁装配）。

## 文件清单与角色映射

| 文件 | 类型 | 角色 | 关键成员 |
| --- | --- | --- | --- |
| `Action.java` | `abstract class Action` | **Action 抽象基类** | `type` 字段、`getType()` |
| `ActionType.java` | `enum ActionType` | **动作类型枚举** | `MENU_ITEM_SELECTED`、`CONTENT_CHANGED` |
| `MenuAction.java` | `class MenuAction extends Action` | **具体 Action · 菜单** | `menuItem` 字段、`getMenuItem()` |
| `ContentAction.java` | `class ContentAction extends Action` | **具体 Action · 内容** | `content` 字段、`getContent()` |
| `MenuItem.java` | `enum MenuItem` | **菜单项枚举**（数据） | `HOME`、`PRODUCTS`、`COMPANY` |
| `Content.java` | `enum Content` | **内容项枚举**（数据） | `PRODUCTS`、`COMPANY` |

**类型关系图：**

```
        ┌──────────────────────┐
        │  abstract Action     │  ← 持有 ActionType type
        │  + getType()         │
        └──────────────────────┘
              ▲            ▲
              │ extends    │ extends
    ┌─────────┴──────┐  ┌──┴───────────────┐
    │  MenuAction    │  │  ContentAction   │
    │  - menuItem    │  │  - content       │
    │  type=...      │  │  type=...        │
    │    MENU_ITEM_  │  │    CONTENT_      │
    │    SELECTED    │  │    CHANGED       │
    └────────────────┘  └──────────────────┘
```

---

## Action.java

```java
package com.iluwatar.flux.action;

/**
 * 
 * Action is the data payload dispatched to the stores when something happens.
 *
 */
public abstract class Action {

	private ActionType type;
	
	public Action(ActionType type) {
		this.type = type;
	}
	
	public ActionType getType() {
		return type;
	}
}
```

### 要点解读

**职责**：**所有 Action 的抽象基类**，把"类型标签"这个共性抽上来。

| 成员 | 说明 |
| --- | --- |
| `private ActionType type;` | **类型标签**：这个 Action 属于哪一种 |
| `public Action(ActionType type)` | 构造器：**强制**子类传入类型（不提供无参构造） |
| `public ActionType getType()` | 读取类型。**只提供 getter，不提供 setter** |

> [!note] 两个关键设计
> 1. **`type` 由构造器强制注入**：子类无法创建一个"没有类型"的 Action，从根上保证了 `getType()` 不会返回 `null`。
> 2. **没有 setter**：`type` 一旦在创建时确定就**不可变**——Action 是**不可变的数据载荷**，这符合 Flux 对 Action 的期望（便于日志、重放、调试）。

> [!warning] 是 `abstract class` 不是 `interface`
> 这里用的是**抽象基类**而不是接口。好处：`type` 字段和 `getType()` **只写一次**，子类通过 `super(type)` 复用。
> 代价：Java 单继承，**具体 Action 不能再继承别的类**——对纯数据载荷而言这个代价可以接受。

> [!question] 自测
> 为什么 `Action` 里只有 `getType()` 而没有 `setType()`？
> → 为了让 Action **不可变**。Action 描述的是"已经发生了什么事"，事后篡改它的类型没有意义，而且会破坏"可追溯/可重放"这一 Flux 的重要特性。

---

## ActionType.java

```java
package com.iluwatar.flux.action;

/**
 * 
 * Types of actions.
 *
 */
public enum ActionType {

	MENU_ITEM_SELECTED, CONTENT_CHANGED;
	
}
```

### 要点解读

**职责**：枚举出**所有 Action 的种类**（注释原文：*Types of actions.*）。

| 枚举常量 | 含义 | 对应哪个具体 Action |
| --- | --- | --- |
| `MENU_ITEM_SELECTED` | **菜单项被选中** | `MenuAction` |
| `CONTENT_CHANGED` | **内容发生变化** | `ContentAction` |

> [!note] 这个枚举是"Store 认领 Action 的依据"
> Store 在 `onAction(Action)` 里**先 `getType()` 判断类型，再决定要不要处理**（详见 **30-Flux模式-store**）。
> 所以：**Dispatcher 无差别广播 → ActionType 决定谁响应。**

> [!warning] 语法细节：末尾的 `;` 和空行
> `MENU_ITEM_SELECTED, CONTENT_CHANGED;` —— 枚举常量列表后的**分号是可选的**（因为后面没有成员），但写了也完全合法。
> 源码里还留了一个空行再 `}`，属于格式问题，不影响语义。

> [!tip] `ActionType` 只有两个值，说明什么？
> 说明本示例的 Flux 系统**只有两类事件**。真实应用（如 Redux）里 Action 类型可能有几十上百个——**机制完全一样，只是枚举更长**。

---

## MenuAction.java

```java
package com.iluwatar.flux.action;


/**
 * 
 * MenuAction is a concrete action.
 *
 */
public class MenuAction extends Action {

	private MenuItem menuItem;

	public MenuAction(MenuItem menuItem) {
		super(ActionType.MENU_ITEM_SELECTED);
		this.menuItem = menuItem;
	}	
	
	public MenuItem getMenuItem() {
		return menuItem;
	}
}
```

### 要点解读

**职责**：**具体 Action**——描述"用户选中了哪个菜单项"。

| 成员 | 说明 |
| --- | --- |
| `extends Action` | 继承抽象基类，复用 `type` 与 `getType()` |
| `private MenuItem menuItem;` | **本 Action 携带的数据载荷** |
| `super(ActionType.MENU_ITEM_SELECTED);` | **在构造器中把类型写死**为该 Action 的种类 |
| `getMenuItem()` | 供 Store 取出载荷 |

> [!note] 构造器里的两行，分工很清晰
> ```java
> super(ActionType.MENU_ITEM_SELECTED);  // ① 类型：写死（本类代表的就是这一种事件）
> this.menuItem = menuItem;              // ② 数据：由调用方传入（每次可能不同）
> ```
> **"类型在类里定死，数据在外面传进来"**——这是具体 Action 的标准写法。
> 类型不需要调用方操心，因此**不可能出现"MenuAction 却标了 CONTENT_CHANGED"这种错误**。

> [!question] 自测
> `new MenuAction(MenuItem.HOME).getType()` 返回什么？`getMenuItem()` 返回什么？
> → 分别返回 `ActionType.MENU_ITEM_SELECTED` 和 `MenuItem.HOME`。

---

## ContentAction.java

```java
package com.iluwatar.flux.action;

/**
 * 
 * ContentAction is a concrete action.
 *
 */
public class ContentAction extends Action {

	private Content content;

	public ContentAction(Content content) {
		super(ActionType.CONTENT_CHANGED);
		this.content = content;
	}
	
	public Content getContent() {
		return content;
	}
}
```

### 要点解读

**职责**：**具体 Action**——描述"主内容区应该显示什么"。

| 成员 | 说明 |
| --- | --- |
| `extends Action` | 同 `MenuAction` |
| `private Content content;` | 数据载荷（内容项） |
| `super(ActionType.CONTENT_CHANGED);` | 类型写死为 `CONTENT_CHANGED` |
| `getContent()` | 供 `ContentStore` 取出新内容 |

> [!note] 与 `MenuAction` 的结构完全对称
> | | `MenuAction` | `ContentAction` |
> | --- | --- | --- |
> | 载荷类型 | `MenuItem` | `Content` |
> | 载荷字段名 | `menuItem` | `content` |
> | `super(...)` 的类型 | `MENU_ITEM_SELECTED` | `CONTENT_CHANGED` |
> | getter | `getMenuItem()` | `getContent()` |
> | 目标 Store | `MenuStore` | `ContentStore` |
>
> **记住这对对称关系，就能一眼看懂整个 action 包。**

---

## MenuItem.java

```java
package com.iluwatar.flux.action;

/**
 * 
 * Menu items.
 *
 */
public enum MenuItem {
	
	HOME("Home"), PRODUCTS("Products"), COMPANY("Company");
	
	private String title;

	MenuItem(String title) {
		this.title = title;
	}
	
	@Override
	public String toString() {
		return title;
	}
}
```

### 要点解读

**职责**：菜单项枚举，是 `MenuAction` 的**数据载荷类型**，同时供 `MenuView` 渲染菜单。

| 成员 | 说明 |
| --- | --- |
| `HOME("Home")` | 首页，显示文本 `"Home"` |
| `PRODUCTS("Products")` | 产品页，显示文本 `"Products"` |
| `COMPANY("Company")` | 公司页，显示文本 `"Company"` |
| `private String title;` | 每个枚举常量的**显示名** |
| `MenuItem(String title)` | 构造器（**包级可见，无 `public`**） |
| `@Override toString()` | **覆写 `toString`**，返回 `title` 而非默认的常量名 |

> [!note] 为什么要覆写 `toString()`？
> 默认 `toString()` 返回的是**常量名本身**（`HOME`、`PRODUCTS`…）。
> 覆写后返回**面向用户的文本**（`Home`、`Products`、`Company`）。
> 这样 **30-Flux模式-view** 里的 `System.out.println(item.toString())` 打印出来的就是**漂亮的菜单文字**，而不是全大写常量名。

> [!warning] 构造器没有 `public` 修饰符
> `MenuItem(String title)` 是**包级私有**（默认访问权限）。
> 枚举构造器**本来就只能是 private 或包级私有**（Java 规定枚举构造器不能是 public/protected），所以这是**合法且必要**的，不是遗漏。

> [!tip] 三个取值与 **30-Flux模式-dispatcher** 的对应
> `Dispatcher.menuItemSelected()` 的 `switch` 就是对这三个值做分支：`HOME`/`PRODUCTS` → 显示 `Content.PRODUCTS`；`COMPANY` → 显示 `Content.COMPANY`。

---

## Content.java

```java
package com.iluwatar.flux.action;

/**
 * 
 * Content items.
 *
 */
public enum Content {
	
	PRODUCTS("Products - This page lists the company's products."), COMPANY("Company - This page displays information about the company.");
	
	private String title;

	private Content(String title) {
		this.title = title;
	}
	
	@Override
	public String toString() {
		return title;
	}
}
```

### 要点解读

**职责**：内容项枚举，是 `ContentAction` 的**数据载荷类型**。

| 枚举常量 | `title` 全文 | 含义 |
| --- | --- | --- |
| `PRODUCTS` | `Products - This page lists the company's products.` | 产品页：**本页列出公司的产品** |
| `COMPANY` | `Company - This page displays information about the company.` | 公司页：**本页显示公司的相关信息** |

> [!note] 与 `MenuItem` 的两点差异
> | 对比项 | `MenuItem` | `Content` |
> | --- | --- | --- |
> | 常量个数 | **3 个**（HOME/PRODUCTS/COMPANY） | **2 个**（PRODUCTS/COMPANY） |
> | 构造器修饰符 | 包级私有（无修饰符） | **`private`** |
> | `title` 长度 | 单词（`Home`） | **整句描述** |
>
> 差异的成因：**菜单上只显示短标签，内容区要显示整句页面描述**——所以 `Content` 的 `title` 是一句话。

> [!warning] `MenuItem` 与 `Content` 的常量**不是一一对应**
> `MenuItem` 有 **3 个**，`Content` 只有 **2 个**。
> 这正是 **30-Flux模式-dispatcher** 中 `HOME` 与 `PRODUCTS` 会 **fall-through 到同一分支**（都派发 `Content.PRODUCTS`）的原因——**菜单项比内容项多，必须有两个菜单项共享同一份内容**。
> 这是理解 dispatcher 那个 `switch` 的关键前提。

> [!question] 自测
> `ContentView.render()` 打印 `content.toString()`，当用户点击 `HOME` 时会输出什么？
> → 输出 `Products - This page lists the company's products.`（因为 dispatcher 把 HOME 映射到了 `Content.PRODUCTS`）。

---

## 六个类的协作全景

```
用户点击菜单（MenuItem.COMPANY）
        │
        ▼
MenuView.itemClicked(MenuItem.COMPANY)
        │
        ▼
Dispatcher.menuItemSelected(COMPANY)
        │
        ├─► new MenuAction(MenuItem.COMPANY)      type=MENU_ITEM_SELECTED, 载荷=COMPANY
        │        └─► MenuStore 认领 → 更新 selected
        │
        └─► new ContentAction(Content.COMPANY)    type=CONTENT_CHANGED,    载荷=COMPANY
                 └─► ContentStore 认领 → 更新 content
```

> [!info] Action 包的三条设计原则（可迁移到 **Redux** 等其他 Flux 实现）
> 1. **Action 是纯数据**：只有字段 + getter，**不含业务逻辑**。业务在 Store 里。
> 2. **Action 不可变**：字段 `private`、无 setter、构造时定型。
> 3. **用类型标签做路由**：`ActionType` 让 Store 能从"广播"中挑选自己关心的 Action。

> [!tip] 与命令模式的辨析
> Action 长得像**命令模式**的 `Command`（都是"把请求封装成对象"），但**关键区别**是：
> `Command` 有 `execute()`（**自己干活**）；`Action` **没有行为方法**，只是**数据**，干活的是 Store。
> 记住：**Action 是名词（事件描述），Command 是动词（可执行动作）。**

## 复习检查清单

1. `Action` 类的注释原文是如何定义 Action 的？
2. `Action` 是抽象类还是接口？它的字段是什么？
3. 为什么 `Action` 的构造器要求必须传 `ActionType`？
4. `Action` 为什么只有 `getType()` 没有 `setType()`？
5. `ActionType` 枚举有哪两个常量？分别对应哪个具体 Action？
6. `ActionType` 在 Store 认领 Action 时起什么作用？
7. `MenuAction` 的载荷字段叫什么？类型是什么？
8. `MenuAction` 构造器里 `super(...)` 传的是什么？
9. 为什么"类型在类里写死、数据在外面传入"是个好设计？
10. `new MenuAction(MenuItem.HOME).getType()` 与 `.getMenuItem()` 分别返回什么？
11. `ContentAction` 的载荷字段叫什么？`super(...)` 传什么？
12. 对比 `MenuAction` 与 `ContentAction` 的四点对称关系。
13. `MenuItem` 有哪三个常量？各自的显示文本是什么？
14. `MenuItem` 为什么要覆写 `toString()`？不覆写会打印什么？
15. 枚举构造器能写成 `public` 吗？源码里 `MenuItem` 的构造器是什么访问权限？
16. `Content` 有哪两个常量？各自的整句 `title` 是什么？
17. `Content` 的构造器修饰符与 `MenuItem` 有何不同？
18. `MenuItem`（3 个）与 `Content`（2 个）数量不等，导致了 dispatcher 里什么写法？
19. 点击 `HOME` 时 `ContentView` 会输出什么？
20. Action 与命令模式 `Command` 的核心区别是什么？
21. Action 包的三条设计原则是什么？
22. `Action` 用抽象基类而非接口，代价是什么？

## 相关笔记

- [[设计模式]]
- **Flux**
- **30-Flux模式-dispatcher**
- **30-Flux模式-store**
- **30-Flux模式-view**
- **30-Flux模式-app**
- **命令模式**
- **枚举**
- **Redux**
- **前端架构**
