# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single-file HTML5 Canvas 2D tank battle game. No build system, no dependencies, no package manager. The entire game is `tank-battle.html` (also copied as `index.html` for GitHub Pages).

## Serving locally

```bash
python -m http.server 3000
# then open http://localhost:3000/tank-battle.html
```

The `.claude/launch.json` is already configured for this — use `preview_start` with name `tank-battle`.

## Deploying

The repo is published at **https://wubingcao.github.io/tank-battle/** via GitHub Pages (master branch root, Jekyll disabled via `.nojekyll`). Push to master and Pages rebuilds automatically in ~60 seconds.

`index.html` is a direct copy of `tank-battle.html` — keep both in sync whenever the game changes.

## Code architecture

Everything lives inside the single `<script>` tag in `tank-battle.html`. There is no module system. Key globals:

| Variable | Purpose |
|----------|---------|
| `phase` | `'menu'` or `'playing'` — controls which update/draw path runs |
| `gs` | Game session state: `score`, `wave`, `tick`, timers, `over` flag |
| `player` | Player tank object |
| `enemies`, `allies` | Arrays of enemy/ally tank objects |
| `bullets` | All in-flight bullets (player, ally, and enemy) |
| `drops` | Collectible pickups on the map |
| `particles` | Visual effects: `'ring'`, `'shockwave'`, `'spark'`, `'text'` types |
| `diff` | Active difficulty preset from `DIFFS` |
| `speedScale` | Runtime speed multiplier (0.5–2.0), applied to all tank movement |

### Core loop

```
loop() → update() → draw()   (requestAnimationFrame)
```

`update()` is a single function that handles the menu click, game-over click, all game logic (player input, ally AI, enemy AI, bullet physics, drop collection, particle ticks), and array cleanup. `draw()` renders everything in painter's order: background → walls → drops → bullets → particles → ally tanks → enemy tanks → player tank → HUD → overlays.

### Weapon system

`WEAPON_STATS[level]` (1–5) defines `angles` (spread offsets in radians), `dmg`, `cdRate`, and a display `col`. `fireWeapon()` iterates the angles array and calls `fireBullet()` for each. Allies use the same `WEAPON_STATS[player.weaponLevel]` when shooting.

### Bullet ownership

All bullets carry `fromPlayer: true/false`. Player bullets and ally bullets both use `fromPlayer: true` — they damage enemies only. Enemy bullets (`fromPlayer: false`) check allies first, then the player. Allies act as bullet shields.

### Drop system

`drops` array entries have a `type` string: `'health'`, `'star'`, `'weapon'`, `'bomb'`, `'ally'`. Collection logic is in `update()` under the drops loop. New drop types only need: a case in the drop-collection block, a visual in `drawDrop()`, and a spawn trigger (timed in `update()` or from `enemyKillDrop()`).

### Ally AI

Each frame, each live ally finds the nearest enemy, rotates toward it, advances if distance > 140px, and fires using the player's weapon stats. With no enemies it loosely follows the player. Max 3 allies (`MAX_ALLIES`). Collecting an ally drop at max heals the weakest ally instead of spawning.

### Enemy AI

Enemies pick the nearest target (player or any live ally), rotate toward it, advance if distance > 160px, and fire with random spread. Speed and HP scale with `gs.wave` and the active `diff` preset.
