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
| 4 | Bastion | 4 emplaced | Very Heavy | 5 Steel, 4 Lumber, 3 Bronze (+ Bastion Forts) |
| 5 | Star | 5 emplaced | Fortress | 6 Steel, 6 Lumber (+ Star Forts) |

**Scaling formula (issue #1314):** every level prices off one ladder — wall HP = **40 × level**, emplaced guns = **level**, damage reduction = **10% × level**. The ladder is calibrated so the opening Great Power field army (the starting muster, 21 strength) cannot storm a Wood fort.

Engineers build forts on the town tile using `WorkOrder` target `build_fort`. Each completed fort build or upgrade is a **multi-turn project** resolved during the Build/Work phase; higher fort levels require more turns and stricter tech prerequisites (Mine Engineering, Modern Forts, Bastion Forts, Star Forts) and consume the materials shown above. A completed project leaves the province at the level it was ordered for; two projects running in one province do not stack, so a duplicate that finishes later adds no level and cannot bypass a gate. Fort level is stored in the world model and read by the combat system; see development-resolution _(CT program spec; out of wiki scope)_ and [world-model](world-model). **Province identity:** when logic looks up or updates a province (e.g. conflict detection, build_fort completion, fort downgrade), use full province id or region-scoped lookup per [world-model-identity](world-model-identity). **The crown reads its own walls in the realm ([DR-20261116-01](dr-20261116-01), [DR-20261120-12](dr-20261120-12)):** THE CROWN'S REALM's **Defence** view prints, per province, the fort level and the wall it names (`Fort 2 stone fort`), the guns it emplaces and the ground the fight would be had on, under a figure that already counts them. The separate **THE CROWN'S WALLS** sheet, its **Walls ›** door and its `V` key are gone; the province dossier's fort order is the one press that sends the nearest idle Engineer on the same `build_fort` work the civilian panel files, and `CivilianWorkPlan.fort_refusal` still prints the two gates in one wording, so no press offers a wall the order would refuse.

**Starting walls (issue #1314):** every **Old World province** owned by a Great Power or Minor — seat or not — opens a campaign at **Wood (1)**, and every Old World **capital** opens at **Stone (2)**, advanced starts included. New World, tribal and colonial ground gets no starting wall. A **Great Power** takes a one-time free step on its own capital when it finishes research: **Modern Forts** lifts it to **Modern (3)**, **Bastion Forts** to **Bastion (4)**, **Star Forts** to **Star (5)** (Mine Engineering's Stone step is already the start wall). Minors never receive the step (their walls are what an Engineer builds), an inherited tech list from an advanced start does not spend it, and a capital later taken down by a siege is **not** restored — the crown must engineer it back up.

---

## Wall Protection

All damage to defenders on or behind the wall is reduced by a percentage based on fort level.

### Auto-resolve HP Soak

In **auto-resolved combat**, the wall absorbs a fixed amount of damage (HP soak) before the remaining attacker strength affects the defender casualty ratio:

| Fort Level | Wall HP | Description |
|-----------|----------|-------------|
| 1 (Wood) | 40 | Light wall absorbs 40 damage |
| 2 (Stone) | 80 | Medium wall absorbs 80 damage |
| 3 (Modern) | 120 | Heavy wall absorbs 120 damage |
| 4 (Bastion) | 160 | Very heavy wall absorbs 160 damage |
| 5 (Star) | 200 | Fortress absorbs 200 damage |

**Mechanism:** Attacker strength is first reduced by the wall HP value. Damage exceeding the wall HP is applied to the defender casualty ratio. The ladder is the scaling formula above (40 × level).

### Auto-resolve composite (Empires of the Sea)

Auto-resolve reads **both** wall protections, each against a different quantity, and adds the defender's emplaced battery as aggregate strength:

- Attacking side strength is reduced by the wall HP above (floored at zero); the reduced strength picks the ratio band.
- The defender's casualty share of that band is multiplied by `1 − damage reduction` (0.90 / 0.80 / 0.70 / 0.60 / 0.50), so walls also spare the garrison.
- Defender side strength gains `fortGunCount × (FPN + FPM)` of its emplaced gun type: Royal Artillery by default, Heavy Artillery with **Heavy Emplaced Artillery**, Siege Guns with **Emplaced Siege Guns** ([tech-tree-military](tech-tree-military)).
- The besieging train answers the battery: each emplaced piece is worth its type's `(FPN + FPM)`, and one piece is silenced per gun's weight of the deploying side's field artillery (whole pieces only). Only the pieces still standing add their strength, and the last gun drops the fort one level even when the attack is repelled — the same rule Quick Battle applies to its virtual pieces ([DR-20261110-22](dr-20261110-22)).
- The fort belongs to the **province** (`fortLevel` in the world model), not to a tile; a captured province keeps its walls. Build target, duration and tech gates: [civilian-units](civilian-units) § Work Order Summary and [DR-20261108-04](dr-20261108-04).

**The crown reads the wall it will meet ([DR-20261120-06](dr-20261120-06)).** The province sheet's **Fort** row names the level and its battery; the **Wall** row beneath it prints what the wall takes and spares — `40 wall hp · 10% off a blow`, rising to `80 wall hp · 20% off` and so on up the ladder to `200 wall hp · 50% off` — for every province either chart shows, the crown's own or another court's, and leaves the grid whole on open ground. The same words price a march: an army ordered into another court's walled province reads `The army marches on Badajoz — a wood fort stands: 40 wall hp, 1 emplaced gun, 10% off a blow.` in place of the plain receipt, while open ground and the crown's own land keep `The army marches on …` and `The army reaches …`. Every figure is the fort table's own, read through `WallRead`, so the sheet and the march cannot name a wall the exchange would not fight. Nothing is predicted: the deployment slice waits on the general bound at combat, and the battery's strength — where the crown may read it — is the one the storm ladder prices (§ Storming an empty walled province).

### Storming an empty walled province (issue #1314)

A march into a province with **no defending regiments** is an **unopposed capture only on open ground (fort 0)**. At fort level ≥ 1 the wall and its battery stand where no regiment does, and the march resolves as a **storm**:

- The storming host must beat the **storm threshold** — `FortRules.storm_threshold` = wall HP + the standing battery's strength (`guns × (FPN + FPM)` of the emplaced type **the defender's studies set**, Royal → Heavy → Siege). A host at or below the threshold is repelled: the outcome reads as a defender victory, the province keeps its owner, and the host loses nobody. **The host is priced as the published side strength** — `Σ (FPN + FPM) × chevrons × health × the citation's weight` over every regiment, the figure the army dossier prints and the field's own ratio weighs ([combat](combat) § Strength, § Citations; [DR-20261113-04](dr-20261113-04)) — so a laurelled host the sheet prices over the wall crosses it ([DR-20261124-03](dr-20261124-03)). A rival's storm gate sizes its march on the **paper** strength of its line instead (no citation), so the plans never admit a host the ladder would repel; that prudence is the planner's, and the ladder it then fights is this one.
- A host over the threshold takes the province. Each whole **10 strength** past the threshold costs one regiment, weakest first (the same weakest-first casualty draw every battle reads) — `FortRules.storm_losses`, spent through the field's own `ArmyForce.apply_losses` draw ([DR-20261123-02](dr-20261123-02)).
- The battery is never captured or silenced by a storm; a taken province keeps whatever walls and guns survive.
- A storm is a **battle**, so the storming court pays the land's attack price for it — 100 ducats per Great Power attacker per battle context, cut by Industrial Machinery and Modern Military Funding ([tech-tree-military](tech-tree-military) § Economy modifiers) — once per attacker per storm, whether the wall throws the host back or it crosses ([DR-20261123-22](dr-20261123-22)). An unopposed walk-in on open ground pays nothing, because no battle is fought there.

**The storm follows the chain ([combat](combat) § Multi-Attacker Chain; [DR-20261123-10](dr-20261123-10)).** Every court that ended movement in the province storms in the chain's own order — initiative descending, the battle-context tie-break for exact ties — and each storm is its own report. A **repelled** storm leaves the wall and its battery standing for the next attacker, so a thin host that marched first voids no other court's march; the first host that crosses takes the ground, and any attacker still on the field then meets its new holder as the chain's next engagement, fought from the walls it just took. A repulse's despatch names the wall that threw the host back (`England holds Badajoz — the storm breaks on a wood fort: 40 wall hp, 1 emplaced gun`) and a storm that crossed a bare wall prints no dead (`France storms the walls of Badajoz`).

The calibration anchor: the opening Great Power muster (2 peasant levies, pikemen, arquebusiers, squires — 21 strength) faces a Wood fort's 40 HP + 11-strength Royal gun = 51 threshold and cannot cross it. The rival AI's `_can_storm` gates (land and naval) cannot read another court's ledger, so they price the **top of the emplaced line** — `FortRules.storm_ceiling`, wall HP plus Siege Guns' 19 a piece, 59 for a Wood wall — and a host they admit clears whatever battery the province mounts. Pricing the Royal floor instead admitted a 54-strength host that a defender who studied Heavy Emplaced Artillery turns back.

**The crown reads the storm a wall sets ([DR-20261123-20](dr-20261123-20)).** The province sheet's **Wall** row names it after the two figures it already prints — `40 wall hp · 10% off a blow · storm needs 51–59 strength` — and the crown's own ground reads her own studies exactly — `… · storm needs 51 strength` at a royal battery, `… · storm needs 59 strength` at siege guns — because the battery there is her own. Another court's wall prints the **published envelope**: the page publishes the emplaced line, Royal → Heavy → Siege, and each type's strength is the catalogue's, so the range runs from a royal battery (`FortRules.storm_threshold` with no emplaced study) to the heaviest any court mounts (`FortRules.storm_ceiling`) without reading a study the crown has not seen. The same clause rides the receipt of a march into another court's walled province — `The army marches on Badajoz — a wood fort stands: 40 wall hp, 1 emplaced gun, 10% off a blow · storm needs 51–59 strength.` — while open ground and the crown's own land keep their plain lines. The figure's rule sits in the row's tip: a host above it takes the province, and every whole 10 strength past it costs one regiment. It is a reading of a storm of an **empty** wall; a garrisoned province is fought as a field battle, and nothing about a host, a general or a battle is predicted.

**The storm's survivors come home with what a won field leaves ([DR-20261123-24](dr-20261123-24)).** A crossing storm is a battle, so each surviving regiment of the storming court rises one chevron and takes the province on its colours — the same set the field's chevron and honour rules reach — and every survivor carries the field's wear, `0.5 ×` the ladder's loss fraction over the whole host (a storm deals no line and keeps no reserve), into the chain's next engagement. A repelled storm loses nobody, so it rises nobody and takes no wear; the land despatch names the cost in the same `— N chevrons won, M regiments mauled` tail every battle's does.

### Damage Reduction (Tactical Combat)

In tactical/quick battle, damage to defenders on or behind the wall is reduced by percentage:

| Fort Level  | Damage Reduction | Rationale             |
| ----------- | ---------------- | --------------------- |
| 0 (no fort) | 0%               | Baseline              |
| 1 (Wood)    | 10%              | Modest protection     |
| 2 (Stone)   | 20%              | Significant advantage |
| 3 (Modern)  | 30%              | Hard to crack         |
| 4 (Bastion) | 40%              | Very hard to crack    |
| 5 (Star)    | 50%              | Fortress              |


- **Units on the wall** (adjacent to wall hex): Can be hit by firearms and artillery (at reduced damage per table above).
- **Units behind the wall** (not manning): Cannot be damaged except by enemy artillery; only artillery can return fire.
- **Melee-only units** (RNG 1): Cannot attack walls or any units in a fort. Must sortie to engage.

### Quick Battle lanes (current product)

Quick Battle resolves regiment counts, not placed figures, so the two positions above are derived from the defending side ([DR-20261110-11](dr-20261110-11)):

- **Lanes:** infantry (`is_infantry`) man the wall; cavalry and artillery wait behind it. The split is read when the battle opens and reported with the battle record. A garrison has no wings: the two lanes are its whole line, while the besieging line is dealt into wings like any line in the open ([quick-battle](quick-battle) § Wings and collapse, DR-20261117-08).
- **Ground:** the province's dominant land sets one contested lane's terrain — hills/mountains → `hill`, hardwood/scrub forest → `woods`, swamp → `marsh`, and `town` where a fort rings open ground (DR-20261110-27). Volleys and assaults are weaker into broken ground; an entrenchment is surer there. The province-level defender multiplier still applies on top (see [quick-battle](quick-battle) § Terrain).
- **Reaching the wall:** only regiments with RNG ≥ 2 (firearms, bows, artillery) can strike it. A besieger with RNG 1 regiments only is turned aside entirely — no casualties, no gun loss — and must bring firearms or guns.
- **The wall's reduction:** one blow is scaled by `1 − damage reduction` (0.90 / 0.80 / 0.70 / 0.60 / 0.50 at levels 1–5) before wall-lane casualties are drawn. This mirrors the auto-resolve casualty scaling; the battery is not sheltered.
- **Behind the wall:** the share of a blow that crosses the parapet is `round(blow × artillery / besieging regiments)`, drawn from the behind lane only. Without artillery, the behind lane takes nothing. Both lanes share one deployment limit: one blow bleeds at most the deployed slice, the wall drawing first ([combat](combat) § The line and the reserve).
- **Sortie:** the defender's own **Sortie** order (2 CP), not an Assault on the wall it stands on. Every defending regiment may strike that round (the ranged-share rule is suspended), but the garrison is exposed for the rest of the round, so wall-scaled reduction does not protect it. A garrison that holds the wall strikes only with its RNG ≥ 2 regiments: ranged share of its own count, and none for a pike garrison. A defending script may hold or sally; a garrison with no firearm behind a wall sallies on its own.
- **Gates:** a fort has three. Each gate opens once `ceil(wall HP / 3)` casualties have been drawn from the wall lane (14 / 27 / 40 at levels 1 / 2 / 3); gates open monotonically. While no gate is down the wall protects as published. Once one is down, the wall's damage reduction no longer applies and the share of a blow that reaches the behind lane is `max(artillery share, gates broken / 3)`. A melee-only besieger can neither damage the wall nor enter through a gate.
- **Battery:** while any virtual gun stands, a besieger that can reach the wall spends its blow on the battery before the lanes — the guns take the blow up to their remaining HP, and only what is left of it reaches the wall or behind it. Every gun lost by battle's end applies the fort downgrade below.

---

## Emplaced Artillery

Every fort includes **emplaced artillery**; there is no separate build queue for these pieces. Fort level determines **how many** emplaced pieces exist:

- Level 1 (Wood): **1** emplaced gun.
- Level 2 (Stone): **2** emplaced guns.
- Level 3 (Modern): **3** emplaced guns.
- Level 4 (Bastion): **4** emplaced guns.
- Level 5 (Star): **5** emplaced guns.

The count is the level itself (issue #1314's one ladder); a silenced or destroyed piece stops answering until the next campaign.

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

- Given a province has a fort level of 0–5 stored in the world model and the combat resolver creates a BattleContext for a battle in that province  
  When the System chooses the battle mode per [combat](combat)  
  Then the System selects field battle rules when `fortLevel == 0` and siege rules from this document (including wall damage reduction and emplaced artillery treatment per resolution path) when `fortLevel ≥ 1`.

- Given defenders are in a province with a fort level of 1–5 and incoming attack triggers **auto-resolved** siege combat  
  When the System computes effective strengths  
  Then the System applies wall HP soak and damage reduction per the Wall Protection / auto-resolve tables in this document, silences one emplaced piece per gun's weight of the besieging deployed artillery (whole pieces only), scales the defender's emplaced bonus by the guns still standing, and sets `fortLevel` to `max(0, fortLevel - 1)` when every emplaced piece was silenced, even if the attack is repelled ([DR-20261110-22](dr-20261110-22)).

- Given a fort with level 1–5 is present and the player (or pipeline) resolves combat via **Quick Battle**  
  When the System builds Quick Battle input for that siege  
  Then the System spawns exactly `FortRules.guns(level)` **virtual** emplaced gun entities (1–5), assigns per-gun HP and attack/defense from ruleset and defender tech per this document, applies +1 RNG vs comparable heavy artillery of the same era, places them behind the fort per [quick-battle](quick-battle), excludes them from the deployment limit, allows Quick Battle actions to damage and destroy them, and when applying the Quick Battle result, sets `fortLevel` to `max(0, fortLevel - 1)` if every emplaced virtual gun was destroyed during that battle, even if the battle outcome is defender hold or mutual exhaustion.

- Given a siege Quick Battle reaches three gates and a province whose dominant ground is hills, forest, swamp or open plains
  When the System builds the battle
  Then it reads one lane terrain (`hill`, `woods`, `marsh`, or `town` when a fort rings open ground), scales volleys and assaults into that ground, lets only a defending entrenchment take the ground's bonus, opens one gate per `ceil(wall HP / 3)` wall casualties, and after a breach drops the wall's damage reduction and lets attackers into the behind lane by the share of gates lost.

- Given a siege Quick Battle includes defender field artillery regiments (normal military units) and virtual emplaced guns  
  When any Quick Battle action resolves fire or assault  
  Then the System treats field artillery as regiments in battalion groups and emplaced pieces only as virtual gun entities; the System does not spawn virtual emplaced units that duplicate existing field artillery regiments.

- Given the crown holds provinces that can carry a fort in either chart
  When the crown opens the realm's **Defence** view
  Then each row names its fort level, the wall's guns and the ground the fight would be had on, and the province dossier's fort order is the only press that raises one — the separate walls sheet, its door and its `V` key are gone ([DR-20261120-12](dr-20261120-12)); that order dispatches the nearest idle Engineer on the same `build_fort` work the civilian panel files, and a press the order would refuse stays greyed ([DR-20261116-01](dr-20261116-01)).
