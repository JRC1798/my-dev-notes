# MCP 概念与 Python 实战：从最小 Demo 到 LLM 工具调用

> 目标：用最少代码跑通 MCP Server / Client，并接入 LLM 实现工具调用。
> 范围：Python、MCP Python SDK v2（`pip install mcp` 默认安装 2.x）、Streamable HTTP 传输。

---

## 1. MCP 是什么

**Model Context Protocol（MCP，模型上下文协议）** 是 Anthropic 于 2024 年 11 月发布的开放标准，用于标准化大语言模型应用与外部数据源、工具、服务之间的连接方式。可以理解为“AI 应用的 USB-C”：一次构建 MCP Server，可在所有支持 MCP 的 Host 中复用。

### 1.1 三个核心组件

| 组件 | 角色 | 说明 |
|---|---|---|
| **MCP Host** | 宿主应用 | 运行模型并管理连接的应用程序，如 Claude Code、Claude Desktop、VS Code、Cursor、自研 Agent 应用 |
| **MCP Client** | 客户端组件 | Host 内部的连接器，与一个 Server 维护连接，负责协议协商、工具发现、请求转发 |
| **MCP Server** | 服务端 | 暴露工具、资源、提示模板的独立进程或远程服务 |

### 1.2 Server 暴露的三大原语

| 原语 | 用途 | 示例 |
|---|---|---|
| **Tools** | 可调用函数，模型可主动触发 | `query_database`、`create_issue` |
| **Resources** | 只读上下文数据 | 文件内容、数据库记录、API 响应 |
| **Prompts** | 预定义提示模板 | 代码审查模板、周报生成模板 |

### 1.3 通信与传输

MCP 使用 **JSON-RPC 2.0**。官方标准传输有两种：

| 传输 | 适用场景 |
|---|---|
| **stdio** | 本地进程，Host 将 Server 作为子进程启动 |
| **Streamable HTTP** | 远程 Server，Server 作为独立 HTTP 服务运行 |

> 本文只使用 `streamable-http`。SSE 是已被 Streamable HTTP 取代的旧传输，新项目不要使用。

### 1.4 MCP 与 LangChain 的关系

MCP 是**工具层标准**，LangChain/LangGraph 是**编排框架**。`MCPAdapter` 把 MCP 工具适配为 LangChain 工具，交给 Agent 使用。多步工具调用由 Agent 编排，MCP 负责提供工具接口。

---

## 2. 环境准备

```bash
pip install mcp
# LLM 集成（可选）
pip install "langchain[mcp]" langchain-openai python-dotenv
```

验证：

```bash
python -c "from mcp.server import MCPServer; from mcp import Client; print('SDK v2 ok')"
```

---

## 3. 最小 MCP Server

`server.py`：

```python
from mcp.server import MCPServer
from datetime import datetime

mcp = MCPServer("DemoServer")

@mcp.tool()
def get_current_time() -> str:
    """返回当前时间的 ISO 格式字符串"""
    return datetime.now().isoformat()

if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=8000)
```

启动：

```bash
python server.py
```

MCP 端点：

```text
http://127.0.0.1:8000/mcp
```

> `MCPServer("DemoServer")` 只描述“服务器是什么”（名称、版本、指令）。`host`、`port`、`stateless_http`、`json_response` 等传输参数全部写在 `run()` 上。

---

## 4. 最小 MCP Client

`client.py`：

```python
import anyio
from mcp import Client

async def main() -> None:
    async with Client("http://127.0.0.1:8000/mcp") as client:
        tools = await client.list_tools()
        for tool in tools.tools:
            print(f"- {tool.name}: {tool.description}")

        result = await client.call_tool("get_current_time", {})
        print("当前时间:", result.content[0].text)

if __name__ == "__main__":
    anyio.run(main)
```

> `Client(url)` 只是选择传输方式，进入 `async with` 时才连接并协商协议，不需要手动 `initialize()`。

---

## 5. 自定义 HTTP 客户端（认证、超时、代理）

```python
import anyio
import httpx2
from mcp import Client
from mcp.client.streamable_http import streamable_http_client

async def main() -> None:
    async with httpx2.AsyncClient(
        headers={"Authorization": "Bearer your-token"},
        timeout=httpx2.Timeout(30.0, read=300.0),
    ) as http_client:
        transport = streamable_http_client(
            "http://127.0.0.1:8000/mcp",
            http_client=http_client,
        )
        async with Client(transport) as client:
            result = await client.list_tools()
            print([tool.name for tool in result.tools])

if __name__ == "__main__":
    anyio.run(main)
```

> 自己构建 `httpx2.AsyncClient` 时保留 `timeout=`，否则会回落到 httpx2 的 5 秒默认值，长耗时工具会超时。

---

## 6. 开发调试：MCP Inspector

```bash
mcp dev server.py
```

打开：

```text
http://127.0.0.1:6274
```

---

## 7. 多工具

### 7.1 Server

`server.py`：

```python
from mcp.server import MCPServer
from datetime import datetime

mcp = MCPServer("ToolServer")

@mcp.tool(name="get_current_time", description="获取当前时间的 ISO 格式字符串")
def get_current_time() -> str:
    return datetime.now().isoformat()

@mcp.tool(name="add_numbers", description="计算两个数字的和")
def add_numbers(a: float, b: float) -> float:
    return a + b

if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=8000)
```

### 7.2 Client 调用

`client_list.py`：

```python
import anyio
from mcp import Client

async def main() -> None:
    async with Client("http://127.0.0.1:8000/mcp") as client:
        tools_result = await client.list_tools()
        for tool in tools_result.tools:
            print(f"- {tool.name}: {tool.description}")

        result = await client.call_tool("add_numbers", {"a": 1, "b": 2})
        print("结果:", result.content[0].text)

if __name__ == "__main__":
    anyio.run(main)
```

---

## 8. 同时运行多个 Server

### 8.1 两个独立 Server

`echo.py`：

```python
from mcp.server import MCPServer

mcp = MCPServer(name="EchoServer")

@mcp.tool(description="A simple echo tool")
def echo(message: str) -> str:
    return f"Echo: {message}"
```

`math1.py`：

```python
from mcp.server import MCPServer

# 文件名不要用 math.py，避免与标准库冲突
mcp = MCPServer(name="MathServer")

@mcp.tool(description="A simple add tool")
def add_two(n: int) -> int:
    return n + 2
```

### 8.2 用 ASGI 应用挂载

`main.py`：

```python
import contextlib
from starlette.applications import Starlette
from starlette.routing import Mount
import uvicorn

import echo
import math1

@contextlib.asynccontextmanager
async def lifespan(app):
    async with contextlib.AsyncExitStack() as stack:
        await stack.enter_async_context(echo.mcp.session_manager.run())
        await stack.enter_async_context(math1.mcp.session_manager.run())
        yield

app = Starlette(
    lifespan=lifespan,
    routes=[
        Mount("/echo", app=echo.mcp.streamable_http_app()),
        Mount("/math", app=math1.mcp.streamable_http_app()),
    ],
)

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

端点：

```text
http://127.0.0.1:8000/echo/mcp
http://127.0.0.1:8000/math/mcp
```

---

## 9. 接入 LLM：MCPAdapter

`.env`：

```env
DASHSCOPE_API_KEY=你的key
BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
MODEL=qwen-plus
```

`client_llm.py`：

```python
import asyncio
import os
from dotenv import load_dotenv

from langchain.agents import create_agent
from langchain.mcp import MCPAdapter
from langchain_openai import ChatOpenAI

load_dotenv()

model = ChatOpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url=os.getenv("BASE_URL"),
    model=os.getenv("MODEL"),
)

async def run_agent(user_question: str) -> str:
    async with MCPAdapter({
        "demo": {"url": "http://127.0.0.1:8000/mcp"},
    }) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent(model, tools)
        result = await agent.ainvoke(
            {"messages": [{"role": "user", "content": user_question}]}
        )
        return result["messages"][-1].content

if __name__ == "__main__":
    while True:
        q = input("请输入问题（exit 退出）：")
        if q.strip().lower() == "exit":
            break
        print(asyncio.run(run_agent(q)))
```

> `MCPAdapter` 也支持 stdio 配置：`{"command": "python", "args": ["server.py"]}`。

---

## 10. 排错清单

| 现象 | 检查 |
|---|---|
| `ImportError: cannot import name 'FastMCP'` | v2 中 `FastMCP` 已更名为 `MCPServer` |
| `TypeError: MCPServer.__init__() got an unexpected keyword argument 'port'` | 传输参数在 `run()` 上，不在构造函数上 |
| `RuntimeError: Client must be used within an async context manager` | `Client(url)` 必须在 `async with` 中使用 |
| 客户端握手失败 / 缺少 `Mcp-Session-Id` | 旧版客户端（≤2025-11-25）需要 Server 加 `stateless_http=True` |
| `ModuleNotFoundError: No module named 'httpx'` | v2 使用 `httpx2`，安装 `mcp` 时自动带入 |
| 多 Server 连接 404 | 挂载路径 + `/mcp`，如 `/echo/mcp` |
| `math.py` 导入异常 | 改名 `math1.py` |
| 工具调用读超时 | 自定义 `httpx2.AsyncClient` 时是否保留了 `timeout=` |
| LLM 不调用工具 | 模型是否支持 function calling；工具描述是否清晰 |

---

## 11. 参考

- MCP Python SDK：https://py.sdk.modelcontextprotocol.io/
- MCP 规范：https://modelcontextprotocol.io/specification
- LangChain MCPAdapter：https://docs.langchain.com/oss/python/langchain/mcp