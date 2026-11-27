> 本篇讲一个 Python 源文件（模块）应该长什么样：标准组成部分、各部分的写法与规范。
> 导入机制、包的组织、常用标准库会在后续补充。

## 1. 源文件的标准组成部分

一个规范的 Python 模块文件通常包含以下部分（按顺序）：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
模块文档字符串（Docstring）

这里是模块的详细描述，说明这个文件的用途、功能、作者等信息。
可以包含多行，使用三个双引号包裹。
"""

# 1. 导入标准库模块
import os
import sys
from pathlib import Path
from typing import List, Dict, Optional

# 2. 导入第三方库
import requests
from flask import Flask, request

# 3. 导入本地模块
from .utils import helper_function
from .models import User, Product
from config import Config

# 4. 模块级常量
__version__ = "1.0.0"
__author__ = "Your Name"
MAX_CONNECTIONS = 100
DEFAULT_TIMEOUT = 30

# 5. 模块级变量（如果有）
_cache: Dict[str, any] = {}
_initialized: bool = False

# 6. 类定义
class MyClass:
    """类的文档字符串"""

    def __init__(self):
        """初始化方法"""
        pass

    def public_method(self):
        """公共方法"""
        pass

    def _private_method(self):
        """私有方法（约定俗成）"""
        pass

# 7. 函数定义
def function_one(param1: str, param2: int = 10) -> bool:
    """
    函数的文档字符串

    Args:
        param1: 参数 1 的描述
        param2: 参数 2 的描述，默认值为 10

    Returns:
        返回值的描述

    Raises:
        ValueError: 什么情况下会抛出
    """
    return True

def function_two():
    """另一个函数的文档字符串"""
    pass

# 8. 主程序入口
if __name__ == "__main__":
    # 测试代码或命令行入口
    print(f"Version: {__version__}")
    result = function_one("test", 20)
    print(f"Result: {result}")
```

## 2. 各部分详细说明

### 2.1. Shebang 行（仅 Unix/Linux/Mac）

```python
#!/usr/bin/env python3
```

**作用：**

- 在 Unix/Linux/Mac 系统上，告诉操作系统用哪个解释器执行此脚本
- Windows 系统通常忽略此行

**常见写法：**

```python
#!/usr/bin/env python3      # 推荐：从环境变量查找 python3
#!/usr/bin/python3         # 指定路径，不够灵活
#!/usr/bin/env python      # 可能指向 Python 2（不推荐）
```

**何时需要：**

- ✅ 需要在 Linux/Mac 上直接执行的脚本（如 `./script.py`）
- ❌ 普通模块文件（被导入的文件）不需要

### 2.2. 编码声明

```python
# -*- coding: utf-8 -*-
```

**作用：**

- 指定源文件的字符编码
- Python 3 默认使用 UTF-8，通常不需要显式声明
- 如果文件中包含非 ASCII 字符（如中文注释），建议保留

**现代实践：**

- Python 3.8+ 默认 UTF-8，可以不写
- 但保留此声明是良好的兼容性实践
- 如果使用其他编码（如 GBK），必须声明

### 2.3. 模块文档字符串（Module Docstring）

```python
"""
这是一个用户管理模块

提供用户创建、查询、更新、删除等功能。
支持本地存储和数据库存储两种方式。

示例用法:
    >>> from user_module import User
    >>> user = User.create("Alice", 25)
    >>> print(user.name)
    Alice

作者: 张三
日期: 2024-01-15
版本: 1.0.0
"""
```

**规范：**

- 必须是文件的第一条语句（在 shebang 和编码声明之后）
- 使用三个双引号 `"""`
- 第一行简明扼要，空行后详细描述
- 可以包含示例、作者、版本等信息

### 2.4. 导入语句（Imports）

**导入分组顺序（PEP 8 规范）：**

```python
# 第一组：标准库（按字母排序）
import asyncio
import json
import os
import sys
from collections import defaultdict
from typing import List, Dict

# 第二组：第三方库（按字母排序）
import numpy as np
import pandas as pd
import requests
from flask import Flask

# 第三组：本地模块/项目内导入
from . import utils
from .models import User
from config import settings
from myapp.services import UserService
```

**分组规则：**

1. 每组之间用一空行分隔
2. 组内按字母顺序排列
3. 标准库优先，第三方库次之，本地模块最后

**导入最佳实践：**

```python
# ✅ 推荐：清晰明确的导入
from datetime import datetime, timedelta
import requests

# ✅ 推荐：避免命名冲突
import numpy as np
import pandas as pd

# ⚠️ 谨慎：通配符导入（污染命名空间）
from module import *  # 不推荐，除非明确需要

# ❌ 避免：循环导入
# file_a.py: from file_b import func_b
# file_b.py: from file_a import func_a
# 解决方案：在函数内部导入或重构代码
```

### 2.5. 模块级常量和变量

**模块元信息：**

```python
__version__ = "1.0.0"
__author__ = "Your Name"
__email__ = "your.email@example.com"
__license__ = "MIT"
__copyright__ = "Copyright 2024, Your Name"
```

**业务常量：**

```python
# 配置相关
MAX_RETRIES = 3
TIMEOUT_SECONDS = 30
API_BASE_URL = "https://api.example.com"

# 业务规则
MIN_AGE = 18
MAX_FILE_SIZE_MB = 10
ALLOWED_EXTENSIONS = {'.jpg', '.png', '.gif'}
```

**模块状态变量：**

```python
# 缓存
_cache: Dict[str, any] = {}

# 初始化标志
_initialized: bool = False

# 计数器
_request_count: int = 0
```

**命名注意：**

- 常量：全大写 + 下划线
- 模块私有变量：单下划线开头 `_var`
- 类型注解：建议使用，提高可读性

### 2.6. 类定义

```python
class ClassName:
    """类的文档字符串"""

    # 类属性
    class_var = "shared by all instances"
    _private_class_var = "internal use"

    def __init__(self, param1: str, param2: int = 0):
        """
        初始化方法

        Args:
            param1: 描述
            param2: 描述
        """
        # 实例属性
        self.param1 = param1
        self.param2 = param2
        self._internal_state = None  # 私有属性（约定）

    def public_method(self, arg: str) -> bool:
        """公共方法的文档字符串"""
        return True

    def _private_method(self):
        """私有方法（约定俗成，不强制）"""
        pass

    @classmethod
    def class_method(cls):
        """类方法"""
        return cls.class_var

    @staticmethod
    def static_method(x, y):
        """静态方法"""
        return x + y

    @property
    def computed_property(self):
        """属性装饰器"""
        return self.param1.upper()

    def __str__(self):
        """字符串表示"""
        return f"ClassName({self.param1})"

    def __repr__(self):
        """开发者友好的表示"""
        return f"ClassName('{self.param1}', {self.param2})"
```

**类组织顺序：**

1. 类文档字符串
2. 类属性
3. `__init__` 方法
4. 其他公共方法
5. 私有方法
6. 类方法、静态方法
7. 属性装饰器
8. 魔术方法（`__str__`、`__repr__` 等）

> 类的完整用法（继承、魔术方法、property 等）见《面向对象（类）》篇。

### 2.7. 函数定义

```python
def function_name(param1: type, param2: type = default) -> return_type:
    """
    函数的文档字符串（遵循 Google 或 NumPy 风格）

    Args:
        param1: 参数 1 的描述
        param2: 参数 2 的描述，默认值为 xxx

    Returns:
        返回值的描述

    Raises:
        ValueError: 当参数不合法时
        TypeError: 当参数类型错误时

    Examples:
        >>> function_name("test", 10)
        True
    """
    # 1. 参数验证
    if not param1:
        raise ValueError("param1 cannot be empty")

    # 2. 主要逻辑
    result = some_operation(param1, param2)

    # 3. 返回结果
    return result
```

**函数组织原则：**

- 单一职责：一个函数只做一件事
- 长度控制：尽量不超过 50 行
- 参数数量：不超过 5 个参数（过多考虑封装）
- 副作用最小化：尽量避免修改全局状态

> 函数的完整用法（参数形态、作用域、lambda 等）见《函数》篇。

### 2.8. 主程序入口

```python
if __name__ == "__main__":
    # 简单测试
    print("Running tests...")
    assert function_one("test") == True
    print("All tests passed!")
```

**为什么需要 `if __name__ == "__main__"`？**

```python
# module.py
def hello():
    print("Hello from module!")

print("This runs on import")

if __name__ == "__main__":
    print("This only runs when executed directly")
    hello()

# 场景 1: 直接运行 python module.py
# 输出:
# This runs on import
# This only runs when executed directly
# Hello from module!

# 场景 2: 被导入 from module import hello
# 输出:
# This runs on import
# (不会执行 if 块中的内容)
```

每个 `.py` 文件都有一个内置变量 `__name__`：被直接运行时它的值是 `"__main__"`，被导入时它的值是模块名。因此这个判断能让“直接运行才执行”的代码（测试、命令行入口）和“被导入时要执行”的代码分开。

## 3. 完整的示例文件

### 3.1. 示例一：工具模块

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
字符串处理工具模块

提供常用的字符串操作函数，包括格式化、清理、转换等功能。

示例用法:
    >>> from string_utils import capitalize_words
    >>> capitalize_words("hello world")
    'Hello World'

作者: Python Team
版本: 2.1.0
"""

import re
from typing import List, Optional


# 常量
__version__ = "2.1.0"
DEFAULT_SEPARATOR = "-"
MAX_STRING_LENGTH = 10000


def capitalize_words(text: str) -> str:
    """
    将每个单词的首字母大写

    Args:
        text: 输入字符串

    Returns:
        首字母大写的字符串

    Examples:
        >>> capitalize_words("hello world")
        'Hello World'
    """
    if not isinstance(text, str):
        raise TypeError("Input must be a string")

    if len(text) > MAX_STRING_LENGTH:
        raise ValueError(f"String too long (max {MAX_STRING_LENGTH} chars)")

    return text.title()


def slugify(text: str, separator: str = DEFAULT_SEPARATOR) -> str:
    """
    将文本转换为 URL 友好的 slug 格式

    Args:
        text: 输入文本
        separator: 分隔符，默认为 '-'

    Returns:
        slug 格式的字符串

    Examples:
        >>> slugify("Hello World!")
        'hello-world'
    """
    # 转小写
    text = text.lower()

    # 替换非字母数字字符为分隔符
    text = re.sub(r'[^\w\s]', '', text)
    text = re.sub(r'[\s_]+', separator, text)

    # 去除首尾分隔符
    return text.strip(separator)


def truncate(text: str, max_length: int = 100, suffix: str = "...") -> str:
    """
    截断文本到指定长度

    Args:
        text: 输入文本
        max_length: 最大长度
        suffix: 超出时添加的后缀

    Returns:
        截断后的文本
    """
    if len(text) <= max_length:
        return text

    return text[:max_length - len(suffix)] + suffix


# 测试代码
if __name__ == "__main__":
    print(f"String Utils v{__version__}")
    print("=" * 40)

    test_text = "hello world from python"
    print(f"capitalize_words('{test_text}') = '{capitalize_words(test_text)}'")

    title = "Hello World! This is a Test."
    print(f"slugify('{title}') = '{slugify(title)}'")

    long_text = "这是一段非常长的文本，需要被截断"
    print(f"truncate('{long_text}', 10) = '{truncate(long_text, 10)}'")
```

### 3.2. 示例二：类模块

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
用户模型模块

定义用户数据结构和相关操作。
"""

from datetime import datetime
from typing import Optional, List
import hashlib


class User:
    """
    用户类

    表示系统中的一个用户，包含基本信息和操作方法。

    Attributes:
        id: 用户 ID
        username: 用户名
        email: 邮箱地址
        created_at: 创建时间
    """

    # 类常量
    MIN_USERNAME_LENGTH = 3
    MAX_USERNAME_LENGTH = 50
    SYSTEM_PREFIX = "sys_"

    def __init__(self, user_id: int, username: str, email: str):
        """
        初始化用户

        Args:
            user_id: 用户 ID
            username: 用户名
            email: 邮箱地址

        Raises:
            ValueError: 当用户名或邮箱格式不正确时
        """
        self.id = user_id
        self.username = self._validate_username(username)
        self.email = self._validate_email(email)
        self._password_hash: Optional[str] = None
        self.created_at = datetime.now()
        self.is_active = True
        self._login_count = 0

    def _validate_username(self, username: str) -> str:
        """验证用户名合法性"""
        if not username:
            raise ValueError("Username cannot be empty")
        if len(username) < self.MIN_USERNAME_LENGTH:
            raise ValueError(f"Username too short (min {self.MIN_USERNAME_LENGTH})")
        if len(username) > self.MAX_USERNAME_LENGTH:
            raise ValueError(f"Username too long (max {self.MAX_USERNAME_LENGTH})")
        return username

    def _validate_email(self, email: str) -> str:
        """验证邮箱格式"""
        if not email or '@' not in email:
            raise ValueError("Invalid email format")
        return email.lower()

    def set_password(self, password: str) -> None:
        """设置密码"""
        self._password_hash = hashlib.sha256(password.encode()).hexdigest()

    def check_password(self, password: str) -> bool:
        """验证密码"""
        if self._password_hash is None:
            return False
        return self._password_hash == hashlib.sha256(password.encode()).hexdigest()

    def login(self) -> None:
        """记录登录"""
        self._login_count += 1

    @property
    def login_count(self) -> int:
        """获取登录次数"""
        return self._login_count

    @property
    def display_name(self) -> str:
        """获取显示名称"""
        return self.username.capitalize()

    def is_system_user(self) -> bool:
        """检查是否为系统用户"""
        return self.username.startswith(self.SYSTEM_PREFIX)

    def __str__(self) -> str:
        return f"User({self.username})"

    def __repr__(self) -> str:
        return f"User(id={self.id}, username='{self.username}')"

    def to_dict(self) -> dict:
        """转换为字典"""
        return {
            'id': self.id,
            'username': self.username,
            'email': self.email,
            'created_at': self.created_at.isoformat(),
            'is_active': self.is_active
        }


# 测试
if __name__ == "__main__":
    user = User(1, "alice", "alice@example.com")
    print(user)

    user.set_password("secret123")
    print(f"Password set: {user.check_password('secret123')}")

    user.login()
    user.login()
    print(f"Login count: {user.login_count}")

    print(f"Display name: {user.display_name}")
    print(f"Is system user: {user.is_system_user()}")
    print(f"User data: {user.to_dict()}")
```

## 4. 代码组织和风格指南

### 4.1. 空行使用规范

```python
# 模块级定义之间：2 个空行
def function_one():
    pass


def function_two():
    pass


# 类定义与前后内容：2 个空行
class MyClass:
    pass


# 方法之间：1 个空行
class MyClass2:
    def method_one(self):
        pass

    def method_two(self):
        pass


# 函数内部逻辑段落：1 个空行
def complex_function():
    # 第一部分：初始化
    data = []

    # 第二部分：处理
    for i in range(10):
        data.append(i)

    # 第三部分：返回
    return data
```

### 4.2. 命名一致性和可见性

```python
# 公开 API（无下划线前缀）
def public_function():
    """可以被外部模块使用"""
    pass

class PublicClass:
    """公开类"""
    pass

# 内部使用（单下划线前缀）
def _internal_helper():
    """约定：不应该在外部使用"""
    pass

_internal_var = "internal"

# 名称改写（双下划线前缀）
class MyClass:
    def __private_method(self):
        """会被改写为 _MyClass__private_method"""
        pass

    __private_attr = "private"

# 魔术方法（双下划线前后）
class AnotherClass:
    def __init__(self):
        pass

    def __str__(self):
        return "AnotherClass"
```

## 5. 常见错误和注意事项

### 5.1. 导入相关错误

```python
# ❌ 错误：导入顺序混乱
from .models import User
import os
import requests
from .utils import helper

# ✅ 正确：按标准库、第三方、本地排序
import os
import requests
from .models import User
from .utils import helper

# ❌ 错误：通配符导入导致命名污染
from module import *

# ✅ 正确：明确导入
from module import specific_function, AnotherClass
```

### 5.2. 文档字符串缺失

```python
# ❌ 不好：没有文档
def calculate(a, b):
    return a + b

# ✅ 好：完整文档
def calculate(a: float, b: float) -> float:
    """
    计算两个数的和

    Args:
        a: 第一个数
        b: 第二个数

    Returns:
        两数之和
    """
    return a + b
```

### 5.3. 主入口使用不当

```python
# ❌ 错误：测试代码污染全局
def main_function():
    pass

print("Testing...")  # 导入时就会执行
main_function()

# ✅ 正确：使用 if __name__ == "__main__"
def main_function():
    pass

if __name__ == "__main__":
    print("Testing...")
    main_function()
```

## 6. 小结

**Python 源文件标准结构（按顺序）：**

1. Shebang 行（Unix 可执行脚本）
2. 编码声明
3. 模块文档字符串
4. 导入语句（分组排序）
5. 模块级常量和变量
6. 类定义
7. 函数定义
8. 主程序入口

**关键要点：**

- 遵循 PEP 8 风格指南
- 保持清晰的层次和顺序
- 编写完整的文档字符串
- 使用 `if __name__ == "__main__"` 隔离测试代码
- 合理的空行分隔提高可读性
