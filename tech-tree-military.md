# Tech Tree — Military (Infantry, Cavalry, Artillery)

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Catalog and implementation

The **military tech table in this doc is the GDD source of truth** for tech id, name, era, prerequisites, and regiment/effect mapping. **Implementation:** The program-level tech catalog in `game data package` (`buildTechCatalog()`) **must include every military-row id from this doc** with matching prerequisites and categories—**no program-only subset** of the GDD table. Build and research order validation use that catalog per orders _(CT program spec; out of wiki scope)_ and the order engine. Catalog parity is enforced in code and tests; JSON ruleset overlays for tech definitions are out of scope unless ruleset-config _(CT program spec; out of wiki scope)_ explicitly adds them.

---

## Infantry

| id | name | era | prerequisites | regiment / effect |
|----|------|-----|---------------|-------------------|
| organised_regiments | Organised Regiments | 1 | land_enclosure | **Unlocks:** **Lancers** regiment; **Knights** upgrade path. **Improves:** general cap floor to at least **2** per [military-generals](military-generals). **Unlocks:** prerequisite paths for `improved_iron_weapons`, `improved_infantry_tactics`, and `weapon_craftsmanship`. |
| improved_iron_weapons | Improved Iron Weapons | 1 | organised_regiments, iron_mining | **Unlocks:** **Halberdiers** regiment; **Pikemen** upgrade path. **Unlocks:** prerequisite for `bayonet` (with `crucible_process`). |
| improved_infantry_tactics | Improved Infantry Tactics | 2 | organised_regiments, printing_press | **Unlocks:** **Calivermen** regiment; **Peasant Levies** upgrade path. **Improves:** general cap floor to at least **3** (same slot as `national_bureaucracy`; see [military-generals](military-generals)). **Unlocks:** prerequisite for `early_rifles` (with `crucible_process`). |
| crucible_process | Crucible Process | 2 | square_set_timbering, steam_in_mining | **Prerequisite-only:** gates **steel** chain for `bayonet`, `early_rifles`, `long_range_rifles`, `improved_cavalry_weapons`, `heavy_artillery`, `later_steam_engine`, `industrial_machinery`, and `industrial_funding_of_research`; **no regiment** unlocked by this tech alone. |
| bayonet | Bayonet | 2 | improved_iron_weapons, crucible_process | **Unlocks:** **Regulars** regiment; **Halberdiers** upgrade path. **Unlocks:** prerequisite for `needle_guns` (with `industrial_funding_of_research` and `early_rifles`). |
| weapon_craftsmanship | Weapon Craftsmanship | 2 | organised_regiments, copper_and_tin_mining | **Unlocks:** **Musketeers** regiment; **Arquebusiers** upgrade path. **Unlocks:** prerequisite for `explosives` (with `industrial_machinery`). |
| industrial_machinery | Industrial Machinery | 3 | trained_journeymen, steam_in_mining, university | Improves: multiplicative **×0.75** on per-land-battle attack treasury cost (stacks with `modern_military_funding`). Application: combat-resolution _(CT program spec; out of wiki scope)_ / `military_attack_economy.dart`. Unlocks: prerequisite for `explosives`, `improved_cavalry_weapons`, and `industrial_funding_of_research`. |
| explosives | Explosives | 3 | weapon_craftsmanship, industrial_machinery | Unlocks: **Grenadiers** regiment. Improves: **Musketeers** upgrade path. Prerequisite for: `elite_military_training`. |
| early_rifles | Early Rifles | 3 | improved_infantry_tactics, crucible_process | Unlocks: **Skirmishers** regiment. Improves: **Calivermen** upgrade path. Prerequisite for: `long_range_rifles`, `scouting`, `needle_guns`. |
| long_range_rifles | Long Range Rifles | 3 | early_rifles, crucible_process | Unlocks: **Sharpshooters** regiment. Improves: **Skirmishers** upgrade path. |
| needle_guns | Needle Guns | 4 | industrial_funding_of_research, bayonet, early_rifles | Unlocks: **Rifle Infantry** regiment. Improves: **Regulars** upgrade path. Prerequisite for: `elite_military_training`. |
| elite_military_training | Elite Military Training | 4 | modern_military_funding, needle_guns, explosives | Unlocks: **Guards** regiment. Improves: **Grenadiers** upgrade path. |

---

## Cavalry

| id | name | era | prerequisites | regiment / effect |
|----|------|-----|---------------|-------------------|
| recruit_steppe_horsemen | Recruit Steppe Horsemen | 1 | crop_rotation | Unlocks: **Cossacks** regiment. Improves: **Squires** upgrade path. Prerequisite for: `hussars`. |
| improved_cavalry_tactics | Improved Cavalry Tactics | 2 | printing_press, animal_husbandry | Unlocks: **Harquebusiers** regiment. Prerequisite for: `hussars` and `improved_cavalry_weapons`. |
| hussars | Hussars | 2 | improved_cavalry_tactics, recruit_steppe_horsemen | Unlocks: **Hussars** regiment. Improves: **Cossacks** upgrade path. Prerequisite for: `scouting`. |
| improved_cavalry_weapons | Improved Cavalry Weapons | 3 | industrial_machinery, crucible_process, improved_cavalry_tactics | Unlocks: **Cuirassiers** regiment. Improves: **Harquebusiers** upgrade path. Prerequisite for: `repeating_cavalry_carbine`. |
| scouting | Scouting | 3 | hussars, early_rifles | Unlocks: **Scouts** regiment. Improves: **Hussars** upgrade path. |
| repeating_cavalry_carbine | Repeating Cavalry Carbine | 4 | industrial_funding_of_research, improved_cavalry_weapons | Unlocks: **Carbine Cavalry** regiment. Improves: **Cuirassiers** upgrade path. |

---

## Artillery and Forts

| id | name | era | prerequisites | regiment / effect |
|----|------|-----|---------------|-------------------|
| horse_artillery | Horse Artillery | 1 | animal_husbandry, copper_and_tin_mining | Unlocks: **Horse Artillery** regiment (field artillery). Prerequisite for: `light_artillery_tactics`. |
| siege_engineering | Siege Engineering | 2 | printing_press, copper_and_tin_mining | Unlocks: **Royal Artillery** regiment. Improves: **Culverin** upgrade path. Prerequisite for: `modern_forts`, `heavy_emplaced_artillery`. |
| light_artillery_tactics | Light Artillery Tactics | 3 | crucible_process, university | Unlocks: **Light Artillery** regiment. Improves: **Horse Artillery** upgrade path. Prerequisite for: `field_artillery_tactics`. |
| modern_forts | Modern Forts | 3 | siege_engineering, university | Enables: Builder **fort level 3** (Modern fort: 3 emplaced guns and strongest wall profile per [siege-mechanics](siege-mechanics)). Unlocks: prerequisite for `heavy_artillery`, `bastion_forts` and `modern_military_funding`. |
| bastion_forts | Bastion Forts | 4 | modern_forts, crucible_process | Enables: Builder **fort level 4** (Bastion fort: 4 emplaced guns, 160 wall HP, 40% damage reduction per [siege-mechanics](siege-mechanics)). One-shot lift of a Great Power's own capital to **Bastion (4)**. Prerequisite for: `star_forts`. |
| star_forts | Star Forts | 4 | bastion_forts, explosives | Enables: Builder **fort level 5** (Star fort: 5 emplaced guns, 200 wall HP, 50% damage reduction per [siege-mechanics](siege-mechanics)). One-shot lift of a Great Power's own capital to **Star (5)** — the top of the fort line. |
| heavy_artillery | Heavy Artillery | 3 | modern_forts, crucible_process | Unlocks: **Heavy Artillery** regiment. Improves: **Royal Artillery** upgrade path. Prerequisite for: `high_grade_steel`, `emplaced_siege_guns`. |
| heavy_emplaced_artillery | Heavy Emplaced Artillery | 3 | road_construction, national_bureaucracy, siege_engineering | Improves: defender **emplaced fort batteries** to **Heavy** quality (Royal → Heavy → Siege line per [siege-mechanics](siege-mechanics)). Prerequisite for: `emplaced_siege_guns`. |
| field_artillery_tactics | Field Artillery Tactics | 4 | light_artillery_tactics, modern_military_funding | Unlocks: **Field Artillery** regiment. Improves: **Light Artillery** upgrade path. |
| high_grade_steel | High Grade Steel | 4 | heavy_artillery, industrial_funding_of_research, modern_military_funding | Unlocks: **Siege Guns** regiment (field). Improves: **Heavy Artillery** upgrade path. |
| emplaced_siege_guns | Emplaced Siege Guns | 4 | heavy_artillery, heavy_emplaced_artillery | Improves: defender **emplaced fort batteries** to **Siege Gun** quality (final emplaced tier per [siege-mechanics](siege-mechanics)). |
| modern_military_funding | Modern Military Funding | 3 | banking, large_precious_stone_mines, modern_forts | Improves: multiplicative **×0.85** on per-land-battle attack treasury cost (stacks multiplicatively with `industrial_machinery`). Application: `military_attack_economy.dart`. Unlocks: prerequisite for `field_artillery_tactics`, `high_grade_steel`, and `elite_military_training`. |
| industrial_funding_of_research | Industrial Funding of Research | 3 | industrial_machinery, crucible_process | Improves: **+20%** effective research points per turn for tech rows whose category is **military** or **naval** (floor). Application: research-resolution _(CT program spec; out of wiki scope)_ / `economy_tech_effects.dart`. Unlocks: prerequisite for `needle_guns`, `repeating_cavalry_carbine`, `high_grade_steel`, and `advanced_iron_working`. |

---

## Notes

- Bowmen, Knights, Lancers have no upgrade path (obsolete in later eras). Starting regiments (e.g. Peasant Levies, Pikemen, Arquebusiers, Culverin, Squires) are buildable from game start or earliest techs.
- **Re-equipping (Current product).** A Great Power's existing regiments become
  the newest same-category type its `techUnlocked` set can build, in the phase
  after Movement and before all combat phases — instance id, army and province
  kept, the researched tech the whole price (no treasury, materials or worker).
  The rung is the same era ladder the Minor parity pass uses, so a court never
  downgrades; Harquebusiers (heavy cavalry) and Horse Artillery (light
  artillery) open their ladders ([DR-20261110-17](dr-20261110-17)).
- Military level for minor parity = highest era among regiment types any GP can build (per [factions](factions)).

---

## Economy modifiers (attack treasury and military/naval research)

- **Per-land-battle attack treasury:** Base cost **100** per Great Power attacker per battle context (`kLandBattleAttackTreasuryCostBase`); `industrial_machinery` applies **×0.75**, `modern_military_funding` applies **×0.85**, multiplied together when both unlocked. Deducted at combat resolution before battle outcome (see `military_attack_economy.dart`).
- **Industrial funding of research:** **+20%** RP (floor) for allocations toward tech definitions whose `category` is `military` or `naval` when this tech is unlocked.

**Current product.** The price is charged once per attacker-versus-defender
exchange, off the attacking court's own treasury, floored at zero: a crown never
fights on credit, an unfunded attack still resolves, and an unopposed occupation
costs nothing. The factors multiply and floor — **100 / 75 / 85 / 63** ducats.
The battle context reads every Great Power's researched set, and a land battle
the human attacks prints the ducats spent ([DR-20261110-17](dr-20261110-17)).
**The dossier prices the fight before the order**
([DR-20261124-11](dr-20261124-11)): the crown's own standards print, under the
ration band, `Battles · each land battle costs 100 ducats` or
`… 75 ducats — Industrial Machinery cuts the 100` / `… 63 ducats — Industrial
Machinery and Modern Military Funding cut the 100`, off this charge's own
figures, with the base, both factors, the floor and the walk-in that pays
nothing in the tip. Another court's standard prices none of it: her studies are
not the crown's to read.

---

## Acceptance criteria

- **Regiment buildability:** A regiment type is buildable iff its unlocking tech (per this doc) is in the player's `techUnlocked` set.
- **Military level:** Military level (1–4) = highest era among regiment types any Great Power can build; minors receive this as `effectiveMilitaryLevel` per [factions](factions); tribes are capped at 1 (no parity).
- **Table as source of truth:** The tech table in this doc is the source of truth for tech id, name, era, prerequisites, and regiment/effect mapping.
- **Fort prerequisites:** fort level 2 requires Mine Engineering, level 3 Modern Forts ([tech-tree-gathering](tech-tree-gathering)), level 4 **Bastion Forts**, level 5 **Star Forts** (this doc, issue #1314). Build validation and resolution: [siege-mechanics](siege-mechanics). Each fort-line study also gives a Great Power's own capital a one-shot free step to that level (Minors excluded) per [siege-mechanics](siege-mechanics) § Fort Levels — Starting walls; since #1314 the OW capital already opens at Stone, so the line runs Modern → Bastion → Star.
