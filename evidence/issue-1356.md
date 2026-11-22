# Evidence — issue #1356

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1356
- PR: https://github.com/waigore/empires-of-the-sea/pull/1363 (merged as `5cafec76`)
- Platform(s) exercised: headless unit suites (`gd-tools test`), the seed-1500
  full-AI batch (`tools/ai_vs_ai.gd --ai=full`), `arch-lint`, `docs-lint`.

## Expected

From the issue: the drill yard's counsel names the same target the muster pass
works to in the same turn, and a second `AiControl.court(play, faction)` in one
turn reads the same `storm_read` the pass set. `AiConfig` is the court's shared
reading, not a scratch pad a fresh build erases.

## Root cause

`AiControl.court` built a fresh `AiConfig` on every call. The muster pass wrote
its wall reading onto its own build; the counsel, the ledger and the economy
pass each read a fresh build with `storm_read == {}` — so Spain's drill yard
advised 9 regiments while the pass mustered toward 12, and the ledger priced a
third number.

## Proof

### The reading rides one shared config (acceptance 2)

New unit cases in `tests/test_ai_rules.gd` (all green):

| test | proves |
|---|---|
| `test_the_courts_config_is_one_instance_for_every_reader` | the state builds the court's config once and hands the same instance back; a second read sees the storm reading the first noted — `desired_regiments` reads the raised target through it |
| `test_a_court_read_back_hands_the_same_config` | the frozen mainline keeps its own fresh builds (nothing to share), as the bench ships them |

### The counsel names the pass's target (acceptance 1)

The reading is noted on the shared config by `MapPlayArmyMusterAi.muster`
before the plan's own target is computed, so the same number reaches every
reader that opens the court after the pass in the turn:

- the drill-yard counsel (`MapPlayMusterPick`) — the acceptance trace's 9-vs-12
  split is gone;
- the objective ledger (`MapPlayObjectivesAi.court`) — prices the muster row on
  the same reading;
- the economy pass (`MapPlayEconomyCourt._base`) — the muster reserve row reads
  the same target;
- the colonist appetite (`MapPlayColonisationAi._appetite`).

### Suites

Impacted suites green on the branch: `test_ai_rules` (806), `test_ai_observer`,
`test_battle_rules`, `test_civilian_turn_rules`, `test_market_economy_rules`;
`arch-lint` and `docs-lint` clean. CI carried it (PR #1363, all required
checks pass).

### The batch gate

`tools/ai_vs_ai.gd --ai=full` on the branch runs its turn budget without the
reading-splitting behaviour; the container's own gate (all three sub-issues on
one seed-1500 batch) is recorded on the parent's page once #1355 and #1357
land.
