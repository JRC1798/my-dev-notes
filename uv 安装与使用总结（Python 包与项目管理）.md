# uv 安装与使用总结（Python 包与项目管理）

> uv 是用 Rust 编写的极速 Python 包和项目管理器，旨在统一替代 pip、pip-tools、pipx、poetry、pyenv、virtualenv 等工具，安装速度比 pip 快 10–100 倍。  
> 本文覆盖安装、虚拟环境、包安装、项目管理、CLI 工具、代理与国内镜像配置。

---

## 一、安装

### 1.1 官方一键脚本（推荐，跨平台）

**Linux / macOS：**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows（PowerShell）：**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

安装后**重启终端**，使 `uv` 命令进入 `PATH`。

### 1.2 其他安装方式

| 方式 | 命令 | 适用场景 |
|---|---|---|
| Homebrew（macOS/Linux） | `brew install uv` | 已有 Homebrew |
| Scoop（Windows） | `scoop install uv` | Windows 开发机 |
| pip | `pip install uv` | 已有 Python 环境，便捷但非首选 |

### 1.3 验证

```bash
uv --version
```

输出版本号即成功。

---

## 二、核心概念：uv 如何组织工作

uv 有三种主要使用模式，对应不同场景：

| 模式 | 适用场景 | 关键命令 |
|---|---|---|
| **pip 接口** | 迁移现有 pip 工作流，操作虚拟环境中的包 | `uv pip install` / `uv venv` |
| **项目模式** | 新建或管理含 `pyproject.toml` 的项目 | `uv init` / `uv sync` / `uv run` |
| **工具模式** | 安装或临时运行 CLI 工具（类似 pipx） | `uv tool install` / `uvx` |

> **关键差异**：与 pip 不同，**uv 默认要求使用虚拟环境**，不会把包随意装进系统 Python。

---

## 三、虚拟环境与包管理（pip 兼容接口）

### 3.1 创建虚拟环境

```bash
uv venv                         # 在当前目录创建 .venv
uv venv myproject               # 创建名为 myproject 的环境
uv venv --python 3.12           # 指定 Python 版本（uv 会自动下载缺失版本）
```

激活方式与标准 venv 一致：

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

uv 在**默认 `.venv`** 下会自动识别并使用，无需手动激活即可执行 `uv pip install`。

### 3.2 安装包

```bash
uv pip install flask
uv pip install "flask[dotenv]"      # 带可选依赖
uv pip install flask ruff           # 一次装多个
uv pip install 'ruff>=0.2.0'        # 版本约束
uv pip install -e ./my-package      # 可编辑安装本地包
```

### 3.3 查看与卸载

```bash
uv pip list                         # 列出已安装包
uv pip show flask                   # 查看包详情
uv pip freeze                       # 导出当前环境依赖
uv pip uninstall flask              # 卸载
```

### 3.4 同步依赖文件

```bash
uv pip sync requirements.txt        # 严格按文件同步环境
```

### 3.5 安装到系统环境（不推荐日常使用）

```bash
uv pip install --system requests   # 跳过虚拟环境检查
```

> `--system` 适用于 CI 或容器镜像构建，日常开发仍建议使用虚拟环境。

---

## 四、项目管理（`pyproject.toml` + `uv.lock`）

这是 uv 相比 pip 的**核心优势**：自动锁定依赖、跨平台可复现。

### 4.1 初始化项目

```bash
uv init my-project
cd my-project
```

会生成 `pyproject.toml`、`.python-version` 等基础文件。

### 4.2 添加 / 移除依赖

```bash
uv add requests
uv add "flask[dotenv]"
uv add --dev pytest ruff            # 开发依赖
uv remove requests
```

`uv add` 会**自动更新 `pyproject.toml` 并同步 `uv.lock`**。

### 4.3 同步环境

```bash
uv sync                             # 按 lock 文件精确同步
uv sync --inexact                   # 保留 lock 之外的多余包
```

`uv sync` 默认执行**精确同步**，会移除 lock 文件之外的多余包，确保环境与锁定状态完全一致。

### 4.4 运行命令

```bash
uv run python main.py
uv run pytest
uv run ruff check .
```

`uv run` 会在执行前**自动锁定并同步**项目环境，确保始终使用正确版本的依赖。

### 4.5 锁定文件操作

```bash
uv lock                             # 显式生成/更新 uv.lock
uv lock --check                     # 检查 lock 是否与 pyproject.toml 一致
uv run --locked ...                 # 不自动更新 lock，不一致则报错
uv run --frozen ...                 # 使用现有 lock，不检查是否过期
```

`uv.lock` 应**提交到版本控制**，保证团队和 CI 环境可复现。

### 4.6 升级依赖

```bash
uv lock --upgrade                   # 升级所有依赖到 lock 允许的最新版本
uv lock --upgrade-package requests  # 仅升级指定包
```

> uv **不会自动升级**已锁定的包；新版本发布后 lock 仍视为有效，需要显式执行升级。

---

## 五、CLI 工具管理（`uv tool` / `uvx`）

### 5.1 临时运行工具（不安装）

```bash
uvx ruff check .
uvx black .
uvx httpie GET https://example.com
```

`uvx` 是 `uv tool run` 的别名，在**临时隔离环境**中运行工具，不污染项目环境，缓存可复用。

### 5.2 持久安装工具

```bash
uv tool install ruff
uv tool install httpie
uv tool install 'ruff==0.5.0'       # 锁定版本
```

安装后，工具的可执行文件进入 `PATH`，使用独立的持久化隔离环境。

### 5.3 管理已安装工具

```bash
uv tool list                        # 列出已安装工具
uv tool upgrade ruff                # 升级指定工具
uv tool upgrade --all               # 升级全部
uv tool uninstall ruff              # 卸载
```

### 5.4 执行 vs 安装的选择

> 大多数场景用 **`uvx` 临时执行**更合适；只有当你需要系统中的其他程序（如 cron、CI 脚本）依赖该工具时，才用 `uv tool install` 持久安装。

---

## 六、Python 版本管理

uv 可以**独立于系统**下载和切换 Python 版本：

```bash
uv python list                      # 查看可用/已安装的 Python 版本
uv python install 3.12              # 安装指定版本
uv python install 3.11 3.12         # 一次装多个
uv python uninstall 3.12            # 卸载
uv venv --python 3.12               # 用指定版本创建虚拟环境
```

> 如果请求的 Python 版本系统不存在，`uv venv --python` 会**自动触发下载**。

---

## 七、代理与国内镜像配置

### 7.1 代理（环境变量）

uv 直接读取标准代理环境变量：

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
export NO_PROXY=localhost,127.0.0.1,::1
```

Windows PowerShell：

```powershell
$env:HTTP_PROXY="http://proxy.example.com:8080"
$env:HTTPS_PROXY="http://proxy.example.com:8080"
```

### 7.2 国内 PyPI 镜像（关键：uv 不读 pip.conf）

uv **不会自动读取** `pip.conf` 中配置的清华源或阿里源，需要单独配置。

**方式 A：环境变量（推荐）**

```bash
export UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
```

写入 `~/.zshrc` / `~/.bashrc` 长期生效。

**方式 B：`uv.toml` 配置文件**

在项目根目录或用户配置目录创建 `uv.toml`：

```toml
[[index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true
```

**方式 C：命令行参数（临时使用）**

```bash
uv pip install requests --index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

**常用国内镜像：**

| 镜像 | URL |
|---|---|
| 清华 TUNA | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| 阿里云 | `https://mirrors.aliyun.com/pypi/simple` |
| 南京大学 | `https://mirror.nju.edu.cn/pypi/web/simple` |

### 7.3 代理 + 镜像同时使用

```bash
export HTTP_PROXY=http://proxy:8080
export HTTPS_PROXY=http://proxy:8080
export UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
```

`NO_PROXY` 确保本地/内网地址不被代理。

---

## 八、常见问题速查

| 问题 | 原因与处理 |
|---|---|
| `uv: command not found` | 安装后未重启终端，或安装路径未进 PATH；重启终端或重新执行安装脚本 |
| `uv pip install` 报 “No virtual environment found” | uv 默认要求虚拟环境；先 `uv venv`，或用 `--system`（不推荐日常） |
| 国内下载慢/超时 | 配置 `UV_INDEX_URL` 为清华或阿里镜像；uv **不读** pip.conf |
| `uv run` 自动改了 lock | 不希望自动锁定，用 `uv run --locked`（不一致报错）或 `--frozen`（不检查） |
| `uv sync` 删掉了手动装的包 | 默认精确同步；需要保留多余包时加 `--inexact` |
| 工具装完 `command not found` | `uv tool install` 后未刷新 shell；执行 `uv tool update-shell` 或重启终端 |
| 代理不生效 | 确认 `HTTP_PROXY` / `HTTPS_PROXY` 在当前终端已 `export`；uv 读取的是进程环境变量 |

---

## 九、一句话总结

> **安装用官方脚本，日常用 `uv pip` 替代 pip，项目用 `uv init` + `uv add` + `uv sync` + `uv run` 实现自动锁定与可复现，CLI 工具用 `uvx` 临时跑或 `uv tool install` 持久装，国内用户配 `UV_INDEX_URL` 走镜像，代理场景确保 `HTTP_PROXY`/`HTTPS_PROXY` 在当前 shell 生效。**