<p align="right"><b>日本語</b> · <a href="Development-en">English</a></p>

## 開発

```bash
uvx ruff@0.15.0 check .   # lint
uv run --with 'mcp<2' --with httpx python -c \
  "import importlib.util as u; s=u.spec_from_file_location('m','llm_offload_mcp.py'); m=u.module_from_spec(s); s.loader.exec_module(m); print('ok', m.mcp.name)"
```

CI（GitHub Actions）は、push と PR のたびに同じ lint とインポートのスモークテストを実行します。

Claude Code は、このリポジトリ内で作業しているとき、プラグイン自身の `.mcp.json` を **project** MCP 設定として読み込み、そこから `offload` と `agent` の起動を提案します。これらは辞退してください。そのファイルはプラグインの宣言であり、プロジェクトのセットアップではありません。パスは、インストール済みプラグインに対して Claude Code が `${CLAUDE_PLUGIN_ROOT}` を展開したときだけ解決されます。すでにご自身で `offload` を登録している場合、プロジェクト側のコピーを承認すると、ご自身の登録をシャドウしてしまいます。
