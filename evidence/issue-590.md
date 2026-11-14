# Evidence — issue #590

- Issue: https://github.com/waigore/empires-of-the-sea/issues/590
- PRs: https://github.com/waigore/empires-of-the-sea/pull/616
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only
  (`tools/ai_vs_ai.gd --ai=full`, seed 1500 / Standard / 200 turns).

## Expected

- A court whose purse sits under half its cash floor still gains RP, **or**
  the ledger reports the study as unfunded/blocked instead of `funded`.
- A 200-turn `--ai=full` run shows every crown above the opening tech set.

## Proof

### The misreport is gone

Before: a `none`-preset study priced at 0 gold read
`research.study u45 funded claim {} cost {}` for effectively every turn of
every court — England's 0-tech campaign hid behind it.

After, the ledger prices what the planner will actually pay:

- the surplus-ladder preset per slot, or
- the standing study on its own one-slot `standing` budget beside the chest
  the muster claims (`research.study u50 standing 1/1 funded`) — the bounded
  exception no longer loses the purse race to the chest, and
- when no study will be paid, the row reads `blocked` with the bar it failed:

```text
research.study u45 blocked (purse under half the cash floor)     # purse < half the floor
research.study u45 blocked (saving for its reserve)             # one payment short of the chest
```

Measured status mix over 200 turns (run on the PR tree, seed 1500/Standard):
France `funded 135/200 (67.5%)`, Spain `16 funded / 184 blocked`, England
`11 funded / 189 blocked` — every `funded` row is a study the planner really
paid, every non-payment names its bar. No 0-cost `funded` row appears in any
run (the analyzer scans every court-turn).

### RP gain

Courts whose purse clears the standing bar keep learning: France reaches
**9 techs** and the United Provinces 3 by t200 on the PR tree (run f); the
bench subject's `funded_pct` rises to 72.23 against the 69.87 baseline with
the honest pricing in place. Courts whose purse never clears half the floor
(Spain/England/Sweden in run f) read the honest `blocked` row — the issue's
explicit alternative outcome — instead of `funded` at 0.

## Notes

- `AiResearchPlanner.standing_funding` now prices the study against the same
  reserve the planner's ladder does (the money-goal reserve), which is what
  produced the 0-gold band before.
- The sub-half-floor RP bar itself is the published DR-20261113-24 rule
  ("never below half of it, so a broke court keeps a reserve"); lowering it
  would be a rules change and is not part of this fix.
