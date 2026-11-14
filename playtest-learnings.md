# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A turn that advances is not a game that plays:** read armies.
- **A number from nowhere is a rule unmet:** name the wait.
- **A receipt that does not multiply names a rate:** a taxed sale prints `(exports N%)`.
- **A price without a stake is a trap:** Join Empire on a Tribe buys no province.
- **A colony is bought once:** the chain must read finished.
- **The herald's ladder is not the rule:** "Friendly" starts at 80; the gate is 51.
- **State is not screen:** read the dossier, not the yard.
- **A wall is bought before it is fought:** level, guns, wall.
- **Only a Great Power storms a crown:** a minor never attacks.
- **A site is a shore, not a clock:** a lapsed beachhead names the loss.
- **Answering a consent finishes the turn:** re-read the calendar.
- **The turn that ends the age is still a turn:** its sheet is filed.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- purse, floor — `playtest_treasury`, `playtest_college_debt`
- train, port, seat, save — `playtest_field_train`, `playtest_naval*`, `playtest_capital_move`, `playtest_persistence*`
- wall, battery, gates — `playtest_siege`
- colony chain, boycott — `playtest_colony`
- favoured fill, terms — `playtest_trade_terms`
- all-AI observer — `tools/ai_vs_ai.gd`
- overseas expedition, landing gate — `playtest_overseas_invasion`
- the age's race, endings — `playtest_campaign_end`

## Coverage gaps / next targets

- Banking's -1,000 floor.
- The defeat plate is unread: no drive seats a fall.
- No drive reads a rival's siege in observer mode.
- **A boycott's blocked deal is unread:** the wiki bars a colony deal with the boycotted crown.
