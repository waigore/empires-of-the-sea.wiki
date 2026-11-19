# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A record's shape is the rule:** an occupation carries no losses.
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
- **A reserve is not on the wall**
  ([PR #1052](https://github.com/waigore/empires-of-the-sea/pull/1052)).
- **A promise of silence is a lie:** the world's page prints what you follow.
- **The last rung names both roads:** near-defeat, or twice its power — and
  the hulls it hands over.
- **A gate inside a band names its steps:** a warmth refusal prints the climb
  up the herald's meter ([DR-20261119-13](dr-20261119-13)).

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`), raises (`field_train`, `raise_line`), fleet and port (`naval*`,
`home_fleet`, `siege`, `persistence*`), colonies and courts (`colony`,
`trade_terms`, `boycott_block`, `join_empire`), observer and endings
(`observer_*`, `campaign_end`, `defeat`), crews and battles (`civilian_pick`,
`quick_battle`, `battle_sim`).

## Coverage gaps

- The one station's fan: ≤3 crown squadrons in one water, and the stack
  ([DR-20261119-08](dr-20261119-08)).
- A rival cannot raise a Join Empire offer: its purse is untracked.
