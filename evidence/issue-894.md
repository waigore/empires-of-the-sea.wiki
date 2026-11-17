# Evidence — issue #894

- Issue: https://github.com/waigore/empires-of-the-sea/issues/894
- PRs: https://github.com/waigore/empires-of-the-sea/pull/915 (merged: the muster and the voyage crew), https://github.com/waigore/empires-of-the-sea/pull/925 (the hire margin)
- Platform(s) exercised: headless full-AI observer (`tools/ai_vs_ai.gd --ai=full`, seed 1500, Standard), headless per-turn probe of the rival roster and court chart, ai-bench (`hills eval . -H ai-bench`), unit suites, e2e smoke

## Expected

From the issue: a court whose own land still holds unprospected hills keeps an
Explorer prospecting at home while its colony crew works the landing; a landed
expedition's ground is charted for its own court the same turn; a court at its
cash floor with unbuilt affordable levels and no Builder can rehire one; on seed
1500 Sweden's ration harvest crosses the opening's 15 by t50.

## Proof

### The muster no longer freezes the home crew (acceptance 1)

Per-turn probe on seed 1500, Sweden (faction 5). `muster` is the harbour the
voyage is mustering at; `home_ex` counts Sweden's Explorers in the Old World.

Before (main @ `bac460fc`) — every home Explorer is held at the harbour and
takes no work, then the court's only Explorer sails and the home region is empty:

```text
 t2  muster=(61,22)  home_ex=1  plan[]      <- held at the harbour, no survey
 t4  muster=(61,22)  home_ex=1  plan[]      <- still held
 t5  muster=(-1,-1)  home_ex=0  away_ex=1   <- the only Explorer is abroad
 t7  muster=(-1,-1)  home_ex=2               (two Explorers hired, prospecting)
```

After (PR #915) — only the crew the voyage boards waits, and the court takes the
second Explorer ahead of the estate queue, so the colony sails with a prospector
left behind:

```text
 t2  muster=(-1,-1)  home_ex=1  plan[id25 prospect@(61,22)]
 t5  muster=(-1,-1)  home_ex=1  plan[id25 prospect@(61,23)]
 t6  muster=(61,22)  home_ex=2               <- a second Explorer stands
 t9  muster=(-1,-1)  home_ex=2  away_ex=1    <- colony sails; home crew works on
```

Home tiles Sweden had prospected by turn (probe counter, `works.prospected` for
the crown in the home region):

| turn | before | after |
|---|---|---|
| 4 | 1 | 1 |
| 6 | 1 | 2 |
| 8 | 1 | 3 |
| 13 | 3 | 5 |
| 28 | — | 20 |

### The landing is charted the same turn (acceptance 2)

Already true on the base: `MapPlayCourtFog.note_landing` reveals the landing tile
and its orthogonal neighbours for the landing court. On the turn Sweden's
Explorer goes ashore the probe reads its province known and not fully visible,
so the crew's next pass surveys it:

```text
 f5 r1 explorer id25 tile(44,13) prov9 know=true full=false unsurveyed=1
 f5 r1 explorer id25 tile(42,15) prov9 plan[id25 prospect@(42,15)]
```

### Sweden's ration harvest (acceptance 4)

Already true on the base: the harvest reads 13 at t2, **15 at t3** and 17 from t4
on (the opening's 15 is crossed at t3, well inside the t50 box):

```text
 f5 harvest_food=13 t2
 f5 harvest_food=15 t3
 f5 harvest_food=17 t4 … t28
```

### The hire margin versus the food bid (acceptance 3)

The campaign probe did not lose a planned hire on seed 1500 in 40 turns
(`wanted` always equalled `hired`, and Portugal kept two Builders), but the
arithmetic was open: the bids could spend the cash the hire needs. A court at
its cash floor bids its purse — and in lock-recovery its whole treasury on food
— so the 1,000 a replacement Builder costs was never banked (PR #925).

```text
plan(treasury 1200, margin 0)     -> 3 bids       (the margin is spent)
plan(treasury 1200, margin 1000)  -> 0 bids       (the crew's price is held back)
plan(treasury 250, food_short 6, margin 0)    -> grain x5   (lock-recovery bids the purse)
plan(treasury 250, food_short 6, margin 100)  -> grain x3   (only what the margin leaves)
```

### ai-bench

`reports/ai-bench/latest.json` (signed, bound to the PR's AI surface):
**score 2057.00** vs baseline 1904.52, provinces 20 vs 17, funded_pct 88.66
(floor 58.00) on the #925 surface; the #915 surface scored 2068.00 with
funded_pct 70.57. A first cut that stood the voyage down instead scored 1574.65
(provinces 11) — the reason the lever is the hire order, not the sailing order.

### Tests

- `test_only_the_mustering_explorer_waits_at_the_harbour` — the crew the voyage
  will board takes no work; the crown's other Explorer prospects.
- `test_a_court_takes_the_voyage_crew_before_the_estate_queue` — the reading
  holds with one Explorer and unsurveyed hills, clears with two, and the hire
  order takes the Explorer ahead of the Builder the estate queue wants.
- `test_the_hire_margin_survives_the_food_bid` — the bids leave the next crew's
  price in the purse, in both the ordinary and the lock-recovery market.
- Impacted suites green locally (2336 tests across `test_ai_rules`,
  `test_ai_observer`, `test_civilian_turn_rules`, `test_battle_rules`,
  `test_generated_world_rules`, `test_map_view_rules`,
  `test_panel_parts_rules`, `test_map_screen`), e2e smoke passes, `arch-lint`
  and `docs-lint` clean.

## Acceptance walk

- [x] **A fleetless court with unprospected home hills keeps an Explorer
  prospecting at home while its colony crew works the landing** — the muster
  holds only the crew the voyage boards, and the second Explorer is hired ahead
  of the estate queue so the colony leaves a prospector behind.
- [x] **A landed expedition's ground is charted for its own court the same
  turn** — verified on the base (`note_landing`, `is_province_known` true on the
  landing turn).
- [x] **A court at its cash floor with unbuilt affordable levels and no Builder
  can rehire one** — the bids keep the next crew's price back, in the ordinary
  purse and in lock-recovery (PR #925, `test_the_hire_margin_survives_the_food_bid`).
- [x] **On seed 1500, Sweden's ration harvest crosses the opening's 15 by t50**
  — crosses at t3.
