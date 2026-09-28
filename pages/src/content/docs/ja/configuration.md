---
title: モデル設定
---

CLI またはネイティブスキルを使う場合は一度だけ設定します。エージェントにレビューを委託する場合は不要です。 [デリゲーションモード](../integrations/delegate/)

## モデルを設定する

```bash
ocr config provider
```

プロバイダーを選択し、認証してモデルを選ぶと接続が確認されます。後からモデルを変更するには：

```bash
ocr config model
```

## 接続性を検証する {#verify-connectivity}

```bash
ocr llm test
```

[FAQ](../faq/) · [詳細設定](../advanced-configuration/)

## ChatGPT サインインのプレビュー

このプレビューでは公開 Responses API 用の組み込み `chatgpt` provider が追加されます。API key 環境変数はありません。 サインイン、同意、利用制限は[ChatGPT プレビューガイド](../chatgpt-preview/)を参照してください。

## レビュー言語を設定する

設定ファイルを変更せず、今回のレビューだけ日本語で出力するには、ファイル内の `language` を未設定または空にして次のように実行します。

```bash
OCR_LANGUAGE=Japanese ocr review
```

今後のレビューでも日本語を使う場合は、代わりに言語を保存します。

```bash
ocr config set language Japanese
```

保存した `language` が空でなければ、`OCR_LANGUAGE` より優先されます。どちらにも言語の指定がない場合、レビューコメントは英語になります。

- GitHub Actions：Action の入力に `language: Japanese` を指定します。
- GitLab CI、Bitbucket Pipelines、CodeUp CI、GitFlic CI：CI 変数に `OCR_LANGUAGE=Japanese` を設定します。
- Gerrit：[Jenkins の例](https://github.com/alibaba/open-code-review/blob/main/examples/gerrit_ci/Jenkinsfile)ではレビューの前に `ocr config set language Japanese` を実行します。

## 組み込み provider

`ocr llm providers` を実行すると、インストール済みの CLI が対応するプロバイダー、プロトコル、ベース URL を確認できます。表には API キーの環境変数も示します。

`providers.<name>.api_key` が未設定の場合、OCR は対応する環境変数を確認します。`chatgpt` では `ocr auth login` を使います。

<details>
<summary>プロバイダーの設定と API キーの環境変数</summary>

| 名称                  | プロトコル        | Base URL                                                             | API key 環境変数                 |
| --------------------- | ----------------- | -------------------------------------------------------------------- | -------------------------------- |
<!-- docs:provider-rows -->

</details>

### Claude Code（サブスクリプション） {#claude-code-subscription}

`claude-code` は、マシンにインストールされた Claude Code CLI ですべてのリクエストを
処理します。OCR はユーザー自身がインストールした無改変の `claude -p` を実行するため、
レビューの料金は `claude` がログインしているアカウント、通常は Claude
サブスクリプションに計上されます。URL、API キー、設定エントリはいずれも不要で、
OCR が Claude の認証情報を読み取ることはありません。

これは組み込みのデフォルトでもあります。ほかのどのソースもエンドポイントを設定して
おらず（[provider の解決順序](#provider-resolution-order)を参照）、`claude`
実行ファイルが見つかった場合、OCR は `claude-code` と `opus` モデルでレビューします。

```bash
ocr review --from main --to HEAD                    # 設定ファイルは不要
ocr review --provider claude-code --model sonnet    # 今回の実行だけ別のモデル
ocr config set provider claude-code                 # 設定ファイルに固定する
```

モデルにはエイリアス（`opus`、`sonnet`、`haiku`、`fable`）または完全なモデル ID を
指定します。この provider はどの `--model` の値も受け付け、使えるかどうかは `claude`
のログインが決めます。

| 変数 | 意味 |
|---|---|
| `OCR_CLAUDE_CODE_BIN` | `claude` 実行ファイルのパス。デフォルトは `PATH` 上の `claude`。 |
| `OCR_CLAUDE_CODE_EFFORT` | Claude Code に渡す推論の労力: `low`（デフォルト）、`medium`、`high`、`xhigh`、`max`、または Claude Code に任せる `auto`。 |

`claude` プロセスは `ANTHROPIC_LOG` 以外のすべての `ANTHROPIC_*` 変数、
`CLAUDE_CODE_USE_*` のバックエンド切り替え（Bedrock、Vertex、Foundry、ゲートウェイ）、
`CLAUDE_CODE_API_*` のエンドポイントとキーの設定、`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` を取り除いた
環境で起動します。そのため、シェルでエクスポートされたキーやゲートウェイによって、
レビューの課金がサブスクリプションから API へ黙って切り替わることはありません。
Anthropic の規約では、サブスクリプションの利用は無改変の Claude Code
バイナリを通じてのみ認められています。詳しくは
[Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) を参照してください。

`ocr llm test` は URL の代わりに実行ファイルを表示します:

```
Source: claude CLI on PATH
CLI:    /usr/local/bin/claude
Model:  opus
✓ Connection test successful
```

`OCR_CLAUDE_CODE_BIN` が実行ファイルを決めた場合、`Source:` は
`OCR_CLAUDE_CODE_BIN` になり、provider が `--provider` または設定ファイルで
選ばれた場合は `provider:claude-code` になります。

Claude Code がプランの使用量上限またはセッション上限に達したと報告すると
（`Claude AI usage limit reached`、`You've hit your limit`、
`You've hit your session limit · resets 5pm (Europe/Belgrade)`）、`ocr review` と
`ocr scan` は残りのファイルのディスパッチを止め、すでに得られた結果を保持し、
`[ocr] Run stopped early: ...` を出力します。Claude Code がリセット時刻を示した場合は
メッセージの末尾に含まれます。その後 `ocr review` は `ocr review --resume <id>` の
ヒントとともに `3` で終了し、`ocr scan` は個々のファイルが失敗したときと同じく
`run_stopped` 警告と `ocr scan --resume <id>` のヒントを出して `0` で終了します。
まだ何もレビューされていなければ、どちらも `1` で終了します。上限がリセットされてから
再開するか、`--concurrency` を下げてください。一時的なスロットリング（HTTP `429`、
`rate limit` メッセージ、API の過負荷）は上限ではありません。リクエストは 2/4/8 秒の
バックオフで最大 3 回再試行され、それでも失敗した場合はそのファイルだけが失敗します。
`claude` がログインしていない場合や、このプロバイダーには古すぎる場合も、同じように
実行が止まります。`claude` を起動して `/login` するか Claude Code を更新してから再開してください。

### provider の解決順序 {#provider-resolution-order}

`--provider` を指定しない場合、OCR は完全なエンドポイントを得られた最初のソースを
使います:

1. 設定ファイル `~/.opencodereview/config.json`（`provider`、または従来の `llm` ブロック）。
2. `OCR_LLM_URL` / `OCR_LLM_TOKEN` / `OCR_LLM_MODEL`。
3. `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_MODEL`。
4. shell rc ファイル内の同じエクスポート。
5. `PATH` 上の Claude Code CLI（または `OCR_CLAUDE_CODE_BIN`）: provider `claude-code`、モデル `opus`。

設定ファイルが常に優先されます。設定ファイルが provider を指定している場合は、
設定に誤りがあってもその provider のエラーがそのまま返され、途中までしか書かれて
いない `llm` ブロックもエラーとして報告されます。どちらも Claude Code に
フォールバックしません。`OCR_LLM_URL` / `OCR_LLM_TOKEN` や
`ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` だけが設定され、エンドポイントの
残りが欠けている場合も同じで、Claude のログインでレビューする代わりに、
エラーがそれらの変数を示します。
`ocr config get provider` は、レビューが実際に `claude-code` へフォールバックする
場合にだけそれを出力し、その出所を stderr で説明します。`llm` ブロック、
`OCR_LLM_*`、`ANTHROPIC_*` がエンドポイントを構成している間は、provider が
未設定であることを報告します。

`ocr review`、`ocr scan`、`ocr llm test` の `--provider <preset>` は、設定を変えずに
今回の実行の provider を選びます。組み込みプリセットは、API キーが不要な場合
（`claude-code`、`bedrock`）またはその API キー環境変数が設定されている場合、
`providers.<name>` エントリがなくても、設定ファイルがなくても動作します。モデルは
`--model`、エントリの `model`、トップレベルの `model`（`--provider` が設定済みの
provider を指す場合にのみ保持）、プリセットのデフォルトの順に決まります。
デフォルトを持つのは `claude-code` だけなので、`bedrock` には引き続き `--model` が
必要です。`--model` はプリセットのモデル一覧、エントリの `models`、そしてエントリまたは
トップレベルの `model` に設定されたモデルを受け付けます。プリセット一覧にまだない
モデルでも構いません。

```bash
ocr review --provider z-ai-coding --model <id>    # 今回の実行だけ別の provider
ocr config set provider z-ai-coding               # デフォルトにする
```

## プライベートゲートウェイ {#private-gateway}

プライベートゲートウェイの API ルートとモデル ID を指定します。次はツール呼び出し対応の OpenAI Chat Completions の例です。テスト前に URL とモデルを置き換えます。

```bash
ocr config set provider gateway
ocr config set custom_providers.gateway.url https://gateway.example.com/v1
ocr config set custom_providers.gateway.protocol openai
ocr config set custom_providers.gateway.model my-model
ocr config set custom_providers.gateway.api_key "$GATEWAY_API_KEY"
ocr llm test
```

[詳細設定](../advanced-configuration/) · [CLI リファレンス](../cli-reference/)
