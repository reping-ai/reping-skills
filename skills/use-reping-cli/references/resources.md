# 空间、项目与资料

`reping space …`、`reping project …`、`reping artifact …` 都是人用资源管理命令，调统一 REST API（`/api/rest/v1`），用个人 PAT（或执行里的执行凭证）。它们接受公共参数 `--server URL`、`--auth-token T`、`--output text|json` 与分页 `--page N`（从 1 开始）/ `--page-size N`（1–100）。Flag 必须写在位置参数之前。

## space：空间

```bash
reping space list [--page N] [--page-size N]
reping space create --name NAME --identifier IDENTIFIER [--icon ICON] [--color COLOR] \
  [--description TEXT] [--visibility public|protected|private]
reping space update [--name NAME] [--identifier ID|none] [--icon ICON|none] [--color COLOR|none] \
  [--description TEXT] [--time-zone TZ] [--visibility V] <space-id>
reping space delete <space-id>
```

- `--identifier` 是 1–8 位大写字母和数字；`--visibility` 取 `public|protected|private`（创建默认 `public`）。
- `space list` 文本表格列为 `ID KIND NAME IDENTIFIER VISIBILITY MEMBERS`，末尾 `page N, M per page, T total`；无结果显示 `No spaces found.`。`--output json` 输出 `{ data, pagination }`。
- `space create` 文本输出 `created space <id> (<name>)`；`space update` 输出 `updated space <id>`；`space delete` 输出 `deleted space <id>`（JSON 为 `{"deleted":"<id>"}`）。
- `update` 是 PATCH 语义：传 `none` 清空可空字段（identifier/icon/color），`--time-zone` 是 IANA 时区名。

## project：项目

```bash
reping project list [--space-id ID ...] [--project-id ID ...] [--keyword TEXT] [--sort S] \
  [--page N] [--page-size N]
reping project create --space-id ID --name NAME --icon ICON [--color COLOR] \
  [--description TEXT] [--lead-type user|agent --lead-id ID] [--workflow-id ID]
reping project update [--name NAME] [--description TEXT] [--icon ICON|none] [--color COLOR|none] \
  [--lead-type user|agent|none --lead-id ID] <project-id>
reping project delete <project-id>
```

- `--space-id` 与 `--project-id` 都可重复，用于按空间/项目过滤。
- `--sort` 取 `created_at_asc|created_at_desc|updated_at_asc|updated_at_desc`。
- `--icon` 创建时必填（emoji 或图标名）；更新时传 `none` 清空。
- `--lead-type` 取 `user|agent`，需配 `--lead-id`；更新时 `--lead-type none` 清空负责人。
- `project list` 文本表格列为 `ID SPACE NAME ICON UPDATED`（`UPDATED` 为 `2006-01-02 15:04`），末尾分页摘要；无结果显示 `No projects matched.`。
- 写命令文本输出：`created project <id> (<name>)` / `updated project <id> (<name>)` / `deleted project <id>`。

## artifact：空间资料

资料是一个树：`folder`（文件夹）、`document`（文档）、`file`（文件）。列表用 `--space-id`（必填）与可选的 `--parent-id`（缺省为根）。

```bash
reping artifact list --space-id ID [--parent-id ID] [--page N] [--page-size N]
reping artifact create --space-id ID --name NAME [--kind folder|document|file] [--parent-id ID] \
  [--content TEXT|-] [--content-file FILE] [--content-type TYPE] [--size BYTES] [--icon ICON] [--color COLOR]
reping artifact update [--name NAME] [--icon ICON|none] [--color COLOR|none] \
  [--content TEXT|-] [--content-file FILE] [--commit] <artifact-id>
reping artifact delete <artifact-id>
reping artifact complete --key KEY --size BYTES --receipt RECEIPT <artifact-id>
```

- `--kind` 默认 `document`。`folder` 不写内容；`document` 可用 `--content`（`-` 读 stdin）或 `--content-file` 写正文，二者互斥；`file` 必须给 `--content-type` 和正的 `--size`。
- `--content` / `--content-file` 只对 `document` 有效，其它 kind 传入会以用法错误拒绝。
- **文件上传流程**：`artifact create --kind file` 返回 `upload_url`；用 `PUT` 上传到该地址，拿到对象存储返回的 `key` 与 `receipt`，再 `reping artifact complete --key K --size BYTES --receipt R <artifact-id>` 把 pending 节点转为 ready。文本输出会提示这两步。
- `artifact list` 文本表格列为 `ID KIND NAME STATUS SIZE PARENT UPDATED`，末尾分页摘要；无结果显示 `No artifacts found.`。
- 写命令文本输出：`created <kind> <id> (<name>)` / `updated artifact <id>` / `deleted artifact <id>` / `completed artifact <id> (<name>)`。
- 删除文件夹会级联删除子节点。
