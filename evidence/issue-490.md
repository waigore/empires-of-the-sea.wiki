# Evidence — issue #490

- Issue: https://github.com/waigore/empires-of-the-sea/issues/490
- PRs: https://github.com/waigore/empires-of-the-sea/pull/505 (merged — a court at
  war still studies, funded from its own cash floor),
  https://github.com/waigore/empires-of-the-sea/pull/507 (merged — keep the
  muster for surplus research; stand on the cash floor),
  https://github.com/waigore/empires-of-the-sea/pull/508 (merged — the objective
  ledger prices research against the reserve).
- Platform(s) exercised: macOS arm64, Godot 4.7.2, headless
  (`tools/ai_vs_ai.gd`). Rival AI only — no platform branch touched, so desktop
  and mobile read the same headless pass.

## Expected

(copied from the issue)

- In a comparable AI-vs-AI run every planning crown learns at least one tech
  inside the first 60 turns, and a court parked near its cash floor still studies
  at the cheapest preset rather than at `none`.

## What shipped

`AiResearchPlanner` no longer gates the study on the muster reserve:

- `research_floor(config)` is the court's own `economy.min_treasury`, never the
  army planner's muster reserve. The reserve is a saving target the army planner
  enforces at muster time; gating studies on it froze every court at war.
- `funding_for` still steps the preset ladder down to what the purse can carry
  after that floor, but a court that lands on `none` keeps **one standing study**
  at the cheapest preset (`STANDING_FUNDING = "low"`) while the purse clears half
  its cash floor (`_can_pay_standing`). The standing slot is the first slot
  already holding a tech, else the first slot filled this turn.
- `standing_funding` is public so the objective ledger prices the same study the
  planner funds (T1 reads, it does not spend).

## Proof

### The run

```bash
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --ai=full --out=user://ai_vs_ai_490
```

Tree `a4e46c5` (origin/main at the time of the run), 200 resolved turns, six
planning crowns, no winner ("Campaign in progress.").

### First tech, per crown

| Crown | First tech (turn) | Techs at t201 | Treasury range over the run |
|---|---:|---:|---:|
| Sweden | 5 | 2 (eliminated t20) | 106–3150 |
| England | 20 | 8 | 97–3150 |
| France | 26 | 2 | 256–3150 |
| Spain | 31 | 9 | 76–3150 |
| Portugal | 34 | 9 | 216–3150 |
| United Provinces | 35 | 4 | 269–3150 |

Baseline in the issue (same seed/size, before the fix): England **0**, France
**0**, Portugal **0**, United Provinces **3**, Spain 14, Sweden 3.

- **Clause 1 — every planning crown learns a tech inside 60 turns: met.** The
  slowest is the United Provinces at turn 35; five of six are inside 35.
- **Clause 2 — a court parked near its cash floor still studies: met.** The
  United Provinces never holds more than 305 ducats against a 500 cash floor
  (0.54–0.61 of it) and still goes 1 → 4 techs across the run, i.e. it pays the
  standing preset rather than `none`. Spain (76–480) and Portugal (216–461) are
  in the same band and learn 9 each.

### Residual (not this issue)

France freezes at 2 techs from t77: its whole ledger stops moving (treasury
266, stock 65, power 123, workers 5, civilians 3, ships 2, 11 provinces — all
constant for 124 turns) and the only orders it still emits are war and peace
declarations. That is the frozen-purse defect tracked in
[#489](https://github.com/waigore/empires-of-the-sea/issues/489), not the
research ladder: at 266 against a 500 floor the standing study needs 300, and a
court whose income had not stopped would clear it in a few turns.

### Raw log

- [`issue-490-techs.txt`](issue-490-techs.txt) — techs at the cap and treasury
  for all six crowns, every resolved turn.

### Tests

```
gd-tools test tests/test_ai_rules.gd tests/test_ai_objective_rules.gd
→ 153 passed, 0 failed
```

`test_ai_rules` carries the #490 cases: a war-time court keeps learning, a court
that lands on `none` still pays the standing study, and the reserve is not
reached. `test_ai_objective_rules` covers the ledger pricing the same study.

## Notes

- Wiki follow-ups for this issue: none listed on the issue. The behaviour is
  described in [ai-architecture](ai-architecture) § Research planner and
  [research-state](research-state) § Funding presets; both already read as
  "slots are filled and studies progress", which is now what the code does.
- Not in this issue: the frozen rival purse (#489) and the colonial
  declaration carousel (#511).
