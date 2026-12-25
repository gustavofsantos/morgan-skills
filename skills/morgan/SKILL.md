---
name: morgan
description: How to read and write issues in Morgan Issues, the person's local issue tracker, with the `mi` command. Use this whenever the person mentions Morgan, an issue key such as MOR-12, an mi:// address, one of their Morgan boards, or asks to file, check, comment on or move an issue there, even when they don't name Morgan.
---

# Working with Morgan Issues

Morgan Issues is a local issue tracker for one person and their agents. The person uses the app; you
use `mi`. Everything you write is signed with the name you ask for, and the person reads it in the
app.

`mi --help`, and `--help` on any subcommand, is the reference for the installed version. Trust it over
this file when they disagree. If `mi` is not found, or its help doesn't say "Issues and boards from
the command line", say so instead of working around it: it may be another program with the same name.

## The model

- **Board**: columns in the order work flows. It can say what it is for and when to create an issue
  there.
- **Column**: has rules in words (`purpose`, `enter_when`, `leave_when`) for you to follow. Two are
  enforced: `requires_comment`, and `agents_can_move_here: false`.
- **Issue**: `MOR-1`. It has a title, a Markdown description, a priority (urgent, high, medium, low,
  none), comments, history, relations to other issues and maybe a **project**.
- **Project**: what an issue is about, maybe with repositories.
- **Address**: `mi://issue/MOR-1`, `mi://board/tasks`. The person copies these from the app to point
  you at something; `mi` takes them where it takes a key or a board.

Boards, columns, rules and relation types are the person's own and change from one person to the next.
Never assume a column or a board exists, or what it means: read it and follow what it says.

## Reading

Reading needs no token.

```sh
mi board list               # each board: its purpose and when to create there
mi board show tasks         # columns in order, their ids and rules, and their cards
mi issue show MOR-12        # description, relations, comments and history
mi issue search "arrow"     # words in the title, description or comments
mi project list             # project ids
mi relation list            # the words `mi issue relate` takes
```

Output is short text. `--json` gives the full reply when you need to parse it.

## Writing

Ask for a token, pass it on every write, give it back when you stop.

```sh
mi token request --name "arrow-fixer" MOR-12    # or a board: tasks
mi issue comment MOR-12 "Found the cause: the curve ignores the zoom." --token <token>
mi token release <token>
```

- **Name** yourself after the work you are doing. A name already in use is refused: pick another.
- A token is for **one board**. Ask for an issue when you work on that issue, so no other agent writes
  it meanwhile; ask for the board when you file several.
- The token also holds every issue you write. It **expires after 10 minutes without a write**, and
  when the daemon restarts. Ask for a new one if it is refused.
- Another agent holding the issue is not an error to get around. Say who holds it and stop, or work on
  something else.
- A token is one value in your shell. `mi` can't keep it for you: copy it from the reply into the next
  commands.

```sh
mi issue create --board tasks --title "Arrows ignore the zoom" --description "..." --priority high --token <token>
mi issue create --parent MOR-12 --title "Cover it with a test" --token <token>   # a subtask
mi issue edit MOR-12 --priority urgent --token <token>
mi issue move MOR-12 <column-id> --comment "Why it moves" --token <token>
mi issue relate MOR-13 depends-on MOR-12 --token <token>
mi issue archive MOR-13 --token <token>                                          # `restore` undoes it
```

Comments and descriptions are Markdown. For more than one line, pass them as
`"$(cat <<'EOF' … EOF)"` so the shell leaves backticks and `$` alone. `--description` replaces the
whole description, so `mi issue show` first and keep what the person wrote.

Before moving an issue, `mi board show` the board and read the column's rules. A column with
`agents_can_move_here: false` is the person's to fill: leave the issue where it is and say in a
comment that it is ready. Deleting issues and changing boards, columns, projects and relation types
are also theirs; don't look for a way around.

## Asking the person something

Comment the question with ready answers. They show as buttons in the app. Then wait; waiting needs no
token.

```sh
mi issue comment MOR-12 "Keep the old addresses working?" --answer "Keep" --answer "Drop" --token <token>
# ✓ Comment c14 added by arrow-fixer, with 2 answers as buttons
mi issue wait MOR-12 --after c14 --timeout 9m
```

At most 5 answers of up to 80 characters each. `--answer` also works with `mi issue move … --comment`,
when the column that holds questions is somewhere else on the board. Always pass `--after` with the
comment's id, so a quick reply is not missed.

`wait` returns on the person's click or comment and **exits 2** if the time runs out. Give the shell
call a timeout longer than `--timeout` (or run it in the background); to keep waiting, run it again.
After a long wait, ask for a new token.
