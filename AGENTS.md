# Agent guide

This file is for agents installing or publishing [god-assist](https://github.com/ajtazer/god-assist). It does not replace `SKILL.md`.

## What this is

A thinking-layer skill. The user says `god assist`. You become the conductor:
chat and shape the next Claude Code prompt. You read a Claude Code terminal
**only** when the user says `next`, then emit a short Did/Now plus a
paste-ready prompt.

This skill changes the conductor, not the worker. Even when it is installed
into Claude Code as a plugin, it must never implement the feature itself and
never type into another agent's TUI.

Do **not** edit `~/.cursor/skills/claude-assist/SKILL.md`. God Assist is a
separate skill on purpose.

## Layout

```
.claude-plugin/plugin.json       plugin manifest ("skills": ["./"])
.claude-plugin/marketplace.json  self-hosted marketplace, name: ajtazer
SKILL.md                         the skill — source of truth for behavior
README.md                        user-facing, non-technical
AGENTS.md                        this file
```

`SKILL.md` stays at the repo root. The plugin manifest points at `./`, and the
Cursor install path copies that same file. Do not move it.

## Install (Claude Code)

```
/plugin marketplace add ajtazer/god-assist
/plugin install god-assist@ajtazer
```

## Install (Cursor)

1. Read `README.md` and `SKILL.md`.
2. Copy `SKILL.md` to `~/.cursor/skills/god-assist/SKILL.md` (create the directory if needed).
3. Confirm the skill is loadable when the user says `god assist`.
4. Stop. Do not add hooks or rewrite the user's other skills.

## Publish

Repo name: `god-assist`. Owner: the GitHub account that owns this repository.

Before pushing a manifest change:

```
claude plugin validate . --strict
```

Bump `version` in `.claude-plugin/plugin.json` for any behavior change to
`SKILL.md`. Do not commit secrets. `SESSION.md` is a local handoff note and is
gitignored; keep it out of the public repo.

## Known gap — host-agnostic `next`

`SKILL.md`'s `next` step reads `~/.cursor/projects/*/terminals/*.txt`. That
path only exists under Cursor, so the terminal-reading step is a no-op when the
plugin is installed into Claude Code.

Planned follow-up: make terminal discovery fall back in order — Cursor dumps,
then `tmux capture-pane`, then ask the user to paste the last ~200 lines. Until
that lands, README documents the limitation. Do not silently invent a terminal
source.

## Source of truth

- Behavior lives in `SKILL.md`.
- Thinking-mode chat has no required template.
- `next` output is two lines (`Did` / `Now`) plus an optional fence.
