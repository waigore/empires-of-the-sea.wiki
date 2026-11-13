# Evidence — issue #498

- Issue: https://github.com/waigore/empires-of-the-sea/issues/498
- PRs: https://github.com/waigore/empires-of-the-sea/pull/526 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- The four reservation dialects (rations, production inputs, muster row, works
  rows) become one claim primitive on the ledger.
- The market keeps back exactly what it kept back before: no sale, bid or work
  changes.
- Every former reservation appears as a funded claim line in the turn trace.

## Proof

- `AiClaims` (`scripts/ai/ai_claims.gd`) ranks `reserve.rations` (95),
  `reserve.muster` (90), `reserve.kept` (85), `reserve.works` (80) and
  `reserve.production` (70) as `AiObjective` rows and allocates them with
  `AiObjectiveLedger`; `AiUtility.ordered_keys` prints the six named resources
  first and commodities sorted after them.
- `MapPlayEconomyAi._trade` reads `claims["reserved"]` (the dictionary the
  market always read) and stamps `claims` into the turn record;
  `MapPlayCivilianAi` spends `AiClaims.purse(treasury, floor)`.
- **Parity**: 200-turn full-AI, seed 1500, Standard, this tree vs `origin/main`
  — zero differences in every order, event, province, regiment, ship, purse and
  tech field; the only new key is `last.claims`.
- Trace, turn 2 Spain:

```
reserve.rations u95 grain 21/21 funded
reserve.muster u90 fabric 1/1 funded
reserve.works u80 castIron 2/2, lumber 2/2 funded
reserve.production u70 wool 4/4 funded
```

- Tests: `test_ai_objective_rules` +5 (commodity ordering, rows merging, a short
  pool deferring a row with its shortfall, the purse claim, the parity
  invariant); 1003 impacted tests green; patch coverage 92%; bench 3808.69
  unchanged.
