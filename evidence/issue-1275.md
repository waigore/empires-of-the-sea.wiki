# Evidence — issue #1275

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1275
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1311 and
  https://github.com/waigore/empires-of-the-sea/pull/1313 (both merged)
- Platform(s) exercised: headless desktop (`godot --headless`, Godot 4.7.2, Linux)

## Expected

A court stopped past the escalation bar resumes its yard chest once the line
is no longer due, and lays a hull (ships or warships rise), with the trace
naming the resumed bank.

## Actual (before)

`navy_chest`'s yield valve dropped its line-due gate in the #893 rewrite, so
the hull chest released whenever the purse was short — the freed purse funds
no other chest, the yard is never reached, and the court stays fleetless.
On seed 1500 / Standard / 200 (`--ai=full`): Spain's row read `blocked
(the yard is out of reach …)` for 101 sampled turns, Portugal's for 153;
Spain, Portugal and England all ended with 0 ships and 0 warships.

## After

The yield reads the #603 sentence again: the chest stands down past the bar
while **a line is due** — the hull chest then pins the purse the muster's
material row needs — and the chest resumes as published once the line is no
longer due (the fill the stand-down freed has closed the muster) or once the
shortfall starts shrinking (the stall's own low-water read,
`AiDeferral.low_water_for`, so a fill the court is winning never counts as a
stall). The trace's blocked naming rides the same valve: a line no longer due
names the bank again, the frozen stall its history.

## Logs

- Full-AI probe on the merged tree, seed 1500 / Standard / 200 turns,
  `--ai=full` — France (the issue's heaviest staller) on the per-turn trace:
  - t155–160: the line due (muster row filling 431 → 2,171 of 2,200), the
    yard's blocked naming stands.
  - t161: the line closes, the valve releases — `navy.build u90 treasury
    621/5500 deferred`: the resumed bank, named.
  - t161+ the purse banks toward the hull again (reserve 5,500, goal earn).
  The blocked row's count falls from the issue's permanent 101–153 to a
  bounded stretch that ends at the line closing.
- `tests/test_ai_rules.gd`: 794/794 pass —
  `test_the_yard_chest_resumes_when_the_line_closes` walks the valve both
  ways (a stalled fill behind a due line yields, the closed line banks
  again, a shrinking shortfall keeps the chest reachable) and the naming
  case walks both sides of the trace row.
- ai-bench on the PR surface: score **4,055.79** ≥ baseline 1,904.52,
  funded 50.73 ≥ floor 49 — bound to the branch's AI surface.

## Wiki follow-ups

None — the wiki's re-route sentence already reads "the cash floor and the
reachable hull chest remain"; the code now matches it.
