# Linux Docker 安装与使用总结（仅官方一键脚本方式）

> 本文只保留 **官方一键脚本安装** 方式。  
> 适合开发机、测试机、快速部署场景；一条命令完成安装，systemd 服务自动配置。

---

## 一、安装前环境检查

### 1.1 支持的操作系统

| 发行版 | 支持版本 |
|---|---|
| Ubuntu | 20.04 / 22.04 / 24.04 LTS |
| Debian | 11 Bullseye / 12 Bookworm |
| CentOS | 7 / 8 / 9 Stream |
| RHEL | 8 / 9 |
| Fedora | 39 / 40 |
| openSUSE / SLES | 15.x |
| Raspberry Pi OS | Bullseye / Bookworm ARM |

> CentOS 7 已于 2024-06-30 停止官方支持，建议迁移到 CentOS Stream 9 或 Rocky Linux 9。

### 1.2 最低硬件配置

| 资源 | 最低要求 | 推荐配置 |
|---|---|---|
| CPU | 1 核 | 2 核+ |
| 内存 | 512 MB | 2 GB+ |
| 磁盘 | 5 GB | 20 GB+ |
| 内核 | Linux 3.10+ | Linux 5.x+ |
| 架构 | x86_64 / ARM64 / ARMv7 | — |

### 1.3 检查系统信息

```bash
cat /etc/os-release        # 发行版名称和版本
uname -r                   # 内核版本，必须 >= 3.10
uname -m                   # 系统架构
free -m                    # 可用内存
df -h /                    # 磁盘剩余空间
```

### 1.4 检查是否已安装 Docker

```bash
which docker
docker --version
systemctl status docker

# Ubuntu/Debian
dpkg -l | grep -i docker

# CentOS/RHEL
rpm -qa | grep -i docker
```

> 如已安装旧版 `docker.io` 或版本过低，建议先卸载干净再重装。

---

## 二、官方一键脚本安装

### 第一步：更新系统并安装 curl

```bash
# Ubuntu / Debian
sudo apt-get update
sudo apt-get install -y curl

# CentOS / RHEL / Fedora
sudo yum update -y
sudo yum install -y curl
```

### 第二步：下载并查看安装脚本（可选但推荐）

```bash
curl -fsSL https://get.docker.com -o install-docker.sh
less install-docker.sh
```

### 第三步：执行安装脚本

```bash
sudo sh install-docker.sh
```

国内服务器可使用阿里云镜像加速：

```bash
sudo sh install-docker.sh --mirror Aliyun
```

脚本会自动完成：

- 识别 Linux 发行版和版本
- 添加 Docker 官方软件源
- 安装 Docker Engine、containerd、Docker CLI
- 启动 Docker 服务并设置开机自启

整个过程约 2~5 分钟，取决于网络速度。

### 第四步：当前用户加入 docker 组

```bash
sudo usermod -aG docker $USER
newgrp docker
```

如果 `newgrp` 不生效，直接重新登录 SSH 会话。

### 第五步：设置开机自启并确认服务

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

---

## 三、安装后验证

### 3.1 基础验证

```bash
docker version
docker info
docker run hello-world
```

看到 `Hello from Docker!` 即安装成功。

### 3.2 拉取镜像并运行容器

```bash
docker pull nginx:latest

docker run -d -p 8080:80 --name mynginx nginx:latest

docker ps
curl http://localhost:8080

docker stop mynginx
docker rm mynginx
```

### 3.3 验证 Docker Compose

```bash
docker compose version

mkdir /tmp/compose-test && cd /tmp/compose-test

cat > docker-compose.yml <<EOF
version: '3.8'
services:
  web:
    image: nginx:alpine
    ports:
      - "9090:80"
EOF

docker compose up -d
docker compose ps
curl http://localhost:9090
docker compose down
cd / && rm -rf /tmp/compose-test
```

### 3.4 配置镜像加速器（国内用户）

```bash
sudo mkdir -p /etc/docker

sudo tee /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker

docker info | grep -A 5 "Registry Mirrors"
```

---

## 四、卸载与升级

### 4.1 Ubuntu / Debian 卸载

```bash
sudo systemctl stop docker docker.socket

sudo apt-get purge -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras

sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

sudo rm -f /etc/apt/sources.list.d/docker.list
sudo rm -f /etc/apt/keyrings/docker.gpg

sudo apt-get update
```

> ⚠️ 删除 `/var/lib/docker` 会清空所有镜像、容器、卷和网络数据，不可恢复。

### 4.2 CentOS / RHEL 卸载

```bash
sudo systemctl stop docker

sudo yum remove -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin

sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd
sudo rm -f /etc/yum.repos.d/docker-ce.repo
```

### 4.3 升级

重新执行安装脚本即可自动升级到最新版：

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl restart docker
```

---

## 五、常见问题速查

| 场景 | 问题 | 处理 |
|---|---|---|
| 脚本安装 | `Could not resolve host: get.docker.com` | 检查 DNS，可临时写入 `nameserver 114.114.114.114` 到 `/etc/resolv.conf` |
| 脚本安装 | 执行卡住/超时 | 国内加 `--mirror Aliyun` |
| 脚本安装 | `docker: command not found` | 检查 `/usr/bin/docker`，执行 `source /etc/profile && hash -r` |
| 任意方式 | `permission denied ... docker.sock` | `sudo usermod -aG docker $USER` 后重新登录，或 `newgrp docker` |
| 验证 | `hello-world` 拉取慢 | 配置镜像加速器后重试 |
| 服务 | `systemctl status docker` 显示 inactive | 执行 `sudo systemctl start docker` |

---

## 六、一句话总结

> 新手和开发测试环境直接用官方脚本：  
> `curl -fsSL https://get.docker.com | sudo sh`  
> 安装后加入 `docker` 组、验证 `hello-world`、国内配置镜像加速器即可。