# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A number from nowhere is a rule unmet:** name the wait.
- **A purse in debt is not empty:** print the balance.
- **A receipt that does not multiply names a rate:** `(exports N%)`.
- **An ask is a promise:** a row that keeps its published price is a turn behind.
- **A batch is a promise:** read the press at its cap.
- **A boycott is a bar, not a price:** name the barred deal.
- **A colony is bought once:** the chain reads finished.
- **The herald's ladder is not the rule:** "Friendly" is 80, the gate 51.
- **Answering a consent ends the turn:** re-read the calendar.
- **Every ending is a turn:** each files a sheet.
- **A struck record names no one:** drop a fallen crown's dealings after its sheet.
- **An observer has no plate:** a fight the trace omits is unseen.
- Hover hints vanish on touch; a tap needs a toast.
- **A tech no start reaches is seated:** Banking's floor needs unlocking.

## Harness inventory

- floors, receipts, batch — `playtest_treasury`, `playtest_college_debt` (0/−500/−1,000 + MARKET tab), `playtest_market_receipt`, `playtest_market_batch`
- train, port, seat, save, wall — `playtest_field_train`, `playtest_naval*`, `playtest_capital_move`, `playtest_persistence*`, `playtest_siege`
- colony, terms, boycott — `playtest_colony`, `playtest_trade_terms`, `playtest_boycott_block`
- observer, expedition, endings — `tools/ai_vs_ai.gd`, `playtest_observer_siege`, `playtest_overseas_invasion`, `playtest_campaign_end`, `playtest_defeat`

## Coverage gaps / next targets

- Observer cannot inspect a province: no fort level, no sheet.
- Panel feed keeps 12 lines; a busy turn's first rows are unread.
- A boycott's terms on the issuer's page; a court owing more than a turn's income.
