# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A turn that advances is not a game that plays:** read armies and provinces.
- **A fleet id is not a squadron:** ids are minted per roster.
- **A chart switch is a view, not a voyage:** a watch survives looking away.
- **A number from nowhere is a rule unmet:** name the wait and the close.
- **An empty purse is one budget:** army 1,000, market 500, research 0.
- **The Old World is subsistence:** riches are New World.
- **An observer has no sixth court:** read `observer_mode`, not `player_faction`.
- **A crossing is silent:** colonisation is in no trace.
- **A consent prompt is a negotiation beat:** face, word, price, key.
- **A waiting offer survives a save.**
- **A dossier order needs `army_layer.select`;** a plate needs Continue.
- **A price is named where it is paid.**
- **A starved study names its floor** and tech.
- **A standing effect names its source:** a ward's 55% is not the tents' 40%.
- **A purse figure is a view;** the auction settles after.
- **State is not screen:** read the dossier, not the yard.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- `playtest_treasury`, `playtest_college_debt` — purse, floor
- `playtest_field_train`, `playtest_naval`, `playtest_naval_intel` — train, port, sighted strength
- `playtest_capital_move`, `playtest_persistence*` — seat lost, save
- `tools/ai_vs_ai.gd` — 100-turn all-AI observer

## Coverage gaps / next targets

- **No army reaches the New World** while a border war stands.
- **War and study compete:** a court at war keeps its war chest.
- Banking's -1,000 floor (both techs)
