# Evidence — issue #474

- Issue: https://github.com/waigore/empires-of-the-sea/issues/474
- PRs: https://github.com/waigore/empires-of-the-sea/pull/535 (merged),
  https://github.com/waigore/empires-of-the-sea/pull/542 (merged)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- A court whose seat moves keeps mustering: the Home Army follows the capital.
- A court at war and under target keeps the material row of the line it can pay.
- `reinforce` traces stay non-zero after the opening war.

## Proof

### The seat (PR #535, merged)

- `AiArmyReinforce.recall_target(home_province, capital)` — the pure decision,
  -1 when the garrison already stands at its seat.
- `MapPlayArmyAi._recall` — the Home Army is the seat's garrison and the rules
  never let it march (`ArmyMovement.can_move` refuses it), so a moved seat
  **re-forms** it at the new capital, clears `moved`, traces `kind: "recall"`
  with the old province, and the muster prices its regiment the same turn.
  Before: `if home == null or home.province != capital: return false` froze the
  court for the rest of the campaign (France, 160 turns).
- Tests: `test_a_moved_seat_recalls_the_home_army`,
  `test_the_recall_marches_the_home_army_to_the_new_seat`; 242 impacted tests,
  patch coverage 81 %, ai-bench 3808.69 unchanged.

### The war chest and the blocking row (PR #542, merged)

Measured on `e246d44` + #542, seed 1500 / Standard / 200 resolved turns,
`tools/ai_vs_ai.gd --ai=full`:

- **The study spent the last payment.** Sweden held 2,393–2,527 ducats against
  a 2,400 muster for 160 turns and never mustered: the standing study (Low,
  50 gold) was paid while the purse was one payment short, so the ledger's
  muster claim read `treasury 2393/2400` every turn. `AiResearchPlanner` now
  stops the standing study while the purse is within one payment of the reserve
  the court is saving for, and `MapPlayObjectivesAi` prices the same study the
  planner funds. The ledger now funds the muster (`treasury 2400/2400`) on the
  turns the purse reaches the wall.
- **The real blocker is the material row, and the trace now says so.**
  `AiArmyReinforce.plan` returned `reasons: ["nothing payable"]` for a court
  holding 2,527 ducats. Instrumented at the muster pass, Sweden's ledger read:

  ```text
  t160 Sweden no muster treas 2527 target 12 reasons ["nothing payable"]
       saving peasant_levies missing { "fabric": 1 }
       stock { grain 30, lumber 14, castIron 14, fabric 0, wool 0, paper 8,
               bronze 12, steel 8, horses 21, meat 3 }
  ```

  Wool 0 for all 200 turns, 0 hulls, 2 provinces. Fabric is 4 at t80 and 3 at
  t100 — on those turns the muster is blocked by the purse (2,302 and 2,103
  against 2,400) — and 0 from t120 to t200, when the row is the blocker. Every
  line pattern needs `fabric 1` (`RegimentEconomy.CATEGORY_INPUTS`), fabric
  needs wool to produce and a cargo hold to import, and a court with no hull
  has `TradeCargo.capacity` 0. The plan now returns `missing fabric 1` beside
  `nothing payable`, so the deadlock is legible without an instrumented run.

- Tests: `test_a_court_one_payment_short_of_its_muster_keeps_that_payment`,
  `test_a_court_far_from_its_muster_still_learns`,
  `test_a_peaceful_court_keeps_its_standing_study`,
  `test_the_muster_trace_names_the_row_that_blocks_it`; 618 impacted tests,
  patch coverage 94 %.
- ai-bench 200 turns seed 1500: score 3,862.21, identical to
  `reports/ai-bench/latest.json` (provinces 31, forces 4, funded 69.8, live
  crown wins t36). Full-AI final standings unchanged (Spain 11 / England 13 /
  France 15 / Portugal 7 / UP 7 / Sweden 2).

## Not closed by these PRs

- **Acceptance clause 1 is unreachable for a court with no wool and no hull.**
  A court that holds the cheapest line's price still cannot raise a regiment
  when it holds no fabric and cannot make or buy any. The unblock is #530 (a
  court keeps a home squadron), which is itself blocked on income (#489).
- The purse deadlock — a court holding ~300 ducats against a 2,400 muster with
  no income while it saves — is #489; see `evidence/issue-489`.
