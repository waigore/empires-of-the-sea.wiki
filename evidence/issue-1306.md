# Evidence — issue #1306

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1306
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1318 (merged, squash `0d5a31ee`)
- Platform(s) exercised: desktop, Godot 4.7.2 on macOS 27.2 (arm64), 1400×1800 window

## Expected

At war, the capital's TRAIN CIVILIANS block must not claim the crown's own hire
is closed while `Train Explorer` stands live and priced. The war line says whose
order it reads, and a crown who presses `Train Explorer` at war gets the crew
the price promises.

## Actual (before)

The gold line above the craft rows read the court's own hire pass in the second
person, so it read as a rule on the crown's order:

    TRAIN CIVILIANS
    At war your hire order takes no new Explorer — the front's own crews keep hiring.
    [btn] Train Explorer · 1,000 cash + 2 paper

The rules hold no war gate on a hire at all (wiki: civilian-units § Training).

## Proof

### Screenshots

Before — seed 1500, Spain, at war with a neighbour, capital dossier open
(`godot --path . --resolution 1400x1800 -s tests/map_shot.gd -- frames=90
dossier=1 war=1`):

![the rail before the fix](images/issue-1306-before.png)

After — the same screen and the same setup on this PR:

![the rail after the fix](images/issue-1306-after.png)

The gold line now reads

    The court's own hire pass takes no new Explorer while it is at war — the front's own crews keep hiring.

and `Train Explorer · 1,000 cash + 2 paper` stays live under it. The reading is
the court's own pass, in the third person every other counsel line already uses
(`The court would lay a Sloop`, `The court would recruit 3 Peasants`).

### Logs

```
$ gd-tools test --timeout 240 --parallel 2 tests/test_civilian_turn_rules.gd
256 passed, 0 failed — [OK] All 256 test(s) passed.

$ gd-tools test --coverage --no-cache --timeout 300 --parallel 2 \
    tests/test_civilian_turn_rules.gd tests/test_a_map_screen.gd
422 passed, 0 failed — [OK] All 422 test(s) passed.

$ python3 tools/lint_docs_words.py    → All 45 docs ≤ 500 words.
$ python3 tools/lint_arch.py          → arch-lint OK (RUB-P3-01…05).
```

## Notes

- **Acceptance 1 — the line says whose order it reads.** Every sentence
  `MapPlayHirePick` words now names the court's own pass: `The court's own hire
  pass takes a Builder next — 1,000 cash + 2 paper.`, `The court's own taste
  takes an Explorer next — …`, `The court's own hire pass takes no new Explorer
  while it is at war — the front's own crews keep hiring.`, `The court's own
  hire pass takes no new crew while it banks the purse for its army.`, `The
  court's own hire pass takes a Rail Builder next, and waits on Early Steam
  Engine.`, `The court's own hire pass takes a Spy next, and the purse cannot
  cover 2,000 cash + 4 paper.` Tests assert no line says *your*.
- **Acceptance 2 — the press keeps its promise.** `test_a_map_screen`
  (`test_a_hire_ordered_at_war_musters_for_its_price`) declares war on the
  crown, selects the capital, reads the `Train Explorer` row's button as live,
  presses it, and asserts the crew musters for exactly the 1,000 cash + 2 paper
  its row prints.
- Wiki: [civilian-units](civilian-units) § Training now publishes the third-person
  line and says the press is untouched ([DR-20261122-15](dr-20261122-15)).
- Nothing is queued, paid or mustered by the reading; the pick's `kind`/`crew`/
  `gate`/`taste` fields, the `▸` mark and the bank gate's reading are unchanged.
- The screenshots and the quoted lines print prices in **cash**, the wording
  current when they were taken; issue #1305 / PR #1316 later re-words the same
  figures to ducats. The hire line's own words are what this issue changes, and
  they read the same either way.
