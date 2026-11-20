# Resource–Terrain–Region Rules

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Table

| Resource | Region | Terrain types | Default market price |
|----------|--------|---------------|----------------------|
| grain | OW only | plains | 50 |
| meat | OW only | plains | 45 |
| wool | OW only | hills | 40 |
| horses | OW only | plains | 60 |
| timber | both | hardwoodForest, scrubForest | 30 |
| iron | both | hills, mountain | 80 |
| copper | both | hills, mountain | 70 |
| tin | both | swamp | 75 |
| coal | both | hills, mountain | 90 |
| sugarCane | NW only | plains | 35 |
| tobacco | NW only | plains | 40 |
| cotton | NW only | plains | 45 |
| furs | NW only | hardwoodForest | 55 |
| spices | NW only | plains | 50 |
| silver | NW only | hills | 100 |
| gold | NW only | mountain | 166 |
| gems | NW only | mountain | 250 |
| diamonds | NW only | desert | 500 |

Spawn weight = 1 / default market price (higher price = rarer).

## Placement rate

A resource stands on **30% of a region's land tiles**
([DR-20261115-16](dr-20261115-16)); the share is measured per region over land
cells (ocean and coastal waters excluded) and rounds to the nearest tile.

- **The forest guarantee comes first and is not charged to the share.** Every
  hardwood and scrub cell always carries a resource (§ Forest terrain split);
  what the forests leave of the 30% is then spread over the open ground.
- **Each province takes a slice** of that remainder in proportion to the
  resource-legal open tiles it holds (largest-remainder split, ties to the lower
  province id), so a province of plains and hills carries several resource tiles
  instead of a fixed one to three.
- **The row is still the published weight:** a tile draws among the rows its
  terrain and region allow with weight `1 / default market price`. Land no row
  may stand on (an Old World desert, which has no Old World-only row) carries
  nothing and does not count toward the share.
- **The multi-region cap applies as the open ground is filled** (§ Multi-region
  resource cap), so once `both`-scope rows hold their 30% a tile offering a
  region-exclusive row takes it.

**Prospect-required (per Imperialism II):** iron, copper, tin, coal, silver, gold, gems, diamonds. These minerals must be prospected by an Explorer before extraction. All others (grain, meat, wool, horses, timber, sugarCane, tobacco, cotton, furs, spices) are known from terrain when tile is revealed. See [fog-and-exploration](fog-and-exploration).

---

## Forest terrain split (hardwood vs scrub)

The generic `forest` terrain is split into two distinct terrain types
(`TerrainType.forest` is removed entirely; no save back-compat). See issue #3573.

- **hardwoodForest** — high-quality timber, rarer. Hosts `timber` (both regions)
  and `furs` (New World only). Combat: attacker ×0.9, defender ×1.5 (dense cover).
  Timber extraction follows the normal gathering-tech cap progression
  (`saw_mill`→2, `wind_saw_mill`→3, `circular_saw`→4).
- **scrubForest** — low-quality timber, common. Hosts `timber` only (both
  regions); never `furs`. Combat: attacker ×0.9, defender ×1.1 (same as the
  legacy forest). Timber extraction is hard-capped at **level 1** regardless of
  unlocked gathering tech.

**Map distribution weights** (`terrain_region_rules.dart`, both regions): total
forest weight is halved (legacy 3.0 → 1.5) at a 1:4 hardwood:scrub ratio
(`hardwoodForest` 0.3, `scrubForest` 1.2); the freed 1.5 weight is added to
`plains` (4.0 → 5.5).

**Guaranteed forest resource spawn:** every forest cell (hardwood or scrub)
always receives a resource (100%), overriding the global place probability.
Scrub → always `timber`; hardwood OW → always `timber`; hardwood NW → 70% `furs`
/ 30% `timber`. These guaranteed placements are excluded from the multi-region
cap accounting (mirroring the bootstrap-grain exclusion) and the 30% cap applies
only to non-forest cells.

---

## Player-facing terrain display names

Every surface that renders a terrain type to the player as a human-readable
name (map-visualization legend, region minimap legend, the province / sea-zone
detail overlay Tile and Economic terrain titles, and any in-app terrain
tooltip) MUST use the canonical **title-cased** display name. These names are
defined once in `terrainDisplayName(TerrainType)` (`game data package`,
mirroring the `shipTypeDisplayName` / `regimentTypeDisplayName` precedent) and
reused by every surface — no surface may show the raw enum `.name`, a
camelCase, or a lower-cased variant.

| TerrainType | Display name |
|-------------|--------------|
| plains | Plains |
| hardwoodForest | Hardwood Forest |
| scrubForest | Scrub Forest |
| hills | Hills |
| mountain | Mountain |
| swamp | Swamp |
| desert | Desert |

When a surface only has the persisted terrain **id string** (no resolved
`TerrainType`), the fallback transform spaces camelCase/underscore boundaries
and title-cases each word (`hardwoodForest` → `Hardwood Forest`), never
emitting `HardwoodForest` (no space) or a lower-cased variant.

### Which ground a surface names

A province holds several terrain types at once, so two surfaces read them
differently ([DR-20261119-15](dr-20261119-15)):

- **Chart hover tooltip:** names the terrain of the **tile under the cursor**
  and repaints whenever the pointer crosses into another ground inside the same
  province. It never keeps the terrain of the tile the pointer entered the
  province by.
- **Province sheet Terrain row:** names the **dominant** terrain — the ground
  the Combat phase fights on, ties falling to the lower terrain id — labelled as
  the main type, and names the **second-most common** terrain beside it:
  `Hardwood Forest (main) · also Scrub Forest`. A province of one ground
  throughout reads `All Plains`.
- **Defence reading (DR-20261120-11):** the military lens's slip, its hover line
  and the province sheet's defence line name the **dominant** terrain and what
  it buys a defender — `Hardwood Forest — shelters a defence`,
  `Plains — nothing to hold`. The words are derived from Combat's own
  `TERRAIN_DEFENCE` multiplier (≥ 1.25 *shelters*, ≥ 1.10 *favours*, above 1.0
  *edge*, plains *nothing to hold*), so the reading can never praise ground the
  battle would not favour. The lens's shield still reads the wall first, then
  the garrison: the ground is a reading, never a band.

Combat reads the dominant terrain only; the second type is a reading for the
player, not a second modifier. The defence reading re-uses that same pick and
changes no strength: a slip that reads `Garrison only` on hardwood still fights
the battle Combat would have resolved there.

---

## Multi-region resource cap (Pass 7)

On each map (oldWorld and newWorld), at most 30% of placed resources may be multi-region ("both") resources. The rest are reserved for region-exclusive resources. When the cap is reached and a land cell could receive either a "both" or a region-only resource, only region-only resources are eligible. When a cell can only receive "both" resources (e.g. Old World forest, mountain, swamp have no OW-only alternatives), place "both" regardless; the cap is applied only when a choice exists.

---

## Notes

- **Fish:** Water tiles only. Pass 7 assigns resources to land cells only. Fish is future scope (water-resource pass or separate handling).
- **Diamonds:** Spawn on desert terrain (New World only). Imperialism II Terrain and Development table.
- **Riches:** silver, gold, gems, diamonds, spices align with riches-to-treasury base prices (defined in ruleset config).

---

## Acceptance Criteria

- Given the active ruleset defines a resource–terrain–region table where each row specifies a resource id, a region scope (`OW only`, `NW only`, or `both`), a non-empty set of terrain types, and a default market price  
  When the System loads this table at game start  
  Then the System validates that each resource id is unique, that terrain types listed for each row are valid terrain types for the specified region, and that default prices are positive integers, rejecting the ruleset with a clear error if any of these conditions fail.

- Given a tile map for a region such as `oldWorld` with terrain types assigned to each land cell and the resource–terrain–region rules have been loaded successfully  
  When the System assigns resources to land tiles according to these rules  
  Then the System only assigns a resource to a tile if the tile’s region and terrain type match at least one table row for that resource, and it never places a resource on a tile whose region or terrain is not allowed by the table.

- Given a map for `oldWorld` and `newWorld` and a configured multi-region cap of 30% for resources whose region scope is `both`  
  When the System runs the resource placement pass that can choose between resources with scope `both` and resources with region-exclusive scope for a candidate tile  
  Then the System ensures that no more than 30% of all placed resources on that map are `both`-scope resources, and when the cap has been reached it only considers region-exclusive resources for tiles that have both options available.

- Given a land tile in the New World with desert terrain and no Old World-only resources that are legal on desert tiles in that region  
  When the System assigns resources to land tiles for the New World  
  Then the System may assign `diamonds` to that tile even if the multi-region cap for `both` resources has already been reached, because the cap is applied only when there is a choice between `both` and region-exclusive resources.

- Given a generated region on any seed
  When the System runs the resource placement pass
  Then the plot carries a resource on 30% of that region's land tiles (within two
  points either way), every hardwood and scrub cell carries a resource, no
  resource stands on a terrain or region the table forbids, and once `both`-scope
  rows hold 30% of the placed resources a tile that offers a region-exclusive row
  receives that row.

- Given the loaded resource–terrain rules after the forest split  
  When the System evaluates allowed terrains for `timber` and `furs`  
  Then `timber` is allowed on both `hardwoodForest` and `scrubForest`, `furs` is allowed on `hardwoodForest` only and never on `scrubForest`, and no rule references a `forest` terrain type.

- Given the Old World and New World terrain distributions after the forest split  
  When the System computes normalized terrain fractions  
  Then the `scrubForest` weight (1.2) is exactly four times the `hardwoodForest` weight (0.3), the combined forest weight (1.5) is half of the legacy forest weight (3.0), and the `plains` weight is 5.5 in both regions.

- Given a battle resolved on a province whose terrain is `hardwoodForest`  
  When the System applies terrain combat modifiers  
  Then the attacker strength multiplier is 0.9 and the defender strength multiplier is 1.5; for `scrubForest` the multipliers are 0.9 (attacker) and 1.1 (defender).

- Given the canonical terrain display-name helper `terrainDisplayName(TerrainType)`  
  When the UI layer resolves the human-readable label for `TerrainType.hardwoodForest` or `TerrainType.scrubForest`  
  Then the helper returns exactly `Hardwood Forest` and `Scrub Forest` respectively (title case, capital `F`, single space), and every player-facing terrain surface (map-visualization legend, region minimap legend, province / sea-zone detail overlay Tile and Economic terrain titles) renders these strings rather than the raw enum `.name` or any camelCase / lower-cased variant.

- Given the province / sea-zone detail overlay renders a tile whose only terrain information is the persisted id string `hardwoodForest` (no resolved `TerrainType`)  
  When the UI layer derives the displayed terrain title via the fallback transform  
  Then the output is the spaced, title-cased `Hardwood Forest` and never `HardwoodForest` (no space) or a lower-cased / camelCase variant.
