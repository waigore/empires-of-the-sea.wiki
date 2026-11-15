# Evidence — issue #726

- Issue: https://github.com/waigore/empires-of-the-sea/issues/726
- Parent: [#725](issue-725) (full proof, screenshots and drive log)
- PRs:
  - https://github.com/waigore/empires-of-the-sea/pull/745 (plaque, pace, log, seat timing, load clears)
  - https://github.com/waigore/empires-of-the-sea/pull/751 (read-only gate)
- Suites: `test_auto_mode` 18/18, `test_mobile_layout` 45/45; tier-1 impacted sets
  green on both PRs (11 and 9 suites).
- Platform(s) exercised: macOS desktop; compact layout at 914×411 (the mobile
  suite's phone viewport).

## Expected

UI and session shell for Auto mode: navbar-equivalent toggle with arm/disarm
prompts, AUTO badge, read-only input gate, speed cycle with icons, action-log
panel chrome, load clears Auto, desktop + mobile layout.

## Proof

- **Toggle and prompts** — the AUTO plaque over the chart asks before it changes
  the seat: `ENABLE` ("the AI takes your seat after this turn…"), `DISABLE`
  ("the AI gives your seat back when this turn ends…"), `CANCEL` changes
  nothing. `test_auto_mode.test_the_plaque_asks_before_it_hands_the_seat_over`.
- **Seat timing** — arming only takes effect at the turn's close; discharging
  serves out the turn in flight and gives the court back on the following turn
  (`test_arming_waits_for_the_turn_to_close`,
  `test_disarming_returns_the_court_at_the_turn_boundary`).
- **Badge and state line** — "hand the seat to the AI" → "arms after this turn"
  → "the AI holds your seat" → "ends with this turn"
  (`test_the_plaque_names_the_seat_state`); the screenshots in
  [issue-725](issue-725) show the plaque, the pace seal and the AUTO gold door.
- **Read-only gate** — the chart still selects but raises no march
  (`test_the_chart_stays_readable_but_raises_no_order`), the province sheet
  raises no order, and the ledger/college refuse every intent
  (`LedgerOrders.seat_held_elsewhere`).
- **Speed cycle and icons** — PAUSE → 1× → 2× → 3× with the vector play/pause
  pictograms (`test_the_speed_seal_cycles_pause_one_two_three`,
  `test_the_plaque_arms_the_seat`).
- **Action log** — the panel carries the seat's own despatches
  (`test_the_crowns_orders_land_and_are_logged`); desktop and phone layout
  screenshots in [issue-725](issue-725).
- **Load clears Auto** — a save taken while the seat is held loads with the
  court in hand and the pace at 1× (`test_a_load_leaves_auto_off`).

## Notes

The control rides the chart's top centre rather than the cartouche: the measured
bar row has no room for another 52-point door without stacking to 98 px at
1280×720, and `test_mobile_layout` asserts both published geometries.
