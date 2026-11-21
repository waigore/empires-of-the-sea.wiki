# Evidence — issue #1195

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1195
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1200 (merged, `db3bff28`)
- Platform(s) exercised: desktop window 1280×720 and a phone-shaped 540×960
  window (Godot 4.7.2, llvmpipe under Xvfb); unit suites `test_ledgers.gd` and
  `test_a_map_screen.gd`

## Expected

From the issue: a click on a province row body must not visit. Visit stays and
opens the row's own place and dossier. Visit is an icon-only control about the
close seal's size, ChromeIcons style, with a tooltip. The same dress on every
ledger that used whole-row Visit. Desktop and mobile both playable. Ledger
tests updated.

## Proof

### The cause

A row visited on the mouse **press** and closed the sheet. The **release** then
had no sheet to land on, so it reached `MapCamera._unhandled_input`, which reads
a short press and release as a tap and selects the tile under the pointer.
Visit was right because a `Button` answers on the release, so its release never
reached the chart.

### The probe (real pointer clicks through the viewport; row 0 is Madrid, id 9)

Before (main):

```text
-- CLICK pad at (65.0, 326.0) before=-1
   after=42 open=false
-- CLICK name at (158.0, 314.0) before=-1
   after=7 open=false
-- CLICK visit at (1169.0, 326.0) before=-1
   after=9 open=false
```

After (this PR):

```text
-- CLICK pad at (65.0, 326.0) before=-1
   after=-1 open=true
-- CLICK name at (158.0, 314.0) before=-1
   after=-1 open=true
-- CLICK visit at (1185.0, 326.0) before=-1
   after=9 open=false
```

### Screenshots

![The realm sheet on desktop: one icon-only Visit seal at the right of every row](images/issue-1195-realm-desktop.png)

![The realm sheet on a phone-shaped window: the seal stays inside the row and in thumb reach](images/issue-1195-realm-phone.png)

### Tests

```text
test_ledgers.gd        207 passed
test_a_map_screen.gd   161 passed
```

The new case `test_a_pointer_tap_on_the_realm_row_body_visits_nothing` pushes a
real press and release at the row's name: no province is selected and the sheet
stays open. `_assert_visit_seal` checks the dress on the realm, muster, navy,
eyes, colony and civilian rows: no caption, one glyph, `CloseSeal.SIZE`, and a
tooltip that names the row's own place.

## Notes

- Whole-row Visit is gone from every `LedgerRow` sheet; the row body orders
  nothing.
- Visit is the close seal's sibling: 44×44, the ChromeIcons globe at 26 points,
  its words in a tooltip.
- The glyph: the road medallion read as a blob at 22 points, so the seal wears
  the globe a step larger.
