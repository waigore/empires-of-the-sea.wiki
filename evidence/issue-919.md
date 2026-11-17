# Evidence — issue #919

- Issue: https://github.com/waigore/empires-of-the-sea/issues/919
- PRs: https://github.com/waigore/empires-of-the-sea/pull/926 (merged as `eabd06a9`)
- Platform(s) exercised: desktop (macOS, `tests/map_shot.gd` render of the
  capital dossier), headless turn-close probe on the real turn kernel, new unit
  suite, gd-tools impacted suites + patch coverage, `arch-lint`, `docs-lint`.
  Rules-and-state only, so the mobile build reads the same stored `fort_level`.

## Expected

From the issue: every Old World capital province (Great Power and Minor) opens
a campaign at Wood (1), advanced starts included; New World / colonial capitals
get no starting fort; a Great Power's own capital takes a one-shot free step to
Stone / Modern when it researches Mine Engineering / Modern Forts; Minors never
take that step; a siege downgrade after the bump is not restored.

## Proof

### The capital opens behind a Wall (screenshot)

`tests/map_shot.gd … dossier=1 zoom=2` on a new campaign, turn 1 — the crown's
seat, **Madrid**, reads `Fort: Wood fort · 1 emplaced gun`:

![Madrid's dossier on turn 1](images/issue-919-capital-dossier.png)

### The one-shot step at the unlock, and no restore after a siege

Headless probe: a real `MapPlayTurnFinish.run` turn close on the mounted map
screen, with Mine Engineering left 300 RP short (one turn's funding) so the
Research phase completes it. Madrid reads Wood before, Stone the turn the study
lands, and stays unfortified after a siege takes the last gun — a later turn
does not raise it again.

```text
start: turn 1  capital Madrid  fort 1  Wood fort · 1 emplaced gun
assign mine_engineering -> Mine Engineering enters the scholars' study.
progress 1500 / 1800 (funding medium, 300 rp this turn)
after turn 2: researched=true  fort 2  Stone fort · 2 emplaced guns
siege takes the last gun: fort 0
after turn 3: fort 0  No fort
rival England capital London fort 1
```

Full log: [issue-919-bump.log](issue-919-bump.log). A rival's seat is walled at
the start grant and stays at its own level (`London fort 1`).

### Tests

New suite `tests/test_fort_capital.gd` (all green):

```text
Total 9  Passed 9  Failed 0
[OK] All 9 test(s) passed.
```

Full log: [issue-919-tests.log](issue-919-tests.log). It covers the start grant
for GP and Minor seats, the New World chart left open, the grant never lowering
a wall, the GP one-shot step to Stone then Modern, a study with no fort in it,
the Minor exclusion, no post-siege restore, a wall above the unlock left alone,
and the turn close reading both the crown's and the rivals' research reports.

Impacted suites (`test_battle_rules`, `test_generated_world_rules`,
`test_fleet_orders`, `test_market_economy_rules`, `test_naval_rules`):
**1402 passing**. Wider local run (`test_ai_rules`, `test_auto_mode`,
`test_campaign_end`, `test_map_screen`, `test_ledgers`,
`test_civilian_turn_rules`, `test_army_orders`, `test_map_view_rules`,
`test_ai_observer`): **1626 passing**. Patch coverage **86%** (gate 80%),
`arch-lint` and `docs-lint` clean.

## Acceptance walk

- [x] **Old World GP and minor capital provinces start at Wood (1) on new
  campaigns, including advanced starts** — `FortCapital.seed` in the bootstrap
  pass; `test_every_old_world_capital_opens_behind_a_wood_wall`,
  `test_capitals_open_walled_and_a_tier_does_not_pre_bump_them`.
- [x] **New World / colonial capitals are not given this starting fort** —
  `test_a_new_world_seat_is_left_open`.
- [x] **GP research of Mine Engineering / Modern Forts one-shot upgrades that
  nation's capital to L2 / L3 if below** — `FortCapital.apply_research` at the
  turn close; live probe above plus
  `test_a_great_power_fort_tech_lifts_its_capital_once`,
  `test_the_turn_close_lifts_each_courts_own_capital`.
- [x] **Minors never receive free fort upgrades from those techs** —
  `test_a_minor_keeps_only_the_wall_it_built`.
- [x] **Siege downgrade after the free bump is not auto-restored** —
  `test_a_siege_downgrade_is_not_restored` and the probe's turn 3.
- [x] **Behavior playable on desktop and mobile** — rules/state only; the
  dossier, the wall ledger and combat read the same stored `fort_level`.
- [x] **Wiki updated (follow-up)** — [siege-mechanics](https://github.com/waigore/empires-of-the-sea/wiki/siege-mechanics)
  § Fort Levels gained a **Starting walls** paragraph;
  [tech-tree-military](https://github.com/waigore/empires-of-the-sea/wiki/tech-tree-military)
  § Acceptance criteria cross-links it from the fort-prerequisite line, and
  [advanced-starts](https://github.com/waigore/empires-of-the-sea/wiki/advanced-starts)
  § Current product says both presets open walled.

## Notes

An advanced start grants its fixed tech list at setup, which is not a research
unlock: the capitals stay at Wood until the crown researches a fort study in
play, exactly as the issue's first acceptance box reads.
