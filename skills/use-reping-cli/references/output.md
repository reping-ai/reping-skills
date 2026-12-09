# 输出与分页

所有资源命令都支持 `--output text|json`（`version`、`auth status` 等只有 `text|json` 两种）。默认 `text` 给人看，`json` 给脚本用；凭据、诊断和用法错误一律写到 stderr。

## text：人类可读

- **列表**用圆角框线表格（Lip Gloss `RoundedBorder`，表头加粗，行间带分割线）。列宽按终端显示宽度计算，中文占两列。
- 表格后跟一行分页摘要：`page <page>, <size> per page, <total> total`。
- 空结果给固定提示，如 `No issues matched.` / `No spaces found.` / `No projects matched.` / `No artifacts found.`。
- 写命令给一行结论，如 `created issue <id> (#<number> <title>)`、`updated project <id> (<name>)`、`deleted space <id>`。
- 管道、重定向和 `NO_COLOR` 下自动去掉 ANSI 颜色，脚本拿到纯文本。
- **评论**（`issue comments`）与**评论线程**不是表格，每条一段：`[<id>] <actor_type> (parent <parent>, v<version>)` 换行正文；还有下一页时追加 `next cursor: <cursor>`。

## json：稳定结构

`--output json` 把服务端返回值**原样**编码到 stdout（字段名 snake_case），不做二次包装。常见形状：

| 命令 | JSON 形状 |
| --- | --- |
| `issue list` | `{ "data": [...], "pagination": { "page", "page_size", "total" } }` |
| `space list` / `project list` / `artifact list` | `{ "data": [...], "pagination": {...} }` |
| `issue get` / `issue comment` | 单个 Issue / 评论资源 |
| `issue comments` | `{ "data": [...], "next_cursor": "..." \| null }` |
| `issue delete` / `space delete` / `project delete` / `artifact delete` | `{ "deleted": "<id>" }` |
| `auth status` | `{ "server", "logged_in", "user_id", "user_name", "org_id", "org_name", "token_hint", "logged_in_at" }` |
| `version` | `{ "name": "reping", "version": "..." }` |
| `execution triggers` | `{ "issue", "trigger_comment_id", "comments" }`（缩进） |
| `conversation history` | 消息数组（缩进） |
| `repo list` | `{ "repositories": [...] }` |

REST 响应里关联资源（`space`、`project` 等）形如 `{ "id": "...", "url": "..." }`；可空关联（执行人、父 Issue、工作流）为 `null`。时间字段是 RFC3339 UTC 字符串。

## 分页

两种模型，不要混用：

- **页码分页**（`issue list`、`space list`、`project list`、`artifact list`）：`--page` 从 1 开始，`--page-size` 为 1–100（默认 20）。用返回的 `pagination.total` 判断是否还有下一页；一页结果不能证明对象不存在。
- **游标分页**（`issue comments`）：单页固定上限 100，把上一页的 `next_cursor` 传给 `--cursor`；`next_cursor` 为 `null` 表示没有更多。

## stdout / stderr 分工

- 业务结果写 stdout；用法错误、帮助、诊断写 stderr。
- `--help`/`-h` 由叶子的 flag 解析输出到 stderr，退出码 0。
- 表格和颜色在非终端下自动降级，仍可安全重定向到文件。
