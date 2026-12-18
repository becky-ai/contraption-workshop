# NEXT

**Where we stopped:** v0 is playable apart from the celebration screen.
- There are three parts: ramp ↘, ramp ↙ and the spring. The simulation rules below are now coded in the pure function `simulate(level, placed)`, in the `<script id="sim">` block.
- There are two trays: Player 1 (pink, ramps) and Player 2 (blue, spring). Tap a part in a tray, then tap an empty space to place it. Tap a placed part to send it back to its tray. Each tray part shows how many are left. Parts are drawn as shapes with arrows, so the colour is never the only clue.
- On laptops and TVs (wide landscape screens), GO and the trays sit beside the board so everything fits on a 720p screen. On phones they sit below the board.
- Level 1 ("Under and up") was redesigned. Under these rules an empty cell always pulls the treat down, so a ramp only pushes it one cell sideways and the treat never rises except on a spring. Now a wall cuts off the bowl from above. Solution: ramp ↘ at (0,5), ramp ↘ at (1,5), spring at (2,5), and the treat bounces up into the bowl. A brute-force search found no win that skips either tray.
- A win currently only shows the message "🎉 Yum! The treat reached the bowl!".

Headless check, which should print `[]`:
```
node -e 'const h=require("fs").readFileSync("index.html","utf8");const m={exports:{}};new Function("module",h.match(/<script id="sim">([\s\S]*?)<\/script>/)[1])(m);console.log(m.exports.checkLevels())'
```
`checkLevels()` confirms that each level's solution fits its trays, uses every player's tray, reaches the bowl, and that the empty board does not win.

**Next small step (one 20–30 min session):**
The celebration screen. When the treat reaches the bowl, show a papercraft overlay (the bowl, some confetti, "Yum!") with a "Play again" button that clears the parts. Respect reduced motion. After that, v0 is complete.

**Step after that:** start v1 with the setup screen: 1–4 players, names and a companion each, saved only in `localStorage`. The tray labels then use those names instead of "Player 1/2".

## Simulation rules for v0
- The treat has a position and a heading (down, left, right or up). On each tick it moves one cell.
- Empty cell: heading becomes down (gravity). The exception is just after a spring, when the treat keeps going up for 2 cells.
- Ramp ↘: heading becomes right. Ramp ↙: heading becomes left.
- Spring: heading becomes up for 2 cells, then the treat falls again.
- A wall or the board edge in its path: the treat stops ("so close!").
- Bowl: win.
- Safety cap of 200 ticks, which ends in "it's going round in circles!"
- Levels are stored as data: `{ name, grid: [...strings], trays: { p1: {rampR:2, rampL:1}, p2: {spring:1} }, solution: [{x, y, part}] }`. Parts can only go on empty `.` cells.
- Design note: the treat only moves sideways on ramps (one cell per ramp) and only rises on a spring, so design levels around short hops.
