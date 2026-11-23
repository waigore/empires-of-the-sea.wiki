# Evidence — issue #1384

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1384
- PRs:
  - **#1418** — the bank invests above its chest (the split), merged; design
    [DR-20261123-17](dr-20261123-17)
  - **#1423** — the bank holds the declaration too, merged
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

### The split (PR #1418)

The seed-1500 bench (200 turns, subject Spain), off the per-turn trace:

- **Studies lead**: the college's ladder and doors price against the court's
  own cash floor (`economy.min_treasury`) while it banks, never the chest. 198
  of 200 turns carry a paid study (50 ducats on 64, 150 on 122, 450 on 11,
  1,300 on 1). The freeze priced the whole ladder at the `none` preset — an
  unpaid study the ledger still counted as funded.
- **The region's own asks keep the works purse**: 7 hire events and 5 bank
  refusals, against 149 refusals and no chart crew before the split. The
  court's own taste beyond the asks still waits.
- **The purchases stand down**: the auction's speculative bids, imports above
  the works floor, the deed, the pact break (#995), the envoy rung (#1135) and
  — after #1423 — the declaration.

### The declaration (PR #1423)

The war gate reads the same `AiIncome.bank_refusal` the pact break and the
envoy rung answer, so a court saving for its host opens no new war. On the same
seed-1500 trace the merged tree printed 58 declarations; with #1423 it prints
**1** — turn 1, on a purse of 10,160 against a 2,200 chest, where the bank is
already released. The declaration leads again the turn the host's price stands.

### The signed bench report

`reports/ai-bench/latest.json` on the #1423 tree (turns 200, seed 1500, size 1,
`ai=bench`), signed and verified by the CI gate:

| metric | baseline | merged tree |
|---|---|---|
| score | 1012.81 | **1165.00** |
| provinces | 7.00 | 7.00 |
| forces | 3.00 | **9.00** |
| income_per_turn | 200.44 | **284.87** |
| funded_pct | 78.01 | 87.73 (floor 49.00) |

The funded share moves with what the ledger prices: the freeze counted a
0-gold `none` study as a funded row, and the split prices the study the
college actually pays.

## Tests

| test | proves |
|---|---|
| `test_the_banked_college_leads_from_the_invest_floor` | the published chest prices every slot at `none`; the same purse above the invest floor keeps the published preset |
| `test_a_banked_court_hires_the_crew_its_own_asks_name` | the region's own ask leads while banked; the taste's extra crew waits |
| `test_the_bank_reads_earn_as_the_investments_goal` | the split read names every caller it keeps on the published read |
| `test_a_banked_court_declares_no_new_war` | the war gate refuses on the bank and the published declaration leads past the host's price |
| `test_the_capital_rail_prints_the_bank_that_holds_the_hire` | the crown's rail names the purse the banked court's own ask waits on, not a blanket refusal |

`test_ai_rules` 829 pass; impacted suites (`test_a_map_screen`,
`test_civilian_turn_rules`, `test_market_economy_rules`,
`test_diplomacy_rules`) 1,122 pass; e2e smoke and auto pass; docs and arch lint
clean.
