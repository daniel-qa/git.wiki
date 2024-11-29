# Git Merge 衝突

如果需要保留本地更改，建议使用 **提交 或 暂存** 的方法；如果本地修改或未跟踪文件不需要，直接丢弃即可。

***

根据你的需求选择以下方法之一：

## 1. 提交本地更改

如果你希望保留本地的更改，可以先将这些修改提交：

```
git add .
git commit -m "保存本地更改"
git merge remotes/origin/TPE/Daniel
```
## 2. 暂存本地更改

如果不想现在提交本地更改，可以使用 git stash 将这些改动临时存储：

```
git stash
git merge remotes/origin/TPE/Daniel
git stash pop # 合并完成后恢复改动
```
## 3. 移除本地未跟踪文件

如果未跟踪的文件不需要保留，可以删除它们：

```
rm TEAMModelOS/Controllers/Third/XunFeiJYY/XunFeilJYYController.cs
git merge remotes/origin/TPE/Daniel
```

## 4. 丢弃本地更改

如果你确定本地的修改不需要，可以直接丢弃它们：

丢弃修改的文件：

```
git checkout -- TEAMModelBI/ClientApp/src/view/systemConfig/NewMsg/index.vue
git checkout -- TEAMModelOS/ClientApp/public/lang/en-US.js
```
清除未跟踪的文件：

git clean -f

然后重新运行合并命令：

```
git merge remotes/origin/TPE/Daniel
```

## 合并完成后

无论采用哪种方法，合并后都需要验证以下内容：

* 1 .是否有冲突需要解决：git status 查看冲突文件。

* 2 .解决冲突后，继续完成合并：

```
git add .
git commit -m "解决合并冲突"
```
