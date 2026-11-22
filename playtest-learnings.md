# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A victory pass must prove the bar is reachable, not just that a turn
  closed** ([#1354](https://github.com/waigore/empires-of-the-sea/issues/1354)).
- **A wall ladder needs a control run:** level the forts and replay the same
  turns — if the courts move, the ladder is the block, not the planners.
- **Count province transfers, not marches:** a trace full of "marches into"
  can be every court walking its own ground.
- **A parameter's comment is not its predicate:** `min_peasants 1` still wants
  two hands once the levy's own is subtracted
  ([#1355](https://github.com/waigore/empires-of-the-sea/issues/1355)).
- **A scratch field on a rebuilt config is not state:** `AiControl.court`
  returns a new object each call, so a reading written by the pass never
  reaches the advisor ([#1356](https://github.com/waigore/empires-of-the-sea/issues/1356)).
- **Auto plays no economy** ([#1302](https://github.com/waigore/empires-of-the-sea/issues/1302)).
- **Never dedupe panel text:** identical labels are the reading.
- **A resized window is not a phone:** measure compact in a SubViewport.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **One pass, one verdict per court** ([DR-20261122-14](dr-20261122-14)).
- **A court can be seatless:** read the seat flags and the writer.
- **A rival's army cannot be staged `moved`;** stage a storm beside the target.
- **Read state after a press, not the toast.**
- **A seat is one chart** ([DR-20261122-07](dr-20261122-07)).
- **State is not screen:** a beaten host stands where it fought.
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **Answering a consent ends the turn.**

## Harness inventory

`playtests/` covers money, raises, fleet and port, colonies, the two charts,
armies, capitals, endings and whole campaigns (`standard_campaign`, `shots`).

## Coverage gaps

Next: a victory run that actually reaches 31 (blocked by #1354); a rival's
beaten host on a chart with no seat; cargo afloat when the seat moves.
