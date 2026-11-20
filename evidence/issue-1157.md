# Evidence — issue #1157

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1157
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1162 (merged, `d1bd353d`)
- Platform(s) exercised: macOS desktop (real GL context for the screenshots,
  headless for the suites). The reading is `CanvasItem` drawing and one pure
  rules call with no platform branch, so Android/iOS ride the same path.

## Expected

From the issue: a province's **dominant** terrain is part of its defence
reading — the defence lens hover/summary and the province defence line name
the ground and what it buys a defender, with the same dominant-terrain pick
Combat uses. Band colours and order stay fort + garrison only, and combat maths
does not move.

## Proof

### Screenshots

Full chart, defence lens raised (`tests/map_shot.gd`, `defence=1 focus=14 zoom=3`):

![Defence lens with the ground line](images/issue-1157-defence-ground.png)

Crop of the two slips, so the lines are legible:

![Defence slips: Paris and Savona](images/issue-1157-defence-ground-crop.png)

- **Paris** — blue shield (walled), `21`, `5 reg · Fort 1`, **`Hardwood Forest`**.
  Hard ground adds its own line under the garrison's and the slip widens to fit
  the name (117 points wide instead of 96).
- **Savona** — red shield (open), `—`, no garrison line, **`Hills`**. The band
  is still `Open` (no garrison, no wall) and the ground still reads.
- The lens's ground line is set a step smaller than the garrison's, and the gun
  pips and the hospital cross keep their own room on the right.

The Defence Key names the new line: `Ground: the dominant terrain, when it
shelters` (left of frame).

### Reading, as the surfaces print it

| Surface | Text |
|---------|------|
| Lens hover, walled hardwood | `Defence: 21 strength · 5 regiments · Fort 1 (1 gun) · Hardwood Forest — shelters a defence` |
| Lens hover, open plains | `Defence: No garrison · No wall · Plains — nothing to hold` |
| AI observer province line | `<strength> · <n> regiments · Hardwood Forest — shelters a defence` |
| Lens slip | `21` / `5 reg · Fort 1` / `Hardwood Forest` |

### The words are the combat table's own

| Terrain | `TERRAIN_DEFENCE` | Reading |
|---------|-------------------|---------|
| Hardwood Forest | 1.5 | `shelters a defence` |
| Mountain | 1.25 | `shelters a defence` |
| Hills / Scrub Forest / Swamp | 1.15 / 1.1 / 1.1 | `favours a defence` |
| Desert | 1.05 | `gives the defence an edge` |
| Plains | 1.0 | `nothing to hold` |

`DefenceSurvey.terrain_flavour` buckets `ArmyModifiers.terrain_multiplier`;
there is no second table, and `test_every_ground_reads_its_own_multiplier` pins
each row to the multiplier it reads.

### Logs

```text
$ gd-tools test --coverage --parallel 4 <impacted suites>
Test Results
Total 974 · Passed 974 · Failed 0 · Skipped 0 · Duration 107.45s
[OK] All 974 test(s) passed.

$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
scripts/map/defence_lens.gd       33 changed · 31 covered · 94%
scripts/map/observer_province.gd   1 changed ·  1 covered · 100%
scripts/rules/defence_survey.gd   15 changed · 15 covered · 100%
scripts/ui/lens_legend.gd          1 changed ·  1 covered · 100%
TOTAL                             50 changed · 48 covered · 96%
Patch coverage gate: PASS (96% vs 80% required)

$ python tools/lint_docs_words.py
All 44 docs ≤ 500 words.

$ ARCH_LINT_RULES_DIFF=1 python tools/lint_arch.py --require-rules-tests
arch-lint OK (RUB-P3-01…05).
```

## Notes

- **Bands unmoved.** `DefenceSurvey.band_for` is unchanged: wall, then garrison.
  The tests hold a walled hardwood province at `walled` and an open plain at
  `open`, so the ground is a reading, never a band.
- **One pick.** The entry's `terrain` is `ArmyModifiers.terrain_for(model,
  province.id)` — the call the Combat phase's modifiers read — and the tests
  compare the two directly.
- **No combat change.** Nothing is rolled, spent or moved; `ArmyModifiers`
  modifiers, strengths, casualties, fort levels, orders and save keys are
  untouched.
- **Wiki.** New [DR-20261120-11](dr-20261120-11); [combat](combat) § Modifiers
  and [resource-terrain-region-rules](resource-terrain-region-rules) § Which
  ground a surface names now publish the defence reading.
