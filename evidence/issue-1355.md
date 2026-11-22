# Evidence — issue #1355

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1355
- PR: https://github.com/waigore/empires-of-the-sea/pull/1364 (merged as `6ff2989f`)
- Platform(s) exercised: headless unit suites (`gd-tools test`), the ai-bench
  gate (a fresh signed report bound to the merged AI surface), `arch-lint`,
  `docs-lint`, wiki ai-architecture § Land reinforcement aligned.

## Expected

From the issue: a court at war with **one free peasant** raises a levy —
`army.min_peasants` (1) names the free hands the levy draws from, the fields
keep the rest. The old gate subtracted the levy's own hand before comparing, so
the real floor was `min_peasants + 1` free hands — two — and courts sat blocked
on ~98% of their war turns.

## Root cause

`labour_floor_ok` read `available_peasants() - WORKER_COST >= min_peasants`.
The pool's `available_peasants()` already nets the hands a build reserved, so
the subtraction double-counted the levy's hand.

## Proof

### One free hand raises the levy (acceptance)

New unit case in `tests/test_ai_rules.gd`:

- `test_the_levy_draws_the_floors_own_hand` — one free peasant passes
  `labour_floor_ok`; an empty pool holds it; a war-time court with one free
  hand musters `arquebusiers`; the reservation (`muster_hands`) and the war
  chest (`muster_floor`) read the same floor.

The thin-pool planner cases were updated to the floor's own meaning: a pool of
one draws the levy; an empty pool is where `the labour floor holds`.

### The reservation keeps a head above the floor

`muster_hands` still answers `min_peasants + 1`: the extra head is the
reservation's own point — a levy that drew the pool to its head cannot strand
the next muster with an empty pool. The published last-peasant throttle holds
while the pool stands at the reservation (`test_ai_economy_keeps_the_musters_own_hand`).

### Wiki aligned (the alternative clause, closed out)

[ai-architecture](https://github.com/waigore/empires-of-the-sea/wiki/ai-architecture)
§ Land reinforcement now publishes the retuned floor: `army.min_peasants` (1)
free hands for the levy to draw, the reservation one head above it, and the
worker-recruit ladder's pool read beside it — the registry, the code and the
page say the same thing.

### Suites and the bench gate

Impacted suites green on the branch: `test_ai_rules` (803), `test_ai_observer`,
`test_battle_rules`, `test_generated_world_rules`; `arch-lint`, `docs-lint`
clean. The `ai-bench-report` gate (the AI surface changed) is answered by a
fresh signed report `reports/ai-bench/latest.json` bound to the merged tree's
own AI surface — score 1210.28 ≥ baseline 1012.81, `funded_pct` 62.66 ≥ floor
49.0, provinces 10, forces 10 — carried by the PR after merging main.
