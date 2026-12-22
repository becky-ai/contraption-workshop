# Munchamajig – plan

A papercraft puzzle game for the whole family. Each level has a dropper that releases a treat, and a bowl where the players' companions are waiting. The team builds a contraption out of chutes, springs, fans and trampolines, then presses **GO** and watches the treat roll, bounce and fly. The game is collaborative, so there's no score between players and no way to lose.

## The series (chosen by the user)
Munchamajig is one game in a family series of **co-operative, no-score, no-fail** games that each use a different skill. `index.html` becomes a small **hub**, now called **Munchamajig** ("A street of papercraft games"; see "Names" below) (a felt games shelf, 👥 Players and ⚙️ Grown-ups); each game is its own self-contained HTML file with no build step. Players, companions, themes and settings are shared through the same prefixed `localStorage` keys, so names are entered once. Links between files are relative (`munchamajig.html`) so it works on GitHub Pages under `/munchamajig/`.

| Game | File | Skill | State |
|---|---|---|---|
| Munchamajig Deliveries (contraptions) | `munchamajig.html` | Logic and planning | Built (hub in `index.html`: stage S0 done) |
| Sprinkle Studio (was Design Studio) | `studio.html` | Creativity | Built in stages S0–S4 (NEXT.md); pantry treats and bowls show in Munchamajig; plain bakes from the Bakery wait under "Needs decorating" |
| Pattern weaver, Band in a box, Seek & find | - | Pattern logic, music and rhythm, careful looking | Ideas only (not chosen yet) |
| The Riddle Café (was Companion Café) | `cafe.html` | Deduction (logic clues) | Built in stage S7 (step 3, Serve). Chosen by the user: **each player serves their own companion**, in turns from the ⭐ player; the **display case** holds 6 treats, the family's decorated pantry treats first, **topped up with the café's own**; **serving doesn't use a treat up**; each served order leaves an **order ticket** that the next Munchamajig Deliveries level or relay uses (that treat, rolled into that companion's bowl, "Delivered to the fox!"). Kid orders have one picture clue that only one treat fits; grown-up orders have 2–3 clues (some with "not") about shape, colour, pattern and stickers. No fail: wrong picks get a gentle reason, and help fades out treats after a few tries. **Since play-test feedback (Stage F): a memory queue** of 3+ customers (any of the six companions) order, sit down, and are served in the order they came in; kid orders have 2 clues; Deliveries delivers in that order. |
| Whisk & Co. Bakery (was Family Bakery, Companion Bakery) | `bakery.html` | Number sense (gentle maths) | Built in stage S5. Menu chosen by the user: **Recipe cards** only (fill the mixing bowl to match the card), played as a **relay** of orders at each player's level. Kid cards add up, follow simple rules ("double the eggs", "2 more than the eggs") and fix bowls a helper started, up to 20. Grown-up cards have long jumbled chains of rules or awkward scaling (×1.5, ×⅔). **Baking by hand (Stage B1, chosen by the user):** after the bowl, each card is stirred (swirl round the bowl), shaped (cake tin, cookie cutter or cupcake cases, by kind of bake) and baked (turn the oven dial, watch it rise, take it out when golden), with a little number in each step; Bread and Pancakes come in Stage B2. Every bake comes out as a **plain treat** (shape from the card, colour from the fruit) that goes into the Family Pantry to be decorated in the Design Studio. The companions were the customers at first; now (chosen by the user) the Bakery has no companions, and a display shelf shows the plain bakes waiting to be decorated. No timer, no fail: Bake can be pressed any time, hints come in stages and any order can be skipped |

**Names (chosen by the user):** the series and hub are **Munchamajig**, "A street of papercraft games": each game is a shop on the street that the treats travel along. **Whisk & Co. Bakery** (bake), **Sprinkle Studio** (decorate), **The Riddle Café** (serve) and **Munchamajig Deliveries** (deliver; its felt title badge still says "Munchamajig"). New games join as new shops. File names and `localStorage` keys are unchanged. Older notes, including the story line below, still use the old names.

**The story through the games (chosen by the user):** Bake → Decorate → Serve → Deliver. The family bakes plain treats in the **Family Bakery** (not for anyone in particular), decorates them in the **Design Studio**, serves them to companions with picky orders in the **Companion Café**, and **Munchamajig** delivers each order by rolling it into that companion's bowl. Every game still works on its own.

**Sprinkle Studio** (for everyone, not only the youngest): free design of **treats** (what rolls down the chutes) and **bowls** (where the companions wait). Pick a shape, colours, a pattern and stickers; no goals, requests or levels. A "More tools" drawer adds mirror symmetry, two-colour patterns, sticker size and rotation and layers for older players. Designs are small JSON (drawn with SVG or canvas) and go into a shared **Family Pantry**, where anyone can copy a design and "add their touch". In Munchamajig each player can then pick a pantry treat and bowl (visual only: the simulation and its checks don't change).

## Players (entered at first launch, never in the code)
| Player | Age | Gets (relay, 2–4 players) | Flavour |
|---|---|---|---|
| Youngest (6) | 6 | Kid sections (2–4 parts) | Loves unicorns and sparkle |
| Middle (9) | 9 | Kid sections (the same difficulty: the youngest is good at puzzles) | Animals, dance and gymnastics; no unicorns; guinea pigs |
| Grown-up 1 | adult | Grown-up sections: 5+ parts, tricky parts together, decoy parts | Crafts, family films |
| Grown-up 2 | adult | Grown-up sections | Original space and building-brick flavour, but nothing from Star Wars or Lego themselves |

Each player is marked Kid or Grown-up on the setup screen (Players 1–2 start as Kid, 3–4 as Grown-up), so a parent and one child can play as 2 players.

Names and companions are typed or chosen on a setup screen and saved only in `localStorage`. The repo and live site contain no family names.

## Core rules
- **Relay, taking turns (2–4 players; chosen by the user, replacing the shared board with separate trays).** Separate trays on one puzzle meant each player had to solve the whole puzzle before placing their first part. Now each player builds **their own 8×6 section** of one long contraption, one section on screen at a time. The treat drops out of a hole at the bottom of one section into the top of the next, and only reaches the bowl if every section works, so it's still team play. You can **Test** your own section as often as you like, then tap **Done ▶** to pass on. When every section is built, **the whole relay runs**, section by section. The ⭐ player goes first. Nobody gets a section they've just watched someone else solve.
- **GO is free and unlimited.** If the treat stops, the companion says something friendly ("Ooh, so close! It stopped by the fan").
- **No losing.** Hints come in stages: a nudge, then a highlighted cell, then a ghost part. **Skip** is always available, and a skipped level stays open to come back to.
- **Difficulty is per player, not per team.** Kids get kid sections; grown-ups get genuinely harder ones (more parts and longer routes, decoy parts, tricky parts together). Each player's section is doable on their own.
- **Single-player:** you get every part of the level in one tray. Your companion still talks you through misses and hints (chosen by the user in stage 4, instead of the companion owning a second tray).
- **2–4 players:** the relay (above). The old 3–4 player split (chutes / springs / grown-ups' shared tray) is gone.
- **Simulation is a deterministic grid, not a physics engine.** It's fair, replayable and easy to test. The treat moves one cell per tick, and each part changes its direction by a fixed rule.
- **Sound is off by default.** Turn it on in ⚙️ Grown-ups.
- **Tech:** one HTML file per game (`munchamajig.html`; `index.html` is the hub) (the same approach as the spellings game) with no build step, no network calls and no tracking. Progress is saved in `localStorage`. Hosted on GitHub Pages.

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
- Optional sound and a level-select map (done in stages 2 and 6), and a "free build" sandbox (good for creativity, with no goal; done in stage 7 as the workshop)
- GitHub Pages, and Add to Home Screen notes for the iPad and phones (done in stage 6; Pages is switched on in the repo settings)
- Casting tips for the TV: big targets and readable text from across the room (done in stage 6)
- Accessibility pass: large tap targets, readable fonts, no colour-only clues, reduced-motion option (done in stage 6)

**v3 – lively look (chosen by the user; stages V1–V4 in NEXT.md, all done)**
- A lively treat (rolls, curves through chutes, arcs off springs, a faint trail) and a bigger but gentle celebration
- Parts that react as the treat passes, companions that blink, watch the treat and cheer, and a craft-table scene around the board
- Visual only: the simulation and its checks don't change, and Calmer motion switches it all off
- Board themes (chosen by the user): each player picks a felt theme on setup (Workshop, Rainbow, Mystical, Space, Robotic, Ocean, Jungle, Sweets); relay sections show their builder's theme, with themed walls

**v4 – real machines (chosen by the user; stages M1–M3 in NEXT.md, all done)**
- Parts redrawn as small papercraft machines with depth that physically handle the treat: it goes into the chute and out of its side, the spring squashes under it and fires it, and so on
- Direction shown by each machine's shape plus a small arrow tab; short wind-up holds on springs, trampolines and the key
- Visual only: the simulation and its checks don't change, and Calmer motion switches it all off

**Later ideas**
- A level editor so the girls can design puzzles for each other and for you, with a share code so others can play them (done in stage 7: "Make a puzzle" in the workshop, with Check, an Easy / Medium / Tricky rating, a handover, and share codes and links)
- Weekly "family challenge" levels

## Making the other shops as good as Deliveries (chosen by the user)
Munchamajig Deliveries is the strongest game, above all for grown-ups: you make a plan, press GO, watch it go wrong and fix it. The Bakery and Café mostly check one right answer, so harder cards are more work rather than more thinking. In this order:

1. **The Mixing Machine (Bakery, first).** Line up machines (double, triple, halve, add, take away) that change how many scoops of dough there are, press GO and get each order exactly right. Kids get 2–3 machines; grown-ups get decoys, a bolted-down machine, two doughs through one line, and a splitter with two orders. Halving an odd number, or going over the line's limit, stops the line with a friendly message; nothing fails. Recipe cards stay. A playable mock-up with 1 kid and 3 grown-up puzzles is in `mixing-mockup.html` (not linked from the street).
2. **Café quick fix (later).** Today all 6 treats are on show while customers order, so the riddle can be solved on the spot. For grown-ups: cover the display case during ordering, show 9–12 treats, and add comparing clues ("the same shape as the fox's").
3. **The Parcel Room (later, a new shop).** Pack odd-shaped parcels into a box, with rules such as "nothing on top of the eggs". A spatial puzzle: no score, no timer, no fail. Needs a mock-up and a check-in on its rules first.

Ideas not chosen: The Seating Plan (Café), cookie cutter squeeze (Bakery), fold and snip or copy the cake (Studio), two treats at once in Deliveries, The Lantern Shop, The Two-Key Locksmith, The Night Post, The Music Box.
