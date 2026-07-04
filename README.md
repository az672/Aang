# 🧟 Zombie House Defense

A single-file, top-down survival game. Defend your two-story house from a zombie
apocalypse across **10 nights**. No build step — just open `index.html` in any
modern browser.

## How to play

Open `index.html` (double-click it, or serve the folder and visit it). Click
**Start Night 1**.

### The goal
Survive **10 nights**, each **10 minutes** long. Every night brings **+2 more
zombies** (2, 4, 6, 8 … up to 20 on night 10). Clear all ten nights to unlock the
**reward** and choose to keep playing or stop.

### Controls
| Input | Action |
| --- | --- |
| **WASD / Arrows** | Move (walk into furniture to **push** it) |
| **E** | Interact — grab wood, board a window/door, take the gun, use the stairs |
| **Mouse** | Aim |
| **Click / Space** | Shoot (requires the gun) |
| **🔒 Locker** (top-right) | Draw & customize your icon |

### The house
- **Ground floor:** wood piles and pushable furniture (chairs). Grab wood (E) and
  board up the windows and doors, or shove a chair over a window for an instant
  heavy barricade.
- **Upper floor:** the **gun**. Reach the stairs, press **E** to go up, walk to the
  gun and press **E** to grab it, then head back down to fight.
- Zombies (green, yellow eyes) climb through unboarded windows and doors. Board
  them shut before they break in. If they get inside, shoot them — they bleed red.
- The **person is white**; watch your HP bar. If it hits zero, it's game over.

### Your icon / locker
Click the **🔒 Locker** in the top-right at any time to open a 16×16 drawing pad.
Paint anything with the palette (there's an eraser too), **Save & Close**, and your
custom icon shows in the HUD. It's saved in your browser between sessions.

## Tuning
All the knobs live at the top of the `<script>` block in `index.html`:
`NIGHT_DURATION` (seconds per night, default 600 = 10 min), `TOTAL_NIGHTS`,
`ZOMBIE_SPEED`, `PLAYER_SPEED`, `MAX_BOARDS`, and more. Lower `NIGHT_DURATION` if
you want shorter nights for quick testing.
