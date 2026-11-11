# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A tier rewrites every purse after the HUD is built:** repaint the chip there.
- **The auction is not in the per-turn figure:** name the orders that settle after it.
- **A receipt names ducats:** say what a sale paid; give the overseas share a line.
- **A study moves the purse:** repaint the per-turn figure on start, stop, re-fund.
- **A held site is note plus stake:** the hint says what it costs, not the note.
- **A headless drive must press Continue:** `skip()` leaves the plate holding input.
- **The marker has three deaths:** unused, sailed away, peace made.
- **Per-turn passes read rules state, not the view.**
- **Loss fields name the side that lost:** `defender_lost` is damage done.
- **A sea despatch reports both sides' dead.**
- **Hull names die with the hull:** snapshot them first.
- **State is not screen:** read the dossier, not the yard.
- **A boarding repaints both dossiers.**
- **A plate covers the court:** despatches under it expire unread.
- **A share spent is not a share shown.**
- **Name the price:** a call to arms carries both costs; a spy taken costs 8.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- `playtest_treasury` — chip, promise, auction receipt, college gold
- `playtest_beachhead`, `playtest_naval` — site deaths, sortie, blockade, sea battle, port
- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles, chains
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, screen, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, call to arms
- `playtest_persistence` — slots, endings, unreadable saves

## Coverage gaps / next targets

- Save/load into advanced states
- The college's debt floor when the purse goes under
- One-regiment landings are throwaways
