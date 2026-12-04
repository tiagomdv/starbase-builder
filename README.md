# starbase-builder

A browser game where you run SpaceX hardware for real. You develop Starship at Starbase in Texas, fly it to orbit, then choose where the story goes next.

![Starbase Builder, live map with Land and Inspector](design-docs/images/readme-hero.png)

## Play it

Open `index.html` in a browser. There is no build step. Open `index.html?test` for the same start with fast days. That start is not saved.

## How to play

Buy steel and plots on Land. Build a hopper at Starfactory. Roll it to Mid Bay, then roll it to the Orbital Pad. Run a cryo proof, a tanking run, and a static fire. A hopper flies 25 m and then 50 m as the permits open. The factory builds the tank shape once its card meets the targets, and that shape flies 150 m only. A hop rolls back for a 1 day inspection. Four systems wear: the tank, the plumbing, the Raptor, and the landing legs. Goals, Wiki, and Fleet sit on the screen. The Wiki reads the live numbers, and a note says In real life when the game and the sources differ.

## What's real

The sites, the engines, and the propellants follow real SpaceX hardware. The game simplifies some steps so a session stays short. Those shortcuts sit in the Wiki under In real life notes.

## Status

Live release: `0.20.2-load`. Next play row: `0.20.3-tidy`. Every SN has four systems with real units: the tank in bar, the plumbing leak in kg per minute, the Raptor in kN with its seconds of life, and the landing rating in m/s. Each has a built rating, damage that a bay repair fixes, and fatigue that stays. The cryo proof pressurizes to 5.5 bar for a hopper and 6.5 bar for the tank shape. A tank that holds writes a floor, and a tank under the gate bursts and is scrap. The tanking run writes the leak, the static fire writes the thrust, and a landing writes the landing rating. A hop reads lift-off, the burn, and the landing, each against fixed gates shown before flight. The hopper flies 25 m and 50 m. The tank shape flies 150 m only. A soft landing at the highest open height earns the next permit. Every test teaches the factory card by half the shortfall, within a cap. The factory picks the next shape: a tank once the card meets 6.8 bar, 0.4 kg per minute, 1564 kN, and 2.7 m/s, and the 50 m permit is open. A soft hopper earns the title Starhopper, as in SN1 Starhopper. Load methane and Load LOX fill the ground tanks for 6 money. A hop or a static fire moves that load onto the rocket. Vent dumps what the rocket still holds, and the ground tanks do not gain it. Return to Mid Bay stays off while that load is aboard. Mid Bay checks one system in 3 days for 20 money, and the card says the bay frees in 3 days. The first soft 150 m landing pays 60. The second soft landing of that same tank pays 80. Mid Bay still repairs damage, retires a rocket for 7 steel, and can test a tank to burst. The review pays 12 money for each clean test every 30 days. The cryo proof, the tanking run, and the static fire stay on the pad.

## Where it's headed

The full build map is [`design-docs/program-roadmap-design.html`](design-docs/program-roadmap-design.html).

1. **Phase 0 · Starbase.** Starship development in Texas up to orbit: Raptor and methane, prototype tests, defects, the rocket window, a bay check, four systems you measure, the hopper, the tank hop, a tidy of that yard, a shop that raises the hop chance, the 10 km nose article, a ship and a booster, the stack, a suborbital test, then orbit.
2. **Phase 1 · Recovery and catch.** Bring the booster home, catch it with the tower, inspect and refurbish it, then raise the factory rate.
3. **A branch, in any order.** Starlink. The Moon and Mars, with a depot in orbit. Or the Falcon story at the real Falcon sites: California factory, Kwajalein, Cape Canaveral, Vandenberg, and 39A.
4. **Later chapters.** Compute, the yard, longer flights, picture and record, and a fleet desk.

## How it's built

One person, Tiago, ships the game. A small team of Grok Bot agents helps: Lead, Builder, Critic, Playtester, and Research. The game is one HTML file. Versions are named `N.x.y-codename`. Tiago tests in the browser and is the only one who commits, pushes, and merges.

## Repo map

- [`VERSION`](VERSION) holds the live release label.
- [`AGENTS.md`](AGENTS.md) covers the voice, the realism rules, and how we ship.
- [`FUTURE_FEATURES.md`](FUTURE_FEATURES.md) lists the open ideas.
- [`IMPLEMENTATION_LOG.md`](IMPLEMENTATION_LOG.md) records what already shipped.
- [`design-docs/program-roadmap-design.html`](design-docs/program-roadmap-design.html) is the version map.
- [`design-docs/learning-guide.html`](design-docs/learning-guide.html) holds the lessons.
- [`archive/`](archive/) keeps frozen snapshots of past releases.
