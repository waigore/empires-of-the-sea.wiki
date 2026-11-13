# Evidence — issue #500

- Issue: https://github.com/waigore/empires-of-the-sea/issues/500
- PRs: https://github.com/waigore/empires-of-the-sea/pull/518 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- A court at war with a hostile squadron in reach and a funded build objective
  launches a warship through `FleetYard` in the turn trace.
- A court that loses hulls replaces them before expanding.
- At peace the build objective ranks below economy spends (no idle churn).
- ai-bench report run + regression guard.

## Proof

- `AiObjectivesPlan._navy`: at war, no fighting hull → `navy.build` at utility
  90; outmatched → 70 (both above `navy.sortie`'s 60); cost is the cheapest
  warship the court's techs open (`treasury` price + one `hull` slip). At peace
  nothing is emitted.
- `MapPlayCargoAi._build_warship` launches the strongest warship the purse,
  stores and fields can pay for through `FleetYard`, and the turn trace names it
  ("lays down a Sloop of War for the fleet", `build` action count).
- `test_ai_objective_rules`: priced and ranked per reading; at peace none; a
  rich court at war with a hostile squadron launches a **sloop** through the
  yard (23 cases).
- ai-bench: 3808.69, forces 5 (baseline 3135.05).

## Still open

A 200-turn seed-1500 run launches no warship: rival purses (~2.5k) never reach
the 5,500-ducat sloop, so the aim defers every turn. Making a court **save**
toward the yard is the reserve-claim work in T3 (#498); #484 stays open.
