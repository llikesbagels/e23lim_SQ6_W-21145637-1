# Week 6 Example 1 — Vertical Scrolling Shoot 'Em Up

## Setup and Interaction Instructions

To run the sketch locally, open `index.html` in Google Chrome using Live Server.

**Controls:**
- Move: WASD
- Shoot: Spacebar (shoots in the direction you last moved)
- Restart: R (after win or game over)

Dodge the dark square obstacles and shoot the orange blobs. Survive until the progress bar fills to win.

**Adding Your Own Sounds**
1. Add your sound files to `assets/sounds/`
2. In `preload()`, uncomment the `loadSound()` lines and update the file paths
3. Uncomment the `play()` or `loop()` calls in the relevant functions

**Editing the Obstacles**
Open `data/obstacles.json` to change obstacle positions and sizes. Each entry has:
- `x` — horizontal position in pixels
- `worldY` — vertical position in world coordinates (negative = higher up in the level)
- `size` — width and height of the square in pixels

**Opening the Chrome Console**
- **Windows:** Press `F12` or `Ctrl + Shift + J`, then click the **Console** tab
- **Mac:** Press `Cmd + Option + J`

## Assets

No external assets used. All visuals are generated with p5.js.

## References

N/A
