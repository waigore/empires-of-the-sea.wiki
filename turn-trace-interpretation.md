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

**Objective ledger rows.** Every ranked aim prints its claim, shortfall and
state — `funded`, `deferred` with the shortfall it waits on, or `blocked` with
its reason. The deferred-aim escalation adds the stall reading
([DR-20261114-14](dr-20261114-14)): a stall past the escalation bar re-routes
the war chest (the record's `reserve` falls back to the cash floor), and a
stall past the blocked bar turns the row itself into a named reason —
`muster out of reach N turns`, `purse under half the cash floor`,
`saving for its reserve`, `the court presses its war` / `the court sues for
peace`, `no idle hull N turns`. A re-routed war chest shows in the same record
as the reserve falling back to the cash floor.

**Money-flow rows (issue #995's probe).** Each court's merged record carries a
`flow` row: the riches the phase auto-sold, the college's gold with **each
slot's preset** (a burn names its own slot), the worker hires, the staged
market book, the pre-market treasury delta the plan projected, the money goal
and reserve the economy pass itself planned with, and the **labour pool the
levy reads** — workers, peasants, spare hands and the harvest slack. The
observer rows alone cannot say why a chest never closes; the flow row can: a
war chest that cannot exist for want of levy hands reads it in one turn
([DR-20261119-01](dr-20261119-01)).

## Related

- [AI architecture](ai-architecture)
- [Phase planner dispatch](phase-planner-dispatch)
- [AI profile overrides](ai-profile-overrides)
- [Hidden agendas](hidden-agendas)
