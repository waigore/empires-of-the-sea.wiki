# Evidence — issue #603

- Issue: https://github.com/waigore/empires-of-the-sea/issues/603
- PRs: https://github.com/waigore/empires-of-the-sea/pull/616,
  https://github.com/waigore/empires-of-the-sea/pull/800
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only
  (`tools/ai_vs_ai.gd --ai=full` and the scored `ai-bench` hill).

## Expected (the container's gate)

- 200-turn full-AI (seed 1500, Standard): province counts still moving after
  t50; a court at peace under `army.regiment_target` musters within a few
  turns of peace.
- Funded share above the committed ~70% report; no court holds a deferred aim
  with an unchanged shortfall for 50+ turns.
- Residue: #484's affordability gate stays unblocked.

## Proof

### The stall gate (the one the container exists for)

Deferred-aim records (`AiDeferral`) measured over 200 resolved turns,
`seed 1500 / Standard / --ai=full`, no-progress = the shortfall did not shrink:

| | main before (`a087ae2` + prior art) | this tree |
|---|---|---|
| longest unchanged-shortfall stall, muster.line | 185 turns (Sweden), 154 (Portugal), 123 (UP) | **bounded at 40** (the blocked bar; re-route acts at 10) |
| any aim stalled 50+ turns across all courts | yes (muster.line ×3, expedition.hull, order rows) | **none in 200 turns** |

The trace now says why a long-stalled aim waits, instead of repeating a silent
deferred row:

```text
muster.line u70 treasury 459/2400, regiment 1/1, labour 1/1
    blocked (muster out of reach 41 turns)
war.press u65 orders 0/1 blocked (the court sues for peace 40 turns)
expedition.hull u60 hull 0/1 blocked (no idle hull 40 turns)
research.study u45 blocked (purse under half the cash floor)
```

### The ai-bench gate (score + funded share)

`hills eval . -H ai-bench` (validation, seed 1500, Standard, 200 turns,
live crown = the observer's former human slot), report committed at
`reports/ai-bench/latest.json` and bound to the PR tree's AI surface:

| metric | baseline | this tree |
|---|---|---|
| score | 1,852.78 | **1,973.37** |
| provinces | 17 | 18 |
| `funded_pct` (guard floor 60) | 69.87 | **72.23** |

### Colonisation returns for the former human slot

`CourtCharts` routed the player-faction court to the screen's own region table
in the observer, which no pass grows — its New World chart was null, its
Explorer stranded abroad after the first landing, and its colonisation (and
the mines behind it) stayed closed for the whole campaign. Charting like any
rival:

- full-AI 200-turn: the former human slot founds **7 New World provinces**
  (was 0 at t200 in every earlier run); England 5, France 3; its Explorer
  surveys and prospects its own New World holdings (probe:
  `owned=true known=true full=true` at its colonies).

### Peace musters (courts in reach)

At peace the war chest is kept once the purse holds the cheapest line's own
price, so the last payment is not auctioned away the turn peace opens —
musters while at peace with the gap to the peace turn:

```text
United Provinces (2, 0) (3, 1)   Sweden (2, 0) (3, 1)   Portugal (2, 0) (3, 1)
```

A destitute court (purse far under the line's price) keeps the published
peace behaviour — it grows, and its muster aim reads `blocked` with the stall
named once the escalation's grace is out. That residual is the #489 income
deadlock, a rules decision recorded there.

### Province movement after t50 (200-turn full-AI, seed 1500)

France 13 → 18 (t50 → t100) and holds; Sweden 8 → 11; colonies keep landing.
Old-World conquest still starves on the famine/income residue documented on
#489 — province counts move, but no crown reaches the 31 bar in 200 turns on
this seed.

### Residue check: #484's affordability gate

Unchanged paths, proven by the suites: the hull chest keeps its reach rule
(`test_a_stalled_chest_keeps_the_hull_chest_it_can_fill`), the fleet claim
still holds the hull's material row, and the rebuild chest (#606/#609) is
untouched — the escalation only ever removes a chest the court has stalled on.

## Tests

1,127 impacted-suite tests pass; e2e smoke green. New suites cover the
tracker's stall/progress/blocked semantics, the re-route, the peace reach
rule, the hull chest through the re-route, the standing-study alignment and
refusal, the save round-trip, and the observed court's chart.

### Final gate (2026-11-15, latest main with PRs #616, #655, #666 merged)

- **No court holds a deferred aim with an unchanged shortfall for 50+ turns** —
  measured 0 across all courts and 200 turns on the merged tree (the last
  class, a stalled `navy.build`, closed by PR #666's blocked reading).
- **Funded share** at the #666 merge: 71.65 (guard floor 60, baseline 69.87);
  bench 2,209.91 against the 1,852.78 baseline on the same tree.
- **Peace musters (courts in reach)**: Portugal musters 0 turns after peace.
- **Residue**: the campaign still does not resolve on seed 1500 — Spain
  plateaus at 25 of 31 provinces with a frozen late game, and the destitute
  courts' order rows stay thin. The recorded blocker is #489's income
  decision (the ration/outside-supply/riches-scope rules), not the reserve
  family this container owns: every reserve stall the container names now
  re-routes, names itself, or funds.

## Notes

- `AiDeferral` measures *no progress*, not bit-identical shortfalls: standing
  still and falling behind are the same stall; funding ends it; progress
  restarts it. The 50+-turn gate holds under that stricter reading.
- The war-chest re-route fired in every measured run (Portugal 149 escalated
  court-turns in run f); the bench does not regress on it.

### Re-measurement after DR-20261115-18 (2026-11-15, main @1ebc5e2 + #743/#748)

The market decision that the container's residue waited on has landed (#737 /
DR-20261115-18: auto-offer supply + a 10× price ceiling). Re-measured on seed
1501 / Standard / 200 turns, `--ai=full`, with the new `AiCoverage` checklist:

- **Province counts still move after t50** — met: Sweden 10 → 15, Portugal
  7 → 4, Spain 14 → 13 → 23 (its New World push lands at t180), the campaign
  never freezes at the opening borders.
- **A campaign resolves** — met on seed 1500: England, military victory, t67.
- **A court at peace under `army.regiment_target` musters within a few turns** —
  **not met.** `muster.line` is ranked 1,101 court-turns and funded 8 (opening
  turns only); `reinforce` rows appear on t2..t8 and never again. Purses pin at
  49–135 ducats for every court from ~t50 to t200, stock at 3–27 units.
- **Reserve-ordering is not the binding constraint — measured both ways.** Two
  orderings were tested on this tree and both leave `reinforce` at zero in
  t41–160:
  1. *Shipped*: a fleetless court keeps its 5,500 hull chest ahead of the muster
     (the #484 exemption). France reaches 3,000–5,000 and never musters; the
     United Provinces lays a hull from zero at t93.
  2. *Aligned to DR-20261114-11* (the fleetless exemption removed, so the yard
     waits behind the army): the purse releases to the 2,400 muster reserve, but
     every court then spends its income on rations and build inputs and pins at
     ~100 — `reinforce` still 0, the run 3.6× shorter (86 s against 315 s) and
     one hull instead of two. On seed 1500 the same variant ran the **full 201
     turns with no winner and `navy.launch` never exercised** (aim ranked 1,081
     times, funded 0), against the shipped tree's t67 resolution and two
     launches. Reverted: it moves the debt, not the blocker.
- The seat guard's `regiment` claim was also found to hold the muster's one
  per-turn slot (Spain/Sweden at u90 above the muster at u85); the muster still
  fails on the purse with that claim removed.

**Blocker, named:** the courts' food/income balance — ~21 Minor food units a
turn against ~50–60 of demand (measured in `evidence/issue-676`), stock
collapsing from ~200 units at t0 to 3–27 by t20 — is a published-economy
decision, not an AI reserve ordering. #474/#489 stay `todo` on it.

### Re-measurement 2026-11-16 (main with #762/#763/#765 merged)

- **The low-water stall (#765, merged)**: the escalation bar had restarted on
  any per-turn shortfall shrink, so an oscillating chest reset it forever and
  the re-route never answered. The stall now restarts only when the shortfall
  falls below the best the stall has seen (the record's low water, saved with
  the record). On the scored bench the escalation answers across the board:
  funded share 58.0 → **88.83** (guard floor 58), score 1,813.77 →
  **1,914.09**, provinces 16 → 17.
- **The campaign resolves on the current tree**: France wins a military
  victory on turn 199 (seed 1500 / Standard / `--ai=full`); workers train to
  target on every court; `navy.launch` fires (3 builds, 2 crowns, t9–t192);
  Sweden banks ~48 ducats a turn toward its 5,500 hull chest, builds, then
  saves the 2,400 muster chest — the published sequence, slow but alive.
- **The muster starvation's remaining shape is the food/income balance, not
  the reserve family**: courts at war pin at ~100 ducats with net income ≈ 0
  (the whole workforce strikes once the larder runs short), so no chest fills
  and `reinforce` rows in turns 41–160 stay 0 — #676 clause 4, #474 and #489's
  final clauses. The rules decision is filed: **#766** (the famine half —
  Minor/Tribe food supply ~21 units a turn against ~50–60 of ration demand).
- The arbiter itself is done for this run: stalls escalate, the re-route
  answers, the trace names long stalls, and the bench's ledger funds its aims
  at 88.8%.

### Pass 2026-11-16 (fifth): the blocked-bar latch, measured and held

The third arbiter defect this issue names — *the blocked-bar naming withdrawing
the claim and latching a muster `blocked` at the one turn it could pay* — was
implemented and measured end to end, then reverted.

**What was implemented.** `AiObjective.note(reason)`: the reason without the
withdrawal. The five escalation namings use it (`muster.line`, `navy.build`,
`expedition.hull`, `war.press`/`peace.window`, `war.declare`); the rule blocks
(no harbour, no warship its techs open, an unpayable study, a stranded Explorer)
still read `blocked`. `tests/test_ai_rules.gd` 638 pass, including a new case
that the named aim keeps its claim and funds when the pools cover it.

**The campaign is row-for-row identical** (seed 1500 / Standard / 200 turns,
`tools/ai_vs_ai.gd --ai=full`): France, military victory t199; all 21 coverage
rows identical; `army.muster` 14 rows t2..t8; `reinforce` 0 in t41–160. The
trace, however, turns honest: the row keeps its claim and the stall grows
(`muster out of reach` 43 → 197 turns for Spain) instead of freezing at 40 with
`treasury 0/2400`:

```text
t160 Spain  purse 152  muster.line u85 treasury 183/2400, regiment 0/1,
            labour 1/1, fabric 1/1 deferred (muster out of reach 158 turns)
```

**The scored bench does not pay for it:**

| reading | `origin/main` | + latch fix |
|---|---|---|
| score | 1914.09 | **1905.65** |
| funded_pct | 88.83 | **50.13** (guard floor 58) |
| income/turn (live crown) | 87.09 | 78.65 |
| provinces / forces | 17 / 8 | 17 / 8 |

The funded drop is a denominator shift, not a funding loss: `allocate` skips a
blocked aim before it counts it, so 1,378 previously hidden rows re-enter
`ranked` — funded aims 4,456 → 4,453 out of 5,844 → 7,222 court-turns. The
naming fix cannot land alone: it needs the funded-share metric (and the guards
floor bound to it) re-measured in the same change, and its hull/expedition
namings cost ~0.4 % of score on this hill. **Reverted; no PR; tree back at
`origin/main`** (`reports/ai-bench/791-ledger-naming.json` was discarded).

Side finding, corrected on the wiki: `ai-parameter-registry` published
`ledger.escalate_turns` default 10 while `AiParameterLedger` ships 1.

## Pass 2026-11-16 (sixth) — the yard's chest had no escalation; merged, and inert on today's main

The deferred-aim escalation re-routes the **war chest** (`AiIncome.reserve`,
`muster_stall`) but never the **yard's chest**, which a fleetless court holds
ahead of the muster (#484). On `1ed262ef` that was the binding floor:

```text
t140 England  treasury 5878  reserve 5500  regiments 3  warships 0
  navy.build    u90 treasury 5402/5500 deferred      (98 ducats short, 169 turns)
  muster.line   u85 blocked (castIron 2/2, fabric 1/1, treasury 2400/2400)
```

A court 98 ducats short of a sloop could not buy the 320-ducat cast-iron row of
the regiment whose own chest was already in hand.

**Shipped** (`MapPlayCourt.navy_chest`, the one hull-chest reading every pass
shares): the yard stands down when `navy.build` has stalled past
`ledger.escalate_turns` while a regiment is due *and its chest is already held*;
`MapPlayEconomyCourt._plan_trade` then reserves no hull material row either.
PR [#800](https://github.com/waigore/empires-of-the-sea/pull/800), merged
`0643c69d`. Bench report committed (`score` 1905.65 against the 1813.77
baseline, `funded_pct` 88.65).

**On `1ed262ef` the fix changes the campaign** (seed 1500 / Standard,
`--ai=full`, 300 turns):

| reading | base | + yard re-route |
|---|---|---|
| England regiments t199 | 3 | **9** |
| England `reinforce` t41–160 | 0 | **non-zero** |
| England Old World provinces | 6 | **27** |
| winner | France t199 (a starved England) | **England t225, 31 provinces** |

**On today's `main` it is inert.** Rebased onto `e08f8e18` (after #798) the base
and the merged tree are row-for-row identical over 300 turns — England 12 OW,
`reinforce` 15 rows t2..t155, no winner — and ai-bench reads 1875.06 on both
sides (`funded_pct` 88.95). The reason is the same arithmetic the famine passes
found: no court that stalls on `navy.build` now holds the muster chest. Portugal
is the case the gate was written for — treasury 1,834–2,164 against a 5,500 hull
chest and a 2,400 muster — and releasing the yard still leaves it short of the
muster, so spendable stays negative either way.

**So the binding floor on current `main` is the muster chest itself**, not the
hull chest: every court pins at 6 regiments and 130–250 ducats for 300 turns,
`muster.line` ranked 1,177 court-turns, funded 0. That is #766's
published-economy decision, unchanged. The yard re-route is recorded as a
correctness gap closed (it was the floor on `1ed262ef`), not a behaviour change
today.

## Pass 2026-11-16 (seventh) — the campaign no longer resolves: #798 froze it

Every earlier pass on this container and on #474/#489/#766 justified its
rejections with "it loses the base tree's t199 resolution". **That premise is
void on current `main`: the full-AI campaign does not resolve any more, and no
court changes a province after t50.**

Seed 1500 / Standard / 200 turns, `tools/ai_vs_ai.gd --ai=full`, one run per
tree (85–90 s each).

| tree | result | province changes t50→t200 | final Old World |
|---|---|---|---|
| `f684868b` (#797, pre-#798) | **France, military victory t199** | **48** | France 31, England 17, Spain 13 |
| `f6bd047f` (#798) | Campaign in progress | **0** | England 12, Spain 13, France 10 |
| `bd513d7c` (main, #805) | Campaign in progress | **0** | England 12, Spain 13, France 10 |

The two bounding commits are adjacent, so the flip is #798 (*a rival's works
open the second-stage rows it plans*). It is not a slow drift: the first
divergence is t2, in the court's production reservation
(`reserve.production` reads `wool 4/4` before, `fabric 4/4, wool 2/2` after,
Portugal), i.e. the court now plans garments/rum from the opening turn.

**Probe — the trigger is the town reading, not the rules.** Forcing the AI's
`town_level` back to 0 (the pre-#798 behaviour, `map_play_economy_court.gd`
and `ai_random_court.gd`) on today's `main`:

| tree | result | province changes t50→t200 | final Old World |
|---|---|---|---|
| main, `town_level` forced 0 | Campaign in progress | **5** | England 27, Spain 13, France 10; Portugal and United Provinces eliminated |

So the second-stage rows cost the campaign its motion and its resolution: with
them the board is frozen, without them England is eliminated-adjacent-and-two
courts-from-the-bar (27 of 31) but still cannot close it. Neither tree resolves,
so the AI is not one patch away from a campaign — it is the famine again
(#766) — but the 0-motion state is a regression of this container's own gate
("province counts still moving after t50"), and it arrived inside a merged fix.

**Candidate fix measured and withdrawn.** The yard's `navy.build` claim prices
the bare hull (5,500) while the same turn's other lays dip into the purse, so
Portugal reads `navy.build u90 treasury 5500/5500 funded` at t8, reaches the
yard with 5,304, lays nothing, and the row never registers a stall. Pricing the
claim at the yard's *reach* (price + `army.min_treasury`, the floor
`muster_floor` already keeps) makes the row tell the truth
(`navy.build u90 treasury 5642/5900 deferred`) — and changes nothing: the
campaign is identical (2 of 1,200 court-turn rows differ, both treasury
attribution between aims) because `AiIncome.hull_held` had already released the
chest at 5,304 < 5,500. Withdrawn; no PR. The launch path is not the binding
floor on this tree.
