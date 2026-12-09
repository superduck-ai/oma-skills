# OMA skills

[中文文档](#中文文档) | [English](#english)

Official Claude API and Claude Managed Agents skill distribution for Open Managed Agents (OMA), maintained in `superduck-ai/oma-skills`.

面向 Open Managed Agents (OMA) 部署的官方 Claude API 与 Claude Managed Agents 技能发行版，独立维护在 `superduck-ai/oma-skills`。

---

## 中文文档

对外技能名称为 `oma-api`。该发行版保留上游 Claude Managed Agents 的工作流、工具 schema、quickstart、`ant` CLI 和官方多语言 SDK 用法，仅补充 OMA 的连接地址、凭证来源和部署模型目录适配。本仓库不包含任何默认或内部域名。

### 1. 前置准备

1. 安装官方 `ant` CLI（`ant apply` 需要 `1.30.0` 或更高版本，检查方式为 `ant --version`）。

   macOS：

   ```sh
   brew install anthropics/tap/ant
   ```

   Linux 或 WSL（将 `VERSION` 替换为最新版本号）：

   ```sh
   VERSION=1.39.0
   OS=$(uname -s | tr '[:upper:]' '[:lower:]')
   ARCH=$(uname -m | sed -e 's/x86_64/amd64/' -e 's/aarch64/arm64/')
   curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_${OS}_${ARCH}.tar.gz" \
     | sudo tar -xz -C /usr/local/bin ant
   ```

2. 配置你的 OMA 服务地址和工作区 API Key。将下方占位符替换为实际部署值。

   ```sh
   export ANTHROPIC_BASE_URL="https://oma.example.com"
   export ANTHROPIC_API_KEY="sk-ant-your-api-key"
   ```

3. 验证连接并查看当前部署支持的模型 ID。

   ```sh
   ant models list --transform id -r
   ```

   记录输出中的一个可用模型 ID（下文以 `<your-model-id>` 表示）。

### 2. 安装 `oma-api` 技能

通过标准 Agent Skills 安装器安装：

```sh
npx skills add superduck-ai/oma-skills --skill oma-api
```

在 Claude Code 中使用 marketplace 安装：

```text
/plugin marketplace add superduck-ai/oma-skills
/plugin install oma-api@superduck-agent-skills
```

也可以将完整的 `skills/oma-api/` 目录直接复制到宿主的技能目录。它是自包含的，且与官方 `claude-api` 名称不同，可在同一安装范围共存。已有旧版 `claude-api` 发行的用户请先卸载旧来源再安装 `oma-api`。

### 3. 在编码助手中使用

在支持技能调用的编码助手（如 Claude Code、Codex、Antigravity）中指定 `oma-api` 和 OMA 目标，再执行官方子命令：

```text
使用 $oma-api，为我的 OMA 部署执行 managed-agents-onboard。
```

也可以指定官方模板名称（例如 `deep-researcher`、`bug-hunter`）或任务 URL。官方的 `managed-agents-onboard` 流程、quickstart 名称和参数保持原义。

### 4. 最小可运行示例

以下示例不依赖任何额外脚本，演示如何用声明式文件完成创建、发布、对话调试、迭代更新和清理。

#### 步骤 1：创建最小声明文件

新建空目录，创建 `environments/dev.yaml` 与 `agents/hello.md`（将 `<your-model-id>` 替换为第 1 步查到的模型 ID）。

```sh
mkdir -p oma-minimal-demo/environments oma-minimal-demo/agents
cd oma-minimal-demo
```

`environments/dev.yaml`：

```yaml
name: hello-dev-env
description: Minimal cloud environment for OMA quickstart
config:
  type: cloud
  networking:
    type: limited
    allowed_hosts: []
    allow_mcp_servers: false
    allow_package_managers: false
```

`agents/hello.md`：

```markdown
---
name: Hello OMA Agent
description: Minimal agent managed by ant apply
model: <your-model-id>
tools:
  - type: agent_toolset_20260401
    default_config:
      permission_policy:
        type: auto
    configs:
      - name: web_search
        enabled: false
      - name: web_fetch
        enabled: false
---

You are a concise assistant. Reply clearly in plain text.
```

#### 步骤 2：预览并发布到 OMA

先预览变更计划，确认无误后再应用：

```sh
ant apply --dry-run -v environments/dev.yaml agents/hello.md
ant apply environments/dev.yaml agents/hello.md
```

发布成功后会在当前目录生成 `claude-lock.json`（记录资源 ID 与状态，建议提交到 Git）。立刻再次执行 `ant apply --dry-run` 应看到 `2 unchanged`。

#### 步骤 3：创建会话并开始对话

从 `claude-lock.json` 读取资源 ID 并创建会话（需要 `jq`）：

```sh
AGENT_ID=$(jq -r '.resources["./agents/hello.md"].id' claude-lock.json)
ENV_ID=$(jq -r '.resources["./environments/dev.yaml"].id' claude-lock.json)
SESSION_ID=$(ant beta:sessions create \
  --agent "$AGENT_ID" \
  --environment-id "$ENV_ID" \
  --title "hello-oma" \
  --transform id -r)
echo "SESSION_ID=$SESSION_ID"
```

交互式终端对话与调试（推荐）：

```sh
ant beta:sessions connect "$SESSION_ID"
```

在终端中按 Enter 发送消息，按 Esc 打断运行中的回合，按 Ctrl+O 展开或折叠工具输入输出与用量详情，按 Ctrl+C 退出连接。如需在本地浏览器中查看多智能体线程，使用 `ant beta:sessions connect "$SESSION_ID" --web`。

非交互脚本方式发送并读取回复：

```sh
ant beta:sessions:events send --session-id "$SESSION_ID" \
  --event '{type: user.message, content: [{type: text, text: "Say hello in one sentence."}]}'

ant beta:sessions:events list --session-id "$SESSION_ID" --format jsonl
```

如需在脚本中实时跟踪流式输出，在发送消息前使用 `--format yaml` 打开事件流：

```sh
ant beta:sessions:events stream --session-id "$SESSION_ID" --format yaml
```

#### 步骤 4：迭代更新与清理

1. 修改 `agents/hello.md` 的提示词或工具配置后，直接运行 `ant apply` 即可发布新版本（旧会话继续保持创建时的版本快照）。
2. 不再需要示例资源时，删除 `agents/hello.md` 与 `environments/dev.yaml`，运行 `ant apply --prune` 将远端资源归档清理。

### 5. 上游来源与开发检查

上游为 [anthropics/skills](https://github.com/anthropics/skills) 的 `skills/claude-api`，固定提交及文件摘要写入 [upstream.lock.json](upstream.lock.json)。`skills/oma-api/` 由维护工具确定性生成：

- 改写入口名称、发现描述、标题以及 Markdown 中的技能调用示例为 `oma-api`。
- 插入有边界标记的 OMA 部署说明，新增 `oma/deployment.md`（来源于 `overlays/deployment.md`）。
- 完整保留 SDK 路径、工具定义、许可证和文件权限位。

维护方式见 [docs/upstream.md](docs/upstream.md)，验证范围见 [docs/validation.md](docs/validation.md)。运行仓库检查：

```sh
python3 -m unittest discover -s tests -v
python3 scripts/upstream.py check
python3 scripts/upstream.py check --online
```

本项目采用 Apache-2.0 许可证，保留上游许可证和来源说明，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

---

## English

This repository distributes the `oma-api` skill for Open Managed Agents (OMA). It tracks the official Anthropic `claude-api` and Managed Agents skill from `anthropics/skills` and adds a minimal OMA deployment overlay for base URL, credentials, and model catalog lookup. No private or default deployment hostname is included.

### 1. Prerequisites

1. Install the official `ant` CLI (`ant apply` requires version `1.30.0` or later; check with `ant --version`).

   macOS:

   ```sh
   brew install anthropics/tap/ant
   ```

   Linux or WSL (replace `VERSION` with the latest release):

   ```sh
   VERSION=1.39.0
   OS=$(uname -s | tr '[:upper:]' '[:lower:]')
   ARCH=$(uname -m | sed -e 's/x86_64/amd64/' -e 's/aarch64/arm64/')
   curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_${OS}_${ARCH}.tar.gz" \
     | sudo tar -xz -C /usr/local/bin ant
   ```

2. Configure your OMA base URL and workspace API key. Replace the placeholder values below with your deployment settings.

   ```sh
   export ANTHROPIC_BASE_URL="https://oma.example.com"
   export ANTHROPIC_API_KEY="sk-ant-your-api-key"
   ```

3. Verify connectivity and list the models exposed by your deployment.

   ```sh
   ant models list --transform id -r
   ```

   Pick one model ID from the output. The example below refers to it as `<your-model-id>`.

### 2. Install the `oma-api` skill

Install with the Agent Skills CLI:

```sh
npx skills add superduck-ai/oma-skills --skill oma-api
```

Install in Claude Code through the plugin marketplace:

```text
/plugin marketplace add superduck-ai/oma-skills
/plugin install oma-api@superduck-agent-skills
```

You can also copy the entire `skills/oma-api/` directory into your coding agent's skills directory. The package is self-contained and coexists with the upstream `claude-api` skill under a distinct name. Users who installed an earlier `claude-api` distribution from this repository should uninstall it before installing `oma-api`.

### 3. Use with a coding agent

Invoke `oma-api`, state that the target is OMA, and run any upstream subcommand:

```text
Use $oma-api to run managed-agents-onboard for my OMA deployment.
```

Upstream subcommands such as `managed-agents-onboard`, quickstart template names (for example `deep-researcher` or `bug-hunter`), and task URLs work unchanged.

### 4. Minimal runnable example

This walkthrough creates one environment and one agent declaratively, runs a session from the terminal, updates the agent, and cleans up resources.

#### Step 1: Create the minimal resource files

Create an empty directory and add `environments/dev.yaml` and `agents/hello.md`. Replace `<your-model-id>` with a model ID returned by `ant models list`.

```sh
mkdir -p oma-minimal-demo/environments oma-minimal-demo/agents
cd oma-minimal-demo
```

`environments/dev.yaml`:

```yaml
name: hello-dev-env
description: Minimal cloud environment for OMA quickstart
config:
  type: cloud
  networking:
    type: limited
    allowed_hosts: []
    allow_mcp_servers: false
    allow_package_managers: false
```

`agents/hello.md`:

```markdown
---
name: Hello OMA Agent
description: Minimal agent managed by ant apply
model: <your-model-id>
tools:
  - type: agent_toolset_20260401
    default_config:
      permission_policy:
        type: auto
    configs:
      - name: web_search
        enabled: false
      - name: web_fetch
        enabled: false
---

You are a concise assistant. Reply clearly in plain text.
```

#### Step 2: Preview and apply

Inspect the plan first, then create the resources on OMA:

```sh
ant apply --dry-run -v environments/dev.yaml agents/hello.md
ant apply environments/dev.yaml agents/hello.md
```

`ant apply` writes `claude-lock.json` in the current directory to track remote IDs. Commit `claude-lock.json` alongside your resource files. Running `ant apply --dry-run` immediately afterward reports `2 unchanged`.

#### Step 3: Start a session and chat

Read the resource IDs from `claude-lock.json` and create a session (requires `jq`):

```sh
AGENT_ID=$(jq -r '.resources["./agents/hello.md"].id' claude-lock.json)
ENV_ID=$(jq -r '.resources["./environments/dev.yaml"].id' claude-lock.json)
SESSION_ID=$(ant beta:sessions create \
  --agent "$AGENT_ID" \
  --environment-id "$ENV_ID" \
  --title "hello-oma" \
  --transform id -r)
echo "SESSION_ID=$SESSION_ID"
```

Attach an interactive terminal for live chat and debugging:

```sh
ant beta:sessions connect "$SESSION_ID"
```

Press Enter to send a message, Esc to interrupt a running turn, Ctrl+O to toggle tool and usage details, and Ctrl+C to detach. Add `--web` to open the local browser session viewer.

For scripted runs, send an event and inspect the transcript:

```sh
ant beta:sessions:events send --session-id "$SESSION_ID" \
  --event '{type: user.message, content: [{type: text, text: "Say hello in one sentence."}]}'

ant beta:sessions:events list --session-id "$SESSION_ID" --format jsonl
```

To follow live events in a script, open the stream with `--format yaml` before sending the message:

```sh
ant beta:sessions:events stream --session-id "$SESSION_ID" --format yaml
```

#### Step 4: Iterate and clean up

1. Edit the prompt or tool settings in `agents/hello.md`, then run `ant apply` to publish a new agent version. Existing sessions keep their pinned version snapshot.
2. When you want to retire the example resources, delete `agents/hello.md` and `environments/dev.yaml`, then run `ant apply --prune` to archive them.

### 5. Upstream provenance and checks

The upstream source is `skills/claude-api` in [anthropics/skills](https://github.com/anthropics/skills), pinned by commit SHA and file hashes in [upstream.lock.json](upstream.lock.json). The generator builds `skills/oma-api/` deterministically:

- Renames the skill identity, discovery description, title, and Markdown command examples to `oma-api`.
- Inserts the bounded OMA deployment block and adds `oma/deployment.md` from `overlays/deployment.md`.
- Preserves all upstream SDK paths, tool definitions, license files, and Git executable modes.

See [docs/upstream.md](docs/upstream.md) for sync instructions and [docs/validation.md](docs/validation.md) for verification scope. Run local and upstream integrity checks:

```sh
python3 -m unittest discover -s tests -v
python3 scripts/upstream.py check
python3 scripts/upstream.py check --online
```

Licensed under Apache-2.0. Upstream license and attribution are preserved in [LICENSE](LICENSE) and [NOTICE](NOTICE).
