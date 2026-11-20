# Evidence — issue #1135

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1135
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1173 (squashed into
  main as 4274ff30, report commit 4274ff30→c1b54618 follow-ups)
- Platform(s) exercised: Linux, headless full-AI observer

## Expected

In a comparable `--ai=full` run a court holding the coin for an offer makes it
(no banking refusal while the purse covers the offer), or the bank names the
army aim it waits on and that aim moves; at least one embassy and one Minor or
Tribe deed land in a 200-turn campaign.

## Before

`conquest_gap` read true on 1,200 of 1,200 court-turns, and the offer set was
refused with "the court is banking for its army" on 1,029 of 1,200 court-turns
(86%):

```text
colonise.tribe_chain funded 70 court-turns, blocked 579 (at war: no new chain)
on the funded turns its overture was refused for banking on 395 candidate rows,
and exactly one embassy lands (England and Tlaxcala, t157)
market.deed funded 33 court-turns, deferred 240, blocked 522; deeds held 0
```

The `chain_matters` bypass written for exactly this case sat **below** the
banking refusal in `AiDiplomacyTreaties.best`, so it never ran while the court
banked — and a court below the bar banks on every turn it cannot cover both.

## Proof

- The funded chain outranks the bank: the colony ambition is read **before**
  the bank's refusal, so the bypass finally runs. A court with no funded chain
  keeps the bank's face.
- Every banked refusal in the trace names the army aim the purse is held for
  ("the court is banking for its army (the host line X of Y)") — an aim that
  moves once the chest is paid. The pact break's gate shares it.
- The deed Merchant is hired while the court banks once the court's own ledger
  funds a priced, openable deed (#1139's carve-out shape in the same hire-gate
  clause); the deed price rides the region context, so the hire and the
  `market.deed` aim read the same purchase. Without a priced deed the bank
  still holds the purse.

Tests (`tests/test_ai_rules.gd`):

- `test_a_banking_court_walks_its_funded_chain` — a funded chain walks while
  banked; a chain-less court keeps the bank's face.
- `test_a_deed_merchant_is_hired_while_the_court_banks` — the deed Merchant is
  hired while banked; refused without a priced deed.
- The named-aim assertions in the existing banked-refusal cases (overture and
  pact break).

All 764 ai-rules and 313 diplomacy cases pass; arch-lint green.

**Measured** — the signed hills report on the merged tree: `funded_pct` moved
**50.08 → 63.68** (the chain and the deed walk again; the bank's face no
longer outranks them), score 3289.12 ≥ baseline 1904.52, provinces 29 ≥ 27.
That is the acceptance reading "the bank names the army aim it waits on and
that aim moves" — the ledger funds the aims it ranked at the published share
again.

## Notes

- Container: #1145, batch 3 (last). Hard dependency #1126 (closed by #1146);
  sequenced after #1140 (churn), #1139 (shared clause) and #1143 (the line the
  bank waits on).
