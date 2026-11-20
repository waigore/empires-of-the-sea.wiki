# Evidence — issue #1136

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1136
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1152 (squashed into main as bdc7e164)
- Platform(s) exercised: Linux, headless full-AI observer
  (`tools/ai_vs_ai.gd --turns=200 --seed=1500 --size=1 --ai=full`)

## Expected

An AI crown that falls is removed and stops planning (wiki:
capital-and-connectivity § Great Power fall; `CampaignDefeat`: "An AI fall
removes that crown and the campaign continues"), and the next run's coverage
counts exclude dead-court rows.

## Before

England's last province was stormed at t143 and nothing removed the crown: it
still issued production orders on 49 of its 59 dead turns, and its ledger still
claimed a muster it could not raise.

```text
England still carries orders on 49 of its 59 dead turns: production ×49,
treaty ×3, trade ×3 — e.g. `England sets 1 production runs.` at t199, t200, t201
At t201 its ledger still prints muster.line … blocked (muster out of reach 40
turns) with 0 provinces and 0 regiments.
```

The dead rows landed in the coverage scan, so a fallen crown could make a rule
read as exercised:

```text
economy.production 640 and economy.work 930 include dead-court orders
```

## Proof

The shared gate (`MapPlayCourt.planning_factions`) skips a crown that holds no
Old or New World province through `holds_land()`, which mirrors the observer's
own `alive` row — the gate and the standing cannot disagree. `AiCoverage` drops
a dead court's rows (a row with no `alive` reading keeps counting, so older
exports read unchanged).

Tests:

- `test_ai_observer.gd::test_the_court_gate_drops_a_crown_that_holds_no_land` —
  the gate drops a landless crown and reads the same `alive` row.
- `test_ai_rules.gd::test_a_dead_courts_rows_never_count_toward_coverage` — a
  dead crown's rows leave the checklist; a missing `alive` reading keeps them.

All 52 observer, 759 ai-rules and 23 auto-mode cases pass; arch-lint green.
This was the first fix of container #1145 — the landing order's "clean the
coverage counts" step.

## Notes

- Container: #1145.
- review-issue-agent owns the flip to `resolved` (done: labels now
  `bug, resolved`).
