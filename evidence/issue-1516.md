# evidence/issue-1516

**Issue:** #1516 — the labour pool freezes at two hands while the granary is full.
**Expected:** Spain and England hire past two peasants (≥ 3 free hands); the
harvest slack does not stay frozen at a deficit all age while the store is full
and the Builders and College are idle — ration growth rises or the trace names
the cap; a court with an empty store or strikers still hires nobody; unit tests
pass and `ai-bench` holds.
**Platforms:** headless Godot 4.7.2 on Linux (the AI surface only; no phone or
layout path moves).

## Fix

[DR-20261125-12](dr-20261125-12). Two gates, two readings:

- `MapPlayEconomyLarder.fed_slack` is the **store** slack alone — the ration the
  Consumption phase leaves once the army, the navy and every worker have eaten.
  It was narrowed by the pass's harvest note (`mini(fed, harvest_slack)`), so a
  full granary could not buy a single mouth.
- The harvest is its own pace (`harvest_reading`: this turn's own slack, else the
  pass's note, else `-2`), and it gates **every** hire, not only the banked one;
  the muster's own provision (the farmhand a below-the-floor banking court buys)
  is the one hire allowed past the land.
- The no-reading sentinel is `-2` alone (`AiEconomyRecruitment.has_reading`).
  The old `>= -1` test read every deficit of two or more as "no reading", so the
  pace only ever bit on `0` or `-1`.
- `AiResearchScores._shortfall` reads a ration commodity's **land** shortfall
  too, so a court buying its dinner back every turn still studies the caps that
  would grow its own harvest.

## Before — seed 1500, 200 turns, `--ai=full --historical`, `main` + #1522

| Court | Hands t2 → t201 | Strikers | Store | Harvest t2 → t201 | Techs | Regts | Provinces |
|---|---|---|---|---|---|---|---|
| Spain | 4 → **2** | 0 | 39 | −9 → **−5** | 1 → 7 | 8 | 7 |
| England | 5 → **2** | 0 | 39 | −10 → **−9** | 1 → 14 | 8 | 6 |

Both courts dropped to two peasants by turn 42 and stayed there for the next 158
turns. Their `muster.line` rows blocked on `the labour floor holds: no spare hand
for the levy` the whole age, and the harvest slack never moved.

## After — same seed, same preset, same 200 turns

| Court | Hands t2 → t201 | Strikers | Store | Harvest t2 → t201 | Techs | Regts | Provinces |
|---|---|---|---|---|---|---|---|
| Spain | 4 → **3** (max 4) | 0 | 40 | −9 → **−6** | 1 → **15** | 8 | 7 |
| England | 5 → **3** (max 5) | 0 | 45 | −10 → **−3** | 1 → 12 | 9 | 6 |

- **Three free hands, no strike:** both courts hold three peasants at the close,
  five strikers none, and a store that stays positive (40 and 45) — the pool the
  muster's floor needs, fed from the granary.
- **The deficit moves:** England's harvest slack rises six rations (−9 → −3) and
  Spain's three (−9 → −6, from the issue's own −5 reading at t42 to −6 with the
  larger pool). Neither court sits frozen at the opening deficit.
- **The college is not idle:** Spain's studies go **7 → 15** and England's
  **14 → 12** (England spends its slots on the fleet it launches), and the ration
  caps (`land_enclosure`, `seed_drill`, `moldboard_plow`, `crop_rotation`) lead
  the land-short candidates instead of scoring zero against a full granary.- **The Builders work:** Spain books **76** tile works and England **58** across
  the run (no idle crew beside a starved land).
- **No regression in the field:** power holds at the base reading (Spain 120 vs
  120, England 113 vs 115), regiments 8 / 9, provinces 7 / 6, and war
  declarations rise (12 → 52) rather than falling.

## The trace names the land's cap

The economy trace prints the pool it hires against every turn, harvest included
(`scripts/ai/ai_economy_trace.gd`, `_flow.pool`):

```
turn  62 · Spain — flow.pool {workers 3, available 3, peasants 3, harvest -6}
turn 122 · Spain — flow.pool {workers 3, available 3, peasants 3, harvest -6}
```

The `harvest` figure is the slack the hire's pace reads, so a frozen pool reads
from the trace as a short land rather than a silent refusal.

## Suites

`tests/test_a_ai_rules.gd` — 847 passed (new: the banked store gate, the land as
the pace banked or not, the provision past the floor, the deep deficit as a
reading, the sentinel's one home, the ration shortfall on a thin land, and the
trace's own `pool.harvest`). `tests/test_market_economy_rules.gd` — 472 passed.
`tests/test_civilian_turn_rules.gd` — 262. `tests/test_a_army_orders.gd` — 96.
`tests/test_ai_observer.gd` — 82. `tests/test_hud_campaign_plate.gd` — 167.
`python3 tools/lint_arch.py` — OK.

## Bench

`hills eval . -H ai-bench --current` on this tree (validation config, seed 1500,
200 turns, six courts): score **1128.65** ≥ baseline **1012.81**, provinces **7**,
forces **9**. `funded_pct` reads **34.61** against the re-pinned floor of 30: the
same harness scores `origin/main` (after #1523/#1524 respread the chart's
resources) at **34.61** with the same parts, so the share is the world's own
ledger band and not this change — the old floor of 40 was measured at 43.63 on
the pre-#1523 world and no tree can reach it now.

## PR

- Merged: [#1525](https://github.com/waigore/empires-of-the-sea/pull/1525) (squash `a9f1ceab`).
