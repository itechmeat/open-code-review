---
title: 模型配置
---

直接使用 CLI 或原生 Skill 时只需配置一次。若由编程 Agent 代为审查，可跳过模型配置。 [委托模式](../integrations/delegate/)

## 配置模型

```bash
ocr config provider
```

根据提示选择供应商、完成认证并选择模型。OCR 会自动测试连接。以后切换模型时运行：

```bash
ocr config model
```

## 验证连通性 {#verify-connectivity}

```bash
ocr llm test
```

[常见问题](../faq/) · [高级配置](../advanced-configuration/)

## ChatGPT 登录预览版

如果你的 ChatGPT 套餐符合条件，可以[使用 ChatGPT 登录](../chatgpt-preview/)，无需单独配置 API Key。

## 配置审查语言

如果只想让本次审查用日语输出，又不想修改配置文件，请确保文件中的 `language` 未设置或为空：

```bash
OCR_LANGUAGE=Japanese ocr review
```

如果希望后续审查都使用中文，可以改为将语言保存到配置文件：

```bash
ocr config set language Chinese
```

配置文件中非空的 `language` 优先于 `OCR_LANGUAGE`。两者都未指定语言时，审查评论默认使用英文。

- GitHub Actions：设置 Action 输入 `language: Japanese`。
- GitLab CI、Bitbucket Pipelines、CodeUp CI 和 GitFlic CI：设置 CI 变量 `OCR_LANGUAGE=Japanese`。
- Gerrit：在 [Jenkins 示例](https://github.com/alibaba/open-code-review/blob/main/examples/gerrit_ci/Jenkinsfile)中，审查前运行 `ocr config set language Japanese`。

## 内置 provider

运行 `ocr llm providers`，查看本机 CLI 支持的供应商、协议和基础地址。下表还列出了对应的 API Key 环境变量。

未设置 `providers.<name>.api_key` 时，OCR 会检查对应的环境变量。`chatgpt` 使用 `ocr auth login` 登录。

<details>
<summary>供应商配置与 API Key 环境变量</summary>

| 名称                  | 协议              | Base URL                                                             | API key 环境变量                |
| --------------------- | ----------------- | -------------------------------------------------------------------- | ------------------------------- |
<!-- docs:provider-rows -->

</details>

### Claude Code（订阅） {#claude-code-subscription}

`claude-code` 通过本机安装的 Claude Code CLI 处理每一次请求：OCR 运行用户自己
安装的、未经修改的 `claude -p`，因此评审的费用计入 `claude` 当前登录的账户，
通常是 Claude 订阅。无需设置 URL、API key 或配置条目，OCR 也从不读取 Claude 的
凭据。

它同时是内置默认值：当其他来源都没有配置端点（见
[provider 解析顺序](#provider-resolution-order)）且能找到 `claude` 可执行文件时，
OCR 使用 `claude-code` 和 `opus` 模型进行评审。

```bash
ocr review --from main --to HEAD                    # 无需配置文件
ocr review --provider claude-code --model sonnet    # 本次运行换一个模型
ocr config set provider claude-code                 # 在配置文件中固定下来
```

模型可以是别名（`opus`、`sonnet`、`haiku`、`fable`），也可以是完整的模型 ID。
该 provider 接受任意 `--model` 值，能否使用由 `claude` 的登录决定。

| 变量 | 含义 |
|---|---|
| `OCR_CLAUDE_CODE_BIN` | `claude` 可执行文件的路径。默认使用 `PATH` 上的 `claude`。 |
| `OCR_CLAUDE_CODE_EFFORT` | 传给 Claude Code 的推理强度：`low`（默认）、`medium`、`high`、`xhigh`、`max`，或 `auto`（交由 Claude Code 决定）。 |

`claude` 进程启动时不带任何 `ANTHROPIC_*` 变量（`ANTHROPIC_LOG` 除外），
不带 `CLAUDE_CODE_USE_*` 后端开关（Bedrock、Vertex、Foundry、网关），不带
`CLAUDE_CODE_API_*` 地址与密钥设置，也不带 `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`，因此 shell 中导出的
key 或网关无法悄悄把评审从订阅计费切换到 API 计费。Anthropic 的条款只允许通过
未经修改的 Claude Code 程序使用订阅，详见
[Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)。

`ocr llm test` 用可执行文件代替 URL 显示：

```
Source: claude CLI on PATH
CLI:    /usr/local/bin/claude
Model:  opus
✓ Connection test successful
```

当由 `OCR_CLAUDE_CODE_BIN` 选定可执行文件时，`Source:` 显示 `OCR_CLAUDE_CODE_BIN`；
当 provider 由 `--provider` 或配置文件选定时，显示 `provider:claude-code`。

当 Claude Code 报告套餐的用量或会话上限已用尽（`Claude AI usage limit reached`、
`You've hit your limit`、`You've hit your session limit · resets 5pm (Europe/Belgrade)`）时，
`ocr review` 和 `ocr scan` 停止分发剩余的文件，保留已经得到的结果，并打印
`[ocr] Run stopped early: ...`；若 Claude Code 给出了重置时间，消息末尾会附上它。
随后 `ocr review` 以 `3` 退出，附带 `ocr review --resume <id>` 提示；`ocr scan` 与单个
文件失败时一样以 `0` 退出，附带 `run_stopped` 警告和 `ocr scan --resume <id>` 提示。
尚未评审任何文件时，两者都以 `1` 退出。请在上限重置后续跑，或降低 `--concurrency`。
临时限流（HTTP `429`、`rate limit` 消息或 API 过载）不属于上限：请求会按 2/4/8 秒的
退避最多重试三次，之后仅该文件失败。
`claude` 未登录或版本过旧、无法支持该 provider 时，运行也会以同样方式停止：运行
`claude` 并执行 `/login`，或更新 Claude Code，然后续跑。

### provider 解析顺序 {#provider-resolution-order}

不传 `--provider` 时，OCR 使用第一个能给出完整端点的来源：

1. 配置文件 `~/.opencodereview/config.json`（`provider`，或旧版 `llm` 配置块）。
2. `OCR_LLM_URL` / `OCR_LLM_TOKEN` / `OCR_LLM_MODEL`。
3. `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`。
4. shell rc 文件中的同名导出。
5. `PATH` 上的 Claude Code CLI（或 `OCR_CLAUDE_CODE_BIN`）：provider `claude-code`，模型 `opus`。

配置文件始终优先。配置文件中指定的 provider 即使配置有误也会保留其错误，填了一半的
`llm` 配置块同样会报错；两者都不会回退到 Claude Code。只设置了
`OCR_LLM_URL` / `OCR_LLM_TOKEN` 或 `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN`
而缺少其余端点设置时也是如此：错误信息会点名这些变量，而不会改用 Claude 登录进行评审。
只有评审确实会回退到 `claude-code` 时，`ocr config get provider` 才打印它，并在
stderr 上说明来源；当端点由 `llm` 配置块、`OCR_LLM_*` 或 `ANTHROPIC_*` 配置时，
它会报告未设置 provider。

`ocr review`、`ocr scan` 和 `ocr llm test` 上的 `--provider <preset>` 为单次运行选择
provider，不修改配置。内置预设在不需要 API key（`claude-code`、`bedrock`）或其 API key
环境变量已设置时，无需 `providers.<name>` 条目，也无需配置文件。模型依次取自
`--model`、条目的 `model`、顶层 `model`（仅当 `--provider` 指向已配置的 provider 时保留）、
预设默认值；只有 `claude-code` 有默认值，因此 `bedrock` 仍然需要 `--model`。
`--model` 接受预设的模型列表、条目的 `models`，以及条目或顶层 `model` 中设置的任何模型，
即使预设列表尚未收录它。

```bash
ocr review --provider z-ai-coding --model <id>    # 本次运行换一个 provider
ocr config set provider z-ai-coding               # 设为默认
```

## 私有网关 {#private-gateway}

连接私有网关时，使用网关提供的 API 根地址和模型 ID。以下示例要求网关支持 OpenAI Chat Completions 和工具调用。测试前请替换地址和模型。

```bash
ocr config set provider gateway
ocr config set custom_providers.gateway.url https://gateway.example.com/v1
ocr config set custom_providers.gateway.protocol openai
ocr config set custom_providers.gateway.model my-model
ocr config set custom_providers.gateway.api_key "$GATEWAY_API_KEY"
ocr llm test
```

[高级配置](../advanced-configuration/) · [CLI 参考](../cli-reference/)
