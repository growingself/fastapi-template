在 FastAPI 中使用 ORM（例如 SQLAlchemy）查询数据库后，**不建议直接把 ORM Model 对象返回给前端，而是应该通过 Pydantic Schema 将 ORM 对象转换成 JSON 响应。**

这是 FastAPI 项目中非常重要的一种分层设计：

```
PostgreSQL
    │
    ▼
SQLAlchemy ORM
    │
    ▼
查询数据库，得到 ORM 对象
    │
    ▼
Pydantic Schema
    │
    ▼
FastAPI Response
    │
    ▼
JSON
    │
    ▼
Frontend
```

下面以 SQLAlchemy 2.x + FastAPI + Pydantic 2 为例，完整讲解。

# **1. 首先理解 ORM Model 和 Pydantic Schema 的区别**

假设数据库中有一张用户表：

```
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(255),
    password VARCHAR(255),
    created_at TIMESTAMP
);
```

使用 SQLAlchemy 定义 ORM Model：

`app/models/user.py`

```
from datetime import datetimefrom sqlalchemy import String, DateTimefrom sqlalchemy.orm import Mapped, mapped_columnfrom app.db.base import Baseclass User(Base):    __tablename__ = "users"    id: Mapped[int] = mapped_column(primary_key=True)    username: Mapped[str] = mapped_column(String(100))    email: Mapped[str] = mapped_column(String(255))    password: Mapped[str] = mapped_column(String(255))    created_at: Mapped[datetime] = mapped_column(DateTime)
```

当你通过 SQLAlchemy 查询：

```
user = await session.get(User, 1)
```

得到的不是普通 Python 字典，而是一个 SQLAlchemy ORM 对象：

```
User(    id=1,    username="admin",    email="admin@example.com",    password="encrypted_password",    created_at=...)
```

这里有一个问题：

数据库中的 `password` 字段通常不应该返回给前端。

所以我们需要另外定义一个专门用于 API 响应的数据结构。

# **2. 使用 Pydantic Schema 定义响应结构**

创建 `app/schemas/user.py`：

```
from datetime import datetimefrom pydantic import BaseModel, ConfigDictclass UserResponse(BaseModel):    model_config = ConfigDict(from_attributes=True)    id: int    username: str    email: str    created_at: datetime
```

这里最重要的是：

```
model_config = ConfigDict(from_attributes=True)
```

它告诉 Pydantic：

> 不仅可以从 Python 字典读取数据，也可以从 Python 对象的属性中读取数据。

例如：

```
user_schema = UserResponse.model_validate(user)
```

Pydantic 会自动读取 ORM 对象的属性：

```
{    "id": user.id,    "username": user.username,    "email": user.email,    "created_at": user.created_at,}
```

注意：`password` 没有定义在 `UserResponse` 中，因此不会出现在返回结果中。

# **3. FastAPI 接口如何返回 ORM 对象？**

这里有两种常见写法。

**方式一：使用 response_model（推荐）**

```
from fastapi import APIRouter, Depends, HTTPExceptionfrom sqlalchemy.ext.asyncio import AsyncSessionfrom app.db.session import get_dbfrom app.models.user import Userfrom app.schemas.user import UserResponserouter = APIRouter(prefix="/users", tags=["Users"])@router.get("/{user_id}", response_model=UserResponse)async def get_user(    user_id: int,    session: AsyncSession = Depends(get_db),):    user = await session.get(User, user_id)    if user is None:        raise HTTPException(            status_code=404,            detail="用户不存在",        )    return user
```

你会发现，这里直接返回了：

```
return user
```

没有手动进行 JSON 转换。

因为 FastAPI 会根据 `response_model=UserResponse` 自动完成：

1. 获取 SQLAlchemy ORM 对象。
2. 使用 Pydantic 读取对象属性。
3. 校验响应数据。
4. 序列化成 JSON。
5. 返回给前端。

最终 JSON：

```
{
    "id": 1,
    "username": "admin",
    "email": "admin@example.com",
    "created_at": "2026-12-03T00:00:00"
}
```

这也是我最推荐的方式。

# **4. 如果你使用统一响应结构怎么办？**

结合我们上一轮讨论的统一响应格式：

```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "username": "admin",
        "email": "admin@example.com"
    }
}
```

可以把 Pydantic 泛型响应模型与 ORM Schema 结合起来。

首先定义统一响应模型：

`app/schemas/response.py`

```
from typing import Generic, TypeVarfrom pydantic import BaseModelT = TypeVar("T")class ApiResponse(BaseModel, Generic[T]):    code: int = 0    message: str = "success"    data: T | None = None
```

然后定义用户 Schema：

`app/schemas/user.py`

```
from datetime import datetimefrom pydantic import BaseModel, ConfigDictclass UserResponse(BaseModel):    model_config = ConfigDict(from_attributes=True)    id: int    username: str    email: str    created_at: datetime
```

接口：

```
@router.get(    "/{user_id}",    response_model=ApiResponse[UserResponse],)async def get_user(    user_id: int,    session: AsyncSession = Depends(get_db),):    user = await session.get(User, user_id)    if user is None:        raise NotFoundException("用户不存在")    return ApiResponse(        code=0,        message="success",        data=user,    )
```

这里有一个关键点：

```
data=user
```

虽然 `user` 是 SQLAlchemy ORM 对象，但 `ApiResponse` 内部的 `UserResponse` 会通过 `from_attributes=True` 将它转换成 Pydantic 对象。

因此你不需要自己逐个字段转换。

# **5. 如果查询的是列表数据呢？**

例如查询所有用户：

```
from sqlalchemy import select@router.get(    "/",    response_model=ApiResponse[list[UserResponse]],)async def get_users(    session: AsyncSession = Depends(get_db),):    result = await session.execute(        select(User)    )    users = result.scalars().all()    return ApiResponse(        code=0,        message="success",        data=users,    )
```

最终响应：

```
{
    "code": 0,
    "message": "success",
    "data": [
        {
            "id": 1,
            "username": "admin",
            "email": "admin@example.com",
            "created_at": "2026-12-03T00:00:00"
        },
        {
            "id": 2,
            "username": "tom",
            "email": "tom@example.com",
            "created_at": "2026-12-03T00:00:00"
        }
    ]
}
```

注意：

- `result.scalars().all()`：取得 ORM 对象列表。
- `list[UserResponse]`：表示响应中的 `data` 是用户 Schema 列表。

# **6. 如果查询涉及 JOIN、多表关联呢？**

这在实际开发中非常常见。

例如：

- User 用户表
- Department 部门表

一个用户属于一个部门。

数据库 ORM：

```
class Department(Base):    __tablename__ = "departments"    id: Mapped[int] = mapped_column(primary_key=True)    name: Mapped[str]class User(Base):    __tablename__ = "users"    id: Mapped[int] = mapped_column(primary_key=True)    username: Mapped[str]    department_id: Mapped[int] = mapped_column(        ForeignKey("departments.id")    )    department: Mapped["Department"] = relationship()
```

定义响应 Schema：

```
class DepartmentResponse(BaseModel):    model_config = ConfigDict(from_attributes=True)    id: int    name: strclass UserResponse(BaseModel):    model_config = ConfigDict(from_attributes=True)    id: int    username: str    department: DepartmentResponse | None = None
```

查询：

```
from sqlalchemy import selectfrom sqlalchemy.orm import selectinloadstmt = (    select(User)    .options(selectinload(User.department))    .where(User.id == 1))result = await session.execute(stmt)user = result.scalar_one_or_none()
```

返回：

```
return ApiResponse(    data=user,)
```

最终 JSON：

```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "username": "admin",
        "department": {
            "id": 10,
            "name": "研发部"
        }
    }
}
```

这里特别提醒：如果使用 AsyncSession，尽量通过 `selectinload()`、`joinedload()` 等方式提前加载需要的关联数据。不要让 Pydantic 在序列化时触发隐式数据库查询，否则可能出现 `MissingGreenlet` 等异步 ORM 问题。

# **7. 推荐的项目目录结构**

结合你之前使用的 FastAPI + SQLAlchemy + Alembic + PostgreSQL 项目，我建议：

```
app/
├── main.py
│
├── api/
│   └── v1/
│       ├── router.py
│       └── users.py
│
├── models/
│   ├── user.py
│   └── department.py
│
├── schemas/
│   ├── response.py
│   ├── user.py
│   └── department.py
│
├── services/
│   └── user.py
│
├── repositories/
│   └── user.py
│
├── db/
│   ├── base.py
│   └── session.py
│
└── core/
    ├── exceptions.py
    └── config.py
```

各层职责：

| 层           | 职责                        |
| ------------ | --------------------------- |
| Model        | 定义数据库表结构            |
| Schema       | 定义 API 输入、输出数据结构 |
| Repository   | 负责 SQLAlchemy 数据库查询  |
| Service      | 处理业务逻辑                |
| API / Router | 接收 HTTP 请求，返回响应    |
| Response     | 统一 API 响应格式           |

## **8. 最后总结：到底应该怎么选？**

| 场景                      | 推荐方式                                    |
| ------------------------- | ------------------------------------------- |
| 查询单条 ORM 数据         | 直接 `return user`                          |
| 查询 ORM 列表             | 直接 `return users`                         |
| ORM 对象转 JSON           | Pydantic `from_attributes=True`             |
| 隐藏数据库敏感字段        | 单独定义 Response Schema                    |
| 多表关联                  | 嵌套 Schema + 预加载关系                    |
| 统一响应格式              | `ApiResponse[T]`                            |
| 数据库字段与 API 字段不同 | 使用 Pydantic `validation_alias` 或显式转换 |

**我最推荐你记住这一种写法：**

```
@router.get(    "/{user_id}",    response_model=ApiResponse[UserResponse],)async def get_user(    user_id: int,    session: AsyncSession = Depends(get_db),):    user = await session.get(User, user_id)    if not user:        raise NotFoundException("用户不存在")    return ApiResponse(data=user)
```

它把 ORM 查询、Pydantic 数据转换、统一响应结构结合在一起，代码简洁，而且 FastAPI 可以自动生成准确的 OpenAPI / Swagger 响应文档。

**还有一个值得进一步设计的问题：** 你的项目如果有几十张数据库表，我建议统一采用 `Create / Update / Response` 三类 Schema，而不是每张表只定义一个 Schema。这样可以避免创建用户时允许传入 `id`、查询用户时意外返回 `password` 等问题。
