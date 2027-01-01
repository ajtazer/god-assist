# God Assist

Talk through the idea first. When you say **next**, it looks at Claude Code
and gives you a short **Did / Now** plus the paste.

## Install

### Claude Code

```text
/plugin marketplace add ajtazer/god-assist
/plugin install god-assist@ajtazer
```

### Cursor

Copy/paste into your coding agent:

```text
Install the god-assist skill from https://github.com/ajtazer/god-assist, refer to the repo's AGENTS.md for instructions.
```

## Use

Say **god assist** to turn it on. Chat normally while you shape the idea.
Say **next** when Claude Code is idle and you want the paste.
Say **stop god assist** to turn it off.

> Note: `next` finds Claude Code's terminal in the Claude Code desktop app,
> Cursor, or tmux. Anywhere else, it asks you to paste the last ~200 lines.
