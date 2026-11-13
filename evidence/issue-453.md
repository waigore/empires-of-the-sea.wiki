# Evidence — issue #453

- Issue: https://github.com/waigore/empires-of-the-sea/issues/453
- PR: https://github.com/waigore/empires-of-the-sea/pull/455 (merged)
- Platform(s) exercised: macOS arm64, Godot 4.7.2 — the shared desktop/mobile
  core path (no platform code touched). Screenshots at a desktop window
  (1280×1000) and a landscape phone sheet (914×411, compact ledger).

## Expected

- Open ledger → PRODUCTION tab shows Food / Raw / Manufactured / Riches with
  current quantities.
- Manufactured rows adjust desired output for the turn; the assignment respects
  labour + raw materials (and tech gates).
- The stockpile stays visible for the whole time that tab is shown; MARKET and
  WORKERS still work.
- Playable and readable on desktop and mobile.
- Wiki updated only if rules change (none expected — this is a presentation
  redesign).

## Proof

### Screenshots

Desktop ledger (`PRODUCTION` = stockpile, `HAVE`/`NEXT` columns, the Lumber row
set to 3 through its stepper):

![desktop ledger](images/issue-453-desktop.png)

Phone, top of the tab (Food and the raw-material holdings on a compact sheet):

![phone ledger top](images/issue-453-phone-top.png)

Phone, scrolled to `MANUFACTURED` (each good's recipe row with `HAVE`, `SET` and
the −/+ stepper inside the sheet):

![phone ledger manufactured](images/issue-453-phone-manufactured.png)

### Logs

Workshop drive — the stockpile pass reads the page a player reads (holdings,
the phase's promise, each row's ceiling):

```text
playtest: --- the stockpile: holdings, the phase's promise, the ceiling ---
playtest: Grain: have 400, next -68
playtest: Timber: have 0, next +4
playtest: Wool: have 4, next +3
playtest: Gold: have 0, next
playtest: Lumber (Timber): set 0 of a ceiling of 2 (Labour and inputs allow 2 Lumber this turn.)
playtest: Cast Iron (Iron): set 0 of a ceiling of 0 (No labour or inputs spare a Cast Iron this turn.)
playtest: Fabric (Wool): set 0 of a ceiling of 3 (Labour and inputs allow 3 Fabric this turn.)
playtest: Paper (Timber): set 0 of a ceiling of 2 (Labour and inputs allow 2 Paper this turn.)
...
--- playtest_workshop: 48 steps, 0 failure(s) ---
```

A "+" beyond the ceiling is refused, and the row still reports what labour and
inputs allow — the tooltip is the ceiling's own words:

```text
playtest: Steel row one phase in: 3→1t  ·  tips: ... | Labour and inputs allow 3 Steel this turn.
playtest: Lumber row: Lumber (Timber)  ·  tag ""  ·  tips: ... | Labour and inputs allow 2 Lumber this turn.
```

Tier-1 shaped run (impacted suites + `test_mobile_layout`):

```text
┃   972 │    972 │      0 │       0 │   22.75s │
[OK] All 972 test(s) passed.
Patch coverage gate: PASS (97% vs 80% required)
```

E2E smoke: `e2e_smoke: all asserts passed` (the smoke's alloy row still reads its
`2t` wait on the new page).

## Notes

- Sections are the catalogue's own (`CommodityCatalog`), so Food · Raw materials
  · Manufactured · Riches read in wiki order and the empty Luxury/Advanced
  categories are never drawn.
- Food, raw and riches rows are holdings only — no buttons; every Manufactured
  good keeps its recipe rows (fabric keeps wool **and** cotton once Cotton
  Weaving is known), each with the stepper that was on the old tab.
- The next-turn figure is the ledger's existing projection (`stockpile_delta`),
  so the row, the "Next turn" line and the resolved turn agree. The ceiling is
  the projection's post-Consumption store and idle labour less the other rows'
  claims (`ProductionRecipes.allowance`), so the ledger cannot offer a run the
  Production phase would refuse.
- MARKET and WORKERS are untouched; the tab strip, header summary and preview
  are unchanged.
- No wiki rule changed: rules already specified the central stockpile,
  categories and production assignments — this PR is presentation only.
