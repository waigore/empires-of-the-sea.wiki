# AI Parameter Registry

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

AI behavior knobs (weights, thresholds, bonuses) should be **data**, not only hardcoded constants—so profiles and future tuning (e.g. search/GA) can vary them without rewriting planners.

Players experience this as different AI “feels” when a profile is selected at setup; the registry is the contract behind that.

## Architecture / implementation

**Registry:** machine-readable catalog of parameter keys with category, type, bounds, and defaults. Categories cover personality thresholds, planner weights, diplomacy scoring, civilian/economy heuristics, etc.

**Profile JSON:** named profile → map of parameter key → value (validated against bounds). Missing keys inherit defaults.

**Seed profiles:** a small blessed set (e.g. normal / aggressive / economic) for tools and new-game AI slot overrides ([game setup](game-setup)).

Lookup at runtime: profile override → registry default. Invalid keys/values rejected at load.

## Posture (current product)

| Key | Category | Bounds | Default | Reads |
|-----|----------|--------|---------|-------|
| `phase.recover_treasury` | phase | 0–50 000 | 1 000 | a court at peace under this purse is **recovering** (`AiPhasePlanner`) |

The posture group lives in its own module (`AiParameterPhase`) so the registry
stays under the architecture size cap. See
[phase planner architecture](phase-planner-architecture) § Playable slice and
[DR-20261113-15](dr-20261113-15).

## Related

- [AI profile overrides](ai-profile-overrides)
- [AI personalities](ai-personalities)
- [Game setup](game-setup)
