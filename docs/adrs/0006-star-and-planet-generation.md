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

## 3. Every Star gets one planet before the rest are drawn

Build the list of all orbits: orbits 1–10 of every Star.
Iterate the Stars, roll 1d10 for each and place one planet in that orbit.
Remove those orbits from the list.
Shuffle the remaining orbits and draw without replacement until every planet has an orbit.

Each Star ends with 1–10 planets, and no orbit holds more than one planet.

Assign planet IDs in the order planets are placed, first pass then draws.
IDs that followed Star and orbit order would let a player infer how many planets a system has from the gaps between them.

**Example**: A cluster of 100 Stellia averages 170 Stars.
With 170 Stars and a 2d4 roll of 5, the cluster has 850 planets.
The first pass places 170 planets, one per Star.
The remaining 680 planets are drawn from the other 1,530 orbits.
