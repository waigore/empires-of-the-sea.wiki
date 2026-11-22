# Military Generals, Armies, and Regiment Economy

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Generals

Generals are **purely abstract entities**. They have no province, no map location, and are not tied to a tile. They exist as a per-faction pool of commanders. **Binding to forces** happens only through **pre-combat assignment to armies** ([military-armies](military-armies)), not through permanent map stacks.

### Count and tech-gated cap

Each Great Power has a **general cap**: the maximum (and minimum) number of generals that faction may have. The faction **always has exactly that many generals**—no more, no less. Generals are never removed from the game.

- **Initial cap:** 1. At game start, the faction has one general.
- **Growth (tech-gated):** The cap increases when the faction researches specific techs. Let `capBase = 1`. Then:
  - If `organised_regiments` is in `techUnlocked`, set `capBase = max(capBase, 2)`.
  - If `national_bureaucracy` **or** `improved_infantry_tactics` is in `techUnlocked`, set `capBase = max(capBase, 3)`.
  - If `nationalism` is in `techUnlocked`, set `capBase = max(capBase, 4)`.
  The faction’s **general cap** is `capBase`. When the cap increases (e.g. from 1 to 2), the system immediately creates additional generals so that total general count equals the new cap; new generals start at 0 medals. **Stacking:** `national_bureaucracy` and `improved_infantry_tactics` do not stack—only one of them is required for cap 3; researching both does not increase the cap further.
- **Scope:** The cap is per faction (global), not per region. The cap applies to **Great Powers only**; Minor Nations and Tribes have no general cap and no generals.

### Persistence and load reconciliation (spawn-only)

The System **persists** each Great Power's effective general cap (`Player.generalCap`) in the save file. On **load** the System reconciles each GP's `generals` roster to its effective cap:

- The effective cap is the persisted `Player.generalCap`. When a loaded save has **no** persisted cap (legacy migration), the System derives it from `techUnlocked` via the cap-stacking rules above (minimum 1).
- Reconciliation is **spawn-only**: when the roster has fewer generals than the cap, the System spawns missing generals with 0 medals until the roster size equals the cap. The System **never deletes** generals; a roster that already **exceeds** the cap is retained (above-cap rosters are tolerated, not trimmed). Cap growth is therefore monotonic.
- **Names ([DR-20261112-03](dr-20261112-03)).** Each general also carries a period name ([naming](naming) § General names), persisted beside the id and medals. A loaded save whose general carries no name is christened by the same stable arithmetic at load, so no commander is anonymous and no existing name is re-drawn. No rule reads the name.

### Assignment (pre-Combat phase)

Generals are **not** permanently assigned to provinces. **Immediately before the Combat phase begins** — after Movement and Minor Regiment Upgrade, before any land battle is resolved — the system runs **general–army binding** for every faction that will participate in land combat this phase:

- **Attacking armies:** Each **army** that moved into a hostile/neutral province (or otherwise triggers an attack engagement this turn per combat rules) must receive **one** general from that faction’s pool, chosen **at random** from generals **not already bound** to another **attacking** army this phase. Binding lasts for the **Combat phase** (all that army’s engagements in that phase). This preserves the **attack cap:** at most **one distinct attacking army** per general per Combat phase for offensive binding (equivalently: at most `general cap` simultaneous offensive army commitments when generals are available).
- **Defending armies:** For each **defending army** present in a province where a land battle will occur, the system assigns **one** general at random from generals not already bound to another **defending** army this phase **when** a general is required for that army’s side. If **no** general is available for a defending side, that side uses fallback `generalMedals` from leader combat multiplier: `>=1.25 => 4`, `>=1.20 => 3`, `>=1.15 => 2`, `>=1.10 => 1`, else `0`.

**Defender general in province:** When multiple defending armies of the same faction share a province, combat uses **one** defender medal value for the merged defender side: the **primary defending army**’s bound general (see [military-armies](military-armies)); if that army has no binding, use fallback for the side.

**Medal effects** (deployment limit, morale aura, initiative) use the **army-bound** general for each attacking army; ledger and Quick Battle rules in combat-resolution _(CT program spec; out of wiki scope)_ refer to **army** and `generalId` on each attacking side, not ad-hoc per-battle random picks after the pre-Combat binding step.

**Commitment lifetime:** Bindings for the Combat phase are **released** when the Combat phase ends. A general may be rebound in a later turn.

Assignment applies only combat modifiers; it does not place generals on the map.

### Medals

Each general has **medals** 0–4.

- **Gain:** Each time a general **wins** a battle (they commanded the winning side), they gain one medal, up to a maximum of 4. The land-battle despatch credits the gain to the commander by name and his new count ([DR-20261112-03](dr-20261112-03)).
- **Loss:** Medals never decrease. Generals are never removed.

Medal effects in combat (see [combat](combat) and combat-resolution _(CT program spec; out of wiki scope)_):

- **Deployment:** +1 regiment per general medal to the per-side deployment limit (base 10; Nationalism tech → 12). The line is the strongest regiments up to that limit and the rest are reserves that take no strength, casualties or wear ([combat](combat) § The line and the reserve; [DR-20261111-15](dr-20261111-15)).
- **Morale aura:** Regiments on that side receive a strength bonus of **5% per general medal**, up to a maximum of **20%** (at 4 medals). These values are program-level constants; ruleset-configurable morale aura is deferred to a future phase.
- **Initiative:** Army initiative uses `cavalryShare × W_cav + generalMedals × W_medal` for ordering multi-attacker chains.

Defender without an uncommitted general uses fallback medals derived from leader combat multiplier for deployment, morale, and initiative.

**Quick Battle:** General medals (deployment limit, initiative, morale aura) apply the same way in Quick Battle as in auto-resolve; see [quick-battle](quick-battle).

---

## The crown's command

The pool, its cap and its medals are read in one ledger — **THE CROWN'S
COMMAND** — opened from the army dossier's **Commanders** door (or `G`)
([DR-20261115-11](dr-20261115-11)). It is a reading, not an order: no
appointment, muster or medal moves.

| Line | Reads |
|------|-------|
| Count | `2 of 3 commanders · next: Nationalism (4)`; `4 commanders (cap 1)` above cap |
| Counsel | the fights the court would lead this turn, and which commanders answer them |
| Road | every cap rung with its study and whether it is taken |
| Commander | the name the roster christened him with, and his medals |
| Effects | `Line +2 · morale +10% · initiative +20` |
| Notes | what one medal is worth; the leader's own medals when none is free |

Every figure is the combat module's own — `deployment_limit`, `medal_aura`,
`W_medal`, `cap_for` and `fallback_medals` — so the sheet cannot name a bonus
the battle would not pay. The army dossier keeps one line naming who leads; the
medal note lives in the ledger.

### The hosts the court would lead

One gold line under the count names the fights the court's own land pass would
start this turn and how many commanders answer them
([DR-20261122-02](dr-20261122-02)). The fights are named, not only counted
([DR-20261122-22](dr-20261122-22)):

- `The court would send 2 hosts into battle — the field army at Tucapel to storm
  Cádiz and the Home Army to throw the host out of Lisbon — each led by a
  commander.`
- `The court would send 3 hosts into battle — the field army at Tucapel to storm
  Cádiz, the Home Army to throw the host out of Lisbon and the field army at
  Coimbra to storm Badajoz — its 2 commanders would lead 2, and the last host
  would fight on the leader's own 2 medals.`
- `The court would send no host into battle this turn.`

A fight is a march the land pass words as a **storm** (ground the crown does not
hold) or a **relief** (its own land holding a hostile host). A frontier advance,
a rotation home, a walk home and the seat's split start no battle, so they spend
no commander. Attackers bind before defenders, one commander per attacking army
(§ Assignment), so the first `min(hosts, commanders)` hosts are led whatever the
crown's defenders draw; the rest fight on `ArmyModifiers.fallback_medals` for
the attack side — the leader's own medals, the figure the footnote already
names. The draw is random, so the line counts hosts and commanders and never
claims which man leads which host.

Each fight is named in the words THE CROWN'S ARMY prints for that standard — the
standard by the sheet's own title (the seat by its title, a field army by the
province it stands in) and the order's own verb phrase, `to storm Cádiz`, `to
throw the host out of Lisbon` — read in the order that sheet prints its headings.
Three fights are named and the rest counted (`…, the field army at Coimbra to
storm Badajoz and 1 more …`), and two standards that would fight alike read as
one clause with the count of the one behind it, so a wide front stays one
sentence. A pass that names no fighting march prints the count-only line, and a
fight whose entry carries no standard or no order names nothing.

The reading is `MapPlayCommandPick`: `MapPlayArmyOrdersPick` — the plan THE
CROWN'S ARMY prints — narrowed to the marches that fight, against the `held` and
`fallback` figures the projection already paints. The two sheets cannot
disagree. Nothing is appointed, split, marched or awarded, and no save key
changes; the crown still presses her own order.

**The door the fights answer ([DR-20261123-06](dr-20261123-06)).** The fights are
printed on **THE CROWN'S ARMY**, where the standards they lead wear the counsel's
`▸`, so one press, **Open the army**, sits under the gold line and above the cap
road. It stands only while the reading names a fight — the count-only line
carries no press — and it opens that sheet and steps the command sheet aside, so
the crown reads one page; an army sheet already standing is left standing rather
than toggled shut. Its tooltip names the sheet it opens. Nothing is appointed,
marched or awarded, and the crown still presses her own order.

---

## Regiment Economy (Training & Upkeep)

Each regiment type has **training cost** and **food upkeep** defined in **program-level config**:

- **Training cost:** Cash + material inputs (fabric, cast iron, lumber, steel, bronze) + **one worker** consumed from the player's WorkerPool at construction time. Cavalry and artillery cost more than line infantry; late-era elites are most expensive.
- **Upkeep (food):** Per-turn food demand per regiment, consumed during the Consumption phase. Light infantry and early-era units have lower upkeep; cavalry, artillery, and late-era elites have higher upkeep.

Per-regiment values follow the same era/category progression as the tactical stats table in [military-units](military-units).

### Regiment treasury cost scale (canonical)

`buildTreasuryCost` for every regiment is defined as the Phase 5 baseline value multiplied by **100**. This scale is the source of truth for military `BuildUnitOrder` treasury validation and deduction.

| regiment_id | build_treasury_cost |
| --- | ---: |
| peasant_levies | 2000 |
| pikemen | 4000 |
| arquebusiers | 5000 |
| bowmen | 3000 |
| squires | 6000 |
| knights | 8000 |
| culverin | 8000 |
| calivermen | 7000 |
| halberdiers | 7000 |
| musketeers | 8000 |
| cossacks | 9000 |
| lancers | 10000 |
| harquebusiers | 11000 |
| horse_artillery | 11000 |
| royal_artillery | 12000 |
| skirmishers | 9000 |
| regulars | 11000 |
| grenadiers | 13000 |
| hussars | 13000 |
| cuirassiers | 15000 |
| light_artillery | 14000 |
| heavy_artillery | 16000 |
| sharpshooters | 12000 |
| rifle_infantry | 14000 |
| guards | 18000 |
| scouts | 15000 |
| carbine_cavalry | 18000 |
| field_artillery | 18000 |
| siege_guns | 22000 |

**Config source:** Regiment economy values (training cost, food upkeep) live in program-level config (`game data package/lib/src/regiment_economy.dart`) per ruleset-config _(CT program spec; out of wiki scope)_. Ruleset-configurable regiment economy is deferred to a future phase when the ruleset loader supports JSON merge.

**Implementation:** Training cost (cash, materials, worker) is applied at build time when BuildUnitOrder (military) is resolved per orders _(CT program spec; out of wiki scope)_. Food upkeep is consumed during the Consumption phase per turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § Consumption and economy-models _(CT program spec; out of wiki scope)_.

---

## Armies and movement (summary)

Persistent **armies** (containers of regiment ids, one province per army) are defined in [military-armies](military-armies). **Combat-side** “army” in battle is built from those regiments plus the **pre-bound** general for each **attacking army** and the **primary defending army**’s general for the defender side.

- **Location:** Regiments are always in a province via their army’s station. Movement orders are **per army**; all regiments in the army move together.
- **Movement into non-owned province:** Still an act of war; war declaration runs in Diplomacy before Movement. **General** commitment is expressed through pre-Combat binding to **attacking armies** (subject to cap). See [combat](combat) and movement _(CT program spec; out of wiki scope)_.

Province ids use the prefixed form and lookup rules in [world-model-identity](world-model-identity).

---

## Acceptance criteria

- Given a Great Power at game start  
  When the system initializes that faction’s generals  
  Then the system creates exactly one general for that faction (general cap 1) and sets that general’s medals to 0.

- Given a Great Power with general cap C and current general count equal to C  
  When the system applies a tech that increases that faction’s general cap according to the rules above  
  Then the system increases the cap to the new value C' and adds new generals so that the faction has exactly C' generals, each with medals in 0–4; every newly created general has 0 medals.

- Given a Great Power that does not have `organised_regiments` in `techUnlocked`  
  When the system initializes that faction’s generals  
  Then the general cap is 1 and the faction has exactly one general.

- Given a Great Power that researches `organised_regiments` and previously had general cap 1  
  When the system updates general cap from tech state  
  Then the general cap becomes 2 and the faction has exactly two generals, with the newly created general starting at 0 medals.

- Given a Great Power that has general cap 2 from `organised_regiments` and then researches either `national_bureaucracy` or `improved_infantry_tactics`  
  When the system updates general cap from tech state  
  Then the general cap becomes 3 and the faction has exactly three generals, with each newly created general starting at 0 medals.

- Given a Great Power that has general cap 3 and then researches `nationalism`  
  When the system updates general cap from tech state  
  Then the general cap becomes 4 and the faction has exactly four generals, with each newly created general starting at 0 medals.

- Given a Great Power that has general cap 3 from `national_bureaucracy` and then researches `improved_infantry_tactics` (or vice versa)  
  When the system updates general cap from tech state  
  Then the general cap remains 3; researching both techs does not increase the cap further.

- Given a Great Power with G generals at the start of the Combat phase and K distinct **attacking armies** of that faction that will enter land combat this phase, when the system runs **pre-Combat general–army binding**, then the system assigns a distinct general to each of up to min(K, G) of those armies chosen at random from the pool, and any further attacking army beyond that receives **fallback** attacker medals (leader mapping) with no `generalId` for the ledger.

- Given a defending faction whose generals are all already bound to other **defending** armies this Combat phase and leader combat multiplier `L`, when a land battle still requires defender medals for that side, then the system uses fallback defender general medals derived from `L` using this mapping: `>=1.25 => 4`, `>=1.20 => 3`, `>=1.15 => 2`, `>=1.10 => 1`, else `0`.

- Given a defending army in a province under land attack and at least one general still eligible for **defender** binding this Combat phase, when the system runs pre-Combat binding for that army, then the system assigns one such general at random to that army and uses that general’s medals (via the primary-army rule in [military-armies](military-armies) when merged) for deployment limit, initiative, and morale aura for the defender side.

- Given a general who commanded the winning side of a battle and has current medals M less than 4  
  When the system records the battle outcome  
  Then the system increases that general’s medals by 1 (to M+1).

- Given a general who commanded the winning side of a battle and has current medals 4  
  When the system records the battle outcome  
  Then the system leaves that general’s medals at 4.

- Given a general who commanded the losing side (or a stalemate / mutual annihilation where that side did not win)  
  When the system records the battle outcome  
  Then the system does not change that general’s medals.

- Given combat resolution for one engagement  
  When the system applies deployment limit and modifier rules  
  Then the system caps participating regiments per side to base (10, or 12 with Nationalism tech) + that side’s assigned general medals (or 0 if no general), and applies initiative and morale aura per [combat](combat) and combat-resolution _(CT program spec; out of wiki scope)_.

- Given a faction id that owns one or more `General` records in game state (any such faction, not only a Great Power), when the Combat phase runs multiple land battles and that faction fields multiple **attacking armies**, then the system applies the phase ledger in combat-resolution _(CT program spec; out of wiki scope)_ §3 so a general already bound to an attacking army this phase is not bound to another attacking army in the same phase; if no general remains for another attacking army, that army’s attacking side uses fallback medals only.

- Given Quick Battle is selected for a land battle, when the system builds Quick Battle input from the same `BattleContext`, pre-Combat bindings, and phase ledger as auto-resolve would use, then attacker and defender general medal inputs match the pre-Combat binding + fallback rules in combat-resolution _(CT program spec; out of wiki scope)_ §3, with the primary attacker defined as the first `BattleContext.attackers` entry.

---

## AC–scenario mapping

Each acceptance criterion above has a matching scenario file under `tool/sim_scenarios/scenarios/` for integration testing. When general state is implemented in game setup and turn resolution, scenarios may add `generalCount` (and related) assertions.

| AC summary | Scenario file |
|------------|----------------|
| Game start: one general per GP, cap 1, medals 0 | military_generals_initial_one.json |
| No organised_regiments: cap 1, exactly one general | military_generals_initial_one.json |
| Cap increase from tech: new generals created with 0 medals | military_generals_cap_increase_tech.json |
| organised_regiments → cap 2, two generals | military_generals_cap_two_organised_regiments.json |
| national_bureaucracy or improved_infantry_tactics → cap 3 | military_generals_cap_three.json |
| nationalism → cap 4 | military_generals_cap_four_nationalism.json |
| national_bureaucracy + improved_infantry_tactics: cap stays 3 (no stack) | military_generals_cap_three_no_stack.json |
| At most G attacking armies bound to distinct generals per Combat phase | military_generals_attack_cap.json (update for armies) |
| Defend with fallback when no defender general available | military_generals_defend_without_general.json |
| Defender army gets bound general when pool allows | military_generals_defender_assigned.json |
| Winning general gains +1 medal (max 4) | military_generals_medal_gain_win.json |
| Winning general at 4 medals stays at 4 | military_generals_medal_cap_four.json |
| Losing / stalemate: general medals unchanged | military_generals_medal_no_gain_loss.json |
| Combat: deployment limit and modifiers per side | military_generals_deployment_limit.json |
