> 本篇讲函数：定义与调用、返回值、完整的参数体系（默认值、`*args`、`**kwargs`、keyword-only、positional-only）、文档字符串、类型注解、作用域与闭包、`lambda`，以及几个高频踩坑点。

Python 的函数和 C / Java / Go 在“怎么传参”上差别最大：它同时支持按位置传、按名字传、默认值、收集任意多个参数等多种形态，因此一个函数就能支持丰富的可选参数和多种调用写法。

## 1. 定义与调用

用 `def` 定义函数，函数名后跟参数列表，冒号 `:` 之后缩进写函数体：

```python
def greet(name):
    return f"你好，{name}"

print(greet("Tom"))        # 你好，Tom
```

和 C / Java / Go 不同，参数默认不写类型（可选加注解，见 §5），靠缩进划分函数体，没有 `{}`。

Python 的函数是**一等对象**：可以赋值给变量、放进容器、当参数传给别的函数、也可以当返回值。这是后面闭包和装饰器的基础。

```python
def shout(text):
    return text.upper()

f = shout                  # 把函数本身赋值给变量（注意没有括号）
print(f("hello"))          # HELLO
```

## 2. 返回值

用 `return` 返回结果。如果函数没有 `return`，或只写了 `return` 不带值，返回的是 `None`：

```python
def no_return():
    pass

def bare_return():
    return

print(no_return())         # None
print(bare_return())       # None
```

对照 Java / Go 必须声明返回类型，Python 不声明，返回什么类型都行，什么都不返回就是 `None`。

### 2.1. 多返回值（本质是返回元组）

Python 支持“多返回值”，和 Go 类似，但机制是：把多个值打包成一个**元组**返回，再在接收处解包。

```python
def min_max(nums):
    return min(nums), max(nums)    # 实际返回元组 (最小值, 最大值)

lo, hi = min_max([3, 1, 4, 1, 5])  # 解包接收
print(lo, hi)                      # 1 5

result = min_max([3, 1, 4])        # 不解包，拿到的就是一个元组
print(result)                      # (1, 4)
```

## 3. 参数体系

这是函数这一章的重点。Python 的传参方式远比 C / Java / Go 灵活，下面逐类讲。

### 3.1. 位置参数与关键字参数

同一个函数，调用时既能按位置传，也能按参数名传（关键字传参）：

```python
def divide(a, b):
    return a / b

print(divide(10, 2))       # 位置传参：a=10, b=2
print(divide(b=2, a=10))   # 关键字传参：用名字指定，顺序随意
print(divide(10, b=2))     # 混用：位置实参必须在关键字实参前面
```

关键字传参是 Python 特有的便利，调用处可读性更高、顺序无所谓。规则：**位置实参必须写在关键字实参前面**，像 `divide(a=10, 2)` 这样会直接报语法错误。

### 3.2. 默认值参数

给参数设默认值，调用时可以省略：

```python
def greet(name, greeting="你好"):
    return f"{greeting}，{name}"

print(greet("Tom"))                  # 你好，Tom
print(greet("Tom", "早上好"))         # 早上好，Tom
print(greet("Tom", greeting="晚上好"))  # 晚上好，Tom
```

规则：**有默认值的参数必须排在没有默认值的参数后面**。

> ⚠️ 默认值如果是列表、字典这类可变对象，会埋下一个经典的 bug，详见文末“常见陷阱”。

#### 和“函数重载”的关系（给有 Java / C++ 背景的读者）

函数重载指**同名、不同参数列表（个数或类型），由编译器在调用处按实参匹配选中哪一个函数体**。它通常服务两类需求：

- **(a) 按参数类型 / 个数提供不同的实现**（如 `area(Circle)` 与 `area(Rect)` 是两套逻辑）；
- **(b) 提供可选参数、多种调用形态的便利重载**（如 `connect(host)` 与 `connect(host, timeout)`，往往只是带默认值地转调）。

Python **不支持函数重载**（同名函数后定义的会覆盖先定义的），这两类需求分别用别的方式表达：

- 对 (b)，用默认值 + `*args` / `**kwargs` 在**同一个函数**里实现，无需写多个重载；
- 对 (a)，靠运行时 `isinstance` 分支判断，或标准库的 `functools.singledispatch` 做分派。

> 注意：默认值和重载机制上不是一回事——重载是“多个函数体按签名静态选择”，默认值是“一个函数体 + 可选参数”，只能覆盖 (b) 这类场景，覆盖不了 (a)。另有 `typing.overload`，但它只是给类型检查器声明多个签名用，不产生运行时分派。

Go 则两者都不支持（既无重载也无默认参数），(b) 类需求靠可变参数 `...T` 或“选项结构体 / 函数式选项模式”，(a) 类靠类型断言或接口。

### 3.3. *args：收集多余的位置参数

参数名前加一个 `*`，会把调用时多出来的位置实参打包成一个**元组**：

```python
def total(*args):
    print(args)            # 是个元组
    return sum(args)

print(total(1, 2, 3))      # args = (1, 2, 3) -> 6
print(total())             # args = () -> 0
```

概念等同于 Go 的 `func total(args ...int)`、Java 的 `int... args`。

### 3.4. **kwargs：收集多余的关键字参数

参数名前加两个 `*`，会把多出来的关键字实参打包成一个**字典**：

```python
def config(**kwargs):
    print(kwargs)          # 是个字典

config(host="localhost", port=8080)
# {'host': 'localhost', 'port': 8080}
```

`args` / `kwargs` 是约定俗成的名字（来自 arguments / keyword arguments），照用即可。

### 3.5. keyword-only 参数

在参数列表里单独放一个 `*`，它**后面**的参数只能用关键字方式传，不能按位置传。常用于强制调用处写清参数名、避免位置混淆：

```python
def connect(host, *, timeout=30, retries=3):
    print(host, timeout, retries)

connect("localhost", timeout=10)      # OK
# connect("localhost", 10)            # 报错：10 无法按位置传给 timeout
```

### 3.6. positional-only 参数

在参数列表里放一个 `/`，它**前面**的参数只能按位置传，不能用关键字（Python 3.8+）。自己写得少，但阅读标准库或 C 实现的函数签名时会遇到：

```python
def power(base, exp, /):
    return base ** exp

print(power(2, 3))         # OK -> 8
# power(base=2, exp=3)     # 报错：base/exp 是 positional-only
```

### 3.7. 完整的参数顺序

全部形态一起用时，顺序是固定的：

```python
def f(pos_only, /, normal, *args, kw_only, **kwargs):
    ...
# positional-only / 普通参数 / *收集位置 / keyword-only / **收集关键字
```

### 3.8. 调用时解包

调用时用 `*` 把一个序列拆成位置实参，用 `**` 把一个字典拆成关键字实参（和定义时的收集正好相反）：

```python
def add(a, b, c):
    return a + b + c

args = [1, 2, 3]
print(add(*args))                  # 相当于 add(1, 2, 3) -> 6

kwargs = {"a": 1, "b": 2, "c": 3}
print(add(**kwargs))               # 相当于 add(a=1, b=2, c=3) -> 6
```

## 4. 文档字符串

函数体第一行的字符串字面量是**文档字符串**（docstring），一般用三引号写，描述函数用途。它会被存到 `函数.__doc__`，也是内置 `help()` 的来源：

```python
def add(a, b):
    """返回 a 和 b 的和。"""
    return a + b

print(add.__doc__)         # 返回 a 和 b 的和。
```

对照 Go 的 `//` 文档注释、Java 的 Javadoc——Python 的 docstring 是语言内建、能在**运行时**读到的对象属性。

## 5. 类型注解入门

Python 是动态类型，但可以给参数和返回值加**类型注解**：

```python
def multiply(a: int, b: int) -> int:
    return a * b
```

`a: int` 是参数注解，`-> int` 是返回值注解，语义上类似 Go 的 `func multiply(a int, b int) int`。

关键区别：**注解默认不强制**，运行时不检查类型，传错类型也不会报错，它是给人看、给 IDE 和 `mypy` / `pyright` 这类静态检查工具用的。

```python
print(multiply("ab", 3))   # 居然能跑，输出 ababab（字符串重复 3 次）
```

变量和函数注解的基础用法见《基础语法》的“类型提示”一节；泛型、`Optional`、`Protocol`、`dataclass` 等深入内容见进阶篇的类型注解专题。建议从一开始就坚持写注解，把静态语言的安全感带进来。

## 6. 作用域与闭包

> 《基础语法》篇已给出 `global` / `nonlocal` / LEGB 的入门示例，这里补充赋值引发的陷阱与闭包。

### 6.1. LEGB 查找规则

用到一个变量名时，Python 按从里到外的顺序查找，找到就停：

- **L**ocal —— 当前函数内部
- **E**nclosing —— 外层（嵌套）函数
- **G**lobal —— 当前模块顶层
- **B**uilt-in —— 内置名字（`print`、`len`、`range` 等）

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)           # 先找 Local -> local
    inner()

outer()
```

### 6.2. 坑：函数内赋值默认创建局部变量

对 C / Java / Go 背景的人最反直觉的一点：**只要在函数里对某个名字赋值，Python 就把它当成局部变量**，哪怕外层有同名变量。

- **现象**：想在函数里累加一个全局变量，却报 `UnboundLocalError`。
- **原因**：函数里出现了 `count = ...`，Python 在编译期就判定 `count` 是局部变量；而 `count += 1` 需要先读 `count`，此时局部的还没赋值，于是报错。
- **解决**：若确实要修改外层变量，用 `global` / `nonlocal` 显式声明（见下）；只读不赋值则不受影响。

```python
count = 0

def show():
    print(count)           # 只读：OK，按 LEGB 找到全局的 0

def bad_increment():
    count = count + 1      # UnboundLocalError：count 被判定为局部，却在赋值前就被读取
```

### 6.3. global 与 nonlocal

`global` 声明“我要修改的是全局变量”：

```python
count = 0

def increment():
    global count           # 指模块全局的 count
    count += 1

increment()
increment()
print(count)               # 2
```

`nonlocal` 声明“我要修改的是外层函数的变量”（不是全局）：

```python
def counter():
    n = 0
    def inc():
        nonlocal n         # 指 counter 里的 n，而非新建局部变量
        n += 1
        return n
    return inc
```

> 对照：没有 `global` / `nonlocal` 时，函数内对变量赋值永远是新建局部变量。C / Java / Go 靠作用域块天然可见、可直接改外层变量；Python 必须显式声明才能“改”外层，否则只能“读”。

### 6.4. 闭包

上面的 `counter` 就是一个**闭包**：内层函数 `inc` 记住并持续访问外层函数的变量 `n`，即使 `counter` 已经返回。每次调用返回的函数时，`n` 还在、还能继续累加——`n` 被 `inc` “捕获”了。

```python
c = counter()
print(c(), c(), c())       # 1 2 3

c2 = counter()             # 全新的闭包，有独立的 n
print(c2())                # 1（不受 c 影响）
```

闭包是后面**装饰器**的基础。对照 Go / Java 的闭包（匿名函数捕获外部变量），概念一致，Python 的特别之处在于“修改被捕获的变量需要 `nonlocal`”。

## 7. lambda 匿名函数

`lambda` 是写在一行里的小函数：没有名字、没有 `def`、没有 `return`，冒号后那个表达式的值就是返回值。

```python
square = lambda x: x ** 2
print(square(5))           # 25
```

它等价于：

```python
def square(x):
    return x ** 2
```

语法是 `lambda 参数列表: 表达式`。参数可以多个、可带默认值，但**函数体只能是一个表达式**（不能写多条语句或 `if` / `for` 块，只能用三元表达式那种）：

```python
add = lambda a, b: a + b
print(add(3, 4))                        # 7

sign = lambda x: "正" if x > 0 else "非正"   # 可以用三元表达式
print(sign(-1))                         # 非正
```

它真正的用武之地是“某个函数要你传一个函数进去”时，就地写一个小函数，最常见的是 `sorted` / `max` / `min` 的 `key` 参数：

```python
people = [("Tom", 18), ("Jerry", 25), ("Spike", 12)]

people.sort(key=lambda p: p[1])         # 按元组第 2 项（年龄）排序
print(people)                           # [('Spike', 12), ('Tom', 18), ('Jerry', 25)]

oldest = max(people, key=lambda p: p[1])
print(oldest)                           # ('Jerry', 25)
```

这里 `key=lambda p: p[1]` 表示“拿每个元素的第 2 项作为排序依据”。对照 Go 的 `sort.Slice`、Java 的 `Comparator.comparing(...)`，思路一致，`lambda` 让它更简短。

> 什么时候别用 lambda：逻辑稍复杂、需要复用、或需要名字和文档时，老老实实用 `def`。PEP 8 也不建议把 lambda 赋值给变量当普通函数用（上面 `square = lambda ...` 只为演示等价性）。lambda 的舞台是“当参数的一次性小函数”。

## 常见陷阱

### 1. 可变默认参数

默认参数的值在**函数定义时只创建一次**，之后每次调用都复用同一个对象。如果默认值是列表、字典这类可变对象，多次调用会相互影响，造成意料之外的累积。

```python
# ❌ 错误示例：默认值是可变的列表
def add_item(item, items=[]):   # 危险！
    items.append(item)
    return items

print(add_item(1))   # [1]
print(add_item(2))   # [1, 2]  —— 第二次调用竟然带着上次的结果！

# ✅ 正确做法：默认值用 None，在函数内部再创建新列表
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_item(1))   # [1]
print(add_item(2))   # [2]
```

> 这里 `if items is None:` 必须用 `is None` 精确判断“调用方没传”，不能用 `if not items:`——否则调用方故意传一个空列表 `[]` 时，也会被误当成“没传”而替换掉。

### 2. 用类替代全局变量滥用

函数内部用 `global` 修改全局变量，会让状态散落在各处、难以追踪和测试。需要维护状态时，优先用类把状态和操作封装到一起。

```python
# ❌ 不推荐：用全局变量维护状态
counter = 0

def increment():
    global counter
    counter += 1

# ✅ 更好的做法：用类封装状态
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1
```

### 3. 函数会修改传入的可变参数

参数传递传的是对象引用。把列表、字典这类**可变对象**传进函数，在函数里修改它，会直接影响到外面的原对象。

```python
# 直接修改会影响原列表
def modify_list(lst):
    lst.append(4)

my_list = [1, 2, 3]
modify_list(my_list)
print(my_list)   # [1, 2, 3, 4]  —— 原列表被改了

# 若不想影响原对象，先复制一份再操作
def modify_list_safe(lst):
    new_list = lst.copy()
    new_list.append(4)
    return new_list
```

> 可变 / 不可变的概念见《基本数据类型》篇；容器的引用与复制见《数据结构》篇。
