> 本篇讲 Python 的迭代器与生成器：从 `for` 循环赖以工作的“可迭代协议”讲起，到如何自己实现迭代器、如何用生成器 `yield` 一个函数顶掉一整个迭代器类，再到 `yield from`、标准库 `itertools`，最后落到这套机制真正的价值——惰性求值。
> 这是 Python 区别于多数语言、也是大量框架（如 Web 框架的流式响应、测试框架的 fixture）底层大量使用的机制，吃透它才能看懂地道代码。

Python 把“能被 `for` 遍历”抽象成了一套统一协议。无论是内置的 `list`、`str`、`dict`，还是文件对象、数据库游标、网络数据流，只要遵守这套协议，就能用同样的 `for x in obj` 去消费。理解这套协议，是理解后面一切的地基。

## 1. 可迭代协议：for 循环背后发生了什么

### 1.1. 可迭代对象与迭代器

先区分两个很容易混的概念：

- **可迭代对象（iterable）**：能被 `for` 遍历的东西。判断标准是“它实现了 `__iter__()` 方法”。`list`、`tuple`、`dict`、`set`、`str`、`range`、文件对象都是可迭代对象。
- **迭代器（iterator）**：真正“记录遍历到哪了”的对象。判断标准是“它实现了 `__next__()` 方法”。每调一次 `__next__()` 吐出下一个值，没有值了就抛 `StopIteration`。

两者的核心分工：**可迭代对象不自己记录进度，迭代器才记录进度**。一个 `list` 之所以能被 `for` 遍历很多遍，正是因为每次遍历都从它身上拿到一个全新的、从头开始的迭代器。

### 1.2. iter() 与 next() 与 StopIteration

两个内置函数分别对应上面两个协议方法：

- `iter(x)` → 调用 `x.__iter__()`，**从一个可迭代对象拿到一个迭代器**；
- `next(it)` → 调用 `it.__next__()`，**从迭代器取下一个值**，取尽后抛 `StopIteration`。

```python
data = [10, 20, 30]

it = iter(data)            # 从可迭代对象拿到迭代器
print(type(it))            # <class 'list_iterator'>

print(next(it))            # 10
print(next(it))            # 20
print(next(it))            # 30

next(it)                   # 再取就抛 StopIteration
```

`StopIteration` 不是“出错”，而是迭代器用来表示“没有更多元素了”的正常信号。手动用 `next` 时需要自己捕获它：

```python
it = iter([1, 2])
while True:
    try:
        print(next(it))
    except StopIteration:
        print("取尽了")
        break
```

### 1.3. for 循环的等价脱糖

把上面两步合起来，就是 `for` 的真实工作方式。`for x in data:` 本质上等价于：

```python
# for x in data:
#     循环体
# 等价于下面这段：
_it = iter(data)           # 1. 先拿到迭代器
while True:
    try:
        x = next(_it)      # 2. 反复取下一个
    except StopIteration:  # 3. 取尽了就停
        break
    循环体
```

记住这三步（先 `iter` 一次、再反复 `next`、靠 `StopIteration` 收尾），后面几乎所有现象都能从这里推出来。不只是 `for`，所有“消费可迭代对象”的地方——`list()`、`tuple()`、`sum()`、`max()`、`zip()`、`in`、以及解包 `a, b, c = obj`——第一步都是先对参数调用 `iter()`。

### 1.4. 为什么迭代器自己也要实现 __iter__

很多说法把协议简化成“可迭代对象有 `__iter__`、迭代器有 `__next__`”，听起来像干净的二分。但 Python 的真实规定是：

> **一个合格的迭代器，必须同时实现 `__next__` 和 `__iter__`，并且 `__iter__` 返回自身（`return self`）。** 也就是说，迭代器本身也是一个可迭代对象。

原因正是 1.3 说的：所有消费点第一步都要 `iter()`。如果一个对象只实现了 `__next__`、没有 `__iter__`，那它无法通过 `iter()` 这一关，不能直接进 `for`、也不能喂给 `list()` / `sum()`，会报 `TypeError: ... object is not iterable`。

让 `__iter__` 返回自身，带来一个实用场景——**先手动取几个，再用 `for` 接着遍历剩下的**：

```python
it = iter([1, 2, 3, 4, 5])
print(next(it))            # 1  —— 先手动消费一个
for x in it:               # for 对 it 调 iter(it)，返回 it 自身（进度还在 2）
    print(x)               # 2 3 4 5  —— 从上次停下处接着走
```

`for x in it` 这行会对 `it` 调 `iter(it)`；因为迭代器的 `__iter__` 返回它自己（且进度保留），`for` 才能从 `next` 停下的地方继续。写迭代器时，`__iter__(self): return self` 基本是固定搭配。

### 1.5. 容器可反复遍历，迭代器一次性

迭代器的进度存在它自己身上，所以**遍历一遍就耗尽了**，再遍历什么都没有。而像 `list` 这样的容器可以反复遍历，是因为它每次被 `iter()` 时都**新建一个全新的迭代器**：

```python
data = [1, 2, 3]
print(data is iter(data))  # False —— iter(list) 返回的是另一个迭代器对象，不是 list 自己

a = iter(data)
b = iter(data)             # 同一个 list，iter 出两个互相独立的迭代器
print(next(a))             # 1
print(next(a))             # 2
print(next(b))             # 1  —— b 有自己的进度，从头开始
```

“容器每次产出新迭代器 → 可反复遍历”“迭代器自带进度 → 一次性”这组对照，是后面理解生成器“为什么一次性”的钥匙。

## 2. 自定义迭代器

让自己写的类能被 `for` 遍历，只要按协议实现对应方法即可。有两种范式。

### 2.1. 自己既是容器又是迭代器（一次性）

最省事的写法：让一个类同时实现 `__iter__`（返回自身）和 `__next__`。它既是可迭代对象、又是自己的迭代器。

```python
class Countdown:
    """从 n 倒数到 1"""

    def __init__(self, n: int) -> None:
        self.current = n

    def __iter__(self) -> "Countdown":
        return self                 # 我自己就是迭代器

    def __next__(self) -> int:
        if self.current <= 0:
            raise StopIteration     # 没有更多了，用异常收尾
        value = self.current
        self.current -= 1
        return value
```

它能正常进 `for`、喂给 `list()`：

```python
cd = Countdown(3)
print(list(cd))                     # [3, 2, 1]
print(list(cd))                     # []  —— 进度耗尽，自迭代器是一次性的
```

缺点就是**一次性**：进度 `self.current` 存在对象自己身上，遍历一遍就空了。

### 2.2. 容器与迭代器分离（可反复遍历）

要支持反复遍历，就模仿 `list` 的做法：让容器的 `__iter__` **每次都返回一个新建的迭代器**，进度记在那个独立迭代器上，容器自己不记进度。

```python
class NumberRange:
    """可反复遍历的容器：[start, end)"""

    def __init__(self, start: int, end: int) -> None:
        self.start = start
        self.end = end

    def __iter__(self) -> "NumberRangeIterator":
        return NumberRangeIterator(self.start, self.end)   # 每次都给一个新的


class NumberRangeIterator:
    """真正记录进度的迭代器"""

    def __init__(self, start: int, end: int) -> None:
        self.current = start
        self.end = end

    def __iter__(self) -> "NumberRangeIterator":
        return self

    def __next__(self) -> int:
        if self.current >= self.end:
            raise StopIteration
        value = self.current
        self.current += 1
        return value
```

```python
nr = NumberRange(1, 4)
print(list(nr))                     # [1, 2, 3]
print(list(nr))                     # [1, 2, 3]  —— 每次 iter 都是新迭代器，可反复遍历
```

两种范式的取舍：需要反复遍历同一个数据源，就把容器和迭代器分开；只需遍历一次，自迭代器更省事。不过——这一整套样板（`__init__` 存进度、`__next__` 判边界、手动 `raise StopIteration`）其实都能用生成器消掉，见下一节。

## 3. 生成器函数 yield

### 3.1. 含 yield 即生成器函数

规则极简单：**函数体里只要出现 `yield`，这个函数就是“生成器函数”。** 它有两个和普通函数截然不同的行为。

第一，**调用它不执行函数体，而是返回一个“生成器对象”**：

```python
def gen():
    print("开始")
    yield 1

g = gen()                  # 注意：这里 "开始" 不会打印！只是拿到生成器对象
print(type(g))             # <class 'generator'>
```

这个生成器对象**天生就是一个迭代器**——`__iter__`（自动返回 self）和 `__next__` 都由 Python 帮你实现好了。所以第 2 节那些手写的协议方法，用生成器时一个都不用写。

### 3.2. 暂停与恢复：冻结现场

第二，**每次 `next()` 执行到下一个 `yield` 就暂停并吐值，下次 `next()` 从暂停处继续**。这是生成器的灵魂。普通函数一进一出、局部变量用完就销毁；生成器函数碰到 `yield` 会**冻结现场**——局部变量、执行到第几行，全部保留，把 `yield` 后面的值交出去；下次 `next()` 时从 `yield` 的下一行**解冻继续**。函数执行到末尾（或遇到 `return`）时，自动帮你抛 `StopIteration`。

```python
def three_steps():
    print("  >>> 进入函数")
    yield "A"
    print("  >>> 从 A 之后继续")
    yield "B"
    print("  >>> 从 B 之后继续")
    yield "C"


g = three_steps()
print("拿到生成器，函数体还没跑")
print(next(g))             # 执行到第一个 yield，吐 "A"
print(next(g))             # 从 A 之后继续，吐 "B"
print(next(g))             # 从 B 之后继续，吐 "C"
```

运行后会输出（注意 `print` 的交错顺序，这是“暂停/恢复”的铁证）：

```text
拿到生成器，函数体还没跑
  >>> 进入函数
A
  >>> 从 A 之后继续
B
  >>> 从 B 之后继续
C
```

再调一次 `next(g)` 会从 `"C"` 之后继续、走到函数末尾，抛 `StopIteration`。

### 3.3. 用生成器替掉迭代器类

第 2.2 节那十几行的“容器 + 迭代器”两个类，用一个生成器函数的几行逻辑就能等价实现：

```python
def number_range(start: int, end: int):
    current = start
    while current < end:
        yield current
        current += 1
```

对照 `NumberRangeIterator`：局部变量 `current` 扮演了之前的 `self.current`，`while` 的条件就是之前 `__next__` 里的边界判断，`yield` 吐值 + 函数结束自动 `StopIteration`，替掉了手写的 `return` + `raise`。进度由生成器自己冻结保存，完全不用操心。它能像任何迭代器一样用：

```python
print(list(number_range(1, 5)))    # [1, 2, 3, 4]
print(sum(number_range(1, 101)))   # 5050
for x in number_range(1, 4):
    print(x)                        # 1 2 3
```

需要注意：生成器对象和自迭代器一样是**一次性**的——`g = number_range(1, 5)` 遍历完就空了。但 `list(number_range(1, 5))` 每次都重新调用函数、拿到新的生成器对象，所以能反复用。

## 4. 生成器表达式

### 4.1. 语法与惰性

把列表推导式的方括号换成圆括号，就是生成器表达式。差别只在一件关键的事上：

```python
[x * 2 for x in xs]        # 列表推导式 → 立刻算完，返回一个完整的 list
(x * 2 for x in xs)        # 生成器表达式 → 什么都不先算，返回一个生成器对象（惰性）
```

- **列表推导式是“急切（eager）”的**：当场把所有元素算出来塞进 list，占用 N 个元素的内存。
- **生成器表达式是“惰性（lazy）”的**：啥也不先算，返回一个生成器；每 `next()` 一次才现算一个值，全程只占 1 个元素的内存。

```python
gen = (x * 2 for x in range(5))
print(type(gen))           # <class 'generator'>  —— 不是 list
print(next(gen))           # 0  —— 这时才算第一个
print(next(gen))           # 2
```

生成器表达式同样支持 `if` 过滤，也同样是一次性的：

```python
evens = (x for x in range(10) if x % 2 == 0)
print(list(evens))         # [0, 2, 4, 6, 8]
print(list(evens))         # []  —— 已耗尽
```

### 4.2. 与列表推导式如何选

- 结果要**反复用 / 取下标 / 求 `len` / 切片** → 用列表推导式（拿到真正的 list）；
- 结果**只遍历一次**，尤其数据量大或要喂给聚合函数 → 用生成器表达式，省内存。

### 4.3. 作唯一实参时省括号

生成器表达式最常见的用法是直接喂给 `sum` / `max` / `min` / `any` / `all` / `"".join` 这类“吃可迭代对象”的函数。当它是函数的**唯一实参**时，外层函数的圆括号可以兼作生成器表达式的括号，不必写两层：

```python
sum((x * x for x in range(10)))    # 可以这样
sum(x * x for x in range(10))      # 更常见：省掉内层括号
```

这么写的好处是**不会先建中间 list**。`sum([x * x for x in range(10 ** 8)])` 会先造一个一亿元素的 list，极可能撑爆内存；`sum(x * x for x in range(10 ** 8))` 则一个一个算、一个一个加，内存恒定。

```python
print(sum(x * x for x in range(1, 11)))            # 385
print(max(len(w) for w in ["a", "abc", "ab"]))     # 3
print(any(x > 100 for x in range(5)))              # False
print(all(x >= 0 for x in range(5)))               # True
```

## 5. yield from：委托给另一个可迭代对象

### 5.1. 逐个转交语义

有时一个生成器想把“另一个可迭代对象里的值，原样一个个转交出去”。朴素写法是手写一个 `for` 转发：

```python
def chain_two(a, b):
    for x in a:
        yield x
    for x in b:
        yield x
```

`yield from` 就是这段 `for ... yield x` 的语法糖，一行顶一个循环：

```python
def chain_two(a, b):
    yield from a
    yield from b
```

记法：**`yield from 可迭代对象` = 把这个可迭代对象里的每个值逐个 `yield` 出去**。注意是逐个转交，不是把整个对象当成一个值 `yield`。两者区别：

```python
def wrong():
    yield [1, 2, 3]        # 只 yield 一个值：整个 list

def right():
    yield from [1, 2, 3]   # yield 三个值：1、2、3

print(list(wrong()))       # [[1, 2, 3]]
print(list(right()))       # [1, 2, 3]
```

### 5.2. 拼接与递归展平

用途之一是把多个数据源拼成一条流：

```python
def chain_all(*iterables):
    for it in iterables:
        yield from it

print(list(chain_all([1, 2], (3, 4), "ab")))   # [1, 2, 3, 4, 'a', 'b']
```

`yield from` 配递归尤其顺手，因为被委托的对象可以是“生成器自己”。把任意深度的嵌套 list 拍平成一维：

```python
def flatten(nested):
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)   # 子列表 → 递归，把递归结果逐个转交
        else:
            yield item                 # 普通元素 → 直接吐

print(list(flatten([1, [2, 3, [4, 5]], [6, [7, [8]]]])))   # [1, 2, 3, 4, 5, 6, 7, 8]
```

这段改用 `for x in flatten(item): yield x` 也能跑，但 `yield from` 更贴合意图：子生成器产出的每个值，接着往上一层转交。

> 补充（进阶，初学可跳过）：`yield from` 除了转发值，还会把外部通过 `.send()` / `.throw()` 送进来的数据转发给子生成器，并接住子生成器 `return` 的返回值。这在用生成器实现协程时才会用到，日常把它当“委托逐个转交”理解即可。

## 6. itertools 常用工具

`itertools` 是标准库里一组“返回迭代器、全程惰性”的工具函数，第 5 节手写的 `chain_all` 它早就内置了。用前先 `import itertools`，或按需 `from itertools import ...`。下面挑最常用的几个。

### 6.1. 无限迭代器 count / cycle / repeat

这三个会**永远**产出值，必须配合“截断”手段（`islice`、循环里 `break` 等）使用，否则死循环。

```python
from itertools import count, cycle, repeat

# count(start, step)：无限计数
for x in count(10, 5):
    print(x)               # 10, 15, 20, ...
    if x >= 25:
        break

# cycle(iterable)：把一个序列无限循环
c = cycle("AB")
print([next(c) for _ in range(5)])     # ['A', 'B', 'A', 'B', 'A']

# repeat(value, times)：重复某个值，times 省略则无限
print(list(repeat(9, 3)))              # [9, 9, 9]
```

### 6.2. islice：给迭代器切片

生成器 / 迭代器**不能用 `it[1:5]` 切片**（它没有 `__getitem__`）。要取“第几个到第几个”，用 `islice`，参数和普通切片一致 `islice(可迭代, start, stop, step)`，或只给一个 `stop`：

```python
from itertools import islice, count

# 从无限的 count 里取前 5 个 —— 这是截断无限迭代器的标准手段
print(list(islice(count(0, 10), 5)))       # [0, 10, 20, 30, 40]
print(list(islice(range(100), 2, 10, 3)))  # [2, 5, 8]
```

### 6.3. chain：拼接多个可迭代对象

把若干可迭代对象首尾相接成一条流，等价于第 5 节手写的 `chain_all`：

```python
from itertools import chain

print(list(chain([1, 2], (3, 4), "ab")))   # [1, 2, 3, 4, 'a', 'b']
```

### 6.4. groupby：按相邻 key 分组

`groupby(可迭代, key=函数)` 把**相邻的、key 相同**的元素归成一组，产出 `(key值, 该组的子迭代器)`。它有两个必须知道的坑。

**坑一：只合并相邻元素，不做全局分组。** 想按某个字段真正分组，必须**先按同一个 key 排序**，让相同 key 的元素挨到一起：

```python
from itertools import groupby

words = ["apple", "avocado", "banana", "blueberry", "cherry"]
words.sort(key=lambda w: w[0])          # 先排序！否则分组会乱
for first_letter, group in groupby(words, key=lambda w: w[0]):
    print(first_letter, list(group))
```

运行后会输出：

```text
a ['apple', 'avocado']
b ['banana', 'blueberry']
c ['cherry']
```

- **现象**：不排序直接 `groupby`，同一个 key 的元素若没挨在一起，会被拆成多个组。
- **原因**：`groupby` 只比较“相邻”元素的 key，key 一变就开一个新组。
- **解决**：先用同一个 key 函数 `sort`（或 `sorted`），再 `groupby`。

**坑二：那个 `group` 是惰性子迭代器，且共享底层数据。** 一旦进入下一组，上一组的 `group` 就失效了。所以要留着用，必须当场 `list(group)` 物化，不能把 `group` 本身存起来留到循环外。

## 7. 惰性求值的工程价值

前面讲的都是“怎么用”，这一节回答“为什么要有这套东西”。迭代器 / 生成器带来的惰性求值，核心价值有三个。

### 7.1. 恒定内存处理大数据：文件逐行迭代

最典型的例子是**文件对象本身就是一个逐行迭代器**。直接 `for line in f` 是一次读一行、用完即弃，内存只占一行；而 `f.readlines()` 会把整个文件一次性读进内存。处理几个 GB 的日志时，差别就是“跑得动”和“内存溢出”。

```python
with open("access.log", encoding="utf-8") as f:
    for line in f:             # 惰性：一次一行，再大的文件也不爆内存
        if "ERROR" in line:
            print(line.rstrip())
```

（`with open(...)` 的文件读写细节见《输入与输出》；这里只强调文件对象天然是惰性逐行迭代器这一点。）

### 7.2. 流水线组合，中间不物化

多个生成器可以首尾相接搭成“流水线”，像 Unix 管道 `cat | grep | awk`。每一级都惰性，**全程不会在任何一步造出完整的中间 list**，数据一个一个流过所有阶段：

```python
numbers = range(1, 1_000_001)                # 一百万，range 本身就惰性
squares = (x * x for x in numbers)           # 级 1：平方
evens = (s for s in squares if s % 2 == 0)   # 级 2：过滤偶数
# 到这里一个值都还没真正算，evens 只是一张"配方"

from itertools import islice
print(sum(islice(evens, 5)))                 # 只取前 5 个求和：4+16+36+64+100 = 220
```

### 7.3. 短路与无限序列

因为是“要一个算一个”，配合 `next` / `any` / `all` / `islice` 可以**半路喊停**，根本不扫完全部数据，甚至能在**无限序列**上安全操作：

```python
from itertools import count

# count(1) 是无限的，但 next 找到第一个满足条件的就停下
first_big_square = next(x * x for x in count(1) if x * x > 1000)
print(first_big_square)        # 1024（即 32 * 32）
```

一句话收口：**急切（list）= 立刻全算、占满内存、适合反复用；惰性（迭代器 / 生成器）= 按需现算、恒定内存、可组合、可短路、能表达无限。** 数据量大、只过一遍、或要搭流水线时，优先选惰性。

## 8. 小结

- **可迭代协议**：可迭代对象实现 `__iter__`，迭代器同时实现 `__next__` 和 `__iter__`（返回自身）。`iter()` 从可迭代对象拿迭代器，`next()` 取值，取尽抛 `StopIteration`。`for` 的本质是“先 `iter` 一次、再反复 `next`、靠 `StopIteration` 收尾”。
- 容器每次 `iter()` 产出新迭代器，故可反复遍历；迭代器自带进度，故一次性。
- **自定义迭代器**有两种范式：自己既是容器又是迭代器（一次性），或容器与迭代器分离（可反复遍历）。
- **生成器函数**：含 `yield` 即是；调用返回生成器对象（天生迭代器）；执行到 `yield` 暂停并冻结现场、下次从该处恢复；函数结束自动 `StopIteration`。一个生成器函数能替掉整个手写迭代器类。
- **生成器表达式** `(expr for ...)` 是推导式的惰性版；作函数唯一实参时内层括号可省，避免建中间 list。
- **`yield from 可迭代`** 逐个转交其每个值，适合拼接与递归展平。
- **`itertools`**：`count`/`cycle`/`repeat`（无限，需截断）、`islice`（迭代器切片）、`chain`（拼接）、`groupby`（按相邻 key 分组，需先排序，group 是惰性子迭代器）。
- **惰性求值的价值**：恒定内存处理超大 / 无限数据、流水线组合不物化、短路提前停止。
