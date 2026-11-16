# Evidence — issue #842

- Issue: https://github.com/waigore/empires-of-the-sea/issues/842
- Container: https://github.com/waigore/empires-of-the-sea/issues/840 (Container 5.2)
- Depends on: [#841](issue-841) (the deed lever) — merged as PR #846
- Platform(s) exercised: 200-turn full-AI (`--ai=full`, seed 1500 / Standard);
  ai-bench 200-turn headless
- Status: **in progress — 4 of the 5 gates met.** The campaign resolves. The
  whole-workforce-strike gate is not met, and the measurement says the next
  lever is the owner's call the issue itself asks for.

## Gate, measured on `main` after #841 (commit `da0f54d8`)

| gate | reading | verdict |
|---|---|---|
| no whole-workforce strike after t20, any court | Sweden **160** turns (whole workforce), Portugal 3, United Provinces 1 | **fail** |
| `reinforce` rows in turns 41–160, ≥ 3 courts | **4** courts (0, 1, 2, 4) | pass |
| a winner inside 200 turns | **England, military victory on t179** | pass |
| ai-bench ≥ `baseline.json` | 2033.18 ≥ 1904.52 | pass |
| muster legality identical on the human path | no rules file touched | pass |

Strike census on the same run: England 4 turns, Portugal 5, United Provinces 2,
France 0, Spain 0 — the three courts the issue names are down from 99/160/181 on
`main` before #841. Sweden, which was clean before, carries the residue.

## Why Sweden starves — the measurement

| reading | `main` @ #839 (no merchant hired) | `main` @ #841 (merchant hired) |
|---|---|---|
| Sweden's larder store | 36 → 42, flat | 46 → **1** by t15, then pinned at 1 |
| Sweden's food slack | ≥ 0 | **−3**, every turn from t25 |
| Sweden's deeds | 0 | 4 (first at t37) |
| campaign | no winner | England wins t179 |

The Merchant costs **2,000 ducats + 4 paper**. At the book's grain price (50) that
is **40 rations** — and the Minor/Tribe book offers only **5** food units a turn
against **88** of demand on this seed. The hire does not lose Sweden a tile or a
building; it spends the grain the court would have bought, and a 7-province
court has no surplus to replace it.

## Levers measured and rejected (this run)

| lever | result |
|---|---|
| provision premium on any court with slack ≤ 0 (drop the muster-due condition) | **no deeds, no winner** — the builders spend the paper the Merchant hire needs, and every court stalls |
| the same, strict (`slack < 0`) | same: no deeds, no winner |
| a colony food gate (a court with negative slack opens no new Tribe chain) | **no winner, no deeds**; Sweden still starves — the colonies were not the cause |
| a fed-gated Merchant hire (`larder_slack > 0`) | **no deeds at all** — `food_slack` is negative for every court at hire time, so the door never opens |
| the Merchant above the survey queue instead of above the second Builder | identical to the shipped tree (Sweden still 160) — the cost, not the queue position, is the harm |

## What the issue asks for, and what it needs

> If the fed-tree measurement shows the parity signature needs more than the
> market can give, the next lever is the owner's call, recorded in a DR — not a
> rules change by stealth.

That is where this stands. The market route opened (deeds at t37, 20 first-right
fills, the campaign resolves) and the last court's famine is a **purse-versus-
larder** problem the AI surface cannot solve without changing a published
number. The candidate levers, for the owner:

1. **A cheaper Merchant** (2,000 → under one turn's grain bill for a small
   court) — a `CivilianCatalog` price, so a rules change.
2. **A food entitlement** on a deed estate (a ration yield beside the resource)
   — a rules change on the deed, which #841 kept published.
3. **A larger Minor/Tribe food supply** — the book's per-tile unit is one by
   design ([DR-20261116-10](dr-20261116-10)), and the ×3 prototype was measured
   and rejected on evidence/issue-766.

No AI-side lever was left untried that does not amount to hiding the price.

## Artifacts

- `run_00_summary.json` and the per-turn trace for the run above are the same
  shape as [evidence/issue-841](issue-841)'s; the census rows are quoted in the
  tables above.
