# Evidence — issue #841

- Issue: https://github.com/waigore/empires-of-the-sea/issues/841
- Container: https://github.com/waigore/empires-of-the-sea/issues/840 (Container 5.1)
- PR: https://github.com/waigore/empires-of-the-sea/pull/846
- Decision record: [DR-20261116-17](dr-20261116-17)
- Platform(s) exercised: headless rules suites (desktop logic); 200-turn full-AI
  (`--ai=full`, seed 1500 / Standard); ai-bench 200-turn headless
- Status: **in progress** — the code and the measurement are on the PR; the
  issue flips to `resolved` when the PR merges.

## Expected (from the issue)

- 200-turn full-AI (seed 1500 / Standard / `--ai=full`): **deeds > 0 by t50**
- At least one court fills a ration or build-input bid through first right of
  refusal (`is_frr`, traceable in the Deal Book)
- The loop open in both directions, measured
- The conquest path intact: the resolution is lost neither to warmth nor to the
  study door — measured against the pre-change tree

## Measured

200-turn full-AI, seed 1500 / Standard, `tools/ai_vs_ai.gd --ai=full`, one run
each on the same host. `before` is `main` at #839 (`fe3c84c6`); `after` is the
PR's tree.

| reading | before | after |
|---|---|---|
| deeds held, any court | **0**, every turn | **4** (Sweden), first at **t37** |
| first-right fills (`is_frr` deals) | **0** | **20** (t37–t56) |
| campaign result | no winner by t200 | **England wins a military victory on t179** |
| whole-workforce strike turns after t20 | 447 (England 99, Portugal 160, UP 181, France 7) | 171 (Sweden's rump 160, England 4, Portugal 5, UP 2) |
| ai-bench score | 2153.73 | 2033.18 (floor 1904.52) |

The gate's four rows:

1. **deeds > 0 by t50** — first deed at **t37** (Sweden, a New World tribe
   tile). Before the change no court ever signed one.
2. **a first-right fill** — **20** deals settled through the privilege, from
   t37, read off `market.book.last_deals` (the same rows the Deal Book prints)
   and carried on the turn trace as `market.frr_fills`.
3. **both loops open** — merchants exist while the deed is merely affordable
   (Portugal, the United Provinces and Sweden hire one at t5–t8, before any
   embassy stands), and embassies open while the deed is merely openable
   (Portugal's Consulate at t20; the deed follows at t127 on the tree without
   the order preference).
4. **the conquest path intact** — the resolution is not lost: it is **gained**.
   Main stalls at t200 with no winner; the PR's tree resolves at t179.

## Artifacts

| File | What |
|---|---|
| [`issue-841-census-before.txt`](issue-841-census-before.txt) | per-turn deeds, striking courts, whole-workforce strikes, FRR fills and the book's food gap — `main` @ #839 |
| [`issue-841-census-after.txt`](issue-841-census-after.txt) | the same census on the PR's tree |
| [`issue-841-summary-before.json`](issue-841-summary-before.json) | the final standing, `main` @ #839 |
| [`issue-841-summary-after.json`](issue-841-summary-after.json) | the final standing, PR tree (England's t179 victory) |

The 5 MB per-turn traces are not committed; the census is the reading taken
from them (`run_00_turns.jsonl`, one line per turn).

## Proof — tests

- `gd-tools test --parallel 4 tests/test_ai_rules.gd tests/test_ai_observer.gd
  tests/test_civilian_turn_rules.gd tests/test_diplomacy_rules.gd` — **1205
  passed** (4 pre-existing local bench/mainline type errors, identical on main)
- `gd-tools test --parallel 4 tests/test_battle_rules.gd
  tests/test_generated_world_rules.gd tests/test_map_screen.gd
  tests/test_map_view_rules.gd tests/test_panel_parts_rules.gd` — **1309
  passed** (1 pre-existing port test, identical on main)
- New cases: `test_the_envoy_nudge_goes_to_the_deed_seller_alone`,
  `test_the_deed_door_studies_merchant_companies_when_a_deed_is_priced`,
  `test_the_planner_warms_the_named_deed_seller_alone`,
  `test_the_turn_pass_names_the_deed_seller_for_the_planner`,
  `test_the_trace_reads_deeds_and_first_right_fills`

## Notes

- The bench reads **2033.18** against the 1904.52 floor: the deed path costs
  the subject two regiments and one order per chain and pays a province. The
  climb past 2153.73 is #843's own gate, not this one's.
- The remaining famine (Sweden's rump, 160 strike turns) is #842's scope: the
  Minor/Tribe book offers **5** food units a turn against **88** of demand, so
  the market cannot feed a court that has lost its land.
