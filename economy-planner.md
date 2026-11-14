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

**Reservations:** co-availability rules avoid spending the same feedstock twice across build, work, and trade planners. The trade planner reserves, in one pass, this turn's production inputs, the court's rations and the whole input row of the regiment the court is next raising — a shortfall in that row is bid for before any other build input — so a court never sells the cloth its muster needs ([growth-stage planner](growth-stage-planner) § Playable slice, [DR-20261113-08](dr-20261113-08)). It also reserves the whole input row of the **hull** the court means to lay — the cheapest warship its techs open, while it is at war with no fighting hull or fewer than the courts it fights — so a court never sells the timber and cloth its own yard will take ([ships-and-naval](ships-and-naval) § Ship build economy, [DR-20261114-06](dr-20261114-06), [DR-20261114-09](dr-20261114-09)). It also reserves every material the crews' **planned works** will spend: the civilian pass is planned before the sale is staged and the sale keeps those rows back, so a court never sells the timber its own Builder is about to raise an estate with ([DR-20261113-14](dr-20261113-14)). Integration order with [treasury planner](treasury-planner) and civilian planners is fixed so budgets compose.

Edge cases: zero workers, locked world-market, missing tech gates—all must yield deterministic no-ops or legal fallbacks.

### Playable slice

Each Great Power holds a `PlayerEconomy` ledger and runs the four phases every
turn on the shared market. `AiEconomyPlanner` scores available recipes by
`max(economy.reserve_target − stock[output], 0) × economy.recipe_weight` (build
inputs add one weight), allocates whole runs in rank order **one run at a time,
cycling while labour and inputs last**, and trains the highest affordable worker
tier up to `economy.worker_target`;
it keeps one peasant in the fields and `economy.min_treasury` (500) in the
purse while a training it could repeat next turn still waits
([DR-20261111-06](dr-20261111-06));
see [DR-20261109-14](dr-20261109-14) and, for the score arithmetic and
tie-breaks, [DR-20261109-19](dr-20261109-19). The research planner fills rival
slots each turn ([DR-20261109-20](dr-20261109-20)); the market planner sells
above the reserve and bids short build inputs
([DR-20261109-22](dr-20261109-22)), keeping back the rows the crews' planned
works will spend ([DR-20261113-14](dr-20261113-14)). Cargo transport is now planned
too: `AiCargoPlanner` sizes the need as tonnage shipped plus tonnage left ashore
plus a trade allowance (`cargo.trade_holds`), walks idle merchant squadrons one
legal move toward the seat (docking when its harbour borders their zone), and
lays down at most one merchant hull when the projected berths still fall
`cargo.min_launch_shortfall` short, keeping `cargo.min_treasury` in the purse;
`MapPlayCargoAi` applies it through `NavalMovement` and `FleetYard`
([DR-20261110-26](dr-20261110-26)).

**Why one run at a time.** A purely greedy pass let the highest-scoring input
take the court's whole labour. Cast iron is spent by every work each turn, so
its deficit never fell and it won every tie: a rival with 21 wool in store and
10 workers wove **no cloth at all**, and its muster starved with a full war
chest (issue #474). Cycling the ranked list gives every short build input its
turn — the cloth a regiment needs is woven beside the timber the works need.

**Why the plan reads the bench.** A run the workshop refuses is a run the plan
paid for and never got: the phase caps a slow row at the room its bench has left
([production-recipes](production-recipes) § Workshop queue), so the planner reads
`ProductionWorkshop.room` once per plan and draws it down as it assigns, and the
bench's filler court draws only from rows that can start. The plan is applied
after the phase resolves, so the room it reads is the one the phase will cap
with; the labour a phantom run ate goes to the rows that do run, and the market
stops keeping back iron and coal for a run that never begins
([DR-20261115-02](dr-20261115-02)).

## Related

- [Growth stage planner](growth-stage-planner)
- [Treasury planner](treasury-planner)
- [Civilian work planner](civilian-work-planner)
- [Stockpiles and production (game)](stockpiles-and-production)
- [Workers and population (game)](workers-and-population)
