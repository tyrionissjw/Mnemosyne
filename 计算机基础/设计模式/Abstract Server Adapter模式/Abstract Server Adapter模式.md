---
title: "Abstract Server / Adapter 模式：Light / Switch / Switchable / LightDIP / SwitchDIP / LightAdapter 源码解读"
source: "388ecd05f1bde059.txt; d27497f3e31597c1.txt; 6df4fd053d00b4d3.txt; 18d519f08a503ff5.txt; 348041bcb1c8c917.txt; 5173cafb4c14bad4.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1499
---

# Abstract Server / Adapter 模式：六个类的源码解读

> [!abstract] 主线
> 这一组是 **Robert C. Martin 经典的"开关与灯"（Switch / Light）例子**，演示**三步演进**：
>
> | 阶段 | 代码 | 问题 / 改进 |
> | --- | --- | --- |
> | ① **原始形态** | `Switch` 直接持有 `Light`（具体类） | **两个类相互依赖**，违反 DIP |
> | ② **Abstract Server** | 抽出 `Switchable` 接口，`SwitchDIP` 只依赖它 | **解决了相互依赖，是 DIP 原则的直接体现** |
> | ③ **Adapter 补强** | 加 `LightAdapter` 适配第三方 `Light` | 解决"**`Light` 改不了（第三方）**"时仍要接入的问题 |
>
> `Main` 的注释一句话概括第 ①→② 步：**"Abstract Server 模式就是将 12-15 行代码重构为 17-20 行。"**

> [!tip] 定位
> **Abstract Server** 是 **依赖倒置原则**（DIP）最经典的示例，出自《敏捷软件开发》（ASD）；**Adapter** 则是当"被适配方不可修改"时的补强手段。
> 相关：**SOLID原则**、**适配器模式**、**SRP**、[[开闭原则]]、[[依赖注入]]。

## 文件清单与角色映射

| 文件 | 类/接口 | 角色 | 属于哪个阶段 |
| --- | --- | --- | --- |
| `Light.java` | `Light` | **被控制的设备（服务端）** | ① 共用 |
| `Switch.java` | `Switch` | **客户端 · 改造前**（依赖具体 `Light`） | ① |
| `LightDIP.java` | `LightDIP implements Switchable` | **服务端 · 改造后**（自己实现接口） | ② |
| `SwitchDIP.java` | `SwitchDIP` | **客户端 · 改造后**（依赖抽象 `Switchable`） | ②③ |
| `LightAdapter.java` | `LightAdapter implements Switchable` | **适配器**（把第三方 `Light` 适配成 `Switchable`） | ③ |
| `Main.java` | `Main` | **演示 + 六条设计说明** | 全部 |

> [!warning] 语料缺失声明
> 代码中使用的 **`Switchable`** 接口（`LightDIP implements Switchable`、`LightAdapter implements Switchable`、`SwitchDIP` 的字段类型、`Main` 中的变量类型）**未在本次语料中提供 `Switchable.java`**。
> 由用法可判定它是**接口**，声明了 `void turnOn()` 与 `void turnOff()`。**其原始声明源码缺失，本笔记不作伪造。**

**`Main` 的三个演示段与输出：**

```java
// ① 改造前（12-15 行）
Light light = new Light();
Switch sw = new Switch(light);
sw.turnOn();    // → "Turn On"
sw.turnOff();   // → "Turn Off"

// ② Abstract Server（17-20 行）
Switchable swa = new LightDIP();
SwitchDIP swDip = new SwitchDIP(swa);
swDip.turnOn();  // → "Turn On"
swDip.turnOff(); // → "Turn Off"

// ③ Adapter 补强（26-30 行）
Light light1 = new Light();
LightAdapter la = new LightAdapter(light);
SwitchDIP swDip1 = new SwitchDIP(la);
swDip1.turnOn();  // → "Turn On"
swDip1.turnOff(); // → "Turn Off"
```

**完整输出（6 行）：**
```
Turn On
Turn Off
Turn On
Turn Off
Turn On
Turn Off
```

> [!warning] 源码事实：`light1` 声明后未被使用
> 第 26 行 `Light light1 = new Light();` 创建了一个新对象，但第 27 行适配的是 **第 12 行的 `light`**：
> ```java
> Light light1 = new Light();          // ← 创建后从未被使用
> LightAdapter la = new LightAdapter(light);   // ← 用的是第 12 行的 light
> ```
> 因此 `light1` 是一个**未被使用的局部变量**。程序**照常运行**（用的是 `light`），只是多创建了一个对象。
> 本笔记**原样保留并标注**，不替它修改。

---

## Main.java

```java
public class Main {
	 public static void main(String[] args) {
		 /*
			 0.Abstract Server模式就是将12-15行代码重构为17-20
			 1.Abstract Server模式解决了两个类相互依赖的问题。它是DIP原则的直接体现
			 2.接口(Switchable)是从客户(Switch)的角度起的，表明接口是属于客户而不是派生类(Light)
			 3.客户(Switch)和接口(Switchable)的逻辑关系要强于接口(Switchable)和派生类(LightDIP)的逻辑关系，因为若接口不存在则无法使用Switch，
				 而若Light不存在仍可使用Switch
			 4.逻辑关系和实体关系强度不一致，继承是一个比聚合强的多的实体关系
			 5.把继承层次结构一起放到一个包里是不对的，应将客户和它们控制的接口打包在一起			 
         */
		 Light light = new Light();
		 Switch sw = new Switch(light);
		 sw.turnOn();
		 sw.turnOff();
		
		 Switchable swa = new LightDIP();
		 SwitchDIP swDip = new SwitchDIP(swa);
		 swDip.turnOn();
		 swDip.turnOff();
		 /*
			 Abstract Server模式可能违反单一职责原则，这使Light和Swtichable绑定在一起，而它们可能会因为不同的原因而改变
			 如：无法让Light继承Switchable由于Light是第三方软件。			 
			 此时使用Adapter模式重构，加入LightAdapter作为适配器
		 */
		 Light light1 = new Light();
		 LightAdapter la = new LightAdapter(light);
		 SwitchDIP swDip1 = new SwitchDIP(la);
		 swDip1.turnOn();
		 swDip1.turnOff();
	 }
}
```

### 要点解读

**职责**：演示三段演进，并给出**六条 + 一段**设计说明（本组理论核心）。

**第一段注释（编号 0-5）逐条拆解：**

| 编号 | 原文 | 解读 |
| --- | --- | --- |
| ⓪ | **Abstract Server 模式就是将 12-15 行代码重构为 17-20 行** | 一句话点明重构的**范围**：`Switch(light)` → `SwitchDIP(swa)` |
| ① | Abstract Server 模式**解决了两个类相互依赖的问题**，**它是 DIP 原则的直接体现** | 这是本模式的**定义与定位** |
| ② | 接口（`Switchable`）是**从客户（`Switch`）的角度起的**，表明**接口是属于客户而不是派生类（`Light`）** | 🔑 **最反直觉也最重要的一条**：接口归**调用方**所有 |
| ③ | 客户（`Switch`）和接口（`Switchable`）的**逻辑关系**要**强于**接口和派生类（`LightDIP`）的逻辑关系。因为**若接口不存在则无法使用 Switch，而若 Light 不存在仍可使用 Switch** | 用"去掉谁会崩"来判断**逻辑耦合的强弱** |
| ④ | **逻辑关系和实体关系强度不一致**，**继承是一个比聚合强得多的实体关系** | 逻辑上客户更依赖接口，但代码里继承（实现接口）是**更强的实体关系** |
| ⑤ | **把继承层次结构一起放到一个包里是不对的**，应**将客户和它们控制的接口打包在一起** | 给出**包结构**的指导（见下） |

> [!abstract] 编号 ② 是本组最值得记住的一句话
> **"接口是属于客户（Switch）的，不是属于派生类（Light）的。"**
>
> 传统直觉：`Light implements Switchable` → 觉得 `Switchable` 是"灯的能力"。
> 正确理解：`Switchable` 是 **Switch 需要的东西**——**客户定义自己需要什么接口，服务方去实现它**。
>
> 这就是为什么 **依赖倒置原则** 说"**高层模块定义接口，低层模块实现**"——**接口所有权在高层的客户手里**。

> [!note] 编号 ③ 的"去掉谁会崩"判据
> | 假设去掉 | 结果 | 说明 |
> | --- | --- | --- |
> | 去掉 `Switchable` | **`SwitchDIP` 无法使用** ❌ | 客户**强依赖**接口 |
> | 去掉 `LightDIP` | **`SwitchDIP` 仍可使用** ✅ | 可以换别的 `Switchable` 实现 |
>
> 结论：**客户↔接口 的逻辑关系 > 接口↔派生类 的逻辑关系**。

> [!warning] 编号 ④ 揭示的"不一致"（本组最容易忽略的一条）
> 逻辑上 **客户更依赖接口**；但代码实体上，**`LightDIP implements Switchable`（继承/实现）是比 `SwitchDIP` 持有 `Switchable` 引用（聚合）更强的关系**。
> 也就是说：**"谁更需要谁"和"谁被谁绑得更死"是两回事**。
> 这正是为什么编号 ⑤ 要谈**包结构**——因为实现关系（强）会把 `LightDIP` 和 `Switchable` 绑在一起，如果客户和它们分开打包，就会出现"客户包依赖了实现包"的问题。

> [!tip] 编号 ⑤ 的包结构原则（一条非常实用的工程建议）
> **❌ 错误做法**：把 `Switchable` + `LightDIP` + `LightAdapter`（整个继承层次）放进**同一个包**。
> **✅ 正确做法**：**把客户（`SwitchDIP`）和它控制的接口（`Switchable`）打包在一起**。
>
> 理由：接口属于客户，把二者放一起，**实现方（Light 侧）只需依赖这个包即可**；反过来若接口和实现打包、客户单独打包，则**客户要去依赖实现包**，依赖方向就倒过来了。

**第二段注释（Abstract Server 的局限 → Adapter 出场）：**

| 原文 | 解读 |
| --- | --- |
| **Abstract Server 模式可能违反单一职责原则** | 因为 `Light` 被迫同时是"灯"和"可被开关的东西" |
| 这使 **`Light` 和 `Switchable` 绑定在一起**，而它们**可能会因为不同的原因而改变** | `Light` 因"照明技术"变；`Switchable` 因"开关需求"变 —— **变化原因不同 = 违反 SRP** |
| 如：**无法让 `Light` 继承 `Switchable`，由于 `Light` 是第三方软件** | 现实约束：**改不了源码** |
| **此时使用 Adapter 模式重构，加入 `LightAdapter` 作为适配器** | 给出解法 |

> [!note] 三步演进的决策树
> ```
> 客户端要控制某个设备
>   ├─ 能改设备源码？ ──是──> Abstract Server：让设备 implements 客户定义的接口
>   │                          ⚠ 代价：设备与接口绑定，可能违反 SRP
>   └─ 不能改（第三方）？ ──> Adapter：加一个适配器类 implements 接口，内部持有设备
> ```
> 本组三种写法**都跑通了**，正是为了让你看清这条决策路径。

> [!warning] 注意注释里的拼写
> 原文写的是 **"Swtichable"**（`t` 与 `i` 顺序颠倒）以及前面编号 ③ 里的 **`Switch`/`Switchable` 混用**。
> 这是**原文的笔误**，本笔记**原样引用、不作修正**，但阅读时请按 `Switchable` 理解。

---

## Light.java

```java
public class Light {
	 public void turnOn() {
		 System.out.println("Turn On");
	 }
	 
	 public void turnOff() {
		 System.out.println("Turn Off");
	 }
}
```

### 要点解读

**职责**：**被控制的设备（服务端/被适配者）**——本例的"灯"。

| 成员 | 说明 |
| --- | --- |
| `turnOn()` | 输出 `"Turn On"` |
| `turnOff()` | 输出 `"Turn Off"` |

> [!note] 这个类的关键特征：**它不知道 `Switchable` 的存在**
> `Light` **没有 `implements` 任何接口**，是一个**独立的、自洽的类**。
> 这正是 Abstract Server 想解决的场景（以及 Adapter 出场的理由）：
> - 改造前：`Switch` **直接持有它**（依赖具体类）
> - 改造后：它**改不了**（或不想改）→ 由 `LightAdapter` 来适配
>
> 现实对应：`Light` 就是那种**来自第三方库、不能修改源码**的类。

> [!question] 自测
> `Light` 与 `LightDIP` 的方法体完全一样（都打印 `Turn On`/`Turn Off`），它们的区别在哪？
> → **区别只在是否 `implements Switchable`**。`LightDIP` 多了一层"我实现了客户接口"的承诺，也因此**与接口绑定**（可能违反 SRP）；`Light` 保持独立，代价是**必须靠 Adapter 才能接入**。

---

## Switch.java

```java
public class Switch {
	 private Light light;
	 
	 public Switch(Light light) {
		 this.light = light;
	 }
	 
	 public void turnOn() {
		 light.turnOn();
	 }
	 
	 public void turnOff() {
		 light.turnOff();
	 }
}
```

### 要点解读

**职责**：**改造前的客户端**（开关）——本例要被重构的对象。

| 成员 | 说明 |
| --- | --- |
| `private Light light;` | ⚠ 字段类型是**具体类 `Light`** |
| `Switch(Light)` | 构造器只能接收 `Light` |
| `turnOn()` / `turnOff()` | 转发给 `light` |

> [!warning] 这就是 Abstract Server 要解决的问题："两个类相互依赖"
> `Switch` 依赖 `Light`（具体类），而 `Light` 的设计又必须满足 `Switch` 的要求（要有 `turnOn`/`turnOff`）——**双向纠缠**。
> 后果：
> - 想用 `Switch` 控制**别的设备**（风扇、电机）？**做不到**，字段写死是 `Light`。
> - 想换一种 `Light` 实现？**要改 `Switch` 源码**。
>
> **这就是违反 DIP 的典型症状：高层（`Switch`）依赖了低层（`Light`）的具体实现。**

> [!note] 改造前 vs 改造后，只改了一个东西
> | | `Switch`（改造前） | `SwitchDIP`（改造后） |
> | --- | --- | --- |
> | 字段类型 | `Light`（**具体类**） | `Switchable`（**接口**） |
> | 能控制的设备 | **只有灯** | **任何实现了 `Switchable` 的东西** |
> | 依赖方向 | 高层 → 低层具体（**违反 DIP**） | 高层 → 抽象（**符合 DIP**） |

---

## LightDIP.java

```java
public class LightDIP implements Switchable {
	 public void turnOn() {
		 System.out.println("Turn On");
	 }
	 
	 public void turnOff() {
		 System.out.println("Turn Off");
	 }
}
```

### 要点解读

**职责**：**改造后的服务端**——灯，但**自己实现了客户定义的接口**。

| 成员 | 说明 |
| --- | --- |
| `implements Switchable` | 承诺"我可被开关控制" |
| `turnOn()` / `turnOff()` | 输出同 `Light` |

> [!note] Abstract Server 的"正统"形态
> 客户端 `SwitchDIP` 定义并依赖 `Switchable`，服务端 `LightDIP` **主动去实现**这个接口——**依赖方向倒过来了**（低层依赖高层定义的抽象）。
> 这正是 DIP 的字面含义：**依赖倒置**。

> [!warning] 它的代价：可能违反 SRP（注释明确指出）
> | 变化原因 | 归属 |
> | --- | --- |
> | 照明技术/硬件变化 | 属于"灯"（`LightDIP` 本职） |
> | 开关协议/控制方式变化 | 属于"可被开关"（`Switchable`） |
>
> `LightDIP` 把这两件事**绑在一个类里**，于是**两个不同的变化原因**都会导致它修改 → **违反 SRP**。

> [!question] 自测
> 注释说"无法让 `Light` 继承 `Switchable` 由于 `Light` 是第三方软件"——这里的"继承"在 Java 里实际指什么？
> → 指 **`implements Switchable`**（实现接口）。原文用了"继承"这个宽泛说法，Java 中对接口的正确术语是**实现**。

---

## SwitchDIP.java

```java
public class SwitchDIP {
	 private Switchable light;
	 
	 public SwitchDIP(Switchable light) {
		 this.light = light;
	 }
	 
	 public void turnOn() {
		 light.turnOn();
	 }
	 
	 public void turnOff() {
		 light.turnOff();
	 }
}
```

### 要点解读

**职责**：**改造后的客户端**——只依赖抽象 `Switchable`。

| 成员 | 说明 |
| --- | --- |
| `private Switchable light;` | 字段类型是**抽象接口**（虽然字段名仍叫 `light`） |
| `SwitchDIP(Switchable)` | **构造器注入**：可接收任何 `Switchable` 实现 |
| `turnOn()` / `turnOff()` | 转发给抽象接口 |

> [!note] 与改造前的 `Switch` **代码结构完全一样，只换了字段类型**
> | 行 | `Switch` | `SwitchDIP` |
> | --- | --- | --- |
> | 字段 | `private Light light;` | `private Switchable light;` |
> | 构造器 | `Switch(Light light)` | `SwitchDIP(Switchable light)` |
> | 转发 | `light.turnOn()` | `light.turnOn()` |
>
> **改动如此之小，收益却极大**：从"只能控制灯"变成"能控制任何 `Switchable`"。这就是 DIP 的威力。

> [!warning] 字段名仍叫 `light`，但语义已泛化
> `private Switchable light;` —— 名字还叫 `light`（灯），但它**实际可以装任何 `Switchable`**（风扇、电机…）。
> 这是**源码事实**：重构时改了类型没改名字。更好的命名应为 `switchable` 或 `device`。如实标注，不替它改名。

> [!tip] 它同时被第 ② 段和第 ③ 段复用
> ```java
> SwitchDIP swDip  = new SwitchDIP(new LightDIP());     // ② 直接用 LightDIP
> SwitchDIP swDip1 = new SwitchDIP(new LightAdapter(light)); // ③ 用适配器包一层 Light
> ```
> **客户端代码一行没改**，只是换了注入的对象——这说明：**换成 Adapter 方案时，客户端完全不受影响**。这正是好抽象的标志。

> [!question] 自测
> 为什么"若 `Light` 不存在仍可使用 `Switch`"？
> → 因为 `SwitchDIP` 只依赖 `Switchable`。只要**有任何一个 `Switchable` 的实现**（哪怕是 `LightAdapter` 或一个新的 `FanDIP`），`Switch` 就能工作——**具体的灯不是必需品**。

---

## LightAdapter.java

```java
public class LightAdapter implements Switchable {
	 private Light light;
	 
	 public LightAdapter(Light light) {
		 this.light = light;
	 }
	 
	 public void turnOn() {
		 light.turnOn();
	 }
	 
	 public void turnOff() {
		 light.turnOff();
	 }
}
```

### 要点解读

**职责**：**适配器**——让**不能修改的第三方 `Light`** 也能被 `SwitchDIP` 控制。

| 成员 | 说明 |
| --- | --- |
| `implements Switchable` | **对外**：我就是客户要的 `Switchable` |
| `private Light light;` | **对内**：持有被适配的 `Light`（**组合/持有引用**） |
| `LightAdapter(Light)` | 构造器注入被适配对象 |
| `turnOn()` / `turnOff()` | **转调** `light` 的同名方法 |

> [!note] 适配器模式角色 → 类映射
> | 适配器模式角色 | 本组类 |
> | --- | --- |
> | Target（目标接口） | `Switchable`（**源码未提供**） |
> | Adaptee（被适配者） | `Light` |
> | Adapter（适配器） | `LightAdapter` |
> | Client（客户端） | `SwitchDIP` / `Main` |

> [!tip] 为什么这个方案化解了 SRP 问题？
> | 方案 | `Light` 的状态 | SRP |
> | --- | --- | --- |
> | Abstract Server（`LightDIP`） | 灯**自己实现** `Switchable` → 灯与开关协议绑定 | **可能违反** |
> | Adapter（`LightAdapter` + `Light`） | 灯**保持独立**，"可被开关"这件事**挪到适配器里** | **符合** ✅ |
>
> **`LightAdapter` 承担了"适配开关协议"这一份职责，`Light` 只管照明**——各自只有一个变化原因。

> [!warning] 本例是**对象适配器**（组合），不是类适配器（继承）
> `LightAdapter` 通过**持有 `Light` 实例**（`private Light light;`）来适配，属于**对象适配器**。
> 对比"类适配器"（`extends Light implements Switchable`，靠继承）——后者要求 `Light` 可被继承且 Java 只支持单继承，限制更多。
> **对象适配器更灵活，是推荐做法。**

> [!question] 自测
> `Light` 与 `LightAdapter` 的方法名恰好相同（`turnOn`/`turnOff`），适配器是不是多余的？
> → **不是多余**。Adapter 的价值**不在方法名是否相同**，而在**类型兼容**：`Light` 不是 `Switchable`，因此**无法传给 `SwitchDIP`**；`LightAdapter` 是，所以可以。
> 即便方法名相同，**类型不匹配就是不匹配**——这正是 Adapter 存在的意义。（真实场景中方法名/签名往往还不一样，适配逻辑会更明显。）

---

## 三种写法的完整对照

| 对比项 | ① `Switch` + `Light` | ② `SwitchDIP` + `LightDIP` | ③ `SwitchDIP` + `LightAdapter` + `Light` |
| --- | --- | --- | --- |
| 客户端依赖 | **具体类 `Light`** | 接口 `Switchable` | 接口 `Switchable` |
| 服务方是否需实现接口 | 否 | **是**（`LightDIP implements`） | 否（`Light` 保持干净） |
| 是否需要新类 | 否 | 需要 `Switchable` + `LightDIP` | 需要 `Switchable` + `LightAdapter` |
| DIP | ❌ 违反 | ✅ 符合 | ✅ 符合 |
| SRP | —— | **可能违反** | ✅ 符合 |
| 能否接入第三方类 | —— | ❌ 不能（改不了源码） | ✅ **能** |
| 客户端要改吗 | —— | 要改（换类型） | **不用再改**（复用 `SwitchDIP`） |

> [!info] 一句话总结本组
> **Abstract Server 用"抽出接口"打破相互依赖（DIP 的直接体现）；当服务方改不了时，用 Adapter 在不动它的前提下把它接进来（同时化解 SRP 问题）。**

> [!tip] 选择建议
> - 服务方**可修改**、且"实现接口"本就是它的职责 → **Abstract Server（`implements`）**，最简单
> - 服务方**来自第三方 / 会独立演化 / 不止一个客户** → **Adapter**，多一个类换取彻底解耦
> - 服务方**只此一个、不会再变** → 直接依赖也无妨，别过度设计

## 复习检查清单

1. 注释编号 ⓪ 说的"将 12-15 行重构为 17-20 行"指的是什么？
2. Abstract Server 模式解决了什么问题？它是哪个原则的直接体现？
3. 注释编号 ② 说接口 `Switchable` 属于谁？为什么这一点反直觉？
4. 编号 ③ 用什么方法判断逻辑关系的强弱？"去掉谁会崩"的结论是什么？
5. 编号 ④ 说的"逻辑关系和实体关系强度不一致"是什么意思？
6. 继承（实现接口）与聚合，哪个是更强的实体关系？
7. 编号 ⑤ 对包结构的建议是什么？为什么把继承层次放一个包里不对？
8. Abstract Server 可能违反什么原则？原因是什么？
9. 什么现实约束导致必须用 Adapter？
10. `Switchable.java` 是否在语料中？笔记如何标注？
11. `light1` 变量被使用了吗？实际适配的是哪个对象？
12. 程序的完整输出是几行？内容是什么？
13. `Light` 有没有 `implements` 任何接口？这意味着什么？
14. `Switch`（改造前）的字段类型是什么？带来什么限制？
15. 改造前后，`Switch` 与 `SwitchDIP` 的代码差异有多大？
16. `LightDIP` 与 `Light` 的方法体一样，区别在哪？
17. `SwitchDIP` 的字段名是什么？为什么这个命名不够好？
18. 为什么" `Light` 不存在仍可使用 `Switch`"？
19. `LightAdapter` 属于对象适配器还是类适配器？判断依据？
20. Adapter 方案为什么化解了 SRP 问题？
21. 方法名都叫 `turnOn`，适配器为什么仍不多余？
22. 换成 Adapter 方案时，`SwitchDIP` 需要改吗？
23. 三种写法在"DIP / SRP / 能否接入第三方类"三方面的对照如何？
24. 原文注释中的拼写笔误是哪个词？笔记如何处理？

## 相关笔记

- [[设计模式]]
- **依赖倒置原则**
- **适配器模式**
- **SOLID原则**
- **SRP**
- [[开闭原则]]
- [[依赖注入]]
- **结构型模式**
- **包设计原则**
- **Java基础**
