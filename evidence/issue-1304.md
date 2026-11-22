# Evidence — issue #1304

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1304
- PRs: [#1330](https://github.com/waigore/empires-of-the-sea/pull/1330) (merged 2026-11-22, squash `ad3d7dc6`)
- Platform(s) exercised: macOS arm64, Godot 4.7.2. Headless probe and windowed
  screenshots of the reported campaign (Standard, seed 1500, Spain, advanced
  start turn 100, Madrid). Suites `test_ledgers`, `test_map_play_pick_prose`,
  `test_civilian_turn_rules`, `test_panel_parts_rules` (888 tests, green);
  patch coverage 98% (gate 80%); `arch-lint` OK.

## Expected

From the issue:

- The counsel line never repeats an identical clause.
- A prospecting crew's clause names its ground (province or tile), or the
  identical clauses are counted.

## Proof

### Before (the patched tree's probe on the old code)

The probe puts Explorers on Madrid's two unsurveyed mineral tiles, so the court's
own civilian pass books prospects for them. Madrid held two such tiles, so the
probe seeds two crews; both clauses read the same:

```text
prospect line:  the court would put its Explorer to prospect this tile and its
                Explorer to prospect this tile this turn
people line:    The court would put its Rail Builder to lay a railroad at Salamanca,
                its Explorer to march toward Madrid, its Explorer to march toward
                Madrid and 15 more this turn.
```

The two identical march clauses show the same class of repeat on an order other
than a prospect.

### After

```text
prospect line:  the court would put its Explorer to prospect the ground at Madrid
                (26, 35) and its Explorer to prospect the ground at Madrid (26, 36)
                this turn
people line:    The court would put its Rail Builder to lay a railroad at Salamanca,
                its Explorer to march toward Madrid, its Explorer to prospect the
                ground at Madrid (26, 35) and 15 more this turn.
```

A prospect now names its tile, so two crews on one province read apart. An order
the line already names is printed once; the crews behind it are counted in the
`and N more` tail.

### Screenshots

THE CROWN'S PEOPLE, with the fixed gold line (staged Madrid prospects):

![The crown's people counsel names the prospect ground](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/issue-1304-people.png)

The Madrid province sheet, built from the same picks:

![Madrid province counsel](https://raw.githubusercontent.com/wiki/waigore/empires-of-the-sea/evidence/issue-1304-province.png)

### Tests

```text
[x] test_ledgers ......... names the ground and never repeats a clause;
                           province line names the tile alone
[x] test_map_play_pick_prose  repeat collapse and the counted tail
[x] impact set (4 suites)  888 passed, 0 failed
[x] patch coverage         44/45 changed lines = 98% (gate 80%)
[x] arch-lint              OK
```

## Notes

The fix is wording only: a reading still orders nothing and spends nothing
(REQ-P5-06), and the line still names at most three clauses before it counts the
rest (REQ-P5-07). The wiki rules are silent on the counsel; this follows the
crew sheet's own per-tile prospect order (`civilian-units`).
