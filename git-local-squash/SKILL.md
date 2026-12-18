---
name: git-local-squash
description: This skill should be used when the user asks to squash, compress, or tidy up several local Git commits into one clean commit, such as 压缩本地提交, 合并本地 commit, 整理杂项提交, squash local commits. It only rewrites commits that are solely on the local branch and never includes commits reachable from the tracking upstream/remote. The starting commit is always chosen by the user, defaulting to the oldest local-only commit.
agent_created: true
---

# Git Local Squash

## Overview

压缩本地未推送的杂项提交为一次相对完整的提交。严格边界：只处理当前分支相对 upstream 的本地独有提交（`upstream..HEAD`），绝不把远端提交纳入压缩结果，绝不执行 push / force push。

全部使用 git 原生命令完成。

**依赖环境：无。** 只需要 git 和 shell 自带的 `date` 命令（bash / Git Bash 均内置），不需要 Python、Java 或其他运行时；不需要执行环境检查。

核心流程固定为：**先只读检查 → 先询问用户起点 → 再校验 → 创建备份分支 → 最后重写**。

## Hard Rules

1. 必须先执行下面「只读检查」里的 git 命令，基于真实输出向用户确认起点，不能猜测或默认执行。
2. 起点由用户选择；默认选项是**最早的一个本地独有提交**（即压缩全部本地独有提交）。若用户指定更晚的提交，只压缩 `start..HEAD`，更早的本地提交保持不动。
3. 起点必须出现在 `git rev-list '@{u}..HEAD'` 的输出里；不在列表中的提交一律拒绝。
4. 必须具备已配置的 upstream。没有 upstream、detached HEAD、工作区不干净、没有本地独有提交时，停止并说明原因。
5. 起点不能被 upstream 到达：`git merge-base --is-ancestor <start> '@{u}'` 返回 0 时说明起点已是远端提交，立即中止。
6. 不执行任何远端操作，不 push，不 force push。历史重写只发生在本地。
7. 起点为根提交（没有父提交）时停止，不使用特殊技巧绕过。
8. 重写历史前必须再次向用户确认；用户取消则不做任何改动。
9. **执行压缩前必须先创建备份分支**，格式为 `backup-before-squash-YYYYMMDD`（当天日期），指向压缩前的 HEAD，完整保留压缩前的历史。同名分支已存在时追加 `-2`、`-3` 等后缀，绝不覆盖已有备份。备份分支保留不删除、不 push；需要时可用它恢复。

## Workflow

### 1. 只读检查（git 原生命令）

在目标仓库根目录依次执行，逐项判断：

```bash
# 1) upstream 是否存在（无输出或报错则停止）
git rev-parse --abbrev-ref --symbolic-full-name '@{u}'

# 2) 是否 detached HEAD（有输出才是分支，无输出则停止）
git symbolic-ref --quiet --short HEAD

# 3) 工作区是否干净（输出为空才干净，否则先处理）
git status --porcelain

# 4) ahead / behind，输出格式为 "behind ahead"
git rev-list --left-right --count '@{u}...HEAD'

# 5) 本地独有提交列表，从旧到新
git log --reverse --format='%H %h %s' '@{u}..HEAD'

# 6) 默认起点：最早一个本地独有提交的完整 hash
git rev-list --reverse '@{u}..HEAD' | head -n 1

# 7) merge commit 风险提示（有输出说明范围内有合并提交）
git rev-list --merges '@{u}..HEAD'

# 8) 本地改动统计，用于起草提交信息
git diff --shortstat $(git merge-base '@{u}' HEAD)..HEAD
```

判断规则：

- 第 4 步第二个数字（ahead）为 0 → 没有本地独有提交，停止。
- 第 5 步的输出就是 `commits` 列表；第 6 步的输出就是默认起点。
- 第 7 步有输出时提醒用户：压缩会把 merge commit 展平。
- 任何一步报错，把错误告诉用户并结束，不要绕过检查。

### 2. 先询问用户从哪个版本开始压缩

使用 AskUserQuestion，问题固定为「从哪一个版本开始压缩？」，选项：

1. `默认：从最早的本地独有提交开始` — 压缩全部本地独有提交
2. `指定提交` — 让用户从第 5 步的列表里选一个 hash
3. `取消` — 不做任何改动

把第 5 步的列表（序号、短 hash、subject）展示给用户，方便选择。用户选定后进入下一步校验。

### 3. 校验起点（git 原生命令）

```bash
# 起点必须在本地独有列表内（输出 OK 才合法）
git rev-list '@{u}..HEAD' | grep -Fxq '<start>' && echo OK || echo REJECT

# 起点不能被 upstream 包含（输出 1 才合法，0 表示是远端提交，拒绝）
git merge-base --is-ancestor '<start>' '@{u}'; echo $?

# 起点必须有父提交（无输出说明是根提交，停止）
git rev-parse '<start>^'
```

三项任一不通过，回到第 2 步重新询问或停止。

### 4. 确定提交信息并确认重写

- 用户给出提交信息：直接使用；没给：基于第 8 步统计和提交 subject 草拟一条并让用户确认。
- 展示执行计划：起点、压缩范围、保留的提交、目标提交信息、将被合并的提交数、**备份分支名**。
- 再次询问用户确认；未确认则停止，不做任何改动。

### 5. 创建备份分支并执行压缩（git 原生命令）

```bash
# 1) 记录操作前的 HEAD，失败时用于恢复
git rev-parse HEAD

# 2) 生成备份分支名：当天日期 YYYYMMDD
BACKUP="backup-before-squash-$(date +%Y%m%d)"

# 3) 同名分支已存在则追加 -2、-3 … 后缀，绝不覆盖
if git show-ref --verify --quiet "refs/heads/$BACKUP"; then
  n=2
  while git show-ref --verify --quiet "refs/heads/${BACKUP}-${n}"; do
    n=$((n + 1))
  done
  BACKUP="${BACKUP}-${n}"
fi

# 4) 创建备份分支，指向压缩前的 HEAD（完整保留压缩前历史）
git branch "$BACKUP" HEAD

# 5) 压缩：把 <start>..HEAD 变为一个提交，父提交是 <start>^
git reset --soft '<start>^'
git commit --allow-empty -m '<提交信息>'
```

若 `git commit` 失败，立即恢复，不要留在中间状态（备份分支仍保留）：

```bash
git reset --mixed '<上一步记录的原 HEAD>'
```

### 6. 汇报结果

```bash
git log -1 --format='%h %s'
git rev-parse HEAD^
git status --porcelain
git show-ref --verify --quiet "refs/heads/$BACKUP" && echo "backup: $BACKUP"
```

输出新提交短 hash、subject、父提交、备份分支名，并确认工作区仍然干净。告知用户：可用 `git reset --hard <备份分支>` 回到压缩前状态（这是破坏性操作，由用户自行决定，skill 不主动执行）。不要执行 push；如需推送，由用户自行决定。

## Resources

无外部脚本依赖。全部流程由上述 git 原生命令组成，任何 agent 只要有 git 和 shell 的 `date` 即可执行。
