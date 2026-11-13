# Evidence — issue #491

- Issue: https://github.com/waigore/empires-of-the-sea/issues/491
- PRs: #502/#504 (T1), #513 + #520 (T2), #526 (T3), #515 (T4), #518 (T5), #529 (T6)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- One utility currency, a per-turn rank pass and an allocate pass at every level.
- Every objective's cost, claim and starvation reason in the turn trace.
- Posture and leader weights reorder the same aims per turn.
- A court with a run of Great Power peace ends with ≥1 New World province.

## Proof

- **Shape** — `AiObjective`, `AiUtility`, `AiObjectiveLedger`, `AiObjectivesPlan`,
  `AiClaims`, `MapPlayObjectivesAi`; documented in `docs/ai-objectives.md`.
- **Trace** (France, t150, 200-turn `--ai=full` run):

```
defend.seat u90 regiment 1/1 funded
muster.line u85 treasury 286/2400, regiment 0/1, labour 1/1 deferred
navy.sortie u60 hull 1/1 funded
economy.production u55 labour 1/1 funded
peace.window u30 orders 0/1 deferred
colonise.new_world u50 deferred (expedition.hull (hull 0/1))
expedition.hull u60 hull 0/1 deferred
```

- **Budget** — `Claims` reserves print as funded rows: `reserve.rations u95
  grain 21/21 funded`, `reserve.muster u90 fabric 1/1 funded`,
  `reserve.works u80 castIron 2/2, lumber 2/2 funded`.
- **Posture** — war footing scales military up and expansion down, never below
  `posture.floor`; the leader's domain weights multiply the same vector.
- **Metric** — `ai-bench` reports `funded_pct` (70.68 on seed 1500) and CI fails
  under `reports/ai-bench/guards.json`'s floor of 60.
- **Parity** — T3's refactor is behaviour-identical: 200-turn order diff vs main
  is empty apart from the new `claims` key; ai-bench 3808.6 throughout.

## Not met

`provinces_new` is 0 for all six crowns at t200: the voyage starves on
`expedition.hull hull 0/1` because no court can build a hull (#484) while its
purse sits at ~300 with no income (#489). See `evidence/issue-489`.
