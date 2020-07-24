
### git rebase 合并commit

**不要对已经提交到远程仓库的commit执行此命令 **

1. 在当前分支，合并多个commit为一个统一的commit
```
      git rebase -i  [startpoint]  [endpoint] 
```
  `[endpoint]`可以省略，即为当前commit 

2. 终止rebase操作

```
    git rebase --abort
```
### git submodule