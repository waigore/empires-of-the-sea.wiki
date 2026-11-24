# Evidence — issue #1434

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1434
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1455 (squash `0d4db507`)
- Platform(s) exercised: Linux headless — the tooltip is read off a real
  `GameHud`'s `HudStatChips`; suites and the patch gate ran in the PR's CI
  tier-1 job on GitHub runners.

## Expected (from the issue)

- The chip's number either includes the court's staged orders and the last
  clearing, or its tooltip names both (**not** the auction alone) in one clause.
- A turn where the purse moves more than its income label says is explained on
  the bar without opening the ledger.

## Proof

### The plaque's own tooltip

Text read from `HudStatChips` mounted by a real `GameHud` after each close the
issue reported. A throwaway `extends SceneTree` probe fed the readings and
printed `treasury_chip.tooltip_text`; no string below is hand-written, and the
probe was deleted after the run.

```text
opening       : Treasury 20,000 ducats · +0 per turn from the phases; nothing is staged for the auction after them — open the ledger
turn 6 close  : Treasury 2,157 ducats · -450 per turn from the phases; nothing is staged for the auction after them · last turn the purse moved -11,664 — open the ledger
turn 7 close  : Treasury 744 ducats · -450 per turn from the phases; 2 staged orders and the last clearing (-450) move the purse after the phases · last turn the purse moved -1,413 — open the ledger
turn 8 close  : Treasury 1,879 ducats · -450 per turn from the phases; 1 staged order and the last clearing (+60) move the purse after the phases — open the ledger
turn 9 label  : Treasury 1,879 ducats · +0 per turn from the phases; 1 staged order and the last clearing (+60) move the purse after the phases — open the ledger
```

Turn 6 is the issue's worst line: the label read `-450` while the purse fell
11,664 — the fall is now named on the bar. Turn 8 closed at exactly its label,
so it says nothing about last turn; turn 9's new label neither hides nor
re-judges turn 7's verdict.

### Logs

CI tier-1 on the merged head `8377ae50` (12 impacted suites):

```text
Suites (12):
[OK] All 2513 test(s) passed.
Patch coverage gate: PASS (98% vs 80% required)
```

The two new cases in `tests/test_panel_parts_rules.gd`:

```text
test_the_treasury_plaque_names_what_the_label_leaves_out
test_a_clearing_is_priced_for_one_crown
```

The first CI run on the un-merged branch was cancelled at the 5-minute budget;
the run after merging `main` finished inside it. No assertion failed in either.

## Notes

- `PlaySession.purse_at_close` is derived, not saved: setup, advanced start and
  load each mark the purse the next close measures from, so a load never counts
  the restored purse as a swing.
- `LedgerMarketText.clearing_net` prices one clearing for one crown (its fills
  plus the share its deeds drew) and reads a report whose `fills` is not a
  per-court map as no fills.
- The tooltip cites the rules it listens to: wiki [world-market](world-market)
  § Trade orders and § First right of refusal. No wiki rules text changed —
  this is a reading fix.
