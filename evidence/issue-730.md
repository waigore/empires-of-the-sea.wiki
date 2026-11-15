# Evidence — issue #730

- Issue: https://github.com/waigore/empires-of-the-sea/issues/730
- PRs: https://github.com/waigore/empires-of-the-sea/pull/737 (merged — the
  auto-offer price discovery, the 10 × base ceiling; this run's parallel
  implementation #739 squash-merged empty on top of it, so `main` carries
  #737's code). Wiki: [DR-20261115-18](dr-20261115-18),
  [world-market](world-market) § Price discovery.
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. Two 200-turn
  full-AI runs (`tools/ai_vs_ai.gd` setup: observer, seed 1500, Standard,
  `ai=full`) read by the same per-turn market/larder probe
  (`tools/issue730_probe.gd`, uncommitted measurement harness): once on
  pre-fix `main` (344efce) and once with the fix. Per-turn record: grain/meat/
  timber prices, every Great Power's treasury, provinces, regiments,
  `reinforce` rows, strike count and this turn's Great-Power sale income
  (units × price — the hoard-liquidation path #578). Raw per-turn traces:
  [before](issue-730-trace-before.jsonl) · [after](issue-730-trace-after.jsonl),
  summaries [before](issue-730-before-summary.txt) ·
  [after](issue-730-after-summary.txt).

## Expected (the acceptance clauses)

1. Unit test: a price at 10 × base under persistent deficit demand reads
   10 × base next turn; a price above the floor under excess supply falls per
   the published spread.
2. Unit test: a turn's auto-offer units enter offer volume — N auto-offers
   with no GP bids drive the spread negative.
3. 200-turn full-AI (seed 1500, Standard): grain's price never exceeds
   10 × base (500), and the destitute reading improves against
   [evidence/issue-676](evidence/issue-676) — pinned ≤500-ducats streaks
   shrink and `reinforce` rows in turns 41–160 are non-zero for at least
   three courts.
4. The hoard-liquidation income shift is measured and reported (units sold ×
   price before/after), so the 30 % floor ratio can be revisited on data.

## Proof

### 3. The 200-turn runs (clause 3) — the price leg met; the reinforce leg gated on #474

Same probe, same seed, same machine; the only difference is the fix.

Before (pre-fix `main`, 344efce): the published exclusion starves the spread's
supply side and the ratchet runs away — grain **46 (t10) → 276 (t20) → 685
(t40) → 1,702 (t200)**, 34 × its 50-ducat base price, against treasuries
pinned at 64–900 from t18 on. Every court is in full strike at t200 (strikers
= the whole workforce, grain store 0), no court raises a regiment in turns
41–160, no conquest moves, and the campaign runs the full 200 turns with no
winner — the famine deadlock evidence/issue-676 records.

After (the fix): the ratchet stops inside the published band. Grain peaks at
**268** (5.4 × base) — **never above the 500 ceiling** — and oscillates
(23–268) instead of ratcheting. The destitute deadlock lifts where it was
measured: the two catastrophic ≤500 pins (Spain 185 turns, the United
Provinces 188) shrink to 57 and 54; France and Portugal recover working
purses (1,872 / 7,082 ducats at t67 against a pre-fix pin at 64–900); three
courts fall in open war; and **England takes the 31-province military victory
at t67** — the campaign resolves where it used to deadlock. Full strike at
war's end still names the residue #489 records: a conquered court's purse is
its war's ledger, not a market price.

**The `reinforce` clause (turns 41–160, ≥3 courts) is not met — gated on
#474.** Reinforce rows read zero in both runs: the reinforce planner's own
"nothing payable" surface ([#474](https://github.com/waigore/empires-of-the-sea/issues/474),
open `todo`) blocks the muster once the opening purse is spent, and no
AI-surface change is in this issue's scope. The fixed campaign also resolves
at t67, before the window closes. The clause stays with #474's fix; the issue
stays `todo` until it can be observed.

### 1–2. Unit tests (clauses 1–2) — met

`tests/test_market_economy_rules.gd` (the same cases on this run's parallel
branch #739; `main`'s #737 carries the equivalent suite):

- `test_price_is_capped_at_ten_times_base` — a deficit book at 500 (10 ×
  base) reads 500 next turn; a step from 460 lands on the ceiling; excess
  supply still falls (500 → 400) and the 30 % floor still binds (30 → 24).
- `test_the_ceiling_holds_under_persistent_deficit_demand` — end to end
  through `advance_prices`: 500 under deficit demand reads 500; a legacy save
  priced above the band (1,165) steps back inside it.
- `test_auto_offers_join_the_price_discovery_volume` — one auto-offer unit
  with no GP bids drives the spread negative (timber 30 → 24, grain 50 → 40)
  through the real `MarketClearing.clear`.
- `test_a_ration_bid_and_the_auto_offer_balance_the_spread` — 1 filled bid
  against 1 auto-offer unit holds the published price (30) where the old rule
  ratcheted it to 36.

### 4. Sale income shift (clause 4) — measured

Great-Power sale income (the hoard-liquidation path included), whole run,
same probe:

| | units | earned | mean ducats/unit | per turn |
|---|---|---|---|---|
| Before (200 turns) | 10,123 | 210,652 | 20.8 | 50.6 units · 1,053 ducats |
| After (67 turns) | 3,067 | 108,927 | 35.5 | 45.8 units · 1,626 ducats |

The mean price a sold unit fetches **rises ~71 %** and per-turn income rises
~54 % (the run is shorter and the sale mix moves to the recovering courts), so
on seed 1500 the 30 % floor band does not sit too low: the floor-ratio
revisit the gate asked for is a decision made on data, and today's data says
keep 30 %.

## Notes

- The fix's own framing holds: the ceiling is the safety rail, the auto-offer
  reading is the stabiliser — before the change the book starved its own
  supply side; after it, prices sit in a band rations can live in and the
  campaign resolves the way a funded world does.
- Wiki / DR tasks: [world-market](https://github.com/waigore/empires-of-the-sea/wiki/world-market)
  § Price discovery (the exclusion sentence and the clamp band) and
  [DR-20261115-18](https://github.com/waigore/empires-of-the-sea/wiki/dr-20261115-18)
  cover both changes.
