# Morgan for Claude Code

A Claude Code plugin for [Morgan](https://github.com/gustavofsantos/morgan), the local app of boards
(quadros) with notes and lines. It connects Claude Code to Morgan's MCP server and teaches it how to
use it well.

| Part | What it does |
| --- | --- |
| `.mcp.json` | Starts `morgan mcp`, which talks to the local Morgan daemon. Data never leaves the computer. |
| `skills/morgan` | Read boards, write tokens, plain-text notes, whiteboard vs taskboard. Loads when you talk about boards. |
| `/morgan:board [topic]` | Lays out the current discussion as notes and lines on a whiteboard. |
| `/morgan:tasks [board]` | Puts a plan on a taskboard and moves cards as the work goes. |

## Install

Morgan must be installed and `morgan` on your `PATH` (the macOS cask links it; the Linux packages put
it in `/usr/bin`). Check with `morgan --version`.

```
/plugin marketplace add gustavofsantos/morgan-skills
/plugin install morgan@morgan-skills
```

If you added Morgan's MCP server by hand before (`claude mcp add morgan -- morgan mcp`), remove it:
`claude mcp remove morgan`. Otherwise its tools appear twice, as two connections, and a write token
from one is refused on the other.

## Develop

```
claude --plugin-dir ~/Projects/morgan-skills
claude plugin validate .
```
