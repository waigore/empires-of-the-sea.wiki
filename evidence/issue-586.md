# Evidence — issue #586

- Issue: https://github.com/waigore/empires-of-the-sea/issues/586
- PRs: [#588](https://github.com/waigore/empires-of-the-sea/pull/588) (bar-only chrome + movable plates), [#589](https://github.com/waigore/empires-of-the-sea/pull/589) (drag clamp keeps a grabbable strip)
- Platform(s) exercised: desktop 1280×720 render; phone 914×411 render (SubViewport); phone/tablet/desktop geometry asserted by `tests/test_mobile_layout.gd`

## Expected

Idle map carries no non-navigation chrome; Estates, Gazette and End Turn live on
the top bar; opened plates can be moved aside; the bar stays compact and
tappable; `REQ-P1-07` / `RUB-P1-07` and `docs/hud-top-bar.md` say so.

## Proof

### Screenshots

Idle desktop map — the cartouche now carries ESTATES and GAZETTE beside the
other command seals, END TURN closes the row, and nothing floats on the chart
below the bar (the old estates toggle and Gazette seal are gone):

![idle bar](images/issue-586-idle-bar.png)

Estates ledger dragged by its masthead (grip at the header's left) — the card
moves off the chart it covers, and the wash is light enough to read the map
beside it:

![estates dragged](images/issue-586-estates-dragged.png)

Gazette dragged by its masthead — the printed sheet follows the pointer and the
map stays readable to its left:

![gazette dragged](images/issue-586-gazette-dragged.png)

Phone (914×411, compact) — the measured second row takes the stat plaques, the
command seals keep their medallions, and END TURN keeps its word:

![phone bar](images/issue-586-phone-bar.png)

### Logs

```text
$ gd-tools test --coverage --parallel 4 <20 impacted suites>
899 passed, 0 failed   (242 s, tier-1 budget 5 min)
Patch coverage gate: PASS (94% vs 80% required)

$ gd-tools test tests/test_mobile_layout.gd
42 passed, 0 failed
  test_estates_and_gazette_doors_live_on_the_bar
  test_end_turn_is_the_bars_gold_door
  test_opened_plates_can_be_pushed_aside
  test_phone_chrome_fits_the_screen   (bar 56 px or the measured 98 px)

$ godot --headless --path . --script res://tools/e2e_smoke.gd
e2e_smoke: PASS estates door on the bar
e2e_smoke: PASS estates ledger opens
e2e_smoke: all asserts passed   (8 s)

$ python tools/lint_arch.py
arch-lint OK (RUB-P3-01…05).
$ python tools/lint_docs_words.py
All 37 docs ≤ 500 words.
```

## Notes

- **Idle map** — `HudLayout.LEFT_RAIL` is 0; the estates toggle and the rail
  Gazette seal are deleted, not hidden. Only zoom, minimap and the lens key sit
  on the chart.
- **Bar** — `EstatesSeal` / `GazetteSeal` use the same dress helper as every
  other command seal; `EndTurnDoor` is the row's gold door (140×44, 104×44
  compact) and keeps the `CAMPAIGN ENDED` state.
- **Movable plates** — `ModalDrag` moves the estates card, Gazette, battle
  plates and the roster/muster/court sheets by their grip/header, and the four
  side dossiers by their own chrome. A press takes the plate off its dock
  tween, the clamp keeps a 160×48 strip on screen, and a closed plate returns to
  its layout place. Godot's touch→mouse emulation gives one pointer path for
  desktop and mobile.
- **Docs** — `REQ-P1-07` and `RUB-P1-07` extended with the soft map-readability
  guidance; `docs/hud-top-bar.md` rewritten for the new row and the movable
  plates. Wiki Game rules unchanged (presentation only).
