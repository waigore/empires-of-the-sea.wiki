# Evidence — issue #1432

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1432
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1481 (**merged** `4f88bae4`) · stacked [#1482](https://github.com/waigore/empires-of-the-sea/pull/1482) (**merged** `61d23244`)
- Platform(s) exercised: desktop macOS, headless drives (`tools/ai_vs_ai.gd`, `playtest_standard_campaign.gd`)

## Expected

A court banking for its conquest keeps the muster's own floor in the fields: a
200-turn seed-1500 full-AI run musters after turn 4, and no court's pool is
pinned at the levy floor alone for the whole age. Wiki follow-up: ai-architecture
states one floor, not two.

## Proof

### The freeze, before (seed 1500, 60 turns, main @ 3a1c02a6)

Peasant pool per court (`last.flow.pool.peasants`):

```text
t2   5 4 5 5 5 5     t10  2 2 2 2 2 2     t60 3 2 2 4 4 2
```

Every muster.line row after t4 blocked: `the labour floor holds: no spare hand
for the levy` (257 rows in 60 turns). `reinforce` orders: 18, all t2–t4.

### After the fix (same run, PR #1481)

```text
t20  2 2 4 2 4 2     t50  4 2 4 4 4 2     t100 10 2 4 4 4 2
```

- Labour-blocked muster rows 257 → 208 in the 60-turn window; the muster now
  prices a chest instead of labour-blocking (`muster.line treasury 1009/2200
  deferred`).
- Two courts stay at 2 on a **negative harvest** (−9, −5 rations) — the
  food-starved surface #1433 covers ("the starving seat sheds the mouths its
  land cannot carry", merged #1468), not a ladder freeze.

### 200 turns, both seeds (merged tree, seeds 1500 + 1501)

- Seed 1501 **musters after turn 4**: France raises lines at t111 and t124 —
  3 funded `muster.line` rows past t4, the first post-t4 musters in a
  200-turn run on this surface.
- Seed 1500: the muster still does not fire after t4 — the age's next gate is
  the money chain's own. The chest filled at war (499 → 1,152 over t40–t50,
  ≈ +65 a turn), then the #603 re-route latched it (`muster out of reach 40
  turns`) and the re-routed college burned the fill back to 356; with the low
  water set at the old fill, a spend-mode court can never re-arm the chest.
- Coverage moves 15 → **17 of 22** across the two seeds: `navy.launch` is now
  exercised; `land.assault` and `invade.landing` remain never-exercised — the
  batch names them in its own words.

### Bench (working tree, both fixes)

`hills eval . -H ai-bench --current`: score **1,031.47** ≥ the 1,012.81
baseline cited on #1383; funded 73.58 ≥ floor 49; provinces 7, forces 9,
resolved 200 turns.

### The crown's own Standard campaign (Auto from turn 3, seed 1500, merged tree)

Closes at 1800 on **7 of 31** — the count never moves (7 at t2 through t201),
0 violations, 0 notes. No Old World province transfer: acceptance 3 is **not
met**. The crown's own chest reads the same money chain (`purse 152, −450 a
turn` at the close).

### Tests

`tests/test_a_ai_rules.gd`: 840 pass — new
`test_a_banking_court_hires_to_the_muster_own_floor` (the banked ladder hires
the farmhand the muster's floor asks for; the two readings agree).

## Notes

- Acceptance 1: the unpin half met (no pool pinned at the levy floor alone);
  the muster-after-t4 half met on **seed 1501** (France t111/t124), not yet on
  seed 1500 — both hold on the money chain named above (the #603 re-route
  latching the chest, the re-routed college burning the fill). Issue stays
  `todo` until a chest closes and a province changes hands.
- Acceptance 2 met via its escape clause: the batch names the remaining gates
  in its own words (`muster out of reach 40 turns`; coverage names
  `land.assault`, `invade.landing`).
- Acceptance 3 **not met**: the crown's Auto campaign (seed 1500) holds 7/31
  with no transfer.
- Wiki follow-up done: [ai-architecture](ai-architecture) § Money first and
  § Land reinforcement state one floor; [DR-20261124-13](dr-20261124-13)
  records it; [DR-20261123-12](dr-20261123-12) links the ladder to the same
  reading.
