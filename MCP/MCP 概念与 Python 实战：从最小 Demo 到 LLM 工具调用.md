# MCP 概念与 Python 实战：从最小 Demo 到工具调用

> 目标：用最少代码跑通 MCP Server / Client。
> 范围：Python、MCP Python SDK v2（`pip install mcp` 默认安装 2.x）、stdio / Streamable HTTP 传输。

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

MCP 使用 **JSON-RPC 2.0**。常用传输有两种：

| 传输 | 适用场景 |
|---|---|
| **stdio** | 本地进程，Host 将 Server 作为子进程启动 |
| **Streamable HTTP** | 远程 Server，Server 作为独立 HTTP 服务运行 |

> SSE 是已被 Streamable HTTP 取代的旧传输，新项目不要使用。

### 1.4 MCP 与 Agent 框架的关系

MCP 是**工具层标准**，Agent 框架是**编排层**。MCP 负责暴露工具和资源，Agent 框架负责决定调用哪个工具、是否多步、如何循环。二者通过适配器或客户端连接，职责互补。

---

## 2. 环境准备

```bash
pip install mcp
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

## 4. 传输与启动方式（代码层）

`mcp.run(transport=...)` 决定 Server 以什么方式对外提供服务。同一个 Server 对象，换个 `transport` 就能换一种形态。

### 4.1 stdio（默认）

```python
if __name__ == "__main__":
    mcp.run()  # 等价于 mcp.run(transport="stdio")
```

- 没有端口，没有 URL。Host 以子进程方式拉起 `server.py`，通过 stdin/stdout 交换 JSON-RPC 消息。
- **stdout 是协议通道**，日志必须写到 stderr，否则会污染协议流导致 Host 解析失败。
- 不需要 `host`、`port` 等 HTTP 参数，传了会报错。
- 客户端侧通过 stdio 启动配置连接，而不是 URL。

### 4.2 Streamable HTTP

```python
if __name__ == "__main__":
    mcp.run(
        transport="streamable-http",
        host="0.0.0.0",              # 默认 127.0.0.1
        port=8000,                    # 默认 8000
        streamable_http_path="/mcp",  # 默认 /mcp
    )
```

常用参数：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `host` | `127.0.0.1` | 监听地址；设为 `0.0.0.0` 可接受外部连接 |
| `port` | `8000` | 监听端口 |
| `streamable_http_path` | `/mcp` | MCP 端点路径 |
| `json_response` | `False` | `True` 时每个 POST 返回单个 JSON 正文，而非 SSE 流 |
| `stateless_http` | `False` | 无状态模式，仅影响旧版客户端的服务方式 |

取舍说明：

- `json_response=True` 时，单次请求内**无法回调客户端**，工具里若使用 `ctx.elicit()`、采样等会抛出 `NoBackChannelError`。
- `stateless_http=True` 只影响仍走 `initialize` 握手的旧版客户端（≤2025-11-25），让其不再要求 `Mcp-Session-Id`；对使用新版协议的客户端不起作用。

### 4.3 SSE（已弃用，仅兼容）

```python
if __name__ == "__main__":
    mcp.run(
        transport="sse",
        host="0.0.0.0",
        port=9000,
        sse_path="/events",
        message_path="/messages",
    )
```

SSE 在 2025-03-26 协议修订版中已被 Streamable HTTP 取代。新项目不应基于 SSE 构建，仅用于兼容尚未迁移的旧客户端。

---

## 5. 最小 MCP Client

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

## 6. 自定义 HTTP 客户端（认证、超时、代理）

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

## 8. 完整案例：SQLite 查询服务器

一个“只读数据库查询”服务器，用最少的工具演示三大原语：

- **Resources**：表列表和表结构（只读元数据）
- **Tools**：执行只读 SELECT 查询
- **Prompts**：分析表结构的模板

这是 MCP 官方 Server 集合里的经典场景：AI 访问本地数据库。

### 8.1 Server

`sqlite_server.py`：

```python
import json
import sqlite3
from mcp.server import MCPServer

mcp = MCPServer("SQLiteServer")

DB_PATH = "demo.db"


def get_conn() -> sqlite3.Connection:
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn


def init_db() -> None:
    """初始化示例数据库（首次运行）"""
    conn = get_conn()
    conn.executescript("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            email TEXT
        );
        CREATE TABLE IF NOT EXISTS orders (
            id INTEGER PRIMARY KEY,
            user_id INTEGER,
            amount REAL,
            FOREIGN KEY (user_id) REFERENCES users(id)
        );
    """)
    if conn.execute("SELECT COUNT(*) FROM users").fetchone()[0] == 0:
        conn.executemany(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            [("Alice", "alice@example.com"), ("Bob", "bob@example.com")],
        )
        conn.executemany(
            "INSERT INTO orders (user_id, amount) VALUES (?, ?)",
            [(1, 99.5), (1, 200.0), (2, 50.0)],
        )
    conn.commit()
    conn.close()


init_db()


# ---------- Resources：只读元数据 ----------

@mcp.resource("db://tables")
def list_tables() -> str:
    """列出所有表名"""
    conn = get_conn()
    rows = conn.execute(
        "SELECT name FROM sqlite_master "
        "WHERE type='table' AND name NOT LIKE 'sqlite_%'"
    ).fetchall()
    conn.close()
    return "\n".join(r["name"] for r in rows)


@mcp.resource("db://schema/{table}")
def table_schema(table: str) -> str:
    """返回指定表的建表语句"""
    conn = get_conn()
    row = conn.execute(
        "SELECT sql FROM sqlite_master WHERE type='table' AND name=?",
        (table,),
    ).fetchone()
    conn.close()
    if not row:
        raise ValueError(f"表不存在：{table}")
    return row["sql"]


# ---------- Tools：可执行操作 ----------

@mcp.tool()
def query(sql: str) -> str:
    """执行只读 SELECT 查询，返回 JSON 格式结果"""
    if not sql.strip().lower().startswith("select"):
        raise ValueError("只允许 SELECT 查询")
    conn = get_conn()
    try:
        rows = conn.execute(sql).fetchall()
        return json.dumps([dict(r) for r in rows], ensure_ascii=False, indent=2)
    finally:
        conn.close()


# ---------- Prompts：预定义模板 ----------

@mcp.prompt()
def analyze_table(table: str) -> str:
    """生成分析指定表的提示模板"""
    return (
        f"请先读取 db://schema/{table} 了解表结构，"
        f"再查询前几行示例数据，然后给出这张表的业务含义和常见查询建议。"
    )


if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=8000)
```

### 8.2 Client 全流程

`sqlite_client.py`：

```python
import anyio
from mcp import Client

async def main() -> None:
    async with Client("http://127.0.0.1:8000/mcp") as client:
        # 1. 列出资源
        print("=== Resources ===")
        resources = await client.list_resources()
        for r in resources.resources:
            print(f"- {r.uri}  ({r.name})")

        # 2. 读取表列表和表结构
        tables = await client.read_resource("db://tables")
        print("\n表列表:\n", tables.contents[0].text)

        schema = await client.read_resource("db://schema/users")
        print("\nusers 表结构:\n", schema.contents[0].text)

        # 3. 调用工具：只读查询
        print("\n=== Tools ===")
        result = await client.call_tool(
            "query",
            {"sql": "SELECT u.name, COUNT(o.id) AS order_count, SUM(o.amount) AS total "
                    "FROM users u LEFT JOIN orders o ON o.user_id = u.id GROUP BY u.id"},
        )
        print("查询结果:\n", result.content[0].text)

        # 4. 获取提示模板
        print("\n=== Prompts ===")
        prompts = await client.list_prompts()
        for p in prompts.prompts:
            print(f"- {p.name}: {p.description}")

        prompt = await client.get_prompt("analyze_table", {"table": "orders"})
        print("\n提示模板渲染结果:\n", prompt.messages[0].content.text)

if __name__ == "__main__":
    anyio.run(main)
```

### 8.3 三种原语的对比

| | Resources | Tools | Prompts |
|---|---|---|---|
| **语义** | 只读元数据 | 可执行操作 | 预定义模板 |
| **标识** | URI（`db://...`） | 名称 | 名称 |
| **谁触发** | Host 决定是否注入上下文 | 模型决定调用 | 用户显式选择 |
| **典型用法** | 表结构、文件、配置 | 查询、创建、删除 | 代码审查、分析、周报 |
| **Client 方法** | `list_resources` / `read_resource` | `list_tools` / `call_tool` | `list_prompts` / `get_prompt` |

> Resource 的 URI 支持参数模板（`db://schema/{table}`），SDK 会根据客户端请求的 URI 自动匹配并传参。`read_resource` 返回 `ReadResourceResult`，用 `.contents[0].text` 取文本；`get_prompt` 返回 `GetPromptResult`，用 `.messages` 取消息列表。
>
> `query` 工具做了最简单的防护：只允许 `SELECT` 开头。真实项目应使用参数化查询、只读连接、SQL 白名单或解析器来防止注入和写操作。

---

## 9. 多个独立 Server

`echo.py`：

```python
from mcp.server import MCPServer

mcp = MCPServer(name="EchoServer")

@mcp.tool(description="A simple echo tool")
def echo(message: str) -> str:
    return f"Echo: {message}"

if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=8001)
```

`math1.py`：

```python
from mcp.server import MCPServer

# 文件名不要用 math.py，避免与标准库冲突
mcp = MCPServer(name="MathServer")

@mcp.tool(description="A simple add tool")
def add_two(n: int) -> int:
    return n + 2

if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=8002)
```

分别启动后，端点：

```text
http://127.0.0.1:8001/mcp
http://127.0.0.1:8002/mcp
```

---

## 10. 排错清单

| 现象 | 检查 |
|---|---|
| `ImportError: cannot import name 'FastMCP'` | v2 中 `FastMCP` 已更名为 `MCPServer` |
| `TypeError: MCPServer.__init__() got an unexpected keyword argument 'port'` | 传输参数在 `run()` 上，不在构造函数上 |
| `RuntimeError: Client must be used within an async context manager` | `Client(url)` 必须在 `async with` 中使用 |
| 客户端握手失败 / 缺少 `Mcp-Session-Id` | 旧版客户端需要 Server 加 `stateless_http=True` |
| `ModuleNotFoundError: No module named 'httpx'` | v2 使用 `httpx2`，安装 `mcp` 时自动带入 |
| `math.py` 导入异常 | 改名 `math1.py` |
| 工具调用读超时 | 自定义 `httpx2.AsyncClient` 时是否保留了 `timeout=` |
| stdio Server 没有输出 / Host 解析失败 | stdout 是协议通道，日志应写 stderr |
| `json_response=True` 后工具报 `NoBackChannelError` | 该模式单次请求内无法回调客户端，改用默认 SSE 流 |
| `read_resource` 报 URI 未匹配 | 检查 Resource 模板 URI 与请求 URI 是否一致（`db://schema/{table}` vs `db://schema/users`） |
| `list_resources` 返回空 | 是否注册了 `@mcp.resource(...)`；URI 是否以 `scheme://` 开头 |
| `query` 报“只允许 SELECT 查询” | 工具只接受 SELECT 开头；这是示例的简化防护，真实项目应使用参数化查询和 SQL 解析 |

---

## 11. 参考

- MCP Python SDK：https://py.sdk.modelcontextprotocol.io/
- MCP 规范：https://modelcontextprotocol.io/specification