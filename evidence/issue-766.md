# Evidence — issue #766

- Issue: https://github.com/waigore/empires-of-the-sea/issues/766
- PRs: [#785](https://github.com/waigore/empires-of-the-sea/pull/785) (the larder reading; no lever merged yet)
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
