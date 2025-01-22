
* [Git 推送正規流程](https://github.com/daniel-qa/git/wiki/Git-%E6%8E%A8%E9%80%81%E6%AD%A3%E8%A6%8F%E6%B5%81%E7%A8%8B)

* [Git Megre 衝突處理](https://github.com/daniel-qa/git/wiki/Git-Megre-%E8%A1%9D%E7%AA%81%E8%99%95%E7%90%86)

* [Git log 紀錄](https://github.com/daniel-qa/git/wiki/Git-log-%E7%B4%80%E9%8C%84)

***

* [手動 merge 遠端分支](https://github.com/daniel-qa/git/wiki/%E6%89%8B%E5%8B%95-merge-%E9%81%A0%E7%AB%AF%E5%88%86%E6%94%AF)

* [手動解決衝突](https://github.com/daniel-qa/git/wiki/%E6%89%8B%E5%8B%95%E8%A7%A3%E6%B1%BA%E8%A1%9D%E7%AA%81)

* [megre時，忽略衝突檔案，並保留目前分支中的程式碼](https://github.com/daniel-qa/git/wiki/megre%E6%99%82%EF%BC%8C%E5%BF%BD%E7%95%A5%E8%A1%9D%E7%AA%81%E6%AA%94%E6%A1%88%EF%BC%8C%E4%B8%A6%E4%BF%9D%E7%95%99%E7%9B%AE%E5%89%8D%E5%88%86%E6%94%AF%E4%B8%AD%E7%9A%84%E7%A8%8B%E5%BC%8F%E7%A2%BC)

* [强制推送](https://github.com/daniel-qa/git/wiki/%E5%BC%BA%E5%88%B6%E6%8E%A8%E9%80%81)

* [先 Stash，再接取最新版本](https://github.com/daniel-qa/git/wiki/%E5%85%88-Stash%EF%BC%8C%E5%86%8D%E6%8E%A5%E5%8F%96%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)

* [Git Merge 操作](https://github.com/daniel-qa/git/wiki/Git-Merge-%E6%93%8D%E4%BD%9C)

* [Git Merge 衝突](https://github.com/daniel-qa/git/wiki/Git-Merge-%E8%A1%9D%E7%AA%81)

* [Visual Studio Git 管理](https://github.com/daniel-qa/git/wiki/Visual-Studio-Git-%E7%AE%A1%E7%90%86)

* [比較分支差異](https://github.com/daniel-qa/git/wiki/%E6%AF%94%E8%BC%83%E5%88%86%E6%94%AF%E5%B7%AE%E7%95%B0)

## Git 提交變更

* 1 . 用另一個資料夾，pull 最新的 code，並且能 build

* 2 . 把修改的檔案放進去資料夾，能 build

```
npm run build
```

* 3 . Coommit, and  Push

* 4 . 查看 git 提交紀錄

## 查看分支樹

TortoiseGit 中查看分支树和合并状况，你可以**使用 Log 和 Graph 功能。**


## 本地備分 Git Stash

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



# [知識庫](https://github.com/daniel-qa/git/wiki/%E7%9F%A5%E8%AD%98%E5%BA%AB)

