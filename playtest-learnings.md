# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A tier rewrites every purse after the HUD is built:** repaint the chip.
- **The auction is not in the per-turn figure:** name the orders that settle after.
- **A receipt names ducats:** say what a sale paid; give the overseas share a line.
- **A study moves the purse:** repaint the per-turn figure on start, stop, re-fund.
- **A held site is note plus stake:** the hint names the cost.
- **A headless drive must press Continue:** `skip()` leaves the plate holding input.
- **The marker has three deaths:** unused, sailed away, peace made.
- **Per-turn passes read rules state, not the view.**
- **Loss fields name the side that lost;** a sea despatch names both dead.
- **Hull names die with the hull:** snapshot them first.
- **State is not screen:** read the dossier, not the yard; a boarding repaints both.
- **A plate covers the court:** despatches under it expire unread.
- **Name the price:** a call to arms carries both costs; a spy costs 8.
- Hover hints vanish on touch; a tap needs a toast.
- **An advanced save round-trips:** study slot and RP, estate level, purse, plan.
- **Read the label the panel prints;** a drive's remembered prefix drifts.

## Harness inventory

- `playtest_treasury` — chip, promise, auction receipt, college gold
- `playtest_beachhead`, `playtest_naval` — site deaths, sortie, blockade, port
- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, screen, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, call to arms
- `playtest_persistence`, `playtest_persistence_advanced` — slots, endings, advanced save/load

## Coverage gaps / next targets

- College debt floor when the purse goes under
- One-regiment landings are throwaways
- Save during a pending consent decision
