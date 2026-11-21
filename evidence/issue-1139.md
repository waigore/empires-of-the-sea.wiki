# Evidence — issue #1139

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1139
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1169 (merged, `e8d1eede`)
- Platform(s) exercised: Linux, headless runs — full-AI observer
  (`--ai=full`, 39 resolved turns) and the 200-turn bench campaign
  (`--ai=bench`, seed 1500), both on the merged tree.

## Expected

A stranded voyage's claim crew is hired while the claim stands, at war or
banked, and the colony sails in a comparable `--ai=full` run.

## Proof — the colony sails (full-AI run)

United Provinces walks the whole claim in the open:

```text
t3  United Provinces musters a Merchant.
t6  United Provinces's Explorer lands at Tucapel.
t9  United Provinces's Merchant lands at Tucapel.
t16 United Provinces's army lands at Cusco.
t16 United Provinces occupies Cusco unopposed.
t16 UP provinces_new: 1   (its first New World province, on the claim's shore)
```

The claim crew was hired while the claim stood and the colony followed. In
the 200-turn bench the same shape repeats: 7 embassies land, and the claim
voyage is the only path that put a merchant ashore in the old run.

## What changed

`AiCivilianHire.training_order` carves the claim crew out of both refusals:
while a stranded voyage still asks for its crew and the expedition reads
stranded, that one Merchant is hired like a provision crew — not shut by the
war footing or the bank. The carve-out is per-claim, not per-roster. The
stranded read is stamped once per region, so the aim and the hire cannot
disagree.

Tests: `test_a_stranded_claims_merchant_is_hired_at_war_and_banked` — the
claim Merchant is hired on a war footing and while the court banks (765
ai-rules cases pass).

## Honest gaps

- The run above shows the hire at peace (t3, before the bank or the war
  footing closed). The at-war and banked hires are locked by the unit test,
  not yet by a run: in the bench campaign the subject never musters a
  merchant, because its paper stock never reaches the 4 sheets the merchant
  costs — a hire the purse cannot pay is refused by the catalog before the
  carve-out is even reached. That paper gap is a separate follow-up, not part
  of this issue's carve-out.
- Status: left on todo until a run shows the carve-out firing under war or
  bank, or the paper gap is fixed.
