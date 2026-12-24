---
title: "Python编程风格（2）"
source: "d383d99cb6cca77a.txt"
author: ""
tags:
  - 编程语言/Python
  - Python/编程风格
  - 软件架构
  - 面向对象编程
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 22064
---

# Python编程风格（2）—— 第四部分 对象与对象交互

> [!abstract] 本册主线
> 第四部分用**同一个词频统计问题（TF Exercise）**当实验台，连写 6 个版本：**对象风格 → 消息风格 → 闭域风格 → 抽象对象风格 → 好莱坞风格 → 公告板风格**。
> 变化的不变量是：**数据（文件内容、停用词表、词频字典）永远这三份**；变量是**"实体之间怎么交互"**。
> 演进方向是一条清晰的耦合下山路线：
> - 第 10~12 章解决"**对象是什么**"：多方法对象 → 单 dispatch 对象 → 无类无 self 的字典对象。
> - 第 13 章解决"**依赖谁的什么**"：从依赖**具体类型**改为依赖**抽象行为**。
> - 第 14~15 章解决"**谁调用谁**"：把显式调用变成**注册回调**，再退化成**匿名发布/订阅**。
>
> 一句话记忆：**交互方式越间接，实体间耦合越低，控制流越难在源码里用眼睛追出来。**

> [!tip] 与（1）册的关系
> [[Python编程风格（1）]] 收录第二、三、五、六、七、八部分（单片/食谱/流水线/高尔夫、函数组合、**元编程**、**异常处理**、以数据为中心、**并发**）；本册补上它明确标注"未纳入源文件"的**第四部分**（第 10~15 章）。两册合起来才是完整的一本《Python 编程风格》。

---

## 目录概览

| 章节 | 风格 | 实体间交互方式 | 控制流 | 一句话核心 |
|---|---|---|---|---|
| 第 10 章 | 对象风格 | 直接调用**多个公开方法** | 显式、自上而下 | 数据封装在对象内，外部只能通过方法访问 |
| 第 11 章 | 消息风格 | 统一一个 `dispatch(message)` | 显式，但只有一个入口 | 消息 = 标签 + 参数，不能识别就 `Message not understood` |
| 第 12 章 | 闭域风格 | 字典取键再调用 `obj['key'](...)` | 显式，无类无 `self` | 对象是键值映射，方法用**第三人称**引用自身 |
| 第 13 章 | 抽象对象风格 | 依赖**抽象行为**而非具体类型 | 显式 | `abc.ABCMeta` + `@abstractmethod` + `register()` 虚拟子类 |
| 第 14 章 | 好莱坞风格 | **注册回调**，框架回头调用你 | **控制反转（IoC）** | "别打电话给我们，我们会打给你" |
| 第 15 章 | 公告板风格 | 匿名**发布 / 订阅** | **控制反转 + 完全匿名** | 只剩两个通用操作：`subscribe` 与 `publish` |

> [!warning] 未纳入源文件（诚实标注，不臆造）
> 1. 本册语料只有 **第四部分 对象与对象交互** 一个成员文件；其他各部分详见 [[Python编程风格（1）]]。
> 2. **每一章都缺 `x.2` 小节**：原文编号一律从 `x.1 约束` 直接跳到 `x.3 注解`（第 11/14/15 章另有 `x.4 系统设计中的应用`）。按原书体例，`x.2` 多为"示例程序"一节，而程序清单在语料中位于章节标题之后、`x.1` 之前。此处**按原文保留跳号**，不补写内容。
> 3. 全部 6 份代码均为 **Python 2 语法**（`print w, ' - ', c`、`dict.iteritems()`、`__metaclass__`、`xrange` 系列风格），笔记中**逐字保留原码**，仅在紧随其后的 callout 中给出 Python 3 等价写法，不改写原码。
> 4. 第 13 章 `AcceptTypes` 片段原文使用**弯引号 `’`**（U+2019）而非直引号 `'`，直接粘贴运行会报 `SyntaxError`，已在正文标注。

---

## 第四部分 对象与对象交互（来源：d383d99cb6cca77a.txt）

> [!abstract] 本部分定位
> 前几部分（[[Python编程风格（1）]]）都在摆弄**过程与函数**：单片、食谱、流水线、函数组合。从第四部分开始，问题被切成**实体**，全部分的注意力转向**实体之间怎么说话**。
> 同一个词频程序在 6 章里被重写 6 次，输入输出完全一样（读文件 → 去停用词 → 统计 → 打印前 25），变的只有交互方式。这就是本部分最值钱的读法：**对着同一份语义，比较 6 种交互结构的代价。**

---

### 第 10 章 对象风格

> [!tip] 章节定位
> 对象风格是本部分的"基准线"。后面 5 章的每一处改动，都是对这一章某个痛点的反应：方法太多（第 11 章）、类太重（第 12 章）、依赖具体类（第 13 章）、调用方向写死（第 14 章）、回调仍要知道注册到谁（第 15 章）。

#### 完整程序（原码逐字保留）

```python
#!/usr/bin/env python
import sys, re, operator, string
from abc import ABCMeta

#
# The classes
#
class TFExercise():
    __metaclass__ = ABCMeta

    def info(self):
        return self.__class__.__name__

class DataStorageManager(TFExercise):
    """ Models the contents of the file """
    
    def __init__(self, path_to_file):
        with open(path_to_file) as f:
            self._data = f.read()
        pattern = re.compile('[\W_]+')
        self._data = pattern.sub(' ', self._data).lower()

    def words(self):
        """ Returns the list words in storage """
        return self._data.split()

    def info(self):
        return super(DataStorageManager, self).info() + ": My major data structure is a " + self._data.__class__.__name__

class StopWordManager(TFExercise):
    """ Models the stop word filter """
    
    def __init__(self):
        with open('../stop_words.txt') as f:
            self._stop_words = f.read().split(',')
        # add single-letter words
        self._stop_words.extend(list(string.ascii_lowercase))

    def is_stop_word(self, word):
        return word in self._stop_words

    def info(self):
        return super(StopWordManager, self).info() + ": My major data structure is a " + self._stop_words.__class__.__name__

class WordFrequencyManager(TFExercise):
    """ Keeps the word frequency data """
    
    def __init__(self):
        self._word_freqs = {}

    def increment_count(self, word):
        if word in self._word_freqs:
            self._word_freqs[word] += 1
        else:
            self._word_freqs[word] = 1

    def sorted(self):
        return sorted(self._word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)

    def info(self):
        return super(WordFrequencyManager, self).info() + ": My major data structure is a " + self._word_freqs.__class__.__name__

class WordFrequencyController(TFExercise):
    def __init__(self, path_to_file):
        self._storage_manager = DataStorageManager(path_to_file)
        self._stop_word_manager = StopWordManager()
        self._word_freq_manager = WordFrequencyManager()

    def run(self):
        for w in self._storage_manager.words():
            if not self._stop_word_manager.is_stop_word(w):
                self._word_freq_manager.increment_count(w)

        word_freqs = self._word_freq_manager.sorted()
        for (w, c) in word_freqs[0:25]:
            print w, ' - ', c

#
# The main function
#
WordFrequencyController(sys.argv[1]).run()
```

> [!warning] Python 2 代码，逐字保留，不要在 Python 3 下直接跑
> 四处不兼容，改法如下：
> | 原文（Python 2） | Python 3 等价 | 说明 |
> |---|---|---|
> | `print w, ' - ', c` | `print(w, ' - ', c)` | `print` 由语句变函数 |
> | `self._word_freqs.iteritems()` | `self._word_freqs.items()` | Py3 移除了 `iteritems`；`items()` 本身就是惰性视图 |
> | `__metaclass__ = ABCMeta` | `class TFExercise(metaclass=ABCMeta)` | Py3 类体里的 `__metaclass__` 只是个普通属性，**不生效** |
> | `re.compile('[\W_]+')` | `re.compile(r'[\W_]+')` | `\W` 在普通字符串里是非法转义，Py3.12+ 会 `SyntaxWarning` |

> [!note] `info()` 是这一章的"自我描述"彩蛋
> `TFExercise.info()` 返回 `self.__class__.__name__`；子类用 `super(...).info() + ": My major data structure is a " + self._xxx.__class__.__name__` 追加自己的**主数据结构类型名**。
> 于是四个对象自我介绍分别是：`DataStorageManager: ... is a str`（第 10 章里 `self._data` 是字符串）、`StopWordManager: ... is a list`、`WordFrequencyManager: ... is a dict`。
> 这条线其实是全书的暗线：**一个对象 = 一份主数据结构 + 一组操作它的过程**。认清"主数据结构是什么"，就认清了这个对象。
> ⚠️ 注意 `WordFrequencyController` 没有覆写 `info()`，继承来的 `info()` 会返回 `'WordFrequencyController'` —— 它确实没有自己的主数据结构，它只持有别人的引用。这正好说明**控制器不是数据对象**。

#### 10.1 约束

> [!abstract] 风格约束（4 条）
> 1. **分解方式**：较大问题被分解为**问题域相关的对象**。
> 2. **封装**：每一个对象都是一个**封装数据的实体，过程暴露在外部**。
> 3. **访问限制**：数据只能通过这些过程访问，**不可直接访问**。
> 4. **多态**：每个对象可**重新定义**在其他对象中已经定义好的过程。

> [!note] 读法：把这 4 条当成检查单
> 对着代码逐条验收：
> - 第 1 条 → 分成 `DataStorageManager` / `StopWordManager` / `WordFrequencyManager` / `WordFrequencyController` 四个对象，每个都对应问题域里一个概念（原文、停用词表、词频表、调度）。
> - 第 2 条 → `self._data`、`self._stop_words`、`self._word_freqs` 是数据；`words()`、`is_stop_word()`、`increment_count()`、`sorted()`、`run()` 是暴露在外部的过程。
> - 第 3 条 → 三个数据属性都带**单下划线**前缀 `_`，是 Python 的"约定私有"：不阻止访问，但声明"别碰"。
> - 第 4 条 → `info()` 在 `TFExercise` 里定义，在三个子类里被**重新定义**（覆写），四个类给出不同的自我介绍。

#### 10.3 注解

> [!abstract] 四条注解
> 1. 对象风格中，问题被划分为**过程集合**；每个集合共享并隐藏了**主数据结构**和**控制流程**。数据封装与这些过程合称**对象**。对象外部无法直接访问数据，只能通过公开的过程（又称**方法**）访问。从调用者角度，只要**过程接口一致**，对象就可以被实现不同的其他对象取代。
> 2. 对象风格的本质是：**对象的过程共享对象内的数据，而数据在对象外部不可见**。这种风格通常与**类和继承**联系在一起，但严格讲这些概念在此风格中**可有可无**。
> 3. 一般语言都用**类**定义数据与功能的封装，但**类不是 OOP 的核心**，在对象风格中可有可无——类只是定义对象的一种机制。**JavaScript 并没有显式支持类**，类会以函数、字典等其他方式定义。
> 4. 上例中 `TFExercise` 为**抽象类**，Python 用 `class A(B)` 实现继承。

> [!warning] 最容易记错的一条：类 ≠ OOP
> 原文反复强调：**类不是面向对象编程的核心，它只是"定义对象的一种机制"**。
> 判据是——**封装 + 通过过程访问 + 可替换**这三条满足了，就是对象风格；有没有 `class` 关键字无所谓。第 12 章的闭域风格就是**零 `class`** 的对象风格实现，可以直接对照。
>
> 同理，`TFExercise` 虽然是"抽象类"，但它的抽象性并不来自 `ABCMeta`，而来自"它只提供 `info()` 这一个默认实现 + 约定子类覆写"。**`ABCMeta` 只是让"抽象"这件事在语言层面可声明，不是对象风格的必要条件。**

> [!info] 第 10 章对象—数据结构对照表（复习时默写的骨架）

| 类 | 主数据结构 | 类型 | 公开方法 | 被谁调用 |
|---|---|---|---|---|
| `TFExercise` | 无（抽象基类） | — | `info()` | 被三个数据类覆写 |
| `DataStorageManager` | `self._data` | `str` | `words()`、`info()` | 控制器 |
| `StopWordManager` | `self._stop_words` | `list` | `is_stop_word()`、`info()` | 控制器 |
| `WordFrequencyManager` | `self._word_freqs` | `dict` | `increment_count()`、`sorted()`、`info()` | 控制器 |
| `WordFrequencyController` | 无（持有三个引用） | — | `run()` | `main` |

> [!question] 自测：控制流在谁手里？
> 第 10 章的控制流是**显式且集中**的：全部在 `WordFrequencyController.run()` 的 6 行里。
> 1. `self._storage_manager.words()` —— 拉数据。
> 2. `if not self._stop_word_manager.is_stop_word(w)` —— 过滤。
> 3. `self._word_freq_manager.increment_count(w)` —— 累加。
> 4. `self._word_freq_manager.sorted()` —— 排序。
> 5. `word_freqs[0:25]` —— 取前 25。
> 6. `print` —— 输出。
>
> 请记住这张图：第 14、15 章要做的，就是把这 6 行"拉—过—累—排—取—打"**拆散并反转**。先看清集中版本，后面才不会晕。

> [!warning] 原文笔误 / 抽取噪音（如实标注，不擅自改）
> - 10.3 第 4 条写作"**上述里中** `TFExercise` 为抽象类"，应为"上述**例**中"。
> - 10.3 第 3 条"javascript 并没有**显示**支持类"，应为"**显式**"。
> - 代码 `pattern = re.compile('[\W_]+')` 使用非 raw 字符串，Python 3.12+ 会发 `SyntaxWarning: invalid escape sequence '\W'`；正确写法 `r'[\W_]+'`（功能不受影响，但属于应当修掉的隐患）。
> - 三个 `info()` 方法拼接时原文 `"... is a " + self._data.__class__.__name__` 结尾**没有句号**，四行输出格式一致，非笔误。

> [!note] 缺失小节
> 原文从 `10.1 约束` 直接到 `10.3 注解`，**未提供 10.2**（按体例应为"示例程序"，程序清单已置于章节开头）。此处保留跳号。

---

### 第 11 章 消息风格

> [!tip] 章节定位
> 第 10 章的每个对象都暴露**好几个**方法（`words`/`is_stop_word`/`increment_count`/`sorted`/`run`）。消息风格做一个极端收敛：**每个对象只暴露一个方法 `dispatch`**。
> 这一改带来的直接后果是：对象之间的交互从"调用某个具体方法"变成"**发送一条消息**"，消息是否被理解由**接收方**决定。

#### 完整程序（原码逐字保留）

```python
#!/usr/bin/env python
import sys, re, operator, string

class DataStorageManager():
    """ Models the contents of the file """
    _data = ''

    def dispatch(self, message):
        if message[0] == 'init':
            return self._init(message[1])
        elif message[0] == 'words':
            return self._words()
        else:
            raise Exception("Message not understood " + message[0])
 
    def _init(self, path_to_file):
        with open(path_to_file) as f:
            self._data = f.read()
        pattern = re.compile('[\W_]+')
        self._data = pattern.sub(' ', self._data).lower()

    def _words(self):
        """ Returns the list words in storage"""
        data_str = ''.join(self._data)
        return data_str.split()

class StopWordManager():
    """ Models the stop word filter """
    _stop_words = []

    def dispatch(self, message):
        if message[0] == 'init':
            return self._init()
        elif message[0] == 'is_stop_word':
            return self._is_stop_word(message[1])
        else:
            raise Exception("Message not understood " + message[0])
 
    def _init(self):
        with open('../stop_words.txt') as f:
            self._stop_words = f.read().split(',')
        self._stop_words.extend(list(string.ascii_lowercase))

    def _is_stop_word(self, word):
        return word in self._stop_words

class WordFrequencyManager():
    """ Keeps the word frequency data """
    _word_freqs = {}

    def dispatch(self, message):
        if message[0] == 'increment_count':
            return self._increment_count(message[1])
        elif message[0] == 'sorted':
            return self._sorted()
        else:
            raise Exception("Message not understood " + message[0])
 
    def _increment_count(self, word):
        if word in self._word_freqs:
            self._word_freqs[word] += 1
        else:
            self._word_freqs[word] = 1

    def _sorted(self):
        return sorted(self._word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)

class WordFrequencyController():

    def dispatch(self, message):
        if message[0] == 'init':
            return self._init(message[1])
        elif message[0] == 'run':
            return self._run()
        else:
            raise Exception("Message not understood " + message[0])
 
    def _init(self, path_to_file):
        self._storage_manager = DataStorageManager()
        self._stop_word_manager = StopWordManager()
        self._word_freq_manager = WordFrequencyManager()
        self._storage_manager.dispatch(['init', path_to_file])
        self._stop_word_manager.dispatch(['init'])

    def _run(self):
        for w in self._storage_manager.dispatch(['words']):
            if not self._stop_word_manager.dispatch(['is_stop_word', w]):
                self._word_freq_manager.dispatch(['increment_count', w])

        word_freqs = self._word_freq_manager.dispatch(['sorted'])
        for (w, c) in word_freqs[0:25]:
            print w, ' - ', c

#
# The main function
#
wfcontroller = WordFrequencyController()
wfcontroller.dispatch(['init', sys.argv[1]])
wfcontroller.dispatch(['run'])
```

> [!note] 消息的结构：一个 list，第 0 位是标签
> 代码里消息统一写成 `list`：`['init', path_to_file]`、`['words']`、`['is_stop_word', w]`、`['sorted']`、`['run']`。
> - `message[0]` = **标签**（能识别该消息的名字）
> - `message[1:]` = **传给内部过程的参数**（可以没有）
>
> `dispatch` 的实现形态固定为三段式：
> ```python
> if message[0] == 'X':      return self._X(message[1])
> elif message[0] == 'Y':    return self._Y()
> else:                      raise Exception("Message not understood " + message[0])
> ```
> 真正的实现全部下沉到**下划线私有方法** `_init` / `_words` / `_is_stop_word` / `_increment_count` / `_sorted` / `_run`，`dispatch` 只做**路由**。

#### 11.1 约束

> [!abstract] 风格约束（3 条）
> 1. **分解方式**：较大问题被分解为问题域相关的对象。
> 2. **单一入口**：每个对象是**仅公开一个过程**的数据封装，该过程能够**接收和发送消息**。
> 3. **分发机制**：**消息分发机制**能将消息发送至另一个封装。

> [!note] 与第 10 章对照：只改了一条约束
> | 约束 | 第 10 章 对象风格 | 第 11 章 消息风格 |
> |---|---|---|
> | 分解 | 问题域相关的对象 | **完全相同** |
> | 公开接口 | 每个对象多个过程 | **每个对象仅一个过程** `dispatch` |
> | 交互 | 直接调方法 | 由**分发机制**把消息发给另一个封装 |
>
> 也就是说：**程序划分方法一致，只是视角不同**。原文 11.3 第 1 条明说"对于对象风格，消息风格采用不同视角，但程序划分方法一致"。
> 这一点非常重要：**四个类的职责边界、三份主数据结构，在第 10、11、13 章里完全没变**。变的只是"门"的数量。

#### 11.3 注解

> [!abstract] 四条注解
> 1. 对象风格下对象向外界公开**一系列过程**；消息风格下对象只公开**一个接收消息的过程**。数据和过程都隐藏其中。可被解释的消息通过过程执行处理；**无法被对象解释的消息**被忽略或产生某种形式的错误；另一些消息不由该对象处理，而由**其他域接收对象相关的对象**处理。
> 2. 上述程序**所有的类只公开一个接收消息的方法：`dispatch`**。
> 3. 消息由**一个能识别该消息的标签**以及**传递给内部过程的参数（或无参数）**组成。根据不同标签，内部过程可能被调用，也可能抛出 `Message not understood` 异常。**对象之间通过发送消息交互**。
> 4. **继承**可以实现重用，**代理**也可以。

> [!warning] 本章最硬的陷阱：类属性被当成了"每实例"状态
> 第 11 章把 `DataStorageManager._data`、`StopWordManager._stop_words`、`WordFrequencyManager._word_freqs` 写成了**类属性**（写在 `class` 体里、不在 `__init__` 里）。后果分两种：
>
> | 属性 | 使用方式 | 是否踩坑 |
> |---|---|---|
> | `_data = ''` | `_init` 里 `self._data = f.read(...)` —— **重新绑定**，创建实例属性 | 安全 |
> | `_stop_words = []` | `_init` 里 `self._stop_words = f.read().split(',')` —— **重新绑定** | 安全 |
> | `_word_freqs = {}` | `_increment_count` 里 `self._word_freqs[word] = 1` —— **原地修改**！ | ⚠️ **所有实例共享同一个字典** |
>
> 因为 `self._word_freqs[word] += 1` 是**读取类属性再原地改**，从不绑定到实例，所以：
> ```python
> a = WordFrequencyManager(); b = WordFrequencyManager()
> a.dispatch(['increment_count', 'x'])
> b.dispatch(['sorted'])   # → [('x', 1)]   ← 泄漏！
> ```
> **修复**：在 `__init__` 里写 `self._word_freqs = {}`，让每个实例拿到自己的字典。
> 同理，第 14 章 `WordFrequencyFramework._load_event_handlers = []`、`WordFrequencyCounter._word_freqs = {}` 也是同一类问题（见第 14 章的专门标注）。

> [!info] 消息路由表（背下来就掌握了本章）

| 接收者 | 可识别的标签 | 转发到 | 参数 |
|---|---|---|---|
| `DataStorageManager` | `init` | `_init` | `path_to_file` |
| `DataStorageManager` | `words` | `_words` | 无 |
| `StopWordManager` | `init` | `_init` | 无 |
| `StopWordManager` | `is_stop_word` | `_is_stop_word` | `word` |
| `WordFrequencyManager` | `increment_count` | `_increment_count` | `word` |
| `WordFrequencyManager` | `sorted` | `_sorted` | 无 |
| `WordFrequencyController` | `init` | `_init` | `path_to_file` |
| `WordFrequencyController` | `run` | `_run` | 无 |

> [!note] `"Message not understood"` 是 Smalltalk 的血统
> 这句异常文本直接来自 Smalltalk 的 `doesNotUnderstand:`。它揭示消息风格的核心语义：**接收方对"能不能处理"拥有最终解释权**。
> 与第 10 章对比：
> - 对象风格里，调错方法 = `AttributeError`，在**调用点**炸；
> - 消息风格里，发错消息 = 运行时异常，在**接收方内部**炸，异常信息自带消息名。
>
> 好处是**可降级**：接收方可以选择"忽略不认识的消息"而不是抛异常（原文 11.3 第 1 条给了这个选项），这为**代理**留出空间——一个代理对象收到不认识的消息，可以原样转发给真正的目标。

> [!note] 第 4 条"继承可以实现重用，代理也可以"怎么落地
> 第 10 章用 `class DataStorageManager(TFExercise)` **继承**来复用 `info()`；
> 第 11 章**一个继承都没有**，四个类彼此独立，控制器靠**持有引用 + 转发消息**来复用它们的能力 —— 这就是**代理 / 组合**。
> 本章给出结论：**复用不一定要继承**。这条结论在第 13 章会被 `register()`（虚拟子类）再强化一次。

> [!question] 自测
> 1. 为什么 `WordFrequencyController` 的 `_init` 里要先 `dispatch(['init', path])` 再 `dispatch(['init'])`，顺序能不能换？（提示：本例能换，因为两者无依赖；但第 14 章的注册顺序**不能**换。）
> 2. 消息用 `list` 而非 `tuple`，代价是什么？（提示：可变的消息体可被接收方篡改；`tuple` 更接近"值消息"。原文代码三处写成 `['words']`、`['sorted']`、`['run']`，混用两种括号风格。）
> 3. 若把 `_word_freqs` 移进 `__init__`，需要新增什么？（提示：本章没有 `__init__`，新增后 `dispatch` 的 `init` 分支要改成调用 `self._init()` 或直接构造时传参。）

#### 11.4 系统设计中的应用

> [!abstract] 分布式系统
> 在**没有抽象的分布式系统**中，组件之间通过**发送消息**进行交互。
> **面向对象的消息分发风格比远程方法调用（RPC）更适用于分布式系统设计**，因为**消息的开销比组件间直接交互低得多**。

> [!note] 为什么消息比 RPC 更适合分布式
> 把三件事摆在一起看：
>
> | 维度 | 远程方法调用（RPC） | 消息分发 |
> |---|---|---|
> | 耦合 | 调用方要知道**方法名 + 签名 + 位置** | 只需知道**消息格式** |
> | 时序 | 通常是**同步阻塞**：等返回值 | 天然**异步**：发出即返回 |
> | 失败处理 | 异常要跨网络传播、重试语义复杂 | 不认识就忽略 / 进死信队列 |
> | 开销 | 序列化 + 存根 + 强类型校验重 | 消息头 + 负载，轻 |
>
> 结论：**跨进程/跨机器时，"调用一个方法"的抽象成本太高，"发一条消息"的抽象刚好**。这也是为什么 Actor 模型、消息队列（MQ）天然采用消息语义（可对照 [[Python编程风格（1）]] 第 28 章参与者风格与 **Actor模型**）。

> [!warning] 缺失小节
> 原文从 `11.1` 直接到 `11.3`，**未提供 11.2**；`11.4` 之后直接结束本章。

---

### 第 12 章 闭域风格

> [!tip] 章节定位
> 第 12 章把 `class` 整个拿掉：**对象 = 一个字典（键值映射）**，值要么是数据，要么是 `lambda`。
> 这是第 10 章注解里"**类不是 OOP 的核心**"那句话的现场证明，也是理解 **JavaScript 原型式 OOP** 的最佳跳板。

#### 完整程序（原码逐字保留）

```python
#!/usr/bin/env python
import sys, re, operator, string

# Auxiliary functions that can't be lambdas
#
def extract_words(obj, path_to_file):
    with open(path_to_file) as f:
        obj['data'] = f.read()
    pattern = re.compile('[\W_]+')
    data_str = ''.join(pattern.sub(' ', obj['data']).lower())
    obj['data'] = data_str.split()

def load_stop_words(obj):
    with open('../stop_words.txt') as f:
        obj['stop_words'] = f.read().split(',')
    # add single-letter words
    obj['stop_words'].extend(list(string.ascii_lowercase))

def increment_count(obj, w):
    obj['freqs'][w] = 1 if w not in obj['freqs'] else obj['freqs'][w]+1

data_storage_obj = {
    'data' : [],
    'init' : lambda path_to_file : extract_words(data_storage_obj, path_to_file),
    'words' : lambda : data_storage_obj['data']
}

stop_words_obj = {
    'stop_words' : [],
    'init' : lambda : load_stop_words(stop_words_obj),
    'is_stop_word' : lambda word : word in stop_words_obj['stop_words']
}

word_freqs_obj = {
    'freqs' : {},
    'increment_count' : lambda w : increment_count(word_freqs_obj, w),
    'sorted' : lambda : sorted(word_freqs_obj['freqs'].iteritems(), key=operator.itemgetter(1), reverse=True)
}

data_storage_obj['init'](sys.argv[1])
stop_words_obj['init']()

for w in data_storage_obj['words']():
    if not stop_words_obj['is_stop_word'](w):
        word_freqs_obj['increment_count'](w)

word_freqs = word_freqs_obj['sorted']()
for (w, c) in word_freqs[0:25]:
    print w, ' - ', c
```

> [!note] 三个"辅助函数"为什么不能写成 lambda
> 原文注释写得很清楚：`# Auxiliary functions that can't be lambdas`。原因是 **Python 的 `lambda` 主体只能是单个表达式**，不能含语句：
>
> | 函数 | 为什么不能是 lambda |
> |---|---|
> | `extract_words` | 有 `with` 语句 + 多次赋值（`obj['data']` 写两次） |
> | `load_stop_words` | 有 `with` 语句 + `extend` 调用 |
> | `increment_count` | **可以**写成 lambda，原文却抽成了函数 |
>
> `increment_count` 那行其实**可以**写成 `lambda w: word_freqs_obj['freqs'].__setitem__(w, 1 if w not in word_freqs_obj['freqs'] else word_freqs_obj['freqs'][w]+1)`，但可读性崩坏。原文抽成命名函数是**可读性取舍**，不是语言限制 —— 复习时不要记混成"也不能是 lambda"。

> [!info] 三张映射表：域 vs 方法

| 对象 | 域（键 → 简单值） | 方法（键 → 函数） |
|---|---|---|
| `data_storage_obj` | `'data' : []` → 单词列表 | `'init'`、`'words'` |
| `stop_words_obj` | `'stop_words' : []` → 停用词列表 | `'init'`、`'is_stop_word'` |
| `word_freqs_obj` | `'freqs' : {}` → 词频字典 | `'increment_count'`、`'sorted'` |

#### 12.1 约束

> [!abstract] 风格约束（3 条）
> 1. **分解方式**：较大问题被分解为问题域相关的对象。
> 2. **映射结构**：每个对象是一个**键值映射**，其中**某些值是过程 / 函数**。
> 3. **闭合性**：对象的**方法引用对象自身的键**，使得映射是**关闭的（closed）**。

> [!warning] "闭合"到底闭的是什么
> 第 3 条是本章名字的来源，也是最容易被忽略的一条：
> **方法的函数体里只允许出现"本映射自己的键"**。
> ```python
> 'words' : lambda : data_storage_obj['data']     # ← 引用的是自己这个映射的 'data' 键
> ```
> 一个对象不能伸手去拿**另一个对象的键**。想产生交互，只能通过**显式调用对方的方法**（`stop_words_obj['is_stop_word'](w)`），不能 `stop_words_obj['stop_words']` 直接读数据。
> 这就是"闭域"：**域（键集合）对外封闭，只有方法能进出**。和第 10、11 章的封装是同一件事，只是实现手段从 `_` 前缀 / 私有方法换成了"约定：只调方法键"。

#### 12.3 注解

> [!abstract] 七条注解
> 1. 该风格中，对象只是**键值的简单映射**：有些值是简单数据，另一些是过程或函数。
> 2. `data_storage_obj` 用于数据存储，用字典结构：第一个键 `data` 保存从输入文件读入的单词；第二个键 `init` 为**构造函数**或该字典中**最先被调用的函数**（`init` 有一个参数，调用形如 `data_storage_obj['init'](sys.argv[1])`）；第三个键 `words` 是一个函数，**返回该对象的 `data` 域**。
> 3. 把映射当对象时须遵循规则：**域 = 键与简单值的映射；方法 = 键与函数的映射**。这些简单对象以**第三人称**指代自身（`lambda : data_storage_obj['data']`），**没有 `this` 或 `self` 之类的自我引用**。
> 4. 闭域风格体现了基于对象编程的另一个特色：**原型**。这种 OOP **不存在类的概念，每个对象都是独一无二的**，如 JS 中的对象概念即这种风格。**原型**是无类面向对象语言中的对象，带有自己的数据和函数，可自由改变而不影响其他对象；**新原型可通过复制已存在的原型获得**。
> 5. 优点：**实例化过程简单** —— `ds2 = data_storage_obj.copy()`。
> 6. 优点：**扩展对象更简单** —— 只需在映射中加入更多键或移除键即可。
> 7. 缺点：**没有访问控制**。由于所有键都可以访问，因此**不存在隐藏的键**，只能由程序员使用**约束**（约定）来保证。

> [!note] "第三人称指代自身"是本章的签名特征
> 第 10 章用 `self`、第 11 章用 `self`、第 12 章用的是**对象在模块里的变量名本身**：
> ```python
> 'words' : lambda : data_storage_obj['data']
> #                  ^^^^^^^^^^^^^^^^ 不是 self，是模块全局名
> ```
> 这在技术上叫**闭包捕获全局名**：`lambda` 并不持有对象，它持有的是"在 `globals()` 里查 `data_storage_obj` 这个动作"。
> **正因如此，第 5 条的 `copy()` 会出大问题**（见下方 callout）。

> [!warning] `copy()` 复刻出的原型，方法仍然指向原对象 —— 本章最大的坑
> 原文第 5 条给了一行实例化：
> ```python
> >>> ds2 = data_storage_obj.copy()
> ```
> 看起来得到了一个"新对象"，但 `dict.copy()` 是**浅拷贝**，拷贝的是**值的引用**。于是：
> - `'data'` 键：列表对象被**共享**，`ds2['data']` 和 `data_storage_obj['data']` 是同一个 `list`（在 `extract_words` 里被整体重新赋值前是共享的）。
> - `'init'` 键：`lambda` 函数体里写死了 `extract_words(data_storage_obj, ...)` —— **名字是原对象的**。所以 `ds2['init'](path)` 会把数据**写进原对象 `data_storage_obj`**，而 `ds2['data']` 纹丝不动。
>
> ```python
> ds2 = data_storage_obj.copy()
> ds2['init']('a.txt')                 # 实际写入 data_storage_obj['data']
> ds2['words']()                       # → 仍是 data_storage_obj['data'] 的内容（因为 lambda 读的也是原名）
> ```
> 结论：**闭域风格的"复制"只复制了数据槽，没复制行为绑定**。真正想要独立原型，得**重建整个字典字面量**，或者把方法写成接受 `obj` 参数的高阶形式（如原文的辅助函数 `extract_words(obj, path)` 那样 —— 注意它已经是 `obj` 参数化的，只是 `lambda` 里硬编码了对象名；改法：`'init': lambda p, _self=None: ...` 并不优雅，实践中更常见的是写一个 `make_data_storage()` 工厂函数）。

> [!info] 优点 vs 缺点，一表打尽

| 维度 | 闭域风格的表现 | 对照第 10 章 |
|---|---|---|
| 实例化 | `obj.copy()`，一行，**无需类/构造器** | `DataStorageManager(path)`，要写 `class` |
| 扩展 | 加/删键即可，**可运行时增删方法** | 要改类定义，`monkey patch` 才行 |
| 访问控制 | **完全没有**：所有键都可见 | `_` 前缀约定 + 私有方法约定 |
| 自我引用 | 第三人称（全局名），**易被 copy 击穿** | `self`，安全可靠 |
| 类型身份 | 无类 → 无 `isinstance` 可用 | 有类可查 |
| 内存 | 每个对象一份字典 + 一份 lambda | 方法在类上共享，更省 |

> [!note] 与 JavaScript 的对应关系（本书作者特意点出）
> | 闭域风格概念 | JavaScript 对应 |
> |---|---|
> | 键值映射对象 | `{}` 对象字面量 |
> | 值为函数的键 | 方法属性 |
> | 无类、每个对象独一无二 | 原型式 OOP（ES6 `class` 之前） |
> | 复制已有原型得到新原型 | `Object.create(proto)` / `Object.assign({}, proto)` |
> | 没有隐藏的键 | JS 对象属性默认全部可枚举（直到 `Symbol` / `#private`） |
>
> 反过来，JS 也是第 10 章注解第 3 条"javascript 并没有显式支持类"的注脚 —— 在 ES6 之前，JS 就是用**函数 + 字典**定义"类"的。

> [!question] 自测
> 1. 为什么 `data_storage_obj['words']()` 能返回单词列表，而 `data_storage_obj['data']` 在 `init` 之前是 `[]`、之后是 `list`？（提示：`extract_words` 里 `obj['data']` 被赋值两次：先 `str`，后 `list`。）
> 2. `increment_count(obj, w)` 为什么要单独抽成函数？（提示：`lambda` 里不能写 `if ... else` **语句**，但三元**表达式**可以；这里是可读性取舍。）
> 3. 如果想让闭域对象支持"私有键"，Python 里能做什么？（提示：`dict` 做不到；可换用 `types.SimpleNamespace` 同样做不到；真正需要访问控制要回到 `class` + property，或者约定式下划线前缀键名 `'_freqs'`。）

> [!warning] 缺失小节与原文笔误
> - 原文从 `12.1` 直接到 `12.3`，**未提供 12.2**。
> - 12.3 第 2 条"此处使用了**简直**映射的字典结构"，应为"**键值**映射"（抽取噪音，已按语义理解，未改原文字面含义）。
> - 12.3 第 1 条"只是键值的简单**映映射**"，重复字，原文笔误。
> - 代码最后一节 `print w, ' - ', c` 前一行有一个**制表符缩进**残留（`\t`），与原文件排版有关，Python 2 下不影响执行，Python 3 下需一并改为 `print(...)`。

---

### 第 13 章 抽象对象风格

> [!tip] 章节定位
> 前三章都在问"**对象长什么样**"；第 13 章换问题：**调用方到底该依赖什么？**
> 答案：依赖**抽象行为（抽象对象定义的操作）**，而不是具体对象的内容/类型。
> 这一章是全书从"风格"迈向"**架构**"的转折点 —— 第 14、15 章的解耦都建立在这一章的"依赖抽象"之上。

#### 完整程序（原码逐字保留）

```python
#!/usr/bin/env python
import abc, sys, re, operator, string

#
# The abstract things
#
class IDataStorage (object):
    """ Models the contents of the file """
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def words(self):
        """ Returns the words in storage """
        pass

class IStopWordFilter (object):
    """ Models the stop word filter """
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def is_stop_word(self, word):
        """ Checks whether the given word is a stop word """
        pass

class IWordFrequencyCounter(object):
    """ Keeps the word frequency data """
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def increment_count(self, word):
        """ Increments the count for the given word """
        pass

    @abc.abstractmethod
    def sorted(self):
        """ Returns the words and their frequencies, sorted by frequency""" 
        pass

#
# The concrete things
#
class DataStorageManager:
    _data = ''
    def __init__(self, path_to_file):
        with open(path_to_file) as f:
            self._data = f.read()
        pattern = re.compile('[\W_]+')
        self._data = pattern.sub(' ', self._data).lower()
        self._data = ''.join(self._data).split()

    def words(self):
        return self._data

class StopWordManager:
    _stop_words = []
    def __init__(self):
        with open('../stop_words.txt') as f:
            self._stop_words = f.read().split(',')
        self._stop_words.extend(list(string.ascii_lowercase))

    def is_stop_word(self, word):
        return word in self._stop_words

class WordFrequencyManager:
    _word_freqs = {}

    def increment_count(self, word):
        if word in self._word_freqs:
            self._word_freqs[word] += 1
        else:
            self._word_freqs[word] = 1

    def sorted(self):
        return sorted(self._word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)


#
# The wiring between abstract things and concrete things
#
IDataStorage.register(DataStorageManager)
IStopWordFilter.register(StopWordManager)
IWordFrequencyCounter.register(WordFrequencyManager)

#
# The application object
#
class WordFrequencyController:
    def __init__(self, path_to_file):
        self._storage = DataStorageManager(path_to_file)
        self._stop_word_manager = StopWordManager()
        self._word_freq_counter = WordFrequencyManager()

    def run(self):
        for w in self._storage.words():
            if not self._stop_word_manager.is_stop_word(w):
                self._word_freq_counter.increment_count(w)

        word_freqs = self._word_freq_counter.sorted()
        for (w, c) in word_freqs[0:25]:
            print w, ' - ', c

#
# The main function
#
WordFrequencyController(sys.argv[1]).run()
```

> [!info] 抽象 ↔ 具体接线表（本章骨架）

| 抽象对象（接口） | 抽象方法 | 具体类 | 实现方式 |
|---|---|---|---|
| `IDataStorage` | `words()` | `DataStorageManager` | `register()` 注册为虚拟子类 |
| `IStopWordFilter` | `is_stop_word(word)` | `StopWordManager` | `register()` 注册为虚拟子类 |
| `IWordFrequencyCounter` | `increment_count(word)`、`sorted()` | `WordFrequencyManager` | `register()` 注册为虚拟子类 |

> [!warning] Python 3 下这段代码有两个"静默失效"点（必须知道）
> 1. **`__metaclass__ = abc.ABCMeta` 在 Python 3 里不生效**。Py3 的写法是 `class IDataStorage(metaclass=abc.ABCMeta)`，或者更省事地继承 `abc.ABC`：
>    ```python
>    class IDataStorage(abc.ABC):
>        @abc.abstractmethod
>        def words(self): ...
>    ```
>    Py3 里类体中的 `__metaclass__` 只是个**普通类属性**，元类仍是 `type`。后果是 `@abc.abstractmethod` **只给函数打了个 `__isabstractmethod__ = True` 标记，没人来检查**，于是 `IDataStorage()` **能被直接实例化**，抽象方法约束形同虚设。
> 2. `sorted()` 里仍是 `self._word_freqs.iteritems()`，Py3 需改为 `.items()`；`print w, ' - ', c` 需改为 `print(w, ' - ', c)`。
>
> 顺带一提：`IDataStorage.register(DataStorageManager)` 在 Py3 里**还能跑**（`register` 是 `ABCMeta` 的方法），但如果元类没生效，`IDataStorage` 根本不是 `ABCMeta` 的实例，这一行会直接抛 `AttributeError: type object 'IDataStorage' has no attribute 'register'` —— 所以在 Py3 下这段代码**必须先修元类**才能继续。

#### 13.1 约束

> [!abstract] 风格约束（4 条）
> 1. **分解方式**：较大问题被分解为问题域相关的**抽象对象**。
> 2. **抽象定义**：抽象对象的定义是**对象抽象的行为**。
> 3. **绑定**：具体对象以某种方式与抽象对象绑定，**绑定机制不定**。
> 4. **依赖方向**：应用程序的其他部分**并不依赖对象的内容，而依赖对象的行为**。

> [!note] 第 3 条"绑定机制不定"是本章的开放项
> 原文特意说机制**不定**，书中给了两条路：
> - **路径 A：继承** —— `class DataStorageManager(IDataStorage)`，抽象基类被子类直接继承（13.3 第 4 条前半句）。
> - **路径 B：注册虚拟子类** —— `IDataStorage.register(DataStorageManager)`（13.3 第 4 条后半句，也是示例程序采用的方式）。
>
> 示例选了 B，原因很实在：**具体类 `DataStorageManager` 根本不需要从 `IDataStorage` 继承任何实现**，它只要"被认可为" `IDataStorage` 即可。注册式绑定让具体类保持**零继承负担**（不用被迫接受 MRO、不用初始化抽象基类）。

#### 13.3 注解

> [!abstract] 五条注解
> 1. 该风格中，问题首先被划分为问题中**重要抽象数据的操作集合**；这些抽象操作定义了返回其建模的数据结构的方法。
> 2. 第一阶段**不存在具体对象，只有抽象对象**。应用程序任何部分使用数据时，只需通过这些操作了解对象的抽象定义。第二阶段**根据抽象对象给出具体实现**。从调用者角度，只要提供相同的抽象操作，具体实现间就可以**互相替换**。
> 3. 使用 `__metaclass__ = abc.ABCMeta` 的机制定义抽象对象，`@abstractmethod` 定义抽象方法。**抽象对象的任何实现都必须提供这些操作的具体实现**。
> 4. 抽象基类可被子类直接继承，也可将其他类**注册**到抽象基类下当**虚拟子类**：
>    ```python
>    IDataStorage.register(DataStorageManager)
>    ```
> 5. Python 是**动态类型语言，并不验证实体是否是特定抽象的类型**。用以下装饰器可在特定方法或构造函数调用时，增加**运行时的类型检查**。

#### 类型检查装饰器 `AcceptTypes`（原文片段）

> [!warning] 排版说明（诚实标注）
> 原文这一段是**带行号的列表**（第 1~43 行），抽取时**缩进信息丢失**，且使用了**弯引号 `’`（U+2019）**而非直引号 `'`。下面按语义**还原缩进**，但**保留原字符 `’`** 以免掩盖原文面貌 —— **直接复制运行会报 `SyntaxError`**，请先把 `’` 替换成 `'`。

```python
#
# Decorator for enforcing types of arguments in method calls
#
class AcceptTypes():
    def __init__(self, *args):
        self._args = args

    def __call__(self, f):
        def wrapped_f(*args):
            for i in range(len(self._args)):
                if self._args[i] == ’primitive’ and type(args[i+1]) in (str, int, float, bool):
                    continue
                if not isinstance(args[i+1], globals()[self._args[i]]):
                    raise TypeError("Wrong type")

            f(*args)
        return wrapped_f

#
# Example of use
#
class DataStorageManager:
    # Annotation for type checking
    @AcceptTypes(’primitive’, ’IStopWordFilter’)
    def __init__(self, path_to_file, word_filter):
        with open(path_to_file) as f:
            self._data = f.read()
        self._stop_word_filter = word_filter
        self.__filter_chars_normalize()
        self.__scan()

    def words(self):
        return [w for w in self._data if not self._stop_word_filter.is_stop_word(w)]
    ...

#
# The main function creates the objects
#
stop_word_manager = StopWordManager()
storage = DataStorageManager(sys.argv[1], stop_word_manager)
word_freq_counter = WordFrequencyManager()
WordFrequencyController(storage, word_freq_counter).run()
```

> [!note] 原文对装饰器的两句解释（逐字要点）
> - **第 4~14 行**是装饰器类；在其装饰的函数**声明**或**调用**时，装饰器的构造函数（`__init__`）和方法（`__call__`）将被自动调用。装饰器通过特定符号 `@` 完成。
> - **第 24 行** `AcceptTypes` 装饰器被置于类 `DataStorageManager` 构造函数定义前面；**第 25 行**初次执行构造函数时，将创建 `AcceptTypes` 类的一个实例并调用该实例的 `__init__` 构造函数；`AcceptTypes` 的 `__call__` 在其被装饰类的 `__init__` **执行前**调用。

> [!warning] 这段装饰器代码有 4 个真实缺陷（复习时重点）
> 1. **`'primitive'` 分支逻辑是反的**：
>    ```python
>    if self._args[i] == 'primitive' and type(args[i+1]) in (str, int, float, bool):
>        continue
>    ```
>    只有"声明为 primitive **且**类型匹配"才跳过；一旦类型**不**匹配，就掉到下一行 `globals()['primitive']` → 抛 **`KeyError: 'primitive'`** 而不是预期的 `TypeError`。正确写法应是先判断 `== 'primitive'`，再用 `not in` 抛错。
> 2. **`globals()[self._args[i]]` 太脆弱**：只能解析**装饰器所在模块的全局名**，传字符串形式的类型名；不支持嵌套类、不支持 `typing` 泛型、不支持 `None`/`Optional`。
> 3. **`wrapped_f` 丢了返回值与签名**：`f(*args)` 的结果**没有 `return`**，装饰 `__init__` 无所谓，装饰普通函数会一律得到 `None`；也没有用 `functools.wraps`，`__name__`/`__doc__` 全丢，也没有 `**kwargs`。
> 4. **`args[i+1]` 硬编码偏移**：靠"`args[0]` 是 `self`"这个约定跳过实例参数，所以**只能装饰方法，不能装饰普通函数**。
>
> 现代 Python 的等价做法：直接用**类型注解 + `typing`**，配合 `mypy`/`pyright` **静态检查**，或运行时用 `pydantic.validate_arguments` / `beartype`。运行时手写类型装饰器基本已被淘汰 —— 但作为**理解装饰器 `__init__` / `__call__` 双阶段**的教学例子，它仍然很好。

> [!info] 装饰器双阶段时序（记这张图）
> ```
> @AcceptTypes('primitive', 'IStopWordFilter')      ← ① 装饰期：AcceptTypes(...) 被构造，__init__ 执行
> def __init__(self, path_to_file, word_filter):    ←    __call__ 收到函数对象 f，返回 wrapped_f
>     ...
>
> storage = DataStorageManager(...)                 ← ② 调用期：真正执行的是 wrapped_f(...)
>                                                      先逐项 isinstance 检查，再 f(*args)（即原 __init__）
> ```
> 关键点：**`__init__` 在"定义类"时执行一次；`__call__` 也在定义时执行一次；`wrapped_f` 在每次构造实例时执行。** 一个 `AcceptTypes` 实例服务一个被装饰函数。

> [!warning] `register()` 的三个反直觉后果
> 1. **注册不校验任何东西**：`IDataStorage.register(SomeClass)` 即使 `SomeClass` 根本没有 `words()` 也照样成功。于是 `isinstance(obj, IDataStorage)` 返回 `True`，但 `obj.words()` 运行时才 `AttributeError`。
> 2. **虚拟子类不继承任何实现**：`DataStorageManager` 不会拿到 `IDataStorage` 里的任何方法（本来也没有）。这与"继承式"抽象基类完全不同。
> 3. **`issubclass` 也被改写**：`issubclass(DataStorageManager, IDataStorage)` → `True`，但 `DataStorageManager.__mro__` 里**没有** `IDataStorage`。这是因为 `ABCMeta.__subclasshook__` 会在 `abc` 内部注册表 `_abc_registry` 里查找。

> [!question] 自测
> 1. 为什么示例里的具体类**不**写成 `class DataStorageManager(IDataStorage)`？（提示：注册式更轻；但代价是失去 `@abstractmethod` 的"漏实现就报错"保护 —— 你自己权衡。）
> 2. 第 13 章的 `DataStorageManager` 把 `split()` 从 `words()` 挪进了 `__init__`，与第 10 章不同。这改变了什么？（提示：`words()` 变成 O(1) 返回实例属性；但 `self._data` 从 `str` 变 `list`，`info()` 那类依赖类型名的代码会变。）
> 3. `WordFrequencyController.__init__` 里直接 `new` 了三个具体类，这**违反**了本章"依赖抽象"的口号吗？（提示：**违反了一半** —— 依赖的是抽象，但**装配**仍然是硬编码的。真正的修复要靠依赖注入 / 工厂，也就是 [[Python编程风格（1）]] 里插件风格做的事。）

> [!warning] 缺失小节
> 原文从 `13.1` 直接到 `13.3`，**未提供 13.2**；`13.3` 第 5 条之后直接给出带行号的代码片段，未再分段。

---

### 第 14 章 好莱坞风格

> [!tip] 章节定位
> 前面所有章节，控制流都是**显式调用**：A 调 B 的方法。好莱坞风格第一次把方向**反过来**——B 去 A 那里**登记一个回调**，A 在合适时机回头调用它。
> 名字来自好莱坞那句行话：*"Don't call us, we'll call you."*（别打电话给我们，我们会打给你。）

#### 完整程序（原码逐字保留）

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The "I'll call you back" Word Frequency Framework
#
class WordFrequencyFramework:
    _load_event_handlers = []
    _dowork_event_handlers = []
    _end_event_handlers = []

    def register_for_load_event(self, handler):
        self._load_event_handlers.append(handler)

    def register_for_dowork_event(self, handler):
        self._dowork_event_handlers.append(handler)

    def register_for_end_event(self, handler):
        self._end_event_handlers.append(handler)
    
    def run(self, path_to_file):
        for h in self._load_event_handlers:
            h(path_to_file)
        for h in self._dowork_event_handlers:
            h()
        for h in self._end_event_handlers:
            h()

#
# The entities of the application
#
class DataStorage:
    """ Models the contents of the file """
    _data = ''
    _stop_word_filter = None
    _word_event_handlers = []

    def __init__(self, wfapp, stop_word_filter):
        self._stop_word_filter = stop_word_filter
        wfapp.register_for_load_event(self.__load)
        wfapp.register_for_dowork_event(self.__produce_words)

    def __load(self, path_to_file):
        with open(path_to_file) as f:
            self._data = f.read()
        pattern = re.compile('[\W_]+')
        self._data = pattern.sub(' ', self._data).lower()

    def __produce_words(self):
        """ Iterates through the list words in storage 
            calling back handlers for words """
        data_str = ''.join(self._data)
        for w in data_str.split():
            if not self._stop_word_filter.is_stop_word(w):
                for h in self._word_event_handlers:
                    h(w)

    def register_for_word_event(self, handler):
        self._word_event_handlers.append(handler)

class StopWordFilter:
    """ Models the stop word filter """
    _stop_words = []
    def __init__(self, wfapp):
        wfapp.register_for_load_event(self.__load)

    def __load(self, ignore):
        with open('../stop_words.txt') as f:
            self._stop_words = f.read().split(',')
        # add single-letter words
        self._stop_words.extend(list(string.ascii_lowercase))

    def is_stop_word(self, word):
        return word in self._stop_words

class WordFrequencyCounter:
    """ Keeps the word frequency data """
    _word_freqs = {}
    def __init__(self, wfapp, data_storage):
        data_storage.register_for_word_event(self.__increment_count)
        wfapp.register_for_end_event(self.__print_freqs)

    def __increment_count(self, word):
        if word in self._word_freqs:
            self._word_freqs[word] += 1
        else:
            self._word_freqs[word] = 1

    def __print_freqs(self):
        word_freqs = sorted(self._word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)
        for (w, c) in word_freqs[0:25]:
            print w, ' - ', c

#
# The main function
#
wfapp = WordFrequencyFramework()
stop_word_filter = StopWordFilter(wfapp)
data_storage = DataStorage(wfapp, stop_word_filter)
word_freq_counter = WordFrequencyCounter(wfapp, data_storage)
wfapp.run(sys.argv[1])
```

> [!note] 框架提供的 3 个注册点 + 1 个执行点

| 方法 | 作用 | 回调签名 | 谁在用 |
|---|---|---|---|
| `register_for_load_event(handler)` | 注册到 **load** 阶段 | `handler(path_to_file)` | `StopWordFilter.__load`、`DataStorage.__load` |
| `register_for_dowork_event(handler)` | 注册到 **dowork** 阶段 | `handler()` | `DataStorage.__produce_words` |
| `register_for_end_event(handler)` | 注册到 **end** 阶段 | `handler()` | `WordFrequencyCounter.__print_freqs` |
| `run(path_to_file)` | 依次触发三个阶段 | — | `main` |

`DataStorage` 自己**又**提供了一个注册点：`register_for_word_event(handler)`，签名是 `handler(word)`，被 `WordFrequencyCounter.__increment_count` 使用。
> 注意这里出现了**两层框架**：`WordFrequencyFramework` 管宏观三阶段，`DataStorage` 管微观"产出一个词"。第 15 章会把这两层合并成**一个公告板**。

> [!info] 完整回调触发时序（复习时默画这张图）
> ```
> wfapp.run(sys.argv[1])
> │
> ├─ load 阶段 ── h(path_to_file) for h in _load_event_handlers
> │    ├─ StopWordFilter.__load(ignore)      ← 读 ../stop_words.txt，补 26 个单字母
> │    └─ DataStorage.__load(path_to_file)   ← 读目标文件，正则清洗 + lower()
> │
> ├─ dowork 阶段 ── h() for h in _dowork_event_handlers
> │    └─ DataStorage.__produce_words()
> │         for w in data_str.split():
> │           if not stop_word_filter.is_stop_word(w):
> │             for h in _word_event_handlers: h(w)
> │                └─ WordFrequencyCounter.__increment_count(w)
> │
> └─ end 阶段 ── h() for h in _end_event_handlers
>      └─ WordFrequencyCounter.__print_freqs()   ← 排序取前 25 打印
> ```

> [!warning] 注册顺序 == 执行顺序 —— 本例的**硬依赖**
> `main` 里四行的顺序不能随便换：
> ```python
> wfapp = WordFrequencyFramework()
> stop_word_filter = StopWordFilter(wfapp)                 # ① 先注册 load（读停用词）
> data_storage = DataStorage(wfapp, stop_word_filter)      # ② 再注册 load（读正文）+ dowork
> word_freq_counter = WordFrequencyCounter(wfapp, data_storage)  # ③ 注册 word + end
> wfapp.run(sys.argv[1])                                   # ④ 最后统一触发
> ```
> 关键约束是 **① 必须在 ② 之前**吗？其实不然：`load` 阶段只是分别读两个文件，**彼此无数据依赖**；真正的顺序约束是 **③ 必须在 ④ 之前**（否则 `end` 阶段没人打印），以及 **`DataStorage` 必须在 `WordFrequencyCounter` 之前创建**（因为 ③ 要调 `data_storage.register_for_word_event`）。
>
> 但**语义上**有个更隐蔽的耦合：`StopWordFilter.__load` 排在 `DataStorage.__load` 之前注册，而 `dowork` 阶段才用到停用词表 —— 所以**即使顺序反了也能跑**。这属于"**碰巧安全**"，不是设计保证。**框架只保证阶段顺序，不保证阶段内顺序的语义正确性**，这一点在第 15 章的匿名发布里会更危险。

> [!warning] 又是类属性共享状态：本章两个真实 bug
> 1. `WordFrequencyFramework._load_event_handlers = []` 等三个列表是**类属性**，`register_for_*` 用的是 `self._load_event_handlers.append(...)` —— **原地修改类属性**。
>    后果：**所有 `WordFrequencyFramework` 实例共享同一批回调**。创建第二个框架实例，会看到第一个注册的全部 handler。
>    修法：`def __init__(self): self._load_event_handlers = []` ...（本章的 `WordFrequencyFramework` **根本没有 `__init__`**，这是原文代码的疏漏）。
> 2. `WordFrequencyCounter._word_freqs = {}` 同理，`__increment_count` 原地改 → 多个 counter 实例共享同一份词频。
> 3. `DataStorage._word_event_handlers = []` 同样是类属性，但本例只有一个 `DataStorage`，所以没暴露。
>
> 这和第 11 章 `WordFrequencyManager._word_freqs = {}` 是**同一个坑的第三次出现**（见第 11 章的专门 callout）。规则很简单：**`list`/`dict`/`set` 这类可变默认值，永远放进 `__init__`。**

> [!note] 私有方法当回调：名称改写（name mangling）不影响传参
> `wfapp.register_for_load_event(self.__load)` 传的是**绑定方法对象**。`self.__load` 在类体内会被改写成 `self._DataStorage__load`，但**属性查找发生在传参那一刻**，传出去的是已经绑定好的方法对象，框架那边只是 `h(path_to_file)` 调用它，完全不知道原名叫什么。
> 所以**双下划线私有方法照样可以当回调** —— 这也是"回调"比"接口"更灵活的地方：不需要公开任何名字。
>
> 注意 `StopWordFilter.__load(self, ignore)` 多了一个 **占位参数 `ignore`**：因为它注册在 `load` 阶段，而 `load` 阶段统一传 `path_to_file`，它不需要这个值，只能用参数名 `ignore` 吃掉。这是**回调签名必须服从框架约定**的直接体现。

> [!info] 与第 10 章的职责迁移对比

| 动作 | 第 10 章（显式调用） | 第 14 章（回调） |
|---|---|---|
| 读停用词 | 控制器构造 `StopWordManager()` 时立即执行 | 注册到 load 阶段，由框架触发 |
| 读正文 | 控制器构造 `DataStorageManager(path)` 时立即执行 | 注册到 load 阶段，由框架触发 |
| 过滤停用词 | 控制器 `run()` 里 `if not is_stop_word(w)` | `DataStorage.__produce_words` 里过滤（**职责从控制器下沉到 DataStorage**） |
| 累加词频 | 控制器调 `increment_count(w)` | `word` 事件回调 |
| 打印 | 控制器 `run()` 末尾 | `end` 阶段回调 |
| `run()` 里还剩什么 | 6 行业务逻辑 | **只剩三行 for 循环** |

> 一句话：**控制器从"做事的人"变成"接线的人"。**

#### 14.1 约束

> [!abstract] 风格约束（4 条）
> 1. **分解方式**：利用不同形式的抽象（对象、模块等），将较大问题分解成若干实体。
> 2. **不可直接调用**：这些实体**不能被直接调用**。
> 3. **注册接口**：这些实体为其他实体提供接口，使其他函数能**注册回调**。
> 4. **情境触发**：在计算的**特定情境**中，这些实体调用其他**已注册过回调**的实体。

#### 14.3 注解

> [!abstract] 七条注解
> 1. 该风格体现了**控制反转**：一般情况下实体 `e1` 调用实体 `e2` 的方法获取信息；在该风格中，实体 `e1` 在实体 `e2` 中**注册回调函数**，实体 `e2` **稍后再调用**该函数。
> 2. `WordFrequencyFramework` 提供 **3 个注册回调方法**和 **1 个执行的方法**。应用被分解为 **3 个步骤**：`load`、`dowork`、`end`。其他实体分别用以下方法为这 3 个步骤注册回调：
>    ```
>    register_for_word_event
>    register_for_dowork_event
>    register_for_end_event
>    ```
> 3. 注册的回调函数在适当的时候在 `run` 过程中被**调用**。
> 4. `DataStorage` 提供一个能被其他实体注册的事件 `word`，其他实体通过 `register_for_word_event` 方法进行注册。
> 5. `WordFrequencyFramework` 的 `run` 方法**依次**调用三个步骤（`load`、`dowork`、`end`）中**所有注册过的函数**。
> 6. 好莱坞风格**不会在程序中显式调用函数**（即函数调用，关系由函数命名构成），而是**显式反转关系**，使调用者可**同时触发多个行为**。
> 7. 该风格是一种能在框架中触发**任意应用代码行为**的强大机制 —— **控制反转**。

> [!warning] 原文笔误两处（如实标注）
> - 14.3 第 3 条"在 `run` 过程中被**代用**"，应为"**调用**"。
> - 14.3 第 2 条列出的三个注册方法里，第一个写作 `register_for_word_event`，但 `WordFrequencyFramework` 上**实际存在的**是 `register_for_load_event`；`register_for_word_event` 属于 `DataStorage`。按代码，三阶段对应的应是 `register_for_load_event` / `register_for_dowork_event` / `register_for_end_event`。**疑似原文笔误**，此处以代码为准并标注。

> [!note] 第 6 条怎么读：关系从"命名"变成"登记"
> 显式调用时，"谁调谁"写在**源码文本**里 —— 看见 `self._storage_manager.words()` 就知道控制器调了它。
> 控制反转后，这层关系搬到了**运行时的一个 list** 里（`_load_event_handlers`）。
> 收益是：**一次触发可以同时唤起 N 个互不知情的行为**（`for h in handlers: h()`）；代价是：**光看源码已经看不出执行顺序了**，必须同时看注册顺序和框架的三阶段定义。
> 这就是"**可读性换可扩展性**"的经典交易。

#### 14.4 系统设计中应用

> [!abstract] 事件驱动
> **控制反转**有利于**事件发生时**不同网络节点间的回调，而**不用不停进行轮询**。基于此概念，**事件驱动框架**诞生。

> [!note] 轮询 vs 回调：为什么 IoC 在网络里更划算
>
> | 维度 | 轮询（pull） | 回调 / 事件（push） |
> |---|---|---|
> | 空转成本 | 无事件时也在问，浪费 CPU 与带宽 | 无事件时零开销 |
> | 延迟 | 取决于轮询间隔 $T$，平均等待 $\approx T/2$ | 事件到达即触发 |
> | 耦合 | 客户端要知道"问谁、问什么" | 客户端只提供"我关心什么" |
> | 实现 | 定时器循环 | 注册 + 分发 |
>
> 用一句话概括：**轮询是"我不断问你好了没"，回调是"好了你叫我"**。这在 I/O 多路复用（`select`/`epoll`）、GUI 事件循环、Node.js 里都是同一套思想，与 **并发** 一章的 **Actor模型** 也是同构的。

> [!question] 自测
> 1. 本章的 `WordFrequencyFramework` 没有 `__init__`，会导致什么？（见上文类属性 callout。）
> 2. 若想让 `end` 阶段同时做"打印"和"写文件"，要改几行？（答案：**零行框架代码**，只要再 `register_for_end_event` 一次 —— 这就是可扩展性的体现。）
> 3. `DataStorage.__produce_words` 里自己过滤了停用词，这意味着 `StopWordFilter` 与 `DataStorage` 之间是什么关系？（提示：仍是**直接调用** `self._stop_word_filter.is_stop_word(w)` —— 好莱坞风格**没有消灭所有直接调用**，只消灭了"框架调应用"这一层。第 15 章才会把这一层也消灭掉。）

> [!warning] 缺失小节
> 原文从 `14.1` 直接到 `14.3`，**未提供 14.2**。

---

### 第 15 章 公告板风格

> [!tip] 章节定位
> 第 15 章是好莱坞风格的**逻辑终结点**。第 14 章还要"到框架里去注册"，第 15 章连"框架"这个概念也稀释掉了：只剩一块**公告板**（`EventManager`），**两个通用操作**（`subscribe` / `publish`），**零应用语义**。
> 实体之间**完全互不知情** —— 这是耦合的最低点，也是调试难度的顶点。

#### 完整程序（原码逐字保留）

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The event management substrate
#
class EventManager:
    def __init__(self):
        self._subscriptions = {}

    def subscribe(self, event_type, handler):
        if event_type in self._subscriptions:
            self._subscriptions[event_type].append(handler)
        else:
            self._subscriptions[event_type] = [handler]

    def publish(self, event):
        event_type = event[0]
        if event_type in self._subscriptions:
            for h in self._subscriptions[event_type]:
                h(event)

#
# The application entities
#
class DataStorage:
    """ Models the contents of the file """
    def __init__(self, event_manager):
        self._event_manager = event_manager
        self._event_manager.subscribe('load', self.load)
        self._event_manager.subscribe('start', self.produce_words)

    def load(self, event):
        path_to_file = event[1]
        with open(path_to_file) as f:
            self._data = f.read()
        pattern = re.compile('[\W_]+')
        self._data = pattern.sub(' ', self._data).lower()

    def produce_words(self, event):
        data_str = ''.join(self._data)
        for w in data_str.split():
            self._event_manager.publish(('word', w))
        self._event_manager.publish(('eof', None))

class StopWordFilter:
    """ Models the stop word filter """
    def __init__(self, event_manager):
        self._stop_words = []
        self._event_manager = event_manager
        self._event_manager.subscribe('load', self.load)
        self._event_manager.subscribe('word', self.is_stop_word)

    def load(self, event):
        with open('../stop_words.txt') as f:
            self._stop_words = f.read().split(',')
        self._stop_words.extend(list(string.ascii_lowercase))

    def is_stop_word(self, event):
        word = event[1]
        if word not in self._stop_words:
            self._event_manager.publish(('valid_word', word))

class WordFrequencyCounter:
    """ Keeps the word frequency data """
    def __init__(self, event_manager):
        self._word_freqs = {}
        self._event_manager = event_manager
        self._event_manager.subscribe('valid_word', self.increment_count)
        self._event_manager.subscribe('print', self.print_freqs)

    def increment_count(self, event):
        word = event[1]
        if word in self._word_freqs:
            self._word_freqs[word] += 1
        else:
            self._word_freqs[word] = 1

    def print_freqs(self, event):
        word_freqs = sorted(self._word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)
        for (w, c) in word_freqs[0:25]:
            print w, ' - ', c

class WordFrequencyApplication:
    def __init__(self, event_manager):
        self._event_manager = event_manager
        self._event_manager.subscribe('run', self.run)
        self._event_manager.subscribe('eof', self.stop)

    def run(self, event):
        path_to_file = event[1]
        self._event_manager.publish(('load', path_to_file))
        self._event_manager.publish(('start', None))

    def stop(self, event):
        self._event_manager.publish(('print', None))

#
# The main function
#
em = EventManager()
DataStorage(em), StopWordFilter(em), WordFrequencyCounter(em)
WordFrequencyApplication(em)
em.publish(('run', sys.argv[1]))
```

> [!info] 公告板只有两个方法 —— 全部的通用性都在这 8 行里
> ```python
> class EventManager:
>     def __init__(self):        self._subscriptions = {}          # {event_type: [handler, ...]}
>     def subscribe(self, event_type, handler): ...                 # 登记"我关心 event_type"
>     def publish(self, event):                                      # 广播"发生了 event"
> ```
> - `subscribe(event_type, handler)`：以 `event_type` 为键，把 `handler` **追加**进订阅字典（用 `if ... in ...` 处理首次出现的键）。
> - `publish(event)`：取 `event[0]` 作为类型，查表，**对表里每个 handler 调用 `h(event)`**（注意：传的是**整个 event**，不是解包后的参数）。
> - **没有 `unsubscribe`、没有 `event` 类、没有优先级、没有异步、没有错误处理** —— 极简到只剩骨架，这正是"公告板"的抽象层级。

> [!note] 事件的数据结构：以 tuple 承载，"第 0 位是类型"
> 本章事件统一是 **tuple**：`('load', path_to_file)`、`('start', None)`、`('word', w)`、`('eof', None)`、`('valid_word', word)`、`('print', None)`、`('run', sys.argv[1])`。
> 与第 11 章消息风格对比：**形状几乎一样**（第 0 位是标签，其余是载荷），区别只有两点：
> 1. 第 11 章用 `list`，这里用 `tuple`（**不可变**，更接近"值消息"）；
> 2. 第 11 章是**点对点**（我知道发给谁），这里是**广播**（我不知道谁会收到）。

> [!info] 订阅矩阵（本章最该背的一张表）

| 事件类型 | 载荷 | 发布者 | 订阅者（处理器） |
|---|---|---|---|
| `run` | `path_to_file` | `main`（`em.publish(('run', sys.argv[1]))`） | `WordFrequencyApplication.run` |
| `load` | `path_to_file` | `WordFrequencyApplication.run` | `DataStorage.load`、`StopWordFilter.load` |
| `start` | `None` | `WordFrequencyApplication.run` | `DataStorage.produce_words` |
| `word` | `w` | `DataStorage.produce_words` | `StopWordFilter.is_stop_word` |
| `valid_word` | `word` | `StopWordFilter.is_stop_word` | `WordFrequencyCounter.increment_count` |
| `eof` | `None` | `DataStorage.produce_words` | `WordFrequencyApplication.stop` |
| `print` | `None` | `WordFrequencyApplication.stop` | `WordFrequencyCounter.print_freqs` |

> [!note] 完整事件链（一颗 `run` 事件引发的雪崩）
> ```
> main: publish(('run', sys.argv[1]))
>   └→ WordFrequencyApplication.run(event)
>        ├→ publish(('load', path))
>        │    ├→ DataStorage.load(event)          # 读正文、清洗、lower
>        │    └→ StopWordFilter.load(event)       # 读停用词表 + 26 个单字母
>        └→ publish(('start', None))
>             └→ DataStorage.produce_words(event)
>                  ├→ 对每个 w: publish(('word', w))
>                  │    └→ StopWordFilter.is_stop_word(event)
>                  │         若非停用词 → publish(('valid_word', w))
>                  │             └→ WordFrequencyCounter.increment_count(event)
>                  └→ 词出完后 publish(('eof', None))
>                       └→ WordFrequencyApplication.stop(event)
>                            └→ publish(('print', None))
>                                 └→ WordFrequencyCounter.print_freqs(event)   # 排序取前 25
> ```
> 注意这条链是**递归的**：`publish` 内部调用 handler，handler 又 `publish`。所以**事件是深度优先、同步、单线程**处理的。

> [!warning] `publish` 是同步递归的 —— 三个真实风险
> 1. **栈深度**：上面这条链对每个词都要 `publish(('word', w)) → is_stop_word → publish(('valid_word', w)) → increment_count`，**嵌套 3 层**。文档很大时不是栈深度问题（每层会返回），但**调用开销**是真实的三倍于直接调用。
> 2. **重入 / 事件风暴**：若某个 handler 在处理 `A` 时又 `publish(A)`，会无限递归 → `RecursionError`。公告板本身**不做任何环路检测**。
> 3. **一个慢 handler 拖垮全局**：`for h in self._subscriptions[event_type]: h(event)` 是**串行**的，且没有任何异常隔离 —— **任一 handler 抛异常，后续订阅者就收不到事件了**。

> [!warning] 本例最精彩的一处细节：靠"被订阅"维持对象存活
> ```python
> em = EventManager()
> DataStorage(em), StopWordFilter(em), WordFrequencyCounter(em)   # ← 返回值被丢进一个临时 tuple
> WordFrequencyApplication(em)
> em.publish(('run', sys.argv[1]))
> ```
> 这些实例**没有任何变量引用它们**（`DataStorage(em)` 的结果甚至只是 tuple 的一个元素，语句结束 tuple 就该被回收）。它们之所以活着，是因为**它们的绑定方法被存进了 `em._subscriptions`** —— 绑定方法持有 `self` 的强引用，于是 `EventManager` **间接持有**了所有实体。
> 反过来说：**一个从不订阅任何事件的实体，在这里会被立刻垃圾回收**。这不是 bug，而是公告板风格的必然推论：**实体的存在意义就是它的订阅关系**。
> 顺带一提，`DataStorage(em), StopWordFilter(em), WordFrequencyCounter(em)` 用逗号表达式一次性构造三个对象只是为了**缩短代码**（类似第 12 章"高尔夫"味道的写法），可读性上不如写成三行。

> [!note] 与第 14 章的差别：从"注册到框架"到"订阅到匿名板"
>
> | 维度 | 第 14 章 好莱坞风格 | 第 15 章 公告板风格 |
> |---|---|---|
> | 中介 | `WordFrequencyFramework` + `DataStorage`（**两级**，都带应用语义） | `EventManager`（**一级**，零应用语义） |
> | 操作 | `register_for_load_event` 等 **4 个语义化方法** | `subscribe` / `publish` **2 个通用方法** |
> | 事件名 | 隐式在方法名里（`load`/`dowork`/`end`） | 显式字符串（`load`/`start`/`word`/`eof`/`valid_word`/`print`/`run`） |
> | 回调签名 | 因阶段而异（`h(path)` / `h()` / `h(word)`） | **统一 `h(event)`** |
> | 阶段顺序 | 框架写死三阶段 | **完全没有阶段概念**，顺序由事件链自己产生 |
> | 是否知道谁收 | 注册方知道注册到哪个框架 | **订阅匿名**，发布方不知道谁在处理 |
>
> 关键结论：**第 14 章的"框架"被拆成了"公告板 + 一个普通的订阅者 `WordFrequencyApplication`"**。连"应用的启动流程"本身都降级成了一个订阅 `run` 事件的普通组件。

#### 15.1 约束

> [!abstract] 风格约束（4 条）
> 1. **分解方式**：利用不同形式的抽象（对象、模块等），将较大的问题分解成若干个实体。
> 2. **不可直接调用**：实体**不能被直接调用**。
> 3. **公告板**：有一个用于**发布和订阅事件**的基础结构，即**公告板**。
> 4. **单向依赖**：实体在公告板**发布事件订阅**，并在公告板**发布事件**；公告板执行**所有事件管理和分配工作**。

#### 15.3 注解

> [!abstract] 四条注解
> 1. 该风格是**好莱坞风格的逻辑终结点**。该风格中，部件之间**不能直接相互调用**。此外，通过**移除所有与应用相关的语义**加上仅使用**两个通用操作**（发布事件和订阅一个事件类型），联结所有实体的公告板变得**更加通用**。
> 2. 实现公告板概念的通用类 `EventManager`，封装了一个**订阅字典**，通过以下两种方法工作：
>    - **① `subscribe`**：获取一个**事件类型**和一个**处理器**，以该事件类型为键，将该处理器增加到订阅字典中。
>    - **② `publish`**：获取一个**事件**，该事件可能是一个**复杂数据结构**；该数据结构**开端包含事件类型**，然后调用所有注册为该事件类型的处理器。
> 3. 事件可能包含**更复杂的数据结构**，这些事件结构支持**更精确的事件过滤**。例如，组件可订阅不同的**事件类型以及内容组合**，而不仅仅像例子一样简单订阅事件类型。
> 4. 该风格也是**控制反转**的：系统中某些组件生成的事件可能会影响系统中的其他组件。**订阅是匿名的** —— 生成某个事件的组件并不知道每个处理该事件的组件；**该风格可能会使系统的错误行为难以追踪**。

> [!warning] 全章最重要的一句："错误行为难以追踪"
> 原文自己承认的代价。把三章的可追踪性排个序：
>
> | 章节 | 追踪"谁会响应这个动作"需要看什么 | 难度 |
> |---|---|---|
> | 第 10 章 | 一行 `self._x.y()` | ★☆☆ 源码里直接可见 |
> | 第 14 章 | 谁注册了哪个阶段 + 阶段内注册顺序 | ★★☆ 需查 2 处 |
> | 第 15 章 | 全表扫描 `_subscriptions`，还要沿事件链递归 | ★★★ 需查 N 处，且顺序是运行时决定的 |
>
> 实践中的缓解手段（原文未提，属于常识补充）：**集中登记所有事件类型名**（常量/枚举）、**日志打印 `publish` 的事件类型**、**给事件加上 correlation id 以串联同一次触发**。否则"某个词频莫名少了一个"这类问题会非常难查。

> [!note] 第 3 条"事件过滤"能走多远
> 示例的匹配规则只有一行：`event_type = event[0]` —— **只按类型匹配**。
> 第 3 条指出可以做得更精细：**按"类型 + 内容组合"订阅**（content-based routing）。例如：
> - 只订阅 `('word', w)` 中 `len(w) > 3` 的词；
> - 只订阅来自某个文件的 `load` 事件；
> - 用谓词函数做过滤：`subscribe('word', handler, where=lambda e: len(e[1]) > 3)`。
>
> 这正是企业级消息中间件（如基于 **AMQP topic exchange**、**Kafka** 的 consumer group）的核心能力。但**每增强一分过滤能力，就往公告板里塞回一分应用语义** —— 与第 1 条"移除所有与应用相关的语义"是**张力关系**，需要权衡。

#### 15.4 系统设计中应用

> [!abstract] 发布—订阅架构
> 该风格最适用于**分布式系统的发布**，即**发布—订阅结构**。原因是其**良好的可扩展性**以及对**未知系统**的支持（如增加或移除组件、分发新的事件类型等）。

> [!note] 为什么 pub/sub 天生适合"未知系统"
> 三个可增量变更的维度，都不需要改动已有组件：
> 1. **增加组件** → 新组件自己 `subscribe`，其余代码零改动。
> 2. **移除组件** → 组件不再订阅（需要 `unsubscribe` 或让对象被回收），发布方毫不知情。
> 3. **新增事件类型** → 只是多了一个字符串键，旧组件不受影响。
>
> 这就是第 11 章"消息 vs RPC"结论的加强版：**消息风格解耦了"调用"，pub/sub 还解耦了"知道对方存在"**。代价统一是：**可观测性下降**。

> [!question] 自测
> 1. 为什么 `StopWordFilter.is_stop_word` 只在**非停用词**时 publish `valid_word`，而不是发布 `stop_word` 让下游忽略？（提示：这是"**只广播有效事实**"的设计；若改成广播 `stop_word`，下游要么不订阅，要么要做反向判断。）
> 2. 若 `DataStorage.produce_words` 发布 `word` 事件时**没有任何订阅者**，会发生什么？（提示：`if event_type in self._subscriptions` 为假 → **静默丢弃**。这是本章最危险的特性之一：拼错事件类型名不会报错。）
> 3. 本章和第 14 章都用了 `'eof'` / `end` 来触发打印。为什么打印不能放在 `produce_words` 的末尾直接做？（提示：那样就把"输出"这一职责焊死进 `DataStorage` 了；用事件把它解耦出来，才能换成写文件、发网络请求等。）
> 4. `print_freqs(self, event)` 完全忽略 `event`。这浪费吗？（提示：不浪费 —— **统一签名 `h(event)` 是公告板能做到"通用"的前提**，所有 handler 必须可互换地被调用。）

> [!warning] 缺失小节与代码备注
> - 原文从 `15.1` 直接到 `15.3`，**未提供 15.2**。
> - 本章同样使用 Python 2 的 `print w, ' - ', c` 与 `iteritems()`，Python 3 需分别改为 `print(w, ' - ', c)` 与 `.items()`。
> - `re.compile('[\W_]+')` 建议使用 raw 字符串 `r'[\W_]+'`。
> - 原文 15.1 第 4 条"实体在公告板发布**事件订阅**"表述略拗口，实际含义为"实体**向**公告板**订阅**事件，并**向**公告板**发布**事件"。

---

## 六章横向对比（本册总复习表）

> [!abstract] 一张表背下整个第四部分
> 同一个词频问题（读文件 → 去停用词 → 统计 → 打印前 25），六种交互结构：

| 维度 | 第10章 对象 | 第11章 消息 | 第12章 闭域 | 第13章 抽象对象 | 第14章 好莱坞 | 第15章 公告板 |
|---|---|---|---|---|---|---|
| 对象形态 | `class` 实例 | `class` 实例 | **字典** | 抽象基类 + 具体类 | `class` 实例 | `class` 实例 |
| 公开接口 | 多个方法 | **唯一 `dispatch`** | 字典的"方法键" | 多个方法 | 注册方法 + 回调 | `subscribe`/`publish` |
| 自我引用 | `self` | `self` | **第三人称全局名** | `self` | `self` | `self` |
| 交互方式 | 直接调方法 | 发消息给**指定对象** | 取键调用 | 直接调方法 | **回调**（先注册） | **匿名广播** |
| 是否知道对方 | 知道 | 知道 | 知道 | 知道（抽象） | **框架知道，组件不知道谁还注册了** | **互不知情** |
| 控制流 | 显式集中 | 显式集中 | 显式集中 | 显式集中 | **反转（IoC）** | **反转 + 递归** |
| 依赖 | 具体类 | 具体类 | 具体字典 | **抽象行为** | 框架接口 | 事件类型字符串 |
| 扩展成本 | 改类 | 加分支 | **加键** | 加具体类 + 注册 | **加一次注册** | **加一次订阅** |
| 可读性 | 高 | 中 | 中 | 高 | 低 | **最低** |
| 典型应用 | 常规 OOP | 分布式消息 | 原型式 OOP / JS | 插件、可替换实现 | 框架、事件循环 | pub/sub、MQ |

> [!note] 三条演进主线（合上书要能自己推出来）
> 1. **封装手段的演进**：`_` 私有约定（10） → 单入口 `dispatch`（11） → 字典 + 约定（12） → 抽象方法（13） → 双下划线私有回调（14） → 完全靠事件名约定（15）。
> 2. **依赖目标的演进**：具体对象（10/11/12） → **抽象行为**（13） → **时序阶段**（14） → **事件类型名**（15）。
> 3. **控制权的演进**：调用方持有（10/11/12/13） → **框架持有**（14） → **无人持有，只有公告板**（15）。

> [!warning] 六章共有的三个"反复出现"的坑
> 1. **可变类属性当实例状态**：第 11 章 `_word_freqs = {}`、第 14 章 `_load_event_handlers = []` / `_word_freqs = {}` / `_word_event_handlers = []`。凡是 `list`/`dict`/`set`，一律放进 `__init__`。
> 2. **Python 2 语法**：`print` 语句、`iteritems()`、`__metaclass__`。第 13 章的 `__metaclass__` 在 Py3 下**静默失效**，是最危险的一个。
> 3. **非 raw 正则** `re.compile('[\W_]+')`：六章全部如此，Py3.12+ 会 `SyntaxWarning`。应写 `r'[\W_]+'`。

> [!info] 词频流水线在各章的落点（定位"同一段逻辑去哪了"）

| 逻辑步骤 | 第10章 | 第11章 | 第12章 | 第13章 | 第14章 | 第15章 |
|---|---|---|---|---|---|---|
| 读正文 | `DataStorageManager.__init__` | `_init` | `extract_words` | `DataStorageManager.__init__` | `DataStorage.__load` | `DataStorage.load` |
| 读停用词 | `StopWordManager.__init__` | `_init` | `load_stop_words` | `StopWordManager.__init__` | `StopWordFilter.__load` | `StopWordFilter.load` |
| 分词 | `words()` 里 `split()` | `_words()` | `extract_words` 内 | `__init__` 里 `split()` | `__produce_words` | `produce_words` |
| 过滤停用词 | 控制器 `run()` | 控制器 `_run()` | 主流程 `for` | 控制器 `run()` | **`DataStorage.__produce_words`** | **`StopWordFilter.is_stop_word`**（靠 `valid_word` 事件） |
| 累加 | `increment_count` | `dispatch(['increment_count'...])` | `word_freqs_obj['increment_count']` | `increment_count` | `__increment_count`（word 回调） | `increment_count`（`valid_word` 订阅） |
| 排序取前 25 | `sorted()` | `dispatch(['sorted'])` | `word_freqs_obj['sorted']` | `sorted()` | `__print_freqs` | `print_freqs`（`print` 订阅） |
| **调度者** | `WordFrequencyController.run` | `WordFrequencyController._run` | **模块顶层主流程** | `WordFrequencyController.run` | `WordFrequencyFramework.run` | **无**（`run` 事件 + `WordFrequencyApplication`） |

> [!question] 终章自测
> 1. 六章里，**哪几章保留了显式的"控制器"对象**？（答案：10、11、13；第 12 章是模块主流程，第 14 章调度权归框架，第 15 章调度权归事件链本身。）
> 2. 从 10 到 15，**"读停用词"这一步的位置变过吗**？（答案：没有 —— 它始终在某个实体的"初始化"里，只是触发时机从构造时变成了 `load` 阶段/事件。这说明**数据加载这类副作用不会因为风格变化而消失，只会被重新安置**。）
> 3. 如果你要为一个"需要热插拔新处理步骤"的系统选风格，选哪一章？（答案：第 15 章；代价是调试困难，需补日志与事件名集中管理。）

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 对象风格的 4 条约束是什么？哪一条直接支撑"可替换"？
> 2. 为什么说"**类不是 OOP 的核心**"？给出书里的两个论据。
> 3. 第 10 章四个类的主数据结构分别是什么类型？`WordFrequencyController` 为什么没有主数据结构？
> 4. `info()` 方法是怎么拼出自我介绍的？`super(...)` 在这里起了什么作用？
> 5. 消息风格与对象风格在"程序划分"上有什么异同？
> 6. `dispatch` 的三段式结构是什么？消息的结构是什么？
> 7. `"Message not understood"` 出自哪门语言？它给了接收方哪三种选择？
> 8. 第 11 章里哪个属性因为"原地修改类属性"而踩坑？怎么修？
> 9. 为什么消息风格比 RPC 更适合分布式系统？列出至少三个维度。
> 10. 闭域风格的 3 条约束？"闭合"闭的是什么？
> 11. 为什么 `extract_words` / `load_stop_words` 不能写成 lambda？`increment_count` 呢？
> 12. "第三人称指代自身"是什么意思？它导致 `copy()` 出什么问题？
> 13. 闭域风格的原型式 OOP 与 JavaScript 的对应关系？
> 14. 闭域风格为什么**没有访问控制**？
> 15. 抽象对象风格的 4 条约束？"绑定机制不定"有哪两条路？
> 16. `abc.ABCMeta` + `@abstractmethod` 在 Python 2 与 Python 3 下分别怎么写？Py3 写错会怎样？
> 17. `register()` 注册的"虚拟子类"与继承的子类有哪三点不同？
> 18. `register()` 会校验实现类是否真的实现了抽象方法吗？不会的话后果是什么？
> 19. `AcceptTypes` 装饰器的两个执行阶段分别是什么？`__init__` 和 `__call__` 各在什么时候被调用？
> 20. `AcceptTypes` 代码里 `'primitive'` 分支的逻辑缺陷是什么？会抛什么异常？
> 21. 好莱坞风格的 4 条约束？"控制反转"在本章的具体表现是什么？
> 22. `WordFrequencyFramework` 提供的 3 个注册点和 1 个执行点分别是什么？三阶段叫什么？
> 23. 画出第 14 章从 `wfapp.run(path)` 到打印的完整回调时序。
> 24. 为什么 `StopWordFilter.__load(self, ignore)` 要写一个 `ignore` 参数？
> 25. 双下划线私有方法为什么能当回调传给别的类？
> 26. 第 14 章有哪几个类属性是可变对象？会带来什么后果？
> 27. 好莱坞风格相比第 10 章，控制器 `run()` 里剩下的代码变成什么了？
> 28. 为什么 IoC 在网络/事件场景里优于轮询？
> 29. 公告板风格的 4 条约束？它凭什么是好莱坞风格的"逻辑终结点"？
> 30. `EventManager` 只有两个方法，分别做什么？订阅字典的结构是什么？
> 31. 第 15 章有哪 7 种事件类型？各自的发布者和订阅者是谁？
> 32. 画出从 `publish(('run', path))` 到 `print_freqs` 的完整事件链。
> 33. `publish` 是同步递归的，这带来哪三个风险？
> 34. 为什么示例里没有任何变量持有实体，实体却不会被垃圾回收？
> 35. 如果发布了一个**没有任何订阅者**的事件，会发生什么？
> 36. 为什么所有 handler 的签名都必须是 `h(event)`，即使不用 `event`？
> 37. 第 14 章与第 15 章在"中介、操作、签名、阶段"四个维度上有什么差别？
> 38. 原文自承 pub/sub 的代价是什么？实践中怎么缓解？
> 39. "事件过滤"能做到什么程度？增强过滤与"移除应用语义"之间是什么关系？
> 40. 六章共有的三个反复出现的坑是什么？

> [!tip] 记忆锚点一：六章一句话
> **对象**（多方法）→ **消息**（单 dispatch）→ **闭域**（字典无 self）→ **抽象对象**（依赖行为）→ **好莱坞**（注册回调）→ **公告板**（匿名 pub/sub）。
> 记住动词：**调 → 发 → 取 → 依 → 注 → 播**。

> [!tip] 记忆锚点二：耦合下山图
> ```
> 耦合 高 ┤ 第10章 对象风格      直接调方法，知道对方类型
>        │ 第11章 消息风格      点对点发消息，仍知道对方
>        │ 第12章 闭域风格      字典取键，仍知道对方
>        │ 第13章 抽象对象风格  依赖抽象，不知道具体类型
>        │ 第14章 好莱坞风格    注册到框架，不知道还有谁注册
>        └ 第15章 公告板风格    匿名发布，互相完全不知道
> 可读性 高 ←──────────────────────────────→ 低
> 可扩展 低 ←──────────────────────────────→ 高
> ```

> [!tip] 记忆锚点三：三份数据始终不变
> 六章里永远是这三份数据：`_data`（正文，str→list）、`_stop_words`（停用词，list）、`_word_freqs`（词频，dict）。
> 复习时先定位**这一章把这三份数据放在哪、谁读写**，再定位**调度权在谁手里**，全章结构就清楚了。

> [!tip] 记忆锚点四：Python 2 → 3 迁移清单（本册适用）
> | Python 2 | Python 3 |
> |---|---|
> | `print w, ' - ', c` | `print(w, ' - ', c)` |
> | `d.iteritems()` | `d.items()` |
> | `__metaclass__ = abc.ABCMeta` | `class C(metaclass=abc.ABCMeta)` 或 `class C(abc.ABC)` |
> | `re.compile('[\W_]+')` | `re.compile(r'[\W_]+')` |
> | `super(C, self).m()` | `super().m()` |

## 相关笔记

- [[Python编程风格（1）]]
- [[Python]]
- **编程范式**
- **面向对象编程**
- **抽象基类**
- **装饰器**
- **lambda表达式**
- **闭包**
- **控制反转**
- **回调**
- **发布订阅**
- **事件驱动架构**
- **消息传递**
- **鸭子类型**
- [[设计模式]]
- **软件架构**
- **并发**
- **Actor模型**
- [[MapReduce]]

