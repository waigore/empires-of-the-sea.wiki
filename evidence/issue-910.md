# Evidence — issue #910

- Issue: https://github.com/waigore/empires-of-the-sea/issues/910
- PRs: #937 (draft — the ration/honest-bench fixes, the keepers below, the
  mainline materializer fix)
- Platform(s) exercised: headless full-AI observer (`tools/ai_vs_ai.gd --ai=full`,
  seed 1500, Standard), headless bench observer (`--ai=bench`, same seed),
  ai-bench (`hills eval . -H ai-bench`), unit suites
- Status: **in progress — task 1 (#894) verified; task 2 retired by the owner
  decision with its death-spiral bugs fixed; the climb holds the honest CI floor
  at 1970.68 and the crown gates (bench &gt; 2153.73 · New World &gt; 0 · the +500 win
  bonus) stay open.**

## What the run found on main (before any change)

The #910 standing claims do not reproduce on merged `main`:

| claim on #910 | measured on main |
|---|---|
| bench latest.json 2068.00 / 2057.00 | **1017.41** — the committed reports were dirty-tree measurements; the control eval at the merged #925 commit reads the same 1017.41 |
| the campaign resolves (a winner) | **no winner** — nobody reaches 31 Old World provinces; England tops at 15 |
| no famine regression carried | **four courts famine**: UP 181 whole-workforce strike turns after t20, Sweden 179, Portugal 95, Spain 68 |
| bench baselines = origin/main planners | **broken since #853**: 400 script errors a run; the baseline courts ran no market, production or recruits |

## Task 1 — #894

Already resolved and verified before this run: PRs #915 and #925 merged,
[evidence/issue-894](issue-894).

## Task 2 — the re-measure on the fixed surface

Three AI-surface defects fixed (see [DR-20261118-01](dr-20261118-01)): the
#925 hire margin zeroed starving courts' food bids; the #853 typed footing call
crashed the bench baselines' economy; a concluded peace never restarted the war
cooldown.

| gate (from #910) | reading after the fixes | verdict |
|---|---|---|
| no whole-workforce strike after t20, any court | **UP 181** · Portugal 4 · Sweden 0 · Spain 0 | **fail — UP only** |
| a winner inside 200 turns | no winner (England 18 OW is the closest) | **fail** |
| `reinforce` rows | 3 courts muster inside the run (Spain, France, England) | pass |
| muster legality identical on the human path | no rules file touched; every order still flows through the shared gates | pass |

The strike and winner readings above are **retired by [DR-20261118-10](dr-20261118-10)** (owner decision, 2026-11-18): the full-AI campaign is observation — its courts compete, some lose, and that is the game working. United Provinces' famine closes as expected play; **no published-number lever is taken**, and future AI changes are judged by the bench scorer only. The death-spiral bugs the PR fixes (courts starving while money existed because the margin zeroed the food bid) were real defects and stay fixed.

## Task 3 — the climb

Opened from the honest floor. Official scores (`hills eval . -H ai-bench`,
frozen baseline planners, this machine):

| attempt | score | parts | report |
|---|---|---|---|
| main as committed (control at #925's merge) | 1017.41 | 5 OW · 7 NW · 6 workers · extraction 4.7 | `reports/ai-bench/910-00-base.json` |
| margin yields to the ration | 975.75 | same provinces, income rate down (the purse now buys dinner) | `reports/ai-bench/910-01-margin-yields.json` |
| **+ honest bench (baseline routing) — shipped** | **1729.62** | 10 OW · 7 NW · 10 workers · extraction 44.3 · income 201 · funded 82.77 | `reports/ai-bench/910-06-rebased.json` |
| + truce cooldown at peace | 1720.99 | funded 72.46 — set aside | `reports/ai-bench/910-04-ship-set.json` |
| + growth-gate unblocks (works behind chest, levy hands, first training) | 1720.99 | no gain over the truce reading | `reports/ai-bench/910-03-final-set.json` |

Measured and rejected this run (kept in `journal.html` for the next climb):

- keeping the field army home against a border war (reverting the
  DR-20261113-19 earn lift): the subject **lost five Old World provinces** —
  its small host cannot hold five fronts against a working baseline France.
- capping the crossing force at half the parent / a two-regiment garrison:
  same collapse, and the colony never lands.
- `army.war_extra` 4 → 2: byte-identical trajectory (the court is under either
  target).
- the growth-gate unblocks (works behind chest, levy hands, first training
  through the chest): no bench gain, −8.6 income/funded, set aside.

The structural readings behind the stall (all from per-turn probes on seed
1500): the subject's land is a timber monoculture (6,400 timber at the 9-ducat
floor price), fabric — the worker-recruit row — trades at 110, and the
worker pool is fabric-capped at 3-10 heads, so the 2,400-ducat muster chest
never fills. The win path (provinces ×100, the +500 win bonus) needs the OW
conquest the opening army used to make before the colony voyage shipped it
abroad.

## Logs

Full-campaign census and bench traces are reproducible with:

```text
tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1500 --size=1 --runs=1 --ai=bench --out=<dir>
```

The strike census is `larder.strikers >= workers` per turn after t20 on the
run's `run_00_turns.jsonl`.

## The climb, continued (2026-11-18, second run)

The keepers shipped in #937 and the CI gate reads green on the honest
floor: **1970.68** (16 OW · 0 NW · 5 reg · 3 ships · funded 90.85,
`reports/ai-bench/910-15-pressure-250.json` as `latest.json`) against the
1904.52 baseline — `victory.pressure_start` 500 → 250 on top of the
shipped margin-yields and honest-bench fixes.

Two further levers were measured on the frozen bench and rejected:

| attempt | score | reading | verdict |
|---|---|---|---|
| 019 — the press stays off fellow crowns until the colony stands | 1647.36 | 11 OW · 3 NW · income 216 | **−323**: the colony lands, but the minor-only peace courts England and France past the declaration ceiling and the crown front never re-opens; reverted |
| 020 — a court keeps no crown war it has no field army to wage | 1970.68 | byte-identical to the control | **falsified**: the field army never dies — the hypothesis the lever was built on does not hold on this bench; reverted |

**The stall, read precisely on the frozen bench** (`--ai=bench`, seed 1500,
frozen `baseline_planners` @ `2c382bb2`): the opening blitz wins nine wars
and ten provinces by t13, then the surface locks —

- the standing **field army of five regiments never grows**: musters join
  the Home Army, and a split only fires while no field army exists, so the
  storm margin never recovers and every walled province prices the army out
  from t13 to t201;
- **seven wars stay lit** (three of them on random courts, which never
  negotiate), holding the footing at `fronts`: the market top-up stays shut
  (~180 "opens no speculative bid" turns), the crew hires and the colony
  voyages never open, and the purse hovers **~580** against the ~2,200 the
  next muster needs.

The next levers, in order (recorded on `journal.html` for the next run):
buy out of the fronts (a pressing, overstretched court with a purse under
the muster floor puts the white peace to its crown enemies itself); let the
Home Army's mustered mass reach the field (a court at target strength cuts a
fresh field force even while one stands); then the colony slots re-open and
the New World lands. The +500 win bonus needs all three.

**Bench plumbing, fixed in the same PR:** the mainline materializer's
rename list was hard-coded and went stale the day #959/#960 split the
civilian hire helpers into new `Ai*` classes — the generated mainline called
the submission's typed `AiCivilianHire` with a `MainlineAiConfig`, a parse
error that killed the baselines' civilian pass (the #853 defect family,
found again one day after #937 cleared it). The list is now every class the
copy declares, so no reference inside the generated mainline can resolve
onto the submission surface. Official evals always use the hill's frozen
`baseline_planners/` (the CLI stages without `.git`), so local `--ai=bench`
runs must `tools/sync_ai_mainline.py --ref 2c382bb2…` to match.

## The climb, continued (2026-11-18, third run — the buy-out lands)

Lever 1 of the two-lever sequence (#975) shipped in two probes, one journal
row each:

| probe | shape | score | verdict |
|---|---|---|---|
| 021 | the gated-floor purse leg (`AiArmyReinforce.muster_floor`) + a purse declaration hold | 1957.07 | **reworked**: the offer signs at once but the hold never bit — the floor's labour gate reads 0 while every worker stands on a war-footing estate, so the press carousel ran (declare t18, sign t19, re-declare at every 4-turn cooldown); the whole −13.6 is the income term |
| 022 | the purse reads the muster **price** (`army.min_treasury` + `AiArmyReinforce.cheapest_line_price`); the brake honors the pair's truce | **2066.89** | **keeper, +96.2 over main's 1970.68**: 17 OW · funded 93.38 — the crown wars are bought out and the truce holds them shut |

The reading is archived as `reports/ai-bench/910-22-price-and-truce.json`
and ships as `latest.json` (≥ the 1904.52 baseline, `ai-bench-report`
green). The doctrine, its rejection history and its trace evidence are on
[evidence/issue-975](issue-975) and [DR-20261118-20](dr-20261118-20).

What the keeper does **not** yet reach: `provinces_new` stays 0 (the colony
rides the crew slots a *sustained* peace keeps open), and the +500 win
bonus needs #974's re-fielded host besides. The crown gates (bench >
2153.73 · New World > 0 · the win bonus) stay open on the container.

## The climb, continued (2026-11-18, fourth run — the crown gate falls)

Lever 2 of the sequence (#974) — the guard becomes a condition, not a
lifetime lock, and the smallest field army rotates home to merge with the
Home Army's mustered mass — reads **2373.61**
(`reports/ai-bench/974-01-re-field-the-host.json` as `latest.json`):
**15 OW · 6 NW · workers 5 · income 378.5**, **+306.7 over the #975 keeper
and +219.9 over the 2153.73 crown gate**. The trace shows the re-formed
host crossing the Passage with an army (t15), landing at Cusco (t17) and
storming six New World provinces by t24 — the conquest capacity the issue
called frozen for 180 turns. The seed-1501 spot-check reads byte-identical
on every tree (the lever is inert there), so the gain carries no
second-seed cost. The doctrine and its trace are on
[evidence/issue-974](issue-974) and [DR-20261118-22](dr-20261118-22).

**The container's crown gates now read:**

- [x] bench above **2153.73** — 2373.61, official signed report
- [x] `provinces_new` > 0 — 6 New World provinces
- [ ] the **+500 win bonus** claimed at least once, verified with `--final` —
  the subject holds 15 Old World provinces at the t200 cap against the win
  bar's 31; the campaign does not resolve on this surface yet. This is the
  container's one remaining open box.

## The win path, mapped for the next run (probe 910-23)

The 974-01 run itself carries the win template: **the frozen baseline France
banks its opening purse (17,500 at t30 — no estate programme on the Nov-14
surface), musters steadily to 7 regiments and storms 23 provinces in the last
21 turns — 31 Old World provinces and the win at t121, in the subject's own
bench.** The subject instead holds 15: its estate keepers (#878/#894) spend
the opening purse (~14,700 by t7) on the income engine (income 378.5, workers
5), and after t24 its army of 4 cannot pass a walled margin while
**`muster.line — "muster out of reach 40 turns"`** cycles: the purse hovers
~585 against the ~2,400 chest, the #603 escalation dropping the reserve so the
spenders lead again.

Probe 910-23 (archived as
`reports/ai-bench/910-23-arms-before-builds.json`, journal row 910-23)
measured the first lever shape — the objective ledger's rank shift
(military leads, works wait while the muster is due on earn) —
**byte-identical to 974-01**: the ledger is the explainability layer, and the
production and work-order planners spend on their own gates without reading
the rank. The inert code was reverted; the finding eliminates a layer.

The named candidates for the next run:

- **the opening trade** — the estate bootstrap's ~8,000 against 3-4 more
  lines: the scorer prices the win path (+500 plus ~16 provinces × 100) at
  five times the estate engine's income term, and the France template shows
  the bank converts;
- **the #603 cycle** — the chest re-arm/escalation oscillation that keeps
  the purse at the cash floor while the muster reads out of reach;
- **army forensics** — the home/field split and the mauling curve need the
  agent-debug-bridge drive (a headless bench dump), which the rows do not
  carry.

## The container closes on its met gates (owner direction, 2026-11-18)

[DR-20261118-25](dr-20261118-25): **the win chase moves to
[issue #995](https://github.com/waigore/empires-of-the-sea/issues/995)** with
its own acceptance (the bonus claimed and `--final`-verified, the famine
guard, the baseline gates, the record per change), and the container closes on
the gates it has met: bench **2373.61 > 2153.73** with the New World landed
(`provinces_new` 6), the baseline monotone, no rules change outside the AI
surface, and the wiki + DR + evidence record shipped with every behavior
change. The win path's full map above rides #995's Proposal.
