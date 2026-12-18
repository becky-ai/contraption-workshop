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
