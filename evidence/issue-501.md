# Evidence — issue #501

- Issue: https://github.com/waigore/empires-of-the-sea/issues/501
- PRs: https://github.com/waigore/empires-of-the-sea/pull/529 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- ai-bench reports the share of top-ranked objectives the ledger funded, from a
  real 200-turn export, beside `provinces_old` / `provinces_new`.
- The CI `ai-bench-report` check fails when that share collapses.

## Proof

- `.autolab/hills/ai-bench/eval.py`: `_funded_share` reads
  `last.objectives.{ranked,funded}` from `run_NN_turns.jsonl` and averages the
  per-turn share; the metric rides in `metrics` and `details.parts`.
- Hill re-frozen with `hills commit ai-bench` (tree `c012beb…`); `hill.yaml`
  declares `funded_pct` (max) after `score` / `provinces` / `forces`; two new
  trace tests in `tests/test_hill.py`; `hills check` green (6 tests).
- Real run (seed 1500, Standard, 200 turns): `score 3808.69`, `provinces 31`,
  `forces 5`, **`funded_pct 70.68`**.
- Guard, both directions, on the committed report:
  - `funded_pct_floor: 60` → `ai-bench-gate: funded_pct 70.68 (floor 60.00)` →
    exit 0.
  - floor 99 (collapse simulated) → `funded_pct 70.68 < floor 99.00 — the
    allocator stopped funding its top objectives` → exit 1.
- `reports/ai-bench/guards.json` holds the floor; a missing file is a hard
  failure, so the guard cannot be dropped silently.
