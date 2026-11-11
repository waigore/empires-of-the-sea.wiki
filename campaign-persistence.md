# Campaign Persistence (Save and Load)

> **Game rules — campaign persistence.**
> Frame and cross-links are adapted for Empires of the Sea.
>
> See [[Home]] for the full index. Decisions: [DR-20261108-02](dr-20261108-02), [DR-20261108-03](dr-20261108-03), [DR-20261108-05](dr-20261108-05).

---

## Overview

A campaign is saved to and loaded from a **local slot** on the device. Saves are single-player, single-device, and use no server. Loading a slot resumes the campaign in the state it was saved in — including the parts other pages call "persisted" (hidden agendas, relation cooldowns, formal alliances, research slots, general caps, victory).

All other mechanics pages remain the source of truth for *what* state means; this page is the source of truth for *what a save holds* and *how resume behaves*.

## Snapshots

- **Slot count:** 5 local slots per device. A slot may hold one campaign; saving into a used slot requires a second confirming press (overwrite guard, `REQ-P5-04`).
- **Version:** Every save carries a format version. A save written by a newer format than the running build is **refused** (not partially loaded).
- **Single file, whole campaign:** A save is one file holding the whole campaign: turn/calendar, the human Great Power, map recipe (seed and size), every province's owner and improvements, fog/exploration, economy (treasury, stockpile, workers, research), world market, diplomacy (relations, treaties, colonies, history), the human Gazette archive and watchlist ([the-gazette](the-gazette)), civilian units and work orders, fleets and hulls, armies and regiments, **AI court bookkeeping**, **leader assignments**, **last-turn feeding coverage**, and the **decided campaign (victory) state**.
- **Deterministic rebuild:** The tile map is rebuilt from the saved seed and size, then the saved mutable state is laid on top. A load never reuses objects from the previous game.

## Snapshot contract (state other pages mark persisted)

| State | Owner page | In the save? | Missing / malformed on load |
|-------|------------|--------------|-----------------------------|
| Relation score, level, treaties, formal alliance, cooldowns | [diplomacy](diplomacy) | yes | defaults per that page's legacy rules |
| Hidden agenda per AI court, per-pair war/overture cooldown clocks | [hidden-agendas](hidden-agendas), [diplomacy](diplomacy) § Cooldowns | yes | agenda absent → the court re-derives its default assignment from the run seed; cooldown absent → pair is **off** cooldown |
| Leader assignment per Great Power | [leader-bonuses](leader-bonuses) | yes | absent → no leader key (neutral leader modifiers) |
| Research slots, progress, funding | [research-state](research-state) | yes | absent → empty slots |
| College ledger goal (queue sorting) | [research-state](research-state) § Ledger goal, [tech-tree](tech-tree) § Research Model | yes | absent or unreadable → no goal, catalog order ([DR-20261111-21](dr-20261111-21)) |
| General cap and rosters | [military-generals](military-generals) | yes (cap; rosters when generals ship) | spawn-only reconciliation |
| Decided campaign | [victory](victory) | yes | absent → campaign undecided, turns stay open |
| Human Great Power defeat | [victory](victory) § Great Power defeat | yes | absent → human not defeated, turns stay open unless victory/halt |
| Campaign length (Historical / Endless) | [game-setup](game-setup) § Campaign length, [victory](victory) § Endless campaign | yes (`infiniteMode`) | absent → Historical ([DR-20261111-02](dr-20261111-02)) |
| Difficulty layer | [ruleset-config](ruleset-config) § Difficulty | yes (`difficulty`) | absent or unreadable → Normal ([DR-20261110-12](dr-20261110-12); named on the load row by [DR-20261111-23](dr-20261111-23)) |
| Calendar halt (cap reached, no military victory) | [turn-time-mapping](turn-time-mapping) § Campaign calendar cap | yes (turn + halt flag) | absent → campaign not halted, turns stay open until the cap (Historical only) |
| Feeding coverage (last resolved turn) | [combat](combat) | yes | absent → recomputed on the next turn resolution |
| Crown battle plan (Quick Battle stance) | [quick-battle](quick-battle) § The crown's plan | yes | absent → `balanced` ([DR-20261110-33](dr-20261110-33)) |
| Capital province, seat tile and its seaboard ports | [capital-choice-phase](capital-choice-phase) | yes (per province) | absent → the regenerated auto-choice seat and its harbour stand |
| Gazette sheets (per turn) and watchlist | [the-gazette](the-gazette) | yes | absent → empty archive; watchlist re-seeds from Embassy/NAP/alliance/war |
| Rival-court focus / build queues | [civilian-build-planner](civilian-build-planner), [treasury-planner](treasury-planner) | yes, when that domain ships | a missing queue is re-planned on the court's next turn |

**Rule:** a value that a rules engine or UI reads to order, select, or refuse an action this turn **must** be in the save. Purely derived values (income projections, ledgers, map visuals, fog overlays, AI traces of past turns) are recomputed, never trusted from disk.

## Load and resume

- **Same state, no free actions:** loading restores the campaign exactly — the same turn, the same orders already issued this turn (moved fleets and armies stay moved), and the same bookkeeping. A load never grants an extra turn, an extra order, or clears a cooldown.
- **Decided campaign loads decided:** if the save was made after the campaign was decided (military victory), the loaded campaign mounts the **victory overlay** (military variant per [victory](victory) § Victory Screen) immediately and the end-turn seal stays shut. "View final state" still lets the player pan the map.
- **Defeated campaign loads defeated:** if the save was made after the **human** Great Power suffered terminal fall, the loaded campaign mounts the **defeat** plate (per [victory](victory) § Great Power defeat) and the end-turn seal stays shut ([DR-20261109-05](dr-20261109-05)).
- **Halted campaign loads halted:** if the save was made after the calendar cap halted the campaign without military victory, the loaded campaign resumes on the same turn with the **campaign-complete** plate mounted and the end-turn seal shut; the declared standing is recomputed from the restored world.
- **Length never changes on load:** a loaded save reopens with the campaign length it was written with ([DR-20261111-02](dr-20261111-02)). An **Endless** campaign never acquires a calendar at turn 201+, and a **Historical** one keeps its cap; a save without the `infiniteMode` key loads Historical.
- **Length named before the commit:** because a load is one-way and the length is fixed at creation, the slot that offers it names its campaign length — **`Endless`** or **`Historical`** — beside the turn, on desktop, tablet and phone ([DR-20261111-09](dr-20261111-09)). The word is read from the save's own `infiniteMode` under the same legacy default (a save without the key prints Historical, exactly as it loads), so a row never promises a different rule from the one the load applies; empty slots and unreadable files carry no length.
- **Difficulty named before the commit:** the difficulty layer is fixed at creation too, so the same row names it beside the length ([DR-20261111-23](dr-20261111-23)): **`Rivals at strength`** for `normal` (the published rules) and **`<Level> rivals`** for the other three. It is read from the save's own `difficulty` under the published legacy default (a file without the key prints the published wording, exactly as it loads), and a level this build cannot read prints the published wording rather than inventing one; empty slots and unreadable files carry no layer.
- **Announced, never silent:** a load that succeeds shows the loaded turn (the standard turn toast/plate). A load that cannot be read (missing, corrupt, wrong version) is **refused with a visible notice** and the player stays where they were — the main menu shows the notice; the previous campaign is not replaced.
- **One-way:** loading a slot **ends** the current campaign. Loading from the in-game pause menu replaces the running game; there is no undo.

## Saving is a player action only

- **No autosave and no save-on-quit.** The campaign is written **only** when the player presses Save in the pause menu and picks a slot. Closing the app, crashing, or exiting to the main menu without saving loses the unsaved turns — the player is the one who decides when the ledger closes.
- **Acknowledge where the save landed:** after a successful save the pause menu names the slot it was written to.

## Acceptance criteria

- Given a campaign at turn T with an AI court on a war cooldown with the human, when the player saves to slot S and later loads slot S, then the campaign resumes at turn T, the same orders issued this turn stay issued, the war cooldown still runs on the same clock, and hidden agendas are unchanged.

- Given a campaign where the player set the crown's battle plan to `aggressive`, when the player saves to slot S and later loads slot S, then the loaded crown still fights with `aggressive` and no plate or dossier renames it.

- Given a campaign where the player set a college goal of `bayonet`, when the player saves to slot S and later loads slot S, then the reopened college still orders its queue toward `bayonet`, funds nothing for it, and the research slots and progress are the same ones the save carried.

- Given a campaign that was decided by military victory, when the player uses "View final state", saves from the pause menu, and later loads that slot, then the loaded campaign shows the victory overlay, the winner and victory turn match the save, and the end-turn seal is shut.
- Given a campaign that ended by human Great Power terminal fall, when the player saves after the defeat plate and later loads that slot, then the loaded campaign shows the defeat plate and the end-turn seal is shut.

- Given a save written by a newer save-format version than the running build, when the player picks that slot in the load browser, then the game refuses the load with a visible notice and no existing campaign state is replaced.

- Given a slot whose file is missing or unreadable, when the player picks it in the load browser, then the game refuses the load with a visible notice and nothing about the current game changes.

- Given a load whose save predates a persisted field (legacy save), when the campaign resumes, then that field takes its documented default (cooldown off, no leader key, no agenda → re-derived) and no load error is shown.

- Given a running campaign with unsaved turns, when the player closes the app or exits to the main menu without saving, then the slot on disk is unchanged; nothing is written automatically.

- Given a save slot that already holds a campaign, when the player picks that slot in the save browser, then the game asks for a second press before overwriting it.

## Interactions

- Victory state: [victory](victory)
- Rival-court bookkeeping: [hidden-agendas](hidden-agendas), [diplomacy](diplomacy)
- Research persistence: [research-state](research-state)
- Generals: [military-generals](military-generals)
- Campaign calendar: [turn-time-mapping](turn-time-mapping)
