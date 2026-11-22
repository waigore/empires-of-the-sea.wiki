# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A whole campaign is a test:** print turn, purse and holdings each close
  ([#1301](https://github.com/waigore/empires-of-the-sea/issues/1301)).
- **Auto plays no economy** ([#1302](https://github.com/waigore/empires-of-the-sea/issues/1302)).
- **Never dedupe panel text:** identical labels are the reading.
- **A resized window is not a phone:** measure compact in a SubViewport.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **One pass, one verdict per court — and courts share ground:** clear every
  lost seat, then seat every survivor
  ([DR-20261122-14](dr-20261122-14)).
- **A court can be seatless:** if `crown_seat` reads nothing, read the seat
  flags and the writer; a hire then answers "trained at the capital" over the
  capital itself.
- **A rival's army cannot be staged `moved`:** its pass re-plans it; stage a
  storm beside the target and let that pass march.
- **Read state after a press, not the toast:** the child is raised a frame
  later.
- **A seat is one chart:** a walk home across a chart reaches nothing
  ([DR-20261122-07](dr-20261122-07)).
- **A chart flip is a test:** a hire, a muster and a launch at the seat must
  land home.
- **State is not screen:** a beaten host stands where it fought; name its
  ground and walk.
- **"This turn" reads the gate and the court's one order**
  ([DR-20261121-18](dr-20261121-18)).
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **Answering a consent ends the turn.**

## Harness inventory

`playtests/` covers money, raises, fleet and port, colonies, the two charts,
armies, capitals (`capital_move`, `seat_lost_mid_invasion`), endings and whole
campaigns (`standard_campaign`, `shots`).

## Coverage gaps

Next: the crown's host sailing home across a Passage; a rival's beaten host on
a chart with no seat (AI pass — needs an ai-bench report); cargo afloat when the
seat moves.
