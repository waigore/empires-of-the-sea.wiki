# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A record's shape is the rule:** an occupation carries no losses, so a
  casualty line invents a fight.
- **A number from nowhere is a rule unmet:** name the wait, rate, flank.
- **A receipt is a line too:** name the studies the purse will not pay
  ([DR-20261119-01](dr-20261119-01)).
- **A purse in debt is not empty:** print it.
- **A boycott is a bar:** name the barred deal.
- **Answering a consent ends the turn.**
- **An observer has no plate:** a fight the trace omits is unseen.
- **One type reads one wing:** seat horse and foot.
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).
- **A realm's rolls are not one purse:** name the chart a line spends.
- **A long list is a window:** the seat's 32 grounds ride whole rows.
- **A won line names its own dead:** the beaten loss is not the price
  ([DR-20261119-07](dr-20261119-07)).
- **A reserve is not on the wall:** a bow kept behind the line fires no shot from
  it, and a wall of pikes still sallies ([PR #1052](https://github.com/waigore/empires-of-the-sea/pull/1052)).
- **A promise of silence is a lie:** the world's page prints what you follow.

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`), raises (`field_train`, `fleet_yard_batch`, `raise_line`), fleet
and port (`naval*`, `capital_move`, `persistence*`, `siege`,
`voyage_grounds`), colonies (`colony`, `trade_terms`, `boycott_block`),
observer and endings (`observer_*`, `overseas_invasion`, `campaign_end`,
`defeat`), crews and battles (`fleet_split_combine`, `civilian_pick`,
`quick_battle`, `combat_chain`, `battle_sim`).

## Coverage gaps

None open. Closed since:

- The sheet's modal-versus-soft-plate disagreement — the page now publishes the
  full-screen sheet ([DR-20261119-10](dr-20261119-10)).
- The battle plate at handset size ([DR-20261117-14](dr-20261117-14)).
- The college on a handset: its queue keeps a window of whole rows and the lists
  keep their floor at 720x360 ([DR-20261119-02](dr-20261119-02)).
