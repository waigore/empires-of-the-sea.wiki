# Combat

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview

Auto-resolved combat triggers when **armies** move into enemy-controlled provinces ([military-armies](military-armies)); the strongest regiments up to the side's **deployment limit** attack together, and the rest stand in **reserve** (§ The line and the reserve). Battles are deterministic, with initiative-ordered multi-attacker chains resolved per province.

## Rules

**Trigger:** An **army** move ending in an enemy-owned province constitutes an attack (all regiments in that army participate). Only Great Powers initiate; Minor Nations and Tribes defend only. Province ids used in conflict detection, battle context construction, and combat resolution follow [world-model-identity](world-model-identity): all province ids are the prefixed `regionId|localId` form, not bare local ids.

**Attacker / Defender:** Attacker = faction that moved in. Defender = province owner (tie-break: lowest faction id). One defender per province; multiple attackers possible.

**Battle Mode:** Field (fort level 0, terrain modifiers) or Siege (fort level ≥ 1; walls, emplaced artillery per [siege-mechanics](siege-mechanics)).

**Initiative:** `initiative = cavalryShare × W_cav + generalMedals × W_medal`, where `cavalryShare = cavalry regiments / total regiments`. If two attackers have equal initiative, tie-break with one deterministic RNG roll for the battle context (seeded by combat seed and battle context identity), not lexical faction id.

**Multi-Attacker Chain:** Sort attackers by initiative descending, using the deterministic battle-context RNG tie-break for exact initiative ties. Resolve sequentially: defender vs highest-initiative attacker; the winner holds the field and fights the next attacker (no heal — the wounds and the chevrons the exchange left it); repeat until no attacker remains ([DR-20261121-04](dr-20261121-04)). A holder whose last regiment falls leaves the province to the side that broke it at once, and the next attacker in the chain fights that side from the walls it just took, so two crowns that fall on one province in one turn meet each other rather than stand in a province another court has taken.

**Strength:** Per-regiment FPN + FPM (from [military-units](military-units)). Regiment chevrons (0–4) multiply by 1.0–1.4, a regiment's firepower is scaled by its remaining health (`hp / max`), and its decoration multiplies by 1.0–1.1 (a citation `×1.05`, a laurel `×1.10` — half a chevron and a whole one; [DR-20261113-04](dr-20261113-04)). Health pool = `60 + 10 × DEF`; DEF durability = `DEF / 9`, applied as `9 / (9 + DEF)` to the health damage a blow deals. Side strength = `Σ (FPN_eff + FPM_eff) × chevronMult × healthFraction × decorationMult`, adjusted by modifiers.

**Regiment condition (DR-20261110-19):** Every regiment instance carries `health` (0..max, max = `60 + 10 × DEF`) and `chevrons` (0–4, see § Strength). A regiment whose health reaches 0 is destroyed and leaves the roster. A wound pass never destroys a regiment on its own (wounds floor at one point); deaths come from the casualty list, so the ratio bands keep their published counts.

- **Wounds in Quick Battle:** an action that breaks `N` regiments spends `N × 60` health over the target's deployed survivors, softened by each survivor's DEF; assaults and sorties maul their own side the same way. The round log records every hit (`id`, type, damage, hp, max, chevrons).
- **Wounds in auto-resolve:** after casualties, every survivor loses `0.5 ×` its side's loss fraction of its pool, so the side that lost more carries more wounds into the next engagement of the chain.
- **Chevrons won:** each surviving regiment on the winning side gains exactly one chevron (cap 4) when the engagement ends; a wiped side and a stalemate gain nothing. Chevrons never decrease, are saved with the army, and multiply firepower by 1.0/1.1/1.2/1.3/1.4.
- **Battle honours (DR-20261112-02):** each surviving regiment on the winning side also adds the engagement's **province** to its colours, once per province — line and reserve alike, the same set the chevron reaches. A standoff, a mutual annihilation and an unopposed occupation add none, and a second win in a province already borne adds no second entry. Display only: no strength, casualty, chevron or upkeep rule reads it ([naming](naming) § Regiment records).
- **Citations and the despatch (DR-20261112-10):** every survivor's despatch also gains the engagement's **province** and whether its side won; a regiment that won the field and ended it under its full strength — the same survivors the mauled count reads — is **cited** there. One or two citations read `cited`, three or more `laurelled`, and the kept despatch holds the newest eight fields. **What it buys (DR-20261113-04):** the citation multiplies the regiment's rank by `1.05` and the laurel by `1.10` — half a chevron and a whole one — so a decorated colours holds the line, adds its step to the side's strength and is the last of its equals to be broken; casualty counts, the chevron, rest, upkeep and every AI decision read nothing else ([naming](naming) § Regiment records).
- **Rest:** at the start of each turn every regiment recovers `ceil(25% of max)` health, never past full. In a province with a hospital the share is `25% + 15% × level` (40% at L1, 55% at L2), and the province's owner takes 80% / 65% of the battle wear described above at L1 / L2 (DR-20261111-12).
- **The wards eat (DR-20261112-04):** a hospital's staff costs **2 food per level** each turn (2 at L1, 4 at L2), paid from the central stockpile in the Consumption phase **after** the army, the navy and the workers. A staff is fed whole — no half ration — the seat's hospital first, then the crown's other wards in the chart's order, and a ward the larder cannot cover goes **unstaffed** while the rest of the larder is offered to the next. An unstaffed ward keeps its **walls** (the battle-wear relief still applies) but loses its **nurses**: that province's rest share is the field's `25%` for the turn. The level is not lost; a completed build hires its staff at once. The province sheet prints `staff 2 food` or `unstaffed`, the army dossier prints the ward's state, and the turn summary names the wards that went unfed. **The crown reads its own wards in the realm ([DR-20261116-02](dr-20261116-02), [DR-20261120-12](dr-20261120-12)):** THE CROWN'S REALM's **Defence** view prints each province's ward level beside its town, strength, ground, fort and gun count (`Hospital 2`), and the rest share, the wear and the ration stay the province sheet's own `staff 2 food` / `unstaffed` reading. The separate **THE CROWN'S HOSPITALS** sheet, its **Hospitals ›** door and its count of what the whole staff eats are gone; the province dossier's ward order is the one press that raises one, on the same `build_hospital` work the civilian panel files, and `HospitalRules` with `CivilianWorkPlan.hospital_refusal` still price and gate it, so no press offers a ward the order would refuse.
- **The train (DR-20261112-07):** an army may carry its own **field hospital train** — tents and a surgeon's chest, level 1 only, one per army, never a province record. The crown's own army pitches it from its dossier on the crown's own land for **2 lumber + 1 fabric** (paid at once) once it holds **Organised Regiments**; a blocked order still shows, disabled, with the rule's reason. At turn start the army recovers `ceil(40% × max)` wherever it stands, and **the better of the train and the province's ward applies, never both** (a General hospital still gives 55%). The train gives **no battle-wear relief** — the triage stays the province's walls — and its staff eat **2 food** inside the army's own upkeep line, so a hungry larder starves the train with the men. It marches and boards with its army at no cost, is saved with it, stays with the parent standard through a split (moving to the men when a detach drops an emptied field army), and a combine keeps one train. Rival courts equip trains under the same rule ([DR-20261112-08](dr-20261112-08)): at war, a court pitches **one a turn** for its wornest **field** army (never the Home Army) standing where the ground heals worse than 40%, when that army is under 80% of paper strength and the court holds the tech and the price twice over — the second half being a working stock for its yards, not a rule change.

### The line and the reserve (DR-20261111-15)

A side does not field every regiment it has. The **line** is the strongest regiments up to the side's **deployment limit**; every other regiment is the **reserve**. The same rule governs auto-resolve and Quick Battle ([quick-battle](quick-battle) § Cohesion and effective strength).

- **The limit is per side, not per army.** `limit = 10` (12 with **Nationalism**) `+ the side's general medals` (0–4). The side's medals are its **primary army's** bound general, else the leader-multiplier fallback ([military-generals](military-generals) § Medals, § Assignment). Every army of the same faction in the province merges into one side and shares one line.
- **Who stands in the line.** A regiment's rank is `(FPN + FPM) × chevronMultiplier × healthFraction × decorationMultiplier` (the citation's `1.05` / `1.10`, [DR-20261113-04](dr-20261113-04)); the strongest `limit` regiments stand in the line, ties broken by ascending regiment id. A mauled or green regiment yields its place to a fresher or veteran one.
- **Reserves are safe.** A reserve adds no strength, takes no casualties, and takes no battle wear. Casualties are drawn **weakest-first from the line**, so the strongest regiments are the last to fall.
- **Reserves are survivors.** A winning side's chevron goes to every surviving regiment, line and reserve alike (the published "each surviving regiment" rule). A reserve that never fought still rises.
- **The player sees the line.** The battle plate prints `Line — <crown> N of M in the line` for each side that kept a reserve, and the land-battle despatch appends `— N regiments held in reserve`. The army dossier does not predict the line, because the limit depends on the general bound at combat; the plate and despatch report it once known.
- **The despatch names both sides' dead ([DR-20261119-07](dr-20261119-07)).** A land battle names what each side the record carries left on the field — the beaten side first, then the winner: `España takes Flanders — England loses 2 regiments; España loses 1 regiment`, `España holds the field at Flanders — England loses 2 regiments; España loses 1 regiment`. A side with no loss is unspoken, so a despatch never prints a zero, and the sea's despatch reads the same way.

**Modifiers:** Terrain (the province's dominant type — the sheet names it as the main ground beside the runner-up per [resource-terrain-region-rules](resource-terrain-region-rules) § Player-facing terrain display names, and the defence reading names that same ground and its shelter per [DR-20261120-11](dr-20261120-11) without changing any number here), fort (level 0–5; damage reduction + emplaced guns per [siege-mechanics](siege-mechanics)), difficulty (scales the rival side's strength when it meets the human crown — 85/100/115/130 % per [ruleset-config](ruleset-config) § Difficulty), general (+1 deployment per medal + initiative contribution), leader (per [leader-bonuses](leader-bonuses) — Napoleon both sides, Gustavus attack-only, Frederick defence-only; including fallback medal derivation when no uncommitted general is available), feeding coverage (see table below).

**Resolution:** Compare total attacker vs defender strength after modifiers. Deterministic output: winner + casualties per side.

**Outcomes:** Attacker victory (defender eliminated → province flips), defender victory (attacker eliminated, no change), stalemate (both survive, no flip), mutual annihilation (both wiped; defender recovers 20% rounded up of initial regiments if further attackers remain, otherwise ungarrisoned).

**Garrison recovery type (mutual annihilation, chain continues):** Each recovered regiment uses the **same** regiment type: the defender faction’s **most advanced infantry** for its **effective military era** `E` (Great Power `E = 4`; Minor Nation / Tribe per [factions](factions)). **Infantry-eligible** catalog entries are those that are **not** cavalry and **not** artillery ([military-units](military-units) roster / `RegimentCategory`). **Advancement** is `FPN + FPM` on the catalog row for era `E` (matches auto-resolve strength basis). **Tie-break:** among types tied on `FPN + FPM`, choose the **lexicographically smallest** regiment `id` (ASCII). **Fallback:** if no infantry-eligible row exists for `E`, use `peasant_levies`. **Implementation:** `garrisonRecoveryRegimentTypeForEra` in `combat_config.dart`; applied in `resolveBattleContext` when spawning `recover_*` units.

**Province Flip:** After **defender armies are eliminated** (no defending regiments remain in the province for the defender faction). Army casualties and army removal are applied **before** ownership flips; see [military-armies](military-armies). Flip is immediate when the defender has no regiments left, before later same-province battles in the chain. Connectivity/extraction recompute next turn.

**Unopposed capture:** When a Great Power **army** ends movement in a province owned by a faction **at war** with that GP, and the province contains **no** combat-capable units belonging to the province owner and **no** combat-capable units of any third faction, the province transfers to the capturing GP **immediately** at the start of the combat phase (before standard battle detection) — **but only on open ground**. At fort level ≥ 1 the province is **never** an unopposed flip, even with zero defending regiments: the march resolves as a **storm** against the wall and its emplaced battery per [siege-mechanics](siege-mechanics) § Storming an empty walled province — the host must cross the storm threshold (wall HP + battery strength) or the province holds. If multiple eligible GPs moved armies into the same province this turn, the capturer is the **lexicographically smallest** eligible GP id. Implementation: `applyUnopposedProvinceCaptures` in `CT package `logic``. **At fort level ≥ 1 the chain decides instead:** each attacker storms in the chain's order and the first host that crosses the wall takes the province ([siege-mechanics](siege-mechanics) § Storming an empty walled province; [DR-20261123-10](dr-20261123-10)) — the smallest-id rule is the open-ground flip's alone.

## Acceptance Criteria

- Given a province owned by a defending faction with fort level between 0 and 5 inclusive and at least one defending regiment (via a defending army)  
  When a Great Power moves an **attacking army** into that province and the move ends in that province  
  Then the system starts a combat resolution for that province, designates the moving faction as the attacker, designates the province owner (or, on ownership ties, the lowest faction id) as the defender, and selects `Field` battle mode when fort level = 0 or `Siege` battle mode when fort level ≥ 1.

- Given a province owned by faction O at war with Great Power GP, and the province contains no combat-capable units of O and no combat-capable units of any third faction  
  When GP’s army ends movement in that province this turn  
  Then the system transfers province ownership from O to GP at the start of the combat phase without creating a battle context for that province.

- Given one defender and two or more attacking factions each with at least one regiment in the same province  
  When the system resolves combat for that province  
  Then the system computes initiative for each attacker as `initiative = cavalryShare × W_cav + generalMedals × W_medal`, and for exact initiative ties it uses one deterministic RNG tie-break for that battle context to order tied attackers for the multi-attacker chain.

- Given a defender and an ordered list of attackers as defined above, each with at least one regiment remaining  
  When the system executes the multi-attacker chain for that province  
  Then the system first resolves a battle between the defender and the highest-initiative attacker, and for each subsequent attacker it resolves a new battle between the previous battle’s winner (without healing or regenerating regiments) and the next attacker in the ordered list, until no attacker remains. A holder whose last regiment falls leaves the province to the side that broke it at once, and that side meets the next attacker from the walls it just took ([DR-20261121-04](dr-20261121-04)).

- Given a multi-attacker chain whose current holder is left with no regiments by a blunted stalemate and another attacker still stands in the province  
  When the system continues the chain  
  Then the system fights no further engagement in that province this turn: the province keeps the owner it had, with no garrison ([DR-20261121-04](dr-20261121-04)).

- Given a side in combat has no assignable general after **pre-Combat army–general binding** for that engagement  
  When the system derives `generalMedals` for initiative and combat modifiers  
  Then the system derives fallback medals from that side’s leader combat multiplier using this mapping: multiplier `>= 1.25` => 4 medals, `>= 1.20` => 3 medals, `>= 1.15` => 2 medals, `>= 1.10` => 1 medal, else 0 medals.

- Given an engagement winner is carried forward as the defender in the next step of a multi-attacker chain  
  When the system initializes the next engagement in that same BattleContext  
  Then the system reuses the carried winner’s assigned or fallback `generalMedals` as the defender medals for that next engagement.

- Given an engagement has a winning side with an assigned general record and current medals in range 0..4  
  When the system finalizes that engagement result  
  Then the system increments that winning general’s medals by exactly 1 and caps the stored value at 4, and persists the updated medals into game state for subsequent engagements and turns.

- Given a defender and one or more attackers with regiment-level stats (FPN, FPM, chevrons, health, DEF) and combat modifiers (terrain, fort, difficulty, leaders, feeding coverage) defined in the active ruleset  
  When the system computes side strength for auto-resolve combat in that province  
  Then the system aggregates each side’s strength as the sum over that side’s deployed regiments of `(FPN + FPM) × chevronMultiplier × (hp / max) × decorationMultiplier` (the citation’s `1.05` / `1.10`, `1.0` for a colours with none), applies the configured combat modifiers to the aggregated totals, and uses these modified totals to decide the winner and casualty distribution.

- Given a regiment instance with health `hp` in `1..max` and a blow that deals `D` health damage to it  
  When the wound is applied  
  Then the system reduces `hp` by `D × 9 / (9 + DEF)` rounded up, floors the result at 1, and never removes the regiment from its army; only a casualty-list result destroys a regiment.

- Given a Quick Battle action breaks `N` regiments of the target side  
  When the action resolves  
  Then the system spends `N × 60` health across the target’s deployed survivors (each share softened by that survivor’s DEF), records a hit for each survivor whose health fell (`id`, type, damage, hp, max, chevrons), and the round log’s `mauled` count equals the number of hits.

- Given a resolved auto-resolve exchange in which a side lost `L` of `D` deployed regiments  
  When casualties have been applied  
  Then every surviving regiment of that side loses `0.5 × (L / D)` of its health pool, floored at 1.

- Given an engagement ends with a winning side that still has at least one regiment  
  When the system finalises the engagement  
  Then each surviving regiment of the winning side gains exactly one chevron, capped at 4, and the report names how many regiments rose.

- Given a regiment has 3 chevrons and wins another engagement  
  When the award is applied  
  Then it holds 4 chevrons, its firepower multiplier is 1.4, and a further win leaves it at 4.

- Given a regiment is mauled to `hp < max` at the start of a turn  
  When the turn begins  
  Then it recovers `ceil(0.25 × max)` health, never exceeding `max`, and a full-strength regiment is unchanged.

- Given a mauled regiment begins a turn in a province with a Field or General hospital  
  When the turn begins  
  Then it recovers `ceil(0.40 × max)` or `ceil(0.55 × max)` respectively, never exceeding `max`.

- Given a battle is fought in a province with a Field or General hospital  
  When the province owner's survivors take battle wear  
  Then that wear is multiplied by `0.80` or `0.65` respectively, while casualty counts and the battle outcome are unchanged.

- Given a crown owns a Field hospital (L1) in one province and a General hospital (L2) in another  
  When the Consumption phase resolves  
  Then it deducts 2 and 4 food from the central stockpile after the army, navy and worker rations, and both wards are staffed for the turn.

- Given a crown's larder cannot cover every ward in full  
  When the Consumption phase resolves  
  Then no half ration is spent, the seat's hospital is served first and the remaining larder is offered to the next ward, each unfed ward is marked unstaffed for the turn, and its province's next turn-start rest is the field's `25%` while its battle-wear relief still applies.

- Given a province's ward went unfed and the campaign is saved and loaded  
  When the next turn begins  
  Then the ward is still unstaffed and rests at `25%`, and a save written before this rule reads every ward as staffed.

- Given the crown opens the realm's **Defence** view  
  When the sheet reads the crown's provinces  
  Then each row prints its ward beside the fort and the ground, and the province dossier's ward order is the only press that raises one — the separate hospitals sheet and its door are gone ([DR-20261120-12](dr-20261120-12)); the order is the same `build_hospital` work the civilian panel files, and a press the order would refuse stays greyed with the order's own words.

- Given a crown's army stands on its own land, holds Organised Regiments and the stockpile holds 2 lumber and 1 fabric  
  When the crown pitches a field hospital train from the army dossier  
  Then the materials are deducted at once, the army carries the train, and its next turn-start rest is `ceil(0.40 × max)` wherever it stands.

- Given an army carrying a train begins a turn in a province with a General hospital  
  When the turn begins  
  Then it recovers `ceil(0.55 × max)` — the better of the two, never both.

- Given an army carrying a train fights a battle in a province with no hospital  
  When the province owner's survivors take battle wear  
  Then the wear is unchanged: a train gives no triage relief.

- Given an army carrying a train is split, combined or saved  
  When the order resolves  
  Then the train stays with the parent standard (moving to the men when a detach drops an emptied field army), a combine keeps one train, and a load restores it.

- Given a rival court is at war, holds Organised Regiments and 4 lumber + 2 fabric, and a field army of its own  
  When the turn's land pass resolves and that army stands worn on the court's own land where no ward heals 40%  
  Then exactly one train is pitched, its own stockpile pays 2 lumber + 1 fabric, and the army's next turn-start rest is `ceil(0.40 × max)`.

- Given a rival court at peace, or a fresh field army, or a province with a General hospital  
  When the land pass resolves  
  Then no train is pitched and no material is spent.

- Given a side of 14 regiments with no general medals and no Nationalism  
  When the system resolves an engagement  
  Then exactly the 10 strongest regiments (rank `(FPN + FPM) × chevrons × health × decoration`, ties by ascending id) stand in the line, the other 4 are the reserve, and the reserve adds no strength, takes no casualties and takes no battle wear.

- Given a side of 14 regiments whose general has 2 medals and whose court has Nationalism  
  When the system resolves an engagement  
  Then the deployment limit is 14 and every regiment stands in the line.

- Given a winning side kept a reserve  
  When the engagement ends  
  Then every surviving regiment, line and reserve alike, gains exactly one chevron (cap 4).

- Given a resolved engagement in which a side won at province `P`  
  When the aftermath attaches  
  Then every surviving regiment on that side bears `P` once on its colours (line and reserve alike), a second win at `P` adds no second entry, and the army dossier prints the two newest colours by name with `+N more` for the rest.

- Given a resolved engagement in which a side kept a reserve  
  When the battle record is read  
  Then it carries that side's deployed count, reserve count and limit, the battle plate prints `Line — <crown> N of M in the line`, and the land-battle despatch appends `— N regiments held in reserve`.

- Given an army carries mauled regiments and chevrons into a save round-trip  
  When the campaign is restored  
  Then every regiment instance keeps its stored health and chevrons.

- Given a combat where the aggregated attacker strength after modifiers is strictly greater than the aggregated defender strength  
  When the system completes combat resolution for that province  
  Then the system declares an attacker victory, eliminates all defending regiments, flips province ownership to the attacker faction that was last in the chain, and marks the province as owned by that attacker for subsequent turns while leaving connectivity and extraction recomputation to the next turn-processing step.

- Given a combat where the aggregated defender strength after modifiers is greater than or equal to the aggregated attacker strength and the defender still has at least one regiment remaining at the end of resolution  
  When the system completes combat resolution for that province  
  Then the system declares a defender victory, eliminates all attacking regiments in that province, keeps province ownership with the defending faction, and does not trigger a province flip.

- Given a combat where both the attacker side and the defender side lose all regiments in the final exchange, and there is at least one additional attacker faction remaining in the multi-attacker chain for that province  
  When the system completes the current attacker–defender exchange  
  Then the system records a mutual annihilation outcome for that exchange, restores a new defending garrison equal to 20% of the defender’s initial regiment count in that battle rounded up (minimum 1 regiment, at most that initial count), sets **every** recovered regiment’s type to the most advanced infantry type for the defending faction’s effective military era `E` per § Garrison recovery type, and continues the multi-attacker chain using this restored defending garrison against the next attacker faction.

- Given mutual annihilation with remaining attackers and a defending faction whose effective military era is `E`, and the active ruleset’s regiment catalog contains at least one infantry-eligible row for era `E`  
  When the system applies garrison recovery  
  Then every recovered regiment’s type equals the catalog infantry-eligible row for era `E` with maximum `FPN + FPM`, using the lexicographically smallest `id` among rows tied on that sum.

- Given mutual annihilation with remaining attackers and a defending faction whose effective military era is `E`, and the catalog has **no** infantry-eligible row for era `E`  
  When the system applies garrison recovery  
  Then every recovered regiment’s type is exactly `peasant_levies`.

- Given a combat where both the attacker side and the defender side lose all regiments in the final exchange and there are no further attackers remaining in the multi-attacker chain  
  When the system completes combat resolution for that province  
  Then the system records a mutual annihilation outcome for the province, keeps the original defending faction as the province owner, and leaves the province ungarrisoned with zero defending regiments.

- Given a combat where both the attacker side and the defender side have at least one regiment remaining after applying casualties for the final exchange  
  When the system completes combat resolution for that province  
  Then the system records a stalemate outcome for the province, preserves the existing province owner, and leaves all surviving attacker and defender regiments in place without flipping province ownership.

- Given two combat resolutions for the same province in the same game state with identical unit compositions, stats, modifiers, and move orders  
  When the system executes combat resolution for that province both times  
  Then the system produces the same ordered sequence of battle pairings, the same winner for the overall province combat, the same casualty counts per faction and side, the same province ownership outcome in both executions, and the same regiment types for any mutual-annihilation recovered garrison regiments.

- Given the crown opens the realm's **Defence** view
  When the sheet reads the crown's provinces in both charts
  Then each row prints one defensiveness figure — `round(ArmyForce.side_strength × ArmyModifiers.TERRAIN_DEFENCE + FortRules.emplaced_strength)` for that province's own garrison, its dominant terrain and its fort — with the terms it was built from (town, strength, ground and multiplier, fort, guns, ward) and the defence lens's band as its chip; the view is ordered highest first, and no second combat formula, strength, casualty, band order or AI decision exists behind the reading.

## Configurable Values

| Parameter | Default | Notes |
|---|---|---|
| W_cav | 50.0 | Initiative cavalry weight; tuned to make high-cavalry forces reliably win initiative. Matches `initiativeCavalryShareWeight` in `combat_config.dart`. |
| W_medal | 10.0 | Initiative medal weight; tuned so each general medal gives a noticeable but smaller boost than full cavalry share. Matches `initiativeGeneralMedalWeight` in `combat_config.dart`. |
| Medal multipliers | 1.0 / 1.1 / 1.2 / 1.3 / 1.4 | Per medal level 0–4 |
| Deployment limit | 10 (12 with Nationalism) | Per side; +1 per general medal (0–4) |
| Reserve | Strongest `limit` in the line | Reserves take no strength, casualties or wear |
| DEF divisor | 9 | Durability scaling |
| Regiment health pool | `60 + 10 × DEF` | Per regiment type; 80 (gun crew) to 120 (guards) |
| Chevron step / cap | +10% firepower each / 4 | Regiment experience (DR-20261110-19) |
| Quick Battle health per slot | 60 | Health a broken regiment costs its surviving side |
| Auto-resolve wear | 50% | Share of a side's loss fraction applied to each survivor |
| Turn rest | 25% of max (ceil) | Health recovered at the start of each turn |
| Hospital rest | 40% / 55% of max (ceil) | Field / General hospital; replaces the 25% turn rest |
| Hospital rations | 2 food per level (2 / 4) | Paid last in Consumption, whole staffs, seat first; an unfed ward heals at 25% (DR-20261112-04) |
| Hospital wear | 80% / 65% | Multiplier on the province owner's battle wear; Field / General |
| Train rest | 40% of max (ceil) | An army's own field hospital train; the better of it and the ward, never both (DR-20261112-07) |
| Train price | 2 lumber + 1 fabric | Paid at once from the stockpile; Organised Regiments; crown land |
| Train rations | 2 food | Inside the army's own upkeep line, not the wards' pass |
| Recovery % | 20% (ceil) | Mutual-annihilation garrison count (min 1, max initial defender count in that exchange) |
| Garrison recovery type | Most-advanced infantry at era `E` | Per § Garrison recovery type; `garrisonRecoveryRegimentTypeForEra` in `combat_config.dart` |
| Feeding modifiers | 1.0 / 0.75 / 0.5 | Coverage ≥ 1.0 / 0.5–1.0 / < 0.5; implemented via morale multiplier and **adopted as the intended rule** (no open question). |
| Terrain modifiers | Per terrain type | In ruleset config |
| Fort modifiers | Per fort level 0–5 | In ruleset config |
| Difficulty modifiers | 0.85 / 1.0 / 1.15 / 1.30 on the rival side | [ruleset-config](ruleset-config) § Difficulty (current product) |

**The crown reads the ladder where it decides.** The army dossier prints, under its strength line, the share of the last turn's army bill the granary fed and the morale every engagement will read — `Rations · 60% of the bill fed · engagements fight at 0.75 morale`, `Rations · the whole bill fed · engagements fight at full morale` when the bill was covered, `… at half morale` under half — off the same per-crown coverage the exchange reads (`ArmyModifiers.feeding_multiplier` over `PlaySession.feeding`). The row's tip names the consequence below. Another court's larder is not the crown's to read, so her standard prints no row (DR-20261124-02).

### Auto-resolve ratio bands and loss fractions

Auto-resolve currently uses deterministic ratio bands and loss fractions to select a winner and assign casualties when resolving engagements by strength ratio:

| Ratio band (attacker strength ÷ defender strength after modifiers) | Attacker morale relative to defender | Attacker loss fraction | Defender loss fraction | Outcome when both sides lose all regiments |
|---|---|---|---|---|
| `ratio >= 1.5` and `< 4.0` | Attacker has **lower** morale | 0.6 | 0.4 | Attacker victory is **blunted**: if all defending regiments are eliminated, result is a stalemate rather than attacker victory. |
| `ratio >= 1.5` | Any (including higher/equal morale) | 0.15 | 1.0 | Attacker victory (defender eliminated) if both sides lose all regiments. |
| `ratio <= 0.67` | Any | 1.0 | 0.15 | Defender victory if both sides lose all regiments. |
| `1.0 <= ratio < 1.5` | Any | 0.3 | 0.6 | Attacker victory if both sides lose all regiments. |
| `0.67 < ratio < 1.0` | Any | 0.5 | 0.4 | Stalemate if both sides lose all regiments. |

Casualty counts are derived by applying these loss fractions to the number of deployed regiments on each side (with ceilings and clamping), and casualties are selected from the deployed regiment lists in deterministic order.

## Interactions

- Unit stats: [military-units](military-units)
- Siege rules: [siege-mechanics](siege-mechanics)
- Factions / minor parity: [factions](factions)
- Ruleset config: [ruleset-config](ruleset-config)
- Province identity and lookup: [world-model-identity](world-model-identity) — defines the `regionId|localId` prefixed province id format used by conflict detection, BattleContext, and combat resolution.
- Resolution pipeline: combat-resolution _(CT program spec; out of wiki scope)_

## Open Questions

1. FPN + FPM blending — **Owner decision:** For the current auto-resolve implementation we use simple `FPN + FPM` aggregation per regiment (with medal multiplier and global modifiers) as described above. If we later introduce explicit ranged/melee phases, this blending rule MAY be revisited and moved into the ruleset as a configurable weighting between phases.
2. Auto-resolve formula future evolution — **Resolved by DR-20261110-19:** unit health now exists, so DEF/9 durability and damaged-unit health scaling are implemented as printed (see § Strength and § Regiment condition). The ratio bands and loss fractions remain the single source of truth for survivor counts.
