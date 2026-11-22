# Evidence — issue #1357

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1357
- PR: TBD
- Platform(s) exercised: the seed-1500 full-AI batch
  (`tools/ai_vs_ai.gd --ai=full --runs=2`, 200 turns, `--historical`), a
  throwaway headless probe on the same seed that reads every turn's fleets
  worldwide and the turn trace's yard rows.

## Expected

From the issue: in a 200-turn Standard all-AI run at seed 1500, `navy.sortie`
is exercised at least once (or reads `gated` naming the gate that held every
court), and the batch reaches its cap with no coverage failure.

## Root cause (measured)

The sortie order needs **a home fleet in port at its seat with a hostile
squadron in the water beside it** (`AiNavalPlanner._defends_seat`). The runs
never produce that state, for three compounding reasons:

1. **The early warships die young.** Every Great Power opens with one warship.
   In run 0, f1 England's 4-hull home fleet loses 2 ships (including her
   warship) in the age's only naval battle — the t6 retreat record off
   Mar de Chiloé: England holds the zone but the victor's own casualty pool
   (`beaten_strength × 0.5` = 4.4 damage) spends itself on exactly two
   2.2-durability hulls. f1's warship era ends t5. f0, f2 and f4 lose theirs
   by t9 the same way; no yard relays a sloop until t46.
2. **The relaid warships never come home.** Three sloops are laid all age
   (t8, t46, t55). Each sails out to a raid station and **holds** there
   (`AiNavalStation.raid_order`'s `{"hold": true}` on a hostile coast) for
   the rest of the run: f0's run-1 warship is afloat t2..t201 and files one
   order in 200 turns. A warship at sea is `pursue`'s subject, never
   `sortie`'s — and a warship that never docks can never defend its seat.
3. **No hostile is ever beside a seat.** Across both runs there is not one
   turn where two hostile crowns hold warships simultaneously (0 of 400
   crown-turns), and the probe's home-fleet reads show the only
   warship-in-port-with-war reads held at **"garrison, water clear"** —
   the seat's water had no hostile in it either.

The probe's at-sea census (current main with #1355/#1356 landed):
34 warship-turns at sea in the opening years, then **zero warships afloat
t25..t24** for the rest of the age; the one hull that relays holds a raid
station for 150+ turns. The trace's own yard rows agree: 3 warships laid,
0 broken up, 1 battle sinking, and 106 "Insufficient materials" refusals —
the chest fills but the cloth and timber never do, because the
muster's fabric row eats the same wool the hull needs.

## Proof

### The batch gate (acceptance)

On the branch that carries #1355 and #1356, the batch runs its cap but the
checklist still reads:

```
never  navy.sortie   sortie   0   0/6   —
ai_vs_ai: coverage: navy.sortie was never exercised in 2 run(s)
```

with `navy.pursue` 19 (6/6, t2..t103), `navy.home` 2 (t53..t54),
`navy.launch` 8 (4/6, t8..t111). The one naval despatch in 400 crown-turns:
*Portugal withdraws from the Mar de Chiloé — England holds the zone; England
loses 2 ships (Sovereign, Swiftsure) — 8.8 strength to 10.7.*

### Why the gate is honest

`navy.sortie` is `major: true` in the coverage plan, so a bare zero fails the
batch. The fix must make the state reachable — a court that relays warships
and rotates them home — not reclassify the row.
