PR（#2）从 `test1` 分支合并到 `master` 分支，目前 `hello.txt` 文件存在冲突。解决这个问题最稳妥的方式就是在本地进行操作，具体有两种主流方法：

### 🔧 方法一：使用 GitHub CLI（最简单，推荐）
如果你安装了 [GitHub CLI](https://cli.github.com/) (`gh`)，只需在终端执行一条命令即可自动拉取该PR并切换到对应分支：
```bash
gh pr checkout 2
```
执行后，你就在本地 `test1` 分支上了，可以跳过下面的拉取步骤，直接进入“**解决冲突**”环节。

