# Evidence — issue #1454

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1454
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1456
- Platform(s) exercised: Linux headless (GDScript suites; one official
  200-turn all-AI bench campaign)

## Expected

A Great Power must be at `AT_WAR` with the owner of a foreign province — Great
Power, Minor Nation **or Tribe** — before a march or a naval landing may enter
it as an attack, and `AiInvasionPlanner` must target only Tribes the court is
actually at war with. A newly contacted Tribe at peace is left to diplomacy and
colonisation, so the court's only squadron stays with the colonial voyage
(issue #1429).

## Proof

### Logs

Tier-1 selection for the change (12 suites; the map-screen suite timed out once
under a loaded host and passes alone in 48 s, so it was re-run on its own):

```text
Total: 2984 passed (11 suites)
test_a_map_screen: 179 passed, 0 failed (47.68s)
```

The new cases in that pass:

```text
test_diplomacy_rules: test_a_tribe_province_needs_a_declaration_like_any_foreign_land
                      test_the_bar_names_open_own_and_peace_for_every_owner_type
                      test_the_deed_row_names_every_holder_that_bought_land
test_ai_rules:        test_only_a_declared_enemy_may_be_invaded
                      test_a_peaceful_tribe_coast_is_no_expedition
                      test_the_landing_targets_a_declared_tribe_coast
test_diplomacy_screen: test_a_march_into_a_tribes_land_needs_a_declaration
```

Patch coverage for the PR:

```text
scripts/ai/ai_invasion_planner.gd    1/1  (100%)
scripts/map/map_play_armies.gd       2/2  (100%)
scripts/rules/diplomacy_rules.gd     1/1  (100%)
scripts/rules/invasion_bar.gd        4/4  (100%)
TOTAL                                8/8  (100%)
Patch coverage gate: PASS (100% vs 80% required)
```

The bench campaign the AI-surface check requires (`hills eval . -H ai-bench`,
200 turns, seed 1500, Standard):

```text
score 1165.00   baseline 1012.81
provinces 7     forces 9        funded_pct 87.73 (floor 49.00)
ai-bench-gate: OK score=1165.0044220485397 baseline=1012.811243795764
surface=sha256:1ad52fec947f…
```

`reports/ai-bench/latest.json` is the signed report from that run; its
`details.ai_surface_hash` binds it to this tree's AI surface, and the gate
compares it with `baseline.json`.

## Notes

- Rules: `InvasionBar.read` answers `own` / `open` / `peace` for every owner
  type; `DiplomacyRules.invadable` is that `ok`. The deed exception and its
  refusal are gone; purchased land stays the intervention trial's stake and the
  province sheet's **Deeds** row.
- AI: `AiInvasionPlanner._invadable` is `hostile.has(owner)`, so a peaceful
  Tribe draws no crossing force and no landing site.
- Wiki: [factions](factions) § Tribe, [diplomacy](diplomacy) § Intervention and
  § GP–Tribe Rules, [ships-and-naval](ships-and-naval) § Naval transport, plus
  [DR-20261124-07](dr-20261124-07) superseding [DR-20261120-05](dr-20261120-05)'s
  deed bar.
- Docs: `docs/provinces.md` § The dossier's facts.
