# Tank Battle

A browser-based 2D top-down tank battle game built with HTML5 Canvas — no dependencies, single file.

## Play

Open `tank-battle.html` in any modern browser. No server needed.

## Controls

| Input | Action |
|-------|--------|
| `W` / `↑` | Move up |
| `S` / `↓` | Move down |
| `A` / `←` | Move left |
| `D` / `→` | Move right |
| Mouse | Aim turret |
| Left click / `Space` | Shoot |
| `E` / Right-click | Deploy bomb at cursor |
| `[` / `]` | Decrease / increase speed |
| `R` | Return to menu |

## Features

### Difficulty Modes
Choose **Easy**, **Normal**, or **Hard** from the main menu. Each mode scales enemy speed, health, spawn rate, and shot frequency.

### Weapon Upgrade System
Collect the blue lightning bolt drop to level up your weapon (5 levels):

| Level | Name | Bullets | Damage |
|-------|------|---------|--------|
| 1 | Single | 1 | 20 |
| 2 | Double | 2 spread | 20 |
| 3 | Triple | 3 spread | 22 |
| 4 | Quad | 4 spread | 25 |
| 5 | 5-Spread | 5 wide | 30 |

### Bomb
Press `E` or right-click to detonate a bomb at your mouse cursor. Blast radius 160px with full damage in the inner zone and falloff toward the edge. A dashed circle preview shows the blast area. Limited supply — collect bomb drops to restock (max 5).

### Supply Drops
Drops appear on a timer and from enemy kills:

| Drop | Appearance | Effect |
|------|-----------|--------|
| Health pack | Green cross | +30 HP |
| Star | Gold star | Collect 20 → +1 life |
| Weapon upgrade | Blue lightning | +1 weapon level |
| Bomb | Bomb with fuse | +1 bomb charge |

### Lives & Respawn
Start with 3 lives (shown as ♥). When HP hits 0 you lose a life and respawn at center with full HP and 3 seconds of invincibility. Collect 20 stars to earn an extra life.

### Wave System
A new wave begins every 10 seconds. Each wave enemies spawn faster, move faster, and have more HP. Score multiplier increases with difficulty and wave number.

### Obstacles
8 stone walls scattered across the map provide cover. Bullets are blocked by walls.

### In-Game Speed Control
Use `[` / `]` keys or the HUD `−`/`+` buttons to adjust game speed from `0.50×` to `2.00×` at any time.

## Technical Notes

- Pure HTML5 Canvas — no libraries or frameworks
- Single self-contained file (`tank-battle.html`)
- Runs at 60 fps via `requestAnimationFrame`
- All game logic, rendering, and audio-free sound design in ~600 lines of JavaScript
