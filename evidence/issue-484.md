# Evidence — issue #484

- Issue: https://github.com/waigore/empires-of-the-sea/issues/484
- PRs: https://github.com/waigore/empires-of-the-sea/pull/558 (merged);
  https://github.com/waigore/empires-of-the-sea/pull/594 (merged);
  https://github.com/waigore/empires-of-the-sea/pull/606 (acceptance)
- Platform(s): headless `tools/ai_vs_ai.gd --ai=full` (shared desktop/mobile AI)

## Expected

200-turn full-AI (seed 1500, Standard): at least one court's hull count rises,
and a warship is laid by a court that has lost one, with the launch explained
in the turn trace (price and chest).

## Acceptance run (PR #606)

```text
Harness: tools/ai_vs_ai.gd --ai=full --turns=200 --seed=1500 --size=1
Elapsed: ~65s · Campaign in progress.

Hull gains and warship launches:
  GAIN Sweden t15: 1 -> 2
  LAUNCH t15 Sweden lays down a Sloop for the fleet: 5500 ducats against a 5500 chest.
  GAIN France t78: 0 -> 1 (lost_before=True; start 2)
  LAUNCH t78 France lays down a Sloop for the fleet: 5500 ducats against a 5500 chest.
  GAIN Sweden t127: 0 -> 1 (lost_before=True; start 1)
  LAUNCH t127 Sweden lays down a Sloop for the fleet: 5500 ducats against a 5500 chest.

Start/end ships:
  England 4→3 · Portugal 3→0 · Spain 3→2 · France 2→1 · UP 2→0 · Sweden 1→1
```

France starts with 2 hulls, loses them, then lays a sloop at t78 against a full
5,500 chest — the issue's "court that has lost one" case. Sweden also rebuilds
after going to zero. Trace lines name price and chest.

## What shipped (stacked)

| Leg | Fix |
|---|---|
| Idle-hull claim | `navy.build` claims treasury (+ materials via `AiClaims.NAVY`), not an idle hull |
| No open warship | Shipcraft + flown types; GPs start with ≥1 warship; research door for Navigation |
| Chest drained | Hull chest as money-goal reserve; aid respects it; defer production/standing while earning |
| No holds / cloth | Seat harbour `PORT_ALLOWANCE`; navy row reserved; objective does not double-book cloth |
| Trace silent | `ai_turn_log` records warship launches even without merchant cargo routes |
| Rebuild after last loss | `PlayerEconomy.shipcraft`; `due` when `own_warships <= 0` (peace or war) |

## Notes

- Unit tests: `test_ai_rules`, `test_ai_planner_rules`, `test_market_economy_rules`.
- Design: [DR-20261114-06](../DR-20261114-06), [DR-20261114-11](../DR-20261114-11).
