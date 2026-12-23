# Munchamajig – plan

A papercraft puzzle game for the whole family. Each level has a dropper that releases a treat, and a bowl where the players' companions are waiting. The team builds a contraption out of chutes, springs, fans and trampolines, then presses **GO** and watches the treat roll, bounce and fly. The game is collaborative, so there's no score between players and no way to lose.

## The series (chosen by the user)
Munchamajig is a family series of **co-operative, no-score, no-fail** games that each use a different skill, set in one **little treat factory**. `index.html` is the factory itself, with its front wall cut away: each room is a game, with Players and Grown-ups buttons below. Each game is its own self-contained HTML file with no build step. Players, companions, themes and settings are shared through the same prefixed `localStorage` keys, so names are entered once. Links between files are relative (`munchamajig.html`) so it works on GitHub Pages under `/munchamajig/`.

| Game | File | Skill | State |
|---|---|---|---|
| The Delivery Route (was Munchamajig Deliveries; contraptions) | `munchamajig.html` | Logic and planning | Built; since stage H3 the board is a felt town (houses, trees and ponds for walls) |
| Sprinkle Studio (was Design Studio) | `studio.html` | Creativity | Built in stages S0–S4 (NEXT.md); pantry treats and bowls show in Munchamajig; plain bakes from The Mixing Room wait under "Needs decorating" |
| Pattern weaver, Band in a box, Seek & find | - | Pattern logic, music and rhythm, careful looking | Ideas only (not chosen yet) |
| The Order Room (was The Riddle Café) | `cafe.html` | Deduction (logic clues) | Built in stage S7 as a café (step 3, now Pick); **since stage H2 an order room**: companions order at a hatch, face-down slips are pegged on a line, treats are picked from shelves (a blind covers them for grown-up orders) and ride a belt to The Parcel Room, leaving a gap. The café words below (serve, customers, display case) live on in the code. Chosen by the user: **each player serves their own companion**, in turns from the ⭐ player; the **display case** holds 6 treats, the family's decorated pantry treats first, **topped up with the café's own**; **serving doesn't use a treat up**; each served order leaves an **order ticket** that the next Delivery Route level or relay uses (that treat, rolled into that companion's bowl, "Delivered to the fox!"). Kid orders have one picture clue that only one treat fits; grown-up orders have 2–3 clues (some with "not") about shape, colour, pattern and stickers. No fail: wrong picks get a gentle reason, and help fades out treats after a few tries. **Since play-test feedback (Stage F): a memory queue** of 3+ customers (any of the six companions) order, sit down, and are served in the order they came in; kid orders have 2 clues; The Delivery Route delivers in that order. |
| The Parcel Room | `parcels.html` | Spatial thinking | Built in stage G4 (step 4, Pack). Parcels fall straight down into a box, so the packing order matters. Rules: nothing on top of eggs, heavy on the bottom, hot and cold can't touch, "this way up" can't be turned (kids: eggs and heavy only, no turning). Everyone packs **a box each** at their own level, then **the van is loaded**. Waiting orders are packed first, and The Delivery Route works the same if packing is skipped. No timer, no fail |
| The Mixing Room (was Whisk & Co. Bakery) | `bakery.html` | Number sense and planning | Built in stages S5–S6 and B1–B2 as recipe cards; **since stage G1 the Mixing Machine replaces them** (chosen by the user). Each order is a puzzle: line up machines (double, triple, halve, add, take away), press GO and get exactly the scoops ordered, then **put the dough in the tin, loaf tin, cases or tray and bake it** (turn the dial, watch it rise, take it out when golden). Played as a relay at each player's level. Every bake comes out as a **plain treat** that goes into the Family Pantry to be decorated in the Sprinkle Studio. Stirring, kneading, rising, bread and pancakes went with the recipe cards. No companions, no timer, no fail |

**Names (chosen by the user; stage H1):** **Munchamajig** is the whole factory, "The little treat factory". Its rooms are **The Mixing Room** (1 Mix, `bakery.html`), **Sprinkle Studio** (2 Decorate, `studio.html`), **The Order Room** (3 Pick, `cafe.html`) and **The Parcel Room** (4 Pack, `parcels.html`), then **The Delivery Route** through the town below (5 Deliver, `munchamajig.html`). New games join as new rooms. File names and `localStorage` keys are unchanged. Before the factory it was a street of shops: Whisk & Co. Bakery, The Riddle Café and Munchamajig Deliveries, names that older notes still use.

**The story through the games (chosen by the user):** Mix → Decorate → Pick → Pack → Deliver. The family mixes and bakes plain treats in **The Mixing Room** (not for anyone in particular), decorates them in the **Sprinkle Studio**, picks the right treat for each companion's order in **The Order Room**, and packs it in **The Parcel Room**. **The Delivery Route** then rolls it down through the town into that companion's bowl. Every room still works on its own.

**Where the treats are at each step (story check):** a plain bake goes from The Mixing Room to the Sprinkle Studio's shelves; once decorated it's ready for The Order Room; companions order there, then wait **at home by their bowls**; The Parcel Room boxes each order; The Delivery Route rolls it into the bowl. There is **no "Family Pantry" on screen**: the saved list is still called that in the code, the `localStorage` key and older notes. The Mixing Room makes **mixes**, not orders: only The Order Room takes orders. Paper notes on the factory show what's baking, the orders to pack and the orders to deliver.

**Sprinkle Studio** (for everyone, not only the youngest): free design of **treats** (what rolls down the chutes) and **bowls** (where the companions wait). Pick a shape, colours, a pattern and stickers; no goals, requests or levels. A "More tools" drawer adds mirror symmetry, two-colour patterns, sticker size and rotation and layers for older players. Designs are small JSON (drawn with SVG or canvas) and go onto the studio's shared shelves (the "Family Pantry" in the code), where anyone can copy a design and "add their touch". In The Delivery Route each player can then pick a pantry treat and bowl (visual only: the simulation and its checks don't change).

**Themes for the whole factory ("looks" in the code; chosen by the user):** the **Theme** button on the home screen changes every room at once, and stays on until it's changed. **Everyday** is the factory as described here. **Santa's workshop** is the first theme: The Gingerbread Kitchen (Mix), Tinsel Studio (Decorate), The Letter Room (Pick), The Wrapping Room (Wrap) and The Sleigh Run (Deliver), with Santa and elves, dressed-up companions, Christmas treats and a snowy town. **Moon Base Munch** is the second, a factory on the moon: The Moon Rock Kitchen (Mix), Stardust Studio (Decorate), Mission Control (Pick), The Cargo Bay (Pack) and The Crater Run (Deliver), with friendly aliens and companions dressed up as aliens. A theme changes the look, names and treats only: puzzles, rules and saves stay the same. While one is on, every board is the snowy town or the moon, and players' own board themes come back afterwards. More themes will follow; "How to add a theme" is in NEXT.md.

## Players (entered at first launch, never in the code)
| Player | Age | Gets (relay, 2–5 players) | Flavour |
|---|---|---|---|
| Youngest (6) | 6 | Kid sections (2–4 parts) | Loves unicorns and sparkle |
| Middle (9) | 9 | Kid sections (the same difficulty: the youngest is good at puzzles) | Animals, dance and gymnastics; no unicorns; guinea pigs |
| Grown-up 1 | adult | Grown-up sections: 5+ parts, tricky parts together, decoy parts | Crafts, family films |
| Grown-up 2 | adult | Grown-up sections | Original space and building-brick flavour, but nothing from Star Wars or Lego themselves |

Each player is marked Kid or Grown-up on the setup screen (Players 1–2 start as Kid, 3–5 as Grown-up), so a parent and one child can play as 2 players. Big kid is a level in between, used by The Mixing Room and The Delivery Route; the other rooms give big kids the kid level.

Names and companions are typed or chosen on a setup screen and saved only in `localStorage`. The repo and live site contain no family names.

## Core rules
- **Relay, taking turns (2–5 players; chosen by the user, replacing the shared board with separate trays).** Separate trays on one puzzle meant each player had to solve the whole puzzle before placing their first part. Now each player builds **their own 8×6 section** of one long contraption, one section on screen at a time. The treat drops out of a hole at the bottom of one section into the top of the next, and only reaches the bowl if every section works, so it's still team play. You can **Test** your own section as often as you like, then tap **Done ▶** to pass on. When every section is built, **the whole relay runs**, section by section. The ⭐ player goes first. Nobody gets a section they've just watched someone else solve.
- **GO is free and unlimited.** If the treat stops, the companion says something friendly ("Ooh, so close! It stopped by the fan").
- **No losing.** Hints come in stages: a nudge, then a highlighted cell, then a ghost part. **Skip** is always available, and a skipped level stays open to come back to.
- **Difficulty is per player, not per team.** Kids get kid sections; grown-ups get genuinely harder ones (more parts and longer routes, decoy parts, tricky parts together). Each player's section is doable on their own.
- **Single-player:** you get every part of the level in one tray. Your companion still talks you through misses and hints (chosen by the user in stage 4, instead of the companion owning a second tray).
- **2–5 players:** the relay (above). The old 3–4 player split (chutes / springs / grown-ups' shared tray) is gone.
- **Simulation is a deterministic grid, not a physics engine.** It's fair, replayable and easy to test. The treat moves one cell per tick, and each part changes its direction by a fixed rule.
- **Sound is off by default.** Turn it on in ⚙️ Grown-ups.
- **Tech:** one HTML file per game (`munchamajig.html`; `index.html` is the factory home screen) (the same approach as the spellings game) with no build step, no network calls and no tracking. Progress is saved in `localStorage`. Hosted on GitHub Pages.

## Milestones
**v0 – playable prototype (1–2 sessions)**
- One level on an 8×6 grid, with a dropper, a bowl and a few fixed walls
- Three part types: chute → and chute ← (the treat goes in the top and out the side) and spring
- Two toolboxes: Player 1 (chutes) and Player 2 (spring)
- Tap a part in the tray, then tap a cell to place it. Tap a placed part to remove it.
- GO animates the treat, Reset puts it back, and reaching the bowl shows a celebration screen
- A headless check that the level's known solution reaches the bowl

**v1 – family-tailored**
- Setup screen: 1–5 players, names, and a companion each (guinea pig, unicorn, robot, fox, puppy…)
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
- Board themes (chosen by the user): each player picks a felt theme on setup (Town, which was Workshop until stage H3, Rainbow, Mystical, Space, Robotic, Ocean, Jungle, Sweets); relay sections show their builder's theme, with themed walls

**v4 – real machines (chosen by the user; stages M1–M3 in NEXT.md, all done)**
- Parts redrawn as small papercraft machines with depth that physically handle the treat: it goes into the chute and out of its side, the spring squashes under it and fires it, and so on
- Direction shown by each machine's shape plus a small arrow tab; short wind-up holds on springs, trampolines and the key
- Visual only: the simulation and its checks don't change, and Calmer motion switches it all off

**Later ideas**
- A level editor so the girls can design puzzles for each other and for you, with a share code so others can play them (done in stage 7: "Make a puzzle" in the workshop, with Check, an Easy / Medium / Tricky rating, a handover, and share codes and links)
- Weekly "family challenge" levels

## Making the other shops as good as Deliveries (chosen by the user)
(Written before the factory, with the older names.) Munchamajig Deliveries is the strongest game, above all for grown-ups: you make a plan, press GO, watch it go wrong and fix it. The Bakery and Café mostly check one right answer, so harder cards are more work rather than more thinking. In this order:

1. **The Mixing Machine (Bakery). Done in stage G1.** It replaces the recipe cards: see the Bakery in the table above and "The Mixing Machine" in NEXT.md. Players can also make their own mixes and share them by code or link.
2. **Café quick fix. Done in stage G2.** The case is covered while a grown-up's customer orders, there are 9–12 treats when grown-ups play, and their clues compare with earlier customers ("the same shape as the fox's"). Kids' orders are unchanged.
3. **The Parcel Room. Done in stage G4.** A new shop: pack odd-shaped falling parcels into a box by the rules (see the table above).

Ideas not chosen: The Seating Plan (Café), cookie cutter squeeze (Bakery), fold and snip or copy the cake (Studio), two treats at once in Deliveries, The Lantern Shop, The Two-Key Locksmith, The Night Post, The Music Box.
