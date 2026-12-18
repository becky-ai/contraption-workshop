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

**Colour scheme chosen: E, "Night sky".** There's a navy table (`#1d2747`), a pale board (`#e9eef9`, cell lines `#c3cce3`) and slate walls (`#3a4466`, edge `#272f4a`). Player 1 is magenta (`#d64d8a` / dark `#9e2d60`) and Player 2 is cyan (`#2499b5` / dark `#146a80`). The GO button is amber (`#f0a92c` / `#b67a12`), Reset is slate blue (`#5d6a8f` / `#424c6b`) and the dropper/bowl spots are `#fff1c9`. The treat stays orange. White text on the amber GO is hard to read, so check with the user before choosing the fix (darker amber or dark text). The game hasn't been changed yet.

**Candidate next steps (you pick one; each is a 20–30 min session):**
1. **Celebration screen.** When the treat reaches the bowl, show a papercraft overlay (bowl, confetti, "Yum!") with a "Play again" button. This finishes v0. Before building it, I'll check the wording and look with you.
2. **Apply colour scheme E.** All the colours are in one block at the top of `index.html`, and the title and message text need to be light on navy. This one is quick.
3. **Level 2.** A second puzzle that uses ramp ↙. I'll show 2–3 layout sketches first.
4. **Setup screen (start of v1).** 1–4 players, with names and companions saved only in `localStorage`. The trays would use those names.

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
