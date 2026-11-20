# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A medal is earned once:** print the count the award made, and each role
  draws its own pool (one commander can win an attack and a defence in a
  phase; an army past the cap fights on the leader, 4 medals).
- **A price is a promise:** hold a printed chance to the record that rolled it.
- **A purse in debt is not empty:** print it.
- **A boycott is a bar:** name the barred deal — under the row, and in the
  banner that prints the worsened rate.
- **A private read one node too high is a silent pass:** the offers box lives
  on the plate, not the page, so a drive that reads null must say so.
- **A receipt names every line it spends**
  ([DR-20261119-01](dr-20261119-01)).
- **A record's shape is the rule:** an occupation carries no losses.
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).
- **Answering a consent ends the turn.**

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`), raises (`field_train`, `raise_line`), fleet and port (`naval*`,
`station_*`, `persistence*`), colonies and courts (`colony`, `boycott_block`),
observer and endings (`observer_*`, `campaign_end`, `defeat`), battles
(`quick_battle`, `battle_sim`) and the crown's command (`command`: pool, cap
road, one battle, and a phase of four attacks and a defence against three
commanders).

## Coverage gaps

None open. Next hard-to-reach: a deed's first refusal as a rival's fill pays it.
