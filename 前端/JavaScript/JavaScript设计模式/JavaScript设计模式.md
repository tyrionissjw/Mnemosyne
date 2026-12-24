---
title: JavaScript设计模式
source: "JavaScript设计模式.pdf"
author: "曾探"
tags:
  - 前端/JavaScript
  - 前端/设计模式
  - JavaScript/面向对象
  - JavaScript/原型
  - JavaScript/函数式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 77975
---

# JavaScript设计模式

> [!abstract] 全书主线
> 一本书分两段：**第 1-3 章打底**——**原型链** 与面向对象（第 1 章）、`this`/`call`/`apply`（第 2 章）、**闭包** 与 **高阶函数**（第 3 章）；**第 4-15 章逐个击破 12 种设计模式**——单例、策略、代理、迭代器、**发布订阅**、命令、组合、模板方法、享元、责任链、中介者、装饰。
> 全书真正的灵魂不是「23 种模式的 JS 版翻译」，而是三句话：**① JS 的多态是与生俱来的（无需向上转型）；② JS 的封装只能靠变量作用域模拟；③ JS 的对象系统遵循原型编程基本规则——对象记住原型，请求沿 **原型链** 委托。**
> 后半段每一章的固定套路是：**先写一个「烂实现」→ 指出它违反什么原则 → 用模式重构 → 再给出 JS 特有的更优雅写法（往往是闭包 + 高阶函数）**。

---

## 目录概览

| 章节 | 模式/主题 | 一句话记忆点 |
|---|---|---|
| 第 1 章 | 面向对象的 JavaScript | 鸭子类型、多态、封装、**原型链** 四条原型编程基本规则 |
| 第 2 章 | this、call 和 apply | `this` 四种指向；`call`/`apply`/`bind` 区别；丢失 `this` 的修复 |
| 第 3 章 | 闭包和高阶函数 | 闭包生命周期、AOP、柯里化、uncurrying、函数节流/分时/惰性加载 |
| 第 4 章 | [[单例模式]] | 惰性单例：用闭包缓存 instance，把「管理单例」与「创建对象」分离 |
| 第 5 章 | [[策略模式]] | 用对象映射 + 函数代替 `if-else`，表单校验实战 |
| 第 6 章 | 代理模式 | 图片预加载、缓存代理；`Proxy` 与虚拟代理 |
| 第 7 章 | 迭代器模式 | 内部/外部迭代器；倒序、中止迭代；`for...of` |
| 第 8 章 | **发布订阅** | 售楼处模型；`Event` 对象；离线事件、命名空间、取消订阅 |
| 第 9 章 | 命令模式 | `setCommand`；宏命令、撤销、回放、智能命令与傻瓜命令 |
| 第 10 章 | 组合模式 | 树形结构；文件夹/文件；`Composite` + `Command` 扫描文件夹 |
| 第 11 章 | 模板方法 | 泡茶/泡咖啡；钩子方法；用高阶函数替代继承 |
| 第 12 章 | 享元模式 | 内部/外部状态；模特拍照、对象池、文件上传 |
| 第 13 章 | 责任链模式 | `chain` 节点 `next`；订单优惠链；用 AOP 实现 |
| 第 14 章 | 中介者模式 | 泡泡堂/购买商品；用中介者替代对象间网状耦合 |
| 第 15 章 | 装饰模式 | 不改动原函数：AOP 装饰；插件式表单校验 |

> [!tip] 复习建议
> - **第 1-3 章是地基**，第 4 章之后每个模式的实现几乎都用到闭包和高阶函数，地基不牢后面全是空壳。
> - **每个模式都要能回答三个问题**：① 它解决什么痛点？② JS 里的实现与 Java/C++ 版有什么不同？③ 它和哪个模式容易混淆？
> - 建议把「模式对比表」（见文末复习检查清单）单独抄一遍。

## 第一部分 JavaScript 面向对象基础

### 第 1 章 面向对象的 JavaScript

> [!abstract] 本章主线
> 开篇定性：**JavaScript 通过原型委托的方式实现对象与对象之间的继承。**
> 四块内容：**动态类型语言与鸭子类型（1.1）→ 多态（1.2）→ 封装（1.3）→ 原型模式与基于原型继承的 JS 对象系统（1.4）**（注：本节下编号 1.4.3、1.4.4 在本语料中缺失）。
> 本章的结论决定了后面 12 个模式的写法：**JS 里「面向接口编程」不需要抽象类，多态不需要继承，封装靠闭包。**

#### 1.1 动态类型语言和鸭子类型

**静态类型 vs 动态类型（对比表）**：

| 对比项 | 静态类型语言 | 动态类型语言 |
|---|---|---|
| 类型确定时机 | **编译时**确定变量类型 | **运行时**，待变量被赋值后，才会有某种类型 |
| 优点 | 能在**编译时发现类型不匹配错误**；还能**优化编译** | **编写代码简洁** |
| 缺点 | 需要程序员**依照契约编写程序**；**变量规定数据类型只是辅助手段，不是编程目的**；**类型声明增加更多代码** | **在运行时可能发生和类型相关的错误** |

> [!note] 核心考点：鸭子类型
> **JavaScript 是典型动态语言。** 由于**无需类型检查**，可以**尝试调用任何对象的任意方法**，而**无需考虑它原本是否被设计为拥有该方法**。
> 原则：**只关注对象的行为，而不关注对象本身**——也就是**关注 HAS-A，而不是 IS-A**。

```javascript
// 原文原代码，原样保留
var duck = {
	duckSinging: function() {
		console.log("...");
	}
};

var chicken = {
	duckSinging: function() {
		console.log("...");
	}	
}

var list=[];

var joinList = function(animal) {
	if (animal && typeof animal.duckSining === 'funcion') {
		list.push(animal);
	}
}
joinList(duck);
joinList(chicken);
```

**解读**：**不关心加入的是 duck 还是 chicken，只需关心是否有 `duckSinging` 方法。**

> [!warning] 原文笔误标注（本段有三处，务必留意）
> 1. 对象里定义的方法名是 **`duckSinging`**，但 `joinList` 里判断的是 **`animal.duckSining`**——**缺了一个 `g`**，按上下文应为 `duckSinging`。
> 2. 类型判断写作 **`'funcion'`**——**应为 `'function'`**。
> 3. 两者合在一起会导致 `joinList` 永远 push 不进去任何动物。**复习时按正确写法理解：`typeof animal.duckSinging === 'function'`。**

**由此得到的核心收益**：利用这种特性，**不必借助超类型的帮助**，就能轻松在动态语言中实现一个原则——**「面向接口编程，而不是实现编程」**。

> [!note] 经典例子（必背）
> **一个对象若有 `push` 和 `pop` 方法，并且这些方法提供了正确的实现，它就被当做栈来用。**
> 对比：在静态语言中，**需要通过抽象类或接口对象向上转型**，**对象的真正类型隐藏在它的超类后**，这些对象**只能在类型检查系统的「监视」下相互被替换使用**。
> 结论：**只有对象能被相互替换，才能体现出多态的价值。**

#### 1.2 多态

**定义**：**同一操作用于不同对象上，可以产生不同的解释和不同的执行结果。** 即**给每个对象发送同一个消息，这些对象根据这个消息分别给出不同反馈**。

##### 1.2.1 JavaScript 的多态代码

**反面写法（原文先给出「令人不满意」的版本）**：

```javascript
// 原文原代码，原样保留
var makeSound = function(animal) {
	if (animal instanceof Duck) {
		..
	} else if (animal instanceof Chicken) {
		..
	}	
};
var Duck = function() {};
var Chicken = function() {};

makeSound(new Duck());
makeSound(new Chicken());
```

> [!warning] 为什么不令人满意
> **如果后来增加了狗，则需要更改 `makeSound` 函数**——每次新增一种动物都要改动调用方，违反开闭原则。

**多态的思想（必背原文）**：

> [!abstract] 多态的思想
> **把不变的事物与可能改变的事物分离开来。**
> 即：`makeSound` 是**不变**的，但**不同动物具体怎么叫是可变**的。**把不变的分割出来，把可变部分封装**。
> 这就是**开闭原则**，**给予程序扩展的能力**。

##### 1.2.2 对象的多态性

**改写上面的代码，两步走**：

**① 把不变部分隔离**：

```javascript
// 原文原代码，原样保留
var makeSound = function(animal) {
	animal.sound();
};
```

**② 把各自可变部分封装**：

```javascript
// 原文原代码，原样保留
var Duck = function() {}
Duck.prototype.sound = function() {
	...
};
var Chicken = function() {}
Chicken.prototype.sound = function() {
	...
}
makeSound(new Duck());
makeSound(new Chicken());
```

> [!note] 重构前后对照
> | 版本 | `makeSound` 是否随动物种类变化 | 新增动物时需要做什么 |
> |---|---|---|
> | 改写前（`instanceof` 分支） | **是** | **修改 `makeSound` 函数本身** |
> | 改写后（`animal.sound()`） | **否**，永远只有一行 | **只增加一个构造函数 + 其 `prototype.sound`** |

##### 1.2.3 类型检查和多态

> [!note] 核心论断
> **类型检查是在表现对象多态性之前的一个绕不开的话题。**

```java
// 原文原代码（以 Java 为例），原样保留
public class Duck {
	public void makeSound() {
		...
	}
}
public class Chicken {
	public void makeSound() {
		...
	}
}
public class AnimaSound {
	public void makeSound(Duck duck) {
		duck.makeSound();
	}
}
```

让 Duck 叫：

```java
AnimaSound as = new AnimaSound();
Duck duck = new Duck();
as.makeSound(duck);
```

**问题**：**`AnimaSound` 只能接受 `Duck` 类型**，所以**不能传入 `Chicken` 让它叫**。

**静态类型语言的解法：向上转型**

- 静态类型语言被设计为**可以向上转型**——**这个变量的类型既可以是这个类本身，也可以是这个类的超类**。
- **`Duck` 和 `Chicken` 对象的类型都隐藏在超类 `Animal` 后**，之后它们两个类型**可以被交换**。
- 结论：**这是让对象表现多态的必经之路。**

> [!warning] 原文笔误标注
> 类名写作 **`AnimaSound`**（疑为 `AnimalSound` 漏字母 `l`），原文照录。

##### 1.2.4 使用继承得到多态

- **使用继承得到多态是让对象表现出多态性的最常用手段。**
- 上述代码可修改为：**`Duck` 和 `Chicken` 对象继承一个含有 `makeSound` 方法的 `Animal` 抽象类**。

##### 1.2.5 JavaScript 的多态

> [!abstract] 核心结论（必背）
> **由于 JS 变量类型在运行期是可变的**，它**既可以是 Duck 类型，也可以是 Chicken 类型**，所以 **JS 对象的多态性与生俱来**。
> **由于不存在类型耦合**，1.2.2 的代码就表现出了 JS 的多态。

> [!note] 与静态语言的对照
> 静态语言：向上转型 → 隐藏类型 → 才能互换 → 才有多态。
> **JS：什么也不用做，多态本来就在。**

##### 1.2.6 多态在面向对象中的作用

> [!note] 一句话结论
> **多态的根本好处是：不必再向对象询问「你是什么类型」，而后根据得到的答案调用对象的某个行为——只管调用就是了，其他一切多态机制会解决。**

#### 1.3 封装

##### 1.3.1 封装数据

- **封装目的是将信息隐藏**——不仅隐藏**数据**，还隐藏**实现细节、设计细节**以及**隐藏对象的类型**等。
- **关键差异**：在许多语言的对象系统中，封装数据是**由语法解析实现**的（靠 `private`/`public` 关键字）。**但 JavaScript 并没有提供对这些关键字的支持**——

> [!warning] 核心考点
> JS **只能依赖变量的作用域来实现封装特性**，而且**只能模拟出 `public` 和 `private` 的访问权限**。

```javascript
// 原文原代码，原样保留
var myObject = (function() {
	var _name = 'sven'; // 私有变量
	return {
		getName: function() {  // 公开方法
			return _name;
		}
	}
})();
```

> [!tip] 这就是全书后文所有模式的底座
> 用**立即执行函数（IIFE）+ 闭包**造出私有变量，是第 4 章单例、第 6 章缓存代理、第 8 章 Event 对象、第 12 章享元的共同写法。

**封装的两条价值**：

1. **封装使得对象内部的变化对其他对象而言是透明的**，其他对象或者用户**都不关心它的内部实现**。当我们修改了一个对象时，**可以随意修改它的内部实现，只要对外的接口没变化**。
2. **通过封装把系统中稳定不变的模式和容易变化的模式部分隔离开来。**

**JS 在封装类型上的局限**：

> [!note] 封装类型 vs 封装数据
> **封装类型是静态语言中的一种重要的封装方式，封装类型是通过抽象类和接口进行的。** 许多静态语言的设计模式中，**想方设法地隐藏对象的类型**。
> **而在 JavaScript 中，由于它是一种模糊类型的语言，在封装类型方面，JS 没有能力。**

#### 1.4 原型模式和基于原型继承的 JavaScript 对象系统

> [!abstract] 定性（必背）
> 在原型模式中，**类不是必须的**，**对象未必需要从类中创建而来**，**一个对象可以从另一个对象克隆**。
> **原型模式不单是一种设计模式，也被称为一种编程泛型（编程范式）。**

##### 1.4.1 使用克隆的原型模式

- **它是一种创建对象的模式**。如果想创建一个对象，一般**先指定它的类型，然后通过类来创建这个对象**；**原型模式选择了另外一种方式——不再关心具体类型，而是克隆之前的对象**。
- **适用场景**：如果需要一个**和之前对象一模一样的对象**，就可以使用原型模式。
- **实现关键**：**语言本身是否提供了克隆**。**ECMAScript 5 提供了 `Object.create` 方法，可以用来克隆对象**。

```javascript
// 原文原代码，原样保留
var Plan = function() {
	this.blood = 100;
	this.attackLevel = 1;
	this.defenseLevel = 1;
}
var plane = new Plane();
plane.blood = 500;
plane.attackLevel = 10;
plane.defenseLevel = 7;

var clonePlane = Object.create(plane);
```

**在不支持 `Object.create` 方法的浏览器中，则可以使用以下代码**：

```javascript
// 原文原代码，原样保留
Object.create = Object.create || function(obj) {
	var F = function() {};
	F.prototype = obj;
	
	return new F();
}
```

> [!warning] 原文笔误标注
> 构造函数声明为 **`var Plan = function(){}`**，但随后却 `var plane = new Plane();`——**`Plan` 与 `Plane` 不一致，疑为原文笔误**（应为 `Plane`）。按上下文理解：构造器名 `Plane`，实例 `plane`。

> [!note] `Object.create` polyfill 的原理（务必能默写）
> 1. 建一个**空函数 `F`**；
> 2. **把 `F.prototype` 指向目标对象 `obj`**；
> 3. **`new F()` 返回的对象，其 `__proto__` 就是 `obj`** → 完成克隆。
> 这段 polyfill 本身就是「原型继承」的最小实现。

##### 1.4.2 克隆是创建对象的手段

- **原型克隆的对象是一模一样的，但原型模式的目的不是创建一个一模一样的对象**，而是**提供了一种便捷的方式创建某个类型对象**——**克隆只是创建这个对象的过程和手段**。
- **通过原型模式，创建对象时不再关心对象具体类型名字。**

> [!warning] 语料缺失标注
> 本节编号从 **1.4.2** 直接跳到 **1.4.5**，**未见 1.4.3 与 1.4.4 两小节**。此处不做补写，复习时请对照原书补齐。

##### 1.4.5 JavaScript 中的原型继承

> [!abstract] 原型编程的四条基本规则（必背，全书最核心的一段）
> **JavaScript 也同样遵循原型编程的基本规则：**
> 1. **所有的数据都是对象**
> 2. **要得到一个对象，不要通过实例化类，而是找到一个对象作为原型并克隆它**
> 3. **对象会记住它的原型**
> 4. **如果对象无法响应某个请求，它会把这个请求委托给它自己的原型**

###### 规则一：所有的数据都是对象

- 在 JS 设计时，引入了**两套类型机制：基本类型和对象类型**。原文列举：基本类型包括 **`undefined`、`number`、`boolean`、`string`、`function`、`object`**。

> [!warning] 原文表述存疑标注
> 原文把 **`function`、`object`** 列入「基本类型」，这与通行分类不一致（通常基本类型为 `undefined`、`null`、`boolean`、`number`、`string`、`symbol`、`bigint`）。**这里更像是按 `typeof` 返回值做的列举**。复习时请以规范分类为准，并留意原书此处的表述。

- **「这并不是一个好的想法」**（原文评价）——**按照 JS 本意，除了 `undefined`，一切其他都应该是对象**。其他的基本数据类型**通过「包装类」的方式变成对象类型数据来处理**。
- 结论：**不能说在 JS 中所有的数据都是对象，但大部分是**。JS 中有**一个根对象**，**所有对象都来源于这个根对象**。

> [!note] 根对象（必背）
> **JS 中的根对象是 `Object.prototype` 对象**；**`Object.prototype` 对象是一个空对象**。
> **在 JS 遇到的每个对象，实际上都是从 `Object.prototype` 对象克隆而来，`Object.prototype` 对象就是它们的原型。**

```javascript
// 原文原代码，原样保留
var obj1 = new Object();
var obj2 = {};
```

通过 ECMAScript 5 提供的 `Object.getPrototypeOf` 来查看这两个对象原型：

```javascript
Object.getPrototypeOf(obj1) === Object.prototype   /// true
```

###### 规则二：要得到一个对象，不要通过实例化类，而是找到一个对象作为原型并克隆它

- 在 JS 内部，**不需要关心克隆的细节，这是引擎内部完成**；所需做的就是**显式调用 `var obj1 = new Object();` 和 `var obj2 = {};`**。此时，**引擎内部会从 `Object.prototype` 上面克隆出一个对象出来**。

**用 `new` 从构造器中得到一个对象**：

```javascript
// 原文原代码，原样保留
function Person(name) {
	this.name = name;
};
Person.prototype.getName = function() {
	return this.name;
};
var a = new Person('sven')
Object.getPrototypeOf(a) === Person.prototype // true
Object.getPrototypeOf(a) === Object.prototype // false
```

> [!warning] 反直觉结论（高频考点）
> **在 JS 里没有类的概念**，但上面却调用了 `new Person()`——**这里的 `Person` 不是类，而是函数构造器**。
> **JS 的函数既可以作为普通函数被调用，也可以作为构造器被调用。当使用 `new` 来调用函数时，此时的函数就是一个构造器。**
> **用 `new` 运算符来创建对象的过程，实际上也只是先克隆 `Object.prototype` 对象，再进行一些其他额外操作的过程**（原文注明：**可能不一定每次都是克隆，因为内存问题**）。

###### 规则三：对象会记住它的原型

- **如果请求可以在一个链条中依次往后传递，那么每个节点都必须知道它的下一个节点。**
- 就 JS 来说，**其实不能说对象有原型，而只能说对象的构造器有原型**。

> [!note] 更准确的说法（必背）
> 对于「对象把请求委托给它自己的原型」，**更好的说法是：对象把请求委托给它的构造器的原型**。

**纽带是什么**：

- JS 给对象提供了一个 **`__proto__`** 的隐藏属性，**某个对象的 `__proto__` 属性默认会指向它的构造器的原型对象，即 `{Constructor}.prototype`**。
- 在一些浏览器中，`__proto__` 被公开，可以在 **Chrome 或 FireFox** 上用这段代码来验证：

```javascript
// 原文原代码，原样保留
var a = new Object();
a._proto_ === Object.prototype // true
```

> [!warning] 原文笔误标注
> 语料中通篇写作 **`_proto_`**（单下划线），规范写法应为 **`__proto__`**（双下划线）。原文照录处已保留原样，理解时请按 `__proto__`。

- **`__proto__` 就是对象跟「对象构造器的原型」联系的纽带**。正因为对象要通过 `__proto__` 属性来记住它的构造器的原型，**当创建一个 Object 对象时，需要手动给 obj 对象设置正确的 `__proto__` 指向**：

```javascript
// 原文原代码，原样保留
obj._proto_ = Constructor.prototype;
```

> 设置后 **`obj.__proto__` 指向 `Person.prototype`，而不是原来的 `Object.prototype`**。

###### 规则四：如果对象无法响应某个请求，它会把这个请求委托给它自己的原型

**为什么需要这条**：在 JS 中，**每个对象都是从 `Object.prototype` 对象克隆而来**；如果只能这样，**只能得到单一的继承关系**（每个对象都继承自 `Object.prototype`），**这样的对象系统显然非常受限制**。

**突破方式**：虽然 JS 对象最初都是从 `Object.prototype` 克隆而来，但**对象构造器的原型并不仅限于 `Object.prototype` 上，而是可以动态指向其他对象**。这样一来，**当对象 a 需要借用对象 b 的能力时，可以有选择性地把对象 a 的构造器的原型指向对象 b，从而达到继承效果**。

**常用原型继承方式（原文原代码 + 执行过程）**：

```javascript
// 原文原代码，原样保留
var obj = {name: 'sven'};
var A = function() {};
A.prototype = obj;
var a=new A();
a.name // 输出 sven
```

| 步骤 | 执行过程 |
|---|---|
| a | 首先，**尝试遍历对象 a 中的所有属性，但没有找到 `name` 这个属性** |
| b | 查找 `name` 属性的这个请求**被委托给对象 a 的构造器的原型**，它被 **`a.__proto__` 记录着并且指向 `A.prototype`**，而 **`A.prototype` 被设置为对象 `obj`** |
| c | **在对象 obj 中找到了 name 属性** |

**模拟「类」继承自另一个「类」**：

```javascript
// 原文原代码，原样保留
var A = function(){};
A.prototype = {name: 'sven'};

var B = function(){};
B.prototype = new A();

var b = new B();
b.name // 输出sven
```

| 步骤 | 执行过程 |
|---|---|
| a | 首先**遍历对象 b 中的所有属性，但没找到 `name`** |
| b | 查找 `name` 属性的请求**被委托给对象 b 的构造器的原型**，它被 **`b.__proto__` 记录着并且指向 `B.prototype`**，而 **`B.prototype` 被设置为一个通过 `new A()` 创建出来的对象** |
| c | **在该对象中依然没有找到 `name` 属性**，于是**请求被继续委托给这个对象构造器的原型 `A.prototype`** |
| d | **在 `A.prototype` 中找到** |

**追问：如果一直找不到会怎样？**

```javascript
// 原文原代码，原样保留
a.address  // 输出:undefined
```

- 当尝试访问对象 a 的 `address` 属性，而对象 b 和它的构造器的原型上都没有 `address` 属性，**这个请求最终会被传递到构造器原型 `Object.prototype`**。
- `Object.prototype` 也没有 `address` 属性，但 **`Object.prototype` 的原型是 `null`，说明这时候原型链已经没有别的节点了**。
- **所以该请求就到此打住，`a.address` 返回 `undefined`。**

> [!info] 建议复习原书图表：原型链查找过程示意图
> 核心结论：**查找是「先自身属性 → 沿 `__proto__` 逐层委托 → 到 `Object.prototype` → 其原型为 `null` 终止 → 返回 `undefined`」。** 理解这条链，就理解了 JS 全部继承机制；第 4-15 章的所有模式都建立在它之上。

##### 1.4.6 原型继承的未来

- **`Object.create` 创建对象比构造函数创建对象慢**；
- **`Object.create(null)` 可以创建出没有原型的对象。**

> [!note] 实践含义
> `Object.create(null)` 产出的对象**没有 `Object.prototype`**，因此**没有 `toString`、`hasOwnProperty` 等方法**——常被用作**纯净的字典/哈希表**，避免用户数据与原型属性键冲突（参第 3 章 ES6 的 `Map`）。

### 第 2 章 this、call 和 apply

> [!abstract] 本章主线
> 一句话总纲：**`this` 总是指向一个对象，具体指向哪个对象是在「运行时」基于函数的执行环境动态绑定的，而非函数被声明时的环境。**
> 两块：**`this` 的四种指向与「丢失的 this」（2.1）** → **`call`/`apply`/`bind` 与借用方法（2.2）**。
> 本章是第 3 章闭包之后所有模式的另一块地基：**第 9 章命令模式、第 13 章责任链的 `Function.prototype` 扩展全都依赖 `apply`。**

#### 2.1 this

##### 2.1.1 this 指向

**大致分为四种**：

```
① 作为对象的方法调用
② 作为普通函数调用
③ 构造器调用
④ Function.prototype.call 或 Function.prototype.apply 调用
```

###### ① 作为对象的方法调用

**当函数作为对象的方法被调用时，`this` 指向该对象**：

```javascript
// 原文原代码，原样保留
var obj = {
	a: 1,
	getA: function() {
		alert(this == obj); //输出true
		alert(this.a); // 输出1
	}
};
obj.getA();
```

###### ② 作为普通函数调用

**当函数不作为对象的属性被调用时，也就是普通函数调用。此时的 `this` 总是指向全局对象，在 JS 中，这个全局对象是 `window` 对象。**

```javascript
// 原文原代码，原样保留
window.name = 	'globalName';
var getName = function() {
	return this.name;
};
getName();  // 输出globalName
```

**或（更隐蔽的写法——把对象方法赋给变量后再调用）**：

```javascript
// 原文原代码，原样保留
window.name = 	'globalName';
var myObj = {
	name: 'sven',
	getName: function() {
		return this.name;
	}		
}
var getName = myObject.getName;
getName();  // 输出globalName
```

> [!warning] 原文笔误标注
> 上面这段对象声明为 **`myObj`**，但赋值处写的是 **`myObject.getName`**——**应为 `myObj.getName`**。

###### ③ 构造器调用

**通常情况：构造器里的 `this` 指向返回的这个对象**：

```javascript
// 原文原代码，原样保留
var myClass = function() {
	this.name = 'sven';
}
var obj = new MyClass();
alert(obj.name) // 输出sven
```

**例外一：构造器显式返回一个 object 类型对象**

> [!warning] 高频考点
> **当用 `new` 调用构造器时，如果构造器显式返回一个 object 类型对象，那么此次运算结果最终会返回这个对象，而不是之前期待的 `this`。**

```javascript
// 原文原代码，原样保留
var myClass = function() {
	this.name = 'sven';
	return { // 显示返回一个对象
		name: 'anne'
	}
}
var obj = new MyClass();
alert(obj.name) // 输出anne
```

**例外二：返回非对象类型则无影响**

> **如果构造器不显式返回任何数据，或显式返回一个非对象类型的数据，就不会有任何问题。**

```javascript
// 原文原代码，原样保留
var myClass = function() {
	this.name = 'sven';
	return 'anne'; // 返回string
}
var obj = new MyClass();
alert(obj.name) // 输出sven
```

| 构造器返回值 | `new` 的结果 |
|---|---|
| 无 `return` / 返回非对象（如 `'anne'`、`1`、`null`、`undefined`） | **返回 `this`**（输出 `sven`） |
| 返回 object 类型对象（如 `{name:'anne'}`） | **返回该对象**（输出 `anne`） |

> [!warning] 原文笔误标注
> 这三段代码构造器声明为 **`myClass`**（小写 m），而 `new` 时写作 **`new MyClass()`**（大写 M）——**大小写不一致，疑为原文笔误**。

###### ④ `Function.prototype.call` 或 `Function.prototype.apply` 调用

**它们可以动态地改变传入函数的 `this`**：

```javascript
// 原文原代码，原样保留
var obj1 = {
	name: 'sven',
	getName: function() {
		return this.name;
	}		
}

var obj2 = {
	name: 'anne'
};

obj1.getName(); // 输出sven
obj1.getName().call(obj2) // 输出anne
```

> [!warning] 原文笔误标注（重要）
> 最后一行 **`obj1.getName().call(obj2)`** 是**先调用 `getName()` 得到字符串 `'sven'`，再对字符串调 `.call`**——**逻辑上是错的**。
> 按上下文应为 **`obj1.getName.call(obj2)`**（不加括号）。原文照录，理解时请注意。

##### 2.1.2 丢失的 this

**经典案例一：把对象方法赋给变量**

```javascript
// 原文原代码，原样保留
var obj = {
	name: 'sven',
	getName: function() {
		return this.name;
	}		
}
obj.getName(); // 输出sven
var getName2 = obj.getName();
getName2(); // 输出undefined
```

> [!note] 原文解释
> 当调用 `obj.getName` 时，`getName` 方法是**作为 obj 对象的属性被调用**的，此时 **`this` 指向 obj 对象**。
> 当用另一个变量 `getName2` 来引用 `obj.getName` 时，并且调用 `getName2` 时，**此时是普通函数调用，`this` 指向的是全局 window**，所以**执行结果是 `undefined`**。

> [!warning] 严格来说原文此处也有笔误
> 赋值语句写作 **`var getName2 = obj.getName();`**（带括号，等于把返回值 `'sven'` 赋给 `getName2`），随后 `getName2()` 会报「not a function」而非输出 `undefined`。
> **按上下文应为 `var getName2 = obj.getName;`**（不带括号）。理解请以「丢失 this」的结论为准。

**经典案例二：用短函数名代替 `document.getElementById`（非常高频）**

```javascript
// 可行写法（原文原代码，原样保留）
var getId = function(id) {
	return document.getElementById(id);
};
getId('div1');
```

**不可行写法**：

```javascript
// 原文原代码，原样保留
var getId = document.getElementById;
getId('div1');
```

**原因（原文原 HTML 示例）**：

```html
<!-- 原文原代码，原样保留 -->
<html>
	<body>
		<div id="div1">xxx</div>		
	</body>
	<script>
		var getId = document.getElementById;
		getId('div1');
	</script>
</html>
```

> [!note] 原文解释（必背）
> 这段代码**抛出异常**。原因是：**引擎的 `document.getElementById` 内部实现需要用到 `this`**；**这个 `this` 本来被期望指向 `document`**——**当 `getElementById` 方法作为 document 对象的属性被调用时，方法内部的 this 确实是指向 document 的**。
> 但**当用 `getId` 来引用 `document.getElementById` 之后，再调用 `getId`，此时就成了普通函数调用，函数内部的 `this` 指向了 `window`，而不是原来的 `document`**。

**修复方案：用 `apply` 把 `document` 当做 `this` 传入**

```javascript
// 原文原代码，原样保留
document.getElementById = (function(func) {
	return function() {
		return func.apply(document, arguemnts);
	}
})(document.getElementById);
var getId = document.getElementById;
var div = getId('div1');
alert(div.id); // 输出 div1
```

> [!warning] 原文笔误标注
> `func.apply(document, arguemnts)` 中的 **`arguemnts` 应为 `arguments`**；前文中 **`doucment`** 亦为 `document` 的笔误。

> [!tip] 这个 IIFE 加固模式很值得记
> 结构是：**「立即执行函数捕获原方法 `func` → 返回一个包装函数 → 包装函数内 `func.apply(固定的this, arguments)`」**。
> 这正是第 3 章 AOP、第 13 章 AOP 实现责任链的同一个套路。

#### 2.2 call 和 apply

- **ECMAScript 3 给 Function 的原型定义了两个方法**，它们是 **`Function.prototype.call`** 和 **`Function.prototype.apply`**。

##### 2.2.1 call 和 apply 区别

**共同点**：作用**一模一样**，都是动态改变 `this`。
**唯一区别**：**传入参数形式的不同**。

| 方法 | 参数形式 | 示例 |
|---|---|---|
| **`apply`** | 接受**两个参数**：第一个指定函数体内 `this` 对象的指向；**第二个参数为一个带下标的集合**（可以是**数组**，也可以是**类数组**），apply 把这个集合中的**元素**作为参数传递给被调用的函数 | `func.apply(null, [1,2,3])` |
| **`call`** | 传入的参数**数量不固定**；第一个参数同样代表函数体内的 `this` 指向，**从第二个参数开始往后，每个参数被依次传入函数** | `func.call(null, 1, 2, 3)` |

```javascript
// 原文原代码，原样保留
var func = function(a, b, c) {
	alert([a,b,c]); // 输出[1,2,3]
};

func.apply(null, [1,2,3]);
```

> 在这段代码中，参数 1、2、3 **被放在数组中一起传入 func 函数**，它们分别对应 func 参数列表中的 a、b、c。

```javascript
// 原文原代码，原样保留
var function = function(a, b, c) {
	alert([a,b,c]); // 输出[1,2,3]
};
func.call(null, 1,2,3);
```

> [!warning] 原文笔误标注
> 上一段声明写作 **`var function = function(a, b, c)`**——**`function` 是保留字，不能作变量名**，且随后调用的却是 `func`。**按上下文应为 `var func = function(a, b, c)`。**

> [!note] 性能结论（原文给出）
> 当调用一个函数时，**JS 的解释器并不会计较形参和实参在数量、类型以及顺序上的区别**，**JavaScript 的参数在内部就是用一个数组来表示的**。
> **从这意义上来说，`apply` 比 `call` 的使用效率更高**——**不必关心具体有多少参数被传入函数，只要用 apply 一股脑推过去就可以了**。
> 另一句原文结论：**「call 是包装在 apply 上面的语法糖」**。

**第一个参数为 `null` 时的行为**：

> [!warning] 易错点
> **当使用 `call` 或 `apply` 的时候，如果我们传入的第一个参数为 `null`，函数体内的 `this` 会指向默认的宿主对象，在浏览器中则是 `window`。**

```javascript
// 原文原代码，原样保留
var func = function(a, b, c) {
	alert(this === window); // true	
};
func.apply(null, [1,2,3]);
```

> [!note] 版本提示
> 以上为**非严格模式**行为。ES5 严格模式下（见《现代前端技术解析》3.4.1）**`call`/`apply` 的第一个参数将直接传入，不自动封装为对象**；严格模式下传 `null` 则 `this` 为 `null`，不再回退到 `window`。

##### 2.2.2 call 和 apply 的用途

###### 用途一：改变 this 指向

```javascript
// 原文原代码，原样保留
var obj1 = {
	name: 'sven'
};

var obj2 = {
	name: 'anne'
};

window.name = 'window';

var getName = function() {
	alert(this.name);
}

getName();  // 输出: window
getName.call(obj1); // 输出: sven
getName.call(obj2); // 输出: anne
```

> [!note] 原文解释
> 当执行 `getName.call(obj1)` 这句代码时，`getName` 函数体内的 `this` 就指向 `obj1` 对象，所以此处的 `getName` **相当于** `var getName = function(){ alert(obj1.name); }`。

###### 用途二：修正事件回调内部函数的 this

**问题**：假如事件函数有一个内部函数 `func`，在事件内部调用 `func`，**`func` 函数体内的 `this` 就指向了 `window`，而不是预期的 DOM 元素**。

```javascript
// 原文原代码，原样保留
document.getElementById('div1').onclick = function() {
	alert(this.id); // 输出div1
	var func = function() {
		alert(this.id);  // 输出 undefined
	}
	func();
};
```

**用 `call` 修正**：

```javascript
// 原文原代码，原样保留
document.getElementById('div1').onclick = function() {
	alert(this.id); // 输出div1
	var func = function() {
		alert(this.id);  // 输出 div1		
	}
	func.call(this);
};
```

| 位置 | 修正前 `this` | 修正后 `this` |
|---|---|---|
| 外层事件函数 | DOM 元素（输出 `div1`） | DOM 元素 |
| 内层 `func` | **`window`**（输出 `undefined`） | **DOM 元素**（输出 `div1`） |

> [!tip] 延伸
> 现代写法里用**箭头函数**可直接规避这个问题（箭头函数没有自己的 `this`，与外层相同）——见《现代前端技术解析》3.4.2 (6)。

##### 2.2.3 Function.prototype.bind

- **大部分浏览器实现了内置的 `Function.prototype.bind`，用来指定函数内部的 `this` 指向**。也可以**模拟一个 `Function.prototype.bind`**。

```javascript
// 原文原代码，原样保留
Function.prototype.bind = function(context) {
	var self = this; // 保存原函数
	return function() { // 返回一个新的函数
		return self.apply(context, arguments);  // 当执行新函数式，会把之前传入的context当做新函数体内的this
	}
};
var obj = {
	name: 'sven'
};
var func = function() {
	alert(this.name);
}.bind(obj);  // 输出 sven
func();
```

**内部机制（原文逐步解释）**：

1. 通过 `Function.prototype.bind` 来「**包装**」`func` 函数，并**传入一个对象 `context` 作为参数**，**这个 `context` 对象就是想修正的 `this` 对象**；
2. 在 `Function.prototype.bind` 的内部实现中，**先把 `func` 函数的引用保存起来**（`var self = this`），**然后返回一个新的函数**；
3. 当我们执行 `func` 函数时，**实际上执行的是这个刚刚返回的新函数**；
4. 在新函数内部，**`self.apply(context, arguments)` 这句才是执行原来的 `func` 函数，并且指定 `context` 对象为 `func` 函数体内的 `this`**。

> [!note] 与 `call`/`apply` 的区别（呼应第 1 册 3.4.1 (5)）
> - **`bind` 返回一个新函数**，**不立即执行**，可延迟调用；
> - **`call`/`apply` 立即执行**。
> 另：这个模拟版 `bind` **没有处理「预设参数」**（标准 `bind` 的第二批参数会作为绑定函数的前置参数）。

##### 2.2.3 借用其他对象的方法

> [!warning] 原文编号重复标注
> 原文此小节编号**同样是 `2.2.3`**，与前一小节 `Function.prototype.bind` 重复。按内容推断应为 **`2.2.4`**。此处按原文照录编号，不做改写。

**用 `apply` 实现继承（借用构造函数）**：

```javascript
// 原文原代码，原样保留
var A = function(name) {
	this.name = name;
};

var B = function() {
	A.apply(this, arguments);
}

B.prototype.getName = function()  {
	return this.name;
}

var b = new B('sven');
b.getName(); // 输出sven
```

> [!note] 机制解读
> `B` 构造时执行 **`A.apply(this, arguments)`**——**把 A 的函数体在「B 的实例 this」上跑一遍**，于是 `this.name = name` 就写到了 `b` 上。
> 这就是**借用构造函数（constructor stealing）**继承。它与第 1 章 1.4.5 的**原型链继承**是两种不同思路：

| 继承方式 | 做法 | 拿到的是什么 |
|---|---|---|
| **原型链继承**（1.4.5） | `B.prototype = new A()` | 拿到**原型上的属性/方法** |
| **借用构造函数**（本节） | `A.apply(this, arguments)` | 拿到**构造器内部 `this.xxx` 的实例属性** |

> [!question] 自测
> 1. `this` 有哪四种指向？
> 2. `new` 一个构造器时，构造器 `return 'anne'` 与 `return {name:'anne'}` 结果分别是什么？
> 3. `var getId = document.getElementById` 为什么会抛错？怎么修？
> 4. `apply` 与 `call` 传参的区别？为什么说 `apply` 效率更高？
> 5. 传 `null` 作为第一个参数时 `this` 指向谁？
> 6. 手写 `bind` 的核心 4 步？
> 7. `A.apply(this, arguments)` 实现的是哪种继承？

### 第 3 章 闭包和高阶函数

> [!abstract] 本章主线
> 全书最重要的地基章。**闭包**解决「变量能被延续、能被私有化」；**高阶函数**解决「变化的部分可以被抽走」。
> 结构：**闭包（3.1：作用域 → 生命周期 → 更多作用 → 面向对象设计 → 内存管理）** → **高阶函数（3.2：作为参数 → 作为返回值 → AOP → 其他应用）**。
> 后面 12 个模式里，**第 4 章单例、第 5 章策略、第 6 章缓存代理、第 8 章 Event、第 12 章享元**全都直接用 3.1.3 的「封装变量 + 缓存」套路；**第 9 章命令、第 13 章责任链、第 15 章装饰**全都是 3.2.3 的 AOP。

#### 3.1 闭包

##### 3.1.1 变量的作用域

- **变量的作用域 = 变量的有效范围**。
- **当在函数中声明一个变量，并没有带 `var`，这个变量就会是全局变量**，**容易引起冲突**。
- 另一种是**带 `var`，这是局部变量，在函数外访问不到**。

> [!note] 核心机制
> **在 JS 中，函数可以用来创建函数作用域。** 此时，**函数里面可以看到外面的变量，但外面看不到里面**——这是因为**搜索是从内到外沿作用域链逐层向外进行的**。

```javascript
// 原文原代码，原样保留
var a=1;
var func1 = function() {
	var b=2;
	var func2=function() {
		var c= 3;
		alert(b); // 2
		alert(a); // 1
	};
	func2();
	alert(c); // undefined		
};
func1();
```

| 访问 | 结果 | 原因 |
|---|---|---|
| `func2` 内 `alert(b)` | `2` | 内层可看外层 |
| `func2` 内 `alert(a)` | `1` | 沿作用域链继续向外 |
| `func1` 内 `alert(c)` | **`undefined`** | **外层看不到内层** |

> [!warning] 原文笔误标注
> 原文把作用域链的成因写作「**原型模式**的作用链」——**应为「作用域链（scope chain）」**，与第 1 章的原型链不是同一条链，请勿混淆。

##### 3.1.2 变量的生命周期

- **全局变量的生命周期是永久的，除非主动销毁。**
- **函数内 `var` 声明的变量，随函数退出，变量被销毁。**
- **例外（闭包）**：

```javascript
// 原文原代码，原样保留
var func = function() {
	var a = 1;
	return function() {
		a++;
		alert(a);
	}
}
var f=func();
f(); //2
f(); // 3
f();// 4
```

> [!note] 原文解释（必背）
> **当退出时，局部变量 `a` 并没消失。**
> 这是因为当执行 `var f = func();` 时，**`f` 返回一个匿名函数的引用，它可以访问到 `func()` 被调用时的环境，而局部变量 `a` 一直在这个环境中**。
> **这里产生了一个闭包结构，局部变量的生命看起来被延续了。**

###### 经典案例：循环中的闭包（必背）

**需求**：按照索引顺序，点击第 1 个 div 弹出 1，第 2 个弹出 2……

```html
<!-- 原文原代码（错误版本），原样保留 -->
<html>
	<body>
		<div>1</div>
		<div>2</div>
		<div>3</div>
		<div>4</div>
		<div>5</div>
		<script>
			var nodes = document.getElementByTagName("div");
			for (var i=0, len=nodes.length ; i<len ; i++) {
				nodes[i].onclick=function() {
					alert(i);
				}
			}
		</script>
	</body>
</html>
```

> [!warning] 结果：无论点哪个，都弹出 5
> **原因**：**div 节点的 onclick 是异步触发的**，**当事件触发时，for 循环已经结束，此时变量 `i` 的值就是 5**。
> 所以 div 在 onclick 事件函数中**顺着作用域链从内到外查找变量 `i` 时，查找到的值总是 5**。

**解决方法：用闭包把每次循环的 `i` 值都封闭起来**

```javascript
// 原文原代码，原样保留
var nodes = document.getElementByTagName("div");
for (var i=0, len=nodes.length ; i<len ; i++) {
	(function(i) {
		nodes[i].onclick=function() {
			alert(i);
		}
	})(i);
}
```

> **在闭包帮助下，把每次循环的 `i` 值都封装起来**——当在事件函数中顺着作用域链从内到外查找变量 `i` 时，**会先找到被封闭在闭包中的 `i`**。

**IIFE 写法说明**：

```javascript
// 这种方式表示声明一个匿名函数，第二个 () 表示并执行它
(function() {...})()
```

> [!warning] 原文笔误标注
> 两处 `document.getElementByTagName` **应为 `document.getElementsByTagName`**（缺 `s`）。
> 另：现代写法用 `let` 声明 `i` 即可天然解决（块级作用域），见《现代前端技术解析》3.4.2 (1)。

##### 3.1.3 闭包的更多作用

###### 作用一：封装变量

**闭包可以帮助把一些不需要暴露在全局的变量封装成「私有变量」。**

**原始版本（无缓存，每次都算）**：

```javascript
// 原文原代码，原样保留
var mult = function() {
	var a = 1;
	for (var i=0, l=arguments.length; i<l ; i++) {
		a = a*arguemnts[i];
	}
	return a;
}
```

> `mult` 函数接收 number 类型参数并返回它们的乘积。**对于相同的参数来说，每次都进行计算是一种浪费，可以加入缓存机制来提高函数的性能。**

**版本一：外部 `cache`（全局变量）**：

```javascript
// 原文原代码，原样保留
var cache = {},
var mult = function() {
	var args = Array.prototype.join.call(arguments, ',');
	if (cache[args]) {
		return cache[args];
	}
	var a = 1;
	for (var i=0, l=arguments.length; i<l ; i++) {
		a = a*arguemnts[i];
	}
	return cahce[args] = a;
};
alert(mult(1,2,3)); // 6
alert(mult(1,2,3)); // 6
```

**版本二：把 `cache` 封装进 `mult` 内部（闭包）**：

```javascript
// 原文原代码，原样保留
var mult = (function() {
	var cache  = {};
	return function() {
		var args = Array.prototype.join.call(arguments, ',');
		if (cache[args]) {
			return cache[args];
		}
		var a = 1;
		for (var i=0, l=arguments.length; i<l ; i++) {
			a = a*arguemnts[i];
		}
		return cahce[args] = a;
    }
})();
```

> [!note] 重构理由（原文原话）
> **由于 `cache` 仅仅在 `mult` 中使用，与其让变量 `cache` 暴露在全局作用域下，不如把它封装到 `mult` 内部。**

**版本三：提炼出小函数 `calculate`，并用闭包封装**：

```javascript
// 原文原代码，原样保留
var mult = (function() {
	var cache  = {};
	var caculate = function() {
		var a = 1;
		for (var i=0, l=arguments.length; i<l ; i++) {
			a = a*arguemnts[i];
		}
		return a;
	}
	
	return function() {
		var args = Array.prototype.join.call(arguments, ',');
		if (cache[args]) {
			return cache[args];
		}
		return cache[args] = caculate.apply(null, arguments);
    }
})();
```

> [!tip] 原文的重构原则（很有价值）
> **提炼函数是重构的一种方式**——如果在一个大函数中有一些代码块能独立出来，常常**把代码块封装在独立的小函数里，利于复用**。
> **如果这些小函数不需要在其他地方使用，最好用闭包把它们封装。**

> [!warning] 原文笔误标注（本段集中出现）
> 1. **`arguemnts`** 应为 **`arguments`**（多处）。
> 2. **`cahce`** 应为 **`cache`**（版本一、版本二的 `return cahce[args] = a;`）。
> 3. 版本一开头 **`var cache = {},`** 用的是**逗号**，**应为分号 `;`**。
> 4. 函数名 **`caculate`** 应为 **`calculate`**（少一个 `l`）。
> 5. 版本三用 **`caculate.apply(null, arguments)`** 调用，注意此处 `arguments` 是**返回出去的那个函数的 arguments**，而 `calculate` 内部又用自己的 `arguments`——二者一致，逻辑成立。
> 以上均按原文照录，理解时请按正确拼写。

###### 作用二：延续局部变量的寿命

**问题场景：`img` 上报丢失**

```javascript
// 原文原代码，原样保留
var report = function(src) {
	var img = new Image();
	img.src = src;
};
report('http://xxx.com/getUserInfo');
```

> [!warning] 易错点（原文原话）
> **在一些低版本浏览器中，`report` 函数并不是每次都成功发起 HTTP 请求。**
> **丢失数据的原因是：`img` 是 `report` 函数中的局部变量，当 `report` 函数的调用结束后，`img` 局部变量随即被销毁**，**或许此时还没来得及发出 HTTP 请求，所以此请求会丢失掉**。

**解决：把 `img` 变量用闭包封装（用数组持有引用）**

```javascript
// 原文原代码，原样保留
var report = (function() {
	var imgs = [];
	return function(src) {
		var img = new Imag();
		imgs.push(img);
		img.src = src;
	}
})();
```

> [!note] 原理
> `imgs` 数组被闭包持有，**每个 `img` 被 push 进去后就一直被引用，不会被销毁**，从而保证 HTTP 请求有机会发出去。

> [!warning] 原文笔误标注
> **`new Imag()` 应为 `new Image()`**（缺 `e`）。

##### 3.1.4 闭包和面向对象设计

> [!abstract] 核心论断（必背）
> **过程与数据的结合是形容面向对象中的「对象」经常使用的表达——对象以方法的形式包含了过程，而闭包则是在过程中以环境的形式包含了数据。**
> **通常，面向对象思想用闭包也能实现。**

**写法一：闭包版**：

```javascript
// 原文原代码，原样保留
var extent = function() {
	var value = 0;
	return {
		call: function() {
			value++;			
		}
	};
}
var extent = extent();
extent.call(); // 1
extent.call(); // 2
extent.call(); // 3
```

**写法二：对象字面量版（原文给出的对照）**：

```javascript
// 原文原代码，原样保留
var extent =  {
	var value = 0;
	call: function() {
		this.value++
	}
}
extent.call(); // 1
extent.call(); // 2
extent.call(); // 3
```

**写法三：构造器 + 原型版**：

```javascript
// 原文原代码，原样保留
var Extent = function() {
	this.value = 0;
}
Extent.prototype.call = function() {
	this.value++;
}
var extent = new Extent();
extent.call(); // 1
extent.call(); // 2
extent.call(); // 3
```

> [!warning] 原文笔误标注（重要）
> **写法二语法错误**：对象字面量里不能用 `var value = 0;` 声明属性，**应为 `value: 0,`**。原文照录，请勿照抄。
> 另：`extent.call()` 的注释写「输出 1/2/3」，但严格来说**代码本身并没有 `console.log` 输出**——注释表达的是 `value` 累加后的值。

**三种写法对照**：

| 写法 | 数据放在哪 | 私有性 |
|---|---|---|
| 闭包版 | **闭包环境里的局部变量 `value`** | **真正私有**，外部无法访问 |
| 对象字面量版 | 对象属性 `value` | 公开 |
| 构造器 + 原型版 | 实例属性 `this.value` | 公开 |

##### 3.1.5（语料缺失）

> [!warning] 语料缺失标注
> 编号从 **3.1.4** 直接跳到 **3.1.6**，**未见 3.1.5 小节**。此处不做补写。

##### 3.1.6 闭包与内存管理

**要点一：手动解除引用**

- **局部变量本应该在退出时候解除引用**，但**如果局部变量被封闭在闭包形成的环境中，那么这个局部变量就能一直生存下去**。
- **如果将来要回收这些变量，手动设置为 `null`。**

**要点二：循环引用与内存泄露（重点）**

> [!warning] 高频考点
> **闭包使用时容易形成循环引用**——**如果闭包的作用域链中保存着一些 DOM 节点，可能造成内存泄露**。

**原因（原文给出的历史机制，必背）**：

1. **在 IE 中，DOM 的实现使用 C++ 以 COM 对象实现**；
2. **而 COM 对象的垃圾回收机制使用「引用计数」策略**；
3. **在该策略下，如果两个对象形成循环引用，那么这两个对象都无法回收**。

**解决办法**：**将循环引用中的变量设置为 `null`**——**此时垃圾回收器下次运行时，就会收集这些值并回收它们的内存**。

> [!note] 时代背景
> 这段描述针对的是 **IE（尤其是 IE6/7）的 COM 引用计数**问题。现代浏览器普遍使用**标记-清除**算法，单纯的闭包引用 DOM 通常能被正确回收；但**「事件监听未解绑 + DOM 被移除」**仍是真实泄露源。

> [!info] 建议复习原书图表：闭包与内存管理/循环引用示意图
> 核心结论：**「闭包 → 作用域链 → 持有 DOM 节点 → DOM 又持有事件处理函数」形成环**；在引用计数策略下环内对象计数永不为 0 → 无法回收。**破解方式就是主动把环上的某个引用置为 `null`。**

#### 3.2 高阶函数

**定义（两个条件满足其一即可）**：

```
① 函数可以作为参数被传递
② 函数可以作为返回值输出
```

> **JavaScript 中的函数满足该条件。**

##### 3.2.1 函数作为参数传递

> [!note] 核心思想（与第 1 章多态同源）
> **当函数作为参数传递，代表可以抽离一部分容易变化的业务逻辑，把这部分业务逻辑放在函数参数中**，这样**就可以分离代码中不变和可变的部分**。其中一个重要的场景就是**回调函数**。

###### 应用一：回调函数

- **在 ajax 异步请求中，回调函数经常使用**：想在 ajax 请求返回后做一些事情，但又**不知道请求返回时间**，**最常见的方案就是把 `callback` 函数当做参数传入发起 ajax 请求的方法中，待请求完成后执行 `callback` 函数**。
- **更广义的用法**：**当一个函数不适合执行一些请求时，也可以把这些请求封装成一个函数，并把它作为参数传递给另外一个函数，「委托」给另一个函数执行**。

**重构对照：创建 100 个 div 并隐藏**

```javascript
// 原文原代码（重构前），原样保留
var appendDiv = function() {
	for (var i=0 ; i<100 ; i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
		div.style.display = 'none';
	}
};
appendDiv();
```

> [!warning] 为什么不好
> **`appendDiv` 成了一个难以复用的函数**，因为 **`div.style.display = 'none';` 硬编码**在里面。

**重构后：把 `div.style.display = 'none';` 抽出来，用回调函数形式传入**：

```javascript
// 原文原代码（重构后），原样保留
var appendDiv = function(callback) {
	for (var i=0 ; i<100 ; i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
		if (typeof callback === 'function') {
			callback(div);
		}
	}
};
appendDiv(function(node) {
	node.style.display = 'none';
});
```

| 对比 | 重构前 | 重构后 |
|---|---|---|
| 隐藏逻辑 | **硬编码**在函数体内 | **由调用方通过 callback 传入** |
| 复用性 | 差 | 高（想改成红色就传另一个 callback） |

###### 应用二：`Array.prototype.sort`

- **`Array.prototype.sort` 接受一个函数当做参数，这个函数封装了数组元素的排序规则。**
- **目的（对数据排序）是不变部分**；**使用什么规则去排序，则是可变部分**。**把可变部分封装在函数里，动态传入 `Array.prototype.sort`。**

```javascript
// 原文原代码，原样保留
// 从小到大
[1,4,3].sort(function(a,b) {
	return b-a;
})
```

> [!warning] 原文笔误标注
> 注释写「**从小到大**」，但比较函数 `return b - a;` 是**从大到小**（降序）。**注释与代码矛盾**，此处显式标注，不要替它圆过去。

##### 3.2.2 函数作为返回值输出

> [!note] 核心思想
> **让函数返回一个可执行的函数，意味着运算过程是可延续的。**

###### 应用一：判断数据类型

- 一般的判断方式是看**有没有 `length` 属性、有没有 `sort` 方法**等；**但更好的方法是用 `Object.prototype.toString` 来计算**。
- **`Object.prototype.toString.call(obj)` 返回一个字符串**，例如 **`Object.prototype.toString.call([1,2,3])` 总是返回 `"[object Array]"`**。

```javascript
// 原文原代码，原样保留
var isString = function(obj) {
	return Object.prototype.toString.call(obj) === '[object String]';
}
var isArray = function(obj) {
	return Object.prototype.toString.call(obj) === '[object Array]';
}
```

**发现这些函数大部分实现相同，为了避免多余代码，抽象成 `isType`**：

```javascript
// 原文原代码，原样保留
var isType = function(type) {
	return function(obj) {
		return Object.prototype.toString.call(obj) === '[object '+type+']';
	}
}
```

则：

```javascript
var isString = isType('String');
var isArray = isType('Array');
// 判断是否为数组
isArray([1,2,3]);
```

**还可以批量注册这些函数**：

```javascript
// 原文原代码，原样保留
var Type = {};
for (var i=0, type; type=['String', 'Array', 'Number'][i++];) {
	(function(type) {
		Type['is'+type] = function(obj) {
			return Object.prototype.toString.call(obj) === '[object '+type+']';
		}
	})(type);
};
Type.isArray([]); //输出true
Type.isString([]); // 输出false
```

> [!warning] 注意这里的 IIFE
> 循环内又用了一个 **IIFE 把 `type` 封闭进闭包**（`(function(type){...})(type)`）——否则所有 `Type['is'+type]` 都会引用同一个循环变量，最终全变成 `Number`。这正是 3.1.2 那个「点击 div 弹出 5」的同类问题。

> [!warning] 原文笔误标注
> 原文写「`Object.prototype.toString.call("str")` 总是返回 **`"[Object string]"`**」——**大小写有误**，规范返回值是 **`"[object String]"`**（小写 `object`、大写 `String`）。后面 `isString` 里写的 `'[object String]'` 才是对的，**前后不一致**。

##### 3.2.3 高阶函数实现 AOP

**AOP（面向切面编程）**：**把一些与核心业务逻辑模块无关的功能抽离出来，之后再动态植入业务逻辑中。**

> [!note] 在 JS 中的含义
> **在 JS 中实现 AOP，指把一个函数「动态织入」另一个函数中，可通过 `Function.prototype` 实现。**

```javascript
// 原文原代码，原样保留
Function.prototype.before = function(beforefn) {	
	var _self = this; // 保存原函数的引用
	return function() { // 返回了包含原函数和新函数的"代理"函数 
		beforefn.apply(this, arguments); // 执行新函数，修正this
		return _self.apply(this, arguments); // 执行原函数
	}
};

Function.prototype.after = function(afterfn) {	
	var _self = this; 
	return function() { 
		var ret = _self.apply(this, arguments);
		afterfn.apply(this, arguments);
		return ret;
	}
};

var func = function() {	
	alert('2');
};

func = func.before(function() {
	alert('1');
}).after(function() {
	alert('3');
});

func();
```

| 阶段 | 执行顺序 | 返回值处理 |
|---|---|---|
| `before` | **先执行新函数 `beforefn`**，再执行原函数 | 返回**原函数的返回值** |
| `after` | **先执行原函数**，再执行新函数 `afterfn` | **先存 `ret`，执行完 afterfn 后返回 `ret`** |

> [!note] 执行结果
> 上面的 `func()` 依次弹出 **`1 → 2 → 3`**。

> [!warning] 两个细节
> 1. 两个方法都用 **`apply(this, arguments)`**——**保留了原函数的 `this` 与全部参数**，这是 AOP 能无缝织入的关键。
> 2. **`before` 与 `after` 都返回新函数**，所以可以**链式调用**（`func.before(...).after(...)`）。
> 3. **`after` 里 `afterfn` 的返回值被丢弃**，返回的是原函数的 `ret`——这一条常被忽略。

> [!tip] 全书伏笔
> **第 15 章装饰模式**就是这个 AOP 的直接应用；**第 13 章责任链**也有 AOP 实现版本；**第 5 章策略模式**的「表单校验」也可以用 `before` 织入。

##### 3.2.4 高阶函数的其他应用

###### (1) currying（柯里化）

**定义（必背）**：**一个 currying 函数首先会接受一些参数；接受了这些参数后，该函数并不会立即求值，而是继续返回另一个函数，刚才传入的参数都在函数形成的闭包中被保存起来。待到函数被真正需要求值时，之前传入的所有参数都会被一次性用于求值。**

**例：计算每月开销**

```javascript
// 原文原代码（朴素版本），原样保留
var monthlyCost = 0;
var cost = function(money) {
	monthlyCost += money;
};
cost(100);  //第一天
cost(200); //第二天
cost(300); //第三天
```

> **并不关心每天花多少钱，只关心月底一共多少钱。** 如果在**每月前 29 天只保存好当前的开销，直到第 30 天才进行求值计算**——

```javascript
// 原文原代码（手写版），原样保留
var cost = (function(){
	var args = [];
	return function() {
		if (arguments.length  === 0) {
			var money = 0;
			for (var i = 0 , l=args.length ; i<l ; i++) {
				money += args[i];
			}
			return money;
		} else {
			[].push.apply(args, arguments);
		}
	}
})();
cost(100); // 未这正请值
cost(200); // 未这正请值
cost(300); // 未这正请值
cost(); // 这正求值
```

> [!note] 原文定性
> `cost` 函数**不算是一个 currying 函数的完整实现，但有助于理解**。

**通用 `currying` 函数**：**它接受一个参数，即要被 currying 的函数**。

```javascript
// 原文原代码，原样保留
var currying = function(fn) {
	var args = [];
	return function() {
		if (arguments.length  === 0) {
			return fn.apply(this, args);
		} else {
			[].push.apply(args, arguments);
			return arguments.callee;
		}
	}
};
```

**被柯里化的 `cost`（原文给出两种写法）**：

```javascript
// 写法一：闭包持有 money（原文原代码，原样保留）
var cost = (function(){
	var money = 0;
	return function() {		
		for (var i = 0 , l=arguments.length ; i<l ; i++) {
			money += arguments[i];
		}
		return money;	
	}
})();

// 写法二：普通函数（原文原代码，原样保留）
var cost = function() {	
	var money = 0;	
	for (var i = 0 , l=arguments.length ; i<l ; i++) {
		money += arguments[i];
	}
	return money;	
}

var cost = currying(cost); // 转换成currying函数
cost(100); // 未这正请值
cost(200); // 未这正请值
cost(300); // 未这正请值
cost(); // 这正求值
```

> [!warning] 原文笔误标注
> 注释「**未这正请值 / 这正求值**」应为「**未真正求值 / 真正求值**」。

**关键点解读**：

| 机制 | 说明 |
|---|---|
| **`arguments.length === 0`** | **约定的「求值信号」**——不传参数就触发真正计算 |
| **`[].push.apply(args, arguments)`** | 借用数组的 `push` 把参数收集进闭包里的 `args`（正是 2.2 节「借用其他对象的方法」的应用） |
| **`return arguments.callee`** | 返回**当前这个函数自身**，从而支持链式 `cost(100)(200)(300)()` 的写法 |
| **`var cost = currying(cost)`** | 用柯里化后的函数**覆盖**原 `cost` |

> [!warning] 注意
> `arguments.callee` 在**严格模式下被禁用**（见《现代前端技术解析》3.4.1），现代实现应改成**具名函数表达式**。

###### (2) uncurrying

> [!note] 出发点（呼应第 1 章鸭子类型）
> **在 JS 中，当调用一个对象某个方法时，其实不用关心该对象原本是否被设计为拥有某个方法，这是动态语言的特点。**
> 同理，**一个对象也未必只能使用它自身的方法**——那么有什么办法可以让对象去**借用一个原本不属于它的方法**？

**方法一：用 `call`/`apply` 直接借**：

```javascript
// 原文原代码，原样保留
var obj1 = {
	name: 'sven'
};
var obj2 = {
	getName: function() {
		return this.name;
	}
};
obj2.getName.call(obj1); // 输出sven
```

**方法二：让类数组借用 `Array.prototype` 方法**：

```javascript
// 原文原代码，原样保留
(function() {
	Array.prototype.push.call(arguments, 4); // arguments借用Array.prototype.push方法
})(1,2,3);
```

> [!note] 泛化原理
> **`Array.prototype` 原本只能用来操作 array 对象**，但**用 `call` 和 `apply` 可以把任意对象（必须有 `length` 属性）当作 `this` 传入某个方法**——这样一来，**方法中用到 `this` 的地方就不再局限于原来规定的对象，而是加以泛化并得到广泛使用**。

**方法三：把泛化 `this` 的过程提取出来 —— `uncurrying`**：

```javascript
// 原文原代码，原样保留
Function.prototype.uncurrying = function() {
	var self = this; // self此时是Array.prototype.push
	return function() {
		console.log(arguments); // 输出Arguemnts[3], 4
		var obj = Array.prototype.shift.call(arguments); // obj是[1,2,3]		
		return self.apply(obj, arguments);  // 相当于Array.prototype.push.apply(obj, 4);
	}
}
```

**使用方式**：

```javascript
// 原文原代码，原样保留
// 在类数组对象arguments借用Array.prototype的方法之前，
// 先把 Array.prototype.push.call 这句代码转换为一个通用的 push 函数：
var push = Array.prototype.push.uncurrying();
(function() {
	push(arguments, 4);
	alert(arguments); //1,2,3,4
})(1,2,3);
```

> **通过 uncurrying，`Array.prototype.push.call` 转换为一个通用的 push 函数。这样一来，push 函数的作用就跟 `Array.prototype.push` 一样了，不仅仅局限于只能操作 array 对象了。**

**批量复制（一次性把 `Array.prototype` 上的方法「复制」到 `Array` 上）**：

```javascript
// 原文原代码，原样保留
for (var i=0, fn, arg=['push', 'shift', 'forEach']; fn=ary[i++]; ) {
	Array[fn] = Array.prototype[fn].uncurrying();
};
var obj = {
	"length":3, 
	"0":1,
	"1":2
}
Array.push(obj,4);
Array.forEach(obj, function(i, n) {
});
```

**`uncurrying` 的另一种实现（更简洁）**：

```javascript
// 原文原代码，原样保留
Function.prototype.uncurrying = function() {
	var self = this;
	return function() {
		return Function.prototype.call.apply(self, arguments);
	}
}
```

> [!warning] 原文笔误标注（本段较多）
> 1. 批量复制的 for 循环：初始化 **`arg=[...]`**，判断里却用 **`fn=ary[i++]`**——**`arg` 与 `ary` 不一致，应为同一个变量**（按上下文应为 `ary`）。
> 2. 注释「`console.log(arguments); // 输出Arguemnts[3], 4`」中的 **`Arguemnts`** 应为 **`Arguments`**。
> 3. 注释「相当于 `Array.prototype.push.apply(obj, 4)`」——**`apply` 的第二个参数应为数组或类数组**（如 `[4]`），写作 `apply(obj, 4)` 严格来说会报错；语义上指 `push` 被调用时参数是 `4`。

###### (3) 函数节流

**为什么需要**：JS 函数大多数情况下是由用户主动触发，**但是有些场景也可能频繁触发，导致性能问题**。例如：

| 场景 | 说明 |
|---|---|
| **`window.onresize` 事件** | 当浏览器窗口被拖动改变时，会触发；**如果在这个函数里加入跟 DOM 节点相关的操作，DOM 节点操作会消耗很大性能，导致浏览器卡顿** |
| **`mousemove` 事件** | 给一个 div 绑定该事件，**当 div 拖动时，也会频繁触发** |
| **上传进度** | **对上传进度频繁扫描** |

**原理**：对上述 `window.onresize` 事件，**假如要打印窗口大小，通过拖拽时，打印窗口的工作 1 秒进行了 10 次，其实 1 秒 2、3 次就行**，**需要忽略掉一些事件请求**，**比如确保 500ms 只打印一次**。
**实现手段**：**需要使用 `setTimeout` 完成**——**将即将被执行的函数用 `setTimeout` 延迟一段时间执行**，**如果该延迟执行还没完成，则忽略接下来的该函数请求**。

```javascript
// 原文原代码，原样保留
var throttle = function(fn, interval) {
	var _self = fn,// 保存需要被延迟调用的函数
		timer, // 定时器
		firstTime = true; // 是否第一次调用
	return function() {
		var args = arguments;
			_me = this;
		if (firstTime) { // 第一次调用，不需要延迟执行，直接调用
			_self.apply(_me, args);
			return firstTime = false;
		}
		if (timer) { // 如果定时器还在，说明上一次延迟执行还没完成
			return false;
		}
		timer = setTimeout(function() {
			clearTimeout(timer);
			timer = null;
			_self.apply(_me, args);
		}, interval || 500);				
	};
};
// 调用
window.onresize = throttle(function() {
	console.log(1);
}, 500);
```

| 变量 | 作用 |
|---|---|
| **`_self`** | 保存需要被延迟调用的函数 `fn` |
| **`timer`** | 定时器句柄；**`if (timer) return false;` 就是「忽略接下来的请求」** |
| **`firstTime`** | **第一次调用不需要延迟执行，直接调用**，之后置为 `false` |
| **`interval \|\| 500`** | **默认间隔 500ms** |
| **`_me`** | 保存 `this`；**注意原文写作 `_me = this;` 前面是分号而非逗号——这里实际上会创建一个全局变量 `_me`**（非严格模式下）。理解时按「保存 this」即可 |

> [!warning] 易错点分析（原文代码的隐含问题）
> 1. `var args = arguments; _me = this;` —— **`_me` 未加 `var`，是隐式全局**（应为 `var args = arguments, _me = this;`）。
> 2. `return firstTime = false;` —— 返回的是 `false`，同时**把 firstTime 置为 false**（赋值表达式的返回值）。
> 3. 这个 throttle 是**「第一次立即执行 + 之后每 interval 最多一次」**的节流（throttle），不是「最后一次延迟执行」的防抖（debounce）——二者常被混淆。

###### (4) 分时函数

**问题场景**：某些用户调用的函数影响性能——例如 **WebQQ 中的好友列表**，**如果好友多，一个好友用一个节点表示，则页面需要渲染很多节点**。**在短时间往 DOM 添加大量节点会使浏览器吃不消**，**看到的结果就是浏览器卡顿**。

```javascript
// 原文原代码（问题版本），原样保留
var ary = [];
for (var i=0 ; i<=1000 ; i++) {	
   ary.push(i); 
}

var renderFriendList = function(data) {
	for (var i=0, l=data.length; i<l ;i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
	}
};
renderFriendList(ary);
```

**解决：`timeChunk` 函数，让创建节点的工作分批进行**——**比如把 1 秒钟创建 1000 个节点，改为 200 毫秒创建 8 个节点**。

```javascript
// 原文原代码，原样保留
// count表示每一批创建节点的数量，fn创建节点逻辑，ary创建节点需要用到的数据
var timeChunck = function(ary, fn, count) {
	var obj, t;
	var len = ary.length;
	var start = function() {
		for (var i=0 ; i<Math.min(count||1, arg.length); i++) {
			var obj = ary.shift();
			fn(obj);
		}
	};
	
	return function() {
		t = setInterval(function() {
			if (ary.length == 0) { // 如果节点全部被创建好
				return clearInterval(t);
			}
			start();
		}, 200); // 分批执行的时间间隔
	}
}
```

**调用（每一批只创建 8 个节点）**：

```javascript
// 原文原代码，原样保留
var ary = [];
for (var i=0 ; i<=1000 ; i++) {	
   ary.push(i); 
}
var renderFriendList = timeChunck(ary, function() {
	for (var i=0, l=data.length; i<l ;i++) {
		var div = document.createElement('div');
		div.innerHTML = i;
		document.body.appendChild(div);
	}
}, 8);
renderFriendList();
```

| 参数 | 含义 |
|---|---|
| **`ary`** | 创建节点需要用到的数据 |
| **`fn`** | 创建节点的逻辑（**每个数据项执行一次**） |
| **`count`** | **每一批创建节点的数量** |
| **`200`（硬编码）** | **分批执行的时间间隔（毫秒）** |
| **`Math.min(count\|\|1, arg.length)`** | 取「每批数量」与「剩余数量」的较小值，**防止越界** |

> [!warning] 原文笔误标注（本段严重）
> 1. 函数名：定义处为 **`timeChunck`**，调用处也是 `timeChunck`，但小节标题写作 **`timeChunk`**——**原文自身不一致**，此处按定义处照录。
> 2. `Math.min(count||1, arg.length)` 中的 **`arg`** 未定义，**应为 `ary`**。
> 3. 调用处的 `fn` 写作 **`function()`**（**无参数**），却被传入 **`function(i, n)`** 风格的内部使用；且函数体里用 **`data.length`**，而外层参数名是 `ary`、回调参数是 `obj`——**变量名前后不一致，示例代码无法直接运行**。
> 4. 按注释「fn 创建节点逻辑」+ `fn(obj)` 的调用方式，**回调应形如 `function(n){ var div = document.createElement('div'); div.innerHTML = n; document.body.appendChild(div); }`**。
> 以上均显式标注，不做替原文圆场的改写。

> [!note] 与节流的区别
> **节流（throttle）** = 「同样的操作，忽略掉多余的请求」；**分时（timeChunk）** = 「总量不变，把一次做完改成分批做」。前者减少工作量，后者只改变节奏。

###### (5) 惰性加载函数

**背景**：**因为浏览器实现差异，一些嗅探工作不可避免**。比如要在各个浏览器中都能通用的事件绑定函数 `addEvent`。

**版本一：每次调用都判断（有性能浪费）**：

```javascript
// 原文原代码，原样保留
var addEvent = function(elem, type, handler) {
	if (window.addEventListener) {
		return elem.addEventListener(type, handler, false);
	} 
	if (window.attachEvent) {
		return elem.attachEvent('on'+type, handler);
	} 	
}
```

> **这个函数的缺点是：每次调用都执行 if 分支。**

**版本二：把嗅探提前到代码加载时（IIFE 一次判断）**：

```javascript
// 原文原代码，原样保留
var addEvent = (function() {
	if (window.addEventListener) {
		return function(elem, type, handler) {
			elem.addEventListener(type, handler, false);
		}
	} 
	if (window.attachEvent) {
		return function(elem, type, handler) {
			elem.attachEvent('on'+type, handler);
		}
	} 	
})();
```

> [!warning] 仍有缺点
> **如果从头到尾都没用过 `addEvent` 函数，则这次嗅探是多余的**（页面加载时就白做了一次判断）。

**版本三：惰性载入方案（最优）**：

> [!note] 机制
> **`addEvent` 依然被声明为一个普通函数，在函数里依然有一些条件分支**；**但在第一次进入条件分支后，在函数内部会重写这个函数**——**重写之后的函数就是我们期望的 `addEvent`**，**下次再进入 `addEvent` 函数的时候，`addEvent` 里不再存在条件分支**。

```javascript
// 原文原代码，原样保留
var addEvent = function(elem, type, handler) {
	if (window.addEventListener) {
		addEvent = function(elem, type, handler) {
			elem.addEventListener(type, handler, false);
		}
	} 
	if (window.attachEvent) {
		addEvent = function(elem, type, handler) {
			elem.attachEvent('on'+type, handler);
		}
	} 	
	addEvent(elem, type, handler);
};
var div = document.getElementById('div1');
addEvent(div, 'click', function() {
	alert(1);
});
addEvent(div, 'click', function() {
	alert(2);
});
```

**三个版本对比**：

| 版本 | 嗅探时机 | 缺点 |
|---|---|---|
| 一：函数内 if | **每次调用都判断** | 重复判断，浪费 |
| 二：IIFE 预判断 | **代码加载时** | **若从未使用则白判断一次** |
| 三：惰性载入 | **第一次调用时，之后自我重写** | **最优**：只在真正用到时才判断一次，之后无分支 |

> [!question] 自测
> 1. 闭包形成的两个条件？为什么 `f()` 连续调用 `a` 会累加？
> 2. 循环绑定事件弹出 5 的原因与两种修复方式？
> 3. `mult` 三个版本的演进逻辑（为什么要提炼 `calculate`）？
> 4. `img` 上报为什么会丢？怎么修？
> 5. 闭包导致内存泄露的机制（IE COM + 引用计数）？怎么破解？
> 6. 高阶函数的两个定义条件？`sort` 的不变部分与可变部分分别是什么？
> 7. 手写 `before` / `after`（AOP）？`after` 返回的是谁的返回值？
> 8. currying 的定义？通用 `currying` 里 `return arguments.callee` 的作用？严格模式下有什么问题？
> 9. uncurrying 解决什么问题？「必须有 length 属性」这个前提为什么重要？
> 10. throttle 的三个关键变量？默认间隔多少？它和 debounce 的区别？
> 11. timeChunk 的参数含义与分批间隔？
> 12. 惰性载入相比 IIFE 预判断好在哪里？

## 第二部分 设计模式逐个击破

### 第 4 章 单例模式

> [!abstract] 本章主线
> 开篇场景：**登录悬浮框是唯一的，无论单击多少次登录按钮，这个悬浮框只会被创建一次**——**那么适合单例**。
> 六节递进：**4.1 用变量标记实现 → 4.2 透明的单例模式 → 4.3 用代理实现（分离职责）→ 4.4 JS 中的单例（命名空间 + 闭包私有变量）→ 4.5 惰性单例 → 4.6 通用的惰性单例（`getSingle`）**。
> 全章真正的落点是 **4.6**：**把「管理单例」的 invariant 逻辑抽出来，把「创建对象」的 variant 逻辑作为参数 `fn` 传进去**——这正是第 1 章「把不变的和可变的分离」的又一次应用。

#### 4.1 实现单例

**做法**：**用一个变量标记当前类是否已经创建过某个对象，如果是，直接返回已创建的对象实例。**

**版本一：`instance` 挂在构造器上**：

```javascript
// 原文原代码，原样保留
var Singleton = function(name) {
	this.name = name;
	this.instance = null;
};

Singleton.prototype.getName = function() {
	alert(this.name);
};

Singleton.getInstance =function(anme) {
	if (!this.instance) {
		this.instance = new Singleton(name);
	}
	return this.instance;
}
var a = Singleton.getInstance('sven1');
var b = Singleton.getInstance('sven2');
alert(a==b) //true
```

**版本二：用 IIFE + 闭包 `instance`（另一种实现）**：

```javascript
// 原文原代码，原样保留
var Singleton = function(name) {
	this.name = name;
};

Singleton.prototype.getName = function() {
	alert(this.name);
};

Singleton.getInstance = (function(anme) {
	var instance = null;
	return function(name) {
		if (!this.instance) {
			this.instance = new Singleton(name);
		}
		return this.instance;		
	}
})();
```

> [!warning] 原文笔误标注（本段集中出现，务必留意）
> 1. 形参写作 **`anme`**，应为 **`name`**（两处）。
> 2. 版本一 `this.instance = new Singleton(name)` 中用的 **`name`** 是**全局/外层变量**，不是形参 `anme`——**形参拼写错导致此处实际引用的是 `window.name`**。
> 3. 版本一里 `this.instance = null;` 写在**构造器内部**——这意味着**每 `new` 一个实例就会把 `instance` 重置为 null**，逻辑上有问题；`instance` 更应作为**静态属性**挂在构造器上。
> 4. 版本二的 IIFE 参数 `(function(anme){...})()` **实际没有传参**，`anme` 恒为 `undefined`，且内部 `if (!this.instance)` 用的 `this` 在普通函数调用下指向 **`Singleton` 函数对象**（因为是 `Singleton.getInstance()` 调用，`this` 即 `Singleton`）——**能跑通但语义混乱**。
> 以上按原文照录，理解时请以「用一个变量缓存实例」的核心思想为准。

> [!note] 这个版本的两大缺陷（引出后文）
> 1. **不透明**：用户必须知道要用 `Singleton.getInstance()` 才能拿到单例，而不是 `new Singleton()`。→ 引出 4.2
> 2. **违反单一职责**：一个类既负责创建对象，又负责保证唯一。→ 引出 4.3

#### 4.2 透明的单例模式

**目标**：**透明的单例模式使用户从这个类中创建对象的时候，可以像使用其他任何普通类一样**（即可以直接 `new`）。

```javascript
// 原文原代码，原样保留
var CreateDiv = function(function() {
	var instance;
	var CreateDiv = function(html) {
		if (instance) {
			return instance;
		}
		this.html = html;
		this.init();
		return instance = this;
	};
	
	CreateDiv.prototype.init = function() {
		var div = document.createElement('div');
		div.innerHTML = this.html;
		document.body.appendChild(div);
	};
	
	return CreateDiv;
})();
var a = new CreateDiv('sven1');
var b = new CreateDiv('sven2');
alert(a==b); // true
```

**机制**：**构造器内 `if (instance) return instance;`**——`new` 操作符在构造器**显式返回一个对象**时会返回该对象（呼应第 2 章 2.1.1 ③ 的「构造器返回对象」规则），于是第二次 `new` 直接返回第一次缓存的实例。

> [!warning] 原文笔误标注
> 首行写作 **`var CreateDiv = function(function() {`** ——多了一个 `function`，**应为 `var CreateDiv = (function() {`**（自执行匿名函数）。原文照录。

**原文对这个版本的批评（三条，必背）**：

1. **复杂度上升**：**为了把 `instance` 封装，使用了自执行的匿名函数和闭包，让这个匿名函数返回真正的 Singleton 构造方法，增加了复杂度**。
2. **违反单一职责**：**在实际创建 div 的内置函数中，它负责了两件事——第一是创建对象，第二是保证只有一个对象，不符合单一职责原则**。
3. **不易改造**：**如果要修改这个类使它可以从单例类变成产生多个实例的类，那么必须改写 `CreateDiv` 构造函数，把控制创建唯一对象的那一段去掉**。

#### 4.3 用代理实现单例模式

**第一步：把负责管理单例的代码从 `CreateDiv` 中移除**，让它变回一个普通类：

```javascript
// 原文原代码，原样保留
var CreateDiv = function(html) {
	this.html = html;
	this.init();	
};
CreateDiv.prototype.init = function() {
	var div = document.createElement('div');
	div.innerHTML = this.html;
	document.body.appendChild(div);
};
```

**第二步：引入代理类**：

```javascript
// 原文原代码，原样保留
var ProxySingletonCreateDiv = (function() {
	var instance;
	return function(html) {
		if (!instance) {
			instance = new CreateDiv(html);
		}
		return instance;
	}
})();
var a = new ProxySingletonCreateDiv('sven1');
var b = new ProxySingletonCreateDiv('sven2');
```

> [!note] 核心结论
> **把负责管理单例的代码移入了代理类 `ProxySingletonCreateDiv` 中。这样一来，`CreateDiv` 就成了一个普通类，它跟 `ProxySingletonCreateDiv` 组合起来实现单例。**

**三个版本的对照**：

| 版本 | 职责划分 | 能否直接 `new` | 改造成本 |
|---|---|---|---|
| 4.1 `getInstance` | 全在一个类 | **否**，必须调 `getInstance` | 高 |
| 4.2 透明单例 | 全在一个类（闭包） | **是** | **高（要改构造函数）** |
| 4.3 代理单例 | **`CreateDiv` 只创建对象 + 代理类只管唯一** | **是（new 代理类）** | **低（换掉代理即可）** |

> [!tip] 这是「代理模式」的一次预热
> 第 6 章会系统讲代理模式，这里先用了一次：**用一层代理把「控制访问」的职责外包出去**。

#### 4.4 JavaScript 中的单例模式

**核心定义**：**单例模式的核心是确保只有一个实例，并提供全局访问。**

> [!warning] 高频考点：全局变量是不是单例？
> **全局变量不是单例模式**，**但在 JS 中，可以把全局变量当做单例来使用**，因为**它满足上述两个条件**（只有一个实例 + 全局访问）。

**但全局变量的坏处**：

- **全局变量容易造成命名空间污染**；
- **在大中型项目中，如果不加以限制和管理，JS 中的变量很容易相互覆盖**。

> [!note] 原文建议
> **最好不要用全局变量；如果要用，遵守下面几种方式。**

##### 方式一：使用命名空间

**适当使用命名空间，可以减少全局变量的数量**：

```javascript
// 原文原代码，原样保留
var namesapce 1 = {
	a: function() {
		alert(1);
	},
	b: function() {
		alert(2);
	}
};
```

> **把 `a` 和 `b` 都定义为 `namespace1` 的属性，这样可以减少变量和全局作用域打交道的机会。**

**还可以动态创建命名空间**：

```javascript
// 原文原代码，原样保留
var MyApp = {};

MyApp.namespace = function(name) {
	var parts = name.split('.');
	var current = MyApp;
	for (var i in parts) {
		if (!current[parts[i]]) {
			current[ parts[i] ] = {};
		}		
		current = current[ parts[i] ];
	}
};

MyApp.namespace('event');
MyApp.namespace('dom.style');

// 上述代码等价于
var MyApp = {
	event: {},
	dom: {
		style: {}
	}
};
```

> [!warning] 原文笔误标注
> **`var namesapce 1 = {`** 有两处错误：① **`namesapce`** 应为 **`namespace`**；② **`namesapce 1`** 中间有空格，**是非法变量名**。按上下文应为 `var namespace1 = {`。

##### 方式二：使用闭包封装私有变量

**这种方法把一些变量封装在闭包的内部，只暴露一些接口跟外界通信**：

```javascript
// 原文原代码，原样保留
var user = (function() {
	var _name = 'sven', _age = 29;
	return {
		getUserInfo: function() {
			return _name + '-' + _age;
		}
	}
})();
```

> [!note] 呼应第 1 章
> 这正是 1.3.1「封装数据」的写法——**`_name`、`_age` 是真正的私有变量**，外部只能通过 `getUserInfo` 访问。

#### 4.5 惰性单例

**定义**：**在需要时才创建。**

- **`instance` 对象总是在调用 `Singleton.getInstance` 时才被创建，而不是在页面加载时**。

```javascript
// 原文原代码，原样保留
Singleton.getInstance = (function() {
	var instance = null;
	return function(name) {
		if (!instance) {
			instance = new Singleton(name);
		}
		return instance;
	}
})();
```

> [!warning] 原文定性（重要）
> **上述是「类」的单例模式，不适合在 JS 中使用。**
> 原因：JS 是一门**无类（class-free）**的语言（第 1 章 1.4），生搬类的单例写法没有意义——**JS 里更自然的做法是直接缓存「对象」本身**。

##### 场景：需要一个唯一的弹出登录窗口

**方案一：页面加载时就创建并隐藏（浪费）**

```html
<!-- 原文原代码，原样保留 -->
<html>
	<body>
		<button id="login">登录</button>
	</body>
	<script>
		var loginLayer = (function() {
			var div = docuement.createElement('div');
			div.innerHTML = '我是登录窗口';
			div.style.display = 'none';
			document.body.appendChild(div);
			return div;
		})();
		document.getElementById('loginBtn').onclick = function() {
			loginLayer.style.display = 'block';
		};
	</script>
</html>
```

> [!warning] 缺点
> **这种方式造成 DOM 浪费，因为用户可能根本不会登录。**

**方案二：点击登录时才创建（失去单例）**

```html
<!-- 原文原代码，原样保留 -->
<html>
	<body>
		<button id="login">登录</button>
	</body>
	<script>
		var createLoginLayer = function() {
			var div = docuement.createElement('div');
			div.innerHTML = '我是登录窗口';
			div.style.display = 'none';
			document.body.appendChild(div);
			return div;
		};
		document.getElementById('loginBtn').onclick = function() {
			var loginLayer = createLoginLayer();
			loginLayer.style.display = 'block';
		};
	</script>
</html>
```

> [!warning] 缺点
> **虽然达到了惰性的目的，但是失去了单例的效果。** **每次点击登录时，都会创建一个新的 div。** 虽然可以点击关闭并把这个悬浮框从页面删除，**但这样频繁创建和删除不好**。

**方案三（正解）：用一个变量判断是否已创建悬浮框 —— 惰性 + 单例**

```javascript
// 原文原代码，原样保留
var createLoginLayer = (function() {	
	var div;
	return function() {
		if (!div) {
			div = docuement.createElement('div');
			div.innerHTML = '我是登录窗口';
			div.style.display = 'none';
			document.body.appendChild(div);		
		}
		return div;
	}
})();
document.getElementById('loginBtn').onclick = function() {
	var loginLayer = createLoginLayer();
	loginLayer.style.display = 'block';
};
```

> [!warning] 原文笔误标注
> 1. 三处 **`docuement.createElement`** 应为 **`document.createElement`**。
> 2. HTML 中按钮 id 是 **`login`**，而 JS 里取的是 **`getElementById('loginBtn')`**——**ID 不一致，代码取不到元素**。原文照录。

#### 4.6 通用的惰性单例

> [!warning] 4.5 方案三的问题（原文指出）
> **4.5 的 ④ 中代码虽然是惰性单例，但是违反单一职责：创建逻辑和判断逻辑在一起。**
> **如果下次需要创建唯一的 iframe 或 script 标签，就得把 `createLoginLayer` 重写抄一遍。**

**抽象思路**：**由于管理单例的逻辑始终一样**——就是**「用一个变量判断是否创建过对象」**：

```javascript
var obj
if (!obj) {
	obj = xxx;
}
```

> **就可以把「如何管理单例」的逻辑从原来的代码中抽离**——**这些逻辑放在 `getSingle` 函数内部，创建对象的方法 `fn` 被当成参数动态传入 `getSingle` 函数。**

```javascript
// 原文原代码，原样保留
var getSingle = function(fn) {
	var result;
	return function() {
		return result || (result = fn.apply(this,arguments));
	}
};
```

| 要点 | 说明 |
|---|---|
| **`result`** | 保存在**闭包**中，**不会被销毁** |
| **`fn`** | **可以是 `createLoginLayer`，也可以是 `createScript`、`createIframe` 等**——任意创建对象的方法 |
| **`result \|\| (result = fn.apply(this, arguments))`** | **短路求值**：有则直接返回，无则创建并缓存 |
| **`fn.apply(this, arguments)`** | **保证 `fn` 的 `this` 与参数被完整传递**（呼应 2.2） |

**使用方法**：

```javascript
// 原文原代码，原样保留
var createLoginLayer = function() {
	var div = docuement.createElement('div');
	div.innerHTML = '我是登录窗口';
	div.style.display = 'none';
	document.body.appendChild(div);
	return div;
};
var createLoginLayer = getSingle(createLoginLayer);
document.getElementById('loginBtn').onclick = function() {
	var loginLayer = createSingleLoginLayer();
	loginLayer.style.display = 'block';
}
```

> [!warning] 原文笔误标注
> 调用处写的是 **`createSingleLoginLayer()`**，但上面赋值的变量是 **`createLoginLayer`**——**函数名不一致，应为 `createLoginLayer()`**。原文照录。

> [!note] 最终形态（按正确写法理解）
> ```javascript
> var createLoginLayer = getSingle(function() {
> 	var div = document.createElement('div');
> 	div.innerHTML = '我是登录窗口';
> 	div.style.display = 'none';
> 	document.body.appendChild(div);
> 	return div;
> });
> // 之后每次调用 createLoginLayer() 都返回同一个 div，且第一次调用时才创建
> ```

**职责分离的最终效果**：

| 关注点 | 归属 |
|---|---|
| **如何创建对象**（div / iframe / script …） | `fn`——**调用方传入** |
| **是否只创建一次** | `getSingle`——**通用逻辑，只写一次** |

> [!question] 自测
> 1. 单例的两个核心条件？
> 2. 4.1 / 4.2 / 4.3 三个版本各自的优缺点？为什么说 4.2「不透明的反面」是复杂度 + 违反单一职责？
> 3. 4.2 为什么 `new CreateDiv('sven2')` 返回的是第一次的实例？（提示：构造器返回对象规则）
> 4. 全局变量算不算单例？它的问题是什么？两种规避方式？
> 5. 惰性单例 vs 页面加载即创建：各自的代价？
> 6. 手写 `getSingle`？`result || (result = fn.apply(this, arguments))` 这一行为什么要加括号？

### 第 5 章 策略模式

> [!abstract] 本章主线
> 场景：**绩效为 S 的人 4 倍工资，为 A 的人 3 倍工资，为 B 的人 2 倍工资。**
> 递进：**5.1 if-else 硬编码 → 组合函数 → 面向对象版策略模式** → **5.2 JS 版策略模式（对象映射 + 函数）** → **5.5 更广义的「算法」** → **5.6 表单校验实战（单规则 → 多规则）**。
> 全章最重要的一句话：**「在 JS 中，策略模式的实现往往就是「一个对象 + 若干个函数」，根本不需要策略类。」**

#### 5.1 使用策略模式计算奖金

**规则**：绩效为 **S** 的人 **4 倍**工资，**A** 的人 **3 倍**工资，**B** 的人 **2 倍**工资。

##### 版本一：最初代码（if-else 硬编码）

```javascript
// 原文原代码，原样保留
var cb = function(performance, salary) {
	if (performance === 'S') {
		return salary * 4;
	}
	if ...
	if ...
};
```

> [!warning] 缺点
> **缺乏弹性**——**如果增加 C 绩效，需要修改代码**（违反开闭原则，呼应第 1 章 1.2.1）。

##### 版本二：使用组合函数封装

- **将计算方法封装到各个小函数中**，**每个函数也可以在其他地方被调用**。

```javascript
// 原文原代码，原样保留
var performanceS = function(salary) {
	return salary*4;
};
var performanceA ...
..

var cb = function(performance, salary) {
	if (performance === 'S') {
		return performanceS(salary);
	}
	if ...
	if ...
};
```

> [!warning] 仍未解决
> **但 `cb` 仍然会很庞大**——分支结构还在，新增绩效等级依然要改 `cb`。

##### 版本三：使用策略模式重构（面向对象版）

**策略模式的两个角色（定义）**：

| 角色 | 职责 |
|---|---|
| **策略类** | 封装**具体算法** |
| **环境类（Context）** | **接收客户请求，并把请求委托给具体算法** |

```javascript
// 原文原代码，原样保留
var performaceS = function() {};
performaceS.prototype.calculate = function(salary) {
	return salary*4;	
}
var performanceA = function() {};
performanceA.prototype.calculate = function(salary) {
	return salary*3;
}
...
var Bonus = function() {
	this.salary = null;
	this.strategy = null;
}
Bonus.prototype.setSalary = function(s) {
	this.salary = s;
}
Bonus.prototype.setStrategy = function(s) {
	this.strategy = s;
}
Bonus.prototype.getBonus = function() {
	return this.strategy.calculate(this.salary);
}
```

**调用**：

```javascript
// 原文原代码，原样保留
var bonus = new Bonus();
bonus.setSalary(10000);
bonus.setStrategy(new performanceA());
```

> [!warning] 原文笔误标注
> 1. 构造器写作 **`performaceS`**（**缺 `r`**，应为 `performanceS`），而同一段里 `performanceA` 拼写正确——**前后不一致**。
> 2. 调用处 **`new performanceA()`** ——**小写开头**，与上面 `var performanceA = function(){}` 一致，但与「类」的命名惯例（首字母大写）不符；此处按原文照录。

> [!note] 这个版本的实质
> 把「**算法的选择**」从 `if-else` 变成了「**注入一个策略对象**」：`bonus.setStrategy(new performanceA())`。
> 新增 C 绩效时：**只需新增一个 `performanceC`，完全不用改 `Bonus`**——这才是真正的开闭原则。

#### 5.2 JavaScript 版本的策略模式

> [!abstract] 核心结论（必背）
> **上面的策略模式版本是模拟面向对象语言的实现。由于 JS 中函数也是对象，更简单的做法是把 `strategy` 直接定义为函数。**

```javascript
// 原文原代码，原样保留
var strategies = {
	"S": function(salary) {
		return salary * 4;
	},
	"A": function(salary) {
		return salary*3;
	}
	"B": function(salary) {
		return salary*2;
	}
};
```

**Context 也没有必要用 `Bonus` 类表示**——**用 `calculateBonus` 函数充当 Context 来接受用户的请求**：

```javascript
// 原文原代码，原样保留
var calculateBonus = function(level, salary) {
	return strategies[level](salary);
};
```

| 对比 | 面向对象版（5.1） | JS 版（5.2） |
|---|---|---|
| 策略载体 | **策略类 + `prototype.calculate`** | **对象字面量里的函数值** |
| Context 载体 | **`Bonus` 类 + `setSalary`/`setStrategy`/`getBonus`** | **一个函数 `calculateBonus`** |
| 选择策略 | `bonus.setStrategy(new performanceA())` | **`strategies[level]`（键名索引）** |
| 代码量 | 大 | **极小** |

> [!warning] 原文笔误标注
> `strategies` 对象里 **`"A"` 那一项后面缺少逗号**（`return salary*3;` 后直接跟 `"B":`）——**语法遗漏**，原文照录。

> [!tip] 这就是「查表法」
> `strategies[level](salary)` 本质是**用键名做一次查表**，把 `if-else` 链替换成 O(1) 的映射查找。这也是第 1 册「ES6 策略思想」在现代代码里最常见的形态。

#### 5.5 更广义的「算法」

> [!note] 核心论断（必背）
> **策略模式仅用于封装算法有些大材小用**——**通常，策略模式可以封装一些有用的「业务规则」，只要这些业务规则目标一致，并且可以被替换使用。**
> 例如：**表单验证**。

> [!warning] 语料缺失标注
> 编号从 **5.2** 直接跳到 **5.5**，**未见 5.3、5.4 两节**。此处不做补写，复习时请对照原书补齐。

#### 5.6 表单校验

**校验规则三条**：

1. **用户名不能为空**
2. **密码不能少于 6 位**
3. **手机号必须符合格式**

> [!warning] 语料缺失标注
> 5.6 下直接从 **5.6.2** 开始，**未见 5.6.1**（按体例推测为「表单校验的原始实现」）。

##### 5.6.2 策略模式重构表单校验

```html
<!-- 原文原代码，原样保留 -->
<html>
	<body>
		<form action="..." id="registerForm" method="post">
			<input type="text" name="userName"/>
			<input type="text" name="password">
			<input type="text" name="phoneNumber">
		</form>
		<script>
			// 校验逻辑封装成策略对象
			var strategies = {
				isNonEmpty: function(value, errorMsg) { // 不为空
					if (value == '') {
						return errorMsg;
					}
				},
				minLength: function(value, length, errorMsg) {	// 限制最小长度
					if (value.length < length) {
						return errorMsg;
					}
				},
				isMobile: function(value, errorMsg) { // 手机号码
					if (!/(^1[3]5[8][0-9]{9})$)/.test(value) ) {
						return errorMsg;
					}
				}
			}
			// 实现Validator类作为Context，负责接收用户的请求并委托给strategy对象。
			var Validator = function() {
				this.cache = []; // 保存校验规则
			};
			Validator.prototype.add = function(dom, rule, errorMsg) {
				var ary = rule.split(':'); // 把strategy和参数分开
				this.cache.push(function() { // 把校验的步骤用空函数包装起来，并放入cache
					var strategy = ary.shift(); // 用户挑选的strategy
					ary.unshift(dom.value); // 把input的value加入
					ary.push(errorMsg); // 把errorMsg加入
					return strategies[strategy].apply(dom, value);
				});
			};
			Validator.prototype.start = function() {
				for (var i=0, validateFunc; validateFunc = this.cahce[i++];) {
					var msg = validateFunc(); // 开始校验，并取得校验后的返回信息
					if (msg) { // 如果有确切的返回值，说明校验没有通过
						return msg;
					}
				}
			};
			
		</script>
	</body>
</html>	
```

**调用方法**：

```javascript
// 原文原代码，原样保留
Validator.add(registerForm.password, 'minLength:6', '密码不能少于6位');
Validator.add(registerForm.userName, 'isNotEmpty', '用户名不能为空');
```

**设计解读**：

| 要素 | 说明 |
|---|---|
| **`strategies`** | **策略对象**：每个校验规则是一个**返回错误提示字符串（或 undefined）**的函数 |
| **`Validator`（Context）** | **负责接收用户的请求并委托给 strategy 对象** |
| **`this.cache`** | **保存校验规则的数组**——**每一项是一个被包装起来的校验函数** |
| **`rule.split(':')`** | **把 strategy 名和参数分开**（如 `'minLength:6'` → `['minLength', '6']`） |
| **参数拼装顺序** | `ary.shift()` 取出策略名 → `ary.unshift(dom.value)` 把 value 放最前 → `ary.push(errorMsg)` 把错误提示放最后 → 形成 `[value, length, errorMsg]` |
| **`start()`** | **逐个执行 cache 中的校验函数**，**一旦有返回值（msg 为真）就 return**，即**快速失败** |

> [!warning] 原文笔误标注（本段较多，务必留意）
> 1. **`return strategies[strategy].apply(dom, value);`** 中的 **`value`** 未定义——**应为 `ary`**（上面刚拼装好的参数数组）。原文照录，理解时按 `ary`。
> 2. **`this.cahce`**（两处 `start` 里）应为 **`this.cache`**。
> 3. 调用处 **`'isNotEmpty'`** 与策略对象里的 **`isNonEmpty`** **名字不一致**（`isNotEmpty` vs `isNonEmpty`），**会导致 `strategies['isNotEmpty']` 为 undefined 而报错**。
> 4. 手机号正则 **`/(^1[3]5[8][0-9]{9})$)/`** ——**括号不匹配**（多了一个 `)`），且 `[3]`、`[8]` 写成了单字符字符集，**与常见手机号规则不符**，原文照录。
> 5. 调用处写的是 **`Validator.add(...)`**（大写 V），但定义的是 **`var Validator = function(){}`** 构造器——**应为 `new Validator()` 的实例再调 `.add`**。原文照录。

> [!info] 建议复习原书图表：策略模式结构图（策略类 + 环境类）
> 核心结论：**Context 持有对某个策略对象的引用，并把「请求」委托给它**；**策略对象之间可以互换而不影响 Context**。表单校验里 `Validator` 就是 Context，`strategies` 里的每个函数是策略。

##### 5.6.3 给某个文本输入框添加多种校验规则

> [!warning] 5.6.2 的局限
> **上述方式只能给一个文本输入框一个校验规则。**
> 如果**既想校验是否为空，又想校验文本长度小于 10**，就需要支持多规则。

**新的调用方式（数组形式）**：

```javascript
// 原文原代码，原样保留
validator.add(registerForm.userName, [{
	strategy: 'isNonEmpty',
	errorMsg: '用户名不能为空'
}, {
	strategy: 'minLength: 6',
	errorMsg: '用户名长度不能小于10位'
}]);
```

**修改后的 `Validator`**：

```javascript
// 原文原代码，原样保留
// 校验逻辑封装成策略对象(不变)
var strategies = {
	...
}
var Validator = function() {
	this.cache = []; 
};
Validator.prototype.add = function(dom, rule, errorMsg) {
	var self = this;
	for (var i=0, rule; rule=rules[i++];) {
		(function(rule) {
			var strategyAry = rule.strategy.split(':');
			var errorMsg = rule.errorMsg;
			self.cache.push(function() {
				var strategy = strategyAry.shift();
				strategyAry.unshift(dom.value);
				strategyAry.push(errorMsg);
				return strategies[strategy].apply(dom, strategyAry);
			});
		})(rule)
	}
};
Validator.prototype.start = function() {
	for (var i=0, validateFunc; validateFunc = this.cahce[i++];) {
		var msg = validateFunc(); 
		if (msg) { 
			return msg;
		}
	}
};
```

**关键改动**：

| 改动点 | 说明 |
|---|---|
| **`add` 的第二个参数变成数组** | 每个元素是 `{strategy, errorMsg}` |
| **`for (var i=0, rule; rule=rules[i++];)`** | **遍历规则数组** |
| **`(function(rule){...})(rule)`** | **用 IIFE 把每次循环的 `rule` 封进闭包**——**与 3.1.2「点击 div 弹出 5」是同一个坑**（否则闭包里拿到的都是最后一次的 `rule`） |
| **`var self = this`** | **在外层保存 `this`**，因为 IIFE 内部改变了 `this` 指向 |
| **`rule.strategy.split(':')`** | 从**对象属性**而非字符串取策略名 |

> [!warning] 原文笔误标注（本段集中）
> 1. 形参写作 **`rule`**，但循环里遍历的却是 **`rules`**——**应为 `function(dom, rules)`**（第二个参数名不一致）。
> 2. 循环内 `var i=0, rule;` 又声明了一个 **`rule`**，**与形参 `rule` 重名**，会覆盖形参。
> 3. **`this.cahce`** 仍应为 **`this.cache`**（两处）。
> 4. 示例中 **`strategy: 'minLength: 6'`**（**冒号后有空格**）会导致 `split(':')` 得到 **`' 6'`**（带空格的字符串），再与 `value.length` 比较时**依赖 JS 的隐式转换**——严格来说应写 `'minLength:6'`。
> 5. **规则与提示文案矛盾**：`'minLength: 6'` 对应的错误提示是「**用户名长度不能小于10位**」——**6 与 10 不一致**，原文照录，显式标注。

> [!question] 自测
> 1. 策略模式的两个角色及其职责？
> 2. 三个版本（if-else / 组合函数 / 策略模式）各自的改进点与遗留问题？
> 3. JS 版策略模式与面向对象版的核心差异是什么？为什么 JS 版更简洁？
> 4. 「更广义的算法」指什么？为什么说策略模式不只是封装算法？
> 5. 表单校验里 `Validator` 的 `cache` 存的是什么？`add` 里参数数组是怎么拼出来的？
> 6. 多规则版本为什么必须用 IIFE 包一层 `(function(rule){...})(rule)`？
> 7. 为什么 `start()` 里 `if (msg) return msg;` 是「快速失败」？

### 第 6 章 代理模式

> [!abstract] 本章主线
> 用「小明送花」的故事引入：**小明 →（代理 B）→ A**。
> 递进：**6.1 第一个例子 → 6.2 保护代理与虚拟代理的定义 → 6.3 虚拟代理实现图片预加载 → 6.4 代理的意义（单一职责 + 开闭原则）→ 6.6 虚拟代理合并 HTTP 请求 → 6.7 虚拟代理在惰性加载中的应用 → 6.8 缓存代理 → 6.9 用高阶函数动态创建代理**。
> 全章最后落点与第 4 章 `getSingle` 完全同构：**把「通用控制逻辑」抽成工厂，把「具体业务函数」当参数传进去。**

#### 6.1 第一个例子

**不用代理的情况**：

```javascript
// 原文原代码，原样保留
var Flower = function() {};
var xiaoming = {
	sendFlower: function(target) {
		var flower = new Flower();
		target.receiveFlower(flower);
	}
};
var A = {
	receiveFlower: function(flower) {
		...
	}
};
xiaoming.sendFlower(A);
```

**引入代理 B——B 代替 xiaoming 给 A 送花**：

```javascript
// 原文原代码，原样保留
...
var B = {
	receiveFlower: function(flower) {
		A.receiveFlower(flower);
	}
}
...
```

> [!note] 关键观察
> **B 的接口（`receiveFlower`）与 A 完全一致**——所以小明**不需要知道**自己送的是代理还是真实对象。这就是代理模式能「透明地」加入额外行为的前提（**接口一致性**）。

#### 6.2 保护代理和虚拟代理

| 类型 | 定义 |
|---|---|
| **虚拟代理** | **把一些开销很大的对象，延迟到真正需要它的时候再创建/执行** |
| **保护代理** | **用于控制不同权限的对象对目标对象的访问** |

> [!note] JS 中的实际情况
> 原文指出：**保护代理在 JS 中并不容易实现**（因为没有办法判断谁访问了某个对象），**本章主要用的是虚拟代理和缓存代理**。

#### 6.3 虚拟代理实现图片预加载

**场景**：**如果某个 `img` 标签有 `src` 属性，由于图片过大或网络不佳，图片的位置往往有一段时间会是一片空白。**

**常见做法**：**先用一张 loading 图片占位，然后用异步方式加载图片，等图片加载好了再填充到 img 节点**——**这种场景就适合虚拟代理**。

**原始版本（直接设置 src）**：

```javascript
// 原文原代码，原样保留
var myImage = (function() {
	var imgNode = document.createElement('img');
	document.body.appendChild(imgNode);
	return {
		setSrc: function(src) {
			imgNode.src = src;
		}
	}
})();
myImage.setSrc('http://.../xx.jpg');
```

> [!warning] 问题
> **当网速低时，通过上面的调用设置 src 时，在图片加载完成之前，页面中会有一段长长的空白。**

**引入代理对象 `proxyImage`**：

```javascript
// 原文原代码，原样保留
var myImage = (function() {
	var imgNode = document.createElement('img');
	document.body.appendChild(imgNode);
	return {
		setSrc: function(src) {
			imgNode.src = src;
		}
	}
})();
var proxyImage = (function() {
	var img = new Image;
	img.onload = function() {
		myImage.setSrc(this.src);
	}
	return {
		setSrc: function(src) {
			// 图片在本地
			myImage.setSrc('file://C:/Users/.../loading.gif');
			img.src = src;
		}
	}
})();
// 加载真实图片
proxyImage.setSrc('http://.../xx.jpg');
```

**执行流程（务必能口述）**：

1. 调用 `proxyImage.setSrc(真实地址)`；
2. 代理**先把 `imgNode.src` 设成一张本地的 loading 图片**（立刻显示占位）；
3. 同时**让内存中的 `img` 对象去加载真实图片**（`img.src = src`，不插入 DOM，所以不影响页面）；
4. **`img.onload` 触发后**，再调用 **`myImage.setSrc(this.src)`** 把真实图片填进 `imgNode`。

> [!note] 核心结论（原文原话）
> **通过 `proxyImage` 间接访问 `myImage`，`proxyImage` 控制了客户对 MyImage 的访问，并且在此过程中加入了一些额外的操作**——比如在真正的图片加载好之前，**先把 img 节点的 src 设置为一张本地的 loading 图片**。

#### 6.4 代理的意义

**可以不使用代理实现预加载**——把预加载逻辑直接写进 `MyImage`：

```javascript
// 原文原代码，原样保留
var MyImage = (function() {
	var imgNode = document.createElement('img');
	document.body.appendChild(imgNode);
	var img = new Image;
	img.onload = function() {
		imgNode.setSrc(this.src);
	}
	return {
		setSrc: function(src) {
			// 图片在本地
			imgNode.setSrc('file://C:/Users/.../loading.gif');
			img.src = src;
		}
	}
})();
```

> [!warning] 原文笔误标注
> 这段里 **`imgNode.setSrc(...)`** 出现了两次——**`imgNode` 是一个 DOM 元素，没有 `setSrc` 方法，应为 `imgNode.src = ...`**。原文照录。

> [!abstract] 但是，使用代理的好处（必背）
> **上述代码违反单一职责原则**——**它除了负责给 img 节点设置 src，还要负责预加载图片**。
> **因此将预加载功能放到代理里。通过代理，以并不改变或增加 MyImage 接口的代价，实现了预加载，实际上是增加了新功能，符合开闭原则。**

| 对比 | 不用代理（全塞进 MyImage） | 用代理 |
|---|---|---|
| 职责 | **两个职责耦合**：设置 src + 预加载 | **单一职责**：MyImage 只设 src，代理只管预加载 |
| 接口 | 不变 | **不变（setSrc）**——客户端无感知 |
| 扩展性 | 差 | **好**：换代理即可换行为 |
| 原则 | 违反单一职责 | **符合单一职责 + 开闭原则** |

> [!warning] 语料缺失标注
> 编号从 **6.4** 直接跳到 **6.6**，**未见 6.5 一节**。此处不做补写。

#### 6.6 虚拟代理合并 HTTP 请求

**场景**：**假设有一些 checkbox，当选中时，它对应的文件就会被同步到另一台备份服务器。但如果在很短时间频繁选中多个 checkbox，导致多个文件同步，会对网络开销影响很大。**

**解决方案**：**通过代理函数收集一段时间的请求，最后一次性发送给服务器**——例如**等待 2 秒，将 2 秒内需要同步的文件打包发给服务器**。

```javascript
// 原文原代码，原样保留
var synchrousFile = function(id) {
	// 开始同步文件
}

var proxySynchronousFile = (function() {
	var cache = [],  //保存一段时间内需要同步的ID
			timer; //定时器
	return function(id) {
		cache.push(id);
		if (timer) { //保证不会覆盖已经启动的定时器
			return;
		}
		timer = setTimeout(function() {
			synchrousFile(cache.join(',')); // 向主题对象发布需要同步的ID集合
			clearTimeout(timer);
			timer = null;
			cache.length = 0; //清空集合
		}, 2000);
	}
})();
```

**调用**：

```javascript
// 原文原代码，原样保留
var checkbox = document.getElementByTagName('input');
for (var i=0, c ; c= checkbox[i++];) {
	c.onclick = function() {
		if (this.checked === true) {
			proxySynchronousFile(this.id);
		}
	}
}
```

| 要素 | 说明 |
|---|---|
| **`cache`** | **保存一段时间内需要同步的 ID** |
| **`timer`** | 定时器；**`if (timer) return;` 保证不会覆盖已经启动的定时器** |
| **`2000`（ms）** | **收集窗口 = 2 秒** |
| **`cache.join(',')`** | 打包成一个 ID 集合，**一次请求发过去** |
| **`cache.length = 0`** | **清空集合**（用 `length = 0` 而非 `cache = []`，**保持同一个数组引用**） |

> [!note] 与 3.2.4 节流的对比
> | | 函数节流 throttle | 合并请求代理 |
> |---|---|---|
> | 目的 | **丢弃**多余请求 | **收集**请求，批量发出 |
> | 结果 | 只有部分请求生效 | **所有请求都生效**（只是合并了） |
> | 关键代码 | `if (timer) return false;` | `cache.push(id); if (timer) return;` |

> [!warning] 原文笔误标注
> 1. 函数名 **`synchrousFile`**（缺 `no`，应为 `synchronousFile`），与代理名 `proxySynchronousFile` 不一致。
> 2. **`document.getElementByTagName`** 应为 **`document.getElementsByTagName`**（缺 `s`）。

#### 6.7 虚拟代理在惰性加载中的应用

**场景**：**假设有一个 js 文件 `minConsole.js`，它有一个 `log` 方法用于向控制台打印。我们不想在开始使用 log 方法之前就加载 minConsole，只有在必要的时候（如用户按某个按钮）再加载 `minConsole.js`。**

##### 版本一：未真正加载 `minConsole.js` 之前的代码

```javascript
// 原文原代码，原样保留
var cache = [];
var minConsole = {
	log: function() {
		var args = arguments;
		cache.push(function() {
			// minConsole.log表示真正的minConsole.js中的minConsole对象
			return minConsole.log.apply(minConsole, args);
		});
	}
};
minConsole.log(1);
```

**当用户按 F2 时，开始真正加载 `miniConsole.js`**：

```javascript
// 原文原代码，原样保留
var handler = function(ev) {
	if (ev.keyCode === 13) {
		var script = document.createElement('script');
		script.onload = function() {
			for (var i=0, fn; fn=cache[i++];) {
				fn();
			}
		};
		script.src = 'minConsole.js';
		document.getElementByTagName('head')[0].appendChild(script);		
	}
};
document.body.addEventListener('keydown', handler, false);
```

**`minConsole.js` 的代码**：

```javascript
// 原文原代码，原样保留
minConsole = {
	log: function() {
		...
	}
};
```

> [!warning] 原文笔误标注（本段重要）
> 1. **`ev.keyCode === 13`** 是**回车键**，**不是 F2**。**F2 的 keyCode 是 113**——后文 6.7 的整合版里写的正是 `113`，**前后矛盾**，显式标注。
> 2. 文件名前后不一致：正文说 **`minConsole.js`**，但也出现 **`miniConsole.js`**。
> 3. **`document.getElementByTagName`** 应为 **`getElementsByTagName`**。

##### 版本二：整合成标准的虚拟代理对象，并加入「多次按 F2 只加载一次」

```javascript
// 原文原代码，原样保留
var minConsole = (function() {
	var cache = [];
	var handler = function(ev) {
		if (ev.keyCode === 113) {
			var script = document.createElement('script');
			script.onload = function() {
				for (var i=0, fn; fn=cache[i++];) {
					fn();
				}
			};
			script.src = 'minConsole.js';
			document.getElementsByTagName('head')[0].appendChild(script);		
			document.body.removeEventListener('keydown', handler); //保证只加载一次
		}
	};	
	document.body.addEventListener('keydown', handler, false);
	return {
		log:function() {
			var args = arguments;
			cache.push(function() {
				return minConsole.log.apply(minConsole, args);
			});			
		}
	}
})();

// 调用
minConsole.log(1);

// minConsole.js代码
minConsole = {
	log: function() {
		...
	}
};
```

**机制拆解**：

| 阶段 | 行为 |
|---|---|
| **加载前** | 调用 `minConsole.log(1)` → **把「调用动作」包装成函数 push 进 `cache`**，**不真正执行** |
| **按下 F2（keyCode 113）** | 动态创建 `<script>` 加载 `minConsole.js` |
| **`script.onload`** | **遍历 `cache`，依次执行缓存的函数**——此时真正的 `minConsole.log` 已存在 |
| **`removeEventListener`** | **保证只加载一次**（加载后立刻解绑） |

> [!note] 这就是「虚拟代理」的精髓
> **`minConsole` 这个代理对象在真实对象不存在时也能被使用**，它**把请求缓存下来，等真实对象就位后再转交**。这正是 6.2 的定义：**把开销大的对象延迟到真正需要时才创建**。

> [!warning] 一个隐藏细节
> `cache.push(function(){ return minConsole.log.apply(minConsole, args); })` —— 注意这里**引用的是外层变量 `minConsole`**，**在真正执行时 `minConsole` 已经被 `minConsole.js` 重新赋值**了，所以调用到的确实是真正的 `log`。这是整个方案能成立的关键，也是最容易看漏的一点。

#### 6.8 缓存代理

**定义**：**缓存代理可以为一些开销大的运算结果提供暂时的存储，在下次运算时，如果传递进来的参数跟之前一致，则可以直接返回前面存储的运算结果。**

##### 6.8.1 缓存代理的例子：计算乘积

**先创建一个用于求乘积的函数**：

```javascript
// 原文原代码，原样保留
var mult = function() {
	var a = 1;
	for (var i=0, l=arguments.length ;i<l ; i++) {
		a = a*arguments[i];
	}
	return  a;
}
```

**加入缓存代理函数**：

```javascript
// 原文原代码，原样保留
var proxyMult = (function() {
	var cache = {};
	return function() {
		var args = Array.prototype.join.call(argument, ',');
		if (args in cache) {
			return cache[args];
		}
		return cache[args] = mult.apply(this, arguments);
	}
})();
```

> [!warning] 原文笔误标注
> **`Array.prototype.join.call(argument, ',')`** 中的 **`argument`** 应为 **`arguments`**（缺 `s`）。原文照录。

> [!note] 缓存键的做法
> **用 `Array.prototype.join.call(arguments, ',')` 把参数拼成字符串作为 key**（如 `"1,2,3"`）。
> 这是**借用 `Array.prototype.join` 到类数组 `arguments` 上**——正是 3.2.4 uncurrying 那套「泛化 this」的用法。

> [!tip] 呼应第 3 章
> 3.1.3 的 `mult` 是**把 cache 塞进 mult 内部**（闭包自缓存）；6.8.1 是**把缓存放在代理里**。
> 区别：**前者 `mult` 永久带缓存，后者 `mult` 保持纯净、缓存是可选的**——想用缓存就用 `proxyMult`，不想用就用 `mult`。这就是代理的价值。

#### 6.9 用高阶函数动态创建代理

**思路**：**将专门用于计算的函数当做参数传入一个专门用于创建缓存代理的工厂中**，**就可以为乘法、除法、减法等创建代理**。

```javascript
// 原文原代码，原样保留
var createProxyFactory = function(fn) {
	var cache = {};
	return function() {
		var args = Array.prototype.join.call(arguments, ',');
		if (args in cache) {
			return cache[args];
		}
		return cache[args] = fn.apply(this, arguments);
	}
};

var proxyMult = createProxyFactory(mult);
var result = proxyMult(1,2,3,4);
```

| 对比 | 6.8.1 `proxyMult` | 6.9 `createProxyFactory` |
|---|---|---|
| 适用对象 | **只能代理 `mult`** | **任意函数**（乘、除、减…） |
| 缓存位置 | 闭包 `cache` | 闭包 `cache`（**每个工厂调用一份独立缓存**） |
| 本质 | 特化 | **泛化（工厂）** |

> [!note] 与第 4 章 `getSingle` 完全同构
> ```javascript
> // getSingle：管理「只创建一次」
> var getSingle = function(fn) {
> 	var result;
> 	return function() {
> 		return result || (result = fn.apply(this, arguments));
> 	}
> };
> // createProxyFactory：管理「结果缓存」
> var createProxyFactory = function(fn) {
> 	var cache = {};
> 	return function() {
> 		var args = Array.prototype.join.call(arguments, ',');
> 		if (args in cache) { return cache[args]; }
> 		return cache[args] = fn.apply(this, arguments);
> 	}
> };
> ```
> **套路一致**：**闭包保存状态 + 返回一个包装函数 + 用 `apply` 透传 `this` 与参数 + 把具体业务 `fn` 作为参数注入**。
> 这个套路在第 3 章 `currying`、`throttle`、第 4 章 `getSingle`、本章 `createProxyFactory` 里**反复出现 4 次**——务必形成肌肉记忆。

> [!question] 自测
> 1. 代理为什么要求「代理与真实对象接口一致」？
> 2. 保护代理与虚拟代理的定义区别？为什么 JS 里难实现保护代理？
> 3. 图片预加载代理的完整四步流程？
> 4. 不用代理也能实现预加载，为什么还要用代理？（单一职责 + 开闭原则）
> 5. 合并 HTTP 请求代理里 `if (timer) return;` 与节流的 `if (timer) return false;` 有什么本质区别？
> 6. 惰性加载 `minConsole` 的两段式机制？为什么 `cache` 里的函数执行时能用上真正的 `log`？
> 7. 缓存代理的 key 是怎么生成的？用了什么技巧？
> 8. 手写 `createProxyFactory`？它和 `getSingle` 的共性是什么？

### 第 7 章 迭代器模式

> [!abstract] 本章主线（定义先行，必背）
> **迭代器模式提供一种方法顺序访问一个聚合对象中的各个元素，而又不需要暴露该对象的内部表示。**
> **迭代器模式可以把迭代过程从业务逻辑中分离出来**——**在使用迭代器模式后，即使不关心对象的内部构造，也可以按顺序访问其中的每个元素**。
> **大部分语言包括 JavaScript 都有自己的迭代器实现。**
> 四节：**7.2 实现自己的迭代器 → 7.3 内部迭代器 vs 外部迭代器 → 7.4 迭代类数组对象和字面量对象 → 7.5 倒序迭代器**。

> [!warning] 语料缺失标注
> 本章语料**从 7.2 开始**，**未见 7.1 一节**；且**在 7.5 倒序迭代器处结束**，**未见后续小节（如「中止迭代器」等）**。此处不做补写，复习时请对照原书补齐。

#### 7.2 实现自己的迭代器

```javascript
// 原文原代码，原样保留
var each = function(ary, callback) {
	for (var i=0, l=ary.length; i<l ;i++) {
		callback.call(ary[i], i, ary[i]); //把下标和元素当做参数传给callback函数
	}
};
each([1,2,3], function(i, n) {
	alert([i,n]);
});
```

| 要点 | 说明 |
|---|---|
| **参数** | `ary`（被迭代的聚合对象）+ `callback`（对每个元素执行的回调） |
| **`callback.call(ary[i], i, ary[i])`** | **把下标和元素当做参数传给 callback 函数**；同时**用 `call` 把回调内的 `this` 指向当前元素**（呼应第 2 章） |
| **缓存 `l = ary.length`** | 循环性能小优化 |

#### 7.3 内部和外部迭代器

**迭代器分为内部和外部两种。**

##### ① 内部迭代器

- **`each` 函数属于内部迭代器**——**`each` 函数内部已经定义好迭代规则，它完全接手迭代过程，外部只需一次初始调用**。
- **缺点（原文指出）**：**但由于规则已定，上面的 `each` 函数无法同时迭代 2 个数组**。

**例子：判断 2 个数组里的元素是否完全相等**——**如果不改写 `each` 函数代码，只能如下实现**：

```javascript
// 原文原代码，原样保留
var compare = function(ary1, ary2) {
	if (ary1.length 	!== ary2.length) {
		throw new Error('不等');
	}
	each(ary1, function(i, n) {
		if( n !== ary2[i]) {
			throw new Error('不等');
		}
	});	
}
```

> [!note] 这个实现的「别扭」之处
> 它**借 `each` 迭代 `ary1`，然后靠闭包里的 `i` 去取 `ary2[i]`**——本质上是在**用迭代一个数组的手段来同时迭代两个数组**，可读性差、也不够通用。

##### ② 外部迭代器

**外部迭代器必须显式请求迭代下一个元素。**

```javascript
// 原文原代码，原样保留
var Iterator = function(obj) {
	var current = 0;
	var next = function() {
		current += 1;
	};
	
	var isDone = function() {
		return current >= obj.length;
	};
	
	var getCurrItem = function() {
		return obj[current];
	};
	
	return {
		next: next,
		isDone: isDone,
		getCurrItem: getCurrItem
	}
};
```

**改写 `compare`**：

```javascript
// 原文原代码，原样保留
var compare = function(iterator1, iterator2) {
	while (!iterator1.isDone() && !iterator2.isDone()) {
		if (iterator1.getCurrItem() !== iterator2.getCurrItem()) {
			throw new Error('不等');
		}
		iterator1.next();
		iterator2.next();
	}
}
var iterator1 = Iterator([1,2,3,4]);
var iterator2 = Iterator([1,2,3,5]);
```

| API | 作用 |
|---|---|
| **`next()`** | **前进一位**（`current += 1`） |
| **`isDone()`** | **是否迭代完毕**（`current >= obj.length`） |
| **`getCurrItem()`** | **取得当前元素**（`obj[current]`） |

> [!abstract] 内部 vs 外部（对比表，必背）
> | 对比项 | 内部迭代器（`each`） | 外部迭代器（`Iterator`） |
> |---|---|---|
> | 迭代规则由谁定 | **由迭代器内部定好** | **由调用方决定** |
> | 调用方式 | **一次初始调用搞定** | **必须显式请求迭代下一个元素**（`next()`） |
> | 适用 | 简单遍历 | **复杂/多序列/需中断**的场景 |
> | 本例中 | **无法同时迭代 2 个数组** | **可以**——`while (!it1.isDone() && !it2.isDone())` |
> | 灵活度 | 低 | **高**（代价是调用更繁琐） |

> [!tip] 呼应第 1 册
> 《现代前端技术解析》3.4.2 (10) 讲 ES6 的 `for...of` 与 Iterator：标准 Iterator 的 `next()` 返回 **`{done: false, value: item}`**——**`done` 就对应这里的 `isDone()`，`value` 就对应 `getCurrItem()`**。本书的 `Iterator` 是同一个思想的手写版。

#### 7.4 迭代类数组对象和字面量对象

**要点两条**：

1. **迭代器不仅可以迭代数组，还可以迭代类数组的对象。**
   - **比如 `arguments`、`{"0": a, "1": b, "2": c}` 等**——**只要被聚合的对象有 `length` 属性而且可以用下标访问，就可以被迭代**。
2. **在 JS 中，可以用 `for...in` 语句迭代普通字面量对象的属性。**

> [!warning] 原文笔误标注
> 语料中写作 **`{"0", "1", "2"}`**——**这是数组/集合写法，不是对象字面量**，应为 **`{"0": a, "1": b, "2": c}`** 形式的「键为下标字符串、且有 `length` 属性」的对象。

> [!note] 「能被迭代」的充要条件（本节核心）
> **① 有 `length` 属性；② 可以用下标访问。**
> 这与第 3 章 uncurrying 里「把任意对象（必须有 `length` 属性）当作 `this` 传入 `Array.prototype` 方法」是**同一条规则**——记住它，两处都能用。

#### 7.5 倒序迭代器

```javascript
// 原文原代码，原样保留
var reverseEach = function(ary, callback) {
	for (var l=ary.length-1 ; l>=0 ; l--)
		callback(l, ary[l]);
}
```

| 要点 | 说明 |
|---|---|
| **起点** | **`ary.length - 1`**（最后一个元素的下标） |
| **终点** | **`l >= 0`**（含 0） |
| **步进** | **`l--`** |

> [!warning] 原文笔误标注 / 不一致
> 1. 这里的回调调用是 **`callback(l, ary[l])`**，**没有用 `.call`**；而 7.2 的 `each` 用的是 **`callback.call(ary[i], i, ary[i])`**——**两处的 `this` 行为不一致**（倒序版回调内 `this` 不是元素）。原文照录。
> 2. `for` 循环体**只有一行且未加大括号**——**建议补上大括号**（呼应第 1 册 5.1.4 第 7 条「块代码推荐使用大括号包裹」）。

> [!question] 自测
> 1. 迭代器模式的定义？它解决了什么问题？
> 2. 内部迭代器与外部迭代器的三点区别？
> 3. 为什么外部迭代器能同时比较两个数组，而 `each` 不能？
> 4. 手写 `Iterator`（`next`/`isDone`/`getCurrItem`）？
> 5. 一个对象「能被迭代」的两个条件是什么？这与 uncurrying 的哪个前提相同？
> 6. 手写倒序迭代器 `reverseEach`？起点/终点/步进分别是？

### 第 8 章 发布-订阅模式

> [!abstract] 本章主线
> 全书篇幅最长、实战价值最高的模式之一。递进：**8.2 作用 → 8.4 自定义事件（售楼处模型）→ 8.5 通用实现（提取 `event` + `installEvent`）→ 8.6 取消订阅 → 8.7 网站登录实战 → 8.8 全局 Event 对象 → 8.10 先发布后订阅（离线事件）→ 8.11 命名空间 → 8.12 推模型与拉模型**。
> 一句话价值：**发布-订阅用「一个中间层」把「A 显式调用 B 的接口」变成「A 只管发消息、B 自己订阅」——从而彻底解耦。**

#### 8.2 发布-订阅模式作用

**两个作用（必背）**：

| # | 作用 | 说明 |
|---|---|---|
| **①** | **用于异步编程中，一种代替回调函数的方案** | 比如**可以订阅 ajax 请求的 `error`、`succ` 事件**等。**在异步编程中使用，无需过多关注对象在异步运行期间的内部状态，而只需要订阅感兴趣的事件发生点** |
| **②** | **可以取代对象之间的硬编码通知机制** | **一个对象不用再显式调用另外一个对象的某个接口**。**发布-订阅模式让两个对象松耦合地联系在一起**——**当有新订阅者出现时，发布者不需要修改代码，反过来也是**。**只要事先约定的事件名没变化** |

> [!warning] 语料缺失标注
> 本章语料**从 8.2 开始**，**未见 8.1 一节**（按体例推测为「发布-订阅模式的简介/现实中的例子：售楼处」）。此处不做补写。

#### 8.4 自定义事件

- **DOM 事件是典型的发布-订阅模式**。**还可以自定义一些事件完成发布-订阅。**

**实现发布-订阅的三个步骤（默写）**：

1. **指定发布者**；
2. **给发布者添加一个缓存列表，用于存放回调函数以便通知订阅者**；
3. **最后发布消息时，遍历缓存列表，依次触发里面存放的订阅者回调函数**。**回调函数可以填入一些参数，订阅者可以接收这些参数**。

**代码（售楼处 `salesOffices`）**：

```javascript
// 原文原代码，原样保留
var salesOffices = {};
salesOffices.clientList = []; // 缓存列表，存放回调
salesOffices.listen = function(key, fn) {	// 增加订阅者
	if (!this.clientList[key]) { // 如果还没有订阅过此类消息，给该消息创建一个缓存列表
		this.clientList[key] = [];
	}
	this.clientList[key].push(fn); // 订阅的消息添加进缓存列表
}
salesOffices.trigger = function() { // 发布消息
	var key = Array.prototype.shift.call(arguments) , //取出消息类型
	fns = this.clientList[key]; // 取出该消息对应的回调函数集合
	if (!fns || fns.length ==0) { // 如果没有订阅该消息，则返回
		return false;
	}	
	for (var i=0, fn; fn=this.clientList[i++]) {
		fn.apply(this, arguments); //发布时带上的消息
	}
}
```

**调用**：

```javascript
// 原文原代码，原样保留
salesOffices.listen('square88', function(price) { // 订阅key=square88的消息
	alert(price);
});
salesOffices.listen('square110', function(price) { // 订阅key=square110的消息
	alert(price);
});

salesOffices.trigger('square88', 200000); //  发布key=square88的消息
salesOffices.trigger('square110', 300000); //  发布key=square110的消息
```

| API | 作用 | 关键点 |
|---|---|---|
| **`listen(key, fn)`** | **增加订阅者** | **按 `key` 分类**：没订阅过就先建一个数组 |
| **`trigger(...)`** | **发布消息** | **用 `Array.prototype.shift.call(arguments)` 取出第一个参数作为 key**，**剩下的 arguments 原样传给回调** |
| **`clientList`** | **缓存列表** | 以 key 为索引存放回调数组 |

> [!warning] 原文笔误标注（重要，影响运行）
> `trigger` 里的循环写作 **`for (var i=0, fn; fn=this.clientList[i++])`** ——**遍历的是 `this.clientList` 而不是刚刚取出的 `fns`**。
> 正确应为 **`fn = fns[i++]`**。原文照录，**理解时请以 `fns` 为准**，否则整个 trigger 逻辑不成立。
> 另：`clientList` 初始化为 **`[]`（数组）**，但后续是**当字典用**（`clientList[key]`）——**更规范应初始化为 `{}`**（8.8 的全局版就改成了 `{}`）。

> [!warning] 语料缺失标注
> 编号从 **8.2** 直接跳到 **8.4**，**未见 8.3 一节**。此处不做补写。

#### 8.5 发布-订阅的通用实现

> [!note] 出发点
> **有没有办法给所有对象都添加发布-订阅功能呢？JavaScript 作为一门解释执行的语言，给对象动态添加职责是理所当然的。**

**做法：把发布-订阅功能提取出来，放在一个单独的对象内**：

```javascript
// 原文原代码，原样保留
var event = {
	clientList: [],
	listen: function(key, fn) {
		if (!this.clientList[key]) {
			this.clientList[key] = [];
		}
		this.clientList[key].push(fn); //订阅的消息加进缓存列表
	},
	trigger: function() {
		var key = Array.prototype.shift.call(arguments),
			fns = this.clientList[key];
		if (!fns || fns.length ==0) { // 如果没有订阅该消息，则返回
			return false;
		}	
		for (var i=0, fn; fn=this.clientList[i++]) {
			fn.apply(this, arguments); //发布时带上的消息
		}		
	}
}
```

**再定义一个 `installEvent` 函数，这个函数给所有对象都动态安装发布-订阅功能**：

```javascript
// 原文原代码，原样保留
var installEvent = function(obj) {
	for (var i in event) {
		obj[i] = event[i];
	}
}
```

**测试：给售楼处对象 `salesOffices` 动态增加发布-订阅功能**：

```javascript
// 原文原代码，原样保留
var salesOffices = {};
installEvent(salesOffices);
salesOffices.listen('square88', function(price) { // 订阅key=square88的消息
	alert(price);
});
salesOffices.listen('square110', function(price) { // 订阅key=square110的消息
	alert(price);
});
salesOffices.trigger('square88', 200000); //  发布key=square88的消息
salesOffices.trigger('square110', 300000); //  发布key=square110的消息
```

> [!warning] `installEvent` 的隐患（值得自己想明白）
> `for (var i in event) { obj[i] = event[i]; }` 是**浅拷贝引用**：
> - **`clientList` 是引用赋值**——**所有安装了 event 的对象共享同一个 `clientList`**！这会导致 A 订阅的消息在 B 上也能被 trigger 到。
> - 这与 8.4 的「每个发布者自己一份缓存列表」行为不同。
> **正确做法应为深拷贝或在 install 时给每个 obj 新建一份 `clientList`。** 原文照录，此处显式指出这一陷阱。

#### 8.6 取消订阅的事件

```javascript
// 原文原代码，原样保留
event.remove = function(key, fn) {
	var fns = this.clientList[key];
	if (!fns) { //如果对应的key的消息没有被人订阅，则直接返回
		return fasle;
	}
	if (!fn) { // 如果没有传入具体的回调函数，表示需要取消key对应消息的所有订阅
		fns && (fn.length =0);
	} else {
		for (var l=fns.length -1 ; l>=0 ; l--) { // 反向遍历订阅的回调函数列表
			var _fn = fns[l];
			if (_fn == fn) {
				fns.splice(1,1); // 删除订阅者的回调函数
			}
		}
	}
};
salesOffices.listen('square88', fn1 = function(price) { // 订阅key=square88的消息
	alert(price);
});
salesOffices.listen('square110', fn2 = function(price) { // 订阅key=square110的消息
	alert(price);
});
salesOffices.remove('square88', fn1); //  发布key=square88的消息
```

**逻辑分支**：

| 情况 | 行为 |
|---|---|
| **`fns` 不存在** | **直接返回**（该 key 没人订阅） |
| **没传 `fn`** | **取消该 key 的所有订阅**（清空数组） |
| **传了 `fn`** | **反向遍历**回调列表，**找到相同的就删掉** |

> [!warning] 为什么必须「反向遍历」
> **正向遍历时删除元素会导致下标错位**（删了第 i 个后，后面的元素前移，会漏检）。**倒序 `for (var l = fns.length - 1; l >= 0; l--)` 是删除数组元素的标准写法。**

> [!warning] 原文笔误标注（本段较多，务必留意）
> 1. **`return fasle`** 应为 **`return false`**。
> 2. **`fns && (fn.length = 0)`** ——**应为 `fns.length = 0`**（写成了 `fn.length`，而此时 `fn` 是 `undefined`，会直接抛错）。
> 3. **`fns.splice(1, 1)`** ——**应为 `fns.splice(l, 1)`**（写死成下标 1，删的永远是第二个元素，而不是匹配到的那个）。
> 4. 调用处注释「`salesOffices.remove('square88', fn1); // 发布key=square88的消息`」——**注释错误，这是「取消订阅」而非「发布」**。
> 5. `salesOffices.listen('square88', fn1 = function(...){})` 这种写法**依赖于「赋值表达式返回被赋的值」**，且 `fn1` 会成为隐式全局变量。

#### 8.7 网站登录

**场景**：网站开发，**header 头部、nav 导航、消息列表、购物车等模块的渲染都有一个共同条件——必须用 ajax 异步请求获取用户的登录信息**。比如**用户的名字和头像要显示在 header 模块里，而这两个字段都来自用户登录后返回的信息**。**至于 ajax 请求什么时候返回成功，这个没办法确定**。

##### 反面写法：用回调处理异步 → 产生强耦合

```javascript
// 原文原代码，原样保留
login.succ(function(data) {
	header.setAvatar(data);
	nav.setAvatar(data);
	message.setAvatar(data);
	...
});
```

> [!warning] 三条耦合症状（原文逐条，必背）
> 1. **现在登录模块是我们编写的，但我们必须了解 header 模块设置头像的方法叫 `setAvatar`**；
> 2. **header 模块也不能随意改变该方法名称，它自身也不能变成 `header1`**；
> 3. **如果新增模块，还要修改代码**。

##### 正面写法：用发布-订阅重构

**思路**：**对用户信息感兴趣的模块将自行订阅登录成功的消息事件。当登录成功时，只需要发布登录信息即可，而业务模块各自接收到信息后处理自己的业务。**

**发布方**：

```javascript
// 原文原代码，原样保留
$.ajax('http://xxx.com?login', function(data	) {
	login.trigger('loginSucc', data); //发布啊登录信息
});
```

**订阅方（各模块监听）**：

```javascript
// 原文原代码，原样保留
var header = (function() {
	login.listen('loginSucc', function(data) {
		header.setAvatar(data.avatar);
	});
	return {
		setAvatar: function(data) {
			// 设置登录模块效果
		}
	}
})();
```

> [!note] 收益（原文原话）
> **可以随时修改 `setAvatar` 方法名为别的**；**同样如果新增一个模块，只要按此添加代码即可**（**登录模块完全不用改**）。

| 对比 | 回调写法 | 发布-订阅写法 |
|---|---|---|
| 登录模块是否要知道其他模块的方法名 | **必须知道**（`header.setAvatar`） | **不需要**，只 `trigger('loginSucc', data)` |
| 其他模块能否自由改名 | **不能** | **能** |
| 新增模块 | **要改登录模块** | **只加一段 `listen` 即可** |

> [!warning] 原文笔误标注
> 注释「`//发布啊登录信息`」应为「`// 发布登录信息`」。

#### 8.8 全局的发布-订阅对象

**上述发布-订阅模式存在两个问题（必背）**：

1. **给每个对象都添加了 `listen` 和 `trigger` 方法，以及一个缓存列表 `clientList`，其实是浪费**；
2. **订阅者和发布者还是存在一定的耦合**——**至少订阅者要知道发布者（`salesOffices`）的名字**：

```javascript
// 原文原代码，原样保留
salesOffices.listen('square88', fn1 = function(price) { // 订阅key=square88的消息
	alert(price);
});
```

**解决方案**：**可以定义一个全局 `Event` 对象**——**订阅者不需要了解消息来自哪个发布者，发布者也不知道消息会推送给哪些订阅者**，**`Event` 作为一个类似「中介」的角色，把他们联系起来**。

```javascript
// 原文原代码，原样保留
var Event = (function() {
	var clientList = {},
	listen,
	trigger,
	remove;
	listen = function(key, fn) {
		if (!this.clientList[key]) {
			this.clientList[key] = [];
		}
		this.clientList[key].push(fn); 
	},
	trigger = function() {
		var key = Array.prototype.shift.call(arguments),
			fns = this.clientList[key];
		if (!fns || fns.length ==0) { 
			return false;
		}	
		for (var i=0, fn; fn=this.clientList[i++]) {
			fn.apply(this, arguments); 
		}		
	};
	remove = function(key, fn) {
		var fns = this.clientList[key];
		if (!fns) { 
			return fasle;
		}
		if (!fn) { 
			fns && (fn.length =0);
		} else {
			for (var l=fns.length -1 ; l>=0 ; l--) { 
				var _fn = fns[l];
				if (_fn == fn) {
					fns.splice(1,1); 
				}
			}
	};
	return {
		listen: listen,
		trigger: trigger,
		remove: remove
	}
})();
Event.listen('square88', function(price) {
	// ...
});
Event.trigger('square88', 2000);
```

> [!warning] 原文笔误/逻辑标注（本段重要）
> 1. **`clientList` 被定义在 IIFE 的闭包里（`var clientList = {}`），但 `listen`/`trigger`/`remove` 里却用的是 `this.clientList`** ——**二者不是同一个对象**。`this` 在 `Event.listen(...)` 调用下指向 `Event`（返回的字面量对象），**而 `Event` 上并没有 `clientList` 属性**。
>    **正确做法**：要么把 `clientList` 放进返回的对象里，要么在函数里直接用闭包变量 `clientList`（去掉 `this.`）。
> 2. `listen` 结尾用了 **逗号 `,`**（`},`）而不是分号，接 `trigger = function(){...};` ——**原文标点混乱**。
> 3. `trigger` 里仍有 **`fn = this.clientList[i++]`**（应为 `fns[i++]`）。
> 4. `remove` 里仍有 **`return fasle`**、**`fn.length = 0`**（应为 `fns.length = 0`）、**`fns.splice(1, 1)`**（应为 `splice(l, 1)`）。
> 以上均原文照录并显式标注。

> [!note] 全局 Event 的价值与代价
> **价值**：**订阅者不需要知道发布者名字**——彻底解耦，也避免了每个对象都挂一份 `listen/trigger/clientList` 的浪费。
> **代价**：**引入了一个全局对象**；**且所有消息名挤在一个 `clientList` 里** → 引出 8.11 的**命名冲突**问题。

> [!tip] 与第 14 章对照
> 全局 `Event` 扮演的正是**「中介」角色**——第 14 章中介者模式讲的是同一件事的另一种形态（对象间网状耦合 → 都改为与中介者通信）。复习时两章一起看。

#### 8.10 必须先订阅再发布吗

> [!note] 答案
> **不一定。**

**场景**：**在某些情况下，需要将消息先保存，等到有对象来订阅它的时候，再重新把消息发布给订阅者**——**就如 QQ 中的离线消息**。
**在网站的例子中，由于获取用户信息的是 ajax 异步操作，有时候它返回得很快，而此时用户导航模块的代码还没加载完成（特别是使用了一些惰性加载技术后）**。**这需要发布-订阅模式有「先发布后订阅」的能力。**

**实现思路（原文逐步）**：

1. **需要建立一个「离线事件堆栈」**；
2. **当事件发布的时候，如果此时还没有订阅者订阅该事件，需要把发布事件的动作包裹在一个函数里**；
3. **这些包装函数将被存入堆栈中**；
4. **等到终于有对象来订阅此事件的时候，将遍历堆栈并依次执行这些函数**，即**重新发布里面的事件**；
5. **重新发布只能执行一次**。

> [!warning] 语料缺失标注
> 编号从 **8.8** 直接跳到 **8.10**，**未见 8.9 一节**。此处不做补写。

#### 8.11 全局事件的命名冲突

**问题**：**全局的发布-订阅对象里只有一个 `clientList` 存放消息名和回调函数，难免会出现事件名冲突**。
**解决方案**：**可以给 Event 对象提供创建命名空间的能力。**

**对上述两个功能（先发布后订阅 + 命名空间），调用方法**：

```javascript
// 原文原代码，原样保留
// 先发布后订阅
Event.trigger('click', 1);
Event.listen('click', function(a) {
	...
});
// 使用命名空间
Event.create('namespace1').listen('click', function(a) {
	...
});
Event.create('namespace1').trigger('click', 1);
```

**完整代码实现**：

```javascript
// 原文原代码，原样保留
var Event = (function () {
    var global = this,
        Event,
        _default =’default’;
    Event = function () {
        var _listen,
            _trigger,
            _remove,
            _slice =Array.prototype.slice,
            _shift =Array.prototype.shift,
            _unshift =Array.prototype.unshift,
            namespaceCache = {},
            _create,
            find,
            each = function (ary, fn) {
                var ret;
                for (var i = 0, l =ary.length; i < l; i++) {
                    var n = ary[i];
                    ret = fn.call(n, i,n);
                }
                return ret;
            };
        _listen = function (key, fn, cache) {
            if (!cache[key]) {
                cache[key] = [];
            }
            cache[key].push(fn);
        };
        _remove = function (key, cache, fn) {
            if (cache[key]) {
                if (fn) {
                    for (var i = cache[key].length; i >= 0; i--) {
                        if (cache[key] === fn) {
                           cache[key].splice(i, 1);
                        }
                    }
                } else {
                    cache[key] = [];
                }
            }
        };
        _trigger = function () {
            var cache = _shift.call(arguments),
                key =_shift.call(arguments),
                args = arguments,
                _self = this,
                ret,
                stack = cache[key];
            if (!stack || !stack.length) {
                return;
            }
            return each(stack, function () {

                return this.apply(_self, args);
            })
        };
        _create = function (namespace) {
            var namespace = namespace || _default;
            var cache = {},
                offlineStack = [],
                ret = {
                    listen: function (key, fn, last) {
                        _listen(key, fn,cache);
                        if (offlineStack === null) {
                            return;
                        }
                        if (last === 'last') {
                           offlineStack.length && offlineStack.pop()();
                        } else {
                           each(offlineStack, function (){
                                this();
                            })
                        }
                        offlineStack = null;
                    },
                    one: function (key, fn, last) {
                        _remove(key,cache);
                        this.listen(key, fn, last);
                    },
                    remove: function (key, fn) {
                        _remove(key,cache, fn);
                    },
                    trigger: function () {
                        var fn, args, _self = this;
                       _unshift.call(arguments, cache);
                        args = arugments;
                        fn = function () {
                            return _trigger.appley(_self, args);
                        };
                        if (offlineStack) {
                            return offlineStack.push(fn);
                        }

                        return fn();
                    }
                };

            return namespace ? (namespaceCache[namespace] ?namespaceCache[namespace] : namespaceCache[namespace] = ret) : ret;
        };

        return {
             careate:_create,
             one:function(key,fn,last){
                var event = this.create();
                event.one(key,fn,last);
             },
             remove:function(key,,fn){
                var event = this.create();
                event.remove(key,fn);
             },
             listen:function(key,fn,last){
                var event = this.create();
               event.listen(key,fn,last);
             },
             trigger:function(){
                var event = this.create();
                event.trigger.apply(this,arguments);
             }
        }
    }
    return Event;
})();
```

**结构解读（这段代码很密，务必拆开看）**：

| 元素 | 作用 |
|---|---|
| **外层 IIFE** | 返回一个**构造函数 `Event`**（可以用 `new Event()` 创建独立的事件实例） |
| **`namespaceCache`** | **以命名空间名为 key 缓存 `ret` 对象**——同名空间只创建一次 |
| **`_default = 'default'`** | **默认命名空间名** |
| **`_create(namespace)`** | **创建一个命名空间**，返回 `{listen, one, remove, trigger}` |
| **`cache`** | 该命名空间**自己的**回调缓存（**解决了命名冲突**） |
| **`offlineStack`** | **离线事件堆栈**——实现「先发布后订阅」 |
| **`_listen` / `_remove` / `_trigger`** | **私有实现函数**，都**接受 `cache` 作为参数**（而不是用 `this.clientList`）——**这是对 8.8 `this.clientList` 问题的修正** |
| **`each(ary, fn)`** | 内部的小迭代器（呼应第 7 章） |
| **`one(key, fn, last)`** | **先 `_remove` 再 `listen`**——**保证只订阅一次** |
| **`last === 'last'`** | 离线堆栈只**执行最后一个**（`.pop()()`）；否则**全部执行** |
| **`offlineStack = null`** | **执行后置 null**，**保证「重新发布只能执行一次」** |

**关键机制：先发布后订阅怎么工作**：

1. `trigger` 时若 **`offlineStack` 存在**（说明还没人订阅过）→ **把「发布动作」包成 `fn` push 进堆栈**，**不真正发布**；
2. 当有人 `listen` 时 → **`_listen` 先把回调注册进 `cache`**，然后**遍历 `offlineStack` 依次执行**（此时 `cache` 里已经有回调了，所以 `_trigger` 能找到订阅者）；
3. **执行完把 `offlineStack` 置为 `null`** → 下次再 `trigger` 时就走 `return fn()` 直接发布了。

> [!warning] 原文笔误标注（本段极其密集，逐一列出）
> 1. **`_default =’default’`** 使用了**中文/弯引号** `’`，应为英文引号 `'default'`。
> 2. **`args = arugments;`** 应为 **`arguments`**。
> 3. **`_trigger.appley(_self, args)`** 应为 **`apply`**（`appley` 拼写错误）。
> 4. 返回对象里 **`careate: _create`** 应为 **`create`**（字母顺序错）。
> 5. **`remove:function(key,,fn)`** ——**多了一个逗号**，是语法错误。
> 6. 返回的 4 个方法里都调用 **`this.create()`**，但返回对象上定义的是 **`careate`**——**名字对不上，实际会报 `this.create is not a function`**。
> 7. `_remove` 里的判断 **`if (cache[key] === fn)`** 应为 **`if (cache[key][i] === fn)`**（比较的是整个数组与单个函数，永远为 false）。
> 8. `_remove` 的循环 **`for (var i = cache[key].length; i >= 0; i--)`** ——**起点应为 `length - 1`**，否则第一次 `cache[key][length]` 是 `undefined`。
> 9. `one` 里 **`_remove(key, cache)`** **少传了 `fn` 参数**（签名是 `_remove(key, cache, fn)`），**结果会清空该 key 的所有订阅**。
> 10. `_trigger` 里 `each(stack, function(){ return this.apply(_self, args); })` 依赖 `each` 内部 `fn.call(n, i, n)` 把 `this` 指向元素——**这是对的，但极易看漏**。
> 以上均原文照录并显式标注，**不要照抄这段代码**。

#### 8.12 JavaScript 中的发布-订阅模式

**两种模型（对比表，必背）**：

| 模型 | 机制 | 优点 | 缺点 |
|---|---|---|---|
| **推模型（push）** | **在事件发生时，发布者一次性把所有更改的状态和数据都推送给订阅者** | 订阅者**直接拿到数据**，简单 | — |
| **拉模型（pull）** | **发布者仅仅通知订阅者事件已经发生**；此外**发布者需要提供一些接口供订阅者主动拉取数据** | **可以让订阅者「按需获取」** | **有可能让发布者变成一个「门户大开」的对象**，**同时增加了代码复杂度** |

> [!note] JS 中的惯例
> **在 JS 中，一般使用 `Function.prototype.apply` 把所有参数都推送给订阅者。**
> 即：本章全部实现（`fn.apply(this, arguments)`）都是**推模型**。

> [!question] 自测
> 1. 发布-订阅的两个作用？它相比回调解决了什么耦合？
> 2. 实现自定义发布-订阅的三个步骤？
> 3. `trigger` 里为什么要用 `Array.prototype.shift.call(arguments)`？
> 4. `installEvent` 的浅拷贝会带来什么问题？
> 5. 取消订阅时为什么必须反向遍历？
> 6. 网站登录案例中，回调写法有哪三条耦合症状？改用发布-订阅后的收益？
> 7. 全局 Event 解决了哪两个问题？带来了什么新问题？
> 8. 「先发布后订阅」的离线堆栈是怎么工作的？为什么执行完要置 `null`？
> 9. 命名空间解决了什么？`_create` 返回的 `ret` 里有哪些方法？
> 10. 推模型与拉模型的区别？JS 通常用哪种？

### 第 9 章 命令模式

> [!abstract] 本章主线
> 场景：**假设按钮的开发和「点击后行为」的开发是不同的人，那么按钮点击后的 onclick 事件如何处理？**
> 递进：**9.2 菜单程序（面向对象版：Command + Receiver）→ 9.3 JS 中的命令模式（闭包版，全书最精彩的一节）→ 9.4 撤销命令 → 9.5 撤销和重做（宏录制/回放）→ 9.7 宏命令**。
> 9.3 的核心论断必背：**命令模式的由来，其实是「回调函数」的一个面向对象的替代品。在 JS 里，命令模式早已融入语言之中。**

#### 9.2 命令模式的例子——菜单程序

> [!note] 解决的问题
> **使用命令模式，点击按钮后，向某些负责具体行为的对象发送请求，这些对象就是请求的接收者。**
> **解开按钮和负责具体行为对象之间的耦合。**

**HTML**：

```html
<!-- 原文原代码，原样保留 -->
<body>
	<button id="button1">点击</button>
</body>
<script>
	var button1 = docuemnt.getElementById('button1');
</script>
```

**定义 `setCommand` 函数——负责往按钮上安装命令**：

```javascript
// 原文原代码，原样保留
var setCommand = function(button, comamnd) {
	button.onclick = function() {
		command.execute();
	}
}
```

> [!note] 约定（关键）
> **点击按钮会执行某个 command 命令**，**执行命令的动作被约定为调用 command 对象的 `execute()` 方法**。
> **虽然不知道这条命令代表什么操作，但负责开发按钮的人不关心这些——它只需要预留好安装命令的接口。**

**点击后的行为（接收者 Receiver）**：

```javascript
// 原文原代码，原样保留
var MenuBar = {
	refresh: function() {
		// 刷新
	}
}
```

**把这些行为封装到命令中（命令对象 Command）**：

```javascript
// 原文原代码，原样保留
var RefreshMenuBarCommand = function(recevier) {
	this.receiver = receiver;
}
RefreshMenuBarCommand.prototype.execute = function() {
	this.receiver.refresh();
}
```

**最后把命令接收者传入 command 对象，并把 command 对象安装在 button 上**：

```javascript
// 原文原代码，原样保留
var refreshMenuBarCommand = new RefreshMenuBarCommand(MenuBar);
setCommand(button1, refreshMenuBarCommand);
```

**三个角色对照**：

| 角色 | 本例中的对应 | 职责 |
|---|---|---|
| **发布者 / 调用者（Invoker）** | **`button1`** | 只管触发，**不关心做什么** |
| **命令对象（Command）** | **`RefreshMenuBarCommand`** | **约定一个 `execute()` 接口**，内部持有接收者 |
| **接收者（Receiver）** | **`MenuBar`** | **真正干活的对象**（`refresh()`） |

> [!warning] 原文笔误标注（本段集中）
> 1. **`docuemnt.getElementById`** 应为 **`document.getElementById`**。
> 2. `setCommand` 的形参写作 **`comamnd`**，但函数体里用的是 **`command.execute()`**——**拼写不一致**。
> 3. 构造器形参写作 **`recevier`**，但赋值时是 **`this.receiver = receiver`**——**同样不一致**（应为 `receiver`）。
> 4. 另：变量名多处 **`reciver`**（9.3、9.5 也有）——**应为 `receiver`**。

> [!warning] 语料缺失标注
> 本章语料**从 9.2 开始**，**未见 9.1 一节**。此处不做补写。

#### 9.3 JavaScript 中的命令模式

> [!question] 原文先发难（必背的反思）
> **所谓的命令模式，看起来就是给对象的某个方法取了 `execute` 的名称**，**引入 command 对象和 receiver 这两个「无中生有」的角色，无非是把简单的事情复杂化了**。
> **即使不用命令模式，下面几行代码也能实现：**

**写法一：最朴素的回调**：

```javascript
// 原文原代码，原样保留
var bindClick = function(button, func) {
	button.click = func;
};

var MenuBar = {
	refresh: function() {
		..
	}
}
bindClick(button, MenuBar.refresh);
```

> [!warning] 原文笔误标注
> **`button.click = func;`** 应为 **`button.onclick = func;`**（缺 `on`）。

> [!abstract] 核心论断（本章最重要的一段，必背）
> **命令模式的由来，其实是「回调函数」的一个面向对象的替代品。**
> **JavaScript 作为函数式语言，命令模式早已融入语言之中。**
> - **运算块不一定要封装在 `command.execute` 方法中，也可以封装在普通函数中**；
> - **函数作为一等对象，可以被四处传递**；
> - **即使仍然需要接收者，闭包也可以完成此功能**；
> - **使用闭包的命令模式，接收者被封闭在闭包产生的环境中，执行命令的操作更简单——仅仅执行回调函数即可。**

**写法二：闭包版命令模式（推荐）**：

```javascript
// 原文原代码，原样保留
var setCommand = function(button, func) {
	button.onclick = function() {
		func();
	}
};
var MenuBar = {
	refresh: function() {
		...
	}
}
var RefreshMenuBarCommand = function(reciver) {
	return function() {
		reciver.refresh();
	}
};
var refreshMenuBarCommand = RefreshMenuBarCommand(MenuBar);
setCommand(buttonn, refreshMenuBarCommand);
```

> **写法三：如果还是想保留 `execute` 这个约定接口**：

```javascript
// 原文原代码，原样保留
var setCommand = function(button, command) {
	button.onclick = function() {
		command.execute();
	}
};
var RefreshMenuBarCommand = function(reciver) {
	return {
		execute: function() {
			reciver.refresh();
		}
	}
};
```

**三种写法对比**：

| 写法 | Command 的形态 | 是否需要 `new` | 接收者怎么传 |
|---|---|---|---|
| 9.2 面向对象版 | **构造函数 + `prototype.execute`** | **是** | `this.receiver = receiver` |
| 9.3 闭包版（纯函数） | **一个返回函数的函数** | **否**（直接调用） | **闭包捕获 `receiver`** |
| 9.3 闭包版（带 execute） | **一个返回 `{execute}` 的函数** | **否** | **闭包捕获 `receiver`** |

> [!note] 为什么闭包版更好
> **接收者被封闭在闭包产生的环境中**——**不需要 `this.receiver` 这样的属性赋值，也不需要 `new`**，**执行命令只是 `func()`**。
> 这正是第 3 章「高阶函数」思想的直接落地。

> [!warning] 原文笔误标注
> **`setCommand(buttonn, refreshMenuBarCommand);`** 中的 **`buttonn`** 应为 **`button1`**（多了一个 `n`）。

#### 9.4 撤销命令

**命令模式的作用不仅是封装运算块，而且可以很方便地给命令对象增加撤销操作。**

**基础版（只能执行）**：

```javascript
// 原文原代码，原样保留
var MoveCommand = function(receiver, pos) {
	this.receiver = receiver;
	this.pos = pos;
}
MoveCommand.prototype.execute = function() {
	this.receiver.start(...);
}

var moveCommand;

moveBtn.click = function() {
	var animate = new Animate(ball);
	moveCommand = new MoveCommand(animate, pos.value);
	moveCommand.execute();
}
```

**增加撤销操作（增加 `oldPos` + `undo`）**：

```javascript
// 原文原代码，原样保留
var MoveCommand = function(receiver, pos) {
	this.receiver = receiver;
	this.pos = pos;
	this.oldPos = null;
}
MoveCommand.prototype.execute = function() {
	this.receiver.start(...);
	this.oldPos = ...
}
MoveCommand.prototype.undo = function() {
	this.receiver.start(...); // 移动到oldPos
}

var moveCommand;

moveBtn.click = function() {
	var animate = new Animate(ball);
	moveCommand = new MoveCommand(animate, pos.value);
	moveCommand.execute();
}

cancelBtn.click = function() {
	moveCommand.undo();
}
```

| 字段 / 方法 | 作用 |
|---|---|
| **`this.pos`** | **目标位置**（`execute` 要移动到的地方） |
| **`this.oldPos`** | **执行前的位置**，**在 `execute` 时记录下来**——这是撤销能成立的关键 |
| **`execute()`** | 执行移动，**并保存 `oldPos`** |
| **`undo()`** | **移动到 `oldPos`** |

> [!warning] 原文笔误标注
> 两处 **`moveBtn.click = function()`** / **`cancelBtn.click = function()`** 应为 **`onclick`**（缺 `on`）。

> [!note] 设计要点
> **命令对象因为持有了「执行前后」的完整状态，才能支持撤销**——这是「把请求封装成对象」相比「直接调函数」的**实质收益之一**（呼应 9.3：闭包版也能做到，只要把 oldPos 也放进闭包）。

#### 9.5 撤销和重做

**原理（必背）**：

- **撤销**：**将一系列执行过的命令存储起来，然后依次执行它们对应的 `undo`**。
- **重做**：**有时候 `undo` 无法让对象回到 `execute` 之前的状态**——此时**可以把状态清空，然后把刚才执行过的命令重新执行一遍，这就是重做**，**是逆转不可逆命令的好方法**。
- **例子**：**如画图时，如果想擦除之前的图像比较麻烦，最好是可以清空画布，重新画。**

**例子：街头霸王（Ryu）按键录制与回放**：

```javascript
// 原文原代码，原样保留
var Ryu = {
	attack: function() {
		..
	},
	defense: function() {
		..
	},
	jump: function() {
		..
	},
	crouch: function() {
		..
	}
};
var makeComamnd = function(reciver, state) { // 创建命令
	return function() {
		receiver[state]();
	}
}

var command = {
	"119": "jump",
	"115": "crouch"
	..
}
var commandStack = []; //保存命令的堆栈
document.onkeypress = function(ev) {
	var keyCode = ev.keyCode,
	command = makeCommand(Ryu, command[keyCode]);
	if (command) {
		command();
		commandStack.push(command); // 将执行过的命令放到堆栈
	}
}
//重做
var redo = function(){
	var command;
	while (command = commandStack.shift()) {
		command();
	}
}
```

| 要素 | 说明 |
|---|---|
| **`Ryu`（接收者）** | 提供 `attack` / `defense` / `jump` / `crouch` 四个动作 |
| **`makeCommand(receiver, state)`** | **创建命令**——**返回一个闭包函数**，调用时执行 `receiver[state]()` |
| **`command` 映射表** | **键码 → 动作名**：`"119": "jump"`（W 键）、`"115": "crouch"`（S 键） |
| **`commandStack`** | **保存命令的堆栈** |
| **`document.onkeypress`** | 按键时**创建命令 → 立即执行 → push 进堆栈** |
| **`redo()`** | **`while (command = commandStack.shift()) command();`** ——**依次取出并重新执行** |

> [!note] 这里的「闭包命令」为什么天然可重放
> `makeCommand(Ryu, 'jump')` 返回的函数**把 `receiver` 和 `state` 都封进了闭包**——**它是一个自包含的执行单元**，可以被存进数组、反复调用。这就是 9.3 说的「函数作为对象，可以被四处传递」。

> [!warning] 原文笔误标注
> 1. 定义处 **`var makeComamnd = function(reciver, state)`**，调用处却是 **`makeCommand(Ryu, command[keyCode])`**——**函数名 `makeComamnd` 与 `makeCommand` 不一致**。
> 2. 形参 **`reciver`** 与函数体内 **`receiver[state]()`** 不一致（应为 `receiver`）。
> 3. **`var command = {...}` 与 `document.onkeypress` 里的 `command = makeCommand(...)` 同名覆盖**——**局部变量 `command` 覆盖了映射表 `command`**，第二次按键后映射表就被破坏了。原文照录，此处显式标注。

#### 9.7 宏命令

**定义**：**一次执行一组命令。**

**创建各个命令**：

```javascript
// 原文原代码，原样保留
var closeCommand = {
	execute: function() {
	}
};
var openPcCommand = {
	execute: function() {
	}
};
```

**定义宏命令**——**用 `add` 方法把子命令添加进宏命令，当调用宏命令 `execute` 时，迭代调用子命令的 `execute`**：

```javascript
// 原文原代码，原样保留
var MacroCommand = function() {
	return {
		commandList: [],
		add: function(command) {
			this.commandList.push(command);
		},
		execute: function() {
			for (var i=0 , command; command = this.commandList[i++]) {
				command.execute();
			}
		}
	}
}
var macroCommand = MacroCommand();
macroCommand.add(closeCoammand);
macroCommand.add(openPcCommand);
macroCommand.execute();
```

| 方法 | 作用 |
|---|---|
| **`add(command)`** | 把子命令 push 进 `commandList` |
| **`execute()`** | **迭代调用所有子命令的 `execute()`** |

> [!note] 原文的重要观察（必背）
> **上述命令没有 receiver 信息，它本身就包含了执行请求的行为。它退化到和策略模式相近。**

> [!tip] 命令模式 vs 策略模式（易混，务必分清）
> | 对比 | 命令模式 | 策略模式 |
> |---|---|---|
> | 封装的是什么 | **一个「请求/动作」**（含接收者、可撤销、可排队、可记录） | **一个「算法/规则」**（可互换的计算方式） |
> | 目的 | **解耦发送者与接收者**；支持撤销、排队、宏、日志 | **替换算法，消除 if-else** |
> | 是否有接收者 | **通常有**（`receiver`） | **没有**（策略自己就是算法） |
> | 接口名 | **约定为 `execute()`** | **任意（如 `calculate()`）** |
> | 当命令「自带行为、没有 receiver」时 | **就退化得和策略模式相近**（原文原话） | — |

> [!warning] 原文笔误标注
> **`macroCommand.add(closeCoammand);`** 中的 **`closeCoammand`** 应为 **`closeCommand`**。
> 另：**编号从 9.5 直接跳到 9.7**，**未见 9.6 一节**，此处不做补写。

> [!question] 自测
> 1. 命令模式的三个角色（Invoker / Command / Receiver）及其职责？
> 2. 为什么说「命令模式的由来是回调函数的一个面向对象的替代品」？
> 3. JS 闭包版命令模式相比面向对象版好在哪？手写 `RefreshMenuBarCommand` 的闭包版？
> 4. 撤销命令为什么要记录 `oldPos`？
> 5. 撤销与重做的区别？什么情况下只能用重做？
> 6. 手写 `makeCommand` + `redo`（按键回放）？
> 7. 手写 `MacroCommand`？为什么说「没有 receiver 的命令退化得和策略模式相近」？
> 8. 命令模式 vs 策略模式的四点区别？

### 第 10 章 组合模式

> [!abstract] 本章主线
> 核心思想：**组合模式用「树形结构」把「部分-整体」关系表达出来，使得用户对「单个对象」和「组合对象」的使用具有一致性。**
> 本章语料保留下来的部分是 **10.4「更强大的宏命令」**——**用组合模式改造第 9 章的宏命令，使宏命令可以再包含宏命令，形成命令树。**

> [!warning] 语料缺失标注（本章缺失严重，务必对照原书补齐）
> 本章语料**只保留了 10.4 一节**，**未见 10.1、10.2、10.3**（按体例推测应为「组合模式回顾 / 扫描文件夹的例子 / 一些值得注意的地方」等内容）。
> **文件夹与文件、扫描文件夹等组合模式的经典示例在本语料中完全没有出现。** 此处不做补写。

#### 10.4 更强大的宏命令

> [!note] 出发点
> **下面的代码可以随意组合，使用组合模式**——**宏命令里不仅可以放「叶子命令」，还可以放「另一个宏命令」**。

##### (1) 宏命令组合成树

```javascript
// 原文原代码，原样保留
var closeCommand = {
	execute: function() {
	}
};
var openPcCommand = {
	execute: function() {
	}
};
var MacroCommand = function() {
	return {
		commandList: [],
		add: function(command) {
			this.commandList.push(command);
		},
		execute: function() {
			for (var i=0 , command; command = this.commandList[i++]) {
				command.execute();
			}
		}
	}
}
var macroCommand1 = MacroCommand();
macroCommand1.add(closeCoammand);
macroCommand1.add(openPcCommand);
// 假设还有其他的命令
var macroCommand2 = MacroCommand();
macroCommand2.add(coammand_a);
macroCommand2.add(coammand_b);
// 最终将所有命令组合在一起
var final =  MacroCommand();
final.add(macroCommand1);
final.add(macroCommand2);
final.execute();
```

> [!abstract] 核心结论（必背）
> **所有的树根节点都只是抽象的，它将执行任务分发到最终的叶子节点（实际的命令，如 `closeCommand`、`command_a`），然后叶子节点被执行。**

| 层级 | 角色 | 本例中的对应 |
|---|---|---|
| **根节点 / 树枝节点（Composite）** | **只做分发** | **`final`、`macroCommand1`、`macroCommand2`** |
| **叶子节点（Leaf）** | **真正执行** | **`closeCommand`、`openPcCommand`、`command_a`、`command_b`** |

> [!note] 为什么叫「一致的使用」
> **根节点与叶子节点都实现了同一个接口 `execute()`**——所以 `final.add(macroCommand1)` 与 `macroCommand1.add(closeCommand)` **写法完全一样**，调用方**不需要区分**自己操作的是组合还是单个命令。这就是组合模式的价值。

##### (2) 叶子节点的 `add` 应该抛出异常

> [!warning] 设计要点
> **对于上述叶子节点的命令，它们的 `add` 方法应该不能增加子命令了，所以应该给它们的 `add` 方法抛出异常。**

```javascript
// 原文原代码，原样保留
var closeCommand = {
	execute: function() {
	},
	add: function() {
		throw new Error("...");
	}
};
```

> [!note] 这是组合模式的一个经典权衡
> **优点**：**保证类型安全**——误用会立刻报错。
> **缺点**：**违反了「透明性」**（叶子与组合的接口不再完全一致）。
> 两种流派：**透明方式**（叶子也实现 `add`，但抛异常）vs **安全方式**（叶子干脆不实现 `add`，由调用方判断）。**本书采用的是透明方式。**

##### (3) 引用父对象

**为什么需要父引用（原文两条）**：

1. **因为有时候可能需要请求从子节点往上向父节点冒泡传递**；
2. **如果要删除某个子节点时，需要删除其父节点保存的它的引用，此时就要通过父对象找到父节点**。

**叶子节点增加 `parent` 与 `remove`**：

```javascript
// 原文原代码，原样保留
var closeCommand = {
	this.parent = null;
	execute: function() {
	},
	add: function() {
		throw new Error("...");
	},
		remove: function() {
			if (!this.parant) { // 根节点或树外游离节点
				return;
			}
			for (var comamnds = this.parent.commandList, l=comamnds.length-1; l>=0 ; l--) {
				var command = comamnds[l];
				if (command == this) { // 遍历父节点保存的子节点列表，删除要删除的子节点
					comamnds.splice(l, 1);
				}
			}
		}	
};
```

**组合节点（`MacroCommand`）同样增加 `parent` 与 `remove`，并在 `add` 时设置父引用**：

```javascript
// 原文原代码，原样保留
var MacroCommand = function() {	
	return {		
		this.parent = null;
		commandList: [],
		add: function(command) {
			command.parent = this;
			this.commandList.push(command);
		},
		execute: function() {
			for (var i=0 , command; command = this.commandList[i++]) {
				command.execute();
			}
		},
		remove: function() {
			if (!this.parant) { // 根节点或树外游离节点
				return;
			}
			for (var comamnds = this.parent.commandList, l=comamnds.length-1; l>=0 ; l--) {
				var command = comamnds[l];
				if (command == this) { // 遍历父节点保存的子节点列表，删除要删除的子节点
					comamnds.splice(l, 1);
				}
			}
		}
	}
}
```

**`add` 里的关键一行**：

```javascript
command.parent = this;   // 添加子节点时，同时把子节点的 parent 指向自己
```

**`remove` 的逻辑**：

| 步骤 | 说明 |
|---|---|
| ① | **`if (!this.parent) return;`** ——**根节点或树外游离节点，无从删除** |
| ② | **取父节点的 `commandList`，从后往前遍历**（`l = commandList.length - 1`） |
| ③ | **找到 `command === this` 的那一项，`splice(l, 1)` 删除** |

> [!warning] 原文笔误标注（本段极其密集）
> 1. **`var closeCommand = { this.parent = null; ... }`** ——**对象字面量里不能用 `this.parent = null;`**，是**语法错误**。正确应写作 **`parent: null,`**。`MacroCommand` 的 `return { this.parent = null; ... }` 同样如此。
> 2. **`this.parant`**（两处 `remove` 里）应为 **`this.parent`**。
> 3. **`comamnds`**（多处）应为 **`commands`**。
> 4. 调用处 **`macroCommand1.add(closeCoammand);`** 应为 **`closeCommand`**；**`coammand_a`、`coammand_b`** 应为 **`command_a`、`command_b`**。
> 5. 叶子节点的 `remove` 里遍历的是 **`this.parent.commandList`**，但**叶子节点并无 `commandList`**——此处取的是**父节点**的列表，逻辑正确，但极易误读。
> 以上均原文照录，**不要照抄这段代码**。

> [!info] 建议复习原书图表：组合模式的树形结构图（宏命令树 / 文件夹-文件树）
> 核心结论：**树上的「组合节点」与「叶子节点」共享同一个接口（本例是 `execute()`）**；组合节点的 `execute` 只是**把请求递归分发下去**，**真正干活的是叶子**。有了 `parent` 引用后，请求还可以**自底向上冒泡**。

> [!question] 自测
> 1. 组合模式解决什么问题？「一致性」指的是什么一致？
> 2. 宏命令树里，谁是 Composite、谁是 Leaf？
> 3. 为什么叶子节点要给 `add` 抛异常？这属于「透明方式」还是「安全方式」？
> 4. 为什么需要 `parent` 引用？举出原文给的两个理由。
> 5. 手写带 `parent` 的 `add` 与 `remove`？为什么 `remove` 要反向遍历？

### 第 11 章 模板方法模式

> [!abstract] 本章主线
> **它是一种基于继承的设计模式——将各个子类的相同行为抽象到父类，每个子类进行不同的实现。**
> 递进：**11.2.3 泡茶和冲咖啡的例子（继承版）→ 11.3 抽象类（JS 没有抽象类的两个变通方案）→ 11.5 钩子方法 → 11.7 不使用继承实现模板方法（好莱坞原则）**。
> 本章真正的落点是 **11.7**：**JS 里可以完全不用继承，用「把函数作为参数传入」实现同样的效果**——这又一次印证了第 1 章「JS 多态与生俱来、无需继承」的结论。

> [!warning] 语料缺失标注
> 本章语料**从 11.2.3 开始**，**未见 11.1、11.2（及 11.2.1/11.2.2）**；且**编号 11.4、11.6 缺失**。此处不做补写，复习时请对照原书补齐。

#### 11.2.3 泡茶和冲咖啡的例子

**场景**：**假设泡茶和冲咖啡，它们都会经历一系列动作，比如把水煮沸、用水泡等。**

**父类 `Beverage`（模板方法在这里）**：

```javascript
// 原文原代码，原样保留
var Beverage = function() {};

Beverage.prototype.boilWater = function() {
	...
};  // 共同方法，由父类实现
Beverage.prototype.brew = function() {};  // 空方法，由子类实现
Beverage.prototype.pourInCup = function() {};  // 空方法，由子类实现
Beverage.prototype.init = function() {
	this.boilWater();
	this.brew();
	this.pourInCup();
}; 
```

| 方法 | 性质 |
|---|---|
| **`boilWater()`** | **共同方法，由父类实现** |
| **`brew()`** | **空方法，由子类实现**（泡的方式不同） |
| **`pourInCup()`** | **空方法，由子类实现** |
| **`init()`** | **模板方法**——**固定了算法骨架（煮沸 → 泡 → 倒进杯子），把可变步骤留给子类** |

**创建茶和咖啡的子类**：

```javascript
// 原文原代码，原样保留
var Coffee = function() {};
Coffee.prototype = new Beverage();
// 子类重写的方法
Coffee.prototype.brew = function() {
	...
}
..
var coffee = new Coffee();
Coffee.init();
```

> [!warning] 原文笔误标注
> 最后一行 **`Coffee.init();`** ——**`Coffee` 是构造函数，应调用实例的方法**，**应为 `coffee.init()`**。原文照录。

> [!note] 模板方法的两个组成部分（必背）
> 1. **抽象父类**：**封装子类的算法框架**，包括**实现一些公共方法**以及**封装子类中所有方法的执行顺序**；
> 2. **具体子类**：**通过继承抽象类，继承整个算法结构，并可以选择重写父类的方法**。
> 本节里 `init()` 就是那个「封装执行顺序」的模板方法。

#### 11.3 抽象类（JavaScript 中没有抽象类的缺点和解决方法）

> [!note] 核心论断
> **抽象类的第一个作用是隐藏对象的具体实现。**
> **由于 JS 是一门「类型模糊」的语言，所以隐藏对象的类型在 JS 中并不重要。**（呼应第 1 章 1.3.1「在封装类型方面，JS 没有能力」）
> **另一方面，由于 JS 使用原型模拟传统的类继承，没有编译器帮忙进行检查，没办法保证子类会重写父类的抽象方法。**

**两种变通方案**：

| 方案 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **① 鸭子类型模拟接口检查** | 用鸭子类型做接口检查，**以确保子类重写了父类的方法** | 能在较早阶段发现问题 | **增加复杂性**，并且**要求程序员主动进行这些接口检查** |
| **② 父类方法直接抛异常** | **让 `Beverage.prototype.xxx` 方法直接抛出一个异常** | **实现简单** | **得到错误信息的时间点只能退后到运行时** |

```javascript
// 原文原代码（方案②），原样保留
Beverage.prototype.brew = function() {
	throw new Error("...");
};
```

> [!note] 方案②的判断
> **实现简单，但得到错误信息的时间点只能退后到运行时**（不像编译型语言能在编译期发现）。
> 这与第 10 章「叶子节点的 `add` 抛异常」是**同一个思路**——**用运行时错误弥补静态检查的缺失**。

#### 11.5 钩子方法

**为什么需要钩子**：**假设父类封装的步骤在子类实现的时候需要改动，如需要去掉某个步骤，此时使用钩子方法。**

> [!note] 定义（必背）
> **该方法可以有一个默认实现**；**究竟要不要「挂钩」，由子类决定**。
> **钩子方法的返回结果决定了模板方法后面的执行步骤。**

```javascript
// 原文原代码，原样保留
var Beverage = function() {};

Beverage.prototype.boilWater = function() {
	...
};  // 共同方法，由父类实现
Beverage.prototype.brew = function() {};  // 空方法，由子类实现
Beverage.prototype.pourInCup = function() {};  // 空方法，由子类实现
Beverage.prototype.hook = function() { // 钩子方法
	return true
}
Beverage.prototype.init = function() {
	this.boilWater();
	this.brew();
	if (this.hook())
		this.pourInCup();
}; 
```

**子类实现**：

```javascript
// 原文原代码，原样保留
..
Coffee.prototype.hook = function() {
	return window.confirm('...');
}
..
```

| 要素 | 说明 |
|---|---|
| **`hook()` 的默认实现** | **`return true`**——**默认执行后续步骤** |
| **`init()` 里的 `if (this.hook())`** | **用钩子的返回值决定是否执行 `pourInCup()`** |
| **子类重写 `hook`** | 例如 **`return window.confirm('...')`**——**由用户交互决定是否倒进杯子** |

> [!warning] 语料缺失标注
> 编号从 **11.3** 直接跳到 **11.5**，**未见 11.4 一节**。此处不做补写。

> [!tip] 钩子 vs 抽象方法
> | | 抽象方法（如 `brew`） | 钩子方法（如 `hook`） |
> |---|---|---|
> | 父类是否有实现 | **无（空方法或抛异常）** | **有默认实现**（`return true`） |
> | 子类是否必须重写 | **必须** | **可选** |
> | 作用 | 提供**可变步骤** | **控制模板方法的流程走向** |

#### 11.7 不使用继承实现模板方法

> [!abstract] 好莱坞原则（必背）
> **允许底层组件将自己挂钩到高层组件中，而高层组件会决定什么时候、以何种方式去使用这些底层组件。**
> 口号：**「别调用我们，我们调用你。」（Don't call us, we'll call you.）**

```javascript
// 原文原代码，原样保留
var Beverage = function(param) {
	var boilWater = function() {
		...
	};  
	
	var brew = param.brew || function() {
		throw new Error("..");
	}
	
	var pourInCup = param.pourInCup || function() {
		throw new Error("..");
	}	
	var F = function() {};
	F.prototype.init = function() {
		boilWater();
		this.brew();
	};	
	return F;
};

var Coffee = Beverage({
	brew: function() {
		// 实现
	},
	...
});

var coffee = new Coffee();
coffee.init();
```

> [!note] 原文解释（必背）
> **把 `brew`、`pourInCup` 依次传入 `Beverage` 函数，`Beverage` 函数被调用之后会返回构造器 `F`。**
> **`F` 类中包含了「模板方法」`F.prototype.init`，跟继承的效果一致。**

**机制拆解**：

| 要素 | 说明 |
|---|---|
| **`param`** | **传入的配置对象**，里面装着「可变步骤」的实现（`brew`、`pourInCup`） |
| **`param.brew \|\| function(){ throw ... }`** | **没传就用抛异常的默认实现**——**正是 11.3 方案②的落地** |
| **`var F = function(){}`** | **在闭包里创建一个构造器** |
| **`F.prototype.init`** | **模板方法**，固定执行顺序 |
| **`return F`** | **返回构造器**，供外部 `new` |

> [!warning] 原文笔误标注（重要）
> `F.prototype.init` 里只写了 **`boilWater(); this.brew();`** ——**两处问题**：
> 1. **`boilWater` 是闭包里的局部变量函数**，直接调用没问题；但 **`this.brew()` 在 `F` 的实例上并不存在**（`brew` 也是闭包局部变量，并没有挂到 `F.prototype` 上）——**应为 `brew()`**。
> 2. **`pourInCup` 定义了却从未在 `init` 里被调用**——**模板方法的第三步缺失**。
> 原文照录，显式标注。

> [!abstract] 继承版 vs 无继承版（本章总结对比，必背）
> | 对比项 | 11.2.3 继承版 | 11.7 无继承版 |
> |---|---|---|
> | 复用手段 | **`Coffee.prototype = new Beverage()`** | **把函数作为参数传入 `Beverage(param)`** |
> | 可变步骤放哪 | **子类重写 `prototype.brew`** | **`param.brew`** |
> | 模板方法 | **`Beverage.prototype.init`** | **`F.prototype.init`（闭包内）** |
> | 是否用继承 | **是** | **否** |
> | 体现的原则 | 模板方法 + 继承 | **好莱坞原则** + 组合优于继承 |
> | 与 JS 特性的契合 | 一般（JS 是原型语言） | **更高**（函数是一等对象，可直接传递） |

> [!tip] 与全书呼应
> 这个 `Beverage(param) → return F` 的写法，和第 4 章 `getSingle(fn)`、第 6 章 `createProxyFactory(fn)`、第 3 章 `currying(fn)` **是同一个设计套路**：
> **「外层函数接收配置/函数 → 闭包保存 → 返回一个新函数/构造器」**。

> [!question] 自测
> 1. 模板方法模式的定义？它基于什么机制？
> 2. 泡茶/咖啡例子里，哪个方法是模板方法？哪些是留给子类实现的？
> 3. JS 没有抽象类带来什么问题？两种变通方案及各自的优缺点？
> 4. 钩子方法与抽象方法的三点区别？`hook()` 的默认返回值是什么？
> 5. 好莱坞原则的口号是什么？它在模板方法里怎么体现？
> 6. 手写无继承版 `Beverage(param)`（返回构造器 F）？它相比继承版好在哪？

### 第 12 章 享元模式

> [!abstract] 本章主线
> 核心思想：**享元模式要求将对象的属性划分为「内部状态」与「外部状态」，目标是尽量减少共享对象的数量。**
> 递进：**12.1 内部/外部状态的定义 → 12.4 文件上传的例子（对象爆炸 → 重构 → 剥离外部状态 → 工厂 → 管理器）→ 12.5 适用性 → 12.6.1 没有内部状态的享元 → 12.7 对象池**。
> 一句话价值：**剥离外部状态后，N 个文件只需要 2 个对象**（本例中只有 plugin 和 flash 两种 uploadType）。

#### 12.1 内部状态与外部状态

**四条区分标准（默写）**：

| # | 内部状态 | 外部状态 |
|---|---|---|
| ① | **存储于对象内部** | — |
| ② | **可以被一些对象共享** | **不能被共享** |
| ③ | **独立于具体的场景，通常不会改变** | **取决于具体的场景，并根据场景而变化** |
| ④ | — | **随场景变化** |

> [!note] 核心机制（必背）
> **可以把内部状态相同的对象指定为同一个共享的对象，而把外部状态剥离出来存储在外部。**
> - **剥离了外部状态的对象称为「共享对象」**；
> - **外部状态在必要时传入共享对象，组成一个完整的对象**；
> - **虽然组装外部对象会消耗一定时间，但却大大减少了对象数量**——**以时间换空间**。

> [!warning] 语料缺失标注
> 编号从 **12.1** 直接跳到 **12.3**，**未见 12.2 一节**；且 **12.3「享元模式的通用结构」在本语料中只有标题、没有正文**。此处不做补写。

#### 12.3 享元模式的通用结构

> [!warning] 语料缺失标注
> 本节在语料中**仅有标题，无正文内容**。此处不做补写，复习时请对照原书补齐。

#### 12.4 文件上传的例子

##### 12.4.1 对象爆炸

**问题**：**假设对每个需要上传的文件都 `new` 一个 JS 对象，太多了。**

```javascript
// 原文原代码，原样保留
//startUpload是window下的全局函数，当用户选择文件后，文件列表组成一个数组放进该函数的参数
var id = 0;
window.startUpload = function(uploadType, files) {
	for (var i=0, file; file=files[i++]; ) {
		var uploadObj = new Upload(uploadType, file.fileName, file.fileSize);
		uploadObj.init(id++); //给upload设置一个唯一的id
	}
}
```

**`Upload` 的初始化（原文给出的 `init` 部分）**：

```javascript
// 原文原代码，原样保留
Upload.prototype.init= function(id){
  var that= this;
  this.id= id;
  this.dom= document.createEelement('div');
  this.dom.innerHTML= '<span>文件名:'+this.fileName+',文件大小:'+this.fileSize+'</span>'+
                       '<button class="delFile">删除</button>';
  this.dom.querySelector('.delFile').onclick = function(){
    that.delFile();
  }
  document.body.appendChild(this.dom);
}
```

> [!note] 原文说明
> **`Upload` 构造函数接受 3 个参数，分别是插件类型、文件名和文件大小。这些信息都已经被插件组装在 `files` 数组里返回。**

**接下来分别创建 3 个插件上传和 3 个 Flash 上传对象**：

```javascript
// 原文原代码，原样保留
startUpload(‘plugin’,[
   {filename:’1.txt’,fileSize:1000},
   {filename:’2.html,fileSize:3000},
   {filename:’3.txt’,fileSize:5000}
]);
 
 
startUpload(‘flash,[
   {filename:’4.txt’,fileSize:1000},
   {filename:’5.html,fileSize:3000},
   {filename:’6.txt’,fileSize:5000}
]);
```

> [!warning] 原文笔误标注（本段密集）
> 1. **`document.createEelement`** 应为 **`document.createElement`**。
> 2. 使用了**中文/弯引号** `‘ ’`（如 `startUpload(‘plugin’,[`、`’1.txt’`），应为英文引号 `'`。
> 3. **`{filename:’2.html,fileSize:3000}`** ——**引号位置错误**（`’2.html` 后缺闭合引号，`fileSize:3000}` 前多了引号）；且 **`filename` 应为 `fileName`**（后面 `init` 里用的是 `this.fileName`）。
> 4. **`startUpload(‘flash, [`** ——**缺闭合引号**。
> 5. **6 个文件 → 6 个 Upload 对象**，这就是「对象爆炸」。

##### 12.4.2 享元模式重构文件上传

**状态划分（本节的核心分析，必背）**：

| 属性 | 分类 | 理由（原文原话） |
|---|---|---|
| **`uploadType`** | **内部状态** | **upload 对象必须依赖 `uploadType` 属性才能工作**——**因为插件上传、Flash 上传的实际工作原理差别很大，必须在对象创建之初就明确它是什么类型的插件**，才可以在程序运行过程中，让它们分别调用各自的 `start`、`pause`、`cancel`、`del` 等方法 |
| **`fileName`** | **外部状态** | **根据场景而变化**，**每个文件的 `fileName` 都不一样**，**没办法共享** |
| **`fileSize`** | **外部状态** | 同上 |

> [!note] 关键推论
> **一旦明确了 `uploadType`，无论我们使用什么方式上传，这个上传对象都是可以被任何文件共用的。**
> 所以本例中：**6 个文件 → 只需 2 个共享对象**（`plugin` 一个、`flash` 一个）。

##### 12.4.3 剥离外部状态

**明确了 `uploadType` 作为内部状态之后，再把其他的外部状态从构造函数中抽离出来——`Upload` 构造函数中只保留 `uploadType` 参数**：

```javascript
// 原文原代码，原样保留
var Upload =function(uploadType){
    this.uploadType=uploadType;
}
```

> [!note] **另外，`Upload.prototype.init` 函数也不再需要了**，因为 **upload 对象初始化的工作被放在 `uploadManager.add` 函数里面**。

> [!warning] 原文笔误标注
> 原文写作 **`Upload.prototype.ini`**（缺 `t`），应为 **`init`**。

##### 12.4.4 工厂进行对象实例化

**定义一个工厂来创建 upload 对象**——**如果某种内部状态对应的共享对象已经创建过，那么直接返回这个对象，否则创建一个新的对象**：

```javascript
// 原文原代码，原样保留
var UploadFactory= (function(){
   var createdFlyWeigthObjs = {};
   return{
      create:function(uploadType){
         if(createdFlyWeigthObjs[uploadType]){
            return createdFlyWeigthObjs[uploadType];
         }
         return createdFlyWeigthObjs[uploadType] =new Upload(uploadType);
      }
   }
})();
```

| 要素 | 说明 |
|---|---|
| **`createdFlyWeigthObjs`** | **闭包中的缓存字典**，**以 `uploadType` 为 key** |
| **`create(uploadType)`** | **有则直接返回，无则创建并缓存** |
| **模式归属** | **这就是第 4 章的「单例」思想的一个变体**——**每个 uploadType 各一个单例**（多例/享元工厂） |

> [!warning] 原文笔误标注
> **`createdFlyWeigthObjs`** 拼写有误（**`Weigth`** 应为 **`Weight`**，即 `createdFlyWeightObjs`）。原文照录。

> [!tip] 与第 4 章 `getSingle` 对照
> `getSingle` 是「**全局只有一个**」；`UploadFactory.create` 是「**每种 key 各一个**」。
> ```javascript
> // getSingle：一个 result
> return result || (result = fn.apply(this, arguments));
> // UploadFactory：每个 uploadType 一个
> return createdFlyWeightObjs[uploadType] || (createdFlyWeightObjs[uploadType] = new Upload(uploadType));
> ```

##### 12.4.5 管理器封装外部状态

**`uploadManager` 对象**——**它负责向 `UploadFactory` 提交创建对象的请求，并用一个 `uploadDatabase` 对象保存所有 upload 对象的外部状态**，**以便在程序运行过程中给 upload 共享对象设置外部状态**：

```javascript
// 原文原代码，原样保留
var  uploadManager= (function(){
   var uploadDatabase = {};
   return{
      add:function(id,uploadType,fileName,fileSize){
         var flyWeightObj =UploadFactory.create(uploadType);
         vardom =document.createElement('div');
         dom.innerHTML= '<span>文件名:'+fileName+',文件大小:'+fileSize+'</span>'+
                         '<buttonclass="delFile">删除</button>';
          dom.querySelector('.delFile').onclick = function(){
               ...
          }
          document.body.appendChild(dom);
          uploadDatabase[id] = {
             fileName:fileName,
             fileSize:fileSize,
             dom:dom
          };
          return flyWeightObj;
      },
      setExternalState:function(id,flyWeightObj){
         var uploadData =uploadDatabase[id];
         for(var i in uploadData){
           flyWeightObj[i] =uploadData[i];
         }
      }
   }
})();
```

**然后是开始触发上传动作的 `startUpload` 函数**：

```javascript
// 原文原代码，原样保留
var id=0;
window.startUpload =function(uploadType,files){
  for(var i= 0,file;file = files[i++];){
    var uploadObj = uploadManager.add(++id,uploadType,file,filename,file.fileSize);
   }
}
```

| 要素 | 说明 |
|---|---|
| **`uploadDatabase`** | **闭包中的「外部状态仓库」**，**以 `id` 为 key** 存 `{fileName, fileSize, dom}` |
| **`add(id, uploadType, fileName, fileSize)`** | ① 向工厂要共享对象 → ② 创建 DOM → ③ **把外部状态存进 `uploadDatabase`** → ④ 返回共享对象 |
| **`setExternalState(id, flyWeightObj)`** | **把 `uploadDatabase[id]` 里的所有属性「装配」到共享对象上**（`flyWeightObj[i] = uploadData[i]`） |
| **DOM 节点归属** | **DOM 也是外部状态**，存在 `uploadDatabase` 里 |

> [!abstract] 重构效果（原文结论）
> **重构后，无论上传多少文件，都只创建 2 个对象。**

> [!warning] 原文笔误标注（本段较多）
> 1. **`vardom = document.createElement('div');`** ——**缺空格**，应为 `var dom`。
> 2. **`<buttonclass="delFile">删除</button>`** ——**`button` 与 `class` 之间缺空格**，应为 `<button class="delFile">`。
> 3. **`uploadManager.add(++id, uploadType, file, filename, file.fileSize)`** ——**参数个数与签名不符**：签名是 `add(id, uploadType, fileName, fileSize)`，调用却是 5 个参数，且 **`file, filename` 应为 `file.fileName`**。
> 4. 另外注意 `id` 的起点：12.4.1 里是 **`uploadObj.init(id++)`**（从 0 开始），12.4.5 里改成 **`++id`**（从 1 开始）——**前后不一致**，此处显式标注。

> [!info] 建议复习原书图表：享元模式结构图 / 文件上传重构前后的对象数量对比图
> 核心结论：**重构前「每个文件一个 Upload 对象（含全部状态）」；重构后「只有 uploadType 种数的共享对象 + 一个外部状态仓库 uploadDatabase」**。
> **装配外部状态会消耗时间，换来的是对象数量的巨幅下降**——这就是「以时间换空间」。

#### 12.5 享元模式的适用性

**一般在下面几种情况发生时可以使用（四条，默写）**：

1. **一个程序中使用了大量的相似对象**；
2. **由于使用了大量对象，造成很大的内存开销**；
3. **对象的大多数状态可以变成外部状态**；
4. **剥离出对象的外部状态之后，可以用相对较少的共享对象取代大量对象**。

> [!warning] 提醒
> 这四条是**并列条件**，实际工程中**第 3 条（能剥离出外部状态）往往是最难满足的**——如果对象的绝大部分状态都无法剥离，享元就没什么收益。

#### 12.6.1 没有内部状态的享元

**假设上述例子只有一种 `uploadType`**——**那么 `Upload` 构造函数变为**：

```javascript
// 原文原代码，原样保留
var Upload = function() {};
```

> [!note] 推论
> **其他属性依然作为外部状态**；此时**相当于没有了内部状态**，这**意味着只需一个共享对象**。

**修改创建享元的工厂**：

```javascript
// 原文原代码，原样保留
var UploadFactory= (function(){
   var uploadObj;
   return {
      create:function(uploadType){
         if(uploadObj){
            return uploadObj;
         }
         return uploadObj = new Upload();
      }
   }
})();
```

> [!abstract] 关键结论（必背）
> **管理器代码还是不变；实际上此时工厂对象变成一个「单例工厂」。**
> 也就是说：**当内部状态只剩一种时，享元模式就退化成了单例模式**——这与第 4 章 `getSingle` 完全等价。

> [!warning] 语料缺失标注
> 编号从 **12.5** 直接跳到 **12.6.1**，**未见 12.6 一节**（按体例推测应为「对象池之外的另一个主题，如享元与单例的关系」）。此处不做补写。

#### 12.7 对象池

> [!note] 定义
> **对象池维护了一个装载空闲对象的池子。**
> - **如果需要对象的时候，不直接用 `new`，而是转从对象池里获取**；
> - **如果对象池里没有空闲对象，则创建一个新的对象**；
> - **当获取出的对象完成它的职责后，再进入池子等待被下次获取**。

**对象池使用最多的场景**：**DOM 有关的操作**——**很多空间和时间都消耗在了 DOM 节点上**，**用它来避免频繁创建和删除 DOM 节点**。

**对象池工厂**：

```javascript
// 原文原代码，原样保留
var objectPoolfactory = function(createdObjFn) {
	var objectPool = [];  // 对象池
	return {
		create: function() {
			var obj = objectPool.length === 0 ? createObjFn.apply(this, arguments) : objectPool.shift();
			return obj;
		},
		recover: function(obj) {
			objectPool.push(obj);
		}
	}
};
```

**利用该 `objectPoolFactory` 创建一个装载 iframe 的对象池**：

```javascript
// 原文原代码，原样保留
var iframeFactory = objectPoolfactory(funcction() {
	var iframe = document.createElement('iframe');
	document.body.appendChild(iframe);
	iframe.onload = function() {
		iframe.onload = null; //防止iframe重复加载的bug
		iframeFactory.recover(iframe); //加载完回收该节点
	}
	return iframe;
});

var iframe1 = iframeFactory.create();
iframe1.src = 'http://baidu.com';

var iframe2 = iframeFactory.create();
iframe2.src = 'http://qq.com';

setTimeout(function() {
	var iframe3 = iframeFactory.create();
	iframe3.src = "http://163.com";
}, 3000);
```

| API | 行为 |
|---|---|
| **`create()`** | **池空则新建**（`createObjFn.apply(this, arguments)`），**池非空则 `shift()` 取出** |
| **`recover(obj)`** | **用完归还**，push 回池子 |
| **`objectPool`** | **闭包中保存的空闲对象数组** |

**执行过程推演（值得自己走一遍）**：

| 时刻 | 动作 | 池子状态 |
|---|---|---|
| t0 | `iframe1 = create()` → 池空 → 新建 iframe A | `[]` |
| t1 | A 加载完成 → `recover(A)` | `[A]` |
| t2 | `iframe2 = create()` → **池中有 A → 复用 A** | `[]` |
| t3 | A（现在是 iframe2）加载完成 → `recover(A)` | `[A]` |
| t4（3 秒后） | `iframe3 = create()` → **复用 A** | `[]` |

> [!note] 关键细节
> **`iframe.onload = null;`** ——**防止 iframe 重复加载的 bug**（因为同一个 iframe 节点被复用多次，`onload` 会被反复触发）。这是对象池复用 DOM 节点时必须处理的问题。

> [!warning] 原文笔误标注（本段重要）
> 1. 工厂形参写作 **`createdObjFn`**，但 `create` 里用的是 **`createObjFn.apply(...)`** ——**名字不一致**（`created` vs `create`）。
> 2. 调用处写作 **`objectPoolfactory(funcction() {...})`** ——**`funcction` 应为 `function`**。
> 3. **对象池 vs 享元的区别**（原文未明说，但必须分清）：
>    - **享元**：**共享对象被多个场景同时使用**，靠**外部状态装配**来区分；
>    - **对象池**：**对象在同一时刻只被一个使用者占用**，用完后归还，**不涉及状态剥离**。
>    - 一句话：**享元是「多个逻辑对象共享一个物理对象」；对象池是「物理对象被反复借还」。**

> [!question] 自测
> 1. 内部状态与外部状态的四条区分标准？
> 2. 为什么享元是「以时间换空间」？
> 3. 文件上传例子里，`uploadType` 为什么是内部状态？`fileName`/`fileSize` 为什么是外部状态？
> 4. 重构后对象数量从多少降到多少？
> 5. 手写 `UploadFactory`（享元工厂）？它与 `getSingle` 的关系？
> 6. `uploadManager` 的 `uploadDatabase` 存什么？`setExternalState` 做了什么？
> 7. 享元模式的四条适用条件？
> 8. 什么情况下享元退化成单例？
> 9. 手写 `objectPoolFactory`？对象池与享元的本质区别是什么？
> 10. 复用 iframe 时为什么要 `iframe.onload = null`？

### 第 13 章 责任链模式

> [!abstract] 本章主线
> 场景：**电商网站购买流程——付 500 元定金得 100 元优惠券，付 200 元定金得 50 元优惠券，没付定金走普通购买（无券、库存有限）。**
> 递进：**定义 → 13.2 实际开发中的职责链（重构前的 if-else 地狱 + 第一版链式）→ 13.4 灵活可拆分的职责链节点（`Chain` 类）→ 13.5 异步责任链 → 13.7 用 AOP 实现责任链**。
> 全章的进化线索：**「谁传给谁」从硬编码 → 可配置 → 异步可控 → AOP 一行搞定**。

#### 13.1 责任链模式的定义（语料未标编号）

> [!note] 定义（原文原话，必背）
> **使多个对象都有机会处理请求，从而避免请求的发送者和接收者之间的耦合关系。**
> **将这些对象连成一条链，并沿着这条链传递该请求，直到有一个对象处理它为止。**

> [!warning] 语料标注
> 定义文字在语料中位于 **13.2 之前且未带编号**，此处按体例补为 13.1 以便对照。**13.3、13.6 两节在语料中缺失。**

#### 13.2 实际开发中的职责链模式

##### 重构前：if-else 嵌套地狱

```javascript
// 原文原代码，原样保留
var order = function(orderType, pay, stock) {
	if (orderType === 1) { // 500元定金购买模式
		if (pay === true) { // 已支付定金
			// 得到100元优惠劵
		} else { // 未支付定金，降级到普通购买模式
			if (stock >0)  { // 有库存
				// 无优惠劵购买
			} else {
				// 无库存
			}
		}
	}
	
	else if (orderType === 2) { // 200元定金购买模式
		if (pay === true) { // 已支付定金
			// 得到50元优惠劵
		} else { // 未支付定金，降级到普通购买模式
			if (stock >0)  { // 有库存
				// 无优惠劵购买
			} else {
				// 无库存
			}
		}
	}	
	
	else if (orderType === 3) {
		if (stock >0)  { // 有库存
			// 无优惠劵购买
		} else {
			// 无库存
		}		
	}
}
```

**业务规则**：

| `orderType` | 含义 | `pay === true` | `pay === false` |
|---|---|---|---|
| **1** | **500 元定金购买模式** | **得到 100 元优惠券** | **降级到普通购买模式** |
| **2** | **200 元定金购买模式** | **得到 50 元优惠券** | **降级到普通购买模式** |
| **3** | **普通购买模式** | — | **有库存则无券购买；无库存则买不到** |

> [!warning] 问题
> **三层 if-else 嵌套**，`order` 函数臃肿，**新增一种订单类型就要改这个函数**。

##### 重构第一版：把请求沿链传递

**思路**：**把上述函数的 3 个参数先传递给 500 元订单函数，如果该函数不符合条件，则把这个请求传递给后面的 200 元订单函数，否则传递给普通购买函数**。

```javascript
// 原文原代码，原样保留
var order500 = function(orderType, pay, stock) {
	if (orderType === 1 && pay === true) {
		// 得到100元优惠劵
	} else {
		order200(orderType, pay, stock); //传递给200元订单函数
	}
}
var order200 = function(orderType, pay, stock) {
	if (orderType === 1 && pay === true) {
		// 得到50元优惠劵
	} else {
		orderNormal(orderType, pay, stock); //传递给200元订单函数
	}
}
var orderNormal = function(orderType, pay, stock) {
		if (stock >0)  { // 有库存
			// 无优惠劵购买
		} else {
			// 无库存
		}
}
```

> [!warning] 原文笔误标注
> **`order200` 里的判断写作 `if (orderType === 1 && pay === true)`** ——**应为 `orderType === 2`**（否则 500 元定金模式会先命中，200 元模式永远走不到）。
> 另：注释「`//传递给200元订单函数`」在 `order200` 里应为「传递给**普通购买**函数」。

> [!warning] 但仍然不够好（原文原话，必背）
> **但上述代码中，请求在链条传递中的顺序非常僵硬**——**传递请求的代码被耦合在了业务函数之中**，**如果要增加 300 元预订，就必须改代码**。
> 具体问题：`order500` 里**写死了** `order200(...)`——**节点之间互相知道对方**，链条顺序被硬编码进业务代码。→ 引出 13.4

#### 13.4 灵活可拆分的职责链节点

##### 第一步：用约定字符串 `nextSuccessor` 表示「我处理不了」

**改写上述 3 个函数**——**如果某个节点不能处理请求，则返回一个特定字符串 `"nextSuccessor"`，表示该请求需要继续向后传递**：

```javascript
// 原文原代码，原样保留
var order500 = function(orderType, pay, stock) {
	if (orderType === 1 && pay === true) {
		// 得到100元优惠劵
	} else {
		return "nextSuccessor" //不知道下一个节点是谁，反正把请求往后面传递
	}
}
var order200 = function(orderType, pay, stock) {
	if (orderType === 2 && pay === true) {
		// 得到50元优惠劵
	} else {
		return "nextSuccessor" //不知道下一个节点是谁，反正把请求往后面传递
	}
}
var orderNormal = function(orderType, pay, stock) {
		if (stock >0)  { // 有库存
			// 无优惠劵购买
		} else {
			// 无库存
		}
}
```

> [!note] 关键改进
> **节点不再直接调用下一个节点**，而是**返回一个约定值 `"nextSuccessor"`**——原文注释说得很形象：**「不知道下一个节点是谁，反正把请求往后面传递」**。
> （对比 13.2 第一版里 `order500` 直接写 `order200(...)`。）

##### 第二步：定义 `Chain` 包装节点

**定义一个函数包装进职责链节点**——**定义一个构造函数 `Chain`，在 `new Chain` 的时候传递的参数即为被包装的函数，同时它还拥有一个实例属性 `this.successor`，表示在链中的下一个节点**：

```javascript
// 原文原代码，原样保留
var Chain = function(fn) {
	this.fn = fn;
	this.successor = null;
};

Chain.prototype.setNextSuccessor = function(successor) { // 指定在链中的下一个节点
	return this.successor = successor;
}

Chain.prototype.passRequest = function() { // 传递请求给某个节点
	var ret = this.fn.apply(this, arguments);
	if (ret === 'nextSuccessor') {
		return this.successor && this.successor.passRequest.apply(this.successor, arguments);
	}
	return ret;
}
```

| 成员 | 作用 |
|---|---|
| **`this.fn`** | **被包装的处理函数** |
| **`this.successor`** | **链中的下一个节点**（初始 `null`） |
| **`setNextSuccessor(successor)`** | **指定下一个节点**，并且 **`return this.successor = successor`**（**返回 successor，从而支持链式调用**） |
| **`passRequest()`** | **传递请求给某个节点** |

**`passRequest` 的三步逻辑**：

1. **`var ret = this.fn.apply(this, arguments);`** ——**执行当前节点的处理函数**（用 `apply` 透传参数，呼应第 2 章）；
2. **`if (ret === 'nextSuccessor')`** ——**若返回约定值**，则 **把请求交给下一个节点**：`this.successor && this.successor.passRequest.apply(this.successor, arguments)`；
3. **`return ret;`** ——**否则直接返回处理结果**（链条到此为止）。

> [!note] 两个细节
> - **`this.successor && ...`** ——**短路求值**：**没有下一个节点就返回 `undefined`（链尾兜底）**。
> - **`.apply(this.successor, arguments)`** ——**保证下一节点的 `this` 是它自己**，参数原样传递。

##### 第三步：组装与使用

```javascript
// 原文原代码，原样保留
// 把3个订单函数包装成责任链的节点
var chainOrder500 = new Chain(order500);
var chainOrder200 = new Chain(order200);
var chainOrderNormal = new Chain(orderNormal);
// 然后指定节点在责任链中的顺序：
chainOrder500.setNextSuccessor(chainOrder200);
chainOrder200.setNextSuccessor(chainOrderNormal);
// 最后把请求传递给第一个节点：
chainOrder500.passRequest(1, true, 500);
```

**假如需要加入 300 元定金的购买，可以如下**：

```javascript
// 原文原代码，原样保留
var order300 = function() {
...
}
var chainOrder300 = new Chain(order300);
chainOrder500.setNextSuccessor(chainOrder300);
chainOrder300.setNextSuccessor(order200);
```

> [!warning] 原文笔误标注
> 最后一行 **`chainOrder300.setNextSuccessor(order200);`** ——**应传入 Chain 节点 `chainOrder200`**，而不是原始函数 `order200`（否则下一个节点没有 `passRequest` 方法）。原文照录。

> [!abstract] 收益（必背）
> **新增节点时，只需 `new Chain(order300)` 并重设 `setNextSuccessor`——完全不需要改动 `order500`/`order200`/`orderNormal` 任何一个业务函数。** 这正是开闭原则的落地。

> [!warning] 语料缺失标注
> 编号从 **13.2** 直接跳到 **13.4**，**未见 13.3 一节**。此处不做补写。

#### 13.5 异步责任链

**问题**：**上述例子中，每个节点函数同步返回 `'nextSuccessor'`。如果每个节点函数发起一个 ajax 异步请求，异步请求返回的结果才能决定是否继续在责任链中 `passRequest`**——此时同步返回就不够用了。

**解决**：**给 `Chain` 类增加一个原型方法 `Chain.prototype.next`，表示手动传递请求给责任链中的下一个节点**：

```javascript
// 原文原代码，原样保留
Chain.prototype.next = function() { 
	return this.successor && this.successor.passRequest.apply(this.successor, arguments);
}
```

**异步的例子**：

```javascript
// 原文原代码，原样保留
var fn1 = new Chain(function() {
	return "nextSuccessor";
});
var fn2 = new Chain(function() {
	var self = this;
	setTimeout(function() {
		self.next();
	}, 1000);
});
fn1.setNextSuccessor(fn2).setNextSuccessor(fn3);
// 会等待异步请求fn2完成，再往下传递
fn1.passRequest();
```

| 要点 | 说明 |
|---|---|
| **`Chain.prototype.next`** | **把「传递给下一个节点」这个动作暴露出来**，供异步回调里手动调用 |
| **`var self = this`** | **在 `setTimeout` 回调里保存 `this`**（回调里的 `this` 会变，呼应第 2 章 2.2.2 用途二） |
| **`self.next()`** | **异步完成后手动放行** |
| **`fn1.setNextSuccessor(fn2).setNextSuccessor(fn3)`** | **链式调用**成立，因为 `setNextSuccessor` **返回的是 successor 本身**——所以第二次调用**是在 fn2 上设置 fn3**（**注意：不是给 fn1 设置了两个后继**） |

> [!warning] 原文笔误标注 / 注意点
> 1. **`fn3` 在示例中从未定义**——原文照录，理解时假定 `var fn3 = new Chain(...)` 已存在。
> 2. **`self.next()` 没有传 `arguments`**——**`next()` 无参调用时，下一个节点的 `passRequest` 拿不到原参数**。若要传递原参数，应保存 `var args = arguments` 再 `self.next.apply(self, args)`。原文照录，此处显式指出。

#### 13.7 用 AOP 实现责任链

```javascript
// 原文原代码，原样保留
Function.prototype.after = function(fn) {
	var self = this;
	return function() {
		var ret = self.apply(this, arguments);
		if (ret === 'nextSuccessor') {
			return fn.apply(this, arguments);
		}
		return ret;
	}
}

var order = order500yuan.after(order200yuan).after(orderNormal);
order(1, true, 500);
```

**与第 3 章 `after` 的对比（务必分清）**：

| 版本 | 第 3 章 3.2.3 的 `after` | 本章 13.7 的 `after` |
|---|---|---|
| 行为 | **无条件**执行 `afterfn` | **仅当 `ret === 'nextSuccessor'`** 时才执行 `fn` |
| 语义 | 后置通知（AOP） | **责任链**：处理不了才往下传 |

> [!note] 一句话理解
> **这里的 `after` 就是「责任链版的 after」**——**把「是否继续传递」的判断内置进 AOP 包装里**。

> [!warning] 原文的代价提示（必背）
> **这种方式把函数叠加在一起，同时也叠加了函数的作用域，如果链条太长的话，对性能有影响。**

> [!warning] 语料缺失标注
> 编号从 **13.5** 直接跳到 **13.7**，**未见 13.6 一节**。此处不做补写。

> [!info] 建议复习原书图表：责任链的节点传递示意图（Chain 链 / AOP 叠加）
> 核心结论：**请求沿 `successor` 单向后移，每个节点要么处理并返回结果、要么返回 `'nextSuccessor'` 放行**；**链的组装（谁接谁）与节点的实现（怎么判断）被彻底分离**。

> [!question] 自测
> 1. 责任链模式的定义？
> 2. 重构前的 if-else 版本有哪三层嵌套？
> 3. 第一版链式为什么「顺序非常僵硬」？
> 4. `nextSuccessor` 约定解决了什么？
> 5. 手写 `Chain`（`setNextSuccessor` / `passRequest`）？`passRequest` 的三步逻辑？
> 6. 为什么 `setNextSuccessor` 要 `return this.successor = successor`？
> 7. 异步责任链为什么要新增 `next()`？`var self = this` 的作用？
> 8. 13.7 的 `after` 与第 3 章的 `after` 有什么区别？
> 9. AOP 版责任链的性能隐患是什么？

### 第 14 章 中介者模式

> [!abstract] 本章主线（定义先行，必背）
> **中介者模式的作用就是解除对象之间的紧耦合关系。**
> **增加一个中介者对象后，所有的相关对象都通过中介者对象来通信，而不是互相引用**——**所以当一个对象发生改变时，只需要通知中介者对象即可**。
> **中介者使各对象之间耦合松散，而且可以独立地改变它们之间的交互。**
> 递进：**14.1 泡泡堂游戏（两人对战，对象直接互相引用）→ 14.2.1 为游戏增加队伍（耦合爆炸）→ 14.2.3 用中介者模式改造（`playerDirector`）**。

#### 14.1 中介者模式的例子——泡泡堂游戏

**场景**：**假设游戏之初只支持两个玩家同时进行对战。**

**先定义一个玩家构造函数**，它**有 3 个简单的原型方法**：**`Player.prototype.win`、`Player.prototype.lose`** 以及**表示玩家死亡的 `Player.prototype.die`**。**目前玩家是 2 个，一个死亡就通知另一个胜利**：

```javascript
// 原文原代码，原样保留
function Player(name) {
	this.name = name;
	this.enemy = null; // 敌人
};

Player.prototype.win =function() {
};
Player.prototype.lose =function() {
};
Player.prototype.die =function() {
	this.lose();
	this.enemy.win();
};
```

**创建 2 个玩家**：

```javascript
// 原文原代码，原样保留
var player1 = new Player('皮蛋');
var player2 = new Player('小怪');
player1.enemy = player2;
player2.enemy = player1;
// 当player1死的时候
player1.die();
```

| 要素 | 说明 |
|---|---|
| **`this.enemy`** | **直接持有对手的引用** |
| **`die()`** | **自己 lose，同时调用 `this.enemy.win()`** |
| 耦合形态 | **player1 ↔ player2 直接双向引用** |

> [!warning] 原文笔误标注
> 描述文字中写作 **`Play.prototype.win`** 等（**`Play`**），但代码里是 **`Player`**——**前后不一致**，应为 `Player`。

> [!note] 两人时还好，问题在下一节
> 只有 2 个玩家时，互相引用尚可接受；一旦引入**队伍**和**多人**，对象之间的引用就会变成一张**网**。

#### 14.2.1 为游戏增加队伍

**给玩家设置队友和敌人**：

```javascript
// 原文原代码，原样保留
player1.partners = [player1,player2,player3];
player1.enemies = [player5,player6,player7];

player5.partners = [player5,player6,player7];
player5.enemies = [player1, player2,player3];
```

**定义一个 `players[]` 数组保存所有玩家**——**创建玩家后，给它们分别设置队友和敌人**。**改写 Player 构造函数，增加玩家对象的一些属性**：

```javascript
// 原文原代码，原样保留
function Player(name) {
	this.partners = [];
	this.enemies = [];
	this.state = 'live'; // 玩家状态
	this.name = name;
};
```

> [!warning] 原文笔误/不一致标注
> 1. 描述文字写作 **「改写 `Playr` 构造函数」**——**`Playr` 缺 `e`，应为 `Player`**。
> 2. **`player1.partners = [player1, player2, player3]`** ——**把自己也放进了 partners**（严格来说队友不应包含自己）。
> 3. 状态字符串前后不一致：14.2.1 用 **`'live'`**，14.2.3 用 **`'alive'`**，而判断死亡时又用 **`'dead'`** 与 **`'die'`**。原文三处不一致，此处显式标注。
> 4. 原文说「**同样需要改写 win、lose、die 方法**」，但**改写后的代码在语料中未给出**。

> [!warning] 语料缺失标注
> 编号从 **14.1** 直接跳到 **14.2.1**，**未见 14.2 一节**；**14.2.2 同样缺失**。此处不做补写。

#### 14.2.3 用中介者模式改造

> [!warning] 问题定性
> **上述玩家每个之间互相耦合。**（原文写作「上诉玩家」，应为「上述玩家」）

**改造思路**：**`player` 对象的原型方法中，不再负责具体的执行逻辑，而是把操作转给中介者对象 `playerDirector`。**

```javascript
// 原文原代码，原样保留
function Player(name) {
	this.name = name; // 角色名字
	this.teamColor = teamColor; //对于颜色
	this.state = 'alive'; //玩家状态
};
Player.prototype.win =function() {
};
Player.prototype.lose =function() {
};
// 玩家死亡
Player.prototype.die =function() {
	this.state = 'die';
	playerDirector.ReceiveMessage('PlayerDead', this); // 给中介者发送消息，玩家死亡
};
// 移除玩家
Player.prototype.remove =function() {
	playerDirector.ReceiveMessage('removePlayer', this); // 给中介者发送消息，移除一个玩家
};
// 创建玩家的工厂
var playerFactory = function(name, teamColor) {
	var newPlayer = new Player(name, teamColor);
	playerDirector.ReceiveMessage('addPlayer', newPlayer);
	return newPlayer;
}
```

**玩家侧的四条消息**：

| 时机 | 发送的消息 | 参数 |
|---|---|---|
| **创建玩家** | **`'addPlayer'`** | `newPlayer` |
| **玩家死亡** | **`'PlayerDead'`** | `this` |
| **移除玩家** | **`'removePlayer'`** | `this` |
| （换队） | **`'changeTeam'`** | `player, newTeamColor` |

> [!note] 关键变化
> **`die()` 里不再有 `this.enemy.win()`** ——**只改自己的状态，然后给中介者发一条消息**。**玩家彻底不知道其他玩家的存在。**

##### `playerDirector` 的两种实现方式（原文给出，重要）

| 方式 | 机制 |
|---|---|
| **方式一：发布-订阅** | **将 `playerDirector` 作为订阅者，`Player` 作为发布者**；**当 player 状态改变，消息推送给 `playerDirector`**，**`playerDirector` 处理后再通知其他 player** |
| **方式二：开放接口（本书采用）** | **`playerDirector` 中开放一些接口**，**各 player 可直接调用该接口来给 `playerDirector` 发送消息**；**player 只需要传递一个参数给 `playerDirector`，这个参数的目的是使 `playerDirector` 可以识别发送者**；**同样，`playerDirector` 接收到消息处理完后会反馈给其他 player** |

> **原文采用第二种方式。**

```javascript
// 原文原代码，原样保留
var playerDirector= (function () {
    var players= {},//保存所有玩家
        operations = {};//中介者可以执行的操作
    //新增玩家
    operations.addPlayer= function (player) {
        var teamColor= player.teamColor;
        player[teamColor] = players[teamColor] || [];
        player[teamColor].push(player);
    }
    //移除玩家
    operations.removePlayer= function (player) {
        var teamColor= player.teamColor;
        var teamPlayers= players[teamColor] || [];//该队所有成员
        for (vari = teamPlayers.length - 1; i >= 0;i--) {
            if (teamPlayers[i] === player) {
                teamPlayers.splice(i,1);
            }
        }
    }
    //玩家换队
    operations.changeTeam= function (player, newTeamColor) {
        operations.removePlayer(player);
        player.teamColor = newTeamColor;
        operations.addPlayer(player);
    }
    //玩家死亡
    operations.playerDead= function () {
        var teamColor= players.teamColor;
        var teamPlayers= players[teamColor];
        var all_dead= true;
        for (vari = 0,player; player = teamPlayers[i++];) {
            if (player.state!== 'dead') {
                all_dead = false;
                break;
            }
        }
        if (all_dead=== true) {
            for (vari = 0,player; player = teamPlayers[i++];) {
                player.lose();
            }
            for (varcolor inplayers) {
                if (color!= teamColor) {
                    var teamPlayers= players[color];
                    for (vari = 0,player; player = teamPlayers[i++];) {
                        player.win();
                    }
                }

            }
        }
    }

    var ReceiveMessage = function () {
        var message= Array.prototype.shift.call(arguments);
        operations[message].apply(this,arguments);
    }
    return {
        ReceiveMessage: ReceiveMessage
    }
})();
```

**`playerDirector` 的结构**：

| 要素 | 说明 |
|---|---|
| **`players`** | **保存所有玩家**（**以队伍颜色为 key 的对象**） |
| **`operations`** | **中介者可以执行的操作集合**（消息名 → 处理函数） |
| **`ReceiveMessage`** | **统一入口**：**`Array.prototype.shift.call(arguments)` 取出消息名**，然后 **`operations[message].apply(this, arguments)`** |

**四个操作**：

| 操作 | 逻辑 |
|---|---|
| **`addPlayer(player)`** | 按 `player.teamColor` 分队，push 进对应数组 |
| **`removePlayer(player)`** | **反向遍历**该队成员，找到则 `splice` 删除 |
| **`changeTeam(player, newTeamColor)`** | **先 `removePlayer` → 改 `teamColor` → 再 `addPlayer`** |
| **`playerDead(player)`** | ① 遍历该队，**只要还有人 `state !== 'dead'` 就 `all_dead = false` 并 break**；② **若全队死亡 → 该队全部 `lose()`，其他队全部 `win()`** |

**测试**：

```javascript
// 原文原代码，原样保留
//红队
var plaery1 =playerFactory(‘皮蛋’,’red’),
plaery2 =playerFactory(‘小乖’,’red’),
plaery3 = playerFactory(‘宝宝’,’red’),
plaery4 =playerFactory(‘小强’,’red’)；
//蓝队
var plaery5 =playerFactory(‘黑妞’,’blue’),
plaery6 =playerFactory(‘葱头’,’blue’),
plaery7 =playerFactory(‘胖墩’,’blue’),
plaery8 =playerFactory(‘海盗’,’blue’)；
 
// 测试让红队全部死亡
player1.die();
player2.die();
player4.die();
player3.die();
```

> [!warning] 原文笔误标注（本段极其密集，逐一列出）
> 1. **`this.teamColor = teamColor;`** ——**构造器形参只有 `name`，`teamColor` 未声明**（应为 `function Player(name, teamColor)`）。
> 2. **`operations.addPlayer`** 里 **`player[teamColor] = players[teamColor] || []; player[teamColor].push(player);`** ——**应为 `players[teamColor]`**（写成了 `player[teamColor]`，玩家被存到了自己身上，中介者的 `players` 永远是空的）。
> 3. **`operations.playerDead`** 里 **`var teamColor = players.teamColor;`** ——**应为 `player.teamColor`**（且 `playerDead` 函数在原文里**没有声明参数**）。
> 4. **多处 `vari`** ——**缺空格**，应为 **`var i`**（`for (vari = 0, player; ...)`、`for (varcolor inplayers)` 同理，应为 `var color in players`）。
> 5. **`for (vari = 0,player; player = teamPlayers[i++];)`** ——**`i` 未声明**，应为 `for (var i = 0, player; ...)`。
> 6. **消息名大小写不一致**：`Player.prototype.die` 里发的是 **`'PlayerDead'`**，而 `operations` 上定义的是 **`playerDead`**（小写 p）——**`operations['PlayerDead']` 为 undefined，会直接报错**。
> 7. **测试代码变量名 `plaery1`~`plaery8`**（**`plaery`** 应为 **`player`**），但下面调用的却是 **`player1.die()`**——**名字对不上**。
> 8. 测试代码使用了**中文引号** `‘ ’` 与**中文分号** `；`。
> 9. **状态字符串不一致**：构造时 `this.state = 'alive'`，`die()` 里设 `'die'`，判断时却用 `player.state !== 'dead'`——**三个值互不相同，全队死亡的判定永远不会成立**。
> 以上均原文照录并显式标注，**不要照抄这段代码**。

> [!abstract] 改造前后的对比（必背）
> | 对比 | 改造前（14.1 / 14.2.1） | 改造后（14.2.3） |
> |---|---|---|
> | 玩家之间 | **互相持有引用**（`enemy` / `partners` / `enemies`） | **互不认识**，只认识 `playerDirector` |
> | 耦合形态 | **网状**（N 个对象两两引用） | **星形**（N 个对象都只连中介者） |
> | 谁决定胜负 | **玩家自己**（`this.enemy.win()`） | **中介者**（`playerDirector` 遍历两队） |
> | 新增玩家/队伍 | 要改每个玩家的引用 | **只改中介者** |

> [!tip] 与第 8 章对照（务必一起复习）
> **中介者模式与发布-订阅模式非常像**，区别在意图：
> | | 中介者模式 | 发布-订阅模式 |
> |---|---|---|
> | 通信方向 | **双向**：对象 → 中介者 → 其他对象 | **单向**：发布者 → 订阅者 |
> | 是否有业务逻辑 | **中介者里封装了交互逻辑**（如判断全队死亡） | **Event 只是转发，不含业务** |
> | 对象是否知道对方 | 不知道，**但中介者知道所有对象** | 完全不知道 |
> | 本章原文的方案 | **方式二（开放接口）** | **方式一（文中提到但未采用）** |
> 一句话：**中介者是「有脑子的 Event」**——它不仅转发消息，还决定「该怎么处理」。

> [!question] 自测
> 1. 中介者模式的作用（原文定义）？
> 2. 两人对战版里 `die()` 做了什么？它的问题是什么？
> 3. 增加队伍后，玩家对象之间变成了什么耦合形态？
> 4. 改造后 `die()` 变成什么样了？为什么这样就解耦了？
> 5. `playerDirector` 的两种实现方式分别是什么？本书采用了哪种？
> 6. `ReceiveMessage` 是怎么分发消息的？（提示：`shift` + `operations[message].apply`）
> 7. `changeTeam` 的三步？
> 8. `playerDead` 判定「全队死亡」的逻辑？
> 9. 中介者模式与发布-订阅模式的四点区别？

### 第 15 章 装饰模式

> [!abstract] 本章主线（开篇定义，必背）
> **在程序开发中，许多时候不希望某个类天生就非常庞大、一次性包含所有职责，就可以使用装饰模式。**
> **装饰模式动态地给某个对象添加一些额外的职责，而不会影响从这个类派生的其他对象。**
> **在传统的编程语言中，一般使用继承给对象添加功能。但继承会导致超类和子类之间强耦合——当超类改变时，子类也会跟着改变；超类的内部细节对子类可见，继承常常被认为破坏了封装性。**
> 两节：**15.1 模拟面向对象语言的装饰模式（飞机游戏）→ 15.3 回到 JavaScript 的装饰者（直接改写方法）**。

#### 15.1 模拟面向对象语言的装饰模式

**场景**：**飞机游戏，可以升级为更厉害的飞机——每一次升级都是一次装饰。**

**原始对象**：

```javascript
// 原文原代码，原样保留
var Plan = funcion() {}
Plan.prototype.fire = function() {...}
```

**接下来增加两个装饰类**：

```javascript
// 原文原代码，原样保留
var MissileDecrator = function(plan) {
	this.plan = plan;
}
MissileDecrator.prototype.fire = functio() {
	this.plan.fire();
	console.log("发射导弹"); // 增加的装饰逻辑
}
var AtomDecrator = function(plan) {
	this.plan = plan;
}
AtomDecrator.prototype.fire = functio() {
	this.plan.fire();
	console.log("发射原子弹");// 增加的装饰逻辑
}
```

> [!abstract] 装饰模式的机制（原文原话，必背）
> **装饰模式在不改变对象自身的基础上动态增加功能**——**并没有改变对象自身，而是将对象放入另一个对象之中**。
> **这些对象以一条链的方式进行引用，形成一个聚合对象。**
> **这些对象都拥有相同的接口（`fire` 方法）**，**当请求到达链中的某个对象时，这个对象就会执行自身的操作，随后把请求转发给链中的下一个对象。**

**调用**：

```javascript
// 原文原代码，原样保留
var plan = new Plan();
plan = new MissileDecrator(plan);
plan = new AtomDecrator(plan);
plan.fire();
// 输出：发射普通子弹、发射导弹、发射原子弹
```

**嵌套结构与执行顺序**：

```
plan = AtomDecrator( MissileDecrator( Plan ) )

plan.fire()
  → AtomDecrator.fire()
      → this.plan.fire()  // 即 MissileDecrator.fire()
          → this.plan.fire()  // 即 Plan.fire() → 发射普通子弹
          → console.log("发射导弹")
      → console.log("发射原子弹")
```

| 要点 | 说明 |
|---|---|
| **为什么能嵌套** | **装饰类与被装饰对象实现同一个接口 `fire()`**——所以装饰后的对象**仍然是「一架飞机」** |
| **职责添加方式** | **先调用原对象的 `fire()`，再执行自己的新增逻辑** |
| **与继承的区别** | **不改变原类**；**不影响从该类派生的其他对象** |

> [!warning] 原文笔误标注（本段密集）
> 1. **`var Plan = funcion() {}`** ——**`funcion` 应为 `function`**。
> 2. 两处 **`functio()`** ——**应为 `function()`**（缺 `n`）。
> 3. **`MissileDecrator` / `AtomDecrator`** ——**`Decrator` 应为 `Decorator`**。
> 4. **`Plan`** 在第 1 章 1.4.1 出现时也是这个拼写（那边 `new Plane()`），**与常规 `Plane` 不一致**。
> 5. 开篇定义中 **「超累」** 应为 **「超类」**。

#### 15.3 回到 JavaScript 的装饰者

> [!abstract] 核心论断（必背）
> **JavaScript 语言动态改变对象很容易，可以直接改写对象或对象的某个方法，并不需要「类」来实现装饰者模式。**

```javascript
// 原文原代码，原样保留
var plan = {
	fire: function() {
		console.log('发射普通子弹');
	}
}
var missleDecorator = function() {
	console.log(‘发射导弹’)；
}
var atomDecorator = function() {
	console.log(‘发射原子弹’)；
}
var fire1 = plan.fire;
plan.fire = function() {
	fire1();
	missleDecorator();
}
var fire2 = plan.fire;
plan.fire = function() {
	fire2();
	atomDecorator();
}
plan.fire();
// 输出：发射普通子弹、发射导弹、发射原子弹
```

**逐步拆解**：

| 步骤 | 发生了什么 | 此时 `plan.fire` 的行为 |
|---|---|---|
| ① **保存原方法** | `var fire1 = plan.fire;` | 原始：发射普通子弹 |
| ② **第一次装饰** | `plan.fire = function(){ fire1(); missleDecorator(); }` | **普通子弹 → 导弹** |
| ③ **保存「已装饰一次」的方法** | `var fire2 = plan.fire;` | — |
| ④ **第二次装饰** | `plan.fire = function(){ fire2(); atomDecorator(); }` | **普通子弹 → 导弹 → 原子弹** |
| ⑤ **调用** | `plan.fire()` | 输出三行 |

> [!note] 关键技巧
> **每装饰一次前，先把「当前版本的方法」存进一个变量（`fire1`、`fire2`）**，再在**新的 `plan.fire`** 里**先调用它、再执行新逻辑**。
> 这就是**层层包裹**——与 15.1 的「对象套对象」是同一个思想，**只是 JS 里直接用函数完成，不需要装饰类**。

> [!warning] 原文笔误标注
> 1. **`missleDecorator`** ——应为 **`missileDecorator`**（缺 `i`，`missle` → `missile`）。
> 2. **`console.log(‘发射导弹’)；`** ——使用了**中文引号 `‘ ’`** 与**中文分号 `；`**，应为英文符号。
> 3. 小标题原文写作 **「回到 Javascript 的装饰者」**，而正文中出现 **「装饰着模式」**——应为**「装饰者」**。

> [!tip] 与第 3 章 AOP 的关系（全书的收官呼应）
> 15.3 的手工包裹，正是第 3 章 3.2.3 的 **`Function.prototype.before` / `after`** 所做的事：
> ```javascript
> // 手工版（15.3）
> var fire1 = plan.fire;
> plan.fire = function(){ fire1(); missleDecorator(); };
>
> // AOP 版（3.2.3）
> plan.fire = plan.fire.after(missleDecorator);
> ```
> 二者的**执行顺序不同**：
> | 写法 | 顺序 |
> |---|---|
> | **15.3 手工包裹**（先调原函数，再调装饰） | **等价于 `after`** |
> | **`before`** | **先调装饰，再调原函数** |
> 另：**第 13 章 13.7 的 AOP 责任链**也是同一个 `after` 的变体（多加了 `ret === 'nextSuccessor'` 判断）。**第 3 章的 AOP 是本书的「元工具」，第 13、15 章都是它的具体应用。**

> [!warning] 语料缺失标注
> 编号从 **15.1** 直接跳到 **15.3**，**未见 15.2 一节**（按体例推测应为「装饰模式与代理模式的区别 / 装饰者模式的其他应用」等内容）。
> 另：**本章语料在 15.3 处结束，全书语料至此结束。**

> [!info] 建议复习原书图表：装饰模式的链式聚合结构图（Plane ← MissileDecorator ← AtomDecorator）
> 核心结论：**装饰者与被装饰者实现同一接口，因此可以无限套娃**；**请求从最外层进入，逐层向内传递，每层「先转发、后加料」**。
> 与**责任链**的区别：**装饰链上每个节点都会执行**（都要加料）；**责任链上只有一个节点真正处理**（处理完就停）。

> [!question] 自测
> 1. 装饰模式解决什么问题？为什么用它而不用继承？
> 2. 继承给对象添加功能的两个缺点？
> 3. 手写 `MissileDecorator` / `AtomDecorator`（面向对象版）？三层嵌套后的执行顺序是什么？
> 4. 为什么装饰类必须与被装饰对象实现同一个接口？
> 5. JS 版装饰者为什么不需要类？手写「保存原方法 → 重新赋值」的两层装饰？
> 6. 15.3 的手工包裹等价于 `before` 还是 `after`？为什么？
> 7. 装饰模式 vs 责任链模式：链上节点的执行行为有什么不同？
> 8. 装饰模式 vs 代理模式：二者都是「包一层」，意图有什么不同？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> **第 1 章**
> 1. JS 通过什么方式实现对象与对象之间的继承？（答：原型委托）
> 2. 静态类型 vs 动态类型的三点对比？鸭子类型的核心是 HAS-A 还是 IS-A？
> 3. 多态的思想是什么？「不变」与「可变」分别指什么？它对应哪个原则？
> 4. 为什么 JS 对象的多态性与生俱来？静态语言要靠什么才能表现多态？
> 5. JS 的封装靠什么实现？能模拟出哪两种访问权限？在「封装类型」方面能力如何？
> 6. 原型编程的四条基本规则？根对象是什么？`__proto__` 与 `prototype` 的关系？
> 7. 原型链查找的终点是什么？找不到属性时返回什么？
> 8. `Object.create(null)` 有什么特点？
>
> **第 2 章**
> 9. `this` 的四种指向？`new` 构造器时 `return` 一个对象的后果？
> 10. 为什么 `var getId = document.getElementById` 会抛错？怎么修？
> 11. `call` 与 `apply` 的参数差异？为什么原文说 `apply` 效率更高？传 `null` 时 `this` 是谁？
> 12. 手写 `bind` 的 4 步？`bind` 与 `call/apply` 的本质区别？
> 13. `A.apply(this, arguments)` 实现的继承叫什么？与原型链继承的区别？
>
> **第 3 章**
> 14. 闭包是怎么让局部变量「生命被延续」的？
> 15. 循环绑定事件弹出 5 的原因与修复方式？IIFE 写法怎么写？
> 16. `mult` 三个版本的演进逻辑？为什么要提炼 `calculate`？
> 17. `img` 上报丢失的原因与闭包修复方案？
> 18. 闭包导致内存泄露的机制（IE COM + 引用计数）与破解方法？
> 19. 高阶函数的两个定义条件？
> 20. 手写 `before` / `after`？`after` 返回的是谁的返回值？为什么能链式调用？
> 21. currying 的定义？通用 `currying` 里 `return arguments.callee` 的作用与严格模式问题？
> 22. uncurrying 解决什么问题？「必须有 length 属性」这个前提为什么重要？
> 23. throttle 的三个关键变量与默认间隔？它和 debounce 的区别？
> 24. timeChunk 的参数与分批间隔？它和 throttle 的本质区别？
> 25. 惰性载入相比「IIFE 预判断」好在哪里？手写 `addEvent` 的惰性载入版？
>
> **第 4 章 单例**
> 26. 单例的两个核心条件？4.1/4.2/4.3 三个版本的优缺点？
> 27. 为什么 `new CreateDiv('sven2')` 会返回第一次的实例？
> 28. 全局变量算不算单例？两种规避方式（命名空间 + 闭包私有变量）？
> 29. 手写 `getSingle`？为什么 `result || (result = fn.apply(this, arguments))` 要加括号？
>
> **第 5 章 策略**
> 30. 策略模式的两个角色？JS 版与面向对象版的差异？
> 31. 表单校验里 `cache` 存什么？`add` 里参数数组是怎么拼出来的？
> 32. 多规则版本为什么必须套一层 IIFE？
>
> **第 6 章 代理**
> 33. 保护代理 vs 虚拟代理？图片预加载的四步流程？
> 34. 为什么「不用代理也能预加载」却还要用代理？（单一职责 + 开闭原则）
> 35. 合并 HTTP 请求代理里 `if (timer) return;` 与节流的区别？
> 36. `minConsole` 惰性加载的两段式机制？为什么 `cache` 里的函数执行时能用上真正的 `log`？
> 37. 手写 `createProxyFactory`？它与 `getSingle` 的共性？
>
> **第 7 章 迭代器**
> 38. 迭代器模式的定义？内部 vs 外部迭代器的三点区别？
> 39. 手写 `Iterator`（`next`/`isDone`/`getCurrItem`）？它对应 ES6 标准 Iterator 的哪两个字段？
> 40. 一个对象「能被迭代」的两个条件？
>
> **第 8 章 发布-订阅**
> 41. 发布-订阅的两个作用？相比回调解决了哪三条耦合？
> 42. 实现自定义事件的三步？`trigger` 里为什么用 `Array.prototype.shift.call(arguments)`？
> 43. `installEvent` 的浅拷贝隐患？
> 44. 取消订阅为什么必须反向遍历？
> 45. 全局 Event 解决了哪两个问题、带来什么新问题？
> 46. 「先发布后订阅」的离线堆栈怎么工作？为什么执行完要置 `null`？
> 47. 推模型 vs 拉模型？JS 通常用哪种？
>
> **第 9 章 命令**
> 48. 命令模式的三个角色？为什么说它是「回调函数的面向对象替代品」？
> 49. 手写闭包版 `RefreshMenuBarCommand`？
> 50. 撤销为什么要记录 `oldPos`？撤销与重做的区别？
> 51. 手写 `MacroCommand`？为什么说「没有 receiver 的命令退化得和策略模式相近」？
> 52. 命令模式 vs 策略模式的四点区别？
>
> **第 10 章 组合**
> 53. 组合模式解决什么问题？「一致性」指什么一致？
> 54. 宏命令树里谁是 Composite、谁是 Leaf？
> 55. 叶子节点的 `add` 抛异常属于「透明方式」还是「安全方式」？
> 56. 为什么需要 `parent` 引用？（两个理由）
>
> **第 11 章 模板方法**
> 57. 模板方法模式基于什么机制？哪个方法是模板方法？
> 58. JS 没有抽象类的两种变通方案及其优缺点？
> 59. 钩子方法 vs 抽象方法的三点区别？`hook()` 默认返回什么？
> 60. 好莱坞原则的口号？手写无继承版 `Beverage(param)`？
>
> **第 12 章 享元**
> 61. 内部状态与外部状态的四条区分标准？为什么是「以时间换空间」？
> 62. 文件上传例子里 `uploadType` / `fileName` / `fileSize` 分别属于什么状态？重构后对象数量降到多少？
> 63. 手写 `UploadFactory`？它与 `getSingle` 的关系？
> 64. 享元的四条适用条件？什么情况下退化成单例？
> 65. 手写 `objectPoolFactory`？对象池与享元的本质区别？
>
> **第 13 章 责任链**
> 66. 责任链的定义？重构前 if-else 有几层嵌套？
> 67. 手写 `Chain`（`setNextSuccessor` / `passRequest`）？`nextSuccessor` 约定解决了什么？
> 68. 异步责任链为什么要新增 `next()`？`var self = this` 的作用？
> 69. 13.7 的 `after` 与第 3 章的 `after` 有什么区别？AOP 版的性能隐患？
>
> **第 14 章 中介者**
> 70. 中介者模式的作用（定义）？改造前后耦合形态从什么变成什么？
> 71. `playerDirector` 的两种实现方式？本书采用哪种？
> 72. `ReceiveMessage` 怎么分发消息？`changeTeam` 的三步？
> 73. 中介者 vs 发布-订阅的四点区别？
>
> **第 15 章 装饰**
> 74. 装饰模式解决什么问题？继承的两个缺点？
> 75. 手写 `MissileDecorator`（面向对象版）与 JS 版两层装饰？
> 76. 15.3 的手工包裹等价于 `before` 还是 `after`？
> 77. 装饰模式 vs 责任链：链上节点的执行行为有何不同？
>
> **贯穿全书**
> 78. 说出「闭包保存状态 + 返回包装函数 + `apply` 透传 + `fn` 作为参数注入」这个套路在本书出现的 **4 个地方**。
> 79. 哪些模式用到了 `apply`/`call` 来透传 `this` 与参数？（提示：bind、AOP、currying、uncurrying、getSingle、createProxyFactory、Chain.passRequest）
> 80. 哪些模式在 JS 里可以「不需要类、直接用函数/闭包实现」？（提示：单例、策略、命令、模板方法、装饰）

## 相关笔记

- [[JavaScript]]
- [[设计模式]]
- **原型链**
- **闭包**
- **高阶函数**
- [[单例模式]]
- [[策略模式]]
- **代理模式**
- **迭代器**
- **发布订阅**
- **命令模式**
- **组合模式**
- **模板方法**
- **享元模式**
- **责任链**
- **中介者模式**
- **装饰模式**
- **对象池**
- **AOP**
- **this**

