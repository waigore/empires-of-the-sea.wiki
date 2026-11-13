# Evidence — issue #489

- Issue: https://github.com/waigore/empires-of-the-sea/issues/489
- PRs: https://github.com/waigore/empires-of-the-sea/pull/538 (merged, works purse);
  https://github.com/waigore/empires-of-the-sea/pull/537 (merged, lock-recovery)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- A court on `earn` leads with its income planners instead of standing silent.

## Proof (shipped)

- `MapPlayCivilianAi.purses_for(treasury, floor, works_floor)` — two purses: a
  hire keeps the standing muster reserve, the works may spend down to the cash
  floor when the court is saving.
- `MapPlayCivilianAi._keep_extraction` — on `earn` only extraction on a
  resource tile is funded from that open purse; towns, roads and ports wait.
- `AiCivilianPlanner.training_order` reads `hire_treasury`.
- Idle court-turns (seed 1500, Standard, 80 turns, `--ai=full`): France 43 → 37,
  United Provinces 61 → 58, Sweden 6 → 10, the rest unchanged.
- Tests: `test_an_earning_court_keeps_only_extraction_works`,
  `test_the_works_purse_opens_when_the_court_is_earning`,
  `test_a_hire_reads_the_hire_purse`; 1105 impacted tests, patch coverage 96 %.

## Measured root cause (open)

Rival purses settle at ~300 by t20 and never rise (t1 3,150 → t80 265–460 for
all six crowns). The only income is riches converted from the store, and no
court holds cargo space (`cargo = {want: 4, holds: 0, launch: {}}`), so it
cannot import workshop inputs; every hull costs 5,500–8,000. With the purse
pinned under the 2,400 muster reserve the court reads `earn` for the rest of the
campaign. Closing it needs a rules decision (per-province tax, cheaper merchant
hull, or guaranteed riches extraction) — see the issue comment.

## Lock-recovery (PR #537, merged)

The court trace above is confirmed and sharpened on `5836634`: at t20 Spain held
`wool 22, timber 32, horses 22, fabric 11, paper 11, bronze 9, steel 8` (~3,000
ducats of stock) while offering **2 timber, 1 horse, 1 wool** a turn and bidding
for nothing, with `strikers: 4` and `idle_labour: 0` from t8 on.
`market.sell_reserve` (20) held every commodity back and the bid budget was
`treasury - max(500, muster floor)` = 0, so the court could neither sell its
hoard nor buy the food that would end the strike.

#537 implements the wiki's **lock-recovery** mode
([treasury-planner](treasury-planner) § Modes): a court short of rations stops
holding a comfort reserve on stock it is not about to spend, and bids the
missing food ahead of every build input out of the whole purse, in full rather
than in the five-unit trade lot. Food keeps its reserve; a court never sells its
own dinner.

```text
ai-bench 200 turns (seed 1500 / Standard), rebased on 3483e2a
  main     score 3,808.6   funded 65.2   live crown wins t75
  #537     score 3,862.2   funded 69.8   live crown wins t36

full-AI 200 turns (seed 1500 / Standard)
  idle court-turns   UP 169 -> 101      Sweden 6 -> 0
  France provinces   13 -> 16
  province changes after t50   0 -> 2 (Spain), 2 (France)
  final standing     Spain 13 / England 13 / France 16 / Portugal 7 / UP 7 / Sweden 1
```

`reports/ai-bench/latest.json` is re-scored and signed against the tree
(`hills eval . -H ai-bench --force`); `tools/check_ai_bench_report.py` passes
(score 3,862.2 vs baseline 3,135.0, funded 69.80 vs floor 60).

### Still open after #537

The campaign does not resolve. A court with 13 provinces extracts ~10 grain a
turn and can import at most four units (its holds) against a ration of 20, so it
can feed its army or its workers, not both. That is the same cargo gate
[#530](https://github.com/waigore/empires-of-the-sea/issues/530) describes.
Acceptance clause 1 (a peaceful court musters within a few turns of peace) is
still unproven.
