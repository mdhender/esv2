# Empyrean Challenge | Agent rules reference

Source — Vern Holford, `holford-20261210.adoc`, revision 0.3.3 (2026-12-10).
Line numbers refer to that file.
Original copyright © 1978 Vern Holford.
Owner listed as James Colombo.

Use phase numbers to locate orders and their effects.
See the [glossary](glossary.md) for Cluster, Stellium (plural Stellia), Star and Star System.
Unmarked rules come from the manual.

- **Decision** marks project rulings made from 2026-12-12 onward.
  These override conflicting manual text and examples.
- **Corrected** identifies a transcription or arithmetic repair.
- **Derived** identifies a consequence or inference.
- **Example** marks illustrative data or behavior.
- **Open** identifies missing or conflicting behavior.
  Keep open decisions separate from rule assertions.

The sample turn report in lines 2103–2179 was written by hand.
It provides no evidence of historical engine behavior.
Use it to illustrate fields and to construct isolated examples with explicit assumptions.
Never infer initial inventories, parser aliases, visibility rights or simulation rules from its contents.
Section 11 separates calculations based on project decisions from checks on the sample’s internal consistency.

## 1. Turn execution and victory

Source lines 1173–1236, 2015–2102.
One turn = one quarter.
Four turns = one year.
Input turn number = last report number.
**Decision** — The CLI retains game, turn, player ID, player name and signature separately from the orders.
Document the submission format in the CLI specification.

| Phase | Execute in ascending order |
|---:|---|
| 1 | Resolve combat orders in sequence with automatic defense. |
| 2 | Release and rebuild labor and material allocations. |
| 3 | Establish ships and colonies. |
| 4 | Disassemble. |
| 5 | Enter build changes and idle groups. |
| 6 | Enter mining changes. |
| 7 | Transfer. |
| 8 | Assemble. |
| 9 | Resolve market and station activity, including station permissions. |
| 10 | Survey. |
| 11 | Record probe and automatic sensor observations. |
| 12 | Execute espionage. |
| 13 | Move ships. |
| 14 | Draft and disband in orders-file order. |
| 15 | Enter pay and ration changes. |
| 16 | Resolve rebellion. |
| 17 | Increase the entity's rebel percentage. |
| 18 | Process naming, control, release and colonization permissions. |
| 19 | Apply demographic changes (births, deaths, promotion, graduation and retirement) without reallocating labor. |
| 20 | Resolve mining and farming. |
| 21 | Resolve factory output and work in progress (WIP). |
| 22 | Compile news. |

**Decision** — Production follows group changes and population updates, immediately before news.
Transfers can supply same-turn assembly.
Phase 11 observes pre-jump state.
Phase 17 increases cannot trigger the phase 16 check retroactively.

For each player with `n` controlled planets, qualify iff `n >= 100` and every rival count `r` satisfies `2*r <= n`.
Increment that player's streak on qualification, reset on failure.
Win at four consecutive qualifying turns.
At 101 planets the leader qualifies if the strongest rival has 50.
A rival with 51 breaks the streak.

**Open** — Exact evaluation points for victory, food and wage settlement and research credit are absent from the sequence.

**Decision** — Resolve actions sequentially, applying each outcome before the next action.
Preserve explicit priorities and each player's within-phase order.
When otherwise eligible actions tie, use a deterministic roll derived from the game seed and a stable path to the decision.
Record the path, roll and outcome so replay can apply the decision without rolling again.
Neither player ID nor incidental processing order grants priority.

### Allocation cycle

**Decision** — Phase 2 is a separate engine phase with no player orders.
See [ADR 0004](adrs/0004-allocations.md) for the lifecycle and examples.
Turn 0 uses the same allocator to supply turn 1 and creates default orders to survey each player's home world and its Star System.

Phase 19 changes the census without revising allocations, so recorded assignments can exceed surviving labor until phase 2 of the next turn.
Phases 20 and 21 use the current turn's allocations.
Carry them through the next turn's phase 1 and apply combat deaths before rebuilding.
Preserve both values through rollover and restore.

At the start of phase 2, expire temporary assignments, including survey and transport work.
Release previous allocations while preserving standing commitments and factory-owned WIP.
Rebuild available pools from surviving population and storage without crediting consumed or lost resources.

**Decision** — Complete each allocation wave across the entity before starting the next.
Within a wave, finish each resource pass before moving to the next resource.

| Wave | Allocate to | Resource order |
|---:|---|---|
| 1 | Existing cadres, including instructors | Labor |
| 2 | Factory groups | METS, then NMTS |
| 3 | Production groups | FUEL |
| 4 | Production groups | Remaining labor |

Process labor in the order `AUT`, `USK`, `SLD`, `PRO`, skipping ineligible resources.
Automation replaces only USK in farming, mining and manufacturing.
The pass order does not let one population class substitute for another.

For each resource, serve eligible recipients in this order: cadres, farms, mines, factories.
Use the standing cadre totals in `CNW`, `SPY`, `TRN` order regardless of draft age or order ID.
Within each production type, lower group IDs take priority, even if a different type has an older group.
Give each recipient as much of its requirement as the remaining pool permits before serving the next.
Never prorate a shortage or redistribute an earlier allocation to compensate for a later shortfall.
Allocate only to the active units of [partly idle groups](#order-forms) in every wave.
Retry the full outstanding requirement next cycle.

**Decision** — Execute new drafts and disbands together in phase 14, in the order they appear in the player's orders file.
Apply each change before the next order, including any personnel it releases.
Do not sort new orders by cadre type or process all disbands first.
Carry the resulting standing totals into the next allocation cycle.

**Example** — With 1200 PRO and sufficient USK and SLD, existing requirements of 700 CNW and 900 SPY receive 700 CNW and 500 SPY even if the spies were drafted first.
The remaining requirement for 400 SPY survives the shortage.

## 2. Order language

Source lines 1203–1812, 2015–2102.
Angle brackets denote fields.
Square brackets denote optional syntax.
Braces repeat zero or more times.
A vertical bar separates alternatives.
See [ADR 0002](adrs/0002-order-grammar.md) for the grammar review and rationale.

### Input conventions

**Decision** — The following conventions override the manual's order examples.

- Write one order per line and terminate it with a period.
  Only `set up` may span lines and it must finish with `end.`.
  Ignore blank lines and standalone comments.
- Parse submissions outside the engine and report syntax errors to the player without rejecting the whole submission.
  On error, discard input through the first terminating period followed by a newline and resume on the next line.
  A setup missing `end` is invalid even if a period provides a recovery point.
  If setup reaches EOF without `end.`, reject the entire setup.
- Outside quoted strings, `//` starts a comment through the end of the line only at line start or after whitespace.
  Accept `foo // bar` and reject `foo// bar` as tokenization examples.
- Match keywords, types and codes case-insensitively.
  Use only canonical codes for items, products and population classes, without aliases or inferred plurals.
- Double-quote names, news text and optional signatures.
  Only `\"` and `\\` escape a quote and a backslash respectively.
  Reject line breaks and all other escapes, including `\n` and `\t`.
  Preserve case, trim leading and trailing whitespace and collapse each internal run of whitespace, including actual tabs, to a single space.
  Names may contain at most 24 characters including spaces after normalization.
- Commas separate fields outside strings and comments and never group digits.
  Each `<lot>` is `<qty>, <item>` with a mandatory comma.
- Use unsigned decimal digits for integers.
  Every `<qty>` in a player order must be a positive whole number, including each lot in a setup transfer.
  An idle `<count>` is a whole number that may be zero.
  Prices and wages accept integers or decimals with digits on both sides of the decimal point.
  Wages and ration percentages may still be zero.
  Consume a period as part of a number only between digits.
  Tokenize `1.` as `<number:1> <period>` and `1.0.` as `<number:1.0> <period>`.
  Reject `.1`, signs and exponents in numeric fields.
- Write every object reference as its type and integer ID separated by a space, except that deposits use a planet-local number in place of the ID.
  Include the type even in a single-type field or repeated list.
  Reject bare IDs, incorrect types and display locations.
  Reserve ID 0 for an absent value.
  Orders may reference only objects that already exist when submitted, never objects created later that turn.
  All group types share one increasing game-wide ID sequence.
  Never reuse a group ID.
- Write `deposit <deposit-no>` with a number from 1 through 40 inclusive.
  Resolve the number only on the acting colony's planet.
  Different planets can have the same deposit number.
- Accept orders in any phase order and group them by execution phase, preserving their relative order within each phase of the submission.
  Do not skip an order because it precedes an earlier phase in the input.
  Use the phase tie breaker for otherwise tied actions across submissions.

### Canonical codes

**Decision** — Use these codes and the [manufactured unit codes](#manufactured-units) in orders and reports.
Print codes in uppercase and accept any letter case on input.
Each code identifies one kind of item or population, not an individual game object.
The code does not authorize an action that the rules for that order exclude.

| Category | Code | Meaning |
|---|---|---|
| Resource | `GOLD` | Gold |
| Resource | `FUEL` | Fuel |
| Resource | `METS` | Metallics |
| Resource | `NMTS` | Non-metallics |
| Agricultural output | `FOOD` | Food |
| Population | `UEM` | Unemployable |
| Population | `USK` | Unskilled |
| Population | `PRO` | Professional |
| Population | `SLD` | Soldier |
| Cadre | `CNW` | Construction workers |
| Cadre | `RBL` | Rebels |
| Cadre | `SPY` | Spies |
| Cadre | `TRN` | Trainees |
| Research | `RSCH` | Research points |
| Technology | `TL-<level>` | Technology level, e.g. `TL-6` |

`CNW`, `SPY` and `TRN` identify allocations within the census.
**Decision** — Use `draft` and `disband` for `CNW`, `SPY` and `TRN`.
Reject all cadre codes in `assemble` and `disassemble` orders.
`RBL` denotes a percentage of the entity's population, not a separate allocation.
`RSCH` denotes points, while `research` is a build change action.
Reject `FOD`, `STUN` and spelled-out item names.

### Unit suffixes

**Decision** — The base code determines the meaning and presence of a numeric suffix in orders and reports.
The population race suffix is a project rule absent from the manual.

| Category | Base codes | Suffix |
|---|---|---|
| Population | `UEM`, `USK`, `PRO`, `SLD` | Optional `-<race-number>` only |
| Cadres | `CNW`, `RBL`, `SPY`, `TRN` | None |
| Resources and consumables | `CNGD`, `FOOD`, `FUEL`, `GOLD`, `LST`, `METS`, `MTSP`, `NMTS`, `STU` | None |
| Research points | `RSCH` | None |
| All other units | `ANM`, `ASC`, `ASW`, `AUT`, `ESH`, `EWP`, `FCT`, `FRM`, `HYP`, `LSS`, `MIN`, `MRB`, `MSL`, `MSS`, `SEN`, `SPD`, `TPT` | Required `-<level>` |

- An unqualified population code means the player's own race, never all races.
  `UEM` and `UEM-0` both mean the player's own race, while `UEM-14` means Race 14.
  Resolve `UEM-0` to the player's actual race, never a separate Race 0 balance.
  In a player report, interpret an omitted race relative to the recipient.
  A population suffix always identifies a race, even when its number is also a valid TL.
  Do not apply the production TL range to race numbers.
- Population, cadres, resources, consumables and research points have no TL.
  Reject suffixes on cadres, resources, consumables and research points.
- Every other unit requires its TL, including in product specifications.
  `FCT-2` identifies a factory at level 2, whereas `TL-2` identifies the technology itself.
  **Decision** — All technology levels in this game range from 1 through 10 inclusive.
- Ships and colonies have a TL, but it is never part of their identity.
  Use `ship 88` and `colony 12` regardless of their TL.

### Order forms

`<id>`, `<source>`, `<recipient>`, `<proxy>`, `<attacker>` and `<defender>` denote `ship <ship-id>` or `colony <colony-id>`.
Use `colony` for a trade station in these fields.
The `station` keyword in `news` specifically requires a trade station and uses its colony ID.

```text
01  <id>, bombard, <defender>, <pct>.
01  <id>, invade, <defender>, <pct>.
01  <id>, raid, <defender>, <pct>, <item>.
01  <id>, support, <defender>, <pct>.
01  <id>, support, <attacker>, <defender>, <pct>.
03  set up, <kind>, <source>, transfer, <lot>{, <lot>}, end.
04  <id>, disassemble, <lot>[, <group-target>].
05  <id>, build change, factory group <group-id>, <product-or-action>.
05  <id>, idle, factory group <group-id>, <count> | <pct>.
05  <id>, idle, farm group <group-id>, <count> | <pct>.
05  <id>, idle, mine group <group-id>, <count> | <pct>.
06  <id>, mining, mine group <group-id>, deposit <deposit-no>.
07  <source>, transfer, <lot>, <recipient>.
08  <id>, assemble, <lot>[, <group-target>].
09  <id>, buy, <qty>, <item>, <price>.
09  <id>, sell, <qty>, <item>, <price>.
09  <id>, buy, TL-<level>, <price>.
09  <id>, sell, TL-<level>, <price>.
09  station <station-id>, permission, <proxy>, <decision>.
10  <id>, survey.
11  <id>, probe, planet <planet-id>{, planet <planet-id>}.
11  <id>, probe, stellium <stellium-id>.
11  <id>, probe, star <star-id>.
11  <id>, probe, ship <ship-id>.
11  <id>, probe, colony <colony-id>.
12  <id>, <qty>, check rebels.
12  <id>, <qty>, convert rebels.
12  <id>, <qty>, check for spies.
12  <id>, <qty>, attack spies, <defender>.
12  <id>, <qty>, incite rebels, <defender>.
12  <id>, <qty>, information, <defender>.
13  ship <ship-id>, move, planet <planet-id>.
13  ship <ship-id>, move, stellium <stellium-id>.
14  <id>, draft, <lot>.
14  <id>, disband, <lot>.
15  <id>, pay, <wage>, <population-class>.
15  <id>, ration, <pct>.
18  empire <empire-id>, control, planet <planet-id>.
18  empire <empire-id>, un-control, planet <planet-id>.
18  stellium <stellium-id>, name, "<name>".
18  planet <planet-id>, name, "<name>".
18  ship <ship-id>, name, "<name>".
18  colony <colony-id>, name, "<name>".
18  <proxy>, permission to colonize, planet <planet-id>.
22  news, planet <planet-id>, "<text>"[, "<signature>"].
22  news, station <station-id>, "<text>"[, "<signature>"].
```

- The two-digit phase column is metadata.
  Omit it from order input.
  `station` identifies a trade station by colony ID and `empire` identifies a player polity.
  Resolve proxy to its controlling empire.
  Colonization permission starts with the recipient.
- `pct` = integer followed by mandatory `%`.
  **Decision** — Bombard, invade, raid and support accept 1% through 100% inclusive.
  **Decision** — Idle accepts 0% through 100% inclusive, or a `<count>` of zero or more units.
  **Decision** — Buy and sell prices must exceed zero GOLD per unit, including for technology trades.
  Wage = consumer goods per population unit per turn.
- Apply the [unit suffixes](#unit-suffixes) to items, products and population classes.
  Technology trades omit quantity.
  Ordinary sales include quantity per format and revised sample.
  Two older sell examples omit it.
  Ordinary transfer accepts exactly one lot.
- **Decision** — Use `SHP`, `OSC`, `ESC` or `EOC` for the [entity type](#sites-and-setup) in `set up`.
  The explicit `trade station` setup designation creates an `EOC` dedicated to trade.
  Refer to existing entities by typed ID, e.g. `ship 88` or `colony 12`.
- `group-target` required for factories (product code) and mines (`deposit <deposit-no>`), absent otherwise.
  `product-or-action` = product, `research` or `retool`.
  `decision` = `granted` or `denied`.
- **Decision** — `idle` sets the number of units in a factory, farm or mine group that stand idle, and the group must belong to the acting ship or colony.
  A count gives the total number to idle.
  A percentage converts to `floor(units * pct / 100)` using the group's size when the order executes.
  Each order replaces the group's previous idle count rather than adding to it, and `0` or `0%` returns the whole group to work.
  A count larger than the group idles every unit.
  The group stores the idle count, not the percentage.
  The count persists until another `idle` order changes it, including across `build change` and `mining` orders.
  Assembling units into the group adds active units and leaves the idle count unchanged.
  Disassembly removes idle units first and reduces the idle count by the number removed, then removes active units.
  When other losses leave fewer units than the idle count, reduce the idle count to the group's size.
  Only the active units count toward production capacity and staffing, including the factory group size tier.
  **Example** — With 1,000 units, `18%` idles 180, a later `20%` idles 200 rather than 380, and `0%` returns all 1,000 to work.
  `idle, factory group 3, 250` then idles 250 units.
  Assembling 500 more units leaves 250 idle and 1,250 active.
  Disassembling 100 units then leaves 150 idle and 1,250 active.
  With only 5 units, `idle, factory group 3, 999999999` sets the idle count to 5.
  For farms and mines the new count takes effect immediately.
  Idled farm and mine units produce nothing in phase 20 of that turn.
  Their phase 2 labor and fuel stay assigned but unused until the next phase 2, and unused fuel stays in storage.
  From the next phase 2 onward, the allocator requests labor and fuel only for active units.
- **Decision** — A factory group idles through the retool process.
  Idled factory units start no new lots, keep working until their WIP is delivered and then stand idle.
  Until then they keep their labor, fuel and committed materials.
  Lowering the idle count returns units to work, and they start new lots in the next phase 21.
- **Decision** — Orders identify Stellia, Stars and planets by integer ID, never by display location.
  A Star ID identifies one Star without its Stellium coordinates or letter.
  A planet ID identifies one planet, and with it the planet's Star and orbit number.
  Orbits have no ID, so orders that the manual aims at an orbit name a planet instead.
  An empty orbit is never the target of an order.
- Validate against available units at execution.
  Missing prerequisite prevents action.
  Quantitative shortages can yield partial execution.
  Requested 100 drives, available 60, all other constraints met → transfer 60.

### Parser fixtures

Do not assume sample orders form a legal single turn.

```text
Colony 555, BUY, 25600, stu, 0.01. // case-insensitive
ship 53, buy, TL-6, 1000000.
colony 12, transfer, 100, METS, ship 12.
colony 12, transfer, 5, UEM, ship 12. // own race
colony 12, transfer, 5, UEM-0, ship 12. // same population as UEM
colony 12, transfer, 5, UEM-14, ship 12. // Race 14
colony 12, build change, factory group 3, FCT-2.
colony 12, mining, mine group 18, deposit 40.
colony 12, idle, farm group 9, 18%.
colony 12, idle, farm group 9, 250. // 250 units idle
colony 12, idle, farm group 9, 0%. // whole group works
ship 31, probe, planet 82, planet 84, planet 85.
ship 31, probe, planet 82, planet 82. // two probes
ship 31, probe, stellium 17.
ship 31, probe, star 24.
ship 31, probe, ship 45.
ship 31, probe, colony 12.
ship 88, move, planet 23.
ship 88, move, stellium 23.
planet 437, name, "  New   Haven  ". // New Haven
empire 7, control, planet 437.
news, planet 437, "Buying // selling fuel.", "Agent \"J\"".
news, station 437, "Selling fuel.".
```

Reject `88, move, planet 23.` and `ship 88, move, 23.` because each omits a required type.
Reject bare `FCT`, suffixed `CNW-2`, `FOOD-2` and `RSCH-2`, and entity references such as `ship 88-2`.
Reject `colony 12, idle, group 9, 10%.` because it omits the group kind, and `colony 12, idle, farm group 9.` because it omits the count or percentage.
Reject `colony 12, transfer, 100 METS, ship 12.` because the lot lacks a comma.
Reject `colony 12, transfer, 0, METS, ship 12.` and `colony 12, transfer, 0.5, METS, ship 12.` because quantities must be positive integers.
Reject `ship 31, survey.// comment` because the comment marker touches the terminator.
Reject `ship 31, probe, ship 45, ship 46.` and `ship 31, probe, planet 82, ship 45.` because only the planet form accepts a list and every item in that list must be a planet.

## 3. World and reports

Source lines 67–81, 122–207, 470–480, 699–733, 1817–1859, 2103–2179.

- Generate a Cluster of 100 Stellia with game-specific locations.
  See [ADR 0009](adrs/0009-stellium-coordinates.md) for the generator.
  Ten inhabited Stellia each contain one inhabited planet with 25 player nations forming one race.
  Initial home nation TL = 1.
  Movement is hidden.
- **Decision** — Assign each Stellium, Star and planet a unique integer ID within its kind across the entire game.
  Allocate IDs in increasing order and never reuse them.
  Star letters are local to a Stellium and orbit numbers are local to a Star System.
  Orbits have no ID.
- Coordinates are three integers in `0..30`, displayed with two digits each.
  **Decision** — Each Stellium contains 1–5 Stars at the same coordinate, distinguished by letters A through E.
  **Decision** — Each Star has 1–10 planets in orbits 1–10, numbered outward.
  This replaces the introduction's 1–10 bodies per Stellium.
  See [ADR 0006](adrs/0006-star-and-planet-generation.md) for the generator.
  Orbit 11 is reserved for companion Stars and interstellar arrival.
- Body types are terrestrial, gas giant and asteroid belt.
  A belt counts as one planet.
  Gas giant surface sites are on moons.
  Habitability `H = 0..25`.
  See [ADR 0010](adrs/0010-body-types-and-habitability.md) for the generator.
  At most 40 deposits per planet.
  Each starts with 1,000,000–99,000,000 units of one resource, GOLD, FUEL, metallics (METS) or non-metallics (NMTS).
  **Decision** — Every planet, including asteroid belts and gas giants, has at least one deposit.
- **Decision** — Whenever a report identifies a Stellium, Star or planet, show both its ID and its location.
  Display a Stellium as `X/Y/Z` and a Star as `X/Y/Z/letter`.
  For a planet, append its orbit number directly to the Star letter.
  **Example** — `Planet 437 (04/12/09/B4)` is in orbit 4 of Star B, distinct from orbit 4 of Star A at `04/12/09/A4`.
  The order `empire 7, control, planet 437.` refers to that planet by typed ID.
- **Decision** — Build reports outside the engine from event logs alone, including initial reports.
  For each event, include only the entities and fields the player could see when it occurred.
  Later changes to ownership, location or knowledge do not alter earlier observations.
- Initial output includes player, home nation and race IDs, race name, home location, bodies/types/orbits in the home Stellium, deposits, population, weapons, transport and factory counts with types and applicable TLs.
  Supply coordinates for all Stellia and distances to Stellia within maximum jump range of home.
  Supply a new local range list on exploration.

| Acquisition | Preconditions | Visible fields |
|---|---|---|
| Automatic entry | Ship sensors entering a Stellium | Planet count, types, orbits |
| Automatic local | Sensors on ship or colony | Orbiting ship and colony counts, approximate individual masses and approximate production unit count per orbiting colony |
| Probe | Same Stellium, capacity `sum(sensor TL)` per turn | Counts, IDs and masses by ship, orbiting colony and surface colony. Deposit count, types and approximate quantities. Habitability |
| Survey | At target planet, one transport and one professional for one turn | Deposit count, numbers, locations, types and exact quantities |

Approximation for nonnegative integer `x` = `0` for 0–9, otherwise `floor(log10(x))`.
Boundaries 99 → 1, 100 → 2.
Apply only to fields marked approximate.
Probe masses have no explicit approximation qualifier.

**Decision** — Probe orders accept a list of one or more `planet` targets or a single `stellium`, `star`, `ship` or `colony` target.
Only the planet form accepts multiple targets, and every target in that list must be a planet.
Execute each probe occurrence in order, including repeated destinations, subject to sensor capacity.
Each execution consumes one probe and records its own observation.

### Activity report fields

**Example** — Suggested layout based on the hand-written sample, with project decisions applied to fractional quantities, cadres and space.
See sections 4, 6, 7 and 11 for calculations.

| Section | Fields |
|---|---|
| Header | Game, turn, player, date, site type, name, site ID, location with applicable Stellium, Star and planet IDs |
| Vital statistics | TL, standard of living (S.O.L.), deaths %, births %, pay rates and rations % |
| Totals | Base population, mass in MU, volume capacity, occupied and available volume, total and unused transport capacity, employed USK and PRO |
| Flows | Fuel used by activity, resources mined, METS and NMTS used, FOOD consumed and produced, CNGD paid and produced |
| Census | Native base classes and foreign UEM by race, inclusive of allocations. Show available labor, construction workers, authorized spies, trainees and instructors without adding allocations to the census |
| Inventory | Stored non-assembly items, stored unassembled equipment, assembled equipment and structures. Show item, applicable TL and quantity. Distinguish available stock from material committed to production |
| Mine groups | ID, count, TL, deposit number on the colony's planet, reserve, resource, yield |
| Factory groups | ID, counts by factory TL, product or research, WIP by completion fraction, committed METS and NMTS, completions and deliveries |
| Intelligence | Authorized spy results only. Survey planet ID and location, Stellium ID and coordinates, habitability, farmland, population and permitted deposit fields |

**Decision** — Player reports normally hide internal deposit IDs.
When identifying a deposit, show its number in the context of its planet.

**Decision** — The engine emits events recording what each probe or survey uncovered, and reports format those events outside the engine.
Define the contents of those events with the probe and survey orders.
Define passive surveys, which happen when ships enter a Stellium, with the jump and move phase.
Use the [canonical codes](#canonical-codes) in place of historical report abbreviations.

## 4. Units, recipes and capacity

Source lines 213–227, 329–526, 578–635, 1835–1898.
`t` = unit technology level (TL), `MU` = mass unit (17,000 lb), `CR` = combat round.
Resource unit = 1 MU.
**Decision** — Use 64-bit floating point (`float64`) for fractional values and calculations.
Preserve full precision through aggregation, storage, replay and turn rollover except where a rule explicitly rounds a value.
Apply the manual’s truncation rule when determining whole units available for an indivisible action.
Retain the fractional balance.
Never feed formatted values back into state.
Display at most three decimal places in reports, including wages, inputs, WIP, inventory, mass and volume.
Mark approximations for repeating decimals.

### Manufactured units

Per manufactured unit, M and N are METS and NMTS inputs.
Fuel is per turn unless qualified.
A = assemble before operation, disassemble before transfer.
Dash = no assembly requirement listed.
**Decision** — The code column completes the canonical vocabulary in section 2.
These are project spellings, including codes for units the manual names only in full.

| Unit | Code | M | N | MU | Fuel | Assembly |
|---|---|---:|---:|---:|---|---|
| Assault weapon | `ASW` | t | t | 2t | 0 | — |
| Assault craft | `ASC` | 3t | 2t | 5t | 0.1 | — |
| Anti-missile | `ANM` | 2t | 2t | 4t | 0 | — |
| Automation | `AUT` | 2t | 2t | 4t | 0 | A |
| Consumer goods | `CNGD` | 0.2 | 0.4 | 0.6 | — | — |
| Energy shield | `ESH` | 25t | 25t | 50t | 10t/CR | A |
| Energy weapon | `EWP` | 5t | 5t | 10t | 4t/CR | A |
| Factory | `FCT` | 8+t | 4+t | 12+2t | 0.5t | A |
| Farm | `FRM` | 4+t | 2+t | 6+2t | 0.5t at t≤5, else t | A |
| Hyper engine | `HYP` | 25t | 20t | 45t | 40 × jump distance per active engine | A |
| Life support | `LSS` | 3t | 5t | 8t | t | A |
| Light structural | `LST` | 0.01 | 0.04 | 0.05 | — | A |
| Military robots | `MRB` | 10+t | 10+t | 20+2t | 0 | — |
| Military supplies | `MTSP` | 0.02 | 0.02 | 0.04 | 0 | — |
| Mine | `MIN` | 5+t | 5+t | 10+2t | 0.5t | A |
| Missile | `MSS` | 2t | 2t | 4t | 0 | — |
| Missile launcher | `MSL` | 15t | 10t | 25t | 0 | A |
| Sensor | `SEN` | 999+t | 1999+t | 2998+2t | t/20 | A |
| Space drive | `SPD` | 15t | 10t | 25t | t²/CR only | A |
| Structural | `STU` | 0.1 | 0.4 | 0.5 | — | A |
| Transport | `TPT` | 3t | t | 4t | See section 5 | — |

Food weighs 6 MU per unit.
**Decision** — Farm mass = `6 + 2*t`, assault weapon mass = `2*t`.
For every manufactured item above, assert `MU = M + N`.
At TL1 a farm weighs 8 MU and an assault weapon weighs 2 MU.
**Open** — The shield fuel chart omits the time denominator.
Per round is a working interpretation.

### Sites and setup

**Decision** — Each site has exactly one of four entity types.
These codes describe the site itself, separate from its ID, TL and inventory.

| Entity type | Location | Per player per planet | Structural units per volume | Life support |
|---|---|---:|---:|---|
| `SHP` Ship | Any planet in orbit | Unlimited | 10 | Yes |
| `OSC` Open-Air Surface Colony | Habitable terrestrial surface | 1 | 1 | No |
| `ESC` Enclosed Surface Colony | Uninhabitable terrestrial surface or asteroid | 1 | 5 | Yes |
| `EOC` Enclosed Orbital Colony | Any planet | 1 | 10 | Yes |

### Mass and volume

**Decision** — Track physical mass, occupied volume and capacity separately.
Use physical mass for transport, thrust and jump calculations, subject to the hyper engine exclusion in section 5.
Use volume for space constraints.
No independent size cap.

| State | Physical mass | Occupied volume | Capacity added |
|---|---:|---:|---:|
| Base population | See section 11 | 1 per population unit | 0 |
| Stored items including unassembled structure | Full mass | Mass / 2 | 0 |
| Factory work including stalled or ready lots | Full input mass | Input mass / 2 | 0 |
| Assembled equipment other than structure | Full mass | Mass | 0 |
| Assembled regular structure | 0.5 MU each | 0 | 1/k each |
| Assembled light structure | 0.05 MU each | 0 | 1/k each |
| Cadre allocation or derived rebel share | 0 additional | 0 additional | 0 |

`k` = structural units per volume for the site type above.
Count each physical item in exactly one state.

```text
capacity = (assembled_regular_count + assembled_light_count) / k
stored_mass = free_storage_mass + factory_committed_mass
occupied = base_population + assembled_nonstructural_mass + stored_mass / 2
available = capacity - occupied
```

For this equation, free storage excludes all amounts already counted in factory commitments.
If the inventory balance includes reservations, use that inclusive balance directly.
Retain negative available volume to expose a deficit.
Life support capacity = `sum(t²)` population units, checked separately.
Assembling 100 regular structural units on a ship preserves 50 MU, releases 25 stored volume and adds 10 capacity.
Available space increases by 35.
Disassembly must account for lost units and reduced capacity.

**Open** — Gas giant moon colony type and handling of a capacity deficit after damage or disassembly.

### Establishment and assembly

- Setup uses an existing local site and combines transfer and assembly.
  Include structure, ≥1 population unit, farms or at least one turn of food, and construction labor.
  Apply destination requirements including drives for ships.
  Inherit founder TL.
  Insufficient construction leaves proportional work undone.
  **Decision** — Include `CNW` in the setup transfer to keep those workers at the destination.
  Fill the build crew from transferred CNW first, then draw any additional builders from the source.
  Only the additional builders return to the source.
  An empty site can be claimed by installing population.
- Assembly and disassembly each require one construction unit per 500 MU of operational equipment.
  Disassembly loses 10% of units.
  **Open** — Partial 500 MU loads and loss rounding.
- **Decision** — Assembly extends a matching group at the site, retaining its ID, or creates a new group if none matches.
  - Factories match by the product specified in the order, including the product TL where applicable.
    The factory's own TL affects throughput, not group selection.
  - Mines match by deposit number on the site's planet.
    Only one mining group may work a deposit at a time.
    Reject a mine TL mismatch rather than opening a second group on the deposit.
  - Farms match by farm TL (`FRM-<level>`), so different levels form separate groups.
  - Mixing TLs within a mining or farming group is an error.

## 5. Transport and jumps

Source lines 441–494, 699–715, 1614–1643.

- Ordinary transfers require the same planet.
  Move population, resources, basic units, research points or technology.
  Apply the [population transfer rules](#rebellion-and-population-transfers) to all people moved, including cadre members.
  Staff 10 transports per professional.
  Per transport capacity = `200*t²` MU/turn.
  Fuel = `t²/10 * fraction_used`.
  Limit deliveries by remaining destination volume and life support.
  **Open** — MU equivalents for technology, research and population, and fractional staffing.
  **Corrected** — Use 4,000,000 MU for 20,000 TL1 transports at full capacity.
  Disregard the sample’s 400,000 MU.
- Every ship requires ≥1 space drive for orbit and combat.
  Mixed TL allowed.
  Only hyper engines perform jumps.
  No deep-space endpoint.
- Range in light-years = minimum installed hyper engine TL.
  Exclude hyper engines' own mass from jump load.
  Each engine carries `1000*t` MU.
  Run only required engines.
  For equal TL, **derived** active count = `ceil(load/(1000*t))`.
  Require sufficient capacity.
  Fuel = `40 * distance * active_count`.
  **Decision** — The distance between Stellia is Euclidean, rounded up to a whole light-year.
  Range checks, fuel and listed distances use the rounded figure.
  **Open** — Mixed-TL activation order.
- Within one Star System, orbit to orbit → 0.1 ly.
  From orbit 11 the destination planet ID identifies both the Star and its orbit.
  Between Stellia → interstellar order, any origin orbit, listed distance to the destination Stellium, destination orbit 11.
  Between two Stars of the same Stellium → interstellar order, 0.2 ly, any origin orbit and any destination planet.
  The destination planet ID also identifies the destination Star in this exception.
  **Decision** — The exception applies to any Stellium with more than one Star.
  The manual describes only a binary Stellium, which is one example.
  **Example** — In a binary Stellium, a ship in orbit 4 of Star A jumps 0.2 ly to the planet in orbit 7 of Star B with one interstellar order.

## 6. Production, research and technology

Source lines 348–405, 536–668, 1839–1851, 1899–2012, 2103–2179.
Production TL range 1–10.
Allocate fuel to farms first, then mines, then factories under the [allocation cycle](#allocation-cycle).
Orbiting colonies in orbits 1–5 pay zero farm and factory fuel.
Automation replaces `t` unskilled units each in these three industries only.

| Facility | Annual capacity per unit | Operating constraints |
|---|---|---|
| FRM-1 | 100 food | Open colonies, planet-wide cap `100000*H` |
| FRM-2..5 | `20*t` food | Hydroponic, orbiting colonies or surface colonies in orbits 1–5 |
| FRM-6..10 | `20*t` food | Artificial light, ships or colonies beyond orbit 5 |
| MIN | `100*t` MU | Surface only, one deposit per group. Assignment establishes deposit control |
| FCT | `20*t` MU input | Colonies only, excluding trade stations. One product per group |
| FCT researching | `t` research points | Finish outstanding production first |

Farms and mines require 1 professional (PRO) and 3 unskilled (USK) per unit.

- **Example** — The farm appendix distributes annual production evenly across four turns.
  125,000 FRM-1 → 3,125,000 food/turn, 125,000 PRO, 375,000 USK, 62,500 fuel.
- **Decision** — Each deposit has a yield of 1–22%, rolled at generation.
  See [ADR 0007](adrs/0007-deposit-generation.md) for the generator.
- **Decision** — A deposit's quantity counts units of its resource.
  Yield limits how effectively a mine group extracts it.
  A mine group's output = `min(remaining, floor(capacity * yield_pct / 100))` units of the deposit's resource.
  Deduct the output from the deposit's remaining quantity, so the last extraction empties the deposit.
  **Example** — Mine group 87623 has a capacity of 77,000 units and mines deposit 9765 with a 7% yield.
  It produces `floor(77000 * 7 / 100)` = 5,390 GOLD, and the deposit loses 5,390 units.
  At 100% yield it would produce 77,000 GOLD, and at 1% it would produce 770.
  If the deposit held only 2,000 units, the group would produce 2,000 GOLD and empty it.
- **Derived** — A group's capacity is its quarterly share of annual capacity, `units * 100*t/4`, following the farm appendix's even distribution.
- **Decision** — A mine group on an empty deposit produces nothing but still consumes labor and fuel until the player idles or disassembles it.

### Factory labor per active unit

| Group size inclusive | PRO | USK |
|---:|---:|---:|
| 1–4 | 6 | 18 |
| 5–49 | 5 | 15 |
| 50–499 | 4 | 12 |
| 500–4,999 | 3 | 9 |
| 5,000–49,999 | 2 | 6 |
| ≥50,000 | 1 | 3 |

- Factories manufacture the recipe table only.
  Orbiting colonies manufacture light structure exclusively when producing structure.
  Other colonies manufacture regular structure only.
- Annual production capacity = `sum(20*factory_TL)/(M+N)` in product units.
  Preserve fractional work when determining whole deliveries.
  Product TL ≤ colony TL.
  Factory TL scales throughput.
  Manufactured TL is immutable.
  **Corrected** — A TL2 hyper engine costs 90 MU.
  Minimum TL2 factories = `ceil(90/40) = 3`.
  Five would be required at TL1.
  Production chart and throughput formula agree despite a conflicting example.
- Manufacturing requires four quarters of work.
  Track quantity by progress, reserve inputs from available storage, preserve stalled WIP.
  **Decision** — Phase 21 uses each group's phase 2 allocations, with no colony-wide proportional reduction.
  All products compete for shared resources by factory group ID.
  A partially productive quarter advances only the supported quantity.
- Change product via `build change` with `retool`.
  Finish WIP first.
  Retooling takes ≥1 turn.
  Report readiness, then accept a new product order.
  Research uses `build change` with `research` after outstanding work.
- **Example** — The hand-written report depicts simultaneous 25%, 50% and 75% cohorts.
  For 250,000 FCT-1 producing CNGD, annual capacity is 8,333,333⅓ units and average quarterly capacity is 2,083,333⅓.
  **Open** — Startup staggering, residue allocation and the exact delivery boundary outside the appendix fixture.

### Factory material conservation

**Decision** — In phase 21 move METS and NMTS from storage into the factory group's WIP when each lot starts.
Phase 2 never releases those inputs.
Keep the full input mass and stored volume of surviving work throughout production.
Factory damage destroys the affected WIP and its materials together, without returning inputs to storage.
**Decision** — After factory damage or disassembly, destroy only the WIP that exceeds the surviving pipeline's capacity.
Remove the least complete units first and stop as soon as the remaining work fits.
If all the work still fits, destroy none.
Destroyed WIP loses its materials in both cases.
All factory products enter storage on delivery, including items that require no assembly.
Research points are outside this material conversion.

1. For quantity `q` and recipe `(M,N)`, move `q*M` METS and `q*N` NMTS out of storage once.
   The group holds these amounts outside the pools available for other production, sales or transfers.
   Include them in physical inventory exactly once.
2. Advance progress without changing the reservation.
   A 25% complete lot holds its entire input allocation.
   If work stalls or splits, retain the reservation for each outstanding quantity.
   Completed work awaiting delivery retains the same footprint.
3. At delivery, replace the delivered share of the commitment with finished stock in one operation.
   Compute the product’s stored volume from its own mass.
   Release no raw materials back to available stock.
   Do not charge inputs again.
4. Handle assembly separately.
   Stored structure contributes no capacity until assembled.
   Track fuel consumption and unrelated flows separately from the material conversion.

**Derived** — Every current recipe has `unit_mass = M + N`.
Both inputs and outputs use the storage factor ½.
Therefore, for any supported quantity, including fractional quantities,

```text
input_mass   = q*M + q*N             = q*unit_mass = output_mass
input_volume = input_mass / 2        = output_mass / 2 = output_volume
delta_mass   = delta_occupied_volume = delta_capacity = 0
```

Regression check — 10 regular structural units require 1 METS and 4 NMTS.
The inputs, the work at any progress and the delivered structure each weigh 5 MU and occupy 2.5 volume.
Only subsequent assembly changes occupied volume and capacity.
Recheck the equality when adding a new recipe or storage rule.

### Shortage fixture from the appendix

50,000 FCT-1 producing 125,000 MSS-2.
**Corrected** — Each missile takes 4 METS and 4 NMTS.
Reserve 500,000 of each, 1,000,000 MU combined.
Trace a single batch without new starts.
Columns show end-of-turn quantities.
Ready stock is awaiting delivery.
Across all rows the undelivered work plus cumulative deliveries weigh 1,000,000 MU and occupy 500,000 volume, assuming no withdrawals.

| Turn | Fuel | 25% | 50% | 75% | Ready | Delivered this turn |
|---:|---:|---:|---:|---:|---:|---:|
| 3 | 25,000 | 125,000 | 0 | 0 | 0 | 0 |
| 4 | 25,000 | 0 | 125,000 | 0 | 0 | 0 |
| 5 | 12,500 | 0 | 62,500 | 62,500 | 0 | 0 |
| 6 | 25,000 | 0 | 0 | 62,500 | 62,500 | 0 |
| 7 | 12,500 | 0 | 0 | 0 | 62,500 | 62,500 |
| 8 | 0 | 0 | 0 | 0 | 0 | 62,500 |

### Technology transitions

Research cost to enter level `L` = `100000 * 2^(L-2)` points for `L = 2..10`, per transition.
Advance consecutively.
Level 10 alone costs 25,600,000.
Purchase levels through trade or transfer consecutive levels together.
A TL2 recipient can reach TL6 by receiving 3–6.
A ship can transmit only levels it possesses.
Ship TL governs technology transfer.
Equipment retains its own TL.

## 7. Population, pay and rebellion

Source lines 228–328, 406–440, 734–754, 1644–1711, 1845–1851.
See [ADR 0003](adrs/0003-population-and-race.md) for the decisions and worked examples.

### Census by race

**Decision** — Native population belongs to the owning player's race.
Count each person once in the entity's census, by race and base class.
Native classes are UEM, USK, PRO and SLD.
Keep each foreign race separately as `UEM-<race-number>` only.

Combat and capture are the only ways to acquire another race's population.
Preserve the race of acquired foreigners but absorb them as UEM regardless of their previous class or assignments.
For example, a player of Race 1 capturing 1500 `PRO-14` gains 1500 `UEM-14` and no PRO.
**Decision** — Captured SLD immediately become UEM of their original race, even when the captor shares that race.
Existing foreign populations can grow through births and move between the player's entities.
An ordinary transfer cannot introduce foreign population from another player.

| Category | Composition | Default consumer goods per turn |
|---|---|---:|
| Unemployable UEM | 100 people | 0 |
| Unskilled USK | 100 people | 0.125 |
| Professional PRO | 100 people | 0.375 |
| Soldier SLD | 100 people | 0.25 |
| Spy cadre SPY | 1 PRO + 1 SLD | 0.625 already included |
| Construction cadre CNW | 1 PRO + 1 USK | 0.5 already included |

### Cadre accounting

**Decision** — Draw all cadre members and instructors from available native pools only.
Allocate `CNW`, `SPY` and `TRN` against their existing census classes.
Allocated people cannot perform another task during the allocation.
Allocating or releasing them does not itself change population, food demand, base wages, mass, life support demand or occupied volume.
A transfer moves each assigned constituent once between sites.
Apply the ship passenger exceptions below.

```text
max_new_CNW = min(free_PRO, free_USK)
max_new_spies = min(free_PRO, free_SLD)
required_PRO_for_cadres = CNW + spies + instructors
required_USK_for_cadres = CNW + TRN
required_SLD_for_cadres = spies
```

Track actual allocations by class during the [allocation cycle](#allocation-cycle).
For example, a shortage of PRO can limit active spies after the SLD pass has already reserved soldiers.
Subtract all allocations, including other work, from the native census to find each free pool.
Recompute availability after each allocation.
**Example** — Drafting 500 TRN from 1500 USK and 1000 PRO allocates 500 students and 5 instructors for the turn.
With no other allocations, 1000 USK and 995 PRO remain available and the census still holds 2500 units.

### Deaths and injuries

**Decision** — Distribute deaths and injuries among the affected population in this order:

1. Unallocated population.
2. People assigned to tasks outside cadres.
3. People allocated to cadres.

Count each person in exactly one tier and skip empty tiers.
Within each tier, distribute up to its available population proportionally to the size of each group in that tier.
Only the excess over the tier's population reaches the next tier.
Use the same tier balances for a single loss event so an injured person cannot be counted twice.
Record losses against the census without cancelling standing commitments.
Phase 19 mortality leaves allocations unchanged until the next phase 2.
Apply phase 1 losses only to survivors, never to people already lost in phase 19.
`RBL` is a percentage across all tiers, never a separate pool.
Noncombat deaths remain 0.0625% of the population per turn.

### Rebellion and population transfers

**Decision** — Store one rebel percentage per entity, never separate rebel populations by race, class or task.
Apply that percentage uniformly to each group, including allocated people.
At 15%, derive rebels as 15% of all UEM across races, 15% of PRO and likewise for each other class.
Do not reserve labor, charge wages, apply mortality or count population a second time for `RBL`.
Express changes stated in rebel units as changes to the percentage of the entity's total population.

Every population transfer carries the source's current proportion of rebels and loyal people.
The nonempty source retains its percentage.
Weight the destination's previous percentage and the incoming percentage by their respective population counts before combining them.
An empty destination takes the incoming percentage.
**Example** — Moving 200 units at 15% to 800 units at 5% gives `(30 + 40) / 1000 = 7%` rebellion at the destination.

### Standard of living and population changes

**Decision** — Calculate one standard of living per entity per turn: `CNGD_actually_paid / FOOD_actually_consumed` across all races.
Use actual consumption after rationing and shortages.
Use unrounded totals before display rounding.
Exclude ship GOLD wages, stock on hand and unpaid obligations.
If consumption is zero, the ratio is undefined.
Report N/A and avoid division by zero.
**Decision** — If a colony's ordered rations or actual available rations are under 20% (less than 0.05 FOOD per population unit), cap the colony birth rate at 0%, overriding the usual minimum, even if a rebellion occurs.

- **Decision** — Otherwise, when both ordered and actual rations are at least 20%, divide the colony's unrounded S.O.L. by four and treat the result as percentage points per quarter.
  Clamp that percentage to 0.25%–2.5% without a land adjustment.
  Add `race_population * clamp(SOL / 4, 0.25, 2.5) / 100` to each race's UEM in phase 19.
  For example, 0.4881 / 4 = 0.122025 percentage points, so the minimum of 0.25% applies.
  Ships always have a 0% birth rate, even when S.O.L. is undefined.
  The sample’s 0% births do not establish an exception to the stated minimum.
- Apply the [death and injury tiers](#deaths-and-injuries) to population losses.
- **Decision** — Phase 19 applies births, deaths, native UEM promotion to USK, trainee graduation to PRO and annual soldier retirement to PRO.
  Trainees and soldiers drafted in phase 14 of the current turn are eligible for graduation and retirement respectively.
- **Decision** — If `native_UEM > 0.30 * total_population`, convert `0.02 * native_UEM` from native UEM to native USK.
  Include foreign UEM in total population only.
  Foreign UEM never become USK.
  **Example** — 1500 native UEM and 2500 other natives promote 30 units with no foreigners.
  Adding 1000 foreign UEM makes the native share exactly 30%, so no units qualify.
- Draft trainees (`TRN`) by allocating native USK and 1 native PRO instructor per 100 trainees.
  Graduate 5% of trainees per turn by converting those USK to PRO.
  Draft soldiers from USK up to the existing soldier count at draft time.
  Voluntary disband → USK.
  Annual retirement converts 5% of soldiers to PRO.
  Robots cannot form spies.
- **Decision** — Drafts and disbands update [standing cadre totals](#allocation-cycle) by type.
  Drafting reserves personnel and disbanding releases assigned personnel without construction costs or disassembly losses.
  A disband reduces the standing requirement, not just this cycle's staffing.
  **Open** — Trainee disband details, trainee wages and onboarding of the first soldier.
- **Decision** — Pay orders accept only USK, PRO and SLD and allow any nonnegative wage with no upper limit.
  Round the ordered rate up to a multiple of ⅛ CNGD before applying it to the population.
  For example, 0.125 stays 0.125 and 0.126 becomes 0.25.
  Pay rates do not vary by race and persist until changed.
  All UEM are unpaid, including all foreign population.
  Ship crew are professionals paid 0.01 GOLD per unit per turn.
  Assigned or transported soldiers receive 0.005 GOLD.
  Other passengers including spies eat but receive no wages.
  Pay crew when at an owned colony with sufficient gold.
  Exchange wages for goods at a home market or trade station.
  **Open** — Arrears and exchange rate.
- Full ration = 0.25 food per population unit per turn.
  Apply one percentage to all.
  Divide scarce food equally.
  For actual per-unit ration `R < 1/16`, starvation fraction = `(1/16-R)/(1/16)`.
  At 25% ration the formula gives zero loss.
  At 20% ration, `R = 0.05` and loss = 20%.
  **Decision** — Accept integer ration percentages from 0% through 250% inclusive.
  If no food is distributed, `R = 0` and the starvation fraction is 100%.
  **Decision** — Provisionally, ordering 0% rations sets the chance of rebellion to 100%.
  This does not set the rebel share of the population to 100% or guarantee a successful takeover.
  **Open** — The intended response is an immediate change of control so available food can be distributed before starvation.
  How does control pass, how does this interact with the militia threshold and phase 16, and who distributes the food?
  Deferred to [ADR 0005](adrs/0005-zero-rations-and-rebellion.md) until normal rebellion is implemented.
  **Open** — Ration persistence.
- Underpayment, underfeeding and especially starvation raise rebellion risk.
  Open-colony crowding also raises risk.
  At H=1 the planet threshold is 10,000,000 population units.
  **Derived** — Linear scaling would give `10000000*H`.
  Exact risk function unspecified.
- Rebel militia = 10% of rebels.
  Rebellion triggers when loyal soldiers ≤ twice militia.
  Exclude rebel soldiers.
  Spy action A reveals counts.
  Successful rebellion → independent ownership.
  **Open** — Zero militia case, success calculation and rebel growth rates.
- Independent entities follow normal rules.
  Independent ships may raid, plunder, hire out and found colonies only on uninhabited planets.
  Independent colonies prioritize consumer goods and build ships to remove excess population.
  No exact AI weights supplied.

## 8. Trade, control and communications

Source lines 669–698, 1131–1176, 1435–1492, 1574–1613, 1712–1812.

- A trade station is a player-controlled `EOC` dedicated to trade.
  Minimum 3,000 structure, 500 life support, 100 PRO.
  Farms and armament allowed.
  Capture and rebellion apply.
  Ships and orbiting colonies at that planet require station owner permission.
  Grants persist until denied.
- Match in GOLD when `bid >= ask * 1.01`.
  **Decision** — For a fractional unit price, multiply by the whole quantity and round the lot total up to whole GOLD in the seller's favor.
  For example, 3 units at 1.25 GOLD cost 4 GOLD, not 6.
  Commission = 1%, credited to station, charged to seller.
  **Open** — Settlement price, seller net given the bid threshold, priority, partial fills, order expiry and inventory reservation.
- Each home planet has an independent surface market.
  Apply station rules except player control.
  Commissions fund maintenance purchases.
  **Open** — Access for surface colonies and permission handling at independent markets.
- Control requires a local surface or orbiting colony, including a station, plus `control`.
  Use the deterministic tie breaker to select one founder/controller among competing claims and abort the losing claims.
  **Open** — Setup occurs earlier.
  Effect on losing setup and spent assets unspecified.
  Release via `un-control`.
- On a foreign-controlled planet, obtain irreversible empire-level permission to colonize or challenge the controlling colony by bombardment or capture.
  **Open** — Automatic control changes after loss of a colony.
  Diplomatic fees and treaties are player-enforced.
- Each market/station publishes arrivals, departures, local warfare, trade report and submitted game messages.
  Read/post access for home planet rulers, owners of colonies on the station planet and ships while visiting the relevant planet.
- **Decision** — Players conduct diplomacy outside the game.
  Once both players indicate that they want to exchange messages, the GM introduces them by email, Discourse or another agreed channel.
  The engine neither processes diplomatic orders nor delivers private messages.
  Market and station `news` remains an in-game order.

## 9. Espionage

Source lines 1075–1130, 1525–1573.
Spies must be at the operating site.
One function per spy per turn.
Continue until reassigned.
Preserve owner and origin for foreign activity reports.

| Code | Verb | Effect per turn |
|---|---|---|
| A | check rebels | One spy reports local rebel count by population type |
| B | convert rebels | One rebel unit becomes loyal per spy |
| C | check for spies | One spy reports foreign spy counts and originating site names |
| D | attack spies | Suppress foreign spies, apply losses to both sides |
| E | incite rebels | One loyal unit becomes rebel per spy in a foreign colony |
| F | information | Obtain one target report line per spy |

**Corrected** — D with `a` attacking and `d` foreign spies has baseline foreign losses `a/3` and attacker losses `d/6`, each varying by up to ±50%.
The example `a=21, d=12` gives 7 foreign and 2 attacker losses, resolving a missing fraction.
**Decision** — The engine emits the events each spy has access to, and reports format those events outside the engine.
Define which events each function exposes with the spy orders.
**Open** — Random distribution, foreign placement and targeting E against ships.
Only A–F have defined actions.

## 10. Combat resolution

Source lines 755–1074, 1241–1313.
Require the same Stellium and orbit.
One combat order per site per turn.
Resolve orders sequentially with automatic defense under the phase ordering rules.
Commitment is mandatory.

| Order | Objective | Commitment |
|---|---|---|
| Raid | Steal one specified unit type, including population. Exactly one round | Soldiers and military robots |
| Invade | Capture site, including boarding ships | Soldiers and military robots |
| Bombard | Destroy site | Beam fuel and missiles |
| Support | Join invasion or defense. Combine forces and exclude mutual attacks | Percentage required, exact allocation unspecified |

### Deployment and defense

- Round 1 only, assign committed soldiers to assault craft first, one per craft.
  Put overflow into transports with one assault weapon per soldier.
  Keep troops lacking either requirement with uncommitted defenders.
  Soldiers operate their own transport.
  Destroy an assault weapon when its operator is destroyed.
- Combat transport capacity = `3*t` MU/CR.
  Round-trip fuel = `0.01*t²`.
  Consume one military supply per soldier per CR.
  One robot unit contains 100 robots and replaces `2*t` soldier units.
  **Open** — Robot equipment, transport loading and supply accounting.
- Defend against incoming craft and transports with beams and anti-missiles.
  Match landed craft with defensive craft and transported soldiers with uncommitted soldiers.
  Against bombardment intercept missiles and activate shields.
  Return missile and legal beam fire against attackers.
  If several players attack, return fire against only one player's sites.
  Target choice unspecified.
- An invader attacked at home recalls troops and aborts the original mission.
  If already successful, recall half.
  An invaded support site recalls its soldiers.

### Range and movement

Colony distances are 1 for surface–surface, 2 for surface–orbiting colony, 3 for orbiting colony–orbiting colony.
No surface–surface energy fire.
For ships initialize distance randomly in 1–100 units of 10,000 miles.
Ships can fire missiles or energy weapons only at distance ≤10.

After fire, losses and damage, move bombarding ships toward the target.
Move attacked ships without bombard orders away from the attacker.
Speed per CR = `sum(1000*t² for each space drive)/ship_mass`.
**Open** — The text also limits movement to bombard orders.
Retreat precedence, distance floor, multiple attackers and applicability of the range gate to defensive interception are unspecified.

### Fire and interception

- Each energy weapon fires once per CR at a site and also engages incoming missiles and troop carriers whenever attacked.
  Beam energy = `10*t`.
  Each shield deflects `10*t` per CR.
  One penetrating energy unit destroys one MU.
- **Corrected** — For `F` equal-level weapons, distance `D` and total deflection `SH`, raw beam damage = `(F/D)*(10*t)-SH`.
  Printed addition contradicts the worked division.
  At 10,000 TL1 weapons, D=5 and 1,000 TL1 shields, damage = 10,000 MU.
  **Derived** — Fully deflected fire causes zero damage.
- Each launcher fires one missile per CR at a site.
  **Corrected** — Unadjusted maximum hits = `M/D²` for M missiles.
  The example yields 250 for 1,000 at distance 2.
  Apply launcher accuracy using `M/max(1,D²-mean_launcher_TL)`.
  Interception reduces hits.
  Each surviving hit destroys `100*missile_TL` MU.
  **Open** — Whether interception reduces M before accuracy or subtracts from calculated hits.
- Each launcher may also fire one anti-missile per attack without consuming the regular launch slot.
  Launcher TL does not affect interception.
  Anti-missile baseline hit fraction `p = 0.50 + 0.05*t`.
  Engage assault craft first and apply remaining hits to transports.
  **Open** — Conversion of surplus hits between target classes.
- A successful interception destroys the target.
  An inbound craft or transport lost this way loses everyone aboard.

| Incoming target | Share of defensive energy weapons firing | Beam hit fraction | Anti-missile hit fraction |
|---|---:|---:|---:|
| Missile | 100% | `0.25 + 0.05*weapon_TL` | p |
| Craft or transport attacking surface colony | 50% | 10% | p/4 craft, p/2 transport |
| Craft or transport attacking orbiting colony | 75% | 20% | p/4 craft, p/2 transport |
| Craft or transport attacking ship | 100% | 40% | p/4 craft, p/2 transport |

Allocate 75% of bombardment damage to energy weapons, launchers and ship space drives.
Allocate 25% to other units, potentially population.
Randomize affected quantities.
**Open** — Allocation within categories, overflow, mixed TL firing, and shield sharing between attacks.

### Personnel losses and ownership

1. Sum combat factors.
   Soldier = 1 plus equipment (craft `10*t` or assault weapon `2*t`).
   Robot = `2*t`.
   Let A and D be attacker and defender totals.
2. For positive totals draw R and R1 in 0.1–0.5.
   Defender raw loss = `(A/D)*R*D`.
   Attacker raw loss = `(D/A)*R1*A`.
   For raids multiply losses by 0.01.
   **Open** — Scaling before the loss cap is the working interpretation.
   Preserve intermediate ratios.
3. Loss share = `min(1, raw_loss/own_factors)`.
   Apply to soldiers and weapons by type.
   At A=500, D=100, R=0.3, R1=0.5, invasion removes all defenders and 10% of attackers.
   Personnel casualties are 70% killed and 30% wounded → UEM of their original race.
   Apply the [death and injury tiers](#deaths-and-injuries) within the affected population.
4. Soldiers facing 6:1 odds surrender and remain as UEM of their original race at the surrender site.
   Robots fight until destroyed.
   **Open** — Odds metric, zero-factor cases, surrender timing and robot-only defense.
5. Capture when defending soldiers are destroyed or surrendered and attacking troops remain.
   Transfer ownership.
   **Derived** — Using the pre-conversion counts, move 50% of loyal population to rebels and 50% of rebels to loyal.
   Immediately convert captured `SLD-n` to `UEM-n`, preserving race number `n`.
   Different race from captor doubles normal rebel conversion rate.
6. Captured site loses one TL, minimum 1.
   An uncaptured colony losing 20% of population to bombardment or rebellion also loses one TL, minimum 1.
   **Open** — Loss measurement interval.
7. End on mission completion, exhaustion of required committed troops, fuel, supplies or missiles, or after one raid round.
   Otherwise continue without a stated round cap.
   **Open** — Raid quantity, stalemates, multi-attacker ownership and exact ordering of surrender, losses and capture within a round.


## 11. Worked examples and sample report checks

Source lines 2103–2179, illustrative EC-5 turn 1, open colony 13.

Use the census and manufacturing examples as separate calculation tests with the stated inputs.
Apply project decisions to population, associated flows, group 06 output and manufacturing input totals.
The sample combines inconsistent figures.
Do not use it as a golden turn report.

### Census and vital statistics

| Field | Calculation | Expected |
|---|---|---:|
| Total population | 5,900,000 UEM + 6,000,000 USK + 1,500,000 PRO + 2,500,000 SLD | 15,900,000 |
| Construction assignments | Included in USK and PRO | 10,000 |
| Spy assignments | 10 A + 10 C, included in PRO and SLD | 20 |
| PRO reserved for cadres | 10,000 + 20 | 10,020 |
| FOOD consumed | 15,900,000 × 0.25 | 3,975,000 |
| CNGD paid | 6,000,000 × 0.125 + 1,500,000 × 0.375 + 2,500,000 × 0.25 | 1,937,500 |
| S.O.L. | 1,937,500 / 3,975,000 = 155/318 | ≈ 0.487 |

Fractional regression case at default rates, full pay and rations — 1 PRO + 1 USK + 1 SLD consume 0.75 FOOD and receive 0.75 CNGD.
S.O.L. = 1.
Forming either cadre leaves these values unchanged and blocks forming the other with the same PRO.
At half rations and unchanged pay, consumption is 0.375 FOOD and S.O.L. = 2.

### Manufacturing at full quarterly throughput

**Corrected** — Group 06 uses 250,000 FCT-1 × 5 MU per quarter = 1,250,000 MU.
Each STU costs 0.1 METS + 0.4 NMTS.
Each steady-state WIP column for this group holds 2,500,000 STU.
The three columns describe distinct cohorts.
Count one quarter’s new work when calculating quarterly material requirements.

| Group | Product | FCT-1 | Quarterly units | METS | NMTS |
|---|---|---:|---:|---:|---:|
| 01 | CNGD | 250,000 | 2,083,333⅓ | 416,666⅔ | 833,333⅓ |
| 02 | MTSP | 75,000 | 9,375,000 | 187,500 | 187,500 |
| 03 | AUT-1 | 75,000 | 93,750 | 187,500 | 187,500 |
| 04 | EWP-1 | 75,000 | 37,500 | 187,500 | 187,500 |
| 05 | MIN-1 | 75,000 | 31,250 | 187,500 | 187,500 |
| 06 | STU | 250,000 | 2,500,000 | 250,000 | 1,000,000 |
| 07 | Research | 50,000 | 12,500 points | 0 | 0 |
| Total | All groups | 850,000 | — | 1,416,666⅔ | 2,583,333⅓ |

Assert combined inputs = 4,000,000 MU and factory fuel = 425,000 including research.
The steady-state fixture does not determine startup scheduling or shortage priority among cohorts.

### Mass and volume reconciliation

**Derived** — Apply section 4 to the inventory as printed, using corrected ASW and FRM masses.
Count grouped mines and factories once.
Treat both storage headings as stored items.
The table first totals the visible inventory rows.
Reconcile factory commitments below before using the totals.

| Inventory component | MU | Occupied volume |
|---|---:|---:|
| Stored non-assembly items, resources, FOOD and CNGD | 41,644,432.6 | 20,822,216.3 |
| Stored unassembled equipment and structure | 8,435,000 | 4,217,500 |
| Assembled farms, launchers and sensors | 2,350,000 | 2,350,000 |
| 300,000 MIN-1 and 850,000 FCT-1 | 15,500,000 | 15,500,000 |
| 60,000,000 assembled regular structural units | 30,000,000 | 0 |
| Base population | See assumption below | 15,900,000 |
| Additional cadre counts | 0 | 0 |
| Visible rows including population volume, excluding population mass | 97,929,432.6 | 58,789,716.3 |

### Checking the sample stock columns

**Derived** — The visible rows alone leave 1,210,283.7 volume out of 60,000,000.
This is a subtotal.
The sample does not identify whether resource quantities include commitments.

For the corrected steady-state fixture, assume three full quarterly lots at 25%, 50% and 75%, with no separate ready lot.
Their combined commitment is 4,250,000 METS and 7,750,000 NMTS, totaling 12,000,000 MU and 6,000,000 volume.
The printed resource rows show 5,354,167 METS and 2,645,833 NMTS.

- **If the printed balances include commitments**, the NMTS balance cannot cover the three lots.
  Flag the snapshot as inconsistent.
  Do not add the commitment a second time.
- **If the printed balances are free stock**, include the unlisted commitments once.
  Occupied volume = 64,789,716.3.
  Available volume = −4,789,716.3.
  This indicates a pre-existing capacity deficit under this interpretation.
  Moving inputs into production creates no new occupancy.
- **Diagnostic assumption** — At 1 MU per 100 people, visible mass is 113,829,432.6 MU, or 125,829,432.6 MU including commitments when printed stock is free.
  Exact population mass remains open.

The sample cannot establish a consistent closing inventory under these assumptions.
Use the conservation equations for regression tests.
Do not change the rules to match the sample’s balances, employment, transport capacity or zero births.
