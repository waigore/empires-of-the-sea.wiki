# Evidence — issue #607

- Issue: https://github.com/waigore/empires-of-the-sea/issues/607
- PRs: https://github.com/waigore/empires-of-the-sea/pull/610
- Platform(s) exercised: macOS desktop (Godot 4.7.2, Metal), 1280x720; phone layout covered by `tests/test_mobile_layout.gd`

## Expected

Every Passage (warp) sea zone on the Old World and the New World reads as a
crossing at a glance, without selecting a fleet: distinct water, a clear mark
and a legible name. Fog/unknown water must not hide or misrepresent a Passage
relative to other sea features. Crossing rules unchanged.

## What changed

- `MapCanvasPlan` now plans the Passage wash: every warp zone's water tiles
  merged into horizontal runs, plus the zone's boundary segments. The zone's
  own sea name steps above the crossing mark.
- `MapCanvas` draws the wash (a deeper, bluer water tone), a hand-inked
  boundary traced and smoothed like a sea border, a ringed two-arrow crossing
  emblem on a pale halo, and the `PASSAGE` name on a small parchment slip.
- All of it lives in the map artwork layer, under the fog: charted water fogs
  the Passage exactly like the rest of the sea, unknown water hides it.

## Screenshots

Fit view, before (only the small ring and faint italic label):

![before, fit view](issue-607-before-fit.png)

Fit view, after (deeper blue zone, inked boundary, emblem, slip):

![after, fit view](issue-607-after-fit.png)

Play zoom, after:

![after, play zoom](issue-607-after-close.png)

## Tests

```
gd-tools test tests/test_yarn_plates_rules.gd tests/test_map_canvas.gd \
  tests/test_map_screen.gd tests/test_fleet_orders.gd \
  tests/test_mobile_layout.gd tests/test_map_view_rules.gd
326 passed, 0 failed
```

New cases in `tests/test_map_canvas.gd`:

- `test_plan_marks_every_warp_zone_on_both_regions` — one mark, one label and a
  wash per warp zone on both regions; the wash covers exactly the zone's water.
- `test_passage_mark_keeps_the_sea_name_clear` — the sea name lifts above the
  mark and never sits on it.
- `test_passage_artwork_draws_on_the_shared_world` — the inked boundary is
  built and the draw path runs.

`python tools/lint_arch.py --base-ref origin/main` and
`python tools/lint_docs_words.py` both pass.
