# Evidence — issue #808

- Issue: https://github.com/waigore/empires-of-the-sea/issues/808
- PRs: https://github.com/waigore/empires-of-the-sea/pull/806 (merged — the
  commit this re-measurement finds carrying the motion's return)
- Platform(s) exercised: headless desktop (Linux x86_64, Godot 4.7.2). The
  simulator is deterministic cross-tree: the two bisect rows below reproduce
  the seventh pass's macOS arm64 numbers exactly.

## Status

Resolved on main — re-measured 2026-11-16, seed 1500 / Standard / 200 turns,
`tools/ai_vs_ai.gd --ai=full`, one run per tree (the seventh pass's harness):

| tree | result | province changes t50→t200 | stationary stretch |
|---|---|---|---|
| `f684868b` (#797, pre-#798) | **France, military victory t199** | 34 | t47→t158 (111 turns) |
| `bd513d7` (#805, the issue's main) | Campaign in progress | **0** | never moves |
| `9458954` (main, + #806) — 2 runs, identical | Campaign in progress | **24** | t58→t176 |
| `16fde6e` (current main, + #809–#818) | Campaign in progress | **24** | t58→t176 |

- The regression's signature — *the board never moves at all* (0 changes, no
  assault after t12) — is gone from main: Spain eats Portugal t46→t57
  (12→23), England 13→16, France 10→12, land.assault 69 rows t3→t200 on
  current main.
- The only commit between the frozen `bd513d7` and the moving `9458954` is
  #806 (*a traded pair is lifted before the drift*): its published relation
  lift changed the opening market-and-diplomacy fork and the campaign's
  motion returned with it.
- What remains — a long stationary stretch, no winner, `muster.line` ranked
  ~726 and funded 0, purses pinned at ~100–250 — is the famine arithmetic the
  issue itself names: "neither tree resolves — the famine gates that
  (#807)". Pre-#798, the resolving tree, shows the same stationary stretch
  (t47→t158) before France's late burst; the burst-then-pause shape is this
  seed's own, not the regression's.
- Coverage signature on current main matches the seventh pass's frozen rows
  except the motion: `navy.sortie`/`navy.launch` never exercised (the
  harness's own scan reports it; pre-existing on main, unchanged by this
  issue's work).

## The gate candidate (measured and withdrawn)

The issue's likely locus — the AI's town reading feeding the second-stage
rows — was implemented as a money-first gate on the planner's town reading
(`MapPlayEconomyCourt` passes the works gate only while the court is on
`spend` and holds no war chest; garments/rum stand down with every other
deferrable want while saving). Two variants measured, both with the impacted
suites green (`test_ai_rules` 646, `test_ai_observer` + `test_battle_rules`
494):

| gate | campaign (seed 1500, 200 turns) |
|---|---|
| chest held → wait | 2 province changes t50→t201 |
| earn ∨ chest → wait | 2 province changes t50→t201 |

- A first chest-only gate leaked through the #603 stall re-route: a
  `muster.line` stalled past `ledger.escalate_turns` drops the court's
  reserve to its cash floor, so an `earn` court kept planning garments —
  which is why the second variant adds the goal clause.
- With the gate, the opening matches pre-#798 row-for-row (t2 production
  claims `wool 4/4` on all six courts), but the seed draws a basin where
  Portugal snowballs to 22 by t50 and the board then holds — **fewer
  changes than ungated main reads on the same seed (24)**. The garments
  binge is a freeze risk factor, not a deterministic cause: on this seed an
  ungated garments-on world moves, a gated one draws a quieter board.
- Withdrawn: the acceptance is already met on main, and landing the gate
  would trade a measured 24 for a measured 2 while re-rolling the bench.
  The risk factor stays recorded here — if a future tree freezes at 0 again,
  the gate (patch: [issue-808-gate.patch](issue-808-gate.patch)) is the first
  lever to measure.

## Acceptance

- [x] 200-turn full-AI (seed 1500 / Standard): province changes after t50
  non-zero — **24** on current main (`16fde6e`), reproduced twice
  (`9458954` and `16fde6e` runs are row-for-row identical)
- [x] ai-bench at or above the committed baseline — measured on current main
  (`16fde6e`): score 1875.06, provinces 17, forces 8, funded_pct 87.56 — the
  committed `reports/ai-bench/latest.json` numbers exactly (the report's own
  funded row was re-measured to 87.56 by #812; the hill's gate passes at the
  58.00 guard floor)
- [x] The second-stage rows still open for the courts that plan them —
  #798's planner wiring and its three tests are untouched on main;
  `tests/test_ai_rules.gd` passes on current main (647 tests), including
  `test_ai_economy_offers_no_town_row_without_the_works`,
  `test_ai_economy_plan_runs_the_town_row_it_offers` and
  `test_rival_court_runs_the_town_rows_its_works_open`
