# Phase Planner Dispatch

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Dispatch is the **routing table** from phase-plan slots to concrete planner invocations: what runs, with which arguments, and what is suppressed this turn.

## Architecture / implementation

**Dispatch matrix:** each phase-plan slot maps to zero or more planner calls (economy allocate, civilian work, diplomacy score, naval mission, conquest move, …).

**Argument pairing:** planners receive only the context slices they need (player id, budgets, weight vector, colonial targets, seed).

**Suppression matrix:** slots can force empty/default outcomes for domains (e.g. no speculative builds while lock-recovering). Default outcome constants keep merges total. The footing publishes its dispatch as one table — `AiPhasePlanner.opens(phase, slot)` — so every slot names its outcome and an unnamed slot stays open (DR-20261114-11). Six slots are live: the **voyage** closes on a war footing (DR-20261113-15), the **declare-war** slot closes on the overstretched footing against a Great Power the court does not outmatch — the same court that takes any white peace it is offered (DR-20261114-11) — the **Tribe chain** (`expansion.tribe_chain`) closes on a war footing too: a court at war opens no **new** envoy chain, while a chain it has already opened keeps its next step (DR-20261116-11), the **expansion crews** (`expansion.crews`) close on the same war footing: a court at war hires no new Explorer or Merchant — the two crews that serve the voyage and the chain the footing has already shut (`at war: no new crew`) — while Builders, Engineers and Spies, the front's own staff, keep hiring and a crew already hired keeps its work (DR-20261116-15), the **market** (`trade.market`) closes on the same war footing: a court at war opens no **speculative top-up** and bids only the rows this turn's commitments already claim — the ration, the muster's, the hull's, the works' and the production's — plus food, which is never a speculative buy (`at war: no top-up`), while its **sales** stay open because that is the income the front is paid from (DR-20261117-01), and the **naval mission** (`navy.missions`) closes on the **overstretched** footing: a court fighting two Great Powers opens no new commerce station and keeps its hulls on its own water (`overstretched: no new raid`), while a station already posted keeps its post and a court at one front raids as published (DR-20261117-01). `AiPhasePlanner.closed_slots(phase)` prints the slots a footing holds shut, and the diplomacy turn trace carries them as `holds`. The live money goal suppresses the deferrable domains by name — research funding and market bids — while its income planners and the court's defence stay on (DR-20261113-19/22), and it **reweights the rank** beside the footing: a court on `earn` leads with the domains that raise coin and lets the studies and crews it can defer fall behind them, never the army, the fleet or the court (DR-20261116-09).

**Adapters:** thin helpers translate planner results into order lists and trace records.

Acceptance mindset: every slot either invokes a known planner with documented args or emits a documented default—no implicit fall-through.

## Related

- [Phase planner architecture](phase-planner-architecture)
- [AI architecture](ai-architecture)
