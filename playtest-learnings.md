# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A turn that advances is not a game that plays:** read armies and provinces.
- **A number from nowhere is a rule unmet:** name the wait and the close.
- **A receipt that does not multiply names a rate:** a taxed sale prints `(exports N%)`.
- **An empty purse is one budget:** army 1,000, market 500, research 0.
- **A price without a stake is a trap:** Join Empire on a Tribe buys no province.
- **A colony is bought once:** the last link must close the chain, or the court sells it again.
- **The herald's ladder is not the rule's words:** the sheet's "Friendly" starts at 80; the gate is 51.
- **A dossier order needs `army_layer.select`;** a plate needs Continue.
- **State is not screen:** read the dossier, not the yard.
- **A wall is bought before it is fought:** level, guns, the plate's wall.
- **Only a Great Power storms a crown:** a minor nation's army never attacks.
- **Answering a consent finishes the turn:** re-read the calendar before pressing again.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- purse, floor — `playtest_treasury`, `playtest_college_debt`
- train, port, sighted strength — `playtest_field_train`, `playtest_naval`, `playtest_naval_intel`
- seat lost, save — `playtest_capital_move`, `playtest_persistence*`
- wall, battery, gates — `playtest_siege`
- colony chain, boycott — `playtest_colony`
- favoured fill, trade terms — `playtest_trade_terms`
- all-AI observer — `tools/ai_vs_ai.gd`

## Coverage gaps / next targets

- **No army reaches the New World** while a border war stands.
- **The herald ladder and the rule's level words** disagree at Join Empire's gate (unfixed).
- Banking's -1,000 floor (both techs).
- **No drive reads a rival's siege** in observer mode.
- **A boycott's blocked deal is unread:** the wiki forbids a colony Tribe's deal with the boycotted crown, but the product publishes price terms only.
