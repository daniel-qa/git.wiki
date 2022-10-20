# 常用情景 (已有git clone 版本)

* 查詢 status
```
git status
```
可查出缺少檔案

* 取得刪除檔案 
```
git restore ReadMe.md
```
為缺少 ReadMe.md 檔案的情況

* 查詢哪個分支
```
git branch
```
只有一個的話，為 master
不用特別管理在哪個分支

***



我不想建立任何本地分支。
當然可以。您只需要一個“本地跟蹤分支”，這是一個跟蹤遠端分支的分支，使您可以輕鬆地瞭解專案的最新情況。
試試這個：
```
git checkout master ;# you should have a 'master' branch by default

git pull ;# to get the newest changes from the remote repo

```

* 查詢
```
 查看目前分支
 git branch 
 Git checkout   #切換 branch
```