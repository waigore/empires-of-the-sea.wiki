# Victory

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Current scope: military victory, Great Power defeat, calendar end

Three campaign endings coexist ([DR-20261109-05](dr-20261109-05), [DR-20261108-05](dr-20261108-05)):

1. **Military victory** — a Great Power holds enough of the Old World.
2. **Great Power defeat** — a Great Power suffers terminal capital fall.
3. **Calendar campaign end** — in a **Historical** campaign, the age reaches its stop year without a military victory. An **Endless** campaign has this ending removed ([DR-20261111-02](dr-20261111-02)).

### Military victory

- **Condition:** A Great Power controls **31 or more Old World provinces**. Control means the province’s owner is that Great Power (i.e. the province’s `ownerId` equals the GP’s player id).
- **Province identity:** Ownership and counting of provinces for the victory check use the same province identity and lookup rules as the rest of the game: prefixed province id (`regionId|localId`) and region-scoped lookup. See [world-model-identity](world-model-identity). The **Old World** region identity (e.g. `oldWorld`) is defined in [world-model](world-model) (§ Regions).
- **Eligibility:** Only Great Powers are eligible. Minor Nations and Tribes do not win.
- **The crown's own bar (current product, [DR-20261111-28](dr-20261111-28)):** at a difficulty other than `normal` the **human Great Power's** threshold is the published 31 scaled by the level's **published percentage** (the same 85 / 100 / 115 / 130 table that scales a rival's strength), rounded onto whole provinces — **26** at `introductory`, **36** at `hard`, **40** at `impossible`. Every rival Great Power keeps the published 31 at every level, so a rival-versus-rival race and the full-AI observer play the published age. The bar the crown must clear is printed in the setup screen's difficulty row and in the crown's charge.
- **Tie-breaking:** If two or more GPs each control ≥31 OW provinces in the same turn, the winner is the one with the lexicographically smallest player id (deterministic).

### Great Power defeat (terminal fall)

- **Condition:** A Great Power is **defeated** exactly when it suffers **terminal fall**: its capital province is lost and it has **no owned province left in its original region**, so the court cannot reassign ([capital-and-connectivity](capital-and-connectivity) § Capital loss and reassignment; [DR-20261109-02](dr-20261109-02)). Losing the capital while another owned province remains in that region only moves the court — that is **not** defeat.
- **Who:** Great Powers only (human or AI). Minor Nation and Tribe terminal fall is map cleanup only; it is not a player-defeat ending.
- **Fall effects:** Same as terminal fall — every remaining province in every region passes to the conqueror of the lost seat; armies and squadrons leave play; diplomacy for that crown is dropped; the crown leaves active play.
- **Human Great Power defeated:** the session ends for orders and turn advance. The app mounts the **defeat** variant of the campaign-end plate. Defeat does **not** by itself grant military victory to the conqueror.
- **AI Great Power defeated:** that crown is removed; the campaign **continues** for remaining Great Powers toward military victory or calendar end.
- **State:** Human defeat is recorded on the campaign (distinct from `Game.victory` military win and from calendar halt). When set, the game is finished for that human session the same way a military victory finishes it for turn-advance purposes.
- **Timing:** Defeat is recognized when terminal fall resolves (close of Combat / capital-loss pass), before the next Extraction phase — the same moment the fall effects apply.

---

## Calendar campaign end (no military victory)

When a **Historical** campaign reaches the **calendar cap** — the last full turn whose year is the stop year, turn **201** at year 1800 for the default pacing (see [turn-time-mapping](turn-time-mapping) § Campaign calendar cap) — **`Game.calendarCampaignHalted` is true** and **`Game.victory` remains null**; the session is finished for turn-advance purposes but there is no military `VictoryState`. Calendar halt is **not** a victory type and does not set `Game.victory`.

- **Campaign length ([DR-20261111-02](dr-20261111-02)):** the crown chooses once at setup whether the calendar closes the age. **Historical** (default) halts at the cap and mounts the campaign-complete plate; **Endless** never halts — there is no complete plate and no declared winner, while the military victory check still runs every end of turn and human defeat still ends the session (see § Endless campaign below).
- **Declared winner (halted campaigns / summaries):** Among Great Powers in `Game.players`, the standing is the player id with the **strictly highest** `greatPowerPowerScore` (see [diplomacy](diplomacy) § Great Power power score). If two or more GPs tie for the highest score, or there are no eligible scorers, the declared winner is **no-one** (represented as a null/absent winner id in summary JSON).
  - **Strength term:** `regimentStrength` is the GP's **public order-of-battle strength** — the same regiment aggregate the diplomacy dossier shows the human (FPN + FPM summed over the GP's land armies, *without* the general medal multiplier). This keeps the number readable by the human UI and never an AI-internal estimate.
  - **Provinces:** `provinceCount` counts **every** province the GP owns in both regions, Old and New World.
- **UI:** The app must not allow further orders or full-turn resolution when `calendarCampaignHalted` is true (same blocking category as military victory for "Next turn"). The campaign-complete presentation is the calendar variant of the same victory overlay (title "CAMPAIGN COMPLETE"), mounted when `calendarCampaignHalted && victory == null` and the human is not defeated; the military overlay wins if `victory != null`; the defeat overlay wins if the human Great Power is defeated.

---

## Endless campaign (no calendar cap)

The crown may choose the **Endless** length at setup ([DR-20261111-02](dr-20261111-02)). An Endless campaign:

- **Never halts:** `Game.calendarCampaignHalted` never becomes true, the campaign-complete plate never mounts, and no declared winner is computed at a cap.
- **Still ends on the military victory check:** the end-of-turn check runs every turn exactly as in § Victory Check, so a crown reaching 31 Old World provinces wins and mounts the military plate on any turn, including turn 201 and later.
- **Still ends on human defeat:** terminal fall of the human Great Power mounts the defeat plate and seals turns (§ Great Power defeat), regardless of length.
- **Keeps counting:** the calendar continues past the stop year (turn 202 is 1801); the year display and turn number stay authoritative.
- **Is persisted:** the choice is stored as `infiniteMode` and never changes on load; a save without the key is Historical ([campaign-persistence](campaign-persistence)).

---

## Victory Check

- **When:** At the **end of each turn**, after all phases (Orders through Build/Work) have run, during the **End-of-turn** phase.
- **Logic:** Count Old World provinces by owner; if any GP has count at or above **its own** bar — the published 31 for every rival, and the level's bar for the human crown at a difficulty other than `normal` ([DR-20261111-28](dr-20261111-28)) — set the game’s victory state (winner player id, victory type military, turn number). If victory is already set, leave it unchanged (no re-check).
- **State:** `Game.victory` holds `VictoryState` (winnerPlayerId, type, turnNumber). When non-null, the game is finished.
- **Defeat interaction:** If the human Great Power already fell this turn, the session is already finished by defeat; do not open a military-victory plate for another crown on that same seal. AI falls never set `Game.victory` by themselves.
- **The race is named ([DR-20261112-05](dr-20261112-05)).** The check's numbers are read in play, from one source: the [Gazette](the-gazette)'s live sheet states at its foot the crown's Old World holdings against its own bar, the leader and the calendar (a past sheet in the archive carries no standing), and at the close of a turn that passes without a winner a crown standing **within three provinces** of its bar is named in the court's despatches (`England stands 3 provinces from the age (28 of 31 Old World).`). The three-province threshold is a reading of the check — it changes no winner, no gate, no AI decision and no save field, and a crown already on its bar is never merely warned, because the check has closed the campaign first. A session with no human crown prints neither.
- **The whole race is printed ([DR-20261115-05](dr-20261115-05)).** The plate's **The age** tab prints every Great Power's row — its Old World holdings against its own bar and what it still needs — in the race's order, marking the leader and the reader's own crown, then the calendar and the bar rule (the published 31 for every crown, and at a level the human crown's own bar beside it). Every number is the same read the check acts on, a crown already on its bar reads `on the bar`, and the table decides nothing.
- **Implementation:** See turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § End-of-turn (step (1)).

---

## Acceptance criteria

- **Check timing:** Victory is evaluated once per turn during the End-of-turn phase, after all other phases (Orders through Build/Work) have run; see turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § End-of-turn.
- **Reading:** The Gazette's live sheet and the turn's despatch print the same Old World holdings and bars the check reads; the reading never decides anything ([DR-20261112-05](dr-20261112-05)).
- **Condition:** A Great Power wins (military victory) when it controls ≥31 Old World provinces; control is province `ownerId` equals that GP’s player id; province identity and counting use prefixed id and region-scoped lookup per [world-model-identity](world-model-identity). **current product:** The 31-province threshold is **fixed** (not ruleset-configurable); the difficulty layer scales it for the human crown only (26 / 31 / 36 / 40, [DR-20261111-28](dr-20261111-28)) and every rival keeps the published 31. This may be made configurable in a future phase.
- **Idempotence:** If `Game.victory` is already set, the check does not overwrite it (no re-evaluation).
- **Tie-breaking:** When two or more GPs each have ≥31 OW provinces in the same turn, the winner is the one with the lexicographically smallest player id.
- **UI:** When `Game.victory != null`, the app shows the victory screen and does not allow further orders or turn advancement.
- **Calendar halt:** in a **Historical** campaign, when the calendar cap is reached without military victory (`calendarCampaignHalted && victory == null`), the app shows the campaign-complete variant and likewise allows no further orders or turn advancement; save, load and return to main menu stay available. An **Endless** campaign never halts and never shows this variant.
- **Great Power defeat:** terminal fall of a Great Power (empty original region after capital loss) defeats that crown; human defeat mounts the defeat plate and seals turns; AI defeat removes that crown and leaves the campaign running; Minor/Tribe fall is not defeat ([DR-20261109-05](dr-20261109-05)).

---

## Victory Screen (UI)

One plate family serves military victory, human defeat, and calendar end; only the variant's words differ.

- When `Game.victory != null`, the app shows the **victory overlay** (`VictoryOverlay` / `VictoryPanel` on `GameScreen`) in the military variant.
- When the **human Great Power is defeated**, the same overlay mounts in the **defeat** variant (human session finished; conqueror is named in the detail/tagline, but is not awarded military victory by this plate alone).
- When `calendarCampaignHalted` and `victory == null` and the human is not defeated, the same overlay mounts in the **campaign-complete** variant (Historical only).
- **Content (military):** Winner’s display name, victory type label (e.g. “Military victory”), turn number. Option to return to main menu or view final state.
- **Content (defeat):** Title naming defeat (e.g. "DEFEAT"); standing line names the fallen human crown and the conqueror of the lost seat; tagline makes clear the age ended for that court. Same continue path as other variants.
- **Content (calendar):** Title "CAMPAIGN COMPLETE"; detail line "Year · Turn T"; standing line names the declared winner ("<Name> holds the age.") or, on a tie, "The age is divided — no crown is declared."; same tagline rule as the military plate ("The age belongs to your crown." when the human is declared).
- **View final state** is the one path back to the map: it dismisses the plate, keeps the map pannable, and never reopens orders or turns. The in-game pause menu stays reachable (Save / Load / Main Menu), so a halted or defeated campaign can still be saved.
- No further orders or turn advancement once victory is set, the human is defeated, or the calendar campaign is halted.

## Persistence

A save made after victory restores the decided campaign; loading that slot re-mounts the military victory overlay and keeps the end-turn seal shut. A save made after **human Great Power defeat** restores the defeated campaign; loading re-mounts the defeat plate and keeps the end-turn seal shut. A halted (calendar-cap) campaign is saved and reloaded with the same turn, the halt flag and the full snapshot, and its campaign-complete plate re-mounts with the seal shut. An **Endless** campaign is saved and reloaded with its length and never acquires a calendar: it re-mounts only a victory or defeat plate. Snapshot membership and load-time behavior: [campaign-persistence](campaign-persistence) § Snapshot contract.

---

## Out of scope

Alternative victory types (Economic, Scientific, Peaceful, Score) are not implemented. They may be added in a later phase per GDD. Great Power defeat by terminal fall **is** in scope ([DR-20261109-05](dr-20261109-05)); the two campaign lengths (Historical / Endless) **are** in scope ([DR-20261111-02](dr-20261111-02)); treating Minor/Tribe fall or mere capital reassignment as player defeat is not.
