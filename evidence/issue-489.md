# Evidence — issue #489

- Issue: https://github.com/waigore/empires-of-the-sea/issues/489
- PRs: https://github.com/waigore/empires-of-the-sea/pull/538 (merged)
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
