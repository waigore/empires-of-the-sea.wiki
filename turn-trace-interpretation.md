# Turn Trace Interpretation

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Turn traces explain **why** an AI did something on turn N: which goal fired, which phases/domains ran, what agenda/personality applied, and which orders survived merging. Used for debugging and design validation—not shown to players as raw JSON.

## Architecture / implementation

**Map trace fields → decisions:**

| Area | Read from trace |
|------|-----------------|
| Goal selection | Chosen goal id/scores, personality/agenda bias |
| Phase gating | Phase plan slots, soft weights, suppressions |
| Domain activation | Which planners ran, top candidate scores |
| Hidden agendas | Active agenda id (debug/observer only), modifier applications |
| Final orders | Emitted orders after legality/budget filters |

Interpret failures by checking: illegal candidates discarded, budget clamps, suppression matrix, or seed/profile mismatch.

Observer/full-AI exports should be mergeable per turn for offline analysis. Prefer one turn’s merged trace as the unit of explanation.

**Observer export.** The full-AI observer merges the diplomacy, land, naval,
invasion, colonisation and economy traces once per resolved turn into one
record per crown, alongside the snapshot fields that explain the standing
(provinces and victory progress, power, forces, ledger, wars). A colonisation
voyage step counts as a `voyage` order and its landing as a `colony` landing,
so an expedition is visible in the trace even when no army is aboard. The
headless tool writes one JSON line per turn plus a final standing, so a run
replays offline turn by turn ([DR-20261109-21](dr-20261109-21)).

## Related

- [AI architecture](ai-architecture)
- [Phase planner dispatch](phase-planner-dispatch)
- [AI profile overrides](ai-profile-overrides)
- [Hidden agendas](hidden-agendas)
