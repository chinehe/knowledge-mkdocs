## 1. 安装前检查
在很多系统上，Python都是预装的，因此在安装前，可以先执行`python`（或者`py`）命令看看python是否已经预装了。

如果已经安装了，可以看到包含版本号的响应，例如：
```shell
Python 3.9.6 (tags/v3.9.6:db3ff76, Jun 28 2021, 15:26:21) [MSC v.1929 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
```

如果没有看到这些信息，则需要安装。
> 如果版本号是Python 2.x.x，则说明预装的是已经不受支持的Python 2，它已经不适合开发。你可以尝试运行`python3`命令，看看是否也已经安装Python 3.x.x。如果没有，则说明需要安装最新版本的Python。

## 2. 安装

### 2.1 Windows系统安装

步骤1：下载安装包
1. 访问 [Python官方下载页面](https://www.python.org/downloads/)
2. 点击 **Download Python 3.x.x**（当前最新稳定版）

步骤2：运行安装程序
1. 双击下载的 `.exe` 文件
2. **关键操作**：
   - ✅ 勾选 `Add Python to PATH`（非常重要！）
   - 选择 `Install Now`（默认安装所有组件）


> ⚠️ **常见错误**：忘记勾选 `Add Python to PATH` 会导致命令行无法识别 `python` 命令

步骤3：验证安装
```shell
## 打开命令提示符（cmd）
python --version
## 应显示：Python 3.x.x

## 测试运行
python -c "print('Hello Python!')"
```

### 2.2 macOS系统安装

#### 2.2.1. 方法一：使用官方安装包（推荐）
1. 从 [Python官网](https://www.python.org/downloads/macos/) 下载 `.pkg` 文件
2. 双击安装，按提示完成
3. 验证安装：
```shell
python3 --version
```

#### 2.2.2. 方法二：使用Homebrew（适合开发者）
```shell
## 1. 安装Homebrew（如未安装）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

## 2. 安装Python
brew install python

## 3. 验证
python3 --version
```

### 2.3. Linux系统安装

#### 2.3.1. Ubuntu/Debian系统
```shell
## 1. 更新软件包
sudo apt update

## 2. 安装Python3和pip
sudo apt install python3 python3-pip

## 3. 验证
python3 --version
pip3 --version
```

#### 2.3.2. CentOS/RHEL系统
```shell
## 1. 安装EPEL仓库
sudo yum install epel-release

## 2. 安装Python
sudo yum install python3 python3-pip

## 3. 验证
python3 --version
```

## 3. 推荐IDE
| 工具 | 用途 | 安装方式 |
|------|------|----------|
| VS Code | 轻量级编辑器 | [官网下载](https://code.visualstudio.com/) |
| PyCharm Community | 专业Python IDE | [官网下载](https://www.jetbrains.com/pycharm/) |
| Jupyter Notebook | 数据分析环境 | `pip install notebook` |

## 4. 配置项目解释器

装好 Python、用虚拟环境（如 uv 创建的 `.venv`）建好项目之后，还要让 IDE **使用项目里那个虚拟环境的解释器**。这一步最容易被忽略，但不做对会有两个典型后果：

* 代码补全、跳转、类型检查用的是别的 Python，提示不准；
* 运行或调试时报 `ModuleNotFoundError`，因为用错解释器、找不到装在虚拟环境里的依赖。

下面假设项目目录是 `my-service`，虚拟环境在 `my-service/.venv`。

### 4.1. VS Code

1. 用 VS Code 打开项目根目录。
2. 按 `Ctrl/Cmd + Shift + P` 打开命令面板，输入并选择 `Python: Select Interpreter`。
3. 在列表里选路径指向 `my-service/.venv/bin/python`（Windows 为 `my-service\.venv\Scripts\python.exe`）的那一项，通常会标注 `('.venv')`。
4. 选好后，窗口右下角状态栏会显示当前解释器，例如 `Python 3.12.x ('.venv')`。

> 若列表里没有出现 `.venv`，可以选 `Enter interpreter path` 手动指到上面的路径。

### 4.2. PyCharm

1. 打开 `Settings`（Windows: `File → Settings`；macOS: `PyCharm → Settings`）。
2. 进入 `Project: <项目名> → Python Interpreter`。
3. 点右上角齿轮或 `Add Interpreter → Add Local Interpreter`。
4. 左侧选 `Existing`（已存在的环境），解释器路径浏览到 `my-service/.venv/bin/python`。
5. 确定后，设置页会列出该环境里已安装的包，状态栏也会显示对应解释器。

> PyCharm 有时会自动探测到项目里的 `.venv` 并在顶部弹条提示"配置解释器"，直接采纳即可。

## 5. 使用调试器

Python 在 IDE 里的断点调试，与其他语言的体验基本一致：设断点、启动调试、逐步执行、观察变量和调用栈。前提是已按上一节选对解释器。

以一个入口文件 `main.py` 为例：

```python
def main():
    message = "hello"
    print(message)


if __name__ == "__main__":
    main()
```

### 5.1. VS Code

1. 打开 `main.py`，在 `print(message)` 所在行号左侧点击，出现红点即断点。
2. 按 `F5` 启动调试（首次会让你选择调试配置，选 `Python File`）。
3. 程序在断点处暂停，左侧 `Run and Debug` 面板显示局部变量和调用栈，顶部工具条提供继续、单步跳过、单步进入等操作。

### 5.2. PyCharm

1. 打开 `main.py`，在目标行号右侧点击设置断点。
2. 右键编辑器选 `Debug 'main'`，或点击运行配置旁的调试（虫子）图标。
3. 程序在断点处暂停，底部 `Debug` 面板显示变量与调用栈，用工具条上的按钮或快捷键继续执行。

### 5.3. 常用调试快捷键对照

| 操作 | VS Code | PyCharm |
| :--- | :--- | :--- |
| 继续运行到下一个断点 | `F5` | `F9` |
| 单步跳过（不进入函数） | `F10` | `F8` |
| 单步进入（进入函数内部） | `F11` | `F7` |
| 跳出当前函数 | `Shift + F11` | `Shift + F8` |
| 停止调试 | `Shift + F5` | `Cmd/Ctrl + F2` |

> 命令行与 IDE 图形界面各有适用场景：图形界面创建项目、装包、配置解释器都更直观；但命令行（如 `uv` 系列命令）跨 IDE 通用，也更能看清每一步在做什么。初学阶段建议以命令行为主理解机制，日常开发再按习惯使用 IDE 的图形功能。
