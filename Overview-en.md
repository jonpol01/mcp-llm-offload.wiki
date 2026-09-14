<p align="right"><a href="Overview">日本語</a> · <b>English</b></p>

## Features

- 🔀 **Provider-agnostic** — one server, any OpenAI-compatible endpoint. Presets for the common ones; bring-your-own for the rest.
- 🏠 **Local-first** — defaults to a local LM Studio; no API key required for local backends.
- 🎯 **Purpose-built tools** — `ask`, `summarize`, `classify`, `extract`, `translate`, `rewrite`, `commit_message`, `pr_description`, `changelog`, `mock_data`, `map`, `health` — each shaped for a light task, not just a raw chat passthrough.
- 🧭 **Per-call routing** — every tool takes optional `provider` and `model` args, so the cheap stuff goes local and the *slightly* harder stuff can go to Grok/OpenRouter without reconfiguring.
- 📂 **File input** — `summarize`/`classify`/`extract` take a `path` (file or glob) and the server reads it locally, so the orchestrator sends only the path — this is what makes offloading *large* inputs actually save tokens.
- 🩺 **Actionable errors** — connection, timeout, auth, 404-model, and rate-limit failures come back as plain, fix-this-next strings instead of stack traces.
- 📦 **Single file, zero install** — [PEP 723](https://peps.python.org/pep-0723/) inline deps mean `uv run llm_offload_mcp.py` just works.
- 🧑‍🚀 **Delegate whole tasks** — the companion `agent_mcp.py` hands a job to a [Hermes](https://github.com/NousResearch/hermes-agent) bot that owns a shell, a filesystem and the `gh` CLI, so the diff and the log it worked from never enter your context.
- ⚖️ **Spread routing** — `single` puts everything on one backend; `spread` sends cheap structured ops to a small local model and keeps generation on the stronger one. The same summarize measured 0.6s against 6.6s across the two.
- 🛟 **A floor under the backend** — `LLM_FALLBACK_PROVIDER` names a second backend to try when the first is unreachable, timing out, rate-limited or out of credit. Only *availability* failures fall through; a bad key or an unserved model is reported as itself.
- 🧭 **A routing rule you can hand to a team** — [what to offload, and what to keep](Tiering-en#what-to-offload-and-what-to-keep).
- 🔌 **Installable as a Claude Code plugin** — both servers, with their settings prompted at enable time and keys kept in the keychain.
- 🤖 **Claude Code subagent included** — an optional `llm-offloader` agent that auto-routes light work for you.


## How it works

```
Claude Code ──stdio──▶ mcp-llm-offload ──HTTP /v1/chat/completions──▶ your backend
   (frontier)            (this server)                                 (local / Grok / OpenRouter …)
```

The server is a thin, well-behaved MCP front-end. It resolves *which* backend and model to use (per call → env → preset), folds any system instruction into the user turn for maximum template compatibility, calls the endpoint, and returns clean text (or an `Error: …` string).

The diagram above shows the bigger picture this enables: small local models acting as autonomous "ninjas" that handle routine chores end-to-end, so Claude is never invoked for them.
