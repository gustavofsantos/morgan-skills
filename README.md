# Morgan for Claude Code

A Claude Code plugin for [Morgan Issues](https://github.com/gustavofsantos/morgan), the local issue
tracker of Morgan V4. It teaches Claude Code to use the `mi` command. There is no MCP server.

| Part | What it does |
| --- | --- |
| `skills/morgan` | Read boards and issues, write tokens, ask the person and wait. Loads when you talk about issues. |
| `/morgan:work <issue>` | Picks up an issue, does it, and keeps it up to date. |
| `/morgan:tasks [board]` | Files a plan as issues. |

## Install

Install Morgan Issues first, from a clone of its repository, with `make install`. Check that agents
find it with `mi --version`.

```
/plugin marketplace add gustavofsantos/morgan-skills
/plugin install morgan@morgan-skills
```

## Coming from Morgan 0.3.x

Version 0.2.0 of this plugin is only for Morgan Issues. It no longer starts `morgan mcp`, and it has
nothing about whiteboards, notes or lines; `/morgan:board` is gone. The 0.3.x app keeps working: to
keep an agent connected to it, add its server by hand with
`claude mcp add --scope user morgan -- morgan mcp`. Tasks are not imported into Morgan Issues.

## Develop

```
claude --plugin-dir ~/Projects/morgan-skills
claude plugin validate .
```
