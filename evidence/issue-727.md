# Evidence — issue #727

- Issue: https://github.com/waigore/empires-of-the-sea/issues/727
- Parent: [#725](issue-725) (full proof, screenshots and drive log)
- PRs:
  - https://github.com/waigore/empires-of-the-sea/pull/745 (seat, staged passes, planner narrowing)
- Suites: `test_auto_mode` 18/18; tier-1 impacted set green (11 suites).
- Platform(s) exercised: macOS desktop (headless 12-turn drive + suites).

## Expected

While Auto is active, the human Great Power plans through the shared AI surface,
player-level actions are applied at the shell's pace and logged, pause holds
mid-sequence, 1×/2×/3× are honoured, and no silent whole-turn dump hides
outcomes.

## Proof

- **One planner surface** — a pass is narrowed to the crown by
  `PlaySession.ai_stage_faction` and `MapPlayCourt.planning_factions`: the same
  `MapPlayArmyAi` / `MapPlayFleetAi` / `MapPlayInvasionAi` /
  `MapPlayColonisationAi` adapters plan the seat, and the rival passes never plan
  it a second time (`test_the_seat_runs_the_rivals_planner_surface`).
- **The crown's own purse** — `MapPlayAuto.ensure_seat_ledger` hands the seat the
  crown's real ledger; the drive shows the treasury falling 20,000 → 5,000 as it
  pays for musters and an expedition (no invented money).
- **Paced passes** — one tick opens the turn and stages the seat's five passes
  (`crews`, `expedition`, `land`, `voyage`, `sea`); the calendar only advances
  once the queue drains (`test_the_turn_waits_on_the_crowns_own_passes`).
- **Visible outcomes** — every resolved order is a line in the Auto log ("Raises
  a regiment — Madrid", "Lands an army — Tikal", "Crosses the Passage"), so a
  turn is never a silent dump (`test_the_crowns_orders_land_and_are_logged` and
  the drive log in [issue-725](issue-725)).
- **Pause and speed** — PAUSE freezes the sequence; 1×/2×/3× map to 1 s / 0.5 s
  / 0.25 s per pass, and a change applies to the next tick
  (`test_the_speed_seal_cycles_pause_one_two_three`,
  `test_the_driver_holds_the_clock_for_a_prompt_and_a_pause`).
- **Drive** — `playtests/playtest_auto_mode.gd`: 12 AFK turns, the crown musters,
  sails, crosses the Passage and lands at Tikal.

## Notes

Granularity is one *pass* per tick: a court that marches three armies records
three lines in one tick. Recorded in the wiki ([Auto mode](../auto-mode)
§ Pacing) rather than implied.
