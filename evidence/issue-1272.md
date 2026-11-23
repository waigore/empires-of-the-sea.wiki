# Evidence — issue #1272

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1272
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1271 (merged)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7, Linux)

## Expected

A court short of the victory bar with a host under its war target saves for
that host before it pays a tribe or deed envoy rung. Wiki: ai-architecture
§ Land reinforcement; treasury-planner § Priority. The rung walks once the
host stands, so a funded chain is delayed, not lost.

## Actual (before)

`AiDiplomacyTreaties.best` read the bank refusal (`AiIncome.bank_refusal`)
only when the chain did not matter. A charted Tribe with a funded chain —
or a Minor with a priced deed — skipped the refusal and spent the army's
chest. On seed 1500 / Standard / 200 (`--ai=bench`), the `treaty` turns
(t38, t54, t61, t68) were the turns the muster fill was lost: at t68 the
Maya embassy took the rest of the ~1,080 purse and the next turn read 226.
From ~t172 the muster row read `blocked: muster out of reach 40 turns`,
and the subject froze at 16 Old World provinces.

## After

The rung waits while the bank is engaged for the army and walks again the
turn the host stands. On the merged surface: the chest closes at ~t120,
the line stands at 8 regiments, and the subject takes 31 Old World
provinces and wins at t186 — bench **4102.15** ≥ baseline 1904.52 against
main's 1853.90, with the hill's frozen mainline rivals (`2c382bb2`). A
fresh official eval on `main@a0404299` reproduced the numbers exactly
(the world is deterministic).

## Logs

- `reports/ai-bench/walk-home-own-land.json` — 4102.15 / 31 OW / 11 forces /
  funded 52.33, seed 1500, 200 turns (the merged AI surface with #1271 and
  the walk-home fix #1252/#1273 on it; frozen mainline rivals). The report
  is bound to that surface's hash, so it is the fix-time reading, not a
  claim about today's tree.
- `tests/test_ai_rules.gd` — the banking-court cases sit on main:
  `test_a_banking_court_waits_its_funded_chain_behind_the_army`,
  `test_a_banking_court_waits_a_minor_deeds_chain`, and
  `test_a_banking_court_waits_with_its_envoy_rungs`.

## Note

The hill was later re-based by the Old World walls (#1314, PR #1321): the
current regime reads `latest.json` 1210.28 ≥ `baseline.json` 1012.81 on
`a924aadb`. The post-wall Old World freeze is issue #1354's defect, not
this bank fix — the rung-waits rule is unit-pinned and world-independent.

## Wiki follow-ups

None — ai-architecture § Land reinforcement and treasury-planner
§ Priority already publish the order (the army first, then the envoy
chain).
