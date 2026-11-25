# Evidence — issue #1520

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1520
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1523 (the fix),
  https://github.com/waigore/empires-of-the-sea/pull/1524 (two more seeds in the
  suite)
- Platform(s) exercised: headless Godot 4.7.2 on Linux, Standard New World chart
  (84×58), eight seeds

## Expected

Per [resource-terrain-region-rules](resource-terrain-region-rules) and the
issue's acceptance list, a Standard New World chart keeps forest ≤ ~15% of land
at hardwood:scrub ≈ 1:4, leaves the forest guarantee outside the 30% share and
the multi-region cap, splits its open ground 60:40 money-makers : ore, and
averages ≥ 120 cash-crop and ≥ 100 rich tiles with ≥ 2 money-makers in every
province.

## Proof

### Seeds

`godot --headless --path . --script res://tools/nw_seed_audit.gd`

```text
seed   land  forest  hardwood  open30  ore40  crops  riches  barren
  160  1762    14.0%     19.8%   30.1%  40.0%    172     146       0
    1  1326    14.0%     19.9%   30.6%  39.2%    119     128       0
   42  1703    14.0%     20.2%   30.1%  39.8%    159     150       0
  777  1316    13.8%     20.3%   30.6%  39.2%    113     132       0
 1500  1588    14.0%     19.8%   30.4%  39.3%    149     144       0
 2024  1428    14.0%     20.0%   30.5%  39.3%    122     142       0
31415  1205    14.0%     20.1%   30.6%  39.3%    101     123       0
99991  1518    13.9%     20.4%   30.5%  39.3%    144     137       0
mean                                       135.0    137.8       0
```

Columns: `land` = land tiles; `forest` = forest share of land; `hardwood` =
hardwood share of forest; `open30` = resource rows on open land ÷ land; `ore40`
= `both`-scope (ore) share of the open rows; `crops` = sugarCane + tobacco +
cotton rows; `riches` = gold + silver + gems + diamonds + spices rows; `barren` =
provinces holding fewer than two money-maker rows.

### The audit before the fix (same eight seeds, same chart size)

```text
timber + furs ≈ 88% of placed rows · riches ≈ 5.5% · crops ≈ 3.8%
forest ≈ 28% of land, hardwood:scrub ≈ 1:1.6
both-share of the plot ≈ 67%; seeds 777, 2024, 99991 placed no open-ground crop or rich
```

### Suite

```
gd-tools test tests/test_generated_world_rules.gd
263 passed  · test_standard_new_world_seeds_fund_the_colonies: shared census
             chart (seed 160) + freshly generated seeds 42 and 777
```

The case asserts the forest share, the hardwood split, the open-ground carrying
share, the 60:40 split, the per-province floor and the land-scaled money floor on
three distinct Standard charts, and the cash-crop and rich **averages** across
them. The eight-seed sweep lives in `tools/nw_seed_audit.gd` (the
table above) so the tier-1 suite stays inside its 5 min budget.

## Notes

- Wiki follow-ups for the issue are done on the same push:
  [resource-terrain-region-rules](resource-terrain-region-rules) § Placement
  rate (rewritten), § Forest terrain split (generated charts), § Multi-region
  resource cap (forest outside, New World's 60:40), § Acceptance criteria;
  [tile-map-and-generation](tile-map-and-generation) § Terrain by region;
  [DR-20261125-10](dr-20261125-10), the index and the changelog.
- Only the generator's New World paint and seeding pass moved. No order, price,
  gate, turn, phase or save key changes; the Old World's chart, its 30% share and
  its 30% cap stand.
