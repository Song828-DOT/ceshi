# Git 学习笔记

---

## 🚀 一、第一次上传与获取项目

### 第一次上传项目

```bash
git init
git add .
git commit -m "说明"
git remote add origin <地址>
git push -u origin master
```

### 以后上传

```bash
git add .
git commit -m "说明"
git push
```

---

### 第一次获取项目

```bash
git clone <地址>
```


### 以后同步

```bash
git pull
```

---

# 🧰 二、基础操作

| 命令 | 作用 |
|---|---|
| `git init` | 初始化 Git 仓库 |
| `git add .` | 将修改加入暂存区 |
| `git commit -m '说明'` | 创建一次提交 |
| `git log` | 查看提交记录 |
| `git diff` | 查看工作区中尚未暂存的修改 |
| `git diff --staged` | 查看暂存区与最近一次 commit 的区别 |
| `git stash` | 临时保存当前修改，使工作区恢复干净 |
| `git stash pop` | 恢复最近一次 stash 的修改 |
| `git reset --hard <commitID>` | 版本回退 / 前进 |
| `git checkout <commitID>` | 临时查看旧版本；可切回原分支，执行 git checkout master 就能回到最新版本 |
| `git reflog` | 查看 HEAD / 分支的历史变动，可用于找回误操作丢失的提交 |
| `.gitignore` | 指定不被 Git 管理的文件 |

### 💡 `diff` 与 `stash`


> `diff` = 看“改了什么”  
> `stash` = 把“改到一半的东西先藏起来”

---

# 🌿 三、分支

| 命令 | 作用 |
|---|---|
| `git branch <分支名>` | 创建分支 |
| `git branch` | 查看当前有哪些分支 |
| `git checkout <分支名>` | 切换分支 |
| `git checkout -b <分支名>` | 创建并切换到分支 |
| `git merge <分支名称>` | 将指定分支合并到当前分支 |
| `git branch -d <分支名>` | 删除分支 |

### 🔀 分支合并

在**主分支**上执行：

```bash
git merge <分支名称>
```

意思是：

```text
其他分支
   │
   │ merge
   ▼
主分支
```

---

# 🌐 四、远程仓库推送

| 命令 | 作用 |
|---|---|
| `git remote add <仓库名> <远程仓库地址>` | 关联远程仓库，默认名通常为 `origin` |
| `git remote` | 查看远程仓库名称 |
| `git remote -v` | 查看远程仓库名称 + 地址 |
| `git push <仓库名> <分支名>` | 推送指定分支 |
| `git push -u <仓库名> <分支名>` | 推送并建立默认跟踪关系 |

例如：

```bash
git remote add origin <地址>
git push -u origin master
```

建立跟踪关系后，以后可以直接：

```bash
git push
```

---

# 📥 五、远程仓库拉取

### `git clone`

```bash
git clone <仓库地址>
```

> **第一次获取远程项目**：将远程仓库完整克隆到本地。

---

### `git pull`

```bash
git pull
```

> **日常同步**：获取远程最新变化，并尝试合并到当前本地分支。

---

### `git fetch`

```bash
git fetch
```

> **只获取远程最新提交**，不会直接修改当前工作分支

可以简单理解为：

```text
git fetch + git merge ≈ git pull
```

---

# 🧠 六、核心命令速记

```text
工作区 → 暂存区 → 本地仓库 → 远程仓库
          add       commit       push

远程仓库 → 本地仓库
           pull
```

### 最重要的几个命令

```bash
git add .
git commit -m "说明"
git push
git pull
git clone <地址>
git branch
git merge
git diff
git stash
```

> **Git 的核心逻辑：记录修改 → 保存版本 → 分支管理 → 与远程仓库同步**
