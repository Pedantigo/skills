# Pedantigo skills

Agent skills that help AI coding agents use [Pedantigo](https://pedantigo.dev), the struct-tag validation library for Go, correctly.

Pedantigo v2 reads the same `validate` struct tag as go-playground/validator, so agents trained on that library write rules that look right and behave differently. The most common case is `required`: in Pedantigo it means the JSON key was present, so a key holding `""`, `0` or `false` passes. The skill gives an agent Pedantigo's own model before it writes or reviews any tag.

## Install

```bash
npx skills add Pedantigo/skills
```

Run it from your project. It needs Node.js 22.20 or later, lets you choose the coding agents to install the skill for (for example Claude Code and Codex), and installs it into the current project. Add `-g` to install it for all your projects instead:

```bash
npx skills add Pedantigo/skills -g
```

### Install by hand

Copy the `skills/using-pedantigo` folder into the skills folder of your agent:

| Agent | Project | All projects |
|---|---|---|
| Claude Code | `.claude/skills/using-pedantigo` | `~/.claude/skills/using-pedantigo` |
| Codex | `.agents/skills/using-pedantigo` | `~/.agents/skills/using-pedantigo` |

## What the skill covers

`using-pedantigo` is one skill. An agent loads it when a Go project depends on `github.com/Pedantigo/pedantigo/v2`, or when you ask to add or evaluate Pedantigo.

- How Pedantigo thinks: which rules run while decoding JSON and which run when validating a value.
- A setup flow for a project that does not use it yet.
- A review flow for a project that already does.
- Where it fits: HTTP request bodies (including the Echo binder), config input, LLM output, JSON Schema and OpenAPI, and where another tool fits better.
- Choosing a constraint by intent, a catalog of the built-in constraints, error handling, and tests for your structs.

Behaviour that rests on reading the Pedantigo source alone, with no test behind it, is listed in `skills/using-pedantigo/references/unverified.md`, so an agent checks it before relying on it.

## Prompts to try

Open your Go project in your agent, then paste one of these.

### Find where Pedantigo can be used

```text
Use the using-pedantigo skill. Look through this Go project and find every
place that accepts untrusted data: HTTP request bodies, config files, queue
messages, and LLM or tool output. For each one, tell me what validates it
today and whether Pedantigo would be a good fit, with the file and line.
Say where another approach is the better choice. Do not change any code.
```

### Review existing Pedantigo usage

```text
Use the using-pedantigo skill. Review how this project uses Pedantigo.
For each struct with a validate tag, check that every rule means what the
author intended, especially `required` (key present, not non-empty), which
function parses the data, and how errors reach the caller. Report findings
grouped by file with the file and line, and say what the one-line fix is.
Do not change any code.
```

### If the skill is not installed

Ask the agent to read the skill first:

```text
Read https://raw.githubusercontent.com/Pedantigo/skills/main/skills/using-pedantigo/SKILL.md
and follow it, then <paste one of the prompts above, without its first sentence>.
```
