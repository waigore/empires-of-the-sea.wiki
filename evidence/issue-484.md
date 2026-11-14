# Evidence — issue #484

- Issue: https://github.com/waigore/empires-of-the-sea/issues/484
- PRs: https://github.com/waigore/empires-of-the-sea/pull/558 (merged, squash);
  https://github.com/waigore/empires-of-the-sea/pull/594 (merged, squash)
- Platform(s) exercised: headless Linux, `tools/ai_vs_ai.gd --ai=full` (no UI
  surface changed; desktop and mobile share the headless AI)

## Expected

A 200-turn full-AI campaign (seed 1500, Standard) where at least one court's
hull count rises, and the launch decision is explained in the turn trace with
the price and floor that allowed it.

## What this PR proves

The fleet claim now holds a chest and the ledger funds it — the three reasons a
rival could never reach the yard are fixed and covered by tests:

| Defect | Before | After |
|---|---|---|
| The build claimed an idle hull | Sweden `navy.build … hull 0/1 deferred` for 197 turns with no hull at all | `treasury 0/5500 … deferred`, then `funded` |
| No warship priced ⇒ "funded" | England `navy.build u90 … funded` 200/200 turns, nothing laid | `blocked (no warship its techs open)` |
| The muster took the chest | the purse cycles 400 → 1,400 → muster | `saving for a hull` in the muster reasons |
| A clamped tie sorted by id | `navy.build` (90) queued behind `muster.line` (85) at war | the yard funds first, the muster defers |

### Run 1 — baseline `origin/main` at `6fa6946`

```text
run 0  seed 1500  turn 201  Campaign in progress.
crown               wins  falls  avg OW avg power
Spain / England / France / Portugal / United Provinces / Sweden: no hull gained
hulls 3 / 3 / 2 / 2 / 2 / 0 across 1,200 court-turns — zero gains, zero losses
Sweden  purse 476 .. 3,150, ends 2,549, 0 hulls, at war 197/200
        navy.build u90 hull 0/1 deferred        (every turn from t4)
England navy.build u90 hull 1/1 funded          (price 0: no naval tech, 200/200)
```

### Run 2 — this branch before #559 (`079eb18` minus `#559`)

```text
run 0  seed 1500  turn 201  Campaign in progress.
Sweden  purse 2,607 (t152) → 5,415 (t185) → 5,679 (t193) → 5,649 (t201)
        navy.build u90 treasury 5500/5500 funded    (t193, t197, t201)
        muster.line u85 treasury 15/2400, regiment 0/1 … deferred
        reasons: "saving for a hull"                (from t150)
hulls 3 / 3 / 2 / 2 / 2 / 0 — unchanged
```

The chest reaches the yard on those turns and **the hull is still not laid**:
at t150 — the turn Sweden's `navigation` study opens the price — its stores hold
**0 fabric** (the last was spent on a muster at t105) and it owns **0 hulls**, so
it has no merchant holds and the world market refuses every bid
(`quantity = min(deficit, holds)`).

### Run 3 — this branch with `#559`/`#560` merged

```text
run 0  seed 1500  turn 155  Spain wins a military victory on turn 155.
hulls: England 3 → 2 (t154), Portugal 2 → 0 (t122); no court gains a hull
```

The cloth-weaving fix of `#559` changes the campaign's shape (a winner by t155),
so the fleet claim no longer has the 40 turns it needed to finish saving.

### Run 4 — PR #594: the fleet claim holds the hull's material row

```text
run 0  seed 1500  turn 201  Campaign in progress.       (main at 5442574 + #594)
Sweden  navy.build u90 treasury 5342/5500, fabric 0/1, lumber 1/1 deferred
        reserve.navy u88 fabric 1/1, lumber 1/1 funded            (t120 .. t201)
England navy.build u90 blocked (no warship its techs open)
hulls  Spain 3, England 3, France 2, Portugal 2, UP 2, Sweden 0 — no gains
```

Before this PR the same tree read `navy.build u90 treasury 5500/5500 funded` on
the turns the chest filled: the claim did not read the hull's materials, so the
launch was funded on paper while the yard had no cloth to charge and
`FleetYard` refused it. The claim now carries the row, the pools bound it by the
store, `AiClaims.NAVY` reserves it against sales, and the muster yields it once
the chest is full (the same treatment the chest already had).

**No hull is laid inside 200 turns on this seed.** Sweden's chest stands at
5,342 of 5,500 at t201 — it fills a couple of turns past the campaign cap — and
the court owns no hull, so it still cannot buy the cloth it lacks; that leg is
item 2 below.

## Remaining legs (recorded on the issue, not shipped here)

1. ~~**The build row.**~~ Shipped in PR #594: `AiNavy.saving_row` /
   `due_row`, the `navy.build` claim, `AiClaims.NAVY` and the muster's
   `held_row` hold the hull's cloth beside its chest.
2. **A fleetless court cannot import.** Holds come from merchant hulls in port,
   so the court that most needs a first hull (`holds 0`) is the one court the
   market refuses to sell to — it can only weave or dig its own row.

## Notes

- Tests: 514 cases across `test_ai_rules`, `test_ai_planner_rules`,
  `test_ai_campaign_rules`, `test_ai_observer`; 8 new. Patch coverage 95% (69/73
  changed lines, gate 80%). ai-bench 3,974.78 against the 3,135.05 baseline.
- Design: [DR-20261114-06](https://github.com/waigore/empires-of-the-sea/wiki/DR-20261114-06).
