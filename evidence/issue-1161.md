# Evidence — issue #1161

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1161
- PR: https://github.com/waigore/empires-of-the-sea/pull/1165 (merged,
  `541482fa`)
- Platform(s) exercised: macOS desktop (1280×720) and landscape phone
  (914×411, subviewport); headless suites and e2e on macOS.

## Expected

From the issue: every dismissible panel shows the same small close icon in its
top-right corner. Tapping or clicking it closes that panel. The rule is written
in docs and enforced by tests. Escape and Back still close. No panel keeps a
text "Close" door or a bare `×` glyph.

## Proof

### The seal

One antique medallion, cut from the shipped `ledger.png` ring so the field and
lighting match the rest of `ChromeIcons`.

![close seal](issue-1161-close-seal.png)

### Desktop ledger

1280×720. The ledger's header ends in the seal; no text Close door.

![desktop ledger](issue-1161-ledger-desktop.png)

### Phone ledger

914×411 landscape. The same seal, still inside the header and thumb-sized.

![phone ledger](issue-1161-ledger-phone.png)

### Tests

`test_panel_parts_rules` mounts every known dismissible panel — bare
`SheetFrame`/`LedgerFrame`, `DossierHeader`, `ProvinceSheetHead`, tech tree,
court dossier, army and fleet dossiers, province and civilian dossiers, estates
card, Gazette, observer province sheet and the sound desk — and fails when:

- a panel has no `CloseSeal`, or more than one;
- the seal is not the last child of its header row;
- a press does not close the panel or emit its close signal;
- a button prints `Close`, `×` or `✕`;
- Escape/Back no longer closes a sheet.

```text
gd-tools test --timeout 300 tests/test_panel_parts_rules.gd
338 tests, 338 passed, 0 failed

impacted suites: 12 suites, 2416 tests, all passed, 2m11s
gd-tools coverage diff --patch --base origin/main
TOTAL 35/35 changed lines covered (100%), gate 80% PASS

e2e_smoke: 316 PASS, 0 FAIL
e2e_auto: 48 PASS, 0 FAIL
```

### Docs

`docs/ui-panels.md` states the rule; the art prompt is recorded in
`tools/art/shell-icons.md`. Docs word lint passes.

## Notes

Shared chrome carries the seal once (`SheetFrame`, `LedgerFrame`,
`DossierHeader`, `ProvinceSheetHead`), so new sheets inherit it. The fleet
drawer's "Close shipyard" label is a disclosure toggle for a list inside the
dossier, not a panel close door, so it keeps its words.
