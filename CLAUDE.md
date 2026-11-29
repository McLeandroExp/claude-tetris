# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

There is no build step, package manager, linter, or test suite. Nothing to install or compile.

- Run the game: open `index.html` in a browser (`start index.html` on Windows), or serve the folder statically, e.g. `python -m http.server 8000` and visit `http://localhost:8000`. The README recommends the server option.
- Verify changes: there are no automated tests. Check the behavior manually in a browser and watch the devtools console for errors.

## Architecture

Three files, no modules, no bundler, no dependencies (there is no `package.json`).

- `index.html` defines the DOM that `game.js` binds to by id: `#board` (canvas, 300×600), `#next-canvas` (120×120), `#score`, `#lines`, `#level`, `#overlay` / `#overlay-title` / `#overlay-score` / `#restart-btn`. `game.js` is loaded at the end of `<body>` and looks these up at startup, so renaming an id breaks the game at load. The canvas size must equal `COLS × BLOCK` by `ROWS × BLOCK` from `game.js`.
- `style.css` is presentation only.
- `game.js` holds all logic in one top-level strict-mode script.

How `game.js` fits together:

- **Global mutable state.** `board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `lastTime`, `dropAccum`, `dropInterval`, `animId`. `init()` resets all of them. It runs on load and from the restart button, so any new state must be reset there too.
- **Color indexes are shared data.** Board cells, and every value in a `PIECES` shape matrix, are indexes 1–7 into `COLORS`. A piece is `{type, shape, x, y}`. Rendering (`drawBlock`) and collision (`collide`) both read `shape` directly, so the index order of `COLORS` and `PIECES` must stay aligned.
- **Main loop.** `loop(ts)` runs under `requestAnimationFrame`, accumulates time, and drops the piece when `dropAccum >= dropInterval`. A blocked drop calls `lockPiece()`, which runs `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next` to `current`, and if the new piece already collides it calls `endGame()`.
- **Input.** One `keydown` listener. `KeyP` is handled before the paused/game-over guard. Every other key is ignored while paused or after game over. `updateHUD()` runs after every key, including keys that change nothing.
- **Pause/resume.** `togglePause()` cancels the animation frame. Resuming calls `loop(performance.now())` directly, so it must set `lastTime` first, which it does.
- **Scoring and speed.** `clearLines()` multiplies `LINE_SCORES[n]` by the level before recomputing `level` from `lines`. It also recomputes `dropInterval` there. Soft drop gives 1 point per row, hard drop 2 per row (based on `ghostY()`).
- **Collision and rotation.** `collide()` treats `y < 0` as free, so pieces can sit above the visible board. Walls, floor, and filled cells block. `tryRotate()` tries horizontal kicks `[0, -1, 1, -2, 2]` only, with no vertical kicks.
- **Ghost piece.** `ghostY()` is recomputed on every `draw()`, not cached.

## Conventions

- UI text and the README are in Spanish (`lang="es"`, "Puntuación", "Reiniciar", "PAUSA"). Keep new user-facing text in Spanish. "GAME OVER" is the one English label already in place.
- Keep the project dependency-free and build-free, as the README describes.
- If you change a tunable constant (`COLS`, `ROWS`, `BLOCK`, `COLORS`, `LINE_SCORES`, the initial `dropInterval`), update the README's "Personalización" section and the canvas dimensions in `index.html` to match.
