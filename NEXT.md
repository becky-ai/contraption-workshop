# NEXT

**Where we stopped:** v0 is playable apart from the celebration screen.
- There are three parts: chute →, chute ← and the spring. The simulation rules below are now coded in the pure function `simulate(level, placed)`, in the `<script id="sim">` block.
- There are two trays: Player 1 (pink, chutes) and Player 2 (blue, spring). Tap a part in a tray, then tap an empty space to place it. Tap a placed part to send it back to its tray. Each tray part shows how many are left. Parts are drawn as shapes with arrows, so the colour is never the only clue.
- On laptops and TVs (wide landscape screens), GO and the trays sit beside the board so everything fits on a 720p screen. On phones they sit below the board.
- Level 1 ("Under and up") was redesigned. Under these rules an empty cell always pulls the treat down, so a chute only pushes it one cell sideways and the treat never rises except on a spring. Now a wall cuts off the bowl from above. Solution: chute → at (0,5), chute → at (1,5), spring at (2,5), and the treat bounces up into the bowl. A brute-force search found no win that skips either tray.
- A win currently only shows the message "🎉 Yum! The treat reached the bowl!".

Headless check, which should print `[]`:
```
node -e 'const h=require("fs").readFileSync("index.html","utf8");const m={exports:{}};new Function("module",h.match(/<script id="sim">([\s\S]*?)<\/script>/)[1])(m);console.log(m.exports.checkLevels())'
```
`checkLevels()` confirms that each level's solution fits its trays, uses every player's tray, reaches the bowl, and that the empty board does not win.

**Colour scheme E ("Night sky") is applied.** All the colours are named in one block at the top of `index.html`. The GO button is the bright amber (`#f0a92c`) with navy text, which the user chose over a darker amber. Message text is navy on the pale card.

**Ramps are now chutes** (chosen by the user from four options). The ramp arrow suggested diagonal movement, but the treat really goes straight across. A chute is a bendy pipe: the treat goes in the top and out the side, then falls. The rules are unchanged; only the picture, the names (`chuteR`/`chuteL`, "chute →"/"chute ←") and the wording changed.

**Level 2 is in: "Round the curtain"** (layout B, chosen by the user from three sketches). A tall wall and a covered bowl: the treat goes left under the wall, then springs up. Player 1 has 3× chute ← and 1× chute →; Player 2 has the spring. There are 9 ways to solve it, all needing the spring. Level buttons "1" and "2" sit above the board (also chosen by the user). Switching level clears the placed parts.

**Candidate next steps (you pick one; each is a 20–30 min session):**
1. **Celebration screen.** When the treat reaches the bowl, show a papercraft overlay (bowl, confetti, "Yum!") with a "Play again" button. This finishes v0. Before building it, I'll check the wording and look with you.
2. **Level 3: "Either way round".** The user saw this layout as option C for level 2. Grid: `".....D..","........","....##..","....#B#.","........","........"`. Trays: Player 1 has 2× chute ← and 2× chute →, Player 2 has 1× spring. There are 12 ways to solve it, and every one uses all three part types. Solution: chute ← at (5,1) and (4,1), chute → at (3,5) and (4,5), spring at (5,5).
3. **Setup screen (start of v1).** 1–4 players, with names and companions saved only in `localStorage`. The trays would use those names.
4. **Remember progress.** Save the current level (and which levels have been solved) in `localStorage`, and mark solved levels on the level buttons.

**Level design tip:** to sketch levels, count every way of solving a layout with a path-guided search. It adds parts only on cells the treat visits, in visit order, so it takes milliseconds rather than minutes. Each part on the path is either kept or swapped out. Check that every solution uses every player's tray.

## Simulation rules for v0
- The treat has a position and a heading (down, left, right or up). On each tick it moves one cell.
- Empty cell: heading becomes down (gravity). The exception is just after a spring, when the treat keeps going up for 2 cells.
- Chute →: heading becomes right. Chute ←: heading becomes left.
- Spring: heading becomes up for 2 cells, then the treat falls again.
- A wall or the board edge in its path: the treat stops ("so close!").
- Bowl: win.
- Safety cap of 200 ticks, which ends in "it's going round in circles!"
- Levels are stored as data: `{ name, grid: [...strings], trays: { p1: {chuteR:2, chuteL:1}, p2: {spring:1} }, solution: [{x, y, part}] }`. Parts can only go on empty `.` cells.
- Design note: the treat only moves sideways on chutes (one cell per chute) and only rises on a spring, so design levels around short hops.
