# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Asteroids clone in plain HTML5 Canvas and JavaScript. No dependencies, bundler, package.json, build, lint or tests; keep it that way unless asked otherwise.

Open `index.html` directly, or serve it with `npx serve .` (http://localhost:3000). Verify changes by playing in the browser and checking the console.

The README links a GitHub Pages demo, so asset paths must stay relative.

## Architecture

All game logic is in `game.js`, loaded as a classic script (not a module) by `index.html`.

- **Loop:** `loop` calls `update(dt)` then `draw()`. `dt` is in seconds and capped at 0.05. Movement and timers scale by `dt`, except ship drag (`DRAG`), which is applied per frame and so depends on refresh rate.
- **State:** module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`), reset by `initGame()`. `state` is `'playing'`, `'dead'` (respawn delay: asteroids and particles keep moving) or `'gameover'` (only particles update). `update` has a separate early-return branch for each non-playing state, so a new entity type must be handled in each relevant branch, in `draw`, and in `initGame`/`nextLevel`.
- **Entities:** classes with `update(dt)` and `draw()`. Removal is by setting `dead = true` and filtering the array afterwards. Asteroids created by `split()` are collected separately and appended after the collision loop.
- **Asteroid sizes:** `RADII`, `SPEEDS` and `POINTS` are parallel arrays indexed by size 1–3 (index 0 unused).
- **Space:** the playfield wraps (`wrap`) for ship, bullets and asteroids, not particles. Collision distance (`dist`) does not account for wrapping.
- **Input:** `keys` holds held keys; `pressed(code)` consumes a one-shot press, so firing is one shot per key press.
- **Canvas size:** 800×600 is set both in `index.html` and as `W`/`H` in `game.js`.

## Conventions

On-screen text, code comments and the README are in Spanish.

The README's game description still mentions power-ups and a shooting-star asteroid; both were removed from the code.
