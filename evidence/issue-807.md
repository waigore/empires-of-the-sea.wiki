# Evidence — issue #807

- Issue: https://github.com/waigore/empires-of-the-sea/issues/807
- PRs: PR [#823](https://github.com/waigore/empires-of-the-sea/pull/823) (the bundle, merged), PR [#830](https://github.com/waigore/empires-of-the-sea/pull/830) (the earned-flow bench scoring, merged), PR [#834](https://github.com/waigore/empires-of-the-sea/pull/834) (the harvest provision lever)
- Platform(s) exercised: headless desktop (the family's harness), Godot 4.7.2

## Status

Worked — the bundle lands as one measured whole and the acceptance ledger is
honest: the campaign gates the freeze held shut are open again, the bench gate
and the winner gate are not met, and the named fallback dial was turned and
measured **off**. The issue stays `todo` (review decides).

## Expected (the bundle's gate)

Seed 1500 / Standard / 200 turns, `--ai=full`: no whole-workforce strike after
t20; `reinforce` rows in turns 41–160 non-zero for at least three courts; a
winner inside 200 turns; ai-bench at or above the committed baseline (1875.06,
funded 88.32); muster legality identical on the human path.

## Method

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
hills eval . -H ai-bench
```

## Run 1 — the bundle (estate ×2 + ward gate + un-latch + hand)

`feat/807-feed-the-courts` (the three-lever tree, 200 turns, 2,496 s under a
loaded box):

- **The #798 freeze is lifted on this tree.** Province counts move through
  t180: France reaches **25 Old World** provinces (final standings France 25 /
  Spain 21 / England 12; Portugal and the United Provinces fall); `attack` 72
  rows t3..t110, `invade.landing` 64 t6..t180, `navy.launch` fires (3 builds,
  t10..t171). The base tree (`bd513d7c`) froze at 0 province changes after t50.
- **The ward gate holds.** England's late ward surge is gone — wards 0 at
  t140–t199 where the base tree raised 27 hospital levels and struck itself.
- **The muster is un-latched.** `muster.line` claims `regiment 1/1` while the
  seat guard stands down; `reinforce` coverage reads **24 rows across 3/6
  crowns, window t2..t186** (base tree: 0 rows in t41–160 for all six).
- **The famine's shape.** Every court's doubled ration harvest reads ~15 units
  a turn against 17–25 mouths (probe: harvest, staged trade, larder per turn).
  Whole-workforce strike turns after t20 (of 181): Spain 35, England 99,
  France 16, Portugal 156, United Provinces 181, Sweden 12. The United
  Provinces strikes at 22/22 parity from the opening — the parity lesson
  evidence/issue-766 pass five names — and England tips at ~t140 when its
  army and pool outgrow the doubled harvest.
- **No winner in 200 turns** (`Campaign in progress`) — the acceptance run is
  a first observation and this gate is not met.

## Run 2 — the fallback dial, turned and measured off

The issue's named fallback (a modest ration trim: both published two-unit rows
— the trained tiers' ration and the hulls' upkeep — halved to one food unit)
was implemented and measured on the same seed:

| crown | strike turns after t20 (bundle) | strike turns after t20 (+ trim) |
|---|---|---|
| Spain | 35 | **168** |
| England | 99 | **181** |
| France | 16 | **181** |
| Portugal | 156 | 181 |
| United Provinces | 181 | 181 |
| Sweden | 12 | **119** |

Every gate moved the wrong way. **Why:** a trained ration of one unit of either
kind lets every mouth eat grain where the published "one grain and one meat"
row rationed grain consumption against the meat the courts do not grow, and
the growth gates (`AiArmyReinforce.fed_slack`) read the **store**, not the
harvest — a cheaper mouth lengthens the store's runway, so courts arm and hire
past their harvest before the store empties and the famine arrives deeper.
Reverted; the published ration rows stand ([DR-20261116-10](../dr-20261116-10)).

## Bench — the gate that does not pass

`hills eval` (validation, seed 1500, Standard, 200 turns) on the bundle tree,
report committed at `reports/ai-bench/latest.json`, bound to the tree's AI
surface:

| metric | baseline (`reports/ai-bench/baseline.json`) | bundle tree |
|---|---|---|
| score | 1,875.06 | **1,845.93** (−1.55 %) |
| funded_pct | 88.32 | 77.93 (guard floor 58 ✓) |
| provinces / forces | 17 / 8 | 17 / 9 |
| workers | 6 | 4 |
| income/turn | 63.03 | **33.86** |

The income halving is the un-latch's own cost read at the bench's weights: the
bench subject arms one more regiment (`regiments` 6 → 7) and saves its muster
chest. Two controls: the hand reservation unwired scored **bit-identical**
(1,845.929 — the reading is provably inert until a court holds chest, row and
war at once), and the dispatch refactor that moved the hands call to the court
re-measured the same tree.

## Muster legality on the human path

Untouched: the estate doubling is a published extraction rule that applies
equally to the crown; the ward gate, the slot un-latch and the hand
reservation are AI-surface only (`scripts/ai/**`, the rival passes). The
human drill yard, the civilian dossier and the ledger read the same
`Extraction.estate_yield_per_level` the phase pays.

## Pass 2026-11-16 (second) — the owner's decisions, measured

Two owner decisions turned the family's corner:

1. **The bench scores the earned flow** (PR #830, merged): `income_per_turn` counts the growth of the war chest the court is saving for, so the un-latched muster's own saving is no longer scored as an income loss. Baseline re-recorded on main's AI surface: **1904.52** (was 1875.06).
2. **The harvest provision lever** (PR #834): the growth gates read the harvest (the fallback trim's failure mechanism — the store-runway overshoot), and a muster-due court with slack at or under zero leads its Builders to the ration estates.

Measured on seed 1500 / Standard / 200 turns, `--ai=full`:

| reading | bundle tree (merged #823) | lever tree (PR #834) |
|---|---|---|
| strike turns after t20 (of 181) | Spain 35, England 99, France 16, Portugal 156, UP 181, Sweden 12 | **Spain 0**, England 99, **France 7**, Portugal 160, UP 181, **Sweden 0** |
| `reinforce` rows | 24 across 3/6, t2..t186 | 20 across 3/6, t2..t45 (Spain stands at its war target) |
| winner | none (France 25 OW) | none (France 25 OW) |
| bench | — | **2153.73 vs baseline 1904.52 (+13 %)**, funded 86.36, regiments 9, workers 8 |

The signed report ships on PR #834's tree; the `ai-bench-report` gate reads above baseline for the first time in the family's record ([DR-20261116-14](../dr-20261116-14)).

## Reproduce

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
hills eval . -H ai-bench
```
