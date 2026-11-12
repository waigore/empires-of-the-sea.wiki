# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map (0 events); drive headless.
- **A dossier order reads the layer's selection:** press it only after `army_layer.select`.
- **A price is named where it is paid:** a sale, a call to arms, a spy, a pitched train.
- **A standing effect names its source:** a fed ward's 55% is not the tents' 40%.
- **Equipment can change standards in a combine;** name the tents or the dossier loses them.
- **A fought capture is a capture:** name the province lost.
- **A purse figure is a view:** repaint it on a tier, a study's start, stop and re-fund.
- **The auction settles after the promise:** name the orders it carries.
- **A headless drive must press Continue:** `skip()` leaves the plate holding input.
- **State is not screen:** read the dossier, not the yard; a boarding repaints both.
- **A plate covers the court:** despatches under it expire unread.
- Hover hints vanish on touch; a tap needs a toast.
- **An advanced save round-trips:** study, estate, purse, plan.

## Harness inventory

- `playtest_treasury` — chip, promise, auction receipt, college gold
- `playtest_field_train` — train pitch, rest, ward, rations, split/combine, save
- `playtest_beachhead`, `playtest_naval` — site deaths, sortie, blockade, port
- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, screen, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, call to arms
- `playtest_persistence`, `playtest_persistence_advanced` — slots, endings, advanced save/load
- `playtest_capital_move` — seat lost, court moved, defeat plate, save

## Coverage gaps / next targets

- Rival trains: a mauled rival field army at home
- College debt floor when the purse goes under
- Save during a pending consent decision

Closed: sea-zone names now follow the chart's geography, not the pool's order
([DR-20261113-07](dr-20261113-07)).
