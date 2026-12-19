# Docker 使用总结

## 一、Docker 安装

Docker 支持 64 位 CentOS 7、CentOS 8 及更高版本。以 CentOS 7 为例，使用官方安装脚本自动安装：

```bash
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
```

查看安装的 Docker 版本：

```bash
docker version
```

## 二、启动 Docker

```bash
systemctl start docker
```

## 三、Docker 代理配置

Docker 代理分为守护进程代理和客户端代理，按需配置。

### 1. 守护进程代理

编辑 `/etc/docker/daemon.json`：

```json
{
  "proxies": {
    "http-proxy": "http://127.0.0.1:7890",
    "https-proxy": "http://127.0.0.1:7890",
    "no-proxy": "localhost,127.0.0.1"
  }
}
```

重启 Docker：

```bash
sudo systemctl restart docker
```

### 2. 客户端代理

编辑 `~/.docker/config.json`：

```json
{
  "proxies": {
    "default": {
      "httpProxy": "http://127.0.0.1:7890",
      "httpsProxy": "http://127.0.0.1:7890",
      "noProxy": "localhost,127.0.0.1"
    }
  }
}
```

验证代理是否生效：

```bash
docker run --rm alpine wget -O - -q http://icanhazip.com
```

返回代理出口 IP 即表示生效。

## 四、镜像源配置

编辑 `/etc/docker/daemon.json`，与代理配置合并：

```json
{
  "registry-mirrors": [
    "https://你的阿里云ID.mirror.aliyuncs.com",
    "https://docker.m.daocloud.io"
  ],
  "proxies": {
    "http-proxy": "http://127.0.0.1:7890",
    "https-proxy": "http://127.0.0.1:7890",
    "no-proxy": "localhost,127.0.0.1"
  }
}
```

> 阿里云加速地址需登录阿里云容器镜像服务控制台获取，不要直接抄别人的地址。

重启 Docker 使配置生效：

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

验证镜像源：

```bash
docker info | grep -A 5 "Registry Mirrors"
```

## 五、Docker 常用命令

### 1. 镜像命令

#### 列出本地镜像

```bash
docker images
```

参数说明：

- `REPOSITORY`：镜像的仓库源
- `TAG`：镜像标签
- `IMAGE ID`：镜像 ID
- `CREATED`：镜像创建时间
- `SIZE`：镜像大小

> 同一仓库源可以有多个 TAG，代表不同版本。使用 `REPOSITORY:TAG` 定义不同镜像。不指定版本标签时，默认使用 `latest`。

#### 查询镜像

```bash
docker search 镜像名
```

示例：

```bash
docker search redis
```

#### 下载镜像

```bash
docker pull 镜像名
```

示例：

```bash
# 默认下载最新版本
docker pull redis

# 下载指定版本
docker pull redis:4.0.1
```

#### 删除镜像

```bash
docker rmi 镜像名或镜像ID
```

示例：

```bash
docker rmi redis
```

### 2. 容器命令

#### 新建并启动容器

前提是对应镜像已存在。一个镜像可以创建多个容器。

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

常用 OPTIONS：

- `--name="容器新名字"`：为容器指定名称
- `-d`：后台运行容器，并返回容器 ID
- `-i`：以交互模式运行容器，通常与 `-t` 同时使用
- `-t`：为容器重新分配一个伪输入终端，通常与 `-i` 同时使用
- `-P`：随机端口映射
- `-p`：指定端口映射，格式包括：
  - `ip:hostPort:containerPort`
  - `ip::containerPort`
  - `hostPort:containerPort`
  - `containerPort`

示例：以 centos 镜像创建名为 `centostest005` 的容器，后台运行：

```bash
docker run -itd --name centostest005 centos /bin/bash
```

列出当前所有正在运行的容器：

```bash
docker ps
```

#### 停止容器

```bash
docker stop 容器ID或容器名
```

容器 ID 可通过 `docker ps` 查看。

#### 删除已停止的容器

```bash
docker rm 容器ID
```

#### 启动容器

前提是已经根据镜像创建过容器，只是暂时未启动：

```bash
docker start 容器ID或容器名
```

#### 进入已运行的容器

方式一：`exec`

```bash
docker exec -it 容器ID /bin/bash
```

`exec` 会在容器中打开新的终端，并可以启动新的进程。因为是新终端，用 `exit` 退出不会导致容器停止。

方式二：`attach`

```bash
docker attach 容器ID
```

`attach` 直接进入容器启动命令的终端，不会启动新的进程。

- 如果进入前台交互式启动容器，用 `exit` 退出会导致容器停止。
- 用 `ctrl+p+q` 退出不会导致容器停止。
- 如果进入后台守护式启动容器，不仅无法进行交互，并且 `ctrl+c` 会导致守护式进程停止。

> 工作中一般使用 `docker run -d image:tag /bin/bash` 启动容器，再通过 `docker exec -it 容器ID /bin/bash` 进入，最为安全可靠。

#### 退出容器的方法

- `exit`：`run` 进入容器后，`exit` 退出，容器停止。
- `ctrl+p+q`：`run` 进入容器后，`ctrl+p+q` 退出，容器不停止。