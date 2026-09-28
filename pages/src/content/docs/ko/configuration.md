---
title: 모델 설정
---

CLI 또는 기본 스킬은 한 번만 설정하세요. 에이전트에 리뷰를 위임하면 모델 설정이 필요 없습니다. [위임 모드](../integrations/delegate/)

## 모델 설정 {#configuring-a-model}

```bash
ocr config provider
```

공급자를 선택하고 인증한 뒤 모델을 선택하면 연결을 확인합니다. 나중에 모델을 바꾸려면 다음을 실행하세요.

```bash
ocr config model
```

## 연결 검증 {#verify-connectivity}

```bash
ocr llm test
```

[FAQ](../faq/) · [고급 설정](../advanced-configuration/)

## ChatGPT 로그인 미리보기

이 미리보기는 공개 Responses API용 내장 `chatgpt` provider를 추가합니다. API 키 환경 변수는 없습니다. 로그인, 동의 및 사용 제한은 [ChatGPT 미리보기 안내](../chatgpt-preview/)를 참조하세요.

## 리뷰 언어 설정 {#configuring-the-review-language}

설정 파일을 바꾸지 않고 이번 리뷰만 일본어로 받으려면 파일의 `language` 값을 지정하지 않거나 비워 둔 상태에서 다음 명령을 실행하세요.

```bash
OCR_LANGUAGE=Japanese ocr review
```

이후 리뷰에서도 한국어를 사용하려면 대신 언어를 설정 파일에 저장하세요.

```bash
ocr config set language Korean
```

저장된 `language` 값이 비어 있지 않으면 `OCR_LANGUAGE`보다 우선합니다. 둘 다 지정하지 않으면 리뷰 댓글은 영어로 작성됩니다.

- GitHub Actions: Action 입력에 `language: Japanese`를 지정하세요.
- GitLab CI, Bitbucket Pipelines, CodeUp CI, GitFlic CI: CI 변수 `OCR_LANGUAGE=Japanese`를 설정하세요.
- Gerrit: [Jenkins 예제](https://github.com/alibaba/open-code-review/blob/main/examples/gerrit_ci/Jenkinsfile)에서는 리뷰 전에 `ocr config set language Japanese`를 실행하세요.

## 내장 프로바이더 {#built-in-providers}

`ocr llm providers`로 설치된 CLI의 제공자, 프로토콜, 기본 URL을 확인하세요. 아래 표에는 API 키 환경 변수도 나와 있습니다.

`providers.<name>.api_key`가 설정되지 않으면 OCR이 해당 환경 변수를 확인합니다. `chatgpt`는 `ocr auth login`으로 로그인하세요.

<details>
<summary>제공자 설정 및 API 키 환경 변수</summary>

| 이름                  | 프로토콜          | Base URL                                                             | API 키 환경 변수                 |
| --------------------- | ----------------- | -------------------------------------------------------------------- | -------------------------------- |
<!-- docs:provider-rows -->

</details>

### Claude Code (구독) {#claude-code-subscription}

`claude-code`는 머신에 설치된 Claude Code CLI로 모든 요청을 처리합니다. OCR은 사용자가 직접 설치한, 수정되지 않은 `claude -p`를 실행하므로 리뷰 비용은 `claude`가 로그인한 계정, 보통 Claude 구독에 청구됩니다. URL, API 키, 설정 항목을 지정할 필요가 없으며 OCR은 Claude 자격 증명을 읽지 않습니다.

이 프로바이더는 내장 기본값이기도 합니다. 다른 어떤 소스도 엔드포인트를 설정하지 않았고([프로바이더 해석 순서](#provider-resolution-order) 참고) `claude` 실행 파일을 찾을 수 있으면, OCR은 `claude-code`와 `opus` 모델로 리뷰합니다.

```bash
ocr review --from main --to HEAD                    # 설정 파일 불필요
ocr review --provider claude-code --model sonnet    # 이번 실행만 다른 모델
ocr config set provider claude-code                 # 설정 파일에 고정
```

모델은 별칭(`opus`, `sonnet`, `haiku`, `fable`) 또는 전체 모델 ID입니다. 이 프로바이더는 어떤 `--model` 값이든 받으며, 실제로 쓸 수 있는지는 `claude` 로그인이 결정합니다.

| 변수 | 의미 |
|---|---|
| `OCR_CLAUDE_CODE_BIN` | `claude` 실행 파일 경로. 기본값은 `PATH`의 `claude`입니다. |
| `OCR_CLAUDE_CODE_EFFORT` | Claude Code에 전달하는 추론 강도: `low`(기본값), `medium`, `high`, `xhigh`, `max`, 또는 Claude Code에 맡기는 `auto`. |

`claude` 프로세스는 `ANTHROPIC_LOG`를 제외한 모든 `ANTHROPIC_*` 변수, `CLAUDE_CODE_USE_*` 백엔드 스위치(Bedrock, Vertex, Foundry, 게이트웨이), `CLAUDE_CODE_API_*` 엔드포인트와 키 설정, `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`를 제거한 환경에서 시작합니다. 그래서 셸에 export된 키나 게이트웨이 때문에 리뷰 과금이 구독에서 API로 조용히 바뀌는 일은 없습니다. Anthropic 약관은 수정되지 않은 Claude Code 바이너리를 통해서만 구독 사용을 허용합니다. 자세한 내용은 [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)를 참고하세요.

`ocr llm test`는 URL 대신 실행 파일을 표시합니다:

```
Source: claude CLI on PATH
CLI:    /usr/local/bin/claude
Model:  opus
✓ Connection test successful
```

`OCR_CLAUDE_CODE_BIN`이 실행 파일을 정했다면 `Source:`는 `OCR_CLAUDE_CODE_BIN`이고, 프로바이더를 `--provider`나 설정 파일로 골랐다면 `provider:claude-code`입니다.

Claude Code가 플랜의 사용량 한도나 세션 한도에 도달했다고 보고하면(`Claude AI usage limit reached`, `You've hit your limit`, `You've hit your session limit · resets 5pm (Europe/Belgrade)`) `ocr review`와 `ocr scan`은 남은 파일의 디스패치를 멈추고, 이미 나온 결과를 유지하며, `[ocr] Run stopped early: ...`를 출력합니다. Claude Code가 초기화 시각을 알려 주면 메시지 끝에 붙습니다. 이후 `ocr review`는 `ocr review --resume <id>` 안내와 함께 `3`으로 종료하고, `ocr scan`은 개별 파일이 실패했을 때처럼 `run_stopped` 경고와 `ocr scan --resume <id>` 안내를 남기고 `0`으로 종료합니다. 아직 아무것도 리뷰하지 못했다면 둘 다 `1`로 종료합니다. 한도가 초기화된 뒤 재개하거나 `--concurrency`를 낮추세요. 일시적인 요청 제한(HTTP `429`, `rate limit` 메시지, API 과부하)은 한도가 아닙니다. 요청은 2/4/8초 백오프로 최대 세 번 재시도되고, 그래도 실패하면 해당 파일만 실패합니다. `claude`가 로그인되어 있지 않거나 이 프로바이더에 비해 너무 오래된 경우에도 실행이 같은 방식으로 멈춥니다. `claude`를 실행해 `/login`하거나 Claude Code를 업데이트한 뒤 재개하세요.

### 프로바이더 해석 순서 {#provider-resolution-order}

`--provider`가 없으면 OCR은 완전한 엔드포인트를 주는 첫 번째 소스를 사용합니다:

1. 설정 파일 `~/.opencodereview/config.json`(`provider` 또는 레거시 `llm` 블록).
2. `OCR_LLM_URL` / `OCR_LLM_TOKEN` / `OCR_LLM_MODEL`.
3. `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`.
4. 셸 rc 파일에 있는 같은 export.
5. `PATH`의 Claude Code CLI(또는 `OCR_CLAUDE_CODE_BIN`): 프로바이더 `claude-code`, 모델 `opus`.

설정 파일이 항상 우선합니다. 설정 파일이 프로바이더를 지정했다면 설정이 잘못됐더라도 그 프로바이더의 오류가 그대로 보고되고, 반쯤 채운 `llm` 블록도 오류로 보고됩니다. 어느 쪽도 Claude Code로 대체되지 않습니다. 엔드포인트의 나머지 없이 `OCR_LLM_URL` / `OCR_LLM_TOKEN` 또는 `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN`만 설정한 경우도 마찬가지로, Claude 로그인으로 리뷰하는 대신 오류가 해당 변수를 알려 줍니다. `ocr config get provider`는 리뷰가 실제로 `claude-code`로 대체될 때만 이를 출력하고 그 출처를 stderr에 설명합니다. `llm` 블록, `OCR_LLM_*`, `ANTHROPIC_*`가 엔드포인트를 구성하는 동안에는 프로바이더가 설정되지 않았다고 알려 줍니다.

`ocr review`, `ocr scan`, `ocr llm test`의 `--provider <preset>`은 설정을 바꾸지 않고 이번 실행의 프로바이더를 고릅니다. 내장 프리셋은 API 키가 필요 없거나(`claude-code`, `bedrock`) 그 API 키 환경 변수가 설정돼 있으면 `providers.<name>` 항목 없이도, 설정 파일 없이도 동작합니다. 모델은 `--model`, 항목의 `model`, 최상위 `model`(`--provider`가 설정된 프로바이더를 가리킬 때만 유지), 프리셋 기본값 순으로 정해집니다. 기본값이 있는 프리셋은 `claude-code`뿐이므로 `bedrock`은 여전히 `--model`이 필요합니다. `--model`은 프리셋 모델 목록, 항목의 `models`, 그리고 항목이나 최상위 `model`에 설정된 모델을 받습니다. 프리셋 목록에 아직 없는 모델이어도 됩니다.

```bash
ocr review --provider z-ai-coding --model <id>    # 이번 실행만 다른 프로바이더
ocr config set provider z-ai-coding               # 기본값으로 지정
```

## 비공개 게이트웨이 {#private-gateway}

비공개 게이트웨이의 API 루트와 모델 ID를 지정하세요. 아래는 도구 호출을 지원하는 OpenAI Chat Completions 예시입니다. 테스트 전에 URL과 모델을 바꾸세요.

```bash
ocr config set provider gateway
ocr config set custom_providers.gateway.url https://gateway.example.com/v1
ocr config set custom_providers.gateway.protocol openai
ocr config set custom_providers.gateway.model my-model
ocr config set custom_providers.gateway.api_key "$GATEWAY_API_KEY"
ocr llm test
```

[고급 설정](../advanced-configuration/) · [CLI 레퍼런스](../cli-reference/)
