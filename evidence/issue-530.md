# Evidence — issue #530

- Issue: https://github.com/waigore/empires-of-the-sea/issues/530
- PRs: https://github.com/waigore/empires-of-the-sea/pull/567 (open)
- Platform(s) exercised: headless Godot 4.7.2 (Linux), `tools/ai_vs_ai.gd` observer + `tests/`

## Expected

`TradeCargo` (wiki: ships-and-naval § Cargo holds and capacity — capacity is the
home fleet in port at the seat) is the gate every import, build input and
overseas voyage passes. A court at war keeps at least one squadron in port at its
seat and shows cargo capacity > 0 on most turns (baseline: 2 of 190 turns for
England, France, Portugal and the United Provinces); the decision is named in the
turn trace; ai-bench holds at or above the committed report.

## Proof

### The mechanism, reproduced on `main`

Full-AI observer (seed 1500, Standard), per-crown `TradeCargo.capacity` and each
squadron's berth, printed every turn by a temporary probe:

```text
report_turn t=3
  Spain              cap=7 PORT6 h3 @r0  sea7 h0 @r0  PORT6 h4 @r0
  England            cap=13 PORT7 [3 hulls] 13 holds @r0
  France             cap=3  PORT14 [2 hulls] 3 holds @r0
  Portugal           cap=6  PORT16 [2 hulls] 6 holds @r0
  United Provinces   cap=3  PORT12 [2 hulls] 3 holds @r0
report_turn t=4
  Spain              cap=4  sea9 h3 @r0  sea7 h0 @r0  PORT6 h4 @r0
  England            cap=0  sea8 [3 hulls] 13 holds @r0
  France             cap=0  sea3 [2 hulls] 3 holds @r0
  Portugal           cap=0  sea6 [2 hulls] 6 holds @r0
  United Provinces   cap=0  sea7 [2 hulls] 3 holds @r0
```

Every court berths its holds at t3 and loses all of them at t4, when the station
pass posts a blockade on the at-sea squadron and `_stationed` then refuses the
home order for good.

### The fix, under test

`tests/test_ai_rules.gd` — impacted suites, all passing:

```text
┃ Total ┃ Passed ┃ Failed ┃ Skipped ┃ Duration ┃
│  1058 │   1058 │      0 │       0 │ 1231.94s │
[OK] All 1058 test(s) passed.
```

New cases:

| Case | What it pins |
|------|--------------|
| `test_ai_naval_a_trade_garrison_comes_home_instead_of_hunting` | a hold-carrying squadron with no berth ashore sails home (`KIND_HOME`, `reason: trade`) even with a weaker hostile one zone over |
| `test_ai_naval_a_trade_garrison_does_not_put_to_sea_to_raid` | a mixed home squadron with the court's only holds stays berthed instead of sailing out to work a coast |
| `test_ai_naval_a_berth_ashore_frees_a_squadron_to_hunt` | with another squadron's holds in port at the seat the first hunts again — the policy answers the court, not the hull |
| `test_map_phase_releases_a_trade_garrison_from_its_station` | the station pass gives up the blockade, clears the hook and traces `reason: trade` |
| `test_the_observer_log_reads_the_trade_garrison` | the turn log counts a `home` row and prints "gives up its station to keep its holds home" |

Defence-first is unchanged: `test_ai_naval_home_squadron_sorties_to_defend_its_seat`
and `test_ai_naval_home_squadron_keeps_the_seat_when_a_hostile_is_beside_it` pass
against the new branch (`_defends_seat`).

### Measurement still owed

The 200-turn full-AI acceptance run and the signed `ai-bench` report did not
complete in this pass: the box sat at load 28–34 (four concurrent `hills eval`
runs from other agents plus a dozen Godot test boots), the evaluator was
watchdog-killed twice at 1800 s, and the agent worktree was reaped mid-run. The
work is committed on `fix/530-trade-garrison`; `reports/ai-bench/latest.json` is
re-bound on that branch and this page is updated with the numbers when the eval
lands.

`MapPlayObserver.row` now carries the `holds` reading, so any
`tools/ai_vs_ai.gd --ai=full` per-turn record shows the figure the acceptance
turns on.

## Notes

- Policy: wiki [DR-20261114-08](dr-20261114-08) (a court at war keeps the holds
  its imports pass through), [ai-architecture](ai-architecture) § Naval policy.
- Code: `ai_naval_planner` (`seat_port`, `holds_ashore`, `trade_garrison`,
  `_defends_seat`, garrison branch in `orders`), `map_play_fleet_ai`
  (`_release_station`, reason on the trace), `ai_turn_log` (`home` action row),
  `map_play_observer` (`holds` reading).
