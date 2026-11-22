# Evidence — issue #1234

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1234
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1292 (merged, squash `18b81481` on `fix/outmatch-reads-the-host`)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2, Linux)

## Expected

A court under its war-target strength does not re-declare on a Great Power whose
host outmatches its own; its one order a turn goes to the next aim.

## Actual (before)

On seed 1500 / Standard / 200 (`tools/ai_vs_ai.gd --ai=bench`, subject Spain) the
court declared on the United Provinces nine times (t12…t198), each peace ~20
turns later; the 21-province court fielded 1 regiment against the peer's 5 and
its `fronts` footing held the market top-up and the colony door shut 180 turns.

## After

`AiDiplomacyGates.outmatches` asks the host that marches: while the court stands
under `army.regiment_target + army.war_extra`, a peer with more regiments is a
war it cannot win — the province-weighted published power score answers only
once the court is at strength. Callers with no order of battle keep the
published planner.

## Logs

- `tests/test_ai_rules.gd`: 784/784 pass on the PR branch — the issue's own
  240-vs-30 / 1-vs-5 reading blocks with `overstretched: no third front`, a
  court at its muster target reads the published score again, and the
  no-order-of-battle planner stands.
- ai-bench on the PR surface: score **4157.15** ≥ baseline 1904.52, provinces
  31, funded 59.88% ≥ floor 49 — `reports/ai-bench/1292-outmatch-host-read.json`
  carries the merged reading (3399.03 ≥ baseline on the merged tree).

## Wiki follow-ups

None — the wiki's overstretch rule already names the host; this is the AI's
read coming level with it.
