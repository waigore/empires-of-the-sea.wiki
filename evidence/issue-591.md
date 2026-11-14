# Evidence — issue #591

- Issue: https://github.com/waigore/empires-of-the-sea/issues/591
- PRs: https://github.com/waigore/empires-of-the-sea/pull/598 (merged, squash)
- Platform(s) exercised: macOS arm64, Godot 4.7.2 headless — `tools/ai_vs_ai.gd
  --ai=full` and a pure ledger probe; no UI surface changed, so desktop and
  mobile share the same headless AI.

## Expected

A court at war under its regiment target musters while its hull chest is
unaffordable, and a 200-turn `--ai=full` run shows no court holding >2,000
ducats with a deferred muster for 50+ turns.

## Reproduction — the ledger a Sweden-like court plans with

Pure reading, no map: at war, 4 regiments under a 12 target, 5,342 ducats, the
sloop (5,500) open to its techs. Same probe on `main` @ `0969a9e` and on the fix
branch:

| Reading | `main` | fix |
|---|---|---|
| `AiIncome.reserve` | **5,500** (the yard) | **2,400** (the muster) |
| `AiIncome.goal_for` | `earn` | `spend` |
| `AiArmyReinforce.plan` muster | `""` — `saving for a hull` | `pikemen` |
| `muster.line` in the ledger | `u85 deferred` — `treasury 0/2400` | `u85 funded` — `treasury 2400/2400` |
| `navy.build` in the ledger | `u90 deferred` — claims the whole purse, `treasury 5342/5500` (158 short) | `u80 deferred` — claims only the surplus, `treasury 2942/5500` (2,558 short) |

```text
main @ 0969a9e
PROBE treasury=5342 regiments=4 warship_price=5500 chest=5500
PROBE muster_floor=2400 reserve=5500 goal=earn
PROBE muster='' reasons=["saving for a hull"]
PROBE navy.build utility=90 status=deferred claim={ "treasury": 5342 } shortfall={ "treasury": 158 }
PROBE muster.line utility=85 status=deferred claim={ "treasury": 0, "regiment": 1, "labour": 1 } shortfall={ "treasury": 2400 }

fix/591-hull-chest-waits-for-the-line
PROBE treasury=5342 regiments=4 warship_price=5500 chest=5500
PROBE muster_floor=2400 reserve=2400 goal=spend
PROBE muster='pikemen' reasons=[]
PROBE muster.line utility=85 status=funded claim={ "treasury": 2400, "regiment": 1, "labour": 1 } shortfall={  }
PROBE navy.build utility=80 status=deferred claim={ "treasury": 2942 } shortfall={ "treasury": 2558 }
```

The yard's price is still the aim and still names its shortfall; it no longer
pins the purse the muster needs.

## 200-turn run — seed 1500, Standard, six planning crowns

`tools/ai_vs_ai.gd --ai=full --turns=200 --seed=1500 --size=1 --runs=1`

| Court | Longest run of `treasury > 2,000` with `muster.line` deferred | Peak treasury |
|---|---|---|
| England | 4 turns | 4,324 |
| France | 4 turns | 4,064 |
| Portugal | 3 turns | 3,150 |
| Spain | 2 turns | 3,236 |
| Sweden | 3 turns | 3,546 |
| United Provinces | 2 turns | 3,150 |

No court comes near the 50-turn bar. The run is **byte-identical to `main`**
(same `run_00_turns.jsonl` hash, three runs across two trees, and again on the
tree merged with #594): on this seed at `0969a9e` no court's techs open a
warship inside 200 turns — every `navy.build` reads `blocked (no warship its
techs open)` and every reserve stays at the 2,400 muster — so the chest never
fires and the fix changes nothing the bench can see. The issue's own run was on
`68f853c`, where Sweden's techs opened a sloop at t120; the campaign has moved
on since (research pace, #490).

## ai-bench

`hills eval . -H ai-bench` on the tree merged with #594: **score 1856.29**
(baseline 1852.78), `funded_pct` 69.99 (floor 60), `hills verify` OK —
`reports/ai-bench/591-hull-chest-merged.json`, copied to `latest.json`.

## Gates

- `test_ai_rules`, `test_ai_planner_rules`, `test_ai_campaign_rules`,
  `test_ai_observer`, `test_land_battle_rules`: **732 passed**.
- Patch coverage: **28/28 changed lines (100%)**, gate 80%.
- `tools/e2e_smoke.gd`: pass. `tools/lint_arch.py`: OK. `tools/lint_docs_words.py`: OK.
