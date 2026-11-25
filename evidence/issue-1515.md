# evidence/issue-1515

**Issue:** #1515 — the famine order fires on a court that can still feed itself.
**Expected:** a court whose granary covers the bill, or whose purse can buy the
missing rations, sheds nothing; a genuinely broke, striking court still sheds
and recovers its labour; the shed receipt prints `bill`, `harvest`, `store` and
`purse`; the Standard Auto campaign (seed 1500, 201 turns) keeps its opening
regiments; wiki follow-up pushed and unit tests + `ai-bench` pass.
**Platforms:** headless Godot 4.7.2 on Linux (the desktop drive and the CI
suites; no phone/layout path moves).

## Fix

[DR-20261125-11](dr-20261125-11): `MapPlayLarderRecovery.shed` now reads the
four numbers before it sheds — `bill` (`MapPlayEconomyLarder.food_demand`),
`harvest` (`food_available(overseas.extraction)`), `store`
(`food_available(economy.stockpile)`) and `purse` (`economy.treasury`) — buys
the gap first at the market's cheapest food (`WorldMarket.buy_price`, the
lock-recovery's own price), sheds only the gap left after both, and sheds no
more than `SHED_PER_TURN = 2` mouths a close. The receipt carries the reading and
leads its lines with `Larder: bill N · harvest N · store N · purse N`.

## Before (seed 1500, Standard, Auto, `main`)

At turn 53 the crown held **8 regiments, 4 hulls and 85 ducats**, and its ledger
read **food need 22** with **36 food in the granary** (grain 6, meat 30). The
famine order sized the shed on `bill − harvest` alone, so it fired anyway:

```
turn  53 · 8 regs · 4 hulls · strength 30.0 · purse 85
    Breaks up 3 hulls — 3 peasants return to the pool
    Dismisses 5 regiments — 5 peasants return to the fields
turn  54 · 3 regs · 1 hull · strength 9.0
    … 3 regiments and 1 hull for the remaining 148 turns
```

## After (same seed, same preset, 201 turns)

```
turn  50 · 8 regs · 4 hulls · purse 85
    [ledger] 85 ducats · labour 2 / 2 · food need 22 · strikes 0
    [ledger] Grain 6 · Meat 30        (36 food in the granary against a bill of 22)
turn  53 · 8 regs · 4 hulls · purse 121
    Trades at the mart — 1 bid, 3 offers
    Crews work the crown's orders.
turn 201 · 8 regs · 4 hulls · strength 30.0 · purse 87
    Spain 7 provinces · 4 hulls · strength 30.0
--- 0 violation(s), 0 note(s) ---
```

- **No shed fires at all** in the 60-turn capture: `grep -c "Dismisses\|Breaks
  up"` reads **0**.
- **The opening force survives the age:** 8 regiments and 4 hulls at the close
  of the 201-turn run, strength **30.0** — the opening force, not the 9.0 the
  old order left.
- **The hands keep working:** the ledger reads `labour 2 / 2` and `strikes 0`
  through the window where the old order struck.

## Suites

`test_market_economy_rules` — 472 passed, five famine-order cases:
- a famine sheds the per-turn cap of two and the next close sheds the last
  mouth above the standard's keep;
- a granary that covers the bill sheds nothing;
- a purse that can buy the gap sheds nothing;
- a thin purse sheds only the gap it cannot buy;
- an empty hull still goes before a colour, two at a close.

CI on the PR: `tests` (impacted suite + ≥80% patch), `build`, `e2e-smoke`,
`docs-lint`, `arch-lint`.

## Bench

`hills eval . -H ai-bench --current` on this tree (seed 1500, Standard, 200
turns, six courts): score **1125.21** ≥ baseline **1012.81**, provinces **7**,
forces **9**, `funded_pct` **43.63** (floor 40). The change touches no planner
order, so the climb's reading is the tree's own.

## PR

- [#1522](https://github.com/waigore/empires-of-the-sea/pull/1522) —
  `fix(ai): the famine order reads the granary and the purse before it sheds`.
