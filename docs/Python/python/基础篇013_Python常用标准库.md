> 本篇速览 Python 最常用的几个标准库：`pathlib`（路径）、`datetime`（日期时间）、`json`（序列化）、`collections`（增强容器）、`random`（随机）、`re`（正则）、`math`（数学）、`os` / `sys`（系统接口）。目标不是讲全每个库的所有 API，而是建立“遇到某类需求，知道该找哪个库、怎么起步”的索引。
> Python 号称“自带电池”（batteries included）：标准库非常全，很多需求不装第三方包就能解决。下面每个库配一段可直接运行的示例和使用要点。

标准库是随 Python 一起安装、`import` 即用的一批模块。熟悉这几个高频库，能少写很多轮子。每个库都远不止这里列的用法，深入时查官方文档即可；本篇帮你记住“它是干什么的、怎么开始用”。

## 1. pathlib：面向对象的路径

处理文件路径的现代首选。把路径当成对象，用 `/` 运算符拼接，跨平台（Windows 的 `\` 和 Unix 的 `/` 都自动处理）：

```python
from pathlib import Path

p = Path("data") / "report.txt"    # 用 / 拼路径，跨平台
print(p)                # data/report.txt
print(p.name)           # report.txt（文件名）
print(p.suffix)         # .txt（扩展名）
print(p.stem)           # report（去掉扩展名的文件名）
print(p.parent)         # data（父目录）

print(Path.cwd())       # 当前工作目录（绝对路径）
print(p.exists())       # 路径是否存在
print(p.is_file())      # 是否是文件

# 读写文件：pathlib 直接提供便捷方法，省去 open
Path("note.txt").write_text("内容", encoding="utf-8")   # 写入（覆盖）
text = Path("note.txt").read_text(encoding="utf-8")     # 读出全部文本

# 遍历目录
for child in Path(".").iterdir():       # 列出当前目录下的条目
    print(child)

for py_file in Path(".").glob("*.py"):  # 匹配当前目录所有 .py
    print(py_file)
```

要点：

- 用 `/` 拼路径比手拼字符串 `"data/" + name` 更安全、跨平台，是现在的首选（取代老式的 `os.path.join`）。
- `write_text` / `read_text` 适合小文件一次性读写；大文件仍用 `with open(...)` 逐行处理（见《输入与输出》篇）。
- `glob("*.py")` 按通配符匹配，`rglob("*.py")` 则递归匹配子目录。

## 2. datetime：日期与时间

处理日期、时间、时间差：

```python
from datetime import datetime, date, timedelta

now = datetime.now()            # 当前日期时间
print(now)                      # 2024-01-01 12:30:45.123456
print(now.year, now.month, now.day)     # 拆出年、月、日
print(now.hour, now.minute)             # 时、分

# 格式化：datetime -> 字符串（strftime = string format time）
print(now.strftime("%Y-%m-%d %H:%M:%S"))    # 2024-01-01 12:30:45

# 解析：字符串 -> datetime（strptime = string parse time）
dt = datetime.strptime("2024-06-01 08:00", "%Y-%m-%d %H:%M")
print(dt)                       # 2024-06-01 08:00:00

# 时间运算：用 timedelta 表示“一段时间”
print(now + timedelta(days=7))      # 7 天后
print(now - timedelta(hours=3))     # 3 小时前
delta = dt - now                    # 两个时间相减得到 timedelta
print(delta.days)                   # 相差的天数

print(date.today())             # 只要日期，不含时间
```

要点：

- 记住方向：`strftime` 是“时间 → 字符串”（format，格式化输出），`strptime` 是“字符串 → 时间”（parse，解析输入），别记反。
- 常用格式符：`%Y` 四位年、`%m` 月、`%d` 日、`%H` 时（24 小时）、`%M` 分、`%S` 秒。
- `timedelta` 表示时间差，可做加减；两个 `datetime` 相减得到 `timedelta`。
- 涉及时区的场景要用带时区的 datetime（`datetime.now(timezone.utc)` 等），本速览从略。

## 3. json：序列化与反序列化

在 Python 对象和 JSON 文本之间转换，常用于配置、接口数据：

```python
import json

data = {"name": "Alice", "age": 30, "langs": ["Python", "Go"]}

# 序列化：Python 对象 -> JSON 字符串
s = json.dumps(data, ensure_ascii=False, indent=2)
print(s)
# {
#   "name": "Alice",
#   "age": 30,
#   "langs": ["Python", "Go"]
# }

# 反序列化：JSON 字符串 -> Python 对象
back = json.loads('{"name": "Alice", "age": 30}')
print(back["name"])     # Alice
print(type(back))       # <class 'dict'>

# 直接读写文件：dump / load（注意没有 s）
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

with open("config.json", "r", encoding="utf-8") as f:
    cfg = json.load(f)
```

要点：

- 四个函数别混：带 `s` 的 `dumps` / `loads` 处理**字符串**；不带 `s` 的 `dump` / `load` 直接读写**文件对象**。
- `ensure_ascii=False`：不加它，中文等非 ASCII 字符会被转义成 `\uXXXX`；加上才输出可读中文。
- `indent=2`：美化缩进，便于人读；不传则输出紧凑单行。
- 对照 Go 的 `encoding/json`：JSON 的 object 对应 Python 的 `dict`、array 对应 `list`、字符串/数字/布尔/null 对应 `str`/`int`·`float`/`bool`/`None`。

## 4. collections：增强容器

在内置 `list` / `dict` 之上提供几个好用的容器：

```python
from collections import Counter, defaultdict, deque, namedtuple

# Counter：计数神器，统计元素出现次数
words = ["a", "b", "a", "c", "a", "b"]
c = Counter(words)
print(c)                    # Counter({'a': 3, 'b': 2, 'c': 1})
print(c["a"])               # 3
print(c.most_common(2))     # [('a', 3), ('b', 2)]，出现最多的前 2 个

# defaultdict：访问不存在的键时自动创建默认值，省去手动判断
groups = defaultdict(list)          # 默认值是空 list
groups["fruit"].append("apple")     # 不用先判断 "fruit" 在不在
groups["fruit"].append("banana")
print(groups)                       # defaultdict(<class 'list'>, {'fruit': ['apple', 'banana']})

# deque：双端队列，两端增删都高效（list 在头部插入很慢）
q = deque([1, 2, 3])
q.appendleft(0)             # 左端加
q.append(4)                 # 右端加
print(q)                    # deque([0, 1, 2, 3, 4])
q.popleft()                 # 左端弹出

# namedtuple：带字段名的元组，像轻量的只读数据类
Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
print(p.x, p.y)             # 1 2，用名字访问而非下标
```

要点：

- 要“统计次数”先想 `Counter`，要“按键分组”先想 `defaultdict`——它们能替掉大段手写的 if 判断和初始化。
- `deque` 适合队列/双端场景；普通 `list` 在头部 `insert(0, ...)` 是 O(n)，`deque.appendleft` 是 O(1)。
- `namedtuple` 适合小而固定的记录；需要更多功能时用 `dataclass`（见进阶内容）。

## 5. random：随机

生成随机数、做随机选择：

```python
import random

random.seed(42)                     # 固定种子后，随机序列可复现（测试常用）

print(random.randint(1, 6))         # 闭区间 [1, 6] 的随机整数（掷骰子）
print(random.random())              # [0.0, 1.0) 的随机浮点数
print(random.uniform(1, 10))        # [1, 10] 的随机浮点数

print(random.choice(["红", "绿", "蓝"]))   # 从序列里随机选一个
print(random.sample([1, 2, 3, 4, 5], 2))   # 不重复地随机选 2 个

nums = [1, 2, 3, 4, 5]
random.shuffle(nums)                # 原地打乱顺序
print(nums)
```

要点：

- `random.seed(x)` 固定种子后，后续随机结果每次运行都一样，便于复现和测试；不设种子则每次不同。
- `choice` 选一个、`sample` 不重复选多个、`shuffle` 原地打乱。
- 注意：`random` 不是密码学安全的。涉及密码、令牌等安全场景，用 `secrets` 模块。

## 6. re：正则表达式

用模式匹配、查找、替换字符串：

```python
import re

text = "订单 A123, 备用 B456"

print(re.findall(r"[A-Z]\d+", text))    # 找出所有匹配：['A123', 'B456']

m = re.search(r"([A-Z])(\d+)", text)    # 找第一个匹配，返回 Match 对象
if m:
    print(m.group(0))       # A123（整个匹配）
    print(m.group(1))       # A（第 1 个捕获组）
    print(m.group(2))       # 123（第 2 个捕获组）

print(re.sub(r"\d+", "*", text))        # 替换所有数字为 *：订单 A*, 备用 B*

# 要反复使用同一模式时，先 compile 更高效
pattern = re.compile(r"\d+")
print(pattern.findall(text))            # ['123', '456']
```

要点：

- 正则字符串前面加 `r`（raw 字符串），避免反斜杠被 Python 先转义一遍，是惯例。
- 常用函数：`findall`（返回所有匹配的列表）、`search`（第一个匹配，返回 Match 或 None）、`match`（从开头匹配）、`sub`（替换）、`split`（按模式切分）。
- `group(0)` 是整个匹配，`group(1)`、`group(2)`…… 是括号捕获组。
- 同一模式反复用时，`re.compile` 预编译成对象再调用，更清晰也更快。

## 7. math：数学

常用数学函数与常量：

```python
import math

print(math.pi)              # 3.141592653589793
print(math.e)               # 2.718281828459045

print(math.sqrt(16))        # 4.0（平方根）
print(math.pow(2, 10))      # 1024.0（幂，返回 float）
print(2 ** 10)              # 1024（内置幂运算，整数不丢精度）

print(math.ceil(3.2))       # 4（向上取整）
print(math.floor(3.8))      # 3（向下取整）
print(math.gcd(12, 18))     # 6（最大公约数）
print(math.factorial(5))    # 120（阶乘）

print(math.log(math.e))     # 1.0（自然对数）
print(math.log10(1000))     # 3.0（常用对数）
```

要点：

- `math` 处理的是浮点数标量运算；要对大批数字做向量化计算，用第三方的 `numpy` 更合适。
- 整数幂用内置 `**`（不丢精度），`math.pow` 总是返回 float。

## 8. os / sys：系统接口

和操作系统、Python 解释器打交道：

```python
import os
import sys

# os：操作系统接口
print(os.getcwd())                  # 当前工作目录
print(os.environ.get("HOME", "无"))  # 读环境变量，取不到给默认值
os.makedirs("logs", exist_ok=True)  # 创建目录（exist_ok 避免已存在时报错）
print(os.path.exists("logs"))       # 路径是否存在（新代码更推荐用 pathlib）

# sys：与解释器交互
print(sys.version.split()[0])       # Python 版本号，如 3.12.0
print(sys.platform)                 # 平台：darwin(mac) / linux / win32
print(sys.argv)                     # 命令行参数列表（argv[0] 是脚本名）
# sys.exit(0)                       # 退出程序，参数是退出码（0 表示正常）
```

要点：

- `os.environ` 是环境变量字典，用 `.get(键, 默认值)` 读取更安全。
- 路径拼接/判断的新代码更推荐用 `pathlib`（见第 1 节），`os.path` 是更老的字符串式接口。
- `sys.argv` 是命令行参数；但做正经的命令行工具，用标准库 `argparse` 更合适（能自动解析选项、生成帮助）。

## 9. 小结与更多

本篇覆盖的库按“遇到什么需求找什么”速记：

| 需求 | 用哪个库 |
|---|---|
| 处理文件路径 | `pathlib` |
| 日期时间、时间差 | `datetime` |
| JSON 读写 | `json` |
| 计数、分组、双端队列、具名记录 | `collections` |
| 随机数、随机选择 | `random` |
| 正则匹配/替换 | `re` |
| 数学函数与常量 | `math` |
| 环境变量、目录、命令行参数、版本平台 | `os` / `sys` |

标准库远不止这些，再记几个常用的，遇到需求时知道去查：

- `argparse`：命令行参数解析（做 CLI 工具）。
- `logging`：日志（比 `print` 更规范，生产代码应该用它）。
- `typing`：类型注解相关。
- `functools` / `itertools`：高阶函数与迭代工具（进阶）。
- `dataclasses`：用装饰器快速定义数据类（进阶）。
- `csv`：读写 CSV 文件。
- `subprocess`：调用外部命令。
- `secrets`：密码学安全的随机（替代 `random` 用于安全场景）。

> 这些库都通过 `import` 使用，导入机制见《模块与包》篇。
