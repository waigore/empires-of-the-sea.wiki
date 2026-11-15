# Evidence — issue #601

- Issue: https://github.com/waigore/empires-of-the-sea/issues/601
- PRs: https://github.com/waigore/empires-of-the-sea/pull/631 (merged — the press
  itself), https://github.com/waigore/empires-of-the-sea/pull/696 (merged —
  the order-level proof)
- Design record: [DR-20261115-04](dr-20261115-04)
- Platform(s) exercised: Linux desktop, headless Godot 4.7.2 (no UI surface
  moves)

## Expected

A court at `near`/`at_bar` with a rival holding the Old World provinces it still
needs scores a `war.declare` aim above zero **and declares**, or the ledger
records why it cannot (issue #601 acceptance; wiki `ai-architecture` § victory
pressure).

## Proof

### The press reaches the order (planner-level)

`tests/test_ai_rules.gd::test_a_pressing_court_declares_the_war_it_needs` — the
same pair twice, one reading apart:

| reading | war desire | `war_declare_min_desire` | order |
|---|---|---|---|
| no press | 25 (`base 50 − 25 weak, neutral relations`) | 51 | none — candidate reads `war desire too low` |
| press 30 | 55 | 51 | `declare_war` on the rival holding the land |

The press is the only difference: the candidate's `factors` carry
`victory_press: 30`, and the action is
`{"kind": "declare_war", "target": 1, "desire": 55}`.

### The ledger records why it cannot (200-turn full-AI run)

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full

run 0  seed 1500  turn 201  Campaign in progress.
crown               wins  falls   avg OW avg power   rate
Spain                  0      0     10.0      153     0%
England                0      0     11.0      184     0%
France                 0      0     11.0      176     0%
Portugal               0      0      5.0       73     0%
United Provinces       0      0      6.0       93     0%
Sweden                 0      0      7.0       93     0%
Unfinished / no declared winner: 1 of 1
```

Every court reads `far` from the bar on **200 of 200** court-turns: the best
share is 354 per-mille (England and France at 11 of the 31 provinces) against
`victory.pressure_start` 500, so `war_press` is 0 all campaign and the press
never arms.

| court | peak OW | share_mille | `pressure_start` | stage | war orders | turns at peace |
|---|---|---|---|---|---|---|
| England | 11 | 354 | 500 | far ×200 | 43 | 0 |
| France | 11 | 354 | 500 | far ×200 | 61 | 0 |
| Spain | 10 | 322 | 500 | far ×200 | 62 | 0 |
| Sweden | 7 | 225 | 500 | far ×200 | 0 | 4 |
| United Provinces | 7 | 225 | 500 | far ×200 | 0 | 6 |
| Portugal | 7 | 225 | 500 | far ×200 | 0 | 198 |

The ledger's own `war.declare` row is priced every peaceful turn and says the
same thing: Portugal `u30` on 8 turns and `u0` on 190, Sweden `u25` on 4, the
United Provinces `u25` on 6 — every one under the 51 minimum. England, France
and Spain spent the campaign at war (0 peaceful turns) and declared 43/61/62
times, so the missing declaration is not a cooldown or a legality gate: the
crowns cannot reach the bar to press for it.

## Notes

- The press is published, implemented and read from one owner
  (`AiVictoryPressure.war_press` on `read()`) per court per turn; the trace
  carries the whole reading (`pressure.stage`, `share_mille`, `war_press`), which
  is what makes "why it cannot" checkable in a run.
- The run above is the reason the acceptance's first half stays unmeasured:
  no court holds 16 Old World provinces on seed 1500, because the purse/famine
  deadlock recorded on #489 and the published-economy conditions on #676 keep
  every crown at 5–11 provinces. The press is dormant there, not idle by
  policy: the moment a crown reaches `share_mille` 500 the same reading arms it
  (unit and planner cases above).
