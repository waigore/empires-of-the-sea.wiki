# Evidence — issue #724

- Issue: https://github.com/waigore/empires-of-the-sea/issues/724
- PRs: https://github.com/waigore/empires-of-the-sea/pull/754 (**merged** 2026-11-15, squash)
- Platform(s) exercised: headless rules suites (desktop logic); ai-bench 200-turn headless
- Status: **in progress** — tasks 1–2 merged on #754; task 3 (the deed as a
  ledger aim escalated through #603's policy) and the full-AI gate wait on
  [#603](https://github.com/waigore/empires-of-the-sea/issues/603) (Container 1
  dispatch order).

## Expected

(from the issue)

- Merchant staff target reads the openable chain — train while an embassy is
  openable or a deed is affordable, not only when a deed is already buyable.
- The land-envoy bonus opens the envoy chain on a priced deed without
  requiring the Merchant tech already unlocked; fog and purse gates read the
  court the chain will serve, not only this turn's floor.
- The deed is an aim in the objective ledger (saving + escalation through
  #603's policy).
- Gate: 200-turn full-AI (seed 1500, Standard): deeds > 0 by t50; at least one
  court fills a ration or build-input bid through first right of refusal
  (`is_frr` in the Deal Book); the destitute reading improves against
  [evidence/issue-676](evidence/issue-676).

## Proof (tasks 1–2)

### Tests

`gd-tools test` impacted suites (14): **1541/1541 pass**; patch coverage 89%
(gate 80%). arch-lint, docs-lint clean.

New cases pinning the opened loop:

- `test_an_openable_chain_trains_one_merchant` — no embassy yet, priced deed
  from a charted Minor → the staff target names one Merchant and the court
  trains it (the loop's staff side no longer waits on the embassy).
- `test_the_openable_chain_needs_peace_charting_and_an_unsigned_deed` — the
  chain read opens at any purse (treasury 0 still openable), and closes on an
  embassy, a war with the seller, or an already-signed deed.
- `test_a_priced_deed_opens_the_envoy_chain_tech_or_not` (both mirrored
  suites) — the overture utility carries `LAND_ENVOY_BONUS` with **no**
  Merchant tech and with it; the lift disappears when the deed is already
  signed. The tech is no longer a bar.
- `priced_offer`/`cheapest_offer` pair — the published price (750 for the
  grain deed) is readable at an empty purse, while `cheapest_offer` still
  returns 0 there: this turn's floor still bars the signature itself.

### ai-bench (200 turns, seed 1500, Standard, ai=bench)

Signed run `reports/ai-bench/724-deed-chain.json` (hills 0.12.1):

```text
PASSED  score=1813.77  provinces=16  forces=8  funded_pct=58.0052
```

The opened chains spend stage costs earlier, so the bench floor moves with the
surface: score 1814.09 → 1813.77 — **income per turn only** (87.09 → 86.77);
provinces (16), forces (8) and the funded share (58.005, floor 58.0) are
unchanged. Re-measured on the PR branch per the #743 re-bind precedent; the
guards floor is untouched.

## Notes

- The measured gate (deeds > 0 by t50, first-right fills, destitute-reading
  improvement vs evidence/issue-676) is **not yet claimable**: a court saving
  for a deed needs the ledger aim with #603's escalation/re-route before the
  purse can actually reach the 750-ducat deed from the ~t10 floor. This page
  records the loop-opening half only.
- No wiki follow-up listed on the issue (the path stays as published); the
  wiki's published rules are untouched by this PR.
