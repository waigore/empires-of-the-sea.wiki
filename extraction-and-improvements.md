# Extraction and Improvements

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview

Per-tile resource extraction using improvements, constrained by tech level and transport infrastructure. Civilian work orders build improvements, roads, ports, and railroads. Province and tile identity (e.g. owned provinces, tile keys, town and port lookup) follow [world-model-identity](world-model-identity): extraction and connectivity use **tile keys** (format `regionId|localId|x|y`) and **province ids** (prefixed `regionId|localId`); province lookup must be region-scoped.

---

## Rules

### Province and tile identity

Extraction and connectivity use **tile keys** (format `regionId|localId|x|y`) and **province ids** (prefixed `regionId|localId`). Province lookup must be region-scoped; see [world-model-identity](world-model-identity).

### Extraction Formula

Each land tile in an owned province may have one extraction improvement (mine, farm, ranch, plantation, fur post, etc.) with an improvement level (0–4) and at most one resource (terrain-constrained per [resource-terrain-region-rules](resource-terrain-region-rules)), **except** tiles that are a **capital** or a province **town** (`townTileKey`): those tiles **never** hold a terrain resource or extraction improvement; only **roads / rail / ports** apply ([tile-map-and-generation](tile-map-and-generation) § Town and capital tile occupancy).

**Production** = min(improvement level, owner's tech-allowed max level).

**Connectivity** (whether the tile may extract at all) is defined in [capital-and-connectivity](capital-and-connectivity); **`townDevelopmentLevel` does not determine connectivity.**

### Extraction formula and town development cap

Let **T** be a connected land tile in province **P** owned by the player. **Path transport cap** = minimum transport level along the chosen connectivity path to the capital, or the **maximum** of such minima if multiple paths exist (see [capital-and-connectivity](capital-and-connectivity)). **Tile transport** is the tile’s road/rail/port level per § Transport Level (Per Tile).

**Effective yield** applies only if **T** is **connected** for extraction.

1. **Capital province (`P` is the player’s capital province):**  
   **Effective yield** = min(production, tile/path transport caps per connectivity resolver, **`P.townDevelopmentLevel`**). For **Great Powers**, **`P.townDevelopmentLevel`** is **`4`** at init and after capital reassignment (see [capital-and-connectivity](capital-and-connectivity) § Capital province town development (Great Powers)).

2. **Non-capital province:**  
   - If there exists a **road/rail path** from **T** to the **capital tile** using only **owned-territory** tiles with **transport level ≥ 1** (4-neighbor adjacency): **town development level does not limit** yield — **Effective yield** = min(production, tile/path transport caps).  
   - **Else** ( **`T` is connected only via **Town rule** — 4-adjacent to a connected town — and not by the road-path rule above):  
     - If **`P`’s town tile** is a **port tile** and that **port is connected to the capital** per [capital-and-connectivity](capital-and-connectivity) § Port connection to capital: **Effective yield** = min(production, tile/path transport caps, **`P.townDevelopmentLevel`**).  
     - **Else** (inland **non-capital** town; not a port connected to the capital): **town development level does not limit yield** — **Effective yield** = min(production, tile/path transport caps).

Tech caps first in production; transport caps use path and tile rules above. Example: level 4 farm, tech cap 3, transport 2 → production 3, then min with path cap → effective ≤ 2. The improvement stays at level 4; tech/transport upgrades or conquest can unlock more later.

### Terrain extraction hard caps (scrub forest timber)

Some terrains impose a **hard cap** on a resource's extraction level that is **independent of tech** and applied **after** the tech-allowed cap (it clamps, never raises). The effective extraction cap for a tile is therefore `min(tech-allowed cap for the resource, terrain hard cap)` where a terrain hard cap exists.

- **scrubForest** hard-caps **`timber`** extraction at **level 1** regardless of unlocked gathering tech (`saw_mill`, `wind_saw_mill`, `circular_saw`). See [resource-terrain-region-rules](resource-terrain-region-rules) § Forest terrain split.
- **hardwoodForest** imposes **no** terrain hard cap: `timber` follows the normal gathering-tech progression to level 4.
- No other terrain currently imposes a hard cap, and the scrub cap applies **only** to `timber` (not to any other resource a scrub tile could host).

This hard cap applies wherever the tech cap is consulted with terrain context: the Extraction phase yield computation, the Builder `build_improvement` work-order precheck, and the map-view builder action state (see § Improvement Build Eligibility (Builder)). Where terrain data is unavailable, the tech-allowed cap applies unchanged.

**Acceptance criteria**

- Given a scrub forest tile with `timber` and a player who has unlocked `circular_saw` (tech cap 4)
  When the System resolves the effective extraction cap for that tile
  Then the effective cap is 1 (terrain-limited), not 4

- Given a hardwood forest tile with `timber` and a player who has unlocked `circular_saw` (tech cap 4)
  When the System resolves the effective extraction cap for that tile
  Then the effective cap is 4

- Given a hardwood forest tile with `timber` and a player who has unlocked no gathering tech
  When the System resolves the effective extraction cap for that tile
  Then the effective cap is 1 (the default extraction cap)

- Given a scrub forest tile with `timber` at improvement level 1 and a player with `saw_mill`, `wind_saw_mill`, and `circular_saw` unlocked
  When the player submits a `build_improvement` work order to raise that tile to level 2
  Then the order engine rejects the order with a reason indicating the terrain caps `timber` extraction at level 1 on that terrain

- Given a scrub forest tile with `timber` at improvement level 0 and a player with at least `saw_mill` unlocked
  When the player submits a `build_improvement` work order on that tile
  Then the order engine accepts the order (the level-1 improvement is within the terrain cap)

### Improvement Naming

Improvement **names** are purely descriptive; they do **not** change extraction rules or yields, which continue to follow the formula above. The UI derives the displayed name from the tile's **resource id**, independent of improvement level:

| Resource id (or group) | Default improvement name |
|------------------------|--------------------------|
| `grain`                | Farm                     |
| `meat`, `horses`       | Ranch                    |
| `wool`                 | Pasture                  |
| `timber`               | Lumber camp              |
| `sugarCane`, `tobacco`, `cotton`, `spices` | Plantation  |
| `furs`                 | Fur post                 |
| `iron`, `copper`, `tin`, `coal`, `silver`, `gold`, `gems`, `diamonds` | Mine |

If a tile has **no resource id** (e.g. development-only tile in a future ruleset), the improvement name is `Improvement` by default. UI layers **may** append the numeric level for clarity (e.g. `Farm (L2)`), but the canonical base name is given by the table above.

**The estate wears the mark of its own work ([DR-20261119-06](dr-20261119-06)).** Every row that names an estate leads with a pictogram of the works itself, not of the survey group it belongs to: a felled **log** for a Lumber camp, a **pick** for an ore Mine, the **coin** for a precious-metal Mine, a **sheaf** for a Farm, a **fleece** for a Pasture, a **horseshoe** for a Ranch of remounts, a **cow's head** for a Ranch of beeves, a broad **leaf** for a Plantation and a stretched **hide** for a Fur post. Each kind carries its own ink — the good's colour while the works is a good's (timber green, ore blue-grey, gold, straw), the beast's or the crop's own beyond it — so two estates of one province separate by shape as well as by name. The **survey lens is unchanged**: it still counts a province's ground in its four published groups (timber, ore, riches, farm, [map-topology](map-topology)), and a resource the catalogue has not published falls back to its group's mark, so a row never draws nothing. Names, levels, yields, caps and orders are untouched by the pictogram.

Acceptance criteria (naming only):

- Given a land tile with resource id `gold` and improvement level \(N\) where \(N\) is an integer between 1 and 4 inclusive  
  When the UI layer queries the tile's improvement name for display  
  Then the UI layer uses the base name `Mine` for that tile, regardless of the value of \(N\)

- Given a land tile with resource id `grain` and improvement level \(N\) where \(N\) is an integer between 1 and 4 inclusive  
  When the UI layer queries the tile's improvement name for display  
  Then the UI layer uses the base name `Farm` for that tile, regardless of the value of \(N\)

- Given a land tile with resource id `furs` and improvement level \(N\) where \(N\) is an integer between 1 and 4 inclusive  
  When the UI layer queries the tile's improvement name for display  
  Then the UI layer uses the base name `Fur post` for that tile, regardless of the value of \(N\)

- Given a land tile with no resource id and improvement level \(N\) where \(N\) is an integer between 1 and 4 inclusive  
  When the UI layer queries the tile's improvement name for display  
  Then the UI layer uses the base name `Improvement` for that tile

### Town and extraction

Each province has one **town** tile assigned at game init (see [capital-and-connectivity](capital-and-connectivity) § Town per province). A tile's resources are extractable only if the tile is **connected to the capital** per connectivity rules (**Road rule** or **Town rule**). **`townTileKey` does not by itself mean “connected”**; adjacency uses the Town rule in [capital-and-connectivity](capital-and-connectivity). **Town development level** (raised by Builder `upgrade_town` work) **limits yield** per § Extraction formula and town development cap; it **does not** decide connectivity. If multiple paths exist from a tile to the capital, the **maximum** path transport cap determines the transport constraint.

### Town manufacturing bonus (Refs #3872)

When `Province.townDevelopmentLevel` is **2** or **4**, connected raw extraction from **town-connected** tiles in that province can produce bonus manufactured commodities during the **Extraction** phase — no labour, no input consumption, no cargo cost for bonus output.

- **Multipliers (replacement):** level **2** → **1**; level **4** → **2**. Levels **1** and **3** grant none.
- **Recipe eligibility:** every recipe input commodity must be a **`rawMaterial`** per [commodity-catalog](commodity-catalog); tech gating matches Production phase (`ProductionRecipesCatalog.isRecipeAvailableForPlayer`).
- **Input:** this turn’s **actually extracted** raw quantities from **town-connected** tiles that also pass capital extraction rules. Overseas raw counts only when **cargo-delivered**; undelivered overseas raw does not feed bonus input.
- **Formula (per recipe, per province):** `bonusOutput = floor(limitingInputQty / 4) × multiplier`, where limiting input is `min` across recipe inputs of delivered town-connected raw in that province.
- **Overseas input.** A colony's town bonus is computed **after the crossing**, on cargo-delivered tons only: each delivered commodity is attributed to the provinces that grew it — multiplier descending (level 4, then level 2, then none), then tons descending, then region id, then province id ascending — and each province's delivered town-connected raw feeds the formula above ([DR-20261110-18](dr-20261110-18)).
- **Destination:** Great Powers → central stockpile; Minors/Tribes → system-authored world-market offers (parallel to raw auto-offers). Bonus manufactured output **does not consume cargo holds**. *Current product ([DR-20261110-32](dr-20261110-32), [DR-20261112-01](dr-20261112-01)): the Great Power destination ships at home and overseas. Each Minor or Tribe province whose town is at level 2 or 4 publishes its manufactures as a priority-1 auto-offer under the seller's faction id, sourced at the province town — no deed can buy that tile, so first right of refusal never claims town output. Minors and Tribes never research or build, so the only play path that raises their town is a Great Power's purchased land: the province's town stands at `min(4, 1 + deeds)` and rises when a Merchant's `purchase_land` completes there ([civilian-units](civilian-units) § Merchant).*

**Town-tile connectivity** (distinct from capital connectivity): tile `T` in province `P` is town-connected iff `T` is in `P` and either (a) **4-adjacent** to `P.townTileKey` (capital tile aliases town in capital provinces), or (b) reachable via a path of tiles in `P` with transport level ≥ 1. Capital connectivity remains prerequisite for any extraction.

**The crown reads its own estates and towns in the realm ([DR-20261115-12](dr-20261115-12), [DR-20261120-12](dr-20261120-12)).** **The press prints it ([DR-20261125-04](dr-20261125-04)):** the dossier's `upgrade_town` press carries the plan's price in its caption (`Upgrade Town · 4 lumber + 4 cast iron`), its wait and the town's own explanation in the tip, and the payoff below in a note under the button; a shut press keeps the note and prints the order's refusal there in the gate's ink, so the gate is read on the sheet a phone shows rather than in a hover. THE CROWN'S REALM's **Economy** view prints, per province, how many estates it holds, how many are **developed** (level ≥ 1), how many still have **room to raise** (below the lowest of the terrain cap, the study's cap and the level cap, and prospected where the deposit needs it), the units those estates gathered this turn and their **economic output** — `Σ output × WorldMarket.sell_price`, the harvest priced at today's sell — with the kinds gathered beside it; the view orders by total value or by one resource kind. The town that caps the yield sits on the same province's **Defence** row, and the step that raises it is the province dossier's own `upgrade_town` order: **THE CROWN'S TOWNS** sheet, its **Towns ›** door and its `B` key are gone. **The step names what the level pays ([DR-20261118-06](dr-20261118-06)):** under the price the dossier's `upgrade_town` row prints the level's payoff from this page's own bonus table and the recipe catalogue's `min_town` gate — `L2 pays 1 manufacture per 4 raw its own estates deliver · the Garments works need a level-2 town`, `L3 pays no manufacture — it is the road to L4`, `L4 pays 2 manufactures per 4 raw its own estates deliver · the Rum works need a level-4 town`. The works clause names the level the row **needs** rather than claiming this town opens it, because the gate is the crown's best town anywhere — a presence test, not a per-province count. A finished town and one a Builder is already raising print no payoff line: there is no level to price — and the dossier's press greys for the hand it sends, printing that wait under the button ([DR-20261125-05](dr-20261125-05)). **The province sheet prices the same ground ([DR-20261123-25](dr-20261123-25)):** under its estate rows the province dossier prints one harvest line in the realm's own terms — `Harvest · 12 units gathered · 640 ducats at today's sell · 2 to raise` — the units the province's own estates gathered, that harvest at the market's today's sell and how many estates still sit below their ceiling (`· no estate to raise` when none does, `nothing gathered yet` when the ground pays nothing yet). The rows are the estates ledger's own and the figure is the realm's Economy read, so the two sheets can never price two harvests; a province the crown owns no estate in prints no line, because a rival's money is not a reading the rules publish. It orders nothing.

**Acceptance criteria**

- Given a GP province at town development level **2** with **4 town-connected timber** extracted this turn, when the Extraction phase runs, then the System credits **+1 `lumber`** without consuming timber or labour.
- Given the same with level **4** and **4 timber**, when the Extraction phase runs, then the System credits **+2 `lumber`** (not +3).
- Given town development level **3**, when the Extraction phase runs, then the System credits **zero** town manufacturing bonus for that province.
- Given a tile is capital-connected but **not** town-connected, when Extraction runs, then raw may reach the stockpile but **does not** count toward town bonus input.
- Given a Minor province at level **2** qualifies for **+1 cigars**, when Extraction and World Market phases run, then the System emits a **system-authored offer** for cigars under that minor’s faction id.
- Given an overseas province at level **4** whose 8 town-connected timber are all delivered, when Extraction runs, then the System credits the timber **and** `+4 lumber` **and** `+4 paper` while spending **no extra hold**.
- Given the same province and holds that land only **3 timber**, when Extraction runs, then the System credits **no** town manufacturing bonus and the rest stays abroad.
- Given the crown opens the realm's **Economy** view, when the sheet reads the crown's provinces, then each row prints its estates, how many are developed, how many still have room to raise, the units gathered and their value at today's sell, and the row's town level is read on the **Defence** view, where the province dossier's own `upgrade_town` order is the only press that raises it — the separate towns sheet and its door are gone ([DR-20261120-12](dr-20261120-12)).

### Mineral Prospecting Gate

Iron, copper, tin, coal, silver, gold, gems, diamonds stay hidden until that court Prospects the tile ([DR-20261111-26](dr-20261111-26)); then extraction needs (a) connected and (b) prospected by that player. Non-minerals do not require prospecting. See [fog-and-exploration](fog-and-exploration).

### Transport Level (Per Tile)

**Road level** (the value stored per tile for roads/railroads/ports) is the **transport level** used in the formula "effective yield = min(production, transport level)". Each land tile has transport level in {0, 1, 2, 4}:

- **0** — not connected.
- **1** — primitive road.
- **2** — improved road (requires Road Construction tech + Engineer work order).
- **4** — port or railroad (requires Early Steam Engine and related techs + Engineer/Rail Builder work order).

Tech only **allows** building — it does not upgrade existing tiles. Ports and railroads both provide level 4. Railroads are a tech-gated road type; for connectivity they function like roads (tiles with road/railroad form paths). No separate "railroad" connectivity rule. Adjacent port tile grants level 4 to that tile. See [tech-tree-transport](tech-tree-transport), [capital-and-connectivity](capital-and-connectivity).

**The province sheet reads the port it has ([DR-20261125-06](dr-20261125-06)).** Every coastal province carries a quay site, but only a laid port carries level 4, so the dossier's **Port** row reads the work, not the site: `Harbour · <water> · Transport 4 — the quay and the estates beside it` where `LandWorks.province_has_port` holds, and on a bare coast the order that would change it — `No harbour on the Mar Caribe · a port brings Transport 4 — 5 lumber + 5 cast iron`, the port table's own price. A sealed harbour prints `sealed — no landfall, and its estates gather by road` ([capital-and-connectivity](capital-and-connectivity) § Blockade), inland ground stays `Landlocked`, and a sheet with no seated works names only the water because it cannot say whether a harbour stands. The observatory's province sheet reads the same home, so neither sheet names a harbour the works do not hold.

### Flow to Stockpile

Connected tiles' effective yields are summed by commodity. **Same-region:** added to owning player's stockpile. **Overseas:** sea transport step (cargo limit + priority). No per-province storage. See [stockpiles-and-production](stockpiles-and-production).

**Overseas delivery ([DR-20261109-17](dr-20261109-17)).** A Great Power's overseas region yields through that region's **port/road network** — no capital tile seeds connectivity abroad, so an unconnected overseas estate produces nothing to ship. The home fleet's cargo holds are shared with trade and **extraction claims them first**: each hold carries one ton of any commodity, and when the holds are short the **richest commodity per hold** ships first (commodities sort by base price descending, ties by id ascending). Delivered tonnage enters the central stockpile during Extraction. Undelivered tonnage is **not carried and not stored** — there is no per-province storage — and the turn summary reports what was left abroad. Home-region yield never needs a hold. **The port is the root ([DR-20261123-23](dr-20261123-23)).** A rival court raises that port before any other work on its overseas ground: while the region holds no port, the port is its Engineer's order outright, and an `earn` purse keeps it through the trim, because a road laid before the port connects nothing.

- Given a Great Power owns a connected overseas estate yielding `Q` tons and its home fleet has `H` free cargo holds this turn after its own imports and the overseas reservation  
  When the Extraction phase resolves  
  Then `min(Q, H)` tons of that commodity are delivered to the stockpile, richest commodity first, and the remainder is reported as left abroad.

### Capital tile grain bonus (Great Powers)

Each **Great Power** player with a non-null **`capitalTile`** receives a fixed quantity of **`grain`** added to **land** (same-region) extraction totals **every Extraction phase**. The default amount is **5** per turn (`capitalTileGrainBonusPerTurn` in program-level `StartingResourcesConfig`, copied onto `Game` at setup for saves). This bonus is **not** tied to terrain resources on the capital tile (capital tiles remain non-extractable per § Extraction Formula) and applies **unconditionally** — it does **not** require connectivity, blockade state, or overseas paths. Minor Nations and Tribes do not use this rule (they are not `Game.players`). Scenarios may set the bonus to **0** via starting-resources config.

**Acceptance criteria**

- Given a Great Power player with `capitalTile` set and `Game.capitalTileGrainBonusPerTurn` equal to a non-negative integer **B**  
  When the System runs `computeExtraction` for that game state  
  Then that player's **land** extraction totals include **B** additional units of commodity id `grain`, even when that player's connected tile set is empty.

### Ration estates (Great Powers, [DR-20261116-10](dr-20261116-10))

A Great Power's **ration estates** — the estates whose commodity is `grain` or `meat` — yield **double per effective level**: a connected estate whose § Extraction formula yield is `Y` pays `2 × Y`. The multiplier applies after the whole § Extraction formula (improvement level, tech cap, terrain hard cap, transport caps, town-development cap) and joins the same totals the § Flow to Stockpile step sums. Every other commodity keeps its published yield, and **Minor Nation and Tribe tiles keep the single-unit yield**: the non-GP extraction totals below (the auto-offer book in [world-market](world-market) § Minor and tribe auto-sell) are unchanged, so the doubling never reaches the market's supply side. The reading surfaces agree — the map lens and the estates ledger print the doubled per-level yield the phase pays.

**Acceptance criteria**

- Given a Great Power owns a connected grain (or meat) estate whose § Extraction formula yield is `Y`  
  When the Extraction phase resolves  
  Then the estate contributes exactly `2 × Y` to that commodity's stockpile total.

- Given a Great Power owns a connected estate of any non-food commodity (timber, wool, horses, iron, …)  
  When the Extraction phase resolves  
  Then the estate contributes exactly its formula yield — no doubling.

- Given a Minor Nation or Tribe owns a connected estate  
  When non-GP extraction runs  
  Then the estate contributes exactly its § Non-Great-Power extraction yield — the ration-estate doubling never applies to the auto-offer book.

### Non-Great-Power extraction (Minor Nations and Tribes)

Minor Nations and Tribes are **not** `Game.players` (they do not hold a `Player` stockpile and never submit orders per [factions](factions)). Their extraction is computed by a parallel function on the same per-tile formula, with three differences from Great Power extraction:

1. **Tech cap:** Minors and Tribes do **not** research tech. Their per-tile production uses **`defaultExtractionCap = 1`** for every resource — no per-resource cap unlock, no scalar override. The improvement level on a non-GP tile is therefore clamped to **`min(improvementLevel, 1)`** before the transport-cap step in § Extraction formula and town development cap. Starting developed tiles seeded per [factions](factions) § Starting developed resources (Minor Nations and Tribes) are at improvement level **1** by design, so this clamp does not reduce baseline yield.

2. **Prospecting:** Minors and Tribes do **not** have Explorers and never prospect. **Mineral resources** (iron, copper, tin, coal, silver, gold, gems, diamonds) on non-GP tiles are **always excluded** from non-GP extraction (the § Mineral Prospecting Gate's "(b) prospected" arm can never be satisfied). Non-mineral resources (grain, meat, wool, horses, timber, sugarCane, tobacco, cotton, furs, spices) follow the same formula as GPs.

3. **No overseas, no capital-tile grain bonus:** Minors are Old-World-only and Tribes are New-World-only per [factions](factions); every tile a non-GP faction owns is in the **same region** as that faction's capital. Non-GP extraction therefore produces **land-only** totals — no overseas bucket, no naval-interception interaction, no cargo allocation. The `capitalTileGrainBonusPerTurn` (Great-Power-only by definition above) is **not** added to non-GP totals.

Connectivity resolution for non-GP factions is specified separately under [capital-and-connectivity](capital-and-connectivity); the non-GP extraction function takes a per-faction `ConnectivityResult` as input so the connectivity resolver and the extraction pipeline remain decoupled.

Non-GP extraction totals are returned per-faction-id (minor or tribe id) and are consumed by the World Market phase as system-authored offers — they are **not** added to any `Player.stockpile` and do **not** flow through Riches-to-treasury, Consumption, or Production. The full auto-offer flow is specified in [world-market](world-market) § Minor and tribe auto-sell.

**Acceptance criteria**

- Given a Minor Nation `m` with a `capitalProvinceId` in region `OW`, a connected non-mineral resource tile with improvement level `L ≥ 1`, transport cap `T ≥ 1`, and the province's `townDevelopmentLevel` is `D`  
  When the System runs non-GP extraction for `m`  
  Then `m`'s extraction totals for that resource's commodity include exactly `min(min(L, 1), T, D')` units, where `D' = D` if the tile is in `m`'s capital province (or a non-capital province with port town connected to capital per § Extraction formula and town development cap) and `D' = ∞` otherwise

- Given a Tribe `t` with a `capitalProvinceId` in region `NW` and a connected **mineral** resource tile (iron, copper, tin, coal, silver, gold, gems, or diamonds) of any improvement level  
  When the System runs non-GP extraction for `t`  
  Then `t`'s extraction totals do **not** include any units for that mineral commodity (minerals are excluded for non-GP factions because Minors and Tribes never prospect)

- Given a Minor Nation `m` with `capitalTile` set and `Game.capitalTileGrainBonusPerTurn` equal to a non-negative integer `B`  
  When the System runs non-GP extraction for `m`  
  Then `m`'s extraction totals do **not** include the `B` grain bonus (the bonus is Great-Power-only); `m`'s grain total is determined solely by connected grain tile yields

- Given the System runs non-GP extraction for any Minor Nation or Tribe  
  When the function returns its result  
  Then every per-faction totals map produced contains only **land** quantities (no overseas bucket), and the function does **not** invoke sea-transport allocation, naval interception, or `Player`-stockpile mutation

### Improvement Build Eligibility (Builder)

A Builder may build an improvement on a tile only if: (a) the tile has a **resource** (per terrain/ruleset; no improvement on empty tiles), (b) the tile's improvement level is below the **max improvement level** (4), and (c) the **next** improvement level (current + 1) does not exceed the player's **effective extraction cap** for that tile — the tech-allowed cap (see [tech-and-extraction-cap](tech-and-extraction-cap)) further clamped by any **terrain hard cap** (see § Terrain extraction hard caps (scrub forest timber)). The order engine rejects build_improvement work orders when the tile has no resource, when the player lacks sufficient tech to build the next level, or when the terrain hard-caps the resource below the next level (e.g. raising scrub-forest timber above level 1).

### Improvement Build Costs (Builder)

| Level | Material Cost | Output |
|---|---|---|
| 1 | 1 lumber + 1 cast iron | 1 resource/turn |
| 2 | 4 lumber + 4 cast iron | 2 resources/turn |
| 3 | 8 lumber + 8 cast iron | 3 resources/turn |
| 4 | 16 lumber + 16 cast iron | 4 resources/turn |

**Town upgrades** (`upgrade_town`) use the same material table and target-level
turn count as an **interim** ruleset choice until a town cost row is published
([DR-20261109-18](dr-20261109-18)). A finished order adds its level to what the
town held when the crew started; it never lowers a town raised while the crew
was at work (a Great Power seat moved to the province is set to 4 —
[capital-and-connectivity](capital-and-connectivity) § Capital province town
development).

**H8 feedstock bootstrap (level 1 only).** When the feedstock-extraction gate is active for a player (`feedstockExtractionResourceIdsForPlayer` non-empty; see economy-planner _(CT AI spec; out of wiki scope)_ § H8-extraction) and the Builder targets an **unimproved** tile whose resource id is in that gate set, the level-0 `build_improvement` cost may omit material inputs under two waivers:

1. **`castIron` waiver** — while the stockpile holds at least **1 lumber** but **fewer than 1 cast iron**, omit **cast iron** (breaking the circular dependency where extracting `timber` / `iron` to produce cast iron itself requires cast iron).
2. **`lumber` waiver** — on an unimproved **improvement-input** feedstock tile (`timber` / `iron` under the seller- or supplier-side improvement-input gates; not the regiment-build-input `wool` / `cotton` fabric feedstock), while the stockpile holds **fewer than 1 lumber** and **fewer than 1 cast iron**, omit **lumber** as well (breaking the lumber circular dependency where improving the seller's own `timber` tile to source `lumber` requires `lumber` the seller does not yet hold). When both waivers apply on that tile class, the level-0 cost is **empty**.

Once the player holds enough lumber, only the `castIron` waiver may apply. Once both inputs are affordable, or the gate is inactive, or the tile is not an unimproved feedstock resource, the full **1 lumber + 1 cast iron** cost applies. Authoritative logic: `feedstockBootstrapBuildImprovementLumberWaived`, `feedstockBootstrapBuildImprovementCastIronWaived`, `feedstockBootstrapBuildImprovementEffectiveCost`, and `WorkOrderCostCalculator` in `CT/`logic``.

- Given a player whose feedstock-extraction gate is active, an unimproved `timber` resource tile, stockpile `{lumber: 1, castIron: 0}`, and a `build_improvement` work order on that tile at improvement level 0, when the system validates material cost, then the required commodities are `{lumber: 1}` only.
- Given the same gate active, the same `timber` tile, and stockpile `{lumber: 0, castIron: 0}`, when the system validates material cost, then the required commodities are `{}` (both waivers — first feedstock-tile bootstrap).
- Given the same player and tile but stockpile `{lumber: 1, castIron: 1}`, when the system validates material cost, then the required commodities are `{lumber: 1, castIron: 1}` (negative control — waivers clear once both inputs are affordable).
- Given a player whose feedstock-extraction gate is **inactive** and stockpile `{lumber: 1, castIron: 0}`, when the system validates a level-0 `build_improvement` on any tile, then the required commodities remain `{lumber: 1, castIron: 1}`.

### Road Costs (Engineer)

1 lumber + 1 cast iron per tile (transport level 1). **Improved road (level 2):** requires **Road Construction** tech; validation and completion must check tech before setting road level to 2.

### Railroad Costs (Rail Builder)

2 lumber + 2 steel per tile (authoritative values in `work_order_costs.dart`).

### Port Placement

One port per seaboard (seaboard = one sea zone adjacent to the province). Province with two seaboards: overseas connectivity requires a port on the seaboard with a sea path to the capital's sea.

### Fort Costs

See [siege-mechanics](siege-mechanics).

1 extra turn per build level, capped at 3 turns.

### Commodities in the Game

Extractable commodities are exactly the same as in Imp2. See [commodity-catalog](commodity-catalog).

---

**Economic output (DR-20261120-12).** The realm's **Economy** view prices a province's harvest: **economic output** is the totality of the **market value** of the resources its estates extracted this turn, priced at the **current sell** price — `Σ output × WorldMarket.sell_price(commodity)` over the estates ledger's own rows, so the figure is the one the market would pay for that harvest today and never a base-price guess. It reads `output`, which the Extraction phase pays, so an estate gated by a road, a survey or a transport cap contributes nothing to the figure until it pays.

## Configurable Values

| Parameter | Default | Notes |
|---|---|---|
| Max improvement level | 4 | |
| Transport levels | 0, 1, 2, 4 | |
| Improvement cost scaling | 1, 4, 8, 16 per level | lumber + cast iron |
| Road cost | 1 lumber + 1 cast iron | Per tile |

---

## Interactions

- Province and tile identity: [world-model-identity](world-model-identity)
- Connectivity: [capital-and-connectivity](capital-and-connectivity)
- Stockpile flow: [stockpiles-and-production](stockpiles-and-production)
- Transport tech: [tech-tree-transport](tech-tree-transport)
- Fog/prospecting: [fog-and-exploration](fog-and-exploration)
- Development resolution: see program/development-resolution.md
- Tile generation: [tile-map-and-generation](tile-map-and-generation)

---

## Acceptance Criteria

- Given a land tile with improvement level N (0-4) in an owned province
  When the system computes extraction for that tile
  Then the production equals min(N, owner's tech-allowed max level for that terrain/resource)

- Given a connected land tile in a Great Power's **capital province** with production `P` (from improvement and tech cap), path transport cap `MinTransport`, and that province's `townDevelopmentLevel` equal to `4`
  When the system computes effective yield for that tile on turn 1
  Then the effective yield equals `min(P, MinTransport, 4)` and any non-mineral resource (e.g. grain from a level-1 farm with tech cap ≥ 1) contributes at least what connectivity and transport allow up to that cap

- Given a connected land tile in a **non-capital** province with production `P`, path transport cap `MinTransport`, and **a road/rail path** from that tile to the capital as in § Extraction formula and town development cap
  When the system computes effective yield
  Then **town development level does not reduce** the effective yield: the yield equals `min(P, MinTransport)` (subject to tile transport rules)

- Given a connected land tile in a **non-capital** province with production `P`, path transport cap `MinTransport`, **no** road/rail path from that tile to the capital, connectivity **only** via **Town rule**, province town development level `D`, and the province **town tile is a port** connected to the capital per [capital-and-connectivity](capital-and-connectivity)
  When the system computes effective yield
  Then the effective yield equals `min(P, MinTransport, D)`

- Given a connected land tile in a **non-capital** province with production `P`, path transport cap `MinTransport`, **no** road/rail path from that tile to the capital, connectivity **only** via **Town rule**, and the province **town is not** a port connected to the capital
  When the system computes effective yield
  Then **town development level does not reduce** yield: the effective yield equals `min(P, MinTransport)`

- Given a new game where each Great Power receives four bootstrap `grain` tiles at improvement level `1` in the capital province per [tile-map-and-generation](tile-map-and-generation) § Great Power starting grain (bootstrap), and the per-resource grain extraction cap is **1** when no grain-cap gathering tech is unlocked per [tech-and-extraction-cap](tech-and-extraction-cap)  
  When the system runs the **first** Extraction phase after setup  
  Then each Great Power's extraction totals include **exactly 8** units of commodity `grain` from those four tiles — each is a ration estate paying `2 × 1` per § Ration estates — plus the flat `5` grain of § Capital tile grain bonus, so the land/same-region bucket reads **13**, absent unrelated rules that would remove connectivity

- Given a player attempts to build a level 2 road (transport level 2) on a tile
  When the system validates the build_road work order
  Then the system checks that the player has the Road Construction tech; if not, the order is rejected

- Given a tile with a resource that requires prospecting (iron, copper, tin, coal, silver, gold, gems, or diamonds)
  When the system evaluates whether that resource can be extracted
  Then the system requires both (a) the tile is connected to the capital and (b) the player has prospected that tile

- Given a player submits a build_improvement work order for a tile that has no resource (resource id missing or empty)
  When the order engine validates the work order
  Then the system rejects the order with reason that the tile has no resource

- Given a player submits a build_improvement work order for a tile whose next improvement level (current + 1) would exceed the player's tech-allowed extraction cap
  When the order engine validates the work order
  Then the system rejects the order with reason that the player lacks sufficient tech to build the next level

- Given a Builder civilian unit completes a build_improvement work order on a tile
  When the system applies the work effect
  Then the tile's improvement level increases by 1, up to the tech-allowed max for that terrain/resource

- Given a Builder civilian unit completes an upgrade_town work order on a province's town tile
  When the system applies the work effect
  Then the province's town development level increases by 1

- Given an Engineer civilian unit completes a build_road work order on a tile with transport level 0 or 1
  When the system applies the work effect
  Then the tile's transport level is set to 1 (or 2 if the player has Road Construction tech)

- Given a Rail Builder civilian unit completes a build_rail work order on a land tile with transport level 1 or 2, per-tile terrain is available from the tile map, and the player has the transport technology required for that terrain per [tech-tree-transport](tech-tree-transport)
  When the system applies the work effect
  Then the tile's transport level is set to 4 (railroad) and 2 lumber and 2 steel are consumed for that work order per ruleset cost

- Given a player submits a build_rail work order when the tile has transport level 0, or terrain data is missing for that tile, or the player lacks the rail tech required for that tile's terrain
  When the system validates the work order at submit time
  Then the system rejects the order with a clear reason

- Given a player has multiple paths from a tile to the capital
  When the system computes transport level cap for that tile's extraction
  Then the system uses the maximum transport level among all valid paths

- Given an overseas province has an owned port tile adjacent to a sea zone and that sea zone has a valid path to the capital sea (subject to blockade)
  When the system evaluates connectivity for overseas extraction
  Then that province is considered connected via sea transport using that port regardless of the province `townTileKey` location

- Given a fixed game state where ownership, roads/rails, ports, sea topology, blockade status, and all `townDevelopmentLevel` values are unchanged, and only a province `townTileKey` value changes coordinate
  When the system recomputes connectivity and extraction
  Then tiles that were connected **only** via **Town rule** to the old town coordinate may become disconnected or connect differently; `townDevelopmentLevel` **alone** still does not define connectivity

- Given a tile's improvement level, transport level, or town development level changes
  When the next production phase runs
  Then extraction recalculates using the updated values

- Given the crown opens the realm's **Economy** view
  When the sheet reads the crown's provinces in both charts
  Then each row names how many estates the province holds, how many are developed (level ≥ 1), how many still have room to raise (below the lowest of the terrain hard cap, the study's cap and the level cap, and prospected where the deposit needs it), the units the estates gathered this turn and their **economic output** — that harvest priced at today's sell, `Σ output × WorldMarket.sell_price(commodity)` — and the view may be ordered by total output or by one resource kind (timber / ore / riches / farm), highest first.
