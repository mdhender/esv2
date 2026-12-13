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

## 2. The cluster's deposit count scales with its planet count

After every planet has an orbit, roll 5d6 once for the cluster and multiply: deposits = planets × 5d6.
The cluster averages 5–30 deposits per planet, so placement never runs out of room under the cap of 40.

## 3. Every planet gets one deposit before the rest are placed

Give each planet, including every asteroid belt and gas giant, one deposit.
Place each remaining deposit on a planet chosen at random from those with fewer than 40 deposits.

Allocate each deposit's ID when it is placed, so IDs reveal nothing about which planet holds a deposit.
Number deposits sequentially within their planet in the order they arrive, starting at 1.

## 4. Each deposit rolls its resource, quantity and yield

| Attribute | Roll | Range |
|---|---|---|
| Resource | GOLD, FUEL, METS or NMTS with equal odds | — |
| Quantity | Uniform | 1,000,000–99,000,000 units |
| Yield | 3d8 − 2 | 1–22% |

The yield roll peaks at 11–12%.
