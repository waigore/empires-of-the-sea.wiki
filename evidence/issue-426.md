# Evidence — issue #426

- Issue: https://github.com/waigore/empires-of-the-sea/issues/426
- PRs: https://github.com/waigore/empires-of-the-sea/pull/431
- Platform(s) exercised: macOS arm64, Godot 4.7.2 headless (the shared desktop/mobile
  core path — no platform code touched).

## Expected

Only genuine, newly resolved war declarations for the closed turn are announced —
once — and only in the channels that should carry them: the consent banner when
the crown must answer, the Gazette World / Our court / Courts of interest pages
from the recorded `warDeclared` events, and the spy despatch only for shadowed
courts whose act actually resolved.

## Proof

### Reproduced before the fix

Drive: normal campaign (seed 1500, Spain), one spy seated on every rival Great
Power so every digest fires, six presses of End Turn, each consent prompt
answered the way a player would. One press:

```text
--- turn 1 -> 2 ---
  toast: England declares war on Austria.            <- rival pass
  toast: France declares war on Austria.             <- rival pass
  toast: Portugal proposes the Non-Aggression Pact.
  toast: Turn 2 — 1502. The market cleared: 1 order carried.
  toast: Spy report — England: England declares war on Austria.       <- same war again
  toast: Spy report — France: France declares war on Austria.         <- same war again
  toast: Spy report — Portugal: Portugal proposes a treaty to Spain.  <- act rewording
  toast: Spy report — United Provinces: United Provinces proposes a treaty to England.
  trace: England declare_war -> ok=true msg=England declares war on Austria.
  trace: United Provinces overture -> ok=true msg=England accepts the Non-Aggression Pact.
```

Two defects are visible: the declaration is told twice in the same press, and the
digest's "proposes a treaty" is invented from the *planned* action — the rules
resolved that overture as an acceptance, and every one-sided act (aid, subsidy,
boycott, break) read the same way.

### After the fix

Same drive, same seed, same spies:

```text
--- turn 1 -> 2 ---
  toast: Portugal proposes the Non-Aggression Pact.
  toast: England accepts the Non-Aggression Pact.
  toast: Turn 2 — 1502. The market cleared: 1 order carried.
  toast: Spy report — England: England declares war on Austria.
  toast: Spy report — France: France declares war on Austria.
  toast: Spy report — Portugal: Portugal sends an envoy to Spain.
  toast: Spy report — United Provinces: United Provinces sends an envoy to England.
  toast: Spy report — Sweden: Sweden sends an envoy to Portugal.
  gazette[WORLD]: The gauntlet passes between England and Austria; war is
                  proclaimed, and no merchant sail is safe between them.
  gazette[WORLD]: The gauntlet passes between France and Austria; war is
                  proclaimed, and no merchant sail is safe between them.
```

### Counted over six presses

| Channel | Before | After |
|---------|--------|-------|
| Toast lines saying "declares war" | 16 | 4 |
| — from the rival pass | 12 | 0 |
| — from a spy's court report (shadowed court) | 4 | 4 |
| Gazette World items for those wars | — | 12 (2 per press, one per declaration) |

Every declaration is still told: the sheet narrates all twelve, and the crown's
spy reports the four it could see. Nothing is announced twice in one press, and
no line is invented from a plan the rules did not apply.

### Refused orders

`MapPlaySpies` and `AiTurnLog` now read `result.ok`, so an order the rules
refused produces no line and no "war declared" count. Covered by
`test_a_refused_act_is_not_reported` and
`test_a_refused_order_is_not_a_declaration_in_the_turn_log`.

## Tests

```text
tests (tier 1, 11 impacted suites)   1039 passed, 0 failed   47.95 s
patch coverage                       42/48 lines            88% (gate 80%)
e2e smoke                            all asserts passed      5.2 s
tools/lint_arch.py                   OK (RUB-P3-01…05)
```

New cases: `test_a_rival_war_on_a_third_court_is_left_to_the_gazette`,
`test_a_declaration_on_the_crown_is_told_at_once`,
`test_a_refused_order_is_not_a_declaration_in_the_turn_log`,
`test_a_refused_act_is_not_reported`,
`test_peace_and_acts_read_as_they_resolved`.

## Notes

- Rule, save shape, copy keys, masking and the consent prompts are unchanged; a
  declaration on the crown is still toasted at once and the banner still opens
  once, and the `warDeclared` record still drives the Gazette and the chronicle.
- Wiki alignment: [the-gazette](https://github.com/waigore/empires-of-the-sea/wiki/the-gazette)
  § Not the Gazette (an event *may* appear as a toast; the sheet always narrates
  it) and [civilian-units](https://github.com/waigore/empires-of-the-sea/wiki/civilian-units)
  § Spy (5) (the digest reports the shadowed court's acts — PlayerView-safe).
- The drive is a temporary probe script (not committed): it opens the real
  campaign through `tests/playtest_launch.gd`, seats spies on rival land, prints
  the toast lane, the Gazette's war items and the AI trace after each press.
