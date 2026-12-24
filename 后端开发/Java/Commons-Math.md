---
title: "Commons-Math 常用功能示例"
source: "Commons-Math.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 工具类
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 10188
---

# Commons-Math 常用功能示例

> [!abstract] 主线
> 本文汇总 **Apache Commons Math** 六个高频场景的落地写法：分数运算（**Fraction**）、数组极值（**NumberUtils**）、数值区间（**Range** 族）、单变量统计（**StatUtils** / moment 类）、线性方程组求解（**RealMatrix**）、以及用线性回归+计时器**估计程序剩余运行时间**（**SimpleRegression** + **StopWatch**）。一句话记忆：**Commons Math 把「分数/极值/区间/统计/解方程/时间预估」都封装成一行式 API**。

---

## 正文

### 8.1 使用分数（Fraction）

> [!note] 核心要点
> 用 `Fraction.getFraction(xxx)` 解析字符串或分子分母构造分数对象，再 `doubleValue()` 取小数；运算后 `reduce()` **约分**（防内存溢出）；`toProperString()` 把假分数转带分数。

```java
String userInput = "23 31/37";
Fraction fraction = Fraction.getFraction(userInput);
double value = fraction.doubleValue();
System.out.println(value);            // 23.83783783783784

Fraction numer1 = Fraction.getFraction(3, 4);            // 3/4
Fraction numer2 = Fraction.getFraction(51, 3509);        // 51/3509
Fraction numerator = numer1.multiplyBy(numer2);          // 分数乘法
Fraction denominator = Fraction.getFraction(41, 59);
Fraction fraction = numerator.divideBy(denominator);     // 除以 41/59
Fraction result = fraction.reduce();                     // 约分
System.out.println(result.reduce().toString());          // 分数形式
System.out.println(result.doubleValue());                // 小数形式

String properString = Fraction.getFraction("101/99").toProperString();
// 结果为 "1 2/99"
```

> [!info] Fraction 常用方法
> | 方法 | 作用 |
> |---|---|
> | `abs()` | 绝对值 |
> | `add/subtract/multiplyBy/divideBy` | 四则运算 |
> | `reduce()` | 约分 |
> | `negate()` | −1 × 自身 |
> | `invert()` | 调换分子分母 |
> | `getNumerator()` / `getDenominator()` | 取分子 / 分母 |
> | `getProperNumerator()` / `getProperWhole()` | 真分数分子 / 整数部分 |
> | `pow()` | 乘方 |

> [!warning] 易错点：getNumerator/getDenominator 命名
> 方法名直白但易看错：`getNumerator()` 返回**分子**、`getDenominator()` 返回**分母**；带 `Proper` 的才涉及带分数拆分。

### 8.2 数组最大 / 最小值（NumberUtils）

> [!note] 核心要点
> 用 `NumberUtils.max()` / `NumberUtils.min()` 直接取基本类型数组极值，支持 `double[]/long[]/int[]/short[]` 等。

```java
double[] array = {0.2, 0.4, 0.5, -3.0, 4.233, 4.266};
double max = NumberUtils.max(array);
double min = NumberUtils.min(array);
System.out.println(max + " " + min);   // 4.266 -3.0
```

> [!warning] 易错点：null 数组抛异常
> 数组为 `null` 时这两个方法抛 **`IllegalArgumentException`**，调用前需判空。

### 8.3 数字区域（Range）

> [!abstract] Range 总览
> `Range` 接口定义简单数字区域，按类型有不同实现：`NumberRange`、`DoubleRange`、`FloatRange`、`IntRange`、`LongRange`。

```java
Range safeSpeed = new DoubleRange(0.0, 65.0);
double d = 23.23;
System.out.println(safeSpeed.containsDouble(d));   // true

Range max = new DoubleRange(0.0, 100);
System.out.println(max.containsRange(safeSpeed));   // true（safeSpeed 完全在 max 内）

Range over = new DoubleRange(95, 200);
System.out.println(over.containsRange(max) + " " + over.overlapsRange(max) + " " + max.overlapsRange(over));
// false true true
```

> [!note] 关键方法
> - `containsDouble(xxx)`：测试 xxx 是否落在范围内；
> - `containsRange(xxx)`：xxx **完全**在 Range 内返回 true；
> - `overlapsRange(xxx)`：两 Range 有共享区域返回 true。

### 8.6 单变量统计（StatUtils）

> [!note] 核心要点
> `StatUtils` 提供静态方法直接算 min/max/mean/product/sum/variance。其内部把活委派给 `org.apache.commons.math3.stat.descriptive` 下的 `moment.*` / `rank.*` / `summary.*`。

```java
double[] values = {2.3, 5.4, 6.2, 7.3, 23.3};
System.out.println("min: "  + StatUtils.min(values));        // 2.3
System.out.println("max: "  + StatUtils.max(values));        // 23.3
System.out.println("mean: " + StatUtils.mean(values));       // 8.9
System.out.println("product: " + StatUtils.product(values)); // 13097.61036
System.out.println("sum: "  + StatUtils.sum(values));        // 44.5
System.out.println("variance: " + StatUtils.variance(values)); // 68.25500000000001
```

> [!info] 等价面向对象写法（moment 类）
> ```java
> Min min = new Min(); Max max = new Max(); Mean mean = new Mean();
> Product product = new Product(); Sum sum = new Sum(); Variance variance = new Variance();
> min.evaluate(values); max.evaluate(values); /* 同上 */
> ```
> 其他 API：`Percentile`（百分位数）、`GeometricMean`（几何均值）、`Skewness`（偏度）、`Kurtosis`（峰度）：
> ```java
> Percentile percentile = new Percentile();
> GeometricMean geoMean = new GeometricMean();
> Skewness skewness = new Skewness();
> Kurtosis kurtosis = new Kurtosis();
> percentile.evaluate(values, 80.0);  // 80 百分位
> ```

### 8.7 解线性方程组（RealMatrix）

> [!abstract] 矩阵求解总览
> 把线性方程组写成 `A·X = B`，用 `RealMatrixImpl` 装系数矩阵，`solve(values)` 求未知向量。

```java
double[][] coefficients = { {3.0, 20.0, 89.0}, {4.0, 40.0, 298.0}, {7.0, 21.0, 0.42} };
double[] values = {1324, 2999, 2039};
RealMatrix matrix = new RealMatrixImpl();
matrix.setData(coefficients);
double[] answers = matrix.solve(values);
System.out.println("Answers: " + ArrayUtils.toString(answers));
// {400.4839095455532, -36.59139305646149, 9.599731825759218}
// 即 x=400, y=-36, z=9.6
```

> [!warning] 易错点：无解抛异常
> 方程组无解时抛 **`InvalidMatrixException`**，需捕获处理。

### 8.10 估计程序剩余时间（SimpleRegression + StopWatch）

> [!abstract] 时间预估思路
> 用 **SimpleRegression** 做线性回归：以「剩余未完成步数」为 x、「当前耗时」为 y，拟合直线；预估结束点 = `getIntercept()`，剩余时间 = 预估结束点 − 已花费时间。配合 **StopWatch** 计时。

```java
public class ProcessEstimator {
    private SimpleRegression regression = new SimpleRegression();
    private StopWatch stopWatch = new StopWatch();
    private int units = 0, completed = 0, sampleRate = 1;

    public ProcessEstimator(int numUnits, int sampleRate) {
        this.units = numUnits; this.sampleRate = sampleRate;
    }
    public void start() { stopWatch.start(); }
    public void stop()  { stopWatch.stop(); }
    public void unitCompleted() {
        completed++;
        if (completed % sampleRate == 0) {
            long now = System.currentTimeMillis();
            regression.addData(units - completed, stopWatch.getTime()); // x=剩余步数, y=当前时间
        }
    }
    public long projectedFinish() { return (long) regression.getIntercept(); }
    public long getTimeSpent() { return stopWatch.getTime(); }
    public long projectedTimeRemaining() {
        return projectedFinish() - getTimeSpent();
    }
}
```

> [!note] 关键机制
> - 构造函数传入 `numUnits`（总步骤数）与 `sampleRate`（采样比率）；
> - `addData(xx, yy)` 中 **xx = 剩余未完成步数，yy = 当时时间**；
> - `projectedTimeRemaining()` = `getIntercept()`（预估结束点）− `getTimeSpent()`（已花时间）；
> - 实测：10000 步，每 1000 步打印，Time Spent 4s → Remaining 39s，13s → 31s，线性下降符合预期。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Fraction 如何解析字符串 "23 31/37"？如何取小数？
> 2. 分数乘法 / 除法 / 约分分别调用哪个方法？
> 3. toProperString() 对 "101/99" 返回什么？
> 4. NumberUtils.max/min 支持哪些数组类型？null 时抛什么异常？
> 5. Range 有哪些类型实现？containsDouble / containsRange / overlapsRange 的区别？
> 6. StatUtils 能直接算哪些统计量？内部委派到哪个包？
> 7. 百分位数 / 几何均值 / 偏度 / 峰度分别对应哪个类？
> 8. 用 RealMatrix 解 3 元方程组的关键步骤？无解抛什么异常？
> 9. ProcessEstimator 里 addData 的 x、y 各代表什么？
> 10. 剩余时间 = ？ − ？请用方法名表达。
> 11. SimpleRegression 预估结束点取哪个统计量？

## 相关笔记

- **Apache Commons Math**
- **Apache Commons**
- **Fraction**
- **NumberUtils**
- **Range**
- **DoubleRange**
- **StatUtils**
- **RealMatrix**
- **SimpleRegression**
- **StopWatch**
- **线性回归**
- **单变量统计**
- **线性方程组**
- **ArrayUtils**
- **InvalidMatrixException**
