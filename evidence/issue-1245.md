# Evidence — issue #1245

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1245
- Closed as superseded by #1272 — the drain keeping the chest out of reach
  was the envoy rung, not the floor design
- Fix PR: https://github.com/waigore/empires-of-the-sea/pull/1271 (merged,
  issue #1272)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7, Linux)

## Expected (the issue's own)

A court at war, under its regiment target and short of the victory bar,
with ~150 net income a turn, closes its 2,200 muster chest within a score
of turns and raises the line.

## What the trace showed

The chest was never the design's fault. On seed 1500 / Standard / 200
(`--ai=bench`) the purse sawtoothed 350 → 1,686 → 566 and the `treaty`
turns took the fill away — the envoy rung spent the army's banked chest
(issue #1272, PR #1271). With that fix merged, the same hill closes the
muster chest at ~t120, the line stands at 8 regiments, the subject takes
31 Old World provinces and wins at t186 — bench **4102.15** ≥ baseline
1904.52 (`reports/ai-bench/walk-home-own-land.json`, frozen mainline
rivals `2c382bb2`). A fresh official eval on `main@a0404299` reproduced
the numbers exactly.

## Measured and dropped here

Holding the chest through the #603 stall (skip the re-route while the
conquest gap holds) read **1751.65** — funded 65.85 but extraction 2.36
and income 86.93: the purse is held and the income dies, so the release
valve is not the lever. The lever was the envoy bank instead.

## Note

The hill was later re-based by the Old World walls (#1314, PR #1321); the
current regime reads `latest.json` 1210.28 ≥ `baseline.json` 1012.81. The
post-wall Old World freeze is issue #1354's defect. The war pileup and
the idle fleet's rations were separate closed issues (#1234, #1233).

## Wiki follow-ups

None — the supersession is recorded on
[evidence/issue-1272](evidence/issue-1272), which carries the fix's proof.
