# Evidence — issue #563

- Issue: https://github.com/waigore/empires-of-the-sea/issues/563
- PRs: https://github.com/waigore/empires-of-the-sea/pull/569 (merged — the
  mount-path suite case), https://github.com/waigore/empires-of-the-sea/pull/572
  (the paint guards)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2, real application flow
  (`scenes/main.tscn`: title → setup → capital chart → crown's charge → map)
  rendered under Xvfb (Mesa llvmpipe, GL compatibility), plus the headless
  suite that gates the mount path.

## Expected

From the issue: after starting a campaign the bottom-left inset shows the
region chart — terrain wash, coast/province/owner ink and the viewport frame —
not the near-black panel of the chrome frame. A suite case on the real mount
path (`MapPlayRegion.mount` → `MapPlaySetup.refresh_region_hud` →
`GameHud.set_minimap`) pins a positive control size, a built texture, and
sampled pixels that are not a solid near-black fill.

## Proof

### The opening screen of a real campaign

Seed 4242, smallest setup size (96 × 64 chart), captured at frame 140 of the
real flow — the minimap inset at bottom left carries the chart.

![the campaign map with the painted minimap inset](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-563-campaign.png)

### The inset itself (frame crop, 3× so the ink reads)

![the inset crop: sea, owner wash, coast and borders, viewport frame](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-563-inset.png)

### Measured at that frame

| Reading | Value |
|---------|-------|
| Frame rect | (18, 604) 250 × 178 |
| Inset rect / size | (26, 612), 234 × 162 — positive |
| Chart texture | built, 96 × 64 (one texel per tile) |
| Texture luminance | mean 0.583, near-black texels 0 / 6144 |
| Projected ink | coast 1 path, 50 province paths, 11 owner ribbon sets |
| Render of the frame rect | mean luminance 0.482; 5817 / 44500 dark pixels — the ink strokes and the frame rule, not a filled box |

The mount path is intact at HEAD, so the reported symptom did not reproduce
here; the check that was missing is the envelope, and that is what the suite
now asserts.

### Suite

`gd-tools test tests/test_map_screen.gd` — 42/42 pass, including
`test_the_minimap_inset_paints_the_chart_on_mount`:

```text
Test Results
 Total  Passed  Failed  Skipped  Duration
    42      42       0        0   182.06s
[OK] All 42 test(s) passed.
```

The case fails on any of the modes the issue lists: a control left at zero
size, a build that never ran (no texture), an ink projection made against a
zero-size control (empty coast/border caches), or a solid near-black fill
(≥ 2 % dark texels, ≤ 8 distinct colours).

## Notes

- `refresh_region_hud` still builds the inset on every region mount and the
  frame only ever shows alongside its child, so the "black box" could only come
  from a build that was skipped, sized to nothing, or painted black — all four
  now have a failing test.
- PR #572 closes the one path that can still produce it in play: `Minimap`
  bakes the chart on the next frame when a model is set but no texture exists,
  refuses a region with no tiles instead of minting a zero-sized texture, and
  draws bare parchment (with the cartouche frame) until the bake lands — so a
  missed mount paints a chart on the following frame rather than the frame's
  dark panel for the campaign. `tests/test_map_view_rules.gd`
  (`test_a_chart_that_never_baked_heals_on_the_next_frame`) pins the heal.
- Acceptance mapping: checkbox 1 (chart after campaign start) — the two
  screenshots and the measured readings above; checkbox 2 (suite regression on
  the mount path) — `test_the_minimap_inset_paints_the_chart_on_mount` in
  `tests/test_map_screen.gd` (#569), plus the self-heal case in
  `tests/test_map_view_rules.gd` (#572).
