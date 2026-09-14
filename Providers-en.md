<p align="right"><a href="Providers">日本語</a> · <b>English</b></p>

## Recommended local models

Light offload work doesn't need a big model. A small `0.6b`–`2b` class instruction model is plenty for summaries, classification, and short rewrites. Good defaults:

| Model | When |
|-------|------|
| `gemma-4-e2b-it` | **Default pick.** Fastest; great for classify / summarize / short asks. |
| `gemma-4-e4b-it` | A bit smarter for slightly harder rephrasing or messier input, still cheap. |

On Apple Silicon, prefer the MLX builds in LM Studio (e.g. `gemma-4-e2b-it-mlx`). Qwen, Llama, and Phi models in the same size class work just as well — set whichever id your backend serves via `LLM_MODEL`.


## Supported providers

| Provider     | Default endpoint                         | API key env           | Example model |
|--------------|------------------------------------------|-----------------------|---------------|
| `lmstudio`   | `http://localhost:1234/v1`               | — (none)              | `gemma-4-e2b-it` |
| `ollama`     | `http://localhost:11434/v1`              | — (none)              | `llama3.1` |
| `llamacpp`   | `http://localhost:8080/v1`               | — (none)              | *loaded model* |
| `openrouter` | `https://openrouter.ai/api/v1`           | `OPENROUTER_API_KEY`  | `meta-llama/llama-3.3-70b-instruct` |
| `grok`       | `https://api.x.ai/v1`                     | `XAI_API_KEY`         | `grok-2-latest` |
| `openai`     | `https://api.openai.com/v1`              | `OPENAI_API_KEY`      | `gpt-4o-mini` |
| `groq`       | `https://api.groq.com/openai/v1`         | `GROQ_API_KEY`        | `llama-3.1-8b-instant` |
| `together`   | `https://api.together.xyz/v1`            | `TOGETHER_API_KEY`    | `meta-llama/Llama-3.3-70B-Instruct-Turbo` |
| `deepinfra`  | `https://api.deepinfra.com/v1/openai`    | `DEEPINFRA_API_KEY`   | *see DeepInfra* |
| `mistral`    | `https://api.mistral.ai/v1`              | `MISTRAL_API_KEY`     | `mistral-small-latest` |
| *anything else* | set `<NAME>_BASE_URL`                  | `<NAME>_API_KEY`      | *— any OpenAI-compatible service* |

> Use any name you like for a custom provider: set `FOO_BASE_URL` (and `FOO_API_KEY` if needed), then call a tool with `provider="foo"`.
