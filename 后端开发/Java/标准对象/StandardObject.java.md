---
title: "StandardObject.java"
source: "f1d52c3545d7a3b4.txt"
author: ""
tags:
  - Java
  - equals
  - hashCode
  - clone
  - Comparable
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 7001
---

# StandardObject.java

> [!abstract] 主线
> 一个「**标准对象写法模板**」演示类：`implements Cloneable, Comparable`，一次性展示了 `equals` / `hashCode` / `clone` / `compareTo` 四个方法的标准套路，并配有大段注释（何时**不该**重写 `equals`、`hashCode` 三条约法、`clone` 七条准则）。**它的教学意图是"标准"，但代码里恰好埋了 5 个典型 bug**（`String` 用 `==` 比较、`double` 截成 `int`、比较器第二行写错、数组比较用错长度、`boolean` 分支漏返回），正好当作反面教材复习。

> [!tip] 定位
> 语料 7001 字符。复习目标：① 能默写出 `equals` 五步与 `hashCode` 各类型的散列公式；② 能指出 5 个 bug；③ 能说清深拷贝/浅拷贝在 `clone` 中的体现；④ 能背出「不适用重写 equals 的 4 种情况」和「clone 的 7 条准则」。

---

## 1. 这个类是干什么的

```java
import java.util.*;

public class StandardObject implements Cloneable, Comparable {   // ⚠ Comparable 未写泛型
    public int field1;
    public short field2;
    public long field3;
    public double field4;
    public float field5;
    public String field6;
    public boolean field7;
    public Date date;
    public int[] intArray = new int[]{1,2,3,4,5};
    public Calendar[] objArray = new GregorianCalendar[]{new GregorianCalendar(), new GregorianCalendar()};
    ...
}
```

| 字段 | 类型 | 在 `equals` 中的处理方式 |
|---|---|---|
| `field1` | `int` | `==` |
| `field2` | `short` | `==` |
| `field3` | `long` | `==` |
| `field4` | `double` | `Double.doubleToLongBits` ⚠ 又强转成 `int` |
| `field5` | `float` | `Float.floatToIntBits` |
| `field6` | `String`（对象） | ⚠ 用了 `==`（引用比较，bug） |
| `field7` | `boolean` | `==` |
| `date` | `Date`（可为 null） | 三元判空 + `equals` |
| `intArray` | `int[]` | `Arrays.equals` |
| `objArray` | `Calendar[]` | ⚠ **未参与** `equals`/`hashCode` |

---

## 2. `equals`：五步套路与三个 bug

### 2.1 源码

```java
public boolean equals(Object otherObject) {
    if (otherObject == null)                                // ① 判空
        return false;
    if (otherObject == this)                                // ② 自反短路（性能优化）
        return true;
    // 每个子类的语义不同时使用
    if (otherObject.getClass() != this.getClass())          // ③ 类型检查（严格同类型）
        return false;
    // 每个子类语义相同时使用
    if (!(otherObject instanceof StandardObject))           // ⚠ 冗余：上一步已保证
        return false;
    // 强制类型转换
    StandardObject other = (StandardObject) otherObject;
    return
    field1 == other.field1
    && field2 == other.field2
    && field3 == other.field3
    && (int) Double.doubleToLongBits(field4) == (int) Double.doubleToLongBits(other.field4)   // ⚠
    && ( Float.floatToIntBits(field5) == Float.floatToIntBits(other.field5)
    && field6 == other.field6                               // ⚠ String 引用比较
    && field7 == other.field7
    && (date == null ? other.date == null : other.date.equals(date))
    && (Arrays.equals(intArray, other.intArray)));
}
```

### 2.2 注释中给出的三条规则

> [!note] 原文注释（第 15–29 行）
> 1. `Float` 和 `Double` **需要转换 `floatToIntBits`**；
> 2. **数组域需要比较每个元素**，即使用 `java.util.Arrays` 的 `equals(类型数组1[], 类型数组2[])` 比较；
> 3. 对象类型引用域**为 null 合法时**，用 `(field == null ? other.field == null : field.equals(o.field))`。

### 2.3 何时**不该**重写 `equals`（原文 4 条，必背）

| 编号 | 情形 |
|---|---|
| ① | **一个类的每一个实例本质上都是唯一的**（如 `Thread`） |
| ② | **不关心逻辑相等**（只关心是不是同一个对象，用默认 `==` 即可） |
| ③ | **超类已改写 `equals`，子类适用超类的** → 子类不需重写 |
| ④ | **确保 `equals` 不会被调用**（类私有或包级私有；**公有的永远都应该被改写**）→ 仍需改写为： |

```java
public boolean equals(Object o) {
    throw new UnSupportedException();     // ⚠ 原文类名疑似笔误，JDK 中为 UnsupportedOperationException
}
```

> [!warning] 原文矛盾（如实标注）
> 注释第 ① 条说「`Float` 和 `Double` 需要转换 **`floatToIntBits`**」，但代码对 `field4`（`double`）实际用的是 **`Double.doubleToLongBits`**（这才是正确做法：`Double` 应转 long bits，`Float` 才转 int bits）。注释与代码不一致。

### 2.4 三个 bug

> [!warning] Bug 1：`field6 == other.field6` 是引用比较
> `String` 必须用 `equals`。用 `==` 时只有**字符串常量池里的同一对象**才相等。
> 本类 `main` 中恰好写了 `os.field6 = ""` / `os1.field6 = ""`（字面量，指向池中同一对象），所以演示"看起来正常"—— **这是巧合掩盖了 bug**；一旦改成 `new String("")`，结果立刻变 `false`。

> [!warning] Bug 2：`(int) Double.doubleToLongBits(field4)` 截断
> `doubleToLongBits` 返回 `long`（64 位），强转 `(int)` 只保留**低 32 位** → 高 32 位不同的两个 `double` 会被判为相等。
> 正确写法：`Double.doubleToLongBits(field4) == Double.doubleToLongBits(other.field4)`（直接比 `long`）。
> 注意：`hashCode` 里对 `double` 的处理 `(int)(toLong ^ (toLong >>> 32))` 是**对的**，所以 `equals`→`hashCode` 契约**仍然成立**（低位相同 ⇒ 散列贡献相同），只是 `equals` 本身过宽。

> [!warning] Bug 3：`getClass()` 与 `instanceof` 同时用（冗余/矛盾）
> 注释把二者列为**二选一**：「每个子类的语义不同时使用 `getClass()`」「每个子类语义相同时使用 `instanceof`」。代码却**两个都写了**：`getClass()` 判断通过后 `instanceof` 必然为真 → 效果等价于只用 `getClass()`，**子类永远不相等**。应二选一。

> [!warning] 附带：`objArray` 未参与 `equals`
> `equals` 与 `hashCode` 都**没有**包含 `objArray`，二者仍然一致（不算破坏契约），但语义上两个 `objArray` 内容不同的对象会被判为相等。

---

## 3. `hashCode`：三约法与散列公式

### 3.1 原文给出的规范（第 55–62 行，必背）

| 条 | 内容 |
|---|---|
| ① | 程序**一次执行期间**，同一对象多次调用 `hashCode` 返回值应相同；**多次执行之间**可以不同 |
| ② | **`equals` 相同的对象，`hashCode` 也必须相同** |
| ③ | `equals` 不同的对象**不要求** `hashCode` 不同（若都相同，散列表退化为链表，性能降低） |

> [!note] 缓存建议（原文）
> 「对于**不可变类**，将散列值缓存在用 **`volatile`** 修饰的变量中。若这种类型的对象大多数情况会被用作散列，则**初始化时**计算并缓存；否则在**第一次调用 `hashCode` 时**计算并缓存。」

### 3.2 源码与逐类型公式

```java
public int hashCode() {
    // 不理想的hashCode（满足①，②。③中hashCode每次相同），直接 return 47;
    // 理想的hashCode，遵循①，②的基础上再遵循③

    // 对每一个equals中的关键域按规则散列，
    // 17是任意一个非零素数，37和31是在ASCII串散列函数中较好的散列因子
    int result = 17;
    result = 37 * result + (int) field1;                          // int：直接用
    result = 37 * result + (int) field2;                          // short：转 int
    result = 37 * result + (int) (field3 ^ (field3 >>> 32));      // long：高32位折下来
    long toLong = Double.doubleToLongBits(field4);                // double：先转 long bits
    result = 37 * result + (int) (toLong ^ (toLong >>> 32));
    result = 37 * result + Float.floatToIntBits(field5);          // float：转 int bits
    result = 37 * result + (field6 == null ? 0 : field6.hashCode());  // 对象：判 null 后取 hashCode
    result = 37 * result + (field7 ? 0 : 1);                      // boolean：映射成 0/1
    result = 37 * result + (date == null ? 0 : date.hashCode());  // 对象：同上
    result = 37 * result + arrayHashCode();                       // 数组：递归应用同样规则
    return result;
}

private int arrayHashCode() {
    int result = 17;
    for (int temp : intArray)
        result = 37 * result + temp;
    return result;
}
```

| 类型 | 散列公式 |
|---|---|
| `int` / `short` / `byte` / `char` | `(int) f` |
| `long` | `(int)(f ^ (f >>> 32))` |
| `float` | `Float.floatToIntBits(f)` |
| `double` | 先 `Double.doubleToLongBits(f)`，再按 `long` 处理 |
| 对象引用 | `f == null ? 0 : f.hashCode()` |
| `boolean` | `f ? 1 : 0`（原文写作 `field7 ? 0 : 1`，取值相反但**仍然合法**，只要与 equals 一致即可） |
| 数组 | 对每个元素递归应用上述规则（等价于 `Arrays.hashCode(...)`） |

> [!note] 两个魔数的含义
> `17` = 任意一个**非零**初始素数（用 0 会让前几个字段的权重失效）；`37` / `31` 是字符串散列中表现较好的乘子（`31` 可被 JIT 优化成 `(i << 5) - i`）。

> [!warning] 理想 vs 不理想的 hashCode
> 注释自陈：`return 47;` 满足 ①②（合法），但**所有对象散列相同** → 散列表退化成链表，性能从 O(1) 降到 O(n)。本类实现满足 ③，是"理想"的。

---

## 4. `clone`：深拷贝实现与七条准则

### 4.1 源码

```java
public StandardObject clone() throws CloneNotSupportedException {
    StandardObject result = (StandardObject) super.clone();   // ① 先浅拷贝
    // result.field6 = (String) field6.clone(); // String 是不可变对象，没有 clone 方法
    result.date = (Date) date.clone();                        // ② 对象域深拷贝
    result.intArray = (int[]) intArray.clone();               // ③ 基本类型数组：clone 即深拷贝
    result.objArray = new Calendar[objArray.length];          // ④ 对象数组：逐元素 clone
    for (int i = 0; i < objArray.length; i++)
        result.objArray[i] = (Calendar) objArray[i].clone();
    return result;
}
```

| 域 | 拷贝方式 | 深浅 |
|---|---|---|
| 基本类型（`field1..field7`） | `super.clone()` 逐字段复制 | 值拷贝 |
| `field6`（`String`，不可变） | **不拷贝** | 安全（不可变对象可共享） |
| `date`（`Date`，可变） | `date.clone()` | **深拷贝** |
| `intArray` | `intArray.clone()` | **深拷贝**（元素是基本类型） |
| `objArray` | 新建数组 + **逐元素 clone** | **深拷贝**（元素是对象） |

### 4.2 原文给出的 `clone` 准则（第 90–99 行）

| 编号 | 准则 |
|---|---|
| ① | 重写 `clone` **必须实现 `Cloneable` 接口**，并在 `clone` 方法内部进行**深层拷贝** |
| ③ | `(类型) super.clone()` 最终调用 **`Object` 的 `clone`** 做浅拷贝（前提：**每级继承结构都要覆盖 `clone`** 才能调用到 `Object.clone`） |
| ④ | 对于**未继承自可变类的不可变类不要提供 `clone`** —— 不重写即可；此时调 `clone` 会**编译错误**，因为 `Object` 中的 `clone` 是 `protected`（**`String` 是典型例子**） |
| ⑤ | `clone` 方法中**不要调用非 `private` 方法**，避免子类覆盖后导致子类 `clone` 失效 |
| ⑥ | 为类声明 `throws CloneNotSupportedException` 的好处：子类可通过 `throw new CloneNotSupportedException()` **放弃 clone**；把 `clone` 声明为 `protected` 则**类本身无法调用** |
| ⑦ | **`Thread` 和 `Socket` 对象本身是唯一的，不应被复制** |

> [!warning] 原文缺第 ② 条
> 注释编号为 ①、③、④、⑤、⑥、⑦，**② 缺失**（语料如此，如实标注，不臆测其内容）。

> [!warning] 本类 `clone` 的风险
> 1. `result.date = (Date) date.clone();` —— 若字段 `date` 为 **`null`**（默认构造就是 null）会抛 **`NullPointerException`**。`main` 中先 `so.date = new Date()` 才调用 `clone()`，恰好避开了这个问题。
> 2. `super.clone()` 依赖所有父类都正确实现/允许 `clone`；本类直接继承 `Object`，所以没问题。
> 3. 返回类型写成 `StandardObject`（**协变返回类型**，JDK 5+ 合法），比 `Object` 更好用。
> 4. `objArray` 元素声明为 `Calendar`（抽象父类），实际是 `GregorianCalendar`；`Calendar.clone()` 是受支持的。

---

## 5. `compareTo` 与两个比较器 bug

### 5.1 源码要点

```java
public int compareTo(Object otherObject) {       // ⚠ Comparable 未泛型化，参数是 Object
    if (otherObject == null)
        throw new NullPointerException();        // 约定：null 抛 NPE
    if (!(otherObject instanceof StandardObject))
        throw new ClassCastException();          // 约定：类型不符抛 CCE
    StandardObject other = (StandardObject) otherObject;
    // 依次比较 field1 → field2 → field3 → field4 → field5 → field6 → field7 → date → intArray
    ...
}
```

| 步骤 | 写法 |
|---|---|
| 数值比较 | `if (a < b) return -1; if (a > b) return 1;`（**不用减法**，避免溢出） |
| `String` | `int c = field6.compareTo(other.field6); if (c != 0) return c;` |
| `boolean` | ⚠ 见 Bug 4 |
| `Date` | `new DateFieldComparator().compare(date, other.date)` |
| 数组 | `arrayCompareTo(other)` |

### 5.2 Bug 4：`boolean` 分支漏返回

```java
if (field7 != other.field7 && field7 == true)
    return field7 ? 1 : -1;      // 只有 this=true、other=false 时才返回 1
```

> [!warning] 后果
> 当 `this.field7 = false`、`other.field7 = true` 时，条件为假 → **不返回**，继续比较 `date`。若 `date` 与数组也都相同，两个 `boolean` 不同的对象会被判为「相等（返回 0）」。
> 正确写法：`if (field7 != other.field7) return field7 ? 1 : -1;`

### 5.3 Bug 5：`DateFieldComparator` 第二行写错

```java
private static class DateFieldComparator implements Comparator<Date> {
    public int compare(Date o1, Date o2) {
        if (o1.getYear() > o2.getYear())
            return 1;
        if (o1.getYear() > o2.getYear())     // ⚠ 与上一行完全相同，应为 "<"
            return -1;
        return 0;
    }
}
```

> [!warning] 后果
> 第二个 `if` 与第一个**条件相同**（都是 `>`），而第一个已 `return 1`，所以第二个分支**永远不可达**，比较器**永远不会返回 -1**。
> 结果：把年份**更早**的对象也判定为「不小于」→ `TreeSet` 的排序结果错误。
> 正确写法：`if (o1.getYear() < o2.getYear()) return -1;`

### 5.4 Bug 6：`arrayCompareTo` 用错长度

```java
private int arrayCompareTo(StandardObject other) {
    for (int i = 0; i < other.intArray.length; i++) {   // ⚠ 用 other 的长度遍历 this
        if (intArray[i] < other.intArray[i]) return -1;
        if (intArray[i] > other.intArray[i]) return 1;
    }
    return 0;
}
```

> [!warning] 后果
> 循环条件用 `other.intArray.length`，却索引 `this.intArray[i]` —— 若 `this` 的数组**更短**，抛 **`ArrayIndexOutOfBoundsException`**；若 `this` 更长，多出的元素被忽略。
> 正确写法：先比较长度，再按 `Math.min(两长度)` 遍历；或直接用 `Integer.compare` 逐元素、`Arrays.compare`（JDK 9+）。

### 5.5 `compareTo` 与 `equals` 不一致（设计层面）

| 方法 | `field6` 的处理 | 结论 |
|---|---|---|
| `equals` | `field6 == other.field6`（**引用**） | 内容相同但不同对象 → `false` |
| `compareTo` | `field6.compareTo(...)`（**内容**） | 内容相同 → `0` |

> [!warning] 后果
> `TreeSet`/`TreeMap` 按 `compareTo` 判重，`HashSet`/`HashMap` 按 `equals`+`hashCode` 判重 —— 两者**结论不同**，同一对对象在不同集合中会得到相反的"是否重复"结果。规范要求：**`compareTo` 与 `equals` 应保持一致**（`x.compareTo(y)==0` ⟺ `x.equals(y)`），否则应在文档中明确说明。

---

## 6. `main` 方法演示了什么

```java
StandardObject o1 = new StandardObject();
StandardObject o2 = new StandardObject();
// o2.field5 = Float.NaN;          false
// o2.date = new Date();           false
// o2.intArray = new int[]{1,2,3,4};   false
System.out.println("o1==o2: " + o1.equals(o2) + " o1's HashCode: " + o1.hashCode() + " o2's HashCode: " + o2.hashCode());

StandardObject so = new StandardObject();
so.field1 = 1;
so.date = new Date();
so.intArray = new int[]{1, 2};
so.objArray = new Calendar[]{new GregorianCalendar()};
StandardObject soClone = so.clone();      // 验证深拷贝
System.out.println(soClone.field1 + " " + soClone.date + " " + soClone.intArray[1] + " " + soClone.objArray[0]);

StandardObject os = new StandardObject();
StandardObject os1 = new StandardObject();
os.field6 = "";
os1.field6 = "";
os.date = new Date(2011, 2, 3);           // ⚠ 构造器已废弃
os1.date = new Date(1999, 2, 3);
TreeSet<StandardObject> set = new TreeSet<StandardObject>();
set.add(os);
set.add(os1);
System.out.println(set.first().date.getYear());
```

| 演示 | 意图 |
|---|---|
| ① `o1.equals(o2)` | 两个默认构造对象应相等（注释给出三种「改成 false」的改法：改 `field5` 为 `NaN`、改 `date`、改 `intArray` 长度） |
| ② `so.clone()` | 验证 `date` / `intArray` / `objArray` 都被正确深拷贝 |
| ③ `TreeSet` | 验证 `compareTo` 生效（按 `date.getYear()` 排序，取 `first()`） |

> [!warning] 演示的巧合与隐患
> - `os.field6 = ""` 与 `os1.field6 = ""` 是**字面量**，指向常量池同一对象 —— 若换成 `new String("")`，`field6 == other.field6` 立刻为 `false`，同时 `equals` 结论反转。
> - `new Date(2011, 2, 3)` 是**已废弃**构造器（年份要减 1900，月份 0 起）；`Date.getYear()` 也已废弃。
> - `TreeSet` 部分还依赖 `DateFieldComparator`，而它**不会返回 -1**（Bug 5），排序结果不可信。
> - `set.first().date.getYear()` 若任一 `date` 为 null 会 NPE。

---

## 7. 四个方法的检查清单（速查）

> [!note] `equals`
> ① `==` 自反 → ② `null` 返回 false → ③ 类型检查（`instanceof` 或 `getClass()`，二选一）→ ④ 强转 → ⑤ 逐关键域比较（基本类型 `==`；`float/double` 用 `floatToIntBits/doubleToLongBits`；对象用 `equals` 并判 null；数组用 `Arrays.equals`）→ 加 `@Override`。

> [!note] `hashCode`
> ① `int result = 17` → ② 每个 `equals` 用到的域：`result = 37 * result + 域散列` → ③ **只用 `equals` 中出现的域** → ④ 不可变类可 `volatile` 缓存。

> [!note] `clone`
> ① `implements Cloneable` → ② `super.clone()` 浅拷贝 → ③ 对**可变对象域与所有数组**逐层深拷贝 → ④ 不可变域（`String`）可不拷 → ⑤ 不在 `clone` 中调非 `private` 方法。

> [!note] `compareTo`
> ① 实现 `Comparable<T>`（**带泛型**）→ ② `null` 抛 NPE、类型不符抛 CCE → ③ 数值用 `<`/`>` 返回 `-1/1`，**不用减法** → ④ 与 `equals` 保持一致。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. `equals` 的五步套路是什么？为什么先判 `==` 再判 `null`？
> 2. `getClass()` 与 `instanceof` 各自适用什么场景？能同时用吗？
> 3. 为什么 `float`/`double` 不能直接 `==`？分别该用哪个方法？
> 4. 数组域该怎么比较？`objArray` 在本类中比较了吗？
> 5. 对象域为 null 合法时，`equals` 该怎么写？
> 6. 「不适用重写 equals」的 4 种情况是什么？第 ④ 种的代码该怎么写？
> 7. `hashCode` 的三条约法是什么？`return 47;` 违反了哪一条？
> 8. `long`/`double`/`boolean`/对象/数组各自的散列公式是什么？
> 9. `17` 和 `37`/`31` 分别是什么？为什么初始值不能是 0？
> 10. 不可变类缓存散列值，原文给了什么建议？
> 11. 重写 `clone` 必须做什么？`String` 为什么要特别处理？
> 12. 基本类型数组与对象数组的深拷贝分别怎么做？
> 13. 为什么 `clone` 里不要调用非 `private` 方法？
> 14. 哪些对象不应该被 clone？为什么？
> 15. `compareTo` 遇到 null 和类型不符分别该抛什么？
> 16. 为什么数值比较不用减法？
> 17. 本类的 `compareTo` 与 `equals` 在哪里不一致？会导致什么后果？
> 18. `DateFieldComparator` 的 bug 是什么？后果是什么？
> 19. `arrayCompareTo` 的 bug 是什么？会抛什么异常？
> 20. `boolean` 比较分支漏了哪种情况？
> 21. `equals` 中 `(int) Double.doubleToLongBits(...)` 有什么问题？
> 22. 为什么 main 里用 `""` 字面量会掩盖 `==` 的 bug？

## 相关笔记

- **equals与hashCode**
- **clone**
- **深拷贝**
- **Comparable**
- **Comparator**
- **Cloneable**
- **HashMap**
- **TreeSet**
- **不可变对象**
- **Arrays**
- **Java基础**
