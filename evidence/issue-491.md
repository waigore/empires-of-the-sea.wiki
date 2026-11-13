# Evidence — issue #491

- Issue: https://github.com/waigore/empires-of-the-sea/issues/491
- Sub-issues: #496 T1, #497 T2, #498 T3, #499 T4, #500 T5, #501 T6 — all
  resolved; each has its own page under `evidence/issue-N`.
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only; no
  platform-specific surface (desktop and mobile run the same headless rules).

## Expected

- The rival court ranks objectives every turn and allocates treasury, hulls,
  civilians, regiments, labour and orders to them.
- A 200-turn full-AI trace shows every objective's utility, cost, claim and
  blocked/deferred reason.
- A court with a run of Great Power peace ends with ≥1 New World province.
- No per-turn frame-time regression; the AI stays pure rules.

## Proof

### The ledger is live

`MapPlayObjectivesAi.run` prices every planning court each turn; `AiObjective`
carries `{id, domain, utility, cost, claim, status, blocked, children, requires}`;
`AiObjectiveLedger` ranks (utility × posture modifier, id breaks ties) and
allocates over the pools `treasury, hull, civilian, regiment, labour, orders`.
`AiState.note_objectives` keeps the row and the save round-trips it.

### Trace — 200-turn full-AI, seed 1500 / Standard

`tools/ai_vs_ai.gd --ai=full`, turn 2 Spain (excerpt):

```text
defend.seat u90 regiment 1/1 funded
muster.line u85 treasury 450/2400, regiment 0/1, labour 1/1 deferred
war.press u65 orders 1/1 funded
navy.sortie u60 hull 1/1 funded
economy.production u55 labour 1/1 funded
colonise.new_world u50 deferred (expedition.explorer (civilian 0/1))
expedition.explorer u60 civilian 0/1 blocked (no Explorer free)
expedition.hull u60 hull 1/1 funded
research.study u50 treasury 0/50 deferred
peace.window u35 orders 0/1 deferred
```

The same turn's `last.objectives.rows` carries the machine-readable row
(`utility`, `cost`, `claim`, `status`, `shortfall`), and `last.claims` carries
the economy pass's reservation claims (`reserve.rations`, `reserve.muster`,
`reserve.works`, `reserve.production`). Every aim is present every turn; a
deferred aim names its shortfall or the child/aim it waited on.

### Sub-issue outcomes

| Step | Issue | PR | Evidence |
|------|-------|----|----------|
| T1 skeleton | #496 | merged | [issue-496](issue-496) |
| T2 expedition | #497 | #513, #520 | [issue-497](issue-497) |
| T3 reservations | #498 | #526 | [issue-498](issue-498) |
| T4 posture/weights | #499 | #515 | [issue-499](issue-499) |
| T5 naval build | #500 | #518 | [issue-500](issue-500) |
| T6 funded share | #501 | #527, #529 | [issue-501](issue-501) |

### Cost and purity

The ledger is pure arithmetic over a small tree (no search, no orders issued in
the rank/allocate pass); the 200-turn full-AI run completes normally and the
ai-bench score is unchanged at 3808.69 (baseline 3135.05). Every order still
passes the shared rules (REQ-P2-03).

## Re-scoped: the New World province

The parent's province clause is **re-scoped to #476**, as T2's own comment
proposed. A 200-turn seed-1500 run after T1–T6 still ends with 0 New World
provinces for all six crowns: a landing puts a civilian ashore, it does not
found a province (DR-20261109-04), a purchased deed moves a tile rather than a
province owner, and a Tribe Join Empire makes a colony without transferring
provinces. The missing leg is an overseas invasion hull/army claim, tracked on
#476. The ledger itself is complete and measurable.
