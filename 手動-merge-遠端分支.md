# 手動 merge 遠端分支

概念上，就是先保證本地分支和遠端是同步的( commit，或 pull)

再 merge 遠端的分支 ( origin 分支名)

接再來，就是看有沒有衝突要處理


## 1 .更新远端分支的最新内容 (工作分支)

```
git fetch origin
```

## 2 . 合併遠端分支(指主要開發分支)

```
git merge origin/TPE/Daniel
```