# NEXT

**Where we stopped:** v0 is playable with three levels, apart from the celebration screen.
- **Parts:** chute → and chute ← (a bendy pipe: in the top, out the side) and the spring. They're drawn as shapes with arrows, so the colour is never the only clue. The ↘ ramp was replaced because its arrow suggested diagonal movement (chosen by the user).
- **New rule (chosen by the user): parts only work when the treat drops onto them from above.** If the treat moves into a chute or spring sideways or from below, it bumps into it and stops next to it, with the message "Bonk! It bumped into the side of the chute →." (proposed wording; the user didn't object). So chutes are laid out as staircases. The spring is only useful for bouncing up into a covered bowl, and the treat must arrive above it sideways from a chute.
- **Trays:** Player 1 (pink, chutes) and Player 2 (blue, spring). Tap a part, then an empty space; tap a placed part to take it back. Tapping the selected tray part again deselects it.
- **Levels** (all chosen by the user from sketches; buttons 1–3 above the board, and switching clears the parts):
  1. "Step down": 2× chute → and the spring. 1 solution.
  2. "Down the stairs": 3× chute ← and the spring. 2 solutions.
  3. "Zig-zag": chute → first, then 2× chute ← back under a roof, then the spring. 1 solution.
- **Layout:** colour scheme E "Night sky", with a bright amber GO with navy text. On laptops and TVs, GO and the trays sit beside the board.
- A win currently only shows the message "🎉 Yum! The treat reached the bowl!".

Headless check, which should print `[]`:
```
node -e 'const h=require("fs").readFileSync("index.html","utf8");const m={exports:{}};new Function("module",h.match(/<script id="sim">([\s\S]*?)<\/script>/)[1])(m);console.log(m.exports.checkLevels())'
```
`checkLevels()` confirms that each level's stored solution fits its trays and reaches the bowl, that the empty board doesn't win, and (using `findSolutions()`) that **every** possible solution needs every player's tray. `findSolutions(level)` lists every distinct way to solve a level, which is handy for sketching new ones.

**Candidate next steps (you pick one; each is a 20–30 min session):**
1. **Celebration screen.** When the treat reaches the bowl, show a papercraft overlay (bowl, confetti, "Yum!") with "Play again" and "Next level" buttons. This finishes v0. Before building it, I'll check the wording and look with you.
2. **Setup screen (start of v1).** 1–4 players, with names and companions saved only in `localStorage`. The trays would use those names.
3. **Remember progress.** Save the current level (and which levels are solved) in `localStorage`, and mark solved levels on the level buttons.
4. **Show the rule.** A small first-time tip, or a ghost animation, showing that parts only work when the treat drops onto them from above. Players may not guess that rule.

## Simulation rules
- The treat has a position and a heading (down, left, right or up). On each tick it moves one cell.
- Empty cell: heading becomes down (gravity). The exception is just after a spring, when the treat keeps going up for 2 cells.
- Chute →: heading becomes right. Chute ←: heading becomes left.
- Spring: heading becomes up for 2 cells, then the treat falls again (straight back onto the spring, if nothing else happens).
- Parts only work when entered from above. Moving into a part sideways or upwards stops the treat in its current cell (`bumped` in the result).
- A wall or the board edge in its path: the treat stops ("so close!").
- Bowl (entered from any side): win.
- Safety cap of 200 ticks, which ends in "it's going round in circles!"
- Levels are stored as data: `{ name, grid: [...strings], trays: { p1: {chuteR:2, chuteL:1}, p2: {spring:1} }, solution: [{x, y, part}] }`. Parts can only go on empty `.` cells.
- Design note: the treat moves one column per chute and must drop one row between chutes. To force the spring, put the bowl under a roof, two rows above the spring, with walls so a chute can't feed it from the side.
