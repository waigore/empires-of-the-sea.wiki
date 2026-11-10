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

**Overture policies (seed):** decay-aware timing; embassy-kickback valuation; favoured-trading-partner competition.

**Colony awareness:** overseas profit and purchase-land opportunities bias economic diplomacy; war/conquest targets can inherit feedstock-acquisition biases from the economy planner.

**Candidates:** enumerate legal orders only; treasury-side costs consulted so diplo spend does not bankrupt parallel trade/build plans.

Trace should expose top candidates and the winner per slot for debugging ([turn trace interpretation](turn-trace-interpretation)).

## Related

- [Hidden agendas](hidden-agendas)
- [AI personalities](ai-personalities)
- [Diplomacy (game)](diplomacy)
- [Phase planner architecture](phase-planner-architecture)
- [Treasury planner](treasury-planner)
