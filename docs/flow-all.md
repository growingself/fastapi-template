在 FastAPI 中实现统一接口返回结构，我建议采用：

**统一响应模型 + 全局异常处理器（Exception Handler）+ 中间件（Middleware）**。

不过这里有一个非常重要的设计原则：

> 不建议直接在 Middleware 中统一包装所有响应。推荐使用 Pydantic 定义统一响应结构，正常响应由统一响应函数处理，异常响应由全局异常处理器处理。

原因是 FastAPI 的 Middleware 处理的是 HTTP 请求和响应，而不是业务数据。直接在 Middleware 中拦截并修改 JSON 响应，会涉及响应体读取、流式响应、文件下载等问题。

下面以 FastAPI + Pydantic + SQLAlchemy 为例，设计一套可以用于实际项目的结构。

# **1. 先定义统一响应结构**

假设我们希望所有 API 都返回下面的格式。

**正常响应：**

```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "username": "admin"
    }
}
```

**异常响应：**

```
{
    "code": 40001,
    "message": "用户名或密码错误",
    "data": null
}
```

**参数校验异常：**

```
{
    "code": 42200,
    "message": "请求参数校验失败",
    "data": [
        {
            "field": "username",
            "message": "Field required"
        }
    ]
}
```

统一结构：

| 字段    | 类型 | 说明       |
| ------- | ---- | ---------- |
| code    | int  | 业务状态码 |
| message | str  | 提示信息   |
| data    | Any  | 业务数据   |

注意：这里的 `code` 是业务状态码，HTTP Status Code 仍然应该正确使用，例如 200、400、401、404、500。

# **2. 定义统一响应模型**

创建 `app/schemas/response.py`：

```
from typing import Generic, TypeVarfrom pydantic import BaseModelT = TypeVar("T")class ApiResponse(BaseModel, Generic[T]):    code: int = 0    message: str = "success"    data: T | None = None
```

这里使用了 Pydantic Generic 泛型。

这样不同接口可以有不同的 `data` 类型，但外层响应结构保持一致。

例如：

```
class User(BaseModel):    id: int    username: str
```

接口可以声明：

```
ApiResponse[User]
```

返回的结构就是：

```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "username": "admin"
    }
}
```

# **3. 定义统一响应工具函数**

创建 `app/core/response.py`：

```
from typing import Anyfrom fastapi.responses import JSONResponsefrom app.schemas.response import ApiResponsedef success(    data: Any = None,    message: str = "success",) -> dict:    return ApiResponse(        code=0,        message=message,        data=data,    ).model_dump(mode="json")def failure(    code: int,    message: str,    data: Any = None,) -> dict:    return ApiResponse(        code=code,        message=message,        data=data,    ).model_dump(mode="json")
```

这里的两个函数分别负责：

- `success()`：生成正常响应。
- `failure()`：生成异常响应。

实际上，异常响应最好由全局异常处理器统一生成，而不是让每个接口自己调用 `failure()`。

# **4. 定义自己的业务异常**

这是整个设计中最重要的部分之一。

创建 `app/core/exceptions.py`：

```
from typing import Anyclass AppException(Exception):    def __init__(        self,        code: int,        message: str,        status_code: int = 400,        data: Any = None,    ):        self.code = code        self.message = message        self.status_code = status_code        self.data = data        super().__init__(message)class AuthenticationException(AppException):    def __init__(self, message: str = "认证失败"):        super().__init__(            code=40100,            message=message,            status_code=401,        )class PermissionException(AppException):    def __init__(self, message: str = "没有访问权限"):        super().__init__(            code=40300,            message=message,
```

以后在任何 Service、Repository 或 API 中，都可以直接抛出这些异常。

例如：

```
raise NotFoundException("用户不存在")
```

或者：

```
raise BusinessException(    code=40001,    message="用户名或密码错误",)
```

不需要每个接口都写异常处理逻辑。

# **5. 注册 FastAPI 全局异常处理器**

这是实现异常统一响应的关键。

创建 `app/core/exception_handlers.py`：

```
import loggingfrom fastapi import FastAPI, Requestfrom fastapi.exceptions import RequestValidationErrorfrom fastapi.responses import JSONResponsefrom starlette.exceptions import HTTPException as StarletteHTTPExceptionfrom app.core.exceptions import AppExceptionfrom app.schemas.response import ApiResponselogger = logging.getLogger(__name__)def register_exception_handlers(app: FastAPI):    # 1. 自定义业务异常    @app.exception_handler(AppException)    async def app_exception_handler(        request: Request,        exc: AppException,    ):        return JSONResponse(            status_code=exc.status_code,            content=ApiResponse(                code=exc.code,                message=exc.message,                data=exc.data,            ).model_dump(mode="json"),        )    # 2. 参数校验异常    @app.exception_handler(RequestValidationError)    async def validation_exception_handler(        request: Request,        exc: RequestValidationError,    ):
```

这里注册了四种异常处理器：

| 异常                     | 处理方式                       |
| ------------------------ | ------------------------------ |
| `AppException`           | 处理自定义业务异常             |
| `RequestValidationError` | 处理请求参数校验异常           |
| `StarletteHTTPException` | 处理 HTTP 404、401、403 等异常 |
| `Exception`              | 处理其他未预期异常             |

注意两个细节：

1. HTTP 异常处理器保留了 `exc.headers`，例如认证异常可能需要返回 `WWW-Authenticate`。
2. 未知异常只向客户端返回通用错误信息，具体堆栈通过日志记录，避免泄漏数据库连接信息、文件路径等内部细节。

# **6. 正常接口如何统一返回？**

创建 `app/api/users.py`：

```
from fastapi import APIRouterfrom app.core.exceptions import NotFoundExceptionfrom app.core.response import successrouter = APIRouter(prefix="/users", tags=["Users"])@router.get("/{user_id}")async def get_user(user_id: int):    if user_id != 1:        raise NotFoundException("用户不存在")    user = {        "id": 1,        "username": "admin",    }    return success(data=user)@router.get("/")async def get_users():    users = [        {"id": 1, "username": "admin"},        {"id": 2, "username": "tom"},    ]    return success(data=users)
```

这里你会发现：

- 正常情况：使用 `success()`。
- 业务异常：直接 `raise`。
- 参数异常：FastAPI 自动触发全局异常处理器。
- 未知异常：全局异常处理器兜底。

接口本身不需要写 try/except。

# **7. 那 Middleware 应该做什么？**

Middleware 仍然很有用，只是职责不应该是包装所有 JSON 响应。

我建议 Middleware 主要负责：

1. Request ID：为每个请求生成唯一 ID。
2. 请求耗时统计。
3. 请求日志。
4. 响应头设置。
5. Trace ID 传递。
6. 跨域等 HTTP 层面的处理。

例如创建 `app/middleware/request_context.py`：

```
import timeimport uuidimport loggingfrom starlette.middleware.base import BaseHTTPMiddlewarefrom starlette.requests import Requestlogger = logging.getLogger(__name__)class RequestContextMiddleware(BaseHTTPMiddleware):    async def dispatch(self, request: Request, call_next):        request_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())        request.state.request_id = request_id        start_time = time.perf_counter()        try:            response = await call_next(request)            duration = time.perf_counter() - start_time            response.headers["X-Request-ID"] = request_id            logger.info(                "%s %s status=%s duration=%.3f request_id=%s",                request.method,                request.url.path,                response.status_code,                duration,                request_id,            )
```

这里使用 `request.state.request_id`，后续在 API、Service 中也可以获取：

```
request_id = request.state.request_id
```

实际生产环境还需要验证传入的 `X-Request-ID`，避免接受过长或不合法的值。

# **8. 推荐的项目目录结构**

结合你之前使用的 FastAPI + SQLAlchemy + Alembic + PostgreSQL，我建议这样组织：

```
app/
├── main.py
│
├── api/
│   ├── __init__.py
│   ├── router.py
│   └── users.py
│
├── core/
│   ├── __init__.py
│   ├── config.py
│   ├── exceptions.py
│   ├── exception_handlers.py
│   └── response.py
│
├── schemas/
│   ├── __init__.py
│   ├── response.py
│   └── user.py
│
├── middleware/
│   ├── __init__.py
│   └── request_context.py
│
├── models/
├── repositories/
├── services/
└── db/
```

`main.py`：

```
from fastapi import FastAPIfrom app.api.router import routerfrom app.core.exception_handlers import register_exception_handlersfrom app.middleware.request_context import RequestContextMiddlewaredef create_app() -> FastAPI:    app = FastAPI(        title="My API",        version="1.0.0",    )    # Middleware    app.add_middleware(RequestContextMiddleware)    # Exception handlers    register_exception_handlers(app)    # API routers    app.include_router(router, prefix="/api")    return appapp = create_app()
```

# **9. 最终请求处理流程**

**HTTP Request**

**Request Middleware**

Request ID、日志、耗时

**FastAPI Router**

参数校验、业务逻辑

**正常响应**

success(data)

**异常响应**

raise Exception

**统一 JSON 响应结构**

```
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

## **10. 再补充两个生产环境设计建议**

**第一，HTTP 状态码和业务状态码不要混为一谈。**

例如：

| 场景       | HTTP Status | 业务 Code |
| ---------- | ----------- | --------- |
| 成功       | 200         | 0         |
| 参数错误   | 422         | 42200     |
| 未认证     | 401         | 40100     |
| 无权限     | 403         | 40300     |
| 资源不存在 | 404         | 40400     |
| 业务冲突   | 409         | 40900     |
| 服务器异常 | 500         | 50000     |

**第二，不要强制包装所有类型的 HTTP 响应。**

以下接口通常不应该包装成 `{code,message,data}`：

- 文件下载（`FileResponse`）
- 文件上传流
- SSE（Server-Sent Events）
- WebSocket
- 第三方 Webhook（如果协议要求固定响应格式）

这些接口应该保留各自的协议格式。

**我的最终建议：** 你的 FastAPI 项目不要设计一个负责修改所有 Response Body 的万能 Middleware。采用 `ApiResponse + AppException + 全局 Exception Handler + Request Middleware`，职责更清晰，也更容易维护和测试。

这样后续你增加 JWT 认证、RBAC 权限、SQLAlchemy 数据库异常、Redis 异常，都可以统一接入这套机制。
