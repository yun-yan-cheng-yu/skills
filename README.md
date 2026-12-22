# skills

一个 WorkBuddy 技能源码库，收集常用的 agent 技能。仓库采用「根目录即技能」的结构：每个顶级目录是一个独立技能，目录名与 `SKILL.md` 里的 `name` 一致。

## 使用方式

本仓库是**源码库**，不会被任何项目自动加载。要用某个技能，需先把它复制到目标位置：

```bash
# 用户级：所有项目可用
cp -r <skill-name>/ ~/.workbuddy/skills/

# 项目级：仅当前工作区可用
cp -r <skill-name>/ <项目>/.workbuddy/skills/
```

各家 agent 的导入方式不同，按需独立执行导入操作。

## 已有技能

| 技能 | 说明 |
|---|---|
| `git-local-squash/` | 把本地独有提交压成一次提交。先只读检查，再询问起点（默认最早的本地独有提交），确认后才重写；只处理 `upstream..HEAD`，绝不纳入远端提交，不执行 push。执行前自动创建 `backup-before-squash-YYYYMMDD` 备份分支。纯 git 原生命令，无外部依赖。 |
| `linux-artifact-deploy/` | 把本地产物（jar、sh 等）发布到一台 Linux 服务器并管理 systemd 服务。自动分流：已有 service 则备份后重启，无 service 则新建。unit 可由用户提供（原样上传），也可用内置默认模板（按 `.sh` 扩展名自动选 jar/sh 模板，按 `remote_path` 填充）。私钥 + `BatchMode`，失败回滚，不碰 git。 |
| `linux-service-uninstall/` | 从 Linux 服务器卸载 systemd 服务但**保留产物**。严格四步：stop → disable → 删 unit → daemon-reload；不删产物、`backup/`、iptables 规则等运维资产。只处理 `/etc/systemd/system/` 下的 unit，系统自带服务一律拒绝。任一步失败即停并报告状态。 |

## 目录结构

```
.
├── AGENTS.md                  # 项目约束（给 agent 看的规则）
├── README.md                  # 本文件
├── _template/                 # 新建技能的初始骨架
│   ├── SKILL.md
│   ├── scripts/
│   ├── references/
│   └── assets/
├── git-local-squash/
│   └── SKILL.md
├── linux-artifact-deploy/
│   ├── SKILL.md
│   └── assets/
│       ├── default.service       # 默认 jar 模板
│       └── default-sh.service    # 默认 sh 模板
└── linux-service-uninstall/
    └── SKILL.md
```

## 新增技能

1. 复制 `_template/` 为一个合法的 hyphen-case 目录名（`^[a-z0-9-]+$`，下划线和中文不合法），并同步修改 `SKILL.md` 的 `name`。
2. 用中文写 `description` 和正文，说明技能做什么、什么时候触发、具体怎么操作。
3. 用不到的 `scripts/` / `references/` / `assets/` 目录直接删掉。
4. 在本文件的「已有技能」表格里补充条目。

更详细的规则见 `AGENTS.md`。
