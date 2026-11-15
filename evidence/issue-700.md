# Evidence — issue #700

- Issue: https://github.com/waigore/empires-of-the-sea/issues/700
- PRs:
  - https://github.com/waigore/empires-of-the-sea/pull/707 — chart cascade: Small `84×56` / Standard `96×64` / Large `128×84` (the fix)
  - https://github.com/waigore/empires-of-the-sea/pull/761 — the band, the preset cascade and the Minor/Tribe book asserted on Standard (remaining acceptance)
- Platform(s) exercised: macOS desktop (headless census, suite, e2e smoke, 12-turn
  Auto drive, GL screenshot 1440×900) and the compact phone viewport the shot
  harness mounts (412×915) — no physical device run this pass.

## Expected

Standard (and the cascaded presets) produce mean land tiles per province in the
wiki's **~30–40** band (tile-map-and-generation § generation inputs) while the
province counts stay OW **60** / NW **30** (game-setup); resource density stays
**~30%** of land; the absolute economy keeps a working Minor/Tribe market book
(#676); and the chart stays playable on desktop and mobile.

## Proof

### Census — seed 1500, `MinorMarket.emit_orders` on each generated world

```
== Small 84x56
  region 0: 60 provinces, land=1523, mean=25.4, resources=445, share=0.292
  region 1: 30 provinces, land=971, mean=32.4, resources=352, share=0.363
  minor/tribe book: 503 offers, 503 units, 16 sellers
== Standard 96x64
  region 0: 60 provinces, land=2260, mean=37.7, resources=666, share=0.295
  region 1: 30 provinces, land=1238, mean=41.3, resources=361, share=0.292
  minor/tribe book: 485 offers, 485 units, 16 sellers
    cotton=1, furs=114, grain=22, horses=13, meat=14, sugarCane=1, timber=305, tobacco=2, wool=13
== Large 128x84
  region 0: 60 provinces, land=4015, mean=66.9, resources=1205, share=0.300
  region 1: 30 provinces, land=1767, mean=58.9, resources=599, share=0.339
  minor/tribe book: 603 offers, 603 units, 16 sellers
```

- Standard's Old World mean is **37.7** — inside the published ~30–40 band
  (was 66.9 on the pre-#700 `128×84` chart). Province counts unchanged at 60/30.
- The New World reads **41.3** at Standard: 30 provinces share a smaller grid,
  so `docs/world.md` documents **30–45** for it. Small sits below the band
  (25.4) and Large above it (66.9) by design — the presets cascade in area.
- Resource **share** on Standard is 0.295 / 0.292 — the published 30% (#676)
  still holds at the smaller chart; absolute rows fell with land (1205 → 666 OW).
- The Minor/Tribe book still carries **485 offers from 16 sellers** with grain
  offered at Standard (603 on the old chart): #676's supply clause survives the
  shrink. Full log: [issue-700-census.txt](issue-700-census.txt).

### Tests (merged on #761)

`gd-tools test --suite test_world_setup` — **91 passed** (6.0 s), including:

- `test_standard_provinces_sit_in_the_published_size_band` — OW mean 30–40, NW
  mean 30–45, counts 60/30.
- `test_the_chart_presets_cascade_from_a_standard_default` — presets grow in
  area, `DEFAULT_SIZE_INDEX` is Standard, `GameConfig`'s own defaults follow it
  (no stale `128×84` literal).
- `test_the_smaller_standard_chart_still_feeds_the_minor_book` — ≥400 units,
  ≥12 selling courts, grain offered.
- `test_the_plot_carries_a_resource_on_three_land_tiles_in_ten` — 30% share plus
  the ≥300-row absolute floor on Standard.

`e2e-smoke` passed on the PR (`tools/e2e_smoke.gd`, all asserts).

### Playable — desktop and phone

![Standard chart, 12-turn Auto drive, 1440×900](issue-700-desktop.png)

- `playtests/playtest_auto_mode.gd` on Standard seed 1500: the Auto seat acts
  every turn through turn 12 (regiments raised, army boarded, expedition sailed
  home) — [issue-700-playtest.txt](issue-700-playtest.txt).

![Standard chart at the 412×915 phone viewport](issue-700-phone.png)

- `tests/auto_shot.gd` at **412×915** builds the same Standard chart with a live
  HUD (cartouche, stats, chart) — the compact layout has nothing that depends on
  the old, larger grid.

## Notes

- The pre-#700 measurements (OW 66.9 / NW 58.9 on `128×84`) came from the issue's
  own impact analysis; the census above re-measures the shipped chart.
- #676 remains open for its own items (200-turn market trace, opening capital);
  this page only re-validates the density and Minor/Tribe supply clauses that
  #700's shrink could have broken.
