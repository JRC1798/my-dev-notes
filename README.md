# my-dev-notes
# Docker 安装与使用注意事项（双系统 / 代理环境）

## 1. 环境前提：必须使用真实硬盘安装的系统
- **不要在 Live USB / Live 镜像环境中运行 Docker**。
  - Live 环境根文件系统 `/` 通常挂载为 `overlay`（`/cow`），而 Docker 默认存储驱动 `overlay2` 不支持“overlay 套 overlay”，会报 `invalid argument`。
  - 验证命令：`findmnt /` 或 `df -Th /`，正常应为 `/dev/nvme0n1pX` 且类型为 `ext4`。
- 预留足够的磁盘空间（建议 ≥ 20GB 空闲），否则拉取镜像和解压层会失败。
- 双系统安装时，手动分区需将预留的“未分配空间”格式化为 `ext4` 并挂载到 `/`，EFI 分区沿用原 Windows 的，不要格式化。

## 2. 安装 Docker 后配置代理（关键）
Docker 守护进程默认不继承终端的环境变量，必须单独为 systemd 配置代理。

### 配置 systemd 代理
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf > /dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://<代理IP>:<端口>"
Environment="HTTPS_PROXY=http://<代理IP>:<端口>"
Environment="NO_PROXY=localhost,127.0.0.1"
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
