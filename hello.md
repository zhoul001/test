PR（#2）从 `test1` 分支合并到 `master` 分支，目前 `hello.txt` 文件存在冲突。解决这个问题最稳妥的方式就是在本地进行操作，具体有两种主流方法：

### 🔧 方法一：使用 GitHub CLI（最简单，推荐）
如果你安装了 [GitHub CLI](https://cli.github.com/) (`gh`)，只需在终端执行一条命令即可自动拉取该PR并切换到对应分支：
```bash
gh pr checkout 2
```
执行后，你就在本地 `test1` 分支上了，可以跳过下面的拉取步骤，直接进入“**解决冲突**”环节。


### 📥 方法二：传统命令行（通用性最强）
如果你没有安装CLI，可以通过以下步骤手动操作：

1.  **切换到源分支**：确保你在 `test1` 分支上。
    ```bash
    git checkout test1
    ```
    *如果本地没有这个分支，可以运行 `git fetch origin` 后，再执行 `git checkout -b test1 origin/test1`。*

2.  **拉取最新的目标分支（`master`）到本地**：
    ```bash
    git fetch origin master
    ```

3.  **将 `master` 分支合并到当前的 `test1` 分支**：
    ```bash
    git merge origin/master
    ```
    执行后，Git 会提示 `hello.txt` 文件有冲突，需要手动解决。

---

### ⚔️ 解决冲突（两种方法通用）
当 Git 提示冲突后，请按以下步骤操作：

1.  **查看冲突文件**：运行 `git status`，在 “Unmerged paths” 下你会看到 `hello.txt` 被标记为 `both modified`。

2.  **打开文件并编辑**：用编辑器打开 `hello.txt`，你会看到类似下面的冲突标记：
    ```text
    <<<<<<< HEAD
    （你当前分支 test1 的代码）
    =======
    （master 分支的代码）
    >>>>>>> origin/master
    ```
    *   `<<<<<<<` 和 `=======` 之间是**你的代码**（`test1` 分支）。
    *   `=======` 和 `>>>>>>>` 之间是**对方代码**（`master` 分支）。

    你需要根据实际逻辑，**删除所有冲突标记（`<<<<<<<`、`=======`、`>>>>>>>`）**，并保留或合并你真正需要的代码，使文件内容恢复为一个正常的、可运行的代码文件。

3.  **标记冲突已解决**：保存文件后，执行以下命令将其标记为已解决：
    ```bash
    git add hello.txt
    ```

4.  **完成合并提交**：运行 `git commit` 来完成本次合并。Git 会自动生成一条类似 “Merge branch 'master' into test1” 的提交信息。
    ```bash
    git commit
    ```

---

### 🚀 推送更新并完成PR
本地冲突解决并提交后，将更新推送到远程 `test1` 分支，PR 页面上的冲突提示就会消失：
```bash
git push origin test1
```
推送成功后，刷新 GitHub 的 PR 页面，冲突应该已经解决，之后就可以正常合并了。

> **⚠️ 注意**：除非你非常清楚自己在做什么（例如使用了 `git rebase`），否则**绝对不要使用 `git push --force`** 这类强制推送命令，它可能会覆盖掉远程仓库上其他人的提交记录。