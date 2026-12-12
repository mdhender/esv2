# Empyrean Challenge | Event sourcing

**Proposal**: Keep an authoritative turn 0 snapshot and an append-only log of resolved events for each subsequent stage.
Run the engine against an in-memory model and save a complete snapshot after each stage.
Validate this design with a prototype before committing to engine interfaces or storage formats.

The [Holford agent reference](holford-agent-reference.md) governs game behavior.
This proposal uses one phase per stage as an example and leaves open rules unresolved.

## 1. Why keep both events and snapshots?

Consider a player asking why a factory produced fewer units than expected.
A snapshot shows the remaining inventory and work in progress (WIP).
Two snapshots show the net change, but several operations can produce the same change.
An event log can show which inputs the factory reserved, what limited production and which lots stalled.
The engine must record those reasons when it makes the decisions if we want to explain them later.

The distinction also matters for reports.
Phase 11 observes ships before phase 13 moves them.
The final state alone cannot tell us what each player saw.

| Design | Benefit | Cost |
|---|---|---|
| Snapshots only | Load any saved stage directly | Preserve observations and explanations separately |
| Events since setup | Reconstruct the history of every change | Replay earlier stages whenever loading a game |
| Events and stage snapshots | Load directly and retain the history | Store both representations and verify that they agree |

The third option fits the game's 22 ordered phases and the requirement to restore individual stages.
The engine can still query the whole world directly while resolving a phase.
It needs no message broker or asynchronous event delivery.

## 2. Orders express intent and events record outcomes

An order describes what a player wants to happen.
The CLI preserves the original submission and its metadata even if the engine rejects the order.
An event describes what actually happened.

**Example**: A successful transfer moves 100 METS from colony 12 to ship 45.
One event records both sides so replay cannot apply a debit without its matching credit.
The field names and quantity encoding are illustrative.

```json
{
  "sequence": 1842,
  "turn": 7,
  "phase": 7,
  "type": "inventory.transferred",
  "data": {
    "from": {"kind": "colony", "id": 12},
    "to": {"kind": "ship", "id": 45},
    "item": "METS",
    "quantity": "100"
  }
}
```

Object references include the kind because ships and colonies may use separate ID sequences.
The event sequence orders records within one game independently of object IDs.
Events caused by player orders should identify the originating submissions and orders so the game master can trace an outcome.

Record meaningful operations at the level needed to explain and reproduce their effects.
For example, recording a lot's progress separately from its initial reservation makes it clear that advancing the lot consumes no additional reserved inputs.
Recording individual field assignments obscures that relationship.
Replacing the entire colony obscures which operation changed it.

## 3. The engine resolves orders and applies events

The CLI loads the store and uses an input adapter to build the engine model.
The engine owns phase order and game rules.
An output adapter converts the resulting events and state back to the store representation.
The CLI handles persistence and recovery, and generators remain outside the engine.

The engine has two distinct responsibilities:

- **Resolve**: Read the current state and applicable orders, make any required random choices and emit events.
- **Apply**: Update state from recorded facts without reconsidering orders or drawing random numbers.

During normal execution, every persistent change to the game world goes through the same application logic used for replay.
The engine can alternate resolution and application within a stage.
For example, phase 8 assembly can use stock received in phase 7 because the engine has already applied the transfer.

Resolve actions sequentially, preserving explicit priorities and each player's within-phase order.
Break remaining ties with a roll derived from the game seed and a [stable decision path](adrs/0001-event-sourcing-analysis.md#6-a-stable-decision-path-makes-tie-breakers-reproducible).
Log the path, ordered candidates, roll and outcome so replay never needs to roll again.

## 4. Observations preserve what a player could see

Some events carry information without changing the physical world.

- State changes record outcomes such as a transfer or an advance in production.
- Observations record the recipient and the fields visible at the time of observation.
- Diagnostics explain outcomes such as a rejected order or a production constraint.

For example, a probe may report an individual ship's ID and mass in phase 11.
If that ship leaves in phase 13, the report still needs the earlier observation.
Automatic local sensors have different visibility and approximation rules from probes.
Recording the permitted values at observation time avoids looking up the ship's later location or revealing extra detail.

The full log belongs to the game master.
A report builder outside the engine reads only event logs, including turn 0 observations for initial reports.
It filters entities and fields according to each player's knowledge at the time of each event.
The log must contain all reportable facts, even when a value did not change.

## 5. Replay and re-execution answer different questions

**Replay** reconstructs what happened by applying committed events to a known starting state.
For competing control claims, replay applies the recorded winner without drawing again.
It does not need the original orders or the current rules for selecting a winner.

**Re-execution** asks what the engine would do given the same starting state and orders.
Reproducing a run requires the same rules, engine behavior, random generator state and processing order.
Changing the rules may legitimately produce a different result.

Use an explicitly seeded `math/rand/v2` generator and stable traversal wherever order affects results or random draws.
Avoid dependence on Go map iteration order or the wall clock.
`math/rand/v2.PCG` is a candidate because it supports saving and restoring its binary state.

Recording a random outcome reconstructs the decision but does not advance the generator during replay.
Include a stage completion record in the log with the resulting generator checkpoint and stage position, even for a stage with no world changes.
This lets the next stage continue from the correct random state after rebuilding a missing snapshot.

Snapshots must also preserve ID allocation counters, fractional balances, outstanding commitments, persistent permissions and victory streaks.
Preserve [actual allocations and standing requirements](adrs/0004-allocations.md) independently of the census so restoring after phase 19 does not prematurely rebuild staffing.
Reconstructing the next ID from surviving objects would reuse an ID if the most recently allocated object had been deleted.
Event application must preserve the same counters as normal execution.

## 6. Turn 0 establishes the starting state

The simplest starting point is an authoritative snapshot of the configured game, including the initial generator checkpoint and ID counters.
Keep the configuration and generator inputs alongside it.
Restoring the game then requires no rerun of the world generator.

Alternatively, initialization events could describe the creation of every player, star, planet and colony.
That would allow auditing individual generation steps at the cost of additional event types and replay work.
Start with the snapshot unless we need that history.
Any special turn 0 game rules belong in the rules reference.

## 7. Each store holds one game's history

**Example**: The following layout shows two stages of turn 1.
The separate CLI specification will define file names and recovery procedures.

```text
games/es01/
  game.json
  t0/
    configuration.json
    events.jsonl
    snapshot.json
    reports/
  t1/
    orders/
      player-001.json
      player-002.json
    stages/
      phase-01/
        events.jsonl
        snapshot.json
        manifest.json
      phase-02/
        events.jsonl
        snapshot.json
        manifest.json
    reports/
      player-001.json
      player-002.json
```

JSON Lines allows incremental reads and writes of individual events.
A JSON array is an alternative if every file must be a standalone JSON document.
Either encoding must round-trip `float64` values without applying the three-decimal display limit.

The CLI publishes the event log, snapshot and manifest together as one completed stage.
An interrupted write must leave the last completed stage usable.
The manifest can identify the preceding stage, event sequence range, rules and engine versions, schema versions and checksums of the inputs and outputs.

The turn 0 snapshot and subsequent committed logs determine the game state.
Later snapshots are shortcuts that can be rebuilt from any earlier verified snapshot and the intervening logs.
A missing log leaves a gap in history even if a later snapshot survives.
Restoring an earlier stage for investigation should leave the original history intact.

## 8. What the prototype needs to establish

Event sourcing adds application logic, long-term support for old event formats and storage for each stage snapshot.
Changes to game rules must preserve the meaning of historical events.
Measure snapshot size, event volume and replay time before introducing compression or less frequent snapshots.

Use isolated fixtures based on settled rules rather than the handwritten sample report.

| Fixture | What to check |
|---|---|
| Phase 7 transfer | Both inventories change together and total quantity stays constant |
| Phase 21 manufacturing | Fractional WIP survives a stall or split and delivery consumes reservations exactly once |
| Phase 11 observation followed by phase 13 movement | The recipient sees the earlier observation with only the permitted fields |

For each fixture, run a stage and save its events and snapshot.
Discard the resulting in-memory state and reconstruct it from the previous snapshot and the saved events alone.
Compare the complete reconstructed state with the saved snapshot, including ID counters and the random checkpoint.
Run the next stage from both versions and compare events and resulting states.

Also repeat execution from identical inputs, test allocation after deletion and reload, and exercise a random decision followed by another random draw.
Verify that a missing snapshot can be rebuilt and that a missing event log is detected.

Adopt event sourcing if these checks demonstrate faithful recovery and the history explains outcomes at an acceptable cost.
If maintaining replayable events proves too expensive, keep authoritative stage snapshots and retain the events needed for reporting and diagnostics.
That alternative gives up reconstruction from events and should be evaluated explicitly before choosing it.
