# Evidence — issue #750

- Issue: https://github.com/waigore/empires-of-the-sea/issues/750
- PRs: https://github.com/waigore/empires-of-the-sea/pull/754 — wiki:
  [DR-20261115-19](../dr-20261115-19), [diplomacy](../diplomacy) § GP–GP
  Rules (Declare War, Alliances, Breaking an alliance, Breaking a pact,
  Join Empire), § Diplomatic Order Types.
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2 (full unit
  suite 3,782 tests + e2e smoke + a 60-turn full-AI observer run,
  seed 1500, Standard size). The rules are shared by desktop and mobile
  (pure `scripts/rules`, no platform divergence).

## Expected (the acceptance clauses)

1. While NAP or Alliance is active, `Declare War` between that pair is
   rejected.
2. Break NAP applies −20 / −3; Break Alliance keeps −50 / −10; alliance
   clears on NAP break (with −50 / −10); NAP survives alliance break; war
   only after Break NAP + ≥1 turn.
3. Alliance offer requires active NAP; GP–GP only.
4. Join Empire offer not gated on NAP/Alliance; AI acceptance uses
   near-defeat or large power gap.
5. Opposite-side war clears NAP + Alliance same turn.
6. Behavior playable on desktop and mobile.
7. Wiki updated.

## Proof

### Logs (unit suites — `gd-tools test`, all green)

```text
test_diplomacy_rules      240 passed — includes:
  test_a_pact_binds_the_war_until_it_is_broken        (clause 1)
  test_an_alliance_binds_the_war_too                  (clause 1)
  test_an_alliance_needs_the_pact                     (clause 3)
  test_breaking_the_pact_costs_the_partner_and_the_web (clause 2: −20/−3)
  test_breaking_the_pact_clears_the_alliance_at_its_price (clause 2: −50/−10)
  test_breaking_the_alliance_leaves_the_pact          (clause 2)
  test_breaking_the_pact_opens_the_war_next_turn      (clause 2: one-turn lock)
  test_the_pact_break_stamp_survives_a_save           (clause 2: migration)
  test_a_duty_join_clears_the_pact_with_the_aggressor (clause 5, call to arms)
  test_intervening_through_a_pact_clears_it_in_the_same_turn (clause 5)
  test_join_empire_is_refused_by_a_great_power_still_holding_its_capital (clause 4)
  test_join_empire_accepts_a_court_that_cannot_stand_alone (clause 4: power gap)
test_ai_campaign_rules    134 passed — Join Empire offered only when the answer
  is plausible; the AI breaks the pact instead of the illegal war
test_ai_rules / test_ai_planner_rules / test_ai_economy_rules /
test_spycraft_rules / test_diplomacy_screen / test_panel_parts_rules /
test_campaign_rules: passed
full suite: 3782 passed, 0 failed (gd-tools, --parallel 4)
e2e smoke: tools/e2e_smoke.gd — all asserts passed
arch-lint OK (RUB-P3-01…05) · docs-lint OK · impact map complete
```

### The full-AI lifecycle (60-turn observer, seed 1500, Standard)

Raw per-turn diplomacy record: [trace](issue-750-trace.jsonl); the
pact/war lines: [break-war summary](issue-750-break-war-summary.txt).
Every pact break is followed by its declaration on a **later** turn —
never the same turn (the lock holds), e.g.:

```text
t 8  France breaks its non-aggression pact with Portugal.
t12  France breaks its non-aggression pact with Portugal.
t13  France declares war on Portugal.
t13  Spain breaks its non-aggression pact with Portugal.
t14  Spain declares war on Portugal.
t12  England breaks its non-aggression pact with United Provinces.
t15  England declares war on United Provinces.
t17  France breaks its non-aggression pact with Sweden.
t19  France declares war on Sweden.
t19  Spain breaks its non-aggression pact with Sweden.
t20  Spain declares war on Sweden.
t22  Spain breaks its non-aggression pact with England.
t23  Spain declares war on England.
t24  England breaks its non-aggression pact with Sweden.
t26  England declares war on Sweden.
```

Pacts are also signed from turn 2 onward (`Spain accepts the
Non-Aggression Pact` ×3 at t2), and re-signed after wars and breaks — the
chain stays alive while the ban has teeth.

## Notes

- Clause 6 (desktop + mobile): the treaties live in pure rules modules
  (`scripts/rules/`) with no platform divergence; the court panel's
  **Break NAP** row is a container+theme row like the existing treaty
  orders, exercised by `test_diplomacy_screen` / `test_panel_parts_rules`
  on the shared UI.
- Clause 7: the wiki edits are in this evidence's PR link list
  ([DR-20261115-19](../dr-20261115-19) and the diplomacy sections).
