# Evidence — issue #665

- Issue: https://github.com/waigore/empires-of-the-sea/issues/665
- PR: https://github.com/waigore/empires-of-the-sea/pull/674 (merged)
- Platform(s) exercised: Linux x86_64, Godot 4.7.2 — headless chart render of the
  Old World. Presentation-only, shared desktop/mobile core (no platform code
  touched).

## Expected

Every province on the chart shows its name label, so the player can identify it
without opening the province sheet. On seed **383715** that includes the
sub-floor provinces Málaga (22 tiles) and Zaragoza (23 tiles), which the old
26-tile floor dropped.

## Proof

### Screenshots

Seed 383715, Old World, Iberian pocket. Before: Madrid, Segovia, Burgos,
Valencia and Cuenca are labelled; the pocket west of Madrid carries no name at
all.

![before](images/issue-665-before.png)

After: Málaga and Zaragoza print at the pocket size (15 px), inside their own
borders, with no collision against a neighbour's name or a terrain mark.

![after](images/issue-665-after.png)

### Logs

Plan dump for seed 383715, Old World (headless):

```text
provinces=60 named=60
pocket Génova     area=19 size=15
pocket Cracovia   area=25 size=15
pocket Zaragoza   area=23 size=15
pocket Málaga     area=22 size=15
```

Tier-1 affected suites:

```text
1266 passed, 0 skipped  (tests/test_map_screen.gd re-run alone: 42 passed)
gd-tools coverage diff --patch --base origin/main
scripts/map/map_canvas_plan.gd  4/4 (100%)
scripts/map/resource_lens.gd    1/1 (100%)
Patch coverage gate: PASS (100% vs 80% required)
```

## Notes

- `MapCanvasPlan` gains `NAME_ROOM` (26), `NAME_SIZE` (22) and
  `POCKET_NAME_SIZE` (15): the name is placed on the same anchor and keeps the
  same town clearance, only the type shrinks.
- A pocket name does not reserve the scatter's clearing band. A 60-province
  pocket chart would otherwise blanket its land in type and lose the terrain
  stamps; the parchment halo keeps a 15 px name readable over them.
- `ResourceSurvey` drops its now-constant `labelled` flag; `ResourceLens`
  always drops its plate below the name, so the smaller names are not covered.
- `tests/test_map_canvas.gd` asserts every province is named, that the name
  chart carries both type sizes, and that a name still steps aside for its town.
- The wiki carries no rule requiring a minimum province area for a chart name,
  so no rules page needed a change.
