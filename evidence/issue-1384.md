# Evidence — issue #1384

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1384
- PRs:
  - **#1418** — the bank invests above its chest (the split), open; design
    [DR-20261123-17](dr-20261123-17)
- Platforms: headless unit suites and the e2e smoke (desktop). The split is
  AI-surface only — every reading is the same pure planner read a mobile run
  makes (`REQ-P3-03`), so phone parity is the same code.

## Expected

1. A court on `earn` studies and hires from the purse above its chest; the
   chest itself never dips below `bank_chest`.
2. Banked campaigns on the bench show higher `income_per_turn` than the frozen
   baseline, with the storm chest still reached in fewer turns.
3. No new war is declared by a banked court (the deferrable purchase veto
   holds).

## Proof

### Logs

The seed-1500 bench (200 turns, subject Spain, every turn banked — reserve
14,200 against a purse that never catches it):

- **Studies paid where the freeze paid nothing**: 177 of 200 turns carry a
  paid study, 10,950 ducats over the run (~54 ducats a turn). The published
  freeze priced the whole ladder at the `none` preset — an unpaid study the
  ledger still counted as funded — so the frozen court learned nothing while
  it saved.
- **Hires the region's own asks name**: 10 hire events across the run
  (4 Explorer, 2 Builder, 1 Engineer, 2 Merchant, 1 Spy), where the frozen
  court re-hired nothing for the whole campaign (the issue's own measurement:
  a chest fill of ~16 ducats a turn against a 2,200 muster chest, no hires
  for 150 turns).
- **The chest itself never dips**: the invest floor is the court's own cash
  floor (`economy.min_treasury`), never the chest — `bank_chest` stands the
  whole run, and every deferrable purchase (the auction's speculative bids,
  the deed, a new war) still reads it.

### The signed bench report

`reports/ai-bench/latest.json` on the PR tree (turns 200, seed 1500, size 1,
`ai=bench`), signed and verified by the CI gate:

| metric | baseline | this tree |
|---|---|---|
| score | 1012.81 | **1015.96** |
| provinces | 7.00 | 7.00 |
| forces | 3.00 | **6.00** |
| funded_pct | 78.01 | 67.47 (floor 49.00) |

The funded share moves with what the ledger prices: the freeze counted a
0-gold `none` study as a funded row, and the split prices the study the
college actually pays — the share's own meaning is what the retune keeps
honest, not a second score.

### The veto holds

The PR's diff touches no war-path file (`ai_diplomacy_gates.gd`,
`ai_diplomacy_desire.gd`, `ai_diplomacy_planner.gd` are byte-identical to
main). Every deferrable purchase keeps its published gate: the pact break and
the envoy rung read `AiIncome.bank_refusal`, and the war the banking court
cannot yet pay for stands behind the same bank the buy-out read
(#995's own gates).

## Tests

| test | proves |
|---|---|
| `test_the_banked_college_leads_from_the_invest_floor` | the published chest prices every slot at `none`; the same purse above the invest floor keeps the published preset |
| `test_a_banked_court_hires_the_crew_its_own_asks_name` | the region's own ask leads while banked; the taste's extra crew waits |
| `test_the_bank_reads_earn_as_the_investments_goal` | the split read names every caller it keeps on the published read |
| `test_the_capital_rail_prints_the_bank_that_holds_the_hire` | the crown's rail names the purse the banked court's own ask waits on, not a blanket refusal |

Impacted suites at **2,890/2,890** on the PR tree; patch coverage **92%**
(37/40 lines); e2e smoke and auto pass.
