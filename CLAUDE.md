# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"小精靈冒險傳說" (Sprite Adventure Legend) is a Pokémon-inspired turn-based battle game. It is a **self-contained single HTML file** (`sprite-game.html`) with no build tools, dependencies, or build process. `index.html` simply redirects to `sprite-game.html`.

## Running the Game

Open `sprite-game.html` directly in a browser, or serve with any static file server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

There are no build, lint, or test commands — the project has no package.json, Makefile, or tooling configuration.

## Architecture

All game code (4,298 lines) lives in `sprite-game.html`, structured as three sections:

1. **CSS (lines ~8–755)** — Global styles, CSS custom properties, animations, type-specific color schemes, responsive mobile layout (max-width: 420px).

2. **HTML (lines ~758–910)** — Static screen markup for four screens: title, sprite selection, battle, result.

3. **JavaScript (lines ~910–4298)** — All game logic. Key structures:
   - `SPRITE_DATA` array (~40 sprite definitions, each with id, name, type, base stats, moves, SVG artwork, and evolution info)
   - `state` object — centralized game state (current screen, player team, active combatants, XP, battle log)
   - Screen-switching functions
   - Battle engine: turn order, damage calculation, type effectiveness (16 types, 2×/0.5× multipliers)
   - AI opponent logic
   - Evolution/level-up system
   - UI update functions (HP bars, battle log, animations)

## Game Flow

Title → Select 6 sprites → Battle (turn-based) → Result screen

During battle, players can: use moves, swap active sprite, heal, revive fainted sprites, or flee.

## Key Design Details

- **CSS variables**: `--gold`, `--dark`, `--blue`, `--neon`, `--red`, `--purple`, `--green`
- **Type effectiveness**: defined in a type matchup table inside the JS section
- **Evolution**: sprites evolve at configured levels (typically Lv.2–3) into evolved forms with improved stats
- **Sprite graphics**: SVG artwork is inlined directly in `SPRITE_DATA` per sprite

## Making Changes

Since everything is one file, navigate by section (CSS / HTML / JS) and by the relevant game system (sprite data, battle logic, UI rendering). The `SPRITE_DATA` array and `state` object are the two most central data structures.
