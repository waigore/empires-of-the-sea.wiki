# Evidence — issue #1140

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1140
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1160 (squashed into
  main as d6e0d5fd; the follow-up commit 62d5388b→3e99ed8d within the same PR
  restarts the clock on a fresh declaration)
- Platform(s) exercised: Linux, headless full-AI observer

## Expected

No peace → war pair inside a truce window on the same target in a comparable
`--ai=full` run.

## Before

14 peace → war pairs on the same target within 6 turns (Spain 6, France 4,
England 4), ten of them the turn after the peace:

```text
Spain: Peace is concluded with Scotland. t24 → Spain declares war on Scotland. t25
Austria t26 → t27 · Inca t34 → t35 · Scotland t45 → t46 · Austria t47 → t49 · Inca t52 → t53
```

Every target was a non-crown court, skipped by the #975 brake by design, and
`AiState.war_on_cooldown` counted from the declaration rather than the peace.

## Proof

- The truce brake is no longer crown-only: `AiDiplomacyGates.war_block` reads
  `AiWarMemory.truce` for every pair. Colonial business stays legal — only the
  re-declaration inside the truce window is blocked.
- `AiState.war_on_cooldown` runs the clock from the pair's **latest** war
  event: the peace (`last_truce_turn`, the clock #475's truce already rides),
  or a fresh declaration after it. A war declared at t2 cannot undo a t24 peace
  at t25, and a fresh war after the peace restarts its own clock instead of
  inheriting the stale settlement's cooldown.

Tests (`tests/test_ai_rules.gd`):

- `test_a_truce_holds_a_minor_pair_the_court_peaced` — the Minor truce binds
  and lapses after the window.
- `test_the_war_cooldown_runs_from_the_peace` — clock from the peace; a fresh
  declaration restarts it.
- `test_a_colonial_truce_keeps_the_tribe_below_the_declaration_bar` — the
  colonial brake says its word outright.

All 764 ai-rules cases pass; arch-lint green.

## Notes

- Container: #1145, batch 1 (independent). #1135 sequenced after this one.
