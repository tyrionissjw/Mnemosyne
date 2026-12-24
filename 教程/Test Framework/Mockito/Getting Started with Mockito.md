---
title: "Getting Started with Mockito"
source: "cd917e61fc45fe41.txt"
author: ""
tags:
  - Java/单元测试
  - Mockito
  - 测试框架
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 513
---

# Getting Started with Mockito

> [!abstract] 全文主线
> 语料实际合并了 **两篇** Mockito 入门文：
> **《Getting Started with Mockito @Mock, @Spy, @Captor and @InjectMocks》**——讲四个注解怎么启用与怎么用：`2. Enable Mockito Annotations` → `3. @Mock` → `4. @Spy` → `5. @Captor` → `6. @InjectMocks`；
> **《Mockito Verify Cookbook》**——讲 `verify` 的食谱式用法：`1. mock 一个自定义对象` → `2. The Cookbook`。
> 一句话记忆：**`@Mock` 造假对象，`@Spy` 包真对象，`@Captor` 抓参数，`@InjectMocks` 把假的塞进真的里。**

> [!info] 原文结构说明
> 语料为大纲式抽取，**保留了全部小节编号但丢失了示例代码**。
> 本笔记对每一节补出**该标题下标准、可运行的最小示例**（用 `> [!note] 补充` 标注），并把原文明确写出的结论原样保留。

**目录**

| 篇 / 编号 | 主题 | 一句话 |
|---|---|---|
| 一 / 2 | Enable Mockito Annotations | 三种启用方式：`MockitoJUnitRunner`、`MockitoAnnotations.openMocks()`、`MockitoExtension` |
| 一 / 3 | `@Mock` | 创建并注入 mocked 实例；等价编程式 `Mockito.mock()` |
| 一 / 4 | `@Spy` | 用在**已存在的实例**上，默认走真实方法 |
| 一 / 5 | `@Captor` | 构建 `ArgumentCaptor`，验证时**捕获并断言方法参数** |
| 一 / 6 | `@InjectMocks` | 把 `@Mock`/`@Spy` 注入到被测对象中 |
| 二 / 1 | mock 一个自定义对象 | Verify Cookbook 的准备工作 |
| 二 / 2 | The Cookbook | `verify` 的各种用法清单 |
| 补充 A | 核心 API 速查 | `when/thenReturn/verify/times` 等 |
| 补充 B | @Mock vs @Spy 对比 | 行为差异全表 |
| 补充 C | 常见坑 | final 类、静态方法、NPE |

---

## 第一篇 Getting Started with Mockito @Mock, @Spy, @Captor and @InjectMocks

> [!tip] 本篇定位
> Mockito 的**四个入门注解**就是全部：先启用（2），再造对象（3、4），再抓参数（5），最后装配（6）。顺序不能颠倒——**不启用，注解全不生效**。

### 2 Enable Mockito Annotations

> [!note] 原文要点（原样保留）
> **启用 Mockito**；**另一种编程时启用**（即除声明式外，还有编程式启用方式）。

**三种启用方式**（原文提到两类，此处补全为三条常用路径）：

| 方式 | 写法 | 适用 | 说明 |
|---|---|---|---|
| ① JUnit 4 Runner | `@RunWith(MockitoJUnitRunner.class)` | JUnit 4 | 类上加注解，最简单；**每个测试后自动校验未使用的 stub** |
| ② **编程式**（原文"另一种编程时启用"） | `MockitoAnnotations.openMocks(this)` | 任意（含 TestNG、main 方法） | 通常写在 `@BeforeEach` / `@Before` 里 |
| ③ JUnit 5 扩展 | `@ExtendWith(MockitoExtension.class)` | JUnit 5 | 现代推荐；需 `mockito-junit-jupiter` 依赖 |

```java
// ① JUnit 4
@RunWith(MockitoJUnitRunner.class)
public class MyDictionaryTest { /* @Mock / @Spy / @InjectMocks 字段 */ }
```

```java
// ② 编程式启用（原文所说的"另一种编程时启用"）
public class MyDictionaryTest {
    @Mock Map<String, String> wordMap;

    @BeforeEach
    void init() {
        MockitoAnnotations.openMocks(this);   // 扫描本类的 Mockito 注解并初始化
    }
}
```

```java
// ③ JUnit 5
@ExtendWith(MockitoExtension.class)
public class MyDictionaryTest { /* ... */ }
```

> [!note] 补充：Maven 依赖
> ```xml
> <dependency>
>     <groupId>org.mockito</groupId>
>     <artifactId>mockito-core</artifactId>
>     <version>5.12.0</version>
>     <scope>test</scope>
> </dependency>
> <!-- JUnit 5 扩展（用方式③时需要） -->
> <dependency>
>     <groupId>org.mockito</groupId>
>     <artifactId>mockito-junit-jupiter</artifactId>
>     <version>5.12.0</version>
>     <scope>test</scope>
> </dependency>
> ```

> [!warning] 易错点（第一号坑）
> **忘记启用 → 所有 `@Mock` 字段都是 `null` → 使用处抛 `NullPointerException`。**
> 症状：测试报 NPE 且堆栈指向被测对象的依赖字段。
> 二号的坑（旧版）：`MockitoAnnotations.initMocks(this)` 在 Mockito 3+ 已**废弃**，改用 **`openMocks(this)`**，且它返回 `AutoCloseable`，建议 `try-with-resources` 或配合 `@AfterEach` 关闭以释放资源。

> [!question] 自测
> 1. 三种启用 Mockito 注解的方式分别是什么？各自适用哪个 JUnit 版本？
> 2. `openMocks()` 通常放在哪个生命周期方法里？为什么不能放在测试方法里？

---

### 3 @Mock Annotation

> [!note] 原文要点（原样保留）
> **`@Mock` 用于创建和注入 mocked 实例**；**编程式 Mock**（即不用注解时的等价写法）。

| 维度 | 说明 |
|---|---|
| 作用 | **创建（create）并注入（inject）一个 mocked 实例** |
| 修饰位置 | 字段（最常用）、参数 |
| 编程式等价 | `Mockito.mock(Class<T>)` |
| 默认行为 | 所有方法返回**默认值**（对象 → `null`，数值 → `0`/`0.0`，布尔 → `false`），**不执行真实逻辑** |

```java
@ExtendWith(MockitoExtension.class)
public class MyDictionaryTest {

    @Mock                                  // 注解式
    Map<String, String> wordMap;

    @Test
    void whenUseMockAnnotation_thenObjectIsCreated() {
        // 编程式等价：Map<String,String> wordMap = Mockito.mock(Map.class);
        Mockito.when(wordMap.get("aWord")).thenReturn("aMeaning");

        assertEquals("aMeaning", wordMap.get("aWord"));
        assertNull(wordMap.get("unknown"));      // 未被 stub → 默认值 null
    }
}
```

**编程式 vs 注解式对照**：

| 写法 | 代码 | 优劣 |
|---|---|---|
| 注解式 | `@Mock Map<String,String> wordMap;` | 简洁；需启用 Mockito |
| 编程式 | `Map<String,String> wordMap = Mockito.mock(Map.class);` | 不依赖启用；可传 `MockSettings` 定制 |

```java
// 编程式的高级用法（补充）
List mockedList = Mockito.mock(
        List.class,
        Mockito.withSettings().name("myList").verboseLogging()
);
```

> [!warning] 易错点
> ① `@Mock` 修饰**字段**时，字段**不能是 `final`**，否则注入失败。
> ② 被 mock 的方法若返回 `void`，默认**什么都不做**（不报错）。
> ③ 对 **final 类 / final 方法 / 静态方法**的 mock，旧版 Mockito 不支持（需 `mockito-inline` 或 Mockito 5 的 inline mock maker）。

---

### 4 @Spy Annotation

> [!note] 原文要点（原样保留）
> **`@Spy` 用于已经存在的实例上**；**编程式**（等价写法）；**上面的例子包含两点**。

| 维度 | `@Spy` | `@Mock` |
|---|---|---|
| 对象来源 | **已经存在的实例**（自己 new 出来的） | 全新伪造的空壳 |
| 未 stub 的方法 | **调用真实方法**（real method） | 返回默认值（什么都不做） |
| 典型用途 | 只想**部分打桩**，其余保留真实行为 | 完全隔离被测对象的依赖 |

```java
@ExtendWith(MockitoExtension.class)
public class MyDictionaryTest {

    @Spy                                          // 注解式：包住一个真实实例
    List<String> spyList = new ArrayList<>();

    @Test
    void whenUseSpyAnnotation_thenSpyIsInjected() {
        spyList.add("one");                        // ✅ 走真实的 ArrayList.add
        spyList.add("two");

        Mockito.verify(spyList).add("one");        // ✅ 可验证真实调用
        Mockito.verify(spyList).add("two");
        assertEquals(2, spyList.size());           // ✅ 真实状态被改变

        Mockito.doReturn(100).when(spyList).size(); // 打桩覆盖
        assertEquals(100, spyList.size());          // 返回桩值而非真实值 2
    }
}
```

```java
// 编程式等价（原文所说的"编程式"）
List<String> spyList = Mockito.spy(new ArrayList<>());
```

> [!note] 核心考点：原文说"上面的例子包含两点"
> 该示例要说明的两个要点（还原）：
> 1. **`@Spy` 会保留真实行为**——`spyList.add("one")` 真的把元素放进 list，`size()` 真的会变；
> 2. **`@Spy` 依然可以 `verify` 与打桩**——既能验证真实方法被调用，也能用 `doReturn().when()` 覆盖返回值。

> [!warning] 易错点（`@Spy` 的第一号陷阱）
> **对 spy 打桩必须用 `doReturn(...).when(spy).method()`，不要用 `when(spy.method()).thenReturn(...)`。**
> 因为 `when(spy.get(0))` 会**先真实执行一次** `get(0)`——若 list 为空会直接抛 `IndexOutOfBoundsException`。
> ```java
> // ❌ 危险：会真实调用一次 get(0)
> Mockito.when(spyList.get(0)).thenReturn("foo");
> // ✅ 正确：doReturn 家族不会真实执行
> Mockito.doReturn("foo").when(spyList).get(0);
> ```

> [!warning] 易错点 2
> `@Spy` 修饰字段时若**不赋初值**，Mockito 会尝试用**无参构造**帮你造一个——类没有无参构造就报错。稳妥做法是**显式 new 出来**（原文强调"用于已经存在的实例上"）。

---

### 5 @Captor Annotation

> [!note] 原文要点（原样保留）
> **`@Captor` 用来构建 `ArgumentCaptor` 对象。然后便可在验证时对方法的参数进行捕获，最后验证捕获的参数值。如果方法有多个参数都要捕获验证，那就需要创建多个 `ArgumentCaptor` 对象处理。**；**编程式**（等价写法）。

**使用三步**：

1. 用 `@Captor` 声明一个 `ArgumentCaptor<T>` 字段（泛型 = 要捕获的参数类型）。
2. 在 `verify(...)` 中用 `captor.capture()` 代替具体参数。
3. 用 `captor.getValue()`（单个值）或 `captor.getAllValues()`（多次调用）断言。

```java
@ExtendWith(MockitoExtension.class)
public class MyDictionaryTest {

    @Mock List<String> mockedList;

    @Captor                                   // ① 声明捕获器
    ArgumentCaptor<String> captor;

    @Test
    void whenUseCaptorAnnotation_thenCaptureArgument() {
        mockedList.add("one");

        Mockito.verify(mockedList).add(captor.capture());   // ② 捕获
        assertEquals("one", captor.getValue());             // ③ 断言
    }
}
```

**多参数怎么办**（原文明确规定）：

```java
@Captor ArgumentCaptor<String> keyCaptor;
@Captor ArgumentCaptor<String> valueCaptor;

// 一次调用有多个参数都要捕获 → 需要多个 ArgumentCaptor，一一对应
verify(map).put(keyCaptor.capture(), valueCaptor.capture());
assertEquals("k", keyCaptor.getValue());
assertEquals("v", valueCaptor.getValue());
```

```java
// 编程式等价（原文所说的"编程式"）
ArgumentCaptor<String> captor = ArgumentCaptor.forClass(String.class);
```

| API | 用途 |
|---|---|
| `captor.capture()` | 放在 `verify` 的参数位，作为**参数匹配器** |
| `captor.getValue()` | 取**最后一次**捕获到的值（多次调用时取最后一个） |
| `captor.getAllValues()` | 取**所有**捕获值的 `List`，用于验证多次调用 |

> [!warning] 易错点
> ① **捕获器数量必须与被捕获的参数一一对应**，一个 `ArgumentCaptor` **不能**同时捕获两个参数（原文明确："需要创建多个 `ArgumentCaptor` 对象处理"）。
> ② 用了 `capture()` 之后，该次 `verify` 的**其他参数不能再用普通值**（要么全用匹配器，要么用 `eq()` 包起来）——Mockito 的匹配器一致性规则。
> ③ `@Captor` 同样**需要启用 Mockito** 才生效。

---

### 6 @InjectMocks Annotation

> [!note] 原文要点（原样保留）
> **`@InjectMocks` 用于注入 `@Mock` 注解的对象到它修饰的对象中**，如下例子中，**`wordMap` 被注入到 `MyDictionary` 中**；**最佳实践**。

```java
@ExtendWith(MockitoExtension.class)
public class MyDictionaryTest {

    @Mock
    Map<String, String> wordMap;      // 假的依赖

    @InjectMocks
    MyDictionary myDictionary;        // 真的被测对象；wordMap 会被注入进去

    @Test
    void whenUseInjectMocksAnnotation_thenDependencyIsInjected() {
        Mockito.when(wordMap.get("aWord")).thenReturn("aMeaning");

        assertEquals("aMeaning", myDictionary.getMeaning("aWord"));
    }
}

class MyDictionary {
    private final Map<String, String> wordMap;   // 需要被注入的字段
    public MyDictionary(Map<String, String> wordMap) { this.wordMap = wordMap; }
    public String getMeaning(String word) { return wordMap.get(word); }
}
```

**注入的三种方式（按 Mockito 尝试顺序）**：

| 顺序 | 方式 | 条件 |
|---|---|---|
| 1 | **构造器注入**（constructor injection） | 存在非无参构造；**优先选择参数最多**的那个 |
| 2 | **Setter 注入**（property setter） | 无合适构造器时，找 setter 方法 |
| 3 | **字段注入**（field injection） | 上面都不行时，直接反射写字段（可写 `private`） |

> [!note] 核心考点：匹配规则
> 注入时按 **类型（type）** 匹配；同类型多个候选时再按 **字段名 / 参数名** 匹配。
> 名称对不上时**可能注入 null** 而不报错——这是 `@InjectMocks` 最难排查的失败模式。

> [!warning] 易错点
> ① `@InjectMocks` 修饰的对象是**真实对象**（不是 mock），它的方法会**真实执行**，只是依赖被换成了假的。
> ② 构造器注入**不会被 Mockito 报告失败**——如果构造器抛异常或注入了 `null`，测试会以 NPE 的形式暴露，而非"注入失败"提示。
> ③ 不要对 `@InjectMocks` 的对象再 `verify` 它的依赖注入过程，那是 Mockito 内部行为。

> [!tip] 最佳实践（原文明示有"最佳实践"一节，此处还原要点）
> 1. **优先构造器注入**：让依赖显式不可变，避免 Mockito 猜错字段。
> 2. **不要为了用 `@InjectMocks` 而放宽可见性**（把 `private` 改成 `public`/包级）——应改用构造器。
> 3. **一个测试类里 `@InjectMocks` 通常只用一次**（只有一个被测对象）。
> 4. 若注入失败，改用**手工构造**被测对象（`new MyDictionary(wordMap)`），比调试 Mockito 注入规则更省时间。
> 5. 配合 `@Spy` 时，Mockito 会把 spy 也当作注入候选一起注入。

> [!question] 自测
> 1. 四个注解各自的作用，一句话说清。
> 2. `@Mock` 与 `@Spy` 在未打桩方法上的行为差异？
> 3. 给 spy 打桩为什么要用 `doReturn`？
> 4. 一个方法有 3 个参数都要捕获，需要几个 `ArgumentCaptor`？
> 5. `@InjectMocks` 的三种注入方式及优先级？

---

## 第二篇 Mockito Verify Cookbook

> [!tip] 本篇定位
> `verify` 是 Mockito 里**验证"有没有被调用、调用了几次、用什么参数调用"**的那一半（另一半是 `when(...).thenReturn(...)` 的打桩）。
> Cookbook = 按场景罗列用法清单，适合当速查表复习。

### 1 mock 一个自定义对象

> [!note] 原文要点
> Cookbook 的**准备工作**：先 mock 一个**自定义（custom）对象**，后续所有 `verify` 示例都基于它。

```java
// 被 mock 的自定义类型（补充示例）
public class MyDictionary {
    private final Map<String, String> wordMap;
    public MyDictionary(Map<String, String> wordMap) { this.wordMap = wordMap; }
    public void add(String word, String meaning) { wordMap.put(word, meaning); }
    public String getMeaning(String word) { return wordMap.get(word); }
    public int size() { return wordMap.size(); }
}
```

```java
// mock 一个自定义对象
MyDictionary dictMock = Mockito.mock(MyDictionary.class);
// 或注解式：@Mock MyDictionary dictMock;
```

| 要点 | 说明 |
|---|---|
| 为什么强调"自定义对象" | mock 不限于接口，**普通 POJO / 具体类也能 mock**（Mockito 会生成子类代理） |
| 与 mock `Map` 的差别 | 自定义类有自己的业务方法，便于演示 `verify` 各种匹配器 |
| 限制 | 被 mock 的**类不能是 `final`**，被验证的**方法不能是 `final`**（否则无法代理） |

> [!warning] 易错点
> mock 自定义类时，其**构造器不会被执行**，字段也不会被初始化——所有方法默认返回"零值"。这与 `@Spy` 包真实实例形成鲜明对比。

---

### 2 The Cookbook

> [!note] 补充
> 原文仅保留 `2. The Cookbook` 标题，**具体条目在抽取中丢失**。以下按 Mockito `verify` 的标准用法补全为速查表（Cookbook 形态），每条都是可独立复习的考点。

**C.1 基本验证**

| 写法 | 含义 |
|---|---|
| `verify(mock).method(args)` | 该方法用**这些参数**被调用过 **1 次**（`times(1)` 的简写） |
| `verify(mock, times(n)).method()` | 恰好被调用 **n 次** |
| `verify(mock, never()).method()` | **从未**被调用（等价于 `times(0)`） |
| `verify(mock, atLeastOnce()).method()` | 至少 1 次 |
| `verify(mock, atLeast(n)).method()` | 至少 n 次 |
| `verify(mock, atMost(n)).method()` | 至多 n 次 |
| `verify(mock, only()).method()` | 该 mock 上**只**发生过这一次调用 |
| `verifyNoInteractions(mock)` | 该 mock **完全没有被交互过** |
| `verifyNoMoreInteractions(mock)` | 除已验证过的调用外，**没有别的交互** |

```java
verify(dictMock).add("key", "value");            // 1 次
verify(dictMock, times(2)).getMeaning("a");      // 恰好 2 次
verify(dictMock, never()).size();                // 从未调用
verifyNoMoreInteractions(dictMock);              // 收尾断言：没有多余交互
```

**C.2 参数匹配器（Argument Matchers）**

| 匹配器 | 含义 |
|---|---|
| `any()` / `anyString()` / `anyInt()` / `anyList()` | 任意值（按类型） |
| `eq("x")` | 等于 "x" |
| `isNull()` / `notNull()` | 空 / 非空 |
| `startsWith("a")` / `endsWith("z")` / `contains("b")` | 字符串前缀/后缀/包含 |
| `argThat(lambda)` | 自定义谓词 |
| `same(obj)` / `isA(Class)` | 同一引用 / 类型判断 |

```java
verify(dictMock).add(anyString(), startsWith("mean"));
verify(dictMock).add(eq("key"), argThat(s -> s.length() > 3));
```

> [!warning] 易错点：匹配器一致性
> 一次 `verify` 调用中，**要么全部参数都用匹配器，要么全部用具体值**；混用（如 `add("key", anyString())`）会抛 `InvalidUseOfMatchersException`。
> 解决办法：把具体值用 `eq("key")` 包起来。

**C.3 调用顺序与超时**

| 写法 | 含义 |
|---|---|
| `InOrder inOrder = inOrder(mockA, mockB); inOrder.verify(a).m1(); inOrder.verify(b).m2();` | 验证**调用顺序** |
| `verify(mock, timeout(1000)).method()` | 1 秒内被调用过（异步场景） |
| `verify(mock, timeout(1000).times(2)).method()` | 1 秒内被调用 2 次 |
| `verify(mock, after(500).never()).method()` | 0.5 秒后仍未被调用 |

**C.4 捕获参数（与 `@Captor` 呼应）**

```java
ArgumentCaptor<String> captor = ArgumentCaptor.forClass(String.class);
verify(dictMock).add(captor.capture(), anyString());
assertEquals("expectedKey", captor.getValue());
```

**C.5 验证 void 方法抛异常**

```java
doThrow(new RuntimeException()).when(dictMock).add("bad", "value");
assertThrows(RuntimeException.class, () -> dictMock.add("bad", "value"));
```

> [!note] 核心结论
> `verify` 家族回答三个问题：**调用了没有**（`never` / `verifyNoInteractions`）、**调了几次**（`times` / `atLeast` / `atMost`）、**用什么参数调的**（匹配器 / `ArgumentCaptor`）。
> 一张 Cookbook 表就能覆盖 90% 的日常断言需求。

> [!question] 自测
> 1. `verify(mock).m()` 隐含的次数是多少？
> 2. 想断言"除了已验证的调用外没有其他交互"，用什么？
> 3. `anyString()` 和具体值 `"abc"` 能混用吗？

---

### 补充 A 核心 API 速查

> [!note] 补充
> 语料未给出完整 API 表，此处为结构化补全。

| API | 类别 | 作用 |
|---|---|---|
| `Mockito.mock(Class)` | 创建 | 造 mock 对象 |
| `Mockito.spy(obj)` | 创建 | 包真实对象 |
| `when(x).thenReturn(y)` | 打桩 | 设定返回值 |
| `when(x).thenThrow(e)` | 打桩 | 设定抛异常 |
| `when(x).thenAnswer(inv -> ...)` | 打桩 | 按入参动态计算返回值 |
| `doReturn(y).when(x).m()` | 打桩 | **spy / void 方法**专用 |
| `doThrow(e).when(x).m()` | 打桩 | void 方法抛异常 |
| `doNothing().when(x).m()` | 打桩 | void 方法显式什么都不做 |
| `verify(x).m()` | 验证 | 见 Cookbook |
| `ArgumentCaptor.forClass(T)` | 验证 | 参数捕获 |
| `MockitoAnnotations.openMocks(this)` | 启用 | 编程式初始化注解 |
| `@ExtendWith(MockitoExtension.class)` | 启用 | JUnit 5 |
| `Mockito.reset(mock)` | 其他 | 重置（**不推荐，破坏测试隔离**） |
| `Mockito.lenient()` | 其他 | 放宽严格 stubs 检查 |

---

### 补充 B @Mock vs @Spy 对比总表

> [!note] 补充
> 汇总第 3、4 节，便于横向记忆。

| 对比项 | `@Mock` | `@Spy` |
|---|---|---|
| 对象来源 | 新建的空壳 | **已存在的实例** |
| 是否执行真实代码 | ❌ 全部不执行 | ✅ 默认执行真实方法 |
| 未 stub 的返回值 | 零值（`null` / `0` / `false`） | 真实返回值 |
| 推荐打桩方式 | `when(...).thenReturn(...)` | **`doReturn(...).when(...)`** |
| 字段需要 new 吗 | 不需要 | **需要**（或有无参构造） |
| 典型用途 | 完全隔离外部依赖 | 只覆盖个别方法，保留其余真实行为 |
| 能否 `verify` | ✅ | ✅ |

---

### 补充 C 常见坑汇总

> [!note] 补充
> 语料未涉及，为复习用补全。

| 症状 | 原因 | 对策 |
|---|---|---|
| `@Mock` 字段为 `null` | 未启用 Mockito | 加 `@ExtendWith(MockitoExtension.class)` 或 `openMocks(this)` |
| spy 打桩时抛真实异常 | 用了 `when(spy.m())`，会真实执行 | 改用 `doReturn().when()` |
| `InvalidUseOfMatchersException` | 匹配器与普通值混用 | 全部用匹配器，具体值包 `eq()` |
| mock final 类失败 | 旧版不支持 | 用 `mockito-inline` 或 Mockito 5 |
| `UnnecessaryStubbingException` | `MockitoJUnitRunner` 严格模式：stub 了没用到 | 删除多余 stub，或用 `lenient()` |
| 构造器注入后依赖仍为 `null` | 类型/名称匹配失败 | 手工 new 被测对象 |
| `verify` 计数不对 | 上游代码重复调用 | 用 `atLeastOnce()` 或先打印 `Mockito.mockingDetails(mock).getInvocations()` |

> [!info] 记忆锚点
> 建议自己画一张"四注解协作图"：
> `@Mock 依赖A`、`@Mock 依赖B` → `@InjectMocks 被测对象`（构造器注入） → 调被测方法 → `verify(依赖A).m()` / `captor.capture()`。
> 核心结论：**Mockito 的价值不在"造假"，而在"验证交互"——`when` 决定被测代码看到什么，`verify` 断言被测代码做了什么。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 启用 Mockito 注解的三种方式分别是什么？
> 2. `@Mock` 的作用是什么？编程式等价写法？
> 3. `@Spy` 与 `@Mock` 最本质的区别是什么？
> 4. 为什么给 spy 打桩必须用 `doReturn`？
> 5. `@Captor` 是干什么的？三个使用步骤？
> 6. 方法有三个参数都要捕获，需要几个 `ArgumentCaptor`？
> 7. `captor.getValue()` 与 `getAllValues()` 的区别？
> 8. `@InjectMocks` 注入的三种方式及优先级？
> 9. `@InjectMocks` 修饰的对象是 mock 还是真实对象？
> 10. 注入失败时 Mockito 会明确报错吗？如何排查？
> 11. `verify(mock).m()` 默认隐含多少次调用？
> 12. 断言"从未调用"和"没有多余交互"分别用什么？
> 13. 匹配器与普通值混用会抛什么异常？
> 14. 验证调用顺序用什么 API？
> 15. mock final 类失败该怎么处理？
> 16. `MockitoAnnotations.initMocks()` 在新版中的替代方法是什么？

## 相关笔记

- **Mockito**
- [[单元测试]]
- **JUnit**
- **测试替身**
- [[依赖注入]]
- **参数捕获**
- **行为验证**
- **Java反射**
- **动态代理**
- [[TDD]]

