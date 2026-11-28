> 本篇讲 Python 的错误处理：`try / except / else / finally` 的完整结构、捕获特定异常、`raise` 主动抛出与异常链、自定义异常类、异常类层次，以及 Python 特有的错误处理哲学 EAFP。

程序运行时出的错，在 Python 里以“异常”（exception）的形式表达：出错时会**抛出**一个异常对象，如果没人处理，它会一路向上传播，最终让程序带着一段 traceback（错误栈）终止。Python 处理错误的方式和 Go 很不一样——Go 靠函数返回错误值（`if err != nil`）逐层判断，Python 则靠抛出/捕获异常来控制流程。

## 1. try / except 基础

把可能出错的代码放进 `try`，一旦出错就跳到匹配的 `except` 分支：

```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("除数不能为 0")
```

和 Java 的 `try / catch` 结构相似，但有两点不同：

- 关键字是 `except`，不是 `catch`；
- Python **没有受检异常**，不需要在函数签名上声明可能抛出什么（Java 要写 `throws`）。

## 2. 捕获特定异常

### 2.1. 用 as 拿到异常对象

`except 异常类 as e` 会把异常对象绑定到 `e`，可以打印它、读取细节：

```python
try:
    int("abc")
except ValueError as e:
    print(f"转换失败: {e}")          # 转换失败: invalid literal for int() with base 10: 'abc'
    print(type(e))                   # <class 'ValueError'>
    print(type(e).__name__)          # ValueError（只要类名）
```

### 2.2. 捕获多个异常

一个 `except` 用元组同时匹配多种异常；也可以写多个 `except` 分别处理。多个分支从上往下匹配，第一个命中的执行，其余跳过：

```python
# 一个分支处理多种异常
try:
    risky()
except (ValueError, TypeError) as e:
    print("值或类型错误:", e)

# 多个分支分别处理
try:
    value = data["key"]
except ValueError:
    print("值错误")
except KeyError:
    print("键不存在")
```

### 2.3. 不要用裸 except 吞掉一切

`except:`（裸）或 `except Exception:` 不加区分地捕获所有异常，会把真正的 bug 一起藏起来，出了问题很难排查。

- **现象**：程序行为异常，却没有任何报错信息，排查无从下手。
- **原因**：一个过于宽泛的 `except` 把本该暴露的错误也静默吞掉了。
- **解决**：只捕获你**预期且能处理**的具体异常，其余让它自然抛出。

```python
# ❌ 不好：吞掉所有错误，连 bug 都看不到
try:
    do_something()
except:
    pass

# ✅ 好：只接自己能处理的
try:
    do_something()
except FileNotFoundError:
    print("文件不存在，改用默认配置")
```

## 3. else 与 finally

完整的结构是 `try / except / else / finally`，后两个子句可选。

### 3.1. else：try 没出错时才执行

```python
try:
    n = int("123")
except ValueError:
    print("转换失败")
else:
    print("转换成功:", n)     # try 没抛异常，才走这里
```

规则：`try` 块**没有**发生异常时执行 `else`；一旦进了某个 `except`，就跳过 `else`。

`else` 的意义是把“可能出错的代码”和“成功之后才做的后续处理”分开。否则如果把后续代码也塞进 `try`，`try` 范围过大，后续代码里意外抛出的同类异常会被 `except` 误接：

```python
# 不好：process 里若也抛 KeyError，会被下面的 except 误判成“缺少配置”
try:
    value = config["port"]
    result = process(value)
except KeyError:
    print("缺少 port 配置")

# 好：只让取配置在 try 里，后续放 else
try:
    value = config["port"]
except KeyError:
    print("缺少 port 配置")
else:
    result = process(value)   # 只有成功取到配置才执行
```

> 这个思路和流程控制里的“循环 else”异曲同工——都是“没出意外时才走的分支”。

### 3.2. finally：无论如何都执行

不管 `try` 成功、失败、还是中途 `return` / `break`，`finally` 里的代码**一定会执行**，常用于释放资源：

```python
try:
    f = open("data.txt")
    data = f.read()
except FileNotFoundError:
    print("文件不存在")
finally:
    print("清理动作总会执行")
```

`finally` 的作用相当于 Java 的 `finally`、Go 的 `defer`。即使在 `try` 里 `return`，`finally` 也会在真正返回之前先执行：

```python
def parse(s):
    try:
        return int(s)         # 即使这里 return
    except ValueError:
        return -1
    finally:
        print("finally 仍会执行")
```

> 在 Python 里，资源清理更地道的做法是用 `with` 上下文管理器（见进阶篇），它能自动关闭资源，比手写 `finally` 简洁。`finally` 适合 `with` 覆盖不了的通用清理。

### 3.3. 执行顺序小结

- **没有异常**：`try` → `else` → `finally`
- **有异常且被接住**：`try`（到出错处）→ 匹配的 `except` → `finally`（跳过 `else`）
- **有异常但没被接住**：`try`（到出错处）→ `finally` → 异常继续向外抛出

## 4. raise 与异常链

### 4.1. raise：主动抛出异常

除了被动捕获，也可以主动抛出异常，常见于参数校验：

```python
def set_age(age):
    if age < 0:
        raise ValueError(f"年龄不能为负: {age}")
    return age
```

`raise 异常类(消息)` 一般传一个描述性消息。对照 Go 的 `return errors.New(...)`、Java 的 `throw new ...`。

### 4.2. 裸 raise：原样重新抛出

在 `except` 块里单独写一个不带参数的 `raise`，表示“把当前这个异常原样再抛出去”，常用于“记录日志但不吞掉错误”：

```python
try:
    risky()
except ValueError:
    print("记录日志：出错了")
    raise                      # 原样抛出，交给外层处理
```

### 4.3. raise ... from ...：异常链

在处理一个异常的过程中抛出新异常时，用 `from` 把原始异常挂上去，保留“因果链”。traceback 会同时显示两个异常，排查更清楚：

```python
def load_config(raw):
    try:
        return int(raw)
    except ValueError as e:
        raise RuntimeError("配置加载失败") from e
```

抛出后，新异常的 `__cause__` 属性会指向原始异常。traceback 中会出现一句提示：原异常“是下面这个异常的直接原因”。对照 Java 的异常 cause（`new RuntimeException(msg, e)`），`from e` 就是 Python 版的 caused-by。

## 5. 自定义异常类

继承 `Exception` 就能定义自己的异常类型（不要直接继承更底层的 `BaseException`，原因见下一节）。好处是调用方可以**精确捕获业务异常**，而不是笼统地接 `Exception`：

```python
class ConfigError(Exception):
    """配置相关错误的基类。"""

class MissingKeyError(ConfigError):
    """缺少必需的配置项。"""

def get_config(d, key):
    if not d:
        raise ConfigError("配置为空")
    if key not in d:
        raise MissingKeyError(f"缺少配置项: {key}")
    return d[key]
```

实战中常见的模式：为一个模块或库建一个异常基类（如 `ConfigError`），各种具体错误都继承它。调用方既可以用 `except MissingKeyError` 精确捕获某一种，也可以用 `except ConfigError` 一网打尽这个库的所有错误：

```python
try:
    get_config({}, "port")
except ConfigError as e:       # 基类能接住它的所有子类
    print(f"{type(e).__name__}: {e}")
```

需要携带额外信息时，可以重写 `__init__` 存字段（如出错的键名、状态码等）。

## 6. 异常类层次

Python 所有异常都在一棵继承树上，理解它才能用好“捕获父类 = 捕获一批子类”：

```text
BaseException              最顶层，不要直接捕获
 ├── SystemExit            sys.exit() 触发
 ├── KeyboardInterrupt     Ctrl+C 触发
 └── Exception             几乎所有“正常”异常的基类，业务代码捕获这个
      ├── ValueError
      ├── TypeError
      ├── LookupError
      │    ├── KeyError
      │    └── IndexError
      ├── ArithmeticError
      │    └── ZeroDivisionError
      └── OSError
           └── FileNotFoundError
```

两个关键点：

- **捕获父类会连带捕获其所有子类**。`except LookupError` 能同时接住 `KeyError` 和 `IndexError`；`except Exception` 能接住几乎所有业务异常。

    ```python
    try:
        {"a": 1}["b"]          # KeyError
    except LookupError as e:   # 父类，一次接住 KeyError / IndexError
        print(type(e).__name__, "被 LookupError 接住")
    ```

- **为什么不要捕获 `BaseException` 或用裸 `except`**：它们会连 `KeyboardInterrupt`（Ctrl+C）和 `SystemExit`（正常退出）一起吞掉，导致程序按 Ctrl+C 都停不下来。业务代码捕获的上限应是 `Exception`。

自定义异常继承 `Exception` 后，就自动接入了这棵树，可以被 `except Exception` 接住。

## 7. EAFP vs LBYL

这是 Python 与许多语言在错误处理“风格”上的核心差异。面对“某个操作可能出错”，有两种思路：

- **LBYL**（Look Before You Leap，三思而后行）：**先检查**条件满足再动手。
- **EAFP**（Easier to Ask Forgiveness than Permission，先斩后奏）：**先做**，出错了再用 `try / except` 处理。

Python 更偏向 **EAFP**。以“取字典里可能不存在的键”为例：

```python
# LBYL：先检查
if "port" in config:
    port = config["port"]
else:
    port = 8080

# EAFP：先取，接住异常（更 Pythonic）
try:
    port = config["port"]
except KeyError:
    port = 8080
```

Python 偏爱 EAFP 的原因：

1. **避免竞态**：LBYL 把“检查”和“使用”分成两步，中间状态可能变化（文件、并发场景尤其明显——检查时资源在，使用时已没了）；EAFP 一步到位。
2. **少做重复工作**：LBYL 的 `in` 检查已经查了一次字典，取值又查一次；EAFP 只查一次。
3. **异常开销不大**：Python 里抛出/捕获异常的成本不高，不像某些语言需要极力避免异常。

对照 Go：Go 是极致的 LBYL + 显式错误值（`if err != nil`），刻意不用异常控制流程；Python 恰好相反，鼓励用异常。这是两种语言哲学的分水岭，从 Go 转过来需要主动适应。

> 当然不必无脑 EAFP。像上面“取默认值”这种场景，字典本身就有更地道的 `config.get("port", 8080)`。EAFP 更适合“正常路径几乎总是成功、出错属于少数”的情况。
