# ADR 0009 | Stellium coordinates

Date: 2026-12-13

Status: Accepted.

The cluster generator places 100 Stellia in a cube with sides of length 31 and gives each Stellium 1 to 5 Stars.

It reproduces the historical generator's uniform cube, which does not try to space Stellia evenly or to put neighbours within reach of every Stellium.
The project accepts that unfairness.

The generator runs outside the engine and draws as [ADR 0008](0008-deterministic-randomness.md) specifies, under the cluster and stellia roll counters.

The GM may build a cluster another way, by hand or with another generator.
The store's model defines the generator's output, so any generator that fills that model is compatible.
The generator saves the master seed, the shape (`cube`), the coordinate range, the Stellium count and every step's counter in its metadata, so the GM can rebuild the cluster.

## 1. The manual sets the cube and the count

This generator creates a Cluster of 100 Stellia and coordinates of three integers in `0..30`.
The cube therefore has sides of 31 cells and holds 29,791 cells.
Each Stellium occupies its own cell, because its coordinates are its display address.

## 2. Each Stellium takes a cell from the pool of free cells

Build a pool of every cell in the cube, sorted by x, then y, then z.
Repeat 100 times:

1. Pick a cell from the pool, as [ADR 0008](0008-deterministic-randomness.md#5-dice-and-shuffles-use-only-the-sources-raw-output) defines a pick, and remove it from the pool.
2. Create a Stellium at that cell with the next ID from the Stellium ID sequence.
3. Roll its Star count, letter its Stars A onward, and give them the next IDs from the Star ID sequence in letter order.

The picks come in order from the path `gen/cluster/<counter>`, where `<counter>` is the cluster roll counter.
Each Star-count roll comes from its own path, `gen/stellia/<counter>/stellium/<Stellium ID>`, where `<counter>` is the stellia roll counter.
A Stellium's Star count therefore depends only on its ID, not on the picks.

Both counters are 0 on the first attempt.
If the GM rejects the coordinates and asks for a reroll, the cluster roll counter increases by one, which moves every Stellium.
If the GM rejects only the Star counts, the stellia roll counter increases by one and the coordinates stay.
Either reroll changes the planet and deposit steps that follow, as [ADR 0008](0008-deterministic-randomness.md#4-generator-steps-carry-reroll-counters) describes.

Stellium IDs follow pick order.
They reveal nothing, because every player receives the coordinates of every Stellium at setup.

Placement is uniform, with no minimum spacing between Stellia.

### 2a1. Each Stellium rolls for its Star count

Roll 1d100 for each Stellium as it is created.

| Roll | Stars |
|---|---:|
| 1–50 | 1 |
| 51–85 | 2 |
| 86–96 | 3 |
| 97–99 | 4 |
| 100 | 5 |

Letter the Stars of each Stellium A through E in order.
Assign Star IDs as each Stellium is created, in letter order, so Star IDs follow Stellium ID order.

Star IDs follow Stellium ID and then letter order, so the Stars of one Stellium have consecutive IDs.
They reveal nothing, because every player receives the number of Stars in every Stellium at setup.

## 3. Listed distances are Euclidean, rounded up to whole light-years

The distance between two Stellia is the straight-line distance between their coordinates, rounded up to a whole light-year.
Compute it with integers: let `s = dx² + dy² + dz²`, and take the smallest integer `d` with `d² ≥ s`.

Range checks, fuel and every list that players see use this rounded distance.
Rounding up keeps a distance such as √101 ≈ 10.05 out of the range of a TL10 hyper engine.
The 0.1 ly jump within a Star System and the 0.2 ly jump between Stars of one Stellium are fixed by the jump rules; the generator does not store them.

**Example**: Stellia at `04/12/09` and `05/14/11` are √9 = 3 ly apart.
Stellia at `04/12/09` and `05/13/09` are √2 ≈ 1.41 ly apart, listed as 2 ly.
