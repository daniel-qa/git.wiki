* git fetch 和 Pull 的差異
```
git fetch 只下載遠端更新，不會影響你的工作目錄。
git pull 下載並合併遠端更新，直接影響本地代碼。
```

* git 同步

```
在 Git 中，"同步"一般指的是保持本地和遠端倉庫的更新一致，通過 git pull 和 git push 操作來實現。
```

* 創建分支

  假設你現在在 dev 分支，並想創建一個新的分支 feature-xyz，操作會是：
  
```
# 確認當前分支
git branch

# 創建並切換到新分支
git checkout -b feature-xyz

# 推送到遠端
git push -u origin feature-xyz
```

* 切換分支

```
git checkout develop
```
* 推送修改

使用 git add <folder-path> 添加資料夾。
使用 git commit 提交更改。
使用 git push 推送到遠端。

這樣，你就可以將整個資料夾推送到遠端儲存庫，並將其納入版本控制。

* 設置上游分支

  使用 **git push --set-upstream 命令來設置遠端分支為 TPE/Daniel 的上游分支**：

```
git push --set-upstream origin TPE/Daniel
```
這個命令會將本地的 TPE/Daniel 分支推送到遠端 origin，並將該分支與遠端的 TPE/Daniel 分支建立關聯。

**以後可以直接使用 git push 和 git pull，而不需要每次指定遠端分支**。

* 推送更改

設置了上游分支之後，你可以直接使用以下命令來推送更改：
```
git push
```


* [列出版本差異](https://github.com/daniel-qa/git/wiki/%E5%88%97%E5%87%BA%E7%89%88%E6%9C%AC%E5%B7%AE%E7%95%B0)

***
## [取得 Git 儲存庫](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)

您通常透過以下兩種方式之一取得 Git 儲存庫：

* 1.您可以取得**目前不受版本控制的本機目錄**，並將其**轉換為 Git 儲存庫**，或者

* 2.您可以**從其他地方複製現有的 Git 儲存庫**。





## 推送本地倉庫至遠端倉庫

```
git push -u origin master
```
git push -u origin master 是一个常见的 Git 命令，用于将本地的 master 分支推送到远程仓库（通常称为 origin）并建立跟踪关系

* GIT 新增檔案 
```
git add <filename.ext>
git add a.txt    
git add .
小數點 ( . ) 代表目前目錄，會把所有尚未版控的檔案 (Untracked files) 加入到 Git 的追蹤清單中，這些檔案 Git才會 進行版控。
```

* 提交變更 ( 將 Git 狀態中所有異動的部分送進 Repository )
```
git commit
git commit -m "<要留下的版本紀錄訊息>"
提交變更一定要填寫紀錄，所以會自動開啟 Notepad ( 或 vim ) 讓你輸入紀錄，輸入完儲存並關閉 Notepad，就會自動提交變更完成。
```
* 上傳變更

```
git push  
```
上傳變更至 remote 的 git hub Repository


## git restore

* 把當前目錄全部還原 (還原至最新 pull 的版本)
```
git restore ./   
```
不存在 git 的目錄, 或檔案，不會刪除

如果是在 git 紀錄中的目錄或檔案，則會復原

## git pull
* 拉取最新版本
```
git pull
```
如果已經有 Modify 的檔案，則會保留
(保留本地的修改紀錄)

## git checkout
* 切換分支
```
git checkout master
```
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
# 觀念補充
https://blog.csdn.net/Sweet_19BaBa/article/details/111950384
```
# git checkout
## 切换与创建分支
git checkout <branch_name >：  切换分支
git switch <branch_name>： 切换分支
git checkout -b <branch_name>： 创建并切换至分支
git switch -c <branch_name>： 创建并切换至分支
git checkout -b <branch_name>origin/<branch_name>： 在本地创建和远程分支对应的分支，本地和远程分支的名称最好一致

# 还原工作区
git checkout –- <file_name>： 丢弃工作区的修改，并用最近一次的commit内容还原到当前工作区（对文件中内容的操作，无法对添加文件、删除文件起作用）
命令git checkout -- readme.txt意思就是，把readme.txt文件在工作区的修改全部撤销，这里有两种情况：
1、是readme.txt自修改后还没有被放到暂存区，现在，撤销修改就回到和版本库一模一样的状态；
2、是readme.txt已经添加到暂存区后，又作了修改，现在，撤销修改就回到添加到暂存区后的状态。
总之，就是让这个文件回到最近一次git commit或git add时的状态。
git checkout HEAD^  <file_name>： 将指定commit提交的内容(HEAD^表示上一个版本)还原到当前工作区
git checkout <branch_name> – <file_name>：  将指定分支的指定提交内容还原到当前分支工作区

# git restore
git restore --staged  <file_name>： 将暂存区的修改重新放回工作区（包括对文件自身的操作，如添加文件、删除文件）
git restore <file_name>：丢弃工作区的修改（包括对文件自身的操作，如添加文件、删除文件）

# git reset
git reset HEAD <file_name>： 丢弃暂存区的修改，重新放回工作区，会将暂存区的内容和本地已提交的内容全部恢复到未暂存的状态，不影响原来本地文件(相当于撤销git add 操作，不影响上一次commit后对本地文件的修改) （包括对文件的操作，如添加文件、删除文件）
git reset –hard HEAD： 清空暂存区，将已提交的内容的版本恢复到本地，本地的文件也将被恢复的版本替换（恢复到上一次commit后的状态，上一次commit后的修改也丢弃）

```
