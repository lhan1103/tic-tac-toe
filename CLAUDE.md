# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open `index.html` directly in any browser — no build step, no server needed:

```bash
open index.html
```

There is no test suite, linter, or package manager. All code lives in the single file.

## Architecture

Everything is in `index.html`: HTML structure, CSS, and JS are all inline. No external dependencies.

**Two screens** toggled by adding/removing the `.active` CSS class:
- `#screen-mode` — mode select (shown on load)
- `#screen-game` — game board

**State object** (`state`) is the single source of truth:
- `board: [9]` — `null | 'X' | 'O'`
- `currentPlayer` — whose turn it is
- `mode` — `'ai'` (X=human, O=computer) or `'2p'`
- `gameOver`, `winner` (`{ player, indices } | null`), `aiTurn`

**Data flow:** user interaction → mutate `state` → call `render()` → DOM reflects state. Never mutate the DOM directly outside of `render()`.

**Key functions:**
- `handleClick(index)` — validates and applies a human move, triggers AI if needed
- `aiMove()` — picks a random empty cell after a 500ms delay; guarded by `state.gameOver || !state.aiTurn` to handle stale `setTimeout` calls (e.g. if New Game is clicked during the delay)
- `checkWinner(board)` — pure function, returns `{ player, indices }` or `null`
- `render()` — sole DOM writer; reads only from `state`
- `startGame(mode)` — resets all six state fields and switches to the game screen

## Commit and push conventions

After every logical unit of work, commit with a clean conventional commit message (`feat:`, `fix:`, `docs:` prefix) and push to `origin/main`:

```bash
git add <files>
git commit -m "feat: description of what changed"
git push
```

Always push — never leave completed work only in local commits. This ensures the GitHub repo always reflects the current state of the project and any change can be reverted.
