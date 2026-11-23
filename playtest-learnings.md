# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **Prove the bar is reachable, not just that a turn closed** ([#1354](https://github.com/waigore/empires-of-the-sea/issues/1354)).
- **Two AI readings a hand apart freeze an age**
  ([#1432](https://github.com/waigore/empires-of-the-sea/issues/1432)): the
  muster's floor asks three hands, the hire ladder stops at two. Read both,
  not the purse.
- **A frozen pool hides in the purse:** read `last.flow.pool.peasants` per
  turn and the court's own `blocked` line.
- **Count province transfers, not marches.**
- **A coverage row never exercised is the age's block in one line** (18
  musters all at t2..t4, `land.assault` never).
- **A food strike is a stable state**
  ([#1433](https://github.com/waigore/empires-of-the-sea/issues/1433)): army
  and navy eat before the pool, so a seat sits at `labour 0 / 2` for an age
  while its log books runs it cannot pay.
- **A parameter's comment is not its predicate:** `min_peasants 1` wants two
  hands ([#1355](https://github.com/waigore/empires-of-the-sea/issues/1355)).
- **A field on a rebuilt config is not state** ([#1356](https://github.com/waigore/empires-of-the-sea/issues/1356)).
- **Auto plays no economy** ([#1302](https://github.com/waigore/empires-of-the-sea/issues/1302)).
- **Never dedupe panel text:** identical labels are the reading.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **One pass, one verdict per court** ([DR-20261122-14](dr-20261122-14)).
- **A court can be seatless;** a seat is one chart
  ([DR-20261122-07](dr-20261122-07)).
- **Read state after a press, not the toast.**

## Harness inventory

`playtests/` covers money, raises, fleet and port, colonies, both charts,
armies, capitals, endings and whole campaigns. `tools/ai_vs_ai.gd`'s JSONL
carries every court's pool, larder, objectives and blocked reasons per turn.

## Coverage gaps

A victory run that reaches 31 (blocked by #1432); a human storm that clears a
51-strength Wood wall; a rival's beaten host on a chart with no seat.
