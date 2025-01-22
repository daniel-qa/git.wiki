# Git 推送正規流程

* 1 .在本地創建自己開發的分支 (test 分支)

* 2 .切到共同開發的分支(dep 分支)，並 pull 最新代碼 

* 3 .切回本地開發分支 (test 分支)

* 4 .將 dep 分支， megre 到 test

* 5 .此時 test 分支應該是最新的 

* 6 .切到 dep 分支，再把 test 分支 megre 進來

* 7 .將 dep 分支，push 到 遠端分支

***

### 更新的連續操作順序

* 本地先更新

  pull => megre => commit, push

* 切換分支後的更新

  pull => megre => commit, push

==> **因為相同，標準化操作流程，可以節省決定時間**

***

在切換分支時，順皮 megre ，已確保同步性
