# Evidence — issue #496

- Issue: https://github.com/waigore/empires-of-the-sea/issues/496
- PRs: https://github.com/waigore/empires-of-the-sea/pull/502 (merged, `f263207`);
  PR #504 was a duplicate attempt on the same task and merged empty after #502 —
  the code is #502's.
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. The pass is AI-only
  and has no platform surface, so desktop and mobile run the same code.

## Expected

(T1 of [#491](https://github.com/waigore/empires-of-the-sea/issues/491).) A
trace-only objective ledger: one shared 0–100 utility currency, a rank pass and
an allocate pass per court per turn, claims persisted, and every objective's
utility, cost, claim and blocked/deferred reason in the turn trace — with **zero
behavior change** and no per-turn frame-time regression.

## Proof

### Trace shows every objective

`last.objectives.lines` for resolved turn 12, seed 1500 Standard, full AI
([`ledger-trace.txt`](ledger-trace.txt)):

```text
== England (at war, goal earn)
   ranked 8 · funded 5 · blocked 0
   defend.seat u90 regiment 1/1 funded
   muster.line u85 treasury 676/2400, regiment 0/1, labour 1/1 deferred
   war.press u65 orders 1/1 funded
   navy.sortie u60 hull 1/1 funded
   economy.production u55 labour 1/1 funded
   colonise.new_world u50 hull 0/1, civilian 1/1, orders 0/1 deferred
   research.study u45 funded
   peace.window u35 orders 0/1 deferred
```

Each line carries the rank, the objective id, its utility, its cost, and either
the claim it was granted or the shortfall / blocked reason that stopped it.

### Zero behaviour change — 200-turn order diff empty

`tools/ai_vs_ai.gd --turns=200 --seed=1500 --size=1 --runs=1 --ai=full` on the
parent commit `430f776` and on `main` after #496. All 200 turns compared; the
per-court `actions` maps are equal on every turn
([`order-diff.txt`](order-diff.txt)):

```text
turns compared: 200 (2..201)
turns whose per-court `actions` differ: 0
RESULT: order diff empty for all 200 turns.
```

The snapshot files do differ — but only by the new trace fields the ledger adds
(`last.phase`, `last.goal`, `last.objectives`). No order, province, treasury or
power figure changed.

### No per-turn frame-time regression

Same 200-turn run, same host, back to back ([`timing.txt`](timing.txt)):

```text
430f776 (parent of #502): 3m24.44s
b7c3cd1 (main after #496): 3m23.41s
```

The ledger walks a handful of objectives per court, no search, so the turn cost
is unchanged within run-to-run noise.

### Checks

([`checks.txt`](checks.txt))

```text
arch-lint OK (RUB-P3-01…05)
docs/ai-objectives.md 220 ok · docs/ai.md 498 ok
347 AI-suite tests passed (test_ai_objective_rules + 4 neighbouring AI suites)
e2e_smoke: all asserts passed
```

## Notes

The suite proves the acceptance invariants directly:
`test_claims_follow_rank_order`, `test_a_deferred_objective_names_its_shortfall_in_the_line`,
`test_a_blocked_objective_claims_nothing_and_keeps_its_reason`,
`test_children_are_walked_after_their_parent`,
`test_the_same_state_ranks_the_same_way`,
`test_the_turn_trace_carries_every_objective`,
`test_a_save_round_trips_the_ledger`, `test_an_old_save_reads_an_empty_ledger`.

No wiki rule change was required for T1: the architecture note shipped as
`docs/ai-objectives.md`, and the migration table marks T2–T6 pending
(#497–#501). The wiki is silent on the objective architecture by design; the
Design Record arrives with the first behaviour task (T2).
