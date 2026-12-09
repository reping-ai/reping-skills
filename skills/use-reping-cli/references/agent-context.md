# Agent 上下文命令

`reping conversation …`、`reping execution …`、`reping repo …` 都是只给被派单的 Agent 用的隐藏命令，**只认执行凭证**（`--task-token` > `REPING_TOKEN_FILE` > `REPING_TOKEN`）。会话 id、工作目录等由常驻环境在拉起 AI 工具时注入。

## conversation：会话

### reply：回报一条回复

```bash
reping conversation reply --content <text|-> [--conversation-id ID] [--server URL] [--auth-token T]
```

- 在对话任务里把 Agent 的回复写回当前会话，服务端强制 `role=agent`。
- 会话 id 省略时取 `REPING_CONVERSATION_ID`（由环境注入）。
- `--content -` 从 stdin 读取正文（管道/heredoc），只去掉末尾换行，保留内部空白与引号；正文上限 64 KiB。
- **只认个人 PAT**：这条路由执行凭证没有 `reply` scope，被派单的执行里直接拒绝；Agent 的回答由环境在执行结束后回报。
- 文本输出 `posted agent reply to conversation <conv> (message <id>, seq N)`。

### mention：在 Leader 回复里选择 Squad 成员

```bash
reping conversation mention --member-type <agent|user> --member-id ID [--source-message-id ID]
```

记录 Leader 对某个 Squad 成员的结构化选择，不发请求、不启动其它 Agent；runner 在最终回复时统一提交这些记录。`--source-message-id` 用于「转派一条已有请求」。

### artifact：声明交付文件

```bash
reping conversation artifact --path FILE [--name FILENAME]
```

记录「本轮要交付的文件」，环境在最终回复后统一上传（`--name` 缺省用文件名，会附加时间戳生成投递名）。只能在受管对话执行里使用。文本输出 `declared <name> for an upload attempt after the final reply; delivery is not confirmed yet`——**这不代表已投递**。

### pending-artifacts：列出可恢复的暂存文件

```bash
reping conversation pending-artifacts
```

列出本会话上传失败、可恢复的暂存文件（`REPING_CHAT_PENDING_DATA_DIR` + 会话 id + `REPING_CHAT_ARTIFACTS_FILE` 均由环境注入）。只能在受管对话执行里使用。

### save-artifact：把暂存文件保存到本地

```bash
reping conversation save-artifact --id ID --dir DIRECTORY
```

把某个可恢复的暂存文件保存到已存在的绝对目录 `--dir`。

### history：按需读取会话历史

```bash
reping conversation history [--conversation-id ID] [--after-seq N] [--server URL] [--task-token T] [--output text|json]
```

- 会话 id 省略时取 `REPING_CONVERSATION_ID`；`--after-seq` 为非负序号（默认 0），只返回其后的消息。
- 文本输出每条：`[seq N] <sender_type>: <content>`；`--output json` 输出消息数组（缩进 JSON）。

## execution：执行上下文

### triggers：读取本轮触发评论集合

```bash
reping execution triggers [--server URL] [--task-token T] [--output text|json]
```

从执行凭证的 `run_id` 发现本次执行，读取触发它的评论集合。文本输出：

```text
issue <identifier>: <title>
* [<comment_id>] <author>: <content>      # * 标记触发评论
  [<comment_id>] <author>: <content>
```

`--output json` 输出 `{ issue, trigger_comment_id, comments }` 的缩进 JSON。执行凭证无效或过期返回退出码 4。

### wait：等待同源的另一个 Agent

```bash
reping execution wait --source-id ID --depends-on-agent-id ID [--server URL] [--task-token T]
```

在同一个源评论/消息上登记对另一个 Agent 的依赖，服务端校验活动 Run 与触发归属。文本输出 `dependency <status>`，有结果时再打印结果行。

## repo：项目 Git 仓库

项目「来源」里配置的 Git 仓库不预先 clone；需要代码时按需检出。

### list：列出可检出仓库

```bash
reping repo list [--output text|json]
```

文本每行 `<name>\t<url>`；项目没有配置仓库时输出 `This execution's project has no Git repositories configured.`。`--output json` 输出 `{ repositories: [...] }`。

### checkout：检出仓库

```bash
reping repo checkout [--ref <branch|tag|commit>] [--fresh] [--output text|json] <url|name>
```

- 白名单以服务端为准（`GET /api/cli/runs/:run_id/repositories`），只能检出本项目配置的仓库；同一仓库的 https/ssh 写法视为同一个。
- **存储**：裸仓缓存在 `<OrgDir>/repo-cache/<host>/<owner>/<repo>.git`，检出（worktree）落在本次执行工作目录的 `repos/<name>`，分支 `reping/<工作目录名>`，origin 是真实远程，可直接 push。
- **续接**：同一工作目录再次检出时，若已在任务分支、或有未提交改动/未推送提交，则原样保留（只 fetch 远程 refs）。`--fresh` 丢弃未提交内容重来，未推送提交改名保留在 `reping/<…>-<时间戳>`。
- 工作目录来自 `REPING_WORKDIR`；缺省时从当前目录向上找 `<OrgDir>/work/<name>`。
- 文本输出会讲清是「新检出」还是「保留现有检出」（含未提交文件数、未推送提交数），并提示 `git -C <path> push -u origin HEAD` 交付。
- 请求的仓库不在白名单：退出码 5，并列出可用仓库。

## 相关环境变量

| 变量 | 作用 |
| --- | --- |
| `REPING_CONVERSATION_ID` | 当前会话 id（`conversation` 命令缺省时使用） |
| `REPING_WORKDIR` | 本次执行工作目录（`repo checkout` 落 `repos/` 下，必须是绝对路径） |
| `REPING_CHAT_ARTIFACTS_FILE` | 交付文件记录文件（由环境注入） |
| `REPING_CHAT_PENDING_DATA_DIR` | 暂存文件数据目录（由环境注入） |
| `REPING_ISSUE_ARTIFACTS_FILE` / `REPING_ISSUE_ARTIFACT_DIR` | Issue 评论交付文件的记录与目录（由环境注入） |
