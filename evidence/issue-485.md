# Evidence — issue #485

- Issue: https://github.com/waigore/empires-of-the-sea/issues/485
- PRs: https://github.com/waigore/empires-of-the-sea/pull/488 (**merged**)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2, headless. Rival AI only —
  no platform branch touched.

## Expected

(copied from the issue)

- 200-turn full-AI (seed 1500, Standard): a court at war with no reachable
  hostile squadron issues a `raid` order toward a charted hostile coast and a
  blockade is posted on that coast.
- The home squadron still defends its seat when a hostile squadron is in reach
  of it (sortie/pursue wins over raid).

## What changed

1. **The raid leg reaches the home squadron.** `AiNavalPlanner._raid_order`
   refused the home fleet outright (`NavalMovement.is_home_fleet`). With one
   squadron berthed at its seat — the common shape of a rival navy — `orders`
   then fell through to `_home_order`, which answers `{}` for a fleet already in
   port: the block-and-prize branch published in ai-architecture § Naval policy
   was unreachable in every state the campaign visits. It now **sorties** out of
   the seat and takes the raid leg from the water beside its harbour.
2. **The sortie is the rules' own door.** `MapPlayFleetAi` falls back to
   `FleetSortie.apply` when `NavalMovement.apply_move` refuses the move — the
   same one-zone sortie the crown's dossier offers (DR-20261109-17). The AI
   invents no outcome: the sortie spends the turn, makes the hulls sea-going and
   costs the crown its home holds, exactly as for the player.
3. **The seat comes first.** With a hostile squadron afloat beside the port the
   home squadron keeps the harbour instead of raiding (a fight it declines is
   still a threat to its own port), and a hostile **in reach** is still answered
   with a sortie to fight it, so defence outranks the raid. Recorded as
   [DR-20261113-23](dr-20261113-23); the policy text is
   [ai-architecture](ai-architecture) § Naval policy.

## Proof

### Tests

```text
gd-tools test --suite test_ai_rules                131 tests, 0 failures
gd-tools test test_ai_campaign_rules test_fleet_orders   143 tests, 0 failures
CI tests (tier 1 impacted suites)                  pass, 2m09s
CI arch-lint / docs-lint / build / e2e-smoke / skills-isolation  pass
```

New cases in `test_ai_rules`:

- `test_ai_naval_home_squadron_sorties_to_raid_a_hostile_coast` — the planner
  puts a warship-bearing home squadron to sea on the raid leg.
- `test_ai_naval_home_squadron_sorties_to_defend_its_seat` — a hostile in reach
  meets a `sortie`, not a `raid` (replaces `test_ai_naval_never_sorties_the_home_fleet`,
  which asserted the defect).
- `test_ai_naval_home_squadron_keeps_the_seat_when_a_hostile_is_beside_it` — a
  stronger hostile beside the seat keeps the hulls in the harbour.
- `test_map_phase_sorties_the_home_squadron_to_raid_a_coast` — end to end on the
  map pass: sortie out of the port, second leg to the hostile coast, `blockade`
  posted on arrival.

### ai-bench (signed report)

```text
reports/ai-bench/latest.json   score PLACEHOLDER   early win tPLACEHOLDER
reports/ai-bench/baseline.json score 3135.0
```

### 200-turn full-AI campaign (seed 1500, Standard, `tools/ai_vs_ai.gd` footing)

PLACEHOLDER table

## Status of the acceptance items

| Acceptance | State |
|------------|-------|
| A court at war with no reachable hostile squadron issues a `raid` order and a blockade is posted on that coast | PLACEHOLDER |
| The home squadron still defends its seat against a hostile in reach (sortie wins over raid) | **met** (unit + map tests) |
