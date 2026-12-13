# ADR 0008 | Deterministic randomness

Date: 2026-12-13

Status: Accepted.

The generator and the engine derive every random draw from the game's master seed and a stable path naming the decision.
The same master seed, path and inputs always produce the same result, whatever else ran first.
This record replaces the saved generator checkpoint that [ADR 0001](0001-event-sourcing-analysis.md#7-randomness-and-replay) considered and extends its [tie-breaker paths](0001-event-sourcing-analysis.md#6-a-stable-decision-path-makes-tie-breakers-reproducible) to every random decision.

## 1. A master seed keys every source

Each game has a `uint64` master seed.
Expand it with SplitMix64 into a second seed: `k1 = master`, `k2 = splitmix64(master)`.

```go
func splitmix64(x uint64) uint64 {
	x += 0x9e3779b97f4a7c15
	x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9
	x = (x ^ (x >> 27)) * 0x94d049bb133111eb
	return x ^ (x >> 31)
}
```

## 2. Each decision draws from a source derived from its path

A path is an ordered list of segments that names one decision.
Write it with `/` separators, such as `turn/7/phase/18/control/planet/437`.

Derive the decision's source as follows:

1. Encode the path by writing each segment as its byte length in unsigned varint form followed by its UTF-8 bytes.
   Write integers as decimal strings.
2. Compute `seed = SHA-256(le64(k1) ‖ le64(k2) ‖ encoded path)`.
3. Create the source with `rand.NewChaCha8(seed)`.

Length prefixes keep `a/bc` and `ab/c` distinct.
A decision's result depends only on its path and inputs, so an unrelated draw elsewhere never shifts it.
No generator state needs to be saved between stages, and snapshots need no random checkpoint.

## 3. Paths name decisions by stable game facts

- Build paths from the turn, phase, decision kind, entity IDs and a local draw number when one decision needs several draws.
- Never use a global draw count, event offset, map traversal order or the wall clock.
- When one decision draws several values, take them from its source in the order the governing ADR or rule specifies.

**Example**: `turn/7/phase/18/control/planet/437` names the control contest for planet 437 in turn 7.

## 4. Generator steps carry reroll counters

The GM may keep the master seed and have the generator roll a step again.
Each generation step has its own counter, starting at 0, and includes it in its paths.
Rolling a step again increments only that step's counter.
Later steps take the new results as inputs and so change too.
Save the master seed and every step's counter in the generator's metadata.
Together they let the GM recreate the entire cluster deterministically, including any rerolled steps.

| Counter | Step |
|---|---|
| Cluster roll | Stellium coordinates ([ADR 0009](0009-stellium-coordinates.md)) |
| Stellia roll | Star counts ([ADR 0006](0006-star-and-planet-generation.md)) |
| Planet roll | Planet count and orbits ([ADR 0006](0006-star-and-planet-generation.md)) |
| Body roll | Body types and habitability ([ADR 0010](0010-body-types-and-habitability.md)) |
| Deposit roll | Deposits ([ADR 0007](0007-deposit-generation.md)) |

**Example**: `gen/cluster/0` draws the coordinate picks for every Stellium on the first cluster roll.
`gen/stellia/0/stellium/17` names the Star-count roll for Stellium 17 on the first stellia roll.
`gen/planets/2` names the planet step on its third roll, which draws 2d4, the first-pass orbits and the shuffle in that order.
`gen/bodies/0/planet/12` draws the body type and then the habitability of planet 12 on the first body roll.
`gen/deposits/0` draws the deposit step's 5d6 and then its planet picks, and `gen/deposits/0/deposit/9` draws the resource, quantity and yield of deposit 9 in that order.
`setup/home/437/bump/2` draws the planet pick for the second bump of home world 437 ([ADR 0011](0011-home-systems.md#8-each-nation-after-the-first-earns-one-bump-anywhere-in-the-stellium)).

## 5. Dice and shuffles use only the source's raw output

The `math/rand/v2` documentation fixes no values for `Rand` helper methods such as `IntN` and `Shuffle` across Go releases.
Build every draw on the source's `Uint64` instead, so a Go upgrade cannot change a seeded galaxy.

| Draw | Definition |
|---|---|
| `n(k)` for `k > 0` | Let `limit = 2^64 − (2^64 mod k)`. Draw `v` until `v < limit`, then return `v mod k`, giving `0..k−1` |
| `NdS` | Sum `n(S) + 1` over `N` draws, in order |
| Uniform `a..b` | `a + n(b − a + 1)` |
| Pick from a list | Sort the list canonically, then take index `n(len)` |
| Shuffle | For `i` from `len − 1` down to 1, swap `i` with `n(i + 1)` |

Keep test vectors that pin the first outputs for a fixed master seed and path, so any change to the derivation fails a test.

## 6. Events record outcomes

Every random decision in the engine emits an event recording its path and outcome.
The generator's output is the generated world itself.
Replay applies the recorded outcome and never draws.
Re-execution derives the same source from the same path and reaches the same outcome.
