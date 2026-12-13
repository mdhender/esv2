# ADR 0007 | Deposit generation

Date: 2026-12-13

Status: Accepted.

The cluster generator places natural resource deposits on the planets that [ADR 0006](0006-star-and-planet-generation.md) creates.
The [rules reference](../holford-agent-reference.md#3-world-and-reports) states only the resulting bounds.
Generation runs outside the engine and draws as [ADR 0008](0008-deterministic-randomness.md) specifies, under the deposit roll counter.

## 1. The manual sets the bounds, and the project invents the rest

The manual (source lines 178–188, 381) gives a cap of 40 deposits per planet and 1,000,000–99,000,000 units of one resource per deposit.
Deposits lie on terrestrial planets, on asteroid belts or on the moons of gas giants.
The manual mentions yield only as a column on its printout forms and never says how it is determined.

The project invented the cluster total, the equal resource odds and the yield roll.

## 2. Deposits are a separate step after planets

Generate deposits only after the planet step of [ADR 0006](0006-star-and-planet-generation.md) has given every planet its ID and orbit.
The step has three parts, run in order: count the deposits (§3), assign each one a planet (§4), then create them (§5).

The cluster-wide draws come from the path `gen/deposits/<counter>`: the 5d6 roll, then each planet pick in turn.
Each deposit's own draws come from `gen/deposits/<counter>/deposit/<deposit ID>`, in the order §5 gives.
A deposit's resource, quantity and yield therefore depend only on its ID, not on how many draws the placement used.

`<counter>` is the deposit roll counter, which is 0 on the first attempt.
If the GM rejects the deposits and asks for a reroll, the counter increases by one, which changes every path in this step.
The generator saves the counter in its metadata, as [ADR 0008](0008-deterministic-randomness.md#4-generator-steps-carry-reroll-counters) requires.

## 3. The cluster's deposit count scales with its planet count

Roll 5d6 once for the cluster and multiply: deposits = planets × 5d6.
The cluster averages 5–30 deposits per planet, so placement never runs out of room under the cap of 40.

## 4. A list of planet IDs assigns each deposit a planet

Start the list with every planet ID in ascending order, including every asteroid belt and gas giant.
This gives each planet at least one deposit.

Keep a pool of the planet IDs that can take another deposit, sorted by ID.
It starts with every planet ID.
While the list is shorter than the cluster's deposit count, pick a planet from the pool, as [ADR 0008](0008-deterministic-randomness.md#5-dice-and-shuffles-use-only-the-sources-raw-output) defines a pick, and append its ID to the list.
If that brings the planet to 40 entries in the list, remove it from the pool so it is never drawn again.
The rules cap each planet at 40 deposits.

Do not shuffle the list.
Its order reveals only that every planet has a deposit, which the [rules reference](../holford-agent-reference.md#3-world-and-reports) already states, and reports normally hide internal deposit IDs.

## 5. Each list entry becomes one deposit

Walk the list from the start and create one deposit per entry.

- Take the deposit's ID from the deposit ID sequence.
  The sequence starts at 1, so the deposit at list index `i` gets ID `i + 1`.
- Place the deposit on the planet named by the entry.
- Give it the next deposit number on that planet: the number of deposits the planet already has, plus 1.
- Roll its resource, quantity and yield in that order from its own path.

| Attribute | Roll | Range |
|---|---|---|
| Resource | 1d4: 1 = FUEL, 2 = GOLD, 3 = METS, 4 = NMTS | — |
| Quantity | Uniform | 1,000,000–99,000,000 units |
| Yield | 3d8 − 2 | 1–22% |

The yield roll peaks at 11–12%.

**Example**: A cluster has planets 1, 2 and 3, and the 5d6 roll is 6, so it has 18 deposits.
The list starts `1, 2, 3` and 15 picks extend it, such as `1, 2, 3, 2, 1, 2, …`.
Deposit 4 lies on planet 2 as its deposit number 2, and deposit 5 lies on planet 1 as its deposit number 2.
Deposit 4 rolls 1d4, then its quantity, then three d8 from `gen/deposits/0/deposit/4`.
