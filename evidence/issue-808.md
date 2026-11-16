# Evidence — issue #808

- Issue: https://github.com/waigore/empires-of-the-sea/issues/808
- PRs: none yet
- Platform(s) exercised: headless desktop (macOS arm64, Godot 4.7.2)

## Status

Open — the full measured record is [evidence/issue-603](issue-603) § Pass
2026-11-16 (seventh), where the regression was found:

- the adjacent-commit bisect — `f684868` (#797, pre-#798) resolves (France,
  military victory t199, 48 province changes after t50); `f6bd047` (#798) and
  `bd513d7` (main) freeze at **0** changes, no winner
- the first divergence at t2 (Portugal's `reserve.production`: `wool 4/4`
  before, `fabric 4/4, wool 2/2` after — courts plan second-stage rows from
  the opening)
- the `town_level` probe on today's main — forcing the pre-#798 reading
  restores partial motion (5 province changes, England 27 Old World) but no
  resolution; the famine gates that (#807)
- the withdrawn candidate — pricing the yard's `navy.build` claim at its reach
  changed nothing; the launch path is not the binding floor

This page collects the fix's own runs.

## Expected

#603's motion gate restored on main — province counts still moving after
t50 — at or above the committed ai-bench baseline (1875.06, funded 88.32),
with #798's second-stage rows still opening for the courts that plan them.
