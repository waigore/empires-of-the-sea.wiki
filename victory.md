# Victory

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Current scope: Military Victory Only

- **Condition:** A Great Power controls **31 or more Old World provinces**. Control means the province’s owner is that Great Power (i.e. the province’s `ownerId` equals the GP’s player id).
- **Province identity:** Ownership and counting of provinces for the victory check use the same province identity and lookup rules as the rest of the game: prefixed province id (`regionId|localId`) and region-scoped lookup. See [world-model-identity](world-model-identity). The **Old World** region identity (e.g. `oldWorld`) is defined in [world-model](world-model) (§ Regions).
- **Eligibility:** Only Great Powers are eligible. Minor Nations and Tribes do not win.
- **Tie-breaking:** If two or more GPs each control ≥31 OW provinces in the same turn, the winner is the one with the lexicographically smallest player id (deterministic).

---

## Calendar campaign end (no military victory)

When the campaign reaches the **calendar cap** — the last full turn whose year is the stop year, turn **201** at year 1800 for the default pacing (see [turn-time-mapping](turn-time-mapping) § Campaign calendar cap) — **`Game.calendarCampaignHalted` is true** and **`Game.victory` remains null**; the session is finished for turn-advance purposes but there is no military `VictoryState`. Calendar halt is **not** a victory type and does not set `Game.victory`. A player-facing campaign is therefore bounded: there is **no infinite mode** in game setup (see [DR-20261108-05](dr-20261108-05)); only a whole-game observer / CLI session may run past the cap.

- **Declared winner (halted campaigns / summaries):** Among Great Powers in `Game.players`, the standing is the player id with the **strictly highest** `greatPowerPowerScore` (see [diplomacy](diplomacy) § Great Power power score). If two or more GPs tie for the highest score, or there are no eligible scorers, the declared winner is **no-one** (represented as a null/absent winner id in summary JSON).
  - **Strength term:** `regimentStrength` is the GP's **public order-of-battle strength** — the same regiment aggregate the diplomacy dossier shows the human (FPN + FPM summed over the GP's land armies, *without* the general medal multiplier). This keeps the number readable by the human UI and never an AI-internal estimate.
  - **Provinces:** `provinceCount` counts **every** province the GP owns in both regions, Old and New World.
- **UI:** The app must not allow further orders or full-turn resolution when `calendarCampaignHalted` is true (same blocking category as military victory for "Next turn"). The campaign-complete presentation is the calendar variant of the same victory overlay (title "CAMPAIGN COMPLETE"), mounted when `calendarCampaignHalted && victory == null`; the military overlay wins if `victory != null`.

---

## Victory Check

- **When:** At the **end of each turn**, after all phases (Orders through Build/Work) have run, during the **End-of-turn** phase.
- **Logic:** Count Old World provinces by owner; if any GP has count ≥ 31, set the game’s victory state (winner player id, victory type military, turn number). If victory is already set, leave it unchanged (no re-check).
- **State:** `Game.victory` holds `VictoryState` (winnerPlayerId, type, turnNumber). When non-null, the game is finished.
- **Implementation:** See turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § End-of-turn (step (1)).

---

## Acceptance criteria

- **Check timing:** Victory is evaluated once per turn during the End-of-turn phase, after all other phases (Orders through Build/Work) have run; see turn-resolution-phase-details _(CT program spec; out of wiki scope)_ § End-of-turn.
- **Condition:** A Great Power wins (military victory) when it controls ≥31 Old World provinces; control is province `ownerId` equals that GP’s player id; province identity and counting use prefixed id and region-scoped lookup per [world-model-identity](world-model-identity). **current product:** The 31-province threshold is **fixed** (not ruleset-configurable). This may be made configurable in a future phase.
- **Idempotence:** If `Game.victory` is already set, the check does not overwrite it (no re-evaluation).
- **Tie-breaking:** When two or more GPs each have ≥31 OW provinces in the same turn, the winner is the one with the lexicographically smallest player id.
- **UI:** When `Game.victory != null`, the app shows the victory screen and does not allow further orders or turn advancement.
- **Calendar halt:** when the calendar cap is reached without military victory (`calendarCampaignHalted && victory == null`), the app shows the campaign-complete variant and likewise allows no further orders or turn advancement; save, load and return to main menu stay available.

---

## Victory Screen (UI)

One plate serves both endings; only the variant's words differ.

- When `Game.victory != null`, the app shows the **victory overlay** (`VictoryOverlay` / `VictoryPanel` on `GameScreen`) in the military variant.
- When `calendarCampaignHalted` and `victory == null`, the same overlay mounts in the **campaign-complete** variant.
- **Content (military):** Winner’s display name, victory type label (e.g. “Military victory”), turn number. Option to return to main menu or view final state.
- **Content (calendar):** Title "CAMPAIGN COMPLETE"; detail line "Year · Turn T"; standing line names the declared winner ("&lt;Name&gt; holds the age.") or, on a tie, "The age is divided — no crown is declared."; same tagline rule as the military plate ("The age belongs to your crown." when the human is declared).
- **View final state** is the one path back to the map: it dismisses the plate, keeps the map pannable, and never reopens orders or turns. The in-game pause menu stays reachable (Save / Load / Main Menu), so a halted campaign can still be saved.
- No further orders or turn advancement once victory is set or the calendar campaign is halted.

## Persistence

A save made after victory restores the decided campaign; loading that slot re-mounts the military victory overlay and keeps the end-turn seal shut. A halted (calendar-cap) campaign is saved and reloaded with the same turn, the halt flag and the full snapshot, and its campaign-complete plate re-mounts with the seal shut. Snapshot membership and load-time behavior: [campaign-persistence](campaign-persistence) § Snapshot contract.

---

## Out of scope

Alternative victory types (Economic, Scientific, Peaceful, Score) are not implemented. They may be added in a later phase per GDD.
