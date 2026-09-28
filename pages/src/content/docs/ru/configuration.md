---
title: Настройка модели
---

Для CLI и нативного навыка настройте модель один раз. При делегировании агенту настройка не нужна. [Режим делегирования](../integrations/delegate/)

## Настройка модели

```bash
ocr config provider
```

Выберите провайдера, пройдите авторизацию и выберите модель. OCR проверит соединение. Чтобы сменить модель:

```bash
ocr config model
```

## Проверка подключения {#verify-connectivity}

```bash
ocr llm test
```

[FAQ](../faq/) · [Расширенные настройки](../advanced-configuration/)

## Предварительная версия входа через ChatGPT

В предварительной версии добавлен встроенный провайдер `chatgpt` для публичного API Responses. Переменной окружения API-ключа нет. Условия входа, согласия и использования описаны в [руководстве по предварительной версии ChatGPT](../chatgpt-preview/).

## Настройка языка ревью

Чтобы получить комментарии на японском только для одного ревью, не меняя файл конфигурации, оставьте параметр `language` в файле незаданным или пустым:

```bash
OCR_LANGUAGE=Japanese ocr review
```

Если для последующих ревью нужен русский язык, сохраните его в файле конфигурации:

```bash
ocr config set language Russian
```

Непустое значение `language` в файле имеет приоритет над `OCR_LANGUAGE`. Если язык не указан ни там, ни там, комментарии будут на английском.

- GitHub Actions: задайте входной параметр `language: Japanese`.
- GitLab CI, Bitbucket Pipelines, CodeUp CI и GitFlic CI: задайте переменную CI `OCR_LANGUAGE=Japanese`.
- Gerrit: в [примере для Jenkins](https://github.com/alibaba/open-code-review/blob/main/examples/gerrit_ci/Jenkinsfile) перед проверкой выполните `ocr config set language Japanese`.

## Встроенные провайдеры

Команда `ocr llm providers` показывает провайдеров, протоколы и базовые URL установленной версии CLI. В таблице также указаны переменные окружения для ключей API.

Если `providers.<name>.api_key` не задан, OCR проверяет соответствующую переменную окружения. Для `chatgpt` используйте `ocr auth login`.

<details>
<summary>Настройки провайдеров и переменные окружения для ключей API</summary>

| Имя                   | Протокол          | Базовый URL                                                          | Переменная окружения для API-ключа    |
| --------------------- | ----------------- | -------------------------------------------------------------------- | ------------------------------------- |
<!-- docs:provider-rows -->

</details>

### Claude Code (подписка) {#claude-code-subscription}

`claude-code` обрабатывает каждый запрос через Claude Code CLI, установленный на
машине: OCR запускает собственный, немодифицированный `claude -p` пользователя,
поэтому ревью оплачивается тем аккаунтом, под которым вошёл `claude`, обычно
подпиской Claude. URL, API-ключ и запись в конфигурации не нужны, а учётные
данные Claude OCR никогда не читает.

Этот провайдер также встроен по умолчанию: если ни один другой источник не
задаёт эндпоинт (см. [Порядок выбора провайдера](#provider-resolution-order)) и
исполняемый файл `claude` найден, OCR проводит ревью через `claude-code` с
моделью `opus`.

```bash
ocr review --from main --to HEAD                    # файл конфигурации не нужен
ocr review --provider claude-code --model sonnet    # другая модель на один запуск
ocr config set provider claude-code                 # закрепить в файле конфигурации
```

Модель задаётся псевдонимом (`opus`, `sonnet`, `haiku`, `fable`) или полным
идентификатором. Этот провайдер принимает любое значение `--model`; что именно
доступно, решает вход в `claude`.

| Переменная | Назначение |
|---|---|
| `OCR_CLAUDE_CODE_BIN` | Путь к исполняемому файлу `claude`. По умолчанию — `claude` из `PATH`. |
| `OCR_CLAUDE_CODE_EFFORT` | Уровень рассуждений, передаваемый Claude Code: `low` (по умолчанию), `medium`, `high`, `xhigh`, `max` или `auto`, чтобы выбор сделал сам Claude Code. |

Процесс `claude` запускается без переменных `ANTHROPIC_*` (кроме
`ANTHROPIC_LOG`), без переключателей бэкенда `CLAUDE_CODE_USE_*` (Bedrock,
Vertex, Foundry, шлюзы), без настроек адреса и ключа `CLAUDE_CODE_API_*` и без
`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`, поэтому
ключ или шлюз, экспортированные в оболочке, не могут незаметно перевести оплату
ревью с подписки на API. Условия Anthropic разрешают использовать подписку только
через немодифицированный исполняемый файл Claude Code; см.
[Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance).

`ocr llm test` вместо URL показывает исполняемый файл:

```
Source: claude CLI on PATH
CLI:    /usr/local/bin/claude
Model:  opus
✓ Connection test successful
```

`Source:` показывает `OCR_CLAUDE_CODE_BIN`, если исполняемый файл выбран этой
переменной, и `provider:claude-code`, если провайдер выбран через `--provider`
или файл конфигурации.

Когда Claude Code сообщает, что лимит использования или сессионный лимит тарифа
исчерпан (`Claude AI usage limit reached`, `You've hit your limit`,
`You've hit your session limit · resets 5pm (Europe/Belgrade)`), `ocr review` и
`ocr scan` прекращают отправку оставшихся файлов, сохраняют уже полученные
результаты и выводят `[ocr] Run stopped early: ...`, а если Claude Code называет
время сброса, оно стоит в конце сообщения. Затем `ocr review` завершается с кодом
`3` и подсказкой `ocr review --resume <id>`, а `ocr scan`, как и при ошибке
отдельных файлов, завершается с кодом `0`, предупреждением `run_stopped` и
подсказкой `ocr scan --resume <id>`. Если ничего ещё не проверено, оба
завершаются с кодом `1`. Продолжите после сброса лимита или уменьшите
`--concurrency`. Кратковременное ограничение частоты (HTTP `429`, сообщение
`rate limit` или перегрузка API) лимитом не считается: запрос повторяется до
трёх раз с паузами 2/4/8 с, и только после этого ошибкой завершается один этот
файл. Точно так же запуск останавливается, если `claude` не авторизован или
слишком стар для этого провайдера: запустите `claude` и выполните `/login` или
обновите Claude Code, затем продолжите.

### Порядок выбора провайдера {#provider-resolution-order}

Без `--provider` OCR берёт первый источник, который даёт полный эндпоинт:

1. Файл конфигурации `~/.opencodereview/config.json` (`provider` или устаревший блок `llm`).
2. `OCR_LLM_URL` / `OCR_LLM_TOKEN` / `OCR_LLM_MODEL`.
3. `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`.
4. Те же экспорты в rc-файлах оболочки.
5. Claude Code CLI из `PATH` (или `OCR_CLAUDE_CODE_BIN`): провайдер `claude-code`, модель `opus`.

Файл конфигурации всегда имеет приоритет. Если в нём указан провайдер, его
ошибки сохраняются даже при неверной настройке, а наполовину заполненный блок
`llm` тоже выдаёт ошибку; ни то ни другое не переключается на Claude Code.
То же касается `OCR_LLM_URL` / `OCR_LLM_TOKEN` или `ANTHROPIC_BASE_URL` /
`ANTHROPIC_AUTH_TOKEN`, заданных без остальной части адреса: ошибка называет
их, и ревью не уходит на вход Claude.
`ocr config get provider` выводит `claude-code`, только когда ревью
действительно перейдёт на него, и поясняет источник в stderr; если адрес задают
блок `llm`, `OCR_LLM_*` или `ANTHROPIC_*`, команда сообщает, что провайдер не
задан.

`--provider <preset>` в `ocr review`, `ocr scan` и `ocr llm test` выбирает
провайдера на один запуск, не меняя конфигурацию. Встроенный пресет работает без
записи `providers.<name>` и без файла конфигурации, если ему не нужен API-ключ
(`claude-code`, `bedrock`) или если задана его переменная с API-ключом. Модель
берётся из `--model`, затем из `model` записи, затем из верхнеуровневого `model`
(он сохраняется, только если `--provider` называет настроенного провайдера),
затем из значения пресета по умолчанию; оно есть только у `claude-code`, поэтому
`bedrock` по-прежнему требует `--model`. `--model` принимает список моделей
пресета, `models` записи и любую модель, указанную в `model` записи или на
верхнем уровне, даже если списку пресета она ещё не известна.

```bash
ocr review --provider z-ai-coding --model <id>    # другой провайдер на один запуск
ocr config set provider z-ai-coding               # сделать провайдером по умолчанию
```

## Частные шлюзы {#private-gateway}

Укажите корневой адрес API и ID модели своего шлюза. Пример для OpenAI Chat Completions с вызовами инструментов. Замените адрес и модель перед проверкой.

```bash
ocr config set provider gateway
ocr config set custom_providers.gateway.url https://gateway.example.com/v1
ocr config set custom_providers.gateway.protocol openai
ocr config set custom_providers.gateway.model my-model
ocr config set custom_providers.gateway.api_key "$GATEWAY_API_KEY"
ocr llm test
```

[Расширенные настройки](../advanced-configuration/) · [Справочник CLI](../cli-reference/)
