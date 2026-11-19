# Evidence — issue #995

- Issue: https://github.com/waigore/empires-of-the-sea/issues/995
- PRs: #1023 (the bank) · #1028 (the town-link road) · the doors: branch
  `feat/995-the-war-the-conquest-needs` · the border front: this PR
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

## The border front (2026-11-19, `feat/995-the-border-front`)

The lever the t201 probe named was measured
([DR-20261119-16](../dr-20261119-16)): **the overstretched court keeps the war
on a crown whose land touches its own, and settles the fronts it cannot reach.**
`AiBorderFronts.marches_on` is the adjacency the land planner stages a field army
on; on the `fronts` footing a white peace offered over that pair is answered by
the court's own stance instead of signed (`AiPhasePlanner.takes_peace`), and
`AiDiplomacyGates.buys_out` stands down on it on both legs — the footing and the
purse under the muster price. Every front it cannot reach is still settled and
still bought out, and the desire leg still offers the peace itself once a border
war is no longer worth waging, so no war outlives the published social contract.

| reading | base (`origin/main` @ `99b05f4b`, #1093 merged) | border front kept |
|---|---|---|
| score | 2628.60 | **4297.83** |
| Old World · New World | 22 · 0 | **31** · 0 |
| forces | 5 reg · 4 ships · 4 workers | 5 reg · 3 ships · 4 workers |
| funded share (floor 58) | 73.24 | **70.94** |
| campaign | resolves t200, no winner | **the subject WINS at t101** |

The campaign's own record: 3075.84 at 19 Old World was the keeper this lever
started from, the tree before #1093 read 3809.54 at 30, and #1093's conquest-gap
stamp alone reads 22 — scoped to `fronts` or not, bit-identical. The pair-level
border read is what takes **the last nine provinces and the last one**, and with
it the +500. The trade is the one the issue asked for: the
purse goes to the front instead of the estate engine, the host marches on the
land the bar counts, and the New World colony is given up for it.

### The claim (acceptance 1)

One `--final` claim, taken once the win was there:
`reports/ai-bench/995-07-final-claim.json` — mode `test`, seed 1500, Standard,
**4297.83 · 31 Old World · early_win true · resolves t101 · funded 70.94** —
identical to the validation run, which is the same seed today.

The signed validation bench the CI gate reads is
`reports/ai-bench/995-06-the-border-front-kept.json` (= `latest.json`).

The symmetric check — every court on the change, no frozen baselines
(`tools/ai_vs_ai.gd --ai=full`, seed 1500, 200 turns) — moves Spain from 1
province to 3 with the others unchanged, and no court's larder reaches a
workforce strike in the subject's row: the lever reads the same in a world where
every rival plays it.

## The win (acceptance 1) — claimed

The subject **wins the bench campaign at t101** and earns the +500: 31 Old World
provinces (the bar), 4297.83, funded 70.94 against the 58 floor. The acceptance's
single `--final` claim is the run above, identical to validation.

The layer the earlier reading named ("what stops the subject at 30") is closed:
nothing did — it was the border war being sold one province short, which is the
desire leg's own reading and stays published.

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

## The t201 probe on current main (2026-11-19)

The keeper reproduces exactly: `hills eval . -H ai-bench` on `main@e8c15cfa`
reads **3075.84** — the committed `latest.json` number, same parts (19 OW,
12 NW, 11 regiments, 0 ships, 8 workers, funded 74.82, no winner at t201). A
raw `tools/ai_vs_ai.gd --ai=bench` run of the same tree with the hill's frozen
`baseline_planners/` reads the same world turn for turn, so the numbers below
are that world, read from the turn trace.

### Where the +500 stops

| turns | Old World | the trace |
|---|---|---|
| t2–15 | 7 → 17 | the opening blitz: a war every turn, ten provinces stormed |
| t15–49 | 17 → 18 | one more |
| t49–75 | 18 → 19 | one more |
| t75–201 | 19 | nothing |

- **Every Great Power war ends the turn after it opens.** France is declared
  on at t11 and given peace at t12: the `fronts` footing (two or more Great
  Power wars) takes any white peace, so the subject fights France for **1** of
  200 turns. Same shape on every crown it declares on.
- **The big holders never become the front.** England's pact is never broken:
  the break reads refused on **198 of 200 turns** — 111 "the court is banking
  for its army", 85 "the court is at war on another front". France: 77 and 83.
  France (12 OW) and England (9 OW) hold 21 of the 47 Old World provinces the
  bar counts; the subject is at war with France 1 turn and England 0.
- **The wars it keeps are phantom.** Scotland **188** turns, Genoa **184**,
  Austria **180**, Sweden **98** — with no attack on any of them. They hold the
  `fronts` footing, which shuts the market top-up and the crew hires.
- **The host grows but never marches.** 4 regiments at t20 → 11 at t145 → 11 at
  t201. Its only late storms land twice (Róterdam t49, Aveiro t75).

### Three levers measured and dropped

1. **Keep the big holder's war open** (skip the `fronts` buy-out on the biggest
   Old World holder among the court's wars): **bit-identical** to the keeper.
   It only fires from t129, and by then the subject is at war with no big
   holder at all, so there is no war to keep.
2. **Price the press only on land the army can walk to** (the +30 victory
   press needs a land border, because a field army storms only a province its
   own frontier touches): the subject reads **17 OW, 9 NW, 9 regiments** and
   **France wins the campaign on t180**. The map is winnable — and the
   subject's phantom wars were what had been holding France off the bar.
   Reverted: the lever would have lost the score.
3. **Concentrate on the big holder** (the declaration, the pact break and the
   peace all reserved for the biggest Old World holder once the host stood;
   its own phantom fronts no longer counted as a second front): the subject
   reads **16 OW, 12 NW, 6 regiments, 4 workers** — worse than the keeper on
   every part. The petty wars are where its provinces actually came from, so
   taking them away took the conquest with them, and the big holder's war
   never produced a storm the army could reach. Reverted.

What the three measurements say together: the subject's conquest is a **border
war** — every province it ever took came from a crown whose land touched its
own at that moment. It opens well (10 provinces by t13) and then runs out of
frontier: the wars it keeps after t15 (Scotland, Genoa, Austria) share no
border, and the crowns that do border it (France, and Portugal) are settled the
turn they are declared on. The next lever is not "fight the big holder" and not
"walk only to the border" — both were tried. It is to **keep the war on a crown
that borders the court**, where the field army can storm something every turn,
and to let that war outlive the `fronts` footing. No run of it was measured
inside this session's budget.

## The win still standing (2026-11-20)

The claim shipped with #1095 (merged `e7ed76e9`). Three merges landed on top
of it — #1096 the college refactor, #1097 the test re-seating, #1098 and
#1099 the naval fixes — so the standing check re-ran the raw bench on
current main (`8d368256`, the hill's frozen baselines):

| reading | value |
|---|---|
| seed 1500 (the bench campaign) | **Spain wins a military victory at t170 — 31/31 Old World** |
| seed 1501 (spot check) | no winner (the hard world it has always been — the subject squeezed to 9 OW) |

The later merges slow the conquest (t101 → t170) but the border front holds
the win. The signed claim stays the one on `e7ed76e9`
(`995-06`/`995-07-final-claim.json`, 4297.83 · 31 OW · early_win true ·
funded 70.94).

### One lever package measured and dropped (post-#1095)

A three-lever package was built against the pre-#1095 base (before the
win was known to have landed): scope #1082's frontier stamp to the pressing
conquest (`need ≤ 5`), release the bank one storm from the bar
(`need ∈ [0,1]`, the income row stamping the need), and let minor wars not
hold a pact break (`pact_break_block` reads Great-Power fronts only). On the
post-#1095 base it reads **29 OW, no win** — the levers fight the border
front they were meant to complete: the scoped stamp un-keeps wars the
pair-level border read keeps, and the release opens breaks the settled world
does not need. Reverted; not retried. The journal carries the same record
(PR #1101).

## Logs

Reproduce with:

```text
tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1500 --size=1 --runs=1 --ai=bench --out=<dir>
hills eval . -H ai-bench
```

The flow row rides `run_NN_turns.jsonl` under `trace.factions.<id>.flow`; the
cleared market rides the turn's `market` row.
