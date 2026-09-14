<p align="right"><b>日本語</b> · <a href="#english">English</a></p>

# mcp-llm-offload wiki

[README](https://github.com/seaosinc/mcp-llm-offload#readme) には始めるのに必要なことだけを置き、詳しい説明はここにあります。

| ページ | 内容 |
|---|---|
| [Overview](Overview) | 機能一覧と仕組み |
| [Installation](Installation) | プラグインの注意点、手動登録の全例、サブエージェント |
| [Providers](Providers) | 対応プロバイダの表と推奨ローカルモデル |
| [Configuration](Configuration) | 全環境変数、プロバイダの解決順、`spread`、フォールバック |
| [Token-savings](Token-savings) | ファイル入力と、ツール別の実測削減率 |
| [Tiering](Tiering) | ローカル → Sonnet → フロンティアの 3 層と、ワークフロー単位の判断表 |
| [Hermes-bot](Hermes-bot) | ボットをバックエンドとして動かす手順、SOUL と deny フロア、gh ログイン |
| [post_mcp](post_mcp) | 宛先の設定とツール |
| [Troubleshooting](Troubleshooting) | 症状と対処 |
| [Development](Development) | lint・スモークテスト・CI、リポジトリ内の `.mcp.json` について |

## English

The [README](https://github.com/seaosinc/mcp-llm-offload/blob/main/README.en.md) holds only what you need to get started; the details live here.

| Page | What it covers |
|---|---|
| [Overview](Overview-en) | Feature list and how it works |
| [Installation](Installation-en) | Plugin caveats, every manual-registration example, the subagent |
| [Providers](Providers-en) | Supported providers and recommended local models |
| [Configuration](Configuration-en) | Every variable, provider resolution, `spread`, fallback |
| [Token-savings](Token-savings-en) | File input and measured savings per tool |
| [Tiering](Tiering-en) | The local → Sonnet → frontier tiers and the workflow-level table |
| [Hermes-bot](Hermes-bot-en) | Running a bot as a backend, SOUL and the deny floor, gh login |
| [post_mcp](post_mcp-en) | Targets and tools |
| [Troubleshooting](Troubleshooting-en) | Symptoms and fixes |
| [Development](Development-en) | Lint, smoke test, CI, the in-repo `.mcp.json` |
