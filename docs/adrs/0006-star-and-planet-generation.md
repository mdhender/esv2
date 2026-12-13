# ADR 0006 | Star and planet generation

Date: 2026-12-13

Status: Accepted.

The cluster generator decides how many Stars each Stellium has and how many planets each Star has.
Stellia get Stars, and Stars get planets.
The [rules reference](../holford-agent-reference.md#3-world-and-reports) states only the resulting bounds: 1–5 Stars per Stellium and 1–10 planets per Star.
Generation runs outside the engine and draws as [ADR 0008](0008-deterministic-randomness.md) specifies, under the stellia and planet roll counters.

## 1. Each Stellium rolls for its Star count

Roll 1d100 for each Stellium as it is created, during the coordinate step of [ADR 0009](0009-stellium-coordinates.md).

| Roll | Stars |
|---|---:|
| 1–50 | 1 |
| 51–85 | 2 |
| 86–96 | 3 |
| 97–99 | 4 |
| 100 | 5 |

Letter the Stars of each Stellium A through E in order.
Assign Star IDs as each Stellium is created, in letter order, so Star IDs follow Stellium ID order.

## 2. The cluster's planet count scales with its Star count

After every Stellium has coordinates, sum the Stars in the cluster.
Roll 2d4 once and multiply: planets = Stars × 2d4.
The cluster therefore averages 2–8 planets per Star, which fits within the 10 orbits each Star provides.

## 3. Every Star gets one planet orbit before the rest are drawn

Every Star has ten orbits, numbered 1–10 outward.
Iterate the Stars in ID order and create each Star's orbits in number order.
Each orbit records its Star, its orbit number and an orbit ID.
Orbit IDs start at 1 and increase by one per orbit, so Star 1's orbits are 1–10 and Star 2's are 11–20.
These orbit IDs exist only inside this step.

Build two lists of orbits.
Iterate the Stars in ID order.
For each Star, roll 1d10 and append the orbit with that number to the planet orbit list.
Append the Star's other nine orbits, in orbit number order, to the spare orbit list.

Shuffle the spare orbit list.
Draw from its start and append each drawn orbit to the planet orbit list until that list's length equals the cluster's planet count.

Each Star ends with 1–10 planet orbits, and no orbit appears twice.

The draws come in order from the path `gen/planets/<counter>`: the 2d4 roll, the 1d10 for each Star in ID order, then the shuffle.
`<counter>` is the planet roll counter, which is 0 on the first attempt and increases by one each time the GM asks for a reroll.
The generator saves it in its metadata, as [ADR 0008](0008-deterministic-randomness.md#4-generator-steps-carry-reroll-counters) requires.

## 4. Planets are created in planet orbit list order

Walk the planet orbit list from the start and create one planet per entry.
Take the planet's ID from the planet ID sequence.
The sequence starts at 1, so the planet at list index `i` gets ID `i + 1`.
The planet records the entry's Star and orbit number, 1–10, but not its orbit ID.
Roll its body type and habitability as [ADR 0010](0010-body-types-and-habitability.md) specifies.

Planet IDs therefore follow the first pass and then the draws.
IDs that followed Star and orbit order would let a player infer how many planets a system has from the gaps between them.

**Example**: A cluster of 100 Stellia averages 170 Stars.
With 170 Stars and a 2d4 roll of 5, the cluster has 850 planets.
The first pass puts 170 orbits in the planet orbit list, one per Star, and the spare orbit list holds the other 1,530.
The next 680 orbits come from the shuffled spare list, and planets 1–170 lie in the first-pass orbits.
