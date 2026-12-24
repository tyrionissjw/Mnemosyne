---
title: "Python编程风格（1）"
source: "7793931cffe522be.txt; f565f0e0bcd55f79.txt; b7ee6fd51d20e2d8.txt; 51927ceca0109c03.txt; be7fd86bff0404f1.txt; be7120eaf1776631.txt"
author: ""
tags:
  - 编程语言/Python
  - Python/编程风格
  - 软件架构
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 52808
---

# Python编程风格（1）

> [!abstract] 全文主线
> 以同一个词频统计问题为实验台，比较单片、过程、流水线、函数组合、对象交互、反射、异常、数据空间、MapReduce、并发等风格。重点不是背“风格名”，而是识别每种风格如何约束**控制流**、**数据流**、状态、错误与**并发**。

## 目录概览

| 部分 | 主题 | 收录状态 |
|---|---|---|
| 第一部分 | 原目录未提供 | 未纳入源文件 |
| 第二部分 | 基本风格 | 已收录：第 3～6 章 |
| 第三部分 | 函数组合 | 已收录 |
| 第四部分 | 原目录未提供 | 未纳入源文件 |
| 第五部分 | 反射与元编程 | 已收录 |
| 第六部分 | 异常处理 | 已收录 |
| 第七部分 | 以数据为中心 | 已收录 |
| 第八部分 | 并发 | 已收录 |

> [!warning] 未纳入源文件
> 任务未提供第一部分、第四部分语料；不能推测其章节与内容。各成员内部若编号跳号，也按原文保留并显式标注。

## 第二部分 基本风格（来源：7793931cffe522be.txt）

> [!abstract] 本部分主线
> 四种风格依次把词频程序从“不可分的一整块”演进为“共享状态的过程步骤”“输入到输出的函数流水线”，最后压缩成代码高尔夫。抽象增强通常改善可测试性，但过度追求短小会同时伤害复杂度与性能。

### 第3章 单片风格

#### 3.1 约束

- 不给子问题建立命名抽象。
- 不使用或几乎不使用库。
- 数据、控制流与输出集中在单个脚本中。

```python
#!/usr/bin/env python

import sys, string
# the global list of [word, frequency] pairs
word_freqs = []
# the list of stop words
with open('../stop_words.txt') as f:
    stop_words = f.read().split(',')
stop_words.extend(list(string.ascii_lowercase))

# iterate through the file one line at a time 
for line in open(sys.argv[1]):
    start_char = None
    i = 0
    for c in line:
        if start_char == None:
            if c.isalnum():
                # We found the start of a word
                start_char = i
        else:
            if not c.isalnum():
                # We found the end of a word. Process it
                found = False
                word = line[start_char:i].lower()
                # Ignore stop words
                if word not in stop_words:
                    pair_index = 0
                    # Let's see if it already exists
                    for pair in word_freqs:
                        if word == pair[0]:
                            pair[1] += 1
                            found = True
                            found_at = pair_index
                            break
                        pair_index += 1
                    if not found:
                        word_freqs.append([word, 1])
                    elif len(word_freqs) > 1:
                        # We may need to reorder
                        for n in reversed(range(pair_index)):
                            if word_freqs[pair_index][1] > word_freqs[n][1]:
                                # swap
                                word_freqs[n], word_freqs[pair_index] = word_freqs[pair_index], word_freqs[n]
                                pair_index = n
                # Let's reset
                start_char = None
        i += 1

for tf in word_freqs[0:25]:
    print tf[0], ' - ', tf[1]
```

**算法过程**：逐行扫描 → 识别字母数字连续段 → 转小写 → 排除停用词 → 在线性列表中查找并更新频率 → 把新计数向前交换以维持次序 → 输出前 25 项。

**圈复杂度（Cyclomatic Complexity）**：

$$CC=E-N+2P$$

其中 $E$ 是控制流图边数，$N$ 是节点数，$P$ 是连通组件/出口节点数（通常 $P=1$）。无分支代码 $CC=1$；一个单条件 `if` 通常使其为 2；两个决策点通常为 3。

```python
x =raw_input()
if (x>0):
  print 'positive'
else:
  print 'negative'
```

原文计算：$CC=5-5+2=2$。

> [!warning] 风格代价
> 脚本没有可命名的中间抽象，扫描、过滤、计数、排序互相嵌套；读者只能沿控制流逐行模拟。该实现还使用 Python 2 的 `raw_input` 与 `print` 语句，不能原样运行于 Python 3。

> [!tip] 何时可能接受
> 极端性能约束、一次性胶水脚本或任务天然不可分时可短暂采用；一旦需要测试、复用或变更，应拆分边界。

### 第4章 食谱风格

```python
#!/usr/bin/env python
import sys, string

# The shared mutable data
data = []
words = []
word_freqs = []

#
# The procedures
#
def read_file(path_to_file):
    """
    Takes a path to a file and assigns the entire
    contents of the file to the global variable data
    """
    global data
    with open(path_to_file) as f:
        data = data + list(f.read())

def filter_chars_and_normalize():
    """
    Replaces all nonalphanumeric chars in data with white space
    """
    global data
    for i in range(len(data)):
        if not data[i].isalnum():
            data[i] = ' '
        else:
            data[i] = data[i].lower()

def scan():
    """
    Scans data for words, filling the global variable words
    """
    global data
    global words
    data_str = ''.join(data)
    words = words + data_str.split()

def remove_stop_words():
    global words
    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    # add single-letter words
    stop_words.extend(list(string.ascii_lowercase))
    indexes = []
    for i in range(len(words)):
        if words[i] in stop_words:
            indexes.append(i)
    for i in reversed(indexes):
        words.pop(i)

def frequencies():
    """
    Creates a list of pairs associating
    words with frequencies 
    """
    global words
    global word_freqs
    for w in words:
        keys = [wd[0] for wd in word_freqs]
        if w in keys:
            word_freqs[keys.index(w)][1] += 1
        else:
            word_freqs.append([w, 1])

def sort():
    """
    Sorts word_freqs by frequency
    """
    global word_freqs
    word_freqs.sort(lambda x, y: cmp(y[1], x[1]))


#
# The main function
#
read_file(sys.argv[1])
filter_chars_and_normalize()
scan()
remove_stop_words()
frequencies()
sort()

for tf in word_freqs[0:25]:
    print tf[0], ' - ', tf[1]
```

#### 4.1 约束

1. 禁止长跳转；用过程抽象把大问题分成小步骤。
2. 过程可以接收输入，但不必返回输出。
3. 过程通过全局变量共享状态。
4. 主程序依次调用过程，每一步修改或补充共享状态。

> [!note] 控制流形态
> `read_file → normalize → scan → remove_stop_words → frequencies → sort → print` 像食谱步骤；每一步消费前一步留下的“食材状态”。

> [!warning] 未纳入源文件
> 原文从 4.1 跳到 4.3，未提供 4.2；不补造其标题或内容。

#### 4.3 注解

| 维度 | 食谱风格 |
|---|---|
| 分解单元 | 每个过程做一件事 |
| 数据交换 | 读取/修改全局共享变量 |
| 返回值 | 通常不返回 |
| 主代码 | 过程调用序列 |
| 主要风险 | 隐式依赖、调用顺序敏感、难以隔离测试 |

> [!warning] 原文笔误
> “依此使用”应为“依次使用”；“来出来当前数据，并未下一个”应理解为“处理当前数据，并为下一个过程准备数据”。

#### 4.4 系统设计中的应用

- 适合外部数据随时间累计、后续行为依赖当前状态的任务，如交互系统。
- 过程式分解是**结构化编程**的重要来源，原文提到 Dijkstra。
- 全局变量使任何步骤都可能改变系统状态，通常不是良好工程选择；更稳妥的是显式传参、返回值或封装状态对象。

> [!question] 自测
> 单独调用 `frequencies()` 为什么不能可靠测试？因为它隐式要求 `words` 已由前序步骤准备好。

### 第5章 流水线风格

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The functions
#
def read_file(path_to_file):
    """
    Takes a path to a file and returns the entire
    contents of the file as a string
    """
    with open(path_to_file) as f:
        data = f.read()
    return data

def filter_chars_and_normalize(str_data):
    """
    Takes a string and returns a copy with all nonalphanumeric 
    chars replaced by white space
    """
    pattern = re.compile('[\W_]+')
    return pattern.sub(' ', str_data).lower()

def scan(str_data):
    """
    Takes a string and scans for words, returning
    a list of words.
    """
    return str_data.split()

def remove_stop_words(word_list):
    """ 
    Takes a list of words and returns a copy with all stop 
    words removed 
    """
    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    # add single-letter words
    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    """
    Takes a list of words and returns a dictionary associating
    words with frequencies of occurrence
    """
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    """
    Takes a dictionary of words and their frequencies
    and returns a list of pairs where the entries are
    sorted by frequency 
    """
    return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)

def print_all(word_freqs):
    """
    Takes a list of pairs where the entries are sorted by frequency and print them recursively.
    """
    if(len(word_freqs) > 0):
        print word_freqs[0][0], ' - ', word_freqs[0][1]
        print_all(word_freqs[1:]);

#
# The main function
#
print_all(sort(frequencies(remove_stop_words(scan(filter_chars_and_normalize(read_file(sys.argv[1]))))))[0:25])
```

#### 5.1 约束

1. 函数把大问题分解为小问题。
2. 每个函数根据输入形成输出，函数之间不共享可变状态。
3. 通过复合函数 $f(g(x))$ 组成整条**数据流**。

> [!note] 与食谱风格对照
> 食谱函数“改共享状态”；流水线函数“返回下一阶段输入”。后者依赖显式，更容易局部测试和重排。

> [!warning] 未纳入源文件
> 原文从 5.1 跳到 5.3，未提供 5.2。

#### 5.3 注解

流水线把每个阶段视作输入集合到输出集合的映射；接收或返回函数的函数是**高阶函数**。I/O 读取本身有外部副作用，因此示例并非完全纯粹。

```python
def f(x,y,z):
	return x+y+z
```

柯里化后：

```python
def f(x):
	def g(y):
		def h(z):
			return x+y+z
		return h
	return g
```

```python
f(2)(3)(4)
10
```

> [!warning] 原文概念问题
> 原文称“本风格具有幂等性”。无共享状态不自动推出幂等；幂等要求重复执行与执行一次的可观察效果相同。确定性纯函数与幂等也不是同一概念。

#### 5.4 系统设计中的应用

- Unix shell 用 `|` 把前一命令输出接到后一命令输入。
- MapReduce 将可分解的数据密集任务组织成映射与规约流水线。
- 无外部状态的函数易于单测：重复执行、改变测试顺序通常不影响结果。
- 并发处理中，阶段间显式数据边界有助于隔离共享状态。

> [!warning] 版本说明
> 示例的 `dict.iteritems()`、二参数 `cmp` 排序与 `print` 语句属于 Python 2；Python 3 不能原样运行，但代码按要求保留。

### 第6章  高尔夫风格

```python
#!/usr/bin/env python
import heapq, re, sys

words = re.findall("[a-z]{2,}", open(sys.argv[1]).read().lower())
for w in heapq.nlargest(25, set(words) - set(open("../stop_words.txt").read().split(",")), words.count):
    print w, "-", words.count(w)
```

> [!warning] 未纳入源文件
> 原文直接进入 6.3，未提供 6.1、6.2。

#### 6.3 注解

- 目标是用语言高级特性与库把代码压到最短。
- 简短来自复用 `re`、`heapq`、集合差等强抽象，不代表算法自动高效。
- `words.count` 会为每个候选词扫描完整列表；若有 $u$ 个不同词、总计 $n$ 个词，计数阶段可接近 $O(un)$。
- 第三方依赖可能停止维护、接口不稳定；代码不可得时风险更高。

> [!warning] 惯用法 vs 反例
> 惯用：一次遍历建立频率字典，再取 top 25；反例：为每个不同词重复调用 `words.count`，只为减少源码行数牺牲渐进复杂度。

#### 6.4 系统设计中的应用

SLOC 可用于成本模型的一项输入，但不能单独衡量生产率和可维护性。把最小行数当优化目标，会隐藏控制流、资源管理和性能缺陷。

> [!question] 自测
> 5 行代码若是 $O(n^2)$，50 行代码若是 $O(n)$ 且易测试，哪一个更“简单”？应从认知负担和运行成本而非行数作答。

## 第三部分 函数组合（来源：f565f0e0bcd55f79.txt）

> [!abstract] 本部分主线
> 从数学归纳对应的递归，到显式传递“下一步”的 CPS，再到把值与变换链封装进单子对象；三者都在重写“下一步如何发生”。

### 第7章 无限镜像风格

```python
#!/usr/bin/env python
import re, sys, operator

# Mileage may vary. If this crashes, make it lower
RECURSION_LIMIT = 9500
# We add a few more, because, contrary to the name,
# this doesn't just rule recursion: it rules the 
# depth of the call stack
sys.setrecursionlimit(RECURSION_LIMIT+10)

def count(word_list, stopwords, wordfreqs):
    # What to do with an empty list
    if word_list == []:
        return
    # The inductive case, what to do with a list of words
    else:
        # Process the head word
        word = word_list[0]
        if word not in stopwords:
            if word in wordfreqs:
                wordfreqs[word] += 1
            else:
                wordfreqs[word] = 1
        # Process the tail 
        count(word_list[1:], stopwords, wordfreqs)

def wf_print(wordfreq):
    if wordfreq == []:
        return
    else:
        (w, c) = wordfreq[0]
        print w, '-', c
        wf_print(wordfreq[1:])

stop_words = set(open('../stop_words.txt').read().split(','))
words = re.findall('[a-z]{2,}', open(sys.argv[1]).read().lower())
word_freqs = {}
# Theoretically, we would just call count(words, word_freqs)
# Try doing that and see what happens.
for i in range(0, len(words), RECURSION_LIMIT):
    count(words[i:i+RECURSION_LIMIT], stop_words, word_freqs)

wf_print(sorted(word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)[:25])
```

#### 7.1 约束

使用数学归纳法建模核心问题：先定义 $n=0$ 的基本情况，再定义从 $n$ 到 $n+1$ 的推进规则；代码中对应**递归**的终止分支和递归分支。

> [!warning] 未纳入源文件
> 原文从 7.1 跳到 7.3，未提供 7.2。

#### 7.3 注解

1. `word_list == []` 是基本情况；处理首项后递归处理 `word_list[1:]` 是归纳步骤。
2. Python 调用栈深度有限，代码把递归上限设为 `9500 + 10`，并把输入按 9500 个词分块。
3. 尾调用指函数最后动作是调用另一个函数；尾递归优化可复用栈帧，把递归效果转成迭代。
4. Python 不做尾调用优化，即使递归调用位于尾部，深度仍受限制。

原文尾调用示例：

```python
def f(data):
  if data == []:
    a()
   else:
    b(data)
```

> [!warning] 原文代码问题
> 上例 `else` 缩进不合法；主程序注释写“call count(words, word_freqs)”但函数签名有 3 个参数，缺少 `stopwords`。此外，反复切片 `word_list[1:]` 会复制列表，使时间/空间成本显著高于索引迭代。

> [!tip] Python 选择
> 对线性序列处理优先循环或生成器；递归更适合天然树形结构且深度可控的任务。不要靠无限提高 `sys.setrecursionlimit()` 掩盖栈风险。

### 第8章  骨牌风格

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The functions
#
def read_file(path_to_file, func):
    with open(path_to_file) as f:
        data = f.read()
    func(data, normalize)

def filter_chars(str_data, func):
    pattern = re.compile('[\W_]+')
    func(pattern.sub(' ', str_data), scan)

def normalize(str_data, func):
    func(str_data.lower(), remove_stop_words)

def scan(str_data, func):
    func(str_data.split(), frequencies)

def remove_stop_words(word_list, func):
    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    # add single-letter words
    stop_words.extend(list(string.ascii_lowercase))
    func([w for w in word_list if not w in stop_words], sort)

def frequencies(word_list, func):
    wf = {}
    for w in word_list:
        if w in wf:
            wf[w] += 1
        else:
            wf[w] = 1
    func(wf, print_text)

def sort(wf, func):
    func(sorted(wf.iteritems(), key=operator.itemgetter(1), reverse=True), no_op)

def print_text(word_freqs, func):
    for (w, c) in word_freqs[0:25]:
        print w, "-", c
    func(None)

def no_op(func):
    return

#
# The main function
#
read_file(sys.argv[1], filter_chars)
```

#### 8.1 约束

1. 每个函数多接收一个函数参数，通常放在末尾。
2. 当前函数结束前调用该参数所指函数。
3. 下一阶段函数既是当前函数的输入，也是控制流意义上的“输出”。
4. 整条流水线由后续函数逐级指定，这就是 Continuation-Passing Style（**CPS**）。

> [!note] 调用链
> `read_file(..., filter_chars)` → `filter_chars(..., normalize)` → `normalize(..., scan)` → … → `print_text(..., no_op)`。

> [!warning] 未纳入源文件
> 原文从 8.1 跳到 8.3，未提供 8.2。

#### 8.3 注解

普通函数用 `return` 回到调用者；CPS 不返回计算结果，而把结果作为参数交给 continuation。原文使用具名函数提高可读性，实际 CPS 也常用 lambda。

> [!warning] 原文笔误
> 原文“函数 ufnc”应为 `func`；CPS 可表达控制流，但层层回调容易形成 callback hell，调试栈也更难读。

#### 8.4 系统设计中的应用

- 编译器可把源码转换为 CPS 中间表示，以显式化控制流并优化尾调用。
- 同时传“成功 continuation”和“失败 continuation”，可分离正常/异常路径。
- 单线程事件驱动系统可在 I/O 完成时回调后续函数，使应用不阻塞其他请求。

原文 Node.js 示例原样保留：

```javascript
function handler(req, res) {
	fs.readFile(__dirname + "/index.html", function(err, data) {
		if (err) {
			res.writeHead(500);
			return res.end('Error loading');
		}}
		res.writeHead(200);
		res.end(data);
	}) ;
}
```

> [!warning] 原文代码疑似括号错位
> `if (err)` 后出现 `}}`，使后续成功响应位置可疑；按“不伪造”原则不替原文重写。概念重点是：I/O 完成后，以回调参数说明成功或失败的下一步。

### 第9章 单子风格

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The One class for this example
#
class TFTheOne:
    def __init__(self, v):
        self._value = v

    def bind(self, func):
        self._value = func(self._value)
        return self

    def printme(self):
        print self._value

#
# The functions
#
def read_file(path_to_file):
    with open(path_to_file) as f:
        data = f.read()
    return data

def filter_chars(str_data):
    pattern = re.compile('[\W_]+')
    return pattern.sub(' ', str_data)

def normalize(str_data):
    return str_data.lower()

def scan(str_data):
    return str_data.split()

def remove_stop_words(word_list):
    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    # add single-letter words
    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)

def top25_freqs(word_freqs):
    top25 = ""
    for tf in word_freqs[0:25]:
        top25 += str(tf[0]) + ' - ' + str(tf[1]) + '\n'
    return top25

#
# The main function
#
TFTheOne(sys.argv[1])\
.bind(read_file)\
.bind(filter_chars)\
.bind(normalize)\
.bind(scan)\
.bind(remove_stop_words)\
.bind(frequencies)\
.bind(sort)\
.bind(top25_freqs)\
.printme()
```

#### 9.1 约束

- 建立一个可修改所封装值的抽象。
- 构造函数封装值；`bind` 把函数依次绑定到值变换链；最终操作打开/展示封装。
- 每次 `bind` 取出当前值调用函数，把返回值写回，再返回 `self` 以继续链式调用。
- 中途不暴露结果，只在末尾 `printme()`。

> [!warning] 未纳入源文件
> 原文从 9.1 跳到 9.3，未提供 9.2。

#### 9.3 注解

`TFTheOne` 用对象充当“值与函数之间的胶水”：

| 操作 | 示例对应 | 作用 |
|---|---|---|
| 封装 | `TFTheOne(value)` | 把普通值放入上下文 |
| 绑定 | `.bind(func)` | 取值执行函数，再封装下一值 |
| 呈现 | `.printme()` | 观察最终值 |

原文称其为“单位单子”，并强调其他单子可在绑定过程中加入失败传播、日志、异步等额外语义。

> [!warning] 概念边界
> 仅有链式 API 不足以证明满足严格的单子定律（左单位元、右单位元、结合律）；示例主要用于理解封装与 bind 的组织方式。

> [!question] 自测
> 流水线的嵌套调用、CPS 的 continuation、`TFTheOne.bind()` 分别把“下一步”放在哪里？

## 第五部分 反射与元编程（来源：b7ee6fd51d20e2d8.txt）

> [!abstract] 本部分主线
> 内省读取程序自身信息；反射进一步在运行时修改结构；切面把横切逻辑织入既有函数；插件把可替换实现移到外部配置。能力逐级增强，静态可理解性与安全风险也同步上升。

> [!note] 术语
> 原文定义：反射是程序的自我认知；**元编程**是程序执行时访问乃至修改自身。后文章节又把“只读自我信息”细分为内省，把“检查并修改”称为反射。

### 第16章 内省风格

```python
#!/usr/bin/env python
import sys, re, operator, string, inspect

def read_stop_words():
    """ This function can only be called from a function 
        named extract_words."""
    # Meta-level data: inspect.stack()
    if inspect.stack()[1][3] != 'extract_words':
        return None

    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    stop_words.extend(list(string.ascii_lowercase))
    return stop_words

def extract_words(path_to_file):
    # Meta-level data: locals()
    with open(locals()['path_to_file']) as f:
        str_data = f.read()
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', str_data).lower().split()
    stop_words = read_stop_words()
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    # Meta-level data: locals()
    word_freqs = {}
    for w in locals()['word_list']:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    # Meta-level data: locals()
    return sorted(locals()['word_freq'].iteritems(), key=operator.itemgetter(1), reverse=True)

def main():
    word_freqs = sort(frequencies(extract_words(sys.argv[1])))
    for (w, c) in word_freqs[0:25]:
        print w, ' - ', c

if __name__ == "__main__":
    main()
```

#### 16.1 约束

1. 用对象、模块等抽象分解较大问题。
2. 抽象可获取自身及其他抽象的信息，但不改变这些信息。

> [!warning] 未纳入源文件
> 原文从 16.1 跳到 16.3，未提供 16.2。

#### 16.3 注解

- `inspect.stack()[1][3]` 读取调用栈上一帧的函数名，示例据此只允许名为 `extract_words` 的调用者取得停用词。
- `locals()` 返回当前局部符号表字典，代码用 `locals()['path_to_file']`、`locals()['word_list']`、`locals()['word_freq']` 按名称取参数。
- 内置函数 `callable(value)` 判断对象是否可调用；原文误称“callable 模块”。

> [!warning] 反例
> 以调用者函数名实施权限既脆弱又昂贵：重命名、包装、测试替身都会破坏逻辑，调用栈检查也有性能成本。能直接引用参数时，不应绕道 `locals()`。

#### 16.4 系统设计中的应用

内省能以较低代码量构建调试器、测试框架、序列化器、依赖注入等能力，但把元信息当业务依赖会使程序难以理解。

> [!tip] 使用边界
> 工具和框架可集中使用；业务核心应保持显式接口，把内省封装在边缘。

### 第17章 反射风格

```python
#!/usr/bin/env python
import sys, re, operator, string, os

#
# Two down-to-earth things
#
stops = set(open("../stop_words.txt").read().split(",") + list(string.ascii_lowercase))

def frequencies_imp(word_list):
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

#
# Let's write our functions as strings.
#
if len(sys.argv) > 1:
    extract_words_func = "lambda name : [x.lower() for x in re.split('[^a-zA-Z]+', open(name).read()) if len(x) > 0 and x.lower() not in stops]"
    frequencies_func = "lambda wl : frequencies_imp(wl)"
    sort_func = "lambda word_freq: sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)"
    filename = sys.argv[1]
else:
    extract_words_func = "lambda x: []"
    frequencies_func = "lambda x: []"
    sort_func = "lambda x: []"
    filename = os.path.basename(__file__)
#
# So far, this program isn't much about term-frequency. It's about
# a bunch of strings that look like functions.
# Let's add our functions to the "base" program, dynamically.
#
exec('extract_words = ' + extract_words_func)
exec('frequencies = ' + frequencies_func)
exec('sort = ' + sort_func)

#
# The main function. This would work just fine:
#  word_freqs = sort(frequencies(extract_words(filename)))
#
word_freqs = locals()['sort'](locals()['frequencies'](locals()['extract_words'](filename)))

for (w, c) in word_freqs[0:25]:
    print w, ' - ', c
```

#### 17.1 约束

1. 程序可检查自身信息。
2. 程序可在运行时增加抽象、变量等，从而修改自身结构。

> [!warning] 未纳入源文件
> 原文从 17.1 跳到 17.3，未提供 17.2。

#### 17.3 注解

代码先把三个 lambda 保存为字符串，再用 `exec()` 执行赋值语句，使当前命名空间动态出现 `extract_words`、`frequencies`、`sort`，最后经 `locals()` 找出并调用。

原文给出的无 `exec` 等价方向如下：

```python
if len(sys.argv) > 1:
    extract_words_func = lambda name : [x.lower() for x in re.split('[^a-zA-Z]+', open(name).read()) if len(x) > 0 and x.lower() not in stops]
    frequencies_func = lambda wl : frequencies_imp(wl)
    sort_func = lambda word_freq: sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)
    filename = sys.argv[1]
else:
    extract_words_func = lambda x: []
    frequencies_func = lambda x: []
    sort_func = lambda x: []
    filename = os.path.basename(__file__)
```

> [!warning] 安全红线
> `exec()` 会执行任意 Python 代码；若字符串可由外部输入控制，就是代码注入。示例本身已说明 Python 函数是一等对象，已知分支完全可以直接选择函数对象，无需字符串反射。

#### 17.4 系统设计中的应用

仅在设计时无法预知实现、且实现必须运行时加载时考虑反射。即便如此，也应使用受控模块导入、白名单注册表与明确接口，而不是把外部实现作为任意字符串 `exec`。

> [!note] 决策问题
> “实现晚绑定”不等于“代码必须是字符串”；插件模块、入口点或函数对象通常更安全、更可分析。

### 第18章  切面风格

```python
#!/usr/bin/env python
import sys, re, operator, string, time

#
# The functions
#
def extract_words(path_to_file):
    with open(path_to_file) as f:
        str_data = f.read()
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', str_data).lower().split()
    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)

# The side functionality
def profile(f):
    def profilewrapper(*arg, **kw):
        start_time = time.time()
        ret_value = f(*arg, **kw)
        elapsed = time.time() - start_time
        print "%s(...) took %s secs" % (f.__name__, elapsed)
        return ret_value
    return profilewrapper

# join points
tracked_functions = [extract_words, frequencies, sort]
# weaver
for func in tracked_functions:
    globals()[func.func_name]=profile(func)

word_freqs = sort(frequencies(extract_words(sys.argv[1])))

for (w, c) in word_freqs[0:25]:
    print w, ' - ', c
```

#### 18.1 约束

1. 用对象、模块等抽象分解问题。
2. 不改抽象源码及调用处，把横切功能加入主程序。
3. 由外部绑定机制把抽象与切面织合。

> [!warning] 未纳入源文件
> 原文从 18.1 跳到 18.3，未提供 18.2。

#### 18.3注解

- **面向切面编程**聚合日志、计时、鉴权等横切关注点。
- `profile(f)` 返回 wrapper，在原函数调用前后记录时间并返回原结果。
- `tracked_functions` 声明 join points；循环通过 `globals()` 将原全局名称替换为包装函数，这一步是 weaver。
- 也可直接使用装饰器，但那会在函数源码处显式绑定，违反此例“外部绑定”的约束。

> [!warning] 版本与语义
> `func.func_name` 是 Python 2 属性，Python 3 使用 `func.__name__`。wrapper 未使用 `functools.wraps`，会丢失原函数元信息；原文示例仍按原样保留。

### 第19章  插件风格

原始主程序：

```python
#!/usr/bin/env python
import sys, ConfigParser, imp

def load_plugins():
    config = ConfigParser.ConfigParser()
    config.read("config.ini")
    words_plugin = config.get("Plugins", "words")
    frequencies_plugin = config.get("Plugins", "frequencies")
    global tfwords, tffreqs
    tfwords = imp.load_compiled('tfwords', words_plugin)
    tffreqs = imp.load_compiled('tffreqs', frequencies_plugin)

load_plugins()
word_freqs = tffreqs.top25(tfwords.extract_words(sys.argv[1]))

for (w, c) in word_freqs:
    print w, ' - ', c
```

`config.ini`：

```ini
[Plugins]
;; Options: plugins/words1.pyc, plugins/words2.pyc
words = plugins/words1.pyc
;; Options: plugins/frequencies1.pyc, plugins/frequencies2.pyc
frequencies = plugins/frequencies1.pyc
```

`words1.py`：

```python
import sys, re, string

def extract_words(path_to_file):
    with open(path_to_file) as f:
        str_data = f.read()
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', str_data).lower().split()

    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    stop_words.extend(list(string.ascii_lowercase))

    return [w for w in word_list if not w in stop_words]
```

`words2.py`：

```python
import sys, re, string

def extract_words(path_to_file):
    words = re.findall('[a-z]{2,}', open(path_to_file).read().lower())
    stopwords = set(open('../stop_words.txt').read().split(','))
    return [w for w in words if w not in stopwords]
```

`frequencies1.py`：

```python
import operator

def top25(word_list):
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return sorted(word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)[:25]
```

`frequencies2.py`：

```python
import operator, collections

def top25(word_list):
    counts = collections.Counter(w for w in word_list)
    return counts.most_common(25)
```

#### 19.1 约束

1. 主程序与插件包分开编译/发布。
2. 主程序通过稳定接口调用动态加载对象，不了解具体实现。
3. 替换实现时不修改主程序。
4. 配置文件、路径约定或用户输入等外部说明决定加载哪个包。

> [!note] 接口契约
> 词提取插件必须提供 `extract_words(path)`；频率插件必须提供 `top25(words)`。可替换性的基础是相同协议，而不是文件名相似。

> [!warning] 未纳入源文件
> 原文从 19.1 跳到 19.3，未提供 19.2。

#### 19.3 注解

主程序是轻量 shell：读取 `[Plugins]` 下 `words` 与 `frequencies` 路径，加载模块后组合两阶段。`imp.load_compiled(name, path)` 接收模块名和 `.pyc` 路径并返回模块对象。

> [!warning] 版本与安全
> Python 3 中 `ConfigParser` 改为 `configparser`，`imp` 已弃用并在新版本移除，应使用 `importlib`。插件路径必须受信任；动态加载第三方代码等同执行该代码。

#### 19.4 系统设计应用

| 方案 | 何时适用 | 代价 |
|---|---|---|
| 条件分支/工厂 | 可选实现设计时已知且数量有限 | 工厂随选项增加而修改 |
| 插件 | 实现集合开放、可独立部署 | 发现、版本、权限、依赖更复杂 |
| 动态链接库 | 操作系统/本地扩展 | ABI 与平台兼容成本 |

插件是软件演化和定制的重要机制；滥用会形成“配置深渊”，尤其当插件彼此依赖时，需要额外的依赖解析。

> [!warning] 原文笔误
> “ty-19.py”应为示例前文的 `tf.19.py`；“现代擦做系统”应为“现代操作系统”；“第二部”为“第二步”。

## 第六部分 异常处理（来源：51927ceca0109c03.txt）

> [!abstract] 本部分主线
> 五种风格回答同一问题：失败发生后，是修复并继续、立即终止、沿调用链上抛、用类型契约提前拒绝，还是把不纯 I/O 隔离到受控边界？

### 第20章 构建风格

```python
#!/usr/bin/env python
import sys, re, operator, string, inspect

#
# The functions
#
def extract_words(path_to_file):
    if type(path_to_file) is not str or not path_to_file:
        return []

    try:
        with open(path_to_file) as f:
            str_data = f.read()
    except IOError as e:
        print "I/O error({0}) when opening {1}: {2}".format(e.errno, path_to_file, e.strerror)
        return []
    
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', str_data).lower().split()
    return word_list

def remove_stop_words(word_list):
    if type(word_list) is not list:
        return [] 

    try:
        with open('../stop_words.txt') as f:
            stop_words = f.read().split(',')
    except IOError as e:
        print "I/O error({0}) when opening ../stops_words.txt: {1}".format(e.errno, e.strerror)
        return word_list

    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    if type(word_list) is not list or word_list == []:
        return {}

    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    if type(word_freq) is not dict or word_freq == {}:
        return []

    return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)

#
# The main function
#
filename = sys.argv[1] if len(sys.argv) > 1 else "../input.txt"
word_freqs = sort(frequencies(remove_stop_words(extract_words(filename))))

for tf in word_freqs[0:25]:
    print tf[0], ' - ', tf[1]
```

#### 20.1 约束

1. 每个函数检查参数；不合理时返回可继续处理的替代结果或默认值。
2. 代码块捕获预计错误，失败后设置合理状态并继续剩余流程。

> [!warning] 未纳入源文件
> 原文从 20.1 跳到 20.3，未提供 20.2。

#### 20.3 注解

构建风格强调 best effort：文件打不开就返回空列表，停用词文件打不开就返回未过滤词，空输入继续传播为空结果。

| 优点 | 风险 |
|---|---|
| 用户可能仍得到部分结果 | 默认值可能掩盖根因 |
| 局部故障不拖垮整个流程 | 下游无法区分“真实为空”与“处理失败” |
| 适合允许降级的功能 | 静默回退会制造误导 |

原文无参数运行时默认 `../input.txt`，可能出现用户不知来源的结果；文件不存在时输出 `I/O error: No such file or directory` 更透明。

> [!warning] 原文不一致
> 示例说明命令写 `$ python tf-21.py`，本章标题为第20章，疑为文件编号笔误。错误消息又写 `../stops_words.txt`，代码实际打开 `../stop_words.txt`。

### 第21章 Tantrum风格

```python
#!/usr/bin/env python

import sys, re, operator, string, traceback

#
# The functions
#
def extract_words(path_to_file):
    assert(type(path_to_file) is str), "I need a string!" 
    assert(path_to_file), "I need a non-empty string!" 

    try:
        with open(path_to_file) as f:
            str_data = f.read()
    except IOError as e:
        print "I/O error({0}) when opening {1}: {2}! I quit!".format(e.errno, path_to_file, e.strerror)
        raise e
    
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', str_data).lower().split()
    return word_list

def remove_stop_words(word_list):
    assert(type(word_list) is list), "I need a list!"

    try:
        with open('../stop_words.txt') as f:
            stop_words = f.read().split(',')
    except IOError as e:
        print "I/O error({0}) when opening ../stops_words.txt: {1}! I quit!".format(e.errno, e.strerror)
        raise e

    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    assert(type(word_list) is list), "I need a list!"
    assert(word_list <> []), "I need a non-empty list!"

    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    assert(type(word_freq) is dict), "I need a dictionary!"
    assert(word_freq <> {}), "I need a non-empty dictionary!"

    try:
        return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)
    except Exception as e:
        print "Sorted threw {0}: {1}".format(e)
        raise e

#
# The main function
#
try:
    assert(len(sys.argv) > 1), "You idiot! I need an input file!"
    word_freqs = sort(frequencies(remove_stop_words(extract_words(sys.argv[1]))))

    assert(type(word_freqs) is list), "OMG! This is not a list!"
    assert(len(word_freqs) > 25), "SRSLY? Less than 25 words!"
    for (w, c) in word_freqs[0:25]:
        print w, ' - ', c
except Exception as e:
    print "Something wrong: {0}".format(e)
    traceback.print_exc()
```

#### 21.1 约束

1. 每个函数验证参数，不合理就停止当前执行。
2. 可能失败处记录上下文并把异常重新传回调用链。

> [!warning] 未纳入源文件
> 原文从 21.1 跳到 21.3，未提供 21.2。

#### 21.3 注解

与构建风格不同，Tantrum 风格采取 fail-fast：不自作主张构造默认结果，避免错误状态继续污染后续计算。没有语言级异常的环境常用负数、空指针或全局错误码，调用点必须反复检查。

> [!warning] 工程反例
> `assert` 可被优化模式禁用，不应用于验证用户输入或运行时契约；应显式抛 `TypeError` / `ValueError`。`raise e` 可能改变 traceback，应在原异常上下文直接 `raise`。辱骂式错误消息也不适合生产系统。

### 第21章 消极攻击风格

> [!warning] 原文章号矛盾
> 标题再次写“第21章”，但小节编号为 22.1、22.3、22.8；按原文保留标题，并将小节编号视作第22章内容标识。

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The functions
#
def extract_words(path_to_file):
    assert(type(path_to_file) is str), "I need a string! I quit!" 
    assert(path_to_file), "I need a non-empty string! I quit!" 

    with open(path_to_file) as f:
        data = f.read()
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', data).lower().split()
    return word_list

def remove_stop_words(word_list):
    assert(type(word_list) is list), "I need a list! I quit!"

    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    # add single-letter words
    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

def frequencies(word_list):
    assert(type(word_list) is list), "I need a list! I quit!"
    assert(word_list <> []), "I need a non-empty list! I quit!"

    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freqs):
    assert(type(word_freqs) is dict), "I need a dictionary! I quit!"
    assert(word_freqs <> {}), "I need a non-empty dictionary! I quit!"

    return sorted(word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)

#
# The main function
#
try:
    assert(len(sys.argv) > 1), "You idiot! I need an input file! I quit!"
    word_freqs = sort(frequencies(remove_stop_words(extract_words(sys.argv[1]))))

    assert(len(word_freqs) > 25), "OMG! Less than 25 words! I QUIT!"
    for tf in word_freqs[0:25]:
        print tf[0], ' - ', tf[1]
except Exception as e:
        print "Something wrong: {0}".format(e)
```

#### 22.1 约束

1. 各函数验证自己的参数，无效就抛出。
2. 调用其他函数时，仅捕获能给出有意义处理的错误。
3. 通用异常处理放在调用链较上层，而不是错误发生处立即吞掉。

> [!warning] 未纳入源文件
> 原文未提供 22.2。

#### 22.3 注解

Tantrum 把捕获、记录、重抛散布各层；消极攻击风格让底层异常自然传播，在拥有用户/业务上下文的顶层集中处理。库函数如 `open()` 的错误不在底层无意义地转换。

> [!note] 异常边界
> “捕获后能做什么”决定捕获位置：恢复、增加领域上下文、释放资源或转换协议；若什么也做不了，就让异常上抛。

#### 22.8 构建风格 vs Tantrum vs. 消极攻击风格

| 风格 | 失败后行为 | 捕获位置 | 主要风险 |
|---|---|---|---|
| 构建 | 回退并继续 | 局部 | 掩盖真实失败 |
| Tantrum | 记录并重抛/停止 | 各层分散 | 重复日志、噪声模板 |
| 消极攻击 | 自然传播，在有上下文处处理 | 上层边界 | 顶层反馈过于笼统 |

异常类似受结构限制的 `goto`：只能沿调用栈传播，不可跳到任意位置。一般情况下，若局部没有可靠恢复策略，上抛优于过早捕获。

> [!warning] 原文自相矛盾
> 原文第 3 条称“另外两种风格都能保证程序继续执行”，但 Tantrum 的约束明确要求异常时停止，且其代码重抛；该句与前文不一致，不能据此得出保证继续执行的结论。

### 第23章 声明意图风格

```python
#!/usr/bin/env python
import sys, re, operator, string, inspect

#
# Decorator for enforcing types of arguments in method calls
#
class AcceptTypes():
    def __init__(self, *args):
        self._args = args

    def __call__(self, f):
        def wrapped_f(*args):
            for i in range(len(self._args)):
                if type(args[i]) <> self._args[i]:
                    raise TypeError("Expecting %s got %s" % (str(self._args[i]), str(type(args[i]))))
            return f(*args)
        return wrapped_f
#
# The functions
#
@AcceptTypes(str)
def extract_words(path_to_file):
    with open(path_to_file) as f:
        str_data = f.read()    
    pattern = re.compile('[\W_]+')
    word_list = pattern.sub(' ', str_data).lower().split()
    with open('../stop_words.txt') as f:
        stop_words = f.read().split(',')
    stop_words.extend(list(string.ascii_lowercase))
    return [w for w in word_list if not w in stop_words]

@AcceptTypes(list)
def frequencies(word_list):
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

@AcceptTypes(dict)
def sort(word_freq):
    return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)

word_freqs = sort(frequencies(extract_words(sys.argv[1])))
for (w, c) in word_freqs[0:25]:
    print w, ' - ', c
```

#### 23.1 约束

1. 存在类型实施者。
2. 函数声明期待的参数类型。
3. 实参类型不匹配时抛 `TypeError`，不执行函数体。

> [!warning] 未纳入源文件
> 原文从 23.1 跳到 23.3，未提供 23.2。

#### 23.3 注解

Python 是动态、强类型语言：列表和字符串都可索引，而布尔值不可索引。

```python
>>> ['F','a','l','s','e'][3]
's'
>>> "False"[3]
's'
>>> False[3]
```

`@AcceptTypes(...)` 是类装饰器：构造器保存预期类型，`__call__` 接收函数并返回验证包装器；类型不符时，函数体不会执行。

> [!warning] 适用边界
> 此实现只检查位置参数的精确 `type`，不接受子类、不检查关键字参数、参数数量、空值或范围，也未保留函数元信息。现代 Python 类型注解默认是静态提示，不自动做运行时检查。

### 第24章 隔离风格

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# The Quarantine class for this example
#
class TFQuarantine:
    def __init__(self, func):
        self._funcs = [func]

    def bind(self, func):
        self._funcs.append(func)
        return self

    def execute(self):
        def guard_callable(v):
            return v() if hasattr(v, '__call__') else v

        value = lambda : None
        for func in self._funcs:
            value = func(guard_callable(value))
        print guard_callable(value)

#
# The functions
#
def get_input(arg):
    def _f():
        return sys.argv[1]
    return _f

def extract_words(path_to_file):
    def _f():
        with open(path_to_file) as f:
            data = f.read()
        pattern = re.compile('[\W_]+')
        word_list = pattern.sub(' ', data).lower().split()
        return word_list
    return _f

def remove_stop_words(word_list):
    def _f():
        with open('../stop_words.txt') as f:
            stop_words = f.read().split(',')
        # add single-letter words
        stop_words.extend(list(string.ascii_lowercase))
        return [w for w in word_list if not w in stop_words]
    return _f

def frequencies(word_list):
    word_freqs = {}
    for w in word_list:
        if w in word_freqs:
            word_freqs[w] += 1
        else:
            word_freqs[w] = 1
    return word_freqs

def sort(word_freq):
    return sorted(word_freq.iteritems(), key=operator.itemgetter(1), reverse=True)

def top25_freqs(word_freqs):
    top25 = ""
    for tf in word_freqs[0:25]:
        top25 += str(tf[0]) + ' - ' + str(tf[1]) + '\n'
    return top25

#
# The main function
#
TFQuarantine(get_input)\
.bind(extract_words)\
.bind(remove_stop_words)\
.bind(frequencies)\
.bind(sort)\
.bind(top25_freqs)\
.execute()
```

#### 24.1 约束

1. 核心函数不直接产生 I/O 副作用。
2. I/O 行为必须被包装进计算序列，与纯函数明确分开。
3. 含 I/O 的序列只从主程序边界触发。

> [!warning] 未纳入源文件
> 原文从 24.1 跳到 24.3，未提供 24.2。

#### 24.3 注解

- 同一路径两次读取不保证相同，因为文件可能已改变；I/O 破坏“相同输入必得相同输出”的纯函数性质。
- `get_input`、`extract_words`、`remove_stop_words` 返回 thunk（无参函数），先描述副作用而不执行。
- `TFQuarantine` 收集函数链，直到 `.execute()` 才由 `guard_callable` 逐层求值。
- `frequencies`、`sort` 等纯计算与 I/O 包装在结构上分开。

原文抽象形式：

```python
def func(arg):
	def __f():
		....body...
	return __f
```

原文交互输出：

```python
>> get_input(1)
<function_f at 0x1E4Fc70>
>> get_input(1,2,3)
<function_f at 0x1E4Fc70>
```

> [!warning] 原文示例矛盾
> `get_input(arg)` 只接受一个参数，`get_input(1,2,3)` 按代码会抛 `TypeError`；两个调用也不保证显示同一内存地址。该示例只能用于表达“返回函数时尚未执行 I/O”，不能验证地址或多参数行为。

> [!tip] 价值边界
> 隔离风格不自动减少 I/O 次数，但迫使开发者标记副作用边界；这与**函数式编程**中的 effect isolation 思路一致。

## 第七部分 以数据为中心（来源：be7fd86bff0404f1.txt）

> [!abstract] 本部分主线
> 从“行为优先”转向“数据优先”：把数据长期保存在关系表中、把依赖表达成试算表公式，或把超大数据拆成按需流动的细粒度元素。

### 第25章 持久表风格

```python
#!/usr/bin/env python
import sys, re, string, sqlite3, os.path

#
# The relational database of this problem consists of 3 tables:
# documents, words, characters
#
def create_db_schema(connection):
    c = connection.cursor()
    c.execute('''CREATE TABLE documents (id INTEGER PRIMARY KEY AUTOINCREMENT, name)''')
    c.execute('''CREATE TABLE words (id, doc_id, value)''')
    c.execute('''CREATE TABLE characters (id, word_id, value)''')
    connection.commit()
    c.close()

def load_file_into_database(path_to_file, connection):
    """ Takes the path to a file and loads the contents into the database """
    def _extract_words(path_to_file):
        with open(path_to_file) as f:
            str_data = f.read()    
        pattern = re.compile('[\W_]+')
        word_list = pattern.sub(' ', str_data).lower().split()
        with open('../stop_words.txt') as f:
            stop_words = f.read().split(',')
        stop_words.extend(list(string.ascii_lowercase))
        return [w for w in word_list if not w in stop_words]

    words = _extract_words(path_to_file)

    # Now let's add data to the database
    # Add the document itself to the database
    c = connection.cursor()
    c.execute("INSERT INTO documents (name) VALUES (?)", (path_to_file,))
    c.execute("SELECT id from documents WHERE name=?", (path_to_file,))
    doc_id = c.fetchone()[0]

    # Add the words to the database
    c.execute("SELECT MAX(id) FROM words")
    row = c.fetchone()
    word_id = row[0]
    if word_id == None:
        word_id = 0
    for w in words:
        c.execute("INSERT INTO words VALUES (?, ?, ?)", (word_id, doc_id, w))
        # Add the characters to the database
        char_id = 0
        for char in w:
            c.execute("INSERT INTO characters VALUES (?, ?, ?)", (char_id, word_id, char))
            char_id += 1
        word_id += 1
    connection.commit()
    c.close()

#
# Create if it doesn't exist
#
if not os.path.isfile('tf.db'):
    with sqlite3.connect('tf.db') as connection:
        create_db_schema(connection)
        load_file_into_database(sys.argv[1], connection)

# Now, let's query
with sqlite3.connect('tf.db') as connection:
    c = connection.cursor()
    c.execute("SELECT value, COUNT(*) as C FROM words GROUP BY value ORDER BY C DESC")
    for i in range(25):
        row = c.fetchone()
        if row != None:
            print row[0] + ' - '  + str(row[1])
```

#### 25.1 约束

1. 数据独立于单次程序执行，可被多个程序共享。
2. 输入被建模为一个或多个数据域/类型，并用关系连接各组件。
3. 通过查询而不是重新扫描原始输入解决问题。

> [!warning] 未纳入源文件
> 原文从 25.1 跳到 25.3，未提供 25.2。

#### 25.3 注解

示例用 SQLite 三张表持久化：

| 表 | 关键列 | 粒度 |
|---|---|---|
| `documents` | `id`, `name` | 文档 |
| `words` | `id`, `doc_id`, `value` | 词 |
| `characters` | `id`, `word_id`, `value` | 字符 |

查询 `SELECT value, COUNT(*) ... GROUP BY value ORDER BY C DESC` 直接生成频率排序，避免每次重新解析原文件。

> [!warning] 数据建模问题
> 示例 `words.id`、`characters.id` 未声明主键，且 `word_id = MAX(id)` 后直接作为下一条 ID，可能与已有最大 ID 冲突；文档名重复时 `SELECT id` 也可能返回非唯一行。它用于展示风格，不是生产 schema。

> [!tip] 设计权衡
> 持久化适合重复查询、跨程序共享与增量处理；一次性小文件任务使用数据库可能反而增加 schema、事务与迁移成本。

### 第26章 试算表风格

```python
#!/usr/bin/env python
import sys, re, itertools, operator

#
# The columns. Each column is a data element and a formula.
# The first 2 columns are the input data, so no formulas.
#
all_words = [(), None]
stop_words = [(), None]
non_stop_words = [(), lambda : \
                          map(lambda w : \
                            w if w not in stop_words[0] else '',\
                              all_words[0])]
unique_words = [(),lambda : 
                    set([w for w in non_stop_words[0] if w!=''])]
counts = [(), lambda : 
                map(lambda w, word_list : word_list.count(w), \
                    unique_words[0], \
                    itertools.repeat(non_stop_words[0], \
                                   len(unique_words[0])))]
sorted_data = [(), lambda : sorted(zip(list(unique_words[0]), \
                                       counts[0]), \
                                   key=operator.itemgetter(1), 
                                   reverse=True)]

# The entire spreadsheet
all_columns = [all_words, stop_words, non_stop_words,\
               unique_words, counts, sorted_data]

#
# The active procedure over the columns of data.
# Call this everytime the input data changes, or periodically.
#
def update():
    global all_columns
    # Apply the formula in each column
    for c in all_columns:
        if c[1] != None:
            c[0] = c[1]() 


# Load the fixed data into the first 2 columns
all_words[0] = re.findall('[a-z]{2,}', open(sys.argv[1]).read().lower())
stop_words[0] = set(open('../stop_words.txt').read().split(','))
# Update the columns with formulas
update()

for (w, c) in sorted_data[0][:25]:
    print w, '-', c
```

#### 26.1 约束

1. 以试算表为原型，每列包含当前值和可选公式。
2. 派生列由其他列计算；输入变化后重新计算相关列。

> [!warning] 未纳入源文件
> 原文从 26.1 跳到 26.3，未提供 26.2。

#### 26.3 注释

- `all_words`、`stop_words` 是输入列，公式为 `None`。
- `non_stop_words`、`unique_words`、`counts`、`sorted_data` 是派生列。
- `update()` 按 `all_columns` 顺序调用公式并覆盖每列当前值；因此列表顺序隐含依赖拓扑。

> [!warning] 版本与性能
> `map(function, iterable1, iterable2)` 的多迭代器用法可见于 Python 2；示例对每个唯一词调用 `word_list.count(w)`，最坏接近 $O(un)$。此外它是“全量重算”，并未实现真正的依赖追踪与最小增量更新。

> [!question] 自测
> 若把 `sorted_data` 放到 `counts` 前面，为什么会读到旧值？因为依赖关系没有显式图，计算顺序承担了图的职责。

### 第27章 漂流风格

```python
#!/usr/bin/env python
import sys, operator, string

def characters(filename):
    for line in open(filename):
        for c in line:
            yield c

def all_words(filename):
    start_char = True
    for c in characters(filename):
        if start_char == True:
            word = ""
            if c.isalnum():
                # We found the start of a word
                word = c.lower()
                start_char = False
            else: pass
        else:
            if c.isalnum():
                word += c.lower()
            else:
                # We found end of word, emit it
                start_char = True
                yield word

def non_stop_words(filename):
    stopwords = set(open('../stop_words.txt').read().split(',')  + list(string.ascii_lowercase))
    for w in all_words(filename):
        if not w in stopwords:
            yield w

def count_and_sort(filename):
    freqs, i = {}, 1
    for w in non_stop_words(filename):
        freqs[w] = 1 if w not in freqs else freqs[w]+1
        if i % 5000 == 0:
            yield sorted(freqs.iteritems(), key=operator.itemgetter(1), reverse=True)
        i = i+1
    yield sorted(freqs.iteritems(), key=operator.itemgetter(1), reverse=True)
#
# The main function
#
for word_freqs in count_and_sort(sys.argv[1]):
    print "-----------------------------"
    for (w, c) in word_freqs[0:25]:
        print w, ' - ', c
```

#### 27.1 约束

1. 数据表现为流，而非一次性整体。
2. 函数是流的过滤器/变换器。
3. 上游按下游需求惰性生产。
4. Python 通过可暂停、恢复的协同程序表达这种风格。

> [!warning] 未纳入源文件
> 原文从 27.1 跳到 27.3，未提供 27.2。

#### 27.3 注解

数据路径为：`characters`（字符）→ `all_words`（词）→ `non_stop_words`（过滤词）→ `count_and_sort`（累计快照）→ 输出。

- 包含 `yield` 的函数是**生成器**函数；调用时先返回生成器对象。
- 每次恢复从上一个 `yield` 后继续，并保留局部状态。
- 每处理 **5000** 个词输出一次当前排序快照，末尾再输出最终快照。
- 与流水线的差别：流水线传递整批值，漂流风格让单个数据项按需求穿过各阶段。

> [!warning] 边界问题
> `all_words` 只在遇到非字母数字字符时 `yield word`；若文件最后一个字符属于单词且无分隔符，末词可能丢失。生成器节省输入物化内存，但 `freqs` 仍随唯一词数增长，且每 5000 项全排序仍有成本。

#### 27.4 系统设计中的应用

适合实时数据与超过可用内存的大数据：任何时刻只保留当前处理所需部分。若语言无生成器，可手写**迭代器**，但状态机会更繁琐。

> [!note] 精确结论
> 流式处理降低的是中间数据峰值，并不保证整个算法常量内存；聚合状态、窗口与去重集合仍可能增长。

## 第八部分 并发（来源：be7120eaf1776631.txt）

> [!abstract] 本部分主线
> 三种并发分解：Actor 把状态封装进独立消息参与者；数据空间让 worker 只经共享队列交换；MapReduce 把输入分片后映射，再规约为整体结果。

### 第28章 参与者风格

```python
#!/usr/bin/env python

import sys, re, operator, string
from threading import Thread
from Queue import Queue

class ActiveWFObject(Thread):
    def __init__(self):
        Thread.__init__(self)
        self.name = str(type(self))
        self.queue = Queue()
        self._stop = False
        self.start()

    def run(self):
        while not self._stop:
            message = self.queue.get()
            self._dispatch(message)
            if message[0] == 'die':
                self._stop = True

def send(receiver, message):
    receiver.queue.put(message)

class DataStorageManager(ActiveWFObject):
    """ Models the contents of the file """
    _data = ''

    def _dispatch(self, message):
        if message[0] == 'init':
            self._init(message[1:])
        elif message[0] == 'send_word_freqs':
            self._process_words(message[1:])
        else:
            # forward
            send(self._stop_word_manager, message)
 
    def _init(self, message):
        path_to_file = message[0]
        self._stop_word_manager = message[1]
        with open(path_to_file) as f:
            self._data = f.read()
        pattern = re.compile('[\W_]+')
        self._data = pattern.sub(' ', self._data).lower()

    def _process_words(self, message):
        recipient = message[0]
        data_str = ''.join(self._data)
        words = data_str.split()
        for w in words:
            send(self._stop_word_manager, ['filter', w])
        send(self._stop_word_manager, ['top25', recipient])

class StopWordManager(ActiveWFObject):
    """ Models the stop word filter """
    _stop_words = []

    def _dispatch(self, message):
        if message[0] == 'init':
            self._init(message[1:])
        elif message[0] == 'filter':
            return self._filter(message[1:])
        else:
            # forward
            send(self._word_freqs_manager, message)
 
    def _init(self, message):
        with open('../stop_words.txt') as f:
            self._stop_words = f.read().split(',')
        self._stop_words.extend(list(string.ascii_lowercase))
        self._word_freqs_manager = message[0]

    def _filter(self, message):
        word = message[0]
        if word not in self._stop_words:
            send(self._word_freqs_manager, ['word', word])

class WordFrequencyManager(ActiveWFObject):
    """ Keeps the word frequency data """
    _word_freqs = {}

    def _dispatch(self, message):
        if message[0] == 'word':
            self._increment_count(message[1:])
        elif message[0] == 'top25':
            self._top25(message[1:])
 
    def _increment_count(self, message):
        word = message[0]
        if word in self._word_freqs:
            self._word_freqs[word] += 1 
        else: 
            self._word_freqs[word] = 1

    def _top25(self, message):
        recipient = message[0]
        freqs_sorted = sorted(self._word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)
        send(recipient, ['top25', freqs_sorted])

class WordFrequencyController(ActiveWFObject):

    def _dispatch(self, message):
        if message[0] == 'run':
            self._run(message[1:])
        elif message[0] == 'top25':
            self._display(message[1:])
        else:
            raise Exception("Message not understood " + message[0])
 
    def _run(self, message):
        self._storage_manager = message[0]
        send(self._storage_manager, ['send_word_freqs', self])

    def _display(self, message):
        word_freqs = message[0]
        for (w, f) in word_freqs[0:25]:
            print w, ' - ', f
        send(self._storage_manager, ['die'])
        self._stop = True

#
# The main function
#
word_freq_manager = WordFrequencyManager()

stop_word_manager = StopWordManager()
send(stop_word_manager, ['init', word_freq_manager])

storage_manager = DataStorageManager()
send(storage_manager, ['init', sys.argv[1], stop_word_manager])

wfcontroller = WordFrequencyController()
send(wfcontroller, ['run', storage_manager])

# Wait for the active objects to finish
[t.join() for t in [word_freq_manager, stop_word_manager, storage_manager, wfcontroller]]
```

#### 28.1 约束

1. 以领域对象分解问题。
2. 每个对象有接收消息的队列。
3. 对象封装数据，只公开消息接收接口。
4. 每个对象运行在独立线程。

> [!warning] 未纳入源文件
> 原文从 28.1 跳到 28.3，未提供 28.2。

#### 28.3 注解

参与者（Actor）通过队列异步发送消息；`ActiveWFObject.start()` 启动新线程，`run()` 阻塞于 `queue.get()`，每次串行处理一条消息，收到 `die` 后结束。

消息路径：

1. Controller 请求 Storage 发送词频。
2. Storage 逐词向 StopWordManager 发送 `filter`。
3. StopWordManager 将非停用词发给 WordFrequencyManager。
4. `top25` 消息沿链传递，结果回送 Controller。

> [!warning] 代码级问题
> `WordFrequencyManager` 与 `StopWordManager` 的 `_word_freqs`、`_stop_words` 是类属性，多个实例会共享；`Thread` 内部已有 `_stop` 方法，示例用布尔值覆盖同名属性，可能干扰线程实现。最终只向 Storage 和 Controller 发 `die`，另外两个线程可能仍阻塞，导致 `join()` 无法结束。

#### 28.4 系统设计中的应用

适合无共享内存的分布式组件与消息驱动线程：状态归参与者私有，通信经消息完成。工程上还需定义消息 schema、邮箱容量、失败监督、超时与关闭协议。

> [!note] 与普通共享状态对照
> Actor 的重点不是“每对象一个线程”，而是状态封装与消息协议；实际运行时可由线程池或事件循环承载大量 actor。

### 第29章  数据空间风格

> [!warning] 原文编号矛盾
> 章标题为第29章，但约束与注解写成 28.1、28.3；笔记按原文保留小节编号，并在系统应用处保留 29.4。

```python
#!/usr/bin/env python
import re, sys, operator, Queue, threading

# Two data spaces
word_space = Queue.Queue()
freq_space = Queue.Queue()

stopwords = set(open('../stop_words.txt').read().split(','))

# Worker function that consumes words from the word space
# and sends partial results to the frequency space
def process_words():
    word_freqs = {}
    while True:
        try:
            word = word_space.get(timeout=1)
        except Queue.Empty:
            break
        if not word in stopwords:
            if word in word_freqs:
                word_freqs[word] += 1
            else:
                word_freqs[word] = 1
    freq_space.put(word_freqs)

# Let's have this thread populate the word space
for word in re.findall('[a-z]{2,}', open(sys.argv[1]).read().lower()):
    word_space.put(word)

# Let's create the workers and launch them at their jobs
workers = []
for i in range(5):
    workers.append(threading.Thread(target = process_words))
[t.start() for t in workers]

# Let's wait for the workers to finish
[t.join() for t in workers]

# Let's merge the partial frequency results by consuming
# frequency data from the frequency space
word_freqs = {}
while not freq_space.empty():
    freqs = freq_space.get()
    for (k, v) in freqs.iteritems():
        if k in word_freqs:
            count = sum(item[k] for item in [freqs, word_freqs])
        else:
            count = freqs[k]
        word_freqs[k] = count
        
for (w, c) in sorted(word_freqs.iteritems(), key=operator.itemgetter(1), reverse=True)[:25]:
    print w, '-', c
```

#### 28.1 约束

1. 存在一个或多个并发单元。
2. 存在一个或多个用于存取数据的数据空间。
3. 并发单元只能经数据空间交换数据。

> [!warning] 未纳入源文件
> 本章小节号沿用原文 28.1，且直接跳到 28.3。

#### 28.3 注解

数据空间三种原语：`out/put` 写入并保留数据；`in/get` 取出并删除数据；`read/sense` 读取但不删除。示例使用：

- `word_space`：主线程写入词，**5 个** worker 竞争消费。
- 每个 worker 本地累计部分词频，完成后写入 `freq_space`。
- 主线程 `join()` 后读取部分结果并合并。

> [!warning] 终止协议
> worker 用 `get(timeout=1)` 后遇到一秒空闲便退出，这把“暂时没数据”当成“永远结束”。本例先填满队列再启动 worker 尚可工作；生产者与消费者真正并发时应使用 sentinel、`task_done()/join()` 等明确协议。

#### 29.4 系统设计中的应用

适合数据密集且可横向切分的任务，也可将数据空间放到网络上形成分布式队列。若并发单元需要频繁点对点协调，这种间接共享空间不合适。

> [!note] **并发**安全
> worker 不共享局部频率字典；队列负责线程安全交接，最终在单一主线程规约，减少锁的范围。

### 第30章 Map Reduce风格

```python
#!/usr/bin/env python
import sys, re, operator, string

#
# Functions for map reduce
#
def partition(data_str, nlines):
    """ 
    Partitions the input data_str (a big string)
    into chunks of nlines.
    """
    lines = data_str.split('\n')
    for i in xrange(0, len(lines), nlines):
        yield '\n'.join(lines[i:i+nlines])

def split_words(data_str):
    """ 
    Takes a string,  returns a list of pairs (word, 1), 
    one for each word in the input, so
    [(w1, 1), (w2, 1), ..., (wn, 1)]
    """
    def _scan(str_data):
        pattern = re.compile('[\W_]+')
        return pattern.sub(' ', str_data).lower().split()

    def _remove_stop_words(word_list):
        with open('../stop_words.txt') as f:
            stop_words = f.read().split(',')
        stop_words.extend(list(string.ascii_lowercase))
        return [w for w in word_list if not w in stop_words]

    # The actual work of splitting the input into words
    result = []
    words = _remove_stop_words(_scan(data_str))
    for w in words:
        result.append((w, 1))
    return result

def count_words(pairs_list_1, pairs_list_2):
    """ 
    Takes two lists of pairs of the form
    [(w1, 1), ...]
    and returns a list of pairs [(w1, frequency), ...], 
    where frequency is the sum of all the reported occurrences
    """
    mapping = dict((k, v) for k, v in pairs_list_1)
    for p in pairs_list_2:
        if p[0] in mapping:
            mapping[p[0]] += p[1]
        else:
            mapping[p[0]] = 1
    return mapping.items()

#
# Auxiliary functions
#
def read_file(path_to_file):
    with open(path_to_file) as f:
        data = f.read()
    return data

def sort(word_freq):
    return sorted(word_freq, key=operator.itemgetter(1), reverse=True)

#
# The main function
#
splits = map(split_words, partition(read_file(sys.argv[1]), 200))
splits.insert(0, []) # Normalize input to reduce
word_freqs = sort(reduce(count_words, splits))

for (w, c) in word_freqs[0:25]:
    print w, ' - ', c
```

#### 30.1 约束

1. 输入分成若干块。
2. `map` 把 worker 函数应用于每块，通常可并行。
3. `reduce` 合并各 worker 结果，得到整体输出。

> [!warning] 未纳入源文件
> 原文从 30.1 跳到 30.3，未提供 30.2。

#### 30.3 注解

示例按 **200 行**分片；map 阶段把每个词变成 `(word, 1)`；reduce 阶段反复合并两个频率集合；最后统一降序排序取前 25。

$$\operatorname{reduce}(\operatorname{map}(f,\operatorname{partition}(D)))$$

> [!warning] 版本与可扩展性
> 示例使用 Python 2 的 `xrange`、内置 `reduce`、可 `.insert()` 的 `map` 列表以及 `print` 语句；Python 3 需使用 `range`、`functools.reduce` 并处理 `map` 迭代器。代码虽展示 MapReduce 形态，却先把整个文件读入内存，也没有真正并行执行。

> [!question] 自测
> 要让规约可并行/可任意分组，`count_words` 应满足怎样的结合性？为什么初始空列表可视作单位元？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 单片风格为什么会提高圈复杂度？$CC=E-N+2P$ 中各变量是什么？
> 2. 食谱风格和流水线风格分别如何传递中间状态？
> 3. 代码高尔夫示例为何源码短却可能接近 $O(un)$？
> 4. Python 为什么不能靠尾递归优化处理深递归？
> 5. CPS 把返回值和“下一步”分别放在哪里？
> 6. `TFTheOne.bind()` 如何同时更新值并维持调用链？
> 7. 内省、反射、元编程的能力边界分别是什么？
> 8. 为什么 `exec()` 不是动态选择函数实现的首选？
> 9. 切面中的 join point、wrapper、weaver 分别对应示例哪一部分？
> 10. 工厂与插件分别适合封闭实现集合还是开放实现集合？
> 11. 构建、Tantrum、消极攻击三种错误策略如何取舍？
> 12. 为什么 `assert` 不能承担生产环境输入验证？
> 13. `AcceptTypes` 能检查什么，遗漏了哪些参数/类型语义？
> 14. 隔离风格怎样用 thunk 延迟 I/O？
> 15. 持久表风格的三张表如何关联，原 schema 有哪些缺陷？
> 16. 试算表的列顺序为何隐式承担依赖拓扑？
> 17. 漂流风格降低了哪些内存占用，又保留了哪些增长状态？
> 18. Actor 的状态封装、消息队列和终止协议分别解决什么问题？
> 19. 数据空间的 `put/get/read` 有何语义差异？
> 20. MapReduce 的 partition、map、reduce 如何组成完整词频计算？

## 相关笔记

- [[Python]]
- **编程范式**
- **控制流**
- **数据流**
- **结构化编程**
- **函数式编程**
- **高阶函数**
- **递归**
- **CPS**
- **元编程**
- **面向切面编程**
- **插件架构**
- **异常处理**
- **生成器**
- **迭代器**
- **Actor模型**
- **并发**
- [[MapReduce]]
