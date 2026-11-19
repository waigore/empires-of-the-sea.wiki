# Evidence — issue #1043

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1043
- PRs:
  - **#1047** — the chart half (row, stack, cycle, plate), merged; design
    [DR-20261119-08](dr-20261119-08)
  - **#1051** — the opening-muster half (one home fleet per power), merged
- Platforms: headless unit suites and the e2e smoke (desktop). Pick and cycle
  run through `MapPlayInput.on_tapped` — the one tap path mouse and touch share
  — so phone parity is the same hit test (`REQ-P5-07`).

## Expected

1. Fleets in one sea zone fan out in a short row, or ride one stack, with clear
   nation colours.
2. The player can pick among fleets in the same zone: fan picks plus a stack
   cycle; rival fleets cycle through the stack.
3. The strength plate prints only on the selected top fleet.
4. Every Great Power's opening hulls start in its one home fleet at its capital.
5. Playable on desktop and mobile.
6. Wiki updated for the opening muster and the marker/select rules.

## Proof

![Fan and stack in one sea zone](issue-1043-fan-stack.png)

Three of the crown's squadrons stand in a row off the seat, each with her own
hull; the rivals ride one stacked marker beside them, their unread weight read
as `*`. The picked squadron carries the `3.2` plate; her neighbours do not.

### The chart (merged in #1047)

| test | proves |
|---|---|
| `test_a_tap_picks_the_fanned_squadron_under_the_finger` | two of the crown's squadrons stand at their own drawn steps; a tap at each step picks that squadron |
| `test_a_second_tap_cycles_the_stack` | rival squadrons share one stack: the head draws, the tap picks her, the second tap brings the next forward |
| `test_the_plate_prints_on_the_squadron_in_hand` | the plate prints on the picked squadron and on an unread rival's `*`, never once per hull |
| e2e smoke `step_navy` | the tap path opens the picked squadron's dossier |

#1047's PR body records the impacted set at **2032/2032**, patch coverage
**94%** (167/177 lines).

### The opening muster (#1051)

| test | proves |
|---|---|
| `test_the_opening_muster_moors_one_home_fleet_per_power` | one squadron per Great Power, each in port at its own capital, all its hulls aboard |
| `test_the_opening_home_fleet_carries_her_merchants_holds` | the crown's carrack (3 holds) and Fluyte (4) ride the one home fleet: 7 holds |
| `test_end_turn_restores_orders_and_resolves_battles_off_screen` | a chart with no Great Power capital (the New World at start) musters no opening squadron |

Opening muster, Old World, game start:

| power | station | hulls |
|---|---|---|
| Spain (crown) | in port at Madrid | carrack, sloop, Fluyte |
| England | in port at its capital | galleon, carrack, Fluyte |
| France | in port at its capital | sloop, carrack |
| Portugal | in port at its capital | carrack, carrack |
| United Provinces | in port at its capital | frigate, carrack |
| Sweden | in port at its capital | Fluyte, Fluyte, sloop |

Six squadrons, 15 hulls, **none at sea**. The New World chart opens with no
Great Power sail; a squadron crosses a Passage to reach it.

## Logs

```text
gd-tools test --timeout 600 --parallel 3 <9 impacted suites> tests/test_menu_flow.gd
→ All 1966 test(s) passed.

godot --headless --path . --script res://tools/e2e_smoke.gd
→ PASS (full flow, one turn, save/load, New World switch)

python tools/select_impacted_tests.py --base origin/main --check-complete
→ impact map complete (839 paths)

python tools/lint_docs_words.py      → all 44 docs ≤ 500
python tools/lint_arch.py            → arch-lint OK (RUB-P3-01…05)
```

## Wiki

- [ships-and-naval](ships-and-naval) § Home Fleet: every Great Power's opening
  command in one home fleet; no opening hull at sea; a chart without the
  power's capital musters none for her; the crown opens with 7 holds.
- [ships-and-naval](ships-and-naval) § Fleets in one station and § Sighted
  strength: the row, the stack, the cycle, the pennants and the plate rule
  ([DR-20261119-08](dr-20261119-08)).
- [docs/fleets.md](https://github.com/waigore/empires-of-the-sea/blob/main/docs/fleets.md):
  the opening-muster bullet; the deferred list now reads none.
