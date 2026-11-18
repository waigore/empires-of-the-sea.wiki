# Evidence — issue #1007

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1007
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1010 (merged)
- Platform(s) exercised: desktop — macOS arm64, Godot 4.7.2, map screen at zoom
  2 and 2.4; headless suite. No input, layout or export code changed, so the
  mobile path is the same chart on the same canvas.

## Expected

Raise the map view's cartographic quality without changing its style:

- hills and mountains native to the chart;
- woods only on forest / scrub, placed in natural groves;
- reeds clearly readable in the marsh;
- resource / estate marks professional and in the chart's family;
- coastal surf that reads as sea waves;
- civilian markers clear miniatures of the crew-screen medallions;
- the full view coherent; ink fallback still works when art is missing.

## Proof

### The chart at zoom 2

![The chart after the pass](images/issue-1007-chart.png)

### Woods — groves, not one stamp per tile

A wooded tile lays one stand: a crown tree at its middle and smaller companions
ringed around it, each inside half a tile, so a grove stays on its own ground
(`MapGrove`, shipped for this issue in #1009 and kept here).

![Hardwood forest](images/issue-1007-woods.png)

### Mountains — overlapping ridges

Peaks and hills now lay a small cluster per tile (`MapGrove.cluster`), so a
patch of mountain reads as a ridge rather than one sticker per tile. Density came
down too, so a range no longer blankets its ground.

![Mountain patch](images/issue-1007-mountains.png)

### Surf — crested waves, unevenly spaced

Each breaker is a crescent crest with a fainter second crest, and both spacing
and arc vary along the shore.

![Coast close-up](images/issue-1007-surf.png)

### Civilian markers — the crew medallions at chart scale

Top row 1x, bottom row 2x: explorer (spyglass), builder (hammer and saw),
engineer (arch bridge and trowels), spy (hooded courier), merchant (balance over
a strongbox), rail builder (sledge and pick over rail).

![Civilian markers](images/issue-1007-markers.png)

### The stamp family

Redrawn hills, mountains, trees, conifer, dune, field, reeds and grass, plus the
four estate marks (timber, ore, coin, grain).

![Stamp contact sheet](images/issue-1007-stamps.png)

### Phone aspect (720x1280)

The chart itself stays readable at a phone's aspect; stamps are small at map
zoom and resolve on pinch-zoom, as before. No layout or input code changed.

![Phone aspect](images/issue-1007-phone-aspect.png)

### Logs

```text
$ gd-tools test tests/test_map_view_rules.gd tests/test_panel_parts_rules.gd
495 tests, 495 passed

New cases:
  test_surf_crests_vary_along_the_shore
  test_every_terrain_stamp_stands_on_its_own_terrain
  test_forest_trees_gather_in_groves
  test_every_estate_mark_has_a_painted_stamp
  test_estate_marks_follow_the_resource_family
  test_estate_ink_fallback_draws_each_family
```

## Notes

- `tools/art/map_symbols.py` now owns the post pass (chroma key, despill, paper
  grade, contrast, resize), so the set is reproducible; the prompts and the two
  lessons from this pass live in `tools/art/map-symbols.md`.
- Estate marks are painted (`work_wood`, `work_mine`, `work_riches`,
  `work_grain`) and drawn by `LandWorksPaint`, which keeps the old ink glyph as
  the fallback when the art is not imported.
- Civilian markers are drawn, not painted: a painted emblem turned to mud inside
  a 27 px disc, so the crew medallion's trade is inked instead, with the same
  parchment disc, crown ring and working / selected arcs.
- Headless path: `MapSymbols.stamp` still returns false when a texture is
  missing and the chart falls back to `MapGlyphs` ink vectors; a case covers the
  estate ink fallback directly.
