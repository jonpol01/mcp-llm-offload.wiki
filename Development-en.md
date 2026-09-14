<p align="right"><a href="Development">日本語</a> · <b>English</b></p>

## Development

```bash
uvx ruff@0.15.0 check .   # lint
uv run --with 'mcp<2' --with httpx python -c \
  "import importlib.util as u; s=u.spec_from_file_location('m','llm_offload_mcp.py'); m=u.module_from_spec(s); s.loader.exec_module(m); print('ok', m.mcp.name)"
```

CI (GitHub Actions) runs the same lint + import smoke test on every push and PR.
Claude Code reads the plugin's own `.mcp.json` as **project** MCP config when you work inside this repo, and will offer to start `offload` and `agent` from it. Decline them. That file is the plugin's declaration, not a project setup: its paths only resolve once Claude Code expands `${CLAUDE_PLUGIN_ROOT}` for an installed plugin. If you have already registered `offload` yourself, approving the project copy would shadow your own registration.
