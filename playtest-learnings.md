# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A turn that advances is not a game that plays:** read armies and provinces.
- **A fleet id is not a squadron:** ids are minted per roster.
- **A number from nowhere is a rule unmet:** name the wait and the close.
- **An empty purse is one budget:** army 1,000, market 500, research 0.
- **The Old World is subsistence:** riches are New World.
- **An observer has no sixth court:** read `observer_mode`, not `player_faction`.
- **A consent prompt is a negotiation beat:** face, word, price, key.
- **A dossier order needs `army_layer.select`;** a plate needs Continue.
- **A price is named where it is paid.**
- **State is not screen:** read the dossier, not the yard.
- **A wall is bought before it is fought:** the order names its level, the despatch its guns, the plate opens on the wall.
- **A repelled storm can still drop a wall:** the last gun silenced costs a level.
- **Only a Great Power storms a crown:** a minor nation's army never attacks.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- purse, floor — `playtest_treasury`, `playtest_college_debt`
- train, port, sighted strength — `playtest_field_train`, `playtest_naval`, `playtest_naval_intel`
- seat lost, save — `playtest_capital_move`, `playtest_persistence*`
- wall, battery, gates — `playtest_siege`
- all-AI observer — `tools/ai_vs_ai.gd`

## Coverage gaps / next targets

- **No army reaches the New World** while a border war stands.
- **War and study compete:** a court at war keeps its war chest.
- Banking's -1,000 floor (both techs).
- **No drive reads a rival's siege** in observer mode.
