# ADR 0011 | Home systems

Date: 2026-12-13

Status: Accepted.

The GM chooses home systems from a rated list of Stars, tags one planet per chosen Stellium as its home world and assigns a race and its nations to it.
Creating the race boosts the habitability of the home world's Star System once, and each nation after the first earns one random bump somewhere in the home Stellium.
The rating favours compact single-Star Stellia with close neighbours and enough usable planets near the Star.

Sections 3–10 describe a setup tool that, like the generators, runs outside the engine and only builds the store the engine starts from.
Section 11 lists everything the engine sees of that work.
The two share this record and the random derivation of [ADR 0008](0008-deterministic-randomness.md), and no other document mixes them.

## 1. The rules set the home population, and the project invents the selection

The [rules reference](../holford-agent-reference.md#3-world-and-reports) gives each inhabited Stellium one inhabited planet with 25 player nations forming one race, and an initial home nation TL of 1.
It never says how home systems are chosen or whether settling them changes any planet.

The project invented the candidate rating, the tagging workflow, the habitability boost and the per-nation bump.
This record covers only the choice of home worlds and their habitability.
Starting colonies, population and inventories need a separate record.

## 2. A race lives on one home world, and each player leads one nation

| Term | Meaning |
|---|---|
| Home world | The one tagged planet in a home system. |
| Home system | A Stellium whose home world the GM has tagged. |
| Race | The people of one home world. Its ID is the race number in population codes such as `UEM-14`. |
| Nation | One player's polity. Orders name it as `empire <id>`. |
| Player | The person who submits orders for one nation. The CLI keeps the player ID separately from the orders. |

Each race has exactly one home world and each home world at most one race.
Each nation belongs to one race, and a race has at most 25 nations.
Earlier notes call a race a species, and call a nation an empire or a player.
Races and nations take IDs from their own sequences, starting at 1 and never reused, so deleting race 3 and creating another gives the new race ID 4.
Race numbering from 1 keeps `UEM-0` free to mean the player's own race, as [ADR 0002](0002-order-grammar.md) requires.

The GM decides how many home systems a game has.
The manual's 10 home systems of 25 nations each describe a full game, not a requirement.

## 3. Each Star is a candidate

The setup tool shows the GM every Star in the Cluster as its own candidate.

### 3a. Eligibility counts usable planets near the Star

A Star is eligible when it has:

- at least 3 planets that are not asteroid belts, and
- at least 1 planet that is not an asteroid belt in orbits 1–4.

Terrestrial planets and gas giants both count.

### 3b. A Stellium's spacing is the radius that reaches its four nearest neighbours

A Stellium's spacing is the radius of the smallest sphere, centred on the Stellium, that encloses its four nearest neighbours.
That radius is the listed distance to its fourth-nearest neighbour.

Sort the listed distances from the Stellium to every other Stellium in ascending order, keeping duplicates, and take the fourth.
Listed distances are the whole light-years of [ADR 0009](0009-stellium-coordinates.md#3-listed-distances-are-euclidean-rounded-up-to-whole-light-years), so spacing is an integer.
Ties need no rule, because only the fourth distance matters, not which Stellium lies at it.
Every Star in a Stellium has its Stellium's spacing.
Rating needs a Cluster of at least 5 Stellia.

**Example**: A Stellium's listed distances to its nearest neighbours are 3, 5, 5, 7 and 7 ly.
Its spacing is 7.

### 3c. The candidate list sorts eligible Stars by Stellium size, then spacing

Sort the Stars with these keys, in order:

1. Eligible Stars before ineligible Stars.
2. For eligible Stars only, fewer Stars in the Stellium first.
3. For eligible Stars only, smaller spacing first.
4. More planets that are not asteroid belts first.
5. More planets that are not asteroid belts in orbits 1–4 first.
6. Lower Star ID first.

Star IDs follow Stellium ID and then letter order, as [ADR 0009](0009-stellium-coordinates.md#2a1-each-stellium-rolls-for-its-star-count) assigns them.
Ordering by Stellium ID and then Star letter therefore gives the same order as Star ID.

## 4. The rating places each Star in its Stellium's band

Each eligible Star gets a rating from 1.0 to 100.0, and each ineligible Star gets 0.
The Stellium's Star count picks the band, and the Star's proximity picks its place in the band.

| Stars in Stellium | Band | Band in tenths |
|---:|---|---|
| 1 | 80.0–100.0 | 800–1000 |
| 2 | 60.0–79.9 | 600–799 |
| 3 | 40.0–59.9 | 400–599 |
| 4 | 20.0–39.9 | 200–399 |
| 5 | 1.0–19.9 | 10–199 |

Let `min` and `max` be the smallest and largest spacing among all eligible Stars in the Cluster, whatever their band.
Proximity is `(max − spacing) / (max − min)`, so the closest-packed eligible Star scores 1 and the most isolated scores 0.
When `max = min`, including when only one Star is eligible, every eligible Star has proximity 1 and rates at the top of its band.

Compute the rating in whole tenths with integers, rounding half up:

```text
rating = lo + floor((2 × (max − spacing) × (hi − lo) + (max − min)) / (2 × (max − min)))
```

Here `lo` and `hi` are the band's bounds in tenths.
Display the rating as tenths divided by 10, with one decimal.

The bands do not overlap, so sorting eligible Stars by descending rating gives the order of keys 2 and 3.
Stars with equal ratings fall through to keys 4–6.
The rating ignores habitability, so neither the boost nor the bumps change it.
It depends only on the generated Cluster, so the setup tool computes it on demand and saves it nowhere.

**Example**: The eligible Stars' spacings run from 6 to 20.
A single-Star Stellium with spacing 6 rates 100.0 and one with spacing 20 rates 80.0.
A single-Star Stellium with spacing 9 rates `800 + floor((2 × 11 × 200 + 14) / 28) = 800 + 157`, or 95.7.
A Star in a two-Star Stellium with spacing 13 rates `600 + floor((2 × 7 × 199 + 14) / 28) = 600 + 100`, or 70.0.

## 5. The GM tags one home world per Stellium

The GM tags a planet as a potential home world.
The tag succeeds only when:

- the planet is terrestrial,
- its Star is eligible under §3a, and
- no planet in its Stellium is already tagged.

Tagging changes no planet.
It only makes the Stellium a home system.

The GM can untag a home world until a race exists for it.
Untagging changes no planet.
Once a race exists, the tag is permanent, even if the race is later deleted.

## 6. The home system list puts settled systems first

The setup tool lists home systems sorted by:

1. Home systems with a race, by ascending race ID.
2. Home systems without a race, by descending rating of the home world's Star.
3. Ascending Stellium ID.

## 7. The first race on a home world boosts its Star System once

Creating a race on a home world applies the boost.
The GM can create the race directly, or the setup tool creates it when the GM assigns the home world's first nation.

The boost changes only the planets of the home world's Star:

- The home world's habitability becomes 25.
- Every other planet of that Star that is not an asteroid belt and has habitability below 15 gains 5, up to 15.
- Planets at 15 or more and asteroid belts are unchanged.

The planets of the Stellium's other Stars are unchanged.
Habitability never exceeds 25, so setting the home world to 25 never lowers it.
The boost can make a planet with habitability 0 habitable.

The setup tool records that the home world has been boosted, and the boost never runs again for that home world.
The record is a flag, not a timestamp, so rebuilding setup yields identical results.

## 8. Each nation after the first earns one bump anywhere in the Stellium

The setup tool keeps a bump count for each home world, starting at 0.
After the GM assigns a nation, let `n` be the race's current nation count.
If `n − 1` exceeds the bump count, apply bump number `bump count + 1` and increase the bump count by one.

A bump picks one planet, as [ADR 0008](0008-deterministic-randomness.md#5-dice-and-shuffles-use-only-the-sources-raw-output) defines a pick, from every planet in the home Stellium that is not an asteroid belt.
The list includes the home world and the planets of every Star in the Stellium, sorted by planet ID.
If the picked planet's habitability is below 15, it gains 1.
Otherwise the bump is forfeited and the pick is not repeated.
The bump count rises either way.

Bump `k` for home world `h` draws from `setup/home/<h>/bump/<k>`, where `<h>` is the home world's planet ID.
A bump's result therefore depends only on the home world, the bump number and the Stellium's planets.

A race has at most 25 nations, so a home world receives at most 24 bumps.

## 9. Changes are never reversed

- Removing a nation does not undo its bump.
  The bump count follows the highest nation count the race has reached, so a nation that replaces one that left earns no new bump.
- The GM can delete a race only while it has no nations.
  The boosted habitability stays, and the boost flag prevents a later race on the same home world from boosting it again.
- A later race on the same home world inherits the home world's bump count.
- The GM cannot untag a home world once a race has existed for it, so a boosted system stays a home system.

**Example**: Planet 437 is the home world of a two-Star Stellium.
Star A has planets 431, 437 and 512 and asteroid belt 588.
Star B has planet 640.
Before the boost, the habitabilities of 431, 437, 512 and 640 are 8, 19, 12 and 9.

| Step | 431 | 437 | 512 | 640 | Bump count |
|---|---:|---:|---:|---:|---:|
| Race created | 13 | 25 | 15 | 9 | 0 |
| Nation 1 joins | 13 | 25 | 15 | 9 | 0 |
| Nation 2 joins, bump 1 picks 512, forfeited | 13 | 25 | 15 | 9 | 1 |
| Nation 3 joins, bump 2 picks 640 | 13 | 25 | 15 | 10 | 2 |
| Nation 3 leaves | 13 | 25 | 15 | 10 | 2 |
| Nation 4 joins, count 3, no bump | 13 | 25 | 15 | 10 | 2 |
| Nation 5 joins, bump 3 | … | … | … | … | 3 |

The boost leaves planet 640 at 9 because it orbits Star B, but bump 2 can still pick it.
Planet 588 stays at 0 throughout.
Bump 2 draws from `setup/home/437/bump/2`.

## 10. The setup tool saves enough to rebuild its work

Tagging, creating and deleting races, assigning and removing nations, the boost and the bumps all happen before the store is handed to the engine.
They emit no engine events, as option A of [ADR 0001](0001-event-sourcing-analysis.md#option-a-initial-snapshot) allows.

The final habitability depends only on the generated Cluster, the home worlds that have been boosted and each home world's bump count.
The boost and the bumps of one home system touch only its own Stellium, and no two home systems share a Stellium, so the order in which the GM settles them does not matter.
Save every home world's planet ID, boost flag and bump count in the setup metadata alongside the generator's counters.
With the master seed, they let the GM rebuild the setup exactly.
Tags, ratings, boost flags and bump counts stay in that metadata and never enter the engine's model.

Rerolling a generator step under [ADR 0008](0008-deterministic-randomness.md#4-generator-steps-carry-reroll-counters) removes every tag.
Once any race has existed, the generator refuses to reroll any step.

## 11. The engine sees only races, nations and habitability

The store the engine starts from holds:

- each planet's habitability, after any boost and bumps,
- each race's ID, name and home world, and
- each nation's ID and race.

The engine treats these as given.
It never reads ratings, tags, boost flags or bump counts, and it never boosts or bumps habitability.

The [rules reference](../holford-agent-reference.md#3-world-and-reports) states these rules and the [glossary](../glossary.md) defines the terms, without mentioning the setup tool.
