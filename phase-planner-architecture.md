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

### Playable slice (Empires of the Sea)

A court reads **one posture a turn** before its planners run
(`AiPhasePlanner`), highest first: **`war`** — at war with another Great Power
(a war on a Minor Nation or a Tribe is colonial business and leaves the court
at peace); **`recover`** — at peace with its purse under
`phase.recover_treasury` (registry key, min 0, max 50 000, default **1 000**);
**`expand`** — at peace and solvent, the published behaviour. A caller that
supplies no ledger reads **unknown** and plays the published rules unchanged.
Posture is a pure function of the relations and the purse handed in, so a replay
never drifts.

Two dispatch slots are live, each a planner's own choice rather than a legality
gate. A **recovering** court emits **no new declaration** that turn — peace
offers, overtures, trade acts and the war it is already in are untouched, and the
blocked candidate says `the court is recovering`. A court on a **war footing**
opens **no new colonisation voyage** — no muster, board or dock step for a new
expedition — while an expedition **already afloat** keeps sailing, crossing and
landing, so a posture never strands a voyage. The posture and the readings behind
it (`great_power_wars`, `treasury`, `recover_treasury`) ride the diplomacy turn
trace, and the [full-AI observer](ai-architecture) prints `at war` /
`recovering` / `expanding` per crown. The soft priority weight vector, domain
gating beyond these two slots and victory-aware pressure stay seed. See
[DR-20261113-15](dr-20261113-15).

## Related

- [Phase planner dispatch](phase-planner-dispatch)
- [AI architecture](ai-architecture)
- [Diplomacy planner](diplomacy-planner)
- [Economy planner](economy-planner)
- [Military armies (game)](military-armies)
