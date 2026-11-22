# World Model

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Regions

**Old World** (victory; e.g. 31+ provinces) and **New World** (frontier, colonies). Fixed maps per region; Asia later. Regions use stable ids (e.g. `oldWorld`, `newWorld`). New World provinces owned like Old World; **colonies** = owned New World provinces.

---

## Map Topology (summary)

Topology is **per region**: each region has its own graph. Nodes = provinces (P) and sea zones (S); edges = **P↔P** (land adjacency), **P↔S** (coast), **S↔S** (sea paths within region). Regions connect **only** via **warp zones**. Tile maps per region. See [map-topology](map-topology).

---

## Provinces and Tiles

Each province **contains** terrain tiles (terrain type, optional resource, improvements). Effective extraction = min(improvement level, owner's tech cap). Tiles in 2D grid per region; tile map produced by map generation. See [tile-map-and-generation](tile-map-and-generation).

### The crown's provinces

The province dossier says what one province **is**; the **province ledger** says what the crown **holds** ([DR-20261115-09](dr-20261115-09)).

- **One ledger, both charts.** The province dossier's foot carries **Realm** (`T`), opening every province the crown holds — Old World and New World — one row each. It is the muster roll's sibling ([military-armies](military-armies) § The muster roll): its own modal layer, the same sheet chrome, the same pause-door park. No cartouche seal is added; the measured bar row is already at its width.
- **What a row reads.** The place is the harbour's own water (`Harbour — Mar Caribe`) or `Inland`; the built line is town level, fort, hospital and the estates with their yield a turn; the held line is the crown's regiments there with their strength, then the crown link — `Roads to the seat`, `Harbour blockaded`, `Cut off — n road tiles to lay`, or `Cut off — no road route`.
- **The chip names the worst thing first:** `SEAT`, then `CUT OFF`, `UNGARRISONED`, `WORKS`, else `HELD`.
- **Filters.** One chip row narrows the chart (both / Old World / New World) and one narrows the reading (all / cut off / ungarrisoned / works); every option stays on the page at zero and carries its own tally.
- **Visit.** A row's Visit action (or a tap on the row) swaps the chart when needed, frames the province and opens the dossier a tap would have opened. Back closes the ledger before the dossiers.
- **What it never does.** The ledger is a **reading**. It orders no work, marches nothing, spends nothing and adds no save field; opening it does not change the turn.
- **Whose numbers.** No figure is recomputed: the yield is the estates ledger's own `output`, the garrison is `ArmyForce.side_strength`, and the link is `LandConnectivity.province_link` — the reading the province dossier prints.
- **The court's own orders here (DR-20261121-19).** The dossier names what the crown's staff would do with the province it shows: one gold line under the head and above the facts, naming the work the civilian pass would put crews to on this province's ground and the hosts the land pass would send there — `The court would order its Builder to raise the lumber camp and the field army at Tucapel to storm Cádiz this turn.` The clauses are the ones `MapPlayPeoplePick` and `MapPlayArmyOrdersPick` print on THE CROWN'S PEOPLE and THE CROWN'S ARMY, narrowed to the orders that land on this province's tiles, and the dossier gives them one head because the sheet is about one place. A crew lands here when the ground its order takes is one of this province's tiles, read on its own chart; a host lands here when the province its order names is this one; a survey of open sea, a deed in another province and a march elsewhere take no place. The work reads first, then the hosts, and beyond three clauses the rest are counted (`… and 1 more`). The crown's own province holding an idle crew, with neither pass naming its ground, reads `the court would set no crew to work here this turn`; ground with no idle crew says nothing. No line for a crown that runs no planner, an observer session, a decided campaign, a crown with no ledger, a session with no civilian layer or a province the dossier is not showing. It orders nothing: no work is filed, no standard marches and no save key moves.

- **The rail's own marks (DR-20261122-23).** The dossier's rail marks the presses that line names: the crew work it names leads its own press with `▸` — `▸ Build Improvement` for a `build_improvement` order, `▸ Upgrade Town` for an `upgrade_town`, `▸ Raise Wall` for a `build_fort`, `▸ Raise Ward` for a `build_hospital` — and the rail prints `▸ marks the order the court would give here` under the ward press while a mark stands. The mark comes off the same pick the gold line is worded from, so the sentence and the presses cannot disagree; work the rail carries no press for (a road, a port, a rail, a prospect, a survey, a march, a deed, a screen) marks none, and a press the next reading leaves out reads plainly again. It is a reading still: no build, raise, upgrade or hire, no material spent and no save key moved.

- **The court's own orders across the realm (DR-20261121-21).** The ledger names which of the crown's provinces her staff would act in this turn: one gold line under the chips and above the rows, then a `▸` before each such province's name in its row, which the legend under the line explains — on a phone that drops the footer hint too ([DR-20261123-03](dr-20261123-03)). `The court would act in 3 of its 14 provinces this turn — Cádiz, Tucapel and Jaén.` — three places named and the rest counted (`… and 2 more`), a court that would touch every province it holds reads `… in every one of its provinces`, and a realm of one reads `… in the one province it holds`. Both passes are asked **once** for the whole sheet and narrowed per province by the dossier's own walk (`MapPlayProvinceCounsel.from_picks`), so twenty provinces cost two plan reads, not forty. Only the crown's own provinces are marked, because the realm lists no other; a march into a rival's land stays the dossier's to name. The gate a silent pass earns is `the court would order no work or march on its own ground this turn`; nothing at all for a crown that runs no planner, an observer session, a decided campaign, a crown with no ledger, a session with no civilian layer or a realm both passes leave alone with nobody waiting. It orders nothing: no work is filed, no standard marches, no material is spent and no save key moves.

- Given a Great Power holds provinces in both charts, when the player opens the province ledger (the dossier's **Realm** door or `T`), then the System lists every own province in both regions with its place, its buildings, its estates and yield, its garrison and its crown link, and marks the seat first.

---

## Core Entities

| Entity | Responsibility |
|--------|----------------|
| **Game** | Top-level. Game id, metadata, current **WorldState**, **Player**s (Great Powers), **Minor Nation**s, **Tribe**s, optional resolved config. May carry optional **greatPowerColorOverride** (runtime GP **player id** → RGB, seeded at setup from semantic slot order × GDD defaults) for display; when present, map visualizers and dev tools use it; when absent (legacy saves), tints may fall back to a generic palette. Carries **politicalGlyphByPlayerId** (map of faction id → 1-character political map glyph) used by map UIs for the political ownership layer; glyphs are computed once during game setup and persisted in saves. Carries **aiProfileByGpId** (AI GP id → blessed profile name; absent key or legacy saves → normal AI; missing bundle name at runtime → warning + normal AI). Carries **calendarCampaignHalted** when the campaign calendar cap has been reached without military victory (see [turn-time-mapping](turn-time-mapping) § Campaign calendar cap). Carries **infiniteMode** (Historical = false, Endless = true; legacy default false) from the campaign-length choice at setup; immutable after creation ([DR-20261111-02](dr-20261111-02)). |
| **WorldState** | Snapshot. Turn state (phase, turn), region data (provinces, units), **armies** (land military: owner, stationed province, regiment id list — see [military-armies](military-armies)), **fleets** (naval), player visibility, prospected tiles, **spy reveal timers** (playerId → provinceKey → turns until fog returns), optional **purchased tiles** (tileKey → buyer playerId for Minor/Tribe tiles purchased by GP), and **sea-zone display names** keyed by prefixed sea-zone id (`regionId|localSeaZoneId`) for UI labels. See [fog-and-exploration](fog-and-exploration). |
| **Province** | Land region. Id, region id, **owner** (faction id), optional **originalOwnerId** (founding owner at setup; preserved across capture; null on legacy saves). Optional **townTileKey** (tile key of province's town for extraction). Tiles; neighbours from topology. |
| **SeaZone** | Water region. Id, region id. Adjacency from topology. |
| **Tile map** | Per-region 2D grid; cells → province or sea zone. |
| **Unit** | Military or civilian. Owner, type. **Land military:** each regiment unit is a member of exactly one **army** (army holds regiment ids; regiment `locationProvinceId` matches the army’s stationed province). **Canonical placement** is `locationProvinceId`: when `tileKey` is non-empty, it is derived from the tile key (`regionId|localId`); otherwise the stored province applies (e.g. military without a tile). The model exposes only `locationProvinceId` (no separate public “raw” province field). **JSON:** the wire key remains `provinceId` for saves; it always reads/writes the **canonical** `locationProvinceId`. When both `tileKey` and `provinceId` are present, load may align placement from the tile key only if the key has the canonical four-part shape and both values are prefixed province ids per [world-model-identity](world-model-identity). Naval uses fleet/sea zone as elsewhere in rules. |
| **Player** | Great Power. Id, name, stockpile, capitalProvinceId, capitalTile. Orders and victory-eligible. See [factions](factions). |
| **Orders** | Per–Great Power orders (movement, build). May be stub. |

Models: data and serialization only; no game logic.

---

## Relations and Containment (brief)

**Game** → one WorldState, many Players/Minor Nations/Tribes, optional turnTimeMapping. **Player** → Stockpile, WorkerPool. **WorldState** → region blobs (provinces, units). **Province** → owner, tiles, neighbours. **Unit** → owner; canonical location `locationProvinceId` (tile-first when `tileKey` set); JSON `provinceId` is that canonical value. **Orders** → keyed by Great Power. Topology/tile maps: static; loaded at game creation. Config: Base → difficulty → scenario; stored with game.

---

## Serialization

All entities support JSON (or equivalent) for persistence; save layer reads/writes by game id.

---

## Invariants

- Every province has region id. Every unit has owner and location.
- Province lookup: always regionId + provinceId (or prefixed id). See [world-model-identity](world-model-identity).
- Resource per tile only where region/terrain allows.
- Turn state in WorldState; resolution takes WorldState in, returns new out. See turn-resolution _(CT program spec; out of wiki scope)_.
- **Fleets:** Each ship hull in `WorldState.fleets` has a **unique instance id** within the save; fleet rows store instances with catalog `typeId`. Counts by type in UI or formulas are aggregations. See [ships-and-naval](ships-and-naval) § Ship instances.
- **Armies:** Each land military regiment unit id appears in **exactly one** army’s member list in `WorldState.armies` (or equivalent per-region storage per TDD). Each army has a stable **army id** for the life of the save. See [military-armies](military-armies).

- **Province capture / handover:** When the game records a **change of control** of a province from one faction to another (e.g. combat capture per [combat](combat)), the new `Province.ownerId` is always a **non-empty** faction id (another Great Power, Minor Nation, or Tribe). Handovers do not clear ownership to null/empty as the outcome of capture. A null/empty `ownerId` is reserved for **uncolonized** frontier provinces (e.g. New World before first colonization), not as the “new owner” after losing control. `province_captured` events and turn-news capture lines require both previous and new owners to be non-empty; see game-events _(CT program spec; out of wiki scope)_ and turn-news-digest _(CT program spec; out of wiki scope)_.

---

## Acceptance Criteria

- Given a game with at least one region configured with a stable region id such as `oldWorld` or `newWorld`  
  When the System creates or loads the Game entity for that world  
  Then the System stores the Game with a WorldState that contains region data scoped by region id, and the System keeps region ids stable across saves and loads so that any reference to `oldWorld` or `newWorld` resolves to the same logical region.

- Given a WorldState that contains at least one Province and one SeaZone for a region  
  When the System loads or serializes the WorldState  
  Then the System ensures that each Province and SeaZone has both a region id and a local id, that Provinces are marked as land regions and SeaZones as water regions, and that province neighbours and sea-zone adjacencies are derived from the topology for that region as described in [map-topology](map-topology).

- Given a WorldState with a Tile map for a region and at least one Province that owns tiles in that region  
  When the System computes effective extraction for that Province  
  Then the System uses the tiles assigned to that Province in the per-region 2D grid, applies terrain, resource, and improvement data from those tiles, and caps extraction for each tile at the owning Player’s tech cap as defined in the active ruleset.

- Given a supported resolution step that applies a **faction-to-faction** province ownership change (previous and new owner each a non-empty faction id)  
  When the System commits that change to `WorldState`  
  Then the province’s `ownerId` equals the new faction id and is non-empty, and the System does not represent a successful capture by setting `ownerId` to null or empty.

- Given a Game entity that has Players, Minor Nations, Tribes, and a WorldState with provinces and units  
  When the System serializes the Game to JSON and later reloads it by game id  
  Then the System restores the same WorldState (including province ownership, unit locations, and world-level metadata), the same set of Players, Minor Nations, and Tribes, and preserves the turn state so that a subsequent turn resolution produces the same outcomes as if the game had not been unloaded.

- Given a WorldState with a valid turn state and region blobs (provinces and units)  
  When the System executes turn resolution as described in turn-resolution _(CT program spec; out of wiki scope)_  
  Then the System treats the incoming WorldState as immutable input, produces a new WorldState with updated provinces and units according to the game rules, and keeps the invariant that each province has a region id and each unit has both an owner and a location in the resulting WorldState.

- Given a WorldState that follows [military-armies](military-armies), when the System validates land military invariants, then every land military regiment unit id appears in exactly one army’s member list, each army has exactly one stationed province matching its regiments’ `locationProvinceId`, and each Great Power has exactly one Home Army at the capital when a capital exists.
