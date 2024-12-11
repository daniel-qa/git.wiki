# 先 Stash，再接取最新版本

如果你已经使用了 git stash 暂存了你的更改，那么可以安全地放弃本地冲突，并重新获取远程的最新代码。以下是操作步骤：

## 步骤 1：放弃本地冲突

首先，强制重置当前分支到远程的最新状态，这会丢弃所有未提交的更改和冲突。

```
git reset --hard origin/TPE/Daniel
```
## 步骤 2：拉取最新代码

接着，执行 git pull 获取远程最新代码。

```
git pull
```

## 步骤 3：恢复暂存的更改

成功同步远程代码后，你可以恢复之前用 git stash 暂存的更改。

```
git stash pop
```

如果在恢复时发现冲突，Git 会提示你具体的冲突文件。手动解决冲突后继续提交即可。

***

## 把最新版本，併入你的開發分支

### 1 .切換回開發分支

```
git checkout feature/my-feature
```

### 2 .合併 develop 分支到開發分支

```
git merge develop
```

