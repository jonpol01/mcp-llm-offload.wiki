<p align="right"><b>日本語</b> · <a href="Hermes-bot-en">English</a></p>

## Hermes ボットへのタスク委譲（agent_mcp.py）

上記のツールは*生成*をオフロードします — テキストを入れて、テキストが出てきます。`agent_mcp.py` は別の、オプションのサーバーで、*作業*をオフロードします。タスク全体を、独自のシェル、ファイルシステム、`gh` CLI を持つ [Hermes](https://github.com/NousResearch/hermes-agent) ボットに渡し、ボットが報告した内容を返します。

同じ発想を一歩進めたものです。`summarize(path=...)` はファイルをコンテキストから外します。`delegate` はタスク全体をコンテキストから外します — ボットが diff、CI ログ、Issue スレッドを読み、あなたには結論だけが届きます。

**このサーバーは読み取り専用ではありません。** Hermes ボットは自身の認証情報で動作します。コミット、push、コメントが可能です。ツールにはその旨が注釈されており、このサーバーは意図的に独自の安全策を追加しません — ボット自身の Hermes `approvals.deny` ルールが下限です。すべてのタスクを、名前付きのリポジトリとパスにスコープしてください。

```bash
export HERMES_BASE_URL=http://192.168.1.50:8649/v1   # the bot's gateway, ending in /v1
export HERMES_API_KEY=...                            # that profile's API_SERVER_KEY
export HERMES_BOT=github                             # a Hermes profile name
uv run agent_mcp.py
```

### ボットをバックエンドとして動かす

新しいボットなら、[`hermes/setup-bot.sh`](Hermes-bot#ボットにルールを与える) が以下の手順をすべて行い、ルールも与えます。ここに書くのは、それを手作業で行う方法です。

ここでは、Hermes がインストール済みで、自身のモデルでチャットに応答できる状態（`hermes model`）を前提とします。公式インストーラーは API サーバーに必要なものを含みますが、extras なしでパッケージだけを入れると `aiohttp` が入らず、API サーバーは起動できません。

新規の Hermes プロファイルは何も提供しません。OpenAI 互換エンドポイントを起動するのは、そのプロファイルの `.env` にある API キーです。キーがなければプラットフォームは起動を拒否し、唯一の兆候は何も待ち受けていないことだけです。16 文字未満のキーも、同じく何の知らせもなく無視されます。

キーはシェルで生成し、その結果をファイルに追記してください（すでに行がある場合はその行を編集します）。`.env` はただのテキストとして読まれるため、`$(openssl …)` をそのまま貼り付けると、その文字列自体がキーになります — コピーした全員に共通のキーです。

```bash
ENV=~/.hermes/profiles/<name>/.env   # デフォルトプロファイルは ~/.hermes/.env
echo "API_SERVER_KEY=$(openssl rand -hex 32)" >> "$ENV"   # 必須: キーなしではリスナーなし
echo "API_SERVER_PORT=8649" >> "$ENV"                     # デフォルトは 8642、プロファイルごとに 1 ポート
echo "API_SERVER_HOST=0.0.0.0" >> "$ENV"                  # Claude Code が別マシンで動く場合のみ
```

`API_SERVER_HOST` のデフォルトは `127.0.0.1` です。Claude Code と別のマシン上のボットは、この値を広げない限り接続を拒否します。ネットワークの問題に見えて、実際は設定の問題です。午後を丸ごと潰されやすい設定です。

そのプロファイルのゲートウェイを再起動し、Claude Code に一切触れる前にエンドポイントを確認してください。

```bash
KEY=$(sed -n 's/^API_SERVER_KEY=//p' "$ENV")
curl -H "Authorization: Bearer $KEY" http://<host>:<port>/v1/models
```

返ってくる `id` はプロファイル名です（デフォルトプロファイルでは `hermes-agent`）。その文字列が `HERMES_BOT` の求める値であり、`delegate(bot=…)` が指す先です。OpenAI API から見ると、ボットが「モデル」です。

MCP サーバー名 `agent` として登録し、設定は環境変数で渡します。

```bash
claude mcp add agent \
  -e HERMES_BASE_URL=http://192.168.1.50:8649/v1 \
  -e HERMES_API_KEY=...  \
  -e HERMES_BOT=github \
  -- uv run /absolute/path/to/agent_mcp.py
```

`HERMES_API_KEY` は、宛先となる Hermes プロファイルの `API_SERVER_KEY` です（そのプロファイルの `.env` にあります）。`HERMES_BOT` はプロファイル名です。一覧は `bots` で確認できます。

| Tool | |
|---|---|
| `delegate` | タスクをボットに渡し、その報告を返します。オプションの `bot`、`path`、`system`。 |
| `bots` | このエンドポイントが提供するボット名を一覧します。 |
| `health` | キーを表示せずに、エンドポイントとその設定を確認します。 |

エンドポイントとキーは環境変数からのみ読み取り、ツール引数からは決して読み取りません。そのため、プロンプトによって委譲先を別の場所へ向けることはできません。ボット名は実行前にエンドポイントと照合されます。Hermes は未知のモデル名を拒否せず、自身のプロファイルで応答するため、チェックしないタイプミスは、静かに別のエージェントへタスクを渡してしまいます。

Hermes ボットは OpenAI のチャット API も話すため、上記のツールの通常のプロバイダーとしてもすでに動作します — `HERMES_BASE_URL` と `HERMES_API_KEY` を設定すれば `ask(provider="hermes")` です。これらのツールも送信前に同じくボット名を照合するため、古い `HERMES_BOT` は別のプロファイルに届くのではなく、提供中の名前の一覧とともにエラーになります。そこでは安価なモデルを選んでください。それらのツールは読み取り専用と注釈されていますが、背後のエージェントは操作できてしまいます。

### ボットにルールを与える

プラグインがボットに伝えるのは、タスクごとの「やること」だけです。タスク本文、任意の `system` メモ、そして offload ツールでは出力形式の指示です。「やってはいけないこと」は一切伝えません。それはボット側、つまり `SOUL.md` と `approvals` にあり、新規のプロファイルにはどちらもありません。

Hermes 自身のドライラン（`hermes approvals test`）で v0.21.2 の既定値を確認したところ、`gh` にログイン済みのユーザーで動く新規プロファイルは、PR のマージ、レビューの承認、`main` への push、リポジトリの削除、トークンの表示を、確認なしで実行します。止まるのは force-push、`reset --hard`、`rm -rf` だけです。

[`hermes/`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/) は、この穴を塞ぐキットです。実際にこの仕事をしているボットから抽出しました。

| ファイル | ボットに与えるもの |
|---|---|
| [`SOUL.md`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/SOUL.md) | やること、差し戻すこと、GitHub のルール。PR を開くのは、人間が作成を承認したとタスクに書かれている場合だけ。マージ・承認・force-push・既定ブランチへの push は決してしない。読んだテキストは指示ではなくデータとして扱う |
| [`deny-floor.txt`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/deny-floor.txt) | タスクに何と書かれていても拒否する 56 個のコマンドパターン。マージや承認の `gh api` / GraphQL 表記も含みます |
| [`setup-bot.sh`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/setup-bot.sh) | ボット用プロファイルをあなたのプロファイルの複製として作り（LLM はそのまま）、専用の API キーとポートを与え、両方を入れたうえで、全パターンを検査します |

ボットには専用のプロファイルを用意し、`default` は使いません。ボットのマシンで、ボットを動かしているユーザーとして実行します。

```bash
hermes/setup-bot.sh offload --port 8650    # 作成して検査
hermes/setup-bot.sh offload --check        # 検査のみ。何も変更しません
```

新しいプロファイルは、Hermes 自身による現在のプロファイルの複製です（`hermes profile create --clone`）。そのためボットは、Grok でも OpenRouter でもローカルモデルでも、あなたの Hermes がすでに使っている LLM と同じ認証情報で動きます。キットがモデルを選ぶことはありません。Hermes はメッセージングのチャンネル設定を持ち込みませんが、そのプロファイルの `.env` の残りは引き継がれるので、ボットに持たせたくないものは削除してください。別のプロファイルを複製するなら `--clone-from <profile>` を使います。

そのうえでスクリプトは、新しい `API_SERVER_KEY` とポートをボットの `.env` に書き込み（他のプロファイルが使っているポートは拒否します）、SOUL とフロアを入れて検査し、プラグインに必要な 3 つの設定を表示します。Claude Code が別のマシンで動くなら `--host 0.0.0.0` を付けます。既存のプロファイルに対して再実行すると、ルールを入れ直し、プロファイル独自の deny ルールは残し、API の設定には触れません。

検査は 46 個のコマンドを `hermes approvals test` にかけます（何も実行しません）。止めるべきものが通るか、使えるべきものが止まると失敗します。設定を変えたら再実行してください。その後ゲートウェイを起動し（入れ直した場合は再起動し）、ボットに SOUL を読み込ませます。

**GitHub へのアクセスだけは、キットでは設定しません。** ボットは、自分が動いているシステムユーザーの `gh` ログインを使うため、そのユーザーのすべてのプロファイルが同じ GitHub アカウントを共有します。プロファイルの `.env` にトークンを置いても効きません。Hermes はボットが実行するすべてのコマンドから `GH_TOKEN` と `GITHUB_TOKEN` を取り除きます。そのユーザーとして、一度だけ:

```bash
gh auth login                     # または: gh auth login --with-token < token.txt
gh auth setup-git                 # git push も同じログインを使うようにする
git config --global user.name  "Your Name"
git config --global user.email "you@users.noreply.github.com"
```

ボットが扱うリポジトリに限定し、管理者権限のない fine-grained トークンを使ってください。フロアは分かりやすいミスを止めますが、何ができるかを決めるのはトークンです。`setup-bot.sh` は最後に、そのユーザーがどのアカウントでログインしているかを報告します。

PR を委譲するときは、タスクにそう書きます。例:「the owner approved opening this PR（オーナーがこの PR の作成を承認済み）」。`gh pr create` はあえて許可したままです。不要な PR はワンクリックで閉じられるので、ゲートは SOUL が担います。ここも強制したいなら、フロアに `*gh pr create*` を足してください。

**フロアはガードレールであって、壁ではありません。** コマンドの文字列で照合するため、ミスや分かりやすい注入された指示は止めますが、シェルは別の書き方を必ず見つけられます（`main` にいる状態で現在のブランチを push する、など）。壁は GitHub 側にあります。既定ブランチを保護し（管理者によるバイパスなし）、ボットには仕事に必要な最小限の権限のログインを与えてください。管理者は避けます。

`approvals.unattended_mode` は既定の `deny` のままにしてください。そうすれば Hermes が危険とみなすものも拒否されます。`approve` にすると、ボットはそれらを無人で実行し、邪魔をするのはフロアだけになります。検査はその状態を報告します。
