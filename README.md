# SPYder Web

A single-entry lineup builder for DraftKings NFL Spy contests. Pick a quarterback the field is passing on and the web spins lineups around him. Each lineup gets a 0-100 fit score against nine build rules, and the rules are penalties, not blocks.

- Runs entirely in your browser. A CSV you load is never uploaded.
- The built-in slate is an early-week snapshot. Check inactives before lock.
- You can load your own projections: name, position, team, salary and projection columns. Ownership and opponent are optional.

## Hosting

One static page (`index.html`) served by GitHub Pages. No build step here; the page is built in the Longshot repo under `tools/spyder_web/`.

Not affiliated with DraftKings.
