# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Per-turn passes read rules state, not the view:** `visibility_by_region` is truth; the view only repaints.
- **Loss fields name the side that lost:** `defender_lost` is damage done.
- **A sea despatch reports both sides' dead:** the winner spends hulls too.
- **Hull names die with the hull:** snapshot them before any loss pass.
- **State is not screen:** read the dossier, not the yard.
- **A boarding repaints both dossiers:** army and fleet.
- **A Quick Battle report's `plan` is the attacker's**; the defender's is `defender_plan`.
- **A plate covers the court:** despatches raised under it expire unread.
- **The rules mint armies the layer never saw:** a prune-only layer strands them.
- **A share spent is not a share shown:** clear-on-use must survive repainting.
- **A crown link is live state:** read `LandConnectivity.province_link`, not `road_paths`.
- **Name the price:** a call to arms carries both costs; a spy taken costs 8 relations.
- **Name the odds at the order:** 5%/10% for a screen that spends a spy worth +15% RP.
- Advanced starts give a tech list per court; a spy share needs a rival ledger.
- Hover hints vanish on touch: a tap needs a toast.

## Harness inventory

- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles, chains
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, screen, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, call to arms
- `playtest_naval` — sortie, blockade, sea battle, troops, port
- `test_mobile_layout`, fixtures — geometry, worlds

## Coverage gaps / next targets

- Beachhead / overseas invasion chain
- Mid-game treasury; save/load into advanced states
- Tablet portrait menus
- Defection volume (11 spies/40 turns) — design, not defect
