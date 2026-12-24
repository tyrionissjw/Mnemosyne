---
title: "30-Flux 模式 · dispatcher/Dispatcher.java 源码解读"
source: "f6a68e2538a0173c.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1138
---

# 30-Flux 模式 · dispatcher/Dispatcher.java 源码解读

> [!abstract] 主线
> `Dispatcher` 是 **Flux** 架构的**中枢**：**把 Action 发送给所有已注册的 Store**（类注释原文：*Dispatcher sends Actions to registered Stores.*）。
> 它的实现只有四个要点：
> 1. **单例**（饿汉式静态实例 + 私有构造器）——整个应用只有一个 dispatcher；
> 2. **维护一张 Store 注册表**（`List<Store>`），靠 `registerStore()` 登记；
> 3. **对外暴露语义化入口** `menuItemSelected(MenuItem)`，把用户操作翻译成 Action；
> 4. **广播**给所有 Store：`stores.stream().forEach(store -> store.onAction(action))`。
>
> 一句话：**Dispatcher 做什么都不自己干，它只负责"翻译用户意图 + 无差别广播"。**

> [!tip] 定位
> 在 Flux 单向数据流 `View → Action → Dispatcher → Store → View` 中，Dispatcher 处在**正中间那一环**。
> 本文件属于 `com.iluwatar.flux.dispatcher` 包，与 **30-Flux模式-action**、**30-Flux模式-store**、**30-Flux模式-view**、**30-Flux模式-app** 一起构成完整示例。

## 文件结构速览

| 组成 | 内容 |
| --- | --- |
| `package` | `com.iluwatar.flux.dispatcher` |
| `import` | `LinkedList`/`List`（注册表）、以及 action 包的 `Action`/`Content`/`ContentAction`/`MenuAction`/`MenuItem`、store 包的 `Store` |
| `public class Dispatcher` | 单例 + 注册表 + 三个方法 |

---

## Dispatcher.java

```java
package com.iluwatar.flux.dispatcher;

import java.util.LinkedList;
import java.util.List;

import com.iluwatar.flux.action.Action;
import com.iluwatar.flux.action.Content;
import com.iluwatar.flux.action.ContentAction;
import com.iluwatar.flux.action.MenuAction;
import com.iluwatar.flux.action.MenuItem;
import com.iluwatar.flux.store.Store;

/**
 * 
 * Dispatcher sends Actions to registered Stores.
 *
 */
public class Dispatcher {
	
	private static Dispatcher instance = new Dispatcher();
	
	private List<Store> stores = new LinkedList<>();
	
	private Dispatcher() {	
	}

	public static Dispatcher getInstance() {
		return instance;
	}
	
	public void registerStore(Store store) {
		stores.add(store);
	}
	
	public void menuItemSelected(MenuItem menuItem) {
		dispatchAction(new MenuAction(menuItem));
		switch (menuItem) {
		case HOME:
		case PRODUCTS:
		default:
			dispatchAction(new ContentAction(Content.PRODUCTS));
			break;
		case COMPANY:
			dispatchAction(new ContentAction(Content.COMPANY));
			break;
		}
	}
	
	private void dispatchAction(Action action) {
		stores.stream().forEach((store) -> store.onAction(action));
	}
}
```

---

## 要点解读

### 1）单例：整个应用只有一个 Dispatcher

```java
private static Dispatcher instance = new Dispatcher();  // 饿汉式：类加载时就建好
private Dispatcher() { }                                 // 私有构造器：禁止外部 new
public static Dispatcher getInstance() { return instance; }
```

| 手法 | 作用 |
| --- | --- |
| `private static ... = new Dispatcher()` | **饿汉式**单例，类加载即初始化，**天然线程安全**（由类加载机制保证） |
| 构造器 `private` | 外部无法 `new Dispatcher()`，只能通过 `getInstance()` |
| `getInstance()` | 全局唯一访问点 |

> [!note] 为什么 Dispatcher 必须是单例？
> Flux 要求**所有 Action 走同一条管道**，这样数据流的顺序才是确定的、可追踪的。
> 若存在多个 Dispatcher，同一事件可能被不同管道以不同顺序分发，Store 之间就会出现**状态不一致**。这也解释了经典 Flux 中 `waitFor` 依赖机制为何必须建立在"单一 dispatcher"之上。

> [!warning] 这是单例模式，不是"工具类"
> `Dispatcher` **有状态**（`stores` 列表），所以它是**单例对象**而非静态工具类。不要因为它用 `getInstance()` 就误以为无状态。

### 2）注册表：`List<Store> stores`

```java
private List<Store> stores = new LinkedList<>();

public void registerStore(Store store) {
    stores.add(store);
}
```

- 用 `LinkedList` 存储**所有已注册的 Store**
- `registerStore()` 是**唯一的登记入口**，Store 启动时把自己注册进来
- 字段类型是**接口 `Store`**——Dispatcher 不认识任何具体 Store（如 `MenuStore`、`ContentStore`），符合**依赖倒置原则**

> [!note] 注册方向
> 是 **Store 主动注册到 Dispatcher**（`registerStore`），不是 Dispatcher 去找 Store。
> 因此 Dispatcher **不需要知道有哪些 Store**，新增 Store 只要自己调一次 `registerStore` 即可——**开闭原则**。

### 3）语义化入口：`menuItemSelected(MenuItem menuItem)`

这是本类**唯一对外的业务方法**，做两件事：

```java
dispatchAction(new MenuAction(menuItem));   // ① 先发一个"菜单被选中"的 Action
switch (menuItem) {                          // ② 再根据选中项发对应的"内容" Action
case HOME:
case PRODUCTS:
default:
    dispatchAction(new ContentAction(Content.PRODUCTS));
    break;
case COMPANY:
    dispatchAction(new ContentAction(Content.COMPANY));
    break;
}
```

**分派规则表：**

| `menuItem` 取值 | 第 ① 个 Action | 第 ② 个 Action | 说明 |
| --- | --- | --- | --- |
| `HOME` | `MenuAction(HOME)` | `ContentAction(Content.PRODUCTS)` | fall-through 到 default |
| `PRODUCTS` | `MenuAction(PRODUCTS)` | `ContentAction(Content.PRODUCTS)` | fall-through 到 default |
| `COMPANY` | `MenuAction(COMPANY)` | `ContentAction(Content.COMPANY)` | 独立分支 |
| 其他/未知 | `MenuAction(x)` | `ContentAction(Content.PRODUCTS)` | `default` 兜底 |

> [!warning] 易错点：`HOME`、`PRODUCTS`、`default` 是**故意的 fall-through**
> 这三个 case **没有 `break`**（连 `default` 也写在 `PRODUCTS` 后面连续排列），所以它们**共用同一段代码**：都派发 `ContentAction(Content.PRODUCTS)`。
> 这是本段最容易读错的地方——**不是漏写 break 的 bug，而是刻意的分支合并**。含义是：点 HOME 和点 PRODUCTS，**主内容区都显示 PRODUCTS**。

> [!question] 自测
> 用户点击 `COMPANY` 菜单，一共派发了几个 Action？分别是什么？
> → **2 个**：`MenuAction(COMPANY)` 和 `ContentAction(Content.COMPANY)`。

### 4）广播核心：`dispatchAction(Action)`

```java
private void dispatchAction(Action action) {
    stores.stream().forEach((store) -> store.onAction(action));
}
```

- **访问修饰符是 `private`**：广播只能由 `Dispatcher` 内部（`menuItemSelected`）触发，**外部不能直接塞 Action**——这是一道重要的封装边界
- 参数是**抽象 `Action`**：任何 Action 子类都能传
- 行为是**无差别广播**：`stores.stream().forEach(...)` 把同一个 Action 交给**每一个** Store 的 `onAction()`

> [!note] 关键机制：**由 Store 自己决定是否响应**
> Dispatcher **不挑目的地**，它只是把 Action 推给所有 Store；**每个 Store 在 `onAction()` 里自行判断"这个 Action 我关不关心"**。
> 这就是为什么 `MenuAction` 和 `ContentAction` 可以被同一条管道广播、却分别只被 `MenuStore` / `ContentStore` 处理。详见 **30-Flux模式-store**。

> [!tip] Lambda 写法对应关系
> `(store) -> store.onAction(action)` 等价于对列表中每个 `store` 调用一次 `store.onAction(action)`。
> 用 `stream().forEach()` 而非普通 `for`，是 Java 8 函数式写法，**语义上没有任何额外并发**——仍然是**按列表顺序同步调用**。

---

## Dispatcher 在 Flux 数据流中的位置

```
用户点击菜单 (View)
      │
      ▼
Dispatcher.menuItemSelected(menuItem)      ← 本文件
      │
      ├─ dispatchAction(new MenuAction(menuItem))
      └─ dispatchAction(new ContentAction(...))
              │
              ▼  （私有，广播给所有已注册 Store）
      store.onAction(action)   ×  N 个 Store
              │
              ▼
      Store 更新自身状态 → 通知 View 刷新
```

> [!info] 单向性
> 注意箭头方向始终**单向**：`View → Dispatcher → Store → View`。
> Store **永远不会**反向调用 Dispatcher，View 也**不会**直接改 Store——这是 **Flux** 与 [[MVC]] 最本质的区别（MVC 中 Model 与 View 可以互相引用，形成网状依赖）。

## 复习检查清单

1. `Dispatcher` 类的注释原文是怎么描述它的职责的？
2. Dispatcher 为什么设计成单例？用了哪种单例写法？
3. 私有构造器在这里起什么作用？
4. 饿汉式单例的线程安全性由什么保证？
5. Dispatcher 是否无状态？它的状态字段叫什么？
6. Store 注册表用什么集合实现？元素类型是什么？
7. `registerStore` 是谁调用谁？注册方向是怎样的？
8. 新增一个 Store 需要修改 Dispatcher 吗？为什么？
9. `menuItemSelected` 一共派发了几个 Action？
10. 点击 `HOME` 会派发哪两个 Action？
11. 点击 `COMPANY` 会派发哪两个 Action？
12. `HOME`、`PRODUCTS`、`default` 三个分支共用代码，Java 语法上靠什么实现？
13. 未知菜单项会走哪个分支？显示什么内容？
14. `dispatchAction` 为什么是 `private`？
15. `dispatchAction` 的参数类型是什么？这样设计的好处？
16. Dispatcher 会挑选目标 Store 吗？如果不会，由谁决定响应与否？
17. `stores.stream().forEach(...)` 是并发执行还是顺序执行？
18. `MenuAction` 与 `ContentAction` 分别来自哪个包？
19. 用一句话描述 Flux 数据流的完整方向。
20. Dispatcher 属于 Flux 单向数据流中的哪一环？

## 相关笔记

- [[设计模式]]
- **Flux**
- **30-Flux模式-action**
- **30-Flux模式-store**
- **30-Flux模式-view**
- **30-Flux模式-app**
- [[单例模式]]
- [[观察者模式]]
- [[MVC]]
- **前端架构**
