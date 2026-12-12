# ADR 0001 | Event sourcing for ESV2

Date: 2026-12-12

Status: Sequential resolution, replayable tie breakers and log-only reporting accepted.
Using events as the authoritative history for state recovery remains proposed pending a prototype.

**Recommendation**: Use event sourcing with an in-memory state model and snapshots at every stage.
Make events the authoritative history after setup without requiring the engine to operate directly on an event stream.

This record preserves the reasoning behind the [event sourcing proposal](../event-sourcing.md).
The [Holford agent reference](../holford-agent-reference.md) governs the game rules.
Examples here illustrate the design and do not settle open rules, interfaces or file formats.

## 1. Why event sourcing fits this game

Empyrean Challenge has a fixed execution sequence, delayed effects, hidden information and random decisions.
These give a history of resolved outcomes practical uses beyond saving a game.

| Game mechanic | Architectural implication |
|---|---|
| 22 ordered phases | Each phase provides a natural transaction and snapshot boundary. |
| Sequential resolution in phase 1 | Each action sees the effects of earlier actions, so the log must explain contested priority. |
| Transfers before assembly | Effects from one phase must be available to the next. |
| Sensor reports before movement | Final state cannot reconstruct everything a player observed earlier in the turn. |
| Manufacturing and work in progress (WIP) | History can explain reservations, partial progress, stalled production and delivery. |
| Random selection among competing control claims | Recording the outcome allows replay without repeating the decision. |
| Victory streaks | State transitions matter across turns. |
| Fractional quantities | A record of each operation helps locate accounting and conservation errors. |

Consider a player asking why a factory produced fewer units this turn.
A snapshot tells the game master what the factory produced.
A sufficiently detailed event log can explain what resources were available, what the factory reserved, what limited production and what work remains unfinished.
The engine must record those reasons while it still knows them.

## 2. Three architectural approaches

| Capability | Snapshots only | Event streams only | Events and snapshots |
|---|---|---|---|
| Engine queries | Read current state | Reconstruct or maintain a working model | Read current state |
| Historical reconstruction | Saved boundaries only | Replay to a chosen point | Replay from a verified snapshot |
| Explain individual outcomes | Limited to saved details | Recorded events | Recorded events |
| Restore a specific stage | Direct load | Replay from setup | Direct load |
| Regenerate player reports | Insufficient without a reporting log | Filter recorded facts | Filter recorded facts |
| JSON persistence | One representation | One history | History and derived snapshots |
| Schema evolution | Migrate saved states | Preserve old event meanings | Preserve events and migrate or rebuild snapshots |
| Implementation complexity | Low | High for a stream-only engine | Moderate |
| Debugging | Compare snapshots | Examine events | Compare snapshots and examine intervening events |

The third approach best fits the requirement to restore any stage and explain what happened during it.
Event sourcing does not require an event-driven engine.
A synchronous Go library can work with game objects and produce events without a message broker, event bus, background workers, distributed transactions or a CQRS framework.

## 3. Proposed architecture

```text
                         CLI
          load · run · save · restore · generate
                          │
       ┌──────────────────┴──────────────────┐
       │                                     │
       ▼                                     ▼
  JSON store                            Game engine
  ┌─────────────┐                     ┌───────────────────┐
  │ Orders      │── input adapter ──► │ In-memory state   │
  │ Snapshots   │                     │ Orders            │
  │ Event logs  │                     │ Phase resolution  │
  │ Checkpoints │◄─ output adapter ── │ Event application │
  └─────────────┘                     └───────────────────┘

  Event logs ──► Player visibility filter ──► Report builder ──► Reports
```

The CLI loads the store and calls the input adapter to build the engine model.
The engine receives the current state, applicable orders and a source of randomness.
It owns the rules and phase ordering and returns an updated game state and a sequence of events.
The CLI uses the output adapter to convert the results to the store representation and saves the completed stage.

The engine also accepts previously recorded events to reconstruct state.
It knows nothing about JSON, files, directories, command-line arguments or how the Cluster was generated.
Generators and recovery procedures stay outside the engine.

## 4. Separate orders, events and state

### Orders express intent

An order describes something a player wants to happen.
For example, `colony 12, transfer, 100, METS, ship 45.` requests a transfer.
It may succeed, fail or produce a partial transfer under the rules.
Preserve the submitted order and its metadata separately from the outcome.

### Events record facts

An event describes something that actually happened.
This example assumes the full transfer succeeded.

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

The transfer is one game operation, so a single event records both sides.
Two independent adjustments could leave a debit without its matching credit.
If only 60 units moved, the event would record 60 and the order would still request 100.
Link order-driven events to their originating submissions so the game master can trace the difference.
Persist enough digits to recover each fractional `float64` value without applying report rounding.

### State describes the game now

The engine queries the current world when resolving orders.
The state must contain everything needed to continue processing:

- Players, Stellia, Stars, orbits, planets, colonies, ships and other game objects.
- Inventories, populations, production groups and WIP.
- Permissions, relationships, victory streaks and persistent settings.
- Outstanding commitments and delayed effects.
- Turn and phase position.
- ID allocation counters for each sequence, including IDs of deleted objects in the allocation history.
- Random generator state or equivalent reproducibility information.

## 5. How the engine should process events

The engine needs two conceptual operations:

```text
Resolve(state, orders, randomness) → events
Apply(state, events)              → new state
```

`Resolve` implements the rules and determines what happens.
`Apply` implements the consequences using facts that have already been established.
Replay must never resolve the same decision twice.

```text
Normal execution

  State + Orders + Randomness
               │
               ▼
            Resolve
               │
               ▼
             Events ──────────► Stage log
               │
               ▼
       Apply to prior state
               │
               ▼
           New state ─────────► Stage snapshot

Replay

  Previous state + Recorded events
               │
               ▼
             Apply
               │
               ▼
           New state
```

Every persistent game-world mutation must pass through the same event application logic used for replay.
Otherwise the log eventually stops being sufficient to reconstruct the game.

## 6. A stable decision path makes tie breakers reproducible

Resolve one action, apply its events and evaluate the next action against the resulting state.
Respect rule priorities and the order within each player's submission before breaking ties.
For a tie, derive a dedicated random draw from the game seed and a stable path identifying the contest.

For example, `turn/7/phase/18/control/planet/437` identifies a contest for planet 437.
List eligible claims in canonical order by player ID and original order position, then roll for an index into that list.
The sort fixes the mapping from rolls to claims without favoring the first player.
If the same contest needs another draw, append a local draw number to the path.
Never use a global event offset, map traversal order or the number of unrelated draws as part of the path.

Record the path, ordered candidates, roll and selected claim together.
Re-execution derives the same roll even if an unrelated contest consumed a draw first.
Replay applies the recorded selection directly.

## 7. Randomness and replay

| Operation | Purpose | Draw random numbers? |
|---|---|---|
| Replay | Reconstruct what happened. | No |
| Re-execute | Run the rules again from an earlier state. | Yes, when required by the rules |

When competing control claims require a random decision, record the selected outcome in an event.
Applying that event never makes another random selection.
This protects history from later changes to the engine's sequence of random draws.

For reproducible re-execution, use an explicitly seeded generator from `math/rand/v2`.
`math/rand/v2.PCG` is an initial candidate because it supports binary marshaling and unmarshaling.

- Keep iteration stable wherever order affects results or random draws.
- Avoid package-level random functions and wall-clock dependencies in resolution.
- Record engine and rules versions for historical runs.
- Preserve the generator position at every stage boundary.

Applying recorded outcomes does not advance the generator.
Include the resulting generator checkpoint and stage position in a completion record even if no world objects changed.
Restoring that checkpoint lets the next stage continue correctly after rebuilding a missing snapshot.

## 8. Some events do not change the world

Automatic sensors, probes and surveys reveal different information to different players.
Preserve what each player was entitled to observe at the time of observation.

```text
Phase 11: Player 3's probe observes ship 45 in Stellium 17.
Phase 13: Ship 45 moves to Stellium 22.
Phase 22: The turn concludes.
```

Looking up the ship in the final state would give the wrong location for the earlier probe report.
The observation needs the recipient and the permitted values, including any required approximations.

| Category | Examples | Changes world state? |
|---|---|---|
| State changes | Inventory transferred, production advanced, ship moved | Yes |
| Observations | Probe result, survey result, sensor contact | Not necessarily |
| Decisions and diagnostics | Order rejected, production constrained | Not necessarily |

The event log is privileged game-master data.
Build reports outside the engine using only committed event logs.
Filter each event by the entities and fields visible to that player at event time before formatting it.
Include reportable facts such as unchanged census totals in the log when needed so the reporter never queries authoritative state.
Never expose raw events as player reports.

## 9. Proposed datastore layout

Keep one game per JSON store and give each completed stage its own event log and snapshot.
This example uses one phase per stage and a turn 0 log for initial reports.
Section 10 distinguishes those observations from events that reconstruct the generated world.

```text
games/
└── es01/
    ├── game.json
    ├── t0/
    │   ├── configuration.json
    │   ├── events.jsonl
    │   ├── snapshot.json
    │   └── reports/
    └── t1/
        ├── orders/
        │   ├── player-001.json
        │   └── player-002.json
        ├── stages/
        │   ├── phase-01/
        │   │   ├── events.jsonl
        │   │   ├── snapshot.json
        │   │   └── manifest.json
        │   └── phase-02/
        │       ├── events.jsonl
        │       ├── snapshot.json
        │       └── manifest.json
        └── reports/
            ├── player-001.json
            └── player-002.json
```

JSON Lines supports incremental reads and writes.
Ordinary JSON arrays may be preferable if every file should be a standalone JSON document.
The separate CLI specification should settle file names and recovery procedures.

A stage manifest could identify:

- The game, turn, phase and preceding stage.
- The first and last event sequence numbers.
- Rules, engine and storage schema versions.
- Checksums of inputs and the resulting snapshot.
- The random generator checkpoint needed to continue execution.

The CLI should publish a completed stage atomically so an interrupted run cannot leave a partially saved stage that appears complete.

### Which file is authoritative?

| Data | Role |
|---|---|
| Configuration | Original game setup inputs |
| Orders | Original player submissions |
| Turn 0 snapshot | Authoritative initial state under option A |
| Events | Authoritative history of subsequent resolved outcomes |
| Later snapshots | Materialized state for efficient loading |
| Reports | Player-facing representations of authorized information |

Recover a missing stage snapshot from earlier verified state and subsequent events.
A missing event log represents lost history even when a later snapshot survives.
Restoring an earlier stage for investigation should preserve the original history.

## 10. Turn 0 deserves its own treatment

Turn 0 covers setup and configuration.
Generation stays outside the engine under either option.

### Option A: Initial snapshot

The generator supplies the initial world and default survey orders.
The engine runs the [normal allocator](0004-allocations.md#11-turn-0-initializes-the-first-cycle) before the first ordinary turn.
The store saves that state as the authoritative starting point, including ID counters and the initial random checkpoint.
Record initial player-visible facts in the turn 0 log even though state recovery starts from the snapshot.

### Option B: Initialization events

The generator could instead produce events such as `GameConfigured`, `PlayerCreated`, `StelliumCreated`, `StarCreated`, `PlanetCreated`, `ColonyEstablished` and `InitialInventoryAssigned`.
Applying those events creates the initial state and makes each generation step auditable.

Start with option A to avoid creating a large vocabulary of events merely to reconstruct a Cluster generated as a complete unit.
Revisit initialization events if we need detailed auditing of generated worlds.

**Reconstruction rule**: The state at any completed stage is the initial turn 0 snapshot plus all committed state-changing events and stage checkpoints through that stage.

## 11. The costs of event sourcing

### Event schema evolution

Changing the meaning of an event can break replay for games already in progress.
Distinguish changes to game rules, event representations and snapshot representations.
A new rule should affect subsequent resolution without silently changing the meaning of a previously recorded outcome.
We may need to support old event formats long after we can rebuild obsolete snapshots.

### Event granularity

An event for every arithmetic operation would create enormous logs.
An event containing an entire replacement colony would provide little explanatory value.

| Prefer | Avoid |
|---|---|
| `InventoryTransferred` | `IntegerDecremented` |
| `ProductionAdvanced` | `FactoryFieldUpdated` |
| `MaterialsReserved` | `MapEntryChanged` |
| `ShipMoved` | `ShipReplaced` |
| `ControlGranted` | `PlanetUpdated` |

An event should explain what happened and contain enough information to apply the result without rerunning the decision.

### Additional implementation work

Each state-changing operation needs resolution and application logic.
We also need serialization, replay tests and compatibility checks.
That costs more than directly modifying a Go struct and saving it, but gives the game master a permanent explanation of how that state came to be.

### Storage volume

Saving 22 complete snapshots per turn may eventually consume more space than the event logs themselves.
Start with snapshots at every phase as requested.
Measure actual game sizes before introducing compression, incremental snapshots or other storage optimizations.

## 12. How to validate the design

Build a small prototype covering three representative mechanics before implementing the entire engine.

| Prototype | What it tests |
|---|---|
| Phase 7 transfers | Inventory accounting, typed object identity, event application and conservation |
| Phase 21 manufacturing | Fractional quantities, persistent WIP, commitments and delayed effects |
| Phase 11 followed by phase 13 | Historical observations and reports that differ from final state |

These exercise different architectural problems without requiring us to settle the entire ruleset.
Use isolated fixtures derived from settled rules.
The handwritten sample report is unsuitable as a golden integration test.

The central acceptance test is recovery followed by continued play:

1. Load an initial state.
2. Resolve a stage.
3. Save the resulting state and events.
4. Discard the resulting in-memory state.
5. Reload the initial state.
6. Apply only the recorded events, including the completion checkpoint.
7. Compare the reconstructed state with the saved result, including allocation counters and generator state.
8. Process the next stage from both versions and compare the resulting events and states.

Also verify that repeated execution with identical inputs produces identical events, deleted object IDs are never reused and player reports contain only permitted information.
Regenerate initial and ordinary reports with access to event logs alone.
Verify that inserting an unrelated random draw leaves the same contest's roll unchanged.
Exercise a random choice followed by another draw after recovery.
Check that missing logs are detected and interrupted writes leave the previous stage usable.
Measure storage and replay costs alongside correctness.

## Recommendation

Use one JSON store per game, an authoritative turn 0 snapshot, append-only event logs partitioned by turn and stage, and a complete snapshot after every stage.
Keep the engine in memory with separate resolution and application operations, deterministic randomness and report inputs that preserve historical observations.
Keep generators, storage, recovery and execution orchestration outside the engine.

The store should be event-sourced and the engine should produce and apply events while resolving the game against an ordinary in-memory model.
Adopt this design only if the prototype demonstrates faithful recovery and useful explanations at an acceptable cost.
If replayable events prove too costly, use authoritative stage snapshots and retain all events needed for reporting and diagnostics, giving up reconstruction from events.
