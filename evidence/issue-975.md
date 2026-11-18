# Evidence — issue #975

- Issue: https://github.com/waigore/empires-of-the-sea/issues/975
- PR: https://github.com/waigore/empires-of-the-sea/pull/984 (merged 2026-11-18, squash `feat(ai): a court that cannot re-arm buys out of its crown wars (#975)`)
- Platform(s) exercised: ai-bench (`hills eval . -H ai-bench`, seed 1500, Standard),
  headless bench trace (`tools/ai_vs_ai.gd --ai=bench`, frozen `baseline_planners`
  @ `2c382bb2` via `tools/sync_ai_mainline.py`), unit suites (`tests/test_ai_rules.gd`)

## Expected

From the issue: a court at war with a fellow Great Power, on an overstretched
footing (`fronts`) or with a purse under its muster floor, puts the white peace
to that crown itself — the press may keep the desire high, but a war the court
cannot re-arm for is a peace it takes while it saves for the army that can. And
while the purse stands under the muster floor the court opens no new crown war,
so the peace lasts long enough to matter. Minor and Tribe wars stay open.

## Proof

### The planner composes the peace the desire bars (acceptance 1)

Unit coverage in `tests/test_ai_rules.gd` (all green on the branch):

| test | proves |
|---|---|
| `test_a_poor_court_buys_out_of_the_crown_war_it_is_fighting` | one front, desire ≥ bar, purse under the muster floor → `offer_peace` to the crown enemy (the published planner blocks it "war still worth waging") |
| `test_a_poor_court_opens_no_new_crown_war` | the same purse blocks a fresh Great Power declaration ("saving for the army: no new crown war") |
| `test_a_rich_court_keeps_its_crown_wars` | the starting purse keeps the published planner: the war stands, the next crown war opens |
| `test_a_minor_war_is_never_bought_out` | the same poor purse buys out the crown war beside a Minor war and leaves the Minor war open |
| `test_the_buy_out_waits_out_the_peace_cooldown` | a refused buy-out waits out the pair's published peace-offer cooldown |

### The frozen-bench reading

`hills eval . -H ai-bench` on the committed tree (`fix/975-buys-out-of-its-crown-wars@241e10cf`),
seed 1500, frozen `baseline_planners` @ `2c382bb2` — signed report
`reports/ai-bench/910-22-price-and-truce.json`:

| tree | score | reading |
|---|---|---|
| main (`latest.json` @ #937) | 1970.68 | 16 OW · 0 NW · 5 reg · 3 ships · income 166.85 · funded 90.85 |
| probe 021 — the gated-floor purse leg + a purse hold | 1957.07 | 16 OW · income 153.23 · funded 80.70 — the hold never bit, the carousel ran |
| **probe 022 — this PR (the price purse leg + the truce brake)** | **2066.89** | **17 OW · 0 NW · 5 reg · 3 ships · income 163.08 · funded 93.38** |

+96.21 over main, `passed: true` (≥ the 1904.52 baseline), `guards.json`
funded floor 58 easily held (93.38). The whole 021 drop was the income term;
022 recovers it and adds a province and ten points of funded share.

### The trace, on the frozen bench

Headless `tools/ai_vs_ai.gd --ai=bench` (seed 1500, mainline synced to the
frozen `2c382bb2`), `run_00_turns.jsonl` read for Spain (faction 0):

- **The crown wars are bought out in the opening's aftermath.** 84 white-peace
  events land by t23; Spain's own opening wars on United Provinces, Sweden,
  Portugal and France all end (t11 UP, t14 Portugal, t14 France, t17 Sweden
  among them), and the footing reads `peace` from t23.
- **The truce brake holds exactly.** Spain's re-declarations fire one turn
  past each 30-turn truce expiry — UP at t52 (peace ~t20), Sweden at t53,
  Portugal at t77, again at t110, t142, t173 — and the purse leg buys each
  re-declared war out within 1-2 turns, so a crown war never stands longer
  than the flicker. Probe 021's carousel (declare t18, sign t19, re-declare
  t22, every 4-turn cooldown) is gone.
- **The market top-up reads open.** The "opens no speculative bid (at war)"
  refusal rows now appear only on the flicker turns (t44-46, t54, t77-79,
  t110-111…); at peace the top-up is not refused.
- **What the keeper does not yet convert** — the purse hovers ~540 with the
  cash floor (the war chest reads 0 through the muster's labour gate, so the
  income pass never saves toward the ~2,200 price), no muster or crew hire
  fires after t23 (regiments stay 5, workers 3), and the colony never sails
  (`provinces_new` 0). Those doors are open; the mass behind them is #974's
  half of the sequence, and the labour/fabric shortage that holds it is the
  stall the next lever faces.

### The second seed

Seed 1501 spot-check (unofficial param, same instrument and scoring): **1941.32
on both trees — byte-identical** (13 OW · 8 NW · 4 reg · 10 workers on each).
The doctrine is inert on that map — its Spain never stands in crown wars the
press pins above the bar, so nothing is bought out and nothing is lost. The
keeper's +96.21 on seed 1500 is not a regression in disguise on the second
seed.
