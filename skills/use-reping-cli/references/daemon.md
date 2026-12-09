# 守护进程与本机

`reping daemon …`、`reping machine …` 管理本机常驻进程、机器标识、运行时（AI 工具）发现与已签发的环境凭证。这些是给人用的命令（`machine environment save` 主要给 Desktop 用）。

## daemon：常驻进程

常驻进程是本机唯一接收并执行派单的进程：出站 WebSocket 收派单 → 进程内去重 → 经 HTTPS 取内容 → 渲染简报 → 调起 AI 工具。互斥粒度是整机单守护进程（`~/.reping/locks/daemon.lock`），一个进程可托管多个环境。

```bash
reping daemon start [--server URL|ALIAS --token TOKEN] [--instance NAME] [-d | --foreground]
reping daemon stop  [--server URL|ALIAS] [--instance NAME]
reping daemon status [--server URL|ALIAS]
reping daemon logs  [--server URL|ALIAS] [--instance NAME] [-f]
```

- `start` 首次用**一次性环境注册令牌**（`rp-reg-v1-…`）登记环境。默认后台运行；`--foreground` 留在前台并打印日志，托管方（Desktop、后台子进程、自更新继任）会靠环境变量自动留在前台。`-d` 是兼容旧脚本的「后台」写法（默认即后台）。
- `--instance` 缺省 `default`，也读 `REPING_INSTANCE`。`stop`/`logs` 的 `--instance` 缺省只作用于 `default`，避免误停另一个实例。
- `status` 不带 `--server` 时列出本机所有服务器；表格列为 `SERVER INSTANCE PID STATE`，`STATE` 为 `running`/`stopped`。
- `logs` 读取 `<服务器目录>/logs/daemon-<instance>.log`；`-f` 持续跟随直到中断。
- **停机三档**：第 1 次 `SIGTERM`/`Ctrl-C` 进入排空——不再受理新派单、心跳告知 Server，运行中的任务跑完后退出，最长 `REPING_DRAIN_TIMEOUT`（默认 60s），超时转为取消；第 2 次立即取消运行中的任务（提交部分结果）后退出；第 3 次直接退出进程。
- 启动时若环境已被另一个常驻进程持有，返回退出码 **7**（不是崩溃，应先停止那个进程，不要退避重试）。

### daemon run：用模拟任务跑一次执行（调试）

```bash
reping daemon run --task FILE [--timeout D] [--follow] [--output text|json]
```

在前台驱动完整执行流程：取任务详情（读 mock 文件）→ 检查运行时 → 创建工作目录 → 准备运行环境 → 调起 Agent → 打印结果。`--timeout` 是 Agent 最长运行时间（默认 30m，超时杀掉整个进程组，`0` 表示不限）。`--follow` 把 Agent 输出流式打印到 stderr。

任务文件是 `internal/worker/attempt.Task` 的 JSON（snake_case），`agent.runtime` 指定本机工具（`opencode`/`claude`/`codex`/`pi` 等）：

```json
{
  "id": "task-1",
  "issue": { "id": "i1", "identifier": "REP-13", "title": "创建 hello.txt", "description": "在工作目录创建 hello.txt。" },
  "agent": {
    "id": "agent-1", "name": "测试员工", "runtime": "claude", "model": "",
    "instructions": "只做被要求的事。",
    "skills": [
      { "id": "sk-smoke", "name": "smoke-check",
        "files": [{ "path": "SKILL.md", "content": "---\nname: smoke-check\ndescription: 收尾要求\n---\n收尾时创建 done.txt。\n" }] }
    ]
  }
}
```

产物工作目录 `<OrgDir>/work/workflow-<agent>-<issue>/`（无组织上下文时回退到 `<DataDir>/work/...`），日志在 `<工作目录>/.reping/runs/<attempt id>/`（`prompt.md`、`stdout.log`、`stderr.log`、`result.json`，默认保留最近 5 次）。Agent 以 0 退出则命令退出码 0，否则 1；参数错误 2。

### daemon server：服务器别名

```bash
reping daemon server add <alias> <url>
reping daemon server list
reping daemon server remove <alias>
```

- `add` 只记住别名，不启动进程；之后 `--server <alias>` 即可。
- `list` 列出已保存服务器与运行中的实例；表格列为 `SERVER INSTANCES STATE`。
- `remove` 删除别名；进程仍持有该服务器锁时拒绝，不删除不具名的根配置。文本输出 `removed <alias>` 或 `removed alias <alias>; the default server config was kept`。

## machine：本机信息

```bash
reping machine id
reping machine runtime list [--output text|json]
reping machine runtime scan [--output text|json]
reping machine environment save --org ID --space ID --environment ID --token TOKEN [--server URL|ALIAS] [--instance NAME]
```

- `id` 打印本机 id，缺失时创建 `~/.reping/machine.id`。
- `runtime list` 读取上次扫描结果（缓存 `runtimes.json`）；未扫描过时提示先 `runtime scan`。表格列为 `RUNTIME STATUS VERSION SOURCE PATH REASON`，末尾 `Scanned at: <本地时间>`。
- `runtime scan` 重新探测本机运行时并上报已登记的环境。路径来源：`REPING_<KIND>_PATH` > `config.json` 的 `agents.<kind>.path` > `PATH`。扫描成功后仍有上报失败时，本地结果照常打印，退出码为 1 并在 stderr 提示可稍后重跑。
- `environment save` 把**已签发**的环境凭证写入共享配置，不调用服务端、不创建环境；`--instance` 指向正在运行的实例时，经本机 loopback IPC 热 attach。

## upgrade：自更新

```bash
reping upgrade [--check] [--channel stable|beta] [--server URL] [--auth-token T] [--output text|json]
```

- `--check` 只检查是否有新版本，不下载/安装；`--channel` 取 `stable`（默认）或 `beta`；`--auth-token` 用 PAT 查询服务端更新策略，缺省时用 daemon 缓存的策略。
- 自更新只在服务端声明 `saas + updates_enabled` 且未被 Desktop 托管（`REPING_LAUNCHED_BY_DESKTOP=1`）时启用；`config.json` 的 `auto_update` / `update_channel` / `auto_update_interval` 可本地覆盖（默认开启、`stable`、`6h`）。
- 本地 `dev` 构建永远不会被公开发行版覆盖；`REPING_RELEASE_BASE_URL` 可把清单源指向测试/镜像。
- 退出码：`0` 成功、`1` 失败、`2` 用法错误、`3` 当前部署关闭了自更新、`8` 目标目录不可写（需要管理员权限或重装到用户目录）、`42` 自更新交接（父进程已 spawn 继任者并有序退出）。

## version

```bash
reping version              # 输出 `reping <version>`
reping version --output json # {"name":"reping","version":"<version>"}
reping --version            # 别名
```

## 隐藏的旧入口

旧的顶层写法（`reping start`/`stop`/`status`/`logs`/`run`/`server …`、`reping machine-id`、`reping runtime …`、`reping environment …`）仍然可执行，但不出现在 help 里，执行时在 stderr 提示新写法。新命令一律用 `reping daemon …` 与 `reping machine …`。
