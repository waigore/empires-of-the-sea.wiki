# Evidence — issue #1082

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1082
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1093 (merged)
- Platform(s) exercised: ai-bench (`hills eval . -H ai-bench`, seed 1500,
  Standard, 200 turns, signed), the raw bench harness
  (`tools/ai_vs_ai.gd --ai=bench` on the frozen mainline), unit suites
  (`test_ai_rules.gd`, `test_diplomacy_screen.gd`,
  `test_diplomacy_rules.gd`, `test_ai_observer.gd`,
  `test_battle_rules.gd` — 1677 tests green)

## Expected

From the issue: the subject's active war sits on a crown that borders it and
survives the turn-after-peace `fronts` buy-out, so the conquest resumes past
t15. The bench floor (1904.52) and the funded guard (58) hold, the frozen
baselines keep the published planner, and the numbers land in the PR.

## Proof

### The probe (the issue's own read, confirmed on the trace)

On the official world (seed 1500) the subject's frontier crowns — the Great
Powers whose Old World land touches Spain's — are **France, Portugal and the
United Provinces**. England and Sweden, the crowns the war carousel kept
fighting, are reachable only by sea. Every border war was settled the turn
after it opened:

```text
keeper (main, pre-lever):
  France war:  declared t11 (desire 70), bought out t12  (1 turn at war)
  Portugal:    11 turns at war over the whole campaign
  Spain OW:    7 (t2) → 12 (t10) → 17 (t15) → 19 (t200)   stalled for 185 turns
  France OW:   12 at t50, 12 at t200                       France never falls
  Spain full-strike turns after t20: 37
```

### The lever (subject-scoped)

The shared diplomacy pass stamps each conquest-gap court's frontier crowns
once per turn (new `scripts/ai/ai_frontier.gd`, the same context-stamp shape
as `conquest_gaps`), and two settling reads keep a war that sits on one:

- `AiDiplomacyGates.buys_out` answers no to a border-crown target — the war
  outlives both the `fronts` footing leg and the purse-under-muster leg.
- `AiTurnApply.peace_answer` answers a border crown's white peace from the
  court's own stance instead of auto-taking it while overstretched.

A court with no stamp — a frozen baseline, a fixture — keeps the published
planner. The unstamped tests read the published behaviour back: an unstamped
court settles the border war at two fronts and takes the border peace.

### The measured bench (signed, `reports/ai-bench/1082-01-border-war.json`)

| reading | keeper (main) | lever (PR #1093) |
|---|---|---|
| score | 3075.84 | **3465.20** (+389.36; floor 1904.52) |
| France war | 1 turn (t11 → settled t12) | **t11..t201, 187 turns at war** |
| Spain OW at t15 / t20 / t75 / t100 / t200 | 17 / 17 / 19 / 19 / 19 | **11 / 13 / 18 / 26 / 30** |
| Portugal / UP wars | 11 / 48 turns at war | **184 / 187 turns at war** |
| France OW (t15 → t200) | 12 → 12 | **14 → 6, never wins** |
| Spain full-strike turns after t20 | 37 | **0** |
| funded share | 74.97 | 61.65 (floor 58.005) |

The t15 dip (12 at t10 → 11 at t15) is the border war's price: France takes a
province while the front stays open. The conquest then climbs the rest of the
game and ends **one province short of the 31 win bar** — the +500 claim stays
on #995.

The funded margin thinned (74.97 → 61.65): the subject spends its purse on
the wars it keeps (4 workers against the keeper's 10, 6,995 in the chest at
the cap) instead of the estate programme. No live crown reads a full-strike
turn at the cap — the floor's named starvation failure stays absent — but the
next money-side lever should re-measure the floor (its own note says so).

### Tests

- 7 new cases in `tests/test_ai_rules.gd` (frontier crowns read, stamp
  scoping, the unstamped planner settles the border war at two fronts, the
  border war outlives the `fronts` buy-out, the purse leg, the overstretched
  answer) and 1 in `tests/test_diplomacy_screen.gd` (the rival pass stamps
  the conquest-gap frontier).
- Impacted tier 1: **1677 passed**; patch coverage **94%** (gate 80%);
  `arch-lint`, `docs-lint`, e2e smoke + auto green; PR checks all green
  (`tests`, `build`, `e2e-smoke`, `docs-lint`, `arch-lint`,
  `skills-isolation`, `ai-bench-report`).
