# Evidence — issue #693

- Issue: https://github.com/waigore/empires-of-the-sea/issues/693
- PRs: https://github.com/waigore/empires-of-the-sea/pull/702 (squash, fix + impact map)
- Platform(s) exercised: desktop Godot 4.7.2 on macOS (`SubViewport` 1280x720 and
  914x411 over the real map screen); no touch hardware run.

## Expected

THE COURTS prints each court's line left-to-right beside its name, wrapped at the
sheet's width, on desktop and phone profiles. Every other HUD sheet's prose reads
the same way, and a layout assertion fails if any of them collapses to a letter
stack.

## Reproduction — `main` @ a67fe3c

Desktop, 1280x720:

![before: THE COURTS stacks one glyph per line](images/issue-693-before-desktop.png)

Phone, 914x411:

![before: the same letter stack on a phone](images/issue-693-before-phone.png)

`scripts/ui/spy_ledger_panel.gd` `_court_row` builds an `HBoxContainer` with a
fixed 96 pt name label and a `UiRowBuilder.wrapped_line` for the court's line.
An autowrapped `Label` reports a **one-pixel** minimum width, and the builder left
`size_flags_horizontal` at its default (FILL, no EXPAND), so the box handed the
line 1 px: `Unobserved — a spy …` stacked 45 single-glyph rows down the margin.
THE NETWORK copy above stayed horizontal because it is a `VBoxContainer` child,
which stretches its children to the sheet width.

Measured on the old builder (probe over the nine HUD sheets at 1280x720, 914x411
and 800x360): the five court lines are the **only** visible autowrapped labels
that collapse — every other sheet's prose already filled its column.

## Fix

`scripts/ui/ui_row_builder.gd`: `wrapped_line` and `serif_wrapped` set
`size_flags_horizontal = SIZE_EXPAND_FILL`, so a wrapped line takes whatever
width its row has left instead of the one pixel its own minimum reports. That
covers the courts and every other sheet's prose in one place (the same failure
mode as the row heading in #669).

`tests/impact_map.toml`: `scripts/ui/ui_row_builder.gd` used to fall through to
the `ui` domain, whose suites never mount a sheet. The new `row_builder` domain
runs the suites that mount the nine HUD sheets, the two that build its widgets
directly, and the plate that prints its serif wrap.

## Proof

Desktop, 1280x720:

![after: five courts read across beside their names](images/issue-693-desktop.png)

Phone, 914x411:

![after: the same rows read across on a phone](images/issue-693-phone.png)

New case `test_every_sheet_reads_its_prose_across_at_desktop_and_phone_widths`
(`tests/test_ledgers.gd`) mounts the map screen in a sized `SubViewport`, opens
all nine HUD sheets, and asserts every visible autowrapped label is at least as
wide as its widest word — plus the courts' rows take the width their name column
leaves and wrap in at most three lines. On the old builder it fails with:

```text
England @(914, 411): the line takes the row's width (1.0 of 754.0)
England @(914, 411): the line wraps in a few rows, not 45
```

Tier-1 shape on the impacted set (9 suites, 809 cases): all pass, 2m15s.
`gd-tools coverage diff --patch` → 2/2 changed lines (100%).
`tools/e2e_smoke.gd` → all asserts passed.
`tools/lint_arch.py`, `tools/lint_docs_words.py`,
`tools/select_impacted_tests.py --check-complete` → clean.

## Notes

Rules are silent on this (UI presentation only), so no wiki rules page changed.

The docked pages the bar's doors open — estates, the realm ledger's economy and
research pages, the court — were probed the same way at 1280x720 and 914x411:
none of them printed a collapsed label. Their prose sits in `VBoxContainer`
columns, which stretch a child to the column width whatever its own minimum
reports, so the collapse needs a row beside a fixed column (the courts, the
`LedgerRow` heading in #669). The nine mounted sheets are asserted; a page that
grows a wrapped line inside a row is covered by the same builder.
