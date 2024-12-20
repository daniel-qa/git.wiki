# megre時，忽略衝突檔案，並保留目前分支中的程式碼(即開發中的版本）

如果你想忽略这些冲突文件的改动，并保留当前分支中的代码（即开发中的版本），可以按照以下步骤操作：

## 1. 保留当前分支的版本

使用 git checkout --ours 命令保留当前分支的代码，忽略来自合并分支的更改：

```
git checkout --ours TEAMModelBI/ClientApp/src/view/systemConfig/NewMsg/geos_info.vue
git checkout --ours TEAMModelBI/ClientApp/src/view/systemConfig/NewMsg/new_msg_BatchSelect.vue
```
## 2. 标记冲突文件为已解决

在保留当前分支的版本后，标记文件为已解决：

```
git add TEAMModelBI/ClientApp/src/view/systemConfig/NewMsg/geos_info.vue
git add TEAMModelBI/ClientApp/src/view/systemConfig/NewMsg/new_msg_BatchSelect.vue
```

## 3. 提交合并结果

完成后提交合并结果：

```
git commit -m "Resolve merge conflicts by keeping local changes"
```
## 4. 验证合并状态

运行以下命令确认合并是否完成：

```
git status
```
确保没有剩余冲突或未提交的更改。