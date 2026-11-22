# Evidence — issue #1259

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1259
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1332 (merged, squash `5f8ecfe6` on `fix/ai-home-defence-calls-the-host`)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2;
  the PR-era bench on Linux CI, the comparable-run verification on macOS)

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

- `tests/test_ai_rules.gd`: **800/800 pass** on main (`8083908e`) — the two
  cases the fix added: `test_ai_military_marches_home_when_the_seat_falls`
  (the storm onto the lost seat reads `defend`; the shrinking-frontier case
  marches the rear host home through the staging road) and
  `test_ai_naval_sorties_after_an_invasion_fleet` (below).
- ai-bench on the PR surface: score **4055.79** ≥ baseline 1904.52,
  provinces 31, funded 50.73 ≥ floor 49 — bound to the branch's AI surface
  (`reports/ai-bench/latest.json`, `fix/ai-home-defence-calls-the-host@a123af7c`).

## Comparable AI-vs-AI run

Same seed and harness as the issue's own evidence
(`tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- --turns=200 --seed=1500 --size=1 --runs=1 --ai=full`,
main `8083908e`, Godot 4.7.2):

| | before the fix (the issue's run) | after the fix (fresh run) |
|---|---|---|
| France | 21 provinces t32 → 0 by t37, dead, power 218 wasted | alive at t201, 7 OW + growing colonies, **strongest power in the run** (avg 159) |
| Portugal | takes Estrasburgo/Burdeos/Caen/Niza/Dijon/París unopposed, wins t57 | avg power 90, no occupation of any crown's land |
| Own provinces lost, all six crowns | France −21, Spain −10 | **0** in 200 turns |

The unopposed walk-in is gone: the campaign the issue measured now ends with
no Great Power having lost a single province. The collapse the acceptance
asks about cannot recur in this shape — and the planner's answer when it
does arise is pinned by the seat-fall test above.

A 9-run scan (full mode, seeds 1500–1504 Standard and 1500–1503 Small)
confirms the shape: **zero** OW or NW province losses to any crown across
all nine 200-turn campaigns — no court loses its seat or two provinces to a
weaker crown, so the trigger never fires; the defence-first posture and the
#1314 walls hold the line before the host is ever needed.

## Seat-fleet sortie (the naval half)

The seat's warship hunts an invasion convoy like any hostile hull in reach:
`AiNavalPlanner._best_target` weighs the hostile hulls in the water beside
the seat and orders `KIND_SORTIE` at the water the invasion crosses; the
caution margin still declines an overwhelming unladen armada.
`test_ai_naval_sorties_after_an_invasion_fleet` (PR #1332) pins both reads —
one sloop in the seat's port sorties after a laden galleon (an invasion
fleet, `embarked_army` set) and declines three unladen galleons of the same
type. The fresh runs show why the row is rare live: no sea-borne invasion
reaches a defended seat in any of the nine scanned campaigns (navy.sortie
never fires because the situation never arises — the defence holds the
coasts), so the test is the proof the sortie fires when one does.

## Wiki follow-ups

None — the wiki's Home Army and Naval policy sentences already put defence
first; the planner now matches them.
