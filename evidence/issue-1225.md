# Evidence — issue #1225

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1225
- PR: https://github.com/waigore/empires-of-the-sea/pull/1229
- Platform(s) exercised: macOS, headless full-AI observer
  (`tools/ai_vs_ai.gd --ai=full`, Standard maps, 200-turn caps) and the
  signed ai-bench hills report (seed 1500, subject Spain).

## Expected

- In a comparable 200-turn run, a court with an embassy and a priced deed
  musters the Merchant and a deed lands (`deeds held > 0`).
- The at-war/banked Merchant hire from #1139 shows in the same run.

## Proof — the banked court pays the Merchant, and the deed lands

Full-AI run, seed 1503, Standard, 200 turns, no winner. United Provinces
walks the whole chain in the open:

```text
t7  United Provinces's Explorer lands at Chimú.        (the claim grounds)
t8  UP hires no new crew (the bank holds the purse).   (spendable purse empty)
t9  goal=earn, reserve=5,500 — the bank chest.         (conquest bank holds)
t9  United Provinces musters a Merchant.               (works purse pays 2,000)
t10 United Provinces's Merchant boards at Ámsterdam.   (the claim voyage)
t15 United Provinces's Merchant lands at Chimú.
t46 Inca accepts the Embassy.                          (the deed's seller)
t73 UP's civilians take 2 work orders.                 (one is the purchase)
t74 UP deeds held: 1                                    (the deed is signed)
t200 UP deeds held: 1                                   (held to the cap)
```

On `main` (commit `4f955b06`) the same seed never musters a Merchant — the
t9 read refuses the hire for the bank — and no deed lands; that campaign
resolves at t113 with Sweden winning.

## Proof — the ride, not the roster

Seed 1504 (and again on 1506): United Provinces musters a **second** Merchant
at t12, while the bank holds a 5,500 chest and the spendable purse is empty —
`goal=earn`, `musters a Merchant (the court's taste)`. The taste lead can only
name a crew that is in the queue, and the Merchant only enters the queue
through the ride purse. That Merchant (and the opening one) go on signing
deeds for the rest of the campaign:

| Seed | Run length | Deeds held (end) |
|------|-----------|------------------|
| 1503 | 200 turns, no winner | 1 |
| 1504 | 110 turns (resolved) | 7 |
| 1506 | 142 turns (resolved) | 9 |
| 1508 | 200 turns, no winner | 9 |

## Bench (CI gate)

Signed hills report `reports/ai-bench/1225-deed-merchant-ride-purse.json` on
the branch: score **3098.71** (baseline 1904.52), provinces 27, funded_pct
**59.60** (floor 49). `tools/check_ai_bench_report.py --base origin/main`
passes. The subject ran the full 200 turns, no early win.

## What changed

`AiCivilianHire.merchant_ride_purse(context)`: while the Merchant's own
carve-out stands — a priced, openable deed (#1135) or a stranded claim's crew
(#1139) — its hire draws on the **works purse**, the same purse the deed's
purchase prices against (`LandPurchase.check` reads the region's `treasury`
row). The hire queue's affordability gate and the final `can_afford` read
both use it, so the Merchant can actually be taken when the gate is open.
Every other hire keeps its published purse; the college ladder still stands
behind the chest (#1059).

Tests: `test_a_banked_court_pays_the_deed_merchant_from_the_works_purse` — a
banked court (spendable 300, works 2,500) pays the deed Merchant; the
stranded claim's Merchant rides the same purse at war; a short works purse
takes no Merchant; the spy keeps the bank's face. 1,975 impacted cases pass.

## Honest gaps

- The **banked** Merchant hire shows in the runs (t9 seed 1503; t12 seed
  1504/1506 — both with the chest at 5,500 and the spendable purse empty).
  The **at-war** leg stays unit-locked, not run-shown: the war footing shuts
  deed hires by design (DR-20261116-15), only the stranded claim opens them,
  and in these runs no crown had a stranded claim during a war with a purse
  that could pay. #1139's acceptance read the pair as "at war or banked".
- The bench campaign on seed 1500 resolves as a 59-turn war sprint in a
  direct harness run; the signed hills report (its own staged baselines) ran
  the full 200 turns. The deed walk is a peacetime behaviour and shows on the
  full-AI seeds above.
