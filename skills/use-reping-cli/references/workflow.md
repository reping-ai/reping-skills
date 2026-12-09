# 工作流运行（Run）

`reping workflow …` 供工作流执行里的 Agent 推进**工作流运行（Run）**：认领、完成、阻塞、提问、选举、访问申请。这些是只给 Agent 用的隐藏命令，**只认执行凭证**（`--task-token` > `REPING_TOKEN_FILE` > `REPING_TOKEN`），人在终端直接调用会提示只在实际执行里可用。Issue/Run 的实际状态由 Server 的 Engine 计算，CLI 只提交意图。

公共约定：

- 位置参数 `[id]` 是 **Run id**；省略时从执行凭证的 `resource_id` 发现（只接受 `resource_type=workflow_run` 的凭证）。
- `--expected-version` 是 **Run 的版本**（不是 Issue 的版本）；省略时先 `get` 当前 Run 版本。
- `--idempotency-key` 用于安全重试；给出时必须同时给 `--expected-version`，否则自动生成随机键。
- 所有命令都支持 `--output text|json`；`--server URL` 可选。
- 完成/阻塞/等待/选举的结论在临时错误（网络、5xx、不可解析响应）时用同一幂等键有界重试；仍失败时把请求暂存到执行 token 文件旁，Agent 退出后由环境用同一幂等键重放，**不要重复执行**。

## get：读执行视图

```bash
reping workflow get [--output text|json] [id]
```

文本输出当前节点、Attempt、Run 版本与允许出口：

```text
Workflow run <run_id> (run version V, status S, claim status: none|claimed)
Subject: <type> <id>
Stage: <name> (<stage_id>)
Attempt: <attempt_id> (purpose <purpose>, status <status>)
Reply thread: <comment_id> (read replies with `reping issue comments --parent-id <comment_id>`)   # 等待过回复时
Instruction: <...>                                                                                  # decision 节点
Allowed exits:
- target <stage_id> (branch <branch_id>, name <...>, rule: <...> | default)
```

`--output json` 输出 `WorkflowRunTask` 原始结构。主体 Issue 的内容与评论用 `reping issue get|comments`。

## claim：认领当前 Attempt

```bash
reping workflow claim [--expected-version N] [--idempotency-key K] [--output text|json] [id]
```

文本输出 `claimed workflow run <id> (run version V, status S, claim status: claimed)`。

## complete：提交完成意图

```bash
reping workflow complete [--branch ID] [--reason text] \
  [--sub-issue text ...] [--sub-issues '<json>'|@file|@-] [--fork-branch ID=title[=description] ...] \
  [--empty-reason text] [--expected-version N] [--idempotency-key K] [--output text|json] [id]
```

- `--branch` 是 decision 节点的目标 stage id（12 位 base62）；`--reason` 在 decision 节点必填。
- **map 拆解**：`--sub-issues` 传每项子 Issue 的 JSON 数组 `[{"title":"...","description":"..."}]`（内联）、`@sub-issues.json`（文件）或 `@-`（stdin，推荐配合带引号的 heredoc）；`--sub-issue` 是仅标题的旧写法，两者互斥。报告 0 个子 Issue 时用 `--empty-reason` 说明原因。
- **fork 拆解**：`--fork-branch <branch_id>=<title>[=<description>]` 可重复，选择多个分支。
- 文本输出 `completed workflow run <id> (run version V, status S, claim status: ...)`。

## block：阻塞当前 Attempt

```bash
reping workflow block --reason text|- [--expected-version N] [--idempotency-key K] [--output text|json] [id]
```

`--reason` 必填或 `-` 读 stdin。文本输出 `blocked workflow run <id> (...)`。阻塞表示需要外部输入才能继续，不要用它表达失败。

## wait：发评论并交出控制权

```bash
reping workflow wait --comment text|- [--expected-version N] [--idempotency-key K] [--output text|json] [id]
```

在当前节点的讨论线程发一条评论，然后**结束本轮**等人类回复。`--comment` 必填或 `-` 读 stdin，可包含 `reping-question` 块。文本输出：

```text
waiting for a reply on workflow run <id> (run version V, status S, reply thread <comment_id>); end your turn now
```

下一轮先用 `reping workflow get` 拿到 `Reply thread`，再用 `reping issue comments --parent-id <comment_id>` 读取人的回复。

## elect：提交目标选举结果

```bash
reping workflow elect (--winner-type user|agent --winner-id ID | --no-suitable-candidate) \
  --reason text|- [--election-id ID] [--expected-version N] [--idempotency-key K] [--output text|json] [id]
```

- `--winner-type` 与 `--winner-id` 必须成对；`--no-suitable-candidate` 与二者互斥，表示「无合适候选人」——这是正常业务结果，**不以错误退出**。
- `--election-id` 缺省用当前任务的 `target_election`；当前任务没有目标选举时必须显式给出。
- 文本输出 `recorded election for workflow run <id> (...)`。

## access request：申请关联 Issue 的访问

```bash
reping workflow access request --target-issue ID --action read|comments:read|comment:create \
  --reason text|- [--expected-version N] [--idempotency-key K] [--output text|json] [id]
```

- `--target-issue` 与 `--action` 都可重复，一次申请多个资源/动作。
- 需要 `REPING_TOKEN_FILE` 指向可写文件：批准后的新执行凭证**只写入该文件**（`--task-token` 或单独的 `REPING_TOKEN` 无法持久化）。
- 文本输出 `Access request <id>: <outcome> (status S, run version V)` 加若干明细行；批准时追加 `Execution token file updated: <path>`；被拒时提示 `stop now`，不要重试，也不要再执行 complete/block/failure，等待人工决策。
- `--output json` 输出访问响应的原始结构。
