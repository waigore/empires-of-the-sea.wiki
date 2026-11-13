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

A court reads **one money goal and one war footing a turn** before its planners
run, and the goal comes first (DR-20261113-19). `AiIncome` reads the purse against the
reserve the court must hold — the muster it is saving for while under
`army.regiment_target`, else `economy.min_treasury` — and publishes **earn** below it,
**spend** at or above it. On `earn` the income planners lead (voyages, sales, extraction
works, prizes) and the deferrable spenders stand down: research funds nothing, the market
bids only surplus above the reserve, no civilian is hired and no new war is declared;
defence is untouched, and a court on `earn` may open a Passage voyage even on a war
footing. The goal is a priority, never a legality gate.

The war footing is read next (DR-20261113-15). A court reads **one war footing a turn**
before its planners run
(`AiPhasePlanner`), highest first: **`fronts`** — at war with
`phase.overstretch_fronts` (registry key, min 1, max 6, default **2**) or more
Great Powers; **`war`** — at war with one Great Power; **`peace`** — no Great
Power war, the published behaviour, every domain runs. A war on a Minor Nation
or a Tribe is colonial business and leaves the court at peace. A caller with no
diplomacy state reads **unknown** and plays the published rules unchanged. The
footing is a pure function of the relations, so a replay never drifts.

Two dispatch slots are live, each a planner's own choice rather than a legality
gate (and the money goal reopens the voyage for a court that cannot pay its way). A
court on a **war footing** opens **no new colonisation voyage** — no
muster, board or dock step for a new expedition — while an expedition **already
afloat** keeps sailing, crossing and landing, so a footing never strands a
voyage. An **overstretched** court **takes any white peace** it is offered
between rivals instead of refusing it (the shared peace rules sign it); a court
at one front keeps its published stance, and no footing ever *offers* peace. The
footing and the readings behind it (`great_power_wars`, `overstretch_fronts`)
ride the diplomacy turn trace, and the [full-AI observer](ai-architecture)
prints `at war` / `overstretched` / `at peace` per crown. The soft priority
weight vector, the treasury-recovery reweighting, domain gating beyond the
voyage and victory-aware pressure stay seed. See
[DR-20261113-15](dr-20261113-15).

## Related

- [Phase planner dispatch](phase-planner-dispatch)
- [AI architecture](ai-architecture)
- [Diplomacy planner](diplomacy-planner)
- [Economy planner](economy-planner)
- [Military armies (game)](military-armies)
