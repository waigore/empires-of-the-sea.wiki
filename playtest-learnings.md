# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A number from nowhere is a rule unmet:** name the wait, the rate, the flank.
- **A purse in debt is not empty:** print the balance.
- **A boycott is a bar, not a price:** name the barred deal.
- **Answering a consent ends the turn.**
- **A struck record names no one.**
- **An observer has no plate:** a fight the trace omits is unseen.
- **A list of refusals says nothing:** say the wait.
- **A line with no men fights no more.**
- **One type reads one wing:** seat horse and foot.
- **An armed confirm dies with the face it named.**
- **A yard with no fleet has no dossier to redraw.**
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).
- **A realm's rolls are not one purse:** a line that spends two charts' crews
  promises an order the press refuses.
- **A press that names the ground names no crew:** with two kinds aboard the
  first able one steps off — name the kind, and print the tile the chart allows
  ([DR-20261118-23](dr-20261118-23)).

## Harness inventory

`playtests/`: market and treasury (`treasury`, `college_debt`, `market_*`);
raise sheets (`field_train`, `fleet_yard_batch`, `raise_line`); fleet, port,
seat, save, wall, voyage (`naval*`, `capital_move`, `persistence*`, `siege`,
`voyage_grounds`); colony and terms (`colony`, `trade_terms`, `boycott_block`);
observer and endings (`observer_*`, `overseas_invasion`, `campaign_end`,
`defeat`); crews and battles (`fleet_split_combine`, `civilian_pick`,
`quick_battle`, `combat_chain`, `battle_sim`).

## Coverage gaps

- Observer: the feed's window is a row budget (DR-17-12).
- Simulator and plate at handset size ([DR-20261117-14](dr-20261117-14)).
- The port coast lists every legal ground — 32 rows at the seat.
