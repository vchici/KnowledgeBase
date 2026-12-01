# 修改最近一次提交（amend）

## 一句话原理

`git commit --amend` 不是“修改”旧提交，而是**用当前暂存区的内容重新生成一个提交，替换掉 HEAD**。旧提交不会消失，只是没人指向它了（reflog 里还能找到），所以 commit hash 必然变。

## 两种用法

### 只改提交信息

```bash
git commit --amend -m "修正后的提交信息"
```

不带 `-m` 会打开编辑器让你改。

### 把新改动并进上一次提交

```bash
git add <改动的文件>
git commit --amend --no-edit    # --no-edit 沿用原提交信息
```

效果等于“上一次提交漏了东西，补进去”，提交列表里不会多出一条 `fix typo`。

## 典型场景：已 push 的 MR 分支补漏

自己分支上的提交已经推上去、也开了 MR，又发现漏改：

```bash
git add .
git commit --amend --no-edit
git push --force-with-lease
```

- MR 跟的是“源分支”而不是某个固定 hash，分支指针更新后 MR 自动带上新内容，不用重开
- 但历史被重写，平台上可能显示 `force-pushed`，旧的行内评论会变成 outdated，有的仓库还需要重新 approve
- 如果只是加一笔新提交，也不用 force push，评审反而更清楚改了什么——**amend 适合“修正上一次的疏漏”，不适合堆功能**

## 为什么必须强推

amend 之后本地历史和远端分叉：远端还指着旧提交，新提交不在它的历史里，普通 `git push` 会因非快进被拒绝。

```bash
git push --force-with-lease    # 推荐
git push -f                    # 危险，无视远端一切变化
```

`--force-with-lease` 的“租约”看的是你本地的 `origin/<分支>`：远端若还停在你知道的位置才允许覆盖；别人推过新提交、你还没 fetch 时会被拒绝。

注意它只防“你没看到的更新”——如果你先 fetch 了别人的提交再强推，照样会覆盖掉，所以推之前最好看一眼 `git status` 的 ahead/behind。

## 什么时候不能用

| 分支类型 | 能否 amend + 强推 |
|------|------|
| 只有自己在用的 feature/fix 分支 | ✅ 可以 |
| 别人已经基于它开发的分支 | ❌ 会打乱对方历史 |
| main、develop 等共享分支、保护分支 | ❌ 平台通常直接拦截 |
| 已经合入的提交 | ❌ 改它没有意义，要撤销用 [Revert](./Revert.md) |

## 和相邻命令的区别

| 需求 | 做法 |
|------|------|
| 改**最近一次**提交的信息或内容 | `git commit --amend` |
| 改**更早**的某次提交 | `git rebase -i`，见 [Rebase](./Rebase.md) |
| 撤销最近一次提交、改动留在暂存区 | `git reset --soft HEAD~1`，见 [Reset](./Reset.md) |
| 撤销一笔已合入/已推送的提交 | `git revert`，见 [Revert](./Revert.md) |

`amend` 只认 HEAD，一次只能改一笔，这是它比 `rebase -i` 简单的地方。

## 改错了怎么救

```bash
git reflog                     # 找到 amend 前那条记录的 hash
git branch backup <旧hash>      # 先建备份分支，确认无误再删
git reset --hard <旧hash>       # 本分支退回去
```

- 已经强推到远端也一样：找回旧 hash 后重新 `git push --force-with-lease` 推回去
- reflog 默认保留 90 天，只要没执行 `git gc --prune=now` 之类操作，基本都能捞回来，见 [Pull](./Pull.md#但是git-reflog可以救场)

## 几个容易忽略的点

- amend 会刷新提交时间（committer date），作者时间（author date）保留；想连作者时间一起改加 `--date="..."` 或 `--reset-author`
- amend 会连同**暂存区里已有的所有内容**一起打包，提交前先 `git status` 确认没有误 add 的东西
- 空提交也能 amend：先 `git add` 再 amend 就变成了有内容的提交
