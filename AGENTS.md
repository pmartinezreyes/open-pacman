# AGENTS.md - Pac-Man Clone (Vanilla JS)

## Project Overview
Vanilla JavaScript Pac-Man clone built with Spec-Driven Development. No build tools, no package.json, runs directly in browser.

## Running the Game
Open `src/index.html` in a browser. No server required.

## Architecture & Module Loading Order
Scripts load in this order (defined in `index.html`):
1. `js/maze.js` - Maze data, constants (MAZE, TUNNEL_ROW, PACMAN_START, GHOST_STARTS)
2. `js/game.js` - Game logic (createGame, update, collision, movement)
3. `js/render.js` - Canvas drawing (drawWalls, drawDots, drawPacman, drawGhost, drawHUD)
4. `js/main.js` - Game loop, input handling, overlay screens

**Critical**: Order matters. Later scripts depend on globals exported by earlier ones.

## Cross-Module Communication
Uses `window` globals (no modules/imports):
- `maze.js` → `window.MAZE`, `window.TUNNEL_ROW`, `window.PACMAN_START`, `window.GHOST_STARTS`
- `game.js` → `window.createGame`, `window.update`, `window.DIRS`
- `render.js` → `window.draw`
- `main.js` consumes all of the above

## Key Constants
- `TILE = 20` (px per cell) — canvas is 28×31 tiles = 560×620
- `PACMAN_SPEED = 0.125` cells/frame (aligns every 8 frames)
- `GHOST_SPEED = 0.1` cells/frame
- Grid values: `0`=empty, `1`=wall, `2`=dot, `3`=ghost door

## Spec-Driven Development
This project uses spec-driven development workflow. Skills installed:
- `spec` - Specification engineering
- `spec-impl` - Specification implementation

See `skills-lock.json` for skill versions.

## No Build/Test/Lint
- No package.json, no node_modules
- No test framework configured
- No formatter/linter configured
- Changes verified by opening `index.html` in browser

## Common Tasks
| Task | Command |
|------|---------|
| Run game | Open `src/index.html` in browser |
| Modify maze | Edit `MAZE_STR` in `src/js/maze.js` |
| Adjust speeds | Edit `PACMAN_SPEED` / `GHOST_SPEED` in `src/js/game.js` |
| Change colors | Edit constants in `src/js/render.js` |

## Gotchas
- Maze is parsed from strings → `MAZE` array. Each game copies `MAZE` to `game.grid` (mutated for eaten dots).
- Tunnel wrapping only works on `TUNNEL_ROW` (row 14).
- Ghost door (value `3`) blocks Pac-Man but not ghosts.
- No ES modules — all communication via `window` globals.