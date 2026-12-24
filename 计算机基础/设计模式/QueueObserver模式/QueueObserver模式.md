---
title: "QueueObserver模式（观察者 + 异步队列源码示例）"
source: "219b69bfc99bd8bc.txt; 6354bb984e149d36.txt; 9754ac57f4bae884.txt; d9a0c55f193833b1.txt; f7ee62c7f64d5a6e.txt; 23693a8abb24fed8.txt"
author: ""
tags:
  - 设计模式
  - 计算机基础
  - 行为型模式
  - 观察者模式
  - 生产者消费者
  - 阻塞队列
  - Java并发
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 4407
---

# QueueObserver模式（观察者 + 异步队列源码示例）

> [!abstract] 这篇 demo 解决什么问题
> 标准的 JDK `Observer`/`Observable` 是**同步通知**：被观察者调 `notifyObservers()` 时，**会串行走完所有观察者的 `update()` 才返回**。如果观察者里有慢操作（本例每个 `update` 睡 **3 秒**），整个发布端就被拖死。
> 本 demo 的解法：在两者中间**插一层 `ObserverQueue`**（一个同时 `extends Observable` + `implements Observer, Runnable` 的队列）：
> ```
> MyObservable ──notify──> ObserverQueue ──(独立线程)──> Observer1 / Observer2 / Observer3
>                          （入队即返回）        （后台慢慢消费）
> ```
> `Main` 注释第 16-19 行把这个效果总结得很准：**"加入 ObserverQueue，使 MyObservable 的 notify 方法无需等待 3 个观察者的 update 方法结束，但是其他 3 个 Observer 仍然按照每个睡眠 3 秒依次运行，一共需要 9 秒。"**
> 它就是**观察者模式 + 生产者-消费者队列**，本质与 **半同步半异步模式** 同源：**发布线程（异步层）不等待，队列层缓冲，消费线程（同步层）慢慢跑**。

> [!tip] 阅读顺序
> `MyObservable`（被观察者）→ `Observer1/2/3`（**三个文件几乎一模一样**）→ `ObserverQueue`（**本篇灵魂，注意它一身兼三职**）→ `Main`（`test1` 是改造前、`test2` 是改造后，**务必对着读**）。

---

## 一、文件清单与角色对照

| 源文件 | 角色 | 关键成员 |
|---|---|---|
| `MyObservable.java` | **ConcreteSubject（具体被观察者）** | `extends Observable`;`changeInstate(String)` |
| `Observer1.java` | **ConcreteObserver** | `update()` 睡 3 秒后打印;`attachObservable()` |
| `Observer2.java` | **ConcreteObserver** | 同上，打印 `"Observer2: "` |
| `Observer3.java` | **ConcreteObserver** | 同上，打印 `"Observer3: "` |
| `ObserverQueue.java` | **中间的队列层**（一身三职） | `extends Observable` + `implements Observer, Runnable`;`run()` / `update()` / `get()` / `attachObservable()` |
| `Main.java` | Client | `test1`（同步版）/`test2`（队列版）;`main` **只调用 `test2`** |

> [!note] `ObserverQueue` 为什么一身兼三职？（源码注释第 6 行说得很清楚）
> > **"继承 Observable 相对于 3 个 Observer，实现 Observer 相对于 MyObservable"**
>
> | 身份 | 面向谁 | 作用 |
> |---|---|---|
> | `extends Observable` | 面向下游 `Observer1/2/3` | **它是它们的被观察者** —— 自己 `setChanged()` + `notifyObservers(o)` |
> | `implements Observer` | 面向上游 `MyObservable` | **它是它的观察者** —— `update()` 里**只做入队**（极快） |
> | `implements Runnable` | 面向自己的线程 | `run()` 里循环取消息、分发给下游三个观察者 |

> [!warning] 顺带一个时代背景
> `java.util.Observable` / `java.util.Observer` **自 Java 9 起已被标记为 deprecated**（官方推荐改用 `PropertyChangeListener` 或 `java.util.concurrent.Flow`）。
> 本 demo 用它们没问题（仍能编译运行），但**新项目不要照抄这套 API**。

---

## 二、MyObservable.java

```java
import java.util.Observable;
public class MyObservable extends Observable {
	private String inState;
	
	public MyObservable(String inState) {
		this.inState = inState;
	}
		
	
	public void changeInstate(String newState) {
		if (!newState.equals(inState)) {
			this.inState = newState;
			//setChanged()后notifyObservers()才生效
			setChanged();
		}
		notifyObservers();
		System.out.println("Finished");
	}	

}
```

**要点解读 —— 逐行**

| 行 | 代码 | 说明 |
|---|---|---|
| 3 | `private String inState;` | 被观察者的"状态" |
| 5-7 | 构造器 | 注入初始状态（`Main` 里传 `"A"`）|
| 10 | `if (!newState.equals(inState))` | **只有状态真的变了**才更新并 `setChanged()` |
| 13 | `setChanged();` | **JDK Observable 的关键约定**：不先 `setChanged()`，接下来的 `notifyObservers()` **什么都不做**（源码注释也写了这句）|
| 15 | `notifyObservers();` | **无参版本** ⇒ 传给观察者的 `arg` 是 **`null`** ⚠️ 这决定了三个 Observer 打印出来的是 `null` |
| 16 | `System.out.println("Finished");` | 在 notify **之后**打印 —— **它是判断"同步还是异步"的探针**（见第六节）|

> [!warning] 易错点 1：状态没变 ⇒ 不会有任何通知
> ```java
> mo.changeInstate("A");   // 状态本来就是 "A" → 不进 if → 不 setChanged()
>                           // → notifyObservers() 内部发现 changed==false，直接 return，什么都不做
> ```
> 这是 JDK `Observable` 的硬性行为。想**无论如何都通知**，就把 `setChanged()` 挪到 `if` 外面。

> [!warning] 易错点 2：`changeInstate(null)` 会 NPE
> `newState.equals(inState)` —— `newState` 在前，若传 `null` 立刻 NullPointerException。应写成 `inState.equals(newState)` 或用 `Objects.equals`。

> [!note] `Main` 里初始状态是 `"A"`，调用 `changeInstate("B")` ⇒ **状态确实变了** ⇒ `setChanged()` 生效 ⇒ 正常通知。
> 但注意 **`notifyObservers()` 是无参的**，所以 **`arg == null`** ⇒ 下游打印的是 **`Observer1: null`**，不是 `"Observer1: B"`。**这是个很容易看错的点。**

---

## 三、Observer1.java / Observer2.java / Observer3.java

```java
import java.util.Observer;
import java.util.Observable;
public class Observer1 implements Observer {		
	public void update (Observable o, Object arg) {
		//耗时逻辑
		try {
		       Thread.sleep(3000);
		 } catch (InterruptedException ex) {}
	    System.out.println("Observer1: "+arg) ;		

	}
	
	public void attachObservable(Observable watched) {
		watched.addObserver(this);
	}
}
```

```java
import java.util.Observer;
import java.util.Observable;
public class Observer2 implements Observer {		
	public void update (Observable o, Object arg) {
		//耗时逻辑
		 try {
		       Thread.sleep(3000);
		   } catch (InterruptedException ex) {}
	      System.out.println("Observer2: "+arg) ;		

	}
	
	public void attachObservable(Observable watched) {
		watched.addObserver(this);
	}
}
```

```java
import java.util.Observer;
import java.util.Observable;
public class Observer3 implements Observer {		
	public void update (Observable o, Object arg) {
		//耗时逻辑
		try {
		       Thread.sleep(3000);
		} catch (InterruptedException ex) {}
	    System.out.println("Observer3: "+arg) ;		

	}
	
	public void attachObservable(Observable watched) {
		watched.addObserver(this);
	}
		
}
```

**要点解读（三个文件合并讲，因为它们几乎一字不差）**

| 要素 | 说明 |
|---|---|
| `implements Observer` | 实现 JDK 的 `update(Observable o, Object arg)` 回调 |
| `Thread.sleep(3000)` | **故意模拟 3 秒的耗时业务逻辑** —— 这是整篇 demo 要解决的问题本身。三个都睡 3 秒 |
| `System.out.println("ObserverN: " + arg)` | 打印观察者编号 + 参数。**由于上游 `notifyObservers()` 无参，`arg` 是 `null`** |
| `attachObservable(Observable watched)` | **三个观察者都自定义的辅助方法**：把自己注册到目标被观察者上（`watched.addObserver(this)`）。**这不是 `Observer` 接口要求的方法**，是 demo 自己加的语法糖 |
| `catch (InterruptedException ex) {}` | **空 catch**，既不处理也不恢复中断标志 —— 与 `31-同步异步混合模式` 那篇一样的坏习惯 |

> [!note] 三份文件的**唯一实质差异**是类名与那行打印的字符串（`"Observer1: "` / `"Observer2: "` / `"Observer3: "`）。这属于**为演示而刻意复制**，生产代码里显然不该这么写。

> [!warning] `arg` 为什么是 null？（三个文件都受影响）
> 打印语句是 `"Observer1: " + arg`。而 `MyObservable.changeInstate()` 调的是 **`notifyObservers()`（无参）**。
> `Observable` 的语义是：无参版等同于 `notifyObservers(null)` ⇒ observer 收到的 `arg == null`。
> ⇒ **实际打印出来是 `Observer1: null`**。
> 想让它打印 `"B"`，要改两处之一：① `MyObservable` 改成 `notifyObservers(newState)`;② Observer 里改用 `((MyObservable)o)` 拿它自己的状态。

---

## 四、ObserverQueue.java（本篇核心）

```java
import java.util.Observable;
import java.util.Observer;
import java.util.LinkedList;
import java.util.List;
/*
  继承Observable相对于3个Observer,实现Observer相对于MyObservable
*/
public class ObserverQueue  extends Observable implements Observer, Runnable {
         //queue用于存放消息
         private LinkedList queue = new LinkedList();
         public void run() {
			while(true) {
                 Object o = get();
				 setChanged();
				 notifyObservers(o);
			}
		 }

		public void attachObservable(Observable watched) {
			watched.addObserver(this);			
     	 }

		 public  void update(Observable o, Object arg) {		     
			queue.add(arg);
		 }

		 public synchronized Object get() {
		     //TODO:更好的阻塞方法--使用wait
		     try {
		      while (queue.size() == 0)   
			   // Thread.sleep(1);
				 this.wait(); 				
			 } catch (InterruptedException ex) {
			     ex.printStackTrace();
			 }			 
			 return queue.removeFirst();
		 }


}
```

**要点解读 —— 双向身份与数据流**

| 成员 | 属于哪个身份 | 作用 |
|---|---|---|
| `private LinkedList queue = new LinkedList();` | 队列层 | **缓冲消息**。⚠️ **原始类型**（没写泛型），编译会有 unchecked 警告 |
| `run()` | `Runnable` | **消费者主循环**：`while(true) { Object o = get(); setChanged(); notifyObservers(o); }` —— 取一条、标记变化、分发给下游三个 Observer |
| `update(Observable o, Object arg)` | `Observer`（对上游） | **只做一件事：入队** `queue.add(arg)`。**极快，不阻塞发布线程** —— 这就是解耦的关键 |
| `get()` | `Runnable` 用 | **`synchronized` 阻塞式出队**：队列空则等待，否则 `removeFirst()` |
| `attachObservable(Observable watched)` | `Observable`（对下游） | 把自己注册到上游被观察者身上（与三个 Observer 里的同名方法一致）|

> [!note] 消息流（把整条链画出来）

```
MyObservable.changeInstate("B")
   └─ notifyObservers()                      ← 发布线程（main）
        └─ ObserverQueue.update(mo, null)    ← 唯一的下游观察者
             └─ queue.add(null)              ← 立刻完成，发布线程返回
   └─ println("Finished")                    ← ★ 不等下游三个慢观察者，立刻就打印

（另一条线程 threadPacker）
ObserverQueue.run()
   ├─ Object o = get()                       ← 阻塞直到有消息
   ├─ setChanged()                           ← 必须，否则下游收不到
   └─ notifyObservers(o)                     ← 串行走三个观察者
        ├─ Observer1.update() sleep 3s → println("Observer1: null")
        ├─ Observer2.update() sleep 3s → println("Observer2: null")
        └─ Observer3.update() sleep 3s → println("Observer3: null")
```

> [!warning] 【严重缺陷】`this.wait()` 没有任何地方配套 `notify()` / `notifyAll()`
> ```java
> public synchronized Object get() {
>     try {
>         while (queue.size() == 0)
>             this.wait();          // ← 谁会唤醒它？答案是：没有
>     } catch (InterruptedException ex) { ex.printStackTrace(); }
>     return queue.removeFirst();
> }
> ```
> **`update()` 只做 `queue.add(arg)`，`add` 完并没有调用 `notify()`/`notifyAll()`。**
> 而 `setChanged()` / `notifyObservers()` 是 **`java.util.Observable` 的方法**，跟 `Object.notify()` **完全是两回事**，不会唤醒等待线程。
> **后果（正常时序下）**：
> 1. 消费者线程第一次进入 `get()` 时若队列**已有**消息 ⇒ 直接返回，正常处理;
> 2. 处理完后再次 `get()` ⇒ 队列又空了 ⇒ **`wait()` 永久阻塞**（除非被中断或发生虚假唤醒）;
> 3. 这个线程是**非守护线程**（`new Thread(oq)` 默认继承创建者的 daemon=false）⇒ **即使 `main` 跑完，JVM 也永远不会退出，程序挂死。**
>
> 源码注释那句 `//TODO:更好的阻塞方法--使用wait` 是想说"用 wait 替代轮询 sleep 更好"，但**只 wait 不 notify 是错的**。
> **正确写法**（二者取其一）：
> - 保留 `wait()`，则 `update()` 必须同步并唤醒：`synchronized(this){ queue.add(arg); notifyAll(); }`（且 `update` 也要 `synchronized`）;
> - 或者干脆换成 **`BlockingQueue`**（`LinkedBlockingQueue.take()` 自己处理阻塞与唤醒）—— **这才是最省心的写法**。

> [!warning] 【严重缺陷】`LinkedList` 存在数据竞争
> - `get()` 是 **`synchronized`**，`update()` **不是**。
> - 于是 `update()` 里的 `queue.add(arg)` 与 `get()` 里的 `queue.size()` / `queue.removeFirst()` **可能同时对同一个 `LinkedList` 操作** —— `LinkedList` **不是线程安全容器**，并发 add/remove 会导致结构损坏、丢数据、甚至死循环。
> - **`synchronized(this)` 加在 `get()` 上毫无意义**（因为写方不同步同一把锁）。
> - 修法：`update()` 也加 `synchronized`/`synchronized(this)`，或直接换 **`ConcurrentLinkedQueue` / `LinkedBlockingQueue`**。

> [!warning] 其它问题
> - `run()` 里 **`while(true)` 没有退出条件**，也没有响应中断 ⇒ 线程无法优雅停止;
> - `setChanged()` 在 `run()` 里**每次都调用**（正确，因为 `notifyObservers` 之后会 `clearChanged`）;
> - `queue` 是**原始类型 `LinkedList`**（缺泛型），编译有 unchecked 警告;
> - `notifyObservers(o)` 里的 `o` 就是上游传下来的 `arg`（本例为 `null`）⇒ 三个观察者收到的还是 `null`;
> - 第 31 行保留了一行被注释掉的 `// Thread.sleep(1);` —— 那是作者**早期用轮询实现阻塞**的痕迹，配合 `Main` 注释第 31 行阅读（见下）。

---

## 五、Main.java

```java
import java.util.Observable;
import java.util.Observer;
public class Main  {
    //未加入ObserverQueue之前
    public static void test1 () {
	   	MyObservable mo = new MyObservable("A");
		Observer1 o1 = new Observer1();
		o1.attachObservable(mo);
		Observer2 o2 = new Observer2();
        o2.attachObservable(mo);
		Observer3 o3 = new Observer3();
		o3.attachObservable(mo);
		mo.changeInstate("B");		
	}
	
	/**
        加入ObserverQueue，使MyObservable的notify方法无需等待3个观察者的update方法结束，
        但是其他3个Observer仍然按照每个睡眠3秒依次运行，一共需要9秒。
    **/
	public static void test2 () {			    
		ObserverQueue oq = new ObserverQueue();
		Thread threadPacker  = new Thread(oq);			        
		Observer1 o1 = new Observer1();
		o1.attachObservable(oq);
		Observer2 o2 = new Observer2();
        o2.attachObservable(oq);
		Observer3 o3 = new Observer3();
		o3.attachObservable(oq);
		//ObserverQueue要在被其他3个观察者加成主体对象后才能调用,否则由于一直queue.size=0程序阻塞在get()方法中
		//使用wait阻塞ObserverQueue的get时,需要将line:31的代码提前至threadPacker.start()前，否则一直阻塞在get()中
		//使用sleep阻塞ObserverQueue的get时,没有限制
		MyObservable mo = new MyObservable("A");
		threadPacker.start();										
		// MyObservable mo = new MyObservable("A");
		oq.attachObservable(mo);		
		mo.changeInstate("B");
	}
	
	public static void main(String[] args) {
	        //test1();
			test2();
	}		
	
	
}
```

**要点解读 —— `test1`（改造前：纯同步）**

```
new MyObservable("A")
o1/o2/o3.attachObservable(mo)      ← 三个观察者直接注册到 MyObservable
mo.changeInstate("B")
   → notifyObservers() 在 **main 线程**里串行调用三个 update
   → 每个睡 3 秒：Observer1 → Observer2 → Observer3 （共 9 秒）
   → 最后才打印 "Finished"
```

| 指标 | test1 的值 |
|---|---|
| `main` 被阻塞时长 | **约 9 秒** |
| `Finished` 何时打印 | **最后**（9 秒后） |
| 打印顺序 | `Observer1: null` → `Observer2: null` → `Observer3: null` → `Finished` |

**要点解读 —— `test2`（改造后：中间加队列）**

| 行 | 代码 | 说明 |
|---|---|---|
| 21 | `ObserverQueue oq = new ObserverQueue();` | 建队列层 |
| 22 | `new Thread(oq)` | 把队列包进一个线程（**注意此处还没 `start`**）|
| 23-28 | `o1/o2/o3.attachObservable(oq)` | **三个观察者注册到 `oq`（不是 `mo`）** —— 这是本改造的关键一步 |
| 29-31 | 三条注释 | 作者记录的**坑**（见下） |
| 32 | `MyObservable mo = new MyObservable("A");` | 建被观察者 |
| 33 | `threadPacker.start();` | **启动消费者线程** |
| 34 | `// MyObservable mo = new MyObservable("A");` | 被注释掉的另一种写法（保留了修改痕迹）|
| 35 | `oq.attachObservable(mo);` | **`oq` 注册到 `mo`** —— 补上最后一环：MyObservable 的唯一观察者是 oq |
| 36 | `mo.changeInstate("B");` | 触发通知 —— **只通知 oq 一个，入队即返回** |

| 指标 | test2 的值 |
|---|---|
| `main` 被阻塞时长 | **几乎为 0**（只做了一次 `queue.add`）|
| `Finished` 何时打印 | **立刻**（紧跟 `changeInstate`）|
| 三个 Observer 在哪执行 | **另一个线程**（`threadPacker`）|
| 三个 Observer 总耗时 | **仍然约 9 秒**（一个线程串行通知，每个睡 3 秒）|
| **预期输出顺序** | `Finished` 先出来，随后每隔 3 秒依次 `Observer1: null`、`Observer2: null`、`Observer3: null` |

> [!note] 这就是 `Main` 注释（第 16-19 行）的全部含义
> **"加入 ObserverQueue，使 MyObservable 的 notify 方法无需等待 3 个观察者的 update 方法结束"** → 对发布方的解耦 ✅
> **"但是其他 3 个 Observer 仍然按照每个睡眠 3 秒依次运行，一共需要 9 秒"** → **下游依然是串行的** ⚠️
> ⇒ **它解决的是「发布端不阻塞」，没有解决「观察者并行执行」。** 想让三个观察者**并行**跑，需要给 `run()` 里配线程池，而不是在当前线程里顺序 `notifyObservers`。

> [!note] 注释里记录的两个坑（第 29-31 行，很宝贵的一手经验）
> 1. **"ObserverQueue 要在被其他 3 个观察者加成主体对象后才能调用，否则由于一直 queue.size=0 程序阻塞在 get() 方法中"**
>    ⇒ 必须先把 o1/o2/o3 注册到 oq，**再**让链路跑起来。否则消息发出去没人接。
> 2. **"使用 wait 阻塞 ObserverQueue 的 get 时，需要将 line:31 的代码提前至 threadPacker.start() 前，否则一直阻塞在 get() 中;使用 sleep 阻塞 ObserverQueue 的 get 时，没有限制"**
>    ⇒ 这正是我在第四节分析的 **`wait()` 缺 `notify()` 问题**的现场记录：因为没人唤醒，**一旦消费者线程先进去 wait 就永远出不来**，只能靠"让消息先入队、消费者后启动"这种**竞态顺序**规避。
>    而 `sleep(1)` 轮询版本是**周期性醒来看一眼**，不依赖 notify，所以顺序无所谓。
>    **这三条注释等于作者自己承认了这个实现很脆弱。**

> [!warning] `main` 只跑 `test2`，`test1` 被注释掉了
> 第 40 行 `//test1();`。想看同步版效果要手动放开注释。
> 另外 **`Main` 里 import 了 `Observer` 但 `Main` 本身没用到它**（只 `import java.util.Observable;` 实际也没直接用 —— `MyObservable mo` 变量类型需要吗？`MyObservable` 是自定义类，`Observable` 类型没直接出现 ⇒ 第 2 行 import 是多余的）。

> [!warning] 运行 `test2` 的最终结局：**打印完之后程序挂死**
> 综合第四节的两个缺陷：
> - 如果 `main` 的 `queue.add` **先于**消费者线程进入 `get()`：一条消息被消费，打印三行（共 9 秒），然后线程再次 `wait()` 永久阻塞 ⇒ **JVM 不退出**;
> - 如果消费者线程**先进去 `wait()`**：没人 notify ⇒ **三条 Observer 一行都不打印**，线程永久阻塞 ⇒ 程序静悄悄地挂着。
> 这是纯粹的**竞态**，运行结果不确定 —— **这正是"wait 没有配对 notify"最典型的症状。**

---

## 六、模式结构对照表

> [!note] 角色对照（两套结构叠加）

| 角色 | test1（同步） | test2（加队列） |
|---|---|---|
| **Subject（被观察者）** | `MyObservable` | `MyObservable` |
| **Observer（观察者）** | `Observer1/2/3`（直连 subject） | **`ObserverQueue`**（唯一的直连观察者） |
| **二级被观察者** | — | **`ObserverQueue`**（面对 o1/o2/o3） |
| **二级观察者** | — | `Observer1/2/3` |
| **队列 / 缓冲层** | 无 | `LinkedList queue` + `synchronized get()` |
| **消费线程** | 无（在发布线程里同步跑） | `Thread threadPacker`（跑 `ObserverQueue.run()`） |
| **Client** | `Main.test1` | `Main.test2` |

> [!info] 两条路线的时序对比图

```
【test1】一个线程扛全部
main ────► changeInstate
             └─ notifyObservers
                  ├─ O1.update: sleep 3s ███
                  ├─ O2.update: sleep 3s ███
                  ├─ O3.update: sleep 3s ███
                  └─ println "Finished"           ← 9s 后才打印

【test2】发布线程秒回，另一个线程慢慢跑
main ────► changeInstate
             └─ notifyObservers
                  └─ ObserverQueue.update → queue.add  ← 瞬间完成
             └─ println "Finished"                      ← 立刻打印 ★

threadPacker ► run: get() → setChanged → notifyObservers
                  ├─ O1.update: sleep 3s ███
                  ├─ O2.update: sleep 3s ███
                  └─ O3.update: sleep 3s ███        ← 仍在另一个线程上串行耗时 9s
```

---

## 七、何时用 / 何时别用

> [!tip] 该用「观察者 + 队列」的信号
> 1. **发布端不能被观察者的耗时操作拖住**（GUI 事件、监控埋点、消息广播）;
> 2. 观察者数量多、且各自耗时不可控;
> 3. 需要**削峰**：突发大量通知时，用队列按消费能力慢慢处理;
> 4. 想把通知的**发送与处理解耦到不同线程**（避免发布线程被子系统的慢速吞掉）。

> [!warning] 别用 / 要小心的地方
> - **只解耦了发布端，没让观察者并行**（本篇注释自己就承认了还要 9 秒）;想要并行得配**线程池**;
> - **队列容器的线程安全**：用 `LinkedList` + 手写 wait/notify 极易出错（本 demo 就是活教材）。**直接用 `BlockingQueue`**;
> - **顺序性 / 背压**：队列堆积要有上限和拒绝策略，否则堆积到 OOM;
> - **线程的生命周期**：`while(true)` 的消费者必须支持中断退出，否则 JVM 关不掉（本 demo 正是挂死的原因）;
> - **参数传递**：本篇 `notifyObservers()` 无参导致下游拿到 `null` —— 想传 payload 要显式传参;
> - `java.util.Observable` 已废弃，新代码应用 `PropertyChangeSupport` 或 `Flow` / 响应式框架。

> [!info] 一眼区分

| 对比 | 区别 |
|---|---|
| vs **纯 [[观察者模式]]** | 纯观察者是**同步**通知（本篇 `test1`）;加队列后变成**异步**（`test2`）|
| vs **生产者-消费者模式** | 本篇的 `queue` + `run()` 就是生产者-消费者;差别在于**两端用 Observer 接口接起来**了 |
| vs **半同步半异步模式** | 同一思路的不同说法：队列层夹在异步发布层与同步处理层之间 |
| vs **[[消息队列]]（MQ）** | 本篇是**进程内**内存队列，无持久化、无 broker、无 ACK;`ObserverQueue` 相当于一个极简的内存 MQ 代理 |

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 不加 `ObserverQueue` 时，JDK 的 `notifyObservers()` 在什么线程里跑？会阻塞多久？
> 2. 加队列后，`Main` 注释说"MyObservable 的 notify 方法无需等待"—— 那 3 个观察者总共还要多久？**为什么加了队列还是 9 秒？**
> 3. **`ObserverQueue` 为什么同时 `extends Observable`、`implements Observer, Runnable`？** 源码注释怎么说的？
> 4. `ObserverQueue.update()` 做了什么？为什么它必须"快"？
> 5. `run()` 的循环里有哪三步？缺哪一步会导致下游收不到通知？
> 6. 【核心】**`get()` 里的 `this.wait()` 有没有配对的 `notify()`？** 没有会怎样？正确写法是什么？
> 7. 【核心】`get()` 是 `synchronized` 而 `update()` 不是 —— 这会造成什么问题？
> 8. `Main` 注释第 29-31 行记录的两个坑分别是什么？第 31 行说的"wait 版要把代码提前到 `start()` 前"说明了什么？
> 9. **`test1` 的输出顺序是什么？全部跑完要多久？`Finished` 第几个打印？**
> 10. **`test2` 的输出顺序是什么？`Finished` 第几个打印？** 为什么两者不同？
> 11. **三个观察者打印出来的是 `Observer1: B` 还是 `Observer1: null`？** 为什么？怎么改成打印 B？
> 12. `main` 实际调用的是哪个 test？另一个怎么才能跑？
> 13. 为什么程序**打印完之后不会退出 / 或者干脆什么都不打印**？
> 14. `MyObservable.changeInstate` 里 `setChanged()` 放在 if 里意味着什么？状态没变时会通知吗？
> 15. `changeInstate(null)` 会发生什么？为什么？
> 16. `Main` 里有一条多余的 import，是哪一条？为什么多余？
> 17. `Thread.sleep(3000)` 的 `InterruptedException` 是怎么处理的？这种做法有什么问题？

---

## 相关笔记

- [[设计模式]]
- [[观察者模式]]
- **生产者-消费者模式**
- **阻塞队列**
- **线程间协作**
- [[31-同步异步混合模式]]
- **Java并发**
- [[QueueObserver模式]]
- [[18-观察者模式]]
- [[27-异步调用模式]]
- [[消息队列]]
- **线程池**
- [[Java Thread]]
