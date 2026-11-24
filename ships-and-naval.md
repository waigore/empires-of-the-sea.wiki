# Ships and Naval

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Fleet location: in port vs at sea

A fleet's location is either **in port** or **at sea**:

- **In port:** The fleet is **attached to a province** (docked at that province's port). The fleet is not in a sea zone; it is at the province. Only **one** location type applies: in port at province P (we do not distinguish which port/seaboard when a province has multiple).
- **At sea:** The fleet is in a **sea zone** (no province attachment). Movement between sea zones uses topology S↔S; entering or leaving port uses P↔S (dock or undock).

**Docking rule:** A fleet may only go **in port** at a province **owned by the fleet's owner**. A fleet cannot dock at an enemy or neutral province.

Topology provides P↔S (province–sea zone) and S↔S edges; see [map-topology](map-topology).

---

## Missions and Movement

Each fleet can either **move** or perform **one mission** per turn, never both. A squadron's station, its cargo and its strength read in the crown's **muster roll** ([military-armies](military-armies) § The muster roll, [DR-20261113-16](dr-20261113-16)):

- **Move:** For a fleet **at sea:** S↔S or move to a port (dock at an **owned** province adjacent to current sea zone). For a fleet **in port:** move to an adjacent sea zone (undock). Resolves in the Movement phase.
- **Patrol:** Fleet **at sea** remains in its current sea zone and attempts to **intercept hostile fleets** moving through that sea zone (including enemy patrols/blockaders).
- **Blockade:** Fleet **at sea** targets a specific enemy **province**; the blockading fleet must be in a **sea zone adjacent to that province's port**. It attempts to **intercept hostile fleets** that **enter that sea zone** (e.g. when they leave port into that zone). Higher interception chance than Patrol. Ships in port at the blockaded province remain in port; when they **leave port into the same sea zone** as the blockading fleet, interception is resolved like any other fleet entering that zone. A rival court posts a blockade only in water its own chart holds ([DR-20261110-23](dr-20261110-23)). **The port gates the water ([DR-20261124-05](dr-20261124-05)).** A coast that turns a corner runs along two waters, and only the one its harbour faces holds a blockade (`NavalMovement.port_sea_zones`): the dossier's `Blockade <province>` rows and the rival pass name that water alone, and a station held in the other water reads no station, seals no port, cuts no harvest and raids no trade.
- **Beachhead:** Fleet **at sea** establishes a landing site on a hostile coastal province, enabling overseas invasion on the following turn; the fleet is exposed to interception while on beachhead duty. A beachhead is **valid for exactly one full turn after it is created**: during the next turn's Movement and Combat phases, land units of the same faction may invade that province from eligible adjacent tiles or sea zones; after the associated invasion is resolved (or if no invasion occurs that turn), the beachhead marker for that province expires.
- **Defend (no mission):** Fleet **at sea** stays in place and avoids actively seeking combat; it can still be attacked or drawn into combat if enemy fleets patrol/blockade the same zone.

Mission choice is per fleet and stored with the fleet state. **Naval combat occurs only in sea zones**; fleets in port do not participate in combat until they leave port. Details of interception and retreat are specified below and in naval-movement-resolution _(CT program spec; out of wiki scope)_. **Current product ([DR-20261109-13](dr-20261109-13), [DR-20261109-16](dr-20261109-16)):** `Move`, `Patrol`, `Blockade`, `Beachhead` and `Defend` ship; interception, retreat and cargo raids use the formulas below. **The dossier names the sail the court would order ([DR-20261120-04](dr-20261120-04)).** Under the station note, the fleet dossier prints in gold the order the published naval policy would give this squadron this turn — the water she would enter and the strength the court counted there (`The court would sortie into the Mar Caribe — a hostile squadron there, counted at 26 strength.`), the first leg toward a hostile coast to work its trade, the harbour she would dock at or the leg home (`The court would dock her at Madrid.`), and, where the policy carries one, the reason it turns her for home (`— the holds come first, and the crown keeps none ashore`, `— two fronts, so the court opens no new raid`). The line is the AI seat's own call (`AiNavalPlanner`), read for the crown on its own chart, footing and roster: a rival's squadron, one that has already sailed and a court with no planner carry none — a squadron carrying a host is the expedition pick's, below — and the line reads nothing it would not order. It is a reading — nothing is moved, stationed, spent or rolled, and the crown still gives the order.

**The dossier names the step the court's expedition would take ([DR-20261122-20](dr-20261122-20)).** A squadron carrying a host is the invasion planner's, so the naval pick steps aside for her and the same gold line prints, in the rule book's own names, the step the published invasion policy would take this turn — the water she sails (`The court would sail the expedition for the Mar Caribe.`), the Passage she crosses (`The court would cross the Passage with the host aboard.`), the coast she marks (`The court would mark a beachhead on the coast of Coro — the landing opens next turn.`) and, once the site is ready, the landing it opens (`The court would land the host at Coro.`). The reading is `AiBindCampaign.invasion_plan`, the call the rival pass and the Auto seat already make, asked for this crown on its own chart, relations, roster and charted water, so it can name no step the rules would refuse; the pass plans one expedition a court, so only the lowest-id squadron carrying a host answers, as she does for the pass. A squadron with no host aboard keeps the naval pick, and a rival's squadron, one that has already sailed, an observer session, a decided campaign and a session with no planner or host roster print no expedition line. **The coast it would mark wears the mark:** that coast's press in the mission block leads with `▸` and the block's caption prints `MISSIONS · ▸ court` while the mark stands, read off the step's own id; a landing names the site already marked, which is no row, so no other press wears it. It is a reading — nothing docks, embarks, sails, crosses, marks a coast or lands a host, and the crown still gives the order.

---

## Ship Types

**Merchant:** Carrack, Fluyte, Trader, Galleon, Indiaman, Clipper, Merchant Steamship.

**Warship:** Sloop, Frigate, Ship-of-the-Line, Raider, Ironclad.

Tech unlocks per [tech-tree-naval](tech-tree-naval). Cargo holds determine transport/trade capacity (home fleet); firepower (FRP), range (RNG), armour (ARM), hull (HULL), and movement (MV) determine naval combat and interception effectiveness.

### Ship build economy (canonical)

**Source of truth:** The tables below are the authoritative build costs for naval `BuildUnitOrder` validation and deduction. Implementation (`ShipEconomyCatalog` and related code) MUST match these values. Commodity ids use the [commodity-catalog](commodity-catalog) canonical strings (`lumber`, `fabric`, `castIron`, `coal`).

**Scaling:** Costs increase with the **unlocking tech era** (1–4) from [tech-tree-naval](tech-tree-naval). Merchants emphasize **treasury + cargo** progression; warships emphasize **hulls and combat materials**. Steam-era hulls add **cast iron** and/or **coal**.

**Treasury scale:** `build_treasury_cost` values are the prior Phase 5 baseline multiplied by **100**.

**Frozen baseline (do not change without explicit design pass):** `carrack` and `fluyte` treasury and material rows match the original Phase 5 catalog.

| ship_type_id | role | unlock era | build_treasury_cost | build_inputs |
| --- | --- | ---: | ---: | --- |
| carrack | merchant | (none — always buildable) | 8000 | `lumber`×2, `fabric`×1 |
| fluyte | merchant | 1 | 6000 | `lumber`×1, `fabric`×1 |
| sloop | warship | 1 | 5500 | `lumber`×1, `fabric`×1 |
| trader | merchant | 2 | 7500 | `lumber`×2, `fabric`×2 |
| galleon | merchant | 2 | 9500 | `lumber`×3, `fabric`×2 |
| indiaman | merchant | 2 | 11000 | `lumber`×3, `fabric`×3 |
| frigate | warship | 3 | 10500 | `lumber`×2, `fabric`×2 |
| raider | warship | 3 | 11500 | `lumber`×2, `fabric`×1, `castIron`×2 |
| ship_of_the_line | warship | 3 | 16500 | `lumber`×5, `fabric`×3 |
| clipper | merchant | 4 | 13500 | `lumber`×3, `fabric`×3 |
| merchant_steamship | merchant | 4 | 15500 | `lumber`×2, `fabric`×2, `coal`×3 |
| ironclad | warship | 4 | 21000 | `lumber`×2, `fabric`×2, `castIron`×5 |

Every `ship_type_id` that appears in any `shipUnlockIds` entry in the global tech catalog MUST have exactly one row in this table. `carrack` MUST NOT appear in `shipUnlockIds` (no unlocking tech).

**Buildability ([tech-tree](tech-tree) § Ship buildability).** A hull is launchable when she has no unlocking tech, when that tech is in the court's `techUnlocked`, or when the court already flies — or has flown — her type: a hull once in the crown's own water may be replaced without her study, so a court that starts with a Sloop is never left with no fighting hull to lay by losing her (issue #484). The crown's yard and a rival's yard read one gate, so neither court can launch a hull the other cannot.

**UI display labels:** Player-facing ship type names for lists use `shipTypeDisplayName` in `game data package/lib/src/ship_type_display_name.dart`, aligned with this roster. New ship types must appear in `NavalStatsCatalog.byId` and that map (tests enforce coverage).

### Ship muster and the breaker's yard

See [DR-20261109-01](dr-20261109-01).

- **Launching a hull:** each ship takes **one peasant** from the pool at launch besides its build cost row above ([workers-and-population](workers-and-population) § Peasant reservation).
- **Launch completion:** a launch is a `BuildUnitOrder` — queued in the Orders phase, paid and delivered at the capital slip in the Build/work pass at the turn's close, and she sails with the next Orders phase. The crown's [Gazette](the-gazette) § Item catalog announces the launch the turn it lands; an order the turn cannot keep is refused at resolution and never printed.
- **The slip files its whole line in one press (current product, [DR-20261118-08](dr-20261118-08)).** The fleet dossier's **Shipyard** drawer carries one **Launch all ready (n)** press under its launch rows: the first tap arms and names the view's count, the second files one order for every ready type in the yard's own order — and the armed face names the count the walk carries (`Confirm — launch 1 of 3 hulls`), not the view's ([DR-20261118-21](dr-20261118-21)), and the court reads one receipt (`3 hulls are laid down for 19,500 ducats · 4 Lumber · 3 Fabric · 3 workers — they launch next turn`, or `2 of 4 hulls are laid down for … — the next waits: Insufficient treasury`). **The count is what the crown can pay for now and nothing already claims**: a hull type with an order waiting is neither counted nor re-filed, while its own **Launch** press still orders another. **The walk reserves what the earlier orders spend** — the queue's peasant, and the cash and the materials as it goes — so it never files a launch the Build/work pass would refuse, stops at the first refusal the rules give and files at most 64 hulls. Each order is a row's own order and nothing else: prices, materials, study gates, the flown-craft gate, the peasant and the phase stay as published. Away from the crown's capital port the press lays down nothing, the same gate the rows print. A single row's **Launch** stays one tap, and the breaker's arm is untouched.
- **The slip prices the line before it is pressed (current product, [DR-20261118-11](dr-20261118-11)).** Under its launch rows, above the one press, the drawer prints what the whole line costs and the purse it leaves — `19,500 ducats · 4 Lumber · 3 Fabric · 3 workers — the purse keeps 500 of 20,000.` — or, when the walk stops short, what waits instead: `28,000 ducats · 6 Fabric · 6 Cast Iron · 1 Lumber · 4 Horses · 6 workers — 1 of 7 waits: Insufficient treasury.` **The figure is the walk's own**: the same ready rows, in the yard's order, each priced against the ledger the orders before it leave, stopping at the first refusal, so the sum can never promise a hull the press would not file, and the rows in the plate's own catalogue labels (`RaiseBatchSum`; `FleetYard.batch_plan`). The receipt says what it paid (`3 hulls are laid down for 19,500 ducats · 4 Lumber · 3 Fabric · 3 workers — they launch next turn`). A crown that presses nothing pays nothing: no launch, price, gate, queue or phase moves.
- **The yard names the hull, not only her price (current product, [DR-20261117-15](dr-20261117-15)).** Every launch row of the fleet dossier's **Shipyard** prints, under her price, her own combat line and the holds her class carries — `FRP 2 · RNG 1 · ARM 1 · HULL 2 · MV 2 · 2.8 strength · 3 holds for the world market` for a carrack, `… · No holds — she fights in the line` for a frigate. The figures are § Ship combat and cargo stats' own (`NavalStrength.hull_line` and `ShipStats.entry(type).cargo`) — a carrack's `2 × 1.0 + 1 × 0.4 + 1 × 0.15 + 2 × 0.1 = 2.75`, printed to one decimal from § Naval Strength Aggregation Formula's weights, and the words are the ones THE CROWN'S NAVY and the break-up row already print for a hull afloat, so a hull reads alike whether it is being bought, kept or broken up. A hull the crown **cannot launch yet** keeps her line under the study or the stores that hold her back, because the research that opens her is planned against her numbers. Nothing a launch costs, waits on or delivers moves.
- **The slip names the hull the court would lay (current product, [DR-20261121-02](dr-20261121-02)).** The fleet dossier's **Shipyard** drawer prints, in gold under its **LAUNCH A HULL** heading and above the rows whose prices it answers, the hull the published navy claim would lay down — or, while the yard refuses, the hull it is saving for with the gate that holds her back: `The court would lay a Sloop — 5,500 ducats · 1 Lumber · 1 Fabric · 1 worker.`, `The court is saving for a Sloop — the study Navigation opens her.`, `The court is saving for a Sloop — the purse holds 2,400 ducats of 5,500 ducats.`, `The court would lay a Sloop — the yard cannot: Insufficient materials.` A yard that refuses with the purse already full names the gate that actually holds her — the stores or the pool, in the yard's own words — so a funded court is never told it is saving. The reading is `AiNavy`'s own — the `due` claim the rival pass lays its hull from, the `laying` gate the yard, the ledger and that pass share, and the `saving_type` / `unlock_tech` door the chest waits on — so it can name no hull the slip would refuse and no study the college would not open; the price is the row's own `ShipEconomy.cost_text`, and the study is the same display name the college's counsel prints ([DR-20261121-01](dr-20261121-01)). A court that means to lay no hull (a navy that matches its enemies, or peace with a fleet), a catalogue that opens no warship to save for, a decided campaign and a session with no planner carry no line, and a rival's slip carries none. Nothing is launched, queued, paid or saved: the crown still presses her own **Launch**, and the drawer's sum and one press stay the slip's own. **The row the line names wears the mark:** the hull the claim answers leads her name with `▸` ([DR-20261122-12](dr-20261122-12)), keyed off the same pick the line is worded from, while every other hull keeps her plain name; a rival's slip carries no line and no mark. The sentence that says what that mark means stands directly under the claim — `A ▸ marks the hull the court would lay this turn.` — while the claim names a hull, because the slip keeps no footer ([DR-20261123-08](dr-20261123-08)).
- **Breaker's yard (Orders phase):** the owner may break up **one hull** of a fleet, in port or at sea. The hull is removed and **one peasant** returns to the pool; no materials or treasury are refunded. An emptied squadron retires (its marker leaves the map). Own colours only; refused once the campaign is decided or halted.
- **Confirmation once:** breaking up a hull **asks once** — first tap arms and relabels, second tap scraps; an expired arm does nothing ([military-armies](military-armies) § Dismissing regiments).
- **Public ship strength:** the ship term of the court docket is Σ FRP over the faction's hulls, the same public number shown beside land strength.

### Ship food upkeep (canonical)

**Source of truth:** Per turn, each ship consumes **2 food units** (grain/meat, same stockpile abstraction as land military upkeep). Values are stored on `ShipEconomyEntry.foodUpkeep` in game data package (currently **2** for every row). A ration trim was prototyped and **measured a regression** — the trim stays off ([DR-20261116-10](dr-20261116-10)). Consumption phase order and invalid-id behavior: [workers-and-population](workers-and-population) § Consumption and Production.

**The squadron names the rations ([DR-20261124-15](dr-20261124-15)).** The fleet dossier prints, under the strength line the draw rests on, the share of the crown's hulls the last Consumption fed and the band every sea battle reads — `Rations · the whole fleet fed · sea battles fight at full morale`, `Rations · 60% of the hulls fed · sea battles fight at 0.75 morale` — because [workers-and-population](workers-and-population) § Consumption scales naval strength by the same morale multipliers land combat reads, so a fleet fed short fights short. The figures are the ledger's filed `navy_feeding` and `ArmyModifiers`' one ladder, so the band can name no morale the sea would not; a rival's squadron, or a session with no ledger, prints none.

### Ship combat and cargo stats (canonical)

**Source of truth:** The table below defines per-ship **FRP**, **RNG**, **ARM**, **HULL**, **MV**, **interceptRating**, **fleeRating**, and **cargoHold** for naval combat, interception, and home-fleet cargo (`NavalStatsCatalog` and related code MUST match). **Warships** use `cargoHold = 0` (they do not contribute merchant cargo capacity). **Merchants** use `cargoHold ≥ 1`.

**Scaling:** Stats generally increase with unlock era; fast interceptors (sloop, frigate, raider) emphasize **interceptRating**, **fleeRating**, and **MV**; line ships emphasize **FRP**, **ARM**, and **HULL**.

**Frozen baseline:** `carrack` and `fluyte` rows match the original Phase 5 catalog.

| ship_type_id | role | FRP | RNG | ARM | HULL | MV | intercept_rating | flee_rating | cargo_hold |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| carrack | merchant | 2 | 1 | 1 | 2 | 2 | 1 | 2 | 3 |
| fluyte | merchant | 1 | 1 | 1 | 1 | 2 | 1 | 3 | 4 |
| sloop | warship | 2 | 2 | 1 | 2 | 3 | 4 | 4 | 0 |
| trader | merchant | 1 | 1 | 1 | 2 | 2 | 1 | 3 | 5 |
| galleon | merchant | 2 | 1 | 2 | 4 | 2 | 1 | 2 | 6 |
| indiaman | merchant | 2 | 2 | 2 | 5 | 2 | 1 | 2 | 8 |
| frigate | warship | 4 | 3 | 2 | 4 | 3 | 5 | 4 | 0 |
| raider | warship | 3 | 2 | 2 | 3 | 4 | 6 | 5 | 0 |
| ship_of_the_line | warship | 6 | 4 | 4 | 8 | 2 | 2 | 1 | 0 |
| clipper | merchant | 1 | 2 | 1 | 3 | 4 | 2 | 4 | 7 |
| merchant_steamship | merchant | 2 | 2 | 3 | 5 | 3 | 1 | 3 | 9 |
| ironclad | warship | 5 | 3 | 8 | 6 | 3 | 2 | 2 | 0 |

---

## Ship instances (hulls)

Like military and civilian **units**, each ship **hull** in play has a **stable unique instance id** for the life of the save.

- **Fleet state:** Each fleet holds an ordered list of instances `{ id, typeId }` (catalog type, e.g. `carrack`). UI counts such as “carrack × 3” are **aggregations** of distinct hulls that share the same `typeId`.
- **Minting:** New hulls use ids `ship_<n>`; `WorldState.nextShipInstanceSeq` must stay consistent (at least the next free index; implementations may infer from existing ids on load). Legacy saves that stored only repeated `shipTypeIds` strings **must** migrate to instances without collapsing duplicate types into one hull.
- **Split / combine:** Operations move **whole instances** between fleets. The same `id` must never appear in two fleets. Combine **appends** source fleets’ instance lists onto the target fleet’s list (order preserved per source order); split **partitions** instances by id.

**Current product (Empires of the Sea).** The split is a **player order** ([DR-20261116-12](dr-20261116-12)): the fleet dossier's **Split the squadron** drawer lists every hull of the selected squadron with one **Detach** press each, and the press files the order for that hull. The hull becomes a squadron of her own **in the same station** — the same sea zone or the same port — keeping her **instance id**, her **catalog type** and the **name she flew**; the squadron she left keeps every other hull, and the roster keeps both commands. **The passengers stay aboard the squadron that keeps the station**: one hull carries one regiment or colonist, so a hull only leaves when the hulls that remain can still hold everyone aboard (the breaker's yard's rule, read for the hull that leaves), and a squadron carrying an army lands the troops first. The **home squadron keeps the seat** (see § Home Fleet): a squadron moored at the crown's capital detaches nothing until it sorties, while a squadron at sea or in a foreign port splits freely. The new command takes **no station and no landing site** — a patrol, a blockade or a beachhead belongs to the squadron that holds it — and she inherits the source's **readiness**, so a hull that has already sailed this turn does not sail again. The order is one tap (nothing is destroyed or spent), the court reads one receipt (`San Salvador (Sloop) detaches in the Mar Caribe as a squadron of her own.`), and a squadron of one hull has nothing to detach.

**The combine is the other half of the pair** ([DR-20261116-13](dr-20261116-13)): the dossier's **Combine the squadron** drawer lists every other squadron of the crown's **in the same station** — the same sea zone or the same port — with one **Combine** press each, and the press **appends** her instance list to the target's in roster order, every hull keeping her **instance id**, her **catalog type** and the **name she flew**, while the emptied command leaves the roster and her marker leaves the chart. **The target keeps the station**: a patrol, a blockade or a beachhead belongs to the squadron that holds it, so the joining squadron's orders are stood down with her and the sheet says so before the press. **The passengers come aboard when the deck can hold them**: two armies, or an army on one deck and colonists on the other, are refused until one lands, and a squadron holding a **beachhead** combines nothing until the troops land. **The home fleet keeps her own door** — the seat's merge stays `Join the home fleet` — and the combined squadron is as ready as the **slower** of the two, so a hull that has already sailed does not sail again. One tap, no confirm, one receipt (`San Salvador joins Trinidad in the Mar Caribe — one squadron of 5.`), and the player keeps looking at the squadron that keeps the station.

---

## Fleets in one station ([DR-20261119-08](dr-20261119-08))

Several squadrons may keep one station — the same sea zone, or the same port. The chart lays them out so each can be read and picked:

- **The crown's row.** Up to **three** of the crown's squadrons in one station stand in a short row across the water, one step each, centred on the station. The step is measured in the marker's own ink, so the row keeps its proportions at every chart zoom and never drifts over the coast beside it.
- **The stack.** Any other squadron of the crown's in that station, and **every rival's**, ride one stacked marker: her head draws the hull, the squadrons behind her show as pennant pips above the masthead in their own courts' colours, and a tap cycles them. A rival is never given a nation row of her own beside the crown's row.
- **The pick.** A tap is read against the hull as drawn — the station's centre plus her step — so it lands on the squadron it looks like it hits. A squadron covered by her stack's head takes no tap.
- **The cycle.** The first tap on a stack picks the head; each further tap on the same marker picks the next squadron the chart draws, and the squadron in hand comes to the head so she keeps drawing the hull. The station's order is fixed — the crown's squadrons beyond the row, then the rivals, each by id — so a crowded water is read one command at a time without the count moving under the player's finger. A rival the fog does not draw never takes the head and is skipped by the cycle.
- **The words.** A selection that lands in a shared station prints the cycle's place and the flagship (`2 of 4 squadrons here — Trinidad`); a rival adds `Fleet of Portugal — observe only`. A squadron standing alone says nothing new.
- **The plate.** A squadron's weighted strength prints on the plate for the squadron in the crown's hand — and always for a rival the crown has sighted but not read, whose plate must still say `*` (§ Sighted strength). A fanned row therefore reads three hulls and one figure, not three figures over one another. The hull badge is unchanged.
- **What it never does.** The row and the stack are a reading and a picker: they order nothing, move nothing, spend no move, change no strength and add no save field. A station with one squadron lays out exactly where it always did.
- **A merge re-reads the station ([DR-20261119-17](dr-20261119-17)).** When a squadron leaves the roster into her home fleet — by the court's own docking order, by a rival planner that only moves hulls, or by the turn's own seat pass — the chart re-reads the water: the marker whose command has left is dropped, the home fleet flies the hulls she brought (badge and escort hulls alike), and the row or stack closes up behind her.

---

## Ship Reveal Mechanic

When a fleet **enters** a sea zone (move order), all **coastal land tiles** of provinces adjacent to that sea zone are set to **revealed** for that player, and all **water** tiles in that sea zone are set **fully visible** for that player (see [fog-and-exploration](fog-and-exploration) § Distant sea zone fog for End-of-turn re-fog when no owned adjacent coast and no fleet at sea there). This enables Explorer deployment to New World (at least one coastal tile must be revealed first). Reference: I2 03-units-civilian — "first terrain tile is uncovered when a ship enters a sea zone adjacent to the New World."

Province identity for visibility updates must use **full** province id (`regionId|localId`) and **region-scoped** lookup (only provinces in the destination sea zone's region); see [world-model-identity](world-model-identity). Runtime **combined** topology uses prefixed sea/province node ids (`regionId|localId`); `WorldState.tileKeysByRegionAndProvince[regionId]` keys sea zones by **local** sea id (same as raster cell id). Ship reveal must resolve **local** sea id for water-tile lookup and **full** province id for land-tile lists (use `toFullProvinceId` / equivalent; do not double-prefix).

**Acceptance (strict coastal ring on first entry into destination sea zone S in region R):**

- Given fleet owner P and successful naval movement that ends in sea zone S in region R, when the System applies ship reveal for that entry, then the System sets `revealed` / `fullyVisible` on P’s visibility map for land tile keys that share a cell-grid orthogonal neighbor with at least one water tile key stored under `tileKeysByRegionAndProvince[R][L]`, where `L` is the **local** sea zone id for S (strip a leading `R|` prefix from S’s topology node id when present).
- Given the same entry, when a land tile in a province adjacent to S in topology is not orthogonally adjacent to any water cell of S on the grid, then the System leaves that land tile’s visibility for P unchanged (typically `unknown` in the New World on first contact) — **unless** P’s leader is `henry`, in which case land tiles orthogonally adjacent to the published coastal ring (one further step inland) are also set `fullyVisible` ([leader-bonuses](leader-bonuses), [DR-20261113-18](dr-20261113-18)).
- Given a naval move into S that is rejected or not executed, when movement resolution finishes, then the System does not apply ship reveal from that failed order for P.

---

## Home Fleet

The **home fleet** is a special fleet for each Great Power:

- It is always **in port at the player's capital province** and **cannot move**; naval move orders do not change its location.
- It contains ships that are **in port** and not assigned to any mission; these ships are not at sea.
- It is the **only** fleet whose ships can carry a faction's **transport and trade cargo** during the Extraction/Trade phase.

### Membership and state

- **Only the Home Fleet** may be **in port at the capital province**. Sea‑going fleets **never** remain docked at the capital; any naval **move** that **docks at the capital** resolves by **merging** that fleet’s ships into the Home Fleet and **removing** the sea‑going fleet (same merge semantics as combine: instance ids preserved, no duplicates). When the court moves after a capital loss, the home squadron follows the court and every other squadron in a captured port sorts out (§ Ports that change hands; [DR-20261109-11](dr-20261109-11), [DR-20261109-12](dr-20261109-12)).
- A ship is either **part of the home fleet** (in port at capital) or **part of a sea‑going fleet** (at sea or in port at **non‑capital** owned provinces); membership is mutually exclusive.
- Ships **enter** the home fleet when:
  - They are built as naval units via `BuildUnitOrder` (default spawn into the home fleet in port at the capital), or
  - A naval **move** order **docks** at the player’s **capital province** during turn resolution, or
  - A `join home fleet` order resolves successfully when a sea‑going fleet is **in port at the capital**: one tap in the fleet dossier, spending no move, keeping every instance id and passenger ([DR-20261111-13](dr-20261111-13)). It exists for a squadron already moored at the seat; a docking move merges on its own.
- Ships **leave** the home fleet when they receive a naval move or mission order that creates or updates a non‑home fleet (a fleet that can move and receive missions).
- **A hull detaches only from a sea-going squadron** ([DR-20261116-12](dr-20261116-12)): the home squadron keeps the seat, so a squadron moored at the crown's capital splits nothing until it sorties, while a squadron at sea or in a foreign port detaches a hull into a command of her own in the same station (§ Ship instances).
- **The turn's own pass merges too, and the chart and the court follow it ([DR-20261119-17](dr-20261119-17)).** A squadron any planner leaves moored at its own capital is folded into the home fleet at the turn's close — no move spent, no fog revealed, every instance id and passenger kept. The chart re-reads the station (the marker whose command has left is dropped, the home fleet flies the hulls she brought, the row closes up), and a **crown** whose own squadron is folded that way reads the line the docking order prints (`1 hull joins the home fleet at Madrid — she now carries 12 cargo holds.`). A rival's fold stays silent.
- Debug console `/spawn_ship` also appends new hulls to the home fleet (in port at capital), bypassing normal tech and build-cost checks; it must fail with no mutation when the player has no valid capital/home-fleet context.

### Missions and movement

- The home fleet itself **cannot move** and cannot be assigned active missions:
  - Naval move orders targeting the home fleet do not change its location.
  - Mission orders cannot set the home fleet's mission to `patrol`, `blockade`, `beachhead`, or `defend`; its mission is effectively `none`.
- Only **sea‑going fleets** (non‑home fleets) participate in missions (`Move`, `Patrol`, `Blockade`, `Beachhead`, `Defend`); ships must leave the home fleet before they can be used for these missions.
- **Sortie ([DR-20261109-17](dr-20261109-17)).** The home fleet in port at the crown's seat may **put to sea** into a sea zone bordering that port. The sortie spends its move and turns the squadron into an ordinary sea-going fleet; while it is away the crown has **0 home cargo holds** (the harbour slip can still launch a new hull) until a squadron moors at the seat again. This is the single-squadron expression of "ships leave the home fleet when they receive a naval move order".

### Cargo holds and capacity

- Each merchant ship type has a **cargoHold** value defined in the naval stats/economy catalog.
- The faction's total cargo capacity for the turn is the sum of cargoHold values for **all ships in the home fleet** (in port at the capital):

  \[
  \text{cargoHolds} = \sum_t H(t) \times \text{count\\_home}(t)
  \]

  where `H(t)` is the cargoHold for ship type `t` and `count_home(t)` is the number of **ship instances** in the home fleet whose `typeId` is `t` (aggregation over distinct hulls).

- Each cargo hold carries exactly **1 unit** of any commodity per turn.
- Cargo capacity is used **only** for:
  - (1) transport of cross‑region resources (e.g. New World → Old World), and
  - (2) trade/export shipments on the open market. See [world-market](world-market) § Cargo for which side ships a deal.

**Current product (Empires of the Sea).** The single-squadron fleet model treats one squadron in port at the crown's **seat** as its home fleet: hulls launched at the capital join it ([DR-20261109-01](dr-20261109-01)), a squadron docking there merges hull by hull ([DR-20261109-03](dr-20261109-03), [DR-20261111-13](dr-20261111-13)), and a squadron already moored beside her takes the one-tap **Join the home fleet** order from its dossier. The merge keeps hull ids, names and passengers, reports the hulls and holds it moved, leaves the player looking at the home fleet, and a save written before the merge repairs itself on load. Only **merchant** hulls contribute holds (warships carry 0). Capacity is summed over every region's rosters, so viewing the New World never hides the Old World home fleet; a crown with no seat or no squadron there has 0 holds. **The opening muster moors every Great Power's whole opening command in its one home fleet, in port at its capital** ([issue #1043](https://github.com/waigore/empires-of-the-sea/issues/1043)): the crown's carries one carrack, one sloop and one Fluyte (3 + 4 = 7 holds), and no opening hull starts at sea. A chart where a power holds no capital (the New World at game start) musters no squadron for that power: its navy stays home until it crosses a Passage. Unused holds do not carry; the overseas-extraction reservation is 0 until cross-region transport ships.

**The crown reads the crossing before it strands a harvest ([DR-20261116-05](dr-20261116-05)).** The MARKET tab prints, under the holds banner, a `CROSSING` line naming the tonnage the overseas estates will yield this turn, the tonnage the holds will land and the tonnage left on the far shore (`CROSSING  9 tons abroad  ·  4 tons cross this turn  ·  5 tons left on the far shore`). When tonnage strands, a second line names the cap and the step that would land the rest — `A hold carries one unit a turn: 5 more would land the rest. Whatever is left stays on the far shore — no per-province storage. Left: timber 3, grain 2.` — with the goods in the plan's own shipping order (richest first, ties by id). A crown whose home squadron carries no hold reads the cause instead of only the loss (`No holds cross: the home squadron's merchant hulls are the only holds, and she is away from the seat or carries none. Launch a merchant hull at the seat, or moor her there.`). The reading appears only when the rule bites: no overseas tonnage, or holds that carry everything, print no extra line. Every figure is the Extraction phase's own plan over the same region totals and the same capacity, so the sheet can never promise a crossing the phase would not make, and asking it spends nothing. The turn's despatch names its rule too: `N left on the far shore — the holds were full`.

Transport and trade use this capacity in priority order (cross‑region extraction first, then trade) per auto-transport _(CT program spec; out of wiki scope)_.

---

## Ports that change hands

A port falls with the province it serves. Two rules keep the in-port model true after the ink changes ([DR-20261109-11](dr-20261109-11), [DR-20261109-12](dr-20261109-12)):

- **A squadron caught in a captured port sorts out.** At the close of the Combat phase, every squadron **in port** at a province its owner no longer holds moves to the **lowest-id sea zone bordering that province**, keeps every hull, and spends its move. It is now a sea-going squadron at sea and fights under the normal naval rules if that zone is contested in the same phase. The entry reveals the zone for its owner like any move. The conqueror never takes hulls in harbour; a port capture is not a naval victory. A squadron with no sea zone to sort into (a data defect for a port) is **scuttled** instead. Empty yard slips are dropped silently.
- **The home squadron follows the court.** When a crown's seat is reassigned ([capital-and-connectivity](capital-and-connectivity) § Capital loss and reassignment), its in-port home squadron **re-moors at the new seat** in the same pass, keeping every hull and instance id. This is administrative, not a naval move: it cannot be intercepted and reveals no fog. If the new seat is **inland**, the home squadron sorts out of the lost port under the rule above and the crown has **no home fleet** — 0 cargo holds and a closed yard — until it seats on a coast. A squadron already moored at the new seat absorbs the home squadron (instance ids preserved, one squadron remains).
- **Reported, never silent.** Each sortie and re-mooring is announced with the crown, the lost port and the destination sea zone or seat.

---

## Naval transport (armies)

Land armies reach another shore aboard a squadron ([DR-20261109-08](dr-20261109-08)). This is separate from merchant cargo holds: **each hull carries one regiment**, regardless of type.

- **Boarding:** a field army in a province where its owner keeps a **squadron in port** may embark instead of marching. The Home Army never boards. One army per squadron; the army's size may not exceed the squadron's hull count.
- **Move economy:** boarding spends the army's march for the turn; the squadron keeps its move and may sail afterwards. A squadron that already sailed cannot take troops aboard.
- **Afloat:** an embarked army has no province — it does not defend or attack land, draws no battle, leaves the map, and still eats food. Its id is stored on the squadron and survives saves.
- **Landing:** the squadron lands the army on an **owned** coastal province bordering its sea zone (at sea) or on its port province (in port). Landing spends the army's march but not the squadron's move. The army may land the same turn it boarded and sailed.
- **Passages:** troops cross a warp passage with their squadron and follow it into the destination region.
- **Hostile shores:** landing on a province the crown does not own requires the **Beachhead** mission, and the shore must be an enemy's: a landing needs `AT_WAR` with the province's owner — Great Power, Minor Nation or Tribe alike ([diplomacy](diplomacy) § War required for hostile actions; [DR-20261124-07](dr-20261124-07)). **Current product ([DR-20261109-13](dr-20261109-13)):** a sea-going squadron marks a hostile coastal province that borders its sea zone; marking spends its move/mission, the marker opens on the following turn, and the squadron's carried army may land there, consuming the marker. The marker is lost if the squadron sails, docks or is sunk, and expires at the end of the ready turn if unused.
- **Losses:** a squadron sunk in naval combat takes its embarked army with it. A squadron cannot break up a hull if that leaves fewer hulls than carried regiments. **A hull that goes down takes her passenger with her (current product):** a victor still loses hulls to the beaten side's strength and a raid sinks a prize, so a squadron can find herself afloat on a shorter deck than the men she carries. One hull carries one regiment, so the men the deck can no longer hold go down with the sunk hulls — the weakest colours first, as a line's casualties are drawn ([combat](combat) § The line and the reserve) — and a standard the sea empties retires with the men, leaving the deck to the fleet. The crown reads it on the bar (`2 regiments went down with the sunk hulls — the deck could not hold them`); a rival's drowned are its own court's business ([hud-toasts](hud-toasts)).

**The deck reads the room it leaves ([DR-20261124-14](dr-20261124-14)).** One hull carries one regiment or one colonist, so a squadron's own line names what her hulls still leave — `5 ships · 2 Carracks · upkeep 4 food · carrying 2 regiments · room for 1 more`, or `… · no room aboard` — and a standard standing in a port with a squadron of its court always keeps its boarding press: `Embark aboard the fleet · 5 hulls, 2 free` when the hulls would take the host, or the same press **disabled** with the rules' own reason where they would not (`The squadron has 1 hull and cannot carry 2 regiments.`, `The squadron is carrying colonists; land them before taking troops aboard.`, `The fleet already carries an army.`). The counts are `NavalDeck`'s — the ones `NavalTransport.can_embark` and `CivilianVoyage.can_embark` gate on — so no sheet promises a berth the order refuses, and a squadron the fog has not read keeps her room to herself. It is a reading: nothing is boarded, landed or broken.

### Civilian passengers

Civilians reach another shore as **passengers**, never as regiments ([DR-20261109-17](dr-20261109-17)): **one hull carries one civilian**, and a squadron carrying an army carries none. Boarding takes a civilian in the province where the squadron is **in port**; it spends the civilian's move and the squadron keeps its own. A squadron lands a civilian at its **port province** or — at sea — on a **coastal land tile bordering its sea zone**; Explorers and Merchants may land on any coast, while Builder, Engineer, Rail Builder and Spy need **crown land** (a purchased deed counts). A landing reveals the tile and its orthogonal neighbours ([fog-and-exploration](fog-and-exploration) § New World arrival) and never the province. Passengers cross a passage with their squadron and drown with a sunk one; a squadron cannot break up a hull while that would leave fewer hulls than passengers. A hull sent down by a raid takes her colonist with her, the last hand aboard first, on the same reading as an army's drowned regiments (§ Naval transport § Losses): the bar counts the hands it took (`2 colonists went down with the sunk hulls — the deck could not hold them`), one line per kind, and a squadron sunk whole reads once with its count (`3 civilians went down with a sunken squadron`).

---

## Naval Combat

Naval battles are **strategic resolutions** between opposing fleets **in the same sea zone**. **Naval combat can only take place in sea zones**; fleets in port do not fight until they leave port.

- Inputs: fleets **at sea** (owner, ships with stats and medals, **mission**), sea zone id; aggregated per faction in the zone. There is **no** separate per-side “aggression level” input for combat or retreat.
- **Attacker and defender:** Before resolution, the engine assigns **side1 = attacker** and **side2 = defender** per naval-combat-resolution _(CT program spec; out of wiki scope)_ (mover vs interceptor rules, then lexicographic tie-break).
- Outcomes per engagement (technical enum): **`side1Victory`** (attacker wins), **`side2Victory`** (defender wins), **stalemate** (both retain ships), **mutual destruction**.
- Per Imp2: "superior range is usually the most important statistic" — RNG should be weighted highest in strength aggregation.

Retreat is allowed only if there is at least one **adjacent friendly or neutral sea zone**. Success uses base chance, speed advantage, and a mission-based **enemyAggression** term from the **opponent’s** mission (`patrol` / `blockade` / neither), not a faction aggression setting. Failed retreat causes additional losses.

Interception and battle contexts are created when:

- A patrolling or blockading fleet **at sea** successfully intercepts a hostile fleet moving through its zone (including a fleet that **leaves port** into that zone).
- Enemy fleets **at sea** end Movement in the same sea zone (including at a beachhead).

## Naval Strength Aggregation Formula

This defines how ship stats (FRP, RNG, ARM, HULL, MV) combine into combat strength.

| Stat | Weight          | Rationale                         |
| ---- | --------------- | --------------------------------- |
| FRP  | 1.0             | Baseline firepower                |
| RNG  | 0.4 per point   | "Usually most important" per Imp2 |
| ARM  | 0.15 per point  | Damage reduction                  |
| HULL | Durability pool | Hits before sinking               |
| MV   | 0.1 per point   | Initiative/initiative             |

Durability is defined as `HULL × (1 + ARM/10)`

## Sighted strength (current product, [DR-20261113-20](dr-20261113-20))

The aggregation above is what the **resolver** fights with. What the **crown** may read of it is a separate rule:

- A crown's **own squadrons** always read their weighted strength and hull count: the map marker carries the number on a parchment plate (whole at fit zoom, one decimal at the closer chart) for the squadron in the crown's hand, and the fleet dossier prints the arithmetic. A station holding several of her squadrons prints the plate once — on the one she has picked (§ Fleets in one station).
- A **rival squadron under the crown's fog** is drawn (the crown can see her sails) but her weight is not read: the marker flies `*` in place of the number and drops the hull badge, and the dossier prints `??? strength — the fog has not yet given up her weight.` with no hull pool, no zone odds and no share.
- **The watch:** a first sighting reads nothing. When the squadron is still in view at the opening of the **next** turn (sighted on turn N, still under the same eye on turn N+1), her strength is read for good. Dropping out of view **clears the read and restarts the clock**; a squadron that returns must be watched afresh.
- **Zone odds** weigh only squadrons the crown has read. While an unread rival shares the water the dossier says `This zone: <ours> of ours against a strength not yet read.` and gives no verdict.
- The watch (`seen` by fleet id and turn, plus `revealed` ids) is saved with the campaign; a save from before this rule resumes with every rival unread.

**The zone prices the rations its battle reads ([DR-20261125-07](dr-20261125-07)).** The share a contested water prints is the share the turn's close strikes, so it folds the same three terms `NavalExchange` does — the rations the last Consumption bought, the difficulty layer and the leader's row — over the hulls' published aggregation. A crown whose larder fed half her hulls reads `This zone: 2.1 against 2.8 — you hold 43%.` and the red loss beside it, where an unfed hull read `2.8 against 2.8 — you hold 50%` and lost the water. A squadron whose court the ledger does not speak for (a hand-built read, the full-AI observer, a rival's own fight) is priced as published, and a rival fed short is priced short on the same ladder. The figures are `NavalStrength`' own over the `navy_feeding` dictionary the battle pass hands the resolver, so the sheet can never name a morale band the sea would not fight at. It is a reading: nothing eats, starves or rolls.

Nothing here changes a battle: the resolver still aggregates every hull in the zone, read or not. Only the crown's reading is gated ([fog-and-exploration](fog-and-exploration) § Naval strength intel).

## Naval Retreat Formula

This defines when a fleet can retreat from naval combat. Refer to the following pseudo-code:

```
canRetreat = existsFriendlyOrNeutralAdjacentZone()
if canRetreat:
retreatSuccess = baseChance + speedAdvantage - enemyAggression
baseChance = 0.6
speedAdvantage = (ownAvgMV - enemyAvgMV) × 0.1 # +/- 0.2 typical
enemyAggression = 0.1 if enemyMission == Patrol else (0.2 if enemyMission == Blockade else 0.0)
```

`existsFriendlyOrNeutralAdjacentZone()` means there is an adjacent sea zone with no hostile fleet present for the retreating side (hostility from diplomacy `atWar` relation).

**The dossier prices the way out ([DR-20261124-06](dr-20261124-06)).** A sea zone the crown would **lose** prints, on the line that strikes its odds, the retreat the beaten side would take: `This zone: 3.0 against 9.0 — you hold 25%. Beaten here by England: 40% to slip into the Golfo de México.` The court named is the **strongest hostile court in the water** — the side that would beat her — and the figure is the formula above, over the crown's own squadrons there as the beaten side and that court's squadrons as the victor, at that court's station aggression. When no adjacent water is safe the line names the rout instead (`Beaten here by England: no adjacent water is safe — every hull goes down.`), because that is what losing the zone would then cost. A water the crown **holds**, a water with no hostile in it and a water the fog leaves unread print none: a retreat is rolled only for the beaten side, and the reading is `NavalRetreat.preview`, the very reading the combat pass settles through, so the sheet can promise no retreat the turn would refuse. Nothing a battle rolls moves — the line is a reading.

## Naval Interception Probability

Patrol vs blockade interception chance:

```
fleetInterceptScore = Σ ship.interceptRating
targetFleeScore = Σ ship.fleeRating
ratio = fleetInterceptScore / (fleetInterceptScore + targetFleeScore)
missionFactor = 0.5 for Patrol, 0.9 for Blockade
interceptChance = clamp(missionFactor × ratio, 0.05, 0.85)
```

current product contract: these interception factors are hardcoded in logic (`patrol=0.5`, `blockade=0.9`, clamp `0.05..0.85`) and are not loaded from ruleset configuration.

Interception tech bonus: **Privateering Companies** multiplies the intercepting fleet's `Σ interceptRating` by `1.25` before the clamp (see § Trade and Transport Interception); no other interception tech/composition bonus is applied in current product.

**The dossier prices the catch ([DR-20261120-02](dr-20261120-02)).** A station at sea prints, on its station line, the chance the formula above gives it against the water it holds: `Interception: 62% to catch 4 hulls if they stay.` The sum is the station's own holders — a patrol, or a blockade that still stands, **as one group** with every other station the crown keeps in that water, because the combat pass rolls them together — and every **hostile** squadron afloat there. Only squadrons the crown has **read** are weighed (§ Sighted strength): while an unread rival shares the water the line reads `the odds wait on a squadron the fog has not read` instead of a number, and a water with nothing to catch, or a squadron holding no station, prints no line at all. Nothing a battle rolls moves: the line is a reading of the published formula.


---

## Naval Combat Resolution (implemented resolver)

Empires of the Sea resolves one engagement per defending faction whenever fleets of two or more factions end the Movement phase in the same sea zone. The resolver is deterministic — no RNG — so identical fleets always produce identical casualties.

**Sides.** Every at-sea fleet a faction keeps in the contested zone joins its side; fleets in port never fight. A side that ended its move in the zone attacks; when several sides moved (or none did), the lowest faction id attacks. Other factions defend one at a time in ascending faction-id order, and the attacker stops once no hull is left.

**Strength and durability.** Per hull, using the canonical stats table above:

- `strength = FRP + 0.4 × RNG + 0.15 × ARM + 0.1 × MV`
- `durability = HULL × (1 + ARM / 10)`

Both aggregate over the side's hulls.

*Leader.* After hull aggregation (and rations), multiply the side's strength by
its GP leader's naval multiplier when published — `de_ruyter` → `1.15`, other
keys → `1.0` ([leader-bonuses](leader-bonuses) § Bonus Table,
[DR-20261113-18](dr-20261113-18)).

*Difficulty.* At any level other than `normal`, a rival side's strength is
multiplied by the level's percentage when it meets the human crown, after its
rations and before the share ([ruleset-config](ruleset-config) § Difficulty;
[DR-20261111-25](dr-20261111-25)). The human side and rival-versus-rival
actions keep the published maths.

**Outcome.** Let `share = attackerStrength / (attackerStrength + defenderStrength)`.

- `share > 0.53` → attacker victory; `share < 0.47` → defender victory.
- Otherwise the engagement is a stalemate: both sides keep every hull and nothing is lost.

The beaten side loses **every hull** in the zone (sunk, captured or scattered), unless its retreat roll succeeds (see § Naval Retreat Formula). The victor spends a damage pool of `0.5 ×` the beaten side's strength on whole hulls, weakest (lowest durability) first: a hull sinks only when the remaining damage covers its own durability, and the victor always keeps at least one hull afloat. Left-over damage is discarded.

**Report.** Each engagement carries the zone id, attacker and defender faction ids, both sides' strength and hull counts before the battle, the hull ids lost per side, and the outcome. Interception sets the attacker when a patrol or blockade wins its roll; a beaten side with safe adjacent water may retreat instead of losing every hull. The Beachhead marker is carried by `FleetState` but does not change combat strength.

**The report is read on the water (current product, [DR-20261113-17](dr-20261113-17)).** An engagement the crown fought opens a **despatch plate**: both colours' hulls stand on a painted sea as their own medallions (one per type, with the number that flew), the bars carry the strength each side struck with and then the hulls it carried out, and four beats tell the meeting, the maths (`share > 53` breaks the other side), the hulls lost by name and what the sea decided. The record therefore also carries each side's hull **types** (`attacker_hulls` / `defender_hulls`, read before the first shot). Presentation only: the plate recomputes no rule, is skippable on one tap, and a rival's battle keeps its despatch line alone.

## Trade and Transport Interception

Only **home fleet** ships (in port at the capital province) carry a faction's transport and trade cargo. During Extraction/Trade, hostile naval forces **at sea** can **raid** overseas deliveries:

- Interception of trade/transport only occurs when the intercepting faction is **at war** with the owner of the home fleet.
- Patrolling or blockading fleets in relevant sea zones can intercept **cargo** (reducing delivered quantities) and **civilian ships** (higher vulnerability than warships).
- Escorts: warships accompanying the home fleet reduce both cargo and ship loss probabilities.

For trade/transport interception:

- **escortStrength** is defined as the sum of `HULL` values for all **warships** assigned as escorts to the home fleet's transport route during Extraction/Trade.
- **cargoStrength** is defined as the sum of `HULL` values for all **merchant ships** in the home fleet that are carrying overseas cargo during Extraction/Trade.

Escort protection

```
lossReduction = min(0.5, escortStrength / cargoStrength × 0.3)
# Max 50% loss reduction from strong escorts
```

Exact formulas for cargo/ship losses during overseas transport

```
interceptionChance = base × blockadeBonus × (1 - escortFactor)
cargoLost = interceptedAmount × raidEfficiency
shipLossChance = clamp(baseShipLoss × (1 - escortFactor) × civilianPenalty, 0.05, 0.5)

baseShipLoss = 0.2 # per successful raid; one hull drawn
civilianPenalty = 2.0 # Civilian ships twice as vulnerable
raidEfficiency = 0.3 to 0.7 depending on relative strength
```

current product contract: trade/transport interception uses hardcoded constants in logic for these terms (including the ship-loss base, civilian penalty and raid-efficiency bounds), not ruleset-config values.

**The market sheet names the cover ([DR-20261124-04](dr-20261124-04)).** The crown's own convoy is read on the ledger's **MARKET** tab, under the holds it protects: `CONVOY  1 warship cuts a raid on the holds by 20%  ·  a hit sinks a Fluyte on 32%`, and `CONVOY  no warship covers the holds  ·  a hit sinks a Fluyte on 40%` for a convoy no warship covers — the published base, in gold, because that is the raid the turn will roll. A convoy at the cap names it rather than a larger share (`… give all the cover a convoy takes (50%)`). The figures are the raid's own: the cover is `escortFactor`, the hull risk is `shipLossChance`, and the hull named is the richest hold a hit would take — a sheet that could not disagree with the turn's raid. The reading is the **home squadron the raid pass works** (a squadron moored in a colony port covers nothing on either side), and a home squadron with no merchant hull has no prize to protect, so it prints no row. Nothing a raid rolls moves: the row is a reading.

**A raid takes cargo and may sink one civilian hull ([DR-20261111-17](dr-20261111-17)).** A successful raid rolls again — its own deterministic salt, so cargo and hull never share one number — and on a hit sends **one merchant (civilian) hull** of the victim's home fleet down: `shipLossChance = 0.2 × (1 − escortFactor) × 2.0`, clamped `0.05…0.5`. The richest hold is taken (largest `cargoHold`, lower instance id on a tie). A **warship is never** sunk by a raid, on either side; escorts only cut the chance, and the raider risks no hull of its own. A sunk hull leaves the fleet with her name and holds at once — no peasant, materials or treasury return. Hulls otherwise fall only in naval combat (§ Naval Combat Resolution).

**Privateering bonus:** When an intercepting enemy fleet's owner has `privateering_companies` unlocked ([tech-tree-naval](tech-tree-naval)), that fleet's `interceptRating` contribution to `base` is multiplied by `kPrivateeringTradeRaidBonus = 1.25` (and movement interception by `kPrivateeringInterceptBonus = 1.25`) before the documented clamps. The bonus applies only to owners holding the tech and never when it is locked. Normative constants and ACs: naval-movement-resolution _(CT program spec; out of wiki scope)_.

**Current product ([DR-20261109-16](dr-20261109-16), [DR-20261111-17](dr-20261111-17)).** Hostile **Patrol** or **Blockade** squadrons in a sea zone bordering the victim's coast raid that turn's world-market imports. Chance is `base × blockadeBonus × (1 − escortFactor)` with `blockadeBonus = 1.25` and `escortFactor = min(0.5, escortHull / cargoHull × 0.3)`; cargo loss uses a `0.3…0.7` efficiency by relative strength. The privateering bonus applies to `base` through the interceptor's `Σ interceptRating`. Cargo at risk is the **victim's own** purchases this turn, never the pooled order book. Losses leave the stockpile before the ledger closes; a sunk merchant hull leaves the home fleet at the same moment.

**Raids cut both ways ([DR-20261110-13](dr-20261110-13), [DR-20261111-17](dr-20261111-17), [DR-20261111-20](dr-20261111-20)).** Every crown's sea-going Patrol/Blockade squadron raids rival trade by the same formulas against a declared enemy, and the tonnage it seizes is **prize cargo**: it leaves the victim's stockpile and lands in the **raider's**, one row per commodity, with no free cargo hold needed (holds gate purchases) and without joining the raider's own import book. This includes a rival raiding another rival: the crown is never such a raid's victim — off its own coast it suffers the single best raid of the turn — and two rivals' raids are not printed on the crown's despatch or Gazette page. The prize raid's hull draw sinks one of the **victim's** merchant hulls by the same chance. The raid a crown suffers and each prize it takes roll cargo and hull on their own deterministic salts (campaign seed, turn, zone, owners, direction), one per raider, so two blockades of one coast each take their own. Every raid despatch names the raider or station, the commodity tonnage, the sea zone and any hull sent down; the worked zone rings on the chart; a standing **patrol's or blockade's** chance, expected prize and hull at risk are read in the fleet dossier before the order — the squadron priced **with every other station the crown holds in that water**, since the pass rolls them as one group, at the stronger station's factor and against a coast the crown is **at war with**, never a coast at peace ([DR-20261120-01](dr-20261120-01)). A patrol names the coast it works in that line, because its station note names none.

---

## The crown's navy ([DR-20261115-14](dr-20261115-14))

The muster roll's **The crown's navy ›** door (or `N`) reads **every hull** the crown floats in both charts, **squadron by squadron**: the hull ledger is the muster roll's hull-by-hull sibling ([military-armies](military-armies) § The muster roll).

- **One heading per squadron.** The heading names the squadron by the **flagship** she flies (`Squadron — Trinidad`), where she sails (`In port at Cádiz` / `At sea — Mar Caribe`), the **station** she holds (`Patrol`, `Blockade`, `Defend`, `Beachhead`, or *Awaiting orders*), her **holds** and her strength — the resolver's own aggregation, so the heading never prints a figure the battle would not use (§ Naval Strength Aggregation Formula). A slip with no hull yet is counted in the sheet's count line and prints no heading.
- **One row per hull.** Her own name (§ [naming](naming) § Ship names), the chip that says what she is for — **WARSHIP** or **MERCHANT** — her class, and the catalog's own line `FRP · RNG · ARM · HULL · MV · strength` (§ Ship combat and cargo stats). A merchant row reads the holds she carries (`8 holds for the world market`); a warship reads that she carries none, because she fights in the line.
- **The line leads.** Inside a squadron, warships read before merchantmen, the heavier class first, then the instance id, so the same fleet reads the same way every turn.
- **Two readings.** Chips narrow the **chart** (both / Old World / New World) and the **hull** (all / warships / merchant hulls), each carrying its own tally and each option staying on the page at zero. The count line reads the view against the chart it is read in (`Showing 12 of 12 hulls in 3 squadrons in both charts — 4 warships, 8 merchant hulls · 34 holds · 46.2 strength`); a narrowed reading prints no holds or strength, because a squadron's holds belong to her merchant hulls and her strength to all of them.
- **The sheet names the sails the court would order (current product, [DR-20261121-13](dr-20261121-13)).** Under the chart and hull chips and above the first heading, THE CROWN'S NAVY prints in gold the squadrons the published naval policy would sail this turn — each named by the flagship her heading flies and the sail the policy gives her: `The court would send the Leopard into the Mar Caribe and the Swallow home to Cádiz this turn.` A fight it means to pick reads `into the …`, a hunt of a sail it has seen `in pursuit into the …`, the trade raid `for the …, the first leg toward a hostile coast`, and the road home `home to <port>` or `for the …, the first leg home`. The reading is `AiBindCampaign.naval_orders` — the call one squadron's own dossier prints (§ Missions and Movement) — asked once per chart for the crown, so the sheet can name no sail the policy would refuse; the squadrons read in the sheet's own heading order, three named and the rest counted (`… and 2 more`). A navy the pass leaves alone prints the gate when a squadron waited for a sail (`the court would send no waiting squadron to sea this turn`) and nothing when every one has sailed; a court that runs no planner, an observer session, a decided campaign and a session with no naval layer print none. It is a reading: nothing is moved, stationed, spent or rolled, and the crown still gives the order. Every squadron the line names leads her heading with `▸` before its own title — the mark the muster's forces wear ([DR-20261122-05](dr-20261122-05)) — so the squadron the court would sail is found rather than scanned for. The legend under the line says what the mark means, so a phone that drops the footer hint still reads it ([DR-20261123-03](dr-20261123-03)).
- **Visit.** A hull has no marker of her own, so **Visit** (or a tap) swaps the chart when needed, selects the **squadron** that flies her and opens her dossier. Back sets the ledger aside first.
- **The rule sits on the sheet, not in a hover.** A merchant hull's **holds** cap what the world market sells the crown each turn (§ Cargo holds and capacity); every hull's guns, range, armour, planking and sailing stand in the strength the sea's battle fights with (§ Naval Strength Aggregation Formula).
- **What it never does.** The ledger is a **reading**: it launches nothing, breaks up nothing, docks nothing, assigns no station and adds no save field; opening it does not change the turn.

---

## The sea reading ([DR-20261115-17](dr-20261115-17))

The chart's **sea reading** (`H`, or the bar's one lens seal) prints what stands in **every sea zone the crown has a sail under its eye in** — one parchment slip over the water, no order, no button.

- **A row for the water, not the province.** The reading covers the **sea zone**: the crown's hulls and the strength they would fight with (§ Naval Strength Aggregation Formula), the **station** they hold (§ Missions and Movement), and the hostile sail sharing the water. A zone with no sail under the crown's eye prints nothing: empty water is not a reading.
- **The band says what the water is.** *Our water* — no hostile sail (a rival under the peace is named). *A rival's sails, no war* — a rival in the zone, none hostile. *Hostile water we do not hold* — a hostile sail and no crown squadron in it, including two rivals who will fight each other there. *A battle resolves at turn end* — a hostile shares the zone with the crown's squadron, so the turn's close fights that zone (§ Naval Combat). *…and her weight unread* — the same battle with a rival the crown has not watched across a turn (§ Sighted strength).
- **The fight is the resolver's own.** A zone reads as contested only when `contested_zones` would fight it at turn end, so the chart never names a battle the battle phase would not strike, and never names one twice. The plate carries a red rule under its pennant when it does.
- **The fog still withholds.** A rival the crown has not sighted adds no slip, no hull and no battle to the reading; a sighted but **unread** rival adds her hulls and a `???` where her weight would be, and no figure at all — never a partial sum the court could mistake for her strength (§ Sighted strength).
- **The words are one press away.** A hover (desktop) or a tap (touch) on the water or on a packed slip prints the zone's line: our squadrons, hulls and strength, the station, the rival court's name and hulls, and whether a battle resolves there. A phone has no cursor, so the tap is the door.
- **What it never does.** The reading is a **reading**: it launches nothing, breaks up nothing, moves nothing, docks nothing and adds no save field. It repaints on a sail, a battle's pruning, a chart that moved or the turn's close — never per frame.

---

## Acceptance Criteria

- Given a fleet **at sea** moves into a sea zone during the Movement phase per [map-topology](map-topology) and that sea zone is adjacent to one or more coastal provinces  
  When the System updates fog-of-war state for the moving player per [fog-and-exploration](fog-and-exploration)  
  Then the System sets all coastal tiles of provinces adjacent to that sea zone to at least `revealed` for that player, enabling Explorer deployment into those provinces.

- Given the crown holds squadrons **at sea** in a sea zone along with a hostile squadron the crown's chart carries
  When the player raises the **sea reading** (`H`, or the bar's lens seal)
  Then the System prints that zone's slip with the crown's hulls and strength and the station they hold, names the hostile sail with her hulls and her weight only when the crown has watched her across a turn (`???` until then), and marks the zone as a battle the turn's close resolves — and the reading changes no hull, order, station, treasury or turn state.

- Given a fleet **at sea** is assigned one of the missions `Move`, `Patrol`, `Blockade`, `Beachhead`, or `Defend` for a turn and the naval movement resolver runs per naval-movement-resolution _(CT program spec; out of wiki scope)_  
  When the System processes that fleet’s orders  
  Then the System either moves the fleet along valid S–S edges or docks at an **owned** province (P–S) or undocks from port into an adjacent sea zone for `Move`, leaves it in place and evaluates interception chances for `Patrol` and `Blockade` using the base and modified probabilities in the interception table, or treats it as stationary and vulnerable for `Beachhead` and `Defend` while still allowing it to be attacked by enemy fleets in the same sea zone, and for `Beachhead` additionally marks the targeted hostile coastal province with a one-turn beachhead that permits associated land invasions during the next turn before expiring.

- Given a player orders a fleet to dock (move to port) at a province  
  When the System validates and applies the move  
  Then the System accepts the order only if that province is **owned by the fleet's owner**; otherwise the order is rejected.

- Given a blockading fleet is **at sea** in a sea zone adjacent to an enemy province and a hostile fleet **in port** at that province leaves port into that same sea zone  
  When the System resolves naval interception for that turn  
  Then the System evaluates interception as for any fleet entering the blockading fleet's sea zone (same interception chance and combat resolution). Ships in port at the blockaded province are not in combat until they leave port.

- Given two opposing fleets **at sea** with known ship stats (FRP, RNG, ARM, HULL, MV) and medals occupy the same sea zone and a naval battle is triggered  
  When the System computes naval combat strength and resolves the battle  
  Then the System uses the aggregation and durability formulas in this document (including RNG weighting and HULL × (1 + ARM/10)), applies tech modifiers as specified in related specs, and applies a leader naval multiplier only when that side's `leaderKey` publishes one ([leader-bonuses](leader-bonuses) § Bonus Table — `de_ruyter` ×1.15; other keys ×1.0), and produces deterministic outcomes (winner, casualties, and possible retreats) for identical inputs across multiple runs. Fleets in port do not participate in naval combat.

- Given a naval engagement after movement where only faction **A** moved a fleet into the contested sea zone and faction **B** is not on Patrol or Blockade there  
  When the System builds the battle context for resolution per naval-combat-resolution _(CT program spec; out of wiki scope)_  
  Then the System labels faction **A** as the **attacker** (technical **side1**) and faction **B** as the **defender** (technical **side2**).

- Given a naval engagement after movement where faction **A** moved into the zone and faction **B** is on **Patrol** or **Blockade** in that zone  
  When the System builds the battle context for resolution per naval-combat-resolution _(CT program spec; out of wiki scope)_  
  Then the System labels faction **B** as the **attacker** (technical **side1**) and faction **A** as the **defender** (technical **side2**).

- Given the documented naval retreat formula in this document  
  When an implementer checks required per-faction inputs  
  Then the System does not require any **cautious / normal / aggressive** side attribute; retreat’s `enemyAggression` term is derived only from the **opponent’s** mission (`patrol`, `blockade`, or neither) as specified above.

- Given a fleet is **in port at the player's capital province** (and is not the home fleet) and the player issues a `join_home_fleet` order for that fleet  
  When the System resolves the order during the Movement phase  
  Then the System merges that fleet's ships into the home fleet and removes the sea-going fleet. If the fleet is not in port at the capital province, the order has no effect (or is rejected).

- Given a province changes owner during the Combat phase and a squadron of the previous owner is in port there  
  When the Combat phase closes  
  Then the System moves the squadron to the lowest-id sea zone bordering that province with every hull and its move spent, reveals that zone for its owner, and resolves the turn's naval combat with it at sea; if no sea zone borders the province the squadron is scuttled, and an empty yard slip is removed without a report.

- Given a crown's seat is reassigned during the Combat phase  
  When capital loss resolution closes  
  Then the System re-moors the crown's in-port home squadron at the new seat with every hull and instance id, merging it into a squadron already moored there, unless the new seat is inland, in which case the home squadron sorts out of the lost port and the crown has no home fleet until it seats on a coast.

- Given a Great Power’s home fleet (in port at the capital) carries overseas cargo during Extraction/Trade and hostile fleets **at sea** at war with that Great Power are patrolling or blockading relevant sea zones  
  When the System resolves overseas transport and trade for that turn  
  Then the System uses the interception probabilities and escort protection formulas in this document (including the definitions of `escortStrength` and `cargoStrength`) to determine whether cargo and civilian ships are lost, reduces delivered quantities and ship counts accordingly, and applies at most the documented maximum loss reduction from escorts.

- Given naval interception probability is resolved in current product for identical fleet stats and identical seed  
  When the System evaluates mission-based interception and trade/transport interception  
  Then the System uses the hardcoded constants documented in this specification, performs no ruleset lookup for those constants, applies no separate interception tech/composition bonus path, and returns deterministic outputs.

- Given the global tech catalog’s `shipUnlockIds` lists and the ship build economy table in this document  
  When the System loads ship build data  
  Then the System defines a build economy entry for every `ship_type_id` in that table, `carrack` has no unlocking tech (absent from `unlockingTechByShipId`), every id referenced in any `shipUnlockIds` array appears in the table with costs exactly as listed, and implementation values match the table.

- Given the ship combat and cargo stats table in this document  
  When the System resolves naval combat, interception scoring, or home-fleet cargo capacity  
  Then the System uses the listed FRP, RNG, ARM, HULL, MV, intercept_rating, flee_rating, and cargo_hold for each `ship_type_id`, with warship `cargo_hold` equal to 0 for transport capacity sums.

- Given a player owns a capital province adjacent to a sea zone, has treasury and stockpile sufficient for a non-`carrack` ship per the build economy table, and has the unlocking tech for that ship in `techUnlocked`  
  When the player issues a valid naval `BuildUnitOrder` for that ship type during the build phase  
  Then the System accepts the order, deducts treasury and commodities per the table, and adds the ship to the home fleet (subject to topology and capital rules elsewhere in this document).

- Given debug console input `/spawn_ship <ship_type_id> [count]` with a canonical `ship_type_id`, `count` in `1..25`, and a valid human capital/home-fleet context  
  When the app listener applies the typed debug ship spawn event  
  Then the System appends `count` new hull instances to the home fleet using canonical ids `ship_<n>` from `WorldState.nextShipInstanceSeq`, updates `nextShipInstanceSeq` monotonically, persists, and bypasses tech/cost gates.

- Given the crown opens the navy ledger from the muster roll's **The crown's navy ›** door or the `N` key  
  When the sheet paints  
  Then every hull the crown floats in both charts is printed under her squadron's heading with her own name, her **WARSHIP**/**MERCHANT** chip, her class, the catalog's `FRP · RNG · ARM · HULL · MV · strength` line and her holds, the chart and hull readings narrow the rows with their own tallies, **Visit** frames the squadron that flies her, back sets the sheet aside first, and opening the ledger changes no hull, name, hold, station, treasury or turn state.

- Given the crown's **Shipyard** prints at least two ready hull types
  When the player presses **Launch all ready** twice
  Then the System files one `BuildUnitOrder` per ready type in the yard's order, reserves each order's peasant, cash and materials, reads one receipt, and files no type whose order is already waiting; and before the second press the drawer names the line's ducats, materials and workers and the purse it leaves, and the receipt names what was paid.

---

## Testing Approach

- **Unit tests:** Cover naval strength aggregation, retreat probability, interception probability, and the trade/transport interception formulas (including use of `escortStrength` and `cargoStrength`) with deterministic inputs and expected outputs. Cover alignment of `ShipEconomyCatalog` / `NavalStatsCatalog` with the canonical tables in this document (every tech-unlocked ship type plus `carrack`) and at least one sim scenario that builds a non-`carrack` ship when tech and resources are satisfied.
- **Integration tests:** Use sim_game or focused scenarios to verify ship reveal on movement into a sea zone, mission handling (Move/Patrol/Blockade/Beachhead/Defend), one-turn beachhead lifecycle and its interaction with land invasions, and trade/transport raids during Extraction/Trade.
- **Scenario tests:** Construct scenario data for edge cases (e.g. minimal escorts, overwhelming escorts, symmetric and asymmetric naval strength) to validate that interception and raid outcomes remain within documented clamps and respect war/peace conditions.
