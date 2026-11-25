# evidence/issue-1517

**Issue:** #1517 — war desire sticks at 40 behind pacts; a court with a full war
chest and a released bank opens no crown war after turn 10.
**Expected:** on a 200-turn seed-1500 full-AI run at least one Great Power breaks
a pact and declares a crown war after turn 10; `muster.line` funds past turn 4
and `land.assault` is exercised; seed 1501's colony/deed flywheel does not
regress; the anti-churn guards hold; unit tests pass and `ai-bench` holds.
**Platforms:** headless Godot 4.7.2 on Linux (the AI surface only; no phone or
layout path moves).

## Fix

[DR-20261125-13](dr-20261125-13). One reading, in two places:

- `AiIncome.banking` compared the court's regiments with
  `AiArmyReinforce.desired_regiments(config, true)` — `army.regiment_target +
  army.war_extra`. `war_extra` (4) is the increment a **war** justifies, so a
  court at peace was asked for the army the war it had not opened would have
  paid for. On seed 1500 its peace stand is 8 (the guard, 5, raised by the
  thinnest wall ahead) and its war target 9.
- The bank now reads the **peace-time** stand (`desired_regiments(config, false)`)
  in both `banking()` and `bank_refusal`'s message. The win-bar gap and the
  purse leg (`bank_chest` plus the cheapest line's price) are unchanged, so a
  court whose host is under its peace stand or whose chest is not yet in the
  purse still banks.

Nothing else moves: the desire math, `BREAK_MIN_DESIRE`, `AiVictoryPressure`'s
press, the truce brake and the buy-out leg are untouched.

## Before — seed 1500, 200 turns, `--ai=full --historical` (`main` + #1522)

| Reading | Value |
|---|---|
| Declarations | 52, **0 on a Great Power** |
| Pact breaks | 1 (turn 4) |
| Crown wars after turn 10 | **0** |
| `war.declare` | 52, t2..t201, 3 of 6 courts |
| `land.march` | 5 events, t2..t8, 2 courts |
| `army.muster` | t2..t9, 21 funded |
| `land.assault` | **0** |

Portugal's trace: it reached stage `near` (258‰ of the bar), broke its pact with
Spain at turn 4 at desire 73, then sat at desire **80** with
`the court is banking for its army (the host line 8 of 9)` from turn 5 to turn
200 — while its own ledger dropped the ninth regiment as
`muster out of reach 40 turns`. Every war candidate on the board carried that
same line (801 of the 6,000 Great Power candidate rows).

## After — same seed, same preset, same 200 turns

| Reading | Value |
|---|---|
| Declarations | **127**, **5 on a Great Power** (4 after turn 10) |
| Pact breaks | **4** (t4, t31, t74, t75) |
| Crown wars after turn 10 | England→Portugal **t32**, **t78**, **t100**; Portugal→Spain **t76** |
| `war.declare` | 127, t2..t201, **4 of 6 courts** |
| `land.march` | **9 events, t5..t134**, 4 courts |
| `army.muster` | t2..t8, 18 funded |
| `land.assault` | 0 (see below) |
| Closing techs | 39 / 23 / 22 / 21 / 3 |
| Deeds | Spain 17 |

Portugal: desire 73 at t73 → `break_nap` on Spain at t74 (utility 63) → a second
break at t75 (utility 83, desire 93) → `declare_war` at t76. England broke its
pact with Portugal at t31 and declared at t32.

## What this does not reach

`land.assault` still never fires, and the reason is not diplomacy. A court at war
wants 9 regiments; its `muster.line` claims a **2,200 treasury chest** it never
fills (Portugal peaks near 1,340 while it burns ~450 a turn on the college), so
the host stays at 8 and no storm clears a researched wall. `land.march` runs to
turn 134 but every march is staging inside the court's own land. That residual —
post-turn-4 musters and `land.assault` — is #1518's check, with this reading
recorded.

## Seed 1501 — the colony/deed flywheel

Same preset, 200 turns, on this tree:

- `colonise.voyage` **60 events, t2..t201** — the chain keeps opening all age.
- `colonise.land` **8 landings**.
- **13 deeds signed** (United Provinces 11, France 2).
- Every court closes at 8–9 regiments and 6–7 Old World provinces: no
  premature-war collapse, no bankruptcy.

## Anti-churn

The declare → white peace → declare cycle on Minor Nations is **pre-existing**:
England→Venice 10 times on the before tree, France→Denmark 9 times on the after
tree. It is the same pattern on both, now shared by every court instead of
England alone. No pair re-declares inside its truce window, and the buy-out leg
is unchanged.

## Bench

`hills eval . -H ai-bench --current` (seed 1500, 200 turns): score **1248.45** ≥
baseline **1012.81**, provinces 7, forces 9, `funded_pct` **49.84** ≥ floor 30 —
up from 1128.65 / 34.61 on the tree #1525 merged.

## Suites

`test_a_ai_rules` 847 passed (`test_the_bank_read_is_the_gap_the_host_and_the_purse`
now pins the new read); `tools/lint_arch.py` OK; `tools/check_ai_bench_report.py
--base origin/main` OK.

## PR

- Merged: [#1526](https://github.com/waigore/empires-of-the-sea/pull/1526) (squash `577d1965`).
