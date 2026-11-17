# Military Units (Land)

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Overview

Land military forces consist of **regiments** grouped into **armies**, and **generals**. Every regiment belongs to exactly one army; armies are first-class containers ([military-armies](military-armies)). Regiments are organized into 8 categories across 4 eras. Each regiment has tactical stats (FPN, FPM, RNG, DEF, MVR) used for auto-resolve and Quick Battle. Tech unlocks determine which types a Great Power can build; older types are replaced within their category.

**Regiment buildability:** A regiment type is **buildable** iff the player has researched the **tech that unlocks that regiment** (per [tech-tree-military](tech-tree-military)). There is **no era gate**: if the unlocking tech is in the player's techUnlocked set, that regiment can be built regardless of era. Build validation (order engine) and recruitment UI must consult the tech catalog.

**Debug spawn exception (`/spawn_regiment`):** Debug-console regiment spawn is a debug-only path and does **not** consult normal affordability or tech unlock checks. It spawns only for the active human player at their capital, appends each spawned regiment to Home Army through `appendMilitaryRegimentToArmy`, and mints canonical regiment unit ids in global sequence form `unit_<n>` (never `debug_*`).

**Debug regiment hard-fail matrix:** Debug spawn hard-fails with no mutation and deterministic error when any of these checks fails: unknown `humanPlayerId`; targeted player is not human; unknown regiment id (not in catalog); missing `capitalProvinceId`; invalid capital province id region segment; invalid requested count (`<1`).

**Great Power re-equipping:** in the same phase — after Movement, before all
combat phases — each Great Power's land regiments become the newest
same-category type its `techUnlocked` set can build. The regiment keeps its
instance id, army and province, and the researched tech is the whole price: no
treasury, materials or worker is taken, matching the Minor Nation parity rule
below ([DR-20261110-17](dr-20261110-17)).

**Minor military parity:** `maxGreatPowerMilitaryLevel` is derived from the set of **land regiment** types any Great Power can build (e.g. the highest era among those types). In the turn-resolution **Minor Regiment Upgrade** phase (after Movement; before all combat phases), each **Old World Minor Nation** `effectiveMilitaryLevel` is set to this maximum and minor land regiments are upgraded in place; **Tribes** do not receive parity and remain `effectiveMilitaryLevel = 1` (see [factions](factions)).

---

## Tactical Stats

| Stat | Meaning |
|------|---------|
| **FPN (Firepower)** | Ranged attack strength. |
| **FPM (Melee)** | Melee attack when adjacent. |
| **RNG (Range)** | Max tiles to fire. Emplaced artillery +1. |
| **DEF (Defence)** | Durability; effect ∝ DEF/9. |
| **MVR (Movement)** | Tactical movement per turn. |

Stats are configurable per [ruleset-config](ruleset-config). Experience (chevrons, 0-4) multiplies FPN and FPM: 1.0, 1.1, 1.2, 1.3, 1.4.

**Regiment condition (DR-20261110-19):** experience is carried per regiment instance, not per type. A fresh regiment starts at 0 chevrons; each surviving regiment on the winning side of a battle gains one (cap 4) and never loses one. A regiment's health pool is `60 + 10 × DEF` — 80 for a gun crew, 110 for pikes, 120 for guards — and its firepower is scaled by remaining health. A wound never destroys a regiment by itself; destruction comes from the casualty list. Wounded regiments recover a quarter of their pool at the start of each turn, or 40%/55% in a province with a Field/General hospital (DR-20261111-12); an army carrying its own **field hospital train** recovers 40% wherever it stands, the better of the train and the province's ward (DR-20261112-07). The battle plate, the despatch and the army dossier all show the same chevrons and health.

---

## Regiment Table (Imperialism II)

Every type in this table also has its own battle miniature on the Quick Battle plate, painted in one period style and stood on one scale — see [quick-battle](quick-battle) § Regiment miniatures and the named line.

| Regiment | FPN | FPM | RNG | DEF | MVR | Category | Era |
|----------|-----|-----|-----|-----|-----|----------|-----|
| Peasant Levies | 0 | 3 | 1 | 3 | 3 | Light Infantry | 1 |
| Pikemen | 0 | 5 | 1 | 5 | 3 | Regular Infantry | 1 |
| Arquebusiers | 5 | 1 | 3 | 3 | 2 | Heavy Infantry | 1 |
| Bowmen | 3 | 1 | 4 | 2 | 3 | Bowmen | 1 |
| Squires | 0 | 4 | 1 | 4 | 6 | Light Cavalry | 1 |
| Knights | 0 | 6 | 1 | 6 | 4 | Spear Cavalry | 1 |
| Culverin | 8 | 1 | 5 | 2 | 2 | Heavy Artillery | 1 |
| Calivermen | 3 | 2 | 5 | 5 | 4 | Light Infantry | 2 |
| Halberdiers | 0 | 7 | 1 | 6 | 4 | Regular Infantry | 2 |
| Musketeers | 7 | 2 | 4 | 4 | 3 | Heavy Infantry | 2 |
| Cossacks | 0 | 5 | 1 | 5 | 8 | Light Cavalry | 2 |
| Lancers | 0 | 8 | 1 | 5 | 6 | Spear Cavalry | 2 |
| Harquebusiers | 2 | 6 | 3 | 5 | 6 | Heavy Cavalry | 2 |
| Horse Artillery | 5 | 2 | 7 | 2 | 3 | Light Artillery | 2 |
| Royal Artillery | 9 | 2 | 8 | 2 | 2 | Heavy Artillery | 2 |
| Skirmishers | 4 | 3 | 5 | 6 | 6 | Light Infantry | 3 |
| Regulars | 7 | 7 | 5 | 5 | 4 | Regular Infantry | 3 |
| Grenadiers | 10 | 8 | 5 | 5 | 4 | Heavy Infantry | 3 |
| Hussars | 2 | 8 | 3 | 6 | 11 | Light Cavalry | 3 |
| Cuirassiers | 5 | 13 | 3 | 5 | 9 | Heavy Cavalry | 3 |
| Light Artillery | 8 | 3 | 9 | 3 | 4 | Light Artillery | 3 |
| Heavy Artillery | 13 | 2 | 10 | 2 | 3 | Heavy Artillery | 3 |
| Sharpshooters | 5 | 4 | 7 | 7 | 7 | Light Infantry | 4 |
| Rifle Infantry | 9 | 9 | 6 | 6 | 4 | Regular Infantry | 4 |
| Guards | 12 | 10 | 6 | 6 | 4 | Heavy Infantry | 4 |
| Scouts | 5 | 11 | 5 | 6 | 11 | Light Cavalry | 4 |
| Carbine Cavalry | 7 | 17 | 5 | 5 | 9 | Heavy Cavalry | 4 |
| Field Artillery | 10 | 3 | 11 | 4 | 5 | Light Artillery | 4 |
| Siege Guns | 17 | 2 | 12 | 3 | 3 | Heavy Artillery | 4 |

Bowmen, Knights, Lancers: no upgrade path; obsolete in later eras.

**UI display labels:** Player-facing regiment names mirror the first column of this table via `regimentTypeDisplayName` in `game data package/lib/src/regiment_type_display_name.dart`. When adding or renaming a regiment type, update `regimentCatalog`, `RegimentEconomyCatalog`, and that display map together (tests enforce catalog coverage).

---

## Training Costs

Each regiment type has training costs defined in program-level config (`game data package/lib/src/regiment_economy.dart`). Costs include commodities consumed from stockpile and food upkeep per turn.

### Paying the muster

- **One peasant per regiment:** each landed regiment takes **one peasant** from the worker pool at muster (the headcount reservation of [workers-and-population](workers-and-population) § Peasant reservation), in addition to its treasury and materials. No free peasant → `Insufficient workers` and nothing is spent.
- **Returned heads:** a dismissed or disbanded regiment sends that peasant back to the fields. No material, treasury, or tech refund either way ([military-armies](military-armies) § Dismissing regiments, [DR-20261109-01](dr-20261109-01)).

**The drill yard names the regiment ([DR-20261118-01](dr-20261118-01)).** The army dossier's **Muster regiments** drawer prints, under each type's price, the line the roster prints for a regiment already at the colours, plus the strength its FPN + FPM make: `Heavy infantry · FPN 12 · FPM 10 · RNG 6 · DEF 6 · MVR 4 · 22 strength · 3 food` for Guards, `Light infantry · FPN 0 · FPM 3 · RNG 1 · DEF 3 · MVR 3 · 3 strength · 1 food` for Peasant Levies. The stat line is `RegimentCatalog.detail_line`, the strength is `RegimentCatalog.strength` and the ration is `RegimentCatalog.food_upkeep` — the ladder [military-generals](military-generals) § Regiment Economy publishes: a levy eats **one** food a turn, a formed line regiment two, and horse, guns and late-era elites three, so the row can name no figure the roster, the muster roll or the battle would not read. **A type the crown cannot raise yet keeps its line** under the study or the stores that hold it back, because the research that opens it is planned against those numbers. One 10-point dim line under the price, on the atlas and the phone alike, and nothing else moves: no price, input, peasant, study gate, muster order, stat, upkeep, battle outcome or save key.

### Cavalry Input Requirements

Cavalry regiments require **horses** as input in addition to other commodities:

| Regiment | Fabric | Cast Iron | Lumber | Horses | Food Upkeep |
|----------|--------|-----------|--------|--------|-------------|
| Squires | 1 | 1 | - | 2 | 3 |
| Knights | 1 | 2 | - | 2 | 3 |
| Cossacks | 1 | 2 | - | 2 | 3 |
| Lancers | 1 | 2 | - | - | 3 |
| Harquebusiers | 1 | 2 | - | - | 3 |
| Hussars | 1 | 2 | - | - | 3 |
| Cuirassiers | 1 | 2 | - | - | 3 |
| Scouts | 1 | 2 | - | - | 3 |
| Carbine Cavalry | 1 | 2 | - | - | 3 |

Note: Horses are a raw material commodity (see [commodity-catalog](commodity-catalog)) that must be extracted from provinces with suitable terrain (plains) or acquired through trade.

---

## Acceptance Criteria

- Given the regiment table in this document and the global unit catalog in the implementation  
  When the System loads or validates regiment definitions at startup  
  Then the System ensures that each regiment id or type has exactly one entry with FPN, FPM, RNG, DEF, MVR, category, and era matching this table, and rejects any configuration that omits a listed regiment or defines duplicate regiment entries.

- Given a player’s `techUnlocked` set on the Player object and the military tech table in [tech-tree-military](tech-tree-military) that maps tech ids to regiment unlocks  
  When the System evaluates which regiment types the player may build during the build phase  
  Then a regiment type is considered buildable if and only if its unlocking tech id is present in `techUnlocked` (or requires no tech), regardless of era, and regiment types whose unlocking tech is not in `techUnlocked` are not buildable.

- Given a combat resolution or Quick Battle needs to compute land combat strength for a side using this regiment table and medal levels per unit  
  When the System aggregates strength per side as described in [combat](combat) and [quick-battle](quick-battle)  
  Then the System uses each regiment’s FPN and FPM values from this table, multiplies them by the appropriate medal multiplier, and never assumes or infers stats that contradict the values specified here.

- Given debug console is enabled and active human state is valid for capital placement  
  When `/spawn_regiment peasant_levies 3` is applied  
  Then exactly three new units with `type=peasant_levies`, `tileKey=null`, `medals=0`, `status=idle`, and `currentWork=null` are persisted in the capital region `RegionData.units` list and appended to Home Army, without tech or affordability checks.

- Given each hard-fail branch in the debug regiment matrix  
  When `/spawn_regiment` is submitted in that branch  
  Then no world mutation occurs (no new units, no army changes) and a deterministic error message is returned.
