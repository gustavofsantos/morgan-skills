---
name: work
description: Pick up a Morgan issue and do it, keeping the issue up to date as you go. Use when the person asks you to work on, take or continue an issue (MOR-12 or an mi://issue/ address), or runs /morgan:work.
argument-hint: "<issue key or address>"
---

# Work on an issue

Follow the `morgan` skill for the commands and tokens. This skill is the order of things.

Arguments: $ARGUMENTS

1. **Read** the issue with `mi issue show`, the related issues that matter, and its board with
   `mi board show`. The column rules say how this person wants work to flow; follow them over any
   habit of yours. With no issue named, ask which one.
2. **Take it:** `mi token request --name "<the work>" MOR-12`. If someone holds it, stop and say who.
3. **Say you started** by moving it to the column whose rules fit, if one does. Don't invent a step
   the board doesn't have.
4. **A folder to work in.** If you are already in the checkout the person wants changed, work there.
   Otherwise, when the issue's project has repositories:

   ```sh
   mi workspace list                                  # reuse the issue's, if it has one
   mi workspace new --issue MOR-12 --token <token>    # prints the folder and the branches
   mi workspace up <name> --token <token>             # the project's start command, if needed
   ```

5. **Do the work.** Comment when there is something the person would want to know later: a decision, a
   cause found, a pull request. When you can't go on without them, ask with `--answer` and `wait`.
6. **Hand it back.** Comment what was done and how you checked it, then move the issue as the column
   rules say. If the next column is only for the person, leave it and say it is ready.
7. **Clean up:** `mi workspace down` what you started. `mi workspace remove` only when the person
   asks or the board's rules say so; it is refused while anything is not committed and pushed, and
   `mi workspace show <name>` lists what is left. Then `mi token release <token>`.
