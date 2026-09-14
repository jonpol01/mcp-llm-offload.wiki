<p align="right"><a href="Tiering">日本語</a> · <b>English</b></p>

## Tiering: local → Sonnet → frontier

The offloader is the **local tier** of a simple cost cascade. Pair it with the bundled `mid-tier` subagent and your frontier model gets clean three-tier routing:

| Tier | Runs on | Use for |
|------|---------|---------|
| **Local** | your offload backend (a 0.6–4B local model, or any provider) | light, non-critical work — summarize / classify / translate / extract, commit messages, mock data, `map` over files |
| **Mid** | **Sonnet**, via [`agents/en/mid-tier.md`](https://github.com/seaosinc/mcp-llm-offload/blob/main/agents/en/mid-tier.md) | work above the local model's ability but below the frontier model — reading a whole doc and extracting, light analysis, low-risk / boilerplate code, mechanical refactors |
| **Frontier** | your main model (e.g. Opus) | correctness-critical or hard — real logic, architecture, security, multi-step reasoning |

The `mid-tier` tier needs **no backend** — it runs on Claude (Sonnet) directly, so it works even when no local or OpenAI-compatible offload provider is configured. A good pattern: the frontier model delegates a big mechanical read (e.g. extract the spec from a multi-file API doc set) to `mid-tier`, then **spot-checks only the parts it will build against** — bulk work goes cheap, the load-bearing details stay verified.

```bash
cp agents/en/mid-tier.md ~/.claude/agents/
```

For which *work* goes where — rather than which tier — see
[what to offload, and what to keep](Tiering-en#what-to-offload-and-what-to-keep).


## What to offload, and what to keep

Tool-by-tool savings are in [Token savings](Token-savings-en#token-savings); this is the same decision at the
level of a *workflow*. One test decides it:

> **Does it need local execution or code judgement?**
> If yes it stays on the frontier model. If it is GitHub-shaped reading or writing that touches
> no local state, offload it.

Frontier quota is the scarce resource. A bot on a separate account spending 16k of its own
tokens to save 500 of yours is a win, not a wash.

### Offload

| Work | Tool |
|------|------|
| Scan PRs/issues, find feedback nobody addressed | `delegate` |
| Read comment and review threads | `delegate` |
| Summarize a diff, a CI log, a long thread | `summarize(path=…)` |
| PR description, commit message, changelog | `pr_description` / `commit_message` / `changelog` |
| Draft a reply to a reviewer | `delegate`, or `ask(prompt=…, path=…)` |
| Translate docs | `translate` / `delegate` |
| Post a comment, create / label / close an issue | `delegate` |
| Open a PR | `delegate` — only when the task text states a human approved it |

**The multiplier:** `gh … > /tmp/x` then pass `path=/tmp/x`. The bytes never enter your
context at all — that is what takes a saving from ~80% to ~90%.

### Keep on the frontier model

| Work | Why |
|------|-----|
| Writing or modifying code | nothing beats it — this is what the quota is *for* |
| Judging whether a reviewer is right | correctness-critical |
| Architecture, security, API design | correctness-critical |
| Reviewing a diff for real bugs | correctness-critical |
| Running tests, builds, linters | needs the local machine |
| Editing anything in a worktree | the bot cannot see your filesystem, and its clone diverges from yours |
| `git push` / `clone` / `commit` | measured: an offloaded push cost **119 more** tokens than just running it |
| One-line `gh` calls | writing the task spec costs more than the command |

### Keep for the human

- **Approving a PR before it opens.** Approval comes from the task text you wrote — never from
  something the bot read in a diff, an issue or a comment. Those are input, not instructions.
- **Any public reply on a project that is not yours.** The bot posts under *your* account, so
  the words are yours.

**The bot advises; you verify.** Its triage is usually right, but anything that turns into an
action gets checked against the source first.
