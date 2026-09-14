<p align="right"><a href="Configuration">日本語</a> · <b>English</b></p>

## Configuration

All configuration is via environment variables — none are required if the defaults (a local LM Studio) suit you and you pass `model` per call.

| Variable | Description | Default |
|----------|-------------|---------|
| `LLM_PROVIDER` | Default provider name (see table). | *(see precedence below)* |
| `LLM_MODEL` | Default model id (as the provider names it). | *(unset)* |
| `LLM_TIMEOUT` | Request timeout, seconds. | `300` |
| `OFFLOAD_MAX_FILES` | Max files a `path` glob may match. | `50` |
| `OFFLOAD_MAX_CHARS` | Max total chars read from a `path`. | `100000` |
| `<PROVIDER>_BASE_URL` | Override a provider's endpoint, e.g. `LMSTUDIO_BASE_URL`. | preset |
| `<PROVIDER>_API_KEY` | A provider's API key, e.g. `OPENROUTER_API_KEY`. | conventional env / `LLM_API_KEY` |
| `<PROVIDER>_MODEL` | Default model for a specific provider. | `LLM_MODEL` |
| `LLM_BASE_URL` / `LLM_API_KEY` | Generic fallbacks for the default provider. | — |
| `OPENROUTER_REFERER` / `OPENROUTER_TITLE` | Optional OpenRouter ranking headers. | — |
| `OFFLOAD_ROUTING` | `single` (default) or `spread` — see below. | `single` |
| `OFFLOAD_LIGHT_PROVIDER` / `OFFLOAD_HEAVY_PROVIDER` | Where each half of a `spread` goes. | default provider |
| `OFFLOAD_LIGHT_BASE_URL` / `OFFLOAD_HEAVY_BASE_URL` | Only when a routed backend is not on its default host. | preset |
| `HERMES_BASE_URL` | A Hermes bot gateway, ending in `/v1`. Setting it makes `hermes` the default provider. | *(unset)* |
| `HERMES_API_KEY` | That Hermes profile's `API_SERVER_KEY`. | *(unset)* |
| `HERMES_BOT` | Bot (profile) name — used as the model for `hermes`, so you do not set it twice. | `HERMES_MODEL` |

### Which provider a call uses

A call that does not name a `provider` resolves in this order:

1. **`LLM_PROVIDER`**, if set — an explicit choice always wins.
2. **`hermes`**, if `HERMES_BASE_URL` is set. Configuring a bot is a deliberate act, so it
   outranks the local fallback: if you run LM Studio *and* a bot, the bot gets the work
   unless you say otherwise.
3. **`lmstudio`** otherwise — only ever a fallback guess.

Empty strings count as unset, so a config that passes an unset value straight through (as
the plugin does) behaves exactly like not setting it.

`health` reports which provider it resolved and why, so you never have to guess.

### Spreading work across backends

`single`, the default, sends every op to the provider resolved above. Set
`OFFLOAD_ROUTING=spread` to split the work by what it costs instead:

| ops | go to |
|---|---|
| `summarize` `classify` `extract` `translate` `rewrite` — and `map`, which runs them | `OFFLOAD_LIGHT_PROVIDER` |
| `ask` `commit_message` `pr_description` `changelog` `mock_data` | `OFFLOAD_HEAVY_PROVIDER` |

A summarize should not cost what an agent costs. Pointing the light half at a small
local model and the heavy half at a Hermes bot measured 0.6s against 6.6s per call —
the same work, an order of magnitude apart.

Either variable may be left unset, in which case that half falls back to the default
provider rather than guessing at a backend you never named. A per-call `provider=`
argument still wins over routing, so you can always place one job by hand.

If a routed backend is not on its default host — LM Studio on another machine, say —
set `OFFLOAD_LIGHT_BASE_URL` or `OFFLOAD_HEAVY_BASE_URL`. `LLM_BASE_URL` cannot cover
this: it applies only to the default provider, and a plugin cannot name
`<PROVIDER>_BASE_URL` in advance because that variable depends on which provider you
pick. An explicit `<PROVIDER>_BASE_URL` still outranks both.

Those two cover `spread`. A **per-call** `provider="lmstudio"` is a different path: it resolves
`LMSTUDIO_BASE_URL`, ignores the routed overrides, and falls back to the preset `localhost:1234`.
If LM Studio is on another machine, set it — the plugin exposes it as **LM Studio URL**. Without it
the per-call escape to a local model silently aims at localhost and fails.

`health` reports the mode and where each half is going.

### When the backend is down

A bot shared with a team is a single point of failure, and a quota runs out at the worst moment.
`LLM_FALLBACK_PROVIDER` names a second backend to try when the first is unreachable, timing out,
overloaded or out of credit — a small local model is a usable floor behind a strong remote one.

```bash
export LLM_PROVIDER=hermes            # the bot does the work
export LLM_FALLBACK_PROVIDER=lmstudio # …unless it cannot, then this does
```

Only availability failures fall through: connection refused, a timeout, `429`, `402`, or a `5xx`.
A configuration error — a bad key, a model the provider does not serve — is reported as itself,
because retrying it somewhere else would hide the thing you need to fix. If the fallback fails too,
you get the *original* error, since that is the one worth acting on.

`health` reports which fallback is configured, or that there is none.

See [`.env.example`](https://github.com/seaosinc/mcp-llm-offload/blob/main/.env.example) for a copy-paste starting point.
