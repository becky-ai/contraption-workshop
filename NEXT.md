# NEXT

**Where we stopped:** `index.html` exists and works. It has an 8×6 board with a dropper (top left), a bowl (bottom right) and two fixed walls, plus GO and Reset buttons. Pressing GO animates the treat falling straight down column 1, and it stops at the bottom edge with "Ooh, it stopped! So close — try again?". The simulation is the pure function `simulate(level)` in the `<script id="sim">` block. It returns `{ ticks, outcome, stoppedAt }`, and every cell currently just applies gravity. Cells are at least 48px, and on phones under 440px wide the gaps between cells are removed so the board fits.

Headless check (no browser needed):
```
node -e 'const h=require("fs").readFileSync("index.html","utf8");const m={exports:{}};new Function("module",h.match(/<script id="sim">([\s\S]*?)<\/script>/)[1])(m);const r=m.exports.simulate(m.exports.LEVELS[0]);console.log(r.outcome,r.stoppedAt)'
```
This currently prints `stopped { x: 0, y: 5 }`.

**Next small step (one 20–30 min session):**
Add ramp ↘, ramp ↙ and the spring to `simulate(level, placed)` using the rules below. Add two trays (Player 1: ramps, Player 2: spring) and tap-to-place (tap a part in a tray, then a cell; tap a placed part to remove it). Give level 1 a `trays` entry and a `solution`, and extend the headless check so the solution reaches the bowl.

**Step after that:** the celebration screen when the treat reaches the bowl, then start v1 (the setup screen with names and companions in `localStorage`).

## Simulation rules for v0
- The treat has a position and a heading (down, left, right or up). On each tick it moves one cell.
- Empty cell: heading becomes down (gravity). The exception is just after a spring, when the treat keeps going up for 2 cells.
- Ramp ↘: heading becomes right. Ramp ↙: heading becomes left.
- Spring: heading becomes up for 2 cells, then the treat falls again.
- A wall or the board edge in its path: the treat stops ("so close!").
- Bowl: win.
- Safety cap of 200 ticks, which ends in "it's going round in circles!"
- Levels are stored as data, e.g. `{ grid: [...strings], trays: { p1: {rampR:2, rampL:1}, p2: {spring:1} }, solution: [...] }`
