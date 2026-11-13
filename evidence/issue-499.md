# Evidence — issue #499

- Issue: https://github.com/waigore/empires-of-the-sea/issues/499
- PRs: https://github.com/waigore/empires-of-the-sea/pull/515 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- Modifier arithmetic unit-tested per domain × footing.
- The ranked list changes when the weight vector changes (Napoleon vs Victoria).
- At `war` the colonisation objective is still ranked (deferred, with a reason)
  instead of absent.
- ai-bench report run + regression guard; no per-turn frame-time regression.

## Proof

- `AiPosture` — per-mille vector: `posture.war_boost` (military/naval at war),
  `posture.war_expansion` / `posture.fronts_expansion`, `posture.weight_step`
  for the leader's 1–3 weights, `posture.floor` so no domain is zeroed. Rank is
  `utility × modifier / 1000`.
- `test_ai_objective_rules`: military up and expansion down at war, further down
  on two fronts, never zeroed; Napoleon ranks the army above Victoria's while
  Victoria ranks the ledger above his; at war the voyage is still ranked and
  defers naming `peace.window`; a funded peace window funds the expedition.
- `MapPlayColonisationAi._voyage_posture`: a funded `colonise.new_world` opens
  the muster even at war (the peace window bought it); with no ledger yet the
  published war gate stands.
- ai-bench: 3808.69 (baseline 3135.05); impacted suites 592 tests, patch
  coverage 87%.
