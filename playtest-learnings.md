# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A station's words read the water, not the stack:** a fanned hull rides no
  stack, so her place is the station's, and only the hulls the chart draws are
  counted ([DR-20261119-08](dr-20261119-08)).
- **A record's shape is the rule:** an occupation carries no losses.
- **A number from nowhere is a rule unmet:** name the wait, rate, flank.
- **A receipt names every line it spends:** the press, the purse, the studies
  that wait ([DR-20261119-01](dr-20261119-01)).
- **A purse in debt is not empty:** print it.
- **A boycott is a bar:** name the barred deal.
- **Answering a consent ends the turn.**
- **An observer has no plate:** a fight the trace omits is unseen.
- **One type reads one wing:** seat horse and foot.
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).
- **A realm's rolls are not one purse:** name the chart a line spends.
- **A long list is a window:** the seat's 32 grounds ride whole rows.
- **A merge is a reading:** a squadron folded away leaves the chart, and the
  squadron she joined flies her hulls
  ([DR-20261119-17](dr-20261119-17)).

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`), raises (`field_train`, `raise_line`), fleet and port (`naval*`,
`home_fleet`, `station_fan`, `siege`, `persistence*`), colonies and courts
(`colony`, `trade_terms`, `boycott_block`, `join_empire`), observer and endings
(`observer_*`, `campaign_end`, `defeat`), crews and battles (`civilian_pick`,
`quick_battle`, `battle_sim`).

## Coverage gaps

None open. The fan after a turn's work — a captured port sorting a squadron into
a water that already holds two of hers, and a Join Home merge into a moored pair
— is read on the chart and pinned by tests since
[DR-20261119-17](dr-20261119-17).
