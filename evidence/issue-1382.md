# Evidence — issue #1382

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1382
- PRs: [#1386](https://github.com/waigore/empires-of-the-sea/pull/1386) merged
  (the landing bet + the mine's cash, `81277a97`); PR #1413 opened for the same
  issue was closed as superseded before it could add a second riches mechanism.
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2,
  Linux), full-AI observer (`tools/ai_vs_ai.gd`).

## Expected

A rival court lands on and prospects mineral-bearing New World ground; at least
one court clears a riches income by turn 100; no unprospected mineral is ever
named, priced or planned on (fog rule holds); production deficits still lead
when the workshop is short.

## Proof

### Baseline — the defect the issue measured

Harness: `godot --headless --path . --script res://tools/ai_vs_ai.gd --
--turns=200 --seed=1500 --size=1 --ai=full --quiet`, 200 resolved turns.
The defect's own reading, from the run's turn trace:

- six colonist landings across six Great Powers (Spain t4, the rest t6–t7) and
  **zero turns with any riches income** on every court — the `flow.riches`
  money-flow row the issue's driver (#995's probe) carries reads 0 for all 200
  turns, because no landing was ever weighed toward prospectable ground.
- Repeated on seed 1501 (200 turns, six landings): also **zero riches turns**.

### The shipped read, and its gates

The code that closes the landing half merged as #1386 (`81277a97`):

```text
scripts/ai/ai_colonisation_planner.gd
  RICHES_GROUND = 1          # the bet, identical for every prospectable tile
  _voyage:      riches = RICHES_GROUND while wants_income and Explorer
  _ground_weight: appetite-commodity weight first, else the bet on
                  MineralSurvey.PROSPECTABLE_TERRAIN — never the deposit
scripts/ai/ai_builder_work.gd
  RICHES_CASH = 4            # mine score += base_price × gain × 4 / 100
```

The pinned gates, from `tests/test_ai_rules.gd` (both merged on main):

- `test_an_earn_crowns_explorer_lands_on_ground_worth_surveying`: a hill hiding
  gold and a peak hiding gems, both unsurveyed — a `spend` court keeps the
  compass order (0,1); an `earn` court's Explorer lands on prospectable ground
  (1,1) with **no mineral named**; a raw the workshop wants (sugar cane) still
  leads the bet (3,1).
- `test_a_mine_leads_a_crop_nobody_is_short_of`: the cash premium leads a crop
  nobody is short of, and a raw the workshop is short of still leads the mine.
- `test_a_colonist_lands_on_the_ground_its_workshop_feeds` (DR-20261119-05's
  pin) still passes: `ground_appetite` names no mineral
  (`assert_false(minerals.has("iron"))`).

The fog rule holds by construction: the bet is built from
`MineralSurvey.PROSPECTABLE_TERRAIN`, a published constant identical for every
prospectable tile, so no plan can distinguish a deposit; the mine's cash
premium reads only an estate row the survey already created.

### Wiki follow-up (the issue's listed task)

The merged PR cited a decision record but the record that carried the number
was a different decision ([DR-20261123-09](dr-20261123-09), the walk home).
The landed behaviour's own record is now pushed:

- [DR-20261123-15](dr-20261123-15) — A court on earn sails for the ground that
  pays (this read, its gates, and the alternatives rejected).
- [ai-architecture](ai-architecture) § Colonisation voyages (the `earn` bet
  beside the workshop's appetite), § Builder estate valuation (a mine pays
  cash).

## Notes

- Measured income stays ~172 ducats a turn on the scored bench: the bench seed's
  subject never reaches the `earn`-landing path in 200 turns, which the merged
  PR's own bench note states plainly — the behaviour is proven by the rules
  tests, not by a bench score move. The acceptance checkboxes (a riches income
  by turn 100 on both seeds, no starvation regression on the bench) remain for
  the review pass: the landing bet is live, the arrival of a worked riches
  estate depends on the survey's find and the colony's own port/road network
  (`EconomyOverseas`), which further runs will surface.
- The deed path to foreign riches is the sibling #1383, shipped as
  [DR-20261123-11](dr-20261123-11).
