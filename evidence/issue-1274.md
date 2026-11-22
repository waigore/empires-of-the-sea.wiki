# Evidence — issue #1274

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1274
- PRs: none on this issue — the acceptance is met by main's published
  behaviour after the fort retune (PR #1321 merged, `bf9a3e49`) acting through
  the published earn lift (DR-20261113-19). No AI-surface change was needed.
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2, macOS)

## Expected

A court with an open New World war and a charted hostile coast lands a
beachhead or founds one colony in a comparable run (`provinces_new` > 0),
and the trace names the crossing step.

## Proof

Harness: `tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- --turns=200 --seed=1500 --size=1 --runs=1 --ai=bench` —
the issue's comparable run (seed 1500, subject Spain), main `8083908e`.

The expedition the subject pays for now sails, and the trace names every
step (turns 2–17):

```text
t2   Spain's squadron sails into the Mar Negro.
t2   Spain's Explorer boards at Madrid.
t3   Spain's voyage crosses the Passage.
t4   Spain's Explorer lands at Tikal.            (charted coast, colonist ashore)
t6   Spain's expedition boards its squadron.
t8   Spain's expedition crosses the Passage.     <- the crossing step
t10  Spain's army lands at Cusco.
t10  Spain occupies Cusco unopposed              (the beachhead landing)
t16  Spain storms into Chincha.
t16  Spain occupies Chincha unopposed
t17  Spain storms into Arequipa.
t17  Spain occupies Arequipa unopposed
```

- `provinces_new`: 0 → 1 (t10) → 2 (t16) → 3 (t17); final standing Spain
  **7 Old World + 3 New World**, alive at t201.
- The New World war is open: the host fights the Inca coast from the landing
  (a Tribe needs no declaration — wiki: factions § Tribe), and Spain declares
  the war at t16 (target 12, Inca) the same turn it storms Chincha.
- The stranded-ledger trap is gone: `colonise.new_world` reads
  `blocked (the Explorer is ashore with no crown land)` only on turns 4–9 —
  6 rows — and the block disappears at t10, the turn the landing gives the
  crown ground in the region. The issue's run had it in 71 of 73 rows.
- Hill report (`hills eval . -H ai-bench --current`, 2026-11-22): score
  **1162.29**, `provinces_new` 3, funded **49.92** ≥ floor 49.0 — the
  New World provinces are in the scored reading, not just the trace.

It is not seed luck. The same run on four further bench seeds lands the
beachhead in every one that opens the crossing (subject Spain, 200 turns):

| bench seed | invade rows | `provinces_new` |
|------------|-------------|-----------------|
| 1500 | t6–t10 | **3** |
| 1501 | none (the crossing never opened) | 0 |
| 1502 | t4–t8 | **3** |
| 1503 | t6–t10 | **3** |
| 1504 | t4–t8 | **3** |

## Why the old gate no longer holds

The issue's run predates the fort retune (#1321): the subject sat on the
`spend` posture with six border wars, so `_has_overseas_war`'s peace guard
kept the host home for the whole campaign and the crossing was never
attempted. After the retune the subject's money goal reads `earn` from t5
and stays there, and the published lift — "a court on **earn** still sails
into a border war — the gold that ends its impasse is overseas — unless a
hostile host already stands on its own soil" (`scripts/ai/`
`ai_invasion_planner.gd` `_has_overseas_war`, DR-20261113-19) — carries the
expedition across. `_presses_bar` never engages in the run: the subject
stays far from the bar, so the #995 press guard is not the gate that fired.

## Notes

- The strand reading self-resolves through the landing: an Explorer ashore
  where the crown holds no ground is stranded only until an own beachhead
  gives it ground (`MapPlayObjectiveVoyage._voyage_stranded` reads
  `holds_ground`), and the earn lift is what brings the beachhead.
- Both reads reproduce deterministically on seed 1500 (the hill eval and a
  fresh local run agree on `provinces_new` 3 with the same trace); seeds
  1502–1504 repeat it.
- Seed 1501 is the honest miss: the court charted and landed its colonist
  (`colonise.land` t5) but the expedition never opened — the earn posture
  never engaged that seed. 4 of 5 bench seeds land a beachhead.
