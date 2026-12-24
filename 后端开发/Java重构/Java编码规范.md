---
title: Java 编码规范（阿里 Java 开发手册规约摘要）
source: "cb44ee1abb34ccc6.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 编码规范
  - 代码重构
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 15685
---

# Java 编码规范（阿里 Java 开发手册规约摘要）

> [!abstract] 全文主线
> 一份**条目式**的 Java 工程规约，全部内容为「编号小节 + 逐条规则 + 正例/反例 + 说明」，覆盖 **五大块**：
> **1.x 编程规约**（命名 / 常量 / 格式 / OOP / 集合 / 并发 / 控制语句 / 其他）→ **2.x 异常与日志** → **3.x [[MySQL]] 规约**（建表 / 索引 / SQL）→ **4.x 应用分层（工程规约）** → **5.x 安全规约**。
> 每条规则都遵循同一写法：**强制/推荐 + 反例代码 + 原因说明**。复习时的目标不是"知道有这条"，而是**看到代码能立刻指出违反了第几条、以及底层原因（如 `Integer` 缓存区间、`SubList` 内部类、`toArray` 数组复用规则）。**

> [!note] 文档性质
> 原文含 `velocity` 模板、`RPC`、`SOA`、`二方库/一方库`、`DaoException/ServiceException`、`mppserver_monitor_timeZoneConvert.log` 等表述，是典型的**阿里系 Java 开发手册（规约）体系**，面向**高并发分布式 Java 服务端**。

> [!warning] 语料缺失与编号断点（照实标注，不补写）
> - **1.8 整节缺失**：原文从 1.7 控制语句直接到 1.9 其他。
> - **1.5 集合处理**：条目从 8 直接跳到 **11**（**9、10 缺失**）。
> - **1.6 并发处理**：条目从 11 直接跳到 **14**（**12、13 缺失**）。
> - **1.9 其他**只有 4 条；**5.1 安全规约**只有 3 条（原文到此结束）。
> - 原文**没有章标题**，只有 `1.1`、`2.1` 这样的编号；本笔记的 `##` 篇名是依据内容归纳的，**小节编号一律照抄原文**。
> - 3.2 第 5 条正例 SQL 末尾有一个多余的 `8.`（`... where a.id=b.id 8.`），属原文排版残留，照实保留。

---

## 编程规约（1.x）

### 1.1 命名规范

> [!tip] 本节定位
> 14 条硬性约定。最容易踩的是 **`is` 前缀布尔字段** 与 **各层方法前缀**。

| # | 规则 | 要点 |
|---|---|---|
| 1 | 类命名前缀/后缀 | 抽象类用 **`Abstract` 或 `Base` 开头**；异常类用 **`Exception` 结尾**；测试类以**被测试类名开头 + `Test` 结尾** |
| 2 | **POJO 布尔字段禁止加 `is`** | 见下方 warning |
| 3 | 包名 | **统一小写、统一单数**；类名若有复数含义，**类名可用复数** |
| 4 | 设计模式体现在类名 | `OrderFactory`、`LoginProxy`、`ResourceObserver` |
| 5 | 接口内方法与属性 | **不要加任何修饰符（`public` 也不要）**，保持简洁 + 有效 javadoc；**尽量不定义变量**，若必须定义则一定是与接口方法相关、且是整个应用的**基础常量** |
| 6 | 接口与实现类命名两套规则 | 见下方 |
| 7 | 枚举 | 类名**建议带 `Enum` 后缀**，**枚举成员全大写** |
| 8 | 各层方法前缀 | 见下方表格 |
| 9 | 领域模型后缀 | 见下方表格 |

**规则 6：接口与实现类的两套命名规则**

| 场景 | 规则 | 示例 |
|---|---|---|
| **Service / DAO**（基于 **SOA** 理念） | 暴露出来的服务**一定是接口**，内部实现类用 **`Impl` 后缀**区别 | `XxxService` / `XxxServiceImpl` |
| **形容能力的接口** | 取对应**形容词**做接口名（通常 `-able` 形式） | `AbstractTranslator` 实现 `Translatable` |

**规则 8：Service/DAO 层方法命名前缀**

| 语义 | 前缀 |
|---|---|
| 获取**单个**对象 | `get` |
| 获取**多个**对象 | `list` |
| 获取**统计值** | `count` |
| 插入 | **`save`（推荐）** 或 `insert` |
| 删除 | **`remove`（推荐）** 或 `delete` |
| 修改 | `update` |

**规则 9：领域模型命名规约**

| 缩写 | 全称 | 含义 |
|---|---|---|
| `xxxDO` | Data Object | **数据对象**，`xxx` 即**数据表名** |
| `xxxDTO` | Data Transfer Object | **数据传输对象**，`xxx` 为业务领域相关名称 |
| `xxxVO` | View Object | **展示对象**，`xxx` 一般为**网页名称** |
| `xxxPO` | Persistent Object | **持久化对象**，与持久层（通常是关系型数据库）数据结构**一一对应**；若为关系型数据库，**数据表中每个字段（或若干个）对应 PO 的一个（或若干个）属性** |

**分层数据流（原文 ASCII 图，照抄）**

```
View
  ↓
  ↓VO
  ↓
Action
  ↑
  ↓DTO      DO               PO
Service<------->DAO<--------->JDBC
```

> [!warning] 最经典的坑：POJO 布尔字段不要加 `is`
> 反例：定义 `boolean isSuccess;` 属性，其方法也是 `isSuccess()`。
> **原因**：[[RPC]] 框架反向解析时，"以为"对应属性名是 **`success`**，导致**属性获取不到，进而抛出异常**（序列化错误）。
> 同样地，1.9 第 3 条也强调：**`boolean` 命名不需要加 `is` 前缀**，velocity 模板会自动调 `isXxx()`；而 **`Boolean` 包装类对象则优先调用 `getXxx()`** —— 两条规则互相印证：**包装类型不走 `isXxx()`**。

### 1.2 常量定义

1. **不要用一个常量类维护所有常量**，应**按常量功能归类、分开维护**。
   - 例：缓存相关 → `CacheConsts`；系统配置相关 → `ConfigConsts`。
   - 理由：**大而全的常量类非得 ctrl+f 才能定位**，不利于理解与维护。
2. **常量的复用层次有五层**：

| 层次 | 放置位置 |
|---|---|
| ① 跨应用共享常量 | **二方库**中，通常是 `client.jar` 的 **`const` 目录** |
| ② 应用内共享常量 | **一方库**的 **modules 中的 `const` 目录** |
| ③ 子工程内共享常量 | 当前子工程的 **`const` 目录** |
| ④ 包内共享常量 | 当前包下**单独的 `const` 目录** |
| ⑤ 类内共享常量 | 类内部 **`private static final`** |

> [!warning] 反例（真实线上事故）
> 两位工程师在两个类中分别定义表示"是"的变量：类 A `public static final String YES = "yes";`，类 B `public static final String YES = "y";`。于是 `A.YES.equals(B.YES)` **预期 true，实际 false**，产生线上问题。
> ⇒ **连"易懂变量"也要统一定义成应用内共享常量。**

3. **变量值仅在一个范围内变化 ⇒ 用 `Enum` 类**；**如果还带有名称之外的延伸属性，必须使用 `Enum` 类**。

```java
// 正例：数字就是"星期几"这一延伸信息
public Enum { MONDAY(1), TUESDAY(2), WEDNESDAY(3), THURSDAY(4), FRIDAY(5), SATURDAY(6), SUNDAY(7); }
```

### 1.3 格式规约

1. **单行字符数限制不超过 120 个**，超出需换行，换行原则 5 条：

| # | 换行原则 |
|---|---|
| ① | 换行时相对上一行**缩进 4 个空格** |
| ② | **运算符与下文一起换行** |
| ③ | 方法调用的**点符号与下文一起换行** |
| ④ | 多个参数超长时，**逗号后进行换行** |
| ⑤ | **在括号前不要换行**（原文标为反例） |

2. IDE 中文件的**换行符使用 Unix 格式，不要用 Windows 格式**。
3. **空行规则**：方法体内的执行语句组、变量的定义语句组、**不同业务逻辑之间 / 不同语义之间**插入一个空行；**相同业务逻辑和语义之间不需要插入空行**。

### 1.4 OOP 规约

> [!tip] 本节定位
> 14 条，是全文密度最高的一节。核心是 **`@Override`、包装类型 vs 基本类型、`equals` 空指针、访问控制从严** 四条主线。

| # | 规则 | 核心要点 |
|---|---|---|
| 1 | **所有覆写方法必须加 `@Override`** | 见 warning |
| 2 | **可变参数** | 必须放在**参数列表的最后**；**不建议使用可变参数** |
| 3 | 接口过时 | 必须加 **`@Deprecated`**，并**清晰说明新接口/新服务是什么** |
| 4 | `equals` 空指针 | 见 warning |
| 5 | **包装类之间值比较全部用 `equals`** | 见 note（Integer 缓存） |
| 6 | 基本类型 vs 包装类型使用标准 | 见下方三条 |
| 7 | **DO/DTO/VO 等 POJO 不要设定任何属性默认值** | 见 warning |
| 8 | **构造方法里禁止加入任何业务逻辑** | 有初始化逻辑放 **`init` 方法** |
| 9 | **POJO 类必须写 `toString()`** | 继承了另一个 POJO 时**注意前面加 `super.toString()`**；目的：方法抛异常时可直接调 `toString()` 打印属性值排查 |
| 10 | `String.split` 结果用索引访问 | 必须检查**最后一个分隔符后有无内容**，否则有 `IndexOutOfBoundsException` 风险 |
| 11 | 多个构造方法/同名方法 | 应**按顺序放置在一起**，便于阅读 |
| 12 | 类内方法定义顺序 | **公有/保护方法 > 私有方法 > getter/setter** |
| 13 | getter/setter | **尽量不要增加业务逻辑**（增加排查难度） |
| 14 | **类成员与方法访问控制从严** | 8 条，见下表 |

**规则 6：基本数据类型与包装数据类型的使用标准**

| 场景 | 要求 |
|---|---|
| ① 所有 **POJO 类属性** | **必须使用包装数据类型** |
| ② **RPC 方法的返回值和参数** | **必须使用包装数据类型** |
| ③ 所有**局部变量** | **推荐**使用基本数据类型 |

- 说明：POJO 类属性**没有初值**是在提醒使用者——需要时必须**自己显式赋值**。
- 正例：数据库查询结果**可能是 null**，因为**自动拆箱**，用基本数据类型接收**有 NPE 风险**。
- 反例（经典）：交易报表显示涨跌 `±x%`，`x` 为基本数据类型；RPC 调用不成功返回**默认值**，页面显示 **`0%`** —— 不合理，应显示**中划线 `-`**。
  ⇒ **包装类型的 `null` 能表示额外信息：远程调用失败、异常退出。**

**规则 14：访问控制从严（8 条）**

| 条件 | 要求 |
|---|---|
| 不允许外部通过 `new` 创建对象 | 构造方法必须 **`private`** |
| 工具类 | **不允许有 `public` 或 `default` 构造方法** |
| 类非 static 成员变量**且与子类共享** | **`protected`** |
| 类非 static 成员变量**仅本类使用** | **`private`** |
| 类 static 成员变量**仅本类使用** | **`private`** |
| 若是 **static 成员变量** | **必须考虑是否为 `final`** |
| 类成员方法**只供类内部调用** | **`private`** |
| 类成员方法**只对继承类公开** | **`protected`** |

- 说明：任何类、方法、参数、变量**严控访问范围**；过宽泛的访问范围**不利于模块解耦**。
- 原文比喻：「如果是一个 `private` 方法，想删除就删除；可是一个 `public` 的 Service 方法，或者一个 `public` 成员变量，删除一下，不得手心冒点汗吗？」

**规则 12 的排序理由**

> 公有方法是**类的调用者和维护者最关心**的，首屏展示最好；保护方法**虽只有子类关心，也可能是"模板设计模式"下的核心方法**；私有方法外部一般不需要关心，是**黑盒实现**。

> [!warning] `@Override` 的反例：`getObject()` vs `get0bject()`
> 一个是字母 **O**，一个是数字 **0**。加 `@Override` 可以**准确判断是否覆盖成功**；另外，**如果在抽象类中对方法签名进行修改，其实现类会马上编译报错**。

> [!warning] `equals` 空指针
> 应使用**常量或确定有值的对象**来调用 `equals`：
> ```java
> // 正例
> "test".equals(object);
> // 反例
> object.equals("test");
> ```
> **推荐**使用 JDK7 引入的 **`java.util.Objects#equals`**。

> [!note] Integer 缓存区间（大坑，必背）
> `Integer var = ?` 在 **`-128` 至 `127`** 之间的赋值，对象在 **`IntegerCache.cache`** 中产生，**会复用已有对象** ⇒ **这个区间内可以直接用 `==` 判断**；
> **这个区间之外的所有数据都会在堆上产生，不会复用** ⇒ **必须用 `equals`**。
> 原文结论：**推荐使用 `equals` 方法进行判断。**

> [!warning] POJO 不要设默认值（真实事故）
> 反例：某业务 DO 的 `gmtCreate` 默认值为 `new Date();`。该属性在数据提取时**并没有置入具体值**，但**更新其它字段时又附带更新了此字段**，导致**创建时间被修改成当前时间**。

> [!warning] `String.split` 的陷阱
> ```java
> String str = "a,b,c,,";
> String[] ary = str.split(",");
> // 预期大于 3，结果是 3
> System.out.println(ary.length);
> ```
> **`split` 会丢弃尾部空字符串** ⇒ 按索引访问前必须检查最后一个分隔符后是否有内容。

### 1.5 集合处理

> [!tip] 本节定位
> 12 条（原文缺 9、10）。最高频考点：`subList`、`toArray(T[])`、`Arrays.asList`、foreach 中 remove、Comparator 三性、`entrySet`、null 值允许性。

| # | 规则 | 要点 |
|---|---|---|
| 1 | `Map`/`Set` 的 key 为**自定义对象** | **必须重写 `hashCode` 和 `equals`** |
| 2 | `ArrayList` 的 `subList` 结果**不可强转成 `ArrayList`** | 抛 **`ClassCastException`** |
| 3 | `subList` 场景下修改**原集合元素个数** | 子列表的**遍历、增加、删除**均会产生 **`ConcurrentModificationException`** |
| 4 | 集合转数组 | 必须用 **`toArray(T[] array)`**，传入**类型完全一样的数组**，大小 **`list.size()`** |
| 5 | `Arrays.asList()` 转集合 | **不能使用修改集合相关的方法** |
| 6 | **不要在 foreach 循环里 remove/add** | 用 **`Iterator`**；并发操作需**对 Iterator 对象加锁** |
| 7 | JDK7+ `Comparator` 三性 | 见 warning |
| 8 | 遍历 Map KV | 用 **`entrySet`** 而非 `keySet`；JDK8 用 **`Map.foreach`** |
| 11 | Map 的 K/V null 值 | 见下表 |
| 12 | 去重 | 利用 **Set 元素唯一**特性，避免用 `List.contains` 遍历去重 |

**规则 2 说明**：`subList` 返回的是 `ArrayList` 的**内部类 `SubList`**，并不是 `ArrayList`；**对 SubList 子列表的所有操作最终会反映到原列表上**。

**规则 4 正例**

```java
List<String> list = new ArrayList<String>(2);
list.add("guan");
list.add("bao");
String[] array = new String[list.size()];
array = list.toArray(array);
```

**`toArray(T[])` 的两条行为（核心考点）**

| 情况 | 行为 |
|---|---|
| 入参数组空间**不够大** | `toArray` 内部将**重新分配内存空间**，并**返回新数组地址** |
| 数组元素**大于实际所需** | 下标为 **`[list.size()]`** 的数组元素**被置为 `null`**，其它数组元素保持原值 |

⇒ 结论：**最好将入参数组大小定义与集合元素个数一致**。
反例：直接用**无参 `toArray()`**，返回值**只能是 `Object[]`**，强转其它类型数组将出现 **`ClassCastException`**。

**规则 5 说明**：`asList` 的返回对象是 **`Arrays` 内部类**，**并没有实现集合的修改方法**，其 **`add`/`remove`/`clear` 会抛 `UnsupportedOperationException`**。
> `Arrays.asList` 体现的是**适配器模式** —— 只是转换接口，**后台的数据仍是数组**。

**规则 8 说明**：`keySet` **其实遍历了 2 次** —— 一次转为 `Iterator` 对象，另一次从 `HashMap` 中取出 key 对应的 value；而 **`entrySet` 只遍历了一次**就把 key 和 value 都放到了 entry 中，**效率更高**。

**规则 11：Map 类集合 K/V 能否存 null**

| Map 实现 | key | value |
|---|---|---|
| **`ConcurrentHashMap`** | **不允许** | **不允许** |
| **`Hashtable`** | **不允许** | **不允许** |
| **`TreeMap`** | **不允许** | 允许 |
| **`HashMap`** | 允许 | 允许 |

> [!warning] Comparator 必须满足三性（JDK7+）
> **自反性、传递性、对称性**，否则 `Arrays.sort` / `Collections.sort` 会抛 **`IllegalArgumentException`**。
> 反例（**没有处理相等的情况**）：
> ```java
> new Comparator<Student>() {
>     @Override
>     public int compare(Student o1, Student o2) {
>         return o1.getId() > o2.getId() ? 1 : -1;
>     }
> }
> ```
> **问题**：`o1 == o2` 时返回 `-1`，违反 `sgn(compare(x,y)) == -sgn(compare(y,x))`，JDK7 起 `TimSort` 会检测并抛异常。正确写法应返回 `0`（或用 `Integer.compare`）。

### 1.6 并发处理

> [!tip] 本节定位
> 12 条（原文缺 12、13）。主线：**线程池必须显式创建、`SimpleDateFormat` 线程不安全、加锁顺序、乐观锁、`Timer` 缺陷、`CountDownLatch`、`volatile` 边界、`ThreadLocal` 用 `static`**。

| # | 规则 | 要点 |
|---|---|---|
| 1 | 获取单例对象**要线程安全**；在单例对象里做操作**也要保证线程安全** | 资源驱动类、工具类、**单例工厂类**需注意 |
| 2 | **线程资源必须通过线程池提供** | **不允许自行显式创建线程** |
| 3 | **`SimpleDateFormat` 线程不安全** | 见下方 |
| 4 | 对多个资源/表/对象**同时加锁** | **必须保持一致的加锁顺序**，否则可能**死锁** |
| 5 | 并发修改同一记录**避免更新丢失** | 应用层加锁 / 缓存加锁 / 数据库层**乐观锁（`version` 作为更新依据）** |
| 6 | **`Timer` 运行多个 `TimeTask`** | 只要其中之一**没有捕获抛出的异常，其它任务便会自动终止**；用 **`ScheduledExecutorService`** 没有这个问题 |
| 7 | **线程池不允许用 `Executors` 创建** | 用 **`ThreadPoolExecutor`** |
| 8 | 创建线程/线程池**指定有意义的线程名称** | 方便出错回溯 |
| 9 | `CountDownLatch` 异步转同步 | 每个线程**退出前必须调 `countDown`**；线程执行代码**注意 catch 异常** |
| 10 | **避免 `Random` 实例被多线程使用** | 虽然共享是**线程安全**的，但会**因竞争同一 seed 导致性能下降** |
| 11 | **`volatile`** | 见下方 |
| 14 | **`ThreadLocal`** | 见下方 |

**规则 3：`SimpleDateFormat` 的两种正解**

```java
// 正解一：ThreadLocal
private static final ThreadLocal<DateFormat> df = new ThreadLocal<DateFormat>() {
    @Override
    protected DateFormat initialValue() {
        return new SimpleDateFormat("yyyy-MM-dd");
    }
};
```
- 一般**不要定义为 `static` 变量**；若定义为 static，**必须加锁**，或使用 **`DateUtils` 工具类**。

**规则 4 说明**：线程一对表 **A、B、C** 依次全部加锁后才更新，那么线程二的加锁顺序也**必须是 A、B、C**，否则可能死锁。

**规则 5 的量化标准（必背数字）**

- 如果每次访问**冲突概率小于 20%**，**推荐使用乐观锁**；否则使用**悲观锁**。
- **乐观锁的重试次数不得小于 3 次。**

**规则 7：`Executors` 各方法的弊端**

| 方法 | 主要问题 |
|---|---|
| **`newFixedThreadPool`** | 堆积的**请求处理队列**可能耗费**非常大的内存，甚至 OOM** |
| **`newSingleThreadExecutor`** | 同上 |
| **`newCachedThreadPool`** | **线程数最大数是 `Integer.MAX_VALUE`**，可能创建**数量非常多的线程，甚至 OOM** |
| **`newScheduledThreadPool`** | 同上 |

**规则 8 示例**

```java
public class TimerTaskThread extends Thread {
    public TimerTaskThread() {
        super.setName("TimerTaskThread");
        // ...
    }
}
```

**规则 9 说明**：注意 —— **子线程抛出的异常堆栈，不能在主线程 try-catch 到**。

**规则 10 正例**：**JDK7 之后可直接使用 `ThreadLocalRandom`**；JDK7 之前做到**每个线程一个实例**。

**规则 11：`volatile` 的能力边界**

- `volatile` 解决**多线程内存不可见**问题。
- **一写多读**：**可以**解决变量同步问题。
- **多写**：**同样无法解决线程安全问题**。
- 要取回 `count++` 数据：
  ```java
  AtomicInteger count = new AtomicInteger();
  count.addAndGet(1);
  ```
  **JDK8 推荐使用 `LongAdder`**，比 `AtomicLong` **性能更好**（**减少乐观锁的重试次数**）。

**规则 14：`ThreadLocal`**

- **`ThreadLocal` 无法解决共享对象的更新问题**。
- **`ThreadLocal` 对象建议使用 `static` 修饰**：该变量针对**一个线程内所有操作共有**，设为静态后**所有此类实例共享此静态变量**，即**类第一次被使用时装载，只分配一块存储空间**。
- 说明：一般情况下，非 static 通过 `ThreadLocal.set()` 存进去的对象是**该线程自己使用的对象**，其他线程**不需要访问，也访问不到**；各个线程中访问的是**不同的对象**。

> [!warning] 易错点：`volatile` 不是锁
> 「一写多读可以，多写不行」是 `volatile` 的准确边界。`count++` 是**读-改-写复合操作**，即使变量是 `volatile` 也**不能保证原子性**，必须用 `AtomicInteger` / `LongAdder`。

### 1.7 控制语句

1. **`switch` 块内必须包含 `default` 语句并且放在最后**，即使它什么代码也没有。
2. **在 `if`/`else`/`for`/`while`/`do` 中必须使用大括号**，即使只有一行代码；避免 `if (condition) statements;`。
3. **推荐尽量少用 `else`**：
   ```java
   if (condition) {
       ...
       return obj;
   }
   // 接着写 else 的业务逻辑代码
   ```
   - 若使用 `if-else if-else`，**请勿超过 3 层**，超过请**使用状态设计模式**。
4. 除常用方法（`getXxx`/`isXxx`）外，**不要在条件判断中执行复杂语句**。
   ```java
   // 正例
   InputStream stream = file.open(fileName, "w");
   if (stream != null) { ... }
   // 反例
   if (file.open(fileName, "w") != null) { ... }
   ```
5. **需要进行参数校验**的场景（4 类）：
   - ① **调用频次低**的方法；
   - ② **执行时间开销很大**的方法（参数校验时间几乎可忽略，但因参数错误导致中间执行回退/错误就得不偿失）；
   - ③ 需要**极高稳定性和可用性**的方法；
   - ④ **对外提供的开放接口**（RPC / API / HTTP 接口）。
6. **不需要参数校验**的场景（3 类）：
   - ① **极有可能被循环调用**的方法（**但在方法说明里必须注明外部参数检查**）；
   - ② **底层方法调用频度较高，一般不校验** —— 「像纯净水过滤的最后一道，参数错误不太可能到底层才暴露」；**DAO 层与 Service 层在同一应用、部署在同一台服务器 ⇒ DAO 的参数校验可省略**；
   - ③ **被声明成 `private`、只被自己代码调用**的方法（若确定调用方已检查或肯定无问题）。

### 1.9 其他

> [!warning] 1.8 整节缺失（原文直接从 1.7 到 1.9）

1. **正则要利用预编译功能**，可有效加快正则匹配速度。
   - 反例：**不要在方法体内定义** `Pattern pattern = Pattern.compile(规则);`
2. **避免用 Apache `BeanUtils` 进行属性 copy**。
   - 说明：Apache BeanUtils **性能较差**，可用 **Spring `BeanUtils`**、**Cglib `BeanCopier`**。
3. **velocity 调用 POJO 属性时，建议直接使用属性名取值**，模板引擎会自动按规范调 `getXxx()`；若是 **`boolean` 基本数据类型变量（注意：boolean 命名不需要加 `is` 前缀），会自动调 `isXxx()`**。
   - 注意：**如果是 `Boolean` 包装类对象，优先调用 `getXxx()`**。
4. **`Math.random()` 返回 `double`，取值范围 $0 \le x < 1$**（**能取到零值，注意除零异常**）。
   - 要获取整数随机数：**不要将 x 放大 10 的若干倍再取整**，直接使用 `Random` 对象的 **`nextInt`** 或 **`nextLong`** 方法。

---

## 异常与日志（2.x）

### 2.1 异常处理

| # | 规则 | 要点 |
|---|---|---|
| 1 | **不要捕获继承自 `RuntimeException` 的运行时异常**（如 `IndexOutOfBoundsException` / `NullPointerException`） | 应由**程序员预检查**来规避 |
| 2 | **异常不要用来做流程控制、条件控制** | 异常的处理效率**比条件分支低** |
| 3 | **不要对大段代码 try-catch** | catch 时请**分清稳定代码和非稳定代码** |
| 4 | **捕获异常是为了处理它** | 不想处理就**抛给调用者**；**最外层业务使用者必须处理异常**，转化为用户可理解的内容 |
| 5 | **try 块在事务代码中** | catch 异常后若需回滚，**必须手动回滚事务** |
| 6 | **`finally` 块必须关闭资源对象、流对象** | 有异常也要 try-catch；JDK7 可用 **try-with-resources** |
| 7 | **不能在 `finally` 块中使用 `return`** | `finally` 中的 return 返回后方法结束执行，**不会再执行 try 块中的 return** |
| 8 | **防止 NPE** | 6 个场景，见下表 |
| 9 | 抛异常 vs 返回错误码 | 见下方 |
| 10 | 区分 **unchecked / checked** 异常 | **避免直接抛 `RuntimeException`**，**更不允许抛 `Exception` 或 `Throwable`**，应使用**有业务含义的自定义异常**（推荐 `DaoException` / `ServiceException`） |

**NPE 的 6 个产生场景（必背）**

| # | 场景 |
|---|---|
| ① | 返回类型为**包装数据类型**，有可能是 null；**返回 `int` 值时注意判空**（自动解箱抛 NPE） |
| ② | **数据库的查询结果可能为 null** |
| ③ | **集合里的元素即使 `isNotEmpty`，取出的数据元素也可能为 null** |
| ④ | **远程调用返回对象，一律要求进行 NPE 判断** |
| ⑤ | **从 Session 中获取的数据**，建议 NPE 检查 |
| ⑥ | **级联调用 `obj.getA().getB().getC()`**，一连串调用易产生 NPE |

**规则 9：异常 vs 错误码的适用边界**

| 场景 | 方式 |
|---|---|
| **公司外的 http/api 开放接口** | **必须使用"错误码"** |
| **应用内部** | **推荐异常抛出** |
| **跨应用间 [[RPC]] 调用** | **优先考虑 `Result` 方式**，封装 **`isSuccess` + "错误码" + "错误简短信息"** |

**为什么 RPC 用 `Result` 而不是抛异常**

- ① 抛异常返回方式，**调用方如果没有捕获到就会产生运行时错误**；
- ② 不加栈信息、只 `new` 自定义异常加自己的 error message，**对调用端解决问题帮助不大**；如果**加了栈信息**，在**频繁调用出错**的情况下，**数据序列化和传输的性能损耗**也是问题。

**规则 6 的 try-with-resources 正例**

```java
try (
    java.util.zip.ZipFile zf = new java.util.zip.ZipFile(zipFileName);
    java.io.BufferedWriter writer = java.nio.file.Files.newBufferedWriter(outputFilePath, charset)
) {
    ...
} catch (SQLException e) {
    JDBCTutorialUtilities.printSQLException(e);
}
```

> [!note] 关键结论
> 一个 try-with-resources 语句**可以像普通 try 语句那样有 catch 和 finally 块**；在 try-with-resources 语句中，**任意的 catch 或 finally 块都是在声明的资源被关闭以后才运行**。

### 2.2 日志规约

1. **应用中不可直接使用日志系统（**Log4j**、**Logback**）的 API**，而应依赖**日志框架 **SLF4J** 的 API** —— **门面模式**，有利于维护和统一各类的日志处理方式。

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
private static final Logger logger = LoggerFactory.getLogger(Abc.class);
```

2. **日志文件推荐至少保存 15 天** —— 因为有些异常具备**以"周"为频次发生**的特点。
3. **扩展日志（打点、临时监控、访问日志等）命名方式**：

```
appName_logType_logName.log
```

- `logType`（日志类型）推荐分类：**`stats` / `desc` / `monitor` / `visit`** 等；`logName` = 日志描述。
- 实例：**`mppserver_monitor_timeZoneConvert.log`**
- 好处：**通过文件名就知道日志属于什么应用、什么类型、什么目的**，便于归类查找。
- 说明：**推荐对日志进行分类，错误日志和业务日志尽量分开存放**，便于查看与监控。

4. **对 `trace`/`debug`/`info` 级别日志输出，必须使用条件输出形式或占位符方式。**

```java
// 反例：日志级别是 warn 时不会打印，但仍会执行字符串拼接；若 symbol 是对象还会执行 toString()
logger.debug("Processing trade with id: " + id + " symbol: " + symbol);

// 正例（条件）
if (logger.isDebugEnabled()) {
    logger.debug("Processing trade with id: " + id + " symbol: " + symbol);
}
// 正例（占位符）
logger.debug("Processing trade with id: {} and symbol : {} ", id, symbol);
```

5. **异常信息应包括两类信息**：**案发现场信息** + **异常堆栈信息**。如果不处理，就往上抛。
   ```java
   logger.error(各类参数或者对象toString + "_" + e.getMessage(), e);
   ```
6. **级别使用**：
   - **`warn`**：记录**用户输入参数错误**的情况；
   - **`error`**：只记录**系统逻辑出错、异常、或重要错误信息**；
   - **生产环境禁止输出 `debug` 日志**；
   - **`info` 有选择地输出**。

---

## MySQL 规约（3.x）

### 3.1 建表规约

| # | 规则 | 要点 |
|---|---|---|
| 1 | **表达"是与否"概念的字段** | 必须用 **`is_xxx`** 方式命名，数据类型 **`unsigned tinyint`**（**1 表示是，0 表示否**）；此规则同样适用于 **odps 建表** |
| 2 | 表名、字段名 | 必须用**小写字母或数字**；**禁止数字开头**；**禁止两个下划线中间只出现数字** |
| 3 | 表名 | **不使用复数名词** |
| 4 | 索引命名 | **唯一索引 `uk_字段名`**；**普通索引 `idx_字段名`**（`uk_` = unique key；`idx_` = index 简称） |
| 5 | 小数类型 | 用 **`decimal`**，**禁止用 `float` 和 `double`** |
| 6 | `varchar` | 可变长字符串，**不预先分配存储空间**，长度**不要超过 5000**；超过则定义为 **`TEXT`**，**独立出来一张表，用主键对应**，避免影响其它字段索引效率 |
| 7 | **表必备三字段** | **`id`、`gmt_create`、`gmt_modified`** |
| 8 | 表命名 | 最好加上**"业务名称_表的作用"**（如 `tiger_task` / `tiger_reader` / `mpp_config`） |
| 9 | 库名 | 与**应用名称尽量一致** |
| 10 | 字段冗余 | 见下 |
| 11 | 分库分表阈值 | **单表行数超过 500 万行** 或 **单表容量超过 2GB** 才推荐 |

**规则 1 补充**：**任何字段如果为非负数，必须是 `unsigned`。**

**规则 2 正反例**

| | 示例 |
|---|---|
| 正例 | `getter_admin`，`task_config`，`level3_name` |
| 反例 | `GetterAdmin`，`taskConfig`，`level_3_name` |

**规则 5 说明**：`float` 和 `double` 在存储时**存在精度损失**，很可能在**值比较时得到不正确的结果**；若数据范围超过 `decimal` 的范围，**建议拆成整数和小数分开存储**。

**规则 10：冗余字段应遵循**

- ① **不是频繁修改的字段**；
- ② **不是 `varchar` 超长字段，更不能是 `text` 字段**；
- 前提：字段允许适当冗余以提高性能，但**必须考虑数据同步的情况**。

### 3.2 索引规约

| # | 规则 | 要点 |
|---|---|---|
| 1 | **业务上具有唯一特性的字段，即使是组合字段，也必须建成唯一索引** | 见下方说明 |
| 2 | **超过三个表禁止 join** | join 字段**数据类型保持绝对一致**；**被关联字段需要有索引** |
| 3 | **页面搜索严禁左模糊或全模糊** | 需要则**走搜索引擎** |
| 4 | 有 `order by` 时**利用索引的有序性** | 见下方 |
| 5 | **超多分页用延迟关联或子查询优化** | 见下方 |
| 6 | **建组合索引时区分度最高的在最左边** | 见下方 |
| 7 | 避免三个极端误解 | 见下方 |

**规则 1 说明（墨菲定律）**

- 不要以为唯一索引影响 insert 速度 —— **这个速度损耗可以忽略，但提高查找速度是明显的**；
- 即使在应用层做了非常完善的校验和控制，**只要没有唯一索引，根据墨菲定律，必然有脏数据产生**。

**规则 4：order by 与组合索引**

```sql
-- 正例
where a=? and b=? order by c;   -- 索引：a_b_c
-- 反例
WHERE a>10 ORDER BY b;          -- 索引 a_b 无法排序
```

- 要点：`order by` **最后的字段是组合索引的一部分**，并且**放在索引组合顺序的最后**，避免出现 **`file_sort`** 影响查询性能。
- **索引中有范围查找，那么索引有序性无法利用**。

**规则 5：超多分页**

- 说明：**MySQL 并不是跳过 offset 行，而是取 offset+N 行，然后放弃前 offset 行、返回 N 行** ⇒ **offset 特别大时效率非常低下**。
- 解法：要么**控制返回的总页数**，要么**对超过特定阈值的页数进行 SQL 改写**。
```sql
-- 正例：先快速定位需要获取的 id 段，然后再关联
SELECT a.* FROM 表1 a, (select id from 表1 where 条件 LIMIT 100000,20) b where a.id=b.id
```
> [!warning] 原文此处末尾多了一个 `8.`（`... where a.id=b.id 8.`），是排版残留，SQL 本身不含它。

**规则 6：组合索引区分度**

- 正例：`where a=? and b=?`，若 **a 列几乎接近于唯一值**，那么**只需单建 `idx_a` 索引**即可。
- 说明：**存在非等号和等号混合判断条件时，请把等号条件的列前置**。如 `where a>? and b=?`，**即使 a 的区分度更高，也必须把 b 放在索引最前列**。

**规则 7：三个极端误解（都是错的）**

- ① 误认为**一个查询就需要建一个索引**；
- ② 误认为**索引会消耗空间、严重拖慢更新和新增速度**；
- ③ 误认为**唯一索引一律需要在应用层通过"先查后插"方式解决**。

### 3.3 SQL 规约

1. **不要用 `count(列名)` 或 `count(常量)` 替代 `count(*)`**。
   - `count(*)` 是 **SQL92 定义的标准统计行数语法**，**跟数据库无关，跟 NULL 和非 NULL 无关**。
   - 区别：**`count(*)` 会统计值为 NULL 的行，而 `count(列名)` 不会统计此列为 NULL 的行**。
2. **`count(distinct col)`** 计算该列**除 NULL 之外**的不重复数量。
   - 注意：**`count(distinct col1, col2)` 如果其中一列全为 NULL，那么即使另一列有不同的值，也返回 0**。
3. **当某一列的值全是 NULL 时：`count(col)` 返回 0，但 `sum(col)` 返回 NULL** ⇒ **使用 `sum()` 时需注意 NPE 问题**。
   ```sql
   -- 正例：避免 sum 的 NPE
   SELECT IF(ISNULL(SUM(g)), 0, SUM(g)) FROM table;
   ```
4. **不得使用外键与级联**，**一切外键概念必须在应用层解决**。
   - 概念解释：学生表的 `student_id` 是主键，成绩表的 `student_id` 则为外键；更新学生表 `student_id` 同时触发表成绩表更新 = **级联更新**。
   - 理由：**外键与级联更新适用于单机低并发，不适合分布式、高并发集群**；**级联更新是强阻塞，存在数据库更新风暴的风险**；**外键影响数据库的插入速度**。
5. **`in` 操作能避免则避免**；避免不了需评估集合元素数量，**控制在 1000 个之内**。
6. **`TRUNCATE TABLE` 比 `DELETE` 快**，且使用的**系统和事务日志资源少**，但 **`TRUNCATE` 无事务且不触发 trigger**，可能造成事故 ⇒ **不建议在开发代码中使用此语句**。

---

## 应用分层 / 工程规约（4.x）

### 4.1 应用分层

**分层依赖图（原文 ASCII 图，照抄）**

```
终端显示层  开放接口层
请求处理层	↑
                    ↓
		业务逻辑层
		 ↑
		 ↓  	 通用处理层
		数据持久层   ↑
						   ↓
数据源	  外部接口或第三方平台
```

> [!note] 依赖方向
> 图中**默认上层依赖于下层**，箭头关系表示**可直接依赖**。如：开放接口层**可以依赖 Web 层，也可以直接依赖 Service 层**，依此类推。

**七层职责**

| 层 | 职责 |
|---|---|
| ① **开放接口层** | 直接封装 Service 接口**暴露成 [[RPC]] 接口**；通过 Web **封装成 http 接口**；**网关控制层**等 |
| ② **终端显示层** | 各端的**模板渲染并执行显示**层。当前主要是 **velocity 渲染、JS 渲染、[[JSP]] 渲染、移动端展示层** |
| ③ **请求处理层** | **访问控制转发**、各类**基本参数校验**、**不复用的业务简单处理** |
| ④ **业务逻辑层** | 相对具体的业务逻辑服务层 |
| ⑤ **通用处理层** | 见下方 3 条特征 |
| ⑥ **数据持久层** | 与底层 **MySQL、Oracle、Hbase、OB** 进行数据交互 |
| ⑦ **外部接口或第三方平台** | 其它部门 RPC 开放接口、基础平台、其它公司的 HTTP 接口 |

**通用处理层的 3 个特征**

1. **对第三方平台封装的层**，预处理返回结果及转化异常信息；
2. **对业务逻辑层通用能力的下沉**，如**缓存方案、中间件通用处理**；
3. **与数据持久层交互**，对数据持久层的业务通用能力进行封装。

**分层异常处理规约（核心考点）**

| 层 | 异常处理方式 |
|---|---|
| **DAO 层** | 异常类型很多，无法细粒度 catch ⇒ 用 **`catch(Exception e)`** 并 **`throw new DaoException(e)`**；**不需要打印日志** |
| **Manager 层** | **与 Service 同机部署** → 与 DAO 一致；**单独部署** → 与 Service 一致 |
| **Service 层** | **出现异常时必须记录日志信息到磁盘**，**尽可能带上参数信息**（保护案发现场） |
| **Web 层** | **绝不应该继续往上抛异常**（已处于顶层）；若异常将导致页面无法正常渲染，**直接跳转到友好错误页面 + 友好错误提示** |
| **开放接口层** | 将异常处理成**错误码和错误信息**方式返回 |

- 为什么 DAO 不打日志：**日志在 Manager/Service 层一定需要捕获并打到日志文件**，同台服务器再打一遍**浪费性能和存储**。

**其他**

- **超过 2 个参数的查询封装，禁止使用 `Map` 类来传输。**

---

## 安全规约（5.x）

### 5.1 安全规约

> [!tip] 本节定位
> 只有 3 条：**SQL 注入** / **CSRF** / **开放重定向白名单**。

1. **用户输入的 SQL 参数严格使用参数绑定或 METADATA 字段值限定**，防止 SQL 注入；**禁止字符串拼接 SQL 访问数据库**。
2. **表单、AJAX 提交必须执行 CSRF 安全过滤**。
3. **URL 外部重定向传入的目标地址必须执行白名单过滤**。

```java
if (com.alibaba.fasttext.sec.url.CheckSafeUrl.getDefaultInstance().inWhiteList(targetUrl)) {
    response.sendRedirect(targetUrl);
}
```

> [!note] 关键结论
> 第 3 条的本质是防止**开放重定向（Open Redirect）钓鱼**：`targetUrl` 来自外部时，若不过滤就会被诱导跳转到恶意站点。做法是**先 `inWhiteList()` 校验再 `sendRedirect()`**。

---

## 复习检查清单

> [!question] 自测（能说出条目编号 + 底层原因才算过关）
> 1. POJO 布尔字段为什么不能加 `is`？RPC 框架会把它解析成什么名字？`Boolean` 包装类在 velocity 里走 `isXxx()` 还是 `getXxx()`？
> 2. 接口里的方法和属性要不要加 `public`？接口里定义变量的前提是什么？
> 3. Service/DAO 方法命名：单个对象 / 多个对象 / 统计值 / 插入 / 删除 / 修改 分别用什么前缀？哪些是"推荐"写法？
> 4. `xxxDO`、`xxxDTO`、`xxxVO`、`xxxPO` 各是什么？`xxx` 分别取自什么？
> 5. 常量复用的五个层次及其放置目录？"YES = yes / YES = y" 的反例说明了什么？
> 6. 单行字符数上限是多少？换行 5 条原则（尤其是"括号前不要换行"）？IDE 换行符用哪种格式？
> 7. 为什么覆写方法必须加 `@Override`？（`getObject` vs `get0bject`）
> 8. `Integer` 缓存区间是什么？区间内/外能否用 `==`？
> 9. 基本类型与包装类型的三条使用标准？"涨跌显示 0%" 的反例说明了什么？
> 10. POJO 为什么不要设属性默认值？（`gmtCreate = new Date()` 事故）
> 11. 访问控制从严的 8 条分别是什么？工具类对构造方法的要求？
> 12. `String.split("a,b,c,,")` 得到的数组长度是多少？为什么？
> 13. `subList` 返回的是什么类？能否强转成 `ArrayList`？修改原集合会导致什么异常？
> 14. `toArray(T[])` 在数组不够大 / 过大时的行为？无参 `toArray()` 的问题？
> 15. `Arrays.asList()` 的 add/remove/clear 会抛什么异常？它体现了什么设计模式？
> 16. foreach 里 remove/add 的正确做法？并发时怎么办？
> 17. Comparator 必须满足哪三性？`return o1.getId() > o2.getId() ? 1 : -1;` 违反哪一条？JDK7+ 会抛什么异常？
> 18. 为什么 `entrySet` 比 `keySet` 快？JDK8 用什么？
> 19. 四种 Map 的 key/value 是否允许 null，逐个说。
> 20. `SimpleDateFormat` 为什么不能定义为 static？两种正解是什么？
> 21. 乐观锁 vs 悲观锁的选择阈值是多少？乐观锁重试次数下限？
> 22. 为什么禁止用 `Executors` 创建线程池？`newFixedThreadPool` / `newCachedThreadPool` 各自的 OOM 原因？
> 23. `Timer` 的缺陷是什么？替代方案？
> 24. `CountDownLatch` 的两条注意事项？子线程的异常能在主线程 catch 到吗？
> 25. `volatile` 能解决一写多读还是多写？`count++` 该用什么？JDK8 推荐什么、为什么更快？
> 26. `ThreadLocal` 为什么建议 `static`？它能解决共享对象更新问题吗？
> 27. switch 的 default 要求？if-else if-else 最多几层？超过怎么办？
> 28. 需要/不需要参数校验的场景各有哪些？（尤其 DAO 层为什么可不校验）
> 29. 为什么不用 Apache BeanUtils 做属性 copy？替代方案？
> 30. `Math.random()` 的返回类型与取值范围？取整数随机数该用什么？
> 31. 为什么异常不能用于流程控制？try 块在事务中时要手动做什么？
> 32. 为什么不能在 finally 中 return？
> 33. NPE 的 6 个场景？
> 34. 异常 vs 错误码：对外 http/api 用什么？应用内部用什么？跨应用 RPC 用什么、封装哪三个字段？
> 35. try-with-resources 中 catch/finally 与资源关闭的执行顺序？
> 36. 为什么用 **SLF4J** 而不是直接用 Log4j/Logback？日志文件至少保存多少天、理由？
> 37. 扩展日志命名格式是什么？`logType` 推荐哪几类？
> 38. debug 日志为什么要用条件输出或占位符？
> 39. `warn` / `error` / `debug` / `info` 各自的使用边界（尤其生产环境）？
> 40. `is_xxx` 字段的数据类型是什么？表必备三字段？表名/字段名命名禁止什么？`level_3_name` 为什么是反例？
> 41. 唯一索引 / 普通索引的命名前缀？小数为什么用 `decimal`？`varchar` 超过多少要改 `TEXT`？
> 42. 分库分表的两个阈值？
> 43. `where a=? and b=? order by c` 该建什么索引？为什么 `WHERE a>10 ORDER BY b` 用不上 `a_b`？
> 44. 大 offset 分页为什么慢？改写 SQL 的思路？
> 45. 等号条件与非等号条件混合时，谁放在索引最前列？
> 46. `count(*)` 与 `count(列名)` 对 NULL 的处理差异？`count(distinct col1,col2)` 有一列全 NULL 时返回什么？
> 47. 某列全 NULL 时 `count(col)` 与 `sum(col)` 各返回什么？如何避免 sum 的 NPE？
> 48. 为什么禁用外键与级联？
> 49. `in` 集合元素数量控制在多少？`TRUNCATE` 为什么不建议在代码中使用？
> 50. 七层架构从上到下分别是什么？各层异常怎么处理？Web 层为什么不能再抛异常？
> 51. 为什么查询参数超过 2 个禁止用 `Map` 传输？
> 52. 安全规约 3 条分别防什么？（SQL 注入 / CSRF / 开放重定向）

## 相关笔记

- [[Java]]
- **Java重构**
- **Java并发**
- [[MySQL]]
- **SQL**
- **SLF4J**
- **Log4j**
- **Logback**
- [[RPC]]
- [[JSP]]
- **线程池**
- **ThreadLocal**
- **HashMap**
