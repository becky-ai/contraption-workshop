# Munchamajig

A collaborative family puzzle game. Read PLAN.md for the design and NEXT.md for where we are.

- One self-contained HTML file per game, plus `index.html` as the hub (the series plan is in PLAN.md; until stage S0 is done, the game is still `index.html`). Use relative links only (GitHub Pages serves it under a sub-path). Games share players, companions and settings through the existing prefixed `localStorage` keys. No build step, framework, network calls, tracking or analytics.
- Never put family names or any personal details in the code or repo. Names are entered at first launch and kept in `localStorage`.
- Original art and characters only (papercraft style). Don't use any film, toy or brand characters or logos (no Star Wars, Lego, Disney, etc.).
- Collaborative: no player-vs-player scores, no knock-outs, no fail state.
- Work in small steps. Each session ends with a working game and an updated NEXT.md (where we stopped and the next small step).
- Keep the level simulation deterministic and testable without the UI (a pure function from level and placed parts to a list of ticks). Check each level's known solution reaches the bowl.
- It must work on iPad/tablet, phones and a laptop cast to the TV, with large tap targets (at least 48px).
- Sound is off by default.

## How we work (the user stays in control of the big things)
- **Stages.** NEXT.md lists numbered stages, each with a start prompt and a suggested model. The user starts a fresh session per stage. Do the stage you're asked for (normally the next one), then update NEXT.md, commit and push.
- **Decide small design choices yourself:** wording and messages, colours, layouts, level designs, small UI behaviour. Follow the existing style, and log each choice under "Proposed (user may tweak)" in NEXT.md so the user can change it later.
- **Check in only for big changes:** new parts or changes to how parts behave, new modes or rules, art and characters. Ask everything upfront in one batch with concrete options (a mock-up where it helps), then carry on without stopping again.
- If doing the step turns up a design problem (e.g. a level can't be solved under the rules), explain it and offer options rather than quietly redesigning.
- **Commit straight to `main`** and push it at the end of each session (the user has approved this).
