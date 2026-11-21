# Evidence — issue #1196

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1196
- PR: https://github.com/waigore/empires-of-the-sea/pull/1205 (branch `feat/1196-production-columns`)
- Platform(s) exercised: suite (`tests/test_mobile_layout.gd`, point-sized
  SubViewports at 1280×720 and 914×411), e2e smoke
  (`tools/smoke/smoke_turn.gd`), docs/arch lints

## Expected

From the issue: the PRODUCTION page should read in three columns on desktop
(Food | Raw materials | Manufactured) with Riches in a fourth strip, two columns
on a phone, and a normal desktop sheet should show the standard catalogue
without scrolling. Category hint tooltips stay on the headings, and the
Queue-all press goes away — players set runs row by row.

## Proof

### The page is a grid now

| reading | before (`main`) | after |
|---|---|---|
| page height, 1280×720 sheet | 1404 px (3× the sheet's 457 px window) | inside the 457 px window (asserted: `body.get_combined_minimum_size().y <= scroll.size.y`) |
| columns, atlas | one stack of 4 sections | 3 columns (Food, Raw materials, Manufactured) + Riches strip |
| columns, phone (914×411) | one stack | 2 (holdings, then the workshop) + Riches strip |
| − / + height, phone | 38 px | 40 px (`ROW_HEIGHT`, `REQ-P5-07`) |
| Queue-all press | `Queue all ready (N)` + priced line | gone (`ProductionBatch` keeps only `allowance`/`budget`) |

### The suite

`gd-tools test tests/test_mobile_layout.gd` — 56 passed:

| test | proves |
|---|---|
| `test_the_stockpile_page_reads_in_three_columns_on_desktop` | three columns stand side by side, Riches sits under them, and `body.get_combined_minimum_size().y <= scroll.size.y` at 1280×720 |
| `test_the_stockpile_page_keeps_two_columns_on_a_phone` | two columns at 914×411 and every stepper is a 40 px tap |
| `test_the_manufactured_captions_sit_above_their_figures` | HAVE/SET share the x of the figures on every recipe row, at both sizes |
| `test_a_stepper_press_keeps_the_ledger_open_on_production` | a real tap on − / + sets the run, the sheet stays open on PRODUCTION |
| `test_the_stockpile_page_carries_no_queue_all_press` | no `RaiseBatchPress` and no `Queue all` line on the page |
| `test_the_stockpile_tab_fits_a_phone_width` | the columns still fit the phone's tab width (no sideways scroll) |

### The e2e smoke

`tools/smoke/smoke_turn.gd` no longer looks for the press; it asserts the page
sets runs one row at a time. The ledger closes cleanly after the turn's orders
(smoke green in CI).

### Lints

`python tools/lint_docs_words.py` (docs/economy.md 499 words) and
`python tools/lint_arch.py` (RUB-P3-01…05) both clean.

## Not done

No screenshot: the sheet is drawn by Godot and the drives run headless. The
numbers above are read from the same panel the player sees
(`get_combined_minimum_size`, `get_global_rect`) at the exact point sizes the
phone and atlas profiles use.
