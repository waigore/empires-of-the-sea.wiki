# Playtest Learnings

Durable summary for the **free-playtest-agent** (≤ 300 words). Read every run; rewrite in place — diary holds history.

## Lessons

- Prefer hard-to-reach mid/late-game and rare branches over title-screen smoke.
- GameForge `forge_playtest` cannot drive this turn-based map: its Godot bot reports "Nothing happens" and injects `addons/gameforge/` plus `playtests/` into the repo — delete both before committing.
- **Per-turn passes belong to rules state, not the view.** `visibility_by_region` is the truth; `play.visibility` is only what the fog texture repaints. A pass that reads the shown region lets knowledge leak by switching maps.
- Give rules gates an inert default (`visibility = null`) so fixtures and AI call sites keep working, then plumb the real model from the `MapPlay*` helper.
- Hover-only hints are invisible on touch: a tap that opens nothing needs a toast.
- Phone budget ~411 points tall; pages must compact, not scroll. A ScrollContainer never sees a drag that starts on a button — pin action rows.
- Android back reaches every node; defer page swaps one idle frame.

## Harness inventory

- New World loop (board → Passage → landfall → consulate → survey → prospect) → `tests/playtest_new_world.gd`, one printed line per step.
- Menu/setup/load/pause phone geometry → `tests/test_mobile_layout.gd`.
- Shared small world for MapScreen suites → `tests/map_fixture.gd` (`attach_screen`, snapshot/restore).
- Civilian rules map with two adjacent provinces → `tests/civilian_fixture.gd`.

## Coverage gaps / next targets

- Consulate/overture cost for tribal exploration against the early treasury
- Late-phase combat and boarding paths
- Mid-game economy / treasury edge cases
- Save/load round-trips into advanced states; tablet portrait menus
