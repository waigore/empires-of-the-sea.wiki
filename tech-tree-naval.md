# Tech Tree — Naval (Merchant and Warships)

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Merchant Ships

| id | name | era | prerequisites | effects |
|----|------|-----|---------------|--------|
| superior_hull_design | Superior Hull Design | 1 | — | **Unlocks:** construct **Fluyte** merchant hull. **Unlocks:** prerequisite for `improved_sail_design` and `navigation`. |
| improved_sail_design | Improved Sail Design | 2 | wind_saw_mill, superior_hull_design | **Unlocks:** construct **Trader**. **Unlocks:** prerequisite for `advanced_hull_design` (with `university` and `privateering_companies`). |
| convoying | Convoying | 2 | merchant_companies | **Unlocks:** construct **Galleon**. **Unlocks:** prerequisite for `large_hulls` (with `wind_saw_mill` and `navigation`). |
| navigation | Navigation | 1 | superior_hull_design | **Unlocks:** construct **Sloop**. **Unlocks:** prerequisite for `large_hulls` and `privateering_companies`. |
| large_hulls | Large Hulls | 2 | wind_saw_mill, navigation, convoying | **Unlocks:** construct **Indiaman**. **Unlocks:** prerequisite for `ship_of_the_line` (with `large_copper_and_tin_mines`). |
| clipper_ships | Clipper Ships | 4 | circular_saw, advanced_hull_design | **Unlocks:** construct **Clipper** fast merchant hull. |
| paddlewheels | Paddlewheels | 3 | advanced_hull_design, early_steam_engine | **Unlocks:** construct **Raider**. **Unlocks:** prerequisite for `merchant_steamships` (with `riverboats`). |
| merchant_steamships | Merchant Steamships | 4 | paddlewheels, riverboats | **Unlocks:** construct **Merchant Steamship** steam cargo hull. |

---

## Warships

| id | name | era | prerequisites | effects |
|----|------|-----|---------------|--------|
| advanced_hull_design | Advanced Hull Design | 3 | university, improved_sail_design, privateering_companies | **Unlocks:** construct **Frigate** (high **intercept**, moderate **flee** — fast interceptor role per Notes below). **Unlocks:** prerequisite for `clipper_ships` and `paddlewheels`. |
| ship_of_the_line | Ship of the Line | 3 | large_hulls, large_copper_and_tin_mines | **Unlocks:** construct **Ship of the Line** battle-line capital hull. **Unlocks:** prerequisite for `advanced_iron_working` (with `industrial_funding_of_research` and `paddlewheels`). |
| privateering_companies | Privateering Companies | 2 | navigation, diplomatic_expertise | **Improves:** naval **interception** and **trade-raid** effectiveness on **Patrol** / **Blockade** when those rules apply. **Unlocks:** prerequisite for `advanced_hull_design` (privateering-doctrine path to frigates and later hulls). |
| advanced_iron_working | Advanced Iron Working | 4 | ship_of_the_line, industrial_funding_of_research, paddlewheels | **Unlocks:** construct **Ironclad** armored steam warship. |

---

## Notes

- Large Copper and Tin Mines (gathering) is also required for Ships-of-the-Line; same tech id in catalog.
- Naval unit types and ship build enter scope in Phase 5; full naval combat, interception, and trade-raid formulas are shared between tech tree and program specs and may be tuned via ruleset config.
- Ship categories:
  - **Fast interceptors:** Sloops, Frigates, Raiders — higher base intercept and flee ratings; best on Patrol/Blockade.
  - **Battle ships:** Galleons, Ships-of-the-Line, Ironclads — high FRP/ARM/HULL; stronger in decisive fleet battles but weaker at chasing fast raiders.
- **Debug console bypass:** The debug-only `/spawn_ship` command (see debug-console-panel _(CT UI spec; out of wiki scope)_) may append hull instances for any canonical `ShipEconomyCatalog` type to the human home fleet at capital regardless of the player’s `techUnlocked` set. Normal ship construction and `BuildUnitOrder` validation remain governed by this unlock table and [ships-and-naval](ships-and-naval).

---

## Acceptance Criteria

- Given the naval tech table in this doc and the global tech catalog  
  When the System validates the catalog at startup  
  Then the System ensures that each naval tech id is unique, that its prerequisites refer to techs present in the catalog, and that each ship type unlocked by these techs has corresponding **build economy** and **naval stats** rows in the canonical tables under [ships-and-naval](ships-and-naval) (ship build economy and ship combat/cargo stats), with implementation catalogs matching those tables.

- Given a player has unlocked a naval tech such as `superior_hull_design`, `improved_sail_design`, `convoying`, `large_hulls`, `clipper_ships`, `paddlewheels`, `merchant_steamships`, `advanced_hull_design`, `ship_of_the_line`, `privateering_companies`, or `advanced_iron_working`  
  When the System evaluates which ship types are buildable for that player during a build phase per [ships-and-naval](ships-and-naval)  
  Then the System allows the player to build exactly the ship types listed in this table as effects of the unlocked techs (plus any baseline ships that require no tech, plus any type the court already flies or has flown — a hull once in its yard may be replaced without its study, issue #484) and forbids building ship types whose unlocking tech is not yet in the player’s `techUnlocked` set and that the court has never flown.

- Given a player has unlocked `privateering_companies`  
  When the System computes naval interception and trade-raid chances for that player’s fleets on Patrol or Blockade missions as described in the naval combat specs  
  Then the System applies the privateering bonuses defined in the naval rules only when this tech is present in the player’s `techUnlocked` set and does not apply those bonuses when the tech is locked.
