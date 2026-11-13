# Evidence — issue #497

- Issue: https://github.com/waigore/empires-of-the-sea/issues/497
- PRs: https://github.com/waigore/empires-of-the-sea/pull/513 (merged — the
  expedition package: parent/child claims and the muster gate);
  https://github.com/waigore/empires-of-the-sea/pull/520 (open — a colonist
  ashore counts as the voyage under way, plus the ai-bench re-bind)
- Design record: [DR-20261113-26](dr-20261113-26)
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

### The voyage under way (PR #520)

A landed colonist left the muster child blocked with `no Explorer free`: the
reading scanned the home region only, so the state that means the voyage is
*working* read as the state that means it cannot start. `MapPlayObjectivesAi`
now reads `voyage_abroad` and the parent prices the protected
`expedition.voyage` instead.

200-turn run, seed 1500 / Standard, turn 3 — the parent waits on the child that
starved it instead of claiming to be ready, and the landed voyage stays priced:

```text
England
   colonise.new_world u50 deferred (expedition.hull (hull 0/1))
   expedition.voyage u75 funded
   expedition.explorer u60 civilian 1/1 funded
   expedition.hull u60 hull 0/1 deferred
Portugal (at peace)
   colonise.new_world u50 deferred (expedition.hull (hull 0/1))
   expedition.voyage u75 funded
   expedition.explorer u60 civilian 1/1 funded
   expedition.hull u60 hull 0/1 deferred
Spain (at war with Sweden)
   colonise.new_world u50 deferred (peace.window)
   expedition.voyage u75 funded
```

The `expedition.voyage` row appears in **994 court-turns** of the 200.

Checks (state after #520):

```text
gd-tools test test_ai_objective_rules + test_ai_observer + test_ai_phase_rules: 64 passed
arch-lint OK (RUB-P3-01…05); docs word-limit OK (docs/ai-objectives.md 500)
ai-bench-gate OK: score 3808.69 ≥ baseline 3135.05, surface sha256:4589505fc6c6…
```

Trace-only: a pre-change and post-change 200-turn run (same seed/size) diffed
per court per turn — 0 action diffs across 200 turns.

## Still open

No New World **province** is owned at turn 200. The province comes from the
Tribe colony chain (first contact → overtures → Join Empire), which the AI never
completes; tracked on #476, not in T2's mechanism.

Measured at turn 12 of the same run: five crowns have one colonist ashore in the
New World and every crown owns 0 provinces there; by turn 201 the standings are
unchanged (Portugal, at peace for all 200 turns, ends 7 Old World / 0 New
World). A landing puts a civilian ashore; it does not found a province — New
World foundation is not playable ([DR-20261109-04](dr-20261109-04)), and a
purchased deed moves a tile, not a province owner. Acceptance clause 2 therefore
stays open on #476.
