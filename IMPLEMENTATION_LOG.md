# Implementation Log — starbase-builder

History of what **shipped**, keyed by **version**.  
**Rule: one log section per `VERSION` label.** While a version is in progress, **edit that section** (do not add a new dated header). When a new version ships, **append one new section**.

---

## `0.0.1-bootstrap` — 2026-08-06

**Version:** `0.0.1-bootstrap` · docs only

- Project skeleton and long-term vision locked.
- Thematic arc: Foundations → Flight → Scale → Power → Cis-lunar → Mars.
- Core principles: start super simple and accumulate; sites accumulate; Earth Starbase stays critical; outer bases depend on Earth cadence/production.
- Visual direction: earthy AoE-style (grass, dirt, warm stone), simple shapes first, 2.5D later; Grok Imagine pipeline as future capability.
- Process: hybrid AI implement / human ships (same lab style as personal-expense-app).
- Later in this version (still docs-only): local clone; harvest of mechanisms from `~/starship-dev` into `FUTURE_FEATURES.md` (fail-forward debrief, infra/caps, recovery modes, mission ladder, etc.); map-first non-goals documented.
- No game code. Layout mock: `design-docs/0.0.1-layout-aoe-3d.html`.

---

## `0.1.0-foundation` — 2026-08-07

**Version:** `0.1.0-foundation` · first playable

### Product
- **Vision (locked in README / AGENTS / FUTURE_FEATURES):** simple, **quick-to-finish**, **realistic and fun** — showcase and enjoy this industry’s **processes and dynamics**, not a sprawling empire sim.
- Compact, finishable loop; realism of mechanics / processes / visual cues over content volume.
- **Visual Upgrade Rule:** upgrades change silhouette/footprint/secondary geometry (Pad L1→L2 trench + OLM).
- Design: `design-docs/0.1.0-foundation-design.html` (HTML only for design-docs).
- Design docs rule locked in `AGENTS.md`.

### Site (final foundation cut)
- **Three placeables:** Starfactory · Mega Bay · Orbital Pad (tank farm **out** of foundation).
- **Steel + propellant** from the **environment** (daily supply), not a factory steel mill or tank farm.
- Starfactory **builds rockets** (Falcon 1 / Falcon 9); hold one finished article until staged.
- Mega Bay **houses** up to **4** vehicles (visual slots + capacity pips) and runs **post-fire refurb**.
- Pad is for **static fire only** — not a hangar; return to bay after fire.

### Vehicles & ops
- SpaceX roadmap live: **Falcon 1**, **Falcon 9**; stubs: Heavy, Starship.
- Distance-based **rollout** bay↔pad (farther = longer); dashed path + transporter cue.
- **Static fire** close-up per class (1 vs 9 engines); P(success) from class × condition × pad level.
- **Failure** anomaly/RUD animation + SFX; scrap chance or heavy bay refurb.
- **Success** → wear + return to bay for light refurb days.
- Fleet list UI; multi-vehicle bay; Web Audio + mute.

### Process note
- Interim WIP labels (`0.1.0-wip`) and multi-entry logs during development were collapsed into this single version section (rule: one log per version).

---

## `0.2.0-merlin` — 2026-10-01

**Version:** `0.2.0-merlin`

- Falcon 1 is the only rocket you can build. Falcon 9 is locked.
- The factory shows Merlin thrust, specific impulse, mass, and restarts. One upgrade raises fresh thrust from 340 kN to 381 kN.
- A static fire holds when thrust, the pad, propellant, and the wind all clear. The chance roll is gone.
- The header shows today’s sky and the next two days. The sky comes from the day number.
- The README is the SpaceX story guide. The program roadmap records Falcon 1 first, then patches.
- The previous live file is `archive/index-0.1.0-foundation.html`.

## `0.2.1-field` — 2026-10-02

**Version:** `0.2.1-field`

- The map draws the gulf shore in sand, with a scale bar. World and Region show country borders and names.
- The left column offers the Build site and the Pad site. Inland ground is gone. The plant list is gone.
- Owned ground is a copper line on the same grid as the buildings, outside each sprite.
- The previous live file is `archive/index-0.2.0-merlin.html`.

---

## `0.3.0-panel` — 2026-10-09

**Version:** `0.3.0-panel`

- The header is the range console. Range open or Range closed is the large line. The sky and the wind sit under it.
- Steel, propellant, fleet, and day are numerals in the center of the header, at 32px. The version label sits under those four counts. The control hint is gone. The sound button and the Web Audio tones are out. Sound returns at `10.3.0-sound`.
- The fire rules are unchanged. The previous live file is `archive/index-0.2.1-field.html`.
- Unsold parcels no longer draw a dashed rectangle on the field. The left column still lists them for sale.
- A buy card shows the site name, the steel price as the large number, and one sentence. Acres stay on the owned line only. Square feet are off that column.
- The right column uses the approved sentences for the inspector, the fleet, and the goals. The fire rules are the same.
- A building card shows the name, one sentence, and one large number. Actions are black cards. A fleet row opens the rocket sheet. Raise Merlin thrust is on that sheet and applies to that rocket. The rocket picture is a simple shape.
- A Goals word in the left column opens the goals sheet. Under the view buttons, a temporary line shows a factory job or a rollout, and it leaves when that job ends.
- Fleet is a word at the bottom of the right column and opens the fleet sheet. Mega Bay starts with one slot. Another slot costs 30 steel, up to 4. The pad card is split into Fire, Roll, and Upgrade.
- A Wiki word at the left of the log opens pages for the three buildings, Falcon 1, and the static fire.
- Build, Merlin thrust, and refurb each take 1 day. A rollout is still a few seconds.
- The rocket sheet says Isp and engine mass. The pad number is the thrust limit. The factory button says Roll to Mega Bay. A scrap line says first stage.

---

## `0.4.0-borderline` — 2026-10-15

**Version:** `0.4.0-borderline`

- Owned ground is one red dashed line. The water side follows the coast for the whole beach. The back side sits about 8 km inland where the land is continuous, and it follows the bay where the water cuts in. The word on the line is limit. The only dash is that red line.
- Each building is its own buy and its own plot. Starfactory sits inland. Mega Bay sits between the factory and the pad. The Orbital Pad sits nearest the coast. The hall is about one tenth of its plot.
- The Land column counts plots. The highway is off the map. A rollout from Mega Bay to the Orbital Pad follows the yard road drawn between those two doors. The return uses that same road.
- The copper boxes and the corner dots are gone. The previous live file is `archive/index-0.3.0-panel.html`.
- No new fire rule. No yard purchase. No houses. The picture is `design-docs/0.4.0-borderline-design.html`.

## `0.5.0-structure` — 2026-10-15

**Version:** `0.5.0-structure`

- The rocket sheet shows stage dry mass, the structural limit, and payload to low Earth orbit. Stage dry mass starts at 1080 kg. That is the first stage with no propellant and no payload. The structural limit is 27572 kg, the design liftoff load.
- Payload is the lesser of what the burn can lift and what that load still has room for. A fresh Falcon 1 shows 420 kg. It is not the sum of the masses. The rocket does not fly the orbit yet.
- Lighten the stage costs 32 steel and takes 1 day in the Starfactory. Dry mass on that rocket falls by 80 kg, and payload rises to 486 kg. The burn is what stops the second number. The design load stops the first.
- No tanks. No suborbital flight. No new fire rule. The previous live file is `archive/index-0.4.0-borderline.html`.

## `0.5.1-liftoff` — 2026-10-21

**Version:** `0.5.1-liftoff`

- The rocket sheet calls 27572 kg the liftoff mass, because that number is the whole Falcon 1 at liftoff. A short line under it says the number stays fixed because the tanks do not change yet. The Falcon 1 wiki page uses the same words.
- The static fire footer names the real result. A held fire says the rocket held and goes back to Mega Bay for refurb. A failed fire names the short part and says the rocket goes back for refurb or scrap.
- Every count of days reads "1 day" for one and "days" for more. This covers the log, the Starfactory card, the bay slots, the rocket sheet, the job line, and the wiki.
- The factory start and progress lines in the log use the same wording as the job line: Starfactory, building, the rocket, and the day count.
- The static fire caption names what decides the test: thrust, pad, propellant, and wind.
- The rocket sheet explains why payload rises by 66 kg when the stage loses 80 kg. Before the cut, the liftoff mass stops payload at 420 kg. After the cut, the liftoff mass has room for 500 kg, but the burn stops payload at 486 kg.
- Lighten the stage stays on the rocket sheet after use. It shows as a disabled card that reads "Stage lightened. One cut per rocket."
- A small Pause button sits next to the day count in the header. It stops the day clock and reads Resume while paused, and the label above the count reads "Day · paused". Pause changes no rule. Jobs, refurb, and supply wait with the clock. A rollout still finishes while paused.
- When a build finishes, the log line carries a button that rolls that rocket to Mega Bay. It uses the same roll as the Starfactory card, and it leaves once the rocket has moved.
- The Goals, Wiki, and Fleet words are larger and brighter.
- This version adds no new building or rocket and changes no rule. The previous live file is `archive/index-0.5.0-structure.html`.

## `0.5.2-realism` — 2026-10-21

**Version:** `0.5.2-realism`

- Open `index.html?test` and the day is about half a second. Steel starts at 2000. The version label reads `0.5.2-realism · Test start`. There is no test button, and the game still saves nothing. A normal open still starts at 150 steel, and a day is still 4 seconds.
- A fresh Merlin is a Merlin 1A at 318 kN. Raise Merlin thrust fits a Merlin 1C at 343 kN. The old 381 kN step is gone.
- Each fire lowers thrust. When the Mega Bay finishes the refurb, that thrust comes back.
- A build takes 8 to 12 days. A clean refurb takes 2 days. A refurb after a miss takes 4 or 5 days. Raise Merlin thrust and Lighten the stage each take 3 to 5 days. Pad level 2 still cuts one day off a clean refurb.
- Propellant rises by 3 a day. A static fire still draws 8, so the refill covers about one fire every 2 to 3 days.
- Payload to low Earth orbit comes from one stage. The sum uses thrust, specific impulse, dry mass, and propellant mass, and it spends the burn against gravity. It does not use the room under the 27572 kg liftoff mass. A fresh Merlin 1A shows 282 kg. Lighten the stage still cuts 80 kg of dry mass, and that cut adds 80 kg of payload. The rocket does not fly.
- Wiki gains a Numbers page. Each line reads the game value from the same figures the code uses, then names the real figure, a source, and the simplification. One line says real Falcon 1 flights launched from Omelek in the Kwajalein Atoll, and this game builds them at Starbase.
- No tanks, no RP-1 and oxygen split, and no flight. The previous live file is `archive/index-0.5.1-liftoff.html`.

## `0.5.3-polish` — 2026-10-21

**Version:** `0.5.3-polish`

- Pause sits beside the day count. The button keeps one width, so Resume does not move the counts. The line above the count reads Paused.
- Press Pause and the day clock stops. A static fire already on the screen stops with it, and a new fire waits until Resume. Builds, refurbs, upgrades, and the propellant refill wait with the clock. A rollout already on the road can finish.
- Goals, Wiki, and Fleet have an outline, padding, and a hover state.
- Wiki opens over the game from the Wiki button beside the log. The same button or Escape closes it. The articles sit on the left. The open article sits on the right.
- Each article is a title, a few short paragraphs, and at most one fact box. The numbers come from `TUNING` and `ROCKET_DEFS`. A word in the text opens another article.
- Where the game differs from the 2008 Falcon 1 sources, the article ends with a note headed In real life. Kestrel stays off those pages until the upper stage is on. The version label stays `0.5.3-polish`.
- The Thrust article separates liftoff mass, in kilograms, from weight at liftoff, which is gravity's pull in kilonewtons. Thrust has to beat the weight.
- The rocket sheet says one burn, and it calls the sum a one-stage payload. The user's guide says the Merlin does not restart. The data sheet lists 420 kg from two burns and a liftoff mass of 27670 kg.
- No game number changed. The previous live file is `archive/index-0.5.2-realism.html`.

## `0.6.0-motion` — 2026-10-21

**Version:** `0.6.0-motion`

- A Falcon 1 under construction lies in the Starfactory. Roll to Mega Bay drives it flat along the yard road. The bay keeps it flat. That trip needs a Mega Bay with a free slot.
- Roll to the pad follows the same road. The nose points along the road, so the drive back faces the bay. At the pad the transporter raises the rocket. Static fire appears after the raise.
- The burn plays on the map. The flame runs east. The rocket stays vertical, and the pitch readout stays at 90°. The static-fire stage stays closed.
- A hold prints Held when the burn starts. A miss names the engine or the pad. Pause holds the roll, the raise, the lower, and the burn.
- Refurb days start when the rocket is back in the bay. The fire rule is unchanged. The previous live file is `archive/index-0.5.3-polish.html`.

## `0.7.0-tanks` — 2026-10-21

**Version:** `0.7.0-tanks`

- The header shows RP-1 and liquid oxygen in kilograms. The old single propellant number is gone.
- A static fire loads 220 kg of RP-1 and 484 kg of liquid oxygen. That is 2.2 kg of liquid oxygen for each kg of RP-1. The rocket equation still uses 21092 kg for a full stage.
- Each tank starts at two fires. One buy on the Orbital Pad card doubles that tank for 24 steel. The buy does not speed the daily refill.
- Before the burn, two bars beside the rocket fill for 2 seconds. The header numbers fall as they fill. Pause stops the fill. A closed range or a short tank does not start it. The log names the short fluid.
- A pad miss or an engine miss still spends both fluids and still counts. The card shows fires in the last 30 days, and days since the last fire. With no fire yet, the second line says "No fire yet."
- The day clock stops while a rocket loads propellant or burns. A roll, a raise, and a lower leave the day running, so steel, the tanks, and a factory job keep their pace. A test day is half a second.
- The two fill bars are drawn in screen pixels, 14 pixels wide, beside the rocket.
- The Numbers page links the Merlin page, the SmallSat chart, and the user's guide on the 140 kg per second note.
- The factory can start a rocket while another rocket rolls or burns. The pad still holds one rocket.
- More than one rocket can roll at the same time. The pad still holds one. A rocket on the way into Mega Bay keeps its slot. A rocket that is out still has a slot waiting, so it can come home.
- `index.html?test` fills both tanks and starts steel at 2000. The Wiki Propellant page and the Numbers page read these settings. The previous live file is `archive/index-0.6.0-motion.html`.

## `0.8.0-flight` — 2026-10-22

**Version:** `0.8.0-flight`

- After a clean static fire the rocket stays on the mount for 1 day of inspection. Then it is ready. A ready rocket offers Launch and Return to Mega Bay. A miss still goes back to the bay for refurb.
- Each Merlin counts firing seconds. A static fire adds 5 seconds. A launch adds the full burn. Thrust stays at the fresh Merlin figure. A refurb is needed after a miss, or when the total passes 180 seconds.
- The tank buys are the launch farm. They raise the tanks to 6592 kg of RP-1 and 14502 kg of liquid oxygen. Each day adds 1100 kg of RP-1 and 2417 kg of liquid oxygen, so a launch fills in about 6 days.
- Launch needs a ready rocket, the launch farm, a calm day, and a full flight load. The same fill bars load 6591 kg of RP-1 and 14501 kg of liquid oxygen, then the engine lights.
- The flight uses thrust, falling mass, gravity, and air drag. Five live numbers on the map show altitude, speed, mass, thrust against weight, and dynamic pressure. The panel keeps max-Q and its time. The day clock stops during the flight. Pause stops the climb and the readouts.
- When the Merlin runs dry, the log names the top height, the top speed, and max-Q. The first stage is lost at sea. There is no landing.
- The climb tips only 5 degrees from vertical, and a ready rocket that returns to Mega Bay parks in a bay slot instead of a 0-day post-fire refurb.
- Wiki gains a Flight page. Launch, Engines, Time, Pad, and Numbers describe the inspection, the ready rocket, firing seconds, the frozen clock, and the launch farm.
- `index.html?test` places the three buildings, a ready Falcon 1 on the mount, both tank buys, tanks filled for one launch, and a calm day. The previous live file is `archive/index-0.7.0-tanks.html`.

## `0.8.1-fix` — 2026-10-22

**Version:** `0.8.1-fix`

- Days keep moving while a rocket loads propellant, burns, or flies. The factory, the bay, and rolls keep their pace during a fire or a launch.
- The farm skips the daily RP-1 and liquid oxygen refill while a rocket loads or burns. A flight can last several days, so the farm keeps refilling then.
- Weather only gates a launch at liftoff. A closed range during a flight that already left does not stop the climb. Pause still stops the day and the burn.
- The pad still holds one rocket. Tank buys still wait while fluids move.
- The previous live file is `archive/index-0.8.0-flight.html`.

## `0.9.0-economy` — 2026-10-29

**Version:** `0.9.0-economy`

- Money is the first count in the header. A normal open starts at 150 money, 0 steel, 0 kg of RP-1, and 0 kg of liquid oxygen. The day adds no money, no steel, and no fluid. Investors add money once, when a goal is finished. The Goals sheet shows the amount. The pays are 40, 20, 70, 60, 40, and 50, in goal order.
- Buy steel sits above the plot cards. It costs 10 money and adds 10 steel. The button is off when money is under 10. Starfactory, Mega Bay, the Orbital Pad, the Falcon 1, Raise Merlin thrust, Lighten the stage, Another slot, Pad level 2, and both tank-capacity buys still spend steel only.
- The Orbital Pad card has Buy RP-1 and Buy liquid oxygen above the tank-capacity buys. Each costs 6 money and fills that tank in one press. A full tank does not sell. A launch tank is two presses, one for each fluid.
- A short purse logs `Need N money.` A short steel stock logs `Need N steel.` A roll, a static fire, and a launch still spend no money.
- A closed range or a short tank aborts the static fire and the launch. The log names every short part. The rocket sheet then shows Empty the tanks. That button dumps the RP-1 and the liquid oxygen. The rocket keeps its condition and stays where it is. Another fire waits until the tanks are empty. An engine or a pad that is short can still miss, cut condition, and send the rocket to the bay.
- A clean flight reaches 89.2 km and 1932 m/s, and that pays the Launch a Falcon 1 goal, 80 money. The rocket still needs the launch farm and a clean static fire. The first stage is lost only after a flight that leaves the pad.
- `index.html?test` is the same open with a day of half a second. Money starts at 150. Steel, RP-1, and liquid oxygen start at 0. The yard is empty. The previous live file is `archive/index-0.8.1-fix.html`.

## `0.10.0-parts` — 2026-10-29

**Version:** `0.10.0-parts`

- The rocket sheet is one drawing of the Falcon 1. The tank, the collar, and the engine bell each fill with that part's percent. A fresh fuel fitting reads 24% on the collar. The big number is the lowest part. The line under the name in the fleet matches it, such as `24% · Fuel fitting`. The window scrolls. In the bay, the drawing and the line beside it start that part's refurb. The lowest part carries the red mark. The fill stays at that percent when the day redraws the sheet. The scroll stays with it. Raise Merlin thrust and Lighten the stage sit in two smaller boxes under the numbers.
- A new Merlin has 180 seconds. A lit static fire spends 5. Life stops at 0. At 0 the Merlin is worn. The rocket goes to needs return, and the refurb clock does not start. Refurb the Merlin costs 24 steel and takes 2 days, or 1 day when the pad is level 2. It restores 180 seconds.
- The fuel fitting starts at 40 seconds. That 40 is a game number. No user's guide page prints a life for this nut. A static fire does not spend it. Launch needs 169 seconds. The Launch card says Try launch and prints the seconds on the fitting and the 169 the burn needs. The burn still lights. Thrust ends at 34 seconds. The log says the fuel fitting is short, and the first stage is lost. Inspect the fuel fitting takes 1 day and no steel, and it sets the fitting to 169 seconds.
- The stage starts at 100. A lit miss takes 40 off that life. An engine miss also sets the Merlin to 0. A pad miss leaves the Merlin's 5 second spend. Under 20 the rocket is scrap, and the log names the short part. Refurb the stage takes 4 to 5 days and no steel. It restores 100. A flight does not change stage life.
- A closed range or a short tank is still a scrub. The attempt may run. The three lives do not move. The player still empties the tanks from the sheet.
- The Mega Bay runs one part. In the bay, each band on the rocket is that part's refurb. The lowest part has the red mark. A second press waits. Return to Mega Bay parks the rocket. The first finished part pays the refurb goal of 40 money once.
- Buy 10 and Buy 50 sit above the plot cards. The rate is 1 money per steel, so the packs cost 10 and 50. Buy 50 is off when money is under 50. Buy 10 is off when money is under 10. The plot cards stay the larger buy.
- The 34 second cutoff is the DARPA board line in Space Daily on 21 July 2006. The 169 seconds are the Flight 3 timeline already in the wiki. The 5 second hold is the 2008 user's guide. The previous live file is `archive/index-0.9.0-economy.html`.

## `0.11.0-screen` — 2026-10-31

**Version:** `0.11.0-screen`

- The top bar has three parts. The range lamp, the sky, and the wind sit on the left. Money, Steel, RP-1, LOX, and Fleet sit in the middle as one gold inline row, with the version under them. Day and a small Pause chip sit on the far right. The bar has no buy buttons. Steel buys stay on Land. RP-1 and LOX loads stay pad actions.
- Land is the left column. Buy 10 and Buy 50 sit at the top. Each owned building has a card, such as Starfactory · owned. A press on the card selects that building. The free plot cards come last and still cost steel. A day tick keeps the Land scroll where it was.
- The Inspector is the right column. It shows a description, then the data, then compact slots with name, percent, and place. The Mega Bay lists its slots. The pad lists its mount. Upgrade sits in the scroll. It holds Another slot on the Mega Bay, Pad level 2 on the pad, and the two launch farm tanks. The do-now actions are pinned under the scroll. They are Build Falcon 1, Roll, Static fire, Launch, Return, Load RP-1, Load liquid oxygen, and Open rocket.
- The rocket parts have new names. Structure is the old stage life. Fuel lines is the old fuel fitting. Engine (Merlin) is the Merlin. The rules, the costs, and the keys did not change. Raise Merlin thrust and Lighten the stage stay Starfactory jobs and start from the rocket sheet.
- The rocket drawing reads top to bottom. The structure holds the liquid oxygen tank over the RP-1 tank. Red fuel lines run from both tanks to the turbopump in the thrust section. The Merlin bell sits under it. Each part fills with its percent. The big number is the lowest part.
- The previous live file is `archive/index-0.10.0-parts.html`.

---
## 2026-11-09 — roadmap restructure (docs only, no version bump)

**Version:** stays `0.11.0-screen` · docs only

- Tiago approved a new roadmap on 2026-11-09. Phase 0 is now Starship development at Starbase in Texas, up to orbit. Starbase is the real Starship site. Falcon never started there.
- The shipped slices `0.1.0` through `0.11.0` keep their names. They were built on a Falcon 1 stand-in. The yard, map, Land, Inspector, purse, tanks, motion, and part sheet carry over.
- The new phase 0 rows are `0.12.0-raptor`, `0.13.0-proof`, `0.14.0-defects`, `0.15.0-hop`, `0.16.0-high-hop`, `0.17.0-stack`, `0.18.0-suborbital`, and `0.19.0-orbit`. Then come `0.20.0-tracking`, `0.21.0-picture`, and `0.22.0-motion-final`. The first paying contract arrives at `0.18.0-suborbital`. This list is the map from that day. The 2026-11-12 section moves the later names.
- Phase 1 is recovery and catch. Phases 2, 3, and 4 are a branch the player chooses: Starlink, the Moon and Mars, or the Falcon story. Phases 5 through 9 are compute, the yard, longer flights, picture and record, and the fleet desk.
- The Falcon story uses the real site order: California factory, Falcon 1 at Kwajalein, Falcon 9 at SLC-40, Vandenberg, then 39A. The invented Louisiana and Florida Starbases are dropped.
- Updated `design-docs/program-roadmap-design.html`, `FUTURE_FEATURES.md`, `AGENTS.md` (phase list only), `README.md`, `design-docs/learning-guide.html`, and `design-docs/site-objects-design.html`. Shipped design pages got one short note. No game code changed. `index.html` and `VERSION` did not change.
---
## `0.12.0-raptor` — 2026-11-09

**Version:** `0.12.0-raptor`

- The factory builds a test article for 28 steel. The launch card stays hidden. On a ready rocket the pad says "The hop comes later." and keeps Return to Mega Bay.
- The header counts Money, Steel, CH4, LOX, and Fleet. A static fire loads 609 kg of methane and 2193 kg of liquid oxygen. The mix is 3.6. The methane tank holds 1218 kg and the oxygen tank holds 4386 kg. The methane tank buy costs 24 steel and raises the cap to 4029 kg. The oxygen tank buy still raises that cap to 14502 kg. One press fills a tank for 6 money. Both tanks start empty.
- The sheet starts at Raptor 1, 1814 kN, 330 seconds, and 2080 kg. Raise Raptor thrust costs 36 steel and takes 3 to 5 days. It makes this rocket Raptor 2 at 2256 kN, 327 seconds, and 1630 kg. Burns was 1 and is now 3, a game number. Engine life stays 180 seconds. A lit fire spends 5 seconds. Refurb the engine costs 24 steel and takes 2 days, or 1 day at pad level 2.
- Pad level 1 holds 2000 kN. Pad level 2 holds 2600 kN. The engine floor is 1500 kN. Those three are game numbers. Raptor 2 on pad level 1 shows a pad short and the fire button stays off. A short methane tank scrubs the fire. Nothing lights, no fluid is spent, and nothing is damaged.
- Finish a static fire still pays 60 on the first lit fire. Hold a clean static fire pays 80 on the first fire that holds clean.
- The payload cell says "A test article carries no payload." The drawing shows the methane tank under the liquid oxygen tank, and a Raptor bell. The map fill bars label that tank CH4, in green `#3dbe8a`.
- The Wiki explains liquid methane once. Liquid methane is the same gas as natural gas, kept at minus 162 C. The real-life notes use Starhopper, SN5, and SN6.
- `index.html?test` builds the test article from startBuild. snap returns ch4 and engineLifeS. The purse, steel 0, both tanks empty, and an empty yard stay the same. The label reads `0.12.0-raptor. Test start.`
- The previous live file is `archive/index-0.11.0-screen.html`.

## `0.13.0-proof` — 2026-11-09

**Version:** `0.13.0-proof`

- A rocket on the pad offers Cryo proof, then Tanking, then Static fire. Cryo proof costs 20 money and takes 1 day. The card says liquid nitrogen to 4.9 bar. It passes when Structure is 70 or more. A fresh article has 100, so it passes. A fail names Structure, spends the money and the day, and damages nothing. The rocket goes back to the bay.
- Tanking needs 609 kg of methane and 2193 kg of liquid oxygen. A short tank scrubs the run. Nothing loads, no day passes, and no fluid is spent. A full run takes 1 day, loses 61 kg of methane and 219 kg of liquid oxygen, and passes when Fuel lines are 5 seconds or more. A fresh article has 40 seconds.
- Static fire still loads 609 kg of methane and 2193 kg of liquid oxygen. The first lit fire still pays 60. The first clean fire still pays 80. It refuses until both tests are done, and it spends nothing on that refusal. A clean fire keeps the tests. A lit miss clears them. Raptor 2 on pad level 1 drops Structure to 60, so the next proof fails until the bay refurbs Structure.
- The day after a clean fire reads Data review. The bay job still reads Inspect the fuel lines.
- The pad record keeps the fire lines and adds the tests from the last 30 days. It names only the kinds that happened.
- `index.html?test` exposes cryoProof and tankingRun. snap returns proofDone, tankingDone, testLeft, and testDays. The purse, steel 0, both tanks empty, and an empty yard stay the same. A day still lasts half a second. The label reads `0.13.0-proof. Test start.`
- The previous live file is `archive/index-0.12.0-raptor.html`.

## `0.13.1-fixes` — 2026-11-10

**Version:** `0.13.1-fixes`

- A rocket waiting on the pad shows Return to Mega Bay next to the next test or the fire. The roll home keeps a passed cryo and a passed tanking run. Return is absent during a proof, a tanking run, a fill, and a fire.
- Restart sits beside Pause. The first press asks "Start a new game? The current yard is lost." Start over reloads the page and keeps a test start. Cancel changes nothing. Other presses wait while that card is open. `restartGame` on `window.__sb` in `?test` reloads and skips the confirm.
- A closed range still starts a cryo proof and a tanking run. The inspector drops the red inset only while that enabled card is up, and a wait line says the test can still run. The header lamp still follows the sky. An empty pad, a short tank, a running test, and a refused fire stay red.
- Fuel lines use 40 seconds for the percent and the part label. A fresh article reads 100 percent, and the fuel-line label reads 40 of 40 s. Inspect the fuel lines sets them to 40. The hidden launch still asks for 169.
- The Propellant page says each tank holds two static-fire loads. A tanking run boils off 61 kg of methane and 219 kg of liquid oxygen. The first fire still fits. The Starfactory page says the roll spends no steel and no propellant, and the day keeps running.
- The pad Data list shows the wind limit beside the thrust limit. Raise Raptor thrust names the 2000 kN limit on pad level 1. Pad level 2 does not name it. The upgrade stays available.
- Lighten the stage is off the rocket sheet, the factory card, and the Wiki lines that offered it. The cut waits until a flight uses dry mass. The factory job stays in the code.
- The Propellant page names a fill to the cap before the boil-off. A running stage job on the map reads Stage dry mass. Tab stays on Start over and Cancel while the Restart confirm is open. Cancel and Escape return focus to the control that opened it.
- The fire button stays off when the pad is short, so Structure does not drop to 60. `0.14.0-defects` still gives a real short part the tests can find, and it is the row that lets a short pad or a short engine light. `0.18.0-hop` is still its own short methane flight, not the hidden RP-1 launch. `index.html?test` still starts at 150 money, 0 steel, empty tanks, and an empty yard. A day is half a second. The previous live file is `archive/index-0.13.0-proof.html`.

## `0.14.0-defects` — 2026-11-10

**Version:** `0.14.0-defects`

- A new article leaves Starfactory with one short part, in a fixed order: Structure 60, Fuel lines 0 seconds, then thrust 1400 kN. Article n uses part (n - 1) modulo 3. If that part was already restored, the article leaves healthy. It does not take the next short. After all three are restored, later articles leave healthy. There is no chance roll. The day count is still the build roll the log prints.
- The sheet reads not tested until that part is tested or restored. It does not paint 60, 0, or 1400 kN early. The big number and the fleet line use the lowest tested part. After the engine is tested, the bar stays on seconds and the line adds the real thrust.
- Cryo proof finds Structure. Tanking finds the fuel lines. A fail names the part, spends the price that already exists, and damages nothing. Refurb the structure is 4 to 5 days and no steel. Inspect the fuel lines is 1 day and no steel. Refurb the engine is 24 steel and 2 days, or 1 day at pad level 2, and it restores thrust for that tier. A refurb retires that short for later articles. Inspect the fuel lines does this even on a healthy article.
- Skip the cryo proof and Skip the tanking run spend nothing. The part stays as it is. The static fire can start when each test is done or skipped. One skip does not light the fire. A skip stays out of the 30-day proof count.
- A short pad or a short engine lights. That fire is a miss. The first lit fire still pays 60. A later clean fire pays 80 and does not pay the 60 again. A lit miss clears the tests and the skips, and it shows the Structure life this fire wrote. A closed range or a short tank does not light, does not load, and does not ask for an empty.
- A lit miss takes 40 off Structure. An engine miss also sets engine seconds to 0. A pad miss spends 5 seconds. Structure 60 becomes 20, which stays, because scrap is under 20. The next cryo fails until the bay refurbs Structure. Raise Raptor thrust sets the stored thrust to 2256 kN with the tier.
- `index.html?test` adds skipCryoProof, skipTankingRun, and the new snap fields. The start is still 150 money, 0 steel, empty tanks, and an empty yard. A day is half a second. The previous live file is `archive/index-0.13.1-fixes.html`.

---
## 2026-11-12 — three rows before the hop (docs only, no version bump)

**Version:** stays `0.14.0-defects` · docs only

- Tiago locked three phase 0 rows on 2026-11-12. They sit after `0.14.2-seed` and before the hop.
- `0.15.0-sheet` shows the weak part in the rocket window, and why the fix is there. The pad checks stay the checks.
- `0.16.0-bay` lets you check a part in Mega Bay. That check reads the part, then the fix can start. The cryo proof, the tanking run, and the static fire stay on the pad.
- `0.17.0-roll` lets a new rocket leave with a weak number you can see. It is not always Structure 60, fuel lines at 0 seconds, or thrust at 1400 kN. The exact range waits for that row's design. The 2026-11-17 section merges this row and replaces that line.
- The hop is now `0.18.0-hop`. The pipeline is `0.18.1-pipeline`. The high hop is `0.19.0-high-hop`. The inline CSS is `0.19.1-split`. The stack is `0.20.0-stack`. The suborbital test is `0.21.0-suborbital`. Orbit is `0.22.0-orbit`. Tracking is `0.23.0-tracking`. The building pictures are `0.24.0-picture`. The final motion pass is `0.25.0-motion-final`.
- In `0.14.1-teeth`, the Mega Bay fix for a part stays off until the pad has checked that part. A skip leaves it off. A static fire that lights counts as the check. No game code changed in this pass.
---
## `0.14.1-teeth` — 2026-11-12

**Version:** `0.14.1-teeth`

- The static fire reads Structure and the fuel lines. A skipped short still lights, and that fire is a miss. A fail names the part. Structure falls by 40. Short fuel lines still light, and thrust ends early. A closed range or a short tank is a scrub. A scrub does not light and damages nothing.
- The game writes the yard at the end of each day. It also writes when the page closes, unless a fill, a fire, or a flight is running. A reload continues that yard. Restart asks, then clears the save. `index.html?test` does not write `starbase-save`.
- In Mega Bay, the fix button for a part stays off until the pad has checked that part. A skip leaves that button off. A cryo proof checks Structure. A tanking run checks the fuel lines. A static fire that lights checks Structure, the fuel lines, and the engine. After that, the bay can fix the part.
- The previous live file is `archive/index-0.14.0-defects.html`.

## `0.14.2-seed` — 2026-11-12

**Version:** `0.14.2-seed`

- One seed picks the defect order and the 10-day sky. The shorts stay Structure 60, Fuel lines at 0 seconds, and thrust 1400 kN. A healthy article stays Structure 100, Fuel lines 40 seconds, and Raptor 1 at 1814 kN. A null seed keeps the old order and the old sky. Seed 11 is the test seed. The build-day roll stays unseeded.
- The header has 1x, 2x, 4x, and Skip. Speed divides the day length only. On the normal page a day is 4 seconds, 2 seconds, or 1 second. The road, the fill, the fire, and the flight keep their own clocks. Pause still stops the day and those clocks.
- Skip lands on a build finish, a restored part, a finished cryo proof or tanking run, or the next open day. The earlier event wins. A fill, a lit fire, or a flight makes Skip refuse, and the day stays. Escape during a fire still finishes the fire picture. Header Skip does not.
- The save stays version 1. The label is `0.14.2-seed`. It stores the seed and the speed. It does not store a weather table or a defect order. A `0.14.1` file with `seed: null` continues on the old sky and the old order.
- The rocket name stays Test article. Serials stay TA. Steel stays 28. The bay prices stay. The sheet still says not tested until a test reads that part. The previous live file is `archive/index-0.14.1-teeth.html`.

## `0.15.0-sheet` — 2026-11-12

**Version:** `0.15.0-sheet`

- The rocket window names the short part. The top bar keeps the rocket name and the place. It names Structure, the fuel lines, or the engine when that part is short.
- Has and Needed sit on the part line. Structure shows the life the rocket has and the life the cryo proof needed. The fuel lines show the seconds. The engine shows the thrust.
- In Mega Bay the fix button sits on that row. Refurb the structure is 4 to 5 days and no steel. Inspect the fuel lines is 1 day and no steel. Refurb the engine is 2 days and 24 steel at pad level 1.
- On the pad the window does not start the job. An untested part still reads not tested. The fix stays off until the pad has checked that part.
- This row adds no new test, no new price, and no new weak number. The cryo proof, the tanking run, and the static fire stay on the pad.
- The save stays version 1. The label on the next write is `0.15.0-sheet`. The save still stores the seed and the speed. An older save still loads. The previous live file is `archive/index-0.14.2-seed.html`. The design page is `design-docs/0.15.0-sheet-design.html`.

---
## 2026-11-17 — 0.16.0-bay design (docs only, no version bump)

**Version:** stays `0.15.0-sheet` · docs only

- Tiago locked `0.16.0-bay` on 2026-11-17. It absorbs `0.17.0-roll`. The hop stays `0.18.0-hop`. Nothing else is renumbered.
- Structure is rolled at build end from the seed, salted by article count and part, and stored on the vehicle. The player measures that number. A bay check costs one day and no money. The first reading is about 30 wide. The second is about 10 wide. Only the pad writes the exact number. The first slice is Structure only.
- Each found and fixed Structure fault raises the factory floor by 8. It rises once per article, and only when the number stored at build was under 70. Seven such fixes reach a floor of 76. That takes about 31 articles if every miss is found and fixed. A normal path to the hop does not get there.
- The look is the band on the Structure row, next to the fix from `0.15.0-sheet`. The bench ticket is turned down.
- Save stays version 1. A missing `structFloor` loads as 20. A missing `structChecks` loads as 0. The sheet says not tested only when `structTested` is false. When `structTested` is true, the sheet still shows the stored number and the fix stays on.
- Design page: `design-docs/0.16.0-bay-design.html`. Updated `FUTURE_FEATURES.md` and `design-docs/program-roadmap-design.html`. No game code changed.
---
## `0.16.0-bay` — 2026-11-17

**Version:** `0.16.0-bay`

- Structure is a fixed number. The factory rolls it when the job ends and stores it on the vehicle. Seed 11 stores 58 on TA-1. The sheet says not tested until the pad writes that number. A reload does not roll it again.
- Check Structure sits on the Structure row, beside Refurb the structure. It costs 1 bay day and no money. The first band is 30 wide. On TA-1 that is 52 to 82. The second is 10 wide. On TA-1 that is 50 to 60. A third check does not start. The check does not change the stored number, and it does not pay the refurb goal.
- The window names Structure short only when the high end is under 70, or the pad has written a number under 70. The cryo proof still writes the exact number. On TA-1 it fails, and the log says Structure needs 70 and has 58.
- A found and fixed Structure fault raises the factory floor by 8, once for that article, and only when the number stored at build was under 70. TA-1's fix sets the floor to 28. TA-2 then stores 80, with Fuel lines at 0 seconds and thrust at 1814 kN. A band that still holds 70 does not move the floor. A second refurb does not add 8. Fuel lines and thrust keep today's fixed shorts. A null seed keeps the old cliff.
- Save stays version 1. The label is `0.16.0-bay`. A missing `structFloor` loads as 20. A missing `structChecks` loads as 0. A rocket the pad already measured stays measured, and the fix stays on. The previous live file is `archive/index-0.15.0-sheet.html`. The design page is `design-docs/0.16.0-bay-design.html`.
- On 2026-11-18 Tiago decided a lit miss never scraps the rocket because of the rolled Structure. It damages that part further. It takes up to 40 off Structure and leaves it at 20 at worst. Seed 11 stores 58, so a skipped proof and a lit miss leave Structure at 20. The rocket comes home.
- On 2026-11-18 Tiago decided Check Structure switches off once the pad has measured the number. The button hides when that part is already tested. A bay check does not start.

## `0.17.0-tidy` — 2026-11-18

**Version:** `0.17.0-tidy`

- The screen is tidier. Outside the top bar the page uses four type sizes, 11, 12, 14, and 16 px. Numbers are 14 and 16 px. Only the event title stays in capitals. The Inspector, the Land plot cards, and the rocket window fit at 1280 by 800 without a scroll. Long sentences moved to the wiki and to button tips.
- The engine percent on the drawing is now dark on the light bell, so you can read it. Before, it was white on white.
- The rocket window is one parts table. Each row shows the part, what the rocket has, what the test needs, a small button, and a margin bar. The bar has a tick where the need sits. A Structure band shows as a strip, so seed 11 reads 52 to 82 before the pad test.
- The road and the lift run in game days. A road takes half a day to 1 day. Each lift takes half a day. That holds at every speed and in `?test`. A road from Mega Bay to the Orbital Pad takes about 0.86 days.
- Skip during a road finishes the road and any lift, counts those days, and then jumps to the next event.
- The day holds while the tanks fill, while the engine burns, and while the rocket flies. The factory and the bay wait too. The moving-day rule from `0.14.2-seed` is gone.
- The speeds are 1x and 3x. An old save at 2x or 4x loads at 3x.
- Every build is named Starhopper and a number. The first is Starhopper 1 and the next is Starhopper 2. An old TA-1 loads as Starhopper 1, and old log lines read the same way. An old road keeps its share of the trip and finishes in game days.
- With seed 11 in `?test`, building the first Starhopper, rolling it out, and raising it puts it on the Orbital Pad on day 13 or 14 when the build takes 10 days. The build length is not seeded and runs 8 to 12 days, so across runs the pad day falls between 12 and 16. With a 10-day build, the raise ends just after day 14 begins, so a run with almost no delay ends on day 13. Day 13 has 24 kn of wind, and the range is closed. Day 14 is Clear, with 12 kn, and the range is open. The fixed path here ended at day 14.0.
- Save stays version 1. The label is `0.17.0-tidy`. The previous live file is `archive/index-0.16.0-bay.html`. The design page is `design-docs/0.17.0-tidy-design.html`.

## `0.18.0-hop` — 2026-11-19

**Version:** `0.18.0-hop`

- A ready Starhopper hops 25 m, 50 m, or 150 m from the Orbital Pad. The burns are 8, 14, and 22 seconds. Dry mass is 102000 kg, including the Raptor. The landing margin is 1.45.
- A clean landing cuts Structure by 4, 6, or 10. A hard landing cuts 40, leaves Structure at 20 at worst, and the rocket needs Mega Bay. A hard landing clears the cryo proof and the tanking run. A soft landing keeps them.
- The day holds while the tanks load, during the T-10 count, and during the burn. Skip during the fill says the tanks are still loading. Skip during the count or the burn says the rocket is still in flight. The speeds stay 1x and 3x. There is no sound.
- Unused propellant goes back to the pad tanks. A scrub spends nothing. A short pad still lights and counts as a miss. A closed range or a short tank scrubs.
- The rocket rolls back to the mount in half a day to 1 day, then sits 1 day for inspection. The landing mark is about 100 m east of the mount, on land. It is not a buy. The camera holds a 400 m frame until the burn ends.
- The hop countdown sits on the left of the map and the height sits on the right. The day-holds line sits at the bottom. The scale bar names the meters it covers, and the frame is labeled 400 m.
- A hop does not save in the middle of the burn. A reload shows the rocket ready on the mount, and the tanks are not drained.
- Every 30 days the review pays 12 money for each clean test in the window. Land a hop. pays 60 money once.
- Save stays version 1. The label is `0.18.0-hop`. A missing hops count loads as 0. A missing review day loads as 0. A missing hop goal stays open. The previous live file is `archive/index-0.17.0-tidy.html`. The design page is `design-docs/0.18.0-hop-design.html`.

---
## 2026-11-27 — pipeline merged into the high hop (docs only, no version bump)

**Version:** stays `0.18.0-hop` · docs only

- Tiago asked to merge `0.18.1-pipeline` into `0.19.0-high-hop`. The pipeline row leaves the table. The high hop keeps the name.
- A new build is named SN 1 and adds a 10 km hop. The factory may start the next article once the first has left the hold. The header shows the pad's fire count.
- The design page is `design-docs/0.19.0-high-hop-design.html`. No game code changed. `index.html` and `VERSION` did not change.
---
## `0.19.0-high-hop` — 2026-11-27

**Version:** `0.19.0-high-hop`

- A new build is named SN 1, SN 2, and so on. The number is the smallest free serial among live SN names, and the factory locks it when the build starts. A stored Starhopper keeps that name. It keeps the 25 m, 50 m, and 150 m hops. An SN adds 10 km.
- The 10 km watch is a 10 second count, a 12 second climb, an 8 second belly, a 3 second flip, and a 6 second landing burn. The flame is on for the climb and the landing burn. Lit time is 18 seconds. The load is 1279 kg of methane and 4604 kg of oxygen. The flight mass is 107883 kg. The landing floor is 1535 kN.
- The landing check runs at the start of the landing burn. Thrust under 1535 kN names the engine. Thrust over the pad limit names the pad. Fewer than 6 seconds of fuel lines names Fuel lines. Fewer than 6 seconds of engine life names the engine. A hard landing cuts 40 off Structure and leaves it at 20 or more. It clears the cryo proof and the tanking run. A soft 10 km landing cuts 0. Land a hop pays 60 once if that goal is still open.
- A hop with 0 seconds of engine life does not start. A hop with 0 seconds of fuel lines still starts. The day holds for the whole watch. Skip during the watch says the rocket is still in flight.
- The 10 km frame is 800 m. The height number is the read. The low hop frame stays 400 m.
- The factory hold stays one. Once the article has left, the next build can start. The land line reads Building SN 2. The Now row reads that name. Days left use whole days.
- The header shows Fires. The number matches the pad row for the last 30 days. A static fire that lights joins it. A hop does not.
- `setLines(name, seconds)` stores fuel-line seconds. `selectHop` and `startHop` accept 10000 for an SN and return false for a Starhopper. Save stays version 1. The label is `0.19.0-high-hop`. A hop in the middle of the watch does not resume on reload. The previous live file is `archive/index-0.18.0-hop.html`. The design page is `design-docs/0.19.0-high-hop-design.html`.

---
## 2026-11-27 — prototype campaign before the tower (docs only, no version bump)

**Version:** stays `0.19.0-high-hop` · docs only

- Tiago asked the rest of phase 0 to follow the real prototype order. The same rocket does not climb every height. A soft landing writes one reading on the sheet and on the factory card. The next height stays off until that reading is there. The rocket that flew stays as it is. A bay fix repairs that rocket only. The factory moves only after a clean hop. Each landing closes half the gap to that hop's cap. A 25 m landing moves thrust toward 1600 kN. A 50 m landing moves fuel lines toward 20 seconds. A 150 m landing moves thrust toward 1814 kN, fuel lines toward 40 seconds, and the Structure floor toward 60. These caps are game numbers. A new shape starts again at 1400 kN, 0 seconds, and a Structure floor of 20. A miss does not move the numbers.
- A 25 m landing writes that the engine landed, and that lets you try 150 m. A 150 m hopper landing opens the tank SN at `0.20.0-tank`. A 150 m tank landing opens the nose article at `0.21.0-nose`. A 10 km landing opens the booster and the ship at `0.22.0-stages`. Pass a booster and Pass a ship each write a reading, and the tower waits for both. The 50 m hop stays off until the 25 m reading is there. It does not open a vehicle.
- A line can say In real life. That is what SpaceX flew. Your serial is the rocket you built.
- The live hall is called Mega Bay. `0.20.0-tank` renames it Mid Bay. The hopper and the tank SN use it. The bay check stays a window, and the cryo proof writes the real Structure. A bigger hall is a buy. The hopper and the tank SN fit the Mid Bay. `0.21.0-nose` lets you buy the High Bay, and the nose article will not start without it. The ship fits the High Bay. `0.22.0-stages` lets you buy Mega Bay, and the booster will not start without it. `1.4.0-halls` is another buy. None of these halls appear when a goal is done. SN5 and SN6 rolled out of the Mid Bay while the High Bay was still going up. Mega Bay came later for the boosters. Source: NASASpaceflight Boca Chica clips, August and September 2020.
- The tower moves to `0.23.0-stack`. The suborbital test moves to `0.24.0-suborbital`. Orbit moves to `0.25.0-orbit`. Tracking, the building pictures, and the final motion pass move to `0.26.0-tracking`, `0.27.0-picture`, and `0.28.0-motion-final`. Tiago dropped `0.19.1-split`.
- The real order is Starhopper's short hop on 25 July 2019 and its 150 m hop on 27 August 2019, then retirement. SN5 hopped 150 m on 4 August 2020. SN6 hopped 150 m on 3 September 2020. SN8 flew 12.5 km on 9 December 2020 with three Raptors and was lost when the methane header tank lost pressure. Later ships in that series flew 10 km. The game keeps one high hop at 10 km. BN1 was scrapped and never flew. Ship 20 sat on Booster 4 for a fit check on 6 August 2021, and that pair did not fly. Sources: NASASpaceflight, 27 August 2019, 4 August 2020, and 28 August 2021; Wikipedia, List of Starship upper stage flight tests, and List of Super Heavy boosters. Vehicle heights in meters are not locked. The design page for `0.20.0-tank` draws the shapes.
- The 2026-11-12 log keeps the old later names. No game code changed. `index.html` and `VERSION` did not change.
---
## `0.20.0-tank` — 2026-11-27

**Version:** `0.20.0-tank`

- The hall you already bought is Mid Bay. The rename spends nothing. High Bay and Mega Bay stay off the map. The hopper and the tank rocket both use Mid Bay.
- A clean hop is the only thing that moves the factory. The rocket that flew stays as it is. A bay fix repairs that rocket only. A crash does not move the factory. A scrub spends nothing and does not damage the rocket.
- Each clean landing closes half the gap toward that hop's cap, from either side. A 25 m landing moves thrust toward 1600 kN. From 1400 the steps are 1500, then 1550, then 1575. A factory at 1700 kN reads 1650 kN after a 25 m landing. Fuel lines and the Structure floor stay put on that hop. 50 m and 150 m stay off until a 25 m hop has landed. A 50 m landing moves fuel lines toward 20 seconds. From 0 the steps are 10, then 15, then 17. 50 m does not open a vehicle. A 150 m landing moves thrust toward 1814 kN, fuel lines toward 40 seconds, and the Structure floor toward 60. The floor still starts at 20. The cryo proof still wants 70.
- The hop leaves the fuel lines on the rocket that flew. A scrapped serial stays taken. The next build uses the next free number. A failed cryo on the tank rocket scraps that rocket. The wiki says that.
- After a 25 m landing, 1500 kN is the next hopper. The yard still shows Starfactory, Mid Bay, and the Orbital Pad. The hopper rolls back and waits out the 1 day inspection.
- A soft 150 m landing on the hopper opens the tank rocket. It has its own card and its own build. It starts at 1400 kN, 0 seconds, and a floor of 20. It is a full-width tank with a hat and one Raptor. 150 m is its only hop. Its own clean 150 m hops use the same half-gap rule.
- The bay check stays a window, about 30 wide and then about 10. It does not roll again. The cryo proof writes the real Structure. A window that still reaches 70 is not marked short. A failed cryo on the hopper sends it back to Mid Bay. A failed cryo on the tank rocket scraps that rocket. Land a tank hop stays open. The static fire still wants 1500 kN. Tanking still wants 5 seconds. Raptor 2 stays the lab button on one rocket.
- The first soft landing pays Land a hop, 60, and Land a 25 m hop, 20, together. Land a 50 m hop pays 40. Land a 150 m hop pays 60. Land a tank hop pays 80. House 2 vehicles says Mid Bay and still pays 70. The open count matches the open rows. The highlighted row is the first open goal.
- The 10 km hop stays off the pad. The nose rocket, the High Bay, the booster, the ship, and the tower stay off this row. Save stays version 1. The previous live file is `archive/index-0.19.0-high-hop.html`. The design page is `design-docs/0.20.0-tank-design.html`.

## `0.20.1-iterate` — 2026-11-28

**Version:** `0.20.1-iterate`

- Four systems in real units replace Structure, the fuel lines, and the engine number. The tank is burst pressure in bar. The plumbing is the methane leak in kg per minute, and lower is better. The Raptor is thrust in kN with 180 seconds of life. The landing rating is the touchdown speed in m/s that the legs survive.
- Each system has a built rating, fatigue that stays, and damage that a bay repair fixes. The sheet shows the value now, the best a repair can reach, and the gate for the picked hop. A margin bar shows how far the known value sits from the gate.
- The cryo proof takes the tank to 5.5 bar on a hopper and 6.5 bar on the tank shape. A tank that holds writes a floor. A tank under the gate bursts, and the SN is scrap. The tanking run writes the exact leak. The static fire writes the exact thrust.
- A hop reads lift-off, the burn, and the landing against fixed gates. Thrust needs 1487, 1515, and 1555 kN. The leak must stay under 1.5, 1.0, and 0.6 kg per minute. Touchdown is 1.5, 2.0, and 2.5 m/s. A landing up to 3 m/s past the rating is hard and comes back with damage. Past that it is crushed. There is no hidden chance and no ignition abort.
- Permits open 50 m after a soft 25 m hop and 150 m after a soft 50 m hop. The hopper flies 25 m and 50 m. The tank shape flies 150 m only. A soft hopper earns the title Starhopper.
- Every test teaches the factory card by half the shortfall against the tank-shape target, at least one step and within a cap. A burst, a leak fire, or a hard landing doubles the cap. The factory builds the tank shape once the 50 m permit is held and the card meets 6.8 bar, 0.4 kg per minute, 1564 kN, and 2.7 m/s.
- Mid Bay checks one system at a time, twice per SN, for 1 day and no money. The check is the only place a health percent shows. Retire frees the bay place and returns 7 steel. Test to burst takes 1 day and shows the tank's built rating.
- SN names lose their space: SN1, SN2, and so on. The wiki defines SN once and has a page for each system.
- Pacing: the plumbing card start moved from 0.9 to 0.55 kg per minute. On seed 11 the first tank shape is SN3, and SN3 makes the first tank landing. No gate moved.
- Each target is the gate plus the build spread plus the wear before the hop, plus one step when the gate is strict, so the tank target is 6.8 bar, the leak target 0.40 kg per minute, and the thrust target 1564 kN.
- The factory card says the target and the hop gate in two separate sentences, with what all tests have taught per system.
- When no repair can reach a gate, the log says so and tells the player to retire that SN.
- An early Raptor cut adds EARLY_CUT_TOUCH_MS, 4 m/s, to the touchdown, so a short life the sheet already shows can crush the legs.
- The rocket sheet shows Now, Best refurb, and Gate in units for each system, and a reading that wear may have pulled under the gate shows as Unproven, not Fit.
- A soft landing logs its touchdown speed.
- Log lines and labels are full sentences, the pad slot keeps a short word with its sentence on the line below, and the check says "It has no wear yet." when there is none.
- In a hop the view buttons step aside and the count sits at the top centre, and the pad row reads Flying.
- START_STEEL and ENV_STEEL_PER_DAY are gone, because nothing used them.
- An old save maps Structure to bar, the fuel lines to a leak, and the engine to the Raptor. A Starhopper becomes SN1 Starhopper. A name clash moves to the next free number. The log says so once. Save stays version 1.
- The previous live file is `archive/index-0.20.0-tank.html`. The design page is `design-docs/0.20.1-iterate-design.html`.

---
## 2026-12-03 — phase 0 open rows reset (docs only, no version bump)

**Version:** stays `0.20.1-iterate` · docs only

- Tiago asked for the live roadmap and the reports in Gmail and Drive. The reports are the 30 November Gmail notes from Tiago Miguel Duarte Vieira and from Pooja R, and the Drive brief Starbase Builder, What Is Next. The brief treats `0.20.1-iterate` as the live build. The two mail notes were written against older copies and did not read this file.
- The next play row is `0.20.2-load`. The design page `design-docs/0.20.2-load-design.html` already locks one fuel home, a fueled rocket that stays on the pad, the days until the bay is free, and Fly one tank SN twice at 80. The check price is still a pick on that page. `0.20.3-tidy` adds the priced bridge, the short SN record, styles inside the file, and the removal of code no path can reach.
- `0.22.0-nose` keeps the High Bay, the nose, the flaps, three Raptors, and the 10 km flight. The flight writes a header-tank pressure and a relight. The wind forecast is on the card, and Hold waits. A lost article closes the range for a visible number of days. In real life, SN8 was lost on 9 December 2020 when the methane header tank lost pressure. SpaceX said SN9 failed to relight one Raptor on 2 February 2021. Source: NASASpaceflight, 7 February 2021, quoting the SpaceX post-flight note.
- `0.23.0-stages` teaches each stage in the four units. The booster static fire lights more engines at each step. The sheet can spend dry mass to raise a rating. The old thrust, fuel-line, and Structure-floor line on that row is retired.
- `0.24.0-stack` wakes the deluge plate and the pumps. A heavy fire with the plate down damages the pad. In real life, the first full stack on 20 April 2023 tore the concrete under the mount. A water-cooled steel plate was not ready. Source: The Verge, 26 April 2023.
- `0.25.0-suborbital` names the hot-staging ring. A short ring fails the separation. The first contract asks for a clean record. In real life, the ring flew on the second full stack, on 18 November 2023. Source: Ars Technica, 18 November 2023.
- The 30 November brief had put the nose at `0.21.0-nose` and left a chance off the map. Tiago already had that chance at `0.21` and the nose at `0.22.0-nose`. The shop takes the `0.21` slot. See the next section.

---

## 2026-12-03 — shop row on the hop card (docs only, no version bump)

**Version:** stays `0.20.1-iterate` · docs only

- Tiago asked for a hop chance in the phase 0 structure. `0.21.0-shop` takes the odds slot. The nose stays `0.22.0-nose`. The November map on main still had the nose at `0.21.0-nose` and stages at `0.22.0-stages`, so stages and the rows after it take the next numbers. Stages is `0.23.0-stages`. Orbit is `0.26.0-orbit`. The final motion pass is `0.29.0-motion-final`.
- Mid Bay still shows a range, and the shop makes it wider than the live bands. The check asks whether this build came out well enough. The new width waits for the design page. A range that is good enough goes to the pad. A range that is not good enough stays for a refurb. That refurb fixes the rocket and writes manufacturing data for the next build. The factory card shows that record beside the card from `0.20.1-iterate`. A hop no longer fails for certain because a part sits under a gate. A low reading lowers the chance.
- The cryo proof, the tanking run, and the static fire write a number, or a tighter range. They feed the hop chance. They do not roll a miss of their own. The hop card shows the chance for that height before you commit. One clean campaign does not print 100%. Repeated data can raise 25 m to 100% while 50 m is still lower. You choose another flight at that height, or the next height once it is open.
- A soft landing writes some factory data. A failed hop writes more. The debrief names the short part. The draw uses the save seed. A scrub does not spend the chance. The formula waits for the design page. The 10 km flight and the later flights use the same chance. A failed stage test writes more factory data than a clean fire, with the same weights.
- The realism line in `AGENTS.md` now allows that percent on the hop card. A hidden chance stays out. No game rule changed in `index.html`. `VERSION` did not change. One comment now names `0.22.0-nose` for the dormant 10 km watch.
---
## `0.20.2-load` — 2026-12-03

**Version:** `0.20.2-load`

- A rocket keeps the load it took. The ground tanks hold what is left. Load methane and Load LOX fill those tanks to their cap for 6 money. Level 1 holds 1218 kg of methane and 4386 kg of oxygen. Level 2 holds 4029 kg and 14502 kg. A full tank disables the button. A new rocket starts at 0 kg.
- A hop or a static fire moves that load onto the rocket on the mount. A short ground tank scrubs before the fill, and nothing is spent. A finished hop or fire spends the whole load. A hop that stays on the mount spends only the burned part. Five seconds of the 57 second 150 m load leaves 1445 kg of methane and 5202 kg of oxygen on the rocket. The burned kilograms do not return to the ground tanks.
- Vent sits on the rocket window. It dumps the load the rocket still holds. The ground tanks do not gain it. Return to Mid Bay stays off until the rocket reads 0 kg. The rocket stays on the mount until you roll it. An empty rocket can return even when both ground tanks are full.
- An old save keeps the yard fuel in the ground tanks, and every saved rocket starts empty. A current save keeps the methane and oxygen on the rocket.
- Check takes 3 days and costs 20 money. The button reads Check. The line reads Check 1 of 2, then Check 2 of 2. A third Check is gone. The card says Mid Bay frees in 3 days. Roll to the pad is off while the check runs. A weld repair takes 4 to 5 days and no steel. A seal takes 1 day. A leg repair takes 2 days. A Raptor refurb takes 2 days and 24 steel, or 1 day and 24 steel at pad level 2.
- The first soft 150 m landing pays 60 for Land a 150 m hop. The second soft landing of that same tank pays 80 for Fly one tank SN twice. A hard landing pays nothing and does not count. Land a 25 m hop still pays 20. Land a 50 m hop still pays 40. The first campaign hop still pays Land a hop, 60, once.
- The previous live file is `archive/index-0.20.1-iterate.html`. The design page is `design-docs/0.20.2-load-design.html`. Save stays version 1.

## `0.20.3-tidy` — 2026-12-06

**Version:** `0.20.3-tidy`

- The Fleet window now splits into two columns: active vehicles on the left and past SNs (retired and scrapped) on the right. Clicking any past SN opens its read-only rocket sheet.
- Each vehicle now records a one-line `endNote` when it bursts in cryo proof, bursts in a bay test, loses its tank or crushes its legs on a hop, or retires in Mid Bay. Retired vehicles now display "is retired" rather than "is scrap" on the rocket sheet. Save stays version 1, and older saves without `endNote` fall back cleanly to Retired or Scrap.
- Removed the external Tailwind CDN script and replaced the 18 used utility classes (plus a minimal base reset) with inline CSS inside `index.html`, so the file runs fully offline.
- Removed unreachable code: the closed static-fire modal (`#event-stage`, `#event-skip`, and its canvas helpers), dead free-placement mode (`#btn-x`, `G.placeType`, `placeBuilding`), unused map arrays and helpers, and dead CSS rules. Dormant Phase 4 and `0.22.0-nose` stubs stay in place.
- Rewrote `README.md`, `AGENTS.md`, and `FUTURE_FEATURES.md` to remove robotic AI phrasing, choppy paragraphs, and stale version numbers. Past shipped sections of `IMPLEMENTATION_LOG.md` stay untouched.
- The previous live file is `archive/index-0.20.2-load.html`. The design page is `design-docs/0.20.3-tidy-design.html`.

## `0.21.0-shop` — 2026-12-06

**Version:** `0.21.0-shop`

- Early SNs leave Starfactory with wider manufacturing spread across all four systems. Collecting manufacturing data (`mfgData`) from Mid Bay shop refurbs (+3), pad tests (+4 clean, +6 to +8 miss), soft hops (+6), and failed hops (+12 on the culprit system, +6 on the others) shrinks the build spread on future SNs and raises S-curve reliability.
- Mid Bay Checks now return wider bands (Tank 2.0 / 0.8 bar, Plumbing 1.20 / 0.45 kg/min, Raptor 140 / 50 kN, Landing 2.4 / 1.0 m/s). When a checked part sits below or across the target with no damage, Mid Bay unlocks a one-time priced Shop Refurb (Tank 16 money / 4 days, Plumbing 10 money / 2 days, Raptor 18 money / 2 days or 1 day at Pad L2, Landing 12 money / 3 days) that pulls the part up to the current factory card and writes +3 manufacturing data. Regular damage repairs remain separate.
- Pad tests (Cryo proof, Tanking, Static fire) and hops (25 m, 50 m, 150 m) now resolve on a non-linear S-curve using the save seed (`G.rollCount`). Above the target, failure risk drops steeply instead of vanishing at a hard cliff; one clean campaign does not print 100% automatically, while repeated data pushes 25 m to 100% as 50 m and 150 m still carry risk.
- Every pad test and hop altitude button displays an honest probability or interval (`XX–YY%`) calculated strictly from player-known readings (build spread, Mid Bay Check bands, and pad test results) with zero information leak of the stored rating. Scrubs from weather or short tanks never spend `rollCount` and never cause damage.
- A Cryo proof failure below the tank gate still bursts the tank (scrap), while a failure on the S-curve tail above the gate causes repairable weld damage and returns the SN to Mid Bay. A failed Tanking run causes repairable seal damage and returns the SN to Mid Bay.
- UI follows the locked composition: Starfactory Option A (compact 2-line per system card with Spread and Data), Mid Bay / Rocket Sheet Option A (priced Shop Refurb button with inline note), and Orbital Pad Option C (live odds inside the altitude buttons with exception-only lines underneath).
- Rewrote all 16 Wiki articles in natural, direct prose aligned with `0.21.0-shop`. Save stays version 1 with clean migration defaults for `0.20.3-tidy` saves.
- The previous live file is `archive/index-0.20.3-tidy.html`. The design page is `design-docs/0.21.0-shop-design.html`.

## `0.21.1-fixes` — 2026-12-07

**Version:** `0.21.1-fixes`

- Fixed `drawFlatLand` in `index.html`, where an extra `0` argument in `ctx.ellipse` stopped all 70 sand and scrub terrain patches from drawing.
- Fixed static fire preview zero-leak: `renderInspector` and `renderWeather` now call a pure `firePreview` helper that flags scrubs honestly and only flags short thrust or pad-limit warnings when the player already knows them, without mutating `lastFireShorts` during redraws.
- Fixed pad-limit odds honesty: `padTestChance(v, "fire")` and `hopChance(v, meters)` now report `0%` whenever known thrust exceeds the pad mount limit (such as Raptor 2 on Pad level 1), and `chancePct` returns `0` for zero probability instead of clamping up to 5%. Updated the Orbital Pad Wiki page to note this rule.
- Fixed `__sb.startBuild(shape)` in `?test` so passing `"hopper"` or `"tank"` forces that shape for tests while calling it with no argument still follows `nextShape()`. Added `__sb.firePreview()` to `window.__sb`.
- Moved the live game script reference for country borders from `design-docs/countries.js` to root `countries.js` (and updated `design-docs/field-lab.html` to `../countries.js`) so `design-docs/` stays HTML-only. Documented `geo-land.js` and `countries.js` as optional local map data in `AGENTS.md` and `README.md`.
- Locked Option B for pad tests across `AGENTS.md` and `design-docs/program-roadmap-design.html`: cryo proof, tanking, static fire, and hops all resolve on the visible S-curve using the save seed while scrubs stay deterministic and damage-free.
- Updated `design-docs/program-roadmap-design.html` to `0.21.1-fixes` (marking `0.20.3-tidy`, `0.21.0-shop`, and `0.21.1-fixes` shipped and removing the dropped bridge note), rebuilt `design-docs/site-objects-design.html` from live `PLOTS`, `BUILDING_DEFS`, and `TUNING`, aligned 4 stale cards in `design-docs/learning-guide.html`, and reordered the 7 historical docs-only notes in `IMPLEMENTATION_LOG.md` chronologically under the versions they belonged to.
- Fixed a reload soft-lock from `0.21.0-shop` where `oldPart()` dropped `shop:<system>` refurb jobs on save load, leaving vehicles stuck in `refurb`.
- Fixed a thrust band leak in the Rocket Sheet's Raptor 2 upgrade text (`spanText` now prints the known band instead of the secret thrust), added the pad-limit reason line to `hopGateLines` when Raptor 2 sits on Pad level 1 at 0% odds, and highlighted active Shop Refurb rows.
- Save stays version 1 with full compatibility for `0.21.0-shop` saves.
- The previous live file is `archive/index-0.21.0-shop.html`. The design page is `design-docs/0.21.1-fixes-design.html`.

## `0.22.0-nose` — 2026-12-07

**Version:** `0.22.0-nose`

- Added **High Bay** (`high_bay`, 60 steel) on plot `(22, 2)` (7×12, building seat `(24, 6)` 4×3) between Mid Bay and Orbital Pad, unlocked after the first soft 150 m tank SN landing. Starts at 1 berth (expandable to 2 for 40 steel), houses 10 km nose articles exclusively, connects automatically to the yard road, and runs an independent bay job queue via centralized `bayTypeFor(v)` / `bayFor(v)` routing.
- Added the **3-Raptor 10 km nose article** (40 steel, 12–16 days, 120,000 kg dry mass, 3,600 kg CH4 / 12,960 kg LOX onboard tanks, 10 steel retire return). Unlocks a separate 6-system **Nose Factory Card** inheriting the core 4 tank ratings with higher 10 km targets (`7.1 bar`, `0.30 kg/min`, `1590 kN`, `3.3 m/s`) plus two flight-only ratings: **Header tank** (`2.6 → 3.6 bar`, gate `≥ 3.0 bar`) and **Relight** (`1.35 → 0.85 s`, gate `< 1.10 s`).
- Modeled **three individual Raptor 1 engines** (`engines: [r1, r2, r3]`) with per-engine thrust, checks, Shop Refurbs, damage refurbs (10 steel, 2 days / 1 day at Pad L2), 180 s life, and 3 relight burns. 3-Raptor static fires load 1,827 kg CH4 / 6,579 kg LOX (requiring L2 ground tanks and Pad L2 2,600 kN at 1.5× throttled mount load) and unlock a 60-money milestone goal. Hid Raptor 2 upgrade on nose SNs with a plain note.
- Ported the **10 km flight watch** (`3,200 kg CH4 / 11,520 kg LOX`, 18 s lit per engine) to the 6-system S-curve with five phases (T-10 count, 12 s climb, 8 s belly flop, 3 s flip and independent 2-of-3 Raptor relight via exact binomial probability `p²(3 − 2p)`, and 6 s header-fed landing burn). Soft 10 km landing pays 120 money and opens `0.23.0-stages`; failed flights write `+12` manufacturing data on the culprit and `+6` on others and teach the nose card forward without ever moving it backward.
- Added the **7-day Flight Planner** modal (all flights: 25 m, 50 m, 150 m, 10 km) with `Wind`, `Factory` (when busy), `Bay`, `Pad`, `Range`, and `Flight` rows, deterministic seeded job durations (`G.jobSeq`), automatic slip logging when work collides with a planned flight, and **Skip** landing on the next planner event.
- Added **shrinking wind forecast error bands** (`D+3: ±6`, `D+2: ±4`, `D+1: ±3`, `Morning: ±2 kn`, 9-in-10 coverage, exact at 25 m and active from 50 m onward) with a 3-state range lamp (green / amber marginal / red) and a **manual GO / Scrub call modal**. Calling GO into wind over the pad limit causes a T-0 scrub that vents loaded propellant without hardware damage; calling Scrub saves propellant and reveals real wind in the log. Adjusted `skyRows()` Wind entries to `[22, 26, 29]` (±1 kn cycle jitter) so Pad L2 sees borderline wind days.
- Added a **5-day range stand-down** (`standDownUntil`) after any vehicle loss on the pad or in flight (cold cryo/tanking tests still run).
- Moved autosave explicitly to **Save version 2** (`engines`, `header`, `relight`, `noseCard`, `tankLanded`, `noseLanded`, `standDownUntil`, `windRevealedDay`, `jobSeq`, `plannedDay`, `goCalledDay`, mid-10km 3-engine reload snapshot) with clean automatic migration of version 1 saves.
- **Builder Critic Audit Pass (20 fixes across Pass 1 & Pass 2):** Fixed dynamic bay/flight-system copy (`openWords`, `noRepairWords`, `shortResult`, `fireCardLine`); wired immediate `checkPlannerSlips()` into `cryoProof()` and `tankingRun()`; guarded Pause during GO Call; fixed GO Call execution when opened while paused (validating tanks before revealing wind and unpausing on GO); eliminated real-wind leak in `renderInspector()` by switching from raw `rangeClosed()` to player-safe `rangeHeaderState()`; fixed 10 km relight eligibility to require `lifeS >= 18 s` (`load.burn`) across `hopChance()` and `noseOutcome()`; fixed pre-fatigue static-fire engine cutoff and S-curve upper-tail anomaly wording; fixed `relight_lost` climb-only fatigue (`12 s`), `relight_hard` landing-leg crush check (`+1.5 m/s`), and mount-abort vent hint; allowed Shop Refurb on undamaged Raptors after static fire (`needsHeavyRefurb()`); restored concise diagnostic and Shop Refurb notes on compact nose Rocket Sheets; locked GO at 0% wind/Storm, disabled Planner "Open GO call today" when closed, added `holdGoCall()` + `Escape` handling, and saved `prevPaused` in `savePayload()`; guarded `skipToEvent()` after `finishTrips()` when GO Call opens; gave `highHopAlt()` a realistic belly-flop/flip descent (`10 km → 1.2 km → 0.5 km → 0 m`); upgraded Planner bay labels (`HB/MB SNx Chk/Shop/Fix/Burst`), added a dedicated `Factory` row, and included rollout time in `vehicleBusyUntil()`; removed `±0 kn` formatting and all exclamation marks in `log()`; shortened stand-down header label for 1280×800 fit; added `Need 10 steel` / `Need 24 steel` labels on engine refurbs; drew 3 nozzle bells and per-engine relit plumes in `drawHopper()`; and synced all live Wiki pages (`wikiLaunch`, `wikiPropellant`, `wikiNumbers`, `wikiEngines`, `wikiStarfactory`, `wikiHighBay`, `wikiFlight`, `wikiTime`, `wikiSystem`).
- The previous live file is `archive/index-0.21.0-shop.html`. The design page is `design-docs/0.22.0-nose-design.html`.

---

## 2026-12-07 — days move only after an action (docs only, planned, no version bump)

**Version:** stays `0.22.0-nose` · planned, not built yet

- Tiago asked to change one main thing in how the game works. Days stop passing on their own. A day only moves forward after the player does an action, such as rolling a ship, a bay test, or a pad test.
- For now it is one action per day. Later we may allow several actions per turn.
- This makes the game easier to manage, and the pacing makes more sense.
- No game code changed in `index.html`. `VERSION` did not change.

---

## `0.23.0-stages` — 2026-12-08

**Version:** `0.23.0-stages`

- Added **Mega Bay** (`booster_bay`, `90 steel`) on plot `(14, 14)` (9×8, building seat `(16, 16)` 5×4) south of Mid Bay and High Bay, unlocked after a soft 10 km nose SN landing (`G.noseLanded`). Starts with 1 berth (expandable to 2 for `60 steel`), houses Super Heavy boosters exclusively, connects to the yard road via a north spur around corridor `y = 13.5` to spine junction `(21.5, 7.0)`, and runs an independent bay work queue.
- Split Starfactory into a **2-tab stage line** (`Ship (High Bay)` and `Booster (Mega Bay)`) once a 10 km nose article lands softly, with separate 4-system factory cards and manufacturing data (`shipCard`/`shipMfg` and `boosterCard`/`boosterMfg`) and dedicated serial counters (`Ship 1`, `Ship 2`, … and `SH 1`, `SH 2`, …):
  - **Ship (High Bay):** `50 steel`, `14–18 days`, 6 Raptor 2 engines (`100,000 kg` base dry mass, `115,000 kg` ceiling, `4,000 kg` CH4 / `14,400 kg` LOX onboard tanks, `13 steel` retire return). Calibrated start `6.8 bar` / `0.40 kg/min` / `1930 kN` / `3.0 m/s` toward targets `7.5 bar` / `0.25 kg/min` / `2050 kN` / `3.6 m/s` (pass gates `7.0 bar`, `< 0.35 kg/min`, `≥ 1950 kN`, `≥ 3.2 m/s`).
  - **Super Heavy Booster (Mega Bay):** `75 steel`, `16–22 days`, 33 Raptor 2 engines (`220,000 kg` base dry mass, `250,000 kg` ceiling, `4,029 kg` CH4 / `14,502 kg` LOX onboard tanks, `19 steel` retire return). Calibrated start `6.9 bar` / `0.36 kg/min` / `1970 kN` / `2.9 m/s` toward targets `7.8 bar` / `0.22 kg/min` / `2150 kN` / `3.6 m/s` (pass gates `7.2 bar`, `< 0.30 kg/min`, `≥ 2000 kN`, `≥ 3.2 m/s`).
- Added **progressive multi-engine static fires** with a 4-chip Orbital Pad rung picker and strictly monotonic gate-shift S-curve odds (`z = (margin / scale) − stressPen` with `0.08` stress relief per prior cleared rung):
  - **Ship rungs:** Optional 3-engine warmup (`1,827 / 6,579 kg`, `+4` data) and 6-engine qualification pass (`3,654 / 13,158 kg`, `+6` data, pays `120 money`).
  - **Booster ladder:** 3 engines (`1,827 / 6,579 kg`, `+4` data) → 7 engines (`2,400 / 8,640 kg`, `+5` data) → 14 engines (`3,100 / 11,160 kg`, `+6` data, pays `60 money` goal) → 33 engines (`3,950 / 14,220 kg`, `+6` data, pays `180 money` pass goal).
  - Neither stage hops: non-final clean rungs return to `on_pad` after 1-day data review to fire the next rung, while final pass rungs set `stagePassed = true` and park ready to return to High Bay or Mega Bay for stacking in `0.24.0-stack`. Failed fires name and damage only the exact culprit system, preserve cleared `fireStep` rungs, and write higher manufacturing data (`+8/+10`) without moving the factory card.
- Added **reversible dry-mass kits** (`Tank rings` `+0.4 bar`, `Heavy flanges` `−0.10 kg/min`, `Engine shroud` `+40 kN`, `Stiffened skirt` `+0.4 m/s`; `6–8 steel`, `2 days` install / `0 steel`, `2 days` strip) stored in `v.massKits` without mutating built ratings or factory learning, showing live dry mass against the `115 t / 250 t` ceiling and estimated LEO payload reserve (`95 t` baseline, `1:1` Ship / `1:5` Booster).
- **Builder Critic Audit Pass (13 fixes across Pass 1 & Pass 2):** Fixed `shipNumber()` and `boosterNumber()` regex word boundaries so serials increment (`Ship 1 → Ship 2`, `SH 1 → SH 2`); prevented repeat-rung farming and duplicate per-stage system teaching in `applySfOutcome()`; aligned `startStaticFire()` stage rolls with displayed `ch.actual` using competing-risks hazard-weighted culprit attribution; fixed `culprit === "pad"` over-thrust logging on Pad L1; fixed Tank Rings kit interaction in cryo proof `teach()` and `finishBurst()` logging; routed `megaBaySpur()` via corridor `y = 13.5` so roads and rollouts never cross Mid Bay; added stage culprit copy (`tank`, `leak`, `thrust`, `land`) to `shortReason()` and `shortDetail()`; blocked flight planning on non-hopping stages in `planFlight()` and `renderPlanner()`; added stage-aware `Structure` copy to `checkName(key, v)` and `repairName(key, v)`; drew a flat interstage ring instead of a pointed nosecone on boosters in `drawRocketBody()`; fixed `loadSys()` stage fallback defaults; and synced all live Wiki pages (`wikiStages`, `wikiMegaBay`, `wikiLaunch`, `wikiPropellant`, `wikiNumbers`, `wikiStarfactory`, `wikiHighBay`, `wikiPad`, `wikiSystem`).
- Save stays on version 2 (additive fields with clean defaults when loading `0.22.0-nose` saves). The previous live file is `archive/index-0.22.0-nose.html` (snapshot from `0.22.0-nose`). The design page is `design-docs/0.23.0-stages-design.html`.

---

## 2026-12-09 — docs cleanup: wiki/ and vehicle names (docs only, no version bump)

**By:** Claude Opus (Microsoft Copilot) for content; Grok Bot (Starbase Lead) for repo operations.

- Added `wiki/`, the living docs: `home.html` (game, loop, unlock ladder, words, where every doc lives, how to update), `buildings.html`, `vehicles.html`, `mechanics.html`, `history.html`, and `roadmap.html`. Every entry has an "In short" line and a Details panel with the live `0.23.0-stages` numbers, and all six pages share one nav bar and a Changes footer.
- Moved `design-docs/learning-guide.html` to `wiki/history.html` and `design-docs/program-roadmap-design.html` to `wiki/roadmap.html`. Card ids in History are unchanged.
- Merged and removed `design-docs/site-objects-design.html` (into `wiki/buildings.html`: plots, road, the part rule, and every part table, now inside each building) and `FUTURE_FEATURES.md` (into `wiki/buildings.html#later` and the roadmap Backlog notes). The roadmap sections "How a result is decided" and "Fuel" moved to `wiki/mechanics.html`.
- Removed the stray `design-docs/countries.js` (identical to the root copy; nothing loads it since `0.21.1-fixes`).
- History: added the `stages` card for `0.23.0-stages` and fixed the `starship` card, which still said Starship was not in the game.
- Dropped the word "article" for vehicles in the wiki, README, AGENTS, and the on-screen text of `index.html` (the 10 km landing log, the next-SN lead, the nose drawing label, one Wiki line, and comments). Code names such as `builtArticles` and `ROCKET_DEFS.article` and the old-save migration stay, so saves keep loading. Closed version pages and past log sections keep their wording.
- New images in `design-docs/images/`: `vehicle-{hopper,tank,nose,ship,booster}.svg` exported from the in-game rocket sheet, plus concept pictures `object-high-bay.jpg`, `object-mega-bay.jpg`, and `vehicles-lineup.jpg` (generated with Microsoft Copilot, marked "Concept" on the wiki).
- Added `design-docs/version-design-template.html`. `field-and-control.html` and `field-iterations.html` now link to `wiki/buildings.html`; their text is unchanged.
- `AGENTS.md`: new Wiki and Who changed it sections, the vehicle-name rule, the new repo structure, and a longer versioning ritual. `README.md`: new repo map.


---

## `0.24.0-booster` — 2026-12-16

**By:** Claude Opus (Microsoft Copilot)

**Version:** `0.24.0-booster` · design page `design-docs/0.24.0-booster-design.html` (two design reviews and the build review in §8, now Shipped) · previous game archived as `archive/index-0.23.0-stages.html`

- **Super Heavy opens at the soft 150 m tank landing.** Mega Bay (`booster_bay`) moves from `requiresNose` to `requiresTank`, so High Bay and Mega Bay open together. Starfactory keeps one build slot: from the 150 m landing it shows two tabs, the nose line (or tank SN before High Bay) and `Booster (Mega Bay)`, and the player picks what to build next. The Ship tab replaces the nose tab at the soft 10 km landing. `nextShape()` now checks the Booster tab first through `boosterLineOpen()`.
- **Launch mount (Orbital Pad level 3).** `80 steel`, `6 days`, needs pad level 2 and Mega Bay, and starts only on an empty pad with nothing rolling to it. The pad is closed while it goes up: roll to pad is blocked, the Flight Planner shows `Mount work` on the Pad row and blocks those days, and Skip stops on the day it opens. Finishing it sets the pad building's `level` to 3 and pays the new goal `Build the launch mount` (`50 money`). The wind limit and the thrust limit stay as on level 2.
- **Booster fires at 14 and 33 engines need the launch mount.** On level 2 their rung chips read `Needs the launch mount` instead of odds, and the fire button is disabled with that reason. `staticFire()` refuses before anything loads, so it is a lock and never a `"pad"` short or a burn. A booster that cleared 7 engines cannot roll out for its 14-engine fire until the mount is up; it keeps every cleared rung and resumes at 14 engines. The flat 2400 kN stage mount load is unchanged.
- **Process learning.** New `G.proc` holds Experience per process: one build line each for Starhopper/tank SN, nose, Ship, and Super Heavy, the bay check, and each repair kind. Time = base × max(floor, (1 + Experience)^log₂0.85). Floors: builds 55%, bay check 1 day, repairs 50% and at least 1 day. Only jobs of 1.5 days or more learn: builds, bay checks, the tank weld (4 to 5 days), leg/structure repair (2 days), header repair (3 days), and the Raptor refurb on pad level 1 (2 days). Rollout, lifts, cryo proof, tanking, data review, shop refurbs, kits, and 1-day fixes do not.
- **What earns Experience.** A finished build, check, or learning repair adds 1. A real test miss (cryo proof miss or burst, tanking miss, a lit static-fire miss, a hop miss or loss, Test to burst) adds 1 more to the build line of that vehicle, once per vehicle (`v.lessonTaken`). Scrubs, cancellations, and blocked starts never reach these paths.
- **Where you see it.** The build card, check and repair buttons, and their log lines show the time now and `(was …)` once it has dropped. Goals has a new `Program` tab listing each process with its Experience and time. New in-game Wiki page `Process learning`; Starfactory, Orbital Pad, Mega Bay, and Ship and Booster stages pages updated. Stage text now points at `0.25.0-stack`, `0.26.0-suborbital`, and `0.27.0-orbit`.
- **Pad level 3 looks different.** Six legs and a wide ring on the pad; a gantry shows while the work runs (Visual Upgrade Rule).
- **Save stays on version 2.** New fields `proc`, `padWorkUntil`, `objectives.pad_l3`, and per-vehicle `lessonTaken`. Old saves start every process at 0 Experience. If an old save shows a booster past the 14-engine fire (`fireStep >= 3`, a passed booster, or the `booster_14` / `pass_booster` goals), its pad becomes level 3 without paying the goal.
- **Differences from the design page:** (1) Learned times round to **whole days**, not 0.5 day, because bay jobs and builds tick once per day; a 2.5-day check would still take 3 days. So the second bay check still takes 3 days and the third takes 2; the second Super Heavy takes 14 to 19 days and the fifth onward about 11 to 15. (2) The pad level lives on the pad building (`level: 3`), not in a new `G.padLevel`. (3) The closed days show on the upgrade row before you confirm and on the Flight Planner once work starts, since the pad has to be empty to start.
- **Build review (Claude Opus, Microsoft Copilot, 2026-12-15), 5 fixes:** (1) the `Build the launch mount` goal now sits just before the 14-engine goal instead of right after `Raise the pad to level 2`; (2) `vehicleBusyUntil()` now waits for the mount work, so flights planned inside the 6 days slip and name `launch mount work`; (3) level 3 now draws differently from level 2; (4) the in-game Mega Bay page says checks get shorter with Experience; (5) the `Buy High Bay` hint shows on the nose tab only, not the Booster tab. Checked and left as is: scrubs never reach the Experience code; a lit fire over the pad thrust limit still counts as a real miss; Test to burst gives the +1 once; shop refurbs and kits give no Experience; old saves cannot get Experience from serial counters.
- Test hooks for `index.html?test`: `setPadLevel`, `upgradePadMount`, `setMfg`, `procXp`, `addProcXp`, `learnDays`; `snap()` now returns `padLevel`, `proc`, and `padWorkUntil`. A scripted headless run covered the unlock, both factory tabs, Experience on builds, the 14-engine lock, the rollout lock after 7 engines, the empty-pad rule, save and reload during the 6 days, the level 3 goal, a 14-engine fire on level 3, a miss adding Experience, skip landing on the mount day, and old-save migration, with no script errors.
- **Shipped 2026-12-16** after Tiago played the build in the browser and asked to ship it. Watch item for later rows: steel and money are tight at the 150 m landing, where High Bay (60), Mega Bay (90), a nose (40), and a booster (75) compete before the 10 km goal pays.
- **Docs in this close:** `VERSION`, README status, this section, archive snapshot, and the design page marked Shipped. Tiago updates `wiki/` (roadmap row Shipped and renumbered 0.25-stack / 0.26-suborbital / 0.27-orbit, Live tags, touched entries, History cards) and the `archive/MANIFEST.md` row directly in GitHub.

---

## 2026-12-16 — economy patch planned, difficulty modes (docs only, planned, no version bump)

**By:** Claude Opus (Microsoft Copilot)

**Version:** stays `0.24.0-booster` · planned, not built yet

- New patch row `0.24.1-turn-based-economy` planned before `0.25.0-stack`, design page `design-docs/0.24.1-turn-based-economy-design.html` (Design, with its first review). It builds the 2026-12-07 plan: days move only on End day, Skip, or a pad action, with one pad action per day. It adds daily overhead, money costs on rollout and tanking, cheaper bay checks, scrub costs, and game over with a keep-going-in-debt option.
- Tiago's direction: real-life numbers are flavour only; every number must make sense in the game and keep it challenging and fun.
- Starting money becomes the **program budget**, set by an **Easy / Medium / Hard** mode at New game (450 / 350 / 250, tune; raised the same day after a tidy and rough cash walk). Big milestones release one-time **milestone funding** and raise the monthly budget paid at the 30-day review.
- **Future feature (backlog):** more difficulty dials set by the mode, one at a time: overhead, interest and debt limit, weather and forecast error, part build spread, failure risk, and Experience gain.
- Game text will say **slot** everywhere; the word "berth" goes in the 0.24.1 build.
- Second patch row `0.24.2-serial-comparison-and-wear` planned for the factory comparison with the previous SN and base vs current on the rocket window.
- Later the same day the design review was written into the rules and the page marked **Ready for build**: rollouts and lifts become short animations whose result lands with the day; payroll is late (money stays at 0) before day 30, with game over only from day 30; overhead is crew 2/day plus High Bay, Mega Bay, the launch mount, and +1 per extra rocket parked in a bay; the range fee applies only on amber or red forecast days; debt has a credit limit of −250 and 1% daily interest; skipping cryo proof or tanking does not use the pad's day. Milestone grants are +100 (150 m), +150 (10 km), +60 (Ship), +90 (booster), and the monthly base grows from 30 to 110. A cash walk to *Pass a booster* has Medium never in debt (tidy and rough) and Hard dipping into debt.
- No game code changed in `index.html`. `VERSION` did not change.

---

## `0.24.1-turn-based-economy` — 2026-12-16

**By:** Claude Opus (Microsoft Copilot)

**Version:** `0.24.1-turn-based-economy` · design page `design-docs/0.24.1-turn-based-economy-design.html` (design review, build notes, and build review in §8, now Shipped) · previous game archived as `archive/index-0.24.0-booster.html`

- **Days move only on End day, Skip, or a pad action.** The real-time day clock, `dayMs()`, `G.speed`, `G.dayAcc`, and the 1x and 3x buttons are gone; the header has **End day**. Fills, static fires, and hops still play in real seconds. Roads and lifts are short animations (`ROAD_SEC` 2 s, `LIFT_SEC` 1 s) that no longer cost days.
- **One pad action per day.** Rolling to the pad, cryo proof, tanking, a static fire, a flight, a weather scrub of any of these, and scrubbing at the GO call each set `G.padDay` and `G.endDayPending`; the day ends by itself once every animation is over (`maybeAutoEndDay()`). Skip cryo proof, Skip tanking, returning to the bay, venting, buying, and starting builds, bay jobs, kits, and the launch mount are free and keep the day. Blocked starts (short ground tank, no room, stand-down, needs the launch mount) cost nothing.
- **Daily overhead**, paid in `dayTick()` after the jobs move: crew 2 (covers Starfactory, Mid Bay, the pad, and the first slot of every bay), +1 each for High Bay, Mega Bay, and the launch mount, +1 for each extra rocket parked in a bay (`parkedRockets()`). The header shows `−N/day` next to money, and the log prints `Day N. Overhead −X.`
- **Pad costs:** rollout 4, cryo proof 20 (as before), tanking 8, bay check 15 (was 20).
- **Scrubs:** a weather scrub spends the pad's day; the 3 money range fee applies only when the header lamp showed amber or red before the attempt (`scrubDay()`), otherwise the log calls it bad luck. A T-0 scrub vents the load, adds 0.05 bar of tank fatigue, and follows the same fee rule. Scrubbing at the GO call is your own call: the day is spent, no fee.
- **Program budget and modes:** New game screen with Easy 450, Medium 350 (default), Hard 250; the last pick is remembered. Milestone funding (`milestoneGrant()`): +100 soft 150 m tank landing, +150 soft 10 km landing, +60 passed Ship, +90 passed booster, scaled ×1.25 / ×1 / ×0.75 by mode. The 30-day review is now the monthly budget: a base of 30 that rises to 50, 70, 90, and 110 with those milestones, plus 12 per clean test.
- **Running out of money:** before Day 30 payroll is late and money stays at 0. From Day 30 an empty purse opens **Out of money** (day reached, best flight, SNs built, mode) with **Start over** and **Keep going in debt**. In debt: 1% interest a day (at least 1), credit limit −250 for steel, propellant, and pad work, and plots, slots, pad and tank upgrades, and the launch mount are locked while the balance is below 0. The Program tab shows `Debt run since Day N`, and the screen does not come back for that run.
- **Flight Planner and Skip:** new Money row, *if nothing else happens* (overhead, interest, and the monthly base), red where the run would go below 0 or past the credit limit; the Pad row marks `Pad used`; the note explains the range fee. Skip shows `Skip · N d · −X` and its title, lands on monthly budget days too, and from Day 30 stops on the last payable day.
- **Slot, not berth:** every bay panel, button, and Wiki line says slot (`Slot 1 · Empty`, `Add a slot`, `Slots (+40 steel)`, `Frees the slot`).
- **In-game Wiki:** `Time at Starbase` rewritten for End day, the pad action, and Skip; new page `Money and overhead`.
- **Save stays on version 2.** Removed `speed` and `dayAcc`. New: `mode`, `grants`, `monthBase`, `debt`, `gameOver`, `gameOverSeen`, `padDay`, `endDayPending` (not saved during a hop, because a reload never resumes a hop). Old saves load as Medium with money unchanged, the monthly base set from milestones already reached, and no grants paid back.
- **Differences from the design page:** (1) A rocket returning from the pad is in its slot when the animation ends, a few seconds later, not at the end of the day. (2) The Planner Money row does not forecast a planned flight's propellant, because propellant is paid when the ground tanks are filled, not when a flight uses it. (3) Skip also stops on monthly budget days. (4) Once a run chooses debt, debt mode stays on for the rest of the run: after paying it off the balance may go negative again without another game-over screen, which is what "only once" means in practice. (5) Pause stays; it now only holds animations.
- **Cash walk in the real game** (headless, scripted tidy campaign: no weather, every SN built well above its targets, one bay check per new SN after the first, two old SNs retired, tank upgrades before 150 m): lowest balance Easy 274 / Medium 174 / Hard 74, all on Day 12, never in debt; at *Pass a booster* on Day 115: 955 / 754 / 555. That is kinder than the design's model because a scripted run never fails a test, never scrubs, and needs few bay checks. Tiago's browser test should judge whether Hard is hard enough; the first numbers to tune would be the milestone grants or the monthly base, not the costs.
- Test hooks: `endDay(n)` moves days (`step()` now only plays animations and lets a pad action end its day), `setMode`, `setMoney`, `grant`, `keepGoingInDebt`, `overhead`, `skipPlan`; `setSpeed` and `dayMs` are gone. `snap()` adds `mode`, `monthBase`, `overhead`, `padUsedToday`, `endDayPending`, `debt`, `gameOver`, and `grants`. Scripted runs passed for the economy (49 checks across economy, GO call and scrubs, and the 0.24 booster, launch mount, and Experience regression) with no script errors.
- **Build review (Claude Opus, Microsoft Copilot, 2026-12-16), 4 fixes:** (1) In debt, the Cryo proof, shop refurb, and upgrade buttons were still greyed out by `G.money < cost` even though the rules allow borrowing down to −250; they now use `canPay()`. (2) A reload during a static fire or a flight kept `padDay` and `endDayPending`, so the player lost the day without the test happening (fires and flights are never resumed on reload); the save now frees the pad's day in that case. (3) The Flight Planner still offered today after the pad was used, so a flight planned for today could only open its GO call tomorrow without saying so; today is now marked Busy once the pad is used. (4) The in-game Mega Bay page still said checks cost 20 money; it now reads the live cost. Three more scripted checks cover the fixes.
- **Checked and left as is:** the end-of-day order (jobs, overhead, interest, monthly budget, then the money check); no game over before Day 30; scrubs still never use a seeded roll or give Experience; the range fee is decided before the wind is revealed; the mode screen covers the map until a mode is picked; Start over returns to it; old saves with `speed` and `dayAcc` load cleanly.
- **Watch item for Tiago's playtest:** the scripted tidy campaign never goes into debt even on Hard (lowest 74 on Day 12). Real play has failed tests, scrubs, and more checks, so it will be tighter, but if Hard still feels comfortable, lower the Hard grant multiplier (×0.75 → ×0.5) or the Hard budget before touching any cost.
- **Shipped 2026-12-16** on Tiago's request after the build review. The Hard-mode watch item stays open for his playtest.
- **Docs in this close:** `VERSION`, README status, this section, archive snapshot, and the design page marked Shipped. Tiago updates `wiki/` (roadmap: add the `0.24.1-turn-based-economy` row as Shipped and the `0.24.2-serial-comparison-and-wear` row as next, plus a backlog note for more difficulty dials; Live tags; the `mechanics`, `buildings`, and `home` entries in §5 of the design page) and the `archive/MANIFEST.md` row directly in GitHub.

---

## `0.24.2-serial-comparison-and-wear` — 2026-12-16

**By:** Claude Opus (Microsoft Copilot)

**Version:** `0.24.2-serial-comparison-and-wear` · design page `design-docs/0.24.2-serial-comparison-and-wear-design.html` (design review, build notes, and build review in §8, now Shipped) · previous game archived as `archive/index-0.24.1-turn-based-economy.html`

- **Build record.** When Starfactory finishes an SN it writes `v.build` (line, shape, day, card, and spread per system) and `G.lastBuild[line]`. Lines: hopper and tank share one, then nose, Ship, and Super Heavy.
- **Starfactory comparison.** While building, a *Building SNx* block compares today's card with the last SN on that line and says the SN takes the card as it is on the day it is finished. When it is done, the log gets one line (*SN2 vs SN1: Tank better by 0.3, Plumbing better by 0.1. Raptor and Landing the same. Still missing for the tank shape: …*) and Starfactory shows a *Last build* block with each part as better, worse, or same, in units with percent, plus the spread change. The first SN on a line says there is nothing to compare; the first tank SN says it compares with the last Starhopper.
- **Next step block.** Under the card: the next step (tank shape, nose prototype that needs High Bay, 10 km flight, Ship or booster qualification), each part still short with *now → target (gap to go)*, where the factory learns it, the 50 m permit when it is missing, and one line that bay checks do not teach the card. Built from the same targets as `cardMeets()`.
- **Rocket window.** Columns are now Part · Base · Current · Wear · Health. Base is the part as built (the build spread until a check or test writes it, no wear, no kit); Current is after wear plus any kit (`+kit`); Wear splits fatigue and repairable damage, and shows Raptor life. The Health bar shows Current as a share of Base only once both are exact. Gone: the gate column, the margin bar's gate tick, and the gate sentences. Kept: a part known to be short for the selected flight stays red, with a tooltip that names the flight (*Short for the 150 m hop. The pad shows the odds.*). Nose SNs: each Raptor row has its own Base, Current, and Wear with life and burns; header and relight read *Measured on the 10 km flight* until that flight.
- **Fleet window.** About 960 px wide with three tabs. *Active*: place, worst wear, a *Next* line built only from existing helpers (bay job left, needs the launch mount, pad used today), and *+1/day parked* on every extra rocket in a bay after the oldest; a *Record* button opens the service record beside the list. *Past SNs*: newest first, Lost or Retired, line, days in service, best flight or last test, and coloured test dots, with filters by line and by end; the service record shows header, end note, timeline, Base and last known per part, what it taught the factory, Experience from a miss, cost in steel and money, and the as-built comparison. *Records*: per line built, lost, retired, clean tests out of all tests, best flight, money and steel; program firsts with their day, or *Done before 0.24.2*. Under 900 px the record opens over the list with a Back button.
- **Where the numbers come from.** `teachFrom(v, …)` replaces all 23 direct `teach()` calls and adds each move to `v.taught`, so stage lessons (which write no log line) are counted. `chargeFor(v, money)` pays rollout, cryo proof, tanking, checks, and shop refurbs and adds them to `v.spent`; steel for the build, engine refurbs, and kits, the range fee inside `scrubDay()`, and the steel back on retire are added with `noteSpend()`. Events come from one list of 14 kinds (`EVENT_KINDS`), written next to every `testDays` row, every scrub, and every bay job; `G.firsts` is written where the goal pays.
- **Save stays on version 2.** New per vehicle: `build`, `history` (last 40 events), `historyOlder`, `builtDay`, `endDay`, `spent`, `taught`. New: `G.lastBuild`, `G.firsts`. Old saves load without them; older past SNs say *Service record starts at 0.24.2*.
- **In-game Wiki:** the Starfactory page explains the build record, the comparison, and that bay checks do not teach the card.
- **Differences from the design page:** (1) Costs that are not money (build steel, refurb and kit steel, the range fee, steel back on retire) are recorded with `noteSpend()` next to the existing payment instead of going through `chargeFor()`, because they are not paid through `payMoney()`; the totals are the same. (2) The Active tab's *Record* opens the record beside the list instead of a link inside the row. (3) The parts table keeps a fifth *Health* column for the bar.
- Test hooks: `compareLast(line)`, `missing()`, `record(name)`, `firsts()`. Scripted runs: 71 checks passed (the 0.24.1 economy, GO call and scrubs, 0.24 booster and launch mount, the 0.24.1 review fixes, and 15 new checks for build records, comparisons, the next-step block, per-SN money and steel, events, stage lessons, retire, save and reload, and firsts), plus render checks of the factory card, rocket window, and all three Fleet tabs during a full scripted campaign to *Pass a booster*, with no script errors. The 0.24.1 cash walk is unchanged (Medium lowest 174, Hard lowest 74).
- **Build review (Claude Opus, Microsoft Copilot, 2026-12-16), 2 fixes:** (1) The frame loop calls `renderFleetList()` every 0.3 s while a rocket moves or a build runs. With the longer lists and the record panel, that rebuilt the window while the player scrolled, jumping the list back to the top, and it also rebuilt the window while it was closed. Now a closed window is not rebuilt at all, an identical window is left alone, and scroll position is kept when the content does change. (2) The *Last build* block was lost on reload because `G.lastBuildView` was not saved; it is now saved and restored. Two more scripted checks cover the fixes.
- **Checked and left as is:** all 23 `teach()` calls go through `teachFrom()` and none are left; every `loseVehicle()` caller records a `lost` event except Retire, which records `retire`; every cost that belongs to one SN is recorded once (no double count of the range fee or engine refurb steel); debt rules still apply through `chargeFor()`; the next-step block reads the same targets as `cardMeets()`; the rocket window, the cutaway's red parts, and the pad's odds still agree; saves stay small (history capped at 40 events per SN); the 0.24.1 cash walk is unchanged.
- **For Tiago's playtest:** check the Fleet window at your usual window size (side by side from 900 px, record over the list below that), and whether the Past SNs dots read well past 10 SNs.
- **Shipped 2026-12-16** on Tiago's request after the build review, for PR and merge.
- **Docs in this close:** `VERSION`, README status, this section, archive snapshot, and the design page marked Shipped. Tiago updates `wiki/` (roadmap: mark `0.24.2-serial-comparison-and-wear` Shipped and `0.25.0-stack` as next; Live tags; the `buildings`, `vehicles`, and `mechanics` entries in §5 of the design page) and the `archive/MANIFEST.md` row directly in GitHub.

---

## `0.25.0-stack` — 2026-12-16

**By:** Claude Opus 5.5 (Microsoft Copilot)

**Version:** `0.25.0-stack` · design page `design-docs/0.25.0-stack-design.html` (design review, build notes, and build review in §8, now Shipped) · previous game archived as `archive/index-0.24.2-serial-comparison-and-wear.html` · wiki pages updated the same day with *Planned · 0.25.0-stack* entries

- **Tower (Orbital Pad level 4).** `upgradeTower()`: 150 steel, 8 days, pad closed, empty pad to start; needs pad level 3 and a passed Ship and a passed booster. +1 a day upkeep, goal *Build the tower* (60). The map draws a lattice tower beside the mount, scaffolding while it goes up, and two chopstick arms that close while a stack stands. When the second stage passes, the log now says to build the tower.
- **Tank farm level 3.** Once the tower is started, each ground tank can grow from level 2 to level 3 for 48 steel: 8,000 kg methane and 28,800 kg LOX, enough for the full stack load (7,604 / 27,378 kg).
- **Stack and destack.** Only the booster stands on the pad (`padHold()` stays one vehicle). The Ship gets status `stacked` and `v.stackedOn`, keeps its High Bay slot (`buildingId`), and is drawn on top of the booster. *Stack* (10 money) and *Destack* (6 money) are pad actions that keep the pad busy for 3 and 2 days; both are Experience processes (`stack` floor 1/3, `destack` floor 50%) on the Program tab. Stacking needs both stages passed, undamaged, empty, and idle; destacking needs no free slot. While stacked the booster's own pad buttons are replaced by a Stack card (both stages, fills with odds and cost, destack), and Return is not offered.
- **Partial fill and full wet dress rehearsal.** Pad actions; the booster takes status `wdr_partial` or `wdr_full` with `testLeft` 1 and both stages resolve in `finishWdr()` at the end of the day. Partial: 12 money, 1,901 / 6,845 kg, plumbing on both stages, ignores wind, repeatable (first clean: +4 plumbing data and opens the full rehearsal; repeats: +2 tank and plumbing data). Full: 20 money, the full load, tank and plumbing with stress 0.12 (through `stageStressFactor`), needs an open range (0.24.1 scrub rules, range fee on amber or red). 90% of the propellant drains back. Each stage rolls its own S-curve; a clean full rehearsal pays the goal (120), +100 milestone funding at Medium (`mwdr`), raises the monthly base to 130, and marks the stack Ready for flight.
- **Misses and bursts.** A miss damages the failing part (the lowest-odds part on the stage that failed), writes it exact, adds miss data, teaches with the wide cap, and gives that stage's line +1 Experience; fills are blocked until the stage is destacked and repaired, and the stack's pass record clears. On the full rehearsal, a tank more than 0.6 bar under its gate bursts: that stage is lost, the other takes 0.6 bar of tank damage (a surviving Ship goes back to its slot, a surviving booster waits on the mount to Return), and the range closes for 5 days.
- **Records and screens.** New event kinds `stack`, `destack`, `wdr_partial`, `wdr_full` on both stages' service records (dots U and W, legend updated); Records counts fills as tests and lists the tower, first stack, and first full rehearsal as program firsts. Fleet Active rows say *Stacked on SH 1*, *Partial fill next*, or *Ready for flight*; the rocket window shows *Stacked with …* with a button to the other stage. The Planner Pad row shows *Tower work*, *Stack*, *Destack*, and *WDR*; Skip lands on the day each ends. New goals in order after *Pass a booster*: tower, stack, partial fill (40), full rehearsal. In-game Wiki: Orbital Pad page updated, new page *The stack*.
- **Save stays on version 2.** New: `padWork` (kind of the timed pad job), `stack` (`boosterId`, `shipId`, `since`, `partials`, `partialClean`, `wdrClean`, `ready`), per-vehicle `stackedOn`; pad level may be 4 and tank levels 3 (the loader used to clamp tanks to level 2). A stack whose booster or Ship is gone falls apart on load and the Ship goes back to its slot. The old loader line that cleared pad work on any level 3 pad now only clears launch-mount work.
- **Differences from the design page:** (1) The tower, stack, and destack jobs share the 0.24 pad-work timer (`G.padWorkUntil` plus `G.padWork.kind`) instead of separate `G.towerWorkUntil` and `G.stackJob`, so the Planner, Skip, rollout lock, and busy rules all work unchanged. (2) A qualified stage rolled back to the pad now stands *ready* instead of *on_pad*, because otherwise a passed booster brought back after the tower work would be asked for a new cryo proof; a passed stage has nothing left to test. (3) A failed stage's culprit is its lowest-odds part, from one roll per stage, rather than a weighted draw. (4) After a booster burst, the Ship is back in its slot at once, not at the end of the day.
- Test hooks: `upgradeTower`, `stackShip(name)`, `destack`, `wdr(kind)`, `wdrChance(kind)`, `stackState`, `setPassed(name)`, `setTankLevels(n)`; `setPadLevel` allows 4; `snap()` adds `padWorkKind`. Scripted runs: 124 checks passed after the build review (112 at build) with no script errors, including 33 new stack checks (tower lock and cost, tank farm level 3, reload during tower work, overhead, passed booster ready on the mount, stack as a pad action, locked Return, no fill during the stack job, stack Experience and goal, full locked before a partial, partial clean and 90% drain, weather scrub of the full rehearsal, full clean with goal and base 130, records and firsts, reload while stacked, destack, a plumbing miss blocking fills, and a booster burst), and render checks of the pad Stack card, Fleet, rocket window, Planner, Wiki, and map.
- **Cash walk, scripted tidy campaign to a clean full rehearsal (Day 136):** Easy 1,133, Medium 907, Hard 683 money at the end; at the tower (Day 129) Medium 679 and Hard 480. A tidy run is comfortable here; real play (fills that miss, repairs, a second Ship) will be tighter. If Hard still feels easy, raise the tower cost first, as the design says.
- **Build review (Claude Opus 5.5, Microsoft Copilot, 2026-12-16), 2 fixes:** (1) A burst on the full rehearsal still drained 90% of the load back to the ground tanks, as if nothing had happened; the propellant now drains back only when nothing burst, and a burst loses the whole load (7,604 kg methane and 27,378 kg LOX), which makes the burst hurt the way the design meant. (2) The in-game Propellant page listed ground tank levels 1 and 2 only; it now lists level 3. Twelve more scripted checks cover the review.
- **Checked and left as is:** a stacked Ship refuses Retire, bay checks, Test to burst, kits, and repairs (they all need `in_bay`); its High Bay slot stays held, so a second Ship waits at the factory when High Bay has one slot; the booster cannot Return or fire while stacked; a booster that misses a fill can be destacked and Return to Mega Bay for repair; after a Ship burst the booster waits on the mount and Returns once vented; Skip lands on the day a stack job ends; overhead counts the tower and a parked second Ship; debt rules apply to every new cost; old saves load with no stack; the 0.24.2 records, 0.24.1 economy, and 0.24 booster checks all still pass.
- **Not built, for later:** the fills have no fill-bar animation on the map (the result simply comes at the end of the day); the design called the animation optional ("only for the look").
- **For Tiago's playtest:** whether stacking feels like a big moment on the map, and whether Hard is tight enough after the tower (480 money left in the tidy scripted run).
- **Shipped 2026-12-16** on Tiago's request after the build review, for PR and merge. No browser test was reported before the close; a problem found in play goes into a small patch.
- **Docs in this close:** `VERSION`, this section, the design page marked Shipped, and all six `wiki/` pages: every *Planned · 0.25.0-stack* entry is now *Live · since 0.25.0-stack*, the Live tag reads `0.25.0-stack`, the numbers were checked against the build (and the burst now loses the whole load), the roadmap row is Shipped with `0.26.0-suborbital` next, and the History `wet-dress` card moved to Now. Tiago adds the `README.md` status line, the archive snapshot `archive/index-0.24.2-serial-comparison-and-wear.html`, and the `archive/MANIFEST.md` row in GitHub.

---

## `0.25.1-pacing` — 2026-12-16

**By:** Gemini (Neon) (Web)

**Version:** `0.25.1-pacing` · design page `design-docs/0.25.1-pacing-design.html` (Design, Design review, Build notes, Build review, and playtest polish in §8, now Shipped) · previous game archived as `archive/index-0.25.0-stack.html`

- **Active-job clock and pause separation.** Replaced `G.endDayPending` / `maybeAutoEndDay()` with a unified frame-loop day clock (`1.2 s/day`, `0.25 s/day` in `?test`) that runs automatically whenever active jobs exist (`hasActiveJobs()`) and stops on its own whenever a job finishes, a stand-down ends, a monthly budget pays, a GO call triggers, or money runs out. Open modals pause ticking via derived `anyModalOpen()` without overriding manual `G.paused`. The header shows a three-state **Running / Paused / Idle** pill next to Day.
- **Concurrent Active Queue.** Replaced `#job-note` with a clickable **Active Queue** card displaying all five concurrent yard tracks (Starfactory, Site Crew, Bays, Transporter, Orbital Pad) with days left; hides automatically during flights (`.hop-on`) to keep the 1280×800 HUD clear.
- **Site Crew construction timers (`G.siteJob`).** Plots now take construction time (2 days for Starfactory, Mid Bay, Orbital Pad; 4 days for High Bay; 5 days for Mega Bay), bay slots and tank upgrades take 2 days, Pad level 2 takes 3 days (pad empty and closed), and launch mount (6 d) and tower (8 d) move onto `G.siteJob`, leaving `G.padWork` strictly for chopsticks stack/destack. Under-construction buildings render with scaffolding and do not charge hall/mount upkeep until finished.
- **Multi-day rollout state.** Factory → Bay (1 d), Bay → Pad (1 d, or 2 d for Super Heavy), Pad → Bay (1 d), and post-hop return (1 d) now occupy the Transporter and track occupancy directly on vehicle fields (`rollLeft`, `rollDest`, `rollDestId`, `rollSlot`) across `bayLoad()`, `baySlotTaken()`, `returnClaim()`, `padBusy()`, `padEmptyForWork()`, and `vehicleBusyUntil()`. Rolling vehicles stay visible on the map until arrival.
- **Cached seeded weather fronts.** Replaced the repeating 10-day sky table in `weatherOn(day)` with memoized seeded multi-day fronts (`G.weatherCache`): Fair windows (7–15 kn, 2–3 d), Wind fronts (19–30 kn, 2–4 d), and Gulf storms (32–42 kn, 2–3 d), with Days 1–4 Fair and a guaranteed Fair window after every storm.
- **Post-build cadence bonus.** Flight and qualification goals (`hop`, `hop_25`, `hop_50`, `hop_150`, `hop_tank`, `hop_10km`, `pass_ship`, `pass_booster`, `wdr_full`) and milestone grants (`m150`, `m10k`, `mship`, `mboost`, `mwdr`) now pay a 60% base floor plus a 40% speed bonus that holds full during a campaign grace window (10 d Hopper/Tank, 16 d `hop_tank` and Super Heavy, 12 d Nose and Ship, 10 d from stack completion for WDR) and decays 4% per extra day. Legacy SNs missing `builtDay` keep 100%. Shown on the Rocket Window, Orbital Pad card, and Flight Planner header.
- **Full-sequence animation skips.** Added a bottom-center **Skip animation** bar (shortcut `Space`, guarded against focused controls and open modals) that resolves an entire chained fill/fire/hop or road/lift sequence in one click and always unlocks the hop camera, plus a header **Anim: 1x / 3x / Off** speed toggle persisted in `localStorage`.
- **Save v2 & test hooks.** Save stays on version 2 with additive fields (`siteJob`, `animMode`, per-building `buildLeft`/`buildTotal`, per-vehicle `rollLeft`/`rollDest`/`rollDestId`/`rollDestStatus`/`rollSlot`, `stack.stackedDay`) and automatic migration of in-progress `0.25.0` `mount`/`tower` `padWork` saves into `G.siteJob`. Added `__sb.setAnimMode()`, `__sb.skipAnim()`, and `__sb.cadence()`; `snap()` adds `clockState`, `running`, `animMode`, and `siteJob`. In-game Wiki pages *Time at Starbase* and *Money and overhead* updated.
- **Build review (Gemini (Neon) (Web), 2026-12-16), 6 fixes:** (1) Removed 7 stale `if (G.paused)` guards in `cryoProof()`, `tankingRun()`, `staticFire()`, `skipCryoProof()`, `skipTankingRun()`, `executeHop()`, and `startLaunch()` that blocked pad ops after `dayTick()` auto-paused; (2) Added `0.25.0` mid-rollout save migration in `applySave()` so legacy rolling vehicles populate `rollLeft`/`rollDestId` or return to bay cleanly; (3) Updated `nextShape()`, Starfactory/Bay inspectors, and Land plot cards to respect `buildingReady()`, `transporterBusy()`, and `G.siteJob` (showing plot build days); (4) Disabled header Pause while Idle and synced `#clock-pill` immediately on `clockState()` changes; (5) Added `cadenceGoalFor(v)` so `hop_tank` displays its 16-day grace and already-passed unstacked stages hide the decay line; (6) Updated `placeLabel()`, `fleetNextLine()`, and `__sb.snap()` with rolling destinations, days left, and `padClosedUntil`. Weather simulation over 10,000 seeded days verified 42.8% Fair / 33.3% Wind / 23.9% Storm, Pad L1 48.0% open, Pad L2 70.3% open, and 0 Fair-after-Storm violations.
- **Playtest polish (Gemini (Neon) (Web), 2026-12-16):** Starting a bay job inside the Rocket Window now sets `G.rocketSheetLive` so days tick live inside the modal (showing `Day N · ● Running`) and auto-pause on completion while opening the sheet to read still pauses. De-crowded the top-right bar to 4 time controls (`● Day N` with integrated status dot, `Pause`, `End day`, compact `Skip · N d`), moved the mode tag beside the version label in the center, moved `Anim` and `Reset` into a stacked footer tool strip beside `Wiki`, made `Flight planner` always visible in the Orbital Pad right column, and made the top-left Range/Wind readout clickable to open Planner.
- **Shipped / frozen 2026-12-16** after Tiago's browser playtest and UI polish pass. **Docs in this close:** `VERSION`, `README.md`, `IMPLEMENTATION_LOG.md`, `archive/index-0.25.0-stack.html`, `archive/MANIFEST.md`, `design-docs/0.25.1-pacing-design.html` marked Shipped, and all six `wiki/` pages updated (`Live 0.25.1-pacing`, roadmap rows for `0.25.1-pacing`, `0.25.2-hardware`, and `0.25.3-program-ui`, plus backlog note for the lean Logs & Run Export modal in `0.25.2-hardware`).

---

## `0.25.2-hardware` — 2026-12-16

**By:** Gemini 4 Neon (Web)

**Version:** `0.25.2-hardware` · design page `design-docs/0.25.2-hardware-design.html` (Design, Design review, Build notes, Build review, and playtest tuning in §8, now Shipped) · previous game archived as `archive/index-0.25.1-pacing.html`

- **Defect Check vs Rework flow.** Replaced "Shop Refurb" with **Rework** across UI, logs, Fleet events, and Wiki. Checked undamaged parts sitting below or straddling their target now display `Defect` or `Low margin` tags and a dedicated **Rework** button (`10–20 money + 1–2 steel`, `2–3 days`, `+3` data) with separate `btn-rework-*` and `btn-repair-*` handlers inside a 152 px action column so 9-row 3-Raptor nose sheets fit 1280×800 cleanly.
- **Costly steel + money damage repairs.** Added proportional steel + money costs to all post-test damage repairs (`Tank` 6–10 st + 10 m, `Plumbing` 2–5 st + 6 m, `Landing/Structure` 5–9 st + 8 m, `Header` 5 st + 8 m, `Relight` 3 st + 8 m) and rebalanced Raptor refurbs (`14 st + 10 m` single, `8 st + 6 m` per nose engine, `16/22 st + 12/16 m` Ship/SH) with atomic steel + money validation and debt access via `canPay()`.
- **Dropped "gate" wording.** Removed every player-facing occurrence of "gate" from Starfactory, Rocket Window, logs, and in-game Wiki in favor of plain targets.
- **Condition vs Wear cleanup.** Replaced the blank `Health` column with a 3-tone **Condition** bar (green usable, red repairable damage, muted amber permanent fatigue) using explicit per-system physical scales (zero secret-rating leak; fresh SNs start at 100%), and switched clean Wear text to `Fresh`.
- **Iterative Raptor Program in Starfactory.** Replaced the single-vehicle `Raise Raptor thrust` button on the Rocket Window with a 4-step Starfactory Raptor Program (`1.0 → 1.1 Chamber → 1.2 Turbopump → 2.0 Simplified`, blocked in debt, running on `G.factoryJob` without needing an empty hold) that permanently raises thrust cards, manufacturing data, and engine life (`180 → 200 → 220 → 240 s`) for all future SNs via per-vehicle `v.raptorRev`, `engineMaxLifeS(v)`, and safe lazy-card initialization.
- **Lean Logs & Run Export modal.** Added a reconciled cash ledger (`G.ledger`, including pre-Day-30 `forgiven` late payroll) and chronological dated run log (`G.runLog`, capped at 400 entries) in Save v2, exposed via a footer **Logs** button beside `Wiki` (`Copy report`, `Download .txt`, `Show text`) and a **Copy run report** button inside the **Out of money** modal. Added `__sb.upgradeRaptor()`, `__sb.runReport()`, and `__sb.ledger()`.
- **Build review (Gemini 4 Neon (Web), 2026-12-16), 8 fixes:** (1) Fixed fatal unescaped newline in `buildRunReport()` `lines.join("\n")`; (2) Stopped forcing `raptorRev = 3` on Ships, Boosters, and legacy `engineTier >= 2` vehicles so unresearched stages do not get 240 s life for free and pre-`0.25.2` saves load cleanly at 100% Condition (`180/180 s`); (3) Added `ledger.sinceDay` to annotate migrated pre-`0.25.2` saves in the Logs modal and run report; (4) Added `condPcts()` so Condition bar segments always sum to exactly 100%; (5) Cleaned dead bar code and `#btn-engine` binding, added `atCard`/short-cost/repair-before-rework tooltips across all rows, and removed the misleading disabled `OK` button on untested parts; (6) Fixed `fallbackCopy()` targeting hidden `#logs-raw-box` from `#broke-ask` and added signature/scroll/raw-box caching to `renderLogsModal()`; (7) Synced `wikiThrust()` to the Starfactory Raptor Program and `recordHtml()` to say `rework`; (8) Clamped `job.rev` in `jobSave()` and added `__sb.startRework()`/`startRepair()` + `snap().factoryJob.rev`.
- **Playtest fixes (Gemini 4 Neon (Web), 2026-12-16, from Day 77 run log):** (1) Fixed `teach()` so strong SNs that already beat target still advance an unfinished factory card toward target (and return the exact clamped delta); (2) Fixed `dayTick()` so post-hop 1-day inspection no longer completes on the same tick as the return roll; (3) Updated Day 1 startup tip to reference the footer `1x / 3x / Off` toggle beside Wiki.
- **Manufacturing spread & Check QA tuning (Gemini 4 Neon (Web), 2026-12-17):** Widened initial factory build spreads and raised mature residual spread floors across all systems and Ship/Booster stages (`Tank ±1.0 → ±0.4 bar`, `Plumbing ±0.45 → ±0.20 kg/min`, `Raptor ±60 → ±25 kN`, `Ship ±85 → ±35 kN`, `Booster ±95 → ±40 kN`, `Landing/Header ±0.9 → ±0.4`, `Relight ±0.50 → ±0.20 s`), calibrated and clamped Check 1/2 bands (`0.6/0.2`, `0.25/0.10`, `36/12`) to `[buildMin, buildMax]` so Bay Checks strictly narrow uncertainty, and enabled Rework for low-margin checked parts (`z < 0.5`) so QA checks stay valuable on high-stakes missions and contracts.
- **Shipped / frozen 2026-12-17** after Tiago's browser playtest and spread/QA tuning pass. **Docs in this close:** `VERSION`, `README.md`, `IMPLEMENTATION_LOG.md`, `archive/index-0.25.1-pacing.html`, `archive/MANIFEST.md`, `design-docs/0.25.2-hardware-design.html` marked Shipped, and all six `wiki/` pages updated (`Live 0.25.2-hardware`, roadmap row Shipped with `0.25.3-program-ui` next, Logs & Run Export backlog note removed).

---

## `0.25.3-program-ui` — 2026-12-17

**By:** Gemini 4 Neon (Web)

**Version:** `0.25.3-program-ui` · design page `design-docs/0.25.3-program-ui-design.html` (Design, Pass 1 & Pass 2 Critic design review, Build notes, Pass 2 Critic build review, and Day 155 playtest fixes in §8, now Shipped) · previous game archived as `archive/index-0.25.2-hardware.html`

- **Compact Rocket Window (Blueprint Cockpit).** Redesigned `#rocket-sheet` to a `940 px` two-column cockpit: a `172 px` left Blueprint Rail holding the vehicle SVG cutaway on a dot-grid, compact vehicle Specs (`Dry mass`, `Flight mass`, `Raptor rev & Isp`, `Thrust`, `Engine mass`, `Burns`), side-by-side `Retire +Nst` / `Burst 1d` buttons when in bay, and wiki link; beside a clean right pane with contextual-only status banners (no empty `0 kg` fuel row) and a 5-column Parts Matrix (`Part · Built → Now · Wear · Condition · Bay actions`) with inline cost buttons and zero `<tr class="sub">` row bloat so 9-row 3-Raptor Nose SNs fit `1280×800` cleanly.
- **Unified 5-tab Program Hub (`#program-sheet`).** Consolidated the separate Fleet, Goals, Experience, and Logs modals into one fixed-frame `980 × 680 px` tabbed modal (`Fleet · Progression · Goals · Experience · Logs`). Kept the `Goals` (left), `Fleet` (right), and `Logs` (footer) buttons in place as deep-link tab launchers that toggle closed when re-clicked.
- **Zero-leak SN-to-SN Progression Graph (`Progression` tab).** Added an inline SVG progression chart per line (`Hopper & Tank`, `Nose`, `Ship`, `Booster`) and system (`Tank`, `Plumbing`, `Raptor`, `Landing`/`Structure`, plus `Header` and `Relight` on Nose) plotting build cards, narrowing spread envelopes, target lines with directional target-zone shading (`↓ lower is better` on Plumbing/Relight), and live `Next` card previews. Measured dots plot strictly as-built ratings when `sysExact(v, k)` is true (all 3 engines exact for Nose Raptor) with zero secret-rating leak and zero lazy-card side effects; clicking any SN jumps straight to its Service Record. Retains Per-line Summary and Program Firsts below the chart.
- **Upgraded Goals, Experience, and Filterable Run Log.** Goals adds a completion progress bar (`X of 22`) and `All / Open` filter; Experience adds a Raptor Program / Monthly Budget / Standing status strip and horizontal learning-floor progress bars; Logs adds a visual stacked Cash Ledger spend bar, category filter chips (`All · Flights · Pad · Bay · Factory · Economy · Scrubs`), live text search that preserves input focus across ticks, and `Newest / Oldest` sort alongside `Copy report` / `Download .txt`.
- **Fixes & test hooks.** Fixed the carried-over duplicate `#broke-copy` ID in `#broke-ask` by renaming the Out-of-money export button to `#broke-export` and routing `fallbackCopy()` through `G.programSheet && G.programTab === "logs"`. Added `__sb.openProgram(tab)`, `__sb.closeProgram()`, and `__sb.progressionData(line, key)`. Zero save format changes (Save v2 fully compatible with `0.25.2-hardware`).
- **Critic build review (Gemini 4 Neon (Web), 2026-12-17), 7 fixes:** (1) Raised `#wiki-sheet` to `z-index: 50` so Wiki links inside the Rocket Window and Program Hub open on top instead of hidden underneath; (2) Added `compactSpan()` en-dash range formatting with a single trailing unit in `partRowHtml()` and `engineRowHtml()` so worn/damaged rows stay crisp and single-line; (3) Shortened Nose Blueprint Rail Thrust readout to `N/3 tested` to prevent `172 px` rail overflow; (4) Fixed Progression SVG X-axis label crowding at 11+ SNs and quantized/deduplicated Y-axis ticks via `qv()`; (5) Switched `progressionData()` legacy spread fallback to pure `previewLineSpread()`; (6) Added `G.money` and `overheadPerDay()` to the Logs tab signature and toggled `Show text` / `Hide text`; (7) Removed obsolete `#fleet-sheet` / `#goal-sheet` / `#logs-sheet` CSS rules, `G.goalTab`, and dead `#btn-structure` binding.
- **Playtest fixes (Gemini 4 Neon (Web), 2026-12-17, from Day 155 run log):** (1) Tightened `partFixAllowed()` so undamaged Raptors above 50% life (and above the next hop's burn, with >1 burn left on nose SNs) no longer display a tempting `Refurb` button right after a 5-second static fire; (2) Awarded `+8` tank manufacturing data on non-stage `Test to burst` (matching cryo-proof bursts) and updated the `Burst` tooltip to warn when the tank card is already at target.
- **Shipped / frozen 2026-12-17** after Tiago's browser playtest (Day 155 run report) and two UX/data polish fixes. **Docs in this close:** `VERSION`, `README.md`, `IMPLEMENTATION_LOG.md`, `archive/index-0.25.2-hardware.html`, `archive/MANIFEST.md`, `design-docs/0.25.3-program-ui-design.html` marked Shipped, and all six `wiki/` pages updated (`Live 0.25.3-program-ui`, roadmap row Shipped with `0.26.0-suborbital` next, shipped `Card history` backlog note removed).

---

## `0.26.0-orbit` — 2026-12-17

**By:** Gemini 4 Neon (Web)

**Version:** `0.26.0-orbit` · design page `design-docs/0.26.0-orbit-design.html` (Design, Pass 1 & Pass 2 Critic design review, Build notes, and Pass 1 & Pass 2 Critic build review in §9, now Shipped) · previous game archived as `archive/index-0.25.3-program-ui.html`

- **Water Deluge & launch mount damage.** Added the **Water Deluge** Orbital Pad upgrade (`70 steel`, `5 days` on `G.siteJob` with `kind: "deluge"`, empty pad, `+0/day` upkeep, blocked in debt, pays `40 money` goal `Build the water deluge`) unlocked once the Tower (Pad level 4) is up. Launching Flight 1 without it is allowed once, applies a surfaced `−0.25` reliability penalty on Liftoff & Climb (concrete debris / engine-out hazard), tears up the launch mount for 6 visible repair days (`G.padRepairUntil = G.day + 6`, ticking in parallel with any 5-day range stand-down), and locks further full-stack launches (`G.delugeRequired`) until the deluge plate and pumps are installed.
- **Hot-Staging Ring.** Added the one-time **Hot-Staging Ring** program upgrade in Starfactory (`40 steel`, `3 days` on `G.factoryJob` with `kind: "hotstage"`, blocked in debt, unlocked once Tower is started or up, pays `30 money` goal `Fit the hot-staging ring`). Without it, stage separation rolls a visible `45%` baseline and the debrief names the missing ring; installing it fits the vented ring across current and future stacks and moves separation onto an S-curve of Booster structure and Ship thrust with a `+0.35` bonus.
- **7-day waiting-stack readiness window.** Resolved the waiting-stack backlog item: passing full WDR sets `G.stack.readyUntil = G.day + 7` (`Ready · N d left` on the stack card and Rocket Window). Letting a stack sit past its window expires readiness and requires a 1-day partial fill (`12 money`) to re-qualify for 7 fresh days with zero extra manufacturing data or factory teaching so parked stacks cannot farm data.
- **Full-stack launch to orbit & 5-phase Flight Watch.** Enabled full-stack launches (`7,604 kg` CH4, `27,378 kg` LOX) through the 7-day Flight Planner and manual GO/Scrub call (exact `±2 kn` morning wind band, `28 kn` pad limit, zero-leak total orbit odds interval and phase breakdown via `playerKnownRange()`). Orbital T-0 scrubs vent propellant, add `0.05 bar` tank fatigue and `scrub_t0` events to both stages, and keep `G.stack` intact. Watch runs 5 phases (`T-10 Count` → `Liftoff & Climb` → `Max-Q` → `Hot-Staging Separation` / `Stage sep` → `Ship Burn to Orbit`, ~22 s at 1x, one-click `Space` skip) using `peekSeeded()` with reload-safe `status = "stacked"` restoration while in flight.
- **Orbit Cards, `Orbited` records, & Phase 0 Complete modal.** Reaching Low Earth Orbit (`210 km`, `7.80 km/s`) marks both stages `v.orbited = true` (shown as green `Orbited` with event dot `O` across Fleet Past SNs, Service Records, Per-Line Summary, Progression tooltips, and Run Report), frees bay slots, adds `+10` data to all Ship and Booster systems, logs factory lessons, appends an **Orbit Card** (`day`, `flight`, `booster`, `ship`, `payloadT`), pays the cadence-scaled `200 money` `Reach Low Earth Orbit` goal, and opens the celebratory **Phase 0 Complete** modal (`#orbit-win-ask`, first orbit only, with stats, `Copy Run Report`, `Keep playing`, and `Start new game`). Lost stacks destroy both stages, close the range for 5 days, add `+12` data to the culprit system (`+6` others), teach stage cards forward, and grant `+1` build-line Experience.
- **Save v2 & test hooks.** Additive Save v2 fields (`deluge`, `delugeRequired`, `padRepairUntil`, `hotStageRing`, `orbits`, `phase0CompleteSeen`, `stack.readyUntil`, `v.orbited`, new objective keys) load `0.25.3-program-ui` saves cleanly; updated `buildRunReport()` and added `__sb.upgradeDeluge()`, `__sb.upgradeHotStage()`, `__sb.orbitChance()`, and `__sb.launchOrbit()`.
- **Critic build review (Pass 1 & Pass 2, Gemini 4 Neon (Web), 2026-12-17), 12 fixes:** Pass 1 (6): stripped 3 exclamation marks in orbital logs; split `orbitClock` from `hopClock` in Inspector; suppressed `drawHopMark()` beach dot during orbital ascent; added `padWorkOn(G.day)` guard in `wdrBlockedWhy()`; stopped `__sb.openGoCall("orbit")` from coercing to `NaN`; synced build notes. Pass 2 (99-hunk diff audit, 1 blocker + 5 high/medium): scaled `drawOrbitStack()` (`s = 0.28`, capped climb, tighter separation gap, scaled plumes) to fix viewport clipping at `1280×800`; fixed 5 missed `v.orbited` UI/snap checks (`fitWord()`, `recordHtml()`, `progressionData()`, `placeLabel()`/`slotRow()`, `snap()`); updated expired-readiness copy in `placeLabel()` and `renderRocketSheet()`; wired `logLesson()` on both orbital success and failure; switched phase 3 label to `Stage sep` without ring; fixed Active Queue `padWork` label so it never duplicates `Mount repair`.
- **Shipped / frozen 2026-12-17** after Tiago's sign-off. **Docs in this close:** `VERSION`, `README.md`, `IMPLEMENTATION_LOG.md`, `archive/index-0.25.3-program-ui.html`, `archive/MANIFEST.md`, `design-docs/0.26.0-orbit-design.html` marked Shipped, and all six `wiki/` pages updated (`Live 0.26.0-orbit`, roadmap row Shipped with `0.26.1-polish` next, resolved waiting-stack backlog note removed).

---

## `0.26.1-polish` — 2026-12-17

**By:** Gemini 4 Neon (Web)  
**Version:** `0.26.1-polish` · Phase 0 balance, UX freeze, and playtest-driven closeout  
**Design:** `design-docs/0.26.1-polish-design.html`

- **Tank / 50 m permit softlock fix & legacy save recovery.** Required `G.permit >= 150` alongside the four Tank card thresholds in `nextShape()` before switching Starfactory from Hopper to Tank SNs, and updated `missingFor()`, `factoryCardHtml()`, `factoryProgressHtml()`, and `buildRunReport()` to state the 150 m permit requirement clearly. Opened `[50, 150]` in `heightsFor()` for any Tank SN when `G.permit < 150` so existing Day-96 saves with Tank SNs on a 50 m permit can fly 50 m immediately and unlock 150 m; tracked 150 m soft landings separately via `v.hops150` so `hop_tank` and its cadence goal never pay prematurely after a 50 m recovery hop.
- **Open-ended learning & escalating milestone gates.** Removed the artificial per-height probability ceilings (`0.92 / 0.84 / 0.78`) in `sysPassProb()` in favor of one unified ceiling (`min(1, 0.96 + mfgData * 0.001)`) against escalating hardware gates on `HOP_PROFILE` (`1487 / 1525 / 1565 / 1590 kN`, `1.10 / 0.80 / 0.55 / 0.40 kg/min`, `1.6 / 2.0 / 2.5 / 3.0 m/s`), lowered the SN1 starting card (`5.8 bar`, `0.95 kg/min`, `1510 kN`, `1.8 m/s`) so 25 m opens around ~69% and 50 m demands genuine iteration and Raptor upgrades, and removed the hard stop in `teach()` so measured tests past target continue advancing by `postStep` (`2×` on failure/burst) up to physical bounds (`9.5 bar`, `0.05 kg/min`, `1950 kN` Hopper/Tank, `2350 kN` Nose/Stage, `5.5 m/s`, `5.5 bar` header, `0.30 s` relight). Capped Nose throttled hold-down load in `mountLoadKn()` at `Math.min(2400, Math.round(avg * 1.5))` so high-thrust Nose SNs still clear Pad L2 while exceeding Pad L1.
- **Right-column 2-tab Inspector redesign & Pad L1 guardrail.** Split Starfactory into `Build | R&D` (compact 1-row-per-system card table, active job or hold, and amber Pad L1 warning before building Nose, Ship, or Booster on `Build`; Raptor Program, Hot-Staging Ring, next-shape gaps, and last SN comparison on `R&D`) and Orbital Pad into `Ops | Upgrades` (2-column status grid, active vehicle ops, and propellant fills on `Ops`, dropping redundant 30-day fire rows and the duplicate Flight Planner button; Pad L2–L4, Water Deluge, and Tank Farm L2–L3 on `Upgrades` with availability-gated badge pills).
- **Named funding callouts, hotkeys, & post-150 m economy smoothing.** Wired `fundGoal()`, `fundNamed()`, and `milestoneGrant()` to print exact goal/milestone names in the run log, emit non-blocking stacking canvas toasts (`#fund-toasts`, auto-fade + click dismiss), persist `goalPaid` / `milestonePaid` in Save v2, and show payout badges plus a Company Milestones strip in Program Hub → Goals. Added building hotkeys (`1`–`5` with Land keycap badges) and modal hotkeys (`P` Planner, `F` Fleet, `G` Goals) guarded against inputs, modifiers, blocking dialogs, and open Rocket Windows. Raised `MILESTONES.m150.grant` (`100 → 140` at Medium) and `GOAL_PAY.hop_50` (`40 → 60`) to smooth the post-150 m High Bay + Pad L2 expansion step. Added `__sb.setTab()` and `__sb.toasts()`.
- **Critic build review (Pass 1 & Pass 2, Gemini 4 Neon (Web), 2026-12-17), 9 fixes + 3 cleanups:** Pass 1 (3): wrapped Orbital Pad `Upgrades` in `<div class="upg">`; added active R&D progress bar at the top of Starfactory's `R&D` tab; synced remaining in-game Wiki thrust strings (`1487 / 1525 / 1565 kN`). Pass 2 (6 fixes + 3 cleanups): routed `Goal complete:` and `Milestone funding:` log lines first in `logCategory()` so payouts stay in `Logs → Economy`; clamped Raptor Program increments in `finishFactoryJob()` and `ensureNoseCard()` to `sysBound()` and `SYS.relight.bound`; aligned `padTestChance()` tanking leak gate for Day-96 Tank SNs (`permit < 150`) with `sfBarKn()`; gated Orbital Pad `Upgrades` badge pills on `padEmptyForWork() && !padWorkOn(G.day)` and `!fluidsMoving()`; offset `#fund-toasts` under `#map-wrap.hop-on` (`top: 68px`) to clear `#hop-count`; guarded hotkeys with `G.rocketSheet == null`; reset Inspector `scrollTop` on tab switches; removed dead `#btn-plan-pad` listener and stale `0.26.0-orbit` Wiki copy.
- **Shipped / frozen 2026-12-17** after Tiago's sign-off, closing Phase 0. **Docs in this close:** `VERSION`, `README.md`, `IMPLEMENTATION_LOG.md`, `archive/index-0.26.0-orbit.html`, `archive/MANIFEST.md`, `design-docs/0.26.1-polish-design.html` marked Shipped, and all six `wiki/` pages updated (`Live 0.26.1-polish`, `0.26.1-polish` marked Shipped, `1.0.0-recovery` marked Next, Phase 1 `1.5.0-components` row & backlog note retained).
