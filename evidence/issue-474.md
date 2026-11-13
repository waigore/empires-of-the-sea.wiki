# Evidence — issue #474

- Issue: https://github.com/waigore/empires-of-the-sea/issues/474
- PRs: https://github.com/waigore/empires-of-the-sea/pull/486 (open — three
  mechanisms fixed, tests + signed ai-bench report)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2, headless. Rival AI only —
  no platform branch touched.

## Expected

(copied from the issue)

- A court at war, under its regiment target and holding the cheapest line's
  price raises a regiment within 10 turns; `reinforce` traces are non-zero in
  turns 41-160 for Spain and England.
- A court keeps the material row of the pattern it can actually pay for in its
  stockpile.
- When a court's seat moves, the Home Army is recalled to the new capital and
  can muster again.
- Spain/England land assaults resume after the opening war.

## What changed

1. **Provisioning.** `AiArmyReinforce.muster_reserve` now holds the input row of
   the line the court is **saving for** (strongest pattern its purse could pay
   today, else the cheapest its techs and fields open — `saving_type`), not just
   of a pattern that is already payable. Before, a court one levy short held no
   fabric at all, so the market sold it and the muster starved with a full purse.
2. **War chest.** The muster floor is now a hard reserve for worker training
   (`AiEconomyPlanner.recruitment_orders(…, floor)`) and prices every civilian
   crew against the purse left after it (`MapPlayCivilianAi.plan_all(…, floor)`),
   on top of the study and the auction that already read it.
3. **Seat.** A capital reassignment recalls the court's Home Army to the new
   seat, and reforms an empty standard when it died with the old one
   (`ArmyTraining.settle_seat`, called from `MapPlayLandTurn.apply_capital_loss`).
   Before, `MapPlayArmyAi._reinforce`'s `home.province != capital` guard blocked
   every subsequent muster.

## Proof

### Tests (tier-1 impacted suites)

```text
gd-tools test --coverage --timeout 900 --parallel 4 <13 impacted suites>
1207 tests, 0 failures
gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
Patch coverage gate: PASS (85% vs 80% required)
```

New cases: the saving-pattern reservation (thin purse keeps the levy's fabric),
the seat recall and reform, a map-pass muster at a moved seat, and the
worker-training veto.

### ai-bench (signed report)

```text
reports/ai-bench/latest.json   score 3843.2   provinces 31   forces 5
reports/ai-bench/baseline.json score 3135.0   provinces 30   forces 3
hills verify OK
```

A fourth experiment is committed as a report, not as code: keeping the war chest
only once the purse holds the line's own price
(`reports/ai-bench/004-muster-floor-reach.json`) scores **1771.4** / 16 provinces
— it unfreezes research but loses the crown 1,362 points, so the reserve stays as
shipped.

### 200-turn full-AI run (seed 1500, Standard, `tools/ai_vs_ai.gd --ai=full`)

Turns 41-160, the window the issue names:

| Crown | regiments t41 / t160 / t200 | `reinforce` (41-160) | `attack` (41-160) | purse range |
|-------|-----------------------------|----------------------|-------------------|-------------|
| Spain | 1 / 1 / 1 | 0 | 0 | 74 - 3,200 |
| England | 4 / 3 / 3 | 0 | 1 | 59 - 3,200 |
| France | 1 / 1 / 1 | 1 | 1 | 416 - 3,200 |
| United Provinces | 6 / 6 / 6 | 0 | 0 | 421 - 3,200 |
| Portugal | 6 / 6 / 6 | 0 | 0 | 48 - 3,200 |
| Sweden | 0 / 0 / 0 | 0 | 0 | 256 - 3,200 |

Final Old World provinces: England 13, Spain 13, United Provinces 10, France 10,
Portugal 9, Sweden 0. No winner at the 200-turn cap.

## Status of the acceptance items

| Acceptance | State |
|------------|-------|
| Keeps the material row of the pattern it can pay for | **met** (unit tests, `saving_type`) |
| A moved seat recalls the Home Army and it musters again | **met** (unit tests + map test) |
| `reinforce` non-zero in turns 41-160 for Spain/England | **not met** — 0 / 0 (France 1) |
| Land assaults resume in turns 41-160 | **not met** — 0 (Spain) / 1 (England) |

## Remaining blocker (measured, not inferred)

The muster gate itself is no longer the blocker: the probe run prints
`reasons: ["nothing payable"]` while every court holds 300-1,000 ducats, and no
court ever reaches a levy's 2,000. The purses hover at the AI's own cash floor
because their income is consumed by food imports each turn (a 4-worker, 0-tech
court buys the grain its regiments eat), so the war chest never fills. That is a
different defect from the three this issue names — the muster gate, the
provisioning row and the seat recall are all working. Next issue: rival food
purchases vs. the muster horizon.
