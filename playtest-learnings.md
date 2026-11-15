# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A turn that advances is not a game that plays:** read armies.
- **A number from nowhere is a rule unmet:** name the wait.
- **A receipt that does not multiply names a rate:** a taxed sale prints `(exports N%)`.
- **An ask is a promise:** a row that keeps its published price is a turn behind.
- **A batch is a promise the row must keep:** read the press at the cap and the price the clearing charges.
- **A boycott is a bar, not a price:** name the deals it stops; a barred bid fills from the pool.
- **A colony is bought once:** the chain reads finished; Join Empire buys no province.
- **The herald's ladder is not the rule:** "Friendly" is 80; the gate is 51.
- **State is not screen:** read the dossier, not the yard.
- **Only a Great Power storms a crown:** a minor never attacks.
- **Answering a consent finishes the turn:** re-read the calendar.
- **Every ending is a turn:** victory, calendar and defeat each file a sheet.
- **A struck record names no one:** drop a fallen crown's dealings after its sheet.
- Hover hints vanish on touch; a tap needs a toast.

## Harness inventory

- purse, floor, receipts, batch — `playtest_treasury`, `playtest_college_debt`, `playtest_market_receipt`, `playtest_market_batch`
- train, port, seat, save, wall — `playtest_field_train`, `playtest_naval*`, `playtest_capital_move`, `playtest_persistence*`, `playtest_siege`
- colony chain, terms, boycott bar — `playtest_colony`, `playtest_trade_terms`, `playtest_boycott_block`
- observer, expedition, endings — `tools/ai_vs_ai.gd`, `playtest_overseas_invasion`, `playtest_campaign_end`, `playtest_defeat`

## Coverage gaps / next targets

- Banking's -1,000 floor; a rival siege in observer mode; a boycott's 10% terms on the issuer's page.
