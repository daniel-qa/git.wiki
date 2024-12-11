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
* 放弃合并（如果需要）

如果在处理冲突时发现不需要合并，可以放弃合并操作：

```
git merge --abort
```
这会让代码回到合并前的状态。



## 完整操作步骤：

放弃当前的合并状态： 使用以下命令放弃当前的合并过程：

```
git merge --abort
```
确保工作区干净： 检查工作区状态，确保没有其他未提交的更改或冲突文件：

```
git status
```

更新分支到最新状态（可选）： 如果需要从远程获取最新代码，确保本地分支是干净的：

```
git pull origin TPE/Daniel
```
恢复 stash 中的更改： 如果你需要恢复之前用 git stash 保存的内容，可以执行：

```
git stash pop
```


使用 git checkout 强制将所有冲突的文件恢复为 stash 中的版本：

```
git checkout --theirs .
```
