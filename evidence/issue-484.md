# Evidence — issue #484

- Issue: https://github.com/waigore/empires-of-the-sea/issues/484
- PRs: https://github.com/waigore/empires-of-the-sea/pull/558 (merged);
  https://github.com/waigore/empires-of-the-sea/pull/594 (merged);
  https://github.com/waigore/empires-of-the-sea/pull/606 (merged);
  https://github.com/waigore/empires-of-the-sea/pull/609 (acceptance)
- Platform(s): headless `tools/ai_vs_ai.gd --ai=full` (shared desktop/mobile AI)

## Expected

200-turn full-AI (seed 1500, Standard): at least one court's hull count rises,
and a warship is laid by a court that has lost one, with the launch explained
in the turn trace (price and chest).

## Acceptance run (PR #609)

```text
Harness: tools/ai_vs_ai.gd --ai=full --turns=200 --seed=1500 --size=1
Elapsed: ~69s · Campaign in progress.

Hull gains and warship launches:
  GAIN Portugal t133: 0 -> 1 (lost_before=True; start 3)
  LAUNCH t133 Portugal lays down a Sloop for the fleet: 5500 ducats against a 5500 chest.

Start/end ships (sample):
  England 4→3 · Spain 3→2 · Portugal 3→1 · France 2→2 · UP 2→0 · Sweden 1→1

Portugal aids while fleetless: none (yard chest held; #580/#484).
```

Portugal starts with 3 hulls, loses them, then lays a sloop at t133 against a
full 5,500 chest — the issue's "court that has lost one" case. Trace line names
price and chest.

## What shipped (stacked)

| Leg | Fix |
|---|---|
| Idle-hull claim | `navy.build` claims treasury (+ materials via `AiClaims.NAVY`), not an idle hull |
| No open warship | Shipcraft + flown types; GPs start with ≥1 warship; research door for Navigation |
| Chest drained | Hull chest as money-goal reserve; diplomacy reads `hull_chests`/`warships` so aid respects it |
| No holds / cloth | Seat harbour `PORT_ALLOWANCE`; navy row reserved; objective does not double-book cloth |
| Trace silent | `ai_turn_log` records warship launches even without merchant cargo routes |
| Rebuild after last loss | `PlayerEconomy.shipcraft` (sloop from any warship); `due` when `own_warships <= 0`; `hull_held` keeps chest when fleetless |

## Notes

- Unit tests: `test_ai_rules`, `test_ai_planner_rules`, `test_ai_campaign_rules`, `test_market_economy_rules`.
- Design: [DR-20261114-06](../DR-20261114-06), [DR-20261114-11](../DR-20261114-11).
