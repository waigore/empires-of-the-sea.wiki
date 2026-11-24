# Evidence — issue #1383

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1383
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1399 (merged, `000ea0ff`) · https://github.com/waigore/empires-of-the-sea/pull/1416 (merged, `c5c21d39`)
- Platform(s) exercised: headless full-AI batch (`tools/ai_vs_ai.gd`, 200 turns, Standard, seeds 1500 and 1501, `--ai=full`), the `test_ai_rules` / `test_civilian_turn_rules` suites, and the ai-bench evaluator.

## Expected

From the issue:

1. A rival court prospects a charted Minor/Tribe mineral tile and signs the deed in ai-vs-ai runs on both seeds.
2. A court with no embassy, at war, or boycotted still cannot prospect or buy there.
3. A priced riches deed outranks a crop deed of the same published price on the court's ledger.
4. No unprospected mineral is ever named or priced (fog rule holds).

## What shipped

**PR #1399 (merged).** `AiExplorerWork.deed_ground` opens a Minor Nation's or
Tribe's charted ground to a rival Explorer where that court could sign the
ground's deed — embassy, no war, no boycott — and `_nearest_unsurveyed` walks
to it; `AiMerchantWork._score` adds the cash a rich tile clears.

**PR #1416.** The deed's *priced* reads were the hole the first PR left in
acceptance 4: `openable_deed`, `priced_offer`, `cheapest_offer` and
`deed_seller` read the headline deposit, the resource and the 15 × base price
with no survey read. One gate now answers all four (`AiMerchantWork.deed_known`):
a crop prices at once, a deposit only once `LandWorks.is_prospected` holds for
the buyer, and the planners that hold a survey publish it.

## Acceptance 2 — the gate holds

`test_war_shuts_the_miners_ground_to_the_survey` (war, no court, the crown's own
ground), `test_a_rival_explorer_digs_the_ground_its_merchant_could_buy` (no
embassy) and `test_a_boycott_closes_the_survey_ground` (new: a boycott closes
the survey as it closes the deed, and lifting it reopens the ground). The gate
reads the seller, the footing and the bond only.

## Acceptance 3 — the rich deed's weight

`test_a_riches_deed_outranks_a_crop_deed_of_the_same_price`: spices (50) and
grain (50) both publish at 750, and the rich tile scores higher
(`AiBuilderWork.RICHES_CASH`, the mine's own reading).

## Acceptance 4 — no deposit is priced before its survey

The leak was reachable, not theoretical. A throwaway probe over the Standard
world (`MapGenerator.generate_world`, 44 × 34) counted the Minor/Tribe
province headlines that need prospecting:

```text
seed 1500: minor/tribe headlines 28, mineral headlines 2
   region 0 Genoa r24 -> iron
   region 0 Poland r34 -> tin
seed 1501: minor/tribe headlines 34, mineral headlines 3
   region 0 Scotland r35 -> tin
   region 0 Genoa r36 -> tin
   region 0 Denmark r46 -> iron
```

Before PR #1416 a court that charted Genoa priced a 1,200-ducat iron deed it had
never dug. After it, `test_the_deed_read_names_no_deposit_before_its_survey`
pins both halves: no price and no deed-book entry before the survey, 1,200 after
`works.set_prospected`, and no deposit at all for a caller that publishes no
survey.

## Acceptance 1 — measured, and not met

Two seeds, 200 turns each, every Great Power on its own planner
(`--ai=full`):

```text
seed 1500 (run_00): purchase_land 0 · deeds held by any court 0 · Minor/Tribe embassy 0
seed 1501 (run_01): purchase_land 0 · deeds held by any court 0 · Minor/Tribe embassy 0
```

The two embassy acceptances on seed 1501 were Poland and Venice — Great Powers.
The chain that must land a Minor's embassy stops two rungs short:

- **The study never lands.** An embassy with a Minor or Tribe needs
  `diplomatic_expertise` (`DiplomacyCatalog.tech_needed`). It sat in a research
  slot for 180 court-turns across seed 1500, funded for 27 of them, and
  Portugal still held it in its plan at turn 201 — no court finished it in
  either run.
- **The bank shuts the rung while it holds.** Every overture to a Minor was
  refused with `the court is banking for its army (the host line X of Y)` on
  11,650 court-turns of run 0 (`AiIncome.bank_refusal`, the conquest-gap
  branch of `AiDiplomacyTreaties.best`). The deed chain's own bypass
  (`chain_matters`) is deliberately off while the gap holds — that is the
  #1384 banking surface, recorded there rather than re-opened here.

So no rival signs a deed of any kind, rich or crop, in these runs. The path's
own legs are pinned at the planner level (`test_a_rival_explorer_walks_to_the_ground_its_deed_covers`,
`test_the_deed_read_names_no_deposit_before_its_survey`), but acceptance 1
awaits the envoy ladder #1384 frees. The issue stays `todo`.

The batch itself exits **1** on the harness's own coverage gate, not on the
deed rows: across both runs it prints
`Exercised 17 of 22 · never-exercised major 2: army.muster, navy.launch`, and
the per-turn records carry **0** `reinforce` and **0** `build` orders in 400
crown-turns. Both runs still resolve their full 200 turns and write their
records. That is the muster/yard surface #1381/#1384 are working; this issue's
change is on the deed reads only.

## Bench

```text
ai-bench-gate: OK score=1236.1724880382774 baseline=1012.811243795764 surface=sha256:85b9dd0e1358…
ai-bench-gate: funded_pct 64.50 (floor 49.00)
ai-bench-gate: hills verify OK
```

## Suites

```text
test_ai_rules + test_civilian_turn_rules: 1080 passed, 0 failed
arch-lint OK (RUB-P3-01…05)
```

The single local red, `test_a_court_read_back_hands_the_same_config`, is
reproduced on clean `main` and only when `scripts/ai_mainline/` is materialized
locally for the bench; its own docstring says it passes on an un-materialized
tree, which is how CI runs it.

## 2026-11-24 — the envoy ladder (PRs #1463 + #1466)

The blocker named on the issue (`conquest_gap` holding the chain) is real and
large. Measured on `main` (`45788d21`), seed 1500, 200 turns, `--ai=full`,
Standard — the bank was the whole wall:

| read, seed 1500, 200 turns | `main` | ladder opened |
|---|---|---|
| overtures refused `the court is banking for its army` | 16,439 | 15,992 |
| consulate-stage overtures legal | 218 | 355 |
| **embassy-stage overtures legal** | **4** | **152** |
| embassies with a Minor Nation or Tribe | none | 9 (Spain: Genoa, Venice, Denmark, Austria, Poland, Scotland, Maya, Inca, Pueblo) |
| deeds signed | 0 | 0 |

Seed 1501 on the same (wider) reading **does sign a deed**: United Provinces buys Tlaxcala's
sugar cane at Tizatlán (region 1) — so the path runs end to end once the ladder
opens, and the deed book was shut by the envoy gate, not by the survey or the
fog rule.

`AiDiplomacyTreaties.best` now reads the deed chain apart from the colony chain
and lets the deed's rung through the bank when
`income.treasury − DiplomacyCatalog.stage_cost(next) ≥ economy.min_treasury`
(the floor the studies and the crews lead from, [DR-20261124-10](dr-20261124-09)).
It names **one seller**: the court's own deed partner (`AiMerchantWork.deed_seller`),
the seller the published nudge walks alone.

| ai-bench, seed 1500, 200 turns | score | earned income |
|---|---|---|
| `main` before either change | 1165.00 | 284.87 |
| every charted seller freed (PR #1463) | 1036.99 | 149.45 |
| the named partner alone (PR #1466) | 1076.98 | 196.65 |

Both pass the frozen gate (1012.81, funded floor 49); a single seed is the
hill's own caveat, so the narrowing is argued on doctrine as well — a banked
court that chains ten sellers buys embassies its deed book cannot use.

**Acceptance 1 is still not met, and the ladder is no longer why.** The turn-201
probe on the fixed tree (throwaway `probe_deeds.gd`, not shipped) reads each
court's roster and its own deed book:

```text
Spain    treasury 2273  roster {builder 3, engineer 2, explorer 4}  embassies 9  buyable 128
France   treasury  912  roster {builder 2, engineer 3, spy 2, explorer 4}  embassies 9  buyable 128
Portugal treasury 1718  roster {builder 3, engineer 2, spy 1, explorer 4}  embassies 10 buyable 130
England  treasury  489  roster {builder 6, engineer 1, spy 1}               embassies 1  buyable 0
Sweden   treasury   88  roster {builder 2, engineer 2, spy 1, explorer 2}   embassies 0  buyable 0
United P. treasury  37  roster {builder 2, engineer 1, explorer 1}          embassies 2  buyable 0
DEEDS total=0 mineral=0                      (seed 1500)
```

Every court holding a Minor's embassy now prices 128–130 buyable deed tiles
(450 ducats on the Old World, 825 on the New). **None of them holds a Merchant**:
the hire needs `merchant_companies`, **2,000 ducats + 4 paper**, and the deed
Merchant's own purse is `treasury − economy.min_treasury` (`AiClaims.purse`), so a
court must hold **2,500** before it may hire one. Spain — the richest, its chain
landed — holds 2,065–2,419 over the run's last 82 turns (turns 120–200), 200–400
short, and touches 2,500+ only on turns 2–7, before any embassy exists.

So acceptance 1 is gated by the purse, not by the deed read: the economy surface
#1432/#1433. The issue stays `todo` until a court can stand the crew that signs
the ground its embassy opens.

Both fixed-tree batches exit **1** on the harness's own coverage gate — `land.assault`,
`navy.launch` and `invade.landing` were never exercised in either 200-turn run — not on
the deed rows; both resolve their full 200 turns and write their records, and the probe
runs (no coverage gate) exit 0.

## Re-measured on the one-floor + hull-yield tree (2026-11-24)

With #1432's hire-ladder floor ([PR #1481](https://github.com/waigore/empires-of-the-sea/pull/1481))
and #1429's hull yield ([PR #1482](https://github.com/waigore/empires-of-the-sea/pull/1482))
stacked (`fix/issue-1429-voyage-hull`, seeds 1500 + 1501, full-AI, 200 turns each):

- The envoy ladder still opens: embassies accepted on both seeds — Poland and
  Scotland on 1500; **Tlaxcala** (a Minor) and Austria on 1501 — and every
  court prices a `market.deed` aim, all deferred on the purse (treasury claims
  0–357 against 450+).
- **Zero deeds signed on either seed in this run.** The purse wall stands:
  the deed Merchant still needs 2,500 (the 2,000 hire + the 500 floor), and
  the money chain (#603 re-route latching the chests, the re-routed college
  burning the fill) keeps every treasury under it. No mineral is ever named or
  priced — the #1416 fog gate holds.
- Adjacent movement on the same tree: seed 1501 **musters after turn 4**
  (3 funded `muster.line` rows) for the first time in a 200-turn run, and
  `navy.launch` is exercised (17 of 22 covered, `land.assault` and
  `invade.landing` remaining).

Acceptance 1 stays gated by the purse — the economy surface #1432/#1433 and
the chest-fill chain above. The issue stays `todo` until a rival can pay the
crew that signs the ground its embassy opens.
