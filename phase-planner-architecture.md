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
run, and the goal comes first (DR-20261113-19, narrowed by DR-20261113-22). `AiIncome`
reads the purse against the reserve the court must hold — at war, the muster it is saving
for while under `army.regiment_target`; at peace, `economy.min_treasury` alone — and
publishes **earn** below it, **spend** at or above it. On `earn` the income planners lead
(voyages, sales, extraction works, prizes), research funds only the surplus and the market
bids only the surplus; defence is untouched, and a court on `earn` may open a Passage
voyage even on a war footing, never detaching an army already fighting on its own soil and
always keeping one regiment at the seat. Hires and new wars are not deferred by the goal
(DR-20261113-22). The goal is a priority, never a legality gate.

The war footing is read next (DR-20261113-15). A court reads **one war footing a turn**
before its planners run
(`AiPhasePlanner`), highest first: **`fronts`** — at war with
`phase.overstretch_fronts` (registry key, min 1, max 6, default **2**) or more
Great Powers; **`war`** — at war with one Great Power; **`peace`** — no Great
Power war, the published behaviour, every domain runs. A war on a Minor Nation
or a Tribe is colonial business and leaves the court at peace. A caller with no
diplomacy state reads **unknown** and plays the published rules unchanged. The
footing is a pure function of the relations, so a replay never drifts.

The footing publishes its dispatch as one table — `AiPhasePlanner.opens(phase,
slot)` — with six named slots and a documented default (a slot no footing names
stays open, and an unknown footing closes nothing). Each live slot is a planner's
own choice rather than a legality gate (and the money goal reopens the voyage for
a court that cannot pay its way). A court on a **war footing** opens **no new
colonisation voyage** — no muster, board or dock step for a new expedition —
while an expedition **already afloat** keeps sailing, crossing and landing, so a
footing never strands a voyage. The same footing opens **no new Tribe envoy
chain**: a Tribe with no overture yet is not wanted (`at war: no new chain`), the
study that would open its next link is no door the court owes, and the ledger
prints the closed aim with that reason instead of dropping the row — while a
a chain the court has already opened keeps its next step, because the stake it has
paid for is not stranded either (DR-20261116-11). A closed chain is no licence to
clear it: the war gate asks whether the court has a **claim** on that Tribe, read
at `AiTribeColony.CLAIM_POSTURE`, so a footing never frees the court to declare on
the Tribe whose colony it means to buy. The same war footing opens **no new
expansion crew**: a court at war hires no Explorer and no Merchant — the two
crews that serve the voyage and the chain the footing has already shut — and the
hire order answers `at war: no new crew`, while the Builders, Engineers and
Spies the front itself needs keep hiring and a crew already hired keeps its work
(DR-20261116-15). The same war footing opens **no speculative market top-up**
(`trade.market`): the court bids only the rows this turn's commitments already
claim — the ration, the muster's, the hull's, the works' and the production's —
and food, which is never a speculative buy, so the coin and the holds go to the
front while its **sales** stay open as the income the front is paid from
(`at war: no top-up`, DR-20261117-01). An **overstretched** court
**takes any white peace** it is offered between rivals instead of refusing it
(the shared peace rules sign it) — **except on the border front it keeps**
([DR-20261119-16](dr-20261119-16)): a war on a crown whose land touches its own
is not a front it is overstretched by, because the field army storms a province
next door every turn, so that pair's offer is answered by the court's own peace
stance instead of signed (`AiPhasePlanner.takes_peace`) and the buy-out
doctrine of [issue #975](https://github.com/waigore/empires-of-the-sea/issues/975)
stands down on it — both legs, the footing and the purse under the muster price.
The border is `AiBorderFronts.marches_on`, the same adjacency the land planner
stages a field army on. Every front the court cannot reach is still settled, and
its desire leg still offers the peace itself once a border war is no longer
worth waging. On the same footing it **opens no war it
cannot win**: against a Great Power it does not outmatch the declare slot closes,
the candidate reads `overstretched: no third front`, and the court's one order
goes to the next aim — a crown it *does* outmatch stays a cheap province next
door (DR-20261114-11). The same overstretched court opens **no new commerce
station** (`navy.missions`): a squadron with no fight to pick sails home instead
of working a hostile coast (`overstretched: no new raid`), while a station
already posted keeps its post and a court at one front raids as published
(DR-20261117-01). A war on a Minor Nation or a Tribe is colonial business
and stays open, a court at one front keeps its published stance, and no footing
ever *offers* peace. The footing and the readings behind it (`great_power_wars`,
`overstretch_fronts`) ride the diplomacy turn trace beside `holds` — the slots
the footing left shut — and the [full-AI observer](ai-architecture) prints
`at war` / `overstretched` / `at peace` per crown.

**Treasury recovery reweights the rank (DR-20261116-09).** The money goal is a
second per-mille vector over the same domains (`AiPosture.goal_mille`), read
beside the footing: a court on **`earn`** leads with the domains that raise coin
(`economy`, `expansion` — `posture.earn_income`, 1200) and lets the studies and
crews it can defer fall behind them (`research`, `civilian` —
`posture.earn_defer`, 800), while the army, the fleet and the court keep their
weights and no domain is zeroed. The two readings multiply, so a court at war
that cannot pay reads the footing's damped voyage *times* the goal's income lead
— still dearer than never sailing, which is the published rule that a court on
`earn` may open a Passage voyage even on a war footing (DR-20261113-22). The
rest of the domain dispatch stays seed. See
[DR-20261113-15](dr-20261113-15), [DR-20261114-11](dr-20261114-11),
[DR-20261116-09](dr-20261116-09).

**Victory pressure (DR-20261114-04).** The third reading of the same family: a
court within `victory.pressure_start` per-mille of the bar it must clear arms up
for the finish — its muster target rises by `victory.pressure_regiments` — and
weights its military, naval and expansion aims `victory.pressure_boost`
per-mille higher in the ledger, and carries `victory.pressure_war` into its war
aim against a court holding the Old World land the bar counts
([DR-20261115-04](dr-20261115-04)). The stage (`far` / `near` / `at_bar`), the
holdings and the extra regiments ride the turn trace and the observer card. See
[ai-architecture](ai-architecture) § Victory pressure.

## Related

- [Phase planner dispatch](phase-planner-dispatch)
- [AI architecture](ai-architecture)
- [Diplomacy planner](diplomacy-planner)
- [Economy planner](economy-planner)
- [Military armies (game)](military-armies)
