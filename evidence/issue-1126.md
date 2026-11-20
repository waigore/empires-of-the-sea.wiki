# Evidence — issue #1126

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1126
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1146
- Platform(s) exercised: Linux, headless full-AI observer
  (`tools/ai_vs_ai.gd --turns=200 --seed=1500 --size=1 --ai=full`)

## Expected

A court that funds `navy.build` lays a hull through the yard. When the yard
refuses a funded build, the trace says why, so the ledger can stop funding a
hull it cannot lay.

## Before

Same command, no crown laid a hull.

```text
never  navy.launch   build   0   0/6  —   aim ranked 183, funded 0
Exercised 18 of 21 · never-exercised major 2: navy.home, navy.launch
```

The yard's refusal was an empty row (no reason), so the turn trace said
nothing. The ledger's `warship_open` read only the tech gate, while the yard
also gates on the treasury row, the material row and one free peasant.

A reading of the same run showed why the chest could never be spent either:

```text
t34 Sweden  treasury 5566  goal spend  reserve 5500  navy.build deferred treasury 63
t35 Sweden  treasury 5455  goal spend  reserve 5500  research spent 150 (3 slots at Low)
```

Three slots at 50 ducats each took 150 from a chest that had 66 spare. The
hull was one payment away and lost the purse to the college.

## Proof

Hull laid down, the turn the chest was in hand:

```text
t36 Sweden: Sweden lays down a Sloop for the fleet: 5500 ducats against a 5500 chest.
```

Coverage, same command, same seed:

```text
ok     navy.launch   build   1   1/6  t36..t36   aim ranked 160, funded 1
Exercised 19 of 21 · never-exercised major 1: navy.home
```

`navy.build` readings across the campaign: 160 ranked, 1 funded, 140 deferred
(mostly on the 5,500 treasury row the court is still banking) and 19 blocked.
The funded one launched. The harness run resolved early (France, military
victory on turn 57), so the coverage gate stood down at the cap.

The gate is named when it refuses. A court with the chest and no hand reads:

```text
navy.build  blocked  no free hand for the slip
Sweden funds a hull but the yard refuses: Insufficient workers.
```

## Notes

- `AiNavy.laying` is one read: the hull the yard would lay today, or the gate's
  own words. The ledger, the cargo pass and the trace share it.
- A court with no free hand blocks the build; the hand is a gate, not a claim
  out of the shared labour pool, so the production run ranked under the yard
  keeps its labour.
- The slip keeps that hand while the chest is in hand, and the college prices
  its preset for the whole slot row then, so it cannot spend the last payment
  the slip needs.
- Unit tests: `test_the_yard_gate_names_the_hull_it_would_lay_or_the_refusal`,
  `test_a_funded_hull_the_yard_refuses_names_the_gate`,
  `test_a_slip_with_no_free_hand_funds_no_hull`,
  `test_the_slip_keeps_a_hand_while_the_chest_banks`,
  `test_the_trace_names_the_gate_that_refused_a_funded_hull`,
  `test_the_ladder_prices_the_whole_slot_row`.
- ai-bench (seed 1500, Standard, 200 turns): 3095.01, funded_pct 72.25 (floor
  58), gate ≥ baseline 1904.52. The previous head measured 4297.83; the delta
  is the college giving the hull chest the right of way.

## Not in this fix

`navy.home` (sail home, trade garrison) is still the thin rule. It is a
separate report, not part of this issue's acceptance.