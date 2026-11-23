# Evidence — issue #1375

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1375
- PR: https://github.com/waigore/empires-of-the-sea/pull/1402 — merged as `7951a752`
- Platform(s) exercised: the seed-1500 full-AI batch
  (`tools/ai_vs_ai.gd --ai=full --runs=2`, 200 turns, `--historical`) on
  desktop Linux headless, plus 40-turn probes on the same seed for the lever
  A/B and a seed-1501 confirmation run.

## Expected

From the issue: a court at war sails the hulls it has, and its yard replaces
losses — `navy.pursue`, `navy.sortie` and `navy.home` all read across the age,
instead of every hull being gone by t50 with nothing rebuilt.

## The blocker, measured

Run 0 (seed 1500, main `77a16369`), 200 turns:

| reading | main | the issue's own measurement |
|---|---|---|
| `navy.pursue` | 3 orders, t2..t3, then nothing all age | same |
| `navy.sortie` / `navy.home` | 0 | 0 |
| hulls laid | 3 (UP t8, Sweden t21/t52) | 7 fleet sloops, 0 broken up |
| yard refusals | 124 `Insufficient materials` | 124 |
| worker pools at t200 | Spain 0, England 0, France 0, Portugal 0, UP 4, Sweden 3 | 0–2 from the opening |
| production runs | 326 | — |

The chain: the opening muster drafts the pool to zero (Spain mustered ten
regiments in ten turns), every build-input recipe is a **labour-2** run, a
peasant recruit costs **fabric ×2**, and no court ever offers fabric or lumber
on the market — so a pool drafted to zero can run no recipe, weave no cloth
and hire no hands back. A closed loop; the seas empty and stay empty.

## The lever, measured

The market lever (build inputs offered above their claims and a working keep)
was measured **inert** on this seed: no court ever holds a surplus above its
own claims to sell — a 40-turn A/B probe read byte-identical to main. It was
dropped.

The effective lever is the **muster's own labour floor**
([DR-20261123-12](dr-20261123-12)): while the court stands under its worker
target and holds a build input's raw (wool or timber, two units), the muster
keeps the pair of hands one labour-2 run spends above the levy's own — 3 free
hands beside `army.min_peasants` 1. The pool survives the opening draft, the
recipes run every turn, and the economy refills itself. A court at its worker
target, or holding no recipe's raw, drafts exactly as published (#1355's
levy reading and #1314's retune stand).

Same run after the fix:

| reading | main | fixed |
|---|---|---|
| worker pools at t40 | 0/0/1/0/4/4 | 2/2/3/2/4/4 — every court alive |
| worker pools at t200 | 0/0/0/0/4/3 | 2/2/1/0/4/2 |
| production runs | 326 | 800 |
| `navy.pursue` | 3 orders, t2..t3, 3 crowns | **38 orders, t2..t200, 5 crowns** |
| `navy.sortie` | 0 (gated) | **10 orders, t44..t104 (Spain)** |
| `navy.home` | 0 (gated) | 0 — see the note below |
| hulls laid | 3, t8..t52, 2 crowns | **6, t8..t168, 4 crowns** |
| yard refusals | 124 | 112 |
| Spain's home fleet | gone by t10 | 4 hulls, 1 warship, 10 holds, kept all age |

Standing at t201 (fixed run): Spain holds a 4-hull port squadron with her
sloop, 10 holds and 2 workers; Sweden and France each float a sloop; four
crowns laid hulls across the age. Final coverage: every major rule exercised,
no coverage failure.

Run 1 (seed 1501, the issue's own second run) confirms it on the fixed tree:

| reading | main, run 1 | fixed, seed 1501 |
|---|---|---|
| `navy.pursue` | 7 orders, t2..t3, then nothing | **153 orders, t2..t201, all 6 crowns** |
| `navy.sortie` | 0 (gated) | **11 orders, t87..t181 — the row reads `ok`** |
| hulls laid | 7, t8..t108, 4 crowns | 6, t11..t145, 4 crowns |
| yard refusals | heavy (the same material gate) | 14 |
| warships afloat at t200 | Spain 1 (her 4-hull port squadron), Portugal 1 | UP 1, France 1, England 1, Spain 1 — four crowns |
| pools at t200 | Spain 0, England 2, Portugal 3, UP 0, Sweden 0 | Spain 2, England 2, Portugal 2, UP 1, France 1, Sweden 0 |
| final coverage | every major exercised, sortie `gated` | **every major exercised, sortie `ok`** |

Sweden stays pool-0 both ways on this seed: her harvest reads negative from
the opening, so the food governor (not the muster) holds her hires — the
#1059 gate doing its own work.

## Notes

- `navy.home` still reads its gate: every afloat squadron held a profitable
  station (blockade or raid) and no court had a squadron afloat during a
  peace, so no homeward leg ran in 400 crown-turns. The row is published as
  `major: false` with the gate named ([DR-20261123-12](dr-20261123-12)'s
  reading, issue #1357's own acceptance branch), so the batch closes clean.
  The issue's other two rows — the yard replacing losses and courts sailing
  the hulls they have — read across the age.
- The bench gate: the hill's validation eval on this tree scores
  1915.97 ≥ the committed baseline 1012.81, `funded_pct` 92.66 above its
  floor 49 (`reports/ai-bench/latest.json`, `hills verify` OK).
