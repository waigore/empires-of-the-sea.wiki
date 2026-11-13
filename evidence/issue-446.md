# Evidence — issue #446

- Issue: https://github.com/waigore/empires-of-the-sea/issues/446
- PRs: https://github.com/waigore/empires-of-the-sea/pull/459 (merged)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 — the shared desktop/mobile
  core path (no platform code touched). Chart captured at desktop size
  (1280×720, lens zoom ×2); the same emblems draw on the phone layout from the
  same `MapGlyphs`/`Palette` pair.

## Expected

Each resource icon kind uses a distinct colour that reads as that real-world
commodity; players can tell kinds apart at a glance on the resource lens
without relying only on silhouette; status and ownership overlays stay readable
and no longer repaint every kind the same hue; desktop and mobile stay
playable.

## Proof

### Each kind has its own commodity ink

`Palette.RESOURCE_INK` — timber green, iron blue-grey, coined gold, straw:

![the four commodity inks over the five status rings](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-446-emblems.png)

The top row is the plain emblem for each kind. The grid below puts the same
emblems inside the lens's status rings (yielding, under works, vacant, no road,
foreign): the **ring** carries the status, the **fill** keeps the commodity, so
"which good" and "what state" are two separate readings on one badge. A foreign
holding dims the fill 55% toward survey grey — ownership still reads, and iron
stays cooler than straw under the same tint.

### On the chart

The survey lens over Spain with the resource lens on (the Madrid plaque carries
three sheaves, two vacant and one yielding, plus the worked/linked reading):

![the survey lens with commodity-in-coloured emblems](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-446-lens.png)

### The HUD agrees with the chart

The estate ledger row and the province dossier's fallback pictogram read the
same table (`Palette.resource_ink`); the row's status chip and level pips keep
naming the works' state:

```text
$ gd-tools test tests/test_resource_lens.gd tests/test_panel_parts_rules.gd
Total 83  Passed 83  Failed 0  Skipped 0
[OK] All 83 test(s) passed.
```

```text
$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
scripts/map/map_glyphs.gd        7 changed, 6 covered
scripts/map/resource_lens.gd     6 changed, 5 covered
scripts/ui/improvement_row.gd    1 changed, 1 covered
scripts/ui/palette.gd            5 changed, 5 covered
scripts/ui/province_resources.gd 2 changed, 2 covered
TOTAL 19/21 (90%)
Patch coverage gate: PASS (90% vs 80% required)
```

CI on the merged PR: `tests` 1m43s, `e2e-smoke` 24s, `arch-lint`,
`docs-lint`, `build`, `skills-isolation`, `approval-gate` all pass.

## Notes

- Acceptance 1 and 2: four fixed commodity inks, distinct in hue and value
  (timber green / iron blue-grey / coined gold / straw), asserted distinct in
  `test_each_resource_kind_owns_a_distinct_commodity_ink`.
- Acceptance 3: status ink lives on the ring, the disconnected slash, the
  building pulse and the level pips; `Palette.emblem_ink` repaints a fill only
  for a `foreign` holding and then only by dimming it
  (`test_status_ink_rings_the_emblem_without_erasing_the_commodity`).
- Acceptance 4: presentational only — the same drawing path feeds the desktop
  and phone layouts; no input, layout or platform code changed.
- Acceptance 5: no rules changed (icon palette is presentation, and the wiki
  said nothing about it), so no rules page was edited. The Commodity Catalog's
  medallions in the UI are untouched.
- An unknown icon kind keeps the old gold, so a new catalog row never loses its
  mark.
