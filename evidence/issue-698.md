# Evidence — issue #698

- Issue: https://github.com/waigore/empires-of-the-sea/issues/698
- PRs: https://github.com/waigore/empires-of-the-sea/pull/709 (squash-merged
  into `main` as 99b679e)
- Platform(s) exercised: macOS desktop (1280x720, Metal 4.0) and a phone-sized
  viewport (720x1280, compact chrome)

## Expected

From the issue: every resource type in a province prints its own emblem with a
developed / linked / full badge; the province-wide `worked/total` badge, the grey
`+N` overflow and the bottom road-link dashes are gone; unsurveyed ground is an
Explorer icon plus the prospectable tile count and prints nothing when none
remain; the survey key matches the new marks; packing / hit-test / survey tests
are updated; dossier and lens still agree; playable on desktop and mobile.

## Proof

### In situ — desktop, survey lens at 2.4x

Toledo holds two types: a timber emblem with `0/0/3` and a farm emblem with
`0/0/4`, then the Explorer's compass with `8` — the eight tiles this court may
still prospect. Barcelona reads `0/0/30` / `0/0/5` with a compass count of `32`.
No `+N`, no province `x/y`, no dashes row.

![desktop survey plates](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-698-desktop.png)

### Close-up — plates and key

One column per type, the badge beneath it reading built / linked / held, the
compass in its own column so the count never collides with a badge. The key
says "Prospectable — send an Explorer", "Badge: built / linked / held, per
resource type" and "Compass: tiles an Explorer can still read".

![plate and key detail](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-698-detail.png)

### Phone-sized viewport

Same lens at 720x1280: per-type badges and compass counts render on every plate,
and the key sits below the top bar in the compact lane.

![phone survey plates](https://github.com/waigore/empires-of-the-sea/wiki/evidence/images/issue-698-phone.png)

### Logs

```text
# main @ 99b679e, post-merge verification run
gd-tools test tests/test_map_lenses.gd tests/test_map_view_rules.gd
              tests/test_mobile_layout.gd
  Total 141  Passed 141  Failed 0  Skipped 0  Duration 8.05s

# the merged PR's own CI (tier 1) passed before squash-merge:
#   tests (impacted suites + 80% patch coverage), build, e2e-smoke,
#   docs-lint, arch-lint, skills-isolation
```

`ResourceTypes.rows` folds the same `ResourceSurvey` estate rows the dossier
reads (one row per emblem kind, fixed order timber / ore / riches / farm, with
`built <= linked <= held`), so the ledger and the plate cannot disagree; the
hover line names the same rows. `MineralSurvey.unsurveyed_in_province` remains
the single source for the compass count, and the cue hides at zero.

## Notes

- `RoadInk.draw_link` and the plate's `_draw_badge` / `_draw_meter` are gone;
  the built network still inks as road runs under the plates.
- `docs/improvements.md` refreshed for the new plate reading.
- No wiki rules change was needed: the plate is presentation of already
  published prospecting / estates rules.
