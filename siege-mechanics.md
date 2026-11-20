# Siege Mechanics

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Fort Levels

| Level | Name | Guns | Wall Strength | Cost |
|-------|------|------|---------------|------|
| 1 | Wood | 1 emplaced | Light | 3 Lumber, 3 Bronze |
| 2 | Stone | 2 emplaced | Medium | 4 Lumber, 4 Bronze (+ Mine Engineering) |
| 3 | Modern | 3 emplaced | Heavy | 5 Steel, 5 Lumber (+ Modern Forts) |

Engineers build forts on the town tile using `WorkOrder` target `build_fort`. Each completed fort build or upgrade is a **multi-turn project** resolved during the Build/Work phase; higher fort levels require more turns and stricter tech prerequisites (Mine Engineering, Modern Forts) and consume the materials shown above. A completed project leaves the province at the level it was ordered for (one turn per level reached); two projects running in one province do not stack, so a duplicate that finishes later adds no level and cannot bypass a gate. Fort level is stored in the world model and read by the combat system; see development-resolution _(CT program spec; out of wiki scope)_ and [world-model](world-model). **Province identity:** when logic looks up or updates a province (e.g. conflict detection, build_fort completion, fort downgrade), use full province id or region-scoped lookup per [world-model-identity](world-model-identity). **The crown reads its own walls ([DR-20261116-01](dr-20261116-01)):** the province ledger's **Walls ›** door (or `V`) opens **THE CROWN'S WALLS**, one row per province the crown holds that can carry a fort, in both charts — the level as a numeral (`—`, `I`, `II`, `III`), the wall that meets an attack today, the price, the wait and the study of the next level from the fort table's own maths, the Engineer already at work, and one **Raise** press that sends the nearest idle Engineer on the same `build_fort` order the civilian panel files. The sheet states what a wall buys (10 / 20 / 30 wall hp and 1–3 emplaced guns, the last gun falling even when an assault is repelled) and prints the two gates in one wording, `CivilianWorkPlan.fort_refusal`, so no row offers a wall the order would refuse.

**Starting walls:** every **Old World capital province** — Great Power and Minor alike — opens a campaign at **Wood (1)**, advanced starts included. New World and colonial capitals get no starting wall. A **Great Power** whose capital stands lower takes a one-time free step when it finishes research: **Mine Engineering** lifts it to **Stone (2)**, **Modern Forts** to **Modern (3)**. Minors never receive that step (their walls are what an Engineer builds), an inherited tech list from an advanced start does not spend it, and a capital later taken down by a siege is **not** restored — the crown must engineer it back up.

---

## Wall Protection

All damage to defenders on or behind the wall is reduced by a percentage based on fort level.

### Auto-resolve HP Soak

In **auto-resolved combat**, the wall absorbs a fixed amount of damage (HP soak) before the remaining attacker strength affects the defender casualty ratio:

| Fort Level | Wall HP | Description |
|-----------|----------|-------------|
| 1 (Wood) | 10 | Light wall absorbs 10 damage |
| 2 (Stone) | 20 | Medium wall absorbs 20 damage |
| 3 (Modern) | 30 | Heavy wall absorbs 30 damage |

**Mechanism:** Attacker strength is first reduced by the wall HP value. Damage exceeding the wall HP is applied to the defender casualty ratio. Exact values are configurable in the ruleset (CT program specs/combat-resolution.md, `combat_config.dart`).

### Auto-resolve composite (Empires of the Sea)

Auto-resolve reads **both** wall protections, each against a different quantity, and adds the defender's emplaced battery as aggregate strength:

- Attacking side strength is reduced by the wall HP above (floored at zero); the reduced strength picks the ratio band.
- The defender's casualty share of that band is multiplied by `1 − damage reduction` (0.75 / 0.55 / 0.40), so walls also spare the garrison.
- Defender side strength gains `fortGunCount × (FPN + FPM)` of its emplaced gun type: Royal Artillery by default, Heavy Artillery with **Heavy Emplaced Artillery**, Siege Guns with **Emplaced Siege Guns** ([tech-tree-military](tech-tree-military)).
- The besieging train answers the battery: each emplaced piece is worth its type's `(FPN + FPM)`, and one piece is silenced per gun's weight of the deploying side's field artillery (whole pieces only). Only the pieces still standing add their strength, and the last gun drops the fort one level even when the attack is repelled — the same rule Quick Battle applies to its virtual pieces ([DR-20261110-22](dr-20261110-22)).
- The fort belongs to the **province** (`fortLevel` in the world model), not to a tile; a captured province keeps its walls. Build target, duration and tech gates: [civilian-units](civilian-units) § Work Order Summary and [DR-20261108-04](dr-20261108-04).

**The crown reads the wall it will meet ([DR-20261120-06](dr-20261120-06)).** The province sheet's **Fort** row names the level and its battery; the **Wall** row beneath it prints what the wall takes and spares — `10 wall hp · 25% off a blow`, rising to `20 wall hp · 45% off` and `30 wall hp · 60% off` — for every province either chart shows, the crown's own or another court's, and leaves the grid whole on open ground. The same words price a march: an army ordered into another court's walled province reads `The army marches on Badajoz — a wood fort stands: 10 wall hp, 1 emplaced gun, 25% off a blow.` in place of the plain receipt, while open ground and the crown's own land keep `The army marches on …` and `The army reaches …`. Every figure is the fort table's own, read through `WallRead`, so the sheet and the march cannot name a wall the exchange would not fight. Nothing is predicted: the deployment slice waits on the general bound at combat, and the battery's strength waits on the defender's studies.

### Damage Reduction (Tactical Combat)

In tactical/quick battle, damage to defenders on or behind the wall is reduced by percentage:

| Fort Level  | Damage Reduction | Rationale             |
| ----------- | ---------------- | --------------------- |
| 0 (no fort) | 0%               | Baseline              |
| 1 (Wood)    | 25%              | Modest protection     |
| 2 (Stone)   | 45%              | Significant advantage |
| 3 (Modern)  | 60%              | Very hard to crack    |


- **Units on the wall** (adjacent to wall hex): Can be hit by firearms and artillery (at reduced damage per table above).
- **Units behind the wall** (not manning): Cannot be damaged except by enemy artillery; only artillery can return fire.
- **Melee-only units** (RNG 1): Cannot attack walls or any units in a fort. Must sortie to engage.

### Quick Battle lanes (current product)

Quick Battle resolves regiment counts, not placed figures, so the two positions above are derived from the defending side ([DR-20261110-11](dr-20261110-11)):

- **Lanes:** infantry (`is_infantry`) man the wall; cavalry and artillery wait behind it. The split is read when the battle opens and reported with the battle record. A garrison has no wings: the two lanes are its whole line, while the besieging line is dealt into wings like any line in the open ([quick-battle](quick-battle) § Wings and collapse, DR-20261117-08).
- **Ground:** the province's dominant land sets one contested lane's terrain — hills/mountains → `hill`, hardwood/scrub forest → `woods`, swamp → `marsh`, and `town` where a fort rings open ground (DR-20261110-27). Volleys and assaults are weaker into broken ground; an entrenchment is surer there. The province-level defender multiplier still applies on top (see [quick-battle](quick-battle) § Terrain).
- **Reaching the wall:** only regiments with RNG ≥ 2 (firearms, bows, artillery) can strike it. A besieger with RNG 1 regiments only is turned aside entirely — no casualties, no gun loss — and must bring firearms or guns.
- **The wall's reduction:** one blow is scaled by `1 − damage reduction` (0.75 / 0.55 / 0.40) before wall-lane casualties are drawn. This mirrors the auto-resolve casualty scaling; the battery is not sheltered.
- **Behind the wall:** the share of a blow that crosses the parapet is `round(blow × artillery / besieging regiments)`, drawn from the behind lane only. Without artillery, the behind lane takes nothing. Both lanes share one deployment limit: one blow bleeds at most the deployed slice, the wall drawing first ([combat](combat) § The line and the reserve).
- **Sortie:** the defender's own **Sortie** order (2 CP), not an Assault on the wall it stands on. Every defending regiment may strike that round (the ranged-share rule is suspended), but the garrison is exposed for the rest of the round, so wall-scaled reduction does not protect it. A garrison that holds the wall strikes only with its RNG ≥ 2 regiments: ranged share of its own count, and none for a pike garrison. A defending script may hold or sally; a garrison with no firearm behind a wall sallies on its own.
- **Gates:** a fort has three. Each gate opens once `ceil(wall HP / 3)` casualties have been drawn from the wall lane (4 / 7 / 10 at levels 1 / 2 / 3); gates open monotonically. While no gate is down the wall protects as published. Once one is down, the wall's damage reduction no longer applies and the share of a blow that reaches the behind lane is `max(artillery share, gates broken / 3)`. A melee-only besieger can neither damage the wall nor enter through a gate.
- **Battery:** while any virtual gun stands, a besieger that can reach the wall spends its blow on the battery before the lanes — the guns take the blow up to their remaining HP, and only what is left of it reaches the wall or behind it. Every gun lost by battle's end applies the fort downgrade below.

---

## Emplaced Artillery

Every fort includes **emplaced artillery**; there is no separate build queue for these pieces. Fort level determines **how many** emplaced pieces exist:

- Level 1 (Wood): **1** emplaced gun.
- Level 2 (Stone): **2** emplaced guns.
- Level 3 (Modern): **3** emplaced guns.

**The instrument seats each line ([DR-20261118-18](dr-20261118-18)):** the Battle Simulator's rail chooses the defending court's emplaced line (Royal / Heavy / Siege) and each side's chevrons, so a playtester reads the battery's tech step through the game's own resolver (`docs/battle-sim` in the code repo).

**Field artillery** (light/heavy/horse artillery regiments, etc.) are normal **military units** on the province map; they are **not** emplaced fort pieces. Only the fort’s fixed battery uses the rules below.

**Quick Battle (tactical path):** Before Quick Battle resolution, the System **auto-spawns virtual emplaced gun entities** for the defender when `fortLevel ≥ 1`. These are **not** `Unit` rows in `WorldState`; they exist only inside the Quick Battle input for that fight. Each virtual gun has its own **HP** and **attack/defense strength** (numeric combat stats — exact formulas and caps live in ruleset / `combat_config` and MUST follow the defender’s unlocked emplaced-quality tech line per [tech-tree-military](tech-tree-military) (Royal → Heavy → Siege) and fort level). The System **assigns** them to a defended position **behind the fort** per [quick-battle](quick-battle) (placement is deterministic and documented in CT program specs). They can be **targeted** by Quick Battle actions like other combatants on the field; when HP reaches zero, that gun is **destroyed** for the rest of that battle. Emplaced virtual guns do **not** count against the deployment limit. They gain **+1 RNG** compared with heavy artillery of the same era (elevation and prepared fields of fire), applied when their stats are derived for Quick Battle.

**Fort downgrade:** If **all** emplaced virtual guns for that province battle are destroyed before Quick Battle ends, the fort is **reduced by one level** (`fortLevel := max(0, fortLevel - 1)`) when applying the Quick Battle result to world state, **even if the attackers lose** (defender holds or mutual exhaustion). This is the authoritative interpretation of “all emplaced guns destroyed” for the Quick Battle path.

**Auto-resolve path:** Auto-resolve keeps the emplaced pieces as one aggregate battery and uses an **artillery-train proxy** for gun loss ([DR-20261110-22](dr-20261110-22)). The besieging side's deployed field artillery (`FPN + FPM × chevrons × health`, same deployment slice as the exchange) answers the battery: one emplaced piece is silenced per gun's weight of that train, where a piece weighs its emplaced type's `(FPN + FPM)` — Royal Artillery 11, Heavy Artillery 15, Siege Guns 19. Only whole pieces fall (no wounded battery survives the turn). The defender's emplaced strength is scaled by the guns still standing, so a silenced piece stops answering in the same exchange, and when every piece is silenced the fort drops one level (`fortLevel := max(0, fortLevel - 1)`) even if the attack is repelled. A province taken unopposed is not a siege and keeps its guns.

---

## Battle Type and Forts

Combat mode is chosen in [combat](combat):

- Provinces with `fortLevel == 0` use **field battle** rules only.
- Provinces with `fortLevel ≥ 1` use **siege** rules from this spec (walls, wall HP, emplaced artillery, gates and sorties).

There is no separate “unfortified siege” mode: the presence or absence of a fort is the only switch between field and siege behaviour.

---

## Gates and Sortie

Forts have three gates. Friendly units can sortie or retreat through gates. Enemy units cannot use gates; walls must be breached to enter.

**Quick Battle (lane-based) interpretation:** Defender **map regiments** use the lane model above (wall damage reduction, artillery-only fire to behind-wall, the Sortie order, three gates and their breach). **Emplaced** pieces are the **virtual gun entities** above, not duplicate field-artillery regiments. Gates are a wall state, not placed figures; a breach lets the besiegers into the behind lane in the share of gates lost (DR-20261110-27). The **Sortie** is an action in the defending side's plan script, not a separate player order: an `aggressive` defender entrenches then sorties, and a garrison with no firearm on the wall sallies automatically — unless the human commands that side and chose another plan ([quick-battle](quick-battle) § The plan scripts, § The opposing script; [DR-20261110-34](dr-20261110-34)).

---

## Acceptance Criteria

- Given a province has a fort level of 0, 1, 2, or 3 stored in the world model and the combat resolver creates a BattleContext for a battle in that province  
  When the System chooses the battle mode per [combat](combat)  
  Then the System selects field battle rules when `fortLevel == 0` and siege rules from this document (including wall damage reduction and emplaced artillery treatment per resolution path) when `fortLevel ≥ 1`.

- Given defenders are in a province with a fort level of 1, 2, or 3 and incoming attack triggers **auto-resolved** siege combat  
  When the System computes effective strengths  
  Then the System applies wall HP soak and damage reduction per the Wall Protection / auto-resolve tables in this document, silences one emplaced piece per gun's weight of the besieging deployed artillery (whole pieces only), scales the defender's emplaced bonus by the guns still standing, and sets `fortLevel` to `max(0, fortLevel - 1)` when every emplaced piece was silenced, even if the attack is repelled ([DR-20261110-22](dr-20261110-22)).

- Given a fort with level 1, 2, or 3 is present and the player (or pipeline) resolves combat via **Quick Battle**  
  When the System builds Quick Battle input for that siege  
  Then the System spawns exactly 1, 2, or 3 **virtual** emplaced gun entities respectively, assigns per-gun HP and attack/defense from ruleset and defender tech per this document, applies +1 RNG vs comparable heavy artillery of the same era, places them behind the fort per [quick-battle](quick-battle), excludes them from the deployment limit, allows Quick Battle actions to damage and destroy them, and when applying the Quick Battle result, sets `fortLevel` to `max(0, fortLevel - 1)` if every emplaced virtual gun was destroyed during that battle, even if the battle outcome is defender hold or mutual exhaustion.

- Given a siege Quick Battle reaches three gates and a province whose dominant ground is hills, forest, swamp or open plains
  When the System builds the battle
  Then it reads one lane terrain (`hill`, `woods`, `marsh`, or `town` when a fort rings open ground), scales volleys and assaults into that ground, lets only a defending entrenchment take the ground's bonus, opens one gate per `ceil(wall HP / 3)` wall casualties, and after a breach drops the wall's damage reduction and lets attackers into the behind lane by the share of gates lost.

- Given a siege Quick Battle includes defender field artillery regiments (normal military units) and virtual emplaced guns  
  When any Quick Battle action resolves fire or assault  
  Then the System treats field artillery as regiments in battalion groups and emplaced pieces only as virtual gun entities; the System does not spawn virtual emplaced units that duplicate existing field artillery regiments.

- Given the crown holds provinces that can carry a fort in either chart
  When the crown opens the realm's **Defence** view
  Then each row names its fort level, the wall's guns and the ground the fight would be had on, and the province dossier's fort order is the only press that raises one — the separate walls sheet, its door and its `V` key are gone ([DR-20261120-12](dr-20261120-12)); that order dispatches the nearest idle Engineer on the same `build_fort` work the civilian panel files, and a press the order would refuse stays greyed ([DR-20261116-01](dr-20261116-01)).
