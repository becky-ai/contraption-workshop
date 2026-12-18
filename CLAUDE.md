# Contraption Workshop

A collaborative family puzzle game. Read PLAN.md for the design and NEXT.md for where we are.

- Single file: everything is in `index.html`. No build step, framework, network calls, tracking or analytics.
- Never put family names or any personal details in the code or repo. Names are entered at first launch and kept in `localStorage`.
- Original art and characters only (papercraft style). Don't use any film, toy or brand characters or logos (no Star Wars, Lego, Disney, etc.).
- Collaborative: no player-vs-player scores, no knock-outs, no fail state.
- Work in small steps. Each session ends with a working game and an updated NEXT.md (where we stopped and the next small step).
- Keep the level simulation deterministic and testable without the UI (a pure function from level and placed parts to a list of ticks). Check each level's known solution reaches the bowl.
- It must work on iPad/tablet, phones and a laptop cast to the TV, with large tap targets (at least 48px).
- Sound is off by default.

## How we work (the user stays in control)
- **The user picks the step.** NEXT.md lists a few candidate next steps. If the user hasn't named one, show the list and ask which to do. Don't pick yourself, and don't treat "do the next step" as permission to choose a different one.
- **Check in before design choices.** Before deciding anything the family will see or feel, stop and ask: colours, wording and messages, level layouts, how parts behave, new parts, art and characters. Give 2–3 concrete options (a mock-up page or screenshots where it helps). Purely technical choices (code structure, tests) don't need a check-in.
- If doing the step turns up a design problem (e.g. a level can't be solved under the rules), explain it and offer options rather than quietly redesigning.
- **Commit straight to `main`** and push it at the end of each session (the user has approved this).
