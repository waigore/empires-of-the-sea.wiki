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

## 2026-11-14 — the cloth the muster needs (PR #559)

Re-measured on `7e86a1f` (the tree after #552). The muster gate, the
provisioning row and the seat recall all still behave; the material row does
**not**, and the reason is the production allocator.

**The allocator starved the cloth.** `AiEconomyPlanner.production_orders` gave
the whole labour budget to the first recipe in rank order. Every empty store
scores the same (`deficit × weight + weight`), and cast iron is spent by every
work each turn, so its deficit never fell and it won the tie on every turn. On a
live ledger with **wool 21, iron 20, timber 20 and 10 workers** the plan was
`castIron ×5` and nothing else — no cloth, with the wool sitting in the store.

In the campaign that reads: Portugal holds **wool 21, fabric 0** at t25-40 with
10 workers; the United Provinces print `missing fabric 1` with fabric 0; Spain
never has cloth. A court with no wool tile of its own (Sweden) spends its
opening six units of cloth — six musters — and then cannot raise another.

**What shipped (PR #559).** One run at a time in rank order, cycling while
labour and inputs last, so every short build input gets its turn.

| | before | after |
|---|---|---|
| live ledger plan | `castIron ×5` | `castIron ×2, fabric ×1, lumber ×1, paper ×1` |
| Spain t150 (full-AI) | fabric 0, wool 1, purse 53 | **fabric 21, wool 22, purse 1,196** |

- ai-bench 200 turns seed 1500: **3,974.78**, provinces 31, forces 4, funded
  69.2 % — identical to the committed baseline (the bench crown holds no wool);
  funded floor 60, `hills verify` OK.
- 710 impacted tests pass (one `test_ai_observer` timeout on the loaded box
  re-ran green alone); patch coverage 100 %; e2e smoke passes.

**The campaign resolves.** Full-AI, seed 1500 / Standard, `--ai=full`:

| | `7e86a1f` (before) | PR #559 (after) |
|---|---|---|
| winner | none at 200 turns | **Spain, military victory t155, 31 provinces** |
| Spain provinces | 11 | 31 |
| England provinces | 13 | 20 |
| Spain fabric / purse at t150 | 0 / 53 | 21 / 1,196 |
| `reinforce` 41-160 (Spain / England) | 0 / 0 | 0 / 0 (Sweden 1) |
| `attack` 41-160 (Spain / England) | 102 / 0 | 29 / 9 |

The cloth is what let Spain's economy run: with fabric woven, its works and
harvest held, its regiments ate, and it took the Old World bar.

**Still open.** Clauses 1's `reinforce` rows are still 0 for Spain and England:
neither ever holds the levy's 2,000 while under target. Spain hovers at 60-100
ducats until t120 (every court on this seed starts by eating its own ration),
then banks on conquest; England stays at three peasants, so `army.min_peasants`
(3) blocks a muster even when it can pay. Those are the famine and peasant-decay
decisions recorded on #489; I have not made them unilaterally. Sweden holds the
price from t140 with fabric 0, no fibre tile and no hull, so no AI policy weaves
a fourth levy — #530 restores holds for a court that still has hulls.

### Pass of 2026-11-15 — the escalation unblocks the reserve family (PR #616)

The container's central fix ([#603](https://github.com/waigore/empires-of-the-sea/issues/603),
PR #616, [DR-20261114-14](DR-20261114-14)) removes the freeze side of this
issue's deadlock family:

- A war chest the court has stalled on **re-routes** (`AiDeferral` + the
  `AiIncome.reserve` stall reading): the auction, studies, hires and worker
  training the chest held shut lead again while the shortfall stands still;
  the shortfall shrinking resumes the chest. No aim holds an unchanged
  shortfall for 50+ turns in a 200-turn run (measured: max 41, bounded by the
  escalation's own blocked bar at 40).
- At peace, a court whose purse already holds the cheapest line's own price
  keeps the chest — the last payment is banked, not auctioned the turn peace
  opens — so a court in reach musters within a turn or two of peace
  (measured gaps 0-1 turn on seed 1500).
- The former human slot in the whole-game observer charts the New World like
  any rival (it was routed to the screen's region table, which no pass grows):
  it founds 7 New World provinces in a 200-turn run where it founded none, and
  its Explorer works its own colonies.

Clause 1's `reinforce` rows and the famine residue stay as recorded above —
the trace now names the stalls honestly (`muster out of reach N turns`); the
income decision belongs to #489. Clause 2's material row and clause 3's
recall are unchanged and still proven.

### Pass of 2026-11-15 (second) — the staff lever (PR #655, merged)

[DR-20261115-01](DR-20261115-01) removes the one-Explorer-per-court training
limit and the staff cap: each region trains what its work queue needs, so the
home prospectors a muster income needs can exist while the first Explorer
sails. Measured on seed 1500 / Standard / 200 turns: staffs scale with
holdings (England 4 → 6, United Provinces 4 → 6, Portugal 4 → 5); the income
chain starts for courts with minerals (France 11 + 7 provinces, 8 techs).
Clause 1's destitute-court residue still belongs to #489's income decision.

### Pass of 2026-11-15 (third) — the ledger prices the cloth (PR #763)

- Issue: https://github.com/waigore/empires-of-the-sea/issues/474
- PR: https://github.com/waigore/empires-of-the-sea/pull/763 (open)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2 (`--ai=full` observer
  and `hills eval -H ai-bench`).

**The reading was wrong, not just thin.** The ledger priced `muster.line` on the
purse (`army.min_treasury` + the line's price), the labour hand and the train
slot; the planner also refuses a muster short of the pattern's **material row**.
So a court holding the 2,400 chest and no cloth read `funded` every turn — and a
`funded` row clears the deferred-aim stall, which is what stops #603's
escalation re-routing the chest. The court banked a war chest the muster could
never spend, one more member of the deadlock family the escalation exists to
end. The aim now claims the row (`AiArmyReinforce.muster_reserve`) and the pools
bound it by the store exactly as the hull's row is (#484).

Measured, `origin/main` `47222bd2` → PR #763:

```text
ai-bench (seed 1500 / Standard / 200, --ai=bench)
  base 47222bd2:  score 1813.7710843373493, funded_pct 58.005
  base 47222bd2 + this change: 1813.7710843373493 (identical)
  rebased base 7a657536 (carries #760/#762) + this change:
      score 1914.0853658536585 against the committed 1813.7710843373493
      funded_pct 69.705 against the 58.0 floor

observer (seed 1501 / Standard / 200, --ai=full)
  standings identical: Spain 15 OW, England 17, France 12, Sweden 13,
  Portugal and United Provinces eliminated; reinforce 15 rows, t2..t9
  muster.line rows naming the pattern row: 0 -> 1,183
```

The trace now reads the row the planner refuses on, e.g. t2, every court:

```text
muster.line u85 treasury 2400/2400, regiment 0/1, labour 1/1, castIron 2/2, fabric 1/1 deferred
```

**Clause 1 stays open, and the two reserve re-orderings are rejected on the
bench** (both measured on this evidence, same seed/config):

| experiment | bench | Old World / New World | regiments | income/turn |
|---|---|---|---|---|
| ledger prices the row (this PR, base 47222bd2) | 1813.77 | 16 / 0 | 6 | 86.8 |
| ledger prices the row (this PR, rebased base 7a657536) | **1914.09** | 17 / 0 | 6 | 87.1 |
| release the fleetless 5,500 yard chest once the muster has stalled | **1549.64** (−14.6 %) | 11 / 6 | 3 | 36.1 |
| let the seat guard stop claiming the train slot (the row funds) | **1504.92** (−17.0 %) | 11 / 6 | 3 | 16.8 |

Both hand the court a chest it still cannot spend: purses sit at 42–150 ducats
against a 2,400 muster for 190 turns (Spain 42–150, t11–t201; the fleetless yard
chest pins at 5,500 from the turn the last hull is lost), and the freed cash goes
to colonies and hires instead of regiments. That is the famine residue #676
clause 4 and #489 record — purses pinned at the cash floor with the muster
chest out of reach — so clause 1 waits on that rules decision, not on another
reserve ordering.

Two ledger facts the run makes explicit, both now visible in the trace:

- the muster row is starved on `regiment 0/1` at war: `defend.seat` (utility 90)
  claims the one train slot the muster (85) asks for, so the row can only fund
  at peace — the coverage report's `ranked but never funded: army.muster`;
- a court that loses its last fighting hull pins its reserve at the yard's 5,500
  for the rest of the campaign (Spain t11–t201, 190 turns), which is why the
  army never rises even when the purse does.

## Round 9 — the hand the muster needs: measured and rejected (2026-11-16)

- Trees: campaign `cf860d58`, bench baseline `3a2205b4` (Standard, seed 1500,
  200 turns)
- Platform(s) exercised: headless desktop (macOS arm64, Godot 4.7.2)
- PRs: none — the lever measures worse on the bench, so nothing shipped

### The defect

`AiArmyReinforce.muster_floor` reads **0** the moment the pool can no longer
spare the levy's own hand (`available_peasants() - WORKER_COST <
army.min_peasants`), while `AiEconomyPlanner.recruitment_orders` kept only the
court's **last** peasant — not the `army.min_peasants` (3) floor the muster needs
beside it. So a court under its target that could already fill its war chest
trained its spare hands into workers down to 1, and every muster was illegal from
then on:

```text
muster.line u85 treasury 0/2400, regiment 0/1, labour 0/1, fabric 0/1
                blocked (muster out of reach 40 turns)
```

That is the `labour 0/1` claim the chest-row exemption run on #766 hit after the
row was finally bought — the third claim holding the same muster shut.

### The lever

`AiArmyReinforce.muster_hands` (with `muster_price`, the row read without the
hand) and a `hands` argument on `recruitment_orders`: the court keeps
`army.min_peasants` + the levy's own hand while it stands under target, is at
war, holds the pattern row, and its purse holds the muster's price. Two tighter
gates (the war footing alone; the row held before the hand) were measured too.

### Measured

| tree | score | provinces | forces | funded % |
|---|---|---|---|---|
| `3a2205b4` (base) | **1914.09** | 17 | 8 | 88.83 |
| + hand reservation | **1844.14** (−3.65 %) | 17 | 8 | 89.33 |

Signed bench reports on both trees; provinces and forces are unchanged, the
funded share rises 0.5, and the score falls on the income/stock rates: four
peasants left in the fields are labour the court no longer turns into
apprentices (workers ×5, stock and treasury Δ/turn in the weights). Narrowing the
gate measured identically — the bench's subject meets every condition at once.

Campaign (seed 1500 / Standard / 200 turns, `--ai=full`): **row for row identical**
to `cf860d58` — 199 turns × 6 courts, every observer field including the ledger
rows; France still wins on t199. The gate never fires on that seed (1,194
under-target court-turns, none below 5 free peasants), so the lever buys an
invariant no measured campaign exercises at a measured score cost.

The two unit tests written for it pass (a court at 4 peasants and 2,400 keeps the
hand; a broke court, a court at peace, a court at target and a court short of the
row keep none), but the code is **not shipped**.

### The live blocker on today's tree

In the same run a court under target that holds **2,400 ducats** reads:

```text
defend.seat u90  regiment 1/1 funded
muster.line u85  treasury 2400/2400, regiment 0/1, labour 1/1, castIron 2/2, fabric 1/1 deferred
```

— 164 such court-turns, 55 of them past the blocked bar, because the seat guard's
aim claims the one `regiment` slot every turn at war. Releasing that slot was
measured twice already (bench −17 %, earlier rounds) and hands the court a chest
the famine then eats (#766). The hand reservation belongs behind that: unblock
the slot and the chest first, then a kept peasant actually buys a regiment.
