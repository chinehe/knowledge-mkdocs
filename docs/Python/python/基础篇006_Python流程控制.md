> 本篇讲 Python 的流程控制：用 `if` 做条件分支，用 `for` / `while` 做循环，以及 Python 3.10 才引入的 `match` 结构化模式匹配。
> 流程控制里大量用到“真值测试”（什么值算真、什么算假），这部分在《基本数据类型》已经讲过，本篇只在用到的地方引用，不再重复列举。

Python 的流程控制和 C / Java / Go 的差别，主要体现在三点，先建立整体印象：

- **靠缩进划分代码块**，没有 `{}`，没有行尾分号，条件也不强制加括号；
- **`for` 只有“遍历可迭代对象”一种形式**，没有 C 风格的 `for (i = 0; i < n; i++)`；
- 循环可以带 `else` 子句，还有功能强大的 `match` 模式匹配——这两个是其他主流语言没有的。

## 1. 条件分支 if / elif / else

最基本的分支结构。条件后面跟冒号 `:`，下一行缩进写分支体。`elif` 是 `else if` 的合并写法，可以有任意多个；`else` 可选。

```python
score = 85
if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

和 C / Java / Go 的区别：条件不用加 `()`（加了不报错，但不地道），分支体不用 `{}`，靠冒号加缩进。从上往下依次判断，第一个为真的分支执行完就结束，不会再判断后面的 `elif`。

### 1.1. 条件里的真值测试

`if` 后面不一定是 `True` / `False`，任何对象都有“真假”。空容器（`''` `[]` `{}` `()` `set()`）、数字 `0`、`None`、`False` 都算假，其余为真（完整规则见《基本数据类型》的“真值测试”一节）。这带来 Python 最常见的判空写法：

```python
items = []

if not items:          # 判空的地道写法
    print("列表为空")

# 不要写成 if len(items) == 0: —— 能用，但不 Pythonic
```

### 1.2. 坑：判断 None 要用 is None，不要用 not x

想表达“这个值是不是 `None`”时，必须用 `is None`，**不能**用 `if not x:` 代替。

- **现象**：用 `if not x:` 判断“x 没有值”，结果 `x = 0`、`x = ""`、`x = []` 时也进了分支，出现莫名其妙的 bug。
- **原因**：`0`、空串、空列表本身就是假值，`not x` 对它们都成立，它根本分不清“是 `None`”还是“是个合法的假值”。
- **解决**：精确判断 `None` 一律用 `is None` / `is not None`。

```python
def greet(name):
    if name is None:       # 精确：只有真的是 None 才成立
        name = "匿名"
    print(f"你好，{name}")

greet(None)                # 你好，匿名
greet("")                  # 你好，       —— 空串是合法输入，没被改成“匿名”
```

### 1.3. 链式比较与三元表达式

Python 支持数学式的**链式比较**，`0 <= i < n` 等价于 `0 <= i and i < n`，比其他语言更直观：

```python
i, n = 3, 10
if 0 <= i < n:
    print("i 在合法范围内")
```

**三元表达式**用 `值A if 条件 else 值B` 的形式，相当于 Java 的 `cond ? a : b`（Go 没有三元运算符）：

```python
x = -5
label = "正数" if x > 0 else "非正数"
print(label)               # 非正数
```

## 2. for 循环

Python 的 `for` 只有一种形式——**遍历一个可迭代对象**，依次把每个元素取出来：

```python
for 变量 in 可迭代对象:
    循环体
```

list、tuple、str、dict、set、`range` 等都可以直接遍历：

```python
for ch in "abc":
    print(ch)              # a b c 逐行打印

for n in [10, 20, 30]:
    print(n)
```

想要“循环固定次数”时，用 `range` 造一个整数序列来遍历（`range` 的详细用法见《数据结构》）：

```python
for i in range(5):         # 0 1 2 3 4
    print(i)
```

对照 Go / Java 的 `for (int i = 0; i < n; i++)`，Python 没有这种 C 风格写法，计数循环一律 `for i in range(n)`。

### 2.1. enumerate：遍历时同时拿到索引和值

需要“下标 + 元素”时，新手常写 `for i in range(len(xs)): x = xs[i]`，这在 Python 里是反模式。地道写法是 `enumerate`：

```python
fruits = ["apple", "banana", "cherry"]

for i, name in enumerate(fruits):
    print(i, name)         # 0 apple / 1 banana / 2 cherry

for i, name in enumerate(fruits, start=1):   # 索引从 1 开始
    print(i, name)         # 1 apple / 2 banana / 3 cherry
```

`enumerate` 每轮吐出一个 `(索引, 值)` 元组，再用解包接成 `i, name` 两个变量。

### 2.2. zip：并行遍历多个序列

要同时遍历多个等长序列，用 `zip` 把它们“拉链”配对，而不是用下标手动对齐：

```python
names = ["Tom", "Jerry", "Spike"]
ages = [3, 2, 5]

for name, age in zip(names, ages):
    print(f"{name}: {age}")
```

注意 `zip` 以**最短**的那个序列为准，多出来的元素会被丢弃：

```python
print(list(zip([1, 2, 3], ["a", "b"])))   # [(1, 'a'), (2, 'b')]  第 3 个 3 被丢掉
```

### 2.3. 遍历字典

直接遍历字典拿到的是**键**；要同时拿键和值，用 `.items()`：

```python
d = {"x": 1, "y": 2, "z": 3}

for k in d:                # 默认遍历 key
    print(k)               # x y z

for k, v in d.items():     # 同时拿 key 和 value
    print(f"{k} = {v}")
```

> 用 `.items()` 比 `for k in d: v = d[k]` 更好——后者每轮多做一次字典查找。

## 3. while 循环

`while` 在条件为真时反复执行，和其他语言基本一致，只是没有括号、靠缩进：

```python
n = 5
while n > 0:
    print(n)
    n -= 1                 # Python 没有 n--，自减用 n -= 1
```

⚠️ Python **没有** `++` / `--`，自增自减一律写 `+= 1` / `-= 1`。

### 3.1. break / continue / pass

- `break`：立即跳出整个循环；
- `continue`：跳过本轮剩余语句，直接进入下一轮；
- `pass`：空语句占位，什么都不做。

```python
for i in range(10):
    if i == 7:
        break              # 到 7 就整体停止
    if i % 2 == 0:
        continue           # 偶数跳过，不执行下面的 print
    print(i)               # 只打印 1 3 5
```

`pass` 存在的原因：Python 的代码块不能为空（不像其他语言可以写空的 `{}`），当语法上需要一个语句、逻辑上又不想做任何事时，用 `pass` 占位：

```python
for item in items:
    pass                   # TODO: 以后再实现
```

## 4. 循环的 else 子句

`for` 和 `while` 都可以跟一个 `else`，这是 Python 特有的。规则是：

> **循环正常跑完（没有被 `break` 中断）时，执行 `else`；只要发生过 `break`，就跳过 `else`。**

最典型的用途是“查找并判断有没有找到”：

```python
nums = [1, 3, 5, 7, 9]
target = 6

for x in nums:
    if x == target:
        print(f"找到 {target}")
        break
else:
    print(f"遍历完也没找到 {target}")    # 没 break，才会执行到这里
```

上面 `target = 6` 不在列表里，循环自然结束、没有 `break`，于是执行 `else`；如果 `target` 换成 `5`，命中后 `break`，`else` 就被跳过。

常见误解：以为 `else` 是“循环一次都没执行时走”。不是——它和 `break` 绑定，不看循环次数。记忆诀窍：把它读成“循环**没被打断**时的收尾动作”。

## 5. match / case 结构化模式匹配

`match` 是 Python 3.10 引入的，比 C / Java 的 `switch` 强得多：它不只是“比值相等”，还能**按数据的结构进行拆解并绑定变量**（更接近 Rust / Scala 的模式匹配）。

基本形状：

```python
match 待匹配对象:
    case 模式1:
        ...
    case 模式2:
        ...
    case _:                # 通配，相当于 default
        ...
```

关键特性：从上往下匹配，**第一个命中的分支执行完就结束，不会穿透**到下一个 `case`（不像 C / Java 的 switch 要手动 `break`）。下面逐类模式看。

### 5.1. 字面量模式与通配符

直接匹配具体的值，`_` 匹配“其他所有情况”：

```python
def http_status(code):
    match code:
        case 200:
            return "OK"
        case 404:
            return "Not Found"
        case _:
            return "其他"
```

### 5.2. 或模式

用 `|` 把多个值合并到一个分支：

```python
match code:
    case 200 | 201 | 204:
        print("成功")
    case 400 | 401 | 404:
        print("客户端错误")
```

### 5.3. 捕获模式

把匹配到的值绑定到一个变量上：

```python
match command:
    case "quit":
        print("退出")
    case other:                     # 匹配任意值，并绑定到 other
        print(f"未知命令：{other}")
```

> ⚠️ 坑：`case other:` 里的 `other` 是一个**绑定变量**（接住任意值），不是“和名为 other 的变量比较”。如果想和一个已有的常量比较，要写成带点号的形式（如 `case Color.RED:`）或用守卫（见 5.6），否则它只会把那个名字当成新变量去绑定。

### 5.4. 序列模式

按列表 / 元组的**结构**来匹配，同时把元素绑定到变量，可配合 `*` 收集剩余部分：

```python
def describe(point):
    match point:
        case [0, 0]:
            return "原点"
        case [x, 0]:                # 第二个是 0，第一个绑定给 x
            return f"在 x 轴上, x={x}"
        case [x, y]:                # 两个元素，分别绑定
            return f"({x}, {y})"
        case [first, *rest]:        # 第一个 + 剩余全部
            return f"首={first}, 余={rest}"

print(describe([0, 0]))             # 原点
print(describe([3, 0]))            # 在 x 轴上, x=3
print(describe([2, 5]))            # (2, 5)
print(describe([1, 2, 3, 4]))      # 首=1, 余=[2, 3, 4]
```

### 5.5. 映射模式

按字典的**键**来匹配，并把对应的值绑定出来。只要求待匹配字典“包含”这些键即可，多余的键不影响匹配：

```python
config = {"type": "http", "port": 8080}

match config:
    case {"type": "http", "port": port}:    # 要求有这两个键，port 绑定其值
        print(f"HTTP 端口 {port}")
    case {"type": "tcp"}:
        print("TCP")
    case _:
        print("其他")
```

### 5.6. 守卫（guard）

在模式后面加 `if 条件`，只有模式匹配**且**条件为真时才命中：

```python
match point:
    case [x, y] if x == y:
        print("在对角线上")
    case [x, y]:
        print("其他点")
```

## 6. 小结

- 分支用 `if / elif / else`，靠缩进分块；判空用 `if not x:`，判 `None` 用 `is None`。
- `for` 只遍历可迭代对象：计数用 `range`，带索引用 `enumerate`，并行遍历用 `zip`，字典用 `.items()`。
- `while` 做条件循环，配 `break` / `continue` / `pass`；Python 没有 `++` / `--`。
- 循环的 `else` 在“未被 `break` 打断”时执行，适合查找场景。
- `match / case` 支持字面量、或模式、捕获、序列、映射、守卫等多种模式，能解构数据，是比 `switch` 更强的分支工具。
