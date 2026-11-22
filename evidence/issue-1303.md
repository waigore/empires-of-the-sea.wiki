# Evidence — issue #1303

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1303
- PR: [#1328](https://github.com/waigore/empires-of-the-sea/pull/1328) (merged 2026-11-22, squash `63dd2cd0`)
- Platform(s) exercised: macOS arm64, Godot 4.7.2 — windowed `SubViewport` shots of
  the live sheet at 1280×800 (0 spies and 2 spies), plus suite `test_ledgers`
  (260 green) and `arch-lint` / `docs-lint`.

## Expected

From the issue:

- The network heading prints **"no spies"**, **"1 spy"** or **"N spies"**.
- The screen state prints a word a player can read (not a bare **"down"**),
  matching the sentence under it.

## Proof

### Before

| Spies | THE NETWORK | THE SCREEN |
|-------|-------------|------------|
| 0 | `0 spys` | `down` |
| 2 | `2 spys` | `up` |

![Before — no spy: 0 spys and a bare down](images/issue-1303-before-none.png)

![Before — two spies: 2 spys and a bare up](images/issue-1303-before-two.png)

### After

| Spies | THE NETWORK | THE SCREEN |
|-------|-------------|------------|
| 0 | `no spies` | `no screen` |
| 2 | `2 spies` | `up at Madrid` |

![After — no spy: no spies and no screen](images/issue-1303-after-none.png)

![After — two spies: 2 spies and up at Madrid](images/issue-1303-after-two.png)

The head line reads with the headings: the empty sheet says
`No spy answers the crown — train one at the capital.`; the two-spy sheet says
`2 spies  ·  shadowing 0 courts  ·  screen up`. The sentence under THE SCREEN
already names the seat (`Screen up at Madrid — +5% …`), so the tally now names
it too.

### Suites

```
test_ledgers  260 passed
  test_the_headings_count_spies_and_name_the_screen
    count_text: 0 -> "no spies", 1 -> "1 spy", 3 -> "3 spies", -1 -> "no spies"
    screen_word: screened -> "up at Cádiz", digest -> "screen up",
                 empty -> "no screen", nameless seat -> "screen up"
  test_the_sheet_headings_read_no_spies_and_name_the_screen
    painted sheet: "no spies" + "no screen" with no spy; no "spys" anywhere;
    "1 spy" + "up at <seat>" with one screening spy
```

## Notes

Copy only. One helper per heading lives in `SpyLedger`
(`count_text`, `screen_word`) and the summary reads both, so the head line and
the headings cannot disagree; the panel asks the projection instead of
formatting its own tally. No rule, order, price, gate or save key changed.
The wiki's rules pages are silent on this copy and stay silent, and
`docs/espionage.md` describes the sheet without quoting the headings, so no
page changed.
