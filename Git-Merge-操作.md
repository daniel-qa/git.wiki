# Git Merge 操作

# 合併 `develop` 到開發分支的操作指南

## 假設情境
- **開發分支**：`feature/my-feature`
- **目標**：將 `develop` 分支的最新內容合併到 `feature/my-feature`

## 操作步驟

### 1. 切換到開發分支

```bash
git checkout feature/my-feature
```

### 2. 確保本地的 develop 分支是最新的

```
git fetch origin     //從遠端倉庫拉取最新的數據到本地，而不會自動合併或改變你的工作分支
git checkout develop  //換到 develop 分支
git pull origin develop
```

**git pull origin develop 是用來從遠端倉庫（origin）拉取 develop 分支的最新更新並合併到當前分支。**

* 這個命令會執行兩個操作：

1 . 拉取遠端更新（git fetch）：從遠端倉庫下載最新的數據，包括分支、提交和標籤等。

2 . 合併遠端的更改（git merge）：將遠端 develop 分支的更新合併到當前分支。

### 3. 切換回開發分支

```
git checkout feature/my-feature
```
### 4. 合併 develop 分支到開發分支

```
git merge develop
```