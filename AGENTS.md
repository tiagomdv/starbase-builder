# AGENTS.md (starbase-builder)

**Repository:** https://github.com/tiagomdv/starbase-builder  
**Role:** Coding collaborator. Tiago (`tiagomdv`) is the Project Manager and final decision-maker.

Read this file at the start of any session that designs, implements, versions, or opens a pull request.

## How we write

Use one clear, natural voice across chat, UI labels, design docs, logs, commits, and pull requests. Write the way a person actually speaks and reads: no corporate filler, no AI buzzwords, no em-dash piles, and no choppy walls of five-word sentences.

Keep prose direct and active. Say who does what ("The pad holds the rocket" rather than "The rocket is held by the pad"), stay in the present tense, and use numerals for counts, days, and costs. Vary sentence length naturally so paragraphs flow cleanly when read aloud.

Name buttons, buildings, and files exactly as they appear on screen: Starfactory, Mid Bay, Orbital Pad, `index.html`. When a technical term is needed, explain it once in plain English the first time it shows up. Thrust, specific impulse, and pad level are fine once introduced; stacks of unexplained abbreviations are not.

In the game UI, labels say what the player can do or what just happened ("Static fire", "Raptor needs 1555 kN"). Skip filler words like "simply", "just", "easily", or "obviously", and avoid slogans, exclamation marks, or jokes in place of facts. When something fails, name the exact part that fell short.

Use tables only for real comparisons (like two vehicles or two design options side by side). If a couple of clear sentences do the job, skip the table.

## Realism

Keep the hardware honest. If a real pad would only scrub, the game scrubs and never invents damage, a refurb, or a lost rocket.

A closed range or a short ground tank cannot light a burn. The attempt may run, and the log names every short item rather than stopping at the first check. The rocket keeps its condition and stays where it is.

A burn that actually lights can fail. A short engine or a short pad can damage the vehicle and send it back to Mid Bay. A flight that leaves the pad can be lost; a scrub cannot.

Do not invent hidden rolls or arbitrary punishments. Since `0.21.0-shop`, pad tests (cryo proof, tanking, static fire) and hop altitude buttons all show a visible success chance (or an honest interval when hardware is still unproven) before you commit, derived strictly from player-known readings and factory manufacturing data. A scrub is never a chance roll, never spends odds, and never damages hardware. Firing an engine above the pad thrust limit shows 0% odds and always misses on the pad. Since `0.22.0-nose`, wind forecasts from 50 m onward carry a shrinking seeded error band (±6 to ±2 kn) without leaking real wind before the manual GO/Scrub call, and lost vehicles trigger a visible 5-day range stand-down. Since `0.23.0-stages`, a soft 10 km landing splits Starfactory into separate Ship (High Bay) and Super Heavy Booster (Mega Bay) lines with progressive multi-engine static fires and reversible dry-mass kits. Every other number on screen is a real physical quantity: pressure, leak rate, thrust, mass, wind, days, burns, or engine life.

Explain changes by what the player actually sees on screen (the number on the panel, the rocket on the pad, the days the bay is busy). Code comments should be one plain sentence explaining why.

## Core rules

1. **One feature at a time.** Do not bundle unrelated features in one session unless Tiago explicitly scopes them together.
2. **Human ships.** Only Tiago commits, pushes, and merges. Never push code or open a PR unless asked in that session.
3. **Human tests.** Browser verification by Tiago is required before a version counts as shipped.
4. **AI implements.** Collaborators may write full feature slices into `index.html` and approved files for Tiago to review and test.
5. **Respect phase scope.** Keep every change inside the current roadmap row.

**PR note:** Every pull request description must confirm that Tiago reviewed and tested the changes (for code PRs) and requested the PR.

## File discipline

Start simple and accumulate fidelity over time. Do not over-engineer early visuals or introduce build tools, frameworks, or separate `.js` or `.css` files without explicit approval.

Approved repo structure:
- `VERSION`: one-line live release label
- `README.md`, `AGENTS.md`, `FUTURE_FEATURES.md`, `IMPLEMENTATION_LOG.md`
- `index.html`: single-file live game (with inline CSS)
- `geo-land.js`, `countries.js`: optional local coastline and border data loaded by `index.html` (the game still runs cleanly if either file is absent)
- `archive/` and `archive/MANIFEST.md`: frozen snapshots (never edit archived HTML files in place)
- `design-docs/`: HTML-only design artifacts (never `.md` and no live game scripts)

Keep personal or real financial data out of the repository.

## Versioning ritual

Versions follow `N.x.y-codename`, where `N` is the phase number (`0.x` = Phase 0 Starbase, `1.x` = Phase 1 Recovery and catch, and so on).

Before shipping a change to `index.html`:
1. Copy the previous `index.html` into `archive/index-<prev-version>.html`.
2. Update `VERSION`.
3. Update the version label in `index.html` and `README.md`.
4. Add a row to `archive/MANIFEST.md`.
5. Append one new section to `IMPLEMENTATION_LOG.md`.
6. Tag `v<version>` after merge if Tiago wants tags.

Small docs-only edits do not need a version bump unless they mark a milestone.

## Design pages

Design docs in `design-docs/` are always browser-readable `.html` files (`<version>-<codename>-design.html`).

Keep them visual and concise. Show the options side by side, state what is locked, and explain how to pick. Do the research before drawing, and do not dump raw research notes onto the page. Each option must be a genuinely distinct layout or composition, not the same column with a tweaked button. Keep prices and rules identical across options unless the row specifically tests a rule change.

## Project focus

Starbase Builder is a compact, finishable space-program game where depth comes from honest hardware and testing loops: build, inspect, test on the pad, fly, learn from failure, and build the next vehicle better.

Phase 0 covers Starship development at Starbase in Texas up to orbit. Shipped slices `0.1.0` through `0.11.0` used a Falcon 1 stand-in; from `0.12.0-raptor` onward, Phase 0 follows Starship prototypes. The live release is `0.23.0-stages`, and the next open Phase 0 row is `0.24.0-stack`.

| Phase | Name | Focus |
|-------|------|-------|
| 0 | Starbase | Raptor and methane, pad tests, four measurable systems, hopper and tank hops, tidy pass, shop and hop chance, 10 km nose article in High Bay, ship and booster stages, full stack, suborbital test, orbit, then tracking, art, and final motion |
| 1 | Recovery and catch | Booster return, tower catch, refurb with defect checks, factory rate |
| 2 | Starlink | Own satellite launches (branch choice after Phase 1) |
| 3 | Moon and Mars | Orbital depot, Moon site, Mars site (branch choice; requires catch) |
| 4 | Falcon history | California factory, Falcon 1 at Kwajalein, Falcon 9 at SLC-40, Vandenberg, 39A, Falcon Heavy (branch choice) |
| 5 | Compute | xAI data center competing for steel and power |
| 6 | Yard | Land, workforce, housing, one-time payments, inland test stand, tank farm, wetlands, town |
| 7 | Longer flights | Contract ladder, heatshield and flight computer, full flight watch |
| 8 | Picture and record | Vehicle art, plumes, lesson visuals, sound, save slots |
| 9 | Fleet desk | Managing multiple rockets and sites live from one desk |

Sites accumulate: Earth Starbase stays vital even after outer bases unlock.

## Building and object record

`design-docs/site-objects-design.html` is the single source of truth for buildings (Starfactory, Mid Bay, Orbital Pad, and later sites) and the parts that come with each one. Whenever a part is added, dropped, renamed, or locked, update that page in the same pass with one part per line (name, location, job). Do not open a second object list or edit closed field docs.

## Log file rules

- **`IMPLEMENTATION_LOG.md`** records what shipped, with **one section per `VERSION`**. Update the open section while working on a version; append a new section when a new version ships. Do not rewrite past shipped sections except to fix factual typos.
- **`FUTURE_FEATURES.md`** is the active backlog only. Remove items once shipped or dropped, and append new out-of-scope ideas there so the current session stays focused.

## What to avoid

- Adding complex art or Grok Imagine assets before the playable loop is solid.
- Building Moon/Mars systems before Earth Starbase feels great.
- Splitting `index.html` or adding build tools without approval.
- Pushing or opening PRs without Tiago's request.
- Creating multiple log sections for the same version or rewriting old shipped logs.
- Writing robotic AI filler, jargon stacks, or choppy telegram paragraphs.
