# Evidence — issue #669

- Issue: https://github.com/waigore/empires-of-the-sea/issues/669
- PRs: https://github.com/waigore/empires-of-the-sea/pull/675 (merged, squash `1a1e137`)
- Platform(s) exercised: desktop Godot 4.7.2 under xvfb (1024 pt) and the
  compact / phone arrangement (411 pt) on the same build; no touch hardware run.

## Expected

The role name reads left-to-right on one line beside the status chip
(`Explorer` then `IDLE`); the chip never sits on the name, and desktop and
compact rows both keep the name readable.

## Reproduction — `main` @ a905bc9

![before: the role stacks a letter per line, the IDLE chip on the stack](images/issue-669-before.png)

The shared `LedgerRow` heading set `AUTOWRAP_WORD_SMART` on the serif name
inside the `HBoxContainer` that also holds the chip. A wrapped `Label` reports
no minimum width, so the box handed the name one glyph: `Explorer` stacked
eight lines and the `IDLE` chip landed on the middle of the stack. Every sheet
the skeleton prints was affected — muster, provinces, the eyes, the command
pool, the navy and Crown's People.

## Fix

`scripts/ui/ledger_row.gd`: the heading is one line (`AUTOWRAP_OFF`), the chip
follows it. `scripts/ui/ledger_row.gd` also moved off the
`scripts/ui/ledger_*.gd` -> `economy_ui` glob, whose suites never build a
`LedgerRow`, onto a small `ledger_row` domain of the suites that mount rows.

## Proof

Same probe (`CivilianRosterRow`, one idle Explorer and one working Merchant),
fix branch:

Desktop, 1024 pt:

![after: Explorer IDLE and Merchant AT WORK read across one line](images/issue-669-desktop.png)

Compact / phone, 411 pt:

![after: compact rows keep the name on one line with the chip beside it](images/issue-669-phone.png)

### Regression test

`tests/test_ledgers.gd` →
`test_every_ledger_row_keeps_its_name_on_one_line_beside_its_chip`: all six
`LedgerRow` classes at a 640 desktop and a 411 phone width, asserting one line,
the name wide enough for its own text, and the chip's left edge at or past the
name's right edge.

```text
red  on main       — Nueva Cádiz at 640.0: 12 lines, name 1.0 of 99.0
                     Spy — Nueva Cádiz: 12 lines, name 1.0 of 157.0
                     The Old Guard:    12 lines, name 1.0 of 116.0
green with the fix — 1 passed, 0 failed
```

### Impacted suites

```text
gd-tools test tests/test_ai_rules.gd tests/test_ledgers.gd \
  tests/test_map_screen_crown_orders.gd tests/test_mobile_layout.gd \
  tests/test_naval_ledger.gd tests/test_town_ledger.gd --parallel 2
434 passed, 0 failed, 0 skipped — 50.85s
arch-lint OK (RUB-P3-01…05) · docs-lint: All 40 docs ≤ 500 words
```

## Notes

Acceptance:

- [x] Role name displays horizontally beside the status chip on desktop.
- [x] `IDLE` / `AT WORK` chip no longer overlaps the name.
- [x] Compact / mobile Crown's People rows read the same way (411 pt render).
- [x] Other `LedgerRow` sheets spot-checked: the regression test builds
  muster, province, eyes, command, navy and civilian rows at both widths.
