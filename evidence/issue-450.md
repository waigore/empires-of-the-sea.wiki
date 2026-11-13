# Evidence — issue #450

- Issue: https://github.com/waigore/empires-of-the-sea/issues/450
- PRs: https://github.com/waigore/empires-of-the-sea/pull/463 (merged — the
  Build/work queue), https://github.com/waigore/empires-of-the-sea/pull/470
  (merged — pending orders in the ledger and the musters)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2, native run at 1280×720.
  The ledger, muster and Gazette are container/tap paths shared by desktop and
  phone; no platform code was touched.

## Expected

Recruit / train / muster / launch are queued orders, not immediate ledger
mutations: they resolve in Build/work at the turn's close, the new unit takes
orders with the next turn, the UI shows what is pending, and the Gazette
announces each delivery the turn it lands.

## Proof

### One turn delivers every queued recruit, and the Gazette names them

`tests/test_map_screen_crown_orders.gd`
`test_a_turn_delivers_every_queued_recruit_and_the_gazette_names_them` queues a
worker recruit, a civilian hire, a regiment muster and a hull launch, then ends
the turn:

- before the turn closes: `recruits.total() == 4`, and the civilian, regiment
  and hull counts are unchanged — **nothing lands at the press**;
- after Build/work: each count is **+1**, the queue is empty, and the sheet
  carries all four kinds (`workerRecruited`, `civilianMustered`,
  `regimentMustered`, `shipLaunched`).

`test_an_order_the_build_work_cannot_pay_is_refused_and_dropped`,
`test_a_worker_order_the_ledger_cannot_pay_is_refused`,
`test_a_hire_the_purse_cannot_close_is_refused` and
`test_a_hull_ordered_at_a_lost_capital_is_refused` cover the re-gate at
resolution (a promise the turn cannot keep is spoken and dropped, never
printed). `tests/test_market_economy_rules.gd` covers the peasant reservation
(`reserved_peasants()` stays 1 while a hull waits, 0 once it lands) and the
queue riding the save.

### Pending recruitment is visible while the order waits

Ledger → WORKERS, one peasant, one regiment and one hull queued: the peasant
row counts **1 arriving** and the block lists each order as arriving next turn.

![ledger workers tab with an UNDER ORDERS block](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-450-ledger-pending.png)

### Gazette announces each completed recruit

Same four kinds of completion on one sheet, in the sheet's voice: the drill
yard's muster (with its christened title), the civilian engaged at the capital,
the hull slid from the slips, and the workshop's finished apprentice.

![gazette sheet with the four Build/work completion lines](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/images/issue-450-gazette-completions.png)

### Logs

Tier-1-shaped run of the five suites that own this behaviour
(`test_map_screen_crown_orders`, `test_economy_screen`, `test_army_orders`,
`test_fleet_orders`, `test_gazette`):

```text
Test Results
 Total ┃ Passed ┃ Failed ┃ Skipped ┃ Duration
   218 │    218 │      0 │       0 │  349.56s
[OK] All 218 test(s) passed.
```

## Notes

- The code shipped in #463 (queue + Build/work pass + Gazette records) and #470
  (pending counts in the ledger, drill yard and slip); this pass needed no code
  change — it verified the acceptance, wrote the wiki follow-up and recorded it.
- Wiki follow-up done: [the-gazette](https://github.com/waigore/empires-of-the-sea/wiki/the-gazette) § Item catalog now lists
  Build/work deliveries, and [workers-and-population](https://github.com/waigore/empires-of-the-sea/wiki/workers-and-population)
  § Phase placement, [military-armies](https://github.com/waigore/empires-of-the-sea/wiki/military-armies) § Home Army,
  [civilian-units](https://github.com/waigore/empires-of-the-sea/wiki/civilian-units) § Training and
  [ships-and-naval](https://github.com/waigore/empires-of-the-sea/wiki/ships-and-naval) § Ship muster and the breaker's yard
  cross-link it. The reading is recorded as
  [DR-20261113-21](https://github.com/waigore/empires-of-the-sea/wiki/dr-20261113-21).
- Screenshots come from `tests/map_shot.gd` harness paths (`recruits=1`,
  `gazette=1`), with the civilian line added to the sample sheet for the shot.
