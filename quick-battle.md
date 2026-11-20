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
- Terrain is the ground the battle is fought over, mapped from the province's
  (HILL/WOODS/TOWN/MARSH; § Terrain).
- Effective strength aggregates each deployed regiment's `FPN + FPM`,
  chevrons and health (DR-20261110-24).
- Regiment health and chevrons are tracked and shown on the plate
  (DR-20261110-19).
- A line fighting in the open stands on three **wings** — left, centre and
  right — and a wing that falls opens the flank beside it (§ Wings and
  collapse, DR-20261117-08).

## Battlefield layout

Quick Battle resolves regiment counts, not placed figures, so the wings are
**derived from the side's own line** when the battle opens:

- **The deal.** The deployed slice ([combat](combat) § The line and the
  reserve) is dealt between three wings: the **horse** takes the flanks,
  strongest first, alternating left then right, and the **foot and guns** hold
  the centre. A crown that fields no horse has open flanks and no wing there.
- **The reserve is dealt nowhere.** Regiments behind the deployment limit are
  not on a wing, take no casualties and add no strength, exactly as published.
- **Both sides** are dealt. In a **siege** the garrison is the exception: it
  stands on a wall, not in the open, and keeps the wall/behind split of
  [siege-mechanics](siege-mechanics) § Quick Battle lanes instead (§ Wings and
  collapse).
- Initial cohesion: 3 for both sides.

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

## Wings and collapse (DR-20261117-08)

A blow is never spread over a whole line: it falls on **one wing** of it.

- **Aiming.** **Volley fire** falls on the **fullest** wing (the mass of the
  enemy line); an **assault** or a **sortie** falls on the **thinnest** (the
  point a charge breaks). Entrench, manoeuvre and fall back strike nobody and
  name no wing. Ties fall left, then centre, then right.
- **Casualties.** The blow breaks regiments on the aimed wing alone,
  weakest-first within it, and never the reserve. A wing cannot bleed more than
  it holds: what the blow does not reach is spared with the rest of the line.
- **Break.** A wing that loses its **last regiment** has **broken**. The break
  is named once, on the blow that did it.
- **The turned flank.** The wing beside a broken one is taken in flank: a blow
  into it is **×1.2** heavier, and **×1.35** when both its neighbours are
  broken. A wing never refills from the reserve.
- **The wall is not a wing.** A siege garrison keeps its wall/behind split
  ([siege-mechanics](siege-mechanics) § Quick Battle lanes); only the besieging
  line, standing in the open, is dealt into wings, so a garrison's fire falls
  on one of them.
- **Outcome.** Wings decide **where casualties land**, never who wins: the
  outcome test still reads the surviving lines and their effective strength
  (§ Outcome and integration). A side whose wings have all broken has already
  lost its line, and says so through casualties.

## Emplaced fort artillery (virtual units)

When the battle is a **siege** (`fortLevel ≥ 1` per [siege-mechanics](siege-mechanics)), the System **injects virtual emplaced gun entities** for the **defender** only. They are **not** stored as `Unit` records on the province map; they are created when Quick Battle input is built and discarded after the battle.

- **Count:** Matches fort level (1 / 2 / 3 guns). **Stats:** Each has **HP** and **attack** and **defense** strength derived from ruleset tables and the defender’s emplaced-quality tech (Royal → Heavy → Siege) per [tech-tree-military](tech-tree-military); **+1 RNG** vs same-era heavy artillery baseline applies when resolving their fire. **Assignment:** The System auto-places them **behind the fort** in a single deterministic slot (e.g. defender `CENTER` + `SUPPORT`, or a documented “battery” attachment to that lane — exact placement is fixed in CT program specs so seeds replay identically).
- **Targeting:** Quick Battle actions that deal damage to defender combatants **may** allocate damage to these virtual guns per the technical spec (which actions hit the battery first vs front-line regiments is defined in quick-battle-resolution _(CT program spec; out of wiki scope)_).
- **Field artillery:** Attacker and defender **regiment** artillery remain normal units in battalion groups. Virtual emplaced guns **do not** duplicate them.
- **Wall lanes:** The current product derives the defender's wall/behind split, the artillery share that reaches behind the parapet, the defender's **Sortie** order and the three **gates** (with their breach) from regiment categories and fort level — see [siege-mechanics](siege-mechanics) § Quick Battle lanes and [DR-20261110-11](dr-20261110-11), [DR-20261110-27](dr-20261110-27).

**Integration:** When Quick Battle ends, if **every** virtual emplaced gun was destroyed, the combat pipeline **must** decrement province `fortLevel` by 1 (floor at 0) when applying results, regardless of whether the province flips. The Quick Battle resolver **must not** add a parallel lump-sum emplaced strength term for those same guns (no double-counting).

## Cohesion and effective strength

Each group has cohesion on a 0-3 integer scale. Current implementation uses cohesion as a multiplier.

**Cohesion is spent, never banked** ([DR-20261120-07](dr-20261120-07)): both
sides open at the ceiling of **3** (`QuickBattleTerms.COHESION_MAX`) and fight
at `cohesion / 3`. A line loses a step when a blow breaks a quarter of it at
once, when it manoeuvres while under pressure, and when it falls back; no
action ever returns a step, and a line already at 0 pays nothing more.

Current phase formula:

- Group effective strength = `Σ ((FPN + FPM) × chevronMultiplier × healthFraction × decorationMultiplier)` over the deployed regiments, `× (cohesion / 3) × laneModifier` (a citation `×1.05`, a laurel `×1.10`; [combat](combat) § Strength, [DR-20261113-04](dr-20261113-04)).
- Lane modifier is OPEN baseline for current phase behavior.
- Side effective strength = sum of group effective strengths, then action modifiers and province-level combat modifiers are applied.
- An action's published casualty share is spent as tactical weight: `casualties = ceil(share × Σ attackWeight / meanEnemyWeight)`. A stronger line breaks more of the enemy, a tougher enemy line loses fewer regiments to the same blow, and chevrons or wounds change both terms.
- Emplaced fort guns add their own emplaced type's weight (`FPN + FPM`), scaled by the share of their HP still standing. The Quick Battle path never adds the aggregate emplaced bonus on top (no double-counting).

Tactical-stat aggregation replaced the count-based formula in DR-20261110-24; reserves behind the deployment limit never count. The line and the reserve — the limit, the strongest-first selection and the reserve's immunity to casualties and wear — are defined once in [combat](combat) § The line and the reserve ([DR-20261111-15](dr-20261111-15)).

**Regiment condition on the plate (DR-20261110-19):** every action that breaks
regiments also spends health over the target's deployed survivors, so the plate
shows a `−N` damage number, a health chip per regiment (green to red), a
chevron for each experience badge, and a "mauled" count in the round despatch.
The aftermath names the worst-hit survivors and the chevrons the winning
survivors won. These are read from the battle record; the plate never recomputes
a result.

**Regiment miniatures and the named line:** every land regiment type in
[military-units](military-units) § Regiment Table stands on the plate as its
own painted miniature — a file of musketeers, a block of pikes, a rider on his
own horse, a gun of its own weight — so a formation reads as the composition it
is rather than as a row of identical figures. The set is painted on one scale
(a gun draws lower than a man, a horseman taller) and one period style, and the
faction colour is a tint over it, so both sides stay distinguishable.

The line is grouped by type, and the composition the record carries is printed
under each side's line as a nameplate, in the order its blocks stand
("2 Musketeers · Pikemen · Culverin"), so a block can be read by pointing at it.
The caption wraps to the room the plate has — fewer rows on the map overlay,
more in the tall Battle Simulator — and elides rather than run into the other
side's caption. Types, counts and condition all come from the battle record the
resolver produced (`attacker_health` / `defender_health` entries carry their
regiment type); the plate names what was fielded and never recomputes an
outcome ([combat](combat) § Strength).

**The wings on the plate.** Three chips stand over each line — left, centre,
right — inked in the side's colour, dimmed when the wing is empty and struck
through when it has broken, so a collapse is read at a glance while the despatch
says it in words (§ Wings and collapse). The chips are drawn at a size the
plate can carry: a tall plate keeps their published size, and a short one (a
handset's) draws them up to half again as large, so three still read beside a
line whose miniatures are already at their floor ([DR-20261117-14](dr-20261117-14)).

**The plate is read as the fight stands.** The plate is filled before the first
round plays, so what it opens with is the state the battle begins in: each
side's wings as they were dealt, and — in a siege — the three gates standing and
no sally made. A wings chip is struck through and a gate falls on the round that
does it, and the aftermath block then names the break, the breach and the
sorties beside the wall as it opened. An opening line never names a result the
rounds have yet to make ([DR-20261117-14](dr-20261117-14); `REQ-P5-05`,
`REQ-P5-06`).

**The plate fits the screen.** The plate is a soft overlay a court dismisses
with one tap, so the screen it is handed outranks its own furniture: the painted
field gives way on a short screen (never under a 96-point floor) rather than the
Skip and Continue doors running past the bottom edge, and a tall screen keeps
the published field unchanged ([DR-20261117-14](dr-20261117-14)).


## Turn structure and actions

Quick Battle proceeds in at most 3 rounds. In each round:

1. Determine first-acting side using combat initiative score:
   `initiative = cavalryShare * W_cav + generalMedals * W_medal`.
   Tie-break is deterministic by `factionId` lexical order.
2. First side receives **3 CP** and spends them by its plan script.
3. Second side receives **3 CP** and spends them by its plan script.
4. Resolve combat effects in initiative order, then update casualties and cohesion.

Core actions (exact numeric modifiers in technical spec):

- **Volley Fire (1 CP):** Front-line units (and eligible artillery/support) in a chosen lane fire at the opposing front-line group. Terrain and cohesion adjust hit chances and losses.
- **Defend / Entrench (1 CP):** Set a lane to a defensive stance for the round, improving defense (especially in `HILL`, `WOODS`, `TOWN`) at the cost of maneuverability.
- **Maneuver (1 CP):** Rotate `FRONT`/`SUPPORT` within a lane, or move a group between `RESERVE` and a lane. A manoeuvre while the line is **under pressure** — it has already lost a regiment — costs **one step of cohesion**; an intact line pays nothing for it, and a manoeuvre never restores a step ([DR-20261120-07](dr-20261120-07)).
- **Sortie (2 CP, defender only, siege):** Leave the wall through a gate to strike the besiegers with every regiment. The garrison is exposed for the round, so the wall no longer reduces the enemy's blows. A defending script may hold or sally.
- **Fall Back / Refuse Flank (2 CP):** Pull a front-line group back to `RESERVE` (and optionally replace it) to avoid destruction, or deliberately weaken a flank to reinforce `CENTER` or the opposite flank. This trades space and **one step of cohesion** for preservation of forces ([DR-20261120-07](dr-20261120-07)).
- **Assault / Charge (2 CP):** Launch a high-risk, high-reward attack in one lane, especially suited for cavalry or high-MVR infantry. Very strong against disrupted or badly positioned enemies; much weaker into `WOODS`, `TOWN`, or uphill `HILL`.

Players do not spend CP round by round. The player's tactical input is the
crown's **battle plan**; the resolver walks the plan's ordered action list and
spends each side's CP on it (see § The crown's plan and § The plan scripts). The
choice of plan — defend, trade space, concentrate fire or risk an assault — is
therefore made before the battle opens and holds for every battle that turn.
Skilled use of terrain, troops and timing still lets weaker forces inflict
favorable losses or occasionally win against stronger opponents.

### The crown's plan

Each crown holds exactly **one battle plan** as a standing order
([DR-20261110-33](dr-20261110-33)):

| Plan | Attacker script | Defender script (siege) | Defender script (field) |
|------|-----------------|-------------------------|--------------------------|
| `aggressive` | Maneuver, Assault | Entrench, Sortie | Entrench, Volley fire, Volley fire |
| `balanced` (default) | Volley fire, Entrench, Volley fire | Volley fire, Entrench | Volley fire, Entrench |
| `defensive` | Fall back, Volley fire | Fall back, Volley fire | Fall back, Volley fire |

- **Scope:** the plan is **per crown**, never per army, province or battle. It
  commands **every Quick Battle the human is a party to this turn** — the
  crown's attacking side and its defending side — and is never read for a rival
  court. It changes no auto-resolve, observer or third-party battle.
- **Choosing:** cycle it from **any own army's dossier** (Balanced → Aggressive →
  Defensive). The button reads "Crown battle plan: <plan>", the toast repeats it,
  and each plate prints "Your plan: <plan> · enemy: <plan>". It costs no order,
  no CP and no treasury, and may be changed any time during Orders.
- **Unknown values** are `balanced`. A scripted scenario may name a plan for
  either side (battle simulator, scripted defence, tests); that plan outranks the
  crown's plan for that battle only, and a live campaign never sets one.
- **Saved:** the plan is part of the campaign snapshot
  ([campaign-persistence](campaign-persistence)); a save without the field loads
  as `balanced`.
- **Auto mode:** while the AI holds the crown's seat ([auto-mode](auto-mode)),
  every battle the crown is party to resolves as Quick Battle on this standing
  plan with no plate raised — AFK play is never interrupted.

### The plan scripts

Every side receives **3 CP each round** and spends them by walking its plan's
ordered list from the top ([DR-20261110-34](dr-20261110-34)). It resolves each
action whose CP cost (below) it can still afford and **stops** at the first it
cannot; unspent CP never carries. Initiative decides which side walks its list
first. A sortie with no wall (a field battle) is ordinary volley fire.

### The opposing script

The side the human does not command chooses its plan deterministically, in this
order ([DR-20261110-34](dr-20261110-34)):

1. an explicit scenario plan for that side (simulator, scripted defence, tests);
2. the crown's own plan, when the human commands that side;
3. a siege garrison whose wall line has **no firearm** (`return_fire_share = 0`)
   takes `aggressive` — it sallies, because it cannot shoot over the wall;
4. a side with **any army at cavalry share ≥ 0.3** takes `aggressive`;
5. otherwise a defender is `defensive` and an attacker is `balanced`.

The automatic sally never overrules the crown: step 3 applies only to a side the
human does not command.

## Outcome and integration

The outcome reads the surviving lines, not the wings (§ Wings and collapse).
After up to 3 rounds:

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
  Then the System deals each side's deployed slice into the wings `LEFT`, `CENTER` and `RIGHT` — horse on the flanks strongest first, foot and guns in the centre, reserves in none — and sets each side's cohesion to integer `3`.

- Given Quick Battle input built in a province whose dominant ground is hills, forest, swamp, or open plains (with or without a fort)
  When the System sets the contested ground's terrain
  Then it reads `hill`, `woods`, `marsh` or `town`/`open` respectively, once when the battle opens, and both sides fight over that one ground.

- Given a side whose line holds horse and foot
  When the System resolves a blow against it
  Then the blow falls on one wing only — the fullest for a volley, the thinnest for an assault or a sortie — and every regiment on the other wings is untouched.

- Given a wing that has lost its last regiment
  When the battle's record is written
  Then the wing is named broken once, and every later blow into a wing beside it is multiplied by `1.2` (`1.35` with both neighbours broken).

- Given a siege Quick Battle (`fortLevel` ≥ 1)
  When the System builds the garrison's input
  Then the garrison holds no wings — its lanes are the wall and behind it — while the besieging line is dealt into wings like any line in the open.

- Given a Quick Battle round with attacker cavalry share `A`, defender cavalry share `D`, attacker general medals `GA`, defender general medals `GD`, and config weights `W_cav`, `W_medal`  
  When the System determines acting order  
  Then the System computes `attackerInitiative = A * W_cav + GA * W_medal` and `defenderInitiative = D * W_cav + GD * W_medal`, and the side with the higher score acts first; if scores are equal, the lower lexical `factionId` acts first.

- Given a Quick Battle group whose deployed regiments each have FPN, FPM, chevrons `0..4` and health `0..max`, and group cohesion `0..3`  
  When the System computes group effective strength  
  Then the System sums `(FPN + FPM) × chevronMultiplier × (hp / max) × decorationMultiplier` over the deployed slice, scales the total by `cohesion / 3` and the lane/province modifiers, and never uses a bare unit count.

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

- Given the human crown's battle plan is `defensive` and a rival attacks a province the crown defends  
  When the Quick Battle resolver builds the defending side's script  
  Then the defending side walks the `defensive` script (`Fall back`, `Volley fire`) even when its wall line has no firearm, and the attacking rival's plan is chosen by § The opposing script.

- Given a side has `balanced` as its plan and 3 CP in a round  
  When the resolver walks its action list  
  Then the side resolves `Volley fire`, `Entrench` and `Volley fire` in that order, none of it carries to the next round, and a card it cannot afford stops the walk.

- Given a crown sets `aggressive` and then saves the campaign  
  When the player loads that slot  
  Then the crown resumes with `aggressive`; a save written without the plan field loads as `balanced`.

- Given a side walks `Maneuver` while its line is under pressure — it has already lost a regiment — at cohesion 2  
  When the resolver resolves the manoeuvre  
  Then the side's cohesion is 1, the manoeuvre breaks no regiment, and its despatch line names the step and the cause (`cohesion -1, under pressure`); the same manoeuvre by an intact line spends nothing.

- Given a side at cohesion 2 walks `Fall back`  
  When the resolver resolves it  
  Then the side's cohesion is 1, it keeps the shelter the order buys, and its despatch line reads `cohesion -1, the line gives ground`.

- Given a side at cohesion 0 walks a stance that would cost it a step  
  When the resolver resolves it  
  Then its cohesion stays 0, the stance still lands, and no step is printed — no stance ever returns a step of cohesion.

