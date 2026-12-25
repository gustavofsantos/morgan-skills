---
name: tasks
description: File a plan, to-do list or the outcome of a discussion as issues in Morgan. Use when the person asks to turn something into issues or tasks in Morgan, to "put this on the board", or runs /morgan:tasks with an optional board or issue.
argument-hint: "[board, or parent issue]"
---

# Turn it into issues

Follow the `morgan` skill for the commands and tokens. This skill is about shaping the issues.

Arguments: $ARGUMENTS

1. **Pick the board** from the arguments, or with `mi board list`, going by what each board is for and
   when to create there. If two could fit, ask.
2. **Look before filing:** `mi board show` it and `mi issue search` the main words. Update or comment
   on an issue that already covers something instead of filing it again.
3. **Shape them.** One issue per thing the person would tick off. The title says the outcome; the
   description says why, and how to know it is done, in a few lines. A large plan is one parent issue
   with subtasks (`--parent`). Set a priority only when the person gave one.
4. **Write:** one `mi token request` for the board, the `mi issue create` calls in the order the work
   goes, then `mi issue relate A depends-on B` only where one really waits for the other. Give the
   token back.
5. **Report** the keys and titles in a few lines.

Put them on a project (`--project`, ids from `mi project list`) when it is clear which one they are
about.
