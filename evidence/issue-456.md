# Evidence — issue #456

- Issue: https://github.com/waigore/empires-of-the-sea/issues/456
- PRs: https://github.com/waigore/empires-of-the-sea/pull/472 (merged),
  https://github.com/waigore/empires-of-the-sea/pull/576 (merged)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 (Vulkan / llvmpipe),
  1280×720 window — the shared `MapRelief` bake, `SeaBackdrop` shader and
  `Palette` sea table, no platform code touched.

## Expected

Narrow gulfs and channels read as sea on the main map — open water under the
sea label, with only a thin coastal shelf — instead of a pale green-teal wash
that looks like barren land; the minimap and the main map agree on land/sea.

## History

Two rounds, both shipped:

1. **PR #472 — the veil no longer fills a narrow basin.** `MapRelief` painted
   its shoal veil at a fixed `SHOAL_SPAN` of 1.55 tiles outside every shore, and
   the signed-distance field puts a water tile next to land at depth 1.0, so a
   two- or three-tile gulf was covered entirely by the band. `_reach_field` (the
   deepest water within three tiles) now caps the veil:
   `clamp(reach * 0.62, 0.42, 1.55)`. A narrow gulf keeps open water down its
   middle and a measured shelf on its shore.
2. **PR #576 — the shoal ink itself was still land-coloured.** With the band
   thinned, the reopen (repro seed `270280`) showed the remaining shelf reading
   as barren ground: `SHOAL` was `(0.616, 0.769, 0.749)`, a pale green-teal in
   the same family as grass, and warm crest glints reinforced it. The shoal and
   sounding tones are now cool blue-grey (`SHOAL` `(0.443, 0.612, 0.655)`),
   `Palette` carries one sea table (`SEA_DEEP/MID/PALE/CREST`) that
   `SeaBackdrop.fit` feeds to `sea.gdshader`, and the minimap paints from the
   same table — so the two views cannot disagree about which side of a coast is
   water.

## Proof

### Scenario from the reopen: seed 270280, Golfo de Vizcaya

Captured from `scenes/map_screen.tscn` with the seed and camera set at startup
(throwaway harness, not committed), 70 frames after launch so the sea shader is
running.

![Golfo de Vizcaya at ×3: open blue water under the label, thin cool shelf on the shore](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-456-gulf-270280-z3.png)

![Golfo de Vizcaya at ×1.6: basin and minimap agree, no land-green wash in the gulf](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-456-gulf-270280-z16.png)

Read at both zooms: the basin is water-coloured (the same family as the open
Atlantic beside it), the only pale band is the shelf hugging the coast, and the
minimap's dark sea matches the main map. No green or grey-green wash is left
inside the gulf.

### Measured shoal alpha (relief bake, PR #472)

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

A narrow gulf's middle is completely open water and still keeps a measured
shelf (0.24 alpha) along its shore; open sea keeps its chart-wide 1.55-tile
band, and a channel too narrow for a sounding ring draws none.

### Sea tone table after PR #576

| Token | Before | After | Use |
|-------|--------|-------|-----|
| `MapRelief.SHOAL` | (0.616, 0.769, 0.749) | (0.443, 0.612, 0.655) | shelf ink |
| `MapRelief.SHOAL_RING` | (0.361, 0.525, 0.529) | (0.243, 0.373, 0.435) | soundings |
| `Palette.SEA_DEEP` | (0.302, 0.443, 0.475) | (0.176, 0.302, 0.380) | shader + minimap |
| `Palette.SEA_PALE` | (0.663, 0.769, 0.749) | (0.365, 0.510, 0.565) | shader + minimap |

Every sea tone is now cool (blue above red) while every land tone in `Palette`
is warm — the property the guard test asserts.

## Tests

`tests/test_map_canvas.gd` (suite `chart_bake`):

- `test_a_narrow_gulf_keeps_open_water_down_its_middle` — centre alpha < 0.02,
  shelf 0.10–0.45, solid land on the walls, one-tile channel open. Fails on the
  old code (centre 0.092).
- `test_open_water_keeps_the_full_shoal_band` — a straight coast keeps its
  shelf; deep water stays open.
- PR #576 adds a tone-distance guard (every sea token cooler than every land
  token) and a palette/shader sync check (the `sea.gdshader` defaults equal
  `Palette`'s sea table).

Impacted suites on PR #576: `test_map_canvas`, `test_map_view_rules`,
`test_map_screen`, `test_resource_lens`, `test_panel_parts_rules`,
`test_yarn_plates_rules`; `python3 tools/lint_arch.py`; CI tier-1 green.

## Notes

- Acceptance is met on the reopened scenario (seed `270280`): the gulf reads as
  open water under the label at a working zoom and at a wide zoom, the shelf is
  a thin coastal band, and the minimap agrees.
- Code: `scripts/map/map_relief.gd` — `_reach_field` (deepest water within three
  tiles, separable max filter over the coast field) and a basin-capped veil
  `clamp(reach * 0.62, 0.42, 1.55)`; sounding rings fade where the veil is under
  a tile and a half. `scripts/map/sea_backdrop.gd` feeds `Palette`'s sea table
  to the shader.
- `tests/impact_map.toml` maps `map_relief.gd` into `chart_bake` (its only
  consumer is `MapWash`), so tier 1 selects `test_map_canvas` +
  `test_yarn_plates_rules`.
- No wiki rule change: the rules are silent on shoal presentation (the issue's
  own analysis records this), and the sea-zone data was correct all along — the
  minimap proved that.
