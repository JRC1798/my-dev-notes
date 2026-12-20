# HTTP 代理配置总结

> 说明：不存在一个能让所有程序同时生效的“全局代理总开关”。实际配置通常分为：环境变量、特定工具代理。以下按配置方式合并整理 Linux 与 Windows。

## 一、临时设置（仅当前终端会话有效）

### Linux

```bash
export http_proxy=http://ip:port
export https_proxy=http://ip:port
```

取消：

```bash
unset http_proxy
unset https_proxy
```

### Windows CMD

```cmd
set HTTP_PROXY=http://ip:port
set HTTPS_PROXY=http://ip:port
```

查看：

```cmd
echo %HTTP_PROXY%
```

取消：

```cmd
set HTTP_PROXY=
set HTTPS_PROXY=
```

### Windows PowerShell

```powershell
$env:HTTP_PROXY = "http://ip:port"
$env:HTTPS_PROXY = "http://ip:port"
```

查看与取消：

```powershell
echo $env:HTTP_PROXY
Remove-Item Env:HTTP_PROXY
```

> CMD / PowerShell 窗口关闭后，临时设置即失效。

## 二、永久设置

### Linux：写入 Shell 配置文件

可选位置：

1. `/etc/profile`（对所有用户生效）
2. `~/.bashrc`（对当前用户的 bash 生效）
3. `~/.zshrc`（对当前用户的 zsh 生效）
4. `/etc/profile.d/` 下新建 `xxx.sh`（对所有用户生效，推荐）

配置示例：

```bash
export proxy="http://192.168.5.14:8118"
export http_proxy=$proxy
export https_proxy=$proxy
export ftp_proxy=$proxy
export no_proxy="localhost, 127.0.0.1, ::1"
```

写入 `/etc/profile` 后执行：

```bash
source /etc/profile
```

### Windows：设置环境变量

图形界面：

1. 按 `Win + R`，输入 `sysdm.cpl`，回车。
2. 切换到“高级”选项卡，点击“环境变量”。
3. 在“用户变量”或“系统变量”中新建：

| 变量名 | 变量值示例 |
| :--- | :--- |
| `HTTP_PROXY` | `http://127.0.0.1:7890` |
| `HTTPS_PROXY` | `http://127.0.0.1:7890` |
| `NO_PROXY`（可选） | `localhost,127.0.0.1,::1` |

4. 保存后重启所有终端窗口或重启电脑。

PowerShell 脚本方式：

```powershell
[Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://ip:port", "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://ip:port", "User")
```

将 `"User"` 改为 `"Machine"` 可写入系统级变量，需管理员权限。

## 三、特定工具单独配置

### Git（Linux 与 Windows 通用）

设置 HTTP / HTTPS 代理：

```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

查看：

```bash
git config --global --get http.proxy
git config --global --get https.proxy
```

取消：

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

配置位置：

- Linux：`~/.gitconfig`
- Windows：`C:\Users\你的用户名\.gitconfig`

### yum（Linux）

通常设置环境变量后 yum 已能走代理；如需单独配置：

```bash
echo "proxy=http://127.0.0.1:8080/" >> /etc/yum.conf
```

## 四、代理生效验证

Linux：

```bash
curl -I -m 8 https://github.com
```

Windows 新开终端：

```powershell
curl -I -m 8 https://github.com
```

返回 HTTP 状态码（如 `200`）说明当前终端的代理环境变量已对 curl 生效；超时或连接失败时检查代理地址、端口、代理程序是否运行，以及该程序是否读取环境变量。

Git 代理验证：

```bash
git ls-remote https://github.com/JRC1798/my-dev-notes.git
```

能正常列出引用即表示 Git 代理配置可用。

## 五、取消与重置汇总

| 配置方式 | Linux | Windows |
| :--- | :--- | :--- |
| 临时环境变量 | `unset http_proxy https_proxy ftp_proxy no_proxy` | CMD：`set HTTP_PROXY=` `set HTTPS_PROXY=`；PowerShell：`Remove-Item Env:HTTP_PROXY` 等 |
| 永久环境变量 | 删除 `/etc/profile`、`~/.bashrc`、`~/.zshrc` 或 `/etc/profile.d/*.sh` 中对应 `export`，再 `source` | `sysdm.cpl` → 环境变量 → 删除对应变量，重启终端 |
| Git 代理 | `git config --global --unset http.proxy` 和 `--unset https.proxy` | 同左 |
| yum 代理 | 删除 `/etc/yum.conf` 中的 `proxy=...` 行 | 不适用 |