# Milvus 安装与使用总结（Docker 单机 + pymilvus + Attu）

> 基于 Docker 部署 Milvus Standalone，使用 pymilvus 完成数据操作，并用 Attu 提供 Web / 桌面可视化管理。

---

## 一、前提条件

| 项目 | 要求 |
|---|---|
| 操作系统 | Linux（推荐 Ubuntu）、macOS、Windows（需 WSL2） |
| Docker | 19.03+（Attu 建议 20.10+） |
| Python | 3.7+，含 pip |
| 硬件 | 至少 8GB 内存、4 核 CPU、50GB 磁盘 |
| 网络 | 可访问 Docker Hub 和 PyPI |

---

## 二、安装 Milvus（Docker 单机模式）

### 2.1 安装 Docker

**Ubuntu：**

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

**macOS / Windows：** 安装 Docker Desktop。

### 2.2 拉取 Milvus 镜像

```bash
docker pull milvusdb/milvus:latest
```

### 2.3 创建数据目录

```bash
mkdir -p ~/milvus/data ~/milvus/logs ~/milvus/configs
```

### 2.4 运行 Milvus 容器

```bash
docker run -d --name milvus_standalone \
  -p 19530:19530 \
  -p 9091:9091 \
  -v ~/milvus/data:/var/lib/milvus \
  -v ~/milvus/logs:/var/lib/milvus/logs \
  -v ~/milvus/configs:/var/lib/milvus/configs \
  milvusdb/milvus:latest
```

### 2.5 验证运行

```bash
docker ps
```

确认 `milvus_standalone` 容器状态为 `Up`。

---

## 三、安装 Python SDK

```bash
pip3 install pymilvus
```

验证：

```bash
python3 -c "import pymilvus; print(pymilvus.__version__)"
```

返回版本号（如 2.4.x）即安装成功。

---

## 四、快速入门：核心操作

完整流程：连接 → 创建集合 → 插入向量 → 构建索引 → 搜索 → 清理。

创建 `milvus_quickstart.py`：

```python
from pymilvus import MilvusClient, DataType, FieldSchema, CollectionSchema
from pymilvus.milvus_client import IndexParams
import random

# 1. 连接 Milvus 服务
client = MilvusClient(uri="http://localhost:19530")
print("Connected to Milvus")

# 2. 创建集合
collection_name = "quickstart_collection"
client.drop_collection(collection_name)

fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True),
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
]
schema = CollectionSchema(fields=fields, enable_dynamic_field=True)
client.create_collection(
    collection_name=collection_name,
    schema=schema,
    metric_type="L2"
)
print(f"Collection '{collection_name}' created")

# 3. 插入随机向量
data = [
    {
        "id": i,
        "vector": [random.random() for _ in range(128)],
        "metadata": {"category": f"cat_{i % 3}"}
    }
    for i in range(1000)
]
client.insert(collection_name=collection_name, data=data)
print("Inserted 1000 vectors")

# 4. 构建索引
index_params = {
    "field_name": "vector",
    "index_type": "HNSW",
    "metric_type": "L2",
    "params": {"M": 16, "efConstruction": 200}
}
client.create_index(
    collection_name=collection_name,
    index_params=IndexParams(**index_params)
)
print("Index created")

client.load_collection(collection_name)

# 5. 执行搜索
query_vector = [random.random() for _ in range(128)]
results = client.search(
    collection_name=collection_name,
    data=[query_vector],
    limit=5,
    output_fields=["id", "metadata"],
    filter="metadata['category'] == 'cat_0'"
)
print("Search results:")
for result in results[0]:
    print(f"ID: {result['id']}, Distance: {result['distance']}, Metadata: {result['entity']['metadata']}")

# 6. 清理
client.drop_collection(collection_name)
print("Collection dropped")
```

运行：

```bash
python3 milvus_quickstart.py
```

输出示例：

```text
Connected to Milvus
Collection 'quickstart_collection' created
Inserted 1000 vectors
Index created
Search results:
ID: 0, Distance: 12.345, Metadata: {'category': 'cat_0'}
ID: 3, Distance: 12.678, Metadata: {'category': 'cat_0'}
...
Collection dropped
```

---

## 五、简单应用：语义搜索

### 5.1 安装依赖

```bash
python3 -m pip install "pymilvus[model]==3.0.4" tqdm
```

### 5.2 创建脚本 `milvus_semantic_search.py`

```python
from pymilvus import MilvusClient, FieldSchema, DataType, CollectionSchema
from pymilvus.milvus_client import IndexParams
from sentence_transformers import SentenceTransformer

client = MilvusClient(uri="http://localhost:19530")
model = SentenceTransformer('all-MiniLM-L6-v2')

texts = [
    "I love machine learning",
    "Deep learning is a subset of AI",
    "Natural language processing is fascinating",
    "Computer vision is transforming industries",
    "AI is the future"
]
embeddings = model.encode(texts)

collection_name = "semantic_search"
client.drop_collection(collection_name)
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True),
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=384)
]
schema = CollectionSchema(fields=fields, enable_dynamic_field=True)
client.create_collection(
    collection_name=collection_name,
    schema=schema,
    metric_type="COSINE"
)

data = [
    {"id": i, "vector": embeddings[i].tolist(), "text": texts[i]}
    for i in range(len(texts))
]
client.insert(collection_name=collection_name, data=data)

index_params = {
    "field_name": "vector",
    "index_type": "HNSW",
    "metric_type": "COSINE",
    "params": {"M": 16, "efConstruction": 200}
}
client.create_index(
    collection_name=collection_name,
    index_params=IndexParams(**index_params)
)

client.load_collection(collection_name)

query = "Artificial intelligence advancements"
query_embedding = model.encode([query])[0].tolist()
results = client.search(
    collection_name=collection_name,
    data=[query_embedding],
    limit=3,
    output_fields=["text"]
)
print("Query:", query)
print("Top results:")
for result in results[0]:
    print(f"Text: {result['entity']['text']}, Distance: {result['distance']}")

client.drop_collection(collection_name)
```

运行：

```bash
python3 milvus_semantic_search.py
```

---

## 六、Attu 快速入门：Milvus 的 Web / 桌面管理界面

### 6.1 简介

Attu 是 Milvus 的管理工具，提供直观的图形用户界面（GUI），可轻松管理数据库：查看集群状态、管理元数据、执行数据查询等，点击几下即可完成。

**先决条件：**

| 项目 | 要求 |
|---|---|
| Milvus 服务器 | 运行中的 Milvus Standalone（本教程用 `http://localhost:19530`，**不是**本地 `Milvus Lite.db` 文件），且既能被 Attu 访问，也能被 Python 环境访问 |
| Attu 版本 | 与 Milvus 服务器兼容。**Attu 3.0 支持 Milvus 2.6.0 及更高版本（包括 Milvus 3.x）**；若使用更旧的服务器，请参考兼容性表 |
| Python 环境 | Milvus 版本需与服务器兼容。本文档分支使用的 SDK 版本安装命令：`python3 -m pip install "pymilvus[model]==3.0.4" tqdm` |

> 数据准备步骤还会用到 `wget` 和 `unzip`。embedding 函数首次使用时会下载模型，需允许访问模型主机的网络连接，或预先准备好模型缓存。不同版本 Attu 的标签和布局可能略有不同。

### 6.2 方式一：安装 Attu 桌面应用

访问 **Attu GitHub 发布页面**（GitHub Releases）下载桌面版，选择适合操作系统的版本并安装。

**macOS（M 系列芯片）注意事项：**

如果遇到：

```text
attu.app is damaged and cannot be opened.
```

在终端运行：

```bash
sudo xattr -rd com.apple.quarantine /Applications/attu.app
```

### 6.3 方式二：Docker 部署 Attu（浏览器访问）

```bash
docker run -d \
  --name attu \
  -p 8000:3000 \
  -e MILVUS_URL=http://host.docker.internal:19530 \
  zilliz/attu:v3.0
```

浏览器访问 `http://localhost:8000`。

**关键参数：**

| 参数 | 作用 |
|---|---|
| `-p 8000:3000` | 宿主机 8000 映射到 Attu 容器内 3000 |
| `-e MILVUS_URL` | Attu 要连接的 Milvus 地址 |
| `zilliz/attu:v3.0` | Attu 3.0，支持 Milvus 2.6.0+ 及 3.x |

> `MILVUS_URL` 不要填 `localhost`——Attu 容器内的 `localhost` 是它自己。Milvus 与 Attu 同在默认 bridge 网络时用 `host.docker.internal`；同在自定义 Docker 网络时用容器名；Attu 不在 Docker 中时用宿主机局域网 IP。

### 6.4 连接到 Milvus

Attu 支持连接 **Milvus Standalone** 和 **Zilliz Cloud**，灵活处理本地或云端数据库。

**连接本地 Milvus Standalone：**

1. 按 Milvus 安装指南启动 Milvus Standalone。
2. 打开 Attu，输入连接信息：
   - **Milvus 地址**：Milvus Standalone 服务器 URI，例如 `http://localhost:19530`
   - 其他可选设置：按 Milvus 配置填写，或保留默认值
3. 点击 **连接** 访问数据库。

**连接 Zilliz Cloud：**

- **Milvus Address** 填 Zilliz Cloud 实例的公共端点
- **token** 填 API 密钥

### 6.5 Attu 中能做什么

- **管理 Collection**：浏览、创建、删除，查看 Schema 和索引
- **查看向量数据**：以可读形式展示向量及关联标量字段
- **执行搜索测试**：输入查询向量或条件，实时查看召回结果和相似度分数
- **多集群管理**：保存多个 Milvus 连接（开发/预发布/生产），一键切换并显示健康状态
- **数据浏览与 API 调试**：分层数据浏览器（数据库 → Collection → 分区），内置 REST API 测试台

### 6.6 常见问题

| 问题 | 处理 |
|---|---|
| Attu 连不上 Milvus | `MILVUS_URL` 不要填 `localhost`；用 `host.docker.internal`、容器名或宿主机 IP；确认 Attu 与 Milvus 能互相访问 |
| Attu 版本不兼容 | Attu 3.0 支持 Milvus 2.6.0+（含 3.x）；更旧 Milvus 参考兼容性表选对应 Attu 标签 |
| Linux 上 `host.docker.internal` 不解析 | 改用自定义 Docker 网络，或填宿主机局域网 IP |
| macOS 打开 Attu 报“已损坏” | 执行 `sudo xattr -rd com.apple.quarantine /Applications/attu.app` |
| Attu 报 network error | 检查 Attu 服务是否正常（浏览器访问 `http://localhost:8000/api/v1/healthy`） |

---

## 七、常见问题速查（全局）

| 问题 | 排查与处理 |
|---|---|
| Milvus 服务连接失败（pymilvus） | `docker ps` 确认容器运行；检查 19530 端口 |
| 插入或搜索失败 | 确认集合已创建、索引已构建；检查向量维度是否匹配（128 / 384） |
| 性能缓慢 | 调整 `efConstruction`、`M`；增加内存/CPU |
| Python 环境冲突 | `python3 -m venv milvus_env && source milvus_env/bin/activate` |
| Attu 连不上 Milvus | `MILVUS_URL` 不要填 `localhost`；用 `host.docker.internal`、容器名或宿主机 IP |
| Attu 版本不兼容 | Attu 3.0 支持 Milvus 2.6.0+ 及 3.x |
| 模型下载卡住 | 配置模型主机网络，或预先准备好模型缓存 |

---

## 八、总结

1. Docker 部署 Milvus Standalone，映射 19530 / 9091 端口并挂载数据目录
2. `pip3 install pymilvus` 安装 SDK，`MilvusClient` 连接服务
3. 核心流程：创建集合 → 插入向量 → 构建 HNSW 索引 → 搜索 → 清理
4. 语义搜索使用 `pymilvus[model]==3.0.4` 与 Sentence-BERT
5. **Attu 提供可视化访问**：桌面版从 GitHub Releases 下载；或用 Docker `zilliz/attu:v3.0`（Attu 3.0 支持 Milvus 2.6.0+），连接 `http://localhost:19530` 或 Zilliz Cloud 端点即可管理 Collection、查看向量、测试搜索