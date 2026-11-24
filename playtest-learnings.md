# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Prove the bar is reachable, not just that a turn closed** ([#1354](https://github.com/waigore/empires-of-the-sea/issues/1354)).
- **Count province transfers, not marches.**
- **A frozen figure is the gate, not the level:** Spain's harvest slack
  reads −5 on 198 of 200 turns while its store covers the bill and nobody
  strikes; the hire is refused by a reading that never moves
  ([#1495](https://github.com/waigore/empires-of-the-sea/issues/1495)). Read
  `last.flow.pool` with the court's `blocked` line.
- **The land is not the larder:** a shed priced on `bill − harvest` gutted the
  crown's host, 5 of 8 regiments, with 22 rations in store
  ([#1496](https://github.com/waigore/empires-of-the-sea/issues/1496)).
- **Read `short` and `strikers` before believing a famine.**
- **A shipped sheet can promise more than it reads:** the town press's own doc
  said "an order that cannot run carries no press" while the press read only
  the province gate and never the hand the order sends
  ([#1506](https://github.com/waigore/empires-of-the-sea/pull/1506)). Compare a
  sheet's current-product sentence to the gate it actually calls, and compare it
  to its neighbours on the same rail.
- **A chip's sign can be wrong, not just its rounding:** −50 on 108 closes
  while the purse gained 58, and the fix was a hover tooltip
  ([#1434](https://github.com/waigore/empires-of-the-sea/issues/1434)).
- **A coverage row counts an action, not its outcome:** `colonise.land` reads
  green on 16 landings while no court holds New World ground.
- **A food strike is a stable state** ([#1433](https://github.com/waigore/empires-of-the-sea/issues/1433)).
- **A comment is not a predicate:** `min_peasants 1` wants two hands ([#1355](https://github.com/waigore/empires-of-the-sea/issues/1355)).
- **Never dedupe panel text:** identical labels are the reading.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **One pass, one verdict per court** ([DR-20261122-14](dr-20261122-14)).
- **A court can be seatless;** a seat is one chart
  ([DR-20261122-07](dr-20261122-07)).
- **Read state after a press, not the toast.**

## Harness inventory

`playtests/` covers money, raises, fleets, colonies, both charts, armies,
capitals, endings and campaigns. `tools/ai_vs_ai.gd`'s JSONL
carries each court's pool, larder, objectives and blocked reasons per turn.

## Coverage gaps

A victory run that reaches 31; a muster that funds after t4 on seed 1500; a
human storm that clears a 51-strength Wood wall.
