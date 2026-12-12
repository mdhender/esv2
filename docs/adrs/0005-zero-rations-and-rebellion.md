# ADR 0005 | Zero rations and rebellion

Date: 2026-12-12

Status: Open (deferred until normal rebellion is implemented).

Ordering 0% rations provisionally sets the chance of rebellion to 100%, with the intent of allowing control to pass and available food to reach the population before starvation.
This record tracks how that trigger interacts with the normal rebellion process so [ADR 0003](0003-population-and-race.md) stays focused on settled population accounting.
The [rules reference](../holford-agent-reference.md#standard-of-living-and-population-changes) governs gameplay and keeps this question open until phase 16 rebellion is built.

## 1. Context

Players may submit ration orders from 0% through 250% inclusive in phase 15.
At 0% rations, no food is distributed (`R = 0`), which yields a 100% starvation fraction if nothing intervenes.
Provisionally, ordering 0% rations sets the chance of rebellion to 100%.
That chance is distinct from both the entity's rebel percentage and the chance that a rebellion succeeds.

## 2. Why this decision is deferred

Normal rebellion resolution in phase 16 still has open mechanics, including the zero-militia case, the takeover success calculation and rebel growth rates.
Deciding how a 0% ration order overrides or plugs into phase 16 before that process exists would risk designing an exception that does not fit the base rules.
Revisit this ADR once the normal rebellion process is implemented.

## 3. Open questions

**Open**: How should a 0% ration order interact with normal rebellion and food distribution?

- How does control pass when 0% rations triggers a rebellion, and does it happen immediately in phase 15 or during phase 16?
- How does the trigger interact with the militia threshold (`loyal soldiers <= 2 * militia`) and the normal takeover success calculation?
- If control changes before starvation applies, who sets the replacement ration and distributes available food?
- What happens if no food is in storage even after control changes?

## 4. Settled boundaries

- Each entity still stores one rebel percentage applied uniformly across every population group, as defined in [ADR 0003](0003-population-and-race.md#5-rebellion-is-a-percentage-not-a-separate-roster).
- Ordering 0% rations does not set the population's rebel share to 100% or automatically guarantee a successful takeover.
- Whenever ordered rations or actual available rations are under 20% (less than 0.05 FOOD per population unit), the colony birth rate is capped at 0%, even if a rebellion occurs.
