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
- **A list of refusals says nothing:** say the wait.
- **A line with no men fights no more:** it spends no points.
- **One type reads one wing:** seat horse and foot, and the sibling sheet.
- **An armed confirm dies with the face it named:** a redraw forgets the arm.
- **A yard with no fleet has no dossier to redraw:** re-read its own rows.
- **A control the rules never read is a lie:** the sandbox's seed dial moved
  nothing a lone attacker's fight could feel, while the battery's line and the
  chevrons — which the siege does read — had no dial at all; the rail now sets
  only the levers the resolver reads ([DR-20261118-18](dr-20261118-18)).
- **A realm's rolls are not one purse:** a line that spends two charts' crews promises an order the press refuses.

## Harness inventory

Under `playtests/`: treasury and market (`treasury`, `college_debt`,
`market_receipt`, `market_batch`); raise sheets (`field_train`,
`fleet_yard_batch`, `raise_line`); fleet, port, seat, save, wall (`naval*`,
`capital_move`, `persistence*`, `siege`); colony, terms, boycott (`colony`,
`trade_terms`, `boycott_block`); observer and endings (`tools/ai_vs_ai.gd`,
`observer_siege`, `observer_feed`, `overseas_invasion`, `campaign_end`,
`defeat`); fleets and crews (`fleet_split_combine`, `civilian_pick`); battles
(`quick_battle`, `combat_chain`, `battle_sim`).

## Coverage gaps / next targets

- Observer: the feed's window is a row budget (DR-17-12).
- Simulator and plate read at handset size ([DR-20261117-14](dr-20261117-14)).
- The armed confirm names the view's count, the line the walk's.
