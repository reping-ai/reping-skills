# REST API 与错误

CLI 通过两个 HTTP 表面与 Server 通信：

- **统一 REST API**（`/api/rest/v1`）：Issue、Space、Project、Artifact 等资源。人用 PAT、执行里用执行凭证都可用。
- **CLI 专用 API**（`/api/cli`）：Agent 动词（`issue get|comment|comments`、`workflow …`、`conversation …`、`execution …`、`repo …`）与认证（`/api/me`）。只认执行凭证（`issue` 的 REST 动作用 PAT 或执行凭证）。

协议类型来自 `packages/contracts` 的生成物（`gen/go`），不手写镜像；字段名是 snake_case。

## 端点

| 资源 | 端点 |
| --- | --- |
| 当前用户（登录校验） | `GET /api/me` |
| Issue | `GET/POST /api/rest/v1/issues`，`GET/PATCH/DELETE /api/rest/v1/issues/{id}` |
| Issue 评论 | `GET/POST /api/rest/v1/issues/{id}/comments` |
| Space | `GET/POST /api/rest/v1/spaces`，`GET/PATCH/DELETE /api/rest/v1/spaces/{id}` |
| Project | `GET/POST /api/rest/v1/projects`，`GET/PATCH/DELETE /api/rest/v1/projects/{id}` |
| Artifact | `GET/POST /api/rest/v1/artifacts`，`GET/PATCH/DELETE /api/rest/v1/artifacts/{id}`，`POST …/{id}/complete` |
| 工作流运行 | `GET/POST /api/cli/…`（认领/完成/阻塞/等待/选举/访问申请） |
| 会话 | `POST /api/cli/conversations/{id}/messages`，`GET …/messages`，等 |
| 执行触发 | `GET /api/cli/runs/{run_id}/…` |
| 项目仓库 | `GET /api/cli/runs/{run_id}/repositories` |

端点与字段的权威定义在 `packages/contracts/openapi/`；`--help` 只描述参数，不复制 schema。

## 响应约定

- **单资源**：直接返回对象，不包 `data`。
- **创建**：`201 Created` + `Location` 头（资源 URL）。
- **无内容**：`204 No Content`（如删除）。
- **列表**：`{ "data": [...], "pagination": { "page", "page_size", "total" } }`。
- **评论线程**：游标分页 `{ "data": [...], "next_cursor": "..." | null }`。
- **关联资源**：`{ "id": "...", "url": "..." }`；可空关联为 `null`。
- **失败**：非 2xx，响应体 `{ "errors": [ { "code": "...", "message": "...", "details"?: ... } ] }`。`code` 形如 `ERR_<域>_<原因>`（如 `ERR_ISSUE_NOT_FOUND`）。

`--output json` 原样输出响应体；text 输出只取一部分字段。摘要缺字段不代表原值为空。

## 退出码

| 码 | 含义 |
| --- | --- |
| `0` | 成功 |
| `1` | 执行失败（可重试的一般错误） |
| `2` | 用法错误（未知命令、缺参数、flag 解析失败、本地校验不通过） |
| `3` | 命令尚未实现，或当前部署不支持该动作（如自更新关闭） |
| `4` | 认证失败（PAT 失效需重新登录；执行凭证失效即执行已结束） |
| `5` | 业务拒绝（服务端拒绝，如 `ERR_ISSUE_NOT_FOUND`、执行凭证无此 scope） |
| `6` | 本机 CLI 低于服务端强制升级基线（先升级再重试） |
| `7` | 目标环境已被另一个常驻进程持有（不是崩溃，先停止那个进程） |
| `8` | 自更新目标目录对当前用户不可写（需管理员权限或重装到用户目录） |
| `42` | 自更新交接：父进程已 spawn 继任者并有序退出（预留 launchd/systemd `RestartForceExitStatus`） |

## 错误处理

- 按凭证种类分开提示：PAT 被拒提示重新登录；执行凭证被拒只说明「执行已结束」或「角色不允许」，**不**把 Agent 引向个人凭证。
- 保留 HTTP 状态与业务码，不一律归为凭据无效。`ERR_*` 业务拒绝按退出码 5 处理。
- 写入结果不确定时**先读取确认**，不整批重放。
- 需要乐观锁的修改用 `--expected-version` / `--version`；可重试写作用 `--idempotency-key`（必须配 `--expected-version`，否则自动生成随机键）。

## 结论重试与暂存

工作流结论（`workflow complete|block|wait|elect`）在临时错误（网络、5xx、不可解析响应）时用**同一幂等键**有界重试；仍失败时把请求暂存到执行 token 文件旁（`<token文件>.conclusion.json`，权限 `0600`），Agent 退出后由环境用同一幂等键重放。此时命令以非 0 退出并提示「结果已暂存，不要重复执行」。因此：

- 不要因为超时就换幂等键重试；
- 暂存后不要再次执行同一个结论动词；
- 真正需要人工决策时用 `workflow wait`（发评论并交出控制权），而不是反复重试。

## 自更新与提交

`reping upgrade` 只在服务端声明 `saas + updates_enabled` 且未被 Desktop 托管时启用；本地 `dev` 构建不会被覆盖。自更新成功时父进程以退出码 42 交接，父进程用原命令行 spawn 继任者（`REPING_DAEMON_HANDOFF=1`），继任者等待并重取整机唯一守护进程锁，**不打断运行中的任务**。
