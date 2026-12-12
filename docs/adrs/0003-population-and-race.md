# ADR 0003 | Population and race

Date: 2026-12-12

Status: Accepted.

Each entity counts every person once in its census.
Race and base class describe who is present, allocation pools describe who is busy, and one rebel percentage describes the entire population.
The [rules reference](../holford-agent-reference.md#7-population-pay-and-rebellion) governs gameplay.

## 1. The census belongs to the entity

Ships (`SHP`), Open-Air Surface Colonies (`OSC`), Enclosed Surface Colonies (`ESC`) and Enclosed Orbital Colonies (`EOC`) use the same population accounting.
Native means of the owning player's race, regardless of birthplace.
The four native classes are `UEM`, `USK`, `PRO` and `SLD`.
Keep a separate `UEM` balance for each other race present.

**Example**: An `OSC` owned by a player of Race 1 has the following census.

| Race | UEM | USK | PRO | SLD | Total |
|---|---:|---:|---:|---:|---:|
| 1 | 1500 | 1500 | 1000 | 0 | 4000 |
| 14 | 1000 | 0 | 0 | 0 | 1000 |
| Total | 2500 | 1500 | 1000 | 0 | 5000 |

The colony has 5000 population units, representing 500,000 people.
An order specifying `UEM` or `UEM-0` addresses the same 1500 native units, not 2500.
Both forms resolve to Race 1 in this example.
`UEM-14` addresses the other 1000.

## 2. Foreign populations retain race but lose occupational class

Combat and capture are the only ways a player acquires another race's population.
Absorb each foreign population unit as `UEM` of its original race, regardless of its former class.
For example, a player of Race 1 capturing 1500 `PRO-14` gains 1500 `UEM-14` and no professionals.
Captured soldiers immediately become UEM of their original race, even for a same-race capture.
For example, captured `SLD-14` become `UEM-14` and never enter the captor's available SLD pool.
Do not carry over foreign cadre assignments or add their members a second time.

Births can grow an existing foreign population and transfers can relocate it within the player's holdings.
Neither permits recruiting a new foreign population by ordinary transfer from another player.
An explicit race suffix identifies a population, not permission to acquire it.

## 3. Allocation pools separate census from availability

Only the owning player's race supplies cadre members and instructors.
Mixed-race cadres and foreign-only cadres are both excluded.
The engine therefore needs no race selection or tie breaker when forming a cadre.

| Code | Meaning | Effect on availability |
|---|---|---|
| `CNW` | Construction workers | Reserve 1 native PRO and 1 native USK per unit. |
| `SPY` | Spies | Reserve 1 native PRO and 1 native SLD per unit. |
| `TRN` | Trainees | Reserve 1 native USK per trainee and 1 native PRO per 100 trainees. |
| `RBL` | Rebels | Derive a share of every group without reserving workers. |

At [phase 2](0004-allocations.md#5-rebuild-from-actual-resources), rebuild each pool from the surviving census and subtract allocations as they are made.
Phase 19 updates the census without changing allocations used for production and carried through the next turn's combat.
An allocation deficit is not negative availability and does not cancel a standing commitment.
Allocating a person does not create a second person or remove the first from the census.
Releasing an allocation restores availability without increasing the census.

## 4. Training occupies both students and instructors

In the example colony, draft 500 `TRN` with no other allocations.

| Native class | Census | Task | Allocated | Available |
|---|---:|---|---:|---:|
| USK | 1500 | Be trained | 500 | 1000 |
| PRO | 1000 | Train others | 5 | 995 |

All 505 participants are unavailable for other work during the turn.
They still count toward food, space and the existing base population.
The colony still contains 5000 units.

If 400 `CNW` are then assigned, 600 USK and 595 PRO remain available.
Counting instructors only when training completes would let those same professionals take another job.
Graduation, unlike allocation, changes class: 5% of 500 trainees moves 25 native USK to PRO without changing race or total population.

## 5. Rebellion is a percentage, not a separate roster

Keep one rebel percentage for the entity.
Apply it uniformly to every group, including allocated people.
Do not choose particular individuals, reserve a rebel labor pool or store separate rebel balances by race, class or assignment.

Ordering 0% rations provisionally gives a 100% chance of rebellion.
That chance is distinct from both the population's rebel share and the chance that the rebellion succeeds.
How the intended transfer of control and food distribution interact with the normal rebellion rules is deferred to [ADR 0005](0005-zero-rations-and-rebellion.md) until normal rebellion is implemented.

At 15% rebellion in the example colony:

| Class | Census | Derived rebel share |
|---|---:|---:|
| UEM, all races | 2500 | 375 |
| USK | 1500 | 225 |
| PRO | 1000 | 150 |
| Total | 5000 | 750 |

The 75 rebels implied among 500 trainees are already in the USK share.
They do not reduce the 1000 USK available after the training allocation.
An effect stated as a change in rebel units changes the entity percentage using the current population as the denominator.

## 6. Transfers preserve the source's rebel share

Every population transfer carries loyal and rebel shares in the source proportion, regardless of the class or race moved.
Moving an assigned cadre moves each constituent once.
The share travels with the people and is not a separately selectable cargo.

**Example**: Move 200 units from an entity at 15% rebellion to one with 800 units at 5%.
The transfer carries the equivalent of 30 rebels and 170 loyal units.
The destination previously had the equivalent of 40 rebels.
It now has 70 out of 1000, or 7%.
The source remains at 15% while it has people left.

Use unrounded quantities when weighting the two populations, even if the implied rebel share is fractional.
An empty destination takes the incoming percentage.

## 7. Births, deaths and promotion preserve race

Colony births enter `UEM` of the parent's race, including foreign races.
If a colony's ordered rations or actual available rations are under 20% (less than 0.05 FOOD per population unit), cap the colony birth rate at 0%, overriding the normal minimum, even if a rebellion occurs.
Otherwise, divide the colony's unrounded S.O.L. by four to get quarterly percentage points, bounded below by 0.25% and above by 2.5%.
Apply that rate separately to each race's population.
Ships always have a 0% birth rate.

**Example**: At S.O.L. 4, the quarterly rate is 1%, so the example colony gains 40 native UEM and 10 UEM-14.
At S.O.L. 0.4881 the minimum rate applies, giving 10 native UEM and 2.5 UEM-14.
Separately, if everyone in the original census is unallocated, 50 deaths remove 15 native UEM, 10 UEM-14, 15 USK and 10 PRO.
These examples do not establish the order of demographic events.

### Deaths and injuries exhaust one tier at a time

The loss rule determines how many people are affected.
Their allocations determine where those losses fall.
Use unallocated people first, then people performing ordinary tasks, then cadre members.
Within each tier, divide the losses proportionally among its groups, preserving fractional amounts.
Only the shortfall passes to the next tier.
If a tier is empty, pass the entire remainder onward.
Count people, not assignment records, and do not count rebels separately.

**Example**: Start each row with 100 unallocated units, 60 on tasks and 40 in cadres.
The task pool consists of 45 USK and 15 PRO, and the cadre pool consists of 20 CNW containing 20 USK and 20 PRO.

| Deaths or injuries | Unallocated | Task USK | Task PRO | Cadre USK | Cadre PRO |
|---:|---:|---:|---:|---:|---:|
| 100 | 100 | 0 | 0 | 0 | 0 |
| 120 | 100 | 15 | 5 | 0 | 0 |
| 160 | 100 | 45 | 15 | 0 | 0 |
| 170 | 100 | 45 | 15 | 5 | 5 |

At 120 losses the task pool absorbs only the remaining 20 in its 3:1 ratio.
At 170 losses the final 10 come from the cadre pool, leaving the people for 15 complete CNW.
This does not disband the other five commitments or rewrite phase 19 allocations.
Deaths reduce the census, while wounded people who become UEM remain in the census under their original race.

### Promotion uses the entire census as the denominator

Only native UEM can become USK.
Compare **native UEM** with 30% of **all population**, including foreign UEM.
When the comparison strictly exceeds the threshold, promote 2% of native UEM only.

| Native UEM | Other native units | Foreign UEM | Total | Native UEM share | Promoted |
|---:|---:|---:|---:|---:|---:|
| 1500 | 2500 | 0 | 4000 | 37.5% | 30 |
| 1500 | 2500 | 1000 | 5000 | 30% | 0 |
| 1500 | 2500 | 2000 | 6000 | 25% | 0 |

In the middle row, all UEM together account for 50% of the population.
Using that figure would incorrectly trigger promotion at the exact boundary.
Foreign UEM never become USK.

## 8. Pay and standard of living use different scopes

Pay orders accept USK, PRO and SLD at any nonnegative rate, including zero, with no cap.
Round the ordered rate up to a multiple of ⅛ CNGD before multiplying by the population.
Pay rates do not vary by race.
All UEM are unpaid and only natives can occupy paid classes.
Allocation creates no extra wage payment.

Calculate one standard of living (S.O.L.) per entity using actual CNGD paid divided by actual FOOD consumed across all races.
Foreign UEM consume food even though they receive no wages.
Keep the existing ship pay exceptions and report N/A when consumption is zero.

**Example**: Before allocations, at full rations and default pay the example colony consumes 1250 FOOD and pays 562.5 CNGD.
Its S.O.L. is 0.45.
Excluding foreign consumption would incorrectly yield 0.5625.

## 9. Accounting invariants

- Each population unit has exactly one race and one base class.
- Every foreign unit is UEM and contributes to the population total exactly once.
- Newly rebuilt allocations fit the surviving native pools and never assign the same people twice.
- A later census deficit can persist until the next phase 2 without changing the allocation used for production.
- Creating or releasing an allocation changes availability without changing the census.
- Rebellion changes neither the census nor labor availability.
- Ordinary transfers conserve population by race and class and preserve the combined implied rebel quantity.
- Graduation and promotion conserve population and race while changing class.
- Population-wide deaths and births count the census, never the census plus its allocations.

## 10. Decisions and remaining boundaries

| Question | Ruling |
|---|---|
| Mixed-race cadres? | Only members of the player's race can be assigned. |
| Which pool supplies a cadre? | The available native pool. |
| Can assigned people be rebels? | The same percentage applies to every group. |
| How is training counted? | Allocate students and instructors against their existing classes. |
| How are births, deaths and injuries distributed? | Births enter each race's UEM; deaths and injuries are proportional within each successive allocation tier. |
| Who travels in a transfer? | Both loyal and rebel shares in the source proportion. |
| Can pay vary by race? | No, all foreign population is unpaid UEM. |
| Who shares S.O.L.? | All races in one entity. |
| When is the colony birth rate 0%? | Whenever ordered rations or actual available rations are under 20%, even if a rebellion occurs. |

Phase 19 applies births, ordinary deaths, native UEM promotion to USK, trainee graduation from USK to PRO and annual soldier retirement to PRO.
Trainees and soldiers drafted in phase 14 of that turn qualify for graduation and retirement respectively.
Phase 1 applies combat deaths.
