# Evidence — issue #692

- Issue: https://github.com/waigore/empires-of-the-sea/issues/692
- PRs: https://github.com/waigore/empires-of-the-sea/pull/705
- Platform(s) exercised: desktop (1280×720 shot harness), phone geometry (914×411 SubViewport suite), e2e smoke

## Expected

Every door on the cartouche — LEDGER, RESEARCH, COURT, MUSTER, ESTATES, GAZETTE and the crew chip's roster — opens the same full-screen modal: its own canvas layer above the pause menu, a 0.80 wash that takes the pointer, safe-area margins, and back/Close setting it aside. No part-screen side ledger or soft plate remains for those doors. Selection dossiers (province, fleet, army, civilian) stay docked side sheets, because they describe a thing on the chart.

## Proof

### Screenshots

Desktop, 1280×720: `issue-692-ledger-desktop.png`, `issue-692-court-desktop.png`.
Phone, 914×411: `issue-692-estates-phone.png`, `issue-692-gazette-phone.png`.

Each shows the sheet on the modal layer with the bar behind a wash: the bar's doors and the chart take no press while one is up.

### Logs

```text
$ gd-tools test tests/test_mobile_layout.gd
[OK] All 44 test(s) passed.

# test_every_cartouche_door_opens_a_full_screen_modal:
#   LEDGER / RESEARCH / COURT / MUSTER / ESTATES / GAZETTE each open a ModalShell,
#   cover the bar's width, swallow the pointer, and close on back.
```

### Tests

- `tests/test_mobile_layout.gd` — the six bar doors are full-screen modals; each closes on back; the phone lane holds its news while the Gazette is up; ledgers and estates still fit a 914×411 phone.
- `tests/test_campaign_rules.gd` — the Gazette sheet is modal (wash takes the pointer), takes the door's whole room, and never outgrows the screen.
- e2e smoke (`tools/smoke/smoke_hud.gd`, `smoke_turn.gd`) — the estates door opens/closes, the court ledger opens/closes, a resolved turn raises the Gazette sheet and one press sets it aside.

## Notes

`docs/hud-top-bar.md` now states the modal standard for the bar's doors and keeps the docked-dossier rule for Selection dossiers.
