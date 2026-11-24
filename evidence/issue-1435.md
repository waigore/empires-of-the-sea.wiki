# evidence/issue-1435

**Issue:** #1435 — ledger rows print `1 units gathered`, `8 farm` and
`1 provinces posted`.
**Expected:** a count of one takes a singular noun and a count of many takes a
plural, on the province row, its kinds line and the civilians head — the same
copy bar the dossiers keep (RUB-P1-08).
**Platforms:** headless Godot 4.7.2 on macOS (the desktop drive and the test
suites; no layout, touch target or save field moves).

## Fix

[#1437](https://github.com/waigore/empires-of-the-sea/pull/1437) — every count
line reads the shared ending `MoneyText.plural` (and `MoneyText.counted` for a
counted noun) instead of a private ternary, so the realm row, the kinds line and
the civilians head all follow one bar. The kinds line keeps one local rule: a
farm counts estates and takes a plural, while timber, ore and riches stay mass
nouns (`12 timber`). No rule, price, gate, yield, order, AI decision or save key
moves.

## Proof

The issue's own drive, run on merged `main` (`3a1c02a6`), seed 1500 / Standard,
20 turns:

```
godot --headless --path . --script res://playtests/playtest_standard_campaign.gd \
  -- --turns=20 --seed=1500
```

`[civilians ledger]` head, one province posted:

```text
Old World 3  ·  New World 0  ·  1 province posted
```

`[provinces ledger]` rows, the count of many and the kinds plural:

```text
8 units gathered · 400 ducats at today's sell · 8 farms
9 units gathered · 132 ducats at today's sell · 9 farms
2 units gathered · 26 ducats at today's sell · 2 farms
```

The count of one, on the same sheet three turns later:

```text
1 unit gathered · 18 ducats at today's sell · 1 farm
```

Every mass kind keeps its word in the same run: `3 units gathered · 27 ducats at
today's sell · 3 timber`.

Before, on the reported commit `5c747b07`, the same three lines read
`1 units gathered … 1 farm`, `8 farm` and `1 provinces posted`.

### Suites

`test_ledgers` (the realm row and the civilians head at one, eight and two),
`test_auto_mode` and `test_market_economy_rules` (the seat's log and the auction
chips the same ending now covers) — 279 tests, 0 failed on merged `main`.

## Notes

- Acceptance met: one reads in the singular and above one in the plural on the
  province row, its kinds line and the civilians head.
- The shared helper the issue asked for exists: `MoneyText.plural` (the ending)
  and `MoneyText.counted` (a count and its noun), so the next count line cannot
  print `8 farm`.
