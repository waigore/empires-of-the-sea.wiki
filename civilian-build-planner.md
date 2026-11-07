# Civilian Build Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Decides how Full AI **recruits and replaces civilians** (Explorer, Builder, Engineer, Spy, Merchant, Rail Builder) under tech gates and economy pressure—so the map gets explored, improved, and spied on in character.

## Architecture / implementation

**Flow:** suggestion layer enumerates legal build candidates → score by personality, shortages (explorers for fog, builders for feedstock, spies for rivalry), and growth stage → spend from a **shared paper budget** with other build domains.

**Tech prioritization:** civilian unlocks can be queued when planners mark capability gaps.

**Enablement:** live economy wiring flags prevent building civilians the treasury/labour model cannot support.

GA-tunable weights exist for relative civilian-type preference; defaults follow explorer/trader/fortifier archetypes.

Deferred seed items (do not block core): exotic civilian mixes, fine-grained per-tile previews.

## Related

- [Civilian work planner](civilian-work-planner)
- [Civilian units (game)](civilian-units)
- [Economy planner](economy-planner)
- [AI personalities](ai-personalities)
