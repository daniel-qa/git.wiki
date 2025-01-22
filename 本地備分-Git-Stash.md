# 本地備分 Git Stash

### 使用 TortoiseGit 进行本地修改的备份（Stash）

**在执行 git stash 时，不需要指定文件，默认会将工作区中所有尚未提交的更改（包括已暂存和未暂存的文件）保存到暂存栈中，并恢复工作区到最近一次提交的状态。**

**如果你只是临时保存当前所有更改，直接使用 git stash 就可以了。**

```
git stash
```

**包含未追踪文件： 如果你希望将未追踪的文件也保存，可以使用 -u 选项：**

```
git stash -u
```


> UI介面的中文名稱: "收藏變更"

**选择 TortoiseGit > Stash Save：**

在右键菜单中选择 TortoiseGit，然后选择 Stash Save。

输入备注（可选）：在弹出的对话框中，你可以选择输入一些备注（例如：保存当前修改）。

保存修改：点击 OK 完成操作。

### 恢复本地修改

右键点击项目文件夹。

**选择 TortoiseGit > Stash List**：在右键菜单中选择 TortoiseGit，然后选择 Stash List，这将显示你保存的所有 Stash 条目。

恢复 Stash：选择你想恢复的 Stash 条目，右键点击它，**选择 Apply Stash 或 Pop Stash 来恢复修改。**

### 总结

**使用 Stash Save 来保存本地修改。**

**使用 Stash List 来查看和恢复这些修改。 这样可以确保你的本地修改不被提交到远程仓库，同时可以在需要时恢复它们。**