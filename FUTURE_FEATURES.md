# Future features (starbase-builder)

The master version table is `design-docs/program-roadmap-design.html`. This file holds the open backlog and design notes behind those rows. When a row ships or is dropped, remove it from the backlog and record the ship in `IMPLEMENTATION_LOG.md`.

**Last shipped:** `0.20.3-tidy` (Split Fleet window with past SN history, inline CSS with no Tailwind CDN, unreachable code removed, and documentation cleanup).  
**Next play row:** `0.21.0-shop`.

## Program arc

Phase 0 covers Starship development at Starbase in Texas up to orbit. Phase 1 adds booster recovery and the tower catch. After Phase 1, the player can play Phases 2, 3, and 4 in any order: Starlink, the Moon and Mars (which requires the catch from `1.1.0-catch`), or the Falcon story at its real sites (California factory, Omelek Island in Kwajalein, Cape Canaveral SLC-40, Vandenberg SLC-4E, and LC-39A). Phases 5 through 9 add compute, yard expansion, longer flights, art/sound/saves, and a multi-site fleet desk.

The invented Louisiana and Florida Starbases are permanently dropped in favor of the real Falcon sites.

Phase 0 is paced to take roughly 90 real minutes at 1x speed from an empty yard to orbit (plus the extra prototype rows added in late November), with each row adding around 10 minutes of active decisions rather than waiting.

## Open Phase 0 rows

- **`0.21.0-shop`:** Widens the Mid Bay inspection bands so a bay check asks whether the build came out well enough to roll out. Weak builds stay for refurb and write manufacturing data for the next SN; strong builds go to the pad, where tests write exact numbers or tighter bands. The hop card displays a visible success chance before you commit, where low readings lower the chance instead of acting as a silent cliff. One clean campaign does not automatically print 100%; you can push 25 m to 100% while 50 m still carries risk. Both soft landings and failed hops write factory data (failures teach more), and a scrub never spends the chance.
- **`0.22.0-nose`:** Unlocks the High Bay buy and the 10 km nose article (nosecone, flaps, three Raptors). Ports the dormant 10 km watch to the four-system model and adds two flight-only readings: header-tank pressure and Raptor relight. Adds a multi-day wind forecast with a visible Hold option, plus a visible range stand-down after a flight loss.
- **`0.23.0-stages`:** Unlocks Mega Bay and splits development into separate ship (High Bay) and booster (Mega Bay) articles. Teaches each stage using the four-system model, with progressive multi-engine booster static fires and the first margin-versus-dry-mass trade-offs. Passing both a ship and a booster unlocks the stack.
- **`0.24.0-stack`:** Adds the Starship tower upgrade on the Orbital Pad to stack a passed ship on a passed booster, and activates the deluge plate and pumps. Running a heavy fire with the deluge down damages the pad and closes it for repair days.
- **`0.25.0-suborbital`:** Flies the full stack and introduces stage separation via the hot-staging ring (a short ring fails separation and is named in the debrief). Introduces the first paying customer contract, which checks the pad's test and flight record before offering a sale.
- **`0.26.0-orbit`:** Closes Phase 0 gameplay with an orbital flight and an orbit-capable contract.
- **`0.27.0-tracking`:** Zoomed-out live flight tracking on the map, showing each rocket's trajectory and a live readout box (altitude, speed, flight phase) so multiple launches can be watched at once.
- **`0.28.0-picture`:** Replaces plain placeholder blocks with readable building art for Starfactory, Mid Bay, Orbital Pad, High Bay, and Mega Bay without changing rules or plots.
- **`0.29.0-motion-final`:** Final polish pass on speeds, timing, and visual continuity across rolls, lifts, pad tests, fires, refueling, hops, and flight.

## Buildings, parts, and later yard rules

Every main building is a single purchase on its own fixed plot; its sub-parts arrive with it and show up when you zoom in. The full part catalog lives in `design-docs/site-objects-design.html`.

- **Starfactory:** Hall, roof crane, stack stand.
- **Mid Bay:** Hall, service crane, and up to 4 berths. High Bay, Mega Bay, and the Sanchez yard are separate later mains.
- **Orbital Pad:** Mount, flame trench, deluge plate, deluge pumps, and water tank, plus two separate upgrades: the tank farm (oxygen, methane, and a kerosene tank reserved for Phase 4) and the Starship tower (tower, chopsticks, ship arm, active at `0.24.0-stack` with catches arriving at `1.1.0-catch`). Quiet parts can be selected early but do not affect gameplay until their row arrives.
- **Massey's (`6.2.0-stand`):** Inland test site on a ~930-acre parcel with ship cryo stand, booster cryo stand, static-fire stand, and methane farm. Until `6.2.0-stand`, cryo proofs stay on the Orbital Pad.

Later Phase 6 yard rules build on the same coast line:
- `6.0.0-yard`: pad buffer, first housing, and highway closures
- `6.1.0-rounds`: rebalances goals, 30-day reviews, and one-time milestone payments (first hop, first orbit, first catch)
- `6.3.0-farm`: tank-pad acreage sets propellant and deluge capacity
- `6.4.0-mitigation`: protected wetland required before building a second Orbital Pad
- `6.5.0-town`: clinic and school unlocked after housing beds exist

## Economy, saves, and sound backlog

- **Steel income:** Right now the yard starts at 0 steel and buys all steel with money at 1:1. A later row will decide whether daily steel supply ever returns.
- **Saves (`8.4.0-saves`):** Minimal autosave is live on version 1. Multiple save slots, full flight history, and difficulty starts wait for `8.4.0-saves`.
- **Sound (`8.3.0-sound`):** The game is currently silent. Web Audio effects for builds, countdowns, fires, and landings (plus a persistent mute toggle) return at `8.3.0-sound`.
