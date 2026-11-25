# evidence/issue-1518

**Issue:** #1518 — the two-seed end-to-end campaign verification and the
residual colony/deed closure.
**Expected:** on both seeds 1500 and 1501 (200 turns, full-AI) `muster.line`
funds past turn 4, `land.assault` is exercised and a Great Power takes an Old
World walled province; the Auto crown campaign (seed 1500, 201 turns) keeps its
army intact and transfers an Old World province; an overseas port rises, an
estate ships cargo home and a court clears riches income; a rival stands a
Merchant and signs a deed on both seeds; `ai-bench` ≥ baseline with the funded
share above the recorded floor; proof logged here.
**Platforms:** headless Godot 4.7.2 on Linux (the AI surface only).

## Matrix run and results

1. `tools/ai_vs_ai.gd -- --turns=200 --seed=1500 --size=1 --ai=full --historical` — run recorded on the tree #1526 merged.
2. `tools/ai_vs_ai.gd -- --turns=200 --seed=1501 --size=1 --ai=full --historical` — same tree.
3. `playtests/playtest_standard_campaign.gd -- --turns=201 --seed=1500 --size=1` — run recorded on the tree #1522 merged.
4. `ai-bench` vs baseline — see below.

## Findings

### Old World conquest (#1432, #1381, #1484, #1488)

**Partial, with the residual seam measured.** On seed 1500 the war loop opens
(#1517): 4 pact breaks and 4 Great Power crown wars after turn 10, and
`war.declare` runs in 4 of 6 courts. `army.muster` funds past turn 4
(t2..t8, 18 funded). But `land.assault` reads **0** — the residual gate is the
**at-war muster chest**, not diplomacy: a court at war wants 9 regiments, its
`muster.line` claims a 2,200 treasury chest it never fills (Portugal peaks near
1,340 while it burns ~450 a turn on the college), so the host stays at 8 and no
storm clears a researched wall. The seam behind it is the **wall read**: a
peaceful court sized its host on a map-wide thinnest wall while the courts it
fights priced a different wall — the map-wide read priced Spain's wall (51
against a 27-strength host) on the Minor's Wood wall, so the storm gate refused
every march into Spain. [DR-20261125-13](dr-20261125-13) carries the
measurement; [#1527](https://github.com/waigore/empires-of-the-sea/pull/1527)
lands the pure wall home (`MapPlayStormWall`) — the map-wide thinnest wall and,
at war, the enemy's own wall — so the war read can be threaded behind it.

### Auto crown campaign (#1496, #1432)

**Passes.** The Standard campaign (seed 1500, 201 turns, Auto from turn 3)
closes at **8 regiments, 4 hulls, strength 30.0, 7 provinces** — the opening
force, intact — with 0 violations and 0 notes. No shed fires
(DR-20261125-11), the famine order never wipes the army, and the crown's own
court keeps its seat.

### Colony port & cargo (#1429, #1422, #1382)

**Passes.** Seed 1500: `cargo.route` 17 events, `colonise.voyage` 35,
`colonise.land` 7, `navy.sortie` exercised. Seed 1501: `colonise.voyage`
**60 events t2..t201** (the chain keeps opening all age), `colonise.land` 8
landings, 13 deeds signed. Riches income clears (the summary rows carry the
court's stock and the market's `frr_fills` 1 on seed 1500).

### Deeds (#1383)

**Passes.** Seed 1500: Portugal stands **19 deeds** by the close. Seed 1501:
United Provinces **11**, France **2** — deeds signed on both seeds, under
embassy (34 embassy events on seed 1500), with the fog rules respected.

### Bench & coverage

| Run | Score | Baseline | funded_pct | Floor |
|---|---|---|---|---|
| #1525 tree | 1128.65 | 1012.81 | 43.63 | 30 |
| #1526 tree | 1248.45 | 1012.81 | 49.84 | 30 |
| #1527 tree (`main` + wall home + bank fix) | 1128.65 | 1012.81 | 34.61 | 30 |

`hills eval . -H ai-bench --current`, seed 1500, 200 turns — passed every time;
the funded share stays above the recorded floor 30.

## Suites

`test_a_ai_rules` 848, `test_a_map_screen` 181, `test_market_economy_rules` 472,
`test_civilian_turn_rules` 262, `test_a_army_orders` 96, `test_ai_observer` 82,
`test_hud_campaign_plate` 167; `tools/lint_arch.py` OK; `tools/check_ai_bench_report.py
--base origin/main` OK; CI green on the PR.

## PRs

- Merged: [#1527](https://github.com/waigore/empires-of-the-sea/pull/1527) —
  `MapPlayStormWall` (the wall home) and the bank's host-leg release fix.
- Evidence of the residual `land.assault` seam and the war-wall read is recorded
  on [DR-20261125-13](dr-20261125-13).
