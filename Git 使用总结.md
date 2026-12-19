# Git 使用总结

## 一、Git 基础概念

Git 四个核心区域：

- **工作区（Working Directory）**：存放项目代码的目录。
- **暂存区（Index / Stage）**：通过 `git add` 添加的区域。
- **本地仓库（Local Repository）**：通过 `git commit` 提交的区域。
- **远程仓库（Remote Repository）**：Gitee、GitHub、GitLab 等。

## 二、Git 安装与配置

### 1. 安装 Git

从 Git 官网下载并安装。

### 2. 配置用户名和邮箱

```bash
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

查看配置：

```bash
git config --list
```

## 三、创建仓库

### 1. 初始化本地仓库

```bash
git init
```

适用于本地项目初始化，或需要重新关联远程分支的场景。

### 2. 克隆远程仓库

```bash
git clone 仓库地址
```

示例：

```bash
git clone https://gitee.com/username/repo.git
```

指定分支克隆：

```bash
git clone -b dev 仓库地址
```

## 四、Git 常用命令

### 1. 查看状态

```bash
git status
```

### 2. 添加文件到暂存区

```bash
git add 文件名      # 添加指定文件
git add .          # 添加当前目录所有文件
```

### 3. 提交到本地仓库

```bash
git commit -m "提交说明"
```

提交说明应遵循常用 commit 规范。

### 4. 查看提交历史

```bash
git log             # 查看详细提交记录
git log --oneline   # 单行显示历史记录
```

### 5. 关联远程仓库

```bash
git remote add origin 仓库地址
git remote -v
```

### 6. 推送代码到远程仓库

```bash
git push -u origin master
```

之后可直接：

```bash
git push
```

### 7. 拉取远程代码

```bash
git pull origin master
```

### 8. 分支操作

```bash
git branch 分支名              # 创建分支
git checkout 分支名            # 切换分支
git checkout -b 分支名         # 创建并切换分支
git branch                     # 查看分支
git branch -d 分支名           # 删除本地分支
git push origin --delete 分支名 # 删除远程分支
```

### 9. 合并分支

切换到目标分支后执行：

```bash
git merge 分支名
```

### 10. 回退版本

```bash
git log --oneline
git reset --hard 提交ID
```

### 11. 忽略文件

在项目根目录创建 `.gitignore`：

```bash
node_modules/
target/
*.log
```

## 五、上传代码完整流程

### 第一次上传项目到 Gitee

```bash
git init
git add .
git commit -m "首次提交"
git remote add origin https://gitee.com/username/repo.git
git push -u origin master
```

### 之后更新代码

```bash
git add .
git commit -m "更新说明"
git push
```

## 六、拉取代码完整流程

```bash
git pull origin master
```

## 七、常见问题解决

### 1. 推送报错：`failed to push some refs`

**原因**：远程仓库有新提交，本地落后。

**解决**：

```bash
git pull origin master --rebase
git push
```

强制覆盖不推荐：

```bash
git push -f
```

### 2. 如何免密推送

配置 SSH：

```bash
ssh-keygen -t rsa -C "你的邮箱"
```

将 `id_rsa.pub` 内容添加到 Gitee/GitHub 的 SSH Key。

### 3. 修改上一次提交信息

```bash
git commit --amend -m "新的提交说明"
```

## 八、总结

Git 是开发者必备技能，建议重点掌握：

- 提交：`add`、`commit`
- 分支：创建、切换、删除
- 回退：`reset`
- 合并：`merge`
- 忽略文件：`.gitignore`
- 远程协作：`clone`、`pull`、`push`

多练习、勤总结，才能熟练使用 Git。