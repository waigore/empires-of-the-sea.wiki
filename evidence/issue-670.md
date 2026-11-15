# Evidence — issue #670

- Issue: https://github.com/waigore/empires-of-the-sea/issues/670
- PRs: https://github.com/waigore/empires-of-the-sea/pull/682 (merged, squash `539718f`)
- Platform(s) exercised: headless Godot 4.7.2 test harness (desktop build of the
  shared map view; the same `MapPlayFocus` path serves touch and mouse, no
  platform-specific code touched)

## Expected

From the issue:

- Ships plaque cycles every own squadron across regions, switching maps when needed
- Troops plaque cycles every own army across regions, switching maps when needed
- Cycle wraps correctly (region A → B → A) with camera focus on the selected piece
- Empty toast only when the player has no pieces of that kind anywhere

## Proof

### Logs

The plaque cycle is driven through the real HUD signals on a mounted two-chart
screen (`tests/test_ledgers.gd`), so the assertions read the same selection and
`region_index` the player's press produces:

```text
test_the_ships_plaque_cycles_every_squadron_across_charts
test_the_troops_plaque_cycles_every_army_across_charts
test_a_press_reaches_squadrons_that_stand_on_the_other_chart
test_an_empty_press_names_a_crown_with_no_pieces_anywhere
```

Focused suite (one boot, 60 cases):

```text
┃ Total ┃ Passed ┃ Failed ┃ Skipped ┃ Duration ┃
│    60 │     60 │      0 │       0 │    9.15s │
[OK] All 60 test(s) passed.
```

Tier-1 shaped run — every suite the impact map selects for this change:

```text
tests/test_advanced_start_live.gd      tests/test_map_canvas.gd
tests/test_civilian_turn_rules.gd      tests/test_map_data_rules.gd
tests/test_diplomacy_rules.gd          tests/test_map_lenses.gd
tests/test_ledgers.gd                  tests/test_map_screen.gd
tests/test_map_screen_crown_orders.gd  tests/test_map_view_rules.gd
tests/test_world_setup.gd              tests/test_yarn_plates_rules.gd

┃ Total ┃ Passed ┃ Failed ┃ Skipped ┃ Duration ┃
│   824 │    824 │      0 │       0 │  171.85s │
[OK] All 824 test(s) passed.
```

`python tools/lint_arch.py --require-rules-tests` → `arch-lint OK (RUB-P3-01…05)`
`python tools/lint_docs_words.py` → `All 40 docs ≤ 500 words.`

## Notes

- The cycle reads both region tables (the rosters the muster roll already
  projects) and hands the next piece to `MapPlayForceLedger.focus` — the jump
  the muster roll's Visit uses — so the chart swaps, the piece is selected and
  the camera follows. Presentation only: no rules, no new selection path.
- An embarked army is left out of the troops cycle; its hulls answer for it in
  the squadron cycle (wiki: ships-and-naval § Naval transport).
- The empty toast now reads "No squadron/army in the crown's service", since the
  plaque has no region qualifier.
- Wiki rules unchanged (HUD presentation; the rules are silent on it).
  `docs/hud-top-bar.md` now says the plaques cross charts.
- No screenshot: the change is a selection/camera cycle with no new chrome; the
  assertions above read the selection and the chart the press lands on.
