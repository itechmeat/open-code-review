---
title: Часто задаваемые вопросы
---

## Конфигурация и запуск {#configuration-startup}

### `no valid LLM endpoint configured` {#no-valid-llm-endpoint-configured}

Выполните `ocr config provider` в терминале. Для модели вашего агента выберите делегирование. [Настройка модели](../configuration/) · [Режим делегирования](../integrations/delegate/)

Последняя строка ошибки указывает на последний источник цепочки: установите Claude Code и
войдите (`claude`, затем `/login`) или задайте `OCR_CLAUDE_CODE_BIN`, если он
установлен вне `PATH`, и OCR переключится на
[провайдер `claude-code`](../configuration/#claude-code-subscription).

### `ocr llm test` показывает неверный источник {#ocr-llm-test-shows-the-wrong-source}

Проверьте `Source`. Сохранённый провайдер приоритетнее адреса из окружения. Для одного запуска задайте `--provider`. [Расширенные настройки](../advanced-configuration/#configuration-file)

### Ошибка 401 / 403 от `ocr llm test` {#401-403-from-ocr-llm-test}

Проверьте провайдера, срок действия ключа и доступ к модели. Обновляйте ключ локально, а не в чате с агентом.

```bash
ocr llm test
```

### `not a git repository` {#not-a-git-repository}

Запустите в репозитории Git или укажите `--repo /path/to/repo`.

### "No tool calls parsed" (локальные модели / Ollama) {#no-tool-calls-parsed-local-models-ollama}

Проверьте поддержку вызовов инструментов у модели и API. Для медленной локальной модели проверьте тайм-аут. [Расширенные настройки](../advanced-configuration/#timeouts)

## Фильтрация и правила {#filtering-rules}

### Мой файл не проверяется {#my-file-isn-t-being-reviewed}

Добавьте `--preview` к исходной команде, чтобы увидеть причины исключения без вызова модели. Пример для последнего коммита:

```bash
ocr review --commit HEAD --preview
```

[Правила ревью](../review-rules/#how-files-are-filtered)

### Моё пользовательское правило не срабатывает {#my-custom-rule-isn-t-firing}

Проверьте `Source` и `Pattern`. Срабатывает первое совпадение, поэтому ставьте точный путь раньше общего.

```bash
ocr rules check src/api/user.go
```

## Ревью {#reviews}

### Для файла показано ноль комментариев — он действительно был проверен? {#a-file-shows-zero-comments-was-it-actually-reviewed}

Откройте **Files Reviewed** в `ocr viewer`. У проверенного файла может не быть замечаний. [Просмотр сессий](../viewer/)

### Превышен порог токенов {#token-threshold-exceeded}

Разбейте изменения на небольшие коммиты или исключите сгенерированные файлы. Сначала сузьте область проверки, затем меняйте лимиты.

### Как включить планирование ревью? {#how-do-i-enable-review-planning}

По умолчанию планирование ревью отключено. При запуске `ocr review --plan` OCR решает отдельно для каждой группы, нужно ли планирование. Флаг действует только для текущего запуска.

### "Max tool requests reached" {#max-tool-requests-reached}

Исчерпан лимит вызовов инструментов. Перед увеличением `--max-tools` проверьте повторяющиеся ошибки в сессии. [Просмотр сессий](../viewer/)

### Почему команда выдала замечания и вернула ошибку? {#some-sub-agents-fail-why-is-the-exit-code-non-zero}

После тайм-аута или ошибки провайдера часть изменений могла остаться без проверки. Перед повтором проверьте предупреждения и `manifest.coverage.failed`. [Коды завершения](../cli-reference/#exit-codes)

OCR изолирует ошибки отдельных файлов, чтобы один проблемный файл не прерывал
ревью 20 файлов: находки по остальным файлам всё равно выводятся. Но ревью
неполное, поэтому команда завершается с кодом `3`, а не `0`, и печатает в stderr
сессию для продолжения: `ocr review --resume <session-id>` с теми же
`--from`/`--to`/`--commit` проверит только файлы с ошибками. Полный сбой, когда
не завершился ни один субагент, даёт код `1`. Файлы, пропущенные только из-за
`--max-tokens-budget`, оставляют код `0`, а `--allow-partial` возвращает `0` для
любого частичного ревью. Проверьте `manifest.coverage.failed` в режиме JSON или
stderr в текстовом режиме, чтобы увидеть, какие файлы обработать не удалось.

## Вывод и интеграция {#output-integration}

### При `--audience agent` всё равно отображаются строки хода выполнения {#audience-agent-still-has-progress-lines}

`--audience agent` скрывает прогресс, но не ошибки в stderr. Сохраните JSON отдельно:

```bash
ocr review --audience agent --format json -o review.json
```

### `comments: []` {#json-output-is-filesreviewed-0-comments}

При `skipped` проверки не было. При `complete` выбранные файлы проверены без замечаний. [JSON](../cli-reference/#json)

### Где хранятся файлы JSONL сеансов? {#where-do-session-jsonls-live}

`<OCR_HOME>/sessions/` (`~/.opencodereview/sessions/`) · [Расширенные настройки](../advanced-configuration/)

## Производительность и стоимость {#performance-cost}

### Как определить стоимость токенов? {#how-can-i-tell-what-tokens-cost-what}

`ocr viewer` → **Token Usage** · [Просмотр сессий](../viewer/) · [Телеметрия](../telemetry/)

### Как уменьшить количество вызовов LLM? {#how-do-i-reduce-llm-calls}

Исключите сгенерированные файлы и попробуйте `--effort low`. Для крупных изменений задайте бюджет токенов и проверьте полноту результата. [Расширенные настройки](../advanced-configuration/)

```bash
ocr review --effort low --exclude '**/generated/**'
```

## Конфиденциальность и безопасность {#privacy-security}

### Отправляет ли OCR мой код куда-либо? {#does-ocr-send-my-code-anywhere}

`review` отправляет изменения и связанный код провайдеру, `scan` — целые файлы. При делегировании используется модель агента. В локальных журналах тоже может быть код. [Телеметрия](../telemetry/#content-logging)

### Можно ли скрыть секреты перед отправкой в LLM? {#can-i-redact-secrets-before-they-re-sent-to-the-llm}

OCR не скрывает секреты в файлах автоматически. Удалите их из изменений и контекста перед отправкой. Не публикуйте конфиденциальные журналы.

## Разное {#misc}

### Где находится журнал изменений? {#where-s-the-changelog}

[GitHub Releases](https://github.com/alibaba/open-code-review/releases)

### Как удалить OCR? {#how-do-i-uninstall}

[Установка](../installation/) · [Расширенные настройки](../advanced-configuration/)
