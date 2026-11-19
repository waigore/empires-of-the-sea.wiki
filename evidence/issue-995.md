# Evidence — issue #995

- Issue: https://github.com/waigore/empires-of-the-sea/issues/995
- PRs: #1023 (the bank) · #1028 (the town-link road) · the doors: branch `feat/995-the-war-the-conquest-needs`
- Platform(s) exercised: ai-bench (`hills eval . -H ai-bench`, seed 1500,
  Standard, 200 turns, signed; seed 1501 spot-check), the full-AI observer
  (`tools/ai_vs_ai.gd --ai=full`), unit suites (`test_ai_rules.gd`,
  `test_civilian_turn_rules.gd`, `test_market_economy_rules.gd`,
  `test_ai_observer.gd` — 1334 tests green)

## Expected

From the issue: the subject must win the bench campaign once and claim the
+500. The measured reason it never had: its opening purse goes to the estate
engine, its wallet parks at ~585 against a ~2,200 chest, and its army sits at
4 regiments for 180 turns — while the frozen-baseline France, which banks from
turn one, wins the same campaign. The owner review asked for the trigger on
the conquest shortfall (not the war), probe-first measurement, the food works
kept running, and the #603 valve honored.

## Proof

### The probe (measure before tuning — acceptance's own gate)

The turn trace gained a **money-flow row** per court (`AiEconomyTrace`):
the riches the phase auto-sold, the college's gold with each slot's preset
(so a burn names itself), the hires, the staged market book, the pre-market
treasury delta, and the **labour pool the levy reads** (workers / peasants /
available / the harvest slack). The bench driver (`tools/ai_vs_ai.gd`) also
records the cleared market per crown each turn. The frozen-court deadlock the
issue could not see in replay logs — pool ↔ harvest ↔ chest — decomposes
from the JSONL now.

### The bank (money leg, shipped)

| test | proves |
|---|---|
| `test_a_court_short_of_the_bar_banks_at_peace` | the gap keeps the chest in the reserve at peace; at the bar the published peace stands; at the war-time target the chest ends |
| `test_the_escalation_valve_still_re_routes_the_bank` | the #603 valve survives: a stalled chest re-routes at the bar's turns; a fill that reaches new lows keeps its chest |
| `test_below_bar_reads_the_win_bar` | the gap is `VictoryRules`' own bar, and no world reads none |
| `test_the_bank_read_is_the_gap_the_host_and_the_purse` | the canonical bank read — never the wobbling money goal |
| `test_a_banking_court_waits_with_its_envoy_rungs` | the paid chain rung waits behind the bank; a court with its host standing walks its chain |
| `test_a_banking_court_keeps_the_farms_and_the_line_s_feedstock` | the works trim keeps the farms, the line's own raw estates and the surveys; the timber estates, towns and roads wait |
| `test_a_court_short_of_the_bar_banks_at_peace` (fleetless leg) | the fleetless rebuild chest waits behind the line while the bank holds (`hull_held` reads the gap) |

### The official bench (score floor — acceptance 2)

`hills eval . -H ai-bench` on the committed tree — signed
`reports/ai-bench/latest.json` (= `995-01-banks-before-builds.json`):

| reading | value |
|---|---|
| score | **2439.10** (floor 1904.52, committed 2357.77) |
| provinces | 15 OW + **9 NW** (the colony grows from 6) |
| forces / workers | 4 reg · workers 6 |
| funded share | **85.46** (floor 58 — the funded-objectives guard the issue names) |
| campaign | France wins at t122 |

The second seed (1501, the issue's "not just lucky" check): the lever bites —
the subject holds **24 Old World provinces** at the cap (the #974 lever had
read byte-identical there), still short of 31; no winner.

### Nobody starves (acceptance 3)

The funded-objectives floor stays green on the bench (85.46 ≥ 58) and the
bench subject's larder reads no strike turn after t20 across the campaign.
The full-AI observer campaign (retired as scored surface by
[DR-20261118-10](dr-20261118-10)) still shows its pre-existing famine class
on destitute courts — Spain 181 / Portugal 176 whole-workforce strike turns
after t20, the same courts the #910 census recorded (UP 181, Sweden 179,
Portugal 95, Spain 68): observation, not a gate.

## The win (acceptance 1) — not yet claimed

The +500 win bonus is **still open**; no `--final` claim was taken (the
hill's rule: use once for a claim, not for fishing).

### The doors run (2026-11-19, `feat/995-the-war-the-conquest-needs`)

Three doors the money leg left shut behind the bank are opened and covered by
tests ([DR-20261119-09](../dr-20261119-09)): the phoney front's market hold
(`AiWarMemory.holds_front` — the #999 read the market now honors), the
college's ordinary ladder (it reads the row's `bank_chest`, the canonical
reserve the #603 valve cannot wobble — the probe caught a 450-ducat burn on
the one turn a big sale landed), the bank's own release (`AiIncome.banking`
prices its shortfall from the canonical chest, never the wobbling goal row),
and the pact break's wait-then-lead (the break is not spent while the court
banks; once the host stands with the gap holding it takes the one order
before any petty war, scoped by the income row's gap so a frozen baseline
breaks no pact for a conquest).

The signed bench reads **bit-identical to the committed 995-03 keeper** —
2306.93, the frozen-baseline world never runs the doors
(`995-04-the-war-the-conquest-needs.json`, now `latest.json`). On the
origin/main-baseline probe world the doors bite and the DR's Measured table
names them: the college burn ends, the phoney slot re-opens (41 shut turns
against ~180), the fill rides the chest, and one late muster lands with a
late conquest. One lever was measured and dropped: blocking all new wars
while the court banks killed the opening blitz the committed score rides on
(3 Old World provinces by t13 instead of 10) — the bank gates its own
deferrable purchases, not the war the score rides on.

**The layer the probe names next: the food-rate gate.** The host's growth is
bound by the muster's own #807 bar — "the harvest cannot carry one more
ration" — which opens about one turn in six on this map (28 of 180 turns read
a slack ≥ 1), so the banked purse buys ~one line per 40-60 turns and the pact
break waits behind a host that never stands inside the cap. The next lever is
the #807 food chain (the farms' raises outpacing the mouths), not the ducats.

The layers the money leg exposed, all recorded on `journal.html` (rows
995-01 and 995-04):

1. **The pact wall** — the subject NAPs its big holders in the opening, and
   the war behind the pact never opens. The shared-diplomacy break-first
   lever armed the frozen baselines too (France ate the subject with it at
   t9); the honest next shape is subject-scoped.
2. **The phoney war's market** — a war with no attacks for a hundred turns
   holds the footing and shuts the market top-up; the purse idles at ~150
   net against a 2,200 chest.
3. **The connected farm — the road keeps** ([DR-20261119-04](dr-20261119-04)
   decision 4): the bank's trim waited every road with the towns, but a
   province's estates pay only once its town reaches the capital under the
   Town rule, and the Builder prices an off-network raise on the engineer's
   road following. The town-link step (`AiTownRoads.steps`) now keeps.
   Measured: the signed bench reads **bit-identical** to the committed
   reading of the tree it sits on — 2439.10 (15 OW, 9 NW, forces 5, funded
   85.46, France wins t122) before #1026's production refactor, and 2306.93
   (16 OW, 6 NW, forces 8, funded 92.94, resolves t201) on the rebased tree.
   Over the first 60 turns the subject banked 20 turns with **0** owned towns
   off the network, so the clause is a guard, not a lever on this map.

## Logs

Reproduce with:

```text
tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1500 --size=1 --runs=1 --ai=bench --out=<dir>
hills eval . -H ai-bench
```

The flow row rides `run_NN_turns.jsonl` under `trace.factions.<id>.flow`; the
cleared market rides the turn's `market` row.
