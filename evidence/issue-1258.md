# Evidence — issue #1258

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1258
- PR: https://github.com/waigore/empires-of-the-sea/pull/1281 (merged `05aac71d`)
- Platform(s) exercised: unit suites (`test_ai_rules`, `test_ai_observer`,
  `test_fleet_orders`, `test_naval_rules`, `test_auto_mode`,
  `test_panel_parts_rules`, `test_ledgers` — 1858 tests), signed ai-bench run
  (seed 1500, Standard, 200 turns)

## Expected

From the issue: a sortie is a warship order. A merchant or transport hull that
leaves port moves cargo or a colonist, and the turn trace should say so — a
fleet that is only merchant hulls must not read as a war sortie, and a port
fleet with a convoy hull or a warship must show the move it makes (cargo run,
sortie, or sail home). The coverage gate must be able to tell a warship sortie
from a convoy move.

## Proof

### The hull gate (acceptance 1: the move names itself)

`AiNavalPlanner` gained `KIND_CONVOY = "convoy"`. `_best_target` now returns
no war target for a fleet whose hulls are all merchant — the hull picks no
fight and works no hostile coast. A port fleet of merchant hulls therefore
reads `convoy` instead of `sortie`, and the trace row carries that kind
verbatim: `_record_fleets` in `scripts/ai/ai_turn_log.gd` keys on the row's
own kind (`match`), and `convoy` has its own headline slot
(`convoy sails`) between `build` and `cargo`. Peace and recall legs keep
`home`, as the wiki wording already reads.

Unit coverage in `tests/test_ai_rules.gd` (all green on the merged tree):

| test | proves |
|---|---|
| `test_ai_naval_a_merchant_hull_convoys_instead_of_sortie` | a merchant hull in reach of a weaker hostile squadron hunts nothing — the port's move reads `convoy` |
| `test_a_merchant_fleet_convoys_home_when_no_fight_is_reachable` | with no target ashore the hull convoys home, not a sortie-then-nothing |
| `test_ai_naval_a_merchant_seat_guard_convoys_out_of_the_harbour` | a seat-guard merchant answers its own berth and still names the move `convoy` |
| `test_the_observer_log_names_a_convoy_sail_apart_from_a_sortie` | the observer record bumps `convoy` (not `cargo`) and the row says `convoy sails into …` |
| `test_the_observer_log_reads_a_convoy_dock_at_the_harbour` | a docked convoy keeps its own kind — the dock row is not a war recall |

Wording helpers (fleet dossier / navy pick) learned `_convoy` /
`_convoy_clause` so a sheet names the convoy's move for what it is
(`tests/test_fleet_orders.gd`, `tests/test_ledgers.gd`).

### The coverage gate (acceptance 2)

`scripts/ai/ai_coverage.gd` gained a `navy.convoy` row (`convoy sail`, keys
`["convoy"]`) — a minor rule, counted alongside `navy.sortie` so the gate can
tell a warship sortie from a convoy move.

### The bench reading

Signed `reports/ai-bench/latest.json` on the merged tree (`05aac71d`, AI
surface digest `977b18fc`): score **4102.15** vs CI floor 1904.52, funded
**52.33** vs floor 49, Spain, early win at t186.

### Rules alignment

- Wiki: [ai-architecture](ai-architecture) § Naval policy — "a squadron with
  neither a fight nor a trade coast to work — a merchant-only squadron
  included — sails home" and the hull's own reads; the convoy sail is the
  merchant hull's move named for what it is.
- `docs/ai.md` § Naval planner: "the trace names a merchant's own sail
  `convoy` (#1258)".

## Notes

Both acceptance boxes are covered: the trace names a convoy hull's move
(sail out, dock home) with its own action key and headline, and the coverage
gate counts `navy.convoy` separately from `navy.sortie`. The old galleon
fixtures were warships-in-waiting in these tests; they now use sloops so the
"at war hunts" reading keeps testing a warship, and merchant-hull tests build
on the merchant fixture (faction 0, Cádiz).
