# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A seat is one chart:** the chart on screen frames a colony, and a walk home
  from another chart reaches nothing — name the sea
  ([DR-20261122-07](dr-20261122-07)).
- **A chart flip is a test:** queue a hire, a muster and a launch at the seat,
  flip the chart, close the turn — all three must land at home.
- **State is not screen:** read the dossier, not the yard.
- **A beaten host stands where it fought:** name its ground and the walk home.
- **"This turn" must read the gate and the court's one order**
  ([DR-20261121-18](dr-20261121-18)).
- **A share arrives without a buy:** a deed pays in a turn the crown stages
  nothing.
- **A medal is earned once:** print the count the award made.
- **A price is a promise:** hold a printed chance to the roll behind it.
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **A control the rules never read is a lie** ([DR-20261118-18](dr-20261118-18)).
- **Answering a consent ends the turn.**
- **`forge_playtest` drops `addons/gameforge/` and a report dir:** unmapped
  paths make `select_impacted_tests` print ALL — remove them first.

## Harness inventory

`playtests/` covers money (`treasury`, `college_*`, `market_*`, `deed_share`),
raises (`field_train`, `raise_line`), fleet and port (`naval*`, `station_*`,
`persistence*`), colonies and courts (`colony*`, `boycott_block`), the two charts
(`new_world*`, `overseas_invasion`, `beachhead`), armies (`command`,
`routed_host`, `quick_battle`, `battle_sim`), endings (`observer_*`,
`campaign_end`, `defeat`).

## Coverage gaps

Next hard-to-reach: a seat lost mid-invasion; the crown's own host sailing home
across a Passage; a rival's beaten host on a chart with no seat (AI pass — the
walk needs a chart anchor and an ai-bench report).
