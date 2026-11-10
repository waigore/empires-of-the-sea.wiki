# Quick Battle (one-province tactical combat)

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Purpose and current phase scope

Quick Battle is a one-province attacker-vs-defender tactical resolver used by combat mode `quickBattle`. It must stay deterministic for a fixed seed and feed the same casualty/ownership pipeline as auto-resolve.

Current implementation scope (owner-confirmed decisions):

- One attacking side vs one defending side per battle context.
- Maximum 3 rounds.
- 2-3 Command Points (CP) per side each round.
- Initiative ordering uses the combat initiative formula.
- Terrain is one contested lane, mapped from the province's ground
  (HILL/WOODS/TOWN/MARSH); full multi-lane terrain is deferred.
- Effective strength aggregates each deployed regiment's `FPN + FPM`,
  chevrons and health (DR-20261110-24).
- Regiment health and chevrons are tracked and shown on the plate
  (DR-20261110-19).
- Multi-lane tactical deployment and full collapse model are deferred.

## Battlefield layout

Quick Battle data model supports lanes/lines, but current deployment is intentionally simplified:

- Attacker groups: `CENTER + FRONT` only.
- Defender groups: `CENTER + FRONT` only.
- Initial cohesion: 3 for both sides.

Future expansion may enable `LEFT/RIGHT/RESERVE` and richer line management.

## Terrain

The battle is fought over one lane whose terrain is read when it opens
(DR-20261110-27). There are no placed figures yet, so both sides share it.

| Province ground | Lane terrain |
|-----------------|--------------|
| Hills or mountains | `hill` (hillside) |
| Hardwood or scrub forest | `woods` |
| Swamp | `marsh` |
| Plains/desert with `fortLevel ≥ 1` | `town` (the fort rings its town) |
| Plains/desert, no fort | `open` |

- **Volley / assault** into that ground: `hill` 0.90 / 0.75, `woods` 0.75 / 0.60,
  `town` 0.70 / 0.55, `marsh` 0.90 / 0.70; `open` is 1.0. The defender shoots out
  into the approaches, so its own fire is not weakened by its cover.
- **Entrenchment** guard is multiplied by 1.2 (`hill`), 1.3 (`woods`), 1.4
  (`town`) or 0.8 (`marsh`), and the defending side alone takes the bonus.
- The province-level terrain defender multiplier in [combat](combat) still
  applies on top of these lane effects.

## Emplaced fort artillery (virtual units)

When the battle is a **siege** (`fortLevel ≥ 1` per [siege-mechanics](siege-mechanics)), the System **injects virtual emplaced gun entities** for the **defender** only. They are **not** stored as `Unit` records on the province map; they are created when Quick Battle input is built and discarded after the battle.

- **Count:** Matches fort level (1 / 2 / 3 guns). **Stats:** Each has **HP** and **attack** and **defense** strength derived from ruleset tables and the defender’s emplaced-quality tech (Royal → Heavy → Siege) per [tech-tree-military](tech-tree-military); **+1 RNG** vs same-era heavy artillery baseline applies when resolving their fire. **Assignment:** The System auto-places them **behind the fort** in a single deterministic slot (e.g. defender `CENTER` + `SUPPORT`, or a documented “battery” attachment to that lane — exact placement is fixed in CT program specs so seeds replay identically).
- **Targeting:** Quick Battle actions that deal damage to defender combatants **may** allocate damage to these virtual guns per the technical spec (which actions hit the battery first vs front-line regiments is defined in quick-battle-resolution _(CT program spec; out of wiki scope)_).
- **Field artillery:** Attacker and defender **regiment** artillery remain normal units in battalion groups. Virtual emplaced guns **do not** duplicate them.
- **Wall lanes:** The current product derives the defender's wall/behind split, the artillery share that reaches behind the parapet, the defender's **Sortie** order and the three **gates** (with their breach) from regiment categories and fort level — see [siege-mechanics](siege-mechanics) § Quick Battle lanes and [DR-20261110-11](dr-20261110-11), [DR-20261110-27](dr-20261110-27).

**Integration:** When Quick Battle ends, if **every** virtual emplaced gun was destroyed, the combat pipeline **must** decrement province `fortLevel` by 1 (floor at 0) when applying results, regardless of whether the province flips. The Quick Battle resolver **must not** add a parallel lump-sum emplaced strength term for those same guns (no double-counting).

## Cohesion and effective strength

Each group has cohesion on a 0-3 integer scale. Current implementation uses cohesion as a multiplier.

Current phase formula:

- Group effective strength = `Σ ((FPN + FPM) × chevronMultiplier × healthFraction)` over the deployed regiments, `× (cohesion / 3) × laneModifier`.
- Lane modifier is OPEN baseline for current phase behavior.
- Side effective strength = sum of group effective strengths, then action modifiers and province-level combat modifiers are applied.
- An action's published casualty share is spent as tactical weight: `casualties = ceil(share × Σ attackWeight / meanEnemyWeight)`. A stronger line breaks more of the enemy, a tougher enemy line loses fewer regiments to the same blow, and chevrons or wounds change both terms.
- Emplaced fort guns add their own emplaced type's weight (`FPN + FPM`), scaled by the share of their HP still standing. The Quick Battle path never adds the aggregate emplaced bonus on top (no double-counting).

Tactical-stat aggregation replaced the count-based formula in DR-20261110-24; reserves behind the deployment limit never count.

**Regiment condition on the plate (DR-20261110-19):** every action that breaks
regiments also spends health over the target's deployed survivors, so the plate
shows a `−N` damage number, a health chip per regiment (green to red), a
chevron for each experience badge, and a "mauled" count in the round despatch.
The aftermath names the worst-hit survivors and the chevrons the winning
survivors won. These are read from the battle record; the plate never recomputes
a result.


## Turn structure and actions

Quick Battle proceeds in at most 3 rounds. In each round:

1. Determine first-acting side using combat initiative score:
   `initiative = cavalryShare * W_cav + generalMedals * W_medal`.
   Tie-break is deterministic by `factionId` lexical order.
2. First side receives 2-3 CP and spends actions.
3. Second side receives 2-3 CP and spends actions.
4. Resolve combat effects in initiative order, then update casualties and cohesion.

Core actions (exact numeric modifiers in technical spec):

- **Volley Fire (1 CP):** Front-line units (and eligible artillery/support) in a chosen lane fire at the opposing front-line group. Terrain and cohesion adjust hit chances and losses.
- **Defend / Entrench (1 CP):** Set a lane to a defensive stance for the round, improving defense (especially in `HILL`, `WOODS`, `TOWN`) at the cost of maneuverability.
- **Maneuver (1 CP):** Rotate `FRONT`/`SUPPORT` within a lane, or move a group between `RESERVE` and a lane. Maneuvering through bad terrain or while under heavy pressure can cost cohesion.
- **Sortie (2 CP, defender only, siege):** Leave the wall through a gate to strike the besiegers with every regiment. The garrison is exposed for the round, so the wall no longer reduces the enemy's blows. A defending script may hold or sally.
- **Fall Back / Refuse Flank (2 CP):** Pull a front-line group back to `RESERVE` (and optionally replace it) to avoid destruction, or deliberately weaken a flank to reinforce `CENTER` or the opposite flank. This trades space and cohesion for preservation of forces.
- **Assault / Charge (2 CP):** Launch a high-risk, high-reward attack in one lane, especially suited for cavalry or high-MVR infantry. Very strong against disrupted or badly positioned enemies; much weaker into `WOODS`, `TOWN`, or uphill `HILL`.

Players use CP to choose when to defend, when to trade space, when to concentrate fire, and when to attempt decisive assaults. Skilled use of terrain and timing allows weaker forces to inflict favorable losses or occasionally win against stronger opponents.

## Outcome and integration

Current phase outcome does not use full lane-collapse rules. After up to 3 rounds:

- If defender has no surviving units, winner is attacker and `provinceFlips = true`.
- If attacker has no surviving units, winner is defender and `provinceFlips = false`.
- Otherwise final strength ratio decides attacker/defender hold or mutual exhaustion.

Quick Battle does **not** change the underlying combat formula for **map regiments**; it supplies structured inputs (lane-level strengths, modifiers, cohesion effects) into the resolution pipeline and receives standard outputs. **Siege Quick Battle** additionally runs the **virtual emplaced gun** model above, which replaces the aggregate emplaced defender bonus for that path only:

- Casualty lists for both sides.
- Whether the province flips to the attacker or remains with the defender (consistent with combat and siege rules).

The game then applies casualties and province ownership changes using the same world-state update logic as auto-resolve.

---

## Acceptance Criteria

- Given one Quick Battle battle context with one attacker side and one defender side  
  When the System builds Quick Battle input  
  Then the System places all attacker units in `CENTER/FRONT`, all defender units in `CENTER/FRONT`, and sets each created group cohesion to integer `3`.

- Given Quick Battle input built in a province whose dominant ground is hills, forest, swamp, or open plains (with or without a fort)
  When the System sets the contested lane's terrain
  Then it reads `hill`, `woods`, `marsh` or `town`/`open` respectively, once when the battle opens, and both sides fight over that one lane; it does not place LEFT/RIGHT/RESERVE groups.

- Given a Quick Battle round with attacker cavalry share `A`, defender cavalry share `D`, attacker general medals `GA`, defender general medals `GD`, and config weights `W_cav`, `W_medal`  
  When the System determines acting order  
  Then the System computes `attackerInitiative = A * W_cav + GA * W_medal` and `defenderInitiative = D * W_cav + GD * W_medal`, and the side with the higher score acts first; if scores are equal, the lower lexical `factionId` acts first.

- Given a Quick Battle group whose deployed regiments each have FPN, FPM, chevrons `0..4` and health `0..max`, and group cohesion `0..3`  
  When the System computes group effective strength  
  Then the System sums `(FPN + FPM) × chevronMultiplier × (hp / max)` over the deployed slice, scales the total by `cohesion / 3` and the lane/province modifiers, and never uses a bare unit count.

- Given an action with published damage share `r`, acting side weight `W`, and enemy mean deployed regiment weight `m`  
  When the System resolves the action  
  Then the System breaks `ceil(r × W / m)` enemy regiments, capped by the deployed slice, so FPN, FPM, chevrons and health decide casualties.

- Given two Quick Battle runs with the same Quick Battle seed and identical battle context, lane composition, and initial cohesion  
  When the System runs the Quick Battle resolver for both  
  Then the System produces the same battle result (ATTACKER, DEFENDER, or MUTUAL_EXHAUSTION), the same per-side casualty counts, and the same provinceFlips value in both runs.

- Given a Quick Battle has completed with a decisive attacker win and the resolver returns provinceFlips true  
  When the combat pipeline applies the Quick Battle result to the game state  
  Then the System flips province ownership to the attacker and applies casualties using the same world-state update logic as auto-resolve; given a defender hold or mutual exhaustion result, the System does not flip province ownership.

- Given a siege Quick Battle (`fortLevel` 1, 2, or 3) is initialized for a province  
  When the System builds Quick Battle input  
  Then the System includes the correct count of virtual emplaced gun entities with per-gun HP and attack/defense per [siege-mechanics](siege-mechanics), places them behind the fort in the documented lane/line slot, and does not add duplicate virtual guns for defender field artillery regiments already on the map.

- Given a siege Quick Battle is in progress and at least one virtual emplaced gun has remaining HP  
  When a Quick Battle action that can deal damage to the defender resolves  
  Then the System may reduce emplaced gun HP (or destroy guns) according to quick-battle-resolution _(CT program spec; out of wiki scope)_; destroyed guns do not contribute further offense or defense for that battle.

- Given a siege Quick Battle completes and every virtual emplaced gun was destroyed during the battle  
  When the combat pipeline applies the Quick Battle result to world state  
  Then the System sets the province `fortLevel` to `max(0, previousFortLevel - 1)` regardless of `provinceFlips` or mutual exhaustion, and applies regiment casualties and ownership per existing rules.

