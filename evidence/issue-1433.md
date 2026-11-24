# evidence/issue-1433

**Issue:** #1433 — the Auto seat never leaves a food strike (175 turns on 73
ducats with no labour).
**Expected:** an Auto campaign does not sit in a food strike; the seat feeds its
hands or sheds a mouth, and its log carries no run the phase refuses.
**Platforms:** headless Godot 4.7.2 on Linux (the desktop drive and the CI
suites; no phone/layout path moves).

## Fix

[DR-20261124-09](dr-20261124-09): `MapPlayLarderRecovery` files a **famine
order** — once the coming close would leave the pool unfed a second turn
running, the court sheds the mouths its harvest cannot carry (an empty hull
through the breaker's yard, then the thinnest colours through Dismiss) until its
bill fits under the land — and `AiEconomyPlanner.production_orders` books its
runs against the idle labour the Production phase will really have
(`MapPlayEconomyLarder.idle_labour`).

## Before (seed 1500, Standard, Auto from turn 3, `main`)

The crown's harvest read 15 rations (grain 13 + meat 2) against a bill of 22
(army 12, navy 8, pool 2). It spent its last ducats on grain and then struck,
and every turn to 201 read the same:

```
turn  31 .. 201 · 73 ducats (+0, bar said +0) · 8 regs · 4 hulls · 9 civs · 7/0 provinces
    Sets 1 production run
    Trades at the mart — 1 bid, 3 offers
    Crews work the crown's orders.
    ... the ledger: 73 ducats · labour 0 / 2 · food need 22 · strikes 2
```

## After (same seed, same preset, same Auto at turn 3)

A throwaway probe of the same run (`playtests/probe_1433.gd`, deleted after the
measurement) printed the larder and the labour every turn:

```
turn 43 · slack -7 · purse 105 · regs 8 · hulls 4
  store 20 · army 12 navy 8 pool 2 wards 0 · strikers 2 · idle 0
AUTO ["Turn 43 …", "Trades at the mart — 1 bid, 3 offers", "Crews work the crown's orders."]

turn 44 · slack -7 · purse 78 · regs 8 · hulls 4
  store 20 · army 12 navy 8 pool 2 wards 0 · strikers 2 · idle 0
AUTO ["Turn 44 …", "Breaks up 3 hulls — 3 peasants return to the pool",
      "Dismisses 5 regiments — 5 peasants return to the fields",
      "Trades at the mart — 1 bid, 3 offers", "Crews work the crown's orders."]

turn 45 · slack 0 · purse 171 · regs 3 · hulls 1
  store 21 · army 3 navy 2 pool 10 wards 0 · strikers 0 · idle 10
AUTO ["Turn 45 …", "Sets 4 production runs", "Trades at the mart — 1 bid, 1 offer", …]

turn 80 · slack 0 · purse 792 · regs 3 · hulls 1
  store 30 · army 3 navy 2 pool 10 wards 0 · strikers 0 · idle 10
AUTO ["Turn 80 …", "Sets 1 run and 1 work order", "Offers at the mart — 1 good", …]
```

- **The strike lasts two turns** (42–43) before the famine order fires, and the
  ledger stops reading `0 / 2`: the pool stands at **10 labour, 10 idle** from
  turn 45 to the end of the run.
- **The economy breathes again:** the purse climbs 78 → 832 by turn 80 (it was
  frozen at 73 for 175 turns before), and the seat files a run every turn whose
  hands it has.
- **No run the phase refuses:** at turn 43, with the pool on strike (idle 0), the
  seat's household logs no `Sets N production runs` line at all; the ledger's
  counsel reads `too few hands stand idle in the fields` instead of
  `the court would run Fabric ×1`.

## Suites

`test_larder_recovery` (new: the streak, one thin turn, a famine's shed, a
carried bill, an empty hull before a colour, nothing to shed), `test_ai_rules`
(the plan spends the phase's hands), `test_market_economy_rules` (the counsel
names the strike), `test_auto_mode` (the despatch), plus the impacted suites the
impact map selects.

## Suites and bench

- CI: `tests` (impacted suites + ≥80% patch), `build`, `e2e-smoke`, `docs-lint`,
  `arch-lint`, `ai-bench-report` on the PR.
- `hills eval . -H ai-bench` on the merged tree: score **1076.98** ≥ baseline
  **1012.81**, provinces 7 = 7, forces **9 vs 3**, `funded_pct` 86.70 (floor 49).

## PR

- [#1468](https://github.com/waigore/empires-of-the-sea/pull/1468) —
  `fix(ai): the starving seat sheds the mouths its land cannot carry`.
