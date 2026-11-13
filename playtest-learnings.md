# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`, so a defaulted read hides.
- **A turn that advances is not a game that plays:** read armies and provinces.
- **An empty purse is one budget:** army 1,000, market 500, research 0 — a court that pays a study loses its muster.
- **The Old World is subsistence:** riches are New World, so a court with no colony has no income.
- **An observer has no sixth court:** an adapter skipping `player_faction` must read `observer_mode`.
- **A crossing is silent:** colonisation is in no trace, so the feed says "no orders".
- **A consent prompt is a negotiation beat:** face, word, price, key.
- **A waiting offer survives a save:** same court, same crown, the answer lands.
- **A dossier order needs `army_layer.select`;** a plate needs Continue.
- **A price is named where it is paid.**
- **A starved study names its floor** and tech.
- **A standing effect names its source:** a fed ward's 55% is not the tents' 40%.
- **A purse figure is a view;** the auction settles after.
- **State is not screen:** read the dossier, not the yard.
- **A plate covers the court:** despatches under it expire unread.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- `playtest_treasury`, `playtest_college_debt` — purse, floor
- `playtest_field_train`, `playtest_naval` — train, port
- `playtest_capital_move`, `playtest_persistence*` — seat lost, save
- `tools/ai_vs_ai.gd` — 100-turn all-AI observer

## Coverage gaps / next targets

- **No army reaches the New World** while a border war stands: no income, no rebuild.
- **War and study compete:** a court at war keeps its war chest; peace releases research.
- Banking's -1,000 floor (both techs)
