---
title: "Java 并发设计模式（第1/2/5-14章 合集）"
source: "第1章 不可变模式.txt; 第2章 保护性暂挂模式.txt; 第5章 两阶段终止模式.txt; 第6章 承诺模式.txt; 第7章 生产者_消费者模式.txt; 第8章 主动对象模式.txt; 第9章 线程池模式.txt; 第10章 线程特有存储模式.txt; 第11章 串行线程封闭模式.txt; 第12章 主仆模式.txt; 第13章 流水线模式.txt; 第14章 半同步半异步模式.txt"
author: "《Java 并发设计模式》"
tags:
  - 后端开发
  - Java
  - 并发
  - 并发设计模式
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 115846
---

# Java 并发设计模式（第1/2/5-13章 合集）

> [!abstract] 全书主线
> 本书系统讲解 **Java 并发设计中可复用的 14 个设计模式**，本合集覆盖其中 11 个（第 1、2、5–13 章）。第 14 章「半同步半异步模式」已单独验收，见 **第14章 半同步半异步模式**。
> 主线逻辑：**先打基础（不可变 / 保护性暂挂）→ 再学线程生命周期管控（两阶段终止 / 承诺 / 生产者消费者）→ 进阶到结构化并发组件（主动对象 / 线程池 / 线程特有存储 / 串行线程封闭 / 主仆 / 流水线）**。
> 一句话记忆：**不可变保平安，暂挂等条件，终止要优雅，承诺拿结果，队列解耦生产者与消费者；主动对象与线程池是"并发组件化"的两大支柱，特有存储与串行封闭避免共享，主仆与流水线榨干多核。**

---

## 全书章节概览

| 章 | 模式 | 一句话定位 | 本书中的关键耦合 |
|---|---|---|---|
| 第1章 | **不可变模式** | 用"改不了"消灭竞态 | 所有无锁并发的基础 |
| 第2章 | **保护性暂挂模式** | 条件不满足就等 | 被第14章告警模块复用 |
| 第5章 | **两阶段终止模式** | 优雅停线程 | 被第14章复用（ThreadOwner） |
| 第6章 | **承诺模式** | 先拿凭证后取结果 | 被第14章 `Future` 复用 |
| 第7章 | **生产者-消费者模式** | 队列解耦两端 | 是第14章的底层实例 |
| 第8章 | **主动对象模式** | 把"方法调用"变成"消息" | 综合了承诺+线程池 |
| 第9章 | **线程池模式** | 复用线程省开销 | 主动对象/第14章的引擎 |
| 第10章 | **线程特有存储模式** | 线程私有变量免锁 | `ThreadLocal` 的原理 |
| 第11章 | **串行线程封闭模式** | 单线程串行化访问 | 线程池的任务隔离手段 |
| 第12章 | **主仆模式** | 一主多仆并行干活 | 线程池的"并行扇出"形态 |
| 第13章 | **流水线模式** | 多阶段管道并行 | 主仆的"阶段串联"形态 |
| 第14章 | **半同步半异步模式** | 异步接、同步干、队列传 | 综合复用第2/5/6/7章：异步层快进快出、同步层慢慢干、队列层传纸条 |

> [!tip] 复习建议
> 1. 先背每个模式的**意图 + 参与者角色**，这是选择题/概念题的高频考点；
> 2. 再看**实现代码**里的"模式角色标注注释"（作者源码里都有 `模式角色：xxx.Participant`），这是还原模式的最好线索；
> 3. 最后用「复习检查清单」自测，重点对比易混淆的成对模式（承诺 vs 主动对象、主仆 vs 流水线、线程特有存储 vs 串行线程封闭）。

---

## 第1章 不可变模式

> [!abstract] 本章主线
> **不可变模式**（Immutable Object）的核心思想：**用「对外状态改不了」的对象，换取不加锁的线程安全**。多线程共享变量时，传统做法是加锁或 CAS，会带来上下文切换、等待等开销；不可变对象一经创建状态就不可变，任何线程读取都安全，天然无需同步。
> 一句话记忆：**想避免竞态，最快的办法不是「管好锁」，而是「让状态根本改不了」**。它是 String、Integer 以及所有无锁并发方案（如 **ThreadLocal**、并发集合的快照）的底层基石。

### 3.1 Immutable Object模式简介

> [!note] 核心定义
> - **不可变对象**：一经创建，其对外可见的状态就**不可改变**（Java 中的典型例子是 `String`）。
> - 多线程共享变量时，保证一致性通常需要**显式加锁或 CAS**；加锁会带来上下文切换、等待时间等开销。
> - **不可变模式**让共享对象**天生线程安全**，既不加锁又避免锁带来的问题，其核心是「对外可见状态不可变」。

| 方案 | 保证线程安全的方式 | 代价 |
|---|---|---|
| 显式锁 / CAS | 串行化或原子化访问 | 上下文切换、等待、死锁风险 |
| 不可变对象 | 状态不可变 → 任何读取都安全 | 状态变更需创建新对象（GC 压力） |

> [!warning] 易错点：「不可变」不是「final 引用」
> `final` 只保证**引用**不变，不保证引用指向的对象内部状态不变。一个 `final List` 仍可被 `add`。真正的不可变要求**字段 final + 不暴露可变内部对象 + 防御性复制**（见 3.2 条件④）。

### 3.2 Immutable Object模式架构

> [!abstract] 架构总览
> 模式把「现实世界中状态可变的实体」建模为「状态不可变的对象」；实体状态变更时，**创建新的不可变对象实例**来反映新状态，而非修改旧对象。

| 参与者 | 职责 |
|---|---|
| `Client` | 读取不可变对象状态；在状态变更时请求 `Manipulator` 生成新实例 |
| `Immutable Object` | 对外可见状态不可变；提供 `getState()` 等取值方法 |
| `Manipulator` | 维护被建模实体状态的变更；状态变化时**生成新的** `Immutable Object` 实例以反映变更（提供 `changeStateTo(newState)`） |

```text
Client ───────────────▶ Immutable Object
  │                        + getState()
  │
  └──────────────────▶ Manipulator
                            + changeStateTo(newState: Object)
```

#### 不可变对象的三种使用方式

| 用途 | 做法 |
|---|---|
| ① 获取单个状态值 | 直接调用相应的 getter 方法 |
| ② 获取一组状态的快照 | getter 需做**防御性复制**或返回**只读对象**，避免内部状态被外部意外修改 |
| ③ 生成新实例 | 被建模对象状态改变时，**创建新**不可变对象实例来反映变化（而非改旧对象） |

#### 不可变对象必须满足的 4 个条件

| # | 条件 | 为什么 |
|---|---|---|
| ① | 类本身用 `final` 修饰 | 避免子类重写行为改变「不可变」语义 |
| ② | 所有字段都是 `final` | JMM 保证 `final` 字段在**其他线程可见时必定已初始化完成**；非 final 字段可能让线程「看到」未初始化完的对象 |
| ③ | 对象构造过程中 `this` 不泄露给其他类 | 防止内部匿名类等在构造未完成时修改其状态 |
| ④ | 引用可变对象（集合/数组）的字段必须 `private` 且不暴露；返回时需**防御性复制** | 否则外部拿到引用后可改内部状态，破坏不可变 |

> [!note] 关键结论
> 条件②的 `final` 不只是语法约束，更是 **JMM 的初始化安全（initialization safety）保证**——这是不可变对象「无需额外同步即可安全发布」的根本法理依据。

### 3.3 Immutable Object模式实例

> [!abstract] 实战场景
> 一个**多线程共享的路由表**（彩信中心路由），变更频率不高，但不希望为读操作加锁带来开销。用 **不可变模式** 把路由表建模为不可变对象 `MMSCRouter`。

**模式角色映射**：
- `MMSCRouter` / `MMSCInfo` → `ImmutableObject.ImmutableObject`（均 `final` 类）
- `OMCAgent`（运维中心对接线程）→ `ImmutableObject.Manipulator`（状态变更时 `setInstance(new MMSCRouter())`）

```java
package io.github.viscent.mtpattern.ch3.immutableobject;

import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

/**
 *彩信中心路由规则管理器
 * 模式角色：ImmutableObject.ImmutableObject
 */
public final class MMSCRouter {
	// 用volatile修饰，保证多线程环境下该变量的可见性
	private static volatile MMSCRouter instance = new MMSCRouter();
	//维护手机号码前缀到彩信中心之间的映射关系
	private final Map<String, MMSCInfo> routeMap;

	public MMSCRouter() {
		this.routeMap = MMSCRouter.retrieveRouteMapFromDB();
	}

	private static Map<String, MMSCInfo> retrieveRouteMapFromDB() {
		Map<String, MMSCInfo> map = new HashMap<String, MMSCInfo>();
		// 省略其它代码
		return map;
	}

	public static MMSCRouter getInstance() {
		return instance;
	}

	public MMSCInfo getMMSC(String msisdnPrefix) {
		return routeMap.get(msisdnPrefix);
	}

	/**
	 * 将当前MMSCRouter的实例更新为指定的新实例
	 */
	public static void setInstance(MMSCRouter newInstance) {
		instance = newInstance;
	}

	private static Map<String, MMSCInfo> deepCopy(Map<String, MMSCInfo> m) {
		Map<String, MMSCInfo> result = new HashMap<String, MMSCInfo>();
		for (String key : m.keySet()) {
			result.put(key, new MMSCInfo(m.get(key)));
		}
		return result;
	}

	public Map<String, MMSCInfo> getRouteMap() {
		//做防御性拷贝
		return Collections.unmodifiableMap(deepCopy(routeMap));
	}
}
```

```java
package io.github.viscent.mtpattern.ch3.immutableobject;

/**
 * 彩信中心信息
 * 模式角色：ImmutableObject.ImmutableObject
 */
public final class MMSCInfo {
	private final String deviceID;
	private final String url;
	private final int maxAttachmentSizeInBytes;

	public MMSCInfo(String deviceID, String url, int maxAttachmentSizeInBytes) {
		this.deviceID = deviceID;
		this.url = url;
		this.maxAttachmentSizeInBytes = maxAttachmentSizeInBytes;
	}

	public MMSCInfo(MMSCInfo prototype) {
		this.deviceID = prototype.deviceID;
		this.url = prototype.url;
		this.maxAttachmentSizeInBytes = prototype.maxAttachmentSizeInBytes;
	}

	public String getDeviceID() { return deviceID; }
	public String getUrl() { return url; }
	public int getMaxAttachmentSizeInBytes() { return maxAttachmentSizeInBytes; }
}
```

```java
package io.github.viscent.mtpattern.ch3.immutableobject;

/**
 * 与运维中心（Operation and Maintenance Center）对接的类
 * 模式角色：ImmutableObject.Manipulator
 */
public class OMCAgent extends Thread {
	@Override
	public void run() {
		boolean isTableModificationMsg = false;
		String updatedTableName = null;
		while (true) {
			// 省略其它代码：从OMC的Socket读取消息并解析
			if (isTableModificationMsg) {
				if ("MMSCInfo".equals(updatedTableName)) {
					MMSCRouter.setInstance(new MMSCRouter()); // Manipulator：生成新实例
				}
			}
			// 省略其它代码
		}
	}
}
```

> [!note] 关键结论
> - `routeMap` 是 `private final`，`getRouteMap()` 返回 `Collections.unmodifiableMap(deepCopy(...))` —— 既只读又防御性复制，外部无法改内部状态。
> - 单例引用 `instance` 用 `volatile` 修饰：状态变更线程（Manipulator）创建新实例并替换引用，**读线程无需加锁即可看到最新实例**（可见性由 volatile 保证）。
> - 状态更新 = 「丢弃旧实例、换上新实例」，而非原地修改。

> [!info] 建议复习原书图表：第3章 不可变模式 的 类图与 Manipulator 时序
> 类图给出 `Client / ImmutableObject / Manipulator` 三者关系；时序图核心是「Manipulator 在状态变化时 new 一个新 ImmutableObject 并替换引用，Client 后续读取即见新状态」，核心结论是**状态变更通过「整体替换对象」而非「字段赋值」实现线程安全**。

### 3.4 Immutable Object模式的评价与实现考量

> [!note] 模式的收益
> 1. **天生线程安全**：多线程共享无需额外并发控制。
> 2. **避免锁开销**：无上下文切换、无死锁、无等待。

#### 适用场景

| 场景 | 说明 | 实现要点 |
|---|---|---|
| ① 状态变化不频繁 | 设专门线程（Manipulator 所在线程）在状态变化时创建新不可变对象；其他线程只读取 | Manipulator 对不可变对象的引用用 `volatile`，免显式锁又保可见性 |
| ② 一组相关数据需原子写 | 传统做法加锁保证原子性；用不可变对象把这组数据「组合」成一个对象，操作即天然原子 | 如同时设置坐标 `(X, Y)`：`set(double x, double y)` 不加锁可能因交错导致 x、y 不一致 |
| ③ 作为 HashMap 的 key | key 改变会导致 `hashCode` 改变，取不出 value | 不可变对象适合做 key |

> [!warning] 易错点：`set(x,y)` 不加锁的隐患（场景②）
> 若坐标 `x`、`y` 是两个独立可变字段，`set` 未被同步时，线程 A 读到新 `x` 旧 `y` 的交叉值。用不可变对象把 `(x,y)` 打包成单一属性后，**整对象替换**天然保证原子性，无需锁。

#### 实现需注意的 3 点

| # | 注意点 | 含义 |
|---|---|---|
| ① | 被建模对象状态变化**频繁** | 每次变更都 new 新对象 → GC 压力大，此时不可变模式不一定合适 |
| ② | 使用等效/近似的不可变对象 | 当完全不可变代价高时，可用「近似不可变」折中 |
| ③ | 防御性复制 | 返回内部可变对象引用时必须复制，否则不可变被破坏 |

### 3.6 Java标准库实例

> [!note] 标准库里的不可变对象
> - `java.lang.String`：经典不可变对象（拼接产生新对象）。
> - 包装类 `Integer` / `Long` 等：`final` 字段，值不可变。
> - `java.util.Collections.unmodifiableXxx(...)`：返回只读视图，是「防御性复制 / 只读包装」的工程化工具。
> - `java.time` 包（`LocalDateTime` 等）：均不可变，天然线程安全。
>
> 语料此处仅列标题「3.6 Java标准库实例 / 1、」，正文实例内容缺失，未编造。

## 第2章 保护性暂挂模式

> [!abstract] 本章主线
> **保护性暂挂模式**（Guarded Suspension）解决：**某线程执行操作前需满足特定条件（保护条件），条件不满足就先挂起等待，条件成立再继续**。本质是「条件变量 + 等待/唤醒」的封装。
> 一句话记忆：**先问「条件够不够」，不够就睡、够了再干**；把 `wait/notify` 或 `Condition.await/signal` 的细节封装进 `Blocker`，业务代码只写「保护条件 + 目标动作」。第14章告警模块直接复用本模式（见 **第14章 半同步半异步模式**）。

### 4.1 Guarded Suspension模式

> [!note] 核心定义
> 多线程常把任务拆成多部分交给不同线程协作；可能出现「线程 A 要等线程 B 完成某操作才能继续」。Guarded Suspension 的核心：**执行特定操作前若保护条件（Predicate）不满足，就暂挂该线程（进入等待），直到条件满足再继续运行**。

| 要素 | 说明 |
|---|---|
| 受保护方法 `guardedMethod` | 真正要执行的操作，**前置需要满足保护条件** |
| 保护条件 `Predicate` | 决定 `guardedMethod` 能否继续执行 |
| 挂起 / 唤醒 | 条件不满足 → 挂起；条件成立 → 唤醒继续 |

### 4.2 Guarded Suspension模式的架构

> [!abstract] 架构总览
> 核心是一个 **受保护方法**：执行真正操作前需满足保护条件；不满足时执行线程被挂起等待，条件满足才继续。

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `GuardedObject` | 含受保护方法的对象 | `guardedMethod()`（受保护方法）、`stateChange()`（改变状态并在条件成立时唤醒等待线程） |
| `GuardedAction` | 抽象目标动作，并关联其保护条件 | `call()`（表示目标动作） |
| `ConcreteGuardedAction` | 应用实现的具体动作 + 具体保护条件 | `call()` |
| `Predicate` | 抽象保护条件 | `evaluate(): boolean` |
| `ConcretePredicate` | 具体保护条件 | `evaluate(): boolean` |
| `Blocker` | 负责挂起/唤醒执行 `guardedMethod` 的线程，并执行目标操作 | `callWithGuard()` / `signalAfter()` / `signal()` / `broadcastAfter()` / `broadcast()` |

**`Blocker` 方法职责**：

| 方法 | 职责 |
|---|---|
| `callWithGuard(guardedAction)` | 执行目标操作，并暂挂当前线程直到保护条件成立 |
| `signalAfter(stateOperation)` | 执行参数动作，并唤醒本 Blocker 暂挂的**一个**线程 |
| `signal()` | 唤醒本 Blocker 暂挂的**一个**线程 |
| `broadcastAfter(stateOperation)` | 执行动作后唤醒**所有**暂挂线程 |
| `broadcast()` | 唤醒**所有**暂挂线程 |

#### 受保护方法执行时序（guardedMethod 侧）

1. 客户端调用受保护方法 `guardedMethod`；
2. `guardedMethod` 创建 `GuardedAction` 实例 `guardedAction`；
3. 以 `guardedAction` 为参调用 `Blocker.callWithGuard`；
4–5. `callWithGuard` 取保护条件 `Predicate`（`guardedAction.getGuard()`）；
6–8. **循环**判断保护条件：成立则退出循环；否则暂挂当前线程进入等待；
9–10. 条件成立后，`callWithGuard` 调 `guardedAction.call()` 执行目标动作，记录返回值；
11. `callWithGuard` 把返回值作为自己的返回值返回；
12. `guardedMethod` 返回。

#### 状态变更唤醒时序（stateChange 侧）

1. 客户端调用 `stateChange` 改变 `GuardedObject` 状态（含保护条件关心的状态）；
2. `stateChange` 创建 `Callable` 实例 `stateOperation`（封装改状态的操作）；
3. 以 `stateOperation` 为参调用 `Blocker.signalAfter`；
4–5. `signalAfter` 调 `stateOperation.call()` 改状态，记录 `shouldSignal`；
6–7. `shouldSignal` 为 true 时，调 `Condition.signal()` 唤醒一个暂挂线程；
8. `signalAfter` 返回（被暂挂线程可能已被唤醒）；
9. `stateChange` 返回。

> [!note] 关键结论
> 受保护方法本质是「**循环检查保护条件 + 不满足就 await**」；`Blocker` 把这段易错的等待/唤醒样板封装掉，应用只提供 `Predicate` 和 `GuardedAction.call()`。

### 4.3 Guarded Suspension模式实例

> [!abstract] 实战代码
> 下面给出通用框架（`Predicate` / `GuardedAction` / `Blocker` / `ConditionVarBlocker`），以及被第14章复用的 `AlarmAgent` 实战（连上告警服务器前 `sendAlarm` 必须等待）。

**接口与抽象类（模式角色：`GuardedSuspension.Predicate` / `GuardedAction`）**：

```java
package io.github.viscent.mtpattern.ch4.gs;

public interface Predicate {
	boolean evaluate();
}

public abstract class GuardedAction<V> implements Callable<V> {
	protected final Predicate guard;

	public GuardedAction(Predicate guard) {
		this.guard = guard;
	}
}
```

**`AlarmAgent`（模式角色：`Predicate` / `Blocker` / `GuardedAction`，被第14章告警模块复用）**：

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import io.github.viscent.mtpattern.ch4.gs.Blocker;
import io.github.viscent.mtpattern.ch4.gs.ConditionVarBlocker;
import io.github.viscent.mtpattern.ch4.gs.GuardedAction;
import io.github.viscent.mtpattern.ch4.gs.Predicate;
import io.github.viscent.util.Debug;
import java.util.Timer;
import java.util.TimerTask;
import java.util.concurrent.Callable;

public class AlarmAgent {
	private volatile boolean connectedToServer = false;
	// 模式角色：GuardedSuspension.Predicate
	private final Predicate agentConnected = new Predicate() {
		@Override public boolean evaluate() { return connectedToServer; }
	};
	// 模式角色：GuardedSuspension.Blocker
	private final Blocker blocker = new ConditionVarBlocker();
	private final Timer heartbeatTimer = new Timer(true);
	// 省略其它代码

	public void sendAlarm(final AlarmInfo alarm) throws Exception {
		// 可能需要等待，直到AlarmAgent连接上告警服务器
		// 模式角色：GuardedSuspension.GuardedAction
		GuardedAction<Void> guardedAction = new GuardedAction<Void>(agentConnected) {
			public Void call() throws Exception {
				doSendAlarm(alarm);
				return null;
			}
		};
		blocker.callWithGuard(guardedAction); // 条件不满足就挂起
	}

	private void doSendAlarm(AlarmInfo alarm) {
		// 省略其它代码
		Debug.info("sending alarm " + alarm);
		try { Thread.sleep(50); } catch (Exception e) {}
	}

	public void init() {
		// 省略其它代码
		Thread connectingThread = new Thread(new ConnectingTask());
		connectingThread.start();
		heartbeatTimer.schedule(new HeartbeatTask(), 60000, 2000);
	}

	protected void onConnected() {
		try {
			blocker.signalAfter(new Callable<Boolean>() {
				@Override public Boolean call() {
					connectedToServer = true;
					Debug.info("connected to server");
					return Boolean.TRUE;
				}
			});
		} catch (Exception e) { e.printStackTrace(); }
	}
	// onDisconnected / ConnectingTask / HeartbeatTask 省略
}
```

**`Blocker` 接口与 `ConditionVarBlocker` 实现**：

```java
package io.github.viscent.mtpattern.ch4.gs;

import java.util.concurrent.Callable;

public interface Blocker {
	<V> V callWithGuard(GuardedAction<V> guardedAction) throws Exception;
	void signalAfter(Callable<Boolean> stateOperation) throws Exception;
	void signal() throws InterruptedException;
	void broadcastAfter(Callable<Boolean> stateOperation) throws Exception;
}
```

```java
package io.github.viscent.mtpattern.ch4.gs;

import io.github.viscent.util.Debug;
import java.util.concurrent.Callable;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class ConditionVarBlocker implements Blocker {
	private final Lock lock;
	private final Condition condition;
	private final boolean allowAccess2Lock;

	public ConditionVarBlocker(Lock lock) { this(lock, true); }
	private ConditionVarBlocker(Lock lock, boolean allowAccess2Lock) {
		this.lock = lock;
		this.allowAccess2Lock = allowAccess2Lock;
		this.condition = lock.newCondition();
	}
	public ConditionVarBlocker() { this(false); }
	public ConditionVarBlocker(boolean allowAccess2Lock) {
		this(new ReentrantLock(), allowAccess2Lock);
	}
	public Lock getLock() {
		if (allowAccess2Lock) return this.lock;
		throw new IllegalStateException("Access to the lock disallowed.");
	}

	public <V> V callWithGuard(GuardedAction<V> guardedAction) throws Exception {
		lock.lockInterruptibly();
		V result;
		try {
			final Predicate guard = guardedAction.guard;
			while (!guard.evaluate()) {       // 用 while 防过早唤醒
				Debug.info("waiting...");
				condition.await();
			}
			result = guardedAction.call();
			return result;
		} finally {
			lock.unlock();
		}
	}

	public void signalAfter(Callable<Boolean> stateOperation) throws Exception {
		lock.lockInterruptibly();
		try {
			if (stateOperation.call()) {
				condition.signal();
			}
		} finally {
			lock.unlock();
		}
	}

	public void broadcastAfter(Callable<Boolean> stateOperation) throws Exception {
		lock.lockInterruptibly();
		try {
			if (stateOperation.call()) {
				condition.signalAll();
			}
		} finally {
			lock.unlock();
		}
	}

	public void signal() throws InterruptedException {
		lock.lockInterruptibly();
		try { condition.signal(); } finally { lock.unlock(); }
	}
}
```

> [!note] 关键结论
> `ConditionVarBlocker.callWithGuard` 用 `while (!guard.evaluate()) condition.await();` 实现「条件不满足就挂起」；`signalAfter` 在改完状态且返回 true 时才 `signal()`。这套实现被第14章 `AlarmAgent` 直接拿来用，是「模式复用」的范例。

### 4.4 Guarded Suspension模式的评价与实现考量

> [!note] 模式的收益
> 1. **关注点分离**：`Blocker` 封装等待/唤醒，避免 `Condition` 或 `wait/notify` 散落业务代码。
> 2. **高内聚**：各参与者职责单一（Predicate 管条件、GuardedAction 管动作、Blocker 管挂起唤醒），易维护。

#### 两个代价

| 代价 | 原因 | 缓解 |
|---|---|---|
| 增加 GC 负担 | 每次调用 `guardedMethod` 都 new 一个 `GuardedAction`（闭包捕获参数），占用 Eden 区 | 高频场景需注意对象生命周期 |
| 增加上下文切换 | 线程暂挂/唤醒必然引起上下文切换；若保护条件频繁不成立，线程被频繁挂起唤醒，CPU 被空耗 | 评估是否真需「等条件」，或改用非阻塞/轮询 |

### 4.4.1 内存的可见性和锁泄露（Lock leak）

| 要点 | 说明 |
|---|---|
| 可见性 | 保护条件里的变量被「读线程（`guardedMethod` 方）」和「写线程（`stateChange` 方）」同时访问，必须加锁——本模式已封装在 `Blocker` 各方法内 |
| 锁泄露 | 用 `ReentrantLock` 必须在 `finally` 中 `unlock()`；`ConditionVarBlocker` 每个方法都用 `try/finally` 保证释放 |

> [!warning] 易错点：锁必须在 finally 释放
> 忘记 `unlock()` 会锁泄露，导致其他线程永久阻塞。`ConditionVarBlocker` 所有方法都用 `try { ... } finally { lock.unlock(); }` 兜底。

### 4.4.2 线程过早被唤醒

> [!warning] 易错点：用 while 而非 if 检查条件
> `await()` / `wait()` 可能**伪唤醒（spurious wakeup）**或被 `signalAll` 唤醒但条件仍不满足。必须用 `while (!guard.evaluate())` 而非 `if`——唤醒后重新检查条件，不成立继续等。`ConditionVarBlocker` 正是这么写的。

### 4.4.3 嵌套监视器锁死

> [!warning] 易错点：用 Lock 代替 synchronized 避免嵌套锁死
> 同步代码块嵌套调用（持有外层锁再等内层条件）可能形成**嵌套监视器锁死（nested monitor lockout）**。本模式用 `ReentrantLock` + `Condition` 而非 `synchronized` 嵌套，规避该问题。

> [!info] 建议复习原书图表：第4章 Guarded Suspension 的 类图与两条时序图
> 类图给出 `GuardedObject / GuardedAction / Predicate / Blocker / ConcreteXxx` 的依赖；两条时序图分别展示「guardedMethod 等待→条件成立→执行」与「stateChange 改状态→signalAfter→唤醒」，核心结论是**等待与唤醒都经 Blocker 统一编排，条件检查用 while 兜底**。

## 第5章 两阶段终止模式

> [!abstract] 本章主线
> **两阶段终止模式**（Two-phase Termination）提供**优雅停止线程**的通用做法。Java 没有「直接停线程」的 API，且目标线程可能正处于阻塞/等待/有未完成任务。本模式把「停止」拆成**准备阶段（发信号）**和**执行阶段（检查信号并清理）**两步。
> 一句话记忆：**先通知（置标志 + interrupt 唤醒阻塞），再检查（目标线程自己决定何时停 + 清理）**。第14章 `AlarmMgr`/`AlarmSendingThread` 直接扮演 `ThreadOwner`/`ConcreteTerminatableThread`，是模式复用范例。

### 5.1 Two-phase Termination模式简介

> [!note] 为什么需要它
> - Java **没有**直接停止线程的 API；停止线程还要顾及：目标线程可能阻塞（等锁）、等待（等别的线程）、还有未处理完的任务。
> - 本模式把「停止线程」分解为**准备阶段**与**执行阶段**。

#### 准备阶段（通知目标线程准备停）

| 动作 | 说明 |
|---|---|
| ① 设置停止标志 | 置一个变量指示「可以准备停了」 |
| ② 调用 `interrupt()` | 目标线程可能处于阻塞（`wait`/`sleep`/`join`/`BlockingQueue.take`/`Lock.lockInterruptibly`/`InterruptibleChannel`）或等待态，看不到标志；`interrupt()` 使其抛 `InterruptedException` 从而侦测停止信号 |
| ③ 手工处理不响应 interrupt 的方法 | `InputStream.read`、同步 Socket I/O 不响应 interrupt，需子类在 `doTerminate` 里关 Socket 等方式中断阻塞 |

#### 执行阶段（目标线程自己决定何时停）

> [!note] 核心逻辑
> 目标线程检查准备阶段设置的**停止标志 + 中断信号**，据此决定停止时机，并在停止前做适当**清理**（`doCleanup`）。

### 5.2 Two-phase Termination模式架构

> [!abstract] 架构总览
> 模式由「线程拥有者」发起停止，经 `Terminatable` 抽象，落到可复用的 `AbstractTerminatableThread`；`TerminationToken` 作为准备阶段与执行阶段的**中介**协调两者。

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `ThreadOwner` | 目标线程的拥有者（通常是创建者，知道线程在干什么、能安全停它） | `shutdown()` |
| `Terminatable` | 可停止线程的抽象 | `terminate()`（请求停止） |
| `AbstractTerminatableThread` | 可停止线程（可复用基类） | `terminate()`（置标志 + 发信号）、`doTerminate()`（子类额外停止动作）、`doRun()`（≈`Thread.run()`）、`doCleanup()`（清理） |
| `TerminationToken` | 线程停止标志 | `toShutdown`（能否停）、`reservations: AtomicInteger`（未完成任务数，支持「处理完再停」） |
| `ConcreteTerminatableThread` | 应用子类 | 实现 `doRun()` 等 |

```text
ThreadOwner ──shutdown()──▶ Terminatable
                                 ▲
                                 │ terminate()
            AbstractTerminatableThread ──▶ TerminationToken
            #doTerminate()                      #toShutdown = false
            #doRun()                            +reservations: AtomicInteger
            #doCleanup()                        +isToShutdown() / #setToShutdown()
                                 ▲
                                 │
                           ConcreteTerminatableThread
                           +doRun()
```

#### 准备阶段时序（ThreadOwner → terminate）

1. 客户端调 `ThreadOwner.shutdown()`；
2. `shutdown()` 调目标线程 `terminate()`；
3–4. `terminate` 将 `terminationToken.toShutdown` 置 `true`；
5. `terminate` 调子类 `doTerminate()`（让子类做额外停止操作）；
6. 若 `reservations == 0`（无未处理任务，或不关心是否有），`terminate` 调目标线程 `interrupt()`；
7. `terminate` 返回；
8. `shutdown` 返回——**此时目标线程可能仍在运行**。

#### 执行阶段时序（目标线程 run 自决）

> [!note] 执行阶段逻辑
> 目标线程的 `run` 检查 `terminationToken` 的 `toShutdown` 与 `reservations` 值，并捕获 `interrupt` 抛出的异常来决定是否停；停止前调用子类 `doCleanup()`。

### 5.3 Two-phase Termination模式实战

> [!abstract] 实战场景
> 告警模块在**单独线程**运行，系统停止时若该线程未停会阻止 JVM 关闭。需优雅停止，要解决两点：①队列非空时先把已有告警发往服务器；②队列为空时 `ArrayBlockingQueue.take()` 会一直等，无法响应关闭请求。

**角色映射（复用第14章告警模块）**：
- `AlarmMgr` → `Two-phaseTermination.ThreadOwner`（同时是第14章 `AsyncTask`）
- `AlarmSendingThread` → `Two-phaseTermination.ConcreteTerminatableThread`（同时是第14章 `SyncTask`+`Queue`）

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import io.github.viscent.mtpattern.ch5.tpt.AbstractTerminatableThread;
import io.github.viscent.mtpattern.ch5.tpt.example.AlarmType;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicInteger;

public class AlarmSendingThread extends AbstractTerminatableThread {
	private final AlarmAgent alarmAgent = new AlarmAgent();
	private final BlockingQueue<AlarmInfo> alarmQueue;          // 模式角色：HalfSync/HalfAsync.Queue
	private final ConcurrentMap<String, AtomicInteger> submittedAlarmRegistry;

	public AlarmSendingThread() {
		alarmQueue = new ArrayBlockingQueue<AlarmInfo>(100);
		submittedAlarmRegistry = new ConcurrentHashMap<String, AtomicInteger>();
		alarmAgent.init();
	}

	@Override
	protected void doRun() throws Exception {
		AlarmInfo alarm = alarmQueue.take();
		terminationToken.reservations.decrementAndGet();      // 取走一个任务，未处理数 -1
		try {
			alarmAgent.sendAlarm(alarm);
		} catch (Exception e) { e.printStackTrace(); }
		if (AlarmType.RESUME == alarm.type) {
			// 从注册表删除故障告警，使其恢复后再次出现能再上报
			submittedAlarmRegistry.remove(...);
		}
	}

	public int sendAlarm(final AlarmInfo alarmInfo) {
		if (terminationToken.isToShutdown()) {
			System.err.println("rejected alarm:" + alarmInfo.getId());
			return -1;                                        // 已请求关闭 → 拒收
		}
		int duplicateSubmissionCount = 0;
		AtomicInteger prev = submittedAlarmRegistry.putIfAbsent(
		    alarmInfo.type + ':' + alarmInfo.getId() + '@' + alarmInfo.getExtraInfo(),
		    new AtomicInteger(0));
		if (null == prev) {
			terminationToken.reservations.incrementAndGet(); // 入队前，未处理数 +1
			alarmQueue.put(alarmInfo);
		} else {
			duplicateSubmissionCount = prev.incrementAndGet(); // 重复只计数
		}
		return duplicateSubmissionCount;
	}

	@Override
	protected void doCleanup(Exception exp) {
		if (null != exp && !(exp instanceof InterruptedException)) exp.printStackTrace();
		alarmAgent.disconnect();                              // 关闭连接，清理资源
	}
}
```

> [!note] reservations 的作用
> 每接收一个告警入队，`reservations + 1`；每发送一个，`reservations - 1`。`AbstractTerminatableThread.run` 据此判断是否「已无未处理任务」再决定退出——实现「处理完待处理任务后再停」。

**可复用的 `Terminatable` / `AbstractTerminatableThread` / `TerminationToken`**：

```java
package io.github.viscent.mtpattern.ch5.tpt;

public interface Terminatable {
	void terminate();
}

public abstract class AbstractTerminatableThread extends Thread implements Terminatable {
	public final TerminationToken terminationToken;

	public AbstractTerminatableThread(TerminationToken terminationToken) {
		super();
		this.setDaemon(true);
		this.terminationToken = terminationToken;
		terminationToken.register(this);
	}

	protected abstract void doRun() throws Exception;
	protected void doCleanup(Exception cause) { /* 默认空 */ }
	protected void doTerminiate() { /* 默认空 */ }

	@Override
	public void run() {
		Exception ex = null;
		try {
			for (;;) {
				// 停标志置位 且 无未处理任务 → 退出
				if (terminationToken.isToShutdown()
				    && terminationToken.reservations.get() <= 0) {
					break;
				}
				doRun();
			}
		} catch (Exception e) {
			ex = e;                  // 捕获 interrupt 异常以响应停止
		} finally {
			try { doCleanup(ex); }
			finally { terminationToken.notifyThreadTermination(this); }
		}
	}

	@Override
	public void interrupt() { terminate(); }

	@Override
	public void terminate() {
		terminationToken.setToShutdown(true);
		try { doTerminiate(); }
		finally {
			if (terminationToken.reservations.get() <= 0) {
				super.interrupt();   // 无待处理任务 → 强制中断阻塞
			}
		}
	}

	public void terminate(boolean waitUtilThreadTerminated) {
		terminate();
		if (waitUtilThreadTerminated) {
			try { this.join(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
		}
	}
}
```

```java
package io.github.viscent.mtpattern.ch5.tpt;

import java.lang.ref.WeakReference;
import java.util.Queue;
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.atomic.AtomicInteger;

public class TerminationToken {
	protected volatile boolean toShutdown = false;          // volatile 保可见性，免显式锁
	public final AtomicInteger reservations = new AtomicInteger(0);
	private final Queue<WeakReference<Terminatable>> coordinatedThreads;

	public TerminationToken() {
		coordinatedThreads = new ConcurrentLinkedQueue<WeakReference<Terminatable>>();
	}
	public boolean isToShutdown() { return toShutdown; }
	protected void setToShutdown(boolean toShutdown) { this.toShutdown = true; }
	protected void register(Terminatable thread) {
		coordinatedThreads.add(new WeakReference<Terminatable>(thread));
	}
	// 一个线程停了，顺带终止共享同一 Token 的其它线程
	protected void notifyThreadTermination(Terminatable thread) {
		WeakReference<Terminatable> wrThread;
		Terminatable otherThread;
		while (null != (wrThread = coordinatedThreads.poll())) {
			otherThread = wrThread.get();
			if (null != otherThread && otherThread != thread) {
				otherThread.terminate();
			}
		}
	}
}
```

> [!note] 关键结论
> - `terminate()`（准备阶段）置 `toShutdown=true` → 调 `doTerminiate()` → 若无待处理任务则 `interrupt()`。
> - `run()`（执行阶段）每轮先判 `toShutdown && reservations<=0` 才 `break`，否则 `doRun()`；退出前 `doCleanup`。
> - `terminate` 与 `interrupt` 互相调用，使外部无论调哪个都能触发停止。

> [!info] 建议复习原书图表：第5章 两阶段终止 的 类图与准备/执行两阶段时序图
> 类图给出 `ThreadOwner / Terminatable / AbstractTerminatableThread / TerminationToken / ConcreteTerminatableThread` 关系；两条时序图展示「shutdown→terminate→置标志→interrupt」与「run 轮询标志→break→doCleanup」，核心结论是**停止的「决定权」在目标线程自身，外部只发信号**。

### 5.4 Two-phase Termination模式的评价与实现考量

> [!warning] 易错点：停止有延迟
> 客户端调用完 `ThreadOwner.shutdown()` 后，**该线程可能仍在运行**（要等它轮询到标志、且 `reservations<=0`）。不要假设 `shutdown()` 返回即线程已死；需要「等真停」就调 `terminate(true)`（内部 `join()`）。

#### 5.4.1 线程停止标志

| 要点 | 说明 |
|---|---|
| 用 `toShutdown` 而非 `Thread.isInterrupted()` | `interrupt()` 无法保证 `isInterrupted()` 返回 true（目标线程可能捕获中断异常后清掉/重设中断状态）；自管 `volatile boolean` 更可靠 |
| `volatile` 修饰 | 保证免显式锁下的内存可见性 |
| 多线程共用一个 Token | 多个可停止线程「消费」同一队列时，队列空且不再有数据入队，应**全部停掉**——它们共享同一个 `TerminationToken`（靠 `coordinatedThreads` 弱引用队列联动停止） |

#### 5.4.2 生产者-消费者问题中的线程停止

> [!warning] 易错点：注意停止顺序
> - 消费者先停 → 生产者产出的产品没人处理；
> - 生产者先停 → 消费者空等（队列空一直 `take`）。
> - 停止消费者前要考虑：等它处理完所有待处理任务，或把任务备份。

**不关心待处理任务的生产者-消费者停止示例**（`SomeService`）：

```java
package io.github.viscent.mtpattern.ch5.tpt.example;

import io.github.viscent.mtpattern.ch5.tpt.AbstractTerminatableThread;
import java.util.Random;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class SomeService {
	private final BlockingQueue<String> queue = new ArrayBlockingQueue<String>(100);
	private final Producer producer = new Producer();
	private final Consumer consumer = new Consumer();

	private class Producer extends AbstractTerminatableThread {
		private int i = 0;
		@Override protected void doRun() throws Exception {
			queue.put(String.valueOf(i++));
			consumer.terminationToken.reservations.incrementAndGet();
		}
	}

	private class Consumer extends AbstractTerminatableThread {
		@Override protected void doRun() throws Exception {
			String product = queue.take();
			System.out.println("Processing product:" + product);
			try { Thread.sleep(new Random().nextInt(100)); }
			catch (InterruptedException e) { ; }
			finally { terminationToken.reservations.decrementAndGet(); }
		}
	}

	public void shutdown() {
		// 生产者线程先停（等其终止），再停消费者线程
		producer.terminate(true);
		consumer.terminate();
	}
	public void init() { producer.start(); consumer.start(); }
}
```

> [!note] 关键结论
> 停止顺序是**先停生产者（`terminate(true)` 等其真正结束），再停消费者**——避免消费者空等、也避免生产者继续产没人要的数据。

### 5.6 Java标准库实例

> [!note] 标准库里的两阶段终止
> `java.util.concurrent.ThreadPoolExecutor` 就是用本模式停内部工作者线程：`shutdown()` 把 `SHUTDOWN` 置 `true`（**准备阶段**）；工作者线程一直取队列任务执行，直到**队列空**才停止（**执行阶段**）。这与 `TerminationToken.reservations`「队列空才停」的思路一致。

## 第6章 承诺模式

> [!abstract] 本章主线
> **承诺模式**（Promise）是一种**异步编程模式**：先启动一个任务，立刻拿到一个「获取结果的凭据」（Promise），不等待任务完成就继续干别的；等真要结果时再调凭据的 `getResult()` 取。本质是「**先给凭证，后给结果**」，避免无谓等待、提升并发。
> 一句话记忆：**别傻等，先拿票，要结果时再凭票取**；Java 标准库的 `Future` / `FutureTask` 就是它的实现。第14章 `AsyncTask.dispatch()` 返回的 `Future<V>` 即本模式。

### 6.1 Promise模式简介

> [!note] 核心定义
> 先开始一个任务的执行，得到一个用于**获取该任务结果的凭据对象**；不必等任务执行完就能继续其他操作；等需要结果时再调凭据对象的相关方法获取 —— 避免不必要等待，增加并发性。

### 6.2 Promise模式架构

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `Promisor` | 对外暴露**返回 Promise 的异步方法**，并启动异步任务 | `compute(): Promise`（启动异步任务并返回凭据） |
| `Promise` | 包装异步任务结果的**凭据对象**；检测任务是否完成、返回/存储结果 | `getResult(): Result`、`isDone(): boolean` |
| `Result` | 异步任务的**处理结果** | — |
| `TaskExecutor` | 真正执行异步计算，并把结果写入对应 `Promise` | `run()`（执行计算） |

```text
Client ─────────────────▶ Promisor
  │                          + compute(): Promise
  │                               │ create
  │                               ↓
  │                        TaskExecutor ──create──▶ Promise
  │                               + run()              + getResult(): Result
  │                                                    + isDone(): boolean
  │                               │
  │                               ↓ (run 把结果写入)
  │                          Result ◀──────── Promise
```

#### 客户端获取结果的过程

1. 调 `Promisor.compute()`（异步方法）；
2–3. `compute` 创建 `Promise` 实例作为返回值并返回（任务在后台启动）；
4. 客户端拿 `Promise` 调 `getResult()` 取结果；**若任务未完成，`getResult()` 会阻塞**。

### 6.3 Promise模式实战代码

> [!abstract] 实战场景
> 把一批文件上传 FTP。FTP 客户端初始化很耗时：先拿到一个 FTP 的 Promise 对象，**不等待**它初始化完，就并行去数据库生成本地文件；文件生成后调 `get()` 取真实 FTP 客户端再上传——若还没初始化完，`get()` 才阻塞。

**`DataSyncTask`（Client 角色）**：

```java
public class DataSyncTask implements Runnable {
	private final Map<String, String> taskParameters;

	@Override
	public void run() {
		String ftpServer = taskParameters.get("server");
		String ftpUserName = taskParameters.get("userName");
		String password = taskParameters.get("password");

		// 先开始初始化FTP客户端实例，拿到 Promise（不等待）
		Future<FTPClientUtil> ftpClientUtilPromise = FTPClientUtil.newInstance(
		    ftpServer, ftpUserName, password);

		// 查询数据库生成本地文件（与FTP初始化并行）
		generateFilesFromDB();

		FTPClientUtil ftpClientUtil = null;
		try {
			ftpClientUtil = ftpClientUtilPromise.get(); // 要结果了：未完成则阻塞
		} catch (InterruptedException e) {
			;
		} catch (ExecutionException e) {
			throw new RuntimeException(e);
		}
		uploadFiles(ftpClientUtil);
	}
	// generateFilesFromDB / uploadFiles / retrieveGeneratedFiles 省略
}
```

**`FTPClientUtil`（同时是 Promisor 与 Result；`newInstance` 返回的 `FutureTask` 即 Promise + TaskExecutor）**：

```java
public class FTPClientUtil {
	private final FTPClient ftp = new FTPClient();

	private FTPClientUtil() {}

	public static Future<FTPClientUtil> newInstance(final String ftpServer,
	    final String userName, final String password) {
		Callable<FTPClientUtil> callable = new Callable<FTPClientUtil>() {
			@Override
			public FTPClientUtil call() throws Exception {
				FTPClientUtil self = new FTPClientUtil();
				self.init(ftpServer, userName, password);
				return self;
			}
		};
		final FutureTask<FTPClientUtil> task = new FutureTask<FTPClientUtil>(callable);
		new Thread(task).start();   // 启动异步任务
		return task;                // 返回 Promise（FutureTask）
	}

	private void init(String ftpServer, String userName, String password) throws Exception {
		// ftp.connect / login / cwd / setFileType ... 省略
	}
	public void upload(File file) throws Exception { /* ftp.storeFile ... */ }
	public void disconnect() { /* ftp.disconnect ... */ }
}
```

> [!note] 角色映射
> - `FTPClientUtil` ≈ `Promisor`（暴露异步 `newInstance`）+ `Result`（异步结果类型本身）；
> - `newInstance` 返回的 `FutureTask` ≈ `Promise`（凭据）+ `TaskExecutor`（`run` 即 `callable.call()`）；
> - 客户端编码与同步编程几乎无差别，**唯一差别**是多一步 `FutureTask.get()`。

> [!info] 建议复习原书图表：第6章 Promise 的 类图与 客户端取结果时序
> 类图标出 `Promisor / TaskExecutor / Promise / Result` 关系（`FutureTask` 一身兼 Promise+TaskExecutor）；时序图核心是「compute 立即返回 Promise → 客户端并行干别的 → get 时若未完则阻塞」，核心结论是**异步细节被封装进 Promisor，客户端几乎无感知**。

### 6.4 Promise模式的评价与实现考量

> [!note] 模式的收益
> Promise 把异步细节封装进 `Promisor`，客户端编码与同步编程差别不大（本例只多了一次 `get()` 调用），本质是「表面同步、底层异步」。

> [!tip] 用好 Promise 的关键
> 为减少 `getResult()` 阻塞的概率：**尽早调 `compute()`（异步启动），尽可能晚调 `getResult()`（真要结果时）**——给 `TaskExecutor` 留出执行异步任务的时间。

#### 6.4.1 异步方法的异常处理

> [!warning] 易错点：异步异常不在 compute 线程抛
> `compute` 是异步的，调用后任务可能还没跑、且跑在**自己的线程**里，异常无法从 `compute` 抛出。`TaskExecutor` 捕获异常后把它**记录到 Promise 的专门字段**，`getResult()` 检查该字段非 null 就抛出——JDK `FutureTask` 正是这么做的（异常被包成 `ExecutionException` 在 `get()` 时抛出）。

#### 6.4.2 轮询

> [!note] 不想阻塞就用 isDone
> 即使「尽早 compute」仍可能 `getResult` 阻塞。若场景**根本不愿阻塞**，就在 `getResult` 前用 `isDone()` 确认任务已完成。`FutureTask` 提供 `isDone()`。

#### 6.4.3 异步任务的执行

> [!warning] 易错点：别每任务都 new 线程
> 若每个异步任务都启一个独立线程，JVM 线程过多会拖垮性能。**客户端并发量大时，应改用线程池**执行 `TaskExecutor.run()`（把 `new Thread(task).start()` 换成提交给 `ExecutorService`）。

### 6.5 Promise的复用

> [!note] 标准库里的 Promise
> JDK 用 `java.util.concurrent.Future` 作为 Promise 的抽象，其实现类 **`FutureTask` 即 Promise 参与者实例**（兼具 `getResult`/`isDone` 语义与 `TaskExecutor` 职责）。第14章 `AsyncTask<V>.dispatch()` 返回 `Future<V>`，就是复用本模式。

## 第7章 生产者_消费者模式

> [!abstract] 本章主线
> **生产者-消费者模式**（Producer-Consumer）在**数据的生产者与消费者之间引入一个通道（队列）**解耦二者：生产者把产品放入通道，消费者从通道取出，各自跑在自己的线程里，处理速率互不影响。
> 一句话记忆：**生产的不等消费的，消费的不等生产的，中间一个队列隔开**；它是 **半同步半异步模式** 的底层实例（Producer=AsyncTask，Consumer=SyncTask），也是 `ThreadPoolExecutor` 的实现原型。

### 7.1 Producer-Consumer模式简介

> [!note] 核心定义
> 为避免「生产快/消费快的一方等另一方」，在生产者与消费者之间引入**通道（队列）**解耦：双方不直接交互，各自线程独立运行，处理速率互不影响。

### 7.2 Producer-Consumer模式的架构

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `Producer` | 生产者，生成「产品」存入通道 | `service()`（对外服务方法）、`put`（经 Channel 存产品） |
| `Product` | 生产的数据 / 任务 | — |
| `Channel` | 通道抽象，生产者与消费者间的**缓冲区**（可有容量限制） | `put(P)`（存入）、`take(): P`（取出） |
| `BlockQueueThread` | 基于阻塞队列的 Channel 实现 | `put`（队列满则挂起直到非满）、`take`（队列空则挂起直到非空） |
| `Consumer` | 消费者 | `dispatch()`（取产品处理） |

```text
Client ──▶ Producer ──creates──▶ Product
              │ 1..*                     │
              ↓ 1                       │ 1..*
        <<interface>> Channel ◀──────── Consumer
           + put()                        + dispatch()
           + take()
              ↑
        BlockQueueThread
           + put() / + take()
```

> [!note] 关键结论
> 通道为空时消费者仍要等生产者生产；但**二者不直接依赖/等待对方**——通过通道缓冲，处理速率快慢互不拖死对方。

### 7.3 Producer-Consumer实战

> [!abstract] 实战场景
> 文件上传到服务器并建全文索引：存文件的线程是**生产者**（产品=已落盘的文件），生成索引的线程是**消费者**（消费附件文件建索引）。

**`Channel` 接口与 `BlockingQueueChannel` 实现**：

```java
public interface Channel<P> {
	P take() throws InterruptedException;   // 从通道取一个“产品”
	void put(P product) throws InterruptedException; // 往通道存一个“产品”
}

public class BlockingQueueChannel<P> implements Channel<P> {
	private final BlockingQueue<P> queue;
	public BlockingQueueChannel(BlockingQueue<P> queue) { this.queue = queue; }
	@Override public P take() throws InterruptedException { return queue.take(); }
	@Override public void put(P product) throws InterruptedException { queue.put(product); }
}
```

**`AttachmentProcessor`（Producer + Consumer 装配）**：

```java
// 模式角色：Producer-Consumer.Producer
public class AttachmentProcessor {
	private final String ATTACHMENT_STORE_BASE_DIR = "/home/viscent/tmp/attachments/";
	// 模式角色：Producer-Consumer.Channel（容量 200 的有界队列）
	private final Channel<File> channel = new BlockingQueueChannel<File>(
	    new ArrayBlockingQueue<File>(200));
	// 模式角色：Producer-Consumer.Consumer（复用第5章两阶段终止）
	private final AbstractTerminatableThread indexingThread = new AbstractTerminatableThread() {
		@Override protected void doRun() throws Exception {
			File file = channel.take();
			try { indexFile(file); }
			catch (Exception e) { e.printStackTrace(); }
			finally { terminationToken.reservations.decrementAndGet(); }
		}
		private void indexFile(File file) throws Exception {
			Random rnd = new Random();
			try { Thread.sleep(rnd.nextInt(100)); } catch (InterruptedException e) { ; }
		}
	};

	public void init() { indexingThread.start(); }
	public void shutdown() { indexingThread.terminate(); }

	public void saveAttachment(InputStream in, String documentId, String originalFileName)
	    throws IOException {
		File file = saveAsFile(in, documentId, originalFileName);
		try {
			channel.put(file);
			indexingThread.terminationToken.reservations.incrementAndGet(); // 入队即 +1
		} catch (InterruptedException e) { ; }
	}
	// saveAsFile：写盘 + 防目录穿越攻击（校验 canonical parent），省略
}
```

> [!note] 关键结论
> 生产者 `saveAttachment` 落盘后 `channel.put(file)` 并 `reservations+1`；消费者 `doRun` `channel.take()` 后建索引，`finally` 中 `reservations-1`——与第5章两阶段终止共用 `TerminationToken` 实现「队列空再停」。

### 7.4 Producer-Consumer模式评价与实现考量

#### 7.4.1 通道积压

| 方案 | 实现 | 效果 |
|---|---|---|
| ① 有界阻塞队列 | `ArrayBlockingQueue` 作 Channel | 队列满时 `put` 挂起生产者直到队列非满——把消费压力**反弹给生产者**，自动平衡二者速率 |
| ② 带流量控制的无界队列 | `LinkedBlockingQueue` + `Semaphore` 限流 | 限制「同时往通道存产品的生产者线程数」来平衡速率，避免无界队列无限膨胀 |

**`SemaphoreBasedChannel`（带流量控制的无界通道）**：

```java
public class SemaphoreBasedChannel<P> implements Channel<P> {
	private final BlockingQueue<P> queue;
	private final Semaphore semaphore;
	public SemaphoreBasedChannel(BlockingQueue<P> queue, int flowLimit) {
		this.queue = queue;
		this.semaphore = new Semaphore(flowLimit);
	}
	@Override public P take() throws InterruptedException { return queue.take(); }
	@Override public void put(P product) throws InterruptedException {
		semaphore.acquire();           // 限流：同时最多 flowLimit 个生产者能 put
		try { queue.put(product); }
		finally { semaphore.release(); }
	}
}
```

> [!warning] 易错点：无界队列≠无成本
> 纯无界队列不反压生产者，消费慢时队列无限增长 → OOM。要么用**有界队列**自带背压（满则阻塞生产者），要么用 **Semaphore 限流**的无界队列。

#### 7.4.2 工作窃取算法

> [!note] 为什么需要
> 一个通道对应**一个**队列时，多消费者共享同一队列 → 锁竞争。一个通道对应**多个**队列时，各消费者访问自己的队列；某消费者处理完自己队列的活后，可**从其他消费者队列「窃取」产品**，避免闲置、均摊负载——这就是**工作窃取（Work Stealing）**。

**`WorkStealingEnabledChannel` / `WorkStealingChannel`**：

```java
public interface WorkStealingEnabledChannel<P> extends Channel<P> {
	P take(BlockingDeque<P> preferredQueue) throws InterruptedException;
}

public class WorkStealingChannel<T> implements WorkStealingEnabledChannel<T> {
	private final BlockingDeque<T>[] managedQueues;          // 每消费者一个受管队列
	public WorkStealingChannel(BlockingDeque<T>[] managedQueues) {
		this.managedQueues = managedQueues;
	}
	@Override public T take(BlockingDeque<T> preferredQueue) throws InterruptedException {
		BlockingDeque<T> targetQueue = preferredQueue;
		T product = null;
		if (null != targetQueue) product = targetQueue.poll(); // 先取自己队列队首
		int queueIndex = -1;
		while (null == product) {
			queueIndex = (queueIndex + 1) % managedQueues.length;
			targetQueue = managedQueues[queueIndex];
			product = targetQueue.pollLast();                 // 从其他队列队尾窃取
			if (preferredQueue == targetQueue) break;
		}
		if (null == product) {
			queueIndex = (int) (System.currentTimeMillis() % managedQueues.length);
			product = managedQueues[queueIndex].takeLast();   // 仍空则阻塞窃取
		}
		return product;
	}
	@Override public void put(T product) throws InterruptedException {
		int targetIndex = (product.hashCode() % managedQueues.length);
		managedQueues[targetIndex].put(product);              // 按 hashCode 分发
	}
	@Override public T take() throws InterruptedException { return take(null); }
}
```

**`WorkStealingExample`（装配，复用第5章两阶段终止）**：

```java
public class WorkStealingExample {
	private final WorkStealingEnabledChannel<String> channel;
	private final TerminationToken token = new TerminationToken();

	public WorkStealingExample() {
		int nCPU = Runtime.getRuntime().availableProcessors();
		int consumerCount = nCPU / 2 + 1;
		@SuppressWarnings("unchecked")
		BlockingDeque<String>[] managedQueues = new LinkedBlockingDeque[consumerCount];
		channel = new WorkStealingChannel<String>(managedQueues);
		Consumer[] consumers = new Consumer[consumerCount];
		for (int i = 0; i < consumerCount; i++) {
			managedQueues[i] = new LinkedBlockingDeque<String>();
			consumers[i] = new Consumer(token, managedQueues[i]);
		}
		for (int i = 0; i < nCPU; i++) new Producer().start();
		for (int i = 0; i < consumerCount; i++) consumers[i].start();
	}
	// Producer / Consumer 继承 AbstractTerminatableThread，doRun 调 channel.put / channel.take(workQueue)
}
```

> [!info] 建议复习原书图表：第7章 生产者-消费者 的 类图与工作窃取时序
> 类图标出 `Producer / Product / Channel / BlockQueueThread / Consumer` 关系；工作窃取时序核心是「消费者先取自己队列，空则从他人队列 `pollLast` 窃取」，核心结论是**多队列 + 窃取消除单队列锁竞争与消费者闲置**。

#### 7.4.3 线程的停止

> [!tip] 停止顺序（复用两阶段终止）
> 借助 **两阶段终止模式**：先停所有 **Producer** 工作者线程，等其全停后，再停 **Consumer** 工作者线程（避免消费者空等、也避免生产者继续产没人要的数据——呼应 5.4.2）。

### 7.5 Producer-Consumer模式的可复用实现代码

> [!note] 标准库里的生产者-消费者
> `java.util.concurrent.ThreadPoolExecutor` 即可视为本模式的**可复用实现**：内部维护的工作队列 = `Channel`，工作者线程 = `Consumer`，客户端代码 = `Producer`。提交任务即「生产」，工作者取任务即「消费」。

## 第8章 主动对象模式

> [!abstract] 本章主线
> **主动对象模式**（Active Object）是一种**异步编程模式**：把「方法的调用」和「方法的执行」解耦来提高并发性。客户端调异步方法时，调用上下文被封装成**方法请求（MethodRequest）**放入缓冲区，由专门的工作者线程取出执行——调用方与执行方不在同一线程，产生并发。
> 一句话记忆：**调用即「投任务」，执行在「后台线程」；像 `System.gc()` 一样，调完就返回、活儿稍后干**。它综合了 **Promise模式**（返回 Future）与 **线程池模式**（Scheduler≈线程池）。

### 8.1 Active Object模式简介

> [!note] 核心定义
> 通过对**方法调用**与**方法执行**解耦提高并发性。类比 `System.gc()`：客户端调 `gc()` 只是「提交一个回收任务」，JVM 的回收在专门线程上稍后执行——调用方与执行方在不同线程，从而提高并发。

### 8.2 Active Object模式架构

> [!abstract] 架构总览
> 异步方法被调用时，调用上下文（方法名 + 参数）被封装成 **MethodRequest** 存入缓冲区（ActivationQueue），由 Scheduler 的工作者线程取出执行，实现「调用与执行分离」。

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `Proxy` | 对外暴露异步方法接口 | `asyncService(): Future`（创建 MethodRequest 并提交给 Scheduler，返回 Future） |
| `MethodRequest` | 把异步方法调用封装成对象（保留方法名 + 参数） | `call()`（据上下文调 Servant 相应方法） |
| `ActivationQueue` | 缓冲区，临时存 MethodRequest | `enqueue()` / `dequeue()` |
| `Scheduler` | 把 MethodRequest 存入缓冲区，并按调度策略执行 | `dispatch()`、`enqueue(methodRequest)` |
| `Servant` | 异步方法的具体实现 | `doSomething()` |
| `Future` | 存储 / 获取异步方法执行结果 | `get()` / `set(value)` |

```text
Client ──▶ Proxy ──asyncService():Future──▶ Scheduler
              │                                   + dispatch()
              │                                   │ enqueue(methodRequest)
              │                                   ↓
              │                            ActivationQueue
              │                               + enqueue() / + dequeue()
              │      <<create>>                 ↑
        Future ◀────────────────────── MethodRequest ──call()──▶ Servant
        + get / + set                          + call()            + doSomething()
                                          ↑
                              ConcreteMethodRequestA / B
```

#### 时序（调用与执行分离）

| 步骤 | 在哪条线程 | 动作 |
|---|---|---|
| ①–⑧ | **客户端线程** | `asyncService` 创建 `Future` 作返回值 → 把调用封装成 `MethodRequest` → `Scheduler.enqueue` → 入 `ActivationQueue` → 返回 `Future`（**任务提交**完成） |
| ⑨ | 工作者线程 | Scheduler 用专门线程跑 `dispatch` |
| ⑩–⑫ | 工作者线程 | `dispatch` 调 `ActivationQueue.dequeue` 取一个 `MethodRequest` → 调其 `call` |
| ⑬–⑯ | 工作者线程 | `call` 调 `Servant` 相应方法，把返回值 `set` 到 `Future` |
| ⑰ | 工作者线程 | `call` 返回 |

> [!note] 关键结论
> 第 1–8 步在客户端线程（任务提交），第 9–17 步在 Active Object 工作者线程（任务执行）——**调用与执行彻底分属不同线程**，这正是并发来源。

> [!info] 建议复习原书图表：第8章 主动对象 的 类图与完整时序图
> 类图标出 6 个参与者及其依赖；时序图核心结论是「客户端线程只做提交（①–⑧），工作者线程只做执行（⑨–⑰）」，理解这点即掌握本模式。

### 8.3 Active Object模式实战案例解析

> [!abstract] 实战场景
> 数据库暂不可用时，把查询请求消息序列化到磁盘。磁盘 I/O 不希望阻塞 Web 服务器工作者线程（增大延时），用 Active Object 把「请求缓存」的**提交**（Web 线程）与**执行**（序列化到磁盘，Active Object 工作者线程）分离。

**`AsyncRequestPersistence`（Proxy + Servant + Scheduler + ActivationQueue 合一装配）**：

```java
// 模式角色：ActiveObject.Proxy
public class AsyncRequestPersistence implements RequestPersistence {
	private final Logger logger;
	private final AtomicLong taskTimeConsumedPerInterval = new AtomicLong(0);
	private final AtomicInteger requestSubmittedPerIterval = new AtomicInteger(0);

	// 模式角色：ActiveObject.Servant
	private final DiskbasedRequestPersistence delegate = new DiskbasedRequestPersistence();
	// 模式角色：ActiveObject.Scheduler（ThreadPoolExecutor 近似实现）
	private final ThreadPoolExecutor scheduler;

	private AsyncRequestPersistence() {
		logger = Logger.getLogger(AsyncRequestPersistence.class);
		scheduler = new ThreadPoolExecutor(1, 3, 60 * 60, TimeUnit.SECONDS,
		    // 模式角色：ActiveObject.ActivationQueue（有界队列容量 200）
		    new ArrayBlockingQueue<Runnable>(200), new ThreadFactory() {
			    @Override public Thread newThread(Runnable r) {
				    return new Thread(r, "AsyncRequestPersistence");
			    }
		    });
		scheduler.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());

		// 队列监控定时任务（每分钟打印 task count / Queue size / 耗时）
		Timer monitorTimer = new Timer(true);
		monitorTimer.scheduleAtFixedRate(new TimerTask() {
			@Override public void run() {
				logger.info("task count:" + requestSubmittedPerIterval
				    + ",Queue size:" + scheduler.getQueue().size()
				    + ",taskTimeConsumedPerInterval:" + taskTimeConsumedPerInterval.get() + " ms");
				taskTimeConsumedPerInterval.set(0);
				requestSubmittedPerIterval.set(0);
			}
		}, 0, 60 * 1000);
	}

	public static RequestPersistence getInstance() { return InstanceHolder.INSTANCE; }

	@Override
	public void store(final MMSDeliverRequest request) {
		// 模式角色：ActiveObject.MethodRequest（把调用封装成 Callable）
		Callable<Boolean> methodRequest = new Callable<Boolean>() {
			@Override public Boolean call() throws Exception {
				long start = System.currentTimeMillis();
				try { delegate.store(request); }
				finally { taskTimeConsumedPerInterval.addAndGet(System.currentTimeMillis() - start); }
				return Boolean.TRUE;
			}
		};
		scheduler.submit(methodRequest);          // ≈ Scheduler.enqueue
		requestSubmittedPerIterval.incrementAndGet();
	}
}
```

> [!note] 关键结论
> `ThreadPoolExecutor` 是 `Scheduler` 的近似实现：`submit` ≈ `enqueue`（接纳 MethodRequest 进缓冲区）；核心线程数内直接新建线程执行，超过核心线程才入阻塞队列。`Servant` = `DiskbasedRequestPersistence`（真正序列化到磁盘），`ActivationQueue` = `ArrayBlockingQueue(200)`。

### 8.4 Active Object模式的评价与实现考量

> [!note] 模式的收益
> **任务执行策略被封装在 Scheduler 内、对外不可见**，变动不影响其他代码、降低耦合。执行策略包括：①执行顺序（FIFO / LIFO / 优先级）；②可并发的任务数；③可排队等待的任务数；④过载被拒时哪个任务当「牺牲品」；⑤任务执行前后要做的操作。这意味着**执行顺序可与提交顺序不同，可单线程也可多线程**。

> [!warning] 易错点：只有「真耗时任务」才值得用
> 主动对象有 6 个参与者、中间环节多（MethodRequest 生成、入队、调度、线程上下文切换）。**只有比较耗时的任务（如 I/O）才适合把「发起」和「执行」分离**；轻量任务用它会因开销反而变慢。

#### 8.4.1 错误隔离

> [!note] 什么是错误隔离
> 一个任务失败不影响其他任务。用 `ThreadPoolExecutor` 实现 Scheduler 已自带该能力；自己实现时要在 `run` 里捕获异常，避免个别任务失败导致整个线程终止。

**`CustomScheduler`（自实现 Scheduler + 错误隔离）**：

```java
public class CustomScheduler implements Runnable {
	private LinkedBlockingQueue<Runnable> activationQueue = new LinkedBlockingQueue<Runnable>();

	@Override public void run() { dispatch(); }

	public <T> Future<T> enqueue(Callable<T> methodRequest) {
		final FutureTask<T> task = new FutureTask<T>(methodRequest) {
			@Override public void run() {
				try { super.run(); }
				catch (Throwable t) { this.setException(t); }  // 捕获所有异常，线程不挂
			}
		};
		try { activationQueue.put(task); }
		catch (InterruptedException e) { Thread.currentThread().interrupt(); }
		return task;
	}

	public void dispatch() {
		while (true) {
			Runnable methodRequest;
			try {
				methodRequest = activationQueue.take();
				methodRequest.run();
			} catch (InterruptedException e) { /* 处理 */ }
		}
	}
}
```

#### 8.4.3 缓冲区饱和策略

> [!warning] 易错点：队列满要选饱和策略
> 提交速率 > 执行速率时缓冲区积压到满，新任务被拒。无论是 JDK 还是自实现 Scheduler，需决定「牺牲品」：

| 策略 | 行为 |
|---|---|
| `AbortPolicy` | 直接抛异常 |
| `DiscardPolicy` | 静默丢弃被拒任务 |
| `DiscardOldestPolicy` | 丢弃缓冲区最老任务，重试接纳被拒任务 |
| `CallerRunsPolicy` | 在**提交方线程**中运行被拒任务（反压提交方，如 8.3 实战所用） |

> [!note] 注意
> 队列满不一定立刻拒：当 `maximumPoolSize > corePoolSize`，队列满后会新增线程执行，直到线程数达最大值才真正拒绝（呼应 **线程池模式**）。

#### 8.4.4 Scheduler空闲工作者线程清理

> [!tip] 空闲线程回收
> `ThreadPoolExecutor` 构造的第 3、4 参数（`keepAliveTime`、`unit`）规定：核心线程**之外**的线程若空闲超过该时间即被清理。

### 8.5 Active Object模式的可复用代码

> [!abstract] 基于动态代理的可复用 Proxy
> 用 JDK 动态代理把「异步方法调用」自动转发到 Servant 的 `doXxx` 方法，并交 `Scheduler` 执行，免手写每个 Proxy。

```java
public abstract class ActiveObjectProxy {
	private static class DispatchInvocationHandler implements InvocationHandler {
		private final Object delegate;
		private final ExecutorService scheduler;
		public DispatchInvocationHandler(Object delegate, ExecutorService scheduler) {
			this.delegate = delegate; this.scheduler = scheduler;
		}
		private String makeDelegateMethodName(Method method, Object[] arg) {
			String name = method.getName();
			return "do" + Character.toUpperCase(name.charAt(0)) + name.substring(1);
		}
		@Override
		public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
			Object returnValue = null;
			if (Future.class.isAssignableFrom(method.getReturnType())) {
				// 异步方法：转发到 servant 的 doXxx，提交给 scheduler
				Method delegateMethod = delegate.getClass().getMethod(
				    makeDelegateMethodName(method, args), method.getParameterTypes());
				Callable<Object> methodRequest = new Callable<Object>() {
					@Override public Object call() throws Exception {
						return delegateMethod.invoke(delegate, args);
					}
				};
				Future<Object> future = scheduler.submit(methodRequest);
				returnValue = future;
			} else {
				// 非异步方法：直接转发
				Method delegateMethod = delegate.getClass().getMethod(
				    method.getName(), method.getParameterTypes());
				returnValue = delegateMethod.invoke(delegate, args);
			}
			return returnValue;
		}
	}
	public static <T> T newInstance(Class<T> interf, Object servant, ExecutorService scheduler) {
		@SuppressWarnings("unchecked")
		T f = (T) Proxy.newProxyInstance(interf.getClassLoader(),
		    new Class[] { interf }, new DispatchInvocationHandler(servant, scheduler));
		return f;
	}
}
```

> [!note] 关键结论
> 约定：接口中返回 `Future` 的方法是异步方法，动态代理将其转发到 Servant 的 `do`+ 大写首字母方法，并 `scheduler.submit` 异步执行；返回非 `Future` 的方法直接同步转发。客户端用 `ActiveObjectProxy.newInstance(SampleActiveObject.class, servant, Executors.newCachedThreadPool())` 即可获得一个 Active Object 实例。

## 第9章 线程池模式

> [!abstract] 本章主线
> **线程池模式**（Thread Pool）的核心：**用队列缓存待处理任务，复用固定数量的工作者线程去取任务执行**。本质是用**有限资源（线程）处理无限任务**。
> 一句话记忆：**别来一个任务就 new 一个线程，先建一批线程 + 一个队列，线程循环取活干**。它是 **主动对象模式** 的 Scheduler、**半同步半异步模式** 的同步层、**生产者-消费者模式** 的底层引擎。

### 9.1 Thread Pool简介

> [!note] 核心定义
> - 用**队列**缓存待处理任务，复用**一定数量的工作者线程**取队列任务执行。
> - 本质：**用有限资源处理无限任务**。

### 9.2 Thread Pool模式架构

| 参与者 | 角色 |
|---|---|
| `ThreadPool` | 接收 / 存储任务，并管理工作者线程生命周期（`submit(task)`、`shutdown()`） |
| `Promise` | 获取对应任务结果的凭据对象（`getResult()`） |
| `WorkQueue` | 工作队列，实现任务缓存（`enqueue()` / `dequeue()`） |
| `WorkThread` | 工作者线程，负责执行任务（`run()` / `runTask()`） |

```text
Client ──▶ ThreadPool ──▶ WorkQueue
            + submit(task)     + enqueue() / + dequeue()
            + shutdown()            ↑
                 │ <<create>>       │ 1..*
                 ↓                  │
            Promise            WorkThread
            + getResult()          + run() / + runTask()
```

> [!note] 关键结论
> 客户端 `submit` 任务进 `WorkQueue`；`WorkThread` 循环 `dequeue` 执行；`Promise` 让客户端异步取结果。任务提交与执行通过队列解耦。

### 9.3 Thread Pool模式实战

> [!abstract] 实战场景
> 下发验证码短信：用 `ThreadPoolExecutor` 复用线程异步发短信，客户端 `sendVerificationSms` 提交任务即返回，不阻塞。

```java
public class SmsVerficationCodeSender {
	// 核心线程 1，最大线程 = CPU 数，空闲 60s 回收，SynchronousQueue，拒绝策略 DiscardPolicy
	private static final ExecutorService EXECUTOR = new ThreadPoolExecutor(1,
	    Runtime.getRuntime().availableProcessors(), 60, TimeUnit.SECONDS,
	    new SynchronousQueue<Runnable>(), new ThreadFactory() {
		    @Override public Thread newThread(Runnable r) {
			    Thread t = new Thread(r, "VerfCodeSender");
			    t.setDaemon(true);
			    return t;
		    }
	    }, new ThreadPoolExecutor.DiscardPolicy());

	public void sendVerificationSms(final String msisdn) {
		Runnable task = new Runnable() {
			@Override public void run() {
				int verificationCode = ThreadSpecificSecureRandom.INSTANCE.nextInt(999999);
				DecimalFormat df = new DecimalFormat("000000");
				String txtVerCode = df.format(verificationCode);
				sendSms(msisdn, txtVerCode);
			}
		};
		EXECUTOR.submit(task);   // 提交即返回，短信在工作者线程发送
	}
	private void sendSms(String msisdn, String verificationCode) { /* 省略 */ }
}
```

> [!note] 关键结论
> 复用线程避免每次发短信都 `new Thread`；`SynchronousQueue` + 最大线程数限制 + `DiscardPolicy` 组合控制资源（详见 9.4.1 / 9.4.6）。

### 9.4 Thread Pool模式的评价与考量

> [!note] 模式的收益
> 1. **抵消线程创建开销、提高响应**：工作者线程开销被平摊到它执行的全部任务上，执行的任务越多，创建开销越被抵消。
> 2. **封装线程生命周期管理**：客户端无需关心线程创建/销毁。
> 3. **减少销毁线程开销**：避免频繁创建也就避免频繁销毁。

#### 9.4.1 工作队列的选择

| 队列类型 | 行为 | 适用 |
|---|---|---|
| 有界队列（如 `ArrayBlockingQueue`） | 容量固定，满则触发拒绝/新增线程 | 需限制积压、防 OOM |
| 无界队列（如 `LinkedBlockingQueue`） | 不限制任务数，可能 JVM 溢出 | 任务占用空间/稀缺资源较少时 |
| **直接交接** `SynchronousQueue` | 不缓存（仅 1 个位置）；提交时若无空闲线程取任务则入队失败，线程池新建线程处理（未达最大前） | 想要「大队列」效果又避无界风险，但**必须限定最大线程数为合理值**，否则线程无限增长 |

> [!warning] 易错点：SynchronousQueue 必须配有限 maxPoolSize
> `SynchronousQueue` 本身不限制任务数，若 `maximumPoolSize` 设成默认 `Integer.MAX_VALUE`，工作者线程会一直增加到系统资源无法承受。

#### 9.4.2 线程池大小调校

> [!tip] 按任务类型定大小
> 用 `Runtime.getRuntime().availableProcessors()` 得 CPU 数 `N`：

| 任务类型 | 线程池大小 | 理由 |
|---|---|---|
| CPU 密集型 | `N + 1` | 多 1 个应对某线程偶发等待，继续利用 CPU |
| I/O 密集型 | 核心 `1`、最大 `N * 2` | I/O 等待不耗 CPU，可多开；但线程越多 I/O 上下文切换也越多 |
| 混合型 | `S = Ncpu * Ucpu * (1 + WT/ST)` | `Ucpu`=目标 CPU 利用率，`WT`=等待时间，`ST`=CPU 计算时间（可用 jvisualvm 测） |

#### 9.4.3 线程池监控

| 方法 | 含义 |
|---|---|
| `getPoolSize()` | 当前线程池大小 |
| `getQueue()` | 工作队列实例（可取大小） |
| `getLargestPoolSize()` | 工作者线程曾达最大数（判断 maxPoolSize 是否合理） |
| `getActiveCount()` | 当前正在执行任务的工作者线程数（近似） |
| `getTaskCount()` | 迄今接收的任务数（近似） |
| `getCompletedTaskCount()` | 迄今处理完的任务数（近似） |

#### 9.4.4 线程泄露

> [!warning] 易错点：线程只减不增
> 工作者线程越来越少通常是 `run` 方法未捕获 `RuntimeException` / `Error` 导致线程意外终止。尽管 `ThreadPoolExecutor` 已预防泄露，但若线程**一直等某个外部资源且无超时**，会永久卡住无法执行其他任务，造成泄露。务必给外部资源等待加超时。

#### 9.4.6 死锁

> [!warning] 易错点：同一线程池内任务互相等待 → 死锁
> 若任务执行中又向**同一线程池**提交依赖任务，且依赖结果才能结束：当所有线程都这样等待、而等待的任务还在队列里，无空闲线程可取 → 死锁。

**规避办法**：
1. 提交到同一线程池的应是**相互独立**的任务，而非彼此依赖的；
2. 彼此依赖的任务提交到**不同线程池**；或配置线程池：①`maximumPoolSize` 设为有限值（非 `Integer.MAX_VALUE`）；②用 `SynchronousQueue`；③用 `CallerRunsPolicy` 作饱和策略——被拒的依赖任务由**提交方当前线程自己执行**，使依赖两任务在同一线程跑完，避免死锁。

> [!info] 建议复习原书图表：第9章 线程池 的 类图与 队列/线程交互图
> 类图标出 `ThreadPool / WorkQueue / WorkThread / Promise` 关系；核心结论是「队列缓存 + 线程复用」既省开销又需谨慎选队列与配大小，否则陷入 OOM / 泄露 / 死锁。

## 第10章 线程特有存储模式

> [!abstract] 本章主线
> **线程特有存储模式**（Thread Specific Storage）通过**不共享变量**实现线程安全：为每个线程「装备」一个特有存储（可理解为每线程一个 Map），不同线程用**同一个代理（TSObjectProxy）**取到各自持有的对象实例。Java 的 `ThreadLocal` 就是这个代理。
> 一句话记忆：**不抢同一个变量，每人发一份私有的**；既免锁又免锁带来的上下文切换/死锁。`ThreadLocal` 即 `TSObjectProxy`，它持有的对象即 `TSObject`。

### 10.1 Thread Specific Storage模式简介

> [!note] 核心定义
> 线程安全/死锁等多源于**共享变量**。本模式通过**不共享**实现线程安全，避免锁开销及相关问题。
> - 最简做法：用方法私有变量，各线程访问各自变量（但不够通用，调用链深时拿不到）。
> - 通用做法：引入 **`TSObjectProxy`**（代理）作统一接入点，多个线程用同一代理获取「自己线程持有的 `TSObject`」——这正是本模式核心。
> - `ThreadLocal` 就相当于 `TSObjectProxy`。

### 10.2 Thread Specific Storage模式架构

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `Application Thread` | 客户端线程 | — |
| `TSObjectProxy` | 访问线程特有对象的代理 | `getThreadSpecific(): TSObject`、`setThreadSpecific(sso)` |
| `TSObject` | 线程特有对象（每个线程一份） | — |
| `ThreadSpecificStorage` | 线程特有存储（可理解为每线程一个 Map，存 `TSObjectProxy → TSObject` 映射） | `get(key)`、`set(key, object)` |

```text
Application Thread ──▶ TSObjectProxy ──(n..m)──▶ ThreadSpecificStorage
                         + getThreadSpecific()        + get(key) / + set(key, object)
                         + setThreadSpecific()              ↑ n*m
                                                            │
                                                       TSObject
```

> [!note] 关键结论
> - 不同线程用**同一** `TSObjectProxy` → 取到**不同**的 `TSObject` 实例；
> - 同一线程用**不同** `TSObjectProxy` → 也可取到不同 `TSObject` 实例。

#### 序列图

1. 客户端调 `TSObjectProxy.getThreadSpecific()`；
2–3. 该方法调「与当前线程关联的 `ThreadSpecificStorage`」的 `get`，得到 `TSObject`；
4. `getThreadSpecific` 把 `TSObject` 作为返回值返回；
5. 客户端调该 `TSObject` 的方法。

### 10.3 Thread Specific Storage模式实战

> [!abstract] 实战场景
> 短信验证码用强随机数 `SecureRandom`（比 `Random` 安全），但：①初始化耗时，想复用；②`nextInt` 内部调 `synchronized` 方法，多线程共享同一实例会互相等锁。于是**不共享、也不每次新建**，用线程特有存储让每个生成验证码的线程持有「且仅有一个」`SecureRandom`。

**`ThreadSpecificSecureRandom`（`ThreadLocal` 即 TSObjectProxy）**：

```java
public class ThreadSpecificSecureRandom {
	public static final ThreadSpecificSecureRandom INSTANCE = new ThreadSpecificSecureRandom();

	/*
	 * SECURE_RANDOM ≈ 模式角色：ThreadSpecificStorage.TSObjectProxy
	 * SecureRandom   ≈ 模式角色：ThreadSpecificStorage.TSObject
	 */
	private static final ThreadLocal<SecureRandom> SECURE_RANDOM = new ThreadLocal<SecureRandom>() {
		@Override protected SecureRandom initialValue() {
			SecureRandom srnd;
			try { srnd = SecureRandom.getInstance("SHA1PRNG"); }
			catch (NoSuchAlgorithmException e) { e.printStackTrace(); srnd = new SecureRandom(); }
			return srnd;
		}
	};

	private ThreadSpecificSecureRandom() {}

	public int nextInt(int upperBound) {
		SecureRandom secureRnd = SECURE_RANDOM.get();   // 取本线程持有的实例
		return secureRnd.nextInt(upperBound);
	}
	public void setSeed(long seed) {
		SECURE_RANDOM.get().setSeed(seed);
	}
}
```

> [!note] 关键结论
> 类的唯一实例 `INSTANCE` 被多线程共享，但各线程调 `nextInt` 时用的 `SecureRandom` 是**各自线程持有的**——无锁、无等待、无重复创建。`initialValue()` 实现「每个线程首次 `get` 时才建一份」。

### 10.4 Thread Specific Storage模式的评价与实现考量

> [!note] 模式的收益
> 在不使用锁的情况下实现线程安全，避免锁开销及锁引发的问题（上下文切换、死锁）。

#### 弊端

| # | 弊端 |
|---|---|
| ① | **隐藏系统结构**：`TSObjectProxy` 让客户端代码变简单，但也隐藏了对象间关系，使应用更难理解 |
| ② | **鼓励使用全局对象**：客户端通常多线程共用一个 `TSObjectProxy`，这个代理就是全局变量 |

#### 使用场景（4 类）

| 场景 | 说明 | 例子 |
|---|---|---|
| ① 非线程安全对象，又不想加锁 | 用 `ThreadLocal` 包装非线程安全对象 | 非线程安全的 `SimpleDateFormat` |
| ② 线程安全对象，但想避免其锁开销 | 即便对象本身安全，其内锁仍有开销 | 如 `SecureRandom`（实战） |
| ③ 隐式参数传递 | 避免把参数层层传透 | 把「当前用户/事务上下文」存线程特有 |
| ④ 线程特定单例 | 希望**每线程有且仅有**该类一个实例 | 同一应用线程多次调同一 `TSObjectProxy` 得到的都是同一实例 |

**场景①示例（`ThreadSpecificDateFormat`）**：

```java
public class ThreadSpecificDateFormat {
	private static final ThreadLocal<SimpleDateFormat> TS_SDF = new ThreadLocal<SimpleDateFormat>() {
		@Override protected SimpleDateFormat initialValue() { return new SimpleDateFormat(); }
	};
	public static Date parse(String timeStamp, String format) throws ParseException {
		final SimpleDateFormat sdf = TS_SDF.get();
		sdf.applyPattern(format);
		return sdf.parse(timeStamp);
	}
}
```

#### 10.4.1 线程池环境下使用 Thread Specific Storage 模式

> [!warning] 易错点：线程池下会「串数据」
> 线程池的工作者线程会执行**多个不同任务**。若某任务修改了该线程的线程特有对象，后续任务看到的就是被改过的对象——特有对象状态与「上一个任务」绑定，导致数据错乱。
> **对策**：用 `ThreadLocal.remove()` 清理线程特有对象，使其更像是「任务特有对象」——每个任务开始时重新 `initialValue`。

#### 10.4.2 内存泄露与伪内存泄露

> [!warning] 易错点：ThreadLocal 可能导致内存泄露
> 若不使用 `remove()`，线程特有对象会随线程特有存储（线程的 Map）一直存活：**线程不死 → 对象不被回收**。伪内存泄露（对象本可回收却被强引用挂着）可能恶化为真正的内存泄露（线程长期存活，如线程池核心线程）。务必在任务结束清理。

> [!info] 建议复习原书图表：第10章 线程特有存储 的 类图与序列图
> 类图标出 `Application Thread / TSObjectProxy / ThreadSpecificStorage / TSObject` 关系；序列图核心是「getThreadSpecific → 取本线程 Storage → 返回 TSObject」，核心结论是**统一接入点、按线程分流到各自的私有对象**。

## 第11章 串行线程封闭模式

> [!abstract] 本章主线
> **串行线程封闭模式**（Serial Thread Confinement）解决：并发任务涉及**非线程安全对象**，又不想加锁。核心是把多个并发任务**存入队列实现串行化**，并为这批任务创建**唯一一个工作者线程**处理——非线程安全对象只被这一个线程访问，天然无需加锁。
> 一句话记忆：**别上锁，把活都丢进一个队列、交给「唯一一条线程」串行干**；本质是用「队列那点小锁」替换「访问非线程安全对象的大锁」。与 **线程特有存储模式** 对比：后者是「每人一份」，前者是「大家共用一份但只一条线程碰」。

### 11.1 Serial Thread Confinement模式简介

> [!note] 核心定义
> - 并发任务涉及非线程安全对象、又希望免锁 → 将并发任务入队**串行化**，由**唯一工作者线程**处理。该线程独占访问非线程安全对象，无需加锁。
> - 本质：用**一个开销更小的锁（仅队列涉及的锁）** 替代 **一个可能开销更大的锁（访问非线程安全对象的锁）**。队列本身也涉锁，但比对象级锁便宜。

### 11.2 Serial Thread Confinement模式架构

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `Serializer` | 对外暴露服务接口 + 工作者线程生命周期管理；把并发调用转成任务并串行化 | `service()`（串行化并发调用）、`init()`（启动工作者线程）、`shutdown()`（停止） |
| `WorkerThread` | 唯一工作者线程，接收并提交并发任务、执行 | `submit()`（提交并串行化任务）、`dispatch()`（执行） |
| `Queue` | Serializer 与 WorkerThread 间缓冲区 | `enqueue()` / `dequeue()` |
| `NonThreadSafeObject` | 非线程安全对象（只被唯一工作者线程访问） | — |

```text
Client ──▶ Serializer ──1..1──▶ WorkerThread ──▶ Queue
            + service()           + submit()         + enqueue()/dequeue()
            + init()              + dispatch()              │
            + shutdown()          │                   1..* ↓
                                   └────────────────▶ NonThreadSafeObject
```

#### 调用顺序

1. 客户端调 `Serializer.init()` 初始化服务；
2–4. `init` 创建并启动唯一工作者线程；
5. `init` 返回；
6. 客户端调 `Serializer.service()`；
7. `service` 调工作者线程 `submit` 提交任务；
8–9. `submit` 把任务存入队列（串行化）；
10. `submit` 返回；
11. `service` 返回（客户端无需等待任务完成）；
12. 工作者线程运行；
13–14. 取队列中的任务；
15–17. 执行任务时创建并访问非线程安全对象。

### 11.3 Serial Thread Confinement模式实战

> [!abstract] 实战场景
> 从 FTP 服务器下载一批文件，用到的开源 FTP 客户端**非线程安全**（多线程共享会错乱）。既要异步（下载线程不必互等），又不想加锁（下载含网络/文件 I/O，加锁会串行化且增加上下文切换）。用本模式：所有下载任务入队，由**唯一工作者线程**串行用同一个 FTP 客户端下载。

**`MessageFileDownloader`（Serializer + WorkerThread + Queue）**：

```java
// 模式角色：SerialThreadConfiment.Serializer
public class MessageFileDownloader {
	// 模式角色：SerialThreadConfiment.WorkerThread
	private final WorkerThread workerThread;

	public MessageFileDownloader(String outputDir, String ftpServer, String userName, String password) {
		workerThread = new WorkerThread(outputDir, ftpServer, userName, password);
	}
	public void init() { workerThread.start(); }
	public void shutdown() { workerThread.terminate(); }
	public void downloadFile(String file) { workerThread.download(file); }

	// 模式角色：SerialThreadConfiment.WorkerThread
	private static class WorkerThread extends AbstractTerminatableThread {
		private final BlockingQueue<String> workQueue;        // 模式角色：Queue（容量 100）
		private final Future<FTPClient> ftpClientPromise;       // 复用了第6章 Promise
		private final String outputDir;

		public WorkerThread(String outputDir, String ftpServer, String userName, String password) {
			this.workQueue = new ArrayBlockingQueue<String>(100);
			this.outputDir = outputDir + '/';
			// FTP 客户端异步初始化（Promise 模式）
			this.ftpClientPromise = new FutureTask<FTPClient>(new Callable<FTPClient>() {
				@Override public FTPClient call() throws Exception {
					return initFTPClient(ftpServer, userName, password);
				}
			});
			new Thread((FutureTask<FTPClient>) ftpClientPromise).start();
		}

		public void download(String file) {
			try {
				workQueue.put(file);
				terminationToken.reservations.incrementAndGet();
			} catch (InterruptedException e) { ; }
		}

		@Override protected void doRun() throws Exception {
			String file = workQueue.take();
			OutputStream os = null;
			try {
				os = new BufferedOutputStream(new FileOutputStream(outputDir + file));
				ftpClientPromise.get().retrieveFile(file, os);   // 非线程安全对象只在一条线程用
			} finally {
				if (null != os) os.close();
				terminationToken.reservations.decrementAndGet();
			}
		}
		@Override protected void doCleanup(Exception cause) {
			try { ftpClientPromise.get().disconnect(); } catch (Exception e) { e.printStackTrace(); }
		}
		// initFTPClient 省略（connect/login/cwd/setFileType）
	}
}
```

**`SampleClient`（客户端）**：

```java
public class SampleClient {
	private static final MessageFileDownloader DOWNLOADER;
	static {
		DOWNLOADER = new MessageFileDownloader("/home/viscent/tmp/incoming",
		    "192.168.1.105", "datacenter", "abc123");
		DOWNLOADER.init();
	}
	public static void main(String[] args) {
		DOWNLOADER.downloadFile("abc.xml");  // 异步提交，主线程继续干别的
	}
}
```

> [!note] 关键结论
> `workQueue` 即 `Queue` 参与者；`download()` 把文件名入队即返回（异步）；唯一工作者线程 `doRun` 串行 `retrieveFile` —— **FTP 客户端非线程安全却无需锁**。同时复用了第5章两阶段终止（`reservations`）与第6章 Promise（`ftpClientPromise`）。

### 11.4 Serial Thread Confinement模式的评价与实现考量

> [!note] 模式自身的开销
> 任务串行化涉及的「进出队列」以及 Serializer 创建并提交任务对象，都有时间/空间开销。

#### 适合的两个场景

| 场景 | 说明 |
|---|---|
| ① 需要非线程安全对象，又不希望加锁 | 当「保证非线程安全所引的锁开销」>「任务经队列的锁开销」时适用 |
| ② 任务涉及 I/O，又不希望过多 I/O 线程增加上下文切换 | I/O 线程过多反而效率低（上下文切换耗资源）；用单线程处理减少切换 |

#### 任务处理结果（借 Promise）

> [!tip] 要结果就返回 Future
> 若客户端关心结果，可让 `service` 返回 `Promise`（`Future`）实例取结果。但多个客户端共享同一 Serializer → 多个线程等**同一个**工作者线程的结果；若 `WorkerThread` 处理慢、或客户端在 `service` 与取结果之间间隔太短，会等待过久。

### 11.5 Serial Thread Confinement模式的可复用实现

> [!abstract] 可复用骨架
> `AbstractSerializer<T,V>`（Serializer）+ `TerminatableWorkerThread<T,V>`（WorkerThread，复用第5章两阶段终止）+ `TaskProcessor<T,V>`。业务只需：①定义任务类型 `T`；②继承 `AbstractSerializer` 实现 `makeTask`，并定义具体服务方法（如 `downloadFile`）调父类 `service`。

```java
public abstract class AbstractSerializer<T, V> {
	private final TerminatableWorkerThread<T, V> workerThread;
	public AbstractSerializer(BlockingQueue<Runnable> workQueue, TaskProcessor<T, V> taskProcessor) {
		workerThread = new TerminatableWorkerThread<T, V>(workQueue, taskProcessor);
	}
	protected abstract T makeTask(Object... params);

	protected Future<V> service(Object... params) throws InterruptedException {
		T task = makeTask(params);
		return workerThread.submit(task);     // 返回 Promise（第6章）
	}
	public void init() { workerThread.start(); }
	public void shutdown() { workerThread.terminate(); }
}

public class TerminatableWorkerThread<T, V> extends AbstractTerminatableThread {
	private final BlockingQueue<Runnable> workQueue;
	private final TaskProcessor<T, V> taskProcessor;
	public Future<V> submit(final T task) throws InterruptedException {
		Callable<V> callable = new Callable<V>() {
			@Override public V call() throws Exception { return taskProcessor.doProcess(task); }
		};
		FutureTask<V> ft = new FutureTask<V>(callable);
		workQueue.put(ft);
		terminationToken.reservations.incrementAndGet();
		return ft;                            // 借 Promise 返回结果
	}
	@Override protected void doRun() throws Exception {
		Runnable ft = workQueue.take();
		try { ft.run(); }
		finally { terminationToken.reservations.decrementAndGet(); }
	}
}

public interface TaskProcessor<T, V> {
	V doProcess(T task) throws Exception;
}
```

> [!info] 建议复习原书图表：第11章 串行线程封闭 的 类图与调用时序
> 类图标出 `Serializer / WorkerThread / Queue / NonThreadSafeObject`；时序核心是「service→submit→入队→唯一线程取任务→访问非线程安全对象」，核心结论是**用队列小锁替换对象大锁，单线程独占非线程安全对象**。

## 第12章 主仆模式

> [!abstract] 本章主线
> **主仆模式**（Master-Slave）是**分而治之**模式：把原始任务分解为若干语义等同的子任务，由专门的工作者线程（Slave）执行；原始任务结果 = 整合各子任务结果。分治细节对提交方不可见——既提升计算效率，又实现信息隐藏。
> 一句话记忆：**一个 Master 把活拆成 N 份分给 N 个 Slave 并行干，最后把结果拼回来**；它是 **线程池模式** 的「并行扇出」形态，与 **流水线模式** 是「扇出」vs「阶段串联」的对照。

### 12.1 Master-Slave模式简介

> [!note] 核心定义
> 基于**分而治之**：原始任务分解为若干**语义等同**的子任务 → 专门工作者线程（Slave）执行 → 整合子任务结果形成原始任务结果。分治细节对客户端不可见：既提高计算效率，又信息隐藏。

### 12.2 Master-Slave模式的架构

| 参与者 | 角色 |
|---|---|
| `Master` | 原始任务的分解（`splitWork`）、子任务派发（`callSlaves`）、子任务结果合并（`combineResult`）；对外暴露 `service()` |
| `Slave` | 子任务处理（`subService()`） |

```text
client ──▶ Master ◀──2..*──▶ Slave
             + service()
             - splitWork()
             - callSlaves()   ──(subService)──▶ 各 Slave
             - combineResult()
```

#### 调用时序

1. 客户端调 `Master.service()` 提交任务；
2. `service` 调 `splitWork` 把原始任务分解成若干语义等同子任务；
3. `service` 调 `callSlaves()` 派发子任务；
4–9. `callSlaves` 逐个调各 `Slave.subService` 派发并处理；
10. `service` 调 `combineResults` 整合各子任务结果；
11. `service` 返回原始任务结果。

### 12.3 Master-Slave模式实战

> [!abstract] 实战场景
> 日志统计工具：某时段接口日志可能上千万条。以文件为单位分解任务（每 N=10000 条封顶），把若干日志文件合并为一个子任务交给专门工作者线程（Slave）执行，汇总各子任务统计得到最终结果。

**`TPSStat`（`Master` + `Worker`(Slave)）**：

```java
// 模式角色：Master-Slave.Master
private static class Master {
	private static final int NUMBER_OF_FILES_FOR_EACH_DISPATCH = 5;   // 每次派发 5 个文件
	private static final int WORKER_COUNT = Runtime.getRuntime().availableProcessors();

	public ConcurrentMap<String, AtomicInteger> calculate(BufferedReader fileNamesReader)
	    throws IOException {
		ConcurrentMap<String, AtomicInteger> repository = new ConcurrentSkipListMap<String, AtomicInteger>();
		Worker[] workers = createAndStartWorkers(repository);  // 启动 Slave 线程
		dispatchTask(fileNamesReader, workers);                // 派发子任务
		for (int i = 0; i < WORKER_COUNT; i++) {
			workers[i].terminate(true);                        // 等各 Slave 结束（两阶段终止）
		}
		return repository;                                      // combineResult：共享 repository 即结果
	}

	// 轮询负载均衡派发
	private void dispatchTask(BufferedReader fileNamesReader, Worker[] workers) throws IOException {
		String line; Set<String> fileNames = new HashSet<String>();
		int fileCount = 0; int workerIndex = -1;
		while ((line = fileNamesReader.readLine()) != null) {
			fileNames.add(line); fileCount++;
			if (0 == (fileCount % NUMBER_OF_FILES_FOR_EACH_DISPATCH)) {
				workerIndex = (workerIndex + 1) % WORKER_COUNT;   // 简单轮询
				workers[workerIndex].submitWorkload(makeReaderFrom(fileNames));
				fileNames = new HashSet<String>(); fileCount = 0;
			}
		}
		if (fileCount > 0) {
			workerIndex = (workerIndex + 1) % WORKER_COUNT;
			workers[workerIndex].submitWorkload(makeReaderFrom(fileNames));
		}
	}
	// makeReaderFrom / createAndStartWorkers 省略
}

// 模式角色：Master-Slave.Slave
private static class Worker extends AbstractTerminatableThread {
	private final ConcurrentMap<String, AtomicInteger> repository;
	private final BlockingQueue<BufferedReader> workQueue;
	public Worker(ConcurrentMap<String, AtomicInteger> repository, ...) {
		this.repository = repository;
		workQueue = new ArrayBlockingQueue<BufferedReader>(100);
	}
	public void submitWorkload(BufferedReader taskWorkload) {
		try { workQueue.put(taskWorkload); terminationToken.reservations.incrementAndGet(); }
		catch (InterruptedException e) { ; }
	}
	@Override protected void doRun() throws Exception {
		BufferedReader logFileReader = workQueue.take();
		try {
			String rec;
			while ((rec = logFileReader.readLine()) != null) {
				// 解析、按时间戳聚合计数到 repository（putIfAbsent + incrementAndGet）
			}
		} finally {
			terminationToken.reservations.decrementAndGet();
			logFileReader.close();
		}
	}
}
```

> [!note] 关键结论
> - `Master.calculate` = `splitWork`（按文件分批）+ `callSlaves`（轮询派发）+ `combineResult`（各 Slave 直接写共享 `repository`，无需再汇总）；
> - 子任务并发由 `WORKER_COUNT = CPU 数` 个 `Worker` 线程承担；`repository` 用 `ConcurrentSkipListMap` 保证多线程写入安全；
> - 复用第5章两阶段终止（`terminate(true)` 等 Slave 真正结束）。

### 12.4 Master-Slave模式的评价与实现考量

#### 应用场景

| 场景 | 说明 |
|---|---|
| ① 并行计算 | 拆分并行，提升吞吐 |
| ② 容错处理 | 原始结果 = 任意一个 Slave 的成功结果；失败的 Slave 不返回结果 |
| ③ 计算精度 | 原始结果 = 所有 Slave 中「不精确性最低」的结果（多副本取优） |

#### 模式好处

| # | 好处 |
|---|---|
| ① | 可交换性、可扩展性（换 Slave 实现、加 Slave 数量不影响 Master） |
| ② | 提升计算性能 |

#### 12.4.1 子任务的处理结果的收集

| 方式 | 做法 |
|---|---|
| 存储仓库 | Master 与 Slave 都能访问的共享结构（如 `ConcurrentHashMap` / `ConcurrentSkipListMap`），Slave 直接写、Master 最后读（本实战即用此） |
| Promise 模式 | `subService` 返回 `Future`，Master 调各 `Future.get()` 取子任务结果 |

#### 12.4.2 Slave参与者实例的负载均衡与工作窃取

> [!tip] 派发要均衡
> - 原始任务规模**事先可知**：Master 按「规模 / Slave 数」平均派发，每 Slave 子任务规模相等；
> - 规模**未知**：用负载均衡算法均衡数量。本实战用**简单轮询**（`workerIndex = (workerIndex+1) % WORKER_COUNT`）保持各 Slave 负载均衡。

#### 12.4.3 可靠性与异常处理

> [!warning] 易错点：Master 与 Slave 跨线程通信异常难捕获
> - Master 在客户端线程、Slave 在工作者线程，Slave 异常不易直接抛给 Master；
> - 若用 Promise 模式，Master 在 `Future.get()` 时即可捕获子任务失败异常；
> - 提高可靠性：Master 侦测到异常时可**自行重执行**失败子任务（让失败任务跑在客户端线程）。

> [!info] 建议复习原书图表：第12章 主仆 的 类图与派发/合并时序
> 类图标出 `Master / Slave` 关系；时序核心是「service→splitWork→callSlaves(轮询)→各 Slave.subService→combineResults」，核心结论是**分治 + 并行扇出 + 结果整合，且细节对客户端透明**。

## 第13章 流水线模式

> [!abstract] 本章主线
> **流水线模式**（Pipeline）把任务处理分解为若干**处理阶段（Stage）**，每阶段输出作为下一阶段输入，各阶段由各自的工作者线程执行。处理一批任务时，**各任务的各阶段是并行的**——单个任务仍串行，但整体各阶段并发，从而榨干多核。
> 一句话记忆：**把「一步活」拆成「多道工序」，每道工序一条线程，前道出后道进，像工厂流水线**；它是 **主仆模式** 的「阶段串联」形态（主仆是「扇出并行」，流水线是「阶段流水并行」）。

### 13.1 Pipeline模式简介

> [!note] 核心定义
> - 任务处理分解为若干**处理阶段**，每阶段输出是下一阶段输入，各阶段有各自工作者线程计算。
> - 处理一批任务时，各任务的各处理阶段**并行**。通过并行计算充分利用多核 CPU。

**单任务串行、多任务各阶段并行**（以 T1–T4、3 个阶段为例）：

```text
处理阶段1      T1      T2      T3      T4
处理阶段2              T1      T2      T3      T4
处理阶段3                      T1      T2      T3      T4
-------------------------------------------------> 时间
```

> [!note] 关键结论
> 对单个任务而言处理仍串行（依次过各阶段）；但从整体看，阶段1 在算 T2 时，阶段2 正在算 T1——**相邻阶段并行**，吞吐高于单线程串行。

### 13.2 Pipeline模式架构

> [!abstract] 架构总览
> 模式把任务处理分解为若干处理阶段，每阶段抽象为一个对象；表示阶段的对象各有工作者线程，对输入处理、把输出作为下一阶段输入。

#### 线性 vs 非线性 Pipeline

| 类型 | 结构 |
|---|---|
| 线性 Pipeline | 处理阶段1 → 处理阶段2 → 处理阶段3 → 处理阶段4（单链） |
| 非线性 Pipeline | 某阶段后分叉为多个并行阶段，再汇合。如 阶段1 → 阶段2 → ┬→ 阶段3 ┐ └→ 阶段4 ┴ → 阶段5 |

#### 参与者

| 参与者 | 角色 | 核心方法 |
|---|---|---|
| `Pipe` | 对处理阶段的抽象：含「输入 + 处理 + 输出」三元组；接收前阶段结果作为本阶段输入 | `process()`（接收并处理输入）、`init()`（初始化服务）、`shutdown()`（关闭服务） |
| `PipeContext` | 各处理阶段计算环境的抽象，主要用于**异常处理** | `handleError()` |
| `AbstractPipe` | `Pipe` 接口的抽象类实现（骨架） | — |
| `WorkerThreadPipeDecorator` | 基于工作者线程的 Pipe 实现：把输入存入队列，由指定数量工作者线程处理；自身管线程生命周期，调用 `delegate` Pipe 的方法 | — |
| `ThreadPoolPipeDecorator` | 基于线程池的 Pipe 实现：用线程池工作者线程执行各输入元素处理；同样委托 `delegate` Pipe | — |

> [!note] Decorator 思路
> `WorkerThreadPipeDecorator` / `ThreadPoolPipeDecorator` 都是**装饰器**：包裹一个真正的 `Pipe`（`delegate`），把「阶段计算」与「线程执行策略（单线程 vs 线程池）」解耦——换执行策略不改阶段逻辑。

> [!info] 建议复习原书图表：第13章 流水线 的 线性/非线性结构图与类图
> 结构图展示「单链」与「分叉汇合」两种形态；类图标出 `Pipe / PipeContext / AbstractPipe / WorkerThreadPipeDecorator / ThreadPoolPipeDecorator` 关系。语料此处仅含简介与架构，实战代码（如各 Stage 的 `process` 串联、队列衔接）原文缺失，未编造；实现可参考书中 `AbstractPipe` 把 `process` 输出交给 `nextPipe.process()` 的衔接写法。

---

## 第14章 半同步半异步模式

> [!abstract] 本章主线
> **半同步半异步模式**（Half-Sync/Half-Async）是一种**分层并发架构**：用**异步编程**承接「短平快」的客户端请求，用**同步编程**承接「耗时重」的后台任务，两层之间用**阻塞队列**解耦。
> 一句话记忆：**异步层负责快进快出、同步层负责慢慢干、队列层负责传纸条**。它本质是**生产者-消费者模式**在并发分层上的工程化落地。

---


> [!tip] 本章定位与复习建议
> 本章是「并发设计模式」收口章节之一，与前几章的**两阶段终止模式**（第 5 章）、**Guarded Suspension模式**（第 4 章）、**Promise模式**（第 6 章）强耦合——实战代码里会直接复用它们。
> 复习优先级：**先背 14.2 的三层架构与三个参与者职责，再看 14.3 告警模块如何落地，最后吃透 14.4.1 队列积压与 14.5 可复用框架的钩子方法**。

### 14.1 Half-sync/Half-async模式简介

> [!note] 核心定义
> **半同步半异步模式** = **同步任务 + 异步任务共同协作**完成一次计算：
> - 借**异步编程**提供**系统并发性**（减少等待、提升吞吐）；
> - 借**同步编程**保留**编程简单性**（同步层代码无需考虑复杂的并发控制）。

| 维度 | 同步编程 | 异步编程 |
|---|---|---|
| 代码风格 | 顺序、易读、易调试 | 回调/事件驱动、难调试 |
| 并发性 | 弱（易阻塞） | 强（非阻塞、高吞吐） |
| 本模式中的角色 | 同步任务层（干重活） | 异步任务层（接请求） |

> [!warning] 易错点：不是「一半同步一半异步」的字面均分
> 该模式**不是**把任意任务对半切。关键是**按任务耗时与层级分解**：短任务/低层任务进异步层，长任务/高层任务进同步层。分解错了（如把重活放异步层）就失去了模式价值。

### 14.2 Half-sync/Half-async模式架构

> [!abstract] 架构总览
> **半同步半异步模式**是**三层分层架构**：异步任务层 ↔ 队列层 ↔ 同步任务层。核心思想是「**把系统中的任务恰当分解，使各子任务落入合适的层次**」。

#### 三层职责划分

| 层次 | 放什么任务 | 典型例子 |
|---|---|---|
| **异步任务层** | 低级任务（如 UI 相关）或**耗时短**的任务 | 接收客户端输入、做初步处理 |
| **同步任务层** | 高级任务（如数据库访问）或**耗时长**的任务 | 真正的业务计算、I/O 上报 |
| **队列层** | 两层之间的**解耦中介**，负责数据交换 | 入队 / 出队 |

> [!note] 关键结论
> 异步任务层与同步任务层**不直接通信**，所有数据交换都经过队列层 —— 这正是「解耦」的代价与收益所在：两层可各自选用不同的并发控制策略（见 14.4）。

#### 三个参与者（Participant）

| 参与者 | 所在层 | 核心方法 | 职责 |
|---|---|---|---|
| `AsyncTask` | 异步任务层 | `dispatch()` | 接收客户端输入、初步处理、构造消息放入队列 |
| `Queue` | 队列层 | `enqueue()` / `dequeue()` | 异步层与同步层之间的通信中介 |
| `SyncTask` | 同步任务层 | `run()` | 处理队列中消息对应的计算 |

```text
Client ──▶ AsyncTask ──(dispatch)──▶ Queue ──(enqueue/dequeue)──▶ SyncTask
              +dispatch()              +enqueue()                    +run()
                                       +dequeue()                        ↑
                                           ↑____________________________│
```

> [!info] 建议复习原书图表：第14章 半同步半异步模式架构 中的 参与者类图与序列图
> 类图给出 AsyncTask / Queue / SyncTask 三者依赖方向（Client 只依赖 AsyncTask，Queue 居中解耦）；序列图给出「客户端调用 dispatch → 入队即返回 → 后台 run 出队执行」的完整时序，核心结论是**客户端线程在入队那一刻就结束，重活完全转移到后台同步线程**。

#### 序列图步骤（7 步）

1. 客户端代码调用 `AsyncTask` 的 `dispatch` 方法；
2–3. `dispatch` 对输入做**初步处理**，构造相应消息**放入队列**，随后返回；
4. `dispatch` 返回（客户端线程释放）；
5. 同步任务的 `run` 方法被 **JVM / 线程池**调用（在**后台线程**中运行）；
6–7. `run` 从队列**取消息**，并依据消息执行相应操作。

> [!warning] 易错点：谁在哪个线程跑
> `dispatch` 跑在**客户端线程**，`run` 跑在**后台线程（线程池 / JVM 调度）**。混淆这两点，就会误以为「sendAlarm 立刻把告警发到服务器」——实际它只做了计数 + 入队。

### 14.3 Half-sync/Half-async实战

> [!abstract] 实战场景
> 某系统的**告警模块**：其他模块只需调用入口类 `AlarmMgr.sendAlarm(...)` 即可上报告警；该模块负责把告警信息发往告警服务器。

#### 必须解决的两个矛盾需求

| 需求 | 特点 | 对应层 |
|---|---|---|
| ① 业务模块调用 `sendAlarm` **不受网络 I/O 影响**，尽快返回 | 网络 I/O 慢 | 异步层（快进快出） |
| ② 同一告警**重复发送达指定次数后**，只打印概要、不再打印详细日志；`sendAlarm` 需**返回当前重复次数** | 计数，快 | 异步层（计数）+ 同步层（上报） |

> [!note] 模式映射
> - `AlarmMgr` ≈ **AsyncTask**，`sendAlarm` ≈ `dispatch`；
> - 告警发送线程（`AlarmSendingThread`）≈ **SyncTask**（`run` 把告警上报服务器）；
> - `alarmQueue`（`BlockingQueue`）≈ **Queue**。

**`sendAlarm` 在业务线程中执行**，其耗时 = 计算重复次数 + 告警信息入队；真正上报服务器的慢操作在后台同步线程完成。

#### 客户端调用示例（SampleAlarmClient）

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import io.github.viscent.mtpattern.ch5.tpt.example.AlarmType;

import java.sql.Connection;

import org.apache.log4j.Logger;

public class SampleAlarmClient {
	private final static Logger logger = Logger
	    .getLogger(SampleAlarmClient.class);

	// 告警日志抑制阈值
	private static final int ALARM_MSG_SUPRESS_THRESHOLD = 10;

	static {
		// 初始化告警模块
		AlarmMgr.getInstance().init();
	}

	public static void main(String[] args) {
		SampleAlarmClient alarmClient = new SampleAlarmClient();
		Connection dbConn = null;
		try {
			dbConn = alarmClient.retrieveDBConnection();

		} catch (Exception e) {
			final AlarmMgr alarmMgr = AlarmMgr.getInstance();

			// 告警被重复发送至告警模块的次数
			int duplicateSubmissionCount;
			String alarmId = "00000010000020";
			final String alarmExtraInfo = "operation=GetDBConnection;detail=Failed to get DB connection:"
			    + e.getMessage();

			duplicateSubmissionCount = alarmMgr.sendAlarm(AlarmType.FAULT, alarmId,
			    alarmExtraInfo);
			if (duplicateSubmissionCount < ALARM_MSG_SUPRESS_THRESHOLD) {
				logger.error("Alarm[" + alarmId + "] raised,extraInfo:"
				    + alarmExtraInfo);
			} else {
				if (duplicateSubmissionCount == ALARM_MSG_SUPRESS_THRESHOLD) {
					logger.error("Alarm[" + alarmId + "] was raised more than "
					    + ALARM_MSG_SUPRESS_THRESHOLD
					    + " times, it will no longer be logged.");
				}
			}
			return;
		}

		alarmClient.doSomething(dbConn);

	}

	// 获取数据库连接
	private Connection retrieveDBConnection() throws Exception {
		Connection cnn = null;
		// 省略其它代码
		return cnn;
	}

	private void doSomething(Connection conn) {
		// 省略其它代码
	}

}
```

#### 入口类 AlarmMgr（扮演 AsyncTask）

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import io.github.viscent.mtpattern.ch5.tpt.example.AlarmType;
import io.github.viscent.util.Debug;

/**
 * 告警功能入口类。
 * 模式角色：HalfSync/HalfAsync.AsyncTask
 * 模式角色：Two-phaseTermination.ThreadOwner
 */
public class AlarmMgr {
	// 保存AlarmMgr类的唯一实例
	private static final AlarmMgr INSTANCE = new AlarmMgr();

	private volatile boolean shutdownRequested = false;

	//告警发送线程
	private final AlarmSendingThread alarmSendingThread;

	//私有构造器
	private AlarmMgr() {
		alarmSendingThread = new AlarmSendingThread();
	}

	//返回类AlarmMgr的唯一实例
	public static AlarmMgr getInstance() {
		return INSTANCE;
	}

	/**
	 * 发送告警
	 * @param type 告警类型
	 * @param id 告警编号
	 * @param extraInfo 告警参数
	 * @return 由type+id+extraInfo唯一确定的告警信息被提交的次数。-1表示告警管理器已被关闭。
	 */
	public int sendAlarm(AlarmType type, String id, String extraInfo) {
		Debug.info("Trigger alarm " + type + "," + id + ',' + extraInfo);
		int duplicateSubmissionCount = 0;
		try {
			AlarmInfo alarmInfo = new AlarmInfo(id, type);
			alarmInfo.setExtraInfo(extraInfo);
			duplicateSubmissionCount = alarmSendingThread.sendAlarm(alarmInfo);
		} catch (Throwable t) {
			t.printStackTrace();
		}

		return duplicateSubmissionCount;
	}

	public void init() {
		alarmSendingThread.start();
	}

	public synchronized void shutdown() {
		if (shutdownRequested) {
			throw new IllegalStateException("shutdown already requested!");
		}
		alarmSendingThread.terminate();
		shutdownRequested = true;
	}

}
```

#### 告警发送线程 AlarmSendingThread（扮演 SyncTask + Queue）

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicInteger;

import io.github.viscent.mtpattern.ch5.tpt.AbstractTerminatableThread;
import io.github.viscent.mtpattern.ch5.tpt.example.AlarmType;

/*
 * 告警发送线程。
 * 模式角色：HalfSync/HalfAsync.AsyncTask
 * 模式角色：Two-phaseTermination.ConcreteTerminatableThread
 */
public class AlarmSendingThread extends AbstractTerminatableThread {

	private final AlarmAgent alarmAgent = new AlarmAgent();
	
	/*
	 * 告警队列。
	 * 模式角色：HalfSync/HalfAsync.Queue
	 */
	private final BlockingQueue<AlarmInfo> alarmQueue;
	private final ConcurrentMap<String, AtomicInteger> submittedAlarmRegistry;

	public AlarmSendingThread() {
		alarmQueue = new ArrayBlockingQueue<AlarmInfo>(100);
		submittedAlarmRegistry = new ConcurrentHashMap<String, AtomicInteger>();
		alarmAgent.init();
	}

	@Override
	protected void doRun() throws Exception {
		AlarmInfo alarm;
		alarm = alarmQueue.take();
		terminationToken.reservations.decrementAndGet();

		try {
			//将告警信息发送至告警服务器
			alarmAgent.sendAlarm(alarm);
		} catch (Exception e) {
			e.printStackTrace();
		}

		/*
		 * 处理恢复告警：将相应的故障告警从注册表中删除，
		 * 使得相应故障恢复后若再次出现相同故障，该故障信息能够上报到服务器
		 */
		if (AlarmType.RESUME == alarm.type) {
			String key = AlarmType.FAULT.toString() + ':' + alarm.getId() + '@'
			    + alarm.getExtraInfo();
			submittedAlarmRegistry.remove(key);

			key = AlarmType.RESUME.toString() + ':' + alarm.getId() + '@'
			    + alarm.getExtraInfo();
			submittedAlarmRegistry.remove(key);
		}
	}

	public int sendAlarm(final AlarmInfo alarmInfo) {
		AlarmType type = alarmInfo.type;
		String id = alarmInfo.getId();
		String extraInfo = alarmInfo.getExtraInfo();

		if (terminationToken.isToShutdown()) {
			// 记录告警信息
			System.err.println("rejected alarm:" + id + "," + extraInfo);
			return -1;
		}

		int duplicateSubmissionCount = 0;
		try {
			AtomicInteger prevSubmittedCounter;
			prevSubmittedCounter = submittedAlarmRegistry.putIfAbsent(type.toString()
			    + ':' + id + '@' + extraInfo, new AtomicInteger(0));
			if (null == prevSubmittedCounter) {
				terminationToken.reservations.incrementAndGet();
				alarmQueue.put(alarmInfo);
			} else {
				// 故障未恢复，不用重复发送告警信息给服务器，故仅增加计数
				duplicateSubmissionCount = prevSubmittedCounter.incrementAndGet();
			}
		} catch (Throwable t) {
			t.printStackTrace();
		}

		return duplicateSubmissionCount;
	}

	@Override
	protected void doCleanup(Exception exp) {
		if (null != exp && !(exp instanceof InterruptedException)) {
			exp.printStackTrace();
		}
		alarmAgent.disconnect();
	}

}
```

> [!warning] 易错点：重复抑制靠 ConcurrentHashMap + AtomicInteger
> `sendAlarm` 用 `submittedAlarmRegistry.putIfAbsent(...)` 判断「是否是第一次提交」：首次提交才 `alarmQueue.put`（真正上报），重复提交只 `incrementAndGet` 计数、**不再入队**。这就是「同一故障持续存在时，服务器只收到一次，但业务侧能拿到累计次数」的实现要点。键由 `type:id@extraInfo` 拼成。

#### 连接告警服务器的 AlarmAgent（复用 Guarded Suspension）

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import io.github.viscent.mtpattern.ch4.gs.Blocker;
import io.github.viscent.mtpattern.ch4.gs.ConditionVarBlocker;
import io.github.viscent.mtpattern.ch4.gs.GuardedAction;
import io.github.viscent.mtpattern.ch4.gs.Predicate;
import io.github.viscent.util.Debug;

import java.util.Timer;
import java.util.TimerTask;
import java.util.concurrent.Callable;

/**
 * 负责连接告警服务器，并发送告警信息至告警服务器
 */
public class AlarmAgent {
	// 用于记录AlarmAgent是否连接上告警服务器
	private volatile boolean connectedToServer = false;

	// 模式角色：GuardedSuspension.Predicate
	private final Predicate agentConnected = new Predicate() {
		@Override
		public boolean evaluate() {
			return connectedToServer;
		}
	};

	// 模式角色：GuardedSuspension.Blocker
	private final Blocker blocker = new ConditionVarBlocker();

	// 心跳定时器
	private final Timer heartbeatTimer = new Timer(true);
	// 省略其它代码
	
	/**
	 * 发送告警信息
	 * @param alarm 告警信息
	 * @throws Exception
	 */
	public void sendAlarm(final AlarmInfo alarm) throws Exception {
		// 可能需要等待，直到AlarmAgent连接上告警服务器（或连接中断后重新连上服务器）
		// 模式角色：GuardedSuspension.GuardedAction
		GuardedAction<Void> guardedAction = new GuardedAction<Void>(agentConnected) {
			public Void call() throws Exception {
				doSendAlarm(alarm);
				return null;
			}
		};
		blocker.callWithGuard(guardedAction);
	}

	// 通过网络连接将告警信息发送给告警服务器
	private void doSendAlarm(AlarmInfo alarm) {
		// 省略其它代码
		Debug.info("sending alarm " + alarm);
		// 模拟发送告警至服务器的耗时
		try {
			Thread.sleep(50);
		} catch (Exception e) {
		}
	}

	public void init() {
		// 省略其它代码
		// 告警连接线程
		Thread connectingThread = new Thread(new ConnectingTask());
		connectingThread.start();
		heartbeatTimer.schedule(new HeartbeatTask(), 60000, 2000);
	}

	public void disconnect() {
		// 省略其它代码
		Debug.info("disconnected from alarm server.");
		connectedToServer = false;
	}

	protected void onConnected() {
		try {
			blocker.signalAfter(new Callable<Boolean>() {
				@Override
				public Boolean call() {
					connectedToServer = true;
					Debug.info("connected to server");
					return Boolean.TRUE;
				}
			});
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

	protected void onDisconnected() {
		connectedToServer = false;
	}

	// 负责与告警服务器建立网络连接
	private class ConnectingTask implements Runnable {
		@Override
		public void run() {
			// 省略其它代码
			// 模拟连接操作耗时
			try {
				Thread.sleep(100);
			} catch (InterruptedException e) {
				;
			}
			onConnected();
		}
	}

	/**
	 * 心跳定时任务：定时检查与告警服务器的连接是否正常，发现连接异常后自动重新连接
	 */
	private class HeartbeatTask extends TimerTask {
		@Override
		public void run() {
			// 省略其它代码
			if (!testConnection()) {
				onDisconnected();
				reconnect();
			}
		}
		private boolean testConnection() {
			// 省略其它代码
			return true;
		}
		private void reconnect() {
			ConnectingTask connectingThread = new ConnectingTask();
			// 直接在心跳定时器线程中执行
			connectingThread.run();
		}
	}
}
```

> [!info] 建议复习原书图表：第14章 半同步半异步实战 中的 告警模块类图
> 该类图展示 `AlarmMgr / AlarmSendingThread / AlarmAgent / AlarmInfo` 如何分别扮演 `AsyncTask / SyncTask(+Queue) / 外部依赖 / 消息载体`，核心结论是**一个真实模块同时复用半同步半异步、两阶段终止、Guarded Suspension 三种模式**。

### 14.4 Half-sync/Half-async模式的评价与实现考量

> [!note] 模式的收益
> 1. **并发 + 简单性兼得**：异步层提升并发性、减少等待；同步层保持顺序编程的简单性。
> 2. **提升吞吐**：低层 / 短任务放异步层，减少客户端等待。
> 3. **不损客户端性能**：高层 / 长任务放同步层，在后台慢慢干，不影响调用方。

#### 独立并发控制策略（关键优势）

> [!tip] 为什么这点是「卖点」
> 分层架构让**各层可以有各自的并发访问控制策略**。典型组合：**异步层 = 多线程（需显式锁）**，**同步层 = 单线程（无需任何并发控制即线程安全）**。

| 层 | 线程模型 | 并发控制需要 | 好处 |
|---|---|---|---|
| 异步任务层 | 多线程 | 需要（显式锁等） | 高并发接请求 |
| 同步任务层 | **单线程** | 不需要 | 可直接调用**非线程安全 API**而不引入锁 |

> [!warning] 易错点：单线程同步层 ≠ 性能差
> 「同步层单线程」常被误读为瓶颈。但本模式正是用**单线程模型换取无需加锁的线程安全**——当同步层要调用非线程安全的第三方 API、又不想引入显式锁时，这种「异步多线程 + 同步单线程」组合非常合适。瓶颈问题交给 14.4.1 的队列策略处理。

#### 14.4.1 队列积压

> [!abstract] 本节本质
> **半同步半异步模式**可视为**生产者-消费者模式**的一个实例：**AsyncTask = Producer，SyncTask = Consumer**。风险点在「同步层比异步层慢」时。

| 现象 | 原因 | 后果 |
|---|---|---|
| 队列积压 | 同步层（Consumer）处理速率 < 异步层（Producer）生产速率 | 队列增长 |
| 有界队列满 | 队列容量耗尽 | Producer 被阻塞、处理速率被迫下降 |

**队列选型对照**：

| 队列类型 | 实现类 | 隐含好处 |
|---|---|---|
| **有界队列** | `ArrayBlockingQueue` | 队列满时 Producer 需等「队列非满」，**自动降速**，间接减轻 Consumer 负担 |
| **无界队列** | `LinkedBlockingQueue` | 不会因满而反压 Producer，但可能无限增长、吃内存 |

> [!warning] 易错点：选错队列类型
> - 用**无界队列**却不做流控 → 同步层慢时队列无限膨胀，OOM 风险；
> - 用**有界队列**但容量过小 → 客户端（Producer）频繁被阻塞，吞吐反而下降。
> 结论：**优先根据「能否接受 Producer 被反压」来选**；有界队列自带背压是双刃剑。

> [!note] 根本对策
> 队列策略只是缓解，**避免同步层处理过慢**才是治本——同步层干的是真重活（如网络 I/O、DB 访问），该优化（批处理、连接池、异步 I/O）的还是得优化。

### 14.5 Half-sync/Half-async模式的可复用实现

> [!abstract] 可复用框架
> 作者给出抽象基类 `AsyncTask<V>`，把「异步层预处理 + 同步层执行 + 结果回调」固化下来，业务只需继承并实现钩子方法。返回的 `Future<V>` 即第 6 章的**Promise模式**。

#### 框架类 AsyncTask<V>

```java
public abstract class AsyncTask<V> {

	// 相当于Half-sync/Half-async模式的同步层：用于执行异步层提交的任务
	private volatile Executor executor;
	private final static ExecutorService DEFAULT_EXECUTOR;

	static {
		DEFAULT_EXECUTOR = new ThreadPoolExecutor(1, 1, 8, TimeUnit.HOURS,
		    new LinkedBlockingQueue<Runnable>(), new ThreadFactory() {

			    @Override
			    public Thread newThread(Runnable r) {
				    Thread thread = new Thread(r, "AsyncTaskDefaultWorker");
				    // 使该线程在JVM关闭时自动停止
				    thread.setDaemon(true);
				    return thread;
			    }

		    }, new RejectedExecutionHandler() {

			    /**
			     * 该RejectedExecutionHandler支持重试。
			     * 当任务被ThreadPoolExecutor拒绝时，
			     * 该RejectedExecutionHandler支持
			     * 重新将任务放入ThreadPoolExecutor
			     * 的工作队列（这意味着，此时客户端代码
			     * 需要等待ThreadPoolExecutor的队列非满）。
			     */
			    @Override
			    public void rejectedExecution(Runnable r, ThreadPoolExecutor executor) {
				    if (!executor.isShutdown()) {
					    try {
						    executor.getQueue().put(r);
					    } catch (InterruptedException e) {
						    ;
					    }
				    }
			    }

		    });
	}

	public AsyncTask(Executor executor) {
		this.executor = executor;
	}

	public AsyncTask() {
		this(DEFAULT_EXECUTOR);
	}

	public void setExecutor(Executor executor) {
		this.executor = executor;
	}

	/**
	 * 留给子类实现耗时较短的任务，默认实现什么也不做。
	 * @param params 客户端代码调用dispatch方法时所传递的参数列表
	 */
	protected void onPreExecute(Object... params) {
		// 什么也不做
	}

	/**
	 * 留给子类实现。用于实现同步任务执行结束后所需执行的操作。默认实现什么也不做。
	 * @param result 同步任务的处理结果
	 */
	protected void onPostExecute(V result) {
		// 什么也不做
	}

	protected void onExecutionError(Exception e) {
		e.printStackTrace();
	}

	/**
	 * 留给子类实现耗时较长的任务（同步任务），由后台线程负责调用。
	 * @param params 客户端代码调用dispatch方法时所传递的参数列表
	 * @return 同步任务的处理结果
	 */
	protected abstract V doInBackground(Object... params);

	/**
	 * 对外（其子类）暴露的服务方法。
	 * @param params 客户端代码传递的参数列表
	 * @return 可借以获取任务处理结果的Promise（参见第6章，Promise模式）实例。
	 */
	protected Future<V> dispatch(final Object... params) {
		FutureTask<V> ft = null;

		// 进行异步层初步处理
		onPreExecute(params);

		Callable<V> callable = new Callable<V>() {
			@Override
			public V call() throws Exception {
				V result;
				result = doInBackground(params);
				return result;
			}

		};

		ft = new FutureTask<V>(callable) {

			@Override
			protected void done() {
				try {
					onPostExecute(this.get());
				} catch (InterruptedException e) {
					onExecutionError(e);
				} catch (ExecutionException e) {
					onExecutionError(e);
				}
			}

		};

		// 提交任务到同步层处理
		executor.execute(ft);

		return ft;
	}

}
```

#### 框架要点拆解

| 要素 | 说明 |
|---|---|
| `executor` 实例变量 | 相当于模式中的 **SyncTask 参与者**，负责执行 `doInBackground` 里的同步任务 |
| `dispatch(...)` | 先 `onPreExecute`（异步层短任务），再把 `doInBackground` 包装成 `Callable` 提交给 `executor`，最后返回 `Future<V>` |
| 返回 `Future<V>` | 即**Promise 模式**，调用方可凭它异步取结果（第 6 章） |
| `DEFAULT_EXECUTOR` | `ThreadPoolExecutor(1, 1, 8, TimeUnit.HOURS, LinkedBlockingQueue, 守护线程工厂, 可重试拒绝处理器)` |
| 拒绝策略 | 队列满时不丢弃，而是 `executor.getQueue().put(r)` **阻塞重试**——意味着客户端需等队列非满 |

> [!warning] 易错点：默认 Executor 是单线程 + 无界队列
> `DEFAULT_EXECUTOR` 的 `corePoolSize=maxPoolSize=1`、**队列无界**（`LinkedBlockingQueue`）。即默认同步层是**单线程串行**处理——这正是 14.4「同步层单线程」的框架级体现；同时无界队列意味着默认**无背压**（呼应 14.4.1 选型权衡）。高并发需自行传入更大的 `Executor`。

#### 钩子方法（留给子类实现）

| 钩子 | 执行线程 | 用途 |
|---|---|---|
| `onPreExecute(Object...)` | 客户端线程（dispatch 内） | 耗时短的预处理 |
| `doInBackground(Object...)` | 后台线程（executor） | **耗时长的同步任务**，必须实现 |
| `onPostExecute(V)` | 后台线程（任务 done 时） | 任务结束后的收尾 |
| `onExecutionError(Exception)` | 后台线程 | 异常处理 |

#### 子类与调用示例（SampleAsyncTask / XAsyncTask）

```java
package io.github.viscent.mtpattern.ch14.hsha.example;

import java.util.LinkedList;
import java.util.List;
import java.util.concurrent.Future;

import io.github.viscent.mtpattern.ch14.hsha.AsyncTask;
import io.github.viscent.util.Debug;

public class SampleAsyncTask {

	public static void main(String[] args) {
		XAsyncTask task = new XAsyncTask();
		List<Future<String>> results = new LinkedList<Future<String>>();

		try {
			results.add(task.doSomething("Half-sync/Half-async", 1));
			results.add(task.doSomething("Pattern", 2));

			for (Future<String> result : results) {
				Debug.info(result.get());
			}

			Thread.sleep(200);
		} catch (Exception e) {
			e.printStackTrace();
		}

	}

	private static class XAsyncTask extends AsyncTask<String> {

		@Override
		protected String doInBackground(Object... params) {
			String message = (String) params[0];
			int sequence = (Integer) params[1];
			Debug.info("doInBackground:" + message);
			return "message " + sequence + ":" + message;
		}

		@Override
		protected void onPreExecute(Object... params) {
			String message = (String) params[0];
			int sequence = (Integer) params[1];
			Debug.info("onPreExecute:[" + sequence + "]" + message);
		}

		public Future<String> doSomething(String message, int sequence) {
			if (sequence < 0) {
				throw new IllegalArgumentException("Invalid sequence:" + sequence);
			}
			return this.dispatch(message, sequence);
		}
	}
}
```

> [!tip] 使用套路记忆
> 业务类继承 `AsyncTask<V>` → 实现 `doInBackground`（重活）和可选的 `onPreExecute` → 暴露一个语义化方法（如 `doSomething`）内部调 `dispatch` → 拿到 `Future` 异步取结果。短活在主线程、长活在后台线程，天然贴合半同步半异步。

---


---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **不可变模式**满足线程安全的 4 个条件是什么？为什么 `final` 字段能保证「初始化安全」？
> 2. 不可变对象适合哪 3 类场景？状态频繁变化时为何反而不合适？
> 3. **保护性暂挂模式**的 6 个参与者各自职责？`Blocker` 封装了什么？
> 4. 为什么保护条件检查必须用 `while` 而非 `if`？`ReentrantLock` 为何必须在 `finally` 释放？
> 5. **两阶段终止模式**「准备阶段」做了哪两件事（置标志 + interrupt）？为什么 `run` 里还要判 `reservations<=0` 才停？
> 6. 为什么停标志用 `volatile boolean toShutdown` 而非 `Thread.isInterrupted()`？生产者-消费者停止顺序为何「先停生产者再停消费者」？
> 7. **承诺模式**的 4 个参与者？异步任务抛的异常为何不在 `compute` 线程抛、而是被 `FutureTask.get()` 包成 `ExecutionException`？
> 8. 用好 Promise 的关键口诀「尽早 compute、尽可能晚 getResult」是为了减少什么？
> 9. **生产者-消费者模式**中，有界队列（`ArrayBlockingQueue`）相比无界队列的「隐含好处」是什么？`SemaphoreBasedChannel` 如何实现流量控制？
> 10. 工作窃取算法（Work Stealing）解决什么问题？消费者从他人队列的哪一端「窃取」？
> 11. **主动对象模式**的 6 个参与者？时序中第 1–8 步在哪条线程、第 9–17 步在哪条线程？
> 12. 主动对象缓冲区饱和的 4 种策略（Abort/Discard/DiscardOldest/CallerRuns）分别什么行为？
> 13. **线程池模式**中 `SynchronousQueue` 作工作队列时必须配什么？CPU 密集 / I/O 密集的线程池大小公式分别是什么？
> 14. 线程池「同一池内任务互相等待」为何会死锁？如何用 `CallerRunsPolicy` + `SynchronousQueue` + 有限 maxPoolSize 规避？
> 15. **线程特有存储模式**中 `ThreadLocal` 相当于哪个参与者？线程池环境下为何会「串数据」，对策是什么？
> 16. 线程特有存储的「伪内存泄露」是怎么产生的？为何线程池核心线程会把它恶化成真泄露？
> 17. **串行线程封闭模式**与线程特有存储的本质区别？它用「队列小锁」替换了什么「大锁」？
> 18. **主仆模式**的「分而治之」三步（splitWork / callSlaves / combineResult）？子任务结果收集的两种方式（仓库 vs Promise）？
> 19. **流水线模式**中单个任务与整体各阶段分别是否并行？线性 vs 非线性 Pipeline 的区别？`WorkerThreadPipeDecorator` 与 `ThreadPoolPipeDecorator` 是什么设计？
> 20. 横向对比：**承诺** vs **主动对象模式**（谁返回 Future、谁解耦调用与执行）；**主仆模式** vs **流水线模式**（扇出并行 vs 阶段流水）；**线程特有存储模式** vs **串行线程封闭模式**（每人一份 vs 共用一份单线程碰）。


> **第14章 半同步半异步模式：**
> 1. **半同步半异步模式**由哪三层组成？各自放什么类型的任务？
> 2. 三个参与者 `AsyncTask` / `Queue` / `SyncTask` 的核心方法分别是什么、各在哪一层？
> 3. `dispatch` 跑在哪个线程？`run`（同步层任务）又跑在哪个线程？
> 4. 序列图 7 步里，客户端线程在哪一步就「释放」了？
> 5. 告警实战中 `AlarmMgr.sendAlarm` 为什么能「尽快返回」？它真正把告警发到服务器了吗？
> 6. 重复告警抑制（只上报一次、但返回累计次数）靠哪两个并发工具实现？
> 7. 为什么说本模式可视为**生产者-消费者模式**的实例？AsyncTask 与 SyncTask 分别扮演谁？
> 8. 队列积压时，有界队列（`ArrayBlockingQueue`）相比无界队列（`LinkedBlockingQueue`）的「隐含好处」是什么？代价又是什么？
> 9. 14.4 提到的「独立并发控制策略」具体指什么？为什么同步层能用单线程模型保证线程安全？
> 10. 可复用框架 `AsyncTask<V>` 中，哪个字段相当于 SyncTask 参与者？`dispatch` 的返回值是哪一章的什么模式？
> 11. `DEFAULT_EXECUTOR` 的线程数和队列类型分别是什么？这带来什么隐含限制？
> 12. 框架提供了哪 4 个钩子方法？其中哪个是 abstract、必须在子类实现？

## 相关笔记

- **不可变模式**
- **Guarded Suspension模式**
- **两阶段终止模式**
- **Promise模式**
- **生产者-消费者模式**
- **主动对象模式**
- **线程池模式**
- **线程特有存储模式**
- **串行线程封闭模式**
- **主仆模式**
- **流水线模式**
- **半同步半异步模式**
- **ThreadLocal**
- **Future**
- **阻塞队列**
- **Executor**
- **线程安全**
- **并发控制**
- **工作窃取**
- **分而治之**

