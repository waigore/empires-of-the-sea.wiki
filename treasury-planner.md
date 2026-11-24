# Treasury Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

The treasury planner turns economic posture into **world-market trade orders** and cash discipline: what to bid/offer, how much, and when to enter **lock-recovery** or speculative modes so the AI stays solvent and fed.

## Priority (current product)

Cash is the court's first want after the victory itself while it fights: the victory
cannot be bought without an army, and the army cannot be bought without income
(DR-20261113-19, narrowed by DR-20261113-22). `AiIncome` reads the purse against the
reserve the court must hold — at war, the muster it is saving for while under
`army.regiment_target`, or the hull it means to lay when it has no fighting hull, or fewer
than the courts it fights ([DR-20261114-06](dr-20261114-06)) — and the hull's chest is
held only once the court can already fill it, so a yard price it is still short of waits
behind the army it can raise ([DR-20261114-11](dr-20261114-11)); at peace,
`economy.min_treasury` alone — and every deferrable
spend keeps that reserve back: the auction bids only the surplus above it, and research
keeps one standing study at Low above half its cash floor when the reserve cannot pay the
cheapest preset ([DR-20261113-24](dr-20261113-24)). **The deed's envoy rung leads from
that cash floor** ([DR-20261124-10](dr-20261124-09), issue #1383): the embassy it lands
opens ground that clears to the treasury, so a banked court walks it while the colony
chain's rungs keep waiting for the host.
The income planners lead instead: Passage voyages, market sales of stock above the reserve, extraction
works, and prizes. A court at or above its reserve reads **spend** and trades as published.
Hiring and new wars are not deferred by the goal: a peaceful court that cannot hire its
merchants and builders loses the deeds and works that pay it, and the proxy measured that
freeze at 882 against 3,135 (DR-20261113-22).

The goal also **reweights the rank** the court funds its aims by (DR-20261116-09): on
`earn` the domains that raise coin — extraction works, sales, the Passage voyage — lead
(`posture.earn_income`, 1200) and the studies and crews it can defer fall behind them
(`posture.earn_defer`, 800), while the army, the fleet and the court keep their weights. A
scaled aim is never dropped: the posture floor still applies, and every order the court does
issue passes the same rules.

## Architecture / implementation

**Core loop:**

1. Build surplus / need maps from stockpiles + production forecasts.
2. Emit bids/offers under cargo and **treasury budget** caps (non-bid commitments reserve cash first).
3. Apply personality/agenda trade-goal biases and optional **treasury-acquisition** goal bias when broke.

**Modes (seed):**

- **Affluent speculative bidding** — idle cash may chase selected commodities under gates/caps.
- **Lock-recovery** — when market locks threaten food/inputs: align priority tiers, rotate designated buyers, release safe food surplus, bootstrap regiment build-input bids, reserve feedstock on offers, supply cast-iron/improvement inputs carefully.
- **Famine order** — the escalation lock-recovery has no answer for, when the whole purse cannot buy the ration: a court that has struck past a thin turn sheds the mouths its harvest cannot carry (an empty hull, then the thinnest colours), so the pool is fed and works again ([DR-20261124-09](dr-20261124-09); [military-armies](military-armies) § Dismissing regiments).
- **Partial-fill forecasting** — prior fill rates adjust urgency; avoid double-counting carry-over.
- **Boycott / relation-aware bidding** — suppress or prefer counterparties per diplomacy state.

All paths are deterministic and must respect conservation bounds on emergency liquidity. Deep per-commodity CT issue matrices are omitted here; preserve the mode list when re-expanding detail.

## Related

- [Economy planner](economy-planner)
- [World market (game)](world-market)
- [Diplomacy planner](diplomacy-planner)
- [Phase planner architecture](phase-planner-architecture)
