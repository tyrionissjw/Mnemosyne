---
title: "ASM / AspectJ / cglib 字节码操作与 AOP"
source: "50ebb498910ada76.txt; 61eef8ef10c98038.txt; 356036981e026110.txt"
author: ""
tags:
  - Java/字节码
  - Java/AOP
  - ASM
  - AspectJ
  - cglib
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 4882
---

# ASM / AspectJ / cglib 字节码操作与 AOP

> [!abstract] 全篇主线
> 本合集覆盖**字节码操作与 AOP** 的三条技术路线：
>
> | 成员文档 | 层次 | 内容 |
> |---|---|---|
> | **A Guide to Java Bytecode Manipulation with ASM** | **最底层**：直接改字节码 | [[ASM]] 的两种 API（event-based / tree-based）、改字段/方法/类、如何使用改造后的 class（含 Java Instrumentation agent） |
> | **Intro to AspectJ** | **语言/框架层**：AOP | **AspectJ** 的三大织入方式（编译期 / 编译后 / 加载期）、AOP 八个核心概念、注解式切面 |
> | **Introduction to cglib** | **运行期**：动态生成子类 | **cglib** 的 `Enhancer` / `MethodInterceptor` / `FixedValue`、`BeanGenerator`、`Mixin` |
>
> 一句话定位：**三者都是"在编译之后仍可操作/生成 class"的技术**（cglib 原文即把它定义为 bytecode instrumentation），但**作用时机与抽象层次不同**。

> [!warning] 语料说明
> 三篇均为纯文本大纲，**所有代码块（Maven 坐标、Visitor 实现、`.aj` 切面、`aop.xml`）在抽取中丢失**（保留了少量关键常量：`ACC_PUBLIC + ACC_STATIC`、`Cloneable`、`toUnsignedString`、`org.objectweb.asm`、`META-INF/aop.xml`）。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中。

> [!warning] 原文编号异常（全部原样保留）
> - ASM 篇：`1,2,3(3.1/3.2),4(4.1-4.3),5(5.2)` —— **缺 `5.1`**（5 之后直接到 5.2）。
> - AspectJ 篇：**缺第 1 节**（从 `2. Overview` 开始）；原文把 `META-INF` 写作 **"META-INFO"**（第 8 节），属笔误，保留。
> - cglib 篇：编号 `1-6` 完整。

> [!tip] 复习建议
> 最容易混的是**时机**，请记住这条时间轴：
> ```
> 编译期(Compile-Time)  →  编译后(Post-Compile)  →  类加载期(Load-Time)  →  运行期(Runtime)
>   AspectJ CTW / APT       AspectJ PCW / ASM        AspectJ LTW / javaagent       cglib / JDK 动态代理
> ```
> ASM 是"手动改字节码"的工具；AspectJ 是"用切面语言声明，由它帮你改"；cglib 是"运行期生成子类代理"。

## 目录概览

| 编号 | 小节 | 所属 |
|---|---|---|
| 1-4(4.1-4.3)、5(5.2) | 概述 / 依赖 / ASM API 基础 / 操作字段-方法-类 / Java Instrumentation | ASM 篇 |
| 2-8(含 3.1/3.2、7.1/7.2) | Overview / 依赖 / Aspect 创建 / CTW / PCW / LTW / 注解式切面 | AspectJ 篇 |
| 1-6(含 4.1/4.2) | 概述 / 依赖 / Cglib / Enhancing（FixedValue / MethodInterceptor）/ BeanCreator / Mixin | cglib 篇 |

---

## 第一篇 A Guide to Java Bytecode Manipulation with ASM

### 1. 概述

- **使用 ASM 操作 java class，去增加方法、变量、改变现有方法的行为**。

> [!note] 核心结论
> ASM 是**直接读写 JVM 字节码**的库：它不理解 Java 源码，只认识 class 文件结构（常量池、字段表、方法表、属性、字节码指令）。
> 典型用途：AOP 底层（AspectJ/cglib 都曾基于它）、代理生成、代码覆盖率（Jacoco）、Mock 框架、性能监控埋点、Lombok 之外的增强。
> **与 **Lombok** 的区别**：Lombok 在**编译期**改 AST（源码层），ASM 改**已经编译好的 class 字节码**（二进制层）。

### 2. Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>org.ow2.asm</groupId>
>     <artifactId>asm</artifactId>
>     <version>9.7</version>
> </dependency>
> <!-- 需要 tree-based API（ClassNode）时再加 asm-tree；分析用 asm-analysis；工具类 asm-util -->
> ```

### 3. ASM API Basics

- **两种 API：Event-based（基于事件）和 Tree-based（基于树）**。

#### 3.1 Event-based API

原文要点：

1. **基于访问者模式（Visitor pattern）**，**和 XML 的 SAX 解析类似**。
2. **提供一个 `ClassVisitor` 的子类**。
3. **需要按照一个严格的顺序去调用 `ClassVisitor` 中的方法**。

> [!note] 核心考点（必背）
> ```java
> ClassReader  cr = new ClassReader(bytes);        // ① 读取
> ClassWriter  cw = new ClassWriter(0);            // ② 写出（ClassWriter 也实现 ClassVisitor）
> ClassVisitor cv = new MyClassVisitor(cw);        // ③ 自定义 Visitor，链式包住 writer
> cr.accept(cv, 0);                                // ④ 驱动：Reader 按顺序回调 Visitor 的方法
> byte[] out = cw.toByteArray();                   // ⑤ 得到改造后的 class 字节
> ```
> | 要点 | 说明 |
> |---|---|
> | 设计模式 | **访问者模式**，与 SAX 解析 XML 一模一样：**流式、事件驱动、不保留整棵树** |
> | 使用方式 | **继承 `ClassVisitor`**，只覆盖关心的回调 |
> | **严格顺序** | 回调必须按固定次序（visit → visitSource? → visitOuterClass? → **visitAnnotation** → visitAttribute → **visitInnerClass/visitField/visitMethod** → **visitEnd**）。**顺序写错会生成非法 class** |
> | 优点 | **内存占用小、速度快**（边读边写） |
>
> **类比记忆**：SAX 是"读到什么标签就回调什么"；ASM event-based 是"读到什么 class 结构就回调什么"。

#### 3.2 Tree-based API

原文要点：

1. **它是一个面向对象的 API**，**类似 JAXB 模型**。
2. **它仍基于 Event-based API**，**但是它引入 `ClassNode` root 类**，**它作为 class 结构的入口类**。

> [!note] 核心考点
> ```java
> ClassNode cn = new ClassNode();
> cr.accept(cn, 0);                     // 把 class 读进一棵"树"
> cn.fields.add(new FieldNode(...));    // 像操作普通对象一样改
> ClassWriter cw = new ClassWriter(0);
> cn.accept(cw);                        // 再把树写回字节
> ```
> | 维度 | Event-based | **Tree-based** |
> |---|---|---|
> | 模型 | 流式回调 | **`ClassNode` 对象树**（`fields` / `methods` 都是 List） |
> | 类比 | SAX | **`JAXB` / DOM**（原文类比） |
> | 底层 | — | **仍构建在 Event-based 之上** |
> | 代价 | 代码啰嗦 | **内存开销大**（整个 class 结构驻留内存） |
> | 适用 | 高性能、流水线 | **需要"先看全貌再决定怎么改"的场景**（如先找某字段是否存在） |

### 4. Working With the Event-based ASM API

原文要点：

1. **`ClassVisitor` 包含所有必要的方法去创建或修改类的所有部分**，**只需要覆盖必要的方法**。
2. **向 `Integer` 类添加 `Cloneable` 接口**（示例目标）。

> [!note] 核心结论：示例贯穿 4.1-4.3，都以 **`Integer` 类**为改造对象：
> - 4.1 → 加一个**字段**；
> - 4.2 → 把 `toUnsignedString` **改成 public**；
> - 4.3 → 让 `Integer` **实现 `Cloneable`**。

#### 4.1 Working With Fields

原文要点：

① **创建一个 `ClassVisitor` 用于向 `Integer` 类添加一个变量**（代码块丢失）。

② **覆盖 `visitField` 方法**，**检查需要添加的变量是否已经存在，并且设置一个 indicator（标记）**；**在返回时需要调用父类的 `visitField` 方法**，**因为 `visitField` 会对每个变量都调用一次**，**如果没有调用父类，表示该变量不写到 class 中**。

③ **`visitEnd` 是最后被调用的方法**，**建议在该方法中处理插入变量到类的逻辑**（`fieldName` 和 `fieldValue` 是通过构造方法传递进入该类的）；**需要在该方法最后调用 `cv.visitEnd()` 表示访问变量结束**。

④ **保证上面所有的类都来自包 `org.objectweb.asm` 下**。

⑤ **调用 `AddFieldAdapter`**，**这里的 writer 就是 `ClassWriter`，和 `ClassReader` 一样，它也实现 `ClassVisitor`**。

> [!note] 核心考点（本小节是全文最难也最有价值的一段）
> ```java
> public class AddFieldAdapter extends ClassVisitor {
>     private String fieldName;
>     private String fieldValue;
>     private boolean isFieldPresent;                 // ① indicator（标记）
>
>     @Override
>     public FieldVisitor visitField(int access, String name, String desc, String signature, Object value) {
>         if (name.equals(fieldName)) {
>             isFieldPresent = true;                  // ② 已存在，就不再添加
>         }
>         return super.visitField(access, name, desc, signature, value);  // ③ 必须调用父类！
>     }
>
>     @Override
>     public void visitEnd() {                        // ④ 最后被调用 → 在这里添加字段
>         if (!isFieldPresent) {
>             FieldVisitor fv = cv.visitField(ACC_PUBLIC, fieldName, "Ljava/lang/String;", null, fieldValue);
>             if (fv != null) fv.visitEnd();
>         }
>         cv.visitEnd();                              // ⑤ 必须收尾
>     }
> }
> ```
> | 规则 | 为什么 |
> |---|---|
> | **`visitField` 里必须调用 `super.visitField(...)`** | 它对**每个已有字段都会调用一次**；**不调用父类 = 告诉 ASM "丢弃这个字段"**（原文明确指出："如果没有调用父类表示该变量不写到 class 中"）—— **这是"删除字段"的实现方式** |
> | **在 `visitEnd()` 里添加字段** | `visitEnd` 是**最后**被调用的方法，此时已遍历完所有字段，才能确定"是否重复" |
> | **为什么能"去重"** | 先用 `visitField` 扫描一遍把 indicator 置位，到 `visitEnd` 再决定是否插入 |
> | **包名必须统一 `org.objectweb.asm`** | 混入别的包（如旧版 `org.objectweb.asm.commons` 的同类名）会导致类型不匹配 |
> | **`ClassWriter` 也实现 `ClassVisitor`** | 所以可以 `new AddFieldAdapter(classWriter)`，把改造结果直接写给 writer（**Reader 与 Writer 都是 Visitor，形成责任链**） |

> [!warning] 易错点
> - 忘记 `super.visitField(...)` → **整个类的所有字段被悄悄删掉**；
> - 忘记在 `visitEnd()` 里调 `cv.visitEnd()` → 生成的 class 结构不完整；
> - 忘记 `if (fv != null) fv.visitEnd()` → 部分 ASM 版本下字段属性不完整。

#### 4.2 Working With Methods

- **将 `toUnsignedString` 修改为 public（`ACC_PUBLIC + ACC_STATIC`）**（代码块丢失）。

> [!note] 核心考点
> ```java
> @Override
> public MethodVisitor visitMethod(int access, String name, String desc, String signature, String[] exceptions) {
>     if (name.equals("toUnsignedString")) {
>         return super.visitMethod(ACC_PUBLIC + ACC_STATIC, name, desc, signature, exceptions);  // 改访问标志
>     }
>     return super.visitMethod(access, name, desc, signature, exceptions);
> }
> ```
> | 项 | 说明 |
> |---|---|
> | 目标方法 | `Integer` 的 **`toUnsignedString`** |
> | 改造方式 | **替换 `access` 参数**为 **`ACC_PUBLIC + ACC_STATIC`** |
> | 机制 | 访问标志是**位掩码**（bit mask），所以用 **`+`** 组合（`ACC_PUBLIC | ACC_STATIC` 等价） |
>
> **常用标志**（复习用）：`ACC_PUBLIC`(0x0001) / `ACC_PRIVATE`(0x0002) / `ACC_STATIC`(0x0008) / `ACC_FINAL`(0x0010) / `ACC_SYNTHETIC`(0x1000)。
> **注意**：改方法"行为"（body）需要返回自定义 `MethodVisitor` 并在 `visitCode`/`visitInsn` 里插入指令；本例只改**可见性**，因此只需换 access。

#### 4.3 Working With Classes

原文要点：

1. **在 `visit()` 方法中修改 class**，**将 `Cloneable` 接口加入到 `Integer` 中**。
2. **其中 `visit()` 方法参数 `String[] interfaces` 表示 `Integer` 支持的接口**，**将 `Cloneable` 加入到该数组中**（代码块丢失）。

> [!note] 核心考点
> ```java
> @Override
> public void visit(int version, int access, String name, String signature,
>                   String superName, String[] interfaces) {
>     String[] withCloneable = Arrays.copyOf(interfaces, interfaces.length + 1);
>     withCloneable[interfaces.length] = "java/lang/Cloneable";    // 内部名（斜杠分隔）
>     super.visit(version, access, name, signature, superName, withCloneable);
> }
> ```
> | 要素 | 说明 |
> |---|---|
> | **入口方法** | **`visit(...)`** —— class 的**第一个**回调，携带版本、访问标志、类名、父类名、**接口数组** |
> | **改造点** | 把 **`java/lang/Cloneable`** 追加进 `String[] interfaces` |
> | **命名格式** | class 文件里的类型是**内部名**（`java/lang/Cloneable`），不是 `java.lang.Cloneable` |
>
> **归纳 4.1-4.3**：改字段走 `visitField`/`visitEnd`，改方法走 `visitMethod`，改类本身走 `visit`——**Visitors 的方法与 class 结构一一对应**，这正是"基于访问者模式"的含义。

### 5. Using the Modified Class

- **上述的代码是生成 class，之后需要使用生成的 class**。
- **最常用方法是将 class 写入磁盘再使用**，**也有一些其他方法直接使用**（代码块丢失）。

#### 5.2 Using Java Instrumentation（本篇缺 5.1）

原文要点：

1. **通过 Instrumentation，我们生成一个 jar 去使用修改的 class**。
2. **①首先需要生成一个 agent jar，该 jar 中有类 `Premain`**（代码块丢失）。
3. **②使用 Maven plugin 定义 `Premain` 类在一个 jar 的 manifest 中**（代码块丢失）。
4. **③打包上述类为一个 jar，并且在自己的类 `YourClass` 中使用**（代码块丢失）。

> [!note] 核心考点：用 `-javaagent` 在类加载时替换字节码
> ```java
> public class Premain {                       // ① premain 类
>     public static void premain(String agentArgs, Instrumentation inst) {
>         inst.addTransformer(new ClassFileTransformer() {
>             @Override
>             public byte[] transform(ClassLoader loader, String className, Class<?> classBeingRedefined,
>                                     ProtectionDomain pd, byte[] classfileBuffer) {
>                 if (!className.equals("java/lang/Integer")) return null;
>                 ClassReader cr = new ClassReader(classfileBuffer);
>                 ClassWriter cw = new ClassWriter(0);
>                 cr.accept(new AddFieldAdapter(cw), 0);
>                 return cw.toByteArray();     // 返回改造后的字节码
>             }
>         });
>     }
> }
> ```
> ```xml
> <!-- ② Maven：把 Premain-Class 写进 manifest -->
> <plugin>
>     <groupId>org.apache.maven.plugins</groupId>
>     <artifactId>maven-jar-plugin</artifactId>
>     <configuration>
>         <archive><manifestEntries>
>             <Premain-Class>com.example.Premain</Premain-Class>
>             <Can-Retransform-Classes>true</Can-Retransform-Classes>
>         </manifestEntries></archive>
>     </configuration>
> </plugin>
> ```
> ```bash
> # ③ 使用
> java -javaagent:agent.jar -cp . YourClass
> ```
> | 步骤 | 产物 |
> |---|---|
> | ① 写 `Premain` 类（含 `premain(String, Instrumentation)`）+ `ClassFileTransformer` | 转换器本体 |
> | ② 用插件把 **`Premain-Class`** 写进 **jar manifest** | agent jar |
> | ③ `-javaagent:agent.jar` 启动，在 `YourClass` 中使用改造后的类 | 生效 |
>
> **关键点**：`transform()` 返回 **null 表示不修改**；返回新字节数组表示替换。**这是 JVM 官方提供的"加载期改字节码"入口**（与 AspectJ 的 LTW 同源，见第二篇第 7 节）。

> [!warning] 易错点
> 修改 **JDK 自带类**（如本例 `java/lang/Integer`）会遇到：① 签名/引导类加载器限制；② JVM 对核心类的保护（可能需要 `-XX:+UnlockDiagnosticVMOptions` 等）；生产上极少这么干，示例中只是为了演示。

---

## 第二篇 Intro to AspectJ

> [!tip] 本篇定位
> 从"手写字节码"（第一篇）上升到"声明式 AOP"：用 **AspectJ** 的切面语言描述"在哪些点加什么逻辑"，由框架负责织入。
> 本篇编号不完整：**缺第 1 节**。

### 2. Overview（本篇缺第 1 节）

- **面向切面编程有三种不同形式：compile-time（编译期）、post-compile（编译后）、load-time（加载期） weaving（织入）**。

> [!note] 核心考点：三种织入方式的对比（必背）
> | 方式 | 时机 | 输入 | 特点 |
> |---|---|---|---|
> | **Compile-Time Weaving（CTW）** | **编译期** | **源码**（同时有 aspect 与 target 的源码） | 需要**特殊的 Java 编译器**（ajc） |
> | **Post-Compile Weaving（PCW）** | **编译后** | **已存在的 class / jar** | 不需要源码，直接织入二进制 |
> | **Load-Time Weaving（LTW）** | **类加载时** | 由 **weaving class loader / agent** 在加载时织入 | 最灵活，启动稍慢 |
>
> 这与本篇 4. 节列出的 AOP 三种织入方式（**编译器织入 / 类装载器织入 / 动态代理织入**）一一对应；其中 **Spring 采用动态代理织入**（后面会对比）。

### 3. Maven Dependencies

#### 3.1 AspectJ Runtime

- **当运行一个 AspectJ 程序时，classpath 需要包含如下 jar**（代码块丢失）。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>org.aspectj</groupId>
>     <artifactId>aspectjrt</artifactId>
>     <version>1.9.22</version>
> </dependency>
> ```
> **`aspectjrt`（运行时）**：编译/织入后的代码需要它提供的运行时支持才能跑起来。

#### 3.2 AspectJWeaver

- **除了 AspectJ 运行时库，也需要包含 `aspectjweaver.jar`，用于在 class 的加载阶段引入 advice**（原文写作 "AaspectJ"，笔误）。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>org.aspectj</groupId>
>     <artifactId>aspectjweaver</artifactId>
>     <version>1.9.22</version>
> </dependency>
> ```
> | jar | 用途 |
> |---|---|
> | `aspectjrt` | **运行时**支持 |
> | **`aspectjweaver`** | **加载期织入**（LTW）所需：在 **class 加载阶段**把 advice 引入 |

> [!warning] 原文笔误标注
> 本节 "**AaspectJ** 运行时库" 应为 **AspectJ**。保留原文写法。

### 4. Aspect Creation

原文要点：

1. **AspectJ 有 3 个核心的概念**（后文实际展开了更多，见下）。
2. 示例：**通过创建一个对账户的校验程序来介绍 AspectJ**：
   - **`Account` 对象，包含取钱方法**（代码块丢失）；
   - **创建一个 AspectJ 的文件 `AccountAspect.aj`，用于记录账户信息并且校验账户余额**（代码块丢失）；
   - **为 `withdraw` 方法创建了一个 pointcut 切点（4-5 行），创建三个 advice 增强**（代码块丢失）。

> [!note] 补充：切面文件长什么样
> ```java
> public aspect AccountAspect {
>     pointcut callWithdraw(int amount, Account acc):      // ① 切点：定位 withdraw 方法
>             call(boolean Account.withdraw(int)) && args(amount) && target(acc);
>
>     before(int amount, Account acc): callWithdraw(amount, acc) {   // ② advice：前置
>         System.out.println("取钱前，余额=" + acc.balance);
>     }
>     after(int amount, Account acc): callWithdraw(amount, acc) {    // ③ 后置
>         System.out.println("取钱后");
>     }
>     before(int amount): callWithdraw(amount, *) {                  // ④ 校验
>         if (amount <= 0) throw new IllegalArgumentException();
>     }
> }
> ```
> 文件后缀是 **`.aj`**（而不是 `.java`），由 AspectJ 编译器处理。

#### AOP 核心概念（原文逐条给出，全部保留）

① **连接点（JoinPoint）**
- **程序执行的某个特定位置**：如类开始初始化前、类初始化后、类某个方法调用前、调用后、方法抛出异常后。
- **一个类或一段程序拥有一些具有特定边界性质的特定点，这些代码中的特定点就称为"连接点"**。
- **连接点由两个信息确定**：**一是用方法表示的程序执行点**；**第二是用相对点表示的方位**。
- 举例：在 `Test.foo()` 方法执行前的连接点，**执行点为 `Test.foo()`，方位为该方法执行前的位置**。

② **切点（Pointcut）**
- **每个程序都拥有多个连接点**（如一个有两个方法的类，两个方法都是连接点），**连接点是程序类中客观存在的事物**。
- **如何定位到感兴趣的连接点？—— AOP 通过"切点"定位特定的连接点**。
- **连接点相当于数据库中的记录，切点相当于查询条件**；**切点和连接点不是一对一**，一个切点可以匹配多个连接点。
- **确切地说，找到的不是连接点**：因为连接点是"方法执行前/执行后包括方位信息"的具体程序执行点，**而切点只定位到某个方法上**，所以如果希望定位到具体连接点，**还需要提供方位信息**。

> [!note] 记忆锚点
> **JoinPoint = 记录，Pointcut = 查询条件（WHERE 子句）**。
> 且 **Pointcut 只定位到方法，方位（before/after/around）由 Advice 提供**——两者结合才能确定真正的连接点。

③ **增强（Advice）**
- **增强是织入到目标连接点上的一段代码**。
- **在 Spring 中，增强除了用于描述一段程序代码外，还拥有另一个和连接点相关的信息，即执行点方位**。
- **结合执行点方位信息和切点信息，就可以找到连接点**。
- 正因如此，**增强既包含用于添加到目标连接点的执行逻辑，又包含用于定位连接点的方位信息**。

> [!note] 核心结论
> Advice = **逻辑 + 方位**。三种基础方位：`before` / `after` / `around`（`around` 还能决定是否执行目标方法）。

④ **目标对象（Target）**：**增强逻辑的织入目标类**。

⑤ **引介（Introduction）**
- **引介是一种特殊的逻辑，它为类添加一些属性和方法**。
- **这样即使一个业务类原本没有实现某个接口，通过 AOP 的引介功能，可以动态地为该业务类添加接口的实现逻辑，让业务类成为这个接口的实现类**。

> [!note] 核心结论
> Introduction 是 **"给类加接口/字段"**——对应第一篇 ASM 里"给 `Integer` 加 `Cloneable` 接口"这件事，只是这里由框架完成。

⑥ **织入（Weaving）**：**增强添加到目标类具体连接点上的过程**。**AOP 有三种织入方式**：
- **<1> 编译器织入**，**要求使用特殊的 Java 编译器**；
- **<2> 类装载器织入**，**要求使用特殊的类装载器**；
- **<3> 动态代理织入**，**在运行期为目标类添加增强、生成子类的方式**。
- **Spring 采用动态代理织入**。

> [!note] 核心考点：三种织入 ↔ 三种 Weaving ↔ 三种时机
> | 原文分类 | 对应 AspectJ 术语 | 关键依赖 |
> |---|---|---|
> | 编译器织入 | **Compile-Time Weaving** | 特殊编译器（ajc） |
> | 类装载器织入 | **Load-Time Weaving** | 特殊 class loader / agent |
> | 动态代理织入 | —（Spring 的做法） | JDK 动态代理 / **cglib** |
>
> 第三项正好对应第三篇 cglib：**Spring AOP 在运行期为目标类生成子类（代理）来实现织入**。

⑦ **代理（Proxy）**
- **一个类被 AOP 织入增强后，就产生一个新类**，**它融合原有类和增强逻辑的功能**。
- **可以采用调用原类相同的方式调用代理类**。

⑧ **切面（Aspect）**
- **切面由切点和增强组成**，**它既包含了横切逻辑的定义，也包括了连接点的定义**。
- **Spring AOP 就是负责实施切面的框架**，**它将切面所定义的横切逻辑织入到切面所指定的连接点**。

**AOP 工作重点**（原文总结）：
- **如何将增强应用于目标对象的连接点上**，包括两个工作：**第一，如何通过切点和增强点定位到连接点上；第二，如何在增强中编写切面的代码**。
- **Spring AOP 通过 `Pointcut` 指定在哪些类的哪些方法上织入横切逻辑**，**通过 `Advice` 描述横切逻辑和方法的具体织入点（方法前、方法后、方法的两端等）**。
- **此外，Spring 通过 `Aspect`（切面）将 `Pointcut` 和 `Advice` 两者组装**；**有了 Aspect 信息，Spring 就可以利用 JDK 或 CGlib 动态代理技术进行代理**。

> [!note] 核心结论（本节最值得背的一句话）
> **Aspect = Pointcut + Advice**。Spring AOP 的实现手段是 **JDK 动态代理**或 **CGLib**，而 AspectJ 可以做到编译期/加载期织入——这是二者能力差异的根源（AspectJ 能拦截 `private` 方法、构造器、字段访问，Spring AOP 不能）。

### 5. Compile-Time Weaving

原文要点：

① **最简单的方式是编译时织入**；**当同时拥有 aspect 的 code 和 target 的 code 时，可使用该方式**，**将 target 的源码编译后形成一个带有织入代码的新的 class**；**之后，在执行代码时，将编织过程输出的类作为普通 Java 类加载到 JVM 中**。

② **可下载 AspectJ Development Tools（AJDT）**，**它包含一个 AspectJ 编译器**，**它包含可视化的 debug 信息**。

③ **对于 Maven，可使用如下插件编译**（代码块丢失）。

> [!note] 核心考点
> | 要点 | 说明 |
> |---|---|
> | **前提条件** | **同时拥有 aspect 源码和 target 源码**（这是 CTW 的硬约束） |
> | **产物** | 编译后直接得到**已织入**的 class；运行时**当作普通 Java 类加载**（无需额外 agent） |
> | **工具** | **AJDT**（Eclipse 插件，内含 **ajc 编译器**）或 Maven 的 **AspectJ 编译器插件（aspectj-maven-plugin / dev.aspectj）** |
> | 优点 | **零运行时开销**（织入已完成）；缺点是要源码 |
>
> ```xml
> <plugin>
>     <groupId>dev.aspectj</groupId>
>     <artifactId>aspectj-maven-plugin</artifactId>
>     <version>1.14</version>
>     <configuration><complianceLevel>17</complianceLevel></configuration>
>     <executions><execution><goals><goal>compile</goal><goal>test-compile</goal></goals></execution></executions>
> </plugin>
> ```

### 6. Post-Compile Weaving

原文要点：

1. **Post-Compile Weaving 用于织入到已经存在的类或 jar 中**，**可使用如下 maven 插件进行织入**（代码块丢失）。
2. **为了织入到目标 jar，需要将它们加入到 `<dependencies/>`**，**并且将它们加入到 `<weaveDependencies/>`**（原文明确给出配置元素名）。

> [!note] 核心考点
> | 步骤 | 动作 |
> |---|---|
> | ① 目标 jar 作为普通依赖 | 放进 `<dependencies/>` |
> | ② 同一批 jar 也要声明为织入对象 | 放进 **`<weaveDependencies/>`** |
> | ③ 运行插件 | 织入已有二进制 |
>
> **与 CTW 的区别**：**不需要源码**，输入是编译好的 class/jar。这正是"编译后织入"的定义（对应第一篇 ASM 改造 `.class` 的场景，只是这里由 AspectJ 插件自动完成）。

> [!warning] 易错点
> 只在 `<dependencies/>` 里声明而忘了 `<weaveDependencies/>` → **依赖被正常引入但不会被织入**，切面静默失效。

### 7. Load-Time Weaving

① **Load-Time 织入只是推迟的 Post-Compile Weaving 织入**，**直到 classloader 加载类并且在 JVM 中定义它**。
   **为了支持这个，需要一个或多个 "weaving class loaders"**；**这些可以被显式地在运行时提供，或者启用一个 weaving agent**。

#### 7.1 Enabling Load-Time Weaving

- **使用 javaagent 启用**（代码块丢失）。
- **使用 Maven 插件**（代码块丢失）。

> [!note] 补充（与第一篇 5.2 直接对应）
> ```bash
> java -javaagent:/path/aspectjweaver-1.9.22.jar -cp . YourClass
> ```
> ```xml
> <plugin>
>     <groupId>dev.aspectj</groupId>
>     <artifactId>aspectj-maven-plugin</artifactId>
>     <configuration><ajcComplianceLevel>17</ajcComplianceLevel></configuration>
> </plugin>
> ```
> **LTW 的本质**：用 **`-javaagent:aspectjweaver.jar`** 装一个 agent，它在类加载阶段做织入——与 ASM 篇的 `premain + Instrumentation` 是**同一套 JVM 机制**（`java.lang.instrument`）。

#### 7.2 Configuration Weaver

原文要点：

1. **Load-time 织入是通过 `META-INF` 下的 `aop.xml` 配置的**；**假设多个 `META-INF` 下都有该文件，那么会合并配置**；**`aop.xml` 包含两部分**（代码块丢失）。
2. **会将 `aspectj.*` 下的代码织入到 `AccountAspect` 这个 target 中**（代码块丢失）。

> [!note] 补充：`aop.xml` 的两部分
> ```xml
> <aspectj>
>     <aspects>                                     <!-- ① 声明有哪些切面 -->
>         <aspect name="com.baeldung.aspectj.AccountAspect"/>
>     </aspects>
>     <weaver options="-verbose">                   <!-- ② 声明织入范围 -->
>         <include within="com.baeldung..*"/>
>         <exclude within="com.baeldung.aspectj..*"/>
>     </weaver>
> </aspectj>
> ```
> | 部分 | 作用 |
> |---|---|
> | **`<aspects>`** | 列出要启用的**切面**（本例为 `AccountAspect`） |
> | **`<weaver>`** | 用 `<include within="...">` / `<exclude within="...">` 限定**哪些类被织入** |
>
> **合并语义**：classpath 上**多个 `aop.xml` 会被合并**（因此多个 jar 各带一份配置也能共同生效）。

### 8. Annotating Aspects

原文要点：

1. **AspectJ 5 提供注解织入**。
2. **首先创建一个自定义注解，表示是否启用一个方法**（代码块丢失）。
3. **使用注解创建一个 aspect，检查 `@Secured` 注解的属性值**（代码块丢失）。
4. **在 `META-INFO` 下定义 `aop.xml`**（代码块丢失）。
5. **测试**（代码块丢失）。

> [!warning] 原文笔误标注
> 本节写 **"META-INFO"**，应为 **`META-INF`**。保留原文写法。

> [!note] 补充：注解式切面（@AspectJ 风格）
> ```java
> @Retention(RetentionPolicy.RUNTIME)
> @Target(ElementType.METHOD)
> public @interface Secured { boolean isLocked(); }      // ① 自定义注解
>
> @Aspect                                                 // ② 用注解写切面
> public class SecuredAspect {
>     @Pointcut("@annotation(secured)")                    // 切点：标注了 @Secured 的方法
>     public void securedMethod(Secured secured) { }
>
>     @Around("securedMethod(secured)")                    // 增强：读取注解属性值再决定
>     public Object check(ProceedingJoinPoint pjp, Secured secured) throws Throwable {
>         if (secured.isLocked()) throw new SecurityException("locked");
>         return pjp.proceed();
>     }
> }
> ```
> | 要素 | 说明 |
> |---|---|
> | **AspectJ 5+** | 引入**注解风格**（`@Aspect` / `@Pointcut` / `@Before` / `@Around`），不必再写 `.aj` 文件 |
> | 自定义注解 `@Secured` | 用作**标记**，切面读取它的属性值（本例 `isLocked`）来决定行为 |
> | 配置 | 仍在 `META-INF/aop.xml` 里声明切面与织入范围 |
>
> **这就是 Spring 的 `@Aspect` 风格的来源**——Spring 借用了 AspectJ 的注解与切点表达式语法，但**织入方式仍是动态代理**（见第 4 节⑧）。

---

## 第三篇 Introduction to cglib

### 1. 概述

- **cglib（Code Generation Library）library 是一个 bytecode instrumentation**；
- **bytecode instrumentation 可以操作和生成 class 在编译阶段之后**（即在编译之后操作/生成类）。

> [!note] 核心结论
> cglib 的定位：**运行期生成并操作字节码**。它常被用作 **JDK 动态代理的补充**——因为 JDK 动态代理只能代理**接口**，而 cglib 通过**生成子类**可以代理**没有接口的类**。

### 2. Maven Dependency

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>cglib</groupId>
>     <artifactId>cglib</artifactId>
>     <version>3.3.0</version>
> </dependency>
> ```

### 3. Cglib

原文要点：

- **Class 是在运行时动态载入的**，**Cglib 使用 Java 语言的这个特性去给一个已经运行的 application 中增加新 class**。
- **测试框架 **Mockito** 也使用 cglib**，**mock 类就是一个 instrumented 类**，**该类的方法被替换为空实现**。

> [!note] 核心考点
> | 要点 | 说明 |
> |---|---|
> | **依赖 JVM 特性** | 类**在运行时动态载入** → 可以在程序运行中"造出新类"并加载 |
> | **它能做什么** | 给**已运行的应用**增加新 class |
> | **典型应用：Mockito** | **mock 类 = instrumented 类**，其方法被**替换为空实现**（这也是 mock 对象默认方法返回 null 的原因） |
>
> **对比**：Spring AOP 在没有接口时用 cglib 生成子类代理；Mockito 用 cglib/ByteBuddy 生成 mock 子类。二者都属于"运行期生成子类"的路线（对应第二篇 AOP 的"动态代理织入"）。

### 4. Implementing Proxy Using cglib

- 示例：**假设有 POJO**（`PersonService`，代码块丢失）。

#### 4.1 Returning the Same Value

原文要点：

- **通过创建一个代理可以拦截对 `sayHello()` 的调用**。
- **`Enhancer` 创建一个代理，通过使用 `setSuperclass()` 方法动态扩展 `PersonService`**。
- **`FixedValue` 只是一个回调接口，简单地从代理的方法返回一个值**，**因此调用父类方法 `sayHello(null)` 时不会为 "Hello " + null**，**因为它被 `FixedValue` 完全取代，父类的调用被忽略**。

> [!note] 核心考点
> ```java
> Enhancer enhancer = new Enhancer();
> enhancer.setSuperclass(PersonService.class);              // ① 动态扩展（继承）目标类
> enhancer.setCallback((FixedValue) () -> "Hello Tom!");    // ② 回调：一律返回固定值
> PersonService proxy = (PersonService) enhancer.create();  // ③ 创建代理实例
>
> proxy.sayHello(null);      // → "Hello Tom!"（不是 "Hello null"）
> ```
> | 要素 | 说明 |
> |---|---|
> | **`Enhancer`** | cglib 的**核心入口**：生成目标类的**子类**作为代理 |
> | **`setSuperclass(...)`** | 指定要继承（扩展）的类——**这是 cglib 能代理无接口类的关键** |
> | **`FixedValue`** | 最简单的回调接口：**不管调用哪个方法，都返回同一个值** |
> | **效果** | **父类方法被完全取代**（`super.sayHello()` 不会被调用），所以实参 `null` 根本没参与运算 |
>
> **这就是"Returning the Same Value"的含义**：所有方法调用都返回那个固定值。

> [!warning] 易错点
> 原文特意举 `sayHello(null)` 说明：**如果走了父类方法会得到 `"Hello null"**，而实际返回固定值，证明**父类调用被忽略**。
> 另外：`FixedValue` 会拦截**所有**方法（包括 `toString()`/`hashCode()`，取决于类型匹配），容易把不该改的方法也改掉。

#### 4.2 Returning Value Depending on a Method Signature

原文要点：

1. **上述方法有个缺点：不能决定哪个方法要被代理，哪个方法需要从父类（原始类）调用**。
2. **`MethodInterceptor` 会拦截所有方法调用，决定哪个调用从父类执行**。
3. **当参数类型不是 `Object`，也就是说 `toString()` 或 `hashCode()` 不会被拦截**；**只会拦截 `PersonService` 类中返回 `String` 类型的方法**。

> [!note] 核心考点：`MethodInterceptor` = 可选择的拦截
> ```java
> Enhancer enhancer = new Enhancer();
> enhancer.setSuperclass(PersonService.class);
> enhancer.setCallback((MethodInterceptor) (obj, method, args, methodProxy) -> {
>     if (method.getReturnType() == String.class                     // ① 按方法签名判断
>             && args.length > 0 && args[0].getClass() == String.class) {
>         return "Hello " + args[0] + "!";                            //    自己处理
>     }
>     return methodProxy.invokeSuper(obj, args);                      // ② 其余交给父类（原始实现）
> });
> PersonService proxy = (PersonService) enhancer.create();
> proxy.sayHello("Tom");     // → "Hello Tom!"（被拦截处理）
> ```
> | 对比 | `FixedValue`（4.1） | **`MethodInterceptor`（4.2）** |
> |---|---|---|
> | 是否替换父类调用 | **一律替换** | **可以选择**：`methodProxy.invokeSuper(obj, args)` 调原始实现 |
> | 能否按方法区分 | 不能 | **能**（按返回类型、参数类型、方法名判断） |
>
> **原文第 3 点的机制**：示例中的判断条件是"**第一个参数类型为 String（不是 Object）**"，因此 `toString()`（无参）和 `hashCode()`（无参）**不进入该分支**，不会被拦截；只有 `PersonService` 里**返回 String** 的方法被处理。
> 换句话说：**参数判定的条件同时起到了"过滤哪些方法被拦截"的作用**。

> [!warning] 易错点
> 在 `MethodInterceptor` 里用 `method.invoke(obj, args)`（反射调代理自身）会导致**无限递归**；必须调用 **`methodProxy.invokeSuper(obj, args)`**。这是 cglib 最经典的崩溃原因（`StackOverflowError`）。

### 5. Bean Creator

原文要点：

1. **`BeanGenerator` 允许动态创建 Bean**（代码块丢失）。
2. **并且自动创建属性的 setter/getter**（代码块丢失）。

> [!note] 补充
> ```java
> BeanGenerator beanGenerator = new BeanGenerator();
> beanGenerator.addProperty("name", String.class);     // 声明属性
> Object myBean = beanGenerator.create();
>
> BeanMap beanMap = BeanMap.create(myBean);
> beanMap.put("name", "Tom");                          // 动态设置
> String name = (String) beanMap.get("name");
> ```
> **作用**：运行时"凭空"造一个 JavaBean 类（含 getter/setter），常见于**动态表单/动态模型**（如框架在运行时根据配置生成 DTO）。

### 6. Creating Mixin

原文要点：

1. **`Mixin` 是一个构造器，可以将多个对象合并为一个**，**可以包含一组对象的行为，然后将其暴露为一个单独的类或接口**。
2. **为了这么做，每个对象必须是一个接口的实现**。
3. **为了将接口1和接口2的实现组合，需要创建一个接口继承它们**（代码块丢失）。
4. **通过 `Mixin.create()` 创建一个组合对象，包含 `Class1` 和 `Class2` 的行为**（代码块丢失）。

> [!note] 核心考点
> ```java
> public interface Interface1 { String first(); }
> public interface Interface2 { String second(); }
> public interface MixinInterface extends Interface1, Interface2 { }   // ① 组合接口
>
> Class1 c1 = new Class1();   // 实现 Interface1
> Class2 c2 = new Class2();   // 实现 Interface2
>
> Mixin mixin = Mixin.create(new Class[]{Interface1.class, Interface2.class, MixinInterface.class},
>                            new Object[]{c1, c2});                    // ② 合并
> MixinInterface m = (MixinInterface) mixin;
> m.first();    // → 走 Class1 的实现
> m.second();   // → 走 Class2 的实现
> ```
> | 前提 | 说明 |
> |---|---|
> | **每个被合并的对象必须实现某个接口** | 只有接口方法才能被"路由" |
> | **需要创建一个继承这些接口的组合接口** | 作为对外暴露的**单一类型** |
> | **`Mixin.create(接口数组, 实现对象数组)`** | 生成组合对象 |
>
> **价值**：用组合替代继承——把多个实现的行为合并到一个对象上对外暴露（类似"多重继承"的效果）。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **ASM 篇**
> 1. ASM 能做什么？（增加方法、变量、改变现有方法行为）
> 2. 两种 API 分别是什么？各自的类比是什么？
> 3. Event-based API 基于什么设计模式？必须注意什么？
> 4. Tree-based API 的入口类是什么？它建立在什么之上？
> 5. 改造一个 class 的四个标准步骤是什么？
> 6. 为什么 `visitField` 里必须调用父类方法？不调用会怎样？
> 7. 为什么要在 `visitEnd()` 里添加字段？
> 8. 用到的类必须来自哪个包？
> 9. `ClassWriter` 与 `ClassReader` 的共同点是什么？
> 10. 修改方法可见性时访问标志如何组合？示例改的是哪个方法？
> 11. 给类加接口要在哪个回调里做？接口名写成什么形式？
> 12. 使用改造后的 class 最常见的方式是什么？
> 13. Java Instrumentation 方案的三步是什么？agent jar 的 manifest 里写什么？
>
> **AspectJ 篇**
> 14. 三种织入方式分别是什么？各自时机？
> 15. 运行 AspectJ 程序需要哪两个 jar？各自作用？
> 16. JoinPoint 由哪两个信息确定？为什么切点不等于连接点？
> 17. "切点相当于查询条件"这个类比中，什么是记录？
> 18. Advice 包含哪两类信息？
> 19. 什么是引介（Introduction）？它对应 ASM 里的什么操作？
> 20. AOP 的三种织入方式中，Spring 用哪一种？
> 21. Aspect 由什么组成？
> 22. CTW 的前提条件是什么？用什么编译器？
> 23. PCW 的配置中，目标 jar 要放进哪两个配置项？
> 24. LTW 的启用方式是什么？配置文件叫什么？有哪两部分？
> 25. 多个 `aop.xml` 会怎样？
> 26. 注解式切面从哪个版本引入？示例自定义注解叫什么？
>
> **cglib 篇**
> 27. cglib 是什么？它和 JDK 动态代理在适用对象上的区别？
> 28. Mockito 与 cglib 的关系是什么？
> 29. `Enhancer` 的 `setSuperclass()` 作用是什么？
> 30. `FixedValue` 与 `MethodInterceptor` 的区别？
> 31. 在 `MethodInterceptor` 里调用原始实现应该用什么？用 `method.invoke(obj,...)` 会怎样？
> 32. 为什么不拦截 `toString()` / `hashCode()`？
> 33. `BeanGenerator` 能做什么？
> 34. `Mixin` 的两个前提与创建方法分别是什么？

## 相关笔记

- [[ASM]]
- **AspectJ**
- **cglib**
- **AOP**
- **字节码**
- **Java Instrumentation**
- **访问者模式**
- **Mockito**
- **Spring AOP**
- **动态代理**
- **Lombok**
- **类加载机制**
