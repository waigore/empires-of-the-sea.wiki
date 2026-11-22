# Evidence — issue #1259

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1259
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1332 (merged, squash `5f8ecfe6` on `fix/ai-home-defence-calls-the-host`)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2, Linux)

## Expected

A court that loses its seat or two or more own provinces to a weaker crown
brings a field army home or storms the lost land on the next turn; a court
with warships at its seat under a sea-borne invasion sends at least one
sortie after the invasion fleet.

## Actual (before)

Seed 1500 / Standard / 200 (`--ai=full`): France died at t37 with 6 regiments
and power 218 while Portugal's 23 storms and 34 occupations went unopposed;
Spain died the same way — 4 ships at its seat that never sortied at the coast
the invasion crossed. `_best_order` defended an own province only where a
hostile army already stood and stormed only the adjacent hostile province,
and `AiNavalPlanner._best_target` sortied only when a hostile hull was
already in reach.

## After

`_best_order` reads home defence from three grounds — the seat's own
province held by the invader, the seat gone entirely (`capital_province`
reads only held ground, so a taken capital reads NO_ID; the gone case reads
the invader's own flag: a hostile-held capital province on the court's
frontier), or two or more hostile provinces on the court's frontier
(`_own_provinces_lost`). Under home defence the storm onto the invader's
ground carries the defence premium and reads `defend` — the march home IS
the march toward the lost land, and outranks the foreign adventure staging
would price. An attack abroad stays an attack.

## Logs

- `tests/test_ai_rules.gd`: **796/796 pass** — the seat-fall case (the storm
  onto the lost seat reads `defend`) and the shrinking-frontier case (the
  rear host storms the invader's frontier).
- ai-bench on the PR surface: score **4055.79** ≥ baseline 1904.52,
  provinces 31, funded 50.73 ≥ floor 49 — bound to the branch's AI surface
  (`reports/ai-bench/latest.json`, `fix/ai-home-defence-calls-the-host@a123af7c`).

## Wiki follow-ups

None — the wiki's Home Army and Naval policy sentences already put defence
first; the planner now matches them.
