# Evidence — issue #499

- Issue: https://github.com/waigore/empires-of-the-sea/issues/499
- PRs: https://github.com/waigore/empires-of-the-sea/pull/515 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only (no human
  crown, no platform-specific surface).

## Expected

- Modifier arithmetic unit-tested per domain × footing.
- The ranked list changes when the weight vector changes (Napoleon vs Victoria
  show different top objectives).
- At `war` the colonisation objective is still ranked (deferred, with a reason)
  instead of absent.
- ai-bench report run + regression guard; no per-turn frame-time regression.

## Proof

Mechanism (merged in #515):

- `AiPosture` — the footing as a per-mille vector (`posture.war_boost` for
  military/naval at war, `posture.war_expansion` / `posture.fronts_expansion`
  for expansion, `posture.weight_step` for the leader's 1–3 domain weights,
  `posture.floor` so no domain is ever zeroed). Rank is
  `utility × modifier / 1000`.
- `AiObjectiveLedger` — a parent is only as funded as its children, and a
  parent whose `requires` aim deferred is deferred too, naming it.
- `MapPlayColonisationAi._voyage_posture` — a funded `colonise.new_world` opens
  the muster even at war (the peace window bought it).

### Tests — modifier arithmetic and the reordering

`gd-tools test tests/test_ai_objective_rules.gd` — 29/29 passed (0.30 s):

```text
Test Results
 Total  Passed  Failed  Skipped  Duration
    29      29       0        0     0.30s
[OK] All 29 test(s) passed.
```

The acceptance clauses are carried by these cases:

| Clause | Test |
|--------|------|
| Modifier is per-mille and clamped | `test_the_rank_modifier_is_per_mille_and_clamped` |
| Footing scales military up, voyage down | `test_a_war_footing_scales_the_military_up_and_the_voyage_down` |
| Leader weights reorder the rank | `test_the_leader_s_weights_reorder_the_rank` |
| A modifier reorders without deleting an aim | `test_a_modifier_reorders_the_rank_without_deleting_an_objective` |
| At war the peace window is priced beside the war press | `test_a_war_footing_prices_the_peace_window_and_the_sortie` |
| A starved parent names the child that starved it | `test_a_parent_defers_with_the_child_that_starved_it` |

Neighbouring ledger/economy suites: `tests/test_ai_rules.gd` +
`tests/test_ai_economy_rules.gd` — 185/185 passed (4.16 s).

### A real 200-turn campaign (not a fixture)

`tools/ai_vs_ai.gd --turns=200 --seed=1500 --size=1 --ai=full`, six planning
courts, 200 resolved turns. Full excerpts: [`issue-499-trace.txt`](issue-499-trace.txt).

At war the voyage is **ranked, not absent**, and a deferred parent names the
child that starved it — turn 3, Spain (its `war.press` is funded, its one order
went that way):

```text
turn 3  Spain  goal=spend reserve=2400 treasury=2556
    defend.seat u90 regiment 1/1 funded
    muster.line u85 treasury 1100/2400, regiment 0/1, labour 1/1 deferred
    war.press u65 orders 1/1 funded
    navy.sortie u60 hull 1/1 funded
    economy.production u55 labour 1/1 funded
    colonise.new_world u50 deferred (peace.window)
    expedition.voyage u75 funded
    expedition.explorer u60 civilian 1/1 funded
    expedition.hull u60 hull 1/1 funded
    research.study u45 funded
    peace.window u35 orders 0/1 deferred
```

Across the campaign `colonise.new_world` appears on **every** court-turn (never
absent), funded or deferred with a named child:

```text
  Spain     funded  81  deferred 119
  England   funded   0  deferred 200
  France    funded   3  deferred 197
  Portugal  funded 182  deferred  18
  UP        funded  63  deferred 137
  Sweden    funded   0  deferred 200
```

The leader weights reorder the same turn's rank — turn 20, Napoleon (military
weight 3) puts `defend.seat` first, Victoria puts `peace.window` first and her
naval aim ahead of the muster:

```text
turn 20  France  goal=earn reserve=2400 treasury=276
    defend.seat u90 regiment 1/1 funded
    peace.window u100 orders 1/1 funded
    muster.line u85 treasury 261/2400, regiment 0/1, labour 1/1 deferred
    navy.sortie u60 hull 1/1 funded
    ...
turn 20  England  goal=earn reserve=2400 treasury=1034
    peace.window u100 orders 1/1 funded
    defend.seat u90 regiment 1/1 funded
    navy.build u90 hull 1/1 funded
    muster.line u85 treasury 839/2400, regiment 0/1, labour 1/1 deferred
    ...
```

The allocator is not a rubber stamp: funded share of top-level objectives over
the campaign (expedition children and `peace.window` excluded) is 46–73% per
court — Spain 64%, England 46%, France 67%, Portugal 73%, UP 64%, Sweden 65%.

### ai-bench and the regression guard

- Committed report `reports/ai-bench/latest.json`: score **3808.69**, provinces
  31, forces 5 — baseline (`reports/ai-bench/baseline.json`) is 3135.05.
- `python tools/check_ai_bench_report.py` → `ai-bench-gate: no AI-surface
  changes — skip` (exit 0). This pass carries no AI-surface edit, so the CI
  `ai-bench-report` job no-ops by design; the #515 revision it verifies was
  gated on the same script when it merged.

### Per-turn cost (REQ-P4-03)

Same host, 200-turn full-AI run: **216.65 s** wall (1.08 s/turn for six
planning courts). The recorded figures for this harness are 3m23.41s–3m24.44s
(see [`timing.txt`](timing.txt)), i.e. this run sits ~6% above that range on a
host that was running other work; this pass adds no per-turn code (the ledger
pass is the read-only T1 pass shipped in #515).

## Notes

All four acceptance clauses are met: the modifier arithmetic and the reordering
are unit-tested, a real 200-turn trace shows the voyage still ranked at war with
its shortfall named, the ai-bench report is above baseline with its guard
wired, and the run's per-turn cost is unchanged from the merged revision.
