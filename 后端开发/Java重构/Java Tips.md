---
title: "Java Tips（Java 实战技巧集）"
source: "Java Tips.pdf"
author: ""
tags:
  - 后端开发
  - Java
  - 编程技巧
  - 最佳实践
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 124131
---

# Java Tips（Java 实战技巧集）

> [!abstract] 全文主线
> 这是一份**由若干本 Java 进阶书（Java 解惑 / Java 程序性能优化 / 编写高质量代码 等）摘出的「技巧卡片」合集**，不是体系化教材。语料为 docx 抽取的纯文本，**没有 `<<<PAGE n>>>` 页码标记、没有 `<<<H2|...>>>` 标题标记**，因此本笔记的「页码」一律以**原文分节符 + 条目序号**定位（原文用 `====循环====`、`====异常====`、`====类====`、`====类库====`、`====数组和集合====`、`====枚举====`、`====JVM调优====` 七个 `=` 号包围的分节符切分大类）。
>
> 主线：**「语法层陷阱 → 字符串与编码 → 循环与数值 → 异常 → 类与对象 → 类库（反射/序列化/泛型/注解）→ 集合 → 枚举 → JVM 与内存」**。
>
> 每一条 tip 的内部逻辑统一为：**问题场景 → 反例（错误写法/错误输出） → 正例 → 原理 → 适用范围/例外/踩坑**。复习时请按这条链自测，而不是背结论。
>
> 三大高频考点：①**整数溢出、浮点精度、三元表达式类型提升、复合赋值窄化**这类「语言规范级」陷阱；②**String 常量池 / substring 内存泄露 / 拼接性能**；③**JVM 内存模型与 GC 参数调优**（`-Xmx/-Xms/-Xmn/-Xss/-XX:` 系列，含大量真实 GC 日志与堆快照数值）。

> [!tip] 如何使用本笔记
> 1. 每一节都是独立卡片，可任意顺序复习。
> 2. 看到 `> [!question]` 先合上笔记自答，答不出再看。
> 3. 带「原文编号」的标题（如 `15、NaN`、`3.1.3`、`5.4.1`）保留原书编号，便于回查原 PDF。
> 4. 原文为 OCR/手工整理稿，存在**笔误与编号错乱**（例如 `5.2.3` 出现两次、`3.4.5` 排在 `3.4.4` 之前），本笔记一律**照抄原编号并显式标注矛盾**，不做"修正"。

---

## 目录概览

| 篇 | 主题 | 覆盖条目 |
|---|---|---|
| 一 | 语法基础与**字符串** | 奇数判断、位运算、冗余对象、布尔运算、小数运算、长整形、四舍五入、随机种子、条件表达式、复合赋值、String 直接量、字符连接、字符串优化、char 数组、注释编译错误、字符串构造器、replaceAll、平台相关文件、StringBuffer 构造器、拼接方法选型、UTF 编码、编码详解、中文排序、脚本语言、package-info、断言 |
| 二 | 循环与数值 | 自增陷阱、循环打印 int、无限循环、NaN、包装类型、整形池 |
| 三 | **异常处理** | finally、异常封装、异常链、受检查异常、fillInStackTrace、finally 返回值、Throwable 栈信息、异常只为异常服务、try-catch 编译规则、慎用异常、递归初始化、构造器异常、域和流、绕过受检查异常 |
| 四 | 类与对象 | 变长方法、方法重载、静态导入、常量类、初始化顺序、构造代码块、**内部类**、clone/浅拷贝、序列化拷贝、instanceof、BigXxx、hashCode、日期、域隐藏、静态方法、包私有性、**反射**构造内部类 |
| 五 | 类库（反射 / 序列化 / **泛型** / 注解） | Class 类、getDeclaredXxx、Accessible、forName、动态代理、装饰模式、缓冲、可序列化单例、serialVersionUID、final 与序列化、writeObject/readObject、泛型擦除、泛型数组、`List<T>/List<?>/List<Object>` |
| 六 | 数组与**集合** | 变长数组、arrayCopy、最值算法、asList 陷阱、subList 视图、遍历方式选择、LinkedList、集合运算、HashMap 内存、非稳定排序 |
| 七 | 枚举与注解 | 枚举常量、构造函数描述、switch 空指针、valueOf 校验、枚举工厂方法、64 个枚举项限制、枚举+注解、@Override 版本差异 |
| 八 | **JVM** 与内存管理 | 内存泄露/溢出、内存模型、分配参数、GC 算法与收集器、调优案例、JVM 参数、实战调优、四种引用、对象生命周期、静态变量、多进程合并 |

---

# 第一部分 语法基础与字符串（原文开篇 ~ 「循环」分节前）

> [!abstract] 本篇主线
> 第一部分解决两类问题：**（A）语言规范层面的"看起来对其实错"**——取模判奇偶、整数溢出、浮点精度、三元表达式类型提升、复合赋值隐式窄化；**（B）字符串使用效率与正确性**——常量池、substring 内存泄露、拼接方式选型、replaceAll 正则陷阱、字符集显式化。
>
> 记忆锚点：**"能编译不等于对，能跑通不等于跨平台"**。

## 1. 奇数判断

> [!note] 核心考点
> 用 `i % 2 == 1` 判断奇数在**负数**上失效；正确写法是 `i % 2 != 0`，追求性能用 `(i & 1) != 0`。

**问题场景**：写一个 `isOdd(int i)`，看似最直觉的写法是"除以 2 余 1 即为奇数"。

**反例**：

```java
// 错误的判断方法：负数的情况无法判断（i = -3 时 -3 % 2 == -1，返回 false，但 -3 是奇数）
public static boolean isOddWrong(int i) {
	return i % 2 == 1;
}
```

**正例**：

```java
// 正确的判断方法：对 0 返回 false（原文注释写作 "fasle"，为原文笔误）
public static boolean isOddCorrect(int i) {
	return i % 2 !=0;
}

// 正确的判断方法，对0返回false，性能更高
public static boolean isOddCorrectTuning(int i) {
	return (i & 1) !=0; 
}
```

**原理**：Java 的 `%` 是**取余（remainder）而非数学取模**，结果符号与被除数一致，因此 `-3 % 2 = -1`。而 `& 1` 直接取**二进制最低位**，最低位为 1 即奇数，对负数同样成立（补码表示下 -3 的最低位是 1）。

| 写法 | i = 3 | i = -3 | i = 0 | 性能 |
|---|---|---|---|---|
| `i % 2 == 1` | true | **false（错）** | false | 一次除法 |
| `i % 2 != 0` | true | true | false | 一次除法 |
| `(i & 1) != 0` | true | true | false | 位与，最快 |

> [!warning] 易错点
> - 判断奇偶**永远不要**用 `== 1`，要用 `!= 0` 或位运算。
> - `(i & 1) != 0` 只对**整数**有效，不能用于 `BigInteger` 或浮点。
> - 位运算可读性差，非热路径（如每秒百万次调用）优先写 `i % 2 != 0`。

## 2. 位运算代替乘除法

> [!note] 核心考点
> 在所有运算中**位运算效率最高**；对整数的乘除 2 的幂，可用移位替换：

```java
a *= 2  <=>  a <<= 1
a /= 2  <=>  a >>= 1
```

**原理**：`<<` / `>>` 是单周期指令，整数乘法在 CPU 上需要更多周期；除以 2 用算术右移 `>>`（保留符号位）。

| 场景 | 等价写法 |
|---|---|
| `* 2` / `/ 2` | `<< 1` / `>> 1` |
| `* 4` / `/ 4` | `<< 2` / `>> 2` |
| `* 8` / `/ 8` | `<< 3` / `>> 3` |
| 判断奇偶 | `(a & 1) != 0` |
| 取模（`a % 8`，a 为正） | `a & 7` |

> [!warning] 易错点
> - **只能用于 2 的幂**，`a * 3` 不能移位代替。
> - **右移要用 `>>` 而不是 `>>>`**：`>>>` 是无符号右移，负数会变成巨大的正数（`-8 >>> 1 = 2147483644`）。
> - 现代 JIT（`-server` 模式）已经会**自动把常量乘除优化为移位**，手写移位的收益主要在**无法被 JIT 优化的分支**或**可读性优先的反面**——不要为了微优化牺牲可读性。
> - 移位位数超过类型位宽会被**取模**（`int` 只取低 5 位，`1 << 32` 等价于 `1 << 0`）。

## 3. 不要建立冗余对象

**问题场景**：变量的作用域过大，在根本用不到的分支上也被创建。

**反例**：

```java
public void f() {
    String errorMsg = "aaa";          // ← 只有 catch 里才用到，却在整个方法作用域声明
    try {
        ...
    } catch(Exception ex) {
        throw new MyException(e, errorMsg);
    }
}
```

**正例**：把 `errorMsg` 的声明**移进 catch 块**：

```java
public void f() {
    try {
        ...
    } catch(Exception ex) {
        String errorMsg = "aaa";      // ← 只在真正需要的分支上创建
        throw new MyException(e, errorMsg);
    }
}
```

**原理**：原文表述为"因为只有 catch 里面会用到 errorMsg，因此它的声明放到 catch 中才对"。作用是**缩小变量作用域**：既避免无谓的对象创建，也让代码读者立刻知道该变量只服务于异常路径。

> [!warning] 易错点
> - 这条优化对**字符串字面量**其实几乎没收益（`"aaa"` 在常量池中，方法执行到哪都会复用同一个对象）；**真正有收益的是 `new` 出来的对象**（如 `new ArrayList<>()`、`new byte[1024]`）。
> - 现代 JVM 的**逃逸分析 + 标量替换**也会消除部分冗余分配，但"变量声明贴近使用点"始终是代码质量原则（见 **JVM** 第八部分 JIT 编译参数）。

## 4. 布尔运算代替位运算

**问题场景**：多个条件需要做"与"判断时，用 `&` 还是 `&&`？

| 写法 | 语义 | 求值行为 |
|---|---|---|
| `a && b && "a".equals("java")` | **短路与**（条件与） | 当 `a` 为 false 时**直接返回 false**，后面的项不再运算 |
| `a & b & "a".equals("java")` | **非短路与**（布尔位运算） | **所有项都运算**之后才得到结果 false |

**正例（优先）**：`if (a && b && "a".equals("java"))`
**反例**：`if (a & b & "a".equals("java"))`

**原理**：
1. `&&` 会在某一项得出结果后直接得出总结果，**后面的项不再运算**（短路）；
2. `&` 用在 `boolean` 操作数上时是**非短路**的布尔与，会把后面所有项都算完。

> [!warning] 易错点 / 反直觉结论
> - 用 `&&` 不只是性能问题，更是**正确性**问题：短路常被用来做**空指针防护**，例如 `if (str != null && str.length() > 0)`——换成 `&` 就会 NPE。
> - 同理 `||` 是短路或，`|` 是非短路或。
> - **需要副作用时**（例如必须执行 `list.remove(x)` 并同时判断另一个条件），才考虑 `&`/`|`，但要写注释说明这是刻意为之。
> - 位运算 `&` 优先级低于 `==`，混用比较运算符时**必须加括号**。

## 5. 小数运算（浮点精度）

**问题场景**：`2.00 - 1.10` 期望 `0.9`，实际输出 `0.8999999999999999`。

**反例与现象**：

```java
System.out.println(2.00-1.10);   // 输出 0.8999999999999999
```

**原理（原文三条注释）**：
1. `1.1` **不能精确表示成一个 double**，因此它被表示为最接近它的值——并不是所有小数都可以用二进制浮点数精确表示；
2. 它使用的是**二进制浮点数的 double 运算**，浮点运算在范围很广的值域上提供了很好的近似，但**通常不能产生精确的结果**；
3. 二进制浮点**对货币计算不合适**，它不能将 10 的其他次负幂（`0.1、0.01、0.001…`）精确表示为一个有限长度的二进制小数。

**现象级缓解（治标不治本）**：

```java
// 通过格式化可以得到正确值，但是底层数据仍然错误
NumberFormat f = new DecimalFormat("#.##");
f.format(2.00-1.10);                       // 输出：0.9
System.out.printf("%.2f%n",(2.00-1.10));   // 输出：0.9
```

**正解（原文方案一：BigDecimal）**：

```java
/**
 * 解决方案一：BigDecimal
 * ①它可以通过 JDBC 和 SQL DECIMAL 交互
 * ②使用 BigDecimal(String) 构造器，而不是 BigDecimal(double)。后一个构造器将用
 *   它的参数的精确值来创建一个实例，例如 new BigDecimal(.1)，将返回
 *   0.1000000000000000055511151231257827021181583404541015625
 * ③上例正确的方式如下：
 *   new BigDecimal("2.00").subtract(new BigDecimal("1.10"))
 * 但这种方式不完美，可能产生性能问题
 */
System.out.println(new BigDecimal(.1));
System.out.println(new BigDecimal("2.00").subtract(new BigDecimal("1.10")));
```

> [!note] 关键结论（原文总结）
> **在需要精确答案的地方，避免使用 float 和 double；对于货币，使用 int、long 或 BigDecimal。**

| 方案 | 精度 | 性能 | 适用 |
|---|---|---|---|
| `double` / `float` | 近似，有误差 | 最快 | 科学计算、图形、统计 |
| `int` / `long`（以"分"为单位） | 精确 | 最快 | **货币（推荐）** |
| `BigDecimal(String)` | 精确 | 慢（对象分配多） | 货币、税率、需要 `setScale` 的场景 |
| `BigDecimal(double)` | **仍然不精确** | 慢 | **禁止使用** |

> [!warning] 易错点
> - **必须用 `new BigDecimal("0.1")`，绝不用 `new BigDecimal(0.1)`**——后者得到 `0.1000000000000000055511151231257827021181583404541015625`。
> - `DecimalFormat` / `printf` 只是**显示层四舍五入**，底层数据依然错误；继续参与运算会累积误差。
> - `BigDecimal` 的 `equals` 会**同时比较标度**（`1.0` 与 `1.00` 不相等），比较大小要用 `compareTo`。

> [!question] 自测
> 为什么 `2.00 - 1.10` 不等于 `0.9`？格式化输出成 `0.9` 之后，这个数就"正确"了吗？货币计算有哪两种正确姿势？

## 6. 长整形（整数溢出）

**问题场景**：求"一天有多少微秒 / 多少毫秒"，相除期望 1000，实际得 5。

**反例**：

```java
// 一天里的微秒数
final long MICROS_PER_DAY = 24*60*60*1000*1000;
// 一天里的毫秒数
final long MILLIS_PER_DAY = 24*60*60*1000;
System.out.println(MICROS_PER_DAY/MILLIS_PER_DAY);   // 结果是 5（期望 1000）
```

**原理（原文注释）**：
1. `MICROS_PER_DAY` 的计算**溢出了**：虽然最终结果适合放入 `long`，但**这个计算完全是以 int 运算来执行的**，并且**只有在运算完成后其结果才会被提升为 long**，而此时计算已经溢出；从 int 提升为 long **不会改变 int 原有值**，所以显示 5。
2. 为什么以 int 执行？因为乘积 `24*60*60*1000*1000` 中**所有数都是 int 字面量**。
3. 真实值 `86400000000` 超出 `Integer.MAX_VALUE`（2147483647），溢出后为 `500654080`；`500654080 / 86400000 = 5`。

**正例**：

```java
// 解决：使用 long 代替 int 每一个乘积的第一个因子
final long MICROS_PER_DAY = 24L*60*60*1000*1000;   // 输出：1000
final long MILLIS_PER_DAY = 24L*60*60*1000;
```

> [!note] 结论
> **当操作数字很大时，提防溢出；当拿不准时，使用 long 运算来执行整个计算。**

| 表达式 | 计算类型 | 结果 |
|---|---|---|
| `24*60*60*1000*1000` | int | 溢出 → 500654080 |
| `24L*60*60*1000*1000` | long | 86400000000 |
| `86400000000 / 86400000` | long | 1000 |

> [!warning] 易错点
> - **大数相乘一定先写 `L` 后缀**，且加在**第一个因子**上（`24L*60*60`），加在末尾（`24*60*60*1000*1000L`）时前面的 int 乘法已经溢出。
> - 时间计算优先用 `java.time`（`Duration.ofDays(1).toMillis()`）而不是手写常量。
> - `System.currentTimeMillis()` 返回 long；`int` 存时间戳会在 2038 年溢出。

## 7. 不要让四舍五入亏了一方

**问题场景**：银行对存款利息做四舍五入，看起来公平，长期统计却**系统性亏损**。

**Step 1｜普通四舍五入（`Math.round`）的行为**：

```java
Math.round(10.5);    // 输出 11
Math.round(-10.5);   // 输出 -10 而不是 -11（采用"正无穷方向"舍入规则）
```

**Step 2｜为什么银行亏（原文推演）**：

| 方向 | 尾数 | 银行的损益 |
|---|---|---|
| 四舍 | 0.000、0.001、0.002、0.003、0.004 | 舍弃=不用付款，每舍弃一个赚取 **0.000、0.001、0.002、0.003、0.004** |
| 五入 | 0.005、0.006、0.007、0.008、0.009 | 进位=多付款，每笔亏损 **0.005、0.004、0.003、0.002、0.001** |

```
对 10 笔存款而言采用四舍五入后获得的盈利是：
0.000+0.001+0.002+0.003+0.004-0.005-0.004-0.003-0.002-0.001 = -0.005
因此每 10 笔就损失 0.005 元，即每笔损失 0.0005 元。
```

**Step 3｜正解：银行家舍入（Banker's Rounding，`HALF_EVEN`）**：

```java
BigDecimal d = new BigDecimal(3232.25353);
d.setScale(2, RoundingMode.HALF_EVEN);
```

**原理**：`HALF_EVEN`（四舍六入五取偶）在恰好 `.5` 时向**最近的偶数**靠拢，使 5 的进位与舍去**各占一半**，长期统计上盈亏相抵，不系统性偏向任何一方。

| RoundingMode | 1.5 | 2.5 | -1.5 | 特点 |
|---|---|---|---|---|
| `HALF_UP`（普通四舍五入） | 2 | 3 | -2 | 常用，但 5 一律进位 → 偏向做大 |
| `HALF_EVEN`（银行家舍入） | 2 | 2（取偶） | -2 | **长期无偏** |
| `HALF_DOWN` | 1 | 2 | -1 | 5 一律舍去 |
| `UP` / `DOWN` | 远离零 / 趋向零 | | | 不做"半数"判断 |

> [!warning] 易错点
> - `Math.round` 采用**正无穷方向**舍入，`Math.round(-10.5) == -10`（不是 -11），与"四舍五入"直觉相反。
> - 原文此处文字有笔误："每舍弃一个数字**响应**赚取金额"应为"**相应**"；"亏损的数字**响应**是"同理。数值计算本身（-0.005）无误。
> - `BigDecimal(double)` 构造仍然不准（见 tip 5），金额字符串要用 `new BigDecimal("...`")`。

## 8. 不要随便设置随机种子

**问题场景**：随机数"每次运行都一样"，失去随机性。

**正例（默认种子）**：

```java
Random r = new Random();
for (int i=1 ; i<4 ; i++)
    System.out.println(r.nextInt());
// 循环中每个随机数不一样，并且每次（每次运行）也不一样。
```

**反例（固定种子）**：

```java
Random r = new Random(100);
for (int i=1 ; i<4 ; i++)
    System.out.println(r.nextInt());
// 在同一台机器上，虽然循环中每个随机数不一样，但每次（运行）都一样。比如每次都返回：
// -1193959466
// -1139614796
// 837415749
```

**原理（原文）**：
- 随机数的产生**取决于种子**，随机数与种子的关系：
  - **种子不同 → 产生的随机数不同**
  - **种子相同 → 即使实例不同，也产生相同随机数**
- `new Random()` 的默认种子是 `System.nanoTime()`，因此不同。
- `Math.random()` 就是通过 `new Random()` 生成，然后委托给 `nextDouble()`。

> [!note] 关键结论
> `Random` 是**伪随机**：给定种子，序列完全确定。**固定种子 = 可复现的序列**。

| 需求 | 做法 |
|---|---|
| 一般随机 | `new Random()` / `Math.random()` |
| 需要**复现**（测试、模拟、重放） | `new Random(固定种子)`，**故意**固定 |
| **安全**随机（令牌、Session、密钥） | `SecureRandom`，**绝不能**用 `Random` |

> [!warning] 易错点
> - 原文中的三个具体值 `-1193959466 / -1139614796 / 837415749` 是**在原文作者机器上、JDK 版本下**的结果，`Random(100)` 的实现若跨版本变化，值可能不同——**不要把它们当成跨版本常量背**。
> - `Random` 是线程安全的（`AtomicLong` 种子）但**高并发下 CAS 竞争严重**；多线程场景用 `ThreadLocalRandom`。
> - 安全场景用 `Random` 可被预测（48 位种子状态可暴力还原）→ 漏洞。

## 9. 条件表达式（三元运算符的类型提升）

**问题场景**：同样的 `char` 与 `int`，两个三元表达式输出完全不同。

**反例 / 现象**：

```java
char x = 'X';
int i = 0;
System.out.println(true ? x : 0);    // 输出 x（字符 X）
System.out.println(false ? i : x);   // 输出 88（'X' 的码点）
```

**原理：条件表达式返回类型的判定规则（JLS 三法则）**

| 规则 | 条件 | 返回类型 |
|---|---|---|
| **a** | 第二、第三操作数**类型相同** | 该类型 |
| **b** | 一个操作数是 `byte`/`short`/`char`（记为 T），另一个是 **int 类型的常量表达式**且其值可用 T 表示 | **T** |
| **c** | 其他情况 | 对操作数做**二进制数字提升**后的类型 |

- `true ? x : 0`：`x` 是 `char`，`0` 是 **int 常量** → 命中 **规则 b** → 返回类型 `char` → 打印字符 `X`。
- `false ? i : x`：`i` 是 **int 变量**（非常量）→ 命中 **规则 c** → `int` 与 `char` 提升为 `int` → 打印 `88`。

**正例**：

```java
// 解决：可使用 final int i = 0 修饰 i 变量，将 i 转变为一个常量表达式
// 最好在表达式中使用类型相同的操作数
```

**同类陷阱（字符串版）**：

```java
int i = 80;
String s  = String.valueOf(i < 100 ? 90 : 100);     // "90"
String s1 = String.valueOf(i < 100 ? 90 : 100.0);   // "90.0"
s1.equals(s);   // false
```

> 原理：`i<100` 为真时返回的 `90` 根据**规则 c** 被转换为浮点 `90.0`，因此二者不等。

> [!warning] 易错点
> - **三元表达式的两个分支类型必须一致**，否则会触发隐式提升，是 `equals` 比较失败、金额精度丢失的常见元凶。
> - `final int` 才是"常量表达式"，普通 `int` 变量不是——这是规则 b 与 c 的分水岭。
> - 自动拆箱场景下（`Integer` 与 `int` 混用）还会引入 **NPE** 风险。

> [!question] 自测
> `char x='X'; int i=0;` 下 `true?x:0` 与 `false?i:x` 各输出什么？为什么？如何让第二个也输出 `X`？

## 10. 复合赋值（隐式窄化转换）

**问题场景**：`short += long` 竟然不报错，但结果完全不对。

**反例**：

```java
short x = 0;
long i = 123456;
x += i;                 // 等价于 x = (short)(x + i)，但编译器帮你偷偷做了窄化
System.out.println(x);  // 输出 -7616，而不是期望的 123456
```

**原理（原文注释）**：
1. 复合赋值（`+=`、`-=`、`%=`、`<<=`、`&=` 等）表达式**自动将所执行计算的结果转型为其左侧变量的类型**：
   - 结果类型与变量一致 → 无影响；
   - 结果类型**比变量宽** → **隐式执行窄化转换**。
2. 因此 `x += i` **不产生任何编译错误**，只是打印时 `123456` 对 `short` 太大，**窄化转换将 int 高两位截取**（`123456 & 0xFFFF = 57920`，作为有符号 short 即 `-7616`）。
3. 而 `x = x + i` **无法通过编译**，必须显式转换：`x = (short)(x + i)`。

> [!note] 结论
> **确保不要发生隐式转换，即使用普通表达式代替复合赋值。**

| 写法 | 是否编译 | 结果 |
|---|---|---|
| `x += i`（short += long） | 编译通过 | -7616（静默错误！） |
| `x = x + i` | **编译失败** | —（编译期就拦住，安全） |
| `x = (short)(x+i)` | 编译通过 | -7616，但**显式表达了意图** |

> [!warning] 易错点
> - **复合赋值最大的危害是"静默截断"**：`byte`、`short` 做累加时结果悄悄变成负数，排查极难。
> - 对 `byte`/`short`/`char` **不要用 `+=`**，尤其是循环累加。
> - `x *= 1.5` 这种带浮点的复合赋值同样会窄化。

## 11. 推荐使用 String 直接量赋值

**问题场景**：`==` 比较字符串时结果出人意料。

```java
String str1 = "中国";
String str2 = "中国";
String str3 = new String("中国");
String str4 = str3.intern();
str1 == str2;   // true
str1 == str3;   // false
str1 == str4;   // true
```

**原理：字符串池（String Pool）创建机制**
> 创建一个字符串时，**首先检查池中是否有字面值相等的字符串**；如果有，**不再创建，直接返回池中对象引用**；若没有才创建并放入池中。

- `str1` 创建时池中没有 → 新建入池；`str2` 创建时 `"中国"` 已在池中 → 复用 → `str1 == str2` 为 true。
- `new String("中国")` **不检查字符串池**，直接在堆上新建对象（同时可能也会在池中放一份字面量）→ `str1 == str3` 为 false。
- `intern()` **会检查当前对象在对象池中是否有字面值相同的引用对象**，有则返回池中引用 → `str1 == str4` 为 true。

> [!note] 结论（原文）
> **建议使用直接量赋值，而不是 `new String()` 形式。**

> [!warning] 易错点
> - **字符串内容比较永远用 `equals`，不要用 `==`**——`==` 比的是引用。
> - `intern()` 在 JDK 6 会把字符串复制进永久代（PermGen，易 OOM）；JDK 7+ 字符串池移到**堆**中，`intern()` 只保存引用，且可被 GC。
> - 大量 `intern()` 会拖慢性能并占用哈希表，只在**确实有大量重复字符串且需要去重**时使用。

## 12. 字符连接（`'H'+'A'` 不是 "HA"）

**问题场景**：想打印 `HA`，却打印出 `137`。

```java
System.out.println('H'+'A');   // 输出 137，并不是 HA
```

**原理（原文）**：
1. `'H'` 和 `'A'` 不是字符串类型，而是 **char 字面量**；编译器在计算常量表达式 `'H'+'A'` 时，通过**拓宽原生类型转换**将两个 char 操作数**提升为 int** 再相加 → `'H'=72`、`'A'=65`，`72+65=137`。
2. **当且仅当 `+` 操作符的操作数中至少有一个是 String 类型时，才会执行字符串连接**；否则执行加法。

**正例（三种写法）**：

```java
System.out.println(""+'H'+'A');                 // 用空串强制走字符串连接
System.out.println(String.valueOf('H')+'A');    // 显式把第一个 char 转成 String
System.out.println(new StringBuffer().append('H').append('A'));  // 用 StringBuffer 的 append
```

> [!warning] 易错点
> - `"" + x` 能"救火"，但在**循环里**会产生大量 `StringBuilder`，见 tip 18 性能对比。
> - `char + char`、`char + int` 都会走**数值加法**；`char + String` 才走连接。
> - 与 tip 9（三元表达式提升）是同一类问题：**char 在运算中一律先提升为 int**。

## 13. 字符串优化处理（总纲）

> [!abstract] 本节主线
> **一个应用程序中，字符串对象或其等价对象（char 数组）在内存中占据了最大的空间**，因此需要提高字符串对象使用效率。
> 本节下辖 4 个子主题：**String 对象及其特点 → substring() 方法的内存泄露 → 3.1.3 字符串分割和查找 → StringBuffer 和 StringBuilder**。

### 13.1 String 对象及其特点

**1）String 对象的三个组成部分**（JDK 6 时代的实现）：`char` 数组、**偏移量（offset）**、**长度（count）**。

**2）JDK 对 String 的优化——三个特点**：

| 特点 | 说明 | 价值 |
|---|---|---|
| ① **不变性** | String 不可变 | 当一个对象是不变的，**可以被多个对象共享并且频繁访问时，可以省略同步和锁等待的时间** |
| ② **常量池** | 当两个 String 对象拥有相同值时，它们**只引用常量池中同一个拷贝** | 同一个字符串反复出现时，**大幅节省内存** |
| ③ （原文标注"有 3 个特点"但正文只展开① ②） | — | 原文缺失第三点，如实标注 |

> [!info] 建议复习原书图表：String 常量池内存示意图（本节内嵌 ASCII 图）
> 核心结论：**`str1`/`str2` 两个引用指向池中同一个 `"abc"` 实例，而 `new String("abc")` 会另外开辟一块堆内存**，但 `str3` 所指向的**常量池实体与 str1、str2 完全一样**——这就是 `str1 == str3.intern()` 为 true 的原因。

```
                   内存空间                        常量池
Str1 ------------>  |------------|
                           | str实例    |                       ------
Str2-------------> |------------|                       | abc |
                                                                 -----
str3----------->      str实例
```

```java
String str1 = "abc";
String str2 = "abc";
String str3 = new String("abc");
str1 == str2;              // true
str1 == str3;              // false
str1 == str3.intern();     // true
```

### 13.2 subString() 方法的内存泄露（JDK 6 经典 bug）

**问题场景**：从一个 10 万字符的大字符串里截取 5 个字符，放进 List 循环 1000 次 → **OutOfMemoryError**。

**原理：JDK 6 `substring` 共享 char 数组**

```java
public String subString(int beginIndex, int endIndex) {
    if (beingIndex < 0)
        throw new ...
    ...
    return ((beginIndex == 0) && (endIndex == value.length)) ? this
                : new String(value, beginIndex, subLen);
}
```

```java
// 包作用域构造函数：目的是高效快速地共享 String 内的 char 数组对象
String(int offset, int count, char[] value) {
    this.value = value;      // ← 直接复用原数组，没有拷贝！
    this.offset = offset;
    this.count = count;
}
```

> 后果：**如果截取的字符串很小、但原始字符串很大，那么截取的字符串包含了原始字符串的所有内容**，仅仅通过偏移量和长度决定自己的实际取值，并占据了相应的空间——**虽然提高了速度，但浪费了大量内存**。

```
                          char[] xxx
        |----------->int count
        |                 int offset------------------|
x-----|             String object                     |-------->a b c d e f
        |                                                       |
        |            char[] xxx-----------------|
        |---------->int count
        |               int offset
        |               String object
```

**复现代码（原文）**：

```java
// 以 -Xmx2m -Xms2m -XX:+PrintGC 运行
List<String> handler = new ArrayList<String>();
for (int i=0 ; i<1000 ; i++) {
    /**
        该类的 getSubString 方法直接返回 str.substring(begin, end)
        注：如果将 HugeStr h = new HugeStr() 放到循环外不会报错
    **/
    HugeStr h = new HugeStr();
    /*
        看似只返回含 5 个字符的字符串，应该不占太多内存，实际上
        由于 subString 的内部机制，内存仍然占用的是整个 String，所以泄露
    */
    handler.add(h.getsubString(1, 5));
}
```

**修复方案（原文给出两条）**：

```java
// 方案 A（JDK 6 时代的 workaround）：加空串，强制生成真正的子字符串
x = x.substring(x, y) + "";

// 方案 B：用 new String(...) 包一层 —— 原文推荐
static class ImprovedHugeStr {
    private String str = new String(new char[100000]);
    
    public String getSubString(int begin, int end) {
        // 截取字符串并重新生成；如果直接返回 str.substring(begin, end)，循环多次后会内存溢出
        return new String(str.subString(begin, end));
    }
}
```

**原理**：`ImprovedHugeStr` 不会内存溢出，是因为**它没有使用存在内存泄露的 String 构造函数，而是重新生成 String 对象**，使得 `substring()` 返回的、有泄露问题的 String **失去所有强引用，从而被垃圾回收器回收**；`new String(...)` 会在堆中**真正创建一个新的数组**，原字符数组没被引用后被 GC 回收。

> [!note] 关键结论（原文第 3 点）
> **JDK 1.7 之后该 bug 已经修改**——JDK 7u6 起 `substring` 改为**拷贝字符数组**（不再共享 `value`），因此不再泄露。

> [!warning] 易错点
> - 这是**版本相关**结论：JDK 6 必须 workaround，**JDK 7u6+ 不需要**（且 `new String(substring)` 反而多一次拷贝）。
> - 原文代码里 `subString` 的大小写与 Java 标准 API `substring`（小写 s）不一致，属原文笔误；真实 API 是 `String.substring(int, int)`。
> - 相似问题也存在于 JDK 6 的 `String` 构造、`Arrays.copyOfRange` 之外的**所有共享底层数组的视图**（如 `ByteBuffer.slice()`、`subList`，见第六部分）。

### 13.3 3.1.3 字符串分割和查找（性能专题）

> [!note] 核心考点（原文 4 条，性能由低到高）

**① `public String[] split(String regex)`** —— **split 是支持正则的，但性能不好**。

**② 更高效的 `StringTokenizer`**：

```java
public StringTokenizer(String str, String delim)   // delim 是分隔符
StringTokenizer st = new StringTokenizer(orgStrm, ";");
for (int i=0 ; i<10000 ; i++) {
    while (st.hasMoreTokens()) {
        st.nextToken();          // 得到下一个分隔符字符串
    }
    st = new StringTokenizer(orgStr, ";");
}
```

**③ 更高效的分割方式：`indexOf()` + `subString()` 自己实现**

> **`subString()` 使用"空间换时间"的方式，非常高效，只要处理好内存溢出。**

```java
String temp = orgStr;
for (int i=0 ; i<10000 ; i++) {
    while (true) {
        String splitStr = null;
        int j = tmp.indexOf(';');       // 原文笔误：应为 temp.indexOf(';')
        if (j<0)
            break;
        splitStr = tmp.subString(0, j);
        temp = temp.subString(j+1);     // 同样应为 temp.substring(j+1)
    }
    temp = orgStr;
}
```

**④ 高效率的 `charAt()` 方法**

```java
public char charAt(int index);
// ① 它和 indexOf() 一样高效
// ② 判断字符串的开始/结束是否等于某个字符串，一般用 startsWith/endsWith，但效率太低
//    比如判断 str 是否以 "abc" 开始和结束，使用单纯 charAt() 方法：
if (orgStr.charAt(0) == 'a' && orgStr.charAt(1) == 'b' && orgStr.charAt(2) == 'c')   // 开头
if (orgStr.charAt(len-1) == 'a' && orgStr.charAt(len-2) == 'b' && orgStr.charAt(len-3) == 'c') // 结尾
```

| 方法 | 机制 | 性能 |
|---|---|---|
| `split(regex)` | 每次编译正则 + 生成数组 | **最慢** |
| `StringTokenizer` | 逐 token 扫描，无正则 | 中 |
| `indexOf + substring` 手写 | 纯数组扫描 | **快**（注意 substring 内存） |
| `charAt` 定点比较 | O(1) 数组访问 | **最快**（用于前缀/后缀判断） |

> [!warning] 易错点
> - 原文样例代码中 `tmp` 与 `temp` **混用**（`int j = tmp.indexOf(';')` 后又 `temp.subString(0, j)`），是原文笔误，实际实现应统一为 `temp`。
> - **`startsWith`/`endsWith` 在绝大多数业务场景下足够快**，用 `charAt` 手写只在热路径（百万次/秒）才有意义，且要**先判长度**否则 `charAt(1)` 越界。
> - 频繁用同一正则 `split` 时，缓存 `Pattern.compile(regex)` 可显著降低开销。

### 13.4 StringBuffer 和 StringBuilder

**前提**：由于 String 对象**不可变**，对字符串做修改操作（连接、替换）时 String 总是**生成新的对象**，所以性能较差。

#### 13.4.1 String 常量累加操作

```java
String result = "String"+"and"+"String"+"append";
```

- 理论上会依次生成 `"Stringand"` → `"StringandString"` → `"StringandStringappend"` 对象；
- 但**实测：各循环 5 万次，前者耗时 0ms，StringBuilder 版耗时 15ms**——`StringBuilder` 反而更慢！

**原因（反编译证据）**：

```java
// 反编译 String 常量累加，只得到一行代码：
String s = "StringandStringappend";
// 而使用 StringBuffer 的代码反编译后与源代码一致，可见编译器并没有优化
```

> **对于常量字符串累加，Java 在编译时就做了充分优化**——编译时便能确定取值的字符串操作，在编译时就计算完毕，运行时并没有想象中那样大量的 String 实例。

#### 13.4.2 String 变量的累加操作

```java
String str1 = "String";
String str2 = "and";
String str3 = "String";
String str4 = "append";
String result = str1+str2+str3+str4;
```

- 同样 5 万次对比，**和使用 StringBuilder 的性能几乎一样**。
- 反编译结果：

```java
String s = (new StringBuffer(String.valueOf(str1))).append(str2).append(str3).append(str4).toString();
```

> [!note] 关键结论（原文注）
> **Java 在编译时就会对字符串处理进行一定优化，因此一些看起来很慢的代码实际并不慢。**

#### 13.4.3 构建超大 String 对象

> 虽然编译器会对 String 累加做优化，**但仍建议使用 StringBuffer / StringBuilder，而不是依靠编译器**——因为有时候编译器虽然会让然（原文笔误，应为"仍然"）使用 StringBuilder 等对象优化，但**优化不够精确，导致效率仍然低**。

#### 13.4.4 StringBuilder 和 StringBuffer 的选择

| 类 | 共同点 | 差异 |
|---|---|---|
| `StringBuilder` | 都实现了 `AbstractStringBuilder` 抽象类，拥有几乎相同的对外接口 | **无同步**，单线程最快 |
| `StringBuffer` | 同上 | **做了同步**（方法 `synchronized`），线程安全但慢 |

#### 13.4.5 容量参数

> 无论是 StringBuffer 还是 StringBuilder，初始化时都可设置容量参数。**默认不指定时是 16 字节**；追加时容量不够需扩容，扩容过程是：**将原有容量大小翻倍 → 以新容量申请内存 → 建立新的 char 数组 → 将原数组内容复制到新数组**。
> 因此对大对象的扩容会涉及**大量内存复制操作**。**能够预先评估 StringBuilder 的大小，能够有效节省内存，从而提高性能。**

```java
// 正例：预设容量，避免多次翻倍扩容 + 数组拷贝
StringBuilder sb = new StringBuilder(estimatedSize);
```

> [!warning] 易错点
> - 常量累加（编译期可确定）**不要用** StringBuilder，javac 已经常量折叠，手写反而慢 15ms/5万次。
> - **循环内**累加必须用 StringBuilder（编译器每次循环都可能 `new StringBuilder`）。
> - 默认容量 16 → 追加长字符串时会经历 16→32→64→… 多次 `Arrays.copyOf`，**预估容量是性价比最高的优化**。
> - `StringBuffer` 的同步是**方法级 `synchronized`**，在单线程下是纯浪费；只在确实跨线程共享可变缓冲时用。

## 14. 7、char 数组（打印与拼接的特殊处理）

> [!note] 核心考点
> **char 数组是"被类库特殊照顾"的类型**：`println` / `String.valueOf` / `StringBuffer.append` 都有 **char[] 重载版本**，会打印数组内容而不是 `[C@xxx`。

**现象一**：

```java
String letters = "ABC";
char[] numbers = {'1','2','3'};
System.out.println(numbers);   // 输出：123，而不是对象引用 [C@525483cd
```

> 原因：尽管 char 是整数类型，但**许多类库对其进行特殊处理**（因为 char 通常表示字符而不是整数）；`println` 的 `char[]` 重载会打印数组所包含的所有字符，`String.valueOf` 和 `StringBuffer.append` 的 `char[]` 重载行为类似。

**现象二（拼接时"失效"）**：

```java
System.out.println(letters+numbers);   // 输出：ABC[C@525483cd，而不是 ABC123
```

**原理**：
1. 使用 `+` 操作符时，**先对两个操作数执行字符串转换**；对于 `char[]`，使用的是 **`Object.toString()`**，所以产生 `[C@525483cd`。
2. 解决：调用字符串连接之前，**显式将一个数组转换成字符串**：

```java
letters + String.valueOf(numbers);     // 正确：ABC123
```

> [!warning] 易错点（原文强调）
> 这种调用**依赖于数组引用的"编译器类型"**。如果定义为：
> ```java
> object[] numbers = {'1','2','3'};    // 原文笔误：应为 Object[]
> ```
> 那么 `System.out.println(numbers)` 或 `String.valueOf(numbers)` **都输出 `[C@525483cd`**，因为这两个方法调用的是 **Object 的重载版本，而不是 char[] 的**。
>
> **重载是在编译期按静态类型解析的**——声明类型决定调用哪个重载，与运行时实际类型无关。

## 15. 8、注释引起编译错误（Unicode 转义在注释中也生效）

**问题场景**：一段看起来只是注释的文字，导致整个类无法编译。

**反例一**：

```java
/**
 * ...
 * from F:\TestRoot\apps\units\t
 *    ...
 */
public class Test8 {
	public static void main(String[] args) {
		;
	}
}
```

**原理**：
1. 这段程序**在注释行发生编译错误**，因为字符串里有 `\u`——`\u` 表示一个 **Unicode 转义字符，即使在注释中也生效**；而 `\u` 后面没有紧跟四个十六进制数字，因此这个 Unicode 转义**是非法的**，所以报错。
2. **没有理由在 javadoc 中使用 Unicode 转义字符**。
3. **确保 `\u` 不出现在一个不合法的 Unicode 字符上，即使注释也如此**——用机器生成的代码要特别注意。
4. **只有在向程序中插入用其他任何方式都不能表示的字符时，才使用 Unicode 字符。**

**反例二（`\u000A` 换行符）**：

```java
public class Test8 {
	public static void main(String[] args) {
		// Note: \u000A is ...
		System.out.println(1);
	}
}
```

> 原因：**`\u000A` 是换行符，编译器在丢弃注释之前就先将其转换**，等价于：
> ```java
> // Note:
> 	is...        // ← 跑到注释外，语法非法
> ```
> 因此无法编译。

> [!warning] 易错点
> - **Unicode 转义的处理发生在词法分析最前端**，优先级高于注释、甚至高于语法结构——这是 Java 语言规范里很"坑"的一条。
> - Windows 路径写进注释（`F:\units\t`）是经典触发场景；**注释里的反斜杠要写成 `\\` 或改用 `/`**。
> - 生成代码（代码生成器、模板引擎）输出注释时尤其要注意转义。

## 16. 9、字符串构造器（字符集必须显式指定）

```java
// ① 获取系统字符集，即 JRE 默认字符集
System.out.println(System.getProperty("file.encoding"));
// JDK1.5 后
System.out.println(java.nio.charset.Charset.defaultCharset());

// ② byte[] 数组转换为 String 应该显式指定字符集：
String str = new String(bytes, "UTF-8");   // 正例
String str = new String(bytes);            // 反例
```

> 反例的危害：**程序运行在** **不同 OS 的机器上时，可能由于字符集不同报错（乱码）。**

> [!warning] 易错点
> - 凡 `getBytes()` / `new String(byte[])`，**一律带字符集参数**（或用 `StandardCharsets.UTF_8`，避免 `UnsupportedEncodingException` 受检查异常）。
> - `file.encoding` 是**系统属性**，可被 `-Dfile.encoding=...` 改变；JDK 18+ 默认 `UTF-8`，但老版本 JDK 在中文 Windows 上默认是 GBK。
> - 见 **IO** 与本部分 tip 21「编码问题详解」。

## 17. replaceAll（正则陷阱）

**问题场景一：把类名中的 `.` 换成 `/`**

```java
System.out.println(Test8.class.getName().replaceAll(".", "/")+".class");
// 输出：/////////////////////.class，而不是期望的 com/java/puzzle/Test8
```

**原因**：**`replaceAll` 使用正则表达式，而 `.` 在正则中代表"所有字符"**，因此所有字符都被替换成 `/`。

**正解（两种）**：

```java
// ① 转义：正则里写 "\\."，Java 字符串里反斜杠自身也要转义
System.out.println(Test8.class.getName().replaceAll("\\.", "/")+".class");

// ② JDK1.5 提供新方法：Pattern.quote(".")
System.out.println(Test8.class.getName().replaceAll(Pattern.quote("."), "/")+".class");
// quote 接受一个字符串为参数，可以添加必需的转义字符，返回一个正则字符串，
// 该字符串将精确匹配输入的字符串
```

**问题场景二：`$` 的正则含义**

```java
public class StringUtils {
    public static String remove(String source, String sub) {
        return source.replaceAll(sub, "");       // ← 反例：把入参当正则
    }
}
StringUtils.remove("好是好", "好");    // 输出：是（碰巧正确）
StringUtils.remove("$是$", "$");       // 输出：$是$（错误！没删掉）
```

> 原因：第一次传入 `"好"`，是一个全匹配查找替换，处理正确；第二次传入 `"$"`，**`$` 在正则中表示"字符串的结束位置"**，所以 `"$是$".replaceAll("$","")` 只是**在字符串结尾加上了空字符串**。

**正解**：**使用 `replace()` 方法**（字面量替换，不支持正则）。

> [!note] 对比表

| 方法 | 是否正则 | 典型坑 |
|---|---|---|
| `replace(char, char)` / `replace(CharSequence, CharSequence)` | **否**（字面量） | 无 |
| `replaceAll(String regex, String replacement)` | **是**（两个参数都按正则/替换语法解释） | `.`、`$`、`\` 全都有特殊含义 |
| `replaceFirst(String regex, String replacement)` | **是** | 同 replaceAll |

> [!warning] 易错点
> - **`replaceAll` 的第二个参数也是"替换字符串"，`\` 和 `$` 在其中有特殊含义**（`$1` 反向引用、`\` 转义），不是普通字符串！
> - 只做字面量替换时**永远用 `replace`**，性能也更好。
> - `Matcher.quoteReplacement(String)` 用于把替换串里的 `$`/`\` 变成字面量（见下一条）。

## 18. 11、平台相关文件性（File.separator 与 replaceAll 的组合雷）

**问题场景**：为了让路径跨平台，把 `.` 替换成 `File.separator`，结果在 Windows 上抛异常。

**反例**：

```java
System.out.println(Test9.class.getName().replaceAll("\\.", File.separator)+".class");
```

> 上一条（tip 17，原文称"10 中"）直接用 `"/"` 而不是 `File.separator`，**不具有平台无关性**：`com/java/puzzle/Test8.class` 在 UNIX 上是正确路径，**在 Windows 下却不是**。改用 `File.separator` 后，Windows 上会报错：

```
Exception in thread "main" java.lang.StringIndexOutOfBoundsException: String index out of range: 1
	at java.lang.String.charAt(String.java:686)
	at java.util.regex.Matcher.appendReplacement(Matcher.java:703)
	at java.util.regex.Matcher.replaceAll(Matcher.java:813)
	at java.lang.String.replaceAll(String.java:2189)
	at com.java.puzzle.Test8.main(Test8.java:15)
```

**原因**：
- Windows 上 `File.separator` 是 `"\"`；
- **`replaceAll` 的第二个参数不是一个普通字符串，而是一个"替代字符串"**，其中出现的 `\` 会**把紧跟其后的字符转义**，导致被按字面含义处理 → 报错。

**正解（两种）**：

```java
// 方案 1：用 Matcher.quoteReplacement 转义替换串
System.out.println(Test8.class.getName().replaceAll(Pattern.quote("."), Matcher.quoteReplacement(File.separator))+".class");
// 输出：com\java\puzzle\Test8.class

// 方案 2（通用，JDK1.5 以上）：使用 replace 代替 replaceAll
```

> [!warning] 易错点
> - **报错信息要认得**：`StringIndexOutOfBoundsException` + `Matcher.appendReplacement` 堆栈 = 替换串里的 `\` 或 `$` 未转义。
> - 处理路径**优先用 `java.nio.file.Path` / `Paths.get()`**，别手工替换分隔符。
> - 原文标题编号从 9、10 跳到 11（"平台相关文件性"，应为"平台相关性"），此处保留原编号 `11、`。

## 19. StringBuffer 构造器（`new StringBuffer('M')` 的坑）

```java
public static void main(String[] args) {
	StringBuffer sb = new StringBuffer('M');
	sb.append("1");
	sb.append("2");
	sb.append("3");
	System.out.println(sb);   // 输出：123，而不是期待的 M123
}
```

**原因**：
- **`StringBuffer` 根本没有以 char 作为参数的构造器**，只有一个**接收 int 作为缓冲区初始容量**的构造器；
- 上例中编译器会使用 **int 构造器**，把 `'M'` 转换为 int 数值 **77**，即 `new StringBuffer('M')` 返回的是一个**具有初始容量 77 的空字符串缓冲区**。

> [!note] 结论
> `new StringBuffer('M')` ≠ 内容为 "M" 的缓冲区，而是 **capacity = 77 的空缓冲区**。要放字符必须 `new StringBuffer("M")` 或 `append('M')`。

> [!warning] 易错点
> - char → int 的**隐式拓宽转换**让这个错误**编译通过、运行静默出错**。
> - 同类陷阱：`new StringBuilder('a')`、`new ArrayList(10)`（这个倒是对的，参数是容量）。
> - 校验方式：`sb.capacity()` 会是 77。

## 20. 正确使用 String、StringBuffer、StringBuilder

**1）三者关系**：`CharSequence` 接口有三个与字符串相关的实现类：**String、StringBuffer、StringBuilder**。

**2）行为差异对比**：

```java
// A：StringBuffer
StringBuffer sb = new StringBuffer("a");
sb.append("b");

// B：String
String s = "a";
s = s + "b";
```

| 维度 | `String s = "a"; s = s+"b";` | `StringBuffer sb = new StringBuffer("a"); sb.append("b");` |
|---|---|---|
| 结果 | `ab` | `ab` |
| 引用地址 | **变了**（s 指向新对象 "ab"） | **不变** |
| 原对象 "a" | **仍在，未改变** | 内部 char 数组被改写 |
| 本质 | 变量 s 改为指向新引用地址 | **引用地址虽不可变，但值在变** |

> [!note] 结论
> **`String` 是"引用变、对象不变"；`StringBuffer/StringBuilder` 是"引用不变、值变"。**

> [!warning] 易错点
> - 把 `String` 当**可变对象**传进方法指望被改（`void f(String s){ s += "x"; }`）是**无效**的——Java 只有值传递，改的是副本引用。
> - 作为参数需要"出参"效果时，用 `StringBuilder` 或返回新 String。

## 21. 自由选择字符串拼接方法（性能对比）

> [!note] 核心结论
> 字符串有三种拼接方法：`+`、`concat`、`StringBuilder` 的 append。
> **性能对比：`append` > `concat` > `+`**

**① `+` 拼接为什么慢**：

> 编译器对字符串的加号进行优化，虽然会使用 StringBuilder 的 append 追加，但实际优化代码如下：
> ```java
> str = new StringBuilder(str).append("c").toString();
> ```
> 它与（手动）append 方法不同：**一是每次循环都会创建一个 StringBuilder 对象，二是每次执行完毕都要调用 toString 方法转换为字符串**，所以耗时。

**② `concat` 为什么居中**：

```java
public String concat(String str) {
    int otherLen = str.length();
    if (otherLen == 0) {
        return this;
    }
    char buf[] = new char[count + otherLen];
    getChars(0, count, buf, 0);
    str.getChars(0, otherLen, buf, count);
    return new String(0, count + otherLen, buf);
}
```

> 虽然看上去是**拷贝字符数组，在内存中进行原子操作，速度快**，但 **`return` 语句中会创建一个 String 对象**，这就是 concat 慢下来的原因。

**③ `append` 为什么最快**：

> 整个 append **都是在做字符数组处理，没有新建任何对象**，所以速度快。只有在多次 append 调用结束后、要使用 String 时，才调用 StringBuilder 的 `toString` 生成一个 String 对象。

| 拼接法 | 中间对象 | 适用场景 |
|---|---|---|
| `+` | 每次 `new StringBuilder` + `toString` | 编译期常量（会被常量折叠）、非循环的一次性拼接 |
| `concat` | 一次 `new char[]` + 一次 `new String` | 两个字符串一次性拼接，且只读场景 |
| `append` | 仅扩容时才分配 | **循环拼接、大量拼接（首选）** |

> [!warning] 易错点
> - `+` 在**循环里**是 O(n²) 级别的性能杀手（每次都新建 StringBuilder 并 toString）。
> - `concat` 传入 `null` 会 **NPE**（`str.length()`）；`append(null)` 会写 "null" 字符串。
> - `concat` 传入空串 `""` 时**直接返回 this**（源码第一行判断），所以 `s.concat("")` 没有开销。

## 22. 强烈建议使用 UTF 编码

**1）Java 程序涉及的两部分编码**：

| 编码对象 | 说明 |
|---|---|
| **java 源文件编码**（`.java`） | 是**操作系统默认的编码**；在 IDE 中根据设置而定 |
| **class 文件编码**（`.class`） | 是 **UTF-8 编码的 UNICODE 文件**，任何操作系统都一样，只要是 class 文件就是 unicode 格式。**utf 是 unicode 的存储和传输格式，使用 utf 编码就标志着字符集使用的是 unicode** |

**2）典型乱码场景**：

```java
String str = "字节";
byte[] b = str.getBytes("UTF-8");
System.out.println(new String(b));
```

> `getBytes("UTF-8")` 根据指定字符集（utf-8）提取出字节数组，然后程序通过 `new String(byte[])` 重新生成一个字符串。**这个构造函数通过操作系统默认的字符集编码指定的 byte 数组**构造新 String：如果操作系统是 UTF-8 编码，输出正确，否则乱码。

**3）正解：编解码使用同一种字符集**

```java
byte[] b = str.getBytes("GB2312");
System.out.println(new String(b, "GB2312"));
// 这样也不会乱码，即使操作系统默认编码是 UTF-8
```

> [!note] 结论
> **只需要保证 `getBytes()` 时和 `new String()` 时使用一样的编码就不会出错，不管操作系统默认编码是什么。**

> [!warning] 易错点
> - `getBytes()` 与 `new String(byte[])` **无参版本全用平台默认编码**，是跨平台乱码的头号原因。
> - 统一用 `StandardCharsets.UTF_8`（JDK7+），避免字符串拼写错误与受检查异常。
> - 源文件编码要与 `javac -encoding` 一致，否则**编译期**就乱码。

## 23. 编码问题详解

> [!abstract] 本节主线
> 三个必须记住的事实 + 两个必须注意的时刻 + 一个"负负得正"的误区澄清。

**Java 与 Unicode**：
1. **Java 的 class 文件采用 utf8 的编码方式，JVM 运行时采用 utf16**；
2. **Java 的字符串是 unicode 编码的**；
3. 总之，**Java 采用了 unicode 字符集，使之易于国际化**。

### 23.1 时刻一：从外部资源读取数据

```java
// 正例：使用外部资源采用的字符集来读取外部数据
InputStream is = new FileInputStream("res/input2.data");
InputStreamReader streamReader = new InputStreamReader(is, "GB18030");
// 正是由于为外部资源指定了正确的编码，当它转成 char 数组时才能正确地进行解码（GB18030 -> unicode）
char[] chars = new char[is.available()];
streamReader.read(chars, 0, is.available());
```

```java
// 反例（常见写法）：不指定字符集
InputStream is = new FileInputStream("res/input2.data");
InputStreamReader streamReader = new InputStreamReader(is);
```

> 这时 `InputStreamReader` 采用什么编码？**不是 Unicode，而是 JVM 的默认字符集**。这个默认字符集**在虚拟机启动时决定**，通常根据**语言环境和底层操作系统的 charset** 来确定，可通过以下方式得到：
> ```java
> Charset.defaultCharset();
> ```
> 为什么这样设计？因为我们从外部资源读取数据，而**外部资源的编码方式通常跟操作系统所使用的字符集一样**，所以采用默认方式是可以理解的。

> [!warning] 踩坑（原文实例）
> 通过 IDE（原文写作 "Ideas"）创建的文件是 **utf-8 编码**的，但用 **JVM 默认编码**去读它 → **乱码**。要得到一个"JVM 默认编码"的文件，**手工创建一个 txt 文件**试试（Windows 记事本默认 ANSI/GBK）。

### 23.2 时刻二：字符串和字节数组的相互转换

```java
"string".getBytes();
// 等价于：
"string".getBytes(Charset.defaultCharset());
// 也就是说它根据 JVM 的默认编码（而不是你可能以为的 unicode）把字符串转换成字节数组
```

```java
new String("string".getBytes());
// 同样使用平台的默认字符集解码字节数组（这里的"解码"指从一种字符集到 unicode）
```

### 23.3 `new String(input.getBytes("ISO-8859-1"), "GB18030")` 到底在干嘛？

> [!question] 自测
> 有人说这行代码是"把 input 字符串从 ISO-8859-1 编码方式转换成 GB18030 编码方式"。对吗？

**原文澄清**：如果这种说法正确，那么又如何解释"Java 字符串都采用 unicode 编码"？

**真相**：
1. 我们**本应该用 GB18030 的编码来读取数据并解码成字符串**，但结果却采用了 **ISO-8859-1** 的编码，导致生成了一个**错误的字符串**；
2. 要恢复，就要**先把字符串恢复成原始字节数组，然后通过正确的编码 GB18030 再次解码成字符串**（即把以 GB18030 编码的数据转成 unicode 的字符串）；
3. **注意：字符串永远都是 unicode 编码的。**

**为什么这样能恢复？**
> 编码转换**并不是"负负得正"那么简单**。这里之所以可以正确地转换回来，是因为 **ISO-8859-1 是单字节编码**，所以**每个字节被按照原样转换为 String**——也就是说，虽然这是一次错误的转换，但**编码没有改变**，所以我们仍然有机会把编码转换回来。

> [!warning] 易错点
> - **只有单字节编码（ISO-8859-1）才能这样"救回"**；换成 UTF-8 再解回来会彻底损坏（多字节序列被拆解）。
> - 这是遗留系统（如老 Tomcat 默认 ISO-8859-1 解析 GET 参数）的权宜之计，**不是正常做法**——正常做法是**从入口就配置正确编码**。
> - `String` 在内存中**永远是 unicode（UTF-16）**，所谓"字符串是 GBK 的"其实是**字节**是 GBK 的。

## 24. 对字符串排序持一种宽容的心态

**问题**：**Java 中中文排序是通过字符的 Unicode 编码比较的，因此有可能排序错误**（Unicode 码点顺序 ≠ 拼音顺序）。

**正例**：

```java
String[] str = {"张三(Z)","李四(L)","王五(W)"};
Comparator c = Collator.getInstance(Locale.CHINA);
Arrays.sort(str, c);   // 保证按拼音排序
```

**例外**：**有些汉字也没法完全保证**；对于这种情况可以使用开源项目 **pinyin4j**，**把汉字转换为拼音后再排序**。

> [!warning] 易错点
> - 必须用 `Collator.getInstance(Locale.CHINA)`，直接用 `String.compareTo` 是码点序。
> - `Collator` 比较**较慢**（涉及规则表），大数据量排序要先转成 key（`CollationKey`）再比。
> - 多音字、生僻字仍可能不准 → 业务强依赖排序时上 pinyin4j。

## 25. 易变业务使用脚本语言编写

**1）脚本语言的三大特点**：

| 特点 | 说明 |
|---|---|
| ① **灵活** | 脚本语言一般是**动态类型**，可以不用声明变量类型而直接使用，也可以**在运行期改变类型** |
| ② **便捷** | 脚本语言是**解释型语言**，不需要编译成二进制代码，也不像 Java 一样生成字节码；它依靠**解释器执行**，因此**运行期间可以不停止应用更改代码** |
| ③ **简单** | — |

**2）应用场景**：假设一个业务**不仅参数变化，而且算法也在不断变化**。如果把算法写在类中，算法一改就要经常重启；使用脚本语言则可以**简化这个过程**。

**3）JDK 6 起正式支持脚本语言（JSR-223 / javax.script）**：它提出规范，**只要符合该规范的语言都可以在 java 平台上运行（JDK 对 js 默认支持）**。

**JS 脚本（定义在 `d:/model.js`）**：

```javascript
function formula(var1, var2) {
   return var1+var2*factor;
}
```

**Java 调用代码**：

```java
// 获得一个 javascript 执行引擎
ScriptEngine engine = new ScriptEngineManager().getEngineByName("javascript");
// 建立上下文变量
Bindings bind = engine.createBindings();
bind.put("factor", 1);
// 绑定上下文，作用域是当前引擎范围
engine.setBindings(bind, ScriptContext.ENGINE_SCOPE);
// 执行 js 代码
engine.eval(new FileReader("d:/model.js"));
// 或者将脚本写入代码
// engine.eval("function formula(var1, var2) { return var1+var2*factor;}");
// 是否可调用
if (engine instanceof Invocable) {
    Invocable in = (Invocable)engine;
    // 执行 js 函数
    Double result = (Double)in.invokeFunction("formula", 1, 2);
    System.out.println(result.intValue());
}
```

> [!warning] 易错点 / 安全
> - **JDK 6~14 内置 Nashorn/Rhino 引擎；JDK 15 起 Nashorn 被移除**，需自行引入依赖。
> - 执行外部脚本 = **代码注入风险**，脚本文件必须来自可信源并做签名/权限控制（`ScriptEngine` 可配 `AccessControlContext`）。
> - 脚本**每次执行都要解析**，热路径要缓存 `CompiledScript`。
> - 规则引擎场景优先考虑 Drools / Aviator / QLExpress，而不是裸 JS。

## 26. 使用 package-info 类为包服务

**1）什么是 package-info 类**：Java 中有一个**特殊的类 `package-info`，它是专门为包服务的**。

| 特性 | 说明 |
|---|---|
| ① 不能随便创建 | 一般 IDE 会禁止创建该类，因为 **Java 变量定义规范不允许有 `-`**；在 eclipse 中创建包时会提示是否创建该类，如果选择不创建，**可以用记事本写一个再复制进去** |
| ② 服务对象特别 | 它用来**记录和描述本包信息** |
| ③ 不能有实现代码 | 即在 `package-info.java` 中**不能使用 `public class package-info{}` 声明类**；另外，它**不可继承、没有接口、没有类间关系**（组合、聚合等） |

**2）package-info 类的三个作用**：

**① 声明友好类和包内访问常量**：一个包里有很多内部访问的类或常量时，可统一放到该类中，便于管理，**减少友好类到处游走的情况**：

```java
class PkgClass {
	public void f() {}
}

class PkgConst {
	static final String PACKAGE_INFO = "info";
}
```

**② 为在包上标注注解提供便利**：

```java
@PkgAnnotation
package com.sjw.test;
```

**③ 提供包的整体注释说明**：将注释写在该类中，**通过 javadoc 生成文档时，会把这些说明作为包文档首页**。

**3）`package-info.java` 创建时的初始内容**：

```java
package com.sjw.test;
```

> [!tip] 复习建议
> 记住"包级注解只能标在 package-info.java 上"这一点即可——`@Deprecated`、`@NonNullApi`（Spring）、`@ParametersAreNonnullByDefault` 都是靠它做到"整个包生效"。

## 27. 断言绝对不是鸡肋

**1）基本形式**：

```java
assert <布尔表达式>;
assert <布尔表达式> : <错误信息>;
// 当布尔表达式为假时，抛出 AssertionError 错误，并附带错误信息
```

**2）assert 的两个特点**：

| 特点 | 说明 |
|---|---|
| ① **默认不启用** | 断言是为**调试程序**服务的，Java 默认不启用；要启用需**在编译时加上 `javac -source`，在执行时加入 `java -ea`** |
| ② 抛出的是 Error | 断言失败后 JVM 会抛出一个 **`AssertionError`，它继承自 `Error`**，代表**一个不可恢复的错误，开发者必须关注并解决** |

**3）两种不能使用 assert 的情况**（assert ≠ `if...else`）：

**① 在对外公开的方法中**：
> 断言使用**防御式编程**，其核心特点是：所有外部因素（输入参数、环境变量、上下文）等都是"**邪恶的**"，为了抵制它们需要用断言在程序处处检查，不满足条件就不执行程序。**但它不能放在公开方法中**，否则**客户端调用会经常错误**。

**② 在执行逻辑代码的情况下**：

```java
assert list.remove(element) : "删除元素失败";   // ← 反例：remove 有副作用！
```

> 因为**断言是可选的**，开发中可以让它运行、生产时不运行，因此**在 assert 的布尔表达式中不能执行逻辑代码**。

**4）可以使用断言的三种场景**：

| 场景 | 例子 |
|---|---|
| ① **私有方法**放置 assert 作为输入参数的校验 | 因为私有方法的调用者是自己，加 assert 可以更好预防自己犯错 |
| ② **流程控制中不可到达的区域** | `assert false : "程序执行到这里就是错误的"` |
| ③ **建立探针** | 程序中定义两个变量，分别代表不同业务含义，但两者有固定关系（如 `var1 = var2*2`），可在程序中设置断言检查该关系；**如果不满足，表明程序已经出现业务异常，业务也没必要运行下去** |

```java
public void doSome() {
    int i = 9;
    while (i > 7) {
        ...
    }
    assert false : "程序执行到这里就是错误的";
}
```

> [!warning] 易错点
> - **公开方法的参数校验用 `if` + 抛异常（`IllegalArgumentException` / `Objects.requireNonNull`），不用 assert**——assert 默认关闭，线上等于没校验。
> - **assert 的布尔表达式里不能有副作用**（`list.remove()`、`i++`），因为 `-da` 时这段代码根本不执行。
> - `-ea` / `-da` 可按包/类粒度开启：`-ea:com.foo... -da:com.foo.Bar`。
> - 原文"编译时加上 `javac -source`"表述含糊，**实际生效的是运行时 `java -ea`**（`-source` 是指定源码版本），此处按原文照录并提示。

---

# 第二部分 循环与数值（原文分节符「============================循环===========================」）

> [!abstract] 本篇主线
> 六条全部围绕**"数值边界"**：`count++` 的返回值语义、int 上溢导致的无限循环、浮点无穷大与 NaN 的自反性、包装类型的 `==` 语义、Integer 缓存池（-128~127）。
>
> 记忆锚点：**"int 会绕回、double 有 ∞ 和 NaN、包装类要用 equals"**。

## 28. 警惕自增的陷阱

**问题场景**：

```java
for (int i=0 ; i<10 ; i++)
    count = count++;
// 得到的结果 count 不是 10，而是 0
```

**原理**：**`count++` 是一个表达式，有返回值，返回值是 count 自加前的值**。Java 对自加的处理是：**首先把 count 的值（注意是值，不是引用）拷贝到一个临时变量区，然后对 count 加 1，最后返回临时变量区的值**。

**第一次循环的四个步骤**：

| 步骤 | 动作 | count 的值 |
|---|---|---|
| 步骤 1 | JVM 把 count 值（0）拷贝到临时区 | 0 |
| 步骤 2 | count 值加 1 | **1** |
| 步骤 3 | 返回临时变量区的值（**0，没有被修改过**） | 1 |
| 步骤 4 | 返回值赋给 count，**count 被重置为 0** | **0** |

**正例**：

```java
count++;          // 正解：不要写 count = count++
// 或
count = ++count;  // 前置自增返回加 1 后的值（但不推荐这种写法）
```

> [!warning] 易错点
> - `i = i++` 是**经典自杀式赋值**，在循环里永远不变。
> - 前置 `++i` 与后置 `i++` 的**返回值**不同，但对变量本身的副作用相同。
> - 在 `volatile` 字段或多线程下这类表达式**不是原子操作**，还有可见性问题（见 **并发**）。

## 29. 循环打印 int（int 上溢绕回）

```java
public class Test10 {
	public static void main(String[] args) {
		final int END = Integer.MAX_VALUE;
		final int START = END-100;
		int count = 0;
		for (int i=START ; i<=END ; i++)
			count++;
		System.out.println(count);
	}
}
```

> [!note] 现象
> 该程序的结果是 **for 无限循环**，而不是打印期望的 101。

**原理**：
1. 这个循环会在**循环索引 `i` 小于或等于 `Integer.MAX_VALUE`** 时持续运行，但是**所有的 int 变量都是小于或等于 `Integer.MAX_VALUE` 的**（因为它被定义为所有 int 数值中的最大值）；
2. 当 `i` 到达 `Integer.MAX_VALUE` 并且再次执行增量操作时，**它就又绕回到 `Integer.MIN_VALUE`**；
3. **注：`END` 和 `START` 必须声明为 `final` 类型才会出现无限循环**（否则 `i <= END` 中的变量读取可能不会被常量折叠，但语义上仍然因为溢出而无限循环——原文特别强调 final 版本）。

**正例**：

```java
// 如果需要的循环会迭代到 int 数值的边界附近，最好使用 long 变量作为循环索引
for (long i = START ; i <= END ; i++)   // 这样就可以打印出期望的 101
```

> [!note] 结论
> **无论何时使用 int，都要意识到其边界问题产生的下溢或上溢。**

> [!warning] 易错点
> - `Integer.MAX_VALUE + 1 == Integer.MIN_VALUE`（补码绕回），比较 `i <= MAX_VALUE` **永远为真**。
> - 循环索引用 `long`；或用 `while (true) { ...; if (i == END) break; i++; }`。
> - `i + 1 > i` 在 `i == Integer.MAX_VALUE` 时为 **false**。

## 30. 无限循环（浮点无穷大）

> [!question] 题目（原文）
> 1. 通过将 `start` 赋值为 `Integer.MAX_VALUE-1`，把下面的循环修改为无限循环：
>    ```java
>    for (int i=start ; i<=start+1 ; i++) {}
>    ```
> 2. 如何让下面的循环变为无限循环（否则它会立即终止）？
>    ```java
>    while (i == i+1) {}
>    ```

**答案**：

```java
double i = Double.POSITIVE_INFINITY;   // 或 double i = 1.0/0.0;
while (i == i+1) {
    System.out.println(".");
}
```

**原理**：
1. **`i` 被设置为无穷大，一个无穷大的数加 1 仍然等于无穷大**，因此该循环变为无限循环；
2. **可以用一个 double 或 float 数值表示无穷大**；
3. 也可以将 `i` 设为一个**足够大的浮点数**，如 `double i = 1.0e40`：在二进制浮点数运算时，**将一个很小的浮点数加到一个很大的浮点数上，将不会改变大浮点数的值**（因为二进制浮点数只是对实际算术的一种近似——在现实世界会改变），所以上述例子也可以成为无限循环。

| 写法 | 值 | 说明 |
|---|---|---|
| `Double.POSITIVE_INFINITY` | +∞ | 正无穷 |
| `Double.NEGATIVE_INFINITY` | -∞ | 负无穷 |
| `1.0/0.0` | +∞ | 浮点除零**不抛异常**（整数除零才抛 `ArithmeticException`） |
| `1.0e40` | 有限但极大 | `1.0e40 + 1 == 1.0e40`（精度不足，+1 被吞掉） |

> [!warning] 易错点
> - **`int / 0` 抛 `ArithmeticException`，`double / 0.0` 得到 Infinity**——这是两类完全不同的行为。
> - `x == x + 1` 对 **int** 永远为 false（除非溢出绕回），对**大 double/∞** 可以为 true。
> - `while (i <= i + 1)`、`while (i != i)` 都是同类陷阱。

## 31. 15、NaN（Not a Number 的自反性）

```java
double i = Double.NaN;             // 或 double i = 0.0/0.0;
while (i != i) {
	System.out.println("aaa");      // 无限循环
}
```

> [!note] 三条规则
> 1. **使下面的循环变为无限循环**的方法：将 `i` 声明为 `double i = Double.NaN` 或 `double i = 0.0/0.0`，**因为 NaN 不等于任何浮点数，包括它自己**；
> 2. **任何浮点数，只要它的一个或多个操作数为 NaN，那么其结果还是 NaN**，因此下面的代码**输出 false**：
>    ```java
>    double i = 0.0/0.0;
>    System.out.println(i - i == 0);   // false
>    ```
> 3. **float 也有 NaN，同样适用上述规则**。

| 表达式 | 结果 |
|---|---|
| `Double.NaN != Double.NaN` | **true** |
| `Double.NaN == Double.NaN` | false |
| `0.0/0.0` | NaN |
| `1.0/0.0` | Infinity |
| `NaN - NaN` | NaN |
| `Math.sqrt(-1)` | NaN |

> [!warning] 易错点
> - **判断 NaN 必须用 `Double.isNaN(x)` / `Float.isNaN(x)`，不能用 `x == Double.NaN`**（永远 false）。
> - 排序/比较时 NaN 会污染结果（`Math.min/max`、`Comparator` 行为诡异），`Double.compare` 把 NaN 视为**最大**。
> - `Double.NaN` 放进 `HashSet`/`HashMap` 作为 key 时行为依赖具体比较逻辑，需谨慎。

## 32. 包装类型（`==` 与比较运算符的语义分裂）

> [!note] 三条规则（原文）
> 1. 当**两个操作数都是包装数据类型**时，**数值比较操作符和判断比较操作符的行为存在根本的差异**：
>    - **数值比较操作符（`>`、`<`、`>=`、`<=`）执行的是值比较**，是根据包装类型的 `intValue()`（其他包装类型用 `doubleValue()`、`floatValue()` 等）返回值进行比较的；
>    - **判断操作符（`==`、`!=`）执行的是引用比较**。
> 2. 当**一个操作数是基本类型、另一个是包装类型**时，**包装类型会被拆包**，在它们上面使用的操作符都基于**基本类型**。
> 3. **对于包装类型的比较，直接使用其 `compareTo` 方法**。

```java
public static void main(String[] args) {
	int i = 0;
	int j = 0;		
	// true && true && false  →  返回 false
	System.out.println(i <= j && j <= i && i != j);
	Integer ipack = new Integer(0);
	Integer jpack = new Integer(0);
	// true && true && true   →  返回 true（前两个是值比较，第三个是引用比较！）
	System.out.println(ipack <= jpack && jpack <= ipack && ipack != jpack);
	// 返回 false（两个不同对象，引用不同）
	System.out.println(ipack == jpack);
	// 返回 true（一个基本类型一个包装类型 → 拆包后按基本类型比）
	System.out.println(ipack == 0);
}
```

| 表达式 | 比较类型 | 结果 |
|---|---|---|
| `i != j`（都是 int） | 值 | false |
| `ipack != jpack`（都是 Integer） | **引用** | **true** |
| `ipack <= jpack` | 值（intValue） | true |
| `ipack == jpack` | **引用** | **false** |
| `ipack == 0` | 拆包 → 值 | true |

> [!warning] 易错点
> - `Integer a = 127; Integer b = 127; a == b` → **true**（缓存池）；换成 128 → **false**。见下一条。
> - **包装类型与基本类型混用会触发自动拆箱，`null` 时抛 NPE**（`Integer x = null; x == 0` → NPE）。
> - `new Integer(...)` 已废弃（JDK 9+ `@Deprecated`），用 `Integer.valueOf`。

## 33. 优先使用整形池（IntegerCache）

**问题场景**：

```java
int ii = 127;
Integer i = new Integer(ii);      // 通过 new 产生两个 Integer 对象
Integer j = new Integer(ii);
i == j;                            // ?
i = ii;                            // 自动装箱
j = ii;
i == j;                            // ?
i = Integer.valueOf(ii);
j = Integer.valueOf(ii);
i == j;                            // ?
```

**实测结果（输入 127、128、555）**：

| 输入值 | `new` 比较 | 装箱比较 | `valueOf` 比较 |
|---|---|---|---|
| **127** | false | **true** | **true** |
| **128** | false | false | false |
| **555** | false | false | false |

**原理**：
1. **对于 `new` 产生的 Integer 对象，肯定是两个对象，地址不相同，因此都返回 false**；
2. **装箱生成的对象：装箱的动作实际上是通过 `valueOf` 实现的**，也就是说后面两个算法一致。`Integer.valueOf` 的实现代码是：

```java
public static Integer valueOf(int i) {
    final int offset = 128;
    if (i >= -128 && i <= 127) {          // 必须缓存
        return IntegerCache.cache[i+offset];
    }
    return new Integer(i);
}
```

3. 因此 **-128 到 127 之间的 Integer 对象直接从缓存获得**；`cache` 是 `IntegerCache` 内部类的一个静态数组，它在**初始化时加载**。对于这个范围内的数字，获得的都是同一个对象，地址肯定相同，因此比较返回 true。

> [!note] 结论（原文第 3、4 点）
> - JDK 使用了**整形池**的原理，整形池**不仅仅提高了系统性能，同时也节约了内存空间**；
> - **比较对象时使用 `equals` 方法，而不是 `==`**；
> - **使用包装类的 `valueOf` 生成包装类实例，明显提高空间和时间性能**（原文写作"保证类"，为笔误，应为"包装类"）。

| 包装类 | 缓存范围 | 备注 |
|---|---|---|
| `Integer` | **-128 ~ 127** | `-XX:AutoBoxCacheMax=<n>` 可上调上界 |
| `Byte` | 全部（-128~127） | 全缓存 |
| `Short` | -128 ~ 127 | |
| `Long` | -128 ~ 127 | |
| `Character` | 0 ~ 127（`\u0000`~`\u007F`） | |
| `Boolean` | `TRUE`/`FALSE` 两个常量 | |
| `Float` / `Double` | **无缓存** | 每次 `new` |

> [!warning] 易错点
> - **缓存范围以外的 `==` 全部 false**，这是"本地跑对、线上跑错"的经典案例（测试用 127、生产用 1000）。
> - 用 `Integer.parseInt` 返回的是 **int**，不进缓存；`Integer.valueOf(String)` 走缓存。
> - 集合去重/比较 `Integer` 必须用 `equals` 或先转 `intValue()`。

> [!question] 自测
> `Integer a=127, b=127; a==b` ? `Integer c=128, d=128; c==d` ? 为什么？缓存范围可调吗？

---

# 第三部分 异常处理（原文分节符「======================异常==================」）

> [!abstract] 本篇主线
> 异常部分回答四个问题：**（A）异常该怎么包装和传递**（封装 → 异常链 → 受检查/非受检查的取舍）；**（B）finally 的语义边界**（不要用 return、System.exit 会跳过 finally）；**（C）异常的性能代价**（fillInStackTrace、循环内外）；**（D）异常不能当业务分支用**。
>
> 记忆锚点：**"异常只为异常服务；封装后抛出；finally 里不放 return"**。

## 34. finally（两个反直觉结论）

### 34.1 finally 中的 return 会覆盖 try 的返回值

```java
public static void main(String[] args) {
	System.out.println(decision());      // 输出 false
}

static boolean decision() {
	try {
		return true;
	} finally {
		return false;                    // ← finally 的 return 覆盖了 try 的 return
	}
}
```

> [!note] 原理与规则
> 1. **try-finally 语句块中，finally 语句块总是在控制权离开 try 语句块时执行**；
> 2. **每一个 finally 语句块都应该正常结束**，除非抛出不受检查的异常。**千万不要用 `return`、`break`、`continue` 或 `throw` 来退出 finally 块**，**不要允许受检查的异常传播到 finally 语句块之外**。

### 34.2 `System.exit()` 会让 finally 根本不执行

```java
try {
	System.out.println("Hello");
	System.exit(0);			
} finally {
	System.out.println("Good bye");     // 不会执行
}
```

> **输出 `Hello`，而不是 `Hello Good bye`。**

**原理**：
1. **不论 try 语句块的执行是正常结束还是意外结束，finally 语句块确实都会执行**；但在这个代码中，**try 语句块根本没有结束其执行**——`System.exit` **将停止当前线程和所有其他当场线程**，**finally 子句并不能给线程继续执行的特殊权限**。
2. 如果要运行 finally 中的代码（比如清理脚本），**可使用 `Runtime.getRuntime().addShutdownHook(Thread t)` 的方式**。

| 场景 | finally 是否执行 |
|---|---|
| try 正常结束 | 执行 |
| try 抛异常 | 执行 |
| try 中 `return` | 执行（在 return 之前） |
| try 中 `System.exit(0)` | **不执行** |
| JVM 崩溃 / `Runtime.halt()` | **不执行** |
| 守护线程被 JVM 终止 | **不执行** |

> [!warning] 易错点
> - 想在 `System.exit` 后仍执行清理 → 用 **ShutdownHook**，不要指望 finally。
> - `System.exit` 会触发所有已注册的 ShutdownHook，但 **`Runtime.halt()` 不会**。

## 35. 提倡封装异常

**1）为什么要封装**：由于 **Java 提供的异常都比较低级，只有开发人员能看懂**；要想**终端用户也能看懂异常，就要进行异常封装**。

**2）异常封装的三个优点**：

### ① 提供系统友好性

> 异常的阅读者可以分为两类：**开发人员（需要异常堆栈信息）** 和 **用户（需要了解异常的具体业务原因）**。

```java
public static void doStuff() throws MyBusinessException {
    try {
        InputStream is = new FileInputStream(".,");
    } catch(FileNotFoundException ex) {
        e.printStack();                       // 原文笔误：应为 ex.printStackTrace()
        throw new MyBusinessException(e);     // 抛出业务异常
    }    
}
```

### ② 提高系统可维护性

**反例**：

```java
public static void doStuff() {
    try {
        ...
    } catch(Exception e) {
        e.printStack();      // 写一个 catch 处理所有异常：堆栈只有开发能看懂
    }
}
```

**正例（对异常分类，并封装输出）**：

```java
public static void doStuff() {
    try {
        ...
    } catch(FileNotFoundException e) {
        log.info("文件未找到, 使用默认配置文件...");
    } catch(SecurityException e) {
        log.error("无访问权限, 可能原因是...");
        e.printStack();
    }
}
// 这样维护人员看到异常就有了初步判断，不需要深入代码层分析
```

### ③ 解决 Java 异常机制自身的缺陷（一次只能抛一个异常）

> Java 中的异常**一次只能抛出一个**：如果 `doStuff` 方法有两个逻辑代码片段，第一个片段抛出异常，则第二个逻辑代码**就不再执行了**，也就无法抛出第二个异常。怎么才能一次抛出两个（或多个）异常？**使用自行封装异常解决**：

```java
class MyException extends Exception {
    // 容纳所有异常
    private List<Throwable> causes = new ArrayList<Throwable>();
    // 构造函数，传递一个异常列表
    public MyException(List<? extends Throwable> _causes) {
        causes.addAll(_causes);
    }
    
    public List<Throwable> getExceptinon() {
        return cause;      // 原文笔误：字段名/方法名不一致（causes vs cause）
    }
}
```

**调用方式**：

```java
public static void doStuff() {
    List<Throwable> list = new ArrayList<Throwable>();
    // 第一个逻辑片段
    try {
        ...
    } catch(Exception e) {
        list.add(e);
    } 
    // 第二个逻辑片段
    try {
        ...
    } catch(Exception e) {
        list.add(e);
    }
    if (list.size() > 0)
        throw new MyException(list);
}
```

> [!note] 关键说明
> **`MyException` 只是一个异常容器，容纳多个异常，本身不代表任何异常含义。**
> 典型场景：**Web 注册时，`register` 需要对各个 Field 进行校验并注册**（例如用户不重名、密码符合规则等），**一次进行校验，返回所有异常**。

> [!warning] 易错点
> - 原文代码 `getExceptinon()` 返回 `cause`，而字段叫 `causes`——**原文笔误，照录**。
> - 现代 Java（7+）有更好的方案：**`try-with-resources` 的 suppressed 异常**、**`Throwable.addSuppressed()`**，或校验框架（Bean Validation / Hibernate Validator）直接返回错误列表。
> - 不要用 `catch(Exception e){}` 空吞异常——至少 `log`。

## 36. 采用异常链传递异常

**1）为什么还要传递**：异常的处理应该采用**责任链模式**，**仅仅封装异常是不够的，还需要传递异常**。因为 J2EE 三层结构中，如果持久层与数据库交互时出现异常，**直接将持久层异常抛弃**，那么逻辑层根本不知道发生了什么，展现层也就无法为用户提供友好的处理结果，**只能告诉用户"出错了"**。

**2）正确做法：先封装，再传递**

| 步骤 | 动作 |
|---|---|
| ① | 把持久层抛出的 `FileNotFoundException` **封装为 `MyException`**（包含业务含义的异常） |
| ② | 抛出到逻辑层，**逻辑层根据异常代码（或自定义异常类型）确定后续处理逻辑**，然后抛出到展现层 |
| ③ | **展现层自行决定要展现什么**：如果是管理员则可以展现低层级的异常，如果是普通用户则展示封装后的异常 |

**3）异常链的写法**：

```java
try {
    ...
} catch(Exception e) {
    throw new IOException(e);      // 把 cause 传进构造器 → 形成异常链
}
// 捕获 Exception 异常，转换为 IOException 异常并抛出，
// 调用者通过 getCause() 即可获得 Exception 异常，就可以方便查找产生异常的原因
```

> [!note] 结论（原文第 4 点）
> **异常需要封装和传递：在系统开发时，不要"吞噬"异常，也不要"赤裸裸"抛出异常。封装后抛出，或者通过异常链传递。**

> [!warning] 易错点
> - **务必把 cause 传进新异常的构造器**（`new MyException(msg, e)`），否则**丢失根因**，排查时只剩栈顶。
> - `initCause()` 可在构造后补设（只能调一次）。
> - 打印时 `printStackTrace()` 会打印 `Caused by:` 链；日志框架（logback/log4j2）默认会输出整链。

## 37. 受检查异常「尽可能」转化为非受检查异常

> [!note] "尽可能"的含义（原文第 1 点）
> **不需要把所有受检查异常转化为非受检查异常；受检查异常合理存在时，不需要转换。**

**2）受检查异常的三个不足**：

**① 使接口声明脆弱**

```java
interface User {
    public void changePassword() throws MySecurityException;
}
```

> 假如后期 `User` 实现者增多，有的还需要抛出 `RejectChangeException`，就需要**修改 `changePassword()` 接口增加抛出 `RejectChangeException`，导致所有 `User` 调用者追加异常处理**。产生两个问题：
> - 第一，**实现类是不稳定的，接口是稳定的**；一旦给接口方法定义异常，就**增加了接口的不稳定性**；
> - 第二，**实现类变更最终影响调用者**，**破坏封装性，违反迪米特法则**。

**② 使代码可读性降低**：调用者必须对受检查异常增加 `try{}catch{}` 块，特别是多个异常需要捕获的情况，而且 **catch 块中可能再抛出异常**，降低代码可读性。

**③ 增加开发工作量**：因为异常需要封装和传递，只有封装才能让异常更容易理解、上层模块好处理，这导致**底层异常没完没了地封装，无端加重了开发工作量**。

**3）两类异常的本质区别**：

| 类型 | 比喻 | 含义 |
|---|---|---|
| **受检查异常**（Checked，继承 `Exception`） | "**法律下的自由**" | **必须遵守异常的约定才能自由编码** |
| **非受检查异常**（Unchecked，继承 `RuntimeException`） | "**协约性质的自由**" | **必须告诉我你要抛出异常，否则不会处理** |

> 对于上述 `User` 接口，**可以不声明异常**，具体实现抛出不同的**非受检查异常**，这样上层可自行决定是否展示异常，**不再受约束**。

**4）转换的条件（红线）**：
> **当受检查异常威胁到了系统的安全性、稳定性、可靠性、正确性时，则必须处理，不能转换为非受检查异常；其他情况可以转换。**

> [!warning] 易错点
> - **不要为了少写 try-catch 就一律转 RuntimeException**——I/O、事务、并发这类"可预期且可恢复"的错误应保持 checked。
> - 接口上声明 `throws` 会**锁死实现**，设计公共 API 时优先考虑 unchecked + 文档说明。
> - Spring/MyBatis 生态普遍把 checked 转为 unchecked（`DataAccessException`），就是这个原则的实践。

## 38. 覆盖 Exception 的 fillInStackTrace（性能）

> [!note] 核心考点
> **`fillInStackTrace()` 是记录异常栈信息的方法，非常耗时。如果不需要关注栈信息，则覆盖之。覆盖自定义异常的该方法，可使性能提升 10 倍以上。**

```java
class MyException extends Exception {
    public Throwable fillStackTrace() {     // 原文方法名写法为 fillStackTrace
        return this;
    }
}
```

**原理**：`Throwable` 构造时会调用 `fillInStackTrace()`，通过 native 方法**遍历当前线程栈帧**填充 `StackTraceElement[]`。这是一次 O(栈深度) 的昂贵操作。返回 `this` 而什么都不做 → 跳过栈采集。

| 项目 | 说明 |
|---|---|
| 收益 | **性能提升 10 倍以上**（原文数值） |
| 代价 | **异常不再有堆栈信息**，出问题时无法定位 |
| 适用 | 用异常做**流程控制**（如状态机、解析器的"快速失败"）且异常极频繁的场景 |

> [!warning] 易错点
> - 原文方法名写作 `fillStackTrace`，**Java 真实方法名是 `fillInStackTrace()`**，此处照录并标注。
> - 正确写法通常是**重写 `fillInStackTrace()` 并 `return this;`**，或 JDK 7+ 用**受保护构造器** `protected MyException(String msg, Throwable cause, boolean enableSuppression, boolean writableStackTrace)` 传 `writableStackTrace=false`。
> - **业务异常不要这么做**——排查困难远超性能收益。

## 39. 不要在 finally 块中处理返回值

**反例**：

```java
public static int doStuff(int _p) throws Exception {
    try {
        if (_P < 0)                                     // 原文笔误：_P 与 _p 大小写不一致
            throw new DateFormatException("格式错误");   // 原文类名应为 ParseException/自定义
        else 
            return _p;
    } catch(Exception e) {
        throw e;
    } finally {
        return -1;                                      // ← 罪魁祸首
    }
}
```

**调用与现象**：

```java
try {
    doStuff(-1);
    doStuff(100);
} catch(Exception e) {
    System.out.println(..);     // 永远不会被调用
}
// doStuff(-1) 的值是 -1，doStuff(100) 的值也是 -1
// 调用 doStuff 方法永远都不会抛出异常
```

### 39.1 问题一：覆盖 try 代码块中的 return 返回值

- 对于 `doStuff(-1)`，**finally 代码块重置返回值，使其异常抛出也消失**。

**变体一（基本类型：finally 改变量无效）**：

```java
public static int doStuff(int _p) throws Exception {
    int a = 1;
    try {
        return a;
    } catch(Exception e) {        
    } finally {
         a = -1;                 // 修改的是局部变量，与返回值无关
    }
    return 0;                    // 不会执行到
}
```

> **该方法返回值永远是 1，而不会是 -1 或 0**。原因：
> 1. 不会执行到 `return 0`，是因为 **finally 执行完毕后该方法已经有返回值（在 try 中定义），后续代码不会再执行**；
> 2. 当方法执行完 `return a` 时，**此方法返回值就已经确定是 int 类型 1**（`a` 变量的值，**基本类型是值拷贝，而不是引用**；**String 的效果和基本类型类似**），此后 finally 再修改 `a` 的值**已经与返回值没有关系了**。

**变体二（引用类型：finally 改对象内容有效）**：

```java
public static PPerson doStuff1(int _p)  {
    PPerson a = new PPerson();
    a.setName("kobe");
    try {
        return a;
    } catch(Exception e) {        
    } finally {
         a.setName("yao");        // 改的是同一对象的内部状态
    }
    a.setName("sick");
    return a;
}
// 方法返回的 PPerson 的 name 是 "yao"
// 因为 PPerson 是一个引用，try 中返回的是其地址，finally 中对其值再次修改
```

### 39.2 问题二：屏蔽异常

> 原理：在代码块中加入 try，就标志着运行时会有一个 **Throwable 线程监视着该方法的运行**，若出现异常则交由异常逻辑处理。上面代码把异常 throw 出去，但 main 方法捕获不到，是因为：
> **异常线程在监视到异常发生时，就会登记当前的异常类型为 `DataFormatException`；但是执行器执行 finally 代码块时，则会重新为 doStuff 方法赋值，即告诉调用者"该方法执行正确，没有产生异常，返回值是 1"，于是异常消失了。**

> [!note] 结论（原文第 4 点）
> **不要在 finally 代码块中出现 `return`。**

| 返回类型 | try 里 return | finally 改什么 | 最终返回 |
|---|---|---|---|
| 基本类型 / String | `return a` | `a = -1`（重新赋值引用/值） | **原值**（值拷贝已定） |
| 引用类型 | `return a` | `a.setName("yao")`（改对象内部） | **改名后的对象** |
| 任意 | `return x` | `return -1`（finally 中 return） | **-1，且异常被吞** |

> [!warning] 易错点
> - finally 里有 `return` 会**同时吞掉异常**：这是最危险的一点，错误被静默掩盖。
> - 判定顺序：**先计算返回值（值拷贝/引用拷贝）→ 执行 finally → 真正返回**。
> - 同理，finally 里 `throw` 也会覆盖 try 的异常。

## 40. 使用 Throwable 获得栈信息（识别调用者）

**场景**：**一个方法被类 A 的 `m1` 方法调用时返回 1，被类 B 的 `m2` 方法调用时返回 0（同参数情况下）**——这就要求被调用者**具有识别调用者的能力**。可以**使用 Throwable 获得栈信息，然后鉴别调用者并分别输出**。

```java
class Foo {
    public static boolean m() {
        // 取得当前栈信息
        StackTraceElement[] sts = new Throwable().getStackTrace();
        // 检查是否是 m1 方法调用
        for (StackTraceElement st : sts) {
            if (st.getMethodName().equals("m1")) {
                return true;
            }
        }
        return false;
    }
}
class Invoker {
    // 该方法打印出 true
    public static void m1() {
        System.out.println(Foo.m());
    }
    // 该方法打印出 false
    public static void m2() {
        System.out.println(Foo.m());
    }    
}
```

**原理**：**JVM 在创建一个 Throwable 类（及其子类）时，会把当前的栈信息记录下来**，以便在输出异常时准确定位异常的原因。**获得栈信息后可以对调用者进行判断，然后决定不同的输出。**

**更常见的用法（探针/反破解）**：

```java
class Foo {
    public static boolean m() {
        StackTraceElement[] sts = new Throwable().getStackTrace();
        for (StackTraceElement st : sts) {
            if (st.getMethodName().equals("m1")) {
                return true;
            }
        }
        throw new RuntimeException("除m1方法外，该方法不允许其他方法调用");
    }
}
```

> **该方法常用作离线注册码校验**：当破解者试图暴力破解时，由于**主执行者不是期望的值**，因此会返回一个**经过包装和混淆的异常信息，增大破解难度**。

> [!warning] 易错点
> - `new Throwable().getStackTrace()` **本身开销不小**（同 tip 38 的栈采集），不要在热路径调用。
> - JDK 9+ 推荐用 **`StackWalker`**（`StackWalker.getInstance().walk(...)`），可懒加载、性能更好。
> - 栈帧里的方法名**不含类信息**，严格判断要同时比较 `getClassName()`。
> - 反射/代理调用会出现额外栈帧（`invoke0`、`$Proxy`），判断逻辑要考虑。

## 41. 异常只为异常服务

**反例（用异常实现业务判断）**：

```java
// 判断一个枚举是否包含 String 项
public static boolean contain(Class c, String name) {
    boolean result = false;
    try {
        Enum.valueOf(c, name);
        result = true;
    } catch(RuntimeException ex) {
        // 抛出异常则是因为 valueOf 不包含枚举导致，因此认为不包含
    }
    return result;
}
```

> [!warning] 这段代码的三个错误
> 1. **异常判断降低系统性能**（异常构造要走 `fillInStackTrace`）；
> 2. **降低可读性**——只有知道 `valueOf` 会抛出运行时异常的人才能理解；
> 3. **隐藏了运行期可能产生的别的错误**：catch 到异常但**没有处理**，其他类型的 RuntimeException 也被当成"不包含"。

**正例**：

```java
public static boolean contain(Class c, String name) {
    for (Enum t : c.getEnumConstants()) {
        if (t.name().equals(name))
            return true;
    }
    return false;
}
```

**延伸：异常可以在诞生前就判断掉**

```java
// 反例
File file = new File("xxx");
try {
    FileInputStream fis = new FileInputStream(file);
} catch(FileNotFoundException ex) {
    // 异常处理
}

// 正例：经常出现异常的情况，可以先做判断
File file = new File("xxx");
if (file.exists() && !file.isDirectory()) {
    ...
}
```

> [!note] 结论（原文第 4 点）
> **异常只为确实为异常的事件服务。**

> [!warning] 易错点
> - 用异常做**流程控制**（如 `Integer.parseInt` 判断是否为数字）是典型的"异常滥用"。
> - 但**不要走极端**：`file.exists()` 与 `new FileInputStream` 之间存在 **TOCTOU 竞态**（检查后文件可能被删），所以**仍然需要 try-catch**——正确做法是"判断 + 兜底捕获"。

## 42. try-catch 的几种情况（编译规则）

```java
public class Test15 {
	public static void main(String[] args) {
		// ① 不能编译
		try {
			System.out.println("1");
		} catch(IOException ex){}      // 编译错误！
		
		// ② 可以编译
		try {
			System.out.println("1");
		} catch(Exception ex){}		
		
		// ③ 可以编译，且不需要 try-catch
		Type3 t3 = new Act();
		t3.f();
	}
	
	interface Type1 {
		void f() throws CloneNotSupportedException;
	}
	interface Type2 {
		void f() throws InterruptedException;
	}
	interface Type3 extends Type1, Type2 {
	}
	class Act implements Type3 {
		public void f() {
			System.out.println("1");
		}
	}
}
```

| 情形 | 是否编译 | 规则 |
|---|---|---|
| ① `catch(IOException)` 而 try 中不可能抛出 | **编译错误** | **如果 catch 子句要捕获一个类型为 E 的受检查异常，而其对应的 try 子句不能抛出 E 的某种子类型的异常，那么就产生编译错误** |
| ② `catch(Exception)` / `catch(Throwable)` | 编译通过 | **捕获 `Exception` 或 `Throwable` 的 catch 子句是合法的，不管其对应的 try 子句的内容为何** |
| ③ 实现多个接口的方法 | 编译通过 | **一个方法可以抛出的受检查异常集合，是它所继承的所有类型方法声明要抛出的受检查异常的"交集"，而不是"合集"** |

> [!note] 关键结论（反直觉）
> `Type3 extends Type1, Type2`，`Type1.f() throws CloneNotSupportedException`，`Type2.f() throws InterruptedException`；
> **`Type3.f()` 能抛出的受检查异常 = 两者的交集 = 空集**，所以 `Act.f()` 不声明 `throws` 也能编译。

> [!warning] 易错点
> - 只有**受检查异常**受此规则约束；`RuntimeException` 及其子类**不受编译期检查**，catch 任何 RuntimeException 都合法。
> - 规则②正是"catch(Exception) 掩盖一切"的漏洞来源。

## 43. 慎用异常（性能）

> [!note] 核心结论
> **try-catch 对性能影响很大**：**将 try-catch 放在循环中和放在循环外，放在外边性能高。**

```java
// 反例：try-catch 在循环内，每次迭代都要建立异常处理器表
for (int i = 0; i < n; i++) {
    try {
        doSomething(i);
    } catch (Exception e) {
        ...
    }
}

// 正例：try-catch 包住整个循环
try {
    for (int i = 0; i < n; i++) {
        doSomething(i);
    }
} catch (Exception e) {
    ...
}
```

> [!info] 补充说明（原文未展开，但为理解必需）
> 现代 HotSpot 用**异常表（exception table）**实现 try-catch，**进入 try 块本身几乎零成本**（没有异常时不额外耗时）；真正的开销在**抛出异常那一刻**（构造 Throwable + `fillInStackTrace` + 栈展开）。原文所说"影响很大"主要指**异常频繁被抛出**的场景，以及**方法内联/优化受 try-catch 结构影响**的旧 JVM 行为。

> [!warning] 易错点
> - 两种写法的**语义不同**：放外面时一次异常就终止整个循环；放里面时单次异常可继续下一轮。**先保证语义，再谈性能**。
> - 真正该优化的是**减少异常抛出次数**，不是移动 try 的位置。

## 44. 绕过受检查异常（Sneaky Throw）

**问题场景**：想在代码的任何地方抛出受检查异常，但编译器不强制捕获或声明。

**方式一：`Thread.stop(Throwable)`（原文不推荐）**

```java
public class Test19 {
	/**
	 * 下面的代码正是 throw 语句要做的事情，即等同于：
		public static void sneakyThrow(Throwable t) throws Throwable {
			throw t;
		}
		Exception in thread "main" java.lang.Exception
			at com.java.puzzle.Test19.main(Test19.java:18)
	 * 但是它绕过了编译器的异常检查操作，可以在代码的任何地方都抛出受检查的异常，
	 * 但编译器却不强制捕获或声明。但不推荐使用 stop 的方式。可以使用下面等价的方式完成：
	 * Thrower.sneakyThrow(new Exception());
	 */
	public static void sneakyThrow(Throwable t) {
		Thread.currentThread().stop(t);     // ← Thread.stop 已废弃且危险
	}
	
	public static void main(String[] args) {
		sneakyThrow(new Exception());       // 无需声明 throws
	}
}
```

**方式二：`Class.newInstance()` + 构造器抛异常（原文给出的等价方式）**

```java
class Thrower {
	private static Throwable t;
	
	private Thrower() throws Throwable {
		throw t;                            // 构造器声明 throws Throwable
	}
	public static synchronized void sneakyThrow(Throwable t) {
		Thrower.t = t;
		try {
			Thrower.class.newInstance();    // 触发构造器 → 抛出 t
		} catch (InstantiationException e) {
			throw new IllegalArgumentException();
		} catch (IllegalAccessException e) {
			throw new IllegalArgumentException();
		} finally {
			Thrower.t = null;               // 必须置 null，否则 t 无法被回收
		}
	}
}
```

**原理（原文三点）**：
1. **`Class.newInstance()` 会传播无参构造函数所抛出的异常，包括受检查的异常**——用这个方法就可以**绕开在其他情况下都会执行的编译期检查**；
2. 由于使用无参构造函数，因此把异常作为一个**静态变量**。为了使方法**线程安全，必须被同步**，保证可以顺序使用静态域 `t`。**注意使用 finally 将 `t` 设置为 null，否则 `t` 无法被回收**。如果该方法抛出了 `InstantiationException` 或 `IllegalAccessException`，那么它**不会抛出传递给 sneakyThrow 方法的异常，而是抛出 `IllegalArgumentException`**；
3. **注意：Java 的受检查异常机制并不是虚拟机强制执行的，它只是一个编译期工具，被设计用来更加容易编写代码，但是运行期可以绕过它。但不要这么做。**

> [!warning] 易错点 / 红线
> - **`Thread.stop(Throwable)` 早已被 `@Deprecated`（JDK 1.2 起）**，会破坏线程状态、导致对象不一致，**绝对不要用**。
> - 现代等价实现是 **Lombok 的 `@SneakyThrows`**（字节码层面擦除 throws 声明），原理就是利用编译器不检查泛型擦除后的类型。
> - **受检查异常只是编译期约束，JVM 不校验**——这是语言设计的一个"特性"，滥用会摧毁 API 的异常契约。

---

# 第四部分 类与对象（原文分节符「===========================类==============================」）

> [!abstract] 本篇主线
> 分四簇：**（A）方法重载/变长参数/静态导入的解析规则**（编译期按"最精确"与"最短路径"选择）；**（B）初始化顺序**（静态域按出现顺序、final 常量的编译期内联、构造器中不要调可覆写方法）；**（C）对象创建与拷贝**（构造代码块、匿名类、内部类、clone 浅拷贝、序列化深拷贝）；**（D）类型与访问权限**（instanceof 规则、域隐藏、静态方法隐藏、包私有性、反射访问非公共类型）。
>
> 记忆锚点：**"重载看编译期最精确；初始化按源码顺序；final 基本类型常量会被内联进字节码"**。

## 45. 别让 null 值和空值威胁到变长方法

**反例**：

```java
public void methodA(String str, Integer... is) {}
public void methodA(String str, String... is) {}
```

**调用**：

```java
client.methodA("China");
client.methodA("China", null);   // ← 编译不通过
```

> **这样两处编译不通过，因为编译器无法知道调用哪个方法**（`null` 既能是 `Integer[]` 也能是 `String[]`，两个重载都适用且都不更精确）。

**正例**：

```java
String str[] = null;
client.methodA("China", str);
// 让编译器知道这个 null 值是 String 类型的，即去调用重载的第二个方法
```

> [!warning] 易错点
> - **变长参数在编译期就是数组**，`null` 作为实参时**必须转型**才能消歧义：`(String[]) null`。
> - 只传第一个参数 `methodA("China")` 也会歧义（两个重载都匹配空变长参数）——**避免同时重载变长参数方法**。
> - 更彻底的方案：**不要重载变长方法**，改名（如 `methodAInt` / `methodAStr`）。

## 46. 避免带有变长参数的方法重载

```java
public void cal(int price, int discount) { ... }
public void cal(int price, int... discount) { ... }
```

| 调用 | 实际选中的方法 | 原因 |
|---|---|---|
| `cal(5,6,7)` | 第二个（变长） | 只有变长版本能接收 3 个参数 |
| `cal(5,7)` | **第一个** | **javac 在编译时会默认先根据实参的数量和类型查找函数，并且查找时是按照"2 个 int 型"，而不是"1 个 int 型 + 1 个 int 数组"来查找方法**；javac 使用前者是因为**前者更简单查找** |

> [!note] 结论
> **有变长参数的方法可能会出现上述混淆，因此避免（重载变长参数方法）。**

> [!warning] 易错点
> - **固定参数版本优先于变长版本**（JLS 阶段 1/2：先尝试"不装箱、不泛化、不变长"的匹配）。
> - 调用方以为调了变长版、实际调了定长版 → **行为不一致的隐蔽 bug**。

## 47. 不要在本类中覆盖静态导入的变量和方法

```java
import static java.lang.Math.PI;      // 导入常量
import static java.lang.Math.abs;     // 导入方法
public class Clinet {                 // 原文拼写 Clinet
    public static final String PI = "ME";
    public static int abs(int abs) {
        return 0;
    }    
}
```

**调用结果**：

| 表达式 | 结果 | 期望 |
|---|---|---|
| 打印 `PI` | 得到 `me`（本类的 `PI="ME"`） | `3.14159...` |
| 打印 `abs(-100)` | 得到 `0`（本类的 `abs`） | `100` |

**原理**：
1. **覆盖后使用本类的属性和方法，而不是静态导入的**——这是编译器的**最短路径**方法：**如果能在本类中查找到变量、常量、方法，就不会到其他包或父类、接口中查找**；
2. 因此**少用静态导入**，**不使用 `*` 进行静态导入**，**除非是导入静态常量类（只包含常量的类或接口）**。

> [!warning] 易错点
> - 静态导入的名字会**被本类同名成员完全遮蔽**，且**没有任何编译警告**。
> - `import static java.lang.Math.*` 风险最大（几十个名字进作用域）。
> - JUnit 的 `import static org.junit.Assert.*` 是常见例外（团队约定，且测试类很少自定义同名方法）。

## 48. 方法重载（选择"最精确"的版本）

```java
public class Test21 {
	public Test21(Object o) {
		System.out.println("Object");
	}
	public Test21(double[] dArray) {
		System.out.println("double array");
	}
	public static void main(String[] args) {
		new Test21(null);      // 输出：double array
	}
}
```

**原理**：
1. **Java 在重载时会选取方法或构造器中最精确的一个**。如果一个方法或构造器**可以接收传递给另一个方法或构造器的任何参数**，那么我们就说**第一个方法比第二个方法缺乏精确性**。`Test21(Object o)` 可以接收任何传递给 `Test21(double[])` 的参数，因此 `Test21(Object)` **相对缺乏精确性** → 选 `double[]` 版。
2. 如果想要 `null` 参数调用 `Test21(Object)`，需要写：`new Test21((Object)null)`。**要想强制编译器选择一个精确的重载版本，需要将实参转型为形参所声明的类型**。

> [!note] 三条实践建议（原文第 3 点）
> 1. 如果确实需要重载方法，那么**确保所有重载版本接收的参数类型都不互相兼容**，这样任何两个重载版本都不会同时是可应用的；
> 2. 如果做不到这一点，请**确保所有可应用的重载版本都具有相同的行为**；
> 3. **为了避免重载引起的混淆，避免重载**。

> [!warning] 易错点
> - 重载解析发生在**编译期**，按**静态类型**——`Object obj = getArray(); new Test21(obj)` 会选 `Object` 版，即使运行时是 `double[]`。
> - `null` 是所有引用类型的子类型，因此**两个不相关的引用类型重载时 `null` 会选最具体的子类**（如 `String` 优于 `Object`）。

## 49. 不要只替换一个类（final 常量的编译期内联）

**Step 1｜常量类与引用方**：

```java
// 假设有一个定义常量的接口类（原文写"接口类"，但代码是 class）
public class Constant {
    public final static int MAX_AGE = 150;
}

public class Client {
    public void f() {
        System.out.println(Constants.MAX_AGE);   // 原文类名 Constant/Constants 不一致
    }
}
```

**Step 2｜改常量为 180，只重新编译常量类**：

```java
public class Constant {
    public final static int MAX_AGE = 180;
}
```

```bash
javac Constants      # 只编译被修改的常量类，不编译引用常量类的类
java Client
# 结果输出 150
```

**原理**：
> 因为**对于 `final` 修饰的基本类型和 String 类型，编译器认为它是稳态的**，所以**在编译时就直接把值编译到字节码中了**，为了避免运行期引用，以提高执行效率。Client 类在第一次编译时**字节码中就写上了 "150" 而不是 `Constants.MAX_AGE` 这个引用**，因此无论怎么修改常量类，**只要不重新编译 Client 类，输出照旧**。

**Step 3｜对 final 修饰的"对象"则不同**：

> 对于 final 修饰的对象，编译器认为**是不稳定状态**，在编译时建立的则是**引用关系**；如果 Client 类引入的常量是一个**类或实例**，**即使不重新编译也会输出最新值**。

**Step 4｜真实踩坑场景（原文第 4 点）**：

> 比如开发人员修改一个 final 类型的值（基本类型），考虑到重新发布风险大或时间长，为了偷懒于是采用**替换 class 类文件**的方式发布。替换完毕后重启服务，发现**有的类（引用关系的类）使用了旧值，有的类（继承关系的类）使用的是新值**。
> **因此发布 Web 程序时，禁止使用类文件替换方式，整体 WAR 包发布才是完全之策。**

| 常量类型 | 编译期处理 | 改值后是否需重编译引用方 |
|---|---|---|
| `final static int/String`（编译期常量） | **内联进字节码** | **必须** |
| `final static` 对象引用 | 保留引用 | 不需要 |
| 非 final 静态变量 | 保留引用 | 不需要 |

> [!warning] 易错点
> - 只有**编译期常量**（`final` + 基本类型/String + 声明时即赋值字面量）才内联；`static final int X = compute()` **不内联**。
> - 发布时**必须整体打包重建**，增量替换 class 会造成"一半新一半旧"的诡异状态。
> - 跨模块依赖常量时，改常量值要提醒所有下游**重新编译**。

## 50. 类初始化顺序（循环的类初始化）

```java
public class Test22 {
	private static final Test22 INSTANCE = new Test22();
	private final int beltSize;
	private static final int CURRENT_YEAR = Calendar.getInstance().get(Calendar.YEAR);

	private Test22() {
		beltSize = CURRENT_YEAR - 1930;
	}
	public int getBeltSize() {
		return beltSize;
	}
	public static void main(String[] args) {
		System.out.println(INSTANCE.getBeltSize());   // 输出 -1930
	}
}
```

> [!note] 现象
> **输出 -1930，而不是期望的"当前年份 - 1930"。**

**原理（逐步推演）**：
1. `Test22` 类的初始化**由虚拟机对其 main 方法的调用而触发**；
2. **首先其静态域被设置为缺省值**：`INSTANCE = null`、`CURRENT_YEAR = 0`；
3. **接下来，静态域初始化器按照其出现的顺序执行**。第一个是静态域 `INSTANCE`，它的值通过调用 `Test22()` 构造函数得到；
4. 该构造函数用一个**静态域 `CURRENT_YEAR` 的表达式**来初始化 `beltSize`。**通常，读取一个静态域会引起类初始化事件之一，但是已经初始化 Test22 类了，递归的初始化尝试会直接被忽略掉**；
5. 因此 **`CURRENT_YEAR` 的值仍旧是其缺省值 0**，所以 `beltSize = -1930`；
6. 最后，从构造器返回，**才开始对之后的静态域 `CURRENT_YEAR` 进行初始化，此时 `CURRENT_YEAR` 才是当前年份**。

**正例（修改方式）**：

```java
// 把 INSTANCE 的声明放到 CURRENT_YEAR 之后
private static final int CURRENT_YEAR = Calendar.getInstance().get(Calendar.YEAR);
private static final Test22 INSTANCE = new Test22();
```

> [!note] 结论（原文第 3 点）
> **在 final 类型的静态域被初始化之前，可能读取其缺省值。**

> [!warning] 易错点
> - **静态域初始化顺序 = 源码出现顺序**，不是"先声明后使用"的直觉顺序。
> - 单例 + 静态常量组合时极易踩：把 `INSTANCE` 放最后，或把常量放到单独的"常量类"里。
> - 类初始化是**线程安全且只执行一次**的，递归初始化会被忽略（这正是本 bug 的根源）。

## 51. 在接口中不要存在实现代码

**反例**：

```java
interface A {
  public void f();
}

interface B {
    public static final S = new A() {      // 原文缺类型：应为 public static final A S = ...
        public void f() {
            ...
        }
    };
}
// 这种方式不好
```

> [!note] 结论
> **在接口中不要存在实现代码。**

**为什么不好**：接口的常量 `S` 是一个**匿名内部类实例**——它把**实现代码**塞进了本该只有契约的接口里；同时它还是一个**静态共享的可变/复杂对象**，生命周期与类装载绑定，难以测试与替换。

> [!warning] 易错点
> - 原文代码 `public static final S = new A(){...}` **缺少类型声明**，属原文笔误（应为 `public static final A S = ...`）。
> - 接口中的字段**默认就是 `public static final`**，写不写都一样。
> - 想提供"默认实现"，Java 8+ 用 **`default` 方法**（这才是语言层面支持的方案），但同样要克制使用。

## 52. 静态变量要先声明后赋值

**正例（先声明，后静态块赋值）**：

```java
public class Client {
    public static int i = 1;
    static {
       i = 100;
    }        
}
// 输出 i 是 100
```

**反例（静态块在前，声明在后）**：

```java
public class Client {
    static {
       i = 100;
    }     
    public static int i = 1;  
}
// 仍然可以编译，输出 i 是 1
```

**原理**：
1. **JVM 是根据类中静态赋值（包括静态类赋值和静态块赋值）的先后顺序执行**；
2. 因此**需要先声明后赋值**。

> [!warning] 易错点
> - 反例中静态块先执行 `i=100`，随后声明的 `public static int i = 1` 又把 i **覆盖回 1** → 赋值被"吃掉"。
> - 这种"能编译但结果反直觉"的写法叫 **前向引用（forward reference）**，Java 只允许在静态块中**赋值**、不允许**读取**尚未声明的静态变量（读取会报 "illegal forward reference"）。

## 53. 实例初始化（构造器中不要调用可覆写方法）

```java
public class Test24 {
	public static void main(String[] args) {
		// ①
		System.out.println(new B(2, "Lest Road"));   // 输出 [2]:null
	}
}

class A {
	protected final int x;
	private final String name;
	
	public A(int x) {
		this.x = x;
		name = makeName();       // ③ ← 在构造器里调用了可覆写方法
	}
	protected String makeName() {
		return "["+x+"]";
	}
	public final String toString() {
		return name;
	}
}

class B extends A {
	private final String address;
	public B(int x, String address) {
		super(x);                // ②
		this.address = address;  // ⑤
	}
	protected String makeName() {
		return super.makeName()+":"+address;   // ④
	}
}
```

> [!note] 现象
> **输出 `[2]:null`，而不是 `[2]:Lest Road`。**

**执行顺序推演（①→⑤）**：

| 序号 | 动作 | 状态 |
|---|---|---|
| ① | `new B(2, "Lest Road")` | — |
| ② | `B` 构造器先调 `super(x)` → `A` 构造器 | `address` 尚未赋值 |
| ③ | `A` 构造器执行 `name = makeName()` | **该方法被 B 覆盖** → 调 `B.makeName()` |
| ④ | `B.makeName()` 先调 `super.makeName()` 返回 `[2]`，再追加 `":"+address` | **`address` 仍是缺省值 `null`** → 返回 `[2]:null` |
| ⑤ | 回到 `B` 构造器，`this.address = address` | 太晚了，`name` 已经定死 |

**结论（原文 2~4 点）**：
1. **在一个 final 类型实例域被赋值之前，可能读取其缺省值**；
2. **它与"循环的类初始化"的区别是：循环的实例初始化是可以且总应该避免的**，解决方案：**不要在构造器中调用可覆写的方法**；
3. **对于该例子的解决方案：通过惰性初始化 `name` 来解决**：

```java
protected final int x;
private String name;         // 不再 final

public A1(int x) {
	this.x = x;
}

protected String makeName() {
	return "["+x+"]";
}

public final synchronized String toString() {
	if (name == null)
		name = makeName();   // 第一次用到时才计算，此时子类已初始化完毕
	return name;
}
```

> [!warning] 易错点
> - **构造器内调用 `public`/`protected` 的非 final 方法 = 动态分派到子类未初始化状态**，是高质量 Java 代码的头号禁忌（《Effective Java》同样强调）。
> - 构造器里只应调用 **`private` / `final` / `static`** 方法。
> - 惰性初始化要加 `synchronized`（或 volatile + 双重检查），见 **并发**。

## 54. 类初始化 2（静态块与显示初始化混用的灾难）

```java
public class Test25 {
	static {
		init();                                   // 静态块在最前面
	}
	private static int sum;
	
	public static int getSum() {
		init();
		return sum;
	}
	
	private static boolean initialized = false;   // ← 声明在静态块之后 → 会把 true 复位成 false
	private static synchronized void init() {
		if (!initialized) {
			for (int i=0 ; i<100 ; i++)
				sum += i;
			initialized = true;
		}
	}
	public static void main(String[] args) {
		System.out.println(Test25.getSum());      // 输出 9900，而不是期望的 4950
	}
}
```

**原理**：
1. **类初始化是按照静态初始器在源代码中出现的顺序去执行这些初始器的**。在类顶部是 static 语句块，它会调用 `init()` 方法，而此时 **`initialized` 没有被赋值，缺省值是 false**，并且 **`sum` 的缺省值为 0**，因此 sum 被累加为 **4950**；
2. **在 static 语句块之后，`initialized` 又被显示设置为 false**；
3. 因此，在 main 中调用 `getSum` 时，由于其中有 `init()`，`init()` 会被**再次调用**，而 `initialized` 又是 false，**所以 sum 再次累加，因此最终结果 9900**（4950 × 2）。

**三条修复原则（原文）**：
1. **要么使用显示初始化，要么使用隐式初始化然后在必要时再初始化为需要的值，不要二者混用**。如果初始化一个域所需代价小，那么显示（显式），否则惰性初始化。
2. **可以通过重排静态初始化顺序**，使得 `initialized` 在 sum 被初始化之后**不被复位到 false**，或者**移除 `initialized` 的显示初始化**。
3. **上述修复方式仍旧混乱，该类应该被重写为显示初始化版本**：

```java
private static final int sum = computeSum();

private static int computeSum() {
	int result = 0;
	for (int i = 0 ; i < 100 ; i++)
		result += i ;
	return result;
}

public static int getSum() {
	return sum;
}
```

> [!warning] 易错点
> - **记住：`0+1+...+99 = 4950`**，输出 9900 就说明 `init()` 被跑了两次。
> - 显示初始化（`= false`）与"惰性初始化标记"混用是本 bug 的根因——**标记位不要用显示初始化**，或干脆别用标记位。
> - 注意 `private static boolean initialized = false;` 其实是冗余的（缺省就是 false），但**它出现在静态块之后就会覆盖之前设的值**。

## 55. 使用 clone 代替 new（只在构造函数复杂的情况下）

> [!note] 核心结论
> 1. **`new` 关键字对创建轻量级对象速度非常快**；对于**重量级对象**（构造函数中执行复杂代码），会创建比较慢，短时间无法获得大量实例。**`Object.clone()` 方法绕过构造函数，快速复制一个对象实例**，它**不会受到构造函数性能影响**；
> 2. 默认情况下 `clone()` **只生成对象的浅拷贝**，如果需要深拷贝，**需要重写 `clone()`**；
> 3. **注意：如果构造函数不复杂，或使用默认构造函数，那么 `new` 肯定比 `clone`（即使是只调用父类的 `super.clone()` 方式）要快**。

| 场景 | 建议 |
|---|---|
| 轻对象 / 默认构造器 | **用 `new`**（更快更清晰） |
| 构造器含复杂计算、IO、DB 查询 | **考虑 `clone`** |
| 需要深拷贝 | 重写 `clone()`，逐个 clone 引用字段 |
| 大量对象需拷贝 | 见下一条：**序列化拷贝** |

> [!warning] 易错点
> - `clone()` 是 `Object` 的 **protected native 方法**，必须实现 `Cloneable` 标记接口并 `public` 覆写，否则抛 `CloneNotSupportedException`。
> - `Cloneable` **没有 `clone()` 方法**（设计缺陷），不实现它直接调 `super.clone()` 会抛异常。
> - 数组可以直接 `arr.clone()`（有 public clone）。

## 56. 避免在构造函数中初始化其他类

**反例**：

```java
class Father {
	public Father() {
		new Other();          // ← 构造 Father 时又去 new Other
	}
}

class Other {
	public Other() {
		new Son();            // ← new Other 又去 new Son
	}
}

class Son extends Father {
	public void f() {
		System.out.println(".....");
	}
}
```

**调用**：

```java
Son s = new Son();
s.f();
// 会抛出 Exception in thread "main" java.lang.StackOverflowError，因为上述代码出现死循环
```

**真实场景（原文第 2 点）**：
> 假如 **`Father` 是框架中提供的，`Son` 类是自己编写的扩展代码，而 `Other` 是框架要求的拦截类**，就容易出现上述情况。

> [!warning] 易错点
> - `Son extends Father` → `new Son()` 先调 `Father()` → `new Other()` → `new Son()` → …… **无限递归**。
> - **构造器中不要 `new` 其他类的实例**（尤其不要 `new` 可能反向依赖自己的类）——用**依赖注入 / 工厂 / 懒加载**代替。
> - 这也是为什么框架普遍推荐"构造器只做赋值，初始化放 `@PostConstruct` / `InitializingBean`"。

## 57. 使用构造代码块精炼程序

**1）Java 中四种代码块**：

| 类型 | 形态 | 作用 |
|---|---|---|
| ① 普通代码块 | 方法后的 `{ }` | 不能单独运行，**必须通过方法名调用** |
| ② 静态代码块 | `static { }` | 用于**静态变量初始化**或**对象创建前的环境初始化** |
| ③ 同步代码块 | `synchronized(...) { }` | 线程同步 |
| ④ 构造代码块 | **没有任何前缀**，用 `{ }` 括起来的代码 | 见下 |

**2）代码与等价形式**：

```java
public class Client {
    {
        System.out.println("1");     // 构造代码块
    }
    
    public Client() {
        System.out.println("a");
    }
    
    public Client(String str) {
        System.out.println("b");
    }
}
```

> **编译器会把构造代码块插入到每个构造函数的最前端（除了有 `this` 的情况）并且在 `super()` 之后**，上面代码与下面等价：

```java
public class Client {    
    public Client() {
        System.out.println("1");
        System.out.println("a");
    }
    
    public Client(String str) {
        System.out.println("1");
        System.out.println("b");
    }
}
```

> [!warning] 注意（原文强调）
> **构造代码块不是在构造函数之前运行，它依托于构造函数执行。**

**3）构造代码块的两个应用场景**：

**① 初始化实例变量**：如果每个构造函数都要初始化变量，可以通过构造代码块实现。也可以定义一个方法初始化，然后在每个构造函数中调用这个方法，**缺点就是都得显示调用**。

**② 初始化实例环境**：假设在构造函数中创建某个业务时，另外一个业务必须先执行，就可以在构造代码块中**检查被依赖的业务是否执行**。

> [!note] 结论（原文第 4 点）
> **构造代码块是抽象"所有构造函数都要实现的逻辑"的地方。**

> [!warning] 易错点
> - 有 `this(...)` 的构造器**不会**插入构造代码块（避免重复执行），所以"每个构造器都执行"的说法有例外。
> - 构造代码块**不能抛受检查异常**（除非所有构造器都声明 throws）。
> - 可读性差，多数场景用"私有 init 方法 + 构造器调用"更清晰。

## 58. 使用匿名类构造函数

```java
List list2 = new ArrayList(){};      // 匿名内部类的声明和赋值，未覆盖任何方法
List list3 = new ArrayList(){{}};    // 带一个初始化块的匿名类
```

- `list2` 表示的是一个**匿名内部类的声明和赋值**，它定义了一个**继承于 ArrayList 的匿名类，只是没有覆盖任何方法**；
- `list3` 也是一个匿名类的定义，它的代码类似：

```java
class Sub extends ArrayList {
    {
        // 初始化块
    }    
}
```

> **由于匿名类没有构造函数，因此使用初始化块作为它的构造函数。并且，一个类的构造块可以是多个：**
> ```java
> List list4 = new ArrayList(){{} {} {} {}};
> ```

> [!warning] 易错点
> - 这种"双括号初始化"（double brace initialization）**会创建匿名子类**，可能引发：① 序列化问题；② `equals` 比较失败（类型不同）；③ 内存泄露（匿名类持有外部引用）；④ 额外的类加载开销。
> - 现代写法用 `List.of(...)` / `new ArrayList<>(Arrays.asList(...))`。

## 59. 匿名类的构造函数很特殊

**客户端代码**：

```java
public class Calculate {
    public Calculate() {}
    public Calculate(int i, int j) {...}
    public void f() {}
}

Calculate c1 = new Calculate(1, 2) {
    {
        f();
    }
};
```

**等价的具名类写法**：

```java
class Add extends Calculate {
    {
        f();
    }
    
    public Add(int i, int j) {
        super(i, j);
    }
}
```

**等价的原因（原文）**：
> **一般类（有显式名字的类）的所有构造函数默认都是调用父类无参的构造函数**，而**匿名类因为没有名字，由构造代码块代替，所以无所谓有参和无参构造函数了**——**它在初始化时直接调用了父类的同参数构造，然后再调用自己的代码块**。

> [!warning] 易错点
> - 匿名类**不能定义构造器**，只能用**实例初始化块**；因此**无法**通过 `super(...)` 之外的语义传参。
> - 匿名类初始化块中调用方法要小心 **tip 53 的"构造器中调可覆写方法"问题**（这里匿名类已是最终子类，问题较小）。
> - 匿名类会**隐式持有外部类引用**（非静态上下文），可能导致内存泄露（见第八部分）。

## 60. 内部类继承（扩展内部类很别扭）

```java
public class Test39 {
	class Inner1 extends Test39 {}
	// class Inner2 extends Inner1{}     // ← 编译错误
}
```

**编译错误的原因（原文）**：
1. **缺省的 `Inner2` 的构造器为它的 super 调用找不到合适的外围类实例**；
2. `Inner2` 的父类（`Inner1`）**本身也是一个内部类**。如果外围类是隐式传递的，编译器会自动产生表达式：它使用 `this` 来指代"最内部的、超类是其成员变量的外围类"。本例中那个超类就是 `Inner1`，因为当前类 `Inner2` 间接扩展了 `Outer` 类，`Inner1` 便是它的一个**继承而来的成员**；
3. 因此，**`Inner2` 缺省构造器内部的 `super()` 被替换为 `this.super()`，但缺省的 `Inner2` 构造器在超类构造器被调用前访问 `this`，这是一个非法操作**。

**解决方案**：

```java
class Inner2 extends Inner1 {
	public Inner2() {
		Test39.this.super();     // 显式提供外围实例
	}
}
```

> [!note] 结论（原文第 3 点）
> **这种"一个类既是内部类又是其他类的子类"的方式很不合理，扩展一个内部类的方式很不恰当。**

> [!warning] 易错点
> - 非静态内部类构造器**隐含一个外围类实例参数**，语法上要用 `outerInstance.new Inner()` 或 `Outer.this.super()`。
> - **优先把内部类声明为 `static`**（见下一条），可彻底避开这类问题。

## 61. 使用静态内部类提高封装性

```java
public class Person {
    private String name;    
    private Home home;
    
    public static class Home {
        private String address;
        prvate String tel;      // 原文笔误：应为 private
        ..
    }
}
```

**1）为什么要这样做**：使用内部静态类 `Home`，**不再由 Person 定义 address 等属性，提高了封装性**，通过读代码就可以分析出 Person 和 Home 的关系，**提高可读性**。

**2）三类关键差异**：

| 维度 | 静态内部类 | 普通（非静态）内部类 |
|---|---|---|
| 能否脱离外部类存在 | **可以**：`new Home()`，只需 `import client.InnerClass.Home;` | **不可以**，必须依附外部类实例 |
| 编译后的类文件名 | `外部类$内部类`（格式一样） | 同 |
| 是否持有外部类引用 | **不持有** | **持有**，因此可访问外部类的实例成员 |
| 能访问的外部成员 | **只能访问静态方法和静态属性** | 可访问所有成员（含 private） |
| 生命周期 | **独立**：即使外部类消亡，静态内部类也可以存在 | **与外部类实例相同** |
| 能否声明 static 成员 | **没有限制** | **不能声明 static 方法和变量**（`final static` 常量可以） |

> [!warning] 易错点
> - **非静态内部类是内存泄露的经典来源**（隐式持有外部类引用），Android/长生命周期缓存里尤其致命。
> - 能用 `static` 就用 `static`——《Effective Java》Item 24。
> - 静态内部类访问外部实例成员需要显式传入引用。

## 62. 避免对象浅拷贝

**1）背景**：一个类实现 `Cloneable` 接口表示它**具备被拷贝能力**，如果再**覆盖 `clone()` 方法就完全具备拷贝能力**。**`clone()` 比 `new` 生成对象快，特别是大对象上，性能提高**。但是**也会出现浅拷贝不完全的情况**。

**2）代码**：

```java
class Person implements Cloneable {
    private String name;
    private Date birthday;
            
    @Override
    public Person clone() {
        Person p = null;
        try {
            p = (Person)super.clone();
        } catch(CloneNotSupportException e) {      // 原文笔误：应为 CloneNotSupportedException
        }
        return p;
    }
}

Person p1 = new Person();
Person p2 = p1.clone();
// 因为是浅拷贝，如果修改 p1 的 birthday 字段，那么 p2 的也被修改
```

**3）`super.clone()` 的浅拷贝三条规则**：

| 字段类型 | 拷贝行为 |
|---|---|
| ① **基本类型** | **拷贝其值** |
| ② **对象** | **拷贝地址引用**，即新拷贝出的对象与原对象**共享该实例变量**；**不受访问权限限制**，它**突破了访问权限的定义：一个 `private` 修饰的变量，竟然可以被两个不同的实例对象访问** |
| ③ **String 字符串** | 拷贝的也是一个引用，**但是在修改时，它会从字符串池中重新生成新的字符串，原有字符串对象保持不变**，因此**可以认为 String 也是基本类型拷贝**（效果上等同于值拷贝） |

> [!warning] 易错点
> - `Date` 等**可变对象**是浅拷贝的最大陷阱：`p1.getBirthday().setTime(...)` 会同时改掉 `p2`。
> - 深拷贝要**逐个 clone 引用字段**：`p.birthday = (Date)this.birthday.clone();`
> - `String` 因不可变性"看起来安全"，但**数组、`Date`、`Collection`、自定义可变类都不安全**。

## 63. 推荐使用序列化进行拷贝

**1）动机**：**如果系统中大量对象使用拷贝的形式生成，每个对象写 `clone` 很复杂，使用序列化方式简单，它相当于深拷贝**。

**2）通用工具代码**：

```java
class Person implements Serializable {
    private String name;
    private Date birthday;
    ...
}  

public class CloneUtils {
	public static <T extends Serializable> T clone(T obj) {
		T cloneObj = null;
		try {
			ByteArrayOutputStream baos = new ByteArrayOutputStream();
			ObjectOutputStream oos = new ObjectOutputStream(baos);
			oos.writeObject(obj);
			oos.close();
			ByteArrayInputStream bais = new ByteArrayInputStream(baos.toByteArray());
			ObjectInputStream ois = new ObjectInputStream(bais);
			cloneObj = (T)ois.readObject();
			ois.close();
		} catch (Exception ex) {
			;                    // 原文：异常被空吞（不推荐，应记录日志或包装抛出）
		}
		return cloneObj;
	}
}
```

**3）两个注意事项**：
1. **对象的内部属性都是可序列化的**：**如果内部属性不可序列化，则会抛出异常**（`NotSerializableException`）；
2. **对于 `final`、`static` 变量的序列化问题**（见第五部分「避免用序列化类在构造函数中为不变量赋值」）。

| 对比项 | `clone()` | 序列化拷贝 |
|---|---|---|
| 拷贝深度 | 默认**浅** | **深** |
| 实现成本 | 每个类写一遍 | **一次工具方法，通用** |
| 性能 | **快**（内存复制） | **慢**（IO + 反射，通常慢几十倍） |
| 要求 | 实现 `Cloneable` | 实现 `Serializable`（含所有内部属性） |
| 构造器 | 不调用 | **不调用** |

> [!warning] 易错点
> - 序列化拷贝**性能差**，只适合"实现简单 > 性能"的场景。
> - `catch(Exception ex) { ; }` **空吞异常**会掩盖失败（返回 null），生产代码要处理。
> - `transient` 字段**不会被拷贝**（反序列化后为缺省值）。

## 64. instanceof 操作符

```java
public class Test23 {
	public static void main(String[] args) {
		// System.out.println(new Test23() instanceof String);   // 编译错误
		Test23 t = (Test23)new Object();                          // 编译通过，运行出错
	}
}
```

| 代码 | 结果 | 原因 |
|---|---|---|
| `new Test23() instanceof String` | **编译错误** | **instanceof 操作符的要求：如果两个操作数的类型都是类，其中一个必须是另一个的子类型，否则编译错误** |
| `(Test23)new Object()` | **编译通过，运行抛异常** | **编译器无法在编译阶段判断 `new Object()` 的运行期类型不是一个 Test23 类型**，因此可以编译通过 |

**运行时错误信息**：

```
java.lang.ClassCastException: java.lang.Object cannot be cast to com.java.puzzle.Type2
```

> [!warning] 易错点
> - `instanceof` 在**编译期**要求"可转换"（有继承关系），否则直接编译错误。
> - `null instanceof X` **永远返回 false**（且不会 NPE）。
> - JDK 16+ 有 **模式匹配** `if (obj instanceof String s)`，可直接绑定变量。
> - 向下转型前**先 `instanceof` 判断**，别直接强转。

## 65. 对象计数

```java
public class Test26 {
	public static void main(String[] args) {
		// 下面循环部分代码会编译错误
		/* for (int i=0 ; i<100 ;i++) 
			Creature c1 = new Creature(); */
		for (int i=0 ; i<100 ;i++)  {       // ← 正确：加大括号
			Creature c1 = new Creature();
		}
		System.out.println(Creature.getnumCreated());   // 输出 100
	}
}

class Creature {
	private static long numCreated = 0;
	public Creature() {
		numCreated ++;
	}
	public static long getnumCreated() {
		return numCreated;
	}
}
```

**知识点一（语法）**：
> **一个本地变量声明作为一条语句只能直接出现在一个语句块中**。因此 `for(...) Creature c1 = new Creature();` **编译错误**，必须加 `{ }`。

**知识点二（计数器的正确写法）**：
> 1. **用于记录创建的对象数，最好用 `long`**，因为创建的对象数**可能超过 int 范围，而不可能超过 long**；
> 2. **存在问题：没有同步**。应该做如下同步：

```java
public Creature() {
	synchronized(Creature.class) {
		numCreated ++;
	}			
}

public static synchronized long getnumCreated() {
	return numCreated;
}
```

> **或使用原子变量**：
> ```java
> private static long AutomicLong numCreated = new AutomicLong();   // 原文笔误：应为 AtomicLong
> ```

> [!warning] 易错点
> - `numCreated++` **不是原子操作**（读-改-写三步），多线程下会丢计数 → 用 `AtomicLong` 或 `LongAdder`（高并发下 `LongAdder` 更好）。
> - 原文 `AutomicLong` 是拼写错误，**正确类名是 `AtomicLong`**。
> - 计数器用 `static` 会**在所有实例间共享**，且类加载器/序列化场景会失真。

---

# 第五部分 类库：数字 / 日期 / 反射 / 序列化 / 泛型 / 注解（原文分节符「==========================类库===========================」）

> [!abstract] 本篇主线
> 类库篇是全文**最长、最杂**的一篇，按原文顺序分成五簇：**（A）数字与日期**（BigInteger 不可变、hashCode 契约、Calendar 月份从 0 开始）；**（B）类型与可见性**（域隐藏、静态方法隐藏、变量名 vs 类型名、包私有性、反射访问非公共类型、内部类反射实例化）；**（C）反射**（Class 特殊性、getDeclaredXxx vs getXxx、Accessible 性能、forName 动态加载、数组动态加载、动态代理、反射装饰模式）；**（D）序列化**（缓冲刷新、可序列化单例、serialVersionUID、final 与序列化、writeObject/readObject 私有方法）；**（E）**泛型**与注解**（擦除、强制声明实际类型、数组转型、`List<T>/List<?>/List<Object>`、枚举+注解、@Override 版本差异）。

## 66. 29、BigXxx（BigInteger / BigDecimal 不可变）

```java
public class Test27 {
	public static void main(String[] args) {
		BigInteger a1 = new BigInteger("5000");
		BigInteger a2 = new BigInteger("50000");
		BigInteger a3 = new BigInteger("500000");
		BigInteger total = BigInteger.ZERO;
		total.add(a1);
		total.add(a2);
		total.add(a3);
		System.out.println(total);   // 输出 0，而不是 555000
	}
}
```

**原因**：
> **`BigInteger` 实例是不可变的**。`String`、`BigDecimal` 以及其他**包装类型也是如此**。

**正例**：

```java
total = total.add(a1);
total = total.add(a2);
total = total.add(a3);   // 555000
```

| 类 | 是否不可变 | `add/append...` 后要重新赋值？ |
|---|---|---|
| `BigInteger` / `BigDecimal` | **不可变** | **是** |
| `String` | **不可变** | **是** |
| 包装类（`Integer` 等） | **不可变** | **是** |
| `StringBuilder` / `StringBuffer` | 可变 | 否（方法返回 this） |
| `Date` / `Calendar` | **可变** | 否 |

> [!warning] 易错点
> - `total.add(a1)` **返回值被丢弃** → 结果不变，这是最常见的 BigInteger bug。
> - 也**不要**用 `BigInteger` 做循环计数器（每次都新建对象），性能极差。
> - `BigDecimal` 的 `setScale` 同样返回新对象。

## 67. 30、覆盖 hashCode 方法（equals/hashCode 契约）

```java
public class Test28 {
	private final String first, last;
	
	public Test28(String first, String last) {
		this.first = first;
		this.last = last;
	}
	
	public boolean equals(Object o) {
		if (!(o instanceof Test28))
			return false;
		Test28 n = (Test28)o;
		return n.first.equals(first) && n.last.equals(last);
	}
	
	public static void main(String[] args) {
		Set<Test28> s = new HashSet<Test28>();
		s.add(new Test28("Mickey", "Mouse"));
		System.out.println(s.contains(new Test28("Mickey", "Mouse")));   // 输出 false
	}
}
```

**原因**：
1. **因为没有覆盖 `hashCode` 方法，使用了默认的 `Object.hashCode`，而不同的对象几乎产生不相等的散列值**；**HashSet 使用 hashCode 方法比较**（先定位桶，再 `equals`）；
2. 正确实现：
```java
public int hashCode() {
	return 37 * first.hashCode() + last.hashCode();
}
```

> [!note] 铁律
> **覆盖 `equals` 方法时，必须同时覆盖 `hashCode`。**

**hashCode 通用契约**：

| 要求 | 说明 |
|---|---|
| 一致性 | 同一对象多次调用 `hashCode()` 必须返回相同值（参与计算的字段未被修改） |
| equals 相等 → hashCode 相等 | **必须**（否则 HashMap/HashSet 失效，如本例） |
| hashCode 相等 → equals 相等 | **不要求**（哈希碰撞允许） |
| 性能 | 不相等的对象尽量产生不同散列值 |

> [!warning] 易错点
> - **把对象放进 `HashSet`/`HashMap` 后修改参与 hashCode 的字段** → 再也找不到它（同 tip 六部分的"非稳定排序"）。
> - 现代写法：`Objects.hash(first, last)`，或 Lombok `@EqualsAndHashCode`。
> - `equals` 要同时处理 `null`、`getClass()`/`instanceof`、对称性等 5 条契约。

## 68. 31、日期类型（Calendar 的月份从 0 开始）

```java
public class Test29 {
	public static void main(String[] args) {
		Calendar cal = Calendar.getInstance();
		cal.set(1999, 12, 31);
		System.out.println(cal.get(Calendar.YEAR)+" ");   // 输出 2000，而不是 1999
		Date d = cal.getTime();
		System.out.println(d.getDay());                    // 输出 1，而不是 31
	}
}
```

**问题一：年份变成 2000**

> 原因：**`Calendar` 和 `Date` 类将一月表示为 0**，因此设置为 12，`Calendar` 类**直接将其替换为下一年的第一个月**，这也就是为什么年份打印 2000。
> 解决方案：使用 `cal.set(1999, 11, 31)`，**但会引起误解，好的方式是使用 Calendar 的常量 `Calendar.DECEMBER`**。

**问题二：`d.getDay()` 返回 1 而不是 31**

> 原因：**`Date.getDay()` 方法返回的是 Date 实例所表示的"星期日期"，而不是"月份日期"**。这个返回值**基于 0，从星期日开始计算**，因此返回 1 表示"2000 年 1 月 31 日是星期一"。
> 而 **`Calendar.get(Calendar.DAY_OF_WEEK)` 返回的是基于 1 的星期日期值**，不像 `Date` 的对应方法那样返回基于 0 的值。
> 解决方案：**调用 `Calendar` 的 `get(Calendar.DAY_OF_MONTH)` 方法**。

| API | 含义 | 基数 |
|---|---|---|
| `Calendar.set(y, month, day)` 的 month | 月份 | **0-based**（0=一月） |
| `Date.getDay()` | 星期 | **0-based**（0=星期日），**已废弃** |
| `Calendar.get(Calendar.DAY_OF_WEEK)` | 星期 | **1-based**（1=星期日） |
| `Calendar.get(Calendar.DAY_OF_MONTH)` | 月内第几天 | 1-based |
| `Calendar.get(Calendar.MONTH)` | 月份 | **0-based** |

> [!warning] 易错点
> - `new Date(1999, 12, 31)` 等 `Date` 构造器**也已废弃**；月份同样是 0-based，年份要减 1900。
> - **JDK 8+ 一律用 `java.time`**：`LocalDate.of(1999, 12, 31)`（月份 **1-based**），`DayOfWeek`（枚举），彻底消灭这类陷阱。
> - `SimpleDateFormat` 的 `yyyy` vs `YYYY`（周年）、`MM` vs `mm` 是另一组经典陷阱。

## 69. 域隐藏（field hiding）

```java
class Base {
	public String className = "Base";
}

class Derived extends Base {
	private String className = "Derived";
}

public class Test30 {
	public static void main(String[] args) {
		// System.out.println(new Derived().className);   // 编译错误
	}
}
```

> [!note] 五条规则（原文）
> 1. **基类中 `className` 域被子类中的 `className` 隐藏，因为子类提供了更低的访问权限**（`private` 隐藏 `public`）。**对一个域来说，当它要隐藏另一个域时，如果隐藏域的访问权限修饰符提供的访问权限比被隐藏的域的少，是可以做到的**；
> 2. **如果对一个覆盖的方法来说，访问修饰符不能比父类的低，否则编译错误**（注意：**域与方法规则相反**）；
> 3. **如果要访问父类的被隐藏域，可以**：`((Base)new Derived()).className`；
> 4. **如果想展示覆盖行为，可以用公共方法替代公共域**：
> ```java
> class Base {
> 	public String getClassName() { return "Base"; }
> }
> class Derived extends Base {
> 	public String getClassName() { return "Derived"; }
> }
> ```
> 5. **不建议隐藏变量、或静态方法。**

| 维度 | 方法覆盖（override） | 域隐藏 / 静态方法隐藏（hide） |
|---|---|---|
| 分派方式 | **动态分派**（按运行时类型） | **静态**（按声明类型） |
| 访问权限 | **不能降低** | **可以降低**（域可以） |
| `@Override` | 可以用 | **不能用** |

> [!warning] 易错点
> - 域**没有多态**：`Base b = new Derived(); b.className` 得到 `"Base"`。
> - 父类与子类**不要定义同名字段**，是纯粹的自找麻烦。
> - 原文中 `classsName`/`className` 拼写不一致，属原文笔误。

## 70. 不要覆写静态方法（隐藏 ≠ 覆盖）

```java
class Base {
	public static void f1() {
		System.out.println("父类静态方法");
	}
	public void f2() {
		System.out.println("父类实例方法");
	}	
}

class Sub extends Base {
	public static void f1() {
		System.out.println("子类静态方法");
	}
	public void f2() {
		System.out.println("子类实例方法");
	}	
}

// 执行
Base b = new Sub();
b.f1();     // 父类静态方法
b.f2();     // 子类实例方法
```

**原因**：
> **对于静态方法，运行时是根据"声明类型"去调用，而不是运行时真实类型。**

**隐藏与覆盖的区别**：

| 区别 | 隐藏（静态方法） | 覆盖（实例方法） |
|---|---|---|
| ① 表现形式 | **不能使用 `@Override`** | 可以用 `@Override` |
| ② 职责不同 | **隐藏的目的是抛弃父类静态方法，重现子类方法**（如 `Sub.f1()` 的出现是为了覆盖 `Base.f1()`），**期望父类静态方法不要破坏子类的业务行为** | **覆盖是将父类的行为增强或减弱，延续父类行为** |

> [!warning] 易错点
> - 静态方法调用**在编译期就已绑定**（`invokestatic`），引用声明成什么类型就调谁。
> - **不要用实例引用调用静态方法**（`b.f1()`），应写 `Base.f1()`，IDE 会给出警告。
> - 子类定义同签名静态方法时，**返回类型、参数、throws 都要满足隐藏规则**，否则编译错误。

## 71. 静态方法代替实例方法（性能）

> [!note] 结论
> **与 static 方法相比，实例方法需要维护一张类似虚函数表的结构，需要调用更多资源。对于一些常用工具类，没必要重载的，声明为 `static`，以便快速调用。**

| 对比 | 实例方法 | static 方法 |
|---|---|---|
| 分派 | **虚分派**（vtable / itable 查找，可被内联消除） | **静态绑定**（`invokestatic`） |
| 可否多态 | 可以 | 不可以（隐藏而非覆盖） |
| 可否访问实例状态 | 可以 | 不可以 |
| 适用场景 | 有状态的业务对象 | **无状态工具类**（`Math`、`Collections`、`StringUtils`） |

> [!warning] 易错点
> - 现代 JIT 会做**虚方法内联/类层次分析（CHA）**，单实现时实例方法的调用开销**基本可消除**——不要为了微优化牺牲可测试性（static 方法难以 mock）。
> - 工具类应同时 **`private` 化构造器**，防止被实例化。

## 72. 33、类型名和变量名（变量名优先于类型名）

> [!info] 原文编号提示
> 原文从 `31、日期类型` 直接跳到 `33、类型名和变量名`，**缺失 32**；后文又从 `34` 跳到 `36`，**缺失 35**。本笔记全部照录原编号，不做补齐。

```java
public class Test31 {
	public static void main(String[] args) {
		System.out.println(X.Y.Z);            // 输出 White，而不是 Black
		System.out.println(((X.Y)null).Z);    // 输出 Black
	}
}

class X {
	static class Y {
		static String Z = "Black";
	}
	static C Y = new C();      // 变量名 Y 与类型名 Y 同处一个作用域
}

class C {
	String Z = "White";
}
```

**规则**：
1. **当一个变量和一个类型具有相同名字时，并且它们位于相同的作用域时，变量名具有优先权**（`X.Y.Z` 中的 `Y` 被解析为变量 → `C` 实例 → `White`）。类似的，**变量名和类型名可以掩盖包名**；
2. **一般使用标准命名规则就不会遇到变量名和类型名相同的情况**；
3. 为了避免常量名与类名冲突，**在类名中应该将首字母拼缩词当做普通的词处理**：一个表示全局唯一标识的类应该被命名为 **`Uuid`**，而不是 `UUID`。为了避免变量名与包名的冲突，**请不要使用顶层的包名或域名作为变量名**，即 `com`、`org`、`net` 等。

**如何强制访问类型（打印 Black）**：

```java
// 方式一：在"只允许出现类型、不允许出现变量"的语法上下文中使用该名字
System.out.println(((X.Y)null).Z);
// 用一个表达式 (X.Y)null 而不是类型名来访问一个静态成员是合法的

// 方式二：在类型变量声明的 extends 子句中使用 X.Y
public static <T extends X.Y> void main(String[] args) {
	System.out.println(T.Z);
}
```

> [!warning] 易错点
> - 这属于**" obscuring（掩蔽）"**：变量掩蔽类型、类型掩蔽包。Java 的命名空间有 6 类，**查找顺序固定**。
> - 遵循命名规范即可 100% 避免：类型名首字母大写（`Uuid`）、变量名首字母小写、包名全小写。

## 73. 34、包私有性（包私有方法不能被跨包覆盖）

```java
// 该类在 hack 包下
package hack;
import click.CodeTalk;
public class TypeIt {
	private static class ClickIt extends CodeTalk {
		void printMessage() {
			System.out.println("Hack");
		}
	}
	public static void main(String[] args) {
		ClickIt it = new ClickIt();
		it.doIt();      // 输出 click，而不是 Hack
	}
}

// 该类在 click 包下
package click;
public class CodeTalk {
	public void doIt() {
		printMessage();       // ← 这里调用的是 CodeTalk.printMessage
	}
	void printMessage() {     // 包私有，只有 click 包内可见
		System.out.println("Click");
	}
}
```

> [!note] 原因与结论
> 1. **一个包内私有方法不能被位于另外一个包中的某个方法直接覆盖**；
> 2. 如果需要被覆盖，**必须在 `click.CodeTalk` 类的方法中添加 `protected` 或 `public`，并且在 `hack.TypeIt` 相应方法中添加限制性更小的修饰符**；
> 3. **虽然包内私有方法不能被覆盖，但是它们可以被顺利继承**（只是"看不见"，所以无法覆盖）。

> [!warning] 易错点
> - **包私有方法不参与虚分派**，跨包子类定义的同名方法是**另一个全新方法**，不会覆盖父类。
> - 误以为"覆盖了其实是隐藏" → 框架回调时调到父类实现，行为不符预期。
> - 想让子类扩展，**用 `protected`**（或 `public`）。

## 74. 36、访问权限问题（反射访问非公共类型）

**场景一：反射 `HashMap$HashIterator` 的方法**

```java
public class Test33 {
	public static void main(String[] args) throws Exception {
		Set<String> s = new HashSet<String>();
		s.add("foo");
		Iterator it = s.iterator();
		Method m = it.getClass().getMethod("hasNext");     // ← it.getClass() 是内部类
		System.out.println(m.invoke(it));                   // 运行时错误
	}
}
```

**错误信息**：

```
java.lang.IllegalAccessException: Class com.java.puzzle.Test33 can not access a member of class java.util.HashMap$HashIterator with modifiers "public final"
```

**原因**：
> **该问题不在于该方法的访问级别（因为该方法是 public 的），而在于该方法所在的"类型的"访问级别**。该类是 **`java.util.HashMap` 的内部类 `HashIterator`**，因此报错。**访问位于其他包中的非公共类型的成员是不合法的。**

**解决方案**：

```java
Method m = Iterator.class.getMethod("hasNext");
// 因为 hasNext 方法声明在一个公共类型 java.util.Iterator 中，所以它的类对象应该被用于反射访问
```

> [!note] 三条原则（原文）
> 1. **使用反射访问某个类型时，使用表示某种"可访问类型"的 Class 对象**；
> 2. **只有在实例化时才使用反射，而方法调用都通过使用接口进行**；
> 3. **访问其他包中的非公共类型的成员是不合法的，即使这个成员同时也被声明为某个公共类型的公共成员也是如此**。

**场景二：包私有类型的公共字段**

```java
package library;
public class Api {
	static class PackagePrivate {
	}
	public static PackagePrivate member = new PackagePrivate();
}

package client;
import libarary.Api;      // 原文笔误：应为 library.Api
class Client {
	public static void main(String[] args) {
		// System.out.println(Api.member.hashCode());        // 编译错误
		System.out.println(((Object)Api.member).hashCode()); // 正解
	}
}
```

**编译错误信息**：`Object.hashCode() isn't defined in a public`

> 1. 原因：**`hashCode` 是通过一个限定类型（`member`）进行调用的，client 类访问不到这个类型，因为它是包级私有的**；
> 2. 解决方案：**将 `Api.member` 转型成 `Object`**。

> [!warning] 易错点
> - 反射时要拿**接口/公共类型的 `Class`**（`Iterator.class`）而不是**运行时实现类**（`it.getClass()`），否则 `invoke` 抛 `IllegalAccessException`。
> - 也可以 `method.setAccessible(true)`（见 tip 78），但 JDK 9+ 模块系统会额外拦截（`InaccessibleObjectException`）。
> - 公共类暴露包私有类型的成员，是 API 设计的缺陷。

## 75. 37、反射构造内部类对象

```java
public class Test34 {
	public static void main(String[] args) throws Exception {
		new Test34().greetWorld();
	}
	
	private void greetWorld() throws Exception {
		System.out.println(Inner.class.newInstance());   // 运行时错误
	}
	
	public class Inner {                                 // 非静态内部类
		public String toString() {
			return "Hi";
		}
	}
}
```

**错误信息**：

```
java.lang.InstantiationException: com.java.puzzle.Test34$Inner
```

**原因**：
> **一个非静态的嵌套类的构造器，在编译的时候会将一个隐藏的参数作为它的第一个参数，这个参数是外围类的实例**。但这种**隐式传递的方式只适用于普通的构造器调用**（也就是不使用反射的情况）。**当使用反射时，这个隐藏的参数需要显式（给出）**。对于使用 `newInstance()` 方法是不可能做到的。

**修改方法**：

```java
Constructor c = Inner.class.getConstructor(Inner.class);
System.out.println(c.newInstance(Outer.this));
```

> [!note] 两条建议（原文 3、4 点）
> 1. **除非确实需要一个外围类实例，否则优先使用静态成员类而不是非静态成员类**；
> 2. **避免使用反射实例化内部类**。

> [!warning] 易错点
> - 非静态内部类的构造器签名形如 `Inner(Outer this$0)`；反射时要用 `getConstructor(Outer.class)` 并传入外围实例。
> - 原文给出的 `getConstructor(Inner.class)` 应为 `getConstructor(Test34.class)`（外围类类型），属原文笔误。
> - `Class.newInstance()` 自 **JDK 9 起已弃用**，改用 `clazz.getDeclaredConstructor().newInstance()`。

## 76. 注意 Class 类的特殊性

**1）Class 是什么**：使用 `ClassLoader` 将 class 文件加载到内存中后，**内存中的数据是如何描述一个类**？Java 使用**元类**来描述加载到内存中的数据，**这就是 `Class` 类，它是一个"描述类的类对象"，Class 类是"类中类"**。

**2）Class 类的三个特点**：

| 特点 | 说明 |
|---|---|
| ① **无构造函数** | Class 类没有构造函数，**不能实例化**；Class 对象是在**加载类时由 Java 虚拟机通过调用类加载器中的 `defineClass` 方法自动构造的** |
| ② **可以描述基本类型** | 虽然 **8 个基本类型在 JVM 中并不是一个对象**（它们一般存在于栈内存中），但是 Class 仍然能够描述它，例如 **`int.class` 表示 int 类型的类对象** |
| ③ **其对象都是单例模式** | **一个类只有一个 Class 对象，一个 Class 对象只对应一个类** |

**3）代码验证**：

```java
// 类的属性 class 所引用的对象与实例对象的 getClass 返回值相同
String.class.equals(new String().getClass());                  // true
// Class 实例对象不区分泛型
ArrayList.class.equals(new ArrayList<String>().getClass());    // true
```

**4）获取 Class 对象的三种途径（反射入口）**：

```java
// ① 类属性方式
Class c1 = String.class;
// ② 对象的 getClass 方法
Class c2 = new String().getClass();
// ③ forName 方法加载
Class c3 = Class.forName("java.lang.String");
```

> [!note] 关键点
> **Class 类是反射入口，只有获得一个类的描述对象后才能动态加载、调用。**

> [!warning] 易错点
> - `getClass()` 要求**已有实例**；`Class.forName()` 会**触发类初始化**（静态块执行），而 `String.class` **不会**。
> - 同一个类被**不同类加载器**加载 → **不同的 Class 对象** → `equals` 为 false、`instanceof` 失败（"同一个类"却不兼容）。
> - `int.class` 与 `Integer.class` **是两个不同的 Class 对象**（`Integer.TYPE == int.class`）。

## 77. 适时选择 getDeclaredXxx 和 getXxx

> [!note] 核心区别
> 1. Class 类提供了很多 `getDeclaredXxx` 和 `getXxx` 方法，`getDeclaredMethod` 和 `getMethod` 成对出现。区别：**`getMethod` 获得的是 public 级别的方法，`getDeclaredMethod` 获得不受访问权限约束（的方法）**；
> 2. 其他的 `getDeclaredConstructors` 和 `getConstructors`、`getDeclaredFields` 和 `getFields` **类似**。

| 方法对 | `getXxx` | `getDeclaredXxx` |
|---|---|---|
| 方法 | `getMethod(s)` — 仅 **public**，**含继承来的** | `getDeclaredMethod(s)` — **所有修饰符**，**仅本类声明的** |
| 构造器 | `getConstructors()` — 仅 public | `getDeclaredConstructors()` — 全部（含 private） |
| 字段 | `getFields()` — 仅 public，含继承 | `getDeclaredFields()` — 全部，仅本类 |

> [!warning] 易错点
> - **`getDeclaredXxx` 不会返回继承来的成员**，要拿父类私有字段必须递归 `getSuperclass()`。
> - 拿到非 public 成员后**还要 `setAccessible(true)`** 才能真正访问（见下一条）。
> - `getMethod` 会搜父类/接口的 public 方法，这也是 tip 74 中"用接口 Class"可行的原因。

## 78. 反射访问属性或方法时将 Accessible 设置为 true

**1）推荐写法**：

```java
Method method = ...;
if (!method.isAccessible())
    method.setAccessible(true);
method.invoke(obj, args);
// 通过反射执行方法时，在 invoke 前检查 Accessible 属性，是好习惯
```

**2）反直觉：`isAccessible()` 返回 false 但 `invoke` 却能成功**

```java
public class Foo {
    public final void doStuff() {
        ...
    }
}
// 貌似应该可以访问，但 method.isAccessible() 返回 false，
// 却可以执行 method.invoke(obj, args)
```

**原因**：
> **`Accessible` 属性并不是语法层级理解的"访问权限"，而是指"是否更容易获得，是否进行安全检查"。**

**3）性能原理（原文 3、4 点）**：
1. **动态执行一个类或方法的执行时都要受 Java 安全体系制约，而安全的处理非常耗资源（性能非常低）**；因此对于运行时要执行的方法或要修改的属性，就提供了 `Accessible` 可选项：**让开发者决定是否逃避安全体系**；
2. **`AccessibleObject` 类是 `Field`、`Method`、`Constructor` 的父类**，决定其**是否可以快速访问而不进行访问控制检查**。该类中有一个 **`boolean override` 属性**，用来保存是否进行安全检查，**`isAccessible` 方法体就是返回该属性的值**。
3. **`Accessible` 属性只是用来判断是否进行安全检查，如果不需要则直接执行，性能提高**：**大量反射情况下，设置 `Accessible` 为 `true` 可以提升性能 20 倍以上**。

**4）结论（原文第 5 点）**：**在操作 `Field`、`Method`、`Constructor` 对象时，一定要设置 `Accessible` 属性为 `true`。**

| 项 | 数值 / 说明 |
|---|---|
| 性能提升 | **20 倍以上**（原文，大量反射场景） |
| 作用 | 跳过**访问控制检查**（不是"授权"） |
| JDK 9+ | 模块系统下会有 `InaccessibleObjectException`，需 `--add-opens` |
| JDK 17+ | 强封装 JDK 内部 API，反射 `java.*` 内部成员被严格限制 |

> [!warning] 易错点
> - `setAccessible(true)` **不能**让你访问 JDK 模块内部（JDK 9+ 强封装），需要启动参数。
> - JDK 9+ `isAccessible()` 被**弃用**，改用 `canAccess(obj)`。
> - 反射调用即使 `setAccessible(true)`，仍比直接调用慢（含装箱、方法查找）；热路径要缓存 `Method` 对象。

## 79. 使用 forName 动态加载类文件

**1）定义**：**动态加载是指在程序运行时加载需要的类库文件**，此动态加载**通常是通过 `Class.forName(String)` 实现的**。

**2）与 import 的区别**：**一般情况，使用关键字 `import` 产生依赖包，JVM 在启动时就会自动加载所有依赖包下的类文件**。（注意：实际是**按需加载**，原文表述偏简化，但"编译期依赖 vs 运行期加载"的区别成立。）

**3）动态加载的意义**：
> **加载一个类即表示要初始化该类的 static 变量，特别是 static 代码块，这里可以做大量工作，比如注册、初始化环境等。**
> **比如 JDBC 中使用 `Class.forName("com.mysql.jdbc.Driver")`，Driver 类在 static 代码块中将自己注册到 `DriverManager` 中。**

**4）关键补充**：**如果没有 static 属性或 static 代码块，`forName` 只是加载类，不执行任何代码。**

| 方式 | 是否初始化（执行静态块） |
|---|---|
| `Class.forName("X")` | **是** |
| `Class.forName("X", false, loader)` | 否（仅加载） |
| `X.class` | 否 |
| `ClassLoader.loadClass("X")` | 否 |

> [!warning] 易错点
> - **JDBC 4.0（JDK 6+）起有 SPI 自动发现**（`META-INF/services/java.sql.Driver`），`Class.forName` 不再是必须的；但老教程仍有。
> - `Class.forName` 用的**类加载器是调用者的类加载器**，在容器/OSGi 中容易 `ClassNotFoundException`。
> - 抛 `ClassNotFoundException`（受检查）、`NoClassDefFoundError`（链接失败）、`ExceptionInInitializerError`（静态块抛异常）。

## 80. 动态加载不适合数组

**1）约束**：
> **`forName` 要加载一个类，不能是 8 个基本类型；其次，类必须有可追索的路径，否则报 `ClassNotFoundException`。**

**2）数组为什么不行**：

```java
Class.forName("java.lang.String[]");   // 抛 ClassNotFoundException
```

> 理论上认为 `String[]` 是一个类型声明，将其作为 forName 参数应该可以，但上面代码会报 `ClassNotFoundException`。
> **原因：虽然数组是一个类，但编译器编译后会为不同的数组类型生成不同的类：**

| 元素类型 | 编译后类型 |
|---|---|
| `byte[]` | `[B` |
| `char[]` | `[C` |
| `Double[]` | `[D` |
| `Float[]` | `[F` |
| `Int[]` | `[I` |
| `Long[]` | `[J` |
| `Short[]` | `[S` |
| `Boolean` | `[Z`（原文缺方括号，实为 `boolean[]`） |
| 引用类型（如 `String[]`） | `[L` + 引用类型（eg：`[Ljava.lang.String;`） |

**3）加载数组类（但不生成实例）**：

```java
Class.forName("[Ljava.lang.String;");
```

> 上述代码**没有意义**，它**不能生成一个数组对象**，只是把一个 String 类型的数组类加载到内存（如果内存没有该类），**并不能通过 `newInstance` 方法生成一个实例对象，因为它没有定义数组长度**。

**4）正确做法：用 `Array.newInstance`**

```java
// 动态创建数组
String[] strs = (String[])Array.newInstance(String.class, 8);
// 创建一个多维数组
int[][] ints = (int[][])Array.newInstance(int.class, 2, 3);
```

> [!note] 结论（原文第 5 点）
> **通过反射操作数组时使用 `Array` 类，不要采用通用的反射处理 API。**

> [!warning] 易错点
> - 数组类的名字是 **JVM 内部描述符**（`[I`、`[Ljava.lang.String;`），不是 Java 源码名。
> - 原文表格中 `Boolean → [Z` 缺少 `[]`，且写的是包装类型 `Double[]/Int[]/Boolean`，与真实 JVM 描述符（`[D` = `double[]`、`[I` = `int[]`、`[Z` = `boolean[]`）在**大小写**上不严格对应，属原文笔误，照录并提示。
> - `Array.newInstance(int.class, 2, 3)` 生成 **2 行 3 列**的 `int[2][3]`。

## 81. 动态代理可以使代理模式更灵活

**1）静态代理的写法（作为对比）**：

```java
// 抽象主题
interface Subject {
    public void request();
}
// 具体主题
class RealSubject implements Subject {
    public void request() {...}
}
// 代理（静态）：代理角色把相关逻辑委派给了具体主题角色
class Proxy implements Subject() {          // 原文笔误：应为 implements Subject
    private Subject subject = null;
    ...
    public void request() {
        this.doBefore();
        subject.request();
        this.doAfter();
    }
}
```

> Java 还提供了 **`java.lang.reflect.Proxy` 用于动态代理**，只需要定义**抽象主题和具体主题角色**（不用写代理类）。

**2）动态代理处理器**：

```java
// 动态代理处理器
class SubjectHandler implements InvocationHandler {
    private Subject subject;
    ..
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        // 预处理
        ..
        // 直接调用被代理类方法
        Object obj = method.invoke(subject, args);
        // 后处理
        ...
        return obj;
    }
}
```

**原理（原文第 2 点）**：
> **动态代理是根据"被代理的接口"生成所有方法的**——也就是说给定一个（或多个）接口，动态代理会宣称"**已经实现了该接口下的所有方法了**"。动态代理怎么才能实现代理接口中的方法呢？**在默认情况下，所有方法的返回值都是空**——虽然代理已经实现它，但没有任何逻辑。怎么实现逻辑？**就是通过 `InvocationHandler` 的实现类实现。**

**3）调用方式**：

```java
// 具体主题角色，也就是被代理类
Subject subject = new RealSubject();
// 代理实例的处理 Handler
InvocationHandler handler = new SubjectHandler(subject);
// 当前加载器
ClassLoader cl = subject.getClass().getClassLoader();
// 动态代理（原文写法；真实 API 为 Proxy.newProxyInstance(...)）
Subject proxy = (Subject)Proxy.newInstance(cl, subject.getClass().getInterfaces(), handler);
proxy.request();
```

> [!note] 结论（原文第 4 点）
> **动态代理对于实现通用代理很有用，这样就避免写多个静态代理类了。**

| 维度 | 静态代理 | 动态代理（JDK Proxy） |
|---|---|---|
| 代理类 | 手写，编译期确定 | **运行期生成**（`$Proxy0`） |
| 要求 | 无 | **必须实现接口** |
| 增强逻辑 | 分散在各代理类 | 集中在一个 `InvocationHandler` |
| 适用 | 少量固定代理 | **通用 AOP**（Spring AOP、MyBatis Mapper、RPC） |

> [!warning] 易错点
> - 原文写的 `Proxy.newInstance(...)` **不是真实 API**，正确是 **`Proxy.newProxyInstance(ClassLoader, Class<?>[], InvocationHandler)`**，属原文笔误。
> - **JDK 动态代理只能代理接口**；要代理类用 **CGLIB / ByteBuddy**（Spring 默认对无接口类用 CGLIB）。
> - `invoke` 里**不要**对 `proxy` 再调方法（会递归），应调 `method.invoke(target, args)`。
> - 代理对象的 `toString`/`hashCode`/`equals` 也会走 `invoke`。

## 82. 使用反射增加装饰模式的普遍性

**1）代码（原文示例：给老鼠加能力）**：

```java
interface Animal {
    public void doStuff();
}
// 老鼠
class Rat implements Animal {
    public void doStuff() {
        ...
    }
}
// 定义特别老鼠的一些能力
interface Feature {
    public void load();
}
// 飞行能力
class FlyFeature implements Feature {
    public void load() {...}
}
// 钻地能力
class DigFeature implements Feature {
    public void load() {...}
}

/* 把这些能力赋给一个特别的老鼠
     一个装饰类型必须是 Compent（即 Animal）的子类型，它必须要实现 doStuff，
     这个 doStuff 委托给了动态代理执行
*/
class DecorateAnimal implements Animal {
    // 被包装的动物
    private Animal animal;
    // 使用哪一个包装器
    private Class<? extends Feature> clz;
    public DecorateAnimal(Animal _animal, Class<? extends Feature> _clz) {
        animal = _animal;
        clz = _clz;
    }
    @Override
    public void doStuff() {
        InvocationHandler handler = new InvocationHandler() {
            public Object invoke(Object p, Method m, Object[] args) throws Throwable {
                Object obj = null;
                // 设置包装条件，如果是 public 方法才调用
                if (Modifier.isPublic(m.getModifiers())) {
                    obj = m.invoke(clz.newInstance(), args);
                }
                animal.doStuff();
                return obj;
            }
        };
        ClassLoader cl = getClass().getClassLoader();
        Feature proxy = (Feature)Proxy.newInstance(cl, clz.getInterfaces(), handler);
        proxy.load();
    }
}

// 调用方式
Animal Jerry = new Rat();
Jerry = new DecorateAnimal(Jerry, FlyFeature.class);
Jerry = new DecorateAnimal(Jerry, DigFeature.class);
Jerry.doStuff();
```

> [!note] 结论（原文第 2 点）
> **此类是一个比较通用的装饰模式，只需要定义被装饰的类以及装饰类即可，装饰行为由动态代理实现，实现了装饰类和被装饰类完全解耦。**

> [!warning] 易错点
> - `clz.newInstance()` 每次 `doStuff` 都新建能力对象，且要求 **`Feature` 实现有无参构造器**。
> - 该实现用 `Modifier.isPublic` 做过滤，属于很粗糙的约定；真实装饰器应显式实现接口方法。
> - 装饰模式与代理模式结构相同、意图不同：**装饰=增强功能（对客户端透明地叠加），代理=控制访问**。

## 83. 缓冲（System.out 的自动刷新条件）

```java
public class Test35 {
	public static void main(String[] args) {
		String greeting = "Hello World";
		for (int i = 0; i < greeting.length(); i++) {
			System.out.write(greeting.charAt(i));
		}
		System.out.flush();     // ← 不加这一行就什么都不输出
	}
}
```

**现象**：
> **`write` 方法只会使用其输入参数的低位字节**，所以只要是非 ASCII，会打印错乱。但 `Hello World` 全部是 ASCII 字符，理论上应该输出 "Hello World"，**但实际上没有输出任何东西**。

**原因（原文）**：
1. **`System.out` 是带缓冲的，但缓冲从来没有刷新过**；
2. `System.out` 和 `System.err` 都继承自 `PrintWriter`（**注：真实 JDK 中 `System.out` 是 `PrintStream`，此处照录原文说法**），该类的**自动刷新触发条件是：当一个字节数组被写入、或者调用 `println`、或者一个换行字符或字节（`\n`）被写入后，`flush` 方法会被自动调用**。

**解决方法**：**在循环外加入 `System.out.flush()`**。

| 触发自动 flush 的动作 | 是否触发 |
|---|---|
| 写入**字节数组** | 是 |
| 调用 **`println`** | 是 |
| 写入**换行符 `\n`** | 是 |
| 调用 **`write(int)`** | **否** ← 本例的情况 |
| 调用 **`print(String)`** | **否**（除非含 `\n`） |

> [!warning] 易错点
> - `System.out.write(c)` 只写**低 8 位**，中文字符会被截断成乱码。
> - 长期运行的程序（尤其重定向到文件/管道）**必须显式 flush**，否则缓冲区满之前看不到输出。
> - 用 `try-with-resources` 或 `finally` 关闭流时会自动 flush。

## 84. 可序列化单例（readResolve）

```java
public class Test36 {
	public static void main(String[] args) {
		Dog newDog = (Dog)deepCopy(Dog.INSTANCE);
		System.out.println(newDog == Dog.INSTANCE);   // 输出 false（反序列化破坏了单例）
	}
	
	static public Object deepCopy(Object obj) {
		try {
			ByteArrayOutputStream bos = new ByteArrayOutputStream();
			new ObjectOutputStream(bos).writeObject(obj);			
			ByteArrayInputStream bin = new ByteArrayInputStream(bos.toByteArray());
			return new ObjectInputStream(bin).readObject();
		} catch (Exception e) {
			throw new IllegalArgumentException(e);
		}
	}
}

class Dog implements Serializable {
	public static final Dog INSTANCE = new Dog();
	private Dog() {}
	public String toString() { return "woof"; }
	private Object readResolve() {
		return INSTANCE;      // ← 关键：把反序列化出来的新对象替换回唯一实例
	}
}
```

**原理（原文）**：
1. 输出 false，**表明不是单例的 `Dog.INSTANCE`**；
2. 原因：**反序列化会调用默认的构造器**（严格说是绕过了构造器，通过字节流重建对象）；
3. 解决方法：**加入 `readResolve` 方法，它将默认的构造器转变为一个隐藏的静态工厂，以返回原来的 Dog**；
4. **一个实现了 `Serializable` 的单例类，必须有一个 `readResolve`，用以返回唯一实例**；
5. **如果编写的可序列化类没有包含 public、protected 构造函数，可以使用一个 `readResolve` 方法**。

| 实现单例的方式 | 能否防反序列化破坏 | 能否防反射破坏 |
|---|---|---|
| 饿汉/懒汉 + private 构造器 | **否** | 否 |
| + `readResolve()` | **是** | 否 |
| **枚举单例**（`enum Singleton { INSTANCE }`） | **是** | **是**（JVM 保证） |

> [!warning] 易错点
> - `readResolve` 的返回类型是 `Object`，可以是 `private`/`protected`（JDK 通过反射调用）。
> - 反序列化还会破坏 **`equals`/`hashCode` 语义**（出现第二个"相同"实例）。
> - **《Effective Java》推荐：单例就用枚举实现**，天然防序列化与反射攻击。

## 85. 显示声明 serialVersionUID

**1）为什么 Eclipse 会提示增加 Serial Version ID**：
> 当编写了一个 `Serializable` 接口的类，Eclipse 会提示需要增加一个 **Serial Version ID**。

**2）问题场景**：
> **在网络上传输对象时，如果在客户端的类 A 和服务端的类 A 不一致**（客户端增加了一个属性，而服务端的类 A 没有这个属性），**在反序列化时会报错，类版本发生变化**。

**3）JVM 如何判断类版本**：
> **通过 `SerialVersionUID`，即流标识符**。可以显示声明：
> ```java
> private static final long serialVersionUID = xxxL;
> ```
> 也可以**隐式声明**（编译器自动生成），生成是**根据包名、类名、继承关系等诸多因子计算的，基本上唯一**。

**4）反序列化时的比较规则**：
> **JVM 在反序列化时，会比较"流中的 `SerialVersionUID`"和"本地类的 `SerialVersionUID`"是否相同**；如果**相同则认为类没有变化，可以把数据 load**；如果**不相同，报错**（`InvalidClassException`）。

**5）显式声明的"欺骗"作用（向上兼容）**：
> 但有时，当类改变不大时，JVM 是否可以把对象反序列化？**这就依靠显示声明 `SerialVersionUID`，欺骗 JVM，这样类就向上兼容了**。比如服务端向客户端传递类的序列化数据，**服务端类 A 增加了一个属性，而客户端类 A 没有增加**，当它们都使用相同的 `serialVersionUID`（如 `55799L`）时，**JVM 在反序列化时不会报错，只是客户端读取不到新增的业务属性而已**。

### 85.1 序列化允许重构（只要 serialVersionUID 相同）

**重构前**：

```java
public class Person
    implements java.io.Serializable
{
    public Person(String fn, String ln, int a)
    {
        this.firstName = fn; this.lastName = ln; this.age = a;
    }
    public String getFirstName() { return firstName; }
    public String getLastName() { return lastName; }
    public int getAge() { return age; }
    public Person getSpouse() { return spouse; }
    public void setFirstName(String value) { firstName = value; }
    public void setLastName(String value) { lastName = value; }
    public void setAge(int value) { age = value; }
    public void setSpouse(Person value) { spouse = value; }
    public String toString()
    {
        return "[Person: firstName=" + firstName + 
            " lastName=" + lastName +
            " age=" + age +
            " spouse=" + spouse.getFirstName() +
            "]";
    }    
    private String firstName;
    private String lastName;
    private int age;
    private Person spouse;
}
```

**重构后（增加 `Gender` 枚举字段）**：

```java
enum Gender
{
    MALE, FEMALE
}

public class Person
    implements java.io.Serializable
{
    public Person(String fn, String ln, int a, Gender g)
    {
        this.firstName = fn; this.lastName = ln; this.age = a; this.gender = g;
    }
    public String getGender() { return gender; }
    public void setGender(Gender value) { gender = value; }
    ...
    private String firstName;
    private String lastName;
    private int age;
    private Person spouse;
    private Gender gender;      // ← 新增字段
}
```

> **它们有同样的 serialVersionUID。不仅可以从原始对象 Person 的序列化数据创建 PersonV2 对象（当出现新字段时，新字段被设为缺省值，最常见的是 "null"），还可以反过来做：即从 PersonV2 的数据通过反序列化得到 Person。**

### 85.2 序列化并不安全

> ① **序列化二进制格式完全编写在文档中，并且完全可逆**。实际上，**只需将二进制序列化流的内容转储到控制台，就足以看清类是什么样子，以及它包含什么内容**。
> **当通过 RMI 进行远程方法调用时，通过连接发送的对象中的任何 private 字段几乎都是以明文的方式出现在套接字流中。**
>
> 防护思路：**可以通过在 Serializable 对象上提供一个 `writeObject` 方法来保护，可以对敏感字段加入算法**。假设 `Person` 类中的敏感数据是 `age` 字段，**可以在序列化之前在 `writeObject` 方法中模糊化该数据，将数位循环左移一位，然后在反序列化之后复位**。

> [!warning] 易错点
> - 序列化流**不是加密**，不要把密码/密钥放进可序列化对象。
> - **不要反序列化不可信来源的数据**——这是大量 Java 反序列化 RCE 漏洞（Commons-Collections、Fastjson 等）的根源。JDK 9+ 有 **`ObjectInputFilter`（JEP 290）**可加白名单。

### 85.3 序列化允许将代理放在流中（writeReplace / readResolve）

> **如果首要问题是序列化，那么最好指定一个 flyweight 或代理放在流中。为原始 Person 提供一个 `writeReplace` 方法，可以序列化不同类型的对象来代替它。类似地，如果反序列化期间发现一个 `readResolve` 方法，那么将调用该方法，将替代对象提供给调用者。**

```java
class PersonProxy
    implements java.io.Serializable
{
    public PersonProxy(Person orig)
    {
        data = orig.getFirstName() + "," + orig.getLastName() + "," + orig.getAge();
        if (orig.getSpouse() != null)
        {
            Person spouse = orig.getSpouse();
            data = data + "," + spouse.getFirstName() + "," + spouse.getLastName() + "," 
              + spouse.getAge();
        }
    }

    public String data;
    private Object readResolve()
        throws java.io.ObjectStreamException
    {
        String[] pieces = data.split(",");
        Person result = new Person(pieces[0], pieces[1], Integer.parseInt(pieces[2]));
        if (pieces.length > 3)
        {
            result.setSpouse(new Person(pieces[3], pieces[4], Integer.parseInt(pieces[5])));
            result.getSpouse().setSpouse(result);
        }
        return result;
    }
}

public class Person
    implements java.io.Serializable
{
    ...
    private Object writeReplace()
        throws java.io.ObjectStreamException
    {
        return new PersonProxy(this);     // ← 序列化时改成写代理对象
    }
    ...
}
```

**补充（校验）**：
> **对于序列化的对象，这意味着验证字段，以确保在反序列化之后它们仍具有正确的值。可以实现 `ObjectInputValidation` 接口，并覆盖 `validateObject()` 方法。如果调用该方法时发现某处有错误，则抛出一个 `InvalidObjectException`。**

| 回调方法 | 时机 | 用途 |
|---|---|---|
| `writeReplace()` | **序列化前**（早于 `writeObject`） | 替换被写出的对象 |
| `writeObject()` | 序列化时 | 自定义字段写出（私有方法） |
| `readObject()` | 反序列化时 | 自定义字段读入（私有方法） |
| `readResolve()` | **反序列化后**（晚于 `readObject`） | 替换最终返回的对象 |
| `validateObject()` | 实现 `ObjectInputValidation` 时 | 校验字段合法性 |

## 86. 避免用序列化类在构造函数中为不变量赋值

**情形 1：final 属性是"直接量"** → 反序列化时**会重新计算**

```java
public class Person implements Serializable {
    private static final long serialVersionUID = -34242L;
    public final String name = "aaa";
}
```
> 比如 name 属性修改成了"德天使"（版本升级为 V2.0），那么**反序列化对象的 name 值就是"德天使"**（**static 变量不同，static 变量就根本不会保存到数据流中**）。也就是说，**如果 final 属性是一个直接量，在反序列化时就会重新计算**。

**情形 2：在构造函数中给 final 赋值** → 反序列化时**不会**重新计算

```java
// 客户端代码
public class Person implements Serializable {
    private static final long serialVersionUID = -34242L;
    public final String name;
    public Person() {
        name = "aaa";
    }
}
// 服务器端代码（升级版），保持 serialVersionUID 不变
public class Person implements Serializable {
    private static final long serialVersionUID = -34242L;
    public final String name;
    public Person() {
        name = "bbb";
    }
}
```

> **当客户端向服务端写入对象流时，在反序列化时 name 被复制为 aaa。为什么？**
> **因为在反序列化时，构造函数是不执行的。**JVM 从数据流中获取一个 Object 对象，然后根据流中的类文件描述信息（而不是类）查看发现 **final 变量需要重新计算**，于是需要引用服务端 name 的属性值，而此时 **JVM 又发现 name 竟然没有赋值，不能引用**，于是它很"聪明"地**不再初始化，保持原值状态**，因此**它引用客户端写入对象流中的 name 属性，即 aaa**。

**三种反序列化时 final 变量不会重新赋值的情况（原文总结）**：

| 序号 | 情况 |
|---|---|
| ① | **通过构造函数为 final 变量赋值** |
| ② | **通过方法返回值为 final 变量赋值** |
| ③ | **final 修饰的属性不是基本类型** |

```java
// ② 的示例（原文代码，注意 init() 缺少 return 语句，属原文笔误）
public class Person implements Serializable {
    private static final long serialVersionUID = -34242L;
    public final String name = init();
    public String init() {
        name = "aaa";      // 应为 return "aaa";
    }
}
```

> [!warning] 易错点
> - **反序列化不执行构造器**，所以 `final` 字段的"重建"行为非常反直觉。
> - static 变量**根本不参与序列化**（属于类，不属于对象）。
> - 跨版本发布时，**别把"常量"语义寄托在 final 字段的序列化上**。

## 87. 使用序列化类的私有方法巧妙解决部分属性持久化问题

**1）场景**：有薪水类和人员类，其中**薪水 = 基本工资 + 绩效工资**，**绩效工资在序列化时不建议序列化**。

```java
public class Salary implements Serializable {
    private static final long serialVersionUID = -34242L;
    private int basePay;
    private int bonus;     // 绩效
    public Salary(int basePay, int bonus) { ... }
    ...
}
public class Person implements Serializable {
    private static final long serialVersionUID = -34242L;
    private String name;
    private Salary salary;
    ...
}
// 如果什么都不做，在反序列化 Person 时会将 Salary 中的 bonus 字段也同样打印出，违反业务规则
```

**2）四种"不好"的方案（原文）**：

| 方案 | 缺点 |
|---|---|
| ① 在 `bonus` 前加 `transient` | **这样使 Salary 类失去序列化自己全部字段的功能**，以后如果遇到性能瓶颈，要使用它进行分布式部署，**就无法进行** |
| ② 新增业务对象 `Person4Tax`（只有 name 和 basePay） | 虽然对原系统没有入侵性，**但增加工作量** |
| ③ 请求端过滤（在另一个系统反序列化后过滤掉 bonus） | **该系统的类安全性竟然让外系统承担，不好** |
| ④ 变更传输契约：改用 XML 或 webservice | **成本高** |

**3）最佳方案：实现 `writeObject` / `readObject` 两个私有方法**

```java
public class Person implements Serializable {
    private static final long serialVersionUID = -34242L;
    private String name;
    private transient Salary salary;      // ← 整体不序列化 Salary
    
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();          // 先按默认规则写非 transient 字段
        out.writeInt(salary.getBasePay()); // 只把基本工资写进流
    }
    
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        salary = new Salary(in.readInt(), 0);   // 绩效工资置 0
    }
}
```

**4）原理（序列化回调机制）**：
> **Java 调用 `ObjectOutputStream` 把一个对象转换成流数据时，会通过反射检查被序列化的类是否有 `writeObject` 方法，并且检查其是否符合"私有、无返回值"的特性**。若有，则**委托该方法进行对象序列化**；若没有，则由 `ObjectOutputStream` 按照默认规则继续序列化。同样，**在从流数据恢复成实例时，也会检查是否有一个私有的 `readObject` 方法**。

**5）两条 API 语义**：
- **`defaultWriteObject()`：告知 JVM 按照默认规则写入对象**；
- **`out.writeXxx`：写入相应的值**。

**6）执行顺序（原文第 5 点）**：
> **`readResolve()` 方法在 `readObject()` 后调用，前者返回值会覆盖后者的。同样，在写入时，`writeReplace()` 方法在 `writeObject()` 方法前调用，前者返回值覆盖后者的。**

> [!warning] 易错点
> - `writeObject`/`readObject` **必须是 private、无返回值（write 返回 void）、参数为 `ObjectOutputStream`/`ObjectInputStream`**，签名错一个字就不生效（且**不报错**，静默按默认规则序列化）。
> - `readObject` 中**必须**先调 `defaultReadObject()` 再读自定义数据，且顺序要与写出顺序**一致**。
> - 原文"最近解决方案"应为"**最佳**解决方案"，属原文笔误。

## 88. 40、初始化时的多线程（类初始化死锁）

```java
public class Test37 {
	private static boolean init = false;
	static {
		Thread t = new Thread(new Runnable(){
			public void run() {
				init = false;
			}
		});
		t.start();
		try {
			t.join();          // 保证 t 运行完毕
		} catch(InterruptedException ex) {
			throw new AssertionError(ex);
		}
	}
	
	public static void main(String[] args) {
		System.out.println(init);   // 这段程序会死锁，而什么都不打印
	}
}
```

**原理：线程访问一个类时，会检查该类是否已被初始化，有四种情况**

| 情况 | 含义 |
|---|---|
| ① | 这个类**尚未被初始化** |
| ② | 这个类**正在被当前线程初始化**：这是对初始化的递归请求 |
| ③ | 这个类**正在被其他线程**而不是当前线程初始化 |
| ④ | 这个类**已经被初始化** |

**死锁推演**：
1. 当主线程调用 `Test37.main` 方法时，它会检查 `Test37` 类是否已经被初始化，此时是**情况①**；
2. 主线程会**记录下当前正在进行初始化**，并开始对这个类初始化；主线程会将 init 值设为 false，并**启动一个后台线程**；
3. **当后台线程调用它的 run 方法将 `Test37.init` 设置为 true 时，它也会检查 `Test37` 是否被初始化**——此时 `Test37` 正处于**情况③（正在被其他线程初始化）**，**后台线程会等待 Class 对象初始化完成**；
4. **但主线程（即正在初始化的线程）也在等待后台线程结束（`t.join()`）** → **互相等待，死锁**。

> [!note] 解决方案（原文第 2 点）
> **最好不要在类进行初始化时启动任何后台进程：要让类的初始化尽可能简单。在类的初始化期间等待某个后台线程可能会造成死锁。**

> [!warning] 易错点
> - 类初始化由 JVM **加锁**（`Class` 对象的初始化锁），后台线程访问该类的**任何静态成员**都会被阻塞。
> - 静态块里**不要 `start()` + `join()`**、不要做 IO、不要加载 Spring 上下文。
> - 这类死锁在 `jstack` 里表现为 **`RUNNABLE`/`WAITING` 且互相等待 Class 初始化**，难以定位。

## 89. 41、泛型声明（原生类型导致实例方法被整体擦除）

```java
public class Test38 {
	public static void main(String[] args) {
		Pair p = new Pair<Object>(23, "skidoo");
		System.out.println(p.first()+" "+p.second());
		// for (String s : p.stringList())   // ← 导致编译错误
	}
}

class Pair<T> {
	private final T first;
	private final T second;
	public Pair(T first, T second) { this.first = first; this.second = second; }
	public T first() { return first; }
	public T second() { return second; }
	public List<String> stringList() {
		return Arrays.asList(String.valueOf(first), String.valueOf(second));
	}
}
```

**原因（原文逐步推演）**：
1. **由于原生类型（原生类型就是没有任何类型参数的泛型类或泛型接口的名字）`Pair p` 的声明，使用原生类型，其实例方法中声明出现的每个参数化的类型都要被其对应的原生部分取代**；由于 `p` 属于原生类型，**所以它的所有实例方法都要执行这种擦除**，也包括声明返回 `List<String>` 的 `stringList`——**编译器将这个方法解释为原生类型 `List`**；
2. 当 `List<String>` 实现了参数化类型 `Iterable<String>` 时，**`List` 也实现了原生类型 `Iterable`**；
3. `Iterable<String>` 有一个 `iterator` 方法返回参数化类型 `Iterator<String>`；相应的，**`Iterable` 也有一个 `iterator` 方法返回原生类型 `Iterator`**；
4. 当 `Iterator<String>` 的 `next` 返回 `String` 时，**`Iterator` 的 `next` 返回 `Object`**；
5. 因此，**循环迭代 `p.stringList()` 需要一个 Object 类型的循环变量**，这就导致编译器出错。

**解决方案**：

```java
// 方式一（退化为 Object，失去泛型优点）
for (Object s : p.stringList())
	System.out.print(s + "");

// 方式二（推荐）：为局部变量 p 提供一个合适的参数化声明
Pair<Object> p = new Pair<Object>(23, "skidoo");
```

**原生类型 vs 参数化类型（原文第 3、4 点）**：

| 类型 | 编译器是否知道元素类型 | 能否 add | 类型安全 |
|---|---|---|---|
| **原生类型 `List`** | **不知道** list 允许接收的元素类型上是否有任何限制，**它允许添加任何类型** | 可以 | **不安全**：添加错误类型后运行时才报异常 |
| **`List<Object>`** | 明白这个 list **可以包含任何类型的元素** | 可以 | **安全**（添加任何对象都是合法的） |
| **`List<?>`**（通配符类型） | 像原生类型一样**也不知道接受哪种元素** | **不允许添加除 null 以外的任何元素** | **安全**（为免运行时异常，编译器直接禁止写） |

> [!warning] 易错点
> - **用原生类型会"传染"**：一旦变量声明为 `Pair`，它**所有**实例方法的泛型信息全部失效（不只是这个变量的类型参数）。
> - 编译时应开启 `-Xlint:rawtypes` 消除所有原生类型使用。
> - `List` 与 `List<Object>` **不是一回事**：`List<String>` 可以赋给 `List`，但**不能**赋给 `List<Object>`。

## 90. Java 的泛型是类型擦除的

**1）现象**：以下代码**无法编译通过**

```java
class Foo {
	public void arrayMethod(String[] strArray) { ; }
	public void arrayMethod(Integer[] intArray) { ; }   // OK：数组可以重载
	
	public void listMethod(List<String> stringList) { ; }
	public void listMethod(List<Integer> intList) { ; } // 编译错误：擦除后重复
}
```

> **`listMethod(List<Integer>)` 在编译时擦除类型后的方法是 `listMethod(List)`，它与另一个方法重复了。**这就是 Java 泛型类型擦除后的问题：**在编译后所有的泛型类都会做相应转换**。

**转换规则（原文四条）**：

| 泛型写法 | 擦除后的类型 |
|---|---|
| ① `List<String>`、`List<Integer>`、`List<T>` | **`List`** |
| ② `List<String>[]` | **`List[]`** |
| ③ `List<? extends E>`、`List<? super E>` | **`List<E>`** |
| ④ `List<T extends Serializable & Cloneable>` | **`List<Serializable>`** |

**2）字节码层面**：
> **Java 编译后的字节码中已经没有泛型信息了，即一个泛型类和一个普通类在经过编译后都指向同一字节码**。比如 `Foo<T>` 类，**经过编译后将只有一份 `Foo.class`**，不管是 `new Foo<String>` 还是 `new Foo<Integer>` 引用的都是同一字节码。

**3）为什么要这样设计（两个原因）**：
1. **避免 JVM 大换血**；
2. **版本兼容**——在编译期擦除可以更好兼容之前代码。

**4）由此产生的四类问题**：

**① 泛型的 Class 对象都是相同的**

```java
List<String> ls = new ArrayList<String>();
List<Integer> li = new ArrayList<Integer>();
li.getClass() == ls.getClass();   // true
```

**② 泛型数组初始化时不能声明泛型类型**

```java
List<String>[] listArray = new ArrayList<String>[];   // 不能通过编译
List<String>[] ls = new ArrayList[10];                // 可以这样声明（无泛型初始化）
```

> 原因（原文给出的经典论证）：
> ```java
> List<String>[] lsa = new List<String>[10];  // Not really allowed.
> Object o = lsa;
> Object[] oa = (Object[]) o;
> List<Integer> li = new ArrayList<Integer>();
> li.add(new Integer(3));
> oa[1] = li;                     // Unsound, but passes run time store check
> String s = lsa[1].get(0);       // Run-time error: ClassCastException.
> ```
> **这种情况下，由于 JVM 泛型的擦除机制，在运行时 JVM 是不知道泛型信息的**，所以可以给 `oa[1]` 赋上一个 `ArrayList<Integer>` 而**不会出现 `ArrayStoreException`**，但是在取出数据的时候却要做一次类型转换，所以**就会出现 `ClassCastException`**。
> **如果可以进行泛型数组的声明，上面说的这种情况在编译期将不会出现任何的警告和错误，只有在运行时才会出错。而对泛型数组的声明进行限制，对于这样的情况，可以在编译期提示代码有类型安全问题，比没有任何提示要强很多。**

**③ 不能初始化泛型参数（new T()）**

```java
public class Test {
	public static void main(String[] args) {	
		Foo<String> foo = new Foo(String.class.getName());
	}
}

class Foo<T> {
	private T t;
	private T[] tArray;
	public Foo(String className) {
		try {
			Class<?> type = Class.forName(className);
			t = (T)type.newInstance();
			tArray = (T[])Array.newInstance(type, 10);
		} catch(Exception ex) {
		}
	}
}
// 编译报错，因为编译时需要获得 T 类型，但最终编译期类型 T 被擦除
```

**④ `instanceof` 不允许存在泛型参数**

```java
List<String> ls = new ArrayList<String>();
ls instanceof List<String>;   // 下面代码不能通过编译，因为类型被擦除了
// 合法写法：
ls instanceof List;           // 或 List<?>
```

> [!warning] 易错点
> - 运行时**拿不到** `T` 的具体类型 → 需要 `Class<T>` 参数（见下一条）。
> - 泛型**不能重载**方法（签名冲突）；数组**可以**。
> - `instanceof List<?>` 合法，`instanceof List<String>` 不合法——这是通配符的一个实用价值。
> - 擦除规则④中多边界时取**第一个**边界（`Serializable & Cloneable` → `Serializable`）。

## 91. 强制声明泛型的实际类型

**1）背景**：`Arrays.asList` 生成的 List 长度不可变，如果希望生成长度可变的列表，自己写工具类：

```java
public final class ArrayUtils {
    public static <T> List<T> asList(T... t) {
        List<T> list = new ArrayList<T>();
        Collections.addAll(list, t);
        return list;
    }
}
```

**调用方式同 `Arrays.asList`**：

```java
List<String> list1 = ArrayUtils.asList("A", "B");
List list2 = ArrayUtils.asList();                 // 参数为空
List list3 = ArrayUtils.asList(1, 2.1, 3);        // 整数和浮点数混合
```

**2）推断规则**：
- 对于 `List list2 = ArrayUtils.asList()`，**无法从代码中推断出 list2 列表容纳的什么元素**，编译器**可以推断出最顶层类 `Object` 是其泛型类型**，即 list2 完整定义为 `List<Object> list2 = ArrayUtils.asList();`——**如此声明，编译时就不会有 "unchecked" 警告了**。
- 对于 `List list3 = ArrayUtils.asList("1", 2)`，**编译器会直接确认泛型类型为 `Object`**。

**3）如何强制指定**：
> 如果期望 list2 是一个 `Integer` 类型的列表，而不是 `Object` 列表，如何处理？**强制类型转换把 asList 强制转换成 `List<Integer>`？不行。虽然 Java 的泛型是编译擦除的，但是 `List<Object>` 和 `List<Integer>` 没有继承关系，不能进行强制转换。**重新声明一个 `List<Integer>`，然后读取 `List<Object>` 元素一个个向下转型，**效率低**。
> **最好的解决方法**：
> ```java
> List<Integer> list2 = ArrayUtils.<Integer>asList();
> // 因为 asList 方法要求的是一个泛型参数，那我们就在输入前定义这是一个 Integer 类型的参数，
> // 输出的也就是 Integer 类型集合了
> ```
> 希望泛型参数是 `Number` 类型：
> ```java
> List<Number> list3 = ArrayUtils.<Number>asList("1", 2);
> ```

> [!note] 结论（原文第 5 点）
> **通过强制泛型参数类型，明确了泛型方法的输入、输出参数类型。问题是在什么时候要明确泛型类型呢？——当无法从代码中推断出泛型类型的情况下，即可强制声明泛型类型。**

| 场景 | 写法 |
|---|---|
| 可推断 | `ArrayUtils.asList("A","B")` → `List<String>` |
| 空参 | `ArrayUtils.<Integer>asList()` |
| 混合类型，想指定父类型 | `ArrayUtils.<Number>asList(1, 2.1)` |

> [!warning] 易错点
> - 显式类型 witness 语法是 `对象.<类型>方法()`，静态方法也可以 `类.<类型>方法()`。
> - `List<Object>` → `List<Integer>` **不能强转**（编译错误），这是泛型不变性（invariance）。

## 92. 数组的真实类型必须是泛型类的子类型（泛型数组转换）

**1）问题**：`List` 接口的 `toArray()` 返回 `Object[]` 不方便；`<T> T[] toArray(T[] a)` 还要传入数组。期望"输入一个泛型化的 List，转化为泛型数组"，假如这样实现：

```java
public static <T> T[] toArray(List<T> list) {
    T[] t = (T[])new Object(list.size());     // 原文写法：new Object(list.size()) 应为 new Object[...]
     for (int i=0, n=list.size() ; i<n ; i++)
        t[i] = list.get(i);
      return t;
}

// 客户端
List<String> list = Arrays.asList("A", "B");
for (String str : toArray(list)) {
    ...
}
// 运行后出现 ClassCastException
```

**两个疑问（原文）**：
1. **为什么 Object 数组不能向下转向为 String 数组？**
2. **为什么是 main 方法抛出异常，而不是 `toArray` 方法的 `T[] t = (T[])new Object(list.size())` 这段代码处抛出异常？**

> 因为 **`toArray` 方法经过类型擦除后编译与如下代码相同**：
> ```java
> public static Object[] toArray(List list) {
>     Object[] t = (Object[])new Object[list.size()];
>     for (int i=0, n=list.size() ; i<n ; i++)
>         t[i] = list.get(i);
> }
> ```
> **客户端调用编译后代码如下**：
> ```java
> List<String> list = Arrays.asList("A", "B");
> for (String str : (String[])toArray(list)) {   // ← 转型被插入到调用点
>     ...
> }
> ```
> **因此在客户端调用处抛出异常**（擦除后方法体内只有 `Object[]`，强转发生在调用端插入的 checkcast）。

**2）数组转型的关键：实际类型 vs 表面类型**

```java
// objArray 的实际类型和表面类型都是 Object 数组
Object[] objArray = {"A", "B"};
String[] strArray = (String[])objArray;    // 抛出 ClassCastException

// ss 的实际类型是 String 数组
String[] ss = {"A", "B"};
Object[] objs = ss;                        // 实际类型是 String 数组，表面类型是 Object 数组
String[] strs = (String[])objs;            // 顺利转换
```

**3）正解：用反射创建真实类型为 T 的数组**

```java
public static <T> T[] toArray(List<T> list, Class<T> tClass) {
    // 声明并初始化一个 T 类型数组（通过反射创建实际类型为 tClass 的数组）
    T[] t = (T[])Array.newInstance(tClass, list.size());
     for (int i=0, n=list.size() ; i<n ; i++)
        t[i] = list.get(i);
      return t;
}
```

> [!note] 结论（原文第 4 点）
> **一个泛型类（特别是泛型集合）转换为泛型数组时，泛型数组的真实类型不能是泛型类型的父类型（比如顶层类 `Object`），只能是泛型类型的子类型（包括本身），否则抛出异常。**

> [!warning] 易错点
> - `new Object[n]` 的真实类型是 `Object[]`，**永远不能**转成 `String[]`；必须 `Array.newInstance(String.class, n)`。
> - 原文代码 `new Object(list.size())` 缺少 `[]`（应为 `new Object[list.size()]`），属原文笔误。
> - 实际开发直接用 `list.toArray(new String[0])` 或 `list.toArray(new String[list.size()])`。

## 93. 建议采用的顺序是 `List<T>`、`List<?>`、`List<Object>`

**1）结论**：这三者都可以容纳所有对象，**但使用顺序建议：`List<T>` > `List<?>` > `List<Object>`**。

**2）原因（原文三点）**：

| 类型 | 语义 | 读写能力 | 评价 |
|---|---|---|---|
| **`List<T>`** | List 集合中都是 **T 类型**，**具体类型在运行期决定** | **可以读、可以写**：类型固定是 T，**编码期间不需要任何转型操作** | **最优**——从字面意义上更符合习惯：知道它是一个类型，只是在运行期才确定 |
| **`List<?>`** | **任意类型**（通配符类型），与 `List<T>` 类似 | **只读**：不能增加、修改，因为编译器不知道 List 中容纳的是什么类型，无法校验类型安全；**读取出的元素都是 Object 类型，需要主动转型**；**但可以删除**（`remove`、`clear`），**因为删除动作和泛型无关** | 次优，**经常用于泛型方法的返回值** |
| **`List<Object>`** | List 集合中都是 **Object 类型** | 可以读写，但**写入需要向上转型，读取后需要向下转型** | **最差**——此时**失去了泛型的意义** |

**3）推广**：**`Dao<T>` 应该比 `Dao<?>`、`Dao<Object>` 更优先使用**（原文写作 `Dao<Obejct>`，为笔误）。

> [!warning] 易错点
> - `List<?>` **不能 add**（除了 `null`）——这是它保证类型安全的代价。
> - `List<Object>` **可以** `add` 任何对象，但**不能**接收 `List<String>`（`List<String> ls; List<Object> lo = ls;` 编译错误）。
> - 方法参数若只读，用 `List<? extends T>`；只写用 `List<? super T>`（PECS 原则）。

---

# 第六部分 数组与集合（原文分节符「==============数组和集合=============」）

> [!abstract] 本篇主线
> 14 条全部是 `java.util` / 数组的**实战经验**：**拷贝与扩容**（`Arrays.copyOf` 浅拷贝、`System.arraycopy` native 高效）、**最值算法**、**`Arrays.asList` 的三大陷阱**（基本类型数组、不可变、视图）、**subList 的视图语义与并发修改**、**遍历方式选择**、**集合运算**、**HashMap 的内存账**、**可变对象排序**。
>
> 记忆锚点：**"asList 有三个坑；subList 是视图不是副本；HashMap 40 万条能把 63M 堆撑爆"**。

## 94. 若有必要，使用变长数组

```java
// 标准的数组扩容方法
public static <T> T[] expandCapacity(T[] datas, int newLen) {
    newLen = newLen < 0 ? 0 : newLen;
    return Arrays.copyOf(datas, newLen);
}
```

> [!warning] 易错点（原文第 2 点）
> **通过 `Arrays.copyOf` 产生的数组是一个浅拷贝，并且数组本身的 `clone()` 方法也是浅拷贝。**
> 有时候需要拷贝集合中的元素，可集合没有提供克隆方法，所以干脆使用了 `List.toArray()` 转换成数组，然后通过 `Arrays.copyOf` 拷贝，再转换回集合——**但这样做是浅拷贝的**（元素对象仍共享）。

| 拷贝方式 | 深浅 | 说明 |
|---|---|---|
| `Arrays.copyOf(arr, n)` | **浅** | 新数组，元素引用共享 |
| `arr.clone()` | **浅** | 同上 |
| `System.arraycopy(...)` | **浅** | native，最快 |
| 序列化 / 手写循环 new | 深 | 见 tip 63 |

## 95. 使用 arrayCopy()（native 高效复制）

> [!note] 核心结论
> **`System.arraycopy` 是 native 方法，在使用数组复制时使用它，效率高。**

```java
public static native void arraycopy(Object src, int srcPos, Object dest, int destPos, int length)
```

**示例一：只适用于 Object[] 的"坏"实现**

```java
public static Object[] badArrayGrow(Object[] a) {
	int newLength = a.length*11/10+10;      // 扩容 1.1 倍 + 10
	Object[] newA = new Object[newLength];
	System.arraycopy(a, 0, newA, 0, a.length);   // 系统函数
	return newA;
}
```

**示例二：通用的"好"实现（保留真实组件类型）**

```java
public static Object goodArrayGrow(Object a) {
	Class c = a.getClass();
	// 不是数组直接返回
	if(!c.isArray())
		return null;
	// 获得数组类型
	Class componentType = c.getComponentType();
	// 获得数组长度
	int length = Array.getLength(a);
	int newLength = length*11/10+10;
	// 构造出与原类型相同的数组，但引用仍然是 Object[]
	Object newArray = Array.newInstance(componentType, newLength);
	// 复制
	System.arraycopy(a, 0, newArray, 0, length);
	return newArray;
}
```

**对比测试**：

```java
public void forTest() {
	// 对于基本类型，无法用 badArrayGrow
	int[] a = {1,2,3,4};
	int[] gooda = (int[])goodArrayGrow(a);
	System.out.println("good: "+gooda);

	// 对于引用类型，badArrayGrow 引起 ClassCast 异常
	String[] s = {"jason","bob","tom"};
	String[] goods = (String[])goodArrayGrow(s);
	String[] bads = (String[])badArrayGrow(s);      // ← ClassCastException
	System.out.println("good: "+goods+"bad: "+bads);
}
```

| 输入 | `badArrayGrow` | `goodArrayGrow` |
|---|---|---|
| `int[]` | **不可用**（参数是 `Object[]`，基本类型数组不匹配） | 可用，返回 `int[]` |
| `String[]` | 返回 `Object[]` 的真实类型 → **转 `String[]` 抛 ClassCastException** | 可用，`Array.newInstance(String.class, n)` 保持真实类型 |

> [!warning] 易错点
> - `badArrayGrow` 的**真实类型是 `Object[]`**，表面类型也是 `Object[]`，**不能**向下转成 `String[]`（同 tip 92 的"真实类型"原理）。
> - 数组扩容通用写法：**`Array.newInstance(componentType, newLen)` + `System.arraycopy`**。
> - `System.arraycopy` 对**同一数组**也能工作（会先做临时拷贝），可用于删除元素。

## 96. 多种最值算法，适时选择

**1）先排序后取最大值**：

```java
public static int max(int[] data) {
    // 先排序
    Arrays.sort(data.clone());      // 注意：克隆后再排序，避免破坏原数组顺序
    // 然后取值
    return data[data.length-1];
}
```

> **注意：使用了 `data.clone()` 对原数组进行了克隆**，原因是**如果不拷贝就改变了原有数组的顺序**，对于一些数组顺序紧要的业务是不行的，因此**拷贝后排序**。

> [!warning] 注意（推理补充）
> 上面代码其实有 bug：`Arrays.sort(data.clone())` 排的是副本，但 `return data[...]` 取的是**原数组**——应当返回克隆后的数组元素。原文未指出，此处照录并提示。

**2）取"仅次于最大值"的元素（第二大的值）**：

> **不能用 `data[data.length-2]` 这种形式**，因为**数组是有重复元素的，它可以有多个最大值，此时倒数第二个元素仍然是最大的**。对于这种情况，**需要先剔除重复数据，再排序**。

```java
public static int getSecond(Integer[] data) {
    List<Integer> dataList = Arrays.asList(data);
    TreeSet<Integer> ts = new TreeSet<Integer>(dataList);   // 去重 + 排序
    return ts.lower(ts.last());                             // 返回严格小于最大值的最大值
}
```

| 需求 | 方案 | 复杂度 |
|---|---|---|
| 最大值 | 一次遍历 | O(n)，最快 |
| 排序后取最大 | `Arrays.sort(clone)` | O(n log n)，浪费 |
| 第二大的**不同**值 | `TreeSet` 去重后 `lower(last())` | O(n log n) |
| 第 k 大 | `PriorityQueue` / 快速选择 | O(n log k) |

> [!warning] 易错点
> - `TreeSet.lower(E)` 返回**严格小于**给定元素的最大元素；没有则返回 `null`。
> - 数组为空时 `data[data.length-1]` 会越界；`ts.last()` 在空集合上抛 `NoSuchElementException`。

## 97. 避开基本类型数组转换列表陷阱

```java
int[] data = {1,2,3,4,5};
List list = Arrays.asList(data);
list.size(); // 输出 1（而不是 5）
```

**原因**：
> **因为 `asList` 方法输入参数是一个泛型变长参数，而基本类型是不能作为泛型的**（要想作为泛型必须使用对应的包装类型）。但是上面的代码为什么没有报错而返回 1 呢？**因为它认为传递的参数是一个数组，数组是对象可以泛型化**，因此**就是把一个 int 型的数组作为了 T 的类型**，所以转换后在 List 中就**只有一个 int 数组的元素**了。

**验证**：
> 上面代码中，打印 `list.get(0).getClass()` 返回 **`class [I`**，表明返回的是数组。

| 输入 | `asList` 结果 |
|---|---|
| `int[]{1,2,3,4,5}` | `List<int[]>`，**size = 1** |
| `Integer[]{1,2,3,4,5}` | `List<Integer>`，**size = 5** |
| `String[]{"1","2","3"}` | `List<String>`，size = 3 |

> [!warning] 易错点
> - 基本类型数组转 List **必须**用包装类型数组，或用 `Arrays.stream(data).boxed().collect(toList())`。
> - `list.get(0).getClass()` 打印 `class [I` 是判断此类问题的利器。

## 98. asList 方法产生的 List 对象不可更改

```java
String[] strs = {"1", "2","3"};
List<String> list = Arrays.asList(strs);
list.add("4");
// 编译时没有报错，运行时会抛出 java.lang.UnsupportedOperationException
```

**原因**：
> **因为 `asList` 返回的 ArrayList 并非 `java.util.ArrayList`，而是 `Arrays` 的内置类**（`java.util.Arrays$ArrayList`）；**该类并没有覆盖 `AbstractList` 的 `add` 等方法，直接从 `AbstractList` 继承，而这些方法在 `AbstractList` 中定义就是抛出该异常的。**

> [!note] 结论（原文第 2 点）
> **`asList` 返回的是一个长度不可变的列表，既然长度不可变，因此那些 `add`、`remove` 方法都不能使用。**

| 操作 | `Arrays.asList(...)` | `new ArrayList<>(Arrays.asList(...))` |
|---|---|---|
| `get` / `set` | 可以 | 可以 |
| `add` / `remove` | **抛 `UnsupportedOperationException`** | 可以 |
| `size` 变化 | 不可能 | 可以 |
| 与原数组 | **共享**（set 会改到原数组） | 独立（构造时拷贝） |

> [!warning] 易错点
> - **`set()` 是可以的**！`list.set(0, "x")` 会同时修改原数组 `strs[0]`——因为底层就是同一个数组。
> - 需要可变列表就包一层：`new ArrayList<>(Arrays.asList(arr))`。
> - JDK 9+ 的 `List.of(...)` **完全不可变**（连 `set` 都不行，且不接受 null）。

## 99. 子列表只是原列表的一个视图

```java
List<String> c = new ArrayList<String>();
c.add("A");
c.add("B");
List<String> c1 = new ArrayList<String>(c);      // 拷贝构造 → 独立副本
List<String> c2 = c.subList(0, c.size());        // 视图
c2.add("C");
c.equals(c1); // 返回 false
c.equals(c2); // 返回 true
```

**原因**：
> **因为 `subList` 返回的是原列表的一个视图，它自身并没有生成一个数组或是链表**，**所有修改动作都反应到了原列表上**，因此 c 和 c2 相等。
> 而 **c1 是通过构造函数构建的新列表，它是通过数组的 `copyOf` 动作生成的，又增加了一个元素，因此 List 的底层数组是完全不同的，因此不可能相同**。

> [!warning] 易错点
> - 对 subList 的 `add/remove/set` **会直接改原 List**。
> - 想要"切片副本"：`new ArrayList<>(list.subList(a, b))`。
> - 数组视图类比的还有 `Arrays.asList`、`ByteBuffer.slice()`、JDK 6 的 `substring`（见 tip 13.2）。

## 100. 推荐使用 subList 处理局部列表

**场景**：一个列表有 100 个元素，需要删除索引位置 20-30 的元素。

**一般（遍历）写法**：

```java
// 初始化一个固定长度、不可变列表
List<Integer> initData = Collections.nCopies(100, 0);
// 转化为可变列表
List<Integer> list = new ArrayList<Integer>(initData);
// 遍历，删除符合条件
for (int i=20 ; i<30 ; i++)
    if (i < list.size())
        list.remove(i);
```

**推荐写法（一行）**：

```java
list.subList(20, 30).clear();
```

> [!warning] 易错点
> - 遍历删除时**索引会左移**，必须判断 `i < list.size()`，且容易漏删/错删。
> - `subList(20,30)` 是 **[20, 30) 左闭右开**，删的是索引 20~29 共 10 个元素。
> - 删除后原 list 的 modCount 会变（见下一条）。

## 101. 生成子列表后不要再操作原列表

```java
List<String> list = new ArrayList<String>();
list.add("A");
list.add("B");
list.add("C");
List<String> subList = list.subList(0, 2);
list.add("D");                          // ← 修改原列表
System.out.println(list.size());
System.out.println(subList.size());     // 运行时报 java.util.ConcurrentModificationException
```

**原因（原文）**：
1. **虽然没有多线程并发修改，但是 `subList` 返回的是一个"不随原列表变化"的视图**，后面对子列表继续操作时，**就会检测到修改计数与预期不同，抛出异常**；
2. **对于 `get`、`set`、`add` 等方法，也会检查修改计数与预期计数**。

**防护方案（原文第 3 点）**：

```java
List<String> list = new ArrayList<String>();
...
List<String> subList = list.subList(0, 2);
list = Collections.unmodifiableList(list);   // 原文写作 unmodifableList，应为 unmodifiableList
// 防止其他用户对 list 进行修改，导致 subList 出错
```

**补充（原文第 4 点）**：
> **List 可以有多个子列表，但问题是只要生成的子列表多于一个，则任何一个子列表都不能修改了**，否则抛出 `java.util.ConcurrentModificationException`。

> [!warning] 易错点
> - `ConcurrentModificationException` **不一定**来自多线程——**结构性修改（add/remove/clear）导致的 modCount 变化**就会触发，这是 fail-fast 机制。
> - 正确姿势：**subList 用完后立即转成独立副本**（`new ArrayList<>(subList)`），或**用 `Iterator`/`removeIf` 操作原列表**。
> - `Collections.unmodifiableList` 只包住"视图"，原引用仍能改（要把原引用也换掉，如示例中的 `list = ...`）。

## 102. 不同的列表选择不同的遍历方法

> [!note] 核心结论
> **实现 `RandomAccess` 的列表使用索引遍历，其他的使用迭代器。**

| 列表 | 是否实现 `RandomAccess` | 推荐遍历 |
|---|---|---|
| `ArrayList`、`Vector`、数组 | **是** | **`for (int i=0; i<list.size(); i++)`**（索引） |
| `LinkedList` | **否** | **`Iterator` / for-each** |

**原理**：`LinkedList` 的 `get(i)` 是 O(n)（要遍历链表），用索引遍历会退化成 **O(n²)**；而 `ArrayList.get(i)` 是 O(1)。

> [!warning] 易错点
> - 通用工具方法里可以这样判断：
>   ```java
>   if (list instanceof RandomAccess) { /* 索引遍历 */ } else { /* 迭代器 */ }
>   ```
> - `for-each` 对 `LinkedList` 是安全的（用迭代器），但**不能在遍历中 `list.remove()`**（要用 `iterator.remove()` 或 `removeIf`）。

## 103. 频繁插入和删除时使用 LinkedList

> [!note] 核心结论（原文）
> 1. **`LinkedList` 在插入和删除效率高，`ArrayList` 修改元素效率高**。如果大量的写操作（更多的是插入和删除时），**推荐使用 `LinkedList`**。
> 2. **这里比较的插入操作是 `add(T e, int index)` 插入指定位置**，而**最普通的 `add(T e)` 操作，两者没什么区别**。

| 操作 | `ArrayList` | `LinkedList` |
|---|---|---|
| `get(i)` / `set(i, e)` | **O(1)**（随机访问） | O(n) |
| `add(e)` 尾部追加 | O(1) 均摊（扩容时 O(n)） | O(1) |
| `add(i, e)` 指定位置插入 | O(n)（要搬移数组） | O(n) 定位 + O(1) 改指针 |
| `remove(i)` | O(n) | O(n) 定位 + O(1) |
| 内存开销 | 小（数组 + 预留容量） | **大**（每个节点两个指针，约 3 倍） |
| 缓存局部性 | **好**（连续内存） | 差（离散节点） |

> [!warning] 易错点
> - **"LinkedList 插入快"是有条件的**：只有"已持有节点引用/迭代器位置"时才是 O(1)，按索引插入仍要 O(n) 定位。
> - 实测中 `ArrayList` 在**大多数**场景（包括中间插入）反而更快，因为内存连续、缓存友好。**默认用 `ArrayList`**，只有在**头尾频繁增删**（当作队列/双端队列）时才用 `LinkedList`（或 `ArrayDeque`）。

## 104. 列表相等只需关注元素数据

```java
ArrayList<String> strs = new ArrayList<String>();
strs.add("a");		
Vector<String> strs1 = new Vector<String>();
strs1.add("a");
System.out.println(strs.equals(strs1)); // 返回 true
```

> **虽然两个列表类不同，但是其内容相同，因此返回 true。**
> 原因：**因为两者都实现 `AbstractList` 抽象类，其 `equals` 方法是在该类定义，该类中的 equals 不关心列表（实现）类型**。

> [!note] `List.equals` 的契约
> 两个 List 相等 ⟺ **size 相同，且对应位置的元素逐一 `equals`**（不关心具体实现类、不关心是否为 `ArrayList`/`Vector`/`LinkedList`）。

> [!warning] 易错点
> - **不同 `Set` 实现之间同样如此**（`HashSet.equals(TreeSet)` 只要元素相同就为 true，因为都实现 `AbstractSet`）。
> - 但 **`List.equals(Set)` 一定为 false**（不同接口，`AbstractList.equals` 先判 `instanceof List`）。
> - 元素自身的 `equals`/`hashCode` 必须正确实现（见 tip 67）。

## 105. 集合运算时使用更优雅的方式

> **对交集、并集、差集的运算可以不使用"对两个集合进行遍历"这种古老方式，可以使用 JDK 自有方法：**

| 运算 | 方法 | 含义 |
|---|---|---|
| ① **并集** | `list1.addAll(list2);` | 把 list2 全部加进 list1（**保留重复**） |
| ② **交集** | `list1.retainAll(list2);` | 只保留 list2 中也存在的元素 |
| ③ **差集** | `list1.removeAll(list2);` | 删除 list2 中也存在的元素 |
| ④ **无重复并集** | `list2.removeAll(list1); list1.addAll(list2);` | 先去掉 list2 中与 list1 重复的部分，再合并 |

> [!warning] 关键提醒（原文第 4 点，反直觉）
> **对于无重复并集，不能先求出两个集合的并集，然后转变成 `HashSet` 剔除重复元素。**
> **因为**：假设集合 A 有 10 个元素（其中**两个是相同的**），集合 B 有 8 个元素，它们交集有 2 个元素（交集中的元素不是 A 集合中那两个相同的元素），**无重复并集应该是 16 个元素（包括 A 集合中那两个相同的元素）**，而**使用 `HashSet` 则只有 15 个元素，因为将 A 集合中相同的两个元素也剔除了**。

| 做法 | 结果元素数 | 正确？ |
|---|---|---|
| `list2.removeAll(list1); list1.addAll(list2)` | **16** | ✅ |
| 并集 + `new HashSet<>(union)` | 15 | ❌（多剔了 A 内部重复） |

> [!warning] 易错点
> - `retainAll` / `removeAll` **依赖元素的 `equals`**，元素 equals 没实现好则结果错。
> - 这些操作**会原地修改** `list1`；不想修改就先 `new ArrayList<>(list1)`。
> - `removeAll` 对 `ArrayList` 是 O(n·m)，大数据量先转 `HashSet`。

## 106. 减少 HashMap 中元素数量（内存账）

**复现代码**：

```java
Map<String, String> map = new HashMap<String, String>();
final Runtime rt = Runtime.getRuntime();
rt.addShutdownHook(new Thread(){
    public void run() {
        StringBuffer sb = new StringBuffer();
        // 字节向字符转换简便方式
        long heapMaxSize = rt.maxMemory() >> 20;
        sb.append("最大可用内存: "+heapMaxSize+"M\n");
        long total = rt.totalMemory() >> 20;
        sb.append("堆内存大小: "+total+"M\n");
        long free = rt.freeMemory() >> 20;
        sb.append("空闲内存大小: "+free+"M\n");
        System.out.println(sb);
    }
});
for (int i=0 ; i<393217 ; i++)
    map.put("key"+i, "value"+i);
```

**输出与报错**：

```
最大可用内存: 60M
堆内存大小: 60M
空闲内存大小: 7M
```

> **这段代码在 `-Xmx63m -Xms63m` 环境下运行，会报 `java.lang.OutOfMemoryError: Java heap space`。**

**两个原因（原文）**：

**原因 1：Entry 对象开销**
> **HashMap 底层将一个键-值对封装成一个 `Entry` 对象，并且多个 `Entry` 对象放到数组中。**因此，**把 String 类型的键值对转成 Entry 对象再放入数组就多了 40 万个对象**，这是内存溢出的**第一个问题**。

**原因 2：扩容瞬间需要"新数组 + 旧数组"同时存在**

> 另外，**HashMap 在扩容时，如果大于或等于阀值，底层数组会增大一倍**。而**阀值是默认的加载因子 0.75 和当前长度的乘积**（因此，查找 2 的 N 次幂大于 40 万的最小值即为数组的最大长度，再乘以 0.75 是最后一次扩容点，**即上例中 393217**）。
> 此时他会**首先申请长度为 2 的 20 次方的数组，即 1048576 的数组**，但问题**剩余内存只有 7M，因此不够用**，这是内存溢出的**第二个问题**。

**数字推演**：

| 项 | 数值 |
|---|---|
| 插入条数 | **393217** |
| 触发扩容的数组长度 | 2^19 = 524288（0.75 × 524288 = 393216 < 393217 → 扩容） |
| 扩容目标长度 | **2^20 = 1048576** |
| 加载因子 | **0.75** |
| 剩余可用内存 | **7M** |
| 额外对象数 | **约 40 万个 Entry** |

> **5、对于 `ArrayList`，同样会出现扩容时在边界值的情况导致内存不足。**

> [!warning] 易错点
> - **扩容瞬间内存峰值 ≈ 旧数组 + 新数组**，这是最容易 OOM 的时刻。
> - 已知容量时**预置初始容量**：`new HashMap<>(expectedSize / 0.75 + 1)`，避免扩容。
> - `393217` 这个数字就是"0.75 × 2^19 + 1"——**故意卡在扩容边界**的测试值。
> - 大数据量键值对要考虑 **`long` 键 + 专门的原始类型 Map**（fastutil、Trove）或**堆外/本地缓存**。

## 107. 非稳定排序推荐使用 List

**1）正常情况**：

```java
SortedSet<Person> set = new TreeSet<Person>();
set.add(new Person(180));
set.add(new Person(175));
// Person 类根据身高实现 Comparable 接口
// 此集合输出：175、180。没有问题，按照 TreeSet 默认升序排序，175 在前
```

**2）修改元素后 —— 排序失效**：

```java
set.first().setHeight(185);   // 将第一个人的身高改为 185
// 此集合输出：185、180。竟然没有按照从小到大排序。
```

**3）原因**：
> **因为 `SortedSet` 接口（`TreeSet` 实现了该接口）只是定义了"在给集合加入元素时"将其进行排序，并不能保证元素修改后的排序结果**。因此 **`TreeSet` 适用于不变量的集合数据排序**，如 `String`、`Integer` 等。

**4）两种解决方案**：

**① Set 集合重排序**

```java
set = new TreeSet<Person>(new ArrayList<Person>(set));
// 不能使用 TreeSet(SortedSet<E> s) 这个构造函数，该构造函数只是原 set 的浅拷贝，
// 如果里面有相同元素，是不会重新排序的。
```

**② 彻底重构：用 List 代替**

```java
// 使用 List 代替，再使用 Collections.sort() 方法对 List 排序。
```

| 方案 | 说明 | 适用 |
|---|---|---|
| `new TreeSet<>(new ArrayList<>(set))` | 强制重建红黑树 | 元素修改不频繁 |
| **`List` + `Collections.sort()`** | **每次需要时排序** | **元素会被修改（可变对象）** |
| `TreeSet` | 插入即排序 | **不可变元素**（String/Integer/记录类） |

> [!warning] 易错点
> - 与 tip 67 同源：**放进哈希结构后修改参与 hashCode 的字段 → 找不到/删不掉**；放进排序结构后修改参与 compareTo 的字段 → **顺序错乱**。
> - 铁律：**哈希/排序集合的 key 字段必须是不可变的**（或至少在元素存活期间不变）。

---

# 第七部分 枚举与注解（原文分节符「================枚举=========================」）

> [!abstract] 本篇主线
> 8 条围绕 enum 的**正确打开方式**：枚举替代常量（类型安全 + 内置方法）、枚举带构造函数描述、`switch` 枚举会 NPE（编译成 `ordinal()`）、`valueOf` 必须先校验、枚举实现工厂方法（三种写法）、`EnumSet` 的 64 项分界（`RegularEnumSet` vs `JumboEnumSet`）、枚举 + 注解做 ACL、`@Override` 的 JDK 版本差异。
>
> 记忆锚点：**"枚举是类，可以有构造器和方法；switch(枚举) 会 NPE；EnumSet 64 个以内走 long 位图"**。

## 108. 推荐使用枚举定义常量

**1）枚举定义**：

```java
enum Season {
    Spring, Summer, Autum, Winter;
}
```

> **JLS 提倡枚举全部大写，字母之间用下划线分隔**（如 `SPRING`、`SUMMER`）。

**2）枚举常量的四个优点**：

**① 枚举常量更简单**

```java
// 翻译成接口常量：
interface Season {
    int Spring = 0;
    int Summer = 1;
    int Autum = 2;
    int Winter = 3;
}
```

| 对比 | 枚举 | 接口常量 |
|---|---|---|
| 是否需要定义值 | **不需要**（只定义枚举项） | **必须定义枚举值**，否则编译不通过（即使不关注值是多少） |
| 引用方式 | `Season.Spring`（相同） | `Season.Spring`（相同） |
| 语义 | **表示一个枚举项，字面含义是春天** | **是一个 int 类型**，"字母含义也是春天，但**在运算中势必要关注其 int 值**" |

**② 枚举常量属于稳态类型**：**它可以在编译期间限定类型**（传错类型编译不过）。

**③ 枚举具有内置方法**：如果要列出所有季节，接口常量/类常量要用反射实现（繁琐）；枚举直接：

```java
for (Season s : Season.values()) {
    System.out.println(s);
}
// 因为每个枚举类都是 java.lang.Enum 的子类，
// 该基类提供了诸如排序值的 ordinal 方法、compareTo 比较方法等
```

**④ 枚举可以自定义方法（含非静态方法），还能杜绝常量类被实例化**：

```java
enum Spring {                       // 原文枚举名写作 Spring，上下文应为 Season
    Spring, Summer, Autum, Winter;
    public static Season getComfortableSeason() {
        return spring;
    }
}
// 每个枚举项都是该枚举的一个实例，即 Spring 是 Season 的一个实例，
// 那么在枚举中定义的静态方法既可以在类（也就是枚举 Season）中引用，
// 也可以在实例（也就是枚举项 Spring、Summer 等）中引用：
Season.Spring.getComfortableSeason();
Season.getComfortableSeason();
```

**3）枚举的一个劣势**：
> **枚举有一点是比不上接口常量或类常量的，那就是继承——枚举类型不能继承。**枚举类型定义完毕后，**只能重构修改，否则无法扩展**。但是**一般项目常量很少继承**。

> [!warning] 易错点
> - 枚举**隐式继承 `java.lang.Enum`**，因此**不能再继承其他类**，但**可以实现接口**。
> - 枚举构造器**必须是 private（或包私有）**，不能 `public`。
> - 枚举**不能被反射 `newInstance`**（JVM 保证），所以是**最安全的单例实现**。
> - 原文示例里枚举名与枚举项同名（`enum Spring { Spring, ... }`）容易混淆，属原文写法问题。

## 109. 使用构造函数协助描述枚举类

> **经常使用的枚举项的属性是排序号，默认值是 0,1,2...。除排序号外，枚举还有一个（或多个）属性：枚举描述。**
> **它的含义是：通过枚举的构造函数，声明每个枚举项必须具有的属性和行为，是对枚举项的描述和补充。**

```java
enum Season {
    Spring("春"), Summer("夏"), Autum("秋"), Winter("冬");
    private String desc;
    Season(String _desc) {
        desc = _desc;
    }
    public String getDesc() {
        return desc;
    }
}
```

> 其枚举项是英文的，描述是中文的。**因为是一个描述，可以在开发时赋予更多含义，比如通过枚举构造函数声明业务值，定义可选项，添加属性等**：

```java
enum Role {
    Admin("管理员", new Lifetime(), new Scope()),
    User("用户", new Lifetime(), new Scope());
    
    private String name;    
    private Lifetime lifeTime;
    private Scope scope;
    Role(...) {...}
}
```

> [!note] 结论
> **推荐在枚举定义中使用枚举项定义描述——描述比"在接口常量或类常量中增加注释"的方式友好。**

> [!warning] 易错点
> - 枚举构造器**只能用 private**，且**不能调用枚举的静态方法**（初始化顺序问题）。
> - 字段应设为 **`private final`**，枚举项本质是不可变单例。
> - 枚举项必须在**第一行**声明，否则编译错误。

## 110. 小心 switch 带来的空值异常

**1）典型写法**：

```java
public void f (Season season) {
    switch(season) {
        case Spring:
            ....
        case Summer:
            ...
        ...
        defualt:            // 原文拼写：应为 default
            ...
    }
}
```

**现象**：
> 如果这样调用 `f(null)`，**应该能走到 `defualt` 分支**（因为 switch 中没有匹配的指定值），**但情况不是如此，运行后抛出 `NullPointerException`**。

**2）原因（编译后的真相）**：
> **Java 目前 switch 只能判断 `byte`、`short`、`char`、`int`、`String`（JDK 7）类型**。为什么 switch 可以使用枚举呢？**因为编译时，编译器将枚举类型转换为其排序值**：

```java
public void f (Season season) {
    switch(season.ordinal()) {          // ← 编译后实际形态
        case Spring.ordinal():
            ....
        case Summer.ordinal():
            ...
        ...
        defualt:
            ...
    }
}
```

> **因此，如果传入 null，相当于调用 `null.ordinal()`，所以报空指针。**

**3）解决方式**：**判断参数是否为 null**（`if (season == null) { ... }`）。

> [!warning] 易错点
> - **`switch` 的任何包装类型/枚举/String 入参为 null 都会 NPE**（String 版是 `null.hashCode()`）。
> - JDK 17+ 的**模式匹配 switch**（`case Season.Spring ->`）同样会 NPE。
> - 防御方式：`Objects.requireNonNull(season)`，或在枚举里加 `UNKNOWN` 项做兜底。

## 111. 使用 valueOf 前必须进行校验

**1）`valueOf` 的作用**：
> **枚举的 `valueOf` 方法把一个 String 类型的名称转变为枚举项**，也就是**在枚举项中查找出字面值与该参数相等的枚举项**。

**反例**：

```java
// 注意 summer 是小写
List<String> params = Arrays.asList("Spring", "summer");
for (String name : params) {
    Season s = Season.valueOf(name);
    if (s != null)
        System.out.println(s);
    else 
        System.out.println("none");
}
```

> **这段代码看似没有错，但是运行时会报：**
> ```
> java.lang.IllegalArgumentException: No enum const class client.Season.summer
> ```

**2）两种解决方式**：

**① 使用 try...catch 捕获异常**

```java
try {
    Season s = Season.valueOf(name);
    System.out.println(s);
} catch (IllegalArgumentException e) {
    System.out.println("none");
}
```

**② 扩展枚举类（推荐）**

> **`Enum` 类定义的方法大部分是 final 的，不希望被覆盖**；可以学习 String 或 List，**增加一个 `contains` 方法判断是否存在该枚举，然后继续转换**：

```java
enum Spring {                         // 上下文应为 Season
    Spring, Summer, Autum, Winter;
    public static boolean contains(String name) {
        // 所有枚举项
        Season[] season = values();
        // 遍历查找
        for (Season s : season) {
            if (s.name().equals(name)) {
                return true;
            }
        }
        return false;
    }
}
// 在使用 valueOf 前，使用 contains 判断是否存在
```

> [!warning] 易错点
> - **`valueOf` 区分大小写**，且**找不到时抛 `IllegalArgumentException`（不是返回 null）**。
> - 用异常做流程判断违反 tip 41（"异常只为异常服务"），所以**推荐 ② contains 方案**。
> - `Enum.valueOf(Class<T>, String)` 是静态方法版本；`Season.valueOf(String)` 是编译器生成的桥接。

## 112. 用枚举实现工厂方法模式更简洁

**1）一般的工厂方法**：

```java
interface Car {};
class FordCar implements Car {};
class BuickCar implements Car{};
class CarFactory {
    public static Car createCar(Class<? extends Car> c) {
        try {
            return (Car)c.newIntance();      // 原文笔误：应为 newInstance
        } catch(Exception e) {
            e.printStatck();                 // 原文笔误：应为 printStackTrace
        }
        return null;
    }
}
// 调用时：Car car = CarFactory.createCar(FordCar.class);
```

**2）枚举非静态方法实现工厂方法模式**

```java
// 定义一个方法生成每个枚举项的对应产品来实现此模式
enum CarFactory {
    FordCar, BuickCar;
    public Car create() {
        switch(this) {
            case FordCar:
                return new FordCar();
            case BuickCar:
                return new BuickCar();
            default:
                throw new AssertionError("无效参数");
        }
    }
}
// 调用：Car car = CarFactory.BuickCar.create();
```

**3）通过抽象方法生成成品（最优雅）**

> **枚举虽然不能继承，但是可以用 `abstract` 修饰其方法，此时就表示该枚举是一个"抽象枚举"，需要每个枚举项自行实现该方法，枚举项是该枚举的一个子类**。

```java
enum CarFactory {
    FordCar {
        public Car create() {
            return new FordCar();
        }
    }, 
    BuickCar {
        public Car create() {
            return new BuickCar();
        }
    };
    
    public abstract Car create();
}
// 这种方式编译后会产生两个 CarFactory 匿名子类，客户端调用方式同上
```

**4）使用枚举类型的工厂方法的三个优点**：

| 优点 | 说明 |
|---|---|
| ① **避免错误调用的发生** | 一般工厂方法模式中的生产方法（也就是 `createCar` 方法）可以接受三种参数：**类型参数**（上例）、**String 参数**（判断需要什么产品）、**int 参数**（判断需要什么产品）。**这三种参数都是宽泛的数据类型，很容易产生错误（null 值问题），而且出现这类错误编译器不报错**，eg：`Car car = CarFactory.createCar(Car.class);` **但在运行时会报错**。**使用枚举不需要传递什么参数，只需要选择好生产什么类型的产品即可** |
| ② **性能好，使用便捷** | **枚举类型的计算是以 int 类型的计算为基础的，是基本操作，因此快** |
| ③ **降低类间耦合** | 对客户端，使用普通工厂方法必须传递如 `FordCar.class` 参数才能生产一辆汽车——**违背"一个对象应该对其他对象有最少的了解"（迪米特法则）**。**而枚举类没有此问题，只需要依赖工厂类就可以生产一辆符合接口的汽车，完全无视具体汽车类的存在** |

> [!warning] 易错点
> - 枚举工厂的**产品类型在编译期就固定**（新增产品要改枚举源码），这是"封闭扩展"的代价。
> - 用抽象方法版本（3）可以避免 `switch` + `default: throw`，新增枚举项时**编译器强制你实现 create()**——这是它最大的价值。

## 113. 枚举项的数量限制在 64 个内

**1）背景**：
> **Java 提供两个枚举集合：`EnumSet` 和 `EnumMap`。`EnumSet` 表示其元素必须是某一枚举的枚举项，`EnumMap` 表示 key 值必须是某一枚举的枚举项**。**由于枚举类型的实例数量固定且有限，因此 `EnumSet` 和 `EnumMap` 的效率会比其他 Set 和 Map 要高。**

**2）对比代码**：

```java
// 普通枚举项，数量等于 64
enum Const {
    A,B,C,....RC;
}
// 大枚举，数量超过 64，数量 65
enum LargeConst {
    A,B,C,....MB
}
// 创建包含所有枚举项的 EnumSet
EnumSet<Const> cs = EnumSet.allOf(Const.class);
EnumSet<LargeConst> lcs = EnumSet.allOf(LargeConst.class);

cs.size();        // 64
lcs.size();       // 65
cs.getClass();    // java.util.RegularEnumSet
lcs.getClass();   // java.util.JumboEnumSet
// 可以看出转换后的 EnumSet 的 class 类型不同
```

**3）原理（JDK 源码级）**：
> **当枚举项数量小于 64 使用 `RegularEnumSet`，大于 64 的使用 `JumboEnumSet`。**
> **`RegularEnumSet` 的实现是：有一个 `long` 型的实例变量**——因为**每个枚举项的排序值 `ordinal` 是从 0、1、2... 依次增加的，没有重号，没有跳号**，它**把每个枚举项的 ordinal 映射到一个 long 型的每个位上**。**而 long 型是 64 位的，因此 `RegularEnumSet` 类型也只能负责枚举项数量不大于 64 的枚举**；**大于 64 使用 `JumboEnumSet`，它的内部使用 `long[]` 数组实现枚举项**。

**4）结论**：
> **由此可知，`EnumSet` 提供的两个实现都是基本数字类型操作，性能高，特别是少于 64 位时，速度更快。因此建议枚举数量不超过 64。**

| 实现类 | 适用 | 内部表示 | 性能 |
|---|---|---|---|
| `RegularEnumSet` | **≤ 64 项** | **单个 `long` 位图**（1 bit/枚举项） | 最快（位运算） |
| `JumboEnumSet` | **> 64 项** | **`long[]` 数组** | 仍快（位图分块） |
| `EnumMap` | 任意 | **`Object[]` 数组**（按 ordinal 索引） | 比 HashMap 快 |

> [!warning] 易错点
> - `EnumSet` / `EnumMap` **不接受 null 元素/key**（`EnumSet.add(null)` 抛 NPE）。
> - `EnumSet` **不是线程安全的**。
> - 用 `EnumSet` 替代 `HashSet<Enum>`、`EnumMap` 替代 `HashMap<Enum,V>`，是**零成本高收益**的优化。

## 114. 枚举和注解结合使用威力更大

**1）注解的特性**：
> **注解不能继承，不能实现，常量定义默认都是 `public static final` 类型。**

**2）ACL（Access Control List，访问控制列表）的三个要素**：

| 要素 | 说明 |
|---|---|
| ① **资源** | 有哪些信息要被控制起来 |
| ② **权限级别** | 不同的访问者规划在不同的级别中 |
| ③ **控制器（鉴权人）** | 控制不同的级别访问不同的资源 |

**鉴权人代码**：

```java
interface Indentifier {                    // 原文拼写，应为 Identifier
    String REFUSE_WORD = "您无权访问";
    // 鉴权
    public boolean indentify();            // 原文拼写，应为 identify
}
```

> 接下来应该实现鉴权方法，但问题是**权限级别和鉴权方法之间是紧耦合的**，若拆分成两个类设计不好，**可以直接定义枚举实现**：

```java
enum CommonIndentifier implements Indentifier {
    // 权限级别
    Reader, Author, Admin;
    // 实现鉴权
    public boolean indentify() {
        return false;
    }
}
```

**3）用注解把"资源"和"权限级别"关联起来**

> 资源就是我们写的类、方法等，之后再通过配置来决定哪些类、方法允许什么级别的访问。**怎么把资源和权限级别关联？使用 xml 配置，不过太繁重了。可以使用注解实现。**因此，首先定义出权限级别的注解：

```java
@Retention(RetentionPolicy.RUNTIME)     // 保留到运行期
@Target(Element.TYPE)                   // 标注在类上
@interface Access {
    // 什么级别可以访问，默认是管理员
    CommonIndentifier level() default CommonIndentifier.Admin;
}
```

```java
// 定义一个资源类，表示类 Foo 只能是作者级别的人访问
@Access(level=CommonIndentifier.Author)
class Foo {}
```

**4）运行期使用**：

```java
Foo b = new Foo();
// 获取注解
Access access = b.getClass().getAnnotation(Access.class);
// 没有注解或鉴权失败
if (access == null || !access.level().indentify()) {
    System.out.println(access.level().REFUSE_WORD);
}
```

> [!warning] 易错点
> - 原文 `@Target(Element.TYPE)` 应为 **`ElementType.TYPE`**（`Element` 是别的类），属原文笔误。
> - 注解属性类型**只能是**：基本类型、String、Class、enum、注解，及它们的**数组**。
> - `@Retention(RetentionPolicy.RUNTIME)` 是运行期反射读取的**前提**；默认 `CLASS`、源码注解 `SOURCE`（如 `@Override`）反射读不到。
> - 注解**不能有继承**（不能 `@interface A extends B`），但可以用 `@Inherited` 让子类继承类上的注解。

## 115. 注意 @Override 不同版本的区别

```java
interface Foo {
    public void doSomething();
}
class Impl impelemts Foo {          // 原文笔误：应为 implements
    @Override
    public void doSomething() {
        ...
    }
}
```

> **`@Override` 用于方法的覆写上，在编译期有效。但是 `@Override` 有个版本问题**：
> **在 JDK 1.6 中代码编译时没问题，在 JDK 1.5 时就会报错**，因为 **JDK 1.5 要求 `@Override` 用于父类（必须是一个子类的情况）**，**不允许标注"实现接口方法"**。

| JDK 版本 | `@Override` 能否标注"实现接口方法" |
|---|---|
| **JDK 1.5** | **不能**（只允许覆盖父类方法）→ 编译错误 |
| **JDK 1.6+** | **可以** |

> [!warning] 易错点
> - 老项目用 `-source 1.5` 编译时，大量 `@Override` 会报错——这是"为什么源码在 JDK 6 下编译不过"的经典原因。
> - `@Override` 是**编译期注解**（`@Retention(SOURCE)`），**运行期读不到**。
> - **永远加上 `@Override`**：拼错方法名/签名不一致时编译器立刻报错（防止"以为覆盖了其实没覆盖"）。

---

# 第八部分 JVM 与内存管理（原文分节符「==================JVM调优=====================」）

> [!abstract] 本篇主线
> 最后一篇是**体系最完整**的一篇（带真实章节号），顺序为：**内存泄露/溢出概念 → 5.1 内存模型 → 5.2 分配参数 → 5.3 GC 算法与收集器 → 5.4 调优案例 → 5.5 JVM 参数 → 5.6 实战（Tomcat）→ 3.4 四种引用 → 2.2 对象生命周期 → 2.4/2.5/2.10 内存经验 → 15.4 多进程合并**。
>
> 记忆锚点：**"堆分新生代（eden+s0+s1）和老年代；`-Xmn` 一般取堆的 1/4~1/3；`-Xms=-Xmx` 减少 GC 次数；晋升阈值默认 15 但实际由 JVM 动态算"**。

> [!warning] 原文编号错乱（照录并标注，不代为修正）
> - 原文 `5.2.3` **出现两次**：一次是「设置新生代」（5.2 节下，正确应为 5.2.3），一次是「垃圾回收算法与思想」（在 5.3 节下，应为 5.3.1/5.3.2）。
> - 原文 `5.4.5 吞吐量优先案例` 之后直接是 `5.4.7 降低停顿时间`，**缺失 5.4.6**。
> - 原文 `5.5.6 控制GC` 之后直接是 `5.5.9 使用大页`，**缺失 5.5.7、5.5.8**。
> - 原文 `3.4.5 WeakHashMap类及实现` 排在 `3.4.4 虚引用` **之前**。

## 116. 内存泄露与内存溢出（概念与场景）

**定义对比**：

| 概念 | 定义 |
|---|---|
| **内存泄露** | **指程序中动态分配内存给一些临时对象，但是对象不会被 GC 所回收，它始终占用内存。即被分配的对象可达但已无用。** |
| **内存溢出** | **指程序运行过程中无法申请到足够的内存而导致的一种错误。内存溢出通常发生于 OLD 段或 Perm 段垃圾回收后，仍然无内存空间容纳新的 Java 对象的情况。** |

> **从定义上可以看出：内存泄露是内存溢出的一种诱因，不是唯一因素。**

### 116.1 内存泄露的三种场景（原文「三、」）

**1）长生命周期的对象持有短生命周期对象的引用**
> **这是内存泄露最常见的场景，也是代码设计中经常出现的问题。**
> 例如：**在全局静态 map 中缓存局部变量，且没有清空操作，随着时间的推移，这个 map 会越来越大，造成内存泄露。**

**2）修改 HashSet 中对象的参数值，且参数是计算哈希值的字段**
> **当一个对象被存储进 `HashSet` 集合中以后，就不能修改这个对象中的那些参与计算哈希值的字段**，否则**对象修改后的哈希值与最初存储进 `HashSet` 集合中时的哈希值就不同了**。在这种情况下，**即使在 `contains` 方法中使用该对象的当前引用作为参数去 `HashSet` 集合中检索对象，也将返回找不到对象的结果**，这也会导致**无法从 `HashSet` 集合中删除当前对象，造成内存泄露**。

**3）机器的连接数和关闭时间设置**
> **长时间开启非常耗费资源的连接，也会造成内存泄露。**

### 116.2 内存溢出的三种情况（原文「四、」）

**1）堆内存溢出（`outOfMemoryError：java heap space`）**

> 在 JVM 规范中，**堆中的内存是用来生成对象实例和数组的**。**如果细分，堆内存还可以分为年轻代和年老代，年轻代包括一个 eden 区和两个 survivor 区。**

**新对象内存申请过程（a→f）**：

| 步骤 | 动作 |
|---|---|
| **a** | **JVM 先尝试在 eden 区分配新建对象所需的内存** |
| **b** | **如果内存大小足够，申请结束，否则下一步** |
| **c** | **JVM 启动 youngGC，试图将 eden 区中不活跃的对象释放掉**；释放后若 Eden 空间仍然不足以放入新对象，**则试图将部分 Eden 中活跃对象放入 Survivor 区** |
| **d** | **Survivor 区被用来作为 Eden 及 old 的中间交换区域**，当 OLD 区空间足够时，Survivor 区的对象会被移到 Old 区，否则会被保留在 Survivor 区 |
| **e** | **当 OLD 区空间不够时，JVM 会在 OLD 区进行 full GC** |
| **f** | **full GC 后，若 Survivor 及 OLD 区仍然无法存放从 Eden 复制过来的部分对象，导致 JVM 无法在 Eden 区为新对象创建内存区域，则出现 "out of memory 错误"** |

```
outOfMemoryError：java heap space
```

**2）方法区内存溢出（`outOfMemoryError：permgem space`）**

> 在 JVM 规范中，**方法区主要存放的是类信息、常量、静态变量等**。所以**如果程序加载的类过多，或者使用反射、gclib 等这种动态代理生成类的技术，就可能导致该区发生内存溢出**。一般该区发生内存溢出时的错误信息为：
> ```
> outOfMemoryError：permgem space
> ```
> **JVM 参数：`-XX:PermSize=2m -XX:MaxPermSize=2m`——将方法区的大小设置很低即可，在启动加载类库时就会出现内存不足的情况。**

**3）线程栈溢出（`java.lang.StackOverflowError`）**

> **线程栈是线程独有的一块内存结构，所以线程栈发生问题必定是某个线程运行时产生的错误。一般线程栈溢出是由于递归太深或方法调用层级过多导致的。**
> 发生栈溢出的错误信息为：
> ```
> java.lang.StackOverflowError
> ```

> [!info] 建议复习原书图表：堆内存分区与对象申请流程（本节 a→f 步骤）
> 核心结论：**OOM 不是"内存用完"那一刻才发生，而是"Eden → YoungGC → Survivor → Old → Full GC"整条链路都失败后的结果**；排查时要看是**哪一段**放不下（eden 分配失败 vs old 放不下 vs perm 区类太多）。

### 116.3 避免内存泄露的五条编码建议（原文「五、」）

| 序号 | 建议 |
|---|---|
| 1 | **尽早释放无用对象的引用** |
| 2 | **使用字符串处理，避免使用 String，应大量使用 StringBuffer**——**每一个 String 对象都得独立占用内存一块区域** |
| 3 | **尽量少用静态变量**，因为**静态变量存放在永久代（方法区），永久代基本不参与垃圾回收** |
| 4 | **避免在循环中创建对象** |
| 5 | **开启大型文件或从数据库一次拿了太多的数据很容易造成内存溢出**，所以在这些地方要**大概计算一下数据量的最大值是多少，并且设定所需最小及最大的内存空间值** |

> [!warning] 易错点
> - 建议 2 与第一部分 tip 21/13.4 存在**语境差异**：单线程下 `StringBuilder` 拼接是对的，但**不要**为了省内存到处用 `StringBuffer`（有同步开销）。
> - JDK 8 起**永久代被元空间（Metaspace，本地内存）取代**，`permgem space` 错误在 JDK 8+ 变为 `Metaspace`；`-XX:PermSize/MaxPermSize` 被移除。**原文基于 JDK 6/7**。
> - `StackOverflowError` 也可能是**栈帧过大**（大量局部变量）导致，不只是递归。

## 117. 5.1 Java 虚拟机内存模型

> **Java 虚拟机内存模型是 Java 程序运行的基础。JVM 将其内存数据分为：**

| 区域 | 用途 | 线程共享 |
|---|---|---|
| ① **程序计数器** | **用于存放下一条运行的指令** | 私有 |
| ② **虚拟机栈** | **用于存放函数调用堆栈信息** | 私有 |
| ③ **本地方法栈** | **用于存放函数调用堆栈信息**（native） | 私有 |
| ④ **Java 堆** | **所需的对象数据** | **共享** |
| ⑤ **方法区** | **存放程序的类元数据** | **共享** |

### 117.1 5.1.1 程序计数器

1. **很小的内存空间**。**每个线程必须有一个独立的程序计数器，用于记录下一条要运行的指令**。**各个线程之间的计数器互不影响，是一块线程的私有内存空间**。
2. **如果当前线程正在执行一个 Java 方法，则程序计数器记录正在执行的 Java 字节码地址**；**当执行一个 Native 方法，程序计数器为空**。

### 117.2 5.1.2 Java 虚拟机栈

1. **也是线程私有内存空间**。**它和 Java 线程一同创建，它保存方法的局部变量、部分结果，并参与方法的调用和返回**。
2. **JVM 允许栈动态或是固定的**。在 JVM 中，定义了两种异常与栈空间有关：**`StackOverflowError` 和 `OutOfMemoryError`**。
   - **如果线程在计算过程中，请求的栈深度大于最大可用的栈深度，则抛出 `StackOverflowError`**；
   - **如果 Java 栈可以动态扩展，但扩展时没有足够内存支持扩展，抛出 `OutOfMemoryError`**。
3. **使用 `-Xss` 参数指定栈的大小，如：`-Xss1M`**。

> [!warning] 原文编号异常
> 原文此处出现 **`3.1 -XX:+PrintGCDetails 用于打印 GC 详细信息`** 作为 5.1.2 节下的编号 3.1——**该参数与"虚拟机栈"无关，属于原文编号/内容错置**，照录并标注（该参数的正确说明见 5.5.4 节）。

4. **虚拟机使用一种叫"栈帧"的数据结构保存上下文**。**每个方法调用都伴随着栈帧的入栈操作，方法返回表示栈帧的出栈操作**。如果方法调用时**参数和局部变量较多，那么栈帧中的局部变量表就越大**。
   > **函数嵌套调用次数由栈大小决定；栈越大，函数嵌套调用次数越多。对一个函数而言，它的参数越多，内部局部变量越多，它的栈帧就越大，其嵌套调用次数越少。**
5. **在栈帧中，与性能调优关系密切的就是局部变量表**。它**用于存放方法参数和方法内部局部变量**，它**以"字"为单位对内存划分，一个字为 32 位长度**。**对于 `long` 和 `double`，占用两个字；其余类型都是一个字**。**对于非 static 方法，虚拟机还会将当前对象 `this` 作为参数传入当前方法**。

6. **局部变量的"字"对系统 GC 有影响**：**如果一个变量被保存在局部变量表中，那么 GC 根就能引用到这个局部变量所指向的内存空间，从而在 GC 时，无法回收这部分空间**。

```java
/**
 * 理论上，在显式调用 gc 时，变量 b 已经超出它的作用范围，其对应的空间应该已经被回收，
 * 但事实上没有——因为 b 还在局部变量表中，GC 根就能引用到这个局部变量所指向的内存空间，
 * 因此 System.gc() 无法回收它。
 */
public static void test1() {
    {
        byte[] b = new byte[1024];
    }
    System.gc();
}

// 手工置 null，解除局部变量表的引用
public static void test2() {
    {
        byte[] b = new byte[1024];
        b = null;
    }
    System.gc();
}

// 后续定义了新的局部变量，复用了 b 所占的字 → 可以回收
public static void test3() {
    {
        byte[] b = new byte[1024];
    }
    int a = 0;
    System.gc();
}

// 上层函数的栈帧已被销毁 → 总能被回收
public static void main(String[] args) {
    test1();
    System.gc();    
}
```

> **假设在该变量失效后，在这个函数内，又未能有定义足够多的局部变量来复用该变量所占的字，那么，在整个函数体中，这块内存区域是不会被回收的。如果函数体内的后续操作非常费时或申请了较大的内存空间，则系统性能受影响。在这种情况下，手工对要释放的变量设置为 null。**

| 方法 | `System.gc()` 前 b 能否被回收 | 原因 |
|---|---|---|
| `test1()` | **不能** | b 仍占着局部变量表的字，是 GC Root |
| `test2()` | **能** | 手工 `b = null` |
| `test3()` | **能** | 新变量 `a` 复用了 b 的字 |
| `main` 中调用后 gc | **能** | 上层栈帧已销毁 |

### 117.3 5.1.3 本地方法栈

> **用于 native 方法的栈，在 JVM 中不区分它和虚拟机栈的区别。**（HotSpot 中将两者合二为一。）

### 117.4 5.1.4 Java 堆

1. **几乎所有对象和数组都在堆中分配内存**。**它分为新生代和老年代**：**新生代用于存放刚刚创建的对象和年轻的对象**，**如果对象一直没被回收，生存的足够长，会被移入老年代**。
2. **新生代进一步分为**：

| 区域 | 说明 |
|---|---|
| **eden（伊甸园）** | **大部分对象刚刚建立时，通常放在这里** |
| **s0 和 s1（survivor space 0/1）** | **幸存者，即对象至少经历一次垃圾回收并得以幸存** |
| **tenured（老年代）** | **如果幸存区的对象到了指定年龄未被回收，则有机会进入老年代** |

### 117.5 5.1.5 方法区

1. **与堆相似，也是被所有线程共享**。**方法区主要保存的信息是类的元数据**。
2. **方法区是一块独立的 Java 堆内存空间，也称为永久区。但其中对象是可以被回收的**，主要有两个方面：**对永久区常量池的回收；二是永久区对类元数据的回收**。
3. **对常量池的回收策略很简单：只要常量池中的常量没有被任何地方引用，就可以被回收**：

```java
for (int i=0 ; i<Integer.MAX_VALUE ; i++)
    String t = String.valueOf(i).intern();
// String.intern() 方法表示：如果常量池中已经存在当前 String，则返回池中的对象。
// 如果常量池中不存在当前 String 对象，则先将 String 加入常量池，并返回池中的对象引用。
// 上述代码导致常量池饱和，如果 GC 不能回收永久区的这些常量数据，那么会抛出 OutOfMemoryError。
```

4. **每当常量池饱和，Full GC 总能顺利回收常量池数据。**
5. **对于类元数据回收条件：该类所有实例被回收，且装载该类的 ClassLoader 被回收。如果动态生成很多类（使用 CGLIB 等工具）有可能导致元数据无法回收，抛出 `OutOfMemoryError:PermGen space` 持久代溢出。**

> [!warning] 易错点
> - **JDK 7 起字符串常量池移到堆中**，JDK 8 起永久代→**Metaspace（本地内存）**，本节描述基于 **JDK 6/7**。
> - 类卸载的三个条件：① 该类**所有实例**已回收；② 加载该类的 **ClassLoader** 已回收；③ 该类对应的 **Class 对象**没有被任何地方引用。
> - 大量 `intern()` 在 JDK 6 会撑爆 PermGen，在 JDK 7+ 会撑爆堆。

## 118. 5.2 JVM 内存分配参数

### 118.1 5.2.1 设置最大堆内存

1. **最大堆内存指的是新生代和老年代大小之和的最大值，它是 Java 应用程序的堆上限**。
2. **使用 `java -Xmx11M` 设置最大内存 11M**。
3. **运行时使用 `Runtime.getRuntime().maxMemory()` 取得系统可用的最大内存**：

```java
// 字节向 MB 转换的简便方式（右移 20 位 = 除以 1024*1024）
long heapMaxSize = Runtime.getRuntime().maxMemory() >> 20;   // 系统可用的最大内存
long total = Runtime.getRuntime().totalMemory() >> 20;       // 堆内存大小
long free  = Runtime.getRuntime().freeMemory() >> 20;        // 空闲内存大小
```

4. **当程序内存超出 `-Xmx` 设置的时候，抛出 `OutOfMemoryError`。**

### 118.2 5.2.2 设置最小堆内存

1. **使用 JVM 参数 `-Xms` 可以用于设置系统的最小堆空间**，也就是 **JVM 启动时所占据的操作系统内存大小**。
2. **如果 `-Xms` 设置比较小，那么 JVM 为了保证系统尽可能在指定内存范围（`-Xms` 设置的）内运行，就会频繁 GC，以释放内存空间，从而影响性能**。
3. **JVM 会试图将系统内存尽可能限制在 `-Xms` 设置中，当实际内存接近该值时，会进行 Full GC。因此把 `-Xms` 设置为 `-Xmx`，可以在系统运行初期减少 GC 次数。**

### 118.3 5.2.3 设置新生代

1. **使用 JVM 参数 `-Xmn` 设置新生代大小**。**设置一个较大的新生代大小会减少老年代的大小，这个参数对系统性能以及 GC 行为影响很大**。**新生代大小一般设置为整个堆空间的 1/4 到 1/3 左右**。
2. **eg：`-Xmx11M -Xms11M -Xmn2M`**

### 118.4 5.2.4 设置持久代（方法区）

1. **持久代不属于堆的一部分。在 Hot spot 虚拟机中，使用 `-XX:MaxPermSize` 可以设置持久代的最大值，`-XX:PermSize` 可以设置持久代初始大小。**

| 参数 | 含义 | 本章给出的典型值 |
|---|---|---|
| `-Xmx` | 最大堆 | 11M / 20M / 63m / 3800m |
| `-Xms` | 最小堆（初始堆） | 通常与 `-Xmx` 一致 |
| `-Xmn` | 新生代大小 | 堆的 **1/4 ~ 1/3**；案例用 1m/2m/6m/2g |
| `-Xss` | 线程栈大小 | 1M / 128k |
| `-XX:PermSize` / `-XX:MaxPermSize` | 持久代初始/最大 | 2m（用于复现 Perm 溢出） |

> [!warning] 易错点
> - `-Xmn` 设得太大 → 老年代变小 → **Full GC 频繁**；设得太小 → **Minor GC 频繁且对象提前晋升**。
> - `-Xms` ≠ `-Xmx` 时堆会**震荡扩展/压缩**，带来额外 GC。
> - JDK 8+ 用 `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` 取代 Perm 参数。

## 119. 5.3 垃圾收集基础

### 119.1 5.2.3 垃圾回收算法与思想（原文编号如此）

> [!warning] 原文编号矛盾
> 本节在原文中编号为 **`5.2.3 垃圾回收算法与思想`**，但它位于 **5.3 垃圾收集基础** 之下，且 5.2 节下已有一个"5.2.3 设置新生代"。**本笔记照录原编号并保留在 5.3 节下。**

**1）引用计数法（Reference Counting）**
1. **对一个对象 A，只要任何一个对象引用了 A，则 A 的引用计数加 1；当引用失效，引用计数减 1。只要对象 A 的引用计数为 0，则对象 A 不可能被再使用**。
2. **引用计数无法处理循环引用**——比如对象 A 和对象 B 互相引用，没有第 3 方引用它们，A 和 B 本应该都被回收，但是由于它们的引用计数都不为 0，垃圾回收器无法识别，**导致内存泄露**。**因此 Java 垃圾回收器没有使用这种算法**。

**2）标记-清除算法（Mark-Sweep）**
1. **分为两个阶段：标记阶段和清除阶段**。**在标记阶段，首先通过根节点，标记所有从根节点开始的可达对象**；因此，**未被标记的对象就是未被引用的对象**，然后**在清除阶段，清除所有未被标记的对象**。
2. **该算法最大的问题是空间碎片**——**回收后内存空间是不连续的**，**在对象的堆空间分配算法中，尤其大对象的内存分配，不连续的内存空间的工作效率低于连续的内存空间**。

**3）复制算法（Copying）**
1. **与标记-清除算法相比，复制算法是一种相对高效的**。**它将原有的内存空间分为两块，每次只使用一块**；在垃圾回收时，**将正在使用的内存中的存活对象复制到未使用的内存块中**，之后**清除正在使用的内存块中的所有对象，交换两个内存的角色，完成垃圾回收**。
2. **如果系统中的垃圾对象很多，复制算法需要复制的存活对象数量并不会太大**。因此，**在真正需要垃圾回收的时刻，复制算法的效率是很高的**。又由于**是统一复制到新内存中，可确保没有碎片**。
3. **缺点：内存折半**。
4. **在 Java 的新生代串行垃圾回收器中，使用了复制算法的思想**。**新生代分为 eden 空间、from 空间和 to 空间 3 个部分**。其中 **from 和 to 空间可以视为用于复制的两块大小相同、地位相等、且可进行角色互换的空间块**（即 survivor 空间），**用于存放未被回收的对象**。
   > **在垃圾回收时，eden 空间中的存活对象会被复制到未使用的 survivor 空间中（假定是 to），正在使用的 survivor 空间（假定是 from）中的年轻对象也会被复制到 to 空间中**（**大对象，或者老年对象会直接进入老年代；如果 to 空间已满，则对象也会直接进入老年代**）。此时，**eden 空间和 from 空间中的剩余对象就是垃圾回收对象，可以直接清空，to 空间则存放此次回收后的存活对象**。
5. **复制算法比较适用于新生代。因为在新生代，垃圾对象通常会多于存活对象。**

**4）标记-压缩算法（Mark-Compact）**
1. **复制算法的高效性是建立在"存活对象少、垃圾对象多"的前提下**。**这种情况在年轻代经常发生，但是在老年代，更多情况是大部分对象是存活对象**。
2. **标记-压缩算法是一种老年代的回收算法，它在标记-清除基础上优化**：**在从根节点对所有可达对象做一次标记后，它并不是简单清理未标记的对象，而是将所有的存活对象压缩到内存的一端**，之后**清理边界外所有的空间**。**这种方式避免了产生碎片**。

**5）增量算法（Incremental Collecting）**
1. **对大部分垃圾回收算法而言，当垃圾回收时，所有线程都将挂起等待垃圾回收完成。如果垃圾回收时间太长，程序挂起时间很久，将严重影响用户体验**。
2. **增量算法是因为一次回收所有垃圾处理需要造成系统长时间的停顿，那么就可以让垃圾收集线程和应用程序线程交替切换**。**每次，垃圾收集线程只收集一小片区域的内存空间，接着切换到应用程序线程，反复直到垃圾回收完成**。**这种方式减少一次停顿的时间，但是因为线程切换和上下文转换的消耗，会使得垃圾回收的总体成本上升，造成系统吞吐量下降**。

| 算法 | 阶段 | 优点 | 缺点 | 适用 |
|---|---|---|---|---|
| 引用计数 | 计数增减 | 实时 | **循环引用无法回收** | **Java 未采用** |
| 标记-清除 | 标记 → 清除 | 简单 | **空间碎片** | 老年代（CMS 的并发标记阶段） |
| 复制 | 存活对象 → 另一半 | **无碎片、效率高**（垃圾多时） | **内存折半** | **新生代** |
| 标记-压缩 | 标记 → 压缩到一端 | **无碎片、不浪费空间** | 移动对象成本高 | **老年代** |
| 增量 | 分片交替执行 | **减少单次停顿** | **总吞吐下降** | 对延迟敏感场景 |

> [!info] 建议复习原书图表：新生代 eden/from/to 复制流程
> 核心结论：**复制算法把"内存折半"的代价换成了"零碎片 + 与存活对象数量成正比"的开销**，因此只在**垃圾对象占多数的新生代**才划算；老年代因为存活对象多，改用标记-压缩。

### 119.2 5.3.3 垃圾收集器的类型（四种分类维度）

> [!note] 原文编号提示
> 原文从 `5.2.3 垃圾回收算法与思想` 直接跳到 `5.3.3 垃圾收集器的类型`（缺失 5.3.1/5.3.2），照录。

| 维度 | 类型 | 说明 |
|---|---|---|
| **按线程数** | **串行垃圾回收器** | **一次只使用一个线程进行垃圾回收** |
| | **并行垃圾回收器** | **开启多个线程进行垃圾回收**；**在并行能力较强的 CPU 上，使用并行垃圾回收器可以缩短 GC 的停顿时间** |
| **按工作模式** | **并发式垃圾回收器** | **与应用程序线程交替工作，以尽可能减少应用程序的停顿时间** |
| | **独占式垃圾回收器** | **一旦运行，就停止应用程序中的其他线程，直到垃圾回收完成** |
| **按碎片处理** | **压缩式** | **回收完成后对存活对象压缩整理，消除碎片** |
| | **非压缩式** | 不整理 |
| **按工作内存区间** | **新生代 / 老年代** | 分别服务于不同代 |

> [!warning] 易错点（术语）
> - 原文此处"**并行**垃圾回收器与应用程序线程交替工作"的描述，在标准术语里应叫 **并发（Concurrent）**；**并行（Parallel）**指"多个 GC 线程同时工作"。原文混用了"并行/并发"，如实标注。
> - 典型搭配：新生代 **ParNew / Parallel Scavenge**，老年代 **CMS（并发、非压缩）**、**Parallel Old（并行、压缩）**、**G1（分区、压缩）**。

## 120. 5.4 常用调优案例和方法

### 120.1 5.4.1 将新对象预留在新生代

1. **由于 Full GC（老年代 GC）的成本要远远高于 Minor GC（新生代 GC），因此尽可能将对象分配在新生代是一项明智的做法**。虽然大部分情况下 JVM 会尝试在 eden 区分配对象，但是**由于空间紧张等问题，很可能不得不将部分年轻对象提前向老年代压缩**。**在 JVM 参数调优中，可以为应用程序分配一个合理的新生代空间，以最大限度避免新对象直接进入老年代的情况**。

**2）案例代码**：

```java
byte[] b1,b2,b3,b4;
b1 = new byte[1024*1024];
b2 = new byte[1024*1024];
b3 = new byte[1024*1024];
b4 = new byte[1024*1024];
```

**以 `-XX:+PrintGCDetails -Xmx20m -Xms20m -Xmn1m` 参数运行**：

```
Heap
 PSYoungGen      total 896K, used 296K [0x00000000fff00000, 0x0000000100000000, 0x0000000100000000)
  eden space 768K, 38% used [0x00000000fff00000,0x00000000fff4a1a0,0x00000000fffc0000)
  from space 128K, 0% used [0x00000000fffe0000,0x00000000fffe0000,0x0000000100000000)
  to   space 128K, 0% used [0x00000000fffc0000,0x00000000fffc0000,0x00000000fffe0000)
 PSOldGen        total 19456K, used 4096K [0x00000000fec00000, 0x00000000fff00000, 0x00000000fff00000)
  object space 19456K, 21% used [0x00000000fec00000,0x00000000ff000040,0x00000000fff00000)
```

> **其中虽然 b1、b2、b3 都是新生代对象，但是新生代 eden 只有 1m，仅可以存放一个对象数组。因此，连续 4 次分配后，只有 b4 留在 eden 区，而其他 3 个数组对象都已经移动到老年代（从老年代有使用 21% used 可以看出）。**

**增大新生代到 6m（`-Xmn6m`）**：

```
Heap
 PSYoungGen      total 14336K, used 4833K [0x00000000ff000000, 0x0000000100000000, 0x0000000100000000)
  eden space 12288K, 39% used [0x00000000ff000000,0x00000000ff4b8640,0x00000000ffc00000)
  from space 2048K, 0% used [0x00000000ffe00000,0x00000000ffe00000,0x0000000100000000)
  to   space 2048K, 0% used [0x00000000ffc00000,0x00000000ffc00000,0x00000000ffe00000)
 PSOldGen        total 4096K, used 0K [0x00000000fea00000, 0x00000000fee00000, 0x00000000ff000000)
  object space 4096K, 0% used [0x00000000fea00000,0x00000000fea00000,0x00000000fee00000)
```

> **老年代 0% used** —— 4 个 1MB 数组全部留在新生代。

**3）survivor 相关参数**：

> **一般来说，当 survivor 区空间（from+to）不足时，或者占用量达到 50% 时，就会将对象移入老年代（不管对象年龄多大）。设置合理的 survivor 区和 survivor 区使用率可以将年轻对象保存在新生代。**

```bash
# 合理的 survivor 区
-XX:+PrintGCDetails -Xmx20m -Xms20m -Xmn6m -XX:SurvivorRatio=2
# -XX:SurvivorRatio 表示新生代中 Eden 区与 Survivor 区的大小比值，这样设置保证 eden 只占 20%

# survivor 区使用率
-XX:+PrintGCDetails -Xmx20m -Xms20m -Xmn6m -XX:SurvivorRatio=8 -XX:Target-SurvivorRatio=90
# 虽然 eden 占 80%，但是 Target-SurvivorRatio 保证 survivor 中 from 区使用率达到 90% 时，
# 再将对象送入老年代
```

| 参数 | 含义 |
|---|---|
| `-XX:SurvivorRatio=n` | **Eden 与单个 Survivor 区的比值**（`=2` → eden:s0:s1 = 2:1:1，eden 占 1/2…原文说"保证 eden 只占 20%"，与 Ratio 语义不一致，属原文表述问题，照录） |
| `-XX:TargetSurvivorRatio=n` | **survivor 区使用率达到 n% 后才把对象送入老年代** |

### 120.2 5.4.2 大对象进入老年代

1. **对于大对象，如果出现在新生代可能会扰乱新生代 GC，并破坏新生代原有的对象结构**。因为**尝试在新生代分配大对象，很可能导致空间不足，为了有足够空间容纳大对象，JVM 不得不将新生代中的年轻对象挪到老年代**。
2. **可以将大对象直接分配到老年代，以提高 GC 效率**。**如果一个大对象又是短寿命对象，那么这种情况对 GC 是灾难**——**原本用于存放永久对象的老年代，被短命对象塞满**。因此，**避免使用短命的大对象**。
3. **可以使用 `-XX:PretenureSizeThreshold` 设置大对象直接进入老年代的阀值**。**这个参数只对串行收集器和新生代并行收集器有效，并行回收收集器不识别这个参数**。

**4）案例（分配 1MB 数组）**：

```java
byte[] b1;
b1 = new byte[1024*1024];
```

**默认（`-XX:+PrintGCDetails -Xmx20m -Xms20m -XX:+UseSerialGC`）**：

```
Heap
 def new generation   total 6144K, used 4568K [0x00000000f9a00000, 0x00000000fa0a0000, 0x00000000fa0a0000)
  eden space 5504K,  83% used [0x00000000f9a00000, 0x00000000f9e76298, 0x00000000f9f60000)
  from space 640K,   0% used [0x00000000f9f60000, 0x00000000f9f60000, 0x00000000fa000000)
  to   space 640K,   0% used [0x00000000fa000000, 0x00000000fa000000, 0x00000000fa0a0000)
 tenured generation   total 13696K, used 0K [0x00000000fa0a0000, 0x00000000fae00000, 0x00000000fae00000)
   the space 13696K,   0% used [0x00000000fa0a0000, 0x00000000fa0a0000, 0x00000000fa0a0200, 0x00000000fae00000)
 compacting perm gen  total 21248K, used 3102K [0x00000000fae00000, 0x00000000fc2c0000, 0x0000000100000000)
   the space 21248K,  14% used [0x00000000fae00000, 0x00000000fb107a40, 0x00000000fb107c00, 0x00000000fc2c0000)
No shared spaces configured.
```

> **可以看到新生代被占用了 83%，几乎沾满（原文"沾满"应为"占满"）。**

**加上 `-XX:PretenureSizeThreshold=1000000`**：

```
Heap
 def new generation   total 6144K, used 472K [0x00000000f9a00000, 0x00000000fa0a0000, 0x00000000fa0a0000)
  eden space 5504K,   8% used [0x00000000f9a00000, 0x00000000f9a76258, 0x00000000f9f60000)
  from space 640K,   0% used [0x00000000f9f60000, 0x00000000f9f60000, 0x00000000fa000000)
  to   space 640K,   0% used [0x00000000fa000000, 0x00000000fa000000, 0x00000000fa0a0000)
 tenured generation   total 13696K, used 4096K [0x00000000fa0a0000, 0x00000000fae00000, 0x00000000fae00000)
   the space 13696K,  29% used [0x00000000fa0a0000, 0x00000000fa4a0040, 0x00000000fa4a0200, 0x00000000fae00000)
 compacting perm gen  total 21248K, used 3102K [0x00000000fae00000, 0x00000000fc2c0000, 0x0000000100000000)
   the space 21248K,  14% used [0x00000000fae00000, 0x00000000fb107a40, 0x00000000fb107c00, 0x00000000fc2c0000)
No shared spaces configured.
```

> **看到 1MB 字节已经在老年代分配**（新生代 used 从 4568K 降到 472K，老年代 used 从 0K 升到 4096K）。

### 120.3 5.4.3 设置对象进入老年代的年龄

1. **在堆中，每个对象有自己年龄**。**如果对象在 eden 中，经过一次 GC 后存活，则被移动到 survivor 区中，对象年龄加 1**。**以后，对象每经过一次 GC 仍然存活，则年龄再加 1**。**当对象年龄达到阀值，就进入老年代，称为老年对象**。
2. **这个阀值最大值可通过 `-XX:MaxTenuringThreshold` 设置，它默认是 15**。**但并不是说 15 次后才进入老年代——JVM 根据运行时内存动态计算，这个参数只是最大值**。

### 120.4 5.4.4 稳定与震荡的堆大小

1. **稳定的堆大小是对垃圾回收有利的**，**获得一个稳定的堆大小的方式是使 `-Xms` 和 `-Xmx` 的大小一致**。这样**可以减少 GC 次数，但同时增加了每次 GC 的时间**。
2. **让堆大小在一个区间中震荡**：**在系统不需要使用大内存时，压缩堆空间，使 GC 应对一个较小的堆，可以加快单次 GC 的速度**。**JVM 提供两个参数用于压缩和扩展堆空间**：

| 参数 | 默认值 | 行为 |
|---|---|---|
| **`-XX:MinHeapFreeRatio`** | **40** | **设置堆空间最小空闲比例。当堆空间的空闲内存小于这个数值时，JVM 便会扩展堆空间** |
| **`-XX:MaxHeapFreeRatio`** | **70** | **设置堆空间的最大空闲比例。当堆空间的空闲内存大于这个数值时，便会压缩堆空间，得到一个较小的堆** |

> **注：当 `-Xms` 和 `-Xmx` 一样时，上面两个参数无效。**

### 120.5 5.4.5 吞吐量优先案例

> **在拥有 4GB 内存和 32 核 CPU 的机器上，进行吞吐量优化（吞吐量优化是尽可能减少系统的执行垃圾回收的总时间）。**

```bash
java -Xmx3800m -Xms3800m -Xmn2g -Xss128k -XX:+UseParallelGC -XX:+ParallelGCThreads=20 -XX:+UseParallelOldGC
```

| 参数 | 作用 |
|---|---|
| `-Xmx3800m -Xms3800m` | **将堆大小设置一致，避免内存频繁震荡导致系统性能下降** |
| `-Xss128k` | **减少线程栈的大小。这样使剩余的系统内存支持更多的线程** |
| `-Xmn2g` | **设置新生代大小** |
| `-XX:+UseParallelGC` | **设置新生代并行回收收集器。它是关注吞吐量的收集器，尽可能减少 GC 时间** |
| `-XX:+ParallelGCThreads` | **设置用于垃圾回收器的线程数，通常可以和 CPU 数量相等**（案例设为 20） |
| `-XX:+UseParallelOldGC` | 老年代使用并行收集器 |

### 120.6 5.4.7 降低停顿时间（CMS）

> **1、首先使用关注系统停顿的 CMS 回收器。其次，为了减少 GC 次数，尽可能将对象预留在新生代，因为新生代 Minor GC 的成本远小于 Full GC。**
> **可以参考的参数：`-XX:SurvivorRatio`、`-XX:TargetSurvivorRatio`、`-XX:MaxTenuringThreshold`**

| 目标 | 优先收集器 | 关键参数 |
|---|---|---|
| **吞吐量优先** | Parallel GC + Parallel Old GC | `-XX:+UseParallelGC`、`-XX:+UseParallelOldGC`、`-XX:ParallelGCThreads` |
| **停顿时间优先** | **CMS** | `-XX:SurvivorRatio`、`-XX:TargetSurvivorRatio`、`-XX:MaxTenuringThreshold` |

> [!warning] 原文缺失提示
> 原文在 `5.4.5` 之后直接是 `5.4.7`，**没有 5.4.6**，照录并标注。

## 121. 5.5 使用 JVM 参数

### 121.1 5.5.1 JIT 编译参数

1. **JVM 的 JIT（Just-In-Time）编译器，可以在运行时将字节码编译成本地代码，从而提高函数执行效率**。
   - **`-XX:CompileThreshold` 为 JIT 编译的阀值**：**当函数调用次数超过此值时，JIT 就将字节码编译成本地机器码**。
   - **在 client 模式下，`-XX:CompileThreshold` 默认取值是 1500；在 server 模式下，取值是 10000**。
   - **JIT 编译完成后，JVM 便会用本地代码代替原来的字节码解释执行**。

> 启动 server 或 client 模式的方法：
> ```bash
> java -server yourclass
> java -client yourclass
> ```

**2）实测（`-XX:CompileThreshold=1500 -XX:+PrintCompilation -XX:+CITime`）**：

```java
public class TestJIT {
	static long i = 0;
	public static void testJIT() {
		i++;
	}
	public static void main(String[] args) {
		for (int j=0 ; j<1588 ; j++)     // 故意超过 1500 次
			testJIT();
		long end = System.currentTimeMillis();
	}
}
```

**输出**：

```
     50   1%      java.lang.String::hashCode @ 32 (64 bytes)
     53   1       java.lang.String::charAt (33 bytes)
    136   2       java.lang.String::indexOf (166 bytes)
    138   3       client.TestJIT::testJIT (9 bytes)
    138   2%      client.TestJIT::main @ 5 (22 bytes)
    208   2%     made not entrant  client.TestJIT::main @ -2 (22 bytes)

Accumulated compiler times (for compiled methods only)
------------------------------------------------
  Total compilation time   :  0.176 s
    Standard compilation   :  0.087 s, Average : 0.029
    On stack replacement   :  0.089 s, Average : 0.045

  Total compiled bytecodes :    312 bytes
    Standard compilation   :    208 bytes
    On stack replacement   :    104 bytes
  Average compilation speed:   1773 bytes/s

  nmethod code size        :   1920 bytes
  nmethod total size       :   2920 bytes
```

> **前半部分是 `-XX:+PrintCompilation` 打印的、经过 JIT 编译的函数；后半部分是 `-XX:+CITime` 打印的 JIT 编译的基本信息。**
> **增大 `-XX:CompileThreshold` 的值，那么经过 JIT 编译的函数个数便会减少，同时在 JIT 上消耗的时间也减少。**

| 关键数值 | 值 |
|---|---|
| client 模式 CompileThreshold 默认 | **1500** |
| server 模式 CompileThreshold 默认 | **10000** |
| 本例总编译时间 | **0.176 s** |
| 本例编译字节码总量 | **312 bytes**（标准 208 + OSR 104） |
| 平均编译速度 | **1773 bytes/s** |
| nmethod 代码大小 / 总大小 | **1920 / 2920 bytes** |

> [!warning] 易错点
> - `%` 标记表示 **OSR（On Stack Replacement，栈上替换）编译**——用于循环还在执行中时替换。
> - `made not entrant` 表示方法被去优化/不再进入（如分层编译降级）。
> - 现代 JVM 默认**分层编译（TieredCompilation）**，`-XX:CompileThreshold` 的作用被弱化。

### 121.2 5.5.2 堆快照

1. **当系统发生 `OutOfMemoryError` 时，可以使用 `-XX:+HeapDumpOnOutOfMemoryError` 导出当前堆快照**。因为**当该错误发生时，一些瞬时信息都随着程序终止而消失，因此保存快照很有用**。
2. **参数**：
```bash
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=C:\m.hprof
```
3. **得到的文件可以使用 `jvisualvm` 打开并查看**。

### 121.3 5.5.3 错误处理

1. **在系统发生 OOM 错误时，虚拟机可以在错误发生时运行一段第三方脚本**。比如：
```bash
-XX:OnOutOfMemoryError=C:\reset.bat
```

### 121.4 5.5.4 取得 GC 信息

**1）简要 GC 信息：`-verbose:gc` 或 `-XX:+PrintGC`**

```
[GC 4398K->4368K(9856K), 0.0006497 secs]
[GC 4368K->4352K(9856K), 0.0004828 secs]
[Full GC 4352K->4258K(9856K), 0.0030383 secs]
```

> **显示了 GC 前的堆栈情况以及 GC 后的堆栈大小和堆栈总大小，最后，显示了这次 GC 的总耗时。**

**2）详细信息：`-XX:+PrintGCDetails`**

```
[GC [PSYoungGen: 302K->288K(3008K)] 4398K->4384K(9856K), 0.0005605 secs] [Times: user=0.00 sys=0.00, real=0.00 secs] 
[GC [PSYoungGen: 288K->192K(3008K)] 4384K->4288K(9856K), 0.0027340 secs] [Times: user=0.06 sys=0.00, real=0.00 secs] 
[Full GC [PSYoungGen: 192K->0K(3008K)] [PSOldGen: 4096K->4258K(6848K)] 4288K->4258K(9856K) [PSPermGen: 3094K->3094K(21248K)], 0.0031333 secs] [Times: user=0.00 sys=0.00, real=0.00 secs] 
```

> **不仅包含 GC 总体情况，还包括新生代、老年代、永久区各自的 GC 信息。**

**3）打印 GC 发生时刻：`-XX:PrintGCTimeStamps`**

```
0.058: [GC 4398K->4352K(9856K), 0.0012579 secs]
0.059: [GC 4352K->4304K(9856K), 0.0002713 secs]
0.059: [Full GC 4304K->4258K(9856K), 0.0030887 secs]
```

> **以此，可以知道 GC 的频率和间隔。**

**4）查看新生代对象晋升老年代的实际阀值：`-XX:+PrintTenuringDistribution`**

```bash
-Xmx10m -XX:+PrintGC -XX:+PrintGCTimeStamps -XX:+PrintTenuringDistribution -XX:MaxTenuringThreshold=18
```

```
0.058: [GC
Desired survivor size 393216 bytes, new threshold 7 (max 18)
 4398K->4368K(9856K), 0.0010120 secs]
0.059: [GC
Desired survivor size 393216 bytes, new threshold 7 (max 18)
 4368K->4320K(9856K), 0.0032748 secs]
0.062: [Full GC 4320K->4258K(9856K), 0.0031731 secs]
```

> **由此看出实际晋升老年代的年龄是 7**（虽然 `-XX:MaxTenuringThreshold=18` 指示最大年龄 18）。

**5）应用停顿时间：`-XX:+PrintGCApplicationStoppedTime` 与 `-XX:+PrintGCApplicationConcurrentTime`**

> **分别显示应用程序在 GC 发生时的停顿时间和应用程序在 GC 停顿期间的执行时间。**

```
Application time: 0.0194788 seconds
Total time for which application threads were stopped: 0.0057620 seconds
```

**6）保存 GC 日志**：**`-Xloggc:C:\gc.log` 可以用于保存 GC log**。

**7）查看所有参数默认值**：**`java -XX:+PrintFlagsInitial`——显示所有可设置参数及默认值**。

| 参数 | 用途 |
|---|---|
| `-verbose:gc` / `-XX:+PrintGC` | 简要 GC |
| `-XX:+PrintGCDetails` | 详细（含各代） |
| `-XX:PrintGCTimeStamps` | 打印发生时刻（原文缺 `+`，照录） |
| `-XX:+PrintTenuringDistribution` | 晋升年龄分布 |
| `-XX:+PrintGCApplicationStoppedTime` | 应用停顿时间 |
| `-XX:+PrintGCApplicationConcurrentTime` | 应用并发时间 |
| `-Xloggc:<file>` | 保存日志 |
| `-XX:+PrintFlagsInitial` | 所有参数默认值 |
| `-XX:+PrintFlagsFinal` | 最终生效值（补充） |

### 121.5 5.5.5 类和对象追踪

> **JVM 提供一组参数用于获取系统运行时加载类（`-XX:+TraceClassLoading`）、卸载类（`-XX:+TraceClassUnloading`）用于跟踪类卸载情况。如果需要同时打开这两个开关，可以使用 `-verbose:class` 参数。**

### 121.6 5.5.6 控制 GC

1. **`-XX:+DisableExplicitGC`：用于禁止显式 GC 操作，即 `System.gc()` 调用**。如果程序中大量的 `System.gc()` 代码，**那么系统性能会下降**。
2. **对一般应用程序而言，是不需要进行类回收的**，因为**类回收性价比非常低**——**类一旦被载入，通常伴随应用程序的整个生命周期，进行类回收很可能没用**（**一般 OSGI 或者动态字节码大量生成类时，才使用类回收**）。**如果应用程序不需要类回收，则使用 `-Xnoclassgc`，就不会发生类回收，提供（提升）GC 性能**。
3. **`-Xincgc` 表示增量式 GC**。**增量式 GC 使用特定算法让 GC 线程和应用程序线程交叉执行，从而减少应用程序因 GC 而产生的停顿时间。**

> [!warning] 原文缺失提示
> 原文从 `5.5.6` 直接跳到 `5.5.9`，**缺失 5.5.7、5.5.8**，照录并标注。

### 121.7 5.5.9 使用大页

1. **对同样大小的内存空间，使用大页后，内存分页的表项就会减少，从而可以提升 CPU 从虚拟内存地址映射到物理内存地址的能力**。在支持大页的 OS 上，使用参数支持大页：
```bash
-XX:+UseLargePages       # 启用大页
-XX:LargePageSizeInBytes # 指定大页的大小
```

### 121.8 5.5.10 压缩指针

1. **在 64 位虚拟机上，应用程序所占内存大小要远远高于其 32 位版本（1.5 倍左右）**。这是因为 **64 位系统拥有更宽的寻址地址，与 32 位系统相比，指针对象的长度进行了翻倍**。为了解决这个问题，**64 位的 JVM 虚拟机可以使用 `-XX:+UseCompressOops` 参数打开指针压缩**，从一定程度上减少内存消耗。**启用该参数后，可以对以下指针进行压缩**：
   - **Class 的属性指针**；
   - **对象的属性指针**；
   - **普通对象数组的每个元素指针**。
2. **虽然压缩指针可以节省内存，但压缩和解压也会对 JVM 造成一定性能损失**。

> [!note] 补充（原文未提但重要）
> **压缩指针在堆 ≤ 32GB（`-Xmx` < 32G）时默认开启**；超过 32GB 会自动关闭，此时内存占用陡增——**生产上堆建议控制在 31GB 以内**。

## 122. 5.6 实战 JVM 调优（Tomcat）

1. **Tomcat 使用 `startup.bat` 启动时，实际是调用同目录下的 `catalina.bat`。如果需要配置 Tomcat 的 JVM 参数，可以将其写入 `catalina.bat`。**
2. **其中 `CATALINA_OPTS` 和 `JAVA_OPTS` 都可以设置 Tomcat 的 JVM 参数**。**类似于堆大小、GC 日志和 JMX 端口等推荐配置在 `CATALINA_OPTS` 中**。为了获取 Tomcat 启动时的 GC 信息，在 `catalina.bat` 中加入：

```bat
set CATALINA_OPTS=%CATALINA_OPTS% -Xloggc:gc.log -XX:+PrintGCDetails
```

> **可以打开 GC 日志，并将日志写在 bin 目录下的 gc.log 中。**

| 变量 | 用途 | 区别 |
|---|---|---|
| `CATALINA_OPTS` | **仅用于 Tomcat 启动** | **推荐**（不会被 `stop` 等其它命令误用） |
| `JAVA_OPTS` | 所有 JVM 启动（含 stop 脚本） | 可能造成 stop 时也带一堆参数 |

> [!tip] 生产推荐配置（结合全文参数）
> ```bash
> -Xms4g -Xmx4g -Xmn1g -Xss256k
> -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump/
> -XX:+DisableExplicitGC
> -Xloggc:/data/logs/gc.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps
> ```

## 123. 3.4 引用类型（强 / 软 / 弱 / 虚）

**1）总览**：
> **在 Java 中提供了 4 个级别的引用：强引用、软引用、弱引用和虚引用。这 4 个引用级别中，只有强引用 `FinalReference` 类是包可见的，其他 3 种均是引用类型为 public，可以在应用程序中直接使用。它们都继承 `Reference` 接口。**

> [!warning] 原文表述提示
> 原文说"只有强引用 FinalReference 类是包可见的"——**强引用在 Java 中并没有对应的 `Reference` 子类**（它就是普通引用），`FinalReference` 实际用于 **finalize 机制**且是 `package-private`。此处照录原文并标注。

| 引用类型 | 类 | 回收时机 | 典型用途 |
|---|---|---|---|
| **强引用** | （无对应类） | **永不回收**（可达即不回收） | 普通对象引用 |
| **软引用** | `java.lang.ref.SoftReference` | **堆内存不足时才回收** | **内存敏感缓存** |
| **弱引用** | `WeakReference` | **只要发生 GC 就回收** | `WeakHashMap`、规范化映射 |
| **虚引用** | `PhantomReference` | 随时（get() 永远 null） | **跟踪对象回收、清理资源** |

### 123.1 3.4.1 强引用

```java
StringBuffer sb = new StirngBuffer("aaa");   // 原文笔误：应为 StringBuffer
// sb 就是强引用
StringBuffer str1 = sb;
// 那么 str1 和 sb 指向同一个对象，str1 也是强引用
```

> [!note] 强引用的三个特点
> ① **强引用可以直接访问目标对象**；
> ② **强引用指向的对象在任何时候不会被系统回收**；
> ③ **强引用可能导致内存泄露**。

### 123.2 3.4.2 软引用

1. **软引用是除强引用外最强的引用类型，`java.lang.ref.SoftReference` 使用软引用**。**一个持有软引用的对象，不会被 JVM 很快回收——JVM 根据当前堆的情况判断何时回收。当没有堆（内存）时，才会回收。当有内存时，软引用可以在内存中存活很长时间**。
2. **软引用的特点利于它实现对内存敏感的 Cache**：

```java
// 首先定义一个 MyObject 对象
public class MyObject {
    @Override
    protected void finalize() throws Throwable {
        super.finalize();
        System.out.println("finalize");
    }
    @Override
    public String toString() {
        return "aaa";
    }    
}

// 构造这个对象的软引用
MyObject obj = new MyObject();                                   // 强引用
ReferenceQueue softQueue = new ReferenceQueue<MyObject>();        // 引用队列
// 注册到 softQueue 软引用队列
SoftReference<MyObject> softRef = new SoftReference<MyObject>(obj, softQueue);
obj = null;                                                       // 删除强引用，系统内只剩下软引用
System.gc();
// GC 后 SoftReference 的情况：通过 get() 可以取到 MyObject 对象实例的强引用，证明没有回收
softRef.get();
byte[] b = new byte[4*1024*925];                                  // 分配一块大内存，强迫 GC
// GC 后 SoftReference 的情况：此时无法取到，返回 null。软引用被回收，它被加入注册的引用队列
softRef.get();
```

3. **引用队列的作用**：
> **使用 `ReferenceQueue` 清除失去了软引用对象的 `SoftReference`。作为一个 Java 对象，`SoftReference` 对象除了具有保存软引用的特殊性之外，也具有 Java 对象的一般性。所以当软引用对象引用的强引用对象回收后，这个 `SoftReference` 对象的 `get()` 方法返回 null，即 `SoftReference` 不再有意义**，因此**需要一个清理机制避免大量 `SoftReference` 导致内存泄露**。**使用 `ReferenceQueue` 保存失去意义的引用对象。可以使用 `ReferenceQueue` 的 `poll` 检查失效的软引用。**

| 阶段 | `softRef.get()` |
|---|---|
| 只删除强引用、普通 `System.gc()` | **非 null**（内存够，不回收软引用） |
| 分配大内存强迫 GC 后 | **null**（软引用被回收，软引用对象进入引用队列） |

### 123.3 3.4.3 弱引用

1. **它是一种比软引用弱的引用**。**在系统 GC 时，只要发现弱引用，不管系统堆空间是否足够，都会将内存回收**。但是，**由于垃圾回收器线程通常优先级低，因此，并不一定能很快发现持有弱引用的对象**。在这种情况下，**弱引用对象可以存在较长时间**。

```java
MyObject obj = new MyObject();                                   // 强引用
weakQueue = new ReferenceQueue<MyObject>();                       // 弱引用队列
// 注册到 weakQueue 软引用队列（原文此处误写"软引用队列"）
WeakReference<MyObject> weakRef = new WeakReference<MyObject>(obj, weakQueue);
obj = null;          // 删除强引用，系统内只剩下弱引用（如果不删除，弱引用不会返回 null）
weakRef.get();       // 它还保持存在
System.gc();
// GC 后 WeakReference 的情况，得到为 null
weakRef.get();
```

### 123.4 3.4.5 WeakHashMap 类及实现

> [!warning] 原文顺序颠倒
> **原文 `3.4.5 WeakHashMap类及实现` 排在 `3.4.4 虚引用` 之前**，本笔记照录原编号与顺序并标注。

1. **它使用弱引用作为内部数据的存储方案，可以作为简单缓存解决方案**。
2. **场景**：**在实现缓存的时候，一旦把一个对象引用放到一个缓存中，就很容易遗忘它，从而使得它不再有用之后的很长一段时间内仍然留在缓存中，严重的会造成内存泄漏。用 `WeakHashMap` 管理缓存，能够很好地解决这种情况**。
3. **WeakHashMap 的内部实现——它的 Entry 定义**：

```java
private static class Entry<K,V> extends WeakReference<K> implements Map.Entry<K,V> {
    private V value;
    private final int hash;
    private Entry<K,V> next;
    
    Entry(K key, V value, ReferenceQueue<K> queue, int hash, Entry<K, V> next) {
        super(key, queue);      // 构造了 key 的弱引用
        this.value = value;
        this.hash = hash;
        this.next = next;
    }
}
```

> **此外，`WeakHashMap` 的各项操作如 `put`、`get` 等，都调用了 `expungeStaleEntries()` 函数，以清理持有弱引用的项。**

4. **退化陷阱**：**因此，如果存放在 `WeakHashMap` 中的 key 都存在强引用，那么 `WeakHashMap` 功能就退化为 `HashMap`**，如：

```java
map = new WeakHashMap();
List l = new ArrayList();
for (int i=0 ; i<1000 ; i++) {
    Integer ii = new Integer(i);
    l.add(ii);              // ← List 持有强引用，WeakHashMap 永远不会自动清除
    map.put(ii, new byte[i]);
}
```

> [!warning] 易错点
> - **`WeakHashMap` 弱的是 key，不是 value**。value 若反向引用 key，同样会内存泄露（需要把 value 也包一层弱引用）。
> - 上面的例子正是"退化"演示：`l` 强引用着所有 `Integer`，`WeakHashMap` 一个都清不掉。
> - `WeakHashMap` **不是线程安全的**；缓存场景优先考虑 Caffeine/Guava（支持基于容量、时间的驱逐策略）。

### 123.5 3.4.4 虚引用

1. **最弱的一个**。**一个持有虚引用的对象，几乎和没有一样，随时可能被垃圾回收**。**虚引用的 `get()` 方法总是返回 null，即使强引用存在**。**当垃圾回收器准备回收一个对象时，如果发现它还有虚引用，就会在垃圾回收后、销毁这个对象时，将这个虚引用加入引用队列**。**在虚引用队列中，一旦取得这个虚引用对象，则表示该对象正式被回收**。
2. **对象的 `finalize` 方法在对象销毁时，只会被调用一次**，即使进行了多次 `System.gc()` 方法调用。
3. **虚引用最大作用是跟踪对象回收、清理被销毁对象相关资源**。因为**由于 `finalize()` 中存在让对象复活的情况**，如：

```java
public class MyObj {
    public static MyObj obj;
    public void finalize() {
        super.finalize();
        ...
        obj = this;         // ← 对象复活！这就会造成内存泄露
    }
}
```

> **使用虚引用不存在该问题，因为在虚引用队列中的对象，事实上已经完成了对象回收工作，是不可能再复活对象的。**

```java
MyObject obj = new MyObject();                                       // 强引用
phantomQueue = new ReferenceQueue<MyObject>();                       // 虚引用队列（原文误写"弱引用队列"）
// 创建虚引用
PhantomReference<MyObject> phantomRef = new PhantomReference<MyObject>(obj, phantomQueue);
// 模拟 MyObject 对象占用的资源
map.put(phantomRef, "db resource");
// 监控对象回收情况
new CheckRefQueue().start();
// 删除强引用    
obj = null;
// 下面代码为了回收 obj
Thread.sleep(1000);
int i = 1;
while (true) {
    System.gc();
    Thread.sleep(1000);
}
```

**`CheckRefQueue` 的核心代码（监控虚引用队列，一旦有对象被回收，便立即释放它占用的资源）**：

```java
Reference<MyObject> obj;
try {
    // 这行代码等待直到对象被回收    
    obj = (Reference<MyObject>)phantomQueue.remove();
    // 取得对象占用的资源
    Object value = map.get(obj);
    // 模拟清理资源
    map.remove(obj);      // 最后，完全释放这个引用
} catch ...
```

| 引用 | `get()` 行为 | 能否"复活"对象 |
|---|---|---|
| 软/弱 | 回收前返回对象，回收后返回 null | 弱引用 + finalize **可能复活** |
| **虚** | **永远返回 null** | **不可能**（入队时对象已回收完成） |

> [!warning] 易错点
> - 虚引用**必须**配合 `ReferenceQueue` 使用，否则毫无意义。
> - **`finalize()` 自 JDK 9 起被弃用**（JDK 18 默认禁用），推荐用 **`Cleaner`**（基于虚引用）或 `try-with-resources` 管理资源。
> - 虚引用对象本身（`PhantomReference` 实例）**也占内存**，要记得从队列取出后清理（如示例中的 `map.remove(obj)`）。

## 124. 根集合与垃圾对象的定义

> **Java 的内存管理机制是通过垃圾回收完成的。JVM 中垃圾对象的定义：一个对象创建后被放置在 JVM 的堆内存（heap）中，当永远不再引用这个对象时，它将被 JVM 在堆内存中回收。**
> **当对象在 JVM 中无法通过根集合到达时，就是垃圾对象。根集合是由类中的静态引用域与本地引用域组成，JVM 通过根集合索引对象。**

| 概念 | 说明 |
|---|---|
| **垃圾对象** | **无法通过根集合到达的对象** |
| **根集合（GC Roots）** | **类中的静态引用域 + 本地引用域**（局部变量表中的引用） |
| 补充（标准 JVM 的 GC Roots） | 还包括：**活跃线程的栈帧引用**、**JNI 局部/全局引用**、**被同步锁持有的对象**、**JVM 内部引用**（如 Class 对象、常量池引用） |

## 125. 2.2 JVM 中对象的生命周期

> [!note] 七个阶段
> **JVM 中对象生命周期分为 7 个阶段：创建阶段、应用阶段、不可视阶段、不可到达阶段、可收集阶段、终结阶段、释放阶段。**

| 阶段 | 含义 |
|---|---|
| 1 创建阶段 | 见 2.2.1 |
| 2 应用阶段 | 见 2.2.2 |
| 3 不可视阶段 | 见 2.2.3 |
| 4 不可到达阶段 | 见 2.2.4 |
| 5 可收集阶段 | （原文未展开） |
| 6 终结阶段 | （原文未展开，对应 `finalize()`） |
| 7 释放阶段 | （原文未展开） |

> [!warning] 原文缺失提示
> 原文只展开了**前 4 个阶段**（2.2.1~2.2.4），**可收集/终结/释放三个阶段没有对应小节**，如实标注。

### 125.1 2.2.1 创建阶段

**1）系统完成对象创建的五个步骤**：
1. **为对象分配内存**；
2. **开始构造对象**；
3. **递归调用其超类构造方法**（递归调用父类构造函数）；
4. **进行对象实例初始化与变量初始化**；
5. **执行构造方法体**。

**2）创建对象的两条规则**：

**① 避免在循环体中创建对象，即使该对象占用内存空间不大**

```java
// 反例：产生大量对象引用（上述代码可能是循环遍历 List 对象中的元素），浪费较大空间
for(int i=0 ; i<1000 ; i++) {
	Object obj = new Object();
	System.out.println(obj);
}

// 正例：这样仅在内存中保存一份该对象引用
Object obj = null;
for(int i=0 ; i<1000 ; i++) {
	obj = new Object();
	System.out.println(obj);
}
```

**② 不要过深的继承层次**（继承越深，创建时递归调用超类构造器越多，开销越大）

### 125.2 2.2.2 应用阶段

**1）应用阶段对象特征**：
1. **系统至少维护一个对象强引用**；
2. **所有对该对象的引用全部是强引用**（除非显式使用软引用、弱引用、虚引用）。

**2）软引用的适用模式**：

> **在内存不足时才回收它们。这些引用保证在 Java 抛出 `OutOfMemory` 之前，被设置为 null。用于实现缓存，保证最大程度使用内存而不引起 OutOfMemory。在处理一些占用内存较大而生命周期较长、但是使用不频繁的对象时尽量使用该技术。**

```java
A a = new A();
// 使用 a
...
// 使用完 a，将它设置为 soft 类型，并且释放强引用
SoftReference sr = new SoftReference(a);
a = null;
...
// 下次使用
if (sr != null) {
   a = sr.get();
} else { // 资源不足，软引用已经被释放，重新装载
	a = new A();
	sr = new SoftReference(a);
}
```

> **上述代码在对象被回收后重新创建，提高应用在对象对内存的使用率，提供（提升）系统稳定性。但创建软引用降低系统效率。比如：应用软引用对象的初始化过程耗时。**

**3）弱引用的适用模式**：

> **GC 总是回收它们。但是复杂关系的弱引用对象需要好几次 GC 才能回收。它常用于 Map 数据结构中，引用占用内存较大的对象——一旦该对象的强引用变为 null，对这个对象的引用就不存在了，GC 快速回收该对象空间。**
> **它适用于实现"无法防止其键（或值）被回收的规范化映射"。**

**① `WeakHashMap` 示例（原文描述）**：
> `WeakHashMap` 此种 Map 的特点是：**当除了自身有对 key 的引用外，此 key 没有其他引用，那么此 map 会自动丢弃此值**。
> 实例：此例子中声明了两个 Map 对象，一个是 `HashMap`，一个是 `WeakHashMap`，同时向两个 map 中放入 a、b 两个对象。**当 HashMap remove 掉 a 并且将 a、b 都指向 null 时，`WeakHashMap` 中的 a 将自动被回收掉**。
> **出现这个状况的原因是**：对于 a 对象而言，当 HashMap remove 掉并且将 a 指向 null 后，**除了 `WeakHashMap` 中还保存 a 外已经没有指向 a 的指针了，所以 `WeakHashMap` 会自动舍弃掉 a**；而**对于 b 对象虽然指向了 null，但 HashMap 中还有指向 b 的指针，所以 `WeakHashMap` 将会保留**。

**② 中等生命周期对象（如客户端套接字）的内存泄露**：

```java
public class NetManager {
	private Map<Socket, String> m = new HashMap<Socket, String>();
	..
}
```

> **元素数据的生命周期需要与套接字的生命周期挂钩，除非知道什么时候不需要这个套接字并且将其从 Map 中删除相应的映射，否则，Socket-String 对象永远在 Map 中，远远超出了响应请求和关闭套接字的时间。**
> **如果 Map 中的键值不是弱引用对象，那么这个对象在从集合中删除之前不能被回收，即使该对象已经长期未使用。使用 `WeakHashMap` 代替——它保证即使不删除也能回收。**

### 125.3 2.2.3 不可视阶段

> **说明其他区域的代码已经不可再引用它，其强引用已经消失。比如本地变量超出其可视范围。**
> **当一个对象使用完，应该主动设置为 null，加快回收，在函数中也如此。**

### 125.4 2.2.4 不可到达阶段

> **对象引用根集合中再也找不到直接或间接的强引用。**

## 126. 2.4 数组的创建

> **如果遇到保存元素占用空间较大或数组本身长度较大的情况，可以采用上面软引用技术引用数组，以"提醒"JVM 及时回收垃圾。**

```java
..
Object obj = new char[10000];
SoftReference ref = new SoftReference(obj);
...
// JVM 根据运行时内存资源的使用情况，来把握是否回收该对象。
// 这可能导致想使用数组时，该对象已经被回收
```

> [!warning] 易错点
> 用软引用持有大数组的**代价**是：**取用时可能已被回收，必须判空并重建**（同 2.2.2 的 `sr.get()` 模式）。缓存大对象要同时设计"重建"路径。

## 127. 2.5 合理使用静态变量

> [!note] 静态变量使用的条件（**全部具备**才行）
> ① **变量包含的对象体积较大，占用内存较多**；
> ② **变量包含的对象生命周期长**；
> ③ **变量所包含的对象数据稳定**；
> ④ **变量能共享**。

> [!warning] 易错点
> - 静态变量是 **GC Root**，生命周期与 ClassLoader 一致 → **最容易造成内存泄露**（见 tip 116.1 场景 1：全局静态 map 缓存局部变量）。
> - 静态集合**必须**有清理/淘汰机制（容量上限、定时清理、`WeakHashMap`）。

## 128. 2.10 Java 中有关内存管理的经验（四条）

| 序号 | 经验 |
|---|---|
| ① | **尽早释放无用对象的引用（`a=null`），不要让临时变量在退出作用域后自动释放，手动释放它们。**在使用复杂的对象图时，**如数组、队列、树等，由于对象互相引用关系复杂，及早释放加速回收** |
| ② | **尽量少用 `finalize()`，它会加大 GC 工作量** |
| ③ | **经常用到图片，可以使用 soft 引用类型。它可以尽可能将图片保存在内存中，而不引起 OutOfMemory** |
| ④ | **避免强制做系统垃圾回收（`System.gc()`），会增加垃圾回收时间** |

> [!warning] 易错点 / 现代补充
> - ① 的"手动置 null"在现代 JVM 上**多数情况已无必要**（JIT 能分析出变量不再使用），只在**长方法 + 大对象 + 后续还有大量代码**时才有效（见 tip 117.2 的 `test1/test2/test3`）。
> - ② `finalize()` **JDK 9 弃用**，改用 `Cleaner` / `AutoCloseable`。
> - ④ `System.gc()` 会触发 **Full GC**（除非 `-XX:+DisableExplicitGC`）；生产建议禁用。
> - ③ 图片缓存现代做法是**堆外内存 + LRU**（如 `LruCache`、Caffeine）。

## 129. 15.4 合并 Java 中的多进程与系统优化

**1）目标**：**将在多个 JVM 中运行的 java 小程序合并在一个 JVM 中使用多进程（线程）运行**。

**2）思路**：
> **由于每个 java 程序都有一个 main 方法进行启动，可以通过 `java.lang.reflect` 包中的 API 去解析一个 Java 应用的主类，找到该类 `main()` 方法，进而调用该方法。这样就能将多个 java 应用合并到一个 JVM 中。**

```java
public static void startAnotherClass(String classname, String[] args) throws Exception {
	// 获取另一个 java 应用的主类
	Class classObject = class.forName(classname);      // 原文笔误：应为 Class.forName
	// 查找另一个应用的主类中的 main 方法，
	// 在 main 方法中有一个字符串数组参数并设置参数类型
	Class[] mainParamType = {args.getClass()};
	// 找到 main 方法
	Method main = classObject.getMethod("main", mainParamType);
	// 创建一个对象数组参数，并将该参数传递给该方法
	Object[] mainParams = {args};
	// 运行另一个应用的 main 方法
	main.invoke(null, mainParams);                     // 静态方法，obj 传 null
}
```

| 步骤 | API |
|---|---|
| 1 加载主类 | `Class.forName(classname)` |
| 2 构造参数类型 | `new Class[]{ args.getClass() }`（即 `String[].class`） |
| 3 找 main | `classObject.getMethod("main", mainParamType)` |
| 4 调用 | `main.invoke(null, new Object[]{ args })` |

> [!warning] 易错点
> - 多个应用合并到**一个 JVM** 意味着**共享堆、共享静态域、共享 System.exit**——一个应用调 `System.exit(0)` 会**终止全部**。
> - 各自的 `main` 里的**死循环**会阻塞后续启动 → 需要**每个应用独立线程**。
> -  classpath / 类加载器冲突、日志框架冲突是常见坑；更稳妥的做法是**独立进程 + 容器编排**，而不是强行合并。
> - 原文代码 `class.forName(classname)` 应为 **`Class.forName(classname)`**，属原文笔误。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 为什么 `i % 2 == 1` 判断奇数在负数上会错？正确的两种写法是什么？
> 2. `final long MICROS_PER_DAY = 24*60*60*1000*1000; MILLIS_PER_DAY = 24*60*60*1000;` 相除输出什么？为什么？怎么改？
> 3. `Math.round(-10.5)` 等于多少？银行为什么要用 `RoundingMode.HALF_EVEN`？每 10 笔差多少钱？
> 4. `char x='X'; int i=0;` 下 `true?x:0` 和 `false?i:x` 各输出什么？JLS 的三条规则是什么？如何让两者一致？
> 5. `short x=0; long i=123456; x += i;` 输出多少？为什么能编译通过而 `x = x + i` 不行？
> 6. `2.00-1.10` 输出什么？`DecimalFormat` 能从根本上解决吗？货币计算的正确姿势有哪两种？
> 7. `subString()`（JDK 6）为什么会造成内存泄露？两种修复方式？JDK 7u6 之后呢？
> 8. 字符串拼接三种方式（`+` / `concat` / `append`）的性能排序与各自原因？常量累加时为什么 StringBuilder 反而慢（给出实测数值）？
> 9. `StringBuffer`/`StringBuilder` 默认容量是多少？扩容过程是怎样的？为什么要预设容量？
> 10. `count = count++` 循环 10 次后 count 是多少？写出 JVM 的四个步骤。
> 11. `Integer a=127,b=127; a==b` 与 `Integer c=128,d=128; c==d` 各是 true 还是 false？缓存范围？哪些包装类有缓存？
> 12. 包装类型中 `==`/`!=` 与 `>`/`<` 的语义差异是什么？混用基本类型会怎样？
> 13. finally 块里写 `return` 会导致哪两个问题？`System.exit(0)` 会执行 finally 吗？替代方案是什么？
> 14. return 基本类型与 return 引用类型时，finally 修改变量的结果有何不同？为什么？
> 15. 为什么不要在构造器中调用可覆写方法（举出 `[2]:null` 的推演过程）？
> 16. `forName` 加载一个类时，什么情况下会执行代码、什么情况下不执行？JDBC 的 `Class.forName` 起什么作用？
> 17. `getDeclaredXxx` 与 `getXxx` 的区别？为什么反射 `HashMap$HashIterator` 的 `hasNext` 会抛 `IllegalAccessException`？
> 18. `setAccessible(true)` 的真实含义是什么？（不是"授权"）性能提升多少倍？
> 19. 数组的类名在 JVM 里长什么样（`String[]`、`int[]`）？如何用反射真正创建一个数组？
> 20. 泛型擦除的四条转换规则？为什么 `List<String>[]` 不能初始化（给出 `oa[1] = li` 的论证）？为什么 `instanceof List<String>` 编译不过？
> 21. `List<T>`、`List<?>`、`List<Object>` 的读写能力与推荐使用顺序？
> 22. `Arrays.asList` 有哪三个坑（基本类型数组 / 不可变 / 与原数组共享）？
> 23. `subList` 是视图还是副本？生成子列表后再改原列表会发生什么？
> 24. 为什么 39.3 万条 HashMap 条目在 `-Xmx63m` 下会 OOM？两个原因 + 关键数字（2^20、0.75、7M）。
> 25. `switch(枚举)` 传入 null 会怎样？编译后变成了什么？
> 26. `EnumSet` 的两个实现类与 64 这个分界数字的由来？
> 27. 堆内存申请对象的 a→f 六步是什么？三种 OOM 的错误信息分别是什么？
> 28. `-Xmn` 一般取堆的多少？`-Xms` 与 `-Xmx` 设成一样的好处与代价？`MinHeapFreeRatio`/`MaxHeapFreeRatio` 默认值？
> 29. 五种 GC 算法各自的优缺点与适用代？为什么 Java 不用引用计数？
> 30. 对象晋升老年代的年龄阈值默认是多少？实际晋升年龄怎么查看（参数 + 日志字段）？
> 31. 软引用、弱引用、虚引用的回收时机与典型用途？`WeakHashMap` 在什么情况下会退化成 `HashMap`？
> 32. 对象生命周期的 7 个阶段叫什么？创建阶段的 5 个步骤是什么？
> 33. 静态方法能被"覆盖"吗？隐藏与覆盖的两点区别是什么？
> 34. `replaceAll` 与 `replace` 的区别？`.` 和 `$` 在正则里的含义？替换串里的 `\` 有什么坑？
> 35. 序列化时 `readResolve` / `writeReplace` / `writeObject` / `readObject` 的调用顺序与各自作用？单例类为什么要写 `readResolve`？

## 相关笔记

- **字符串** — String 常量池、substring、拼接性能、编码
- **集合** — List/Set/Map 的视图、遍历、扩容、内存账
- **异常处理** — 异常封装、异常链、受检查异常取舍、finally 语义
- **JVM** — 内存模型、GC 算法与收集器、调优参数
- **反射** — Class 对象、Accessible、forName、动态代理
- **泛型** — 类型擦除、通配符、泛型数组
- **IO** — 流关闭、字符集显式化、缓冲刷新
- **并发** — 类初始化死锁、多线程计数器、finalize 与 Cleaner
- [[序列化]] — serialVersionUID、final 字段、深浅拷贝
- **枚举** — 枚举常量、EnumSet、枚举工厂方法
- **注解** — 运行期注解、@Override 版本差异
- **内部类** — 静态 vs 非静态、匿名类、反射实例化
- **内存管理** — 内存泄露场景、四种引用、对象生命周期
- **JIT** — CompileThreshold、分层编译、PrintCompilation
- **最佳实践** — 全文 129 条技巧的通用编码准则

