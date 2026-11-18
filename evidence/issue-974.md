# Evidence — issue #974

- Issue: https://github.com/waigore/empires-of-the-sea/issues/974
- PR: (filled when opened — the re-fielded host, `feat/974-re-field-the-host`)
- Platform(s) exercised: ai-bench (`hills eval . -H ai-bench`, seed 1500,
  Standard), headless bench trace (`tools/ai_vs_ai.gd --ai=bench`, frozen
  `baseline_planners` @ `2c382bb2` via `tools/sync_ai_mainline.py`), unit
  suites (`tests/test_ai_rules.gd`)

## Expected

From the issue: the rival AI exercises split and/or combine so a field army
can be re-formed or reinforced from the Home Army's mustered mass — the
second cut (the guard is a condition, not a lifetime lock) and/or the rotation
(an under-strength field army marches home, combines into the Home Army, and
the court splits a full-strength replacement).

## Proof

### The planner and the map layer (acceptance 1)

Unit coverage in `tests/test_ai_rules.gd`:

| test | proves |
|---|---|
| `test_ai_military_cuts_a_second_field_force_at_target` | a Home Army at the court's war target (9) cuts 8 even while a field army stands — the guard keeps 1 |
| `test_ai_military_does_not_split_twice` (existing, unchanged) | below target the published lock stands: no second cut from a Home Army still building |
| `test_ai_military_rotates_an_under_strength_army_home` | the smallest field army's one march is `rotate_home` to the seat while the Home Army holds mass above the guard |
| `test_ai_military_rotates_only_from_mustered_mass` | a lone-guard Home Army leaves its field army in the field |
| `test_a_rotated_army_folds_into_the_home_army` | the map layer folds the rotated army into the Home Army through the published combine (the standard leaves the roster, the trace names `combine`) |

### The frozen-bench reading

`hills eval . -H ai-bench` on the committed tree (`feat/974-re-field-the-host@139dc77c`),
seed 1500, frozen `baseline_planners` @ `2c382bb2` — signed report
`reports/ai-bench/974-01-re-field-the-host.json`:

| tree | score | reading |
|---|---|---|
| main + #975 (022) | 2066.89 | 17 OW · 0 NW · 5 reg · 3 ships · workers 3 · income 163.08 |
| **this PR (974-01)** | **2373.61** | **15 OW · 6 NW · 4 reg · 3 ships · workers 5 · income 378.5 · funded 83.47** |

**+306.7 over the #975 keeper — the 2153.73 crown gate is cleared** (+219.9)
and the New World lands (6 provinces × 50). The income flow more than doubles
as the colonies feed it, and the worker pool grows 3 → 5. `passed: true`
(≥ the 1904.52 baseline; guards floor 58 held at 83.47). The trade the lever
makes is honest and visible: one Old World province (17 → 15) buys six New
World ones.

### The trace, on the frozen bench

Headless `tools/ai_vs_ai.gd --ai=bench` (seed 1500, mainline synced to the
frozen `2c382bb2`), `run_00_turns.jsonl` read for Spain (faction 0):

- **The re-fielding cycle runs all game**: Spain's split counter reads **6**
  (the published surface cut once and never again), its march counter 13 —
  the rotation marches and the combine rows ride the same counter — against
  the #975 trace's single opening cut.
- **The host crosses and storms again.** At t14-15 the expedition crosses
  the Passage with an army aboard (`Spain's expedition crosses the Passage`),
  at t17 it lands at Cusco, and the re-formed host storms Chincha (t18),
  Arequipa (t19), Acoma (t22), Zuni (t23), Cochiti (t24) — **six New World
  provinces by t24**, the conquest capacity the issue called frozen for 180
  turns.
- **The buy-out holds underneath**: the footing reads `peace` from t26 (two
  standing wars, both colonial), the crown re-declarations stay
  truce-cadenced (t52, t56, t83, t87, t114, t118 — one turn past each truce
  expiry, bought out again), and the purse keeps its ~570 saving line with
  the 2,200 war chest back in the reserve read.
- The worker pool grows 3 → 5 and the income flow more than doubles
  (163.08 → 378.5) as the colonies feed the extraction economy. The trade is
  visible: 17 → 15 Old World provinces buys 6 New World ones.

### The second seed

Seed 1501 spot-check (unofficial param, same instrument and scoring):
**1941.32 — byte-identical to both main and the #975 branch** (13 OW · 8 NW ·
4 reg · 10 workers on each). The lever is inert on that map — its Spain
holds no home mass to rotate and no crown-war stall to buy out — so the
+306.7 on seed 1500 carries no second-seed cost.
