# Evidence — issue #485

- Issue: https://github.com/waigore/empires-of-the-sea/issues/485
- PRs: https://github.com/waigore/empires-of-the-sea/pull/488 (**merged**),
  https://github.com/waigore/empires-of-the-sea/pull/492 (**merged** — the
  ai-bench report re-bound to the merged AI surface)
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
gd-tools test --suite test_ai_rules                       131 tests, 0 failures
gd-tools test test_ai_campaign_rules test_fleet_orders    143 tests, 0 failures
CI tests (tier-1 impacted suites, PR #488)                pass, 2m09s
CI arch-lint / docs-lint / build / e2e-smoke / skills-isolation   pass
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
reports/ai-bench/latest.json   score 3843.2   provinces 31   early win t69
reports/ai-bench/baseline.json score 3135.0
ai-bench-gate: OK score=3843.19 baseline=3135.05 surface=sha256:7372e2da…
```

The score is unchanged from the pre-change report: the bench crown wins at turn
69, before the raid leg alters its trajectory. The report is re-bound to the
merged AI surface by #492, so the gate is green on main again.

### 200-turn full-AI campaign (seed 1500, Standard, `tools/ai_vs_ai.gd` footing)

Same harness and footing as the issue's baseline (six planning crowns, no
winner, "Campaign in progress"). The run was instrumented with a temporary
print of the applied naval order and of every blockade the station pass posts;
the print is not part of the shipped change.

```text
ORDER   turn=1  faction=0  kind=raid    fleet=1  zone=7  threat=0  home=false
STATION turn=2  faction=0  fleet=1  province=37  zone=7
BLOCKADE turn=3 faction=0  region=0  province=37  hostile=true  zone=7
ORDER   turn=3  faction=2  kind=raid    fleet=4  zone=3  threat=0  home=true
STATION turn=5  faction=1  fleet=8  province=1  zone=1
STATION turn=5  faction=2  fleet=9  province=2  zone=2
BLOCKADE turn=6 faction=1  region=1  province=1  hostile=true  zone=1
BLOCKADE turn=6 faction=2  region=1  province=2  hostile=true  zone=2
STATION turn=6  faction=0  fleet=1  province=4  zone=7
BLOCKADE turn=7 faction=0  region=0  province=4  hostile=true  zone=7
ORDER   turn=15 faction=4  kind=pursue  fleet=11 zone=3  threat=3  home=false
ORDER   turn=16 faction=4  kind=pursue  fleet=11 zone=1  threat=3  home=false
STATION turn=17 faction=0  fleet=1  province=12 zone=7
BLOCKADE turn=18 faction=0 region=0  province=12 hostile=true  zone=7
ORDER   turn=19 faction=0  kind=home    fleet=1  zone=9  threat=0  home=false
PROBE_DONE turns=201 sorties=5 blockade_posts=5
```

- **A home squadron takes the raid leg.** `ORDER turn=3 faction=2 kind=raid
  home=true` — France's home squadron puts to sea on a raid order, the order
  kind the issue reports as never issued.
- **The raid becomes a blockade on a hostile coast.** Spain's raider is ordered
  to zone 7 on turn 1, the station pass posts a blockade at province 37 on turn
  3 (`hostile=true`), and the same squadron works two further hostile coasts
  (provinces 4 and 12) by turn 18. Five blockades on hostile coasts in the run
  against **zero** in the issue's baseline.
- **Defence still outranks the raid.** Two `pursue` orders (United Provinces,
  turns 15-16) and the unit tests above: a hostile in reach is fought, not
  blockaded around.
- Final standing: England 13 / Spain 13 / United Provinces 10 / France 10 /
  Portugal 9 / Sweden 0 Old World provinces, no winner at the cap — the same
  shape as the baseline, so the raid leg did not distort the campaign.

## Status of the acceptance items

| Acceptance | State |
|------------|-------|
| A court at war with no reachable hostile squadron issues a `raid` order and a blockade is posted on that coast | **met** — `ORDER … kind=raid` (t1, t3) and five `BLOCKADE … hostile=true` posts (t3-t18) in the 200-turn run |
| The home squadron still defends its seat against a hostile in reach (sortie wins over raid) | **met** — unit + map tests; `pursue` orders in the campaign |
