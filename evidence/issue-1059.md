# Evidence — issue #1059

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1059
- PRs: [#1075](https://github.com/waigore/empires-of-the-sea/pull/1075) (merged 2026-11-19, squash `86a6f717`)
- Platform(s) exercised: ai-bench (`hills eval . -H ai-bench`, seed 1500,
  Standard, 200 turns, signed ×2), the raw bench probe on the
  origin/main-baseline world (`tools/ai_vs_ai.gd --ai=bench` before
  `tools/sync_ai_mainline.py` re-materializes the baselines), unit suites
  (`test_ai_rules.gd` 730, `test_civilian_turn_rules.gd` +
  `test_market_economy_rules.gd` 584 — all green)

## Expected

From the issue: while a court banks for the army its conquest needs, its food
work aims at a surplus, not a break-even — the muster's ration gate ("the
harvest cannot carry one more ration") opens most turns instead of ~1 in 6,
the host reaches its war-time target strength (9 regiments) inside the
200-turn cap, nobody starves, and every step keeps the signed bench at or
above the 1904.52 floor.

## Proof

### The probe (measure before tuning — the issue's own first step)

The raw bench probe on the current tree (seed 1500, 200 turns, `--ai=bench`,
the JSONL the #995 probe shipped) read the bank turns and named **two eaters
the muster's own ration gate was not**:

| reading | value |
|---|---|
| bank turns (goal `earn`) | 193 of 200 |
| harvest gate open on banking turns | **120 of 193 = 62%** (the issue cites 1-in-6 — that read is pre-#1050; #1050's provision premium already opened the gate) |
| the muster's pocket open (`treasury − reserve ≥ 2,000`) | **2 turns** (t198, t199) — first late muster t199, Peasant Levies |
| regiments | 5 → 1 (attrition) → 2 at cap; never near the 9 target |
| implied food extraction | **flat 17/turn the whole run** (capital 5 + 12 from the estates) |
| the ration-estate cap tech `land_enclosure` | in a slot at `none` for **179 turns** (funded Low 8, Medium 1 — ~1,100 of 1,800 RP; never finished) |
| the college's hire ladder | **21 hires ≈ 21,000 ducats** (16 Explorer, 2 Engineer, 3 Builder — one Explorer roughly every tenth turn) |

The decomposition: the Explorer rides the **works purse** on `earn` (the
#489/#603 lever) and the works purse is the treasury itself, so a banked
court with a purse under its chest still hired an ~900-ducat Explorer — a
chest fill of ~16 ducats a turn. And the farms never outgrew the mouths
because the gathering tech that lifts the ration estates' cap sat in a slot
the surplus ladder funds at `none` while the bank holds.

### The levers (DR-20261119-12)

1. **The hire ladder honors the chest** — a banked court hires its provision
   crews (Builder, Engineer: the farms and their roads) against the works
   purse it always had, and every other crew (Explorer, Merchant, Spy)
   against the standing purse; the closed hire names itself in the trace
   (`AiCivilianHire.REASON_BANK`).
2. **The standing slot carries the ration ladder** — the banked court's
   standing study points at the cheapest unfinished grain/meat cap study the
   court already holds (`AiResearchPlanner._ration_study`), a slot-row swap
   (`ResearchState.set_slot`) that cancels no progress; the lift stops once
   the cap is granted.
3. **The hire pace reads the harvest** — the worker-recruit ladder on a
   banked court hires to the levy's own pool (`army.min_peasants` + the
   levy's hand), not `economy.worker_target`, and every hire pays the ration
   the muster's own gate plans with (`harvest_slack`); the trained tiers wait
   while the pool carries the levy.

### The official bench (score floor — acceptance 3)

Two signed runs (`hills eval . -H ai-bench`, seed 1500, Standard, 200 turns):

| run | score | provinces | forces | workers | income | funded | notes |
|---|---|---|---|---|---|---|---|
| `1059-01-the-bank-holds-the-college.json` | **3288.54** | 27 OW + 3 NW | 4 | 10 | 259.46 | 74.97 | levers 1+2 |
| `1059-03-final.json` (shipped tree) | **3075.84** | 19 OW + **12 NW** | **11** | 8 | 344.59 | 74.82 | levers 1+2+3 |

Both read **at or far above the recorded floor** (1904.52; the committed
keeper was 2306.93) and the funded share stays green (≥ 58) — the baseline is
never lowered, and `1059-03` is bound to the shipped tree's AI surface
(`tools/check_ai_bench_report.py --always` → OK). `1059-01` is kept as
`latest.json`'s best score; `1059-03` is the acceptance run.

### Nobody starves (acceptance 4)

The subject's larder reads **no whole-workforce strike turn after t20** on
either probe read (0 of 200), and the funded-objectives floor stays green on
both signed runs. The #489 fed-slack gate and the new harvest pace gate stack
behind each other, so a court that hires past its land still refuses to
starve its own workforce.

### The probe world's own read (the host — acceptance 2)

| reading | before (bank + ration study) | after (+ the hire pace) |
|---|---|---|
| bank turns | 124 | **60** (the chest filled; the court spends 140) |
| the college's hires | 21 | **4** |
| the muster's pocket | never opened late | the bank released at ~t60 |
| regiments (peak) | 5 | **7** |
| Old World at the cap | 14 | **15** |
| whole-workforce strike turns after t20 | 0 | **0** |
| the muster's gate on banking turns | 11 of 124 (9%) | 0 of 60 — the pool holds at the levy's floor (3) and the farms read flat 19/turn: the gate's own read did not move on this world; the host growth came from the fill rate |

The honest note: the issue's "slack ≥ 1 on the clear majority of banking
turns" was already true on the scored world (62%) before this branch — the
gate was not the binder. The host's growth inside the cap comes from the
fill-rate levers, and the probe world's farm-completion ledger (why
extraction stays flat while the cap tech lands) is the open thread the
review should read beside it.

### Docs (acceptance 6)

`docs/ai.md` § Implemented (the bank's college line), the wiki
[DR-20261119-12](dr-20261119-12), [ai-architecture](ai-architecture) § Money
first, the design changelog, and `journal.html` (row 1059-01) — in the same
PR as the code.

## Logs

Reproduce with:

```text
tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- \
  --turns=200 --seed=1500 --size=1 --runs=1 --ai=bench --out=<dir>
hills eval . -H ai-bench
python tools/sync_ai_mainline.py   # before a local raw bench probe
```

The flow row rides `run_NN_turns.jsonl` under `trace.factions.<id>.flow`
(`pool.harvest` is the muster's own gate reading); the muster's pocket is
`treasury − reserve ≥ 2,000`.
