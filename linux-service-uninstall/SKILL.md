---
name: linux-service-uninstall
description: 从一台 Linux 服务器卸载一个 systemd 服务但保留部署产物。适用于“卸载服务”“删除 service”“移除 systemd 服务”“停掉并删除某个服务”等场景。严格按顺序执行四步：停服 → disable → 删 unit → daemon-reload；不删除产物、备份目录或其它运维文件。使用 SSH 私钥认证，全程原生 ssh 命令。
agent_created: true
---

# Linux Service Uninstall

## Overview

从单台 Linux 服务器摘除一个 systemd 服务，**保留部署产物**。核心是**按序、不跳步**：systemd 的磁盘文件、内存缓存、开机自启链接三者必须同时清理干净，否则会留下悬空链接或“服务已删却仍能被启动”的隐患。

固定四步，顺序不可调换、不可省略：

1. `systemctl stop '<service>'` — 停掉运行中的进程
2. `systemctl disable '<service>'` — 删除开机自启软链接（必须在删 unit 之前）
3. `sudo rm -f /etc/systemd/system/<service>` — 删除 unit 定义文件
4. `sudo systemctl daemon-reload` — 刷新 systemd 内存缓存

**不删产物、不删** `backup/`、iptables 规则、classpath 依赖库等其它运维资产。产物文件留在原路径，只是普通文件，不再运行、不占端口，便于重新上线或人工排查；需要清理时由用户自行处理。

全部使用 ssh 等原生命令完成。

**依赖环境**：本地需 `ssh`（openssh-client）；远程需 `systemctl`、`rm`，以及免密 `sudo`（第 3、4 步写 `/etc/systemd/system/` 和重载需要）。不需要 Python、Java 或其他运行时。

## 卸载参数

卸载前从用户处收集以下参数，缺一不可。任何一项缺失都先问清楚，不猜测：

| 参数 | 说明 | 示例 |
|---|---|---|
| `host` | 目标主机 `user@ip` | `deploy@192.168.1.10` |
| `service` | systemd 服务名 | `myapp.service` |
| `key` | SSH 私钥路径 | `~/.ssh/id_rsa` |

unit 文件路径固定为 `/etc/systemd/system/<service>`，由 `service` 推导，不单独传参。卸载不涉及产物路径，无需传 `remote_path`；验证只依据 systemd 状态，无需传进程关键字。

## Hard Rules

1. 必须先收集齐全部参数；缺失就问，不猜、不填默认值。
2. 必须先向用户展示完整执行计划（主机、service、unit 路径、将执行的四步），并**明确说明产物与备份目录不会被删除**，等待用户确认后才连接服务器。用户取消则不做任何改动。
3. 只操作 `systemctl` 对 `<service>` 的管理和 `/etc/systemd/system/<service>` 这一个 unit 文件；**不删除任何产物文件**，不碰 `backup/`、`iptables.rules`、classpath 依赖库或任何其它路径，不重启机器，不执行 `rm -rf`。
4. 用 SSH 私钥认证：`ssh -i <key> ...`；禁用密码交互（`BatchMode=yes`），避免卡住。
5. 严格按四步顺序执行，**不跳步、不调换顺序**：尤其第 2 步不能省（否则留悬空自启链接），第 4 步不能省（否则 systemd 内存缓存仍留着该服务）。
6. 任一步失败立即停止，不再执行后续步骤，不反复重试；如实报告失败在第几步、当前服务处于什么状态，并给出恢复或收尾提示。
7. 前置检查发现 service 不存在时直接停止，不做删除。
8. 用 sudo 免密：`sudo -n`；前置检查不通过就停止，不尝试密码交互。
9. 不执行任何 git 操作，不 commit、不 push、不 force push、不重写已推送历史。
10. 全程如实汇报每步结果和最终验证状态。

## Workflow

### 1. 收集参数并展示计划

确认三个参数齐全，展示：

```
主机:         deploy@192.168.1.10
服务:         myapp.service
unit 文件:    /etc/systemd/system/myapp.service
将执行:       stop → disable → 删 unit → daemon-reload
保留内容:     部署产物、backup/、iptables 规则等均不删除
```

用 AskUserQuestion 确认后才进入下一步。

### 2. 前置检查（只读）

```bash
# SSH 可达且认证成功（10 秒超时，禁用密码交互）
ssh -i <key> -o BatchMode=yes -o ConnectTimeout=10 <host> 'echo OK'

# service 存在（有输出才继续）
ssh -i <key> -o BatchMode=yes <host> \
  "systemctl cat '<service>' >/dev/null 2>&1 && echo EXISTS || echo MISSING"

# unit 必须位于 /etc/systemd/system/（系统自带服务不在本 skill 处理范围）
ssh -i <key> -o BatchMode=yes <host> \
  "systemctl show -p FragmentPath --value '<service>'"

# sudo 免密可用（第 3、4 步需要）
ssh -i <key> -o BatchMode=yes <host> "sudo -n true 2>/dev/null && echo SUDO_OK || echo SUDO_FAIL"
```

判断规则：
- `MISSING`（service 不存在）或 `SUDO_FAIL` → 停止并说明原因。
- `FragmentPath` 不以 `/etc/systemd/system/` 开头（例如 `/usr/lib/systemd/system/ssh.service`）→ 说明是**系统自带服务，不在本 skill 处理范围**，立即停止。否则会出现「已 stop + disable，但 unit 删不掉」的中间态，甚至让 ssh 等服务开机无法自启。
- 任一检查报错，把错误告诉用户并结束，不要绕过。

### 3. 依次执行四步

每一步单独执行并检查返回，**失败即停**，不继续后续步骤。

```bash
# 第 1 步：停服
ssh -i <key> -o BatchMode=yes <host> "systemctl stop '<service>'" || { echo "STEP1_FAIL"; exit 1; }

# 第 2 步：取消开机自启（必须在删 unit 之前，disable 需读 unit 文件）
ssh -i <key> -o BatchMode=yes <host> "systemctl disable '<service>'" || { echo "STEP2_FAIL"; exit 1; }

# 第 3 步：删除 unit 定义文件
# 注意：rm -f 对不存在的文件也返回 0，不能只看退出码，必须再确认文件确实没了
ssh -i <key> -o BatchMode=yes <host> \
  "sudo -n rm -f /etc/systemd/system/<service>; \
   if test -e /etc/systemd/system/<service>; then echo UNIT_FILE_STILL_EXISTS; exit 1; else echo UNIT_FILE_GONE; fi" \
  || { echo "STEP3_FAIL"; exit 1; }

# 第 4 步：刷新 systemd 内存缓存（不执行会残留“服务仍存在”的状态）
ssh -i <key> -o BatchMode=yes <host> "sudo -n systemctl daemon-reload" || { echo "STEP4_FAIL"; exit 1; }
```

失败处理（如实报告对应状态，不自动补救）：

| 失败点 | 当前状态 | 给用户的提示 |
|---|---|---|
| STEP1_FAIL | 服务可能仍在运行，未做任何删除 | 检查 `systemctl status '<service>'` 后重试 |
| STEP2_FAIL | 服务已停，unit 和自启链接仍在 | 可 `systemctl start '<service>'` 恢复，或排查 disable 报错 |
| STEP3_FAIL | 服务已停、已 disable，unit 仍在（`UNIT_FILE_STILL_EXISTS`） | 可 `systemctl enable && systemctl start` 恢复；若 unit 在系统目录，说明前置路径检查被绕过 |
| STEP4_FAIL | **unit 已删但 systemd 缓存未刷新**，处于中间态 | 必须手动执行 `sudo systemctl daemon-reload` 收尾 |

### 4. 验证卸载结果

```bash
# unit 定义已不存在
ssh -i <key> -o BatchMode=yes <host> "systemctl cat '<service>' >/dev/null 2>&1 && echo UNIT_STILL_EXISTS || echo UNIT_GONE"

# systemd 已不认识该服务
ssh -i <key> -o BatchMode=yes <host> "systemctl list-unit-files '<service>' --no-legend 2>/dev/null | grep -q '<service>' && echo LISTED || echo NOT_LISTED"

# 服务已不处于 active 状态（unit 已删，systemctl is-active 必然非 0）
ssh -i <key> -o BatchMode=yes <host> "systemctl is-active --quiet '<service>' && echo SERVICE_ACTIVE || echo SERVICE_INACTIVE"
```

期望结果：`UNIT_GONE`、`NOT_LISTED`、`SERVICE_INACTIVE`。任一不符，如实报告残留项，让用户人工介入。

输出：卸载结果、四步执行情况、验证结果、以及保留未动的文件（部署产物、备份目录、iptables 规则等）。不执行任何 git 操作。

## Resources

无外部脚本依赖。全部流程由上述 ssh 原生命令组成，任何 agent 只要有 openssh-client 即可执行。
