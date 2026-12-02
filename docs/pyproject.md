`pyproject.toml` 中的顶层名称（Top-level Tables），是指使用 `[xxx]` 定义的一级配置表。

例如：

```
[project]
name = "fastapi-demo"

[build-system]
requires = ["hatchling"]

[dependency-groups]
dev = ["ruff", "pytest"]

[tool.ruff]
line-length = 100
```

这里的 `project`、`build-system`、`dependency-groups`、`tool` 就是顶层名称。

需要注意：**并不是所有顶层名称都是 Python 官方标准，也不是所有名称都可以随意自定义。** 有些由 Python 标准规范定义，有些由具体工具定义。

## **一、Python 官方标准定义的顶层配置**

主要依据 PEP 518、PEP 621、PEP 735 等规范。

| 顶层名称                          | 是否固定 | 主要作用               |
| --------------------------------- | -------- | ---------------------- |
| `[build-system]`                  | 固定     | 定义项目构建系统       |
| `[project]`                       | 固定     | 定义项目元数据和依赖   |
| `[dependency-groups]`             | 固定     | 定义开发、测试等依赖组 |
| `[tool]`                          | 固定     | 存放第三方工具的配置   |
| `[project.optional-dependencies]` | 固定子表 | 定义可选功能依赖       |
| `[project.scripts]`               | 固定子表 | 定义命令行入口         |
| `[project.gui-scripts]`           | 固定子表 | 定义 GUI 程序入口      |
| `[project.entry-points]`          | 固定子表 | 定义插件和扩展入口     |
| `[project.urls]`                  | 固定子表 | 定义项目相关链接       |

下面逐个解释。

### **1.&#x20;**`[build-system]`**：构建系统**

定义如何将 Python 项目构建成可分发的安装包，例如 Wheel（`.whl`）。

```
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

- `requires`：构建项目需要的依赖。
- `build-backend`：指定实际执行构建工作的后端。

常见构建后端：

| 名称        | 说明                     |
| ----------- | ------------------------ |
| hatchling   | 轻量、现代化的构建工具   |
| setuptools  | 传统且成熟的构建工具     |
| flit_core   | 轻量级 Python 包构建工具 |
| pdm-backend | PDM 生态的构建后端       |

### **2.&#x20;**`[project]`**：项目元数据**

定义 Python 项目的基本信息、生产依赖和发布信息。

```
[project]
name = "fastapi-demo"
version = "0.1.0"
description = "FastAPI backend"
requires-python = ">=3.12"

dependencies = [
    "fastapi",
    "sqlalchemy",
]
```

常用配置：

| 属性            | 说明            |
| --------------- | --------------- |
| name            | 项目名称        |
| version         | 项目版本        |
| description     | 项目描述        |
| readme          | README 文件     |
| requires-python | Python 版本要求 |
| license         | 项目许可证      |
| authors         | 作者            |
| maintainers     | 维护者          |
| keywords        | 项目关键词      |
| classifiers     | PyPI 分类信息   |
| dependencies    | 生产环境依赖    |

`[project]` 还有一些常用子表：

**可选依赖**

```
[project.optional-dependencies]
postgres = ["asyncpg"]
redis = ["redis"]
```

安装时可以指定：

```
pip install "fastapi-demo[postgres]"
```

**命令行入口**

```
[project.scripts]
my-cli = "app.cli:main"
```

安装项目后，可以直接执行：

```
my-cli
```

**项目链接**

```
[project.urls]
Homepage = "https://example.com"
Repository = "https://github.com/example/demo"
Documentation = "https://docs.example.com"
```

### **3.&#x20;**`[dependency-groups]`**：依赖分组**

定义项目内部使用的依赖组。

```
[dependency-groups]
dev = [
    "ruff",
    "pytest",
]

test = [
    "pytest-asyncio",
]

docs = [
    "mkdocs",
]
```

主要用于：

- dev：开发工具。
- test：测试工具。
- docs：文档工具。
- lint：代码检查工具。

分组名称可以自己定义。

### **4.&#x20;**`[tool]`**：第三方工具配置**

这个非常重要。

`tool` 是 Python 官方预留的第三方工具配置命名空间。

例如：

```
[tool.ruff]
line-length = 100

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.hatch.build.targets.wheel]
packages = ["app"]
```

这里的 `ruff`、`pytest`、`hatch` 都是工具自己的配置命名空间。

常见工具：

| 配置名称        | 对应工具    | 用途               |
| --------------- | ----------- | ------------------ |
| `tool.ruff`     | Ruff        | Lint 和代码格式化  |
| `tool.pytest`   | Pytest      | 自动化测试         |
| `tool.mypy`     | Mypy        | 静态类型检查       |
| `tool.black`    | Black       | 代码格式化         |
| `tool.hatch`    | Hatch       | 项目构建和管理     |
| `tool.uv`       | uv          | 依赖管理和运行配置 |
| `tool.coverage` | Coverage.py | 测试覆盖率         |

例如 uv 自己也有一套配置：

```
[tool.uv]
index-url = "https://pypi.org/simple"
```

这表示配置 uv 使用的 Python 包索引地址。

## **二、其他常见的工具专属配置**

除了 Python 官方标准定义的顶层表，还有一些工具会在 `pyproject.toml` 中扩展配置。

例如：

**uv 工作区配置**

```
[tool.uv.workspace]
members = [
    "packages/*",
]
```

用于管理 Monorepo（多项目仓库）。

**Mypy 配置**

```
[tool.mypy]
python_version = "3.12"
strict = true
```

用于静态类型检查。

**Coverage 配置**

```
[tool.coverage.run]
branch = true
source = ["app"]
```

用于统计测试代码覆盖率。

这些都不是 Python 官方统一规定的配置，而是对应工具自己定义的。

## **三、完整的层级关系**

这里需要特别区分顶层表和子表。

## **pyproject.toml 配置结构**

官方标准

**build-system**

构建系统配置

官方标准

**project**

- 基本元数据
- dependencies
- optional-dependencies
- scripts
- gui-scripts
- entry-points
- urls

官方标准

**dependency-groups**

- dev
- test
- docs
- lint

官方标准命名空间

**tool**

- ruff
- pytest
- mypy
- hatch
- uv
- coverage

## **四、针对你的 FastAPI 项目，我建议这样组织**

```
# 1. 项目基本信息和生产依赖
[project]
name = "fastapi-demo"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi[standard]",
    "sqlalchemy[asyncio]",
    "alembic",
    "asyncpg",
    "pydantic-settings",
]

# 2. 开发依赖
[dependency-groups]
dev = [
    "ruff",
    "pytest",
    "pytest-asyncio",
    "httpx",
    "mypy",
]

# 3. 构建配置
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

# 4. 项目打包配置
[tool.hatch.build.targets.wheel]
packages = ["app"]

# 5. uv 配置
[tool.uv]
package = true

# 6. Ruff 配置
[tool.ruff]
line-length = 100
target-version = "py312"

# 7. Pytest 配置
[tool.pytest.ini_options]
testpaths = ["tests"]

# 8. Mypy 配置
[tool.mypy]
python_version = "3.12"
```

## **五、记住一个核心知识点**

Python 官方标准定义的顶层表主要就是：

1. `[build-system]`：怎么构建项目。
2. `[project]`：项目是什么，需要什么依赖。
3. `[dependency-groups]`：项目内部需要哪些分组依赖。
4. `[tool]`：第三方工具如何配置。

其中，`[tool]` 是一个扩展命名空间，里面可以有 Ruff、Pytest、uv 等大量工具的配置。

官方规范可以参考：

- [PyPA：pyproject.toml Specification](https://packaging.python.org/en/latest/specifications/pyproject-toml/?utm_source=chatgpt.com)
- [PEP 621：项目元数据](https://peps.python.org/pep-0621/?utm_source=chatgpt.com)
- [PEP 735：依赖分组](https://peps.python.org/pep-0735/?utm_source=chatgpt.com)
- [PEP 518：构建系统配置](https://peps.python.org/pep-0518/?utm_source=chatgpt.com)

**特别提醒：** `optional-dependencies`、`scripts` 等是 `[project]` 的子表，不是独立的顶层表。理解这个层级关系，后面学习 Python 打包、uv 和其他开发工具时就不会混淆了。
