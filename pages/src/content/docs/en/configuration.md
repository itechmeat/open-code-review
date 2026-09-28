---
title: Model Configuration
---

Connect a model once to use the CLI or the native skill. If your coding agent performs the review itself, skip provider setup. [Delegation Mode](../integrations/delegate/)

## Configuring a model

```bash
ocr config provider
```

Choose a provider, authenticate and select a model. OCR checks the connection. To switch models later:

```bash
ocr config model
```

## Verify connectivity

```bash
ocr llm test
```

[FAQ](../faq/) · [Advanced Configuration](../advanced-configuration/)

## Sign in with ChatGPT preview

This preview adds the `chatgpt` built-in provider for the public Responses API. It has no API-key environment variable. See the [ChatGPT preview guide](../chatgpt-preview/) for sign-in, consent and usage restrictions.

## Configuring the review language

To request Japanese for one review without changing the config file, leave
`language` unset or empty in that file:

```bash
OCR_LANGUAGE=Japanese ocr review
```

Alternatively, save a language for future reviews:

```bash
ocr config set language Chinese
```

A non-empty saved `language` takes precedence over `OCR_LANGUAGE`. If neither
supplies a language, review comments default to English.

- GitHub Actions: set the Action input `language: Japanese`.
- GitLab CI, Bitbucket Pipelines, CodeUp CI and GitFlic CI: set `OCR_LANGUAGE=Japanese` in CI variables.
- Gerrit: in the [Jenkins example](https://github.com/alibaba/open-code-review/blob/main/examples/gerrit_ci/Jenkinsfile), run `ocr config set language Japanese` before the review.

## Built-in providers

Run `ocr llm providers` to see the providers, protocols and base URLs in your installed CLI. The table also lists the API key environment variables.

If `providers.<name>.api_key` is unset, OCR checks the corresponding environment variable. For `chatgpt`, use `ocr auth login`.

<details>
<summary>Provider settings and API key variables</summary>

| Name                  | Protocol          | Base URL                                                             | API key env var                       |
| --------------------- | ----------------- | -------------------------------------------------------------------- | ------------------------------------- |
<!-- docs:provider-rows -->

</details>

### Claude Code (subscription)

`claude-code` serves every request through the Claude Code CLI installed on
the machine: OCR runs the user's own, unmodified `claude -p`, so the review is
billed to whatever `claude` is logged in with, typically a Claude
subscription. There is no URL, API key or config entry to set, and OCR never
reads the Claude credentials.

It is also the built-in default: when no other source configures an endpoint
(see [Provider resolution order](#provider-resolution-order)) and a `claude`
binary is found, OCR reviews with `claude-code` and the `opus` model.

```bash
ocr review --from main --to HEAD                    # no config file needed
ocr review --provider claude-code --model sonnet    # another model for one run
ocr config set provider claude-code                 # pin it in the config file
```

The model is an alias (`opus`, `sonnet`, `haiku`, `fable`) or a full model ID.
Any `--model` value is accepted for this provider; the `claude` login decides
what it may use.

| Variable | Meaning |
|---|---|
| `OCR_CLAUDE_CODE_BIN` | Path of the `claude` executable. Defaults to `claude` on `PATH`. |
| `OCR_CLAUDE_CODE_EFFORT` | Reasoning effort passed to Claude Code: `low` (default), `medium`, `high`, `xhigh`, `max`, or `auto` to leave the choice to Claude Code. |

The `claude` process starts without any `ANTHROPIC_*` variable except
`ANTHROPIC_LOG`, without the `CLAUDE_CODE_USE_*` backend switches (Bedrock,
Vertex, Foundry, gateways), the `CLAUDE_CODE_API_*` endpoint and key settings
and `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`, so a
key or gateway exported in the shell cannot silently move the review from the
subscription to API billing. Anthropic's terms allow subscription use only
through the unmodified Claude Code binary; see
[Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance).

`ocr llm test` names the executable in place of a URL:

```
Source: claude CLI on PATH
CLI:    /usr/local/bin/claude
Model:  opus
✓ Connection test successful
```

`Source:` reads `OCR_CLAUDE_CODE_BIN` when that variable chose the binary and
`provider:claude-code` when the provider was selected by `--provider` or the
config file.

When Claude Code reports that the plan's usage or session limit is reached
(`Claude AI usage limit reached`, `You've hit your limit`, `You've hit your
session limit · resets 5pm (Europe/Belgrade)`), `ocr review` and `ocr scan`
stop dispatching the remaining files, keep the results already produced and
print `[ocr] Run stopped early: ...`, ending with the reset time when Claude
Code names one. `ocr review` then exits `3` with an `ocr review --resume <id>`
hint; `ocr scan` exits `0`, as it does when single files fail, with a
`run_stopped` warning and an `ocr scan --resume <id>` hint. Both exit `1` when
nothing was reviewed yet. Resume after the limit resets, or lower
`--concurrency`. A transient throttle (HTTP `429`, a `rate limit` message or
an overloaded API) is not a limit: the request is retried up to three times
with a 2/4/8 s backoff before that one file fails.
A missing login or a `claude` CLI too old for this provider stops the run the
same way: run `claude` and use `/login`, or update Claude Code, then resume.

### Provider resolution order

Without `--provider`, OCR uses the first source that yields a complete
endpoint:

1. The config file `~/.opencodereview/config.json` (`provider`, or the legacy `llm` block).
2. `OCR_LLM_URL` / `OCR_LLM_TOKEN` / `OCR_LLM_MODEL`.
3. `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`.
4. The same exports found in shell rc files.
5. The Claude Code CLI on `PATH` (or `OCR_CLAUDE_CODE_BIN`): provider `claude-code`, model `opus`.

The config file always wins. A config file that names a provider keeps that
provider's errors, even when it is misconfigured, and a half-filled `llm` block
is reported as an error; neither falls back to Claude Code. The same holds for
`OCR_LLM_URL` / `OCR_LLM_TOKEN` or `ANTHROPIC_BASE_URL` /
`ANTHROPIC_AUTH_TOKEN` set without the rest of their endpoint: the error names
them instead of reviewing on the Claude login.
`ocr config get provider` prints `claude-code` only when a review would fall
back to it, and explains the source on stderr; while an `llm` block,
`OCR_LLM_*` or `ANTHROPIC_*` configures the endpoint it reports that no
provider is set.

`--provider <preset>` on `ocr review`, `ocr scan` and `ocr llm test` selects a
provider for one run without changing the config. A built-in preset works
without a `providers.<name>` entry, and without a config file, when it needs no
API key (`claude-code`, `bedrock`) or when its API key variable is set. The
model comes from `--model`, else the entry's `model`, else the top-level
`model` (kept only when `--provider` names the configured provider), else the
preset default; only `claude-code` has one, so `bedrock` still needs `--model`.
`--model` accepts the preset's model list, the entry's `models`, and any model
set in the entry's or the top-level `model`, even one the preset list does not
know yet.

```bash
ocr review --provider z-ai-coding --model <id>    # another provider for one run
ocr config set provider z-ai-coding               # make it the default
```

## Private gateways {#private-gateway}

For a private gateway, use its API root and exact model ID. This example assumes OpenAI Chat Completions with tool calling. Replace the URL and model before testing.

```bash
ocr config set provider gateway
ocr config set custom_providers.gateway.url https://gateway.example.com/v1
ocr config set custom_providers.gateway.protocol openai
ocr config set custom_providers.gateway.model my-model
ocr config set custom_providers.gateway.api_key "$GATEWAY_API_KEY"
ocr llm test
```

[Advanced Configuration](../advanced-configuration/) · [CLI Reference](../cli-reference/)
