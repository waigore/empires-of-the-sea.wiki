# Evidence — issue #602

- Issue: https://github.com/waigore/empires-of-the-sea/issues/602
- PRs: https://github.com/waigore/empires-of-the-sea/pull/687 (merged, squash
  `5f555d9`)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 headless —
  `tools/ai_vs_ai.gd --ai=full` (seed 1500 / Standard) and `gd-tools` suites.
  No UI surface changed, so desktop and mobile share the same headless AI.

## Expected

A court whose Explorer is ashore in the New World with no crown land in the
region must either sail a new colonist or **record why it cannot**, in a
comparable AI-vs-AI run.

## Reproduction

Seed 1500 / Standard, `tools/ai_vs_ai.gd --ai=full`, 40 resolved turns, the same
tree twice — `main` @ `d5a5c53` (changes stashed) and this branch — reading the
`colonise.new_world` row out of each turn's objective ledger:

| Court | turns | `main` | fix |
|---|---|---|---|
| Spain | t6–t18 | `u50 funded`, then `u50 deferred (expedition.hull (hull 0/1))` | `u50 blocked (the Explorer is ashore with no crown land)` |
| England | t5–t11 | `u50 deferred (expedition.hull (hull 0/1))` | `u50 blocked (the Explorer is ashore with no crown land)` |
| France | t5 | 11 aims ranked, 4 of them the expedition | 4 fewer ranked aims, the parent blocked |

Both runs log the same landings — "Spain's Explorer lands at Acoma." (t6),
"England's Explorer lands at Cumaná." (t5) — and the aim disappears in both
once the court holds a New World province of its own (`colony_target` false).

```text
main @ d5a5c53 — Spain, t6-t10
colonise.new_world u50 funded
colonise.new_world u50 deferred (expedition.hull (hull 0/1))

fix/602-stranded-explorer — Spain, t6-t18
colonise.new_world u50 blocked (the Explorer is ashore with no crown land)
colonise.new_world u50 blocked (the Explorer is ashore with no crown land)
```

No court's `actions`, holds or purse differ between the two runs: the change is
the ledger row and the trace line, not an order.

## Why this is the whole answer the rules allow

- Found a province ashore? A Builder needs crown land; an Explorer founds
  nothing (`CivilianVoyage.ANY_COAST`, wiki civilian-units § Overseas
  deployment).
- Board again and sail home? Boarding needs a squadron in port, and
  `NavalMovement` docks only at an **owned** coastal province — the crown has
  none in that region, so the Explorer cannot be recovered either (issue #602's
  own "or recover the stranded Explorer" arm is closed by the published rules,
  and no rule was changed here).
- A Merchant ashore keeps #497's reading: the deeds it buys are what founds the
  colony, so that voyage still counts as progress and stays funded.

## Proof — the ledger and the source

The parent is blocked at emission with its reason, claims no hull and no
colonist, and the allocate pass leaves it blocked:

`tests/test_ai_planner_rules.gd`:
`test_a_stranded_explorer_blocks_the_expedition`,
`test_the_adapter_reads_a_stranded_explorer`,
`test_the_adapter_reads_the_merchant_ashore_as_progress`.

```text
gd-tools test tests/test_ai_planner_rules.gd tests/test_ai_campaign_rules.gd \
             tests/test_ai_rules.gd tests/test_ai_observer.gd
Total 597 · Passed 597 · Failed 0 · Duration 51.06s
```

## ai-bench

`hills eval . -H ai-bench` (seed 1500 / Standard / 200 turns, signed
`reports/ai-bench/latest.json`, tree `2758870c`): score **2209.91**, provinces
20, forces 9, `funded_pct` 69.44 (floor 60) against the committed baseline
**1852.78** / 17 provinces / `funded_pct` 69.87. `tools/check_ai_bench_report.py`
reports `OK` and `hills verify` passes. The bench movement is the subject's hull
no longer held by a voyage it cannot sail; it is not a climb claim.

## Notes

- Wiki: [ai-architecture](ai-architecture) § Colonisation voyages now states the
  stranded case beside "one colonist of each kind is abroad at a time".
- No rules gate, price, order path or save key moves; `docs/ai.md` is unchanged.
