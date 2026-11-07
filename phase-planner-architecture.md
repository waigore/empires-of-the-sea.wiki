# Phase Planner Architecture

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Full AI does not dump every domain every time. A **phase plan** chooses which domains run and with what **soft priority weights**, matching the empire’s growth/war/colonial situation. That keeps behavior coherent and bounded per turn.

## Architecture / implementation

**Contracts:** orchestrator asks each planner module for candidates/orders under a phase context (goals, weights, budgets, shared ledgers).

**Dispatch:** phase outcome slots enable/suppress domains (economy, diplomacy, conquest, naval, civilians, …). Soft weights bias scoring (e.g. colonial pressure floors on declare-war / army-move / cargo builds).

**Data flow:** shared read models (stockpiles, threats, colonial targets) → planners → merged orders with suppression rules so domains do not thrash (e.g. build vs work thresholds).

**Notable policies (seed summaries):**

- Colonial/EXPAND pressure wiring into diplomacy conquest and naval transport bootstrap.
- Decay-aware and favoured-trading-partner / embassy-kickback overture valuation (details also in [diplomacy planner](diplomacy-planner)).
- Conquest-prep **auto-split** of Home Army so a field army can march while Home Army stay rules remain intact.
- Resource-need and treasury-recovery overrides that temporarily reweight phases.

Determinism: phase inputs are pure functions of state + seeds; same plan ⇒ same planner outputs.

## Related

- [Phase planner dispatch](phase-planner-dispatch)
- [AI architecture](ai-architecture)
- [Diplomacy planner](diplomacy-planner)
- [Economy planner](economy-planner)
- [Military armies (game)](military-armies)
