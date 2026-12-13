# ADR 0010 | Body types and habitability

Date: 2026-12-13

Status: Accepted.

The cluster generator gives each planet a body type and a habitability as [ADR 0006](0006-star-and-planet-generation.md#4-planets-are-created-in-planet-orbit-list-order) creates it.
Inner orbits favour terrestrial planets, outer orbits favour gas giants, and habitability peaks at orbit 4.
Generation runs outside the engine and draws as [ADR 0008](0008-deterministic-randomness.md) specifies, under the body roll counter.

## 1. The rules set the types and the range, and the project invents the rolls

The [rules reference](../holford-agent-reference.md#3-world-and-reports) gives three body types, terrestrial, gas giant and asteroid belt, and habitability `H = 0..25`.
It never says how either one is determined.

The project invented the body type table, the habitability formula and the terrestrial bonus.
Gas giants roll habitability like terrestrial planets, which reproduces a quirk of the historical source.
The project accepts that quirk.

## 2. Each planet draws from its own path

Each planet draws from `gen/bodies/<counter>/planet/<planet ID>`: first 1d10 for its body type (§3), then, unless it is an asteroid belt, 3d10 for its habitability (§4).
A planet's body type and habitability therefore depend only on its ID and orbit.

`<counter>` is the body roll counter, which is 0 on the first attempt.
If the GM rejects the body types and asks for a reroll, the counter increases by one, which changes every planet's type and habitability.
Planet IDs, orbits and deposits stay the same, because the planet and deposit steps never read body types.
The generator saves the counter in its metadata, as [ADR 0008](0008-deterministic-randomness.md#4-generator-steps-carry-reroll-counters) requires.

## 3. The orbit sets the body type odds

Roll 1d10 and read the column for the planet's orbit number.

| Orbits | Terrestrial | Asteroid belt | Gas giant |
|---|---|---|---|
| 1–3 | 1–7 | 8–9 | 10 |
| 4–6 | 1–5 | 6–7 | 8–10 |
| 7–10 | 1–2 | 3–4 | 5–10 |

Across a cluster, about 44% of planets are terrestrial, 20% are asteroid belts and 36% are gas giants.

## 4. Habitability falls away from orbit 4

An asteroid belt has habitability 0 and makes no habitability roll.

For a terrestrial planet or a gas giant, roll 3d10 and compute:

```text
H = 3d10 − 5 − 3 × |orbit − 4| + bonus
```

The bonus is 3 for a terrestrial planet in orbits 2–5 and 0 otherwise.
Clamp `H` to 0–25.

Across a cluster, about 35% of all planets are terrestrial with habitability above 0, and about 1.6% are terrestrial with habitability 20 or more.
About 19% of all planets are gas giants with habitability above 0.

**Example**: Planet 12 lies in orbit 3.
Its 1d10 roll is 4, so it is terrestrial.
Its 3d10 roll is 7 + 9 + 2 = 18, so `H = 18 − 5 − 3 + 3 = 13`.
Planet 40 lies in orbit 4, rolls 2 on 1d10 for a terrestrial planet, then 29 on 3d10: `29 − 5 − 0 + 3 = 27`, clamped to 25.
Planet 77 lies in orbit 8, rolls 6 on 1d10 for a gas giant, then 25 on 3d10: `25 − 5 − 12 = 8`.
Both draws for planet 12 come from `gen/bodies/0/planet/12` on the first body roll.
