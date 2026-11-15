# Evidence — issue #766

- Issue: https://github.com/waigore/empires-of-the-sea/issues/766
- PRs: [#785](https://github.com/waigore/empires-of-the-sea/pull/785) (the larder reading), [#794](https://github.com/waigore/empires-of-the-sea/pull/794) (the book's food on the trace); no lever merged yet
- Platform(s) exercised: headless desktop (macOS arm64, Godot 4.7.2)

## Expected

From the issue: the world's Minor/Tribe food supply must feed the courts'
rations, so that on seed 1500 / Standard / 200 turns

- court stores no longer collapse to strike levels (no whole-workforce strike
  after t20) and purses unpin from ~100;
- `reinforce` rows in turns 41–160 are non-zero for at least three courts;
- the Minor/Tribe book's food supply meets measured court demand (Deal Book
  trace);
- no rules outside the food/larder surface change; muster legality identical.

## Method

Five measured runs on this tree (`origin/main` at `f2c31ffa`), plus one
throwaway probe:

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
```

| run | lever prototyped | published rows touched |
|---|---|---|
| base | — (unmodified tree) | — |
| larder | option 3: opening grain sized on every starting mouth (20 × 21 = 420, was 120) | starting stockpile |
| larder + navy 1 | the same plus `ShipEconomy.FOOD_UPKEEP_PER_SHIP` 2 → 1 | starting stockpile + naval ration |
| tax | option 4: +1 ducat per owned province a turn (rival path only) | revenue |
| food ×2 | a Great Power's grain/meat estates yield 2 per level (Minor/Tribe book untouched) | crown land yield |

A throwaway `tools/probe766.gd` (not committed) replayed the campaign and dumped
per crown per turn: treasury, stock, worker tiers, regiments, hulls, extraction,
market imports and `AiArmyReinforce.fed_slack`. Its 40-turn reading is the
demand/supply arithmetic below.

## The world arithmetic (probe, turns 20 / 40)

Own food output is `grain + meat` from the crown's connected estates; mouths are
army food upkeep + hulls × 2 + worker rations.

| Crown | own food (t20) | mouths (t20) | balance | own food (t40) | mouths (t40) | balance |
|---|---|---|---|---|---|---|
| Spain | 16 | 25 | −9 | 16 | 25 | −9 |
| England | 16 | 14 | +2 | 26 | 11 | **+15** |
| France | 11 | 24 | −13 | 11 | 24 | −13 |
| Portugal | 18 | 20 | −2 | 5 | 15 | −10 |
| United Provinces | 5 | 19 | −14 | 0 | 10 | −10 |
| Sweden | 16 | 21 | −5 | 16 | 21 | −5 |
| **world** | **82** | **123** | **−41** | **74** | **106** | **−32** |

Against that gap the Minor/Tribe book carries **26** food units a turn
(`market.minor_offers` in the observer stream). Grain is a true scarcity signal,
not a capped one: the base run's price runs 40 → 137 → 20 → 97 → 118 against a
base of 50 and a 10× ceiling of 500, so the ceiling never binds.

## Proof

### Runs

| run | result | `reinforce` t41–160 (six courts) | purses t100 → t160 | grain t22 / t160 |
|---|---|---|---|---|
| base | France, military victory, t199 | 0 | England 1470 → 1275; Spain 182 → 152; France 104 → 158; Sweden 2714 → 4646; Portugal 24 → 24; UP 96 → 96 | 137 / 97 |
| larder | no winner | 0 | Spain 337 → 381; England 274 → 318; France 199 → 189; Portugal 3645 → 554; Sweden 316 → 171 | 31 / 188 |
| larder + navy 1 | no winner | 0 | France 397 → 296; Spain 368 → 271; England 311 → 242; Portugal 3644 → 501 | 31 / 191 |
| tax (+1/province) | no winner | 0 | England 3180 → 5681; France 121 → 256; Spain 245 → 233; Sweden 3052 → 157 | 150 / 202 |
| food ×2 (GP land) | no winner | 0 | England 5558; Portugal stock 1,979; France 308 → 130 | 152 / 167 → 500 at t200 |

Not one of the five lands a `reinforce` row in the window, and every lever that
feeds the courts loses the base tree's resolution.

### Why more food does not muster a regiment

The food levers do what they say: in the food ×2 run every court holds food
(stock 31–2,115) and England banks 5,558 ducats. The muster still does not fire,
and the trace names why at t105:

```text
England  treasury 5558  regiments 7  phase peace  goal spend  reserve 5500
  navy.build   u90 treasury 0/5500 blocked (the yard is out of reach 40 turns)
  muster.line  u85 treasury 2400/2400, regiment 0/1, labour 1/1,
                   castIron 0/2, fabric 1/1 deferred
```

The court holds its **muster chest in full** (`2400/2400`) and the cloth, and is
two **cast iron** short. The market may only spend `treasury − floor`, and the
floor is the **5,500 hull chest** (`reserve 5500`), so the court has 58 ducats of
spendable purse against a 320-ducur material row. It cannot buy the row, cannot
muster, and cannot fill the chest that outranks it either.

That is a claim-ordering failure, not a famine: the muster's material row is
priced by the ledger (#763) but never funded, because the yard's unreachable
chest is the floor the market reads.

### The chest exemption, tried

The one AI-surface patch the trace pointed at was prototyped too: a provisioning
claim (the muster's pattern, a hull's) may buy its material row out of the whole
purse above the published `market.min_treasury`, instead of the surplus above the
reserve (`AiMarketPlanner.plan`'s new `chest_rows`). Measured on the base
economy, 200 turns:

| reading | base | chest-row exemption |
|---|---|---|
| result | France, military victory t199 | no winner in 200 turns |
| `reinforce` t41–160 | 0 | 0 |
| England t105 | treasury 1470, stock 937 | treasury 1150, stock 1024, works funded (14 cast iron + 14 lumber) |
| England t165 | treasury 1275, stock 999 | treasury 3681, stock 2551 |

The exemption fires — England buys the row and its works fund — but the muster
then blocks on the next claim in line:

```text
muster.line u85 treasury 0/2400, regiment 0/1, labour 0/1, fabric 0/1
                blocked (muster out of reach 40 turns)
```

`labour 0/1`: it trained its peasants into workers, so it has no hand spare for
the regiment, and the 5,500 hull chest still owns the purse. Three different
claims hold the same muster shut on the same turn (purse floor, labour, and the
chest that outranks it). The patch is reverted — it moves the debt to the next
claim and loses the campaign resolution, the same signature the earlier reserve
orderings showed.

### The number that decides revenue levers

A court's net purse movement between t100 and t160, per turn: larder run Spain
+0.7, England +0.7, France −0.2, Sweden −2.4, Portugal −51.5. The tax lever
raises gross income by 10–27 a turn and still only moves France from +0.9 to
+2.3 — the extra ducats go straight into rations at 150–200 a unit. The cheapest
muster line is 2,400, so revenue alone needs ~+12 a turn sustained for the whole
campaign to land a row in t41–160.

## Pass 2026-11-16 — the larder in the trace, and the seat-guard slot

### Shipped: the reading the decision needs

`MapPlayObserver.row` now stamps `larder` — `LarderRead.forecast`'s dry-run of
the next Consumption phase: store, every mouth in the phase's own order (army,
navy, pool, wards), the shortfall and the strikers —
[PR #785](https://github.com/waigore/empires-of-the-sea/pull/785). Seed 1501 /
Standard / 12 resolved turns, `--ai=full`:

| crown | store | wanted | army | navy | pool | strikers |
|---|---|---|---|---|---|---|
| Spain | 1 | 23 | 9 | 6 | 8 | 8 |
| United Provinces | 0 | 19 | 8 | 2 | 9 | 9 |
| France | 2 | 25 | 11 | 6 | 8 | 8 |
| Sweden | 2 | 27 | 10 | 8 | 9 | 9 |
| England | 2 | 29 | 9 | 10 | 10 | 10 |
| Portugal | 6 | 27 | 9 | 8 | 10 | 10 |

Every crown's whole workforce strikes from the opening on, with a 0–6 unit
store against 19–29 units of demand — the signature this issue measures, now
readable per turn per crown instead of through a throwaway probe.

### Measured and rejected: `defend.seat` takes the muster's one slot

`defend.seat` (90 at war) and `muster.line` (85) both claimed the court's single
per-turn `regiment` slot, so the guard took it every turn and the muster read
`regiment 0/1 ... deferred` **with its war chest in full** (`treasury
2400/2400` at t2, Spain and United Provinces). The deferred-aim escalation
counted that phantom stall. The one-line correction (the guard claims nothing
while a line is due — the muster's regiment *is* the Home Army) was prototyped
and measured on `origin/main` `f16ccddc`, seed 1501 / Standard / 200 turns:

| reading | base tree | seat-guard correction |
|---|---|---|
| `reinforce` t41–160 | 0 (all six) | 0 (all six) |
| land assaults t41–160 | Sweden 7, UP 1 | Spain 12, UP 2 |
| provinces t40 → t200 | UP 12→18, Sweden 9→17, rest frozen | Spain 12→20, UP 12→26, England 9→0 |
| longest unchanged deferral | Spain 74, Sweden 74 turns | Spain 113, UP 109 turns |
| ai-bench score (seed 1500) | 1914.09 (workers 9, income 87.09) | **1865.43** (workers 5, income 48.33) |

So the phantom claim was *also* the pressure that re-routed the muster chest: the
escalation's stall test reads "the shortfall has not reached a new low", and a
purse that wobbles under a 2,400 chest keeps resetting it. Removing the guard's
claim alone leaves the court saving for a chest it cannot reach, hiring no
workers and earning half as much. The slot correction and the chest escalation
have to land together — reverted, no PR.

### Measured and rejected: the ration bid is an artefact, curing it feeds nobody

`AiMarketPlanner._food_deficits` took the **first** tradeable food row and bid the
whole shortfall on it, so every starving crown in the world bid every ration onto
grain and none onto meat. The price the AI paid was its own bid monoculture as
much as a scarcity signal: on the control run grain ran 50 → **130** by t19 and
97–186 late, while meat cleared at **13** (its floor, base 45).

Prototyped the obvious correction — the deficit buys the **cheaper** of the two
rows for the units any mouth can eat, while the grain and meat a trained tier
must have are bid first whatever they cost. Seed 1500 / Standard / 200 turns:

| reading | base | cheaper-ration bid |
|---|---|---|
| grain / meat, t20 → t199 | 130 / 13 → 118 / 13 | **15 / 15 → 15 / 15** (ratchet gone) |
| England purse t160 | 1,275 | **5,906** |
| Sweden purse t120 / t160 | 2,714 / 4,646 | **5,534 / 5,462** |
| store vs wanted, t20 (Spain) | 1 / 25, 10 strike | **7 / 25, 10 strike** (7 holds) |
| `reinforce` t41–160 | 0 (all six) | 0 (all six) |
| campaign | France, military victory t199 | **no winner at 200** |
| ai-bench | 1914.09 (income 87.09, funded 88.83) | **1867.33** (income 40.33, funded 87.81) |

Every gate moved the wrong way except the price: the crown stops overpaying, and
still cannot eat, because the units it buys are capped by **holds** (1–7) and by
the book, not by the money. Reverted — no PR; the ratchet is a real AI artefact,
but it is not the famine.

### Measured and rejected: more cargo does not feed the court either

The other reading the same trace invites is throughput: a court's larder stays
pinned at its hold count (store 6–7 with 6–7 holds, against 19–29 wanted), so
`TradeCargo.capacity` was prototyped `+6` holds for every crown (throwaway):

| reading | base | +6 holds |
|---|---|---|
| holds t20 (Spain / France / England) | 7 / 6 / 1 | **13 / 12 / 7** |
| store vs wanted t20 (Spain / France) | 1–0 / 25–24 | **1 / 0 against 25 / 27** |
| grain t20 → t199 | 130 → 118 | **128 → 186** |
| purse t20 (Spain / France / Sweden) | 195 / 210 / 131 | 241 / 237 / 109 |
| campaign | France t199 | no winner at 200 |

Thirteen holds and 241 ducats buy **1.8 units** at grain 128. The channel is not
the wall and neither is the purse: the book is. The Minor/Tribe offer carries
**24–26 units a turn against 124 wanted** across the six crowns at t20 (25 + 20 +
14 + 27 + 21 + 17), which is the arithmetic this issue opened with, now measured
through the price, the channel and the purse as well.

That eliminates the **"cheaper merchant hull" / more-holds framing** #489 kept on
the table: it cannot help while the offer stands at a fifth of demand.

### A late famine of its own: the wards outgrow the pool

England's demand climbs from 14 to **69** units by t160–200 on this seed with a
ten-worker pool: **54 of it is hospital wards** (`larder.wanted` 69, `pool` 10).
The court holds 5,587 ducats and one hold, and strikes. Same on the base tree —
the hospital upkeep is a second, quieter famine on the same seed, and no pass has
priced a ward against the larder that must carry it.

### Reproduce

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=<dir>
```

Three runs on `origin/main` `259ee7d5` (control, cheaper-ration, +6 holds), each
read from `run_NN_turns.jsonl` (`market`, `rows[].larder`, `rows[].holds`,
`rows[].last`) plus the official `hills eval . -H ai-bench`.

### The late famine is a court-side ward surge, not the Minor book

Control on `origin/main` `5a7fa475` (200 turns, seed 1500, Standard, `--ai=full`):
England is the one solvent court — store 33 at t20, 411 at t100, 600 at t140,
no strikers for 120 turns — and then raises a ward in every province it owns:

| turn | England store | wanted | of which wards | strikers |
|---|---|---|---|---|
| t130 | 571 | 11 | 0 | 0 |
| t140 | 600 | 25 | 14 | 0 |
| t150 | 346 | 63 | 46 | 0 |
| t156 | 114 | 71 | 54 | 0 |
| t160 | **1** | 69 | 54 | **10** |
| t199 | 2 | 65 | 52 | **10** |

27 hospital levels — one field hospital per owned province, raised by
`AiHospitalWork` — against an own harvest of ~11–30 food a turn. The wards eat
after the workers, but the store they drain is the one the workers' next ration
comes out of, so the court strikes itself into the same signature the opening
larder produces. Its purse holds 5,878 ducats while the store sits at 1.

That is the second famine the earlier passes named and never priced: **54 of the
69 units England wants at t160–200 are wards.**

### Measured: the ward gate fixes the famine and loses the campaign

Patch (`fix/766-ward-larder`, **not merged**): `AiHospitalWork` is handed the
court's own larder slack — harvest (`overseas["extraction"]` grain + meat) minus
every mouth `MapPlayEconomyAi._food_demand` already feeds — and raises no ward
while that slack is under `HospitalRules.RATION_PER_LEVEL` (2). A caller that
does not know the larder passes no key and keeps the old reading.

| reading (seed 1500 / Standard / 200, `--ai=full`) | control `5a7fa475` | + ward gate |
|---|---|---|
| England wards, t160 / t199 | 54 / 52 | **20 / 20** |
| England store, t160 / t180 / t199 | 1 / 2 / 2 | **372 / 282 / 229** |
| England strikers, t160–199 | 10 | **0** |
| England provinces, t199 | 15 | **39** |
| campaign result | France, military victory **t199** | **no winner at t201** |
| `reinforce` rows t41–160 | 0 | 0 |
| ai-bench score | 1914.09 | **1905.65** |
| ai-bench `funded_pct` | 88.83 | 88.65 |

The gate does exactly what it says: a ward is a permanent two-food mouth, so a
court stops raising them once its own harvest is spoken for. England never
strikes again and grows from 30 to 39 provinces.

Two things follow, and both are why no code shipped:

1. **The base tree's t199 resolution depends on a court starving itself.** Cut
   the self-inflicted famine and England survives as the leader (27 Old World
   provinces, 39 total) — and then cannot close the bar, because it holds 3
   regiments and `reinforce` has been 0 since t41 (#474 clause 1). The campaign
   reads "Campaign in progress" at the cap.
2. **The ward gate must land with the muster, not before it.** Alone it costs
   8.4 bench points and the only resolved campaign on the tree.

## Pass 2026-11-16 (fourth) — the wall is the import channel, not the book

Tree `734d6200`, seed 1500 / Standard / 200 turns, `--ai=full` (one run, 117 s),
plus a throwaway map probe (not committed).

### What the map gives the courts

`generate_world(1500, 96, 64)`: the Old World carries 666 resources on 2,260 land
tiles (29.5%) — timber 385 (57.8% of them), grain 64, meat 63, horses 60, wool 59,
tin 23, coal 8, iron 3, copper 1; the New World 361 on 1,238 (29.2%), timber 239
and furs 114. Every forest cell is guaranteed a resource and is not charged to
the 30% share, so timber owns its whole terrain class while the crops share the
plains.

Ration estates (grain + meat — wool and horses do not feed a mouth):

| owner | grain | meat | rations its land can grow | mouths wanted (t20) | holds (t20) |
|---|---|---|---|---|---|
| Spain | 4 | 5 | **9** | 25 | 7 |
| England | 6 | 4 | **10** | 14 | 1 |
| France | 9 | 7 | **16** | 24 | 6 |
| Portugal | 8 | 16 | **24** | 20 | 3 |
| United Provinces | 7 | 4 | **11** | 19 | 6 |
| Sweden | 8 | 13 | **21** | 21 | 3 |
| Minor/Tribe book | 22 | 14 | **36** | — | — |

Three of the six grow fewer rations than they eat even with every estate worked;
the other three sit on a zero-margin knife edge that any growth breaks.

### The pin is the hold count, not the price

Food is cheap for nearly the whole campaign: meat sits at its **13** floor from
t8 to t199 and grain at **20–35** from t40 to t140 (the one ratchet is t12–t30,
130–146). `AiMarketPlanner.plan` caps the ration bid at the court's free cargo
holds, and the store then pins at exactly that number:

| t100 | purse | holds | store | wanted | strikers |
|---|---|---|---|---|---|
| Sweden | **2,714** | 3 | **3** | 21 | 10 |
| Spain | 182 | 7 | **7** | 25 | 10 |
| France | 104 | 6 | **5** | 24 | 7 |
| England | 1,470 | 1 | 411 | 11 | 0 |
| Portugal | 24 | 0 | 0 | 10 | 10 |
| United Provinces | 96 | 0 | 0 | 10 | 10 |

Sweden is the proof: 2,714 ducats, grain at its 20 floor, 21 units wanted — and it
buys **3**, its hold count, for a hundred turns. Five of the six courts strike on
194–195 of 199 turns, `reinforce` is 0 for every court in t41–160, and the
campaign still ends (France, military victory, t199).

### What that rules out

- **Option 1 applied to the book cannot land.** A supply lever reaches the buyer
  only through the holds it has: 36 more book units against 1–7 holds move the
  store by 0. The `+6 holds` pass read "the book is the wall" when grain stood at
  128–186; with #739's ceiling in place the arithmetic is `store = holds`.
- **The channel cannot be bought either.** Holds come from merchant hulls at 3
  (carrack, 8,000) or 4 (fluyte, 6,000) for **2 food of upkeep each**, so one more
  hull is worth +1…+2 net units. Spain's 16-unit import need is five hulls and
  ten more food of upkeep.
- **The navy chest the court saves for is food-negative.** `AiNavy.price` reserves
  the cheapest **warship** — the sloop, 5,500, 0 holds, +2 food — the same 5,500
  the trace prints as the yard chest that owns the market floor.

So the gap sits in the published numbers the issue listed: a court's ration
demand (14–25) against the rations its own land grows (9–24) plus the imports its
hulls allow (1–7). **Option 2 (the ration rate) is the only one of the three that
lands on the measured wall.** Option 1 can still work applied at the **estate**
yield (the courts' own grain and meat estates), never at the book.

### Reproduce

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
```

## Pass 2026-11-16 (sixth) — the book's food is a reading, and the estate lever re-measured

**Shipped (reading only):** PR #794 puts the famine's supply side on the turn
trace — `minor_food` (the Minor/Tribe book's food tonnage this turn),
`ration_demand` (every court's appetite) and `food_gap`. Clause 3 of this issue
is now read from `run_NN_turns.jsonl` instead of a throwaway probe.

| turn | book food | courts' demand | gap |
|---|---|---|---|
| 2 | 36 | 133 | 97 |
| 5 | 24 | 154 | 130 |
| 7 | 16 | 155 | 139 |

**Re-measured on today's main (`e1cb0074`, seed 1500 / Standard / 200 turns,
`--ai=full`):**

| run | result | `reinforce` t41–160 | strike turns (of 199) | purses t100 → t160 |
|---|---|---|---|---|
| base | France, military victory t199 | 0 for all six | Spain 195, France 194, Portugal 195, UP 195, Sweden 195, England 50 | Spain 182→152, England 1,470→1,275, Sweden 2,714→4,646 |
| option 1 at the estate (a Great Power's grain/meat estates yield 2 per level) | **no winner at t200** | 0 for all six | Spain 124, Portugal 64, Sweden 157, France 192, UP 193, England 196 | Spain 534→329, England 5,063→5,017, Portugal 901→558 |

The second pass's verdict holds on today's tree: doubling the crown's own ration
yield feeds more courts and unpins some purses, but it raises no regiment and it
loses the base tree's t199 resolution — England, the court that survives the
famine, cannot close the 31-province bar. The published-economy pick stays the
owner's.

### Reproduce

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
```

## Notes

- Verdict: the issue's own levers (1 supply scale, 2 ration demand, 3 carried
  larder), the two revenue/land variants and the chest-row exemption all fail
  the gates. Every one of them moves the debt to the next claim on the muster:
  purse floor, then labour, then the chest that outranks it.
- The earlier pass measured two reserve orderings on the destitute tree and both
  regressed the bench (#474 comment). This run shows the ordering only matters
  once a court is solvent, which no food lever made it.
- The probe is a throwaway; its 40-turn JSONL is not committed.
- No code shipped from the six-lever pass.
- The 2026-11-16 pass shipped the larder reading (#785) and reverted the
  seat-guard slot correction: it is right in the ledger and wrong on the bench
  until the chest escalation lands with it.
- Verdict after the second 2026-11-16 pass: **bid side, price, cargo throughput
  and purse are all eliminated** as the cause. The famine is the quantity the
  Minor/Tribe book offers (24–26 units a turn against 124 wanted), so the
  remaining levers are #766's option 1 (raise the offer without crashing its
  price) and option 2 (cut the ration) — the two published rows the owner has to
  move. Neither was shipped: no PR from this pass, tree back at `origin/main`.
- Still open and unmeasured: a ward's ration is never priced against the larder
  that must carry it (England wants 54 units of wards with a ten-worker pool at
  t160–200). That is the late-game famine on this seed, separate from the
  opening one.
- Third pass (2026-11-16), measured and **reverted — no PR**: the ward gate
  above. The "unmeasured" item from the second pass is now priced, and it is the
  whole of the late-game famine on this seed: `AiHospitalWork` raises a ward in
  every owned province with a town and no larder check at all, so a solvent
  court spends 600 units of store on 27 hospital levels and strikes itself. The
  gate fixes that exactly (no strikers, 39 provinces) and then the campaign
  stops resolving, because the court that survives its famine is the one that
  cannot rebuild its army. **The ward gate waits on #474 clause 1** — a court
  that lives through the famine has to be able to raise a regiment before any
  court can close the 31-province bar.
- Sixth pass (2026-11-16): the book's food is on the trace (#794); the estate
  lever re-measured on today's main and still rejected (no winner, 0
  `reinforce`).
- Fourth pass (2026-11-16), no code: the ration bid is capped at cargo holds, so
  the store pins at the hold count (Sweden 2,714 ducats / 3 holds / store 3 / 21
  wanted). Every food-supply lever — the book, the hull, the estate — has to pass
  through that channel and cannot. Option 1 only lands applied at the courts' own
  estate yield; option 2 (the ration rate) lands directly. See the section above.


### Pass 2026-11-16 (fifth): option 2's arithmetic — a ration trim cannot close it

The four earlier passes measured option 1 (supply) and option 3 (larder) and
rejected both; **option 2 (the ration rate) had never been priced**. It is
priced here from the per-turn larder rows of a 200-turn full-AI run (seed 1500 /
Standard, `--ai=full`, `origin/main`), which carry the same appetite split the
strike forecast reads (`LarderRead`):

| crown (t22) | wanted | army | navy | workers | wards |
|---|---|---|---|---|---|
| Spain | 25 | 9 | 6 | 10 | 0 |
| France | 24 | 11 | 6 | 7 | 0 |
| Sweden | 21 | 9 | 2 | 10 | 0 |
| United Provinces | 19 | 3 | 6 | 10 | 0 |
| Portugal | 20 | 6 | 4 | 10 | 0 |
| England | 14 | 8 | 0 | 6 | 0 |

Against the fourth pass's ration-estate readings (grain+meat estates against
total mouths: Spain 9/25, UP 11/19, France 16/24, England 10/14, Sweden 21/21,
Portugal 24/20):

- **The workers' own row is already at the yield of the smallest courts.**
  Spain's pool wants 10 units against 9 connected ration estates, so a court
  that deleted every army and navy mouth would still be short. A trim inside
  the published one-unit peasant / two-unit trained / two-unit ship rows is
  therefore arithmetically unable to close this gap on its own.
- **The cuttable mouths are still most of the demand** — army + navy are 15 of
  Spain's 25 and 17 of France's 24 — so option 2 is a large lever, just not a
  sufficient one alone.
- **The ratio is optimistic even where it balances.** Sweden reads 21/21 and
  still strikes 10/10 every turn of its run with a 0–3 unit store: a court whose
  estates merely equal its mouths has no slack before the harvest lands, so
  "supply meets demand" has to mean *above* it.
- **Estate yield is the one term that has ever left all six courts fed** (the
  second pass: x2 feeding, England banks 5,558, no strikers). What stopped it
  was not the food but the purse — the 5,500 hull chest owed it
  (`evidence/issue-603`, fifth pass).

**Recommendation to the owner:** option 1 at the *estate* (the courts' own
grain/meat yield — never the Minor/Tribe book, whose x3 prototype crashed
prices) with a modest ration trim, and the #474 clause-1 muster un-latch landed
behind it. Neither shipped from this pass: the published rows are the owner's
call, and the un-latch's cost is measured in `evidence/issue-603`.
