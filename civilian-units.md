# Civilian Units

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Overview

**The game supports all six civilian types** per Imperialism II 03-units-civilian: Explorer, Engineer, Builder, Spy, Merchant, Rail Builder. Civilian units are map units — they deploy, move, and work on terrain. They are distinct from workers (population for industry; see [workers-and-population](workers-and-population)).

---

## Civilian Types and Roles

| Unit | Role | Training cost | Unlock | Special |
|------|------|---------------|--------|---------|
| **Explorer** | Explore fog of war; prospect for minerals | 1000 cash, 2 paper | Starting | Prospect uncovers a hidden mineral (or none) on prospectable terrain per court ([DR-20261111-26](dr-20261111-26)); exploration/prospecting carries **no material cost** ("free"), but `explore`/`prospect` inside a Minor/Tribe province require a **Consulate** (or higher) with that faction (Refs #3753 R4) |
| **Engineer** | Build roads, ports, fortifications | 1000 cash, 2 paper | Starting | Roads gather resources; ports and forts in cities/rivers |
| **Builder** | Improve terrain production (mines, farms, ranches, plantations, fur posts, towns) | 1000 cash, 2 paper | Starting | Increases output 1→2→3→4; tech caps max level |
| **Spy** | Presence reveal; passive RP boost in rival GP territory; counter-spy (empire-wide) | 2000 cash, 4 paper | Starting | Presence reveal in non-owner province; passive research boost when spies are in rival GP provinces; `counter_spy` is the only active work order; invisible to other players |
| **Merchant** | Purchase land in Minor Nations/Tribes and New World | 2000 cash, 4 paper | Merchant Companies tech; embassy for purchase_land | purchase_land WorkOrder: tile with resource; embassy required; not at war; cost 15× resource base price. See [tech-tree-diplomacy-civilian](tech-tree-diplomacy-civilian). |
| **Rail Builder** | Upgrade roads to railroads | 2000 cash, 4 paper | Early Steam Engine tech | Rail transports up to 4 resources per tile |

Work costs (materials per build_improvement, build_road, build_fort, etc.) are defined in [extraction-and-improvements](extraction-and-improvements) and [siege-mechanics](siege-mechanics).

---

## Work Order Summary

Canonical list of WorkOrder targets per civilian type. Order engine and suggestions API derive allowed targets and validation from this table and from orders _(CT program spec; out of wiki scope)_.

| Target | Unit | Cost / gates | Duration | Notes |
|--------|------|--------------|----------|-------|
| explore | Explorer | Free (no material cost) | Multi-turn (province size) | Province-level; reveals tiles; in a Minor/Tribe province requires a **Consulate** (or higher) with the owner (Refs #3753 R4) |
| prospect | Explorer | Free (no material cost) | 1 turn (`currentWork`) | Tile-level on prospectable terrain (may be empty); uncovers hidden mineral per court when work **completes**; in a Minor/Tribe province requires a **Consulate** (or higher) with the owner (Refs #3753 R4); [DR-20261111-26](dr-20261111-26) |
| build_improvement | Builder | Lumber + cast iron per level | Config (default 1) | Tile-level; level 1–4; prospect-required minerals → tile must be prospected (same gate as extraction / `purchase_land`) |
| upgrade_town | Builder | Per ruleset | Config | Town tile; town development level |
| build_road | Engineer | 1 lumber + 1 cast iron (level 1); Road Construction for level 2 | Config | 0→1→2; tech for 2 |
| build_port | Engineer | 5 lumber + 5 cast iron | Config | Coastal/river; transport 4 |
| build_fort | Engineer | Per siege-mechanics | 1 turn per level (1/2/3) | Any owned land; raised on the province town tile; fort level 1–3 for the whole province |
| build_hospital | Engineer | 3 lumber + 2 fabric (L1), + 4 lumber + 3 fabric + 2 steel (L2) | 1 turn (L1), 2 turns (L2) | Owned town province; raised on the town tile; Organised Regiments, then Modern Military Funding. The staff eats **2 food per level** a turn, paid last in Consumption; an unfed ward heals at the field's rate ([combat](combat) § Regiment condition; [DR-20261112-04](dr-20261112-04)) |
| build_rail | Rail Builder | 2 lumber + 2 steel | Config | Road 1–2→4; rail tech vs terrain |
| counter_spy | Spy | — | Ongoing | Target = **owned province**; one spy on `counter_spy` anywhere grants empire-wide +5% kill bonus and 10%/turn defection chance against enemy spies in all owned provinces (Refs #3834) |
| purchase_land | Merchant | 15 × resource base price (treasury); validate ≥ cost at assign; **debit at completion**; embassy in Minor/Tribe | 1 turn (`currentWork`) | Tile in Minor/Tribe with resource; not at war; mineral → must be prospected; `purchasedTilesByTileKey` updated at completion |

Spy does not have explore/prospect; Spy's garrison reveal is handled by visibility (see fog-and-exploration-resolution _(CT program spec; out of wiki scope)_), not a work order.

**UI:** The Civilian Units panel shows pending-turn cost previews (commodity icons + quantities or treasury for `purchase_land`) per civilian-units-panel _(CT UI spec; out of wiki scope)_; it does not restate affordability.

**One press files what the realm can raise ([DR-20261116-03](dr-20261116-03), [DR-20261116-06](dr-20261116-06)).** The estates ledger carries a **Raise all ready (n)** press under its chips: the first tap arms with the count, the second files every `READY` row the current view prints in the sheet's own reading order, and the walk stops at the first refusal the rules give (no free crew of the trade, stores short of the price). **The second tap names the line it files ([DR-20261118-21](dr-20261118-21)):** the armed face reads the walk's own count — `Confirm — raise 1 of 5 estates` when the stores and the free crews carry one of the five the view prints, the plain count when they carry them all — and a view whose line carries nothing stands the press down instead of arming an order the rules would refuse. One receipt names what was raised and what still waits; each order is the same `WorkOrder` the row's own press files, so a batch never bypasses a gate. **The towns, walls and wards presses went with their sheets ([DR-20261120-12](dr-20261120-12)):** the realm sheet raises nothing, and a province's town, fort or ward is the dossier's own order. The estates' press files every estate the view prints as buildable, and a **Ready** reading beside **All** is exactly that view — the rows whose own Build gate is open — in the sheet's print order (the province the card was opened on, then the reading, then the status rank, the resource and the tile). Its rows are keyed by tile rather than by province, so the shared walk hands the order hook the whole target; the refusal, the arm-then-file and the one receipt are the press's own.

**The press prices the line before the crown signs ([DR-20261118-12](dr-20261118-12)).** The estates ledger prints, under the press, what the second tap would spend: one wrapped line reads `12 Lumber · 12 Cast Iron · 2 Builders — the stores keep 28 Lumber, 28 Cast Iron.`, or, when the walk stops short, `4 Lumber · 4 Cast Iron · 1 Builder — 1 of 2 waits: Stores are short of 4 lumber.` The walk is the press's own — every ready row the view prints, in its order, each priced against the stores the orders before it leave and against the free crews of the sheet's trade **on the chart the row stands on** — a Builder for the estates, and a crew works only the chart it is on, so a Builder across the water raises nothing at home ([DR-20261118-17](dr-20261118-17)) — stopping at the first refusal the rules give, in the order's own words. A later row's printed price is not its cost inside the line, because an order ties up a crew and draws the stores down as it files; the estates' **H8 bootstrap** is re-priced per estate for the same reason. The confirm names the line's own count ([DR-20261118-21](dr-20261118-21)) — the count alone when the walk carries the whole view — and the line is hidden when the view holds nothing ready; a view whose line carries nothing prints only the refusal, in the rules' own words, and stands the press down. It orders nothing: the press still files, and every price, gate and wait stays as published.

---

## Work Types and Multi-Turn Builds

- **Explorer work:** Uses `WorkOrder` targets `explore` and `prospect`. Explore is **province-level** and completes over multiple turns per fog-and-exploration-resolution _(CT program spec; out of wiki scope)_. Prospect is **tile-level** with **one** turn of `currentWork`; the prospected-set update runs at **completion** in Build/Work, not at accept-only.
- **WorkOrder** specifies both an **action** (e.g. `build_improvement`, `build_road`) and a **target tile** (`targetTileKey`). Civilians can move to and act on a tile different from their current tile (Imperialism-style).
- **Builder work:** Uses `WorkOrder` targets `build_improvement` and `upgrade_town`. Each completed order increases the tile's improvement level by 1 (or upgrades a town) after a **multi-turn build** whose duration increases with target level and terrain; costs and turn counts derive from Imperialism II (e.g. Level 1 cheaper/faster than Level 4). See [extraction-and-improvements](extraction-and-improvements) and development-resolution _(CT program spec; out of wiki scope)_. **The crown reads its own towns ([DR-20261115-12](dr-20261115-12)):** the realm sheet's **Defence** view prints each province's town level, and the step that raises it is this dossier's own `upgrade_town` order — the separate **THE CROWN'S TOWNS** sheet, its **Towns ›** door and its `B` key are gone ([DR-20261120-12](dr-20261120-12)); the plan's own price, wait and gate are still the order's, read under the dossier's press. **The step names what the level pays ([DR-20261118-06](dr-20261118-06)):** under the price, the province dossier's `upgrade_town` row prints the level's own payoff — `L2 pays 1 manufacture per 4 raw its own estates deliver · the Garments works need a level-2 town`, `L3 pays no manufacture — it is the road to L4`, `L4 pays 2 manufactures per 4 raw its own estates deliver · the Rum works need a level-4 town` — off `TownIndustry`'s bonus table and the recipe catalogue's `min_town` gate, so a level that pays nothing says so before the crown pays for it.
- **Engineer work:** Uses `WorkOrder` targets `build_road`, `build_port`, `build_fort`, and `build_hospital`. Each completed order constructs or upgrades transport/fortification/hospital on the **target tile** after one or more turns, consuming lumber and metal per 02-economy _(CT external spec; out of wiki scope)_ mirrored in ruleset config. **The crown reads its own walls ([DR-20261116-01](dr-20261116-01)):** the realm sheet's **Defence** view prints each province's fort, its guns and the ground it fights on, and the step that raises the wall is this dossier's own `build_fort` order — the separate **THE CROWN'S WALLS** sheet, its **Walls ›** door and its `V` key are gone ([DR-20261120-12](dr-20261120-12)); the fort table's own price, wait and study still gate the order's press. **Each raise prices what it buys ([DR-20261117-05](dr-20261117-05)):** the wall row prints the soak and the battery the next level brings — `L1 soaks 10 wall hp with 1 gun (+10 hp, +1 gun)` — and this dossier's ward order prints the rest, the wear and the ration of the next ward — `L2 rests 55%, wear 65%, staff 4 food (+15% rest, -15% wear, +2 food)` — both read off the tables combat resolves against. The crew's own work-order list names the transport a road, a harbour or a railroad lands on the tile, which is the ceiling the Extraction formula puts on the estate there: `Transport 2 — an estate here gathers up to 2 a turn`, a harbour reading `Landfall · Transport 4 — an estate here gathers up to 4 a turn`. No line where there is no raise — a finished work, or a crew already on it — and no price, gate or wait moves.
- **Rail Builder work:** Uses `WorkOrder` target `build_rail`. Each completed order upgrades an existing road tile (transport level 1 or 2) to railroad (transport level 4) over multiple turns, costing 2 lumber + 2 steel; validation requires per-tile terrain from the region tile map and the transport tech appropriate to that terrain per [tech-tree-transport](tech-tree-transport). Authoritative material cost: `packages/game data package` `work_order_costs.dart` (`workOrderCostBuildRail`). **The province dossier presses it ([DR-20261117-10](dr-20261117-10)):** a railroad is planned on a road ahead of the crew, so the dossier carries **RAILROADS** — one line per crown road tile that can still go rail, naming the estate it serves and its transport level, with one **Lay railroad** press that sends the nearest idle Rail Builder onto that tile at the published price and wait. The block reads the same gate the crew's own order reads (crown land, a road below railroad, the terrain's transport tech), offers no tile a Rail Builder is already on, and hides itself when a province has nothing to rail; a rail pick's `Follow` press opens the dossier at the same row.
- **Spy:** (1) **Presence reveal:** While a Spy is in a non-owner province, that province's tiles already known to the Spy's owner at `fogged` or better are fully visible to it (a Spy never reveals `unknown` terrain or unprospected minerals — [DR-20261109-04](dr-20261109-04), [fog-and-exploration](fog-and-exploration) § Explorer vs Spy); when the Spy leaves and no other Spy from the same owner remains there, visibility reverts to fogged **immediately** at end-of-turn (no grace timer). (2) **Passive RP boost:** A Spy present in any rival GP province (idle or on `counter_spy`) confers +15% RP per qualifying rival GP during Research for slots researching techs that rival already unlocked (funding ≥ Low). (3) **counter_spy:** WorkOrder target = any **owned** province; one Spy on `counter_spy` anywhere grants empire-wide +5% kill chance against enemy spies and enables 10%/turn defection rolls for survivors. (4) **Invisibility:** Spy province locations are invisible to all players except the Spy's owner. (5) **Court reports:** After turn resolution, if at least one Spy of owner `H` remains in a province whose owner is faction `F` (`F ≠ H`), `H` is entitled to last-turn **court reports** for `F`: `F`’s diplomatic acts, battles `F` fought, provinces `F` captured or lost, and technologies `F` completed. PlayerView-safe; never true `hiddenAgenda`. Presence reveal / RP / counter-spy unchanged. Leaving the last Spy still fogs at EoT (**UXD-002** leave warning). Digest: intelligence-digest _(CT program spec; out of wiki scope)_. UI: intelligence-council _(CT UI spec; out of wiki scope)_. Refs #3834, #4476. **Current product ([DR-20261110-03](dr-20261110-03), [DR-20261110-07](dr-20261110-07)):** (1)–(5) are live. A Spy crosses any border without a declaration, holds its host province's charted tiles, and adds +15% per shadowed rival Great Power, once per court and only at funding ≥ Low, added to Industrial Funding before a single floor; the host is the owner of the tile the Spy stands on, so a purchased deed counts. `counter_spy` is an ongoing order on an owned province: one anywhere gives the empire +5% to kill enemy Spies in its own land, and 10% per turn for a survivor to defect, with a killed Spy costing 8 relations with the territory's owner. A Spy that ends the resolved turn on a rival Great Power's land earns that court's **court reports**: one digest of up to eight lines naming its own diplomatic acts, the land and sea battles it fought, the provinces it took or lost, and the technologies it finished that turn. The digest reads under that crown's chronicle in the court panel — it is not a toast ([hud-toasts](hud-toasts)); opponents the viewer has not met stay "Unknown faction", and the despatch is replaced each resolution. What the despatch reveals also feeds the court dossier ([DR-20261110-25](dr-20261110-25)): each study the court finished is written as tech-thief evidence (+2), and the works its builders began are kept as build notes that weigh on no agenda. The turn-start [Gazette](the-gazette) is a separate sheet ([DR-20261110-14](dr-20261110-14)): a watched court's public acts print there without a Spy, but its battles print only where the crown's chart reaches them, and its finished studies never do — those stay this despatch and the dossier ([DR-20261110-28](dr-20261110-28)). **The crown reads its own eyes ([DR-20261115-10](dr-20261115-10)).** The court ledger's **EYES ›** door (or `I`) opens **THE CROWN'S EYES**: every spy the crown holds in both charts with the duty its posting earns — `shadow` (a rival Great Power's land: +15% research and her court reports), `watch` (a Minor's or Tribe's land: the province's charted tiles stay visible), `screen` (`counter_spy` at home), `idle`, or `aboard`; every Great Power but the reader's own marked **shadowed** (naming the province) or **unobserved**, with the count and the rule the college pays by; and whether the counter-espionage screen is up, where the spy holding it stands, or how a crown raises one. A row's **Visit** opens the spy's map and dossier. Every reading is the rules' own predicate — `SpyRules.is_foreign`, `SpyRules.screened_owners` and the host test `SpyNetworks.qualifying_rivals` makes — so the sheet never names a share the Research phase would not pay; it moves no spy, sets no order and rolls no die.
- **Merchant:** **purchase_land** WorkOrder: target = tile in Minor/Tribe province that has a resource; if resource requires prospecting, player must have prospected that tile; player must not be at war with that Minor/Tribe; cost = 15 × resource base price (treasury) debited when work **completes**; requires **embassy** with that Minor/Tribe; assign-time validates `treasury >= cost` without debiting. **A tile may be purchased by at most one GP;** once recorded in `purchasedTilesByTileKey` at completion, no other GP may purchase that tile (validation rejects). Building a Merchant unit requires Merchant Companies tech; purchasing land requires embassy (see [tech-tree-diplomacy-civilian](tech-tree-diplomacy-civilian)). **A rival opens the door it means to use** ([DR-20261116-17](dr-20261116-17)): the Merchant's tech is studied as a **door** by any court with a priced, charted deed to sign; the envoy nudge goes to the court's **cheapest deed partner alone** (never to every charted Minor — warmth bars the declaration), and the chain takes the court's one diplomacy order ahead of a **Minor or Tribe** war while it is walking, never ahead of a Great Power front. The hire follows the door: once the court's first Builder and Engineer stand, one Merchant is taken **ahead of the second Builder** and the survey queue, because the door it serves closes again when the Minor is absorbed or the war turns. **The deed develops the province ([DR-20261112-01](dr-20261112-01)):** at completion the Minor or Tribe province's town is set to `min(4, 1 + deeds)`, where `deeds` counts every tile any GP has purchased there — one deed to level 2, two to 3, three to 4. A town never falls when a deed is lost, and a Great Power's own province never grows this way (see [extraction-and-improvements](extraction-and-improvements) § Town manufacturing bonus). **The row names what the deed buys ([DR-20261118-05](dr-20261118-05)):** under the Merchant's price the sheet prints the unit the crown's bid fills first on and the share a rival's purchase pays it, then the town level this deed develops — `Deed: your bid fills first on 1 grain / turn, and a rival's buy pays you a share · Genoa's town rises to L2` — and prints no unit clause on ground the seller can never work (a mineral no Minor prospects never reaches the book), so the line promises only what the market or the town will deliver; the crew's own sheet names the deed's holder and that same right.

---

### Overseas deployment

[DR-20261109-17](dr-20261109-17). A civilian reaches the New World aboard a crown squadron; no settler unit exists.

- **Boarding.** A civilian standing in a province where its owner keeps a squadron **in port** may board it. One hull carries one civilian; a squadron carrying an army carries none. Boarding spends the civilian's move and takes it off the map; the squadron keeps its own move. A rival court musters its colonist at its **own harbour** — its seat when the seat has a port, else its lowest-id port province — and sends the squadron there to take it aboard; a court with no harbour starts no voyage ([DR-20261111-05](dr-20261111-05)). **The block mans a whole berth in one press ([DR-20261119-18](dr-20261119-18)):** the passenger block carries one **Take all ready (n)** under its embark rows — the same arm every one press uses, so the first tap names the line and the second files it (`Confirm — take 2 of 3 crews`) — and the walk takes the idle crews the block prints in its own order, each through the published gate and then against the **berths the crews before it leave** (one hull, one civilian), stopping at the first refusal the rules give; a line under the press names the crews the berths refuse and the rules' own sentence, one receipt names what went aboard (`3 crews are taken aboard at Madrid`), and a berth that falls short says which crew waits and why. The single press per crew stays, and a script or the auto flow still boards one at a time. **The crown reads her own voyage ([DR-20261121-08](dr-20261121-08)):** under the block's note, one gold line names the step the court's own colonisation pass would take with **this** squadron — `the court would take an Explorer aboard at Cádiz`, `the court would sail her for the Mar Caribe — the first leg to the Passage`, `the court would dock her at Cádiz — the harbour the voyage musters at`, `the court would cross the Passage with an Explorer aboard`, `the court would put an Explorer ashore at (26, 41) — Plains · grain` — read by `MapPlayColonisationAi.step`, the same call the rival pass applies, so it can never name a boarding or a coast the rules refuse. A squadron the plan does not name, a hull that has already sailed, a crown with no ledger, an observer session, a decided campaign and a court that runs no planner carry none; a reading orders nothing, and the crown still presses her own rows.
- **Landing.** A squadron carrying colonists may put one ashore at its **port province**, or — at sea — on a **coastal land tile** bordering its sea zone. Explorers and Merchants may land on any coast; Builder, Engineer, Rail Builder and Spy need **crown land** (a purchased deed counts). A landing reveals the tile and its orthogonal neighbours ([DR-20261109-04](dr-20261109-04)) and never the province. A civilian may land the same turn it boarded and sailed. **The crown names the ground ([DR-20261118-19](dr-20261118-19)):** the squadron's passenger block groups the legal tiles by the coast they stand on — a coast with one legal ground lands in a single press — and opens a coast's grounds when it holds several, so the press that lands carries the tile the crown read; a coast named without a tile lands on the first legal ground, which is how a script or the auto flow lands, and the tile then decides what the landing charts and where the crew works next. **The press names the crew too ([DR-20261118-23](dr-20261118-23)):** the block reads one line per crew kind per coast (two crews of one kind read one line, because which of them steps off is no choice the crown can tell apart), each ground prints the terrain and the commodity the chart allows — never an uncharted tile or an unprospected mineral — and the press lands the kind it named; a ground that kind cannot take answers in that crew's name. **The crown's own seat reads first ([DR-20261118-28](dr-20261118-28)):** a squadron docked in its own port prints the province's **town site** above the coast's grounds — `Put the Explorer ashore at Madrid (26, 41) — Plains · grain` — so a crown that only wants the crew ashore at home lands it in one press instead of opening a list that may hold a whole province of ground; the seat is offered only when that crew kind may take it this turn, and the grounds stay under it unchanged. **The list is a window ([DR-20261119-03](dr-20261119-03)):** a coast's open grounds ride a window of whole rows of their own — four on a handset, eight on the atlas, every row when the coast holds fewer — under the way back, so a port province's whole land never grows the passenger block and the drawers under it stay a short swipe away. **A rival reads the ground ([DR-20261119-05](dr-20261119-05)):** its colonist lands on the charted coastal tile whose commodity its own open recipes turn and its store holds short of the reserve target — the compass order breaking any tie — and sails first for a zone whose charted shore fronts one; an unprospected mineral is never read, and a caller with no appetite keeps the published order.
- **Passages and losses.** Colonists cross a warp passage with their squadron. A squadron sunk in naval combat takes its passengers with it, and a squadron cannot break up a hull while that would leave fewer hulls than passengers (regiments or colonists).
- **Home prospecting.** A court whose own land still holds unsurveyed ground keeps an Explorer for it: the voyage leaves a prospector behind (the second crew is hired ahead of the estate queue), and only the crew the voyage will board waits at the harbour (issue #894).

### Per-player tile exclusivity (Builder, Engineer, Merchant)

- **Rule:** For a given **player** and **tile** (`targetTileKey`), at most **one** of that player's **Builder**, **Engineer**, or **Merchant** units may have **active or newly assigned** work targeting that tile in a turn. This applies to:
  - Multi-turn development work (`build_improvement`, `upgrade_town`, `build_road`, `build_port`, `build_fort`, `build_hospital`) on owned tiles.
  - Tile-level **purchase_land** work by Merchants on Minor/Tribe tiles.
  - Both existing `Unit.currentWork` (multi-turn work already in progress) and newly submitted `WorkOrder`s for the same tile in the current turn.
- **Scope:** This exclusivity is **per player** only — other factions may still have their own development or purchase work on the same tile when game rules allow them to be present there. Explorers, Spies, and Rail Builders are **not** subject to this exclusivity rule.

Multi-turn progress for all civilian work is tracked in the model and resolved during the Build/Work phase; `Unit.status` is **idle** or **working** only (on completion, status is set to idle). See orders _(CT program spec; out of wiki scope)_ and development-resolution _(CT program spec; out of wiki scope)_.

---

## Acceptance Criteria

- Given the player has sufficient treasury cash and stockpile paper for a civilian unit type in the Civilian Types and Roles table  
  When the player issues a build order for that civilian unit and the order is accepted  
  Then the system creates a civilian `Unit` with `type` equal to the requested civilian type, deducts the listed cash from the player's treasury, deducts the listed paper from the player's stockpile, and does not change any worker counts or food consumption.

- Given the player submits a `WorkOrder` with `unitId` referencing a civilian unit and `action` equal to one of the Work Order Summary targets that is allowed for that unit type  
  When the system applies Build/Work orders for the turn and the player has all required materials in treasury/stockpile (for `purchase_land`, sufficient treasury is validated at assign; treasury is debited only when that work completes)  
  Then the system marks that civilian unit's `status` as `working`, reserves or deducts material costs that are due at assign time per target rules, and starts multi-turn progress (`currentWork`) without applying terrain, visibility, purchase, or prospection **primary** effects until progress completes (except where a target explicitly completes in the same tick after decrement per development-resolution _(CT program spec; out of wiki scope)_).

- Given a civilian unit has an active multi-turn `WorkOrder` and its work duration expires at the end of the current Build/Work phase  
  When the system resolves development for that phase  
  Then the system applies exactly one level of the specified effect to the `targetTileKey` (e.g., improvement level increase, road/rail/fort/port construction), sets the unit's `status` to `idle`, and clears the unit's active work so it does not continue on the next turn.

- Given an Explorer civilian unit with `status = idle` is located in a province that still has fogged tiles  
  When the player assigns an `explore` `WorkOrder` to that Explorer  
  Then the system starts a multi-turn exploration process for that province and, on completion, reveals all tiles in that province to the Explorer's owner according to fog-and-exploration-resolution _(CT program spec; out of wiki scope)_.

- Given a Great Power `A` controls an Explorer and the target province is owned by a Minor Nation or Tribe `F` with which `A` holds **no** Consulate (overture stage `none`) (Refs #3753 R4)  
  When `A` submits an `explore` or `prospect` `WorkOrder` targeting a tile in `F`'s province  
  Then the system rejects the work order at validation with reason `Establish a consulate before exploring or prospecting`, assigns no work, and deducts no cost.

- Given a Great Power `A` controls an Explorer, the target province is owned by a Minor Nation or Tribe `F`, and `A` holds at least a Consulate (overture stage `tradeConsulate`, `embassy`, `nap`, or `joinEmpire`) with `F` (Refs #3753 R4)  
  When `A` submits an `explore` or `prospect` `WorkOrder` targeting a tile in `F`'s province  
  Then the system does not reject the order for the Consulate gate (acceptance remains subject to existing fog/visibility, unit-availability, and mineral-eligibility rules).

- Given a Spy `WorkOrder` is issued (target `counter_spy` against an own province) (Refs #3753 R4.4)  
  When the system validates the order  
  Then the Consulate gate does not reject the order, because no Spy work target is a Minor/Tribe province in current product (the gate is inert for Spy).

- Given a Spy civilian unit controlled by the player is present in a province that is not owned by that player  
  When the system evaluates visibility for that player's map each turn  
  Then the system treats that province as fully visible for that player, and when the last Spy from that owner leaves that province, the system reverts all tiles in that province to fogged at end-of-turn unless revealed by another source.

- Given two Spies from the same owner are present in the same foreign province and one Spy leaves  
  When the system resolves end-of-turn fog decay  
  Then the province remains fully visible to that owner because at least one Spy remains.

- Given Great Power `H` has at least one Spy remaining after spy-resolution in a province owned by faction `F` (`F ≠ H`), and `F` completed a technology and declared war this turn  
  When the system builds the last-turn intelligence digest  
  Then the digest includes one spy-report block for `F` observed by `H` covering those acts, and does not include `F`’s `hiddenAgenda`.

- Given Great Power `H` has no Spy remaining in any province owned by `F` after spy-resolution  
  When the system builds the last-turn intelligence digest  
  Then the digest includes no spy-report block for `F` observed by `H`.

- Given a Spy civilian unit controlled by the player has an active `counter_spy` `WorkOrder` targeting an owned province  
  When the system resolves the pre-Research spy-resolution sub-step  
  Then the system applies empire-wide +5% kill chance against enemy spies in all player-owned provinces (no per-province stacking) and rolls 10% defection for surviving enemy spies in counter-espionage territory.

- Given a Merchant civilian unit controlled by the player has an active `purchase_land` `WorkOrder` targeting a tile in a Minor Nation or Tribe province that has a resource, the player is not at war with that Minor/Tribe, the player has an embassy with that Minor/Tribe, and any mineral resource on that tile has already been prospected by that player  
  When the system completes that `purchase_land` work (`remainingTurns` reaches 0 in Build/Work)  
  Then the system deducts treasury cash equal to 15 times the resource base price, transfers ownership of that tile (and its resource) to the player, records the tile in `purchasedTilesByTileKey`, and leaves diplomatic status with that Minor/Tribe unchanged.

- Given a Rail Builder civilian unit controlled by the player has an active `build_rail` `WorkOrder` targeting a tile that currently has transport level 1 or 2, per-tile terrain is present on the region tile map, and the player's unlocked transport techs allow railroad on that terrain per [tech-tree-transport](tech-tree-transport)  
  When the system completes that work after the configured duration  
  Then the system upgrades the tile's transport level to railroad (transport level 4), deducts 2 lumber and 2 steel once for that work, and does not allow another `build_rail` order on that tile while it already has transport level 4.

- Given the player submits a `build_rail` `WorkOrder` for a tile whose transport level is not 1 or 2, or whose terrain cannot be read from the tile map, or whose terrain is not yet covered by the player's unlocked rail techs  
  When the system validates work orders at order submit time  
  Then the system rejects the order with a clear reason and does not assign `build_rail` work to that unit.

- Given a civilian `Unit` of any type exists on the map  
  When the system evaluates that unit's `location` and any `WorkOrder.targetTileKey` for rules that depend on province or region identity  
  Then the system derives province and region solely from the prefixed tile key format `regionId|provinceId|x|y` and never treats a bare `provinceId` without its `regionId` as a valid reference.

- Given the system resolves the Build/Work phase for all civilians in a turn  
  When it completes processing of all active `WorkOrder`s for that turn  
  Then every civilian unit has `status` equal to either `idle` or `working` (no other values), with `working` only for units that still have an active, incomplete multi-turn `WorkOrder`.

- Given a player controls at least one Builder, Engineer, or Merchant unit and any of those units already has active multi-turn `currentWork` whose `tileKey` is `T`  
  When the player submits a new `WorkOrder` for any of their Builder, Engineer, or Merchant units with `targetTileKey = T` in the same turn  
  Then the system rejects the new work order during validation with a reason that clearly indicates the tile already has development or purchase work for that player, and the new order is not added to that player's `workOrdersByPlayerId`.

- Given a civilian stands in a province where its owner keeps a squadron in port, the squadron carries no army, and it has a hull free for one more civilian  
  When the player boards that civilian  
  Then the system marks it embarked on that squadron, removes it from the land (spending its move), and the squadron may sail afterwards.

- Given a squadron carrying colonists is at sea in a zone bordering a coastal land tile  
  When the player lands a colonist there  
  Then the system places the civilian on that tile, reveals the tile and its orthogonal neighbours to the owner, and the other type rules (crown land for Builder/Engineer/Rail Builder/Spy) still decide whether the tile is legal. The passenger block names every legal ground of the coast ([DR-20261118-19](dr-20261118-19)); a command that names only the coast lands on the first legal ground.

- Given a squadron is sunk in naval combat while it carries colonists  
  When the system applies the battle's losses  
  Then every carried civilian is removed from the game with the squadron.

- Given a player submits multiple `WorkOrder`s in the same turn for their Builder, Engineer, or Merchant units where two or more of those work orders have `targetTileKey` equal to the same tile `T`  
  When the system validates that player's work orders in submission order  
  Then the first valid work order for tile `T` may be accepted, and every subsequent Builder/Engineer/Merchant work order for tile `T` from that player in that turn is rejected with a reason indicating per-player tile exclusivity.

---

## Relations

- **Unit** (type = civilian) → has owner (player id) and **location** = **tileKey** only (required, format `regionId|provinceId|x|y`); province and region are derived from tileKey. Work is ordered via WorkOrder (unitId, action, targetTileKey). Military and naval units do not have tileKey. See [fog-and-exploration](fog-and-exploration).
- **Assignment tracking (current schema):** Civilian units may persist `originTileKey` (tile before current assignment) and `assignedTileKey` (current assignment destination). While work is in progress, `tileKey` represents rendered intent placement (typically equal to `assignedTileKey`). On completion, both tracking fields are cleared; on cancel, `tileKey` is restored from `originTileKey` and both tracking fields are cleared.
- **Province identity:** Civilian **location** (tileKey) and WorkOrder **targetTileKey** use the prefixed tile key format `regionId|provinceId|x|y`. Province and region for a civilian are derived from tileKey; any province lookup (e.g. for work cancel, build_port) must use the full province id (`regionId|localId`). See [world-model-identity](world-model-identity).
- Civilian units have a **training cost**: cash is deducted from the player's **treasury** and paper from the player's **stockpile** when the unit is built. Work orders consume materials (lumber, metal, etc.) as defined in extraction-and-improvements and siege-mechanics. Materials are deducted when the work is **assigned** (during Build/Work phase application of WorkOrder); validation checks treasury/stockpile at order submit time.
- Civilian units do not eat food; they do not consume workers when built (unlike military/naval).

---

## Implementation

See [world-model](world-model) for Unit entity. Implementation scope: civilian types per this doc; military per [military-units](military-units).

### Playable slice (Empires of the Sea code)

Game milestones implement the starting three first; the tech- and diplomacy-gated
types follow.

| Area | Shipped | Notes |
|------|---------|-------|
| Roster | Explorer, Builder, Engineer, Spy; tech-gated Merchant and Rail Builder | Spy has no work order: its verbs are passive |
| Training | Capital province, cash + paper | Every shipped type; a **rival at war hires no new Explorer or Merchant** — the crews that serve the voyage and the Tribe chain its footing has already shut (`at war: no new crew`, [DR-20261116-15](dr-20261116-15)) — while Builders, Engineers and Spies keep hiring. **The rail names what a hire buys and what it waits on ([DR-20261118-09](dr-20261118-09)):** under every `Train <craft> · <price>` row one line prints the craft's own work from the Role column — `Charts a province and prospects its ground`, `Buys land in a Minor's or Tribe's province` — and, for a Merchant or Rail Builder whose study has not landed, `· needs Merchant Companies` / `· needs Early Steam Engine` in the sheet's crimson with the press greyed out and the same sentence on its tooltip, so the rail never offers an order the rules would refuse; the gate is the roster's own `unlock_tech` reading, shared with the order that refuses the hire, and nothing a hire costs moves. **The rail names the court's own hire order ([DR-20261121-06](dr-20261121-06)):** one gold line above the craft rows prints the crew the court's civilian pass takes next at that capital — `Your hire order takes a Builder next — 1,000 cash + 2 paper.` — or the archetype taste that leads it (`Your court's taste takes an Explorer next — …`), the footing that shuts it (`At war your hire order takes no new Explorer — the front's own crews keep hiring.`, `The bank holds the purse: your hire order takes no new crew.`), the study or the purse the queue's next crew waits on (`Your hire order takes a Rail Builder next, and waits on Early Steam Engine.`), or that every crew the region still asks for already stands. The reading is the pass's own `training_order` on the crown's own ledger, staff and studies; nothing is queued, paid or mustered; and a province that is not the capital prints none |
| Movement | One orthogonal land tile per turn | Builder work orders may target another owned resource tile and relocate the unit; cancel returns it; Explorer, Merchant and Spy cross any border |
| Work | explore, prospect, build_improvement, build_road, build_port | Target = the unit's tile, or any owned resource tile for a Builder; materials paid at assign, not refunded; upgrade levels above the extraction tech cap are refused |
| Resolution | Build/Work pass at end of turn | Improvement yields credit the stockpile after the pass |
| Extraction | Connected improvements yield per extraction formula | `min(improvement, tech cap, transport, town)`; mineral prospecting required |
| Presence | Explorer or Spy in a province keeps its charted tiles fully visible | Never promotes `unknown`; prevents end-of-turn re-fog |
| Spy tradecraft | +15% RP per shadowed rival Great Power | Once per court, funding ≥ Low, added to Industrial Funding before one floor ([DR-20261110-03](dr-20261110-03)) |
| Empire roster | Every civilian in both worlds, filtered by world, craft and **orders** | `All / Idle / At work`, each chip counting what the other filters leave; the idle reading is the turn's chore ([DR-20261115-07](dr-20261115-07)). **Find the next crew that waits** walks the idle crews one press at a time — the next one after the crew now selected, wrapping, crossing charts — and prints the crew it found and how many still wait; a crown with every crew at work is offered no press |
| Crew dossier | The selected crew's sheet | Every order its type may take, priced and gated, what the transport orders land, and — for a crew of the crown that waits — the court's own pick, priced by the ledger that sells it (`The court would raise the lumber camp — L2 pays 2 timber / turn (+1).`, [DR-20261117-06](dr-20261117-06)) |
| Survey reading | The chart, with the survey lens open | The ground each pick names wears a dashed gold ring with a plotted point at its centre — one ring per ground, a dotted step from the crew where the pick is off its own tile — and no mark on ground the crown has not charted, for a crew at work or for a crew this chart does not hold ([DR-20261117-07](dr-20261117-07)) |
| Estates ledger | Whole-realm improvement view | Yield, blockers, filters, Build / Cancel / Map actions; a **Ready** reading and one **Raise all ready (n)** press ([DR-20261116-06](dr-20261116-06)); each row prices the raise it offers — what the next level gathers (`L2 pays 2 timber / turn (+1)`), the cap that holds it flat, or the road/survey it waits on ([DR-20261117-03](dr-20261117-03)); a sealed coast's rows read the harbour blockaded and yield what the phase pays ([DR-20261110-13](dr-20261110-13)) |

**Engaging a civilian is a `BuildUnitOrder`.** A hire is queued in the Orders phase, paid and mustered at the capital in the Build/work pass at the turn's close, and the unit takes orders with the next turn. Its completion prints on the crown's [Gazette](the-gazette) § Item catalog that turn; an order the turn cannot keep is refused at resolution and never printed ([workers-and-population](workers-and-population) § Phase placement).

Road level 2 (*Road Construction*) and the gathering tree's caps are **live**:
`CivilianTransport` gates the road's next step on `road_construction` and each
railroad on its terrain's steam or dynamite study, and every extraction cap the
gathering tree lifts reaches the phase through `TechCatalog.extraction_caps`.
`build_fort` rises on the province town tile and stays province-scoped (see [DR-20261110-27](dr-20261110-27)).
