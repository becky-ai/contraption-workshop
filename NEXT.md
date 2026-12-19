# NEXT

**Where we stopped:** stages 1–7 are done, plus the relay stages R1–R3 and visual stages V1–V3. V1 made the treat lively and the win bigger, V2 made the parts react, and V3 brought the companions to life: they blink, the bowl one watches the treat, leans in when it's close, shrugs on a miss, and gobbles the treat then hops and wiggles on a win. The game is live on GitHub Pages at https://becky-ai.github.io/contraption-workshop/. **Next up is stage V4** (the craft-table scene; it needs a check-in first). The user can take V4 before or after stage 8, the weekly family challenge.

## Relay (R1, done; every choice below made by the user)
**Why:** with separate trays on one shared puzzle, each player had to solve the whole puzzle before placing their first part.
- **2–4 players play a relay; 1 player keeps the 15 levels as before.** Each player builds **their own 8×6 section** of one long contraption, in turn, starting with the ⭐ player. A middle section ends at an **exit hole** in the bottom row. The next section starts in the same column, at a hole the treat drops in from, so it only reaches the bowl if every section works. The last player's section has the bowl, with the ⭐ player's companion in it.
- **One section on screen at a time.** **Test ▶** drops the treat into your section, as often as you like. Stop messages and the 3/5/7-miss hints work as before, and the builder's companion speaks. **Done ▶** appears once a test gets through, and goes away if you change a part. When everyone is done, **"Run the whole relay ▶"** runs every section in turn, and the board slides on to the next as the treat drops through. Then the win banner and **New relay ▶**.
- **Kids and grown-ups:** each setup card has a **Kid / Grown-up** choice (Players 1–2 start as Kid, 3–4 as Grown-up). Both kids get the same kid difficulty. **Grown-up sections are harder:** every possible solution needs 5 or more parts, at least 2 tricky part types work together (switch and door, fan, trampoline, belt, spring), and the tray holds decoy parts that aren't needed.
- **No copying:** a relay prefers sections nobody has seen (then the oldest seen). Every section in a relay counts as seen by everyone. Each section can also appear mirrored (→ parts become ← parts).
- **Sections (designs proposed; the user may tweak):**
  - Kid middles: Little slide, Over the bump, Shelf ride, Two steps, Hop the fence, Belt home, Corner drop, and (R3) Zig and zag, Click and drop, Hop and slide, Breezy ride, Long shelf.
  - Kid finals: the 11 non-★ levels (Step down … Make room).
  - Grown-up middles: Locked tunnel, Up and over, Boing and blow, Through the door, Hop back down, and (R2) Hop under the roof, Tight squeeze, Hop into the wind.
  - Grown-up finals: Bounce gate and blow, Boing into the wind, Gust through the gate, The long way round, and (R2) Click then hop, Boing from below, Blown to the gate, Wind tunnel.

  With 8 grown-up finals (16 with mirrors), a grown-up ending a relay sees repeats after about 8 relays.
- **Code:** `SECTIONS = { kid: { middle, final }, grown: { middle, final } }`, plus:
  - `mirror(sec)`, `sectionLevel(sec, owner)` and `buildRelay(roles, seen, seed, fixed, avoid)`, a pure function that backtracks so each `D` column matches the previous `E`
  - `simulateRelay(sections, placedBySection)`
  - `simulate()` returns `outcome: "exit"` at `E`, and `findSolutions()` treats an exit as solved
  - in the UI, `relay = { order, sections, built, turn, showing, phase, tested }`

  Saved in `contraption-workshop.relay` = `{ seen: [names, oldest first], done }`. Since R3 a relay in progress is saved too (see Stage R3).
- **Checks:** `checkLevels()` checks the 1-player levels (one merged tray) and every section and its mirror:
  - the shape is 8×6, with a `D` in the top row and one `E` (middles) or one bowl (finals)
  - the stored solution fits the tray and gets through, and the empty board doesn't
  - grown-up sections meet the rules above (shortest solution found by `findSolutions()` ≥ 5)
  - every kid/grown mix of 2–4 players builds a relay that reaches the bowl (12 seeds, fresh and with everything seen)

  The per-tray `team` data for 3–4 players is gone. `traysFor`/`forPlayers` became `soloTray`/`soloLevel`.
- **Tested:**
  - Headless check `[]`, and a section with its switch removed is reported.
  - Playwright, with no console errors:
    - 2 kids on an iPhone 13: set up by tapping, a missed test, a passed test, Skip, the big run and the win, and a new relay with no repeated sections
    - 4 players (2 kids, 2 grown-ups) at 1280×800: 4 relays in a row
    - switching to 1 player still wins level 1
  - Screenshots checked: setup, handover, a grown-up turn, the run and the win.
- **Parts:** chute → and chute ← (a bendy pipe: in the top, out the side) and the spring. They're drawn as shapes with arrows, so the colour is never the only clue. The ↘ ramp was replaced because its arrow suggested diagonal movement (chosen by the user).
- **New rule (chosen by the user): parts only work when the treat drops onto them from above.** If the treat moves into a chute or spring sideways or from below, it bumps into it and stops next to it, with the message "Bonk! It bumped into the side of the chute →." (proposed wording; the user didn't object). So chutes are laid out as staircases. The spring is only useful for bouncing up into a covered bowl, and the treat must arrive above it sideways from a chute.
- **Trays (history; 2–4 players now play the relay above):** Player 1 (pink, chutes) and Player 2 (blue, spring). Stage 4 added 1 player (one tray) and 3–4 players (a green grown-ups' tray). Tap a part, then an empty space; tap a placed part to take it back. Tapping the selected tray part again deselects it.
- **Levels** (all chosen by the user from sketches; buttons 1–3 above the board, and switching clears the parts):
  1. "Step down": 2× chute → and the spring. 1 solution.
  2. "Down the stairs": 3× chute ← and the spring. 2 solutions.
  3. "Zig-zag": chute → first, then 2× chute ← back under a roof, then the spring. 1 solution.
- **Layout:** colour scheme E "Night sky", with a bright amber GO with navy text. On laptops and TVs, GO and the trays sit beside the board.
- **Celebration (style B, chosen by the user):** on a win, an amber banner ("🎉 You did it! 🎉 / The treat landed in the bowl") sweeps across the top of the board and paper confetti falls. The board stays visible to admire, and taps on it are ignored. GO/Reset swap for "Play again" (clears the parts; user's choice) and "Next level ▶", which on the last level reads "Back to level 1" (user's choice). These buttons sit beside or under the board rather than over it, so the bottom row stays visible. With reduced motion, the confetti is still and the banner doesn't sweep.

- **Setup screen (start of v1; choices and wording approved by the user):** shown at first launch, then reopened with the "👥 Players" button by the title. The count shows 1–4, and all can be picked since stage 4. Each player card has a name box and a companion (guinea pig, unicorn, robot, fox, puppy, cat), drawn in felt since stage 5. "Let's build! ▶" saves to `localStorage` key `contraption-workshop.players`. Tray headings show the companion drawing + name; a blank name stays "Player 1/2". Typed names are only ever set as text, never as HTML.
  Player 1 starts with the guinea pig and Player 2 with the unicorn, and two players may share a companion. 🐹 (really a hamster) stands in for the guinea pig until the papercraft art.

Headless check, which should print `[]`:
```
node -e 'const h=require("fs").readFileSync("index.html","utf8");const m={exports:{}};new Function("module",h.match(/<script id="sim">([\s\S]*?)<\/script>/)[1])(m);console.log(m.exports.checkLevels())'
```
`checkLevels()` confirms that each level's stored solution fits its trays and reaches the bowl, that the empty board doesn't win, and (using `findSolutions()`) that **every** possible solution needs every player's tray. `findSolutions(level)` lists every distinct way to solve a level, which is handy for sketching new ones.

## Letting the youngest decide (done)
**Problem:** older players tend to tell younger ones what to do. The fix is to give the younger player a choice that really steers the game, so there's nothing to dictate.
- **Done: ⭐ Goes first on setup** (style B, chosen by the user). Each player card has a round ★/☆ button (52px) in its top corner. The chosen card also shows a "Goes first" label by its heading, so it's not colour or shape alone. Only one player can have it, Player 1 by default. It's saved as `first: "p1"` in `contraption-workshop.players`, and older saves without it fall back to Player 1 (`firstPlayer()`). In the game, the first player's tray heading starts with ⭐ (e.g. "⭐ 🦄 Sam"), but it doesn't change play yet. Later (from the user's earlier choices): that player chooses first, their choice is **locked until GO**, and on a miss they choose first again.
- **Design finding:** under the from-above rule with one spring and a covered bowl, the youngest player's chutes can't have 3 or more good places on an 8×6 board. A search of thousands of random levels with `findSolutions()` found at most 4 solutions per level, and never 3 different first-player chute layouts. The spring must sit 2 below the bowl, which fixes the staircase.
- **Chosen by the user:** a new optional play mode, **"Pick the bowl"**. The ⭐ player taps which bowl spot their companion waits in, and everyone then builds the route to it. The normal mode stays as it is.
- **Pick-the-bowl decisions (chosen by the user from the mock-ups):**
  - **Two spots per level, left or right.** Only two covered spots fit on 8×6: each chute moves the treat one column and then it has to drop a row, so the treat can only get about 3 columns from the dropper. A third spot would have to be an open bowl that skips the spring. Both spots must need every tray.
  - **Pick-the-bowl levels are their own levels** in the level list, marked with a ★. There's no setting.
  - **Unpicked spots: a dotted amber square with a big "?"** (at least 48px). Once one is tapped, the other spot disappears and the picked one becomes the real bowl.
  - **The ⭐ player keeps their tray:** after picking, they place their own parts as usual.
  - **Done: level ★ 4 "Which way?"** (name chosen by the user). The grid uses `?` for bowl spots. `withBowl(level, x, y)` turns the picked spot into the bowl and the other spots into empty cells, so `simulate()` is unchanged. The level stores one known solution per spot in `solutions: { "x,y": [...] }`.
    - **Before the pick:** the message says "⭐ Sam, where should 🦄 wait? Tap a ? to pick the bowl." (wording chosen by the user; a blank name shows "Player 1/2"). The trays are dimmed and GO is greyed out. Tapping a tray or the board repeats the message.
    - **After the pick:** the bowl is **locked until Play again** (chosen by the user), which starts with a fresh pick and no parts. A miss doesn't unlock it.
    - **Level button:** shows "★ 4", and screen readers hear "Level 4: Which way? (pick the bowl)".
    - **Checks:** `checkLevels()` runs every normal check on each spot (solution reaches the bowl, the empty board doesn't win, every solution needs every tray). It also requires at least 2 spots, a stored solution for each, and no fixed bowl.

## Done in the "all five" session (choices made by the user upfront)
- **More pick-the-bowl levels:** ★ 5 "High and low", ★ 6 "Long way, short way" (4× chute ←, 2× chute →) and ★ 7 "By the edge". Each spot was checked by `checkLevels()`, and both routes of every level win in the browser test. The level buttons now wrap onto two rows on phones.
- **Names in the win banner:** the big line stays "🎉 You did it! 🎉", and the small line is "🐹 Ana and 🦄 Sam got the treat to the bowl" (`teamNames()`, set as text).
- **Remember progress:** `contraption-workshop.progress` = `{ current, solved }`, stored by level **name**, so adding levels doesn't shift it. The game reopens on the last level. Solved levels get a green ✓ badge in the button's corner, and screen readers hear "…, solved". "Clear solved levels" now lives in the ⚙️ Grown-ups panel (stage 2).
- **Show the rule:** the first time the play screen appears, a tip card: "Drop it in from the top!" / "Parts only work when the treat falls onto them from above." It has two small pictures, "✓ From the top: whoosh!" and "✗ Into the side: bonk!" (*captions proposed*), and a "Got it!" button. It's remembered in `contraption-workshop.tipSeen`. A "?" button after the level buttons ("How parts work") shows it again, and Escape closes it.
- **Friendlier "stopped" messages:** the ⭐ player's companion speaks, and the cell where the treat stopped glows (a still outline with reduced motion). `simulate()` now returns `reason: "edge" | "wall" | "bump"`. Messages (*variants proposed in the chosen style*):
  - edge: "🦄 Ooh, so close! It stopped at the edge of the board. Could a part help it keep going?"
  - wall: "… It stopped by the wall. …"; stopped on a part: "… It stopped on the chute →. Could another part help it keep going?"
  - bump: "🦄 Bonk! It bumped into the side of the chute →. Try dropping it in from the top!"
  - loop: "🦄 Boing boing! It's going round in circles! Could a part help it out?"
  - From the 3rd miss on a level, it adds e.g. " Maybe a pink chute → could help?", naming the first part of the level's stored solution that isn't on the board yet. The count resets when a level is loaded.

## Proposed (user may tweak)
Wording and small choices Claude made without a check-in. Change any of them in a "wording tweaks" session.
- Stage V3 (lively companions):
  - **Blink:** 0.15 s, the eyes squash to 10% high; one in five is a double blink. Each companion has its own clock, starting at a random point, so they don't blink together. Off-screen companions and one mid-gobble skip a blink. Only the bowl, tray-heading and relay-bar companions blink (not the setup picker, map, handover or puzzle cards).
  - **Watching:** the eyes move up to 4 units sideways and 3 up or down (of the 120-unit drawing) towards the treat's cell, easing over 0.2 s; when the treat is in the bowl cell they look down. **Lean:** within 2 cells (either way), the companion tips 9° and shifts 5% towards the treat's side, and up 4% if it's above (down 2% if below), over 0.3 s.
  - **Shrug** (a miss): tips 7° one way and 5° the other, rising a little, over 0.9 s, with the eyes glancing up left and right.
  - **Gobble** (a win): two squashes over 0.6 s with the eyes shut happily; the treat stays in the bowl as before. Then the hop and wiggle (1.5 s): a squash, a hop 18% high, a landing squash and a 9° sway each way. Relay test wins and workshop wins do it too; in the workshop only the bowl the treat reached does it.
- Stage V1 (lively treat):
  - **The treat** has 4 sprinkles (cream, pink, blue, green) that turn as it rolls, while its shine stays put. Rolling: one full turn for about 1.6 cells sideways, and a little in falls and rises, the same way it last rolled.
  - **Moves:** falls start slow and speed up; the top of a spring or trampoline rise slows down; a chute goes down first, then out the side, dipping a little; two trampoline hops make one arc 0.35 of a cell above the cells; belts slide evenly; fans whoosh fast, then ease off, with a small wiggle. A landing on a part squashes the treat to 122% × 80% for 0.2 s.
  - **Trail:** cream dots (11% of a cell), two per move, fading over 1 s.
  - **Bonk:** 5 yellow ✦ stars burst from where it hit, and the treat shakes side to side for 0.4 s.
  - **Win:** 16 paper stars and hearts (pink, blue, yellow, green and orange, with a white sticker edge) shoot up from the bowl and drift down over 1.5 s; the board zooms 1.08× towards the bowl and back over 2.6 s. The plop is visual only, with no new sound (the win tune already plays then). The workshop and relay test wins get only the plop.
- Stage 7 (the workshop):
  - **Top bar:** "🛠️ Free build", which becomes "◀ Back to the relay" / "◀ Back to the levels" while you're in the workshop. Leaving puts you back where you were (a relay shows its handover card again; a level starts with no parts).
  - **Workshop bar:** "🔨 Just build", "🧩 Make a puzzle", "Board 1 / 2 / 3", "🔑 Play a code" and the ? tip button. While solving it shows "🐹 Ana's puzzle · ⭐⭐ Medium" (or "A shared puzzle · …").
  - **Intros:** "Free build! Put anything anywhere. Tap the dropper or a bowl to move it, then press GO." and "Make a puzzle! Build it so the treat reaches a bowl, then press Check ✓. Your parts get hidden, for the next player to put back."
  - **Tray:** one tray called "Everything!" in the ⭐ player's colour, with ∞ on every part. The bowl tile is a plain bowl in that colour.
  - **Moving things:** tap the dropper or a bowl (it gets a dashed amber outline), then tap an empty space. Tapping it again puts the dropper back, or takes the bowl away. Tapping a wall or door takes it back.
  - **A fresh board** has the dropper top-left and the bowl bottom-right. "Clear board" asks "Sure? Tap again" (for 3 seconds).
  - **After GO in the workshop:** no confetti or hints, just a cheer and "Into the bowl! 🎉 Keep building, or move the bowl somewhere trickier." (Just build) / "Into the bowl! Press Check ✓ when your puzzle is ready." (Make a puzzle). A miss says where it stopped. In Make a puzzle it adds " Put a bowl there?" and shows a **"Bowl here?"** button, which puts a bowl in that space (so you can build first and add the bowl after).
  - **Check messages:** "Where's the bowl? Put one down, then check again.", "The treat doesn't reach a bowl yet. Press GO to see where it goes!", "The treat gets to the bowl with no parts at all! Add a wall or move the bowl, so there's something to solve."
  - **Puzzle card:** "⭐⭐ Medium puzzle!" (⭐ Easy, ⭐⭐ Medium, ⭐⭐⭐ Tricky), "It needs 3 parts. Your 3 parts go in the tray for whoever solves it." (5+ says "5 or more parts"), "Made by" (defaults to the ⭐ player) and "Who solves it?" (defaults to the next player), the share code, "Copy link", "Keep building" and "Pass it to Sam ▶" ("Try it ▶" with 1 player, who solves their own).
  - **Solving:** the handover card says "Pass to Sam!" / "Ana made you a medium puzzle. It needs 3 parts." and "Let's solve it ▶", then "Put the parts back so the treat reaches a bowl!". The usual hints work. "◀ Workshop" replaces Skip. The win line is "🦄 Sam solved 🐹 Ana's puzzle", and the buttons are "Play again" and "Back to the workshop".
  - **Share codes:** e.g. `1024-48MD-4NKP`. A code is "1" (the version), 2 characters per filled space (walls, doors, dropper, bowls and the maker's parts) and a check letter, in groups of 4. A typical puzzle is 15–30 characters. Typing ignores case, spaces and dashes, and O/I/L count as 0/1. Links are `…/contraption-workshop/#puzzle-CODE`. A link opens straight into the puzzle (after setup on a first visit), and the link is then taken out of the address bar. Codes hold no names, so the solver sees "A puzzle to solve!" / "A medium puzzle from a share code."
  - **"Play a code" card:** "🔑 Play a code", "Type the share code someone gave you", "Who solves it?", and "That code doesn't work. Check each letter and try again." A link that doesn't work says "That puzzle link doesn't work. Maybe some of it got cut off?".
- Stage 6:
  - **Level map** replaces the row of 15 level buttons (1 player). The bar shows "🗺️ [3] Step down ✓" and the ? button. The map is a cream card, "🗺️ Level map", "n of 15 solved. Tap a level to play it.", with 15 round stops on a dotted trail that zig-zags (5 per row on wide screens, 3 on phones). Solved stops are green with a ✓, ★ levels show "★4", the current stop is amber with Player 1's companion beside it, and the first level with each new part has that part's sticker. "Back", Escape or a tap outside closes it.
  - **Home screen:** the name under the icon is "Contraptions". The icon is drawn in code (felt square, stitched edge, funnel, treat, pink bowl), the tab icon is the same idea, and the status bar is navy.
  - **Grown-ups panel tips** (they open and close): "📱 Put it on the home screen" and "📺 Play on the TV", with the wording in `index.html`.
  - **Big screens (1500×850 and up, e.g. a laptop on the TV):** bigger cells (up to 130px), parts (88px), buttons and text.
  - An amber focus ring for keyboard users.
- Stage R3: the 5 new kid section layouts and names; a reload carrying on a saved relay (with the handover card for whoever's turn it is, or straight back to "Run the whole relay ▶"), while saving the setup or switching to 1 player starts fresh.
- Stage R2: the 7 new grown-up section layouts and names (listed under "Stage R2" below), and letting tray parts wrap onto a second row.
- Relay (R1):
  - all 16 new section layouts and names
  - kid finals being the old levels, including their fan and switch levels
  - **Handover card:** "Ana goes first!" / "Pass to Sam!", "Section 2 of 3.", " A grown-up section: harder, and not every part is needed!", " This one ends at the bowl." / " Get the treat to the hole at the bottom.", and "Let's build ▶"
  - **Test messages:** "Whoosh! It's through, ready for the next section. Tap Done ▶ when you're happy with it." / "Into the bowl! Tap Done ▶ …"
  - **Big run:** "Everyone's built their bit! Let's run the whole relay!", "Run the whole relay ▶" and "New relay ▶" (Play again is hidden in a relay)
  - **Skip ▶** swaps in another section that fits ("Here's a different section to try."), and later sections may change too
  - **Progress bar:** "Relay n" with a chip per player (companion, name, ✓ when built) and the "?" tip button
  - **Look:** the exit and drop-in holes (dark dashed holes with ↓), and the board sliding up between sections in the big run
  - **Setup:** the Kid / Grown-up buttons and defaults, the captions "Kid sections" / "Grown-up sections: harder!", and the note "Take turns: everyone builds their own section of one long contraption."
  - the builder's companion speaking in stop messages
- Stage V2: the sizes and timings of each reaction (the spring squashes to 85% and its top drops 8 units, then stretches to 106%; the trampoline mat dips 4 units; the switch dome clicks down to 75% and **stays down until Reset**; the chute flashes white at 35%; belt treads show as a white dashed line only while the treat rides, with the wheels turning); a small dark spoke on each belt wheel, so the turn shows (the only change to how a still part looks); fans at one turn per 0.7 s; the door swinging 100° on its left hinge, then fading to the dashed outline; the 🔒 popping as it turns to 🔓; doors snapping shut (no swing back) on Reset.
- Stage 5: cream paper (`--card` #f3ead6) for the trays, message and cards; the player-coloured tape strip on each tray; the paper funnel dropper; the bowl drawn in the ⭐ player's colour; brown card walls; the felt teal (#3a7d8a) and white stitching; the light amber "?" bowl spots and white wind arrows (for contrast on felt); each sticker's fixed tilt; the companion bobbing twice in the bowl on a miss and cheering on a win; no torn edge or stitched border on the board on phones (there's no room: the board would lose its edge cells). **Messages and the win line still use the emoji** (e.g. "🦄 Ooh, so close!", and 🐹 for the guinea pig), because the user chose drawings at the bowl only, not beside the message. The screen-reader names for the bowl ("The bowl, with the unicorn waiting") and dropper ("The dropper, where the treat starts").
- Stage 4: the green colour for Players 3–4 (`--p3`, called "green" in hints), the default companions for Players 3 and 4 (🤖 robot, 🦊 fox), hiding the ⭐ button for 1 player, and the new layouts of levels 9 and 10. (The stage 4 tray captions and shared grown-ups' tray went with the relay.)
- Stage 3: the 8 level layouts and names, putting them after ★ 7 as levels 8–15 (so the old numbers don't change), the four "New part: …" intro lines, the belt-bump and closed-door messages, the part drawings (trampoline with ↑→ arrow, round fan with wind lines, belt with wheels, push-button switch with ↓), the door look (wooden planks with 🔒 / 🔓), the faint wind arrows, and the switch "click" blip.
- The stopped-message variants (edge, wall, on a part, bump, loop) and the "Maybe a … could help?" hint, listed above.
- The tip picture captions: "✓ From the top: whoosh!" and "✗ Into the side: bonk!".
- Stage 2 wording: panel title "⚙️ Grown-ups", the hints under Sound / Calmer motion, the On/Off and "Clear" / "Cleared ✓" button labels, and the blip tunes and pitches.
- Stage 1: the hint thresholds' message endings (" Look for the glowing space!", " Look at the ghost part!"), the label "Skip ▶", its grey-blue colour like Reset, and Skip going to the next level (wrapping) rather than a level picker.

## Stages
Start a fresh session for each stage and paste its start prompt. The model is a suggestion.

**Stage 1: Hints and Skip. DONE.** Next up is stage 2.
- Misses ≥ 3: text hint (as before). ≥ 5: the suggested space glows (dashed amber frame, pulsing; still with reduced motion) and the message adds " Look for the glowing space!". ≥ 7: a half-see-through ghost of the part shows there and the message adds " Look at the ghost part!". Built with `nextHint()` (prefers a free space) and `drawHint()`, which `drawParts()` calls, so the hint moves as parts are placed. Works on pick-the-bowl levels after the pick. Hints reset when a level loads.
- **Skip ▶** sits beside GO and Reset (96px wide, 56px tall), always there while building. It goes to the next level (the last wraps to level 1) and leaves no ✓, so the level stays open.
- Tested: headless check `[]`; Playwright run at phone size covered hints at misses 1–7, the hint cell size, Skip (no ✓, wraps, hints reset), winning a level after skipping another, and a pick-the-bowl level.

**Stage 2: ⚙️ Grown-ups panel. DONE.** Next up is stage 3.
- A ⚙️ button (48px+) sits by 👥 Players in the header and opens a panel (Escape or "Done" closes it; focus stays inside). Saved in `contraption-workshop.settings` = `{ sound, calm }`.
- **Sound** (off by default): WebAudio blips made with oscillators, no files or network. `blip(kind)` plays for place, GO, bounce (when the treat leaves a spring) and win. The audio context is only created once sound is on.
- **Calmer motion**: puts a `calm` class on `<html>`, which switches off the same animations as the system reduced-motion setting (which still works too).
- **Solved levels**: "Clear" moved here from the setup screen (which no longer has the button).
- Tested: headless check `[]`; Playwright at phone size covered the toggles, saving and reloading, clearing ✓ badges, and a win with sound on, with no console errors. Not heard on a real device.

**Stage 3: New parts. DONE.** Next up is stage 4.
- **How each part behaves (all chosen by the user):**
  - **Trampoline → / ←** ("hop over"): dropped onto from above, the treat goes up 2, then 2 cells sideways, then falls. It jumps a wall 1 cell wide and up to 2 tall. (At first it moved 1 cell sideways, but then it lands on top of the wall. The user picked "over 2".)
  - **Fan → / ←** (wind 3 cells long): the 3 cells in front of the fan are windy, and the wind stops at walls, closed doors, parts and the edge. A treat that would fall in a windy cell, or that drops onto the fan, is blown sideways. It comes out 1 cell past the end of the wind (like a chute's exit), then falls. Windy cells show faint ››› / ‹‹‹ arrows.
  - **Belt → / ←** (ride on top): belts are solid. A treat with a belt under it rides along the row above it, and belts side by side carry it further. It falls off the end. Moving into a belt from any side stops the treat ("Bonk! It bumped into the belt →. Belts carry the treat along on top!").
  - **Door and switch** (the switch opens the doors): doors are `G` in the grid, drawn as planks with 🔒, and act like walls. When the treat drops onto a switch (click!), every door opens for the rest of the run (🔓, dashed outline) and the treat falls on through. Reset closes them. Stopping at a closed door says "Ooh, so close! It stopped at the closed door. Could a switch open it?"
- **Trays (chosen by the user):** while there are only 2 players, Player 1 keeps the chutes and Player 2 gets the level's new part. **In stage 4, fans and switches move to the grown-ups' trays** (and trampolines and belts stay with the middle player).
- **Levels 8–15:** the first level for each part introduces it, then there's a harder one for each. 8 "Over the wall" (trampoline), 9 "Along the shelf" (belt), 10 "Breezy" (fan), 11 "Knock knock" (switch), 12 "Hop back" (trampoline ←), 13 "Ride along" (belt ←, 1 solution), 14 "Gusty" (2× fan ←), 15 "Make room" (the chute staircase needs a gap to fit the switch). The intro levels have an `intro` line that shows in the message bar when they load, e.g. "New part: the fan! It blows the treat along for 3 spaces. Drop the treat into the wind!"
- **Sim and checks:** `windCells()` is shared by `simulate()` and the UI. `simulate()` has a new stop reason, "door", and marks a tick `opened: true` when a switch opens the doors. `findSolutions()` now also tries belts under the path and fans up to 3 cells along the row. It skips parts that don't change the path (opening doors counts as a change), so solutions have no spare parts. The old levels' solution counts are unchanged. `checkLevels()` also reports unknown part names in trays.
- **Sounds:** the trampoline uses the spring's bounce blip, and a switch makes a "click" blip.
- Tested: headless check `[]`; Playwright at phone (390×844) and laptop (1280×800) sizes built and won all 8 new levels by tapping trays and cells. It also checked the intro lines, the door opening in the win, the door and belt messages, and the wind cells, with no console errors.

**Stage 4: 1, 3 and 4 players. DONE.** Next up is stage 5.
- **Chosen by the user (upfront check-in):**
  - **1 player: one tray** with every part of the level, in pink. No companion tray: the companion still speaks in the messages and hints. (The PLAN's "companion owns a second tray" idea was dropped; PLAN.md is updated.)
  - **3 and 4 players: the grown-ups always share a tray.** Player 1 gets the chutes, Player 2 springs, trampolines and belts, and Player 3 (with 4 players, Players 3 and 4 together) gets switches and fans, in green. A tray that would be empty on a level gets a chute or two from the youngest's pile.
  - **Levels that couldn't give every tray a job get small layout tweaks**: 9 "Along the shelf" (dropper path now needs 2 chutes; bowl at column 5 on a shelf, 2 chutes + 2 belts) and 10 "Breezy" (2 chutes down to a fan on the floor; the bowl sits between walls at the bottom). 12 "Hop back" didn't need a layout change: its 3–4 player trays just have one spare chute ← fewer.
- **Data:** each level keeps `trays` (2 players) and has a new `team: { p1, p2, p3 }` (3–4 players). `traysFor(level, count)` gives the trays for 1–4 players (1 player = every part of `trays` in one `p1` tray), and `forPlayers(level, count)` returns the level with those trays; the UI's `level` is always `forPlayers(LEVELS[i], playerCount)` (then `withBowl()` on pick levels).
- **Checks:** `checkLevels()` now runs every check for 1, 2 and 3–4 players (solution fits, reaches the bowl, every solution needs every tray), and also checks that springs/trampolines/belts are only in the team `p2` tray and fans/switches only in `p3`.
- **Setup:** all four counts can be picked. Cards show for the chosen count, each with a "Gets …" caption. The saved setup keeps `count`, and names for all 4 (so switching count doesn't lose them). If the ⭐ player isn't in the game any more, it falls back to Player 1. With 1 player, the ⭐ button is hidden and nothing shows a ⭐.
- **Play:** with 4 players the grown-ups' tray heading names both ("🤖 Mum & ⭐ 🦊 Dad"). The win line names everyone ("🐹 Ana, 🦄 Sam, 🤖 Mum and 🦊 Dad got the treat to the bowl"). Hints name the tray colour ("a green fan →").
- Tested: headless check `[]` (and a deliberately broken team tray is reported). Playwright: with 1 and 3 players at phone size and 2 and 4 players at laptop size, set up by tapping, then built and won all 15 levels (both bowl spots of ★ levels) by tapping trays and cells, with no console errors. Also checked the setup captions, the ⭐ falling back when the count drops, a 1-player pick prompt with no ⭐, reloading keeps the count, and an old save with no count opens as 2 players.

**Stage 5: Papercraft look (v2). DONE.** Next up is stage 6.
- **Chosen by the user from a mock-up page** (three board looks; six companions in three styles):
  - **Board C "Felt board":** the navy table stays. The board is teal felt (an SVG-noise texture, made in code, no files) with a white stitched border and a slightly ragged outline (`tornEdge()` builds a seeded `clip-path`). Walls are brown card. Trays are torn cream paper with tape in the player's colour, so the tray colour is still shown.
  - **Parts are die-cut stickers:** `partSVG()` wraps the old drawings (now `rawPartSVG()`) in the `cw-sticker` SVG filter (white edge and shadow). Each sticker has a fixed small tilt (`tiltAt(x, y)` on the board, by position in the tray).
  - **Companions: felt and stitches.** Six original drawings (guinea pig, unicorn, robot, fox, puppy, cat) in `COMPANION_ART`, drawn by `companionSVG(key, label)` with the `cw-felt` filter and a white running stitch. The guinea pig is a real guinea pig now. They replace the emoji on the setup screen and in the tray headings, and **the ⭐ player's companion waits in the bowl** (the user's only pick for where else they show).
  - **Wobble only on actions:** a sticker wobbles when it's placed, picked in the tray or taken back (it wobbles back in the tray), and the bowl companion bobs on a miss and cheers on a win. Calmer motion and the system reduced-motion setting switch it all off.
- Tested: headless check `[]`; Playwright won every level (both spots of ★ levels) by tapping trays and cells, with 1 player on a phone (iPhone 13) and 2 and 4 players on a laptop, with no console errors. Screenshots checked at both sizes, including the setup screen.

**Stage R2: More grown-up sections. DONE.** Next up is stage R3.
- **4 new grown-up finals** (dropper column, then the mirror's): "Click, then hop" (D5/D2: 3 belts, switch, trampoline over a wall to the door), "Boing from below" (D2/D5: 2 belts, switch, chute, trampoline onto a spring that bounces up into a covered bowl), "Blown to the gate" (D3/D4: 2 belts, switch, fan, trampoline), "Wind tunnel" (D0/D7: 3 belts, switch, fan blows it under a roof to the bowl).
- **3 new grown-up middles** (D→E, then mirrored): "Hop under the roof" (1→2 / 6→5), "Tight squeeze" (4→5 / 3→2), "Hop into the wind" (0→7 / 7→0). Exits 2 and 5 were missing before; now every column 0–7 is an exit of some grown-up middle.
- Every new section's shortest solution is 5 parts (checked by `findSolutions()` in `checkLevels()`), with 2+ tricky types and 1–3 decoys in the tray.
- **How they were made:** a scratch "climber" script took a rough layout plus the intended route, then kept adding walls on the paths of the shortest solutions (never on the intended route) until the shortest needed 5 parts, then walled off cells no solution uses. Tip for later: keep the hop or wind row under a **wall** roof, not under the belts, or the treat can skip the belts and drop straight in.
- **Fix:** tray parts now wrap onto a second row. Grown-up trays have 6 kinds of part, which on a 1280×800 laptop stuck out of the side column and covered the board's right-hand column (an R1 bug found by this stage's Playwright run).
- Tested: headless check `[]`. Playwright with 4 grown-ups: 4 relays in a row at 1280×800 and 1 on an iPhone 13, set up by tapping trays and cells, plus a forced relay ending in "Wind tunnel". All 7 new sections (some mirrored) were won in the browser, with no console errors.

**Stage R3: More kid sections. DONE.** Next up is stage 6.
- **5 new kid middles** (D→E, then the mirror's), each tray exactly the parts needed (no decoys):
  - "Zig and zag" (0→1 / 7→6): chute →, chute →, then chute ← under a little wall step. 1 solution.
  - "Click and drop" (2→1 / 5→6): a switch opens the only door in a wall, then a chute ← below it. 2 solutions.
  - "Hop and slide" (6→3 / 1→4): trampoline ← over a 2-tall wall, then a chute ←. 2 parts, several ways.
  - "Breezy ride" (2→7 / 5→0): a fan blows it across, then a chute → into the corner exit. 2 parts.
  - "Long shelf" (7→3 / 0→4): chute ← and 3 belts ← over a wall shelf. 4 parts.
  Every possible solution of each uses 2+ parts (`findSolutions()`), and none gets through empty. Kid middles now cover new pairs 2→1, 2→7, 7→3, 0→1, 6→3 (and mirrors).
- **A relay in progress is saved** in `contraption-workshop.relayNow` = `{ order, roles, sections: [{ name, mirrored }], built, turn }`, after every part placed or taken back, Done ▶, Skip ▶ and a new relay. `built[turn]` is the current builder's parts so far. On reload (`startGame(true)`), `loadRelayNow()` carries on if the play order and kid/grown-up choices still match and the sections still exist and line up (parts that no longer fit are dropped). The builder's handover card shows again with their parts in place (they test again before Done ▶). If everyone had built, it goes straight back to "Run the whole relay ▶" (only if the saved parts still get through). A won relay, saving the setup, or 1 player clears it.
- Tested: headless check `[]`. Playwright (laptop 1280×800, every new section and its mirror; iPhone 13, every new section): each forced relay started with the new section, was built by tapping trays and cells, reloaded half-way through turn 2 (same sections, turn and parts came back), finished, reloaded again before the big run (came back at "Run the whole relay ▶"), and won; then the saved relay was gone and a reload started a fresh relay. No console errors.

**Stage 6: Hosting and polish. DONE.** Next up is stage 7.
- **GitHub Pages is on** (the user turned it on: Settings → Pages, "Deploy from a branch", **main**, **/ (root)**). The game is at **https://becky-ai.github.io/contraption-workshop/** and updates a minute or two after each push to main. The repo is already public and holds no personal details, so this shares nothing new.
- **Add to Home Screen:** meta tags make it open full-screen with a navy status bar (`apple-mobile-web-app-capable`, `black-translucent`, `theme-color`), padding keeps it clear of the notch and round corners (`env(safe-area-inset-*)`), there's an SVG tab icon, and `drawHomeIcon()` draws the 180px touch icon on a canvas at load. There's still only one file. There's no web manifest or offline service worker, because both need extra files: Add to Home Screen works without them.
- **Grown-ups panel:** two tips that open and close, home screen (iPad/iPhone, Android, and that the iOS home-screen copy keeps its own players and progress) and TV (HDMI, Chrome Cast…, AirPlay Screen Mirroring, Android Cast, casting lag, and Calmer motion if it stutters). The panel scrolls on small phones, and Tab cycles through the tips too.
- **TV / big screens:** a media query for 1500×850 and up makes everything bigger (cells up to 130px). Checked at 1920×1080.
- **Level map** (1 player): `buildLevelButtons()` now builds the bar. `showMap()`, `layoutMap()` (zig-zag grid plus an SVG dotted polyline, redrawn on resize) and `closeMap()` run the map. `newPartAt(i)` finds the first level with each part. Focus stays inside the map and goes back to the bar after you pick a level.
- **Accessibility pass:** an amber `:focus-visible` ring everywhere, a `<main>` landmark, `role="group"` on the board and relay bar, and the map button and stops announce the visible words plus hidden `.sr` text (e.g. "Level map: level 3, Step down, solved"). axe-core reports no problems on the play screen, the map and the Grown-ups panel at phone, laptop and TV sizes. Every visible button is at least 48×48.
- **Felt filters:** Claude can't test on a real older iPad. In headless Chromium, the busiest screen (setup with 4 players, 24 felt companions) takes 49 ms of raster: 12 ms of that is the displacement step, and 41 ms is the felt filter as a whole. That's a one-off paint, not per frame: the bowl companion's bob and the treat move as composited transforms. **So the displacement step stays.** If the setup screen or the handover feels slow on the old iPad, delete the `<feDisplacementMap …/>` in the `cw-felt` filter (one line near the top of `<body>`).
- Tested: headless check `[]`. Playwright with no console errors: 1 player on an iPhone 13, at 1280×800 and at 1920×1080 won level 1 by tapping, opened the map, closed it with Escape (focus returned), and picked level 8 from it. Also opened both Grown-ups tips and checked the touch icon. A 3-player relay (set up by tapping from a first launch) was built, run and won on an iPhone 13 and at 1280×800. Screenshots checked: play, map, Grown-ups tips, TV size, setup with the focus ring, and the icon.

**Stage 7: The workshop (free build + make a puzzle). DONE.** Next up is stage 8.
- **Chosen by the user from a mock-up canvas** (Free build mock-ups, a private Claude design canvas): a **"Free build" button in the top bar** (any number of players, from levels or a relay). **Every part plus walls and doors, as many as you like.** **The dropper and bowls move anywhere, and extra bowls can be added** (any bowl wins). **Three saved boards.** The board stays 8×6.
- **Added by the user during the stage: make a puzzle for someone.** These are all the user's choices:
  - **Two modes in one screen**, "Just build" and "Make a puzzle", sharing the board, tray and the 3 saved boards.
  - **Build in any order.** Put parts down, press GO, see where it goes, then put the bowl there. There's no need to plan an answer first. **Check ✓** passes when the maker's own parts get the treat to a bowl. Those parts are then hidden and become the solver's tray (spare parts the treat never touches stay in the tray as decoys).
  - **Rating by parts needed:** the fewest parts any answer needs. 1–2 Easy, 3–4 Medium, 5+ Tricky, and one step harder if every fewest-parts answer needs 2+ tricky kinds (spring, trampoline, belt, fan, switch).
  - **Handover plus share code:** pick who made it and who solves it, a "Pass to …!" card, and a share code and link for another device.
- **Code:**
  - Pure functions in the sim script: `emptyWorkshopGrid()`, `workshopLevel()`, `ratePuzzle()`, `encodePuzzle()` and `decodePuzzle()`, plus `checkWorkshop()`, which `checkLevels()` now calls. It covers 3 sample puzzles (easy, medium, tricky) with their ratings and code round trips, a typo'd code, a lower-case code with spaces, the empty board missing, and no bowl.
  - `findSolutions(level, budget, maxParts)` has two new optional limits. `ratePuzzle` searches 1 part, then 2, and so on up to 5, within 20,000 simulations in total. So the fewest is found first and Check is quick: 0.2 s on a busy board with 13 parts, where the full search took minutes. If it runs out of time, the maker's own answer is used and the puzzle counts as Tricky.
  - The UI is in a new "workshop" block in the main script. `workshop = { mode: "build" | "make" | "solve", slot, puzzle }` and `wsEditing()`. `buildBoard()` makes every cell a button while editing, and `tapCell()` hands those taps to `wsTap()`. `remaining()` is ∞ while editing. `startGame()` ends the workshop.
  - Saved in `contraption-workshop.boards` = `{ slot, boards: [{ grid, parts }] ×3 }`, after every change.
- **For reference, the existing levels would rate:** level 13 "Ride along" Tricky, the rest Medium (3–4 parts), and every grown-up final Tricky. No Easy level exists yet.
- Tested: headless check `[]`. Playwright with no console errors, at 1280×800 and on an iPhone 13, all by tapping:
  - 2 players. Free build: move the bowl and the dropper; walls (placed and taken back), doors, a switch opening a door, 3 bowls, and wins. A reload keeps Board 1, and Board 2 starts fresh.
  - Make a puzzle: the miss, no-bowl and no-parts Check messages; parts first, then "Bowl here?"; Check rates it ⭐⭐ Medium. Passed to Sam, the tray holds the 3 hidden chutes and the layout can't be changed; a miss, then solved ("🦄 Sam solved 🐹 Ana's puzzle"), then back to the workshop with the board still there.
  - "Play a code": a bad code shows the error; the real code typed in lower case with spaces opens the puzzle. Leaving the workshop brings the relay back.
  - A `#puzzle-` link on a first visit with 1 player opens the puzzle after setup and the tip, the hash is cleared, and it's solved.
  - Not tested: Copy link on a real phone (headless Chromium may refuse the clipboard; the card then shows the link to copy by hand).

**Stage 8: Weekly family challenge.** Suggested model: Opus 5.5. **Check-in needed (a new mode).**
- From PLAN's later ideas. With the workshop's share codes, a weekly challenge could be a puzzle someone makes and sends to the family, or one built into the game for each week. Questions to ask upfront, with a mock-up: where challenges come from (built in for each week by date, or family-made codes pinned as "this week's"), where they show (a card on the map or in the workshop), whether to keep a record of solved weeks, and whether grown-ups and kids get different ones.
- Start prompt: "Read CLAUDE.md, PLAN.md and NEXT.md. Do stage 8. Ask the big-change questions in one batch first (with a mock-up page), then build, test with the headless check and a Playwright run, update NEXT.md, commit and push to main."

**Visual stages V1–V4: a livelier look (chosen by the user).** The board and stickers look good, but the run felt mechanical: the treat steps one cell every 250 ms in straight lines, parts don't react, companions only bob, and the page is plain navy. The user picked all four upgrades and a "bigger, still gentle" celebration. **Visual only:** `simulate()` and its ticks don't change, so the headless check is unaffected; the animation reads the ticks.
- **Rules for every V stage:** one file, drawn in code (CSS, SVG, Web Animations API), no images or libraries. Animate only `transform` and `opacity`; particles go in one pooled layer over the board (30 at most at once), so it stays smooth on an old iPad and when casting. Calmer motion and the system reduced-motion setting switch every new motion off (the treat then jumps cell to cell as now). Still 250 ms per tick, so runs and relay hand-offs keep their length. Log small choices under "Proposed". Test: headless check `[]`, Playwright on an iPhone 13, 1280×800 and 1920×1080 with no console errors, screenshots or frame strips checked, and one run with Calmer motion on.

**Stage V1: Lively treat + bigger celebration. DONE.** Next up is stage V2.
- **Code (all in the main script, after `placeTreat()`):** `moveKinds(ticks, partAt)` names each tick's move from the headings and the part the treat moves from: `fall-start`, `fall`, `rise`, `rise-top`, `chute`, `belt`, `wind` (fans and their wind), `hop`, `hop-up`/`hop-down` (two trampoline hops make one arc), and `jump` (into the next relay section). `animateTick(prev, t, next, kind)` moves `#treat` with `el.animate()` along a path sampled at 9 points, turns the sprinkles, squashes on landing and drops two trail dots. The CSS transition on `#treat` is gone. `placeTreat()` still puts the treat straight on a cell, and cancels any motion.
- **Particles:** `#fx` is one layer in the board with a pool of 30 `<i>` (`fxParticle()` reuses the oldest), for trail dots (`trailDot()`), bonk stars (`bonk()`) and the bowl burst (`bowlBurst()`). Up to 10 were in use at once during the test runs. A win adds 16 burst pieces to the trail dots that are still fading, and the pool never goes over 30.
- **On phones** the 1.08× zoom pushes the board's edges just off the screen for about 2 seconds (the board fills the width). If that looks wrong, the zoom could be smaller on phones.
- Tested: headless check `[]`. Playwright with no console errors: all 15 levels won by tapping (both kinds of level, a bowl spot picked on ★ levels) with 1 player on an iPhone 13, at 1280×800 and at 1920×1080, with the treat's animations seen on every level; a 3-player relay at 1280×800 and a 2-player relay on an iPhone 13, built by tapping, tested and run; a bump on level 9 showed 5 ✦ stars and the shake; with Calmer motion on, level 3 was won with no new animations at all. The paths were traced by pausing each tick's animation at 8 points (chute curves, belt, fan whoosh, and the trampoline arc on levels 8 and 12), and screenshots of the win burst and the bonk were checked. Not tested on a real old iPad or while casting.
- **Wins:** `celebrate()` adds `plop(true)` (the treat squashes and settles low in the bowl) and `bowlBurst()` (16 paper stars and hearts, and the board zooms 1.08× towards the bowl and back over 2.6 s). A win in the workshop or a relay test only plops (`plop(false)`), as those have no confetti either. `reset()` calls `stopFx()`.
- **Calmer motion and reduced motion:** `motionOn()` checks both. When either is on, every move is a `placeTreat()` jump and none of the new effects run.

- Swap the per-tick CSS transition for `animateTick(prev, t, next)` using `el.animate()`, by move type from consecutive headings: falls speed up; chutes follow a quarter curve from top to side; springs and trampolines arc; belts slide evenly; fans whoosh sideways. The treat rolls (rotation by distance and heading) and squashes a little when it lands.
- A faint dotted trail that fades over about a second. A bonk shows a few ✦ stars and a little shake (`missed()`).
- Celebration (`celebrate()`): keep the banner and confetti; add a paper burst of stars and hearts from the bowl, a gentle 1.08× zoom of the board towards the bowl, and a plop as the treat lands. Keep `placeTreat()` for resizes and instant moves.
- Start prompt: "Read CLAUDE.md, PLAN.md and NEXT.md. Do stage V1. Then test with the headless check and a Playwright run, update NEXT.md, commit and push to main."

**Stage V2: Parts react. DONE.** Next up is stage V3.
- **Chosen by the user (from a mock-up page):** A. **subtle** movement (not bouncy); fans spin **only during a run** (not all the time, nor only while the treat is blown); doors **swing open** on a hinge (not slide up or fade).
- **Code:** `rawPartSVG()` parts have inner pieces to animate: `.flash` (chutes), `.mat` (trampolines), `.blades` (fans; an invisible circle keeps the turn centred), `.tread` and `.wheel` (belts), `.btn` (switch), `.coil` and `.top` (spring). `reactPart(x, y, kind, delay)` animates them with `el.animate()`, and `reactTick(prev, t, kind, partAt)`, called after `animateTick()` in both `go()` and `runRelay()`, picks the part the treat has just dropped onto (timed for when it lands, 0.7 of a tick in) or the belt it rides along (one dash and a half wheel turn per tick, so a ride looks continuous). `startRun()` adds `running` to `#board` and CSS spins the fan blades and ripples the wind arrows until the run ends; `stopFx()` (from `reset()`) removes it and cancels the reactions. Doors are a `.leaf` (the planks) and a `.lock`; `setDoors(true)` adds `swing` for a CSS transition, so the door swings as the treat reaches the switch.
- **Calmer motion and reduced motion:** `motionOn()` off means no reactions, no `running` class and no swing (doors just open, as before).
- Tested: headless check `[]`. Playwright with no console errors: all 15 levels won with 1 player on an iPhone 13 and at 1280×800, checking which pieces animated on each (spring levels: coil, top, chute flash; trampolines: mat; belts: tread, wheels; fans: blades, with `running` on during the run and off after; switches: btn, and the door swung); four 3-player relays (2 kids, 1 grown-up) run at 1280×800 with every kind of part reacting across sections; with Calmer motion on, levels 1, 8 and 10 won with nothing animating. Screenshots checked mid-squash, mid-swing, with the fan turned and the belt treads showing, and the door before, after a win and after Reset. Not tested on a real old iPad or while casting.
- Planned as: give `rawPartSVG()` parts inner groups to animate, and add one `reactPart(x, y, kind)` called from the tick loops in `go()` and `runRelay()`: springs squash and stretch, trampolines dip, switches click down, doors open (`setDoors()`), chutes flash as the treat passes, belt treads scroll, fan blades spin and the wind arrows ripple (`drawWind()`).
- Start prompt: "Read CLAUDE.md, PLAN.md and NEXT.md. Do stage V2. Ask the big-change questions in one batch first (with a mock-up page), then build, test with the headless check and a Playwright run, update NEXT.md, commit and push to main."

**Stage V3: Lively companions. DONE.** Next up is stage V4.
- **Chosen by the user (from a mock-up page):** blink **now and then** (every 4–7 s); tray-heading and relay-bar companions **blink too** (nothing more); the win dance is **hop and wiggle**; keep all the run moves (eyes follow the treat, lean in within 2 cells, gobble then dance on a win, shrug on a miss).
- **Code:** `COMPANION_ART` layers can have a third value `"eye"` (the eyes, highlights and the unicorn's lashes, always next to each other). `companionSVG()` wraps the whole drawing in `.bod` and the eye layers in `.eyes > .lid`, so `.eyes` can look (translate), `.lid` can blink (scaleY) and `.bod` can dance, without fighting each other. `watchTreat(t)`, called after `reactTick()` in both `go()` and `runRelay()`, points each bowl companion's eyes at the treat and leans the companion `<svg>` within 2 cells. `bowlMood()` now cancels any companion motion and, with motion on, does `shrug()` for `"bob"` and `gobble()` then `winDance()` for `"cheer"` (on the bowl at `treatAt`, else all bowls); `bowlMood(null)` (from `reset()`) settles them. One 200 ms `setInterval` blinks every companion matching `BLINKERS`, each on its own clock in a `WeakMap`. The old CSS `bob` keyframes and the `.bob` / `.cheer` classes are gone.
- **Calmer motion and reduced motion:** `motionOn()` off means no blinking, watching, leaning, shrugging or dancing: the companions stay still, as before (the old bob was already off then).
- Tested: headless check `[]`. Playwright with no console errors: all 15 levels won with 1 player on an iPhone 13 and at 1280×800, with the eyes following and the lean seen on every level and the gobble and dance running after each win; a miss shrugs; companions blinked about every 4–7 s; a 3-player relay (2 kids, 1 grown-up) with every section tested and passed and the whole relay won, with the bowl, tray-heading and relay-bar companions all blinking and the bowl one watching and leaning; a workshop board with two bowls, where only the reached bowl danced; with Calmer motion on, levels 1, 8 and 10 and a miss with nothing moving and no blinks. A pose sheet of all six companions (blink, look, lean, hop, sway, gobble) and a mid-run lean at 1920×1080 were checked by screenshot. Not tested on a real old iPad or while casting.
- Planned as: give `COMPANION_ART` / `companionSVG()` eye and body groups: an idle blink, eyes that follow the treat during a run, leaning forward when it's within 2 cells, a gobble and wiggle on a win, and a shrug on a miss (in place of the plain bob in `bowlMood()`).

**Stage V4: Craft-table scene.** Suggested model: Opus 5.5. **Check-in needed (art).**
- Questions to ask upfront, with a mock-up page showing 2–3 tables (warm wood, cork board, cutting mat): which table, bunting colours, and whether the title becomes cut-paper letters.
- Then replace the navy background with the chosen surface (an SVG-noise texture like the felt), add scraps around the board on laptops and TVs only (pencil, buttons, paper bits, tape; not tappable, hidden on phones), bunting along the top and the new title. Re-check contrast with axe-core and keep every target at least 48px.
- Start prompt: "Read CLAUDE.md, PLAN.md and NEXT.md. Do stage V4. Ask the big-change questions in one batch first (with a mock-up page), then build, test with the headless check and a Playwright run, update NEXT.md, commit and push to main."

**Later ideas (each needs a check-in):** an Easy level or two for the start of the map (the new rating says none of the 15 are Easy), and a list of puzzles you've made or been sent.

**Any time: wording tweaks.** Suggested model: Haiku 5.5 (small, mechanical edits). Tell it which texts from "Proposed" to change.

## Simulation rules
- The treat has a position and a heading (down, left, right or up). On each tick it moves one cell.
- Empty cell: heading becomes down (gravity). The exception is just after a spring, when the treat keeps going up for 2 cells.
- Chute →: heading becomes right. Chute ←: heading becomes left.
- Spring: heading becomes up for 2 cells, then the treat falls again (straight back onto the spring, if nothing else happens).
- Parts only work when entered from above. Moving into a part sideways or upwards stops the treat in its current cell (`bumped` in the result).
- Trampoline → / ←: up 2, then 2 sideways, then falls (jumps a wall up to 2 tall).
- Fan → / ←: wind in the 3 cells in front (stopped by walls, closed doors, parts and the edge). A treat that would fall in the wind, or that drops onto the fan, is blown sideways instead.
- Belt → / ←: solid. If the cell below the treat is a belt, the treat moves along instead of falling. Moving into a belt always bumps.
- Switch: dropping onto it opens every door (`G`) and the treat keeps falling. Closed doors are like walls (`reason: "door"`).
- Order each tick: part in this cell (chute, fan, spring, trampoline) → rising after a bounce → the trampoline's sideways hop → otherwise falling, unless it's riding a belt or in the wind.
- A wall or the board edge in its path: the treat stops ("so close!").
- Bowl (entered from any side): win.
- Exit hole `E` (relay sections, bottom row; entered from any side): `outcome: "exit"`, the treat goes on to the next section's `D` in the same column.
- `?` (pick-the-bowl levels): a bowl spot. `withBowl(level, x, y)` makes the picked one the bowl and the rest empty before simulating.
- A stopped result also says why: `reason` is "edge", "wall", "door" or "bump".
- Safety cap of 200 ticks, which ends in "it's going round in circles!"
- **The workshop (stage 7):** the same rules on a fixed 8×6 board with any number of bowls (`B`). Reaching any bowl wins. A made puzzle is rated by the fewest parts any answer needs: 1–2 easy, 3–4 medium, 5+ tricky, one step harder if every fewest-parts answer needs 2+ tricky kinds. Check fails if the maker's parts don't reach a bowl, or if the treat reaches one with no parts.
- Levels are stored as data: `{ name, intro?, grid: [...strings], trays: { p1: {chuteR:2, chuteL:1}, p2: {spring:1} }, solution: [{x, y, part}] }` (1 player merges the trays). Relay sections: `{ name, grid, tray: {...}, solution }`. Parts can only go on empty `.` cells.
- Design note: the treat moves one column per chute and must drop one row between chutes. To force the spring, put the bowl under a roof, two rows above the spring, with walls so a chute can't feed it from the side.
