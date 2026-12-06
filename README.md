# tickerall-skills

Instructions that teach your AI coding agent how to build on [TickerAll](https://tickerall.com), a hosted
REST + WebSocket API for MetaTrader 4 and 5 broker accounts.

With these installed, an agent knows how to connect a broker account, place and close trades with an
`Idempotency-Key`, read positions and history, stream ticks with gap detection, verify webhooks, and handle
errors such as `409 TRADE_UNCONFIRMED` (the outcome is unknown: read your positions before retrying) instead
of guessing. It is also told to trade a live account only when you say so, to test on a demo account, and to
keep keys out of code.

| File | For |
|---|---|
| `AGENTS.md` | Any coding agent that reads `AGENTS.md` (Codex, Cursor, GitHub Copilot, and others) |
| `CLAUDE.md` | Claude Code |
| `plugins/tickerall/` | A Claude Code plugin holding the `tickerall` skill (`skills/tickerall/SKILL.md` plus a `references/` folder) |

These files are a summary written for agents, not the reference. The API docs at
https://tickerall.com/docs (and https://tickerall.com/openapi.json) win when they differ.

## Install

### Claude Code (plugin)

Inside Claude Code:

```
/plugin marketplace add TickerAll/tickerall-skills
/plugin install tickerall@tickerall-skills
```

Or from a shell, without opening Claude Code:

```bash
claude plugin marketplace add TickerAll/tickerall-skills
claude plugin install tickerall@tickerall-skills
```

Claude loads the skill when a task mentions TickerAll; you can also run it by name as `/tickerall:tickerall`. Update later with `claude plugin marketplace update tickerall-skills`.

### Any shell, no Claude Code needed

Install the Claude Code skill only, for every project (`~/.claude/skills`) or one project (`.claude/skills`):

```bash
npx degit TickerAll/tickerall-skills/plugins/tickerall/skills/tickerall ~/.claude/skills/tickerall
```

or with plain git:

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/TickerAll/tickerall-skills.git "$d" \
  && mkdir -p ~/.claude/skills && cp -r "$d/plugins/tickerall/skills/tickerall" ~/.claude/skills/ && rm -rf "$d"
```

Add the generic instructions to a project (run in the project root):

```bash
curl -fsSL https://tickerall.com/agents.md -o AGENTS.md     # any agent
curl -fsSL https://tickerall.com/claude.md -o CLAUDE.md     # Claude Code
```

The same files are in this repository: `AGENTS.md` and `CLAUDE.md` at the root.

## What to expect

The agent will refuse to trade a live account unless you tell it to, and will reconcile an unknown trade
outcome by reading your positions instead of resending. You still own your keys: put them in environment
variables, never in the prompt or the repo.

## About this repository

It is generated from the TickerAll source tree; see [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a
problem. Licensed under the [MIT License](LICENSE).
