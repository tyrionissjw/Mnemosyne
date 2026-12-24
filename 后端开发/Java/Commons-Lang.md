---
title: "Commons Lang 实战手册（1.4 - 2.15）"
source: "2a153c316aff2b48.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Commons-Lang
  - Apache Commons
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 20538
---

# Commons Lang 实战手册（1.4 - 2.15）

> [!abstract] 全文主线
> 一份 **[[Commons-Lang]] 的「问题 → 解决 → 代码 → 输出 → 讨论」实操手册**，编号 **1.4 ~ 2.15**，分成两大部分：
> **第 1 章（1.x）—— 通用工具**：`[[ToStringBuilder]]` / `[[EqualsBuilder]]` / `[[HashCodeBuilder]]` / `[[CompareToBuilder]]` 四个 Builder、`[[ArrayUtils]]`（打印/克隆/反转/转换/查找/toMap）、`DateFormatUtils` / `[[FastDateFormat]]` / `[[DateUtils]]`（格式化/round/truncate）、`[[Validate]]`（参数校验）、`[[StopWatch]]`（计时）。
> **第 2 章（2.x）—— String 工具**：空串判断、缩写、split、`substringBetween`、trim/strip、chomp、repeat/center/join、reverse、wrap、内容判断、频率统计、格式化串解析、差异比较、Codec——入口类都是 `[[StringUtils]]` 与 `[[WordUtils]]`。
>
> 一句话总纲：**Commons Lang 解决的是 JDK 里"该有但没有/不好用"的那些基础能力 —— 尤其是"null 安全"与"**反射**式自动生成 `toString`/`equals`/`hashCode`/`compareTo`"两大主题。**

> [!warning] 语料缺失与编号断点（照实标注，不补写）
> - 本文档只覆盖 **1.4 ~ 2.15**。**1.1、1.2、1.3 缺失**（语料未包含）。
> - **1.8、1.14、1.16、1.17 缺失**；**2.1 缺失**。
> - **编号 `1.7` 出现两次**（第一个是「自动生成 compareTo()」，第二个是「打印数组」）—— **原文编号重复**，本笔记按原文顺序保留两个 1.7 并分别标注。
> - **1.13 之后的「四舍五入一个 Date」小节没有编号**（原文直接跟在 1.13 后面）。
> - **2.15「使用 Common Codec」只有问题与「解决：」标题，正文为空**，不补写。

> [!warning] 原文笔误一览（照实标注，勿照抄）
> - **1.13 ②**：`FastDateFormat.getInstance("yyyy-mm", ...)` —— **`mm` 是"分钟"、`MM` 才是"月份"**；原文输出 **`2014-28`**（28 = 分钟）**恰恰证明了这是模式串用错**，正确应为 `"yyyy-MM"`。
> - **1.6**：「可以使用**可以使用**该方法」（重复）。
> - **1.18**：`public doSomething(...)` **缺少返回类型**。
> - **1.18**：`inclusiveBetween(T start, T end, Comparable<T> value, String message, Object[] values)` **在重载清单里被列了两次**。
> - **1.5**：`ToStringStyle.DEFAULT_STYLE` 的示例输出只有 `lastName` 和 `State1` 两个字段，与上文"只想打印 lastName 和 firstName"不一致。
> - **2.5**：循环体内用的是 `StringUtils.substringBetween(variables, "{", "}")`（**原始串**）而不是 `variablesTemp`，**循环无法推进、会死循环/重复取第一个**，属原文代码 bug。
> - **2.10**：小标题写的是 **`String WordsUtils.wrapText(String str, int wrapLength, String newLineStr, boolean wrapLongWords)`**，但代码调用的是 **`WordUtils.wrap(message, 20, "\n", false)`** —— **类名/方法名/签名都不一致**（且 `String WordsUtils` 语法本身就不成立）。
> - **2.10**：注里说「20 个字符包括 `One Two Three Four`（18 个字符）+ `"\r\n"`（Windows 上换行是 2 个字符）」，但代码传的分行符是 **`"\n"`（1 个字符）** —— 原文注释与代码不符。

---

## 第 1 章 通用工具（1.x）

### 1.4 自动生成 toString() 方法

> [!tip] 本节定位
> 用**反射**一行搞定 `toString()` —— 但要注意安全限制与"不换行"。

**问题**：想自动创建一个 `toString` 方法。
**解决**：**`ReflectionToStringBuilder.toString(this)`**；**有时会受到 Java 安全机制的限制**。

```java
public static void main(String[] args) {
    State va = new State("VA", "Virginia");
    Calendar calendar = new GregorianCalendar();
    calendar.set(Calendar.YEAR, 1743);
    calendar.set(Calendar.MONTH, Calendar.APRIL);
    calendar.set(Calendar.DAY_OF_MONTH, 13);
    Date dob = calendar.getTime();
    BigDecimal moneyRaised = new BigDecimal(293829292.93);
    PoliticalCandidate candidate = new PoliticalCandidate("Jefferson", "Thomas", dob, moneyRaised, va);
    System.out.println(candidate);
}
// ...
class PoliticalCandidate {
    private String lastName;
    private String firstName;
    private Date dateOfBirth;
    private BigDecimal moneyRaised;
    private State homeState;

    public PoliticalCandidate(String lastName, String firstName, Date dateOfBirth,
                              BigDecimal moneyRaised, State homeState) { /* 赋值 */ }

    public String toString() {
        return ReflectionToStringBuilder.toString(this);
    }
}

class State {
    private String country;
    private String lang;
    public State(String country, String lang) { /* 赋值 */ }
}
```

**输出**

```
sjw.demo.lang.PoliticalCandidate@6ddf073d[lastName=Jefferson,firstName=Thomas,dateOfBirth=Sat Apr 13 13:28:22 CST 1743,moneyRaised=293829292.930000007152557373046875,homeState=sjw.demo.lang.State@761a626f]
```

**要点**

| # | 要点 |
|---|---|
| 1 | **输出不换行**（原文标注"不换行"） |
| 2 | **会打印出 `BigDecimal` 的完整精度**：`293829292.930000007152557373046875` —— 这是 `new BigDecimal(293829292.93)`（**从 double 构造**）带来的二进制浮点误差，**不是 `toString` 的 bug** |
| 3 | **嵌套对象 `homeState` 没有被递归展开**，只打印了 `sjw.demo.lang.State@761a626f`（默认 `Object.toString()`） |

> [!warning] 易错点
> ① **`ReflectionToStringBuilder` 依赖反射 ⇒ 受 [[Java]] 安全管理器（SecurityManager）限制**时可能失败。
> ② **嵌套对象默认不递归** ⇒ 想展开必须自己重写或使用自定义 `ToStringStyle`。
> ③ **`new BigDecimal(double)` 会引入精度噪声** ⇒ 应该用 **`new BigDecimal("293829292.93")`**（字符串构造）。

### 1.5 自定义形成的 toString 的内容

**问题**：希望**可以控制自动 `toString` 方法的内容和格式**。
**解决**：上述例子中，**如果只想打印 `lastName` 和 `firstName`（因为其他内容涉密），怎么做？—— 使用 `ToStringBuilder` 和 `ToStringStyle` 两个类，它们分别控制自定义 `toString` 的内容和格式。**

```java
ToStringBuilder builder = new ToStringBuilder(this, ToStringStyle.MULTI_LINE_STYLE);
return builder.append("lastName", lastName).append("firstName", firstName).toString();
```

**输出**

```
sjw.demo.lang.PoliticalCandidate1@158b649[
  lastName=Jefferson
  firstName=Thomas
]
```

**讨论要点**

1. **`ToStringBuilder` 使用「需要打印的对象」和「`ToStringStyle` 常量」（作为打印格式）构建该对象，之后使用 `append()` 指定需要输出的字段。**
   - **`append()` 方法适合所有基本类型、对象、数组。**
   - 上例 `MULTI_LINE_STYLE` 表示**换行**（原文标注"进行了换行"）。

2. **四种 Style 的输出对比（核心考点）**

| Style | 输出示例 |
|---|---|
| **`ToStringStyle.DEFAULT_STYLE`** | `sjw.demo.lang.PoliticalCandidate1@158b649[lastName=Jefferson,State1=sjw.demo.lang.State1@6727734f]` |
| **`ToStringStyle.MULTI_LINE_STYLE`** | 属性换行：<br>`com.discursive.jccook.lang.builders.PoliticalCandidate@1cd2e5f[`<br>`  lastName=Jefferson`<br>`  firstName=Thomas`<br>`]` |
| **`ToStringStyle.NO_FIELD_NAMES_STYLE`** | `com.discursive.jccook.lang.builders.PoliticalCandidate@1cd2e5f[Jefferson,Thomas]`（**只有值，没有字段名**） |
| **`ToStringStyle.SIMPLE_STYLE`** | `Jefferson, Thomas`（**连类名和 hash 都没有**） |

> [!warning] 原文不一致（照实标注）
> `DEFAULT_STYLE` 的示例输出是 `[lastName=Jefferson,State1=...]` —— **字段名是 `State1`、不是 `firstName`**，与本小节"只打印 lastName 和 firstName"的设定**不符**，属原文示例残留。

### 1.6 自动生成 hashCode() 和 equals()

**问题**：希望自动生成 `hashCode()` 和 `equals()`。
**解决**：使用 **`EqualsBuilder`** 和 **`HashCodeBuilder`** 分别生成该方法。

```java
@Override
public int hashCode() {
    HashCodeBuilder builder = new HashCodeBuilder(17, 37);
    return builder.append(firstName).append(lastName).toHashCode();
}

@Override
public boolean equals(Object o) {
    boolean equal = false;
    /*
     * isAssignableFrom 功能类似 instanceof，但 isAssignableFrom 可以用于判断两个接口之间的父子关系
     * 而 instanceof 不行
     */
    if (o != null && PoliticalCandidate2.class.isAssignableFrom(o.getClass())) {
        PoliticalCandidate2 pc = (PoliticalCandidate2) o;
        EqualsBuilder builder = new EqualsBuilder();
        return builder.append(firstName, pc.firstName).append(lastName, pc.lastName).isEquals();
    }
    return equal;
}
```

**讨论要点（必背）**

| # | 要点 |
|---|---|
| **①** | **`HashCodeBuilder` 构造函数的两个参数必须是非 0 整数**（例中为 **17** 和 **37**）；**两个有相同 `firstName` 和 `lastName` 的对象会产生相同的 `hashCode`** |
| ① 续 | **如果 `hashCode` 依赖每一个实例变量，可以使用 `HashCodeBuilder.reflectionHashCode(this)`** |
| **②** | **`EqualsBuilder` 的 `append` 方法接收基本类型、对象类型、数组。** 比较两个数组是否相同也可以直接用它 |
| ② 续 | **如果 `equals` 依赖每一个实例变量，用 `EqualsBuilder.reflectionEquals(this, o)`** |

**数组比较示例**

```java
int[] array1 = new int[] {1,3,4,2,5,3,4,5,3,4};
int[] array2 = new int[] {1,3,4,2,5,3,4,5,3,4};
int[] array3 = new int[] {1,3,3,3,3,3,3,3,3,3};
EqualsBuilder builder = new EqualsBuilder();
builder.append(array1, array3);   // 返回 false
```

> [!warning] 核心警示：不要盲目用 `reflectionXxx`
> **注意，使用 reflectionXXX 时可能会有问题 —— 因为 `equals` 和 `hashCode` 应该基于"能唯一表示对象的属性"，而不是任意的属性。**
> 上例中 **`firstName` 和 `lastName` 可能是该对象在数据库表中映射的联合主键列，能唯一表示一个对象** ⇒ 所以它们才是正确的比较依据。
> ⇒ **反射版把所有字段都算进去，可能把易变字段（如 `updateTime`）纳入 `hashCode`，导致放入 HashSet/HashMap 后 hashCode 变化、元素"丢失"。**

**`isAssignableFrom` vs `instanceof`（原文注释，核心考点）**

| | `isAssignableFrom` | `instanceof` |
|---|---|---|
| 判断对象与类 | 可以 | 可以 |
| **判断两个接口之间的父子关系** | **可以** | **不可以** |

### 1.7（其一）自动生成 compareTo()

**问题**：需要自动生成 `compareTo()`。
**解决**：**`CompareToBuilder` 可以用于 `compareTo()` 方法，它可以通过反射执行 `compareTo()` 方法，或者通过向 `CompareToBuilder` 传递构造函数参数执行自定义的比较。**

**反射版（一行）**

```java
public int compareTo(Object o) {
    return CompareToBuilder.reflectionCompare(this, o);
}
```

> [!warning] 关键限制
> **`reflectionCompare` 不能对 `static` 变量和 `transient` 变量比较。**

**自定义版**

```java
public int compareTo(Object o) {
    int compare = -1;   // By default return less-than
    if (o != null && PoliticalCandidate.class.isAssignableFrom(o.getClass())) {
        PoliticalCandidate pc = (PoliticalCandidate) o;
        compare = (new CompareToBuilder()
                      .append(firstName, pc.firstName)
                      .append(lastName, pc.lastName)).toComparison();
    }
    return compare;
}
```

**讨论要点（必背）**

| # | 要点 |
|---|---|
| **1** | **`append()` 方法指定需要比较的变量和比较的顺序。最后 `append` 的变量先比较，如果它们相等，再调用前面 `append()` 的变量。** ⇒ **上面就是先比较 `lastName`，再比较 `firstName`** |
| **2** | **实现 `compareTo()` 的时候应保证和 `equals()` 相同 —— 即当 `compareTo()` 返回 0 的时候 `equals` 返回 `true`** |

> [!note] 关键结论（"最后 append 的先比较"）
> 这条**反直觉**：`append(firstName).append(lastName)` 的语义是 **先按 `lastName` 比，`lastName` 相等再按 `firstName` 比**。写排序代码时极易搞反。
> 关联 [[Java编码规范]] 1.5 第 7 条：**Comparator 必须满足自反性、传递性、对称性**，否则 `Arrays.sort`/`Collections.sort` 抛 `IllegalArgumentException`。

### 1.7（其二）打印数组

> [!warning] 编号重复
> 原文此处**第二个 `1.7`**（第一个是 compareTo），属原文编号错误，本笔记保留原文顺序。

**问题**：需要打印数组变量。
**解决**：通过 **`ArrayUtils.toString(xxx)`** 实现。

```java
int[] intArray = new int[] { 2, 3, 4, 5, 6 };
int[][] multiDimension = new int[][] { { 1, 2, 3 }, { 2, 3 }, { 5, 6, 7 } };
System.out.println("intArray: " + ArrayUtils.toString(intArray));
System.out.println("multiDimension: " + ArrayUtils.toString(multiDimension));
```

**输出**

```
intArray: {2,3,4,5,6}
multiDimension: {{1,2,3},{2,3},{5,6,7}}
```

**对象数组（含 null）：第二个参数指定 null 的替换文本**

```java
String[] strings = new String[] { "Blue", "Green", null, "Yellow" };
System.out.println("Strings: " + ArrayUtils.toString(strings, "Unknown"));
```

**输出**

```
Strings: {Blue,Green,<null>,Yellow}
```

> [!warning] 原文矛盾（照实标注）
> 代码传入的 null 替换文本是 **`"Unknown"`**，但输出却显示 **`<null>`** —— **两者不一致**。原文未解释原因，此处如实并列，不作推断。

### 1.9 clone 和反转数组内容

**问题**：需要 clone 和反转数组内容。
**解决**：使用 **`ArrayUtils.clone()`** 和 **`ArrayUtils.reverse()`**。

```java
long[] array = { 1, 3, 2, 3, 5, 6 };
long[] reversed = ArrayUtils.clone(array);
ArrayUtils.reverse(reversed);
System.out.println("Original: " + ArrayUtils.toString(array));
System.out.println("Reversed: " + ArrayUtils.toString(reversed));
```

**输出**

```
Original: {1,3,2,3,5,6}
Reversed: {6,5,3,2,3,1}
```

**讨论要点**

- **可以对基本类型数组、对象数组都使用。**
- **`ArrayUtils.clone(array)` 其实就是调用数组 `array` 的 `clone()` 方法**；**唯一不同是：`ArrayUtils.clone` 会对 `array` 为 `null` 的情况做判断，如果为 `null`，则返回 `null`。**

> [!warning] 易错点
> **`ArrayUtils.reverse()` 是原地反转（in-place），返回值为 void** ⇒ 所以示例**必须先 `clone` 再 `reverse`**，否则原数组也被改了。

### 1.10 包装类型和基本类型互相转换

**问题**：需要基本类型的包装类型和其基本类型互相转换。
**解决**：使用 **`ArrayUtils.toObject()`** 和 **`ArrayUtils.toPrimitive()`**。

```java
long[] primitiveArray = new long[] { 12, 100, 2929, 3323 };
Long[] objectArray = ArrayUtils.toObject(primitiveArray);

Double[] doubleObjects = new Double[] { 3.22, 5.222, 3.221 };
double[] doublePrimitives = ArrayUtils.toPrimitive(doubleObjects, Double.NaN);
```

> [!warning] 易错点（最高频）
> **`toPrimitive()` 的第二个参数是 `Double.NaN`，表示当 `doubleObjects` 中有 `null` 时，将其替换为 `Double.NaN`。**
> **如果不提供该参数，当 `doubleObjects` 有 `null` 值时，就会抛 `NullPointerException`。**

| 方法 | 方向 | null 处理 |
|---|---|---|
| **`toObject(primitive[])`** | 基本 → 包装 | — |
| **`toPrimitive(wrapper[])`** | 包装 → 基本 | **遇 null 抛 NPE** |
| **`toPrimitive(wrapper[], valueForNull)`** | 包装 → 基本 | **用指定值替换 null** |

### 1.11 在数组中是否包含指定元素

**问题**：数组中是否包含元素，如果包含得到 index。
**解决**：**`ArrayUtils.contains()` 返回 boolean 值表示是否包含固定元素**；**`ArrayUtils.indexOf()` 或 `ArrayUtils.lastIndexOf()` 找到数组中一个元素的位置。**

```java
String[] stringArray = { "Red", "Orange", "Blue", "Brown", "Red" };
boolean containsBlue = ArrayUtils.contains(stringArray, "Blue");
int indexOfRed = ArrayUtils.indexOf(stringArray, "Red");
int lastIndexOfRed = ArrayUtils.lastIndexOf(stringArray, "Red");
System.out.println("Array contains 'Blue'? " + containsBlue);
System.out.println("Index of 'Red'? " + indexOfRed);
System.out.println("Last Index of 'Red'? " + lastIndexOfRed);
```

**输出**

```
Array contains 'Blue'? true
Index of 'Red'? 0
Last Index of 'Red'? 4
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **这三个函数可以用于基本类型或对象类型数组；如果用于对象类型数组，则调用每个元素的 `equals` 方法** |
| **②** | **对于 `indexOf` 和 `lastIndexOf` 都可以有第三个参数 `startIndex`，表示从哪个位置开始查找。当 `startIndex` 大于数组最大长度时，返回 `-1`** |

### 1.12 从一个多维数组创建出 Map

**问题**：希望从一个多维数组创建出 `Map`。
**解决**：**`ArrayUtils.toMap()` 方法从一个二维数组（`Object[][]`）中创建出一个 `Map`。**

```java
Object[] weightArray = new Object[][] {
    { "H",  new Double(1.007) },
    { "He", new Double(4.002) },
    { "Li", new Double(6.941) },
    { "Be", new Double(9.012) }
};
Map weights = ArrayUtils.toMap(weightArray);
```

**输出 map**

```
{H=1.007, Be=9.012, He=4.002, Li=6.941}
```

> [!note] 关键结论
> **输出顺序是 `H, Be, He, Li` —— 与输入顺序（`H, He, Li, Be`）不同** ⇒ **`toMap` 返回的是无序 `Map`（HashMap 语义），不要依赖遍历顺序。**

### 1.13 格式化日期

**问题**：需要格式化日期，**但是 JDK 自带的 `SimpleDateFormat` 不是线程安全的**。
**解决**：使用 **`FastDateFormat`** 和 **`DateFormatUtils`**，**它们是线程安全的**。

**① 使用 ISO 标准格式常量**

```java
Date now = new Date();
String isoDT = DateFormatUtils.ISO_DATETIME_TIME_ZONE_FORMAT.format(now);
System.out.println("It is currently: " + isoDT);
```

**输出**

```
2014-05-04T07:22:43+08:00
```

（**输出结果是 ISO 标准格式**）

**② 自定义日期格式**

```java
FastDateFormat formatter = FastDateFormat.getInstance("yyyy-mm", TimeZone.getDefault(), Locale.getDefault());
String output = formatter.format(new Date());
System.out.println(output);
```

**输出**

```
2014-28
```

> [!warning] 原文模式串错误（重要，务必记住）
> `FastDateFormat.getInstance("yyyy-mm", ...)` 中的 **`mm` 表示"分钟"，`MM` 才表示"月份"**。
> **输出 `2014-28` 里的 `28` 就是"分钟"，而不是"月份"** —— 这**实证了原文把 `MM` 写成了 `mm`**。
> 正确写法应为 **`FastDateFormat.getInstance("yyyy-MM", ...)`**。这与 [[Java编码规范]] 1.6 第 3 条「`SimpleDateFormat` 是线程不安全的类，一般不要定义为 static 变量」形成对照：**Commons Lang 的 `FastDateFormat` 正是用它来替代 `SimpleDateFormat` 的线程安全方案。**

#### 四舍五入一个 Date（无编号小节）

> [!warning] 原文无编号
> 该小节紧跟 1.13，**没有编号**，本笔记按其位置放在 1.13 之下。

**问题**：需要四舍五入一个 `Date` 类型。
**解决**：使用 **`DateUtils` 去截取近似的日期域。**

```java
FastDateFormat dtFormat = DateFormatUtils.ISO_DATETIME_FORMAT;
Date now = new Date();
Date nearestHour = DateUtils.round(now, Calendar.HOUR);
Date nearestDay  = DateUtils.round(now, Calendar.DAY_OF_MONTH);
Date nearestYear = DateUtils.round(now, Calendar.YEAR);
System.out.println("Nearest Hour: " + dtFormat.format(nearestHour));
System.out.println("Nearest Day: "  + dtFormat.format(nearestDay));
System.out.println("Nearest Year: " + dtFormat.format(nearestYear));
```

**假设当前时间是 `2014-05-04T07:39:38`，输出：**

```
Nearest Hour: 2014-05-04T08:00:00
Nearest Day: 2014-05-04T00:00:00
Nearest Year: 2014-01-01T00:00:00
```

**讨论要点（必背算例）**

| # | 要点 |
|---|---|
| **①** | **对小时等是四舍五入**：**`1:31 P.M.` ⇒ `DateUtils.round(now, Calendar.HOUR)` 返回 `2:00 P.M.`**；**`1:15 P.M.` ⇒ 返回 `1:00 P.M.`** |
| **②** | **对于年：如果是 2014 年 3 月，则返回 `2014-01-01`；如果 2014 年 7 月（大于半年），则返回 `2015-01-01`** |
| **③** | **`DateUtils.round()` 可以使用如下一些格式，其中包括 `DateUtils.SEMI_MONTH` —— 将对当前日期中"月"后面的内容舍弃，将日期舍入到一个月的中间和开头** |

### 1.15 截取一个日期

**问题**：需要截取一个日期域。
**解决**：使用 **`DateUtils.truncate()`** 去截取日期域中不重要的域字段。

```java
FastDateFormat dtFormat = DateFormatUtils.ISO_DATETIME_FORMAT;
Date now = new Date();
Date truncatedMonth = DateUtils.truncate(now, Calendar.MONTH);
Date truncatedHour  = DateUtils.truncate(now, Calendar.HOUR);
System.out.println("Now: " + dtFormat.format(now));
System.out.println("Truncated Month: " + dtFormat.format(truncatedMonth));
System.out.println("Truncated Hour: " + dtFormat.format(truncatedHour));
```

**输出**

```
Now: 2014-05-04T08:01:38
Truncated Month: 2014-05-01T00:00:00
Truncated Hour: 2014-05-04T08:00:00
```

**讨论要点**

> **① 如果你想关联一个事件在 2 点和 3 点之间，那么使用 `truncate()` 函数。**
> **当使用 Date 的 `truncate` 方法，其实是 round down —— 相当于 `Math.floor()`，总是把时间向下截取。**

**`round` vs `truncate` 对比（核心考点）**

| 方法 | 语义 | 例子（当前 07:39:38） |
|---|---|---|
| **`DateUtils.round(date, field)`** | **四舍五入**（可上可下） | `Calendar.HOUR` ⇒ **08:00:00** |
| **`DateUtils.truncate(date, field)`** | **向下取整**（`Math.floor`） | `Calendar.HOUR` ⇒ **08:00:00**（本例 08:01:38 向下到 08:00:00）；`Calendar.MONTH` ⇒ **05-01T00:00:00** |

### 1.18 验证方法的参数

**问题**：需要校验传递给方法的参数。
**解决**：使用 **`Validate`** 去检查方法参数。**`Validate` 可以检查空值或 null 值参数。**

```java
public doSomething(int param1, Object[] param2, Collection param3) {
    Validate.isTrue(param1 > 0, "param must be greater than zero");
    Validate.notEmpty(param2, "param2 must not be empty");
    Validate.notEmpty(param3, "param3 must not be empty");
    Validate.noNullElements(param3, "param3 cannot contain null elements");
}
```

> **如果不符合条件，抛出 `java.lang.IllegalArgumentException` 异常。**

> [!warning] 原文笔误
> 上面方法签名 **`public doSomething(...)` 缺少返回类型**（应为 `public void doSomething(...)`）。

**② 范围校验：`inclusiveBetween()`（含边界）**

```java
inclusiveBetween(T start, T end, Comparable<T> value, String message, Object[] values)
inclusiveBetween(T start, T end, Comparable<T> value, String message, Object[] values)   // 原文重复列出
inclusiveBetween(long start, long end, long value)
inclusiveBetween(long start, long end, long value, String message)
inclusiveBetween(double start, double end, double value)
inclusiveBetween(double start, double end, double value, String message)
```

> **如果数组或 T 类型不在范围内则抛出 `IllegalArgumentException`；对于有 `String message` 参数的方法，抛出异常时会相应抛出异常消息。**

> [!warning] 原文重复
> 重载清单中 **`inclusiveBetween(T start, T end, Comparable<T> value, String message, Object[] values)` 被列了两次**，照实保留。

**③ 排除范围：`exclusiveBetween()`**

> **如果需要监测一个数字或对象不在某个范围内，则使用 `Validate.exclusiveBetween()` 方法。**

**讨论要点（为什么要做参数校验，核心）**

| # | 要点 |
|---|---|
| **①** | **不稳定的系统：传递一个 null 值给一个方法，程序依次调用该方法直到栈的最低端抛出一个 `NullPointerException`，带着很长栈信息 —— 不要这样对待 null，应该测试每个参数，并适时抛出 `IllegalArgumentException`。** |
| **②** | **没有良好的内部验证和完整性检查的系统，其特点是频繁发生 `NullPointerException` 和 `RuntimeException`。通过 `IllegalArgumentException` 保证可能抛出的 `RuntimeException` 看起来使系统不稳定，但是这样使程序及早地失败，并且会有短的栈信息和错误提示信息。** |

> [!note] 关键结论
> **"Fail fast + 短栈 + 明确消息" 优于 "NPE 在深处爆发 + 长栈"** —— 这与 [[Java编码规范]] 2.1 第 1 条（不要用 try-catch 捕获 `NullPointerException`，而应做预检查）完全一致。

### 1.19 测量执行时间

**问题**：需要测量一块代码的执行时间。
**解决**：**`StopWatch`** 类。

```java
StopWatch sw = new StopWatch();
sw.start();
operationA();
sw.stop();
System.out.println("operationA used " + sw.getTime() + " milliseconds.");
```

> [!note] 关键结论
> `StopWatch` 的三段式：**`start()` → 业务 → `stop()` → `getTime()`**（毫秒）。本例用的是 `org.apache.commons.lang.time.StopWatch`（Commons Lang 2.x 的 `StopWatch` 在 `lang.time` 包下；**原文未给出 import，不臆断具体包**）。

---

## 第 2 章 String 工具（2.x）

### 2.2 测试一个空字符串

**问题**：需要测试字符串是否为 null 或空。
**解决**：**`StringUtils.isBlank()`**。**这个方法返回 `true` 如果字符串为 null、空字符串、长度为空、只有空格字符串。**

```java
String test  = "";
String test2 = "\n\n\t";
String test3 = null;
String test5 = " ";
String test6 = " \n\n\t";
// 这些字符串都返回 true
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **对等的方法是 `StringUtils.isNotBlank()`** |
| **②** | **`StringUtils.trimToNull()` 用于将空字符串、长度为空、只有空格的字符串返回 `null`，对 `null` 本身也返回 `null`**（上面这些字符串都返回 `null`） |
| ② 续 | **`StringUtils.trimToEmpty("    abc    ")` 返回 `"abc"`**；类似方法 `StringUtils.trimToEmpty()` |
| **③** | **所有上面的判断等价于：**<br>`if (variable != null && variable.length() > 0 && !variable.trim().equals("")) {}` |

> [!warning] 原文语句不完整
> 讨论 ② 中「如果 `StringUtils.trimToEmpty("    abc    "/"abc")` ，则返回 `"abc"`」—— 字符串拼接缺 `+` 号，语义应为 `trimToEmpty("    abc    ")` ⇒ `"abc"`，照实理解。

### 2.3 省略 String

**问题**：需要省略（缩写）一个 `String`。
**解决**：**`StringUtils.abbreviate()`**，**长度参数表明最大长度允许的缩写**。

```java
String test  = "This is a test of the abbreviation.";
String test2 = "Test";
System.out.println(StringUtils.abbreviate(test, 10));
System.out.println(StringUtils.abbreviate(test2, 10));
```

**输出**

```
This is...
Test
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **如果字符串长度小于需要省略的长度参数，那么方法仅仅返回原来的字符串。** **如果长度大于需要省略的长度参数，比如字符串长度是 25、需要省略到 10，那么会展示字符串的 7 个字符 + 省略号（`...` 代表 3 个字符）** |
| **②** | **重载函数 `StringUtils.abbreviate(String msg, int offset, int width)`：用于展示 offset 左右 width 的省略，可以应用于在上下文搜索给定字符** |

**上下文搜索示例**

```java
String message = "There was a palpable sense that the rest of the world " +
             "might, one day, cease to exist. In the midst of the " +
             "confusion - the absence of firm ground - something would " +
             "fail to recover. The whole city is still, in a way, " +
             "holding it's breath, hoping the the worst has come and " +
             "gone.";
int index  = message.indexOf("ground");
int offset = index - 20;
int width  = 50;
String context = StringUtils.abbreviate(message, offset, width);
System.out.println("The word 'ground' in context: " + context);
```

**输出**

```
The word 'ground' in context: ... absence of firm ground, something would...
```

> [!note] 关键结论
> `7 + 3 = 10` ⇒ **`abbreviate(str, n)` 在截断时保留 `n - 3` 个字符再加 `...`**。本例 `"This is a test..."` 中的 `This is` = 7 字符 + `...`。

### 2.4 Splitting a String

**问题**：分割一个 `String`。
**解决**：

```java
String input  = "Frantically oblong";
String input2 = ",1,,2,";
String[] array1 = StringUtils.split(input, " ,", 2);
String[] array2 = StringUtils.split(input2, ", ");
System.out.println(ArrayUtils.toString(array1));
System.out.println(ArrayUtils.toString(array2));
```

**输出**

```
{Frantically,oblong}
{1,2}
```

**与 `String.split` 的不同（核心考点）**

| # | 要点 |
|---|---|
| **①** | **除非必须，否则避免 `String.split`，因为它使用正则表达式，循环调用浪费资源 —— 用 `StringUtils.split()` 代替** |
| **②** | **`StringUtils.split()` 会对空字符串进行过滤** |

> [!warning] 易错点（对照编码规约）
> `",1,,2,"` 用 `String.split(",")` 会得到 **`["", "1", "", "2"]`**（**尾部空串被丢弃**，长度 4）；而 `StringUtils.split` 会**过滤掉所有空 token**，得到 **`{1,2}`**。
> 关联 [[Java编码规范]] 1.4 第 10 条：**`String.split` 会丢弃尾部空串，`"a,b,c,,"` 得到的数组长度是 3 而不是"大于 3"，按索引访问会 `IndexOutOfBoundsException`** —— 用 `StringUtils.split` 可以从根上避开这个坑。

### 2.5 寻找嵌入的 String

**问题**：需要定位嵌入在其他 `String` 中的 `String`。
**解决**：**`StringUtils.substringBetween()`**。**这个方法返回一个在两个 String 中间的 String，返回的 String 不包括这两个用于定位的 String。**

```java
String htmlContent = "<html>\n" +
"  <head>\n" +
"    <title>Test Page</title>\n" +
"  </head>\n" +
"  <body>\n" +
"    <p>This is a TEST!</p>\n" +
"  </body>\n" +
"</html>";
String title = StringUtils.substringBetween(htmlContent, "<head>", "</head>");
System.out.println(title);
```

**输出**

```
（空行）
    <title>Test Page</title>
  （尾部两空格）
```

**① 多个匹配时怎么寻找（循环方式）**

```java
String variables = "{45}, {35}, {120}";
List numbers = new ArrayList();
String variablesTemp = variables;
while (StringUtils.substringBetween(variablesTemp, "{", "}") != null) {
    String numberStr = StringUtils.substringBetween(variables, "{", "}");
    Double number = new Double(numberStr);
    numbers.add(number);
    variablesTemp = variablesTemp.substring(variablesTemp.indexOf(",") + 1);
}
System.out.println("Variables: " + variables + ", Sum: " + numbers);
```

> [!warning] 原文代码 bug（照实标注）
> 循环**判断条件用的是 `variablesTemp`**（每次截掉一段），但**取值用的是 `variables`（原始串，从不变化）** ⇒ **`numberStr` 永远是 `45`，循环会不断重复加入 `45`**（且 `variablesTemp` 递减到不含 `{}` 时才停）。
> 正确写法应为 **`StringUtils.substringBetween(variablesTemp, "{", "}")`**。此处按原文保留，不代为改正。
> 另外输出语句写的是 `", Sum: " + numbers`，但 `numbers` 是 `List`，**并没有求和**。

### 2.6 剥离和 trim 字符串

**问题**：删除字符串的多余的空格、控制字符或其他指定字符。
**解决**：**`StringUtils.trim()`** 从字符串的开头和结尾**移除空格和控制字符**，**对于 `null` 仍然返回 `null`**。

```java
String test1 = " \b\r Testing 1 2 3 ";
String test2 = " \r\n ";
String test3 = null;
System.out.println(StringUtils.trim(test1));
System.out.println(StringUtils.trim(test2));
System.out.println(StringUtils.trim(test3));
```

**输出**

```
Testing 1 2 3
<空字符>
null
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **控制字符是 ASCII 码中 0-31 的字符** |
| **②** | **`StringUtils.strip()` 不同于 `StringUtils.trim()` —— 它可以指定一系列字符，将在字符串中出现的字符全部裁剪** |
| **③** | **当业务上空字符和 `null` 的含义相同时，可以使用 `StringUtils.trimToNull()`，对于空字符串或 `null` 都返回 `null`** |
| **④** | **JDK 中 `String` 的 `trim()` 和 `StringUtils.trim()` 功能一样，实际上 `StringUtils.trim()` 包装了它，但是 `StringUtils.trim()` 可以优雅地处理 `null`** |

**`strip` 示例**

```java
String original = "-------***---SHAZAM!---***-------";
System.out.println(StringUtils.strip(original, "-*"));
```

**输出**

```
SHAZAM!
```

**`trim` vs `strip` 对比（核心考点）**

| 方法 | 裁剪什么 | 可否指定字符 | null 处理 |
|---|---|---|---|
| **`StringUtils.trim(s)`** | **空格 + 控制字符（ASCII 0-31）** | **不可** | **返回 null** |
| **`StringUtils.strip(s, chars)`** | **指定的字符集合** | **可以** | **返回 null** |
| JDK `String.trim()` | 空格（`<= ' '`） | 不可 | **NPE** |

### 2.7 移除换行符

**问题**：想移除字符串**后面**的换行符（**只能移除字符串后面的换行符**）。
**解决**：**`StringUtils.chomp()`**。

```java
String input  = "Hello\n";
System.out.println(StringUtils.chomp(input));
String input2 = "Hello\r\n";
System.out.println(StringUtils.chomp(input2));
```

**输出**

```
Hello
Hello
```

> [!note] 关键结论
> `chomp` **能同时处理 `\n` 和 `\r\n`** —— 这是它相对手工 `substring` 的价值。
> **① 重载 `StringUtils.chomp(str, xx)`：可以移除 `str` 最后面的 `xx` 字符串。**

### 2.8 创建一个可强调的字符串

**问题**：需要打印一个引人注目的标题。
**解决**：使用 **`StringUtils.repeat()`**、**`StringUtils.center()`** 和 **`StringUtils.join()`**。

```java
String title = "Test";
int width = 30;
String stars = StringUtils.repeat("*", width);
String centered = StringUtils.center(title, width, "*");
String heading = StringUtils.join(new Object[]{stars, centered, stars}, "\n");
System.out.println(heading);
```

**输出**

```
******************************     ← stars
*************Test*************     ← centered
******************************     ← stars
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **`StringUtils.repeat()` 用于创建重复的字符串** |
| **②** | **`StringUtils.center()` 用于在长度范围内创建一个在固定字符中心的字符串** |
| **③** | **`StringUtils.join()` 用于连接字符串，通过一个连接符** |

### 2.9 反转一个字符串

**问题**：需要反转一个字符串。
**解决**：**`StringUtils.reverse()`**。

```java
String test = "abcdefg";
System.out.println(StringUtils.reverse(test));
```

**输出**

```
gfedcba
```

**① 按分隔符反转**

```java
String sentence = "I am Susan.";
String reversed = StringUtils.chomp(sentence, ".");
reversed = StringUtils.reverseDelimited(reversed, ' ');
System.out.println(reversed);
```

**输出**

```
Susan am I
```

> [!warning] 易错点
> **`StringUtils.reverseDelimited(str, xx)` 的第二个参数是 `char` 字符，不是字符串。**
> 本例先用 `chomp(sentence, ".")` 去掉结尾的句点，再按空格 `' '` 反转单词顺序。

### 2.10 包装单词

**问题**：需要包装一行文字，使用不同的行长度和不同的行终止序列符。
**解决**：需要提供**每行字符的数量**和**一行的结束符**。

```java
String message = "One Two Three Four Five";
System.out.println(WordUtils.wrap(message, 20, "\n", false));
```

**输出**

```
One Two Three Four
Five
```

> [!warning] 原文两处不一致（照实标注）
> 1. **小标题写的是 `String WordsUtils.wrapText(String str, int wrapLength, String newLineStr, boolean wrapLongWords)`，但代码调用的是 `WordUtils.wrap(message, 20, "\n", false)`** —— 类名（`WordUtils` vs `WordsUtils`）、方法名（`wrap` vs `wrapText`）、返回值（`void`/`String` vs `String WordsUtils`）**均不一致**，且 `String WordsUtils` 本身不是合法 Java 语法。
> 2. **注释说「20 个字符包括 `One Two Three Four`（18 个字符）+ `"\r\n"`（在 Windows 上换行是 2 个字符）」，但代码传的分行符是 `"\n"`（1 个字符）** —— 注释与代码不符。

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **可以用于在生成 HTML 上为长字符串加上 `<br>`** |
| **②** | **最后一个参数表示长单词是否可拆分**：**如果一个单词很长、超过第二个参数长度，`false` 表示不可拆成两行，`true` 表示可拆成两行** |

**HTML 换行示例**

```java
String message1 = "Four score and seven years ago, our fathers " +
     "brought forth upon this continent a new nation: conceived " +
     "in liberty, and dedicated to the proposition that all men " +
     "are created equal. http://www.oreilly.com/Gettysburg ";
String wrappedString = WordUtils.wrap(message1, 20, "<br/>", false);
```

### 2.11 测试字符串的内容

**问题**：需要测试一个字符串是否只包含数字、字母或这两者都包括。
**解决**：

| 方法 | 判断内容 |
|---|---|
| **`StringUtils.isNumeric()`** | **只包含数字** |
| **`StringUtils.isAlpha()`** | **只包含字母** |
| **`StringUtils.isAlphanumeric()`** | **只包含数字和字母** |
| **`StringUtils.isAlphaSpace()`** | **只包含字母和空格** |
| **`StringUtils.isAlphanumericSpace()`** | **只包含数字、字母和空格** |

```java
String state = "Virginia";
System.out.println("Is state number? " + StringUtils.isNumeric(state));
System.out.println("Is state alpha? " + StringUtils.isAlpha(state));
System.out.println("Is state alphanumeric? " + StringUtils.isAlphanumeric(state));
System.out.println("Is state alphaspace? " + StringUtils.isAlphaSpace(" "));
System.out.println("Is state alphaspace? " + StringUtils.isAlphaSpace("Virginia "));
```

**输出**

```
Is state number? false
Is state alpha? true
Is state alphanumeric? true
Is state alphaspace? true
Is state alphaspace? true
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **`StringUtils.isNumeric()` 只判断 string 每一位上是否为 0-9，不能判断负数** |
| **②** | **在代码中如果不判断用户输入，很可能抛出 `NumberFormatException` 或 `NullPointerException`；使用上面的方法可以对用户输入进行优雅的判断，不会抛出运行时异常，而是提示用户进行有效输入** |
| **③** | **判断用户姓名时，一般要剔除一些标点** —— 如 `Tim O'Reilly` 是规范姓名，剔除标点：<br>`String punctuation = ".-'";`<br>`StringUtils.replaceChars(xxx, punctuation, "");`<br>**然后再使用上面的 `isAlpha` 判断是否为字母** |

> [!warning] 易错点
> **`isNumeric` 不认负号和小数点** ⇒ `"-1"`、`"1.5"` 都是 `false`。**空串 `""` 在 Commons Lang 2.x 的 `isNumeric` 中返回 `true`**（边界行为，**原文未提及，不臆断；使用时务必自测**）。

### 2.12 测量一个 String 的出现频率

**问题**：需要测量一个 String 在一段文字中出现的频率。
**解决**：**`StringUtils.countMatches()`**。

```java
String str = "abcbabbac bac";
System.out.println(StringUtils.countMatches(str, "ba"));
```

**输出**

```
3
```

> [!note] 讨论①（性能建议）
> **如果字符串比较长，可以分割后循环使用该函数，效率比较高。比如搜索一个文件中字符出现的频率 —— 将整个文件全部读取进内存后再搜索，比一次读取一行再搜索效率低。**

### 2.13 解析格式化字符串

**问题**：需要解析一个 String，它里面包含了控制字符和一些分隔符，如 `(`, `[`, `)`, `]`, `,`, `.`。
**解决**：使用 `StringUtils` 中 `subString()` 方法的变体。

```java
String formatted = " 25 * (30,40) [50,60] | 30";
System.out.println(StringUtils.substringBeforeLast(formatted, "*"));
System.out.println(StringUtils.substringBetween(formatted, "(", ","));
System.out.println(StringUtils.substringAfterLast(formatted, "|"));
```

**输出**

```
 25      ← 第一个 25
30       ← 第二个 30
 30      ← 最后一个 30
```

**所有变体（5 个）**

```
StringUtils.substringBetween( )
StringUtils.substringAfter( )
StringUtils.substringAfterLast( )
StringUtils.substringBefore( )
StringUtils.substringBeforeLast( )
```

> [!note] 关键结论
> **`Before`/`After` 取第一次出现的位置；`BeforeLast`/`AfterLast` 取最后一次出现的位置**；`substringBetween` 取两个标记之间且**不包含标记本身**。

### 2.14 测量两个字符串的不同之处

**问题**：需要比较两个字符串并且打印它们的不同。
**解决**：使用 **`StringUtils.difference()`**、**`StringUtils.indexOfDifference()`** 和 **`StringUtils.getLevenshteinDistance()`**。

| 方法 | 作用 |
|---|---|
| **`difference()`** | **打印两个字符串不同之处** |
| **`indexOfDifference()`** | **不同之处的索引** |
| **`getLevenshteinDistance()`** | **返回"修改"距离** |

```java
System.out.println(StringUtils.difference("word", "world"));
System.out.println(StringUtils.indexOfDifference("word", "world"));
System.out.println(StringUtils.getLevenshteinDistance("word", "world"));
```

**输出**

```
ld
3
1
```

**讨论要点**

| # | 要点 |
|---|---|
| **①** | **`difference(xxx, xxx)` 返回第二个参数从不同的地方开始到结束**（`"word"` vs `"world"` ⇒ 返回 **`"ld"`**） |
| **②** | **`indexOfDifference(xxx, xxx)` 返回第二个参数与第一个参数开始不同之处的索引。** 比如 `ABC` 和 `ABE`，不同之处是 `E`，那么返回 **`2`** |
| **③** | **`getLevenshteinDistance()` 返回两个字符串插入、删除、替换的字符个数** —— 如 `"Remember"` 和 `"Alamo"` 的结果是 **`8`**（**5 个字符串替换（前 5 个）+ 3 个插入（后 3 个）**） |

### 2.15 使用 Common Codec

**问题**：使用 **Soundex** 编码一个单词。
**解决**：（空）

> [!warning] 语料缺失
> **原文只有「问题」和「解决：」标题，正文为空**，未给出 Soundex 的用法与示例。
> 仅可确定主题：使用 **Commons-Codec** 的 **Soundex**（语音相似度编码）。可对照 [[Commons-HttpClient]] 开头提到的依赖：**Commons HttpClient 依赖 Commons-Codec**。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. `ReflectionToStringBuilder.toString(this)` 有什么限制？它的输出换不换行？嵌套对象会被展开吗？
> 2. 为什么示例里 `BigDecimal` 打印出 `293829292.930000007152557373046875`？正确的构造方式是什么？
> 3. `ToStringBuilder` 的四种 `ToStringStyle` 各自输出什么样？
> 4. `HashCodeBuilder` 构造函数的两个参数有什么要求？什么时候用 `reflectionHashCode`？为什么盲目用反射版有风险？
> 5. `isAssignableFrom` 与 `instanceof` 的区别？
> 6. `CompareToBuilder` 中 "最后 append 的先比较" 是什么意思？`reflectionCompare` 不能比较哪两类变量？
> 7. `compareTo()` 与 `equals()` 的一致性要求是什么？
> 8. `ArrayUtils.toString(arr, nullReplacement)` 的第二个参数做什么？原文的输出与传入值不一致处是什么？
> 9. `ArrayUtils.clone` 与数组自带 `clone()` 的唯一区别？`reverse` 是原地还是返回新数组？
> 10. `toPrimitive` 不传第二个参数会怎样？传了会怎样？
> 11. `indexOf` / `lastIndexOf` 的第三个参数 `startIndex` 超长时返回什么？
> 12. `ArrayUtils.toMap` 的输入类型？输出是否有序（对照示例）？
> 13. 为什么不用 `SimpleDateFormat`？替代方案是什么？`DateFormatUtils.ISO_DATETIME_TIME_ZONE_FORMAT` 输出什么格式？
> 14. `FastDateFormat.getInstance("yyyy-mm")` 有什么问题？正确写法是什么？
> 15. `DateUtils.round` 与 `DateUtils.truncate` 的区别？各举一个算例（1:31 P.M. / 1:15 P.M.；2014 年 3 月 vs 7 月）？`SEMI_MONTH` 做什么？
> 16. `Validate` 的三个常用方法？不符合条件抛什么异常？范围校验有哪两组方法（inclusive / exclusive）？
> 17. 为什么要在方法入口抛 `IllegalArgumentException` 而不是让 NPE 在深处爆发？
> 18. `StopWatch` 的三段式用法？
> 19. `StringUtils.isBlank` 对哪四类字符串返回 true？等价于哪段 JDK 代码？
> 20. `trimToNull` / `trimToEmpty` 各自行为？
> 21. `abbreviate(str, 10)` 保留几个字符 + 省略号？三参重载 `abbreviate(msg, offset, width)` 用来做什么？
> 22. `StringUtils.split` 与 `String.split` 的两点区别？为什么说 `String.split` 浪费资源？
> 23. `substringBetween` 返回的内容包不包括定位串？多个匹配时原文循环代码的 bug 是什么？
> 24. `trim` 与 `strip` 的区别？控制字符是 ASCII 多少？`StringUtils.trim` 相对 JDK `String.trim` 的优势？
> 25. `chomp` 能处理哪两种换行？重载 `chomp(str, xx)` 做什么？
> 26. `repeat` / `center` / `join` 各自作用？
> 27. `reverseDelimited` 的第二个参数是什么类型（char 还是 String）？
> 28. `WordUtils.wrap` 的四个参数？最后一个参数 `wrapLongWords` 的 true/false 区别？
> 29. 五个内容判断方法（`isNumeric`/`isAlpha`/`isAlphanumeric`/`isAlphaSpace`/`isAlphanumericSpace`）？`isNumeric` 能判断负数吗？
> 30. 判断姓名时剔除标点的写法？
> 31. `countMatches` 的性能建议（长文本怎么搜）？
> 32. 五个 substring 变体？`BeforeLast` / `AfterLast` 与 `Before` / `After` 的区别？
> 33. `difference` / `indexOfDifference` / `getLevenshteinDistance` 各自返回什么？`"word"` vs `"world"` 的三个结果？`"Remember"` vs `"Alamo"` 的编辑距离是多少、怎么算的？
> 34. 本文档缺失哪些编号（1.1-1.3、1.8、1.14、1.16、1.17、2.1）？哪个编号重复（两个 1.7）？哪个小节无编号（四舍五入 Date）？哪个小节内容为空（2.15）？

## 相关笔记

- [[Commons-HttpClient]]
- [[Commons-Xml]]
- **Commons-Codec**
- **Apache Commons**
- [[Java]]
- [[Java编码规范]]
- **JavaBean**
- **HashMap**
- **StringUtils**
- **ArrayUtils**
- **DateUtils**
- **Validate**
- **StopWatch**
- **WordUtils**
- **反射**
- [[Commons-Bean]]
- [[Commons-IO]]
