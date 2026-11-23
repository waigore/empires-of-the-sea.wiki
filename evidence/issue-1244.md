# Evidence — issue #1244

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1244
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1252 and
  https://github.com/waigore/empires-of-the-sea/pull/1273 (both merged,
  on top of the beaten-host case in PR #1239)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7, Linux)

## Expected

Own land beside a stranded host is the road's end: stepping onto it opens
interior lines, so it wins over any wilderness step, however near the seat
that step reads. Beyond that, nearest first, then the lower id (wiki:
military-armies § Movement and attacks; DR-20261121-15; #1237 named this
follow-up).

## Actual (before)

`AiMilitaryPlanner._walk_home_order` ranked every legal step by one
breadth-first field over own land and wilderness, so a nearer wilderness
step outranked the bordering own province. Fixture: a host on wilderness
P3 beside own P4 (road distance 4) and wilderness P2 (road distance 2)
picked P2 — the step away from the court's own land.

## After

`_walk_home_order` ranks a step onto the court's own ground at distance 0,
so own land always wins; the lower id breaks ties. The bench world from the
issue (1853.90, subject 16 OW) never reaches the case in 200 turns — the
proof is the unit fixture plus the bench floor holding.

## Logs

- `tests/test_ai_rules.gd`:
  `test_ai_military_walks_onto_own_land_before_nearer_wilderness` — the
  fixture above walks onto the own province after the fix (line 877).
- `reports/ai-bench/walk-home-own-land.json` — 4102.15 ≥ the 1904.52 floor
  at fix time, seed 1500, 200 turns, frozen mainline rivals (`2c382bb2`),
  merged AI surface (the walk-home fix and the envoy bank #1271 on it).
  The report is bound to that surface's hash; the hill was later re-based
  by the Old World walls (#1314, PR #1321) — the current regime reads
  `latest.json` 1210.28 ≥ `baseline.json` 1012.81 on `a924aadb`, and the
  post-wall Old World freeze is issue #1354's defect, not this walk rule.

## Wiki follow-ups

None — military-armies § Movement and attacks already publishes the rule
the code now matches.
