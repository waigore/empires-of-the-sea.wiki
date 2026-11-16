# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A number from nowhere is a rule unmet:** name the wait.
- **A purse in debt is not empty:** print the balance.
- **A receipt that does not multiply names its rate; an ask can lag a turn.**
- **A boycott is a bar, not a price:** name the barred deal.
- **The herald's ladder is not the rule:** "Friendly" is 80, the gate 51.
- **Answering a consent ends the turn:** re-read the calendar.
- **Every ending is a turn:** each files a sheet.
- **A struck record names no one:** drop a fallen crown's dealings after its sheet.
- **An observer has no plate:** a fight the trace omits is unseen.
- **Count the record against the feed:** 41 rows resolved, 12 printed — the war was never on screen.
- Hover hints vanish on touch; a tap needs a toast.
- **A tech no start reaches is seated:** Banking's floor needs unlocking.
- **A merge re-seats the troops:** a struck-off command leaves the army's pointer behind.

## Harness inventory

- treasury, receipts, batch — `playtest_treasury`, `playtest_college_debt`, `playtest_market_receipt`, `playtest_market_batch`
- train, port, seat, save, wall — `playtest_field_train`, `playtest_naval*`, `playtest_capital_move`, `playtest_persistence*`, `playtest_siege`
- colony, terms, boycott — `playtest_colony`, `playtest_trade_terms`, `playtest_boycott_block`
- observer, expedition, endings — `tools/ai_vs_ai.gd`, `playtest_observer_siege`, `playtest_observer_feed`, `playtest_overseas_invasion`, `playtest_campaign_end`, `playtest_defeat`
- split, combine, troops — `playtest_fleet_split_combine`

## Coverage gaps / next targets

- Observer cannot inspect a province: no fort level, no sheet.
- The feed keeps two turns; a third back reads nothing.
- A boycott's terms sit with the issuer; a debt past a turn's income.