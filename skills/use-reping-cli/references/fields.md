# 字段取值

命令里的枚举以叶子命令帮助和 `packages/contracts` 的生成物为准；本地会先做校验，非法值以退出码 2 拒绝。下面是常用取值。

## 标识

| 名称 | 形态 | 说明 |
| --- | --- | --- |
| 实体 id | 12 位 base62（字母和数字，如 `jzOWMVZaovF6`） | Issue、Space、Project、Artifact、Run、评论、Agent、User 的 id 都是这个形态 |
| 个人访问令牌（PAT） | `sk-rp-v1-…` | 人用；`--auth-token` 或 `reping auth login` |
| 环境注册令牌 | `rp-reg-v1-…` | `reping daemon start --token` 用的一次性令牌 |
| 执行凭证 | JWT（`header.payload.signature`） | 环境为被派单的执行签发，经 `REPING_TOKEN_FILE` / `REPING_TOKEN` 注入 |

CLI 只解析执行 JWT 的载荷做**路由发现**（`resource_type`、`resource_id`、`issue_id`、`run_id`、`wakeup_issue_id`），不验签；签名、`exp`、scope 与实时执行状态仍由 Server 验证。

## Issue

| 字段 | 取值 |
| --- | --- |
| `status` | `backlog` · `todo` · `in_progress` · `in_review` · `blocked` · `done` · `canceled` |
| `priority` | `none` · `low` · `medium` · `high` · `urgent` |
| `executor-type` | `user` · `agent` · `squad` |

`executor` 是判别联合 `{ "type", "id" }`；`assignee` 目前只支持 `type=user`。更新时传 `none` 清空可空关联。

## 空间与项目

| 字段 | 取值 |
| --- | --- |
| `space.visibility` | `public` · `protected` · `private` |
| `space.identifier` | 1–8 位大写字母和数字（如 `TEAM1`） |
| `project.lead-type` | `user` · `agent` |
| `project list --sort` | `created_at_asc` · `created_at_desc` · `updated_at_asc` · `updated_at_desc` |

`space.kind` 出现在列表里（`personal` · `organization` · `team`），不是可写字段。

## 资料（Artifact）

| 字段 | 取值 |
| --- | --- |
| `kind` | `folder` · `document` · `file` |
| `status` | `pending` · `ready`（服务端返回；`file` 上传完成前是 `pending`） |

`file` 必须给 `--content-type` 与正的 `--size`；`--content`/`--content-file` 只对 `document` 有效。

## 工作流与对话

| 字段 | 取值 |
| --- | --- |
| `workflow elect --winner-type` | `user` · `agent` |
| `workflow access request --action` | `read` · `comments:read` · `comment:create` |
| `conversation mention --member-type` | `agent` · `user` |
| `issue comments` 的作者类型 | `user` · `agent` · `system`（`system` 的 id 为 null） |

## 分页与时间

| 字段 | 取值 |
| --- | --- |
| `--page` | 从 1 开始 |
| `--page-size` | 1–100（默认 20）；评论游标分页单页固定上限 100 |
| 时间 | RFC3339 UTC 字符串（如 `2026-12-09T05:03:31.347Z`）；`project list` 的 `UPDATED` 列显示为本地 `2006-01-02 15:04` |
