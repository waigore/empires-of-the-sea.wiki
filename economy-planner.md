# Economy Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

AI economy decisions cover **worker allocation** (what to produce), **cargo capacity** preference, **recruitment/build** pressure for military inputs, and **feedstock extraction** priorities so armies and industry do not starve.

## Architecture / implementation

**Worker allocation:** score recipes by personality/economy weights, shortages, regiment build-input needs, and growth-stage biases ([growth stage planner](growth-stage-planner)). Allocate workers greedily under labour constraints; shared “industry counsel” core can align human UI suggestions with AI scoring.

**Cargo:** prefer more transport when overseas extraction or trade goals outpace hull capacity.

**H8-style military input pipeline (seed concept):**

1. Prioritize production of regiment build inputs.
2. Prioritize extraction/improvement of feedstock tiles that supply those inputs.
3. When domestic supply cannot close the gap, signal acquisition targets (EXPAND / diplomacy / conquest biases) rather than cheating resources.

**Reservations:** co-availability rules avoid spending the same feedstock twice across build, work, and trade planners. Integration order with [treasury planner](treasury-planner) and civilian planners is fixed so budgets compose.

Edge cases: zero workers, locked world-market, missing tech gates—all must yield deterministic no-ops or legal fallbacks.

## Related

- [Growth stage planner](growth-stage-planner)
- [Treasury planner](treasury-planner)
- [Civilian work planner](civilian-work-planner)
- [Stockpiles and production (game)](stockpiles-and-production)
- [Workers and population (game)](workers-and-population)
