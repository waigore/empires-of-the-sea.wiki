# Playtest Learnings

## Lessons

- `forge_playtest` cannot drive this map; drive headless.
- **A whole campaign is a test:** print turn, year, purse and every court's
  holdings each close — the race ends sooner than the published length
  ([#1301](https://github.com/waigore/empires-of-the-sea/issues/1301)).
- **Auto plays no economy:** the seat funds no studies, works or trades (60
  turns: 0 techs, +0 income)
  ([#1302](https://github.com/waigore/empires-of-the-sea/issues/1302)).
- **Never dedupe panel text:** identical labels are the reading; a dedupe
  nearly filed a false bug.
- **A resized desktop window is not a phone:** handheld `content_scale_size`
  sets the canvas, so 914x411 still paints the wide bar — measure compact in a
  SubViewport.
- **Play a crown that is not faction 0:** Spain is `PLAYER_FACTION`.
- **A seat is one chart:** a walk home from another chart reaches nothing — name
  the sea ([DR-20261122-07](dr-20261122-07)).
- **A chart flip is a test:** queue a hire, a muster and a launch at the seat,
  flip the chart, close the turn — all three must land at home.
- **State is not screen; a beaten host stands where it fought:** read the
  dossier, and name its ground and the walk home.
- **"This turn" must read the gate and the court's one order**
  ([DR-20261121-18](dr-20261121-18)).
- **A receipt names every line it spends** ([DR-20261119-01](dr-20261119-01)).
- **A control the rules never read is a lie** ([DR-20261118-18](dr-20261118-18)).
- **Answering a consent ends the turn.**

## Harness inventory

`playtests/` covers money, raises, fleet and port, colonies, the two charts,
armies, endings, and whole campaigns (`standard_campaign`, `shots`).

## Coverage gaps

Next hard-to-reach: a seat lost mid-invasion; the crown's host sailing home
across a Passage; a rival's beaten host on a chart with no seat (AI pass — the
walk needs a chart anchor and an ai-bench report).
