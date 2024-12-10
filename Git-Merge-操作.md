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
git fetch origin
git checkout develop
git pull origin develop
```

### 3. 切換回開發分支

```
git checkout feature/my-feature
```
### 4. 合併 develop 分支到開發分支

```
git merge develop
```