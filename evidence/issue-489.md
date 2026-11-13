# Evidence — issue #489

- Issue: https://github.com/waigore/empires-of-the-sea/issues/489
- PRs: [#537](https://github.com/waigore/empires-of-the-sea/pull/537) (lock-recovery, open)
- Platform(s) exercised: macOS arm64, Godot 4.7.2, headless
  (`tools/ai_vs_ai.gd`), `main` @ `a4e46c5` and `14407ab`.

## Expected

(copied from the issue)

- A peaceful court under `army.regiment_target` musters within a few turns of
  peace, and its order rows are no longer empty for long stretches.
- A comparable 200-turn full-AI run shows province counts still moving after
  t50.

## The shapes (2026-11-13, `a4e46c5`)

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=user://ai_vs_ai_490
```

### France — the whole ledger freezes, not just the orders

France oscillates 286/296/306/326 (income ±10 a turn, peace offers and
declarations only) until **t77**, when one `recruit` order drops the purse 301 →
266. From that turn to t201 (124 turns) **every** value in the observer row is
constant:

| Field | t77 | t201 |
|---|---:|---:|
| treasury | 266 | 266 |
| stock | 65 | 65 |
| power | 123 | 123 |
| workers / civilians / ships | 5 / 3 / 2 | 5 / 3 / 2 |
| Old World provinces | 11 | 11 |

The only orders it emits afterwards are war and peace declarations (diplomacy,
which does not touch the ledger).

### United Provinces — planned, but never paid

**165 of 200 turns with an empty `actions` row**, at war with England from
~t100, 1 regiment, 10 → 19 Old World provinces, treasury 269–333. Its ledger
reports `muster.line u85 treasury 269/2400 … deferred` every turn and
`research.study u45 funded`, and no order follows.

### Movement after t50

Province counts do move in that run (United Provinces 10 → 19, England 12 → 1),
but through the war footing, not through the silent courts.

## Reproduced on `14407ab` (200 turns, full-AI)

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=user://probe489_full
```

Final standing: Spain 14 OW / England 1 / France 11 / Portugal 10 /
United Provinces 19 / Sweden 0 (eliminated); no winner.

```text
turn  Spain      England   France    Portugal  UP        Sweden
    2  7 p  3150  7 p 3150  7 p 3150  7 p 3150  7 p 3150  6 p 3150
   27 14 p   222 12 p  645 15 p  281  7 p  315  7 p  291  0 p  106
   42 14 p   312 12 p  210 12 p  296 10 p  561  7 p  311  0 p  106
   82 14 p   502  3 p  553 11 p  251 10 p  436 17 p  281  0 p  106
  200 14 p   350  1 p  280 11 p  251 10 p  336 19 p  291  0 p  106
```

- Every purse sits at 250-600 ducats from t40 on, against a muster chest of
  2,400 (`army.min_treasury` 400 + Peasant Levies 2,000). Only the opening
  purse (3,150) ever paid for a regiment.
- Regiments at t200: Spain 1, England 1, France 1, Portugal 5, UP 1.
- Courts are at war on 62-100% of turns (Great Power wars on 58-78%), so
  `AiIncome` reads the war chest for most of the campaign.

Court trace of France (temporary probe reading `MapPlayEconomyAi`'s report):

```text
t=16 gold=266 w=4 r=3 p=15 | earn floor=2400 spendable=0 | ext={"grain":12}
     stock grain=32 fabric=9 steel=8 paper=8 bronze=12
     sell=[{"commodity":"grain","quantity":1}] bid=[] prod=[] civ=orders 0
t=40 gold=256 w=5 r=1 p=14 | earn floor=2400 spendable=0 | ext={"grain":12}
```

- Extraction is 12 grain a turn; regiments, navy and workers eat 11 of it, so
  one grain is sold for ~15 gold a turn.
- Production is empty: `wool`, `lumber` and `castIron` stand at 0 and the market
  budget (`treasury - max(market.min_treasury, floor)`) is 0 under the chest, so
  the raws are never bought back.
- The manufactures it still holds (fabric 9, steel 8, paper 8, bronze 12) sit
  under `market.sell_reserve` (20) and are never offered.

So the France freeze is **not** the economy pass skipping a live court: France
still emits `production` and `peace` rows and its techs climb. It is a court at
zero net income whose every discretionary spend is behind a 2,400 chest it
cannot reach; Sweden (0 provinces, no extraction at all) freezes the same way
for a different reason.

## The fix the wiki prescribes, measured

[ai-architecture](ai-architecture) § Land reinforcement publishes the rule the
code does not implement:

> The war chest is only kept once the purse already holds the cheapest line's
> own price: a poorer court keeps its ordinary cash floor and grows — research
> and works first — instead of freezing every spend behind a muster it cannot
> reach.

Implemented as `AiArmyReinforce.muster_floor` returning 0 while
`treasury < cheapest line` (2,000), so `AiIncome.reserve` falls back to
`economy.min_treasury`:

- Full-AI 200 turns (same seed/size): Spain's regiments 1 → 4, Portugal 5 → 7,
  England holds 13 provinces (baseline collapses 12 → 1), Sweden survives with
  1 province. **No province changes hands after t50** and no court reaches its
  target, so neither acceptance clause is met.
- ai-bench (`--turns=200 --seed=1500 --size=1 --ai=bench`), scored with
  `.autolab/hills/ai-bench/eval.py`:

```text
committed latest.json (main)          3,808.7   31 OW   5 forces
baseline.json                         3,135.0   30 OW
this change                           1,723.9   16 OW   3 forces
```

That reproduces `reports/ai-bench/004-muster-floor-reach.json` (1,771.4), the
rejected experiment from the #474 climb. The CI `ai-bench-report` gate fails, so
the change cannot land: the sentence above is aspirational and its
implementation loses the proxy.

## A second blocker: no court keeps a home squadron

`TradeCargo.capacity` counts only a court's squadrons **in port at its seat**.
Per-turn reading of all six courts (temporary probe, 200 turns, same seed):

```text
turns with cargo capacity > 0 / 190
  Spain              190   (2 hulls never leave port)
  England              2   (t2-t3 only)
  France               2   (t2-t3 only)
  Portugal             2   (t2-t3 only)
  United Provinces     2   (t2-t3 only)
  Sweden               0   (no hulls)
```

From t4 England, France, Portugal and the United Provinces keep every hull at
sea for the rest of the campaign (`Fra cap=0 hulls=2 (port 0 sea 2)` at t200).
The mechanism: the naval pass posts a BLOCKADE on any at-sea squadron in a
charted zone beside a hostile coast (`MapPlayFleetAi._station_orders`), and
`AiNavalPlanner._stationed` then refuses the home order for a squadron on a
station, so a blockade is permanent. With capacity 0 the market budget is
`min(deficit, holds)` = 0, so no imports — no wool, lumber or cast iron for
production — and no holds for an overseas voyage either (the #476/#497 chain).

Spain is the exception (two hulls that never leave the seat) and still never
musters: its income is ~15 gold a turn, so capacity is a necessary but not
sufficient condition. Filed as [#530](https://github.com/waigore/empires-of-the-sea/issues/530).

## Diagnosis

No rival has a recurring treasury income. Old World extraction is food; the only
treasury commodity is gold, which is overseas (DR-20261113-19). At ~15 gold a
turn against a 2,000-ducat line, no court rebuilds an army after the opening
muster, so no province changes hands, so no court grows into the tax base that
would pay for one. The war chest is the symptom that freezes the 250-600 ducats
a court does hold — but releasing it only moves them into workers and works that
produce nothing, because production needs imported raws and the same floor
blocks the bids (measured above: 3,808.7 → 1,723.9).

## Next step

The income path, not the reserve, and the cargo gate is the first lever: a
squadron on a blockade never comes home, so four of six courts can never import
an input after t4. Second: a rival's manufactures are never sold
(`market.sell_reserve` 20 is above every stock it holds) and the overseas gold
chain (#476/#497) is the only published treasury source. Any change here is
judged by the same ai-bench gate and must beat 3,808.7.


## Lock-recovery pass (2026-11-14, PR #537)

`main` @ `5836634`. The court trace above is confirmed and sharpened: at t20
Spain held `wool 22, timber 32, horses 22, fabric 11, paper 11, bronze 9,
steel 8` (~3,000 ducats of stock) while offering **2 timber, 1 horse, 1 wool**
a turn and bidding for nothing, with `strikers: 4` and `idle_labour: 0` from
t8 on. `market.sell_reserve` (20) held every commodity back and the bid budget
was `treasury - max(500, muster floor)` = 0, so the court could neither sell
its hoard nor buy the food that would end the strike.

PR #537 implements the wiki's **lock-recovery** mode
([treasury-planner](treasury-planner) § Modes): a court short of rations stops
holding a comfort reserve on stock it is not about to spend, and bids the
missing food ahead of every build input out of the whole purse, in full rather
than in the five-unit trade lot. Food keeps its reserve; a court never sells
its own dinner.

```text
ai-bench 200 turns (seed 1500 / Standard)
  before   score 3,808.7   funded 70.7   live crown wins t75
  after    score 3,881.8   funded 71.7   live crown wins t36

full-AI 200 turns (seed 1500 / Standard)
  idle court-turns   UP 169 -> 101      Sweden 6 -> 0
  France provinces   13 -> 16
  province changes after t50   0 -> 2 (Spain), 2 (France)
  final standing     Spain 13 / England 13 / France 16 / Portugal 7 / UP 7 / Sweden 1
```

`reports/ai-bench/latest.json` is re-scored and signed against the tree
(`hills eval . -H ai-bench --force`); `tools/check_ai_bench_report.py` passes
(score 3,881.8 vs baseline 3,135.0, funded 71.75 vs floor 60).

### Still open

The campaign does not resolve. A court with 13 provinces extracts ~10 grain a
turn and can import at most four units (its holds) against a ration of 20, so
it can feed its army or its workers, not both. The hold cap is
[#530](https://github.com/waigore/empires-of-the-sea/issues/530); the food
deficit is the next lever after it. Acceptance clause 1 (a peaceful court
musters within a few turns of peace) is still unproven.

## Notes

- `AiIncome.reserve` returning the unreachable `AiArmyReinforce.muster_floor`
  (2,400) is real but is not fixable on its own: see § measured.
- Not fixed in this pass; the issue stays `todo`.
