# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A plate's own line is the one the cap can spend;** the court's news must survive it.
- **A fought capture is a capture:** the sheet names the province lost, not the field held.
- **A tier rewrites every purse after the HUD is built:** repaint the chip.
- **The auction is not in the per-turn figure:** name the orders that settle after.
- **A receipt names ducats:** say what a sale paid; give the overseas share a line.
- **A study moves the purse:** repaint the per-turn figure on start, stop, re-fund.
- **A headless drive must press Continue:** `skip()` leaves the plate holding input.
- **Per-turn passes read rules state, not the view.**
- **State is not screen:** read the dossier, not the yard; a boarding repaints both.
- **A plate covers the court:** despatches under it expire unread.
- **Name the price:** a call to arms carries both costs; a spy costs 8.
- Hover hints vanish on touch; a tap needs a toast.
- **An advanced save round-trips:** study, estate, purse, plan.

## Harness inventory

- `playtest_treasury` — chip, promise, auction receipt, college gold
- `playtest_beachhead`, `playtest_naval` — site deaths, sortie, blockade, port
- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, screen, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, call to arms
- `playtest_persistence`, `playtest_persistence_advanced` — slots, endings, advanced save/load
- `playtest_capital_move` — seat lost, court moved, defeat plate, save after defeat

## Coverage gaps / next targets

- College debt floor when the purse goes under
- One-regiment landings are throwaways
- Save during a pending consent decision
- Sea-zone names come from a fixed pool, not geography
