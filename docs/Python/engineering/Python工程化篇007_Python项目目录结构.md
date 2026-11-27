> 合理的项目目录结构对可维护性、可扩展性和团队协作至关重要。本篇介绍几种常见的项目组织模式，按项目类型选择即可。

## 1. 简单项目结构

适用于小型脚本、工具程序或学习项目。

```
my_project/
├── main.py              # 主程序入口
├── utils.py             # 工具函数
├── config.py            # 配置文件
├── requirements.txt     # 依赖列表
└── README.md            # 项目说明
```

**示例：数据爬取脚本**

```
web_scraper/
├── scraper.py           # 爬虫主逻辑
├── parsers.py           # 数据解析
├── storage.py           # 数据存储
├── config.json          # 配置（目标网站、字段等）
├── requirements.txt     # requests, beautifulsoup4
└── README.md
```

**特点：**

- ✅ 结构简单，一目了然
- ✅ 适合单人开发或小项目
- ❌ 不适合大型项目
- ❌ 模块组织不够清晰

## 2. 标准包结构（推荐）

适用于中型项目、可发布的 Python 包。

```
my_project/
├── my_package/              # 主包目录
│   ├── __init__.py          # 包初始化文件
│   ├── core.py              # 核心逻辑
│   ├── utils.py             # 工具函数
│   ├── models.py            # 数据模型
│   ├── config.py            # 配置
│   └── exceptions.py        # 自定义异常
│
├── tests/                   # 测试目录
│   ├── __init__.py
│   ├── test_core.py
│   ├── test_utils.py
│   └── test_models.py
│
├── docs/                    # 文档目录
│   ├── index.md
│   ├── api.md
│   └── tutorial.md
│
├── examples/                # 示例代码
│   ├── basic_usage.py
│   └── advanced_example.py
│
├── scripts/                 # 辅助脚本
│   ├── setup_db.py
│   └── deploy.sh
│
├── data/                    # 数据文件（如有）
│   ├── input/
│   └── output/
│
├── .gitignore               # Git 忽略配置
├── .env                     # 环境变量（不提交到 Git）
├── .env.example             # 环境变量示例
├── requirements.txt         # 生产环境依赖
├── requirements-dev.txt     # 开发环境依赖
├── setup.py                 # 包安装配置（传统方式）
├── pyproject.toml           # 项目配置（现代方式）
├── README.md                # 项目说明
├── LICENSE                  # 许可证
└── CHANGELOG.md             # 变更日志
```

### 2.1. 各目录详细说明

**主包目录 (`my_package/`)**

```python
# my_package/__init__.py
"""
My Package - 一个有用的 Python 包

提供 XXX、YYY、ZZZ 等功能。
"""

__version__ = "1.0.0"
__author__ = "Your Name"

from .core import main_function
from .utils import helper_function
from .models import DataModel

# 定义包的公开 API
__all__ = [
    'main_function',
    'helper_function',
    'DataModel',
]
```

**测试目录 (`tests/`)**

```python
# tests/test_core.py
"""核心模块的单元测试"""

import unittest
from my_package.core import main_function

class TestCoreFunction(unittest.TestCase):

    def test_normal_case(self):
        """测试正常情况"""
        result = main_function("input")
        self.assertEqual(result, "expected")

    def test_edge_case(self):
        """测试边界情况"""
        with self.assertRaises(ValueError):
            main_function("")

if __name__ == "__main__":
    unittest.main()
```

**示例目录 (`examples/`)**

```python
# examples/basic_usage.py
"""基础使用示例"""

from my_package import main_function, DataModel

# 示例 1：简单调用
result = main_function("test input")
print(f"Result: {result}")

# 示例 2：使用数据模型
data = DataModel(name="example", value=42)
processed = main_function(data)
print(f"Processed: {processed}")
```

### 2.2. 配置文件详解

**requirements.txt** — 生产环境依赖

```txt
# 核心依赖
requests>=2.28.0
pandas>=1.5.0
numpy>=1.23.0

# Web 框架
flask>=2.2.0

# 数据库
sqlalchemy>=2.0.0
psycopg2-binary>=2.9.0

# 工具库
python-dotenv>=1.0.0
pydantic>=2.0.0
```

**requirements-dev.txt** — 开发环境依赖

```txt
# 包含生产环境依赖
-r requirements.txt

# 测试框架
pytest>=7.0.0
pytest-cov>=4.0.0

# 代码质量
flake8>=6.0.0
black>=23.0.0
mypy>=1.0.0
```

**.gitignore** — Git 忽略配置

```gitignore
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]

# Distribution / packaging
build/
dist/
*.egg-info/

# Unit test / coverage reports
htmlcov/
.coverage
.pytest_cache/

# Environments
.env
.venv
venv/

# IDE
.idea/
.vscode/

# OS
.DS_Store
```

**.env.example** — 环境变量示例

```bash
# 数据库配置
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
REDIS_URL=redis://localhost:6379/0

# API 密钥
API_KEY=your-api-key-here
SECRET_KEY=your-secret-key-here

# 应用配置
DEBUG=False
LOG_LEVEL=INFO
PORT=8000
```

### 2.3. 项目配置文件

**pyproject.toml** — 现代项目配置（推荐）

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my-package"
version = "1.0.0"
description = "一个有用的 Python 包"
readme = "README.md"
requires-python = ">=3.8"
license = {text = "MIT"}
authors = [
    {name = "Your Name", email = "your.email@example.com"}
]
dependencies = [
    "requests>=2.28.0",
    "pandas>=1.5.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "black>=23.0.0",
    "flake8>=6.0.0",
]

[tool.black]
line-length = 88

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --cov=my_package"
```

> `setup.py` 是更传统的安装配置方式，现代项目统一用 `pyproject.toml` 即可。依赖与虚拟环境的现代管理（uv）见《虚拟环境与包管理》篇。

## 3. Web 应用项目结构

适用于 Flask、Django 等 Web 框架项目。

```
web_app/
├── app/                       # 应用主目录
│   ├── __init__.py            # 应用工厂
│   ├── main.py                # Flask/Django 应用实例
│   ├── config.py              # 配置管理
│   │
│   ├── models/                # 数据模型
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── product.py
│   │
│   ├── routes/                # 路由处理
│   │   ├── __init__.py
│   │   ├── auth.py            # 认证路由
│   │   ├── api.py             # API 路由
│   │   └── views.py           # 页面视图
│   │
│   ├── services/              # 业务逻辑层
│   │   ├── __init__.py
│   │   ├── user_service.py
│   │   └── payment_service.py
│   │
│   ├── schemas/               # 数据验证（Pydantic）
│   │   ├── __init__.py
│   │   └── user.py
│   │
│   ├── utils/                 # 工具函数
│   │   ├── __init__.py
│   │   ├── decorators.py
│   │   └── helpers.py
│   │
│   ├── templates/             # HTML 模板
│   ├── static/                # 静态资源
│   └── middleware/            # 中间件
│
├── migrations/                # 数据库迁移
├── tests/                     # 测试
├── scripts/                   # 运维脚本
├── logs/                      # 日志目录
│
├── .env
├── .gitignore
├── requirements.txt
├── gunicorn.conf.py           # Gunicorn 配置
├── Dockerfile                 # Docker 配置
├── docker-compose.yml
├── README.md
└── wsgi.py                    # WSGI 入口
```

### 3.1. Flask 应用工厂示例

```python
# app/__init__.py
"""Flask 应用工厂"""

from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from flask_login import LoginManager

db = SQLAlchemy()
migrate = Migrate()
login_manager = LoginManager()

def create_app(config_name='default'):
    """应用工厂函数"""
    app = Flask(__name__)

    # 加载配置
    from .config import config
    app.config.from_object(config[config_name])

    # 初始化扩展
    db.init_app(app)
    migrate.init_app(app, db)
    login_manager.init_app(app)

    # 注册蓝图
    from .routes.auth import auth_bp
    from .routes.api import api_bp
    from .routes.views import views_bp

    app.register_blueprint(auth_bp, url_prefix='/auth')
    app.register_blueprint(api_bp, url_prefix='/api')
    app.register_blueprint(views_bp)

    return app
```

## 4. Django 项目结构

Django 有自己约定的项目结构。

```
django_project/
├── manage.py                  # Django 管理脚本
│
├── django_project/            # 项目配置目录
│   ├── __init__.py
│   ├── settings.py            # 项目设置
│   ├── urls.py                # 主 URL 配置
│   ├── wsgi.py                # WSGI 入口
│   └── asgi.py                # ASGI 入口
│
├── apps/                      # 应用目录
│   ├── blog/                  # 博客应用
│   │   ├── __init__.py
│   │   ├── admin.py           # Admin 配置
│   │   ├── apps.py            # 应用配置
│   │   ├── models.py          # 数据模型
│   │   ├── views.py           # 视图函数
│   │   ├── urls.py            # URL 路由
│   │   ├── forms.py           # 表单类
│   │   ├── serializers.py     # DRF 序列化
│   │   ├── tests.py           # 测试
│   │   ├── templates/         # 模板
│   │   ├── static/            # 静态文件
│   │   └── migrations/        # 数据库迁移
│   │
│   └── accounts/              # 用户应用
│       └── ...
│
├── static/                    # 全局静态文件
├── media/                     # 用户上传文件
├── templates/                 # 全局模板
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## 5. 数据科学项目结构

```
data_science_project/
├── data/
│   ├── raw/                   # 原始数据（不修改）
│   ├── processed/             # 处理后的数据
│   └── external/              # 外部数据源
│
├── notebooks/                 # Jupyter Notebooks
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_model_training.ipynb
│
├── src/                       # 源代码
│   ├── __init__.py
│   ├── data_preprocessing.py  # 数据预处理
│   ├── feature_engineering.py # 特征工程
│   ├── model.py               # 模型定义
│   ├── training.py            # 训练逻辑
│   └── evaluation.py          # 评估指标
│
├── models/                    # 训练好的模型
│   ├── model_v1.pkl
│   └── model_v2.pkl
│
├── results/                   # 结果输出
│   ├── predictions.csv
│   └── metrics.json
│
├── configs/                   # 配置文件
│   ├── data_config.yaml
│   └── model_config.yaml
│
├── scripts/                   # 运行脚本
│   ├── train_model.sh
│   └── evaluate.sh
│
├── tests/                     # 测试
│   ├── test_preprocessing.py
│   └── test_model.py
│
├── requirements.txt
├── environment.yml            # Conda 环境
└── README.md
```

## 6. 包发布结构

如果要发布到 PyPI，需要更严格的组织。

```
my_package/
├── my_package/                # 包源码
│   ├── __init__.py
│   └── ...
│
├── tests/                     # 测试
│   └── ...
│
├── docs/                      # 文档
│   ├── source/
│   │   ├── conf.py
│   │   ├── index.rst
│   │   └── modules.rst
│   └── Makefile
│
├── .github/                   # GitHub 配置
│   └── workflows/
│       ├── ci.yml             # CI/CD
│       └── release.yml        # 发布流程
│
├── .gitignore
├── .editorconfig              # 编辑器配置
├── .pre-commit-config.yaml    # pre-commit 钩子
├── MANIFEST.in                # 打包文件清单
├── pyproject.toml             # 项目配置
├── setup.py                   # 安装脚本
├── tox.ini                    # 多环境测试
├── pytest.ini                 # pytest 配置
├── README.md
├── LICENSE
├── AUTHORS.rst                # 作者列表
├── CHANGELOG.md               # 变更日志
├── CONTRIBUTING.md            # 贡献指南
└── CODE_OF_CONDUCT.md         # 行为准则
```

## 7. 虚拟环境和依赖管理

### 7.1. 使用 venv（内置）

```bash
# 使用 venv（Python 3.3+ 内置）
python -m venv venv

# 激活虚拟环境
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

# 退出虚拟环境
deactivate
```

### 7.2. 使用 poetry

```bash
# 安装 poetry
pip install poetry

# 创建新项目
poetry new my-project

# 添加依赖
poetry add requests pandas
poetry add --group dev pytest black

# 安装所有依赖
poetry install

# 运行命令
poetry run python main.py
```

> `venv`、`poetry` 都是可用的方案；当前更推荐用 **uv** 统一管理 Python 版本、虚拟环境与依赖，详见《虚拟环境与包管理》篇。

## 8. 项目结构最佳实践

### 8.1. 通用原则

1. **清晰的层次结构**
    - 按功能模块组织
    - 避免过深的嵌套（建议不超过 3 层）
2. **命名一致性**
    - 全部使用小写字母和下划线
    - 避免使用空格和特殊字符
3. **分离关注点**
    - 代码、测试、文档分开
    - 源码、数据、配置分开
4. **便于扩展**
    - 预留扩展空间
    - 遵循开闭原则

### 8.2. 不同规模项目的选择

| 项目类型 | 推荐结构 | 特点 |
| :--- | :--- | :--- |
| **脚本/工具** | 简单结构 | 单个文件或少量模块 |
| **小型项目** | 标准包结构 | 清晰的模块划分 |
| **Web 应用** | Web 应用结构 | MVC/MTV 模式 |
| **数据科学** | DS 项目结构 | Notebook + 源码分离 |
| **开源包** | 包发布结构 | 完整的 CI/CD、文档 |

### 8.3. 常见反模式

```
❌ 糟糕的结构
project/
├── final_code.py
├── final_code_v2.py
├── final_code_v3_really_final.py
├── test.py
├── test2.py
├── utils_copy.py
├── 新建文件夹/
└── 未命名文件夹/

✅ 推荐的结构
project/
├── src/
│   ├── __init__.py
│   ├── main.py
│   └── utils.py
├── tests/
│   ├── __init__.py
│   └── test_main.py
├── docs/
├── requirements.txt
└── README.md
```

## 9. 实际案例

**案例 1：Requests 库结构**

```
requests/
├── requests/
│   ├── __init__.py
│   ├── api.py
│   ├── sessions.py
│   ├── models.py
│   ├── adapters.py
│   └── utils.py
├── tests/
├── docs/
└── setup.py
```

**案例 2：Flask 结构**

```
flask/
├── src/flask/
│   ├── __init__.py
│   ├── app.py
│   ├── blueprints.py
│   ├── config.py
│   └── templating.py
├── tests/
├── examples/
├── docs/
└── setup.py
```

## 10. 小结

**选择合适的结构：**

- 根据项目规模和类型选择
- 不要过度设计小项目
- 也不要让大项目过于简单

**关键要素：**

1. 清晰的模块划分
2. 测试和源码分离
3. 完善的文档
4. 明确的依赖管理
5. 统一的命名规范

**记住：** 最好的结构是适合你的团队和项目的结构。
