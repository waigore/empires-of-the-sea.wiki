# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A number from nowhere is a rule unmet:** name the wait, the rate, the flank.
- **A purse in debt is not empty:** print the balance.
- **A boycott is a bar, not a price:** name the barred deal.
- **Answering a consent ends the turn:** re-read the calendar.
- **A struck record names no one:** drop a fallen crown's dealings.
- **An observer has no plate:** a fight the trace omits is unseen.
- **A pick that names no ground is advice for a tile you cannot find.**
- **A sheet over a list of refusals says nothing:** say the wait.
- **A break names the line it broke:** the enemy's wing, or its own.
- **A line with no men fights no more:** an emptied side spends no points.
- **A harness that seats one type reads one wing:** seat horse and foot.

## Harness inventory

Under `playtests/`:

- treasury, receipts, batch — `treasury`, `college_debt`, `market_receipt`, `market_batch`
- train, port, seat, save, wall — `field_train`, `naval*`, `capital_move`, `persistence*`, `siege`
- colony, terms, boycott — `colony`, `trade_terms`, `boycott_block`
- observer, endings — `tools/ai_vs_ai.gd`, `observer_siege`, `observer_feed`, `overseas_invasion`, `campaign_end`, `defeat`
- fleets, crews — `fleet_split_combine`, `civilian_pick`
- battles — `quick_battle` (field, horse-and-foot, siege, defence), `combat_chain`

## Coverage gaps / next targets

- Observer: the feed's window is a row budget (DR-17-12); battle plates stay
  the trace's.
- A boycott's terms sit with the issuer; a debt past a turn's income.
- Battle Simulator shares `QuickBattleCopy` and has no drive of its own.
- Pick family closed ([DR-20261117-10](dr-20261117-10)).
- Simulator and battle plate read at handset size ([DR-20261117-14](dr-20261117-14));
  next: none named.