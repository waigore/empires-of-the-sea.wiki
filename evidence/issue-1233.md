# Evidence — issue #1233

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1233
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1296 (merged, squash on `fix/ai-idle-hull-scraps`)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2, Linux)

## Expected

A court whose muster is food-gated frees the rations (breaks up an idle hull
or provisions the fleet) and raises line regiments again.

## Actual (before)

On seed 1500 / Standard / 200 (`tools/ai_vs_ai.gd --ai=bench`, subject Spain)
the court kept three home hulls that never sailed or fought; their six rations
blocked the muster's harvest gate from t155, the last line regiment fell at
t150, and the conquest froze at 27 of 31 Old World provinces. No AI path ever
read the breaker's yard the rules ship.

## After

- `AiNavy.idle_hull` reads the same gate the muster reads — the harvest slack
  the economy pass notes (`AiState.food_slack`) — and names the lowest-id hull
  of the seat's idle pair: a fleet that sailed this turn, a station-holding
  squadron, a hull with a regiment or colonist aboard and a fed muster keep
  their hulls.
- `MapPlayCargoAi._scrap_idle` walks that hull through the yard's own
  `FleetYard.scrap`: two rations leave the larder's `wanted`
  (`ShipEconomy.food_upkeep_per_ship`), one peasant returns to the pool the
  levy needs. `AiEconomyTrace` names the break-up with the rations it freed.

## Logs

- `tests/test_ai_rules.gd`: **792/792 pass** on the merged tree — five
  reading-guard cases (a carrier, a sailing fleet, a station, an away mooring,
  a missing note), the pass-level order (a food-gated court with a flat purse
  breaks one hull of a pair up, her hand lands in the pool count; a fed
  muster sheathes the arm), and the trace row.
- The original bench stall no longer reproduces on main: the #1292 outmatch
  fix stopped the war churn that froze the conquest, and the same seed now
  wins at t78 (`/tmp` full-AI probe, Spain 31 OW at t78). The valve the fix
  adds is dormant but tested.

## Wiki follow-ups

None — the rules already publish the breaker's yard and the harvest gate;
this is the AI reading them.
