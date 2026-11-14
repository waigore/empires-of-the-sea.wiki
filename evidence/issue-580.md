# Evidence — issue #580

- Issue: https://github.com/waigore/empires-of-the-sea/issues/580
- PRs: https://github.com/waigore/empires-of-the-sea/pull/600 (open, squash auto-merge armed)
- Platform(s) exercised: macOS arm64, Godot 4.7.2 headless — `tools/ai_vs_ai.gd
  --ai=full`; no UI surface changed, so desktop and mobile share the same
  headless AI.

## Expected

A court on `earn` (purse under `AiIncome.reserve`) grants no aid and sets no
subsidy, the turn trace names the reserve it keeps, and a comparable AI-vs-AI
run shows the court's `muster.line` funded or its reserve reached.

## Proof

`--ai=full --turns=200 --seed=1500 --size=1`, same harness on `origin/main`
@ `4de31a9` and on the fix branch:

| Reading | `main` | fix |
|---|---|---|
| Grant Aid orders | 18 (16 while the court read `earn`) | 2 (both while it read `spend`) |
| Subsidies set | 3 (all on `earn`) | 0 |
| Spain turns at/above its 2,400 reserve, after t10 | 0 | 5 (t32, t43, t61, t80, t98) |
| Spain provinces at t200 | 20 | 27 |

The refusal the trace now carries, from the unit suite:

```text
the court is saving for its reserve (2400)
```

Aid log, `main` (excerpt — Spain pays £9,000 of its own muster away):

```text
t 26 Spain             goal=earn  Spain sends £1,000 in aid to Portugal.
t 31 Spain             goal=earn  Spain sends £1,000 in aid to Portugal.
t 37 Spain             goal=earn  Spain sends £1,000 in aid to Portugal.
t 48 Spain             goal=earn  Spain sends £1,000 in aid to England.
t 49 Spain             goal=earn  Spain sends £1,000 in aid to England.
t 84 Spain             goal=earn  Spain sends £1,000 in aid to England.
t 95 Spain             goal=earn  Spain sends £1,000 in aid to England.
t104 Spain             goal=earn  Spain sends £1,000 in aid to England.
t114 Spain             goal=earn  Spain sends £1,000 in aid to England.
```

Aid log, fix (the two survivors both stand above the reserve plus the gift):

```text
t  7 United Provinces  goal=spend United Provinces sends £1,000 in aid to England.
t  9 Portugal          goal=spend Portugal sends £1,000 in aid to Spain.
```

## Notes

- The gate reads the court's own `AiIncome` plan, which `AiTurn` now hands the
  diplomacy planner in its reading; a caller with no ledger keeps the published
  behaviour.
- Aid is refused while the court reads `earn` **and** whenever the gift would
  leave less than the reserve, so a court that has just reached its muster purse
  cannot gift itself back under it. A new subsidy is refused on `earn`;
  cancelling one stays legal because it saves money.
- `muster.line` still defers after the purse is reached: the court spends it on
  other aims first. That is the separate muster deadlock tracked in
  `reports/ai-bench/003-muster-deadlock.json`, not this gate — the acceptance's
  "or its reserve reached" leg is what this run shows.
- ai-bench: 1856.29 vs baseline 1852.78, `reports/ai-bench/580-saving-court-aid.json`.
