---
name: linux-artifact-deploy
description: 把本地产物（sh 脚本、jar 包等）安全发布到一台 Linux 服务器并管理 systemd 服务。适用于“发布 jar 到服务器”“部署产物”“更新服务”“新建 service”“上传 sh 并执行”“远程部署回滚”等场景。自动分流：已有对应 service 则备份后重启，无对应 service 则新建服务——unit 可由用户提供，也可选用 skill 自带的默认 unit（按产物扩展名选 jar/sh 模板，按 remote_path 自动填充）。流程为：前置检查 → 备份/建服务 → 上传替换 → 启服验证 → 失败回滚。使用 SSH 私钥认证，全程原生 ssh/scp 命令。
agent_created: true
---

# Linux Artifact Deploy

## Overview

将本地产物安全发布到单台 Linux 服务器并管理 systemd 服务。核心是**安全骨架**：发布前备份、替换后验证、失败必回滚，把“上传一个文件”变成可控、可回滚的发布操作。

**自动分流**：发布前用 `systemctl cat '<service>'` 探测服务——
- **已有 service** → 走「更新」分支：备份旧产物 → 停服 → 替换 → 启服 → 验证 → 失败回滚到旧产物。
- **无 service** → 走「新建」分支：上传产物 → 上传 unit 文件 → `daemon-reload` → `enable` → `start` → 验证 → 失败删除 unit 和产物、完全回到发布前状态。

产物（sh、jar 或其它文件）统一按文件处理：上传到临时名，再原子 `mv` 到目标路径。服务如何启动由 unit 文件里的 `ExecStart` 定义，skill 不解析产物类型。

**unit 来源（仅新建分支）** 二选一：
- **用户提供**：`unit_file` 指向本地 unit 文件，skill **原样上传、不改动内容**。
- **默认 unit**：不提供 `unit_file` 时，询问用户是否使用 skill 自带的默认模板。**按 `artifact` 扩展名自动选模板**：`.sh` 结尾用 `assets/default-sh.service`（`ExecStart=/bin/bash <产物>`），其它用 `assets/default.service`（`ExecStart=/usr/bin/java -jar <产物>`）。两个模板都含 `__SERVICE__` / `__REMOTE_PATH__` / `__REMOTE_DIR__` 三个占位符，上传前用 `remote_path` 等已知参数替换后落盘；都在计划里展示所选模板，由用户确认。其它启动方式（如复杂 classpath）请用自定义 unit。

全部使用 ssh / scp 等原生命令完成。

**依赖环境**：本地需 `ssh`、`scp`（openssh-client）和 shell 的 `date`；远程需 `systemctl`、`mv`、`cp`。新建分支额外需要远程用户有免密 `sudo` 权限（用于写 `/etc/systemd/system/`）。不需要 Python、Java 或其他运行时。

## 发布参数

发布前从用户处收集以下参数，缺一不可。任何一项缺失都先问清楚，不猜测：

| 参数 | 说明 | 示例 |
|---|---|---|
| `artifact` | 本地产物路径 | `./target/app.jar` |
| `host` | 目标主机 `user@ip` | `deploy@192.168.1.10` |
| `remote_path` | 远程部署绝对路径（含文件名） | `/opt/app/app.jar` |
| `service` | systemd 服务名 | `myapp.service` |
| `key` | SSH 私钥路径 | `~/.ssh/id_rsa` |
| `unit_file` | 本地 unit 文件路径（**可选**，仅新建分支用；已有 service 时不需要） | `./deploy/myapp.service` |

备份目录默认为 `remote_path` 同级的 `backup/`，例如 `/opt/app/backup/`。用户可另行指定。

`artifact` 与 `unit_file` 是两个独立参数：`artifact` 上传到 `remote_path`，`unit_file` 原样上传到 `/etc/systemd/system/<service>`。

`unit_file` 不提供时，在新建分支询问用户是否使用默认 unit；用户明确选择默认才用，不擅自假定。默认模板按 `artifact` 扩展名自动选择：`.sh` → `assets/default-sh.service`，其它 → `assets/default.service`。占位符在上传前替换为实际值：

| 占位符 | 替换为 | 示例 |
|---|---|---|
| `__SERVICE__` | `service` | `myapp.service` |
| `__REMOTE_PATH__` | `remote_path` | `/opt/app/app.jar` |
| `__REMOTE_DIR__` | `remote_path` 的目录部分 | `/opt/app` |

## Hard Rules

1. 必须先收集齐参数；确定走新建分支且用户未提供 `unit_file` 时，必须询问「用默认 unit 还是提供自己的」，用户明确选择后才继续，不擅自假定（备份目录除外）。
2. 必须先向用户展示完整执行计划（主机、路径、service、探测到的模式、备份点或 unit 来源、将执行的命令概要），等待用户确认后才连接服务器。用户取消则不做任何改动。
3. 只操作 `remote_path` 指向的文件、其备份目录，以及（新建分支下）`/etc/systemd/system/<service>` 这一个 unit 文件；不碰服务器上其它路径，不重启机器，不执行 `rm -rf`。
4. 用 SSH 私钥认证：`ssh -i <key> ...` / `scp -i <key> ...`；禁用密码交互（`BatchMode=yes`），避免卡住。
5. 上传用临时文件名，再用 `mv` 原子替换目标文件；禁止直接覆盖写入目标路径。
6. 服务探测只认 `systemctl cat '<service>'` 的输出：有输出 = 已有 service，无输出 = 新建；不靠进程或端口猜测。已有 service 时还必须用 `systemctl show -p FragmentPath --value '<service>'` 确认 unit 位于 `/etc/systemd/system/`，系统自带服务（`/usr/lib/systemd/system/` 等）一律停止，不进入更新分支。
7. 更新分支：停服失败则**中止发布、不上传**（产物未动）；启服或验证失败则**必须回滚**到旧产物。
8. 新建分支：上传 unit 用 sudo（免密）；启服或验证失败则**必须回滚**——删除 unit + `daemon-reload`，删除新产物，完全回到发布前状态。
9. 回滚 = 恢复备份产物（更新分支）或删除产物与 unit（新建分支）+ 恢复服务状态；回滚仍失败就停手并如实报告，不反复重试。
10. 备份按时间戳命名，最多保留 5 份，超出删除最旧的；删除备份时只删本 skill 生成的、匹配 `<文件名>.<14位时间戳>` 的文件。
11. 不执行任何 git 操作，不 push、不 force push、不重写已推送历史。
12. 破坏性操作（停服、替换、写 unit、回滚）前必须已获用户确认；全程如实汇报每步结果。

## Workflow

### 1. 收集参数并展示计划

确认参数齐全，展示：

```
主机:       deploy@192.168.1.10
产物:       ./target/app.jar → /opt/app/app.jar
服务:       myapp.service
备份目录:   /opt/app/backup/
模式:       待探测（systemctl cat）
unit 来源:  ./deploy/myapp.service（用户提供，原样上传）/ 默认 unit（待确认）
默认模板:   default-sh.service（.sh）/ default.service（其它）
```

用 AskUserQuestion 确认后才进入下一步。

### 2. 前置检查与模式探测（只读）

```bash
# 本地产物存在
test -f <artifact> && echo OK || echo MISSING

# SSH 可达且认证成功（10 秒超时，禁用密码交互）
ssh -i <key> -o BatchMode=yes -o ConnectTimeout=10 <host> 'echo OK'

# 模式探测：有输出=已有 service，无输出=新建
ssh -i <key> -o BatchMode=yes <host> \
  "systemctl cat '<service>' >/dev/null 2>&1 && echo EXISTING || echo NEW"

# 已有 service 时：确认 unit 真实路径在 /etc/systemd/system/，
# 否则是系统自带服务（/usr/lib/systemd/system/ 等），不在本 skill 处理范围
ssh -i <key> -o BatchMode=yes <host> \
  "systemctl show -p FragmentPath --value '<service>'"

# 远程旧产物存在（首次发布可能没有，允许）
ssh -i <key> -o BatchMode=yes <host> "test -f <remote_path> && echo EXISTS || echo NEW"

# 备份目录可写 / 可创建
ssh -i <key> -o BatchMode=yes <host> "mkdir -p <backup_dir> && test -w <backup_dir> && echo OK"

# 新建分支额外检查：远程 sudo 免密可用
ssh -i <key> -o BatchMode=yes <host> "sudo -n true 2>/dev/null && echo SUDO_OK || echo SUDO_FAIL"

# 新建分支：确认实际使用的 unit 来源文件存在
#   - 用户提供：test -f <unit_file>
#   - 默认 unit：按 artifact 扩展名选模板后 test -f <skill 目录>/assets/<模板>
```

判断规则：
- 模式探测输出 `EXISTING` → MODE=existing；输出 `NEW` → MODE=new。
- MODE=existing 时，`FragmentPath` 必须指向 `/etc/systemd/system/<service>`；指向 `/usr/lib/systemd/system/` 等系统目录说明是系统自带服务，**停止并说明原因，不进入更新分支**（否则会停掉并替换系统服务）。
- MODE=new 时：若用户已提供 `unit_file`，检查该文件存在；若未提供，询问用户是否使用默认 unit——用户选默认则按 `artifact` 扩展名选模板（`.sh` → `assets/default-sh.service`，其它 → `assets/default.service`）并检查存在，用户拒绝则停止。远程 sudo 必须免密。任一不满足，停止并说明原因。
- 任一检查不通过，停止并说明原因。

把探测到的 MODE 和最终计划再向用户确认一次（因为模式决定走哪条分支），确认后才动手。

### 3A. 更新分支（MODE=existing）

#### 3A-1. 备份旧产物

仅当旧产物存在时执行。时间戳格式 `YYYYMMDDHHMMSS`。

```bash
TS=$(date +%Y%m%d%H%M%S)
FILE=$(basename <remote_path>)

# 备份（保留权限与时间戳）
ssh -i <key> -o BatchMode=yes <host> \
  "cp -p <remote_path> <backup_dir>/${FILE}.${TS} && echo BACKUP_OK"

# 清理超过 5 份的旧备份（只删匹配 ${FILE}.<14位时间戳> 的）
# 用 for 循环逐个删，不用 xargs：某些环境（如 Git Bash）下 xargs 会因环境变量过大而失败
ssh -i <key> -o BatchMode=yes <host> \
  "i=0; cd <backup_dir> && for f in \$(ls -1t ${FILE}.[0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9] 2>/dev/null); do i=\$((i+1)); [ \"\$i\" -gt 5 ] && rm -f \"\$f\"; done"
```

记下本次备份文件路径 `${backup_dir}/${FILE}.${TS}`，回滚时要用到。若无旧产物（NEW），跳过备份。

#### 3A-2. 停服 → 上传 → 替换

```bash
# 停服；失败则中止，不上传，如实报告
ssh -i <key> -o BatchMode=yes <host> "systemctl stop '<service>'" || { echo STOP_FAILED; exit 1; }

# 上传到临时文件（与目标同目录，保证同文件系统，mv 才是原子的）
scp -i <key> -o BatchMode=yes <artifact> <host>:<remote_path>.deploy.${TS} || {
  echo UPLOAD_FAILED
  ssh -i <key> -o BatchMode=yes <host> "systemctl start '<service>'"
  exit 1
}

# 原子替换
ssh -i <key> -o BatchMode=yes <host> \
  "mv -f <remote_path>.deploy.${TS} <remote_path> && echo REPLACE_OK" || {
  echo REPLACE_FAILED
  ssh -i <key> -o BatchMode=yes <host> "systemctl start '<service>'"
  exit 1
}
```

停服后若上传或替换失败：产物未变，只需 `systemctl start` 恢复服务，不算进入回滚流程。

#### 3A-3. 启服并验证

```bash
ssh -i <key> -o BatchMode=yes <host> "systemctl start '<service>'" || echo START_FAILED
# START_FAILED → 执行 5A 回滚
# 服务状态验证（最多重试 3 次，每次间隔 2 秒；覆盖 activating 阶段）
VERIFY=FAIL
for i in 1 2 3; do
  if ssh -i <key> -o BatchMode=yes <host> "systemctl is-active --quiet '<service>'"; then
    VERIFY=OK && break
  fi
  [ "$i" -lt 3 ] && sleep 2
done
# VERIFY=FAIL → 执行 5A 回滚
```

### 3B. 新建分支（MODE=new）

#### 3B-1. 上传产物与 unit 文件

```bash
TS=$(date +%Y%m%d%H%M%S)
UNIT_REMOTE="/etc/systemd/system/<service>"
UNIT_LOCAL="/tmp/<service>.unit.${TS}"    # 本地临时文件，仅默认 unit 需要

# 上传产物到临时名，原子落到目标路径（新服务还没跑，无需停服）
scp -i <key> -o BatchMode=yes <artifact> <host>:<remote_path>.deploy.${TS} || { echo UPLOAD_FAILED; exit 1; }
ssh -i <key> -o BatchMode=yes <host> \
  "mv -f <remote_path>.deploy.${TS} <remote_path> && echo REPLACE_OK" || { echo REPLACE_FAILED; exit 1; }

# 准备 unit 文件
if [ -n "<unit_file>" ]; then
  # 用户提供：原样上传，不改动内容
  UNIT_SRC="<unit_file>"
else
  # 默认 unit：按 artifact 扩展名选模板
  case "<artifact>" in
    *.sh) UNIT_TEMPLATE="<skill 目录>/assets/default-sh.service" ;;
    *)    UNIT_TEMPLATE="<skill 目录>/assets/default.service" ;;
  esac
  echo "使用默认模板: $UNIT_TEMPLATE"   # 展示给用户留档
  # 复制模板到临时文件，用 sed 替换占位符
  REMOTE_DIR=$(dirname <remote_path>)
  cp "$UNIT_TEMPLATE" "$UNIT_LOCAL" || { echo UNIT_PREP_FAILED; exit 1; }
  sed -i \
    -e "s|__SERVICE__|<service>|g" \
    -e "s|__REMOTE_PATH__|<remote_path>|g" \
    -e "s|__REMOTE_DIR__|${REMOTE_DIR}|g" \
    "$UNIT_LOCAL"
  # 确认没有残留占位符，避免上传一个起不来的 unit
  grep -q '__[A-Z_]*__' "$UNIT_LOCAL" && { echo UNIT_PLACEHOLDER_LEFT; exit 1; }
  cat "$UNIT_LOCAL"   # 展示最终 unit 内容给用户留档
  UNIT_SRC="$UNIT_LOCAL"
fi

# 上传 unit 文件到远程临时名，sudo 原子落到 /etc/systemd/system/
scp -i <key> -o BatchMode=yes "$UNIT_SRC" <host>:/tmp/<service>.deploy.${TS} || { echo UNIT_UPLOAD_FAILED; exit 1; }
ssh -i <key> -o BatchMode=yes <host> \
  "sudo -n mv -f /tmp/<service>.deploy.${TS} ${UNIT_REMOTE} && sudo -n chmod 644 ${UNIT_REMOTE} && echo UNIT_OK" || {
  echo UNIT_INSTALL_FAILED
  exit 1
}

# 清理本地临时 unit 文件
[ -f "$UNIT_LOCAL" ] && rm -f "$UNIT_LOCAL"
```

记下：本次上传的 unit 路径 `${UNIT_REMOTE}`、远程临时路径 `/tmp/<service>.deploy.${TS}`，回滚时删除。默认 unit 的本地临时文件在上传后即删除。

#### 3B-2. 重载、启用、启动、验证

```bash
# 重载 systemd 配置
ssh -i <key> -o BatchMode=yes <host> "sudo -n systemctl daemon-reload" || echo RELOAD_FAILED
# RELOAD_FAILED → 执行 5B 回滚
# 设置开机自启
ssh -i <key> -o BatchMode=yes <host> "sudo -n systemctl enable '<service>'" || echo ENABLE_FAILED
# ENABLE_FAILED → 执行 5B 回滚
# 启动服务
ssh -i <key> -o BatchMode=yes <host> "sudo -n systemctl start '<service>'" || echo START_FAILED
# START_FAILED → 执行 5B 回滚

# 服务状态验证（最多重试 3 次，每次间隔 2 秒；覆盖 activating 阶段）
VERIFY=FAIL
for i in 1 2 3; do
  if ssh -i <key> -o BatchMode=yes <host> "systemctl is-active --quiet '<service>'"; then
    VERIFY=OK && break
  fi
  [ "$i" -lt 3 ] && sleep 2
done
# VERIFY=FAIL → 执行 5B 回滚
```

### 4. 汇报成功（两分支共用）

```bash
ssh -i <key> -o BatchMode=yes <host> "systemctl is-active '<service>'"
```

输出：发布模式（更新/新建）、发布结果、服务状态（`active` / `inactive` / `failed`）、备份文件路径（更新分支）、unit 路径（新建分支）、是否有临时文件残留。不执行任何 git 操作。

### 5A. 回滚（更新分支：启服/验证失败时）

```bash
# 有旧备份：恢复备份产物
ssh -i <key> -o BatchMode=yes <host> \
  "cp -p <backup_dir>/${FILE}.${TS} <remote_path> && echo RESTORE_OK"

# 重启服务，回到发布前状态
ssh -i <key> -o BatchMode=yes <host> "systemctl restart '<service>'"

# 回滚后再次验证服务状态
ssh -i <key> -o BatchMode=yes <host> "systemctl is-active --quiet '<service>'" && echo ROLLBACK_OK || echo ROLLBACK_FAILED
```

回滚成功：如实报告“发布失败，已回滚到发布前状态”。回滚失败：停手，报告详情，让用户人工介入，不反复重试。

### 5B. 回滚（新建分支：任一步失败时）

```bash
# 先取消开机自启，再删 unit 并重载（disable 需读 unit 文件，必须在 rm 之前）
ssh -i <key> -o BatchMode=yes <host> \
  "sudo -n systemctl disable '<service>' 2>/dev/null; sudo -n rm -f ${UNIT_REMOTE} && sudo -n systemctl daemon-reload && echo UNIT_REMOVED"

# 删除本次上传的产物
ssh -i <key> -o BatchMode=yes <host> "rm -f <remote_path> && echo ARTIFACT_REMOVED"

# 清理可能残留的临时文件
ssh -i <key> -o BatchMode=yes <host> "rm -f /tmp/<service>.deploy.${TS} <remote_path>.deploy.${TS}"

# 确认 unit 与产物均已清除（发布前无此服务）
ssh -i <key> -o BatchMode=yes <host> "systemctl cat '<service>' >/dev/null 2>&1 && echo UNIT_STILL_EXISTS || echo UNIT_GONE"
ssh -i <key> -o BatchMode=yes <host> "test -f <remote_path> && echo ARTIFACT_STILL_EXISTS || echo ARTIFACT_GONE"
```

回滚成功（`UNIT_GONE` 且 `ARTIFACT_GONE`）：如实报告“发布失败，已删除本次新建的 service 和产物，回到发布前状态”。回滚失败：停手，报告详情和残留项，让用户人工介入。

## Resources

无外部脚本依赖。全部流程由上述 ssh / scp 原生命令组成，任何 agent 只要有 openssh-client 即可执行。
