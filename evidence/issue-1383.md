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
