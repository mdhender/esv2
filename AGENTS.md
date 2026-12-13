# ESV2: Empyrean Challenge command-line agent

- Commit directly to `main`.
  Do not create or use other branches.
- The project has no CI or GitHub Actions.
  Do not subscribe to CI events after pushing.
- Prefer one sentence per source line in Markdown documentation, following [the rules reference](docs/holford-agent-reference.md).
  Indent continuation lines under list items so diffs isolate individual sentence changes.

## Game rules

- Treat [Holford agent reference](docs/holford-agent-reference.md) as the source of truth.
  Match the code and tests to it.
  **Decision** entries override conflicting manual text and examples.
- If a rule needs clarification or a change, agree on the ruling and update the reference **before** changing code or tests.
  Leave **Open** questions unresolved until then.
- The manual's sample turn report was crafted by hand.
  It is not output from a historical game, and its figures are unreliable and internally inconsistent.
  Do not infer rules or values from it.
- Reserve turn 0 for setup and configuration.
  Check the reference for turn-specific rules before applying the normal phase sequence or adding exceptions.

## CLI and engine

- Document CLI behavior separately from the game rules.
  Keep generators and the mechanics of loading, running, saving, and restoring a game outside the engine.
- For each stage, the CLI loads the store, uses an input adapter to convert stored data to the engine model, calls the engine to process the stage, then uses an output adapter to convert the result back to the store format and saves it.
- Keep game rules and phase ordering in the engine.
  The engine must work without the CLI, JSON files, or knowledge of the directory layout.

## Storage and replay

- Use JSON files with one game per store.
  Keep snapshots in folders for every turn and stage.
  An example layout is `games/es01/t1/{orders,stages,reports}` with `stages/{phase-01,phase-02}`.
  The names are illustrative.
- Investigate event logs early, before fixing the store and engine interfaces.
  The preferred design stores an event log and has the engine consume event streams and emit event logs.
  Evaluate whether this fits stage processing and replay before adopting it.
- Assign game objects increasing integer IDs.
  Never reuse an ID within its sequence, even after deletion or reload.
  Object types may have separate sequences: ship 1 and planet 1 can coexist when the order or report identifies the type.
- Use `math/rand/v2` sources derived from the master seed and a stable decision path, as [ADR 0008](docs/adrs/0008-deterministic-randomness.md) specifies.
  Aim for identical results when replaying a stage with the same inputs and master seed.
  Keep processing order stable wherever it affects outcomes or random draws, especially when iterating over Go maps.
