> 本篇讲 Python 中“一个变量装一个值”的基本类型：数字、布尔、None、字符串，以及类型转换和可变性。
> “装多个值”的容器类型（列表、字典、集合等）见下一篇《数据结构》。

## 1. 数字类型

Python 支持整数、浮点数、复数三种数字类型。

### 1.1. 整数 int

Python 3 的整数可以表示**任意大小**（只受内存限制），不会像很多语言那样溢出。

```python
age = 25
count = 0
negative = -10
large_num = 9999999999999999999999999   # 任意大的整数都没问题

# 不同进制的整数写法
decimal = 10        # 十进制
binary = 0b1010     # 二进制，等于 10
octal = 0o12        # 八进制，等于 10
hexadecimal = 0xA   # 十六进制，等于 10
million = 1_000_000 # 下划线分隔，便于阅读，等于 1000000

# 常用操作
print(10 + 5)       # 15
print(10 // 3)      # 整除：3
print(10 % 3)       # 取模：1
print(10 ** 2)      # 幂运算：100
print(abs(-10))     # 绝对值：10
print(pow(2, 3))    # 幂运算：8
```

### 1.2. 浮点数 float

浮点数用于表示带小数的数值，遵循 IEEE 754 双精度标准（64 位）。

```python
price = 19.99
pi = 3.14159
scientific = 1.23e-4   # 科学计数法，等于 0.000123
negative_float = -0.001

print(10.0 / 3)        # 3.3333333333333335
print(2.5 * 4)         # 10.0
```

**浮点数精度问题**：由于计算机用二进制表示浮点数，某些十进制小数无法精确表示。

```python
print(0.1 + 0.2)          # 0.30000000000000004（不是精确的 0.3）
print(0.1 + 0.2 == 0.3)   # False

# 需要高精度（如金融计算）时，用 decimal 模块
from decimal import Decimal
print(Decimal('0.1') + Decimal('0.2'))   # 0.3
```

### 1.3. 复数 complex

复数由实部和虚部组成，虚部用 `j` 或 `J` 表示。用得较少，了解即可。

```python
z1 = 3 + 4j
z2 = complex(1, 2)   # 1 + 2j

print(z1.real)        # 实部：3.0
print(z1.imag)        # 虚部：4.0
print(z1.conjugate()) # 共轭复数：(3-4j)
print(abs(z1))        # 模长：5.0
```

## 2. 布尔类型 bool

布尔类型只有两个值：`True` 和 `False`（注意首字母大写）。它其实是整数的子类，`True` 当作 1、`False` 当作 0。

```python
is_active = True
is_error = False

print(True and False)   # False
print(True or False)    # True
print(not True)         # False

# 布尔与整数的关系
print(int(True))        # 1
print(int(False))       # 0
print(True + 1)         # 2
print(False * 10)       # 0
```

### 2.1. 真值测试（Truth Value Testing）

在 `if`、`while` 等需要布尔判断的地方，任何值都会被当成“真”或“假”。以下这些值被视为 `False`：

* `None`、`False`
* 数字零：`0`、`0.0`、`0j`
* 空的序列或集合：`''`、`()`、`[]`、`{}`、`set()`

其他值一律视为 `True`。

```python
if "hello":   # 非空字符串为真
    print("会打印")

if []:        # 空列表为假
    print("不会打印")
```

> 因此判空用 `if not items:` 比 `if len(items) == 0:` 更地道。

## 3. None

`None` 表示“空值 / 没有值”，是 `NoneType` 类型唯一的值。常用于“还没赋值”“函数没有返回东西”等场景。

```python
result = None

def no_return():
    pass

print(no_return())   # None（没有 return 的函数返回 None）

# 判断是否为 None，用 is，不要用 ==
if result is None:
    print("result 是 None")
```

## 4. 字符串 str

字符串是**不可变**的 Unicode 字符序列，是最常用的类型之一。

### 4.1. 创建字符串

单引号、双引号等价；三引号用于多行字符串。

```python
name = "Alice"
message = 'Hello, World!'
multiline = """这是一个
多行字符串"""
empty = ""
```

**转义字符**以反斜杠开头表示特殊含义；在字符串前加 `r` 表示**原始字符串**，反斜杠不转义：

```python
print("第一行\n第二行")    # \n 换行
print("姓名\t年龄")        # \t 制表符
quote = 'He said, "Hello!"'
path = "C:\\Users\\Alice"  # \\ 表示一个反斜杠
raw = r"C:\Users\Alice"    # 原始字符串，\ 不转义
```

### 4.2. 字符串不可变

字符串一旦创建就不能修改其中的字符；任何“修改”都是生成一个新字符串。

```python
name = "hello"
# name[0] = "H"    # ❌ 报错
name = "H" + name[1:]   # ✅ 拼接出新字符串 "Hello"
```

### 4.3. 索引与切片

规则与数字序列一致：索引从 0 开始，支持负索引，切片含头不含尾。

```python
text = "Python"
print(len(text))     # 长度：6
print(text[0])       # 'P'
print(text[-1])      # 'n'
print(text[0:3])     # 'Pyt'
print(text[2:])      # 'thon'
print(text[::-1])    # 反转：'nohtyP'
```

> 这套索引/切片规则在列表、元组上同样适用，见《数据结构》篇。

### 4.4. 常用方法

字符串方法都**不改原字符串**（不可变），而是返回新字符串。

```python
text = "  Hello World  "
print(text.strip())          # 去首尾空白 -> 'Hello World'
print(text.upper())          # 转大写
print(text.lower())          # 转小写
print(text.replace("l", "L"))   # 替换
print("a,b,c".split(","))       # 切分 -> ['a', 'b', 'c']
print("-".join(["a", "b", "c"]))# 连接 -> 'a-b-c'
print("hello".startswith("he")) # True
print("hello".find("l"))        # 首次出现位置 -> 2
print("banana".count("a"))      # 出现次数 -> 3
print("Py" in text)             # 成员测试 -> True
```

### 4.5. 字符串格式化：f-string

把变量嵌入字符串，首选在字符串前加 `f`，用 `{}` 放变量或表达式：

```python
name = "Alice"
age = 25
print(f"我叫 {name}，今年 {age} 岁")   # 我叫 Alice，今年 25 岁

price = 3.14159
print(f"单价：{price:.2f}")    # 格式说明：保留两位小数 -> 单价：3.14
print(f"{2 + 3 = }")          # 调试写法 -> 2 + 3 = 5
```

老代码里还会见到两种旧的格式化方式，了解即可，新代码一律用 f-string：

```python
print("我叫 {}，今年 {} 岁".format(name, age))
print("我叫 %s，今年 %d 岁" % (name, age))
```

### 4.6. 字符串与字节 bytes

文本是 `str`，而网络传输、文件底层处理的是**字节** `bytes`。两者通过编码（通常 UTF-8）互相转换。

```python
s = "你好"
b = s.encode("utf-8")      # str -> bytes
print(b)                   # b'\xe4\xbd\xa0\xe5\xa5\xbd'
print(b.decode("utf-8"))   # bytes -> str -> '你好'
```

`bytes` 不可变；此外还有可变的 `bytearray` 和用于高效处理大块二进制数据的 `memoryview`，需要时再深入：

```python
b = b"hello"                # bytes 字面量
ba = bytearray(b"hello")    # 可变字节数组
ba[0] = 72                  # 可以修改
mv = memoryview(b"hello world")   # 内存视图，切片不复制数据
```

## 5. 类型转换

用内置函数在类型之间转换：

```python
int("123")      # 字符串转整数 -> 123
int(3.9)        # 浮点转整数（直接截断，不是四舍五入）-> 3
int("10", 2)    # 按二进制解析 -> 2
float("3.14")   # 字符串转浮点 -> 3.14
str(123)        # 数字转字符串 -> "123"
bool(0)         # -> False；bool(非 0) -> True

# 类型检查
print(type(123))              # <class 'int'>
print(isinstance(123, int))   # True
```

## 6. 可变与不可变

理解“可变性”对写对 Python 代码很关键。

**不可变类型**（创建后不能改）：数字、字符串、元组、frozenset、bytes。
**可变类型**（可以原地修改）：列表、字典、集合、bytearray。

```python
# 不可变：重新赋值只是指向新对象，不影响别的名字
x = 10
y = x
x = 20
print(y)      # 10（y 不受影响）

# 可变：两个名字指向同一个对象时，改一个会影响另一个
list1 = [1, 2, 3]
list2 = list1
list1.append(4)
print(list2)  # [1, 2, 3, 4]（list2 也变了）
```

> 可变容器的引用与复制细节，见《数据结构》篇。

### 6.1. 内存管理补充

Python 用**引用计数**管理内存：一个对象被多少个名字引用，引用计数就是多少，归零时对象被回收。

```python
import sys
x = 10
print(sys.getrefcount(x))   # 查看引用计数（值通常比预期大）
```

出于性能，Python 对一些对象做了缓存，这会影响 `is`（判断是否同一对象）的结果：

```python
# 小整数缓存：-5 到 256 之间的整数是同一个对象
a = 256
b = 256
print(a is b)   # True

c = 257
d = 257
print(c is d)   # 可能 False（取决于实现）

# 字符串驻留：一些字符串会被复用
s1 = "hello"
s2 = "hello"
print(s1 is s2) # True
```

> 结论：比较“值是否相等”永远用 `==`；`is` 只用于判断是不是同一个对象（最常见的就是 `x is None`）。不要依赖小整数缓存这类实现细节。

## 7. 基本数据类型小结

| 类型 | 含义 | 可变性 | 示例 |
| :--- | :--- | :--- | :--- |
| int | 整数（任意精度） | 不可变 | `42` |
| float | 浮点数 | 不可变 | `3.14` |
| complex | 复数 | 不可变 | `3 + 4j` |
| bool | 布尔值 | 不可变 | `True` |
| NoneType | 空值 | 不可变 | `None` |
| str | 字符串 | 不可变 | `"hello"` |
| bytes | 字节序列 | 不可变 | `b"abc"` |
