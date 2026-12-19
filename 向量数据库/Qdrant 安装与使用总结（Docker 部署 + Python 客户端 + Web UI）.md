# Qdrant 安装与使用总结（Docker 部署 + Python 客户端 + Web UI）

> Qdrant 是一款用 Rust 编写的高性能向量数据库，提供 REST 和 gRPC 接口，并内置 Web 管理界面。  
> 本文覆盖 Docker 部署、Python 客户端读写流程、Web UI 访问以及代理配置等常用环节。

---

## 一、前提条件

| 项目 | 要求 |
|---|---|
| 操作系统 | Linux / macOS / Windows（Docker Desktop） |
| Docker | 已安装并运行 |
| Python | 3.10+（`qdrant-client` 1.17.0+ 要求） |
| 网络 | 可访问 Docker Hub 和 PyPI；若处于代理环境，参见第六节 |

---

## 二、Docker 部署 Qdrant

### 2.1 拉取镜像

```bash
docker pull qdrant/qdrant:latest
```

> 生产环境建议指定版本标签，避免 `latest` 带来的不可预期升级。

### 2.2 基础启动（开发/测试）

```bash
docker run -d \
  --name qdrant \
  -p 6333:6333 \
  --restart unless-stopped \
  qdrant/qdrant:latest
```

**端口说明：**

| 端口 | 用途 |
|---|---|
| `6333` | REST API + Web Dashboard |
| `6334` | gRPC API（Python SDK 默认可能走 gRPC，**必须暴露**） |

> 只映射 6333 不映射 6334，是 Qdrant 最常见的连接失败原因之一——SDK 默认通过 gRPC 通信，6334 不通就会报 `connection refused`。

### 2.3 生产级启动（数据持久化 + API Key）

```bash
mkdir -p /data/qdrant/storage

docker run -d \
  --name qdrant \
  -p 6333:6333 \
  -p 6334:6334 \
  -v /data/qdrant/storage:/qdrant/storage \
  -e QDRANT__SERVICE__API_KEY=your_secure_api_key \
  --restart unless-stopped \
  --memory 4g \
  --cpus 2 \
  qdrant/qdrant:latest
```

- `-v ...:/qdrant/storage`：数据持久化到宿主机，容器重建不丢数据
- `QDRANT__SERVICE__API_KEY`：开启 API Key 认证，所有 REST / gRPC 请求需携带 `api-key` 头
- `--memory` / `--cpus`：按实际负载限制资源

### 2.4 验证启动

```bash
docker ps | grep qdrant
docker logs qdrant
```

日志中应出现：

```text
REST API listening on 0.0.0.0:6333
gRPC API listening on 0.0.0.0:6334
```

健康检查：

```bash
curl http://localhost:6333/healthz
```

返回 `{"status":"ok"}` 或类似即正常。

---

## 三、Python 客户端安装与连接

### 3.1 安装

```bash
pip install qdrant-client
```

如需自动生成 embedding（FastEmbed 集成）：

```bash
pip install "qdrant-client[fastembed]"
```

### 3.2 连接方式

```python
from qdrant_client import QdrantClient

# 本地 Docker 部署（REST）
client = QdrantClient(url="http://localhost:6333")

# 本地 Docker 部署（gRPC，性能更好）
client = QdrantClient(host="localhost", grpc_port=6334, prefer_grpc=True)

# 内存模式（无需启动服务，适合测试）
client = QdrantClient(":memory:")

# 本地持久化（无需启动服务）
client = QdrantClient(path="./qdrant_data")

# Qdrant Cloud
client = QdrantClient(
    url="https://<cluster-id>.<region>.<provider>.cloud.qdrant.io:6333",
    api_key="your-api-key"
)
```

> 如果 Docker 启动时设置了 `QDRANT__SERVICE__API_KEY`，Python 客户端也必须传入 `api_key` 参数，否则会返回 `401 Unauthorized`。

---

## 四、核心操作（Python）

以下示例假设已通过 `client = QdrantClient(url="http://localhost:6333")` 连接。

### 4.1 创建 Collection

```python
from qdrant_client.models import Distance, VectorParams

client.create_collection(
    collection_name="my_collection",
    vectors_config=VectorParams(size=384, distance=Distance.COSINE)
)
```

**距离度量：**

| 常量 | 含义 |
|---|---|
| `Distance.COSINE` | 余弦相似度 |
| `Distance.EUCLID` | 欧氏距离 |
| `Distance.DOT` | 点积 |
| `Distance.MANHATTAN` | 曼哈顿距离 |

命名向量（多向量集合）：

```python
client.create_collection(
    collection_name="multi_vector",
    vectors_config={
        "image": VectorParams(size=512, distance=Distance.DOT),
        "text": VectorParams(size=384, distance=Distance.COSINE),
    }
)
```

### 4.2 插入数据（Upsert）

```python
from qdrant_client.models import PointStruct

client.upsert(
    collection_name="my_collection",
    wait=True,
    points=[
        PointStruct(
            id=1,
            vector=[0.05, 0.61, 0.76, 0.74],
            payload={"city": "Berlin", "price": 1.99}
        ),
        PointStruct(
            id=2,
            vector=[0.19, 0.81, 0.75, 0.11],
            payload={"city": "London", "price": 2.49}
        ),
    ]
)
```

> `id` 可以是整数或 UUID 字符串；`payload` 为可选的标量元数据。

### 4.3 搜索

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

results = client.query_points(
    collection_name="my_collection",
    query=[0.2, 0.1, 0.9, 0.7],
    query_filter=Filter(
        must=[
            FieldCondition(
                key="city",
                match=MatchValue(value="Berlin")
            )
        ]
    ),
    limit=3
).points

for r in results:
    print(r.id, r.score, r.payload)
```

> Qdrant 新版客户端中 `search()` 已逐步由 `query_points()` 替代，后者同时支持向量查询和过滤条件。

### 4.4 其他常用操作

```python
# 列出所有 Collection
collections = client.get_collections()
print(collections.collections)

# 检查 Collection 是否存在
exists = client.collection_exists("my_collection")

# 查看 Collection 信息
info = client.get_collection("my_collection")
print(info.points_count)

# 删除 Collection
client.delete_collection("my_collection")
```

---

## 五、Web UI（Dashboard）可视化访问

Qdrant 镜像**内置 Web Dashboard**，无需额外容器。

### 5.1 访问地址

```text
http://localhost:6333/dashboard
```

如果映射了其他宿主机端口，把 `6333` 替换为实际端口。

### 5.2 能做什么

- **Console**：直接运行 HTTP 调用，调试验证 REST API
- **Collections**：列出、搜索现有集合，上传快照
- **交互式教程**：导航到 `/dashboard#/tutorial` 按步骤学习

### 5.3 健康检查与状态确认

```bash
# 节点健康
curl http://localhost:6333/healthz

# 某个 Collection 的状态（green 就绪 / yellow 后台优化中 / red 异常）
curl http://localhost:6333/collections/my_collection
```

---

## 六、代理配置（容易被忽略的一环）

Qdrant 客户端连接**本地** Docker 实例时，如果系统设置了全局代理，请求可能被错误地路由到代理服务器，导致连接失败。关键做法是让 `localhost` / `127.0.0.1` **绕过代理**。

### 6.1 环境变量方式

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
export NO_PROXY=localhost,127.0.0.1,::1
```

`NO_PROXY` 是逗号分隔的主机列表；在代理生效时，**默认就会把本地地址列入绕过范围**，防止 Qdrant（通常运行在 `localhost`）被送进代理。

> 如果客户端连接的是**远程 Qdrant 或 Qdrant Cloud**，则不需要把远端地址放入 `NO_PROXY`；只需确保本地回环地址被绕过即可。

### 6.2 在 Python 客户端中显式规避

即使环境变量已设置，也可以直接在连接时使用 `host` / `port` 形式（而非 `url`）来减少被代理误拦截的概率：

```python
client = QdrantClient(host="localhost", port=6333)
```

或者确认 `NO_PROXY` 已包含 `localhost,127.0.0.1` 后再用 `url` 形式。

---

## 七、常见问题速查

| 问题 | 原因与处理 |
|---|---|
| Python SDK 报 `connection refused` | 只映射了 6333，未暴露 **6334（gRPC）**；启动容器时加上 `-p 6334:6334` |
| `401 Unauthorized` | Docker 设置了 `QDRANT__SERVICE__API_KEY`，Python 客户端需传 `api_key=` |
| Dashboard 打不开 | 确认访问的是 `/dashboard` 路径，端口为 6333；容器需处于运行状态 |
| 本地连接被代理拦截 | 设置 `NO_PROXY=localhost,127.0.0.1,::1`，或改用 `host="localhost", port=6333` 初始化客户端 |
| 容器重建后数据丢失 | 未挂载 `/qdrant/storage` 到宿主机；使用 `-v /data/qdrant/storage:/qdrant/storage` |
| Collection 状态为 yellow | 后台仍在索引/优化，可正常使用；green 表示完全就绪 |

---

## 八、一句话总结

> **Docker 启动 Qdrant 时务必同时暴露 6333 和 6334**；Python 用 `QdrantClient(url="http://localhost:6333")` 连接，核心流程为 **创建 Collection（指定维度与距离）→ upsert 点（向量 + payload）→ `query_points()` 搜索**；Web UI 直接访问 `http://localhost:6333/dashboard`；代理环境下用 `NO_PROXY` 让 `localhost` 绕过代理即可。