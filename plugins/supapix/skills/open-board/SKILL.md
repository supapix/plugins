---
name: open-board
description: "Open one of the person's Supapix boards and give them its link. Use when they say \"open my Supapix board\", \"show my boards\", \"switch to the … board\", or start talking about a Supapix project."
argument-hint: "[board name]"
---
# Open a Supapix board

The Supapix tools come from the `supapix` connector (MCP server). Use them; never guess a board or a link.

1. **No Supapix tools?** Say the Supapix connector isn't connected yet. In Supapix, Settings → Connect your AI shows how. Stop here.
2. **A board was named** (in the message, or after the command: $ARGUMENTS): call `open_board { name }`. If the name is not found or matches more than one board, call `list_boards` and show the closest few. Ask which one.
3. **No board named:** call `list_boards`. Show the ten most recently updated boards as a short list (name, workspace, when it changed). Ask which one, then call `open_board { boardId }`.
4. Call `list_canvases` and give the person the board's link (`boardUrl`) and its canvases as a short list.
5. Ask what they want to do on the board.

Never create, rename, move or delete a board here. Opening one is all this does.
