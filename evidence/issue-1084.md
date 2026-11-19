# Evidence — issue #1084

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1084
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1087 (merged)
- Platform(s) exercised: macOS desktop (Godot 4.7.2, Metal, 1280 × 720) and a
  headless playtest drive

## Expected

- The hover tooltip's terrain name always matches the tile under the cursor,
  even when the pointer stays inside one province.
- The province Terrain row names the dominant (combat) ground as the main type
  and also names the second-most common terrain.
- Every name stays on the wiki's title-case list.

## Proof

### The hover follows the tile

One province (Bilbao), two tiles side by side, one hover each. The pointer
stands on the tile, so the tooltip sits where a player reads it.

![Bilbao, plains tile — the tooltip reads "Bilbao · Plains · Spain"](images/issue-1084-hover-plains.png)

Same shot, tooltip enlarged:

![Zoom: Bilbao · Plains · Spain](images/issue-1084-hover-plains-zoom.png)

Moving one tile east (hills) with no change of province:

![Bilbao, hills tile — the tooltip reads "Bilbao · Hills · Spain"](images/issue-1084-hover-hills.png)

![Zoom: Bilbao · Hills · Spain](images/issue-1084-hover-hills-zoom.png)

### The sheet names both grounds

The same province opened: Terrain reads `Plains (main) · also Hills`.

![Bilbao's sheet: Terrain — Plains (main) · also Hills](images/issue-1084-sheet.png)

![Zoom: the sheet's Terrain row](images/issue-1084-sheet-zoom.png)

### Logs

The capture drive's own readings:

```text
capture: tile (18, 28) reads [Bilbao  ·  Plains  ·  Spain]
capture: tile (19, 28) reads [Bilbao  ·  Hills  ·  Spain]
capture: Bilbao Terrain row reads [Plains (main) · also Hills]
```

`godot --headless --path . --script res://playtests/playtest_terrain_ground.gd`
— five charts, 300 provinces, exit 0:

```text
playtest: seed 1500 — Spain, 60 provinces
playtest: 0 of 60 provinces read differently than they fight
playtest:   ok: Old World's chart: every Terrain row names the ground its battle uses, then the runner-up
playtest: e.g. Bilbao reads [Plains (main) · also Hills]
playtest: 0 of 60 provinces read differently than they fight
playtest: e.g. Génova reads [Hills (main) · also Plains]
playtest: 0 of 60 provinces read differently than they fight
playtest: e.g. Génova reads [Plains (main) · also Hardwood Forest]
playtest: 0 of 60 provinces read differently than they fight
playtest: e.g. Venecia reads [Mountain (main) · also Hills]
playtest: 0 of 60 provinces read differently than they fight
playtest: e.g. Córdoba reads [Plains (main) · also Hills]
```

The 9 impacted suites: 1951 passed (`gd-tools test --coverage`), patch coverage
96% against the 80% gate.

## Notes

- The drive counts each province's terrains itself and compares the row with
  `ArmyModifiers.terrain_for` (the ground Combat fights on) and with the
  runner-up, so a sheet that names ground the battle would not use fails it.
- Wiki follow-up is done: [resource-terrain-region-rules](resource-terrain-region-rules)
  § Player-facing terrain display names gains § Which ground a surface names,
  [combat](combat) § Modifiers links it, and [DR-20261119-15](dr-20261119-15)
  records the call.
