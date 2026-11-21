# Evidence — issue #1198

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1198
- PR: https://github.com/waigore/empires-of-the-sea/pull/1204 (merged, `34fdcedf`)
- Platform(s) exercised: Linux desktop (1200×800 window); the chart and rules
  suites run headless; phone-sized windows share the same scene and draw path

## Expected

From the issue: own civilians, regiments and fleets should show subtle motion
while they hold an order, so a busy unit reads apart from an idle one.
Moving and working must look different, idle own units must not use the busy
loops, rivals and neutrals are unchanged, and the motion must stay light and
never hide the map.

## Proof

### What the chart paints

| own marker | order | loop |
|---|---|---|
| civilian medallion | work (survey, build, and the rest) | breathing gold halo and a brass bead walking the rim |
| civilian medallion | walking to a tile | the same halo, a step forward and two strokes churning astern |
| army standard | on the march | the same halo, a step forward and churning strokes |
| squadron | sailing or docking | the halo, a step forward and churning strokes |
| squadron | holding a station (patrol, defend, blockade, beachhead) | the halo and the brass bead |

The halo is painted before the marker's own art, so a busy unit keeps its
silhouette. Idle own units and every rival paint nothing new.

### Screenshots

A working crew on the crown's own chart. The medallion wears the pale halo
and its bead; the idle crews around it do not.

![a working crew wears the busy loop](images/issue-1198-chart.png)

A field standard mid-march: halo, forward lean and the wake strokes astern.

![a marching standard](images/issue-1198-march.png)

A squadron holding a station: halo and bead at her berth.

![a squadron on station](images/issue-1198-station.png)

### Logs

The proof suite is `tests/test_order_motion.gd` (13 cases): an idle marker
never beats, a march beats and leans only along its heading, work holds its
berth on a slower beat, each marker paints its own loop, and own crews,
standards and hulls take the loop while a rival's take none.

```text
Test Results
┏━━━━━━━┳━━━━━━━━┳━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━━┓
┃ Total ┃ Passed ┃ Failed ┃ Skipped ┃ Duration ┃
┡━━━━━━━╇━━━━━━━━╇━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━━┩
│    13 │     13 │      0 │       0 │   15.75s │
└───────┴────────┴────────┴─────────┴──────────┘
[OK] All 13 test(s) passed.
```

Every impacted suite was run from `tools/select_impacted_tests.py` and passed:
`test_a_map_screen` (161), `test_campaign_end`, `test_fleet_orders`,
`test_generated_world_rules`, `test_army_orders`, `test_battle_rules`,
`test_civilian_turn_rules`, `test_diplomacy_rules`, `test_map_view_rules`,
`test_naval_rules`, `test_panel_parts_rules` and `test_order_motion`.

## Notes

- Moving and working read apart: a march leans and churns, work and a station
  breathe and turn a bead.
- The loops run on the same draw pass the markers already had, and add one ring,
  two short strokes and one bead per busy marker. Idle markers cost nothing new.
- No input path changed, so the chart stays playable with mouse and touch on
  desktop and mobile.
