# Evidence — issue #752

- Issue: https://github.com/waigore/empires-of-the-sea/issues/752
  (stacked on #750 — same PR: https://github.com/waigore/empires-of-the-sea/pull/760;
  the review gap on the break price closed in
  https://github.com/waigore/empires-of-the-sea/pull/774)
- Wiki: [DR-20261115-19](../dr-20261115-19),
  [diplomacy](../diplomacy) § GP AI policy (war desire agenda factor,
  planner selection — "a blocked war is a break, not a stall", peaceful
  offers — the pact as a lock, Join Empire priced by the answer),
  [diplomacy-planner](../diplomacy-planner) § Treaties, not stalls.
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2 (full unit
  suite + e2e smoke + a 60-turn full-AI observer run, seed 1500,
  Standard). The AI is shared headless logic — desktop and mobile run
  the same pass.

## Expected (the acceptance clauses)

1. Under active NAP or Alliance, AI never emits `Declare War` on that
   pair; when desire warrants war it emits Break NAP (or Break Alliance
   only when keeping NAP).
2. After AI Break NAP, next eligible turn can Declare War on that pair
   (one-turn lock + existing war cooldown respected).
3. AI does not offer Alliance without NAP; values NAP as peace lock
   when desire is low.
4. AI Join Empire offer/accept follows #750 (always offerable when
   otherwise legal; accept only near-defeat or large power gap).
5. Betray / CTA interactions do not leave the AI stuck on illegal war.
6. Unit tests + turn-trace coverage; desktop/mobile via shared AI.
7. Wiki AI / diplomacy planner notes updated.

## Proof

### Logs (unit suites — `gd-tools test`, all green)

```text
test_ai_campaign_rules 135 passed — includes:
  test_a_pacted_rival_breaks_the_pact_instead_of_the_illegal_war (clause 1)
  test_after_the_break_the_next_turn_declares_the_war   (clause 2)
  test_the_pact_break_keeps_the_peaceful_slot_in_the_60_to_70_desire_band
      (clause 1 at the low end of the band; below)
  test_a_pacted_rival_with_an_alliance_breaks_the_pact_once (clause 1:
      single Break NAP preferred over Break Alliance + Break NAP)
  test_join_empire_is_scored_by_the_targets_answer      (clause 4:
      doomed rung stands down, accept-likely rung carries +30)
  test_friendly_relations_block_war_even_when_desire_is_high (clause 3:
      the pact gate, and the Allied band takes the treaty)
  test_every_court_menu_order_has_a_rival_policy / break_nap has a path
      to the human court (one-sided act)                 (clause 6)
test_diplomacy_rules — CTA pact pricing:
  test_an_ally_holding_a_pact_with_the_aggressor_joins_only_warm (clause 5)
test_ai_rules / test_ai_planner_rules / test_ai_economy_rules: passed
full suite: 3782 passed, 0 failed; e2e smoke: all asserts passed
```

### The 60–70 desire band (the review gap, closed in #774)

The review asked for one price everywhere and coverage of the band where the
retired `− 35` cut could lose the peaceful slot. On `main` the price is the
published `warDesireScore − 10`, in code (`BREAK_NAP_UTILITY_COST = 10`,
`scripts/ai/ai_diplomacy_offers.gd`) and on every page that publishes it
(diplomacy § GP AI policy, diplomacy-planner § Treaties, not stalls,
DR-20261115-19). The band test pins it:

- desire 65 (even powers, cold standing), pact standing, one order per turn:
  the break scores 55 and outranks **every** other legal peaceful candidate, so
  the court breaks and declares on the next turn.
- Red proof: with the retired 35 price the same case fails
  (`actual: 30, expected: 55`) — a dearer cut leaves the break behind the
  remaining peaceful orders, which is exactly the stall the review named.

```text
# shipped price (10)
[OK] All 135 test(s) passed.

# retired price (35), same tree
test_the_pact_break_keeps_the_peaceful_slot_in_the_60_to_70_desire_band:
  assert_eq actual "30" expected "55" (the published break price)
2 failed, 133 passed, 0 skipped
```

### The full-AI run (seed 1500, Standard, 60 turns)

Trace and break→war lines are in
[evidence/issue-750](issue-750) (shared run): pacts signed from turn 2,
breaks from turn 8, and each break followed by its declaration on a
later turn — France broke its pact with Portugal (t12) and declared t13;
Spain broke with Portugal (t13) → declared t14; Spain broke with England
(t22) → declared t23; England broke with Sweden (t24) → declared t26.
No court ever declares on the turn it breaks — the lock holds, and no
turn trace row shows a court stalled: every blocked war turned into a
break, an overture or a different act under the `treaty` action key.

## Notes

- Clause 6: the planner's turn-trace candidates carry the block reasons
  (`A non-aggression pact binds us; break it before war.`) and the break
  is counted under the panel's `treaty` action key
  (`AiDiplomacyTrace.key`), so the observer explains the lifecycle
  without new plumbing.
- Clause 7: the wiki AI notes are in the PR's wiki push (links above).
