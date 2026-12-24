---
title: Commons-Collection
source: "1e74674871548445.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Apache Commons Collections
  - 集合框架
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 24975
---

# Commons-Collection

> [!abstract] 全文主线
> 本文用 Apache Commons Collections 的“装饰 + 函数组合”模型解决排序、判定、转换、原地操作、迭代器、Bag、Buffer 与扩展 Map 问题。核心抽象是 `Comparator`、`Predicate`、`Transformer`、`Closure`，核心用法是把小对象通过 `Chain`、`If`、`While`、`Predicated*` 等装饰器组合起来。

> [!warning] 语料范围与版本
> 语料从 `4.3` 开始，第 4 章缺 `4.1/4.2`；第 5 章从 `5.2` 开始并缺 `5.13`。示例使用 `org.apache.commons.collections` 包、raw type 和 `new Long(...)` 等旧式写法，明显面向较早版本；迁移到 Commons Collections 4 时应核对包名、泛型与构造 API。

---

## 第4章 Comparator、Predicate、Transformer 与 Closure

### 4.3 反转一个 Comparator

用 `ReverseComparator` 装饰已有比较器，不改原比较逻辑：

```java
Comparator myComparator = new MyComparator();
Comparator reverseComparator = new ReverseComparator(myComparator);

Chapter c1 = new Chapter();
c1.setName("A");
Chapter c2 = new Chapter();
c2.setName("B");
System.out.println(reverseComparator.compare(c1, c2));
// 输出：1
```

`MyComparator` 按 `Chapter.name` 比较，`"A" < "B"` 时原比较器返回负数，反转后应返回正数。

> [!warning] 原文矛盾
> 示例输出是 `1`，但紧接着文字说 `ReverseComparator` 返回 `-1`；二者冲突。按“反转比较结果”的定义与示例输出，应以**正数 `1`**为准。

### 4.4 Comparators 链

`ComparatorChain` 依次执行比较器：前一项返回 `0` 才进入下一项，相当于 SQL 的多列 `ORDER BY`。

```java
ComparatorChain chain = new ComparatorChain();
chain.addComparator(new BeanComparator("lastName"));
chain.addComparator(new BeanComparator("firstName"));
chain.addComparator(new BeanComparator("age"), true); // true：降序
Arrays.sort(persons, chain);
```

排序键顺序：`lastName ASC → firstName ASC → age DESC`。`ComparatorChain` 本身实现 `Comparator`，可传给任何接受比较器的 API。

| 排序位置 | 比较器 | 方向 | 何时执行 |
|---|---|---|---|
| 1 | `BeanComparator("lastName")` | 升序 | 总是 |
| 2 | `BeanComparator("firstName")` | 升序 | 姓相同 |
| 3 | `BeanComparator("age")` | 降序 | 姓、名都相同 |

> [!note] 使用边界
> 大数据集优先让数据库 `ORDER BY`；`ComparatorChain + BeanComparator` 更适合内存集合或前端可切换的多字段排序。

### 4.5 比较空值

`NullComparator` 在自定义比较器外增加 null 顺序：

```java
Comparator bookComparator = new BeanComparator("name");
Comparator nullLast = new NullComparator(bookComparator);
Book[] books = {book1, null, book2};
Arrays.sort(books, nullLast);
```

| 构造 | null 语义 | 排序位置 |
|---|---|---|
| `new NullComparator(delegate, true)` | null 大于任意非 null | 最后 |
| `new NullComparator(delegate, false)` | null 小于任意非 null | 最前 |

普通属性比较器遇到 null 可能异常；`NullComparator` 与 `ReverseComparator` 都是 **装饰器模式**。

### 4.6 按固定顺序排序的 Comparator

```java
String[] fixedOrder = {"1", "5", "a", "2"};
Comparator fixed = new FixedOrderComparator(fixedOrder);
System.out.println(fixed.compare("a", "5") > 0); // true
```

固定数组就是排序字典，适用于星期、状态流转、业务等级等非自然序。比较不在字典中的 `"b"` 会报错。

组合属性排序与 null 处理：

```java
Comparator valueComparator = new FixedOrderComparator(valueOrder);
valueComparator = new NullComparator(valueComparator);
valueComparator = new BeanComparator("value", valueComparator);
```

> [!warning] 未知值
> 固定顺序比较器不是自然排序兜底；输入值必须先纳入顺序表，或由业务在比较前显式归一化。

### 4.7 简单预测

`Predicate` 把布尔判断封装成对象：

```java
public interface Predicate {
    boolean evaluate(Object value);
}

Predicate isTim = new EqualPredicate("Tim");
Predicate isString = new InstanceofPredicate(String.class);
```

| 实现 | `true` 条件 |
|---|---|
| `EqualPredicate` | `equals()` 相等 |
| `IdentityPredicate` | 引用 `==` 相等 |
| `NotPredicate` | 被包装 Predicate 返回 `false` |
| `InstanceofPredicate` | 对象属于给定类型 |
| `NullIsTruePredicate` | null 按 `true` 处理 |
| `NotNullPredicate` | 对象非 null |
| `TruePredicate` / `FalsePredicate` | 恒真 / 恒假 |
| `UniquePredicate` | 对象第一次出现；内部用 `HashSet` 记忆 |

> [!warning] 原文笔误
> 原文写 `IndentityPredicate`，正确类名为 `IdentityPredicate`。`UniquePredicate` 是有状态 Predicate，不应当按纯函数理解。

### 4.8 定制的 Predicate

把校验、过滤或复杂业务条件封装在实现类中：

```java
public class SimplePredicate implements Predicate {
    @Override
    public boolean evaluate(Object obj) {
        // 具体校验逻辑
        return true;
    }
}
```

调用方只依赖 `Predicate`，替换实现即可升级规则。

> [!warning] 原文笔误
> 语料代码写成 `public SimplePredicate implements Predicate`，缺少 `class`；上例已纠正语法。

### 4.9 创建一个组合的 Predicate

```java
Predicate isTim = new EqualPredicate("Tim");
Predicate isDouble = new InstanceofPredicate(Double.class);
Predicate isNotNull = NotNullPredicate.INSTANCE;
Predicate[] ps = {isTim, isDouble, isNotNull};

Predicate and = new AndPredicate(isTim, isNotNull);
Predicate or = new OrPredicate(isTim, isNotNull);
Predicate all = new AllPredicate(ps);
Predicate one = new OnePredicate(ps);
Predicate any = new AnyPredicate(ps);
Predicate none = new NonePredicate(ps);
```

| 组合 | 返回 `true` 的条件 |
|---|---|
| `AndPredicate(a,b)` | 两者都真 |
| `OrPredicate(a,b)` | 至少一个真 |
| `AllPredicate(array)` | 全部为真 |
| `OnePredicate(array)` | **恰好一个**为真 |
| `AnyPredicate(array)` | 至少一个为真 |
| `NonePredicate(array)` | 全部为假 |

> [!note] 语料缺口
> 原文在 `OnePredicate` 的注释处截断；“恰好一个为真”按该类语义补明，需与“至少一个为真”的 `AnyPredicate` 区分。

### 4.10 Transforming Objects

`Transformer` 表达“输入对象 → 新对象”：

```java
public interface Transformer {
    Object transform(Object input);
}

Transformer authorOfBook = new Transformer() {
    public Object transform(Object input) {
        Book book = (Book) input;
        return book.getAuthor();
    }
};
```

原文约束 Transformer 不修改输入对象；它应返回转换结果，把领域对象之间的映射隔离出来。

### 4.11 创建一个 Transformer 链

`ChainedTransformer` 把前一个输出作为后一个输入：

```java
Transformer multiply = input ->
        Long.valueOf(((Long) input).longValue() * 100);
Transformer increment = input ->
        Long.valueOf(((Long) input).longValue() + 1);
Transformer chain = new ChainedTransformer(
        new Transformer[]{multiply, increment});

Long result = (Long) chain.transform(Long.valueOf(34));
// 34 * 100 + 1 = 3401
```

> [!note] 数据流
> `34 → multiply → 3400 → increment → 3401`。链中相邻 Transformer 的输出/输入类型必须兼容，否则运行时类型转换失败。

### 4.12 使用条件 Transformer

`SwitchTransformer` 按 Predicate 数组选择同位置的 Transformer，均不匹配时使用默认转换器：

```java
Predicate isEven = input -> ((Integer) input) % 2 == 0;
Predicate isOdd = new NotPredicate(isEven);
Transformer oddTransform = input -> ((Integer) input) * 2;
Transformer evenTransform = input -> ((Integer) input) * 3;

Transformer conditional = new SwitchTransformer(
        new Predicate[]{isOdd, isEven},
        new Transformer[]{oddTransform, evenTransform},
        NOPTransformer.getInstance());
```

| 输入判断 | 执行转换 |
|---|---|
| `isOdd` | 乘 2 |
| `isEven` | 乘 3 |
| 都不匹配 | `NOPTransformer`，原样返回输入 |

数组位置必须一一对应；Predicate 顺序会影响第一个命中的分支。

### 4.13 写一个终止条件

原文标题写“终止条件”，正文实际讲 `Closure`：封装对对象执行、通常会产生副作用的操作。

```java
public interface Closure {
    void execute(Object input);
}

Closure discount = input -> {
    Product product = (Product) input;
    product.setPrice(product.getPrice() * 0.6);
};
```

价格 `100` 执行后为 `60`。

| 抽象 | 返回值 | 是否修改输入 |
|---|---|---|
| `Transformer` | 有 | 原文要求不修改，返回新结果 |
| `Closure` | `void` | 用于修改/操作传入对象 |

### 4.14 Chaining Closures

`ChainedClosure` 把**同一个对象**依次交给每个 Closure：

```java
Closure setName = input -> ((Product) input).setName("aa");
Closure setPrice = input -> ((Product) input).setPrice(100);
Closure chain = new ChainedClosure(new Closure[]{setName, setPrice});
chain.execute(product);
// product: name=aa, price=100.0
```

> [!note] 与 ChainedTransformer 的区别
> `ChainedTransformer` 传递“上一步返回值”；`ChainedClosure` 始终传递同一对象并累积副作用。

### 4.15 使用带有条件的 Closure

```java
Closure conditional = new IfClosure(predicate, closure1, closure2);
conditional.execute(value);
```

Predicate 为真执行 `closure1`，否则执行 `closure2`。因为 `IfClosure` 本身也实现 `Closure`，可以嵌套：

```java
Closure if1 = new IfClosure(predicate1, closure1, closure2);
Closure if2 = new IfClosure(predicate2, if1, new NOPClosure());
```

`predicate2=false` 时执行无操作的 `NOPClosure`；为真时进入 `if1` 再判断 `predicate1`。

### 4.16 使用带有 Loops 的 Closure

```java
Closure whileOrDoWhile = new WhileClosure(predicate, body, true);
Closure fiveTimes = new ForClosure(5, body);
```

| 构造 | 行为 |
|---|---|
| `WhileClosure(predicate, body, false)` | 先判断，再循环执行，类似 `while` |
| `WhileClosure(predicate, body, true)` | 先执行一次，再判断，类似 `do...while` |
| `ForClosure(5, body)` | 固定执行 5 次 |

> [!warning] 原文笔误
> 标题与正文多次写 `Clousre`、`Predicat`，正确拼写为 `Closure`、`Predicate`；示例变量类型应为大写 `Closure`。

---

## 第5章 迭代器与扩展集合

> [!warning] 编号缺口
> 语料未提供 `5.1`，并从 `5.12` 跳到 `5.14`；下面保持 `5.2—5.12、5.14—5.20` 的原始范围，不补造 `5.1/5.13`。

### 5.2 使用一个遍历的 Iterator

`LoopingIterator` 到达尾部后回到开头：

```java
List drivers = Arrays.asList("A", "B", "C");
LoopingIterator it = new LoopingIterator(drivers);
for (int i = 0; i < 6; i++) {
    System.out.print(it.next());
}
// ABCABC
```

- 非空集合上 `hasNext()` 一直为 `true`，调用者必须提供停止条件。
- 适合周期遍历、轮询调度和重复命令。
- 实现 `ResettableIterator`，`reset()` 返回构造时的起始位置。

> [!warning] 无限循环
> 不能写 `while (it.hasNext())` 期待自然结束；对 `LoopingIterator` 这会形成无限循环。

### 5.3 遍历一个数组的其中一部分

尽管原文问题写“ArrayList 的一部分”，`ArrayListIterator` 示例实际遍历的是**数组区间**：

```java
String[] values = {"A", "B", "C", "D", "E", "F"};
ArrayListIterator it = new ArrayListIterator(values, 0, 3);
while (it.hasNext()) {
    System.out.println(it.nextIndex() + " " + it.next());
}
// 0 A / 1 B / 2 C
```

构造参数是数组、起始位置、终止位置；示例说明终止位置 `3` 不包含在遍历结果中。`new ArrayListIterator(values, 2)` 从索引 2 遍历到末尾。

- `reset()` 回到构造时起点。
- `set(value)` 修改底层数组中最近一次 `next()`/`previous()` 返回的位置。
- 未先调用 `next()` 或 `previous()` 就 `set()` 会报错。

### 5.4 使用一个 Predicate 过滤 Collection

```java
Predicate booksOnly = new InstanceofPredicate(Book.class);
Iterator filtered = new FilterIterator(items.iterator(), booksOnly);
```

| API | 是否修改原集合 | 结果 |
|---|---|---|
| `FilterIterator(iterator, p)` | 否 | 惰性遍历匹配项 |
| `CollectionUtils.filter(collection, p)` | **是** | 原地移除不匹配项 |
| `CollectionUtils.select(collection, p)` | 否 | 新集合：匹配项 |
| `CollectionUtils.selectRejected(collection, p)` | 否 | 新集合：不匹配项 |

> [!warning] 破坏性差异
> `filter()` 会改变传入集合；只想读取筛选结果时使用 `FilterIterator`、`select()` 或 `selectRejected()`。

### 5.5 遍历集合中唯一的元素

```java
List medals = Arrays.asList("gold", "silver", "silver", "gold", "bronze");
Iterator unique = new UniqueFilterIterator(medals.iterator());
// gold, silver, bronze
```

`UniqueFilterIterator` 记录已返回元素，仅放行首次出现者；相等性依赖 `equals()` 与 `hashCode()`。它等价于 `FilterIterator + UniquePredicate`。

### 5.6 使用 Bag

`Bag` 是带计数的多重集合，同一对象可存多次：

```java
Bag bag = new HashBag();
bag.add("TEST1", 100);
bag.add("TEST2", 500);
System.out.println(bag.getCount("TEST1")); // 100
bag.remove("TEST1", 1);                   // 余 99
```

| 实现 | 底层结构 | 取舍 |
|---|---|---|
| `HashBag` | `HashMap` | 查找效率，元素无排序保证 |
| `TreeBag` | `TreeMap` | 按比较顺序组织元素 |

Bag 并非语义完全标准的 Collection：

- `remove(x, n)`：删除 `x` 的 n 个副本。
- `removeAll(c)`：按 `c` 中每个元素的出现次数扣减。例如 Bag 有 100 个 A、参数有 50 个 A，剩 50。
- `containsAll(c)`：Bag 对每个元素的计数都不少于 `c` 才为真。
- `add()`、`retainAll()` 等也必须按“计数”而非单纯成员关系理解。

### 5.7 使用 Buffer

`Buffer` 表示临时阶段数据，可作为 FIFO、优先队列、消息队列或 I/O 缓冲。

```java
Buffer buffer = new UnboundedFifoBuffer();
buffer.add("A");
buffer.add("B");
buffer.add("C");
buffer.remove(); // A
buffer.add("E");
System.out.println(buffer.remove()); // B
// 剩余 [C, E]
```

| 实现/操作 | 失败行为 |
|---|---|
| 空 Buffer 的 `get()`/`remove()` | `BufferUnderflowException` |
| `new BoundedFifoBuffer(2)` 满后 `add()` | `BufferOverflowException` |
| JDK `Queue` 对应非异常方法 | 原文概括为失败时返回 false；实际应按具体 Queue 方法核对 |

> [!warning] Queue 对比需精确到方法
> JDK `Queue.add()` 失败可抛异常，`offer()` 才返回 `false`；`remove()` 抛异常，`poll()` 返回 `null`。原文“Queue 的 add/remove 失败返回 false”过度概括，不能照搬。

### 5.8 创建一个优先队列

`PriorityBuffer` 按 `Comparator` 决定移除顺序；未提供 Comparator 时元素必须实现 `Comparable`。

```java
Buffer priority = new PriorityBuffer();
priority.add(2L);
priority.add(1L);
priority.add(20L);
priority.add(18L);
priority.add(7L);
while (priority.size() > 0) {
    System.out.println(priority.remove());
}
// 1, 2, 7, 18, 20
```

- 自定义优先级：`new PriorityBuffer(new MyComparator())`。
- **迭代器输出无序**；只有 `remove()` 顺序体现优先级。

> [!warning] 表示顺序不等于弹出顺序
> 不要用 `iterator()` 结果验证优先级队列；堆结构只保证堆顶/移除顺序。

### 5.9 使用一个 Blocking Buffer

`BlockingBuffer.decorate(buffer)` 让空缓冲上的 `get()`/`remove()` 阻塞，直到有元素可返回：

```java
Buffer buffer = BlockingBuffer.decorate(new UnboundedFifoBuffer());
Thread consumer = new Thread(() -> {
    while (true) {
        String message = (String) buffer.remove();
        System.out.println(message);
    }
});
consumer.start();
buffer.add("A");
Thread.sleep(5000);
buffer.add("B");
```

它适合流水线：`BlockingBuffer → component → BlockingBuffer → component`。只有多线程生产/消费时阻塞语义才有价值，概念对应 JDK 的 **BlockingQueue**。

### 5.10 存储多个值在 Map 中

`MultiMap` 把每个 key 映射到一个 Collection：

```java
MultiMap map = new MultiHashMap();
map.put("ONE", "TEST");
map.put("ONE", "HELLO");
Collection values = (Collection) map.get("ONE");
// [TEST, HELLO]
```

- `remove(key, value)` 删除一个键值关联。
- `get(key)` 返回 Collection。
- 多对多关系可用两个方向相反的 MultiMap 表示。

> [!warning] 原文笔误
> 原文后文写 `MutilMap`，正确名称是 `MultiMap`。

### 5.11 通过一个值获取一个 key

`BidiMap` 要求 key 与 value 都唯一，可双向查询：

```java
BidiMap map = new DualHashBidiMap();
map.put("i1", "A");
map.put("i2", "B");
String key = map.inverseBidiMap().get("A").toString(); // i1
String value = map.get("i1").toString();              // A

map.put("i4", "A");  // 替换旧的 i1=A
map.put("i2", "BB"); // 替换 i2 的旧 value
```

| 实现 | 内部机制/约束 |
|---|---|
| `DualHashBidiMap` | 两个 `HashMap` 分别维护正向与反向映射 |
| `DualTreeBidiMap` | 两个 `TreeMap`，按比较规则排序 |
| `TreeBidiMap` | 红黑树节点同时表示 key/value，二者都须 `Comparable`，节省双 Map 空间 |

> [!warning] 原文错误
> 原文称 `DualTreeBidiMap` “记录插入顺序”，但 `TreeMap` 的核心语义是**按键比较排序**，不是插入顺序。重复 key 或 value 会以新映射替换旧映射，以维持双向唯一。

### 5.12 使用一个大小写不敏感的 Map

```java
Map grades = new CaseInsensitiveMap();
grades.put("Puckett", "D+");
grades.put("Flatt", "A-");
System.out.println(grades.get("puckett")); // D+
System.out.println(grades.get("FLATT"));   // A-
```

仅针对 String key 的大小写归一化访问；`"Test"` 可由 `"TEST"`、`"test"`、`"tEST"` 取得。

### 5.14 限制 Map 的值

`PredicatedMap` 在写入时分别验证 key 和 value：

```java
Predicate onlyString = new InstanceofPredicate(String.class);
Predicate greenOrRed = new OrPredicate(
        new EqualPredicate("green"),
        new EqualPredicate("red"));
Map map = PredicatedMap.decorate(new HashMap(), onlyString, greenOrRed);

map.put("tony", "green");
map.put(4.0, "green");    // IllegalArgumentException
map.put("alice", "purple"); // IllegalArgumentException
```

`decorate(map, keyPredicate, valuePredicate)`：第二个参数校验 key，第三个参数校验 value；某个 Predicate 传 `null` 表示该侧不校验。

> [!warning] 装饰时即校验
> 先向普通 Map 放入非法数据，再调用 `PredicatedMap.decorate(...)`，装饰阶段就会抛 `IllegalArgumentException`，不是等下一次 `put()` 才检查。

### 5.15 限制 List 的内容

```java
Predicate onlyEven = input -> ((Integer) input) % 2 == 0;
List list = PredicatedList.decorate(new ArrayList(), onlyEven);
list.add(2);
list.add(1); // IllegalArgumentException
```

同类装饰器包括：`PredicatedBag`、`PredicatedBuffer`、`PredicatedCollection`、`PredicatedList`、`PredicatedMap`、`PredicatedSet`、`PredicatedSortedBag`、`PredicatedSortedMap`、`PredicatedSortedSet`。

### 5.16 转换 Collection 中的元素

```java
Transformer reverse = object -> StringUtils.reverse(object.toString());
List values = Arrays.asList("A1", "B2", "C3", "D4");
CollectionUtils.transform(values, reverse);
System.out.println(values); // [1A, 2B, 3C, 4D]
```

`CollectionUtils.transform(collection, transformer)` 将每个元素替换为转换结果，**原地修改**传入集合。

> [!warning] 可变性
> 不要把它当作 Stream `map()` 式的新集合操作；传入固定大小或不支持替换的集合实现时，应先核对其变更能力。

### 5.17 创建一个最少最近使用缓存

`LRUMap(maxSize)` 达到容量后移除最近最少使用项：

```java
Map cache = new LRUMap(3);
cache.put("MSFT", 0.03F);
cache.put("TSC", 0.001F);
cache.put("LU", 23.30F);
cache.get("TSC");
cache.get("LU");
cache.put("AA", 203.20F);
```

> [!warning] 原文示例不能证明 LRU 淘汰
> 原文随后检查 `!cache.containsKey("CSCO")`，但 `CSCO` 从未被 `put()`，所以无论是否发生淘汰都为真。按访问序列，最可能被淘汰的是未再次访问的 `MSFT`；应检查 `!cache.containsKey("MSFT")` 才能验证示例意图。

原文建议大量缓存需求改用专门缓存产品（示例点名 OSCache），不要把 `LRUMap` 当作完整缓存系统。

### 5.18 使用一个 Lazy Map

`LazyMap` 在第一次 `get(key)` 时把 key 交给 Transformer 创建 value，并回写被装饰 Map：

```java
Transformer reverseString = key -> StringUtils.reverse((String) key);
Map backing = new HashMap();
Map lazy = LazyMap.decorate(backing, reverseString);
System.out.println(lazy.get("Thomas")); // samohT
```

后续同一 key 直接从 backing Map 读取。适合“短 key → 昂贵对象”，例如主键首次访问时查询数据库。

可与 LRU 组合：

```java
Map backing = new LRUMap(2);
Map lazy = LazyMap.decorate(backing, new MyTransformer());
```

> [!warning] 并发与副作用
> 原文未讨论线程安全；若多个线程同时首次读取同一 key，Transformer 是否重复执行取决于装饰对象及同步策略，不能把该模式直接等同于并发缓存的原子加载。

### 5.19 计算集合中元素出现的次数

```java
List values = Arrays.asList("A", "B", "C", "C", "B", "B");
Predicate isC = new EqualPredicate("C");
int c = CollectionUtils.countMatches(values, isC); // 2
int b = CollectionUtils.cardinality("B", values); // 3
Map counts = CollectionUtils.getCardinalityMap(values);
// {A=1, B=3, C=2}
```

| API | 统计方式 |
|---|---|
| `countMatches(collection, predicate)` | Predicate 为真的元素数 |
| `cardinality(object, collection)` | 与指定对象相等的出现次数 |
| `getCardinalityMap(collection)` | 每个唯一对象到次数的 Map |

> [!warning] 原文笔误
> 原文写 `coutMatches`，正确方法为 `countMatches`。

### 5.20 对 Collection 执行一些操作

设元素 `e` 在 A、B 中的计数分别为 $c_A(e)$、$c_B(e)$：

| 操作 | 结果计数公式 |
|---|---|
| `union(A,B)` | $\max(c_A(e), c_B(e))$ |
| `intersection(A,B)` | $\min(c_A(e), c_B(e))$ |
| `disjunction(A,B)` | $|c_A(e)-c_B(e)|$ |
| `subtract(A,B)` | $\max(c_A(e)-c_B(e),0)$ |

```java
List a = Arrays.asList("1", "2", "3", "3", "4", "5");
List b = Arrays.asList("3", "4", "4", "5", "6", "7");

CollectionUtils.union(a, b);        // [1,2,3,3,4,4,5,6,7]
CollectionUtils.intersection(a, b); // [3,4,5]
CollectionUtils.disjunction(a, b);  // [1,2,3,4,6,7]
CollectionUtils.subtract(a, b);     // [1,2,3]
```

> [!note] 不是 Set 运算
> 四种操作都保留“出现次数”语义。`3` 在 A 中 2 次、B 中 1 次，所以 disjunction 仍保留 1 个 `3`。

> [!warning] 原文数据不一致
> 语料代码中的 A 为 `[1,2,3,3,4,5]`，但输出说明前缀写成 `A: {1,2,2,2,3,3,4,5}`；后续四个结果与代码数组一致，应把该前缀视为笔误。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `ReverseComparator` 如何改变原比较器结果？原文 4.3 的输出与说明哪里冲突？
> 2. `ComparatorChain` 什么时候进入下一个比较器？如何表达 `lastName ASC, firstName ASC, age DESC`？
> 3. `NullComparator(delegate, true/false)` 分别把 null 放在哪里？
> 4. `FixedOrderComparator` 遇到顺序表外的值会怎样？如何与 `BeanComparator`、`NullComparator` 组合？
> 5. `IdentityPredicate` 与 `EqualPredicate` 的相等语义有何区别？`UniquePredicate` 为什么是有状态的？
> 6. `OnePredicate`、`AnyPredicate`、`AllPredicate`、`NonePredicate` 分别何时返回真？
> 7. `Transformer` 与 `Closure` 对返回值和输入对象副作用的约定有何不同？
> 8. `ChainedTransformer` 与 `ChainedClosure` 在链上传递的是什么？
> 9. `WhileClosure` 的最后一个 boolean 如何切换 `while` 与 `do...while` 语义？
> 10. 为什么 `LoopingIterator` 不能用普通 `while (hasNext())` 作为停止条件？
> 11. `ArrayListIterator.set()` 何时才合法，它修改谁？
> 12. `CollectionUtils.filter()` 与 `select()/selectRejected()` 是否修改原集合？
> 13. `Bag` 的 `removeAll()`、`containsAll()` 为什么不能按普通 Set 语义理解？
> 14. `PriorityBuffer.iterator()` 为什么不能用于验证优先级？
> 15. `BlockingBuffer` 如何支撑流水线组件？它与 JDK `BlockingQueue` 的概念关系是什么？
> 16. `MultiMap`、`BidiMap`、`CaseInsensitiveMap` 分别解决哪种 Map 查询问题？
> 17. `DualHashBidiMap` 如何维持 value 唯一？原文对 `DualTreeBidiMap` 的哪项描述有误？
> 18. `PredicatedMap.decorate()` 三个参数分别是什么？已有非法数据何时被发现？
> 19. 原文 LRUMap 示例为什么没有验证出真实淘汰项？正确应检查哪个 key？
> 20. `union/intersection/disjunction/subtract` 对重复元素的计数公式分别是什么？

## 相关笔记

- **Apache Commons Collections**
- **Java集合框架**
- **Comparator**
- **装饰器模式**
- **Predicate**
- **Transformer**
- **Closure**
- **Iterator**
- **Bag**
- **Buffer**
- **BlockingQueue**
- **MultiMap**
- **BidiMap**
- **LRU缓存**
- **惰性加载**
