# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A medal is earned once:** print the count the award made, not the pool's later figure.
- **Each role draws its own pool:** one commander can win an attack and a defence in one phase.
- **An army past the cap fights on the leader:** Napoleon's fallback is 4 medals.
- **A footnote is not a state:** "no free commander" under "3 of 3" is a lie.
- **A price is a promise:** hold a printed chance to the record that rolled it.
- **A hull's name brings its own article:** "an Indiaman".
- **Cargo is booked at a close:** a station prices nothing on the first turn.
- **A station's words read the water, not the stack**
  ([DR-20261119-08](dr-20261119-08)).
- **A merge is a reading** ([DR-20261119-17](dr-20261119-17)).
- **A record's shape is the rule:** an occupation carries no losses.
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **A purse in debt is not empty:** print it.
- **A boycott is a bar:** name the barred deal.
- **Answering a consent ends the turn.**
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`), raises (`field_train`, `raise_line`), fleet and port (`naval*`,
`station_*`, `persistence*`), colonies and courts, observer and endings
(`observer_*`, `campaign_end`, `defeat`), battles (`quick_battle`, `battle_sim`)
and the crown's command (`command`: pool, cap road, one battle, and a phase of
four attacks and a defence against three commanders).

## Coverage gaps

None open. Next hard-to-reach: a deed's first refusal as a rival's fill pays it.
