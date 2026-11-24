# Diplomacy

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

## Overview

Full diplomacy system: war/peace, alliances, overture chain for Minors/Tribes, relations, Join Empire/Colony, intervention, and foreign aid. Derived from GDD 07 and Imperialism II. Province identity (e.g. order targets, overture/province context, “in that province”): [world-model-identity](world-model-identity).

---

## Rules

### Relation Model

Per faction-pair: **relation state** (AT_PEACE | AT_WAR), **relation score** (0–100), **relation level** (Hostile 0–25, Neutral 26–50, Friendly 51–75, Allied 76–100), **formal alliance** flag, **sinceTurn**, **lastInteractionTurn**. Initial: all GP–GP at peace, score 50, formal alliance false. Updated by grants, trade, war, broken treaties.

The **relation score** is a **decimal** value (fixed-point, 0.1 precision; represented as a `num`/`double`) in the inclusive range `[0.0, 100.0]`. Whole-number scores represent ordinary integer-valued relations; fractional values arise from decimal deltas (per-turn decay and additive-scaled trade-deal boosts). All **threshold comparisons** (level bands, Join Empire ≥ 51, Alliance ≥ 76, FTP, intervention probability, war-desire) operate on the **raw decimal value** with no intermediate rounding. **Save/load** round-trips the decimal. **Legacy saves** that stored an integer score are migrated on load by multiplying by `1.0` (an old score of `50` loads as `50.0`); no other field changes.

**Per-turn relation decay (Refs #3753 R9.3/R9.4):** At the **end of the Diplomacy phase** (after all relation-modifier events for the turn have resolved), every faction-pair relation that is **not** `AT_WAR` drifts **±4.0 toward the equilibrium 50** — a score below 50 increases by `4.0`, a score above 50 decreases by `4.0`, and the step is **clamped to 50** when it would otherwise cross (for example `48.0 → 50.0`, `52.0 → 50.0`). A score already at `50.0` is unchanged. **Skip-on-event:** when **any** relation-score delta event applied to that pair the **same turn** — trade-deal boost, land purchase, grant aid, war declaration, peace, alliance form/break, call-to-arms refusal, or an intervention decision (intervene/protest/doNothing) — decay is **skipped** for that pair that turn (event deltas only; no double-application). A relation **created** this turn (first contact, a newly established overture, an alliance clamp) is treated as event-modified and does **not** decay on its creation turn. `AT_WAR` pairs keep their score **frozen** at the war-declaration value and never decay. The decay magnitude is the code constant `relationDecayPerTurn = 4.0`.

- Given a non-`AT_WAR` faction-pair relation with score `40.0` that received no relation-score delta event this turn, when the Diplomacy phase ends, then the system sets the pair's score to `44.0` (`+4.0` toward 50).
- Given a non-`AT_WAR` faction-pair relation with score `80.0` that received no relation-score delta event this turn, when the Diplomacy phase ends, then the system sets the pair's score to `76.0` (`−4.0` toward 50).
- Given a non-`AT_WAR` faction-pair relation with score `48.0` that received no relation-score delta event this turn, when the Diplomacy phase ends, then the system sets the pair's score to `50.0` (clamped — the step does not cross 50).
- Given a non-`AT_WAR` faction-pair relation with score `52.0` that received no relation-score delta event this turn, when the Diplomacy phase ends, then the system sets the pair's score to `50.0` (clamped).
- Given a non-`AT_WAR` faction-pair relation with score `50.0` that received no relation-score delta event this turn, when the Diplomacy phase ends, then the system leaves the pair's score at `50.0` (no change at equilibrium).
- Given a faction-pair that received a relation-score delta event this turn (for example a Grant Aid applied to that pair), when the Diplomacy phase ends, then the system does **not** apply decay to that pair (skip-on-event; only the event delta is reflected).
- Given an `AT_WAR` faction-pair relation with score `30.0`, when the Diplomacy phase ends, then the system leaves the pair's score at `30.0` (war scores are frozen and never decay).

**Trade-deal relation boost (Refs #3753 R10):** A faction pair that completed **at least one** world-market trade deal involving **at least one Great Power** is boosted in the **next** turn's Diplomacy phase, **before** decay (so the boosted pair is event-modified and skips that turn's decay). The boost is **volume-independent** and applied **once per pair per turn**: **`+2.0`** base, plus **`+0.4`** when an **Embassy** is in effect between the parties (code constants `tradeDealRelationBoostBase`, `tradeDealRelationBoostEmbassyBonus`). The score clamps to `[0.0, 100.0]`. `AT_WAR` pairs are skipped (war scores frozen). The deals are recorded by the World Market phase (`CT program specs/world-market-resolution.md` § Step F) and consumed by the following Diplomacy phase, so the boost applies one turn after settlement. **Subsidy modifier (Refs #3753 R10):** when a percentage subsidy (R3) is in effect between the parties, **`+0.2` per subsidy percentage point** is added (code constant `tradeDealRelationBoostPerSubsidyPercent`), so a 10% subsidy adds `+2.0` (a 20% subsidy adds `+4.0`); counted once per pair.

- Given a non-`AT_WAR` pair at score `50.0` with no Embassy that completed a Great-Power trade deal the previous turn, when the Diplomacy phase resolves, then the system sets the pair's score to `52.0` and does not also apply decay to that pair this turn.
- Given a non-`AT_WAR` pair at score `50.0` with an Embassy in effect that completed a Great-Power trade deal the previous turn, when the Diplomacy phase resolves, then the system sets the pair's score to `52.4` (`+2.0` base `+0.4` Embassy).
- Given a non-`AT_WAR` pair at score `99.0` that completed a Great-Power trade deal the previous turn, when the Diplomacy phase resolves, then the system clamps the boosted score to `100.0`.
- Given a pair that completed **no** Great-Power trade deal the previous turn, when the Diplomacy phase resolves, then the system applies **no** trade-deal boost to that pair.
- Given an `AT_WAR` pair that completed a trade deal the previous turn, when the Diplomacy phase resolves, then the system applies **no** trade-deal boost (war scores frozen).

The **formal alliance** flag is a **persisted treaty state**, distinct from the informal relation **level** `Allied` (score band 76–100). A formal alliance is created **only** when an `Alliance` diplomatic order resolves (`allianceFormed`) and is cleared on `allianceBroken` (e.g. a Call to Arms refusal). The informal `Allied` level (high relation score) does **not** by itself constitute a formal alliance and must **not** grant mutual-defence obligations. Old saves without the flag default to **formal alliance false**.

While relationState is `AT_WAR` between a Great Power and any other faction, **no new overtures may be established** between that pair. Any existing overtures between that pair are **terminated when war begins** and are **not restored automatically** by later peace; the GP must rebuild the overture chain from `none` after peace — **except** the GP–GP **auto-embassy** seeded at game start (see § GP–GP Rules), which survives war and peace.

**Spy-death diplomacy penalty (Refs #3834 R8):** When a spy is killed in foreign territory during spy-resolution, apply **−8** to the relation score between spy owner and territory owner (stackable per kill). Sets `lastInteractionTurn` to the current turn, suppressing per-turn decay that same turn (skip-on-event). **The crown reads that price before it posts the spy ([DR-20261124-12](dr-20261124-12)):** the crown's eyes sheet prints, under its network and with spies or none, the chance a host's screen catches a shadow, the share of survivors it turns, and this −8 — `A host's screen catches a shadow on 5% a turn and turns a survivor on 10% — every catch costs −8 with that court.` ([civilian-units](civilian-units) § Spy (3)).

- Given a spy from GP A is killed in GP B's territory, when spy-resolution completes, then the relation score between A and B decreases by 8 and `lastInteractionTurn` is set to the current turn.

### War required for hostile actions

- **Land invasion:** A Great Power must be at `AT_WAR` with the **owner** of a foreign province (Great Power, Minor Nation, or Tribe) before a **military** move order may enter that province as an attack, or the same turn must include a valid `Declare War` diplomatic order against that owner. Order validation and movement resolution enforce this uniformly for all owner types.
- **Naval blockade:** A fleet on **Blockade** mission against a port province is a hostile act; the blockading GP must be at `AT_WAR` with the **owner** of that province (same rule as land: existing war or same-turn declaration). See [capital-and-connectivity](capital-and-connectivity) § Blockade. Other orders (e.g. espionage, trade, civilian exploration) are not defined as hostile by this rule unless specified elsewhere.

### GP–GP Rules

- **Auto-embassy at game start (Refs #3753 R1):** Every unordered Great Power pair is seeded at `OvertureStage.embassy` with `sinceTurn = 0` in **both** directions (`gpA → gpB` and `gpB → gpA`). Auto-establishment costs **no** treasury. The auto-embassy is **never revoked**, including when the pair enters `AT_WAR` or returns to peace. **NAP** and **Join Empire** stages between warring GPs are still cleared on war (downgraded to `embassy` when the pair was at NAP or Join Empire) and must be rebuilt after peace if desired. **Diplomatic Expertise** does **not** gate GP→GP Embassy.
- **Overture chain (GP→GP):** Same four-stage chain as GP→Minor/Tribe: Trade Consulate → Embassy → Non-Aggression Pact → Join Empire. Each stage is a separate **Establish Overture** order; the target GP accepts or rejects at turn resolution. **Diplomatic Expertise** tech gates Embassy (and foreign civilian work) for **Minor/Tribe** targets only — GP→GP Embassy is **not** expertise-gated in current product (`establish_overture_validator.dart`). Grant Aid / Set Subsidy on GP rows require embassy-tier overture (`hasEmbassy`), same as Minors/Tribes.
- **Declare War:** Requires AT_PEACE, **no active treaty with the target** and the pair's **treaty war lock elapsed**. While a **non-aggression pact** (the pact stage or any later rung, in either direction) or a **formal alliance** stands between the pair, `Declare War` toward that court is rejected — the treaty must be broken first (see **Breaking a pact** below). After a **Break NAP**, at least one **full turn** must pass before **either** side may `Declare War` on that pair (break on turn *T* → earliest war turn *T+1*). Sets AT_WAR; takes effect before Movement in same turn. **Treaties end on opposite sides:** a pair that enters `AT_WAR` through a **duty** path — a call-to-arms join or an intervention — never asks the gate: the honouring court's treaties with the opposite side end **the same turn** (the alliance flag drops per the war invariant, and the pact stage downgrades exactly as any war's overtures) with **no** break penalty and **no** lock stamp ([DR-20261115-19](dr-20261115-19)).
- **Peace (white peace):** Both sides must agree. Sets AT_PEACE; no border or ownership changes.
- **Alliances:** Offer/accept between GPs. An `Alliance` order **requires an active non-aggression pact** with the target — the pact is the treaty's prerequisite ([DR-20261115-19](dr-20261115-19)) — and is valid only when **no** formal alliance already exists for the pair: while `formalAlliance == true`, a further `Alliance` order toward that GP is **rejected** (no duplicate treaty), and the AI does **not** suggest `Alliance` toward a GP it already holds a formal alliance with. A successful `Alliance` order sets the pair's **formal alliance** flag (treaty), clamps score into the Allied band, and records `allianceFormed`. **Mutual defence (call to arms):** When a Great Power **declares war** on another Great Power (same Diplomacy phase resolution as declare war—including any path that applies GP–GP war before Movement, e.g. naval context is still a declared GP–GP war), each other Great Power that holds a **formal alliance** with the **declared-upon** GP **at the end of the preceding turn** (i.e. before this turn's `Alliance` orders resolve) and is **at peace** (`AT_PEACE`) with that GP, and is **not already at war** with the aggressor, receives exactly **one** call to arms per aggressor–defender pair for that turn. The informal `RelationLevel.allied` band **alone** does **not** trigger call to arms; a formal alliance is required. An alliance **formed the same turn** as the war declaration does **not** grant mutual defence for that turn. **AI** allies **join** the war (enter `AT_WAR` with the aggressor) if their relation score with the defended ally is **≥ 50**; otherwise they **refuse** — and an ally holding a **non-aggression pact with the aggressor** honours the call only from the Allied band (**≥ 76**) with the aggressor, so it does not burn the pact for a cold ally ([DR-20261115-19](dr-20261115-19)). **Human** allies: turn resolution **suspends** until the player chooses join or refuse (app UI; same blocking pattern as human overture target). **Join:** ally enters `AT_WAR` with the aggressor; subsidies between those two are cancelled like a normal war. **Refuse:** the **formal alliance is cleared** (`allianceBroken` recorded) and the **unified alliance-break penalty** (see **Breaking an alliance** below) is applied — the refuser's relation with the defended ally drops by **50** and its relation with **every other Great Power it has a relation with** drops by **10**, except the **aggressor** that triggered this call to arms (whose relation is governed by the war rules, not the alliance break). All drops clamp 0–100. **Subsidies are not** cancelled by this refusal. History records `callToArmsAccepted` / `callToArmsRefused` (and `allianceBroken` on refuse). Joining an ally's **offensive** war separately remains optional with no penalty; this rule is only for **defence** of an allied GP that was declared upon. **War invariant:** a pair can never hold `formalAlliance == true` while `AT_WAR`; any transition to `AT_WAR` (declare war, call-to-arms join, intervention) automatically clears that pair's `formalAlliance`, and saves are normalized on load so the flag is dropped for any at-war pair.
- **Breaking an alliance (voluntary or by refusal):** A Great Power may end a **formal alliance** either voluntarily via a **Break Alliance** diplomatic order or implicitly by **refusing a call to arms**. Both paths apply the same **unified penalty**: the breaker's relation with the **broken-with ally** drops by **50** and its `formalAlliance` flag for that pair is cleared; the breaker's relation with **every other Great Power for which it holds a relation at the moment the break resolves** drops by **10** (the broken-with ally is excluded from the −10 cascade; for the call-to-arms-refusal path the aggressor is also excluded). All score changes clamp 0–100 and the relation level is recomputed. An `allianceBroken` event is recorded for the broken pair (the refusal path additionally records `callToArmsRefused`). The voluntary **Break Alliance** order is valid whenever a formal alliance exists; it is **not** tech-gated and has **no** treasury cost. Because entering `AT_WAR` clears the pair's `formalAlliance` (war invariant above), a Break Alliance is in practice only offered while the pair is **at peace** — an at-war pair holds no treaty to break and the order is rejected/ignored. **The pact survives the alliance break** ([DR-20261115-19](dr-20261115-19)): the pact is the alliance's prerequisite, not its casualty, so the pair's war ban — and its own break → wait path — still govern the pair after the alliance is gone. Forming an alliance is unchanged (a separate `Alliance` order).
- **Breaking a pact (Break NAP, [DR-20261115-19](dr-20261115-19)):** A Great Power, Minor Nation or Tribe pair whose overture chain stands at the pact or any later rung may end the pact with the **Break NAP** order: instant, not tech-gated, no treasury cost, at most one per (player, target) per turn. The breaker's relation with the **former partner** drops by **20** and its relation with **every other court it holds a relation with** drops by **3** (the partner excluded from the −3 cascade); all drops clamp 0–100 and a `napBroken` event is recorded. The pact stage downgrades to the **embassy** rung in both directions (the GP auto-embassy is never revoked), so embassy-tier rights survive. **If a formal alliance stands, the break clears it too** — the alliance rides on the pact — and the larger **alliance price** applies instead of the pact's: **−50** with the partner and **−10** with every other Great Power (the Minor/Tribe web is then excluded, as the alliance rule reads). Either way the break stamps the pair's **treaty war lock**: **neither side may `Declare War` on the pair until the turn after the break** (break on turn *T* → earliest war turn *T+1*), and the stamp is a persisted relation field (`treatyBreakTurn`) that round-trips the save. A duty join or intervention (see **Declare War**) clears the treaties without a break, without a penalty and without a stamp.
- **Join Empire:** The **offer** is valid for any warm court the gates already allow — chain progress, Empire Building tech (see [tech-tree-diplomacy-civilian](tech-tree-diplomacy-civilian)), treasury, provinces, peace ([DR-20261115-19](dr-20261115-19)). **Acceptance** is the gate: the target Great Power accepts when it is **nearly defeated** (criteria below) **or** the offerer's published power score is at least **twice** the target's — standing alone is hopeless (`JOIN_EMPIRE_POWER_RATIO = 2.0`) — alongside the warmth the sheet already required (≥ 51). A human target still answers the consent prompt; an AI target answers by the same shared predicate, so player and rival absorption read one rule. Without a published power read only the near-defeat criterion answers. Acceptance removes target GP and transfers provinces.

#### Nearly defeated (GP target)

For current product, a Great Power is treated as **nearly defeated** when **both** of the following are true:

- The target currently owns **three or fewer provinces** in total (Old World + New World combined; count is based on current world state, not starting setup).
- The target **no longer controls its original capital province** (its `capitalProvinceId` in world state is not owned by that faction at the time the Join Empire overture is resolved).

When these conditions hold, other Great Powers that meet the tech and overture requirements may offer **Join Empire** to that target.

### GP–Tribe first contact

GP–Tribe pairs are **not** initialized at game start. A GP **discovers** a Tribe for first-contact only when the GP holds **non-`unknown` tile visibility into at least one province that Tribe owns** (`discoveredTribeIdsForFirstContact`). Sea-reachable colonial intel alone — which can connect Old World coasts to a still-unrevealed New World at turn 0 — does **not** count as first-contact discovery, so the herald and the persisted relation do not fire before the New World is genuinely revealed. On discovery, `applyGpTribeFirstContactRelations` persists `AT_PEACE`, score `50` (or **`60` when that crown's leader is `isabella`** — [leader-bonuses](leader-bonuses) § Bonus Table, [DR-20261113-18](dr-20261113-18)), Neutral with `sinceTurn` = current turn, and the app presents the first-contact herald once per `(gameId, tribeId)` per session (`OVL80001`). See tribe-first-contact-overlay _(CT UI spec; out of wiki scope)_.

**Per-GP parity.** Each GP makes first contact independently. For the live **human** GP, relation persistence and the once-per-session herald are applied in the app layer (`syncGpTribeFirstContact`) after turn resolution. For **AI-controlled** GPs (including every GP in observer games), first-contact relations are persisted **during turn resolution** at end-of-turn — after visibility is finalized — by `applyAiGpTribeFirstContactRelations`, using the **same** `AT_PEACE` / score `50` (or **`60` for `isabella`**) / Neutral standing and **no** herald. The human GP is skipped during turn resolution so the relation stays absent until the app enqueues its herald. First contact is irreversible: the relation persists even if visibility later decays.

**Current product.** The rival arm is `TribeContact.apply`, run from the turn close (`MapPlayTurn._finish_turn`) immediately after the fog pass has settled every chart, so the discovery reads the court's final chart of the turn and carries the resolved turn as `sinceTurn` and in the chronicle; the human arm stays `syncGpTribeFirstContact` with its once-per-session herald. A rival's contact is silent — no herald, no toast — and a record the courts have since moved is never rewritten. What follows costs no separate rule: once the relation exists the court menu weighs the overture chain against that Tribal court (`AiDiplomacyOffers`), and its Merchants buy deeds there through `purchase_land` ([DR-20261111-14](dr-20261111-14)).

The `knownDiplomaticTargetFactionIds` set (existing relations **and** non-`unknown` tile visibility) is the single source for **all** GP↔Tribe diplomatic visibility — diplomacy-panel targeting, order suggestions, and AI declare-war diplomatic targeting alike. Sea-reachable colonial intel alone does **not** add a Tribe to this set (Refs #3620, supersedes the colonial-intel discovery path of #2509/#3341): a GP cannot target an uncontacted sea-reachable Tribe with diplomatic orders. Colonial intel (sea-reachability) still drives **non-diplomatic** behaviour only — Explorer explore prioritization and AI colonial military scoring/pathfinding.

- Given a new game where the human GP has zero non-`unknown` tiles in any Tribe-owned province, when `applyGpTribeFirstContactRelations` runs, then no GP–Tribe relation is persisted and `newlyContactedTribeIds` is empty, even if a Tribe colony is sea-reachable from the GP's Old World anchors.
- Given the human GP holds non-`unknown` tile visibility into a province owned by Tribe `T`, when `applyGpTribeFirstContactRelations` runs and no GP–`T` relation exists, then the system persists `AT_PEACE`, score `50` (score `60` when that GP's leader is `isabella`), Neutral for the GP–`T` pair and includes `T` in `newlyContactedTribeIds`.
- Given an **AI-controlled** GP `G` holds non-`unknown` tile visibility into a province owned by Tribe `T` and no `G`–`T` relation exists, when the end-of-turn phase runs, then the system persists exactly one `AT_PEACE`, score `50` (score `60` when `G`'s leader is `isabella`), Neutral `G`–`T` relation with `sinceTurn` = the resolved turn and emits **no** herald.
- Given an **AI-controlled** GP `G` has only sea-reachable colonial intel toward Tribe `T` (zero non-`unknown` tiles in any `T`-owned province), when the end-of-turn phase runs, then the system persists **no** `G`–`T` relation.
- Given the **human** GP `H` holds non-`unknown` tile visibility into a province owned by Tribe `T` and no `H`–`T` relation exists, when the end-of-turn phase runs during turn resolution, then the system persists **no** `H`–`T` relation (the human relation and herald are applied later by the app layer).

### GP–Minor Rules

- **Overture chain:** Trade Consulate (cost) → Embassy (cost) → Non-Aggression Pact (free) → Join Empire (cost, relation check). Each step unlocks the next. Embassies and foreign civilian work are tech-gated by Diplomatic Expertise. **Overtures are two-way:** one player offers; the **target** faction must accept or reject. When the target is a Minor or Tribe, the accept/reject decision is applied at turn resolution by rule (e.g. Minors never refuse Consulate/Embassy; Join Empire requires Friendly/Allied relation and cost). When the target is a Great Power, that GP's controller decides: if the target is **AI**, the decision is made during the Diplomacy phase; if the target is **human**, turn resolution **blocks** until the human responds (see turn-resolution-phases _(CT program spec; out of wiki scope)_ § Blocking human input). Only when the target accepts are cost deducted and overture stage advanced. Minors never refuse Consulate/Embassy; Join Empire requires Friendly/Allied relation and a **cost in ducats** that scales with the size of the Minor/Tribe (see Configurable Values). When enacted, the Minor or Tribe is **absorbed**: all provinces, units, and fleets owned by that faction transfer to the requesting GP; the Minor/Tribe is removed from the game; overture and relation records involving that faction are removed. The GP’s treasury is reduced by the Join Empire cost.
- **Purchase land (Merchant):** The Merchant work order `purchase_land` (tile in Minor/Tribe province with resource) requires the player to have an **embassy** with that Minor/Tribe and to **not be at war** with them. See [civilian-units](civilian-units).
- **Foreign aid:** **Grant Aid** — deducts the chosen amount from the granting GP’s treasury and applies a **fixed** relation-score modifier that does **not** grow with the amount. **current product** matches the **Grant Aid** order rules under **Diplomatic Order Types** below: **positive multiple of 1,000 ducats** (minimum 1,000), enforced at validation and resolution; there is **no** percentage mode and **no** fixed menu of allowed amounts—only step/min rules. UI **defaults** (e.g. 1,000 ducats) and AI suggestions are conveniences, not an exclusive list of legal values (see **Amount parameters (current product)**). Player-facing Grant Aid copy on `DIPL20001` must not print that hidden numeric modifier (Refs #4632). **The court's sheet steps the sum ([DR-20261118-16](dr-20261118-16)):** `−` and `+` walk the gift in 1,000-ducat steps from the floor to the purse's own ceiling, and the row prints that the regard a gift earns is fixed, whatever the sum — so a crown never reads a larger gift as more leverage than the rules give it.
- **Intervention (human and AI, at war declaration — Diplomacy phase only):**
  - Trigger (embassy or investment protection): When a Great Power **declares war** on a **Minor Nation or Tribe** that currently has **at least one other GP** with an **Embassy** with that Minor/Tribe **or** **purchased land** recorded in its provinces (`purchasedTilesByTileKey` entries where the tile’s province ownerId is that Minor/Tribe), each such other GP evaluates or is offered a **one-time Intervention choice** against the aggressor **during the Diplomacy phase** (after `Declare War` is applied for that pair, before Movement). Intervention is **not** a combat-phase action.
  - Human GP with Embassy or purchased land: For each valid GP–Minor/Tribe war declaration, each human GP that:
    - is **not** the declaring GP, and
    - has an **Embassy** with that Minor/Tribe **or** has **purchased land** in any province owned by that Minor/Tribe  
    is presented an Intervention choice **once, at war declaration time** in the Diplomacy phase:
    - **Intervene (human):** The intervening GP immediately enters a war state (`AT_WAR`) with the declaring Great Power; this war state is in effect for all subsequent Movement and Combat in that turn and beyond. The Minor remains an independent faction for province ownership purposes in current product.
    - **Do Nothing (human):** The intervening GP does not change relation score or war state with the declaring Great Power at that moment, but **loses its Embassy** with the attacked Minor (all overtures with that Minor are cleared). Any existing **purchased land** in that Minor’s provinces remains recorded until normal province conquest rules apply (see province conquest rules). A court whose only claim was a deed holds no embassy to lose, so standing aside costs it nothing but the chance to fight ([DR-20261110-20](dr-20261110-20)).
    - **Diplomatic Protest (human):** The intervening GP remains at peace but applies a relation penalty with the declaring Great Power; the Minor’s diplomatic state is unchanged. Purchased land and Embassy state remain unchanged. The price is the rules' own: **−10** with the aggressor, or **−5** when the aggressor holds `propaganda` ([tech-tree-diplomacy-civilian](tech-tree-diplomacy-civilian) § Propaganda). The blocking prompt names every answer before the crown takes it — the war a join starts, that protest price, and the embassy standing aside loses ([DR-20261124-08](dr-20261124-08)).
  - AI GP with Embassy or purchased land: For each GP–Minor/Tribe war declaration:
    - Every AI-controlled GP that has an Embassy with the attacked Minor/Tribe, or has any purchased land in that Minor’s or Tribe’s provinces, independently evaluates whether to intervene against the declaring Great Power.
    - The **probability to intervene** is a monotonic function of the GP–Minor relation score; default values for current product are: relation score 0–25 → 0% chance, 26–50 → 25% chance, 51–75 → 50% chance, 76–100 → 80% chance.
    - On **AI Intervene**, the AI GP immediately enters a war state with the declaring Great Power; this war state is used for all Movement and Combat validation in that turn and subsequent turns. Embassy and overture state with the Minor remain unchanged.
    - On **AI Do Nothing**, the AI GP does not change relation or war state with the declaring Great Power but **loses its Embassy** (all overtures) with the attacked Minor/Tribe, matching the human Do Nothing outcome. Purchased land remains recorded until province conquest rules apply.
    - On **AI Protest**, the AI GP remains at peace with the declaring Great Power and applies the protest relation penalty to it; the Minor’s state, its Embassy and any purchased land are unchanged, exactly as for the human answer. A court protests when it loses the intervention trial but its relation with the victim sits in a band that could have moved it to war (26+); below that band it does nothing. The penalty is read from the **declarer’s** unlocked tech, so Propaganda softens it for AI and human declarers alike ([DR-20261110-16](dr-20261110-16)).
  - Turn timing and scope: Intervention is evaluated **once per war declaration** during the Diplomacy phase, before Movement and Combat. There are **no additional intervention prompts tied to later battles** in that war; once the war state has been updated (or not) based on Intervention choices, subsequent combats proceed with that fixed war/peace state.
  - **Current product:** [DR-20261108-06](dr-20261108-06), [DR-20261110-16](dr-20261110-16), [DR-20261110-20](dr-20261110-20). Embassy-stage overtures or a deed in the victim’s provinces are the live eligibility; a court already at war with the declarer is not offered; the AI trial is a stable hash of the turn and the three faction ids; the human answer suspends the turn; Protest is −10, or −5 when the declarer holds `propaganda`. The AI’s third answer is the relation band: protest at 26+, stand aside below it — the same trial decides join or no join, so no extra sample is drawn. **A deed is a stake, not a courtesy:** one deed keeps its holder from standing aside and floors the trial at 25%, two deeds at 50% (a floor only ever raises a warmer band), a court offered through its deed alone loses no embassy by standing aside, and the AI war planner charges a declaration −8 for every warden it would call in — deed holders counted with embassy holders, capped at −24. The court panel prints those wardens beside `Declare War`, and the offer says whether the embassy or the deeds are at stake. **The offer prices every answer ([DR-20261124-08](dr-20261124-08)):** the blocking banner reads the war a join starts, the protest's **−10** with the aggressor (**−5** when she holds Propaganda) and the embassy standing aside loses — the figures `Intervention.protest_penalty` charges, printed as the envelope because the penalty is read from the declarer's studies, which are not the crown's to read. **The holding reads on the province sheet ([DR-20261120-05](dr-20261120-05)):** the **Deeds** row prints every court that bought land there with its tiles, the stake this trial counts. It is no war gate: a march or a landing needs a declaration like any other foreign land, deed or no deed ([DR-20261124-07](dr-20261124-07)).
- **Peace:** Minors never refuse peace offers.
 - **War and overtures:** When a GP declares war on a Minor (relationState becomes `AT_WAR`), any existing overture state between that GP and that Minor (Trade Consulate, Embassy, NAP, or Join Empire) is **cleared to `none`**. While `AT_WAR`, the GP cannot establish any new overtures with that Minor; after peace, the overture chain must be rebuilt from `none` if the player wants renewed consulate/embassy status.

### GP–Tribe Rules

- **War before hostile action:** Same as Minors — see **War required for hostile actions** above (military invasion and naval blockade require `AT_WAR` or same-turn `Declare War` on the Tribe as province owner). A newly contacted Tribe at peace is therefore no invasion and no landing site, and a rival's squadron is not sent against it ([DR-20261124-07](dr-20261124-07)).
- **Overture chain:** Same as Minor but Join Empire creates a **colony** (provinces don't count toward victory; profit share and colonial government).
  - **Current product ([DR-20261114-02](dr-20261114-02), [DR-20261116-11](dr-20261116-11)):** a rival court weighs the chain with the same published stage table (`DiplomacyCatalog`) and never declares on a Tribe whose chain stands. **Its war footing decides whether it opens one:** a Great Power war (`war` or `fronts`) closes the `expansion.tribe_chain` dispatch slot, so a Tribe with no overture yet is not wanted (`at war: no new chain`), the study that would open its next link is no door the court owes, and the observer's ledger prints `colonise.tribe_chain … blocked (at war: no new chain)`. A chain the court has already opened — a Trade Consulate paid for, say — keeps its next step on the same footing, because the footing never strands a stake. A caller with no relations (`unknown`) closes nothing, and no rule outside the planner moved: every overture still passes `DiplomacyRules`.
- **Join Empire → colony (Refs #3753 R5):** When a GP resolves an `Establish Overture` at stage `Join Empire` against a **Tribe**, the Tribe does **not** leave the game and its provinces/units/fleets are **not** transferred. Instead the Tribe becomes a **colony** of that GP: a `ColonyState { tribeId, colonyOfGpId, sinceTurn }` is recorded on the `Game` (one per Tribe; re-resolution replaces the prior record), the Tribe **remains** in `tribes`, and overtures/relations with the Tribe are preserved. Only the Join Empire **cost** is deducted from the GP treasury. The colonizing GP is the Tribe's favoured trading partner while the colony stands. This differs from **GP–Minor** Join Empire, which keeps full **absorption** (province/unit/fleet transfer and faction removal). The colony relationship ends if the colonizing GP is removed from the game (currently only via **GP Join-Empire absorption** of a nearly-defeated GP): every `ColonyState` whose `colonyOfGpId` is the removed GP is dropped, so each former colony Tribe becomes **independent** again (its favoured trading partner reverts to the relation-based lookup, R7.1), and every `BoycottState` issued **by** or directed **at** the removed GP is cleared (Refs #3753 R5.5 / R6.4).
- **Purchase land (Merchant):** Same as GP–Minor: requires **embassy** with that Tribe and **not at war**.
- **Boycott (colony trade embargo) (Refs #3753 R6):** A GP that holds at least one colony (R5) may issue a **Boycott** diplomatic order against **another** Great Power. While the boycott is active, **all trade is blocked between the boycotted target GP and every Tribe that is a colony of the issuing GP** (world-market sales where the target GP buys goods a colony Tribe is selling; Merchant `purchase_land`, Grant Aid, and Set Subsidy from the target GP toward a colony Tribe). The boycott is keyed by the `(issuerGpId, targetGpId)` pair and recorded as a `BoycottState { gpId, targetGpId, sinceTurn }` on the `Game` (one active record per pair). Because a GP may hold multiple colonies, a single boycott against a target GP applies to all of the issuer's colonies; the affected Tribe set is derived from `ColonyState` at enforcement time (rather than pinned to one Tribe at order time).
  - **Subsidy cancellation on apply (R6.2):** When a Boycott is applied, any active `SubsidyState` from the **target GP** to a Tribe that is a colony of the **issuing GP** is immediately cancelled (a `subsidyCancelled` event is appended).
  - **Lifecycle (R6.4):** A boycott persists until (a) the issuer issues a **Revoke Boycott** for that pair (a `boycottRevoked` event is appended), or (b) the issuer and the target GP enter `AT_WAR` with each other — at which point the boycott is **auto-cancelled** during the same Diplomacy phase (a `boycottRevoked` event is appended) because the war rules already block trade. A boycott is one-sided (opt-in from the issuer); the target GP and colony Tribes have no accept/reject step.
  - **Current product ([DR-20261110-10](dr-20261110-10), [DR-20261115-03](dr-20261115-03)):** the R6.2 subsidy cancellation runs, and the boycotted Great Power may not set a new subsidy, send Grant Aid or sign a land deed with a colony Tribe of the issuer (the order is refused with `A boycott bars trade with that court.`). A direct ask from a colony Tribe is a deal with that court, so the boycott also lands on it as a price term. **The blocked-deal half is live:** the world-market matcher bars the pair outright, so no deal fills between the boycotted Great Power and any Tribe that is a colony of the issuer — in either direction — and both orders carry at their unfilled quantity while the next court in the tier takes the goods ([DR-20261115-03](dr-20261115-03)). The boycott is also published as price terms: the boycotted Great Power buys and sells worse on the world market (10%). **The colonies are read as a roll ([DR-20261117-02](dr-20261117-02)):** the court ledger's **COLONIES ›** door prints every colony the crown may know — the court that bought it, its capital and provinces, the subsidy it takes, and `Open to every court` or `Sealed to …` naming each court its suzerain's boycott has shut to it — with **Visit** to the colony's capital, and no order on the sheet. **The roll names the court's own chain ([DR-20261121-16](dr-20261121-16)):** one gold line under its chips names the Tribe the crown's own envoy is drawing into the empire this turn — `The court would offer the Guaraní a Trade Consulate this turn, one link toward a colony.`, the last link named as the bond that makes the colony (`… the Join Empire this turn — the bond that makes it a colony`) — or the gate that holds it (`The court's chain with the Guaraní waits on Diplomatic Expertise.` for a missing study, `The court would open no colony chain this turn — at war, its envoy waits on the front.` for a footing that shuts new chains). The reading is `AiTribeColony.best`, the same ambition the rival pass prices the `expansion.tribe_chain` slot with, asked on the crown's own purse, studies, charts and footing, so it cannot name a link the court would not sign; no envoy step, overture or colony is set by it. **The link answers to the envoy's one order ([DR-20261121-18](dr-20261121-18)):** THE COURT's sheet prints where `AiDiplomacyPlanner.decide` sends the court's one order ([DR-20261121-05](dr-20261121-05)), and the colony roll now reads that same plan, so a chain the order did not take prints the wait instead of a second promise in one turn — `The court's chain with the Guaraní waits this turn — its one order goes to England.`, or `… — its envoy gives the turn no order` when the planner weighed the turn and named nobody. The wait is the staff's own one order, never a rule that bars the press: the crown may still take the link herself, and a link the press refuses still reads the press's reason. **The chain is one tap from the press it names ([DR-20261123-05](dr-20261123-05)):** a Tribe the crown has not bought has no colony row, so the roll prints `Open the court` under the line — which opens THE COURT standing on the court the line names, and no press at all when the line names none (the at-war footing) — and signs nothing.
- Tribes react to nearby conquest (relation/trade effects).
- **Intervention:** Same **Intervention** rules as for Minors (Embassy or purchased land; Diplomacy phase when a GP declares war on the Tribe).
- **War and overtures:** If relationState becomes `AT_WAR` between a GP and a Tribe, any existing overture state between that GP and that Tribe is **cleared to `none`** and cannot be re-established while they remain at war. After peace, the GP must rebuild the overture chain from `none` if it wants to regain consulate/embassy/colony-level relations.

### Favoured trading partner (Refs #3753 R7.1)

The **favoured trading partner** of a Minor Nation or Tribe is a deterministic **lookup**, distinct from the bilateral GP–GP **Favored Trading Partner (FTP)** agreement (`establishFtp`, GP–GP only — see [world-market](world-market) § FTP). It identifies the single Great Power that the Minor/Tribe trades with preferentially:

- **Colony Tribe:** the GP recorded as `ColonyState.colonyOfGpId` (the suzerain) is the favoured partner **regardless** of any other GP's relation score, for as long as the colony stands (R5).
- **Independent Tribe or Minor Nation:** the GP with the **highest decimal relation score** with that Minor/Tribe among all Great Powers that hold a `DiplomacyRelation` with it. Ties at the relation score break deterministically by **ascending faction id**.
- **No qualifying GP:** when no Great Power holds a `DiplomacyRelation` with the Minor/Tribe (and it is not a colony), the favoured trading partner is **undefined** (`null`).

This lookup is a read-only query over `Game.colonyStates` and `Game.diplomacyRelations`; it does not itself transfer goods or treasury. The favoured trading partner (R7.1), the world-market sell-priority relation tiebreaker (R7.3, [world-market](world-market)), first right of refusal (R7.2, [world-market-first-right-of-refusal](world-market-first-right-of-refusal)), and overseas profit-share (R8) are **independent** concepts.

**Current product ([DR-20261111-11](dr-20261111-11)).** `MarketFavoured.of(minor)` is the lookup the auction reads: a colony returns its suzerain whatever the relations, an independent court returns the Great Power with the highest decimal relation (ties to the smaller faction id), and no relation leaves it undefined. Inside one integer priority tier a colony's auto-offer fills its suzerain's bid before every Consulate holder and every warmer rival — never across tiers, never over first right of refusal. An independent court keeps the R7.3 Consulate-then-relation order, because the R7.1 lookup names the same warmest buyer that order already ranks. Favour is a fill order only: the price, the pact terms and the overseas share are unchanged, and the clearing line says "as its favoured partner".

### GP AI policy for war vs. relations (Full AI only)

This policy applies only to **Phase 6 Full AI**. It does not apply to Phase 4 simple AI.

- For every candidate target faction (GP, Minor, or Tribe), Full AI computes a **war desire score** per `(gpId, targetFactionId)` each turn.
- Full AI computes an **improve-relations desire score** as `100 - warDesireScore`.
- The diplomacy planner uses these scores to prioritize `Declare War`, `Offer Peace`, and `Establish Overture`.
- Full AI keeps the existing relation gate for war declarations (high positive relations can block war declarations even if war desire is high).

#### War desire score (0..100)

`warDesireScore` is clamped to integer range `0..100`, starts at base `50`, then applies factors:

- **Relative power score (primary factor):** uses the same power formula as Great Power power score (military + province + naval):
  - `relativePower = attackerPowerScore / max(1, targetPowerScore)`
  - `relativePower >= 1.35` => `+30`
  - `0.85 <= relativePower < 1.35` => `+5`
  - `relativePower < 0.85` => `-25`
- **Relation pressure factor:**
  - relation score `>= 70` => `-40`
  - relation score `50..69` => `-20`
  - relation score `<= 25` => `+10`
- **Agenda factor:** the court's `war_bias`; `+betray_bias` (backstabber 25) while a formal alliance stands with the target — and **half the pull, rounded** under a bare non-aggression pact, so the backstabber under a pact feels the pull it acts on ([DR-20261115-19](dr-20261115-19)); and `+rival_bias` (envy 20) against the **human court** while the human's power score is at or above the court's own ([hidden-agendas](hidden-agendas) § Scoring hooks, [DR-20261111-27](dr-20261111-27)).

For **Minor/Tribe targets**, add:

- **Resource need bonus:** for each distinct target-owned resource that the GP currently has zero stockpile of, `+5`, capped at `+15`.
- **Intervention-risk penalty:** for each *other GP* with embassy on that Minor/Tribe, `-8`, capped at `-24`.
- **Invasion capacity adjustment:**
  - if GP regiment count is too low to stage invasion (`ownRegiments < max(2, targetRegiments/2 floored)`), `-20`
  - else if `ownRegiments > targetRegiments`, `+10`
  - if target requires overseas invasion (target has provinces in regions where attacker has none) and attacker has no ships, `-25`
  - if attacker is already in 2+ active wars, `-15`

#### Cooldowns (per GP-target pair)

- **War declaration cooldown:** after AI initiates `Declare War` on target, AI must wait `4` turns before re-scoring that pair for a new war declaration.
- **Improve-relations cooldown:** after AI overture accept/reject outcome for target, AI must wait `2` turns before attempting another overture-driven improve-relations action for that same pair.
- **Peace-offer cooldown:** accepting or refusing a white peace starts a pair's peace-offer clock of **3** turns (`diplomacy.peace_cooldown_turns`) — see [DR-20261109-07](dr-20261109-07). **A refusal is information, not a reset** ([DR-20261115-01](dr-20261115-01)): each refused white peace doubles the pair's next wait — 3, 6, 12, 24 — capped at `diplomacy.peace_refusal_cap` (24 turns), and the count clears when the pair makes peace or goes to war again. The court's plan renders a blocked peace candidate as `peace cooldown, refused N× (T turns)`, so the observer explains the wait. The base clock, its persistence and every legality gate are unchanged; a court that has not been refused waits exactly the published 3 turns.
- **Persistence:** both cooldown clocks and each AI court's fixed [hidden agenda](hidden-agendas) are part of the save snapshot, so a reload neither resets nor skips them ([campaign-persistence](campaign-persistence) § Snapshot contract; [DR-20261108-02](dr-20261108-02)).

#### War goals and in-war reassessment

- Before selecting `Declare War`, Full AI derives a **desired territory objective**:
  - `desiredTerritory = clamp(round(warDesireScore / 25), 1, targetProvinceCount)`
- While at war, each turn Full AI recomputes `warDesireScore` for that pair:
  - high war desire lowers `Offer Peace` preference (continue war),
  - low war desire raises `Offer Peace` preference (de-escalate / adjust down goals).
- current product stores war goals as planner output (deterministic logs and action scoring), not as a separate persistent war-goal state object.

#### Planner selection (DR-20261108-01)

- Each AI Great Power emits **at most one** diplomatic order per turn: the highest-utility legal candidate, with `Declare War` ranked above `Offer Peace`.
- `Declare War` is selected when the order is legal, the pair is off its war-declaration cooldown, the relation score is at or below the court's **relation ceiling**, and `warDesireScore >= 51`.
- **A blocked war is a break, not a stall** ([DR-20261115-19](dr-20261115-19)). When the desire warrants a declaration the rules refuse — a standing **non-aggression pact** or **formal alliance** bans it — the court's peaceful slot can carry **Break NAP** at `warDesireScore − 10` (gated at the same desire `>= 60` the alliance break uses), and when pact and alliance both stand the **single pact break** is preferred over the wasted alliance-only break (one stroke clears both). The break's own price drops the standing below the war relation ceiling, so the **next** free order is the declaration the lock had held; a break never shares its turn with the war it opens.
- The relation ceiling is `50` by default, shifted by personality and hidden agenda: warmonger `70`, peacemaker `30`.
- While at war, `warDesireScore` below the court's **peace bar** — `50` shifted by the agenda's `peace_bias` (peacemaker `65`, warmonger `40`, isolationist `55`) — makes `Offer Peace` the preferred action ([DR-20261111-27](dr-20261111-27)).
- A **war leaves a memory** ([DR-20261113-25](dr-20261113-25), [DR-20261114-01](dr-20261114-01)). **Weariness**: past `12` turns a war costs `1` desire a turn (`diplomacy.war_weariness`), so a war that takes nothing ends; a court that clearly outmatches a **Great Power** enemy never tires. **A war that takes nothing ends promptly** ([DR-20261118-27](dr-20261118-27)): past the grace, a war with **no attack on the enemy's ground** for `4` turns (`diplomacy.pointless_window`) is yielding nothing, so its desire falls `10` a turn (`diplomacy.pointless_step`) from the first quiet turn — fast enough to beat the victory press and cross the peace bar in a few turns. An attack restarts the window, and the outmatch exemption covers a war being **prosecuted**, not a stronger court standing still. **Truce**: a peace that ended an **unfought** war (under `6` turns) holds the pair `40` desire lower for `30` turns (`diplomacy.truce_turns`), so the attacker cannot re-declare at the cooldown with the desire that failed. All three terms read **every** pair — a war on a Minor Nation or Tribe is still a war the court pays for — and all lower desire, never legality.
- **A court that cannot re-arm buys out of its crown wars** ([DR-20261118-20](dr-20261118-20)). While at war with a **fellow Great Power**, on an overstretched footing (`fronts`) or with a purse under the **price of its next muster** (`army.min_treasury` plus the cheapest line its techs open), the court composes `Offer Peace` itself even while `warDesireScore` sits at or above its peace bar — a war it cannot pay for is a peace it takes while it saves for the army that can. The pair's peace-offer cooldown and the answering court's stance are unchanged, and wars on a Minor Nation or Tribe are never bought out (colonial business). And a court **honors the truce its own bought peace left**: while the pair stands inside its truce window the planner refuses the re-declaration outright ("the pair's truce holds"), so the peace lasts long enough to matter — Minor and Tribe declarations are untouched.
- The AI never resolves a decision the human must make: peace and overture offers toward the human court wait for the court UI. Declarations may target the human.
- War goals remain planner output; the planner emits `desiredTerritory` for trace and action scoring.

See [DR-20261108-01](dr-20261108-01).

#### Court proposals (DR-20261109-06)

- A rival AI proposal is **queued**, never applied: the diplomacy phase suspends and the court answers Accept or Refuse. One rival proposal may wait at a time; no other rival court queues one that turn.
- Proposals go to the **human court** only. An overture proposal is the next chain stage, but rivals offer only **cost-free** stages while their treasuries are untracked (the GP auto-embassy makes **Non-Aggression Pact** the live offer).
- An overture proposal is eligible at improve-relations desire `>= 50` (`diplomacy.improve_min_desire`), off the 2-turn improve-relations cooldown. An **alliance** proposal needs relation `>= 76`, no formal alliance, and an **active non-aggression pact** with the court ([DR-20261115-19](dr-20261115-19)); it uses the agenda's `alliance_bias`; the higher utility wins, alliance preferred on a tie.
- **Peace proposal.** While at war with the human court, a rival whose `warDesireScore` falls below the base (50) queues a **white peace** for the court's answer. Accepting ends the war for that same turn's movement and combat with no border changes; refusing changes no relation score. Either answer starts the pair's **3-turn peace-offer cooldown** (`diplomacy.peace_cooldown_turns`), so a court does not ask again every turn. See [DR-20261109-07](dr-20261109-07).
- `Declare War` outranks everything; `Offer Peace` outranks proposals while at war. Accepting runs the shared alliance/overture rules; the **proposing rival pays** and the human treasury is untouched. Refusal changes no relation score. The 2-turn cooldown starts when the human answers.
- **Trade-pact proposal.** A rival at peace, holding an embassy and standing ≥ 65 may queue a **Favoured Trading Pact** for the human court's answer; accepting runs the published pact rules, refusing changes no relation score ([DR-20261110-15](dr-20261110-15)).

See [DR-20261109-06](dr-20261109-06).

#### Peaceful offers (DR-20261110-15)

The rival court works the **whole court menu**, not only overtures and alliances. Each turn it scores every legal peaceful order against each target and emits the highest-utility one; the one-order-per-court rule of § Planner selection still holds, with `Declare War` above `Offer Peace` above every peaceful candidate.

- **Friendly acts** need improve-relations desire `>= 50` (registry `diplomacy.improve_min_desire`) and are worth the desire less what they spend: the next **overture** at full value, a **formal alliance** `+alliance_bias`, a **favoured trading pact** `−10` (need relation `>= 65`), lifting a **boycott** `−10` (need relation `>= 60`), a **subsidy** `−20` (one 5% step), **Grant Aid** `−25` (one 1,000-ducat step, only below relation 65). A pact and a subsidy also carry the agenda's `trade_bias` (isolationist `−20`), so a court that keeps to itself prices trade down ([DR-20261111-27](dr-20261111-27)).
- **A colony is bought, not stormed** ([DR-20261114-02](dr-20261114-02)). A **charted** Tribe at peace, nobody's colony, whose next envoy stage the court's purse covers, is a step the court takes even below `improve_min_desire`: the next stage is worth its improve-relations desire **+20** (**+35** for `Join Empire`). While that ambition stands — or while a chain with a charted Tribe is already open — the court declares **no war** on that Tribe, because a declaration clears the chain and a Tribe's provinces never count toward victory ([factions](factions) § Tribe). Costs, gates and the target's answer are the published ones; a court that cannot pay the first step still fights.
- **A colony one link away is studied for** ([DR-20261114-05](dr-20261114-05)). A chain with a charted Tribe is only as open as its next stage, so the court takes the study that stage needs **first** among its research candidates, from the turn the chain opens: an Embassy needs Diplomatic Expertise, and a court that never studies it leaves the chain dead at the Consulate. The rest of the research ranking is untouched, and the gate the planner aims at is the same table the rules enforce (`DiplomacyCatalog.tech_needed`).
- **The pact is a lock or a liability** ([DR-20261115-19](dr-20261115-19)). The **Non-Aggression Pact** rung is scored as a peace lock against a peer: war desire `<= 40` adds **+8** for the war ban it carries, and a court already in the declare band (desire `>= 51`) will not sign the ban away — the rung waits, unless the court wants the chain for land or deeds (the colony ambition and the deed nudge keep their worth). Breaking it before war is the planner's own act (§ Planner selection): **Break NAP** at `warDesireScore − 10`, and when pact and alliance both stand the single pact break is preferred over the alliance-only break.
- **Join Empire is priced by the answer** ([DR-20261115-19](dr-20261115-19)). The rung to a **Great Power** target is offered only when the target's answer is plausibly yes — nearly defeated, or the offerer's published power at least twice the target's — and an accept-likely rung carries **+30**; a target that would refuse burns the one order, so the rung stands down (`the crown would refuse absorption`). Minor and Tribe targets keep the published chain scoring.
- **Retaliation** is worth how far the standing has fallen: revoking a trade pact at `warDesireScore − 15` (relation `<= 35`), cancelling a subsidy and breaking a formal alliance at `desire − 20` (a break needs desire `>= 60`, and a backstabber's desire against its own ally carries `+betray_bias` 25), imposing a **boycott** at `55 − relation` (relation `<= 45`). A boycott still needs a colony and a Great Power target at peace.
- **Costs come from the rival's own ledger.** Stage costs, aid and subsidies spend the court's `PlayerEconomy`, so a rival never offers a stage it cannot pay for.
- **Fellow AI courts answer by rule.** An offer to an AI-controlled court is applied during the same Diplomacy phase and the target answers with the published test (alliance `>= 76`, pact `>= 65`, overtures by stage).
- **Human consent.** `Alliance`, `Establish Overture` and `Establish FTP` are queued as proposals for the court's answer. `Grant Aid`, `Set Subsidy`, `Cancel Subsidy`, `Boycott`, `Revoke Boycott`, `Revoke FTP`, `Break Alliance` and `Break NAP` are one-sided acts: no rule gives the target an answer, so they land at once and the chronicle records them.
- The turn trace keeps every peaceful candidate with the reason it was passed over ([DR-20261110-15](dr-20261110-15)).

#### The crown's own envoy (DR-20261121-05)

The one order a court's policy emits (§ Planner selection) is also published to the court that holds the pen. **THE COURT**'s sheet prints, in gold above the order presses, the order the court's own seat would spend this turn **on the court in view**:

- `The court's envoy would declare war on Genoa.` — the one order is bound for this court, whether a declaration, a peace, an envoy rung, a pact, a boycott, a gift or a break.
- `The court's one order goes to Genoa this turn — nothing for England.` — the order is spoken for elsewhere.
- `The court's envoy would say nothing to Venice — the standing is too warm for war.` — the gate the planner named for this court, in its own words (the war still worth waging, no quarrel to press, the standing too warm, overstretched, the pair's truce, the war cooldown, the pair's cooling peace offer, a proposal already waiting, an envoy chain with a claim). A candidate that was legal and lost the one order names no gate.

- The reading asks the same planner call the rival pass books, with the crown's own config (seed and bound temperament), its own relations and chart, and its own ledger bound into the AI book the Auto seat uses — so the advice and the crown's Auto turn cannot disagree.
- Every order kind the planner can emit has a sentence; the overture rung is said in the chain's own stage words (`Trade Consulate`, `Embassy`, `Non-Aggression Pact`, `Join Empire`) and a gift in the published `Grant Aid` step.
- It prints nothing for a court that runs no planner (`AiControl` NOOP), a session with no ledger, an observer session or a decided campaign.
- The colony roll reads this same plan, so a chain the one order did not take prints
  the wait and the court the order went to rather than a second promise
  ([DR-20261121-18](dr-20261121-18)).
- **The crown list marks the court the order is bound for
  ([DR-20261122-11](dr-20261122-11)).** The list keeps every court in contact,
  and the one the crown's own pick is bound for leads its name with the
  counsel's `▸`, so a crown reads where this turn's envoy goes without opening
  each court's page. At most one row wears it: a court gives one diplomatic
  order a turn. A court the order is spent elsewhere on, or one whose pick is
  held by a gate, keeps its plain name — the selected court's own gold line
  still says where the order went. The mark comes off the same pick the line is
  worded from, so the two cannot disagree, and it orders nothing; a court with
  no planner wears none.
- **The order list marks the press the line names
  ([DR-20261123-01](dr-20261123-01)).** The presses under the gold line are the
  list the crown reads, and the one the court's own envoy would take leads its
  label with the counsel's `▸` — `▸ Offer Embassy · 1,000 ducats`, `▸ Set
  Subsidy · 10%`, `▸ Declare War` — and, on the trade block, `TRADE TERMS ·
  ▸ court` above its own marked press. The press is matched by the order
  catalogue's own key: an overture's stage, a subsidy's percent, and a press
  that takes no argument by its kind. At most one press wears it, because a
  court gives one diplomatic order a turn. The sheet prints `▸ marks the press
  the court would take` directly under the line while a press stands, and
  nothing when none does. A gift marks none: its press is one, and its face is
  the sum the crown steps herself, so the line names the sum and the press stays
  plain. A line that names another court's order, a gate or a hold marks
  nothing.
- **The colony roll carries the door its line names
  ([DR-20261123-05](dr-20261123-05)).** The colony roll's gold line names the
  Tribe the crown's own envoy is drawing in (§ GP–Tribe Rules — Join Empire),
  and a Tribe the crown has not bought has no colony row: the chain is pressed
  on **THE COURT**'s envoy rows. So the roll prints one press under the line —
  `Open the court` — which opens THE COURT standing on the court the line names
  and sets the roll aside, and its tooltip names that court. The press stands
  only while the line names a court: the at-war footing that shuts new chains
  names none, and then no press is printed. A court the crown is not in contact
  with answers in a toast rather than in silence. The door signs, buys, boycotts
  and spends nothing — the crown presses her own row.
- It never prints the hidden relation score, the war-desire figure or a utility (§ Player-facing relation display). It is a **reading**: pressing the order is still the crown's press.

### Diplomatic Order Types

- **Declare War** — target faction; valid if AT_PEACE, **no active non-aggression pact or formal alliance with the target**, and the pair's treaty war lock elapsed (see GP–GP Rules — **Breaking a pact**).
- **Offer Peace** — target faction; valid if AT_WAR.
- **Alliance** — target GP; propose, accept, or refuse (forms a formal alliance). **Requires an active non-aggression pact** with the target ([DR-20261115-19](dr-20261115-19)).
- **Break Alliance** — target GP; valid only when a **formal alliance** currently exists with that GP. Voluntarily ends the alliance and applies the unified alliance-break penalty (see **Breaking an alliance**); **the pact survives** ([DR-20261115-19](dr-20261115-19)). Valid at peace **or** at war; not tech-gated; no treasury cost. At most one Break Alliance per (player, target GP) per turn.
- **Break NAP** — target faction (GP, Minor or Tribe); valid only when an **active non-aggression pact** stands and the pair is at peace. Instant, free, not tech-gated; −20 with the partner, −3 to every other court the breaker holds a relation with (−50/−10 instead when the break also clears a formal alliance); stamps the one-turn treaty war lock ([DR-20261115-19](dr-20261115-19)). At most one per (player, target) per turn.
- **Establish FTP / Revoke FTP** — target **Great Power**; requires an embassy and peace, no treasury cost, at most one FTP order per pair per turn; the AI court accepts at relation ≥ 65. See [world-market](world-market) § Favored Trading Partner (Current product).
- **Establish Overture** — target Minor/Tribe **or** Great Power, overture type; valid if previous step achieved and costs met. **At most one Establish Overture per (player, target faction) per turn.** The overture is a **two-way agreement**: at turn resolution the **target** accepts or rejects. For Minor/Tribe targets the decision is applied by rule during the Diplomacy phase. For GP targets: if the target is human-controlled, turn resolution suspends and the app must prompt the human and resume with the decision; if AI-controlled, the decision is made during the phase. Validation rejects any second Establish Overture order for the same target.
- **Grant Aid** — target faction, **amount**: a **positive integer** in ducats. Valid if Embassy exists, treasury ≥ amount, and other diplomacy preconditions hold. Resolves as a **one-time** transfer: treasury deduction and relation update per resolver rules.
- **Set Subsidy** — target **Minor Nation or Tribe** only (no GP→GP subsidies), **percentage** (Refs #3753 R3): a whole percent in **5-point increments from 5% to 20%** (min `kSubsidyPercentMin = 5`, max `kSubsidyPercentMax = 20`, step `kSubsidyPercentStep = 5`). Carried in the order `amount` field. Valid only if an **Embassy** exists with the target — a Trade Consulate alone is **not** sufficient (Refs #3753 R2). The percent model charges **no upfront and no per-turn treasury payment**; its effect is the world-market price discount/surcharge plus the scaled trade-deal relation boost (R10). An ongoing `SubsidyState { payerId, targetId, percent }` persists until updated, cancelled, the pair goes `AT_WAR`, or the payer loses the Embassy with that Minor/Tribe (R3.5). One active subsidy per (GP, Minor/Tribe) pair.
- **Boycott** — target **Great Power** only; valid only when the **issuing GP holds at least one colony** (a `ColonyState` with `colonyOfGpId == issuer` exists), the target is **another** Great Power **at peace** with the issuer, and **no** active boycott already exists for the `(issuer, target)` pair. Not tech-gated; no treasury cost. At most one Boycott per (issuer, target GP) per turn. See **Boycott (colony trade embargo)** below.
- **Revoke Boycott** — target **Great Power**; valid only when an **active boycott** for the `(issuer, target)` pair exists. Removes the boycott. Not tech-gated; no treasury cost. At most one Revoke Boycott per (issuer, target GP) per turn.

**Amount parameters:** **Grant Aid** uses a single integer `amount` in ducats: a **positive multiple of 1,000 ducats** (minimum 1,000). **Set Subsidy** uses `amount` as a **percentage** that must satisfy `isValidSubsidyPercent` (5–20, step 5). Validation and diplomacy resolution enforce these. Defaults in UI steppers and AI suggestions use **1,000 ducats** for Grant Aid and **5%** for Set Subsidy (`kSubsidyPercentDefault`).

**Current product ([DR-20261118-16](dr-20261118-16)).** The court's `AID` block
offers that stepper: `−` and `+` around the press, in whole 1,000-ducat steps from the
published floor up to the largest step the crown's purse covers (`Grant Aid ·
3,000 ducats`), and the press files **one** order carrying the sum it shows. The steps
stop at the floor and at the purse — the ceiling is the treasury's own whole
steps — so a step can never offer a gift the validator would refuse; the two
steps are dead at those ends, and a purse short of the floor leaves the press
dead with the validator's own sentence printed under it. A stepped sum belongs to
the court it was stepped for: opening another court starts at 1,000 ducats again, and a
redraw clamps a sum the treasury no longer covers.

**Current product ([DR-20261110-10](dr-20261110-10)).** FTP, boycotts and subsidies are live against the shop-counter market: the pact publishes crown-wide terms (imports 95%, exports 105%) for both crowns; a boycott cancels the target's subsidies to the issuer's colony Tribes and worsens the target's terms 10%; a subsidy's step lands on the commodities the subsidised court's provinces produce (imports p% dearer, exports p% cheaper, no treasury charge). War severs subsidies both ways, the pact, and boycotts in either direction. The court panel renders all three under a TRADE TERMS block, stating the rate in words and hinting every order; the ledger repeats the rate above adjusted prices. See [world-market](world-market) § Favored Trading Partner, § Subsidy price adjustment (Current product).

### Turn Sequence

Diplomacy phase runs before Movement. Declarations and peace take effect for the same turn's movement and combat.

---

## Acceptance Criteria

The following Given–When–Then criteria are testable conditions for diplomacy behaviour. Implementation: diplomacy-resolution _(CT program spec; out of wiki scope)_; phase ordering: turn-resolution-phases _(CT program spec; out of wiki scope)_.

- Given an AI Great Power at peace with the human court has improve-relations desire `>= 50` and its next overture stage is cost-free  \
  When the diplomacy phase selects its one order and no proposal already waits  \
  Then the system queues one overture proposal and suspends the phase until the human answers; no second rival proposal is queued that turn.

- Given a queued overture proposal from an AI Great Power and the human court  \
  When the human accepts it  \
  Then the system advances the overture chain in both directions using the shared rules, records `overtureEstablished`, deducts nothing from the human treasury (the proposing rival pays), and starts the pair's 2-turn improve-relations cooldown.

- Given a queued rival proposal of any kind and the human court  \
  When the human refuses it  \
  Then the system changes no relation score, records `proposalRefused`, and starts that pair's 2-turn improve-relations cooldown.

- Given a queued alliance proposal from an AI Great Power, relations at `76` or better, and no formal alliance  \
  When the human accepts it  \
  Then the system runs the shared `form_alliance` rules, setting the formal alliance flag and clamping the relation into the Allied band.

- Given a legal `Declare War`, or an `Offer Peace` while at war, and an otherwise eligible proposal  \
  When the AI court selects its one order  \
  Then `Declare War` outranks every peaceful order and `Offer Peace` outranks the proposal; proposals compete only with each other at peace, alliance winning a utility tie.

- Given a waiting rival proposal  \
  When the campaign is saved and loaded  \
  Then the proposal still waits for the human court's answer.

- Given a new game has started with at least two Great Powers  
  When the system initializes diplomatic relations at turn index 0  
  Then the system sets each unordered Great Power pair to relation state `AT_PEACE`, relation score `50`, relation level `Neutral`, and records `sinceTurn = 0` and `lastInteractionTurn = 0`.

- Given a new game has started with Great Powers, Minor Nations, and Tribes  
  When the system initializes diplomatic relations at turn index 0  
  Then the system sets diplomatic relations **only between factions in the same region**:
  - Old World: all pairs among Great Powers and Minor Nations (GP↔GP, GP↔Minor, Minor↔Minor) at `AT_PEACE`, score `50`
  - New World: all pairs among Tribes (Tribe↔Tribe) at `AT_PEACE`, score `50`
  - Cross-region pairs (GP/Minor ↔ Tribe) are **not initialized** (undiscovered/unknown)

- Given the Player is a Great Power at relation state `AT_PEACE` with a target Great Power and the current turn index is an integer `t ≥ 0`  
  When the Player issues a `Declare War` diplomatic order targeting that Great Power in the Diplomacy phase of turn `t` and the order is valid  
  Then the system changes the relation state between the two Great Powers to `AT_WAR` with `sinceTurn = t`, updates `lastInteractionTurn = t`, and uses this `AT_WAR` state for all Movement and Combat validation during turn `t`.

- Given the Player is a Great Power at relation state `AT_WAR` with a target Great Power and the current turn index is `t`  
  When both sides have accepted a peace offer between those two Great Powers in the Diplomacy phase of turn `t`  
  Then the system changes the relation state between the two Great Powers to `AT_PEACE` with `sinceTurn = t`, updates `lastInteractionTurn = t`, leaves all province ownership unchanged, and uses `AT_PEACE` for Movement and Combat validation during turn `t`.

- Given the Player controls a Great Power with a valid treasury balance in ducats as a non-negative integer and has no existing consulate or embassy with a target Minor Nation  
  When the Player issues an `Establish Overture` order for a `Consulate` with that Minor and the treasury is greater than or equal to `Consulate cost` for the active ruleset  
  Then the system deducts exactly the `Consulate cost` from the Player treasury, records a Consulate overture between the Great Power and that Minor, and unlocks the ability for the Player to offer an Embassy to that same Minor in later turns.

- Given the Player controls a Great Power that already has an Embassy with a target Minor Nation or Tribe, is not at relation state `AT_WAR` with that faction, and has a Merchant unit assigned a `purchase_land` work order targeting a tile in that Minor or Tribe province  
  When the system validates the `purchase_land` work order during turn resolution  
  Then the system accepts the work order for execution and does not reject it for missing diplomatic prerequisites.

- Given the Player controls a Great Power that holds only a Trade Consulate (no Embassy) with a target Minor Nation, is at relation state `AT_PEACE` with that Minor (Refs #3753 R2/R3)  
  When the Player issues a `Set Subsidy` order against that Minor with a percentage of `10`  
  Then the system rejects the order at validation with a reason indicating an Embassy is required, and creates no `SubsidyState` for that pair.

- Given the Player controls a Great Power that holds an Embassy with a target Minor Nation and is at relation state `AT_PEACE` with that Minor (Refs #3753 R2/R3)  
  When the Player issues a `Set Subsidy` order against that Minor with a percentage of `10` (a multiple of 5 within 5–20)  
  Then the system accepts the order at validation and records a `SubsidyState { payerId, targetId, percent: 10 }` with a `subsidySet` event; no treasury is deducted.

- Given the Player controls a Great Power and the target is **another Great Power** (Refs #3753 R3)  
  When the Player issues a `Set Subsidy` order against that Great Power  
  Then the system rejects the order at validation with a reason indicating subsidies are only available for Minor Nations and Tribes, and creates no `SubsidyState`.

- Given the Player controls a Great Power that holds an Embassy with a target Minor Nation (Refs #3753 R3)  
  When the Player issues a `Set Subsidy` order against that Minor with a percentage of `7` (not a multiple of 5) or `25` (above the maximum)  
  Then the system rejects the order at validation with a reason indicating the percentage must be 5–20 in steps of 5, and creates no `SubsidyState`.

- Given an active `SubsidyState { payerId: A, targetId: M, percent: 10 }` exists and `A` loses the Embassy with `M` (Refs #3753 R3.5)  
  When the Diplomacy phase processes ongoing subsidies  
  Then the system removes the `SubsidyState` and appends a `subsidyCancelled` event for that pair.

- Given any save containing a GP-to-GP subsidy or a legacy `amountPerTurn` (ducats/turn) subsidy (Refs #3753 R3)  
  When the save is loaded  
  Then the loaded game contains no GP→GP subsidy rows and no subsidy whose `percent` is invalid (the legacy ducat subsidies are dropped; the player re-establishes them under the percent model).

- Given the Player controls a Great Power with an Embassy with a Minor Nation or Tribe, a different Great Power has a valid `Declare War` order against that Minor or Tribe in the Diplomacy phase of turn index `t`, and war between aggressor and that Minor/Tribe is applied in that phase  
  When the system presents the Player with an Intervention choice and the Player selects **Intervene**  
  Then the system changes the relation state between the Player’s Great Power and the declaring Great Power to `AT_WAR` with `sinceTurn = t`, updates `lastInteractionTurn = t`, and uses this `AT_WAR` state for all Movement and Combat validation later in turn `t`.

- Given the same context as the previous criterion (Embassy with the Minor/Tribe under attack by another GP’s declaration in turn `t`)  
  When the system presents the Player with an Intervention choice and the Player selects **Do Nothing**  
  Then the system does not change the relation state or relation score between the Player’s Great Power and the declaring Great Power at that moment, and clears all overture state (Consulate, Embassy, NAP, Join Empire) between the Player’s Great Power and that Minor/Tribe from the game state.

- Given the same context as the previous criterion  
  When the system presents the Player with an Intervention choice and the Player selects **Diplomatic Protest**  
  Then the system leaves the relation state between the Player’s Great Power and the declaring Great Power as `AT_PEACE`, decreases the relation score with the declaring Great Power by a fixed penalty of 10 points (clamped between 0 and 100 inclusive), updates `lastInteractionTurn = t`, and does not change any overture or Embassy state with the attacked Minor/Tribe.

- Given the system controls an AI Great Power that has an Embassy with a Minor Nation or Tribe and another Great Power declares war on that Minor/Tribe in the Diplomacy phase of turn `t`  
  When the system evaluates whether that AI Great Power will intervene against the aggressor  
  Then the system computes a probability to intervene based solely on the current relation score between the AI Great Power and that Minor/Tribe, using the default mapping 0–25 → 0%, 26–50 → 25%, 51–75 → 50%, 76–100 → 80% unless overridden by a ruleset, and samples a single Bernoulli trial with that probability to decide whether to intervene (otherwise **Do Nothing**; AI does not choose **Protest** in current product).

- Given Full AI controls a Great Power and has legal diplomacy candidates against a target faction in turn `t`  
  When the AI diplomacy planner scores candidates for that `(gpId, targetFactionId)` pair  
  Then the system computes `warDesireScore` from the strength ratio and relation factors defined in `GP AI policy for war vs. relations` and computes improve-relations desire as `100 - warDesireScore`.

- Given Full AI controls a Great Power and a Minor/Tribe target has at least one target-owned resource that the GP has zero stockpile of, while no additional constraints change  
  When the AI computes `warDesireScore` for that target  
  Then the system increases war desire by `+5` per missing distinct resource up to `+15`.

- Given Full AI controls a Great Power and one or more other Great Powers have embassy overtures with a Minor/Tribe target  
  When the AI computes `warDesireScore` for war against that target  
  Then the system applies an intervention-risk penalty of `-8` per such GP up to `-24`.

- Given Full AI controls a Great Power and a `(gpId, targetFactionId)` pair has a prior AI-initiated `Declare War` event at turn `t0`  
  When the AI evaluates that same pair at turn `t` where `t - t0 < 4`  
  Then the system treats war declaration for that pair as on cooldown and does not select `Declare War` for that pair in that evaluation.

- Given Full AI controls a Great Power and a `(gpId, targetFactionId)` pair has an overture accept/reject event at turn `t0`  
  When the AI evaluates improve-relations overture actions for that pair at turn `t` where `t - t0 < 2`  
  Then the system treats overture-driven improve-relations for that pair as on cooldown and does not select those actions for that pair in that evaluation.

- Given Full AI controls a Great Power and is evaluating a legal `Declare War` candidate against target faction `X` with `targetProvinceCount >= 1`  
  When the AI computes `warDesireScore` for `X` in that turn  
  Then the system computes `desiredTerritory = clamp(round(warDesireScore / 25), 1, targetProvinceCount)` and uses that objective to bias wartime continuation/de-escalation scoring in subsequent turns.

- Given the same AI intervention context and the Bernoulli trial results in **intervene**  
  When the Diplomacy phase applies that outcome  
  Then the system changes the relation state between that AI Great Power and the declaring Great Power to `AT_WAR` with `sinceTurn = t`, updates `lastInteractionTurn = t`, and leaves Embassy and overture state between the AI Great Power and the Minor/Tribe unchanged.

- Given the same AI intervention context and the Bernoulli trial results in **do nothing**  
  When the Diplomacy phase applies that outcome  
  Then the system does not change the relation state or relation score between that AI Great Power and the declaring Great Power, and clears all overture state between that AI Great Power and that Minor/Tribe from the game state.
- Given the Player controls a Great Power with a Non-Aggression Pact overture with a target **Minor Nation**, relation score between that GP and that faction is at least 51 (Friendly or Allied), the target owns at least one province, and the Player’s treasury is at least the Join Empire cost (base cost + per-province cost × number of provinces owned by the target)  
  When the Player issues an `Establish Overture` order with overture stage `Join Empire` targeting that Minor Nation in the Diplomacy phase and the order is valid  
  Then the system deducts exactly that Join Empire cost from the Player’s treasury, transfers ownership of all provinces owned by the target to the Player’s Great Power, transfers all units and fleets owned by the target to the Player’s Great Power, removes the target Minor Nation from the game, removes all overture state and diplomacy relations involving that target, and logs the outcome with the `logic:` prefix.

- Given the Player controls Great Power `A` with a Non-Aggression Pact overture with a target **Tribe** `T`, relation score between `A` and `T` is at least 51, `T` owns at least one province, and `A`'s treasury is at least the Join Empire cost  
  When the Player issues an `Establish Overture` order with overture stage `Join Empire` targeting `T` in the Diplomacy phase and the order is valid  
  Then the system deducts exactly that Join Empire cost from `A`'s treasury, records a `ColonyState { tribeId: T, colonyOfGpId: A, sinceTurn: t }` on `Game.colonyStates`, does **not** transfer ownership of `T`'s provinces, units, or fleets, keeps `T` listed in `tribes`, and preserves all overture state and diplomacy relations involving `T`.

- Given Tribe `T` is already a colony of Great Power `A` (a `ColonyState` for `T` exists)  
  When a Tribe Join Empire overture for `T` resolves again (for the same or a different Great Power)  
  Then `Game.colonyStates` contains exactly one `ColonyState` whose `tribeId` is `T` (the prior record is replaced, not duplicated).

- Given Great Power `A` is the suzerain of colony Tribe `T` (a `ColonyState { tribeId: T, colonyOfGpId: A }` exists) and `A` is removed from the game when Great Power `B` absorbs `A` via GP Join Empire  
  When the absorption resolves  
  Then the system removes every `ColonyState` whose `colonyOfGpId` is `A` from `Game.colonyStates` (so `T` is independent again and `Game.colonyStates` contains no record for `T`), while `T` remains listed in `tribes`.

- Given Tribe `T` is a colony of Great Power `A` (a `ColonyState { tribeId: T, colonyOfGpId: A }` exists) and another Great Power `B` holds a higher decimal relation score with `T` than `A` does  
  When the favoured trading partner of `T` is resolved (R7.1)  
  Then the system returns `A` (the suzerain), regardless of `B`'s higher relation score.

- Given an independent Tribe `T` (no `ColonyState` for `T`) and Great Powers `A` and `B` hold decimal relation scores `72.0` and `68.0` respectively with `T`, and no other Great Power holds a relation with `T`  
  When the favoured trading partner of `T` is resolved (R7.1)  
  Then the system returns `A`; and given instead that `A` and `B` hold an **equal** decimal relation score with `T`, the system returns the Great Power with the smaller faction id.

- Given a Minor Nation `M` for which **no** Great Power holds a `DiplomacyRelation` (and `M` is not a colony)  
  When the favoured trading partner of `M` is resolved (R7.1)  
  Then the system returns `null` (the favoured trading partner is undefined).

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists and Great Power `A` is removed from the game by GP Join-Empire absorption  
  When the absorption resolves  
  Then the system removes from `Game.boycottStates` every record whose `gpId` is `A` and every record whose `targetGpId` is `A` (boycotts the removed GP issued or that were directed at it), leaving boycotts between other GP pairs unchanged.

- Given the Player controls a Great Power that currently has a Consulate or Embassy overture stage recorded with a target Minor Nation or Tribe and the current relation state between those two factions changes from `AT_PEACE` to `AT_WAR` in turn `t`  
  When the Diplomacy phase for turn `t` completes  
  Then the system removes any overture state between that Great Power and that Minor or Tribe so that subsequent state inspection reports `overtureStage = none` for that pair, and later peace between them does **not** restore the previous overture stage.

- Given the Player controls a Great Power at relation state `AT_WAR` with a target Minor Nation or Tribe in turn `t` and the Player has at least the Consulate or Embassy cost in treasury  
  When the Player issues an `Establish Overture` diplomatic order targeting that Minor or Tribe in the Diplomacy phase of turn `t`  
  Then the system treats that order as **invalid** for the current turn, does **not** create or advance any overture state between those factions, and does **not** deduct any overture cost from the Player’s treasury for that order.
- Given the Player controls a Great Power A and there is a target Great Power B such that B currently owns three or fewer provinces in total, B does **not** own its original capital province (its `capitalProvinceId` in world state is owned by some other faction), and A has unlocked the `empire_building` tech and is not at war with B  
  When the Player issues a `Join Empire` diplomatic order targeting B in the Diplomacy phase and all other Join Empire preconditions are satisfied  
  Then the system treats B as **nearly defeated**, accepts the `Join Empire` order as valid, and resolves it per the Join Empire rules (absorbing B’s remaining provinces, units, and fleets into A and removing B from the game).

- Given the Player controls a Great Power and has already submitted one `Establish Overture` diplomatic order targeting a Minor Nation or Tribe in the current turn  
  When the Player submits a second `Establish Overture` order targeting the same Minor or Tribe in the same turn  
  Then the system rejects the second order at validation (e.g. reason: already have an Establish Overture order for this faction this turn) and does **not** apply it at resolution.

- Given a Great Power has submitted an `Establish Overture` order targeting a Minor Nation or Tribe and preconditions (previous stage, cost, not at war) are met at resolution  
  When the Diplomacy phase processes that overture  
  Then the system applies the target’s accept/reject decision per rules (e.g. Minor/Tribe accept Consulate/Embassy/NAP by rule); only when the decision is **accept** does the system deduct cost and advance overture stage.

- Given a Great Power has submitted an `Establish Overture` order whose **target is a human-controlled Great Power** and preconditions are met at resolution  
  When the Diplomacy phase reaches that overture  
  Then the system does **not** apply it immediately; it suspends turn resolution and returns a **pending overture decision** for that target. The app must prompt the human target to accept or reject; when the app supplies the decision and resumes resolution, the system applies the decision (deduct cost and advance stage if accept, else leave state unchanged) and continues the turn.

- Given Great Powers A and B are at peace with relation score ≥ 76 (`RelationLevel.allied`) but **no** formal alliance at the end of turn `t−1`  
  When another Great Power declares war on B during the Diplomacy phase of turn `t`  
  Then the system does **not** add a pending Call to Arms for A and does **not** change A's war state with the aggressor.

- Given Great Powers A and B are at peace with a **formal alliance** at the end of turn `t−1`  
  When another Great Power declares war on B during the Diplomacy phase of turn `t`  
  Then the system adds exactly one pending Call to Arms for A when A is human, or resolves A's join/refuse by the AI score rule when A is AI.

- Given Great Power A holds a formal alliance with Great Power B and A **refuses** a Call to Arms (defending B against aggressor D) in turn `t`  
  When the Diplomacy phase completes  
  Then the system clears the A–B formal alliance flag, records an `allianceBroken` event for the A–B pair, subtracts 50 from A's relation with B (clamped 0–100), subtracts 10 from A's relation with every other Great Power for which A holds a relation **except** B and the aggressor D (each clamped 0–100), and leaves A's relation with D unchanged by this rule.

- Given Great Powers A and B hold a **formal alliance** (`formalAlliance = true`) and A issues a `Break Alliance` diplomatic order targeting B in the Diplomacy phase of turn `t`  
  When the Diplomacy phase resolves the order  
  Then the system sets `formalAlliance = false` for the A–B pair, records an `allianceBroken` event for that pair, subtracts 50 from A's relation with B (clamped 0–100), and subtracts 10 from A's relation with every other Great Power for which A holds a relation at the time of the break, excluding B (each clamped 0–100).

- Given Great Powers A and B do **not** hold a formal alliance (`formalAlliance = false`) and A issues a `Break Alliance` diplomatic order targeting B  
  When the order is validated  
  Then the system rejects the order with a reason indicating there is no formal alliance to break, does not change any relation score, and does not record an `allianceBroken` event.

- Given Great Powers A and B hold a **formal alliance** (`formalAlliance = true`) at peace  
  When the A–B pair transitions to `AT_WAR` by any path (declare war, call-to-arms join, or intervention)  
  Then the system sets `formalAlliance = false` for the A–B pair (the war invariant — `formalAlliance == true` while `AT_WAR` is never permitted).

- Given a save file persists a DiplomacyRelation with `state = atWar` and `formalAlliance = true` (an invalid legacy state)  
  When the system loads that relation via `DiplomacyRelation.fromJson`  
  Then the system normalizes the loaded relation to `formalAlliance = false` while leaving `state = atWar` unchanged.

- Given Great Powers A and B are `AT_WAR` (so the war invariant has cleared any `formalAlliance`) and A issues a `Break Alliance` diplomatic order targeting B  
  When the order is validated and the Diplomacy phase resolves it  
  Then the system rejects/ignores the order with a reason indicating there is no formal alliance to break, does not change any relation score, and does not record an `allianceBroken` event.

- Given Great Powers A and B hold a **formal alliance** (`formalAlliance = true`) at peace and A issues an `Alliance` diplomatic order targeting B  
  When the order is validated  
  Then the system rejects the order with a reason indicating a formal alliance already exists, does not change any relation score, and does not record an `allianceFormed` event.

- Given AI-controlled Great Power A and Great Power B hold a **formal alliance** (`formalAlliance = true`) at peace  
  When `suggestDiplomaticOrders` runs for A  
  Then the suggestion list contains **no** `Alliance` order targeting B (the AI does not propose a duplicate treaty).

- Given Great Power A holds a colony (a `ColonyState` with `colonyOfGpId == A` exists), Great Power B is another GP at peace with A, and no boycott for the `(A, B)` pair exists  
  When A issues a `Boycott` diplomatic order targeting B and the Diplomacy phase resolves it  
  Then the system records exactly one `BoycottState { gpId: A, targetGpId: B, sinceTurn: t }` on `Game.boycottStates` and appends a `boycottSet` event for the `(A, B)` pair.

- Given Great Power A holds **no** colony (no `ColonyState` with `colonyOfGpId == A`)  
  When A issues a `Boycott` diplomatic order targeting Great Power B  
  Then the system rejects the order at validation with a reason indicating a colony is required, and records no `BoycottState`.

- Given Great Power A holds a colony and is **at war** with Great Power B (relation state `AT_WAR`)  
  When A issues a `Boycott` diplomatic order targeting B  
  Then the system rejects the order at validation with a reason indicating the pair must be at peace, and records no `BoycottState`.

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists and Great Power B has an active `SubsidyState { payerId: B, targetId: T }` where Tribe `T` is a colony of A  
  When A issues a `Boycott` order targeting B and the Diplomacy phase resolves it (or the boycott is already applied this same phase)  
  Then the system removes that `SubsidyState` and appends a `subsidyCancelled` event for the `(B, T)` pair.

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists  
  When A issues a `Revoke Boycott` diplomatic order targeting B and the Diplomacy phase resolves it  
  Then the system removes the `(A, B)` `BoycottState` and appends a `boycottRevoked` event for that pair.

- Given there is **no** active boycott for the `(A, B)` pair  
  When A issues a `Revoke Boycott` diplomatic order targeting B  
  Then the system rejects the order at validation with a reason indicating there is no active boycott to revoke, and changes no `BoycottState`.

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists at the start of turn `t` and A and B enter `AT_WAR` during turn `t`  
  When the Diplomacy phase of turn `t` completes  
  Then the system removes the `(A, B)` `BoycottState` (auto-cancelled by war) and appends a `boycottRevoked` event for that pair.

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists, Tribe `T` is a colony of A (`ColonyState { tribeId: T, colonyOfGpId: A }`), `T` submits a world-market offer for commodity `C`, and B submits a world-market bid for `C` at the same integer priority tier  
  When the World Market phase (phase 13) matches deals  
  Then the system emits no `FilledDeal` between seller `T` and buyer `B` for `C` (the boycott blocks all trade between B and A's colony Tribes) and both the `T` offer and the `B` bid carry forward at their unfilled quantity.

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists, Tribe `T` is a colony of A, B submits a world-market offer for commodity `C`, and `T` submits a world-market bid for `C` at the same integer priority tier  
  When the World Market phase matches deals  
  Then the system emits no `FilledDeal` between seller `B` and buyer `T` for `C` (the block is bidirectional between B and A's colony Tribes).

- Given an active boycott `BoycottState { gpId: A, targetGpId: B }` exists, Tribe `T` is a colony of A, and a third Great Power `D` that holds no boycott against B submits a world-market bid for commodity `C` that `T` offers  
  When the World Market phase matches deals  
  Then the system still emits a `FilledDeal` between seller `T` and buyer `D` for `C` (the boycott blocks only trade involving the boycotted Great Power B, not trade between A's colony Tribes and other GPs).

- Given the `Game` holds no `BoycottState`  
  When the World Market phase matches deals  
  Then the system applies no boycott exclusion and deal matching is identical to the pre-boycott behavior for the same offers and bids.

- Given Great Powers A and B have **no** formal alliance at the start of turn `t` and A issues an `Alliance` order targeting B in turn `t`  
  When another Great Power declares war on B in the same Diplomacy phase of turn `t`  
  Then the system forms the A–B formal alliance but does **not** add a Call to Arms for A for that same-turn war.

- **Relation thresholds and config:** Relation level (Hostile, Neutral, Friendly, Allied) is derived from relation score using the thresholds in Configurable Values; the table in this document is the source of truth for default values; ruleset overrides apply when specified.
- **Implementation:** Order validation and resolution flow: diplomacy-resolution _(CT program spec; out of wiki scope)_. Phase order: turn-resolution-phases _(CT program spec; out of wiki scope)_.

- Given a legacy save file in which a faction-pair relation stored its score as the integer `50`  
  When the system loads that save  
  Then the system represents that pair's relation score as the decimal `50.0` (integer × 1.0) and uses that decimal value directly in all subsequent threshold comparisons.

- Given a faction-pair relation whose decimal score is `73.5`  
  When the system serializes that relation to a save and loads it back  
  Then the restored relation score equals `73.5` exactly (decimal round-trip, no rounding).

- Given a faction-pair relation whose decimal score is `50.6`  
  When the system derives the relation level from the score  
  Then the system derives `Friendly` (because `50.6` is strictly above the Neutral band maximum of `50`), with no rounding of the score to `51`.

- Given the user views the diplomacy panel for a discovered faction with a diplomatic relation  
  When the panel displays the current relation  
  Then the system shows the **one-word relation state** drawn from the 10-word ladder keyed by the relation-meter step (see § Player-facing relation display — for example a score of `22.4` is step 3 → `Distrustful`), renders the 10-step gradient meter with its indicator on that step, and does **not** display the numeric relation score.

- Given a relation score of `22.4`  
  When the system derives the 10-step relation meter step via `relationScoreToMeterStep`  
  Then the system returns step `3` (the band `[20, 30)` per the 10-step relation meter table).

- Given a relation score of exactly `10`  
  When the system derives the 10-step relation meter step  
  Then the system returns step `2`, because each band is half-open `[low, high)` and the boundary value maps to the higher step (a score of `9.9` returns step `1`).

- Given a relation score of exactly `100`  
  When the system derives the 10-step relation meter step  
  Then the system returns step `10`, because the final band `[90, 100]` is fully closed and includes the maximum score (a score of `90` also returns step `10`, and a score of `0` returns step `1`).

- Given a relation score outside the valid range (for example `-5` or `105`)  
  When the system derives the 10-step relation meter step  
  Then the system clamps the score to `[0, 100]` first and returns step `1` for values below `0` and step `10` for values above `100`.

- Given the user views the diplomacy panel and the list includes at least one other Great Power  
  When the panel displays each Great Power row  
  Then the system derives that GP’s strength from the Great Power power score formula (province count, regiment strength, ship count with default weights) and presents it as a **relative power line** comparing the GP to the human player. The presentation (signed percentage, tier word, red/green semantic, placement) is defined by diplomacy-panel _(CT UI spec; out of wiki scope)_ § Relative power line: a GP stronger than the human player is shown in **red**, a GP at or below the human player in **green**. The underlying power score formula here remains authoritative; the tier buckets are a display-only refinement and do not feed war-desire logic. **current product:** the line ships on the court panel's Great Power rows with the bands in § Great Power power score ([DR-20261111-03](dr-20261111-03)).

## Configurable Values

| Parameter | Default | Notes |
|---|---|---|
| Initial GP–GP relation score | 50 | |
| Hostile threshold | 0–25 | |
| Neutral threshold | 26–50 | |
| Friendly threshold | 51–75 | |
| Allied threshold | 76–100 | |
| Consulate cost | 500 ducats | |
| Embassy cost | 1,000 ducats | |
| Join Empire base cost | 5,000 ducats | One-time cost when enacting Join Empire. |
| Join Empire per-province cost | 2,000 ducats | Added for each province owned by the target Minor/Tribe. Total cost = base + (province count × per-province). |
| Alliance break penalty (broken-with ally) | 50 | Subtracted from the breaker's relation with the broken-with ally on any alliance break (voluntary `Break Alliance` or call-to-arms refusal); alliance flag cleared. |
| Alliance break penalty (every other GP) | 10 | Subtracted from the breaker's relation with every other Great Power it has a relation with on any alliance break (excludes the broken-with ally; for refusal also excludes the aggressor). |
| Call to arms AI join threshold | 50 | AI ally joins the war if relation score with the defended ally is ≥ this value. |
| Full AI war declaration cooldown (per GP-target pair) | 4 turns | Applies to AI-initiated `Declare War` re-attempts. |
| Full AI improve-relations cooldown (per GP-target pair) | 2 turns | Applies to AI overture-driven relation improvement retries. |

### Player-facing relation display

The **relation score** (0–100) is a **hidden variable**: it is not shown to the player in the diplomacy UI. Validation and game logic continue to use the internal score and relation level (Hostile/Neutral/Friendly/Allied) per the thresholds above.

The diplomacy panel shows instead a **one-word relation state** drawn from the 10-word ladder keyed by the relation-meter step (§ 10-step relation meter). `relationScoreToDisplayLabel(score)` returns `relationMeterStepLabel(relationScoreToMeterStep(score))` — i.e. the word for the step the hidden score falls in (Refs #3753 R13.6). The legacy 4-band table is superseded by this decimal-aware 10-band ladder. Game logic (e.g. Join Empire ≥ 51, Alliance ≥ 76) uses the internal score and level; only the displayed label and meter use these bands.

#### 10-step relation meter

For the diplomacy panel and detail screen, the hidden relation score additionally maps to a **10-step meter** (Refs #3753 R13). The score range `[0, 100]` is divided into **10 equal half-open bands** `[low, high)`; each boundary value maps to the **higher** step, and the final step is fully closed so the maximum score `100` is included:

| Step | Score band | Ladder label |
|------|------------|--------------|
| 1 | `[0, 10)` | Hostile |
| 2 | `[10, 20)` | Antagonistic |
| 3 | `[20, 30)` | Distrustful |
| 4 | `[30, 40)` | Unfriendly |
| 5 | `[40, 50)` | Wary |
| 6 | `[50, 60)` | Neutral |
| 7 | `[60, 70)` | Cordial |
| 8 | `[70, 80)` | Amicable |
| 9 | `[80, 90)` | Friendly |
| 10 | `[90, 100]` | Devoted |

The step is derived by `relationScoreToMeterStep(score)` (`CT/`diplomacy``), operating on the **raw** score with no intermediate rounding; the score is first clamped to `[0, 100]`, so a value below `0` maps to step 1 and a value above `100` maps to step 10. The numeric step boundaries above are fixed by this rule. The **per-step label ladder** (10 distinct words, ordered hostile → friendly) is returned by `relationMeterStepLabel(step)` and drives `relationScoreToDisplayLabel`. The red→green gradient **colors** for the meter (and the matching word color) are a UI concern documented in relation-meter _(CT UI spec; out of wiki scope)_; the meter and ladder are delivered on the diplomacy panel row and detail screen (Refs #3753 R13).

**A warmth gate stands on the meter ([DR-20261119-13](dr-20261119-13)).** The rules' gates are hidden scores — the alliance offer and the last overture rung open at `51`, and an alliance is answered at `76` — and each sits inside one of the meter's ten bands, so `50` and `51` both read `Neutral` while the row is shut at one and open at the other. The sheet never names a band word for a gate. A refusal under either gate prints the gate's **distance up the meter** in whole steps instead — `The court is not warm enough for an alliance — the gate stands one step up the meter.` or, where the gate already lies in the step the court stands in, `Join Empire needs a warmer court than this one — the gate stands inside this court's own step of the meter.` — and the last rung's row carries the same clause under its own hint before the press. The gate is the rule's number and the step is the meter's own geometry, so no word contradicts the sheet, and the numeric score stays hidden.

### Great Power power score

An **absolute power score** is computed for each Great Power for display on the diplomacy panel. It reflects territorial, land, and naval strength.

- **Formula:** `powerScore = provinceCount × W_province + round(regimentStrength) × W_regiment + shipCount × W_ship`
- **Definitions:** `provinceCount` = number of provinces owned by that GP (Old + New World). `regimentStrength` = same aggregation as military-strength _(CT program spec; out of wiki scope)_ (FPN+FPM, era downgrade, medal multiplier). `shipCount` = total number of ships (sum of `shipTypeIds.length` over all fleets owned by that GP).
- **Default weights:** W_province = 10, W_regiment = 1, W_ship = 5. So one province = 10, one point of army strength = 1, one ship = 5.
- **Display:** The diplomacy panel shows this score for each GP. If the GP’s score is **higher** than the human player’s score, the value is shown in **red**; otherwise in **green**.
- **Calendar campaign end:** When summarizing a finished campaign without military victory, the same formula ranks GPs for a **declared winner**; ties yield **no-one** per [victory](victory) § Calendar campaign end.

**Current product ([DR-20261111-03](dr-20261111-03)).** The court panel draws the relative line under every **Great Power** row: a band word and the rival's signed share of the crown's own score — `OVERWHELMING` at ≥ 1.5×, `STRONGER` at ≥ 1.15×, `EVEN` above 0.87×, `WEAKER` above 0.65×, else `FRAIL` — with the share `round((ratio − 1) × 100)`, signed `+`/`−` and `0%` when even. A rival above the crown reads red, a rival the crown matches or exceeds reads green. The selected court's page names both absolute scores and the band (`Power 1,240 · yours 1,050 · Stronger`), so the comparison never depends on hover.

**Every court wears its own arms ([DR-20261118-30](dr-20261118-30)).** The court panel's rows carry each court's **heraldic shield** before its name, the selected court's page carries it over the name, and the full court sheet's head carries it too. The shield is dealt from the catalog, not authored per court: the **field** is the court's own published colour (so the chart's ownership wash and the arms can never disagree), the **charge** and the field's **division** (plain, quartered, or cut by a bend) are dealt in roster order so no two courts wear the same shield, and the **bordure** reads the rank the sheet already sorts by — a Great Power's bright gilt, a Minor Nation's dim one, a Tribe's plain ink. A charge is drawn in the pale gold over a dark field and in the sheet's ink over a light warm one, and every gold charge keeps a thin ink edge, so no mark sinks into its field. The crest is a reading, never a control: a court's row is still pressed by its own name, and no relation, gate or order moves. `regimentStrength` and `shipCount` are the **public order of battle** — FPN + FPM over every land army with no general's medals, and every hull, in both regions — the same terms the calendar's declared winner reads. Minor Nations and Tribes carry no score and no line, and a session that supplies no orders shows no line rather than a zero.

### Where defined (current product)

Default values for the parameters above are given in this table; the table is the **source of truth** for design defaults. In the current (current product) implementation, the program does **not** read these from the ruleset. Relation thresholds (Hostile/Neutral/Friendly/Allied bands) and overture costs (Consulate, Embassy) are implemented as **code constants** in `CT/`logic`` (see `diplomacy_resolver.dart`: `overtureConsulateCost`, `overtureEmbassyCost`, and the thresholds used in `scoreToLevel`). Ruleset-driven override for diplomacy parameters is **deferred**; when added, the key path and loader contract will be specified in this document and in [ruleset-config](ruleset-config); program loading: ruleset-config _(CT program spec; out of wiki scope)_.

---

## Interactions

- Tech gates: [tech-tree-diplomacy-civilian](tech-tree-diplomacy-civilian), [tech-tree](tech-tree)
- Turn sequence: see program/turn-resolution-phases.md
- Combat validation: [combat](combat)
- Province identity (prefixed ids, region-scoped lookup in state and orders): [world-model-identity](world-model-identity)

---

## Diplomatic History

The game maintains a **diplomatic history log** for each Great Power, consisting of **structured events** involving that GP and any other faction (GP, Minor, or Tribe). Events are stored in game state as data and rendered as **human-readable** entries by the UI.

- **Scope (who logs what):**
  - Only **Great Powers** initiate diplomatic actions, but the history log records all events where any Great Power is a **party**: GP–GP, GP–Minor, GP–Tribe.
  - For a given Great Power `A`, the **per-faction history view** in the diplomacy panel shows only events where `A` and the selected faction `B` are both parties.
- **Event types (what is recorded):**
  - **State changes:** Declarations of war, transitions to peace, alliances formed or broken, Join Empire/Colony resolutions (including removal of a Minor/Tribe), intervention outcomes (Intervene, Do Nothing, Protest).
  - **Overtures and treaties:** Consulate established, Embassy established, NAP signed, Join Empire/Colony overture accepted. Failed overtures (rejected by human/AI GP, or rejected for validation reasons) are recorded as **attempted but not applied** if they reach diplomacy resolution.
  - **War side-effects:** Overtures cleared due to war, subsidies cancelled due to war.
  - **Economic diplomacy:** GrantAid applications and SetSubsidy creations, updates, and cancellations that successfully apply.
  - **AI vs human symmetry:** Events are recorded for both **human** and **AI-controlled** Great Powers; the history is a world-level log, not per-controller.
- **Time and ordering:**
  - Each event stores the **turn number** when it occurred (integer, same as `worldState.turnState.turnNumber`).
  - Events are **ordered** by (turn, within-turn index) in a way that preserves resolution order; the history is effectively append-only.
  - UI displays events grouped and sorted by **newest first**, using a **year label** derived from turn via the game calendar mapping (e.g. `Year 1505 (Turn 12)`), per the program-level time mapping spec.
- **Visibility and “unknown faction”:**
  - The underlying history is a **global** world log (all Great Power events), but **PlayerView-safe** projections for a given human player **substitute undiscovered factions** with `Unknown faction`:
    - If a faction in an event is not yet discovered by the viewing player (no relation and outside visibility rules), the UI renders that party as `Unknown faction` while keeping the rest of the event text intact.
    - When the same event involves the viewing player’s GP directly, the viewing player is always allowed to see their **own** identity; only other, still-undiscovered factions are substituted.
  - All human players see the **same underlying event list**, but with party names filtered/substituted per their own discovery state.
- **Retention:**
  - Diplomatic history is **unbounded** within a campaign: there is no cap on the number of events persisted in a save.
  - Old saves created before this feature may have an empty or partial history; the game shows **whatever history exists** in the saved Game state without backfilling from current relations.

### The court chronicle (current product)

The court panel renders this log for the selected faction pair, under the order
list ([DR-20261109-23](dr-20261109-23)):

- **What is shown.** Only resolutions: declarations of war and peace, alliances
  formed or broken, overtures cleared by war, calls to arms accepted or refused,
  intervention outcomes, accepted and refused proposals, overtures established
  or refused, Join Empire, colony formed or released, subsidies set or
  cancelled, Grant Aid, and first contact. Prompts still awaiting an answer (an
  offered call to arms, a queued rival proposal) and score bookkeeping stay in
  the raw log and are not narrated.
- **Stamp and order.** Newest first, turn then resolution order, each line
  stamped `Year Y (Turn N)` from the campaign calendar.
- **Sealed score.** A line names the act and its parties and never prints a
  relation number, matching the ladder-only relation display.
- **Masking.** An undiscovered party reads `Unknown faction`; the viewing crown
  always reads its own name.
- **Retention.** The log is unbounded and saved with the campaign; old saves
  load with the history they hold and are never backfilled.
- **Not the Gazette.** Pair chronicle lines stay here. Turn-start imperial news
  and its archive live on [the Gazette](the-gazette) ([DR-20261110-14](dr-20261110-14)).
