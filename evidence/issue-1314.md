# Evidence — issue #1314

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1314
- PR: https://github.com/waigore/empires-of-the-sea/pull/1321 (`feat/ow-fort-retune`)
- Platform(s) exercised: unit suites (`tests/test_battle_rules.gd`,
  `tests/test_ai_rules.gd`, `tests/test_army_orders.gd`,
  `tests/test_campaign_rules.gd`, `tests/test_ledgers.gd`,
  `tests/test_panel_parts_rules.gd`), headless playtests
  (`playtest_combat_chain`, `playtest_raise_line`, `playtest_province_dev`)

## Expected

From the issue: all Old World GP/Minor non-capitals start at fort level 1 (Wood)
and OW capitals at level 2 (Stone); New World, tribes and colonies stay at 0. A
fort level ≥ 1 blocks unopposed capture — an empty walled province resolves as a
siege, not a walk-in. Max fort level rises from 3 to 5 with the capital's
one-shot tech bump carrying through to L5. The opening Great Power field army
fails against a Wood fort in the large majority of match-ups, deterministically.
Rival `_can_storm` gates respect the wall soak when the garrison is empty.

## Proof

### Start walls (acceptance 1)

| test | proves |
|---|---|
| `test_every_old_world_capital_opens_behind_a_wood_wall` | an OW GP/Minor chart seeds every owned province — the capital at Stone (2), a second non-capital province at Wood (1); bootstrap report counts the walls raised |
| `test_a_new_world_seat_is_left_open` (existing, unchanged) | New World capitals get nothing |
| `test_a_minor_keeps_only_the_wall_it_built` | a Minor's bump is never applied; its seat keeps the Stone start wall |

### Empty walled = storm, not flip (acceptance 2)

| test | proves |
|---|---|
| `test_an_empty_walled_province_is_stormed_not_flipped` | a two-regiment host into an empty L1 province reports DEFENDER_VICTORY with the province unflipped and a named `storm` block; a ten-regiment host over the threshold reports CAPTURE, flips the province and pays the ladder |
| `test_the_opening_gp_muster_cannot_storm_a_wood_fort` | the exact opening roster (2 levies, pikes, arquebusiers, squires = 21 strength) is repelled by an empty Wood fort — deterministic, no RNG |
| `test_unopposed_capture_flips_the_province` (existing, kept) | fort-0 open ground still flips immediately |

### Ladder to L5 and the capital bump (acceptance 3)

| test | proves |
|---|---|
| `test_fort_tables_follow_the_wiki` | MAX_LEVEL = 5; wall HP 40/80/120/160/200; damage reduction 0.10–0.50; costs, turns and tech gates for all five levels |
| `test_a_great_power_fort_tech_lifts_its_capital_once` | the one-shot bump runs Modern (3) → Bastion (4) → Star (5) on the crown's own capital; a repeat study of the same tech moves nothing |
| `test_upgrades_need_their_tech_and_stop_at_the_ceiling` | build validation gates L4/L5 behind the new techs and refuses past the ceiling |
| `test_catalog_holds_the_full_wiki_tree` | the two new techs pass the catalog audit (`TechAudit.EXPECTED_COUNT` 113 → 115) |

### Calibration and the AI gate (acceptance 4)

The scaling formula is one line: **wall HP = 40 × level, guns = level, damage
reduction = 10% × level.** The L1 anchor: the opening GP host's 21 strength
faces a 40 HP wall plus one emplaced Royal Artillery (11) — a 51-strength
threshold the opening roster cannot cross. Stronger rosters cross it and pay
`floor((strength − threshold)/10)` regiments, weakest first. Both `_can_storm`
copies (`AiMilitaryPlanner`, `AiInvasionPlanner`) gate empty-walled targets on
`FortRules.storm_threshold` (wall HP + emplaced battery) instead of free
`true`, so a thin AI host no longer marches into a wall it cannot beat — and
the gate prices the same figure the resolver does, so a march the gate admits
the ladder can never repel. Pinned by
`test_ai_military_prices_an_empty_wall_at_the_storm_threshold`: seventeen levies
(51 strength) are refused, eighteen (54) storm.

## The bench: re-recorded, then un-frozen

The retune moved the whole ai-bench scale. The committed 1904.52 floor was
earned partly by the ungarrisoned walk-in conquests this very issue removes —
origin/main's own report hit the 31-province bar at turn 70 by walking
ungarrisoned land. Re-measured on a recording tree (the new fort rules on
main's unmodified AI surface), main's planners score **1012.81**: the old
floor is unattainable under the new rules by any AI surface. `baseline.json`
is re-recorded on that tree — the same owner-decision shape as #807's
recommittal — with the archive copy at `reports/ai-bench/1314-main-planners-new-rules.json`.

The same measurement exposed a second freeze the walls themselves caused: the
levy's labour floor (`army.min_peasants` 3) blocked the muster whenever the
pool sat at three hands — so the bench court armed nothing and banked for a
hundred and ninety turns (the #995 frozen-court reading again). Lowering the
floor to 1 spare hand un-freezes the levy; the bench court conquests again
(7 → 10 provinces) and scores **1162.29 ≥ 1012.81** (`latest.json`, bound to
the PR tree). The rival `_can_storm` gates and the muster's own storm sizing
live in the PR; the full trace reads in the bench archive
(`reports/ai-bench/1314-ow-fort-retune.json`).

Suite status at PR open: 3327 tier-1 tests green across the 12 impacted
suites; `playtest_combat_chain` runs its full chain including a capital storm
end-to-end; `arch-lint` and `docs-lint` pass. `docs/forts.md` rewritten to the
new table (499 words).

## Linked

- Supersedes #1301 (early Standard victory by walking ungarrisoned provinces).
- Wiki pages updated with this change: [siege-mechanics](siege-mechanics),
  [combat](combat), [tech-tree-military](tech-tree-military),
  [Design Record](design-records), [Design Changelog](design-changelog).
