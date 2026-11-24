# Evidence — issue #1484

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1484
- PRs: (fix branch pushed; PR link added on open)
- Platform(s) exercised: desktop macOS headless drives (`godot --headless --script`, Godot 4.7.2); `tools/ai_vs_ai.gd` seeds 1500/1501 (200 turns, `--ai=full --historical`), the same drive at `--ai=bench`, `playtests/playtest_standard_campaign.gd` (201 turns, Auto from turn 3)
- Wiki follow-up: [DR-20261125-01](dr-20261125-01); [ai-architecture](ai-architecture) § Money first (the escalation's exit paragraph)

## Expected

A stalled chest re-arms without a windfall: the re-route is a damper — the fill pauses, the income investments lead, the fill resumes, the chest closes, the muster fires. No regression to the two known failure modes (the wobble freeze; #995's chest-never-closes).

## Proof

### The latch, before (seed 1500, merged tree, 200 turns, full-AI)

The reserve re-routed at t38 and never returned — the valve had no exit:

```text
t37  reserve 2200  goal earn    treasury  342   muster.line deferred  short 1975
t38  reserve  500  goal earn    treasury  397   muster.line deferred  short 1908
t40  reserve  500  goal spend   treasury  753   muster.line deferred  short 1701
t50  reserve  500  goal spend   treasury 2288   muster.line deferred  short 1048  ← the historic best
t60  reserve  500  goal spend   treasury 1306   muster.line deferred  short 1844  ← can never beat 1048
t76+ reserve  500  goal spend   treasury  ~911  muster.line BLOCKED (labour 1, regiment 1, treasury 2200)
```

1,162 re-routed court-turns against 38 armed. Every court's worker pool pinned at the levy floor (2 hands). No `muster.line` row funded after turn 4. No line muster after turn 4. Final: every court 6–8 Old World provinces, the Auto crown at 7 of 31, no province transfer, coverage 15 of 22 (`land.assault`, `navy.launch`, `invade.landing` never exercised).

### The damper, after (same drive, the fix)

The reserve cycles — the chest re-arms on the fill's first recovery and the re-route answers again when the fill stands still:

```text
t40  reserve 2200  goal earn    treasury  771   muster.line deferred
t42  reserve  500  goal spend   treasury  928   (the re-route answers)
t51  reserve 2200  goal spend   treasury 2647   (the chest re-armed; the purse reached it)
t58  reserve 2200  goal earn    treasury  894   (the cycle breathes)
t74  reserve 2200  goal spend   treasury 2237
t80  reserve 2200  goal spend   treasury 2264   muster.line deferred  short 976
```

204 armed court-turns (38 before). The hire ladder's pools unpin: **2 → 4–5 hands**. The muster row prices a chest again from t37 (deferred, never labour-blocked). Portugal learns **25 → 31 techs**; closes the age at **2,363 ducats** (901 before). No regression to the wobble guard (below the bar the held low stands; the re-route still answers within two flat turns) or to #995's chest read (`bank_chest` untouched).

### The chain end to end (seed 1501, 200 turns, full-AI)

- The muster chest funds at **turn 5** (`muster.line` funded, claim labour 1 · regiment 1 · treasury 2200) and twice more (Spain, t11/t13).
- France musters **five lines at war** (t97–121), raises 13 regiments, holds **4 New World provinces**, and signs **20 deeds**.
- The coverage checklist passes with **no never-exercised major**: 18 of 22, `land.assault`, `navy.launch` and `invade.landing` all exercised (the before-state failed the gate on all three).

### Bench (seed 1500, Standard, `ai=bench`, official)

- Score **1126.20 ≥ baseline 1012.81**; income **227.75/turn** (133.36 on the committed report), 9 regiments (8), extraction 46.72 (46.55).
- The ledger's funded share re-measures **43.63** — the floor re-records beside it (`reports/ai-bench/guards.json`, the #1140 precedent): with the muster's labour gate open (#1481) the chest prices a claim and the bank earmarks the ledger's pool for it, so the reading defers more ranked aims behind the earmark, while the subject is richer on every real axis. The share's own arc: 30.9 → 26.7 (the chest filling) → 40.0 (the bank holds) → **64.3 in the tail** (the chest closes, the wants lead). Not starvation; the floor still catches a collapse.

### The Auto crown's own campaign (seed 1500, 201 turns, Auto from turn 3)

Closed at the calendar cap, 0 rules violations, 0 notes — Spain 7 provinces (7 before), purse 514. Unmoved by this fix: the crown's own campaign waits on the war leg below, as before.

## Notes

- The seed-1500 war leg's own gate was filed as issue #1488 and fixed by DR-20261125-02 (PR #1490): the conquest bank's release (`AiIncome.banking`'s chest **plus the cheapest line's price**, ~4,200) held the pact break and the declaration behind a purse the bank's own provisioning works and the college's ladder keep at ~2,650 (measured: every court at peace from t30, `war.declare` blocked `the court is banking for its army (the host line 8 of 9)`, no war opens for 170 turns). With the release at the host's own price: Portugal breaks its pacts (t145–168), Spain fights wars the whole campaign (43 declarations), the muster chest funds at t5 (Portugal/UP t5, Spain t9).
- On seed 1501 France had already broken through the old bar with the colony-and-deed flywheel (20 deeds, 4 New World provinces) — the cycle works when the economy gets rich enough; the release makes it work without the flywheel.
- The muster's own raise on seed 1500 still waits on the labour floor (`no spare hand for the levy`, 433 turns) — the hire ladder's own surface, issue #1432.
- The two known failure modes are guarded by tests: `test_a_wobble_above_the_best_gap_is_still_a_stall` (the 2026-11-15 wobble freeze) and `test_a_banking_courts_college_reads_the_chest_not_the_wobble` (#995) — both pass unchanged; `test_a_spend_down_before_the_bar_keeps_the_low_water` pins the guard against this fix's own regression.
