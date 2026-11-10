# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Per-turn passes belong to rules state, not the view:** `visibility_by_region` is truth; `play.visibility` only repaints.
- **Loss fields name the side that lost:** `defender_lost` is damage done.
- **A Quick Battle report's `plan` is the attacker's**; a defender's is `defender_plan`.
- **A plate covers the court:** despatches raised under it expire unread.
- **The rules mint armies the layer never saw:** a prune-only layer strands them.
- **A share spent is not a share shown:** clear-on-use must survive repainting.
- **A crown link is live state, not setup data:** read `LandConnectivity.province_link`, not `road_paths`.
- **Name the price of every consequence:** a call to arms carries both costs; a spy taken costs 8 relations.
- **Name the odds at the order:** 5%/10% for a screen that spends a spy worth +15% RP.
- **Name courts by possessive;** "a England spy" was hard-coded.
- A dossier promises only what the standing buys.
- Advanced starts give a tech list per court; a spy share needs a rival ledger.
- Hover hints are invisible on touch: a tap needs a toast.
- Phone budget ~411 points; pin action rows — scrolls miss drags.
- Android back reaches every node: defer swaps a frame.

## Harness inventory

- `tests/playtest_new_world.gd` — New World loop
- `tests/playtest_quick_battle.gd` — attack, siege, defend
- `tests/playtest_combat_chain.gd` — chain, capture, AI turn
- `tests/playtest_espionage.gd` — turn-100 spy, share, screen
- `tests/playtest_ai_spycraft.gd` — rival spies, catches, chronicle
- `tests/playtest_province_dev.gd` — estate, road, mine, town
- `tests/playtest_allied_defence.gd` — call to arms, join
- `test_mobile_layout.gd`, `map_fixture.gd`, `civilian_fixture.gd` — geometry, worlds

## Coverage gaps / next targets

- Mid-game treasury edges; save/load into advanced states
- Tablet portrait menus
- Defection volume (11 spies in 40 turns) — design, not defect
