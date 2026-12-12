---
name: board
description: Lay out the current discussion, a brainstorm, an architecture or a plan as notes and lines on a Morgan whiteboard. Use when the person asks to map, sketch or "put on a board" what you have been talking about, or runs /morgan:board with an optional board title or topic.
argument-hint: "[board title or topic]"
---

# Put it on a whiteboard

Turn what is in this conversation into a Morgan whiteboard the person can rearrange by hand. Follow
the `morgan` skill for the tools, tokens and note rules; this skill is about shaping the content.

Arguments: $ARGUMENTS

1. **Pick the board.** If the arguments name a board, `search` for it and `read` it. If none matches,
   or no board was named, create one with `boards_create` (layout `whiteboard`) and a short title in
   the person's language. When an existing board fits, add to it rather than starting another.
2. **Decide the shape before writing.** Pull out the ideas: one note per idea, the first line a short
   title, the next lines a sentence or two at most. Prefer 5–15 notes; a board that needs scrolling to
   read has too many. Decide which ideas connect: a line means "these belong together" or "this leads
   to that", not decoration.
3. **Place with intent.** Group related notes in columns about 300 apart horizontally, rows about 120
   apart, and put a flow left to right. On a board that already has notes, `read` it and place yours
   to the right of or below what is there, never on top of it.
4. **Write in one work:** `token_acquire`, the `note_create` calls, then the `line_create` calls using
   the addresses `note_create` returned, then `token_release`.
5. **Report** the board's title and address and what you added, in one or two lines.

Don't copy code, logs or long quotes onto notes: a note holds a thought, and the person keeps it in
plain text.
