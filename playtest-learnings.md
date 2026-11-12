# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map (0 events); drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`, so a defaulted read hides.
- **A consent prompt is a negotiation beat:** a face, a word, its price — and its `negotiation/proposal_<kind>` key.
- **The word names the treaty on the table,** not the stage beside.
- **A waiting offer survives a save:** same court, same crown, the answer lands.
- **A dossier order needs `army_layer.select`;** a plate needs Continue.
- **A price is named where it is paid:** a sale, a call, a spy, a train, a pact.
- **A standing effect names its source:** a fed ward's 55% is not the tents' 40%.
- **A fought capture is a capture:** name the province.
- **A purse figure is a view:** repaint on a tier or study; the auction settles after its promise.
- **State is not screen:** read the dossier, not the yard.
- **A plate covers the court:** despatches under it expire unread.
- Hover hints vanish on touch; a tap needs a toast.
- **An advanced save round-trips:** study, estate, purse, plan.

## Harness inventory

- `playtest_court_proposal` — proposal answers, offer saved, call after load
- `playtest_treasury` — chip, promise, auction
- `playtest_field_train` — pitch, rest, ward, combine
- `playtest_beachhead`, `playtest_naval` — site deaths, sortie, port
- `playtest_new_world`, `playtest_quick_battle`, `playtest_combat_chain` — New World, battles
- `playtest_espionage`, `playtest_ai_spycraft` — spy, share, catches
- `playtest_province_dev`, `playtest_allied_defence` — estates, roads, calls
- `playtest_persistence`, `playtest_persistence_advanced` — slots, endings, save
- `playtest_capital_move` — seat lost, defeat plate

## Coverage gaps / next targets

- Rival trains: a mauled rival army at home
- College debt floor when the purse sinks
- The court's own pact order names no rate; the banner does
