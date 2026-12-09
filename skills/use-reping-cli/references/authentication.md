# 鉴权与配置

`reping` 只有两种凭证：**执行凭证**（Execution JWT，环境为被派单的执行签发）与**个人访问令牌**（PAT，人用 `reping auth login` 保存在本机）。先判断这次调用属于哪一种，再选命令。

## 安装

macOS / Linux 用一键脚本安装：

```bash
curl -fsSL https://app.reping.ai/install.sh | bash
reping version
```

其它平台从下载页 <https://reping.ai/download> 获取对应安装包。

已安装时 `reping version` 输出形如 `reping dev` 或 `reping 1.2.3`。发布构建一律 `CGO_ENABLED=0`。下方示例用 `reping` 表示 PATH 中的二进制。

## 人用登录（PAT）

PAT 绑定一个组织与一个用户，形态以 `sk-rp-v1-` 开头。一次登录对应「一个服务器 + 一个组织」，凭证保存在该服务器目录的 `auth.json`（权限 `0600`）。

```bash
reping auth login                      # 交互式输入（不回显）；或从管道读一行
printf '%s' "$REPING_PAT" | reping auth login
reping auth status                     # 未登录时退出码为 4
reping auth status --output json       # { server, logged_in, user_id, user_name, org_id, org_name, token_hint, logged_in_at }
reping auth logout                     # 只删本机副本；令牌本身仍有效，作废需到 Web 令牌页撤销
```

不带 `--server` 时登录默认服务器 `https://reping.ai`；登录本地/测试服务器时再显式传 `--server http://localhost:3001`。

`--token` 会进入 shell 历史，交互或管道输入更安全。令牌必须以 `sk-rp-v1-` 开头，否则以用法错误（退出码 2）拒绝。登录时会先用 `GET /api/me` 校验令牌，被拒（无效、过期或已撤销）返回退出码 4。

## 凭证解析顺序

调统一 REST API 的命令按以下顺序取凭证（`authmode.Resolve`）：

1. `--task-token`（执行凭证）
2. `REPING_TOKEN_FILE`（文件内容为执行凭证；文件不可读直接报错，不回退）
3. `REPING_TOKEN`（当它是 **JWT 形态**时）
4. `--auth-token`（个人 PAT）
5. `REPING_TOKEN`（当它是 **PAT 形态** `sk-rp-v1-…` 时）
6. 本机登录（`reping auth login` 保存的 PAT）

`reping issue get|comment|comments` 同时接受 `--task-token`（执行凭证）与 `--auth-token`（个人 PAT）。只给 Agent 用的命令（`workflow`、`execution`、`repo`、`conversation` 组与 `issue artifact`）只认执行凭证，人在终端直接调用会提示「只在实际执行里可用」；其中部分命令把 `--auth-token` 保留为 `--task-token` 的隐藏旧别名。

## 执行模式锁定

环境拉起 AI 工具时注入 `REPING_CREDENTIAL_MODE=execution`。这棵进程树里的 `reping` 只认执行凭证：

- `reping auth login|logout|status` 不可用（退出码 4）；
- 任何来源的 PAT（`--auth-token`、PAT 形态的 `REPING_TOKEN`）都被拒绝；
- 拿不到执行凭证直接失败，**不回退**到本机登录。

因此不要在被派单的执行里尝试 `reping auth login`；需要更多权限时应通过 `reping workflow access request` 申请（见[工作流运行](workflow.md)）。

## 服务器地址

地址解析顺序：`--server` > `REPING_SERVER` > 根配置里 `reping daemon start` 用的服务器 > 默认 `https://reping.ai`。

```bash
# 记住一个别名，之后 --server <alias> 即可
reping daemon server add local http://localhost:3001
reping issue list --server local
reping daemon server list
reping daemon server remove local
```

登录只把地址写进该服务器自己的目录（`servers/<主机>/`），不改变 daemon 不传 `--server` 时连接的服务器；根配置的 `server` 只由 `reping daemon start` 决定。测试/本地服务用 `--server http://localhost:3001`，它和默认服务器各有各的登录凭证。

## 数据目录

默认 `~/.reping`，可用 `REPING_HOME` 覆盖。整机级文件在根目录，业务数据按组织隔离：

```text
~/.reping/
├── config.json          # 整机配置（server、auto_update、repos 等）
├── runtimes.json        # 本机运行时（AI 工具）发现结果
├── machine.id           # 机器 id（reping machine id 创建）
├── auth.json            # 默认服务器的人用登录（0600）
├── servers/<主机>/      # 非默认地址的登录与实例
│   ├── config.json
│   ├── auth.json
│   └── logs/daemon-<instance>.log
├── logs/ tools/ run/ locks/
└── org-<org_id>/        # 业务数据
    ├── org.json
    ├── work/<kind>-<agent>-<resource>/
    ├── repo-cache/
    └── chat-artifacts-pending/
```

## 相关环境变量

| 变量 | 作用 |
| --- | --- |
| `REPING_SERVER` | 服务器地址（`--server` 之后、配置之前） |
| `REPING_TOKEN` | 执行凭证（JWT）或个人 PAT，按形态区分 |
| `REPING_TOKEN_FILE` | 执行凭证文件路径（长任务里按 Attempt 刷新） |
| `REPING_CREDENTIAL_MODE` | 设为 `execution` 时锁定为执行模式 |
| `REPING_HOME` | 覆盖数据目录（默认 `~/.reping`） |
| `REPING_WORKDIR` | 本次执行的工作目录（`repo checkout` 落 `repos/` 下） |
| `REPING_CONVERSATION_ID` | 当前会话 id（`conversation` 命令缺省时使用） |
| `REPING_INSTANCE` | daemon 实例名（默认 `default`） |
| `REPING_LAUNCHED_BY_DESKTOP` | 由 Desktop 托管时置 `1`，关闭自更新 |
| `REPING_RELEASE_BASE_URL` | 自更新清单源（默认官方 `https://reping.ai`） |
| `REPING_<KIND>_PATH` | 指定某运行时（如 `REPING_OPENCODE_PATH`）的可执行文件路径 |

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `not logged in to …` | 该服务器没有登录 | `reping auth login --server <地址>` |
| `personal access tokens are not used here` | 在执行模式里用了 PAT | 只能使用环境注入的执行凭证；需要权限走 `workflow access request` |
| `execution token file … is unreadable` | 显式配置的 `REPING_TOKEN_FILE` 不可读 | 修正文件权限/路径，不会静默回退 |
| `missing server URL` | 未给 `--server` 且配置里没有地址 | 传 `--server` 或设置 `REPING_SERVER` |
| `token … 必须重新登录` 类提示 | PAT 被服务端拒绝（过期/撤销） | 到 Web 令牌页重建 PAT 后重新登录 |
