# Fog of War and Exploration

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview

Per-player tile visibility governing what each Great Power knows about the map. Exploration and prospecting reveal tiles and mineral deposits.

**Program alignment:** `explore` assignment visibility (partial reveal on **land** tiles) and deferred completion for `prospect` / `purchase_land` primary effects are specified in orders _(CT program spec; out of wiki scope)_ and fog-and-exploration-resolution _(CT program spec; out of wiki scope)_.

Arrival on a New World shore, what `prospect` reveals and what a Spy may never survey are clarified in [DR-20261109-04](dr-20261109-04) § New World arrival and what never crosses.

---

## Rules

### Visibility Levels

Three levels per player per tile (`unknown` < `fogged` < `fullyVisible`). Visibility state is keyed by player and by province (prefixed province id) or tile (tile key); see [world-model-identity](world-model-identity).

- **Unknown:** No knowledge; exploration/prospecting impossible. New World land and sea start here for all GPs until a positive reveal rule applies. No rule may promote `unknown` to `fogged` or higher without such a reveal (including end-of-turn fog decay). The positive reveals are: `explore` completion; taking ownership of a tile; landing on a New World tile (that tile and its orthogonal neighbours); ship entry into a sea zone (water plus strict coastal ring). Presence of an Explorer or a Spy only *holds* a tile the owner already knows at `fogged` — presence never promotes `unknown`. See § New World arrival.
- **Fogged:** Terrain, non-prospect resources, and last-known improvements visible for other-faction provinces when no Explorer/Spy grants higher intel. Old World other-faction land and sea start here (before coastal sea passes). End-of-turn decay may downgrade **only** stored `fullyVisible` → `fogged` for applicable other-faction tiles; `unknown` and `fogged` are never decay targets.
- **Fully Visible:** Everything known except unprospected minerals. Own provinces are always fully visible. Successful fleet entry into a sea zone sets **coastal ring** land tiles (orthogonal to that zone’s water) and **water** in that zone to `fullyVisible`; **inland** land in the same province stays `unknown` until exploration (or another explicit rule) completes. When the entering crown's leader is `henry`, one further orthogonal land ring beyond that coastal ring is also set `fullyVisible` ([leader-bonuses](leader-bonuses) § Bonus Table, [DR-20261113-18](dr-20261113-18)).

**Current product (DR-20261110-21).** Every Great Power holds a grid, not only
the human court: rivals start from the same setup reveals, chart water when a
squadron enters a zone, chart a beach on a landing and a province on `explore`
completion, and decay foreign knowledge at end of turn — each for its own court
alone. `CourtCharts` owns the rivals' grids and aliases the player's, so the map,
the order suggestions and every AI planner read one engine, and a planner may
act only on what its court has charted. **Diplomacy reads the same grid:** the
commodity term behind a rival's war desire and the land behind its envoy chain
count only where its chart reaches, so an unseen colony's resources buy no war
and no deed ([DR-20261113-03](dr-20261113-03)). Difficulty never widens a grid.
An advanced start gives **every** court the tier's New World chart and the S–S
lanes from the Passage that reach it ([DR-20261112-06](dr-20261112-06)).

### Own vs Other Provinces

Own provinces are always fully visible and never decay. Fogged applies only to other factions' provinces.

### Province ownership intel

Province ownership shown in UI (Political sections, labels, ownership metadata) is always authoritative from `Province.ownerId` for every player and is not obfuscated by fog states.

### New World arrival and what never crosses

[DR-20261109-04](dr-20261109-04). New World land starts `unknown` and stays so until one of the positive reveals in Visibility Levels fires; that list is exhaustive.

- **Landfall is a beach, not a country.** Ship entry into a New World sea zone reveals that zone's water and its strict orthogonal coastal ring (`fullyVisible`) — the standard ship reveal. Unloading a civilian onto a New World land tile reveals that **tile and its orthogonally adjacent tiles** (`fullyVisible`). Taking ownership of a tile (foundation, conquest, purchase) reveals **only that tile**. The province interior stays `unknown` until `explore` completes there. A landing never reveals a whole province.
- **Ownership is sight.** Any tile a Great Power owns (home province, purchased deed, colony) is always fully visible to it and never decays. Ownership never reveals a neighbour.
- **Prospect uncovers a deposit ([DR-20261111-26](dr-20261111-26)).** `prospect` surveys one already-charted (`fogged` or better) prospectable tile for that court. On completion the tile joins the court's prospected set and the court learns the hidden mineral — or that there is none. Fog level is unchanged; only the mineral icon (or its absence) is revealed. Supersedes the "deed, not a look" prospect clause of [DR-20261109-04](dr-20261109-04).
- **Explorer is the only survey.** Only `explore` (region-scaled formula, max 3 turns) turns a New World province fully visible.
- **Presence holds, presence never reveals.** An Explorer or Spy in a province holds that province's already-charted tiles (`fogged` or better) `fullyVisible`; neither promotes an `unknown` tile. A Spy never reveals an unprospected mineral to its owner and stays invisible to other players ([civilian-units](civilian-units) § Spy). The first reveal of a New World province is therefore always `explore`, a landing, or a ship's coastal ring.
- **Knowledge stays regional.** Arrival reveals, exploration, prospecting and decay are per region and per player. Discovery techs are earned only by the region that plants the commodity; a New World commodity never unlocks an Old World discovery prerequisite.
- **The coastal sea-zone pass paints water only.** A sea zone with a P–S edge to an owned province is `fullyVisible` water; the owned land it touches is visible through the ownership rule, and no neighbouring land is revealed by the pass.

### Coastal sea zone visibility

For each **Great Power** (including the human player), all tiles in sea zones that are **immediately adjacent** (P–S edge in topology) to a province that player **fully owns** are **fully visible** to that player. Unknown or fogged tiles in those sea zones are overridden to fully visible.

- **Ownership:** Only provinces with direct ownership (`Province.ownerId == playerId`). Vassals/puppets do not count.
- **Application:** Applied twice: (1) during Game Setup, immediately after initial visibility assignment, so players can see adjacent sea zones from turn 0; and (2) every turn at turn resolution, **after** all phases that affect visibility: Movement (ship reveal), Combat (ownership change), Build/work (exploration, prospecting), End-of-turn fog decay. The coastal sea zone visibility step runs inEnd-of-turn after fog decay so visibility is consistent for all players before the turn advances.
- **Scope:** Full game rule: authoritative visibility state and PlayerView are updated; map widget, order suggestions, and AI use the same visibility.

### Distant sea zone fog (End-of-turn)

For each **Great Power**, after Explorer/Spy fog decay each turn and **before** the coastal sea zone pass:

A **sea zone** S (per region) reverts to **fogged** for that player for all **water** tiles in S **only when** both hold: (1) no province **fully owned** by that player has a **P–S** edge to S; and (2) that player has **no** fleet **at sea** in S (fleets **in port** do not count). Tiles that are **unknown** stay **unknown**.

While a fleet **enters** S during Movement, that player’s water tiles in S are set **fully visible** until this rule applies (see [ships-and-naval](ships-and-naval), naval-movement-resolution _(CT program spec; out of wiki scope)_, fog-and-exploration-resolution _(CT program spec; out of wiki scope)_).

**Map UI (display-only):** While the human player has a **draft naval move** pending for a fleet shown on the region map, the map renderer may paint terrain within **Chebyshev distance ≤ 2** of that fleet’s marker tile as if **fully visible**. This affects **drawing only** and does not change stored visibility or turn rules.

### Naval strength intel

Seeing a rival squadron is not reading it. Inside the crown's `fullyVisible` water a rival marker is drawn, but her fighting weight (the [naval strength aggregation](ships-and-naval) figure), her hull count and the zone's odds stay unknown — `*` on the marker, `???` in the dossier — until the squadron has been under the crown's eye **across a turn boundary**: sighted on turn N and still in view when turn N+1 opens. Leaving the crown's view clears the read and restarts the watch. The crown's own squadrons are always read. Full rule: [ships-and-naval](ships-and-naval) § Sighted strength ([DR-20261113-20](dr-20261113-20)).

### Initial Visibility

- **Old World:** Starts fogged (own provinces fully visible); coastal sea zones adjacent to owned provinces are set to fully visible during Game Setup.
- **New World:** Starts unknown; ships reveal coastal tiles when entering adjacent sea zones.

### Exploration (Province-Level)

Explorer with work order target `explore` reveals all tiles in a province. **Turns required:** `ceil(3 * tilesInProvince / maxTilesInAnyProvinceInRegion)` (up to 3 turns), where the scale is the maximum tile count in any province **in that region** (so exploration time is comparable within the same region). On completion, all tiles set to fully visible for that player.

For explore target selection, a province is **partially revealed** for a player when that player has at least one tile in the province at `fogged` or `fullyVisible` and at least one tile at `unknown`.

### Prospecting (Tile-Level)

Explorer with work order target `prospect` surveys one **prospectable** tile ([DR-20261111-26](dr-20261111-26)). **One** `currentWork` turn; when the work **completes** in Build/Work the tile joins that court's prospected set and the court learns whether a mineral is present. Map generation placed (or omitted) the mineral; Prospect does not roll a new one. Per-court: a rival's uncover does not reveal the deposit to another crown. Fog level is unchanged ([DR-20261109-04](dr-20261109-04) landfall/presence/`explore` rules); only `explore` charts ground. Once uncovered for a court, a Builder may mine immediately — no separate claim.

### Prospect-Required Resources

**Hidden until that court Prospects:** iron, copper, tin, coal, silver, gold, gems, diamonds. No icon, survey row, dossier line or extraction uses the mineral before that court's Prospect completes (including empty finds).

**Known from terrain when visible:** grain, meat, wool, horses, timber, sugarCane, tobacco, cotton, furs, spices.

Tiles that already show a terrain-known resource are not prospect-eligible, even on prospectable terrain.

**Prospectable terrain:** swamp, hills, mountain, desert. Empty prospectable tiles may be prospected and can find nothing. See [resource-terrain-region-rules](resource-terrain-region-rules).

### Fog Decay

**Current product (DR-20261110-21).** The pass runs once per court per region,
not only for the player: a rival's foreign ground and distant water fog while
its own provinces, coastal water, a fleet at sea and a crew ashore hold what its
court knows.

- **Explorer / end-of-turn pass:** When no Explorer or Spy of the viewer remains in an other-faction province, **only** tiles currently stored as `fullyVisible` are set to `fogged`. Tiles that are `unknown` or `fogged` are unchanged (no `unknown` → `fogged` from this rule).
- **A departed Spy gets no grace (current product, [DR-20261110-03](dr-20261110-03)).** The last Spy leaving an other-faction province fogs that province in the **same end-of-turn** pass — no timer, no grace turns ([civilian-units](civilian-units) § Spy (1): "visibility reverts to fogged immediately at end-of-turn (no grace timer)"). Only `fullyVisible` → `fogged`; `unknown` and `fogged` unchanged. A province where another Spy of the same crown still stands stays held.

Own provinces never decay (they remain fully visible regardless of Explorer/Spy presence).

### Explorer vs Spy

**Explorer** reveals terrain, resources, and improvements but not armies/navies.

**Spy** reveals everything including garrison and naval strength, but only across terrain player A already knows. When a Spy belonging to player A is safely located in a province owned by another faction, that province's tiles already at `fogged` or better are treated as fully visible for player A while the Spy remains there, without changing the underlying stored visibility for other systems. A Spy never promotes `unknown` and never reveals an unprospected mineral to its owner. The same limit applies to the Explorer: presence holds charted tiles, it does not survey them ([DR-20261109-04](dr-20261109-04)).

**Order-of-battle readings (current product, [DR-20261112-09](dr-20261112-09)).**
A court's **garrison** and **hull** counts are read, never published, for other
courts: its own forces everywhere, a foreign army in a province its grid holds
at `fogged` or better, a foreign squadron in a charted sea zone or a charted
port, and a regiment aboard a squadron wherever that squadron is seen. A Spy
holds its province's charted tiles `fullyVisible`, so the garrison and the hulls
beside it are counted by the court that posted it. Province **ownership** stays
authoritative for every court (§ Province ownership intel), so the published
province count is never fogged. An order's reading is the reading its court can
make: no planner counts a force its chart has never reached.

**The province sheet names the hosts (DR-20261123-13).** The dossier prints the hosts that stand on the province's ground — one clause per court, counted in regiments: `England 3 regiments · Portugal 1 regiment`. The province's own court leads and every other court follows by id; the crown's own hosts count everywhere and another court's only where the chart holds the province at `fogged` or better, the gate above, so the row carries the count a map marker cannot (a rival's standard is drawn only where the province is fully visible). A host aboard its squadron is not ashore and counts with the fleet it sails. Ground no host stands on carries no row. It is a count only: no strength, no general, no chevron and no prediction, and nothing is ordered.

**The province sheet names the squadrons (DR-20261123-14).** The same dossier prints the squadrons in the province's harbour — one clause per court, counted in hulls: `England 3 hulls · Spain 1 hull`. The province's own court leads and every other court follows by id; the crown's own hulls count everywhere and another court's only where the chart holds the port at `fogged` or better, the gate above, so the row carries the count a marker cannot (a rival's marker is drawn only where the province is fully visible). A squadron at sea rides no harbour and counts nowhere here, and a slip with no hulls names none. A harbour no squadron rides carries no row. It is a count only: no strength, no hull types and no prediction, and nothing is ordered.

**The same row names the men the hulls carry (DR-20261123-18).** The order-of-battle reads above publish a **third** count — "a regiment aboard a squadron wherever that squadron is seen" — and the harbour row carries it in the court's own clause: `England 3 hulls, 2 regiments aboard · Spain 1 hull`. The men are the host the squadron's own `embarked_army` names, counted in regiments; a squadron carrying no host keeps its plain hull clause, and a host ashore is the **Hosts** row's, never this one's. The fog gate is the row's own, so a rival's men stay unread where her hulls do, and the pair of rows accounts for every regiment the rules let a crown read on one province. Nothing is counted twice, nothing is ordered, and no strength is named.

### Order Visibility Requirements

**Move orders:**

- Source province: at least one tile at `fogged` or `fullyVisible`.
- Destination province: at least one tile at `fogged` or `fullyVisible`.

**Work orders** (unit must be in the province):

| Unit type | Work target | Minimum visibility |
|---|---|---|
| Explorer | explore | Province at least fogged |
| Explorer | prospect | Tile at least fogged |
| Builder | build_improvement, upgrade_town | At least fogged (own = fully visible) |
| Engineer | build_road, build_port, build_fort | Same as Builder |
| Rail Builder | build_rail | Same as Builder |

### Extraction Gating

Mineral resources may only be extracted from tiles that are (a) connected and (b) prospected by that player. Non-minerals unchanged.

### Province and tile identity

Per [world-model-identity](world-model-identity):

- **Tile keys** (visibility map, prospected set) use the 4-part format `regionId|provinceId|x|y`; the second segment is the local province id within the region; full province id is `regionId|localId`.
- **Province keys** (e.g. a Spy hold `provinceKey`) must be **full province id** (`regionId|localId`), not bare local id, so that lookups and multi-region consistency are correct.
- **Ship coastal reveal** and **fog decay** logic resolve provinces by `(regionId, provinceId)` or prefixed id only.

---

## Configurable Values

| Parameter | Default | Notes |
|---|---|---|
| Explore max turns | 3 | Scaled by province size |
| Prospect turns per tile | 1 | |
| Spy fog decay turns | **none** | Current product has **no grace**: the last Spy's province reverts to fogged in the same end-of-turn ([civilian-units](civilian-units) § Spy (1); [DR-20261110-03](dr-20261110-03)) |
| Old World initial visibility | fogged | Own = fully visible |
| New World initial visibility | unknown | |

**Notes on non-configurable values:**

- **Exploration scale** (`maxTilesInAnyProvinceInRegion`): This value is **derived from map topology**, not a ruleset parameter. It is computed as the maximum tile count of any province in the same region as the exploring unit's province. This ensures exploration time is comparable across provinces within the same region. See [world-model](world-model) and [map-topology](map-topology).

---

## Interactions

- **App map (Flutter):** Province and sea-zone topology strokes and political border strokes are drawn only along edges where at least one adjacent tile is not **unknown** from the player’s view, except in the map widget’s **full visibility** mode (debug/tooling), which draws all boundaries. Mapping: game **unknown** → `CellViewData.visibility` **`unrevealed`**; **fogged** / **fully visible** → non-`unrevealed` in the view model. See map-widget _(CT UI spec; out of wiki scope)_ § Layer model and Visibility modes.
- **App map province labels:** Unit-presence label icons (civilian/regiment/ship) use player-constrained intel; when PlayerView for a province does not expose class-presence knowledge, the map renders no presence icons for that province even if hidden world state contains units there. See map-widget _(CT UI spec; out of wiki scope)_ and player-view _(CT program spec; out of wiki scope)_.

- Civilian units: [civilian-units](civilian-units)
- Ship coastal reveal: [ships-and-naval](ships-and-naval)
- Resource/terrain rules: [resource-terrain-region-rules](resource-terrain-region-rules)
- Extraction gating: [extraction-and-improvements](extraction-and-improvements)
- World model (tile positioning): [world-model](world-model)
- Province and tile identity (prefixed ids, tile keys): [world-model-identity](world-model-identity)

---

## Acceptance criteria

- **Visibility levels:** Three levels per player per tile (`unknown`, `fogged`, `fullyVisible`). Ordering: `unknown` < `fogged` < `fullyVisible`. Own provinces are always fully visible and never decay; fog decay never promotes `unknown` and only downgrades `fullyVisible` → `fogged` where rules apply.
- **Initial visibility:** Old World starts fogged (own fully visible); New World starts unknown; coastal tiles reveal when ships enter adjacent sea zones per ships-and-naval.
- **Exploration:** Explorer work `explore` uses region-scoped formula: turns = `ceil(3 * tilesInProvince / maxTilesInAnyProvinceInRegion)` (max 3). On completion, all tiles in the province become fully visible for that player only.
- **Prospecting:** Explorer work `prospect` is one turn per tile; minerals require prospecting before extraction; mineral-eligible terrain and prospect-required vs terrain-known resources are as listed in Rules.
- **Fog decay:** Explorer/Spy end-of-turn pass, with no grace after the last Spy leaves ([DR-20261110-03](dr-20261110-03)): for other-faction provinces, **only** tiles stored as `fullyVisible` become `fogged`; `unknown` and `fogged` tiles are unchanged. Own provinces never decay.
- **Order visibility:** Move orders require source and destination each with at least one tile at `fogged` or `fullyVisible`. Work orders require minimum visibility per unit type and target (e.g. explore ≥ fogged, prospect ≥ fogged, build_* ≥ fogged); province and tile identity use prefixed form per world-model-identity.
- **Extraction gating:** Minerals extractable only from connected, prospected tiles for that player; non-minerals unchanged.
- **Implementation:** Visibility resolution and PlayerView construction: fog-and-exploration-resolution _(CT program spec; out of wiki scope)_.
- **Coastal sea zone visibility:** For each Great Power, all tiles in sea zones adjacent (P–S) to provinces they fully own are fully visible; recalculated every turn in End-of-turn after fog decay; only direct ownership; overrides unknown/fogged for those tiles.
- **App map boundaries:** In player-constrained map mode, topology and political strokes follow map-widget _(CT UI spec; out of wiki scope)_ (edges gated unless at least one adjacent tile is known to the player).

### Given–When–Then acceptance criteria

- Given a Spy belonging to player A is located in a province `P` owned by another faction and that province has at least one tile at `fogged` or better for player A  
  When the last Spy of player A leaves `P` — or is killed there — and the end-of-turn fog pass resolves  
  Then the tiles stored as `fullyVisible` in `P` revert to `fogged` in that **same** pass (no grace timer); `unknown` and `fogged` tiles are unchanged.

- Given a player owns a province `P` and that province's tiles are fully visible for that player  
  When any Spy owned by that player moves out of, or is removed from, province `P`  
  Then the system never starts a Spy fog-decay timer for `(player, P)` and no tiles in `P` ever revert from `fullyVisible` to `fogged` in this pass (own provinces remain fully visible).

- Given a Spy belonging to player A is located in a province owned by player B and that province has at least one land tile  
  When the system constructs the PlayerView for player A  
  Then all land tiles in that province appear in player A's PlayerView with visibility level `fullyVisible` while the Spy remains there, and this enhanced visibility does not change tile visibility for any other player.

- Given a Great Power owns at least one coastal province P and sea zone S is adjacent to P (P–S edge in topology)  
  When game setup completes (before turn 0)  
  Then every tile in sea zone S has visibility `fullyVisible` for that player in WorldState and in that player's PlayerView.

- Given a Great Power owns at least one coastal province P and sea zone S is adjacent to P (P–S edge in topology)  
  When the system has run the End-of-turn phase including the coastal sea zone visibility step  
  Then every tile in sea zone S has visibility `fullyVisible` for that player in WorldState and in that player's PlayerView.

- Given a Great Power conquers a coastal province P so that P becomes owned by them, and sea zone S is adjacent to P  
  When the system has run the End-of-turn phase including the coastal sea zone visibility step  
  Then every tile in sea zone S has visibility `fullyVisible` for that player (even if those tiles were previously unknown or fogged).

- Given a Great Power no longer owns any province adjacent to sea zone S (e.g. lost the only coastal province next to S)  
  When the system has run the End-of-turn phase including the coastal sea zone visibility step  
  Then coastal sea zone visibility does not force S's tiles to fully visible for that player; their visibility remains whatever they were from other sources (e.g. ship reveal, or they may become fogged/unrevealed over time per other rules).

- Given a Great Power fleet enters a New World sea zone whose shore is `unknown` for that player  
  When Movement resolves and a civilian is unloaded onto a land tile of that shore  
  Then that tile and its orthogonally adjacent tiles are `fullyVisible` for that player, every other tile of the province stays `unknown`, and no other player's visibility changes.

- Given an Explorer owned by player A completes `prospect` on a prospectable tile that is `fogged` for player A  
  When the Build/Work phase resolves  
  Then the tile joins player A's prospected set, player A learns the tile's mineral or that there is none (mineral icon only if present), fog visibility for player A is unchanged, and no other court learns the deposit.

- Given a fresh game where a Great Power player owns only Old World provinces and has no units in the New World, and every New World **land** tile for that player is `unknown` after setup  
  When the system completes `runEndOfTurnPhase` advancing from turn 0 to turn 1  
  Then every such New World **land** tile remains `unknown` in `WorldState.playerVisibilityByTile` unless a positive reveal rule fired during that turn.
