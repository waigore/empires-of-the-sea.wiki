# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A number from nowhere is a rule unmet:** name the wait, the rate, the flank.
- **A receipt is a line too:** name the studies the purse will not pay
  ([DR-20261119-01](dr-20261119-01)).
- **A purse in debt is not empty:** print the balance.
- **A boycott is a bar:** name the barred deal.
- **Answering a consent ends the turn.**
- **An observer has no plate:** a fight the trace omits is unseen.
- **A list of refusals says nothing:** say the wait.
- **A line with no men fights no more.**
- **One type reads one wing:** seat horse and foot.
- **An armed confirm dies with the face it named.**
- **A yard with no fleet has no dossier to redraw.**
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).
- **A realm's rolls are not one purse:** name the chart a line spends.

## Harness inventory

`playtests/`: treasury and market (`treasury`, `college_debt`, `college_batch`,
`market_*`); raise sheets (`field_train`, `fleet_yard_batch`, `raise_line`);
fleet, port, save, wall, voyage (`naval*`, `capital_move`, `persistence*`,
`siege`, `voyage_grounds`); colony and terms (`colony`, `trade_terms`,
`boycott_block`); observer and endings (`observer_*`, `overseas_invasion`,
`campaign_end`, `defeat`); crews and battles (`fleet_split_combine`,
`civilian_pick`, `quick_battle`, `combat_chain`, `battle_sim`).

## Coverage gaps

- Observer: the feed's window is a row budget (DR-17-12).
- Simulator and plate at handset size ([DR-20261117-14](dr-20261117-14)).
- The college on a handset: two studies and the press leave its lists 60
  points at 914x411 (171 bare) and 27 at 720x360; `test_mobile_layout` passes
  because the panel fits by shrinking them.
- The port coast lists every ground — 32 rows at the seat — but the list is a
  window of whole rows (DR-20261119-03).
