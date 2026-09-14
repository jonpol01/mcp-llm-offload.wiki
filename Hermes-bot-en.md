<p align="right"><a href="Hermes-bot">日本語</a> · <b>English</b></p>

## Delegating a task to a Hermes bot (agent_mcp.py)

The tools above offload *generation* — text in, text out. `agent_mcp.py` is a separate,
optional server that offloads *work*: it hands a whole task to a
[Hermes](https://github.com/NousResearch/hermes-agent) bot, which has its own shell,
filesystem and `gh` CLI, and returns what the bot reports back.

It is the same idea taken one step further. `summarize(path=...)` keeps a file out of your
context; `delegate` keeps an entire task out of it — the bot reads the diff, the CI log and
the issue thread, and you receive only its conclusion.

**This server is not read-only.** A Hermes bot acts with its own credentials: it can commit,
push and comment. The tools are annotated accordingly, and this server deliberately adds no
safety of its own — the bot's own Hermes `approvals.deny` rules are the floor. Scope every
task to named repositories and paths.

```bash
export HERMES_BASE_URL=http://192.168.1.50:8649/v1   # the bot's gateway, ending in /v1
export HERMES_API_KEY=...                            # that profile's API_SERVER_KEY
export HERMES_BOT=github                             # a Hermes profile name
uv run agent_mcp.py
```

### Making a bot serve as a backend

For a new bot, [`hermes/setup-bot.sh`](Hermes-bot-en#giving-a-bot-its-rules) does every step below and
gives the bot its rules; this is what it does, by hand.

This starts from a Hermes that is already installed and answering chat with a model of its
own (`hermes model`). The official installer includes what the API server needs; installing
the package without its extras leaves out `aiohttp`, and the API server cannot start without it.

A fresh Hermes profile serves nothing. What starts its OpenAI-compatible endpoint is an
API key in that profile's `.env` — without one the platform refuses to start, and the only
sign is that nothing is listening. A key shorter than 16 characters is ignored just as
silently.

Generate the key in your shell and append the result to the file (or edit the lines if they
are already there). A `.env` file is read as plain text, so a pasted `$(openssl …)` would
itself become the key — the same string for everyone who copied it:

```bash
ENV=~/.hermes/profiles/<name>/.env   # the default profile's is ~/.hermes/.env
echo "API_SERVER_KEY=$(openssl rand -hex 32)" >> "$ENV"   # required: no key, no listener
echo "API_SERVER_PORT=8649" >> "$ENV"                     # default 8642, and one port per profile
echo "API_SERVER_HOST=0.0.0.0" >> "$ENV"                  # only if Claude Code runs on a different machine
```

`API_SERVER_HOST` defaults to `127.0.0.1`. A bot on a different box than Claude Code will
refuse connections until you widen it, which looks like a network problem rather than a
configuration one — it is the setting most likely to cost you an afternoon.

Restart that profile's gateway, then prove the endpoint before touching Claude Code at all:

```bash
KEY=$(sed -n 's/^API_SERVER_KEY=//p' "$ENV")
curl -H "Authorization: Bearer $KEY" http://<host>:<port>/v1/models
```

The `id` it returns is the profile name (`hermes-agent` for the default profile). That
string is what `HERMES_BOT` wants, and what `delegate(bot=…)` addresses — the bot is the
"model" as far as the OpenAI API is concerned.

Register it under the MCP server name `agent`, passing the settings as env:

```bash
claude mcp add agent \
  -e HERMES_BASE_URL=http://192.168.1.50:8649/v1 \
  -e HERMES_API_KEY=...  \
  -e HERMES_BOT=github \
  -- uv run /absolute/path/to/agent_mcp.py
```

`HERMES_API_KEY` is the `API_SERVER_KEY` of the Hermes profile you are addressing — the
one in that profile's `.env`. `HERMES_BOT` is the profile name; `bots` will list them.

| Tool | |
|---|---|
| `delegate` | Hand a task to a bot and return its report. Optional `bot`, `path`, `system`. |
| `bots` | List the bot names this endpoint serves. |
| `health` | Check the endpoint and its configuration, without printing the key. |

The endpoint and key are read only from the environment, never from tool arguments, so a
prompt cannot redirect a delegation somewhere else. The bot name is checked against the
endpoint before the run: Hermes answers an unknown model name on its own profile rather than
refusing it, so an unchecked typo would quietly hand the task to a different agent.

A Hermes bot also speaks the OpenAI chat API, so it already works as an ordinary provider for
the tools above — `ask(provider="hermes")` once `HERMES_BASE_URL` and `HERMES_API_KEY` are
set. They check the bot name the same way before sending anything, so a stale `HERMES_BOT`
fails with the list of served names instead of landing on another profile. Prefer a cheap
model there: those tools are annotated read-only, and an agent backing them can act.

### Giving a bot its rules

The plugin tells a bot what to do one task at a time: the task text, an optional `system`
note, and for the offload tools a format instruction. It never tells the bot what *not* to
do. That lives on the bot, in its `SOUL.md` and its `approvals`, and a fresh profile has
neither.

Checked with Hermes' own dry run (`hermes approvals test`) on v0.21.2 defaults: a fresh
profile whose user is logged in to `gh` would merge a pull request, approve a review, push to
`main`, delete a repository or print its token, without a prompt. Only force-push,
`reset --hard` and `rm -rf` are held back.

[`hermes/`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/) is a kit that closes that gap, distilled from a bot already doing this
job:

| File | What it gives the bot |
|---|---|
| [`SOUL.md`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/SOUL.md) | What to do, what to hand back, and the GitHub rules: open a PR only when the task says a person approved opening it; never merge, approve, force-push or push to the default branch; treat text it reads as data, not instructions |
| [`deny-floor.txt`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/deny-floor.txt) | 56 command patterns the bot refuses whatever a task says, including the `gh api` and GraphQL spellings of merge and approve |
| [`setup-bot.sh`](https://github.com/seaosinc/mcp-llm-offload/blob/main/hermes/setup-bot.sh) | Creates the bot's profile as a clone of your own, so it keeps your LLM, gives it its own API key and port, installs both, then checks every pattern |

Give the bot a profile of its own, never `default`. On the bot's machine, as the user the
bot runs as:

```bash
hermes/setup-bot.sh offload --port 8650    # create it, then check
hermes/setup-bot.sh offload --check        # check only; changes nothing
```

The new profile is Hermes' own clone of your active profile (`hermes profile create
--clone`). The bot runs on the LLM your Hermes already uses, whether Grok, OpenRouter or a
local model, with the same credentials. Nothing in the kit picks a model. Hermes leaves
messaging channels behind, but the rest of that profile's `.env` comes along, so remove
anything the bot should not hold. `--clone-from <profile>` clones a different profile.

The script then writes a fresh `API_SERVER_KEY` and the port into the bot's `.env`
(refusing a port another profile already uses), installs the SOUL and the floor, checks
them, and prints the three settings the plugin needs. Add `--host 0.0.0.0` if Claude Code
runs on another machine. Run it again on an existing profile and it reinstalls the rules,
keeps the profile's own deny rules, and leaves the API settings alone.

The check runs 46 commands through `hermes approvals test` (nothing is executed) and fails
if one that must be blocked gets through, or one that must keep working is blocked. Rerun it
after any config change. Start the gateway afterwards, or restart it after a reinstall, so
the bot reads its SOUL.

**GitHub access is the one thing the kit does not set up.** A bot uses the `gh` login of the
system user it runs as, so every profile of that user shares one GitHub account. A token in
the profile's `.env` does not work: Hermes strips `GH_TOKEN` and `GITHUB_TOKEN` from every
command a bot runs. As that user, once:

```bash
gh auth login                     # or: gh auth login --with-token < token.txt
gh auth setup-git                 # so git push uses the same login
git config --global user.name  "Your Name"
git config --global user.email "you@users.noreply.github.com"
```

Prefer a fine-grained token limited to the repositories the bot works on, without admin
rights. The floor stops the obvious mistakes; the token decides what is possible at all.
`setup-bot.sh` ends by reporting which account that user is logged in as.

When you delegate a PR, say so in the task: "the owner approved opening this PR". `gh pr
create` stays allowed on purpose, since an unwanted PR is closed with one click, so the SOUL
is what gates it. Add `*gh pr create*` to the floor if you want that gate to be hard.

**The floor is a guardrail, not a wall.** It matches command text, so it stops mistakes and
the obvious injected instructions, but a shell can always find another spelling (pushing
the current branch while on `main`, for one). The wall is on GitHub: protect the default
branch, without an admin bypass, and give the bot the narrowest login that does the job,
not an admin.

Leave `approvals.unattended_mode` at its default, `deny`, so anything Hermes flags as
dangerous is refused too. `approve` lets the bot run those unattended and leaves the floor as
the only thing in the way; the check reports it.
