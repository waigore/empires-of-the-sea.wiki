# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A held site is note plus stake:** the mission block names the beachhead, so the hint under it must say what the site costs (one turn), never repeat it.
- **A headless drive must press Continue:** `skip()` ends the battle animation but the plate keeps input until Continue, so the calendar stays shut.
- **The marker has three deaths:** unused at the end of the ready turn, sailed away, and peace made. Play all three.
- **Per-turn passes read rules state, not the view:** `visibility_by_region` is truth; the view only repaints.
- **Loss fields name the side that lost:** `defender_lost` is damage done.
- **A sea despatch reports both sides' dead:** the winner spends hulls too.
- **Hull names die with the hull:** snapshot them before any loss pass.
- **State is not screen:** read the dossier, not the yard.
- **A boarding repaints both dossiers:** army and fleet.
- **A plate covers the court:** despatches raised under it expire unread.
- **A share spent is not a share shown:** clear-on-use must survive repainting.
- **Name the price:** a call to arms carries both costs; a spy taken costs 8 relations.
- Hover hints vanish on touch: a tap needs a toast.

## Harness inventory

- `playtest_beachhead`, `playtest_naval` — mark/land/site deaths; sortie, blockade, sea battle, port
- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles, chains
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, screen, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, call to arms

## Coverage gaps / next targets

- Mid-game treasury; save/load into advanced states
- Defection volume (11 spies/40 turns) — design, not defect
- A dossier keeps stale Mark rows after a mid-turn peace until reselect
- One-regiment landings are throwaways: the garrison wins
