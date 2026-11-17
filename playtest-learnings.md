# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A number from nowhere is a rule unmet:** name the wait.
- **A purse in debt is not empty:** print the balance.
- **A receipt that does not multiply names its rate.**
- **A boycott is a bar, not a price:** name the barred deal.
- **The herald's ladder is not the rule:** "Friendly" is 80, the gate 51.
- **Answering a consent ends the turn:** re-read the calendar.
- **Every ending is a turn:** each files a sheet.
- **A struck record names no one:** drop a fallen crown's dealings.
- **An observer has no plate:** a fight the trace omits is unseen.
- **Count the record against the feed:** 41 resolved, 12 printed.
- Hover hints vanish on touch: a tap needs a toast.
- **A pick that names no ground is advice for a tile you cannot find:** name it.
- **A sheet over a list of refusals says nothing:** say the wait.

## Harness inventory

Under `playtests/`:

- treasury, receipts, batch — `treasury`, `college_debt`, `market_receipt`, `market_batch`
- train, port, seat, save, wall — `field_train`, `naval*`, `capital_move`, `persistence*`, `siege`
- colony, terms, boycott — `colony`, `trade_terms`, `boycott_block`
- observer, expedition, endings — `tools/ai_vs_ai.gd`, `observer_siege`, `observer_feed`, `overseas_invasion`, `campaign_end`, `defeat`
- split, combine, troops — `fleet_split_combine`
- crews, estates, marches — `civilian_pick`

## Coverage gaps / next targets

- Observer gaps: no province sheet, and the feed keeps two turns.
- A boycott's terms sit with the issuer; a debt past a turn's income.
- The pick's door is live ([DR-20261117-09](dr-20261117-09)): a pick naming
  ground away from the crew carries one `Follow` press to the estates ledger or
  the province dossier. Next: a door for the railroad, whose pick names ground
  no surface can press.
