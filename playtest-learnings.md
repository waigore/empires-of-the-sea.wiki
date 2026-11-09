# Playtest Learnings

Durable summary (≤ 300 words), rewritten each run; diary holds history.

## Lessons

- Prefer hard-to-reach and rare branches over title-screen smoke. This pass: the Quick Battle plate with the *player defending*.
- GameForge `forge_playtest` cannot drive this turn-based map: its Godot bot reports "Nothing happens" and injects `addons/gameforge/` plus `playtests/` — delete both.
- **Per-turn passes belong to rules state, not the view.** `visibility_by_region` is the truth; `play.visibility` is only what the fog texture repaints.
- **An action's loss fields name the side that lost, not the side that acted:** `defender_lost` is what an attacker inflicted, `attacker_lost` the actor's own cost. Presentation that picks by actor prints enemy casualties as yours.
- **A Quick Battle report's `plan` is the attacker's**; when the player defends, their stance is `defender_plan`. "Your plan" UI must choose by `player_faction`.
- Give rules gates an inert default, then plumb the real model from the `MapPlay*` helper.
- Hover hints are invisible on touch: a tap that opens nothing needs a toast.
- Phone budget ~411 points tall; pages compact, never scroll. A ScrollContainer never sees a drag starting on a button — pin action rows.
- Android back reaches every node; defer page swaps one idle frame.

## Harness inventory

- New World loop → `tests/playtest_new_world.gd`, one line per step.
- Quick Battle (attacking field battle, siege with battery, player defending) → `tests/playtest_quick_battle.gd`, prints every despatch line the plate shows.
- Menu/setup/load/pause phone geometry → `tests/test_mobile_layout.gd`.
- Shared small world → `tests/map_fixture.gd` (snapshot/restore).
- Civilian rules map → `tests/civilian_fixture.gd`.

## Coverage gaps / next targets

- Player-defends battles over a full AI turn (capital loss, retreat)
- Multi-attacker chain and garrison recovery in Quick Battle
- Mid-game economy / treasury edge cases
- Save/load round-trips into advanced states; tablet portrait menus