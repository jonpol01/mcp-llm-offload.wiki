<p align="right"><b>日本語</b> · <a href="Configuration-en">English</a></p>

## 設定

設定はすべて環境変数で行います。既定（ローカル LM Studio）で問題なく、`model` を呼び出しごとに渡すなら、必須の変数はありません。

| 変数 | 説明 | 既定値 |
|------|------|--------|
| `LLM_PROVIDER` | 既定のプロバイダ名（表を参照）。 | *(下の優先順位を参照)* |
| `LLM_MODEL` | 既定のモデル ID（プロバイダの呼称どおり）。 | *(未設定)* |
| `LLM_TIMEOUT` | リクエストのタイムアウト（秒）。 | `300` |
| `OFFLOAD_MAX_FILES` | `path` の glob が一致できる最大ファイル数。 | `50` |
| `OFFLOAD_MAX_CHARS` | `path` から読み込む最大総文字数。 | `100000` |
| `<PROVIDER>_BASE_URL` | プロバイダのエンドポイント上書き（例: `LMSTUDIO_BASE_URL`）。 | プリセット |
| `<PROVIDER>_API_KEY` | プロバイダの API キー（例: `OPENROUTER_API_KEY`）。 | 慣例の環境変数 / `LLM_API_KEY` |
| `<PROVIDER>_MODEL` | 特定プロバイダの既定モデル。 | `LLM_MODEL` |
| `LLM_BASE_URL` / `LLM_API_KEY` | 既定プロバイダ向けの汎用フォールバック。 | — |
| `OPENROUTER_REFERER` / `OPENROUTER_TITLE` | OpenRouter のランキング用ヘッダ（任意）。 | — |
| `OFFLOAD_ROUTING` | `single`（デフォルト）または `spread`。下記参照。 | `single` |
| `OFFLOAD_LIGHT_PROVIDER` / `OFFLOAD_HEAVY_PROVIDER` | `spread` の各半分の送信先。 | デフォルトのプロバイダー |
| `OFFLOAD_LIGHT_BASE_URL` / `OFFLOAD_HEAVY_BASE_URL` | ルーティング先がデフォルトのホスト上にない場合のみ。 | プリセット |
| `HERMES_BASE_URL` | `/v1` で終わる Hermes ボットのゲートウェイです。設定すると、デフォルトのプロバイダーが `hermes` になります。 | *(未設定)* |
| `HERMES_API_KEY` | その Hermes プロファイルの `API_SERVER_KEY` です。 | *(未設定)* |
| `HERMES_BOT` | ボット（プロファイル）名です。`hermes` のモデルとして使うため、二重に設定する必要はありません。 | `HERMES_MODEL` |

### 呼び出しが使うプロバイダー

`provider` を指定しない呼び出しは、次の順で解決されます。

1. **`LLM_PROVIDER`** が設定されている場合 — 明示的な選択が常に優先されます。
2. **`hermes`** — `HERMES_BASE_URL` が設定されている場合。ボットの設定は意図的な行為なので、ローカルのフォールバックより優先されます。LM Studio *と* ボットの両方を動かしている場合、別途指定しない限り作業はボットに渡ります。
3. **`lmstudio`** — それ以外。あくまでフォールバックの推測です。

空文字列は未設定として扱われるため、未設定の値をそのまま通す設定（プラグインがそうします）は、設定していない場合とまったく同じ動作になります。

`health` は解決したプロバイダーとその理由を報告するので、推測する必要はありません。

### バックエンドへの作業の振り分け

`single`（デフォルト）は、すべてのオペレーションを上記で解決したプロバイダーに送ります。代わりにコストに応じて作業を分けるには、`OFFLOAD_ROUTING=spread` を設定します。

| オペレーション | 送信先 |
|---|---|
| `summarize` `classify` `extract` `translate` `rewrite` — およびこれらを実行する `map` | `OFFLOAD_LIGHT_PROVIDER` |
| `ask` `commit_message` `pr_description` `changelog` `mock_data` | `OFFLOAD_HEAVY_PROVIDER` |

要約に、エージェントと同じコストをかけるべきではありません。ライト側を小さなローカルモデルに、ヘビー側を Hermes ボットに向けた計測では、1 回の呼び出しあたり 0.6 秒対 6.6 秒でした。同じ作業でも、桁がひとつ違います。

どちらの変数も未設定のままで構いません。その場合、その半分は、一度も指定していないバックエンドを推測するのではなく、デフォルトのプロバイダーにフォールバックします。呼び出しごとの `provider=` 引数はルーティングより優先されるため、個別のジョブをいつでも手動で配置できます。

ルーティングされたバックエンドがデフォルトのホスト上にない場合（たとえば別マシン上の LM Studio）は、`OFFLOAD_LIGHT_BASE_URL` または `OFFLOAD_HEAVY_BASE_URL` を設定してください。`LLM_BASE_URL` ではこれをカバーできません。この変数はデフォルトのプロバイダーにのみ適用され、プラグインは事前に `<PROVIDER>_BASE_URL` を指定できません。その変数はどのプロバイダーを選ぶかに依存するからです。明示的な `<PROVIDER>_BASE_URL` は、どちらよりも優先されます。

その 2 つが `spread` をカバーします。**per-call** の `provider="lmstudio"` は別の経路で、`LMSTUDIO_BASE_URL` を解決し、ルーティングされたオーバーライドは無視して、プリセットの `localhost:1234` にフォールバックします。LM Studio が別のマシンにある場合は設定してください。プラグインでは **LM Studio URL** として公開されています。設定しないと、ローカルモデルへの per-call エスケープは黙って localhost を向き、失敗します。

`health` は、モードと各半分の送信先を報告します。

### バックエンドがダウンしているとき

チームで共有しているボットは単一障害点であり、クォータは最悪のタイミングで尽きます。
`LLM_FALLBACK_PROVIDER` は、最初のバックエンドに到達できない、タイムアウトする、過負荷、またはクレジット切れのときに試す第 2 のバックエンドを指定します。強力なリモートモデルの後ろに、小さなローカルモデルを使える下限として置けます。

```bash
export LLM_PROVIDER=hermes            # ボットが作業します
export LLM_FALLBACK_PROVIDER=lmstudio # …できないときは、こちらがします
```

フォールスルーするのは可用性の失敗だけです。接続拒否、タイムアウト、`429`、`402`、または `5xx` です。
設定エラー（不正なキー、プロバイダーが提供していないモデル）は、そのものとして報告されます。別の場所で再試行すると、直すべきことが隠れてしまうからです。フォールバックも失敗した場合は、対処する価値があるのはそちらなので、*元の*エラーが返されます。

`health` は、どのフォールバックが設定されているか、あるいは設定がないことを報告します。

コピペ用のひな形は [`.env.example`](https://github.com/seaosinc/mcp-llm-offload/blob/main/.env.example) を参照してください。
