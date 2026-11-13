# Evidence — issue #475

- Issue: https://github.com/waigore/empires-of-the-sea/issues/475
- PRs: https://github.com/waigore/empires-of-the-sea/pull/509
- Platform(s) exercised: macOS arm64, Godot 4.7.2, headless (`tools/ai_vs_ai.gd`).
  Rival AI only — no platform branch touched, so desktop and mobile read the
  same headless pass.

## Expected

(copied from the issue)

- 200-turn full-AI (seed 1500, Standard): no more than ~8 declarations against
  any single crown, and every declaration is followed by either a land assault /
  landing against that target or a goal-driven peace.
- A peace that ends an unfought war leaves the pair below the 51 declaration bar
  for longer than the 4-turn cooldown (a cooling/truce term), or the war runs
  long enough to take the goal.

## What changed

A court that concludes a white peace now prices a **new** war against that pair
`40` desire lower for `24` turns (`AiPeaceStance.TRUCE_TURNS`,
`TRUCE_DESIRE_PENALTY`, applied in `AiDiplomacyPlanner.decide` where the peer
turn and the court's own bookkeeping are both in hand). The candidate trace
carries the factor as `truce: -40`, so the wait is visible. The clock is the
pair's existing peace-offer clock (`AiState.last_peace_turn`, already saved), so
a load keeps the truce and the human court's answer to a rival offer starts one.

The truce prices a **new declaration only**: a war in progress is scored as
published, the defender's white-peace answer is unchanged, and `Declare War`
stays legal for the human court at the published 4-turn cooldown.

## Proof

### Same tree, same run, before vs after

Command (both runs):

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=user://<name>
```

| Measure (200 resolved turns) | Before (`origin/main` fa0a3b8) | After (PR #509) |
|---|---:|---:|
| Declarations, all crowns | 130 | **52** |
| England → France | 46 (every 4 turns, 21…201) | **0** |
| France → England | 46 | **1** |
| France → Maya | 46 (every 4 turns, 6…199) | **7** (25 turns apart) |
| Worst declarer-target pair | 46 | **7** (France → Maya) |
| France → Scotland | 0 | 6 |
| Every other pair | 1–3 | 2–3 |
| War turns: England / France | 200 / 200 | 200 / 199 |
| War turns: Spain / Portugal / UP | 17 / 188 / 5 | 158 / 26 / 9 |
| Assaults: Spain / England / France | 8 / 6 / 11 | 8 / 7 / 11 |
| Old World provinces at t200 | 13 / 13 / 10 / 10 / 9 | 14 / 12 / 12 / 10 / 7 |

Reading the two acceptance clauses:

- **≤ ~8 declarations against any single crown**: met — the worst pair is 7.
  The old churn pairs sat at *exactly* the 4-turn cooldown (England→France on
  turns 21, 25, 29, 33 …), and are now 25 turns apart (24-turn truce + 1).
- **A peace leaves the pair below the 51 declaration bar for longer than the
  4-turn cooldown**: met — the same-pair spacing went from 4 turns to 25, and
  the truce ends by itself (asserted in `test_ai_campaign_rules`).
- The disjunction's second branch ("or the war runs long enough to take the
  goal") is *not* fully delivered: wars that start still often end in a white
  peace before an assault, because a 0-tech 4-worker court cannot raise a line
  regiment — the muster/food deadlock tracked in #474. The assaults that do
  land are unchanged in kind (8 / 7 / 11). Provinces still freeze after the
  opening, now from a different opening shape (England loses the early war).

### Raw logs

- [`issue-475-declarations.txt`](issue-475-declarations.txt) — every
  declaration with its turn, per pair, for both runs.
- [`issue-475-baseline-summary.json`](issue-475-baseline-summary.json) and
  [`issue-475-truce-summary.json`](issue-475-truce-summary.json) — the final
  standings the harness wrote.

### Tests

```
gd-tools test --coverage --parallel 4 <impacted suites>   → 558 passed (1m23s)
gd-tools coverage diff --patch --base origin/main         → 100% (gate 80%)
godot --headless --path . --script res://tools/e2e_smoke.gd → all asserts passed
python tools/lint_arch.py                                 → arch-lint OK
python tools/lint_docs_words.py                           → all 37 docs ≤500 words
```

`test_ai_campaign_rules` covers the new behaviour: a pair that never made peace
declares, the peace blocks the next turn with `war desire too low` and a
`truce: -40` factor, a save keeps the clock, the truce expires after 24 turns,
and a war in progress (or a pair with no relation / no AI bookkeeping) carries
no term.

## Notes

- Wiki follow-ups for this issue: [DR-20261113-25](dr-20261113-25) (new),
  [diplomacy](diplomacy) § Planner selection and
  [diplomacy-planner](diplomacy-planner) § War desire (updated).
- Not in this issue: the remaining "no war is fought out" half (muster and food
  economics, #474) and the colonisation voyage (#476) that the permanent war
  footing used to close. Both are unchanged in scope here; the truce only stops
  the carousel.
