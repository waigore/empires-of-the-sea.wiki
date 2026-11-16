# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen, and a turn that advances is not a game:** read the dossier and the armies.
- **A number from nowhere is a rule unmet:** name the wait.
- **A purse in debt is not an empty purse:** print the balance, not `max(0, treasury)`.
- **A receipt that does not multiply names a rate:** a taxed sale prints `(exports N%)`.
- **An ask is a promise:** a row that keeps its published price is a turn behind.
- **A batch is a promise the row must keep:** read the press at its cap.
- **A boycott is a bar, not a price:** name the deals it stops.
- **A colony is bought once:** the chain reads finished.
- **The herald's ladder is not the rule:** "Friendly" is 80; the gate is 51.
- **Answering a consent finishes the turn:** re-read the calendar.
- **Every ending is a turn:** each files a sheet.
- **A struck record names no one:** drop a fallen crown's dealings after its sheet.
- Hover hints vanish on touch; a tap needs a toast.
- **A tech no start reaches is seated, not walked:** Banking's floor reads by unlocking it.

## Harness inventory

- floors, receipts, batch — `playtest_treasury`, `playtest_college_debt` (0/−500/−1,000 + MARKET tab in debt), `playtest_market_receipt`, `playtest_market_batch`
- train, port, seat, save, wall — `playtest_field_train`, `playtest_naval*`, `playtest_capital_move`, `playtest_persistence*`, `playtest_siege`
- colony, terms, boycott — `playtest_colony`, `playtest_trade_terms`, `playtest_boycott_block`
- observer, expedition, endings — `tools/ai_vs_ai.gd`, `playtest_overseas_invasion`, `playtest_campaign_end`, `playtest_defeat`

## Coverage gaps / next targets

- A rival siege in observer mode; a boycott's 10% terms on the issuer's page; a court owing more than a turn's income.
