# Evidence — issue #489

- Issue: https://github.com/waigore/empires-of-the-sea/issues/489
- PRs: https://github.com/waigore/empires-of-the-sea/pull/549 (merged, survey kept
  on `earn`); https://github.com/waigore/empires-of-the-sea/pull/538 (merged, works
  purse); https://github.com/waigore/empires-of-the-sea/pull/537 (merged,
  lock-recovery)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

- A court on `earn` leads with its income planners instead of standing silent.

## Proof (shipped)

- `MapPlayCivilianAi.purses_for(treasury, floor, works_floor)` — two purses: a
  hire keeps the standing muster reserve, the works may spend down to the cash
  floor when the court is saving.
- `MapPlayCivilianAi._keep_extraction` — on `earn` only extraction on a
  resource tile is funded from that open purse; towns, roads and ports wait.
- `AiCivilianPlanner.training_order` reads `hire_treasury`.
- Idle court-turns (seed 1500, Standard, 80 turns, `--ai=full`): France 43 → 37,
  United Provinces 61 → 58, Sweden 6 → 10, the rest unchanged.
- Tests: `test_an_earning_court_keeps_only_extraction_works`,
  `test_the_works_purse_opens_when_the_court_is_earning`,
  `test_a_hire_reads_the_hire_purse`; 1105 impacted tests, patch coverage 96 %.

## Measured root cause (open)

Rival purses settle at ~300 by t20 and never rise (t1 3,150 → t80 265–460 for
all six crowns). The only income is riches converted from the store, and no
court holds cargo space (`cargo = {want: 4, holds: 0, launch: {}}`), so it
cannot import workshop inputs; every hull costs 5,500–8,000. With the purse
pinned under the 2,400 muster reserve the court reads `earn` for the rest of the
campaign. Closing it needs a rules decision (per-province tax, cheaper merchant
hull, or guaranteed riches extraction) — see the issue comment.

## Lock-recovery (PR #537, merged)

The court trace above is confirmed and sharpened on `5836634`: at t20 Spain held
`wool 22, timber 32, horses 22, fabric 11, paper 11, bronze 9, steel 8` (~3,000
ducats of stock) while offering **2 timber, 1 horse, 1 wool** a turn and bidding
for nothing, with `strikers: 4` and `idle_labour: 0` from t8 on.
`market.sell_reserve` (20) held every commodity back and the bid budget was
`treasury - max(500, muster floor)` = 0, so the court could neither sell its
hoard nor buy the food that would end the strike.

#537 implements the wiki's **lock-recovery** mode
([treasury-planner](treasury-planner) § Modes): a court short of rations stops
holding a comfort reserve on stock it is not about to spend, and bids the
missing food ahead of every build input out of the whole purse, in full rather
than in the five-unit trade lot. Food keeps its reserve; a court never sells its
own dinner.

```text
ai-bench 200 turns (seed 1500 / Standard), rebased on 3483e2a
  main     score 3,808.6   funded 65.2   live crown wins t75
  #537     score 3,862.2   funded 69.8   live crown wins t36

full-AI 200 turns (seed 1500 / Standard)
  idle court-turns   UP 169 -> 101      Sweden 6 -> 0
  France provinces   13 -> 16
  province changes after t50   0 -> 2 (Spain), 2 (France)
  final standing     Spain 13 / England 13 / France 16 / Portugal 7 / UP 7 / Sweden 1
```

`reports/ai-bench/latest.json` is re-scored and signed against the tree
(`hills eval . -H ai-bench --force`); `tools/check_ai_bench_report.py` passes
(score 3,862.2 vs baseline 3,135.0, funded 69.80 vs floor 60).

### Still open after #537

The campaign does not resolve. A court with 13 provinces extracts ~10 grain a
turn and can import at most four units (its holds) against a ration of 20, so it
can feed its army or its workers, not both. That is the same cargo gate
[#530](https://github.com/waigore/empires-of-the-sea/issues/530) describes.
Acceptance clause 1 (a peaceful court musters within a few turns of peace) is
still unproven.

## The income chain, measured end to end (e5f1148 + #549)

The cargo gate [#530](https://github.com/waigore/empires-of-the-sea/issues/530)
is closed on today's `main`: `TradeCargo.capacity` is positive on 175-200 of
200 turns for Portugal, the United Provinces, England, France and Spain (Sweden
holds no hull at all). The starvation that remains is upstream of cargo.

### 1. Nothing is ever prospected, so no mine is ever built

Seed 1500 / Standard / 200 turns, `--ai=full`, `main` at `e5f1148`. Prospected
tiles on owned land and riches mines, every sampled turn:

```text
                    t20  t40  t80  t120      riches mines (all turns)
  Spain               0    0    0     0      0
  England             0    0    0     0      0
  France              0    0    0     0      0
  Portugal            0    0    0     0      0
  United Provinces    0    0    0     0      0
  Sweden              2    2    2     2      0
```

`MapPlayCivilianAi._keep_extraction` (the `earn` filter shipped in #538) kept
only orders whose tile names a resource. A `prospect` order never names one —
the deposit is hidden until the Explorer digs — so the order was dropped after
the plan was made and the Explorer stood on the same tile for the campaign.
`AiCivilianPlanner` reported the order; `apply` never saw it.

**#549** keeps `prospect` in that filter, with the extraction the works purse
funds. Same seed and run:

```text
  prospected tiles, t120    before -> after
  Spain                        0 -> 1
  England                      0 -> 0
  France                       0 -> 0
  Portugal                     0 -> 93
  United Provinces             0 -> 89
  Sweden                       2 -> 5
  ai-bench (200 turns)        3,862.21 both sides, funded 69.73
```

### 2. Why England and France stay at zero

Their one Explorer lands on a coast it has **not charted** (the voyage's own
"one blind step into the unknown"). `AiExplorerWork._goal` walks only toward an
unsurveyed tile on the court's own land or toward a **known** province with
unknown ground; for a court that owns no New World land and whose landing
province is unknown, both branches answer `(-1, -1)` and the unit takes no order.

```text
England  Explorer unit 4  tile (29, 30)  tile-owner 4  province known false  goal (-1, -1)
France   Explorer unit 8  tile (60, 47)  tile-owner 14 province known false  goal (-1, -1)
Spain    Explorer unit 1  tile (44, 13)  tile-owner 17 province known false  goal (-1, -1)
```

That is the next defect on this chain and is not fixed here.

### 3. Riches are New World-only ground, and no court holds any

`MapCatalog.resource_table()` scopes every treasury commodity to the New World
(`gold`, `silver`, `gems`, `diamonds`, `spices`: `"scope": "nw"`), so the Old
World pays no mine at all — a court's home income is **sales only**. Measured
owned riches tiles at turn 41 (after conquests):

```text
  Old World: Spain 0, England 0, France 0, Portugal 0, United Provinces 0, Sweden 0
  New World: Portugal 0 (232 tiles), United Provinces 1 silver (113 tiles)
```

So even a perfect survey pays almost nothing on seed 1500: there is one riches
tile in the world and it sits in a colony nobody digs. Raising rival income
beyond sales still needs the rules decision the earlier comments describe
(per-province tax, a cheaper merchant hull, or guaranteed riches on owned land).

### Where that leaves acceptance clause 1

A peaceful court still does not muster: Portugal and the United Provinces are at
peace from t2, hold 8 and 7 regiments, and settle at 27-290 ducats against the
500 cash floor that opens the hire and muster purses. The silence and the ledger
freeze the issue was filed for are fixed; the muster is blocked on section 3.

## Pass 2026-11-14 — the famine behind the silence (PR #552)

The silence has a sharper cause than the purse: **every court starves from turn
~8, and a struck court has no labour at all.** The consumption phase feeds the
land army first, then the navy, then the workers
([workers-and-population](workers-and-population) § Consumption), and the Old
World's opening ration is larger than its grain yield. Idle labour is 0, so
production, works and income stop for the rest of the campaign.

Measured with a per-turn consumption reading on `tools/ai_vs_ai.gd --ai=full`
(seed 1500, Standard), workers on strike / total:

```text
turn   Spain      England    France     Portugal   United Prov.  Sweden
   2   0/5        0/5        0/5        0/6        0/6           0/6
   8   4/4        4/4        0/4       10/10      10/10          0/7
  30   5/5        4/4        0/4       10/10      10/10          0/6
  60   5/5        4/4        0/4       10/10      10/10          0/5
 120   9/9        9/9        0/4       14/14      16/16          0/8
```

France and Sweden never strike (they do not muster); the four courts that do
never recover. The larder is empty by t8 in every case: the opening 100 grain
buys six turns of a 17-ration army, navy and workforce.

### What shipped (PR #552)

- `AiArmyReinforce.fed_slack` — the grain the larder leaves after the army, the
  navy and the workers eat: the same reading the strike rule makes.
- The muster gate refuses while the court is striking for food.
- `recruitment_orders` refuses a hire the larder cannot feed. Free peasant
  recruitment was the mouth-growth engine: an ungated court grew to 11-17
  workers while its land fed 8.

Measured: ai-bench 200 turns **3,862.2 → 3,974.8** (provinces 31, early win t36,
funded 69.2%); full-AI 60 turns, Spain holds 5 workers at t60 instead of 11.

### What is still open

The strike itself is unchanged, because it is a rules question, not a policy
one: the Old World's opening ration (army + navy + workers) exceeds its grain
yield, the world market has no external supply to buy from, and a court at full
strike cannot work its way out. Closing acceptance clause 1 needs one of the
decisions the earlier comments name — a per-province tax, a cheaper merchant
hull, or guaranteed riches on owned land — or a grain-yield change. Not made
unilaterally here.

## Pass 2026-11-14 — the hoard a saving court cannot use (PR #578)

A fresh 200-turn full-AI campaign on `16210a2` (seed 1500 / Standard,
`tools/ai_vs_ai.gd --ai=full`) shows how far the silence has already been
pushed, and what is left of it:

```text
crown               idle court-turns   at peace   provinces t50 -> end
Spain                    0/155             1        10 -> 38 (military victory t155)
England                  0/155             1        13 -> 22
France                  47/155            11        17 ->  9
Portugal                 0/155           125        11 ->  0 (fallen)
United Provinces        21/155            99        10 ->  0 (fallen)
Sweden                  87/155            92         1 ->  0 (fallen)
```

**Acceptance clause 2 is met**: the campaign is decided (Spain, t155) and
province counts still move well after t50 — 10 → 38 for the winner.

**Acceptance clause 1 is not**: France is the live court that still falls silent.
Its turn trace is a court planning against a reserve it cannot reach:

```text
goal earn · actions {}
reserve.muster  u90 fabric 1/1 funded
muster.line     u85 treasury 535/2400, regiment 0/1, labour 1/1 deferred
research.study  u50 treasury 0/50 deferred
```

France holds **74 units of stock, frozen at 74-75 from t21 to t116**, while its
purse swings 7–1,074 against the 2,400 muster. It is not idle for want of a
plan; every plan is priced against a reserve it cannot reach, and the stock that
could become that reserve is held back by `market.sell_reserve` (20 per
commodity) — every one of its commodities sits under that line, so it offers
nothing, turn after turn.

### What shipped (PR #578)

`AiMarketPlanner.plan` takes a `saving` flag, set by the economy pass when
`AiIncome` puts the court on `earn`. A saving court enters the same
lock-recovery reading the starving court already had
([treasury-planner](treasury-planner) § Modes): it keeps no comfort reserve on
anything the allocator did not claim, so the hoard becomes the purse it is
saving for. Food keeps its reserve, and the row the next regiment is provisioned
with is claimed before the market sees the stock.

Tests: `test_a_saving_court_liquidates_the_hoard_it_cannot_use`,
`test_a_saving_court_keeps_the_row_its_muster_needs`,
`test_a_saving_court_never_sells_its_own_dinner`. Tier-1 suites green
(`tests`), e2e smoke green, arch-lint and docs-lint green.

### Still open

The ai-bench report gate could not be re-scored this pass: the host carried a
load average of 14-17 on four cores and the hill's 1800 s watchdog killed two
evaluator runs. The PR carries no report until a quiet window re-scores it. The
campaign delta for PR #578 is likewise unmeasured for the same reason — the
follow-up pass owns both numbers.

### Pass of 2026-11-15 — the escalation unblocks the reserve family (PR #616)

The container's central fix ([#603](https://github.com/waigore/empires-of-the-sea/issues/603),
PR #616, [DR-20261114-14](DR-20261114-14)) lands the one change this issue kept
asking for instead of a seventh per-planner patch:

- The reserve is a spend floor in every planner, and a court that cannot reach
  it saved forever and stood down in every other domain. Now the objective
  ledger tracks each aim's stall (deferred turns without a shrinking
  shortfall, `AiDeferral`, riding the save) and a stalled war chest
  **re-routes** out of `AiIncome.reserve`: the auction, studies, hires and
  worker training the chest held shut lead again while the shortfall stands
  still, and the shortfall shrinking resumes the chest. Measured on seed 1500
  / Standard / 200 turns: no aim holds an unchanged shortfall for 50+ turns
  (was 123-185 for `muster.line` alone).
- At peace, a court whose purse already holds the cheapest line's own price
  keeps the chest and musters within a turn or two of peace (measured gaps
  0-1 turn) instead of auctioning the last payment away the turn peace opens.
- The whole-game observer's former human slot now charts the New World like
  any rival (it was routed to the screen's own region table, which no pass
  grows — its Explorer stranded abroad and closed colonisation for the whole
  campaign): it founds 7 New World provinces in a 200-turn run where it
  founded none.
- Honest trace: a muster stalled 40+ turns reads `muster out of reach N
  turns`; an unpayable study reads `blocked (purse under half the cash
  floor)` instead of a 0-gold `funded` row (#590).

**Still open, unchanged:** the famine/income deadlock this issue documents (the
opening ration outruns the yield; the world market has no external supply) is a
rules decision, not an AI-surface one — a destitute court's muster stays
`blocked` with the stall named until income exists to reach it. ai-bench on
the PR tree: 1,973.37 against the 1,852.78 baseline, `funded_pct` 72.23
against the 69.87 baseline (report committed).

### Pass of 2026-11-15 (second) — the college trains what the land needs (PR #655)

The container owner's direction — the courts should train more explorers, and
the same for all other civilians: no cap, a desired staff that scales with the
work it wants to do — shipped as [DR-20261115-01](DR-20261115-01)
(PR #655, merged `cd158f6`):

- `civilian.max_civilians` is removed and the hard-coded one-Explorer
  preference with it: each region the court holds computes per-type targets
  from its own work queue (`AiCivilianPlanner._staff_targets`) — prospecting
  digs and uncharted own provinces for Explorers, estates whose next level
  gathers for Builders, the province network for Engineers — plus one
  Explorer kept free while a voyage is pending, and hires in the published
  order until the work is covered, at the published hire price (1,000 cash +
  2 paper, paid from the purse the money goal leaves).
- Measured (seed 1500 / Standard / 200 turns): staffs scale with holdings and
  keep hiring while work remains — England 4 → 6, United Provinces 4 → 6,
  Portugal 4 → 5, each region training for its own queue; the human college
  is untouched (it never had a cap).
- The income chain starts for courts with minerals: France ends 11 Old World
  + 7 New World provinces with 8 techs and a live staff of five.

The destitute-court residue stays as recorded above until income exists where
the map has none.
