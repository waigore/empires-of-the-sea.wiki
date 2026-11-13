# Evidence — issue #456

- Issue: https://github.com/waigore/empires-of-the-sea/issues/456
- PRs: https://github.com/waigore/empires-of-the-sea/pull/472 (merged)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 — the shared `MapRelief`
  bake and `sea.gdshader` core, no platform code touched. Chart captured at
  desktop size (1280×720, camera ×6) from the same code path the phone layout
  uses.

## Expected

Narrow gulfs and channels read as sea on the main map — open water under the
sea label, with only a thin coastal shelf — instead of a pale green-teal wash
that looks like barren land; the minimap and the main map agree on land/sea.

## Root cause

`MapRelief` painted its shoal veil at a fixed `SHOAL_SPAN` of 1.55 tiles outside
every shore. The signed-distance field puts a water tile next to land at depth
1.0, so in a two- or three-tile gulf that band covers the entire basin: pale
`SHOAL` ink (`0.616, 0.769, 0.749`) plus sounding bars over all of it, hiding
`SeaBackdrop` and leaving a flat grey-green wash. The minimap colours from
terrain (`OCEAN`/`SHALLOW`), so it kept showing sea — the disagreement in the
report.

## Proof

### The change lands on the water, not the land

Difference of the before/after frames, brightness ×6: the changed pixels trace
the basin's shoal rim exactly (no land pixel moves).

![amplified difference of the two frames](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-456-diff.png)

### Before / after

Seeded Old World chart (seed 1500), same camera, chart + HUD, no fog changes.

![before: the basin's whole rim carries the shoal wash](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-456-inlet-before.png)
![after: open water in the basin, a thinner shelf on its shore](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-456-inlet-after.png)

### Measured shoal alpha (relief bake)

Mean alpha of the baked `MapRelief.color` over the sea tiles, before → after.
Zero means the sea shader is fully visible; the shelf is the band left at the
shore.

| Basin | Metric | Before | After |
|-------|--------|--------|-------|
| Campaign inlet (18 sea tiles, ~5 wide) | mean alpha | 0.070 | 0.046 |
| Campaign inlet | worst tile | 0.163 | 0.123 |
| Campaign inlet | tiles open (<0.05) | 6 / 18 | 9 / 18 |
| Two-tile gulf (fixture) | centre alpha | 0.092 | **0.000** |
| Two-tile gulf (fixture) | shelf peak | 0.263 | 0.235 |

A narrow gulf's middle is now completely open water and still keeps a measured
shelf (0.24 alpha) along its shore; open sea keeps its chart-wide 1.55-tile
band, and a channel too narrow for a sounding ring draws none.

## Tests

`tests/test_map_canvas.gd` (suite `chart_bake`):

- `test_a_narrow_gulf_keeps_open_water_down_its_middle` — centre alpha < 0.02,
  shelf 0.10–0.45, solid land on the walls, one-tile channel open. Fails on the
  old code (centre 0.092).
- `test_open_water_keeps_the_full_shoal_band` — a straight coast keeps its
  shelf; deep water stays open.

## Notes

- Code: `scripts/map/map_relief.gd` — `_reach_field` (deepest water within
  three tiles, separable max filter over the coast field) and a basin-capped
  veil `clamp(reach * 0.62, 0.42, 1.55)`; sounding rings fade where the veil is
  under a tile and a half.
- `tests/impact_map.toml` maps `map_relief.gd` into `chart_bake` (its only
  consumer is `MapWash`), so tier 1 selects `test_map_canvas` +
  `test_yarn_plates_rules` (109 tests).
- No wiki rule change: the rules are silent on shoal presentation (the issue's
  analysis already recorded that), and the sea-zone data was correct.
