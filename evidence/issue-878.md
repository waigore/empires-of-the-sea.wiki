# Evidence — issue #878

- Issue: https://github.com/waigore/empires-of-the-sea/issues/878
- PRs: https://github.com/waigore/empires-of-the-sea/pull/893
- Platform(s) exercised: headless `tools/ai_vs_ai.gd --ai=full` and `--ai=bench` (shared desktop/mobile AI), unit suites

## Expected

A surviving court's estate total rises past the opening (Sweden and Spain show new levels after t41 on the standard 200-turn run); no court holds cash above its cash floor with unbuilt, affordable levels on its own land turn after turn; the ration harvest of a court that keeps its war chest grows with its province count (Sweden above the opening 15 by t50 on seed 1500); ai-bench ≥ the baseline and the 200-turn campaign still resolves.

## Proof

### Logs

The freeze on main (seed 1500, Standard, full-AI): estate totals pin in the opening while the purse sits under an unreachable 5,500 hull chest (`earn` forever, production skipped, no feedstock bids, cast iron 0 for every court):

```text
t  8 Sweden  est 14 rat 5 tres 3317 res 5500 earn hull 5500 nstall 1  L 2 C 0 str 0
t 16 Sweden  est 14 rat 5 tres 1013 res 5500 earn hull 5500 nstall 7  L 2 C 0 str 9
t 30 Sweden  est 14 rat 5 tres  197 res 5500 earn hull 5500 nstall 21 L 2 C 0 str 9   (dead by t65)
t 16 Spain   est  9 rat 6 tres  267 res 5500 earn hull 5500 nstall 10 L 2 C 0 str 0
```

The yard's own re-route never fired because it required a banked muster chest a frozen court could never bank — the estate freeze and the hull chest deadlock were one family (DR-20261114-14).

The same run on PR #893 (same seed/size/turns, full-AI): the H8 feedstock bootstrap restarts the land programme, the works purse buys the feedstock, manufacture runs while the court saves, and the yard chest yields when the purse cannot fill it:

```text
t 41 Sweden  est 17 rat 5 tres 565 res 500 spend hull 0 str 0 prov 9
t 89 Sweden  ration 6 — the harvest crosses the opening's 15 (est 20)
t110 Sweden  est 28 rat 10 tres 487 earn  iron 3 — its own iron mine at work
t178 Sweden  est 51 rat 25 tres 347 earn  iron 2 (harvest ~50)
t 41 Spain   est 12 rat 6 tres 412 res 500 spend prov 19
t110 Spain   est 113 rat 6 tres 547 earn  timber 2283 prov 20
t178 Spain   est127 rat 6 tres 432 earn  timber 4346 prov 20
England  4 → 120 (timber 6837) · France 4 → 102 (timber 4447) · UP 4 → 36
```

- Every court's reserve sits at its cash floor instead of a 5,500 hull chest; the strike spiral is gone (strikers 0 for Spain and Sweden after the opening).
- The campaign resolves all 200 turns (`resolved_turns 200`, turn 201).
- ai-bench (signed report, `reports/ai-bench/latest.json`): **score 2124.60** vs baseline 1904.52, **provinces 21** vs 17, forces 9 vs 8, funded_pct 75.16 ≥ the 58.00 floor. The report is bound to the PR's AI surface hash and passed `hills eval . -H ai-bench`.

### Tests

- `test_civilian_turn_rules`: the bootstrap's wiki examples — the cast-iron waiver ({lumber 1, castIron 0} → {lumber 1}), the free first feedstock estate (both inputs waived, the raise still lands), the clearing control ({1,1} → full), the iron estate and the level-2 negative, and the non-feedstock negative (a grain estate still pays 1+1).
- `test_ai_rules`: a saving court bids its works feedstock out of the works purse and not past the cash floor; the war slot keeps the feedstock among the commitments; manufacture plans around the muster's and yard's rows; a fleetless earning court still saws its timber; the feedstock source leads while the manufacture is short; a saving court without a works reading keeps the published bid gate.

## Acceptance walk

- [x] **Estate total rises past the opening** — Sweden 17 → 28 → 51 and Spain 12 → 43 → 127 with new levels after t41.
- [x] **No idle cash with unbuilt affordable levels, turn after turn** — the works purse bids the feedstock each turn and the bootstrap makes a level-0 feedstock estate affordable at zero stores; courts hold their cash floor (300–650), not a frozen hoard.
- [~] **Sweden's harvest above 15 by t50** — the ration harvest crosses the opening's 15 at ~t89 on this seed, not t50: Sweden's single iron tile is one of 108 unprospected hills, its opening Explorer is aboard the colony voyage, and the colony roster idles on the court chart. The estate programme does grow past the opening (harvest ~50 by t178); the prospecting/colony-chart lag that sets the crossing turn is a follow-on issue, filed separately.
- [x] **ai-bench ≥ baseline and the campaign still resolves** — 2124.60 ≥ 1904.52, funded_pct 75.16 ≥ 58.00, resolved 200 turns.

## Notes

- The wiki needed no change: the published text (ai-architecture § Land reinforcement; extraction-and-improvements § H8 feedstock bootstrap; DR-20261114-14) is what the code now meets.
- Follow-on defects observed on the same run, not in this fix: (a) a court that loses its builders and sits at its cash floor cannot rehire because the food bid and the hire price share the margin (Portugal, builderless from t30 with 32 free timber estates); (b) landed expedition crews idle in the colony on a court chart that never learns the landing (Sweden's prospecting capacity sails with its one Explorer). Both belong to the prospecting/roster family #687 already tracks.
