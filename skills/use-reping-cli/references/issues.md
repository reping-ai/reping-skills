# Issue 与评论

`reping issue …` 管理 Issue 及其评论。`list|create|update|delete|get|comment|comments` 调统一 REST API（`/api/rest/v1/issues`），人用 PAT、执行里用执行凭证都可用；`issue artifact` 只在评论触发的执行里有意义，用于声明随回复交付的文件。

所有命令的公共参数：`--server URL`、`--auth-token T`（PAT）、`--output text|json`。`get|comment|comments` 另外接受 `--task-token T`（执行凭证）。Flag 必须写在位置参数之前。

## list：列出 Issue

```bash
reping issue list [--project-id ID ...] [--status S] [--priority P] \
  [--assignee-id ID] [--executor-type T --executor-id ID] \
  [--parent-id ID] [--keyword TEXT] [--page N] [--page-size N] [--output text|json]
```

- 省略 `--project-id` 时返回**可见空间内全部** Issue（含未归项目的）。
- `--project-id` 可重复，用于多项目；`--status`、`--priority`、`--executor-type` 的取值见[字段取值](fields.md)。
- `--executor-type` 与 `--executor-id` 必须成对出现。
- `--page` 从 1 开始，`--page-size` 为 1–100（默认 20）。

文本输出是一张表（`ID NUMBER STATUS PRIORITY EXECUTOR TITLE`），末尾一行 `page N, M per page, T total`；没有匹配时输出 `No issues matched.`。`--output json` 输出 `{ data: [...], pagination: { page, page_size, total } }`。

## get：查看单个 Issue

```bash
reping issue get [--server URL] [--task-token T | --auth-token T] [--output text|json] [id]
```

- 位置参数 `[id]` 是 Issue 的 12 位 base62 标识；**个人 PAT 没有资源绑定，必须显式给出**。执行里省略时从执行凭证的资源绑定发现（`resource_id` / `issue_id` / `wakeup_issue_id`）。
- 文本输出：`Issue <id> #<number> (version V, status S, priority P)` + 标题 + 描述（非空时）+ 两行提示（评论用 `reping issue comments`，工作流节点与 Run 版本用 `reping workflow get`）。
- `--output json` 输出 REST 的 Issue 资源（没有合并的「Issue+评论」结构）。

## create：创建 Issue

```bash
reping issue create --title TITLE (--space-id ID | --project-id ID) [--parent-id ID] \
  [--description TEXT] [--status S] [--priority P] [--assignee-id ID] \
  [--executor-type T --executor-id ID] [--workflow-id ID] [--tags A,B] [--output text|json]
```

- `--title` 必填；`--space-id` 与 `--project-id` 至少给一个。指定 `--parent-id` 时创建子 Issue。
- `--executor-type` 取 `user|agent|squad`，需配 `--executor-id`。
- `--tags` 是逗号分隔的标签 id 列表。
- 文本输出：`created issue <id> (#<number> <title>)`。

## update：修改 Issue

```bash
reping issue update [--title TITLE] [--description TEXT] [--status S] [--priority P] \
  [--assignee-id ID|none] [--executor-type T --executor-id ID|none] \
  [--parent-id ID|none] [--workflow-id ID|none] [--tags A,B] [--version N] <issue-id>
```

- PATCH 语义：**不传的字段不改**。传 `none` 清空可空关联（执行人、父 Issue、工作流）。
- `--tags` 替换整个标签集合。
- `--version` 是乐观锁版本；省略时先 `get` 当前版本再写入。
- 文本输出：`updated issue <id> (#<number> <title>, version V)`。

## delete：删除 Issue

```bash
reping issue delete <issue-id>
```

文本输出 `deleted issue <id>`；`--output json` 输出 `{"deleted":"<id>"}`。

## comment：发表评论

```bash
reping issue comment [--issue-id ID] [--content text|-] [--parent-id ID] \
  [--expected-version N] [--idempotency-key K] [--output text|json] [text]
```

- 评论正文可以放在位置参数、`--content`，或 `--content -` 从 stdin 读取多行；位置参数与 `--content` 互斥。
- `--parent-id` 指定父评论（回复某条评论）。
- `--expected-version` 是 **Issue 的版本**（不是 Run 的版本）；省略时先取当前 Issue 版本。`--idempotency-key` 用于安全重试，若给出则必须同时给 `--expected-version`（否则自动生成随机键）。
- Issue id 省略时从执行凭证发现；个人 PAT 必须用 `--issue-id`。
- 文本输出：`commented on issue <issue> (comment <id>, version V)`；`--output json` 输出评论资源。

## comments：分页读取评论

```bash
reping issue comments [--issue-id ID] [--parent-id ID] [--cursor C] [--output text|json]
```

- 游标分页（不是页码）：`--cursor` 取上一页返回的 `next_cursor`。单页上限 100。
- `--parent-id` 缺省读根线程。
- 文本输出每条评论：`[<id>] <actor_type> (parent <parent>, v<version>)` 换行正文；已删除的评论跳过。还有下一页时追加 `next cursor: <c>`。
- `--output json` 输出 `{ data: [...], next_cursor: "..." | null }`。

## artifact：声明随回复交付的文件

只在**评论触发的执行**里有意义（`issue artifact` 是隐藏命令，`issue artifact` 与 `conversation artifact` 等价）：

```bash
reping issue artifact --path FILE [--name FILENAME]
```

记录「本轮回复要交付的文件」，不立即上传；上传由环境在会话结束时完成。`--name` 缺省用文件名。只能在被派单的执行里使用，否则以用法错误退出。
