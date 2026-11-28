> 本篇讲 Python 的输入与输出：`print` 的进阶用法、`input` 读取输入、文件的读写（含 `with` 自动关闭与编码问题），以及标准流 `stdin` / `stdout` / `stderr`。

输入输出（I/O）是程序和外界交换数据的通道：从键盘、文件、管道读进来，向屏幕、文件、另一个程序写出去。本篇覆盖日常最常用的那些。

## 1. print 详解

`print` 平时只传一个字符串，其实它有几个有用的关键字参数。

### 1.1. 多参数与 sep

`print` 可以一次传多个值，默认用**空格**隔开，`sep` 能改这个分隔符：

```python
print("a", "b", "c")                # a b c        （默认空格分隔）
print("a", "b", "c", sep="-")       # a-b-c
print("2024", "01", "15", sep="/")  # 2024/01/15
```

### 1.2. end

`print` 默认在末尾加换行符 `\n`，`end` 能改掉它，让多次 `print` 的输出连在一起：

```python
print("无换行", end="")
print("接着打印")                    # 无换行接着打印（连成一行）

print("A", end=" | ")
print("B")                          # A | B
```

### 1.3. file

`print` 默认写到标准输出 `sys.stdout`，`file` 参数可以改成别的文件对象，最常见是写到**标准错误 `sys.stderr`**（见 §5）：

```python
import sys

print("这是错误信息", file=sys.stderr)
```

### 1.4. flush

输出默认带缓冲，不一定立刻显示。`flush=True` 会强制立即刷新输出，常用于进度条、实时日志等需要即时可见的场景（了解即可）：

```python
print("处理中...", end="", flush=True)
```

## 2. input 读取输入

`input(提示语)` 会打印提示、等用户敲一行、回车后把这一行**作为字符串**返回：

```python
name = input("你叫什么名字？")
print(f"你好，{name}")
```

关键点：**`input` 返回的永远是 `str`**，要当数字用必须自己转换：

```python
age = input("你几岁？")
print(type(age))        # <class 'str'>
age_num = int(age) + 1  # 要算术就先转成 int
```

对照 Go 的 `fmt.Scan` / `bufio.Scanner`、Java 的 `Scanner`——`input` 更简单，但记得它只给字符串。注意 `input()` 会**阻塞等待**键盘输入，脚本跑到这里会停下来等。

## 3. 写文件

### 3.1. open 与手动关闭

`open(路径, mode=..., encoding=...)` 打开文件，返回一个文件对象，用完**必须 `close`**：

```python
f = open("demo.txt", mode="w", encoding="utf-8")
f.write("第一行\n")
f.close()
```

不关闭的后果：缓冲里的内容可能还没真正写入磁盘，文件句柄也会泄漏。

### 3.2. 写入模式

`mode` 决定以什么方式打开，写入相关的几个：

| 模式 | 含义 |
| :--- | :--- |
| `"w"` | 写入，**先清空**文件（不存在就新建） |
| `"a"` | 追加，在文件末尾续写（不清空原内容） |
| `"x"` | 独占创建，文件已存在会报错 |
| `"b"` | 二进制模式（如 `"wb"`），读写 `bytes` 而非 `str`，用于图片、压缩包等 |

### 3.3. write 与 writelines

```python
f.write("一行文本\n")             # 写一个字符串
f.writelines(["行1\n", "行2\n"])  # 写一个字符串列表
```

⚠️ 和 `print` 不同，`write` **不会自动加换行**，需要换行得自己写 `\n`；`writelines` 也不会在元素之间自动加换行，列表里的每项要自带 `\n`。

### 3.4. with open：自动关闭（首选写法）

手动 `close` 容易忘，还可能因为中途抛异常而被跳过。地道做法是用 `with`：代码块结束时**自动关闭**文件，即使块内抛异常也会关：

```python
with open("demo.txt", "w", encoding="utf-8") as f:
    f.write("内容\n")
# 离开 with 块，f 已自动关闭
```

这是 `with`（上下文管理器）最典型的用途，机制细节见进阶篇。对照 Go 的 `f, _ := os.Open(...); defer f.Close()`——`with` 把“用完自动关”写得更紧凑。

### 3.5. 编码 encoding

文本模式下建议**显式写 `encoding="utf-8"`**。不写会用系统默认编码，某些平台默认不是 UTF-8，跨平台时容易出现中文乱码。

这呼应《基本数据类型》篇讲的 `str`（文本）与 `bytes`（字节）：文本模式读写的是 `str`，Python 会按 `encoding` 自动在 `str` 和磁盘上的字节之间转换；二进制模式（`"b"`）则直接读写 `bytes`，不做编码转换。

## 4. 读文件

用 `"r"` 模式打开（`"r"` 是默认模式，可省略），有几种读法，按场景选。

### 4.1. read：一次读全部

```python
with open("demo.txt", "r", encoding="utf-8") as f:
    content = f.read()      # 整个文件内容（含换行符）作为一个 str
    print(content)
```

`read(n)` 可以只读 `n` 个字符。`read()` 适合小文件；大文件一次性读全会很占内存。

### 4.2. readline：一次读一行

每调用一次读一行（包含行尾 `\n`），读到文件末尾返回空字符串 `""`：

```python
with open("demo.txt", "r", encoding="utf-8") as f:
    print(repr(f.readline()))   # '第一行\n'
    print(repr(f.readline()))   # '第二行\n'
```

### 4.3. readlines：读所有行到列表

```python
with open("demo.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()       # ['第一行\n', '第二行\n', ...]
```

### 4.4. 直接遍历文件对象（首选，省内存）

文件对象本身可迭代，`for line in f` 逐行读取，**一次只在内存里放一行**，处理大文件也不怕：

```python
with open("demo.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())    # rstrip() 去掉行尾的 \n
```

这是读文本文件的首选写法。每行结尾自带 `\n`，打印时常用 `line.rstrip()` 或 `line.strip()` 去掉，否则会和 `print` 自己的换行叠成空行。

### 4.5. 怎么选

- 小文件、要整体处理 → `read()`
- 逐行处理、文件可能很大 → `for line in f`（首选）
- 需要行的列表反复操作 → `readlines()`

## 5. 标准流 stdin / stdout / stderr

每个程序启动时自带三个“标准流”，它们本质上也是文件对象，定义在 `sys` 模块里：

- **`sys.stdout`**（标准输出）：`print` 默认就写到这里；
- **`sys.stderr`**（标准错误）：错误信息、日志、进度提示习惯走这里；
- **`sys.stdin`**（标准输入）：`input` 本质就是从这里读一行。

### 5.1. 为什么区分 stdout 和 stderr

两者在终端里看起来一样，但它们是**两条独立的流**，可以分别重定向。好处是把“正常结果”和“报错/日志”分开，便于在命令行里用管道和重定向处理：

```python
import sys

print("正常结果")                        # -> stdout
print("调试/错误信息", file=sys.stderr)   # -> stderr
```

例如运行 `python xxx.py > out.txt`，只有 stdout 的内容被写进 `out.txt`，stderr 仍然打印在终端。所以惯例是：**程序的“正经结果”走 stdout，日志和报错走 stderr**。对照 Go 的 `os.Stdout` / `os.Stderr` / `os.Stdin`、Java 的 `System.out` / `System.err` / `System.in`，概念一致。

### 5.2. 直接 write 与读 stdin

标准流是文件对象，也有 `write`（但 `write` 不自动换行，一般仍用 `print(..., file=...)` 更方便）：

```python
sys.stdout.write("直接写一行\n")
sys.stderr.write("错误流直接写\n")
```

直接读 `sys.stdin` 可以一次性读入由**管道或重定向**喂进来的全部内容，常见于命令行工具（如 `cat file | python xxx.py`）：

```python
import sys

data = sys.stdin.read()     # 读入全部标准输入
for line in sys.stdin:      # 或逐行读
    print(line.rstrip())
```

和 `input()` 一样，直接读 `sys.stdin` 在没有数据喂入时也会**阻塞等待**。

## 6. 编码不一致的坑

写文件和读文件用了不同的编码，是中文乱码的常见根源。

- **现象**：写入时正常，换一种编码读出来却是乱码，甚至抛 `UnicodeDecodeError`。
- **原因**：文本在磁盘上是按某种编码存成字节的；读的时候若用另一种编码去解码，同样的字节会被解释成不同的字符。
- **解决**：读写同一文件**用一致的编码**，并统一**显式写 `encoding="utf-8"`**，不要依赖系统默认编码。

```python
# 写：UTF-8
with open("note.txt", "w", encoding="utf-8") as f:
    f.write("你好\n")

# 读：必须同样用 UTF-8，否则中文乱码
with open("note.txt", "r", encoding="utf-8") as f:
    print(f.read())
```
