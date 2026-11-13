# Evidence — issue #475

- Issue: https://github.com/waigore/empires-of-the-sea/issues/475
- PRs: https://github.com/waigore/empires-of-the-sea/pull/506 (merged — the fix,
  `472a4dc`). https://github.com/waigore/empires-of-the-sea/pull/509 was a
  parallel attempt at the same issue and is **closed unmerged** (superseded).
- Platform(s) exercised: macOS arm64, Godot 4.7.2, headless (`tools/ai_vs_ai.gd`).
  Rival AI only — no platform branch touched, so desktop and mobile read the
  same headless pass.

## Expected

(copied from the issue)

- 200-turn full-AI (seed 1500, Standard): no more than ~8 declarations against
  any single crown, and every declaration is followed by either a land assault /
  landing against that target or a goal-driven peace.
- A peace that ends an unfought war leaves the pair below the 51 declaration bar
  for longer than the 4-turn cooldown (a cooling/truce term), or the war runs
  long enough to take the goal.

## What shipped

`AiWarMemory` gives a court's war desire the pair's history (DR-20261113-25):

- **Weariness** — past a 12-turn grace a war costs 1 desire a turn
  (`diplomacy.war_weariness`), capped at 100; the answering court reads it too,
  so a court that cannot win takes the white peace. A clearly stronger court
  never tires.
- **Truce** — a peace that ended an **unfought** war (under 6 turns from
  declaration) holds the pair 40 desire lower for 30 turns
  (`diplomacy.truce_turns`), so the attacker cannot re-declare at the 4-turn
  cooldown with the desire that just failed. A war actually prosecuted ends in a
  settlement and leaves no truce.
- Both read a **Great Power** pair only, both lower desire and never legality,
  and the candidate trace carries `memory: -N`.
- Knobs: `AiParameterDiplomacy` (`war_weariness`, `war_weariness_grace`,
  `truce_turns`, `truce_fought_turns`, `truce_penalty`).

## Proof

### Same tree family, same run, before vs after

Command (both runs):

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=user://<name>
```

| Measure (200 resolved turns) | Before (`fa0a3b8`) | After (`472a4dc`) |
|---|---:|---:|
| Declarations, all targets | 130 | 119 |
| England → France | 46 (every 4 turns, 21…201) | **0** |
| France → England | 46 | **1** |
| Worst **crown** declarer-target pair | 46 | **3** (England/Spain → United Provinces) |
| Great Power war episodes | 1-turn churn | **3–13 turns** |
| Crown declarations followed by an assault ≤10 turns | — | **14 of 21** |
| War turns: England / France | 200 / 200 | 200 / 199 |
| War turns: Spain / Portugal / United Provinces | 17 / 188 / 5 | 145 / 14 / 133 |
| Old World provinces at t200 (UP / Spain / France / Portugal / England) | 10 / 13 / 10 / 9 / 13 | **19 / 14 / 11 / 10 / 1** |
| Assaults: England / France / Spain / UP | 6 / 11 / 8 / 3 | 9 / 11 / 8 / 12 |

Reading the two acceptance clauses:

- **≤ ~8 declarations against any single crown**: met. The worst crown pair is
  **3**; the old churn pair went from 46 declarations four turns apart to
  **0** (England→France) and **1** (France→England).
- **Below the 51 bar longer than the 4-turn cooldown, or the war runs long
  enough to take the goal**: both branches hold. An unfought war leaves the
  30-turn truce; a prosecuted war runs 3–13 turns and takes ground — the United
  Provinces conquers from 7 provinces at t50 to 19 at t200 and England falls
  from 12 to 1, so the map moves for the first time in these runs.
- Follow-through: 14 of the 21 crown declarations were followed by an assault by
  the declarer within ten turns. The 7 that were not are the late wars on
  England and the United Provinces, whose armies the attacker could not reach —
  the muster/food economics tracked in #474, not a declaration rule.

### Residual (filed, not fixed here)

A colonial war on a **Tribe or Minor Nation** carries no memory by design, so
France still declares on the Maya **40** times and on Scotland **40** times in
the 200 turns, one every 4 turns. Those 80 declarations are 67% of the 119 total
and are the reason the all-target count only fell from 130 to 119. Filed
separately as a colonial-churn defect: https://github.com/waigore/empires-of-the-sea/issues/511.
The crown churn this issue reported is fixed.

### Raw logs

- [`issue-475-declarations.txt`](issue-475-declarations.txt) — every
  declaration with its turn, per pair, for both runs.
- [`issue-475-baseline-summary.json`](issue-475-baseline-summary.json) and
  [`issue-475-warmemory-summary.json`](issue-475-warmemory-summary.json) — the
  final standings the harness wrote.

### Tests (run on `472a4dc` for this evidence)

```
gd-tools test tests/test_ai_war_memory.gd tests/test_ai_campaign_rules.gd
→ 97 passed, 0 failed
```

`test_ai_war_memory` (new, 13 cases) covers the grace, the growth past it, the
scale cap, the footing read, a worn attacker putting peace to an even enemy, a
strong court that never tires, the truce bar and its expiry, the peace that
records it, the human-answered offer, the colonial war that carries none, a
fought war that leaves none, and the save round trip.

## Notes

- Wiki follow-ups for this issue: [DR-20261113-25](dr-20261113-25) (new),
  [diplomacy](diplomacy) § Planner selection,
  [diplomacy-planner](diplomacy-planner) § War desire and
  [ai-parameter-registry](ai-parameter-registry) § War memory (new table).
- Not in this issue: the muster/food economics behind the 7 un-followed
  declarations (#474) and the colonisation voyage (#476) the permanent war
  footing used to close.
