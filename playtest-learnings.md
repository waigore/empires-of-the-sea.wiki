# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **State is not screen:** read the dossier, not the yard.
- **A price is a promise:** hold a printed chance to the record that rolled it.
- **A hull's name brings its own article:** "an Indiaman", never "a Indiaman".
- **Cargo is booked at a close:** a station prices nothing on the first turn.
- **A station's words read the water, not the stack**
  ([DR-20261119-08](dr-20261119-08)).
- **A merge is a reading:** a squadron folded away leaves the chart
  ([DR-20261119-17](dr-20261119-17)).
- **A record's shape is the rule:** an occupation carries no losses.
- **A number from nowhere is a rule unmet:** name the wait, rate, flank.
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **A purse in debt is not empty:** print it.
- **A boycott is a bar:** name the barred deal.
- **Answering a consent ends the turn.**
- **An observer has no plate:** a fight the trace omits is unseen.
- **One type reads one wing:** seat horse and foot.
- **A control the rules never read is a lie**
  ([DR-20261118-18](dr-20261118-18)).
- **A realm's rolls are not one purse:** name the chart a line spends.
- **A long list is a window:** the seat's 32 grounds ride whole rows.

## Harness inventory

`playtests/` covers the sheet (`gazette`), money (`treasury`, `college_*`,
`market_*`), raises (`field_train`, `raise_line`), fleet and port (`naval*`,
`station_fan`, `station_prices`, `persistence*`), colonies and courts, observer
and endings (`observer_*`, `campaign_end`, `defeat`), crews and battles
(`civilian_pick`, `quick_battle`, `battle_sim`).

## Coverage gaps

None open. A station's two prices are read against the pass that rolls them
([DR-20261120-01](dr-20261120-01), [DR-20261120-02](dr-20261120-02)); a fog that
hides a squadron's presence at all is a design question (diary, 2026-11-20).
