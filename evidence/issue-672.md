# Evidence — issue #672

- Issue: https://github.com/waigore/empires-of-the-sea/issues/672
- PRs: https://github.com/waigore/empires-of-the-sea/pull/680 (merged, squash `45680d2`)
- Platform(s) exercised: desktop Godot 4.7.2 under xvfb (1280×720, plate 640 pt)
  and the phone arrangement (411×860, plate 387 pt) on the same build; no touch
  hardware run.

## Expected

The Gazette's **The age** tab prints a two-column table — **CROWN** |
**OLD WORLD · TO THE AGE** — one readable row per Great Power, with holdings vs
bar and "N to go" / "on the bar" in a normal horizontal column, the reader's
crown and the leader marked, and the calendar / bar note in the foot
(wiki: victory § Military victory, § Victory Check; DR-20261115-05).

## Reproduction — `main` @ c13f17c

![before: the standing stacks one glyph per line in a strip on the right edge](images/issue-672-before-desktop.png)

`AgeRoom` printed its standing cells with `GazetteParts.label`, which always
sets `AUTOWRAP_WORD_SMART`. A wrapped `Label` reports no minimum width, so the
row's `HBoxContainer` handed the standing cell ~1 px: `28 of 31 · 3 to go`
stacked one letter per line in a strip on the right edge, the rows grew tall,
and the other crowns were pushed out of the sheet. The `OLD WORLD · TO THE AGE`
heading was crushed the same way. The plate grew from 283 pt to 596 pt tall on
the same four rows.

Phone width, same build:

![before: the phone plate is 769 pt tall and the table is unreadable](images/issue-672-before-phone.png)

## Fix

`scripts/ui/age_room.gd`: a table cell is one line (`AgeRoom.cell`,
`AUTOWRAP_OFF`), so the standing column keeps its own width and the name column
takes the rest. A phone plate still breaks a long court name at a word instead
of crushing the standing beside it. The numbers are untouched — the room still
prints exactly the rows `VictoryStandings` hands the end-of-turn check.

## Proof

Same probe (England 28/31 leading, Spain 12/31 the reader's crown, France 25/31,
The Netherlands 20/31), fix branch:

Desktop, 1280×720 (plate 640 pt):

![after: CROWN and OLD WORLD · TO THE AGE read as two columns, one line per row](images/issue-672-desktop.png)

Phone, 411×860 (plate 387 pt):

![after: the phone plate keeps both columns readable](images/issue-672-phone.png)

### Regression test

`tests/test_campaign_rules.gd` →
`test_the_age_room_reads_across_at_both_plate_widths`: mounts the room at the
plate's desktop (640) and phone (288) widths, then reads the laid-out labels —
every standing cell and the heading on one line at their full text width, the
standing's left edge at or past the name's right edge, and no name word broken
mid-glyph.

```text
red  on main       — OLD WORLD · TO THE AGE at 288.0: 18 lines, 1.0 of 138.0
                     28 of 31 · 3 to go:            13 lines, 1.0 of 98.0
                     12 of 36 · 24 to go:           14 lines, 1.0 of 105.0
green with the fix — 1 passed, 0 failed
```

### Impacted suites

```text
gd-tools test tests/test_campaign_rules.gd
184 passed, 0 failed, 0 skipped — 7.34s
arch-lint OK (RUB-P3-01…05)
```

## Notes

Acceptance:

- [x] Age tab shows a readable standings table: every Great Power row with
  holdings / bar / to-go in a normal horizontal column.
- [x] Column heading **OLD WORLD · TO THE AGE** is readable, not vertically
  clipped.
- [x] Both columns lay out as a normal table — no character-wrapped vertical
  strip, no crushed standing column; every crown's name and standing read
  without scrolling into garbled overflow.
- [x] Tests cover the readability (line count, column width, columns side by
  side), not only that the expected strings exist in the node tree.
- [x] Calendar / bar foot still print when present (unchanged; the existing
  `test_the_age_room_prints_every_crown_against_its_own_bar` still passes).
- [x] Desktop and mobile plate widths exercised (640 pt and 387 pt renders,
  288 pt in the regression test).
