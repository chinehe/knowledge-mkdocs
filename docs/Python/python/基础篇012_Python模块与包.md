> 本篇讲 Python 的代码组织机制：模块（一个 `.py` 文件）之间怎么用 `import` 互相引用、Python 到哪里找模块、模块只执行一次的缓存机制、`if __name__ == "__main__"` 的原理，以及怎么把一组模块组织成“包”（package），包内部又怎么用绝对导入和相对导入互相引用。
> 对照 Go 的 package（以目录为单位）和 Java 的 package/import：Python 的导入更“动态”——导入一个模块时，会真的从头执行一遍那个文件。

写程序不会把所有代码都堆在一个文件里。随着项目变大，需要把代码拆进多个文件、再把文件归拢成目录，然后互相引用。Python 里，一个 `.py` 文件叫**模块**（module），一个含特殊标记文件的目录叫**包**（package）。本篇就讲这套“怎么拆、怎么连”的机制。

## 1. 模块是什么

**一个 `.py` 文件就是一个模块**，模块名就是文件名去掉 `.py`。比如文件 `utils.py` 就是一个名为 `utils` 的模块，里面定义的函数、类、变量都是它的成员。

假设有一个 `utils.py`：

```python
# utils.py
PI = 3.14159

def greet(name: str) -> str:
    return f"你好, {name}!"
```

在另一个文件里，用 `import` 就能使用它的成员，而不必把代码再抄一遍。这就是模块的意义：**让代码能被复用、让项目能被拆分**。

对照：类似 Go 的 package、Java 的 import。区别是 Python 以**单个文件**为模块单位（Go 以目录为单位），而且导入时会**真正执行**那个文件（见第 4 节）。

## 2. 三种导入写法

### 2.1. import 模块

导入整个模块，之后用“模块名.成员”访问：

```python
import utils

print(utils.PI)             # 3.14159
print(utils.greet("Tom"))   # 你好, Tom!
```

好处是来源清晰——看到 `utils.greet` 就知道 `greet` 来自 `utils`，不会和本文件的同名东西混淆。

### 2.2. from 模块 import 成员

只把需要的成员导进来，之后直接用名字，不用写模块名前缀：

```python
from utils import greet, PI

print(PI)               # 3.14159
print(greet("Tom"))     # 你好, Tom!
```

这是日常**最常用**的写法，简洁。代价是看 `greet(...)` 时不能一眼看出它来自哪个模块。

### 2.3. as 起别名

名字太长、或和已有名字冲突时，用 `as` 改个名：

```python
import utils as u                   # 给模块起别名
from utils import greet as hello    # 给导入的成员起别名

print(u.PI)             # 3.14159
print(hello("Tom"))     # 你好, Tom!
```

数据分析里常见的 `import numpy as np`、`import pandas as pd` 就是这种写法的约定俗成。

### 2.4. from 模块 import * 与 __all__

`from 模块 import *` 会把模块里的名字一股脑导进来：

```python
from utils import *     # 把 utils 里的公开名字都导进来
print(greet("Tom"))
```

**不推荐**这种写法：

- **现象**：看代码时不知道某个名字从哪来，还容易和本文件的名字冲突、互相覆盖。
- **原因**：`*` 把一批名字隐式塞进当前命名空间，污染且不可追溯。
- **解决**：改用按需导入 `from utils import greet`，明确写出用到的名字。

模块可以用 `__all__` 这个列表控制 `import *` 到底导出哪些名字：

```python
# utils.py
__all__ = ["greet"]     # import * 时只导出 greet，不导出 PI
```

小结三种写法的取舍：

| 写法 | 访问方式 | 适合 |
|---|---|---|
| `import utils` | `utils.greet()` | 想保留来源、避免冲突 |
| `from utils import greet` | `greet()` | 日常首选，简洁 |
| `import utils as u` | `u.greet()` | 名字太长或冲突时 |
| `from utils import *` | `greet()` | 不推荐 |

## 3. 模块搜索路径 sys.path

执行 `import utils` 时，Python 要去哪里找 `utils.py`？答案是按 `sys.path` 这个**目录列表**从前往后找，找到第一个匹配的就用：

```python
import sys

for p in sys.path:
    print(p)
```

`sys.path` 大致按顺序包含：

1. **当前运行脚本所在的目录**（所以同目录下的模块能直接导入）；
2. 环境变量 `PYTHONPATH` 里列出的目录；
3. Python 标准库所在目录；
4. 第三方包安装目录（`site-packages`）。

理解这个列表，就能解释两类常见困惑：

- 为什么同目录的模块 `import` 得到——因为脚本目录在 `sys.path` 最前面。
- 为什么有时报 `ModuleNotFoundError`——因为模块所在目录不在 `sys.path` 里。

对照：类似 Java 的 classpath、Go 的 module 解析路径，但 Python 的 `sys.path` 是运行时一个可以查看、甚至临时修改的普通列表。

## 4. 模块只执行一次

`import` 一个模块时，Python 会把那个文件**从头到尾执行一遍**：定义函数和类、运行所有顶层语句。执行完，把这个模块对象**缓存**在 `sys.modules` 字典里。之后再 `import` 同一个模块，直接取缓存，**不会重复执行**。

```python
# demo.py
print("demo 被执行了")      # 顶层语句

# main.py
import demo                 # 打印一次“demo 被执行了”
import demo                 # 不再打印，直接用缓存
import sys
print("demo" in sys.modules)  # True，已在缓存里
```

无论导入多少次，`demo` 的顶层代码只跑一次。这个机制很重要：

- 它让“导入很多次”不会有重复执行的副作用；
- 它也是下一节 `if __name__ == "__main__"` 能区分“导入”和“直接运行”的基础。

## 5. `__name__` 与 `if __name__ == "__main__"`

每个模块运行时，Python 都会给它一个内置变量 `__name__`，它的值取决于这个文件是**怎么被启动的**：

- **被直接运行**（如 `python greeting.py`）时，`__name__` 的值是字符串 `"__main__"`；
- **被别的文件导入**（如 `import greeting`）时，`__name__` 的值是模块名 `"greeting"`。

所以这行判断：

```python
if __name__ == "__main__":
    ...
```

意思是“**只有当这个文件被直接运行时，才执行这块代码**；被导入时跳过”。

### 5.1. 为什么需要它

一个文件常有两种身份：既想被别的文件 `import`（当库用），又想自己能直接跑（做演示、测试、当命令行入口）。而上一节讲过，**导入一个模块会从头执行它一遍**。如果把演示代码直接写在顶层，别人一导入就会把你的演示也跑了，通常不是想要的。

把“只在直接运行时才做的事”放进 `if __name__ == "__main__":`，就能两全：

```python
# greeting.py
print(f"[greeting 被加载] __name__ = {__name__}")   # 顶层代码：导入/直接运行都执行


def greet(name: str) -> str:
    return f"你好, {name}!"


if __name__ == "__main__":          # 只有直接运行本文件时才进来
    print(greet("世界"))
    print("这段只在直接运行时出现")
```

两种启动方式，表现不同：

- **直接运行 `python greeting.py`**：`__name__` 是 `"__main__"`，顶层代码和 `if` 块都执行。输出：

    ```text
    [greeting 被加载] __name__ = __main__
    你好, 世界!
    这段只在直接运行时出现
    ```

- **在另一个文件里 `import greeting`**：greeting 的顶层代码照样执行（能看到 `[greeting 被加载]`），但此时它的 `__name__` 是 `"greeting"`，`if` 块**不执行**。输出只有：

    ```text
    [greeting 被加载] __name__ = greeting
    ```

对照：相当于 Java 的 `public static void main`、Go 的 `func main()`——程序入口。但 Python 不是靠“特殊函数名”识别入口，而是靠 `__name__` 这个变量在运行时判断，机制上更灵活。

## 6. 包（package）

单个 `.py` 是模块；**一个含 `__init__.py` 的目录就是“包”**，目录名就是包名。包用来把一组相关模块组织在一起，形成层次结构。

一个典型的包目录：

```text
mypkg/                  ← 包（目录名就是包名 mypkg）
    __init__.py         ← 标记这是一个包，包被导入时执行
    basic.py            ← 子模块 mypkg.basic
    advanced.py         ← 子模块 mypkg.advanced
    sub/                ← 子包
        __init__.py
        helper.py       ← mypkg.sub.helper
```

导入包里的东西，用“点”分隔层级：

```python
import mypkg.basic                  # 导入子模块
from mypkg import basic             # 同上，另一种写法
from mypkg.basic import add         # 直接导入子模块里的函数
from mypkg.sub.helper import func   # 导入子包里的函数
```

### 6.1. `__init__.py` 的作用

- 它是**包被导入时自动执行**的文件，相当于包的“入口”。
- 可以是**空文件**——仅用来标记“这个目录是包”就够了。
- 常见用途一：做包级初始化（设置包级变量、打印日志等）。
- 常见用途二：把子模块里的东西“**提升**”到包级，让外部能直接 `from 包 import 函数`，不必写全 `from 包.子模块 import 函数`：

    ```python
    # mypkg/__init__.py
    from .basic import add, sub         # 把 basic 里的函数提到包级
    from .advanced import add_many

    __all__ = ["add", "sub", "add_many"]  # 控制 from mypkg import * 的导出
    ```

    这样外部就能写 `from mypkg import add`，而不用关心 `add` 具体在哪个子模块里。

> 补充：Python 3.3+ 支持没有 `__init__.py` 的“命名空间包”，但日常项目仍建议每个包都放一个 `__init__.py`，行为最明确、最不容易出意外。

## 7. 绝对导入与相对导入

包内部的模块互相引用，有两种写法。

### 7.1. 绝对导入

从**顶层包名**开始写完整路径：

```python
# mypkg/advanced.py
from mypkg.basic import add      # 绝对导入：从顶层包 mypkg 写起
```

**推荐优先用绝对导入**：路径一目了然，不依赖当前文件的位置，重构时也不易出错。

### 7.2. 相对导入

用点号表示相对于当前包的位置：`.` 表示“当前包”，`..` 表示“父包”，`...` 再上一层，以此类推：

```python
# mypkg/advanced.py
from .basic import add          # . = 当前包 mypkg，导入同包的 basic
from .sub import helper         # 导入当前包下的子包 sub
from ..other import something   # .. = 父包（仅当 mypkg 本身也是某个包的子包时可用）
```

相对导入的好处是：包改名后，内部的相对引用不用跟着改。

### 7.3. 相对导入不能用于直接运行的脚本

这是初学者高频踩的坑：

- **现象**：直接运行一个含相对导入的文件（如 `python mypkg/advanced.py`），报错 `ImportError: attempted relative import with no known parent package`。
- **原因**：直接运行时，该文件被当成顶层脚本，它的 `__name__` 是 `"__main__"`，Python 不知道它属于哪个包，`.basic` 里的 `.`（当前包）就无从谈起。
- **解决**：要么在包内部模块里只用相对导入、而把“真正要直接跑的入口脚本”放在包外并用绝对导入；要么用**模块方式**启动，让 Python 知道它在包里：

    ```bash
    # 不要这样直接跑含相对导入的文件：
    python mypkg/advanced.py          # ✗ 报 attempted relative import ...

    # 用 -m 以“模块路径”启动，advanced 就有了已知的父包 mypkg：
    python -m mypkg.advanced          # ✓
    ```

    `python -m 包.模块` 把参数当成模块路径来启动（注意用点号、不带 `.py`），这样相对导入才成立。

一句话原则：**相对导入适合包内部模块互相引用；真正要“直接运行”的入口脚本，要么用绝对导入，要么用 `python -m 包.模块` 启动。**

## 8. 小结

- **模块**：一个 `.py` 文件就是一个模块，模块名是文件名去掉 `.py`。
- **三种导入**：`import m`（用 `m.x`）、`from m import x`（直接用 `x`，日常首选）、`as` 起别名；`from m import *` 不推荐，`__all__` 控制其导出。
- **搜索路径**：`import` 时按 `sys.path` 从前往后找，脚本所在目录在最前。
- **只执行一次**：模块首次导入时执行一遍并缓存在 `sys.modules`，再次导入直接取缓存。
- **入口判断**：`__name__` 直接运行时为 `"__main__"`、被导入时为模块名；`if __name__ == "__main__":` 用来隔离“仅直接运行才执行”的代码。
- **包**：含 `__init__.py` 的目录；`__init__.py` 可为空，也常用来提升 API 和定义 `__all__`。
- **绝对 vs 相对导入**：绝对导入 `from pkg.sub import x`（推荐）；相对导入 `.`/`..`（仅限包内部，不能直接运行脚本，必要时用 `python -m 包.模块`）。

> 文件内部各部分（docstring、导入区、入口判断等）怎么摆放，见《认识 Python 源文件》篇；标准库有哪些常用模块可供 `import`，见《常用标准库》篇。
