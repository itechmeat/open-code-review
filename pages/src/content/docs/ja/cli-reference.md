---
title: CLI リファレンス
---

## コマンド一覧 {#command-summary}

[共通オプション](#shared-options) · [JSON](#json) · [終了コード](#exit-codes)

| コマンド | 役割 |
| --- | --- |
| [`ocr review`](#ocr-review) | Git の変更をレビュー |
| [`ocr scan`](#ocr-scan) | ファイル全体をスキャン |
| [`ocr session`](#ocr-session) | 履歴の確認・比較・出力・削除 |
| [`ocr viewer`](#ocr-viewer) | セッションビューア |
| [`ocr rules`](#ocr-rules) | レビュールール |
| [`ocr config`](#ocr-config) | モデル設定 |
| [`ocr auth`](#ocr-auth) | ChatGPT サインインのプレビュー |
| [`ocr llm`](#ocr-llm) | プロバイダー一覧と接続テスト |
| [`ocr delegate`](#ocr-delegate) | デリゲーションモード |
| [`ocr completion`](#ocr-completion) | Bash, Zsh, Fish, PowerShell |
| [`ocr version`](#ocr-version) | バージョン、commit、プラットフォーム、ビルド日、GitHub URL を出力します。 |

## グローバルフラグ {#global-flags}

`ocr <コマンド> --help` で使用可能なオプションを確認します。`--color` は `auto`（既定）、`always`、`never`。自動ではパイプやファイルへの出力に色を付けません。

## `ocr review`

`ocr review [flags]` · `ocr r` · [コードレビュー](../review/) · [共通オプション](#shared-options)

リビジョンを省略すると、開始時点のステージ済み・未ステージの変更と無視対象外の未追跡ファイルをレビューします。その後の編集は含みません。コミットと範囲は併用できません。

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--commit <sha>` `-c` | — | 単一の commit をレビューします（その親との差分）。 |
| `--from <ref>` | — | 比較元のブランチやリビジョン。 |
| `--to <ref>` | `HEAD` | `--from` が必要。分岐後のコミットのみ。 |
| `--background-file <path>` `-B` | — | リポジトリルート基準。`--background` より優先。 |
| `--effort <level>` | 設定または `medium` | `low`、`medium`、`high` で最大 1、2、3 回。 |
| `--plan` | `false` | 今回のレビューに限り、必要なグループのみで計画を立てることを許可します。 |
| `--no-filter` | `false` | 各サブタスクのコメントを絞り込まずに表示。 |
| `--allow-partial` | `false` | レビュー結果は出力されたものの一部の対象ファイルが失敗した場合に、`3` ではなく `0` で終了します。部分的なレビューで呼び出し元を失敗させたくない場合に使います。 |
| `--analysis` | オフ | [動作と影響のレポート](../review/#analysis) (`text`, `json`) |
| `--analysis-max-tokens-budget <n>` | `0`（無制限） | 分析専用のトークン目安上限。 |

**併用不可:** `--analysis` + (`--preview`, `--resume`, `--format sarif`)

<details>
<summary>ワークスペースモード（デフォルト） · .gitignore · MCP</summary>

作業ツリーでは MCP を起動しません。8 MiB 超の新規未追跡ファイルはプレビューで `snapshot_size_limit` を確認します。競合は解消後に再試行します。コミット・範囲では対象の `.gitignore` は変更一覧を絞るだけです。分析の読み取りを防ぐには `--exclude` を使います。

</details>

## `ocr scan`

`ocr scan [flags]` · `ocr s` · [ファイルスキャン](../scan/) · [共通オプション](#shared-options)

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--path <list>` | リポジトリ全体 | ルートからの相対パスをカンマ区切りで指定。存在しない場合はエラー。 |
| `--batch <strategy>` | `by-language` | `none`, `by-language`, `by-directory` |
| `--no-plan` | `false` | ファイルごとの計画を省略。 |
| `--no-dedup` | `false` | バッチ内で重複を残す。 |
| `--no-summary` | `false` | プロジェクト概要を省略。 |

```bash
ocr scan --path src,lib --preview
```

## 共通オプション (`review`, `scan`) {#shared-options}

### 範囲とルール {#modes}

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | カレントディレクトリ | Git リポジトリのルート。 |
| `--rule <path>` | — | カスタム JSON レビュールールファイルのパス。プロジェクトレベルおよびグローバルの `rule.json` を上書きします。 |
| `--exclude <patterns>` | — | カンマ区切りのパターンを `rule.json` の除外条件に追加。 |
| `--include <patterns>` | — | 既定ではフィルタされる拡張子やパスでもレビュー対象にする gitignore 形式のパターン（カンマ区切り、例: `**/*.bat`）。`rule.json` の include とマージされます。`--exclude` が優先します。 |
| `--include-docs` | `false` | ドキュメントファイル（`**/*.{md,mdx,markdown,rst,adoc}`）も組み込みの `documentation.md` ルールでレビューします。文体ではなく、CHANGELOG の項目や記載されたフラグ・パス・例をコードと照合します。既定ではオフです。 |
| `--background <text>` `-b` | — | 今回の背景情報。 |
| `--preview` `-p` | `false` | モデルを使わずに対象と除外理由を表示。SARIF 不可。 |
| `--resume <session-id>` | — | 互換のある実行を再開。`--preview` 併用不可。 |

### モデルとリソース制限 {#per-run-llm-selection}

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--provider <name>` | — | 今回の実行で使う provider を選択します。`providers` と `custom_providers` の両方の名前に加え、エントリ不要の組み込みプリセット（[実行単位の LLM 選択](#per-run-llm-selection)を参照）も使用できます。 |
| `--model <name>` | — | 今回のみモデルを指定。 |
| `--concurrency <n>` | `8` | 並行してレビューするサブタスクの最大数。 |
| `--max-git-procs <n>` | `16` | レビューと分析で共有する Git 同時実行数。 |
| `--timeout <minutes>` | `15` | サブタスクごとの分数。レビューは設定ラウンド数を乗算。`0` は無制限。 |
| `--max-tools <n>` | `review` 100 / `scan` 60 | サブタスクのツール呼び出し回数。`0` は既定、`1`～`49` は `50`。 |
| `--max-tokens <n>` | `review` 200000 / `scan` 58888 | サブタスクの入力上限。`0` は保存値か既定値。 |
| `--max-tokens-budget <n>` | `0`（無制限） | 入出力の合計目安。結果が一部のみになる場合あり。 |

[詳細設定](../advanced-configuration/)

```bash
ocr review --from main --to HEAD                   # 組み込みのデフォルト: claude-code、opus
ocr review --provider claude-code --model sonnet   # providers.claude-code エントリは不要
ocr review --provider z-ai-coding --model <id>     # 今回の実行だけ別の provider
ocr config set provider z-ai-coding                # 永続的なデフォルト
```

`claude-code` provider は 2 つの環境変数を読み取ります:

| 変数 | デフォルト | 説明 |
|---|---|---|
| `OCR_CLAUDE_CODE_BIN` | `PATH` 上の `claude` | Claude Code 実行ファイルのパス。 |
| `OCR_CLAUDE_CODE_EFFORT` | `low` | `claude` に渡す推論の労力: `low`、`medium`、`high`、`xhigh`、`max`、または `auto`。 |

この provider、そのモデル、API の認証情報を `claude` プロセスから遠ざける仕組みについては
[設定](../configuration/#claude-code-subscription)を参照してください。

### 中断したレビューの再開 {#resuming-interrupted-reviews}

前回の範囲と入力を指定します（スキャンは `--path` も）。変更内容が異なる場合は新規実行します。レビュー再開時の切り替えには `--provider` または `--model` を明示します。

```bash
ocr session list
ocr review --from main --resume <session-id>
```

## 出力 {#output}

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--format <fmt>` `-f` | `text` | `text`, `json`, `sarif` (SARIF 2.1.0) |
| `--audience <who>` | `human` | `human` は進捗表示（JSON/SARIF は stderr）。`agent` は書式を変えずに進捗を非表示。 |
| `--output <path>` `-o` | 標準出力 | 色なし UTF-8 ファイル。`-` は標準出力。 |

### JSON {#json}

```bash
ocr review --format json --audience agent -o review.json
```

最終結果は単一の JSON オブジェクトです。`comments` が空でも完了とは限りません。`status` と `summary.files_reviewed` を確認します。スキップ時などは `summary` や `manifest` がない場合があります。プレビューは別形式です。

| フィールド | 説明 |
| --- | --- |
| `status` | `complete`, `partial`, `failed`, `skipped`。`manifest` なしでは `success`, `completed_with_warnings`, `completed_with_errors`. |
| `comments[]` | `path`, `start_line`, `end_line`, `content` · 任意: `severity`, `category`, `existing_code`, `suggestion_code` |
| `summary` | `files_reviewed`, `comments`, `input_tokens`, `output_tokens`, `total_tokens`, `cache_read_tokens`, `cache_write_tokens`, `elapsed`, `budget_exceeded` |
| `manifest.coverage` | `selected`, `completed`, `reused`, `failed`, `excluded`, `waived` |
| `tool_calls` | `total`, `by_tool`, `failure`, `failure_by_tool`, `failure_details` |
| `session_id`, `resume` | `--resume <session-id>` · `resumed_from`, `reused_files`, `rerun_files`, `previous_model`, `current_model` |
| `llm`, `trace_id` | `llm.model`, `llm.provider` · OpenTelemetry |
| `groups`, `project_summary` | レビューグループと任意のスキャン概要。 |
| `message`, `warnings`, `retry_report` | 概要、未完了の作業、再試行。 |
| `analysis`, `analysis_meta` | `--analysis` → `schema_version`, `review_status`, `analysis` (Markdown), `analysis_raw`, `analysis_meta.execution_status`, `analysis_meta.usage` |

### 終了コード (`ocr review`) {#exit-codes}

| コード | 意味 |
| --- | --- |
| `0` | 指摘の有無を問わず完了、スキップ、または予算のみが原因の一部完了。 |
| `1` | 致命的エラー。引数の誤り、LLM エンドポイントを解決できない、すべてのファイルごとのサブエージェントが失敗した、などです。エラーテキストは stderr に出力されます。 |
| `3` | 部分的なレビュー。結果（指摘、`session_id`、カバレッジ）は出力されましたが、一部の対象ファイルが失敗しました（プロバイダーのレート制限やタイムアウトなど）。stderr にセッションが示されます。失敗したファイルは `ocr review --resume <session-id>` と同じ `--from`/`--to`/`--commit` でレビューしてください。`--max-tokens-budget` だけでスキップされたファイルは数えず、`--allow-partial` を付けると `0` になります。 |

provider が実行全体でリクエストに応じなくなった場合（`claude-code` のサブスクリプション
使用量上限やセッション上限など）、OCR は以降のファイルをディスパッチせず、すでに得られた結果を保持し、
再開のヒントの前に `[ocr] Run stopped early: <reason>` を出力します。その後 `ocr review` は `3` で終了し、
1 つもファイルがレビューされていなければ `1` で終了します。`ocr scan` は少なくとも 1 つの
ファイルをスキャンしていれば `run_stopped` 警告とともに `0` で、そうでなければ `1` で終了します。

厳密な CI では `status` が `complete` で `tool_calls.failure_by_tool.code_comment` が 0 か未設定であることを確認します。重要度は別途確認してください。分析の失敗は終了コードに影響しません。

## `ocr session`

| コマンド | エイリアス | 役割 |
| --- | --- | --- |
| [`ocr session list`](#ocr-session-list) | `ocr sessions list`, `ocr session ls` | 保存されたレビューセッションを一覧表示します。 |
| [`ocr session show <id>`](#ocr-session-show) | `ocr sessions show <id>` | 1つのセッションとファイル単位のチェックポイントを表示します。 |
| [`ocr session comments <id>`](#ocr-session-comments) | `ocr sessions comments <id>` | 1つのセッションに記録されたレビューコメントを表示します。 |
| [`ocr session compare <before> <after>`](#ocr-session-compare) | `ocr session diff <before> <after>` | 2つのセッションの指摘を比較します：新規・継続・解決済み・未レビュー。 |
| [`ocr session export [id]`](#ocr-session-export) | — | 1つのセッションを自己完結型の HTML ファイルとしてエクスポートします。 |
| [`ocr session rm <id>`](#ocr-session-rm) | `ocr session delete <id>`, `ocr session remove <id>` | 保存済みのレビューセッションを1つ削除します。 |

### `ocr session list`

```bash
ocr session list --branch main --limit 5
```

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | カレントディレクトリ | セッションを一覧表示するリポジトリ。 |
| `--json` | `false` | セッションサマリーを JSON として出力します。 |
| `--limit <n>` | `20` | 一覧表示するセッション数を制限します。`0` は無制限です。 |
| `--branch <name>` | — | 大文字と小文字を区別して完全一致。`--limit` の前に適用。 |

### `ocr session show`

```bash
ocr session show <id> --json
```

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | すべてのリポジトリ | 指定した既存のリポジトリディレクトリにセッションの検索範囲を限定します。 |
| `--json` | `false` | セッションのメタデータとファイル単位の項目を JSON として出力します。 |

### `ocr session comments`

```bash
ocr session comments <id> --severity critical,high
```

| 引数 | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | カレントディレクトリ | セッションを確認するリポジトリ。 |
| `--json` | `false` | コメントを JSON 配列として出力します。 |
| `--severity <list>` | すべて | 含める重要度をカンマ区切りで指定します（`critical`、`high`、`medium`、`low`）。 |
| `--category <list>` | すべて | 含めるカテゴリをカンマ区切りで指定します（例: `bug`、`security`）。 |

### `ocr session compare`

```bash
ocr session compare <before> <after> --json
```

同一リポジトリで比較します。後の実行で未確認のファイルの指摘は `resolved` ではなく `not_reviewed` です。

| フラグ | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | カレントディレクトリ | 比較するセッションが属するリポジトリ。 |
| `--json` | `false` | 比較結果を JSON で出力します（`new`、`persisting`、`resolved`、`not_reviewed`）。 |

### `ocr session export`

```bash
ocr session export -o review.html
```

ID 省略時は最新セッション。オフライン HTML にソースコードが含まれるため共有前に確認します。

| フラグ | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | カレントディレクトリ | エクスポートするセッションが属するリポジトリ。 |
| `--output <path>`、`-o` | 標準出力 | HTML を標準出力ではなくファイルに書き出します。 |

### `ocr session rm`

セッションと付属の分析データを削除します。ID が重複する場合は `--repo` を指定。非対話の stdin では `--yes`（`-y`）なしで削除しません。

| フラグ | デフォルト | 説明 |
| --- | --- | --- |
| `--repo <path>` | すべてのリポジトリ | このリポジトリの下だけでセッションを探します。 |
| `--yes`、`-y` | `false` | 確認プロンプトを省略します。 |

`ocr session rm 9f2c1b4a-7e35-4d61-b2f0-6c8a41d9e72b --yes`

## `ocr rules`

あるファイルパスにどのルールが適用され、その出所はどこかを表示します。 [レビュールール](../review-rules/)

```text
ocr rules check [--repo <path>] [--rule <path>] <file>
```

## `ocr config`

[モデル設定](../configuration/) · [詳細設定](../advanced-configuration/)

| コマンド | 役割 |
| --- | --- |
| `ocr config set <key> <value>` | 設定値を `~/.opencodereview/config.json` に永続化します。 |
| `ocr config get [key]` | 保存済みの値を表示します（`ocr config get provider`、`ocr config get model`）。シークレットはマスクされます。key を省略するとファイル全体を表示します。 |
| `ocr config unset <key>` | 保存済みの設定値をクリアするか、カスタムプロバイダーまたは MCP サーバーを削除します。 |
| `ocr config provider` | 対話的なプロバイダー設定 TUI。 |
| `ocr config model` | 対話的な model 選択 TUI。 |

## `ocr auth`

[ChatGPT サインインのプレビュー](../chatgpt-preview/)

```text
ocr auth login [--no-browser] [--new-account | --enable-plan] [--account <id>]
ocr auth status [--account <id>]
ocr auth select <saved-client-id>
ocr auth logout [--account <id>]
```

既定は `--provider chatgpt`。`--no-browser` はローカル URL を表示。`--enable-plan` は保存済みアカウントの同意を要求。デバイスコード非対応。

## `ocr llm`

| コマンド | 役割 |
| --- | --- |
| `ocr llm test [--provider <name>] [--model <name>]` | 短い chat リクエストを送信し、設定されたエンドポイントを検証します。 |
| `ocr llm providers [--json]` | 組み込みの LLM プロバイダーをすべて一覧表示します。 |
| `ocr llm models` | 現在の ChatGPT アカウントのモデル一覧。 |

| フラグ | 説明 |
|---|---|
| `--provider <name>` | デフォルトの代わりにこの provider をテストします。エントリ不要の組み込みプリセット（[実行単位の LLM 選択](#per-run-llm-selection)を参照）はエントリなしで使えます。 |
| `--model <name>` | このテストのモデルを上書きします。 |

`claude-code` では `URL:` 行が `CLI:` に置き換わり、解決された `claude` 実行ファイルを表示します。provider が組み込みのデフォルトから選ばれた場合、`Source:` は `claude CLI on PATH` です。`bedrock` では `Region:` と `Profile:` に置き換わります。

## `ocr delegate` {#ocr-delegate}

[デリゲーションモード](../integrations/delegate/) · `ocr d` · `--format text` / `--format json`

```bash
ocr delegate preview --from main
ocr delegate rule --from main src/app.ts
```

## `ocr viewer`

[セッションビューア](../viewer/)

`ocr v` · `--addr localhost:5483` · `--open auto`

```text
ocr viewer [--addr <host:port>] [--open auto|always|never]
```

## `ocr version`

`ocr version` · `ocr --version` · `ocr -V`

## `ocr completion` {#ocr-completion}

現在のシェルで補完を有効にします。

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

## ヒントと注意点 {#tips-gotchas}

短い要件には `--background`、長い要件には `--background-file` を使います。CI では stdout の JSON と診断用の stderr を分けます。

[要件に基づくレビュー](../reviewing-requirements/) · [CI/CD](../integrations/ci/) · [FAQ](../faq/)
