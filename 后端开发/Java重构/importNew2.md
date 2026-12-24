---
title: "ImportNew Java 技术文集（二）"
source: "f27f24ccf0725053.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 并发
  - JVM
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 37387
---

# ImportNew Java 技术文集（二）

> [!abstract] 主线
> 本文集是 ImportNew 站点的 14 篇 Java 实战短文合集，主题集中在**性能与并发**两条主线：
> ① 硬件层——**CPU缓存** / **缓存行** / 伪共享（False Sharing）决定程序上限；
> ② 语言与 JDK 层——**HashMap**、**锁竞争**、**volatile**、**ThreadLocal**、**Disruptor**、**UncaughtExceptionHandler**、死锁检测、嵌套事务。
> 每篇都给出可复现的最小代码，复习目标是**能背出关键参数（64 字节缓存行、0.75 负载因子、`LinkedHashMap(16,0.75,true)`、`ringBufferSize` 必须是 2 的 N 次方）并能解释为什么**。

> [!tip] 复习顺序建议
> 先硬件（第 1 篇）→ 再 JDK 数据结构（第 3、4 篇）→ 再锁（第 2、5、11 篇）→ 再线程治理（第 7、10、13 篇）→ 最后内存与事务（第 6、12、14 篇）。第 9 篇 Disruptor 是前 1+5 篇知识的综合应用。

## 目录

| 编号 | 主题 | 核心考点 |
|---|---|---|
| 01 | CPU–CPU 缓存 | L1/L2/L3 层次、64 字节缓存行、行/列遍历性能差 |
| 02 | 类加载与锁 | `ClassLoader.loadClass` 同步块、`DocumentBuilderFactory` 触发 BLOCKED |
| 03 | LRU 缓存 | `LinkedHashMap(16,0.75,true)` + `removeEldestEntry` |
| 04 | HashMap 原理 | 链表散列、`resize`、Fail-Fast、两种遍历方式 |
| 05 | 改善锁性能 | 保护数据、缩小范围、分离锁、并发容器 |
| 06 | 制造内存泄露 | ThreadLocal + ClassLoader、静态集合、`String.intern()` |
| 07 | UncaughtExceptionHandler | 线程因未检查异常死掉后的重启与日志 |
| 08 | 高效读大文件 | `Scanner` / `LineIterator` 流式读取 |
| 09 | Disruptor | RingBuffer、Sequence、WaitStrategy、两阶段发布 |
| 10 | 线程使用技巧 | 线程名、优先级 1~10、ThreadLocal 作用域、守护线程 |
| 11 | volatile 原子性 | volatile 只保证可见性，`a += 1` 非原子，用 `AtomicXxx` |
| 12 | 单例与 GC | GC Roots、类卸载三条件、单例不会被回收 |
| 13 | 编程发现死锁 | `ThreadMXBean.findDeadlockedThreads()`、`ScheduledExecutorService` |
| 14 | ThreadLocal 嵌套事务 | `Stack<Connection>` + `ThreadLocal<TransactionManager>` |

---

## 一、写 Java 也得了解 CPU–CPU 缓存

### 1.1 三级缓存结构

现代 CPU 缓存一般分三层：

| 层级 | 归属 | 典型容量 | 速度 | 备注 |
|---|---|---|---|---|
| L1 | 每核独有 | 最小 | 最快 | **每核两个**：L1d（数据）+ L1i（指令） |
| L2 | 每核独有（通常） | 例如 256K | 中 | 比 L1 大、比 L1 慢 |
| L3 | 同 CPU 插槽内所有核共享 | 例如 12MB | 最慢（三级中） | 跨核共享 |

级别越小 → 越靠近 CPU → 越快、越小。

查找链路：`L1 → L2 → L3 → 内存`。路径越长耗时越长。

> [!note] 性能优化的第一性原则
> 若要**非常频繁**地获取某些数据，就让这些数据常驻 L1。这是后面"缓存行友好遍历"的全部依据。

### 1.2 缓存行（Cache Line）

- 缓存由**缓存行**组成，一般**一行 64 字节**。
- CPU 存取缓存**不是按字节**，而是以**一整行**为最小单位。
- 因此：一次内存抓取会把**相邻的 64 字节**整块带进缓存。

> [!warning] 不利用缓存行就会有性能问题
> 遍历顺序若与内存布局不一致，抓进来的 64 字节大部分被浪费 → 大量 cache miss。

### 1.3 实验代码：L1CacheMiss

```java
public class L1CacheMiss {
    private static final int RUNS = 10;
    private static final int DIMENSION_1 = 1024 * 1024;
    private static final int DIMENSION_2 = 6;

    private static long[][] longs;

    public static void main(String[] args) throws Exception {
        Thread.sleep(10000);
        longs = new long[DIMENSION_1][];
        for (int i = 0; i < DIMENSION_1; i++) {
            longs[i] = new long[DIMENSION_2];
            for (int j = 0; j < DIMENSION_2; j++) {
                longs[i][j] = 0L;
            }
        }
        System.out.println("starting....");

        long sum = 0L;
        for (int r = 0; r < RUNS; r++) {
            final long start = System.nanoTime();

            // slow：列优先
            // for (int j = 0; j < DIMENSION_2; j++) {
            //     for (int i = 0; i < DIMENSION_1; i++) {
            //         sum += longs[i][j];
            //     }
            // }

            // fast：行优先
            for (int i = 0; i < DIMENSION_1; i++) {
                for (int j = 0; j < DIMENSION_2; j++) {
                    sum += longs[i][j];
                }
            }
            System.out.println((System.nanoTime() - start));
        }
    }
}
```

### 1.4 为什么 fast / slow 差这么多

- 64 位系统下 Java 数组对象头**固定占 16 字节**（原文标注"未证实"），`long` 占 8 字节：
  `16 + 8 × 6 = 64` 字节，**刚好等于一条缓存行**。
- **fast（行优先）**：内层循环开始时，一次抓取就覆盖了 `longs[i][0]` ~ `longs[i][5]` 全部数据（64 字节），后续 5 次访问全部命中 L1。
- **slow（列优先）**：每次抓取的都是**同行不同列**的数据块，而下一步目标是**同列不同行**（`longs[0][0]` 之后是 `longs[1][0]`），导致 `longs[0][1]` ~ `longs[0][5]` 抓进来却用不上 → 大量缓存失效。

> [!question] 自测
> 如果 `DIMENSION_2` 从 6 改成 100，行/列遍历的性能差距会变大还是变小？
> 答：行优先仍然好，但差距的相对来源变化——每行 16+800 字节跨越多条缓存行，行优先仍连续；列优先每次跳 800+ 字节，miss 率更高。

---

## 二、类加载与锁

### 2.1 场景

转换规则配置在 XML 里，每个线程在转换时都**独立**用 `javax.xml.parsers.DocumentBuilder` 去加载这个 XML。

### 2.2 根因：`ClassLoader.loadClass` 有同步块

```java
protected Class loadClass(String name, boolean resolve)
        throws ClassNotFoundException {
    synchronized (getClassLoadingLock(name)) {
        // First, check if the class has already been loaded
        Class c = findLoadedClass(name);
        // ... cut for brevity ...
    }
}
```

> [!warning] 多线程同时进入该同步块 → 锁升级
> 本该"加载一次就够"的类加载动作，被并发放大成**全局同步点**，线程大量阻塞。

### 2.3 复现代码

```java
public class ClassloadingLock {
  static class Worker extends Thread {
    @Override
    public void run() {
      while (true) {
        try {
          DocumentBuilder b = DocumentBuilderFactory.newInstance()
              .newDocumentBuilder();
        } catch (Exception e) { /* log all exceptions */ }
      }
    }
  }

  public static void main(String[] args) throws Exception {
    for (int i = 0; i < 100; i++) {
      new Worker().start();
    }
  }
}
```

### 2.4 现象：线程全部 BLOCKED

thread dump（或用 `jvisualvm`）可见：

```
java.lang.Thread.State: BLOCKED (on object monitor)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:293)
	- waiting to lock <0x0000000781403e80> (a sun.misc.Launcher$AppClassLoader)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:247)
	at com.sun.org.apache.xerces.internal.utils.ObjectFactory.findProviderClass(ObjectFactory.java:358)
	at com.sun.org.apache.xerces.internal.utils.ObjectFactory.newInstance(ObjectFactory.java:303)
	at com.sun.org.apache.xerces.internal.impl.dv.DTDDVFactory.getInstance(DTDDVFactory.java:60)
	at com.sun.org.apache.xerces.internal.impl.dv.DTDDVFactory.getInstance(DTDDVFactory.java:45)
	at com.sun.org.apache.xerces.internal.parsers.XML11Configuration.<init>(XML11Configuration.java:538)
	at com.sun.org.apache.xerces.internal.parsers.XIncludeAwareParserConfiguration.<init>(XIncludeAwareParserConfiguration.java:125)
	at com.sun.org.apache.xerces.internal.parsers.DOMParser.<init>(DOMParser.java:117)
	at com.sun.org.apache.xerces.internal.jaxp.DocumentBuilderImpl.<init>(DocumentBuilderImpl.java:115)
	at com.sun.org.apache.xerces.internal.jaxp.DocumentBuilderFactoryImpl.newDocumentBuilder(DocumentBuilderFactoryImpl.java:72)
	at ClassloadingLock$Worker.run(ClassloadingLock.java:21)

   Locked ownable synchronizers:
	- None
```

> [!note] 结论与对策
> `DocumentBuilderFactory.newInstance()` 每次都走一遍类加载/服务发现，命中 `synchronized (getClassLoadingLock(name))`。
> 对策方向：**复用 `DocumentBuilderFactory` / `DocumentBuilder` 实例**（或做单例、或用线程封闭），而不是每次转换都新建。

---

## 三、10 行 Java 代码实现最近被使用（LRU）缓存

### 3.1 需求拆解

缓存回收需支持两个操作：
1. **查询出最近最晚使用的项**（淘汰候选）
2. **给最近使用的项做标记**（提升热度）

### 3.2 数据结构选型

| 结构 | 能力 | 复杂度 |
|---|---|---|
| 链表 | 尾部即"最近最少使用"；移到头部即"标记为最近使用" | O(1)（若已知节点） |
| 哈希表 | 由 key 常量时间定位到链表节点；常量时间判断存在性 | O(1) |

→ 需要 **哈希表 + 链表** 的组合结构。Java 已提供：`LinkedHashMap`。

> [!warning] 默认顺序不是访问顺序
> `LinkedHashMap` 默认迭代顺序是**插入顺序**，不是访问顺序。必须走带 `accessOrder` 的构造函数。

### 3.3 实现

```java
import java.util.LinkedHashMap;
import java.util.Map;

public LRUCache<K, V> extends LinkedHashMap<K, V> {
  private int cacheSize;

  public LRUCache(int cacheSize) {
    super(16, 0.75, true);   // initialCapacity=16, loadFactor=0.75, accessOrder=true
    this.cacheSize = cacheSize;
  }

  protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
    return size() >= cacheSize;
  }
}
```

> [!note] 三个参数必须背下来
> `LinkedHashMap(int initialCapacity, float loadFactor, boolean accessOrder)`：
> - `16`：初始容量
> - `0.75`：负载因子
> - `true`：**accessOrder = true**，即按访问排序（LRU 的关键开关）
>
> 覆写 `removeEldestEntry`，`size() >= cacheSize` 时返回 `true` 触发淘汰最老节点。

> [!warning] 原文笔误标注
> 原文代码写的是 `public LRUCache<K, V> extends LinkedHashMap<K, V>`，**缺少 `class` 关键字**（应为 `public class LRUCache<K, V> extends LinkedHashMap<K, V>`），属原文笔误，此处保留原文原样。

---

## 四、HashMap 的实现原理

### 4.1 基本定义

- 基于哈希表的 `Map` 接口**非同步**实现。
- 提供所有可选映射操作，**允许 null 值和 null 键**。
- **不保证映射顺序**，且**不保证该顺序恒久不变**。

### 4.2 数据结构：链表散列

Java 最基本的结构只有两种：**数组** 与 **模拟指针（引用）**。HashMap = **数组 + 链表**（链表散列）。

```java
transient Entry[] table;

static class Entry<K,V> implements Map.Entry<K,V> {
    final K key;
    V value;
    Entry<K,V> next;
    final int hash;
    ……
}
```

数组 `table` 的每一项是一条链表；`Entry` 持有 `next` 引用构成链表。

### 4.3 存取实现

| 操作 | 第一步 | 第二步 |
|---|---|---|
| 存（put） | 按 `hash` 算法决定在数组中的**存储位置** | 按 `equals` 决定在该位置链表中的**存储位置** |
| 取（get） | 按 `hash` 找到数组位置 | 按 `equals` 从链表中取出该 `Entry` |

### 4.4 resize（rehash）

- 元素越来越多 → 数组长度固定 → 冲突率上升 → 必须**扩容**。
- 扩容后最耗性能的点：原数组中的数据必须**重新计算在新数组中的位置**并搬移，即 `resize`（rehash）。

> [!note] 可操作的优化
> **预知元素个数时，预设初始容量**能有效提高 HashMap 性能（减少 resize 次数）。

### 4.5 Fail-Fast 机制

1. `HashMap` 非线程安全；迭代过程中其他线程修改 map → 抛 `ConcurrentModificationException`，即 **fail-fast**。
2. 源码实现依赖 `modCount` 域：

```java
HashIterator() {
    expectedModCount = modCount;
    if (size > 0) { // advance to first entry
        Entry[] t = table;
        while (index < t.length && (next = t[index++]) == null)
            ;
    }
}

final Entry<K,V> nextEntry() {
    if (modCount != expectedModCount)
        throw new ConcurrentModificationException();
}
```

3. `modCount` 声明为 **`volatile`**，保证线程间修改的可见性。

> [!warning] fail-fast 只是"尽最大努力"
> 迭代器的快速失败行为**不能得到保证**。编写依赖此异常的程序是**错误**的——它只应用于**检测程序错误**，不能当作并发控制手段。

### 4.6 两种遍历方式

```java
// 第一种：效率高，推荐使用
Map map = new HashMap();
Iterator iter = map.entrySet().iterator();
while (iter.hasNext()) {
    Map.Entry entry = (Map.Entry) iter.next();
    Object key = entry.getKey();
    Object val = entry.getValue();
}

// 第二种：效率低，尽量少用
Map map = new HashMap();
Iterator iter = map.keySet().iterator();
while (iter.hasNext()) {
    Object key = iter.next();
    Object val = map.get(key);   // 多一次 get，即多一次 hash 查找
}
```

> [!note] 为什么 entrySet 更快
> `keySet()` 遍历后还要对每个 key 做一次 `map.get(key)`，等于**多一遍哈希查找**；`entrySet()` 一次把 key-value 整体取出。

---

## 五、改善 Java 中锁的性能

### 5.1 核心认知：锁不是问题根源，**锁竞争**才是

- 当一个线程试图进入另一个线程正在执行的同步块/方法时 → 触发**锁竞争**，该线程被强制等待。
- 同一时间只有一个线程尝试执行同步区域时 → 锁处于**非竞争**状态；JVM 已对此优化，**非竞争锁几乎无额外开销**。

### 5.2 技巧一：保护数据而非代码

原始写法（对整个 `GameServer` 实例加锁）：

```java
class GameServer {
  public Map<<String, List<Player>> tables = new HashMap<String, List<Player>>();

  public synchronized void join(Player player, Table table) {
    if (player.getAccountBalance() > table.getLimit()) {
      List<Player> tablePlayers = tables.get(table.getId());
      if (tablePlayers.size() < 9) {
        tablePlayers.add(player);
      }
    }
  }
  public synchronized void leave(Player player, Table table) {/*body skipped*/}
  public synchronized void createTable() {/*body skipped*/}
  public synchronized void destroyTable(Table table) {/*body skipped*/}
}
```

改为**把同步声明从方法声明移到方法体**：

```java
class GameServer {
  public Map<String, List<Player>> tables = new HashMap<String, List<Player>>();

  public void join(Player player, Table table) {
    synchronized (tables) {
      if (player.getAccountBalance() > table.getLimit()) {
        List<Player> tablePlayers = tables.get(table.getId());
        if (tablePlayers.size() < 9) {
          tablePlayers.add(player);
        }
      }
    }
  }
  public void leave(Player player, Table table) {/* body skipped */}
  public void createTable() {/* body skipped */}
  public void destroyTable(Table table) {/* body skipped */}
}
```

> [!warning] 原文笔误标注
> 第一段代码中的 `Map<<String, List<Player>>` 多了一个 `<`，应为 `Map<String, List<Player>>`，属原文笔误。

> [!note] 收益来源
> 原来任何 `join()` 都会锁住**整个 GameServer 实例**，与同时 `leave()` 的玩家产生竞争。移进方法体后**延迟了加锁时机**，降低竞争概率。

### 5.3 技巧二：缩小锁的作用范围

```java
public class GameServer {
  public Map<String, List<Player>> tables = new HashMap<String, List<Player>>();

  public void join(Player player, Table table) {
    if (player.getAccountBalance() > table.getLimit()) {   // 可能引发 IO，移出锁外
      synchronized (tables) {
        List<Player> tablePlayers = tables.get(table.getId());
        if (tablePlayers.size() < 9) {
          tablePlayers.add(player);
        }
      }
    }
  }
}
```

- 账户余额检测（**可能引发 IO** 的耗时操作）被移到锁范围之外。
- 现在锁**仅**用于防止玩家人数超过桌子容量。

### 5.4 技巧三：分离锁

```java
public class GameServer {
  public Map<String, List<Player>> tables = new HashMap<String, List<Player>>();

  public void join(Player player, Table table) {
    if (player.getAccountBalance() > table.getLimit()) {
      List<Player> tablePlayers = tables.get(table.getId());
      synchronized (tablePlayers) {          // 只对单张牌桌加锁
        if (tablePlayers.size() < 9) {
          tablePlayers.add(player);
        }
      }
    }
  }
}
```

> [!note] 量化收益
> 只对**单一牌桌**同步而不是所有牌桌。若数据结构中有 **100 个牌桌实例**，发生竞争的可能性比之前**小 100 倍**。

### 5.5 技巧四：使用线程安全的数据结构

```java
public class GameServer {
  public Map<String, List<Player>> tables = new ConcurrentHashMap<String, List<Player>>();

  public synchronized void join(Player player, Table table) {/* 内部同步块同前 */}
  public synchronized void leave(Player player, Table table) {/* 内部同步块同前 */}

  public synchronized void createTable() {
    Table table = new Table();
    tables.put(table.getId(), table);
  }

  public synchronized void destroyTable(Table table) {
    tables.remove(table.getId());
  }
}
```

> [!warning] ConcurrentHashMap 不能替代业务级同步
> `join()`/`leave()` 内部**仍需**自己的同步块——要保证**单个牌桌**数据的完整性，`ConcurrentHashMap` 对此**没有任何帮助**。
> 它帮助的是 `createTable()`/`destroyTable()`：牌桌的增删可并行进行。

### 5.6 其他建议

原文第 5 点「其他一些建议和技巧」**正文缺失，仅有标题**，无具体内容。

---

## 六、如何用 Java 编写一段代码引发内存泄露

### 6.1 定义

> [!note] 内存泄露的判定
> **程序代码不能访问到某些对象，但它们仍然保存在内存中**（即：逻辑上已无用，但仍被 GC Roots 可达）。

### 6.2 模式一：ThreadLocal + ClassLoader（最隐蔽）

复现步骤：
1. 应用创建一个**长时间运行的线程**（用线程池会更快发生泄露）。
2. 线程通过某个类加载器（可自定义）加载一个类。
3. 该类分配大块内存（如 `new byte[1000000]`），在某个**静态变量**存一个强引用，然后在 `ThreadLocal` 中存储**它自身的引用**。
   （`new byte[1000000]` 是可选的——类实例泄露本身已足够，加大内存只为更快暴露。）
4. 线程清理自定义的类或加载该类的类加载器。
5. **重复以上步骤**。

> [!warning] 为什么回收不掉
> 没有了对类/类加载器的外部引用后，`ThreadLocal` 里的存储**访问不到**，但：
> `ThreadLocal` → 持有对象引用 → 持有该类 → 持有类加载器 → 类加载器持有它加载的**所有类**。
> 这条链让 GC 无法回收。且很多 JVM 实现中 Java 类和类加载器**直接分配在 permgen 区且不执行 GC**，泄露更严重。

> [!info] 现实中的高发场景
> **频繁重新部署**使用了 `ThreadLocal` 的应用时，应用容器（如 **Tomcat**）极易发生此类泄露——容器使用了前述的线程，每次重新部署都用**新的类加载器**。

### 6.3 模式二：静态变量引用对象

```java
class MemorableClass {
    static final ArrayList list = new ArrayList(100);
}
```

### 6.4 模式三：长字符串 `String.intern()`

```java
String str = readString();  // read lengthy string from db / textbox / jsp etc.
str.intern();               // This will place the string in memory pool from which you can't remove
try {
    BufferedReader br = new BufferedReader(new FileReader(inputFile));
    ...
} catch (Exception e) {
    e.printStacktrace();
}
```

> [!warning] 原文笔误标注
> `e.printStacktrace()` 应为 `e.printStackTrace()`（`T` 大写），属原文笔误。

### 6.5 模式四：未关闭连接

连接（DB / 文件 / 网络）未关闭。原文仅列标题，未展开。

### 6.6 模式五：作用域过长的容器

- Web 应用 **application** 范围：未重启或未显式移除 → `getServletContext().setAttribute("SOME_MAP", map);`
- Web 应用 **session** 范围：未失效或未显式移除 → `session.setAttribute("SOME_MAP", map);`

### 6.7 模式六：HashSet/HashMap 的 key 未实现 hashCode/equals

```java
class BadKey {
   // no hashCode or equals();
   public final String key;
   public BadKey(String key) { this.key = key; }
}
Map map = System.getProperties();
map.put(new BadKey("key"), "value"); // Memory leak even if your threads die.
```

> [!note] 机制
> 集合无法"忽略它应该忽略的元素"，于是**持续增加"副本"**，大小只增不减，且**删不掉**。即使线程死亡，泄露依然存在。

---

## 七、使用 UncaughtExceptionHandler 重启线程

### 7.1 背景

- `run()` **不接受抛出语句**；受检异常必须在 `run()` 内捕获处理。
- 但**未检测的异常**在 `run()` 中抛出时，默认行为是：**把堆栈跟踪写到控制台（或错误日志）然后退出程序**。

### 7.2 未处理时的表现

```java
class Task implements Runnable {
   @Override
   public void run() {
      System.out.println(Integer.parseInt("123"));
      System.out.println(Integer.parseInt("234"));
      System.out.println(Integer.parseInt("345"));
      System.out.println(Integer.parseInt("XYZ")); //This will cause NumberFormatException
      System.out.println(Integer.parseInt("456"));
   }
}

public class DemoThreadExample {
   public static void main(String[] args) {
      Task task = new Task();
      Thread thread = new Thread(task);
      thread.start();
   }
}
```

输出：

```
123
234
345
Exception in thread "Thread-0" java.lang.NumberFormatException: For input string: "XYZ"
    at java.lang.NumberFormatException.forInputString(Unknown Source)
    at java.lang.Integer.parseInt(Unknown Source)
    at java.lang.Integer.parseInt(Unknown Source)
    at examples.algorithms.sleepingbarber.Task.run(DemoThreadExample.java:24)
    at java.lang.Thread.run(Unknown Source)
```

> [!warning] 关键观察
> 异常经过 JVM 的同时**线程被杀死**，`"456"` 永远不会打印。

### 7.3 加上 Handler 后

```java
class ExceptionHandler implements UncaughtExceptionHandler {
   public void uncaughtException(Thread t, Throwable e) {
      System.out.printf("An exception has been capturedn");
      System.out.printf("Thread: %sn", t.getId());
      System.out.printf("Exception: %s: %sn", e.getClass().getName(), e.getMessage());
      System.out.printf("Stack Trace: n");
      e.printStackTrace(System.out);
      System.out.printf("Thread status: %sn", t.getState());
      new Thread(new Task()).start();   // 重启一个新线程
   }
}
```

注册方式（在 `run()` 内部注册当前线程）：

```java
class Task implements Runnable {
   @Override
   public void run() {
      Thread.currentThread().setUncaughtExceptionHandler(new ExceptionHandler());
      System.out.println(Integer.parseInt("123"));
      System.out.println(Integer.parseInt("234"));
      System.out.println(Integer.parseInt("345"));
      System.out.println(Integer.parseInt("XYZ")); //This will cause NumberFormatException
      System.out.println(Integer.parseInt("456"));
   }
}
```

再次运行输出（节选）：

```
123
234
345
An exception has been captured
Thread: 1394
Exception: java.lang.NumberFormatException: For input string: "XYZ"
...
Thread status: RUNNABLE
123
234
345
An exception has been captured
Thread: 1395
...
```

> [!warning] 原文笔误标注
> 原文 `System.out.printf("An exception has been capturedn")` 等处 `n` 应为 `\n`（转义换行符被吞掉），属原文排版笔误。

> [!note] 线程状态为何是 RUNNABLE
> `uncaughtException` 回调是在**线程死亡前**由 JVM 调用的，此时 `t.getState()` 仍是 `RUNNABLE`。

### 7.4 另一个作用

`UncaughtExceptionHandler` 可在**无需重启线程**的条件下让日志更健壮——默认日志在线程执行失败时**不会提供足够的上下文信息**（线程名、线程状态等）。

---

## 八、Java 高效读取大文件

### 8.1 反例：一次性读入内存

```java
FileUtils.readLines(new File(path));
```

> [!warning] 后果
> 所有行全部驻留内存，文件足够大时很快抛 `OutOfMemoryError`。

### 8.2 正确思路

**遍历每一行 → 处理 → 扔掉**（行迭代，不保持引用）。

### 8.3 方案一：`java.util.Scanner`

```java
FileInputStream inputStream = null;
Scanner sc = null;
try {
    inputStream = new FileInputStream(path);
    sc = new Scanner(inputStream, "UTF-8");
    while (sc.hasNextLine()) {
        String line = sc.nextLine();
        // System.out.println(line);
    }
    // note that Scanner suppresses exceptions
    if (sc.ioException() != null) {
        throw sc.ioException();
    }
} finally {
    if (inputStream != null) {
        inputStream.close();
    }
    if (sc != null) {
        sc.close();
    }
}
```

> [!note] Scanner 的坑
> **Scanner 会吞掉异常**，必须显式检查 `sc.ioException() != null` 并手动抛出，否则 IO 错误被静默忽略。

### 8.4 方案二：Apache Commons IO 的 `LineIterator`

```java
LineIterator it = FileUtils.lineIterator(theFile, "UTF-8");
try {
    while (it.hasNext()) {
        String line = it.nextLine();
        // do something with line
    }
} finally {
    LineIterator.closeQuietly(it);
}
```

> [!note] 两个方案的共同点
> 都在**不重复读取、不耗尽内存**的前提下处理大文件。

---

## 九、Disruptor

### 9.1 什么是 Disruptor

从功能上看，Disruptor 实现了**"队列"**功能，且是一个**有界队列**，典型场景是**生产者-消费者**模型。

对比 `BlockingQueue`（FIFO，生产者 publish 事件，消费者获得通知，无事件时消费者阻塞）——Disruptor 多出三点：

| 增强点 | 说明 |
|---|---|
| 多消费者与依赖图 | 同一事件可有多个消费者，既可并行处理，也可相互依赖形成**先后次序（依赖图）** |
| 预分配内存 | **预分配**用于存储事件内容的内存空间 |
| 无锁设计 | 针对极高性-能目标的**极度优化和无锁设计** |

> [!tip] 使用时机
> 需要在两个独立处理过程（两个线程）之间交换数据时可用；用 `BlockingQueue` 也行，但 Disruptor 做得更好。

### 9.2 核心概念

| 概念 | 职责 |
|---|---|
| **Ring Buffer** | 环形缓冲区。**3.0 起职责被简化**为仅负责存储和更新通过 Disruptor 交换的数据（事件）；高级场景可由用户自定义实现完全替代 |
| **Sequence** | 通过顺序递增的序号编号管理数据（事件），处理过程沿序号逐个递增。用于跟踪某个事件处理者（RingBuffer/Consumer）的进度；另一个目的是**防止不同 Sequence 之间的 CPU 缓存伪共享（False Sharing）** |
| **Sequencer** | Disruptor 的**真正核心**。两个实现：`SingleProducerSequencer`、`MultiProducerSequencer`，定义生产者与消费者之间快速、正确传递数据的并发算法 |
| **Sequence Barrier** | 保持对 RingBuffer 的 main published Sequence 和 Consumer 依赖的其它 Consumer 的 Sequence 的引用；定义决定 Consumer 是否还有可处理事件的逻辑 |
| **Wait Strategy** | 定义 Consumer 如何等待下一个事件的策略（策略模式） |
| **Event** | 生产者与消费者交换的数据。不是 Disruptor 定义的特定类型，由使用者定义 |
| **EventProcessor** | 持有特定 Consumer 的 Sequence，提供用于调用事件处理实现的**事件循环（Event Loop）** |
| **EventHandler** | Disruptor 定义的事件处理接口，由用户实现，是 Consumer 的真正实现 |
| **Producer** | 泛指调用 Disruptor 发布事件的用户代码，Disruptor **未定义**特定接口或类型 |

> [!warning] 原文编号笔误标注
> 原文核心概念列表中出现了**两个「⑥」**（Event 与 EventProcessor 都被标为⑥），EventProcessor 之后的 EventHandler 标为⑦、Producer 标为⑧，实际应为 ⑥Event、⑦EventProcessor、⑧EventHandler、⑨Producer。

### 9.3 使用步骤

#### 9.3.1 定义事件

```java
public class LongEvent {
    private long value;

    public void set(long value) {
        this.value = value;
    }
}
```

#### 9.3.2 定义事件工厂

需实现 `com.lmax.disruptor.EventFactory<T>`；Disruptor 通过它在 RingBuffer 中**预创建** Event 实例。

```java
import com.lmax.disruptor.EventFactory;

public class LongEventFactory implements EventFactory<LongEvent> {
    public LongEvent newInstance() {
        return new LongEvent();
    }
}
```

> [!note] "数据槽"模型
> 一个 Event 实例被当作一个**数据槽**：发布者先从 RingBuffer 拿到实例 → 往里填数据 → 再发布 → Consumer 拿到**同一个实例**读数据。这是预分配内存、避免 GC 的关键。

#### 9.3.3 定义事件处理实现

```java
import com.lmax.disruptor.EventHandler;

public class LongEventHandler implements EventHandler<LongEvent> {
    public void onEvent(LongEvent event, long sequence, boolean endOfBatch) {
        System.out.println("Event: " + event);
    }
}
```

#### 9.3.4 定义用于事件处理的线程池

Disruptor 通过 `java.util.concurrent.ExecutorService` 提供的线程来触发 Consumer 的事件处理：

```java
ExecutorService executor = Executors.newCachedThreadPool();
```

#### 9.3.5 指定等待策略

`com.lmax.disruptor.WaitStrategy` 是**策略模式**的应用，需按 CPU 硬件特点选择，并配合特定 JVM 配置参数。

```java
WaitStrategy BLOCKING_WAIT = new BlockingWaitStrategy();
WaitStrategy SLEEPING_WAIT = new SleepingWaitStrategy();
WaitStrategy YIELDING_WAIT = new YieldingWaitStrategy();
```

| 策略 | 性能 | CPU 消耗 | 适用场景 |
|---|---|---|---|
| `BlockingWaitStrategy` | **最低效** | 最小 | 各种部署环境下**性能表现最一致** |
| `SleepingWaitStrategy` | 与 Blocking 差不多 | 与 Blocking 类似 | 对**生产者线程影响最小**，适合**异步日志**这类场景 |
| `YieldingWaitStrategy` | **最好** | — | 低延迟系统；要求极高性能且**事件处理线数 < CPU 逻辑核心数**时推荐（例如 CPU 开启超线程） |

#### 9.3.6 启动 Disruptor

```java
EventFactory<LongEvent> eventFactory = new LongEventFactory();
ExecutorService executor = Executors.newSingleThreadExecutor();
int ringBufferSize = 1024 * 1024; // RingBuffer 大小，必须是 2 的 N 次方

Disruptor<LongEvent> disruptor = new Disruptor<LongEvent>(eventFactory,
        ringBufferSize, executor, ProducerType.SINGLE,
        new YieldingWaitStrategy());

EventHandler<LongEvent> eventHandler = new LongEventHandler();
disruptor.handleEventsWith(eventHandler);

disruptor.start();
```

> [!warning] 硬约束
> `ringBufferSize` **必须是 2 的 N 次方**（示例 `1024 * 1024`）。

#### 9.3.7 发布事件（两阶段提交）

原文描述为**两阶段提交**，但列出的是三步：
1. 从 RingBuffer 获取下一个可写事件的**序号**；
2. 获取对应的事件对象，**写入数据**；
3. 将事件**提交**到 RingBuffer。

```java
// 发布事件；
RingBuffer<LongEvent> ringBuffer = disruptor.getRingBuffer();
long sequence = ringBuffer.next();   // 请求下一个事件序号；

try {
    LongEvent event = ringBuffer.get(sequence); // 获取该序号对应的事件对象；
    long data = getEventData();                 // 获取要通过事件传递的业务数据；
    event.set(data);
} finally {
    ringBuffer.publish(sequence);   // 发布事件；
}
```

> [!warning] publish 必须放 finally
> 事件**只有在提交之后**才会通知 EventProcessor 处理。若某请求的 sequence **未被提交**，会**堵塞后续的发布操作或其它的 producer**。
> 因此 `ringBuffer.publish` 必须包在 `finally` 中确保被调用。

> [!warning] 原文笔误标注
> 原文第三步写作"第三部"，应为"第三步"。

#### 9.3.8 关闭 Disruptor

```java
disruptor.shutdown();  // 关闭 disruptor，方法会堵塞，直至所有的事件都得到处理；
executor.shutdown();   // 关闭 disruptor 使用的线程池；如需关闭必须手动，disruptor 在 shutdown 时不会自动关闭；
```

### 9.4 汇总代码

```java
public class DisruptorPublisher implements EventPublisher {

    private class TestEventHandler implements EventHandler<TestEvent> {
        private TestHandler handler;

        public TestEventHandler(TestHandler handler) {
            this.handler = handler;
        }

        @Override
        public void onEvent(TestEvent event, long sequence, boolean endOfBatch)
                throws Exception {
            handler.process(event);
        }
    }

    private static final WaitStrategy YIELDING_WAIT = new YieldingWaitStrategy();

    private Disruptor<TestEvent> disruptor;
    private TestEventHandler handler;
    private RingBuffer<TestEvent> ringbuffer;
    private ExecutorService executor;

    public DisruptorPublisher(int bufferSize, TestHandler handler) {
        this.handler = new TestEventHandler(handler);
        executor = Executors.newSingleThreadExecutor();
        disruptor = new Disruptor<TestEvent>(EVENT_FACTORY, bufferSize,
                executor, ProducerType.SINGLE,
                YIELDING_WAIT);
    }

    @SuppressWarnings("unchecked")
    public void start() {
        disruptor.handleEventsWith(handler);
        disruptor.start();
        ringbuffer = disruptor.getRingBuffer();
    }

    @Override
    public void publish(int data) throws Exception {
        long seq = ringbuffer.next();
        try {
            TestEvent evt = ringbuffer.get(seq);
            evt.setValue(data);
        } finally {
            ringbuffer.publish(seq);
        }
    }

    //省略其它代码；
}
```

---

## 十、Java 线程的几个使用技巧

### 10.1 线程名

两种设置方式：
1. 构造函数：`new SuchThread("much-name");`
2. setter：`wow.setName("Just another thread name");`

> [!note] 线程名特性
> - **可变**：运行时可改，不必初始化时指定；`name` 字段就是个简单的字符串对象。
> - **不唯一**：不同线程可以有同样的名字。
> - **禁止 null**：把 `null` 用作线程名会**抛异常**。

### 10.2 线程优先级

| 常量 | 值 |
|---|---|
| `MIN_PRIORITY` | 1 |
| `NORM_PRIORITY`（主线程默认） | 5 |
| `MAX_PRIORITY` | 10 |

- 优先级介于 **1 ~ 10**，主线程默认 **5**。
- 每个新线程**默认继承父线程**的优先级 → 没设置过则全是 5。
- 通过 `getPriority()` / `setPriority()` 读写；**构造函数里没有这个功能**。

> [!tip] 这是常被忽视的属性
> 优先级是"通常被忽视的属性"，但确实可调。

### 10.3 线程本地存储（ThreadLocal）

两种推荐创建方式：
1. **静态变量**；
2. **单例实例中的属性**（这样可以是非静态的）。

```java
public static class CriticalData {
    public int transactionId;
    public int username;
}

public static final ThreadLocal<CriticalData> globalData = new ThreadLocal<CriticalData>();
```

> [!note] 作用域
> ThreadLocal 的作用域是**全局的**，只是对访问它的线程而言**好像是本地的**。

更有创意的用法：用它分配一块特定内存，让工作线程当**缓存**反复使用。

> [!warning] ThreadLocal 的代价
> **会造成内存空间的浪费**。只要线程还活着，它就一直存在；**除非你主动释放，否则不会被回收**。使用时应尽量保持简单。

### 10.4 什么时候用守护线程

| 判断 | 结论 |
|---|---|
| 进程**不必**等该线程结束即可终止 | 可设为**守护线程**（省掉正常关闭的麻烦，可立即结束） |
| 线程正在执行的操作**必须正确关闭**，否则有不良后果 | 必须是**用户线程**（如数据库录入或更新，不可中断） |

---

## 十一、使 volatile 字段具有原子性操作

### 11.1 为什么用 volatile

- 好处：**在多个线程间可见**；且**消除编译器对数据重读的优化**（避免数据没变时仍重读旧值）。

```java
// 没有 volatile
Thread 2:  int a = 5;
Thread 1:  a = 6;
// Thread 2: System.out.println(a); // prints 5 or 6

// 使用 volatile
Thread 2:  volatile int a = 5;
Thread 1:  a = 6;
// Thread 2: System.out.println(a); // prints 6 given enough time
```

### 11.2 为什么不频繁使用 volatile

- volatile 字段的读写**本质上比较慢**：写 volatile 字段时会**占据整个 CPU 流水线**来确认数据已写到缓存。
- 没有这个操作，下次读可能拿到旧值（**即使在同一线程中**）。
- 使用 volatile **大概会导致 10 倍的开销代价**。

### 11.3 volatile 的局限：**不保证原子性**

```java
Thread 2:  volatile int a = 5;
Thread 1:  a += 1;
Thread 2:  a += 2;
Thread 2:  System.out.println(a); // prints 6, 7 or 8 even given enough time.
```

> [!warning] 最危险的地方：它"经常看起来是对的"
> 一个 volatile 字段可能在多线程下**正常运行很多年**，然后一次偶然的改变就突然崩溃——可能是 **Java 版本改变**、**对象加载到内存的位置改变**，甚至只是运行前**多加载了其它 jar 包**。
> 根因：**读和写变量 a 的操作是相互分离的**，构成竞争条件。

### 11.4 正确做法

使用 `AtomicXxx` 类——这些类用一些方法**封装了 volatile 字段**（如 `AtomicInteger` 的 `incrementAndGet()` 等 CAS 操作）。

---

## 十二、单例模式讨论篇：单例模式与垃圾回收

### 12.1 HotSpot 的可达性分析（根搜索算法）

对任何"活"的对象，一定能最终追溯到其存活在**堆栈或静态存储区**之中的引用。以 **GC Roots** 为起点向下搜索，能到达的堆中对象就是"活"的、不可回收。

可作为 **GC Roots** 的对象：

| # | 根 |
|---|---|
| ① | 虚拟机栈（栈帧中的本地变量表）中的引用的对象 |
| ② | 方法区中的**类静态属性**引用的对象 |
| ③ | 方法区中的**常量**引用的对象 |
| ④ | 本地方法栈中 **JNI** 的引用的对象 |

> [!note] 单例为什么不会被收集
> Java 中单例模式创建的对象被**自己类中的静态属性**所引用 → 符合第 **②** 条 → 单例对象不会被 JVM 垃圾收集。

### 12.2 单例类本身会被卸载吗？

JVM 对**方法区**也有垃圾收集机制。若单例类被收集，堆中对象就失去到根的路径，必然被收集。HotSpot **卸载类的三个判定条件**（**必须全部满足**）：

| # | 条件 |
|---|---|
| ① | 该类**所有的实例**都已经被回收（java 堆中不存在该类的任何实例） |
| ② | 加载该类的 **ClassLoader 已经被回收** |
| ③ | 该类对应的 `java.lang.Class` 对象**没有任何地方被引用**，无法在任何地方通过反射访问该类的方法 |

> [!note] 结论
> 单例类显然**不满足条件①**（静态引用指向堆中单例对象，实例一直存在），所以**单例类也不会被卸载**。
> 只要单例类中的静态引用指向 JVM 堆中的单例对象，**单例类和单例对象都不会被垃圾收集**。

---

## 十三、如何通过编程发现 Java 死锁

### 13.1 ThreadMXBean 的两个方法

| 方法 | 引入版本 | 能检测 |
|---|---|---|
| `findMonitorDeadlockedThreads()` | Java 5 | 只能检测 **monitor locks**（例如同步块） |
| `findDeadlockedThreads()` | Java 6 | 还能检测 **owner locks**（`java.util.concurrent`）引起的死锁 |

> [!note] 编程思想
> 把对死锁的**周期性检测**封装到一个**可重用组件**里，之后只需启动它、随它去。

### 13.2 调度：Executor 框架

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
this.scheduler.scheduleAtFixedRate(deadlockCheck, period, period, unit);
```

允许用户提供检测到死锁时触发的行为：

```java
void handleDeadlock(final ThreadInfo[] deadlockedThreads);
```

### 13.3 检测类实现

```java
public interface DeadlockHandler {
  void handleDeadlock(final ThreadInfo[] deadlockedThreads);
}

public class DeadlockDetector {

  private final DeadlockHandler deadlockHandler;
  private final long period;
  private final TimeUnit unit;
  private final ThreadMXBean mbean = ManagementFactory.getThreadMXBean();
  private final ScheduledExecutorService scheduler =
      Executors.newScheduledThreadPool(1);

  final Runnable deadlockCheck = new Runnable() {
    @Override
    public void run() {
      long[] deadlockedThreadIds = DeadlockDetector.this.mbean.findDeadlockedThreads();

      if (deadlockedThreadIds != null) {
        ThreadInfo[] threadInfos =
            DeadlockDetector.this.mbean.getThreadInfo(deadlockedThreadIds);

        DeadlockDetector.this.deadlockHandler.handleDeadlock(threadInfos);
      }
    }
  };

  public DeadlockDetector(final DeadlockHandler deadlockHandler,
      final long period, final TimeUnit unit) {
    this.deadlockHandler = deadlockHandler;
    this.period = period;
    this.unit = unit;
  }

  public void start() {
    this.scheduler.scheduleAtFixedRate(
        this.deadlockCheck, this.period, this.period, this.unit);
  }
}
```

### 13.4 Handler 实现（打印堆栈）

```java
public class DeadlockConsoleHandler implements DeadlockHandler {
  @Override
  public void handleDeadlock(final ThreadInfo[] deadlockedThreads) {
    if (deadlockedThreads != null) {
      System.err.println("Deadlock detected!");

      Map<Thread, StackTraceElement[]> stackTraceMap = Thread.getAllStackTraces();
      for (ThreadInfo threadInfo : deadlockedThreads) {
        if (threadInfo != null) {
          for (Thread thread : Thread.getAllStackTraces().keySet()) {
            if (thread.getId() == threadInfo.getThreadId()) {
              System.err.println(threadInfo.toString().trim());
              for (StackTraceElement ste : thread.getStackTrace()) {
                System.err.println("t" + ste.toString().trim());
              }
            }
          }
        }
      }
    }
  }
}
```

> [!warning] 缺陷：暂时等待会被误报
> 当一个线程**只是暂时等待**时，可能被当作暂时的死锁 → **错误警报**。
> 处理死锁时，原始线程可能已不存在，`findDeadlockedThreads` 会返回无此类线程 → 必须警惕 **`NullPointerException`**。

### 13.5 测试与输出

```java
DeadlockDetector deadlockDetector = new DeadlockDetector(new DeadlockConsoleHandler(), 5, TimeUnit.SECONDS);
deadlockDetector.start();

final Object lock1 = new Object();
final Object lock2 = new Object();

Thread thread1 = new Thread(new Runnable() {
  @Override
  public void run() {
    synchronized (lock1) {
      System.out.println("Thread1 acquired lock1");
      try {
        TimeUnit.MILLISECONDS.sleep(500);
      } catch (InterruptedException ignore) { }
      synchronized (lock2) {
        System.out.println("Thread1 acquired lock2");
      }
    }
  }
});
thread1.start();

Thread thread2 = new Thread(new Runnable() {
  @Override
  public void run() {
    synchronized (lock2) {
      System.out.println("Thread2 acquired lock2");
      synchronized (lock1) {
        System.out.println("Thread2 acquired lock1");
      }
    }
  }
});
thread2.start();
```

输出：

```
Thread1 acquired lock1
Thread2 acquired lock2
Deadlock detected!
“Thread-1” Id=11 BLOCKED on java.lang.Object@68ab95e6 owned by “Thread-0” Id=10
deadlock.DeadlockTester$2.run(DeadlockTester.java:42)
 java.lang.Thread.run(Thread.java:662)
“Thread-0” Id=10 BLOCKED on java.lang.Object@58fe64b9 owned by “Thread-1” Id=11
 deadlock.DeadlockTester$1.run(DeadlockTester.java:28)
 java.lang.Thread.run(Thread.java:662)
```

> [!warning] 检测频率建议
> **死锁检测的开销可能会很大**，需用你的程序实测是否真的需要、多久检测一次。
> 建议**检测时间间隔至少为几分钟**——更频繁的检测没有太大意义（示例中的 5 秒仅用于演示）。

---

## 十四、POJO 中使用 ThreadLocal 实现 Java 嵌套事务

### 14.1 嵌套事务语义

- 事务**可以嵌套**；内层或外层事务可在**不影响其他事务**的条件下回滚或提交。
- 新建的事务嵌套在外层事务中。内层事务完成（回滚或提交）后，外层事务再回滚或提交，**不会影响内层事务**。
- 顺序：**先关闭最内层的事务**，再逐步移到外层事务。

### 14.2 事务管理接口

```java
import java.sql.Connection;

public interface TransactionManager {
    Connection getConnection();
    void beginTransaction();
    void commit();
    void rollback();
}
```

### 14.3 单线程实现：用 Stack 保存连接

```java
public class TransactionManagerStackImpl implements TransactionManager {

    private Stack<Connection> connections = new Stack<Connection>();

    @Override
    public Connection getConnection() {
        if (connections.isEmpty()) {
            this.addConn();
        }
        return connections.peek();
    }

    @Override
    public void beginTransaction() {
        this.addConn();
    }

    @Override
    public void commit() {
        try {
            if (connections.peek() != null && !connections.peek().isClosed()) {
                System.out.println(connections.peek().toString() + "--Commit---");
                connections.peek().commit();
                connections.pop().close();
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void rollback() {
        try {
            if (connections.peek() != null && !connections.peek().isClosed()) {
                System.out.println(connections.peek().toString() + "--Rollback---");
                connections.peek().rollback();
                connections.pop().close();
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    private void addConn() {
        try {
            Connection con = this.getMysqlConnection();
            con.setAutoCommit(false);      // 自动提交设置为否
            connections.push(con);
            System.out.println(con.toString() + "--Conection---");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    private Connection getMysqlConnection() {
        return getConnection("com.mysql.jdbc.Driver",
                "jdbc:mysql://localhost:3306/testdb", "test", "test12345");
    }

    private Connection getConnection(String driver, String connection,
            String user, String password) {
        try {
            Class.forName(driver);
            return DriverManager.getConnection(connection, user, password);
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return null;
    }
}
```

| 成员 | 作用 |
|---|---|
| `private Stack<Connection> connections` | 事务遵循栈**"先进后出"**原则，用栈存储事务的连接 |
| `beginTransaction()` | 开启新事务并把连接入栈；`setAutoCommit(false)` |
| `getConnection()` | 获取当前事务的连接；栈空则新建并入栈 |
| `commit()` | 提交当前事务 → 关闭连接 → 出栈 |
| `rollback()` | 回滚当前事务 → 关闭连接 → 出栈 |

> [!warning] 原文笔误标注
> 原文多处存在关键字与标识符粘连（`importjava.sql.Connection;`、`newThreadLocal<TransactionManager>()`、`for (inti = 0; i< 3; i++)`、`newNestedMain(...)`、`returnnull;`），系抽取时空格丢失，非语法正确代码。

### 14.4 多线程扩展：ThreadLocal 包装

```java
public class TransactionManagerThreadLocal implements TransactionManager {

    private static final ThreadLocal<TransactionManager> tranManager = new ThreadLocal<TransactionManager>() {
        protected TransactionManager initialValue() {
            System.out.println(this.toString() + "--Thread Local Initialize--");
            return new TransactionManagerStackImpl();
        }
    };

    @Override
    public void beginTransaction() { tranManager.get().beginTransaction(); }

    @Override
    public void commit() { tranManager.get().commit(); }

    @Override
    public void rollback() { tranManager.get().rollback(); }

    @Override
    public Connection getConnection() { return tranManager.get().getConnection(); }
}
```

> [!note] 收益
> 多线程应用中，**每个线程都有其独立的事务和嵌套事务**——用 ThreadLocal 管理每个线程自己的 `Stack<Connection>`。

### 14.5 测试：提交内层、回滚外层

```java
public class NestedMain implements Runnable {

    private int v = 0;
    private String name;

    NestedMain(int v, String name) {
        this.v = v;
        this.name = name;
    }

    public static void main(String[] args) throws Exception {
        for (int i = 0; i < 3; i++) {
            NestedMain main = new NestedMain(i * 10, "Ravi" + i);
            new Thread(main).start();
        }
    }

    @Override
    public void run() {
        try {
            TransactionManagerThreadLocal local = new TransactionManagerThreadLocal();

            // Transaction 1 ( outer )
            local.beginTransaction();
            Connection con = local.getConnection();
            String sql = "INSERT INTO test_tran (emp_id, name) VALUES ('1" + v + "', '" + name + v + "')";
            this.insert(con, sql);

                // Transaction 2 ( Inner )
                local.beginTransaction();
                con = local.getConnection();
                sql = "INSERT INTO test_tran (emp_id, name) VALUES ('2" + v + "', '" + name + v + "')";
                this.insert(con, sql);
                local.commit();     // Committing 2

            local.rollback();       // Rollback 1 Outer

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

> [!info] 语料缺失说明
> 语料在 `this.insert(con, sql);` 之后**截断**，`insert(...)` 方法体、类的收尾大括号以及运行结果输出**均未包含在原文中**，此处如实标注缺失，不作补全。

> [!warning] SQL 拼接风险
> 示例为演示嵌套事务而直接拼接 SQL（`'1"+v+"'`），**存在 SQL 注入风险**，生产环境必须用 `PreparedStatement`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. L1 / L2 / L3 的归属与容量/速度关系？每核有几个 L1 Cache？
> 2. 一条缓存行多少字节？为什么 `long[1024*1024][6]` 的每一行刚好 64 字节（写出计算式）？
> 3. 行优先 vs 列优先遍历，哪个快？从"一次抓取 64 字节"的角度解释原因。
> 4. `ClassLoader.loadClass` 的同步块为什么会让 100 个线程全 BLOCKED？给出 dump 里的关键行。
> 5. LRU 缓存三行关键代码是什么？`LinkedHashMap` 构造函数的三个参数分别是多少？`accessOrder` 不设成 `true` 会怎样？
> 6. HashMap 底层结构叫什么？put 时先按什么定位数组、再按什么定位链表？
> 7. 为什么预设 HashMap 初始容量能提升性能？
> 8. fail-fast 靠哪个字段实现？该字段用什么修饰？能不能依赖 `ConcurrentModificationException` 做并发控制？
> 9. `entrySet()` 遍历为什么比 `keySet()` 快？
> 10. 「锁不是问题的根源，什么才是」？缩小锁范围、分离锁、用并发容器各自的收益与局限？
> 11. 100 张牌桌用分离锁后，竞争概率变为原来的多少？
> 12. 用 `ConcurrentHashMap` 后，`join()` 内部为什么仍需同步块？
> 13. ThreadLocal + ClassLoader 内存泄露的完整引用链是什么？为什么 Tomcat 热部署容易中招？
> 14. 未实现 `hashCode/equals` 的 key 放进 Map 为什么会造成"删不掉"的泄露？
> 15. `UncaughtExceptionHandler` 怎么注册？回调里 `t.getState()` 通常是什么？它除了重启线程还有什么用？
> 16. 读大文件时 `Scanner` 有什么必须注意的坑？写出 `sc.ioException()` 的检查位置。
> 17. Disruptor 相对 `BlockingQueue` 的三点增强？RingBuffer 大小约束？`publish` 为什么必须放 `finally`？
> 18. 三种 WaitStrategy 的性能/CPU 排序与各自适用场景？
> 19. `Sequence` 除了跟踪进度，另一个设计目的是什么？
> 20. 线程优先级范围？默认值？新线程继承谁的优先级？
> 21. volatile 的开销大概是多少倍？`a += 1` 为什么不是原子？正确替代是什么？
> 22. GC Roots 有哪四类？单例对象为什么不会被回收？类卸载的三个条件是什么、单例不满足哪一条？
> 23. `findMonitorDeadlockedThreads()` 与 `findDeadlockedThreads()` 的区别？建议的检测间隔是多久？
> 24. 嵌套事务为什么用 `Stack<Connection>`？多线程版本如何用 ThreadLocal 包装？

## 相关笔记

- **CPU缓存**
- **缓存行**
- **伪共享**
- **HashMap**
- **LinkedHashMap**
- **ConcurrentHashMap**
- **锁竞争**
- **volatile**
- **ThreadLocal**
- **内存泄漏**
- **Disruptor**
- **UncaughtExceptionHandler**
- **死锁检测**
- [[单例模式]]
- **GC Roots**
- **嵌套事务**
- [[importNew]]
- [[importNew1]]
- [[Java QA]]
