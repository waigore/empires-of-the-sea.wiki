# Evidence — issue #1429

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1429
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1482 (open — stacked on [#1481](https://github.com/waigore/empires-of-the-sea/pull/1481))
- Platform(s) exercised: desktop macOS, headless drives (`tools/ai_vs_ai.gd`)

## Expected

A court that holds overseas ground and a mustering crew sends its second
voyage within a few turns; an overseas estate yields and the cargo appears in
the home stockpile; no regression (bench ≥ baseline).

## Proof

### Second voyage, seeds 1500 + 1501 (both fixes, 100 turns, `--ai=full`)

Before the fix: `CivilianMuster.muster_port` read `(-1, -1)` from turn 7 on and
`has_free_squadron` `false` every turn after — the one hull rode off with the
crossing force the turn after the Explorer's voyage, and the second voyage
never sailed.

After the fix (turn-trace events):

```text
seed 1500  t3 United Provinces's Explorer boards at Ámsterdam
           t6 United Provinces's Merchant boards at Ámsterdam   ← second voyage
           t9 United Provinces's Merchant lands at Tenochtitlan
          t94 Portugal musters a Merchant → t95 boards → t99 lands at Cumaná
seed 1501  t6 United Provinces's Merchant boards → t11 lands at Tikal
          t96 France musters a Merchant → t97 boards → t101 lands at Tizatlán
```

United Provinces sails its second voyage **3 turns** after the Explorer lands,
on both seeds. Portugal and France follow once their crew hire clears the
bank. `voyage` actions: 39 / 50 across the two 100-turn runs (the 200-turn
pre-fix baseline read 39).

### The port-and-cargo leg (not yet met)

No overseas port rises within the 100-turn window and no New World raw appears
in a home market staging (no sugar, tobacco or furs in `flow.staged`). The
gate is the crew-hire bank: `the bank holds the purse: no spare crew` fires
81–90 times per court, and the money chain (#603 re-route, the banked-ladder
burn) named on #1432 and #1384 keeps every purse under the hire. The Engineer
voyage that roots the port is the third in the chain and never funds.

### Bench (no regression)

`hills eval . -H ai-bench --current` (working tree, both fixes): score
**1,031.47** ≥ the 1,012.81 baseline cited on #1383; funded 73.58 ≥ floor 49;
provinces 7, forces 9, resolved 200 turns.

### Tests

`tests/test_a_ai_rules.gd`: 840 pass — new
`test_a_waiting_muster_keeps_the_squadron_for_the_voyage` (the muster waits,
no crossing army detaches, no boarding is picked; an expedition already afloat
still crosses).

## Notes

- Acceptance 1 met for the courts whose purse allows the crew (UP: within a
  few turns on both seeds); the chain's later voyages wait on the crew-hire
  bank, named above.
- Acceptances 2 (cargo home) and #1422's port check stay open with the money
  chain; the issue stays `todo` until then.
- Acceptance 3 (bench ≥ baseline) met on the working-tree eval.
