# starbase-builder

A browser game about running real SpaceX hardware. You build and test Starship prototypes at Starbase in Texas, fly to orbit, and then choose where the program goes next.

![Starbase Builder, live map with Land and Inspector](design-docs/images/readme-hero.png)

## How to play

Open `index.html` in any modern browser. There is no build step and no external network dependency (the page loads local optional map data from `geo-land.js` and `countries.js`, and runs cleanly without them). Open `index.html?test` for the same starting yard with faster days (test runs are not saved).

Buy steel and land plots on the left panel, build a prototype at Starfactory, roll it to Mid Bay, and move it out to the Orbital Pad. On the pad, you run a cryo proof, a tanking test, and a static fire before attempting a hop.

Each serial number (SN) tracks four hardware ratings in real units:
- **Tank:** burst pressure in bar (5.5 bar target for hoppers, 6.5 bar for tank SNs).
- **Plumbing:** methane leak rate in kg/min (lower is better).
- **Raptor:** sea-level thrust in kN, plus 180 to 240 seconds of engine life through the Starfactory Raptor Program.
- **Landing:** maximum touchdown speed the legs can survive in m/s.

Damage from hard landings or missed fires can be repaired in Mid Bay, while fatigue stays for the life of the vehicle. Every test teaches the Starfactory card so the next SN leaves the hall stronger. Hoppers fly 25 m and 50 m hops. Once the 150 m permit is open (after a soft 50 m hop) and the factory card clears all four targets, Starfactory builds the full-width tank shape for 150 m hops. A soft 150 m tank landing unlocks High Bay and the 3-Raptor 10 km nose prototype, adding flight-only header-tank pressure and 2-of-3 Raptor relight ratings. The same landing opens Mega Bay and the Super Heavy Booster (33 Raptors) line, which shares Starfactory's one build slot with the nose line. Landing a 10 km nose prototype softly adds the full-scale Ship (6 Raptors) line. Both stages qualify through progressive static fires, and the booster's 14- and 33-engine fires need the launch mount (Orbital Pad level 3). Every repeated build, bay check, and long repair gets faster as the program earns Experience.

Goals, Wiki, and Fleet are always one click away. The Wiki reads live numbers straight from the game, with **In real life** notes wherever the game simplifies real hardware to keep a session quick.

## Status

**Live release:** `0.26.1-polish` (Phase 0 frozen; next up: Phase 1 `1.0.0-recovery` and `1.1.0-catch`).

- **Phase 0 balance, UX freeze, open-ended progression, and softlock fix (`0.26.1-polish`):** Playtest-driven closeout of Phase 0. Fixes the Day-96 Tank SN / 50 m permit softlock (`nextShape()` requires `permit >= 150`; existing Tank SN saves at `permit < 150` can fly 50 m cleanly, with `hop_tank` tracked via `v.hops150`). Replaces artificial per-height probability ceilings with one unified S-curve (`0.96 + mfgData * 0.001`) against escalating hardware gates (`1487 / 1525 / 1565 / 1590 kN`, `1.10 / 0.80 / 0.55 / 0.40 kg/min`, `1.6 / 2.0 / 2.5 / 3.0 m/s`), and removes the hard stop in `teach()` so every test keeps advancing cards up to physical bounds (`1950 kN` Hopper/Tank, `2350 kN` Nose/Stage, `0.30 s` relight). Redesigns Starfactory (`Build | R&D`) and Orbital Pad (`Ops | Upgrades`) into compact 2-tab Inspectors with an amber Pad L1 warning before multi-engine builds, adds building and modal hotkeys (`1`–`5`, `P`, `F`, `G`) with keycap badges on Land, adds named goal/milestone log lines (routed cleanly to `Logs → Economy`), non-blocking stacking funding toasts, and Program Hub → Goals payout badges + Company Milestones strip, and smooths the post-150 m expansion cash crunch (`m150` grant `140` at Medium, `hop_50` goal `60`).

- **Full-stack launch to orbit, Water Deluge, Hot-Staging Ring, and Phase 0 Complete (`0.26.0-orbit`):** Completes the Phase 0 R&D-to-orbit arc. Adds the **Water Deluge** steel plate and pumps on the Orbital Pad (`70 steel`, `5 days`, empty pad, `+0/day` upkeep, `40 money` goal; launching Flight 1 without it adds a surfaced `−0.25` Liftoff reliability penalty, tears up the launch mount for 6 visible repair days, and locks further full-stack launches until built) and the **Hot-Staging Ring** in Starfactory (`40 steel`, `3 days`, `30 money` goal; raises stage separation from a `45%` mechanical baseline to an S-curve with `+0.35` ring bonus). Adds a 7-day waiting-stack readiness window after WDR (`Ready · N d left`, re-qualified by a 1-day partial fill with zero extra data), a 5-phase **Full-Stack Flight Watch** (`T-10` → `Liftoff` → `Max-Q` → `Hot-Stage` → `Orbit`, with one-click `Space` skip, honest zero-leak odds intervals, and 5-day stand-down on loss), **Orbit Cards** and `Orbited` Past SN tracking in the Program Hub, and the celebratory **Phase 0 Complete** summary screen (`200 money` cadence-scaled goal, Run Report export, and Keep Playing).

- **Compact Rocket Window & unified Program Hub (`0.25.3-program-ui`):** Redesigned the Rocket Window into a `940 px` Blueprint Cockpit (left cutaway/specs/Retire-Burst rail beside a 5-column Parts Matrix with en-dash spans, inline cost tags, zero sub-row bloat, and no Refurb bait on healthy >50%-life Raptors) so 9-row 3-Raptor nose SNs fit `1280×800` cleanly. Consolidated Fleet, Goals, Experience, and Logs into one fixed-frame 5-tab **Program Hub** (`Fleet · Progression · Goals · Experience · Logs`) with an honest, zero-leak inline SVG **SN-to-SN Progression Graph**, visual Cash Ledger spend bar, category filters, and live search. Non-stage `Test to burst` now awards `+8` tank manufacturing data.

- **Defect Check & Rework, costly repairs, Condition bars, Raptor Program, and Run Export (`0.25.2-hardware`):** Replaced hidden Shop Refurb with a clear Check → Defect / Low margin → Rework flow (separate Rework and Repair buttons), dropped the word "gate" from player-facing UI and Wiki, added proportional steel + money costs to all post-test damage repairs, replaced the blank Health bar with a 3-tone Condition bar (green usable, red repairable, amber permanent fatigue, starting at 100%), moved Raptor upgrades into a 4-step Starfactory Raptor Program (`1.0 → 1.1 → 1.2 → 2.0`, 180–240 s life), widened factory manufacturing spreads with mature residual floors and clamped Check 1/2 bands so QA checks matter on high-stakes vehicles and contracts, fixed strong SNs teaching unfinished factory cards, and added a lean Logs & Run Export modal (reconciled Cash Ledger, dated run log, Copy report / Download `.txt`, plus Copy run report on Out of money).

- **Active-job clock, yard timers, weather fronts, cadence bonus, and animation skips (`0.25.1-pacing`):** Days auto-advance whenever jobs are active (`1.2 s/day`) and auto-pause on finished events or open modals. Five concurrent tracks (Starfactory, Site Crew, Bays, Transporter, Orbital Pad) run in parallel in a clickable Active Queue. Plots, bay slots, tank upgrades, and Pad L2 take Site Crew days; rollouts take 1–2 days; seeded Gulf weather fronts replace the 10-day cycle; flight and milestone payouts add a 60% floor + 40% decaying cadence bonus; all animations support one-click Skip animation (`Space`) or `Anim: 1x / 3x / Off`, bay jobs started inside the Rocket Window tick live, and the top bar groups time controls on the right with Flight Planner on the Orbital Pad and top-left Range readout.

- **Tower, stacking, and the full wet dress rehearsal (`0.25.0-stack`):** A passed Ship and a passed booster open Orbital Pad level 4, the tower (`150 steel`, `8 days`, empty pad, pad closed while it goes up, `60 money` goal, `+1/day`). Stack and destack are pad actions. A partial fill, then a full wet dress rehearsal, qualify the stack; a burst on the full rehearsal loses the whole load.

- **Serial comparison, wear, and fleet records (`0.24.2-serial-comparison-and-wear`):** Starfactory compares each new SN with the last one on its line (better, worse, or the same per part, in units with percent) and says what the next step still needs from the card and which test teaches it. The rocket window shows Base, Current, and Wear per part instead of gates; a part known to be short stays red with a tooltip naming the flight. The Fleet window has Active, Past SNs, and Records tabs, with a service record per SN: timeline, parts, what it taught the factory, and what it cost.

- **Turn-based days and program budget (`0.24.1-turn-based-economy`):** Days move only on End day, Skip, or a pad action, with one pad action per day. The program pays daily overhead (crew, High Bay, Mega Bay, the launch mount, and every extra rocket parked in a bay), rollout and tanking cost money, bay checks are cheaper, and a weather scrub spends the pad's day, with a range fee when you ignored an amber or red forecast. New game offers Easy, Medium, and Hard starting budgets (450 / 350 / 250); milestones release funding and raise the monthly budget. Before Day 30 payroll is only late; after that, running out of money ends the run unless you keep going in debt (1% a day, credit down to −250, no expansion while below 0). Bays now say slot instead of berth.

- **Booster development and process learning (`0.24.0-booster`):** Super Heavy and Mega Bay open at the soft 150 m tank landing, and Starfactory's Booster tab shares the one build slot with the nose line, then the Ship line. The Orbital Pad gets level 3, the launch mount (`80 steel`, `6 days`, empty pad, pad closed while it goes up, `50 money` goal); booster fires at 14 and 33 engines need it, and a booster can wait in Mega Bay with its cleared fires. Builds, bay checks, and repairs of 1.5 days or more learn: each doubling of Experience cuts 15% off, down to a floor, and a real test miss adds one extra Experience to the line that built the vehicle. Scrubs teach nothing. A new Program tab in Goals and a Process learning Wiki page show it.

- **Separate Ship & Booster stages, Mega Bay, progressive fires & dry-mass kits (`0.23.0-stages`):** Landing a 10 km nose SN softly unlocks Mega Bay (`90 steel`, plot `(14, 14)`, 1–2 berths) and switches Starfactory to a 2-tab line for Ship (`Ship 1`, 6 Raptors, `50 steel`, `14–18 days`, High Bay) and Super Heavy Booster (`SH 1`, 33 Raptors, `75 steel`, `16–22 days`, Mega Bay). Neither stage hops. Boosters step through progressive `3 → 7 → 14 → 33` engine static fires on Pad level 2 (paying `60 money` at 14 engines and `180 money` to pass at 33 engines), while Ships qualify on a 6-engine fire (`120 money`, with an optional 3-engine warmup). Inside High Bay or Mega Bay, reversible dry-mass kits (`+0.4 bar` Tank, `−0.10 kg/min` Plumbing, `+40 kN` Thrust, `+0.4 m/s` Structure) trade LEO payload reserve for margin on that stage.

- **High Bay, 3-Raptor 10 km nose SN, Flight Planner & GO Call (`0.22.0-nose`):** Landing a tank SN softly at 150 m unlocks High Bay (60 steel, 1–2 berths) and 3-Raptor nose prototypes (40 steel, 12–16 days, 120,000 kg dry) for 10 km belly-flop, flip, and landing-burn flights. Adds two flight-only readings (header-tank pressure and independent 2-of-3 Raptor relight), a 7-day Flight Planner across all flights with shrinking wind forecast error bands (`±6` down to `±2 kn` from 50 m onward) and a manual GO/Scrub call, a 5-day range stand-down on lost vehicles, Save v2 with automatic v1 migration, and a 17-item Builder Critic hardening pass.

- **Fixes and repo sync (`0.21.1-fixes`):** Restored the sand and scrub terrain patches on the Gulf coast map, fixed the static fire preview so untested thrust is never leaked before a burn, made pad-limit overrides (such as Raptor 2 on Pad level 1) display 0% odds honestly, fixed `?test` shape overrides in `__sb.startBuild`, moved `countries.js` out of `design-docs/` to the repo root, and synced the roadmap, `AGENTS.md`, `site-objects-design.html`, and `learning-guide.html` with live rules.

- **Shop, S-curve odds, and Mid Bay refurb:** Early SNs leave Starfactory with wider manufacturing spread that shrinks as you collect manufacturing data. Mid Bay Checks return wider bands and unlock a one-time priced Shop Refurb (10–18 money, 2–4 days) on weak builds. Cryo proof, tanking, static fire, and hop altitude buttons all display honest probability intervals derived solely from player-known readings, using a non-linear S-curve where risk drops steeply past the target.
- **SN record:** The Fleet window now shows active vehicles alongside a full history of retired and scrapped SNs, with clickable read-only sheets.
- **Propellant and checks:** Load methane and Load LOX fill the ground tanks for 6 money each. Static fires and hops move fuel onto the rocket. Vent dumps leftover fuel without returning it to the ground tanks, and Return to Mid Bay stays locked until the rocket is empty. Mid Bay checks take 3 days and 20 money, and show when the bay frees up.
- **Goals and reviews:** The first soft 150 m landing pays 60, and a second soft landing on that same tank SN pays 80. Program reviews pay 12 money per clean test every 30 days.
- **Self-contained file:** All CSS now lives inside `index.html` with no external CDN, and dead UI and map paths are removed.

## Roadmap

The full version table lives in [`wiki/roadmap.html`](wiki/roadmap.html).

1. **Phase 0 (Starbase):** Starship development in Texas up to orbit: Raptor and methane, pad tests, four measurable systems, low hops, the tank hop, the shop and hop chance, the 10 km nose prototype, separate ship and booster stages, full stack, Water Deluge, Hot-Staging Ring, and orbital flight.
2. **Phase 1 (Recovery and catch):** Bring the booster back, catch it with the tower, inspect and refurbish it, and raise the factory rate.
3. **Branch choice (any order):** Starlink satellites, the Moon and Mars (starting with an orbital depot), or the Falcon story at its real sites (California, Kwajalein, Cape Canaveral, Vandenberg, and 39A).
4. **Later chapters:** Compute, yard expansion, longer flights, artwork and sound, and a multi-site fleet desk.

**Next:** Phase 1 (`1.0.0-recovery`, `1.1.0-catch`, `1.5.0-components`).

**Future feature:** more difficulty dials beyond the starting budget, set by the mode one at a time: daily overhead, interest and the debt limit, weather and forecast error, part build spread, failure risk, and Experience gain.

## How it is built

Tiago runs the project and is the only one who tests in the browser, commits, and ships. AI collaborators help with design, critique, implementation, and research. The game stays a single HTML file, versioned as `N.x.y-codename`.

## Repo map

- [`VERSION`](VERSION): live release label
- [`AGENTS.md`](AGENTS.md): writing style, realism rules, and shipping workflow
- [`IMPLEMENTATION_LOG.md`](IMPLEMENTATION_LOG.md): shipped history by version
- [`wiki/home.html`](wiki/home.html): the project wiki, start here
  - [`wiki/buildings.html`](wiki/buildings.html), [`wiki/vehicles.html`](wiki/vehicles.html), [`wiki/mechanics.html`](wiki/mechanics.html): how the game works now
  - [`wiki/history.html`](wiki/history.html): the Field guide, the real SpaceX story behind each rule
  - [`wiki/roadmap.html`](wiki/roadmap.html): version table and backlog notes
- [`design-docs/`](design-docs/): one design page per version, early studies, the version template, and images
- [`archive/`](archive/): frozen snapshots of past releases
