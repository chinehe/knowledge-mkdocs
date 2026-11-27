> 本篇讲函数：定义、参数（默认值、`*args`、`**kwargs`、keyword-only）、返回值、作用域、`lambda`、闭包等。
> 本文仍在完善中，以下先收录几条与函数紧密相关、容易踩坑的要点。

## 函数的常见陷阱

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
