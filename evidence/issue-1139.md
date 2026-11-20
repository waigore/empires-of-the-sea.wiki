# Evidence — issue #1139

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1139
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1169 (squashed into
  main as e8d1eede)
- Platform(s) exercised: Linux, headless full-AI observer

## Expected

A stranded voyage's claim crew is hired while the claim stands, at war or
banked, and the colony sails in a comparable `--ai=full` run.

## Before

Spain's civilian count never rose above 4 in the run and its hire was refused
on 56 of 57 turns:

```text
the bank holds the purse: no spare crew ×40
at war: no new crew ×16
```

`AiCivilianHire.training_order` returned `REASON_CREWS` for an Explorer or a
Merchant whenever the footing shut the expansion slot, and `REASON_BANK` for
every crew outside `PROVISION_CREWS` whenever the court was banked. The
Merchant the stranded-voyage aim waits for (#1127, #1132) was never hired
after the opening, and a voyage that stranded mid-campaign stayed shut for the
rest of the game.

## Proof

`AiCivilianHire.training_order` carves the claim crew out of both refusals:
while a stranded voyage still asks for its crew (`voyage_crew_kind` == the
expansion crew being taken) and the expedition reads stranded, that one
Merchant is hired like a provision crew. The carve-out is per-claim, not
per-roster: the same footing still shuts the Explorer the claim does not ask
for, and a deed Merchant without a stranded claim still stands behind the
chest (#1059's shape).

The stranded read is stamped once per region by
`MapPlayCivilianPlan.region_context` (`MapPlayObjectiveVoyage.claim_stranded`,
the ledger's own read), so the aim and the hire cannot disagree.

Tests (`tests/test_ai_rules.gd`):

- `test_a_stranded_claims_merchant_is_hired_at_war_and_banked` — the claim
  Merchant is hired on a war footing and while banked; the roster's other
  expansion crew stays shut; the deed Merchant without a claim reads
  `REASON_BANK`.

All 761 ai-rules and 246 civilian-turn cases pass; arch-lint green; signed
hills report green on the merged tree (score 3304.53 ≥ baseline 1904.52).

## Notes

- Container: #1145, batch 2. #1135 reuses this carve-out's shape in the same
  hire-gate clause for the deed Merchant.
