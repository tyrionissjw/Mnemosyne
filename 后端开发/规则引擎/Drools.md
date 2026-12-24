---
title: Drools
source: "b06485106b8de6f5.txt"
author: ""
tags:
  - 后端开发
  - 规则引擎
  - Drools
  - DRL
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 36279
---

# Drools

> [!abstract] 全文主线
> Drools 5 风格流程是“`KnowledgeBuilder` 编译资源 → `KnowledgePackage` 装入 `KnowledgeBase` → Session 插入 Fact/设置 Global → 匹配 LHS → Agenda 冲突消解 → 执行 RHS → `dispose()`”。DRL 通过 pattern、约束、操作符和属性描述决策，`insert/update/retract/modify` 会改变 Working Memory 并重新触发匹配。

> [!warning] API 版本边界
> 语料以 Drools 5 的 `KnowledgeBuilder/KnowledgeBase/StatefulKnowledgeSession` 为主，却混入 `org.kie.api.*` 名称。现代 KIE API 的类名和包结构已有变化；本文忠实保留原流程，实际项目必须按依赖版本选择一套一致 API。

---

## 第1章 规则引擎基础（节选）

### 1.3 规则的编译与运行

API 分三层：规则编译、规则收集、规则执行。

```text
.drl/.dslr/.xls/Reader/URL/byte[]
  → KnowledgeBuilder.add(resource, ResourceType)
  → hasErrors()/getErrors()
  → Collection<KnowledgePackage>
  → KnowledgeBase.addKnowledgePackages()
  → Stateful/StatelessKnowledgeSession
  → setGlobal()/insert()/execute()/fireAllRules()
```

#### 1.3.1 KnowledgeBuilder

```java
KnowledgeBuilder builder =
    KnowledgeBuilderFactory.newKnowledgeBuilder();
builder.add(
    ResourceFactory.newClassPathResource(
        "Sample.drl", KnowledgeBuilderTest.class),
    ResourceType.DRL);

if (builder.hasErrors()) {
    for (KnowledgeBuilderError e : builder.getErrors()) {
        System.out.println(e);
    }
    throw new IllegalStateException("规则编译失败");
}
Collection<KnowledgePackage> packages =
    builder.getKnowledgePackages();
```

- 负责收集并编译规则资源，产出 `KnowledgePackage`。
- `ResourceType` 指定 DRL、DSLR、XLS、规则流等资源类型。
- `ResourceFactory` 可从 classpath、URL、File、ByteArray、Reader 和二进制资源加载。
- 必须先检查 `hasErrors()`，否则错误会延迟到后续使用时暴露。

#### 1.3.2 KnowledgeBase

KnowledgeBase 保存 rule、rule flow、function、type model 等已编译定义，不存业务 Fact。编译成本高，应复用 KnowledgePackage/KnowledgeBase。

```java
KieBaseConfiguration conf =
    KnowledgeBaseFactory.newKnowledgeBaseConfiguration();
conf.setProperty("org.drools.sequential", "true");
// 等价意图：conf.setOption(SequentialOption.YES)
KnowledgeBase base = KnowledgeBaseFactory.newKnowledgeBase(conf);
base.addKnowledgePackages(packages);
```

默认配置来自 `drools-core-5.0.1.jar` 中的 `META-INF/drools.default.rulebase.conf`；也可通过 Properties 和 ClassLoader 数组覆盖。

> [!warning] 配置表述需核验
> 原文称 sequential=true 是默认选项，同时示例又显式把属性改为 true，语义可疑；且 `KieBaseConfiguration` 与 `KnowledgeBaseFactory` 混用不同年代命名。运行行为应以实际 Drools 版本配置为准。

#### 1.3.3 StatefulKnowledgeSession

Stateful Session 跨多次规则触发保留 Working Memory 状态，适合反复插入、更新事实并继续推理：

```java
StatefulKnowledgeSession session =
    base.newStatefulKnowledgeSession();
try {
    session.setGlobal("globalTest", new Object());
    FactHandle handle = session.insert(new Object());
    session.fireAllRules();
} finally {
    session.dispose();
}
```

- Fact 是插入的业务 POJO，通过 getter/setter 暴露属性。
- Global 用 `setGlobal(name,obj)`，适合作为输入常量、输出收集器、日志/服务入口。
- Stateful Session 用完必须 `dispose()`，否则 Working Memory 与监听器继续占用内存。

批量 Command：

```java
List<Command> commands = new ArrayList<>();
commands.add(CommandFactory.newSetGlobal(
    "service", new CustomerService()));
commands.add(CommandFactory.newInsert(new Account()));
commands.add(CommandFactory.newInsert(new Customer()));
session.execute(CommandFactory.newBatchExecution(commands));
```

> [!warning] 原示例批量插入歧义
> 原文把 `List<Object> facts` 直接传给 `newInsert(facts)`，这会把 List 本身作为一个 Fact，而不是逐元素插入。若要多 Fact，应创建多个 insert Command，或使用版本提供的批量元素命令。

#### 1.3.4 StatelessKnowledgeSession

Stateless Session 是一次性执行包装：`execute()` 内部完成插入、`fireAllRules()` 与资源处置，不允许像 Stateful 那样多次 insert/fire。

```java
StatelessKnowledgeSession session =
    base.newStatelessKnowledgeSession();
List<Object> facts = Arrays.asList(new Account(), new Customer());
session.execute(facts); // 原文说明：逐元素作为 Fact 插入
```

若要把 List 本身作为**单个 Fact**：

```java
session.execute(CommandFactory.newInsert(facts));
```

同时设置 Global 与多个命令：`newSetGlobal(...)` + `newInsert(...)` → `newBatchExecution(commands)`。

| 维度 | Stateful | Stateless |
|---|---|---|
| 状态跨调用保留 | 是 | 否，一次 execute |
| 插入/触发 | `insert()` + `fireAllRules()` | `execute()` |
| 手动释放 | 必须 `dispose()` | 包装器负责 |
| 适用 | 连续推理、事实增量变化 | 独立请求、同规则一次处理 |

### 1.4 Fact 对象

JavaBean 插入 Working Memory 后成为 Fact；引擎保存的是原对象引用，不是 clone，所以 RHS 修改会影响应用持有的同一对象。

```java
FactHandle handle = session.insert(customer);
customer.setAge(30);
session.update(handle, customer);
session.delete(handle); // 旧 API 常写 retract
```

`insert()` 返回 `FactHandle`，用于唯一标识 Working Memory 中的事实并执行更新/删除。

> [!warning] 原文类型名错误
> 语料写 `FactHandler`，正确概念是 `FactHandle`。

---

## 第2章 DRL 规则语言

### 2.1 规则文件

标准 `.drl` 可包含：

```text
package
imports
globals
functions
type declarations
queries
rules
```

#### package

package 必须声明且位于文件开头。它只做逻辑分组，不要求 `.drl` 物理目录与包名一致；同 package 的函数等定义可被规则按其可见性使用。

#### imports

语义类似 Java import；`java.lang` 和规则 package 下的 Java 类型可省略导入。

#### globals

```drl
import com.mycompany.services.AccountService;
global AccountService accountService;
```

Java 端名称必须完全一致：

```java
session.setGlobal("accountService", accountService);
```

RHS 可调用：

```drl
accountService.saveAccount($account);
```

> [!warning] Global 不会自动触发匹配
> 原文称 LHS 使用 global 时应改用 insert；更准确地说，global 可在条件表达式中读取，但修改 global 不会像 Fact 的 insert/update 那样通知引擎重评。需要响应其变化时应把数据建模为 Fact。

#### functions

```drl
function double calculateSquare(double value) {
    return value * value;
}
```

可在 RHS 调 `calculateSquare(23)`，也可在约束表达式中使用 `Rectangle(area == calculateSquare(a))`。

#### type declare

```drl
import java.math.BigDecimal;

declare Person
    number    : Long       @key
    name      : String     @key
    salary    : BigDecimal
    isStudent : boolean
end
```

`@key` 字段参与生成类型的 `equals()/hashCode()`；原文称无 `@key` 时使用全部字段。

```drl
rule "typeDeclarations"
when
    not Person(name == "John", isStudent == true)
then
    Person p = new Person();
    p.setName("John");
    p.setIsStudent(true);
    insert(p);
end
```

> [!warning] 原文语法错误
> 原文写 `declare person:`（多余冒号）且一处使用 `@Key`；标准示例应为 `declare Person` 与小写 `@key`。

### 2.2 规则语言

```drl
rule "name"
    attributes
when
    // LHS patterns
then
    // RHS actions
end
```

attributes、LHS、RHS 在语法上可为空；空 LHS 等价于 `eval(true)`，因此会产生匹配，空 RHS 则不做动作。

#### 2.2.1 条件部分

LHS（Left-Hand Side）包含 0..n 个 pattern：

```text
[绑定变量:] Type(field constraints)
```

```drl
rule "rule1"
when
    $customer : Customer(age > 20, gender == "male")
    Order(customer == $customer, price > 1000)
then
    // action
end
```

- `$customer` 绑定匹配到的 Customer，后续 pattern/RHS 可引用。
- 属性也可以绑定。
- pattern 间无显式连接符时默认 AND。
- 应写 `Order(customer == $customer)`；反写为 `$customer == customer` 可能被解析为访问错误属性。
- 分号可省略。

若 3 个 Account 与 5 个 Customer 分别满足条件，组合匹配为 $3\times5=15$，规则可能执行 15 次。原文举出全部候选 5×8=40、有效 3×5=15。

类型条件支持：

```drl
Customer(name == "John")
Customer(name matches "[A-Z][a-z]+")
Account(dateCreated > "01-Jan-2008")
Period(endDate.isAfter(startDate))
```

> [!warning] Fact 相等性
> 原文要求 JavaBean 覆盖 `equals/hashCode`。它会影响 equals 行为模式、集合与去重，但 identity 模式使用对象引用；必须结合 KnowledgeBase 的 equality behavior 配置理解。

##### 2.2.1.1 约束连接

对象内部可用 `&&`、`||`，逗号表示 AND。原文给出的优先级从高到低为：`&& → || → ,`；逗号不能与 `&&/||` 混在同一复合约束层，应使用括号或拆 pattern。

```drl
Customer(age > 20 || (gender == "male" && city == "sh"))
```

两种 OR 表达：

```drl
$customer : Customer(
    (name == "John" && age < 26) ||
    (name == "Peter" && age < 30))
```

```drl
$customer : (
    Customer(name == "John", age < 26) or
    Customer(name == "Peter", age < 30))
```

同字段约束缩写：

```drl
Customer(age < 26 || > 70)
```

> [!warning] 原文解释相反
> 上式表示 `age < 26` **或** `age > 70`；原文却写“age 大于 26 小于 70”，与表达式相反。

##### 2.2.1.2 操作符

Drools 5 语料列出 12 类比较操作符：`>`、`>=`、`<`、`<=`、`==`、`!=`、`contains`、`not contains`、`memberOf`、`not memberOf`、`matches`、`not matches`。

**contains / memberOf：**

```drl
$order : Order()
$customer : Customer(age > 20, orders contains $order)
```

```drl
global String[] orderNames;
$order : Order(name memberOf orderNames)
```

| 操作符 | 左侧 | 右侧 |
|---|---|---|
| `contains` | Collection/Array 字段 | 静态值、绑定变量或 global |
| `memberOf` | 普通字段值 | 必须是 Collection/Array 变量 |

`not contains`、`not memberOf` 分别取反。

**matches：**

```drl
Customer(name matches "李.*")
```

加载中文 DRL 时编码一致：

```java
builder.add(
    new ClassPathResource("d1.drl", "UTF-8"),
    ResourceType.DRL);
```

**exists：**

```drl
exists Account(type == Account.Type.SAVINGS)
```

只要至少一个匹配，整个 `exists` 仅产生一次存在性结果；不加 exists 时每个匹配对象分别形成 Activation。绑定不能从 exists 内泄漏到外部，原文示例 `exists $account : Account(...)` 因试图导出绑定而标为错误。

**eval：**

```drl
$customer : Customer()
eval(customerService.isUniqueAccountNumber($customer))
```

`eval` 难以由规则网络索引优化，Fact 变化时会重复求值，应放在其他可索引条件之后，仅处理无法用约束表达的判断。

**内嵌 eval 与 this：**

```drl
$customer1 : Customer()
Customer(eval(age == $customer1.getAge() + 10))

$customer2 : Customer(this != $customer1)
```

原文提示内嵌 eval 不能用 `this`，对象身份比较应直接写在 pattern 约束中。

**嵌套访问器：**

```drl
$customer : Customer()
Account(this == $customer.accounts[0])
```

嵌套属性改变后要用 `modify/update` 通知引擎，单纯修改 Java 对象不会自动让 Working Memory 重评。

**null 安全：**

```drl
Customer(address != null, address.postalCode == "111")
Customer(address!.postalCode == "111")
```

**this：**

```drl
$customer1 : Customer()
$customer2 : Customer(this != $customer1)
```

第二个约束防止同一个 Customer 同时绑定两次。

**自由表达式：**

```drl
$customer1 : Customer()
Customer(age == $customer1.getAge() + 10)
Customer(isStudent())
```

**from：**

```drl
$customer : Customer()
Account() from $customer.accounts
```

无需把 accounts 中每个 Account 单独 insert；`from` 可消费 Fact/global 上返回对象或集合的 MVEL 表达式。

> [!warning] from 的响应性
> 不单独 insert 子对象可减少事实数量，但子集合内部变化不会天然拥有独立 FactHandle；需要按引擎规则显式通知父 Fact 变化。

#### 2.2.2 结果部分

RHS 可写 Java 或 MVEL，但应保持短小；业务判断放入 LHS，复杂副作用委托给服务/函数。

执行循环：

```text
Facts 与 Rules 匹配
  → 产生 Activation 放入 Agenda
  → 冲突消解选择一个 Activation
  → 执行 RHS（fire）
  → RHS 改变 Working Memory 时重新匹配
  → 直到 Agenda 无可执行 Activation
```

> [!warning] 原文笔误
> 原文称选中规则后执行“LHS 部分”，实际被 fired 时执行的是 **RHS**；LHS 用于匹配。

##### rule 属性

属性位于 `rule` 与 `when` 之间。

| 属性 | 语义 | 关键值 |
|---|---|---|
| `salience` | 冲突优先级 | int 越大越先，默认 0，可为表达式 |
| `no-loop` | 阻止规则因自身 RHS 更新而再次激活 | 默认 false |
| `date-effective` | 系统时间达到该日期后可激活 | 默认格式原文后文写 `dd-MMM-yyyy` |
| `date-expires` | 超过日期后不可激活 | 与 effective 相反 |
| `enabled` | 是否启用规则 | 默认 true |
| `dialect` | RHS/LHS 表达语言 | Drools 5 支持 `java`/`mvel`，原文称默认 java |
| `duration` | 延迟执行 | long，毫秒，原文称另一线程触发 |
| `activation-group` | 同组互斥，只执行一个 | salience 可决定先后 |
| `agenda-group` | Agenda 分组 | 需 `setFocus()` 或 auto-focus |
| `auto-focus` | 自动让所在 agenda-group 获得焦点 | boolean |
| `ruleflow-group` | 由规则流激活规则组 | String |
| `lock-on-active` | 组激活期间抑制重复激活 | 默认 false，比 no-loop 更强 |

动态 salience：

```drl
rule "priority"
    salience ($account.balance * 5)
when
    $account : Account()
then
end
```

`no-loop`：

```drl
rule "interest calculation"
    no-loop true
when
    $account : Account()
then
    modify($account) {
        setBalance((long) ($account.getBalance() * 1.03))
    }
end
```

它只阻止本规则因自己更新 Fact 而自激活；其他规则修改同一 Fact 仍可能再次激活它。

日期：

```java
System.setProperty("drools.dateformat", "yyyy-MM-dd");
// 必须在 KnowledgeBuilder.add(...) 前设置
```

> [!warning] 日期格式冲突
> 条件示例写 `01-Jan-2008`，规则属性说明一处称默认 `dd-mm-yyyy`、后文又称 `dd-MMM-yyyy`；前后冲突，且 `mm` 常表示分钟。应按 Drools 版本与 locale 明确设置 `drools.dateformat`。

`activation-group`：

```drl
rule "rule1"
    activation-group "test"
when eval(true)
then System.out.println("rule1");
end

rule "rule2"
    activation-group "test"
    salience 2
when eval(true)
then System.out.println("rule2");
end
```

`rule2` 因 salience 更高先执行，随后同 activation-group 的其他 Activation 被取消。

`agenda-group`：

```java
session.getAgenda().getAgendaGroup("002").setFocus();
session.fireAllRules();
```

`auto-focus true` 可省去显式 setFocus。还可用 `AgendaFilter` 在触发前按 Match 过滤：

```java
public boolean accept(Match match) {
    return match.getRule().getName().startsWith("rule1");
}

session.fireAllRules(new TestAgendaFilter("rule1"));
```

> [!warning] 原文拼写
> `lock-on-action` 应为 `lock-on-active`；`date-expires` 说明中误写与 `date-effective` 比较，应与 expires 日期比较。

#### 2.2.3 在 RHS 中可以使用的各种函数

**insert：**

```drl
Customer c = new Customer();
c.setName("张三");
insert(c);
```

插入会重新匹配全部规则；不加约束/`no-loop` 的规则可能反复激活。

> [!warning] 原例可能死循环
> 原 `d8` 的 LHS 是恒真 `eval(true)`，RHS 又持续 `insert` 新 Customer，且没有 `no-loop`/终止条件；它不是“只执行一次的初始化”保证，存在持续激活风险。

**update：**属性变更后通知 Working Memory：

```drl
$customer.setAge($customer.getAge() + 1);
update($customer);
```

条件 `age < 10` 会让规则重复触发，直到 age 达到 10。Java 侧替换引用使用：

```java
session.update(factHandle, replacementFact);
```

> [!warning] 原文伪代码
> `update(new FactHandle(), new Object())` 不是正确用法；FactHandle 应来自 `insert()` 或 Working Memory 查询，不能随意 new。

#### 2.2.4 retract

旧 API/DRL 用 `retract($fact)` 从 Working Memory 删除事实：

```drl
$customer : Customer(name == "张三", age < 10)
then
    retract($customer);
end
```

现代 API 常使用 `delete`，具体名称取决于版本。

#### 2.2.5 drools

隐式 `drools` 对象可访问当前 Working Memory/规则上下文：

| API | 作用 |
|---|---|
| `drools.getWorkingMemory()` | 当前 WorkingMemory |
| `drools.halt()` | 当前规则完成后停止继续触发 |
| `drools.getRule()` | 当前 Rule |
| `drools.insert(obj)` | 插入 Fact |
| `drools.update(...)` | 更新 Fact |
| `drools.retract(...)` | 删除 Fact（旧 API） |

`insert(cus)` 与 `drools.insert(cus)` 语义等价。

#### 2.2.6 kcontext

`kcontext` 是 RHS 隐式 RuleContext，可取得 KIE runtime：

```java
public static void warning(RuleContext context, Object... args) {
    KnowledgeHelper helper = (KnowledgeHelper) context;
    KieRuntime runtime = context.getKieRuntime();
    Customer customer = (Customer) runtime.getGlobal("customer");
}
```

```drl
global Customer customer;
rule "addressRequired"
when
    Customer(address == null)
then
    warning(kcontext);
end
```

#### 2.2.7 modify

`modify` 在一个表达式块中修改多个属性，并自动通知 Working Memory：

```drl
$customer : Customer(name == "张三", age == 20)
then
    modify($customer) {
        setName("张三"),
        setAge(30)
    }
end
```

若去掉能被修改打破的 `age == 20` 条件，规则可能自激活死循环。

### 2.3 函数

DRL 函数可放在 package 声明后的任意位置，语法：

```drl
function void setOrder(Customer customer, int orderSize) {
    List list = new ArrayList();
    for (int i = 0; i < orderSize; i++) {
        list.add(new Account());
    }
    customer.setAccounts(list);
}
```

原文称函数作用域限当前规则文件，通常在 RHS 调用。复杂可复用逻辑可放 Java static method，再导入：

```drl
import function test.RuleTools.printInfo;

rule "rule1"
when
    eval(true)
then
    printInfo("高杰");
end
```

### 2.4 查询

Query 在 Working Memory 中按 LHS 同样的条件查找 Fact，可无参或带参。

#### 2.4.1 无参数查询

```drl
query "testQuery"
    customer : Customer(age > 30)
end
```

```java
QueryResults results = session.getQueryResults("testQuery");
for (QueryResultsRow row : results) {
    Customer c = (Customer) row.get("customer");
}
```

`QueryResults` 类似集合，行中的名称对应 query 绑定变量。

#### 2.4.2 参数查询

```drl
query "testQuery"(int $age, String $gender)
    customer : Customer(age > $age, gender == $gender)
end
```

```java
QueryResults results = session.getQueryResults(
    "testQuery", new Object[]{20, "F"});
```

每个参数都要声明类型，顺序与 Java 调用参数数组对应。

### 2.5 对象定义

Drools 可在 DRL 声明 Fact 类型，也可给 Fact/字段/规则附加元数据。

#### 2.5.1 Fact 对象定义

```drl
declare Address
    city        : String
    addressName : String
end
```

引擎生成带属性访问器的 Fact 类型。规则内可 `new Address()`、set 属性并 insert。Java 侧用 `FactType` 动态操作：

```java
FactType type = base.getFactType("com.sjw.demo", "Address");
Object address = type.newInstance();
type.set(address, "city", "中国上海");
type.set(address, "addressName", "中国上海松江区");
session.insert(address);
```

#### 2.5.2 元数据定义

```drl
declare User
    @author(gaojie)
    @createTime(2009-10-25)
    username : String @maxLength(30)
    userid   : String @key
    birthday : java.util.Date
end
```

格式为 `@metadata_key(metadata_value)`，值可省略。`@key` 参与生成 `equals/hashCode`。

> [!warning] 原文笔误
> 原文写 `@maxLenth(30)`，应理解为自定义元数据名的拼写问题；若已有消费方按该错误名称读取，则不能擅自改名，需同步迁移。

---

## 第3章 DSL

### 3.0 DSL

DSL（Domain Specific Language）把业务语言映射为 DRL：

```text
.dsl  映射规则 + .dslr 领域语句
        → 逐行展开
        → 内存中的有效 .drl
```

`simple.dsl`：

```text
[condition][]There is a Customer with firstName {name}=
$customer : Customer(firstName == {name})
[consequence][]Greet Customer=
System.out.println("Hello " + $customer.getFirstName());
```

`simple.dslr`：

```drl
package droolsbook.dsl;
import droolsbook.bank.model.*;
expander simple.dsl

rule "hello rule"
when
    There is a Customer with firstName "David"
then
    Greet Customer
end
```

编译：

```java
KnowledgeBuilder builder = KnowledgeBuilderFactory.newKnowledgeBuilder();
builder.add(ResourceFactory.newClassPathResource("simple.dsl"),
            ResourceType.DSL);
builder.add(ResourceFactory.newClassPathResource("simple.dslr"),
            ResourceType.DSLR);
if (builder.hasErrors()) {
    throw new RuntimeException(builder.getErrors().toString());
}
```

多行映射在生成 DRL 时合并。

### DSL 作为一个接口

DSL 位于 DSLR 与 DRL 之间，解耦领域表达和实现：可优化 DRL 映射而不改业务 DSLR，也可改善 DSLR 语言而保持规则目标。

### DSL 文件的格式

```text
[<scope>][<Type>]<language expression>=<rule mapping>
```

```text
[condition][droolsbook.bank.model.Customer]The Customer does not have address=Customer(address == null)
```

| scope | 可展开位置 |
|---|---|
| `condition` | LHS |
| `consequence` | RHS |
| `*` | LHS 或 RHS |
| `keyword` | 整个 rule 结构/关键字 |

DSL 注释以 `#` 开头。

> [!warning] 原文笔误
> scope 说明两处把 RHS 写作 `RSH`，正确缩写为 RHS。

### DRL 文件格式

DRL 可写成一行，只要关键字间有合法空白/分隔：

```drl
rule "studentAccountCustomerAgeLessThan" when
Customer(yearsPassedSince(dateOfBirth) >= 27) and
$account : Account(type == Account.Type.STUDENT)
then
error(drools, $account);
System.out.println("another statement");
end
```

可写成一行不等于可读；长期维护应按 package/import/rule/LHS/RHS 分行。

---

## 第6章 StatefulSession

- Drools 支持 Stateful 与 Stateless 两种 Knowledge Session；二者内部都维护一次执行所需状态，差别是 Stateful 跨多次 `fireAllRules()` 保留 Working Memory。
- 反复使用同一组很少变化的 Fact 时，Stateful 可只 update 变化对象，避免每轮重插。
- `dispose()` 断开 KnowledgeBase 关联、释放内存并移除监听器；大量 Session 不释放会导致 `OutOfMemoryError`。
- 两种 Session 都实现 `CommandExecutor`；Stateless 的 execute 自动包含 `FireAllRulesCommand`。

> [!warning] 线程安全结论需按版本核验
> 原文声称两种 Session 都线程安全且 Fact 也必须线程安全；KIE/Drools 不同版本与配置的并发契约可能不同。稳妥做法是不要让多个业务线程无控制地共享同一 Stateful Session。

### 7. FactHandle

> [!warning] 编号异常
> 本章正文直接出现条目“7、FactHandle”，没有 `6.x` 小节号；此处保留原编号信息。

```java
FactHandle handle = session.insert(fact);
session.update(handle, changedFact);
session.delete(handle);
```

FactHandle 让引擎识别 Working Memory 中的具体事实引用。KnowledgeBase 可配置 equality behavior：

| 模式 | 重复判断 | 原文结论 |
|---|---|---|
| identity | `==` 引用相同 | 同一引用不能重复插入 |
| equality | `equals()` 相等 | 逻辑相等对象不能重复插入 |

identity 模式下不可变 Fact 要“更新”为新对象时，将原 handle 与 replacement 一起传给 `update(handle,newFact)`。

> [!warning] 原文拼写
> `indentity` 应为 `identity`；具体重复插入与 FactHandle 行为仍要按 Drools 版本验证。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `KnowledgeBuilder → KnowledgePackage → KnowledgeBase → Session` 各负责哪一步？
> 2. 编译 DRL 后为什么必须检查 `hasErrors()`？ResourceFactory 支持哪些来源？
> 3. KnowledgeBase 为什么不存业务 Fact？Stateful Session 为什么必须 `dispose()`？
> 4. Stateless `execute(list)` 与 `execute(newInsert(list))` 对 List 的处理有何不同？
> 5. Fact 是原 JavaBean 引用还是 clone？`FactHandle` 用来做什么？
> 6. DRL 的 package、import、global、function、declare、query、rule 各处于什么层次？
> 7. Global 为什么适合服务入口，却不应依赖其变化自动触发 LHS 重评？
> 8. `@key` 怎样影响声明类型？原文 declare 示例有哪些语法错误？
> 9. 空 LHS 为什么相当于 `eval(true)`？两个 pattern 默认如何连接？
> 10. 多个匹配 Fact 为什么形成笛卡尔组合并让规则执行多次？
> 11. `&&`、`||`、逗号约束的优先级与混用限制是什么？
> 12. `contains` 与 `memberOf` 的集合位于操作符哪一侧？
> 13. `exists` 如何把多个匹配压成一次存在性结果？为什么不能导出内部绑定？
> 14. `eval` 为什么应放在可索引条件之后？
> 15. `address!.postalCode`、`this`、`from` 分别解决什么问题？
> 16. Agenda、Activation、fire 和 Working Memory 重匹配的循环是什么？
> 17. `salience`、`activation-group`、`agenda-group` 的排序、互斥与焦点职责如何区分？
> 18. `no-loop` 与 `lock-on-active` 的抑制范围有何差异？
> 19. `date-effective/date-expires` 的格式冲突应如何处理？
> 20. `insert/update/retract/modify` 各怎样改变 Working Memory，何时可能死循环？
> 21. `drools` 与 `kcontext` 隐式对象分别暴露哪些能力？
> 22. 无参/有参 Query 如何定义，Java 侧怎样从 `QueryResultsRow` 取绑定对象？
> 23. `FactType` 如何从 Java 创建并设置 DRL 中 declare 的类型？
> 24. DSL、DSLR、DRL 的翻译关系是什么？四种 DSL scope 分别映射哪里？
> 25. Stateful/Stateless 的状态保留、触发方式、资源释放有何差异？
> 26. identity 与 equality 两种 Fact 行为模式依据什么判断重复？

## 相关笔记

- [[Drools]]
- **规则引擎**
- **DRL**
- **KIE**
- **Rete算法**
- **Working Memory**
- **Fact**
- **FactHandle**
- **Agenda**
- [[依赖注入]]
- **领域特定语言**
- **MVEL**
- **规则流**
- **业务规则管理**
