# Evidence — issue #910

- Issue: https://github.com/waigore/empires-of-the-sea/issues/910
- PRs: <the fix PR (this run)>
- Platform(s) exercised: headless full-AI observer (`tools/ai_vs_ai.gd --ai=full`,
  seed 1500, Standard), headless bench observer (`--ai=bench`, same seed),
  ai-bench (`hills eval . -H ai-bench`), unit suites
- Status: **in progress — task 1 (#894) verified; task 2 re-measured with the
  famine fixed on three of four courts; the climb is opened from the honest
  floor and continues.**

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

United Provinces' residue is the purse-versus-ladder class the issue reserves
for the owner: its purse (36 ducats) is under the grain price, its five
regiments eat before its workers, and the published rules offer no disband for
regiments. The five AI-side levers were measured and rejected on
[evidence/issue-842](evidence/842); the three owner candidates (cheaper
Merchant, ration yield on a deed estate, larger Minor/Tribe food supply) are
[#910's](https://github.com/waigore/empires-of-the-sea/issues/910) own list.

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
