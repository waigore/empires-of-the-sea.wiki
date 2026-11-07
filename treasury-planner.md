# Treasury Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

The treasury planner turns economic posture into **world-market trade orders** and cash discipline: what to bid/offer, how much, and when to enter **lock-recovery** or speculative modes so the AI stays solvent and fed.

## Architecture / implementation

**Core loop:**

1. Build surplus / need maps from stockpiles + production forecasts.
2. Emit bids/offers under cargo and **treasury budget** caps (non-bid commitments reserve cash first).
3. Apply personality/agenda trade-goal biases and optional **treasury-acquisition** goal bias when broke.

**Modes (seed):**

- **Affluent speculative bidding** — idle cash may chase selected commodities under gates/caps.
- **Lock-recovery** — when market locks threaten food/inputs: align priority tiers, rotate designated buyers, release safe food surplus, bootstrap regiment build-input bids, reserve feedstock on offers, supply cast-iron/improvement inputs carefully.
- **Partial-fill forecasting** — prior fill rates adjust urgency; avoid double-counting carry-over.
- **Boycott / relation-aware bidding** — suppress or prefer counterparties per diplomacy state.

All paths are deterministic and must respect conservation bounds on emergency liquidity. Deep per-commodity CT issue matrices are omitted here; preserve the mode list when re-expanding detail.

## Related

- [Economy planner](economy-planner)
- [World market (game)](world-market)
- [Diplomacy planner](diplomacy-planner)
- [Phase planner architecture](phase-planner-architecture)
