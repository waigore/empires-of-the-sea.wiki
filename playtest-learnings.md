# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A beaten host stands where it fought:** name its ground and the walk
  home — no hull helps a land army.
- **A share arrives without a buy:** a deed pays in a turn the crown stages
  nothing, so the clearing names the rival and the good, not only the sum.
- **A right is named on the fill it won** ([DR-20261118-05](dr-20261118-05)).
- **A medal is earned once:** print the count the award made.
- **A price is a promise:** hold a printed chance to the roll behind it.
- **A purse in debt is not empty:** print it.
- **A boycott is a bar:** name the bar.
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **A record's shape is the rule:** an occupation carries no losses.
- **A control the rules never read is a lie** ([DR-20261118-18](dr-20261118-18)).
- **Answering a consent ends the turn.**
- **A private read one node too high is a silent pass:** the offers box lives on
  the plate, not the page.
- **`forge_playtest` drops `addons/gameforge/` and a report dir:** unmapped
  paths make `select_impacted_tests` print ALL — remove them first.

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`, `deed_share`), raises (`field_train`, `raise_line`), fleet and port
(`naval*`, `station_*`, `persistence*`), colonies and courts (`colony`,
`boycott_block`), observer and endings (`observer_*`, `campaign_end`, `defeat`),
battles (`quick_battle`, `battle_sim`, `routed_host`) and the crown's command
(`command`: pool, cap road, battles, four attacks and a defence).

## Coverage gaps

None open. Next hard-to-reach: a land war on the New World chart — armies
that never share a chart with the seat.
