# Evidence — issue #497

- Issue: https://github.com/waigore/empires-of-the-sea/issues/497
- PRs: https://github.com/waigore/empires-of-the-sea/pull/513 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

A court with a run of Great Power peace issues a colonisation order within 10
turns of the last GP war ending; a 200-turn full-AI run ends with ≥1 New World
province; a blocked expedition always names its shortfall.

## Proof

Mechanism (shipped):

- `colonise.new_world` is a parent with `expedition.hull`, `expedition.explorer`
  and a `requires` link to the court's one `peace.window` at war.
- `MapPlayCivilianAi._hull_claimed` gates the colony muster on the funded hull
  claim; a deferred claim keeps the Explorer ashore and the trace prints
  `expedition.hull u60 hull 0/1 deferred`.
- `AiState.note_objectives` keeps `funded_ids`/`deferred_ids`/`blocked_ids`, so
  the next turn's planners consult the claim they were granted; the save
  round-trips them.
- `test_ai_objective_rules`: the scripted case (peace + harbour + free hull +
  Explorer → embark on the turn the claim funds), the starved-hull shortfall,
  and the gate opening/closing on the claim.

Measured, seed 1500 / Standard / 60 turns: five courts sail (dock → embark →
sail → cross) and land in the New World on turns 5-6.

## Still open

No New World **province** is owned at turn 200. The province comes from the
Tribe colony chain (first contact → overtures → Join Empire), which the AI never
completes; tracked on #476, not in T2's mechanism.
