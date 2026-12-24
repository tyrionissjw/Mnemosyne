---
title: "Commons-Bean"
source: "10c622af26d08112.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Apache Commons BeanUtils
  - JavaBean
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 13293
---

# Commons-Bean

> [!abstract] 主线
> 本文围绕 Apache Commons BeanUtils 的属性表达式与反射工具展开：读取简单、嵌套、索引和映射属性，查询属性元数据，按属性排序，浅拷贝/克隆，设置和检测属性，转换为 Map，创建 `DynaBean`，以及在 `BeanUtils` 与 `PropertyUtils` 之间选择。核心区别是：**`PropertyUtils` 保留对象类型、不做类型转换；`BeanUtils` 以字符串表示并执行类型转换。**

> [!warning] 依赖与版本
> 原文称 `Commons-bean.jar`，通常实际 artifact/jar 名是 `commons-beanutils`，并依赖 Commons Logging，旧版本还依赖 Commons Collections。版本应从所用构件的 POM/依赖树确认，不能只凭旧 jar 文件名。

## 3.4 访问简单Bean属性

问题：按属性名调用 JavaBean 的 public getter。

原始代码：

```java
Person person = new Person( );
person.setName( "Alex" );    
try {
    String name = (String)PropertyUtils.getSimpleProperty(person, "name");
    System.out.println(name);
} catch (IllegalAccessException e) {
    // 表示getter方法不可访问
    e.printStackTrace();
} catch (InvocationTargetException e) {
    // 表示getter方法报错
    e.printStackTrace();
} catch (NoSuchMethodException e) {
    // 表示没有public的getter方法，如果有getter但没有属性，不报错
    e.printStackTrace();
}
```

`getSimpleProperty(person,"name")` 通过 JavaBean 内省定位并调用 `getName()`，不是直接读取字段。

| 异常 | 含义 |
|---|---|
| `IllegalAccessException` | getter 不可访问 |
| `InvocationTargetException` | getter 本身抛异常，根因在 `getCause()`/`getTargetException()` |
| `NoSuchMethodException` | 找不到符合属性约定的 public getter |

> [!warning] getter 是可执行代码
> 反射读取属性可能触发计算、懒加载或异常，并非无副作用字段读取。处理 `InvocationTargetException` 时应保留目标异常。

## 3.5 访问嵌套Bean属性

点号表达式逐级调用 getter：

```java
Book book = new Book();
book.setName("Emerson's Essays");
Person author = new Person();
author.setName("Ralph Waldo Emerson");
book.setAuthor(author);		
try {
    String authorName = (String)PropertyUtils.getNestedProperty(book, "author.name");
    System.out.println(authorName);
} catch (IllegalAccessException e) {
    e.printStackTrace();
} catch (InvocationTargetException e) {
    e.printStackTrace();
} catch (NoSuchMethodException e) {
    e.printStackTrace();
}
```

`author.name` 等价于先 `book.getAuthor()`，再对结果调用 `getName()`。中间对象为 null 会产生 `NestedNullException`，不会自动创建缺失对象。

## 3.6 访问List或Array的Bean属性

索引表达式使用 `property[index]`：

```java
Book book = new Book();
List<Chapter> list = new ArrayList<Chapter>();
book.setChapters(list);
Chapter c1 = new Chapter();
Chapter c2 = new Chapter();
book.getChapters().add(c1);
book.getChapters().add(c2);
try {
    Chapter chapter = (Chapter)PropertyUtils.getIndexedProperty(book, "chapters[0]");
    System.out.println(chapter);
} catch (IllegalAccessException e) {
    e.printStackTrace();
} catch (InvocationTargetException e) {
    e.printStackTrace();
} catch (NoSuchMethodException e) {
    e.printStackTrace();
}
```

也可把索引独立成参数：

```java
Chapter chapter = (Chapter)PropertyUtils.getIndexedProperty(book, "chapters"，0);
```

> [!warning] 原文标点无法编译
> 上例 `"chapters"，0` 使用中文逗号，应为英文逗号。独立 index 参数比拼字符串更不易写成 `chapters]0[` 或 `chapters[zero]`，但仍要处理越界。

## 3.7 访问Bean的Map属性

映射表达式使用 `property(key)`：

```java
Room room = new Room();
room.setArea(1);
room.setCarpted(true);
Map rooms = new HashMap();
rooms.put("dining room", room);
Person  p = new Person();
p.setRooms(rooms);
System.out.println(PropertyUtils.getMappedProperty(p, "rooms(dining room)"));
```

它等价于：

```java
p.getRooms().get("dining room");
```

`getMappedProperty()` 在该表达式模式下以字符串 key 访问 Map；另有把 bean、属性名和 key 分开的重载，可减少括号错误。

> [!warning] 原文 API 与示例拼写
> `PropertyUtil.getMappedProperty` 应为 `PropertyUtils.getMappedProperty`；`Carpted` 可能是领域类中的原拼写，但按英语应为 `Carpeted`。反例 `rooms[dining room)` / `[dining room)` 混用了方括号与圆括号，会抛 `IllegalArgumentException`。

## 3.8 访问简单的、嵌套的、List、Array或Map的Bean属性

`PropertyUtils.getProperty(bean,name)` 统一解析组合表达式：

```java
Long population =(Long) PropertyUtils.getProperty(country,"regions[0].cities(richmond).population");
```

拆解后相当于：

```java
Region region = (Region) country.getRegions( ).get(0);
City city = (City) region.getCities( ).get("Richmond");
Long population = city.getPopulation( );
```

解析路径为 `country → regions[0] → cities("richmond") → population`。

> [!warning] key 大小写不一致
> 组合表达式使用 `richmond`，拆解代码使用 `Richmond`。Map key 通常区分大小写，两者不保证等价。

## 3.9 得到一个Bean属性的类型

`PropertyUtils.getPropertyType(bean,name)` 返回最终属性 getter 的返回类型 `Class`：

```java
Book book = new Book();
System.out.println(PropertyUtils.getPropertyType(book, "author"));
```

也支持复杂路径。原始示例：

```java
Room room = new Room();
room.setArea(1);
room.setCarpted(true);
Map rooms = new HashMap();
rooms.put("ding room", room);	
Person  p = new Person();
p.setRooms(rooms);
System.out.println(PropertyUtils.getProperty(p, "rooms(ding room)"));
```

> [!warning] 示例调用与结论不一致
> 原文说要返回 `Room.class`，代码却调用 `getProperty()`，实际返回 Room 对象；应调用 `getPropertyType()` 才符合本节主题。

`PropertyDescriptor` 可进一步取得读写方法：

```java
String property = "chapters[0].name";
PropertyDescriptor descriptor = PropertyUtils.getPropertyDescriptor(book, property);
Class propertyType = descriptor.getPropertyType( ); 
Method writeMethod = descriptor.getWriteMethod( );
Method readMethod = descriptor.getReadMethod( );
```

`descriptor` 可能为 null 或读/写方法某一侧缺失，调用前要按所用版本契约检查。

## 3.10 比较两个Bean

`BeanComparator` 实现 `Comparator`，从每个对象读取同一路径属性再比较。

```java
Country country1 = new Country( );
country1.setName( "India" );
Country country2 = new Country( );
country2.setName( "Pakistan" );
Country country3 = new Country( );
country3.setName( "Afghanistan" );
Country[] countryArray = new Country[] { country1, country2, country3 };
List countryList = Arrays.asList( countryArray );
Comparator nameCompare = new BeanComparator( "name" );
Collections.sort( countryList, nameCompare );
System.out.println( "Sorted Countries:" );
Iterator countryIterator = countryList.iterator( );
while( countryIterator.hasNext( ) ) {
    Country country = (Country) countryIterator.next( );
    System.out.println( "\tCountry: " + country.getName( ) );
}
```

输出：

```text
Country: Afghanistan
Country: India
Country: Pakistan
```

只传属性名时，默认比较器要求属性值实现 `Comparable`；也可传自定义 `Comparator`。属性可能为 null 时可组合 `NullComparator`，并明确 null-first/null-last。

> [!note] 复杂属性也可排序
> 属性表达式可指向嵌套、索引或映射值，但路径解析失败、null 中间节点或值不可比较都会在排序过程中暴露。

## 3.11 拷贝Bean属性

```java
Book book = new Book();
List<Chapter> list = new ArrayList<Chapter>();
book.setChapters(list);
Chapter c1 = new Chapter();
c1.setName("C");
Chapter c2 = new Chapter();
c2.setName("B");
list.add(c1);
list.add(c2);
book.setChapters(list);
Book book1 = new Book();
PropertyUtils.copyProperties(book1, book);
```

`copyProperties(dest,orig)` 按同名可读/可写属性复制。对象属性只复制引用，因此 `book1.getChapters()` 与原列表可能是同一对象，这是**浅拷贝**。

- orig 可为 Map：key 与 Bean 属性同名则复制。
- Map 缺少属性时跳过，不报错。
- Map 多余 key 会忽略。

> [!warning] 参数顺序
> 目标对象在前、源对象在后：`copyProperties(dest, orig)`。浅拷贝后修改嵌套 List/Chapter 可能同时影响两个 Bean。

## 3.12 克隆一个Bean

```java
Book book1 = new Book( );
book1.setName( "Count of Monte Cristo" );
Book book2 = (Book) BeanUtils.cloneBean( book1 );
```

`cloneBean()` 通过默认构造器创建新实例，再调用属性复制，所以顶层对象不同，嵌套对象仍共享引用。bean 必须可实例化并暴露相应 getter/setter。

## 3.13 设置一个Bean的属性

`PropertyUtils.setProperty(bean,path,value)` 支持简单、嵌套、索引与映射路径，要求 value 类型与属性可赋值类型兼容。

```java
Person p = new Person();		
p.setName("aa");
PropertyUtils.setProperty(p, "name", "bb");
System.out.println(p.getName());
Map<String, Room> m = new HashMap<String, Room>();
m.put("ssss", new Room());
p.setRooms(m);
PropertyUtils.setProperty(p, "rooms(ssss).area", 1);
System.out.println(p.getRooms().get("ssss").getArea());
```

输出：

```text
bb
1
```

路径 `rooms(ssss).area` 先从 Person 的 Map 取 key `ssss` 对应 Room，再调用其 `setArea(1)`。

## 3.14 测试属性访问性

```java
Book book1 = new Book( );
System.out.println(PropertyUtils.isReadable(book1, "name"));
System.out.println(PropertyUtils.isWriteable(book1, "name"));
```

输出：

```text
true
true
```

`isReadable` 检查 getter，`isWriteable` 检查 setter；`Writeable` 是该 API 的实际拼写。复杂路径也可检测：

```java
PropertyUtils.isReadable( book, "chapters[0].author.apartment.rooms(livingRoom).length");
```

> [!warning] “可访问”不代表调用一定成功
> 中间对象为 null、索引越界或 getter 内部抛错仍会失败；检测与实际访问之间也可能发生状态变化。

## 3.15 校验一个Bean的属性是否存在

Commons Collections 的 `Predicate` 可与 BeanUtils 的 `BeanPredicate` 组合：先按路径取属性值，再交给另一个 predicate 判断。

```java
Predicate teamNotNull = new BeanPredicate( "name", NotNullPredicate.getInstance());
Predicate coachFirstName = new BeanPredicate( "coach.firstName", new EqualPredicate("Tom") );
Predicate[] ary = new Predicate[]{teamNotNull, coachFirstName};
Predicate validateAll = new AllPredicate(ary);
Team fish = new Team( "Swordfish", new Coach( "Tom", "O'Connell") );
Team hens = new Team( "Hens", new Coach( "Bob", "McGarry") );
boolean fishValid = validateTeam.evaluate( fish ); //true
boolean henValid = validateTeam.evaluate( hens ); //false
```

> [!warning] 原文变量名错误
> 已定义的是 `validateAll`，最后两行却调用 `validateTeam`，代码无法编译。若 `coach` 为 null，读取 `coach.firstName` 会先抛 `NestedNullException`，`EqualPredicate` 没机会执行；需要先校验/短路中间节点。

其他 predicate：`InstanceofPredicate(Class)` 判断类型；`AnyPredicate(Predicate[])` 判断任一条件成立。

## 3.16 创建一个包含所有Bean属性的Map

`PropertyUtils.describe(bean)` 返回所有可读属性组成的 Map：

```java
Person person = new Person( );
person.setName( "Some Dude" );
Book book = new Book();
book.setName( "Some Silly Computer Book" );
book.setAuthor( person );

Map bookMap = PropertyUtils.describe(book);
Map authorMap = PropertyUtils.describe(bookMap.get("author"));
System.out.println(bookMap);
System.out.println(authorMap);
```

原文输出：

```text
{author=sjw.demo.bean.Person@3c6f579, chapters=null, name=Some Silly Computer Book, class=class sjw.demo.bean.Book}
{name=Some Dude, class=class sjw.demo.bean.Person, number=ll, rooms=null}
```

旧版本常把 `getClass()` 暴露为 `class` 属性；具体版本行为需实测。返回的是属性值快照 Map，嵌套对象仍是原引用。

## 3.17 使用Bean包装为Map

`org.apache.commons.collections.BeanMap` 是一个实时包装器：Map 的 get/put 映射到 getter/setter。

```java
Person person = new Person( );
person.setName( "Some Dude" );
Book book = new Book();
book.setName( "Some Silly Computer Book" );
book.setAuthor( person );

BeanMap beanMap = new BeanMap(person);
Set keys = beanMap.keySet();
for (Iterator it = keys.iterator() ; it.hasNext() ;) {
    String propertyName = (String)it.next();
     System.out.println( "Property: " + propertyName +
             ", Value: " + beanMap.get( propertyName ) +
             ", Type: " + beanMap.getType( propertyName ).toString( ) );
}
```

输出：

```text
Property: name, Value: Some Dude, Type: class java.lang.String
Property: class, Value: class sjw.demo.bean.Person, Type: class java.lang.Class
Property: number, Value: ll, Type: class java.lang.String
Property: rooms, Value: null, Type: interface java.util.Map
```

其他操作：`put` 修改属性；`clear()` 用无参构造器重建 bean；`clone()` 包装 bean 的拷贝；`getBean/setBean` 读取或替换包装目标；`getType/getReadMethod/getWriteMethod` 获取元数据。

| `describe()` | `BeanMap` |
|---|---|
| 返回当时的属性 Map | 动态包装原 Bean |
| 修改 Map 通常不等于修改 bean | `put()` 调用 setter |
| 适合导出/查看 | 适合 Map 风格动态访问 |

## 3.18 创建一个动态Bean

`DynaBean` 在运行时用 `DynaProperty[]` 定义属性，无需编写静态 Java 类：

```java
DynaProperty[] beanProperties = new DynaProperty[] {
        new DynaProperty("name", String.class),
        new DynaProperty("book", Integer[].class),
        new DynaProperty("votes", Long.class)
};
BasicDynaClass politicianClass = new BasicDynaClass("politician", BasicDynaBean.class, beanProperties);
DynaBean politician = politicianClass.newInstance();
politician.set( "name", "Tony Blair" );
politician.set( "book", new Integer[]{4,5,6});
politician.set( "votes", new Long( 50000000 ) );
System.out.println(politician.get("name"));
System.out.println(politician.get("book",0));
```

输出：

```text
Tony Blair
4
```

API 支持简单 `get/set(name)`、索引 `get/set(name,index)`、Map `get/set(name,key)` 及 `remove/contains`。`new Long(...)` 在现代 Java 已过时，可用自动装箱，但原代码保持不变。

## 3.19 使用String获取和设置属性

`BeanUtils.getProperty()` 返回 `String`，`PropertyUtils.getProperty()` 返回原始 `Object`；`BeanUtils.setProperty()` 可把字符串转换为目标属性类型。

```java
Person person = new Person( );
person.setAge( new Integer( 45 ) );
person.setName( "Donald" );
String strAge = BeanUtils.getProperty(person, "age");
Integer age  = (Integer)PropertyUtils.getProperty(person, "age");
System.out.println(strAge+" "+age);
BeanUtils.setProperty( person, "age", "60" );
```

| 工具 | 读取结果 | 写入转换 | 适合场景 |
|---|---|---|---|
| `PropertyUtils` | 保留属性对象类型 | 不自动把 String 转目标类型 | Java 内部对象操作 |
| `BeanUtils` | 字符串表示 | 使用注册 converter | 表单/HTTP 字符串参数绑定 |

> [!warning] Mass Assignment 风险
> 不要把不可信 HTTP 参数 Map 无筛选地复制到领域对象，否则攻击者可能设置 `admin`、`role`、`balance` 等本不应开放的属性。应使用 DTO 白名单、显式字段映射和校验；反射属性路径也应限制允许集合。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. `PropertyUtils` 是直接读字段还是调用 getter？三类反射异常各表示什么？
> 2. 简单、嵌套、索引、映射属性的表达式分别怎样写？
> 3. 中间嵌套对象为 null 时为什么会出现 `NestedNullException`？
> 4. 为什么独立 index/key 参数比字符串拼接表达式更稳健？
> 5. `getPropertyType()` 与 `getPropertyDescriptor()` 分别提供什么信息？
> 6. `BeanComparator` 的默认比较器要求属性满足什么条件？
> 7. `copyProperties(dest,orig)` 的参数顺序是什么，为什么属于浅拷贝？
> 8. `cloneBean()` 对默认构造器和嵌套引用有什么要求？
> 9. `isReadable/isWriteable=true` 为什么不保证实际访问成功？
> 10. `BeanPredicate + AllPredicate` 如何组合，空嵌套属性有什么风险？
> 11. `PropertyUtils.describe()` 的返回 Map 为什么可能含 `class`？
> 12. `BeanMap` 与 `describe()` 的关键区别是什么？
> 13. `DynaBean` 如何定义简单、索引和映射属性？
> 14. `BeanUtils` 与 `PropertyUtils` 在类型转换上有何区别？
> 15. 从 HTTP 参数批量设置 Bean 为什么有 mass assignment 风险？
> 16. 本文示例中有哪些明确的变量名、方法名或标点错误？

## 相关笔记

- **JavaBean**
- **Apache Commons BeanUtils**
- **Java反射**
- **PropertyDescriptor**
- **嵌套属性**
- **浅拷贝**
- **Comparator**
- **Predicate**
- **DynaBean**
- **类型转换**
- **Mass Assignment**
- **DTO**
