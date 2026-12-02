考虑到你目前使用 FastAPI + SQLAlchemy + Alembic + PostgreSQL + Pydantic 开发 Web API 项目，我建议使用 pyproject.toml 统一管理项目元数据、依赖、开发工具和代码规范。

这里推荐使用 Hatchling + uv 的组合：

- pyproject.toml：统一管理项目配置。
- uv：负责 Python 依赖管理、虚拟环境和项目运行。
- Hatchling：负责 Python 项目打包构建。
- Ruff：负责代码格式化和 Lint 检查。
- Pytest：负责单元测试。
  下面给你一份可以直接用于实际项目的配置。
  一、完整的 pyproject.toml
  假设你的项目名称为 fastapi-demo，Python 版本要求为 3.12 及以上。

[project]
name = "fastapi-demo"
version = "0.1.0"
description = "A FastAPI backend application"
readme = "README.md"
requires-python = ">=3.12"
license = { text = "MIT" }

authors = [
{ name = "Developer" }
]

dependencies = [
"fastapi[standard]>=0.135.0",
"pydantic>=2.12.0",
"pydantic-settings>=2.12.0",
"sqlalchemy[asyncio]>=2.0.0",
"alembic>=1.16.0",
"asyncpg>=0.30.0",
"psycopg[binary]>=3.2.0",
"python-dotenv>=1.1.0",
]

[dependency-groups]
dev = [
"ruff>=0.14.0",
"pytest>=8.0.0",
"pytest-asyncio>=1.0.0",
"httpx>=0.28.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["app"]

[tool.ruff]
line-length = 100
target-version = "py312"
src = ["app", "tests"]

[tool.ruff.lint]
select = [
"E", # pycodestyle errors
"F", # Pyflakes
"I", # isort
"UP", # pyupgrade
"B", # flake8-bugbear
]
ignore = []

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "auto"

[tool.pytest.ini_options]
testpaths = ["tests"]
python*files = ["test*_.py"]
python_classes = ["Test_"]
python*functions = ["test*\*"]
asyncio_mode = "auto"

说明：上面的版本约束是示例性的最低版本约束，不代表这些版本一定是你环境中最新的版本。实际项目建议使用 uv.lock 锁定经过验证的具体依赖版本。
二、逐个讲解配置

1. [project]：项目基本信息
   这是 Python 官方定义的项目元数据配置区域，遵循 PEP 621 标准。
   [project]
   name = "fastapi-demo"
   version = "0.1.0"
   description = "A FastAPI backend application"
   readme = "README.md"
   requires-python = ">=3.12"
   license = { text = "MIT" }

各配置含义：
配置 作用
name 项目名称，也是 Python 包的名称
version 项目版本号
description 项目描述
readme 项目说明文档
requires-python 要求的 Python 版本
license 项目许可证

例如：
requires-python = ">=3.12"

表示这个项目只能在 Python 3.12 及以上版本运行。

这里有个重要概念：

pyproject.toml 是项目配置文件，并不是只能用于管理依赖。它还可以管理构建系统、代码检查工具、测试工具等。2. dependencies：生产环境依赖
dependencies = [
"fastapi[standard]>=0.135.0",
"pydantic>=2.12.0",
"pydantic-settings>=2.12.0",
"sqlalchemy[asyncio]>=2.0.0",
"alembic>=1.16.0",
"asyncpg>=0.30.0",
"psycopg[binary]>=3.2.0",
"python-dotenv>=1.1.0",
]

这里定义的是项目运行所必须的依赖。

逐个解释：
包 用途
fastapi Web API 框架
pydantic 数据模型、参数校验和序列化
pydantic-settings 环境变量和配置管理
sqlalchemy Python ORM 和 SQL Toolkit
alembic 数据库迁移工具
asyncpg PostgreSQL 异步驱动
psycopg PostgreSQL 同步驱动
python-dotenv 读取 .env 配置文件

什么是 [standard] 和 [asyncio]？
例如：
"fastapi[standard]>=0.135.0"

这里的 [standard] 叫作 Extra Dependencies（可选依赖）。

它表示安装 FastAPI 时，同时安装官方定义的一组额外依赖。

同样：
"sqlalchemy[asyncio]>=2.0.0"

表示安装 SQLAlchemy 时，同时安装其 asyncio 相关可选依赖。

注意：asyncpg 和 psycopg 是两个不同的 PostgreSQL 驱动。

- asyncpg：主要用于 SQLAlchemy 异步连接。
- psycopg：可以用于同步连接，也支持异步连接。
  如果你的项目完全使用异步 SQLAlchemy，可以暂时不安装 psycopg[binary]。

3. dependency-groups：开发环境依赖
   [dependency-groups]
   dev = [
   "ruff>=0.14.0",
   "pytest>=8.0.0",
   "pytest-asyncio>=1.0.0",
   "httpx>=0.28.0",
   ]

这是 Python 标准化的依赖分组机制（PEP 735）。

它的主要作用是区分生产环境和开发环境的依赖。

例如：
依赖 生产环境 开发环境
FastAPI 需要 需要
SQLAlchemy 需要 需要
Alembic 需要 需要
Ruff 不需要 需要
Pytest 不需要 需要
HTTPX 视业务需要 测试需要

为什么要区分？

因为部署到 ACK 的 Docker 镜像中，通常不需要安装 Ruff、Pytest 这些开发工具。

使用 uv 安装：

# 安装生产依赖

uv sync --no-dev

# 安装生产依赖 + 开发依赖

uv sync --dev

这里 dev 是依赖组的名称。

如果未来有需要，也可以继续增加其他组，例如：
[dependency-groups]
dev = [
"ruff",
"pytest",
]

docs = [
"mkdocs",
]

test = [
"pytest",
"pytest-asyncio",
]

注意：这里的 docs 和 test 都是独立依赖组，安装时需要明确指定。4. build-system：项目构建配置
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

这个配置主要用于 Python 项目的构建和打包。

这里有两个概念：

requires
requires = ["hatchling"]

表示构建项目需要安装 Hatchling。

build-backend
build-backend = "hatchling.build"

表示使用 Hatchling 作为构建后端。

Python 常见的构建工具：
构建工具 特点
Hatchling 轻量、配置简单
Setuptools 传统、生态成熟
Flit 简洁，适合 Python 包
PDM-backend 与 PDM 生态配合

这里选择 Hatchling。

需要特别注意：

uv 和 Hatchling 是两个不同的东西。

- uv：管理依赖、虚拟环境、运行项目。
- Hatchling：负责构建 Python 包。

5. tool.hatch：指定打包目录
   [tool.hatch.build.targets.wheel]
   packages = ["app"]

假设你的目录结构是：
fastapi-demo/
├── pyproject.toml
├── README.md
├── app/
│ ├── **init**.py
│ ├── main.py
│ ├── api/
│ ├── models/
│ ├── schemas/
│ └── services/
└── tests/

这里：
packages = ["app"]

表示构建 Wheel 安装包时，将 app 作为需要打包的 Python 包。

如果你不打算将项目构建为 Python 安装包，这个配置可以暂时不使用，但保留它有利于后续部署和构建。6. tool.ruff：代码检查与格式化
Ruff 是目前 Python 生态中非常值得使用的代码检查和格式化工具。

它可以替代很多传统工具：

- Flake8
- isort
- pyupgrade
- 部分 pylint 检查
- Black（代码格式化）
  基础配置
  [tool.ruff]
  line-length = 100
  target-version = "py312"
  src = ["app", "tests"]

配置 作用
line-length 每行代码最大长度
target-version 目标 Python 版本
src 项目源码目录

lint 配置
[tool.ruff.lint]
select = [
"E",
"F",
"I",
"UP",
"B",
]
ignore = []

这里的 select 表示启用哪些规则。
规则 含义
E pycodestyle 错误检查
F Pyflakes 错误检查
I import 导入排序
UP Python 语法升级建议
B Bugbear 潜在错误检查

例如：

原始代码：
import osimport jsonimport sys

Ruff 可以自动帮你整理 import 顺序。

执行：
uv run ruff check . --fix

format 配置
[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "auto"

配置 作用
quote-style 使用双引号
indent-style 使用空格缩进
line-ending 自动识别换行符

执行格式化：
uv run ruff format .

7. tool.pytest：测试配置
   [tool.pytest.ini_options]
   testpaths = ["tests"]
   python*files = ["test*_.py"]
   python_classes = ["Test_"]
   python*functions = ["test*\*"]
   asyncio_mode = "auto"

这些配置用于 Pytest。
配置 作用
testpaths 测试文件目录
python_files 测试文件命名规则
python_classes 测试类命名规则
python_functions 测试函数命名规则
asyncio_mode pytest-asyncio 异步测试模式

例如：
tests/
├── test_user.py
├── test_order.py
└── test_auth.py

运行：
uv run pytest

三、如何使用 uv 管理这个项目？
你之前提到过使用 uv，这里推荐继续使用 uv，而不是混合使用 pip 和 uv 管理同一个项目的依赖。

1. 安装 uv

macOS：
brew install uv

2. 初始化项目
   mkdir fastapi-demo
   cd fastapi-demo

uv init --bare

3. 将上面的配置写入 pyproject.toml

4. 安装依赖

# 安装全部依赖，包括开发依赖

uv sync --dev

执行后会自动：

1. 创建 .venv 虚拟环境。
2. 安装生产环境依赖。
3. 安装开发环境依赖。
4. 生成 uv.lock 锁文件。
5. 添加新的依赖

# 添加生产依赖

uv add redis

# 添加开发依赖

uv add --dev ruff

# 删除依赖

uv remove redis

6. 运行项目
   uv run uvicorn app.main:app --reload

四、pyproject.toml、uv.lock 和 requirements.txt 有什么区别？
这三个文件经常容易混淆。
文件 作用 是否需要提交 Git
pyproject.toml 项目元数据、依赖声明、工具配置 是
uv.lock 锁定完整依赖版本及解析结果 是
requirements.txt pip 使用的依赖安装清单 视项目需要

举个例子：

在 pyproject.toml 中：
dependencies = [
"fastapi>=0.100.0"
]

表示允许安装 FastAPI 0.100.0 及以上版本。

但是不同时间安装，可能获得不同版本。

而 uv.lock 会记录实际解析出的具体版本和依赖信息。

因此：

- pyproject.toml 描述你希望使用什么依赖。
- uv.lock 描述实际解析并锁定了什么依赖。
  对于团队协作和 CI/CD，建议将这两个文件都提交到 Git。

五、最终推荐的项目目录
结合你的 FastAPI + SQLAlchemy + Alembic + PostgreSQL 技术栈，我建议：
fastapi-demo/
│
├── pyproject.toml
├── uv.lock
├── README.md
├── .python-version
├── .env
├── .env.example
├── .gitignore
│
├── alembic.ini
├── migrations/
│ ├── env.py
│ └── versions/
│
├── app/
│ ├── **init**.py
│ ├── main.py
│ │
│ ├── core/
│ │ ├── config.py
│ │ ├── database.py
│ │ └── exceptions.py
│ │
│ ├── api/
│ │ └── v1/
│ │ ├── user.py
│ │ └── order.py
│ │
│ ├── schemas/
│ │ ├── user.py
│ │ └── order.py
│ │
│ ├── models/
│ │ ├── user.py
│ │ └── order.py
│ │
│ ├── services/
│ │ ├── user.py
│ │ └── order.py
│ │
│ └── repositories/
│ ├── user.py
│ └── order.py
│
└── tests/
├── conftest.py
├── test_user.py
└── test_order.py

六、部署到阿里云 ACK 时怎么处理？
你后续使用 Docker + Helm 部署 FastAPI 到 ACK，可以这样处理。

Dockerfile：
FROM python:3.12-slim

WORKDIR /app

# 安装 uv

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# 复制依赖配置

COPY pyproject.toml uv.lock ./

# 安装生产依赖

RUN uv sync --frozen --no-dev --no-install-project

# 复制应用代码

COPY app ./app
COPY migrations ./migrations
COPY alembic.ini ./

# 使用虚拟环境中的 Python

ENV PATH="/app/.venv/bin:$PATH"
ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

这里有两个关键参数：

- --frozen：严格按照 uv.lock 安装，不重新修改锁文件。
- --no-dev：不安装开发依赖。
  --no-install-project 表示暂时不安装当前项目本身，只安装依赖。这个例子通过 COPY app ./app 直接运行源码，因此不需要安装项目包。

如果你后续使用 Hatchling 构建 Wheel 并安装项目，则可以去掉 --no-install-project，但要确保在安装项目之前已经将源码复制到镜像中。

另外，生产环境建议将 uv:latest 和 Python 基础镜像固定到经过验证的版本或镜像 digest，避免构建结果随时间变化。

最后给你一个建议：

对于你这个 FastAPI 项目，我推荐采用：

- Python 3.12+
- uv：依赖管理
- FastAPI：Web 框架
- Pydantic V2：数据校验
- SQLAlchemy 2.0 Async：ORM
- Alembic：数据库迁移
- PostgreSQL + asyncpg：数据库
- Ruff：代码检查和格式化
- Pytest：自动化测试
  这套组合比较精简，适合从项目开发一直延伸到 Docker 镜像构建和 ACK 生产部署。
