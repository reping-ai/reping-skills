# Reping Skills

面向 AI 编程助手的 Reping Agent Skills 集合，遵循 [Agent Skills](https://agentskills.io) 规范，可通过 GitHub 地址在线安装。内置 Reping CLI（`reping`）的操作指南，覆盖空间、项目、Issue、评论、空间资料，以及被派单的 Agent 执行里推进工作流运行（Run）、读取会话与执行上下文、按需检出项目 Git 仓库。兼容 OpenCode、Claude Code、Cursor 等 AI 编程助手。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills)（需要 Node.js 22.20+）：

```bash
# 交互式选择要安装的 skill 和目标 agent
npx skills add reping-ai/reping-skills

# 安装仓库内全部 skill 到全部 Agent 的全局目录，跳过交互
npx skills add reping-ai/reping-skills --all -g

# 只安装指定 skill 到全局
npx skills add reping-ai/reping-skills --skill use-reping-cli -g

# 仅查看仓库里有哪些 skill，不安装
npx skills add reping-ai/reping-skills --list
```

安装后可更新或卸载：

```bash
npx skills update -g
npx skills remove use-reping-cli -g
```

> 不指定 `-g` 时默认安装到当前项目（如 `.agents/skills/`、`.claude/skills/`、`.cursor/skills/` 等）。
> 支持 OpenCode、Claude Code、Cursor、Codex 等 Agent，也可通过 `--agent` 指定。

Skill 安装只提供操作指南。执行 Reping 任务还需要安装 `reping` CLI，并在本机完成登录。

macOS / Linux 用一键脚本安装：

```bash
curl -fsSL https://app.reping.ai/install.sh | bash
reping version
```

其它平台从下载页 <https://reping.ai/download> 获取对应安装包。

安装后登录（个人访问令牌，PAT）：

```bash
reping auth login --server https://reping.ai
reping auth status
```

测试或本地服务用 `--server http://localhost:3001` 显式指定地址；每个服务器各有自己的登录凭证。不要在聊天里粘贴令牌或密钥。
安装后的 skill 可在任意目录使用，不需要克隆源码。

## 可用 Skills

| Skill | 说明 |
| --- | --- |
| [`use-reping-cli`](skills/use-reping-cli/SKILL.md) | 基于 Reping 统一 REST API（`/api/rest/v1`）与 CLI 专用 API（`/api/cli`），通过 `reping` 完成空间/项目/Issue/评论/资料的查询与写入，并在被派单的执行里推进工作流运行、读取会话与执行上下文、检出项目仓库 |

`use-reping-cli` 的入口包含核心流程，主题资料随 skill 一起安装，按任务读取。命令和参数以本机 `reping --help` 为准；REST 细节以 `packages/contracts` 的契约和官方文档核对。

## 目录结构

```text
.
├── skills/                     # 所有可安装的 skill 必须放在这里
│   └── <skill-name>/
│       ├── SKILL.md            # 必需，含 YAML frontmatter（name、description）
│       ├── reference.md        # 可选，单份详细资料（如开发工作流）
│       ├── references/         # 可选，按主题拆分的资料（如 CLI 操作）
│       │   └── <topic>.md
│       └── scripts/            # 可选，随 skill 安装的辅助脚本
│           └── <script>
├── templates/
│   └── SKILL.md.template       # 新建 skill 的模板（不会被安装）
├── scripts/
│   └── validate-skills.mjs     # 本地/CI 校验脚本
└── .github/workflows/
    └── validate-skills.yml     # PR / push 自动校验
```

约定：

- 一个 skill 一个目录，目录名必须与 `SKILL.md` 中的 `name` 一致（小写 kebab-case）。
- `SKILL.md` 只写核心流程，详细资料拆到同目录的其它 Markdown 文件或 `references/`，并在 `SKILL.md` 中链接。
- 辅助脚本放在 skill 目录的 `scripts/` 下，在 `SKILL.md` 中用相对 skill 目录的路径说明；脚本不得依赖目录外的文件或本机路径。
- 文件链接相对于链接所在文件解析；每个 skill 的资料必须包含在自己的目录内，不能依赖相邻源码仓库、用户本机路径或目录外的符号链接。
- 不要在仓库根目录放 `SKILL.md`——Skills CLI 默认只识别根目录的那一个，会忽略 `skills/` 下的其它 skill。

## 维护 CLI Skill

公开分发的 `use-reping-cli` 在本仓库维护。通用操作流程放在 `SKILL.md`，命令组细节和易错点放在对应主题文件；完整字段表、枚举、scope 和响应 schema 以 `packages/contracts` 的生成物与官方文档为准，不在本地重复维护。

命令来源：`reping` 的命令树在 `cli/cmd/reping/main.go`，凭证解析在 `cli/cmd/reping/authmode`，REST 公共参数在 `cli/cmd/reping/restcmd`。改命令时同步更新本 skill 的入口与主题文件。

修改后运行下方校验，并检查入口和主题之间的相对链接。发布前在临时目录从本地仓库安装，确认参考文件随包安装，再用隔离的 `REPING_HOME` 检查 `--help` 和只读命令。只读冒烟可用 `--server http://localhost:3001`：

```bash
reping auth status --server http://localhost:3001
reping space list --server http://localhost:3001
reping issue list --server http://localhost:3001 --output json
```

这些检查不写入业务数据，也不代表写入类请求已经验证。

## 新增 Skill

1. 复制模板：`mkdir -p skills/my-skill && cp templates/SKILL.md.template skills/my-skill/SKILL.md`。
2. 修改 frontmatter 的 `name`、`description`，并补全正文步骤。
3. 本地校验：

   ```bash
   node scripts/validate-skills.mjs
   ```

4. 提交 PR。CI 会再次执行同样的校验。

## 参考

- Agent Skills 规范：<https://agentskills.io>
- Skills CLI：<https://github.com/vercel-labs/skills>
- Reping 仓库：<https://github.com/reping-ai/reping>
- Reping CLI 设计：`docs/tech/DESIGN_CLI.md`、`docs/tech/DESIGN_ENVIRONMENT.md`
