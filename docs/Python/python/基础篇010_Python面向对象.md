> 本篇讲 Python 的面向对象：类与实例、三种方法（实例方法 / 类方法 / 静态方法）、`property` 受控属性、继承与 `super()`、多继承与 MRO、魔术方法（dunder），以及封装约定和 `__slots__`。Python 的对象模型比 Java/Go 更灵活：支持多继承，靠一整套魔术方法让自定义对象“像内置类型一样用”，封装则完全靠命名约定而非关键字强制。

面向对象是把“数据”和“操作数据的函数”打包在一起的编程范式。Python 里的“类”（class）是对象的模板，“实例”（instance）是按模板造出来的具体对象。和 Java 不同，Python 没有 `public` / `private` 这类访问控制关键字；和 Go 不同，Python 有完整的继承体系（还支持多继承）。下面从最基础的类定义讲起。

## 1. 类与实例

### 1.1. 定义类与创建实例

用 `class` 定义类，用“类名加括号”创建实例：

```python
class Person:
    """一个简单的类。"""
    pass


p = Person()        # 创建实例
print(p)            # <__main__.Person object at 0x...>
```

- 类名用 `PascalCase`（大驼峰），这是 PEP 8 约定。
- `pass` 是占位语句，表示“什么都不做”，类体暂时为空时用它。
- 紧跟 `class` 的字符串是**文档字符串**（docstring），描述这个类是干什么的。

### 1.2. `__init__` 与 `self`

`__init__` 是**初始化方法**（常被称为构造方法），创建实例时自动调用，用来给实例设置初始属性。每个方法的第一个参数固定是 `self`，代表“当前这个实例”：

```python
class Person:
    def __init__(self, name: str, age: int):
        self.name = name        # 把参数存到实例上，成为实例属性
        self.age = age


p = Person("Alice", 30)         # 自动调用 __init__，Alice/30 传给 name/age
print(p.name, p.age)            # Alice 30
```

几个关键点：

- 创建实例时写 `Person("Alice", 30)`，参数传给 `__init__` 的 `name` / `age`，`self` 由 Python 自动传入，不用自己写。
- `self.name = name` 把数据挂到实例上，之后用 `p.name` 访问。
- 对照 Java：`self` 相当于 Java 的 `this`，但 Java 的 `this` 是隐式的，Python 必须**显式**写出 `self`。对照 Go：类似给 struct 绑定方法时的接收者（receiver），也是显式的。

### 1.3. 实例属性 vs 类属性

属性分两种，位置和归属不同：

- **实例属性**：在 `__init__` 里用 `self.xxx = ...` 定义，每个实例各有一份。
- **类属性**：直接写在类体里，**所有实例共享**一份。

```python
class Person:
    species = "Human"           # 类属性，所有实例共享

    def __init__(self, name: str):
        self.name = name        # 实例属性，各实例独立


p1 = Person("Alice")
p2 = Person("Bob")

print(Person.species)           # Human（通过类访问）
print(p1.species, p2.species)   # Human Human（实例也能读到类属性）
```

### 1.4. 实例属性遮蔽类属性

这是一个必须理解的机制。读 `p1.species` 时，Python **先在实例上找，找不到再去类上找**。于是出现两种改值方式，效果完全不同：

```python
# 改类属性：影响所有还没有同名实例属性的实例
Person.species = "Homo sapiens"
print(p1.species, p2.species)   # Homo sapiens Homo sapiens

# 给某个实例赋同名属性：在该实例上新建一个实例属性，从此“遮蔽”类属性
p1.species = "Cyborg"
print(p1.species)               # Cyborg（读到的是实例自己的）
print(p2.species)               # Homo sapiens（p2 仍读类属性）

Person.species = "Android"      # 再改类属性
print(p1.species)               # Cyborg（p1 已有自己的，不受影响）
print(p2.species)               # Android（p2 跟着变）
```

- **现象**：给实例的类属性“赋值”后，再改类属性对这个实例不再生效。
- **原因**：`p1.species = "Cyborg"` 并没有修改类属性，而是在 `p1` 上**新建了一个同名实例属性**，之后 `p1.species` 优先读这个实例属性，把类属性遮蔽（shadow）了。
- **结论**：类属性适合放“所有实例共享的常量/默认值”；想改某个实例自己的值，就走实例属性。要修改共享值必须用 `类名.属性 = ...`，而不是 `实例.属性 = ...`。

> 一个常见的坑：把**可变对象**（如 `list`）当类属性，所有实例会共享同一个列表，一个实例 `append` 会影响全部。需要“每个实例独立的列表”时，应在 `__init__` 里写 `self.items = []`。

## 2. 方法的三种类型

类里可以定义三种方法，区别在第一个参数和用途。

### 2.1. 实例方法

最常见的方法，第一个参数是 `self`，能访问实例属性和类属性：

```python
class Person:
    species = "Human"

    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

    def greet(self) -> str:
        return f"我是 {self.name}，{self.age} 岁，物种是 {self.species}。"


p = Person("Alice", 30)
print(p.greet())            # 我是 Alice，30 岁，物种是 Human。
```

`p.greet()` 等价于 `Person.greet(p)`——Python 自动把 `p` 作为 `self` 传进去。

### 2.2. 类方法 `@classmethod`

用 `@classmethod` 装饰，第一个参数是 `cls`（当前类本身，不是实例）。典型用途是写**替代构造器**（用不同方式创建实例）：

```python
class Person:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

    @classmethod
    def create_anonymous(cls) -> "Person":
        """创建一个匿名对象。"""
        return cls("匿名", 0)       # 用 cls(...) 而不是写死 Person(...)


p = Person.create_anonymous()
print(p.name, p.age)                # 匿名 0
```

为什么用 `cls(...)` 而不是 `Person(...)`？因为子类继承这个类方法时，`cls` 会自动变成子类，`cls(...)` 就能正确创建**子类**的实例。写死 `Person(...)` 则永远只造父类对象。

### 2.3. 静态方法 `@staticmethod`

用 `@staticmethod` 装饰，**没有** `self` 也没有 `cls`，就是一个“碰巧放在类里的普通函数”。适合放逻辑上属于这个类、但不需要访问实例或类状态的工具函数：

```python
class Person:
    @staticmethod
    def is_adult(age: int) -> bool:
        return age >= 18


print(Person.is_adult(20))      # True
print(Person.is_adult(15))      # False
```

三者对比：

| 方法类型 | 装饰器 | 第一个参数 | 能访问 | 典型用途 |
|---|---|---|---|---|
| 实例方法 | 无 | `self`（实例） | 实例属性 + 类属性 | 操作某个具体对象 |
| 类方法 | `@classmethod` | `cls`（类） | 类属性 | 替代构造器、操作类级状态 |
| 静态方法 | `@staticmethod` | 无 | 都不自动给 | 与类相关的工具函数 |

## 3. property：受控属性

默认情况下属性可以随便读写，没有校验。`@property` 能把方法“伪装成属性”：外部像读属性一样访问 `obj.x`，内部其实走了一个方法。配合 setter 可以在赋值时加校验。

### 3.1. 只读属性

只写 getter、不写 setter，就得到一个**只读、按需计算**的属性：

```python
class Rectangle:
    def __init__(self, width: int, height: int):
        self.width = width
        self.height = height

    @property
    def area(self) -> int:
        return self.width * self.height     # 每次访问实时计算


r = Rectangle(3, 4)
print(r.area)       # 12（像属性一样访问，不写括号）
r.width = 5
print(r.area)       # 20（跟着变）
# r.area = 100      # 报错：没有 setter，不能赋值
```

### 3.2. 带校验的 getter / setter

把真实数据存在一个“内部属性”（约定用下划线前缀，如 `_width`）里，对外暴露同名 property，在 setter 里校验：

```python
class Rectangle:
    def __init__(self, width: int, height: int):
        self.width = width          # 注意：这里会触发下面的 setter 校验
        self.height = height

    @property
    def width(self) -> int:
        return self._width          # getter：读内部值

    @width.setter
    def width(self, value: int):
        if value <= 0:
            raise ValueError("宽度必须大于 0")
        self._width = value         # 校验通过才写入

    @property
    def height(self) -> int:
        return self._height

    @height.setter
    def height(self, value: int):
        if value <= 0:
            raise ValueError("高度必须大于 0")
        self._height = value


r = Rectangle(3, 4)
print(r.width)      # 3
r.width = 10        # 走 setter，校验通过
print(r.width)      # 10
r.width = -1        # 触发 ValueError: 宽度必须大于 0
```

要点：

- getter 用 `@property`，setter 用 `@属性名.setter`，两者方法名相同。
- 内部真实值存在 `self._width`（下划线约定“内部使用”），对外只暴露 `width`。注意 getter / setter 内部访问的是 `self._width`，**不能**写 `self.width`，否则会无限递归调用自己。
- 连 `__init__` 里的 `self.width = width` 也会经过 setter，所以构造时就完成了校验。

对照 Java：这正是 Java 的 getter/setter 模式，但 Java 需要显式写 `getWidth()` / `setWidth()` 并由调用方写括号；Python 的 property 让调用方仍写成 `r.width`，更自然。好处是：一开始可以直接用公开属性，等需要加校验时再改成 property，**调用方代码不用动**。

## 4. 继承与 super()

继承让子类基于父类扩展，自动获得父类的属性和方法。

```python
class Person:
    species = "Human"

    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

    def greet(self) -> str:
        return f"我是 {self.name}，{self.age} 岁。"


class Student(Person):                  # 括号里写父类
    def __init__(self, name: str, age: int, school: str):
        super().__init__(name, age)     # 先调父类的 __init__
        self.school = school            # 再加子类自己的属性

    def greet(self) -> str:             # 方法重写（override）
        base = super().greet()          # 复用父类实现
        return f"{base} 就读于 {self.school}。"


s = Student("Alice", 20, "某大学")
print(s.greet())        # 我是 Alice，20 岁。 就读于 某大学。
print(s.species)        # Human（继承自父类的类属性）
```

要点：

- `class Student(Person):` 让 `Student` 继承 `Person`，自动拥有 `greet`、`species` 等。
- **子类写了 `__init__`，父类的 `__init__` 不会自动执行**（这点和 Java 不同——Java 会隐式调父类无参构造）。必须用 `super().__init__(...)` 显式调用，否则 `self.name` / `self.age` 不会被设置。
- **方法重写**：子类定义同名方法会覆盖父类的；在重写的方法里可用 `super().方法名()` 复用父类逻辑再追加。

### 4.1. isinstance 与 issubclass

判断对象或类的继承关系：

```python
print(isinstance(s, Student))       # True
print(isinstance(s, Person))        # True：子类实例也是父类的实例
print(isinstance(s, object))        # True：所有类都继承自 object
print(issubclass(Student, Person))  # True：Student 是 Person 的子类
```

- `isinstance(对象, 类)`：对象是不是某类（或其子类）的实例。
- `issubclass(子类, 父类)`：类之间的继承关系。
- Python 中**万物皆对象**，所有类都隐式继承自 `object`。

## 5. 多继承与 MRO

Java 只能单继承（类）加多实现（接口），Go 没有继承。Python 允许一个类**同时继承多个父类**：

```python
class Walker:
    def move(self) -> str:
        return "走路"


class Swimmer:
    def move(self) -> str:
        return "游泳"


class Amphibian(Walker, Swimmer):   # 同时继承两个
    pass


a = Amphibian()
print(a.move())                 # 走路（为什么是 Walker 的？见下）
print(Amphibian.__mro__)        # 查看方法解析顺序
```

当多个父类有同名方法时，到底调谁？由 **MRO** 决定。

### 5.1. 什么是 MRO

MRO（Method Resolution Order，方法解析顺序）是 Python 为每个类算出的一个**线性排序的类列表**，决定查找属性/方法时沿哪个顺序找父类：

- 查找时从实例自己的类开始，沿 MRO **从左到右、由子到父**，**找到第一个就用，不再往下**。
- 上面 `Amphibian(Walker, Swimmer)` 的 MRO 是 `Amphibian → Walker → Swimmer → object`，所以 `move()` 命中 `Walker` 的版本。把父类顺序改成 `(Swimmer, Walker)`，就会命中 `Swimmer` 的。
- MRO 由 **C3 线性化算法**计算，保证：子类排在父类前、多个父类按书写顺序排、整体无矛盾。
- 查看方式：`类.__mro__`（元组）或 `类.mro()`（列表）。

### 5.2. super() 的真正含义

很多人以为 `super()` 是“调父类”，更准确的说法是：**调用 MRO 中排在当前类后面的下一个类**。在多继承里，这个“下一个”可能并不是你直接继承的父类。

### 5.3. 菱形继承与协作式 super()

多继承最经典的场景是菱形（钻石）结构：`B` 和 `C` 都继承 `A`，`D` 又同时继承 `B` 和 `C`。

```python
class A:
    def __init__(self):
        print("A.__init__")
        super().__init__()      # A 的 super() 在 D 的 MRO 里指向 object

class B(A):
    def __init__(self):
        print("B.__init__")
        super().__init__()

class C(A):
    def __init__(self):
        print("C.__init__")
        super().__init__()

class D(B, C):
    def __init__(self):
        print("D.__init__")
        super().__init__()


print(D.__mro__)
# (D, B, C, A, object)
d = D()
# 依次打印：D.__init__ / B.__init__ / C.__init__ / A.__init__
```

关键观察：

- `D()` 的调用顺序正好是 MRO 顺序 `D → B → C → A`，且 `A.__init__` **只执行了一次**（而不是经 B 一次、经 C 又一次）。
- 注意 `B.__init__` 里的 `super().__init__()` 调的**不是 `A`，而是 MRO 中 B 后面的 `C`**。这就是“协作式多继承”（cooperative multiple inheritance）的精髓。
- 正因如此，多继承里要坚持用 `super().__init__()` 而不是写死 `A.__init__(self)`——前者让 MRO 上每个类的初始化恰好各跑一次，后者会破坏链条（可能漏调或重复调）。严格的写法是**每个类都调 `super().__init__()`**，哪怕它在当前结构里的下一个就是 `object`，这样类被放进任何多继承结构都不会断链。

## 6. 魔术方法（dunder）

魔术方法（dunder，**d**ouble **under**score，形如 `__xxx__`）是一组“钩子”：你不直接调用它们，而是在对某个对象做特定操作时，Python **自动替你调**。实现了对应的 dunder，自定义对象就能“像内置类型一样用”——能打印、能比较、能 `len()`、能 `for` 遍历、能用 `+`、能当字典键。

对照 Java：相当于重写 `toString()` / `equals()` / `hashCode()`、实现 `Comparable` / `Iterable` 接口，但 Python 把这些统一成一套协议，覆盖面大得多（连 `+`、`[]`、`in`、`with` 都能自定义）。

### 6.1. `__repr__` 与 `__str__`

两者都返回字符串，但用途不同：

```python
class Point:
    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y

    def __repr__(self) -> str:
        return f"Point(x={self.x}, y={self.y})"     # 面向开发者

    def __str__(self) -> str:
        return f"({self.x}, {self.y})"              # 面向用户


p = Point(1, 2)
print(str(p))       # (1, 2)          —— 用 __str__
print(repr(p))      # Point(x=1, y=2) —— 用 __repr__
print(p)            # (1, 2)          —— print 优先 __str__
print([p])          # [Point(x=1, y=2)] —— 容器里打印用 __repr__
```

约定：

- `__repr__`：**无歧义、面向开发者**。惯例是返回形如 `Point(x=1, y=2)` 的字符串，最好能粘回代码重建对象。调试、REPL 回显、在容器里打印（如 `print([p1, p2])`）用的都是它。
- `__str__`：**可读、面向用户**。`print(obj)` / `str(obj)` 优先用它；**没定义 `__str__` 时自动退回 `__repr__`**。所以如果只想写一个，写 `__repr__`。

### 6.2. `__eq__` 与 `__hash__`

`__eq__` 自定义相等判断（`==` 的背后）；`__hash__` 计算哈希值（放进 `set` 或当 `dict` 键时需要）。这两个有一条**必须记住的捆绑规则**。

```python
class Point:
    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Point):
            return NotImplemented       # 不是同类，交还给 Python 处理
        return self.x == other.x and self.y == other.y

    def __hash__(self) -> int:
        return hash((self.x, self.y))   # 基于参与相等判断的字段


p1 = Point(1, 2)
p2 = Point(1, 2)
p3 = Point(3, 4)

print(p1 == p2)         # True —— 值相等（__eq__）
print(p1 is p2)         # False —— 不是同一个对象
print(len({p1, p2, p3}))  # 2 —— p1、p2 相等且哈希相同，被去重
```

几个要点：

- **默认 `==` 比的是身份**（等价于 `is`，即“是不是同一个对象”）。自定义 `__eq__` 后才按值比较。
- **自定义 `__eq__` 会使对象变得不可哈希**：
    - **现象**：定义了 `__eq__` 却没定义 `__hash__` 后，把对象放进 `set` 或当 `dict` 键会报 `TypeError: unhashable type`。
    - **原因**：一旦定义 `__eq__`，Python 会自动把 `__hash__` 置为 `None`。因为“相等的对象必须有相等的哈希值”，你改了相等的定义，Python 不知道哈希该怎么算，干脆禁用逼你显式处理。
    - **解决**：需要可哈希就同时定义 `__hash__`，通常基于参与相等判断的那些字段：`return hash((self.x, self.y))`。
- **`__eq__` 的参数标注成 `object`**：
    - **现象**：若不标注，静态检查器（如 IDE）会报“方法签名与基类 `object.__eq__` 不匹配”。
    - **原因**：基类 `object.__eq__` 的参数类型是 `object`（能和任何东西比）。不标注时检查器从方法体反推，把参数类型收窄成“必须有 x、y 的东西”，比 `object` 更窄，违反里氏替换（重写时参数类型只能更宽不能更窄）。
    - **解决**：显式写 `def __eq__(self, other: object)`。标成 `object` 后签名对齐，且 `isinstance(other, Point)` 之后检查器会把 `other` **收窄**为 `Point`，后续访问 `other.x` 也不会报错。
- **`NotImplemented`**：比较的另一方不是同类时返回这个特殊单例（注意不是 `NotImplementedError` 异常），Python 会转而尝试反向比较 `other.__eq__(self)`，都不行才判为不相等。这是实现 `__eq__` 的标准写法。

### 6.3. 容器协议

实现这几个 dunder，对象就能像列表/字典一样用：

| 操作 | 魔术方法 | 说明 |
|---|---|---|
| `len(obj)` | `__len__` | 返回长度（非负整数） |
| `obj[i]` | `__getitem__` | 下标/键取值，可支持切片和负索引 |
| `obj[i] = v` | `__setitem__` | 下标赋值 |
| `for x in obj` | `__iter__` | 返回一个迭代器 |
| `x in obj` | `__contains__` | 成员判断（没定义时会退回用 `__iter__` 逐个比） |

```python
class Bookshelf:
    def __init__(self, *books: str):
        # *books 把若干书名收成 tuple，再转成 list 存起来
        self._books: list[str] = list(books)

    def __len__(self) -> int:
        return len(self._books)

    def __getitem__(self, index: int) -> str:
        return self._books[index]       # 委托给内部 list，切片/负索引自动支持

    def __setitem__(self, index: int, value: str):
        self._books[index] = value

    def __iter__(self):
        return iter(self._books)        # 返回内部 list 的迭代器

    def __contains__(self, name: str) -> bool:
        return name in self._books

    def __repr__(self) -> str:
        return f"Bookshelf({self._books})"


shelf = Bookshelf("Python", "Go", "Rust")
print(len(shelf))       # 3        —— __len__
print(shelf[0])         # Python   —— __getitem__
print(shelf[-1])        # Rust     —— 负索引自动支持
print(shelf[0:2])       # ['Python', 'Go'] —— 切片自动支持
shelf[1] = "C++"        # __setitem__
print("C++" in shelf)   # True     —— __contains__

for book in shelf:      # __iter__
    print(book)
```

两个省力套路：

- `__getitem__` 直接 `return self._books[index]`，把切片、负索引的处理全甩给内部 list，自己不用操心——这是“组合内置类型”的常用手法。
- 即使没写 `__iter__`，只要实现了 `__getitem__`，`for` 也能工作（Python 会从 `obj[0]` 一直取到抛 `IndexError`）。但现代写法仍优先显式写 `__iter__`，语义更清楚。

### 6.4. 运算符重载

`a + b` 本质是调 `a.__add__(b)`。常见运算符对应：

| 运算符 | 魔术方法 |
|---|---|
| `+` | `__add__` |
| `-` | `__sub__` |
| `*` | `__mul__` |
| `<` `<=` `>` `>=` | `__lt__` `__le__` `__gt__` `__ge__` |

```python
class Bookshelf:
    def __init__(self, *books: str):
        self._books: list[str] = list(books)

    def __add__(self, other: "Bookshelf") -> "Bookshelf":
        if not isinstance(other, Bookshelf):
            return NotImplemented
        return Bookshelf(*self._books, *other._books)   # 合并成新对象

    def __repr__(self) -> str:
        return f"Bookshelf({self._books})"


a = Bookshelf("Python", "Go")
b = Bookshelf("Rust")
print(a + b)        # Bookshelf(['Python', 'Go', 'Rust'])
```

要点：

- 和 `__eq__` 一样，不支持的类型就 `return NotImplemented`，Python 会尝试反向运算（如 `b.__radd__(a)`）。
- `__add__` 返回**新对象**，不原地修改 `self`，符合 `+` 的直觉（`a + b` 不该改 a）。
- 类型注解里 `"Bookshelf"` 加引号是**前向引用**：类定义还没完成时引用类自身，需用字符串形式（Python 3.12 下也可不加，加引号是兼容各版本的稳妥写法）。
- 对照 Java（不支持运算符重载，字符串 `+` 除外）/ Go（不支持）：Python 支持但约定克制，只在“语义真的像加法/比较”时才用，别滥用。

## 7. 封装约定

Java 有 `private` / `protected` / `public` 由编译器强制，Python **没有**，全靠命名约定：

| 写法 | 含义 | 强制力 |
|---|---|---|
| `name` | 公开（public） | 随便访问 |
| `_name` | 约定“内部使用” | 纯约定，不强制 |
| `__name` | 触发 name mangling（名称改写） | 有一定门槛，非真 private |
| `__name__` | 魔术方法/属性（dunder） | 别自己起这种名 |

### 7.1. 单下划线 `_name`

就是一块“请勿打扰”的牌子——告诉别人“这是实现细节，别直接依赖”，但门没锁，外部照样能访问。前面 property 例子里的 `self._width`、容器例子里的 `self._books` 就是这个意思。

### 7.2. 双下划线 `__name` 与 name mangling

**前缀双下划线、结尾没有双下划线**的属性会触发 **name mangling（名称改写）**：Python 自动把 `__name` 改写成 `_类名__name`。

```python
class Account:
    def __init__(self, owner: str):
        self.owner = owner          # 公开
        self._balance = 0           # 约定内部
        self.__pin = "1234"         # 实际存成 _Account__pin

    def check_pin(self, pin: str) -> bool:
        return self.__pin == pin    # 类内部用原名访问


acc = Account("Alice")
print(acc.owner)                # Alice
print(acc._balance)             # 0（能访问，但约定上不该碰）
print(acc.__dict__)             # {'owner': 'Alice', '_balance': 0, '_Account__pin': '1234'}
# print(acc.__pin)              # 报错：AttributeError，没有叫 __pin 的属性
print(acc._Account__pin)        # 1234 —— 用改写后的真名仍能访问
```

要点：

- 类内部写 `self.__pin`，Python 自动翻译成 `self._Account__pin`；查看 `acc.__dict__` 能亲眼看到真实名字。
- 外部 `acc.__pin` 报错，但用 `acc._Account__pin` 仍能访问——所以**不是真 private**，只是改名增加门槛。
- 真正目的是**防止子类不小心覆盖父类的同名属性**：父类的 `__x` 变 `_父__x`，子类的 `__x` 变 `_子__x`，互不干扰，而非为了“保密”。

## 8. `__slots__`

默认情况下，每个实例用一个字典 `__dict__` 存属性，所以能随时动态添加属性（`obj.新属性 = 值`）。灵活，但字典有内存开销。`__slots__` 让你**预先声明类只有哪些属性**：

```python
class SlotPoint:
    __slots__ = ("x", "y")      # 只允许 x、y 两个属性

    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y


sp = SlotPoint(1, 2)
print(sp.x, sp.y)               # 1 2
sp.x = 10                       # 修改已声明属性，正常
print(hasattr(sp, "__dict__"))  # False —— 没有 __dict__ 了

# 添加声明之外的属性会报错
try:
    sp.z = 3
except AttributeError as e:
    print("报错:", e)           # 报错: 'SlotPoint' object has no attribute 'z'
```

效果与取舍：

- 实例不再有 `__dict__`，属性存在固定“槽位”里，**内存更省**（创建海量实例时差别明显），访问也略快。
- **不能再加声明之外的属性**，相当于把“动态加属性”这个特性关掉。
- 代价：失去动态性，多继承时也有些限制。所以只在“属性固定、且要创建大量实例”的场景才用，日常类不必加。
- 对照 Java：Java 对象的字段本来就是固定声明的，`__slots__` 相当于让 Python 类回到“字段固定”的状态。

## 小结

- **类与实例**：`class` 定义、`__init__` 初始化、`self` 是当前实例；实例属性各自独立，类属性全体共享，注意实例属性会遮蔽类属性。
- **三种方法**：实例方法（`self`）、类方法（`@classmethod` + `cls`，适合替代构造器）、静态方法（`@staticmethod`，无 self/cls）。
- **property**：用 getter/setter 把方法伪装成属性，可加校验；内部值存 `_x`，对外暴露 `x`。
- **继承**：`class 子(父)`；子类 `__init__` 不自动调父类，需 `super().__init__()`；方法重写配合 `super()` 复用。
- **多继承与 MRO**：MRO（C3）决定查找顺序，`super()` 调的是 MRO 里的下一个；菱形继承中坚持用 `super()` 让每个 `__init__` 恰好跑一次。
- **魔术方法**：`__repr__`/`__str__`（开发者 vs 用户）、`__eq__`/`__hash__`（捆绑规则 + 参数标 `object`）、容器协议、运算符重载。
- **封装与 slots**：`_name`（约定内部）、`__name`（name mangling 防覆盖，非真 private）、`__slots__`（固定属性、省内存、禁动态加属性）。
