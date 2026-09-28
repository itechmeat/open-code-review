---
title: CLI 参考
---

## 命令总览 {#command-summary}

[通用参数](#shared-options) · [JSON](#json) · [退出码](#exit-codes)

| 命令 | 作用 |
| --- | --- |
| [`ocr review`](#ocr-review) | 审查 Git 变更 |
| [`ocr scan`](#ocr-scan) | 扫描完整文件 |
| [`ocr session`](#ocr-session) | 查看、对比、导出或删除审查记录 |
| [`ocr viewer`](#ocr-viewer) | 会话查看器 |
| [`ocr rules`](#ocr-rules) | 审查规则 |
| [`ocr config`](#ocr-config) | 模型配置 |
| [`ocr auth`](#ocr-auth) | 使用 ChatGPT 登录（预览版） |
| [`ocr llm`](#ocr-llm) | 列出供应商或测试连接 |
| [`ocr delegate`](#ocr-delegate) | 委托模式 |
| [`ocr completion`](#ocr-completion) | Bash, Zsh, Fish, PowerShell |
| [`ocr version`](#ocr-version) | 查看版本和构建信息 |

## 全局参数 {#global-flags}

用 `ocr <命令> --help` 查看当前版本的参数。`--color` 可选 `auto`（默认）、`always` 或 `never`。自动模式下，管道和文件输出不带颜色。

## `ocr review`

`ocr review [flags]` · `ocr r` · [代码审查](../review/) · [通用参数](#shared-options)

不指定版本时，OCR 审查启动时的工作区快照，包含已暂存、未暂存的变更和未被忽略的新文件。后续编辑不计入本次审查。单次提交与提交区间不能同时指定。

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--commit <sha>` `-c` | — | 审查指定提交引入的变更。 |
| `--from <ref>` | — | 比较基准，如 `main`。 |
| `--to <ref>` | `HEAD` | 需配合 `--from`，仅审查从分叉点起已提交的变更。 |
| `--background-file <path>` `-B` | — | 相对路径从仓库根目录算起。优先于 `--background`。 |
| `--effort <level>` | 配置或 `medium` | `low`、`medium`、`high` 分别最多运行 1、2、3 轮。 |
| `--plan` | `false` | 按需生成审查计划。 |
| `--no-filter` | `false` | 跳过每个子任务的评论过滤，保留全部意见。 |
| `--allow-partial` | `false` | 评审已输出结果但部分选中文件失败时，以 `0` 而不是 `3` 退出。适用于部分评审不应让调用方失败的场景。 |
| `--analysis` | 关闭 | [行为变化与影响报告](../review/#analysis) (`text`, `json`) |
| `--analysis-max-tokens-budget <n>` | `0`（无限制） | 单独限制分析的 Token 总用量，实际用量可能略高。 |

`--analysis` 不能与 `--preview`、`--resume` 或 `--format sarif` 同用。

<details>
<summary>工作区模式（默认） · .gitignore · MCP</summary>

工作区审查不启动 MCP。超过 8 MiB 的未跟踪新文件可能在预览中标为 `snapshot_size_limit`。若有合并冲突，请先解决再重试。审查提交或区间时，目标版本的 `.gitignore` 只过滤变更列表；要禁止 Analysis 读取某个路径，请用 `--exclude`。

</details>

## `ocr scan`

`ocr scan [flags]` · `ocr s` · [全量扫描](../scan/) · [通用参数](#shared-options)

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--path <list>` | 整个仓库 | 相对仓库根目录的文件或目录，逗号分隔。路径不存在会报错。 |
| `--batch <strategy>` | `by-language` | `none`, `by-language`, `by-directory` |
| `--no-plan` | `false` | 跳过逐文件规划。 |
| `--no-dedup` | `false` | 跳过批次内去重。 |
| `--no-summary` | `false` | 不生成项目摘要。 |

```bash
ocr scan --path src,lib --preview
```

## 通用参数 (`review`, `scan`) {#shared-options}

### 范围与规则 {#modes}

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 当前目录 | 仓库根目录。 |
| `--rule <path>` | — | 自定义 JSON 审查规则文件路径。覆盖项目级与全局 `rule.json`。 |
| `--exclude <patterns>` | — | 逗号分隔的模式，与 `rule.json` 中的 `exclude` 合并。 |
| `--include <patterns>` | — | 逗号分隔的 gitignore 风格模式，即使扩展名或路径默认被过滤也会评审（如 `**/*.bat`）；与 `rule.json` 的 include 合并。`--exclude` 仍然优先。 |
| `--include-docs` | `false` | 同时评审文档文件（`**/*.{md,mdx,markdown,rst,adoc}`），使用内置 `documentation.md` 规则：对照代码检查 CHANGELOG 条目、文档中的参数、路径和示例，而不是文风。默认关闭。 |
| `--background <text>` `-b` | — | 本次任务的需求或背景。 |
| `--preview` `-p` | `false` | 只列出文件和排除原因，不调用模型。不支持 SARIF。 |
| `--resume <session-id>` | — | 恢复兼容的会话。不能与 `--preview` 同用。 |

### 模型与资源限制 {#per-run-llm-selection}

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--provider <name>` | — | 为本次运行选择 provider。支持 `providers` 和 `custom_providers` 中的名称，也支持无需条目的内置预设（见[单次运行的 LLM 选择](#per-run-llm-selection)）。 |
| `--model <name>` | — | 仅本次使用指定模型。 |
| `--concurrency <n>` | `8` | 同时运行的子任务数上限。 |
| `--max-git-procs <n>` | `16` | 并行 Git 进程上限，审查与分析共用。 |
| `--timeout <minutes>` | `15` | 子任务时限（分钟），审查时乘以 `--effort` 对应的轮数。`0` 取消此限制。 |
| `--max-tools <n>` | `review` 100 / `scan` 60 | 每个子任务的工具调用轮数。`0` 用默认值，`1`–`49` 按 `50` 处理。 |
| `--max-tokens <n>` | `review` 200000 / `scan` 58888 | 每个子任务的输入 Token 上限。`0` 沿用配置或默认值。 |
| `--max-tokens-budget <n>` | `0`（无限制） | 输入和输出的总预算，可能略超或只返回部分结果。 |

[高级配置](../advanced-configuration/)

```bash
ocr review --from main --to HEAD                   # 内置默认：claude-code、opus
ocr review --provider claude-code --model sonnet   # 无需 providers.claude-code 条目
ocr review --provider z-ai-coding --model <id>     # 仅本次运行使用另一个 provider
ocr config set provider z-ai-coding                # 持久的默认值
```

`claude-code` provider 读取两个环境变量：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `OCR_CLAUDE_CODE_BIN` | `PATH` 上的 `claude` | Claude Code 可执行文件的路径。 |
| `OCR_CLAUDE_CODE_EFFORT` | `low` | 传给 `claude` 的推理强度：`low`、`medium`、`high`、`xhigh`、`max` 或 `auto`。 |

该 provider、其模型以及它如何让 API 凭据远离 `claude` 进程，见
[配置](../configuration/#claude-code-subscription)。

### 恢复中断的审查 {#resuming-interrupted-reviews}

沿用上次的范围和输入（扫描时重复指定 `--path`）。选中的变更不一致时请重新运行。恢复审查时若要切换供应商或模型，需显式指定 `--provider` 或 `--model`。

```bash
ocr session list
ocr review --from main --resume <session-id>
```

## 输出 {#output}

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--format <fmt>` `-f` | `text` | `text`, `json`, `sarif` (SARIF 2.1.0) |
| `--audience <who>` | `human` | `human` 显示进度（JSON/SARIF 时写入 stderr）；`agent` 隐藏进度，不改变格式。 |
| `--output <path>` `-o` | 标准输出 | 写入无颜色码的 UTF-8 文件。`-` 表示标准输出。 |

### JSON {#json}

```bash
ocr review --format json --audience agent -o review.json
```

最终报告是一个 JSON 对象。`comments` 为空不代表审查已完成，请核对 `status` 和 `summary.files_reviewed`。任务被跳过时，`summary` 或 `manifest` 可能不存在。预览的输出格式不同。

| 字段 | 说明 |
| --- | --- |
| `status` | `complete` 已完成、`partial` 部分完成、`failed` 失败、`skipped` 已跳过。没有 `manifest` 时还可能为 `success`、`completed_with_warnings` 或 `completed_with_errors`。 |
| `comments[]` | `path`, `start_line`, `end_line`, `content` · 可选：`severity`, `category`, `existing_code`, `suggestion_code` |
| `summary` | `files_reviewed`, `comments`, `input_tokens`, `output_tokens`, `total_tokens`, `cache_read_tokens`, `cache_write_tokens`, `elapsed`, `budget_exceeded` |
| `manifest.coverage` | `selected`, `completed`, `reused`, `failed`, `excluded`, `waived` |
| `tool_calls` | `total`, `by_tool`, `failure`, `failure_by_tool`, `failure_details` |
| `session_id`, `resume` | `--resume <session-id>` · `resumed_from`, `reused_files`, `rerun_files`, `previous_model`, `current_model` |
| `llm`, `trace_id` | `llm.model`, `llm.provider` · OpenTelemetry |
| `groups`, `project_summary` | 审查分组、可选的扫描摘要。 |
| `message`, `warnings`, `retry_report` | 结果说明、未完成的工作和重试情况。 |
| `analysis`, `analysis_meta` | `--analysis` → `schema_version`, `review_status`, `analysis` (Markdown), `analysis_raw`, `analysis_meta.execution_status`, `analysis_meta.usage` |

### 审查退出码 {#exit-codes}

| 码 | 含义 |
| --- | --- |
| `0` | 已完成（可能有问题）、已跳过，或仅因预算限制而部分完成。 |
| `1` | 致命错误——参数错误、无法解析 LLM 端点、所有 per-file 子 agent 失败等。错误文本打印到 stderr。 |
| `3` | 部分评审——结果（发现、`session_id`、覆盖率）已输出，但部分选中文件失败（如 provider 限流或超时）。stderr 给出会话 ID；用 `ocr review --resume <session-id>` 加相同的 `--from`/`--to`/`--commit` 评审失败的文件。仅因 `--max-tokens-budget` 跳过的文件不计入，`--allow-partial` 会改为 `0`。 |

当 provider 在整个运行中停止服务（例如 `claude-code` 的订阅用量或会话上限）时，OCR 不再分发
后续文件，保留已经得到的结果，并在续跑提示之前打印 `[ocr] Run stopped early: <reason>`。
随后 `ocr review` 以 `3` 退出，若没有任何文件完成评审则以 `1` 退出；`ocr scan` 在至少扫描了
一个文件时以 `0` 退出并给出 `run_stopped` 警告，否则以 `1` 退出。

CI 要求完整审查时，检查 `status` 为 `complete`，且 `tool_calls.failure_by_tool.code_comment` 为零或不存在。是否拦截还需看问题严重程度。Analysis 失败不改变审查退出码。

## `ocr session`

| 命令 | 别名 | 作用 |
| --- | --- | --- |
| [`ocr session list`](#ocr-session-list) | `ocr sessions list`, `ocr session ls` | 列出已保存的审查会话。 |
| [`ocr session show <id>`](#ocr-session-show) | `ocr sessions show <id>` | 查看单个会话及其逐文件检查点。 |
| [`ocr session comments <id>`](#ocr-session-comments) | `ocr sessions comments <id>` | 输出单个会话中记录的审查评论。 |
| [`ocr session compare <before> <after>`](#ocr-session-compare) | `ocr session diff <before> <after>` | 对比两个会话的问题：新增、仍存在、已解决、未审查。 |
| [`ocr session export [id]`](#ocr-session-export) | — | 将单个会话导出为自包含的 HTML 文件。 |
| [`ocr session rm <id>`](#ocr-session-rm) | `ocr session delete <id>`, `ocr session remove <id>` | 删除一个已保存的审查会话。 |

### `ocr session list`

```bash
ocr session list --branch main --limit 5
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 当前目录 | 要列出会话的仓库。 |
| `--json` | `false` | 以 JSON 输出会话摘要。 |
| `--limit <n>` | `20` | 限制列出的会话数量。使用 `0` 表示不限制。 |
| `--branch <name>` | — | 按分支名精确匹配，区分大小写。先筛选再应用 `--limit`。 |

### `ocr session show`

```bash
ocr session show <id> --json
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 所有仓库 | 仅在指定的、仍然存在的仓库目录下查找会话。 |
| `--json` | `false` | 以 JSON 输出会话元数据和逐文件条目。 |

### `ocr session comments`

```bash
ocr session comments <id> --severity critical,high
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 当前目录 | 要查看会话的仓库。 |
| `--json` | `false` | 以 JSON 数组输出评论。 |
| `--severity <list>` | 全部 | 按严重程度筛选，多个值用逗号分隔（`critical`、`high`、`medium`、`low`）。 |
| `--category <list>` | 全部 | 按类别筛选，多个值用逗号分隔（如 `bug`、`security`）。 |

### `ocr session compare`

```bash
ocr session compare <before> <after> --json
```

比较同一仓库的两次审查。后一次没审查某个文件时，该文件上消失的问题归入 `not_reviewed`，不算 `resolved`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 当前目录 | 要对比会话的仓库。 |
| `--json` | `false` | 以 JSON 输出对比结果（`new`、`persisting`、`resolved`、`not_reviewed`）。 |

### `ocr session export`

```bash
ocr session export -o review.html
```

省略 ID 时导出最近一次会话。离线 HTML 可能含源码，分享前请检查。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 当前目录 | 要导出会话的仓库。 |
| `--output <path>`、`-o` | 标准输出 | 将 HTML 写入文件而不是标准输出。 |

### `ocr session rm`

删除会话及附带的分析数据。ID 重名时用 `--repo` 指定仓库。非交互式 stdin 默认取消删除；只有确认要删除时才用 `--yes`（`-y`）。

| 标志 | 默认值 | 说明 |
| --- | --- | --- |
| `--repo <path>` | 所有仓库 | 只在该仓库下查找这个会话。 |
| `--yes`、`-y` | `false` | 跳过确认提示。 |

`ocr session rm 9f2c1b4a-7e35-4d61-b2f0-6c8a41d9e72b --yes`

## `ocr rules`

显示某文件路径适用哪条规则及其来源。 [审查规则](../review-rules/)

```text
ocr rules check [--repo <path>] [--rule <path>] <file>
```

## `ocr config`

[模型配置](../configuration/) · [高级配置](../advanced-configuration/)

| 命令 | 作用 |
| --- | --- |
| `ocr config set <key> <value>` | 保存一个配置项。 |
| `ocr config get [key]` | 打印已保存的值（`ocr config get provider`、`ocr config get model`）；密钥会被遮蔽。不带 key 时打印整个文件。 |
| `ocr config unset <key>` | 清除已保存的配置值，或删除自定义供应商或 MCP 服务器。 |
| `ocr config provider` | 交互式配置供应商。 |
| `ocr config model` | 切换模型。 |

## `ocr auth`

[使用 ChatGPT 登录（预览版）](../chatgpt-preview/)

```text
ocr auth login [--no-browser] [--new-account | --enable-plan] [--account <id>]
ocr auth status [--account <id>]
ocr auth select <saved-client-id>
ocr auth logout [--account <id>]
```

默认使用 `--provider chatgpt`。`--no-browser` 打印本地登录链接；`--enable-plan` 为已保存的账户请求授权。不支持设备码登录。

## `ocr llm`

| 命令 | 作用 |
| --- | --- |
| `ocr llm test [--provider <name>] [--model <name>]` | 发送测试请求，验证模型连接。 |
| `ocr llm providers [--json]` | 列出内置模型供应商。 |
| `ocr llm models` | 列出当前 ChatGPT 账户可用的模型。 |

| 参数 | 说明 |
|---|---|
| `--provider <name>` | 测试该 provider 而不是默认的 provider。无需条目的内置预设（见[单次运行的 LLM 选择](#per-run-llm-selection)）不需要条目即可使用。 |
| `--model <name>` | 为本次测试覆盖模型。 |

对于 `claude-code`，`URL:` 行会换成 `CLI:`，显示解析出的 `claude` 可执行文件；
当 provider 来自内置默认值时，`Source:` 显示 `claude CLI on PATH`。对于 `bedrock`，
该行会换成 `Region:` 和 `Profile:`。

## `ocr delegate` {#ocr-delegate}

[委托模式](../integrations/delegate/) · `ocr d` · `--format text` / `--format json`

```bash
ocr delegate preview --from main
ocr delegate rule --from main src/app.ts
```

## `ocr viewer`

[会话查看器](../viewer/)

`ocr v` · `--addr localhost:5483` · `--open auto`

```text
ocr viewer [--addr <host:port>] [--open auto|always|never]
```

## `ocr version`

`ocr version` · `ocr --version` · `ocr -V`

## `ocr completion` {#ocr-completion}

在当前终端启用命令补全：

**Bash**

```bash
source <(ocr completion bash)
```

**Zsh**

```zsh
autoload -Uz compinit && compinit
source <(ocr completion zsh)
```

**Fish**

```fish
ocr completion fish | source
```

**PowerShell**

```powershell
ocr completion powershell | Out-String | Invoke-Expression
```

## 提示与注意 {#tips-gotchas}

简短需求用 `--background`，长需求用 `--background-file`。CI 从 stdout 读取 JSON，保留 stderr 以便排错。

[结合需求审查](../reviewing-requirements/) · [CI/CD](../integrations/ci/) · [常见问题](../faq/)
