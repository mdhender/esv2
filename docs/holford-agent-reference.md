# Empyrean Challenge | Agent rules reference

Source — Vern Holford, `holford-20261210.adoc`, revision 0.3.3 (2026-12-10).
Line numbers refer to that file.
Original copyright © 1978 Vern Holford.
Owner listed as James Colombo.

Use phase numbers to locate orders and their effects.
Unmarked rules come from the manual.

- **Decision** marks project rulings dated 2026-12-12.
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
Retain game, turn, player ID, player name and signature as submission metadata.
No electronic header grammar is specified.

| Phase | Execute in ascending order |
|---:|---|
| 1 | Resolve mining and farming. |
| 2 | Resolve factory output and work in progress (WIP). |
| 3 | Resolve combat orders simultaneously. |
| 4 | Establish ships and colonies. |
| 5 | Disassemble. |
| 6 | Enter build changes. |
| 7 | Enter mining changes. |
| 8 | Transfer. |
| 9 | Assemble. |
| 10 | Resolve market and station activity, including station permissions. |
| 11 | Survey. |
| 12 | Compile probes and automatic sensor reports. |
| 13 | Execute espionage. |
| 14 | Move ships. |
| 15 | Draft and disband. |
| 16 | Enter pay and ration changes. |
| 17 | Resolve rebellion. |
| 18 | Increase rebel counts. |
| 19 | Process naming, control, release and colonization permissions. |
| 20 | Calculate population increases. |
| 21 | Compile news. |

Disband and permission placements follow the sample order file.
Production precedes changes to groups.
Transfers can supply same-turn assembly.
Phase 12 observes pre-jump state.
Phase 18 increases cannot trigger the phase 17 check retroactively.

For each player with `n` controlled planets, qualify iff `n >= 100` and every rival count `r` satisfies `2*r <= n`.
Increment that player's streak on qualification, reset on failure.
Win at four consecutive qualifying turns.
At 101 planets the leader qualifies if the strongest rival has 50.
A rival with 51 breaks the streak.

**Open** — Exact evaluation points for victory, food and wage settlement, mortality, retirement, training and research credit are absent from the sequence.
No general tie breaker within phases.

## 2. Order language

Source lines 1203–1812, 2015–2102.
Angle brackets denote fields.
Square brackets denote optional syntax.
Braces repeat zero or more times.
A vertical bar separates alternatives.
Literal commas delimit fields.
End each order with a period.

```text
03  <id>, bombard, <defender>, <pct>.
03  <id>, invade, <defender>, <pct>.
03  <id>, raid, <defender>, <pct>, <item>.
03  <id>, support, <defender>, <pct>.
03  <id>, support, <attacker>, <defender>, <pct>.
04  set up, <kind>, <source>, transfer, <lot>{, <lot>}, end.
05  <id>, disassemble, <lot>[, <group-target>].
06  <id>, build change, <factory-group>, <product-or-action>.
07  <id>, mining, <mine-group>, <deposit>.
08  <source>, transfer, <lot>, <recipient>.
09  <id>, assemble, <lot>[, <group-target>].
10  <id>, buy, <qty>, <item>, <price>.
10  <id>, sell, <qty>, <item>, <price>.
10  <id>, buy, TL-<level>, <price>.
10  <id>, sell, TL-<level>, <price>.
10  <station>, permission, <proxy>, <decision>.
11  <id>, survey.
12  <id>, probe, <orbit>{, <orbit>}.
13  <id>, <qty>, check rebels.
13  <id>, <qty>, convert rebels.
13  <id>, <qty>, check for spies.
13  <id>, <qty>, attack spies, <defender>.
13  <id>, <qty>, incite rebels, <defender>.
13  <id>, <qty>, information, <defender>.
14  <ship>, move, <orbit>.
14  <ship>, move, <letter>-<orbit>.
14  <ship>, move, <system>.
15  <id>, draft, <lot>.
15  <id>, disband, <lot>.
16  <id>, pay, <wage>, <population-class>.
16  <id>, ration, <pct>.
19  <empire>, control, <planet>.
19  <empire>, un-control, <planet>.
19  <location>, name, "<name>".
19  <id>, name, "<name>".
19  <proxy>, permission to colonize, <planet>.
21  news, <planet>, "<text>"[, "<signature>"].
21  news, <station>, "<text>"[, "<signature>"].
```

- The two-digit phase column is metadata.
  Omit it from order input.
  `id`, source, recipient, proxy, attacker and defender identify ships or colonies.
  Station identifies a trade station colony.
  Empire identifies a player polity.
  Resolve proxy to its controlling empire.
  Colonization permission starts with the recipient.
- `//` starts a comment through end of line.
  Accept standalone and trailing comments.
  `set up` may span lines and alone requires `end.`.
  Respect phase order.
  An assembly preceding disassembly can be skipped.
  Do not assume arbitrary input sorting.
- `lot` = quantity then item, with optional separating comma.
  Preserve commas inside grouped numbers and periods inside decimals.
  `pct` = integer followed by mandatory `%`.
  Combat examples describe 10% through 100%.
  No explicit lower bound.
  Price = GOLD each.
  Wage = consumer goods per population unit per turn.
- `item` may include a TL suffix, e.g. `space drives-1`.
  Technology trades omit quantity.
  Ordinary sales include quantity per format and revised sample.
  Two older sell examples omit it.
  Ordinary transfer accepts exactly one lot.
- `kind` = ship or colony type.
  Trade station requires explicit `trade station`.
  `group-target` required for factories (product) and mines (deposit ID), absent otherwise.
  `product-or-action` = product, `research` or `retool`.
  `decision` = `granted` or `denied`.
- `system` = `x-y-z`.
  `planet` = `system/orbit`.
  Naming examples accept either as `location`.
  Names ≤24 characters including spaces.
  Double-quote names, news text and optional signatures.
  Use numeric bounds in section 3 even where source examples exceed 30.
- Validate against available units at execution.
  Missing prerequisite prevents action.
  Quantitative shortages can yield partial execution.
  Requested 100 drives, available 60, all other constraints met → transfer 60.
- **Open** — Case folding, complete vocabulary, quote escaping, comment markers inside strings, exact colony type tokens, out-of-order recovery, and setup construction retention syntax are unspecified.
  Do not assume sample orders form a legal single turn.

### Parser fixtures

```text
555, buy, 25,600, STU, 0.01. // quantity 25600
53, buy, TL-6, 1,000,000.
31, probe, 2, 4, 5.
88, move, C-4.
news, 02-29-14/3, "Buying fuel, food and drives.", "Agent 7".
```

## 3. World and reports

Source lines 67–81, 122–207, 470–480, 699–733, 1817–1859, 2103–2179.

- Generate 100 systems with game-specific locations.
  Ten inhabited systems each contain one inhabited planet with 25 player nations forming one race.
  Initial home nation TL = 1.
  Movement is hidden.
- Coordinates are three integers in `0..30`, displayed with two digits each.
  Orders also show unpadded values.
  Equal coordinates identify one system with multiple stars.
  Preserve star identity separately.
  Each star has 1–10 bodies in orbits 1–10, numbered outward.
  Orbit 11 is reserved for companion stars and interstellar arrival.
  The introduction gives 1–10 bodies per system.
  **Open** — Aggregate limit for multiple stars.
- Body types are terrestrial, gas giant and asteroid belt.
  A belt counts as one planet.
  Gas giant surface sites are on moons.
  Habitability `H = 0..25`.
  At most 40 deposits per planet.
  Each starts with 1,000,000–99,000,000 units of one resource, GOLD, FUEL, metallics (METS) or non-metallics (NMTS).
- Initial output includes player, home nation and race IDs, race name, home location, system bodies/types/orbits, deposits, population, weapons, transport and factory counts with types and applicable TLs.
  Supply all star coordinates and distances to systems within maximum jump range of home.
  Supply a new local range list on exploration.

| Acquisition | Preconditions | Visible fields |
|---|---|---|
| Automatic entry | Ship sensors entering system | Planet count, types, orbits |
| Automatic local | Sensors on ship or colony | Orbiting ship and colony counts, approximate individual masses and approximate production unit count per orbiting colony |
| Probe | Same system, capacity `sum(sensor TL)` per turn | Counts, IDs and masses by ship, orbiting colony and surface colony. Deposit count, types and approximate quantities. Habitability |
| Survey | At target planet, one transport and one professional for one turn | Deposit count, locations, types and exact quantities |

Approximation for nonnegative integer `x` = `0` for 0–9, otherwise `floor(log10(x))`.
Boundaries 99 → 1, 100 → 2.
Apply only to fields marked approximate.
Probe masses have no explicit approximation qualifier.

### Activity report fields

**Example** — Suggested layout based on the hand-written sample, with project decisions applied to fractional quantities, cadres and space.
See sections 4, 6, 7 and 11 for calculations.

| Section | Fields |
|---|---|
| Header | Game, turn, player, date, site type, name, ID, system, star where needed, orbit |
| Vital statistics | TL, standard of living (S.O.L.), deaths %, births %, pay rates and rations % |
| Totals | Base population, mass in MU, volume capacity, occupied and available volume, total and unused transport capacity, employed USK and PRO |
| Flows | Fuel used by activity, resources mined, METS and NMTS used, FOOD consumed and produced, CNGD paid and produced |
| Census | Base class totals inclusive of assignments. Show construction and authorized spy counts separately as assignments already included. Distinguish available labor from class totals |
| Inventory | Stored non-assembly items, stored unassembled equipment, assembled equipment and structures. Show item, applicable TL and quantity. Distinguish available stock from material committed to production |
| Mine groups | ID, count, TL, deposit ID, reserve, resource, yield |
| Factory groups | ID, count, TL, product or research, WIP by completion fraction, committed METS and NMTS, completions and deliveries |
| Intelligence | Authorized spy results only. Survey planet, system, habitability, farmland, population and permitted deposit fields |

**Open** — Survey masking criteria.
The hand-written sample shows 35 deposit positions.
The planet limit is 40.
Report labels such as FOD for FOOD, STUN for STU and population suffix -0 do not establish accepted order tokens.

## 4. Units, recipes and capacity

Source lines 213–227, 329–526, 578–635, 1835–1898.
`t` = unit technology level (TL), `MU` = mass unit (17,000 lb), `CR` = combat round.
Resource unit = 1 MU.
**Decision** — Preserve internal fractional quantities through calculation, aggregation, reporting and turn rollover.
Apply the manual’s truncation rule when determining whole units available for an indivisible action.
Retain the fractional balance.
Never feed formatted values back into state.
Show fractional amounts in reports, including wages, inputs, WIP, inventory, mass and volume.
Mark approximations for repeating decimals.
**Open** — Exact display precision by field and which additional actions require whole units.

Per manufactured unit, M and N are METS and NMTS inputs.
Fuel is per turn unless qualified.
A = assemble before operation, disassemble before transfer.
Dash = no assembly requirement listed.
Codes are attested order or report forms.

| Unit | M | N | MU | Fuel | Assembly |
|---|---:|---:|---:|---|---|
| Assault weapon ASW | t | t | 2t | 0 | — |
| Assault craft | 3t | 2t | 5t | 0.1 | — |
| Anti-missile ANM | 2t | 2t | 4t | 0 | — |
| Automation AUT | 2t | 2t | 4t | 0 | A |
| Consumer goods CNGD | 0.2 | 0.4 | 0.6 | — | — |
| Energy shield | 25t | 25t | 50t | 10t/CR | A |
| Energy weapon EWP | 5t | 5t | 10t | 4t/CR | A |
| Factory FCT | 8+t | 4+t | 12+2t | 0.5t | A |
| Farm FRM | 4+t | 2+t | 6+2t | 0.5t at t≤5, else t | A |
| Hyper engine | 25t | 20t | 45t | 40 × jump distance per active engine | A |
| Life support | 3t | 5t | 8t | t | A |
| Light structural | 0.01 | 0.04 | 0.05 | — | A |
| Military robots | 10+t | 10+t | 20+2t | 0 | — |
| Military supplies MTSP | 0.02 | 0.02 | 0.04 | 0 | — |
| Mine MIN | 5+t | 5+t | 10+2t | 0.5t | A |
| Missile MSS | 2t | 2t | 4t | 0 | — |
| Missile launcher MSL | 15t | 10t | 25t | 0 | A |
| Sensor SEN | 999+t | 1999+t | 2998+2t | t/20 | A |
| Space drive | 15t | 10t | 25t | t²/CR only | A |
| Structural STU / STUN | 0.1 | 0.4 | 0.5 | — | A |
| Transport TPT | 3t | t | 4t | See section 5 | — |

Food weighs 6 MU per unit.
**Decision** — Farm mass = `6 + 2*t`, assault weapon mass = `2*t`.
For every manufactured item above, assert `MU = M + N`.
At TL1 a farm weighs 8 MU and an assault weapon weighs 2 MU.
**Open** — The shield fuel chart omits the time denominator.
Per round is a working interpretation.

### Sites and setup

| Kind | Location | Per player per planet | Structural units per volume | Life support |
|---|---|---:|---:|---|
| Open | Habitable terrestrial surface | 1 | 1 | No |
| Enclosed | Uninhabitable terrestrial surface or asteroid | 1 | 5 | Yes |
| Orbiting | Any planet | 1 | 10 | Yes |
| Ship | Any planet in orbit | Unlimited | 10 | Yes |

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
| Cadre assignment or rebel tally | 0 additional | 0 additional | 0 |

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
  Return builders to source unless ordered to stay.
  An empty site can be claimed by installing population.
- Assembly and disassembly each require one construction unit per 500 MU of operational equipment.
  Disassembly loses 10% of units except spies and construction workers.
  Assembly also assigns cadres and creates or extends factory and mine groups.
  **Open** — Partial 500 MU loads, group selection on extension and loss rounding.

## 5. Transport and jumps

Source lines 441–494, 699–715, 1614–1643.

- Ordinary transfers require the same planet.
  Move population, resources, basic units, research points or technology.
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
  **Open** — Mixed-TL activation order and distance precision.
- Same star, orbit to orbit → 0.1 ly.
  From orbit 11 specify star letter and orbit, e.g. `C-4`.
  Interstellar → any origin orbit, star-list distance, destination orbit 11.
  Between components of a binary → interstellar order, 0.2 ly, any origin and destination orbit.
  **Open** — Encoding both destination component and orbit in the binary exception.

## 6. Production, research and technology

Source lines 348–405, 536–668, 1839–1851, 1899–2012, 2103–2179.
Production TL range 1–10.
Allocate fuel to farms and mines before factories.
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
- **Open** — The manual gives annual mine capacity but leaves deposit yield mechanics unspecified.
  The hand-written example fits `units * 100*t/4 * yield_fraction`.
  Treat this formula as a hypothesis.
  - 100,000 MIN-1 at 20% → 500,000 fuel/turn.
  - 200,000 MIN-1 at 55% → 2,750,000 METS/turn.
  - Yield generation, depletion basis and exhaustion handling remain open.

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
  Resource, labor or fuel shortages affect all factory units in the colony regardless of product.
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

**Decision** — Phase 2 reserves METS and NMTS for each new manufacturing lot.
Keep its full input mass and stored volume throughout production.
All factory products enter storage on delivery, including items that require no assembly.
Research points are outside this material conversion.

1. For quantity `q` and recipe `(M,N)`, reserve `q*M` METS and `q*N` NMTS once.
   Remove these amounts from availability for other production, sales or transfers.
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

| Category | Composition | Default consumer goods per turn |
|---|---|---:|
| Unemployable UEM | 100 people | 0 |
| Unskilled USK | 100 people | 0.125 |
| Professional PRO | 100 people | 0.375 |
| Soldier SLD | 100 people | 0.25 |
| Spy cadre | 1 PRO + 1 SLD | 0.625 already included |
| Construction cadre CNW | 1 PRO + 1 USK | 0.5 already included |

### Cadre accounting

**Decision** — CNW and spies are assignments within the base census.
Forming a cadre reserves its members.
Disbanding releases them.
Neither operation changes population, food demand, base wages, mass, life support demand or occupied volume.
A transfer moves each assigned constituent once between sites.
Apply the ship passenger exceptions below.

```text
max_new_CNW = min(free_PRO, free_USK)
max_new_spies = min(free_PRO, free_SLD)
reserved_PRO_for_cadres = CNW + spies
reserved_USK_for_cadres = CNW
reserved_SLD_for_cadres = spies
```

Recompute free counts after each reservation.
Both cadres draw from the same PRO pool.
Count each person once in a base class, including people in cadres.
Rebel counts are subsets by segment.
Never add rebels again or apply separate wages or mortality.
Noncombat death rate = 0.0625% per turn.
No population growth aboard ships.

### Standard of living and population changes

**Decision** — Colony standard of living for a turn = `CNGD_actually_paid / FOOD_actually_consumed` for that colony in that turn.
Use actual consumption after rationing and shortages.
Use exact totals before display rounding.
Exclude ship GOLD wages, stock on hand and unpaid obligations.
If consumption is zero, the ratio is undefined.
Report N/A and avoid division by zero.
**Open** — Birth calculation in that case.
The fixture in section 11 displays four decimal places.

- Colony births → UEM each quarter.
  Rate 0.25%–2.5% of total, increasing with unused habitable land and decreasing with standard of living.
  If UEM strictly exceeds 30% of total, convert 2% of UEM to USK.
  **Open** — Exact birth function.
  The sample’s 0% births do not establish an exception to the stated minimum.
- Draft trainees from USK.
  Allocate 1 PRO per 100 trainees.
  Graduate 5% of trainees to PRO per turn.
  Draft soldiers from USK up to the existing soldier count at draft time.
  Voluntary disband → USK.
  Annual retirement converts 5% of soldiers to PRO.
  Assembly reserves spy and CNW members.
  Disassembly releases them.
  Robots cannot form spies.
- **Open** — Order examples also draft/disband CNW and disband trainees.
  Conversion details, trainee wages and onboarding of the first soldier are unspecified.
- Pay rates persist until changed.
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
  **Open** — Ration persistence and starvation allocation by segment.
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

- Trade station = player-controlled orbiting colony dedicated to trade.
  Minimum 3,000 structure, 500 life support, 100 PRO.
  Farms and armament allowed.
  Capture and rebellion apply.
  Ships and orbiting colonies at that planet require station owner permission.
  Grants persist until denied.
- Match in GOLD when `bid >= ask * 1.01`.
  Commission = 1%, credited to station, charged to seller.
  **Open** — Settlement price, seller net given the bid threshold, priority, partial fills, order expiry and inventory reservation.
- Each home planet has an independent surface market.
  Apply station rules except player control.
  Commissions fund maintenance purchases.
  **Open** — Access for surface colonies and permission handling at independent markets.
- Control requires a local surface or orbiting colony, including a station, plus `control`.
  Competing simultaneous claims → randomly select one founder/controller, abort the other claim.
  **Open** — Setup occurs earlier.
  Effect on losing setup and spent assets unspecified.
  Release via `un-control`.
- On a foreign-controlled planet, obtain irreversible empire-level permission to colonize or challenge the controlling colony by bombardment or capture.
  **Open** — Automatic control changes after loss of a colony.
  Diplomatic fees and treaties are player-enforced.
- Each market/station publishes arrivals, departures, local warfare, trade report and submitted game messages.
  Read/post access for home planet rulers, owners of colonies on the station planet and ships while visiting the relevant planet.
- Diplomacy initially requires both parties to have a ship or colony at the same planet.
  Retain established contact after separation.
  Address by player name, player ID, ship ID or colony ID.
  Signature optional, length unrestricted.
  No diplomatic order syntax supplied.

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
**Open** — Random distribution, foreign placement, targeting E against ships, report line selection and the meaning of the sample’s G column.
Only A–F have defined actions.

## 10. Combat resolution

Source lines 755–1074, 1241–1313.
Require same system and orbit.
One combat order per site per turn.
Resolve simultaneously with automatic defense.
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
   Personnel casualties are 70% killed and 30% wounded → UEM.
4. Soldiers facing 6:1 odds surrender and remain as UEM at the surrender site.
   Robots fight until destroyed.
   **Open** — Odds metric, zero-factor cases, surrender timing and robot-only defense.
5. Capture when defending soldiers are destroyed or surrendered and attacking troops remain.
   Transfer ownership.
   **Derived** — Using a simultaneous pre-conversion snapshot, move 50% of loyal population to rebels and 50% of rebels to loyal.
   Remaining captured soldiers → UEM.
   Different race from captor doubles normal rebel conversion rate.
6. Captured site loses one TL, minimum 1.
   An uncaptured colony losing 20% of population to bombardment or rebellion also loses one TL, minimum 1.
   **Open** — Loss measurement interval.
7. End on mission completion, exhaustion of required committed troops, fuel, supplies or missiles, or after one raid round.
   Otherwise continue without a stated round cap.
   **Open** — Raid quantity, stalemates, multi-attacker ownership and exact ordering of simultaneous surrender, losses and capture.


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
| S.O.L. | 1,937,500 / 3,975,000 = 155/318 | ≈ 0.4874 |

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
