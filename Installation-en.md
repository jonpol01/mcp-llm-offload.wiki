<p align="right"><a href="Installation">日本語</a> · <b>English</b></p>

## Install as a Claude Code plugin

The plugin bundles both servers and prompts for what they need, so there is nothing to
register by hand:

```bash
/plugin marketplace add seaosinc/mcp-llm-offload
/plugin install mcp-llm-offload@mcp-llm-offload
```

Claude Code then asks for the configuration — provider, model, and, if you run one, the
Hermes bot's URL, key and name. Values marked sensitive go to your keychain rather than
`settings.json`. Change them later with:

```bash
/plugin configure mcp-llm-offload@mcp-llm-offload
```

Three things to know before choosing this path:

- **The plugin ships no subagent.** Claude Code namespaces a plugin's MCP servers, so the
  bundled `llm-offloader` agent — whose frontmatter pins the unnamespaced
  `mcp__offload__*` tool names — would load with no usable tools. Rather than ship that,
  the plugin omits it; install the agent by hand (see below) if you want it.
- **Under a plugin install the tools are renamed.** They become
  `mcp__plugin_mcp-llm-offload_offload__*` and `mcp__plugin_mcp-llm-offload_agent__*`.
  Anything that names the tools explicitly — a subagent's `tools:` list, a `CLAUDE.md`
  routing rule, a hook — has to use the namespaced form or it will silently call nothing.
  Run `/mcp` to see the live names.
- `uv` still has to be on `PATH`, and you still need a backend to talk to.


## Quick start

### 1. Prerequisites

- [`uv`](https://docs.astral.sh/uv/) (recommended) — or Python 3.10+ with `pip`.
- A backend: a running local server (e.g. [LM Studio](https://lmstudio.ai/) → **Developer ▸ Start Server**) **or** an API key for a hosted provider.

### 2. Get it

```bash
git clone https://github.com/seaosinc/mcp-llm-offload.git
cd mcp-llm-offload
```

Run it standalone to confirm it starts (it serves MCP over stdio, so it will wait for a client — `Ctrl-C` to exit):

```bash
uv run llm_offload_mcp.py
```

> No `uv`? `pip install 'mcp<2' httpx` then `python llm_offload_mcp.py`.

### 3. Register with Claude Code

The MCP **server name you choose here becomes the tool prefix** (`mcp__<name>__ask`, …). The bundled subagent expects the name **`offload`**, so use that unless you also edit the agent.

**Local LM Studio** (point it at a LAN host if LM Studio runs on another machine):

```bash
claude mcp add offload \
  -e LLM_PROVIDER=lmstudio \
  -e LMSTUDIO_BASE_URL=http://localhost:1234/v1 \
  -e LLM_MODEL=gemma-4-e2b-it \
  -- uv run /absolute/path/to/llm_offload_mcp.py
```

**OpenRouter:**

```bash
claude mcp add offload \
  -e LLM_PROVIDER=openrouter \
  -e OPENROUTER_API_KEY=sk-or-... \
  -e LLM_MODEL=meta-llama/llama-3.3-70b-instruct \
  -- uv run /absolute/path/to/llm_offload_mcp.py
```

**xAI Grok:**

```bash
claude mcp add offload \
  -e LLM_PROVIDER=grok \
  -e XAI_API_KEY=xai-... \
  -e LLM_MODEL=grok-2-latest \
  -- uv run /absolute/path/to/llm_offload_mcp.py
```

Or, equivalently, in a JSON MCP config (`.mcp.json`, Claude Desktop, etc.):

```json
{
  "mcpServers": {
    "offload": {
      "command": "uv",
      "args": ["run", "/absolute/path/to/llm_offload_mcp.py"],
      "env": {
        "LLM_PROVIDER": "lmstudio",
        "LMSTUDIO_BASE_URL": "http://localhost:1234/v1",
        "LLM_MODEL": "gemma-4-e2b-it"
      }
    }
  }
}
```

### 4. Verify

In Claude Code, run the `health` tool (or ask Claude to). You should see the resolved provider, base URL, and the list of models the backend reports.


## The Claude Code subagent (optional)

[`agents/llm-offloader.md`](https://github.com/seaosinc/mcp-llm-offload/blob/main/agents/llm-offloader.md) is a ready-made subagent that proactively routes light work to this server and hands anything heavy or correctness-critical back to the main agent. It runs on a small dispatch model (`sonnet`, or `haiku` for less) so the *routing* is far cheaper than a frontier model and the *work* lands on your backend.

```bash
# user-wide (the bundled agents/*.md are Japanese; English copies are in agents/en/)
cp agents/en/llm-offloader.md ~/.claude/agents/
# or per-project
mkdir -p .claude/agents && cp agents/en/llm-offloader.md .claude/agents/
```

> Its `tools:` list references `mcp__offload__*`, so it requires the server to be registered under the name **`offload`**.
