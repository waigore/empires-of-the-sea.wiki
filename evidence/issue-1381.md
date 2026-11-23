# Evidence — issue #1381

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1381
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1398 and
  https://github.com/waigore/empires-of-the-sea/pull/1404 (merged, no conquest) ·
  this pass: https://github.com/waigore/empires-of-the-sea/pull/1419
- Design record: [DR-20261123-19](dr-20261123-19)
- Platform(s) exercised: headless drives (`tools/ai_vs_ai.gd`, 200 turns,
  Standard, seed 1500, `--ai=full --historical`), desktop, and the ai-bench
  evaluator (subject vs the hill's frozen baselines vs randoms)

## Expected

From the issue:

1. A Great Power without the bar banks toward a chest that pays a wall-crossing
   host, then takes an Old World walled province in a 200-turn ai-vs-ai run.
2. The fort ladder (`FortRules`) is unchanged; all change is on the AI surface.

## What the previous pass left (main @ 6735c528)

- The storm chest was held as a **floor** every muster had to leave untouched:
  24,200 ducats at peace, 14,200 at war. The batch raised **no regiment at all**
  in 200 turns (`army.muster` never exercised — a coverage failure).
- Every court stood at its opening 5 regiments / **21 strength** all age.
- Only a war raised the muster target, so a court banked a host it never stood up.
- The gate priced every empty walled province at the **top** of the emplaced
  line (siege guns: a Wood wall's 59), while the resolver storms with the
  **defender's** own line (a Minor Nation's Royal battery is 51).

## What this pass changed (DR-20261123-19)

- The wall's host now rides the muster target **at peace as at war**
  (`AiArmyReinforceHost.target`), so the men a storm needs are standing before
  the declaration.
- The host is sized and raised on the **cheapest line** the techs open
  (`AiArmyReinforceLine.storm_line`) — the most strength per ducat — and the
  purse keeps the **next man**, not the whole host
  (`AiArmyReinforceChest.storm_line_hold`).
- The gate prices the **battery the holder mounts** (`AiStormGate.threshold`
  over `AiConfig.wall_techs`, the campaign's own tech table), the same read
  `ArmyStorm` resolves with. No table keeps the top.
- `FortRules` is byte-identical: the diff touches only `scripts/ai/` and
  `scripts/map/`.

## Proof

### The muster fires (acceptance 1, first half)

200-turn full-AI run, seed 1500, Standard, `--historical`, final standing:

```text
main @ 6735c528                     this pass (PR #1419)
Portugal  str 21  regs 5            Portugal  str 48  regs 8
Spain     str 21  regs 5            Spain     str 30  regs 8
France    str 21  regs 5            France    str 31  regs 8
England   str 21  regs 5            England   str 36  regs 8
United P. str 21  regs 5            United P. str 30  regs 8
Sweden    str 21  regs 5            Sweden    str 31  regs 8
army.muster: never exercised        army.muster: 18 orders, 6/6 crowns
coverage: 17 of 22, 2 major never   coverage: 19 of 22, 0 major never
Old World transfers: 0              Old World transfers: 0
```

Every crown now arms: three peasant levies at the open toward the wall's host,
then the rest of the age's musters as its purse allows. The batch closes clean on
the coverage gate where `main` failed it on `army.muster`.

### The gate prices the wall it will meet

`tests/test_ai_rules.gd::test_the_storm_gate_prices_the_battery_the_wall_mounts`:

```text
nine arquebusiers (54 strength) vs a Wood wall
  no tech table              refused   (the top of the ladder, 59)
  Minor Nation holder        admitted  (the Royal floor, 51)
  crown with siege guns      refused   (its own emplaced line, 59)
```

### `FortRules` untouched (acceptance 2)

```text
$ git diff --stat origin/main -- scripts/rules/
(empty)
```

### Tests

```text
test_ai_rules     823 tests, 822 passed (1 pre-existing env-only failure on this
                  host: test_a_court_read_back_hands_the_same_config, which
                  asserts the no-mainline fallback — this host materializes
                  scripts/ai_mainline/; CI never does)
test_ai_observer   53 passed
test_battle_rules 564 passed
arch-lint         OK (RUB-P3-01…05)
docs-lint         all 46 docs ≤ 500 words
```

### The bench

`reports/ai-bench/latest.json` (signed, bound to this tree):

```text
ai-bench: PASSED score=1103.18 (max) provinces=7 (max) forces=9 (max)
          funded_pct=72.09 (max)   baseline 1012.81, funded floor 49.0
```

### Acceptance 1, second half — still open

**Zero Old World province transfers in the 200-turn run.** The crowns' one field
army peaks inside the age at 30–48 total strength (Portugal's 48 at turn 199, at
peace), and the warring crowns sit at 30–36; the storm the resolver runs against
a Minor Nation's Wood wall needs more than 51 in one army. The economy, not the
gate, is the remaining wall:

- a crown's opening purse (14,000–22,000 ducats) buys three to five line
  regiments and is spent on crews, colonies and production inside the first
  ~25 turns;
- the measured net income (~170 ducats a turn) is consumed by the court's own
  upkeep, so no chest above a few thousand ducats fills in the age — the same
  reading [DR-20261123-17](dr-20261123-17) made for issue #1384.

Pricing the wall honestly (51, not 59) is what this pass could do without moving
a rule; funding a 51-strength host inside 200 turns is the economy surface issue
#1384 owns. Recorded here rather than flipping the acceptance line on a missing
conquest.

### What the next pass should know (measured after the merge)

Three probes on top of `2064be64`, each reverted:

1. **The bank is barely unreachable.** Holding the whole missing host as the
   reserve (13 levies × 2,000 = 26,200, so 28,200 to raise the first man),
   Portugal peaked at **27,512** ducats — 688 short — and raised nobody. The
   bank path needs the host priced at what the age can actually save.
2. **The purse has consumers that do not read the reserve.** The cargo yard laid
   a Carrack out of the chest at turn 4 (**−6,330**), and colonies, builds and
   the region's own crews take the rest; a court banking 26,200 still fell to
   ~2,000 by turn 14. Gating the cargo launch on the reserve (a probe) made
   England accumulate ~1,000 a turn, but the other consumers still drained it.
3. **The real ceiling is hands, not ducats.** With the merged one-man purse the
   crowns raise exactly **three levies** and stop: the free-hand pool sits at
   **2–3** all age, and the muster's labour floor holds `army.min_peasants` plus
   the workshop's recipe pair (3 hands, #1375). A 51-strength levy host needs
   ~14 more peasants than the court ever has.

A fourth probe (hands + the man) got furthest and was reverted anyway:

- **The hands can be grown, and the host follows.** Hiring the pool toward the
  host's missing men (`recruitment_orders(..., storm_host)`) plus holding the
  man's own price in the reserve gave **39 musters t2–t199**, Portugal at
  **57 strength / 17 regiments** (seed 1500), a 51-strength crown on seed 1501,
  and the first Old World storm the batch has ever thrown: *Portugal storms into
  Delft* (t153), where a Dutch relief column turned it into a field battle and a
  stand-off that cost Portugal nine regiments. **It regressed the bench** —
  score 1,103 → **936** (baseline 1,012.81), income 211 → 120 a turn, extraction
  43.6 → 2.9 — because a reserve one line higher puts the court back on `earn`
  and re-freezes the economy [DR-20261123-17](dr-20261123-17) just opened. The
  hands half alone is inert (the crowns still stop at three levies: the money
  gate holds them), so neither half shipped.

So the next pass should start at the population/workshop surface **and** the
`earn` stand-down's shape, not at the wall or the muster target — and check the
bench gate before believing a muster count.

## Notes

- The previous pass's note that "the peace-time muster target stays published" is
  superseded: the peace target now carries the wall's host.
- The previous pass's region-overwrite fix (PR #1404) stands unchanged.
