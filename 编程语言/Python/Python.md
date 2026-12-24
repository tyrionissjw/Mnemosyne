---
title: Python
source: "03be549285980872.txt; 01d737c313e3ca27.txt; d7038ec60eb6e0b4.txt; 0ea04dd393a63826.txt; dc7e2cdc6dc57815.txt; 66f15909e3235dd0.txt; 5b36963d702e9ec7.txt; cc819788a8221c6f.txt; 60849c6d9bdc169c.txt; d57ba4645df942ec.txt; b95fa18371bd606b.txt; c8450e994a93d59a.txt; c6d8c2f77526090a.txt; 50d75ccabb15b4f8.txt; 6281c633fb299fff.txt; ce198ec2c19f9f57.txt; 4d21920f678292e1.txt; 604dbb40a32cf9ad.txt; 9cb42ed3a3b21c9d.txt; 74622017f7be34ba.txt; 4034ba11384b9750.txt; 0fcc8f7cf9a4ee25.txt; 95089ae3c03290a4.txt; 4acac1dbccd2938b.txt; e1736159dbfcc877.txt"
author: ""
tags:
  - 编程语言/Python
  - Python/基础
  - Python/核心编程
  - Python/标准库
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 68886
---

# Python

> [!abstract] 来源 A：《Python 基础教程》风格
> 以交互式学习路径展开：基础语法 → 列表/元组、字符串、字典 → 控制流与抽象 → 类、异常、**魔法方法**、**迭代器** → 标准库、文件、数据库、网络与线程。强调“会写、会查、会组合”。

> [!abstract] 来源 B：《Python 核心编程》风格
> 以语言运行机制与工程组织展开：Python 起步、数据类型、控制语句、函数 → 错误与异常、复杂程序组织 → **生成器**、**装饰器**、进阶机制、文件与网络。强调对象模型、命名空间、模块与系统接口。

## 目录概览

### 来源 A：《Python 基础教程》

收录第 1～11、13～15 章，共 14 个成员；第 12 章未纳入源文件。

### 来源 B：《Python 核心编程》

收录第 2～11、14 章，共 11 个成员；第 1、12、13 章未纳入源文件。

> [!warning] 未纳入源文件
> 来源 A：第 12 章。来源 B：第 1、12、13 章。任务未提供这些语料，本文不推测章节标题与内容。

## 来源 A：《Python 基础教程》

### 第1章 基础知识（来源 A）

> [!abstract] 本章主线
> 以 Python 2 交互式环境介绍表达式、变量、函数、模块和字符串。代码按原文保留，凡 Python 3 已改变的语义均显式标注。

> [!warning] 未纳入源文件
> 本成员从 1.2 开始，未提供 1.1、1.3；1.10 之后直接出现 1.10.3，未提供 1.10.1、1.10.2。

#### 1.2 交互式解释器

交互提示符 `>>>` 后输入表达式；Python 通常不以分号结束语句。

```python
>>> print "Hello, World"
Hello, World
```

> [!warning] 版本说明
> 这是 Python 2 的 `print` 语句；Python 3 应调用 `print("Hello, World")`。

#### 1.4 数字和表达式

原文 Python 2 中，两个整数用 `/` 得整数除法；任一操作数为浮点数，或导入未来除法语义，才得到真除法。`//` 表示向下整除，`**` 的优先级高于一元负号。

```python
>>> 1/2
0
>>> 1.0/2
0.5
>>> from __future__ import division
>>> 1/2
0.5
>>> 1//2
0
>>> 2**3
8
>>> -3**2
-9
```

> [!warning] Python 3 对照
> Python 3 中 `/` 默认真除法，`1 / 2 == 0.5`；`//` 才是向下取整除法。`-3**2` 仍解析为 `-(3**2)`。

##### 1.4.1 长整形数

```python
>>> 1000000000000000
1000000000000000L
```

原文说明 Python 2 会把超出 `-2147483648～2147483647` 的普通整数自动转成长整数，也可加 `L`。

> [!warning] 版本说明
> Python 3 已统一 `int` 与 `long`，没有 `L` 后缀语法，也不应把上述 32 位边界当作现代 `int` 上限。

##### 1.4.2 十六进制和八进制

```python
>>> 0xAF
175
>>> 010
8
```

> [!warning] Python 3 对照
> 十六进制仍用 `0xAF`；八进制应写 `0o10`，前导零形式 `010` 在 Python 3 中非法。

#### 1.5 变量

变量名可含字母、数字和下划线，但不能以数字开头；赋值将名称绑定到对象。

```python
>>> x=3
>>> x*2
6
```

> [!note] 核心概念
> Python 变量不是固定类型的盒子，而是指向对象的名称；类型属于对象。

#### 1.6 语句

表达式产生值，如 `2 * 2`；语句执行动作，如赋值改变名称绑定，`print` 改变输出。Python 中很多语法单元也会产生对象，但“求值”与“控制/副作用”仍是实用区分。

> [!warning] 原文笔误
> “print xx语句”“改变了事务”应分别理解为“print 是语句”“改变了事物/状态”。

#### 1.7 获取用户输入

```python
>>> input()
42 // 用户输入的
42
>>> x=input("Please input: ")
Please input: 42
```

> [!warning] 安全与版本
> Python 2 的 `input()` 会把输入当 Python 表达式求值，不可用于不可信输入；Python 3 的 `input()` 等价于旧 `raw_input()`，始终返回字符串。

#### 1.8 函数

```python
>>> pow(2,3)
8
```

函数调用用括号传参；`pow(2, 3)` 计算 $2^3=8$。

> [!tip] 进一步辨析
> 两参数 `pow(a, b)` 对应幂；三参数 `pow(a, b, m)` 可高效计算模幂。

#### 1.9 模块

```python
>>> import math
>>> math.floor(32.9)
32.0
>>> from math import sqrt
>>> sqrt(9)
3.0
```

`import math` 保留模块命名空间，通过 `math.floor` 使用；`from math import sqrt` 把名称直接导入当前命名空间，可能与其他同名符号冲突。

> [!note] 惯用法
> 默认优先 `import module`，让调用来源可见；只在名称清晰且冲突风险可控时直接导入成员。

##### 1.9.1 cmath和复数

```python
>>> from math import sqrt
>>> sqrt(-1)
>>> import cmath
>>> cmath.sqrt(-1)
1j
```

`math.sqrt` 处理实数域；`cmath.sqrt(-1)` 返回复数 `1j`。

> [!warning] 易错点
> `j` 是 Python 复数字面量后缀，与 Python 2 长整数的 `L` 只是形式类比，含义完全不同。

##### 1.9.2 __future__

`from __future__ import feature` 允许旧版本提前采用未来语言语义；语句必须位于模块前部。

> [!note] 本章实例
> `from __future__ import division` 让 Python 2 使用 Python 3 式真除法。

#### 1.10 保存并执行程序

原文命令：

```text
c:\>python hello.py
```

将 Python 可执行文件加入 `PATH` 后可运行脚本。

> [!warning] 环境依赖
> 命令是否可用取决于系统、安装方式与解释器命令名；Windows 上也常见 `py hello.py`。

##### 1.10.3 注释

```python
# 打印圆的周长
print 2*pi*radis
```

> [!warning] 原文代码问题
> 代码使用 Python 2 `print`；`pi` 和 `radis` 在片段中未定义，且 `radis` 可能是 `radius` 的笔误。

#### 1.11 字符串

Python 字符串是字符序列；本节覆盖引号、拼接、展示形式、输入与原始字符串。

##### 1.11.1 单引号字符串和转义引号

```python
>>> "hello"
'hello'
>>> 'hello'
'hello'
>>> "Let's go"
"Let's go"
>>> 'Let\'s go'
"Let's go"
```

单双引号语义一致；选择不会与内容冲突的引号可减少转义。

> [!note] 核心考点
> 解释器回显的引号形式不一定与输入一致，但字符串值可相同。

##### 1.11.2 拼接字符串

```python
>>> "Let's go" 'Hello, world'
"Let's goHello, world"
>>> x="hello"
>>> y="world"
>>> x+y
'helloworld'
```

相邻字符串**字面量**在解析时自动拼接；变量之间必须用 `+`、格式化或 `join()`。

> [!warning] 易错点
> 隐式拼接只适用于源码中的相邻字面量，不能用于运行时变量。

##### 1.11.3 字符串表示,str和repr

`str(x)` 面向用户可读文本；`repr(x)` 面向开发者，目标是尽量给出明确、可重建的表示。

```python
>>> print repr("Hello")
'Hello'
>>> print repr(10000L)
10000L
>>> print str("Hello")
Hello
>>> print str(10000L)
10000
>>> temp=42
>>> print "the temp is: "+temp
Traceback (most recent call last):
  File "<pyshell#5>", line 1, in <module>
    print "the temp is: "+temp
TypeError: cannot concatenate 'str' and 'int' objects
>>> print "the temp is: "+str(temp)
the temp is: 42
>>> print "the temp is: "+repr(temp)
the temp is: 42
>>> print "the temp is: "+`temp`
the temp is: 42
```

> [!warning] 版本说明
> 反引号 `` `x` `` 是 Python 2 的 `repr(x)` 语法，Python 3 已移除；`repr` 也不保证任意对象输出都能直接求值得到原对象。

##### 1.11.4 input和raw_input比较

```python
>>> name=input("What is your name? ")
What is your name? mike
Traceback (most recent call last):
  File "<pyshell#0>", line 1, in <module>
    name=input("What is your name? ")
  File "<string>", line 1, in <module>
NameError: name 'mike' is not defined
>>> name=input("What is your name? ")
What is your name? 'mike'
>>> name
'mike'
>>> name=raw_input("What is your name? ")
What is your name? mike
>>> name
'mike'
```

> [!warning] 关键迁移点
> “优先 `raw_input`”只适用于 Python 2；Python 3 删除了 `raw_input`，并让 `input()` 返回原始字符串。

##### 1.11.5 长字符、原始字符串和Unicode

三引号可跨行并容纳单双引号；普通字符串可用反斜杠续行。raw string 减少正则、Windows 路径中的转义。

```python
>>> print '''this is a very long
string.'''
this is a very long
string.
>>> print '''this is 'a' very
long string'''
this is 'a' very
long string
>>> print 'hello \
world'
hello world
>>> print 'c:\nowhere'
c:
owhere
>>> print 'c:\\nowhere'
c:\nowhere
>>> print r'C:\nowhere'
C:\nowhere
>>> print r'Let\'s go'
Let\'s go
>>> print r'Hei\'
SyntaxError: EOL while scanning string literal
```

> [!warning] 原始字符串边界
> raw string 仍受引号终止语法约束，不能以奇数个反斜杠结尾；“转义符完全失效”并不严谨。

### 第2章 列表和元组（来源 A）

> [!abstract] 本章主线
> 列表与元组都实现序列协议；核心差异是列表可变、元组不可变。先掌握通用序列操作，再掌握列表原地方法与单元素元组语法。

#### 2.1 序列概述

原文列出列表、元组、字符串、Unicode 字符串、buffer 与 xrange 等序列。序列可嵌套；列表通常可替代元组，但元组能表达固定结构和不可变意图。

> [!warning] 版本说明
> `unicode`、`buffer`、`xrange` 是 Python 2 术语/API；Python 3 统一文本为 `str`，用 `bytes`/`memoryview` 处理字节，用惰性 `range` 替代 `xrange`。

#### 2.2 通用序列操作

通用操作包括索引、切片、连接、重复与成员检查，还可使用 `len`、`min`、`max`。

##### 2.2.1 索引

```python
>>> greeting="Hello"
>>> greeting[0]
'H'
>>> greeting[-1]
'o'
>>> greeting[-6]
Traceback (most recent call last):
  File "<pyshell#3>", line 1, in <module>
    greeting[-6]
IndexError: string index out of range
>>> 'Hello'[1]
'e'
>>> fourth=raw_input('Year: ')[3]
Year: 2005
>>> fourth
'5'
```

索引从 0 开始；负索引从尾部计数，越界抛 `IndexError`。函数返回序列时可立即索引。

> [!warning] 版本说明
> Python 3 用 `input()` 替代 `raw_input()`。

##### 2.2.2 分片

切片遵循左闭右开 `[start:stop:step]`：包含 `start`，不包含 `stop`；边界可省略，步长不能为 0。

```python
>>> numbers=[1,2,3,4,5,6,7,8,9,10]
>>> numbers[3:6]
[4, 5, 6]
>>> numbers[0:1]
[1]
>>> numbers[7:10]
[8, 9, 10]
>>> numbers[-3:-1]
[8, 9]
>>> numbers[-3:]
[8, 9, 10]
>>> numbers[:3]
[1, 2, 3]
>>> numbers[0:10:2]
[1, 3, 5, 7, 9]
>>> numbers[10:0:-2]
[10, 8, 6, 4, 2]
>>> numbers[::-2]
[10, 8, 6, 4, 2]
>>> numbers[1:5:-1]
[]
```

> [!note] 负步长
> 步长为负时默认从右向左；若起点在终点左侧，如 `[1:5:-1]`，方向与边界矛盾，结果为空。

##### 2.2.3 序列相加

```python
>>> [1,2,3]+[4,5]
[1, 2, 3, 4, 5]
>>> [1,2,3]+'Hello'
报错
```

只有兼容的同类序列才能直接连接；列表与字符串不能相加。

> [!warning] 成本
> `+` 创建新序列并复制引用/字符，循环累加可能产生二次复杂度。

##### 2.2.4 乘法

```python
>>> 'python'*5
'pythonpythonpythonpythonpython'
>>> [42]*10
[42, 42, 42, 42, 42, 42, 42, 42, 42, 42]
>>> sequence=[None]*10
>>> sequence
[None, None, None, None, None, None, None, None, None, None]
```

> [!warning] 共享引用
> `[mutable] * n` 重复的是同一对象引用，不是 n 个深拷贝；嵌套列表初始化应使用推导式。

##### 2.2.5 成员资格

```python
>>> permissions="rw"
>>> 'w' in permissions
True
>>> users=['a','b','c']
>>> raw_input('Enter, ') in users
Enter, a
True
```

`in` 返回布尔值；在线性序列中通常为 $O(n)$，集合/字典键平均为 $O(1)$。

> [!note] 语义
> 对字符串，`in` 检查子串；对字典，检查键。

##### 2.2.6 长度、最小值和最大值

```python
>>> numbers=[100,34,678]
>>> len(numbers)
3
>>> max(numbers)
678
>>> min(numbers)
34
>>> max(2,3)
3
```

`max`/`min` 可接一个可迭代对象，也可接多个位置参数；元素必须可比较或提供 `key`。

> [!warning] 原文笔误
> “内键函数”应为“内建函数”。

#### 2.3 列表: Python的苦力

列表可变，可在原对象上增删改。

##### 2.3.1 list函数

```python
>>> list('hello')
['h', 'e', 'l', 'l', 'o']
```

`list(iterable)` 将任意可迭代对象物化为列表。

> [!note] 拷贝语义
> `list(existing_list)` 创建浅拷贝，嵌套对象仍共享。

##### 2.3.2 基本的列表操作

```python
>>> x=[1,1,1]
>>> x[2]=2
>>> x
[1, 1, 2]
>>> x=['a','b','c']
>>> del x[2]
>>> x
['a', 'b']
>>> name=list('Perl')
>>> name[2:]=list('ar')
>>> name
['P', 'e', 'a', 'r']
>>> numbers=[1,5]
>>> numbers[1:1]=[2,3,4]
>>> numbers
[1, 2, 3, 4, 5]
>>> numbers=[1,2,3,4,5]
>>> numbers[1:4]=[]
>>> numbers
[1, 5]
```

索引赋值要求位置存在；切片赋值可改变元素数量，空切片用于插入，赋空列表用于批量删除。

> [!warning] 易错点
> 切片赋值右侧必须是可迭代对象；它是原地修改，已有别名会观察到变化。

##### 2.3.3 列表方法

| 方法 | 行为 | 返回值 |
|---|---|---|
| `append(x)` | 尾部加一个对象 | `None` |
| `count(x)` | 统计相等元素数 | 整数 |
| `extend(xs)` | 逐项追加可迭代对象 | `None` |
| `index(x)` | 首个匹配位置 | 找不到抛 `ValueError` |
| `insert(i,x)` | 指定位置插入 | `None` |
| `pop([i])` | 删除并返回，默认末项 | 元素 |
| `remove(x)` | 删除首个匹配 | 找不到抛 `ValueError` |
| `reverse()` | 原地反转 | `None` |
| `sort()` | 原地排序 | `None` |
| `sorted(xs)` | 返回新排序列表 | 新列表 |

原文关键示例：

```python
>>> lst=[1,2,3]
>>> lst.append(4)
>>> ['to','be','or','not','to','be'].count('to')
2
>>> a=[1,2,3]
>>> b=[4,5,6]
>>> a.extend(b)
>>> lst=[1,2,3,4,5,6]
>>> lst.index(2)
1
>>> numbers=[1,2,3,4,5,6,7]
>>> numbers.insert(3,'four')
>>> x=[1,2,3]
>>> x.pop()
3
>>> x=['a','b','a','c']
>>> x.remove('a')
>>> x=[1,2,3]
>>> x.reverse()
>>> x=[4,6,2,1,7,9]
>>> y=x.sort()
>>> print y
None
>>> y=sorted(x)
```

高级排序：

```python
>>> cmp(42, 32)
1
>>> numbers=[5,2,9,7]
>>> numbers.sort(cmp)
>>> x=['ba','abc','a']
>>> x.sort(key=len)
>>> x
['a', 'ba', 'abc']
>>> x=[4, 6, 2, 1, 7, 9]
>>> x.sort(reverse=True)
>>> x
[9, 7, 6, 4, 2, 1]
```

> [!warning] 版本说明与原文编号
> Python 3 删除 `cmp()` 和 `list.sort(cmp=...)`，应使用 `key=`；原文列表方法编号从 7 跳到 9，未提供第 8 项。

#### 2.4 元组：不可变序列

元组由逗号定义，括号常用于分组；单元素元组必须带逗号。

```python
>>> 1,2,3
(1, 2, 3)
>>> (1, 2, 3)
(1, 2, 3)
>>> ()
()
>>> 42
42
>>> 42,
(42,)
>>> (42,)
(42,)
>>> 3*(40+2)
126
>>> 3*(40+2,)
(42, 42, 42)
```

> [!note] 核心考点
> `(42)` 只是数字加括号；`(42,)` 才是元组。不可变使元组在成员均可哈希时可作字典键。

##### 2.4.1 tuple函数

```python
>>> tuple('abc')
('a', 'b', 'c')
>>> tuple([1,2,3])
(1, 2, 3)
```

`tuple(iterable)` 将可迭代对象物化为元组；传入已有元组时实现可直接返回同一对象。

> [!question] 自测
> `append` 与 `extend`、`sort` 与 `sorted`、`(x)` 与 `(x,)` 分别有什么语义差异？

### 第3章 使用字符串（来源 A）

> [!abstract] 本章主线
> 字符串继承序列操作但不可变；重点掌握旧式 `%` 格式化、`Template` 以及查找、连接、大小写、替换、拆分、清理和字符映射方法。

> [!warning] 未纳入源文件
> 本成员包含 3.1、3.2、3.4，未提供 3.3。

#### 3.1 基本字符串操作

字符串支持索引、切片、乘法、成员检查、`len`、`max`、`min`，但不能进行元素或切片赋值。

```python
>>> website='http://www.python.org'
>>> website[-3:]='com'
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    website[-3:]='com'
TypeError: 'str' object does not support item assignment
```

> [!note] 修改方式
> 应构造新值，如 `website = website[:-3] + 'com'`；旧字符串对象不被原地更改。

#### 3.2 字符串格式化：精简版

`%` 左侧是格式模板，右侧是单值或元组；`%s` 转成字符串，`%%` 输出百分号，`%.3f` 保留三位小数。

```python
>>> format="Hello, %s, %s"
>>> values=('world', 'Hot')
>>> print format % values
Hello, world, Hot
>>> format="Pi is %.3f"
>>> from math import pi
>>> print format % pi
Pi is 3.142
```

`string.Template` 使用 `$name`；变量名紧邻其他字符时用 `${name}`。

```python
>>> from string import Template
>>> s = Template('$x, glorious')
>>> s.substitute(x='slurm')
'slurm, glorious'
>>> s=Template("It's ${x}tastic!")
>>> s.substitute(x='slurm')
"It's slurmtastic!"
```

> [!tip] 现代选择
> 新 Python 通常优先 f-string；面向不可信模板且只需简单占位替换时，`Template` 可减少表达式能力。

#### 3.4 字符串方法

原文列出 `string.digits`、`string.letters`、`string.lowercase`、`string.uppercase`、`string.printable`。

> [!warning] 版本与笔误
> 原文把 `string` 写成 `stirng`；Python 3 使用 `ascii_letters`、`ascii_lowercase`、`ascii_uppercase`，不再提供旧 `letters`。

##### 3.4.1 find

```python
>>> 'With a moo-moo here, and a moo-moo there'.find('moo')
7
>>> sub='$$$ Get rich $$$'
>>> sub.find('$$$')
0
>>> sub.find('$$$', 1)
13
>>> sub='$$$ Get rich!!! $$$'
>>> sub.find('!!!', 0, 16)
12
```

`find(sub[, start[, end]])` 在左闭右开范围查找最左匹配，找不到返回 `-1`。

> [!warning] 选择
> 只判断存在性用 `sub in text`；必须取得位置且允许缺失时用 `find`；缺失应报错时用 `index`。

##### 3.4.2 join

```python
>>> seq=[1,2,3,4,5]
>>> sep='+'
>>> sep.join(seq)
Traceback (most recent call last):
  File "<pyshell#2>", line 1, in <module>
    sep.join(seq)
TypeError: sequence item 0: expected string, int found
>>> seq=['1','2','3']
>>> sep.join(seq)
'1+2+3'
```

`separator.join(iterable)` 要求每项都是字符串。

> [!tip] 数值连接
> 使用 `'+'.join(map(str, numbers))` 显式转换，不要期待 `join` 自动猜测格式。

##### 3.4.3 lower

```python
>>> 'aAbB'.lower()
'aabb'
>>> "that's all folks".title()
"That'S All Folks"
```

`lower()` 返回小写副本；`title()` 按简单单词边界规则大写，因此缩写中的撇号可能得到反直觉的 `That'S`。

> [!warning] 文本规范化
> 无大小写敏感比较可考虑 `casefold()`；`lower()` 不覆盖所有 Unicode caseless matching 规则。

##### 3.4.4 replace

```python
>>> 'This is a test'.replace('is', 'eez')
'Theez eez a test'
```

`replace(old, new)` 替换所有不重叠匹配并返回新字符串；它不理解单词边界。

> [!warning] 易错点
> 示例把 `This` 和独立 `is` 中的字符序列都替换了；只替换完整单词时需先分词或使用正则边界。

##### 3.4.5 split

```python
>>> '1+2+3+4+5'.split('+')
['1', '2', '3', '4', '5']
```

显式分隔符按精确字符串切分；不传分隔符时按任意空白运行并折叠连续空白。

> [!note] 可逆性
> 对简单无转义格式，`sep.join(text.split(sep))` 可恢复文本；真实 CSV 等格式不能用普通 `split` 代替解析器。

##### 3.4.6 strip

```python
>>> '  aaa '.strip()
'aaa'
>>> '*** SPAM * for * everyone!!! ***'.strip(' *!')
'SPAM * for * everyone'
```

`strip(chars)` 从两端反复移除属于 `chars` 集合的字符，不删除中间字符。

> [!warning] 易错点
> 参数不是前后缀字符串；精确去前后缀在现代 Python 中使用 `removeprefix()` / `removesuffix()`。

##### 3.4.7 translate

`translate` 按字符映射表批量替换/删除单个字符，适合一次完成多个字符级变换；`replace` 适合子串替换。

> [!info] 语料缺失
> 原文只给出概念说明，未抽取出 `maketrans`/映射表示例，故不补造原代码。

### 第4章 字典（来源 A）

> [!abstract] 本章主线
> 字典以可哈希键索引值，支持动态新增；重点是构造、访问、浅/深拷贝以及 Python 2/3 字典视图差异。

> [!warning] 未纳入源文件
> 本成员从 4.2 开始，未提供 4.1、4.3；出现“4.4.2 基本字典操作”，与前后 4.2.x 编号不一致，按原文保留。

原文称字典值“没有特殊顺序”；这是 Python 2 语境。Python 3.7+ 的 `dict` 保证插入顺序。

#### 4.2 创建和使用字典

```python
>>> phonebook={'Alice':'2341', 'Beth':'9102'}
>>> phonebook
{'Beth': '9102', 'Alice': '2341'}
>>> phonebook={}  // 空字典
```

> [!warning] 代码标注
> `// 空字典` 是语料说明，不是合法 Python 注释；源码应写 `# 空字典`。

##### 4.2.1 dict函数

```python
>>> items=[('name', 'Gumby'), ('age', 42)]
>>> d=dict(items)
>>> d
{'age': 42, 'name': 'Gumby'}
>>> d['name']
'Gumby'
>>> d=dict(name='Gumby', age=42)
>>> d
{'age': 42, 'name': 'Gumby'}
```

`dict` 可从映射、键值二元组迭代器或关键字参数构造。

> [!note] 限制
> 关键字参数的键必须是合法标识符形式；任意键应使用映射/键值对。

##### 4.4.2 基本字典操作

- `len(d)` 返回项数。
- `del d[k]` 删除键，缺失会抛 `KeyError`。
- `k in d` 检查键。
- 可直接给新键赋值；列表不能向越界索引赋值。

```python
>>> x=[]
>>> x[42]='Foot'
Traceback (most recent call last):
  File "<pyshell#7>", line 1, in <module>
    x[42]='Foot'
IndexError: list assignment index out of range
>>> x={}
>>> x[42]='Foot'
>>> x
{42: 'Foot'}
```

> [!warning] 键的要求
> 原文称键必须是“不变类型”，更准确是**可哈希**；元组只有在所有成员均可哈希时才可作键。

##### 4.2.3 字典的格式化字符串

```python
>>> phonebook={'Beth':'9102', 'Alice':'2341'}
>>> "test is %(Beth)s." % phonebook
'test is 9102.'
```

`%(key)s` 从映射按键取格式化值。

> [!tip] 现代写法
> 新代码可用 `f"test is {phonebook['Beth']}."` 或 `"test is {Beth}.".format_map(phonebook)`。

##### 4.2.4 字典方法

| 方法 | 核心语义 |
|---|---|
| `clear()` | 原地删除所有项，所有别名都观察到空字典 |
| `copy()` | 浅拷贝外层映射 |
| `dict.fromkeys(keys, value=None)` | 以同一默认对象填充所有键 |
| `get(k, default=None)` | 缺键时返回默认值，不插入 |
| `items()` | 键值对视图（Python 3） |
| `keys()` / `values()` | 键/值视图（Python 3） |
| `pop(k)` | 删除并返回指定键的值 |
| `popitem()` | 删除并返回一项 |
| `setdefault(k, default)` | 取值；缺键时插入默认值 |
| `update(other)` | 合并并覆盖同名键 |

浅拷贝与深拷贝原例：

```python
>>> x={'username':'admin', 'machines':['foo','bar','baz']}
>>> y=x.copy()
>>> y['username']='dlh'
>>> y['machines'].remove('bar')
>>> y
{'username': 'dlh', 'machines': ['foo', 'baz']}
>>> x
{'username': 'admin', 'machines': ['foo', 'baz']}
>>> from copy import deepcopy
>>> d={}
>>> d['names']=['A', 'B']
>>> c=d.copy()
>>> dc=deepcopy(d)
>>> d['names'].append('Clive')
>>> c
{'names': ['A', 'B', 'Clive']}
>>> dc
{'names': ['A', 'B']}
```

其余关键示例：

```python
>>> {}.fromkeys(['name', 'age'])
{'age': None, 'name': None}
>>> test={}.fromkeys(['name', 'age'],'(unknown)')
>>> d={}
>>> print d.get('name')
None
>>> d.get('name','N/A')
'N/A'
>>> d={'x':1, 'y':2}
>>> d.pop('x')
1
>>> d={}
>>> d.setdefault('name','N/A')
'N/A'
>>> d={'title':'last time', 'url':'aa.com', 'spam':0}
>>> x={'title':'first time'}
>>> d.update(x)
```

> [!warning] 版本变化与原文笔误
> Python 3 删除 `has_key()`、`iteritems()`、`iterkeys()`、`itervalues()`；`items/keys/values` 返回动态视图。`popitem()` 在现代 Python 按 LIFO 移除，不再是原文所说“随机项”。原文 `deepcoy` 应为 `deepcopy`，`fromkeys` 示例结果末尾还多一个 `}`。

> [!warning] 共享默认值
> `dict.fromkeys(keys, mutable)` 会让所有键共享同一可变对象；需要独立列表时用字典推导式。

### 第5章 条件、循环和其他语句（来源 A）

> [!abstract] 本章主线
> 从导入与赋值语法进入条件、循环和推导式，最后说明 `pass`、`del`、`exec`、`eval` 等控制名称与动态执行的工具。

> [!warning] 未纳入源文件
> 本成员缺 5.3、5.4.1；其他编号按原文展开。

#### 5.1 print、import

##### 5.1.1 使用逗号输出

```python
>>> print 'age:', 42
age: 42
```

Python 2 的 `print` 语句可用逗号输出多个表达式并自动插入空格。

> [!warning] Python 3 对照
> 应写 `print('age:', 42)`；逗号属于函数实参分隔，不再是 `print` 语句语法。

##### 5.1.2 把某件事作为另一件事导入

```python
import somemodule
from somemodule import sumfunction
from somemodule import sumfunction1, sumfunction2
from somemodule import *
module1.open()
module2.open()
>>> import math as foobar
>>> foobar.sqrt(4)
2.0
>>> from math import sqrt as foobar
>>> foobar(4)
2.0
from module1 import open as open1
from module2 import open as open2
```

> [!warning] 导入原则
> `import *` 污染命名空间并隐藏来源；模块同名成员冲突时，保留模块限定名通常比批量起别名更清晰。

#### 5.2 赋值魔法

##### 5.2.1 序列解包

```python
>>> x,y,z=1,2,3
>>> print x,y,z
1 2 3
>>> x,y=y,x
>>> values=1,2,3
>>> x,y,z=values
>>> maps={'name':'Robin', 'girlfriend':'Marion'}
>>> key, value=maps.popitem()
```

左右目标数量必须与值数量匹配；解包可直接交换变量、拆键值对。

> [!note] 现代扩展
> Python 3 可用星号目标吸收剩余项，如 `head, *middle, tail = seq`。

##### 5.2.2 链式赋值

```python
x=y=somefun()
```

函数只调用一次，两个名称绑定同一返回对象。

> [!warning] 共享对象
> 若返回可变对象，`x` 与 `y` 会共享修改；链式赋值不是两次独立构造。

##### 5.2.3 增量赋值

```python
>>> x=2
>>> x+=1
>>> x
3
>>> fon='foo'
>>> fon+='bar'
>>> fon*=2
>>> fon
'foobarfoobar'
```

增量运算可能调用原地协议；可变对象可能原地改变，不可变对象则重新绑定。

> [!warning] 易错点
> `a += b` 是否影响别名取决于对象类型，不可把它一律理解成 `a = a + b` 的无副作用等价物。

#### 5.4 条件和条件语句

假值包括 `False`、`None`、数值零及空字符串/字典/列表/元组；`bool(value)` 可显式查看真值。

```python
>>> bool('I thinl')
True
>>> bool('')
False
```

> [!warning] 原文笔误
> `'I thinl'` 疑为 `'I think'`，不影响“非空字符串为真”的结论。

##### 5.4.2 条件执行和if

```python
>>> name=raw_input('name? ')
name? test
>>> if name.endswith('t'):
	print 'hello'
hello
```

`if` 根据真值执行缩进块。

> [!note] 结构
> 冒号开始 suite，缩进决定块边界；条件括号通常省略。

##### 5.4.3 else

```python
name=raw_input('name? ')
if name.endswith('a'):
    print 'hello'
else:    
    print 'bye'
```

`else` 处理前述条件为假的路径。

> [!warning] 可读性
> 二分分支应穷尽互斥路径；若空输入有独立语义，应先单独判断。

##### 5.4.4 elif子句

```python
name=raw_input('name? ')
if name.endswith('a'):
    print 'hello'
elif name.startswith('m'):
    print 'middle'
else:    
    print 'bye'
```

分支按顺序匹配，首个真分支执行后结束整个链。

> [!tip] 排序原则
> 具体条件放在一般条件前，避免前面的宽条件吞掉后续分支。

##### 5.4.5 嵌套代码

```python
name=raw_input('name? ')
if name.endswith('e'):
  if name.startswith('a'):
   print 'Hello'
  elif name.startswtih('b'):
   print 'b'
  else:
   print 'no'
else:
   print 'else'
```

> [!warning] 原文代码笔误
> `startswtih` 应为 `startswith`；示例缩进宽度不一致，真实代码应统一缩进。嵌套过深时可用提前返回或拆函数降低复杂度。

##### 5.4.6 更为复杂的条件

`is` 判断对象身份；序列比较按字典序逐项进行；`and`/`or` 短路求值。

```python
>>> x=y=[1,2,3]
>>> x is y
True
>>> z=[1,2,3]
>>> x is z
False
>>> "alpha" < "beta"
True
>>> [1,2] < [2,1]
True
>>> [2, [1,4]] < [2,[1,5]]
True
number=10
if number<100 and number>5:
  print 'hello'
```

> [!warning] 比较语义
> `is` 不比较值；字符串顺序基于 Unicode 码点的逐项比较，不能直接等同于自然语言排序规则。

##### 5.4.7  断言

```python
>>> age=-1
>>> assert 0<age<100
Traceback (most recent call last):
  File "<pyshell#10>", line 1, in <module>
    assert 0<age<100
AssertionError
>>> assert age>-10
```

> [!warning] 使用边界
> `assert` 检查程序内部不变量，可在优化模式禁用；用户输入验证必须显式抛异常。

#### 5.5 循环

##### 5.5.1 while循环

```python
name=''
while not name:
  name=raw_input('Please enter your name: ')
print 'Hello, %s' % name
```

条件保持为真就重复；必须确保循环体能推进到终止状态。

> [!warning] 风险
> 外部输入永远为空时会无限循环，交互程序应提供取消或重试上限。

##### 5.5.2 for循环

```python
words=['this','is','a','demo']
for word in words:
  print word
>>> range(5)
[0, 1, 2, 3, 4]
for number in range(1,101):
  print number
```

`range` 左闭右开；原文 Python 2 的 `range` 返回列表，Python 3 返回惰性 range 对象。

> [!note] 选择
> 直接遍历元素优于手工维护下标；只有确实需要数字区间时才使用 `range`。

##### 5.5.3 循环遍历字典元素

```python
d={'x':1, 'y':2}
for key in d:
  print key, d[key]
d={'x':1, 'y':2}
for key,value in d.items():
  print key,value
```

默认迭代字典键；同时使用键和值时遍历 `items()`。

> [!warning] 修改期间迭代
> 遍历时改变字典大小会出错；需先复制键列表或积累变更后统一应用。

##### 5.5.4 一些迭代工具

```python
names=['anne','beth']
ages=[12,45]
for i in range(len(names)):
    print names[i], ages[i]
for name, age in zip(names, ages):
    print name,"is", age
print zip(range(5), xrange(1000000))
>>> [(0, 0), (1, 1), (2, 2), (3, 3), (4, 4)]
strings=['a','b','c']
for index, string in enumerate(strings):
    if 'a' in string:
        strings[index]='t'
print sorted([4,3,5,6,3])
>>> [3, 3, 4, 5, 6]
print reversed('Hello, World')
>>> <reversed object at 0x02840430>
print list(reversed('Hello, World'))
>>> ['d', 'l', 'r', 'o', 'W', ' ', ',', 'o', 'l', 'l', 'e', 'H']
```

- `zip` 并行迭代，以最短输入耗尽为止。
- `enumerate` 同时产生索引和值。
- `sorted` 返回列表；`reversed` 返回反向迭代器，可用 `list()` 物化。

> [!warning] 原文错误
> 原文称 `reversed` 结果“不能调用 list 方法”；正确说法是它自身没有列表方法，但可传给 `list(reversed_obj)` 转换。

#### 5.6 列表推导式：轻量级列表

```python
>>> [x*x for x in range(10)]
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
>>> [x*x for x in range(10) if x%3 ==0]
[0, 9, 36, 81]
>>> [(x,y) for x in range(3) for y in range(3)]
[(0, 0), (0, 1), (0, 2), (1, 0), (1, 1), (1, 2), (2, 0), (2, 1), (2, 2)]
```

> [!tip] 可读性
> 一层转换加一层过滤适合推导式；多个嵌套或副作用应写普通循环。

#### 5.7 三人行

##### 5.7.1 什么都没发生

```python
name='aa'
if name == 'Ranf':
    print 'Hello'
elif name == 'Endi':
    pass
elif name == 'Bill':
    print 'aa'
```

`pass` 是语法占位，不执行动作。

> [!note] 使用点
> 空类、待实现函数、暂不处理的分支可用 `pass` 保持语法完整，但待办应可追踪。

##### 5.7.2 使用del删除

```python
>>> source={"age":42}
>>> code=source
>>> source=None
>>> code
{'age': 42}
>>> code=None
>>> x=43
>>> del x
>>> x // 报错
```

`del x` 删除名称绑定，不直接“删除对象”；对象在无强引用后才可能被回收。

> [!warning] 原文代码标注
> `// 报错` 不是 Python 注释。对象回收时机也不应被当作跨实现的即时保证。

##### 5.7.3 使用exec和eval执行和求值字符串

```python
>>> exec "print 'hello'"
hello
>>> from math import sqrt
>>> exec "sqrt=1"
>>> sqrt(4)
Traceback (most recent call last):
  File "<pyshell#3>", line 1, in <module>
    sqrt(4)
TypeError: 'int' object is not callable
>>> from math import sqrt
>>> scope={}
>>> exec 'sqrt=1' in scope
>>> sqrt(4)
2.0
>>> scope['sqrt']
1
>>> eval(raw_input('enter '))
enter 42
42
```

`exec` 执行语句，`eval` 求一个表达式并返回值；可传命名空间控制名称读写。

> [!warning] 安全红线
> 不要对不可信输入调用 `exec` 或 `eval`，限制字典并不能天然构成安全沙箱。配置/数据应使用专用解析器。

### 第6章 抽象（来源 A）

> [!abstract] 本章主线
> 函数把操作抽象为可调用对象；参数绑定、收集/解包与词法作用域决定函数如何接收数据和保存环境。

> [!warning] 未纳入源文件
> 本成员从 6.3 开始，未提供 6.1、6.2；6.4 内未提供 6.4.1。

#### 6.3 创建函数

```python
>>> import math
>>> x=1
>>> y=math.sqrt
>>> callable(x)
False
>>> callable(y)
True

def hello(name):
    return 'Hello.'+name
>>> print hello('aa')
Hello.aa
```

`callable(obj)` 判断对象能否以 `obj(...)` 形式调用；`def` 创建函数对象并绑定名称。

> [!warning] 原文笔误
> `callalbe` 应为 `callable`。

##### 6.3.1 记录函数

函数体开头的字符串字面量成为 docstring，可通过 `__doc__` 和 `help()` 查看。

```python
def hello(name):
    'Print hell'
    return 'Hello.'+name
>>> hello('test')
'Hello.test'
>>> hello.__doc__
'Print hell'
>>> help(hello)
Help on function hello in module __main__:

hello(name)
    Print hell
```

> [!tip] 文档标准
> docstring 应说明行为、参数、返回值、异常和关键副作用，而不只复述函数名。

##### 6.3.2 并非真正的函数

```python
def test():
    print 'This is printed'
    return
    print 'This is not'
>>> x=test()
This is printed
>>> print x
None
```

省略 `return` 或写空 `return` 都返回 `None`；`return` 后同一路径代码不可达。

> [!warning] 原文标题
> “并非真正的函数”容易误导：不显式返回值的函数仍是函数，只是返回 `None`。

#### 6.4 参数魔法

##### 6.4.2 能改变参数吗

函数接收对象引用：对不可变对象的重新绑定不影响调用方，对传入列表等可变对象的原地修改会被调用方观察到。

> [!note] 关键区分
> `items = items + [x]` 重绑定局部名称；`items.append(x)` 修改共享对象。

##### 6.4.3 关键字参数和默认值

```python
def hello_1(greeting, name):
    print '%s, %s' % (greeting,name)

def hello_2(name, greeting):
    print '%s, %s' % (greeting,name)
>>> hello_1(greeting='Hello', name='World')
Hello, World
>>> hello_1(name='World', greeting='Hello‘)
Hello, World

def hello_3(greeting='Hello', name='World'):
    print '%s,%s!' % (greeting, name)
>>> hello_3()
Hello,World!
>>> hello_3(name='Gumby')
Hello,Gumby!

def Hello_4(name, greeting='Hello', punc='!'):
    print('%s,%s,%s' % (name, greeting, punc))
```

关键字实参消除位置歧义；位置实参必须放在关键字实参前。默认值在函数定义时求值。

> [!warning] 易错点
> 原文一处结束引号为弯引号 `‘`，实际代码会语法错误。可变默认值会在多次调用间共享，应使用 `None` 哨兵。

##### 6.4.4 收集参数

```python
def print_params(*params):
    print params
>>> print_params('Test')
('Test',)
>>> print_params('Test',1,2)
('Test', 1, 2)

def print_params2(title,*params):
    print title
    print params
>>> print_params2('Param:',1,2,3)
Param:
(1, 2, 3)
>>> print_params2('Param:')
Param:
()
>>> print_params2('param:', something=1)
Traceback (most recent call last):
  File "<pyshell#4>", line 1, in <module>
    print_params2('param:', something=1)
TypeError: print_params2() got an unexpected keyword argument 'something'

def print_params_3(**params):
    print params
>>> print_params_3(x=1,y=2,z=3)
{'y': 2, 'x': 1, 'z': 3}
```

`*params` 收集额外位置实参为元组；`**params` 收集额外关键字实参为字典。

> [!note] 签名设计
> 明确参数优于无差别收集；`*args/**kwargs` 适合转发或开放接口，但会降低静态可发现性。

##### 6.4.5 反转过程

调用端的 `*` 解开序列为位置参数，`**` 解开映射为关键字参数。

```python
def add(x,y): return x+y
params=(1,2)
>>> add(*params)
3

def hello_3(greeting='Hello', name='World'):
    print '%s,%s!' % (greeting, name)
>>> params={'name':'Sir', 'greeting':'Well met'}
>>> hello_3(**params)
Well met, Sir Robin!
```

> [!warning] 原文结果矛盾
> 给出的 `hello_3` 只输出 greeting 与 name，按代码应接近 `Well met,Sir!`，不会出现 `Robin`；示例输出与代码不一致。

#### 6.5 作用域

每次函数调用建立局部作用域，但函数**可以读取**全局名称；局部赋值默认不改全局绑定。

```python
>>> def foo(): x=42
>>> x=1
>>> foo()
>>> x
1
>>> def combine(param):
	print param+external
>>> external='berry'
>>> combine('shub')
shubberry
>>> def combine(parameter):
	print parameter+globals()['parameter']
>>> parameter='berry'
>>> combine('shub')
shubberry
>>> x=1
>>> def change_global():
	global x
	x=x+1
>>> change_global()
>>> x
2
```

嵌套函数可捕获定义环境，形成**闭包**：

```python
def foo()
  def bar()
    print 'Hello'
bar()

def multi(factor):
  def multiByFactor(number):
    return number*factor
  return multiByFactor
>>> double=multi(2)
>>> double(5)
10
>>> multi(5)(4)
20
```

> [!warning] 原文问题
> “函数不能访问全局变量”错误，应为可读取但赋值需 `global`；`global()` 也不是函数，应为内置 `globals()`。`foo`/`bar` 示例缺冒号且 `bar()` 的缩进使语义不清，按原文保留。

### 第7章 更加抽象（来源 A）

> [!abstract] 本章主线
> 类把数据与方法放进命名空间；实例方法绑定 `self`，继承复用并重写行为，Python 通过鸭子类型和内省代替强制接口声明。

> [!warning] 未纳入源文件
> 本成员只提供 7.2 及其 7.2.2～7.2.8，未提供 7.1、7.2.1 和后续小节。

#### 7.2 类和类型

类是创建实例的对象；实例通过属性保存状态，通过绑定方法执行行为。

##### 7.2.2 创建自己的类

```python
_metaclass_=type #确定使用新式类
class Person:
    def setName(self, name):
        self.name=name
    def getName(self):
        return self.name
    def greet(self):
        print 'Hello %s' % self.name
>>> foo = Person()
>>> bar = Person()
>>> foo.setName('kobe')
>>> bar.setName('iversion')
>>> foo.greet()
Hello kobe
>>> bar.greet()
Hello iversion
>>> foo.name #特性在外部可以访问，也可以改变
'kobe'
```

实例调用方法时自动把自身作为第一个参数 `self` 传入；实例属性默认公开。

> [!warning] 原文代码笔误与版本
> Python 2 新式类声明应为 `__metaclass__ = type`，原文少写下划线；Python 3 的类默认都是新式类，无需该声明。

##### 7.2.3 特性、函数和方法

类属性中的函数经实例访问时成为绑定方法；把普通函数直接赋给实例属性，不会自动绑定 `self`。

```python
class Class:
    def method(self):
        print 'I have self'

def function():
    print "I don't..."
>>> instance =Class()
>>> instance.method()
I have self
>>> instance.method=function
>>> instance.method()
I don't...

class Bird:
    song='test'
    def sing(self):
        print self.song
>>> bird=Bird()
>>> birdsong=bird.sing
>>> birdsong()
test
```

双前导下划线触发名称改写：

```python
class Secretive:
    def __inaccessible(self):
        print 'Be'
    def accessible(self):
        print 'lala'
        self.__inaccessible()
>>> s=Secretive()
>>> s.__inaccessible
AttributeError: Secretive instance has no attribute '__inaccessible'
>>> s.accessible()
lala
Be
```

> [!warning] 原文名称改写少下划线
> `__inaccessible` 会改写为 `_Secretive__inaccessible`，原文写 `_Secretive_inaccessible` 少一个下划线。此机制用于避免子类命名冲突，不是安全访问控制。

##### 7.2.4 类的命名空间

类体在定义时执行，类作用域变量由实例共享；实例同名赋值会遮蔽类属性。

```python
class C:
    print 'Class C being def'

class MemberCounter:
    members=0
    def init(self):
        MemberCounter.members +=1
>>> m1=MemberCounter()
>>> m1.init()
>>> MemberCounter.members
1
>>> m2=MemberCounter()
>>> m2.init()
>>> MemberCounter.members
2
>>> m1.members='Two'
>>> m1.members
'Two'
>>> m2.members
2
```

> [!warning] 共享可变类属性
> 若类属性是列表/字典，所有未遮蔽实例共享同一对象；实例状态应在 `__init__` 中初始化。

##### 7.2.5 指定超类

```python
class Filter:
    def init(self):
        self.blocked=[]
    def filter(self, sequence):
        return [x for x in sequence if x not in self.blocked]
class SPAMFilter(Filter)    :
    def init(self):
        self.blocked=['SPAM']
>>> s=SPAMFilter()
>>> s.init()
>>> s.filter(['SPAM','eggs'])
['eggs']
```

子类继承父类方法，并可重写同名实现。

> [!warning] 易错点
> 示例方法名是普通 `init`，不会自动初始化；构造钩子必须写 `__init__`。

##### 7.2.6 调查继承

```python
>>> issubclass(SPAMFilter, Filter)
True
>>> SPAMFilter.__bases__
(<class __main__.Filter at 0x029EAE40>,)
>>> Filter.__bases__
()
>>> s=SPAMFilter()
>>> isinstance(s, SPAMFilter)
True
>>> isinstance(s, Filter)
True
>>> s.__class__
<class __main__.SPAMFilter at 0x029EAE70>
```

- `issubclass(Sub, Base)` 检查类关系。
- `isinstance(obj, Class)` 考虑继承链。
- `__bases__` 给出直接基类；`__class__` 给出实例所属类。

> [!warning] 原文笔误
> `issublclass`、`isinstace` 分别应为 `issubclass`、`isinstance`。

##### 7.2.7 多个超类

多重继承在类括号中列出多个基类；方法解析不是简单“前者覆盖后者”，而是遵循 C3 MRO，可由 `Class.__mro__` 查看。

> [!warning] 设计风险
> 多重继承若没有 cooperative `super()` 约定，初始化和菱形继承容易出错；优先组合。

##### 7.2.8 接口和内省

```python
>>> hasattr(tc, 'talk')
True
```

Python 常按“对象是否提供所需行为”进行鸭子类型编程；`hasattr` 可检查属性，但实际调用仍可能因签名或运行状态失败。

> [!note] 现代补充
> 抽象基类与 `typing.Protocol` 可声明接口契约；语料只覆盖运行时内省，不据此替代静态类型检查。

### 第8章 异常（来源 A）

> [!abstract] 本章主线
> 异常是对象化的失败信号：`raise` 产生，`except` 选择性捕获，`else` 只在无异常时执行，`finally` 无条件清理。

#### 8.1 什么是异常

```python
>>> 1/0
Traceback (most recent call last):
  File "<pyshell#0>", line 1, in <module>
    1/0
ZeroDivisionError: integer division or modulo by zero
```

异常是类的实例；未捕获时解释器打印 traceback 并终止当前执行路径。

> [!warning] 版本文本
> Python 3 的消息通常是 `division by zero`，原文 `integer division or modulo by zero` 来自旧版本。

#### 8.2 按自己的方式出错

##### 8.2.1 raise语句

```python
>>> raise Exception
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    raise Exception
Exception
>>> raise Exception('hyperdriver overload')
Traceback (most recent call last):
  File "<pyshell#2>", line 1, in <module>
    raise Exception('hyperdriver overload')
Exception: hyperdriver overload
```

`raise` 可接异常类或实例；提供消息可增加上下文。

> [!warning] 版本说明
> Python 2 有独立 `exceptions` 模块；Python 3 的内置异常可从 `builtins` 访问。业务代码应抛具体异常，而非一律 `Exception`。

##### 8.2.2 自定义异常类

```python
class SomeCustomException(Exception): pass
```

自定义应用错误通常继承 `Exception`，用类型表达调用方可采取的不同恢复策略。

> [!tip] 命名
> 真正错误类通常以 `Error` 结尾，并携带足以定位失败的领域字段。

#### 8.3 捕获异常

```python
try:
    print 1/0
except ZeroDivisionError:
    print 'Error'

try:
    print 1/0
except ZeroDivisionError:
    raise
```

无参数 `raise` 在当前处理器中重新抛出原异常并保留上下文。

> [!warning] 范围
> `try` 只包可能失败的最小语句，避免误捕同类型的编程错误。

#### 8.4 不止一个except子句

```python
try:
    print 1/0
except ZeroDivisionError:
     print 'ZeroDivisionError'
exception TypeError:
     print 'TypeError'
```

多个 `except` 从上到下匹配，具体类型应放在父类异常之前。

> [!warning] 原文代码笔误
> 第二个 `exception TypeError:` 应为 `except TypeError:`。

#### 8.5 用一个块捕捉两个异常

```python
try:
    print 1/0
except (ZeroDivisionError, TypeError, NameError):
     print 'Error'
```

元组表示多个异常类型共用同一处理逻辑。

> [!note] 选择
> 仅当恢复动作相同时合并捕获；需要不同提示或补偿时拆成多个分支。

#### 8.6 捕捉对象

```python
try:
    print 1/0
except (ZeroDivisionError, TypeError, NameError), e:
    print e
>>> integer division or modulo by zero
```

> [!warning] Python 3 对照
> Python 2 的 `except Types, e` 已淘汰；Python 3 写 `except Types as e:`。

#### 8.7 真正的全捕获

```python
try:
    print 1/0
except:
     print 'Error'
```

裸 `except` 还会捕获 `KeyboardInterrupt`、`SystemExit` 等 `BaseException` 子类。

> [!warning] 反例
> 常规应用应捕获具体异常或至多 `Exception`；不要阻止用户中断和正常退出。

#### 8.8 万事大吉

`else` 仅在 `try` 没抛异常时执行，可把成功路径与错误处理分开。

```python
try:
    print 'A'
except:
    print 'e'
else:
    print 'normal'

while True:
    try:
        x=input('first: ')
        y=input('second: ')
        value=x/y
        print 'x/y is', value
    except:
        print 'Invalid'
    else:
        break
```

> [!warning] 版本与安全
> 这是 Python 2，`input()` 会求值用户输入；现代代码应读取字符串、显式转换，并捕获 `ValueError`、`ZeroDivisionError`。

#### 8.9 finally

```python
x=None
try:
    x=1/0
finally:
    print 'clean'
    del x

try:
    1/0
except NameError:
    print 'Unknown'
else:
    print 'That went well'
finally:
    print 'Cleanning'
```

`finally` 无论是否匹配异常都执行，随后未处理异常继续传播。原文 traceback 中包含个人本机路径，笔记不重复该路径。

> [!warning] 易错点
> `finally` 中 `return` 会压制正在传播的异常；资源管理优先使用**上下文管理器**。

#### 8.10 异常和函数

```python
def faulty():
    raise Exception('error')
def ignore_exception():
    faulty()
def handle_exception():
    try:
        faulty()
    except:
        print 'Exception handled'
>>> handle_exception()
Exception handled
```

异常沿调用栈传播，直到遇到匹配处理器；未被调用的 `ignore_exception()` 名称并不意味着异常被忽略。

> [!note] 分层处理
> 底层补充技术上下文，上层结合业务决定重试、降级或提示用户。

#### 8.11 异常之禅

```python
try:
     obj.write
exception AttributeError:
     print 'The object is not writeable'
else:
     print 'The object is writeable'
```

这体现 EAFP：先尝试所需操作，失败再处理；与事先用 `hasattr` 检查的 LBYL 相对。

> [!warning] 原文代码问题
> `exception AttributeError:` 应为 `except AttributeError:`；仅访问 `obj.write` 不能保证其可调用，真正需求通常应尝试调用并只捕获与能力缺失相关的异常。

### 第9章 魔法方法、属性和迭代器（来源 A）

> [!abstract] 本章主线
> Python 数据模型通过特殊方法把对象接入构造、容器、属性访问和迭代协议；`property` 与方法装饰器在不改变调用接口的前提下控制行为。

> [!warning] 原文开头笔误
> 原文以 `__future__` 举“特殊命名的方法”例子，但 `__future__` 是模块名，不是特殊方法；典型**魔法方法**是 `__init__`、`__len__`、`__iter__` 等。

#### 9.1 准备工作

原文建议模块开头写 `__metaclass__=type` 以在 Python 2 使用新式类。

> [!warning] 版本说明
> Python 3 类默认继承 `object` 的新式模型，该声明已不需要。

#### 9.2 构造方法

实例化后自动调用 `__init__` 初始化对象状态，可接收参数与默认值。

```python
class FooBar:
    def __init__(self):
        self.somevar=42
f=FooBar()
print f.somevar
>>> 42

class FooBar:
    def __init__(self, value=42):
        self.somevar=value
f=FooBar('This is a arg')
print f.somevar
>>> This is a arg
```

> [!note] 精确术语
> `__new__` 创建实例，`__init__` 初始化已创建实例；日常常把后者简称“构造方法”，但两步并不相同。

##### 9.2.1 重写一般方法和特殊的构造方法

```python
class A:
   def Hello(self)
       print 'Hello, self'

class B:
    def Hello(self)
	     print 'Hello B, self'
>>> b = B()
>>> b.hello()
Hello B
```

子类重写 `__init__` 后，父类初始化不会自动执行；若父类负责建立必需属性，应显式调用。

> [!warning] 原文代码错误
> `A`、`B` 没有继承关系，方法定义缺冒号，且 `Hello` 与调用的 `hello` 大小写不一致。`Bird`/`SongBird` 片段也缺类声明冒号并有缩进错误；只能据文字理解重写概念。

##### 9.2.2 调用未绑定的超类构造函数

```python
class SongBird(Bird):
    def __init__(self):
	   Bird.__init__(self)
	   self.sound='sq'
```

直接通过类调用实例方法时不会自动绑定实例，所以必须显式传 `self`。

> [!warning] 维护性
> 硬编码父类名不适合协作式多重继承；现代代码优先 `super()`。

##### 9.2.3 使用super函数

```python
class SongBird(Bird):
    def __init__(self):
	   super(SongBird, self).__init__()
	   self.sound='sq'
```

`super` 按 MRO 调用下一实现，不只是“直接父类”。Python 3 可简写 `super().__init__()`。

> [!note] 多继承契约
> cooperative `super()` 要求继承链上的方法签名兼容且都继续调用 `super()`。

#### 9.3 成员访问

##### 9.3.1 基本的序列和映射规则

| 特殊方法 | 协议 |
|---|---|
| `__len__(self)` | 返回项目数；0 时对象通常为假 |
| `__getitem__(self,key)` | 读取键/索引 |
| `__setitem__(self,key,value)` | 写入键/索引 |
| `__delitem__(self,key)` | 删除键/索引 |

序列负索引通常解释为 `x[len(x)-n]` 对应位置，但自定义实现需要自行支持。

> [!warning] 契约
> `__len__` 必须返回非负整数；切片会把 `slice` 对象传给 `__getitem__`，不能只处理整数。

#### 9.5 属性

> [!warning] 未纳入源文件
> 本成员从 9.3 跳到 9.5，未提供 9.4。

##### 9.5.1 property函数

```python
__metaclass__=type
class Rectangle:
    def __init__(self):
        self.width=0
        self.height=0
    def setSize(self,size):
        self.width,self.height=size
    def getSize(self):
        return self.width, self.height
    size=property(getSize, setSize)

r=Rectangle()
r.size=150,100
print r.width
```

`property(getter, setter)` 把方法包装为属性协议，调用方可写 `r.size` 而不显式调用 get/set。

> [!tip] 现代惯用法
> 通常用 `@property` 与 `@size.setter`，并在 setter 中集中验证不变量。

##### 9.5.2 静态方法和类成员方法

```python
__metaclass__=type

class MyClass:
    def smeth():
        print 'static method'
    smeth = staticmethod(smeth)

    def cmeth(cls):
        print 'class method',cls
    cmeth=classmethod(cmeth)
>>> MyClass.smeth()
static method
>>> MyClass.cmeth()    
class method <class '__main__.MyClass'>
```

装饰器等价写法：

```python
__metaclass__=type

class MyClass:
	@staticmethod
    def smeth():
        print 'static method'
    
	@classmethod
    def cmeth(cls):
        print 'class method',cls
```

静态方法无隐式首参；类方法自动接收 `cls`，常用于替代构造器或类级行为。

> [!warning] 原始缩进
> 第二段混用 Tab/空格，按原文保留；实际运行需统一缩进。

##### 9.5.3 __getattr__、__setattr__和它的朋友们

- `__getattribute__`：每次属性读取都会经过。
- `__getattr__`：常规查找失败后调用。
- `__setattr__`：属性赋值时调用。
- `__delattr__`：属性删除时调用。

```python
class Rectangle:
    def __init__(self):
        self.width=0
        self.height=0
    def __setattr__(self, name, value):
        if name=='size':
            self.width, self.height=value
        else:
            self.__dict__[name]=value
    def __getattr__(self,name):
        if name == 'size':
            return self.width, self.height
        else:
            raise AttributeError
```

> [!warning] 无限递归
> 在 `__setattr__` 内再次普通赋值会重新触发自身；示例写 `self.__dict__[name] = value` 绕开。更稳妥的底层方式是 `object.__setattr__(self, name, value)`。

#### 9.6 迭代器

##### 9.6.1 迭代器规则

可迭代对象实现 `__iter__`；迭代器还实现取下一项协议，耗尽时抛 `StopIteration`。

```python
class Fibs:
     def __init__(self):
	    self.a=0
		self.b=1
	 def next(self):
	    self.a, self.b=self.b,  self.a+self.b
	 def __iter__(self):
	    return self
>>> fibs=Fibs()
>>> for f in fibs:
	    if f>1000:
		   print f
		   break
>>> it = iter([1,2,3])
>>> it.next
1
>>> it.next
2
```

> [!warning] 原文代码问题与版本
> `Fibs.next()` 缺少 `return self.a` 且缩进无效；`it.next` 少了调用括号。Python 3 迭代器实现 `__next__()`，使用内置 `next(it)`。

##### 9.6.2 从迭代器得到序列

```python
class TestIterator:
    value=0
    def next(self):
        self.value += 1
        if self.value > 10: raise StopIteration
        return self.value
    def __iter__(self):
        return self
ti=TestIterator()
print list(ti)
>>> [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

`list(iterator)` 消费迭代器直到停止；再次迭代同一对象通常为空。

> [!warning] 共享状态
> `value=0` 是类属性，但第一次 `self.value += 1` 会在实例上建立遮蔽属性；写在 `__init__` 中更清晰。

#### 9.7 生成器

生成器是用普通函数语法定义的**迭代器**，由 `yield` 暂停并产出值。

##### 9.7.1 创建生成器

```python
nested=[[1,2], [3,4], [5]]
def flatten(nested):
  for sublist in nested:
    for element in sublist:
	    yield element
for num in flatten(nested):
    print num
>>> list(flatten(nested))
[1,2,3,4,5]
```

调用生成器函数只返回生成器对象；每次请求下一值时运行到 `yield`，状态冻结，恢复后继续；`return` 表示结束。

> [!note] 两层概念
> “生成器函数”是含 `yield` 的定义；“生成器迭代器”是调用它得到的对象。

##### 9.7.4 生成器方法

`send(value)` 恢复生成器并让暂停处的 `yield` 表达式得到该值；首次执行前通常只能 `next()` 或 `send(None)`。`throw()` 向生成器内部注入异常，`close()` 请求终止。

```python
def repeater(value)
   while True:
       new=(yield value)
	   if new is not None: value = new
r=repeater(42)   
r.next()
42
r.send("Hello, World")
"Hello, Wolrd"
```

> [!warning] 原文缺失与代码错误
> 9.7.1 后直接到 9.7.4，未提供 9.7.2、9.7.3。`def repeater(value)` 缺冒号且缩进错误；输出 `Wolrd` 是 `World` 的笔误；Python 3 使用 `next(r)`。

### 第10章 标准库（来源 A）

> [!abstract] 本章主线
> 模块与包建立复用边界；`sys`/`os` 接入运行环境，集合、堆、双端队列提供核心数据结构，`time`、`random`、`shelve`、`re` 覆盖常见系统任务。

> [!warning] 未纳入源文件
> 本成员有 10.1、10.2、10.3.1、10.3.2、10.3.4～10.3.8，未提供 10.3 与 10.3.3。

#### 10.1 模块

##### 10.1.1 模块是程序

```python
# hello.py
print "Hello, World!"
>>> import sys
>>> sys.path.append('c:/python')
>>> import hello
Hello, world!
>>> import hello
>>> hello=reload(hello)
Hello, world!
```

模块首次导入时执行顶层代码并缓存；再次导入通常复用缓存。重载模块不会把已创建实例自动升级为新类实例。

> [!warning] 原文不准确与版本
> `.pyc` 是字节码缓存，不应简单称“与平台无关”；Python 3 用 `importlib.reload(module)`。修改 `sys.path` 只适合临时实验，不是正式打包方案。

##### 10.1.2 模块用于定义

```python
# hello2.py
def hello():
   print "Hello, World"
>>> import hello2
>>> hello2.hello()
Hello, world!
```

导入会执行模块顶层代码，所以测试入口需守卫：

```python
#hello4.py
def hello():
   print "Hello, World"
# test
def test():
  hello()
if __name__ == '__main__': test()
```

> [!note] `__name__`
> 直接运行模块时为 `'__main__'`，被导入时为模块名；守卫可避免测试/命令逻辑在导入时执行。

##### 10.1.3 让你的模块可用

`sys.path` 是解释器搜索模块的目录序列；原文通过 `pprint.pprint(sys.path)` 查看，并建议把第三方模块放到 `site-packages` 或配置 `PYTHONPATH`。

> [!warning] 工程建议
> 不要手工复制项目源码到解释器目录；应建立虚拟环境并用包管理器以 editable/normal install 安装。原文 Windows `set PYTHONPATH=%PYTHONPATH%:C:\python` 使用了类 Unix 冒号，Windows 路径列表通常以分号分隔；Linux 示例 `-/python` 也疑似 `/python` 的笔误。

##### 10.1.4 包

原文目录结构：

```text
~/python/                         PYTHONPATH中的目录
~/python/drawing/                 包目录(drawing包)
~/python/drawing/__init__.py      包代码(drawing模块)
~/python/drawing/colors.py        colors模块
~/python/drawing/shapes.py        shapes模块
```

```python
import constants
print constants.PI
import drawing
import drawing.colors
from drawing import shapes
```

> [!warning] 版本说明
> 原文称包必须含 `__init__.py`，适用于传统包；Python 3.3+ 还支持无该文件的 namespace package。

#### 10.2 探究模块

##### 10.2.1 模块中有什么

```python
>>> import copy
>>> print dir(copy)
['Error', 'PyStringMap', '_EmptyClass', '__all__', '__builtins__', 。。。
>>> [n for n in dir(copy) if not n.startswith('_')]
['Error', 'PyStringMap', 'copy', 'deepcopy', 'dispatch_table', 'error', 'name', 't']
>>> copy.__all__
['Error', 'copy', 'deepcopy']
from copy import *
from copy import PyStringMap
```

`dir(module)` 列出属性名；前导下划线通常表示非公共；`__all__` 控制 `from module import *` 的公开集合。

> [!warning] 原文计数笔误
> `copy.__all__` 示例列出 3 个名称，原文却称“4 个函数”。`dir()` 结果随 Python 版本变化。

##### 10.2.2 help

```python
>>> help(copy.copy)
>>> print copy.__doc__
>>> print copy.__file__
```

`help` / `__doc__` 查看文档，`__file__` 查看模块来源路径（某些内建模块可能无普通源码路径）。

> [!tip] 排查导入
> 模块名称冲突时同时检查 `module.__file__` 与 `sys.path`，确认实际加载位置。

##### 10.3.1 sys

| 名称 | 作用 |
|---|---|
| `argv` | 命令行参数，首项通常是脚本名 |
| `exit([arg])` | 请求退出并设置状态/消息 |
| `modules` | 已加载模块名到模块对象的映射 |
| `path` | 模块搜索路径 |
| `stdin/stdout/stderr` | 标准输入、输出、错误流 |

> [!warning] 原文参数名
> `sys.exit([argv])` 中通常写 `arg` 或状态码，不是专指 `argv`。

##### 10.3.2 os

- `os.environ`：环境变量映射。
- `os.system(command)`：交给 shell 执行命令。
- `os.sep` / `os.pathsep` / `os.linesep`：路径、路径列表、行分隔符。
- `os.urandom(n)`：返回 n 个随机字节。

> [!warning] 安全与可移植性
> 拼接外部输入后交给 `os.system` 有命令注入风险；现代代码优先 `subprocess.run([...], check=True)` 参数列表。原文浏览器路径示例拼写、转义不稳定，不应照搬。

##### 10.3.4 集合、堆和双端队列

**集合**：唯一、可变、元素需可哈希；支持并、交、差、对称差。

```python
>>> set([0,1,2,3,0,1,2,3,4,5])
set([0, 1, 2, 3, 4, 5])
>>> a=set([1,2,3]); b=set([2,3,4])
>>> a|b
set([1, 2, 3, 4])
>>> c=a&b
>>> c.issubset(a)
True
>>> a-b
set([1])
>>> a^b
set([1, 4])
>>> a.copy() is a
False
>>> a.add(set())
TypeError: unhashable type: 'set'
>>> a.add(frozenset())
```

**堆**：`heapq` 在列表上维护最小堆。

| API | 作用 |
|---|---|
| `heappush(heap,x)` | 入堆，$O(\log n)$ |
| `heappop(heap)` | 弹最小值，$O(\log n)$ |
| `heapify(list)` | 原地建堆，$O(n)$ |
| `heapreplace(heap,x)` | 先弹最小再压入 |
| `nlargest/nsmallest` | 取最大的/最小的 n 项 |

```python
>>> from heapq import *
>>> from random import shuffle
>>> data=range(10)
>>> shuffle(data)
>>> heap=[]
>>> for n in data:
	heappush(heap,n)
>>> heappush(heap, 0.5)
>>> heap=[5,8,0,3,5,6,9,1,4,2]
>>> heapify(heap)
>>> heapreplace(heap, 0.5)
0
```

**双端队列**：两端追加/弹出均高效。

```python
>>> from collections import deque
>>> q=deque(range(5))
>>> q.append(5)
>>> q.appendleft(6)
>>> q
deque([6, 0, 1, 2, 3, 4, 5])
>>> q.pop()
5
>>> q.popleft()
6
>>> q.rotate(-1)  // 旋转元素(将他们左移或右移，使头尾相连)
>>> q.rotate(2)
```

> [!warning] 原文错误
> `nlargest(n, iterable)` 返回最大的 **n 个元素**，不是“第 n 大元素”；最小堆父节点索引是 `(i-1)//2`，原文“i/2”不精确；`//` 注释非法。

##### 10.3.5 time

时间可表示为自 epoch 起的秒数或九字段 `struct_time`。`asctime` 格式化时间元组，`localtime` 按本地时区转换，`gmtime` 按 UTC 转换，`sleep` 暂停，`time` 返回当前 epoch 秒。

```python
>>> import time
>>> time.asctime()
'Sun Dec 18 09:12:53 2016'
>>> time.localtime(2)
time.struct_time(tm_year=1970, tm_mon=1, tm_mday=1, tm_hour=8, tm_min=0, tm_sec=2, tm_wday=3, tm_yday=1, tm_isdst=0)
>>> time.time()
1482023899.4400001
```

> [!warning] 原文笔误
> `time.gmttime` 应为 `time.gmtime`。Unix epoch 通常为 1970-01-01 UTC；原文称“每个平台开始时间不同”，使用时仍应查平台/API约定。

##### 10.3.6 random

| 函数 | 结果 |
|---|---|
| `random()` | $0\le n<1$ 浮点数 |
| `getrandbits(k)` | k 个随机位组成的非负整数 |
| `uniform(a,b)` | 区间浮点数（端点语义受舍入影响） |
| `randrange(start,stop,step)` | 从 range 取一项 |
| `choice(seq)` | 随机一项 |
| `shuffle(seq)` | 原地打乱 |
| `sample(population,k)` | 不重复抽取 k 项 |

> [!warning] 安全边界
> `random` 不适合密码、令牌；安全随机使用 `secrets`。原文 `chocie`、`原地指定序列` 分别应为 `choice`、原地打乱序列。

##### 10.3.7 shelve

`shelve.open(path)` 返回类似字典的持久化对象；应关闭或使用 `with`。默认读取值时常反序列化出副本，嵌套原地修改不会自动写回：

```python
>>> import shelve
>>> s=shelve.open('test.dat')
>>> s['x']=['a','b','c']
>>> s['x'].append('d')
>>> s['x']
['a', 'b', 'c']
>>> temp=s['x']
>>> temp.append('d')
>>> s['x']=temp
>>> s['x']
['a','b','c','d']
```

`writeback=True` 缓存已访问对象并在关闭时回写，代价是内存与关闭时间。

> [!warning] 安全边界
> `shelve` 通常基于 pickle，不应打开不可信文件；它也不适合并发写与复杂数据库需求。

##### 10.3.8 re

| API | 作用 |
|---|---|
| `compile(pattern, flags)` | 编译可复用 Pattern |
| `search` | 任意位置找首个匹配 |
| `match` | 只从开头匹配 |
| `split` | 按模式分割 |
| `findall` | 返回全部非重叠匹配 |

```python
>>> some_text='aplha,beta,,,,gama delta'
>>> re.split('[, ]+', some_text)
['aplha', 'beta', 'gama', 'delta']
>>> re.split('[, ]+', some_text, maxsplit=2)
['aplha', 'beta', 'gama delta']
>>> re.split('[, ]+', some_text, maxsplit=1)
['aplha', 'beta,,,,gama delta']
>>> pat='[a-zA-Z]+'
>>> text='"hm,...Err--are u sure?" he said.'
>>> re.findall(pat, text)
['hm', 'Err', 'are', 'u', 'sure', 'he', 'said']
```

> [!warning] 原文拼写
> `aplha`、`gama` 是原示例文本，不在笔记中擅自修正。正则解析复杂语法容易出错，应优先专用解析器。

### 第11章 文件（来源 A）

> [!abstract] 本章主线
> 文件对象是带位置的流：打开时确定模式/编码/缓冲，读写推进位置，关闭负责刷新资源；文件本身也是逐行可迭代对象。

#### 11.1 打开文件

`open(name[, mode[, buffering]])` 接收文件名、模式与缓冲设置；读取不存在文件会抛异常。原文示例含个人本机目录，笔记以占位符替代路径：

```python
>>> f=open(r'<本地路径>')
Traceback (most recent call last):
IOError: [Errno 2] No such file or directory: '<本地路径>'
```

> [!warning] 现代接口
> Python 3 文本文件应明确 `encoding=`；异常类通常是 `FileNotFoundError`（`OSError` 子类）。

##### 11.1.1 文件模式

| 模式 | 语义 |
|---|---|
| `r` | 读取，文件必须存在 |
| `w` | 写入，存在则截断 |
| `a` | 追加，从末尾写 |
| `b` | 二进制，可与其他模式组合 |
| `+` | 允许读写，可与 `r/w/a` 组合 |

> [!warning] 数据风险
> `w` 会立刻截断已有文件；选择模式前先确认是覆盖、追加还是原地更新。

##### 11.1.2 缓冲

原文说明：`buffering=0` 无缓冲，`1` 使用缓冲，大于 1 指定字节大小，负数使用默认策略。

> [!warning] 精确语义
> Python 3 中 `0` 仅允许二进制模式；`1` 在文本模式表示行缓冲。缓冲策略受文件类型与运行环境影响。

#### 11.2 基本方法

##### 11.2.1 读和写

`read(size)` 从当前位置最多读取指定数量；`write(text)` 从当前位置写入，是否覆盖或追加由模式和当前位置决定。

```python
>>> f=open(r'<本地路径>','w');
>>> f.write('Hello')
>>> f.close()
>>> f=open(r'<本地路径>','r');
>>> f.read(4)
'Hell'
```

> [!warning] 原文不准确
> `write()` 不总是“追加到已存在部分后面”；`w` 模式会先截断，`r+` 可从当前位置覆盖，只有 `a` 强制追加。

##### 11.2.2 管式输出

```python
# somescript.py
import sys
text = sys.stdin.read()
words = text.split()
wordcount=len(words)
print 'wordcount: ', wordcount
```

```text
cat somefile.txt | python somescript.py
```

`seek(offset, whence)` 移动位置：`whence=0` 从头，1 从当前，2 从末尾；`tell()` 返回当前位置。

```python
>>> f=open(r'd:\aa.txt', 'w')
>>> f.write('01234567890123456789')
>>> f.seek(5)
>>> f.write('Hello, World')
>>> f=open(r'd:\aa.txt')
>>> f.read()
'01234Hello, World789'
>>> f.read(3)
'012'
>>> f.read(2)
'34'
>>> f.tell()
5L
```

> [!warning] 二进制定位
> 文本模式下任意非零相对 seek 受编码/实现限制；处理字节偏移应使用二进制模式。`5L` 是 Python 2 长整数显示。

##### 11.2.3 读写行

- `readline(size)` 读取一行，通常包含末尾换行；`size` 限制最大读取量。
- `readlines()` 把所有行读成列表。
- `writelines(strings)` 不自动添加换行，调用方需让每项自带正确换行符。

> [!warning] 大文件
> `readlines()` 会物化全部行；逐行迭代文件更节省内存。

##### 11.2.4 关闭文件

```python
try:
  // write data
finally:
  file.close()

with open('somefile.txt') as somefile:
  do_something(somefile)
```

`with` 在正常与异常路径都关闭文件；`flush()` 把 Python 缓冲推给底层，但不必然等同持久写入物理介质。

> [!warning] 原文代码问题
> `// write data` 不是 Python 注释。不要依赖解释器退出或临时对象析构关闭文件；使用**上下文管理器**。

#### 11.3 对文件内容进行迭代

```python
def process(string):
   print 'Processing:', string
```

##### 11.3.1 按字节处理

```python
f=open(filename)
char = f.read(1)
while char:
   process(char)
   char = f.read(1)
f.close()
```

> [!warning] 字符 vs 字节
> 文本模式 `read(1)` 读取一个字符，二进制模式才读取一个字节；原文将二者并称不够精确。

##### 11.3.2 按行操作

```python
f=open(filename)
while True:
   line = f.readline()
   if not line: break
   process(line)
f.close()
```

EOF 时 `readline()` 返回空字符串；普通空行通常返回 `'\n'`，不会误判为 EOF。

> [!tip] 简化
> 直接 `for line in file:` 更清晰，并配合 `with` 自动关闭。

##### 11.3.3 读取所有内容

```python
f = open(filename)
for char in f.read():
   process(char)
f.close()

f=open(filename)
for line in f.readlines(): 
	process(line)
f.close()
```

小文件可整体读取；大文件不要先 `read()` / `readlines()` 再迭代。

> [!note] 内存模型
> 流式迭代约保持单行内存；整体读取占用与文件大小同阶。

##### 11.3.4 使用fileinput实现懒惰行迭代

```python
import fileinput
for line in fileinput.input(filename):
	process(line)
```

`fileinput` 可逐行处理一个或多个输入源，按需读取。

> [!warning] 资源生命周期
> 若不使用上下文协议，应显式关闭 `fileinput` 输入对象。

##### 11.3.5 文件迭代器

```python
f = open(filename)
for line in f:
   process(line)
f.close()

for line in open(filename):
   process(line)

import sys
for line sys.stdin:
	process(line)

>>> lines=list(open('somefile.txt'))
>>> lines
['First line\n', 'Second line\n', ...]
>>> first,second,third=open('somefile.txt')
```

> [!warning] 原文错误与实践
> `for line sys.stdin:` 缺少 `in`。原文称只读文件可不关闭并不稳妥；仍应使用 `with open(...) as f:`。固定三个变量解包要求文件恰好三行，否则抛 `ValueError`。

### 第13章 数据库支持（来源 A）

> [!abstract] 本章主线
> Python DB-API 2.0 用统一模块元数据、连接、游标和参数绑定抽象关系数据库；事务边界与 SQL 参数化是核心。

> [!warning] 未纳入源文件
> 本成员未提供第 12 章；第 13 章中缺 13.1.1、13.1.2、13.2，仅保留 13.1、13.1.3、13.1.4、13.2.1。

#### 13.1 全局变量

符合 DB-API 的模块公开：

| 变量 | 含义 |
|---|---|
| `apilevel` | DB-API 版本，常为 `'2.0'` |
| `threadsafety` | 0～3，表示模块/连接/游标可共享等级 |
| `paramstyle` | SQL 参数占位风格 |

`paramstyle` 常见值：`format`（`%s`）、`pyformat`（`%(name)s`）、`qmark`（`?`）、`numeric`（`:1`）、`named`（`:name`）。

> [!warning] SQL 参数不是字符串拼接
> 占位符由驱动解释，参数必须作为 `execute(sql, params)` 的独立实参传入；不要用 `%` 或 f-string 拼接用户值。

##### 13.1.3 连接和游标

`connect()` 常接收 DSN、用户、密码、主机、数据库名；连接提供 `close()`、`commit()`、`rollback()`、`cursor()`。关闭含未提交事务的连接通常回滚，但应显式管理事务。

> [!note] 事务步骤
> 连接 → 创建 cursor → 参数化执行 → 成功 `commit`；失败 `rollback`；最终关闭 cursor/connection。

##### 13.1.4 类型

DB-API 构造类型包括 `Date(year,month,day)`、`Time(hour,min,sec)`、`Timestamp(y,mon,d,h,min,s)`、`DateFromTicks(ticks)` 等，供驱动跨数据库表达日期时间。

> [!warning] 时区
> 这些接口本身不自动解决时区与夏令时；持久化前应明确 UTC、offset-aware 与本地展示策略。

##### 13.2.1 入门

原文 SQLite 流程：

```python
>>> import sqlite3
>>> conn = sqllite3.connect('somedatabase.db')
>>> curs = conn.cursor()
>>> conn.commit()/rollback()
curs = conn.cursor()
curs.execute('''create table food(...)''')
query = 'INSERT INTO food VALUES(?,?,?...)'
for line in open('ABBERV.txt'):
	fields = line.split('^')
	val = [convert(f) for f in fields[:field_count]]
	curs.execute(query, val)
```

查询示例：

```python
curs = conn.cursor()
query = 'SELECT * FROM food WHERE %s' % sys.argv[1]
curs.execute(query)
names = [f[0] for f in curs.description]
for row in curs.fetchall():
	for pair in zip(names, row):
		print '%s: %s' % pair
```

> [!warning] 原文代码与安全问题
> `sqllite3` 应为 `sqlite3`；`conn.commit()/rollback()` 不是合法的二选一语句；`?` 数量必须与列数/参数数一致。查询把 `sys.argv[1]` 直接拼进 SQL，存在 **SQL注入** 风险，必须使用参数绑定或白名单构造允许的条件。

### 第14章 少数几个网络设计模块（来源 A）

> [!abstract] 本章主线
> 网络服务从原始 socket 的 bind/listen/accept 开始，可用 SocketServer 封装请求处理，再以 fork、线程或 `select/poll` 服务多个连接。

> [!warning] 未纳入源文件
> 本成员从 14.1.1 开始，未提供 14.1 总述。

##### 14.1.1 Socket模块

原文服务器：

```python
import socket
s = socket.socket()
host = socket.gethostname()
port = 1234
s.bind((host, port))  // 地址是元组
s.listen(5)  // 定义服务器未处理连接的长度(即允许排队等待的连接数目，这些连接在停止接收之前等待接收)
while True:
   c, addr = s.accept() // 返回值是(client, address)的元组
   print 'Got connection from', addr
   c.send('Thank you for connecting')
   c.close()
```

流程：创建 socket → 绑定 `(host, port)` → `listen(5)` 建立监听队列 → `accept()` 阻塞等待连接 → `send` → 关闭客户端连接。

> [!warning] 版本与健壮性
> `//` 不是 Python 注释；Python 3 `send` 需要 bytes，如 `b'...'`，且 `send()` 可能只发送部分内容，完整发送用 `sendall()`。服务器 socket 也应最终关闭。

##### 14.1.2 urllib和urllib2模块

```python
>>> from urllib import urlopen
>>> webpage = urlopen('http://www.python.org') // 只读
urlretrieve('http://...', 'c:\test.html')
```

`urlopen` 返回类文件响应，支持 `read`、`readline`、迭代与关闭；`urlretrieve` 返回 `(filename, headers)` 并可指定本地文件名。

> [!warning] Python 3 与安全
> Python 3 将接口重组到 `urllib.request` 等模块；`urllib2` 不再存在。真实下载必须设置超时、限制响应体、校验状态/内容类型，并谨慎处理重定向和目标路径。

#### 14.2 SocketServer和它的朋友们

原文列出 `TCPServer`、`UDPServer`、`UnixStreamServer`、`UnixDatagramServer`：

```python
from SocketServer import TCPServer, StreamRequestHandler // 请求处理程序
class Handler(StreamRequestHandler):  // StreamRequestHandler的子类
	def handle(self):
	   addr = self.request.getpeername()
	   print addr
	   self.wfile.write('thanks')  // self.wfile用于写入，self.read用于读取
server = TCPServer(('',1234), Handler)
server.serve_forever();
```

> [!warning] 原文错误与版本
> Python 3 模块名为 `socketserver`；`//` 注释非法；读取流属性应为 `self.rfile`，不是 `self.read`；写入通常需要 bytes。

#### 14.3 多连接

- fork：每个客户端由子进程处理，父进程继续监听；Windows 不提供 Unix 式 `fork` 语义。
- thread：共享进程内存，需同步。
- async I/O：只调度当前可读写连接，避免每连接一线程/进程。

> [!note] 选型
> 进程隔离强但开销大；线程适合阻塞 I/O；事件驱动适合大量连接，但要求非阻塞协议处理。

##### 14.3.1 使用SocketServer进行分叉和线程处理

```python
from SocketServer import TCPServer, ForkingMixIn, StreamRequestHandler
class Server(ForkingMixIn, TCPServer): pass
class Handler(StreamRequestHandler):
	def handle(self):
	   addr = self.request.getpeername()
	   print addr
	   self.wfile.write('thanks')  
server = Server(('',1234), Handler)
server.serve_forever()
```

线程版只替换 mixin：

```python
from SocketServer import TCPServer, ThreadingMixIn, StreamRequestHandler
class Server(ThreadingMixIn, TCPServer): pass
class Handler(StreamRequestHandler):
	def handle(self):
	   addr = self.request.getpeername()
	   print addr
	   self.wfile.write('thanks')  
server = Server(('',1234), Handler)
server.serve_forever()
```

> [!warning] 生命周期
> 生产服务还需地址复用、请求超时、最大并发、异常隔离和优雅关闭；示例只展示并发模型。

##### 14.3.2 带有select和poll异步I/O

`select(reads, writes, errors[, timeout])` 返回三个就绪子集；无超时一直阻塞，`timeout=0` 不阻塞。原文 `select` 示例：

```python
import socket, select
s = socket.socket()
host = socket.gethostname()
port = 1234
s.bind((host, port))
s.listen(5)
inputs=[s]
while True:
	rs,ws,es = select.select(inputs, [], [])
	for r in rs:
		if r is s:
			c, addr = s.accept()
			print 'Got connection from', addr
			inputs.append(c)
		else:
			try:
				data = r.recv(1024)
				disconnected = not data
			except socket.error:
				disconnected=True
			if diconnected: 
				print r.getpeername(), 'disconnected'
				inputs.remove(r)
			else:
				print data
```

`poll()` 注册 fd，返回 `(fd,event)`，事件是位掩码，用 `&` 测试：

```python
import socket, select
s = socket.socket()
host = socket.gethostname()
port = 1234
s.bind((host, port))
fdmap = {s.fileno(): s}
s.listen(5)
p=select.poll()
p.register(s)
while True:
	events=p.poll()
	for fd,event in events:
		if fd in fdmap:
			c, addr = s.accept()
			print 'Got connect from', addr
			p.register(c)
			fdmap[c.fileno()] = c
		elif event & select.POLLIN: // POLLIN事件是读取来自文件描述符的数据
			data = fdmap[fd].recv(1024)
			if not data:  
				print fdmap[fd].getpeername(), 'disconnected'
				p.unregister(fd)
				del fdmap[fd]
		else:
			print data
```

> [!warning] 原文代码缺陷
> `diconnected` 拼写与 `disconnected` 不一致；poll 示例用 `if fd in fdmap` 会对所有已注册客户端也进入 `accept()` 分支，监听 socket 应以 `fd == s.fileno()` 识别；`else: print data` 还可能引用未赋值变量。`poll` 的平台支持应查当前运行环境，不能简单视为所有 UNIX 独占能力。

### 第15章 线程和进程（来源 A）

> [!abstract] 本章主线
> `threading` 在同一进程中共享内存，适合 I/O 并发；`multiprocessing` 用进程绕开传统 CPython **GIL** 的 CPU 并行限制；`subprocess` 管理外部程序。

#### 15.1 线程

创建线程有两种方式：把函数作为 `threading.Thread(target=...)` 的目标，或继承 `threading.Thread` 并重写 `run()`。

> [!warning] 语料缺失
> 本节多次写“Eg”，但抽取结果没有保留示例代码，因此不补造原示例。

##### 15.1.1 用threading.Thread直接在线程中运行函数

启动多个线程后由操作系统调度，输出可能交错；`start()` 创建并启动新线程，直接调用 `run()` 不会创建新线程。

> [!note] 核心区别
> `Thread(target=func).start()` 才进入并发执行；`func()` 或 `thread.run()` 只是当前线程中的普通调用。

##### 15.1.2 通过继承threading.Thread来创建线程

子类重写 `run()`；若重写 `__init__()`，先调用 `super().__init__()` 初始化线程内部状态，再调用 `start()`。

> [!warning] 生命周期
> 一个 Thread 实例只能启动一次；重复 `start()` 会抛 `RuntimeError`。

##### 15.1.3 线程类Thread使用

| API | 作用 |
|---|---|
| `join()` | 当前线程等待目标线程结束 |
| `is_alive()` | 查询线程是否仍运行 |
| `name` | 线程名 |
| `daemon` | 是否为守护线程 |
| `Lock` | 不可重入互斥锁 |
| `RLock` | 同一线程可重复获取的锁 |
| `Event` | `set/clear/wait` 管理线程间信号 |

> [!warning] 原文版本与拼写
> 方法名是 `join()` 不是 `Join()`；`isAlive()` 是旧名，现代 Python 使用 `is_alive()`；Event 的 `wait()` 阻塞到标志为 True（或超时），原文“至治True”为笔误。

> [!tip] 锁的惯用法
> 用 `with lock:` 保证异常路径也释放锁；只保护共享不变量所需的最小临界区。

#### 15.2 进程

传统 CPython 中，同一解释器的 GIL 限制 CPU-bound Python 线程并行执行字节码；`multiprocessing` 把任务放入独立进程，可利用多核，但需承担进程创建、序列化与通信成本。

> [!warning] 精确边界
> GIL 不意味着进程“只能在一个处理器上运行”的所有代码都成立：C 扩展可释放 GIL，I/O 线程也能并发等待。

##### 15.2.1 进程基础

`subprocess` 创建外部进程并管理标准输入、标准输出和标准错误，可替代 `os.system`、旧 `os.spawn*` 与旧式 `popen` 接口。

> [!warning] 安全
> 不可信参数应以参数列表传给 `subprocess`，避免 `shell=True` 与字符串拼接造成命令注入。

##### 15.2.2 用Popen类创建进程

高层辅助函数底层基于 `Popen`；直接使用可控制 stdin/stdout/stderr 管道。`communicate()` 发送输入并读取输出与错误，同时等待进程结束。

> [!warning] 原文表述修正
> `communicate()` 负责与**一个 Popen 子进程**通信，并不直接替你建立“多个进程的管道线”；多进程管道仍需把前一进程 stdout 显式接到后一进程 stdin。

## 来源 B：《Python 核心编程》

### 第2章 Python起步（来源 B）

> [!abstract] 本章主线
> 该成员仅保留 Python 语句排版和极少量语言简介，内容明显截断；可确认重点是缩进、注释、断行和语言特征入口。

#### 2.1 Python语句基础

- 缩进定义函数、类与控制结构的代码块；同一级保持一致。
- 推荐每层 4 个空格，不混用 Tab 与空格。
- 通常一行一条语句，不需要分号；虽可用分号同行书写，也可把单语句写在冒号后，但不利于维护。
- 长语句可用反斜杠续行，反斜杠后不能有其他字符；现代代码优先括号内隐式续行。

> [!warning] 原文乱码
> “控制讵”“同一级代”应为抽取/录入错误；结合上下文只能确认其讨论控制语句和同级代码。原文声称存在“下面的代码”，但代码未被抽取。

#### 1.1 Python是什么

原文仅留下空编号“1、”与“2、Python特征：”，没有具体正文。

> [!warning] 编号与内容缺失
> 本成员名为第2章，却在 2.1 后出现 1.1；该段既编号错位又严重缺失，无法据此补写 Python 特征。

### 第3章 Python数据类型（来源 B）

> [!abstract] 本章主线
> 从字符串、整数、浮点数和转换函数，扩展到列表、元组、字典及统一序列操作；本成员多处只剩标题，需明确标记信息不足。

#### 3.1 简单数据类型

##### 3.1.1 字符串(str)

- 可用单引号、双引号、三单引号或三双引号。
- 支持不可见/转义字符、按索引取字符。
- 三引号可跨行；普通引号内换行需转义或显式拼接。
- `+` 连接，`*` 重复。

> [!warning] 原文缺失
> 原文写“常见转义字符”“字符串处理函数”，但未给出清单或示例，不能补作其原始内容。

##### 3.1.2 整数

原文仅说明可用不同进制书写，形式概括为 `0 + 进制标识 + 数字`，随后“运算符”内容缺失。

> [!warning] 信息不足
> 未给出各前缀和运算符；且该表述明显带旧版本语境，不能据此推断具体语法。

##### 3.1.3 浮点数

原文只有“几种写法”提示，实际写法未抽取。

> [!warning] 信息不足
> 无法从语料还原普通小数、科学计数法等原示例。

##### 3.1.4 类型转换

原文只保留“字符串 `23.1` 不能转换为整数”的结论，转换函数清单缺失。

> [!note] 可确认结论
> `int('23.1')` 不能直接按整数字符串解析，会抛 `ValueError`；不能据此补写原文未提供的完整函数表。

#### 3.2 字符串进阶

##### 3.2.1 原始字符串

raw string 以前缀 `r`/`R` 标记，减少反斜杠转义；仍不能以奇数个反斜杠结束。

> [!warning] 原文反斜杠显示疑有转义丢失
> “需要两个 `\` 时写成 `\\\`”在抽取文本中无法可靠判断原始反斜杠数量，应以“不以奇数反斜杠结束”的语法规则复习。

##### 3.2.2 格式化字符串

原文仅留下“使用 `%`”，没有格式符示例。

> [!info] 语料缺失
> 本节无法提炼更具体的格式参数；参见来源 A 的 3.2。

#### 3.3 标识符与赋值号

##### 3.3.1 标识符

标识符区分大小写；首字符必须是字母或下划线，后续可含字母、数字、下划线。

> [!warning] 原文不精确
> 原文称后续可跟“0个或多个非空格字符”，范围过宽；运算符、标点等并非都可用于标识符。

#### 3.4 Python数据结构类型

##### 3.4.1 列表

列表以 `[]` 表示、逗号分隔，可含异构对象和嵌套列表，并可按索引访问；列表可变。

> [!note] 核心考点
> 容器保存对象引用，不会自动深拷贝嵌套成员。

##### 3.4.2 元组

元组通常以 `()`/逗号构造，支持索引；创建后不能重新绑定槽位、增删项。

> [!warning] 可变成员
> 元组不可变不代表其引用的对象都不可变。

##### 3.4.3 字典

字典由 `{key: value}` 项组成，以键访问值。

> [!warning] 版本说明
> 原文称字典无序；Python 3.7+ 保证插入顺序，但仍不能像列表那样按整数位置索引。

#### 3.5 内置常量与逻辑运算符、比较运算符

`None` 表示“没有值”的单例；Python 支持链式比较，如 `a < b < c`，等价于两项比较且 `b` 只求值一次。

> [!warning] 原文缺失
> “常量”“运算符”列表均未完整抽取，只能保留上述明确结论。

##### 3.5.4 其他操作符

- `is` / `is not` 判断两侧是否引用同一对象。
- `in` / `not in` 判断成员关系。

> [!warning] 未纳入源文件
> 本成员未提供 3.5.1～3.5.3。

#### 3.6 序列

序列是按非负整数位置组织的有序集合，包括字符串、列表、元组。

##### 3.6.1 序列切片

`sequence[start:end:step]` 从 `start` 到 `end` 前一项，每隔 `step` 取值；本节第 1 条内容缺失。

> [!note] 记忆公式
> 切片左闭右开；正负步长决定遍历方向，`step=0` 非法。

##### 3.6.2 序列内置操作

> [!warning] 语料缺失
> 原文仅保留标题和空编号“1、”，没有可提炼内容。

### 第4章 控制语句（来源 B）

> [!abstract] 本章主线
> `if` 选择执行路径，`for` 消费可迭代对象，`while` 依条件重复，推导式把简单映射/过滤压缩为表达式。

#### 4.1 if

```python
if <条件>:
    <语句>

if <条件>:
    <语句1>
else:
    <语句2>

if <条件1>:
    <语句1>
elif <条件2>:
    <语句2>
else:
    <语句3>

<表达式1> if <条件> else <表达式2>
```

条件后必须有冒号；条件表达式只选择两个**表达式**之一，不是通用语句替代。

> [!warning] 原文大小写
> 原文写 `If`，Python 关键字区分大小写，必须是 `if`。

##### 4.1.2 if语句嵌套

缩进决定分支归属；嵌套层级也决定某个 `else` 与哪个 `if` 配对。

> [!warning] 未纳入源文件
> 本成员未提供 4.1.1。

#### 4.2 for语句

`for` 对列表、元组、字符串采用统一迭代协议；字典默认产生键，可用 `items()` 取得键值对。

> [!note] 关键抽象
> `for` 依赖 iterable，而非硬编码容器类型。

##### 4.2.3 for语句与range()函数

`range()` 产生左闭右开的整数序列/惰性范围，适合已知次数循环，也可用于索引访问。

> [!warning] 版本说明
> 原文称 `range()` 产生整数列表，适用于 Python 2；Python 3 返回可迭代 range 对象。

##### 4.2.4 for语句与内置迭代函数

| 工具 | 产出 |
|---|---|
| `enumerate(seq)` | `(index, item)`，编号从 0 开始 |
| `sorted(seq)` | 排序后的新列表 |
| `reversed(seq)` | 反向迭代器 |
| `zip(a,b,...)` | 并行配对元组，默认止于最短输入 |

> [!warning] 未纳入源文件
> 本成员未提供 4.2.1、4.2.2。

#### 4.3 用while执行循环

> [!warning] 语料缺失
> 只有标题，没有循环条件、终止方式或示例，无法进一步还原。

#### 4.4 推导或内涵

##### 4.4.1 推导基础

推导式从可迭代对象构造新容器；并非列表、元组、字典都使用同一语法：`[...]` 是列表推导，`{k:v ...}` 是字典推导，`(...)` 是生成器表达式。

> [!warning] 适用边界
> 原文建议“都应该尝试推导”，但复杂控制流或副作用应使用普通循环。

##### 4.4.2 推导进阶

推导式可增加尾部 `if` 过滤，只对满足条件的元素执行映射。

> [!note] 执行顺序
> 先迭代并判断过滤条件，再计算输出表达式；多层 `for` 按书写顺序嵌套。

### 第5章 自定义功能单元（来源 B）

> [!abstract] 本章主线
> 函数是最小功能单元；本章聚焦声明/调用、默认参数、可变参数、参数解包、对象共享语义与作用域。

#### 5.1 使用函数

##### 5.1.1 声明

用 `def` 声明函数，包含函数名、参数列表和函数体；Python 不要求在语法上声明参数与返回类型。

> [!warning] 语料缺失
> 原文写“Eg”，但未抽取示例代码。现代类型注解可表达预期类型，但默认不做运行时强制。

##### 5.1.2 调用函数

动态类型允许同一函数处理多种对象，只要这些对象支持函数内部所需操作；无需仅因类型不同而重载多个函数。

> [!warning] 语料缺失
> 原文引用“上述定义的 `tpl_sum`”，但其定义不在该成员中。

#### 5.2 深入函数

##### 5.2.1 默认值函数

参数可预设默认值，调用时省略便使用默认；无默认值参数必须位于普通默认参数之前。

> [!warning] 可变默认值
> 默认表达式在定义时只求值一次。不要用会被修改的空列表/字典作默认值；用 `None` 后在函数内创建。

##### 5.2.2 参数传递

多个默认参数中只想指定后面的某项时，按名称传递：`keyword=value`。

> [!note] 可读性
> 关键字实参能表达参数含义并解除顺序依赖，但参数名也因此可能成为公共 API。

##### 5.2.3 可变参数传递

- `*args` 把多余位置实参收集为元组。
- 星号参数后面的参数通常必须用关键字提供。
- `**kwargs` 把多余关键字实参收集为字典。

> [!warning] 原文措辞
> `**value` 不是固定名字，`value` 可替换为任意合法形参名，惯例是 `**kwargs`。不要用它隐式替代大量本应声明清楚的配置参数。

##### 5.2.4 拆解序列的函数调用

调用处 `*sequence` 展开为位置参数，`**mapping` 展开为关键字参数；数量、名称与重复绑定仍须符合函数签名。

> [!note] 对称关系
> 定义处 `*`/`**` 是收集，调用处 `*`/`**` 是展开。

##### 5.2.5 函数调用时参数的传递方法

- 整数、浮点、字符串、元组通常不可变；列表、字典可变。
- 函数形参与实参初始引用同一对象。
- 原地修改可变对象会影响调用者；给形参重新赋值不会重绑定调用者名称。
- 空列表默认参数会在调用之间共享修改。

> [!warning] 精确表述
> Python 不是“可变对象按引用、不可变对象按值”两套传递机制；统一是对象共享，差异来自对象可变性和所执行的操作。

#### 5.3 变量的作用域

原文列内置、全局、局部三层；完整名称解析还包含嵌套函数的 enclosing 层，即 LEGB。每次函数调用创建独立局部命名空间；局部同名绑定遮蔽外层。

> [!warning] 修改规则
> 函数可直接读取全局名称；要在函数内重新绑定全局名称需 `global`，修改嵌套外层绑定需 `nonlocal`。

#### 5.4 使用匿名函数

`lambda` 创建只包含一个表达式的匿名函数，也可绑定到变量或传给高阶函数。

> [!tip] 使用边界
> 一次性排序键等短行为适合 lambda；需名称、文档、语句或复用时使用 `def`。

#### 5.5 Python中常用内建函数

> [!warning] 语料缺失
> 原文只保留“未导入任何模块时可用”的定义，没有函数清单，无法据此展开。

### 第6章 自定义功能单元(二)（来源 B）

> [!abstract] 本章主线
> 本成员从函数转向类：定义与实例化、实例/类属性、三类方法以及单继承、多继承和方法重写。

> [!warning] 未纳入源文件
> 本成员从 6.2 开始，未提供 6.1；多个“语法/区别”后的具体示例未被抽取。

#### 6.2 定义和使用类

##### 6.2.1 定义类

> [!warning] 语料缺失
> 原文只留下“语法：”，没有类定义代码，不能复原。

##### 6.2.2 使用类

类定义后可像函数一样以 `ClassName(...)` 创建实例；Python 3 类最终继承 `builtins.object` 的基本行为。

> [!warning] 原文措辞
> 类对象本身也可直接访问类属性和类/静态方法，不是所有使用都必须先实例化；需要实例状态的操作才必须有实例。

#### 6.3 类的属性和方法

##### 6.3.1 类的方法

实例方法定义时首参惯例为 `self`，通过实例调用时自动绑定；`__init__()` 在实例创建流程中负责初始化数据，所需参数在实例化时提供。方法既可调用本类方法，也可调用模块全局函数。

> [!note] 调用等价
> `obj.method(x)` 可理解为 `Class.method(obj, x)` 的绑定效果。

##### 6.3.2 类的属性

实例属性属于具体对象；类属性位于类命名空间，默认由所有实例共享。双前导下划线触发名称改写。

> [!warning] 私有性
> `__name` 不是不可访问的真正私有字段；它主要避免子类意外覆盖。

##### 6.3.3 类成员方法与静态方法

| 方法 | 装饰器 | 隐式首参 | 可直接访问 |
|---|---|---|---|
| 实例方法 | 无 | `self` | 实例与类（经 `type(self)`） |
| 类方法 | `@classmethod` | `cls` | 类属性 |
| 静态方法 | `@staticmethod` | 无 | 无隐式上下文 |

> [!warning] 原文表述修正
> 类方法/静态方法不能直接访问某个实例的属性，不是因为“类可能未实例化”，而是因为调用协议没有提供 `self`；若显式传入实例，仍可访问。

#### 6.4 类的继承

##### 6.4.1 继承

子类继承父类公开协议，并可定义同名方法改变行为。

> [!warning] 原文不精确
> 双下划线成员会名称改写，并非绝对“不能继承”；子类通常不应依赖它，但可通过改写后的父类名访问。

##### 6.4.2 多重继承

Python 允许多个基类，方法选择遵循 MRO。

> [!warning] 设计建议
> 多重继承需统一 `super()` 调用协议；复杂状态组合优先组合而非继承。

##### 6.4.3 方法重载

原文所述是在子类定义同名方法替换父类行为，准确术语是**重写（override）**。

> [!warning] 术语辨析
> Python 不按参数签名提供传统静态重载；同一类中重复 `def` 同名方法，后一个会覆盖前一个。

### 第7章 错误和异常（来源 B）

> [!abstract] 本章主线
> 该成员严重缺失，只能确认异常捕获、内置异常、手工 `raise`、`assert` 与自定义异常五个知识节点。

> [!warning] 未纳入源文件
> 本成员从 7.2 开始，未提供 7.1；多个“语法/方式/Eg”后的正文与代码均缺失。

#### 7.2 异常的处理

##### 7.2.1 异常处理的基本语法

> [!warning] 语料缺失
> 原文只有空编号，没有 `try/except/else/finally` 语法示例，不能补作原文代码。

##### 7.2.2 Python主要的内置异常

原文建议用 `dir(__builtins__)` 查看预定义名称，并提示 `except` 有多种形式。

> [!warning] 使用建议
> `dir(__builtins__)` 还会列出非异常对象；实际应查异常层级文档，并捕获能处理的最具体类型。原文将关键字写成 `Except`，Python 中必须小写。

#### 7.3 手工抛出异常

##### 7.3.1 用raise手工抛出异常

> [!warning] 语料缺失
> 原文只写“几种方式”，未给任何形式或示例。

##### 7.3.2 assert语句

`assert` 仅在内置 `__debug__` 为真时执行；以 `python -O` 启动会移除断言。

> [!warning] 核心边界
> 正因为可被禁用，`assert` 只用于内部不变量，不能用于用户输入、权限或数据完整性校验。

##### 7.3.3 自定义异常类

自定义异常通常继承 `Exception`，类定义方式与其他类相同。

> [!warning] 语料缺失
> 原文“Eg”后的示例未抽取；不补造。

### 第8章 复杂程序组织（来源 B）

> [!abstract] 本章主线
> 模块把定义放进 `.py` 文件，包把模块组织成命名空间，标准库提供可复用能力；导入路径与执行时机决定程序能否稳定装配。

#### 8.1 模块

##### 8.1.1 模块概述

三类导入意图：`import module` 导入模块并保留命名空间；`from module import name` 导入特定名称；`from module import *` 导入公开名称。

> [!warning] 原文缺失
> 原文称“三种方法导入”，但没有抽取完整代码清单。通配符导入会隐藏来源，应避免。

##### 8.1.2 自己编写模块

模块名通常来自保存代码的 `.py` 文件名；模块可定义函数、类、常量和可执行顶层语句。

> [!note] 命名约束
> 可导入模块文件名应是合法、稳定的模块标识，避免与标准库同名。

##### 8.1.3 模块位置

解释器按 `sys.path` 搜索模块；找不到时抛 `ImportError`/`ModuleNotFoundError`。启动目录、标准库、site-packages 等可能进入搜索路径。

> [!warning] 原文路径概括
> Windows/Linux 默认路径随安装、虚拟环境和发行版变化，不能固定为原文列举目录。修改 `sys.path` 的示例也未被抽取。

##### 8.1.4 __pycache__目录

导入模块时 Python 可在 `__pycache__` 写入带解释器标签的 `.pyc` 字节码缓存；源码变化或缓存失效时重新编译。

> [!warning] 原文错误
> `mdule_test.4.py`、`字节吗` 应为 `module_test.py`（具体文件名无法确认）与“字节码”。只发布 `.pyc` 不能保护源码逻辑，且缓存与解释器版本/构建兼容性相关。

##### 8.1.5 具有独立运行能力的模块

被导入时 `__name__` 为模块名，独立执行时为 `'__main__'`；用入口守卫分开库定义与运行代码。

> [!note] 惯用结构
> `if __name__ == '__main__': main()` 让同一文件既可测试/导入，也可作为脚本执行。

#### 8.2 包

##### 8.2.1 包概述

包为模块增加层级命名空间，减少重名，可嵌套。传统包含 `__init__.py`。

> [!warning] 版本说明
> Python 3 支持 namespace package，因此“必须有 `__init__.py`”并非所有场景都成立。

##### 8.2.2 包详解

首次导入包会执行 `__init__.py`；其变量/函数可作为包属性，`__all__` 可控制通配符导出。原文导入示意：

```python
import subc
from grnd.prnta import subc
from .sub import sona
```

> [!warning] 原文大小写与导入语义
> 原文写 `Import`、`From`，关键字必须小写。同包内“直接 import subc”在 Python 3 通常会按顶级模块解析，显式相对导入应写 `from . import subc`。

#### 8.3 Python标准库

##### 8.3.1 数学类模块

原文仅列出 `math`、`random`：前者提供数学函数/常量，后者提供伪随机数。

> [!warning] 安全边界
> `random` 不用于密码学安全随机。

##### 8.3.2 日期与时间类

原文列出 `calendar`、`datetime`、`time`。

> [!note] 选型
> `datetime` 表达日期时间与时间差，`time` 处理 epoch/睡眠/底层时间，`calendar` 处理日历布局；语料未提供具体 API。

### 第9章 迭代器、生成器和装饰器（来源 B）

> [!abstract] 本章主线
> **迭代器**提供一次一个值的消费协议，**生成器**用 `yield` 简化惰性状态机，**装饰器**在定义阶段包装函数或类。

#### 9.1 迭代器

##### 9.1.1 概述

迭代器表现为单向数据流；每次取一个值，耗尽后不会自动重置。迭代协议包括 `__iter__()` 与 `__next__()`（Python 2 为 `next()`）。

```python
for item in iterator:
    pass
```

> [!warning] 原文代码大小写
> 原文写 `For`、`Pass`、`interator`；关键字必须小写，变量应为 `iterator`。

##### 9.1.2 自定义迭代器

大范围序列若一次物化会占大量内存；自定义迭代器按请求产生一个值，峰值内存更低。

> [!warning] 代价
> 迭代器通常只可消费一次，不能随机索引；惰性计算把计算成本推迟到消费时，并非消除成本。

##### 9.1.3 内置迭代器工具

`iter(obj)` 获取迭代器；`itertools` 工具可分为无限迭代器、有限/截断迭代器与组合迭代器。

> [!warning] 语料缺失
> 三类工具只有类别名，没有抽取具体函数，不能补作原清单。

#### 9.2 生成器

生成器按需产生值，不一次构造完整序列。

##### 9.2.1 生成器创建

包含 `yield` 的函数是生成器函数；调用返回生成器对象。

> [!note] 时机
> 函数体直到首次 `next()`/迭代才开始运行。

##### 9.2.2 深入生成器

每次运行到 `yield` 产出值并保留栈帧状态；下次 `__next__()` 从暂停点继续。生成器表达式类似列表推导但使用圆括号，可用 `list()` 物化。

> [!warning] 资源风险
> 无限或极大生成器不能整体转为列表，否则会无限运行或耗尽内存。

##### 9.2.3 生成器与协程

原文用 `send()` 向已暂停的生成器传值，并以生产者—消费者说明早期生成器**协程**。

> [!warning] 概念边界
> `send()` 不会“重置生成序列”，而是恢复生成器并让 `yield` 表达式接收值；现代 `async/await` 协程与这种 generator-based coroutine 应区分。

#### 9.3 装饰器

装饰器复用横切功能，可包装函数或类并返回替代对象。

##### 9.3.1 装饰器概述

`@decorator` 写在定义前，相当于定义后执行名称重绑定。装饰器函数接收函数/类对象，构建新对象并返回；多个装饰器按自下而上顺序应用，参数化装饰器如 `@abc("call")` 先调用外层工厂。

> [!warning] 语料缺失
> 原文提到 `disp_run_time`、`def_decorated_fun`、嵌套 `abc` 示例，但代码未抽取，不能还原。

##### 9.3.3 装饰类

原文描述的方式是：装饰器函数定义内嵌类，接收原类后返回新类。

> [!warning] 未纳入源文件
> 原文未提供 9.3.2；本节也没有类装饰器代码。包装类时必须关注 `isinstance`、继承、元信息与构造签名是否改变。

### 第10章 进阶（来源 B）

> [!abstract] 本章主线
> 函数携带定义模块的全局命名空间；闭包保存词法环境；上下文管理器约束资源生命周期；反射属性、函数表分派与特殊方法构成动态对象协议。

#### 10.1 函数与命名空间

函数查找全局名称时使用其**定义所在模块**的全局命名空间，而不是调用者模块的命名空间。

> [!warning] 易错点
> 把函数传到其他模块不会改变其 `__globals__`；测试时若要替换依赖，通常应在定义模块中 patch 对应名称。

#### 10.2 闭包以及应用

##### 10.2.1 闭包概述

**闭包**把函数代码与执行所需的词法环境结合；内部函数可直接引用外层局部变量，而不必经参数重新传入。

> [!note] 生命周期
> 外层调用结束后，只要返回的函数仍引用自由变量，相应环境就继续存活。

##### 10.2.2 闭包与延迟求值

原文 `delay_fun(x, y)` 首次调用返回嵌套的 `caculator()`，之后调用返回函数才真正计算。

> [!warning] 语料与拼写
> 代码未抽取；“第一此”应为“第一次”，`caculator` 疑为 `calculator`。延迟执行时要注意捕获变量在执行前可能变化。

##### 10.2.3 闭包与泛型函数

闭包可把配置保存在环境中，生成一族行为相同、参数不同的函数，也可作为装饰器与延迟求值基础。

> [!warning] 术语边界
> 这里“泛型函数”是按参数生成专用函数的宽泛说法，不等同于 `typing.Generic` 或 `singledispatch`。

#### 10.3 上下文管理器

**上下文管理器**实现 `__enter__` / `__exit__` 协议，供 `with` 获取资源并在退出时释放；也可用 `contextlib.contextmanager` 把单次 `yield` 的生成器函数转换为上下文管理器。

> [!note] 异常语义
> `__exit__` 会接收异常信息；返回真值可压制异常，因此应慎重。

#### 10.4 用字符串操作对象属性

原文提到 `hasattr()` 与 `setatt()`：前者检查属性是否存在，后者按字符串名称设置属性。

> [!warning] 原文笔误与完整接口
> `setatt()` 应为 `setattr()`；常用反射函数还包括 `getattr()`、`delattr()`。`hasattr` 只回答属性访问是否成功，不验证返回对象是否满足所需协议。

#### 10.5 用字典构造分支程序

函数是一等对象，可把“命令键 → 处理函数”放入字典，以查表替代长 `if/elif`。

> [!warning] 使用边界
> 分派表适合分支结构一致的命令路由；若每条分支有不同前置条件和数据形状，硬塞入字典会降低可读性。

#### 10.6 重载类的特殊方法

通过实现特殊方法让自定义类参与内置运算和协议。

> [!warning] 语料缺失
> 原文只留下“自定义实现类的特别运算符”，没有方法名或代码，不能补作原例。

#### 10.7 鸭子类型与多态

**鸭子类型**按对象当前提供的方法/属性判断可用性，而非要求继承特定类。函数可接收任意类型对象；真正调用缺失方法时抛异常。

> [!warning] 原文结论过强
> Python 仍存在多态和接口概念，只是不必依赖静态名义类型；抽象基类和 `typing.Protocol` 都可表达接口。

### 第11章 文件操作（来源 B）

> [!abstract] 本章主线
> 文件对象封装读写句柄，`fileinput` 提供惰性逐行输入，`os`/`os.path` 处理目录，打包工具把解释器、依赖与代码组合为可执行分发物。

#### 11.1 文件基础操作

##### 11.1.1 open()函数

`open()` 返回文件对象；典型生命周期是打开 → 读/写/定位 → 关闭。

> [!warning] 语料缺失
> 原文“原型如下”“常用操作”“处理数据方法”后的具体代码和列表未抽取。实际使用应优先 `with open(..., encoding=...) as f:`。

##### 11.1.2 用fileinput操作文件

`fileinput` 以惰性逐行方式处理一个或多个文件，无需把全部内容放入内存。

> [!warning] 语料缺失
> 原文“eg”后没有示例，不能补作原始代码。

#### 11.2 常用文件和目录操作

##### 11.2.1 获得当前路径

`os.getcwd()` 返回当前工作目录；它取决于进程启动/切换位置，不等于脚本文件目录。

> [!note] 区分
> 脚本位置可从 `__file__` 推导，当前工作目录由 `getcwd()` 获取，两者不要混用。

##### 11.2.2 获得目录中内容

`os.listdir(path)` 返回指定目录条目名称列表。

> [!warning] 顺序
> 返回顺序不应依赖；需要稳定结果时显式 `sorted()`。

##### 11.2.3 创建目录

`os.mkdir(path)` 创建单层目录；父目录不存在或目标已存在时通常报错。

> [!tip] 多层目录
> 需要递归创建时使用 `os.makedirs` 或 `pathlib.Path.mkdir(parents=True)`，是否允许已存在需显式选择。

##### 11.2.4 删除目录

`os.rmdir(path)` 只删除空目录；不存在或非空会失败。

> [!warning] 数据安全
> 删除是破坏性操作，先确认规范化路径与目录内容，不能把外部输入直接当删除目标。

##### 11.2.5 判断是否是目录

`os.path.isdir(path)` 在路径存在且是目录时返回真。

> [!note] 竞态
> “先检查再操作”期间路径仍可能变化；真正操作的异常仍须处理。

##### 11.2.6 判断是否为文件

`os.path.isfile(path)` 检查路径是否指向普通文件。

> [!warning] 链接语义
> 符号链接和权限会影响判断；安全边界不能只靠一次布尔检查。

##### 11.2.7 遍历某目录下所有文件和目录

`os.walk(path)` 递归产生目录、子目录与文件信息，是可迭代生成器。

> [!warning] 边界
> 大目录遍历要考虑权限错误、符号链接循环和不受信任路径；语料未给参数细节。

##### 11.2.9 文件重命名

```python
os.rename(oldfilename, newfilename)
```

> [!warning] 未纳入源文件
> 本成员未提供 11.2.8。跨文件系统移动、目标已存在时行为具有平台差异。

#### 11.3 编译为可执行文件

##### 11.3.1 py2exe生成可执行文件

原文示例 `setup(console=[‘hello.py’])`：`console` 用于命令行程序，GUI 改用 `windows`，服务使用 `service`。

> [!warning] 原文字符
> 引号是弯引号 `‘’`，直接复制到 Python 会语法错误。打包不是编译成原生机器码，也不自动隐藏源码或解决平台兼容。

##### 11.3.2 用cx_freeze生成可执行文件

原文仅说明先安装 `cx_freeze`，再用于打包 Python 代码，未提供命令或配置。

> [!info] 语料缺失
> 无法从该成员还原具体构建步骤与版本参数。

### 第14章 网络编程（来源 B）

> [!abstract] 本章主线
> `socket` 提供 TCP/UDP 底层接口，`socketserver` 分离监听与请求处理，`urllib/http` 处理 Web 协议，`poplib/smtplib` 对接邮件协议。

> [!info] 模块地图
> 原文列出 `socket`、`urllib`、`http`、`ftplib`、`poplib`、`smtplib`、`telnetlib`、`socketserver`，以及异步网络框架 Twisted。

> [!warning] 原文拼写与版本
> `Twsited` 应为 `Twisted`；`telnetlib` 等模块的可用性和弃用状态随 Python 版本变化，使用前应查当前标准库文档。

#### 14.1 网络编程基础

##### 14.1.2 网络协议

协议由三要素组成：语法（数据格式）、语义（字段含义/行为）、同步（交互事件顺序）。

> [!warning] 原文表述错误
> “OSI 的 TPC/IP 协议”混淆了两个模型，且 `TPC` 应为 `TCP`。OSI 七层参考模型与 TCP/IP 协议族应分别理解。

##### 14.1.3 地址与端口

端口字段为 16 位，范围 **0～65535**，共 **65536** 个值。TCP 与 UDP 各自拥有端口命名空间，同一数字端口可分别被 TCP 与 UDP 使用。

> [!warning] 实际绑定
> 低编号端口权限、地址占用、IPv4/IPv6、监听地址与防火墙仍会限制可用性。

#### 14.2 套接字的使用

Socket 是类文件通信端点；TCP/UDP 客户端和服务端都需创建 socket 才能发送或接收数据。

##### 14.2.1 用socket建立服务端程序

原文只说明标准库 `socket` 提供对象，并提到“服务端常用方法”，未保留方法清单。

> [!warning] 语料缺失
> 无法从本成员还原 `bind/listen/accept` 的原代码；来源 A 第 14 章包含相关示例。

##### 14.2.2 用socket建立客户端程序

基本流程是创建 socket 后调用 `connect()` 连接服务端。

> [!warning] 语料缺失
> 原文称“方法原型如下”，但原型未抽取；不能补造。

##### 14.2.3 用socket建立基于UDP协议的服务器与客户端程序

原文仅提到 UDP 发送/接收方法以及服务端、客户端代码，具体 API 与代码均缺失。

> [!warning] UDP 语义
> UDP 无连接、无到达/顺序保证；这是协议层结论，不代表原文提供了重试与重组实现。

##### 14.2.4 用socketserver模块建立服务器

`socketserver` 把通信管理放入服务器类，把业务交换放入请求处理类；支持 TCP、UDP、线程与 fork 组合，常见类包括 `TCPServer`、`UDPServer`、`ThreadingTCPServer`、`ThreadingUDPServer`、`ForkingTCPServer`、`ForkingUDPServer`，最后以 `serve_forever()` 运行。

> [!warning] 原文笔误与平台
> `socketserve` 应为 `socketserver`。Forking 类依赖平台进程能力，并非所有系统可用；构造参数在语料中缺失。

#### 14.3 urllib与http包使用

##### 14.3.1 urllib与http包简介

`urllib` 主要处理 URL 与 HTTP 请求；`http` 包提供协议、客户端/服务端相关底层组件，`urllib.request` 可构建在其上。

> [!warning] 语料缺失
> “urllib 包简介”“http 包简介”的具体模块表未抽取。

##### 14.3.2 使用urllib和http包访问网站

原文提到 `urllib.request.urlopen()` 和 `http.client.HTTPConnection`，以及搜索第一页链接的案例，但未保留代码。

> [!warning] 网络边界
> 请求必须设置超时、校验证书与状态码、限制响应大小；对页面内容还需遵守目标服务规则。原文 `httpclient.client` 应为 `http.client`。

#### 14.4 用poplib和smtplib库收发邮件

POP3 用于收取邮件，SMTP 用于发送邮件。

##### 14.4.1 用poplib检查邮件

流程：创建 `POP3` 实例 → `user()` 提交用户名 → `pass_()` 提交密码 → `getwelcome()` 查看欢迎信息 → `set_debuglevel()` 设置调试 → `stat()` 获取邮件数/邮箱大小 → `list()` 获取列表。

> [!warning] 凭证与传输
> 不要把账号密码硬编码进源码或日志；生产环境应使用安全传输与受控凭证存储。原文“最新 10 封邮件”示例未抽取。

##### 14.4.2 用smtplib发送邮件

创建 `SMTP` 实例；若构造时未指定主机与端口，用 `connect()`；再用 `login()` 登录并执行发送。

> [!warning] 语料缺失
> 本节编号重复“1、/2、”，且 `sendmail` 等实际发送示例未抽取，不能补作原文代码。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Python 2 与 Python 3 在 `/`、`print`、`input`、整数和八进制语法上有哪些变化？
> 2. 切片为什么左闭右开？负步长时起止边界怎样决定结果？
> 3. `append/extend`、`sort/sorted`、列表/元组分别如何选择？
> 4. 字典键为什么必须可哈希？浅拷贝为何仍共享嵌套列表？
> 5. `find`、`split`、`join`、`strip` 的输入输出和易错边界是什么？
> 6. `*args/**kwargs` 在定义处与调用处分别表示收集还是展开？
> 7. LEGB 如何决定名称查找？闭包为什么能让外层局部状态继续存活？
> 8. 类属性与实例属性如何遮蔽？`self`、`cls`、静态方法有何差异？
> 9. `super()` 为什么依赖 MRO？双下划线为何不是真正私有？
> 10. `__getitem__`、`property`、`__getattr__`、`__setattr__` 分别接入什么协议？
> 11. iterable、iterator、generator 如何区分？`send/throw/close` 分别做什么？
> 12. `raise`、多个 `except`、`else`、`finally` 的执行顺序是什么？
> 13. 为什么裸 `except` 和在 `finally` 中 `return` 都危险？
> 14. 模块首次导入、`sys.modules`、`__name__`、`__pycache__` 如何协作？
> 15. `sys.path`、包的绝对/相对导入和 `__all__` 各解决什么问题？
> 16. 集合、堆、deque 的典型复杂度和适用操作是什么？
> 17. 文件模式、缓冲、`seek/tell`、逐行迭代和 `with` 有哪些关键约束？
> 18. DB-API 的 `apilevel/threadsafety/paramstyle` 是什么？如何避免 SQL 注入？
> 19. TCP、UDP、fork、线程与 `select/poll` 的模型差异是什么？
> 20. GIL 下如何为 I/O-bound 与 CPU-bound 工作选择线程、Asyncio 或进程？

## 相关笔记

- **Python数据模型**
- **列表**
- **元组**
- **字符串**
- **字典**
- **可迭代对象**
- **迭代器**
- **生成器**
- **装饰器**
- **闭包**
- **魔法方法**
- **上下文管理器**
- **异常处理**
- **数据库事务**
- **SQL注入**
- **Socket**
- **并发**
- **协程**
- **GIL**
