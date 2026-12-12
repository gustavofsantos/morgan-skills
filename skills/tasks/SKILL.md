---
name: tasks
description: Track work on a Morgan taskboard: turn a plan into cards in columns, and move cards as the work goes. Use when the person asks to put a plan or to-do list on a taskboard, to update a taskboard, to move a card, or runs /morgan:tasks with an optional board title.
argument-hint: "[taskboard title]"
---

# Work from a taskboard

Keep a Morgan taskboard in step with the work. Follow the `morgan` skill for the tools, tokens and
note rules; this skill is about cards and columns.

Arguments: $ARGUMENTS

## Set up

1. Find the taskboard: `search` for the title in the arguments, or `boards_list`. `read` it to learn
   its columns and their ids, and the cards already there. Use the column ids from `read`; never
   guess them.
2. If there is none and the person wants one, `boards_create` with layout `taskboard`.
3. To add a plan: one card per task a person would tick off, the first line an action ("Revisar
   política de devoluções"), detail on the next lines. Skip cards that already exist; `read` first.
   `note_create` with `column` puts a card at the top of that column, so create them in reverse order
   when the order matters.

## While working

- When you start a task that has a card, move it with `note_move` to the column that means "doing",
  and to the "done" column when it is finished. Work out which column is which from their names.
- To pick a note up from a whiteboard into a taskboard, use `note_send` with the whiteboard's token.
- Hold the cards you will move: pass them in `notes` to `token_acquire`. Release the token when you
  stop, even if you mean to come back later; acquiring again is cheap.

Report briefly what moved or was added, with the board's address. Don't rewrite or archive the
person's cards unless they ask.
