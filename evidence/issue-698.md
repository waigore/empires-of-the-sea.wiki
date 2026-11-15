# Evidence — issue #698

- Issue: https://github.com/waigore/empires-of-the-sea/issues/698
- PRs: https://github.com/waigore/empires-of-the-sea/pull/713 (open, squash
  auto-merge armed)
- Platform(s) exercised: macOS desktop (1280x720, Metal 4.0) and a phone-sized
  viewport (720x1280, tall/compact chrome)

## Expected

From the issue: every resource type in a province prints its own emblem with a
developed (built) / linked / full (estates) badge; the province-wide
`worked/total` badge, the grey `+N` overflow and the bottom road-link dashes are
gone; unsurveyed ground is an Explorer icon plus the prospectable tile count and
prints nothing when none remain; the survey key matches the new marks; dossier
and lens still agree; playable on desktop and mobile.

## Proof

### In situ — desktop, survey lens at 2.4x

Toledo holds two types (4 fruit/fur estates, 3 timber): one emblem each with
`0/0/4` and `0/0/3` under it, and a single blue Explorer compass with `8` — the
eight swamp/hills/mountain/desert tiles this court may still prospect. No
`+N`, no province `x/y`, no dashes row.

![desktop survey plates](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-698-desktop.png)

### Close-up — plates and key

Each badge reads built / linked / estates for its own type. The key carries the
same compass swatch for "Unsurveyed — send an Explorer" and both footers:
"Badge per type: built / linked / estates" and "Explorer number: ground left to
survey".

![plate and key detail](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-698-detail.png)

### Phone-sized viewport

Same lens on 720x1280 with the compact chrome: plates, per-type badges and the
Explorer count all render, and the key fits its lane.

![phone survey plates](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-698-phone.png)

### Tests and gate logs

```text
gd-tools test --coverage (impacted tier-1 set, 18 suites)
  Total 1824  Passed 1824  Failed 0  Skipped 0  Duration 249.73s
gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
  scripts/map/resource_lens.gd    40/41  98%
  scripts/rules/resource_types.gd 30/31  97%
  scripts/ui/lens_legend.gd        7/7  100%
  TOTAL                          81/88  92%  PASS (80% required)
godot --headless --path . --script res://tools/e2e_smoke.gd
  e2e_smoke: all asserts passed
python tools/lint_docs_words.py  -> all docs <= 500 words
python tools/lint_arch.py --require-rules-tests -> arch-lint OK
```

`test_map_lenses` pins the behaviour: per-type groups add up to the province's
estate rows and never repeat a type; `linked <= developed <= estates`; the cue
equals `MineralSurvey.unsurveyed_in_province` and, once every tile is
prospected, the count reads 0 and the plate drops back to one row; the key names
both readings.

## Notes

- `ResourceTypes.aggregate` folds the same `ResourceSurvey` rows the dossier
  reads, so the ledger and the plate cannot disagree on estates. Types are the
  catalog category (wood / mine / riches / farm), which is also the emblem kind.
- `RoadInk.draw_link` (the retired dashes + `linked/developed` row) is deleted
  with its probe coverage; the road runs still ink the network.
- `docs/improvements.md` refreshed for the new plate reading.
