# Evidence — issue #1277 (container)

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1277
- Sub-issues: #1258, #1234, #1233 (batch 1) · #1274, #1259, #1275 (batch 2) —
  all six carry `resolved`; their proofs live on their own pages:
  [issue-1258](evidence/issue-1258) · [issue-1234](evidence/issue-1234) ·
  [issue-1233](evidence/issue-1233) · [issue-1274](evidence/issue-1274) ·
  [issue-1259](evidence/issue-1259) · [issue-1275](evidence/issue-1275)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2, macOS)

## Done when — audited on a fresh bench campaign

Fresh runs on main `8083908e`: the issue's own bench harness
(`tools/run.sh --headless --script res://tools/ai_vs_ai.gd -- --turns=200 --seed=1500 --size=1 --runs=1 --ai=bench`,
subject Spain) plus repeats on seeds 1501–1512, and two
`hills eval . -H ai-bench --current` reports the same day.

| # | Done-when behavior | Fresh-run reading |
|---|---|---|
| 1 | picks no war it cannot win | the subject's only declarations are Minor Nations (Genoa, Venice, Denmark, Austria, Poland, Scotland); every Great-Power candidate stays gated — NAP ×873, "war still worth waging" ×939, truce/cooldown/warmth the rest (#1234's host-counting outmatch read) |
| 2 | scraps or stations an idle hull | the trigger never arises: no muster goes food-gated in any scanned campaign, so no hull is ever broken up live; the response is pinned by `test_a_food_gated_court_breaks_up_its_idle_home_hull` (#1233) |
| 3 | calls a host home when its seat falls | the trigger never arises: **zero** Old/New World province losses across all scanned 200-turn campaigns — no seat falls; the response is pinned by `test_ai_military_marches_home_when_the_seat_falls`, and the issue's own pre-fix run (France dead t37) is the trigger that no longer fires (#1259) |
| 4 | lands one beachhead or colony in the New World | expedition crosses the Passage t8, lands Cusco t10, storms Chincha/Arequipa t16–17 — `provinces_new` **3** on the issue's seed; the subject ends with New World ground on **11 of 13** bench seeds (below) |
| 5 | resumes its yard chest after a stall | t8 "the yard refuses: Insufficient materials." / t9 "…Insufficient treasury." → t131 "lays down a Sloop for the fleet: 5500 ducats against a 5500 chest." (#1275) |
| — | trace names convoy moves apart from warship sorties | every fresh run's coverage reads `navy.sortie`, `navy.convoy`, `navy.pursue`, `navy.home` as separate probe rows; `test_the_observer_log_names_a_convoy_sail_apart_from_a_sortie` (#1258) |

## The subject's New World ground, per bench seed

13 fresh bench campaigns, seeds 1500–1512, 200 turns, subject Spain (final
standing):

| seed | 1500 | 1501 | 1502 | 1503 | 1504 | 1505 | 1506 | 1507 | 1508 | 1509 | 1510 | 1511 | 1512 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NW provinces | 3 | 0 | 3 | 3 | 3 | 1 | 3 | 3 | 3 | 6 | 0 | 1 | 3 |

11 of 13 land a beachhead or colony; 1501 and 1510 are the honest misses —
the court charted and landed its colonist but the expedition never opened.
No crown loses Old or New World ground in any of the 13, and no muster goes
food-gated (0 break-up rows) — the same holds across the 9 full-mode
campaigns scanned on the day (seeds 1500–1504 Standard, 1500–1503 Small):
**22 runs, zero province losses, zero idle-hull break-ups, zero seat falls.**

## Hill report

`hills eval . -H ai-bench --current` (2026-11-22, twice — deterministic,
identical AI-surface hash `sha256:9998bdc2…`): score **1162.29**, provinces
**10** (7 Old World + 3 New World), forces 9, funded **49.92** ≥ floor 49.0
(`reports/ai-bench/guards.json`).

## Notes

- Behaviors 2 and 3 are the two whose live triggers the merged fixes
  extinguished: no bench campaign starves a muster into the food gate, and no
  crown loses a seat (home defence + the #1314 walls hold the line). Their
  fresh-run reading is the absence of the failure, and the responses are
  unit-pinned; the container's own sub-issues resolved on the same standard.
- Full test suite **800/800** on main (`gd-tools test tests/test_ai_rules.gd`).
