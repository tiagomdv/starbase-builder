# starbase-builder

A browser game about running real SpaceX hardware. You build and test Starship prototypes at Starbase in Texas, fly to orbit, and then choose where the program goes next.

![Starbase Builder, live map with Land and Inspector](design-docs/images/readme-hero.png)

## How to play

Open `index.html` in any modern browser. There is no build step and no external network dependency (the page loads local optional map data from `geo-land.js` and `countries.js`, and runs cleanly without them). Open `index.html?test` for the same starting yard with faster days (test runs are not saved).

Buy steel and land plots on the left panel, build a prototype at Starfactory, roll it to Mid Bay, and move it out to the Orbital Pad. On the pad, you run a cryo proof, a tanking test, and a static fire before attempting a hop.

Each serial number (SN) tracks four hardware ratings in real units:
- **Tank:** burst pressure in bar (5.5 bar gate for hoppers, 6.5 bar for tank SNs).
- **Plumbing:** methane leak rate in kg/min (lower is better).
- **Raptor:** sea-level thrust in kN, plus 180 seconds of engine life.
- **Landing:** maximum touchdown speed the legs can survive in m/s.

Damage from hard landings or missed fires can be repaired in Mid Bay, while fatigue stays for the life of the vehicle. Every test teaches the Starfactory card so the next SN leaves the hall stronger. Hoppers fly 25 m and 50 m hops. Once the 50 m permit is open and the factory card clears all four targets, Starfactory builds the full-width tank shape for 150 m hops.

Goals, Wiki, and Fleet are always one click away. The Wiki reads live numbers straight from the game, with **In real life** notes wherever the game simplifies real hardware to keep a session quick.

## Status

**Live release:** `0.22.0-nose` (next up: `0.23.0-stages`).

- **High Bay and the nose article (`0.22.0-nose`):** A soft 150 m tank landing opens the High Bay. The nose SN has three Raptors and flies once, to 10 km, where the header tank and a 2-of-3 relight decide the landing. Every flight now goes through the Flight Planner and a manual GO call, with a wind forecast that tightens as the day gets close. A lost article closes the range for 5 days.

- **Fixes and repo sync (`0.21.1-fixes`):** Restored the sand and scrub terrain patches on the Gulf coast map, fixed the static fire preview so untested thrust is never leaked before a burn, made pad-limit overrides (such as Raptor 2 on Pad level 1) display 0% odds honestly, fixed `?test` shape overrides in `__sb.startBuild`, moved `countries.js` out of `design-docs/` to the repo root, and synced the roadmap, `AGENTS.md`, `site-objects-design.html`, and `learning-guide.html` with live rules.

- **Shop, S-curve odds, and Mid Bay refurb:** Early SNs leave Starfactory with wider manufacturing spread that shrinks as you collect manufacturing data. Mid Bay Checks return wider bands and unlock a one-time priced Shop Refurb (10–18 money, 2–4 days) on weak builds. Cryo proof, tanking, static fire, and hop altitude buttons all display honest probability intervals derived solely from player-known readings, using a non-linear S-curve where risk drops steeply past the target.
- **SN record:** The Fleet window now shows active vehicles alongside a full history of retired and scrapped SNs, with clickable read-only sheets.
- **Propellant and checks:** Load methane and Load LOX fill the ground tanks for 6 money each. Static fires and hops move fuel onto the rocket. Vent dumps leftover fuel without returning it to the ground tanks, and Return to Mid Bay stays locked until the rocket is empty. Mid Bay checks take 3 days and 20 money, and show when the bay frees up.
- **Goals and reviews:** The first soft 150 m landing pays 60, and a second soft landing on that same tank SN pays 80. Program reviews pay 12 money per clean test every 30 days.
- **Self-contained file:** All CSS now lives inside `index.html` with no external CDN, and dead UI and map paths are removed.

## Roadmap

The full version table lives in [`design-docs/program-roadmap-design.html`](design-docs/program-roadmap-design.html).

1. **Phase 0 (Starbase):** Starship development in Texas up to orbit: Raptor and methane, pad tests, four measurable systems, low hops, the tank hop, the shop and hop chance, the 10 km nose article, separate ship and booster stages, full stack, suborbital flight, and orbit.
2. **Phase 1 (Recovery and catch):** Bring the booster back, catch it with the tower, inspect and refurbish it, and raise the factory rate.
3. **Branch choice (any order):** Starlink satellites, the Moon and Mars (starting with an orbital depot), or the Falcon story at its real sites (California, Kwajalein, Cape Canaveral, Vandenberg, and 39A).
4. **Later chapters:** Compute, yard expansion, longer flights, artwork and sound, and a multi-site fleet desk.

## How it is built

Tiago runs the project and is the only one who tests in the browser, commits, and ships. AI collaborators help with design, critique, implementation, and research. The game stays a single HTML file, versioned as `N.x.y-codename`.

## Repo map

- [`VERSION`](VERSION): live release label
- [`AGENTS.md`](AGENTS.md): writing style, realism rules, and shipping workflow
- [`FUTURE_FEATURES.md`](FUTURE_FEATURES.md): active backlog and open design notes
- [`IMPLEMENTATION_LOG.md`](IMPLEMENTATION_LOG.md): shipped history by version
- [`design-docs/program-roadmap-design.html`](design-docs/program-roadmap-design.html): master version table
- [`design-docs/learning-guide.html`](design-docs/learning-guide.html): technical lessons
- [`archive/`](archive/): frozen snapshots of past releases
