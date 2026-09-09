# Agent guide

This file is for agents installing or publishing [god-assist](https://github.com/ajtazer/god-assist). It does not replace `SKILL.md`.

## What this is

A Cursor skill. The user says `god assist`. You become a thinking layer:
chat and shape the next Claude Code prompt. You read a Claude Code terminal
**only** when the user says `next`, then emit a short Did/Now plus a
paste-ready prompt.

Do **not** install this into Claude Code. That would change the worker.
This skill only changes the conductor.

Do **not** edit `~/.cursor/skills/claude-assist/SKILL.md`. God Assist is a
separate skill on purpose.

## Install (Cursor)

1. Read `README.md` and `SKILL.md`.
2. Copy `SKILL.md` to `~/.cursor/skills/god-assist/SKILL.md` (create the directory if needed).
3. Confirm the skill is loadable when the user says `god assist`.
4. Stop. Do not add plugins, hooks, or Claude Code marketplace entries.

## Publish (only if asked)

Repo name: `god-assist`. Owner: the GitHub account that owns this repository.

Do not commit secrets. `SESSION.md` is a handoff note; omit it from the public repo unless the user wants it.

## Source of truth

- Behavior lives in `SKILL.md`.
- Thinking-mode chat has no required template.
- `next` output is two lines (`Did` / `Now`) plus an optional fence.
