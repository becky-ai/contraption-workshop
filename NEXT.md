# NEXT

**Where we stopped:** v0 is complete: three levels, two trays and a celebration.
- **Parts:** chute → and chute ← (a bendy pipe: in the top, out the side) and the spring. They're drawn as shapes with arrows, so the colour is never the only clue. The ↘ ramp was replaced because its arrow suggested diagonal movement (chosen by the user).
- **New rule (chosen by the user): parts only work when the treat drops onto them from above.** If the treat moves into a chute or spring sideways or from below, it bumps into it and stops next to it, with the message "Bonk! It bumped into the side of the chute →." (proposed wording; the user didn't object). So chutes are laid out as staircases. The spring is only useful for bouncing up into a covered bowl, and the treat must arrive above it sideways from a chute.
- **Trays:** Player 1 (pink, chutes) and Player 2 (blue, spring). Tap a part, then an empty space; tap a placed part to take it back. Tapping the selected tray part again deselects it.
- **Levels** (all chosen by the user from sketches; buttons 1–3 above the board, and switching clears the parts):
  1. "Step down": 2× chute → and the spring. 1 solution.
  2. "Down the stairs": 3× chute ← and the spring. 2 solutions.
  3. "Zig-zag": chute → first, then 2× chute ← back under a roof, then the spring. 1 solution.
- **Layout:** colour scheme E "Night sky", with a bright amber GO with navy text. On laptops and TVs, GO and the trays sit beside the board.
- **Celebration (style B, chosen by the user):** on a win, an amber banner ("🎉 You did it! 🎉 / The treat landed in the bowl") sweeps across the top of the board and paper confetti falls. The board stays visible to admire, and taps on it are ignored. GO/Reset swap for "Play again" (clears the parts; user's choice) and "Next level ▶", which on the last level reads "Back to level 1" (user's choice). These buttons sit beside or under the board rather than over it, so the bottom row stays visible. With reduced motion, the confetti is still and the banner doesn't sweep.

- **Setup screen (start of v1; choices and wording approved by the user):** shown at first launch, then reopened with the "👥 Players" button by the title. The count shows 1–4, but only 2 can be picked for now ("Games for 1, 3 or 4 players are coming soon."). Each player card has a name box and an emoji companion (🐹 guinea pig, 🦄 unicorn, 🤖 robot, 🦊 fox, 🐶 puppy, 🐱 cat), to be swapped for papercraft art in v2. "Let's build! ▶" saves to `localStorage` key `contraption-workshop.players`. Tray headings show companion + name (e.g. "🐹 Ana"); a blank name stays "Player 1/2". Typed names are only ever set as text, never as HTML.
  Player 1 starts with the guinea pig and Player 2 with the unicorn, and two players may share a companion. 🐹 (really a hamster) stands in for the guinea pig until the papercraft art.

Headless check, which should print `[]`:
```
node -e 'const h=require("fs").readFileSync("index.html","utf8");const m={exports:{}};new Function("module",h.match(/<script id="sim">([\s\S]*?)<\/script>/)[1])(m);console.log(m.exports.checkLevels())'
```
`checkLevels()` confirms that each level's stored solution fits its trays and reaches the bowl, that the empty board doesn't win, and (using `findSolutions()`) that **every** possible solution needs every player's tray. `findSolutions(level)` lists every distinct way to solve a level, which is handy for sketching new ones.

## Letting the youngest decide (in progress: decisions so far)
**Problem:** older players tend to tell younger ones what to do. The fix is to give the younger player a choice that really steers the game, so there's nothing to dictate.
- **Chosen by the user:** a "⭐ Goes first" toggle on the setup screen (one player only, Player 1 by default, no ages asked). That player chooses first. Their choice is then **locked until GO**, and on a miss they choose first again.
- **Design finding:** under the from-above rule with one spring and a covered bowl, the youngest player's chutes can't have 3 or more good places on an 8×6 board. A search of thousands of random levels with `findSolutions()` found at most 4 solutions per level, and never 3 different first-player chute layouts. The spring must sit 2 below the bowl, which fixes the staircase.
- **Chosen by the user:** a new optional play mode, **"Youngest picks the bowl"**. Each level offers 3 dotted bowl spots, and the ⭐ player taps where their companion waits. Everyone else then builds the route to it. The normal mode stays as it is.
- **Still to decide (check in first):** how the mode is switched on (setup screen? ⚙️ Grown-ups? per level?), what the dotted bowl spots look like, the button wording, whether the ⭐ player also gets parts in this mode, and the level layouts (sketch 3-spot levels where every spot is solvable and every spot needs every tray; `findSolutions()` can check each spot).

**Candidate next steps (you pick one; each is a 20–30 min session):**
1. **"Pick the bowl" mock-ups.** Show 2–3 options for turning the mode on and for the bowl-spot look, plus sketched 3-spot levels with each spot checked by `findSolutions()`. No game changes until you choose.
2. **⭐ Goes first on setup.** Add the toggle to the player cards and save it with the players (wording and look shown first).
3. **Use names in messages.** Put the players' names and companions into the celebration banner and the "stopped" messages (e.g. "🐹 Ana and 🦄 Sam did it!").
4. **Remember progress.** Save the current level (and which levels are solved) in `localStorage`, and mark solved levels on the level buttons.
5. **Show the rule.** A small first-time tip, or a ghost animation, showing that parts only work when the treat drops onto them from above.
6. **Friendlier "stopped" messages.** Say where the treat stopped and give a gentle nudge (the first of the hint stages in PLAN.md).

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
