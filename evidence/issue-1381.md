# Evidence — issue #1381

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1381
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1398 · https://github.com/waigore/empires-of-the-sea/pull/1404
- Merged: PR #1398 (`8eea1422`) and PR #1404 (`2d5e9762`) into `main`
- Platform(s) exercised: headless drives (`tools/ai_vs_ai.gd`, 200 turns, Standard, seed 1500), desktop, and the ai-bench evaluator (subject vs origin/main baselines vs randoms)

## Expected

From the issue:

1. A Great Power without the bar banks toward a chest that pays a wall-crossing host, then takes an Old World walled province in a 200-turn ai-vs-ai run.
2. The fort ladder (`FortRules`) is unchanged; all change is on the AI surface.

## Proof

### The bank itself (acceptance 1, first half)

Before the fix, every court's money goal reserved `army.min_treasury` (200) plus the cheapest line's own price — about 2,200 ducats, one regiment. After the fix, the reserve prices the storm host the court's thinnest wall reads:

- **Peace courts** (the wall prices money through the map layer's own read, `MapPlayArmyMusterAi.storm_chest`): 200 + 12 × 2,000 = **24,200 ducats** — the host a Wood wall wants (12 regiments at the cheapest line).
- **War courts** (the read rides the shared config, net of the standing host): 200 + 7 × 2,000 = **14,200 ducats**.

Measured reserve rows on the 200-turn full-AI drive (seed 1500):

```text
before the fix (turn 2 → 201):   Portugal 2200 … 2200  (one regiment, all run)
after the fix  (turn 2 → 201):   Portugal 24200 … 24200 (the storm host, all run)
                                 Spain    2200→14200    (war court, net host)
                                 France   2200→14200    (war court, net host)
```

Full 200-turn final standing after both fixes (seed 1500, `--ai=full --historical`):

```text
Portugal           wars:0 reserve: 24200 treasury: 24340 old:8
France             wars:6 reserve: 14200 treasury:  5874 old:7
Sweden             wars:0 reserve: 24200 treasury: 24263 old:7
Spain              wars:5 reserve: 14200 treasury:  2785 old:7
United Provinces   wars:0 reserve: 24200 treasury: 24291 old:7
England            wars:5 reserve: 14200 treasury:  2461 old:6
```

Every court now carries a chest sized to the wall-crossing host — the purse can no longer be the reason a war never starts.

### The bench

`reports/ai-bench/latest.json` (signed, bound to the merged AI surface):

```text
ai-bench-gate: OK score=1072.24 >= baseline=1012.81
ai-bench-gate: funded_pct 75.52 (floor 49.00)
```

`test_ai_rules` (the #1381 contracts):

```text
test_the_war_chest_banks_the_storm_host            passed
test_the_storm_bank_at_peace_asks_the_line_first   passed
test_the_storm_bank_prices_the_purse_not_the_target passed
test_a_court_with_no_wall_reading_banks_no_storm   passed
test_the_wall_reading_keeps_the_thinnest_wall_across_regions passed
```

### Acceptance 1, second half — the province transfer

Zero Old-World province transfers still occur in the 200-turn full-AI runs, because **no Great Power declares a Great-Power war** all campaign: the wars fought are on Minor Nations and Tribes, and the courts that bank the storm chest hold zero wars (Portugal, Sweden, United Provinces). The declaration lever — war desire and its gates (`AiDiplomacyDesire`, `AiDiplomacyGates.war_block`, `outmatches`) — is a separate surface this issue's bank work does not touch, and the sibling issue #1384 owns the banking-court economy surface around it. The bank is the prerequisite this issue names; the war-desire lever that spends it is left open as the next defect. Recorded honestly here rather than flipping the acceptance line on a missing war.

### Acceptance 2 — the ladder is unchanged

The diff across both PRs touches no `scripts/rules/` file: `FortRules.storm_ceiling`, `storm_threshold`, the wall ladder and `STORM_STEP` are byte-identical to main. All change sits on `scripts/ai/` and `scripts/map/map_play_*_ai.gd` (AI surface only).

## Notes

- The wall never moves and the peace-time muster target stays published — the retune is purely on the money goal: the chest the court holds grows to the host, the target the muster arms for does not.
- The wall prices money alone at peace: the chest stands only while the purse can already fund the line it would raise today (issue #603's reach test), so a poorer court keeps its cash floor instead of a bank that would freeze its economy — #1384's retuned stand-down lands after this and keeps that shape.
- Second-region defect found and fixed during verification: the muster pass notes its read per region, so a colony army in the wall-less New World overwrote the Old World read and the at-war chest fell back to 2,200 (that was the PR #1404 half).
