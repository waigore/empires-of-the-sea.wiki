# Evidence — issue #676

- Issue: https://github.com/waigore/empires-of-the-sea/issues/676
- PRs: https://github.com/waigore/empires-of-the-sea/pull/688 (merged — density,
  purse, tiers, wiki, DR-20261115-16); https://github.com/waigore/empires-of-the-sea/pull/710
  (the per-commodity draw dump the acceptance asked for)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only
  (`tools/ai_vs_ai.gd --ai=full`) plus a per-turn market/larder probe reading
  `play.market_report` and `LarderRead.forecast`
  ([trace](issue-676-trace.txt)).

## Expected (the acceptance clauses)

1. A generated Standard map measures ~30% of land tiles carrying a resource,
   with per-resource frequencies ordered by `1 / default market price`
   (per-commodity tile counts dumped in the generator test).
2. A 200-turn full-AI run (seed 1500, Standard) shows a court filling a ration
   or build-input deficit from the Minor/Tribe book.
3. New-game ledgers read 20,000 for every Great Power at turn 0; an advanced
   start reads 40,000 at both tiers.
4. The destitute-court signature shrinks on seed 1500 / Standard / 200 turns:
   purses no longer pin at ~300 for 50+ turns, and `reinforce` rows in turns
   41–160 are non-zero for at least three courts.

## Proof

### 1. Density and weighting (clauses 1) — met

#688's measured placement (seed 1500 / 128×84): Old World 1,205 of 4,042 land
tiles (**29.8%**), New World 599 of 2,009 (**29.8%**) — against 92 and 43
before. The generator test now dumps the per-commodity counts
(#710, `test_the_draw_prices_the_rows_by_their_market_price`):

```text
timber=3106@30, furs=510@55, wool=220@40, meat=401@45, grain=321@50,
horses=256@60, tin=137@75, copper=70@70, iron=72@80, coal=68@90,
silver=93@100, sugarCane=46@35, tobacco=41@40, cotton=44@45, spices=59@50,
gold=15@166, gems=6@250, diamonds=24@500   (seeds 1500-1502, whole world)
```

Same-eligibility pools read the weighted split within three standard
deviations; the widest-gap pools order by price (meat > grain > horses =
401/321/256; gold > gems = 15/6); the forest guarantee still leaves timber the
commonest row.

### 2. The market feeds buyers from the Minor/Tribe book (clause 2) — met

200-turn full-AI, seed 1500 / Standard. Before #688 the measured reading was
"nothing to buy" (3% density, empty minor estates). Measured now: the book
carries 40–69 offer rows a turn and **every court bought grain from the
Minor/Tribe book while its larder ran short** (whole-campaign units from the
trace):

```text
Spain 67 grain (+10 fabric, 4 paper)      England 71 grain (+11 fabric, 5 paper, 3 steel)
France 44 grain                           Portugal 28 grain (+8 paper, 6 steel)
United Provinces 29 grain                 Sweden 51 grain (+20 paper, 12 fabric, 12 lumber, 7 bronze)
```

Sample Deal-Book turn (t8): `0:grain 7, 1:grain 6, 3:grain 3, 5:grain 6` —
courts with 3–27 food in store buying their ration out of the whole purse,
as the lock-recovery path bids it. 82,713 Minor-book deals over the campaign;
the published favouring (first right, suzerain, Consulate, relation) is the
matcher's published path, unchanged.

### 3. Starting capital (clause 3) — met

Unit-tested on main: `START_TREASURY == 20000`
(`tests/test_market_economy_rules.gd`), both advanced-start tiers read 40,000
(`tests/test_world_setup.gd`, `tests/test_advanced_start_live.gd`).
`Difficulty.scale_start` keeps the rival stores' percentage symmetry. The
run's ledgers read 15,040–21,070 at t1 (the opening turn's spending on top of
the 20,000 seed).

### 4. Destitute signature (clause 4) — NOT met, measured

```text
court              t1      t200   longest <=500 streak   reinforce rows 41-160
Spain              15,730    274   52 turns (from t8)          0
England            15,040    315   73 turns (from t129)        0
France             16,010    948   42 turns (from t18)         0
Portugal           20,780    296  190 turns (from t12)         0
United Provinces   21,070    524   49 turns (from t9)          0
Sweden             19,690    504   51 turns (from t11)         0
```

Purses still crash out of the 20,000 seed and pin; no court raises a regiment
in turns 41–160. Measured root-cause chain (trace):

- The Minor/Tribe book carries **21 food units a turn** (8 grain + 13 meat)
  world-wide against ~50–60/turn of court rations alone (army mouths on top).
- The published price discovery excludes auto-offers and carry-forwards
  (world-market § Price discovery), so filled GP bid volume against zero
  recorded offer volume ratchets grain **20 → 155 (t20) → 464 (t60) → 1,165
  (t200)**; meat floors at 13.
- A broke court (purse ≤ 500) can afford no grain at 464+: its carried ration
  bid notes `bid_partial_fill_treasury_insufficient` every turn
  (`3:grain:5` carried from t12 to t200).
- Full strike from ~t20 (strikers = the whole workforce, store 0) → no labour
  → no production or income (+9/turn flat) → the muster never becomes
  affordable.

This is the famine/income deadlock [evidence/issue-489](evidence/issue-489)
records, now with its market half measured reachable (clause 2) and its
affordability half priced shut. The rules decision that closes it is filed:
[#730](https://github.com/waigore/empires-of-the-sea/issues/730) — auto-offers
enter price discovery and prices cap at 10 × base.

### The deed/FRR path the courts never walk

The purchase path is published and implemented end to end — Merchant deed at
15× base price (`LandPurchase`), Minor/Tribe estates auto-yielding with no
roads ("every estate counts as town-connected"), the deed owner's bid filled
at absolute top priority (`MarketMatcher._first_right`), overseas profit and
the riches handoff — and measured **unused**: 0 deeds and 0 first-right fills
across the 200-turn run. The dead loop, measured:

```text
t2    treas 15,040-21,070   merchants 0   embassies 0   (the affordable window, nobody staffed)
t10   treas 64-2,435        merchants 0   embassies 0   (window shut: 750-ducat grain deed unpayable)
t100  treas 64-838          merchants 0   embassies 0-1 (Portugal holds the only one)
```

- **No Merchant is ever trained**: `AiCivilianPlanner` targets one merchant
  only when `AiMerchantWork.buyable_tiles` is non-empty — and a tile is
  buyable only for a court that already holds the embassy. Training waits on
  the embassy; the embassy waits on the merchant.
- **The embassy's own reason is gated twice**: the diplomacy planner's
  land-envoy bonus needs the Merchant tech unlocked *and* a known, affordable
  deed offer (`cheapest_offer` gates on fog and purse) — courts are broke from
  t10 and the minor lands are fogged, so it reads 0.
- **FRR is priority, not price relief**: even a deed owner pays the ratcheted
  market price per unit and spends a hold; only the riches handoff pays cash
  directly, and the Old World holds no riches ground (see issue-489 § 3).

So the "feed the market" clause has a third leg — the deed path — that is
structurally unreachable for the AI as staffed. It is AI-surface policy
(staff and envoy targets), outside the scope this issue set; filed as
[Container 4, #724](https://github.com/waigore/empires-of-the-sea/issues/724).

## Notes

- Wiki / DR tasks from the issue shipped with #688:
  `resource-terrain-region-rules` § Placement rate, `ruleset-config`
  § Starting stockpiles, `advanced-starts` § Tier tables, and
  [DR-20261115-16](dr-20261115-16). `world-market` § Minor and tribe
  auto-sell needed no change: the emission rules are unchanged, and the
  density raise shows in the book's measured rows (40–69 a turn, 82,713
  deals).
- Status: **in progress** — clause 4 is unmet on today's main, so the issue
  stays `todo` until the affordability residue gets its rules decision.
