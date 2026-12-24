---
title: Git文档
source: "e08aa36e656bd069.txt"
author: ""
tags:
  - 工具
  - Git
  - 版本控制
  - GitHub
  - 团队协作
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 13665
---

# Git文档

> [!abstract] 全文主线
> **Git** 的核心是用 commit、tree、blob 组成不可变对象图，再用 branch、tag、HEAD 等引用指向对象。日常操作围绕三棵树展开：**工作区 → 暂存区 → HEAD**；协作操作则围绕“先同步远端、解决分叉/冲突、再推送”展开。`rebase`、`reset --hard`、`push -f` 都会改写或丢弃历史，必须明确作用域。

> [!warning] 原文质量
> 语料包含命令大小写、长短横线、拼写与概念混淆，例如把 unrelated histories 等同于所有 non-fast-forward。笔记保留原意并显式纠错；截图、地址和部分命令参数已从抽取中缺失。

## 第一部分 本地仓库与对象模型

### GIT的最小配置

#### 1.1 配置user信息

用户名与邮箱写入 commit 元数据，`git log` 会显示作者信息。原文没有保留具体 `git config` 命令。

> [!note] 身份字段
> Git 作者信息用于提交归属，不等同于远程平台登录凭据或提交签名。

#### 1.2 Config的三个作用域

原文只明确：使用 Local 参数时，配置只作用于一个仓库。三个作用域的名称、优先级和完整命令未被抽取。

### 创建Git仓库

#### 2.1 建Git仓库

原文此处只有标题；后文补充初始化命令：

```bash
git init
```

### 工作区和暂存区

Git 管理的基本状态流：

```text
工作区 --git add--> 暂存区 --git commit--> HEAD 所指提交
```

原文命令：

```bash
git add -u
git commit -m <message>
```

> [!warning] `git add -u` 的原文表述不精确
> 原文称它把“所有工作目录中的文件”加入暂存区；更准确的复习重点是它更新已跟踪文件的修改/删除，不能据此认为所有新建未跟踪文件都会加入。

### 重命名被GIT管理的文件

#### 4.1 直接在工作目录中重命名

原文分三步：

```bash
mv readme readme.md
git add readme.md
git rm readme
```

Git 最终从“删除旧路径 + 新增新路径”的变更中识别重命名。

#### 4.2 使用git命令重命名

```bash
git mv readme readme.md
```

一条命令完成工作区重命名并更新暂存区。

### 查看版本历史

#### 5.1 简洁版

> [!info] 原文缺失
> 简洁日志命令未被抽取。

#### 5.2 最近commit

> [!info] 原文缺失
> 限制最近提交数量的命令未被抽取。

#### 5.3 根据之前的commit创建新分支

```bash
git checkout -b temp <commit_id>
```

`commit_id` 可使用足以唯一匹配的缩写。创建后，旧分支与 `temp` 指向各自提交。

#### 5.4 Git log指向当前分支的历史

默认 `git log` 沿当前 HEAD 可达的父提交显示历史；具体命令输出缺失。

#### 5.5 所有分支的历史

```bash
git log --all
```

#### 5.6 树状结构

```bash
git log --all --graph
```

### Gitk

在 Git 仓库中运行：

```bash
gitk
```

- 左下选择 Patch：点击文件后查看 diff。
- 选择 Tree：点击文件后查看完整内容。
- `author` 是原始作者；commit 经 cherry-pick 到另一分支后，`committer` 是执行新提交的人，author 仍可保留原作者。
- `branches` 表示哪些分支包含该 commit。

### .git

#### 7.1 HEAD

`.git/HEAD` 保存当前工作分支的引用，例如指向 `refs/heads/temp`；分离 HEAD 时则直接指向 commit。

#### 7.2 Config

`.git/config` 记录仓库级配置。原文称可直接修改替代 `git config`；手工编辑时要保证语法正确。

#### 7.3 Refs

- `refs/heads/*`：本地分支引用，文件内容是分支最新 commit ID。
- `refs/tags/*`：Tag 引用，可理解为里程碑。
- 分支名 `feature/AAA` 会映射成 `refs/heads/feature/AAA` 的目录层级。

查看对象：

```bash
git cat-file -t <hash_id>
git cat-file -p <hash_id>
```

对 annotated tag：第一次 `-t` 可见类型为 `tag`，`-p` 内容中的 `object <hash_id>` 再指向 commit。

#### 7.4 Objects

`.git/objects` 存放实际对象，`pack` 用于把松散对象打包。

检查过程：

1. 进入某个两字符目录，如 `e8`。
2. 把目录名和文件名拼成完整对象 ID，如 `e87d0f...`。
3. 用 `cat-file -t/-p` 查看类型与内容。
4. 若对象为 tree，其条目记录文件名、模式与下一级对象 hash。
5. `style.css` 对应的对象类型为 blob，`-p` 可见文件内容。

### Commit、tree和blob关系

```text
commit → 根 tree → 子 tree（目录）/ blob（文件内容）
```

| 对象 | 保存内容 |
|---|---|
| commit | 元数据、父提交、根 tree 引用 |
| tree | 某次提交的目录快照，记录文件名与对象 ID |
| blob | 文件内容，不保存文件名 |

内容相同的文件对应相同 blob，Git 只存一份；文件名属于 tree 条目，不属于 blob。

> [!info] 建议复习原书图表：commit/tree/blob 颜色关系图
> 核心结论：分支只是指向 commit 的引用；commit 通过 tree 固化整个目录快照，tree 再按 hash 复用相同 blob。

### 分离头指针的情况

checkout 某个 commit 而不是分支时进入 **Detached HEAD**：

- `git status` 会提示分离状态。
- `git log` 显示 HEAD 未关联任何 branch。
- 此时可试验并提交，但若直接切到别的分支，新 commit 没有分支引用，后续可能难以找回。

> [!warning] 使用边界
> 分离 HEAD 适合可丢弃试验；若提交需要保留，应在切走前创建分支指向它。

### HEAD和Branch的关系

```bash
git checkout -b <new_branch> <based_branch>
```

- HEAD 可指向 branch，也可直接指向 commit。
- 切换分支会更新 HEAD。
- branch 自身也是指向 commit 的可移动引用。
- diff 中可用 HEAD 代替当前 commit。

```bash
git diff <commit1> <commit2>
git diff HEAD HEAD^^^
git diff HEAD HEAD~3
```

`HEAD^^^` 与 `HEAD~3` 都表示沿第一父链向上三代。原文把它们与一般的 `<commit1> <commit2>` 写成“等价”，实际只在比较对象恰为 HEAD 与三代祖先时等价。

### 删除不需要的分支

```bash
git branch -d <branch_name>
git branch -D <branch_name>
git branch -av
```

`-d` 拒绝删除含未合并提交的分支；`-D` 强制删除。原文末尾“珊瑚”是抽取乱码。

> [!warning] 强制删除
> `-D` 可能让未合并 commit 失去分支引用。执行前应用 `git branch -av` / 日志确认历史可回收。

### 查看某次提交的文件

> [!info] 原文缺失
> 本节只有标题，没有保留查看指定 commit 中文件的命令。

## 第二部分 历史改写与三棵树

### 对老旧commit的message进行变更

前提：目标 commit **尚未 push 到远端共享分支**。

1. 要改某个旧 commit，交互式 rebase 的参数取其父提交：

```bash
git rebase -i <parent_commit>
```

2. 在交互列表把目标行 `pick` 改为 `reword`（`r`）。
3. 保存退出后，在下一编辑窗口修改 message。
4. rebase 暂时分离 HEAD，依次重放提交，最后把原分支移动到新提交链。
5. 内容可不变，但被重放 commit 及其后代的 commit ID 都会变化。

> [!warning] 不改共享历史
> rebase 会重写 commit ID。原文明确要求目标历史未推送；集成分支禁止这样操作。

### 把多个连续的commit整理为一个

1. 找到待合并区间第一个 commit 的父提交。
2. 执行：

```bash
git rebase -i <parent_commit>
```

3. 保留第一条为 `pick`。
4. 其余连续提交改为 `squash`（`s`）。
5. 保存后编辑合并提交信息。
6. 合并后的 commit ID 变化，其后代也会因父 ID 变化而重写。

### 把多个间隔的commit整理为一个

原文尝试把第一个和最后一个非连续 commit 合并：

- 对祖先的父提交执行交互式 rebase。
- 因目标祖先未显示，原文描述“手工增加祖先 commit 为 pick，再把最后一个设为 squash”。
- 完成后历史从多条变成两条，并通过 `gitk --all` 看到改写前后两棵树。

> [!warning] 原文步骤风险/缺失
> 交互式 rebase 列表通常由 Git 生成，手工插入不在待办列表中的祖先 commit 可能重复提交。原文没有完整 commit 图与命令，不能机械照做。另称“通过 tag 去删除”旧树也不准确：Tag 是引用，创建 Tag 会保留对象，不会删除旧历史。

### 比较暂存区和HEAD文件的差异

提交前检查已暂存变更：

```bash
git diff --cached
git diff --cached -- <file>
```

`--cached` 比较 index 与 HEAD。

### 比较工作区和暂存区的差异

```bash
git diff
git diff -- <file>
```

默认比较工作区未暂存修改与 index。

### 让暂存区恢复成和HEAD一样

全部取消暂存：

```bash
git reset HEAD
```

原文提到“部分变更”场景，但对应文件参数命令未保留；后文给出 `git reset HEAD <file>`。

### 让工作区的文件恢复为暂存区一样

```bash
git checkout -- <file>
```

> [!warning] 会丢弃工作区修改
> 该命令用暂存区版本覆盖文件，未保存的工作区修改无法从该文件直接恢复。

### 消除最近几次commit

```bash
git reset --hard <commit_id>
git reset --hard HEAD
```

`--hard` 同时移动 HEAD，并把暂存区、工作区恢复到目标提交；目标之后的提交从当前分支丢弃。

> [!warning] 高破坏性命令
> `reset --hard` 会覆盖未提交变更并改写分支指向。原文将其用于“丢弃”，执行前必须确认工作区、暂存区和目标 commit。

### 正确删除文件

使用 `git rm` 同时删除工作区文件并把删除加入暂存区。原文只有“将暂存区的文件删除”的描述，没有完整示例。

## 第三部分 合并、远程与并发协作

### Git Fast-forward

#### 18.1 为什么会出现 Fast-forward 的情况？

原文场景：远端有本地没有的 `LICENSE`，push 被拒绝，需要先 fetch。fetch 后 `gitk` 显示本地与远端各有一棵树。

> [!warning] 原文概念混淆
> 原文把“不是 fast-forward”解释为“两棵树没有共同祖先”。没有共同祖先会触发 `refusing to merge unrelated histories`，只是 non-fast-forward 的特殊情况；有共同祖先但双方都新增提交，同样不是 fast-forward。

**Fast-forward** 的判断关键是：远端当前提交是否为本地待推送提交的祖先。若是，只需移动引用；若不是，需先合并/变基或明确改写远端。

#### 18.2 怎么解决 Fast-forward 的情况

原文列出两种整理分叉方法：merge、rebase。

- 对无共同祖先的两棵树，普通 merge 会报 `refusing to merge unrelated histories`。
- 原文通过 `git merge -h` 查找允许无关历史的参数，随后进入 Vim 编辑 merge message。
- Vim 保存：按 `Esc`，输入 `:wq`。
- merge 后再 push。

> [!info] 原文缺失
> 本节实际 merge 命令没有完整抽取；后文给出参数 `--allow-unrelated-histories`。

> [!info] 建议复习原书图表：fetch 前后两棵版本树
> 核心结论：fetch 只更新远端跟踪引用，不会自动把两条历史合成一条；合并策略必须显式选择。

### Git的备份

备份 Git 历史本质是备份 `.git` 中的对象与引用。原文演示哑协议和智能协议，并使用 `--bare`：只创建仓库数据，不检出工作区源码。

> [!info] 原文缺失
> clone/备份命令和两种协议地址未被抽取。

#### 19.1 将本地变更推送到远端仓库

```bash
git remote -v
git remote add <远端仓库名> <协议地址>
git push --set-upstream <远端仓库名> <分支名>
```

原文把备份远端命名为 `zhineng`。

### 将本地仓库同步到GitHub

1. 本地同时关联 `zhineng` 与 `github` 两个远端。
2. 向 GitHub 推全部分支：

```bash
git push github --all
```

3. `suling`、`temp` 成功，`master` 因远端有独立历史失败。
4. 因远端别名不是默认 `origin`，先取回：

```bash
git fetch <远端仓库别名> <分支名>
```

5. 合并远端跟踪分支：

```bash
git merge <远端仓库别名>/<分支名> --allow-unrelated-histories
```

6. 编辑 merge message，完成后再 push；最终本地与远端 master 指向同一 commit。

> [!warning] 无关历史
> `--allow-unrelated-histories` 只用于确认两份独立初始化历史确实应合并，不能作为所有 push 拒绝的默认修复开关。

### 不同的人在相同分支修改不同文件

协作演练：

1. 两个本地仓库连接同一远端分支，并配置不同 user.name。
2. 本地只有 master，而远端有 `feature/add_git_commands`，基于远端创建本地分支：

```bash
git checkout -b <本地分支名> <远端分支名>
```

3. user1 修改 `readme.md` 并 push。
4. user2 修改 `index.html`，commit 但不 push。
5. user1 又 push 一个提交。
6. user2 push 因 non-fast-forward 被拒。
7. user2 fetch 后显示 `ahead 1, behind 1`，再把远端同名分支 merge 到本地。
8. 两人修改不同文件，自动 merge 后可 push。

> [!warning] 路径抽取错误
> 原文写 `remotes/githubfeature/add_git_commands`，应在远端名与分支名之间核对 `/`。

### 不同的人在相同分支修改相同文件的不同区域

流程与上一节相同；同一文件的修改区间不重叠时，Git 通常可自动 merge。

### 不同的人在相同分支修改相同文件的同一区域

`git pull` 后出现冲突，Git 无法自动合并。手工编辑冲突文件后：

```bash
git add <file>
git commit
```

原文只明确写了“手动 merge，之后 git commit”，`git add` 可从后文冲突流程理解为提交前需标记已解决。

### 同时变更了文件名和内容

user1 重命名文件，user2 未更新而修改旧文件名。user2 push 被拒；原文称执行 `git pull` 后 Git 可自动识别并解决“重命名 + 内容修改”。

> [!warning] 自动合并不是保证
> 语料只描述该案例成功；重命名检测和内容冲突取决于相似度及修改范围，不能泛化为所有同类变更都自动解决。

### 禁止向集成分支执行push -f操作

```bash
git push -f
```

原文复现：本地先 `git reset --hard` 回退到旧 commit，再强推，导致远端后续 commit 从该分支消失。

> [!warning] 集成分支红线
> 强推会覆盖团队共享历史。应通过远端分支保护禁止，不能把本地能执行当作团队允许执行。

### 禁止向集成分支执行变更历史操作

不能对已共享的集成分支执行 rebase 等历史改写。应只对个人尚未 push 的提交整理历史。

## 第四部分 工作流、分支策略与平台协作

### 怎么快速找到感兴趣的开源项目

原文给出三种搜索思路：

1. 在 README 中搜索关键字。
2. 搜索 README 关键字并筛选 star 大于 1000。
3. 用 `filename` 搜索指定文件内容；结果按代码而非仓库展示。

> [!info] 原文缺失
> 查询语法与示例 URL 未被抽取；平台搜索界面也可能随时间变化。

### 怎样选择合适自己团队的工作流

原文开头列出若干场景但名称缺失：有的适合敏捷与特性开关，有的适合长研发周期；有的让 master 集成后直接上线，有的另建 production；也可同时维护多个发布分支。以下是同一节后续保留的 Git 基础与协作规则。

#### 28.1 创建版本库

```bash
git init
git add <file>
git commit -m <message>
```

`git add` 可重复执行，把多个文件/修改加入 index；`git commit` 只提交暂存区内容。

#### 28.2 版本回退

```bash
git log
git reset --hard <commit_id>
git reflog
```

- HEAD 指向当前版本。
- `git log` 找历史 commit。
- 回退后若忘记“未来”commit ID，可用 `git reflog` 查引用移动记录。
- 原文末尾写 `git rest --hard`，是明显拼写错误，应核对为 `git reset --hard`。

#### 28.3 工作区和暂存区

Git 跟踪的是修改而非抽象的“文件”：

```text
第一次修改 → git add → 第二次修改 → git commit
```

commit 只包含第一次已进入暂存区的修改，第二次工作区修改不会自动包含。提交后比较工作区与 HEAD：

```bash
git diff HEAD -- readme.txt
```

#### 28.4 撤销修改

| 场景 | 步骤 |
|---|---|
| 只改工作区，想丢弃 | `git checkout -- <file>` |
| 已加入暂存区，想全部丢弃 | `git reset HEAD <file>`，再 `git checkout -- <file>` |
| 已 commit，尚未 push | 参考版本回退 |

`git checkout -- <file>` 用 index 版本覆盖工作区，无论工作区是修改还是删除。

#### 28.5 删除文件

```bash
git rm <file>
```

已提交文件可从历史恢复，但最近一次 commit 后未保存的工作区修改仍可能丢失。

#### 28.6 添加远程库

```bash
git remote add origin git@server-name:path/repo-name.git
git push -u origin master
git push origin master
```

第一次 `-u` 建立上游关联，之后按需推送最新本地提交。

#### 28.7 从远程库克隆

原文命令：

```bash
git clone git@github.com:michaelliao/gitskills.git
```

#### 28.8 创建与合并分支

分支是轻量指针：创建 dev 只增加一个指针并让 HEAD 指向它；后续提交移动 dev，master 不动。Fast-forward 合并可直接把 master 移到 dev 当前提交。

```bash
git branch
git branch <name>
git checkout <name>
git checkout -b <name>
git merge <name>
git branch -d <name>
```

#### 28.9 解决冲突

当 master 与 feature1 修改同一区域时，Git 标记：

```text
<<<<<<< HEAD
Creating a new branch is quick & simple.
=======
Creating a new branch is quick AND simple.
>>>>>>> feature1
```

手工改成期望内容，标记解决并提交。原文查看图形历史的命令缺少空格，整理为：

```bash
git log --graph --pretty=oneline --abbrev-commit
```

#### 28.10 分支管理策略

- Fast-forward 不生成 merge commit；删除特性分支后，历史上不明显保留分支合并节点。
- 强制普通合并：

```bash
git merge --no-ff <branch>
```

- 原文团队模型：master 稳定、仅发布；dev 持续集成；成员在各自分支工作，再合入 dev，发布时 dev 合入 master。

#### 28.11 Bug分支

未完成工作先暂存现场：

```bash
git stash
git stash list
git stash pop
```

切换到 `issue-101` 修复，合并并删除临时分支，再恢复原工作。

#### 28.12 Feature分支

未合并 Feature 分支若确认丢弃：

```bash
git branch -D <name>
```

#### 28.13 多人协作

标准闭环：

```text
push
  → 若失败则 pull
    → 有冲突则手工解决并 commit
      → 再 push
```

关键命令：

```bash
git remote -v
git push origin <branch-name>
git checkout -b <branch-name> origin/<branch-name>
git branch --set-upstream-to <branch-name> origin/<branch-name>
git pull
```

原文后面又写旧形式 `git branch --set-upstream branch-name origin/branch-name`，两种拼法并存，需按本机 Git 帮助核对。

推送策略：master、dev 需与远端同步；本地 bug 分支通常无需推送；feature 是否推送取决于是否协作。

#### 28.14 Rebase

rebase 可把本地尚未 push 的分叉提交重放成直线历史，降低阅读历史时的三方对比成本。

> [!warning] 适用范围
> “未 push”是关键限定。已经共享的提交被 rebase 后 ID 改变，会迫使其他协作者处理重写历史。

### 如何挑选合适的分支集成策略

原文通过 GitHub 仓库设置与 Insights 比较三种 PR 合并策略。平台界面名称和位置属于原文当时状态。

#### 29.1 Allow merge commits

PR 把 Beijing 合入 base=master，平台生成一个 merge commit；该提交有两个父节点，保留完整分叉拓扑。合并后可删除特性分支。

#### 29.2 Squash and merge

把 Beijing 的三个 commit 合成一个 change set，再作为 master 上的新 commit。历史线性，但若三个 commit 实际属于不同事项，压成一个会损失语义。

#### 29.3 rebase and merge

把特性分支每个 commit 依次重放到 master，得到线性历史。

| 策略 | 主干结果 | 保留分支拓扑 | 保留特性分支提交粒度 |
|---|---|---|---|
| Merge commit | 新增双亲 merge commit | 是 | 是 |
| Squash and merge | 单个线性 commit | 否 | 否 |
| Rebase and merge | 多个线性重放 commit | 否 | 是，但 commit ID 改变 |

### 启用GitHub issue功能跟踪需求和任务

原文流程：在仓库 Settings 启用 Issues，用 New Issue 创建任务，借 Label 和 Filter 管理；可配置默认 Issue Template，模板实际作为仓库文件管理。

> [!warning] UI 时效性
> 菜单位置来自原文，平台当前界面可能变化；核心概念是 Issue、Label、状态筛选和仓库内模板。

### 如何用project管理issue

创建新 Project，输入看板名称并选择模板；完成后把 Issue 关联到 Kanban。具体字段、列与自动化规则未抽取。

### 项目内部怎么实施code review

为集成分支添加保护规则：匹配受保护 branch，并配置必需 Review 人数，使未经评审的代码不能直接 push。

### 团队协作如何做多分支的集成

场景：Beijing 刚合入 master，Shanghai 随即提交 PR，两者基于旧 master 开发，可能冲突。

#### 33.1 GitHub merge PR

- GitHub 报冲突后用 Resolve conflicts。
- 原文观察到平台把 master 合入 Shanghai 以解决冲突。
- 解决后 Shanghai 与 master 形成可继续合并的关系，再完成 PR。

#### 33.2 GitHub Squash PR

- Beijing 的三个 commit 被压成一个后合入 master。
- Shanghai PR 冲突，解决后再 merge。
- Squash 产生的主干 commit 只有一个父节点；普通 merge commit 有来自 master 与特性分支的两个父节点。

#### 33.3 GitHub rebase PR

原文流程：

1. 回退到初始状态，对 Beijing 执行 rebase，三个 commit 依次重放到 master。
2. Shanghai 直接 merge 时冲突，并把 master merge 进 Shanghai；回到 PR 后发现不能继续 rebase。
3. 回退这次 merge。
4. 本地切到 Shanghai，先 fetch 远端 master。
5. 基于 `remotes/origin/master` rebase，逐个解决冲突。
6. 每解决一轮执行：

```bash
git rebase --continue
```

7. 原文 Shanghai 有四个 commit，因此重放时可能连续冲突四次。
8. rebase 后本地历史与远端分支不再 fast-forward，原文使用替代命令强推，但该命令在抽取中缺失。
9. 再创建 PR 合入 master。

> [!warning] 强推缺失
> rebase 后更新远端特性分支通常涉及历史覆盖。原文没有保留具体命令；无论采用何种方式，都不能对集成分支直接 `push -f`，并应确认只影响个人特性分支。

> [!info] 建议复习原书图表：Merge / Squash / Rebase 三种 PR 提交树
> 核心结论：Merge 保留双亲节点，Squash 把特性压成一个单亲提交，Rebase 保留提交粒度但重写每个提交的父链和 ID。

### GitLab核心功能

> [!info] 原文缺失
> 本节只有标题，没有任何 GitLab 功能、命令或截图说明。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 工作区、暂存区、HEAD 三者分别由哪些 diff 命令比较？
> 2. `git add -u` 为什么不能简单理解为加入所有新文件？
> 3. `git mv` 与手工 `mv + add + rm` 的暂存结果有何关系？
> 4. commit、tree、blob 分别保存什么？为什么同内容文件只需一个 blob？
> 5. HEAD、branch、tag 在 `.git/refs` 中如何关联 commit？
> 6. `git cat-file -t/-p` 分别查看什么？如何从 annotated tag 追到 commit？
> 7. Detached HEAD 中提交为何可能“丢失”？怎样在切走前保留？
> 8. `HEAD^^^` 与 `HEAD~3` 表示什么？
> 9. 交互式 rebase 的 `reword`、`squash` 分别做什么？为何后代 commit ID 也变化？
> 10. `git diff`、`git diff --cached`、`git diff HEAD -- file` 的比较对象分别是什么？
> 11. `git reset HEAD`、`git checkout -- file`、`git reset --hard` 各改变哪棵树？
> 12. Fast-forward、普通分叉、unrelated histories 有什么区别？
> 13. fetch 后为何不会自动合并？`--allow-unrelated-histories` 应只在什么场景使用？
> 14. 两人改不同文件、同文件不同区域、同一区域时，合并结果分别怎样？
> 15. 为什么集成分支禁止 `push -f` 和 rebase？
> 16. `git reflog` 如何帮助找回 reset 前的 commit？
> 17. 未完成工作时，如何用 stash 切换去修 Bug 再恢复？
> 18. Merge commit、Squash and merge、Rebase and merge 如何改变提交图与粒度？
> 19. 分支保护与必需 Review 如何阻止绕过 Code Review？
> 20. 多 commit 特性分支 rebase 到新 master 时，为什么可能逐次出现冲突？

## 相关笔记

- **Git**
- **版本控制**
- **暂存区**
- **HEAD**
- **Git对象模型**
- **Commit**
- [[Tree]]
- **Blob**
- **Detached HEAD**
- **Fast-forward**
- **Merge**
- **Rebase**
- **Cherry-pick**
- **Git分支策略**
- **代码审查**
- **GitHub Issues**
- **Kanban**
- **GitLab**
