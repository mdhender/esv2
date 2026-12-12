# ADR 0004 | Resource allocations

Status: Accepted.

An allocation cycle runs from phase 2 of one turn through phase 1 of the next.
Existing cadres receive labor first in alphabetical order, while new drafts and disbands execute in file order later in the turn.
The [rules reference](../holford-agent-reference.md#allocation-cycle) governs execution.
Preserve the census, standing totals by cadre type and actual staffing separately across turns.

## 1. Allocation has its own numbered phase

Phase 2 runs between combat and establishment.
It takes no player orders and has its own stage snapshot.

| Phase | Effect on allocations |
|---|---|
| 1 | Apply combat losses before rebuilding. |
| 2 | Expire temporary work, release allocations and staff existing cadres before other activities. |
| 3–8 | Establish, disassemble, change production, transfer and assemble. |
| 9–13 | Handle markets, surveys, probes, espionage and movement. |
| 14 | Process new drafts and disbands in orders-file order. |
| 15–18 | Process pay, rations, rebellion and administration. |
| 19 | Apply births and deaths to the census without rebuilding allocations. |
| 20 | Resolve mining and farming. |
| 21 | Resolve manufacturing and work in progress. |
| 22 | Compile news and carry the current allocations forward. |

## 2. Allocation cycles cross turn boundaries

```text
Turn 7    phase 1       apply losses against survivors from turn 6
          phase 2       release and rebuild
          phases 3–18   apply later orders and resource changes
          phase 19      update the census without reallocating
          phases 20–21  run production with turn 7 allocations
          phase 22      preserve the allocations
Turn 8    phase 1       apply losses against survivors from turn 7
          phase 2       release and rebuild against surviving resources
```

Loading the turn 7 closing snapshot must not implicitly run the turn 8 allocator.
Rebuilding at load time would change the assignments used to distribute combat losses.

## 3. Census and allocations can temporarily disagree

Suppose all 10,000 PRO are assigned and the applicable mortality rate is 0.0625%.
The census loses 6.25 PRO, leaving 9993.75 PRO and allocations for 10,000.
The 6.25 deficit is a valid intermediate state.
It is not additional labor available for another order.

The next phase 2 starts from the actual census after phase 1.
Clearing an assignment for 10,000 PRO must never credit 10,000 people to that census.
If no other population changes occurred, at most 9993.75 PRO are available to allocate.

## 4. Requirements and actual allocations answer different questions

| Quantity | Meaning | Example |
|---|---|---|
| Census or inventory | What physically exists now? | 1200 native PRO |
| Effective commitment | What is still requested after permanent reductions? | 700 CNW and 900 SPY |
| Current allocation | What can operate this cycle? | 700 CNW and 500 SPY |

This example assumes sufficient USK and SLD and no competing claims on PRO.
A shortage affects current operation without reducing the standing request.
A disband changes the request itself.
The engine cannot recover the difference from the staffed count alone.

## 5. Rebuild from actual resources

At the beginning of phase 2, expire temporary assignments such as survey and transport work.
Release the previous cycle's labor and material allocations while preserving the commitments that requested them.
Recompute availability from the census and storage after losses and consumption.
Materials inside factory work in progress (WIP) are already outside storage.

Staff existing cadres first, then allocate the remaining resources to continuing activities.
Give each as much as its requirements and the remaining pools permit.
Record the allocation and shortfall separately.
The next cycle retries the entire effective requirement, including any unstaffed portion.

## 6. Existing cadres draw in alphabetical order

At each entity, rebuild `CNW` first, `SPY` second and `TRN` last, including the instructors needed for training.
`RBL` is a percentage, so it makes no claim on labor.
Draft age and order IDs have no effect on this pass.
One standing quantity per type suffices even when several drafts and disbands contributed to it.

Jane has 700 CNW, 900 SPY and 500 TRN outstanding, with sufficient USK and SLD.
The spies were established first, but the construction workers draw first in phase 2.

| Existing cadre | Full PRO requirement | PRO assigned with 1200 available | PRO assigned with 1605 available |
|---|---:|---:|---:|
| 700 CNW | 700 | 700 | 700 |
| 900 SPY | 900 | 500 | 900 |
| 500 TRN | 5 | 0 | 5 |

With 1200 PRO, the shortage does not cancel the remaining 400 SPY or the 500 TRN.
With 1605 PRO next cycle, all three requirements can be met.
Factory, farming and mining groups draw after existing cadres and retain their lower-group-ID-first priority.

### Fuel priority and factory shortages

The [production rules](../holford-agent-reference.md#6-production-research-and-technology) give farms and mines first claim on fuel, even ahead of an older factory group.
The [shortage example](../holford-agent-reference.md#shortage-fixture-from-the-appendix) shows how a single group advances half its work on half fuel.
The remainder stalls with its materials intact.
That example cannot tell us how multiple factory groups share a shortage.

Suppose two factory groups each need 100 FUEL and 120 FUEL remain after farms and mines.
Both have enough labor and materials.

| Possible interpretation | Older group | Newer group |
|---|---:|---:|
| Allocate by group ID until fuel runs out | 100 FUEL | 20 FUEL |
| Apply the same operating percentage across the colony | 60 FUEL | 60 FUEL |

**Open**: Which result should phase 2 record and phase 21 honor?
Does the same policy apply to labor and raw materials when groups need different inputs?
Neither example changes the allocation rules.

## 7. Factory WIP owns its materials

When phase 21 starts a lot, move its METS and NMTS out of storage into that factory group's WIP.
The lot owns the full inputs from the start, including during stalls and partial progress.
Phase 2 releases reservations against storage, never the contents of a lot.

| METS location | Before release | After release, before reassignment |
|---|---:|---:|
| Available in storage | 2000 | 5000 |
| Allocated in storage | 3000 | 0 |
| Held in factory WIP | 5000 | 5000 |
| Physical total | 10000 | 10000 |

Delivery replaces the lot's committed inputs with finished goods without charging storage again.
After damage, keep as much WIP as the surviving factory pipeline can carry.
Destroy excess units in ascending order of completion, along with their committed materials.
If all the illustrated WIP is destroyed, only the 5000 METS in storage remain.
No release, salvage or second subtraction from storage occurs.

**Example**: A group has 30 units at 25%, 40 at 50% and 20 at 75% completion.
If damage reduces capacity to 55 units, destroy all 30 units at 25% and five at 50%.
The group retains 35 units at 50% and all 20 at 75%.

## 8. Later orders change commitments

Players change standing cadre totals only through `draft` and `disband`.
Neither order requires construction work or incurs the 10% equipment loss.
Phase 14 executes new drafts and disbands in one pass in the order entered in the player's file.
Do not sort by type or move disbands ahead of drafts.
Each order sees the resources left by the preceding orders.

```text
colony 29, disband, 100, CNW.
colony 29, draft, 80, SPY.
colony 29, draft, 20, CNW.
```

Assume 100 staffed CNW, no free PRO and enough SLD.
The disband releases 100 PRO, the SPY draft takes 80 and the CNW draft takes the remaining 20.
The next phase 2 considers the 20 CNW before the 80 SPY.

Temporary assignments survive turn rollover but expire at the start of the next phase 2.
Their expiration does not cancel standing establishment orders or the unfinished work of surviving groups.

## 9. Loss priority and staffing priority are separate

The [population loss tiers](0003-population-and-race.md#deaths-and-injuries-exhaust-one-tier-at-a-time) determine which people are affected.
Cadre type determines which standing cadre requirements receive the surviving labor first.
Do not turn a proportional loss into a permanent disband.

Apply ordinary births and deaths in phase 19 without revising the allocations used for production.
Apply combat deaths in the following phase 1 against survivors, excluding anyone already lost in phase 19.
Reconcile the resulting resource pools in phase 2.

## 10. Snapshots must preserve the allocation cycle

The [authoritative event log](0001-event-sourcing-analysis.md) must distinguish a disband from an allocation shortfall.
Preserve standing cadre totals, production group IDs, actual allocations, temporary assignments, census, inventory and factory-owned WIP.
Retain enough information to apply later losses without counting earlier deaths twice.
Replay must restore the recorded allocations at the saved phase, even when they exceed the current census.

At the end of phase 2, verify that allocations fit the available resources, that no person is assigned twice and that storage and WIP account for each material unit once.
Test the phase 19 to phase 2 boundary by comparing a continuous run with one restored after phase 19 and again after phase 22.
Both runs should produce identical production, losses and rebuilt allocations.

## 11. Turn 0 initializes the first cycle

Setup creates default orders so each player can survey her home world and the Star System containing it.
Use the normal phase 2 allocator to initialize the allocations carried into turn 1.
The generator supplies setup data and default orders while the engine owns the allocation rules.
Preserve the resulting commitments and allocations in the initial snapshot.

## 12. Decisions and remaining boundaries

| Question | Decision |
|---|---|
| What sets priority? | Existing CNW, SPY and TRN in that order, then other work. |
| Does phase 2 release WIP? | No, its materials belong to the factory group. |
| What does factory damage destroy? | Only WIP beyond surviving capacity, least complete first, including its inputs. |
| Do existing cadres return? | Yes, rebuild outstanding commitments automatically. |
| What if resources fall short? | Operate at the supported amount and retry full effective capacity next cycle. |
| How are new drafts and disbands handled? | Together in file order during phase 14. |
| When does temporary work expire? | At the start of the next phase 2. |
| Where does allocation run? | In its own numbered phase after combat and before establishment. |
| How does the first turn get allocations? | Turn 0 runs the same allocator and creates default survey orders. |

**Open**: How do [colony-wide factory shortages](#fuel-priority-and-factory-shortages) interact with group allocations?
