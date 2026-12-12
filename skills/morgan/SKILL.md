---
name: morgan
description: How to read and change the person's Morgan boards (quadros) with the Morgan MCP tools (read, search, boards_list, token_acquire, note_create, line_create, note_move, …). Use this whenever the person mentions Morgan, a board or quadro, a whiteboard or taskboard, a note or nota on a board, a morgan:// address, or asks to "put this on a board", "check my board", "move the card", even when they don't name Morgan.
---

# Working with Morgan

Morgan is a local app of **boards** with **notes** and **lines**, for one person thinking. You reach
it through the Morgan MCP server; Morgan has no agent of its own, so you are the agent. Everything you
write shows up in the app under your client's name, and the person can Undo or Revert it. Write as a
guest on someone's desk: small, legible, easy to take back.

Tools are named here by their bare name (`read`, `token_acquire`); in your tool list they carry a
prefix such as `mcp__morgan__` or `mcp__plugin_morgan_morgan__`. Use **one** Morgan server for a whole
piece of work: a write token works only on the connection that got it, so acquiring through one
server and writing through another is refused.

## The model

- **Board** (quadro): a `title` and a `layout`, fixed at creation:
  - `whiteboard`: notes placed freely by `x`, `y`, joined by lines.
  - `taskboard`: columns of cards. The columns and their ids come from `read` of the board.
- **Note** (nota): plain text, one of 7 colors (`yellow`, `orange`, `pink`, `purple`, `blue`,
  `green`, `graphite`), a position and size. On a taskboard a note is a card in a column.
- **Line** (linha): joins two notes on the same board. Straight, no label, at most one per pair.
- **Address**: every item is `morgan://<kind>/<id>`, kind `board`, `note`, `line` or `change`.
  Tools take and return addresses; quote them back to the person when you mention an item.

## Read before you write

1. Find the board: `boards_list` (most recently used first) or `search` with words from its title or
   notes. Search ignores case and accents and matches all words.
2. `read` the board's address. It returns its notes, lines and, on a taskboard, its columns. Read
   before you change anything, so you build on what is there instead of duplicating it.
3. If several boards could match, ask which one instead of guessing.

## Write in one piece of work

Every write to a board needs that board's write token. The token groups what you do into one **work**
the person sees and can undo at once.

1. `token_acquire` with the `board`. Pass `notes` with the notes you plan to change, so they are held
   for you from the start. Creating a board (`boards_create`) needs no token.
2. Pass `token` on every write: `note_create`, `note_update`, `line_create`, `note_move`,
   `note_send`, `archive`.
3. `token_release` when you finish, and also when you stop early or a write fails. An unreleased
   token holds the notes until it lapses after 10 minutes without a write.

Other agents may work on the same board. The token holds notes, not the board: notes you asked for,
created or changed. If another agent holds a note you need, the request is refused. Tell the person
which note is busy; don't retry in a loop. The person at the app never needs a token and is never
blocked.

## Writing notes

- Plain text only: no markdown, no bullets with `*`, no `#` headings. The **first line works as the
  title**, so make it short and meaningful; details go on the following lines.
- One idea per note. Several short notes joined by lines read better than one long note.
- On a whiteboard, leave out `x` and `y` and the note goes below the others. Give positions only when
  the layout carries meaning (columns of related ideas, a left-to-right flow). New notes are about
  260 × 64; leave room, about 300 apart horizontally and 120 vertically.
- On a taskboard, pass `column` (the column id from `read`); the card goes to the top of it. Use
  `note_move` with `column` and an optional `position` (0 is the top) to move a card.
- `note_send` takes a note off a whiteboard and puts it at the top of a taskboard's first column,
  with its lines, in one change. Use the **whiteboard's** token.
- Your new notes show in blue in the app until the person edits them; don't set `color` just to mark
  them as yours. Use color only when it means something the person asked for.
- `archive` removes a board, note or line. The person can undo it, but say plainly what you removed.

## Reporting back

After writing, tell the person in one or two lines what you did and where: the board's title and
address, how many notes and lines you added or changed. They will see it in the app, so don't repeat
the content of every note.

## Example

The person: "Coloca no quadro da liquidação as ideias que discutimos para a política de devoluções."

1. `search` "liquidação" → `morgan://board/…` "Lançamento da liquidação de verão".
2. `read` it; there is already a note "Política de devoluções".
3. `token_acquire` with that board and the existing note's address.
4. `note_create` three notes, e.g. "Prazo de 30 dias\nPara itens da liquidação, igual ao resto da loja".
5. `line_create` from "Política de devoluções" to each new note.
6. `token_release`, then: "Adicionei 3 notas ligadas a 'Política de devoluções' no quadro Lançamento
   da liquidação de verão (morgan://board/…)."
