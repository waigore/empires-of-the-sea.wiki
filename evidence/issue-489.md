# Evidence — issue #489

- Issue: https://github.com/waigore/empires-of-the-sea/issues/489
- PRs: none yet (in progress)
- Platform(s) exercised: macOS arm64, Godot 4.7.2, headless
  (`tools/ai_vs_ai.gd`).

## Expected

(copied from the issue)

- A peaceful court under `army.regiment_target` musters within a few turns of
  peace, and its order rows are no longer empty for long stretches.
- A comparable 200-turn full-AI run shows province counts still moving after
  t50.

## Current reading (2026-11-13, `a4e46c5`)

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=user://ai_vs_ai_490
```

The silent court is still there, and one of the two shapes is sharper than the
issue's original evidence:

### France — the whole ledger freezes, not just the orders

France oscillates 286/296/306/326 (income ±10 a turn, peace offers and
declarations only) until **t77**, when one `recruit` order drops the purse 301 →
266. From that turn to t201 (124 turns) **every** value in the observer row is
constant:

| Field | t77 | t201 |
|---|---:|---:|
| treasury | 266 | 266 |
| stock | 65 | 65 |
| power | 123 | 123 |
| workers / civilians / ships | 5 / 3 / 2 | 5 / 3 / 2 |
| Old World provinces | 11 | 11 |

The only orders it emits afterwards are war and peace declarations (diplomacy,
which does not touch the ledger). A frozen stockpile with 5 workers and a
regiment means extraction, consumption, production and the market have all
stopped for that court — this is not the "orders suppressed" shape the issue
describes, it is the ledger itself no longer resolving. Sweden, eliminated at
t20, is frozen in exactly the same way (106/41/0), which points at the economy
pass treating France as if it were dead while the observer still reports it
alive with 11 provinces.

### United Provinces — planned, but never paid

Still the original shape: **165 of 200 turns with an empty `actions` row**, at
war with England from ~t100, 1 regiment, 10 → 19 Old World provinces, treasury
269–333. Its ledger reports `muster.line u85 treasury 269/2400 … deferred`
every turn and `research.study u45 funded`, and no order follows: the 2,400
muster reserve is unreachable on a ~300 purse, and `AiIncome` reads `earn` for
the whole run, so every deferrable spender stands down while nothing raises
income.

### Movement after t50

Province counts do move in this run (United Provinces 10 → 19, England 12 → 1),
so the second acceptance clause is closer to holding than when the issue was
filed — but through the war footing, not through the silent courts.

## Notes

- Likely locus for the France freeze: `MapPlayEconomyAi.run` — the court stops
  resolving the turn after a `recruit`, so the first thing to read is whether
  `AiEconomyPlanner.recruitment_orders` or the civilian seed leaves the ledger
  in a state the pass skips.
- Likely locus for the United Provinces shape: `AiIncome.reserve` returning the
  unreachable `AiArmyReinforce.muster_floor` (2,400) with no income path under
  the `earn` goal.
- Not fixed in this pass; the issue stays `todo`.
