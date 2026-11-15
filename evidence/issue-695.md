# Evidence — issue #695

- Issue: https://github.com/waigore/empires-of-the-sea/issues/695
- PRs: https://github.com/waigore/empires-of-the-sea/pull/703 (squash-merged as 227108f)
- Platform(s) exercised: macOS desktop (1280×720, Metal 4.0) and a phone-sized
  viewport (720×1280, tall layout)

## Expected

Resources-lens roads look clearly less straight/rectangular and more natural at
normal play zoom; linked / cut-off / rail / fogged readings stay
distinguishable; playable on desktop and mobile; no wiki change required for a
visual polish.

## Proof

### The ink itself (deterministic, 3× tile scale)

Left: the old stroke — one straight `draw_line` per projected tile pair, so a
turn is a hard 90° corner at the tile centre and a stair-stepped branch is a
row of them. Right: the same segment list through `RoadInk.ink_paths` — one
traced polyline per run of segments that read the same, three Chaikin passes of
corner cutting, and a small warp keyed on each point's own position. A straight
run now bows ~1 px; runs that meet at a tile centre still meet exactly. Stripes
across the rail run are sleepers, the pale line under the solid stroke is the
underlay, and the dashed spur is a cut road.

![before: straight tile chords; after: one smooth inked curve](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-695-ink.png)

Re-rendering the same harness twice gives a byte-identical frame (0 differing
pixels), so this pair is a true before/after of the draw code.

### In situ — survey lens

Madrid's roads at 2.6× zoom: rounds give way to curves, and no stroke sits
exactly on a tile centre any more. Plaques, the link row and the estate inks are
untouched.

![roads in situ on the survey lens](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-695-lens-detail.png)

Fit zoom, whole lens: solid = linked, dashed + fainter = cut, sleepers = rail.

![survey lens at fit zoom](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-695-lens.png)

### Phone layout (720×1280)

The same lens and the same strokes on a tall viewport — the key stays docked,
nothing on the lens is hover-only.

![survey lens on a phone viewport](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-695-phone.png)

### Logs

```text
$ gd-tools test tests/test_map_lenses.gd
Total 41 | Passed 41 | Failed 0 | Skipped 0 | Duration 1.56s
[OK] All 41 test(s) passed.

$ gd-tools test tests/test_advanced_start_live.gd tests/test_civilian_turn_rules.gd \
    tests/test_diplomacy_rules.gd tests/test_map_canvas.gd tests/test_map_data_rules.gd \
    tests/test_map_lenses.gd tests/test_map_screen.gd tests/test_map_screen_crown_orders.gd \
    tests/test_map_view_rules.gd tests/test_world_setup.gd tests/test_yarn_plates_rules.gd
Total 769 | Passed 769 | Failed 0 | Duration 26.83s        (CI `tests`: 3m22s, pass)

$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
scripts/map/resource_lens.gd  2/3   (67%)
scripts/map/road_ink.gd      80/85  (94%)
TOTAL                        82/88  (93%)  -> PASS (93% vs 80% required)

$ godot --headless --path . --script res://tools/e2e_smoke.gd
e2e_smoke: all asserts passed                              (6.0s)

$ python tools/lint_arch.py --base-ref origin/main   -> arch-lint OK (RUB-P3-01..05)
$ python tools/lint_docs_words.py                    -> All 40 docs <= 500 words
```

New geometry cases (tests/test_map_lenses.gd) pin the three claims the pictures
make: a turn inks as **one** run whose stroke stays >1.5 px off the grid vertex
(the corner is cut); a straight run bows 0.3–3 px off its chord (off-grid, still
on its own tiles); and a road run and a rail run that share a tile centre still
meet there (distance 0.0). The draw probe now also hosts a turning rail and a
turning cut road, so the dash and sleeper walks run over a bend.

Ink cost is paid on refresh, not per frame: 91 live segments bake in ~0.7 ms and
the lens repaints from the baked runs, so the 10 Hz works repaint only draws.

## Notes

- Meanings are unchanged: linked = solid over a pale underlay, cut = dashed and
  fainter, rail = sleepers, fog = the existing fade. Widths and colours are
  untouched, so plaques and resource emblems read exactly as before (REQ-P1-08).
- Presentation only — no rules, projection, save or input change, and no wiki
  rules page describes stroke geometry today, so the acceptance line "wiki
  updated only if presentation rules are written down later" stays unspent.
- Screenshot frames of the live chart are not pixel-identical between runs (the
  parchment animates); the ink pair above is the deterministic comparison.
