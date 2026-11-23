# Evidence — issue #1250

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1250
- PRs: the score was re-earned by https://github.com/waigore/empires-of-the-sea/pull/1271
  (the envoy bank, issue #1272) and PRs #1252/#1273 (own land is the road's
  end, issue #1244) — all merged
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7, Linux)

## Expected

A signed eval on current `main` should read near the committed 4297.83, or
at least above the CI floor; the merge that moved the bench should be
named.

## What the dig found

The premise was corrected first, then the fall was traced in two steps:

- **The 4297.83 read was a different AI surface.** It is the old
  `995-06` report from the #1095 era (surface `49c86e41`). At the filing
  commit `b6a8b820`, the committed `latest.json` read **3098.71 / 27 OW**
  on surface `093576d9`. The planners were never byte-identical across the
  two compared runs.
- **Step 1 (11-21 03:39 → 13:37):** 3289.12 (29 OW, 5 regiments) →
  3098.71 (27 OW, 1 regiment) — the surface changed with the #1229-era AI
  merges and the line collapsed.
- **Step 2 (11-21 14:30 → 18:10):** 3098.71 → 1853.90 (27 → 16 OW) with
  the surface unchanged — the rules moved under the AI in the
  #1235–#1248 window, chiefly #1237 (a host off its own ground keeps no
  interior lines) stranding hosts just as the walk-home bug (#1244)
  marched them the wrong way.
- **The rivals never moved.** Every report here — 4297.83, 3098.71,
  1853.90, 4102.15 — records the same frozen mainline `2c382bb2`, so the
  moving-rivals theory (the `.autolab` mainline sync) does not fit the
  official runs.

## After (the score is re-earned, not restored)

The same frozen-rival bench reads **4102.15** with #1271 and #1252/#1273
merged (`reports/ai-bench/walk-home-own-land.json`, 31 OW, 11 forces,
funded 52.33, subject wins at t186), and a fresh official eval on
`main@a0404299` reproduced the committed report exactly — the world is
deterministic. The ask is met: the moving merge is identified and the
score re-earned above the floor.

## Note on today's numbers

The hill was later re-based by the Old World walls (#1314, PR #1321): the
current regime reads `latest.json` **1210.28** ≥ `baseline.json` 1012.81
on `a924aadb` (passed). The 4102.15 report is bound to the pre-wall
surface's hash. The post-wall Old World freeze is issue #1354's defect —
a world change, not this score fall. The residual gap at fix time
(~196 points to 4297.83, slower win t186 vs t101) split to the filed
levers, since fixed with their own evidence pages: #1233, #1234, #1259,
#1274, #1275 — with #1375 as the open hull-and-pool defect underneath
them.

## Logs

- `reports/ai-bench/147-observation-main.json` — the 1853.90 observation.
- `reports/ai-bench/walk-home-own-land.json` — the re-earned 4102.15.
- `reports/ai-bench/latest.json` / `baseline.json` — the current re-based
  regime, passed.

## Wiki follow-ups

None — the journal section ("Observation run — 2026-11-21",
`journal.html`) already records the observation pass.
