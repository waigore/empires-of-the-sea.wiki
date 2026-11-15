# Evidence — issue #603

- Issue: https://github.com/waigore/empires-of-the-sea/issues/603
- PRs: https://github.com/waigore/empires-of-the-sea/pull/616
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only
  (`tools/ai_vs_ai.gd --ai=full` and the scored `ai-bench` hill).

## Expected (the container's gate)

- 200-turn full-AI (seed 1500, Standard): province counts still moving after
  t50; a court at peace under `army.regiment_target` musters within a few
  turns of peace.
- Funded share above the committed ~70% report; no court holds a deferred aim
  with an unchanged shortfall for 50+ turns.
- Residue: #484's affordability gate stays unblocked.

## Proof

### The stall gate (the one the container exists for)

Deferred-aim records (`AiDeferral`) measured over 200 resolved turns,
`seed 1500 / Standard / --ai=full`, no-progress = the shortfall did not shrink:

| | main before (`a087ae2` + prior art) | this tree |
|---|---|---|
| longest unchanged-shortfall stall, muster.line | 185 turns (Sweden), 154 (Portugal), 123 (UP) | **bounded at 40** (the blocked bar; re-route acts at 10) |
| any aim stalled 50+ turns across all courts | yes (muster.line ×3, expedition.hull, order rows) | **none in 200 turns** |

The trace now says why a long-stalled aim waits, instead of repeating a silent
deferred row:

```text
muster.line u70 treasury 459/2400, regiment 1/1, labour 1/1
    blocked (muster out of reach 41 turns)
war.press u65 orders 0/1 blocked (the court sues for peace 40 turns)
expedition.hull u60 hull 0/1 blocked (no idle hull 40 turns)
research.study u45 blocked (purse under half the cash floor)
```

### The ai-bench gate (score + funded share)

`hills eval . -H ai-bench` (validation, seed 1500, Standard, 200 turns,
live crown = the observer's former human slot), report committed at
`reports/ai-bench/latest.json` and bound to the PR tree's AI surface:

| metric | baseline | this tree |
|---|---|---|
| score | 1,852.78 | **1,973.37** |
| provinces | 17 | 18 |
| `funded_pct` (guard floor 60) | 69.87 | **72.23** |

### Colonisation returns for the former human slot

`CourtCharts` routed the player-faction court to the screen's own region table
in the observer, which no pass grows — its New World chart was null, its
Explorer stranded abroad after the first landing, and its colonisation (and
the mines behind it) stayed closed for the whole campaign. Charting like any
rival:

- full-AI 200-turn: the former human slot founds **7 New World provinces**
  (was 0 at t200 in every earlier run); England 5, France 3; its Explorer
  surveys and prospects its own New World holdings (probe:
  `owned=true known=true full=true` at its colonies).

### Peace musters (courts in reach)

At peace the war chest is kept once the purse holds the cheapest line's own
price, so the last payment is not auctioned away the turn peace opens —
musters while at peace with the gap to the peace turn:

```text
United Provinces (2, 0) (3, 1)   Sweden (2, 0) (3, 1)   Portugal (2, 0) (3, 1)
```

A destitute court (purse far under the line's price) keeps the published
peace behaviour — it grows, and its muster aim reads `blocked` with the stall
named once the escalation's grace is out. That residual is the #489 income
deadlock, a rules decision recorded there.

### Province movement after t50 (200-turn full-AI, seed 1500)

France 13 → 18 (t50 → t100) and holds; Sweden 8 → 11; colonies keep landing.
Old-World conquest still starves on the famine/income residue documented on
#489 — province counts move, but no crown reaches the 31 bar in 200 turns on
this seed.

### Residue check: #484's affordability gate

Unchanged paths, proven by the suites: the hull chest keeps its reach rule
(`test_a_stalled_chest_keeps_the_hull_chest_it_can_fill`), the fleet claim
still holds the hull's material row, and the rebuild chest (#606/#609) is
untouched — the escalation only ever removes a chest the court has stalled on.

## Tests

1,127 impacted-suite tests pass; e2e smoke green. New suites cover the
tracker's stall/progress/blocked semantics, the re-route, the peace reach
rule, the hull chest through the re-route, the standing-study alignment and
refusal, the save round-trip, and the observed court's chart.

### Final gate (2026-11-15, latest main with PRs #616, #655, #666 merged)

- **No court holds a deferred aim with an unchanged shortfall for 50+ turns** —
  measured 0 across all courts and 200 turns on the merged tree (the last
  class, a stalled `navy.build`, closed by PR #666's blocked reading).
- **Funded share** at the #666 merge: 71.65 (guard floor 60, baseline 69.87);
  bench 2,209.91 against the 1,852.78 baseline on the same tree.
- **Peace musters (courts in reach)**: Portugal musters 0 turns after peace.
- **Residue**: the campaign still does not resolve on seed 1500 — Spain
  plateaus at 25 of 31 provinces with a frozen late game, and the destitute
  courts' order rows stay thin. The recorded blocker is #489's income
  decision (the ration/outside-supply/riches-scope rules), not the reserve
  family this container owns: every reserve stall the container names now
  re-routes, names itself, or funds.

## Notes

- `AiDeferral` measures *no progress*, not bit-identical shortfalls: standing
  still and falling behind are the same stall; funding ends it; progress
  restarts it. The 50+-turn gate holds under that stricter reading.
- The war-chest re-route fired in every measured run (Portugal 149 escalated
  court-turns in run f); the bench does not regress on it.
