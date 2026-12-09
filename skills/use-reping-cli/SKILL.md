---
name: use-reping-cli
description: 通过已安装的 reping CLI 查询或修改 Reping 的空间、项目、Issue、评论与空间资料，并在被派单的 Agent 执行里推进工作流运行（Run）、读取会话与执行上下文、按需检出项目 Git 仓库。当用户希望在 Reping 中完成任务、配置 reping 登录，或排查 reping 命令时使用。
---

# 使用 Reping CLI

把用户关于 Reping 的请求转成 `reping` 命令，并在执行后核对结果。命令在任意目录调用，参数与能力以本机 `reping --help` 为准；本 skill 面向统一 REST API（`/api/rest/v1`）与 CLI 专用 API（`/api/cli`），资料链接相对于所在文件解析。

Reping 的客户端只有一个二进制 `reping`，同时承担两种形态：人用的资源读写命令，以及被常驻环境派单的 Agent 在执行里调用的命令。先判断这次调用属于哪一种，再决定用哪份凭证和哪组命令。

## 前置条件

- 已安装 `reping`（`reping version` 能输出版本）。macOS / Linux 用 `curl -fsSL https://app.reping.ai/install.sh | bash` 安装，其它平台见 <https://reping.ai/download>，详见[鉴权与配置](references/authentication.md)。
- 人用命令需要先登录（个人访问令牌，PAT）：`reping auth login`；执行里的命令由环境注入执行凭证，不需要登录，也不允许使用 PAT。
- 服务地址默认 `https://reping.ai`，可用 `--server` 或 `REPING_SERVER` 覆盖；测试/本地服务必须显式给出（例如 `--server http://localhost:3001`）。

## 检查 CLI

本次对话首次执行任务前运行 `reping version`；需要确认某组命令时运行 `reping <命令> --help`（等价于 `reping help <命令>`）。不确定命令全貌时先看 `reping --help`，已知资源时直接读对应叶子命令的帮助。命令、参数、枚举与输出以所用二进制的帮助为准，缺少能力时说明限制，不臆造参数或假定升级可解决。

Flag 必须写在位置参数之前（如 `reping issue get --server URL <id>`）；写在后面的 flag 会被当作位置参数并报用法错误。

## 按任务读取参考资料

| 任务 | 参考资料 |
| --- | --- |
| 登录、凭证来源、服务器地址、执行模式锁定、数据目录 | [鉴权与配置](references/authentication.md) |
| Issue 的列表、过滤、创建、修改、删除、查看与评论 | [Issue 与评论](references/issues.md) |
| 空间、项目、空间资料（文件夹/文档/文件） | [空间、项目与资料](references/resources.md) |
| 在工作流执行里推进 Run（认领、完成、阻塞、提问、选举、访问申请） | [工作流运行](references/workflow.md) |
| 会话回复、会话历史、执行触发、同源等待、项目仓库检出 | [Agent 上下文命令](references/agent-context.md) |
| 常驻进程、机器信息、运行时发现、自更新 | [守护进程与本机](references/daemon.md) |
| 输出格式、表格、JSON 结构、分页与游标 | [输出与分页](references/output.md) |
| 状态/优先级/执行人/可见性等枚举、ID 与时间格式 | [字段取值](references/fields.md) |
| REST 端点、响应形状、错误信封、退出码与重试 | [REST API 与错误](references/rest-api.md) |

只读当前操作需要的主题；遇到跨主题需求再补充。同一任务复用已读规则，命令或版本变化后重新核对帮助。

## 执行用户任务

1. **确认形态与凭证。** 先判断是人在终端用 PAT，还是在被派单的执行里用执行凭证。执行里由环境设置 `REPING_CREDENTIAL_MODE=execution`，这时 `reping auth …` 不可用、任何 PAT 都会被拒绝；不要在沙箱或另一台机器上重试凭据读取。命令解析顺序见[鉴权与配置](references/authentication.md)。
2. **把名称解析成 ID。** 12 位 base62 标识是大多数命令的寻址键。先用 `space list` / `project list` / `issue list` 等读命令拿到 ID，再用用户提供或服务端返回的值；出现多个候选时先确认，不猜。已知 ID 时优先用 `get` 直接读取。
3. **按帮助确定参数。** 过滤、分页、枚举、可重复 flag 以叶子命令帮助为准；枚举值先在本地校验，非法值以退出码 2 报错。`--output json` 输出服务端原始体，字段名是 snake_case。
4. **执行写入。** 修改类命令用 PATCH 语义：不传的字段不改，传 `none` 清空可空关联（如执行人、父 Issue）。需要乐观锁时可用 `--version` / `--expected-version`（Issue 的 `--expected-version` 与工作流 Run 的版本不是一回事）。评论等可重试写入用 `--idempotency-key`。
5. **核对结果。** 写入后重新读取可查询的结果，不复用写前缓存。汇报相关 ID、编号、状态与下一步；无法查询的异步结果按主题说明完成边界。

## 控制输出与处理错误

- 默认 `--output text` 是人类可读文本；列表是圆角框线表格，末尾一行 `page N, M per page, T total`。`--output json` 输出服务端原始响应体，供脚本使用。详见[输出与分页](references/output.md)。
- 退出码有明确含义：`0` 成功、`2` 用法错误、`4` 认证失效（执行凭证失效即执行已结束）、`5` 业务拒绝；完整列表与错误信封见[REST API 与错误](references/rest-api.md)。不要把所有失败都归为未登录。
- 错误信息保留 HTTP 状态与业务码（如 `ERR_ISSUE_NOT_FOUND`），按业务拒绝处理，不整批重放；结果不确定时先读取确认。
- 大列表先保存到临时文件再按字段筛选；摘要缺字段不代表原值为空。不要把令牌、密钥或完整凭据写进回复或文件。

Skill 目录属于安装内容，不要将运行笔记、凭据或用户数据写入其中。
