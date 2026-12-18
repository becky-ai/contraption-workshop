# NEXT

**Where we stopped:** planning is done (see PLAN.md). No code yet.

**Next small step (one 20–30 min session):**
Create `index.html` with an 8×6 grid board, a dropper (top left), a bowl (bottom right) and the GO button. Code the treat's tick-by-tick movement (it falls straight down) and animate it. The step is done when pressing GO makes the treat fall and stop with a friendly "it stopped!" message.

**Step after that:** add ramp ↘, ramp ↙ and the spring, two trays, and tap-to-place. Then make level 1 solvable and add the celebration screen.

## Simulation rules for v0
- The treat has a position and a heading (down, left, right or up). On each tick it moves one cell.
- Empty cell: heading becomes down (gravity). The exception is just after a spring, when the treat keeps going up for 2 cells.
- Ramp ↘: heading becomes right. Ramp ↙: heading becomes left.
- Spring: heading becomes up for 2 cells, then the treat falls again.
- A wall or the board edge in its path: the treat stops ("so close!").
- Bowl: win.
- Safety cap of 200 ticks, which ends in "it's going round in circles!"
- Levels are stored as data, e.g. `{ grid: [...strings], trays: { p1: {rampR:2, rampL:1}, p2: {spring:1} }, solution: [...] }`
