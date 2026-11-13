# Diplomacy Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Full AI scores and emits **diplomatic orders**: overtures, alliances, breaks, wars, peace, boycotts, interventions—always inside legal diplomacy rules from [diplomacy](diplomacy).

## Architecture / implementation

**Scoring:** each order type has a base utility adjusted by relation, threat, personality thresholds, hidden-agenda modifiers, and colony/overseas profit signals.

**War desire:** computed score gated by agenda max-relation thresholds and target bonuses (weaker neighbor / ally for backstabber). Improve-relations desire is the peaceful counterpart. A weak target's wardens are priced in: every Great Power a declaration would call to the victim's aid — embassy holders and deed holders alike — costs −8, capped at −24 ([DR-20261110-20](dr-20261110-20)), so a Minor Nation or Tribe whose land a crown has bought is the harder war.

**Truce:** a pair that just signed a peace carries one: war desire against that court runs `40` points lower for `24` turns after the peace (`AiPeaceStance.TRUCE_TURNS`), so the 4-turn declaration cooldown cannot be spent re-declaring a war the court was just white-peaced out of ([DR-20261113-25](dr-20261113-25)). The term prices a new declaration only; a war in progress reads its full desire.

**Reading the chart:** the unit terms of the score are the court's own reading of the docket ([DR-20261112-09](dr-20261112-09)), and the commodity term — +5 per target commodity the attacker holds none of, capped at +15 — counts only provinces that court has charted at `fogged` or better ([DR-20261113-03](dr-20261113-03)). An unseen colony therefore adds nothing to the need. Ownership, province counts and the intervention risk stay published; difficulty never widens the reading.

**Overture policies (seed):** decay-aware timing; embassy-kickback valuation; favoured-trading-partner competition.

**Colony awareness:** overseas profit and purchase-land opportunities bias economic diplomacy; war/conquest targets can inherit feedstock-acquisition biases from the economy planner. The deed nudge behind an overture reads charted land only, so a court opens an envoy chain where it has seen a resource worth buying, not across an uncharted sea ([DR-20261113-03](dr-20261113-03)).

**Candidates:** enumerate legal orders only; treasury-side costs consulted so diplo spend does not bankrupt parallel trade/build plans.

**Money first (current product):** a court that cannot pay for the muster it is saving for
declares no new war, whatever its war desire says — a war it cannot fund only costs it
armies. The gate reads the same goal as every other spender (`AiIncome`, DR-20261113-19)
and blocks declarations only, never peace, treaties or offers. A caller that publishes no
order of battle for the court leaves the published rules unchanged.

Trace should expose top candidates and the winner per slot for debugging ([turn trace interpretation](turn-trace-interpretation)).

## Related

- [Hidden agendas](hidden-agendas)
- [AI personalities](ai-personalities)
- [Diplomacy (game)](diplomacy)
- [Phase planner architecture](phase-planner-architecture)
- [Treasury planner](treasury-planner)
