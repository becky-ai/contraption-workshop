# Contraption Workshop – plan

A papercraft puzzle game for the whole family. Each level has a dropper that releases a treat, and a bowl where the players' companions are waiting. The team builds a contraption out of chutes, springs, fans and trampolines, then presses **GO** and watches the treat roll, bounce and fly. The game is collaborative, so there's no score between players and no way to lose.

## Players (entered at first launch, never in the code)
| Player | Age | Gets | Flavour |
|---|---|---|---|
| Youngest (6) | 6 | Big, simple parts (chutes, cushions) with dotted "a part could go here" outlines | Loves unicorns and sparkle |
| Middle (9) | 9 | Medium parts (springs, trampolines, conveyors) | Animals, dance and gymnastics; no unicorns; guinea pigs |
| Grown-up 1 | adult | Timing parts (switches), in a tray shared with Grown-up 2 | Crafts, family films |
| Grown-up 2 | adult | Fiddly physics parts (fans; later maybe angled bouncers, portals), in the shared tray | Original space and building-brick flavour, but nothing from Star Wars or Lego themselves |

Names and companions are typed or chosen on a setup screen and saved only in `localStorage`. The repo and live site contain no family names.

## Core rules
- **Shared board, separate toolboxes.** Each player has a tray of parts in their colour, and every level needs at least one part from each active player. On a shared screen everyone taps their own tray at the same time. In pass-and-play, the tray swaps when you tap "Next person", but anyone can press GO at any time.
- **GO is free and unlimited.** If the treat stops, the companion says something friendly ("Ooh, so close! It stopped by the fan").
- **No losing.** Hints come in stages: a nudge, then a highlighted cell, then a ghost part. **Skip** is always available, and a skipped level stays open to come back to.
- **Difficulty is per player, not per team.** Each person's tray and hints scale to them, so the youngest player's job is always doable on their own.
- **Single-player:** you get every part of the level in one tray. Your companion still talks you through misses and hints (chosen by the user in stage 4, instead of the companion owning a second tray).
- **3 or 4 players:** the youngest gets the chutes, the middle player springs, trampolines and belts, and the grown-ups share one tray of switches and fans. A tray that would be empty on a level gets a chute or two (chosen by the user in stage 4).
- **Simulation is a deterministic grid, not a physics engine.** It's fair, replayable and easy to test. The treat moves one cell per tick, and each part changes its direction by a fixed rule.
- **Sound is off by default.** Turn it on in ⚙️ Grown-ups.
- **Tech:** one `index.html` file (the same approach as the spellings game) with no build step, no network calls and no tracking. Progress is saved in `localStorage`. Hosted on GitHub Pages.

## Milestones
**v0 – playable prototype (1–2 sessions)**
- One level on an 8×6 grid, with a dropper, a bowl and a few fixed walls
- Three part types: chute → and chute ← (the treat goes in the top and out the side) and spring
- Two toolboxes: Player 1 (chutes) and Player 2 (spring)
- Tap a part in the tray, then tap a cell to place it. Tap a placed part to remove it.
- GO animates the treat, Reset puts it back, and reaching the bowl shows a celebration screen
- A headless check that the level's known solution reaches the bowl

**v1 – family-tailored**
- Setup screen: 1–4 players, names, and a companion each (guinea pig, unicorn, robot, fox, puppy…)
- Per-player trays and difficulty (see the Players table above), plus dotted outlines for the youngest player
- 8–10 levels across easy, medium and tricky, and more parts (trampoline, fan, conveyor, door/switch)
- Hint stages, Skip, and progress saved in `localStorage`
- Single-player mode (one tray with every part)

**v2 – polish and hosting**
- Full papercraft look (done in stage 5): a felt board with stitched, ragged edges, torn-paper trays, sticker parts, felt companions, and a wobble when parts are placed
- Optional sound, level-select map, and a "free build" sandbox (good for creativity, with no goal)
- GitHub Pages, and Add to Home Screen notes for the iPad and phones
- Casting tips for the TV: big targets and readable text from across the room
- Accessibility pass: large tap targets, readable fonts, no colour-only clues, reduced-motion option

**Later ideas**
- A level editor so the girls can design puzzles for each other and for you, with a share code so others can play them
- Weekly "family challenge" levels
