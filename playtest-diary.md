# Playtest Diary

Compact session log for **free-playtest-agent**. Newest first. See [Playtest Learnings](playtest-learnings) for the ≤300-word summary.

## Template

```markdown
## YYYY-MM-DD — <area>
- **Rules:** [Page](slug)
- **Method:** forge_playtest … | live | headless | harness `<path>`
- **Found:** …
- **Fixed:** PR … | diary-only
- **Harness:** `<path>` | none
```

## Entries

## 2026-11-11 — Rival espionage: the spies the AI sends, and the price of catching one

- **Rules:** [Civilian units](civilian-units) § Spy (3)(4), [Diplomacy](diplomacy) § Spy-death penalty, § Diplomatic History
- **Method:** `forge_playtest` cannot drive this turn-based map, so a headless drive: `tests/playtest_ai_spycraft.gd` (new; seed 1500, Spain, turn-100 advanced start) plays real turns through `MapPlayTurn` — six with no screen (rival spies walk onto crown land unasked: 1 by turn 104, 2 by 106, 3 by 107), then raises the crown's `counter_spy` screen and keeps three rival agents ashore while the real dice resolve 40 turns, reading the dossier, every toast, the relation score and the court chronicle after each.
- **Found:** (1) the catch read "Counter-espionage caught a England spy in Ribe" — the article was hard-coded, and the defection line had the same fault; (2) a killed spy costs the pair 8 relations (measured 50 → 42) but nothing named it: the toast said only that a spy was caught and the court's chronicle kept no entry, so a standing shifted for no stated reason — the same for the crown's own spy lost abroad; (3) the screen's dossier said only "covers every province this crown holds", though the order spends a spy that could shadow a rival for +15% RP and the 5%/10% odds decide whether that trade pays. Working as written: the AI sends spies onto crown land unasked, a rival spy is invisible to the crown, the screen is empire-wide and survives every turn, a defector joins the roster with a dossier of its own, and a rival's spy on crown land earns that court +15% on the crown's own studies (United Provinces: 45 of its 52 boosted studies). **Balance note:** with three agents ashore the screen heard 12 events in 40 turns, 11 of them defections — at the wiki's 10% roll a screen is a spy factory; left as written.
- **Fixed:** [PR #250](https://github.com/waigore/empires-of-the-sea/pull/250) — the notice names the court by possessive and the price ("−8 with England"), a kill is written into the chronicle as "England's agent was taken in Ribe", the dossier names the screen's odds; regressions in `tests/test_espionage.gd` and `tests/test_diplomacy_history.gd`.
- **Harness:** `tests/playtest_ai_spycraft.gd` (new; opt-in, documented in `docs/testing.md`).

## 2026-11-11 — Allied defence: the call to arms, the join, the battle the court did not start

- **Rules:** [Diplomacy](diplomacy) § Alliances § Mutual defence, § Breaking an alliance; [Quick Battle](quick-battle) § Turn structure
- **Method:** `forge_playtest target=godot policy=explorer duration=60 seed=1500` reports "Nothing happens" (the bot cannot end a turn), so a headless drive: `tests/playtest_allied_defence.gd` (new) signs a formal alliance at court (seed 1500, Spain with England), takes real turns until a rival declares on the ally (turn 3, France), reads the court's banner, joins, and fights the battle the court did not start; then two declarations in one turn (Portugal, United Provinces) answered one at a time — join, then refuse.
- **Found:** (1) the court stops the calendar on a call to arms but named no price: "join the war against the aggressor, or refuse and break the treaty" — the refusal silently cost England 72 → 22 and Sweden 50 → 40, and the Gazette afterwards said "the court knows the price", a price the player was never shown (the intervention banner already names its stakes). Working as written: the call fires only for a treaty frozen at the close of the preceding turn, the court opens on it, closing the sheet does not dismiss the decision (end turn brings it back), two calls wait one at a time, joining turns the political wash red, and the plate reads the player's own plan for a battle the court did not start.
- **Fixed:** [PR #230](https://github.com/waigore/empires-of-the-sea/pull/230) — `CallToArms.offer_text` names both answers' price and the court banner reads it; regressions in `tests/test_call_to_arms.gd` and `tests/test_diplomacy_panel.gd` (the banner's height at a 570-point phone sheet is pinned there; measured 129 of the sheet's 337 points at 914×411 and 286 at 800×360).
- **Harness:** `tests/playtest_allied_defence.gd` (new; opt-in, documented in `docs/testing.md`).

## 2026-11-11 — Developing a province: multi-turn estates and the road to the crown

- **Rules:** [Extraction and improvements](extraction-and-improvements) § Extraction formula and town development cap, [Capital and connectivity](capital-and-connectivity) § Connectivity, [Civilian units](civilian-units) § Work Order Summary
- **Method:** `forge_playtest` cannot drive this turn-based map, so a headless drive: `tests/playtest_province_dev.gd` (new; seed 1500, Spain). Two modes. The default opens the **turn-100 advanced start** and raises a farm 1 → 2 over two Build/Work passes through `ImprovementOrders`, prospects and raises a mine, upgrades a town, and asserts each estate yields into the stockpile. `--start=turn0` opens the ordinary campaign to measure the opening gap and try to link an outlying estate.
- **Found:** (1) the province dossier's Roads row read `ProvinceState.road_paths`, which only setup writes, so a province the crown had just linked still read "—"; (2) the dossier had no town development row although it carries the Upgrade Town order, so a finished upgrade changed an invisible number; (3) an unlinked estate only said "no road to the crown yet", with no sense of how much road was left (turn 0: nine estates unlinked, gaps 1–6). Working as written: a level-2 build counts 2 → 1 → complete and lands in the same turn's Extraction; a road appears on its tile after one turn and only then flips the estate to producing; a town upgrade completes over its own turns; minerals need an Explorer's prospect first. **Balance observation:** with setup town roads the nearest unlinked estate is one road tile from the network, but the Engineer must walk ~10 tiles from the capital, and in this seed a rival takes Salamanca around turn 13 before the road is finished — the human's first province link is an early-war gamble unless the province is defended.
- **Fixed:** [PR #221](https://github.com/waigore/empires-of-the-sea/pull/221) — the dossier shows the town level and the live crown link (road/port tiles, linked or how many road tiles away) and repaints when a work completes; each unlinked estate row reports its distance to the crown network.
- **Harness:** `tests/playtest_province_dev.gd` (new; documented in `docs/testing.md`).

## 2026-11-10 — Defending an AI turn: two crowns, one province, the court's news

- **Rules:** [Combat](combat) § Multi-Attacker Chain, § Outcomes, § Garrison recovery; [Quick Battle](quick-battle) § Turn structure and actions
- **Method:** `forge_playtest` still cannot drive this map, so a headless drive: `tests/playtest_combat_chain.gd` gained a two-attacker pass (seed 1500, Spain holds Cartagena with fort 1 and plan Defensive, England and France seated on it, one real AI turn through `MapPlayTurn` answering the rival proposal it raises).
- **Found:** (1) the court's news is raised *under* the battle plate — four despatches of the turn (occupations, seat moves, the new calendar year) sat behind a plate that plays for seconds and expired unread; (2) a garrison the rules reform after mutual annihilation is minted straight into the roster, but the map layer only pruned standards, so the army holding the province had no standard and could not be seen, tapped or ordered. Working as written: both attackers fight in initiative order, the second exchange opens on the survivors of the first (no heal), the plate queue replays each battle with the player's own stance ("Your plan: Defensive · enemy: Balanced"), the fort's single gun falls in the first battle so the second opens without a battery, and France takes the province off the survivor.
- **Fixed:** PR #198 — the HUD holds despatches while a plate is up and raises them when the last one closes (newest six kept); the layer reconciles standards after the combat pass. Regressions in `tests/test_quick_battle_overlay.gd` and `tests/test_army_orders.gd`.
- **Harness:** `tests/playtest_combat_chain.gd` (extended: `_multi_defence_pass`, standards and court-news readout).

## 2026-11-10 — Espionage: despatch, presence, the share and the court's despatch

- **Rules:** [Civilian units](civilian-units) § Spy, [Fog and exploration](fog-and-exploration) § Explorer vs Spy, [Diplomacy](diplomacy) § Diplomatic History, [Advanced starts](advanced-starts)
- **Method:** `forge_playtest` still cannot drive this map, so a headless drive: `tests/playtest_espionage.gd` (new) opens the **turn-100 advanced start** (seed 1500, Spain), prints the dossier at home, despatchs a spy onto England's land, ends a real turn through `MapPlayTurn` (answering the intervention it raises), then measures presence, the research share, the kept despatch, the counter-espionage screen over 20 resolutions, and a spy on Genoa's (Minor Nation) land.
- **Found:** (1) the dossier advertised a "Counter-espionage screen" for an idle spy on its own land — no order, no screen; (2) a spy shadowing **Genoa** was promised "+15% RP", though only rival Great Powers share research; (3) the share the ledger toasted ("1 study quickened by the spy network") was invisible: `EconomyController.resolve_turn` wiped `research_boost` before the research panel repainted, so the slot's "+15%" marker never appeared — RP 0 → 345 with nothing on the slot to say why; (4) the advanced-start briefing greeted a turn-100 court with "The Indies await — Turn 1, 1500". Working as written: stealth passage, presence reveal (Londres 1 → 2) and its immediate revert on leaving (2 → 1), the despatch toast plus the panel's "COURT REPORTS · Year 1698 (Turn 100)", the share itself (300 → 345 RP), and the screen (a defection on the 2nd resolution).
- **Fixed:** [PR #180](https://github.com/waigore/empires-of-the-sea/pull/180) — the dossier names only what the standing buys, the share stays on the controller so the quickened slot shows its "+15%", and the briefing reads the campaign's own turn/year. Regressions in `tests/test_espionage.gd` and `tests/test_map_screen.gd`.
- **Harness:** `tests/playtest_espionage.gd` (new; opt-in, documented in `docs/testing.md`; `tests/playtest_launch.gd` now takes an advanced-start preset).

## 2026-11-10 — Quick Battle plate: attacking, siege, and the defending branch

- **Rules:** [Quick Battle](quick-battle), [Siege Mechanics](siege-mechanics), [Combat](combat)
- **Method:** `forge_playtest` still cannot drive this map ("Nothing happens"), so a headless drive: `tests/playtest_quick_battle.gd` (new), seed 1500, war on England, then the real `MapPlayArmies.resolve_battles` and the actual HUD plate for three battles — an attacking field battle, a siege (fort 2, two guns), and a defended province (fort 1, player plan Aggressive). Plate geometry also measured at 914×411, 800×360 and 1180×820.
- **Found:** (1) despatches hid the fighting: a volley that killed two regiments read "Spain — Volley fire" with no number, and the only figure that ever printed was the acting side's own cost shown as casualties — "Spain — Assault · 1 lost" while that assault cost England three; (2) on the defending side the stance line read the *attacker's* plan, so a player who set Aggressive was told "Plan: Balanced"; (3) "1 guns". The plate fits every phone size tested; no layout work needed.
- **Fixed:** [PR #162](https://github.com/waigore/empires-of-the-sea/pull/162) — despatches report the losses inflicted and the actor's own cost separately, the stance line leads with the player's own plan and names the enemy's script, battery counts pluralise. Presentation only: same seed and seats gave identical outcomes and casualties (1/4, 3/3, 6/4) before and after. Regressions in `tests/test_quick_battle_overlay.gd`, `tests/test_quick_battle_rules.gd` and `tests/test_battle_rules.gd`.
- **Harness:** `tests/playtest_quick_battle.gd` (new; opt-in, documented in `docs/testing.md`).

## 2026-11-10 — New World exploration: landfall, chart, prospect, fog pass

- **Rules:** [Fog and Exploration](fog-and-exploration), [Civilian Units](civilian-units), [Ships and Naval](ships-and-naval)
- **Method:** `forge_playtest target=godot policy=explorer duration=60 seed=1500` reported "Nothing happens" — the bot cannot drive a turn-based map. Fell back to a headless drive, `tests/playtest_new_world.gd`: board the Explorer at Madrid → Passage → landfall at Tenochtitlan → Trade Consulate with the Aztec → 2-turn survey → march → prospect. Regressions added in `tests/test_map_screen.gd` and `tests/test_civilian_field_rules.gd`.
- **Found:** (1) the end-of-turn fog pass ran only for the region on screen, so a rival coast charted in the New World never decayed while the Old World was displayed and distant New World water never refogged — knowledge leaked, then stayed leaked; (2) a civilian could be ordered into a province the crown had never charted, though the rules want a fogged-or-better destination province; (3) tapping uncharted land silently cleared the selection — the "Uncharted land" hint was hover-only, so touch players saw a dead map.
- **Fixed:** [PR #149](https://github.com/waigore/empires-of-the-sea/pull/149) — one fog pass per region driven by `visibility_by_region` with per-region fleet and civilian rosters (only the shown map repaints), destination-province gate on civilian marches, tap toast for uncharted land.
- **Harness:** `tests/playtest_new_world.gd` (new; opt-in, documented in `docs/testing.md`).

## 2026-11-09 — phone-landscape menu surfaces (Android APK)

- **Rules:** [game setup](game-setup), [turn-time-mapping](turn-time-mapping) (unchanged — UI only)
- **Method:** live Android debug APK on a 1080×2400 emulator at 2.625 density (≈914×411 design points), `adb` taps/swipes + screenshots across title → setup → map → pause → load.
- **Found:** five phone-only defects. (1) Title page centred its column in a viewport it overflowed: SETTINGS halved, QUIT and the version line off-screen, page opened mid-way down its own scroll. (2) NEW GAME clipped its heading and hid SET SAIL below the fold; the only way to reach it was a drag that had to start in the 16-point gutter, because a ScrollContainer never receives a drag that begins on one of its buttons. (3) Load page buried BACK under five slots, same dead drag. (4) Pause menu fitted only by luck at 411 points. (5) Android back from NEW GAME quit the app instead of returning to the title: the back request reaches every node in the tree, so the synchronously built title page received the same event and called `quit()`.
- **Fixed:** [PR #145](https://github.com/waigore/empires-of-the-sea/pull/145) — compact menu arrangement below 620 points, pinned action rows outside the scroll (SET SAIL, BACK, pause doors), two-up slot grid, centred-column fix, deferred back swap. Re-verified on the same emulator.
- **Harness:** none; regression lives in `tests/test_mobile_layout.gd` (menu-page cases at 914×411 and 800×360).
