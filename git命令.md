## 不常用命令

```
   git remote prune origin  # 清除无效的远程追踪分支
```
## git commit 

1. git commit --amend 
    追加提交，替换前一次提交

## git rebase 合并commit

**不要对已经提交到远程仓库的commit执行此命令**

1. 在当前分支，合并多个commit为一个统一的commit
```
      git rebase -i  [startpoint]  [endpoint] 
```
  `[endpoint]`可以省略，即为当前commit id 

2. 终止rebase操作

```
    git rebase --abort
```

## git merge 分支合并



1. 常用命令

```
   git merge --no-ff dev    # 合并分支，而不会将dev的commit 合并进当前分支，(推荐)

   git merge --squash dev    # 合并分支，在dev分支产生一个新的节点来总结dev的所有历史commit，然后再合并如当前分支,执行完之后需要再手动commit

   git merge --abort          # 返回合并前的状态，重置index到HEAD之前的节点

   git pull --rebase        # 合并远程提交，修正提交路线为一条直线
```


## git submodule