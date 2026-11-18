# Evidence — issue #999

- Issue: https://github.com/waigore/empires-of-the-sea/issues/999
- PR: TBD (branch `feat/999-a-war-that-takes-nothing-ends`)
- Platform(s) exercised: ai-bench (`hills eval . -H ai-bench`, seed 1500,
  Standard, 200 turns), unit suite (`tests/test_ai_rules.gd`, 713 tests)

## Expected

From the issue: the AI should leave a war as soon as the war stops paying.
The war-desire mechanic and its weariness already existed, but weariness alone
(1 desire a turn after a 12-turn grace) could not cross the peace bar against
the victory press (+30), and the outmatch exemption read a static power score
as if it were a benefit — so a stronger court stuck in a war that took nothing
never tired. A war that goes pointless must end **within a handful of turns of
the read firing**, no war with recent prosecution may be exited, and the #975
buy-out and #974 rotation must keep their readings.

## Proof

### The read itself (acceptance 3: a prosecuted war is never exited)

Unit coverage in `tests/test_ai_rules.gd` (all green on the branch):

| test | proves |
|---|---|
| `test_a_war_that_takes_nothing_erodes_past_the_window` | the grace and the window are quiet; the first quiet turn past the window costs one step; the erosion grows and stops at the scale |
| `test_a_prosecuted_war_carries_no_pointless_erosion` | an attack inside the window reads as prosecution, carries no erosion, and restarts the clock; the enemy's attacks are not this court's benefit |
| `test_the_attack_note_resets_with_a_new_war_and_rides_a_save` | the note is directional, is cleared by a new war, and survives a save round-trip |
| `test_a_court_that_clearly_outmatches_its_enemy_does_not_tire` | a stronger court prosecuting its war keeps it (the published exemption, now conditional) |
| `test_a_stronger_court_that_prosecutes_nothing_tires_like_any_other` | a stronger court whose war takes nothing reads the erosion and puts peace to the enemy; the trace names `pointless: -N` |
| `test_a_pointless_war_turns_to_peace_a_few_turns_after_the_read` | the planner timeline: inside the grace the war stands, and a few quiet turns after the read fires the peace is composed |

### The frozen-bench reading (acceptance 1 and 2)

`hills eval . -H ai-bench` on the committed tree (seed 1500, Standard, 200
turns) — signed report `reports/ai-bench/latest.json`:

| tree | score | reading |
|---|---|---|
| main (`latest.json` @ #974) | 2373.61 | 15 OW · 6 NW · 4 reg · 3 ships · funded 83.47 |
| this branch | 2357.77 | 15 OW · 6 NW · 4 reg · 3 ships · workers 5 · income 361.55 · funded 83.40 |

The CI floor is 1904.52 (`reports/ai-bench/baseline.json`) and the funded-share
floor 58.00 (`guards.json`).

Against the previous keeper the branch gives back 15.8 points (0.7%): the
provinces (15 Old World, 6 New World), forces, workers, funded share and
colonies are unchanged, the campaign resolves six turns later (t127 against
t121), and the income rate gives back 17. That is the price of the wars the
court now leaves; the arms-before-builds line (journal rows 910-23/910-24)
remains the open lever for the income term.

### The kept behaviours

- The #975 buy-out and the #974 rotation are unchanged: their width of the
  planner is untouched, and the branch's `test_ai_rules` run covers both.
- No declare/peace churn: the pair's truce brake, the 4-turn war cooldown and
  the doubling peace-offer wait are all untouched; the erosion only lowers
  desire, never legality.
