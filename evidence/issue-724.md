# Evidence — issue #724

- Issue: https://github.com/waigore/empires-of-the-sea/issues/724
- PRs: https://github.com/waigore/empires-of-the-sea/pull/754 (**merged** 2026-11-15, squash) —
  tasks 1–2; https://github.com/waigore/empires-of-the-sea/pull/762 (**merged** 2026-11-15, squash) —
  task 2 receded after measurement; https://github.com/waigore/empires-of-the-sea/pull/803 (**merged** 2026-11-16, squash) —
  task 3 (the ledger aim)
- Platform(s) exercised: headless rules suites (desktop logic); 200-turn
  full-AI (`--ai=full`, seed 1500/Standard); ai-bench 200-turn headless
- Status: **in progress** — task 1 (the openable-chain staff target) merged
  and verified; task 2 (the gate-free land-envoy reading) **receded on the
  merged #762** after the campaign measurement below; task 3 (the ledger aim)
  **shipped in PR #803** — the aim and its escalation, with the deed's saving
  chest withheld pending the design call.

## Measured: the gate-free nudge closed the conquest path

200-turn full-AI, seed 1500 / Standard, `tools/ai_vs_ai.gd --ai=full`:

| tree | outcome |
|---|---|
| pre-#754 (`9abfd83`) | **England wins a military victory on turn 67** (31 Old World provinces) |
| #754 merged (`d67eeb1`) | no resolution by t200: England stuck at 12 provinces from t40, then 7 provinces / **0 regiments** / 14 ducats frozen for the last 140 turns |
| #762 (task 1 kept, nudge receded) | **England wins a military victory on turn 67** — the coverage table matches the pre-#754 run row for row |

The mechanism: with the Merchant-tech and purse gates lifted, every planning
court opened a **credit envoy chain** with every charted Minor it could price a
deed in (no tech, no deed the court could ever sign — the deed book stays
empty), and the warmed relation crossed `diplomacy.war_relation_ceiling`, so
every Minor conquest read `relations too warm`. Minor conquests are the road
the campaign's 31-province resolution rides.

## Proof (task 1, kept)

### Tests

Impacted suites pass (777 across the AI + campaign suites on #762; 1541/1541
on the #754 merge). Task 1's cases:

- `test_an_openable_chain_trains_one_merchant` — no embassy yet, priced deed
  from a charted Minor → the staff target names one Merchant and the court
  trains it.
- `test_the_openable_chain_needs_peace_charting_and_an_unsigned_deed` — the
  chain read opens at any purse and closes on an embassy, a war, or a signed
  deed.

### ai-bench

`reports/ai-bench/latest.json` re-bound on #762: **1,814.09** against the
1,813.77 floor, `funded_pct` 58.01 (floor 58.0) — the receded nudge and the
kept staff target leave the bench subject's path unchanged.

## Notes

- Task 2 returns to the issue for a redesign that respects the war-ceiling
  interaction: the envoy chain may open early only while the buyer it serves
  exists (the Merchant tech) — a chain opened on credit warms the court past
  the conquest bar for nothing. Task 3 (the deed as a ledger aim escalated
  through #603's policy) and the issue's own 200-turn gate (deeds > 0 by t50,
  FRR fills, destitute reading) remain open.
- The issue stays `todo`.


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

## Proof of record — the #754 merge (tasks 1–2, superseded in part)

### Tests

`gd-tools test` impacted suites (14): **1541/1541 pass**; patch coverage 89%
(gate 80%). arch-lint, docs-lint clean. Task 1's cases (kept through #762):

- `test_an_openable_chain_trains_one_merchant` — no embassy yet, priced deed
  from a charted Minor → the staff target names one Merchant and the court
  trains it (the loop's staff side no longer waits on the embassy).
- `test_the_openable_chain_needs_peace_charting_and_an_unsigned_deed` — the
  chain read opens at any purse (treasury 0 still openable), and closes on an
  embassy, a war with the seller, or an already-signed deed.

Task 2's cases (`test_a_priced_deed_opens_the_envoy_chain_tech_or_not`, both
mirrored suites) were **reverted on #762** to the tech-gated delta
(`test_a_deed_on_offer_makes_the_consulate_worth_more`) — see the measured
section above. The `priced_offer` helper survives (the openable-chain read
uses it); the unit pair pinning it stays:

- `priced_offer`/`cheapest_offer` pair — the published price (750 for the
  grain deed) is readable at an empty purse, while `cheapest_offer` still
  returns 0 there: this turn's floor still bars the signature itself.

### ai-bench (200 turns, seed 1500, Standard, ai=bench)

Signed run `reports/ai-bench/724-deed-chain.json` (hills 0.12.1):

```text
PASSED  score=1813.77  provinces=16  forces=8  funded_pct=58.0052
```

The opened chains spend stage costs earlier, so the bench floor moved with the
surface: score 1814.09 → 1813.77 — **income per turn only** (87.09 → 86.77);
provinces (16), forces (8) and the funded share (58.005, floor 58.0) are
unchanged. Re-measured on the PR branch per the #743 re-bind precedent; the
guards floor is untouched. #762 re-binds again at **1,814.09**.

## Notes

- The measured gate (deeds > 0 by t50, first-right fills, destitute-reading
  improvement vs evidence/issue-676) is **not yet claimable**: a court saving
  for a deed needs the ledger aim with #603's escalation/re-route before the
  purse can actually reach the 750-ducat deed from the ~t10 floor. This page
  records the loop-opening half only.
- No wiki follow-up listed on the issue (the path stays as published); the
  wiki's published rules are untouched.

## Round 3 — the chain is gated three times before it pays, and the third gate costs the campaign (2026-11-16)

- Tree: `origin/main` `cf860d58` (Standard, seed 1500, 200 turns, `tools/ai_vs_ai.gd --ai=full`)
- Platform(s) exercised: headless desktop (macOS arm64, Godot 4.7.2)
- PRs: none — every variant below loses the base tree's campaign resolution

Baseline on this tree: France wins a military victory on **turn 199** (31 Old
World provinces). Measured through the observer row: **0 deeds, 0 Merchants, and
no court ever studies `merchant_companies`** (six courts, t1–t199).

### The three gates, measured one at a time

| # | gate | how it reads | variant that opens it |
|---|---|---|---|
| 1 | the study | the deed path needs a Merchant; the Merchant needs `merchant_companies` (Era 1, no prereqs), and no AI ever studies it | `AiMerchantWork.door` — the door pattern the navy and Tribe chain already use |
| 2 | the hire | `AiCivilianPlanner._preferred_type` ranks the Merchant **last**: builders, engineers, spies, explorers, spy, then Merchant, so a court under its explorer target never reaches the merchant target task 1 sets | Merchant hired ahead of a second surveyor |
| 3 | the purse | the deed is 750 (15 × base) and every purse is 60–600 from t10 | nothing yet; #603's deed aim is unwritten |

### What each variant measured

| variant | merchants | deeds | result | final Old World provinces |
|---|---|---|---|---|
| base | 0 | 0 | **France, military victory t199** | France 31, Spain 13, Sweden 7, England 6 |
| door (1) only | 0 | 0 | no winner | Portugal 15, Spain 13, England 12, France 10, Sweden 7 |
| door + nudge gated on the Merchant's price | 0 | 0 | no winner | as above |
| door + nudge gate + Merchant hired first (1+2) | UP t3, Sweden t4, Portugal t6 | **Portugal 4** | no winner | England 12, Spain 12, France 10, Portugal 9, Sweden 7, UP 7 |
| door + nudge **disabled** (control) | 0 | 0 | no winner | Spain 13, England 12, France 10, Portugal 8, Sweden 7, UP 7 |

The one run that signs deeds is worth the note: **Portugal ends with 5,178
ducats** (4 deeds) against 62–167 for every other court — the deed lever does
pay, and it is the only income lever measured on this board that does not touch
a published price.

### Why it cannot land

Opening the chain (all three variants) **loses the t199 resolution in every
case**, and the control run — study door on, envoy nudge off — loses it too, so
the loss is not the warm-relations bar #762 recorded: the campaign's 31-province
resolution rides on the courts' tech order, and moving one Era-1 study to t2 is
enough to break it. The bench weights Old World provinces ×100, so a variant
that loses the resolution cannot be scored as an improvement whatever it earns.

The deed path and the conquest victory therefore stand in direct conflict
through the same minors: the embassy that prices a deed is the relation warmth
that bars the war that takes the province. That is a design question (which
victory path carries the campaign, or a warmth exemption for an embassy), not a
wiring bug — no planner ordering clears it.

## Pass 2026-11-16 — task 3: the deed is a ledger aim (PR #803, **merged**)

`AiMerchantWork.openable_deed` prices the cheapest Minor or Tribe deed the court
could sign — charted, at peace, no boycott, with or without the embassy — and
`chain_openable` now reads the same row (one pass instead of a per-seller
rescan). `AiObjectivesPlan` emits `market.deed` at `W_DEED` (40) with the
published 15 × base price as its treasury cost, ranked below every other
treasury claim, so the aim names the intent without taking the purse the
muster, the yard or a study is saving for. The deferred-aim escalation (#603)
tracks it like any other aim: past `ledger.blocked_turns` the row reads
`the deed is out of reach N turns` instead of saving in silence.

### Measured — the aim is a reading, the campaign is untouched

Seed 1500 / Standard / 200 turns, `tools/ai_vs_ai.gd --ai=full`, base
(`origin/main` `37981026`) vs this tree:

| reading | base | this tree |
|---|---|---|
| campaign | in progress, no winner | in progress, no winner |
| `reinforce` rows | 15, t2..t155 | 15, t2..t155 |
| `army.muster` | ranked 781, funded 0 | ranked 781, funded 0 |
| per-turn metrics, `market.deed` rows removed | — | **row-for-row identical, 0 of 200 turns differ** |

The aim on this tree: **6/6 courts** carry it — 31 `funded`, 149 `deferred`,
454 `blocked (the deed is out of reach 40 turns)`, first named at t48. Deeds
signed: still 0 (the gate's `deeds > 0 by t50` waits on the design call below).

ai-bench: score **1875.06** (identical to `origin/main`), `funded_pct` 88.32
against the 58.0 floor — the 0.6 pp drop is the new aim's rows in the
denominator, not a funding loss.

### What is deliberately not in the aim

The deed's *saving* chest. A reserve for the deed would take the purse the
muster is saving for, and the round-3 measurement above shows opening the deed
path costs the campaign's resolution (the embassy that prices a deed is the
warmth that bars the Minor conquests). So the aim is a reading and the
escalation names its stall; the chest waits on the design call.

## Pass 2026-11-16 (second) — task 2 redesigned: the chain opens on the buyer, not the purse

- PR: https://github.com/waigore/empires-of-the-sea/pull/812 (**merged** 2026-11-16,
  squash, all required checks green)
- Tree: branch off `origin/main` `94589547` (Standard, seed 1500, 200 turns,
  `tools/ai_vs_ai.gd --ai=full`)
- Platform(s) exercised: headless desktop (Linux x86_64, Godot 4.7.2) +
  ai-bench 200-turn headless (`--ai=bench`)
- Change: `AiDiplomacyTreaties._land_envoy_bonus` keeps the Merchant-tech bar —
  the buyer the chain serves, which #762 measured as the bar that must stay —
  and stops reading this turn's purse. A charted Minor or Tribe deed now opens
  the envoy chain whenever the Consulate itself is payable
  (`DiplomacyCatalog.CONSULATE_COST` 500 < the 750-ducat grain deed), so the
  chain can be walked while the deed is merely openable. The rules are not
  touched: the published price, the embassy requirement, first-right priority
  and the war ceiling all stand.

### Tests

`gd-tools test tests/test_ai_rules.gd`: **647/647 pass**. The new case
`test_the_envoy_chain_prices_the_buyer_not_the_purse` pins both halves: a
priced deed lifts the Consulate at a purse that covers the stage alone, and a
court without Merchant Companies gets no nudge at any purse (the #762 bar).
Patch coverage **1/1 (100%)** against the 80% gate; arch-lint and docs-lint
clean.

### The campaign is untouched, measured

Seed 1500 / Standard / 200 turns / `--ai=full`, `origin/main` `94589547` vs this
tree: **row-for-row identical — 0 of 200 turns differ** in the per-turn
`run_NN_turns.jsonl` record, and the coverage checklist matches line for line.
That is the expected result and the point of keeping the tech bar: on this board
no court studies `merchant_companies` (round 3 above), so no court can open the
chain the change enables, and the #762 regression — chains opened on credit
warming the minors past the war ceiling — cannot come back.

### The issue's gate is still open, and why

The same run measured on today's `main`:

| reading | value |
|---|---|
| campaign | in progress, no winner; Portugal eliminated (~t120) |
| province changes t50→t200 | 13 (England +9, France +2, Spain +2, Portugal −9) |
| deeds signed by t50 | **0** |
| purses at t50 | 64–717; at t199 93–6,095 |
| `army.muster` | 16 rows, 3/6 crowns, ranked 726, **funded 0** |
| never exercised | `navy.sortie`, `navy.launch` |

So `deeds > 0 by t50` and the first-right fill are still not claimable: the
study door that would give a court a Merchant is the link round 3 measured as
costing the campaign's resolution, and that is the owner's design call. The
destitute reading (`reinforce` in t41–160, pinned purses) is #807's bundle, and
the motion half is #808 — whose filed reading (0 province changes after t50) no
longer reproduces exactly on today's main (13), though the campaign still
resolves for nobody.

### ai-bench

Signed run `reports/ai-bench/724-envoy-buyer.json` (hills 0.12.1):

```text
score=1875.06  provinces=17  forces=8  funded_pct=87.56
```

Score, provinces, forces, income per turn and workforce are identical to
`main`'s committed report; `funded_pct` moves 88.32 → 87.56 — 29.6 pp above the
58.0 floor, and the only metric that moved.
