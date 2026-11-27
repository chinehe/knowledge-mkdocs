> 本篇讲 Python 用来“装多个值”的容器类型：列表、元组、range、字典、集合，以及操作它们的推导式与解包。
> 单个值的类型（数字、布尔、None、字符串）见上一篇《基本数据类型》。

## 1. 列表 list

列表是一串**有序、可变**的值，用方括号 `[]` 创建，元素之间用逗号隔开。元素类型可以不一样。

```python
nums = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]   # 允许混合类型
empty = []                          # 空列表
from_range = list(range(5))         # 由 range 生成 -> [0, 1, 2, 3, 4]
```

### 1.1. 索引与切片

列表的索引和切片规则，与字符串完全一致（从 0 开始，支持负索引，切片含头不含尾）：

```python
nums = [10, 20, 30, 40, 50]
print(nums[0])     # 第一个 -> 10
print(nums[-1])    # 最后一个 -> 50
print(nums[1:3])   # 切片 -> [20, 30]
print(nums[::-1])  # 反转 -> [50, 40, 30, 20, 10]
```

> 这套索引/切片规则在字符串、列表、元组、range 上通用，学一次到处用。

### 1.2. 修改元素

列表是可变的，可以直接给某个位置重新赋值——这是它和字符串（不可变）最大的区别：

```python
nums = [10, 20, 30]
nums[0] = 99       # -> [99, 20, 30]
```

### 1.3. 增删元素

```python
nums = [1, 2, 3]
nums.append(4)       # 末尾追加一个 -> [1, 2, 3, 4]
nums.insert(0, 0)    # 在指定位置插入 -> [0, 1, 2, 3, 4]
nums.extend([5, 6])  # 末尾拼接另一个列表 -> [0, 1, 2, 3, 4, 5, 6]

nums.remove(0)       # 删除第一个值为 0 的元素
last = nums.pop()    # 弹出并返回最后一个元素
del nums[0]          # 按位置删除
nums.clear()         # 清空
```

### 1.4. 常用操作

```python
nums = [3, 1, 2]
print(len(nums))       # 元素个数 -> 3
print(2 in nums)       # 成员测试 -> True
print(nums + [4, 5])   # 拼接 -> [3, 1, 2, 4, 5]
print(nums * 2)        # 重复 -> [3, 1, 2, 3, 1, 2]
print(sum([1, 2, 3]))  # 求和 -> 6
print(nums.index(2))   # 查找元素位置 -> 2
print(nums.count(1))   # 统计出现次数 -> 1
```

### 1.5. 排序：sort 与 sorted

`list.sort()` 在**原列表上**排序、返回 `None`；`sorted()` 返回一个**新的**排好序的列表、不动原列表：

```python
nums = [3, 1, 2]
nums.sort()              # 原地排序，nums 变成 [1, 2, 3]
nums.sort(reverse=True)  # 降序 -> [3, 2, 1]

original = [3, 1, 2]
new = sorted(original)   # new=[1, 2, 3]，original 不变
```

## 2. 元组 tuple

元组和列表很像，也是**有序**的一串值，但用小括号 `()`，而且**一旦创建就不可修改**。

```python
point = (10, 20)
colors = ("red", "green", "blue")
single = (42,)      # ⚠️ 只有一个元素时必须加逗号，否则 (42) 只是数字
empty = ()
```

访问方式和列表一样（索引、切片、`in`、`len`），但没有 `append`、`insert` 等修改方法：

```python
point = (10, 20)
print(point[0])     # 10
print(point[1:])    # (20,)
# point[0] = 99     # ❌ 报错，元组不可变
print(point.count(10), point.index(20))  # 1 1
```

### 2.1. 元组的典型用途

**一、表示一组固定、不该被改的数据**（坐标、RGB 颜色、一条数据库记录）：

```python
rgb = (255, 128, 0)
record = (1, "Alice", "alice@example.com")
```

**二、解包与多返回值**（见本篇第 7 节）。函数“返回多个值”，本质就是返回一个元组：

```python
def min_max(data):
    return min(data), max(data)   # 返回元组 (最小值, 最大值)

low, high = min_max([3, 1, 9])    # 解包接收：low=1, high=9
```

### 2.2. list 还是 tuple

| | list `[]` | tuple `()` |
|---|---|---|
| 能否修改 | 能（可变） | 不能（不可变） |
| 典型用途 | 会增删改的数据 | 固定数据、多返回值 |
| 性能 | 略重 | 更轻、更快 |

一句话：**要改用 list，不改用 tuple**。

## 3. range

`range` 表示一段**不可变的整数序列**，常用于控制循环次数。它并不会把所有数字都算出来存起来，而是用到哪个算哪个（惰性），很省内存。

```python
range(5)            # 0, 1, 2, 3, 4
range(2, 7)         # 2, 3, 4, 5, 6（含头不含尾）
range(0, 10, 2)     # 0, 2, 4, 6, 8（第三个参数是步长）
range(10, 0, -1)    # 10, 9, ..., 1（步长为负，递减）

print(list(range(5)))   # 想看到全部值，转成 list -> [0, 1, 2, 3, 4]

for i in range(3):      # 最常见的用法：循环 3 次
    print(i)            # 0 1 2
```

## 4. 字典 dict

字典存的是**“键 → 值”的映射**，用大括号 `{}`，每一对写成 `键: 值`。你用键来取值，而不是用位置。

```python
person = {
    "name": "Alice",
    "age": 25,
    "city": "NYC",
}
empty = {}
from_pairs = dict([("name", "Bob"), ("age", 30)])  # 由键值对列表构造
```

* 键必须是不可变类型（字符串、数字、元组等），且不能重复；
* 值可以是任意类型。

### 4.1. 取值

```python
person = {"name": "Alice", "age": 25}
print(person["name"])              # 用键取值 -> 'Alice'
# print(person["email"])           # ❌ 键不存在会抛 KeyError

print(person.get("email"))         # 键不存在返回 None，不报错
print(person.get("email", "无"))   # 可指定默认值 -> '无'
```

> 经验：不确定键是否存在时，用 `.get()` 比 `[]` 安全，避免 KeyError。

### 4.2. 增、改、删

```python
person = {"name": "Alice"}
person["age"] = 25          # 键不存在即新增
person["name"] = "Bob"      # 键已存在即修改
person.update({"city": "NYC", "age": 26})  # 批量更新/合并

del person["age"]           # 删除某个键
name = person.pop("name")   # 删除并返回对应的值
person.clear()              # 清空
```

### 4.3. 遍历

```python
person = {"name": "Alice", "age": 25}

for key in person:                  # 默认遍历“键”
    print(key, person[key])

for key, value in person.items():   # 同时拿键和值（最常用）
    print(f"{key} = {value}")

print(list(person.keys()))    # 所有键
print(list(person.values()))  # 所有值
```

### 4.4. 其他

```python
person = {"name": "Alice", "age": 25}
print(len(person))        # 键值对数量 -> 2
print("name" in person)   # 判断“键”是否存在 -> True
```

### 4.5. 字典合并与推导式

```python
d1 = {"a": 1, "b": 2}
d2 = {"c": 3}
merged = d1 | d2          # 合并（Python 3.9+）-> {'a': 1, 'b': 2, 'c': 3}

squares = {n: n ** 2 for n in range(1, 4)}  # 字典推导式 -> {1: 1, 2: 4, 3: 9}
```

> 从 Python 3.7 起，字典会**保持插入顺序**，遍历顺序就是添加顺序。字典是组织结构化数据的主力，后面 JSON、配置、函数关键字参数到处都用它。

## 5. 集合 set

集合是一堆**不重复、无序**的值，用大括号 `{}`，里面只有值、没有“键: 值”。

```python
fruits = {"apple", "banana", "cherry"}
nums = {1, 2, 2, 3, 3, 3}    # 自动去重 -> {1, 2, 3}
```

⚠️ 一个坑：**空集合必须用 `set()`**，因为 `{}` 表示的是空字典：

```python
empty_set = set()    # 正确
not_a_set = {}       # 这是空“字典”，不是空集合
```

### 5.1. 增删与成员判断

```python
s = {1, 2, 3}
s.add(4)           # 添加一个
s.remove(2)        # 删除（元素不存在会报错）
s.discard(99)      # 删除（元素不存在也不报错）
popped = s.pop()   # 随机弹出一个元素
print(3 in s)      # 成员测试 -> True
print(len(s))
```

集合不支持索引（`s[0]` 会报错），因为它是无序的。

### 5.2. 集合运算

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(a | b)   # 并集（合起来去重） -> {1, 2, 3, 4, 5, 6}
print(a & b)   # 交集（共有的）     -> {3, 4}
print(a - b)   # 差集（a 有 b 没有）-> {1, 2}
print(a ^ b)   # 对称差（只在一边的）-> {1, 2, 5, 6}

print(a.issubset(b))     # a 是否为 b 的子集
print(a.issuperset(b))   # a 是否为 b 的超集
print(a.isdisjoint(b))   # 两者是否没有交集
```

### 5.3. 典型用途与集合推导式

```python
# 快速去重
items = [1, 2, 2, 3, 3, 3]
unique = list(set(items))            # -> [1, 2, 3]

# 快速判断存在性（比在列表里查找快得多）
allowed = {"GET", "POST", "PUT"}
print("GET" in allowed)              # True

# 集合推导式
s = {n % 3 for n in range(10)}       # -> {0, 1, 2}
```

### 5.4. frozenset

`frozenset` 是不可变版本的集合，因此可以作为字典的键或放进另一个集合。用得较少，了解即可：

```python
fs = frozenset([1, 2, 3])
# fs.add(4)   # ❌ 报错，不可变
```

## 6. 推导式

推导式是“用一行从一个序列造出另一个序列”的写法，是 Python 最具特色、最能体现地道写法的语法。

先看它要解决的问题。把一个列表每个数求平方，传统写法要三行：

```python
nums = [1, 2, 3, 4, 5]
result = []
for n in nums:
    result.append(n ** 2)
```

**列表推导式**把它压成一行，语义更直白——“对 nums 里每个 n，取 n 的平方”：

```python
nums = [1, 2, 3, 4, 5]
result = [n ** 2 for n in nums]      # [1, 4, 9, 16, 25]
```

基本结构是 `[表达式 for 变量 in 可迭代对象]`。

### 6.1. 带条件筛选

在后面加 `if`，只保留满足条件的元素：

```python
nums = [1, 2, 3, 4, 5, 6]
evens = [n for n in nums if n % 2 == 0]   # [2, 4, 6]
```

### 6.2. 字典推导式与集合推导式

把方括号换成 `{}`，就得到字典或集合推导式：

```python
squares = {n: n ** 2 for n in range(1, 4)}   # 字典 -> {1: 1, 2: 4, 3: 9}
mods = {n % 3 for n in range(10)}            # 集合 -> {0, 1, 2}
```

### 6.3. 生成器表达式（先认识）

把推导式的 `[]` 换成 `()`，得到的是**生成器**——它不一次性把所有值算出来，而是用一个算一个，非常省内存。现在能认出这个写法即可，细节在进阶篇讲：

```python
gen = (n ** 2 for n in range(1_000_000))   # 不会立刻占用大量内存
print(sum(gen))                             # 需要时才逐个计算
```

> 提示：推导式好用，但逻辑复杂或嵌套过深时，老老实实写普通 for 循环更易读。

## 7. 解包

解包就是“把容器里的元素拆出来，分别交给多个变量，或传递到别处”。

### 7.1. 基本解包

```python
point = (10, 20)
x, y = point        # x=10, y=20

a, b, c = [1, 2, 3] # 列表也能解包
```

变量个数要和元素个数一致，否则报错。借助解包可以不用临时变量就交换两个变量：

```python
a, b = 1, 2
a, b = b, a         # 交换！现在 a=2, b=1
```

### 7.2. 星号 `*` 收集剩余

用 `*变量` 接收“剩下的所有元素”，结果是一个列表：

```python
first, *rest = [1, 2, 3, 4]
print(first, rest)       # 1 [2, 3, 4]

a, *middle, z = [1, 2, 3, 4, 5]
print(a, middle, z)      # 1 [2, 3, 4] 5
```

### 7.3. 在字面量里展开

`*` 展开列表/元组，`**` 展开字典，用于快速拼接：

```python
a = [1, 2]
b = [3, 4]
print([*a, *b])            # [1, 2, 3, 4]

d1 = {"x": 1}
d2 = {"y": 2}
print({**d1, **d2})        # {'x': 1, 'y': 2}
```

### 7.4. 调用函数时解包

`*` 把列表拆成位置参数，`**` 把字典拆成关键字参数：

```python
def add(a, b, c):
    return a + b + c

args = [1, 2, 3]
print(add(*args))          # 相当于 add(1, 2, 3) -> 6

kwargs = {"a": 1, "b": 2, "c": 3}
print(add(**kwargs))       # 相当于 add(a=1, b=2, c=3) -> 6
```

> 函数定义那一侧的 `*args` / `**kwargs` 写法，见《函数》篇，这里先建立“星号是拆包”的印象。

## 8. 容器的可变性与引用

列表、字典、集合是**可变**的，元组、frozenset 是**不可变**的。可变容器有一个要特别注意的点：赋值只是“多一个名字指向同一个对象”，并没有复制数据。

```python
list1 = [1, 2, 3]
list2 = list1        # list2 和 list1 指向同一个列表
list1.append(4)
print(list2)         # [1, 2, 3, 4]  —— list2 也变了！

# 想要独立的副本，用 copy()
list3 = list1.copy()  # 或 list(list1)、list1[:]
list1.append(5)
print(list3)          # 不受影响
```

> 这就是为什么函数把列表/字典当参数传进去、在函数里修改它，会影响到外面的原对象。相关的“可变默认参数”陷阱在《函数》篇讲。

## 9. 容器对比总表

| 容器 | 写法 | 有序 | 可变 | 元素特点 | 典型用途 |
|---|---|---|---|---|---|
| list | `[1, 2]` | ✓ | ✓ | 可重复 | 一组会增删改的数据 |
| tuple | `(1, 2)` | ✓ | ✗ | 可重复 | 固定数据、多返回值 |
| range | `range(5)` | ✓ | ✗ | 整数序列 | 控制循环次数 |
| dict | `{"k": 1}` | ✓（插入序） | ✓ | 键唯一 | 键值映射、结构化数据 |
| set | `{1, 2}` | ✗ | ✓ | 唯一、无序 | 去重、成员判断、集合运算 |
| frozenset | `frozenset()` | ✗ | ✗ | 唯一、无序 | 作字典键、作集合元素 |
